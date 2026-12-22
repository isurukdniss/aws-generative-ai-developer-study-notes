# AWS Step Functions Visual Guide

Pictures of everything in the [Step Functions deep dive](../service-deep-dives/step-functions.md), which was written from the AWS Step Functions Developer Guide. Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/step-functions/`](diagrams/step-functions/).

**Related guides:** [lambda.md](lambda.md) · [api-gateway.md](api-gateway.md) · [sqs-sns.md](sqs-sns.md) · the five LLM workflow patterns: [genai-architecture-patterns.md](genai-architecture-patterns.md) · human approval end to end: [architecture-diagrams.md](architecture-diagrams.md#5-step-functions-human-approval-and-long-running-genai-work)

**Colour key:** 🟦 control / flow · 🟩 recommended / main path · 🟨 option to weigh · 🟥 trap, limit or failure path

---

## Contents

1. [Step Functions at a glance](#1-step-functions-at-a-glance)
2. [Core concepts](#2-core-concepts)
3. [Standard or Express?](#3-standard-or-express)
4. [Limits to remember](#4-limits-to-remember)
5. [State types](#5-state-types)
6. [Three integration patterns](#6-three-integration-patterns)
7. [The callback pattern step by step](#7-the-callback-pattern-step-by-step)
8. [Calling Bedrock, and getting past 256 KiB](#8-calling-bedrock-and-getting-past-256-kib)
9. [Agents and workflows together](#9-agents-and-workflows-together)
10. [Data flow: JSONPath, JSONata and variables](#10-data-flow-jsonpath-jsonata-and-variables)
11. [Error handling: Retry, then Catch](#11-error-handling-retry-then-catch)
12. [Retry with backoff and jitter](#12-retry-with-backoff-and-jitter)
13. [Map: Inline vs Distributed](#13-map-inline-vs-distributed)
14. [Starting, nesting and redriving](#14-starting-nesting-and-redriving)
15. [Versions, aliases and testing](#15-versions-aliases-and-testing)
16. [Security and monitoring](#16-security-and-monitoring)
17. [Prompt chaining with quality gates](#17-prompt-chaining-with-quality-gates)
18. [ReAct-style agent loop](#18-react-style-agent-loop)
19. [Model fallback and circuit breaker](#19-model-fallback-and-circuit-breaker)
20. [Bulk embedding with Distributed Map](#20-bulk-embedding-with-distributed-map)
21. [Fine-tuning pipeline](#21-fine-tuning-pipeline)
22. [Step Functions vs Flows vs durable functions](#22-step-functions-vs-flows-vs-durable-functions)
23. [Exam quick-pick](#23-exam-quick-pick)

---

## 1. Step Functions at a glance

```mermaid
mindmap
  root((Step Functions))
    Workflow types
      Standard
      Express sync
      Express async
    States
      Task
      Choice
      Parallel
      Map
      Wait and Pass
      Succeed and Fail
    Integration patterns
      Request Response
      Run a Job .sync
      Callback waitForTaskToken
    GenAI
      Bedrock InvokeModel
      AgentCore invokeHarness
      Workflows as agent tools
    Reliability
      Retry and Catch
      Timeouts and heartbeats
      Redrive
    Scale
      Distributed Map
      Nested workflows
```

> **Hook:** *Step Functions = a drawn flowchart that AWS runs for you, remembers, retries and can pause for a year.*

🖼️ [Open as image](diagrams/step-functions/01-step-functions-at-a-glance.png)

---

## 2. Core concepts

```mermaid
flowchart TB
    subgraph DEF["Define and run"]
        direction LR
        IAC["SAM · CloudFormation ·<br/>CDK · Terraform"] -.- ASL["State machine<br/>Amazon States Language (JSON)<br/>or Workflow Studio"] -->|"each run"| EX["Execution"]
        ROLE["IAM execution role<br/>what the workflow may call"] -.- ASL
    end
    subgraph ST["States"]
        direction LR
        W["Work: Task"] ~~~ F["Flow: Choice · Parallel · Map ·<br/>Wait · Pass · Succeed · Fail"]
    end
    subgraph TGT["What a Task can call"]
        direction LR
        T1["Lambda"] ~~~ T2["Optimized integrations<br/>Bedrock, Glue, SageMaker, ECS…"] ~~~ T3["AWS SDK<br/>400+ services"] ~~~ T4["HTTPS APIs<br/>(HTTP Task)"] ~~~ T5["Activity workers ·<br/>child workflows"]
    end
    DEF --> ST --> TGT

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class ASL,EX,ROLE ctrl
    class T1,T2,T3,T4,T5 run
