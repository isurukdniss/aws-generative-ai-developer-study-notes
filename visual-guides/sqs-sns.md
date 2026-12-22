# Amazon SQS and SNS Visual Guide

Pictures of the main ideas in the [SQS and SNS deep dive](../service-deep-dives/sqs-sns.md), which was written from the AWS SQS and SNS Developer Guides. Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/sqs-sns/`](diagrams/sqs-sns/).

**Related guides:** [lambda.md](lambda.md#8-sqs-event-source-mapping) · [api-gateway.md](api-gateway.md) · [step-functions.md](step-functions.md) · end-to-end designs: [architecture-diagrams.md](architecture-diagrams.md)

**Colour key:** 🟦 control / flow · 🟩 recommended / main path · 🟨 option to weigh · 🟥 trap, limit or failure path

---

## Contents

1. [SQS and SNS at a glance](#1-sqs-and-sns-at-a-glance)
2. [Queue or topic?](#2-queue-or-topic)
3. [Which messaging service?](#3-which-messaging-service)
4. [Limits to remember](#4-limits-to-remember)
5. [Life of an SQS message](#5-life-of-an-sqs-message)
6. [Visibility timeout too short](#6-visibility-timeout-too-short)
7. [Standard or FIFO queue?](#7-standard-or-fifo-queue)
8. [FIFO message groups](#8-fifo-message-groups)
9. [Fair queues for many tenants](#9-fair-queues-for-many-tenants)
10. [Polling, delays and large messages](#10-polling-delays-and-large-messages)
11. [Dead-letter queue and redrive](#11-dead-letter-queue-and-redrive)
12. [SQS with Lambda in front of Bedrock](#12-sqs-with-lambda-in-front-of-bedrock)
13. [SNS subscribers](#13-sns-subscribers)
14. [SNS message filtering](#14-sns-message-filtering)
15. [Three failure queues](#15-three-failure-queues)
16. [SNS FIFO topics](#16-sns-fifo-topics)
17. [Fan-out with SNS and SQS](#17-fan-out-with-sns-and-sqs)
18. [Why the queue stays empty](#18-why-the-queue-stays-empty)
19. [Security and monitoring](#19-security-and-monitoring)
20. [Asynchronous inference API](#20-asynchronous-inference-api)
21. [Document ingestion for RAG](#21-document-ingestion-for-rag)
22. [Exam quick-pick](#22-exam-quick-pick)

---

## 1. SQS and SNS at a glance

```mermaid
mindmap
  root((SQS and SNS))
    SQS queue
      Consumers pull
      One consumer per message
      Kept up to 14 days
      Standard or FIFO
    SNS topic
      Pushes to everyone
      SQS and Lambda
      Email, SMS, push
      Filter policies
    Failures
      Visibility timeout
      maxReceiveCount
      Dead-letter queue
      Redrive
    Together
      Fan-out
      One queue per consumer
    GenAI uses
      Absorb bursts
      Async jobs
      Document ingestion
      Alerts
```

> **Hook:** *SQS is a to-do list: one worker takes each task. SNS is a loudspeaker: everyone hears it.*

🖼️ [Open as image](diagrams/sqs-sns/01-sqs-and-sns-at-a-glance.png)

---

## 2. Queue or topic?

```mermaid
flowchart TB
    subgraph S["SQS: pull, one consumer gets each message"]
        direction LR
        P1["Producer"] --> Q[("Queue<br/>message waits<br/>up to 14 days")]
        Q -->|"message 1"| C1["Worker A"]
        Q -->|"message 2"| C2["Worker B"]
    end
    subgraph N["SNS: push, every subscriber gets a copy"]
        direction LR
        P2["Publisher"] --> T{{"Topic<br/>doesn't store<br/>for later pickup"}}
        T -->|"copy"| S1["SQS queue"]
        T -->|"copy"| S2["Lambda"]
        T -->|"copy"| S3["Email"]
    end
    S ~~~ N

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class P1,P2 ctrl
    class Q,C1,C2 run
    class T,S1,S2,S3 opt
