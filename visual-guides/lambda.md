# AWS Lambda Visual Guide

Pictures of everything in the [Lambda deep dive](../service-deep-dives/lambda.md), which was written from the AWS Lambda Developer Guide. Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/lambda/`](diagrams/lambda/).

**Related guides:** [api-gateway.md](api-gateway.md) · [step-functions.md](step-functions.md) · [sqs-sns.md](sqs-sns.md) · Lambda in end-to-end designs: [architecture-diagrams.md](architecture-diagrams.md)

**Colour key:** 🟦 control / configuration · 🟩 recommended / main path · 🟨 option to weigh · 🟥 trap or limit

---

## Contents

1. [Lambda at a glance](#1-lambda-at-a-glance)
2. [Three compute types](#2-three-compute-types)
3. [Options for Event Functions](#3-options-for-event-functions)
4. [Limits to remember](#4-limits-to-remember)
5. [Configuring a function](#5-configuring-a-function)
6. [Three invocation models](#6-three-invocation-models)
7. [Async invocation and failure handling](#7-async-invocation-and-failure-handling)
8. [SQS event source mapping](#8-sqs-event-source-mapping)
9. [Kinesis and DynamoDB Streams](#9-kinesis-and-dynamodb-streams)
10. [Concurrency: reserved vs provisioned](#10-concurrency-reserved-vs-provisioned)
11. [Cold starts and how to fix them](#11-cold-starts-and-how-to-fix-them)
12. [Function URL vs API Gateway](#12-function-url-vs-api-gateway)
13. [Response streaming](#13-response-streaming)
14. [Durable functions: checkpoint and replay](#14-durable-functions-checkpoint-and-replay)
15. [Versions, aliases and canary deployments](#15-versions-aliases-and-canary-deployments)
16. [Lambda in a VPC](#16-lambda-in-a-vpc)
17. [Execution role vs resource-based policy](#17-execution-role-vs-resource-based-policy)
18. [Monitoring](#18-monitoring)
19. [Lambda in GenAI architectures](#19-lambda-in-genai-architectures)
20. [When not to use Lambda](#20-when-not-to-use-lambda)
21. [Exam quick-pick](#21-exam-quick-pick)

---

## 1. Lambda at a glance

```mermaid
mindmap
  root((AWS Lambda))
    Compute types
      Event Functions
      Web Functions
      MicroVMs
      Managed Instances
    Invoking
      Synchronous
      Asynchronous
      Event source mappings
      Function URLs
    Scaling
      Reserved concurrency
      Provisioned concurrency
      SnapStart
    Workflows
      Durable functions
      Step Functions
    Deploying
      Versions and aliases
      CodeDeploy canaries
      Layers and containers
    Security
      Execution role
      Resource-based policy
      VPC access
    Monitoring
      CloudWatch metrics
      X-Ray and ADOT
      Powertools
```

> **Hook:** *Lambda = run code on an event, pay per use. Know how it's invoked, how it scales, and how it fails.*

🖼️ [Open as image](diagrams/lambda/01-lambda-at-a-glance.png)

---

## 2. Three compute types

```mermaid
flowchart LR
    subgraph EF["Event Functions · the classic function"]
        direction TB
        E1["A handler in a runtime"] ~~~ E2["Up to 30 min"] ~~~ E3["1 request per environment"] ~~~ E4["APIs, data processing,<br/>automation"]
    end
    subgraph WF["Web Functions · new"]
        direction TB
        W1["An HTTP server on a port"] ~~~ W2["Up to 15 min per request"] ~~~ W3["Many requests per environment ·<br/>scales to zero"] ~~~ W4["Web apps, SSR,<br/>streaming LLM responses"]
    end
    subgraph MV["MicroVMs · new"]
        direction TB
        M1["Any app from a Dockerfile<br/>snapshot"] ~~~ M2["Up to 8 h per session ·<br/>suspend and resume"] ~~~ M3["You create, suspend, resume,<br/>terminate via the API"] ~~~ M4["Sandboxes for untrusted<br/>AI-generated code"]
    end
    EF ~~~ WF ~~~ MV

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class E1,E2,E3,E4 run
    class W1,W2,W3,W4,M1,M2,M3,M4 opt
