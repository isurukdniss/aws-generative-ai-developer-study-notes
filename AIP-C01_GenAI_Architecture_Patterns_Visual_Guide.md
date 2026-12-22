# GenAI Architecture Patterns Visual Guide

Pictures of the common generative AI architecture patterns and the AWS tools that build each one. Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/patterns/`](diagrams/patterns/).

**Sources.** The [study notes](AIP-C01_Study_Notes.md) (sections 1, 2, 6, 8 and 14 mostly), checked against three AWS documents:
- Prescriptive Guidance, [Agentic AI patterns and workflows on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/introduction.html): the agent patterns, the five LLM workflows and their event-driven versions.
- Prescriptive Guidance, [Retrieval Augmented Generation options and architectures on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/retrieval-augmented-generation-options/introduction.html): managed vs custom RAG and how to choose.
- Decision guide, [Choosing a generative AI service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html) (last updated November 14, 2026): the three service layers and the hosting spectrum.

> The Prescriptive Guidance examples use **Amazon Bedrock Agents**, which is now **Agents Classic** and closed to new customers (July 30, 2026). The diagrams here show **AgentCore** as the current home for agents and mention Agents Classic where older exam questions may still expect it.

This guide is about **patterns**. For ten complete, exam-style architectures (chatbot, streaming, defense in depth, AgentCore in production and more), see [AIP-C01_Architecture_Diagrams.md](AIP-C01_Architecture_Diagrams.md).

**Colour key:** 🟦 control / orchestration · 🟩 recommended / main path · 🟨 option to weigh · 🟥 trap, limit or closed to new customers

---

## Contents

**Choosing an approach**
1. [Patterns at a glance](#1-patterns-at-a-glance)
2. [The AWS GenAI stack](#2-the-aws-genai-stack)
3. [How much agency do you need?](#3-how-much-agency-do-you-need)
4. [The model adaptation ladder](#4-the-model-adaptation-ladder)
5. [Choosing a RAG option](#5-choosing-a-rag-option)
6. [Where to host the model](#6-where-to-host-the-model)
7. [Choosing the orchestration layer](#7-choosing-the-orchestration-layer)

**Building blocks**

8. [Basic reasoning microservice](#8-basic-reasoning-microservice)
9. [Managed RAG vs custom RAG](#9-managed-rag-vs-custom-rag)
10. [Tool use (function calling)](#10-tool-use-function-calling)
11. [Tool servers and MCP](#11-tool-servers-and-mcp)
12. [Memory-augmented agent](#12-memory-augmented-agent)
13. [Document and media processing](#13-document-and-media-processing)

**The five LLM workflows**

14. [Prompt chaining](#14-prompt-chaining)
15. [Routing](#15-routing)
16. [Parallelization](#16-parallelization)
17. [Orchestrator–workers](#17-orchestratorworkers)
18. [Evaluator–optimizer](#18-evaluatoroptimizer)
19. [The five workflows side by side](#19-the-five-workflows-side-by-side)
20. [Event-driven versions of the workflows](#20-event-driven-versions-of-the-workflows)
21. [Workflow agents vs multi-agent collaboration](#21-workflow-agents-vs-multi-agent-collaboration)

**Specialized agents**

22. [Speech and voice agent](#22-speech-and-voice-agent)
23. [Computer-use and browser agent](#23-computer-use-and-browser-agent)
24. [Observer and monitoring agent](#24-observer-and-monitoring-agent)
25. [Coding agent](#25-coding-agent)

**Production patterns**

26. [Coordinating several models](#26-coordinating-several-models)
27. [Layers of caching](#27-layers-of-caching)
28. [Resilience: degradation ladder and circuit breaker](#28-resilience-degradation-ladder-and-circuit-breaker)
29. [Sync, streaming or async?](#29-sync-streaming-or-async)
30. [Choosing an inference option](#30-choosing-an-inference-option)
31. [AWS building blocks for agentic systems](#31-aws-building-blocks-for-agentic-systems)
32. [Exam quick-pick](#32-exam-quick-pick)

---

## 1. Patterns at a glance

```mermaid
mindmap
  root((GenAI patterns on AWS))
    Choose
      Assistant, build or host
      Single call, workflow or agent
      Prompt, RAG or fine-tune
      Managed or custom RAG
    Building blocks
      Basic reasoning
      RAG
      Tool use
      Tool servers and MCP
      Memory
      Document processing
    LLM workflows
      Prompt chaining
      Routing
      Parallelization
      Orchestrator–workers
      Evaluator–optimizer
    Specialized agents
      Voice
      Computer use
      Observer
      Coding
    Production
      Model coordination
      Caching
      Resilience
      Sync or async
      Inference options
