# Amazon SQS and SNS Notes

> 🖼️ **Prefer pictures?** The [SQS and SNS visual guide](../visual-guides/sqs-sns.md) has diagrams of the main ideas in these notes.

Study notes on **Amazon SQS** and **Amazon SNS** for the AIP-C01 exam, written from the [SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html), the [SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) and the AWS [SQS, SNS or EventBridge decision guide](https://docs.aws.amazon.com/decision-guides/latest/sns-or-sqs-or-eventbridge/sns-or-sqs-or-eventbridge.html) (checked December 2026). SQS is the exam's answer for **buffering and decoupling** slow model calls. SNS is the answer for **telling several subscribers, or people, that something happened**.

> **Recent changes:** SQS **fair queues** for multi-tenant workloads (July 2025), SQS messages up to **1 MiB** (was 256 KB), SNS messages up to **1 MiB** if you raise the topic's limit, and SNS **message data protection closed to new customers** (April 30, 2026).

---

## Contents
1. [SQS vs SNS in one minute](#1-sqs-vs-sns-in-one-minute)
2. [Limits to remember](#2-limits-to-remember)
3. [SQS: message lifecycle and visibility timeout](#3-sqs-message-lifecycle-and-visibility-timeout)
4. [SQS: standard vs FIFO queues](#4-sqs-standard-vs-fifo-queues)
5. [SQS: fair queues for multi-tenant workloads](#5-sqs-fair-queues-for-multi-tenant-workloads)
6. [SQS: polling, batching, delays and large messages](#6-sqs-polling-batching-delays-and-large-messages)
7. [SQS: dead-letter queues and redrive](#7-sqs-dead-letter-queues-and-redrive)
8. [SQS with Lambda](#8-sqs-with-lambda)
9. [SNS: topics and subscriptions](#9-sns-topics-and-subscriptions)
10. [SNS: message filtering](#10-sns-message-filtering)
11. [SNS: retries and dead-letter queues](#11-sns-retries-and-dead-letter-queues)
12. [SNS: FIFO topics, archive and replay](#12-sns-fifo-topics-archive-and-replay)
13. [Fan-out: SNS + SQS](#13-fan-out-sns--sqs)
14. [Security](#14-security)
15. [Monitoring](#15-monitoring)
16. [SQS vs SNS vs EventBridge vs Kinesis](#16-sqs-vs-sns-vs-eventbridge-vs-kinesis)
17. [SQS and SNS in GenAI architectures](#17-sqs-and-sns-in-genai-architectures)
18. [Exam cues and traps](#18-exam-cues-and-traps)

---

## 1. SQS vs SNS in one minute

| | **SQS** | **SNS** |
|---|---|---|
| Model | **Queue**: consumers **pull** (poll) | **Pub/sub topic**: SNS **pushes** to subscribers |
| Who gets a message | One consumer processes each message, then deletes it | **Every** subscriber gets its own copy (unless filtered) |
| Persistence | Kept until deleted or expired (**up to 14 days**) | Not stored for later pickup (only FIFO topics can archive) |
| If the receiver is down | The message waits in the queue | SNS retries, then discards it unless the subscription has a **DLQ** |
| Main use | Decouple, **buffer bursts**, control the processing rate | **Fan out** events, notify people |

They work best **together**: SNS copies the event to several SQS queues, and each queue protects its own consumer.

---

## 2. Limits to remember

**SQS**

| Item | Value |
|---|---|
| Message size | 1 byte to **1 MiB** (a batch request is also 1 MiB in total). Up to **2 GB** through the Extended Client Library and S3 |
| Retention | Default **4 days**, min 60 s, max **14 days** |
| Visibility timeout | Default **30 s**, min 0, max **12 hours** |
| Delay (queue or message) | Default 0, max **15 minutes** |
| Long polling wait | Max **20 s** |
| Batch | Up to **10 messages** per send, receive or delete |
| Backlog | **Unlimited** messages per queue |
| In-flight messages | About **120,000** per queue (standard and FIFO), can be raised through Support |
| Standard throughput | Nearly unlimited |
| FIFO throughput | **300** API calls/s per action, or **3,000 messages/s** with batching. High throughput mode: up to 70,000/s unbatched and 700,000/s batched in the largest Regions |

**SNS**

| Item | Value |
|---|---|
| Message size | Default **256 KiB**, up to **1 MiB** with the topic's `MaximumMessageSize`. Larger: Extended Client Library and S3 |
| Batch | Up to **10 messages** per `PublishBatch` |
| Topics per account | 100,000 standard, 1,000 FIFO |
| Subscriptions per topic | **12.5 million** standard, **100** FIFO |
| Filter policies | 200 per topic, 10,000 per account (soft) |
| FIFO throughput | 3,000 messages/s per topic by default, **300 messages/s per message group** |
| FIFO archive | 1 to **365 days** |

> **Catch with large SNS messages:** above 256 KiB, a topic can only have **SQS, Lambda and Firehose** subscriptions, with at most **100** in total.

---

## 3. SQS: message lifecycle and visibility timeout
1. A producer sends a message. SQS stores copies in **several Availability Zones** before it acknowledges.
2. A consumer receives the message. It **stays in the queue** but becomes invisible to others: it's now **in flight**.
3. The consumer processes it and calls **`DeleteMessage`**. If it doesn't, the message **reappears** when the visibility timeout ends, and is processed again.

**Setting the visibility timeout**
- Set it to the **longest time** a message normally takes to process and delete.
- **Too short:** a second consumer picks up the message while the first is still working, so you get duplicates (and pay for a second model call).
- **Too long:** after a crash, the retry waits for the whole timeout.
- **Unknown processing time:** use a **heartbeat**. Start with about 2 minutes and keep extending it with **`ChangeMessageVisibility`** while the work continues.
- Setting the timeout to **0** hands the message back at once.
- The **12-hour maximum** counts from the first receive. Extending doesn't reset it. For longer work, use **Step Functions** or smaller steps.

---

## 4. SQS: standard vs FIFO queues

| | **Standard** | **FIFO** |
|---|---|---|
| Delivery | **At-least-once** (duplicates possible) | **Exactly-once processing** |
| Order | Best effort | **Strict within a message group** |
| Throughput | Nearly unlimited | 300/s, 3,000/s batched, or high throughput mode |
| Name | Any | Must end in **`.fifo`** |
| `MessageGroupId` | Optional, turns on **fair queues** | **Required**, defines ordering |
| Delay on one message | Yes | No (whole queue only) |
| Use for | Most async work with **idempotent** consumers | Order or duplicates really matter |

**How FIFO works**
- **Message group ID:** messages in one group are handled in order. Different groups are processed **in parallel**, so use many groups (for example one per conversation or customer). One group for everything means no parallelism.
- While a group has a message in flight, its next messages **wait**.
- **Deduplication:** a second message with the same **deduplication ID** within **5 minutes** is accepted but not delivered. Supply the ID yourself, or turn on **content-based deduplication** (a SHA-256 hash of the **body**, not the attributes).
- You **can't convert** a standard queue to FIFO. Create a new one.
- **Not FIFO-compatible:** S3 Event Notifications (route through **EventBridge** instead), Lambda dead-letter queues, Auto Scaling lifecycle hooks, IoT rule actions.

> Exactly-once covers what the queue does. If your consumer calls a model and crashes before deleting the message, the call happens again, so keep consumers **idempotent** with FIFO too.

---

## 5. SQS: fair queues for multi-tenant workloads
- **Problem:** in a shared queue, one tenant sends a flood of messages and everyone else waits behind it (**noisy neighbor**).
- **Fix:** set **`MessageGroupId`** to the tenant ID on a **standard** queue. That's all: no consumer change, no throughput limit, no added latency.
- SQS watches in-flight messages. When one tenant takes a disproportionate share (roughly more than **10%**), it delivers other tenants' messages first.
- The noisy tenant is **not throttled or dropped**; its messages just wait longer. For hard per-tenant limits, use API Gateway usage plans.
- On a standard queue the group ID **doesn't give ordering**.
- Watch the `…InQuietGroups` metrics to confirm that quiet tenants aren't affected.

---

## 6. SQS: polling, batching, delays and large messages

| Feature | What it does |
|---|---|
| **Short polling** (default) | Asks a subset of servers and returns at once, even if empty |
| **Long polling** | Waits up to **20 s** and asks **all** servers. Fewer empty responses, so **lower cost**. Turn on by setting `WaitTimeSeconds` or the queue's `ReceiveMessageWaitTimeSeconds` above 0 |
| **Batch actions** | Up to 10 messages per call for send, delete and visibility changes: cheaper and faster |
| **Delay queue** | Hides every **new** message for up to 15 minutes |
| **Message timer** | The same for one message; overrides the queue delay. Standard queues only |
| **EventBridge Scheduler** | For delays beyond 15 minutes |
| **Extended Client Library** (Java, Python) | Stores the payload in **S3** and sends a reference, up to 2 GB |
| **Temporary Queue Client** | Request-response over SQS without creating a queue per reply |
| **EventBridge Pipes** | Connects a queue to a target (such as Step Functions) with filtering and enrichment, no glue code |

- **Delay vs visibility timeout:** a delay hides a message **when it's sent**; a visibility timeout hides it **after it's received**.

---

## 7. SQS: dead-letter queues and redrive
- A **redrive policy** on the source queue names the DLQ and sets **`maxReceiveCount`**: after that many receives without a delete, SQS moves the message. Too low a value (such as 1) sends messages there after one brief failure.
- The DLQ must be in the **same account and Region**, and **the same type** (a FIFO queue needs a FIFO DLQ).
- **Retention trap:** in a standard queue, a message **keeps its original timestamp** when it moves. After 1 day in the source queue, a 4-day DLQ keeps it only 3 more days. Always give the DLQ **longer retention than the source** (14 days is common). FIFO queues reset the timestamp.
- **DLQ redrive** moves messages back to the source queue or another queue of the same type, at a speed you choose. It **can't filter or change** messages, so fix the consumer first.
- Don't use a DLQ with a FIFO queue if skipping one message would break the order.
- **Alarm** on the DLQ's `ApproximateNumberOfMessagesVisible`. `NumberOfMessagesSent` doesn't count messages that SQS moved there itself.

---

## 8. SQS with Lambda
Lambda polls the queue through an **event source mapping** and deletes messages when the function succeeds. Details are in the [Lambda notes](lambda.md#sqs). The numbers that matter:

- **Visibility timeout ≥ 6 × the function timeout** (plus the batch window). **`maxReceiveCount` ≥ 5**.
- **`ReportBatchItemFailures`:** only failed messages return to the queue. Without it, one failure makes the **whole batch** reappear.
- **Maximum concurrency** (2 to 1,000) limits how many copies of the function one queue can invoke. It's the simplest way to **stay under a Bedrock quota**. Don't set it above the function's reserved concurrency.
- **Provisioned mode** gives faster scaling and higher throughput. You can't combine it with maximum concurrency.
- **FIFO:** at most **one concurrent invocation per message group**.
- Lambda stops at **15 minutes**. For longer jobs, poll the queue from **ECS/Fargate** or start a **Step Functions** workflow.

---

## 9. SNS: topics and subscriptions

| Subscriber type | Endpoints |
|---|---|
| **Application-to-application (A2A)** | **SQS**, **Lambda**, **HTTP/S**, **Data Firehose** |
| **Application-to-person (A2P)** | **Email**, **SMS**, **mobile push** |

- **Standard topics:** highest throughput, all endpoint types, best-effort order, possible duplicates.
- **HTTP/S and email subscribers must confirm** the subscription first. HTTP/S endpoints should also **verify the message signature**.
- **Message format:** SNS normally wraps your message in a **JSON envelope** (type, topic ARN, message, signature). Turn on **raw message delivery** for SQS, HTTP/S or Firehose subscriptions to receive only your message.
- **Lambda subscribers are invoked asynchronously**, so Lambda's own retry rules apply once SNS has handed over the event.
- **Slack or Teams alerts:** use Amazon Q Developer in chat applications for native AWS events, or SNS → Lambda → webhook for your own events.
- **Firehose** subscriptions archive messages to S3, OpenSearch or Redshift.
- SQS queues and Lambda functions can be subscribed from **another account** or **another Region**.

---

## 10. SNS: message filtering
- By default every subscriber gets every message. A **filter policy** (JSON) on the **subscription** lets through only matching ones.
- **`FilterPolicyScope`:** `MessageAttributes` (default) or **`MessageBody`** (the body must be valid JSON, and nested keys are allowed).
- Operators include exact match, `anything-but`, prefix, suffix, wildcard, equals-ignore-case, IP address and numeric ranges.
- Up to **5 keys** per policy, and at most **150** value combinations.
- **Why it's on the exam:** one topic plus filters replaces many topics or `if` statements in consumers. For example, `priority = high` goes to the on-call queue while everything goes to the archive.
- SQS itself **has no routing by content**. Use SNS filters or EventBridge rules in front of it. (A Lambda event source mapping can filter, but it **deletes** SQS messages that don't match.)

---

## 11. SNS: retries and dead-letter queues

| Endpoint | Retries on server-side errors |
|---|---|
| **SQS, Lambda, Firehose** | **100,015 attempts over 23 days** |
| **Email, SMS, mobile push** | 50 attempts over 6 hours |
| **HTTP/S** | The only one with a **custom retry policy**, up to 1 hour in total |

- **Client-side errors aren't retried:** for example a deleted Lambda function or a queue policy that blocks SNS.
- After the last retry, SNS **discards** the message unless the subscription has a DLQ.
- An SNS DLQ is an ordinary **SQS queue**, attached to the **subscription, not the topic**, in the same account and Region. AWS recommends 14 days' retention.

**Three different failure queues, easily confused**

| What failed | Where to catch it |
|---|---|
| SNS couldn't deliver to a subscriber | DLQ on the **SNS subscription** |
| Lambda was invoked by SNS but the **code failed** | Lambda **on-failure destination** or DLQ (after 2 retries) |
| A consumer kept failing on an SQS message | DLQ on the **source SQS queue** |

---

## 12. SNS: FIFO topics, archive and replay
- FIFO topics give **strict order per message group** and **deduplication** (5-minute window).
- They deliver **only to SQS queues**, FIFO or standard. To reach Lambda, go **FIFO topic → SQS queue → Lambda**. Email, SMS, push and HTTP/S subscriptions fail with an error.
- To keep ordering and exactly-once **end to end**, subscribe **FIFO** queues. A standard queue subscriber loses both.
- **High throughput:** set `FifoThroughputScope` to `MessageGroup`. You can't change it back, and deduplication then applies per group.
- **Archive and replay:** the topic stores messages for up to **365 days**, and a subscriber can replay a time window to recover from an outage or fill a new system. FIFO topics only. For standard topics, archive through Firehose.

---

## 13. Fan-out: SNS + SQS
**Publisher → SNS topic → one SQS queue per consumer → consumer**

- **Why not SNS → Lambda directly?** The queue adds **buffering**, a consumer-controlled rate, days of retention, a DLQ and batching. Use SNS → Lambda directly for light, fast work.
- **Why not several consumers on one queue?** They'd **compete** for messages, and each message would reach only one of them.
- **New consumers** subscribe a new queue. The publisher doesn't change.

**Setup steps that get missed**
1. The **queue policy** must allow `sns.amazonaws.com` to call `sqs:SendMessage`, with an **`aws:SourceArn`** condition set to the topic ARN.
2. If the queue is encrypted with KMS, use a **customer managed key** whose policy grants SNS `kms:GenerateDataKey*` and `kms:Decrypt`. You can't edit the AWS managed key's policy.
3. Turn on **raw message delivery** if the consumer expects your original JSON.

---

## 14. Security

| Need | SQS | SNS |
|---|---|---|
| Encryption at rest | **SSE-SQS on by default**; SSE-KMS for your own keys and audit | Optional **SSE with KMS** |
| What's encrypted | The **message body only**, not attributes or names | The **message body only**, not subject or attributes |
| In transit | HTTPS; enforce with an `aws:SecureTransport` condition | The same; avoid plain HTTP endpoints |
| Private access | **Interface VPC endpoint** (PrivateLink) | **Interface VPC endpoint** |
| Access control | IAM policies + **queue policy** (cross-account, SNS, S3) | IAM policies + **topic policy** |

- **Never put PII or prompt text in message attributes:** they aren't encrypted by SSE and show up as metadata.
- **KMS permissions:** producers need `kms:GenerateDataKey` (grant `kms:Decrypt` as well, as the SQS key guide recommends). Consumers need `kms:Decrypt`.
- An **AWS service publishing to an encrypted topic** (such as a CloudWatch alarm) needs a **customer managed key** that allows that service. A silent alarm is often this.
- **SNS message data protection** (audit, mask or block PII) isn't available to new customers since **April 30, 2026**. AWS's replacement: inbound topic → **Lambda that calls Bedrock Guardrails** → clean topic.

---

## 15. Monitoring

| Metric | Tells you |
|---|---|
| SQS **`ApproximateNumberOfMessagesVisible`** | Backlog. **Scale consumers on it**, and alarm on it for DLQs |
| SQS **`ApproximateAgeOfOldestMessage`** | Consumers are falling behind. Best for a **latency target** |
| SQS `ApproximateNumberOfMessagesNotVisible` | In-flight messages (watch the 120,000 limit) |
| SQS `NumberOfEmptyReceives` | Wasted polls: switch to long polling |
| SNS `NumberOfNotificationsFailed` | Deliveries that failed |
| SNS `NumberOfNotificationsFilteredOut` | Messages dropped by filter policies |
| SNS `NumberOfNotificationsRedrivenToDlq` | Messages sent to a subscription's DLQ |

- The **queue attribute** is called `ApproximateNumberOfMessages`; the matching **CloudWatch metric** ends in `Visible`.
- **SNS delivery status logging** writes delivery results and dwell time to CloudWatch Logs for SQS, Lambda, HTTP/S, Firehose and mobile push.
- API calls are in **CloudTrail**.

---

## 16. SQS vs SNS vs EventBridge vs Kinesis

| | **SQS** | **SNS** | **EventBridge** | **Kinesis Data Streams** |
|---|---|---|---|---|
| Model | Queue, pull | Pub/sub, push | Event bus, **rules** → targets | Ordered **stream**, pull |
| Consumers per message | One | Many | Many | Many, each at its own position |
| Filtering | None | Attributes or body | **Richest** content patterns | None built in |
| Order | FIFO queues | FIFO topics | **None** with rules | Per shard |
| Replay | No (DLQ redrive only) | FIFO topics | **Archive and replay** | **Yes**, within retention |
| Retries | Until retention or `maxReceiveCount` | Up to 23 days | **24 hours, 185 attempts** | Until the record expires |
| Pick it for | Buffering, worker pools | High fan-out, email/SMS/push | **AWS service and SaaS events**, schedules, cross-account routing | Real-time analytics, high-volume token or click streams |

- **AWS service state changes** (a Bedrock batch or customization job finishing) arrive in **EventBridge**. A rule can then send them to SNS to notify people.
- **Need ordering?** EventBridge rules are out. (The new **Custom Event Bus** has FIFO subscribers; see the [EventBridge notes](eventbridge.md#9-the-new-custom-event-bus).)
- **Need email or SMS?** SNS.
- **Need the work to wait for a slow consumer?** SQS.

---

## 17. SQS and SNS in GenAI architectures

| Pattern | How it works |
|---|---|
| **Absorb bursts in front of a model** | API Gateway → SQS → Lambda with **maximum concurrency** → Bedrock. The queue holds the peak, so you avoid `ThrottlingException` |
| **Async inference API** | Return a job ID (`202`), queue the prompt, store the answer in DynamoDB or S3, then notify through WebSocket or SNS. Avoids API Gateway's 29-second default timeout |
| **Document ingestion for RAG** | S3 upload → SQS → Lambda or Fargate to parse, chunk and embed. Bad files end up in the **DLQ** instead of blocking the rest |
| **Parallel enrichment** | Upload → SNS → separate queues for summary, entity extraction, embedding and moderation |
| **Multi-tenant fairness** | **Fair queues** with `MessageGroupId` = tenant ID, so one customer's bulk job doesn't delay the others |
| **Ordered conversations** | FIFO queue with `MessageGroupId` = **session ID**: turns stay in order, sessions run in parallel |
| **Priority tiers** | Separate queues (or SNS filters) for premium and standard users, each with its own concurrency |
| **Long prompts or documents** | Store the text in **S3** and queue only the reference (claim check). It also keeps sensitive text out of the queue |
| **Human review** | Step Functions `sqs:sendMessage.waitForTaskToken` queues the task and pauses until a reviewer replies |
| **SageMaker asynchronous inference** | SageMaker queues the requests itself, writes results to S3 and sends optional **SNS** success and error notifications |
| **Alerts** | CloudWatch alarm on tokens, throttles or guardrail blocks → **SNS** → email or chat |

- **Idempotency saves money here:** a duplicate message means a second paid model call and maybe a different answer. Store the message or request ID with a DynamoDB **conditional write** before calling the model.
- **Size the visibility timeout for the slowest model response**, including retries, not the average.
- SQS and SNS **don't stream tokens**. For live output, use `ConverseStream` with Lambda response streaming or WebSocket.
- For **large offline jobs**, Bedrock **batch inference** costs less than draining a queue with on-demand calls.

See also the [Lambda](lambda.md), [API Gateway](api-gateway.md) and [Step Functions](step-functions.md) notes.

---

## 18. Exam cues and traps
- **"Traffic spikes cause Bedrock throttling; requests can wait"** → SQS in front, with Lambda **maximum concurrency**.
- **"Decouple", "buffer", "no message may be lost if the consumer is down"** → SQS.
- **"Notify several systems about one event"** → SNS fan-out to **one SQS queue per system**.
- **"Send an email or SMS to the team"** → SNS.
- **"React to a Bedrock job's state change"** → **EventBridge** rule (then SNS for people), not polling.
- **"Messages are processed twice"** → visibility timeout too short, or the consumer isn't idempotent. Standard queues can always duplicate.
- **"Process each customer's messages in order, but customers in parallel"** → FIFO with `MessageGroupId` = customer ID.
- **"One tenant's bulk load delays everyone"** → fair queues (`MessageGroupId` on a **standard** queue).
- **"The same message keeps failing"** → DLQ with `maxReceiveCount`, then redrive after the fix.
- **"Reduce cost from empty receives"** → long polling (20 s).
- **"Payload larger than 1 MiB"** → S3 plus a reference (Extended Client Library).
- **"Each subscriber wants only some messages"** → SNS **filter policies**, not extra topics.
- **"Delay a message by 2 hours"** → EventBridge Scheduler. SQS delays stop at 15 minutes.
- **"Processing takes longer than 12 hours"** → Step Functions, not a longer visibility timeout.
- **S3 events to a FIFO queue** → not supported directly. Go through **EventBridge**.
- **FIFO topic to Lambda or email** → not supported. Put an SQS queue in front of Lambda; use a standard topic for email.
- **SNS delivers but the queue stays empty** → check the **queue policy**, the KMS key policy and the filter policy.
- **An SNS DLQ doesn't catch Lambda code errors** → use a Lambda on-failure destination.
- **Low latency, user waiting for tokens** → don't use a queue. Use streaming.