```

> **Hook:** *Definition (ASL) → run (execution) → steps (states) → work (integrations), all under one IAM role.*

🖼️ [Open as image](diagrams/step-functions/02-core-concepts.png)

---

## 3. Standard or Express?

```mermaid
flowchart TD
    Q{"What does the workflow do?"}
    Q -->|"Long · auditable · non-idempotent ·<br/>human approval · .sync jobs"| STD["🟩 Standard<br/>up to 1 year · exactly-once ·<br/>billed per state transition ·<br/>history in the console for 90 days"]
    Q -->|"Short · high volume ·<br/>idempotent events"| EXP["Express<br/>up to 5 min · billed per execution,<br/>duration and memory ·<br/>history only in CloudWatch Logs"]
    EXP --> SY["Synchronous Express<br/>StartSyncExecution · at-most-once ·<br/>returns the result (e.g. behind API Gateway)"]
    EXP --> AS["Asynchronous Express<br/>at-least-once · returns immediately"]
    X["🟥 Express: no .sync, no callbacks, no Distributed Map,<br/>no redrive · type can't be changed after creation"]
    EXP -.- X
    MIX["Common mix: Standard parent →<br/>Express children for high-volume steps"]
    STD -.- MIX

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class STD run
    class EXP,SY,AS opt
    class X warn
```

> **Hook:** *Standard = a diary kept for a year (exactly once). Express = a flipbook of 5-minute sprints (at least once, cheap at volume).*

🖼️ [Open as image](diagrams/step-functions/03-standard-or-express.png)

---

## 4. Limits to remember

```mermaid
flowchart TB
    subgraph D["Data"]
        direction LR
        D1["256 KiB<br/>input/output per state<br/>(hard limit)"] ~~~ D2["Bigger? Put it in S3<br/>and pass a pointer"] ~~~ D3["Definition 1 MB"]
    end
    subgraph H["History and time"]
        direction LR
        H1["25,000 events<br/>per Standard execution"] ~~~ H2["History kept 90 days"] ~~~ H3["Redrive within 14 days"] ~~~ H4["HTTP Task timeout 60 s"]
    end
    subgraph C["Concurrency"]
        direction LR
        C1["Inline Map<br/>up to 40"] ~~~ C2["Distributed Map<br/>up to 10,000 children"] ~~~ C3["1,000,000 open<br/>Standard executions"]
    end
    D ~~~ H ~~~ C

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class D3,H1,H2,H3,H4,C1,C2,C3 ctrl
    class D1 warn
    class D2 run
```

> **Hook:** *256 KiB per step (use S3), 25,000 events per run, 90 days of history, 14 days to redrive, 40 vs 10,000 for Map.*

🖼️ [Open as image](diagrams/step-functions/04-limits-to-remember.png)

---

## 5. State types

```mermaid
flowchart LR
    S(["Start"]) --> T["Task<br/>do work"]
    T --> C{"Choice<br/>branch on input"}
    C -->|"case A"| P
    C -->|"case B"| M
    subgraph P["Parallel · fixed branches, wait for all"]
        direction TB
        P1["Branch 1"] ~~~ P2["Branch 2"]
    end
    subgraph M["Map · same steps for each item"]
        direction TB
        M1["item 1"] ~~~ M2["item 2"] ~~~ M3["item n"]
    end
    P --> W["Wait<br/>seconds or timestamp"]
    M --> PS["Pass<br/>reshape data / test"]
    W --> OK(["Succeed"])
    PS --> OK
    C -->|"invalid"| F(["Fail<br/>error + cause"])
    TF["Task fields: TimeoutSeconds · HeartbeatSeconds · Retry · Catch ·<br/>plus a state machine-level TimeoutSeconds for the whole run"]
    T -.- TF

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class T,OK run
    class C,W,PS ctrl
    class F warn
