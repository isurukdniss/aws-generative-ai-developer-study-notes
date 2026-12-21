# AIP-C01 Short Notes

A one-sitting revision sheet for the **AWS Certified Generative AI Developer – Professional** exam. It condenses [AIP-C01_Study_Notes.md](AIP-C01_Study_Notes.md); see that file for details and context.

> **Exam:** 75 questions, ~170 min, $300. Read the **Well-Architected Generative AI Lens**.
> ⚠️ **Changed since the exam was written:** Kendra, Q Business and Bedrock Agents (classic) are **closed to new customers**. The exam may still expect them; the current answers are Managed KBs, AWS Quick and AgentCore.

---

## 1. Bedrock basics
- **Endpoints:** `bedrock` (control plane) · `bedrock-runtime` (`Converse`, `ConverseStream`, `InvokeModel`, `InvokeModelWithResponseStream`, `CountTokens`, OpenAI-compatible APIs) · `bedrock-agent` / `bedrock-agent-runtime` (`InvokeAgent`, `Retrieve`, `RetrieveAndGenerate`, `InvokeFlow`) · `bedrock-data-automation(-runtime)` · `bedrock-mantle` (OpenAI/Anthropic-compatible only).
- **Converse:** one format for all chat models. Only `modelId` is required. Common settings go in `inferenceConfig`; model-specific ones in **`additionalModelRequestFields`** (otherwise HTTP 400). **`requestMetadata`** tags requests for invocation logs. IAM permission: `bedrock:InvokeModel`.
- **`modelId` can be:** a model ID, an inference profile, a prompt-version ARN (+ `promptVariables`), a Provisioned Throughput ARN, a custom model deployment ARN, or a prompt router.
- **InvokeModel:** each model's native JSON body. Use it for images, embeddings and specialized models. **`StartAsyncInvoke`** for long jobs.
- **Model access** is on by default (Marketplace subscription on first call; Anthropic FTU form for older Claude models).

## 2. Customization
- **Ladder (cheapest first):** prompt engineering → RAG → distillation → fine-tuning → continued pre-training (legacy).
- **Fine-tuning:** labeled JSONL in S3. **Distillation:** a teacher generates data for a smaller student (Nova and Llama pairs; no Anthropic). **RFT:** reward functions (Lambda or LLM judge).
- **PEFT:** LoRA / QLoRA update a few weights → cheaper, less catastrophic forgetting.
- **Serving custom models:** **Provisioned Throughput**, or **on-demand custom model deployment** (Nova, Llama 3.3 70B).
- **Custom Model Import:** model trained in SageMaker → serverless on Bedrock.
- Sensitive training data → **VPC + PrivateLink**.

## 3. RAG and Knowledge Bases
- **Managed KB** (recommended): AWS runs storage and retrieval; connectors (S3, SharePoint, Confluence, Google Drive, OneDrive…), **document-level ACLs**, agentic retrieval. Use `Retrieve` / `AgenticRetrieveStream` (not RetrieveAndGenerate).
- **Customer-managed KB:** you pick the vector store (OpenSearch Serverless/managed, S3 Vectors, Aurora pgvector, Neptune Analytics, Pinecone, MongoDB Atlas, Redis). No new SaaS connectors after Sept 30, 2026.
- **`Retrieve`** = chunks only (debug retrieval, control generation). **`RetrieveAndGenerate`** = managed RAG with citations. **`GenerateQuery`** = NL → SQL (Redshift).
- **Freshness:** `StartIngestionJob` (incremental) → poll `GetIngestionJob`. Trigger from S3 events or a schedule.
- **Chunking:** default ~300 tokens · fixed-size · none (FAQs; loses page citations) · **hierarchical** (child search, parent context) · **semantic** (FM cost) · **custom Lambda** (`NONE` + `POST_CHUNKING`).
- **Metadata:** `file.ext.metadata.json` sidecar (<10 KB). `includeForEmbedding` only for fields that should affect similarity. S3 tags aren't used.
- **Exact codes ranked low:** `overrideSearchType=HYBRID` + **reranking** (Amazon Rerank 1.0, Cohere Rerank 3.5). Retrieve 20–50, keep 5–8.
- **Query handling:** expansion (synonyms, HyDE) · rewriting follow-ups into standalone queries · **decomposition** (KB setting or Lambda) · Step Functions transformation pipeline (classify → rewrite → route → rerank).
- **Exact figures:** text-to-SQL (`GenerateQuery` or an agent SQL tool), not model recall.
- **Embeddings:** Titan V2 = **1024** (default) / 512 / 256, float or binary. Binary vectors → **OpenSearch only**. Multimodal: Titan Multimodal, Cohere v3, Nova Multimodal.
- **RAG evaluation:** retrieve-only (ContextRelevance, ContextCoverage, single turn) or retrieve-and-generate (correctness, faithfulness, citations; up to 5 turns). Bring your own responses for external RAG.

