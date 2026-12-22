# Amazon Bedrock Visual Guide

Pictures of everything the [study notes](../notes/study-notes.md) cover about Amazon Bedrock. Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/bedrock/`](diagrams/bedrock/) for offline study or printing.

**Colour key used throughout:** 🟦 control plane / setup · 🟩 runtime / recommended · 🟨 option to weigh · 🟥 limit, trap or legacy

---

## Contents

**Core**
1. [Bedrock at a glance](#1-bedrock-at-a-glance)
2. [The endpoints](#2-the-endpoints)
3. [Which runtime API?](#3-which-runtime-api)
4. [Anatomy of a Converse request](#4-anatomy-of-a-converse-request)
5. [Inference parameters: Top P in one picture](#5-inference-parameters-top-p-in-one-picture)

**Customization**

6. [The model adaptation ladder](#6-the-model-adaptation-ladder)
7. [Customization methods and how to serve the result](#7-customization-methods-and-how-to-serve-the-result)
8. [Distillation: teacher → student](#8-distillation-teacher--student)
9. [Model lifecycle](#9-model-lifecycle)

**Knowledge Bases and RAG**

10. [Knowledge Base: ingestion and query](#10-knowledge-base-ingestion-and-query)
11. [Managed vs customer-managed Knowledge Base](#11-managed-vs-customer-managed-knowledge-base)
12. [Choosing a chunking strategy](#12-choosing-a-chunking-strategy)
13. [The retrieval funnel](#13-the-retrieval-funnel)
14. [Which retrieval API?](#14-which-retrieval-api)
15. [Embedding dimensions](#15-embedding-dimensions)

**Safety and prompts**

16. [Guardrails: the six policies](#16-guardrails-the-six-policies)
17. [Where guardrails attach, and what they miss](#17-where-guardrails-attach-and-what-they-miss)
18. [Prompt Management and Flows](#18-prompt-management-and-flows)

**Cost, speed and scale**

19. [Prompt caching](#19-prompt-caching)
20. [Cost and capacity options](#20-cost-and-capacity-options)
21. [Cross-Region inference](#21-cross-region-inference)
22. [Intelligent Prompt Routing](#22-intelligent-prompt-routing)

**Data, quality, agents and operations**

23. [Bedrock Data Automation](#23-bedrock-data-automation)
24. [Bedrock evaluations](#24-bedrock-evaluations)
25. [AgentCore building blocks](#25-agentcore-building-blocks)
26. [Bedrock Agents Classic: one request](#26-bedrock-agents-classic-one-request)
27. [Monitoring and audit](#27-monitoring-and-audit)
28. [Security around Bedrock](#28-security-around-bedrock)

---

## 1. Bedrock at a glance

```mermaid
mindmap
  root((Amazon Bedrock))
    Models
      Serverless API for FMs
      Amazon Nova and Titan
      Claude, Llama, Mistral, Cohere and more
      Access on by default
      Marketplace subscription on first call
    Inference
      Converse and ConverseStream
      InvokeModel
      StartAsyncInvoke
      Batch inference
      CountTokens
    Customization
      Fine-tuning
      Reinforcement fine-tuning
      Distillation
      Custom Model Import
    Knowledge Bases
      Managed or customer-managed
      Chunking and embeddings
      Retrieve and RetrieveAndGenerate
      Reranking
    Safety
      Guardrails
      Automated Reasoning
      ApplyGuardrail
    Prompts
      Prompt Management
      Flows
      Prompt optimization
    Scale and cost
      Service tiers
      Provisioned Throughput
      Cross-Region inference
      Prompt caching
      Prompt routing
    Data
      Bedrock Data Automation
    Quality
      Model evaluation
      RAG evaluation
    Agents
      AgentCore
      Agents Classic - closed to new customers
```

> **Hook:** *Models in, answers out — everything else makes the answers grounded, safe, cheap or agentic.*

🖼️ [Open as image](diagrams/bedrock/01-bedrock-at-a-glance.png)

---

## 2. The endpoints

```mermaid
flowchart LR
    App(["Your app"])

    subgraph CP["🟦 Control plane: build and manage"]
        B["bedrock<br/>models, customization,<br/>guardrails, PT"]
        BA["bedrock-agent<br/>create agents, KBs,<br/>prompts, flows"]
        BDA["bedrock-data-automation<br/>projects, blueprints"]
    end

    subgraph RP["🟩 Runtime: call at request time"]
        BR["bedrock-runtime<br/>Converse · ConverseStream<br/>InvokeModel · CountTokens<br/>+ OpenAI / Anthropic-compatible APIs"]
        BAR["bedrock-agent-runtime<br/>InvokeAgent · Retrieve<br/>RetrieveAndGenerate · InvokeFlow"]
        BDAR["bedrock-data-automation-runtime<br/>InvokeDataAutomation(Async)"]
        BM["bedrock-mantle<br/>OpenAI / Anthropic APIs only<br/>server-side tools, Projects"]
    end

    App --> BR
    App --> BAR
    App --> BDAR
    App -.only for mantle-only features.-> BM
    App -.setup.-> CP

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class B,BA,BDA ctrl
    class BR,BAR,BDAR run
    class BM warn