```

> **Hook:** *Task works, Choice decides, Parallel splits fixed branches, Map loops over items, Wait pauses, Pass passes, Succeed/Fail end it.*

🖼️ [Open as image](diagrams/step-functions/05-state-types.png)

---

## 6. Three integration patterns

```mermaid
flowchart TB
    subgraph RR["Request Response · no suffix · Standard and Express"]
        direction LR
        r1["Call the API"] --> r2["Got a response →<br/>move on immediately"]
    end
    subgraph SY[".sync · Run a Job · Standard only"]
        direction LR
        s1["Start a job<br/>Glue · SageMaker training ·<br/>model customization · ECS · child workflow"] --> s2["Wait until<br/>the job finishes"] --> s3["Move on with<br/>the job's result"]
    end
    subgraph CB[".waitForTaskToken · Callback · Standard only"]
        direction LR
        c1["Send $$.Task.Token<br/>to someone"] --> c2["Pause · no polling"] --> c3["SendTaskSuccess /<br/>SendTaskFailure resumes it"]
    end
    RR ~~~ SY ~~~ CB

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class r2,s3,c3 run
    class s2,c2 ctrl
```

> **Hook:** *Request Response = fire and continue. .sync = wait for the job. .waitForTaskToken = wait for a person or system to call back.*

🖼️ [Open as image](diagrams/step-functions/06-three-integration-patterns.png)

---

## 7. The callback pattern step by step

```mermaid
sequenceDiagram
    autonumber
    participant SF as Standard workflow
    participant Q as SQS / email / portal
    participant R as Reviewer
    participant API as API Gateway + Lambda
    SF->>Q: Task .waitForTaskToken sends $$.Task.Token + draft
    Note over SF: Paused · HeartbeatSeconds guards a lost token
    Q->>R: "Approve this answer?"
    R->>API: Click Approve
    API->>SF: SendTaskSuccess(token, output)
    SF->>SF: Continue to the next state
    Note over SF,API: Reject → SendTaskFailure(token, error) → Catch or Fail
```

> **Hook:** *Hand out a token, wait, and whoever holds the token decides. Set a heartbeat so a lost token doesn't hang for a year.*

🖼️ [Open as image](diagrams/step-functions/07-the-callback-pattern-step-by-step.png)

---

## 8. Calling Bedrock, and getting past 256 KiB

```mermaid
flowchart LR
    subgraph SMALL["Small prompt"]
        direction TB
        A1["bedrock:invokeModel<br/>ModelId · Body (native JSON, ≤ 256 KiB) ·<br/>ContentType · Accept"]
    end
    subgraph BIG["Large prompt or response"]
        direction TB
        B1[("Input.S3Uri<br/>read the prompt from S3")] --> B2["bedrock:invokeModel"] --> B3[("Output.S3Uri<br/>write the response to S3,<br/>return only a reference")]
    end
    subgraph OTHER["Other Bedrock work"]
        direction TB
        O1["createModelCustomizationJob<br/>.sync waits for fine-tuning"] ~~~ O2["Converse · Retrieve · ApplyGuardrail ·<br/>batch jobs via AWS SDK integrations"]
    end
    SMALL ~~~ BIG ~~~ OTHER

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class A1,B2 run
    class B1,B3 opt
    class O1,O2 ctrl
```

> **Hook:** *Too big for 256 KiB? Input.S3Uri in, Output.S3Uri out. These two fields exist only in the Step Functions Bedrock integration.*

🖼️ [Open as image](diagrams/step-functions/08-calling-bedrock-and-getting-past-256-kib.png)

---

## 9. Agents and workflows together

```mermaid
flowchart TB
    subgraph A["Agent as a step"]
        direction LR
        a1["Ticket arrives"] --> a2["AgentCore invokeHarness<br/>model + tools + memory in one step"] --> a3["Validate"] --> a4["Approve"]
        N1["invokeHarness: Request Response only ·<br/>reuse RuntimeSessionId · step times out at 15 min<br/>but the harness keeps running"]
    end
    subgraph B["Workflow as an agent tool"]
        direction LR
        b1["Agent"] -->|"MCP"| b2["AgentCore Gateway"] --> b3["State machine<br/>fixed, auditable steps"]
        N2["The agent decides when and with what input;<br/>the workflow decides which steps run"]
    end
    A ~~~ B

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class a2,b1 run
    class b2,b3,a3,a4 ctrl