## 4. Guardrails
- **Policies:** content filters (Hate, Insults, Sexual, Violence, Misconduct, **Prompt Attack**) · denied topics · word filters · **sensitive info** (PII + regex; Block or **Mask**) · **contextual grounding** (grounding + relevance scores) · **Automated Reasoning** (formal logic, detect only).
- **Strength** = lowest confidence that's blocked (Medium blocks Medium + High). **Detect mode** = observe without blocking.
- **Standard tier:** more languages, prompt-leakage detection, needs cross-Region inference. Classic is the default.
- **`ApplyGuardrail`:** check any text without a model. Use it on **tool results and third-party text** (Converse guardrails don't check them).
- **InvokeModel:** wrap user input in **guardContent tags**, or prompt attacks aren't filtered.
- **Enforce org-wide:** IAM condition `bedrock:GuardrailIdentifier` or **Organizations Bedrock policies**.
- Masking doesn't clean **invocation logs or traces**; handle those separately.
- **PII pipeline:** Macie (S3) → Comprehend `DetectPiiEntities` (before the model) → Guardrails mask (output) → S3 Lifecycle expiry. PHI → **Comprehend Medical `DetectPHI`**.

## 5. Prompts and Flows
- **Prompt Management:** versioned prompts with `{{variables}}`, variants (compare up to 3). Use a **version** in production.
- **Flows:** nodes (prompt, KB, Lambda, agent, **condition**, iterator/collector, loop, inline code, S3). Publish a version → invoke an **alias**. Use for business-rule routing maintained visually.
- **Flows vs Step Functions:** Flows for prompt chains; **Step Functions** for retries, parallel work, history, human approval and long waits.
- **Inference parameters:** temperature (randomness), top-p (cumulative probability), top-k (candidates), maxTokens, stop sequences. Change temperature *or* top-p, not both.
- Prompting: zero-shot, few-shot, chain-of-thought. JSON output via a schema in the prompt or **tool use**.

## 6. Data processing
- **Bedrock Data Automation (BDA):** documents, images, video, audio → structured output. **Blueprints** (custom fields) in a **Project**. Async: 500 MB / 3,000 pages; sync: 10 pages / 50 MB. Needs cross-Region inference.
- **Transcribe:** custom vocabulary (terms) vs custom language model (domain context; overrides vocabulary display), PII redaction, `IdentifyLanguage`, toxicity (7 categories).
- **Comprehend:** entities, sentiment, PII, custom classification and entities. **Glue Data Quality** (DQDL, row-level pass/fail). **Data Wrangler** (now in Canvas). **SageMaker Processing** for existing containers.

## 7. Vector stores (cheat sheet)
| Cue | Pick |
|---|---|
| Lowest cost, huge corpus, infrequent queries | **S3 Vectors** (up to 90% cheaper, ~100 ms warm) |
| Spiky traffic, no clusters | **OpenSearch Serverless** |
| Fine-grained tuning (HNSW M / ef, shards) | **OpenSearch managed** |
| SQL joins + vectors | **Aurora PostgreSQL + pgvector** (0.5.0+, Data API) |
| Relationships / GraphRAG | **Neptune Analytics** |
| Data already in DynamoDB | **DynamoDB vector indexes** (on-demand only) |
| Semantic cache, microseconds | **ElastiCache for Valkey / MemoryDB** |
| Existing ACLs (SharePoint) | **Kendra** (classic) / **Managed KB** (current) |

- **OpenSearch shards:** 10–30 GiB (latency-sensitive), 30–50 GiB (write-heavy). Pick the primary shard count before ingestion. Set `size` as well as `k`.
- **Serverless OCUs:** classic collections min 2 + 2; collection groups can go to 0.

## 8. Agents
- **Patterns:** orchestrator–workers · routing · parallelization (sectioning/voting) · prompt chaining · evaluator–optimizer. Planning: CoT, ReAct, Reflexion.
- **AgentCore** (any framework, any model):
  - **Harness** (recommended config-based loop) / **Runtime** (container on `0.0.0.0:8080`, `/invocations` + `/ping`, ARM64).
  - **Memory:** short-term events; long-term strategies (semantic, user preference, summary, episodic).
  - **Gateway:** APIs, Lambda, OpenAPI → **MCP tools** (tool names prefixed `target___tool`).
  - **Identity:** inbound (IAM SigV4 *or* JWT) and outbound (OAuth, API keys).
  - **Policy:** Cedar, deny by default, `ENFORCE` vs `LOG_ONLY`.
  - **Evaluations:** on-demand `Evaluate`, batch over CloudWatch Logs, online.
  - Plus Browser, Code Interpreter, Observability.
- **Bedrock Agents (classic):** action groups (**OpenAPI 3.0.0** or function details, `x-requireConfirmation`), KBs, memory (1–365 days), aliases, `InvokeAgent` with `enableTrace`, supervisor multi-agent.
- **MCP:** JSON-RPC 2.0 over stdio or streamable HTTP; host / client / server; one server shared by many apps.
- **Frameworks:** Strands (tool loop; Python, TS, Rust) · Agent Squad (intent routing) · LangGraph (graphs) · CrewAI (roles).
- **Safeguards:** max iterations, token/cost budget, wall-clock timeout · per-tool least-privilege roles · AgentCore Policy · human approval before irreversible actions · circuit breakers.

## 9. Cost, performance and capacity
- **Caching:** **prompt caching** (static prefix first; `cachePoint`; 5-min TTL, 1 h on recent Claude; never returns another request's answer) · **semantic caching** (Valkey/MemoryDB, similarity threshold) · **CloudFront** edge caching.
- **Service tiers:** Reserved (99.5%, 1/3 months, overflow to Standard) · Priority (`service_tier="priority"`) · Standard (default) · Flex (discount, slower).
- **Provisioned Throughput:** model units; no commitment / 1 / 6 months. No cross-Region inference, no batch.
- **Batch inference:** JSONL in S3, **50% cheaper**.
- **Cross-Region inference:** geographic (residency; SCP must allow every destination Region) vs **global** (~10% cheaper; SCP must allow `aws:RequestedRegion = "unspecified"`). Application inference profiles = cost tagging.
- **Latency-optimized inference** (`performanceConfig.latency="optimized"`, preview): Nova Pro, Claude 3.5 Haiku, Llama 3.1 70B/405B. Plus **ConverseStream**.
- **Intelligent Prompt Routing:** same family (Nova, Llama) + fallback model; English only.
- **Throttling with small outputs:** lower `maxTokens` first. **`CountTokens`** is free → per-tenant token budgets.
- **Choose the smallest, safest, cheapest model that meets requirements.** Compare with Bedrock Evaluations.
- **Coordination:** **cascading** (cheap model first, escalate) · tiered routing · **ensembles** (vote/judge; accuracy at higher cost).
- **Exact-match cache:** hash prompt + model + parameters (`temperature = 0`, TTL) · **pre-compute** predictable answers.
- **Resilience:** circuit breaker (Step Functions + DynamoDB: closed / open / half-open) · degrade: cross-Region profile → smaller model → cached → retrieval-only → friendly error · SageMaker: two Regions + Route 53 failover + S3 CRR.
- **LLM hosting:** bound by GPU memory (weights + KV cache); LMI containers, quantization, warm capacity, scale on concurrency/tokens; inference components scale to zero.

## 10. Monitoring and evaluation
- **CloudWatch `AWS/Bedrock`:** Invocations, InvocationLatency, **TimeToFirstToken** (streaming), token counts, throttles, errors. Alarm on all errors → query **without `ModelId`**.
- **Invocation logging:** enable per Region; CloudWatch and/or S3. Bodies >100 KB and images → **S3 only**.
- **KB metrics:** `AWS/Bedrock/KnowledgeBases` (no latency metric → X-Ray). Ingestion logs vs resource logs.
- **CloudTrail:** who called what (prompt versions). **GuardDuty AI Protection:** anomalous model use. **X-Ray:** traces (SDK in maintenance; use OpenTelemetry).
- **Metrics:** ROUGE (recall, summaries) · BLEU (precision, translation) · BERTScore (semantic).
- **Bedrock evaluations:** automatic (accuracy, robustness, toxicity) · **LLM-as-a-judge** (generator + judge, explanations) · **human** (private team, up to 2 sources) · RAG. **BOLD + `Builtin.Stereotyping`** for fairness. Bring your own responses for non-Bedrock models.
- **Pre-release checks:** CloudWatch Synthetics canaries + RAG evaluation; canary rollouts.
- **QA:** golden datasets · output diffing (consistency) · prompt regression tests in CI → CloudWatch custom metrics · automated quality gates.
- **Troubleshooting:** context overflow → CountTokens, trim history, fewer chunks · `stopReason=max_tokens` → raise `maxTokens` · off-topic retrieval → same embedding model, re-embed, hybrid + rerank · format breaks → JSON Schema + validation.

## 11. App building blocks
- **API Gateway:** REST (usage plans, API keys, validators, WAF, streaming) vs HTTP (cheap, JWT) vs WebSocket (2 h max, 10 min idle). **29 s** integration timeout. Account default 10,000 RPS / 5,000 burst.
- **Lambda:** 30 min max (15 when the exam was written), 1,000 default concurrency, 6 MB sync payload. Async retries twice.
- **Step Functions:** Standard (1 year, exactly-once, history) vs Express (5 min, at-least-once). 256 KiB payload → S3 pointer. Human approval = **`.waitForTaskToken`** + `SendTaskSuccess`.
- **AppConfig:** switch models without redeploying. **EventBridge:** schedules and sync triggers. **SQS:** decoupling (1 MiB, at-least-once → idempotency keys).
- **SageMaker:** real-time / async / batch transform / serverless; deployment guardrails (canary, linear) and shadow tests; LMI containers; scale on tokens per instance; **Clarify** (bias, explainability), **Model Monitor** (drift), **Model Cards**, Model Registry, A2I. Clarify, Model Monitor, A2I, Ground Truth and Role Manager are closed to new customers since July 30, 2026; Ground Truth Plus ended June 30, 2026.

## 12. Security and governance
- **IAM roles** (temporary credentials) for Bedrock, Lambda and agents. **Identity Center** permission sets listing approved model ARNs.
- **Private access:** `bedrock-runtime` interface endpoint (PrivateLink) + endpoint policy. Gateway endpoints only for S3 and DynamoDB.
- **KMS** for encryption · **Macie** for PII in S3 · **WAF** for public chatbots · **Cognito** for app users · **Lake Formation** for table/column/row access.
- **Governance:** Audit Manager (GenAI best-practices framework; evidence, not certification) · Well-Architected GenAI Lens · Model Cards (only content edits create versions) · Config (what changed) vs CloudTrail (who) vs CloudWatch (metrics).
- **Responsible AI:** fairness, explainability, privacy & security, safety, controllability, veracity & robustness, governance, transparency.
- **GenAI Security Scoping Matrix:** 1 consumer app → 2 enterprise app → 3 pre-trained model → 4 fine-tuned → 5 self-trained.
- Prompt injection prevention is the **customer's** responsibility.
- **GenAI gateway:** API Gateway + Lambda in front of all models (auth, routing, Guardrails, per-team token quotas, logging). **Model RBAC:** IAM on model/inference-profile ARNs, ABAC tags, SCPs.
- **Lineage:** Glue Data Catalog + source metadata per chunk + CloudTrail · programmatic Model Cards · **Encryption SDK** (client-side) · **Service Catalog** (approved stacks).
- **Out of scope:** Budgets, CUR, Savings Plans, Greengrass, Redshift, Direct Connect, Transit Gateway, VPN, AWS Batch, Trusted Advisor.

## 13. "If you see X, think Y"
| Cue | Answer |
|---|---|
| Switch models without redeploying | AppConfig |
| Same long prefix every request | Prompt caching |
| Similar repeated questions | Semantic cache |
| Throttled in one Region | Cross-Region inference (check SCPs) |
| Data residency + cross-Region | Geographic inference profile |
| Estimate cost before calling | CountTokens |
| Large offline workload | Batch inference |
| Hallucination vs source | Contextual grounding check |
| Complex rule policies (eligibility) | Automated Reasoning checks |
| Extract fields from IDs, invoices, media | Bedrock Data Automation |
| APIs/Lambda as agent tools | AgentCore Gateway (MCP) |
| Rules on agent tool calls | AgentCore Policy (Cedar) |
| Agent's own OAuth to third parties | AgentCore Identity |
| Who called Bedrock / what was said | CloudTrail / invocation logs |
| Bias, explainability / drift | Clarify / Model Monitor (closed to new customers July 30, 2026) |
| Primary model down, keep answering | Circuit breaker + graceful degradation |
| Cheap model first, escalate if unsure | Model cascading |
| Exact numbers in answers | Text-to-SQL |
| Block deploy on quality drop | Golden dataset + quality gate |
| One controlled entry point to all models | GenAI gateway |
| Low-confidence output to humans | A2I (closed to new customers July 30, 2026) |
| Employee assistant over company data | Q Business (classic) / AWS Quick |
| Long inference beyond 29 s | Streaming, or ALB + ECS |
| "Minimal operational overhead" | Managed / serverless option |
