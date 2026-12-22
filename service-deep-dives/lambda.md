# AWS Lambda Notes

> 🖼️ **Prefer pictures?** The [Lambda visual guide](../visual-guides/lambda.md) has diagrams of everything in these notes.

Study notes on **AWS Lambda** for the AIP-C01 exam, written from the [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) (checked December 2026). Lambda is the glue in most GenAI architectures on the exam: tools, orchestration, pre- and post-processing, ingestion and API backends.

> ⚠️ **Lambda changed after the exam was written.** The maximum timeout is now **30 minutes** (it was 15), and Lambda now has three compute types. Exam questions written earlier may still assume 15 minutes.

---

## Contents
1. [Lambda compute types](#1-lambda-compute-types)
2. [Limits to remember](#2-limits-to-remember)
3. [Configuration](#3-configuration)
4. [Invocation models](#4-invocation-models)
5. [Event source mappings: SQS, Kinesis, DynamoDB, Kafka](#5-event-source-mappings-sqs-kinesis-dynamodb-kafka)
6. [Concurrency, scaling and cold starts](#6-concurrency-scaling-and-cold-starts)
7. [HTTP access: function URLs, API Gateway and streaming](#7-http-access-function-urls-api-gateway-and-streaming)
8. [Durable functions](#8-durable-functions)
9. [Versions, aliases and deployment](#9-versions-aliases-and-deployment)
10. [Networking and security](#10-networking-and-security)
11. [Monitoring](#11-monitoring)
12. [Lambda in GenAI architectures](#12-lambda-in-genai-architectures)
13. [Exam cues and traps](#13-exam-cues-and-traps)

---

## 1. Lambda compute types

Lambda now offers three compute primitives. All run on Firecracker micro-VMs (except Managed Instances, below) with pay-per-use billing.

| | **Event Functions** (classic "Lambda function") | **Web Functions** (new, Oct 2026) | **MicroVMs** (new) |
|---|---|---|---|
| Best for | Event-driven and request-response work: APIs, data processing, automation | Web apps and API backends that serve HTTP directly | Per-user or per-job environments running user or **AI-generated untrusted code** |
| Programming model | A handler in a supported runtime | An HTTP server on a port (Node.js or Python web frameworks) | Any app: your own binaries, ports, OS capabilities |
| Duration | Up to **30 min** per invocation | Up to 15 min per HTTP request (default 30 s) | Up to **8 hours** per session, with suspend and resume |
| Concurrency per environment | 1 request at a time (multiple on Managed Instances) | Many concurrent requests | Many concurrent connections |
| Scaling | Automatic | Automatic, including to zero | You create, suspend, resume and terminate through the API |
| Pricing | Requests + GB-seconds | Requests + active CPU time + memory over the environment's life | Per second while running + snapshot storage while suspended |

- **Event Functions** is just the new name for the original function type. APIs (`CreateFunction`, `Invoke`), ARNs, IAM and CloudFormation (`AWS::Lambda::Function`) are unchanged.
- **Web Functions:** a Web Function holds immutable **revisions** and **endpoints**. An endpoint can split traffic between two revisions (canary or blue/green) and can be HomeRegion, MultiRegion (one global domain, latency-based routing) or PerRegion. Good for SSR and streaming LLM responses.
- **MicroVMs:** built from a Dockerfile into a snapshot; `run-microvm` starts one from the snapshot quickly, with its own HTTPS endpoint. Idle MicroVMs suspend and keep memory and disk state. Use cases: AI code-execution sandboxes, interactive dev environments, notebooks, security scanning, RL environments.

### Options for Event Functions
- **Lambda Managed Instances:** run Event Functions on EC2 instances in your account (latest Graviton, **GPU** and network-optimized types), with EC2 pricing (Savings Plans, Reserved Instances). You create a **capacity provider** (VPC, instance requirements, scaling); publishing a version launches 3 instances for AZ resiliency. **Multi-concurrent** execution environments (code must be thread-safe). Isolation uses containers on Nitro instances, not Firecracker. Async and event-source-mapping invocations can run **up to 90 minutes**. Best for steady, high-volume, predictable workloads.
- **Tenant isolation mode:** pass a tenant ID on invoke; Lambda only reuses an execution environment for the same tenant. Use it for multi-tenant SaaS that runs tenant-specific code or data, without one function per tenant.
- **SnapStart:** Lambda initializes the function when you **publish a version**, snapshots memory and disk, and resumes new environments from the snapshot (sub-second starts). Runtimes: **Java 11+, Python 3.12+, .NET 8+**. Doesn't work with provisioned concurrency, EFS, S3 Files, ephemeral storage over 512 MB, or `$LATEST`. Code that relies on unique state (random seeds, connections) must handle snapshot restore.

---

## 2. Limits to remember

| Item | Value |
|---|---|
| Timeout | Default **3 s**, max **1,800 s (30 min)**; 90 min for async/ESM on Managed Instances |
| Memory | **128 MB – 10,240 MB** in 1 MB steps. CPU scales with memory (**1,769 MB ≈ 1 vCPU**) |
| `/tmp` ephemeral storage | **512 MB – 10,240 MB**, encrypted at rest |
| Payload | **6 MB** sync request and response; **200 MB** streamed response; **1 MB** async |
| Streaming bandwidth | Uncapped for the first 6 MB, then 2 MB/s |
| Deployment package | 50 MB zipped (direct upload); **250 MB unzipped** including layers; container images **10 GB** |
| Layers | **5** per function, extracted to `/opt` |
| Environment variables | **4 KB** total |
| Concurrent executions | **1,000** per Region by default (raisable to tens of thousands); new accounts start lower |
| Scaling rate | **1,000 execution environments every 10 seconds per function** |
| Requests per second | 10 × concurrency (sync) |
| Code storage | 300 GB per Region (zip + layers), or use self-managed S3 code storage |
| ENIs per VPC | 3,000 (shared with other services) |
| Resource-based policy | 20 KB |

---

## 3. Configuration

- **Runtimes:** managed runtimes (Node.js, Python, Java, .NET, Ruby), OS-only runtimes for custom runtimes (`provided.al2023`), or **container images** (up to 10 GB, from ECR) when you need big dependencies such as ML libraries.
- **Architecture:** `x86_64` or **`arm64` (Graviton)**, which has better price-performance.
- **Environment variables:** always encrypted at rest with KMS (AWS managed key by default; a customer managed key for control over rotation). Store secrets in **Secrets Manager**, not environment variables; the **Parameters and Secrets Lambda Extension** caches them.
- **Layers:** share libraries and dependencies across functions (zip-based functions only; container images bake dependencies in).
- **Extensions:** add monitoring, security or config tools. **Internal** extensions run in the runtime process; **external** extensions run as a separate process and can keep running after the invocation. The **Telemetry API** streams logs, metrics and traces to extensions.
- **File systems:** **EFS** (shared, persistent, needs a VPC) or **S3 Files**, for large models or shared data.
- **Code signing:** AWS Signer profiles; Lambda rejects unsigned or tampered code.

---

## 4. Invocation models

| Model | How | Retries |
|---|---|---|
| **Synchronous** | `Invoke` (RequestResponse), API Gateway, ALB, function URLs, Cognito… The caller waits for the response | **None by Lambda.** The caller decides. API Gateway relays the error to the client |
| **Asynchronous** | `Invoke` with `Event` type, S3, SNS, EventBridge… Lambda queues the event and returns `202` | Function errors: **2 more attempts** (1 min, then 2 min apart). Throttles/5xx: retried **up to 6 hours** with backoff. Configurable max retries and event age |
| **Event source mapping (poller)** | Lambda polls SQS, Kinesis, DynamoDB Streams, MSK/Kafka, MQ, DocumentDB and invokes in batches | Streams: retry the whole batch until success or expiry. Queues: messages return after the visibility timeout |

- **Async failure handling:**
  - **Destinations** (on success or on failure): SQS, SNS, Lambda, EventBridge, and S3 (on failure only). Records include request and response details. FIFO queues/topics aren't supported.
  - **Dead-letter queue** (older): SQS or SNS, event content only.
  - Async events can arrive **more than once**, so make handlers **idempotent**.
  - Setting reserved concurrency to **0** sends new async events straight to the DLQ or on-failure destination.
- **Recursive loop detection:** Lambda stops a function after about **16** invocations in the same chain (for example function → SQS → same function) and notifies you. On by default, free.

---

## 5. Event source mappings: SQS, Kinesis, DynamoDB, Kafka

- Delivery is **at least once**: write idempotent code.
- **Batching:** `BatchSize` and `MaximumBatchingWindowInSeconds` (0–300 s). Lambda invokes when the batch is full, the window ends, or the payload reaches 6 MB.
- **Event filtering:** filter criteria on the mapping so only matching events invoke the function (saves cost).

### SQS
- Standard queues: batch size up to **10,000** (over 10 needs a batching window ≥ 1 s). FIFO: up to 10 (10,000 in provisioned mode).
- Set the queue's **visibility timeout to at least 6 × the function timeout**. Set the redrive policy's **`maxReceiveCount` to at least 5** before messages go to the DLQ.
- **`ReportBatchItemFailures`** returns only the failed message IDs (`batchItemFailures`), so successful messages aren't reprocessed.
- **Scaling:** up to **1,250** concurrent invokes by default; cap it with **maximum concurrency**, *or* use **provisioned mode** (dedicated pollers; up to 100,000 concurrent invokes, 3× faster scaling). The two can't be combined.
- Queue and function must be in the same Region (accounts can differ).

### Kinesis and DynamoDB Streams
- Records are processed **in order per shard**. A failing batch **blocks the shard** until it succeeds or expires.
- Controls: `BisectBatchOnFunctionError` (split the batch to isolate the bad record), `MaximumRetryAttempts`, `MaximumRecordAgeInSeconds`, **on-failure destination** (SQS, SNS, S3 for some sources), `ReportBatchItemFailures`.
- **`ParallelizationFactor`** up to **10** concurrent batches per shard. **Enhanced fan-out** for a dedicated read pipe per consumer. `TumblingWindowInSeconds` (up to 900) for stateful aggregation.
- Watch the **`IteratorAge`** metric for stalled or slow consumers.

---

## 6. Concurrency, scaling and cold starts

- **Concurrency** = requests per second × average duration (in seconds).
- **Reserved concurrency:** guarantees capacity for a function *and* caps it. Free. You can reserve up to the account limit minus **100** (kept for unreserved functions). Setting it to **0** stops the function from running.
- **Provisioned concurrency:** pre-initialized environments with no cold starts. **Costs extra.** Must target a **version or alias** (not `$LATEST`). Scale it on a schedule or by utilization with **Application Auto Scaling**.
- **Cold starts:** fix with provisioned concurrency (any runtime, costs money) or **SnapStart** (Java, Python, .NET; no extra provisioning). Keep packages small and initialize SDK clients outside the handler so warm starts reuse them.
- Over the limit → **throttling (HTTP 429)**. Sync callers get the error; async events are retried for up to 6 hours.

---

## 7. HTTP access: function URLs, API Gateway and streaming

| | **Function URL** | **API Gateway** |
|---|---|---|
| Setup | A dedicated HTTPS endpoint on a function or alias | Full API management |
| Auth | `AWS_IAM` or `NONE` (resource-based policy still applies) | IAM, Cognito, Lambda authorizers, API keys |
| Extras | None | Usage plans, throttling, caching, request validation, transformations, WAF, custom domains, WebSockets, private APIs, canary stages |
| Limits | Scales with function concurrency, no queuing (429 when exhausted) | 10,000 RPS / 5,000 burst default; **29 s** integration timeout for REST |

- **Response streaming** (`InvokeWithResponseStream`): send partial responses as they're generated for faster **time to first byte**, up to **200 MB**. Available through **function URLs** and the **API Gateway proxy integration**. Native on **Node.js** managed runtimes; other languages use a custom runtime or the **Lambda Web Adapter**. Ideal for streaming LLM tokens.
- **ALB** can also invoke Lambda synchronously (HTTP targets).

---

## 8. Durable functions

- Build **multi-step workflows that run for up to one year** in ordinary code (Node.js, Python, Java, .NET; Rust SDK too).
- **Steps** run business logic with built-in retries and checkpoints. **Waits** suspend execution **without compute charges** (human-in-the-loop, polling, delays). **Callbacks** let external systems resume the execution.
- **Checkpoint and replay:** after a wait or failure, Lambda re-runs the function from the start and **replays** completed steps from the checkpoint log. Code must be **deterministic** (no random numbers or current time outside steps).
- Executions can be paused, resumed, stopped (also in bulk) and deleted.
- Limits: 30,000 operations per execution, 1 MB per operation payload, 100 MB persisted per execution.
- **Durable functions vs Step Functions:** durable functions keep the workflow in your function's code; Step Functions defines it as a visual state machine with 200+ service integrations and execution history. Exam questions about auditable workflows and human approval usually expect **Step Functions**.

---

## 9. Versions, aliases and deployment

- **`$LATEST`** is the editable version. **Publishing** creates an immutable numbered version (code + configuration).
- **Aliases** point to a version (e.g. `prod` → v7). Event sources and callers should target aliases so you can roll forward and back without changing them.
- **Weighted aliases:** split traffic between **two published versions** (not `$LATEST`) for canaries.
- **CodeDeploy** automates traffic shifting on aliases: Canary (e.g. `LambdaCanary10Percent5Minutes`), Linear (e.g. `LambdaLinear10PercentEvery3Minutes`) or AllAtOnce, with **CloudWatch alarm rollback** and pre/post traffic hooks.
- Tooling: AWS SAM, CDK, CloudFormation, Infrastructure Composer.

---

## 10. Networking and security

- **Execution role:** the IAM role the function assumes (e.g. `bedrock:InvokeModel`). Managed policies: `AWSLambdaBasicExecutionRole` (logs), `AWSLambdaVPCAccessExecutionRole` (ENIs), `AWSLambdaSQSQueueExecutionRole`, and others.
- **Resource-based policy:** who may invoke the function (other accounts, S3, SNS, API Gateway, Bedrock Agents…).
- **VPC access:** attach to private subnets; Lambda uses **Hyperplane ENIs** shared across functions with the same subnets and security groups.
  - A VPC function has **no internet access** by default, even in a public subnet. Use a **NAT gateway** or **VPC endpoints** (e.g. a `bedrock-runtime` interface endpoint, an S3 gateway endpoint).
  - Lambda network connectors can now use service-managed Elastic IPs for outbound traffic without NAT (Web Functions and MicroVMs).
- **Encryption:** environment variables and `/tmp` encrypted at rest; customer managed KMS keys supported for variables and zip packages.
- **Governance:** code signing, IAM condition keys for VPC settings (`lambda:VpcIds`, `lambda:SubnetIds`), CloudTrail for API calls.

---

## 11. Monitoring

- **CloudWatch metrics:**
  - Invocations, `Errors`, `Duration`, `Throttles` (with sub-metrics for concurrency, CPU, memory and disk throttles), `ConcurrentExecutions`.
  - Async: `AsyncEventAge`, `DeadLetterErrors`, `DestinationDeliveryFailures`.
  - Streams: **`IteratorAge`**.
- **Logs:** CloudWatch Logs by default; also Firehose or S3. **JSON log format** enables **log-level filtering** (TRACE → FATAL) and easier Logs Insights queries.
- **Tracing:** **X-Ray** active tracing, or OpenTelemetry (ADOT). CloudWatch **Lambda Insights** and **Application Signals** for deeper metrics.
- **Powertools for AWS Lambda** (Python, Java, TypeScript, .NET): structured logging, metrics, tracing, idempotency and batch processing utilities.

---

## 12. Lambda in GenAI architectures

| Role | How Lambda is used |
|---|---|
| **Bedrock Agents action groups** | The Lambda handles tool calls, dispatching on `apiPath` + `httpMethod` (OpenAPI schema) or function name (function details) |
| **AgentCore Gateway targets** | Lambda functions exposed as MCP tools with a `toolSchema`; strip the `target___` prefix from the tool name |
| **Knowledge Base custom chunking** | A custom transformation Lambda at `POST_CHUNKING` writes chunks and per-chunk metadata via an intermediate S3 bucket |
| **KB freshness** | S3 event or EventBridge → Lambda → `StartIngestionJob` |
| **Bedrock Flows** | Lambda function nodes for custom logic |
| **Pre/post-processing** | Comprehend PII redaction, `ApplyGuardrail`, prompt assembly, output validation |
| **Model adapter** | API Gateway → Lambda adapter + **AppConfig** for model routing without redeploys |
| **Streaming chat** | Response streaming through a function URL or API Gateway REST `STREAM` mode with `ConverseStream` |
| **Step Functions tasks** | Tools in ReAct loops, approval callbacks (`SendTaskSuccess`) |
| **Evaluation** | Lambda graders for reinforcement fine-tuning; code-based evaluators in AgentCore Evaluations |
| **AI code sandboxes** | **Lambda MicroVMs** (or AgentCore Code Interpreter) for untrusted AI-generated code |

- **When not to use Lambda:** hosting large models (use Bedrock, SageMaker or ECS/EC2 with GPUs; or Managed Instances with GPU types), very long workloads (Step Functions, durable functions, ECS), or steady high-volume traffic where Managed Instances or containers are cheaper.

---

## 13. Exam cues and traps

- **"Run on demand, no servers, glue code"** → Lambda. **"Long-running inference over 15/30 minutes"** → not Lambda (ECS, SageMaker async, Step Functions).
- **Async invoke failed and you need the event and the error** → **on-failure destination** (DLQs only keep the event).
- **SQS messages processed twice** → visibility timeout too short (≥ 6 × timeout) or code not idempotent; use `ReportBatchItemFailures`.
- **Kinesis shard stuck** → bad record blocking the batch: `BisectBatchOnFunctionError`, max retries/record age, on-failure destination; watch `IteratorAge`.
- **Protect a downstream system** → reserved concurrency (caps the function) or SQS maximum concurrency.
- **Cold starts on a user-facing API** → provisioned concurrency on an alias, or SnapStart.
- **Canary a new function version** → weighted alias + CodeDeploy with alarm rollback.
- **Function in a VPC can't reach Bedrock** → no internet by default: add a `bedrock-runtime` interface endpoint or a NAT gateway.
- **Stream LLM tokens to a browser** → response streaming (function URL or API Gateway REST STREAM).
- **Secrets** → Secrets Manager (+ the Parameters and Secrets extension), not environment variables.
- **Large ML dependencies** → container image (10 GB) or EFS, not a 250 MB zip.