```

> **Hook:** *"-runtime" = call it per request; no suffix = set it up once. Agents and KBs live on "-agent-runtime".*

🖼️ [Open as image](diagrams/bedrock/02-the-endpoints.png)

---

## 3. Which runtime API?

```mermaid
flowchart TD
    Q{"What do you need?"}
    Q -->|"Chat, multi-turn, tools,<br/>guardrails, any chat model"| C["🟩 Converse<br/>(ConverseStream for live text)"]
    Q -->|"Embeddings, image generation,<br/>model-specific body"| I["InvokeModel<br/>native JSON per model"]
    Q -->|"Job takes minutes,<br/>output to S3"| A["StartAsyncInvoke<br/>poll invocationArn"]
    Q -->|"Thousands of prompts,<br/>not urgent"| BT["Batch inference<br/>JSONL in S3, ~50% cheaper"]
    Q -->|"Cost before calling"| CT["CountTokens<br/>free, model-accurate"]
    Q -->|"App already uses OpenAI SDK"| O["OpenAI-compatible API<br/>on bedrock-runtime"]
    C --> P1["IAM: bedrock:InvokeModel<br/>(Stream: InvokeModelWithResponseStream)"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class C run
    class I,A,BT,CT,O opt
    class P1 ctrl
```

> **Hook:** *Converse for conversation, Invoke for the odd ones, Async for slow, Batch for bulk.*

🖼️ [Open as image](diagrams/bedrock/03-which-runtime-api.png)

---

## 4. Anatomy of a Converse request

```mermaid
flowchart LR
    subgraph ID["modelId — the only required field"]
        M1["Base model ID"]
        M2["Inference profile<br/>(cross-Region)"]
        M3["Prompt version ARN<br/>+ promptVariables"]
        M4["Provisioned Throughput ARN"]
        M5["Custom model deployment ARN"]
        M6["Prompt router ARN"]
    end

    subgraph BODY["Optional body"]
        F1["messages · system"]
        F2["inferenceConfig<br/>maxTokens · temperature · topP · stopSequences"]
        F3["additionalModelRequestFields<br/>e.g. top_k — anything model-specific"]
        F4["toolConfig · guardrailConfig"]
        F5["outputConfig (structured output)<br/>performanceConfig (latency)<br/>serviceTier"]
        F6["requestMetadata<br/>≤ 16 tags → invocation logs"]
    end

    ID --> R(("Converse")) 
    BODY --> R
    R --> OUT["output.message<br/>stopReason · usage tokens<br/>cache read/write counts"]

    T1["🟥 top_k inside inferenceConfig<br/>= HTTP 400"]:::warn
    F2 -.- T1

    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class R,OUT run
```

> **Hook:** *Common knobs in inferenceConfig, model-specific knobs in additionalModelRequestFields, tags in requestMetadata.*

🖼️ [Open as image](diagrams/bedrock/04-anatomy-of-a-converse-request.png)

---

## 5. Inference parameters: Top P in one picture

```mermaid
flowchart TB
    P["Next-token candidates<br/>horses 0.7 · zebras 0.2 · unicorns 0.1"]
    P --> T7["Top P = 0.7<br/>keeps: horses"]
    P --> T9["Top P = 0.9<br/>keeps: horses + zebras"]
    P --> T1["Top K = 1<br/>keeps: horses"]
    T7 ~~~ K1
    subgraph KNOBS["The knobs"]
        K1["Temperature<br/>low = factual<br/>high = creative"]
        K2["Top K<br/>keep the K most<br/>likely tokens"]
        K3["Top P<br/>keep tokens until<br/>cumulative P"]
        K4["Max tokens<br/>caps length,<br/>cost, latency"]
        K5["Stop sequences<br/>end generation<br/>early"]
    end
    T9 ~~~ K3
    T1 ~~~ K5

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class T7,T9,T1 run
    class P opt
```

> **Hook:** *Temperature = how adventurous; Top K = how many; Top P = how much probability. Tune one of temperature/Top P, not both to the max.*

🖼️ [Open as image](diagrams/bedrock/05-inference-parameters-top-p-in-one-picture.png)

---

## 6. The model adaptation ladder

```mermaid
flowchart LR
    A["1 · Prompt engineering<br/>no data, minutes"] --> B["2 · RAG<br/>your documents, no training"]
    B --> C["3 · Distillation<br/>prompts → teacher answers"]
    C --> D["4 · Fine-tuning<br/>labeled pairs"]
    D --> E["5 · Continued pre-training<br/>unlabeled text (legacy)"]

    classDef c1 fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef c2 fill:#ecfccb,stroke:#4d7c0f,color:#365314
    classDef c3 fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef c4 fill:#ffedd5,stroke:#c2410c,color:#7c2d12
    classDef c5 fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A c1
    class B c2
    class C c3
    class D c4
    class E c5
```

> **Hook:** *Climb only as high as you must — each rung costs more time and money. New facts → RAG; new style or task → fine-tune.*

🖼️ [Open as image](diagrams/bedrock/06-the-model-adaptation-ladder.png)

---

## 7. Customization methods and how to serve the result

```mermaid
flowchart TD
    subgraph HOW["How the model learns"]
        SFT["Supervised fine-tuning<br/>labeled JSONL: prompt/completion<br/>or Converse messages"]
        RFT["Reinforcement fine-tuning<br/>reward functions: Lambda grader<br/>or model-as-judge"]
        DIS["Distillation<br/>teacher answers train a student<br/>(prompts or invocation logs)"]
        CPT["Continued pre-training<br/>unlabeled text — legacy"]
        IMP["Custom Model Import<br/>weights trained elsewhere,<br/>e.g. SageMaker"]
    end

    CM(["Custom model"])
    SFT --> CM
    RFT --> CM
    DIS --> CM
    CPT --> CM
    IMP --> SV

    CM --> PT["Provisioned Throughput<br/>model units · hourly<br/>none / 1 / 6-month commitment"]
    CM --> OD["🟩 On-demand custom model deployment<br/>pay per use (Nova, Llama 3.3 70B bases)"]
    SV["Serverless on Bedrock"]

    PRIV["🟥 Sensitive training data → VPC + PrivateLink"]:::warn
    SFT -.- PRIV

    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class OD,SV run
    class PT opt
    class CPT warn
```

> **Hook:** *Labels → SFT · Scores → RFT · Big model's answers → Distillation. "Custom models always need PT" is out of date.*

🖼️ [Open as image](diagrams/bedrock/07-customization-methods-and-how-to-serve-the-result.png)

---

## 8. Distillation: teacher → student

```mermaid
flowchart LR
    subgraph NOVA["Amazon Nova"]
        NP["Nova Premier"] --> S1["Nova Pro · Lite · Micro"]
        NPR["Nova Pro"] --> S2["Nova Lite · Micro"]
    end
    subgraph LLAMA["Meta Llama"]
        L405["Llama 3.1 405B"] --> S3["Llama 3.1 8B / 70B<br/>3.2 1B · 3.3 70B"]
        L70["Llama 3.1 70B<br/>or 3.3 70B"] --> S4["Llama 3.1 8B<br/>3.2 1B · 3.2 3B"]
    end
    X["🟥 Anthropic: no distillation"]

    classDef teacher fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef student fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class NP,NPR,L405,L70 teacher
    class S1,S2,S3,S4 student
    class X warn
```

> **Hook:** *Same family, big to small: near-teacher accuracy at student price and latency.*

🖼️ [Open as image](diagrams/bedrock/08-distillation-teacher-student.png)

---

## 9. Model lifecycle

```mermaid
%%{init: {"themeVariables": {"cScale0": "#16a34a", "cScaleLabel0": "#ffffff", "cScale1": "#ca8a04", "cScaleLabel1": "#ffffff", "cScale2": "#dc2626", "cScaleLabel2": "#ffffff"}}}%%
timeline
    title A Bedrock model's life
    Active : Fully supported
           : Pick models here
    Legacy : Notice period, usually 6 months, some 45 days
           : LegacyModelInvocations metric finds callers
           : Evaluate and switch to a replacement
    End-of-Life : Calls fail
                : Model card shows EOL no sooner than date
```

> **Hook:** *Active → Legacy → EOL. Keep model IDs in config (AppConfig), never hard-coded.*

🖼️ [Open as image](diagrams/bedrock/09-model-lifecycle.png)

---

## 10. Knowledge Base: ingestion and query

```mermaid
flowchart TB
    H1["🟦 INGESTION<br/>StartIngestionJob (incremental)"] --> S3
    S3[("S3 / SharePoint /<br/>Confluence / web")] --> PARSE["Parse<br/>default · FM parser · BDA"]
    PARSE --> CH["Chunk"]
    CH --> EMB["Embed<br/>Titan · Cohere · Nova"]
    META["file.pdf.metadata.json<br/>(filter attributes)"] -.-> VS
    EMB --> VS[("Vector store")]

    H2["🟩 QUERY"] --> U
    U(["User question"]) --> QE["Embed query<br/>(same model)"]
    QE --> SR["Vector / hybrid search"]
    VS --> SR
    SR --> RR["Rerank"]
    RR --> GEN["FM generates answer<br/>with citations"]
    GEN --> ANS(["Answer + sources"])

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef head fill:#ffffff,stroke:#ffffff,font-weight:bold
    class PARSE,CH,EMB ctrl
    class QE,SR,RR,GEN run
    class H1,H2 head
```

> **Hook:** *Parse → chunk → embed → store; then embed → search → rerank → generate. Same embedding model on both sides.*

🖼️ [Open as image](diagrams/bedrock/10-knowledge-base-ingestion-and-query.png)

---

## 11. Managed vs customer-managed Knowledge Base

```mermaid
flowchart TB
    subgraph M["🟩 Managed KB — recommended"]
        M1["AWS runs storage, indexing, retrieval"]
        M2["Many native connectors"]
        M3["Document-level ACL filtering"]
        M4["Agentic retrieval: multi-hop, decomposition"]
        M5["Retrieve or AgenticRetrieveStream<br/>(not RetrieveAndGenerate)"]
    end
    subgraph C["🟨 Customer-managed KB"]
        C1["You pick the vector store:<br/>OpenSearch Serverless / managed,<br/>S3 Vectors, Aurora pgvector,<br/>Neptune Analytics, Pinecone, MongoDB, Redis"]
        C2["You control parsing and chunking"]
        C3["S3 and Custom connectors for new setups"]
        C4["RetrieveAndGenerate with citations"]
    end
    subgraph O["Other KB types"]
        O1["Structured data store → NL to SQL"]
        O2["Neptune Analytics → GraphRAG"]
        O3["🟥 Kendra GenAI index — Kendra closed to new customers"]
    end

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class M1,M2,M3,M4,M5 run
    class C1,C2,C3,C4 opt
    class O3 warn
```

> **Hook:** *Managed = AWS does it all + ACLs. Customer-managed = you choose the store and the chunking.*

🖼️ [Open as image](diagrams/bedrock/11-managed-vs-customer-managed-knowledge-base.png)

---

## 12. Choosing a chunking strategy

```mermaid
flowchart TD
    S{"What are the documents like?"}
    S -->|"Tiny: FAQs, one-pagers"| N["No chunking<br/>🟥 loses page-number citations"]
    S -->|"General, quick start"| F["Fixed-size / default<br/>~300 tokens + overlap"]
    S -->|"Long, sectioned:<br/>legal, technical"| H["Hierarchical<br/>search small child → return big parent<br/>🟥 not with S3 Vectors"]
    S -->|"Highest accuracy"| SE["Semantic<br/>FM splits by meaning<br/>🟥 extra FM cost"]
    S -->|"Own logic or<br/>chunk-level metadata"| L["Custom Lambda<br/>NONE + POST_CHUNKING<br/>intermediate S3 bucket"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class F run
    class N,H,SE,L opt
```

> **Hook:** *Small → none · Simple → fixed · Structured → hierarchical · Precise → semantic · Special → Lambda.*

🖼️ [Open as image](diagrams/bedrock/12-choosing-a-chunking-strategy.png)

---

## 13. The retrieval funnel

```mermaid
flowchart TD
    A["Whole knowledge base"] --> B["Metadata filter<br/>e.g. department = finance, country = India<br/>(sidecar .metadata.json — not S3 tags)"]
    B --> C["Vector or HYBRID search<br/>20–50 candidates<br/>(hybrid for exact codes and IDs)"]
    C --> D["Reranker<br/>Amazon Rerank 1.0 · Cohere Rerank 3.5"]
    D --> E["Top 5–8 chunks"]
    E --> F["Prompt to the FM"]

    classDef f1 fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef f2 fill:#e0e7ff,stroke:#4338ca,color:#312e81
    classDef f3 fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef f4 fill:#dcfce7,stroke:#15803d,color:#14532d
    class A f1
    class B f2
    class C,D f3
    class E,F f4
```

> **Hook:** *Filter → search wide → rerank narrow. Fewer, better chunks = cheaper and fewer hallucinations.*

🖼️ [Open as image](diagrams/bedrock/13-the-retrieval-funnel.png)

---

## 14. Which retrieval API?

```mermaid
flowchart TD
    Q{"What does the app need?"}
    Q -->|"Just the chunks — debug retrieval,<br/>own prompt, enforce JSON"| R["Retrieve<br/>content · metadata · score"]
    Q -->|"Managed RAG answer<br/>with citations"| RG["RetrieveAndGenerate<br/>(customer-managed KBs)"]
    Q -->|"Managed KB, multi-hop"| AR["AgenticRetrieveStream"]
    Q -->|"Natural language → SQL only"| GQ["GenerateQuery<br/>structured data store"]
    Q -->|"Chat with one document,<br/>no KB"| EX["RetrieveAndGenerate<br/>external source · 1 doc · 10 MB bytes"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class R,RG run
    class AR,GQ,EX opt
```

> **Hook:** *Retrieve = raw chunks; RetrieveAndGenerate = finished answer; GenerateQuery = SQL.*

🖼️ [Open as image](diagrams/bedrock/14-which-retrieval-api.png)

---

## 15. Embedding dimensions

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2563eb"}}}}%%
xychart-beta
    title "Titan Text Embeddings V2: dimensions vs storage per vector"
    x-axis ["256", "512", "1024 (default)"]
    y-axis "Relative storage" 0 --> 4
    bar [1, 2, 4]
```

| More dimensions | Fewer dimensions |
|---|---|
| Better recall | Cheaper storage and search |
| More memory | Some quality loss |

> **Hook:** *Titan V2 = 1024 / 512 / 256, float or binary (binary only in OpenSearch). Titan G1 = fixed 1536. Multimodal = 1024.*

🖼️ [Open as image](diagrams/bedrock/15-embedding-dimensions.png)

---

## 16. Guardrails: the six policies

```mermaid
flowchart TB
    IN(["User prompt"])
    subgraph GI["Guardrail checks the INPUT"]
        P1["Content filters<br/>hate · insults · sexual<br/>violence · misconduct<br/>prompt attack"]
        P2["Denied topics"]
        P3["Word filters<br/>profanity +<br/>10,000 custom"]
        P4["Sensitive info<br/>PII + regex"]
    end
    IN --> P1 & P2 & P3 & P4
    P1 & P2 & P3 & P4 --> FM["Foundation model"]
    subgraph GO["Guardrail checks the OUTPUT"]
        P5["Contextual grounding<br/>grounding + relevance"]
        P6["Automated Reasoning<br/>formal logic<br/>detect only"]
        P7["Same filters<br/>as input"]
    end
    FM --> P5 & P6 & P7
    P5 & P6 & P7 --> OUT(["Response"])
    subgraph ACT["Actions when a filter matches"]
        A1["BLOCK<br/>→ blocked message"]
        A2["MASK<br/>→ {NAME} {EMAIL}<br/>sensitive info only"]
        A3["DETECT (NONE)<br/>→ report in trace<br/>tune before enforcing"]
    end
    OUT ~~~ A1 & A2 & A3

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class P1,P2,P3,P4,P5,P7 run
    class P6 opt
    class A1 warn
```

> **Hook:** *"Content, Topics, Words, PII, Grounding, Reasoning" — CTW-PGR. Block, Mask, Detect.*

🖼️ [Open as image](diagrams/bedrock/16-guardrails-the-six-policies.png)

---

## 17. Where guardrails attach, and what they miss

```mermaid
flowchart LR
    G(("Guardrail"))
    G --> W1["Converse / ConverseStream<br/>guardrailConfig"]
    G --> W2["InvokeModel<br/>header + guardContent tags<br/>🟥 no tags = no prompt-attack check"]
    G --> W3["Agents and RetrieveAndGenerate"]
    G --> W4["Flow prompt and KB nodes"]
    G --> W5["ApplyGuardrail<br/>any text, no model call<br/>source INPUT or OUTPUT"]

    G -.does NOT check.-> M1["🟥 Tool results and tool arguments<br/>→ run ApplyGuardrail on them"]
    G -.does NOT clean.-> M2["🟥 Invocation logs and trace values<br/>still hold the original text"]

    E["Enforce everywhere:<br/>IAM key bedrock:GuardrailIdentifier<br/>or Organizations Bedrock policies"]
    E --> G

    subgraph TIER["Safeguard tiers"]
        T1["Classic (default)<br/>EN/FR/ES · 200-char topics"]
        T2["Standard<br/>more languages · prompt leakage<br/>needs cross-Region inference"]
    end

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class W1,W3,W4,W5 run
    class M1,M2 warn
    class E ctrl
```

> **Hook:** *Guardrails see prompts and responses — not tools, not logs. Prompt leakage = Standard tier only.*

🖼️ [Open as image](diagrams/bedrock/17-where-guardrails-attach-and-what-they-miss.png)

---

## 18. Prompt Management and Flows

```mermaid
flowchart LR
    subgraph PM["Prompt Management"]
        D["Draft<br/>{{variables}}"] --> V["Version<br/>immutable snapshot"]
        D --> VAR["Variants<br/>compare up to 3"]
    end
    V -->|"prompt version ARN as modelId<br/>+ promptVariables"| CV["Converse"]
    V -->|"prompt node"| FL

    subgraph FL["Flows"]
        IN(["Input"]) --> PN["Prompt node"]
        PN --> CN{"Condition node"}
        CN -->|"yes"| KB["KB node"]
        CN -->|"no"| LN["Lambda node"]
        KB --> OUTN(["Output"])
        LN --> OUTN
    end
    FL --> AL["Version + alias<br/>InvokeFlow"]

    NOTE["🟥 InvokeModel does not<br/>resolve prompt variables"]:::warn
    CV -.- NOTE

    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class V,AL run
```

> **Hook:** *Draft → Version → use by ARN. Flows = no-code chains with conditions; Step Functions when you need retries, parallel work, approvals or long waits.*

🖼️ [Open as image](diagrams/bedrock/18-prompt-management-and-flows.png)

---

## 19. Prompt caching

```mermaid
flowchart LR
    subgraph REQ["One request"]
        direction LR
        S["System prompt<br/>instructions<br/>few-shot examples<br/>documents"] --> CP["cachePoint"] --> DYN["User's question<br/>(changes every time)"]
    end
    CP --> HIT{"Prefix identical<br/>and ≥ minimum tokens?"}
    HIT -->|"yes"| R["🟩 Cache read<br/>cheaper input, lower TTFT,<br/>not counted toward TPM"]
    HIT -->|"no"| W["Cache write<br/>may cost more"]

    F["5-minute TTL, reset on each hit<br/>(1 h on recent Claude)<br/>up to 4 checkpoints"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class S ctrl
    class DYN opt
    class R run
```

> **Hook:** *Static first, cachePoint, dynamic last. Prompt caching never returns someone else's answer — semantic caching can.*

🖼️ [Open as image](diagrams/bedrock/19-prompt-caching.png)

---

## 20. Cost and capacity options

```mermaid
flowchart LR
    Q{"Workload?"}
    Q -->|"Everyday"| STD["Standard tier<br/>pay per token (default)"]
    Q -->|"Latency-critical,<br/>customer-facing"| PRI["Priority tier<br/>service_tier = priority<br/>premium price"]
    Q -->|"Not urgent:<br/>evals, summaries"| FLX["Flex tier<br/>discount, slower"]
    Q -->|"Mission-critical,<br/>steady traffic"| RES["Reserved tier<br/>99.5% target · 1 or 3 months<br/>overflow → Standard"]
    Q -->|"Bulk offline"| BAT["Batch inference<br/>~50% cheaper · S3 in/out"]
    Q -->|"Custom model,<br/>consistent throughput"| PT["Provisioned Throughput<br/>🟥 no cross-Region, no batch"]
    Q -->|"Throttled in one Region"| CRI["Cross-Region inference"]
    Q -->|"Fastest first token"| LAT["performanceConfig latency = optimized<br/>+ ConverseStream"]

    NB["Priority, Standard and Flex<br/>share the on-demand quota"]
    STD -.- NB

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class STD run
    class PRI,FLX,RES,BAT,PT,CRI,LAT opt
```

> **Hook:** *Priority = pay for speed · Flex = wait for savings · Reserved = guaranteed · Batch = half price.*

🖼️ [Open as image](diagrams/bedrock/20-cost-and-capacity-options.png)

---

## 21. Cross-Region inference

```mermaid
flowchart LR
    APP(["App in source Region"]) -->|"modelId = inference profile"| IP{"Profile type"}
    IP -->|"Geographic: US / EU / APAC"| GEO["Stays in the geography<br/>data residency ✔<br/>standard price"]
    IP -->|"Global"| GLB["Any commercial Region<br/>max throughput<br/>~10% cheaper"]
    GEO --> SCP1["SCP must allow<br/>every destination Region"]
    GLB --> SCP2["SCP must allow<br/>aws:RequestedRegion = unspecified"]

    LOG["Logs, CloudTrail, CloudWatch<br/>stay in the source Region"]
    APPIP["Application inference profile<br/>= cost tags, not routing"]
    X["🟥 Not with Provisioned Throughput"]:::warn

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class GEO run
    class GLB opt
    class SCP1,SCP2 ctrl
```

> **Hook:** *Residency → geographic. Throughput and price → global. Blocked by SCP? Allow the Regions (or "unspecified").*

🖼️ [Open as image](diagrams/bedrock/21-cross-region-inference.png)

---

## 22. Intelligent Prompt Routing

```mermaid
flowchart LR
    P(["Prompt"]) --> R{"Router predicts<br/>quality difference"}
    R -->|"small difference, e.g. 4%"| S["Cheaper model<br/>Nova Lite"]
    R -->|"big difference, e.g. 32%"| L["Stronger model<br/>Nova Pro"]
    R -.error.-> FB["Fallback model"]

    N1["Same family only:<br/>Nova Lite ↔ Pro · Llama 3.1 8B/70B, 3.3 70B"]
    N2["🟥 English prompts only"]:::warn
    N3["Business-rule routing?<br/>→ Flows conditions or Step Functions"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class S run
    class L opt
```

> **Hook:** *The router spends money only when the cheaper model would be noticeably worse.*

🖼️ [Open as image](diagrams/bedrock/22-intelligent-prompt-routing.png)

---

## 23. Bedrock Data Automation

```mermaid
flowchart LR
    subgraph IN["Any file"]
        D["Documents"]
        I["Images"]
        V["Video"]
        A["Audio"]
    end
    IN --> BDA{"BDA project"}
    BDA -->|"Standard output"| SO["BDA chooses:<br/>JSON, Markdown, transcript,<br/>summaries, IAB categories"]
    BDA -->|"Custom output"| BP["Blueprints<br/>your fields: classify, extract,<br/>normalize, transform, validate"]
    SO --> OUT[("Structured JSON<br/>→ KB, IDP, analytics")]
    BP --> OUT

    subgraph API["Calls"]
        SY["InvokeDataAutomation (sync)<br/>≤ 10 pages · 50 MB"]
        AS["InvokeDataAutomationAsync<br/>≤ 3,000 pages · 500 MB"]
    end
    NB["Needs cross-Region inference (no extra cost)<br/>PII redaction = output only"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class SO,OUT run
    class BP opt
```

> **Hook:** *Project holds blueprints. Standard = BDA decides the shape; Custom = you do.*

🖼️ [Open as image](diagrams/bedrock/23-bedrock-data-automation.png)

---

## 24. Bedrock evaluations

```mermaid
flowchart TD
    E(("Bedrock evaluations"))
    E --> AU["Automatic<br/>accuracy · robustness · toxicity<br/>built-in datasets, e.g. BOLD for fairness"]
    E --> JU["LLM-as-a-judge<br/>generator + judge model<br/>scores + explanation per record"]
    E --> HU["Human<br/>private work team, ≤ 50 workers<br/>≤ 2 sources compared"]
    E --> RAG["RAG evaluation"]
    RAG --> RO["Retrieve-only · 1 turn<br/>context relevance · context coverage"]
    RAG --> RG["Retrieve-and-generate · ≤ 5 turns<br/>correctness · completeness ·<br/>faithfulness · citations"]
    E --> BYO["Bring your own responses<br/>evaluate non-Bedrock models / RAG"]

    M["Lexical metrics<br/>ROUGE = recall (summaries)<br/>BLEU = precision (translation)<br/>BERTScore = meaning"]
    AU -.- M

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class JU,RAG run
    class AU,HU,BYO opt
```

> **Hook:** *Machine scores, model judges, human judges — and RAG has its own two modes.*

🖼️ [Open as image](diagrams/bedrock/24-bedrock-evaluations.png)

---

## 25. AgentCore building blocks

```mermaid
flowchart TB
    U(["User / app"]) -->|"inbound auth:<br/>IAM SigV4 or JWT"| RT

    subgraph AC["Amazon Bedrock AgentCore — any framework, any model"]
        RT["Runtime / harness<br/>serverless, isolated sessions<br/>:8080 /invocations + /ping"]
        MEM["Memory<br/>short-term events<br/>long-term strategies"]
        GW["Gateway<br/>APIs, Lambda, OpenAPI → MCP tools"]
        POL["Policy<br/>Cedar · deny by default<br/>ENFORCE / LOG_ONLY"]
        ID["Identity<br/>agent's own OAuth / API keys"]
        TL["Browser · Code Interpreter"]
        EV["Evaluations<br/>on-demand · batch · online"]
        OB["Observability<br/>OTel → CloudWatch"]
    end

    RT --> MEM
    RT --> GW
    GW --> POL
    POL --> TOOLS[("Tools and APIs")]
    ID -.outbound auth.-> TOOLS
    RT --> TL
    RT -.traces.-> OB
    OB -.-> EV

    CL["🟥 Bedrock Agents Classic:<br/>closed to new customers July 30, 2026"]:::warn

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class RT,MEM,GW run
    class POL,ID ctrl
```

> **Hook:** *Runtime runs it, Memory remembers, Gateway gives tools, Policy guards tools, Identity signs in, Observability watches, Evaluations grade.*

🖼️ [Open as image](diagrams/bedrock/25-agentcore-building-blocks.png)

---

## 26. Bedrock Agents Classic: one request

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant A as Agent (InvokeAgent)
    participant M as Foundation model
    participant AG as Action group (Lambda + OpenAPI 3.0)
    participant KB as Knowledge base
    U->>A: Question + sessionId
    A->>A: Load session history
    A->>M: Pre-processing (valid? on-topic?)
    loop Orchestration (ReAct)
        A->>M: Plan next step
        M-->>A: Call tool / search KB / answer
        A->>AG: Invoke action (x-requireConfirmation for risky ops)
        AG-->>A: Result
        A->>KB: Retrieve
        KB-->>A: Chunks
    end
    A->>M: Post-processing
    A-->>U: Answer (chunk.bytes) + trace if enableTrace
```

> **Hook:** *Pre-process → loop (plan, act, observe) → post-process. enableTrace = the audit trail.*

🖼️ [Open as image](diagrams/bedrock/26-bedrock-agents-classic-one-request.png)

---

## 27. Monitoring and audit

```mermaid
flowchart TB
    Q1{"How many, how slow,<br/>how many tokens?"} --> CW["CloudWatch AWS/Bedrock<br/>Invocations · InvocationLatency<br/>TimeToFirstToken (streaming)<br/>token counts · throttles"]
    Q2{"What exactly was said?"} --> IL["Model invocation logging<br/>off by default, per Region<br/>CloudWatch Logs / S3<br/>> 100 KB → S3 only"]
    Q3{"Who called what, when?"} --> CT["CloudTrail<br/>InvokeModel/Converse = management events<br/>InvokeAgent = data events"]
    Q4{"Which step was slow?"} --> XR["X-Ray / OpenTelemetry<br/>(KB has no latency metric)"]
    Q5{"Abuse or stolen keys?"} --> GD["GuardDuty AI Protection"]

    TIP["Alarm on all errors:<br/>query without the ModelId dimension"]
    TAG["requestMetadata tags<br/>→ filter invocation logs"]
    CW -.- TIP
    IL -.- TAG

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class CW,IL,XR run
    class CT,GD ctrl
```

> **Hook:** *Metrics = numbers · Invocation logs = words · CloudTrail = who · X-Ray = where.*

🖼️ [Open as image](diagrams/bedrock/27-monitoring-and-audit.png)

---

## 28. Security around Bedrock

```mermaid
flowchart LR
    subgraph VPC["Your VPC"]
        APP["App / Lambda<br/>IAM role, least privilege"]
        EP["bedrock-runtime<br/>interface endpoint (PrivateLink)<br/>+ endpoint policy"]
    end
    APP --> EP --> BR["Amazon Bedrock"]
    BR --> KMS["KMS keys<br/>customer-managed"]
    BR --> GR["Guardrail enforced by<br/>bedrock:GuardrailIdentifier"]

    IAM["IAM: allow InvokeModel only on<br/>approved model / profile ARNs<br/>SCPs block unapproved models"]
    IDC["IAM Identity Center<br/>permission sets per team"]
    S3G["S3 + DynamoDB: gateway endpoints<br/>others: interface endpoints"]
    NOTE["Your data is not used to train models;<br/>prompt-injection defence is YOUR job"]

    IAM -.-> APP
    IDC -.-> APP

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class EP,BR run
    class KMS,GR,IAM,IDC ctrl
```

> **Hook:** *Private path (endpoint), least privilege (IAM), your keys (KMS), mandatory guardrail — and you own prompt-injection defence.*

🖼️ [Open as image](diagrams/bedrock/28-security-around-bedrock.png)