```

> **Hook:** *Agent inside a workflow = reasoning in a fenced step. Workflow inside an agent = a fixed procedure the agent can call. Don't let the model be the only controller.*

🖼️ [Open as image](diagrams/step-functions/09-agents-and-workflows-together.png)

---

## 10. Data flow: JSONPath, JSONata and variables

```mermaid
flowchart TB
    subgraph JP["JSONPath (classic) — five filters around a Task"]
        direction LR
        I(["State input"]) --> IP["InputPath<br/>pick part of input"] --> PA["Parameters<br/>build the task input"] --> TK["Task"] --> RS["ResultSelector<br/>pick part of the result"] --> RP["ResultPath<br/>where to put it<br/>e.g. $.error"] --> OP["OutputPath<br/>pick what moves on"] --> O(["State output"])
    end
    subgraph JA["JSONata (recommended for new workflows)"]
        direction LR
        J1["QueryLanguage: JSONata"] ~~~ J2["Arguments → task ·<br/>Output → next state"] ~~~ J3["Expressions in {% ... %}<br/>e.g. $uuid()"]
    end
    subgraph VR["Variables and context"]
        direction LR
        V1["Assign stores a value<br/>(≤ 256 KiB per state)"] ~~~ V2["Later states read $name"] ~~~ V3["$$ context: execution ID,<br/>$$.Task.Token"]
    end
    JP ~~~ JA ~~~ VR

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class TK,J1,J2,J3 run
    class IP,PA,RS,RP,OP ctrl
```

> **Hook:** *In → Params → Task → Selector → ResultPath → Out. ResultPath keeps the original input and adds the result (or the error) beside it.*

🖼️ [Open as image](diagrams/step-functions/10-data-flow-jsonpath-jsonata-and-variables.png)

---

## 11. Error handling: Retry, then Catch

```mermaid
flowchart LR
    T["Task<br/>InvokeModel"] -->|"error"| R{"Retry rule matches?<br/>ErrorEquals"}
    R -->|"yes, attempts left"| T
    R -->|"no / attempts used up"| C{"Catch rule matches?"}
    C -->|"yes · ResultPath = $.error"| FB["Fallback state<br/>other model · notify ·<br/>compensate (saga)"]
    C -->|"no"| F(["Execution fails"])
    T -->|"success"| N(["Next state"])
    subgraph ERR["Error names"]
        direction TB
        E1["States.ALL — wildcard, alone and last"]
        E2["States.Timeout · States.HeartbeatTimeout ·<br/>States.TaskFailed · States.Permissions"]
        E3["Lambda.TooManyRequestsException ·<br/>Bedrock throttling"]
        E4["🟥 States.DataLimitExceeded<br/>not caught by States.ALL"]
        E1 ~~~ E2 ~~~ E3 ~~~ E4
    end
    R -.- ERR

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class N,FB run
    class R,C ctrl
    class F warn
```

> **Hook:** *Retry for "try again", Catch for "plan B". Retries run first; Catch only fires when they're exhausted.*

🖼️ [Open as image](diagrams/step-functions/11-error-handling-retry-then-catch.png)

---

## 12. Retry with backoff and jitter

```mermaid
flowchart LR
    A0["Attempt 1<br/>throttled"] -->|"wait 1 s<br/>IntervalSeconds"| A1["Retry 1"]
    A1 -->|"wait 2 s<br/>× BackoffRate 2.0"| A2["Retry 2"]
    A2 -->|"wait 4 s"| A3["Retry 3<br/>MaxAttempts 3 (default)"]
    A3 -->|"still failing"| CT["→ Catch"]
    subgraph TUNE["Tune it"]
        direction TB
        K1["MaxDelaySeconds — cap the wait"]
        K2["JitterStrategy FULL —<br/>spread retries so callers don't stampede"]
        K3["MaxAttempts 0 = never retry"]
        K1 ~~~ K2 ~~~ K3
    end
    A2 -.- TUNE

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A1,A2,A3 ctrl
    class A0,CT warn
