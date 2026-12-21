# AIP-C01 Flashcards

166 flashcards for the **AWS Certified Generative AI Developer – Professional** exam, built from [the study notes](AIP-C01_Study_Notes.md). Try to answer before you expand each card.

To study them with spaced repetition, import [`AIP-C01_Flashcards.csv`](AIP-C01_Flashcards.csv) into Anki (File → Import; fields: Front, Back, Tags; *Allow HTML* on).

## Topics

- [Bedrock basics](#bedrock-basics) (11)
- [Customization](#customization) (10)
- [RAG and Knowledge Bases](#rag-and-knowledge-bases) (23)
- [Guardrails](#guardrails) (13)
- [Prompts, Flows and data](#prompts-flows-and-data) (12)
- [Vector stores](#vector-stores) (12)
- [Agents](#agents) (18)
- [Cost and performance](#cost-and-performance) (21)
- [Monitoring and evaluation](#monitoring-and-evaluation) (17)
- [App building blocks](#app-building-blocks) (14)
- [Security and governance](#security-and-governance) (15)

---

## Bedrock basics

<details><summary><b>Which Bedrock endpoint serves Converse, InvokeModel and CountTokens?</b></summary>

`bedrock-runtime`.

</details>

<details><summary><b>Which endpoint serves InvokeAgent, Retrieve, RetrieveAndGenerate and InvokeFlow?</b></summary>

`bedrock-agent-runtime`.

</details>

<details><summary><b>What is the only required parameter of the Converse API?</b></summary>

`modelId`. A Prompt Management prompt can supply the messages.

</details>

<details><summary><b>Where do model-specific parameters (e.g. top_k) go in a Converse request?</b></summary>

`additionalModelRequestFields`. Putting them in `inferenceConfig` returns HTTP 400.

</details>

<details><summary><b>How do you tag Converse requests (tenant, experiment) so the tags show up in invocation logs?</b></summary>

`requestMetadata` (up to 16 key-value pairs).

</details>

<details><summary><b>Which IAM action does the Converse API need?</b></summary>

`bedrock:InvokeModel` (ConverseStream needs `bedrock:InvokeModelWithResponseStream`).

</details>

<details><summary><b>How do you call a Prompt Management prompt with variables?</b></summary>

Converse with the prompt-version ARN as `modelId` plus `promptVariables`.

</details>

<details><summary><b>Which API runs long jobs (minutes) asynchronously with output to S3?</b></summary>

`StartAsyncInvoke`.

</details>

<details><summary><b>How do you check that a model supports streaming?</b></summary>

`GetFoundationModel` → `responseStreamingSupported`.

</details>

<details><summary><b>How many images and documents can one Converse message hold?</b></summary>

Up to 20 images and 5 documents. Include a text block whenever documents are present.

</details>

<details><summary><b>Is model access still requested per model?</b></summary>

No. Most serverless models are enabled by default; the first call starts a Marketplace subscription. Older Anthropic models need the FTU form.

</details>

---

## Customization

<details><summary><b>Order the model adaptation options from cheapest to most expensive.</b></summary>

Prompt engineering → RAG → distillation → fine-tuning → continued pre-training.

</details>

<details><summary><b>What data does supervised fine-tuning need?</b></summary>

Labeled JSONL in S3 (prompt/completion, or the Converse message format for chat models).

</details>

<details><summary><b>What is model distillation?</b></summary>

A large teacher model generates responses that fine-tune a smaller student model, giving near-teacher accuracy at student cost.

</details>

<details><summary><b>What does reinforcement fine-tuning (RFT) use instead of labeled pairs?</b></summary>

Reward functions: Lambda graders or model-as-a-judge graders.

</details>

<details><summary><b>What is LoRA?</b></summary>

A PEFT method that trains small low-rank matrices while the base model stays unchanged. QLoRA applies it to a quantized model.

</details>

<details><summary><b>Two ways to serve a custom model in Bedrock?</b></summary>

Provisioned Throughput, or an on-demand custom model deployment (Nova and Llama 3.3 70B based models).

</details>

<details><summary><b>How do you serve a model trained in SageMaker serverlessly on Bedrock?</b></summary>

Bedrock Custom Model Import.

</details>

<details><summary><b>How do you protect sensitive fine-tuning data in transit?</b></summary>

Run the job in a VPC with PrivateLink.

</details>

<details><summary><b>Bedrock model lifecycle states and the usual Legacy notice?</b></summary>

Active → Legacy → End-of-Life. Legacy usually lasts 6 months (some models 45 days); find callers with the `LegacyModelInvocations` metric.

</details>

<details><summary><b>Automate deploying a fine-tuned model once it's approved?</b></summary>

SageMaker Model Registry approval status change → EventBridge → SageMaker Pipelines or CodePipeline deploys it, with deployment guardrails and auto-rollback.

</details>

---

## RAG and Knowledge Bases

<details><summary><b>Managed KB vs customer-managed KB?</b></summary>

Managed: AWS runs storage, indexing and retrieval, with connectors and document-level ACLs. Customer-managed: you pick and run the vector store and control parsing and chunking.

</details>

<details><summary><b>Retrieve vs RetrieveAndGenerate?</b></summary>

Retrieve returns chunks only (debugging, custom generation). RetrieveAndGenerate runs managed RAG with citations.

</details>

<details><summary><b>Which API turns natural language into SQL for a structured KB?</b></summary>

`GenerateQuery` (Redshift structured data store).

</details>

<details><summary><b>How do you refresh a KB after source changes?</b></summary>

`StartIngestionJob` (incremental sync), then poll `GetIngestionJob` until COMPLETE.

</details>

<details><summary><b>What is Bedrock's default chunk size?</b></summary>

About 300 tokens.

</details>

<details><summary><b>How does hierarchical chunking work?</b></summary>

Searches small child chunks, then returns their larger parent chunks for context.

</details>

<details><summary><b>What is the downside of semantic chunking?</b></summary>

It uses a foundation model at ingestion, so it costs more.

</details>

<details><summary><b>How do you plug in your own chunking logic?</b></summary>

`chunkingStrategy = NONE` plus a Lambda custom transformation at `POST_CHUNKING`, with an intermediate S3 bucket.

</details>

<details><summary><b>What happens to page-number citations with no chunking?</b></summary>

They're lost.

</details>

<details><summary><b>How must a metadata sidecar file be named?</b></summary>

`<fileName>.<ext>.metadata.json`, e.g. `report.pdf.metadata.json` (under 10 KB).

</details>

<details><summary><b>What does `includeForEmbedding` do?</b></summary>

Adds a metadata field to the embedded text so it affects similarity. Other fields stay filter-only.

</details>

<details><summary><b>Are S3 object tags used for KB metadata filtering?</b></summary>

No. Only sidecar metadata files.

</details>

<details><summary><b>Exact product codes rank too low in results. Fix?</b></summary>

`overrideSearchType = HYBRID` plus reranking (`rerankingConfiguration`).

</details>

<details><summary><b>Which reranker models does Bedrock offer?</b></summary>

Amazon Rerank 1.0 and Cohere Rerank 3.5 (only Cohere in us-east-1).

</details>

<details><summary><b>Titan Text Embeddings V2 dimensions?</b></summary>

1024 (default), 512 or 256. Float or binary.

</details>

<details><summary><b>Where can binary embeddings be stored for a KB?</b></summary>

Only OpenSearch (Serverless or managed).

</details>

<details><summary><b>Retrieve-only RAG evaluation metrics?</b></summary>

Context relevance and context coverage (coverage needs reference responses). Single turn only.

</details>

<details><summary><b>Retrieve-and-generate evaluation: max turns and key metrics?</b></summary>

Up to 5 turns. Correctness, completeness, faithfulness, citation precision and coverage.

</details>

<details><summary><b>How do you evaluate an external (non-Bedrock) RAG system?</b></summary>

Bring your own inference responses in the dataset. Bedrock skips the invoke step.

</details>

<details><summary><b>What is query expansion?</b></summary>

Adding synonyms, related terms or a hypothetical answer (HyDE) to the query with a small model before retrieval, to raise recall.

</details>

<details><summary><b>Multi-part questions retrieve poorly. Fix?</b></summary>

Query decomposition: the KB `RetrieveAndGenerate` query decomposition setting (or a Lambda) splits the question into sub-queries and combines the results.

</details>

<details><summary><b>Answers must contain exact figures (balances, counts). Pattern?</b></summary>

Text-to-SQL: the model generates SQL (KB structured data store / `GenerateQuery`, or an agent tool on Athena/Aurora) and the app returns real query results. Read-only role, allowed tables, row limit.

</details>

<details><summary><b>Metadata to add for freshness and source attribution?</b></summary>

Timestamps (last updated, effective date), author and source URI, and domain tags such as `tenant_id`, in the `.metadata.json` sidecar files.

</details>

---

## Guardrails

<details><summary><b>Name the six guardrail policy types.</b></summary>

Content filters, denied topics, word filters, sensitive information filters, contextual grounding checks, Automated Reasoning checks.

</details>

<details><summary><b>Content filter categories?</b></summary>

Hate, Insults, Sexual, Violence, Misconduct, Prompt Attack.

</details>

<details><summary><b>Filter strength Medium blocks which confidence levels?</b></summary>

Medium and High (strength = the lowest confidence that's blocked).

</details>

<details><summary><b>Which action only reports findings without blocking?</b></summary>

Detect mode (`NONE`).

</details>

<details><summary><b>Which guardrail action replaces PII with tags like {NAME}?</b></summary>

Mask (sensitive information filters only).

</details>

<details><summary><b>What does the contextual grounding check score?</b></summary>

Grounding (response vs source) and relevance (response vs query) against your thresholds.

</details>

<details><summary><b>What do Automated Reasoning checks do?</b></summary>

Validate responses against rules with formal logic. Detect only, no streaming, English (US).

</details>

<details><summary><b>Which tier is needed for prompt-leakage detection?</b></summary>

Standard tier (which requires cross-Region inference).

</details>

<details><summary><b>How do you check text with a guardrail without calling a model?</b></summary>

`ApplyGuardrail` (source INPUT or OUTPUT).

</details>

<details><summary><b>Does a Converse guardrail check tool results?</b></summary>

No. Run `ApplyGuardrail` on tool and partner text before feeding it back.

</details>

<details><summary><b>What's required for the prompt-attack filter on InvokeModel?</b></summary>

Wrap user input in guardContent tags.

</details>

<details><summary><b>How do you force every caller to use an approved guardrail?</b></summary>

IAM condition key `bedrock:GuardrailIdentifier`, or Organizations Bedrock policies.

</details>

<details><summary><b>Does guardrail masking clean invocation logs?</b></summary>

No. Logs and traces can still contain the original PII.

</details>

---

## Prompts, Flows and data

<details><summary><b>Prompt Management variable syntax?</b></summary>

`{{variable}}`.

</details>

<details><summary><b>What should production use: a prompt draft or a version?</b></summary>

A version (an immutable snapshot).

</details>

<details><summary><b>How do you deploy a Bedrock Flow?</b></summary>

Publish a version and invoke an alias.

</details>

<details><summary><b>Which Flow node routes on business rules?</b></summary>

The Condition node.

</details>

<details><summary><b>Flows or Step Functions for human approval, retries and long waits?</b></summary>

Step Functions.

</details>

<details><summary><b>Temperature vs top-p?</b></summary>

Temperature controls randomness; top-p samples from the smallest token set reaching cumulative probability P. Tune one, not both.

</details>

<details><summary><b>What does Bedrock Data Automation produce?</b></summary>

Structured output from documents, images, video and audio, using standard output or custom Blueprints in a Project.

</details>

<details><summary><b>BDA async document limits?</b></summary>

500 MB and 3,000 pages (sync: 10 pages, 50 MB).

</details>

<details><summary><b>Transcribe: custom vocabulary vs custom language model?</b></summary>

Vocabulary fixes specific terms; a CLM learns domain context. Vocabulary display forms are ignored when a CLM is active.

</details>

<details><summary><b>How do you transcribe audio in an unknown language?</b></summary>

Transcribe `IdentifyLanguage`.

</details>

<details><summary><b>Which Comprehend Medical API finds only PHI?</b></summary>

`DetectPHI`.

</details>

<details><summary><b>How do you split good and bad records in a Glue ETL job?</b></summary>

Glue Data Quality (DQDL) with row-level outputs.

</details>

---

## Vector stores

<details><summary><b>Cheapest vector store for a huge, rarely queried corpus?</b></summary>

S3 Vectors (up to 90% cheaper).

</details>

<details><summary><b>Vector store for spiky traffic with no clusters to manage?</b></summary>

OpenSearch Serverless.

</details>

<details><summary><b>Vector store when you need SQL joins and transactions with vectors?</b></summary>

Aurora PostgreSQL + pgvector (0.5.0+ and the Data API for KBs).

</details>

<details><summary><b>Vector store for graph relationships (GraphRAG)?</b></summary>

Neptune Analytics.

</details>

<details><summary><b>Chat history and app data are already in DynamoDB. Vector store?</b></summary>

DynamoDB vector indexes (on-demand mode only).

</details>

<details><summary><b>Store for a microsecond semantic cache?</b></summary>

ElastiCache for Valkey or MemoryDB.

</details>

<details><summary><b>OpenSearch shard size for latency-sensitive search vs write-heavy?</b></summary>

10–30 GiB vs 30–50 GiB.

</details>

<details><summary><b>When must you choose OpenSearch's primary shard count?</b></summary>

Before ingestion; changing it needs a reindex.

</details>

<details><summary><b>HNSW parameters and their effect?</b></summary>

M (edges; recall vs memory), ef_construction (graph quality vs indexing speed), ef_search (recall vs query speed).

</details>

<details><summary><b>Can OpenSearch Serverless scale to zero?</b></summary>

Collection groups can (minimum 0 OCUs). Classic collections need 2 indexing + 2 search OCUs.

</details>

<details><summary><b>S3 Vectors batch size per put?</b></summary>

Up to 500 vectors.

</details>

<details><summary><b>Is Kendra still the answer for 'respect existing ACLs'?</b></summary>

It's the classic answer, but Kendra closed to new customers in July 2026. Current: a Managed KB with document-level permissions.

</details>

---

## Agents

<details><summary><b>Five multi-agent patterns?</b></summary>

Orchestrator–workers, routing, parallelization (sectioning/voting), prompt chaining, evaluator–optimizer.

</details>

<details><summary><b>What is ReAct?</b></summary>

Reason + Act: think, call a tool, observe, replan.

</details>

<details><summary><b>AgentCore Runtime container contract?</b></summary>

Listen on `0.0.0.0:8080` with `POST /invocations` and `GET /ping`. ARM64 by default.

</details>

<details><summary><b>What does AgentCore Gateway do?</b></summary>

Turns APIs, Lambda and OpenAPI/Smithy definitions into MCP tools, with semantic tool selection.

</details>

<details><summary><b>Gateway tool names arrive with what prefix?</b></summary>

The target name (`target___tool`). Strip it before dispatching.

</details>

<details><summary><b>AgentCore Identity: inbound vs outbound auth?</b></summary>

Inbound: IAM SigV4 or a JWT (not both). Outbound: OAuth tokens or API keys.

</details>

<details><summary><b>AgentCore Policy language and default?</b></summary>

Cedar, deny by default. Modes: `ENFORCE` or `LOG_ONLY`.

</details>

<details><summary><b>AgentCore Memory long-term strategies?</b></summary>

Semantic, user preference, summary, episodic.

</details>

<details><summary><b>Three AgentCore Evaluations modes?</b></summary>

On-demand `Evaluate` API, batch jobs over CloudWatch Logs, online evaluation of live traffic.

</details>

<details><summary><b>Recommended way to build new agents now that Agents Classic is closed?</b></summary>

The AgentCore harness (or code-defined agents on AgentCore Runtime).

</details>

<details><summary><b>Which OpenAPI version do Bedrock Agents action groups need?</b></summary>

OpenAPI 3.0.0 (not 3.1).

</details>

<details><summary><b>How does a Bedrock Agent ask the user to confirm a sensitive action?</b></summary>

`x-requireConfirmation` on the operation.

</details>

<details><summary><b>How do you produce an audit trail of an agent's steps?</b></summary>

`InvokeAgent` with `enableTrace = true`, and persist the trace events.

</details>

<details><summary><b>How long can Bedrock Agents keep session summaries?</b></summary>

1–365 days (default 30).

</details>

<details><summary><b>MCP transport and message format?</b></summary>

JSON-RPC 2.0 over stdio (local) or streamable HTTP (remote).

</details>

<details><summary><b>Strands vs Agent Squad?</b></summary>

Strands: a single agent's tool loop. Agent Squad: intent classification and routing to agents.

</details>

<details><summary><b>Three stopping conditions for an agent loop?</b></summary>

A maximum number of iterations, a token/cost budget per task, and a wall-clock timeout; plus stop as soon as a goal check passes.

</details>

<details><summary><b>Limit what an agent's tools can do?</b></summary>

A least-privilege IAM role per tool, permissions boundaries, AgentCore Policy (Cedar), Guardrails on tool input/output, and human approval (`.waitForTaskToken`) before irreversible actions.

</details>

---

## Cost and performance

<details><summary><b>Prompt caching: where does dynamic content go?</b></summary>

At the end, after the static cached prefix.

</details>

<details><summary><b>Prompt cache TTL?</b></summary>

5 minutes for most models, reset on each hit; recent Claude models also offer 1 hour.

</details>

<details><summary><b>Converse field for a prompt cache checkpoint?</b></summary>

A `cachePoint` block in `system`, `tools` or `messages`.

</details>

<details><summary><b>Prompt caching vs semantic caching?</b></summary>

Prompt caching reuses a prefix but always generates a fresh answer. Semantic caching returns a stored answer for a similar question.

</details>

<details><summary><b>Name the four service tiers.</b></summary>

Reserved (99.5% target, 1/3 months), Priority, Standard (default), Flex (discounted, slower).

</details>

<details><summary><b>Provisioned Throughput commitment options?</b></summary>

None, 1 month or 6 months.

</details>

<details><summary><b>Does Provisioned Throughput work with cross-Region inference or batch?</b></summary>

No to both.

</details>

<details><summary><b>How much cheaper is batch inference?</b></summary>

50% below on-demand.

</details>

<details><summary><b>Geographic vs global cross-Region inference?</b></summary>

Geographic keeps data in a geography (residency). Global uses any commercial Region and is ~10% cheaper.

</details>

<details><summary><b>SCP needed for global cross-Region inference?</b></summary>

Allow `aws:RequestedRegion = "unspecified"`.

</details>

<details><summary><b>SCP needed for a geographic inference profile?</b></summary>

Allow every destination Region in the profile.

</details>

<details><summary><b>How do you turn on latency-optimized inference?</b></summary>

`performanceConfig = {latency: "optimized"}` (preview; Nova Pro, Claude 3.5 Haiku, Llama 3.1 70B/405B).

</details>

<details><summary><b>What does Intelligent Prompt Routing do?</b></summary>

Routes between models in one family (Nova, Llama) by predicted quality difference, with a fallback model.

</details>

<details><summary><b>Token throttling with small outputs. First fix?</b></summary>

Lower `maxTokens` (quotas reserve against it) and prune context.

</details>

<details><summary><b>Is CountTokens free?</b></summary>

Yes, and the count matches what you'd be billed.

</details>

<details><summary><b>What is model cascading?</b></summary>

A cheap model answers first; escalate to a larger model only when confidence is low, a validator fails, or the query is complex.

</details>

<details><summary><b>Ensemble vs cascading?</b></summary>

Ensemble: several models answer and you combine them (vote or judge) for accuracy, at higher cost. Cascading: escalate only when needed, to save cost.

</details>

<details><summary><b>Exact-match (deterministic) caching: key and condition?</b></summary>

Hash the normalized prompt + model ID + parameters and look it up in DynamoDB/ElastiCache. Only safe with repeatable output (`temperature = 0`) and a TTL.

</details>

<details><summary><b>Circuit breaker for a model in Step Functions?</b></summary>

Health state in DynamoDB; a Choice state skips to the fallback when the circuit is open; repeated Catch hits open it; after a cool-down it goes half-open to test.

</details>

<details><summary><b>Graceful degradation order when the primary model fails?</b></summary>

Cross-Region inference profile → smaller model or another provider → cached answer → retrieval-only answer → friendly error. Switch with an AppConfig flag.

</details>

<details><summary><b>Why scale LLM endpoints on concurrency or tokens instead of CPU?</b></summary>

LLMs are bound by GPU memory (weights + KV cache) and token throughput, so CPU doesn't reflect load. Keep warm capacity: large models take minutes to load.

</details>

---

## Monitoring and evaluation

<details><summary><b>CloudWatch metric for first-token latency?</b></summary>

`TimeToFirstToken` (streaming APIs only).

</details>

<details><summary><b>How do you alarm on all Bedrock errors, including ones before a model was identified?</b></summary>

Query the metrics without the `ModelId` dimension.

</details>

<details><summary><b>Where do invocation log bodies over 100 KB go?</b></summary>

Only to S3.

</details>

<details><summary><b>Must invocation logging be enabled per Region?</b></summary>

Yes.

</details>

<details><summary><b>KB metrics namespace? Is there a latency metric?</b></summary>

`AWS/Bedrock/KnowledgeBases`; no latency metric, so use X-Ray traces.

</details>

<details><summary><b>ROUGE vs BLEU vs BERTScore?</b></summary>

ROUGE = recall (summaries). BLEU = precision (translation). BERTScore = semantic similarity.

</details>

<details><summary><b>Bedrock automatic evaluation metrics?</b></summary>

Accuracy, robustness, toxicity.

</details>

<details><summary><b>LLM-as-a-judge needs which two models?</b></summary>

A generator model and an evaluator (judge) model.

</details>

<details><summary><b>Human evaluation limits?</b></summary>

Private work team (up to 50 workers), up to 2 inference sources per job.

</details>

<details><summary><b>How do you check fairness without human workers?</b></summary>

The BOLD dataset with `Builtin.Stereotyping`.

</details>

<details><summary><b>Who called Bedrock vs what was said?</b></summary>

CloudTrail vs model invocation logs.

</details>

<details><summary><b>Managed detection of anomalous model use?</b></summary>

GuardDuty AI Protection.

</details>

<details><summary><b>What's replacing the X-Ray SDK?</b></summary>

OpenTelemetry (ADOT). The X-Ray SDK/daemon has been in maintenance mode since Feb 2026.

</details>

<details><summary><b>What is a golden dataset for?</b></summary>

Curated prompts with approved answers, re-run on every prompt or model change to catch hallucinations and regressions.

</details>

<details><summary><b>Response stops mid-sentence and `stopReason` is `max_tokens`. Fix?</b></summary>

Truncation: raise `maxTokens`, ask for shorter output, or continue in a follow-up call.

</details>

<details><summary><b>What is an automated quality gate?</b></summary>

A CI/CD step that blocks deployment when evaluation scores, hallucination rate or latency miss thresholds.

</details>

<details><summary><b>Check production user flows continuously with scripted conversations?</b></summary>

CloudWatch Synthetics canaries.

</details>

---

## App building blocks

<details><summary><b>Switch models without a redeploy?</b></summary>

AWS AppConfig.

</details>

<details><summary><b>API Gateway REST integration timeout?</b></summary>

29 seconds (HTTP APIs: 30 s).

</details>

<details><summary><b>REST API vs HTTP API?</b></summary>

REST: usage plans, API keys, validators, WAF, caching. HTTP: simpler and cheaper, JWT auth.

</details>

<details><summary><b>WebSocket API connection limits?</b></summary>

2 hours max connection, 10 minutes idle.

</details>

<details><summary><b>API Gateway default account throttle?</b></summary>

10,000 RPS with a 5,000 burst per Region.

</details>

<details><summary><b>Lambda max duration and default concurrency?</b></summary>

30 minutes now (15 when the exam was written) and 1,000 per Region.

</details>

<details><summary><b>Step Functions Standard vs Express?</b></summary>

Standard: up to 1 year, exactly-once, history. Express: up to 5 minutes, at-least-once.

</details>

<details><summary><b>Step Functions payload limit and workaround?</b></summary>

256 KiB; store data in S3 and pass a pointer.

</details>

<details><summary><b>Step Functions human approval pattern?</b></summary>

A `.waitForTaskToken` callback task, then `SendTaskSuccess`/`SendTaskFailure`.

</details>

<details><summary><b>SQS → Lambda delivery guarantee?</b></summary>

At-least-once; use idempotency keys.

</details>

<details><summary><b>SageMaker safe rollout options?</b></summary>

Deployment guardrails (all-at-once, canary, linear, auto-rollback) and shadow tests.

</details>

<details><summary><b>Autoscale a SageMaker LLM endpoint when token counts vary?</b></summary>

Target tracking on a custom tokens-per-instance metric.

</details>

<details><summary><b>SageMaker Clarify vs Model Monitor?</b></summary>

Clarify: bias and explainability. Model Monitor: drift in data, model quality, bias and attribution. Both closed to new customers since July 30, 2026.

</details>

<details><summary><b>Human review of low-confidence predictions?</b></summary>

Amazon A2I (closed to new customers since July 30, 2026).

</details>

---

## Security and governance

<details><summary><b>Private access to Bedrock from a VPC?</b></summary>

A `bedrock-runtime` interface VPC endpoint (PrivateLink) with an endpoint policy.

</details>

<details><summary><b>Which services have gateway endpoints?</b></summary>

Only S3 and DynamoDB (free).

</details>

<details><summary><b>Service that finds PII in S3?</b></summary>

Amazon Macie.

</details>

<details><summary><b>Config vs CloudTrail vs CloudWatch?</b></summary>

Config: what changed. CloudTrail: who called what. CloudWatch: metrics, logs, alarms.

</details>

<details><summary><b>Control Tower control types?</b></summary>

Preventive (SCPs), detective (Config rules), proactive (CloudFormation hooks).

</details>

<details><summary><b>Is Audit Manager a compliance certification?</b></summary>

No. It collects evidence (e.g. the GenAI Best Practices Framework).

</details>

<details><summary><b>Does changing ModelCardStatus create a new Model Card version?</b></summary>

No. Only content edits do.

</details>

<details><summary><b>GenAI Security Scoping Matrix scopes 1–5?</b></summary>

Consumer app, enterprise app, pre-trained model, fine-tuned model, self-trained model.

</details>

<details><summary><b>Who is responsible for preventing prompt injection?</b></summary>

The customer (shared responsibility model).

</details>

<details><summary><b>Eight responsible AI dimensions?</b></summary>

Fairness, explainability, privacy & security, safety, controllability, veracity & robustness, governance, transparency.

</details>

<details><summary><b>Give a workforce access only to approved models across accounts?</b></summary>

IAM Identity Center permission sets listing the approved model ARNs.

</details>

<details><summary><b>What is a GenAI gateway?</b></summary>

A central layer (API Gateway + Lambda) in front of all models: auth, routing, Guardrails, token counting and quotas per team, logging. Teams never call models directly.

</details>

<details><summary><b>Track which data sources fed a GenAI app, for compliance?</b></summary>

Register them in the Glue Data Catalog (lineage), store source metadata with each chunk for citations, and audit changes with CloudTrail.

</details>

<details><summary><b>Encrypt prompts or documents client-side before storing them?</b></summary>

AWS Encryption SDK (envelope encryption with KMS keys).

</details>

<details><summary><b>Let teams self-serve only approved GenAI stacks?</b></summary>

AWS Service Catalog products (pre-approved CloudFormation templates).

</details>