```

> **Hook:** *Event = a handler, Web = a web server, MicroVM = a whole sandbox. "Event Functions" is just the new name for the Lambda function you know; its APIs are unchanged.*

🖼️ [Open as image](diagrams/lambda/02-three-compute-types.png)

---

## 3. Options for Event Functions

```mermaid
flowchart LR
    Q{"What do you need?"}
    Q -->|"Steady high volume · GPUs ·<br/>EC2 pricing"| MI["Managed Instances<br/>runs on EC2 in your account ·<br/>capacity provider · 3 instances per version ·<br/>multi-concurrent, so code must be thread-safe ·<br/>async/ESM up to 90 min"]
    Q -->|"Multi-tenant SaaS without<br/>one function per tenant"| TI["Tenant isolation mode<br/>pass a tenant ID on invoke ·<br/>environments reused only<br/>for the same tenant"]
    Q -->|"Sub-second starts<br/>without paying for warm capacity"| SS["SnapStart<br/>snapshot taken when you publish a version ·<br/>Java 11+, Python 3.12+, .NET 8+"]
    SS -.- X["🟥 Not with provisioned concurrency, EFS,<br/>ephemeral storage over 512 MB or $LATEST ·<br/>re-create random seeds and connections on restore"]

    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class MI,TI,SS opt
    class X warn
```

> **Hook:** *Managed Instances = Lambda on your EC2; tenant isolation = one environment per tenant; SnapStart = start from a snapshot.*

🖼️ [Open as image](diagrams/lambda/03-options-for-event-functions.png)

---

## 4. Limits to remember

```mermaid
flowchart TB
    subgraph T["Time and size"]
        direction LR
        T1["Timeout<br/>default 3 s · max 30 min"] ~~~ T2["Memory<br/>128 MB – 10,240 MB ·<br/>1,769 MB ≈ 1 vCPU"] ~~~ T3["/tmp<br/>512 MB – 10,240 MB"]
    end
    subgraph P["Payloads"]
        direction LR
        P1["Sync request/response<br/>6 MB"] ~~~ P2["Async event<br/>1 MB"] ~~~ P3["Streamed response<br/>200 MB"]
    end
    subgraph D["Packaging"]
        direction LR
        D1["Zip upload 50 MB ·<br/>250 MB unzipped with layers"] ~~~ D2["Container image<br/>10 GB"] ~~~ D3["5 layers · env vars 4 KB"]
    end
    subgraph S["Scaling"]
        direction LR
        S1["1,000 concurrent executions<br/>per Region by default"] ~~~ S2["+1,000 environments<br/>every 10 s per function"] ~~~ S3["Over the limit →<br/>429 throttle"]
    end
    T ~~~ P ~~~ D ~~~ S

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class T1,T2,T3,P1,P2,P3,D1,D2,D3,S1,S2 ctrl
    class S3 warn
```

> **Hook:** *3 s default, 30 min max, 10 GB memory, 6 MB sync / 1 MB async, 250 MB zip vs 10 GB image, 1,000 concurrency.*

🖼️ [Open as image](diagrams/lambda/04-limits-to-remember.png)

---

## 5. Configuring a function

```mermaid
flowchart TB
    F(("Function"))
    subgraph R0["Code and runtime"]
        direction LR
        RT["Runtime<br/>managed · provided.al2023 ·<br/>container image up to 10 GB"] ~~~ AR["Architecture<br/>x86_64 or arm64 Graviton<br/>better price-performance"] ~~~ LY["Layers<br/>shared libraries in /opt ·<br/>zip functions only"] ~~~ CS["Code signing<br/>AWS Signer profiles"]
    end
    subgraph R1["Settings, secrets and add-ons"]
        direction LR
        EV["Environment variables<br/>encrypted with KMS ·<br/>🟥 not for secrets"] ~~~ SM["Secrets Manager<br/>+ Parameters and Secrets extension"] ~~~ EX["Extensions<br/>internal or external · Telemetry API"] ~~~ FS["File systems<br/>EFS (needs a VPC) · S3 Files"]
    end
    F --> R0
    R0 ~~~ R1

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class SM,AR run
    class RT,LY,EX,FS,CS ctrl
    class EV warn
