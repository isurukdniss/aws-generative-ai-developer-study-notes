# AIP-C01 Exam Guide Coverage Map

This file maps every task in the official **AWS Certified Generative AI Developer – Professional (AIP-C01) exam guide** to the notes in this repo, and fills in the topics the notes covered thinly or not at all (checked December 2026).

**Key:** ✅ covered well · ⚠️ partly covered: see the gap notes in [section 7](#7-gap-fillers) · 📎 = where to read

---

## Contents

1. [Exam facts from the guide](#1-exam-facts-from-the-guide)
2. [Domain 1: FM Integration, Data Management and Compliance (31%)](#2-domain-1-fm-integration-data-management-and-compliance-31)
3. [Domain 2: Implementation and Integration (26%)](#3-domain-2-implementation-and-integration-26)
4. [Domain 3: AI Safety, Security and Governance (20%)](#4-domain-3-ai-safety-security-and-governance-20)
5. [Domain 4: Operational Efficiency and Optimization (12%)](#5-domain-4-operational-efficiency-and-optimization-12)
6. [Domain 5: Testing, Validation and Troubleshooting (11%)](#6-domain-5-testing-validation-and-troubleshooting-11)
7. [Gap fillers](#7-gap-fillers)
8. [In-scope services the notes barely mention](#8-in-scope-services-the-notes-barely-mention)
9. [Out-of-scope services that appear in the notes](#9-out-of-scope-services-that-appear-in-the-notes)
10. [Study plan by weight](#10-study-plan-by-weight)

File shorthand: **SN** = [Study Notes](AIP-C01_Study_Notes.md), **AD** = [Architecture Diagrams](AIP-C01_Architecture_Diagrams.md), **λ** = [Lambda](AWS_Lambda_Notes.md), **APIGW** = [API Gateway](AWS_API_Gateway_Notes.md), **SFN** = [Step Functions](AWS_Step_Functions_Notes.md), **OBS** = [GenAI Observability](AWS_GenAI_Observability_Notes.md).

---

## 1. Exam facts from the guide

| Item | Value |
|---|---|
| Scored questions | **65** |
| Unscored questions | **10** (not identified; 75 in total) |
| Question types | **Multiple choice** (1 correct of 4) and **multiple response** (2+ correct of 5+; all must be right for credit) |
| Guessing | No penalty, and unanswered questions count as wrong, so **answer everything** |
| Score | Scaled **100–1,000**, pass mark **750** |
| Scoring model | **Compensatory**: you only need to pass overall, not each domain |
| Out of scope for the candidate | Model development and training, advanced ML techniques, data and feature engineering |
| Service names | The exam uses short names (e.g. "Amazon SNS"); the in-exam Help lists the full names |

| Domain | Weight | ≈ Scored questions |
|---|---|---|
| 1. FM Integration, Data Management and Compliance | **31%** | ~20 |
| 2. Implementation and Integration | **26%** | ~17 |
| 3. AI Safety, Security and Governance | **20%** | ~13 |
| 4. Operational Efficiency and Optimization | **12%** | ~8 |
| 5. Testing, Validation and Troubleshooting | **11%** | ~7 |

---

## 2. Domain 1: FM Integration, Data Management and Compliance (31%)

| Task / skill | Status | 📎 |
|---|---|---|
| **1.1** Design GenAI solutions: architecture, PoC on Bedrock, standard components (Well-Architected **GenAI Lens**) | ✅ | SN §1 (Well-Architected GenAI Lens), §14, AD |
| **1.2.1** Choose FMs (benchmarks, capabilities, limits) | ✅ | SN §8 Foundation model selection, §11 evaluations |
| **1.2.2** Switch models/providers without code changes (**Lambda, API Gateway, AppConfig**) | ✅ | SN §14, AD #7 |
| **1.2.3** Resilience: **Step Functions circuit breaker**, cross-Region inference, cross-Region deployment, **graceful degradation** | ⚠️ | SN §8 Resilience, cross-Region inference; SFN §13; gap [7.1](#71-resilience-circuit-breakers-and-graceful-degradation) |
| **1.2.4** Customization lifecycle: SageMaker deploy, **LoRA/adapters**, **Model Registry**, automated pipelines, **rollback**, **retire/replace** models | ⚠️ | SN §1 customization, §9; gap [7.2](#72-fm-customization-lifecycle) |
| **1.3.1** Data validation: **Glue Data Quality**, Data Wrangler, Lambda, CloudWatch metrics | ✅ | SN §4 |
| **1.3.2** Multimodal processing: Bedrock multimodal, SageMaker Processing, Transcribe | ✅ | SN §4 (BDA, Transcribe), §9 |
| **1.3.3** Input formatting: Bedrock JSON, SageMaker payloads, conversation format | ✅ | SN §1 Converse API, §17.1 |
| **1.3.4** Improve input quality: Bedrock reformatting, **Comprehend entities**, Lambda normalization | ✅ | SN §4 Comprehend |
| **1.4.1** Vector architectures: KB hierarchical, **OpenSearch Neural plugin**, RDS + S3, DynamoDB metadata | ✅ | SN §5 |
| **1.4.2** Metadata frameworks: **S3 object metadata** (timestamps), authorship attributes, domain tags | ⚠️ | SN §2 KB metadata filtering; gap [7.3](#73-metadata-frameworks-for-retrieval) |
| **1.4.3** High-performance vector DBs: **OpenSearch sharding**, multi-index, hierarchical indexing | ✅ | SN §5 OpenSearch, §17.5 |
| **1.4.4** Connectors to document systems and wikis | ✅ | SN §2 KB data sources, §7 |
| **1.4.5** Keep vector stores current: incremental updates, **change detection**, sync workflows, scheduled refresh | ✅ | SN §5 Keeping vector stores fresh; AD #2 |
| **1.5.1** Chunking: Bedrock chunking, Lambda fixed-size, custom hierarchical | ✅ | SN §2 Chunking strategies |
| **1.5.2** Embeddings: **Titan** dimensions and domain fit, **batch-generate embeddings with Lambda** | ✅ | SN §2 Embeddings, §17.5 |
| **1.5.3** Vector search: OpenSearch, **Aurora pgvector**, KB managed store | ✅ | SN §5, §14 |
| **1.5.4** Hybrid search, **rerankers** | ✅ | SN §2 Retrieval optimization |
| **1.5.5** Query handling: **query expansion**, query decomposition (Lambda), **query transformation (Step Functions)** | ⚠️ | SN §2; gap [7.4](#74-query-expansion-decomposition-and-transformation) |
| **1.5.6** Consistent access: function calling for vector search, **MCP clients**, standard retrieval APIs | ✅ | SN §6 MCP |
| **1.6.1** Instruction frameworks: Prompt Management roles, Guardrails, templates | ✅ | SN §3 |
| **1.6.2** Interactive systems: Step Functions clarification, **Comprehend intent**, DynamoDB history | ✅ | SN §3, §5 DynamoDB, §6 Memory |
| **1.6.3** Prompt governance: parameterized templates, **approval workflows**, S3 repos, CloudTrail, CloudWatch Logs | ✅ | SN §3 Prompt Management, §17.8 |
| **1.6.4** Prompt QA: Lambda output checks, Step Functions edge cases, **CloudWatch prompt regression** | ⚠️ | SN §11; gap [7.10](#710-genai-failure-modes-and-qa-techniques) |
| **1.6.5** Iterative prompt refinement: structured input, output format, **chain-of-thought**, feedback loops | ✅ | SN §3 |
| **1.6.6** Complex prompt systems: **Prompt Flows**, conditional branching, pre/post-processing | ✅ | SN §3 Bedrock Flows |

---

## 3. Domain 2: Implementation and Integration (26%)

| Task / skill | Status | 📎 |
|---|---|---|
| **2.1.1** Agents with memory and state: **Strands, AWS Agent Squad**, MCP | ✅ | SN §6 |
| **2.1.2** Structured reasoning: Step Functions **ReAct** and CoT | ✅ | SN §6, SFN §13 |
| **2.1.3** Safeguarded workflows: **stopping conditions**, Lambda timeouts, IAM boundaries, circuit breakers | ⚠️ | SFN §8, λ §2; gap [7.5](#75-safeguarded-agent-workflows) |
| **2.1.4** Model coordination: specialized FMs, **ensembles**, selection frameworks | ⚠️ | SN §8 routing; gap [7.6](#76-model-ensembles-cascading-and-routing) |
| **2.1.5** Human collaboration: Step Functions approval, API Gateway feedback | ✅ | SN §6 Human-in-the-loop, AD #5 |
| **2.1.6** Tool integrations: Strands custom behaviors, standard function definitions, Lambda validation | ✅ | SN §6 |
| **2.1.7** MCP servers: **stateless on Lambda**, complex on **ECS**, MCP client libraries | ✅ | SN §6 MCP, §17.12; λ §12 |
| **2.2.1** Deployment: Lambda on-demand, **Provisioned Throughput**, SageMaker endpoints (hybrid) | ✅ | SN §8, §9 |
| **2.2.2** LLM-specific deployment: containers for memory/GPU/token capacity, **model loading strategies** | ⚠️ | SN §8 SageMaker FM performance; gap [7.7](#77-llm-specific-deployment-on-sagemaker) |
| **2.2.3** Smaller models, **API-based model cascading** | ⚠️ | gap [7.6](#76-model-ensembles-cascading-and-routing) |
| **2.3.1–2.3.2** Enterprise integration: legacy APIs, event-driven (**EventBridge**), webhooks (Lambda), API Gateway microservices | ✅ | SN §1 Enterprise integration, §14; λ, APIGW |
| **2.3.3** Secure access: **identity federation**, RBAC for models and data, least privilege | ⚠️ | SN §12; gap [7.8](#78-identity-federation-and-genai-gateways) |
| **2.3.4** Cross-environment / data residency: **Outposts**, **Wavelength**, hybrid routing | ✅ | SN §12–13 |
| **2.3.5** CI/CD (**CodePipeline, CodeBuild**) and **GenAI gateway** architectures | ⚠️ | SN §13; gap [7.8](#78-identity-federation-and-genai-gateways) |
| **2.4.1** Sync calls from any compute, **SQS async**, API Gateway request validation | ✅ | SN §17.1, APIGW §7 |
| **2.4.2** Real-time: streaming APIs, **WebSockets / SSE**, chunked transfer | ✅ | SN §17.2, APIGW §5, AD #4 |
| **2.4.3** Resilience: SDK **exponential backoff**, API Gateway rate limiting, fallbacks, **X-Ray** | ✅ | SN §8 Resilience, APIGW §8, OBS §8 |
| **2.4.4** Model routing: static config, Step Functions content-based, metric-based, API Gateway transformations | ✅ | SN §8 Model selection and routing, SFN §13 |
| **2.5.1** FM API interfaces: streaming, **token limit management**, timeout retries | ✅ | APIGW §2/§5, λ §2 |
| **2.5.2** Accessible interfaces: **Amplify**, **OpenAPI**, Prompt Flows | ✅ | SN §6 OpenAPI, §14 front end |
| **2.5.3** Business enhancements: **CRM via Lambda**, Step Functions document processing, **Bedrock Data Automation** | ✅ | SN §4 BDA, SFN §13 |
| **2.5.4** Developer productivity: **Amazon Q Developer** | ⚠️ | gap [8](#8-in-scope-services-the-notes-barely-mention) |
| **2.5.5** Strands, Agent Squad, Step Functions agent patterns, prompt chaining | ✅ | SN §6 |
| **2.5.6** Troubleshooting: **Logs Insights** on prompts, X-Ray, Q Developer | ✅ | OBS §4, §8 |

---

## 4. Domain 3: AI Safety, Security and Governance (20%)

| Task / skill | Status | 📎 |
|---|---|---|
| **3.1.1–3.1.2** Input/output safety: Guardrails, Step Functions + Lambda moderation, toxicity evaluations, **text-to-SQL for deterministic results** | ⚠️ | SN §3 Guardrails, AD #3; gap [7.9](#79-text-to-sql-and-deterministic-answers) |
| **3.1.3** Hallucination reduction: KB grounding, **confidence scoring**, semantic similarity, **JSON Schema** structured output | ✅ | SN §2, §3 contextual grounding, §17.6 |
| **3.1.4** Defense in depth: Comprehend pre-filter, Guardrails, Lambda post-validation, API Gateway response filtering | ✅ | SN §17.7, AD #3 |
| **3.1.5** Threat detection: prompt injection/jailbreak detection, sanitization, safety classifiers, **automated adversarial testing** | ✅ | SN §3 prompt attacks |
| **3.2.1** Protected environments: **VPC endpoints**, IAM, **Lake Formation**, CloudWatch | ✅ | SN §11 Lake Formation, §12, AD #8 |
| **3.2.2–3.2.3** Privacy: **Comprehend/Macie PII**, Bedrock data privacy, Guardrails, **S3 Lifecycle retention**, masking, anonymization | ✅ | SN §12, §17.7 |
| **3.3.1** Compliance: **programmatic model cards**, **Glue data lineage**, metadata tagging, decision logs | ⚠️ | SN §9, §17.17; gap [7.11](#711-data-lineage-and-source-attribution) |
| **3.3.2** Data source tracking: **Glue Data Catalog**, source attribution metadata, CloudTrail | ⚠️ | gap [7.11](#711-data-lineage-and-source-attribution) |
| **3.3.3** Organizational governance frameworks | ✅ | SN §11 Responsible AI, §12 |
| **3.3.4** Continuous governance: misuse/drift detection, **bias drift**, alerting and remediation, **token-level redaction**, response logging | ✅ | SN §3 token-level redaction, §9, OBS |
| **3.4.1** Transparency: reasoning displays, confidence metrics, source citations, **agent tracing** | ✅ | SN §2 citations, OBS §5/§9 |
| **3.4.2** Fairness: CloudWatch fairness metrics, **A/B testing with Prompt Management + Flows**, LLM-as-a-judge | ✅ | SN §11 |
| **3.4.3** Policy compliance: Guardrails, model cards, Lambda compliance checks | ✅ | SN §3, §9, §11 |

---

## 5. Domain 4: Operational Efficiency and Optimization (12%)

| Task / skill | Status | 📎 |
|---|---|---|
| **4.1.1** Token efficiency: **token estimation**, context window optimization, response limits, prompt compression, context pruning | ✅ | SN §8 Token efficiency (CountTokens) |
| **4.1.2** Cost-aware model selection: **tiered models by query complexity**, price-to-performance | ✅ | SN §8, gap [7.6](#76-model-ensembles-cascading-and-routing) |
| **4.1.3** Throughput: batching, **capacity planning**, utilization monitoring, auto scaling, PT optimization | ✅ | SN §8 Throughput and capacity, §17.14 |
| **4.1.4** Caching: **semantic caching**, result fingerprinting, edge caching, **deterministic request hashing**, prompt caching | ✅ | SN §8 Caching, §17.13; gap [7.12](#712-caching-vocabulary) |
| **4.2.1** Latency: **pre-computation**, latency-optimized models, parallel requests, streaming, benchmarking | ✅ | SN §8 Responsiveness and latency |
| **4.2.2** Retrieval performance: index optimization, query preprocessing, hybrid search with custom scoring | ✅ | SN §2, §5 |
| **4.2.3** Throughput: token processing, **batch inference**, concurrent invocation management | ✅ | SN §8 Service tiers |
| **4.2.4** Parameters: **temperature, top-k, top-p**, A/B testing | ✅ | SN §3 Inference parameters |
| **4.2.5–4.2.6** Resource allocation, profiling, vector query optimization, LLM latency tricks | ✅ | SN §8, OBS §3 |
| **4.3.1–4.3.3** Observability: tracing, FM interaction tracing, token/quality/hallucination tracking, **anomaly detection**, invocation logs, **cost anomaly detection**, audit | ✅ | OBS (whole file), AD #9 |
| **4.3.4** Tool performance: call patterns, multi-agent coordination tracking | ✅ | OBS §9–§10 |
| **4.3.5** Vector store operations: monitoring, automated index optimization, data quality checks | ⚠️ | SN §5; gap [7.10](#710-genai-failure-modes-and-qa-techniques) |
| **4.3.6** GenAI failure modes: **golden datasets**, **output diffing**, reasoning path tracing | ⚠️ | gap [7.10](#710-genai-failure-modes-and-qa-techniques) |

---

## 6. Domain 5: Testing, Validation and Troubleshooting (11%)

| Task / skill | Status | 📎 |
|---|---|---|
| **5.1.1** Metrics: relevance, factual accuracy, consistency, fluency | ✅ | SN §11 Metrics |
| **5.1.2** Bedrock Model Evaluations, **A/B and canary testing of FMs**, multi-model, cost-performance | ✅ | SN §11, AD #10 |
| **5.1.3** User feedback: feedback UIs, ratings, annotation workflows | ✅ | SN §6 Feedback loop |
| **5.1.4** QA: continuous evaluation, **regression testing**, **automated quality gates** | ⚠️ | SN §11 Deployment validation; gap [7.10](#710-genai-failure-modes-and-qa-techniques) |
| **5.1.5** RAG evaluation, LLM-as-a-judge, human feedback | ✅ | SN §2 Measuring RAG, §11 |
| **5.1.6** Retrieval testing: relevance scores, context matching, **retrieval latency** | ✅ | SN §2, OBS §5 |
| **5.1.7** Agent performance: **task completion rate**, tool-use effectiveness, agent evaluations, reasoning quality | ✅ | OBS §11 (AgentCore Evaluations) |
| **5.1.8** Reporting: visualizations, automated reports, model comparisons | ⚠️ | gap [8](#8-in-scope-services-the-notes-barely-mention) (QuickSight, Managed Grafana) |
| **5.1.9** Deployment validation: **synthetic user workflows**, hallucination rate and semantic drift checks | ⚠️ | SN §11; gap [7.10](#710-genai-failure-modes-and-qa-techniques) |
| **5.2.1** Content handling: **context window overflow**, dynamic chunking, truncation | ⚠️ | gap [7.13](#713-troubleshooting-playbook) |
| **5.2.2** API integration issues: error logging, request validation, response analysis | ✅ | SN §17.1, OBS §2 |
| **5.2.3** Prompt problems: testing frameworks, **version comparison**, systematic refinement | ⚠️ | SN §3 Prompt Management; gap [7.13](#713-troubleshooting-playbook) |
| **5.2.4** Retrieval issues: relevance analysis, **embedding quality**, drift, vectorization, chunking fixes | ⚠️ | SN §2; gap [7.13](#713-troubleshooting-playbook) |
| **5.2.5** Prompt maintenance: template tests, Logs Insights, X-Ray prompt observability, **schema validation** | ✅ | OBS §4, §8 |

---

## 7. Gap fillers

### 7.1 Resilience: circuit breakers and graceful degradation

- **Circuit breaker in Step Functions:** keep the health of each model endpoint in **DynamoDB**. Before invoking, a Choice state reads the status. If the circuit is **open** (too many recent failures), skip the call and go straight to the fallback. On repeated `Catch` hits, a step increments a failure counter and opens the circuit; a timer (Wait, or a scheduled EventBridge rule) moves it to **half-open** to test again.
- **Graceful degradation ladder** (best → worst): primary model → **cross-Region inference profile** → smaller/cheaper model or another provider → **cached answer** (semantic cache) → retrieval-only answer (show the KB passages without generation) → friendly "try again later" message. Always keep the app responding.
- **Cross-Region deployment** vs cross-Region inference: cross-Region inference routes **Bedrock** requests automatically within a geography; for **SageMaker** or custom models, deploy endpoints in two Regions behind **Route 53** failover (health checks) and replicate artifacts and KB source data with **S3 Cross-Region Replication**.
- Use **AppConfig** feature flags to switch the primary model off instantly without a deployment.

### 7.2 FM customization lifecycle

| Stage | AWS approach |
|---|---|
| Adapt | **LoRA / adapters** (PEFT): train small adapter weights instead of the whole model. Cheaper, and many adapters can share one base model (SageMaker inference components or multi-adapter LMI serving; Bedrock Custom Model Import supports imported fine-tuned weights) |
| Version | **SageMaker Model Registry**: model package groups, versions, **approval status** (`PendingManualApproval` → `Approved`/`Rejected`) |
| Deploy automatically | Approval status change → **EventBridge** → **CodePipeline / SageMaker Pipelines** deploys the approved version |
| Release safely | SageMaker **deployment guardrails** (canary/linear, auto-rollback on CloudWatch alarms), **shadow tests**; for Bedrock, swap the custom-model deployment or inference profile behind an alias/AppConfig flag |
| Roll back | Redeploy the previous approved Registry version, or let auto-rollback trigger on alarms |
| Retire / replace | Track Bedrock **model lifecycle** (Active → Legacy → End-of-life). The `LegacyModelInvocations` metric finds callers of legacy models. Re-run evaluations on the replacement before switching; keep model IDs in config (AppConfig/Parameter Store), never hard-coded |

### 7.3 Metadata frameworks for retrieval

- **Bedrock KB metadata files:** for each S3 document, add `<document name>.metadata.json` alongside it with attributes (e.g. `year`, `author`, `department`, `doc_type`). At query time use **metadata filters** (`equals`, `greaterThan`, `in`, `andAll`/`orAll` ...) or **implicit filtering** (the model derives filters from the query).
- **Timestamps** (last updated, effective date) let you filter out stale documents or boost recent ones.
- **Authorship / source** attributes support **citations and source attribution** in answers.
- **Domain tags** (product line, region, confidentiality) power multi-tenant isolation and access filtering (e.g. filter on `tenant_id`).
- S3 **object tags** and user-defined metadata are useful for lifecycle and governance, but Bedrock KB filtering reads the **`.metadata.json`** sidecar files.

### 7.4 Query expansion, decomposition and transformation

| Technique | What it does | AWS |
|---|---|---|
| **Query expansion** | Add synonyms, related terms or a hypothetical answer (HyDE) to raise recall | Call a small Bedrock model first, then retrieve |
| **Query decomposition** | Split a multi-part question into sub-queries, retrieve for each, combine | Bedrock KB `RetrieveAndGenerate` **query decomposition** setting, or a Lambda |
| **Query rewriting** | Turn a follow-up ("what about its price?") into a standalone query using chat history | Bedrock model in Lambda / Flows |
| **Query transformation pipeline** | Classify → rewrite → route to the right index/KB → rerank | **Step Functions** (Choice + parallel retrieval) |

### 7.5 Safeguarded agent workflows

- **Stopping conditions:** cap **iterations** (a loop counter in Step Functions state or the agent framework's max-cycles setting), **total tokens/cost per task**, and **wall-clock time**; stop when a goal check passes.
- **Timeouts:** `TimeoutSeconds` on Task states and `HeartbeatSeconds` for callbacks; Lambda function timeout; SDK read timeouts sized for long generations.
- **Resource boundaries:** each tool runs under its own least-privilege **IAM role**; **permissions boundaries**; **AgentCore Policy** (Cedar) to authorize tool calls; Guardrails on tool inputs/outputs.
- **Circuit breakers** on tools and models ([7.1](#71-resilience-circuit-breakers-and-graceful-degradation)); **human approval** (`.waitForTaskToken`) before irreversible actions.

### 7.6 Model ensembles, cascading and routing

| Pattern | How | Why |
|---|---|---|
| **Cascading** | Send to a small, cheap model first; escalate to a larger model only if confidence is low, a validator fails, or the query is classified as complex | Cost: most traffic is routine |
| **Tiered routing** | Classify complexity up front (rules or a tiny model) and pick the tier | Predictable cost/latency |
| **Bedrock Intelligent Prompt Routing** | Managed router between models in one family based on predicted response quality | No custom router code |
| **Ensemble** | Several models answer; aggregate by vote, a judge model, or merging | Accuracy and robustness on critical tasks (costs more) |
| **Specialist models** | Route by task: embeddings model, vision model, code model, summarizer | Best capability per step |

### 7.7 LLM-specific deployment on SageMaker

- LLMs are bound by **GPU memory** (weights + **KV cache**) and **token throughput**, not CPU.
- Use **Large Model Inference (LMI) containers** (vLLM, TensorRT-LLM) or TGI; **tensor parallelism** to split a model across GPUs; **quantization** to fit smaller instances.
- **Model loading:** load weights from S3 fast (pre-sharded/uncompressed artifacts, **fast model loader**), keep warm capacity because large models take minutes to load, and **scale on concurrent requests / tokens per instance**, not CPU.
- **Inference components** pack several models or adapters onto one endpoint with per-model scaling; **scale to zero** for idle models.

### 7.8 Identity federation and GenAI gateways

- **Identity federation:** workforce users sign in through **IAM Identity Center** (SAML/OIDC from Okta, Entra ID); apps use **Cognito** user pools / identity pools for end users. **Trusted identity propagation** carries the user identity to data services; AgentCore Identity handles agent inbound/outbound auth.
- **RBAC for models:** IAM policies that allow `bedrock:InvokeModel` only on approved model or **inference profile ARNs**; tag-based (ABAC) conditions per team; SCPs to block unapproved models org-wide.
- **GenAI gateway** (centralized abstraction layer): **API Gateway** (+ WAF, usage plans, authorizers) → **Lambda** that routes to models, applies Guardrails, logs, counts tokens per team and enforces quotas → Bedrock/SageMaker. One place for **auth, routing, cost tracking, rate limits, safety and observability**; teams never call models directly.
- **CI/CD for GenAI:** CodePipeline → CodeBuild runs unit tests, **prompt regression tests / evaluation jobs** and security scans → deploy with CloudFormation/CDK → canary + automatic rollback on alarms.

### 7.9 Text-to-SQL and deterministic answers

- For numbers that must be **exact** (balances, counts, prices), don't let the model "remember" them: have it **generate SQL**, run it against the database, and return real results. Validate the SQL (read-only role, allowed tables, `LIMIT`) before running.
- **Bedrock KB structured data stores** do natural language → SQL over a structured source; the same pattern can be built with an agent tool calling **Athena** or **Aurora/RDS**.
- Combine with **JSON Schema structured outputs** for deterministic response formats.

### 7.10 GenAI failure modes and QA techniques

| Technique | What it catches |
|---|---|
| **Golden dataset** | Curated prompts with approved answers; re-run on every prompt/model change to detect hallucinations and regressions |
| **Output diffing** | Compare responses between versions or repeated runs (semantic similarity) to measure **consistency** and spot drift |
| **Reasoning path tracing** | Agent traces/spans show which step or tool produced the wrong logic |
| **Prompt regression in CI** | Evaluation job or Lambda checks in the pipeline; publish scores as **CloudWatch custom metrics** and alarm on drops |
| **Automated quality gates** | Block deployment if evaluation scores, hallucination rate or latency miss thresholds |
| **Synthetic user workflows** | **CloudWatch Synthetics canaries** run scripted conversations against production on a schedule |
| **Semantic drift checks** | Track embedding distance of outputs/inputs over time; alarm on shift |
| **Vector store operations** | Monitor OpenSearch latency, JVM memory, shard health; force-merge/reindex; validate that ingested chunks and embeddings are non-empty and the right dimension |

### 7.11 Data lineage and source attribution

- **AWS Glue Data Catalog** registers every data source used for RAG/fine-tuning; Glue crawlers and jobs record where data came from and how it was transformed (lineage, also visible in **SageMaker Unified Studio**).
- Store **source metadata** (URI, version, owner, date) with each chunk so every answer can **cite its sources**.
- **Programmatic model cards** (SageMaker Model Cards API) document intended use, training data and evaluation results as part of the pipeline.
- **CloudTrail** for who-changed-what; **invocation logs** + CloudWatch Logs for decision logs.

### 7.12 Caching vocabulary

| Term | Meaning |
|---|---|
| **Prompt caching** | Bedrock reuses processed prompt prefixes (cache checkpoints) → cheaper input tokens, lower TTFT |
| **Semantic caching** | Store answers keyed by embedding; return a cached answer when a new query is similar enough (ElastiCache/MemoryDB vector search, OpenSearch) |
| **Deterministic request hashing / result fingerprinting** | Hash the normalized request (prompt + model + parameters); exact-match cache in DynamoDB/ElastiCache. Works best with `temperature = 0` |
| **Edge caching** | **CloudFront** (or API Gateway cache) for repeated public responses |
| **Pre-computation** | Generate answers for predictable queries ahead of time (batch inference) and serve from cache |

### 7.13 Troubleshooting playbook

| Symptom | Likely cause | Fix |
|---|---|---|
| `ValidationException` about input length; answers ignore part of a document | **Context window overflow** | Count tokens first (CountTokens), trim history (summarize old turns), retrieve fewer/smaller chunks, use a larger-context model |
| Response stops mid-sentence; `stopReason = max_tokens` | **Truncation** | Raise `maxTokens`, ask for shorter output, or continue in a follow-up call |
| Relevant passages split or missing | Chunking | Switch to semantic/hierarchical chunking, add overlap, tune chunk size (**dynamic chunking** per document type) |
| Retrieval returns off-topic chunks | **Embedding quality** / mismatch | Same embedding model for docs and queries, domain-appropriate model, correct dimensions, re-embed after model change, add hybrid search + reranker |
| Quality fell after a prompt change | Prompt regression | **Version comparison** in Prompt Management, re-run golden dataset, roll back to the previous version |
| Output format breaks downstream parsing | Format drift | JSON Schema structured output, **schema validation** in Lambda, retry with the error message |
| Answers get worse over weeks | Data or usage drift | Refresh KB (sync), monitor semantic drift and evaluation scores |

---

## 8. In-scope services the notes barely mention

| Service | One-line GenAI relevance |
|---|---|
| **Amazon Q Developer** | AI coding assistant: generate and refactor code, explain errors, write tests; in IDEs and the CLI (skill 2.5.4, 2.5.6) |
| **Kiro** | AWS's agentic IDE (spec-driven development) |
| **AWS Chatbot** | Now **Amazon Q Developer in chat applications**: CloudWatch alarms and ops in Slack/Teams |
| **AWS App Runner** | Run a containerized web app/API (e.g. a chat front end) without managing servers or clusters |
| **Lambda@Edge** | Run code at CloudFront edge locations: auth, header rewrites, A/B routing near users |
| **Amazon Connect** | Contact center; integrates with **Lex** and Bedrock for AI voice/chat agents |
| **Amazon Lex** | Conversational bot front end (intents, slots) that can hand off to Bedrock |
| **AWS Service Catalog** | Publish pre-approved, compliant GenAI stacks (CloudFormation products) for teams to self-serve |
| **AWS Encryption SDK** | **Client-side** envelope encryption of data (e.g. prompts or documents) before it's stored |
| **S3 Cross-Region Replication** | Copy KB source documents/model artifacts to a second Region for DR or residency |
| **S3 Intelligent-Tiering / Lifecycle** | Cut storage cost for logs and documents; enforce retention |
| **CloudWatch Synthetics** | Scheduled canary scripts that test endpoints and user flows |
| **Amazon Managed Grafana** / **Quick Sight** | Dashboards and stakeholder reporting for model metrics and comparisons (skill 5.1.8) |
| **AWS Cost Anomaly Detection** | ML-based alerts on unexpected spend, e.g. a token burst |
| **AWS AppSync** | Managed GraphQL with real-time subscriptions; can call Bedrock as a data source |
| **AWS Global Accelerator** | Static anycast IPs and fast failover across Regions |
| **AWS Systems Manager (Parameter Store)** | Store model IDs/config; AppConfig is part of Systems Manager |
| **Amazon Q Business Apps** | Lightweight GenAI apps built from Q Business data (Q Business closed to new customers July 30, 2026; successor AWS Quick) |
| **DynamoDB Streams** | Change data capture → Lambda to re-embed changed records (vector store freshness) |
| **Amazon Neptune / DocumentDB** | Graph store for **GraphRAG** (Neptune Analytics with Bedrock KBs) / document DB with vector search |

---

## 9. Out-of-scope services that appear in the notes

These are listed as **out of scope**, so they shouldn't be correct answers on their own. The notes mention them only as context:

| Service | Where it appears | Note |
|---|---|---|
| **AWS Budgets**, **Cost and Usage Report**, **Savings Plans** | Cost sections | Use **Cost Explorer** and **Cost Anomaly Detection** (in scope) instead |
| **AWS IoT Greengrass** | SN §9 (Neo deployment) | Neo is in scope; Greengrass isn't |
| **Amazon Redshift** | KB structured data, Data Wrangler sources | The KB structured-data feature can appear; Redshift itself isn't tested |
| **AWS Direct Connect**, **Transit Gateway**, **VPN** | Hybrid networking | In-scope options for hybrid: **PrivateLink**, **VPC**, **Outposts**, **Wavelength** |
| **AWS Batch**, **Trusted Advisor** | Mentioned in passing | Not tested |
| **AWS IoT Core**, **Kinesis Video Streams**, **Amazon Forecast**, **DevOps Guru** | — | Not tested |

---

## 10. Study plan by weight

1. **Domain 1 (31%)**: RAG end to end (chunking, embeddings, vector stores, metadata, query handling, reranking), prompt management and Flows, model selection and resilience. Read SN §1–§5, §8, AD #1–#2, #7–#8, and gaps 7.1–7.4.
2. **Domain 2 (26%)**: agents (Strands, AgentCore, MCP), Step Functions patterns, streaming and API Gateway, enterprise integration, CI/CD and gateways. Read SN §6, §14, SFN, APIGW, λ, AD #4–#6, gaps 7.5–7.8.
3. **Domain 3 (20%)**: Guardrails, PII pipelines, VPC endpoints/IAM/KMS, lineage and model cards, responsible AI. Read SN §3, §11–§12, §17.6–§17.7, AD #3, gaps 7.9 and 7.11.
4. **Domains 4 and 5 (23% together)**: cost/latency levers, caching, monitoring, evaluation and troubleshooting. Read SN §8, §11, OBS, AD #9–#10, gaps 7.10, 7.12–7.13.
