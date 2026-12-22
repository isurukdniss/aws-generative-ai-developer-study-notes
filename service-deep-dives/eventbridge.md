# Amazon EventBridge Notes

Study notes on **Amazon EventBridge** for the AIP-C01 exam, written from the [EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html) and the [EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) (checked December 2026). In GenAI systems, EventBridge is the piece that says "something happened, so do this", with no polling.

> **Recent changes:** AWS now offers two kinds of bus you can create. The new **Custom Event Bus** adds retention, FIFO ordering, deduplication and self-service subscribers. The familiar rules-and-targets bus is now called **Custom Event Bus - Classic**. AWS recommends the new one for new applications.
>
> **For the exam:** questions that say "rule" and "target" describe the default bus or a Classic bus. "EventBridge doesn't guarantee order" is true for those buses, and AWS's own SQS/SNS/EventBridge decision guide still says it. These notes describe the default and Classic buses unless they say otherwise; section 9 covers the new bus.

---

## Contents

1. [What EventBridge is](#1-what-eventbridge-is)
2. [Limits to remember](#2-limits-to-remember)
3. [Events and PutEvents](#3-events-and-putevents)
4. [Event buses](#4-event-buses)
5. [Rules and event patterns](#5-rules-and-event-patterns)
6. [Targets and input transformation](#6-targets-and-input-transformation)
7. [Retries, DLQs and idempotency](#7-retries-dlqs-and-idempotency)
8. [Archive and replay](#8-archive-and-replay)
9. [The new Custom Event Bus](#9-the-new-custom-event-bus)
10. [EventBridge Scheduler](#10-eventbridge-scheduler)
11. [EventBridge Pipes](#11-eventbridge-pipes)
12. [API destinations and connections](#12-api-destinations-and-connections)
13. [Schemas](#13-schemas)
14. [Cross-account, cross-Region and failover](#14-cross-account-cross-region-and-failover)
15. [Security](#15-security)
16. [Monitoring and troubleshooting](#16-monitoring-and-troubleshooting)
17. [Choosing the right service](#17-choosing-the-right-service)
18. [EventBridge in GenAI architectures](#18-eventbridge-in-genai-architectures)
19. [Exam cues and traps](#19-exam-cues-and-traps)

---

## 1. What EventBridge is

A **serverless** service that connects applications through events. The producer doesn't know or care who is listening.

| Part | Shape | Use it to |
|---|---|---|
| **Event bus** | Many sources → many targets | Route events by content |
| **Pipes** | One source → one target | Connect a queue or stream to a target, with filtering and enrichment |
| **Scheduler** | A time → one target | Run something once or on a repeating schedule |
| **API destinations** | Event → HTTPS endpoint | Call a SaaS or private API without writing code |
| **Schema registry** | Describes event structure | Discover events and generate code bindings |

EventBridge was formerly **CloudWatch Events**: the same underlying service and API.

---

## 2. Limits to remember

| Item | Limit |
|---|---|
| `PutEvents` request | **10 entries**, **1 MB** total |
| Targets per rule | **5** (not adjustable) |
| Rules per bus | **300** in most Regions (adjustable) |
| Buses per account | 100 per Region (adjustable) |
| Event pattern size | 2,048 characters (adjustable) |
| Default retry for a rule's target | **24 hours, 185 attempts** |
| API destination timeout | **5 seconds** |
| API destination rate | 300 invocations per second each (adjustable) |
| Pipes enrichment response | 6 MB |
| Scheduler precision | **60 seconds** |
| Scheduler flexible time window | 1 to 1,440 minutes |
| Scheduler schedules | 10 million per Region (adjustable) |
| Global endpoint RTO and RPO | 360 seconds expected, 420 maximum |

The new Custom Event Bus has different limits. See [section 9](#9-the-new-custom-event-bus).

---

## 3. Events and PutEvents

An event is JSON with a standard envelope:

```json
{
  "version": "0",
  "id": "6a7e8feb-b491-4cf7-a9f1-bf3703467718",
  "source": "com.mycompany.docs",
  "detail-type": "Document Uploaded",
  "account": "111122223333",
  "region": "us-east-1",
  "time": "2026-12-01T18:43:48Z",
  "resources": [],
  "detail": { "tenant": "acme", "type": "contract", "key": "in/42.pdf" }
}
```

- **`source`** says who sent it (`aws.*` for AWS services). **`detail-type`** says what happened. **`detail`** is the payload.
- **`PutEvents`** can **partly fail**. A successful call can still contain failed entries, so check each result entry and resend the failures.
- **Too big?** Put the payload in **S3** and send its URL. This suits documents, long prompts and model outputs.

**How reliably AWS services send events** depends on the service:

| Delivery type | Meaning | Examples |
|---|---|---|
| **Durable** | Delivered to EventBridge at least once | Amazon S3 |
| **Best effort** | In rare cases an event may never arrive | **Amazon Bedrock**, **SageMaker AI** |

For a critical Bedrock or SageMaker job, add a slow scheduled status check as a safety net.

---

## 4. Event buses

| Bus | What arrives there |
|---|---|
| **Default** | **AWS service events**, automatically. One per account per Region |
| **Custom (Classic)** | Your own events, sent with `PutEvents` |
| **Partner** | Events from a SaaS partner, through a partner event source |
| **Custom Event Bus (new)** | Your own events, plus AWS and partner events through an *event source* ([section 9](#9-the-new-custom-event-bus)) |

- A rule belongs to **one bus** and only sees that bus's events. A rule for S3 or Bedrock events placed on a custom Classic bus matches nothing unless something forwards those events there.
- **CloudTrail** also sends events to the default bus, with `detail-type` **`AWS API Call via CloudTrail`**. Use them to react to an API call that has no direct event.

---

## 5. Rules and event patterns

A **rule** matches events and sends them to its targets **in parallel**. One event can match many rules. An event that matches none is ignored.

An **event pattern** has the same shape as the event. Listed values are arrays:

```json
{
  "source": ["com.mycompany.docs"],
  "detail-type": ["Document Uploaded"],
  "detail": {
    "type": ["contract", "invoice"],
    "key": [{ "suffix": ".pdf" }],
    "pages": [{ "numeric": [">", 0, "<=", 500] }]
  }
}
```

**Different fields = AND. Values in one array = OR.** Use `$or` for OR across different fields.

| Operator | Matches |
|---|---|
| `prefix`, `suffix` | Start or end of a string |
| `equals-ignore-case` | Any casing |
| `anything-but` | Everything except these values |
| `numeric` | A number or range |
| `exists` | Whether the field is present |
| `cidr` | An IP range |
| `wildcard` | `*` anywhere in the string (30 rules with wildcards per bus) |
| `$or` | Any one of several fields |

**Good practice**

- Always filter on **`source`** and **`detail-type`**, then narrow with `detail`.
- **Avoid infinite loops.** A rule on S3 `Object Created` whose target writes to the same bucket triggers itself. Write to another bucket, or filter by prefix.
- Prefer **one target per rule**; it's easier to manage.
- Test patterns in the **EventBridge Sandbox** before you deploy.

> **Patterns match structure, not meaning.** EventBridge can route `type = contract`. It can't decide that free text *sounds like* a complaint. For that, classify with a model first, then publish an event containing the label.

---

## 6. Targets and input transformation

Common targets: **Lambda**, **Step Functions**, **SQS** (standard, fair and FIFO), **SNS**, **SageMaker AI Pipelines**, **Kinesis**, Firehose, ECS tasks, AWS Batch, Glue workflows, CodePipeline, API Gateway, CloudWatch Logs, Redshift, API destinations and **other event buses**.

- Lambda and Step Functions are invoked **asynchronously**. A rule never returns the target's answer to the producer.
- **Amazon Bedrock isn't in the list of rule targets.** Go through Lambda or Step Functions to call a model.

**Input transformer:** reshape the event before the target sees it. Pull values out with JSON path, then place them in a template. It often removes the need for a "glue" Lambda function, such as when turning a job event into a readable SNS message.

---

## 7. Retries, DLQs and idempotency

- **Retriable errors** (target unavailable, network trouble): retried with exponential backoff and jitter for **24 hours and up to 185 attempts** by default. You can lower both for each target.
- **Errors that need a fix** (missing permission, deleted target): **no retries**. They go straight to the DLQ, or are dropped.
- **No DLQ means the event is lost** once retries run out.
- The DLQ is a **standard SQS queue**, set **per target**, not per rule or bus. Its messages carry `RULE_ARN`, `TARGET_ARN` and `ERROR_CODE`.
- The queue needs a **resource policy** that lets EventBridge send to it.

**Two different failures, two different places to look**

| What failed | Where the event ends up |
|---|---|
| EventBridge couldn't **invoke** Lambda | The rule target's **DLQ** |
| Lambda accepted the event, then the **function crashed** | Lambda's own **async retries, DLQ or on-failure destination** ([Lambda notes](lambda.md)) |

**Idempotency:** the same event can arrive more than once, so a repeat must be harmless. Store the event's **`id`** or your own business key in DynamoDB and skip repeats. This matters more than usual when each repeat costs a model call.

---

## 8. Archive and replay

- An **archive** saves events from one bus, optionally filtered by a pattern. Retention is **indefinite by default**, or a number of days you set.
- A **replay** sends a time range of archived events back to **the same bus**.
- Wait about **10 minutes** before you replay recent events, because archiving lags.
- Replayed events carry a **`replay-name`** field. EventBridge uses it to keep them out of the archive, and you can use it to tell a replay from live traffic.
- Uses: recover after fixing a bug, or test a new consumer (such as a new prompt or model version) on real past events.

An archive only holds what arrived **after** you created it. A DLQ holds events that **failed**; an archive holds events that **arrived**.

---

## 9. The new Custom Event Bus

One team runs the bus; other teams and accounts attach their own **subscribers**. A subscriber is one filter, an optional transform and **exactly one target**.

| | **Classic** (rules and targets) | **Custom Event Bus** (subscribers) |
|---|---|---|
| Routing | Rule with up to 5 targets | Subscriber with 1 target |
| Who writes the routing | The bus owner | Each consumer |
| Ordering | None | **FIFO within an event group**, if the subscriber is FIFO |
| Deduplication | None | At publish, within **5 minutes** |
| Retention | None; add an archive | Built in, **1 to 365 days** |
| Replay | From an archive | New subscriber with a past starting position |
| Formats | JSON | JSON, Avro, Protobuf or raw bytes (`PutRawEvents`) |
| Entries per publish call | 10 | 100 |
| Default retries | 24 hours, 185 attempts | **5 minutes, 5 attempts** (can be raised to the same maximum) |
| Cross-account | Bus resource policy | **AWS RAM** share |
| Buses per account | 100 | 5 (adjustable) |

**Details worth knowing**

- **FIFO:** set `EventGroupId` when publishing and `Type` = `FIFO` on the subscriber. A failed delivery holds up **every** group on that subscriber, not just its own.
- **FIFO with Lambda:** use the `REQUEST_RESPONSE` invocation type. With `EVENT`, order is only kept up to Lambda's async queue.
- **Batching:** Lambda and Step Functions targets receive a **JSON array**. Set `MaxBatchSize` to 1 for one event per call.
- **Webhook event sources:** EventBridge hosts an HTTPS URL for an outside system and verifies each request (HMAC signature, static token or basic authentication).
- **Universal targets** call state-changing AWS API actions directly.
- **Not supported:** wildcard patterns, global endpoints, being the target of a rule in another Region, or being the target of a pipe.

---

## 10. EventBridge Scheduler

The recommended way to run things on time. **Scheduled rules** on an event bus still work, but AWS calls them **legacy**.

| | **Scheduler** | **Scheduled rule (legacy)** |
|---|---|---|
| One-time runs | ✅ | ❌ |
| Time zones and daylight saving | ✅ | ❌ UTC only |
| Flexible time window | ✅ | ❌ |
| Scale | Millions of schedules | Uses up the bus's rule quota |
| Targets | 270+ services, 6,000+ API operations | The rule target list |

- **Three schedule types:** `rate(...)`, `cron(...)` and `at(...)` for one time only.
- **Templated targets** cover common calls (Lambda, SQS, SNS, Step Functions and so on). **Universal targets** call almost any AWS API, but **not read-only ones** (`get`, `list`, `describe`, …).
- **Flexible time window** spreads runs out, so thousands of jobs don't all hit a model quota at the same moment.
- Delivery is **at least once**, with a retry policy of up to 24 hours and 185 attempts, and a **standard** SQS queue as DLQ.
- One-time schedules **aren't deleted on their own**. Turn on automatic deletion after completion.
- Each schedule needs an **execution role** to call its target.

---

## 11. EventBridge Pipes

**Source → filter → enrichment → target.** Point to point, with no glue code.

| Stage | Options |
|---|---|
| **Source** | SQS, Kinesis, DynamoDB Streams, Amazon MSK, self-managed Kafka, Amazon MQ |
| **Filter** (optional) | Event patterns. **You pay only for events that match** |
| **Enrichment** (optional) | Lambda, Step Functions (**Express only**), API Gateway, API destination. Called **synchronously** |
| **Target** | Lambda, Step Functions, SQS, SNS standard topics, Kinesis, SageMaker AI Pipelines, event bus and more |

- **Order is kept** from source to target if the source is ordered. This is the older way to get ordering with EventBridge.
- **Batching** works only if every stage supports it.
- **Failures follow the source.** With SQS, the message goes back to the queue and then to **the queue's own DLQ**. With Kinesis or DynamoDB Streams, set a DLQ on the pipe (SQS or SNS).
- **S3 isn't a pipe source.** Use a rule, or send S3 events to SQS first.
- **Need several targets?** Point the pipe at an event bus.

**Example:** SQS queue of support tickets → filter `priority = high` → enrich with a Lambda function that fetches customer history → Step Functions workflow that drafts a reply.

---

## 12. API destinations and connections

- An **API destination** is an HTTPS endpoint used as a target, with a method and an **invocation rate limit** to protect the other side.
- A **connection** holds the sign-in details: **Basic, OAuth or API key**. The secret is stored in **AWS Secrets Manager**.
- **Private APIs** in a VPC or on premises work too, through a **VPC Lattice resource configuration**.
- Step Functions **HTTP Tasks** use the same connections.
- The endpoint must answer within **5 seconds**. It's a poor fit for waiting on a long model response; have it accept the work and finish later.
- A rate limit far below the event rate builds a backlog, and events can expire after the 24-hour retry window.
- Mutual TLS isn't supported.

---

## 13. Schemas

- The **schema registry** holds the structure of AWS events and your own (OpenAPI 3 or JSONSchema Draft 4).
- **Schema discovery** works out schemas from events on a bus.
- **Code bindings** let you use events as typed objects in your code.
- Discovery **doesn't work** on a bus encrypted with a **customer managed key**.
- Discovery sees the **original** event, not the transformed one.

Don't confuse it with the **AWS Glue Schema Registry**, which is for streaming data.

---

## 14. Cross-account, cross-Region and failover

**Bus to bus**

1. The receiver's **bus resource policy** allows the sending account or AWS Organization.
2. The sender creates a rule whose target is the receiver's bus, with an **IAM role**.
3. The receiver creates its own rules on that bus.

Forwarding **doesn't chain**: events received from account A and forwarded by B don't reach account C. The **sender** pays.

**Straight to a service in another account (same Region):** SQS, SNS, Lambda, Kinesis and API Gateway can be cross-account targets. You need an execution role **and** a resource policy on the target.

**Global endpoints** give Regional failover for **custom events**: a Route 53 health check switches traffic to a bus **with the same name** in a second Region. Turn on **event replication**, which is required to recover automatically. Replicated events can be processed in both Regions, so consumers must be **idempotent**.

---

## 15. Security

| Need | Use |
|---|---|
| Let a producer publish | IAM `events:PutEvents` on the **bus ARN** |
| Let another account publish | **Resource policy** on the bus (use `aws:PrincipalOrgID` for an organization) |
| Let EventBridge call a target | An **IAM role** on the target, or a **resource policy** on Lambda, SQS or SNS |
| Private access from a VPC | **Interface endpoint** `com.amazonaws.<region>.events` (`eventsv2` for the new bus) |
| Your own encryption key | **Customer managed KMS key** on the bus. Also set a bus-level **DLQ** for encryption errors |
| Audit configuration changes | CloudTrail |

**Keep sensitive data out of events.** Events can be copied to archives, logs, DLQs and every matching target. Send an ID or an S3 key, not a prompt containing personal data.

---

## 16. Monitoring and troubleshooting

| Metric | What it tells you |
|---|---|
| `MatchedEvents`, `TriggeredRules` | Whether the pattern matches anything |
| `Invocations` | Calls to targets, both successful and failed |
| **`FailedInvocations`** | Calls that failed **permanently** |
| `InvocationsSentToDlq` | Events now waiting in a DLQ. Alarm on this |
| `InvocationsFailedToBeSentToDlq` | The DLQ itself is broken, usually permissions |
| `ThrottledRules` | You're at the invocation quota |
| `IngestionToInvocationStartLatency` | Delay before the target is first called |

**Event bus logs** can go to CloudWatch Logs, S3 or Firehose.

**"My rule isn't working"**

1. **No `TriggeredRules`** → wrong bus, wrong pattern, or the event was never sent. For S3, check that EventBridge is **turned on for the bucket**.
2. **Triggered, but `FailedInvocations`** → a missing permission on the target.
3. **Invoked, but nothing happened** → the target itself failed. Check its logs.

---

## 17. Choosing the right service

| Need | Choose |
|---|---|
| React to an **AWS service** or **SaaS** event | **EventBridge** rule |
| Route by several fields in the content | **EventBridge** rule |
| Hold work for a consumer; smooth out bursts | **SQS** |
| Push one message to very many subscribers, or to **email, SMS or mobile** | **SNS** |
| Several steps in order, with branches, retries or human approval | **Step Functions** |
| One queue or stream → one target, with enrichment | **EventBridge Pipes** |
| Run at a time | **EventBridge Scheduler** |
| Replay an ordered, high-volume stream | **Kinesis Data Streams** |
| Strict order | **SQS FIFO** or **SNS FIFO**; now also a FIFO subscriber on the new Custom Event Bus |

**They combine well:** EventBridge → SQS → Lambda gives you routing *and* a buffer. Without the queue, a burst of events becomes a burst of model calls and throttling. See the [SQS and SNS notes](sqs-sns.md).

**Orchestration or choreography?** Step Functions **directs** each step and knows the state. EventBridge lets services **react** independently, and no one place holds the whole state.

---

## 18. EventBridge in GenAI architectures

### Events from Amazon Bedrock

Bedrock sends these directly to the default bus with `source` = `aws.bedrock`, all **best effort**:

- **Model Customization Job State Change**
- **Batch Inference Job State Change**
- **Bedrock Data Automation Job** Created, Succeeded, Failed With Client Error, Failed With Service Error

```json
{
  "source": ["aws.bedrock"],
  "detail-type": ["Batch Inference Job State Change"],
  "detail": { "status": ["Completed", "Failed"] }
}
```

**A knowledge base ingestion job isn't on that list.** To follow a sync, call `GetIngestionJob`, for example in a Step Functions wait loop.

### Events from SageMaker AI

State changes for training, processing, transform and tuning jobs, endpoints and endpoint deployments, pipeline executions and steps, and **model packages**.

### Common patterns

| Goal | Flow |
|---|---|
| **Keep a knowledge base fresh** | S3 `Object Created` / `Object Deleted` → rule → Lambda → `StartIngestionJob` |
| **Refresh on a timetable** | **Scheduler** → Lambda or Step Functions → sync or re-embed |
| **Act when a batch finishes** | Bedrock batch event → rule → Step Functions → load the results |
| **Tell people a fine-tuning job ended** | Bedrock customization event → rule → input transformer → SNS → email |
| **Deploy an approved model** | Model package becomes `Approved` → rule → CodePipeline or Lambda → deploy |
| **Evaluate every night** | Scheduler → Step Functions → evaluation → alarm if quality drops |
| **Route documents by type** | Classify with a model → `PutEvents` with the label → rules → a workflow for each type |
| **Respond to sensitive data** | **Macie** finding → rule → Lambda → quarantine the object |
| **Connect a SaaS tool** | Partner event → rule → Step Functions → model → API destination |
| **Loosely coupled agents** | Agent A publishes "research done" → rule → agent B starts |

**Two cautions**

- **Many uploads, one sync.** A thousand files means a thousand events, but a knowledge base runs only **one ingestion job at a time**. Collect events in SQS or sync on a schedule.
- **EventBridge isn't for live chat.** Delivery is asynchronous and nothing streams back. For a user waiting on tokens, use a streaming API ([API Gateway notes](api-gateway.md)).

---

## 19. Exam cues and traps

**Cues**

- **"React when a Bedrock batch or fine-tuning job finishes, without polling"** → **EventBridge rule** on `aws.bedrock`.
- **"Notify the team by email when it finishes"** → EventBridge rule → **SNS**.
- **"Update the knowledge base when documents change in S3"** → S3 event → EventBridge → Lambda → `StartIngestionJob`.
- **"Every night at 2 AM local time"** or **"once, next Friday"** → **EventBridge Scheduler**.
- **"Route by content to different services, loosely coupled"** → **event bus rules**.
- **"Events from Zendesk, Salesforce or another SaaS"** → **partner event source**.
- **"Call a third-party API without code or stored credentials"** → **API destination + connection**.
- **"Connect SQS or DynamoDB Streams to Step Functions with filtering and enrichment, least code"** → **Pipes**.
- **"Reprocess last week's events after a bug fix"** → **archive and replay**.
- **"Don't lose events when the target is down"** → **DLQ on the target**, plus retries.
- **"Central security account collects events from all accounts"** → **cross-account event bus**.
- **"Keep accepting events if a Region fails"** → **global endpoint** with event replication.
- **"Start deployment when a model is approved"** → **model package state change** event.
- **"Generate typed classes from events"** → **schema registry** code bindings.

**Traps**

- AWS service events go to the **default bus**, not to your custom Classic bus.
- S3 sends to EventBridge only after you **turn it on for the bucket**.
- A rule has at most **5 targets**.
- The default and Classic buses **don't keep order**. For order, use SQS FIFO, SNS FIFO, Pipes from an ordered source, or the new Custom Event Bus.
- Events can be delivered **more than once**. Consumers must be idempotent.
- Bedrock events are **best effort**, not guaranteed.
- EventBridge **doesn't email people**. SNS does.
- EventBridge **doesn't coordinate steps**. Step Functions does.
- Archives aren't automatic on a Classic bus, and they can't recover events from before they existed.
- The rule's DLQ catches **delivery** failures, not errors inside your function.
- Pipes enrichment supports **Express** workflows only, not Standard.
- A pipe has **one** source and **one** target.