```

> **Hook:** *Big ML libraries → container image or EFS. Secrets → Secrets Manager. Cheaper compute → Graviton.*

🖼️ [Open as image](diagrams/lambda/05-configuring-a-function.png)

---

## 6. Three invocation models

```mermaid
flowchart TB
    subgraph SY["Synchronous · caller waits"]
        direction LR
        s1["Invoke RequestResponse ·<br/>API Gateway · ALB · function URL"] --> s2["Function"] --> s3["Response or error<br/>to the caller"]
        s4["🟥 Lambda doesn't retry —<br/>the caller decides"]
    end
    subgraph AS["Asynchronous · fire and forget"]
        direction LR
        a1["Invoke Event · S3 ·<br/>SNS · EventBridge"] --> a2["Lambda's internal queue<br/>returns 202"] --> a3["Function"]
        a4["2 retries on function errors ·<br/>up to 6 h on throttles"]
    end
    subgraph ESM["Event source mapping · Lambda polls"]
        direction LR
        e1["SQS · Kinesis · DynamoDB Streams ·<br/>MSK/Kafka · MQ · DocumentDB"] --> e2["Poller builds<br/>a batch"] --> e3["Function"]
        e4["Streams: retry the batch ·<br/>queues: visibility timeout"]
    end
    SY ~~~ AS ~~~ ESM

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class s2,a3,e3 run
    class a2,e2 ctrl
    class s4 warn
```

> **Hook:** *Sync = you wait and you retry. Async = Lambda queues it and retries twice. ESM = Lambda pulls batches from a queue or stream.*

🖼️ [Open as image](diagrams/lambda/06-three-invocation-models.png)

---

## 7. Async invocation and failure handling

```mermaid
flowchart LR
    SRC["S3 · SNS · EventBridge ·<br/>Invoke Event"] --> Q["Internal event queue"]
    Q --> F["Function"]
    F -->|"error"| R["Retry 1 after ~1 min ·<br/>retry 2 after ~2 more min"]
    R --> F
    F -->|"success"| OK["On-success destination<br/>SQS · SNS · Lambda · EventBridge"]
    R -->|"still failing or<br/>max event age reached"| FAIL
    subgraph FAIL["Where the failed event goes"]
        direction TB
        D1["🟩 On-failure destination<br/>event + error details ·<br/>SQS, SNS, Lambda, EventBridge, S3"]
        D2["DLQ (older)<br/>SQS or SNS · event only"]
        D1 ~~~ D2
    end
    IDEM["Events can arrive more than once →<br/>make handlers idempotent"]
    Q -.- IDEM

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class D1,OK run
    class Q,R ctrl
    class D2 opt
```

> **Hook:** *Destinations remember why it failed; DLQs only keep what failed. Need the error? Pick an on-failure destination.*

🖼️ [Open as image](diagrams/lambda/07-async-invocation-and-failure-handling.png)

---

## 8. SQS event source mapping

```mermaid
flowchart LR
    Q[("SQS queue<br/>visibility timeout ≥ 6 × function timeout")] --> P["Lambda pollers<br/>BatchSize · batching window · filters"]
    P --> F["Function"]
    F -->|"ReportBatchItemFailures:<br/>return only failed IDs"| P
    P -->|"failed messages become<br/>visible again"| Q
    Q -->|"after maxReceiveCount ≥ 5"| DLQ[("Dead-letter queue")]
    subgraph SC["Scaling"]
        direction TB
        S1["Default: up to 1,250<br/>concurrent invokes"]
        S2["Maximum concurrency<br/>caps it (protect downstream)"]
        S3["OR provisioned mode<br/>dedicated pollers · up to 100,000"]
        S1 ~~~ S2 ~~~ S3
    end
    P -.- SC

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class F run
    class P ctrl
    class DLQ warn
