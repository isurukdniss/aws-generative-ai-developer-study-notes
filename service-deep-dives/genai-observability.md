# GenAI Observability on AWS: Deep-Dive Notes

How to monitor, trace, log, audit and evaluate generative AI workloads on AWS, written from the Amazon Bedrock User Guide (Monitoring chapter), the Amazon Bedrock AgentCore Developer Guide (Observability) and the Amazon CloudWatch User Guide (Generative AI observability, Transaction Search, Application Signals, CloudWatch Omni) (checked December 2026).

> **Recent changes to know about**
> - **CloudWatch Omni** is a newer CloudWatch experience that puts agent tracing, sessions, topology, **evaluations, datasets, experiments** and **agent cost** in one web UI, plus an **IDE extension** (VS Code, Kiro, Cursor). The classic CloudWatch console views (**GenAI Observability**: Model Invocations + Bedrock AgentCore) still exist.
> - **AI Inference Insights** (Omni) and **Accelerated Compute Insights** (CloudWatch console, EKS only) monitor **self-hosted vLLM** on GPUs: engine metrics + NVIDIA DCGM accelerator metrics.
> - **OTPS (output tokens per second)** is now documented as the way to tell a model slowdown from longer outputs when `InvocationLatency` rises.
> - **The X-Ray SDKs are in maintenance mode** (since February 25, 2026). New instrumentation should use **OpenTelemetry / ADOT**.
> - **Model invocation logging only covers the `bedrock-runtime` endpoint**, including the OpenAI-compatible Chat Completions and Responses APIs there. Calls through `bedrock-mantle` are not captured.
> - **Bedrock Agents (classic)** is closed to new customers from July 30, 2026. For new agents, use AgentCore and its OTel-based observability. The classic `InvokeAgent` metrics still appear on the exam.

---

## Contents