```

> **Hook:** *SQS splits the work. SNS copies the news.*

🖼️ [Open as image](diagrams/sqs-sns/02-queue-or-topic.png)

---

## 3. Which messaging service?

```mermaid
flowchart TD
    A{"What do you need?"}
    A -->|"Work must wait for<br/>a slow consumer"| SQS["🟩 SQS<br/>buffer, worker pool"]
    A -->|"Tell many systems,<br/>or email / SMS people"| SNS["🟩 SNS<br/>fan-out, notifications"]
    A -->|"React to AWS or SaaS events,<br/>rich filtering, schedules"| EB["🟩 EventBridge<br/>rules → targets"]
    A -->|"Ordered stream that many<br/>readers can replay"| K["🟩 Kinesis Data Streams<br/>real-time analytics"]
    SQS -.- X1["🟥 No routing by content"]
    SNS -.- X2["🟥 No storage<br/>(FIFO topics can archive)"]
    EB -.- X3["🟥 No ordering<br/>with rules"]
    K -.- X4["🟥 No built-in filtering"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A ctrl
    class SQS,SNS,EB,K run
    class X1,X2,X3,X4 warn
```

> **Hook:** *Wait → SQS. Tell → SNS. React → EventBridge. Stream → Kinesis.*

🖼️ [Open as image](diagrams/sqs-sns/03-which-messaging-service.png)

---

## 4. Limits to remember

```mermaid
flowchart TB
    subgraph A["SQS"]
        direction LR
        A1["Message<br/>1 MiB"] ~~~ A2["Retention<br/>4 days default<br/>14 days max"] ~~~ A3["Visibility<br/>30 s default<br/>12 hours max"] ~~~ A4["Delay<br/>15 min max"] ~~~ A5["Long poll<br/>20 s max"] ~~~ A6["Batch<br/>10 messages"]
    end
    subgraph B["FIFO queue"]
        direction LR
        B1["300 calls/s per action"] ~~~ B2["3,000 messages/s<br/>with batching"] ~~~ B3["Deduplication<br/>window 5 min"]
    end
    subgraph C["SNS"]
        direction LR
        C1["Message<br/>256 KiB default<br/>1 MiB max"] ~~~ C2["12.5 million<br/>subscriptions<br/>per standard topic"] ~~~ C3["100 subscriptions<br/>per FIFO topic"] ~~~ C4["FIFO archive<br/>up to 365 days"]
    end
    A ~~~ B ~~~ C

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class A1,A2,A3,A4,A5,A6 ctrl
    class B1,B2,B3 opt
    class C1,C2,C3,C4 run
```

> **Hook:** *4 and 14 days, 30 seconds and 12 hours, 15-minute delay, 20-second poll, 10 per batch.*

🖼️ [Open as image](diagrams/sqs-sns/04-limits-to-remember.png)

---

## 5. Life of an SQS message

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Visible: SendMessage
    Visible --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Visible: Visibility timeout ends
    InFlight --> DLQ: maxReceiveCount exceeded
    Visible --> Expired: Retention period ends
    Deleted --> [*]
    Expired --> [*]
    state "Visible in queue" as Visible
    state "In flight (hidden)" as InFlight
    state "Dead-letter queue" as DLQ
```

> **Hook:** *Receiving only hides a message. Deleting is what finishes it.*

🖼️ [Open as image](diagrams/sqs-sns/05-life-of-an-sqs-message.png)

---

## 6. Visibility timeout too short

```mermaid
sequenceDiagram
    participant A as Worker A
    participant Q as SQS queue
    participant B as Worker B
    participant M as Bedrock
    Q->>A: Message received, hidden for 30 s
    A->>M: Model call takes 50 s
    Note over Q: After 30 s:<br/>visible again
    Q->>B: Same message received
    B->>M: Second paid model call
    M-->>A: Answer
    A->>Q: DeleteMessage
    M-->>B: Duplicate answer
    Note over A,B: Fix: longer timeout, or a ChangeMessageVisibility heartbeat,<br/>plus an idempotent consumer
```

> **Hook:** *Too short = done twice. Too long = slow retry after a crash. Unknown = heartbeat.*

🖼️ [Open as image](diagrams/sqs-sns/06-visibility-timeout-too-short.png)

---

## 7. Standard or FIFO queue?

```mermaid
flowchart TD
    Q{"Does order matter, or are<br/>duplicates unacceptable?"}
    Q -->|"No: most async work"| S["🟩 Standard queue"]
    Q -->|"Yes"| F["FIFO queue<br/>name ends in .fifo"]
    S --> S1["Nearly unlimited throughput"]
    S --> S2["At-least-once delivery,<br/>best-effort order"]
    S --> S3["Make the consumer idempotent"]
    F --> F1["Strict order within a group"]
    F --> F2["Exactly-once processing"]
    F --> F3["🟥 Lower throughput ·<br/>no direct S3 events ·<br/>can't convert from standard"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class Q ctrl
    class S,S1,S2,S3 run
    class F,F1,F2 opt
    class F3 warn
```

> **Hook:** *Standard = fast crowd. FIFO = numbered tickets.*

🖼️ [Open as image](diagrams/sqs-sns/07-standard-or-fifo-queue.png)

---

## 8. FIFO message groups

```mermaid
flowchart LR
    IN["Incoming<br/>A1 · B1 · A2 · C1 · B2"] --> Q
    subgraph Q["FIFO queue, grouped by MessageGroupId"]
        direction TB
        GA["Chat session A<br/>A1 → A2"]
        GB["Chat session B<br/>B1 → B2"]
        GC["Chat session C<br/>C1"]
    end
    GA -->|"in order"| L1["Consumer 1"]
    GB -->|"in order"| L2["Consumer 2"]
    GC -->|"in order"| L3["Consumer 3"]
    L1 & L2 & L3 ~~~ N["🟥 One group for<br/>everything means<br/>no parallelism"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class IN ctrl
    class GA,GB,GC opt
    class L1,L2,L3 run
    class N warn
```

> **Hook:** *Order inside a group, parallel across groups. Use the session ID as the group.*

🖼️ [Open as image](diagrams/sqs-sns/08-fifo-message-groups.png)

---

## 9. Fair queues for many tenants

```mermaid
flowchart TB
    subgraph B["🟥 Shared standard queue, no group ID"]
        direction LR
        B1["Tenant A<br/>10,000 messages"] --> B2["Tenant B<br/>waits behind A"] --> B3["Tenant C<br/>waits behind A"]
    end
    subgraph G["🟩 Fair queue: MessageGroupId = tenant ID"]
        direction LR
        G1["Tenant B<br/>served promptly"] --> G2["Tenant C<br/>served promptly"] --> G3["Tenant A<br/>backlog waits longer"]
    end
    B -->|"set MessageGroupId<br/>on a STANDARD queue"| G
    G -.- N["A isn't throttled or dropped<br/>Consumers don't change<br/>Fairness, not ordering"]

    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class B1,B2,B3 warn
    class G1,G2,G3 run
    class N opt
```

> **Hook:** *Same field, two jobs: on FIFO it means order, on standard it means fairness.*

🖼️ [Open as image](diagrams/sqs-sns/09-fair-queues-for-many-tenants.png)

---

## 10. Polling, delays and large messages

```mermaid
flowchart TB
    subgraph P["Polling"]
        direction LR
        P1["Too many<br/>empty receives"] --> P2["Long polling<br/>WaitTimeSeconds up to 20"]
    end
    subgraph DL["Delays"]
        direction LR
        D1["Hide when SENT"] --> D2["Delay queue or timer<br/>up to 15 min"]
        D3["Hide when RECEIVED"] --> D4["Visibility timeout<br/>up to 12 hours"]
        D5["Wait more<br/>than 15 min"] --> D6["EventBridge Scheduler"]
    end
    subgraph L["Large messages"]
        direction LR
        L1["Over 1 MiB"] --> L2["Payload in S3,<br/>reference in the queue"]
    end
    P ~~~ DL ~~~ L

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class P1,D1,D3,D5,L1 q
    class P2,D2,D4,D6,L2 run
```

> **Hook:** *Poll long, delay short, and put big things in S3.*

🖼️ [Open as image](diagrams/sqs-sns/10-polling-delays-and-large-messages.png)

---

## 11. Dead-letter queue and redrive

```mermaid
flowchart LR
    P["Producer"] --> Q[("Source queue<br/>retention 4 days")]
    Q -->|"receive"| C["Consumer"]
    C -->|"fails: message<br/>reappears"| Q
    Q -->|"received more than<br/>maxReceiveCount times"| DLQ[("DLQ<br/>retention 14 days")]
    DLQ --> AL["Alarm on<br/>visible messages"]
    AL --> FX["Fix the consumer"]
    FX -->|"DLQ redrive"| Q
    DLQ -.- R["Same queue type,<br/>account and Region<br/>Longer retention than<br/>the source queue"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class P,C ctrl
    class Q,FX run
    class DLQ,AL warn
    class R opt
```

> **Hook:** *Fail a few times, step aside, get fixed, go back in line.*

🖼️ [Open as image](diagrams/sqs-sns/11-dead-letter-queue-and-redrive.png)

---

## 12. SQS with Lambda in front of Bedrock

```mermaid
flowchart TB
    subgraph M["Request path"]
        direction LR
        U["Burst of<br/>requests"] --> Q[("SQS<br/>holds<br/>the peak")] --> E["Event source mapping<br/>maximum concurrency<br/>2 to 1,000"] --> L["Lambda"] --> B["Bedrock<br/>stays under<br/>quota"]
    end
    subgraph K["Settings to get right"]
        direction LR
        K1["Visibility timeout<br/>≥ 6 × function<br/>timeout"] ~~~ K2["maxReceiveCount<br/>≥ 5"] ~~~ K3["ReportBatch<br/>ItemFailures: retry<br/>only failed messages"] ~~~ K4["Work over 15 min:<br/>Fargate or<br/>Step Functions"]
    end
    M ~~~ K

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class U,E,L ctrl
    class Q,B run
    class K1,K2,K3,K4 opt
```

> **Hook:** *The queue takes the hit, maximum concurrency sets the pace: 6× and 5.*

🖼️ [Open as image](diagrams/sqs-sns/12-sqs-with-lambda-in-front-of-bedrock.png)

---

## 13. SNS subscribers

```mermaid
flowchart TB
    P["Publisher"] --> T{{"SNS topic"}}
    T --> A2A
    T --> A2P
    subgraph A2A["To applications"]
        direction LR
        A1["SQS"] ~~~ A2["Lambda<br/>async invoke"] ~~~ A3["HTTP/S<br/>must confirm"] ~~~ A4["Data Firehose<br/>archive to S3"]
    end
    subgraph A2P["To people"]
        direction LR
        B1["Email<br/>must confirm"] ~~~ B2["SMS"] ~~~ B3["Mobile push"]
    end

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class P,T ctrl
    class A1,A2,A3,A4 run
    class B1,B2,B3 opt
```

> **Hook:** *Four for apps, three for people. HTTP and email must say yes first.*

🖼️ [Open as image](diagrams/sqs-sns/13-sns-subscribers.png)

---

## 14. SNS message filtering

```mermaid
flowchart LR
    P["Publish<br/>priority = high<br/>type = guardrail_block"] --> T{{"One topic"}}
    T --> F1{"Filter:<br/>priority = high"}
    T --> F2{"Filter:<br/>type = billing"}
    T --> F3{"No filter"}
    F1 -->|"match"| Q1["🟩 On-call queue"]
    F2 -->|"no match"| Q2["🟥 Billing queue<br/>gets nothing"]
    F3 -->|"everything"| Q3["🟩 Archive queue"]
    Q1 & Q2 & Q3 ~~~ N["Policy sits on<br/>the SUBSCRIPTION<br/>Scope: attributes<br/>(default) or body"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class P,T ctrl
    class F1,F2,F3,N opt
    class Q1,Q3 run
    class Q2 warn
```

> **Hook:** *One topic, many filters. The filter lives on the subscription, not the topic.*

🖼️ [Open as image](diagrams/sqs-sns/14-sns-message-filtering.png)

---

## 15. Three failure queues

```mermaid
flowchart TB
    subgraph A["1 · SNS couldn't deliver"]
        direction LR
        A1["SNS topic"] -->|"retries exhausted, or<br/>client-side error"| A2["DLQ on the<br/>SNS SUBSCRIPTION"]
    end
    subgraph B["2 · SNS delivered, but the Lambda code failed"]
        direction LR
        B1["Lambda"] -->|"after 2 retries"| B2["On-failure destination<br/>on the FUNCTION"]
    end
    subgraph C["3 · An SQS message keeps failing"]
        direction LR
        C1["SQS consumer"] -->|"maxReceiveCount"| C2["DLQ on the<br/>SOURCE QUEUE"]
    end
    A ~~~ B ~~~ C

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A1,B1,C1 ctrl
    class A2,B2,C2 warn
```

> **Hook:** *Ask who failed: the delivery, the function or the consumer. The safety net hangs there.*

🖼️ [Open as image](diagrams/sqs-sns/15-three-failure-queues.png)

---

## 16. SNS FIFO topics

```mermaid
flowchart LR
    P["Publisher<br/>MessageGroupId +<br/>deduplication ID"] --> T{{"FIFO topic<br/>archive up to<br/>365 days"}}
    T -->|"order and exactly-once<br/>kept"| Q1["🟩 FIFO queue"]
    T -->|"both lost"| Q2["🟨 Standard queue"]
    Q1 --> L["Lambda"]
    T -.-x X["🟥 Lambda directly, email,<br/>SMS, push, HTTP/S"]
    T -->|"replay a<br/>time window"| R["New or recovered<br/>subscriber"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class P,T,L ctrl
    class Q1,R run
    class Q2 opt
    class X warn
```

> **Hook:** *A FIFO topic only talks to queues, but it can repeat itself.*

🖼️ [Open as image](diagrams/sqs-sns/16-sns-fifo-topics.png)

---

## 17. Fan-out with SNS and SQS

```mermaid
flowchart LR
    U["Document<br/>uploaded"] --> T{{"SNS topic"}}
    T --> Q1[("Queue")] --> C1["Summarize"]
    T --> Q2[("Queue")] --> C2["Extract entities"]
    T --> Q3[("Queue")] --> C3["Create embeddings"]
    T --> Q4[("Queue")] --> C4["Moderate"]
    C1 & C2 & C3 & C4 ~~~ W["Why a queue each?<br/>Buffering, own pace,<br/>own retries and DLQ"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    class U,T ctrl
    class Q1,Q2,Q3,Q4 run
    class W opt
    class C1,C2,C3,C4 q
```

> **Hook:** *One announcement, one inbox per team.*

🖼️ [Open as image](diagrams/sqs-sns/17-fan-out-with-sns-and-sqs.png)

---

## 18. Why the queue stays empty

```mermaid
flowchart TD
    S["SNS publishes, but<br/>the queue is empty"] --> A{"Queue policy allows<br/>sns.amazonaws.com to<br/>call sqs:SendMessage?"}
    A -->|"No"| A1["Add it, with aws:SourceArn<br/>= the topic ARN"]
    A -->|"Yes"| B{"Queue encrypted<br/>with KMS?"}
    B -->|"Yes"| B1["Customer managed key<br/>that allows SNS<br/>GenerateDataKey*<br/>and Decrypt"]
    B -->|"No, or key is fine"| C{"Filter policy<br/>matches?"}
    C -->|"No"| C1["Fix the attributes,<br/>or FilterPolicyScope"]
    C -->|"Yes"| D1["Check failed deliveries<br/>and the subscription DLQ"]

    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class S warn
    class A,B,C ctrl
    class A1,B1,C1,D1 run
```

> **Hook:** *Policy, key, filter: check the three locks in that order.*

🖼️ [Open as image](diagrams/sqs-sns/18-why-the-queue-stays-empty.png)

---

## 19. Security and monitoring

```mermaid
flowchart TB
    subgraph S["Security"]
        direction LR
        S1["At rest<br/>SQS: on by default<br/>SNS: optional KMS"] ~~~ S2["🟥 Only the BODY is<br/>encrypted: no PII<br/>in attributes"] ~~~ S3["Private access<br/>interface VPC<br/>endpoint"] ~~~ S4["Cross-account<br/>queue or topic<br/>policy"]
    end
    subgraph M["SQS metrics"]
        direction LR
        M1["Backlog, DLQ alarm<br/>ApproximateNumberOf<br/>MessagesVisible"] ~~~ M2["Falling behind<br/>ApproximateAgeOf<br/>OldestMessage"] ~~~ M3["Wasted polls<br/>NumberOfEmptyReceives"]
    end
    subgraph N["SNS metrics"]
        direction LR
        N1["Delivery failed<br/>NumberOfNotifications<br/>Failed"] ~~~ N2["Dropped by a filter<br/>NumberOfNotifications<br/>FilteredOut"]
    end
    S ~~~ M ~~~ N

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class S1,S3,S4 ctrl
    class S2 warn
    class M1,M2,M3 run
    class N1,N2 opt
```

> **Hook:** *Encrypt the body, keep secrets out of attributes, and watch how many and how old.*

🖼️ [Open as image](diagrams/sqs-sns/19-security-and-monitoring.png)

---

## 20. Asynchronous inference API

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as API Gateway + Lambda
    participant Q as SQS
    participant W as Worker Lambda
    participant D as DynamoDB
    participant B as Bedrock
    C->>A: POST prompt
    A->>Q: Queue the job
    A-->>C: 202 Accepted + job ID
    Q->>W: Receive message
    W->>D: Conditional write of job ID (skip duplicates)
    W->>B: Converse
    B-->>W: Answer
    W->>D: Save the answer
    W-->>C: Notify by WebSocket, or the client polls with the job ID
```

> **Hook:** *Take a ticket now, collect the answer later. No 29-second timeout.*

🖼️ [Open as image](diagrams/sqs-sns/20-asynchronous-inference-api.png)

---

## 21. Document ingestion for RAG

```mermaid
flowchart LR
    S3["S3 upload"] --> Q[("SQS")]
    Q --> W["Lambda or Fargate<br/>parse, chunk"]
    W --> E["Bedrock<br/>embeddings"]
    E --> V[("Vector store")]
    Q -->|"bad file fails<br/>repeatedly"| DLQ[("DLQ")]
    DLQ --> AL["CloudWatch alarm"] --> SNS{{"SNS"}} --> T["Email the team"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class S3,W ctrl
    class Q,E,V run
    class DLQ,AL warn
    class SNS,T opt
```

> **Hook:** *One bad PDF goes to the DLQ; the other thousand keep moving.*

🖼️ [Open as image](diagrams/sqs-sns/21-document-ingestion-for-rag.png)

---

## 22. Exam quick-pick

```mermaid
flowchart TB
    subgraph G3["SNS and others"]
        direction LR
        Q9["Each subscriber wants<br/>only some messages"] --> A9["SNS filter policy"]
        Q10["Email or SMS the team"] --> A10["SNS"]
        Q11["Bedrock job changed state"] --> A11["EventBridge rule<br/>(→ SNS for people)"]
        Q12["User waits for tokens"] --> A12["Streaming,<br/>not a queue"]
    end
    subgraph G2["SQS settings"]
        direction LR
        Q5["Processed twice"] --> A5["Longer visibility timeout<br/>+ idempotency"]
        Q6["Same message keeps failing"] --> A6["DLQ + maxReceiveCount"]
        Q7["Pay for empty receives"] --> A7["Long polling"]
        Q8["Payload over 1 MiB"] --> A8["S3 + reference"]
    end
    subgraph G1["Architecture"]
        direction LR
        Q1["Bursts throttle Bedrock"] --> A1["SQS + Lambda<br/>maximum concurrency"]
        Q2["Several systems need<br/>the same event"] --> A2["SNS → one SQS<br/>queue each"]
        Q3["In order per customer,<br/>parallel across them"] --> A3["FIFO + MessageGroupId"]
        Q4["One tenant slows<br/>everyone down"] --> A4["Fair queues"]
    end

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12 run
```

> **Hook:** *Buffer → SQS. Broadcast → SNS. Both → fan-out.*

🖼️ [Open as image](diagrams/sqs-sns/22-exam-quick-pick.png)