```

> **Hook:** *Defaults: 1 s, ×2, 3 tries → 1, 2, 4 seconds. Add a cap and full jitter for Bedrock throttling.*

🖼️ [Open as image](diagrams/step-functions/12-retry-with-backoff-and-jitter.png)

---

## 13. Map: Inline vs Distributed

```mermaid
flowchart LR
    subgraph IN["Inline Map (default)"]
        direction TB
        I1["Input: a JSON array<br/>in the state input"] --> I2["Up to 40 concurrent iterations"] --> I3["Shares the parent's<br/>25,000-event history"]
        I4["Standard or Express"]
    end
    subgraph DI["Distributed Map"]
        direction TB
        D1["ItemReader: items from S3<br/>CSV · JSON · JSONL · Parquet ·<br/>object lists · Athena manifests"] --> D2["Up to 10,000 child executions<br/>each with its own history"] --> D3["ResultWriter → S3"]
        D4["ItemBatcher · MaxConcurrency ·<br/>ToleratedFailurePercentage · redrive"]
        D5["Parent must be Standard<br/>(children can be Express)"]
    end
    IN ~~~ DI

    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class I1,I2,I3 opt
    class D1,D2,D3 run
```

> **Hook:** *A list in hand → Inline (40). Millions of S3 objects → Distributed (10,000 children, results to S3).*

🖼️ [Open as image](diagrams/step-functions/13-map-inline-vs-distributed.png)

---

## 14. Starting, nesting and redriving

```mermaid
flowchart LR
    subgraph START["Start an execution from"]
        direction TB
        S1["API Gateway<br/>(sync Express for request/response)"] ~~~ S2["EventBridge rule<br/>e.g. S3 upload"] ~~~ S3["EventBridge Scheduler"] ~~~ S4["SDK / CLI StartExecution"] ~~~ S5["AgentCore Gateway<br/>(agent tool)"]
    end
    START --> PARENT["Parent workflow"]
    PARENT -->|"states:startExecution.sync<br/>(or .waitForTaskToken)"| CHILD["Child workflow<br/>Standard or Express"]
    PARENT --> F["Step 4 fails"]
    F -->|"Redrive within 14 days<br/>(Standard only)"| RE["Restart from step 4 ·<br/>steps 1–3 not re-run"]
    CAN["Near 25,000 events?<br/>Continue as new: start a fresh execution"]
    PARENT -.- CAN

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class PARENT,CHILD,RE run
    class F warn
```

> **Hook:** *Redrive = resume from the broken step, not from the start. Nest workflows to split big ones and mix Standard with Express.*

🖼️ [Open as image](diagrams/step-functions/14-starting-nesting-and-redriving.png)

---

## 15. Versions, aliases and testing

```mermaid
flowchart LR
    DEF["State machine<br/>latest revision"] -->|"publish"| V1["Version 1<br/>immutable"]
    DEF -->|"publish"| V2["Version 2<br/>immutable"]
    CALL(["Callers start executions<br/>with the alias"]) --> AL["Alias prod<br/>up to two versions"]
    AL -->|"90%"| V1
    AL -->|"10%"| V2
    RB["Roll back = repoint the alias"]
    AL -.- RB
    TS["TestState API<br/>test one state with mocked responses ·<br/>no deploy · good for CI"]
    DEF -.- TS

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class V1,V2 run
    class AL ctrl
```

> **Hook:** *Same idea as Lambda: immutable versions, a weighted alias for canaries, roll back by repointing.*

🖼️ [Open as image](diagrams/step-functions/15-versions-aliases-and-testing.png)

---

## 16. Security and monitoring

```mermaid
flowchart TB
    SM(("State machine"))
    subgraph SEC["Security"]
        direction LR
        S1["Least-privilege<br/>execution role"] ~~~ S2["KMS customer managed keys<br/>for data, logs, activities"] ~~~ S3["VPC endpoints<br/>(PrivateLink)"] ~~~ S4["CloudTrail<br/>API calls"]
    end
    subgraph MON["Monitoring"]
        direction LR
        M1["CloudWatch metrics<br/>ExecutionsFailed · TimedOut ·<br/>Throttled · ExecutionTime"] ~~~ M2["CloudWatch Logs<br/>ALL · ERROR · FATAL ·<br/>🟥 required for Express history"] ~~~ M3["X-Ray tracing"] ~~~ M4["EventBridge events<br/>alert on FAILED / TIMED_OUT"]
    end
    SM --> SEC
    SEC ~~~ MON

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class S1,S2,S3,S4 ctrl
    class M1,M2,M3,M4 run
