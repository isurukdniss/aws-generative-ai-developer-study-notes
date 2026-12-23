# AWS Certified Generative AI Developer – Professional (AIP-C01) Study Notes

Study notes, flashcards, service deep dives and visual guides for the **AWS Certified Generative AI Developer – Professional (AIP-C01)** exam.

## Repository layout

```
.
├── notes/                  core study material
│   ├── study-notes.md          the full notes (start here)
│   ├── short-notes.md          one-sitting revision sheet
│   └── exam-guide-coverage.md  exam guide tasks mapped to the notes
├── flashcards/
│   ├── flashcards.md           166 cards to read
│   └── flashcards.csv          the same cards, ready to import into Anki
├── service-deep-dives/     one service per file, written from the AWS developer guides
│   ├── bedrock.md
│   ├── lambda.md
│   ├── api-gateway.md
│   ├── step-functions.md
│   ├── sqs-sns.md
│   ├── eventbridge.md
│   ├── databases.md
│   ├── sagemaker-ai.md
│   └── genai-observability.md
└── visual-guides/          Mermaid diagrams with memory hooks
    ├── architecture-diagrams.md
    ├── bedrock.md
    ├── sagemaker.md
    ├── security-governance.md
    ├── knowledge-bases-vector-stores.md
    ├── genai-architecture-patterns.md
    ├── agentic-ai-agentcore.md
    ├── lambda.md
    ├── api-gateway.md
    ├── step-functions.md
    ├── sqs-sns.md
    ├── databases.md
    └── diagrams/               PNG copy of every diagram, one folder per guide
```

## Suggested study path

1. Read the **[study notes](notes/study-notes.md)** section by section.
2. Use the **visual guides** to fix each topic in memory.
3. Fill gaps with the **service deep dives** and the **[exam guide coverage map](notes/exam-guide-coverage.md)**.
4. Drill the **[flashcards](flashcards/flashcards.md)** daily.
5. Read the **[short notes](notes/short-notes.md)** in the last days before the exam.

## Notes