```

> **Hook:** *Messages processed twice? Visibility timeout too short or no ReportBatchItemFailures. 6× timeout, 5 receives, then DLQ.*

🖼️ [Open as image](diagrams/lambda/08-sqs-event-source-mapping.png)

---

## 9. Kinesis and DynamoDB Streams

```mermaid
flowchart LR
    SH["Shard<br/>records in order"] --> B["Batch"]
    B --> F["Function"]
    F -->|"one bad record"| BLK["🟥 Whole batch retried ·<br/>shard blocked"]
    BLK --> FIX
    subgraph FIX["Unblock it"]
        direction TB
        X1["BisectBatchOnFunctionError<br/>split to find the bad record"]
        X2["MaximumRetryAttempts ·<br/>MaximumRecordAgeInSeconds"]
        X3["On-failure destination<br/>SQS · SNS · S3"]
        X4["ReportBatchItemFailures"]
        X1 ~~~ X2 ~~~ X3 ~~~ X4
    end
    subgraph SPD["Go faster"]
        direction TB
        Y1["ParallelizationFactor<br/>up to 10 batches per shard"]
        Y2["Enhanced fan-out"]
        Y1 ~~~ Y2
    end
    F -.- SPD
    W["Watch IteratorAge"]
    SH -.- W

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class X1,X2,X3,X4 run
    class BLK warn
```

> **Hook:** *Streams keep order, so one poison record stops the shard. Bisect, cap retries, send it aside, and watch IteratorAge.*

🖼️ [Open as image](diagrams/lambda/09-kinesis-and-dynamodb-streams.png)

---

## 10. Concurrency: reserved vs provisioned

```mermaid
flowchart TB
    ACC["Account concurrency · 1,000 per Region by default"]
    ACC --> A
    ACC --> B
    ACC --> U
    subgraph A["Function A · reserved 400"]
        direction LR
        A1["Guaranteed AND capped at 400 · free"] ~~~ A2["Provisioned 50 inside it ·<br/>pre-initialized, no cold start · costs extra"]
    end
    subgraph B["Function B · reserved 0"]
        B1["🟥 Never runs ·<br/>async events go to the DLQ / destination"]
    end
    subgraph U["Unreserved pool"]
        U1["Shared by every other function ·<br/>at least 100 always kept here"]
    end
    MATH["Concurrency = requests per second × average duration in seconds<br/>e.g. 50 RPS × 2 s = 100"]
    U ~~~ MATH

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A1,A2 run
    class U1 ctrl
    class B1 warn
```

> **Hook:** *Reserved = a fence (guarantee + cap, free). Provisioned = warm seats inside the fence (no cold starts, paid, needs a version or alias).*

🖼️ [Open as image](diagrams/lambda/10-concurrency-reserved-vs-provisioned.png)

---

## 11. Cold starts and how to fix them

```mermaid
flowchart LR
    REQ(["Request"]) --> W{"Warm environment<br/>available?"}
    W -->|"yes"| H["Handler only<br/>(fast)"]
    W -->|"no — cold start"| INIT["Create environment →<br/>download code → init runtime →<br/>run code outside the handler"] --> H
    INIT --> FIX
    subgraph FIX["Fixes"]
        direction TB
        F1["🟩 Provisioned concurrency<br/>any runtime · costs money ·<br/>on a version or alias"]
        F2["🟩 SnapStart<br/>Java, Python, .NET · no provisioning"]
        F3["Smaller packages ·<br/>create SDK clients outside the handler"]
        F1 ~~~ F2 ~~~ F3
    end

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class H,F1,F2 run
    class INIT warn
