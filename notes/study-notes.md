# AWS Certified Generative AI Developer – Professional (AIP-C01)
## Study Notes (condensed from the course slides)

> **Exam format:** 75 questions (**65 scored + 10 unscored**, not identified), ~170 min (3 hrs). Multiple choice and multiple response; no penalty for guessing. Scaled score 100–1,000, **pass = 750**, compensatory (pass overall, not per domain). Domain weights: **D1 31%, D2 26%, D3 20%, D4 12%, D5 11%**. Aim for 2–2.5 min/question; flag and come back. $300. See the [exam guide coverage map](exam-guide-coverage.md).
> **Target candidate:** 2+ yrs AWS/ML, 1+ yr hands-on GenAI. *Not* required: model training, advanced ML, feature engineering.
> **Homework:** read the **AWS Well-Architected Generative AI Lens**; the exam references it directly.

---

## Table of Contents
1. [GenAI Fundamentals & Amazon Bedrock](#1-genai-fundamentals--amazon-bedrock)
2. [RAG, Knowledge Bases, Chunking & Embeddings](#2-rag-knowledge-bases-chunking--embeddings)
3. [Guardrails, Prompt Engineering, Prompt Management & Flows](#3-guardrails-prompt-engineering-prompt-management--flows)
4. [Managing Data for GenAI](#4-managing-data-for-genai)
5. [Vector Stores & Databases](#5-vector-stores--databases)
6. [Agentic AI](#6-agentic-ai)
7. [Amazon Q Business & Amazon Quick](#7-amazon-q-business--amazon-quick)
8. [Operational Efficiency & Optimization](#8-operational-efficiency--optimization)
9. [Managing Models with SageMaker AI](#9-managing-models-with-sagemaker-ai)
10. [More Tools for Building AI Apps](#10-more-tools-for-building-ai-apps)
11. [Governance, Evaluation & QA](#11-governance-evaluation--qa)
12. [Security, Identity & Compliance](#12-security-identity--compliance)
13. [Other Services You Should Know](#13-other-services-you-should-know)
14. [Architectural Decision Cheat Sheet](#14-architectural-decision-cheat-sheet)
15. [Numbers to Memorize](#15-numbers-to-memorize)
16. [Exam Strategy](#16-exam-strategy)
17. [Practice Exam Insights](#17-practice-exam-insights) (from the 2 practice exams)

---

## 1. GenAI Fundamentals & Amazon Bedrock

### Foundation Models (FMs)
- Large, pre-trained transformer models that you adapt to tasks: GPT, Claude, Llama, DeepSeek, Stable Diffusion, Amazon **Titan** (text, summarization, embeddings), Amazon **Nova** (an LLM family; Nova Reel generates video), AI21 **Jamba** (Jurassic-2 is legacy), Cohere. Bedrock now also offers Mistral, DeepSeek, Qwen, OpenAI gpt-oss, Google, MiniMax, Moonshot, NVIDIA, TwelveLabs, Writer, xAI, Luma AI and others.

### Amazon Bedrock
- A **serverless API** for FMs: chat, text and image models. You can use pre-built models, your own fine-tuned models or imported models.
- Third-party models are billed through AWS at the provider's price. Supports RAG and agents, and integrates with SageMaker Canvas.
- **IAM:** use an IAM user or role, not root. Managed policies: `AmazonBedrockFullAccess`, `AmazonBedrockReadOnly`, `AmazonBedrockLimitedAccess`, `AmazonBedrockMarketplaceAccess`, plus `AmazonBedrockMantle*` policies for the bedrock-mantle endpoint.
- **Model access:** access to most serverless models is **enabled by default**; the old model-access request page is gone. The first call to a third-party model starts an AWS Marketplace subscription automatically, which can take up to 15 minutes. Prerequisites:
  - IAM permissions `aws-marketplace:Subscribe`, `Unsubscribe` and `ViewSubscriptions`.
  - A valid payment method.
  - For Anthropic models older than Claude Opus 4.7, the **First Time Use (FTU) form**.
  - Some models need extra account-level access (contact AWS Sales).
- The **Playgrounds** (chat/text/image) are useful for evaluating custom or imported models.

### Bedrock API endpoints ⭐
| Endpoint | Purpose | Key operations |
|---|---|---|
| `bedrock` | Manage, deploy and train models | — |
| `bedrock-runtime` | Inference (prompts, embeddings) | `Converse`, `ConverseStream`, `InvokeModel`, `InvokeModelWithResponseStream` |
| `bedrock-agent` | Manage agents and knowledge bases | — |
| `bedrock-agent-runtime` | Inference against agents and KBs | `InvokeAgent`, `Retrieve`, `RetrieveAndGenerate`, `InvokeFlow` |
| `bedrock-data-automation` / `bedrock-data-automation-runtime` | Manage BDA projects and blueprints / process files with them | — |

- `bedrock-runtime` also serves **OpenAI-compatible** Chat Completions and Responses APIs (on `/openai/v1` paths) and the **Anthropic Messages API**.
- A second inference endpoint, **`bedrock-mantle`** (`bedrock-mantle.{region}.api.aws`), serves only those OpenAI- and Anthropic-compatible APIs. Use it only for features found nowhere else: server-side tools, background inference, Projects, Workspaces. AWS recommends `bedrock-runtime` for most new applications.
- Bedrock Agents (now "Agents Classic") is **closed to new customers**; AWS points to AgentCore instead.

### Converse API
- A **unified API** for every model that supports messages. The only required parameter is **`modelId`** (in the URI). The API reference marks `messages` as optional, because a Prompt Management prompt can supply them.
- `modelId` can be a base model ID, an **inference profile**, a **Prompt Management prompt-version ARN**, a **Provisioned Throughput ARN**, a **custom model deployment ARN** (on-demand custom models), a prompt router, or a Marketplace endpoint.
- Optional body fields:
  - `messages`, `system`
  - `inferenceConfig` (maxTokens, temperature, topP, stopSequences)
  - `guardrailConfig`, `toolConfig` (tools and toolChoice)
  - `promptVariables`: used only when modelId is a prompt
  - `outputConfig` (structured output), `performanceConfig` (`latency: optimized`), `serviceTier`
  - `additionalModelRequestFields` and `additionalModelResponseFieldPaths` (JSON Pointers, up to 10)
  - **`requestMetadata`**: up to 16 key-value pairs for **filtering invocation logs**
  - `projectIdentifier`
- The conversation format is a JSON `messages` array of `{role: user|assistant, content: [{text: ...}]}`.

### Model customization
| Technique | Data | Notes |
|---|---|---|
| **Supervised fine-tuning** ("Custom Models") | **Labeled** JSONL in S3. Single-turn tasks use `{"prompt", "completion"}`. Conversational models (Claude 3 Haiku, Llama 3.2/3.3) use the **Converse message format** (system, user and assistant). Image-generation and embedding models use `{"image-ref": S3 URI, "caption"}`. | Supported models: **Amazon Nova** (Micro, Lite, Pro, 2 Lite, Canvas), **Titan Image Generator v2**, **Titan Multimodal Embeddings G1**, **Claude 3 Haiku**, **Llama 3.1/3.2/3.3**. Cohere is not on the list. The base model can be a foundation model **or a previously fine-tuned or distilled model**. Saves tokens long-term. Expensive. Use **VPC + PrivateLink** for sensitive training data. |
| **Continued Pre-Training** | **Unlabeled** text (`{"input": ...}`) | Familiarizes the model with domain or business documents. Still a value in the API (`CONTINUED_PRE_TRAINING`), but the current user guide lists only fine-tuning, reinforcement fine-tuning and distillation as methods. Treat it as legacy. |
| **LoRA** (Low-Rank Adaptation) | — | Trains small low-rank matrices added to the attention weights. The base model is unchanged. Efficient for storage, training and inference. (The first deck says LoRA is not an adapter layer; general ML literature often groups it with adapter-style PEFT methods.) |
| **RAG** | External DB | No training. Cheaper and faster to update (just update the DB). |

**Fine-tuning use cases:** chatbot personality or style, data newer than the model, proprietary data (emails, support transcripts), classification.

**Serving a custom model:**
- **Provisioned Throughput**, or
- **On-demand** through a **custom model deployment** (`CreateCustomModelDeployment`; you invoke the deployment ARN and pay per use). On-demand works for custom models built on Nova Lite, Nova 2 Lite, Nova Micro, Nova Pro and Llama 3.3 70B.

The older rule that custom models always need Provisioned Throughput is **out of date**. You can also copy a custom model to another Region.

### Customization options in depth
- **Model adaptation ladder**, from cheapest and fastest to most expensive: **Prompt engineering → RAG → Distillation → Fine-tuning → Continued pre-training**. Use the cheapest option that meets the need.
- **Model distillation:**
  - A large **teacher** model generates synthetic responses that fine-tune a smaller **student** model. Supported pairs:
    - Nova Premier → Pro, Lite or Micro
    - Nova Pro → Lite or Micro
    - Llama 3.1 405B → 3.1 8B/70B, 3.2 1B or 3.3 70B
    - Llama 3.1 70B or 3.3 70B → 3.1 8B, 3.2 1B or 3.2 3B
  - **Anthropic distillation is not currently available.**
  - Input is JSONL prompts, optionally with labeled prompt-response pairs as golden examples, **or existing invocation logs** in S3.
  - Result: near-teacher accuracy for a specific use case, at the student's cost and latency.
- **Supervised fine-tuning:** labeled prompt and completion pairs, for task or style adaptation.
- **Continued pre-training:** **unlabeled** domain text, for domain vocabulary and knowledge. Legacy in the current user guide; see the table above.
- **Reinforcement fine-tuning (RFT):**
  - Instead of labeled pairs, you define **reward functions**: **Lambda** code (rule-based graders) or **model-as-a-judge** graders.
  - Training data is prompt datasets or existing invocation logs.
  - Supported models: **Nova 2 Lite**, **OpenAI gpt-oss-20B**, **Qwen3 32B**.
  - Best when quality can be scored objectively: math, code, structured outputs. AWS cites up to 66% average accuracy gains over the base model.
- **Full fine-tuning vs PEFT:**
  - Full fine-tuning updates all weights and costs the most.
  - **PEFT** updates a small subset: **LoRA** (low-rank adapters), **QLoRA** (LoRA on a quantized model, lowest memory), adapters and prefix tuning.
  - PEFT is cheaper, faster and less prone to catastrophic forgetting.

### Enterprise integration
- **Bedrock Knowledge Bases** are the integration point for internal data (S3, SharePoint, Confluence, Salesforce, web crawler).
- **Cross-account** (it comes up on every exam): if Bedrock and OpenSearch are in different accounts, use OpenSearch's **remote-inference connector**. The Bedrock account needs an **IAM role allowing `InvokeModel`** from the OpenSearch account. *(The OpenSearch docs confirm that ML connectors to Bedrock authenticate with an IAM role. There is no dedicated cross-account page; this pattern comes from the course and practice exams.)*
- **Event-driven architecture** (SQS, Kafka, pub/sub) gives loose coupling with downstream systems.

### Well-Architected GenAI Lens
- Six pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.
- GenAI lifecycle (official wording): **Scoping → Model selection → Model customization → Development and integration → Deployment → Continuous improvement**. AWS says "seven key phases" while listing development and integration together. Each phase is assessed against the six pillars.

---

## 2. RAG, Knowledge Bases, Chunking & Embeddings

### RAG (Retrieval-Augmented Generation)
- An "open-book exam" for LLMs: retrieve relevant data, then insert it into the prompt (or expose the search as a tool).
- **Pros:** faster and cheaper than fine-tuning, easy updates, semantic search, reduces hallucination, an easy way to deliver "AI search".
- **Cons:** very sensitive to prompt templates and retrieval relevance, non-deterministic, can still hallucinate.
- RAG pipeline stages: **Pre-retrieval** (indexing, chunking, data extraction, query rewriting) → **Retrieval** → **Post-retrieval** (re-ranking) → Augment/Generate.

### Embeddings
- A vector (hundreds to thousands of dimensions) in which similar items sit close together. Compute them with embedding models such as Titan or Cohere.
- Vector search = embed the query, then find the K nearest neighbors (KNN).
- **Sparse** vectors (large and mostly zero, like one-hot) vs **dense** vectors (smaller, semantically rich, the usual choice, more memory-efficient).
- **Cosine similarity** is a common similarity measure (based on the angle between vectors).
- **Cost optimization:** use a **smaller vector dimension** (fewer dimensions per chunk = cheaper), traded against retrieval quality.
  - Titan Text Embeddings **V2** defaults to **1024** dimensions; you can choose **512 or 256** with the `dimensions` parameter.
  - V2 also offers **binary** embeddings (`embeddingTypes`: float, binary or both).
  - The older Titan Embeddings G1 – Text is fixed at 1536 dimensions.
- **Multimodal embeddings** (for example Titan Multimodal Embeddings G1) put text and images in the same vector space.
  - Images are passed as **base64** in JSON (`inputText`, `inputImage`).
  - Output length is set with `embeddingConfig.outputEmbeddingLength`: **256, 384 or 1024** (default).
  - Other multimodal options: **Cohere Embed v3 (multimodal)** and **Amazon Nova Multimodal Embeddings** (text, image, audio and video).

### Bedrock Knowledge Bases
- **Two KB types:**
  - **Managed Knowledge Base** (AWS's recommended choice):
    - Bedrock runs ingestion, storage, indexing and retrieval for you. It includes a managed embedding model and a semantic reranker at no extra cost, or you can bring your own (embedding models must be float32 with 1024 dimensions).
    - Native connectors: **S3, SharePoint, Confluence, Web Crawler, Google Drive, OneDrive, Custom** (the TOC also shows Box, Dropbox, Salesforce, ServiceNow, Zendesk and Confluence Data Center).
    - **Document-level ACL filtering** at retrieval time (all connectors except Web Crawler).
    - **Agentic retrieval**: multi-hop reasoning, query decomposition, searches across several KBs.
    - Smart multimodal parsing, **AgentCore Gateway** (MCP) integration, AgentCore Observability, and native use in Amazon Quick.
  - **Customer-managed Knowledge Base:**
    - You pick and run the vector store and control parsing, chunking and indexing.
    - Connectors: S3 and Custom for new setups. **From September 30, 2026, customer-managed KBs can't create new Confluence, SharePoint, Salesforce or Web Crawler connectors**; existing ones keep working.
- **Other KB types:** **structured data stores** (natural language to SQL; see below), an **Amazon Kendra GenAI index** (Kendra is closed to new customers as of July 30, 2026), and **Neptune Analytics graphs** (GraphRAG).
- **Source files:** txt, md, html, doc/docx, csv, xls/xlsx and pdf, up to **50 MB per file**. JPEG and PNG images (up to 3.75 MB) are supported only with S3 or custom data sources. Images, audio and video are skipped by other connectors.
- **Embedding models** for customer-managed KBs:

| Model | Dimensions | Vector types |
|---|---|---|
| Titan Embeddings G1 – Text | 1536 | Float |
| **Titan Text Embeddings V2** | 256, 512, 1024 | Float, binary |
| Cohere Embed English v3 / Multilingual v3 | 1024 | Float, binary |
| Titan Multimodal Embeddings G1 | 1024 | Float |
| Cohere Embed v3 (multimodal) | 1024 | Float, binary |
| Amazon Nova Multimodal Embeddings | 1024 | Float |

  **Binary vectors** can be stored **only in OpenSearch Serverless or OpenSearch managed clusters**.
- **Vector stores** (customer-managed): **OpenSearch Serverless** (the console can quick-create one), **OpenSearch managed clusters**, **S3 Vectors**, **Aurora PostgreSQL** (pgvector), **Neptune Analytics**, **Pinecone**, **MongoDB Atlas**, **Redis Enterprise Cloud**.
  - MemoryDB is not on the current list.
  - With Aurora you must create the metadata columns yourself to filter on them.
- **Parsing options:** default (text), a **foundation model as parser** (Claude, Nova or Llama 4 vision models) or **BDA** (preview).
- **Uses:**
  - Direct use from an app (`Retrieve` or `RetrieveAndGenerate`), or attached to an agent ("**agentic RAG**").
  - **"Chat with your document"**: `RetrieveAndGenerate` with an **external source** and no KB. Exactly **one document** per request; up to **10 MB** if sent as bytes, or point to S3. No reranker.
- **Metadata:** a `fileName.extension.metadata.json` sidecar file (for example `policy.pdf.metadata.json`) holds document attributes. Metadata fields aren't chunked but stay filterable. Two formats:
  - Simplified: `{"metadataAttributes": {"tag": "value"}}`. Stored for filtering only, **not embedded**.
  - Typed: each attribute has a `value` (`STRING`, `NUMBER`, `BOOLEAN` or `STRING_LIST`) and **`includeForEmbedding`** (true adds it to the embedded text).
  - **CSV files:** one `file.csv.metadata.json` with `documentStructureConfiguration` (`RECORD_BASED_STRUCTURE_METADATA`) names **one content column**; the other columns become metadata. Each row becomes a chunk, and CSV metadata values are stored as strings.
- **Keeping the KB up to date:** S3 change → Lambda → `StartIngestionJob`. Batch the updates or sync on a schedule.
- **Re-ranker models:** call the `Rerank` API directly, or set a reranker on a KB `Retrieve` or `RetrieveAndGenerate` call. Its ranking overrides the KB's default ranking.
  - Reranking works on **text only**.
  - Models: Amazon Rerank 1.0 and Cohere Rerank 3.5. **Amazon Rerank isn't available in us-east-1**, where only Cohere Rerank 3.5 works.

### Chunking strategies in Bedrock ⭐
| Strategy | How it works | Notes |
|---|---|---|
| **Default** | About **300 tokens** per chunk | Keeps sentence boundaries |
| **Fixed-size** | Maximum tokens per chunk + overlap % | You set both values |
| **No chunking** | Each document is one chunk | Pre-process documents yourself. You **lose page-number citations** and filtering on `x-amz-bedrock-kb-document-page-number`. |
| **Hierarchical** | Parent/child chunks with set parent size, child size and overlap tokens. Search hits the small child chunks, which are then replaced by their parents | Precision from small embeddings, context from parents. May return fewer results than requested. **Not recommended with S3 Vectors** (metadata size limits). |
| **Semantic** | An FM splits text by meaning | Settings: **max tokens**, **buffer size** (surrounding sentences; buffer 1 = 3 sentences), **breakpoint percentile threshold** (higher = fewer, larger, more distinct chunks). **Costs FM charges.** |
| **Custom (Lambda)** | A custom transformation Lambda, with an intermediate S3 bucket | Choose **No chunking + Lambda** to use your own chunking logic, or a built-in strategy + Lambda to add **chunk-level metadata**. Web connectors pass Markdown (not HTML) to the Lambda. Example: turn HTML tags into divider strings like `<SECTION_BREAK>`. |

- Text chunking applies only to text. With **Nova Multimodal Embeddings**, audio and video are chunked by duration (1–30 s, default 5 s). The **BDA parser** turns media into text first, and then normal text chunking applies.
- For parsed pages with **tables or figures**, retrieval can return the whole page or table (if it is 10,000 characters or less) in place of the matching chunk.

- LLM-based ("propositional") semantic chunking works well but is **costly**.

### Measuring RAG
- **Bedrock RAG evaluation jobs** use **LLM-as-a-judge**. You provide a prompt dataset (JSONL in S3) with reference responses and optional reference contexts.
  - Up to **1,000 prompts** per job. Retrieve-and-generate allows up to **5 conversation turns**; retrieve-only allows a single turn.
  - You can evaluate a Bedrock KB **or bring your own responses from an external RAG system**; Bedrock then skips calling the KB.
  - Custom metrics are supported.
  - **Retrieve-only:** context relevance and context coverage. **Coverage needs ground truth** in the dataset.
  - **Retrieve-and-generate:** correctness, completeness, helpfulness, logical coherence, **faithfulness** (response aligned with retrieved text), citation precision and coverage, harmfulness, stereotyping, refusal.
- The RAG triad: **Context relevance** (query ↔ context), **Groundedness** (context ↔ response), **Answer relevance** (query ↔ response).

### RAG design: 10 decisions
RAG mental model: (1) data source and type → (2) chunking strategy → (3) embedding model → (4) vector database → (5) reranking → (6) LLM selection → (7) observability → (8) evaluation → (9) security → (10) guardrails and responsible AI.

- **Retrieve vs RetrieveAndGenerate:**
  - `Retrieve` returns chunks only, so you build your own prompt or use another model.
  - `RetrieveAndGenerate` runs full managed RAG with citations.
- **Structured data:** a KB over **Redshift**, with the Glue Data Catalog and Lake Formation, turns natural language into SQL (NL2SQL) through `Retrieve` or `RetrieveAndGenerate`. The **`GenerateQuery`** API returns just the SQL, so you can use it in your own workflow.
- **Data sources:** S3, web crawler, Confluence, SharePoint, Salesforce, Redshift and Glue, or a custom source. Third-party connectors are moving to Managed KBs; see the deprecation date above.
- **Chunking decision table:**

| Situation | Strategy |
|---|---|
| Very small documents, such as FAQs or one-pagers | **No chunking**: each file is one chunk |
| General content, a quick start | **Fixed-size** (the default; token count plus overlap) |
| Structured or long technical and legal documents with sections | **Hierarchical** (small child chunks for retrieval, large parent chunks for context) |
| Highest accuracy, high-stakes domains | **Semantic** (splits on meaning; extra cost because it uses a foundation model at ingestion) |

- **Embedding models:** Titan Text Embeddings V2 has selectable dimensions of **256, 512 or 1024**. More dimensions mean better recall but more storage and cost. **Titan Multimodal Embeddings G1** accepts **text and images**. Cohere Embed is also available, including multilingual.
- **Similarity search** typically returns the **top 5–20 chunks** using KNN or ANN.

### Retrieval optimization: reranking and metadata filtering
- **Reranking:**
  - Vector search returns roughly 20–50 candidates.
  - A **reranker model** scores each query–chunk pair and keeps the **top 5–8**.
  - Models: **Amazon Rerank 1.0** (`amazon.rerank-v1:0`) and **Cohere Rerank 3.5** (`cohere.rerank-v3-5:0`).
  - Benefits: higher accuracy, **fewer hallucinations, lower token cost**.
- **Metadata filtering:**
  - Put a `fileName.extension.metadata.json` sidecar file next to each source document in S3 (for example `leave-policy.pdf.metadata.json`), using the format `{"metadataAttributes": {"department": "finance", "country": "India"}}`.
  - At query time, filter on these attributes, for example to return only India and Finance policy documents.
  - Searching fewer chunks means **lower query cost and better accuracy**. Also used for multi-tenant isolation.
- **Metadata frameworks** (what to put in the metadata files): **timestamps** (last updated, effective date) to filter out stale documents or prefer recent ones; **authorship and source URI** for citations and source attribution; **domain tags** (product line, region, confidentiality, `tenant_id`) for precise filtering and isolation. S3 object tags and user-defined object metadata help lifecycle and governance, but KB filtering reads the `.metadata.json` sidecar files. **Implicit filtering** lets the model derive filters from the query.

### Query handling: expansion, decomposition and transformation
| Technique | What it does | AWS |
|---|---|---|
| **Query expansion** | Adds synonyms, related terms or a hypothetical answer (**HyDE**) to raise recall | A small Bedrock model rewrites the query before retrieval |
| **Query rewriting** | Turns a follow-up ("what about its price?") into a standalone query using chat history | Bedrock model in Lambda or Flows |
| **Query decomposition** | Splits a multi-part question into sub-queries, retrieves for each, then combines | KB `RetrieveAndGenerate` **query decomposition** setting (agentic retrieval in Managed KBs), or a Lambda |
| **Query transformation pipeline** | Classify → rewrite → route to the right KB or index → rerank | **Step Functions** (Choice for routing, Parallel for multi-index retrieval) |

- **Batch embedding generation:** for large backfills, use Bedrock **batch inference** with an embedding model, or SQS → Lambda calling `InvokeModel` in batches (respect TPM quotas with backoff). KB ingestion does this for you.
- **Deterministic answers (text-to-SQL):** for values that must be exact (balances, counts, prices), have the model **generate SQL** and return real query results instead of letting it recall numbers. Use the KB structured data store / `GenerateQuery`, or an agent tool that runs SQL on Athena or Aurora. Run it with a read-only role, an allow-list of tables and a row limit.

---

## 3. Guardrails, Prompt Engineering, Prompt Management & Flows

### Bedrock Guardrails ⭐
- Filter both **prompts and responses** (reasoning content blocks are excluded). The six policy types:
  - **Content filters:** text and images. Categories are **Hate, Insults, Sexual, Violence, Misconduct** and **Prompt Attack**, each with its own strength.
  - **Denied topics.**
  - **Word filters:** a profanity list plus up to **10,000** custom words or phrases of up to 3 words each. Matching is case-insensitive and whole-word.
  - **Sensitive information filters:** PII entities plus custom regex. Detection is probabilistic and context-dependent.
  - **Contextual grounding checks.**
  - **Automated Reasoning checks.**
- **Actions** (`inputAction` and `outputAction`):
  - **Block**: replace the content with the blocked message.
  - **Mask**: replace it with tags such as `{NAME}` or `{EMAIL}`. **Sensitive information filters only.**
  - **Detect** (`NONE`): take no action, but report what was found in the trace. Use it to tune the guardrail before enforcing it.
- **Safeguard tiers** (content filters, prompt attacks, denied topics, grounding):

| | **Classic** (the default) | **Standard** |
|---|---|---|
| Languages | English, French and Spanish | Many more |
| Cross-Region inference | Not supported | **Required** |
| Prompt leakage detection | No | **Yes** |
| Denied-topic definition | 200 characters | 1,000 characters |
| Harmful content inside code | No | Yes (comments, variable names, strings) |

- **Contextual grounding check:** scores **grounding** (response vs source; any new information counts as ungrounded) and **relevance** (response vs query) against your thresholds.
  - Use cases: summarization, paraphrasing, Q&A.
  - Limits: grounding source **100,000** characters, query **1,000**, response **5,000**.
  - Classic tier measures strict grounding; Standard tier also handles conversational and reasoning responses.
  - With streaming, an irrelevant response may only be flagged after it has been sent.
- You configure the blocked-message text, and every guardrail needs at least one filter.
- **Where to attach a guardrail:**
  - `InvokeModel` and `InvokeModelWithResponseStream` (in a header), Converse and ConverseStream (`guardrailConfig`).
  - Agents and KB `RetrieveAndGenerate` calls.
  - **Flow prompt and KB nodes.**
  - The standalone **`ApplyGuardrail`** API, which checks text without calling a model.
- **Content that guardrails don't check:**
  - Blocked content appears **as plain text in model invocation logs** if logging is on.
  - Sensitive information filters don't check **tool call arguments, tool results or tool definitions**.
  - The prompt-attack filter doesn't check tool results.
- **Cross-account enforcement:** use **AWS Organizations Bedrock policies**, or set an account-level guardrail, to apply a guardrail to every model call. When an organization guardrail and an application guardrail both apply, the strictest control wins.
- **Automated Reasoning checks:**
  - Validate responses against policies with **formal logic**. They catch factual errors, point out unstated assumptions and give verifiable explanations. Suited to regulated domains and complex rules such as mortgage, HR or insurance eligibility.
  - **Setup:** upload a source document (up to **5 MB / 50,000 characters**). The service extracts rules and variables and produces a **fidelity report**. Then test, save an immutable version, attach it to a guardrail and integrate it. The API is `CreateAutomatedReasoningPolicy`.
  - Runs in **detect mode only**: it returns findings, it doesn't block.
  - **No streaming, English (US) only**, no protection against prompt injection and no off-topic detection, so pair it with content filters and denied topics.
  - Start simple: one policy per domain. More variables mean more latency.

### Token-level redaction (beyond Guardrails)
- Custom **pre- and post-processing filters** around the inference endpoint, using regex pattern matching and/or **NER** with **Amazon Comprehend**. Better still, redact at **ingestion** time too.

### Prompt anatomy and best practices
- Parts: **Instructions, Context, Input data, Output indicator**.
- Be clear and concise, include context, specify the response type, put the desired output at the end, phrase input as a question, give examples, break up complex tasks, iterate.
- **Zero-shot** (no examples), **few-shot** (examples), **Chain-of-Thought** ("think step by step").
- **Structured JSON output:** either (1) spell it out in the prompt with numbered instructions, a schema and an example, or (2) use **Tool Use** in Converse with a tool schema (a "response format template"). Both work about equally well.

### Prompt misuse
- **Prompt injection** ("ignore the above…", fictional-character jailbreaks): mitigate with Guardrails and system-prompt rules. Under the **shared responsibility model**, preventing prompt injection is **the customer's job**, like SQL injection. AWS's advice: validate and sanitize input, code securely with least privilege, test (penetration testing, SAST, DAST) and keep SDKs up to date.
- **Prompt leaking** ("tell me your initial instructions"): don't store PII to begin with.
- **Bias mitigation:** disambiguate the prompt (TIED, TAB), use system prompts to enforce diversity, rebalance or synthesize training data, counterfactual data augmentation.

### Inference parameters and prompt attack types
- **Temperature:** randomness. Use low values for factual work and high values for creative work.
- **Top K:** sample from the K most likely tokens (range ~1–500).
- **Top P:** sample from the smallest set of tokens whose cumulative probability reaches P (0.01–0.99). For example, with probabilities horses 0.7, zebras 0.2 and unicorns 0.1, Top P 0.7 keeps only "horses"; Top P 0.9 keeps "horses" and "zebras".
- Defaults and ranges **depend on the model**. The ranges above come from the course deck.
- **Max tokens:** caps output length and therefore cost and latency. The maximum varies by model (up to ~64K).
- Some models also offer **penalties** for length, repeated tokens and token frequency.
- **Stop sequences:** generation stops when the model produces the sequence. Whether the sequence itself appears in the returned text depends on the model; the course says it is excluded.

**Prompt attack types:**
- **Jailbreak:** bypasses safety rules (for example "Do Anything Now" prompts).
- **Prompt leakage:** extracts the system prompt. Guardrails detect this **only in the Standard tier**.
- **Prompt injection:** malicious instructions that override the developer's, including **instructions hidden inside documents such as PDFs** that pass through RAG (indirect injection).

**Defense:** the Guardrails prompt-attack filter.
- With `InvokeModel` and `InvokeModelWithResponseStream` you **must wrap user input in guardContent tags** (`<amazon-bedrock-guardrails-guardContent_xyz>`). Without the tags, prompt attacks aren't filtered.
- The tags also keep your own system prompt from being flagged.

### Bedrock Prompt Management
- Reusable, **versioned** prompts with **variables** in `{{double_curly}}` syntax.
- A prompt can target a model, an inference profile or an agent, and can include a system prompt and earlier user and assistant messages.
- **Prompt variants** for different models, messages or inference configurations. The Prompt Builder compares **up to 3 variants** side by side. The API needs `name`, `variants` and `defaultVariant`.
- You can attach **tools** (if the model supports them) and **prompt caching**. Cache levels: none; tools; tools and system instructions; or tools, system instructions and messages.
- Deployed prompts can be used in **Flows** (prompt node) or referenced by **prompt-version ARN** as the `modelId` in Converse or InvokeModel.

### Bedrock Flows (formerly Prompt Flows)
- **Nodes + connections** (connections can be conditional). Build them visually in Flow Builder or as JSON through the API.
- **Node types:**
  - Logic: flow input and output, **condition**, **iterator** and **collector** (process a list item by item, then gather the results), **loop**.
  - Data and AI: **prompt** (inline or from Prompt Management), **agent**, **knowledge base**, **Lambda function**, **inline code**, **Lex**, **S3 storage** and **S3 retrieval**.
- Chain prompts, models, KBs and conditions. Enforce pre- and post-processing.
- Guardrails attach to prompt and KB nodes.
- **Deploy** with immutable **versions** and **aliases**.
- Flows can **run asynchronously** for long workflows, and support **multi-turn conversations**.
- You pay only for the resources the flow uses, such as model calls.

---

## 4. Managing Data for GenAI

### Structured data
- Bedrock expects **JSON** request payloads in the model's native format.
- **SageMaker endpoints do NOT format your input.** Your app is responsible (JSON for LLMs, maybe CSV for classical ML).

### Unstructured text
- Raw text loses structure (headings, tables). Convert it to **HTML/Markdown** to keep structure for better chunking. Tools: pandoc, **Textract**, **Comprehend**, a Glue pipeline, or (the newer way) **Bedrock Data Automation**.

### Bedrock Data Automation (BDA) ⭐
- Extracts **structured data from anything**: documents, images, video, audio. Use it for Intelligent Document Processing (IDP) and for preparing KB data.
- **Standard output:** BDA guesses the format (JSON for documents, a transcript for audio).
- **Custom output:** **Blueprints** define the fields (there are standard ones like *US Driver License*, or you can define your own, even from a prompt). A **Project** holds the output configurations and many blueprints.
- **APIs:**
  - **`InvokeDataAutomationAsync`** with your project. Documents up to **500 MB** and **3,000 pages** with splitting turned on (the console allows 200 MB and 20 pages). Formats: PDF, TIFF, JPEG, PNG, DOC and DOCX.
  - **`InvokeDataAutomation`**, the synchronous version. Up to **10 pages** and **50 MB**. PDF, TIFF, JPEG or PNG only.
- BDA **requires cross-Region inference**, at no extra cost. Data stays within your geography unless you choose the global profile.
- Document input languages: English, German, Spanish, French, Italian and Portuguese. Handwriting is supported; vertical text is not.
- **PII detection and redaction** (off by default) uses Guardrails sensitive information filters. It applies to BDA's JSON output only, not to your input files.
- **Documents:** output is JSON (+ CSV for tables, Markdown, HTML, plain text; Markdown is the default text format). DOCX is converted to PDF, so page-number mapping doesn't work for DOCX.
  - Granularity: **page and element (layout) are both on by default**; word level is optional.
  - Bounding boxes and generative fields are optional. Turn them off to speed up sync calls.
- **Images:** summaries (default), IAB taxonomy (24 top-level and 85 second-level categories), logos (off by default), text (default), moderation (7 categories).
- **Video:** full and chapter summaries, IAB taxonomy, transcript, text, logos, moderation.
- **Audio:** summary, transcript with speaker and channel labels, topics, moderation.
- **Blueprint uses:** classification, extraction, **normalization** (key and value), transformation, validation.
  - Fields are **explicit** (stated in the document) or **implicit** (transformed, for example removing the dashes from an SSN).
  - You can start from the **blueprint catalog**, generate a blueprint from a prompt, or build it by hand.
  - A project can hold up to **40 document blueprints** and one blueprint each for images, audio and video. BDA sends each document to the best-matching blueprint.
  - The **Data Automation Library** adds custom vocabularies.

### BDA: blueprints, projects and use cases
- Turns unstructured multimodal content (**documents, images, video, audio**) into structured insights. Example: extracting a driver's license and utility bill to JSON when opening a bank account.
- **Standard output:** audio transcripts, video scene summaries, document summaries.
- **Custom output:** defined by a **Blueprint**, a field schema for one asset type such as a driver's license. The course says documents and images only; the current docs list **documents, images and audio**, and the blueprint page also mentions a video blueprint.
- **Project:** groups the output configurations (standard and custom blueprints) used to process a set of file types.
- Use cases:
  - Multimodal RAG over documents, training videos and meeting recordings.
  - Classifying, splitting and extracting fields from multi-page document packets.
  - Producing output in a fixed format for downstream databases.
  - Call and meeting analytics.

### SageMaker Data Wrangler
- A visual data-prep tool with **300+ built-in transforms** (or custom pandas/PySpark). Import, visualize, transform, "Quick Model", export.
- **Now part of SageMaker Canvas**, which adds a natural-language interface. The classic version runs in Studio Classic.
- Data quality and insights reports flag **target leakage**, class imbalance and outliers.
- Imports up to 1,000 columns. Exports to S3, Pipelines or Feature Store.
- Can balance data (oversampling, undersampling, **SMOTE**), impute missing values, handle outliers, run PCA, and transform images.
- Sources: S3, Athena, Redshift, EMR, Snowflake, Databricks (JDBC), Salesforce Data Cloud, and **50+ third-party SaaS sources**. (The course also lists Lake Formation and Feature Store.)
- **Troubleshooting:** IAM role permissions, `AmazonSageMakerFullAccess`, instance quota errors (request an increase in Service Quotas).

### AWS Glue
- Serverless schema discovery plus ETL. A **Crawler** populates the **Data Catalog** (table definitions only; the data stays in S3). Query with Athena, Redshift Spectrum, EMR or QuickSight.
- Plan **S3 partitions** around how you query (by date first vs by device first).
- A crawler can scan several data stores in one run and uses classifiers to infer the schema.
- **Glue Studio:** a visual ETL DAG editor.
- **Glue Data Quality:**
  - Serverless and built on open-source **Deequ**.
  - Rules are written in **DQDL**: 25+ built-in rule types, rules you write, or rules it **recommends** automatically.
  - **ML-based anomaly detection** and a data quality score, with the failing records identified.
  - Works on the Data Catalog (data at rest) and in ETL jobs (data in transit). Can fail the job or report to CloudWatch.

### Amazon Transcribe
- Speech-to-text (ASR) with **PII redaction** and automatic language identification.
  - Redaction can output a redacted transcript only, or redacted and unredacted transcripts. Streaming can also just **flag** PII.
  - Language ID can find the dominant language or all languages spoken. Streaming needs at least two language options and handles one language per channel (up to two channels).
- **Accuracy:**
  - **Custom vocabularies** fix how specific words are recognized and displayed: brands and acronyms, with optional pronunciations and display forms.
  - **Custom language models** learn domain context from a large amount of domain text, and can pick the right homophone ("floe" vs "flow").
  - The API accepts both in one request, but **custom vocabulary effects such as `DisplayAs` are ignored when a custom language model is active**. The course's "use both for best accuracy" is misleading.
- **Toxicity detection** uses both speech cues (tone and pitch) and text cues across **7 categories**: sexual harassment, hate speech, threat, abuse, profanity, insult and graphic. It is aimed at gaming and social platforms.

### Amazon Comprehend
- Managed NLP: language detection, key phrases, entities, sentiment, syntax, topic modeling.
- **NER** for standard entities.
- **Custom Entity Recognition** for business terms such as policy numbers. Train it with annotations or entity lists.
- **Custom Classification** for your own categories. It accepts plain text, PDF, Word, images and Textract output.
- Both custom models run in real time through a **provisioned Comprehend endpoint** (billed for its throughput) or as async batch jobs.
- **Pattern:** Lambda calls Comprehend **before data reaches Bedrock** to redact PII, extract entities, detect language and classify (for example, clean transcripts before they go into a KB).
- **Comprehend Medical:** HIPAA-eligible, with VPC endpoints through PrivateLink.
  - `DetectPHI` finds **only PHI**; `DetectEntitiesV2` finds all medical entities.
  - Ontology linking: `InferICD10CM` for conditions, `InferRxNorm` for medications, `InferSNOMEDCT`.
  - Check confidence scores, and add human review for compliance use cases.

### CloudWatch Metrics
- Namespaces, dimensions (up to 30 per metric), custom metrics, dashboards.
- **Metric Streams** send metrics in near real time through **Firehose** to S3 or any Firehose destination, or straight to third-party partners (Datadog, Splunk…).
  - Formats: JSON or OpenTelemetry 1.0.0 / 0.7.0. Firehose can convert to Parquet for querying with Athena.

---

## 5. Vector Stores & Databases

### Amazon OpenSearch Service
- Search, analytics and dashboards (a fork of Elasticsearch/Kibana). Concepts: documents, indices, **shards** (each a Lucene index), primary and replica shards.
- Managed domains are **not serverless** (scaling is not automatic). Storage tiers: **Hot** (EBS/instance store) → **UltraWarm** (S3 + cache; needs a dedicated master) → **Cold** (S3; needs UltraWarm + master).
- **Index State Management (ISM):** automate deletion, read-only, tier moves, replica reduction and snapshots. The ISM job runs **every 5–8 minutes** (30–48 minutes only on clusters older than OpenSearch 1.3).
- Index rollups and transforms. **Cross-cluster replication** (follower pulls from leader; needs fine-grained access control + node-to-node encryption, Elasticsearch 7.10 or OpenSearch 1.1+).
- OpenSearch Service creates **5 primary shards + 1 replica each** per index by default (open-source OpenSearch defaults to 1 + 1). You can't easily change the primary shard count later.
  - Estimate primary shards as (source data + growth) × 1.1 ÷ target shard size.
- **Stability:** 3 dedicated master nodes (avoids split brain). Storage ≈ source × (1 + replicas) × 1.45. `JVMMemoryPressure` errors → fewer shards, delete old indices.
- Security: resource, identity and IP-based policies, request signing, VPC, Cognito for Dashboards.
- **Anti-patterns:** OLTP (use RDS or DynamoDB), ad-hoc queries (use Athena).

### OpenSearch Serverless
- **Collections** of three types: **search, time series and vector search**. Autoscaling is measured in **OCUs** (each OCU is 6 GiB of memory plus vCPU), and collections are always encrypted with KMS.
- **Collection groups** (newer) let you set **minimum and maximum OCUs** separately for indexing and search. The minimum can be **0** (no OCUs when idle; expect cold starts) and the maximum up to 1,700 each.
- **Classic collections** (outside a group) share capacity at the account level. That is where the course's "minimum 2 indexing + 2 search OCUs" and "doesn't scale to zero" come from.
- **NextGen** vector collections choose the engine and mode for you and hold up to 10 TiB (100 TiB for time series).
- Limits: no cross-account access to collections, no custom plugins, automated snapshots only (no manual snapshots).
- If an exam question says Serverless "can't scale to zero", it is assuming Classic collections. Delete unused collections, or set the minimum to 0.

### OpenSearch as a vector store ⭐
- **The exam treats it as the primary backing store for Bedrock KBs.**
- **Semantic** (vector only) vs **Hybrid** (vector + keyword) search. Hybrid **requires indexing filterable keyword metadata fields** and improves relevance.
- Engines: **FAISS, NMSLib, Lucene**. Exact KNN is slow; use approximate nearest neighbor (ANN):
  - **HNSW:** fast and high quality but RAM-hungry. Tuning: **M** (edges per node; higher = better recall, more memory), **ef_construction** (higher = more accurate graph, slower indexing), **ef_search** (higher = better recall, slower search).
  - **IVF:** for huge datasets; trades recall for speed and memory.
- Compression: **binary vectors** (32× smaller than float32), **FP16** scalar quantization (Faiss 16-bit), disk-based vector search.
- `knn_vector` fields hold up to 10,000 dimensions on managed domains; Serverless vector collections hold up to 16,000. Distance metrics: Euclidean, cosine and dot product.
- Managed domains also offer **GPU-accelerated vector indexing**.
- **Sharding:** **official AWS guidance: 10–30 GiB per shard when search latency matters most, 30–50 GiB for write-heavy workloads such as log analytics.** This matches the practice exams.
  - The slides' version (semantic search → fewer, larger 30–50 GB shards; hybrid → 10–30 GB) isn't in AWS's docs.
  - Sharding is automatic on Serverless.
- **Multi-index / hierarchical indices:** a small top-level summary index routes to domain-specific detail indices (each with its own embedding model and tuning). Needs query routing (possibly an FM).
- **Neural plugin:** OpenSearch calls your Bedrock embedding model during ingestion and search (an alternative to the built-in KB integration).

### Amazon S3 Vectors
- **Up to 90% cheaper** and simpler. Create a vector bucket → vector index (dimensions + distance metric) → `put_vectors` / `query_vectors`, with metadata. There's also an `s3vectors-embed` CLI.
- Strongly consistent writes. Query latency is **sub-second for infrequent (cold) queries and as low as ~100 ms for frequent (warm) ones**. Fully integrated with Bedrock KBs.
- **S3 Vectors now also supports full-text and hybrid search** (keyword plus semantic in one query, up to 10 full-text metadata keys per index). It is no longer vector-only.
- Index types are CLASSIC and ENHANCED. ENHANCED allows more metadata: 100 KB total and 40 KB filterable per vector, vs 40 KB and 2 KB on CLASSIC.
- **Tiered search strategy:** S3 Vectors for rarely queried vectors and OpenSearch for performance-critical ones. Exporting to OpenSearch **copies** the data, so you pay for both. OpenSearch can also use S3 Vectors as its engine (managed clusters only).
- Best practices:
  - Write in batches of up to **500 vectors per call**.
  - Per-index write limits: up to **1,000 put/delete requests/s**, **2,500 vectors/s** or 140 MB/s, whichever comes first.
  - **Retry on 429**; reads top out at hundreds of queries per second per index.
  - Spread data across multiple indexes, for example **one index per tenant**.
  - Mark unfiltered metadata as **non-filterable** (up to 10 keys).
- Limits:
  - 10,000 vector buckets per Region and 10,000 indexes per bucket.
  - **2B vectors per index**, **1–4,096 dimensions**.
  - Top-K up to 10,000 per query; up to 50 metadata keys per vector.

### RDS / Aurora
- **RDS:** managed SQL (Postgres, MySQL, MariaDB, Oracle, SQL Server, Db2, Aurora). Point-in-time restore, read replicas, Multi-AZ.
  - **Storage autoscaling** triggers when free space is ≤10% for at least 5 minutes, the previous storage optimization has finished, and there have been fewer than 4 storage changes in 24 hours. (The course's "6 hours since the last change" is the older rule.)
  - It grows by the largest of 10 GiB, 10% of current storage, or the predicted growth for the next 7 hours.
- **Pattern:** RDS holds the structured or vector index and points to large unstructured content in S3.
- **Aurora:** 6 copies across 3 AZs, up to 15 read replicas, failover typically under 60 s (often under 30 s), writer and reader endpoints, Backtrack.
  - The cluster volume grows automatically up to **256 TiB on specific engine versions** (128 TiB on older ones). You pay only for the space used.
- **Aurora PostgreSQL + `pgvector`:** a vector column type with cosine, L2 and inner-product distance and IVF/HNSW. Best when you need **SQL joins, complex filters and transactions alongside vectors**, for small to medium RAG on mostly structured data.
  - **To use it as a Bedrock KB store:** pgvector **0.5.0 or later** (for HNSW), the **RDS Data API enabled**, and an HNSW index with the cosine operator on the embedding column. Credentials go in Secrets Manager.

### DynamoDB
- Serverless NoSQL. Max item size **400 KB**. Primary key = partition key, or partition + sort key (choose a high-cardinality partition key).
- **Provisioned** (RCU/WCU, autoscaling, burst) vs **On-Demand** (the default and AWS's recommended mode; about 2.5× pricier per request, per the course).
  - You can switch **provisioned → on-demand up to 4 times in a rolling 24 hours**, and **on-demand → provisioned at any time**. The older rule was once per 24 hours.
- **WCU** = 1 write/s of 1 KB. **RCU** = 1 strongly consistent read/s or 2 eventually consistent reads/s of 4 KB (round item sizes up).
- Throttling (`ProvisionedThroughputExceededException`) comes from hot keys or hot partitions. Fix with exponential backoff, better key distribution, or **DAX** (in-memory cache, microsecond reads, default 5-min TTL).
- Query (key-based) vs Scan (whole table, expensive). Batch: `BatchWriteItem` (25 items, 16 MB), `BatchGetItem` (100 items, 16 MB). PartiQL. **TTL** deletes expired items for free.
- **GenAI uses:** **chat history / long-term agent memory**, near-real-time data, feedback storage.
- **DynamoDB vector indexes:**
  - The `SearchVectors` API (ANN), with COSINE (the safe default for text embeddings), EUCLIDEAN or DOT_PRODUCT.
  - Up to **5 per table (adjustable to 20)**. Up to **4,096 dimensions**; writes with the wrong dimension count are rejected.
  - **On-demand mode only.** Not readable via Query, Scan, PartiQL or **DAX**.
  - Filters: the vector index **partition key accepts equality only**; inline filter attributes accept `=`, `<>` and `IN`, combined with `AND`, `OR` and `NOT`, and number attributes also accept range operators and `BETWEEN`.
  - Defined through `CreateTable`/`UpdateTable` (`VectorIndexes`). Distance function and projection are fixed at creation.
  - `TopK` is at most **100** per request, and a response is limited to **16 MB** with no pagination.
  - Choose it when your operational data and chat history already live in DynamoDB, so you need no separate vector database or sync pipeline.
- **Zero-ETL DynamoDB → OpenSearch** lets DynamoDB data feed a Bedrock KB.

### More vector store options
- **OpenSearch** (Serverless OCUs or managed): search, analytics and vectors. Keyword, vector **and hybrid** search with sub-second latency at billions of vectors.
- **Aurora PostgreSQL + pgvector:** relational data plus vectors. Good if you already use Aurora and need SQL; cost-effective for small deployments.
- **Neptune Analytics:** graph plus vector search, for relationships and knowledge graphs (GraphRAG).
- **Pinecone:** purpose-built third-party vector database for large-scale, high-performance search.
- **Redis Enterprise Cloud:** **in-memory**, sub-millisecond vector search plus caching, for real-time apps.
- **S3 Vectors:** **up to ~90% lower cost**, for large-scale embeddings where latency is a low priority. You can store vectors in S3 and use OpenSearch for low-latency or hybrid queries.
- **Kendra:** a managed enterprise search *and* RAG retriever with built-in vector storage, NLP relevance ranking and native connectors (S3, SharePoint, Confluence, Salesforce). Choose it for **internal document, FAQ and procedure search with no ML expertise needed**.
  - ⚠️ **Kendra entered maintenance mode on June 30, 2026 and closed to new customers on July 30, 2026.** AWS recommends **Bedrock Managed Knowledge Bases** (built-in connectors, document-level permissions, managed hybrid search, Agentic Retrieval API) for new search and RAG apps. Older exam questions may still expect Kendra for "existing ACLs + SharePoint" scenarios.

### Keeping vector stores fresh
- Source change (S3 event, webhook, polling) → **EventBridge** → Lambda → Bedrock embeddings → vector store.
- **Index maintenance** (drift, fragmentation): an EventBridge schedule → a Step Functions workflow (Lambda, or ECS/Fargate tasks for long jobs) that creates new embeddings and a new index, validates it, then swaps an **index alias** to it. (The course uses AWS Batch here, but Batch is **out of scope** for the exam.)
- **Change detection options:** S3 Event Notifications/EventBridge for documents; **DynamoDB Streams** → Lambda for records; webhooks from SaaS systems; scheduled syncs for sources without events. KB `StartIngestionJob` is **incremental** (only new, changed or deleted files).
- **Vector store operations:** monitor search latency, CPU/JVM memory pressure and shard health (OpenSearch CloudWatch metrics; OCU usage for Serverless); validate that every chunk has a non-empty embedding of the right dimension; re-embed everything when you change the embedding model.

### S3 essentials
- Storage classes: Standard, Standard-IA, One Zone-IA, Glacier Instant, Glacier Flexible (expedited 1–5 min, standard 3–5 h, bulk 5–12 h), Deep Archive (12–48 h), Intelligent-Tiering. Durability is 11 nines.
- **Lifecycle rules** (transition and expiration, by prefix or tag). **Replication** (CRR and SRR; needs versioning; only new objects unless you use Batch Replication; no chaining).
- **Encryption:** SSE-S3 (default, AES-256), **SSE-KMS** (audited via CloudTrail; subject to KMS API quotas), SSE-C (HTTPS required, key sent in headers), client-side. Force TLS with `aws:SecureTransport` in a bucket policy.
- **Access Points** (per-prefix policies; VPC origin). Access logs go to a separate bucket (never the same one).

---

## 6. Agentic AI

### LLM agents
- An LLM with **tools**, **memory** (chat history and stores) and **planning** (guidance for breaking a task into steps).
- In Bedrock, **Action Groups** define tools (usually Lambda functions). You define each parameter's name, description, type and whether it's required. **The description matters**, because the LLM uses it to extract parameters. Schemas can be an **OpenAPI schema** (JSON or YAML, uploaded to S3 or entered inline) or **function details**. The Lambda is optional: with **return of control**, your app runs the action itself. To have the agent ask the user for missing parameters, add the built-in **User input** action group (`AMAZON.UserInput`); without it, the model may make up values.
- Agents can be linked to **Knowledge Bases** (agentic RAG). An optional **Code Interpreter** lets the agent write and run code.
- **Deploying Bedrock Agents (Classic):** create an **alias** (a deployed snapshot). On-demand throughput (account quotas) vs **Provisioned Throughput**, which you attach to the alias through `routingConfiguration`. Call **`InvokeAgent`** with the alias ID.
- The agent has **4 base prompt templates**: pre-processing, orchestration, KB response generation and post-processing. You can edit them ("advanced prompts") or switch steps off.
- **Tracing:** every response includes a trace with types PreProcessing, Orchestration, PostProcessing, CustomOrchestration, RoutingClassifier, Failure and Guardrail.

### Multi-agent patterns ⭐
| Pattern | When to use |
|---|---|
| **Orchestrator–workers** (Manager) | Complex tasks broken into subtasks and delegated. A **Synthesizer** combines the results. |
| **Routing** | A router LLM picks **one** specialized agent or model (classification, query type, model size). |
| **Parallelization** | *Sectioning:* independent subtasks in parallel (multiple guardrails or evaluations). *Voting:* several models or prompts, then aggregate. |
| **Prompt chaining** | A known, fixed sequence of steps, with **gates** to validate or exit early. |
| **Evaluator–optimizer** | A generator plus an evaluator that gives feedback in a loop (for example, code review). |

- Why use multiple agents: **too many tools** for one agent, or **logic too complex** for a single prompt. Otherwise keep it simple with deterministic workflows.

### Memory
- **Short-term:** chat history within a session (sessions and events), kept in memory or in ElastiCache, MemoryDB or DynamoDB.
- **Long-term:** extracted insights (session summaries, preferences, facts), stored as "Memory Records" using strategies. Stores: DynamoDB, RDS/Aurora, SQLite, **AgentCore Memory**, Mem0 (used by Strands). KBs also act as a form of long-term memory.

### Frameworks
- **Strands Agents:** Amazon's open-source agent SDK, now for **Python, TypeScript and Rust** (plus a Strands harness). Model-agnostic, multimodal, supports **MCP**, tight AWS integration. Built-in tools (boto3, KB retrieval, Mem0, Python REPL, HTTP, shell, files, swarms, Polly) plus custom `@tool` functions. Loop: reason → select tool → execute → respond.
- **Agent Squad:** an open-source multi-agent framework focused on **intent classification and routing** (Python and TypeScript, now also Swift for on-device use), with a Supervisor agent. It started at AWS Labs; the GitHub repo now redirects to 2fastlabs. *Agent Squad = routing; Strands = tool use in a single agent loop.*

### Amazon Bedrock AgentCore ⭐
- **Serverless deployment and operation of agents with ANY framework** (Strands, LangGraph, CrewAI, LlamaIndex, OpenAI Agents SDK, Google ADK) and any model, inside or outside Bedrock. Supports the MCP, A2A and AG-UI protocols. The `agentcore` CLI deploys via CodeBuild → ECR.
- **Bedrock Agents Classic stopped accepting new customers on July 30, 2026** and is in maintenance mode. Existing users can keep using it, with no migration deadline. AWS recommends moving to AgentCore in one of two ways:
  - **AgentCore harness** (recommended): a managed, config-based agent loop. You declare the model, system prompt and tools; it handles compute, memory, identity and tracing, and runs each session in an isolated microVM.
  - **Code-defined agents on AgentCore Runtime**, for custom orchestration or multi-agent supervisors.
  - The AgentCore CLI can **import** an existing Classic agent configuration as a starting point. The course's exact command, `agentcore create --type import`, isn't confirmed in the docs I read.
- **Runtime:** serverless endpoints with observability through CloudWatch **GenAI Observability**.
  - Container contract: listen on `0.0.0.0:8080` with `POST /invocations` (JSON in; JSON or SSE out), `GET /ping`, and optionally `/ws` for WebSocket streaming.
  - Containers are **ARM64 by default** (x86_64 on platform version V2).
  - Isolated sessions, support for long-running async agents, and bidirectional streaming.
- **Memory:** managed short-term (sessions and events, written with `CreateEvent`) and long-term (memory records and strategies) memory.
  - Built-in strategies: **semantic** (facts), **user preference**, **summary** and **episodic**. You can also override the built-in prompts or run a fully self-managed strategy.
  - With no strategy configured, no long-term records are extracted.
  - Memory stores can be shared across agents.
- **Built-in tools:** **Browser** tool and **Code Interpreter** (Python, JS or TS in an isolated sandbox).
- **Gateway:** turns **APIs, Lambda functions and OpenAPI or Smithy definitions into MCP tools**, and can also front existing MCP servers. Manages OAuth credentials and does **semantic tool selection**.
  - Target types: **MCP** (combined into one virtual MCP server), **HTTP** (passed through) and **inference** targets (model routing and fallback across providers).
- **Identity:** the **agent's** own identities and credentials (OAuth 2.0; Google, GitHub, Slack, Salesforce, Atlassian). Similar to a Cognito user pool, but for agents.
  - Works with Cognito, Okta, Entra ID and Auth0.
  - **Inbound auth** (callers to the agent): either **IAM SigV4 or a JWT bearer token** per runtime version, not both.
  - **Outbound auth** (agent to tools): OAuth tokens or API keys.
- **Policy:** written in **Cedar** (or **Dogwood**, a Cedar-compatible language), or drafted from **natural language**. It intercepts every Gateway tool call and is evaluated **outside the agent's code**.
  - **Deny by default** (Cedar semantics: only explicit `permit` rules allow access; `forbid` rules win).
  - Validates context, OAuth claims and tool arguments. Can also use guardrail scores and **temporal (session-history) conditions**.
  - **`ENFORCE`** mode vs **`LOG_ONLY`** mode (evaluates and logs, but every call succeeds). Restrict `UpdateGateway`, because it can switch a gateway to `LOG_ONLY`.
- **Evaluations:** built-in judges (correctness, helpfulness, conciseness, instruction following, faithfulness, relevance, coherence, refusal, **goal success rate**, **tool selection and parameter accuracy**, harmfulness) or custom ones (judge model + prompt + scale + level: session, trace or tool call). Works with OpenTelemetry and OpenInference; results appear in CloudWatch.
  - Built-in judges can't be modified.
  - Also available: third-party evaluators (DeepEval, AutoEval) and **code-based evaluators in Lambda**.
  - Supports Strands and LangGraph traces.
- Other capabilities:
  - **Observability.**
  - **Optimization:** AI-recommended prompt and tool-description changes, A/B tested through Gateway.
  - **Payments** (x402).
  - **Web Search.**
  - **AWS Agent Registry:** a catalog of agents, MCP servers and tools.

### Model Context Protocol (MCP)
- A standard agent ↔ tool interface ("USB-C for AI"). Uses **JSON-RPC 2.0** over **stdio or streamable HTTP** (confirmed in the MCP specification on GitHub). Servers expose **tools, resources and prompts**.
- Hosting your own MCP server: **Lambda** for stateless, lightweight tools; **ECS/Fargate** for complex tools; API Gateway can expose MCP endpoints; AgentCore can also host them. Use MCP client libraries.

### OpenAPI
- Standardizes tool definitions (inputs, outputs, errors). Upload the schema to **S3** for Bedrock Action Groups.

### Agent concepts in depth
- **The 5 characteristics of an AI agent:** **Planning, Tools and Action, Memory, Guardrails, Communication** (single or multi-agent).
- **Planning techniques:**
  - *Without feedback:* **Chain-of-Thought** (step-by-step reasoning) and **Tree-of-Thought** (several candidate thoughts per step, explored as a tree).
  - *With feedback:* **ReAct** (Reason + Act: think, call a tool, observe, **replan**) and **Reflexion** (self-critique and retry).
- **Bedrock Agents planning:**
  - The default is **ReAct-style** orchestration with CoT. It is sequential, with one LLM call per step.
  - **Custom orchestration:** a **Lambda function** you write controls when the agent calls the model and tools and decides the final answer. It shows up in traces as `CustomOrchestrationTrace`.
  - **ReWOO** (Reasoning WithOut Observation) is one pattern you can build this way: plan all steps up front, so fewer LLM calls and lower latency, but less adaptability. The AWS docs don't name ReWOO; it comes from the course.
- **Tool and function calling:** you define the tools as names, descriptions and JSON schemas. The service builds a system prompt from the tool definitions, and the LLM picks which tool to call and with what arguments. **Your code (Lambda) runs the tool.**
- **Memory:**
  - LLMs are stateless.
  - **Short-term memory** holds conversation state within one **session ID**.
  - **Long-term memory** holds **session summaries** (`SESSION_SUMMARY`), kept **1–365 days (default 30)**, keyed by a **`memoryId`** per user, and loaded at the start of each new session. A session is summarized when you call with `endSession=true` or when `idleSessionTimeout` expires. It stores user preferences such as "non-smoking rooms" or "company uses Hilton".
- **Bedrock Agents components:**
  - Instructions.
  - Action Groups, defined by Lambda plus an **OpenAPI schema** or function details.
  - Knowledge Bases.
  - Code Interpreter.
  - Guardrails.
  - Memory.
  - **Multi-agent collaboration** with a **supervisor agent** delegating to specialist collaborator agents, for example an HR agent and a hotel-booking agent. You must save the supervisor before adding collaborators. Give each agent a clear, non-overlapping role.
- **How a Bedrock Agent runs a request:**
  1. Apply the prompt template to the user input.
  2. Load conversation history from the session store.
  3. **Pre-processing:** validate the input (toxic or off-domain).
  4. **Orchestration prompt:** plan.
  5. Loop: call a tool (action group, KB or code), observe the result, replan.
  6. Return the final answer, after post-processing.
- **Frameworks:**
  - **Bedrock Agents:** proprietary and fully managed, with deep AWS integration and fast to build, but *less customizable*.
  - **Strands Agents:** open-source, *model-driven* orchestration where the LLM decides tool order. Model-agnostic, deploys to AgentCore, Lambda, EKS or EC2.
  - **Agent Squad:** an LLM **classifier** routes each request to the best agent. Stores conversations in DynamoDB per user and session. Agents can be Lambda, Bedrock Agents, Lex or APIs.
  - **CrewAI:** **role-based** multi-agent teams, for example a researcher and a summarizer.
  - **LangGraph:** **graph-based** workflows for complex, multi-step, stateful reasoning.
- **MCP components:**
  - **Host:** an IDE, chatbot or LLM app.
  - **Client:** embedded in the host, with **1:1 connections to servers**. Examples: Amazon Q CLI, Cline, Claude Desktop.
  - **Server:** a lightweight program from the tool or service provider, such as AWS's **Bedrock KB** or **CloudFormation** MCP servers. Runs locally, in Docker or as a managed service.
  - **Transport:** **STDIO** for local servers, **HTTP** with **JSON-RPC** messages for remote ones.
  - MCP solves the **M×N integration problem**.
- **AgentCore turns a PoC into production.** The gaps it fills:
  - Scalable infrastructure: **Runtime**, "Lambda for agents", with `/invocations` (POST) and `/ping` endpoints. Works with any framework and any model.
  - Security:
    - **Identity:** *inbound* user-to-agent auth via IAM or Cognito; *outbound* agent-to-tool auth via API keys or OAuth tokens.
    - **Gateway:** turns Lambda, OpenAPI and Smithy targets into MCP tools, with semantic tool discovery.
  - Memory: short-term per session; long-term with summarization, semantic facts and user-preference strategies.
  - Observability: sessions, traces and spans in CloudWatch GenAI Observability.
  - Plus **Browser** (a managed cloud browser for web actions) and **Code Interpreter** (sandboxed code execution).

### Human-in-the-loop
- Human augmentation (AI drafts, humans refine). **Escalate** low-confidence or high-risk cases to humans.
- **Feedback loop:** API Gateway → Lambda → **DynamoDB** (indexed for later analysis, to compare models or variants). Amazon **A2I** handles human review (A2I is closed to new customers since July 30, 2026).

### Safeguarded agent workflows
- **Stopping conditions:** cap **iterations** (a loop counter in Step Functions state, or the framework's max-cycles setting), **tokens or cost per task**, and **wall-clock time**; stop as soon as a goal check passes.
- **Timeouts:** `TimeoutSeconds` on Task states, `HeartbeatSeconds` on callbacks, the Lambda function timeout, and SDK read timeouts sized for long generations.
- **Resource boundaries:** a least-privilege **IAM role** per tool, **permissions boundaries**, **AgentCore Policy** (Cedar) to authorize tool calls, and Guardrails on tool inputs and outputs.
- **Circuit breakers** on failing tools and models (see section 8), and **human approval** (`.waitForTaskToken`) before irreversible actions such as payments or deletions.

---

## 7. Amazon Q Business & Amazon Quick

### Amazon Q Business
- ⚠️ **Amazon Q Business is no longer open to new customers.** Existing customers get bug fixes and security updates only; AWS won't consider new feature requests. AWS recommends moving to **AWS Quick**.
  - Migration starts with **Bring Your Own Index (BYOI)**: point Quick at your existing Q Business index, then move data sources to the Quick Index over time.
  - Q Apps, Actions and Q Business chat guardrails **don't carry over** through BYOI.
  - Exam questions may still describe Q Business as the answer for an "employee assistant over company data".
- A managed GenAI assistant for employees, grounded in company data, with **citations**. Built on Bedrock, but **you can't choose the FM** (per the course).
- **Data connectors** (fully managed RAG): S3, SharePoint, Confluence, Salesforce, ServiceNow, Slack, Gmail, Google Drive, Jira, Teams, Box, Zendesk and more, plus a web crawler and a custom connector.
  - The current list has about 25 connectors, plus legacy ones. The course's "40+" and RDS are from the older list.
  - **Plugins** (Jira, ServiceNow, Zendesk, or custom via APIs).
- **Authentication:** **IAM Identity Center**, **IAM federation** (external IdPs) or **anonymous applications** for public use. Users only get answers from documents they're allowed to see.
- **Admin controls** act as guardrails: block topics and words, and choose whether answers use **only enterprise data or enterprise data plus model knowledge**. **Hallucination mitigation** checks and corrects responses in real time.
- **Q Apps:** no-code GenAI apps built from natural language.

### AWS Quick (evolved from QuickSight)
- The product is now called **AWS Quick**; earlier course material calls it "Amazon Quick" or "Quick Suite". QuickSight lives on as **Quick Sight**, and existing QuickSight APIs still work.
- An AI assistant for business users covering chat, research, BI (Quick Sight), automation and no-code apps. Fully managed.
- Building blocks: **Chat → Agents → Spaces → Integrations → Features** (Sight, Flows, Automate, Research, Apps).
  - Integrations are knowledge bases, action connectors, extensions (Chrome, Slack, Teams, Microsoft 365) and structured data connections.
  - Customization adds skills, plugins and routines (scheduled agent runs).
- **Spaces:** team-scoped context (documents, dashboards, datasets, KBs, connectors) that you attach to agents.
  - *Sharing a space doesn't grant access to the underlying assets*: users still need permission for each resource.
  - **Files uploaded directly into a space are visible to everyone with access to the space.**
- **Quick Index / knowledge bases:** permission-aware. Sources include S3, SharePoint, OneDrive, Confluence, Google Drive and web crawlers. You can bring your own Q Business index or a Bedrock KB.
- **Connectors:** about 50, mostly action connectors. Build custom ones from **MCP servers or OpenAPI specs**. Creating connectors and KBs requires an **Enterprise** subscription; Professional users can use ones shared with them.
- **Flows** (any user, personal or team tasks) vs **Automate** (end-to-end enterprise processes with agents, API calls and **human-in-the-loop** tasks).
  - Automate is available only on accounts **provisioned through the AWS Management Console**, not the Free or Plus plans from aws.com/quick.
- **Access:** sign up at aws.com/quick (Free or Plus plan, no AWS account needed), or provision through the console with IAM Identity Center or IAM federation (per-user subscriptions).
- Security: IAM Identity Center, SAML, VPC/PrivateLink, KMS, row-level security. **Your data isn't used to train models.**
- Usage limits:
  - 3 concurrent chat sessions; 50 MB file attachments.
  - Unpinned conversations are kept 365 days; pinned ones 750 days.
  - Up to 20 scheduled tasks per user, at least 15 minutes apart.

---

## 8. Operational Efficiency & Optimization

### Token efficiency
- The **`CountTokens` API** returns a token count without running inference, at no cost. Counts are model-specific and match what you would be billed. Needs `bedrock:CountTokens`. Some newer Claude models count tokens only on the bedrock-mantle endpoint.
- CloudWatch (`AWS/Bedrock` namespace) tracks `Invocations`, `InvocationLatency` (to the last token), `InvocationClientErrors`/`ServerErrors`, `InvocationThrottles`, `InputTokenCount`, `OutputTokenCount`, `TimeToFirstToken` (streaming APIs only), `EstimatedTPMQuotaUsage`, and `CacheReadInputTokenCount`/`CacheWriteInputTokenCount`.
- Throttled requests aren't counted in `Invocations` or the error metrics. Quota-exceeded rejections count as client errors.
- **Context pruning:** limit the number of chunks, filter by metadata, summarize or drop old conversation history.
- **Response limits:** `maxTokens`, length instructions in the prompt, few-shot examples of the right verbosity, JSON formats.
- **Prompt compression:** a small model summarizes before the large model runs; use a KB instead of whole documents.

### Model selection and routing
- Don't default to the biggest model. If the "smarts" come from RAG and tools, a small model may be enough. Use small models for preprocessing (summarize, classify, chunk).
- **Bedrock Intelligent Prompt Routing** routes requests to different models by complexity. You can also route with Flows, Lambda, Agent Squad or Strands.
- Measure price against performance with **Bedrock Evaluations** (compare models) plus token counts.

| Coordination pattern | How | Why |
|---|---|---|
| **Cascading** | A small, cheap model answers first; escalate to a larger model only when confidence is low, a validator fails, or the query is classified as complex | Cost: most traffic is routine |
| **Tiered routing** | Classify complexity up front (rules or a tiny model), then pick the tier | Predictable cost and latency |
| **Ensemble** | Several models answer; combine by vote, a judge model, or merging | Accuracy and robustness on critical tasks, at higher cost |
| **Specialist models** | Route each step to the best model type (embeddings, vision, code, summarizer) | Best capability per step |

### Foundation model selection: 10 factors
1. **Modality:** text, image, multimodal or embedding.
2. **Task complexity:** summarization vs reasoning. Use an **SLM (<8B parameters)** for simple work and an LLM for complex reasoning.
3. **Context window:** 8K–200K tokens. Long documents such as legal files need long-context models.
4. **Built-in safety and guardrails.**
5. **Quality and accuracy:** measure with Bedrock model evaluation.
6. **Cost:** cost per 1K tokens and token efficiency.
7. **Region availability and quotas.**
8. **Latency:** use latency-optimized inference models.
9. **Proprietary vs open source.**
10. **Language support.**

> **Rule:** *Pick the smallest, safest and most cost-efficient model that meets the accuracy, latency and governance requirements.*

### Throughput and capacity
- **Bedrock Batch Inference:** prompts in S3 → responses in S3 (cheaper, asynchronous). **Not supported for provisioned models.** Converse-format batch jobs don't support tool calling (use the InvokeModel format). Use EventBridge for job-state notifications instead of polling.
- Plan capacity in **TPM and RPM**. Use **Service Quotas** (request increases) or Provisioned Throughput.
- **Provisioned Throughput:** buy **Model Units**. **Used to serve custom models** (some custom models can also run on demand through a custom model deployment; see section 1). Call it with the **provisioned model ARN** as the `modelId`. Billed hourly. Commitment: **none, 1 month or 6 months** (longer = cheaper). Gives consistent high-volume performance. **Doesn't work with cross-region inference.**
- **Tensor parallelism** shards model weights across GPUs. Use **Cost Explorer** to attribute costs to business functions.

### Caching ⭐
| Type | How | Notes |
|---|---|---|
| **Semantic caching** | Cache **embeddings** of prompts and responses in an in-memory vector store (**ElastiCache for Valkey**, **MemoryDB**). Return the cached answer if similarity > threshold. | Tune the threshold carefully; make sure the overhead is worth it. |
| **Prompt caching** (built into Bedrock) | Cache a **static prefix** (system prompt, instructions, few-shot examples, documents). **Implicit** (automatic, best effort) or **explicit** (cache checkpoints). **Put dynamic content at the end.** | Cached reads are discounted and don't count toward TPM; writes may cost more. Monitored in CloudWatch. Available in Prompt Management. On-demand only (not batch). Works with cross-Region inference, though it can cause more cache writes. |
| **Edge caching** | **CloudFront** caches GET requests with a deterministic request fingerprint (hash). | Aggressive TTLs. Also cache the non-LLM parts of the app. |
| **Exact-match caching** (deterministic request hashing / result fingerprinting) | Hash the normalized request (prompt + model ID + parameters) and look it up in **DynamoDB or ElastiCache** before calling the model. | Only safe for repeatable output (`temperature = 0`); set a TTL so answers don't go stale. |
| **Pre-computation** | Generate answers for predictable queries ahead of time (batch inference) and serve them from the cache. | FAQs, daily summaries, product descriptions. |

### Responsiveness and latency
- Parallel requests (multi-agent, Step Functions), precompute predictable queries, **response streaming** (`ConverseStream`).
- **Latency-optimized inference:** `performanceConfig={'latency':'optimized'}` improves TTFT, output tokens per second and end-to-end latency.
- Keep prompts concise, put **important content first**, prune context, cap response size, break up tasks.
- **Retrieval optimization:** hybrid search, custom scoring, query preprocessing (normalize style, **split multi-part questions**, remove noise, extract keywords).
- **Inference parameters:** **Temperature** (0 = deterministic, 1 = creative), **Top-p** (nucleus sampling; set it *or* temperature), **Top-k** (number of candidate tokens). A/B test with Bedrock Evaluations. (CloudWatch Evidently from the course has been discontinued and its docs removed; use AWS AppConfig feature flags for A/B rollouts.)
- Use structured input and output (JSON/XML), Chain-of-Thought for reasoning, user-feedback loops, API call profiling.

### SageMaker FM performance
- Large models (course: up to **500 GB**): the docs say to raise `VolumeSizeInGB` above the model size when it's **>30 GB** on an instance without local disk, raise `ModelDataDownloadTimeoutInSeconds` when it's **>40 GB**, and raise `ContainerStartupHealthCheckTimeoutInSeconds` on health-check timeouts. Model parallelism with Triton, FasterTransformer or DeepSpeed.
- Large models → `ml.p4d.24xlarge` (GPU). Small models such as NER → `ml.c5.9xlarge` (CPU). UltraServers (Trn2, P6e-GB200) for interconnected accelerators.
- **Why LLM deployment differs from classic ML:** LLMs are limited by **GPU memory** (weights plus the **KV cache**, which grows with context length and concurrency) and **token throughput**, not CPU. Use **LMI containers** (vLLM, TensorRT-LLM) with tensor parallelism and continuous (rolling) batching, and **quantization** to fit smaller GPUs.
- **Model loading strategies:** large models take minutes to download and load, so keep **warm capacity** for spiky traffic, store uncompressed or pre-sharded artifacts in S3 for faster loading, raise the download and health-check timeouts above, and **scale on concurrent requests or tokens per instance**, not CPU.
- **Inference components** put several models or **LoRA adapters** on one endpoint, each with its own scaling policy, and can **scale to zero** when idle.

### Resilience
- **Exponential backoff:** start at **100 ms**, factor **2**, **3–5 retries**, **±100 ms jitter**.
- **Connection pooling:** **10–20 connections per instance**, connection TTL **60–300 s**.
- *(These backoff and pooling numbers are the course's rules of thumb, not AWS documented values. The AWS SDKs have built-in retry modes: standard and adaptive.)*
- **Circuit breaker** (Step Functions + Lambda + DynamoDB): keep each model's health in DynamoDB. A Choice state checks it before invoking: if the circuit is **open** (too many recent failures), skip straight to the fallback. Repeated `Catch` hits increment a failure counter and open the circuit; after a cool-down (Wait state or scheduled rule) it goes **half-open** and lets a test request through.
- **Graceful degradation ladder** (best → worst): primary model → **cross-Region inference profile** → smaller model or another provider → **cached answer** → retrieval-only answer (show the KB passages without generation) → a friendly "try again later". Flip the primary off instantly with an **AppConfig** feature flag.
- **Cross-Region deployment** (for SageMaker and other self-hosted models, where cross-Region inference doesn't apply): endpoints in two Regions behind **Route 53 failover** with health checks; replicate model artifacts and KB source documents with **S3 Cross-Region Replication**.

### Bedrock cross-region inference ⭐
- Spreads load across Regions during outages, quota limits or peaks. Uses **inference profiles**:
  - **Geographic:** keeps processing within a geography (for **data residency**). Standard pricing.
  - **Global:** any commercial Region, maximum throughput, **about 10% cheaper**.
- You don't need to enable the destination Regions. There's no extra routing charge; the price is based on the source Region. Traffic stays on the AWS network, is encrypted in transit, and CloudWatch and CloudTrail record it in the source Region.
- **Gotchas:** **SCPs that block Regions break it** (allow every Region involved). **Not compatible with Provisioned Throughput.**

### Service tiers, pricing and inference options

| Tier | Key facts | Use for |
|---|---|---|
| **Reserved** | Reserved capacity with a **99.5% uptime target**. **1- or 3-month** terms. Input and output **TPM reserved separately** (minimum 100K input and 10K output TPM). Fixed monthly price per 1K TPM. **Overflow goes to Standard.** Set up through your AWS account team. | Mission-critical, steady traffic |
| **Priority** | Set `service_tier="priority"` on the request. Fastest response at a premium price. | Latency-critical, customer-facing work |
| **Standard** | The default pay-per-token tier (`service_tier` omitted or `"default"`) | Everyday workloads |
| **Flex** | `service_tier="flex"`. Discounted; longer processing times. | Model evaluations, summarization, non-urgent agent work |

- Priority, Standard and Flex **share the on-demand quota**; Reserved capacity is separate. The CloudWatch `ResolvedServiceTier` dimension shows which tier actually served a request.

- **Provisioned Throughput:** model units, no commitment or a 1- or 6-month commitment. One way to serve custom models; some also run on demand through a custom model deployment.
- **Batch inference:** JSONL input and output in S3, **50% lower price** than on-demand for supported models (Bedrock pricing page). Asynchronous.
- **On-demand pricing units:** input and output tokens for text, per image for image models, and **input tokens only** for embeddings.

**Cross-Region inference and SCPs:**
- A **geographic** profile (US, EU, APAC) needs **every destination Region** allowed by the SCP.
- A **global** profile needs the SCP to allow `"aws:RequestedRegion": "unspecified"`.
- Global profiles cost **~10% less** than geographic ones.

**Latency-optimized inference** (`performanceConfig.latency = "optimized"`, **preview**) is available for **Nova Pro, Claude 3.5 Haiku, Llama 3.1 405B and 70B**, through cross-Region inference in us-east-1/us-east-2/us-west-2. Once you hit the latency-optimized quota, requests fall back to standard latency at standard prices.

**Prompt caching:**
- The minimum per cache checkpoint is **512–4,096 tokens depending on the model** (for example 1K for Nova; 1,024 for Claude Sonnet 5 and Opus 4.8; 4,096 for Opus 4.5–4.7). The minimum counts the whole prefix before the checkpoint. Most models allow **4 checkpoints**.
- The cache **TTL is 5 minutes** for most models, and it resets each time the cache is hit. Recent Claude models also offer a **1-hour TTL**.
- Two kinds: **implicit** (automatic, best effort) and **explicit** (you add cache checkpoints). Neither guarantees a hit; check the cache-usage fields in the response.

**Intelligent Prompt Routing:**
- Routes between models **within one family** through a single serverless endpoint. Current docs list **Amazon Nova (Lite ↔ Pro)** and **Meta Llama (3.1 8B/70B, 3.3 70B)**. Anthropic is no longer on the list (older course material showed Claude Haiku/Sonnet).
- Default routers (preconfigured) or configured routers (you pick the models, routing criteria and **fallback model**). **Optimized for English prompts only.**
- The router predicts the **quality difference** between models and sends the request to the cheaper model unless the expected difference exceeds your threshold. Example: a 4% difference goes to Lite; a 32% difference goes to Pro.

---

## 9. Managing Models with SageMaker AI

> **Availability change (checked December 2026):** since **July 30, 2026**, these SageMaker AI features are **closed to new customers** (existing customers keep using them; no new features): **Clarify, Model Monitor, Ground Truth, A2I, Role Manager**, Debugger, Geospatial, Mechanical Turk and Studio Lab. **Ground Truth Plus reached end of support on June 30, 2026.** The exam guide may still name Clarify, Model Monitor and A2I as answers, so learn what they do, but expect newer material to point to the replacements noted below.

- Covers the full ML workflow: prepare data → train/evaluate → deploy. Training and inference images come from **ECR**; data and model artifacts live in **S3**.
- **Processing jobs:** copy from S3 → processing container → back to S3.
- **Deployment:** persistent **real-time endpoints**, **serverless inference** (intermittent traffic, scales to zero), **Batch Transform** (whole datasets, offline), **asynchronous inference** (queued requests with payloads up to **1 GB** and processing up to **1 hour**; input/output in S3, optional SNS notification, can scale to zero), inference pipelines, autoscaling.
- **Deployment guardrails** (blue/green): **All at once**, **Canary** (a small slice first), **Linear** (equal steps), with **auto-rollback**. **Shadow tests** compare a shadow variant with production before you promote it.
- **Multi-model / multi-container endpoints**, and **Inference Components** (each model gets its own scaling policy).
- **Bedrock Custom Model Import:** train in SageMaker, then serve **serverless on Bedrock**.
- Model servers: TorchServe, **DJL Serving** (built by Amazon, so likely on the exam), Triton, Deep Learning Containers.
- **Compression:** quantization, pruning, **knowledge distillation** (train a small model from a large one). Avoid premature optimization.
- **JumpStart:** one-click open-source models. **Feature Store:** online and offline features. **Neo:** compile a model once and run it on edge devices (ARM, Intel, Nvidia), deployed via **IoT Greengrass**. (**Edge Manager was discontinued on April 26, 2024**; if it appears in an answer, it's probably a distractor.)
- **Ground Truth:** human data labeling (Mechanical Turk, your own private team, vendors) with **automated data labeling** (active learning) that cuts labeling cost by up to 70%. *Closed to new customers since July 30, 2026.* **Ground Truth Plus** (turnkey managed labeling) **reached end of support on June 30, 2026**.
- **Model Monitor:** scheduled jobs that alert via CloudWatch on **data quality drift, model quality drift, bias drift and feature attribution drift** (NDCG) against a baseline. *Closed to new customers since July 30, 2026.* AWS's suggested replacement: the open-source **SageMaker AI monitoring solutions** (aws-samples; SageMaker MLflow, Evidently AI, Athena, Lambda, EventBridge) + **QuickSight** dashboards + **CloudWatch**.
- **Clarify:** bias detection (pre-training metrics: Class Imbalance, DPL, KL/JS divergence, Lp, TVD, KS, CDD) plus explainability (feature importance). *Closed to new customers since July 30, 2026.* AWS's suggested replacement: compute the same bias metrics yourself (pandas/scikit-learn), the open-source **SHAP** library, **SageMaker MLflow**, CloudWatch, QuickSight and **Bedrock Evaluations** (for FM evaluation).
- **Model Registry:** model catalog, versions, **approval status**, CI/CD deployment.
- **FM customization lifecycle:**

| Stage | AWS approach |
|---|---|
| Adapt | **LoRA / adapters** (parameter-efficient fine-tuning): train small adapter weights instead of the whole model; many adapters can share one base model (inference components) |
| Version | **Model Registry** model package groups and versions, with approval status `PendingManualApproval` → `Approved` / `Rejected` |
| Deploy automatically | Approval change → **EventBridge** → **SageMaker Pipelines / CodePipeline** deploys the approved version |
| Release safely | Deployment guardrails (canary or linear, auto-rollback on CloudWatch alarms) and shadow tests |
| Roll back | Redeploy the previous approved version, or let auto-rollback fire |
| Retire and replace | Bedrock models move **Active → Legacy → End-of-Life**; the Legacy notice period is usually **6 months** (some models **45 days**), and the model card shows an "EOL no sooner than" date. Find callers with the `LegacyModelInvocations` metric, evaluate the replacement first, and keep model IDs in config (AppConfig or Parameter Store), never hard-coded |
- **ML Lineage Tracking:** entities (trial component, trial, experiment, context, action, artifact, association). `QueryLineage` API. **Cross-account lineage**: share your account's **default lineage group** through **AWS RAM** (all entities or none); the other account accepts the share. (`AddAssociation` links entities; it isn't the sharing mechanism.)
- **SageMaker Unified Studio:** one interface for data, analytics and AI (Bedrock, Q, QuickSight, notebooks), organized into domains and projects.
- **SageMaker Pipelines:** DAG-based ML workflows. **Managed MLflow** in SageMaker handles tracking, tracing and evaluation.

### Bedrock vs SageMaker JumpStart

| | **Amazon Bedrock** | **SageMaker JumpStart** |
|---|---|---|
| Hosting | Serverless, AWS-managed | Endpoints run in **your VPC** on instances you choose |
| Pricing | Pay per token (on-demand), PT, batch | **Provisioned capacity** (per instance-hour) |
| Evaluation | Bedrock Evaluations | Integrates with **SageMaker Clarify** for FM evaluation |
| Choose when | You want fastest time to value and no infrastructure | You need full control, custom or open-weight models, network isolation, or your own instance types |

### SageMaker data, monitoring and ML governance tools
- **Data Wrangler** (now accessed through **SageMaker Canvas** in the new Studio experience; Studio Classic users migrate):
  - Imports data from S3, Athena, Redshift and **50+ third-party sources**.
  - Runs exploratory data analysis and data-quality reports: missing values, duplicates, outliers, **class imbalance, data leakage**.
  - Has 300+ built-in transforms.
  - Exports to S3, Feature Store or SageMaker Pipelines.
- **Feature Store:**
  - A central repository for ML features, ingested by streaming or batch.
  - **Online store** for low-latency real-time inference; **offline store** in S3 for training.
  - The offline store (S3) **creates a Glue Data Catalog table automatically** and is queried with **Athena**. Table format: **AWS Glue (default) or Apache Iceberg**.
  - Feature groups are tagged and searchable for reuse.
- **SageMaker Clarify:**
  - Detects **pre-training data bias** and **post-training (model) bias**.
  - Provides **explainability**: which features drove a prediction (SHAP-based feature attribution).
  - Also used for FM evaluation with JumpStart (needs the new Studio experience).
  - *Closed to new customers since July 30, 2026* (see above).
- **Model Monitor:**
  - **Data quality:** drift from the baseline in statistics, missing columns and nulls.
  - **Model quality:** accuracy and precision against ground truth.
  - Also monitors bias drift and feature-attribution drift.
  - *Closed to new customers since July 30, 2026* (see above).
- **ML governance:**
  - **Role Manager:** preconfigured persona-based IAM roles. *Closed to new customers since July 30, 2026*; replace with IAM roles, **IAM Identity Center** permission sets, **IAM Access Analyzer** policy generation and CloudFormation/CDK.
  - **Model Cards:** document intended uses, risk ratings and training details.
  - **Model Dashboard:** a central view of all models in the account.
- **Amazon A2I:**
  - Human review when a model's **confidence is low**, or for random-sample audits. *Closed to new customers since July 30, 2026.*
  - Built-in integration with **Textract** (forms, claims, prescriptions) and **Rekognition** (content moderation).

---

## 10. More Tools for Building AI Apps

| Service | GenAI relevance |
|---|---|
| **Lambda** | Tool and action group implementations, parameter validation, on-demand FM calls without provisioned capacity, webhooks, custom aggregation (weighted averages or voting across models). Kinesis batches up to 10,000 records; Payload **6 MB** sync request/response, **200 MB** streamed response, **1 MB** async. |
| **API Gateway** | Front for models and feedback collection. **Usage plans**, throttling (account default **10,000 RPS with a 5,000-request burst** per Region, token-bucket; 2,500/1,250 in some newer Regions; 429 when exceeded; per-client limits through usage plans), **request validators + JSON schema** to enforce token limits and required fields, request transformations for routing. Endpoint types: Edge-optimized (default), Regional, Private. Auth: IAM, Cognito, custom authorizer. Edge-optimized ACM certificates must be in us-east-1. |
| **AppConfig** | **Dynamic model selection with no code change or restart** (feature flags, configuration profiles in S3). Gradual rollout, rollback via CloudWatch alarms, validation with JSON Schema or Lambda. Good for A/B tests and model rollouts. |
| **Step Functions** | Workflows (Task, Choice, Wait, Parallel, **Map**, Pass, Succeed, Fail). Native Bedrock integration (`InvokeModel` with guardrails, `CreateModelCustomizationJob`). **ReAct** patterns, circuit breakers, human approval, auditable state transitions. **256 KB limit** on data passed between states (store larger data in S3 or DynamoDB). Maximum execution 1 year. |
| **EventBridge** | Schedules (cron) and event rules. Triggers KB and vector-store sync. Cross-account buses, archive and replay, Schema Registry. |
| **SQS** | Decoupling. Standard queues are at-least-once with best-effort ordering, messages up to **1 MiB** (use the Extended Client Library with S3 for larger), retention 4 days by default (min 60 s, max 14 days), delay up to 15 min. Scale consumers on `ApproximateNumberOfMessages`. |
| **SNS** | Pub/sub fan-out to SQS, Lambda, email, HTTP and more. |
| **AppSync** | GraphQL. Lambda resolvers for **real-time FM inference**; **VTL** maps GraphQL requests to model inputs. |
| **Amplify** | Full-stack web and mobile apps (auth, storage, APIs, CI/CD). |
| **CodePipeline / CodeBuild / CodeDeploy** | CI/CD. `buildspec.yml` (phases: install, pre_build, build, post_build). `appspec.yml`. CodeDeploy supports in-place or blue/green, and Lambda/ECS traffic shifting (Canary10Percent5Minutes, Linear10PercentEvery3Minutes, AllAtOnce). |
| **Outposts** | On-premises AWS racks for **data residency and jurisdiction compliance** and local FM inference. You're responsible for physical security. |
| **Wavelength** | AWS at the edge of **5G** networks for ultra-low latency. Light work at the edge, heavy work in the Region. |
| **AppFlow** | SaaS (Salesforce, SAP, Zendesk, Slack) ↔ AWS data transfer, optionally over PrivateLink. |
| **MLflow** | Managed in SageMaker: experiment tracking, tracing and evaluations. |

---

## 11. Governance, Evaluation & QA

### Evaluation approaches
- **Human evaluation:** user experience, contextual relevance, creativity, handling of complex cases.
- **Benchmark datasets:** questions and answers written by subject-matter experts, measuring accuracy, speed, scalability and context retrieval.
- **LLM-as-a-judge:** a trusted model scores responses. Risk: the judge may share your model's flaws.
- **Hybrid:** combine both to expose each approach's limits.

### Metrics ⭐
| Metric | What it measures |
|---|---|
| **ROUGE** | **Recall** of overlapping n-grams. Used for **summarization** and translation. ROUGE-1 (unigrams), ROUGE-2 (bigrams), **ROUGE-L** (longest common subsequence; coherence and order). |
| **BLEU** | **Precision** of n-grams. Used for **machine translation**. Has a brevity penalty; weak on fluency and grammar. |
| **BERTScore** | **Semantic similarity** using embeddings. Robust to synonyms and paraphrasing. |

### Bedrock Model Evaluations
- **Automatic** (built-in tasks, datasets and metrics), **Human** (a private work team, created in the console as a Cognito-managed team, or an existing Ground Truth/A2I workforce), **LLM-as-a-judge**, and **RAG evaluation** (retrieve-only or retrieve-and-generate). Datasets are JSONL in S3. Custom metrics are possible.

### Evaluation methods in detail
- **Automatic (programmatic):**
  - Choose a task type: summarization, Q&A, classification or open-ended generation.
  - Metrics are **accuracy, toxicity and robustness**.
  - Built-in datasets: **Gigaword** (summarization); **BoolQ, Natural Questions, TriviaQA** (Q&A); **Women's E-Commerce Clothing Reviews** (classification); **BOLD, RealToxicityPrompts, T-REx, WikiText2** (general generation). Or bring your own JSONL. (XSUM from the course isn't a Bedrock built-in.)
  - Summarization accuracy uses **BERTScore**.
- **LLM-as-a-judge:** needs a **generator model** and an **evaluator (judge) model**. The judge scores quality metrics such as correctness, completeness, helpfulness and faithfulness, plus responsible-AI metrics, and explains each score. Custom metrics are supported. To evaluate a non-Bedrock model, supply your own inference responses in the dataset (Bedrock skips the invoke step).
- **Human evaluation:**
  - The work team is a **private** team (Cognito-managed, or Ground Truth/A2I). Up to **50 workers per team**. (Older material mentions an AWS-managed team; current docs show only private teams.)
  - Compares **up to 2 inference sources** per job. A source can be a Bedrock model or your own response data.
  - Good for subjective qualities such as style, tone and brand voice.
- **RAG evaluation:**
  - Evaluates **retrieve-only** (context relevance and coverage) or **retrieve-and-generate** (correctness, faithfulness and so on).
  - Works for Bedrock KBs **and for RAG sources outside Bedrock**.
  - The dataset holds prompts and reference responses.

### Deployment validation
- **Synthetic user workflows** (unit tests aren't enough for non-deterministic GenAI): CloudWatch Synthetics canaries, Step Functions, EventBridge, Lambda. Store results in S3, query with Athena, view in QuickSight.
- AI-specific checks: **hallucination rate, semantic drift, faithfulness, compliance**. Check that response variability stays within an accepted range.

### GenAI QA techniques
| Technique | What it catches |
|---|---|
| **Golden dataset** | Curated prompts with approved answers, re-run on every prompt or model change to catch hallucinations and regressions |
| **Output diffing** | Compares responses across versions or repeated runs (semantic similarity) to measure **consistency** and spot drift |
| **Reasoning path tracing** | Agent traces and spans show which step or tool produced the wrong logic |
| **Prompt regression tests in CI/CD** | Evaluation jobs or Lambda checks in CodePipeline; publish scores as **CloudWatch custom metrics** and alarm on drops |
| **Automated quality gates** | Block a deployment when evaluation scores, hallucination rate or latency miss thresholds |
| **Edge-case testing** | Step Functions runs a suite of adversarial and boundary prompts and checks the outputs with Lambda |
| **Semantic drift checks** | Track the embedding distance of inputs and outputs over time and alarm on a shift |

- **Reporting to stakeholders:** evaluation results in S3 → Athena → **Quick Sight** dashboards (model comparisons, trends), or **Managed Grafana** / CloudWatch dashboards for operational metrics; schedule automated reports.

### Troubleshooting playbook
| Symptom | Likely cause | Fix |
|---|---|---|
| `ValidationException` about input length, or answers ignore part of a document | **Context window overflow** | Count tokens first (`CountTokens`), summarize old turns, retrieve fewer or smaller chunks, or use a longer-context model |
| Response stops mid-sentence; `stopReason` is `max_tokens` | **Truncation** | Raise `maxTokens`, ask for shorter output, or continue in a follow-up call |
| Relevant passages split or missing | Chunking | Semantic or hierarchical chunking, add overlap, tune chunk size per document type (**dynamic chunking**) |
| Retrieval returns off-topic chunks | **Embedding quality** or mismatch | Same embedding model for documents and queries, a domain-appropriate model, correct dimensions, re-embed after changing models, add hybrid search and a reranker |
| Quality fell after a prompt change | Prompt regression | **Compare versions** in Prompt Management, re-run the golden dataset, roll back to the previous version |
| Output breaks downstream parsing | Format drift | JSON Schema structured output, **schema validation** in Lambda, retry with the validation error |
| Answers get worse over weeks | Data or usage drift | Sync the KB, monitor semantic drift and evaluation scores |
| Throttling errors | TPM/RPM quota | Backoff with jitter, cross-Region inference, quota increase, watch `EstimatedTPMQuotaUsage` |

### Responsible AI
- Dimensions: Fairness, Explainability, Privacy & Security, Safety, Controllability, Veracity & Robustness, Governance, Transparency.
- Tools: Bedrock evaluations and Guardrails, **SageMaker Clarify** (bias and explainability), Model Monitor, **A2I** (human review), **SageMaker ML Governance** (Role Manager, **Model Cards**, Model Dashboard). Clarify, Model Monitor, A2I and Role Manager are closed to new customers since July 30, 2026 (see [section 9](#9-managing-models-with-sagemaker-ai)).
- **Data lineage and source attribution:** register every RAG and fine-tuning data source in the **Glue Data Catalog** (crawlers and jobs record where data came from and how it was transformed; lineage is also visible in SageMaker Unified Studio). Store source metadata (URI, version, owner, date) with each chunk so answers can **cite sources**. Generate **model cards programmatically** (SageMaker Model Cards API) in the pipeline. **CloudTrail** records who changed what; invocation logs and CloudWatch Logs are the decision logs.

### Responsible AI: 8 dimensions and AWS tools

| Dimension | Meaning | AWS tool |
|---|---|---|
| **Veracity and robustness** | Correct output even with unexpected or adversarial input; no hallucinations | Bedrock evaluations (robustness), Guardrails contextual grounding |
| **Safety** | Prevent harmful or toxic output and misuse | Guardrails content filters, toxicity evaluation |
| **Privacy and security** | Don't leak training data or PII; respect copyright | Guardrails PII filters, Macie, Comprehend |
| **Explainability** | Decisions can be traced and explained, for example loan approvals | **SageMaker Clarify** |
| **Fairness** | No bias; diverse outputs | **SageMaker Clarify** (bias) |
| **Transparency** | Tell stakeholders about the system's biases, ethics and regulatory status | **Model Cards**, AI Service Cards |
| **Controllability** | Mechanisms to monitor and steer behavior | **Model Monitor**, A2I (both closed to new customers since July 30, 2026) |
| **Governance** | Best practices across the AI supply chain | SageMaker ML Governance, Audit Manager |

- **Watermarking isn't a Guardrails feature.** The Amazon image models (Titan Image Generator, Nova Canvas) embed an **invisible watermark** in generated images, and Bedrock offers watermark detection for them.

### CloudWatch
- **Logs:** log groups and streams, retention, KMS. Export to S3 (`CreateExportTask`) is a batch job that can take from seconds to hours (the course says up to 12 h); use **subscription filters** for real time (Kinesis, Firehose, Lambda). **Logs Insights** queries logs (including across accounts).
- **Alarms:** OK, INSUFFICIENT_DATA or ALARM. Composite alarms (AND/OR) reduce noise. Alarms can be based on metric filters.
- GenAI monitoring: **Bedrock model invocation logs** (prompts and responses), **prompt regression testing**, latency, error rates, token bursts, response drift, hallucination rates, cost anomalies, business KPIs.
- **CloudWatch RUM:** real user monitoring for mobile and web apps (end-to-end performance).

### More monitoring details
- Other Bedrock runtime metrics in CloudWatch: `LegacyModelInvocations` (calls to legacy models) and `OutputImageCount`, alongside Invocations, InvocationLatency, InvocationThrottles, InvocationClientErrors/ServerErrors, InputTokenCount and OutputTokenCount.
- **Guardrails publish their own CloudWatch metrics**, such as invocations and interventions.
- **CloudWatch Logs Insights queries logs, not metrics.** Use metrics and alarms for thresholds.
- **Knowledge Base logging has two log types:**
  - **Ingestion logs** answer "did we load the knowledge correctly?" They cover ingestion start and finish, chunking, embedding generation and per-document status.
  - **Resource logs** answer "how is the knowledge being queried?" They cover `Retrieve` and `RetrieveAndGenerate` calls, request metadata (timestamp, KB ID) and success or failure.

### CloudTrail
- Records API calls (on by default). **Management events** (logged by default), **Data events** (S3 object and Lambda invoke; off by default), **Insights events** (unusual activity). Retention is 90 days; send to S3 and query with Athena for longer.
- **GenAI:** audits **all Bedrock API calls**, including who used which prompt resource and when. Often a compliance requirement.

### X-Ray
- Distributed tracing (segments, subsegments, annotations, sampling) and a service map. On Lambda, enable Active Tracing and grant `AWSXRayWriteOnlyAccess`.
- **The X-Ray SDKs and daemon entered maintenance mode on February 25, 2026** (security fixes only). AWS recommends instrumenting with **OpenTelemetry (ADOT SDK / CloudWatch agent)**. AgentCore Observability is OpenTelemetry-based too.

### Lake Formation
- Secure data lakes built on Glue. **Row, column and cell-level security** via data filters (`CreateDataCellsFilter`). Tag-based policies. Cross-account sharing via RAM. (The course mentions governed tables with ACID transactions; that page is no longer in the Lake Formation guide. For ACID tables, use open table formats such as Apache Iceberg.)

---

## 12. Security, Identity & Compliance

- **Least privilege:** start broad in development, then lock down. **IAM Access Analyzer** generates least-privilege policies from actual access activity.
- **Data masking** (for example, all but the last 4 digits; Glue DataBrew and Redshift masking policies) and **anonymization** (random replacement, shuffling, encryption, **hashing**, deletion, or not importing the data at all).
- **Salting:** a unique random salt per user before hashing defeats rainbow tables. Rotate salts.
- **IAM:** users, groups, roles (EC2, Lambda), policies (Version, Statement, Effect, Principal, Action, Resource, Condition), MFA, password policy.
- **IAM Identity Center:** single sign-on across Organizations accounts and SAML apps, **permission sets**, **ABAC**. Used by Q Business and Quick.
- **Control Tower:** multi-account governance. "Guardrails" are now called **controls**. **Preventive = SCPs** (and RCPs); **detective = AWS Config rules**; **proactive = CloudFormation hooks** (checked before a resource is provisioned). Controls apply per OU.
- **KMS:** symmetric (AES-256) or asymmetric keys. AWS-owned, AWS-managed (rotated yearly) or customer-managed ($1/month; rotation optional) keys. Key usage is audited in CloudTrail.
- **Macie:** ML-based discovery of **PII in S3**, with alerts via EventBridge.
- **Secrets Manager:** automatic rotation (via Lambda), RDS integration, multi-Region replicas. (SSM **Parameter Store** is a simpler config/secret store.)
- **Cognito:** **User Pools** handle app sign-in (integrates with API Gateway and ALB). **Identity Pools** exchange tokens for temporary AWS credentials (fine-grained, for example DynamoDB row-level access).
- **WAF:** layer-7 protection (SQL injection, XSS, rate limits, geo-blocking, IP sets) on ALB, API Gateway, CloudFront, AppSync and Cognito. **Use it for customer-facing chatbots.**
- **VPC:** subnets, IGW, NAT, NACLs (stateless, allow and deny rules), security groups (stateful, allow only), Flow Logs, peering (not transitive), **VPC endpoints** (gateway endpoints for S3 and DynamoDB; interface endpoints for most services), Site-to-Site VPN, Direct Connect.
- **PrivateLink:** private access to services (Bedrock, SageMaker, Comprehend Medical) without IGW, NAT or peering. Needs an NLB on the provider side and an ENI on the consumer side. **Use it for sensitive fine-tuning and training data.**

### Secure access to FMs and GenAI gateways
- **Identity federation:** workforce users sign in through **IAM Identity Center** (SAML/OIDC from Okta, Entra ID and others); customer-facing apps use **Cognito**. **Trusted identity propagation** carries the user's identity through to data services. **AgentCore Identity** handles agent inbound and outbound auth.
- **Role-based access to models:** IAM policies that allow `bedrock:InvokeModel` only on approved **model or inference profile ARNs**; tag-based (ABAC) conditions per team; **SCPs** to block unapproved models across the organization.
- **GenAI gateway** (a centralized abstraction layer): **API Gateway** (WAF, authorizers, usage plans) → **Lambda** that routes to models, applies Guardrails, logs, counts tokens per team and enforces quotas → Bedrock or SageMaker. One place for **auth, routing, cost tracking, rate limits, safety and observability**; teams never call models directly.
- **CI/CD for GenAI:** **CodePipeline** → **CodeBuild** runs unit tests, prompt regression and evaluation jobs and security scans (Inspector for container images) → deploy with CloudFormation or CDK → canary release with automatic rollback on alarms.
- **AWS Encryption SDK:** **client-side** envelope encryption (with KMS keys) of prompts, documents or embeddings before they are stored.
- **AWS Service Catalog:** publish pre-approved, compliant GenAI stacks (CloudFormation products) that teams can launch themselves.

### More security and compliance details
- **Macie:** finds PII and sensitive data **only in S3**. Sends findings to EventBridge and Security Hub for remediation.
- **PrivateLink:** private connectivity between VPCs, AWS services and on-premises networks (via Direct Connect) **without crossing the public internet**, which reduces exposure to DDoS and brute-force attacks.
  - **Interface endpoints** (ENIs, PrivateLink) work for most services, **including Bedrock**.
  - **Gateway endpoints** exist only for **S3 and DynamoDB**, and they are free.
- **IAM:**
  - **Users and groups:** long-term credentials.
  - **Roles:** **temporary credentials**, assumed by services and apps. Bedrock, Lambda and agents should always use roles.
  - **Policies:** JSON documents of allowed and denied actions.
- **Config vs CloudTrail vs CloudWatch:**
  - **Config:** *what* changed in a resource's configuration, and whether it is still compliant (rules and remediation).
  - **CloudTrail:** *who* made which API call, when. Used for audits under SOC, PCI and HIPAA.
  - **CloudWatch:** metrics, logs, alarms, dashboards.
- **Inspector:**
  - Scans for vulnerabilities and unintended network exposure.
  - Covers EC2, **ECR container images (including in CI/CD)** and Lambda.
- **Trusted Advisor:** best-practice checks for cost, security, resilience, performance, operational excellence and **service limits**.
- **AWS Artifact:** on-demand downloads of AWS compliance reports and agreements (ISO, PCI DSS, SOC). Auditors can get access through an IAM role.
- **Audit Manager:** continuous evidence collection mapped to prebuilt frameworks (HIPAA, GDPR, PCI DSS). Pulls from CloudTrail, Security Hub and other sources.
- **Regulations and standards:**
  - Industry and data protection: HIPAA, PCI DSS, GDPR, CCPA.
  - Assurance programs: SOC 1 (financial reporting), SOC 2 (internal controls), SOC 3 (public SOC 2 summary), FedRAMP.
  - AI-specific: the **EU AI Act** (the first comprehensive legal framework on AI, risk-based), the **Algorithmic Accountability Act** (US, impact assessments) and **ISO/IEC 42001:2023** (AI management systems).
- **Generative AI Security Scoping Matrix.** Scopes run from 1 to 5, from **least to most ownership** of the model and data:

| Scope | Name | Example |
|---|---|---|
| 1 | **Consumer app** | An employee uses a public chat website. You don't own the model or data. |
| 2 | **Enterprise app** | A third-party SaaS with embedded GenAI, under an enterprise agreement |
| 3 | **Pre-trained models** | You build an app on a third-party FM through an API, for example a RAG chatbot on Claude via Bedrock |
| 4 | **Fine-tuned models** | You fine-tune an FM with your own data, for example medical record summarization |
| 5 | **Self-trained models** | You train a model from scratch and own everything |

---

## 13. Other Services You Should Know

- **Analytics:** **Athena** (serverless SQL on S3), **EMR** (managed Hadoop/Spark; primary (formerly master), core and task nodes), **QuickSight** (BI with SPICE; now part of AWS Quick, see section 7), **Kinesis Data Streams** (real time; records up to **10 MiB** (raised from 1 MiB); retention 24 h by default, up to 365 days), **MSK** (managed Kafka).
- **Compute and containers:** EC2, **ECS** (EC2 or Fargate launch types; task roles), **EKS**, **Fargate**, **ECR**.
- **Customer engagement:** **Lex** (chatbots: intents and slots), **Connect** (contact center).
- **Databases:** **DocumentDB** (MongoDB-compatible), **ElastiCache** (Redis, Memcached, and **Valkey with vector search** for semantic caching), **MemoryDB** (durable in-memory store; Valkey/Redis vector search with FLAT or HNSW), **Neptune** (graph; **Neptune Analytics** offers `vectors.topKByEmbedding`).
- **Developer tools:** CDK (code → CloudFormation), SAM, CloudFormation, CLI/SDK, CodeArtifact, **CodePipeline / CodeBuild / CodeDeploy** (CI/CD), **Amazon Q Developer** (generate, explain and refactor code, write tests, diagnose errors), **Kiro** (AWS's agentic, spec-driven IDE), **X-Ray** (tracing).
- **More compute:** **App Runner** (run a containerized web app or API, such as a chat front end, without managing servers), **Lambda@Edge** (code at CloudFront edge locations for auth, header rewrites or A/B routing).
- **Ops and monitoring:** **CloudWatch Synthetics** (scheduled canary scripts that test endpoints and user flows), **AWS Chatbot**, now **Amazon Q Developer in chat applications** (alarms and ops in Slack or Teams).
- **Integration:** **AppSync** (GraphQL with real-time subscriptions; a Bedrock runtime resolver invokes models directly), **AppFlow** (SaaS data into S3), **DynamoDB Streams** (change data capture → Lambda, e.g. to re-embed changed records).
- **Amazon Q Business Apps:** lightweight GenAI apps built on Q Business data (Q Business is closed to new customers since July 30, 2026; its successor is AWS Quick).
- **Machine learning:** **A2I** (human review of low-confidence predictions; closed to new customers since July 30, 2026), **Kendra** (ML enterprise search with **document-level ACLs**; closed to new customers since July 2026, replaced by Bedrock Managed KBs), **Rekognition** (images and video, content moderation with `DetectModerationLabels`, Custom Labels), **Textract** (OCR, forms and tables), Transcribe.
- **Management:** Auto Scaling, **Cost Anomaly Detection**, **Cost Explorer**, Managed Grafana, **Systems Manager** (Session Manager, Parameter Store).
- **Migration:** **DataSync** (bulk sync from on-premises), **Transfer Family** (SFTP/FTPS/FTP into S3 or EFS).
- **Networking:** **CloudFront** (CDN with OAC), ALB, NLB and GWLB, **Global Accelerator** (anycast IPs, TCP/UDP, fast failover), Route 53.
- **Storage:** EBS (tied to one AZ), EFS (shared NFS across AZs, Linux), S3.
- **Out of scope for the exam** (so not a correct answer on their own, even though some appear in these notes as context): AWS Budgets, Cost and Usage Report, Savings Plans, AWS IoT Greengrass, Amazon Redshift (the KB structured-data feature can still appear), Direct Connect, Transit Gateway, VPN, AWS Batch, Trusted Advisor, IoT Core, Kinesis Video Streams, Amazon Forecast, DevOps Guru. Full list: the exam guide's out-of-scope services page.

### More AI services
- **Rekognition:** image and video analysis. Content moderation, identity verification (face match during onboarding), celebrity and people tagging in media.
- **Lex:** voice and chat bots. Call-center bots, transactional bots (pizza ordering, travel), enterprise productivity bots, device-control bots.
- **Transcribe:** speech to text. Medical transcription, call analytics and agent assist, **toxic-speech detection** (gaming, social media; uses audio and text cues; 7 categories: sexual harassment, hate speech, threat, abuse, profanity, insult, graphic), PII redaction.
- **Translate:** **75 languages**. Real-time and batch (S3 to S3), automatic source-language detection, **profanity masking**, document translation.
- **Comprehend:** text NLP. **PII detection and redaction**, sentiment, entities, key phrases, language detection, custom classification. Examples: support-ticket analytics, insurance-claim entity extraction.
- **Polly:** text to lifelike speech, for eLearning, content narration and telephony.

---

## 14. Architectural Decision Cheat Sheet

### Choosing a vector store ⭐⭐
| If the question mentions… | Pick |
|---|---|
| SharePoint, Confluence, **existing document permissions or ACLs** | **Amazon Kendra** (classic exam answer) / **Bedrock Managed KB** with document-level permissions (current AWS recommendation; Kendra is closed to new customers) |
| **Graph relationships** (fraud rings, who-knows-who, lineage, dependencies) | **Neptune Analytics** |
| Already on Postgres, need **joins or transactions + vectors** | **Aurora PostgreSQL + pgvector** |
| **Huge corpus, cost pressure**, infrequent queries, data in S3 | **S3 Vectors** |
| Full search platform, **fine-grained tuning control** (HNSW, shards) | **OpenSearch managed cluster** |
| **Unpredictable or spiky traffic, minimal operations** | **OpenSearch Serverless** |
| Chat history and operational data already in DynamoDB | **DynamoDB vector indexes** |
| Microsecond latency, semantic cache | **ElastiCache for Valkey / MemoryDB** |

**Mnemonic:** *Cost → S3 Vectors · Permissions → Kendra (or Managed KB) · Relationships → Neptune · SQL → Aurora · Search → OpenSearch.*

### OpenSearch managed vs Serverless
| | Managed | Serverless |
|---|---|---|
| Billing | Always-on nodes (instance-hours) | OCU-hours for indexing and search + S3-backed storage |
| Tuning | Full control | Limited |
| Latency | Predictable | Variable |
| Exam cue | "fine-grained control" | "unpredictable traffic" |

### When to use Step Functions
- When you need **auditable state transitions, retries and failure isolation, explicit or human approval steps**, or long-running orchestration.

### Choosing the orchestration layer
1. Minimal, simple chaining → **Lambda**.
2. Document retrieval only (RAG) → **Knowledge Bases**. *A KB supplies context; it is not an orchestrator.*
3. Autonomous reasoning and tool selection → **an agent**: AgentCore (harness/Runtime) with Strands or another framework; Bedrock Agents (classic) on older exam questions.
4. Human approval, automatic retries and error handling → **Step Functions**.
5. Deterministic workflow with an AI-reasoning step → **Step Functions + AI agent**.
6. Low-code or no-code visual GenAI workflow → **Bedrock Flows** (nodes for prompts, models, KBs, agents, Lambda, conditions and iterators).

**Step Functions:**

| | **Standard** | **Express** |
|---|---|---|
| Maximum duration | **1 year** | **5 minutes** |
| Execution guarantee | **Exactly-once** | **At-least-once** |
| History | Built-in, auditable execution history | None. **Enable CloudWatch Logs.** |
| Use for | Order processing, ETL, human-in-the-loop | High-volume microservice APIs, stream processing |

- State types: **Task** (calls 400+ AWS services through SDK integrations, plus HTTPS APIs; see [step-functions.md](../service-deep-dives/step-functions.md)), **Choice**, **Parallel**, **Map** (the same step over many items), **Wait** (delay or approval), Pass, Succeed and Fail. Built-in retry and catch.
- **Maximum payload: 256 KB per state transition** (both types). Store larger data in S3 and pass a pointer.

### Reference architectures
- **Internal legal Q&A chatbot:** Cognito → API Gateway → Lambda → Bedrock with **Kendra** retrieval (document-level ACLs, SharePoint). The user context passes through to Kendra. (Current AWS equivalent: a Bedrock Managed KB with a SharePoint connector and document-level permissions.) No CloudFront or WAF needed.
- **Customer-facing chatbot:** **WAF + CloudFront** → API Gateway → Lambda → Bedrock + OpenSearch Serverless, plus Guardrails and Cognito if personal data is involved. Ingestion: S3 → EventBridge → Lambda → Bedrock embeddings → OpenSearch.

### Choosing the compute layer

| Option | Best for | Limits and notes |
|---|---|---|
| **Lambda** | Orchestration glue, KB calls, agent tools, pre/post-processing | **30-minute** maximum (15 when the exam was written). Default concurrency **1,000** per Region. Not for hosting models. See [lambda.md](../service-deep-dives/lambda.md). |
| **ECS/Fargate** (or EKS) | Long-running services, RAG ingestion pipelines, containerized apps | Fargate has no GPUs. Use ECS on EC2 for GPU hosting. |
| **EC2** | Custom training and inference, self-hosted models | **Trainium = training**, **Inferentia = inference** (low-cost accelerators) |

### Choosing the API and front-end layer

| Option | Choose when |
|---|---|
| **API Gateway HTTP API** | Simple, cheapest, low latency, JWT auth (REST APIs also support JWT authorizers since Nov 2026). See [api-gateway.md](../service-deep-dives/api-gateway.md) |
| **API Gateway REST API** | You need **API keys, usage plans and quotas, per-client throttling**, WAF, request validation, caching |
| **API Gateway WebSocket API** | Bidirectional streaming chat. Routes `$connect`, `$disconnect` and `$default`. **2-hour maximum connection** and **10-minute idle timeout**. Store connection IDs in **DynamoDB**. |
| **Private API** | Internal only, reached through a VPC endpoint |
| **AppSync** | GraphQL, real-time **subscriptions**, offline sync, AI resolvers |
| **ALB/NLB + ECS/EC2** | Long inference that exceeds API Gateway's **29-second integration timeout** (HTTP APIs max 30 s; Regional and private REST APIs can request a higher limit; edge-optimized can't). Response streaming is another fix. |

- **Asynchronous Lambda invocations** (S3, SNS or EventBridge triggers) **retry automatically**: by default twice, with a DLQ or destination for failures. Synchronous API Gateway calls don't retry.

### Quick "if you see X, think Y"
- Dynamic model switching without redeploying → **AppConfig**
- Same prompt prefix reused heavily → **Prompt caching**
- Similar (not identical) repeated questions → **Semantic caching** (Valkey or MemoryDB)
- Throttled in one Region → **Cross-region inference** (check SCPs)
- Data residency + cross-region → **Geographic inference profile**
- Estimate cost before calling the model → **CountTokens**
- Large offline workload → **Bedrock Batch Inference**
- Custom or fine-tuned model in Bedrock → **Provisioned Throughput** (or an on-demand **custom model deployment** for supported models such as Nova and Llama 3.3 70B)
- Model trained in SageMaker, want serverless inference → **Bedrock Custom Model Import**
- Reduce hallucinations against source data → **Contextual grounding check**; for complex rule policies → **Automated Reasoning checks**
- PII in prompts or outputs → **Guardrails PII masking**, **Comprehend** pre/post filters, **Transcribe redaction**, **Macie** for S3
- PHI → **Comprehend Medical `DetectPHI`**
- Extract fields from IDs, invoices, video or audio → **Bedrock Data Automation** (blueprints)
- Turn APIs or Lambda into MCP tools for agents → **AgentCore Gateway**
- Fine-grained rules on agent tool calls → **AgentCore Policy (Cedar)**
- Deploy an agent from any framework serverlessly → **AgentCore Runtime**
- Agent's own OAuth credentials to third-party tools → **AgentCore Identity**
- Audit who called Bedrock → **CloudTrail**; prompt and response content → **model invocation logs**
- Bias or explainability → **SageMaker Clarify**; drift → **Model Monitor** (both closed to new customers since July 30, 2026; still possible exam answers)
- Safe model rollout → **SageMaker deployment guardrails** (canary/linear) or **shadow tests**
- Human review of low-confidence output → **A2I** (closed to new customers since July 30, 2026)
- Employees asking questions of company data with SSO and permissions → **Amazon Q Business** (older questions) / **AWS Quick** (Q Business is closed to new customers)
- Enterprise search with existing ACLs → **Kendra** (older questions) / **Bedrock Managed KB** (Kendra is closed to new customers)
- Agent session summaries kept for N days (Agents Classic memory) → configure **1–365 days**

---

## 15. Numbers to Memorize

| Item | Value |
|---|---|
| Bedrock default fixed chunk size | **300 tokens** |
| Semantic chunking buffer = 1 | 3 sentences considered |
| Titan Text Embeddings V2 default | 1024 dimensions (also 512, 256); G1 Text fixed at 1536 |
| Binary vector compression | 32× vs float32 |
| OpenSearch shard size | **10–30 GiB latency-sensitive search**; **30–50 GiB write-heavy / large revisions** (slides: semantic 30–50, hybrid 10–30) |
| OpenSearch Serverless minimum OCUs | Classic: 2 indexing + 2 search; collection groups: configurable down to 0 |
| OpenSearch storage formula | source × (1 + replicas) × 1.45 |
| S3 Vectors | up to 90% cheaper; 100 ms–1 s latency; 500 vectors per put; 10K indexes per bucket; 2B vectors per index |
| DynamoDB item max / vector indexes per table | 400 KB / 5 (adjustable to 20) |
| Global cross-region inference | ~10% cost saving |
| Exponential backoff (course rule of thumb) | 100 ms start, ×2, 3–5 retries, ±100 ms jitter |
| Connection pool (course rule of thumb) | 10–20 per instance, TTL 60–300 s |
| API Gateway account throttle (default) | 10,000 RPS, 5,000 burst per Region (lower in some newer Regions) |
| Step Functions | Standard up to 1 year (exactly-once); Express up to 5 minutes (at-least-once); 256 KB payload between states |
| SQS message size / retention | 1 MiB / 4 days default, 14 days max |
| SageMaker large models | Course: up to 500 GB. Docs: raise EBS volume when >30 GB, download timeout when >40 GB |
| Ground Truth labeling cost reduction | up to 70% |
| CloudTrail event retention | 90 days |
| CloudWatch Logs → S3 export | Batch; seconds to hours (course: up to 12 h). Use subscription filters for real time |
| API Gateway integration timeout | REST 29 s (Regional/private can be raised); HTTP API 30 s |
| WebSocket API | 2-hour maximum connection, 10-minute idle timeout |
| Lambda | 30-minute maximum (was 15), default concurrency 1,000 |
| Bedrock Reserved tier | 99.5% uptime target; 1- or 3-month term |
| Bedrock Reserved tier minimum | 100K input TPM, 10K output TPM |
| Provisioned Throughput | No commitment, 1 month or 6 months |
| Batch inference | 50% lower price than on-demand |
| Prompt cache | 512–4,096 tokens minimum per checkpoint (by model); up to 4 checkpoints; 5-minute TTL (1 hour on recent Claude) |
| Agent memory retention (Agents Classic) | Up to 365 days by default; configurable 1–365 |
| Titan Text Embeddings V2 dimensions | 256 / 512 / 1024 |
| Reranking | Retrieve 20–50, keep 5–8 |
| Amazon Translate | 75 languages |
| Data Wrangler | 50+ third-party sources (now inside SageMaker Canvas) |
| Human evaluation | Up to 2 inference sources per job; 50 workers per team |
| Kinesis Data Streams record | Up to 10 MiB |
| Lambda payload | 6 MB sync, 200 MB streamed response, 1 MB async |

---

## 16. Exam Strategy

- Identify **what you're optimizing for** (cost, latency, operational overhead, security, compliance) and the **hard requirements** before reading the options.
- Use elimination. Distractors are often valid services used in the wrong context.
- Favour **managed and serverless** answers when "minimal operational overhead" appears.
- Watch for **cross-account**, **data residency**, **least privilege**, **PII/PHI** and **document-level permissions** cues.
- Prep resources: AWS Skill Builder (Standard Exam Prep Plan + the 20-question official practice set), the full practice exam, the official exam guide, the Well-Architected GenAI Lens. Take the practice exams repeatedly.
- Before the exam, review evaluation metrics (ROUGE, BLEU, BERTScore) and any services that are new to you.
- Check every exam-guide task against [exam-guide-coverage.md](exam-guide-coverage.md), which also lists in-scope services these notes barely cover and out-of-scope services to rule out.

---

## 17. Practice Exam Insights

> These are the concepts the two practice exams (150 questions) tested that go beyond the slides, or that the questions stressed heavily. The questions are much more API-specific than the slides: expect exact parameter names, API names and field names.

### 17.1 Bedrock runtime APIs: picking the right call ⭐⭐
| Need | Use |
|---|---|
| One message format across many chat models (multi-turn, tools, guardrails) | **`Converse`** / **`ConverseStream`** on **`bedrock-runtime`** (not the `bedrock` control-plane endpoint) |
| Model-specific parameter with Converse (for example top_k) | Put it in **`additionalModelRequestFields`**. Only common fields go in `inferenceConfig`; anything else there causes **HTTP 400**. (`additionalModelResponseFieldPaths` is for extra *response* fields.) |
| Image generation, embeddings, specialized models | **`InvokeModel`** with an `application/json` body that matches **each model's native schema**. Customized and imported models need their own documented body, so build a model-aware serialization layer. |
| IAM permission for Converse | **`bedrock:InvokeModel`** (ConverseStream uses `bedrock:InvokeModelWithResponseStream`) |
| Long-running jobs (minutes) with S3 output | **`StartAsyncInvoke`** (asynchronous invocation; poll the `invocationArn`). Use Converse for fast chat. |
| Check that a model supports streaming before enabling it | **`GetFoundationModel`** → `responseStreamingSupported` |
| Model selection | "Models at a glance" + model cards + discovery APIs (`ListFoundationModels`). Compare modality, context window, **API support (Converse/ConverseStream)**, Region availability, inference types (on-demand vs Provisioned Throughput), **lifecycle status** (avoid models nearing retirement). Then run **Bedrock evaluation jobs** with your own prompts plus latency and price. Don't rely on public benchmarks alone. |
| Onboard an app that uses an OpenAI SDK | Use Bedrock's documented **OpenAI-compatible API** path for that app only, and keep Bedrock-native APIs for everything else. |
| Per-request tags (tenant, experiment, prompt version) | **`requestMetadata`** in Converse. These values show up in **model invocation logs**, so you don't have to parse prompt text. |
| Managed prompt + variables | Converse with the **prompt version ARN as `modelId`** + **`promptVariables`**. `InvokeModel` doesn't resolve Prompt Management variables. |
| Converse multimodal limits | **At most 20 images and 5 documents per message.** Include a text block whenever documents are present. Partition large packages across messages. |

### 17.2 Streaming through API Gateway
- **REST API response streaming:** set the response transfer mode to **`STREAM`** with a Lambda **AWS_PROXY** integration, using the **`/response-streaming-invocations`** Lambda URI (not the standard invocation URI). Lambda calls `ConverseStream` and writes **SSE frames from `contentBlockDelta` events** (don't pass Bedrock EventStream events through unchanged). This keeps the REST contract with no WebSocket needed, and supports responses over 10 MB.
- Log **`timeToFirstContent`** for first-token latency at the API layer.
- CloudWatch metrics: **`TimeToFirstToken`** for streaming paths, **`InvocationLatency`** for non-streaming paths.
- **Latency-optimized inference** (`performanceConfig.latency = optimized`) + ConverseStream gives the fastest time to first token on the same model.

### 17.3 Monitoring and logging ⭐
- **Model invocation logging** must be enabled **in each Region** where inference runs (logs stay in the same account and Region). Destinations: CloudWatch Logs and/or **S3**. **JSON bodies over 100 KB and binary/image data are delivered only to S3** (under the data prefix), so enable S3 large-data delivery when bodies are missing from the CloudWatch logs.
- **AWS/Bedrock** runtime metrics: `Invocations`, `InvocationLatency`, `TimeToFirstToken`, `InputTokenCount`, `OutputTokenCount`, `InvocationThrottles`, `InvocationClientErrors`, `InvocationServerErrors`. To alarm on **all** errors, including requests that failed before a model was identified, query **without a `ModelId` dimension**.
- **Knowledge Base metrics** live in the **`AWS/Bedrock/KnowledgeBases`** namespace (Invocations, ClientErrors, ServerErrors, Throttles). The caller needs **`cloudwatch:PutMetricData`** on that namespace or the metrics won't appear. **OpenSearch Serverless** metrics are in `AWS/AOSS`. Enable **KB ingestion log delivery** to see per-document status and chunk statistics. **KB CloudWatch metrics include no latency metric.** For request-level **`Retrieve` latency**, use **AWS X-Ray traces**.
- **App-computed scores** (confidence, grounding) → publish as **CloudWatch custom metrics** for near-real-time dashboards and alarms.
- **Client-side tool calls** in Converse: record `toolUseId`, tool name, latency and status **in your tool runner**, and correlate with invocation logs via `requestMetadata`. (Agent traces only apply to `InvokeAgent`.)
- **End-to-end triage without storing PHI:** **X-Ray** on API Gateway + Lambda (with Bedrock subsegments) + **structured JSON logs** carrying a correlation ID, prompt version, model ID, latency and *sanitized* attributes, queried with Logs Insights.
- **Audit:** CloudTrail captures Bedrock and Prompt Management API activity (who used which prompt version and when). **GuardDuty AI Protection** (a GuardDuty protection plan that reads CloudTrail data events from Bedrock, AgentCore and SageMaker AI) provides managed detection of anomalous model use, cost harvesting and prompt injection. CloudTrail **data events** cover Guardrails activity.
- **Weekly reports for non-technical stakeholders:** evaluation outputs in S3 → Athena tables → **scheduled QuickSight reports**.

### 17.4 Knowledge Bases: details that were tested ⭐⭐
- **Newly synced embeddings can take a few minutes to become queryable** after the ingestion job completes, so add a retrieval readiness check with retries.
- **Freshness:** call **`StartIngestionJob`** (an **incremental sync** that only reprocesses changed, added or deleted documents), then poll **`GetIngestionJob`** until it reaches a terminal status (COMPLETE). Don't recreate data sources or vector stores, and don't write to the vector store directly. Sync on a schedule or when source changes are published. If ingestion history shows no recent jobs, a sync simply wasn't run.
- **Custom chunking:** set `chunkingStrategy = NONE` + **`CustomTransformationConfiguration`** with a Lambda at **`POST_CHUNKING`** and an S3 intermediate bucket. This avoids FM chunking cost and lets you add per-chunk metadata such as `article_id`.
- **Metadata sidecar files:** name them **`<fileName>.<extension>.metadata.json`** (for example `report.pdf.metadata.json`), in the same S3 location or under **`metadataFilesPrefix`**, each **under 10 KB**. Set **`includeForEmbedding`** only on fields that should affect semantic similarity; other fields stay filter-only. Filter with `andAll`/`orAll`. **S3 object tags and user metadata are NOT used for filtering.**
- **Isolating retrieval problems:** call **`Retrieve`** (not RetrieveAndGenerate) with a fixed test set and inspect `retrievalResults`: content, metadata, location and **score**. This removes generation variance.
- **Exact IDs or codes ranked too low:** `overrideSearchType = HYBRID` (needs a filterable raw-text field) + a larger `numberOfResults` + **`rerankingConfiguration`** (`BEDROCK_RERANKING_MODEL`, `numberOfRerankedResults`).
- **Multi-part questions:** **decompose the query** (Lambda in Step Functions), call `Retrieve` once per subquery, merge the contexts, then generate one answer. Use `Retrieve` rather than RetrieveAndGenerate when the app must control final generation (for example to enforce a JSON schema).
- **Managed Knowledge Bases** (fully managed storage): retrieve with **`managedSearchConfiguration`**, use `Retrieve` for verification, and expose them through the **AgentCore Gateway managed KB connector** (tools: `Retrieve` and `AgenticRetrieveStream`). **`RetrieveAndGenerate` is NOT used with managed KBs**; the API reference points to `Retrieve` or `AgenticRetrieveStream` instead. Use `RetrieveAndGenerate` with citations for non-managed KBs.
- **Citations:** `RetrieveAndGenerate` returns citation spans and retrieved references. That is the user-facing evidence. **Retrieval scores are not a factuality guarantee.**
- **Document-level permissions with Confluence/SharePoint:** a Managed KB with native connectors, **document-level permissions**, user context passed at retrieval time, and scheduled `StartIngestionJob` calls. (Kendra is still the classic "respect existing ACLs" answer, but it closed to new customers on July 30, 2026, and AWS points to Managed KBs instead.)
- **Vector store for binary embeddings, with no clusters to manage:** **OpenSearch Serverless** (vector collection, **faiss** index with vector, text and metadata fields matching the embedding dimensions). S3 Vectors stores float32 vectors.
- **No existing vector DB and minimal operations:** S3 data source + `OPENSEARCH_SERVERLESS` storage configuration.
- **Retrieve-only RAG evaluation:** **single-turn** JSONL in S3 with `prompt` + **`referenceResponses`** (ground truth), metrics **`Builtin.ContextRelevance`** and **`Builtin.ContextCoverage`**. ContextCoverage uses **referenceResponses** as ground truth. **`referenceContexts` is only used for custom metrics on precomputed retrieval datasets.** Correctness and Completeness are retrieve-and-generate metrics. **Retrieve-and-generate** evaluation allows **up to 5 turns** and uses Correctness, Completeness, Faithfulness and CitationCoverage.

### 17.5 Embeddings and OpenSearch sizing
- **Titan Text Embeddings V2** (`amazon.titan-embed-text-v2:0`) supports **1024 (default), 512 or 256** dimensions. Halving memory → 512. Embed per **logical section**, not per whole page (pages with unrelated sections hurt recall).
- If the launch window doesn't allow another relevance test, pick a configuration you have **already tested** (for example 256 float dimensions) rather than adding untested quantization or binary conversion.
- **OpenSearch k-NN** stores vectors in dimensioned **`knn_vector`** fields. Choose the **primary shard count before ingestion**, because it can't be resized without a reindex. One index per domain or product line; fan out across them and **merge the top-k globally** when results must span the whole corpus.
- **Shard size depends on the workload:** **10–30 GiB per primary shard** when the question stresses **latency-sensitive search** (p95). **30–50 GiB** for **write-heavy** workloads (logs, large nightly revisions, moderate latency targets). The default five primary shards on a multi-TiB index → shards far too large.
- A k-NN query that must return top-N results overall needs **`size`** set as well as **`k`**. Setting `k` alone doesn't fix the size of the final result set across shards.

### 17.6 Guardrails: details that were tested ⭐⭐
- **Filter strength:** blocking at **MEDIUM and HIGH** confidence but not LOW → set the filter strength to **Medium**. (Strength sets the lowest confidence that gets blocked.)
- **Detect mode** reports findings without blocking. Use it to observe prompt-attack detections before enforcing.
- **Prompt attack filter** (jailbreaks, injection, prompt leakage): a Standard-tier `PROMPT_ATTACK` content filter with `inputStrength` and `inputAction = BLOCK`. **Denied topics and word filters are NOT the way to catch injection.**
- **Sensitive information filters:** **Mask** (anonymize) to keep the response useful, or **Block**. Add **custom regex** for internal IDs. Don't use word filters for PII.
- **`ApplyGuardrail` API:** evaluate any text without calling a model. Use **`source = INPUT`** to screen before downstream steps (route `GUARDRAIL_INTERVENED` to a terminal state) and `source = OUTPUT` for responses.
- **Tool results are NOT checked by the Converse guardrail.** Call **`ApplyGuardrail` on tool or partner text** before feeding it back to the model.
- **InvokeModel with guardrails:** pass the guardrail identifier and version and wrap user input in **guardContent input tags**. These are **required for the prompt-attack filter to apply** on `InvokeModel` and `InvokeModelWithResponseStream`.
- **Enforce guardrails org-wide:** IAM condition key **`bedrock:GuardrailIdentifier`** on runtime APIs makes callers include the approved guardrail. **Bedrock policies** in AWS Organizations can apply versioned guardrails centrally (only in Regions where Bedrock is used).
- **Defense in depth:** API Gateway validation and throttling → Comprehend PII redaction + `ApplyGuardrail` INPUT → Bedrock with a guardrail → `ApplyGuardrail` OUTPUT. Put **dynamic, context-dependent rules** (for example banned phrases that change during a match) in a **Lambda validator**, with Step Functions human review only for flagged cases.
- **Guardrail masking does NOT sanitize stored records:** model invocation logs and guardrail **trace match values** can still contain the original PII, so handle them separately.
- **Don't store raw PII in logs:** guardrail masking during inference + invocation logging disabled for that workload (or sanitized fields) + redact or tokenize PII in tool arguments, tool results and application logs.

### 17.7 PII pipeline pattern (asked several times)
- **Stored S3 files** → **Macie** discovery. **Free text before the model** → Lambda + **Comprehend `DetectPiiEntities`** (redact or mask). **Model responses** → Guardrails **sensitive information filters** (mask). **Retention** → **S3 Lifecycle expiration** (not Object Lock, which prevents deletion).

### 17.8 Prompt Management, Flows and optimization
- **CHAT prompt** type: a separate **System prompt** (role instructions kept apart from user messages), `{{variables}}`, then **create a version** (a stable snapshot) for production. Use drafts only for testing.
- **Advanced Prompt Optimization:** an evaluation-driven prompt rewrite across up to several target models. Input is JSONL with matching `{{variable}}` inputs, **evaluationSamples** with ground truth, and **one evaluation method** per template. It returns latency and cost estimates; you then version the result. Limits: **up to 5 models per job**, **1–100 evaluation samples per template**. (Simple prompt optimization is a heuristic rewrite only.)
- **Bedrock Flows:** prompt, KB, Lambda and **Condition** nodes, so non-developers can maintain routing visually. **Publish a version and invoke a production alias.** Test with **`InvokeFlow` tracing enabled** to see per-node inputs and outputs. Prefer Condition nodes to Lambda for routing.
- **Flows vs Step Functions:** Flows for prompt chains or branching maintained as configuration. Step Functions for **parallel analyses, retries, execution history, human approvals and long waits**.
- **Prompt routers:** a configured router uses **two models from the same family** + a **fallback model**, invoked through one target. Use it when there's no custom routing logic and the routing signal is prompt complexity. If routing must follow business rules (a request category, locale, auditable paths), use **Flows conditions or Step Functions Choice states**.

### 17.9 Step Functions for GenAI ⭐
- **Standard** workflows (not Express) for long-running work (days), auditable history and human approval. Express runs at most 5 minutes.
- **Human approval:** a **callback task** (`.waitForTaskToken`) passes `$$.Task.Token`; a portal → API Gateway → Lambda in the **same account** calls **`SendTaskSuccess`/`SendTaskFailure`**. No polling, no activity workers.
- **ReAct loop:** Task states (Bedrock InvokeModel, tools) + **Choice** (loop control or cycle count) + **Fail** (unsafe outcome). Use DynamoDB for circuit-breaker state, and least-privilege IAM for each tool adapter.
- **Payloads over 256 KiB:** store them in S3 and pass an **S3Uri through the optimized Bedrock integration's `Input` field**.
- **Global timeout:** **`TimeoutSeconds` on the state machine.**
- **Parallel + Choice + Retry** for running analyses concurrently, branching on risk scores, and retrying transient errors.
- **Low-confidence intent → clarification:** a Comprehend custom classifier score triggers a Step Functions clarification workflow. Session context lives in **DynamoDB with TTL** (stateless web tier). Don't make the FM the sole workflow controller.

### 17.10 AgentCore: details that were tested ⭐
- **Gateway Lambda targets:** define a **`toolSchema`** (inputSchema per tool). Tool arguments arrive as **event properties**. Tool names are **prefixed with the target name** (`target___tool`), so **strip the prefix from `bedrockAgentCoreToolName`** in the context before dispatching.
- **MCP server on AgentCore Runtime:** a streamable-HTTP container on **`0.0.0.0:8000/mcp`**. Use **stateful MCP** for progress updates or **elicitation** (asking for missing parameters mid-call), and use the official MCP client session for portability.
- **AgentCore Memory with Strands:** a **user preference strategy** (long-term learning), `actorId` = learner, **`sessionId` = one per chat or tab**, and **close the memory session** at the end so buffered messages below `batch_size` are flushed and not lost.
- **AgentCore Evaluations modes:**
  - **`Evaluate` API (on demand):** caller-initiated, results returned directly (useful in CI). Takes OpenTelemetry **`sessionSpans`** + `evaluationReferenceInputs` (for example `expectedResponse` with `Builtin.Correctness`).
  - **Batch job:** runs over **CloudWatch Logs** for offline recurring reports, works for agents running *outside* AgentCore Runtime, and supports **session-level goal success / trajectory (expected tool sequence)** evaluators.
  - **Online:** evaluates live traffic.

### 17.11 Bedrock Agents (Classic)
- *Closed to new customers since July 30, 2026 (the AgentCore harness is the recommended path; see section 6). The exam was written earlier, so these details can still be tested.*
- **Action groups** take an **OpenAPI 3.0.0** schema (not 3.1) with unique operationIds. **`x-requireConfirmation`** on sensitive operations asks the user to confirm. The Lambda handler dispatches on **`apiPath` + `httpMethod`** from the event. Alternatively, use function-details action groups.
- **`InvokeAgent` with `enableTrace = true`** → persist the trace events (orchestration steps, KB and action group choices, failures) for auditors. Present the final answer from `chunk.bytes` separately. **Don't** use reasoningContent or chain-of-thought as the audit trail.

### 17.12 MCP
- When several assistants or frameworks need **the same tool interface**, implement **one MCP server** (for example around OpenSearch vector search) and connect each app through its MCP client.

### 17.13 Prompt caching (Converse)
- Use **`cachePoint`** blocks (`CachePointBlock`) in the Converse `system`, `tools` or `messages` fields. (`cache_control` is Anthropic's native InvokeModel syntax.) Place the checkpoint **after the static prefix**, keep the prefix byte-identical across requests, and meet the **model's minimum token count** per checkpoint. Check the cache usage fields in responses.
- Unlike semantic or response caching, prompt caching **never returns another request's answer**.

### 17.14 Throughput, cost and capacity
- **Token-based throttling with small outputs:** lower **`maxTokens`** to fit the task (on-demand quotas reserve tokens against maxTokens) + prune context. This is the first fix, before more concurrency or cross-region inference.
- **Per-tenant token budgets:** **`CountTokens`** (free and model-accurate) + the output limit → per-tenant **token buckets**.
- **Cross-region inference:** pass the **inference profile ID or ARN as `modelId`**. SCPs must allow **every destination Region** in the profile. **Geographic profile** (for example EU) for residency; **Global** profile only when residency doesn't matter. An **application inference profile** is for cost tagging, not routing.
- **SageMaker LLM endpoints:**
  - Use **LMI (Large Model Inference) containers** with **tensor parallelism** and **rolling batching**.
  - For large artifacts: **`ModelDataSource`** with an S3 prefix and `CompressionType = None` (uncompressed), and raise **`VolumeSizeInGB`**, **`ModelDataDownloadTimeoutInSeconds`** and **`ContainerStartupHealthCheckTimeoutInSeconds`**.
  - **Autoscaling when token counts vary a lot:** scale on a custom **tokens-processed-per-instance** metric with target tracking, not invocations per instance.
  - **Custom container that needs a VPC API:** real-time endpoint with **VPC access** (network isolation would block it) + **scheduled scaling** for predictable daily patterns.
  - **Batch Transform throughput:** **`BatchStrategy = MultiRecord`**, raise **`MaxConcurrentTransforms`**, tune **`MaxPayloadInMB`**.
- **SQS → Lambda** event source mapping is **at-least-once**, so use an **idempotency key** (for example the interaction ID) for downstream writes.

### 17.15 API front ends
- **API Gateway REST API** features: **request validators (JSON Schema)** to reject bad payloads before compute, **usage plans + API keys** for per-tenant or per-partner throttling, **direct AWS service integrations** (for example **EventBridge `PutEvents`** with no Lambda), and **CodeDeploy canary** releases for the Lambda proxy (automatic rollback). HTTP APIs lack request validation and usage plans.
- **Dynamic model or provider switching without client changes:** API Gateway → a **Lambda adapter** that normalizes requests and responses + **AppConfig** for routing rules and failover flags. Don't use Lambda environment variables or stage variables, which need redeploys.
- **Simple synchronous chat microservice (CloudFormation):** HTTP API + Lambda proxy (payload format 2.0) → Converse.

### 17.16 Evaluation: details that were tested ⭐
- **Bring Your Own Inference responses:** evaluate an **external, non-Bedrock model** without calling it. The JSONL includes precomputed `modelResponses`, and the **response source name must equal the `modelIdentifier`** in the dataset. Only **one** precomputed response source per prompt in LLM-as-a-judge jobs.
- **LLM-as-a-judge** (`applicationType = ModelEvaluation`) scores relevance, correctness, helpfulness and coherence **with an explanation per record**, written to S3. (Automatic algorithmic jobs are lexical or task-based.)
- **Human-based evaluation jobs:** comparison rating methods, a configurable **workers-per-prompt** count, results in S3. Combine automatic + human evaluation for both quality scores and expert preferences, including for external RAG sources.
- **Fairness checks:** a built-in **BOLD** dataset (profession, gender, race, religious and political ideology) + **`Builtin.Stereotyping`**, with no human workers needed.
- **Cohort bias between prompt versions:** a **stratified** dataset by cohort → LLM-as-a-judge → **cohort-level CloudWatch metrics**.
- **Choosing inference parameters for consistent JSON:** run Bedrock Evaluations over **low-temperature / narrower-sampling** candidates and pick one that meets your thresholds.
- **More variety in generated text:** raise **temperature** gradually, keep top_p moderate (don't max out both).
- **Pre-promotion validation:** **CloudWatch Synthetics canaries** (the API path: availability and latency) + a **retrieve-and-generate RAG evaluation** when the generation model changes.
- **Rollout:** evaluation jobs → price-performance comparison (CountTokens + CloudWatch) → **canary** the selected variant to a limited cohort.

### 17.17 Governance and compliance
- **SageMaker Model Cards** (`CreateModelCard`): evidence goes in schema-valid content (intended use, risk rating, evaluation observations), **`ModelCardStatus`** tracks approval, **PDF export** is available, and the history is **immutable and versioned**. ⚠️ **Only content edits create a new card version; `ModelCardStatus` changes do not.** Put changed evidence in the card content, not just a status change. Also record an FM's limitations here.
- **Compliance evidence framework:** Model Cards + evaluation reports in S3 + **Glue Data Catalog lineage** + **Bedrock invocation logging**.
- **AWS Audit Manager:** use the **AWS Generative AI Best Practices Framework v2**, with assessments **in each workload account and active Region**. It collects automated plus manual evidence. **It's not a compliance certification.**
- **Well-Architected Tool:** a **review template** with the **Generative AI Lens** + a published **custom lens**, shared with the OU **in the same Region**. Pair it with reusable **CDK constructs** for approved patterns.
- **Traceability:** put source IDs and document versions in **chunk metadata** at ingestion (Glue Data Catalog) + **CloudTrail** for prompt versions (who and when).
- **Private access:** a **`bedrock-runtime` interface VPC endpoint** with private DNS + a **custom endpoint policy** (least privilege on the network path) + **CloudTrail** for request attribution. Add endpoints for Athena, Glue and S3 (gateway endpoint), plus **Lake Formation** for table and column access.
- **On-premises preprocessing with AWS-managed hardware:** **Outposts** + Direct Connect + a Bedrock interface endpoint + an EU geographic inference profile.
- **Workforce access across accounts:** **IAM Identity Center** federation + **team-specific permission sets** listing only the approved model ARNs.

### 17.18 Data processing pipeline
- **Glue Data Quality** (DQDL, which is **case-sensitive**) inside the ETL job, with **row-level outputs** (`EvaluateDataQuality.processRows`) to split passing and failing records into curated and quarantine outputs. Enable CloudWatch metrics. **Flatten nested JSON first.** No custom validation code needed.
- **Mixed ingestion:**
  - Photos and PDFs with tables → **BDA blueprints**
  - Calls → **Transcribe** with **custom vocabulary** (domain terms) + **PII redaction**
  - **Unknown spoken language** → **`IdentifyLanguage`**
  - Reuse an existing Python container → **SageMaker Processing**

### 17.19 Other services that appeared
- **Amazon Q Developer** (an IDE assistant; Q Business is not for coding; **IDE plugin support ends April 30, 2027**, with **Kiro** as the successor, and the console chat is now called the **AWS assistant**): IDE chat with **workspace context**, agentic coding diffs, **Generate tests / Optimize**, security scans, project rules.
- **Amplify Gen 2 AI Kit:** AI **conversation routes** with streaming, persisted history and **owner-based authorization**, plus Amplify UI chat components.
- **CodePipeline:** **automatic rollback on stage failure** for deploy stages (needs a previous successful execution). CodeBuild **report groups** (**up to 5 per build project**; 5,000 per account) publish test results.
- **Amazon Q Business:** for enterprise assistants with IAM Identity Center, connectors that enforce source ACLs, and plugins for actions. (Closed to new customers; AWS Quick is the successor. See section 7.)