| File | What it is |
|---|---|
| 👉 [study-notes.md](notes/study-notes.md) | The full notes: 17 sections (see [What's inside](#whats-inside)) |
| ⚡ [short-notes.md](notes/short-notes.md) | A short revision sheet for the days before the exam |
| 🗺️ [exam-guide-coverage.md](notes/exam-guide-coverage.md) | Every task in the official exam guide mapped to these notes, with gap fillers, in-scope services to know and out-of-scope services to rule out |
| 🃏 [flashcards.md](flashcards/flashcards.md) | 166 flashcards (also as [CSV for Anki](flashcards/flashcards.csv)) |

## Visual guides

Each diagram is Mermaid, so it renders on GitHub. Each one has a one-line memory hook and an "Open as image" link to its PNG copy.

| Guide | Diagrams | Covers |
|---|---|---|
| 🏗️ [architecture-diagrams.md](visual-guides/architecture-diagrams.md) | 10 | End-to-end reference architectures for the scenarios the practice exams tested most, drawn in layers with numbered request paths, exam cues, picks and traps |
| 🖼️ [bedrock.md](visual-guides/bedrock.md) | 28 | Amazon Bedrock: APIs, customization, Knowledge Bases, Guardrails, caching, inference options, AgentCore, monitoring |
| 🧪 [sagemaker.md](visual-guides/sagemaker.md) | 27 | SageMaker AI: data prep, inference options, deployment guardrails, LLM hosting and scaling, Model Registry and MLOps, Clarify / Model Monitor / A2I and their replacements, governance |
| 🔐 [security-governance.md](visual-guides/security-governance.md) | 29 | Shared responsibility, scoping matrix, defense in depth, prompt attacks, PII pipeline, identity, model access control, KMS, private networking, audit and compliance, responsible AI, safeguarded agents |
| 📚 [knowledge-bases-vector-stores.md](visual-guides/knowledge-bases-vector-stores.md) | 32 | RAG, Knowledge Bases (types, ingestion, chunking, metadata, retrieval APIs, evaluation) and vector stores (choosing one, HNSW, OpenSearch sizing, S3 Vectors, pgvector, DynamoDB vectors) |
| 🧩 [genai-architecture-patterns.md](visual-guides/genai-architecture-patterns.md) | 32 | GenAI patterns and the AWS tools that build them: the AWS GenAI stack, RAG and hosting choices, tool use and MCP, memory, the five LLM workflows, specialized agents, caching, resilience, inference options. Checked against AWS Prescriptive Guidance |
| 🤖 [agentic-ai-agentcore.md](visual-guides/agentic-ai-agentcore.md) | 31 | Agents and AgentCore: the agent loop, planning (CoT, ReAct, ReWOO), frameworks, memory, MCP and A2A, harness vs Runtime, sessions, inbound/outbound auth, Gateway targets, Cedar policy, built-in tools, evaluations, Agents Classic (action groups, traces, memory, supervisors) |
| λ [lambda.md](visual-guides/lambda.md) | 21 | Lambda: compute types, limits, invocation models, async failure handling, SQS and stream event sources, concurrency, cold starts, streaming, durable functions, aliases and canaries, VPC access, GenAI roles |
| 🚪 [api-gateway.md](visual-guides/api-gateway.md) | 19 | API Gateway: REST vs HTTP vs WebSocket, endpoint types, integrations, the life of a request, auth, throttling and usage plans, caching, stages and canaries, streaming, the 29 s limit, private APIs, WebSockets, GenAI patterns |
| 🔀 [step-functions.md](visual-guides/step-functions.md) | 23 | Step Functions: Standard vs Express, states, the three integration patterns, callbacks, Bedrock and AgentCore steps, data flow, Retry/Catch, Map, redrive, and GenAI workflows (prompt chaining, ReAct loop, model fallback, bulk embedding, fine-tuning) |
| 📬 [sqs-sns.md](visual-guides/sqs-sns.md) | 22 | SQS and SNS: queue vs topic, message lifecycle, visibility timeout, FIFO groups, fair queues, DLQs and redrive, Lambda in front of Bedrock, filtering, fan-out, troubleshooting, security, and GenAI patterns (async inference, document ingestion) |
| 🗄️ [databases.md](visual-guides/databases.md) | 28 | AWS databases: choosing one, Knowledge Base stores, Multi-AZ vs replicas, Aurora serverless and global, pgvector, Data API vs RDS Proxy, DynamoDB chat history, vectors and Streams, caching (semantic, exact, prompt), Neptune and GraphRAG, text-to-SQL, zero-ETL, security |

## Service deep dives

| File | Written from |
|---|---|
| 🪨 [bedrock.md](service-deep-dives/bedrock.md) | The Amazon Bedrock User Guide |
| λ [lambda.md](service-deep-dives/lambda.md) | The AWS Lambda Developer Guide |
| 🚪 [api-gateway.md](service-deep-dives/api-gateway.md) | The Amazon API Gateway Developer Guide |
| 🔀 [step-functions.md](service-deep-dives/step-functions.md) | The AWS Step Functions Developer Guide |
| 📬 [sqs-sns.md](service-deep-dives/sqs-sns.md) | The Amazon SQS and Amazon SNS Developer Guides, and the SQS / SNS / EventBridge decision guide |
| 🚌 [eventbridge.md](service-deep-dives/eventbridge.md) | The Amazon EventBridge User Guide and the EventBridge Scheduler User Guide |
| 🗄️ [databases.md](service-deep-dives/databases.md) | The official guides for RDS, Aurora, DynamoDB, ElastiCache, MemoryDB, DocumentDB and Neptune, plus the Bedrock Knowledge Bases pages on vector stores |
| 🧠 [sagemaker-ai.md](service-deep-dives/sagemaker-ai.md) | The Amazon SageMaker AI Developer Guide |
| 🔭 [genai-observability.md](service-deep-dives/genai-observability.md) | The Bedrock, AgentCore and CloudWatch guides: metrics, invocation logs, CloudTrail, OpenTelemetry / X-Ray, AgentCore Observability, CloudWatch GenAI Observability |

## What's inside

The notes are a summary written from exam-prep course material and two practice exams. Every section has been checked against the official AWS documentation.

| # | Section | Covers |
|---|---|---|
| 1 | [GenAI Fundamentals & Amazon Bedrock](notes/study-notes.md#1-genai-fundamentals--amazon-bedrock) | Foundation models, Converse vs InvokeModel, endpoints, model access, customization (fine-tuning, distillation, RFT), custom model deployment |
| 2 | [RAG, Knowledge Bases, Chunking & Embeddings](notes/study-notes.md#2-rag-knowledge-bases-chunking--embeddings) | Managed vs customer-managed KBs, chunking strategies, metadata filtering, hybrid search, reranking, embedding models |
| 3 | [Guardrails, Prompt Engineering, Prompt Management & Flows](notes/study-notes.md#3-guardrails-prompt-engineering-prompt-management--flows) | Guardrail filters, tiers and actions, Automated Reasoning checks, prompting techniques, Prompt Management, Flows node types |
| 4 | [Managing Data for GenAI](notes/study-notes.md#4-managing-data-for-genai) | Bedrock Data Automation, Glue, Transcribe, Comprehend, data quality and preparation |
| 5 | [Vector Stores & Databases](notes/study-notes.md#5-vector-stores--databases) | OpenSearch (managed and Serverless), S3 Vectors, Aurora pgvector, DynamoDB vector indexes, Neptune Analytics, sizing rules |
| 6 | [Agentic AI](notes/study-notes.md#6-agentic-ai) | Bedrock Agents (classic), AgentCore (Runtime, Memory, Gateway, Identity, Policy, Evaluations), MCP, Strands, multi-agent patterns |
| 7 | [Amazon Q Business & Amazon Quick](notes/study-notes.md#7-amazon-q-business--amazon-quick) | Enterprise assistants, connectors and ACLs, the move to AWS Quick |
| 8 | [Operational Efficiency & Optimization](notes/study-notes.md#8-operational-efficiency--optimization) | Token efficiency, model selection, service tiers, Provisioned Throughput, batch, prompt and semantic caching, cross-Region inference, prompt routing |
| 9 | [Managing Models with SageMaker AI](notes/study-notes.md#9-managing-models-with-sagemaker-ai) | Deployment options and guardrails, JumpStart vs Bedrock, Clarify, Model Monitor, Feature Store, ML governance |
| 10 | [More Tools for Building AI Apps](notes/study-notes.md#10-more-tools-for-building-ai-apps) | Lambda, API Gateway, AppConfig, Step Functions, EventBridge, SQS/SNS, AppSync, CI/CD |
| 11 | [Governance, Evaluation & QA](notes/study-notes.md#11-governance-evaluation--qa) | ROUGE/BLEU/BERTScore, Bedrock model and RAG evaluations, responsible AI, CloudWatch, CloudTrail, X-Ray |
| 12 | [Security, Identity & Compliance](notes/study-notes.md#12-security-identity--compliance) | IAM, KMS, Macie, PrivateLink, Cognito, WAF, compliance frameworks, the GenAI Security Scoping Matrix |
| 13 | [Other Services You Should Know](notes/study-notes.md#13-other-services-you-should-know) | Analytics, compute, databases, networking and the AWS AI services |
| 14 | [Architectural Decision Cheat Sheet](notes/study-notes.md#14-architectural-decision-cheat-sheet) | "If you see X, pick Y" tables for vector stores, orchestration, compute and API layers |
| 15 | [Numbers to Memorize](notes/study-notes.md#15-numbers-to-memorize) | Limits, defaults and quotas in one table |
| 16 | [Exam Strategy](notes/study-notes.md#16-exam-strategy) | How to read questions and eliminate distractors |
| 17 | [Practice Exam Insights](notes/study-notes.md#17-practice-exam-insights) | API-level details the practice exams tested: exact API, parameter and field names |

⭐ marks topics that come up often.

## Accuracy and currency

- The notes were **checked against the official AWS documentation in December 2026**. Corrections from that check are already in the text.
- AWS changes quickly. Where a service changed after the exam was written, the notes give **both the classic exam answer and the current AWS recommendation**. For example, Amazon Kendra, Amazon Q Business and Bedrock Agents (classic) are now closed to new customers.
- Some figures, such as backoff and connection-pool settings, are course rules of thumb rather than documented AWS values. The notes label them that way.

## Disclaimer

These are personal study notes. They aren't affiliated with or endorsed by Amazon Web Services, and they contain no actual exam questions. Always check the [official exam guide](https://aws.amazon.com/certification/) and the AWS documentation before relying on any detail.