```

> **Hook:** *Express keeps no history of its own: turn on CloudWatch Logs or you're flying blind.*

🖼️ [Open as image](diagrams/step-functions/16-security-and-monitoring.png)

---

## 17. Prompt chaining with quality gates

```mermaid
flowchart LR
    IN(["Document"]) --> T1["Task: InvokeModel<br/>extract facts"]
    T1 --> G1{"Choice:<br/>facts found?"}
    G1 -->|"no"| F1(["Fail / ask for input"])
    G1 -->|"yes"| P
    subgraph P["Parallel analyses"]
        direction TB
        P1["Summary"] ~~~ P2["Sentiment"] ~~~ P3["Risk score"]
    end
    P --> M["Task: merge results"]
    M --> G2{"Choice:<br/>risk high?"}
    G2 -->|"low"| OK(["Publish"])
    G2 -->|"high"| HA["Task .waitForTaskToken<br/>human review"]
    HA --> OK

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class T1,P1,P2,P3,M,OK run
    class G1,G2,HA ctrl
    class F1 warn
```

> **Hook:** *Chain the calls, gate each step with a Choice, run independent analyses in Parallel, and send risky output to a human.*

🖼️ [Open as image](diagrams/step-functions/17-prompt-chaining-with-quality-gates.png)

---

## 18. ReAct-style agent loop

```mermaid
flowchart LR
    S(["Question"]) --> M["Task: model decides<br/>answer or which tool"]
    M --> C{"Choice"}
    C -->|"tool requested"| T["Task: run the tool<br/>Lambda / HTTP Task"]
    T --> L["Update loop count<br/>(DynamoDB / variable)"]
    L --> LIM{"Under the<br/>loop limit?"}
    LIM -->|"yes"| M
    LIM -->|"no"| F1(["Fail: too many steps"])
    C -->|"final answer"| G["ApplyGuardrail<br/>(SDK integration)"]
    G -->|"safe"| OK(["Succeed"])
    G -->|"unsafe"| F2(["Fail"])

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class M,T,OK run
    class C,LIM,L,G ctrl
    class F1,F2 warn
```

> **Hook:** *The model picks the tool; the state machine counts the loops and slams the door on unsafe output.*

🖼️ [Open as image](diagrams/step-functions/18-react-style-agent-loop.png)

---

## 19. Model fallback and circuit breaker

```mermaid
flowchart LR
    S(["Request"]) --> CB{"Circuit open?<br/>(failure count in DynamoDB)"}
    CB -->|"open"| FB
    CB -->|"closed"| P["Task: primary model"]
    P -->|"throttled"| R["Retry · backoff · jitter"]
    R --> P
    P -->|"retries exhausted → Catch"| REC["Record failure<br/>in DynamoDB"]
    REC --> FB["Task: fallback model"]
    FB -->|"also fails → Catch"| DEG(["Degraded answer"])
    P -->|"success"| OK(["Answer"])
    FB -->|"success"| OK

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class P,OK run
    class CB,R,REC ctrl
    class FB opt
    class DEG warn
```

> **Hook:** *Retry the primary, Catch to the fallback, and stop calling a broken model for a while (circuit breaker).*

🖼️ [Open as image](diagrams/step-functions/19-model-fallback-and-circuit-breaker.png)

---

## 20. Bulk embedding with Distributed Map

```mermaid
flowchart LR
    S3[("S3: millions of documents")] -->|"ItemReader"| DM
    subgraph DM["Distributed Map · MaxConcurrency set to respect model quotas"]
        direction TB
        B["ItemBatcher<br/>e.g. 50 docs per child"] --> CH["Child workflow (Express)<br/>chunk → embed (Bedrock) → write vectors"]
    end
    DM -->|"ResultWriter"| OUT[("S3: results and failures")]
    DM --> VS[("Vector store")]
    TOL["ToleratedFailurePercentage · redrive the Map Run"]
    DM -.- TOL

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class CH run
    class B ctrl
    class S3,OUT,VS opt
