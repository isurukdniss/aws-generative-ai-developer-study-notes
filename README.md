# AWS Certified Generative AI Developer – Professional (AIP-C01) Study Notes

Condensed study notes for the **AWS Certified Generative AI Developer – Professional (AIP-C01)** exam:

👉 **[AIP-C01_Study_Notes.md](AIP-C01_Study_Notes.md)**: the full notes

⚡ **[AIP-C01_Short_Notes.md](AIP-C01_Short_Notes.md)**: a short revision sheet for the days before the exam

🃏 **[AIP-C01_Flashcards.md](AIP-C01_Flashcards.md)**: 166 flashcards (also as [CSV for Anki](AIP-C01_Flashcards.csv))

🏗️ **[AIP-C01_Architecture_Diagrams.md](AIP-C01_Architecture_Diagrams.md)**: 10 reference architectures for the patterns the practice exams tested most

🖼️ **[AIP-C01_Bedrock_Visual_Guide.md](AIP-C01_Bedrock_Visual_Guide.md)**: 28 diagrams covering everything the notes say about Amazon Bedrock (APIs, customization, Knowledge Bases, Guardrails, caching, inference options, AgentCore, monitoring), each with a one-line memory hook; PNG copies in [diagrams/bedrock](diagrams/bedrock/)

🧪 **[AIP-C01_SageMaker_Visual_Guide.md](AIP-C01_SageMaker_Visual_Guide.md)**: 27 diagrams covering everything the notes say about SageMaker AI (data prep, inference options, deployment guardrails, LLM hosting and scaling, Model Registry and MLOps, Clarify/Model Monitor/A2I with their replacements, governance), each with a memory hook; PNG copies in [diagrams/sagemaker](diagrams/sagemaker/)

🔐 **[AIP-C01_Security_Governance_Visual_Guide.md](AIP-C01_Security_Governance_Visual_Guide.md)**: 29 diagrams on security and governance (shared responsibility, scoping matrix, defense in depth, prompt attacks, PII pipeline, identity, model access control, KMS, private networking, audit and compliance, responsible AI, safeguarded agents), each with a memory hook; PNG copies in [diagrams/security](diagrams/security/)

📚 **[AIP-C01_Knowledge_Bases_Vector_Stores_Visual_Guide.md](AIP-C01_Knowledge_Bases_Vector_Stores_Visual_Guide.md)**: 32 diagrams on RAG, Bedrock Knowledge Bases and vector stores (KB types, ingestion, chunking, metadata, embeddings, retrieval APIs, retrieval fixes, evaluation, choosing a store, HNSW, OpenSearch sizing, S3 Vectors, pgvector, DynamoDB vectors), each with a memory hook; PNG copies in [diagrams/kb-vector](diagrams/kb-vector/)

🧩 **[AIP-C01_GenAI_Architecture_Patterns_Visual_Guide.md](AIP-C01_GenAI_Architecture_Patterns_Visual_Guide.md)**: 32 diagrams of GenAI architecture patterns and the AWS tools that build them (the AWS GenAI stack, agency levels, adaptation ladder, RAG and hosting choices, tool use and MCP, memory, the five LLM workflows and their event-driven versions, specialized agents, model coordination, caching, resilience, sync vs async, inference options), checked against AWS Prescriptive Guidance and the AWS decision guide; PNG copies in [diagrams/patterns](diagrams/patterns/)

λ **[AWS_Lambda_Notes.md](AWS_Lambda_Notes.md)**: a deep dive on AWS Lambda, written from the Lambda Developer Guide

🚪 **[AWS_API_Gateway_Notes.md](AWS_API_Gateway_Notes.md)**: a deep dive on Amazon API Gateway, written from the API Gateway Developer Guide

🔀 **[AWS_Step_Functions_Notes.md](AWS_Step_Functions_Notes.md)**: a deep dive on AWS Step Functions, written from the Step Functions Developer Guide

🔭 **[AWS_GenAI_Observability_Notes.md](AWS_GenAI_Observability_Notes.md)**: a deep dive on monitoring, tracing, logging, auditing and evaluating GenAI workloads (Bedrock metrics and logs, CloudTrail, OpenTelemetry/X-Ray, AgentCore Observability, CloudWatch GenAI Observability), written from the Bedrock, AgentCore and CloudWatch guides

🗺️ **[AIP-C01_Exam_Guide_Coverage.md](AIP-C01_Exam_Guide_Coverage.md)**: every task in the official exam guide mapped to these notes, with gap-filler notes, in-scope services to know and out-of-scope services to rule out

## What's inside

The notes are a summary written from exam-prep course material and two practice exams. Every section has been checked against the official AWS documentation.

