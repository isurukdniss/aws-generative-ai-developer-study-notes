# Amazon Bedrock Notes

> 🖼️ **Prefer pictures?** The [Bedrock visual guide](../visual-guides/bedrock.md) has diagrams of most of these topics.

Study notes on **Amazon Bedrock**, the central service of the AIP-C01 exam, written from the [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) (checked December 2026). This file explains how the parts fit together and which one to choose. For more detail on some topics, follow the links to the [study notes](../notes/study-notes.md).

> **Recent changes:** Access to most models is now **on by default**. **Bedrock Agents** is now "Agents Classic" and has been **closed to new customers since July 30, 2026**; AWS points to **AgentCore**. **Managed Knowledge Bases** are the recommended knowledge base type. New and unlikely to be on the exam yet: **Bedrock Gateway**, **Managed Agents** and **Web Search** ([section 18](#18-new-features-to-recognize)).

---

## Contents
1. [What Bedrock is](#1-what-bedrock-is)
2. [Limits to remember](#2-limits-to-remember)
3. [Endpoints and APIs](#3-endpoints-and-apis)
4. [Getting access: models, IAM and API keys](#4-getting-access-models-iam-and-api-keys)
5. [Converse: tools, structured output, streaming](#5-converse-tools-structured-output-streaming)
6. [Ways to buy inference](#6-ways-to-buy-inference)
7. [Cross-Region inference and inference profiles](#7-cross-region-inference-and-inference-profiles)
8. [Quotas, throttling and errors](#8-quotas-throttling-and-errors)
9. [Prompt caching and other savings](#9-prompt-caching-and-other-savings)
10. [Customizing models](#10-customizing-models)
11. [Knowledge Bases](#11-knowledge-bases)
12. [Guardrails](#12-guardrails)
13. [Prompt Management, Flows and agents](#13-prompt-management-flows-and-agents)
14. [Data Automation](#14-data-automation)
15. [Evaluations](#15-evaluations)
16. [Security and data privacy](#16-security-and-data-privacy)
17. [Monitoring and cost tracking](#17-monitoring-and-cost-tracking)
18. [New features to recognize](#18-new-features-to-recognize)
19. [Bedrock in GenAI architectures](#19-bedrock-in-genai-architectures)
20. [Exam cues and traps](#20-exam-cues-and-traps)

---

## 1. What Bedrock is
- A **fully managed, serverless** service for using **foundation models** from Amazon and other providers through an API. You don't run any servers or GPUs.

| Part | What it does |
|---|---|
| **Inference** | Sends prompts to models |
| **Knowledge Bases** | Managed RAG over your data |
| **Guardrails** | Safety and privacy checks on input and output |
| **Agents Classic / AgentCore** | Models that plan and use tools |
| **Prompt Management** and **Flows** | Versioned prompts; visual workflows |
| **Data Automation** | Turns documents, images, audio and video into structured data |
| **Evaluations** | Scores models and RAG systems |
| **Customization** and **Custom Model Import** | Adapts models or brings your own |
| **Marketplace** | 100+ more models, deployed on endpoints **managed by SageMaker AI** |

- **Bedrock Marketplace isn't serverless.** You choose instances and pay for the endpoint, but you still call it with `InvokeModel` or `Converse`.
- For Bedrock compared with SageMaker AI, see the [SageMaker AI notes](sagemaker-ai.md#2-bedrock-or-sagemaker-ai).

---

## 2. Limits to remember

| Item | Value |
|---|---|
| Batch inference | At least **100** records per job (default quota); job timeout **24 to 168 hours** |
| Batch price | **50% lower** than on-demand for supported models |
| Prompt cache | **5-minute** TTL (1 hour on some models); minimum **512 to 4,096 tokens** per checkpoint; usually up to 4 checkpoints |
| Global cross-Region inference | About **10% cheaper** than geographic |
| Provisioned Throughput commitment | **None, 1 month or 6 months** |
| Reserved tier minimum | **100,000** input and **10,000** output tokens per minute |
| Short-term API key | Up to **12 hours** |
| Request metadata | Up to **16** key-value pairs |
| Guardrails contextual grounding | Source **100,000** characters, query **1,000**, response **5,000** |
| Knowledge base files | **50 MB** each |
| Default chunk size | About **300 tokens** |
| Flows | `InvokeFlow` up to **1 hour**; asynchronous execution up to **24 hours** (preview) |
| Data Automation | Async: **3,000** pages and **500 MB**. Sync: **10** pages and **50 MB** |
| Evaluation dataset | Up to **1,000** prompts |

---

## 3. Endpoints and APIs

**Service endpoints**

| Endpoint | Used for |
|---|---|
| `bedrock` | **Control plane**: customization jobs, guardrails, logging settings, Provisioned Throughput |
| **`bedrock-runtime`** | **Inference**, including `ApplyGuardrail` and `CountTokens` |
| `bedrock-agent` | Build knowledge bases, agents, flows and prompts |
| `bedrock-agent-runtime` | Use them: `Retrieve`, `RetrieveAndGenerate`, `InvokeAgent`, `InvokeFlow`, `Rerank` |
| `bedrock-mantle` | A second inference endpoint, only for OpenAI-compatible and Anthropic APIs. AWS recommends `bedrock-runtime` for most new applications |

**Which inference API?**

| API | Choose it when |
|---|---|
| **Converse / ConverseStream** | **Default for chat.** One request format for every model that supports messages, so switching models is easy. Supports tools and guardrails |
| **InvokeModel / InvokeModelWithResponseStream** | You need the model's **native format**: embeddings, image generation or special parameters |
| **Chat Completions / Responses** | You're moving **existing OpenAI SDK code** |
| **Messages** | You use Anthropic's own request format |
| **Batch** (`CreateModelInvocationJob`) | Thousands of prompts that can wait |

- **IAM trap:** there's no `bedrock:Converse` permission. `Converse` needs **`bedrock:InvokeModel`**, and `ConverseStream` needs **`bedrock:InvokeModelWithResponseStream`**.

---

## 4. Getting access: models, IAM and API keys
- **Most models are enabled by default.** The first call to a third-party model starts an **AWS Marketplace subscription** in the background, which can take up to 15 minutes. It needs `aws-marketplace:Subscribe`, `Unsubscribe` and `ViewSubscriptions`, plus a valid payment method.
- Some Anthropic models also need a one-time **use case form**.
- **To restrict models:** allow only specific model ARNs in **IAM policies**, and block the rest across the organization with **SCPs**.

**API keys (bearer tokens)**

| | **Short-term** | **Long-term** |
|---|---|---|
| Lasts | Up to **12 hours**, or until the session ends | Until the date you set |
| Permissions | Same as the IAM identity that created it | A new **IAM user** created for the key |
| Use for | **Production** | **Exploration only** |

- For applications on AWS, an **IAM role** is still the normal answer.

**Model lifecycle**
- **Active → Legacy → End-of-Life.** Legacy usually lasts **6 months** (45 days for some models). After End-of-Life, **calls fail** and nothing migrates automatically.
- For a Legacy model, you can't start new fine-tuning jobs or buy new Provisioned Throughput.
- The **`LegacyModelInvocations`** metric finds callers you need to move. Keep model IDs in configuration, such as **AppConfig**.

---

## 5. Converse: tools, structured output, streaming

**Main request fields**

| Field | Purpose |
|---|---|
| `modelId` | Model ID or ARN: inference profile, prompt version, provisioned model or custom deployment |
| `messages`, `system` | The conversation and the system prompt |
| `inferenceConfig` | `maxTokens`, `temperature`, `topP`, `stopSequences` |
| `toolConfig` | Tool definitions |
| `guardrailConfig` | Guardrail ID and version |
| `additionalModelRequestFields` | Parameters that only one model supports, such as top-k |
| `requestMetadata` | Tags that appear in the invocation logs |

- **The API is stateless.** Your application sends the earlier messages with every call. Store them in DynamoDB or AgentCore Memory.

**Tool use (function calling)**
1. You send the messages with your tool definitions.
2. The model answers with `stopReason: tool_use`, the tool name and its input.
3. **Your code runs the tool.** The model never runs it itself.
4. You send back a `toolResult` with the same `toolUseId`, and the model finishes its answer.

- **Server-side tools** are the exception: with the Responses API on `bedrock-mantle`, Bedrock can call a Lambda function or an AgentCore Gateway for you.

**Structured output**
- Makes the response **match your JSON Schema**: `outputConfig.textFormat` in Converse, or `strict: true` on a tool definition.
- The first call with a new schema can take up to **about 90 seconds** to compile. The result is cached for 24 hours.
- It's more reliable than asking for JSON in the prompt. It guarantees the **format**, not that the values are **true**.

**Streaming** shows the first words sooner (lower **time to first token**). It doesn't make the full answer finish faster.

**Reasoning** improves multi-step problems, but adds latency and output tokens. Leave it off for simple tasks.

---

## 6. Ways to buy inference

| Option | How it works | Choose it when |
|---|---|---|
| **On-demand, Standard tier** | Pay per token; the default | Normal and variable traffic |
| **Priority tier** | Faster responses at a higher price, no reservation | Customer-facing, latency-sensitive requests |
| **Flex tier** | Cheaper, slower | Evaluations, summaries, background agents |
| **Reserved tier** | Reserved tokens per minute. Extra traffic overflows to Standard | Mission-critical, steady traffic |
| **Batch** | JSONL in S3 in, S3 out, **50% cheaper** | Large jobs that can wait |
| **Provisioned Throughput** | Buy **model units** by the hour | Guaranteed throughput, and some custom models |
| **Latency-optimized** (preview) | `performanceConfig.latency = optimized` on a few models | Fastest response on a supported model |

- Set the tier per request with `service_tier`. Priority, Standard and Flex **share one on-demand quota**.
- **Provisioned Throughput bills until you delete it**, even with no traffic. It doesn't work with inference profiles or batch.
- **Batch:** output order isn't guaranteed, so match results by **`recordId`**. Use EventBridge to learn when a job finishes. For tool calling, use the `InvokeModel` format, not Converse.

---

## 7. Cross-Region inference and inference profiles
An **inference profile** is a resource you use in place of a model ID.

| | **System-defined (cross-Region)** | **Application** |
|---|---|---|
| Created by | AWS | You |
| Purpose | **More throughput**: spreads requests over Regions | **Cost tracking**: add tags for each team or app |
| Example ID | `us.…`, `eu.…`, `global.…` | Your own ARN |

- An application profile can point to a cross-Region one, so you get both benefits.

| | **Geographic** | **Global** |
|---|---|---|
| Data processed in | The US, EU, APAC or another geography | **Any** supported commercial Region |
| Price | Standard | **About 10% cheaper** |
| Choose for | **Data residency** | Cost and throughput |

- **IAM** must allow the inference profile **and** the model in the source Region and every destination Region.
- **SCPs:** geographic profiles need every destination Region allowed. Global profiles need `"aws:RequestedRegion": "unspecified"` allowed.
- Logs and metrics stay in the **source Region**.

---

## 8. Quotas, throttling and errors
- Quotas are per model and per Region, in **tokens per minute (TPM)** and, for some models, **requests per minute (RPM)**.

**How a request uses quota**
- At the start, Bedrock reserves **input tokens + `max_tokens`**. Unused tokens are returned at the end.
- **So a `max_tokens` value that's far too high causes throttling**, even when answers are short. Set it close to the real answer length.
- On some models each output token counts as several quota tokens (the **burndown rate**). This affects your quota, not your bill.
- Cache **reads** don't count toward TPM. Cache **writes** do.

| Error | Meaning | What to do |
|---|---|---|
| **429 `ThrottlingException`** | You passed **your quota** | Backoff with jitter, lower `max_tokens`, smooth traffic with SQS, use cross-Region inference, request an increase |
| **503 `ServiceUnavailable`** or 529 | Bedrock is **short of capacity**. Your quota isn't the problem | Backoff with jitter, cross-Region inference, Reserved tier or Provisioned Throughput |
| **403 `AccessDeniedException`** | IAM, SCP or model subscription problem | Check policies and Marketplace permissions |
| **400 `ValidationException`** | Bad request or input too long | Fix the request. **Don't retry** |

- **A higher quota isn't reserved capacity.** It won't fix 503 errors.
- **`CountTokens`** is free and shows the input size before you call the model.

---

## 9. Prompt caching and other savings
- **Prompt caching** stores the **start of a prompt** (the prefix) so the model doesn't process it again. It lowers input cost and latency.
- **Order matters:** put fixed content first (tools, system prompt, documents) and changing content last. Any change in the prefix causes a miss.
- **Implicit** caching is automatic. **Explicit** caching uses **cache checkpoints** that you place. Neither guarantees a hit; check the cache fields in the response.
- Cache writes can cost **more** than normal input, so caching pays off only when the prefix is reused.

| Technique | Saves money by |
|---|---|
| **Prompt caching** | Reusing a long, repeated **prefix** |
| **Semantic caching** (you build it with a vector store) | Reusing a whole **answer** for similar questions, with no model call |
| **Intelligent Prompt Routing** | Sending easy prompts to a smaller model **in the same family** |
| **Batch** or **Flex** | Accepting slower results |
| **Distillation** | Moving to a smaller model |
| **Global inference profile** | About 10% lower price |

---

## 10. Customizing models
Go in this order: **prompt engineering → RAG → customization**.

| Method | You provide | Choose it when |
|---|---|---|
| **Supervised fine-tuning** | **Labeled** prompt and answer pairs (JSONL in S3) | You need a certain style, format or task skill |
| **Reinforcement fine-tuning** | Prompts and a **reward function** (Lambda or a judge model) | Good answers are easy to **score** but hard to write |
| **Distillation** | Prompts; a **teacher** model writes the answers | You want similar quality from a **smaller, cheaper** model |
| **Continued pre-training** | **Unlabeled** text | Older questions about learning domain vocabulary. No longer listed as a method in the guide |
| **Custom Model Import** | Your own weights from S3 | The model was trained **outside Bedrock** in a supported architecture |

**Running the result**
- **Custom models:** Provisioned Throughput, or an **on-demand custom model deployment** for some base models. You call the deployment's ARN.
- **Imported models:** on-demand only. They don't work with **batch inference** or CloudFormation.
- **Distillation** and **reinforcement fine-tuning** can use your existing **invocation logs** as training data.

---

## 11. Knowledge Bases

| | **Managed** (recommended) | **Customer-managed** |
|---|---|---|
| Vector store | Run by Bedrock | **You choose**: OpenSearch, Aurora, S3 Vectors, Neptune Analytics, Pinecone and others |
| Embedding and reranking | Built in at no extra cost, or your own | You choose |
| Connectors | S3, SharePoint, Confluence, Google Drive, web crawler and more | **S3 and custom** for new setups |
| Agentic retrieval | **Yes** | No |
| Choose it for | Least work, document-level permissions | Control of parsing, chunking and storage |

**Which API?**

| API | Returns |
|---|---|
| **`Retrieve`** | Matching chunks only. You build the prompt and can use any model |
| **`RetrieveAndGenerate`** | A finished answer **with citations** |
| **`GenerateQuery`** | SQL only, for structured data |
| **`Rerank`** | Your documents in a better order |

**Fixing poor answers**

| Problem | Try |
|---|---|
| The right document isn't found | Different chunking, hybrid search |
| Too many weak matches | **Reranking**, metadata filters |
| Exact codes or names are missed | **Hybrid search** (keyword + vector) |
| Users see other teams' documents | **Metadata filters** or document-level permissions |
| Answers are out of date | Run **`StartIngestionJob`** when S3 changes |
| Questions with several parts | Query decomposition or agentic retrieval |

- **Chunking:** fixed-size for general text, **hierarchical** for long structured documents, **semantic** for changes of topic, **none** for short FAQs, and **Lambda** for custom logic.
- Changing the **embedding model** means embedding everything again.
- More: [study notes, section 2](../notes/study-notes.md#2-rag-knowledge-bases-chunking--embeddings) and the [Knowledge Bases visual guide](../visual-guides/knowledge-bases-vector-stores.md).

---

## 12. Guardrails

| Policy | Stops |
|---|---|
| **Content filters** | Hate, insults, sexual content, violence, misconduct and **prompt attacks** |
| **Denied topics** | Subjects you describe, such as investment advice |
| **Word filters** | Exact words and profanity |
| **Sensitive information filters** | PII and custom regex patterns. Can **block or mask** |
| **Contextual grounding** | Answers not supported by the source (**hallucinations**) or off the question |
| **Automated Reasoning** | Answers that break formal rules. **Only reports findings**, so your app must act on them |

**Where to use them**
- In `Converse` and `InvokeModel`, on Knowledge Base, agent and Flow calls, or alone through **`ApplyGuardrail`**. `ApplyGuardrail` needs no model call, so it works for **models outside Bedrock** and for checking input before retrieval.

**Streaming**

| Mode | Behavior |
|---|---|
| **Synchronous** (default) | Text is checked **before** the user sees it. Adds some latency |
| **Asynchronous** | No delay, but users may briefly see bad content. **Can't mask PII** |

**Making guardrails mandatory**
- **One account, by IAM:** deny calls without the approved guardrail, using the **`bedrock:GuardrailIdentifier`** condition key.
- **Whole organization:** **Amazon Bedrock policies in AWS Organizations** apply a guardrail automatically. When several guardrails apply, the strictest control wins.

**Traps**
- With `InvokeModel`, **prompt attack** filtering needs **input tags** around the user's text.
- Masking changes the response, not your **invocation logs**, which can still hold the original text.
- PII filters don't check tool arguments or tool results.
- The **Standard tier** supports more languages and prompt leakage detection, but **requires cross-Region inference**.

---

## 13. Prompt Management, Flows and agents

| Tool | What it does | Choose it when |
|---|---|---|
| **Prompt Management** | Stores prompts with `{{variables}}`, **variants** and immutable **versions** | Several apps share prompts, or you need rollback |
| **Prompt optimization** | Rewrites prompts. The advanced version compares up to **5 models** with your own scoring | You're **moving to another model** |
| **Flows** | Visual workflow of prompts, knowledge bases, conditions and Lambda | The steps are **known in advance** and mostly Bedrock |
| **Step Functions** | General workflows with retries and approvals | Many AWS services, long waits, human approval |
| **AgentCore** | Runs agents built with **any framework or model**, with memory, identity and tools | New agent projects |
| **Agents Classic** | Agents with **action groups** and knowledge bases | Existing customers and older exam questions |

- Call a stored prompt by passing its **version ARN as `modelId`**.
- **Workflow or agent?** If you can draw the steps beforehand, use a workflow. If the model must decide them, use an agent.
- **Agents Classic terms:** an **action group** is a set of tools (OpenAPI schema or function details, run by Lambda). **Return of control** hands the action back to your app. An **alias** points to a version. A **trace** shows the reasoning steps.
- More: [study notes, section 6](../notes/study-notes.md#6-agentic-ai) and the [AgentCore visual guide](../visual-guides/agentic-ai-agentcore.md).

---

## 14. Data Automation
- **Bedrock Data Automation (BDA)** turns **documents, images, audio and video** into structured output with one API.

| Term | Meaning |
|---|---|
| **Standard output** | Default results: text, summaries, transcripts |
| **Custom output** | The exact fields you ask for |
| **Blueprint** | The list of fields for one document type, such as an invoice |
| **Project** | A saved set of output settings and blueprints |

- Use `InvokeDataAutomationAsync` for most files and `InvokeDataAutomation` for small documents that need a quick answer.
- It can also be the **parser** for a knowledge base.
- **BDA or Textract?** BDA for mixed media and fields that need interpretation. Textract for plain text, forms and tables from documents.

---

## 15. Evaluations

| Type | How it scores | Choose it for |
|---|---|---|
| **Automatic** | Set metrics: accuracy, robustness, toxicity | Quick, repeatable checks |
| **LLM-as-a-judge** | A second model scores and **explains** | Quality at scale: helpfulness, correctness |
| **Human** | Your own team rates the answers | Tone, brand voice, expert judgement |
| **RAG: retrieve only** | Context relevance and coverage | Finding out whether **retrieval** is the problem |
| **RAG: retrieve and generate** | Faithfulness, correctness, citations | Checking the full answer |

- Datasets are **JSONL in S3**. You can bring responses from **models or RAG systems outside Bedrock**.
- **Low context relevance** means fix retrieval. **Good context but low faithfulness** means fix the prompt, the model or grounding.

---

## 16. Security and data privacy

| Need | Answer |
|---|---|
| Private access from a VPC | **Interface VPC endpoints** (PrivateLink). Create one per service endpoint you use, for example `bedrock-runtime` **and** `bedrock-agent-runtime` |
| Limit who can use which model | IAM policies on model ARNs, plus SCPs |
| Your own encryption keys | **Customer managed KMS keys** for custom models, knowledge bases, agents and job output |
| Protect training data | S3 encryption and a **VPC configuration** for the job |
| Audit who called what | **CloudTrail** |
| Keep prompts and answers | **Model invocation logging** |

**Data privacy**
- Bedrock **doesn't share your content with model providers**. Fine-tuning data is used **only for your own custom model**.
- **Retention depends on the model.** Some newer models require AWS to keep inputs and outputs for up to 30 days for abuse detection. The **data retention mode** controls this for an account or project: with **`none`**, nothing is retained, and models that require retention are blocked.
- **Prompt injection is your responsibility** under the shared responsibility model. Combine guardrails, input checks, least-privilege tools and human approval for risky actions.

---

## 17. Monitoring and cost tracking

| Question | Look at |
|---|---|
| Is it slow or failing? | **CloudWatch** `AWS/Bedrock`: `InvocationLatency`, `TimeToFirstToken`, `InvocationThrottles`, `InvocationClientErrors`, `InvocationServerErrors` |
| How many tokens? | `InputTokenCount`, `OutputTokenCount`, cache read and write counts |
| What was the prompt and the answer? | **Model invocation logs** in CloudWatch Logs or S3 |
| Who called the API? | **CloudTrail** |
| Has the job finished? | **EventBridge** |

- **Invocation logging is off by default.** Turn it on **in each Region**; the destination must be in the same account and Region.
- `InvocationThrottles` aren't counted in `Invocations` or the error metrics, so alarm on them separately.

| Cost question | Use |
|---|---|
| Cost **per team or application** | **Application inference profiles** with cost allocation tags |
| Cost **per user** | **IAM principal attribution** in Cost Explorer or CUR 2.0 |
| Tokens **per request, tenant or experiment** | **`requestMetadata`** with invocation logs |

- More: [GenAI observability notes](genai-observability.md).

---

## 18. New features to recognize

| Feature | In one line |
|---|---|
| **Bedrock Gateway** (preview) | One governed entry point for models: allowed models, per-user spend limits, routing, retries and failover |
| **Managed Agents** (preview) | Bedrock runs the agent loop for OpenAI or Claude models |
| **Web Search** | Built-in tool that grounds answers in current web results, with citations |
| **Projects** | Separate workloads in one account by access, cost and metrics |

> Don't confuse **Bedrock Gateway** (controls calls to **models**) with **AgentCore Gateway** (turns APIs and Lambda functions into **tools** for agents).

---

## 19. Bedrock in GenAI architectures

| Pattern | How it works |
|---|---|
| **Streaming chat** | API Gateway → Lambda → `ConverseStream`; history in DynamoDB |
| **RAG assistant** | Knowledge base → `RetrieveAndGenerate` + guardrail with contextual grounding |
| **Traffic spikes** | SQS → Lambda with limited concurrency → Bedrock through a cross-Region profile |
| **Nightly bulk job** | S3 → **batch inference** → S3 → EventBridge |
| **Model fallback** | Primary model → another Region → smaller model → cached answer |
| **Document processing** | S3 → BDA → validation → database, with people reviewing low-confidence results |
| **Multi-tenant SaaS** | Metadata filters per tenant, application inference profiles for cost, request metadata for detail |
| **Safe model change** | Evaluation → AppConfig switch → small share of users → everyone |
| **Private workload** | VPC endpoints + customer managed keys + geographic inference profile + logging to an encrypted bucket |

See also the [Lambda](lambda.md), [API Gateway](api-gateway.md), [Step Functions](step-functions.md) and [SQS and SNS](sqs-sns.md) notes.

---

## 20. Exam cues and traps
- **"Switch models with minimal code changes"** → Converse API.
- **"`AccessDenied` on Converse"** → the role needs `bedrock:InvokeModel`.
- **"Throttled although answers are short"** → `max_tokens` is too high.
- **"503 errors after a quota increase"** → it's a capacity problem: cross-Region inference, retries or reserved capacity.
- **"More throughput, data must stay in the EU"** → geographic inference profile. **"Lowest cost, no residency rules"** → global.
- **"Cross-Region inference is denied"** → an SCP blocks a destination Region.
- **"Millions of prompts, results by tomorrow, lowest cost"** → batch inference.
- **"Same long document in every request"** → prompt caching. **"Many users ask the same thing in different words"** → semantic caching.
- **"Track cost per department"** → application inference profiles. **"Per tenant in the logs"** → `requestMetadata`.
- **"Output must match a schema"** → structured output or strict tool use.
- **"Reduce hallucinations in RAG"** → contextual grounding. **"Prove the answer follows policy rules"** → Automated Reasoning.
- **"Hide PII but keep the response"** → sensitive information filter with **mask**, not block.
- **"Same safety rules for a model outside Bedrock"** → `ApplyGuardrail`.
- **"Every account must use the guardrail"** → Bedrock policies in AWS Organizations. **"Reject calls without it"** → `bedrock:GuardrailIdentifier`.
- **"Need chunks only, our own prompt and model"** → `Retrieve`. **"Managed answers with citations"** → `RetrieveAndGenerate`.
- **"Current facts that change every day"** → RAG, not fine-tuning. **"Consistent tone or format"** → fine-tuning.
- **"Same quality from a cheaper model"** → distillation.
- **"Model trained in SageMaker, no servers to manage"** → Custom Model Import.
- **"Invoices, calls and videos into JSON"** → Bedrock Data Automation.
- **"Prompt versions with rollback"** → Prompt Management.
- **"No traffic over the public internet"** → interface VPC endpoints.
- **"Store every prompt and response"** → model invocation logging, **not** CloudTrail.
- **"Start a new agent project today"** → AgentCore. In older questions, action groups and `InvokeAgent` mean Agents Classic.
