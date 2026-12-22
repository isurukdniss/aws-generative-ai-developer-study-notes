# AIP-C01 Architecture Diagrams

Ten reference architectures for the patterns the practice exams tested most. Each diagram has the exam cues that point to it and the traps to avoid. Details are in [the study notes](../notes/study-notes.md), mostly [section 17](../notes/study-notes.md#17-practice-exam-insights).

The diagrams are Mermaid, so they render directly on GitHub.

1. [Customer-facing RAG chatbot](#1-customer-facing-rag-chatbot)
2. [Keeping a Knowledge Base fresh](#2-keeping-a-knowledge-base-fresh)
3. [Defense in depth for prompts, tools and PII](#3-defense-in-depth-for-prompts-tools-and-pii)
4. [Streaming responses through a REST API](#4-streaming-responses-through-a-rest-api)
5. [Step Functions: human approval and long-running GenAI work](#5-step-functions-human-approval-and-long-running-genai-work)
6. [Production agent on AgentCore](#6-production-agent-on-agentcore)
7. [Model switching without client changes](#7-model-switching-without-client-changes)
8. [Cross-Region inference and private access](#8-cross-region-inference-and-private-access)
9. [Observability and audit](#9-observability-and-audit)
10. [Evaluation and safe rollout](#10-evaluation-and-safe-rollout)

---

## 1. Customer-facing RAG chatbot

```mermaid
flowchart LR
    U[Customers] --> CF["CloudFront + WAF"]
    CF --> APIGW["API Gateway REST API<br/>validators, usage plans"]
    APIGW --> L["Lambda orchestrator"]
    L -->|"Retrieve, filter on metadata"| KB["Bedrock Knowledge Base"]
    KB --> VS[("OpenSearch Serverless<br/>HYBRID search")]
    KB --> RR["Reranker<br/>Amazon Rerank / Cohere"]
    L -->|"Converse + guardrailConfig"| BR["Bedrock model"]
    BR --- GR["Guardrails"]
    L --> DDB[("DynamoDB<br/>chat history with TTL")]
    COG["Cognito"] -.->|"JWT"| APIGW
```

- **Cues:** public users, personal data, "relevance of exact codes is poor", "stateless web tier".
- **Pick:** WAF + CloudFront for public traffic; Cognito when users sign in; `Retrieve` with `overrideSearchType = HYBRID` and reranking when exact IDs rank low; DynamoDB with TTL for session context.
- **Internal version:** drop CloudFront and WAF, pass the user identity to retrieval, and use a Managed KB with document-level permissions (Kendra in older questions).
- **Trap:** `RetrieveAndGenerate` isn't used with Managed KBs; use `Retrieve` or `AgenticRetrieveStream`.

---

## 2. Keeping a Knowledge Base fresh

```mermaid
flowchart LR
    SRC["Source docs in S3<br/>+ file.ext.metadata.json"] -->|"object events"| EB["EventBridge<br/>or schedule"]
    EB --> SF["Step Functions / Lambda"]
    SF -->|"StartIngestionJob"| KB["Knowledge Base data source"]
    SF -->|"poll GetIngestionJob<br/>until COMPLETE"| KB
    KB -->|"chunkingStrategy NONE"| CL["Custom transformation Lambda<br/>POST_CHUNKING"]
    CL <--> TMP[("Intermediate S3 bucket")]
    CL --> EMB["Embedding model<br/>Titan V2"]
    EMB --> VS[("Vector store")]
    SF -->|"readiness check with retries"| RT["Retrieve test query"]
    KB -.->|"ingestion logs"| CW["CloudWatch Logs"]
```

- **Cues:** "answers are stale", "no recent ingestion jobs", "add per-chunk metadata", "avoid FM chunking cost".
- **Pick:** incremental `StartIngestionJob` then poll `GetIngestionJob`; a custom Lambda at `POST_CHUNKING` for your own chunks and metadata; sidecar metadata files (<10 KB) for filtering.
- **Traps:** don't recreate data sources or write straight to the vector store. New embeddings can take a few minutes to become queryable, so test before announcing. S3 object tags aren't used for filtering.

---

## 3. Defense in depth for prompts, tools and PII

```mermaid
flowchart TB
    IN["User prompt"] --> APIGW["API Gateway<br/>JSON schema validation, throttling"]
    APIGW --> CMP["Lambda + Comprehend<br/>DetectPiiEntities: redact"]
    CMP --> AG1["ApplyGuardrail<br/>source = INPUT"]
    AG1 -->|"GUARDRAIL_INTERVENED"| STOP["Terminal / blocked response"]
    AG1 --> BR["Bedrock Converse<br/>with guardrail"]
    BR -->|"toolUse"| TOOL["Tool or partner API"]
    TOOL --> AG3["ApplyGuardrail on tool result"]
    AG3 --> BR
    BR --> AG2["ApplyGuardrail<br/>source = OUTPUT<br/>mask PII"]
    AG2 --> OUT["Response"]
    S3[("S3 data")] --> MAC["Macie discovery"]
    S3 --> LC["S3 Lifecycle expiration"]
    BR -.-> LOGS["⚠️ Invocation logs and guardrail traces<br/>still hold raw PII: disable or sanitize"]
```

- **Cues:** prompt injection, jailbreaks, PII in prompts or tool data, retention rules.
- **Pick:** the Prompt Attack content filter (Standard tier, `inputAction = BLOCK`); sensitive information filters with Mask; `ApplyGuardrail` on anything the Converse guardrail doesn't see; Macie for stored S3 data; Lifecycle expiration for retention.
- **Traps:** denied topics and word filters don't stop injection. Converse guardrails don't check tool results. `InvokeModel` needs guardContent tags for the prompt-attack filter. Masking doesn't clean invocation logs. Object Lock prevents deletion, so it's wrong for retention limits.
- **Org-wide enforcement:** IAM condition `bedrock:GuardrailIdentifier` or Organizations Bedrock policies.

---

## 4. Streaming responses through a REST API

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Gateway REST API<br/>transfer mode STREAM
    participant L as Lambda<br/>/response-streaming-invocations
    participant B as Bedrock ConverseStream
    C->>A: POST /chat
    A->>L: AWS_PROXY integration
    L->>B: ConverseStream
    loop each contentBlockDelta
        B-->>L: token delta
        L-->>A: SSE frame
        A-->>C: SSE frame
    end
    Note over A: log timeToFirstContent
    Note over B: CloudWatch TimeToFirstToken
```

- **Cues:** "keep the REST contract", "no WebSocket", "first token too slow", responses over 10 MB.
- **Pick:** response transfer mode `STREAM` with a Lambda `AWS_PROXY` integration on the response-streaming URI; convert `contentBlockDelta` events into SSE frames. For the lowest time to first token, add latency-optimized inference.
- **Trap:** don't pass Bedrock EventStream events through unchanged.

---

## 5. Step Functions: human approval and long-running GenAI work

```mermaid
flowchart TB
    START(["Start: Standard workflow<br/>TimeoutSeconds set"]) --> IN["Store large input in S3<br/>pass S3Uri"]
    IN --> P{{"Parallel"}}
    P --> A1["Bedrock InvokeModel<br/>analysis A"]
    P --> A2["Bedrock InvokeModel<br/>analysis B"]
    A1 --> CH{"Choice: risk score"}
    A2 --> CH
    CH -->|"low"| DONE(["Succeed"])
    CH -->|"high"| HA["Task .waitForTaskToken<br/>send $$.Task.Token to portal"]
    HA --> PORTAL["Reviewer portal → API Gateway → Lambda<br/>SendTaskSuccess / SendTaskFailure"]
    PORTAL --> CH2{"Approved?"}
    CH2 -->|"yes"| DONE
    CH2 -->|"no"| FAIL(["Fail"])
    A1 -.->|"Retry on throttling"| A1
```

- **Cues:** days-long work, auditable history, human approval, payloads over 256 KiB, a global timeout.
- **Pick:** **Standard** workflows (Express stops at 5 minutes); a callback task with `.waitForTaskToken`; S3 pointers for big payloads; `TimeoutSeconds` on the state machine; Parallel + Choice + Retry.
- **ReAct loop variant:** Task (model) → Task (tool) → Choice (loop or stop) → Fail on unsafe output, with circuit-breaker state in DynamoDB.
- **Traps:** no polling or activity workers for approvals; Flows aren't for human approval or long waits.

---

## 6. Production agent on AgentCore

```mermaid
flowchart LR
    USER["App / user"] -->|"IAM SigV4 or JWT"| RT["AgentCore Runtime<br/>Strands agent on :8080"]
    RT <--> MEM[("AgentCore Memory<br/>actorId, sessionId<br/>user preference strategy")]
    RT -->|"MCP"| GW["AgentCore Gateway"]
    POL["AgentCore Policy<br/>Cedar, ENFORCE"] -.->|"checks every tool call"| GW
    GW --> LT["Lambda target<br/>toolSchema, strip target___ prefix"]
    GW --> OA["OpenAPI / Smithy target"]
    GW --> MKB["Managed KB connector<br/>Retrieve, AgenticRetrieveStream"]
    ID["AgentCore Identity<br/>outbound OAuth / API keys"] -.-> OA
    RT -.->|"OpenTelemetry"| OBS["CloudWatch GenAI Observability"]
    OBS --> EV["AgentCore Evaluations<br/>on-demand, batch, online"]
```

- **Cues:** "any framework", "turn existing APIs into tools", "rules on which tools an agent may call", "agent needs its own OAuth credentials", "remember user preferences across sessions".
- **Pick:** Runtime to host; Gateway to expose Lambda and APIs as MCP tools; Policy (Cedar, deny by default) for tool rules; Identity for outbound credentials; Memory with a user preference strategy, one `sessionId` per chat, and close the session to flush buffered messages; Evaluations batch jobs for agents running outside Runtime.
- **MCP server on Runtime:** streamable HTTP on `0.0.0.0:8000/mcp`; stateful MCP for progress updates and elicitation.
- **Older questions:** Bedrock Agents (classic) with OpenAPI 3.0.0 action groups, `x-requireConfirmation` and `InvokeAgent` with `enableTrace` for audit.

---

## 7. Model switching without client changes

```mermaid
flowchart LR
    C["Clients"] --> APIGW["API Gateway"]
    APIGW --> AD["Lambda adapter<br/>normalizes requests and responses"]
    AC["AWS AppConfig<br/>routing rules, failover flags"] -.->|"fetched at runtime"| AD
    PM["Prompt Management<br/>prompt version ARN"] -.-> AD
    AD -->|"Converse + requestMetadata"| M1["Model A"]
    AD -->|"Converse"| M2["Model B / inference profile"]
    AD -->|"OpenAI-compatible API"| M3["App using an OpenAI SDK"]
```

- **Cues:** "switch models or providers without redeploying", "A/B test models", "tag requests by tenant or prompt version".
- **Pick:** AppConfig for routing and failover flags; Converse for one request format; prompt versions as `modelId` with `promptVariables`; `requestMetadata` so tags appear in invocation logs.
- **Traps:** Lambda environment variables and stage variables need redeploys. Prompt routers only route by complexity within one family; for business rules, use Flows Condition nodes or Step Functions Choice states.

---

## 8. Cross-Region inference and private access

```mermaid
flowchart LR
    subgraph VPC["Your VPC (source Region)"]
        APP["App / Lambda"] --> VPCE["bedrock-runtime interface endpoint<br/>private DNS + endpoint policy"]
    end
    VPCE --> IP["Inference profile<br/>passed as modelId"]
    IP -->|"geographic, e.g. EU"| R1["eu-west-1"]
    IP --> R2["eu-central-1"]
    IP --> R3["eu-west-3"]
    SCP["SCP allows every destination Region<br/>global profile: aws:RequestedRegion = unspecified"] -.-> IP
    VPCE -.-> CT["CloudTrail<br/>request attribution"]
```

- **Cues:** throttling in one Region, data residency, "traffic must not cross the internet".
- **Pick:** a **geographic** profile for residency, **global** only when residency doesn't matter (~10% cheaper); SCPs that allow every destination Region; an interface VPC endpoint with a least-privilege endpoint policy. On-premises: Outposts or Direct Connect into the same endpoint.
- **Traps:** an application inference profile is for cost tagging, not routing. Provisioned Throughput doesn't work with cross-Region inference. Lower `maxTokens` before adding Regions when outputs are small.

---

## 9. Observability and audit

```mermaid
flowchart TB
    APP["API Gateway + Lambda<br/>X-Ray active tracing"] --> BR["Bedrock runtime"]
    BR -->|"invocation logging, per Region"| CWL["CloudWatch Logs<br/>bodies up to 100 KB"]
    BR -->|"large bodies and images"| S3L[("S3 large-data delivery")]
    BR --> MET["CloudWatch AWS/Bedrock metrics<br/>TimeToFirstToken, InvocationLatency,<br/>throttles, errors without ModelId"]
    KB["Knowledge Base"] --> KBM["AWS/Bedrock/KnowledgeBases metrics<br/>+ ingestion logs"]
    APP --> XR["X-Ray traces<br/>Retrieve latency"]
    APP -->|"scores as custom metrics"| MET
    API["All Bedrock API calls"] --> CT["CloudTrail"]
    CT --> GD["GuardDuty AI Protection"]
    S3L --> ATH["Athena"] --> QS["Scheduled QuickSight reports"]
    CWL --> LI["Logs Insights<br/>correlation IDs, sanitized fields"]
```

- **Cues:** "bodies missing from logs", "alarm on all errors", "Retrieve latency", "who used which prompt version", "weekly report for non-technical stakeholders".
- **Pick:** enable invocation logging in every Region with S3 large-data delivery; query metrics without the `ModelId` dimension; X-Ray for KB retrieval latency (there's no KB latency metric); CloudTrail for who-did-what; Athena + QuickSight for reports.
- **Client-side tool calls:** log `toolUseId`, tool name, latency and status in your tool runner, correlated through `requestMetadata` (agent traces only cover `InvokeAgent`).

---

## 10. Evaluation and safe rollout

```mermaid
flowchart LR
    DS[("Prompt dataset JSONL in S3<br/>+ reference responses")] --> EJ["Bedrock evaluation jobs"]
    EJ --> AUTO["Automatic<br/>accuracy, robustness, toxicity"]
    EJ --> JUDGE["LLM-as-a-judge<br/>generator + evaluator"]
    EJ --> HUM["Human evaluation<br/>private team, 2 sources"]
    EJ --> RAG["RAG evaluation<br/>retrieve-only / retrieve-and-generate"]
    EXT["External model responses<br/>bring your own"] --> EJ
    AUTO & JUDGE & HUM & RAG --> CMP["Price-performance comparison<br/>CountTokens + CloudWatch"]
    CMP --> CAN["Canary rollout<br/>CodeDeploy / SageMaker guardrails"]
    SYN["CloudWatch Synthetics canaries"] --> CAN
    CAN --> PROD["Production"]
```

- **Cues:** "compare models on our own data", "evaluate a non-Bedrock model", "check fairness", "validate before promotion".
- **Pick:** LLM-as-a-judge for scored quality with explanations; BYO responses for external models (source name must match `modelIdentifier`); BOLD + `Builtin.Stereotyping` for fairness; retrieve-only evaluation with `referenceResponses` for retrieval quality; Synthetics canaries plus a RAG evaluation before promoting; then a canary rollout.
- **Trap:** don't rely on public benchmarks alone.
