# AWS Step Functions Notes

> 🖼️ **Prefer pictures?** The [Step Functions visual guide](../visual-guides/step-functions.md) has diagrams of everything in these notes.

Study notes on **AWS Step Functions** for the AIP-C01 exam, written from the [Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) (checked December 2026). Step Functions is the exam's answer whenever a GenAI workflow needs **retries, parallel steps, human approval, long waits or an auditable history**.

> **Recent changes:** Bedrock AgentCore integrations (March 2026) and an **AgentCore `InvokeHarness` agent step** (June 2026), **workflows as MCP tools** through AgentCore Gateway, **variables and JSONata** (Nov 2024), HTTPS endpoint calls and the TestState API, and redrive.

---

## Contents
1. [Core concepts](#1-core-concepts)
2. [Standard vs Express workflows](#2-standard-vs-express-workflows)
3. [Limits to remember](#3-limits-to-remember)
4. [States](#4-states)
5. [Service integrations and the three patterns](#5-service-integrations-and-the-three-patterns)
6. [Bedrock and AgentCore integrations](#6-bedrock-and-agentcore-integrations)
7. [Data flow: variables, JSONata and JSONPath](#7-data-flow-variables-jsonata-and-jsonpath)
8. [Error handling](#8-error-handling)
9. [Map state: Inline vs Distributed](#9-map-state-inline-vs-distributed)
10. [Starting, nesting and redriving executions](#10-starting-nesting-and-redriving-executions)
11. [Versions, aliases and deployment](#11-versions-aliases-and-deployment)
12. [Security and monitoring](#12-security-and-monitoring)
13. [GenAI patterns](#13-genai-patterns)
14. [Exam cues and traps](#14-exam-cues-and-traps)

---

## 1. Core concepts
- A **state machine** is a workflow defined in **Amazon States Language (ASL)**, a JSON format, or drawn in **Workflow Studio**. Each run is an **execution**.
- **States** do the work (Task) or control the flow (Choice, Parallel, Map, Wait, Pass, Succeed, Fail).
- Each state machine runs under an **IAM execution role** that grants access to the services it calls.
- Deploy with SAM, CloudFormation, CDK or Terraform; Workflow Studio can export IaC templates.
- **Activities:** a Task can hand work to your own **worker** (on EC2, ECS, on-premises) that polls `GetActivityTask` and replies with `SendTaskSuccess`/`SendTaskFailure`. Standard only.

---

## 2. Standard vs Express workflows

| | **Standard** | **Express** |
|---|---|---|
| Max duration | **1 year** | **5 minutes** |
| Execution semantics | **Exactly-once** (unless you add retries) | Async: **at-least-once**. Sync: **at-most-once** |
| Pricing | Per **state transition** | Per execution, duration and memory |
| Execution history | In the API and console for **90 days**; max 25,000 events | Only through **CloudWatch Logs** (enable logging) |
| `.sync` and `.waitForTaskToken` patterns | **Yes** | **No** (Request Response only) |
| Distributed Map, Activities, redrive | **Yes** | No |
| State transition rate | Throttled (soft quota) | Effectively unlimited |
| Best for | Long-running, auditable, **non-idempotent** work: payments, ETL, ML pipelines, **human approval** | High-volume, short, **idempotent** event processing: IoT, streaming, mobile backends |

- The type is **chosen at creation and can't be changed**.
- **Synchronous Express** (`StartSyncExecution`) returns the result to the caller, for example behind **API Gateway**. **Asynchronous Express** returns immediately; read results from CloudWatch Logs.
- A common mix: a Standard parent workflow that calls Express child workflows for high-volume steps.

---

## 3. Limits to remember

| Item | Value |
|---|---|
| Input/output per task, state or execution | **256 KiB** (hard). Store larger data in S3 and pass a pointer |
| Execution history (Standard) | **25,000 events** (hard); start a new execution to continue |
| History retention (Standard) | **90 days** after close (can be reduced to 30) |
| Redrive window | **14 days** (Standard only) |
| Open executions (Standard) | 1,000,000 per account per Region |
| Inline Map concurrency | Up to **40** iterations |
| Distributed Map | Up to **10,000** parallel child executions; 1,000 open Map Runs |
| HTTP Task timeout | **60 s** |
| State machine definition | 1 MB |
| Versions / aliases | 1,000 versions, 100 aliases per state machine |
| `StartExecution` (Standard, large Regions) | 1,300 burst, 300/s refill; Express 6,000/6,000 |

---

## 4. States

| State | Purpose |
|---|---|
| **Task** | Do work: call Lambda, an AWS service, an HTTPS API, an activity or a child workflow |
| **Choice** | Branch on input values (if/else, switch) |
| **Parallel** | Run fixed branches at the same time; waits for all |
| **Map** | Run the same steps for each item in a list (Inline or Distributed) |
| **Wait** | Pause for seconds or until a timestamp |
| **Pass** | Pass or reshape data; useful for testing |
| **Succeed / Fail** | End the execution successfully or with an error and cause |

- **Task fields to know:** `TimeoutSeconds` (task timeout), `HeartbeatSeconds` (fail if the worker stops sending heartbeats), `Retry`, `Catch`.
- A **state machine-level `TimeoutSeconds`** sets a global timeout for the whole execution.

---

## 5. Service integrations and the three patterns

- **Optimized integrations** (e.g. Lambda, Bedrock, AgentCore, SageMaker, Glue, ECS, Batch, DynamoDB, SNS, SQS, EventBridge, API Gateway, Athena, EMR, CodeBuild, Step Functions itself) handle parameters and outputs for you.
- **AWS SDK integrations** call almost any API of **400+ services** (`arn:aws:states:::aws-sdk:service:action`).
- **HTTP Task** (`arn:aws:states:::http:invoke`): call any HTTPS API; credentials come from an **EventBridge connection** (backed by Secrets Manager).

| Pattern | Resource suffix | Behavior | Workflow types |
|---|---|---|---|
| **Request Response** | (none) | Call the API and move on as soon as it responds | Standard and Express |
| **Run a Job** | **`.sync`** | Start a job and **wait for it to finish** (e.g. Glue job, SageMaker training, Bedrock model customization, ECS task, child workflow) | Standard only |
| **Wait for Callback** | **`.waitForTaskToken`** | Pass a **task token** (`$$.Task.Token`) to a service and **pause** until someone calls `SendTaskSuccess` or `SendTaskFailure` with that token | Standard only |

- Callback use cases: **human approval**, waiting on external systems, SQS-based workers. Add **`HeartbeatSeconds`** so a lost token doesn't hang the workflow for a year.

---

## 6. Bedrock and AgentCore integrations

- **Bedrock optimized integration:**
  - **`bedrock:invokeModel`** (Request Response): `ModelId`, `Body` (the model's native JSON, up to **256 KiB**), `ContentType`, `Accept`.
  - Step Functions-only fields: **`Input.S3Uri`** reads a large prompt from S3 (use instead of `Body`), and **`Output.S3Uri`** writes the response to S3 and returns only a reference. These are how you get past the 256 KiB limit.
  - **`bedrock:createModelCustomizationJob`** with `.sync` to wait for fine-tuning to finish.
  - Other Bedrock APIs (Converse, Retrieve, `ApplyGuardrail`, batch jobs…) through **AWS SDK integrations**.
- **AgentCore `invokeHarness`** (`arn:aws:states:::bedrockagentcore:invokeHarness`): runs a managed agent (model, tools, memory) as one step.
  - Request Response only. Returns a Converse-shaped final assistant message (text only), stop reason, and token usage summed over all turns.
  - Reuse `RuntimeSessionId` to continue a conversation. The step times out after **15 minutes**, but the harness keeps running; stopping the execution doesn't stop the harness.
- **Workflows as agent tools:** expose a state machine as **MCP tools through AgentCore Gateway**. The agent decides *when* to run it and with what input; the workflow fixes *which steps* run and records them in history. No Lambda needed.

---

## 7. Data flow: variables, JSONata and JSONPath

- **JSONata** (`QueryLanguage: "JSONata"`, recommended for new workflows): expressions in `{% ... %}`, using `Arguments` (input to the task) and `Output`. Built-in functions such as `$uuid()`.
- **Variables:** `Assign` stores values (up to 256 KiB per state) that later states read with `$name`, so you don't have to pass data through every state's output.
- **JSONPath** (classic): `InputPath` → `Parameters` → task → `ResultSelector` → `ResultPath` → `OutputPath`. **`ResultPath`** controls where the result goes (e.g. keep the original input and add the error under `$.error`).
- **Context object** (`$$`): execution ID, start time, state name, and **`$$.Task.Token`** for callbacks.
- **Intrinsic functions** (JSONPath): `States.Format`, `States.StringToJson`, `States.Array`, `States.UUID`, `States.MathAdd` and others.

---

## 8. Error handling

- Errors: `States.ALL` (wildcard; must be alone and last), `States.TaskFailed`, **`States.Timeout`**, **`States.HeartbeatTimeout`**, `States.DataLimitExceeded` (payload over 256 KiB; not caught by `States.ALL`), `States.Permissions`, `States.Http.Socket`, plus Lambda and service errors such as `Lambda.TooManyRequestsException`.
- **`Retry`** (on Task, Parallel, Map): `ErrorEquals`, `IntervalSeconds` (default 1), `MaxAttempts` (default **3**; 0 = never), `BackoffRate` (default **2.0**), `MaxDelaySeconds` (cap) and `JitterStrategy` (`FULL` to spread retries). Retry **throttling** errors from Bedrock or Lambda this way.
- **`Catch`**: route to a fallback state after retries are exhausted, with `ResultPath` to keep the error details. Use it for **fallback models**, notifications, compensation steps (saga pattern) and **circuit breakers**.
- Errors in a child workflow surface in the parent as a task failure.

---

## 9. Map state: Inline vs Distributed

| | **Inline** (default) | **Distributed** |
|---|---|---|
| Input | A JSON array in the state input | JSON array, or **items read from S3** (CSV, JSON, JSONL, Parquet, S3 object lists, Athena manifests) via `ItemReader` |
| Concurrency | Up to **40** | Up to **10,000** child executions |
| History | Shares the parent's 25,000-event history | Each child has its own history |
| Extras | — | `ItemBatcher` (batch items per child), `ResultWriter` (results to S3), `ToleratedFailurePercentage`/`Count`, Map Run redrive |
| Workflow type | Standard or Express | Parent must be **Standard** (children can be Express) |

- GenAI use: **embed or classify millions of documents** in S3, run large evaluation datasets, or batch-process prompts with controlled concurrency (`MaxConcurrency`) to stay under model quotas.

---

## 10. Starting, nesting and redriving executions

- **Start from:** API Gateway (sync Express for request/response APIs), **EventBridge rules** (e.g. S3 upload events), **EventBridge Scheduler**, SDK/CLI `StartExecution`, another state machine, or AgentCore Gateway (agent tools).
- **Nested workflows:** a Task calls `states:startExecution` (`.sync` to wait for the child's result, `.waitForTaskToken` for callbacks). Splits big workflows and mixes Standard and Express.
- **Continue as new:** to avoid the 25,000-event history limit, start a fresh execution with the current state.
- **Redrive** (Standard, within **14 days**): restart a failed, aborted or timed-out execution **from the failed step** with the same input; successful steps aren't re-run. Distributed Map Runs can also be redriven.

---

## 11. Versions, aliases and deployment

- A **version** is an immutable, numbered snapshot of the state machine; an **alias** points to **up to two versions** with traffic weights.
- Shift traffic gradually (canary or linear) between versions behind an alias, and roll back by repointing the alias. Executions started without a version or alias use the latest revision.
- **TestState API:** test a single state (with mocked service responses) without deploying, for unit tests in CI/CD.

---

## 12. Security and monitoring

- **Security:** least-privilege **execution role** (the console generates scoped policies), resource-based access through IAM, **KMS customer managed keys** for state machine data, logs and activities, and **VPC endpoints** (PrivateLink) for private API access.
- **CloudWatch metrics:** `ExecutionsStarted`, `ExecutionsSucceeded`, `ExecutionsFailed`, `ExecutionsTimedOut`, `ExecutionThrottled`, `ExecutionTime`, plus per-service-integration metrics. A metrics dashboard is in the console.
- **CloudWatch Logs:** execution history logging (levels ALL, ERROR, FATAL, OFF; optionally include data). **Required to see Express history.**
- **X-Ray** tracing across the workflow and integrated services.
- **EventBridge** events on execution status changes (e.g. alert on `FAILED` or `TIMED_OUT`). **CloudTrail** for API calls.

---

## 13. GenAI patterns

| Pattern | Design |
|---|---|
| **Prompt chaining** | Task (InvokeModel) → Task (InvokeModel) → …, each building on the last; Choice states as quality gates |
| **Parallel analyses** | **Parallel** state runs several model calls (e.g. summary, sentiment, risk) at once, then a step merges them |
| **Human-in-the-loop approval** | Model output → Choice on a risk or confidence score → **`.waitForTaskToken`** task that sends `$$.Task.Token` to a reviewer (email, portal) → API Gateway + Lambda calls **`SendTaskSuccess`/`SendTaskFailure`** |
| **ReAct-style loop** | Task (model decides) → Task (tool) → Choice (done? loop count?) → back to the model, with **Fail** for unsafe outcomes and DynamoDB for loop or circuit-breaker state |
| **Model fallback / circuit breaker** | `Retry` with backoff and jitter on throttling → `Catch` → call a fallback model or return a degraded answer; track failures in DynamoDB |
| **Large prompts or documents** | Store in S3; pass **`Input.S3Uri`** / **`Output.S3Uri`** in the Bedrock integration |
| **Bulk processing** | **Distributed Map** over S3 objects to embed, classify or evaluate at scale, with `MaxConcurrency` to respect quotas |
| **ML and fine-tuning pipelines** | Glue/Processing (`.sync`) → `CreateModelCustomizationJob.sync` → evaluation → approval → deploy |
| **Agent as a step** | AgentCore **`invokeHarness`** inside a deterministic workflow (e.g. ticket triage), followed by validation and approval states |
| **Workflow as an agent tool** | Expose the state machine through **AgentCore Gateway** so agents run fixed, auditable procedures |
| **Synchronous GenAI API** | API Gateway → **Synchronous Express** workflow → result (must finish within API Gateway's timeout) |

---

## 14. Exam cues and traps

- **"Human approval", "wait days", "auditable history", "exactly-once"** → **Standard** workflow with **`.waitForTaskToken`**. Express can't do callbacks or `.sync` and stops at 5 minutes.
- **"High volume, short, idempotent event processing"** → **Express**.
- **"Payload larger than 256 KiB"** → store it in **S3** and pass a reference (`Input.S3Uri` for Bedrock). Don't try to raise the limit.
- **"Global timeout for the whole workflow"** → state machine **`TimeoutSeconds`**. **"Worker might die silently"** → **`HeartbeatSeconds`**.
- **"Retry transient model throttling"** → `Retry` with `BackoffRate`, `MaxDelaySeconds` and `JitterStrategy`. **"Fall back to another model"** → `Catch`.
- **"Run analyses concurrently, then branch on risk"** → **Parallel + Choice + Retry**.
- **"Process millions of S3 objects"** → **Distributed Map** (Inline is capped at 40 and shares history).
- **"Wait for a Glue job or training job to finish"** → `.sync` integration, not polling loops.
- **"Call a third-party HTTPS API"** → HTTP Task with an EventBridge connection, no Lambda needed.
- **"Restart a failed run from where it broke"** → **redrive** (Standard, 14 days).
- **Flows vs Step Functions:** Bedrock Flows for prompt chains maintained visually; **Step Functions** for retries, parallelism, execution history, human approvals and long waits.
- **Don't make the model the only controller of a workflow.** Keep deterministic steps in Step Functions and let the model handle reasoning within them.