| # | Section | Covers |
|---|---|---|
| 1 | [GenAI Fundamentals & Amazon Bedrock](AIP-C01_Study_Notes.md#1-genai-fundamentals--amazon-bedrock) | Foundation models, Converse vs InvokeModel, endpoints, model access, customization (fine-tuning, distillation, RFT), custom model deployment |
| 2 | [RAG, Knowledge Bases, Chunking & Embeddings](AIP-C01_Study_Notes.md#2-rag-knowledge-bases-chunking--embeddings) | Managed vs customer-managed KBs, chunking strategies, metadata filtering, hybrid search, reranking, embedding models |
| 3 | [Guardrails, Prompt Engineering, Prompt Management & Flows](AIP-C01_Study_Notes.md#3-guardrails-prompt-engineering-prompt-management--flows) | Guardrail filters, tiers and actions, Automated Reasoning checks, prompting techniques, Prompt Management, Flows node types |
| 4 | [Managing Data for GenAI](AIP-C01_Study_Notes.md#4-managing-data-for-genai) | Bedrock Data Automation, Glue, Transcribe, Comprehend, data quality and preparation |
| 5 | [Vector Stores & Databases](AIP-C01_Study_Notes.md#5-vector-stores--databases) | OpenSearch (managed and Serverless), S3 Vectors, Aurora pgvector, DynamoDB vector indexes, Neptune Analytics, sizing rules |
| 6 | [Agentic AI](AIP-C01_Study_Notes.md#6-agentic-ai) | Bedrock Agents (classic), AgentCore (Runtime, Memory, Gateway, Identity, Policy, Evaluations), MCP, Strands, multi-agent patterns |
| 7 | [Amazon Q Business & Amazon Quick](AIP-C01_Study_Notes.md#7-amazon-q-business--amazon-quick) | Enterprise assistants, connectors and ACLs, the move to AWS Quick |
| 8 | [Operational Efficiency & Optimization](AIP-C01_Study_Notes.md#8-operational-efficiency--optimization) | Token efficiency, model selection, service tiers, Provisioned Throughput, batch, prompt and semantic caching, cross-Region inference, prompt routing |
| 9 | [Managing Models with SageMaker AI](AIP-C01_Study_Notes.md#9-managing-models-with-sagemaker-ai) | Deployment options and guardrails, JumpStart vs Bedrock, Clarify, Model Monitor, Feature Store, ML governance |
| 10 | [More Tools for Building AI Apps](AIP-C01_Study_Notes.md#10-more-tools-for-building-ai-apps) | Lambda, API Gateway, AppConfig, Step Functions, EventBridge, SQS/SNS, AppSync, CI/CD |
| 11 | [Governance, Evaluation & QA](AIP-C01_Study_Notes.md#11-governance-evaluation--qa) | ROUGE/BLEU/BERTScore, Bedrock model and RAG evaluations, responsible AI, CloudWatch, CloudTrail, X-Ray |
| 12 | [Security, Identity & Compliance](AIP-C01_Study_Notes.md#12-security-identity--compliance) | IAM, KMS, Macie, PrivateLink, Cognito, WAF, compliance frameworks, the GenAI Security Scoping Matrix |
| 13 | [Other Services You Should Know](AIP-C01_Study_Notes.md#13-other-services-you-should-know) | Analytics, compute, databases, networking and the AWS AI services |
| 14 | [Architectural Decision Cheat Sheet](AIP-C01_Study_Notes.md#14-architectural-decision-cheat-sheet) | "If you see X, pick Y" tables for vector stores, orchestration, compute and API layers |
| 15 | [Numbers to Memorize](AIP-C01_Study_Notes.md#15-numbers-to-memorize) | Limits, defaults and quotas in one table |
| 16 | [Exam Strategy](AIP-C01_Study_Notes.md#16-exam-strategy) | How to read questions and eliminate distractors |
| 17 | [Practice Exam Insights](AIP-C01_Study_Notes.md#17-practice-exam-insights) | API-level details the practice exams tested: exact API, parameter and field names |

⭐ marks topics that come up often.

## Accuracy and currency

- The notes were **checked against the official AWS documentation in December 2026**. Corrections from that check are already in the text.
- AWS changes quickly. Where a service changed after the exam was written, the notes give **both the classic exam answer and the current AWS recommendation**. For example, Amazon Kendra, Amazon Q Business and Bedrock Agents (classic) are now closed to new customers.
- Some figures, such as backoff and connection-pool settings, are course rules of thumb rather than documented AWS values. The notes label them that way.

## Disclaimer

These are personal study notes. They aren't affiliated with or endorsed by Amazon Web Services, and they contain no actual exam questions. Always check the [official exam guide](https://aws.amazon.com/certification/) and the AWS documentation before relying on any detail.