```

> **Hook:** *Cold start = build the kitchen before cooking. Keep it built (provisioned) or photograph it ready (SnapStart).*

🖼️ [Open as image](diagrams/lambda/11-cold-starts-and-how-to-fix-them.png)

---

## 12. Function URL vs API Gateway

```mermaid
flowchart TD
    Q{"Need an HTTPS endpoint<br/>for a function"}
    Q -->|"Just a URL · IAM or no auth ·<br/>nothing else"| FU["Function URL<br/>AWS_IAM or NONE ·<br/>scales with concurrency, 429 when full"]
    Q -->|"Usage plans, throttling, caching,<br/>validation, WAF, custom domains,<br/>WebSockets, private APIs"| AG["API Gateway<br/>10,000 RPS default ·<br/>🟥 29 s REST integration timeout"]
    Q -->|"Already behind a load balancer"| ALB["ALB<br/>Lambda as an HTTP target"]
    FU & AG --> STR["Both support response streaming<br/>(API Gateway: REST proxy integration)"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class FU,AG run
    class ALB opt
```

> **Hook:** *Function URL = a front door with a lock. API Gateway = a front door with a guard, a bouncer, a cache and a guest list.*

🖼️ [Open as image](diagrams/lambda/12-function-url-vs-api-gateway.png)

---

## 13. Response streaming

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser
    participant E as Function URL or<br/>API Gateway REST STREAM
    participant L as Lambda<br/>InvokeWithResponseStream
    participant B as Bedrock<br/>ConverseStream
    C->>E: POST /chat
    E->>L: invoke (streaming)
    L->>B: ConverseStream
    loop tokens as they're generated
        B-->>L: delta
        L-->>E: write chunk
        E-->>C: chunk (fast time to first byte)
    end
    Note over L: Up to 200 MB · first 6 MB uncapped, then 2 MB/s
    Note over L: Native on Node.js · others via custom runtime or Lambda Web Adapter
```

> **Hook:** *Stream the first token instead of waiting for the last. Up to 200 MB instead of 6 MB.*

🖼️ [Open as image](diagrams/lambda/13-response-streaming.png)

---

## 14. Durable functions: checkpoint and replay

```mermaid
sequenceDiagram
    autonumber
    participant F as Durable function
    participant CP as Checkpoint log
    participant X as Reviewer / external system
    F->>CP: step 1 "extract" done → checkpoint
    F->>X: send callback ID
    F->>CP: wait for callback (suspended, no compute charge)
    X-->>F: callback: approved (days later)
    Note over F: Function re-runs from the start
    F->>CP: replay step 1 from the log (not re-executed)
    F->>CP: step 2 "publish" done → checkpoint
    Note over F,CP: Code must be deterministic · up to 1 year per execution
```

> **Hook:** *Durable functions = a workflow written as code that naps for free and replays its diary on wake-up. Auditable approvals on the exam still usually → Step Functions.*

🖼️ [Open as image](diagrams/lambda/14-durable-functions-checkpoint-and-replay.png)

---

## 15. Versions, aliases and canary deployments

```mermaid
flowchart LR
    L["$LATEST<br/>editable"] -->|"publish"| V7["Version 7<br/>immutable"]
    L -->|"publish"| V8["Version 8<br/>immutable"]
    CALL(["Callers and event sources<br/>use the alias ARN"]) --> AL["Alias prod"]
    AL -->|"90%"| V7
    AL -->|"10%"| V8
    CD["CodeDeploy<br/>Canary10Percent5Minutes ·<br/>Linear10PercentEvery3Minutes ·<br/>AllAtOnce"] -.->|"shifts the weights"| AL
    ALM["CloudWatch alarm"] -.->|"rollback"| CD
    X["🟥 Weighted aliases can't point at $LATEST"]
    L -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class V7,V8 run
    class AL,CD ctrl
    class X warn
```

> **Hook:** *Publish a version, point an alias at it, let CodeDeploy slide the weight, and let an alarm pull it back.*

🖼️ [Open as image](diagrams/lambda/15-versions-aliases-and-canary-deployments.png)

---

## 16. Lambda in a VPC

```mermaid
flowchart LR
    subgraph VPC["Your VPC"]
        direction TB
        F["Lambda function<br/>private subnets"] --> ENI["Hyperplane ENI<br/>shared per subnet + security group"]
        ENI --> EP["bedrock-runtime<br/>interface endpoint"]
        ENI --> S3E["S3 gateway endpoint"]
        ENI --> NAT["NAT gateway"]
        ENI --> RDS[("RDS / ElastiCache<br/>in the VPC")]
    end
    EP --> BR["Amazon Bedrock"]
    S3E --> S3["Amazon S3"]
    NAT --> NET["Internet"]
    X["🟥 No internet by default —<br/>even in a public subnet"]
    F -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class EP,S3E run
    class ENI,NAT ctrl
    class X warn
```

> **Hook:** *A VPC function is sealed in. Give it endpoints to reach AWS services privately, or a NAT gateway to reach the internet.*

🖼️ [Open as image](diagrams/lambda/16-lambda-in-a-vpc.png)

---

## 17. Execution role vs resource-based policy

```mermaid
flowchart LR
    subgraph IN["Who may invoke it?"]
        direction TB
        C1["API Gateway"] ~~~ C2["S3 · SNS"] ~~~ C3["Another account"] ~~~ C4["Bedrock Agents"]
    end
    IN -->|"resource-based policy<br/>on the function"| F(("Function"))
    F -->|"execution role<br/>assumed by the function"| OUT
    subgraph OUT["What may it call?"]
        direction TB
        O1["bedrock:InvokeModel"] ~~~ O2["CloudWatch Logs<br/>AWSLambdaBasicExecutionRole"] ~~~ O3["VPC ENIs<br/>AWSLambdaVPCAccessExecutionRole"] ~~~ O4["SQS polling<br/>AWSLambdaSQSQueueExecutionRole"]
    end

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class C1,C2,C3,C4 ctrl
    class O1,O2,O3,O4 run
```

> **Hook:** *Resource policy = who can knock on the door. Execution role = where the function is allowed to go.*

🖼️ [Open as image](diagrams/lambda/17-execution-role-vs-resource-based-policy.png)

---

## 18. Monitoring

```mermaid
flowchart TB
    F(("Function"))
    subgraph R0["Metrics"]
        direction LR
        M["CloudWatch metrics<br/>Invocations · Errors · Duration ·<br/>Throttles · ConcurrentExecutions"] ~~~ MA["Async metrics<br/>AsyncEventAge · DeadLetterErrors ·<br/>DestinationDeliveryFailures"] ~~~ MS["Stream metric<br/>IteratorAge"]
    end
    subgraph R1["Logs, traces and tools"]
        direction LR
        LG["Logs<br/>CloudWatch · Firehose · S3 ·<br/>JSON format → log-level filtering"] ~~~ TR["Tracing<br/>X-Ray active tracing · ADOT"] ~~~ INS["Lambda Insights ·<br/>Application Signals"] ~~~ PT["Powertools for AWS Lambda<br/>structured logs · metrics · tracing ·<br/>idempotency · batch processing"]
    end
    F --> R0
    R0 ~~~ R1

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class M,MA,MS,LG,TR,INS ctrl
    class PT run
```

> **Hook:** *Throttles → concurrency. IteratorAge → stuck stream. DeadLetterErrors → your safety net failed.*

🖼️ [Open as image](diagrams/lambda/18-monitoring.png)

---

## 19. Lambda in GenAI architectures

```mermaid
flowchart TB
    L(("Lambda"))
    subgraph R0["Agents and tools"]
        direction LR
        A1["Agents Classic action group<br/>dispatch on apiPath + httpMethod"] ~~~ A2["AgentCore Gateway target<br/>toolSchema · strip target___"] ~~~ A8["Step Functions tasks<br/>tools · SendTaskSuccess"] ~~~ A10["MicroVMs<br/>untrusted AI code"]
    end
    subgraph R1["Knowledge Bases"]
        direction LR
        A3["KB custom chunking<br/>POST_CHUNKING"] ~~~ A4["KB freshness<br/>event → StartIngestionJob"]
    end
    subgraph R2["Requests, models and quality"]
        direction LR
        A5["Pre/post-processing<br/>PII redaction · ApplyGuardrail"] ~~~ A6["Model adapter<br/>+ AppConfig routing"] ~~~ A7["Streaming chat<br/>ConverseStream"] ~~~ A9["Graders and evaluators<br/>RFT · AgentCore Evaluations"]
    end
    L --> R0
    R0 ~~~ R1
    R1 ~~~ R2

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10 run
```

> **Hook:** *In GenAI designs Lambda is the glue: tools, chunkers, adapters, guards and graders. The model itself lives in Bedrock or SageMaker.*

🖼️ [Open as image](diagrams/lambda/19-lambda-in-genai-architectures.png)

---

## 20. When not to use Lambda

```mermaid
flowchart TD
    Q{"Workload"}
    Q -->|"Host a large model"| X1["🟥 Not Lambda →<br/>Bedrock · SageMaker · ECS/EC2 GPUs<br/>(or Managed Instances with GPUs)"]
    Q -->|"Runs longer than 30 min"| X2["🟥 Not one invocation →<br/>Step Functions · durable functions ·<br/>ECS · SageMaker async"]
    Q -->|"Steady, high, predictable volume"| X3["🟨 Consider Managed Instances<br/>or containers (cheaper)"]
    Q -->|"Event-driven glue, spiky traffic,<br/>short tasks"| OK["🟩 Lambda"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class OK run
    class X3 opt
    class X1,X2 warn
```

> **Hook:** *Lambda loves short and spiky. Big models, long jobs and flat-out steady traffic belong elsewhere.*

🖼️ [Open as image](diagrams/lambda/20-when-not-to-use-lambda.png)

---

## 21. Exam quick-pick

```mermaid
flowchart TB
    subgraph G3["Security and networking"]
        direction LR
        Q9["VPC function can't reach Bedrock"] --> A9["bedrock-runtime endpoint<br/>or NAT gateway"]
        Q10["Store an API key"] --> A10["Secrets Manager<br/>+ extension"]
        Q11["Run untrusted AI code"] --> A11["Lambda MicroVMs or<br/>AgentCore Code Interpreter"]
        Q12["Job over 30 minutes"] --> A12["Step Functions · ECS ·<br/>SageMaker async"]
    end
    subgraph G2["Performance and deployment"]
        direction LR
        Q5["Cold starts on a user API"] --> A5["Provisioned concurrency<br/>on an alias · SnapStart"]
        Q6["Canary a new version"] --> A6["Weighted alias + CodeDeploy<br/>+ alarm rollback"]
        Q7["Stream LLM tokens"] --> A7["Response streaming"]
        Q8["Large ML dependencies"] --> A8["Container image (10 GB) or EFS"]
    end
    subgraph G1["Failures and events"]
        direction LR
        Q1["Async failed: need event + error"] --> A1["On-failure destination"]
        Q2["SQS messages processed twice"] --> A2["Visibility ≥ 6× timeout ·<br/>ReportBatchItemFailures"]
        Q3["Kinesis shard stuck"] --> A3["Bisect · max age/retries ·<br/>watch IteratorAge"]
        Q4["Protect a downstream system"] --> A4["Reserved concurrency or<br/>SQS maximum concurrency"]
    end

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef a fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12 a
```

> **Hook:** *Destination for errors, 6× for SQS, bisect for streams, reserved to protect, provisioned to warm, aliases to canary.*

🖼️ [Open as image](diagrams/lambda/21-exam-quick-pick.png)