```

> **Hook:** *Choose the approach, snap together the blocks, pick a workflow, then make it production-ready.*

🖼️ [Open as image](diagrams/patterns/01-patterns-at-a-glance.png)

---

## 2. The AWS GenAI stack

```mermaid
flowchart TB
    subgraph L1["Layer 1 · Use an assistant — no model to choose"]
        direction LR
        QS["Amazon Quick Suite<br/>(AWS Quick) · employees<br/>over company data"] ~~~ KI["Kiro<br/>agentic development"] ~~~ QB["🟥 Q Business · Q Developer IDE plugins<br/>closed to new customers / ending"]
    end
    subgraph L2["Layer 2 · Build apps and agents — serverless"]
        direction LR
        BR["🟩 Amazon Bedrock<br/>models · Knowledge Bases · Guardrails ·<br/>Flows · customization · evaluation"] ~~~ AC["🟩 Bedrock AgentCore<br/>Harness · Runtime · Memory · Gateway ·<br/>Identity · Policy · Browser · Code Interpreter"]
    end
    subgraph L3["Layer 3 · Host, customize, train models yourself"]
        direction LR
        SM["SageMaker AI<br/>JumpStart · endpoints"] ~~~ HP["SageMaker HyperPod<br/>resilient clusters"] ~~~ SELF["Self-managed<br/>EC2 · EKS · ECS"]
    end
    subgraph INF["Infrastructure"]
        direction LR
        TR["Trainium<br/>train (and serve)"] ~~~ IN["Inferentia<br/>inference"] ~~~ GPU["NVIDIA GPU<br/>instances"]
    end
    L1 ~~~ L2 ~~~ L3 ~~~ INF

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class BR,AC run
    class QS,KI,SM,HP,SELF opt
    class QB warn
```

> **Hook:** *Use it (assistants) → build with it (Bedrock, AgentCore) → run it yourself (SageMaker, HyperPod, EC2). Start at the most managed layer that fits.*

🖼️ [Open as image](diagrams/patterns/02-the-aws-genai-stack.png)

---

## 3. How much agency do you need?

```mermaid
flowchart TB
    A["Single model call<br/>generate · summarize · classify<br/>→ Bedrock Converse"] --> B["Fixed workflow<br/>known steps, LLM inside<br/>→ Step Functions · Flows · Lambda"]
    B --> C["Single agent<br/>reasons, calls tools, keeps context<br/>→ AgentCore + Strands"]
    C --> D["Multi-agent<br/>specialists working together<br/>→ AgentCore Runtime + shared Memory"]
    M["More autonomy = more cost, latency<br/>and things to test. Go right only<br/>when the task needs it."]
    D -.- M

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A,B run
    class C,D opt
    class M warn
```

> **Hook:** *Call → chain → agent → team. Use multiple agents only when one agent has too many tools or the logic is too complex for one prompt.*

🖼️ [Open as image](diagrams/patterns/03-how-much-agency-do-you-need.png)

---

## 4. The model adaptation ladder

```mermaid
flowchart TB
    subgraph LAD["Cheapest and fastest → most expensive"]
        direction LR
        P["1 · Prompt engineering<br/>instructions, few-shot,<br/>Prompt Management"] --> R["2 · RAG<br/>Knowledge Bases<br/>fresh data, citations"]
    R --> DI["3 · Distillation<br/>teacher → student<br/>(no Anthropic)"]
    DI --> FT["4 · Fine-tuning<br/>SFT (labeled) · RFT<br/>(reward functions) · LoRA"]
    FT --> CP["5 · Continued pre-training<br/>unlabeled domain text<br/>(legacy in Bedrock)"]
    end
    subgraph CMP["RAG vs fine-tuning (AWS Prescriptive Guidance)"]
        direction LR
        RG["RAG: minutes to add documents ·<br/>cites sources · no data scientist ·<br/>weak at whole-document summaries"] ~~~ FTX["Fine-tuning: house style, domain tasks ·<br/>hours to days to retrain · no source<br/>citations · more hallucination risk"]
    end
    LAD ~~~ CMP

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class P,R run
    class DI,FT opt
    class CP warn
```

> **Hook:** *Climb only as high as you must: cheapest and fastest on the left. Q&A over your documents → start with RAG. You can also combine both: RAG feeding a fine-tuned model.*

🖼️ [Open as image](diagrams/patterns/04-the-model-adaptation-ladder.png)

---

## 5. Choosing a RAG option

```mermaid
flowchart LR
    S(["Q&A over your<br/>own documents"]) --> E{"Employee<br/>assistant?"}
    E -->|"yes"| QS["Quick Suite<br/>🟥 the AWS guide still names<br/>Q Business — closed to<br/>new customers"]
    E -->|"no"| KB{"KB's stores,<br/>chunking and<br/>models fit?"}
    KB -->|"yes"| BKB["🟩 Bedrock Knowledge Bases<br/>Managed KB for SaaS<br/>connectors and ACLs"]
    KB -->|"no"| CUS["Custom RAG"]
    CUS --> RET["Retriever<br/>nothing existing → OpenSearch<br/>on Postgres → Aurora pgvector<br/>very low latency → MemoryDB / DocumentDB<br/>vectors + graph → Neptune Analytics<br/>already own one → Pinecone · MongoDB · Weaviate"]
    CUS --> GEN["Generator<br/>Bedrock FM · SageMaker<br/>JumpStart · your own LLM"]
    KEN["🟥 The guide also offers Kendra +<br/>your generator — Kendra is<br/>closed to new customers"]
    CUS -.- KEN

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class BKB run
    class QS,RET,GEN opt
    class KEN warn
