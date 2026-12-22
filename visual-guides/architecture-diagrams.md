# AIP-C01 Architecture Diagrams

Ten reference architectures for the patterns the practice exams tested most. Each diagram has the exam cues that point to it and the traps to avoid. Details are in [the study notes](../notes/study-notes.md), mostly [section 17](../notes/study-notes.md#17-practice-exam-insights).

The diagrams are Mermaid, so they render directly on GitHub. Each one has a one-line **memory hook** and a PNG copy in [`diagrams/architecture/`](diagrams/architecture/). Numbers on the arrows (1, 2, 3…) follow the main request path; boxes are grouped into the layers you'd draw on a whiteboard.

**Colour key:** ⬜ client · 🟦 API, orchestration and compute · 🟩 Bedrock, AgentCore and models · 🟨 data stores and config · 🟪 security and guardrails · 🩵 monitoring and evaluation · 🟥 trap or failure path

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
    U(["Customers"]) -->|"1"| EDGE
    subgraph EDGE["Edge and API"]
        direction TB
        CF["CloudFront + WAF"] --> APIGW["API Gateway REST API<br/>validators · usage plans"]
        COG["Cognito user pool"] -.->|"JWT"| APIGW
    end
    EDGE -->|"2"| L["Lambda orchestrator<br/>stateless"]
    L -->|"3 · Retrieve<br/>+ metadata filter"| RET
    subgraph RET["Retrieve"]
        direction TB
        KB["Bedrock Knowledge Base"] --> VS[("OpenSearch Serverless<br/>HYBRID search")]
        KB --> RR["Reranker<br/>Amazon Rerank / Cohere"]
    end
    L -->|"4 · Converse<br/>+ guardrailConfig"| GEN
    subgraph GEN["Generate"]
        direction TB
        BR["Bedrock model"] --- GR["Guardrails"]
    end
    L <-->|"session context"| DDB[("DynamoDB<br/>chat history + TTL")]
    classDef cli fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef ai fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef sec fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef obs fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class U cli
    class CF,COG,GR sec
    class APIGW,L ctrl
    class KB,RR,BR ai
    class VS,DDB data
```

> **Hook:** *Edge → API → Lambda → (Retrieve, Generate, Remember). Hybrid + rerank fixes exact codes; DynamoDB TTL keeps the web tier stateless.*

🖼️ [Open as image](diagrams/architecture/01-customer-facing-rag-chatbot.png)

- **Cues:** public users, personal data, "relevance of exact codes is poor", "stateless web tier".
- **Pick:** WAF + CloudFront for public traffic; Cognito when users sign in; `Retrieve` with `overrideSearchType = HYBRID` and reranking when exact IDs rank low; DynamoDB with TTL for session context.
- **Internal version:** drop CloudFront and WAF, pass the user identity to retrieval, and use a Managed KB with document-level permissions (Kendra in older questions).
- **Trap:** `RetrieveAndGenerate` isn't used with Managed KBs; use `Retrieve` or `AgenticRetrieveStream`.

---

## 2. Keeping a Knowledge Base fresh

```mermaid
flowchart TB
    subgraph T["1 · Trigger"]
        direction LR
        SRC[("Source docs in S3<br/>+ file.ext.metadata.json")] -->|"object events"| EB["EventBridge rule<br/>or schedule"] --> SF["Step Functions<br/>or Lambda"]
    end
    subgraph I["2 · Ingest, inside the Knowledge Base"]
        direction LR
        KB["KB data source<br/>chunkingStrategy NONE"] --> CL["Custom transformation Lambda<br/>POST_CHUNKING"] --> EMB["Embedding model<br/>Titan V2"] --> VS[("Vector store")]
        CL <--> TMP[("Intermediate<br/>S3 bucket")]
    end
    subgraph V["3 · Verify before announcing"]
        direction LR
        POLL["Poll GetIngestionJob<br/>until COMPLETE"] --> RT["Retrieve test query<br/>with retries"]
        CW["CloudWatch Logs<br/>ingestion logs"]
    end
    T -->|"StartIngestionJob"| I
    I --> V
    classDef cli fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef ai fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef sec fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef obs fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class EB,SF,POLL,CL ctrl
    class KB,EMB,RT ai
    class SRC,TMP,VS data
    class CW obs
```

> **Hook:** *Trigger → Ingest → Verify. Sync incrementally, chunk your own way at POST_CHUNKING, and test a query before saying it's live.*

🖼️ [Open as image](diagrams/architecture/02-keeping-a-knowledge-base-fresh.png)

- **Cues:** "answers are stale", "no recent ingestion jobs", "add per-chunk metadata", "avoid FM chunking cost".
- **Pick:** incremental `StartIngestionJob` then poll `GetIngestionJob`; a custom Lambda at `POST_CHUNKING` for your own chunks and metadata; sidecar metadata files (<10 KB) for filtering.
- **Traps:** don't recreate data sources or write straight to the vector store. New embeddings can take a few minutes to become queryable, so test before announcing. S3 object tags aren't used for filtering.

---

## 3. Defense in depth for prompts, tools and PII

```mermaid
flowchart LR
    IN(["User prompt"]) --> L1
    subgraph L1["Layer 1 · Front door"]
        direction TB
        APIGW["API Gateway<br/>JSON schema validation · throttling"] --> CMP["Lambda + Comprehend<br/>DetectPiiEntities → redact"]
    end
    subgraph L2["Layer 2 · Input guardrail"]
        direction TB
        AG1["ApplyGuardrail<br/>source = INPUT<br/>Prompt Attack filter"] -->|"GUARDRAIL_INTERVENED"| STOP(["Blocked response"])
    end
    subgraph L3["Layer 3 · Model and tools"]
        direction TB
        BR["Bedrock Converse<br/>with guardrail"] -->|"toolUse"| TOOL["Tool or partner API"] --> AG3["ApplyGuardrail<br/>on the tool result"]
        AG3 -->|"toolResult"| BR
    end
    subgraph L4["Layer 4 · Output guardrail"]
        direction TB
        AG2["ApplyGuardrail<br/>source = OUTPUT · mask PII"] --> OUT(["Response"])
    end
    subgraph L5["Data at rest"]
        direction TB
        S3[("S3 data")] --> MAC["Macie discovery"]
        S3 --> LC["S3 Lifecycle expiration"]
    end
    L1 --> L2
    L2 -->|"passed"| L3
    L3 --> L4
    LOGS["⚠️ Invocation logs and guardrail traces<br/>still hold raw PII: disable or sanitize"]
    L3 -.- LOGS
    LOGS ~~~ L5
    classDef cli fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef ai fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef sec fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef obs fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class IN,OUT,TOOL cli
    class APIGW,CMP ctrl
    class AG1,AG2,AG3,MAC,LC sec
    class BR ai
    class S3 data
    class STOP,LOGS warn
```

> **Hook:** *Guard the door, the input, the tools, the output and the disk. Converse guardrails don't see tool results, and masking doesn't clean the logs.*

🖼️ [Open as image](diagrams/architecture/03-defense-in-depth-for-prompts-tools-and-pii.png)

- **Cues:** prompt injection, jailbreaks, PII in prompts or tool data, retention rules.
- **Pick:** the Prompt Attack content filter (Standard tier, `inputAction = BLOCK`); sensitive information filters with Mask; `ApplyGuardrail` on anything the Converse guardrail doesn't see; Macie for stored S3 data; Lifecycle expiration for retention.
- **Traps:** denied topics and word filters don't stop injection. Converse guardrails don't check tool results. `InvokeModel` needs guardContent tags for the prompt-attack filter. Masking doesn't clean invocation logs. Object Lock prevents deletion, so it's wrong for retention limits.
- **Org-wide enforcement:** IAM condition `bedrock:GuardrailIdentifier` or Organizations Bedrock policies.

---

## 4. Streaming responses through a REST API

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as API Gateway REST API<br/>transfer mode STREAM
    participant L as Lambda<br/>response-streaming URI
    participant B as Bedrock<br/>ConverseStream
    C->>A: POST /chat
    A->>L: AWS_PROXY integration
    L->>B: ConverseStream
    rect rgb(220, 252, 231)
    loop each contentBlockDelta
        B-->>L: token delta
        L-->>A: convert to an SSE frame
        A-->>C: SSE frame
    end
    end
    Note over A: log timeToFirstContent
    Note over B: CloudWatch TimeToFirstToken
```

> **Hook:** *Same REST URL, STREAM mode, Lambda turns each token delta into an SSE frame. Measure time to first token at both ends.*

🖼️ [Open as image](diagrams/architecture/04-streaming-responses-through-a-rest-api.png)

- **Cues:** "keep the REST contract", "no WebSocket", "first token too slow", responses over 10 MB.
- **Pick:** response transfer mode `STREAM` with a Lambda `AWS_PROXY` integration on the response-streaming URI; convert `contentBlockDelta` events into SSE frames. For the lowest time to first token, add latency-optimized inference.
- **Trap:** don't pass Bedrock EventStream events through unchanged.

---

## 5. Step Functions: human approval and long-running GenAI work

```mermaid
flowchart LR
    START(["Start · Standard workflow<br/>TimeoutSeconds set"]) --> IN["Store large input in S3<br/>pass the S3 URI"]
    IN --> PAR
    subgraph PAR["Parallel state"]
        direction TB
        A1["Bedrock InvokeModel<br/>analysis A · Retry on throttling"] ~~~ A2["Bedrock InvokeModel<br/>analysis B · Retry on throttling"]
    end
    PAR --> CH{"Choice:<br/>risk score"}
    CH -->|"low"| DONE(["Succeed"])
    CH -->|"high"| HUM
    subgraph HUM["Human approval · callback pattern"]
        direction TB
        HA["Task .waitForTaskToken<br/>send $$.Task.Token to the portal"] --> PORTAL["Reviewer portal →<br/>API Gateway → Lambda"] --> SEND["SendTaskSuccess /<br/>SendTaskFailure"]
    end
    HUM --> CH2{"Approved?"}
    CH2 -->|"yes"| DONE
    CH2 -->|"no"| FAIL(["Fail"])
    classDef cli fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef ai fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef sec fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef obs fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class START,IN,CH,CH2,HA,SEND ctrl
    class A1,A2 ai
    class PORTAL cli
    class DONE ai
    class FAIL warn
```

> **Hook:** *Standard (not Express) for long or human steps: pause on a task token, resume with SendTaskSuccess. Big payloads go to S3.*

🖼️ [Open as image](diagrams/architecture/05-step-functions-human-approval-and-long-running-genai-work.png)

- **Cues:** days-long work, auditable history, human approval, payloads over 256 KiB, a global timeout.
- **Pick:** **Standard** workflows (Express stops at 5 minutes); a callback task with `.waitForTaskToken`; S3 pointers for big payloads; `TimeoutSeconds` on the state machine; Parallel + Choice + Retry.
- **ReAct loop variant:** Task (model) → Task (tool) → Choice (loop or stop) → Fail on unsafe output, with circuit-breaker state in DynamoDB.
- **Traps:** no polling or activity workers for approvals; Flows aren't for human approval or long waits.

---

## 6. Production agent on AgentCore

```mermaid
flowchart LR
    USER(["App / user"]) -->|"1 · IAM SigV4 or JWT"| RUN
    subgraph RUN["Run"]
        direction TB
        RT["AgentCore Runtime<br/>Strands agent on :8080"] <--> MEM[("AgentCore Memory<br/>actorId · sessionId<br/>user preference strategy")]
    end
    RUN -->|"2 · MCP tool calls"| GOV
    subgraph GOV["Connect and govern"]
        direction TB
        POL["Policy · Cedar, ENFORCE<br/>checks every tool call"] --> GW["AgentCore Gateway"]
        ID["Identity<br/>outbound OAuth / API keys"] --> GW
    end
    GOV -->|"3"| TG
    subgraph TG["Targets"]
        direction TB
        LT["Lambda target<br/>toolSchema · strip target___ prefix"] ~~~ OA["OpenAPI / Smithy target"] ~~~ MKB["Managed KB connector<br/>Retrieve · AgenticRetrieveStream"]
    end
    RUN -.->|"OpenTelemetry"| OB
    subgraph OB["Observe and evaluate"]
        direction TB
        OBS["CloudWatch<br/>GenAI Observability"] --> EV["AgentCore Evaluations<br/>on-demand · batch · online"]
    end
    classDef cli fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef ai fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef sec fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef obs fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class USER cli
    class RT,GW ai
    class MEM data
    class POL,ID sec
    class LT,OA,MKB ctrl
    class OBS,EV obs
```

> **Hook:** *Runtime runs, Memory remembers, Gateway connects, Policy says no, Identity signs in, CloudWatch watches, Evaluations grade.*

🖼️ [Open as image](diagrams/architecture/06-production-agent-on-agentcore.png)

- **Cues:** "any framework", "turn existing APIs into tools", "rules on which tools an agent may call", "agent needs its own OAuth credentials", "remember user preferences across sessions".
- **Pick:** Runtime to host; Gateway to expose Lambda and APIs as MCP tools; Policy (Cedar, deny by default) for tool rules; Identity for outbound credentials; Memory with a user preference strategy, one `sessionId` per chat, and close the session to flush buffered messages; Evaluations batch jobs for agents running outside Runtime.
- **MCP server on Runtime:** streamable HTTP on `0.0.0.0:8000/mcp`; stateful MCP for progress updates and elicitation.
- **Older questions:** Bedrock Agents (classic) with OpenAPI 3.0.0 action groups, `x-requireConfirmation` and `InvokeAgent` with `enableTrace` for audit.

---

## 7. Model switching without client changes

```mermaid
flowchart LR
    C(["Clients"]) --> APIGW["API Gateway<br/>one stable contract"] --> AD["Lambda adapter<br/>normalizes requests<br/>and responses"]
    subgraph CFG["Changed without redeploying"]
        direction TB
        AC["AWS AppConfig<br/>routing rules · failover flags"] ~~~ PM["Prompt Management<br/>prompt version ARN"]
    end
    CFG -.->|"read at runtime"| AD
    AD --> MOD
    subgraph MOD["Models behind the adapter"]
        direction TB
        M1["Model A<br/>Converse + requestMetadata"] ~~~ M2["Model B / inference profile<br/>Converse"] ~~~ M3["OpenAI-compatible API<br/>for apps on an OpenAI SDK"]
    end
    classDef cli fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef ai fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef sec fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef obs fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class C cli
    class APIGW,AD ctrl
    class AC,PM data
    class M1,M2,M3 ai
```

> **Hook:** *Clients see one API; AppConfig and prompt versions decide the model at runtime, so no redeploys.*

🖼️ [Open as image](diagrams/architecture/07-model-switching-without-client-changes.png)

- **Cues:** "switch models or providers without redeploying", "A/B test models", "tag requests by tenant or prompt version".
- **Pick:** AppConfig for routing and failover flags; Converse for one request format; prompt versions as `modelId` with `promptVariables`; `requestMetadata` so tags appear in invocation logs.
- **Traps:** Lambda environment variables and stage variables need redeploys. Prompt routers only route by complexity within one family; for business rules, use Flows Condition nodes or Step Functions Choice states.

---

## 8. Cross-Region inference and private access

```mermaid
flowchart LR
    subgraph VPC["Your VPC · source Region"]
        direction TB
        APP["App / Lambda"] --> VPCE["bedrock-runtime interface endpoint<br/>private DNS · endpoint policy"]
    end
    VPC -->|"modelId = inference profile"| IP["Geographic inference profile<br/>e.g. EU"]
    IP --> DEST
    subgraph DEST["Destination Regions · all must be allowed"]
        direction TB
        R1["eu-west-1"] ~~~ R2["eu-central-1"] ~~~ R3["eu-west-3"]
    end
    SCP["SCP allows every destination Region ·<br/>global profile: aws:RequestedRegion = unspecified"] -.- IP
    CT["CloudTrail<br/>request attribution"] -.- VPC
    classDef cli fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef ai fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef sec fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef obs fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class APP ctrl
    class VPCE,SCP sec
    class IP,R1,R2,R3 ai
    class CT obs
```

> **Hook:** *Stay private with an interface endpoint, spread load with a geographic profile, and let the SCP allow every Region the profile can use.*

🖼️ [Open as image](diagrams/architecture/08-cross-region-inference-and-private-access.png)

- **Cues:** throttling in one Region, data residency, "traffic must not cross the internet".
- **Pick:** a **geographic** profile for residency, **global** only when residency doesn't matter (~10% cheaper); SCPs that allow every destination Region; an interface VPC endpoint with a least-privilege endpoint policy. On-premises: Outposts or Direct Connect into the same endpoint.
- **Traps:** an application inference profile is for cost tagging, not routing. Provisioned Throughput doesn't work with cross-Region inference. Lower `maxTokens` before adding Regions when outputs are small.

---

## 9. Observability and audit

```mermaid
flowchart TB
    subgraph SRC["Sources"]
        direction LR
        APP["API Gateway + Lambda<br/>X-Ray active tracing"] --> BR["Bedrock runtime"]
        KB["Knowledge Base"]
    end
    SRC -->|"invocation logging<br/>in every Region"| LOG
    subgraph LOG["Logs · what was said"]
        direction TB
        CWL["CloudWatch Logs<br/>bodies up to 100 KB"] --> LI["Logs Insights<br/>correlation IDs · sanitized fields"]
        S3L[("S3 large-data delivery")] --> ATH["Athena"] --> QS["Scheduled QuickSight<br/>reports"]
    end
    SRC --> MET
    subgraph MET["Metrics · how it performs"]
        direction TB
        M1["AWS/Bedrock<br/>TimeToFirstToken · InvocationLatency ·<br/>throttles · alarm without ModelId"] ~~~ M2["AWS/Bedrock/KnowledgeBases<br/>+ ingestion logs"] ~~~ M3["Custom metrics<br/>evaluation scores"]
    end
    SRC --> TR
    subgraph TR["Traces · where time goes"]
        XR["X-Ray<br/>Retrieve latency<br/>(no KB latency metric)"]
    end
    SRC -->|"every API call"| AUD
    subgraph AUD["Audit · who did what"]
        direction TB
        CT["CloudTrail"] --> GD["GuardDuty<br/>AI Protection"]
    end
    classDef cli fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef ai fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef sec fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef obs fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class APP ctrl
    class BR,KB ai
    class CWL,LI,ATH,QS,M1,M2,M3,XR obs
    class S3L data
    class CT,GD sec
```

> **Hook:** *Logs = what was said, metrics = how it performs, traces = where time goes, CloudTrail = who did what.*

🖼️ [Open as image](diagrams/architecture/09-observability-and-audit.png)

- **Cues:** "bodies missing from logs", "alarm on all errors", "Retrieve latency", "who used which prompt version", "weekly report for non-technical stakeholders".
- **Pick:** enable invocation logging in every Region with S3 large-data delivery; query metrics without the `ModelId` dimension; X-Ray for KB retrieval latency (there's no KB latency metric); CloudTrail for who-did-what; Athena + QuickSight for reports.
- **Client-side tool calls:** log `toolUseId`, tool name, latency and status in your tool runner, correlated through `requestMetadata` (agent traces only cover `InvokeAgent`).

---

## 10. Evaluation and safe rollout

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        DS[("Prompt dataset JSONL in S3<br/>+ reference responses")] ~~~ EXT["External model responses<br/>bring your own"]
    end
    IN -->|"1"| EJ
    subgraph EJ["Bedrock evaluation jobs"]
        direction TB
        AUTO["Automatic<br/>accuracy · robustness · toxicity"] ~~~ JUDGE["LLM-as-a-judge<br/>generator + evaluator"] ~~~ HUM["Human evaluation<br/>private team · 2 sources"] ~~~ RAG["RAG evaluation<br/>retrieve-only / retrieve-and-generate"]
    end
    EJ -->|"2"| CMP["Price-performance comparison<br/>CountTokens + CloudWatch"]
    CMP -->|"3"| GATE
    subgraph GATE["Validate, then roll out"]
        direction TB
        SYN["CloudWatch Synthetics<br/>canaries"] --> CAN["Canary rollout<br/>CodeDeploy / SageMaker guardrails"]
    end
    GATE -->|"4"| PROD(["Production"])
    classDef cli fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef ai fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef sec fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef obs fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class DS,EXT data
    class AUTO,JUDGE,HUM,RAG ai
    class CMP,SYN obs
    class CAN ctrl
    class PROD cli
```

> **Hook:** *Dataset → evaluate (auto, judge, human, RAG) → compare cost and quality → synthetic check → canary → production.*

🖼️ [Open as image](diagrams/architecture/10-evaluation-and-safe-rollout.png)

- **Cues:** "compare models on our own data", "evaluate a non-Bedrock model", "check fairness", "validate before promotion".
- **Pick:** LLM-as-a-judge for scored quality with explanations; BYO responses for external models (source name must match `modelIdentifier`); BOLD + `Builtin.Stereotyping` for fairness; retrieve-only evaluation with `referenceResponses` for retrieval quality; Synthetics canaries plus a RAG evaluation before promoting; then a canary rollout.
- **Trap:** don't rely on public benchmarks alone.