```

> **Hook:** *Read from S3, batch, fan out to thousands of children, cap the concurrency so Bedrock doesn't throttle, write results back to S3.*

🖼️ [Open as image](diagrams/step-functions/20-bulk-embedding-with-distributed-map.png)

---

## 21. Fine-tuning pipeline

```mermaid
flowchart LR
    D["Glue / Processing job<br/>.sync — prepare data"] --> FT["createModelCustomizationJob<br/>.sync — wait for training"]
    FT --> EV["Evaluation job"]
    EV --> Q{"Scores good<br/>enough?"}
    Q -->|"no"| F(["Fail · notify"])
    Q -->|"yes"| AP["Task .waitForTaskToken<br/>human approval"]
    AP --> DEP["Deploy<br/>(e.g. Provisioned Throughput /<br/>custom model deployment)"]
    DEP --> OK(["Succeed"])
    X["🟥 Don't poll in a loop — .sync waits for you"]
    FT -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class D,FT,EV,DEP,OK run
    class Q,AP ctrl
    class F,X warn
```

> **Hook:** *Prepare (.sync) → train (.sync) → evaluate → gate → approve (callback) → deploy. Every wait is built in; no polling.*

🖼️ [Open as image](diagrams/step-functions/21-fine-tuning-pipeline.png)

---

## 22. Step Functions vs Flows vs durable functions

```mermaid
flowchart TD
    Q{"Orchestrating<br/>a GenAI workflow"}
    Q -->|"Retries, parallelism, execution history,<br/>human approval, long waits, 200+ services"| SF["🟩 Step Functions"]
    Q -->|"A prompt chain maintained visually<br/>with prompts, KBs and agents as nodes"| FL["Bedrock Flows"]
    Q -->|"Developers want the workflow<br/>in ordinary code, up to a year"| DF["Lambda durable functions"]
    Q -->|"The model should decide<br/>the steps itself"| AG["An agent<br/>(AgentCore) — with Step Functions<br/>for the fixed parts"]
    X["🟥 Flows aren't for human approval or long waits"]
    FL -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class SF run
    class FL,DF,AG opt
    class X warn
```

> **Hook:** *Auditable, long, human-in-the-loop → Step Functions. Visual prompt chain → Flows. Workflow-as-code → durable functions.*

🖼️ [Open as image](diagrams/step-functions/22-step-functions-vs-flows-vs-durable-functions.png)

---

## 23. Exam quick-pick

```mermaid
flowchart TB
    subgraph G3["Scale, recovery and choice"]
        direction LR
        Q9["Millions of S3 objects"] --> A9["Distributed Map"]
        Q10["Wait for Glue / training"] --> A10[".sync integration"]
        Q11["Call a third-party HTTPS API"] --> A11["HTTP Task +<br/>EventBridge connection"]
        Q12["Restart from where it broke"] --> A12["Redrive (14 days)"]
    end
    subgraph G2["Data, time and errors"]
        direction LR
        Q5["Payload over 256 KiB"] --> A5["S3 pointer ·<br/>Input.S3Uri"]
        Q6["Global timeout"] --> A6["State machine<br/>TimeoutSeconds"]
        Q7["Worker may die silently"] --> A7["HeartbeatSeconds"]
        Q8["Fall back to another model"] --> A8["Retry → Catch"]
    end
    subgraph G1["Workflow type"]
        direction LR
        Q1["Human approval, wait days"] --> A1["Standard +<br/>.waitForTaskToken"]
        Q2["High volume, short, idempotent"] --> A2["Express"]
        Q3["Concurrent analyses → branch"] --> A3["Parallel + Choice<br/>+ Retry"]
        Q4["Sync API returning a result"] --> A4["API Gateway →<br/>Synchronous Express"]
    end

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef a fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12 a
```

> **Hook:** *Standard for long and human, Express for fast and many, S3 for big, heartbeat for silent, Catch for plan B, Distributed Map for millions, redrive to resume.*

🖼️ [Open as image](diagrams/step-functions/23-exam-quick-pick.png)
