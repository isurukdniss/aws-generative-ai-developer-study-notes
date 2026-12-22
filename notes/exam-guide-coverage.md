# AIP-C01 Exam Guide Coverage Map

This file maps every task in the official **AWS Certified Generative AI Developer – Professional (AIP-C01) exam guide** to the notes in this repo, and records where the gaps found in the first pass were filled (checked December 2026).

**Key:** ✅ covered · 📎 = where to read. Every task is now covered: the gaps found in the first pass were filled in the study notes (see [section 7](#7-gaps-filled-in-the-study-notes)).

---

## Contents

1. [Exam facts from the guide](#1-exam-facts-from-the-guide)
2. [Domain 1: FM Integration, Data Management and Compliance (31%)](#2-domain-1-fm-integration-data-management-and-compliance-31)
3. [Domain 2: Implementation and Integration (26%)](#3-domain-2-implementation-and-integration-26)
4. [Domain 3: AI Safety, Security and Governance (20%)](#4-domain-3-ai-safety-security-and-governance-20)
5. [Domain 4: Operational Efficiency and Optimization (12%)](#5-domain-4-operational-efficiency-and-optimization-12)
6. [Domain 5: Testing, Validation and Troubleshooting (11%)](#6-domain-5-testing-validation-and-troubleshooting-11)
7. [Gaps filled in the study notes](#7-gaps-filled-in-the-study-notes)
8. [In-scope services added to the notes](#8-in-scope-services-added-to-the-notes)
9. [Out-of-scope services that appear in the notes](#9-out-of-scope-services-that-appear-in-the-notes)
10. [Study plan by weight](#10-study-plan-by-weight)

File shorthand: **SN** = [Study Notes](study-notes.md), **AD** = [Architecture Diagrams](../visual-guides/architecture-diagrams.md), **λ** = [Lambda](../service-deep-dives/lambda.md), **APIGW** = [API Gateway](../service-deep-dives/api-gateway.md), **SFN** = [Step Functions](../service-deep-dives/step-functions.md), **OBS** = [GenAI Observability](../service-deep-dives/genai-observability.md).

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
| **1.2.3** Resilience: **Step Functions circuit breaker**, cross-Region inference, cross-Region deployment, **graceful degradation** | ✅ | SN §8 Resilience, cross-Region inference; SFN §13 |
| **1.2.4** Customization lifecycle: SageMaker deploy, **LoRA/adapters**, **Model Registry**, automated pipelines, **rollback**, **retire/replace** models | ✅ | SN §1 customization, §9; SN §9 FM customization lifecycle |
| **1.3.1** Data validation: **Glue Data Quality**, Data Wrangler, Lambda, CloudWatch metrics | ✅ | SN §4 |
| **1.3.2** Multimodal processing: Bedrock multimodal, SageMaker Processing, Transcribe | ✅ | SN §4 (BDA, Transcribe), §9 |
| **1.3.3** Input formatting: Bedrock JSON, SageMaker payloads, conversation format | ✅ | SN §1 Converse API, §17.1 |
| **1.3.4** Improve input quality: Bedrock reformatting, **Comprehend entities**, Lambda normalization | ✅ | SN §4 Comprehend |
| **1.4.1** Vector architectures: KB hierarchical, **OpenSearch Neural plugin**, RDS + S3, DynamoDB metadata | ✅ | SN §5 |
| **1.4.2** Metadata frameworks: **S3 object metadata** (timestamps), authorship attributes, domain tags | ✅ | SN §2 Bedrock Knowledge Bases (metadata), Retrieval optimization (metadata frameworks) |
| **1.4.3** High-performance vector DBs: **OpenSearch sharding**, multi-index, hierarchical indexing | ✅ | SN §5 OpenSearch, §17.5 |
| **1.4.4** Connectors to document systems and wikis | ✅ | SN §2 KB data sources, §7 |
| **1.4.5** Keep vector stores current: incremental updates, **change detection**, sync workflows, scheduled refresh | ✅ | SN §5 Keeping vector stores fresh; AD #2 |
| **1.5.1** Chunking: Bedrock chunking, Lambda fixed-size, custom hierarchical | ✅ | SN §2 Chunking strategies |
| **1.5.2** Embeddings: **Titan** dimensions and domain fit, **batch-generate embeddings with Lambda** | ✅ | SN §2 Embeddings, §17.5 |
| **1.5.3** Vector search: OpenSearch, **Aurora pgvector**, KB managed store | ✅ | SN §5, §14 |
| **1.5.4** Hybrid search, **rerankers** | ✅ | SN §2 Retrieval optimization |
| **1.5.5** Query handling: **query expansion**, query decomposition (Lambda), **query transformation (Step Functions)** | ✅ | SN §2 Query handling |
| **1.5.6** Consistent access: function calling for vector search, **MCP clients**, standard retrieval APIs | ✅ | SN §6 MCP |
| **1.6.1** Instruction frameworks: Prompt Management roles, Guardrails, templates | ✅ | SN §3 |
| **1.6.2** Interactive systems: Step Functions clarification, **Comprehend intent**, DynamoDB history | ✅ | SN §3, §5 DynamoDB, §6 Memory |
| **1.6.3** Prompt governance: parameterized templates, **approval workflows**, S3 repos, CloudTrail, CloudWatch Logs | ✅ | SN §3 Prompt Management, §17.8 |
| **1.6.4** Prompt QA: Lambda output checks, Step Functions edge cases, **CloudWatch prompt regression** | ✅ | SN §11 GenAI QA techniques |
| **1.6.5** Iterative prompt refinement: structured input, output format, **chain-of-thought**, feedback loops | ✅ | SN §3 |
| **1.6.6** Complex prompt systems: **Prompt Flows**, conditional branching, pre/post-processing | ✅ | SN §3 Bedrock Flows |

---

## 3. Domain 2: Implementation and Integration (26%)

| Task / skill | Status | 📎 |
|---|---|---|
| **2.1.1** Agents with memory and state: **Strands, AWS Agent Squad**, MCP | ✅ | SN §6 |
| **2.1.2** Structured reasoning: Step Functions **ReAct** and CoT | ✅ | SN §6, SFN §13 |
| **2.1.3** Safeguarded workflows: **stopping conditions**, Lambda timeouts, IAM boundaries, circuit breakers | ✅ | SN §6 Safeguarded agent workflows; SFN §8, λ §2 |
| **2.1.4** Model coordination: specialized FMs, **ensembles**, selection frameworks | ✅ | SN §8 Model selection and routing |
| **2.1.5** Human collaboration: Step Functions approval, API Gateway feedback | ✅ | SN §6 Human-in-the-loop, AD #5 |
| **2.1.6** Tool integrations: Strands custom behaviors, standard function definitions, Lambda validation | ✅ | SN §6 |
| **2.1.7** MCP servers: **stateless on Lambda**, complex on **ECS**, MCP client libraries | ✅ | SN §6 MCP, §17.12; λ §12 |
| **2.2.1** Deployment: Lambda on-demand, **Provisioned Throughput**, SageMaker endpoints (hybrid) | ✅ | SN §8, §9 |
| **2.2.2** LLM-specific deployment: containers for memory/GPU/token capacity, **model loading strategies** | ✅ | SN §8 SageMaker FM performance |
| **2.2.3** Smaller models, **API-based model cascading** | ✅ | SN §8 Model selection and routing |
| **2.3.1–2.3.2** Enterprise integration: legacy APIs, event-driven (**EventBridge**), webhooks (Lambda), API Gateway microservices | ✅ | SN §1 Enterprise integration, §14; λ, APIGW |
| **2.3.3** Secure access: **identity federation**, RBAC for models and data, least privilege | ✅ | SN §12 Secure access to FMs and GenAI gateways |
| **2.3.4** Cross-environment / data residency: **Outposts**, **Wavelength**, hybrid routing | ✅ | SN §12–13 |
| **2.3.5** CI/CD (**CodePipeline, CodeBuild**) and **GenAI gateway** architectures | ✅ | SN §12 Secure access to FMs and GenAI gateways (CI/CD, gateway) |
| **2.4.1** Sync calls from any compute, **SQS async**, API Gateway request validation | ✅ | SN §17.1, APIGW §7 |
| **2.4.2** Real-time: streaming APIs, **WebSockets / SSE**, chunked transfer | ✅ | SN §17.2, APIGW §5, AD #4 |
| **2.4.3** Resilience: SDK **exponential backoff**, API Gateway rate limiting, fallbacks, **X-Ray** | ✅ | SN §8 Resilience, APIGW §8, OBS §8 |
| **2.4.4** Model routing: static config, Step Functions content-based, metric-based, API Gateway transformations | ✅ | SN §8 Model selection and routing, SFN §13 |
| **2.5.1** FM API interfaces: streaming, **token limit management**, timeout retries | ✅ | APIGW §2/§5, λ §2 |
| **2.5.2** Accessible interfaces: **Amplify**, **OpenAPI**, Prompt Flows | ✅ | SN §6 OpenAPI, §14 front end |
| **2.5.3** Business enhancements: **CRM via Lambda**, Step Functions document processing, **Bedrock Data Automation** | ✅ | SN §4 BDA, SFN §13 |
| **2.5.4** Developer productivity: **Amazon Q Developer** | ✅ | SN §13 |
| **2.5.5** Strands, Agent Squad, Step Functions agent patterns, prompt chaining | ✅ | SN §6 |
| **2.5.6** Troubleshooting: **Logs Insights** on prompts, X-Ray, Q Developer | ✅ | OBS §4, §8 |

---

## 4. Domain 3: AI Safety, Security and Governance (20%)

| Task / skill | Status | 📎 |
|---|---|---|
| **3.1.1–3.1.2** Input/output safety: Guardrails, Step Functions + Lambda moderation, toxicity evaluations, **text-to-SQL for deterministic results** | ✅ | SN §3 Guardrails, AD #3; SN §2 Query handling (text-to-SQL) |
| **3.1.3** Hallucination reduction: KB grounding, **confidence scoring**, semantic similarity, **JSON Schema** structured output | ✅ | SN §2, §3 contextual grounding, §17.6 |
| **3.1.4** Defense in depth: Comprehend pre-filter, Guardrails, Lambda post-validation, API Gateway response filtering | ✅ | SN §17.7, AD #3 |
| **3.1.5** Threat detection: prompt injection/jailbreak detection, sanitization, safety classifiers, **automated adversarial testing** | ✅ | SN §3 prompt attacks |
| **3.2.1** Protected environments: **VPC endpoints**, IAM, **Lake Formation**, CloudWatch | ✅ | SN §11 Lake Formation, §12, AD #8 |
| **3.2.2–3.2.3** Privacy: **Comprehend/Macie PII**, Bedrock data privacy, Guardrails, **S3 Lifecycle retention**, masking, anonymization | ✅ | SN §12, §17.7 |
| **3.3.1** Compliance: **programmatic model cards**, **Glue data lineage**, metadata tagging, decision logs | ✅ | SN §9, §11 Responsible AI (data lineage), §17.17 |
| **3.3.2** Data source tracking: **Glue Data Catalog**, source attribution metadata, CloudTrail | ✅ | SN §11 Responsible AI (data lineage) |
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
| **4.1.2** Cost-aware model selection: **tiered models by query complexity**, price-to-performance | ✅ | SN §8 Model selection and routing |
| **4.1.3** Throughput: batching, **capacity planning**, utilization monitoring, auto scaling, PT optimization | ✅ | SN §8 Throughput and capacity, §17.14 |
| **4.1.4** Caching: **semantic caching**, result fingerprinting, edge caching, **deterministic request hashing**, prompt caching | ✅ | SN §8 Caching, §17.13 |
| **4.2.1** Latency: **pre-computation**, latency-optimized models, parallel requests, streaming, benchmarking | ✅ | SN §8 Responsiveness and latency |
| **4.2.2** Retrieval performance: index optimization, query preprocessing, hybrid search with custom scoring | ✅ | SN §2, §5 |
| **4.2.3** Throughput: token processing, **batch inference**, concurrent invocation management | ✅ | SN §8 Service tiers |
| **4.2.4** Parameters: **temperature, top-k, top-p**, A/B testing | ✅ | SN §3 Inference parameters |
| **4.2.5–4.2.6** Resource allocation, profiling, vector query optimization, LLM latency tricks | ✅ | SN §8, OBS §3 |
| **4.3.1–4.3.3** Observability: tracing, FM interaction tracing, token/quality/hallucination tracking, **anomaly detection**, invocation logs, **cost anomaly detection**, audit | ✅ | OBS (whole file), AD #9 |
| **4.3.4** Tool performance: call patterns, multi-agent coordination tracking | ✅ | OBS §9–§10 |
| **4.3.5** Vector store operations: monitoring, automated index optimization, data quality checks | ✅ | SN §5 Keeping vector stores fresh |
| **4.3.6** GenAI failure modes: **golden datasets**, **output diffing**, reasoning path tracing | ✅ | SN §11 GenAI QA techniques |

---

## 6. Domain 5: Testing, Validation and Troubleshooting (11%)

| Task / skill | Status | 📎 |
|---|---|---|
| **5.1.1** Metrics: relevance, factual accuracy, consistency, fluency | ✅ | SN §11 Metrics |
| **5.1.2** Bedrock Model Evaluations, **A/B and canary testing of FMs**, multi-model, cost-performance | ✅ | SN §11, AD #10 |
| **5.1.3** User feedback: feedback UIs, ratings, annotation workflows | ✅ | SN §6 Feedback loop |
| **5.1.4** QA: continuous evaluation, **regression testing**, **automated quality gates** | ✅ | SN §11 Deployment validation, GenAI QA techniques |
| **5.1.5** RAG evaluation, LLM-as-a-judge, human feedback | ✅ | SN §2 Measuring RAG, §11 |
| **5.1.6** Retrieval testing: relevance scores, context matching, **retrieval latency** | ✅ | SN §2, OBS §5 |
| **5.1.7** Agent performance: **task completion rate**, tool-use effectiveness, agent evaluations, reasoning quality | ✅ | OBS §11 (AgentCore Evaluations) |
| **5.1.8** Reporting: visualizations, automated reports, model comparisons | ✅ | SN §13 (QuickSight, Managed Grafana) |
| **5.1.9** Deployment validation: **synthetic user workflows**, hallucination rate and semantic drift checks | ✅ | SN §11 GenAI QA techniques |
| **5.2.1** Content handling: **context window overflow**, dynamic chunking, truncation | ✅ | SN §11 Troubleshooting playbook |
| **5.2.2** API integration issues: error logging, request validation, response analysis | ✅ | SN §17.1, OBS §2 |
| **5.2.3** Prompt problems: testing frameworks, **version comparison**, systematic refinement | ✅ | SN §3 Prompt Management, §11 Troubleshooting playbook |
| **5.2.4** Retrieval issues: relevance analysis, **embedding quality**, drift, vectorization, chunking fixes | ✅ | SN §2, §11 Troubleshooting playbook |
| **5.2.5** Prompt maintenance: template tests, Logs Insights, X-Ray prompt observability, **schema validation** | ✅ | OBS §4, §8 |

---

## 7. Gaps filled in the study notes

The first pass marked these skills as partly covered. Each gap is now filled in the [Study Notes](study-notes.md):

| Gap | Exam guide skills | Now in |
|---|---|---|
| Circuit breakers, graceful degradation ladder, cross-Region deployment | 1.2.3, 2.1.3 | SN §8 Resilience |
| FM customization lifecycle (LoRA, Registry approval, rollback, Bedrock model Active → Legacy → EOL) | 1.2.4 | SN §9 FM customization lifecycle |
| Metadata frameworks (timestamps, authorship, domain tags) | 1.4.2 | SN §2 Retrieval optimization |
| Query expansion, rewriting, decomposition, Step Functions transformation; batch embeddings | 1.5.2, 1.5.5 | SN §2 Query handling |
| Text-to-SQL for deterministic answers | 3.1.2 | SN §2 Query handling |
| Change detection and vector store operations | 1.4.5, 4.3.5 | SN §5 Keeping vector stores fresh |
| Stopping conditions, timeouts, resource boundaries | 2.1.3 | SN §6 Safeguarded agent workflows |
| Cascading, tiered routing, ensembles | 2.1.4, 2.2.3, 4.1.2 | SN §8 Model selection and routing |
| LLM-specific deployment (GPU memory, KV cache, model loading, inference components) | 2.2.2 | SN §8 SageMaker FM performance |
| Exact-match caching (request hashing) and pre-computation | 4.1.4, 4.2.1 | SN §8 Caching |
| Identity federation, model RBAC, GenAI gateway, CI/CD, Encryption SDK, Service Catalog | 2.3.3, 2.3.5 | SN §12 Secure access to FMs and GenAI gateways |
| Golden datasets, output diffing, prompt regression, quality gates, reporting | 1.6.4, 4.3.6, 5.1.4, 5.1.8, 5.1.9 | SN §11 GenAI QA techniques |
| Data lineage and source attribution | 3.3.1, 3.3.2 | SN §11 Responsible AI |
| Context overflow, truncation, embedding quality, prompt version comparison | 5.2.1, 5.2.3, 5.2.4 | SN §11 Troubleshooting playbook |

## 8. In-scope services added to the notes

These in-scope services were missing or barely mentioned; they are now in **SN §13** (or the section shown):

| Service | Where |
|---|---|
| Amazon Q Developer, Kiro, CodePipeline, CodeBuild, CodeDeploy, X-Ray | SN §13 Developer tools |
| App Runner, Lambda@Edge | SN §13 More compute |
| CloudWatch Synthetics, AWS Chatbot (now Amazon Q Developer in chat applications) | SN §13 Ops and monitoring |
| AppSync (Bedrock resolver), AppFlow, DynamoDB Streams | SN §13 Integration |
| Amazon Q Business Apps | SN §13 |
| AWS Encryption SDK, AWS Service Catalog | SN §12 |
| S3 Cross-Region Replication | SN §8 Resilience, §5 S3 essentials |
| Quick Sight, Managed Grafana (reporting) | SN §11 GenAI QA techniques |
| Cost Anomaly Detection, Global Accelerator, Systems Manager, Connect, Lex, Neptune, DocumentDB | Already in SN §13 |

---

## 9. Out-of-scope services that appear in the notes

These are listed as **out of scope**, so they shouldn't be correct answers on their own. The notes mention them only as context (SN §13 also lists them):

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

1. **Domain 1 (31%)**: RAG end to end (chunking, embeddings, vector stores, metadata, query handling, reranking), prompt management and Flows, model selection and resilience. Read SN §1–§5 and §8, AD #1–#2 and #7–#8.
2. **Domain 2 (26%)**: agents (Strands, AgentCore, MCP, safeguards), Step Functions patterns, streaming and API Gateway, enterprise integration, CI/CD and GenAI gateways. Read SN §6, §12 (secure access), §14, SFN, APIGW, λ, AD #4–#6.
3. **Domain 3 (20%)**: Guardrails, PII pipelines, VPC endpoints/IAM/KMS, lineage and model cards, responsible AI. Read SN §3, §11–§12, §17.6–§17.7, AD #3.
4. **Domains 4 and 5 (23% together)**: cost and latency levers, caching, monitoring, evaluation, QA and troubleshooting. Read SN §8 and §11, OBS, AD #9–#10.