1. [The observability stack at a glance](#1-the-observability-stack-at-a-glance)
2. [Bedrock runtime metrics (CloudWatch)](#2-bedrock-runtime-metrics-cloudwatch)
3. [Diagnosing latency: TTFT, OTPS and quotas](#3-diagnosing-latency-ttft-otps-and-quotas)
4. [Model invocation logging](#4-model-invocation-logging)
5. [Knowledge base, Guardrails and Agents monitoring](#5-knowledge-base-guardrails-and-agents-monitoring)
6. [CloudTrail auditing](#6-cloudtrail-auditing)
7. [EventBridge job events](#7-eventbridge-job-events)
8. [Tracing: OpenTelemetry, ADOT, X-Ray and Transaction Search](#8-tracing-opentelemetry-adot-x-ray-and-transaction-search)
9. [AgentCore Observability](#9-agentcore-observability)
10. [CloudWatch GenAI Observability and CloudWatch Omni](#10-cloudwatch-genai-observability-and-cloudwatch-omni)
11. [Quality monitoring: evaluations](#11-quality-monitoring-evaluations)
12. [Cost observability](#12-cost-observability)
13. [Self-hosted model and SageMaker monitoring](#13-self-hosted-model-and-sagemaker-monitoring)
14. [Security and privacy of telemetry](#14-security-and-privacy-of-telemetry)
15. [GenAI observability patterns](#15-genai-observability-patterns)
16. [Exam cues and traps](#16-exam-cues-and-traps)

---

## 1. The observability stack at a glance

| Question you're answering | Tool | Where data lands |
|---|---|---|
| How many calls, how slow, how many tokens, throttles? | **CloudWatch metrics** (`AWS/Bedrock` namespace) | CloudWatch Metrics (free, automatic) |
| What exactly was the prompt and the response? | **Model invocation logging** (off by default) | CloudWatch Logs and/or S3 |
| Who called which API, when, from where? | **CloudTrail** | CloudTrail trail / Lake |
| Which step of the request was slow or failed? | **Tracing**: OpenTelemetry/ADOT → X-Ray + **Transaction Search** | `aws/spans` log group, X-Ray trace summaries |
| What did my agent do: tool calls, memory, model calls? | **AgentCore Observability** (OTel) | CloudWatch Logs/metrics, shown in **GenAI Observability** |
| Is the answer any good? Hallucinating? | **AgentCore Evaluations** / Bedrock evaluation jobs / CloudWatch Omni evaluations | Evaluation results + CloudWatch metrics |
| What does each agent/team/tenant cost? | **Application inference profiles** + cost allocation tags; **Agent cost** view; token metrics | Cost Explorer / CUR, CloudWatch |
| When did my batch or fine-tuning job finish? | **EventBridge** state-change events | EventBridge rules → SNS/Lambda/Step Functions |
| Is someone abusing my models or stealing credentials? | **GuardDuty** (AI Protection reads CloudTrail data events for Bedrock, AgentCore, SageMaker) | GuardDuty findings |

**Three pillars for agents** (AgentCore wording): *tracing and telemetry*, *metrics and monitoring*, *audit logging*.

---

## 2. Bedrock runtime metrics (CloudWatch)

Published automatically in the **`AWS/Bedrock`** namespace for every model call. No setup needed.

| Metric | Meaning |
|---|---|
| `Invocations` | Successful requests (Converse, ConverseStream, InvokeModel, InvokeModelWithResponseStream) |
| `InvocationLatency` | Time from request received to **last** token produced (ms) |
| `TimeToFirstToken` | Time to the **first** token. **Streaming operations only** (ConverseStream, InvokeModelWithResponseStream) |
| `InvocationClientErrors` | 4xx errors (validation, access denied, ...) |
| `InvocationServerErrors` | 5xx errors on the AWS side |
| `InvocationThrottles` | Throttled requests. **Throttled requests count as neither invocations nor errors** |
| `InputTokenCount` / `OutputTokenCount` | Tokens in and out |
| `CacheReadInputTokenCount` / `CacheWriteInputTokenCount` | Prompt caching hits and writes. Check cache reads to prove caching works |
| `EstimatedTPMQuotaUsage` | Estimated tokens-per-minute quota consumption, including output-token burndown. Alarm before you hit the quota |
| `OutputImageCount` | Images generated |
| `LegacyModelInvocations` | Calls to legacy models. Find workloads you must migrate |

**Dimension:** `ModelId`. Errors that occur **before a model is resolved** (bad model ID, auth failures) have **no ModelId**, so query the metric **without the dimension** to see every error.

Other namespaces you will meet:

| Namespace | What |
|---|---|
| `AWS/Bedrock` | Runtime model metrics (above) and Guardrails metrics |
| `AWS/Bedrock/Agents` | Classic Bedrock Agents (`InvokeAgent`) |
| `AWS/Bedrock/KnowledgeBases` | Knowledge base metrics (no retrieval latency metric: use tracing) |
| `AWS/Bedrock-AgentCore` | AgentCore Runtime, Memory, Gateway, Identity, built-in tools |
| `AWS/SageMaker` | SageMaker endpoints (`ModelLatency`, `OverheadLatency`, `Invocation4XXErrors`, ...) |

---

## 3. Diagnosing latency: TTFT, OTPS and quotas

An inference has two stages:

- **Prefill**: reads the whole prompt in one pass and makes the first token. Drives **TTFT**, scales with **input** length.
- **Decode**: makes one token per pass. Scales with **output** length.

```
InvocationLatency = TimeToFirstToken + (OutputTokenCount / OTPS) × 1000
OTPS              = OutputTokenCount / (InvocationLatency − TimeToFirstToken) × 1000
```

Build OTPS with **CloudWatch metric math** and alarm on it.

| Symptom | Likely cause | Fix |
|---|---|---|
| Latency up, **OTPS stable**, output tokens up | Longer responses (new system prompt, model update) | Set `maxTokens`, tighten the prompt, ask for concise output |
| Latency up, **TTFT up**, OTPS stable | Longer prompts / big RAG context | Prompt caching, fewer/shorter chunks, rerank then trim |
| **OTPS drops** | Service-side throughput change | Alarm on this; try cross-Region inference, a different service tier, provisioned throughput |
| `InvocationThrottles` rising | TPM/RPM quota | Retry with exponential backoff + jitter, cross-Region inference profile, request quota increase, watch `EstimatedTPMQuotaUsage` |
| Users complain of "slowness" in a chat UI | Waiting for whole response | Use **streaming** (ConverseStream) and watch **TTFT** |

> **Trap:** `TimeToFirstToken` doesn't exist for non-streaming calls, so you can't compute OTPS for `Converse`/`InvokeModel` traffic.

---

## 4. Model invocation logging

Captures the **full request, response and metadata** of model calls in an account and Region.

| Fact | Detail |
|---|---|
| Default | **Disabled**. Turn on in Bedrock **Settings** or with `PutModelInvocationLoggingConfiguration` |
| Operations logged | `Converse`, `ConverseStream`, `InvokeModel`, `InvokeModelWithResponseStream` (and OpenAI-compatible APIs on `bedrock-runtime`) |
| Not logged | Calls through `bedrock-mantle` |
| Destinations | **CloudWatch Logs** and/or **S3**, in the **same account and Region** |
| Size limit | Bodies up to **100 KB** go in the log record. **Larger bodies and binary data go to S3** (under the data prefix) |
| Data types | Choose text, image, embedding, video. Converse images/documents are logged to **S3** |
| Retention | Kept until you delete the logging configuration (set log group retention / S3 lifecycle yourself) |
| Permissions | Bedrock needs a role (CloudWatch) or bucket policy (S3) with `aws:SourceAccount`/`aws:SourceArn` conditions. SSE-KMS needs `kms:GenerateDataKey` for `bedrock.amazonaws.com`. Bucket ACLs must be disabled |
| Filtering | Add **`requestMetadata`** key-value pairs to Converse calls (tenant, feature, user) and filter logs on them |

Analyse logs with **CloudWatch Logs Insights** (CloudWatch) or **Athena** (S3). Mask PII with **CloudWatch Logs data protection policies**.

> **Trap:** Invocation logging ≠ CloudTrail. CloudTrail records *that* `InvokeModel` was called; **only invocation logging records the prompt and completion**.

---

## 5. Knowledge base, Guardrails and Agents monitoring

### Knowledge bases

| Signal | How |
|---|---|
| **Ingestion logs** | Vended log delivery: `PutDeliverySource` with the KB ARN and `logType = APPLICATION_LOGS`, then a delivery destination (**CloudWatch Logs, S3 or Firehose**). Shows the status of **each file** in an ingestion job (why a document failed or was skipped) |
| Permission | `bedrock:AllowVendedLogDeliveryForResource` |
| Not supported | Structured data stores and Kendra GenAI Index KBs |
| Retrieval latency / quality | No KB latency metric: use **tracing** (X-Ray/OTel spans) and **RAG evaluation** jobs (context relevance, coverage, faithfulness) |

### Guardrails (`AWS/Bedrock`)

| Metric | Meaning |
|---|---|
| `Invocations`, `InvocationLatency`, `InvocationClientErrors`/`ServerErrors`/`Throttles` | `ApplyGuardrail` health |
| **`InvocationsIntervened`** | How often the guardrail **blocked or masked**. Alarm on spikes (attack) or zero (misconfigured) |
| `TextUnitCount` | Text units consumed (drives cost) |
| `FindingCounts`, `TotalFindings`, `Latency` | **Automated Reasoning** checks |

Dimensions: `GuardrailArn` + `GuardrailVersion`, **`GuardrailContentSource`** (`Input`/`Output`), **`GuardrailPolicyType`** (Content, Topic, Word, SensitiveInformation, ContextualGrounding). So you can see, for example, "contextual grounding interventions on output".

Guardrail **trace** (`trace: enabled` in Converse) shows which policy fired on a single request.

### Classic Bedrock Agents (`AWS/Bedrock/Agents`)

`InvocationCount`, `TotalTime`, `TTFT` (streaming), `InvocationThrottles`, client/server errors, **`ModelLatency`**, `ModelInvocationCount`, model throttles/errors, `InputTokenCount`, `OutputTokenCount`. Dimensions: `Operation`, `ModelId`, `AgentAliasArn`.

For a single request, `enableTrace` on `InvokeAgent` returns **pre-processing, orchestration (rationale, action group calls, KB lookups), post-processing and guardrail traces**.

---

## 6. CloudTrail auditing

| Event type | Bedrock operations |
|---|---|
| **Management events** (logged by default) | Control plane (create KB, create guardrail, ...) **and** `InvokeModel`, `InvokeModelWithResponseStream`, `Converse`, `ConverseStream` |
| **Data events** (must enable, extra cost, advanced event selectors) | `InvokeModelWithBidirectionalStream`, async invoke (`StartAsyncInvoke`, `GetAsyncInvoke`) → resource types `AWS::Bedrock::Model`, `AWS::Bedrock::AsyncInvoke`. **`InvokeAgent`** → `AWS::Bedrock::AgentAlias`. **`InvokeInlineAgent`** → `AWS::Bedrock::InlineAgent`. Data event resource types also exist for `KnowledgeBase`, `FlowAlias`, `Guardrail` and `Prompt` |
| AgentCore | Gateway and Agent Registry API activity; Gateway **data events** can be enabled per resource |

CloudTrail **does not contain prompt or response content**. Use **CloudTrail Lake** or Athena for queries such as "which role invoked Claude from an unknown IP".

**GuardDuty AI Protection** analyses these CloudTrail events for Bedrock, AgentCore and SageMaker (e.g. credential misuse, guardrail removal, unusual model access).

---

## 7. EventBridge job events

Bedrock sends **state-change events** (best effort, near real time) for:

- **Model customization jobs** (fine-tuning, continued pre-training, distillation)
- **Batch inference jobs**
- **Bedrock Data Automation jobs** (created, succeeded, failed)

Use a rule → SNS / Lambda / Step Functions to react, instead of polling `GetModelCustomizationJob` / `GetModelInvocationJob` (saves API rate limit). Receiving AWS events is free.

---

## 8. Tracing: OpenTelemetry, ADOT, X-Ray and Transaction Search

| Concept | Meaning |
|---|---|
| **Trace** | One unit of work: a request through services, or **one agent run** |
| **Span** | One step: model call, tool call, retrieval, service call. Has timing, inputs/outputs, attributes; spans nest |
| **Session** | Related traces of one conversation / user interaction (multi-turn) |
| **OpenTelemetry (OTel)** | Open standard for traces, metrics, logs. **GenAI semantic conventions** (`gen_ai.operation.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, ...) |
| **ADOT** | AWS Distro for OpenTelemetry. Auto-instruments Bedrock calls and popular frameworks (Strands, LangChain, LangGraph, CrewAI, OpenAI Agents, Vercel AI SDK) |
| **X-Ray** | AWS tracing backend; service map, trace analytics. **X-Ray SDK is in maintenance mode → use OTel/ADOT** |

### Transaction Search

- Ingests **100% of spans as structured logs** in the **`aws/spans`** log group (OTel semantic format, W3C trace IDs). No broken traces; traces up to **10,000 spans**.
- **Indexes a percentage** of spans as **trace summaries** in X-Ray for search and analytics.
- Search on **any span attribute** (customer ID, session ID, model ID).
- Because spans are logs, you can use **metric filters**, **subscription filters**, and **data masking** on them.
- **Prerequisite for AgentCore Observability and CloudWatch Omni agent tracing.** Traces sent before you enable it aren't searchable.

### Instrumenting an agent outside AgentCore (Lambda, ECS, EKS, EC2)

1. Enable **Transaction Search** in the account/Region.
2. Install ADOT (Python: `aws-opentelemetry-distro`, run with `opentelemetry-instrument`).
3. Set env vars, e.g. `AGENT_OBSERVABILITY_ENABLED=true`, `OTEL_PYTHON_CONFIGURATOR=aws_configurator`, `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`, `OTEL_EXPORTER_OTLP_TRACES_HEADERS=x-aws-log-group=...,x-aws-log-stream=...`.
4. Give the compute role **`AWSXrayWriteOnlyAccess`**.

On **AgentCore Runtime the runtime exports traces for you**.

### Application Signals

APM for services. For Bedrock calls it generates **metrics and correlated spans per Model ID, Guardrail ID, Knowledge Base ID and Agent ID**, plus OTel GenAI attributes (tokens, stop reason). It helps with model configuration errors, model cost, latency and **stop reasons** (e.g. `max_tokens` truncation). Also gives SLOs on latency/availability.

---

## 9. AgentCore Observability

| Feature | Detail |
|---|---|
| Format | **OpenTelemetry-compatible** traces, metrics, logs, so it can feed Datadog, Dynatrace, Langfuse, etc. as well as CloudWatch |
| Built-in metrics (no code) | **Runtime** (sessions, invocations, latency, errors, throttles, CPU/memory), **Gateway**, **Memory**, **Identity**, built-in tools (Browser, Code Interpreter) |
| Memory | Also emits **spans and logs** if you enable them |
| Custom | Instrument your agent code with ADOT for extra spans, custom metrics and logs |
| Storage | All in **CloudWatch**; viewed on the AgentCore observability page or CloudWatch **GenAI Observability → Bedrock AgentCore** |
| Views | Agents → **Sessions** → **Traces** → **Spans** (trajectory: each LLM call, tool call, memory read, with inputs/outputs and timing), error breakdowns, custom span metrics |
| Setup | Enable **Transaction Search** once per account, enable observability on the resource (log delivery for Memory/Gateway), add ADOT to the agent (`AGENT_OBSERVABILITY_ENABLED=true`) |
| Cross-account | Monitor agents across accounts with CloudWatch **cross-account observability** |
| Agents anywhere | Agents on Lambda, ECS, EKS, EC2 or other clouds show up too if they send OTel spans to CloudWatch |

**Session ID** propagation (`runtimeSessionId`, OTel baggage `session.id`) is what lets you group traces into a conversation. Without it, multi-turn debugging is hard.

---

## 10. CloudWatch GenAI Observability and CloudWatch Omni

### CloudWatch console: Generative AI observability

Works with Strands, LangChain and LangGraph. Two pre-built views:

1. **Model Invocations**: usage, token consumption (total, per query, input/output), latency (avg, **P90, P99**), errors and throttles, plus a curated **invocation logs table** with the input and output of each call (needs invocation logging). Works for any model used for inference in Bedrock.
2. **Bedrock AgentCore**: **Agent view** (agents/endpoints, sessions, traces, error rate, throttle rate), Runtime, Memory, Built-in tools, Gateways, Identity; drill into **sessions view**, **traces view** (trajectory, span timeline), and **Evaluations**.

Integrates with Application Signals, Alarms, Dashboards, Logs Insights and Logs data protection.

### CloudWatch Omni (newer experience)

| Feature | What it does |
|---|---|
| **Agent traces / sessions / topology** | Debug runs, follow multi-turn conversations, see which components call which |
| **Evaluations** | Built-in and custom evaluators, including open-source **DeepEval** and **AutoEval** evaluators; **online evaluations** in production |
| **Datasets & experiments** | Build datasets from real runs, compare prompt/model changes (prompt playground) and get a verdict |
| **Agent cost** | Estimated cost by agent, model, session or attribute (see §12) |
| **IDE extension** | VS Code, Kiro, Cursor: instrument locally, test, manage prompts, run experiments |
| **AI Inference Insights** | Self-hosted vLLM on ECS/EKS (see §13) |

Instrument with an AI coding assistant (Omni skills), the IDE extension, or manually.

---

## 11. Quality monitoring: evaluations

| Option | When |
|---|---|
| **AgentCore Evaluations, online** | Continuous scoring of **sampled live sessions/traces** with built-in (helpfulness, correctness, faithfulness, harmfulness, tool selection/parameter accuracy, goal success, ...) or custom (LLM-as-a-judge or code) evaluators. Results appear in CloudWatch **Evaluations** dashboard at session, trace and span level; **set alarms on scores** |
| AgentCore Evaluations, on-demand / batch | Test a change against a set of sessions or a dataset before release |
| **Bedrock model evaluation jobs** | Compare models: automatic (accuracy, robustness, toxicity), **LLM-as-a-judge**, or human workers |
| **Bedrock RAG evaluation** | Retrieval only (context relevance, coverage) or retrieve-and-generate (correctness, completeness, faithfulness/hallucination, citation precision) |
| CloudWatch Omni evaluations / experiments | DeepEval/AutoEval evaluators, datasets from production, A/B experiments |
| Guardrails metrics | `InvocationsIntervened` by policy type as a safety signal; contextual grounding catches hallucination at runtime |
| User feedback | Log thumbs up/down with session ID as span attributes or custom metrics |

> **Pattern:** quality regression in production → find low-scoring sessions in the Evaluations dashboard → open the trace → see the bad tool call / retrieval → fix → re-run evaluation on a dataset → ship.

---

## 12. Cost observability

| Need | How |
|---|---|
| Cost per team / app / tenant for on-demand model use | **Application inference profiles** with **cost allocation tags** → Cost Explorer / CUR |
| Token usage per model | `InputTokenCount`/`OutputTokenCount` metrics by `ModelId` |
| Token usage per tenant/user | `requestMetadata` in invocation logs + Logs Insights; or span attributes |
| Cost per agent, session, model | **Agent cost** view (Omni) / AgentCore agent cost visibility: estimate at **list price** (not your bill) of model calls, evaluations and AgentCore resources |
| Prompt caching savings | `CacheReadInputTokenCount` vs `CacheWriteInputTokenCount` |
| Budgets | AWS Budgets alerts on tags; CloudWatch alarms on token metrics |

**Agent cost requirements:** a **CLIENT** span for each model call with `gen_ai.operation.name` (chat, text_completion, generate_content, embeddings), the Bedrock model ID, and token counts.

- Spans dropped by **sampling add no cost**.
- Two libraries both recording the same call as CLIENT spans **double count**. Disable one (e.g. `OTEL_PYTHON_DISABLED_INSTRUMENTATIONS`).
- To group by an attribute (tenant, feature), write it **on each model-call span**, not only on the root span.

---

## 13. Self-hosted model and SageMaker monitoring

| Workload | Monitoring |
|---|---|
| **vLLM on EKS/ECS** | **AI Inference Insights** (Omni, ECS + EKS) / **Accelerated Compute Insights** (console, EKS only). Engine metrics (`vllm:` prefix): request rate, token throughput, **TTFT**, end-to-end latency, **queue depth**, **KV cache usage**. GPU via **NVIDIA DCGM exporter**: utilization, memory, power, temperature. Fleet page ranked by **fault rate**, TTFT p95 |
| Setup on EKS | **CloudWatch Observability add-on** (`amazon-cloudwatch-observability`) with OTel Container Insights. No app code changes |
| **SageMaker endpoints** | CloudWatch `ModelLatency` (model only), `OverheadLatency` (SageMaker), `Invocations`, `Invocation4XX/5XXErrors`, CPU/GPU/memory utilization; **SageMaker Model Monitor** for data/model quality drift, bias and explainability (with Clarify); both closed to new customers since July 30, 2026; CloudWatch **SageMaker Insights** dashboards |
| Inference components | Per-component metrics and auto scaling on `InvocationsPerCopy` |

---

## 14. Security and privacy of telemetry

- Prompts and responses in logs and spans can hold **PII**. Use **CloudWatch Logs data protection policies** (mask/audit), Guardrails sensitive-information filters before logging, or exclude content from spans.
- Encrypt log groups and S3 buckets with **KMS**; restrict log access with IAM (separate from the app role).
- Invocation logging destinations must be in the **same account and Region**. Centralize with **cross-account observability** or S3 replication.
- Use **VPC endpoints** (PrivateLink) for Bedrock, CloudWatch Logs and X-Ray so telemetry stays private.
- CloudTrail → **GuardDuty AI Protection** for threat detection; **AWS Config** for configuration drift (e.g. invocation logging turned off).

---

## 15. GenAI observability patterns

| Scenario | Solution |
|---|---|
| Audit every prompt and response for compliance | **Model invocation logging** → S3 (KMS, Object Lock) + Athena; CloudWatch Logs with data protection for PII |
| "Who called the model?" | **CloudTrail** (management events for InvokeModel/Converse) |
| Agent gives wrong answers sometimes; find the step | **AgentCore Observability** traces/spans in CloudWatch GenAI Observability |
| Continuous quality score of production agent + alert on drop | **AgentCore Evaluations online** + CloudWatch alarm |
| RAG app slow: retrieval or generation? | OTel/X-Ray spans per step (retrieve vs model call) + TTFT/OTPS |
| Latency alarm without false positives from longer answers | **OTPS metric math** alarm |
| Approaching quota | Alarm on `EstimatedTPMQuotaUsage` / `InvocationThrottles` |
| Chargeback per business unit | **Application inference profiles + cost allocation tags** |
| Notify when fine-tuning or batch finishes | **EventBridge** rule → SNS |
| KB documents silently missing after sync | KB **APPLICATION_LOGS** ingestion logs |
| Guardrail suddenly blocking everything | `InvocationsIntervened` by `GuardrailPolicyType` + guardrail trace |
| Self-hosted Llama on EKS GPUs: saturation? | vLLM + DCGM metrics via CloudWatch Observability add-on (queue depth, KV cache, GPU util) |
| Agent on Lambda, not AgentCore, needs traces | ADOT + Transaction Search + `AWSXrayWriteOnlyAccess` |
| Use existing third-party APM | AgentCore OTel export to Datadog/Dynatrace/Langfuse etc. |

---

## 16. Exam cues and traps

| Cue | Answer |
|---|---|
| "log prompts and completions" | **Model invocation logging** (not CloudTrail) |
| "response body > 100 KB" / images | Goes to **S3** |
| "audit API calls / who invoked" | **CloudTrail** |
| "InvokeAgent calls not in CloudTrail" | They're **data events**: enable advanced event selectors for `AWS::Bedrock::AgentAlias` |
| "time to first token" | `TimeToFirstToken`, **streaming only** |
| "latency increased, is it the model or longer answers?" | **OTPS** = output tokens / (latency − TTFT) |
| "throttled requests count as errors?" | **No**: neither invocations nor errors; separate `InvocationThrottles` |
| "errors not showing per model" | Query metric **without ModelId** dimension |
| "prompt caching working?" | `CacheReadInputTokenCount` |
| "trace agent steps / tool calls" | **AgentCore Observability** (OTel) in CloudWatch GenAI Observability |
| "end-to-end tracing, 100% spans, search attributes" | **Transaction Search** (`aws/spans`) |
| "new tracing instrumentation" | **OpenTelemetry / ADOT**, not the X-Ray SDK (maintenance mode) |
| "monitor quality / hallucination in production continuously" | **AgentCore Evaluations (online)**, contextual grounding guardrail |
| "compare two models' quality" | **Bedrock model evaluation** (LLM-as-a-judge / human) |
| "cost per tenant/department" | **Application inference profiles** + tags |
| "notify when customization/batch job completes" | **EventBridge** |
| "KB ingestion failures per file" | KB **APPLICATION_LOGS** |
| "how often guardrail blocks" | **`InvocationsIntervened`** |
| "vLLM / GPU on EKS metrics" | CloudWatch Observability add-on → **Accelerated Compute / AI Inference Insights** |
| "SageMaker data drift" | **SageMaker Model Monitor** (closed to new customers since July 30, 2026; replacement: open-source SageMaker monitoring solutions + QuickSight + CloudWatch) |
| "detect credential misuse on Bedrock" | **GuardDuty** (AI Protection) |

**Traps**

- Invocation logging is **off by default** and **per Region**.
- Logging destinations must be in the **same account and Region**.
- CloudTrail has **no prompt content**; invocation logs have no "who from which IP" detail like CloudTrail.
- KB has **no retrieval latency metric**: trace it.
- `TimeToFirstToken` is **only for streaming**.
- Sampling drops spans → drops them from cost estimates too.
- `bedrock-mantle` calls are **not** in invocation logs.
- CloudWatch Evidently (feature flags/A-B) is **discontinued**: use AppConfig or Omni experiments for prompt/model A/B tests.