```

> **Hook:** *AWS's rule: take the first option that fits, most managed first. Today that usually means Bedrock Knowledge Bases.*

🖼️ [Open as image](diagrams/patterns/05-choosing-a-rag-option.png)

---

## 6. Where to host the model

```mermaid
flowchart LR
    Q{"Is the model in Bedrock<br/>(or importable)?"} -->|"yes"| BR["🟩 Bedrock<br/>serverless · pay per token ·<br/>no idle cost"]
    Q -->|"no, or need more control"| SM["SageMaker AI endpoints<br/>standard formats · AWS runs<br/>instances and autoscaling"]
    SM -->|"non-standard format, shared<br/>training + inference pool"| HP["SageMaker HyperPod<br/>AWS keeps the cluster healthy"]
    HP -->|"full control,<br/>nothing in between"| SELF["EC2 · EKS · ECS<br/>you run everything"]
    IMP["Bedrock Custom Model Import:<br/>bring Hugging Face weights trained elsewhere<br/>and run them serverless"]
    BR -.- IMP
    CTL["More control ⟶ more operations.<br/>Instances cost money while idle"]
    SELF -.- CTL

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class BR run
    class SM,HP,SELF opt
    class CTL warn
```

> **Hook:** *Most managed option that does the job. Decide per workload, not once for the whole company. Capacity in your Region can override everything else.*

🖼️ [Open as image](diagrams/patterns/06-where-to-host-the-model.png)

---

## 7. Choosing the orchestration layer

```mermaid
flowchart LR
    Q{"What does the<br/>flow need?"}
    Q -->|"Simple chaining"| L["Lambda"]
    Q -->|"Just document retrieval"| K["Knowledge Base<br/>(context, not an orchestrator)"]
    Q -->|"Autonomous reasoning<br/>and tool choice"| A["🟩 Agent on AgentCore<br/>(Agents Classic on older questions)"]
    Q -->|"Retries, error handling,<br/>human approval, audit trail"| S["Step Functions<br/>Standard"]
    Q -->|"Deterministic process with<br/>one reasoning step"| SA["Step Functions<br/>+ an agent step"]
    Q -->|"Low-code visual<br/>GenAI workflow"| F["Bedrock Flows"]
    Q -->|"Event fan-out,<br/>loose coupling"| E["EventBridge / SQS"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class A run
    class L,K,S,SA,F,E ctrl
```

> **Hook:** *Lambda glues, KBs retrieve, agents decide, Step Functions guarantee, Flows draw it, EventBridge decouples.*

🖼️ [Open as image](diagrams/patterns/07-choosing-the-orchestration-layer.png)

---

## 8. Basic reasoning microservice

```mermaid
flowchart LR
    U(["Client"]) --> API["API Gateway"]
    API --> L["Lambda<br/>fill the prompt template"]
    PM[("Prompt Management /<br/>Parameter Store")] -.template.-> L
    L --> FM["Bedrock Converse<br/>+ guardrailConfig"]
    FM --> L --> API --> U
    LIM["Stateless: no memory, no tools, no outside data.<br/>Great for classify · summarize · score · explain"]
    FM -.- LIM

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class FM run
    class API,L ctrl
```

> **Hook:** *Prompt in, answer out. The simplest pattern, and the base every other pattern adds to.*

🖼️ [Open as image](diagrams/patterns/08-basic-reasoning-microservice.png)

---

## 9. Managed RAG vs custom RAG

```mermaid
flowchart TB
    subgraph MAN["🟩 Managed — Bedrock Knowledge Bases"]
        direction LR
        U1(["Question"]) --> RAG["RetrieveAndGenerate<br/>(or Retrieve / AgenticRetrieveStream)"] --> A1(["Answer + citations"])
        SRC1[("S3 · SharePoint ·<br/>Confluence …")] -.ingestion job.-> RAG
    end
    subgraph CUS["🟨 Custom — you pick every part"]
        direction LR
        U2(["Question"]) --> ORC["Lambda / container<br/>orchestrator"]
        ORC --> EMB["Embed the query<br/>(Bedrock embeddings)"] --> VS[("Your retriever<br/>OpenSearch · pgvector · Neptune …")]
        VS --> RR["Rerank"] --> GEN["Generator<br/>Bedrock or SageMaker"] --> A2(["Answer"])
    end
    MAN ~~~ CUS

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class RAG run
    class ORC,EMB,RR,GEN opt
```

> **Hook:** *Managed = one API call does it all. Custom = more control over the store, chunking and model, and more code to own.*

🖼️ [Open as image](diagrams/patterns/09-managed-rag-vs-custom-rag.png)

---

## 10. Tool use (function calling)

```mermaid
sequenceDiagram
    autonumber
    participant APP as Your app
    participant FM as Bedrock Converse
    participant T as Tool (Lambda / API)
    APP->>FM: messages + toolConfig (name, description, JSON schema)
    FM-->>APP: stopReason = tool_use · toolUse {name, input}
    APP->>T: Run the tool with those arguments
    T-->>APP: Result
    APP->>FM: toolResult message
    FM-->>APP: Final answer (or another tool_use → repeat)
    Note over APP,T: The model only CHOOSES the tool and arguments — your code runs it
```

> **Hook:** *The model asks, your code acts. Good tool descriptions are what make the model pick the right tool.*

🖼️ [Open as image](diagrams/patterns/10-tool-use-function-calling.png)

---

## 11. Tool servers and MCP

```mermaid
flowchart LR
    subgraph AG["Agents and assistants (MCP clients)"]
        direction TB
        A1["Agent on AgentCore"] ~~~ A2["IDE / Kiro"] ~~~ A3["Another framework"]
    end
    AG -->|"MCP · JSON-RPC 2.0<br/>streamable HTTP"| GW["🟩 AgentCore Gateway<br/>one virtual MCP server ·<br/>semantic tool search · OAuth"]
    GW --> T1["Lambda functions"]
    GW --> T2["OpenAPI / Smithy APIs"]
    GW --> T3["Existing MCP servers"]
    POL["AgentCore Policy (Cedar)<br/>checks every tool call"]
    GW -.- POL
    OWN["Your own MCP server:<br/>Lambda (light, stateless) · ECS/Fargate (complex) ·<br/>AgentCore Runtime (port 8000, /mcp)"]
    T3 -.- OWN

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class GW run
    class POL ctrl
```

> **Hook:** *Build the tool once as an MCP server; every agent can plug in ("USB-C for AI", solving M×N integrations). Tools run outside the agent's loop.*

🖼️ [Open as image](diagrams/patterns/11-tool-servers-and-mcp.png)

---

## 12. Memory-augmented agent

```mermaid
flowchart LR
    IN(["User turn"]) --> STM["1 · Load short-term memory<br/>this session's events"]
    STM --> LTM["2 · Load long-term memory<br/>preferences · facts · summaries"]
    LTM --> LLM["3 · Reason with the LLM<br/>(memory in the prompt)"]
    LLM --> OUT(["Personalized answer"])
    LLM --> UPD["4 · Write back<br/>CreateEvent → strategies extract<br/>long-term records"]
    subgraph ST["Where memory lives"]
        direction TB
        S1["🟩 AgentCore Memory<br/>semantic · user preference ·<br/>summary · episodic"]
        S2["Short-term: DynamoDB (TTL) ·<br/>ElastiCache · MemoryDB"]
        S3["Long-term: DynamoDB · Aurora ·<br/>Neptune · KB / vector store"]
        S1 ~~~ S2 ~~~ S3
    end
    UPD -.- ST

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class LLM,S1 run
    class STM,LTM,UPD ctrl
```

> **Hook:** *LLMs are stateless; memory is what you put back in. Short-term = this chat. Long-term = what it learned about you. No strategy configured = no long-term records.*

🖼️ [Open as image](diagrams/patterns/12-memory-augmented-agent.png)

---

## 13. Document and media processing

```mermaid
flowchart TB
    IN[("S3 upload")] --> EB["EventBridge"] --> SF["Step Functions"]
    SF --> T{"What is it?"}
    T -->|"Documents, images,<br/>forms, video"| BDA["🟩 Bedrock Data Automation<br/>blueprints → JSON fields"]
    T -->|"Phone calls"| TR["Transcribe<br/>custom vocabulary ·<br/>PII redaction"]
    T -->|"Free text"| CO["Comprehend<br/>entities · PII · sentiment"]
    BDA --> V{"Validate"}
    TR --> FM["Bedrock FM<br/>summarize / extract"]
    CO --> FM
    FM --> V
    V -->|"ok"| DB[("DynamoDB /<br/>downstream system")]
    V -->|"low confidence"| H["Human review<br/>(waitForTaskToken)"]
    KB["Optional: send the output to a<br/>Knowledge Base for multimodal RAG"]
    DB -.- KB

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class BDA run
    class SF,EB ctrl
    class TR,CO,FM opt
```

> **Hook:** *Unstructured in, structured out. BDA for documents and media, Transcribe for speech, Comprehend for text, people for the unsure cases.*

🖼️ [Open as image](diagrams/patterns/13-document-and-media-processing.png)

---

## 14. Prompt chaining

```mermaid
flowchart LR
    IN(["Task"]) --> S1["LLM step 1<br/>summarize"]
    S1 --> G1{"Gate<br/>valid?"}
    G1 -->|"yes"| S2["LLM step 2<br/>critique"]
    G1 -->|"no"| X(["Exit early /<br/>retry"])
    S2 --> S3["LLM step 3<br/>rewrite"]
    S3 --> OUT(["Result"])
    subgraph AWS["Build it with"]
        direction TB
        W1["Step Functions — Task per step,<br/>Choice for gates, audit history"]
        W2["Bedrock Flows — prompt nodes +<br/>condition nodes"]
        W3["Lambda — short, simple chains"]
        W1 ~~~ W2 ~~~ W3
    end
    S3 ~~~ AWS

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class S1,S2,S3 run
    class G1 ctrl
```

> **Hook:** *A known, fixed sequence. Each step's output feeds the next; gates check between steps. Use it when one call can't do it all, or you need auditable intermediate results.*

🖼️ [Open as image](diagrams/patterns/14-prompt-chaining.png)

---

## 15. Routing

```mermaid
flowchart LR
    IN(["Request"]) --> R{"Router<br/>classify intent,<br/>type or difficulty"}
    R -->|"legal"| A["Legal agent /<br/>prompt"]
    R -->|"billing"| B["Billing tool chain"]
    R -->|"simple"| C["Small, cheap model"]
    R -->|"hard"| D["Large model"]
    subgraph AWS["Ways to route on AWS"]
        direction TB
        W1["Bedrock Intelligent Prompt Routing<br/>same model family, by predicted quality"]
        W2["Small FM or Comprehend classifier<br/>in Lambda / Step Functions Choice"]
        W3["EventBridge rules — route on<br/>structured event attributes"]
        W4["Agent Squad — classifier picks<br/>the best agent"]
        W1 ~~~ W2 ~~~ W3 ~~~ W4
    end
    D ~~~ AWS

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class R ctrl
    class A,B,C,D run
```

> **Hook:** *Classify first, then send to ONE specialist. EventBridge routes on fields; an LLM routes on meaning.*

🖼️ [Open as image](diagrams/patterns/15-routing.png)

---

## 16. Parallelization

```mermaid
flowchart TB
    subgraph SEC["Sectioning — split the work"]
        direction LR
        T1(["10 reports"]) --> MAP["Step Functions Map<br/>(or Lambda fan-out)"]
        MAP --> W1["Summarize #1"] & W2["Summarize #2"] & W3["Summarize #…"]
        W1 & W2 & W3 --> AGG["Aggregate<br/>merge · dedupe · find themes"]
    end
    subgraph VOTE["Voting — same task, several answers"]
        direction LR
        T2(["Question"]) --> PAR["Step Functions<br/>Parallel"]
        PAR --> M1["Model A"] & M2["Model B"] & M3["Prompt C"]
        M1 & M2 & M3 --> J["Vote or judge model"]
    end
    SEC ~~~ VOTE
    SG["Scatter-gather on AWS: coordinator → SNS → worker Lambdas →<br/>results in SQS / S3 / DynamoDB → aggregator waits for all"]
    VOTE --> SG

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class MAP,PAR ctrl
    class AGG,J run
```

> **Hook:** *Independent pieces → run at once, then gather. Sectioning speeds things up; voting makes answers more reliable (at higher cost).*

🖼️ [Open as image](diagrams/patterns/16-parallelization.png)

---

## 17. Orchestrator–workers

```mermaid
flowchart TB
    U(["'Write a project brief on our<br/>top 5 competitors'"]) --> O["Orchestrator / supervisor agent<br/>plans and delegates"]
    O --> R["Research agent<br/>web search tool"]
    O --> S["Summarizer agent"]
    O --> W["Brief-writer agent"]
    R & S & W --> SYN["Synthesizer<br/>combines the results"]
    SYN --> OUT(["Final brief"])
    subgraph AWS["Build it with"]
        direction LR
        A1["🟩 AgentCore Runtime: supervisor +<br/>worker agents (Strands, LangGraph, CrewAI)"] ~~~ A2["Agents Classic: multi-agent<br/>collaboration (supervisor +<br/>collaborators) — older questions"] ~~~ A3["Step Functions: deterministic<br/>version (saga orchestration)"]
    end
    OUT ~~~ AWS

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class O ctrl
    class R,S,W,SYN run
```

> **Hook:** *A manager LLM decides the subtasks at run time (unlike parallelization, where you fix them up front). Give each worker a clear, non-overlapping role.*

🖼️ [Open as image](diagrams/patterns/17-orchestrator-workers.png)

---

## 18. Evaluator–optimizer

```mermaid
flowchart LR
    IN(["Task"]) --> GEN["Generator LLM<br/>drafts"]
    GEN --> EV{"Evaluator LLM<br/>scores against a rubric"}
    EV -->|"meets the bar"| OUT(["Accept"])
    EV -->|"below threshold:<br/>structured feedback"| GEN
    EV -->|"retry limit hit"| ESC(["Escalate to a human /<br/>best attempt"])
    NOTE["Use different models for generating and judging ·<br/>Step Functions loop counter or Lambda controller<br/>enforces the retry limit"]
    EV -.- NOTE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class GEN run
    class EV ctrl
    class ESC warn
```

> **Hook:** *Write → judge → rewrite, until it's good enough or you run out of tries. Always cap the loop.*

🖼️ [Open as image](diagrams/patterns/18-evaluator-optimizer.png)

---

## 19. The five workflows side by side

```mermaid
flowchart TB
    subgraph C["Prompt chaining — fixed order"]
        direction LR
        c1["Step 1"] --> c2["Step 2"] --> c3["Step 3"]
    end
    subgraph R["Routing — pick ONE path"]
        direction LR
        r0{"Router"} --> r1["Path A"]
        r0 -.-> r2["Path B"]
    end
    subgraph P["Parallelization — all at once, then merge"]
        direction LR
        p0["Split"] --> p1["Task 1"] & p2["Task 2"] --> p3["Merge"]
    end
    subgraph O["Orchestrator–workers — the LLM plans the subtasks"]
        direction LR
        o0["Orchestrator"] --> o1["Worker 1"] & o2["Worker …"] --> o3["Synthesize"]
    end
    subgraph E["Evaluator–optimizer — loop until good"]
        direction LR
        e1["Generate"] --> e2{"Evaluate"}
        e2 -->|"feedback"| e1
        e2 -->|"good"| e3["Done"]
    end
    C ~~~ R ~~~ P ~~~ O ~~~ E

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class r0,o0,e2 ctrl
    class c1,c2,c3,p1,p2,o1,o2,e1 run
```

> **Hook:** *Chain = line · Route = fork · Parallel = fan · Orchestrate = boss · Evaluate = loop.*

🖼️ [Open as image](diagrams/patterns/19-the-five-workflows-side-by-side.png)

---

## 20. Event-driven versions of the workflows

```mermaid
flowchart LR
    subgraph MAP["AWS Prescriptive Guidance maps each LLM workflow to a distributed-systems pattern"]
        direction LR
        A1["Prompt chaining"] --> B1["Saga choreography<br/>events trigger the next step · compensate on failure<br/>LLM version: retry, replan or roll back a step"]
        A2["Routing"] --> B2["Dynamic dispatch<br/>EventBridge rules pick the target<br/>LLM version: classify by meaning"]
        A3["Parallelization"] --> B3["Scatter-gather<br/>Step Functions Map · SNS → Lambda → SQS"]
        A4["Orchestrator–workers"] --> B4["Saga orchestration<br/>Step Functions as the central coordinator"]
        A5["Evaluator–optimizer"] --> B5["Feedback control loop<br/>EventBridge + Step Functions + CloudWatch alarms"]
    end

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class A1,A2,A3,A4,A5 ctrl
    class B1,B2,B3,B4,B5 run
```

> **Hook:** *Every agent pattern has an old cousin: saga, dispatch, scatter-gather, orchestration, feedback loop. The AWS services are the same ones you already know.*

🖼️ [Open as image](diagrams/patterns/20-event-driven-versions-of-the-workflows.png)

---

## 21. Workflow agents vs multi-agent collaboration

```mermaid
flowchart TB
    subgraph WF["Workflow (orchestration) agent — centralized"]
        direction LR
        WO["Coordinator"] --> W1["Agent A"] --> W2["Agent B"] --> W3["Agent C"]
    end
    subgraph MA["Multi-agent collaboration — peers"]
        direction LR
        P1["Planner"] <--> P2["Researcher"]
        P2 <--> P3["Critic"]
        P3 <--> P1
        SH[("Shared memory /<br/>message queue")]
        P2 -.- SH
    end
    WF ~~~ MA
    subgraph CMP["Compare"]
        direction LR
        C1["Workflow: predefined steps · one agent delegates and tracks ·<br/>procedural · enterprise process automation"] ~~~ C2["Collaboration: emergent split of work · agents negotiate,<br/>debate, adapt · open-ended reasoning and exploration"]
    end
    MA ~~~ CMP

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class WO,W1,W2,W3 ctrl
    class P1,P2,P3 opt
```

> **Hook:** *Workflow = a manager with a checklist. Collaboration = a team in a meeting room. Exams usually want the predictable one.*

🖼️ [Open as image](diagrams/patterns/21-workflow-agents-vs-multi-agent-collaboration.png)

---

## 22. Speech and voice agent

```mermaid
flowchart LR
    CALL(["Caller"]) --> TEL["Amazon Connect / Chime SDK<br/>telephony, DTMF keypad input"]
    TEL --> STT["Speech to text<br/>Lex V2 or Transcribe"]
    STT --> L["Lambda<br/>session glue"]
    L --> FM["Bedrock FM<br/>(+ KB for answers)"]
    L <--> DDB[("DynamoDB<br/>session memory")]
    FM --> TTS["Polly<br/>text to speech"]
    TTS --> TEL --> CALL

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class FM run
    class STT,TTS,L ctrl
```

> **Hook:** *Ears (Transcribe / Lex) → brain (Bedrock) → mouth (Polly), with Connect as the phone line.*

🖼️ [Open as image](diagrams/patterns/22-speech-and-voice-agent.png)

---

## 23. Computer-use and browser agent

```mermaid
flowchart LR
    U(["'Download last month's<br/>invoices from the portal'"]) --> AG["Agent on AgentCore Runtime"]
    AG --> MEM[("AgentCore Memory<br/>past steps and goals")]
    AG --> VLM["Vision-capable FM<br/>reads the screenshot"]
    VLM --> ACT{"Next action"}
    ACT -->|"click · type · navigate"| BR["🟩 AgentCore Browser<br/>managed cloud browser"]
    ACT -->|"run code on the data"| CI["🟩 AgentCore Code Interpreter<br/>sandboxed Python / JS / TS"]
    BR -->|"new screenshot"| VLM
    CI --> AG
    AG --> OUT(["Done + explanation"])
    G["Keep a human approval step before<br/>payments or deletions"]
    ACT -.- G

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class BR,CI run
    class G warn
```

> **Hook:** *See the screen → decide → act → look again. AgentCore provides the browser and the sandbox, so the agent never touches your own machines.*

🖼️ [Open as image](diagrams/patterns/23-computer-use-and-browser-agent.png)

---

## 24. Observer and monitoring agent

```mermaid
flowchart LR
    subgraph SRC["Telemetry"]
        direction TB
        S1["CloudWatch Logs"] ~~~ S2["EventBridge events"] ~~~ S3["Kinesis streams"] ~~~ S4["S3 logs"]
    end
    SRC --> P["Lambda<br/>parse + add context<br/>(time, actor, trace ID)"]
    P --> FM["Bedrock FM<br/>spot anomalies, correlate,<br/>summarize"]
    FM --> D{"Worth acting on?"}
    D -->|"alert"| SNS["SNS / chat"]
    D -->|"report"| DASH["Dashboard / report"]
    D -->|"fix"| REM["Remediation workflow<br/>(Step Functions)"]
    FM --> LOG[("Decisions stored<br/>for audit")]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class FM run
    class P,REM ctrl
```

> **Hook:** *Watches, doesn't act directly. Logs in → LLM reasoning → alert, report or hand off to a remediation workflow.*

🖼️ [Open as image](diagrams/patterns/24-observer-and-monitoring-agent.png)

---

## 25. Coding agent

```mermaid
flowchart TB
    DEV(["Developer: 'add logging<br/>to this function'"]) --> IDE["Kiro / IDE extension<br/>(Q Developer plugins end Apr 30, 2027)"]
    IDE --> CTX["Gather context<br/>open files · errors · test results"]
    CTX --> FM["Bedrock FM<br/>plan the change"]
    FM --> ACT["Apply the edit"]
    ACT --> TEST["Run build / tests in a sandbox<br/>(ECS, Lambda or Code Interpreter)"]
    TEST -->|"fails"| FM
    TEST -->|"passes"| PR(["Proposed diff"])

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class FM run
    class CTX,TEST ctrl
```

> **Hook:** *Context → plan → edit → test → loop. A coding agent is an evaluator–optimizer loop where the evaluator is your test suite.*

🖼️ [Open as image](diagrams/patterns/25-coding-agent.png)

---

## 26. Coordinating several models

```mermaid
flowchart TB
    subgraph CAS["Cascading — cost"]
        direction LR
        c1["Small model answers"] --> c2{"Confident?<br/>validator OK?"}
        c2 -->|"yes"| c3(["Done"])
        c2 -->|"no"| c4["Escalate to a larger model"]
    end
    subgraph TIER["Tiered routing — predictable"]
        direction LR
        t1{"Classify difficulty<br/>up front"} --> t2["Tier 1 / 2 / 3 model"]
    end
    subgraph ENS["Ensemble — accuracy"]
        direction LR
        e1["Several models answer"] --> e2["Vote · judge · merge"]
    end
    subgraph SPEC["Specialists — best per step"]
        direction LR
        s1["Embeddings"] --> s2["Vision"] --> s3["Code"] --> s4["Summarizer"]
    end
    CAS ~~~ TIER ~~~ ENS ~~~ SPEC
    RULE["Pick the smallest, safest, cheapest model that meets accuracy,<br/>latency and governance needs · measure with Bedrock Evaluations + CountTokens"]
    SPEC --> RULE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class c1,t2,s1,s2,s3,s4 run
    class c2,t1 ctrl
```

> **Hook:** *Cascade saves money, tiers keep it predictable, ensembles buy accuracy, specialists match the tool to the job.*

🖼️ [Open as image](diagrams/patterns/26-coordinating-several-models.png)

---

## 27. Layers of caching

```mermaid
flowchart LR
    U(["Request"]) --> E{"CloudFront<br/>edge cache"}
    E -->|"miss"| X{"Exact-match cache<br/>hash(prompt + model + params)<br/>DynamoDB / ElastiCache"}
    X -->|"miss"| S{"Semantic cache<br/>similar meaning?<br/>Valkey / MemoryDB"}
    S -->|"miss"| PC["Bedrock with prompt caching<br/>static prefix reused (cachePoint)"]
    E -->|"hit"| R(["Answer"])
    X -->|"hit"| R
    S -->|"hit"| R
    PC --> R
    PRE["Pre-computation: batch-generate answers to<br/>predictable questions and serve them from cache"]
    X -.- PRE
    W["🟥 Exact and semantic caches can return a stale or<br/>someone else's answer · prompt caching never does"]
    S -.- W

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class PC run
    class E,X,S opt
    class W warn
```

> **Hook:** *Cheapest check first: edge → exact → similar → model (with a cached prefix). Exact-match only for temperature 0; always set TTLs.*

🖼️ [Open as image](diagrams/patterns/27-layers-of-caching.png)

---

## 28. Resilience: degradation ladder and circuit breaker

```mermaid
flowchart TB
    subgraph LAD["Graceful degradation — best to worst"]
        direction LR
        L1["Primary model"] --> L2["Cross-Region<br/>inference profile"] --> L3["Smaller model /<br/>other provider"] --> L4["Cached answer"] --> L5["Retrieval only<br/>(show KB passages)"] --> L6["'Please try<br/>again later'"]
    end
    subgraph CB["Circuit breaker — Step Functions + DynamoDB"]
        direction LR
        CH{"Circuit state<br/>in DynamoDB?"} -->|"closed"| INV["Invoke model<br/>Retry with backoff"]
        CH -->|"open"| FB["Skip to fallback"]
        INV -->|"Catch: count failures"| OPEN["Too many → open"]
        OPEN -->|"after cool-down"| HALF["Half-open:<br/>one test request"]
    end
    LAD ~~~ CB
    FLAG["AppConfig feature flag switches the primary off instantly ·<br/>self-hosted models: two Regions behind Route 53 failover"]
    CB --> FLAG

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class L1,INV run
    class L2,L3,L4,L5 opt
    class L6,FB warn
```

> **Hook:** *Never just fail: step down the ladder. The circuit breaker stops you hammering a model that's already down.*

🖼️ [Open as image](diagrams/patterns/28-resilience-degradation-ladder-and-circuit-breaker.png)

---

## 29. Sync, streaming or async?

```mermaid
flowchart LR
    Q{"How long, and who waits?"}
    Q -->|"Short answer,<br/>user waits"| S["Sync<br/>API Gateway → Lambda → Converse<br/>🟥 29 s integration timeout"]
    Q -->|"Long answer,<br/>user watches it appear"| ST["Streaming<br/>ConverseStream · REST response streaming ·<br/>WebSocket API · AppSync subscriptions"]
    Q -->|"Minutes, user<br/>comes back later"| AS["Async job<br/>API → SQS / Step Functions → notify<br/>(Flows and AgentCore also run async)"]
    Q -->|"Huge offline batch"| BA["Bedrock batch inference<br/>S3 in → S3 out · ~50% cheaper ·<br/>EventBridge on completion"]
    Q -->|"Needs a human<br/>decision"| HU["Step Functions Standard<br/>waitForTaskToken (up to 1 year)"]
    IDEM["SQS → Lambda is at-least-once:<br/>use an idempotency key"]
    AS -.- IDEM

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class ST,AS run
    class S,BA,HU opt
```

> **Hook:** *Seconds → sync · long text → stream · minutes → async · millions → batch · people → callback.*

🖼️ [Open as image](diagrams/patterns/29-sync-streaming-or-async.png)

---

## 30. Choosing an inference option

```mermaid
flowchart LR
    Q{"What does the<br/>workload need?"}
    Q -->|"Everyday traffic"| STD["🟩 On-demand Standard tier"]
    Q -->|"Latency-critical,<br/>customer-facing"| PRI["Priority tier<br/>(premium price)"]
    Q -->|"Can wait, cheaper"| FLEX["Flex tier"]
    Q -->|"Steady, mission-critical,<br/>guaranteed capacity"| RES["Reserved tier<br/>1 or 3 months · overflow → Standard"]
    Q -->|"Offline bulk"| BAT["Batch inference"]
    Q -->|"Custom model,<br/>consistent throughput"| PT["Provisioned Throughput<br/>(or on-demand custom model deployment)"]
    Q -->|"Throttled in one Region"| CRI["Cross-Region inference<br/>geographic (residency) · global (~10% cheaper)"]
    X["🟥 Provisioned Throughput doesn't work with<br/>cross-Region inference · SCPs must allow every Region"]
    CRI -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class STD run
    class PRI,FLEX,RES,BAT,PT,CRI opt
    class X warn
```

> **Hook:** *Standard by default; Priority to be fast, Flex to be cheap, Reserved to be sure, Batch for bulk, Provisioned for custom models, CRI for more headroom.*

🖼️ [Open as image](diagrams/patterns/30-choosing-an-inference-option.png)

---

## 31. AWS building blocks for agentic systems

```mermaid
flowchart TB
    UI["Entry points<br/>API Gateway · AppSync · SDK"] --> ORC
    subgraph CORE["Agent core"]
        direction LR
        ORC["Orchestration<br/>Step Functions · AgentCore Runtime"] --> LLM["LLM reasoning<br/>Amazon Bedrock"]
        LLM --> TOOLS["Tool execution<br/>Lambda · ECS · SageMaker ·<br/>AgentCore Gateway"]
        LLM --> MEM["Memory and RAG<br/>Knowledge Bases · S3 · OpenSearch ·<br/>AgentCore Memory"]
    end
    subgraph AROUND["Around the core"]
        direction LR
        EV["Event routing<br/>EventBridge · SQS"] ~~~ OBS["Monitoring<br/>CloudWatch · X-Ray · ADOT ·<br/>AgentCore Observability"] ~~~ SEC["Safety<br/>Guardrails · AgentCore Identity + Policy ·<br/>IAM per tool"]
    end
    TOOLS ~~~ AROUND

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class LLM run
    class ORC,UI,EV ctrl
    class TOOLS,MEM,OBS,SEC opt
```

> **Hook:** *Door (API) → conductor (orchestration) → brain (Bedrock) → hands (tools) → notebook (memory), plus mail (events), cameras (monitoring) and locks (safety).*

🖼️ [Open as image](diagrams/patterns/31-aws-building-blocks-for-agentic-systems.png)

---

## 32. Exam quick-pick

```mermaid
flowchart TB
    subgraph G2["Production"]
        direction LR
        Q7["Most traffic is easy"] --> A7["Cascade small → large"]
        Q8["Repeated static prefix"] --> A8["Prompt caching"]
        Q9["Similar questions repeat"] --> A9["Semantic cache"]
        Q10["Model down or throttled"] --> A10["Degradation ladder +<br/>circuit breaker"]
        Q11["Answer > 29 s"] --> A11["Stream or go async"]
        Q12["Q&A over documents"] --> A12["RAG before fine-tuning"]
    end
    subgraph G1["Workflows and agents"]
        direction LR
        Q1["Fixed steps with checks"] --> A1["Prompt chaining<br/>Step Functions / Flows"]
        Q2["Send to one specialist"] --> A2["Routing"]
        Q3["Same job on many items"] --> A3["Map state (parallel)"]
        Q4["LLM splits the task<br/>at run time"] --> A4["Orchestrator–workers"]
        Q5["Draft, critique, redo"] --> A5["Evaluator–optimizer<br/>(capped loop)"]
        Q6["Same tool for many agents"] --> A6["MCP server /<br/>AgentCore Gateway"]
    end

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef a fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12 a
```

> **Hook:** *Name the shape of the problem (line, fork, fan, boss, loop), then name the AWS service that draws that shape.*

🖼️ [Open as image](diagrams/patterns/32-exam-quick-pick.png)
