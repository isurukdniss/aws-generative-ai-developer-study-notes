# Agentic AI and AgentCore Visual Guide

Pictures of everything the [study notes](../notes/study-notes.md) cover about agents: [section 6 (Agentic AI)](../notes/study-notes.md#6-agentic-ai) and the tested details in [17.10–17.12](../notes/study-notes.md#1710-agentcore-details-that-were-tested-). Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/agentcore/`](diagrams/agentcore/).

A few AgentCore details (Runtime session states and timeouts, session pinning, how Policy builds a Cedar request, how Memory extracts long-term records) come from the **Amazon Bedrock AgentCore Developer Guide** pages read while validating the notes. The diagrams mark them *(AgentCore docs)*.

**Related guides:** agent *workflow* patterns (chaining, routing, orchestrator–workers…), tool use and MCP basics are in [genai-architecture-patterns.md](genai-architecture-patterns.md); safety limits for agents are in [security-governance.md](security-governance.md#26-safeguarded-agents); a full production architecture is in [architecture-diagrams.md](architecture-diagrams.md#6-production-agent-on-agentcore).

> **Bedrock Agents Classic** has been closed to new customers since July 30, 2026. New agents go on **AgentCore**. The exam was written earlier, so Agents Classic details (diagrams 26–30) can still be tested.

**Colour key:** 🟦 control / orchestration · 🟩 recommended / main path · 🟨 option to weigh · 🟥 trap, limit or closed to new customers

---

## Contents

**Agent fundamentals**
1. [Agentic AI at a glance](#1-agentic-ai-at-a-glance)
2. [What makes an agent](#2-what-makes-an-agent)
3. [The agent loop](#3-the-agent-loop)
4. [Planning techniques](#4-planning-techniques)
5. [ReAct vs ReWOO](#5-react-vs-rewoo)
6. [Agent frameworks](#6-agent-frameworks)
7. [Do you need more than one agent?](#7-do-you-need-more-than-one-agent)

**Memory and protocols**

8. [Short-term vs long-term memory](#8-short-term-vs-long-term-memory)
9. [How AgentCore Memory builds long-term records](#9-how-agentcore-memory-builds-long-term-records)
10. [AgentCore Memory with Strands](#10-agentcore-memory-with-strands)
11. [MCP: the M×N problem](#11-mcp-the-mn-problem)
12. [MCP components](#12-mcp-components)
13. [Agent protocols](#13-agent-protocols)

**AgentCore**

14. [From prototype to production](#14-from-prototype-to-production)
15. [Three ways to build an agent on AWS](#15-three-ways-to-build-an-agent-on-aws)
16. [Deploying to AgentCore Runtime](#16-deploying-to-agentcore-runtime)
17. [Runtime session lifecycle](#17-runtime-session-lifecycle)
18. [Inbound and outbound auth](#18-inbound-and-outbound-auth)
19. [Gateway: turning anything into MCP tools](#19-gateway-turning-anything-into-mcp-tools)
20. [Gateway Lambda target](#20-gateway-lambda-target)
21. [Policy: how a tool call is authorized](#21-policy-how-a-tool-call-is-authorized)
22. [Policy modes and Cedar rules](#22-policy-modes-and-cedar-rules)
23. [Built-in tools](#23-built-in-tools)
24. [MCP server on AgentCore Runtime](#24-mcp-server-on-agentcore-runtime)
25. [Evaluations and observability](#25-evaluations-and-observability)

**Bedrock Agents Classic**

26. [Anatomy of an Agents Classic agent](#26-anatomy-of-an-agents-classic-agent)
27. [Action groups](#27-action-groups)
28. [Prompt templates and traces](#28-prompt-templates-and-traces)
29. [Agents Classic memory](#29-agents-classic-memory)
30. [Multi-agent collaboration (Classic)](#30-multi-agent-collaboration-classic)
31. [Exam quick-pick](#31-exam-quick-pick)

---

## 1. Agentic AI at a glance

```mermaid
mindmap
  root((Agentic AI))
    Fundamentals
      LLM + tools + memory + planning
      The agent loop
      CoT, ToT, ReAct, Reflexion
      ReWOO
    Frameworks
      Strands
      LangGraph
      CrewAI
      Agent Squad
    Memory
      Short-term events
      Long-term records
      Strategies
    Protocols
      MCP
      A2A
      AG-UI
      OpenAPI
    AgentCore
      Harness
      Runtime
      Memory
      Gateway
      Identity
      Policy
      Browser and Code Interpreter
      Evaluations and Observability
    Agents Classic
      Action groups
      Prompt templates
      Session summaries
      Supervisor agents
```

> **Hook:** *An agent = a model that can plan, act through tools, and remember. AgentCore runs it; MCP connects it; Agents Classic is the older managed way.*

🖼️ [Open as image](diagrams/agentcore/01-agentic-ai-at-a-glance.png)

---

## 2. What makes an agent

```mermaid
flowchart LR
    LLM(("LLM<br/>the brain"))
    LLM --- T["🛠️ Tools and action<br/>APIs, Lambda, code, browser"]
    LLM --- M["🧠 Memory<br/>chat history · learned facts"]
    LLM --- P["🗺️ Planning<br/>break the task into steps"]
    LLM --- G["🛡️ Guardrails<br/>limits, policies, approvals"]
    LLM --- C["💬 Communication<br/>with users and other agents"]
    NOTE["Without tools or memory it's just a model call ·<br/>an agent decides its own next step"]
    LLM -.- NOTE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class T,M,P run
    class G,C ctrl
```

> **Hook:** *The five characteristics: Plan, Tools, Memory, Guardrails, Communication. "PT-MGC": plan the trip, then pack the toolbox, memory and guards.*

🖼️ [Open as image](diagrams/agentcore/02-what-makes-an-agent.png)

---

## 3. The agent loop

```mermaid
flowchart LR
    U(["User goal"]) --> R["Reason<br/>what next?"]
    R --> S["Select a tool<br/>+ arguments"]
    S --> E["Execute<br/>(your code runs it)"]
    E --> O["Observe<br/>the result"]
    O --> D{"Goal met?"}
    D -->|"no — replan"| R
    D -->|"yes"| A(["Respond"])
    STOP["🟥 Always cap it: max iterations,<br/>tokens or cost, wall-clock time"]
    D -.- STOP

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class R,S run
    class E,O ctrl
    class STOP warn
```

> **Hook:** *Think → pick → do → look → repeat. The Strands loop is exactly this: reason, select tool, execute, respond.*

🖼️ [Open as image](diagrams/agentcore/03-the-agent-loop.png)

---

## 4. Planning techniques

```mermaid
flowchart TB
    subgraph NF["Without feedback — plan in your head"]
        direction LR
        COT["Chain-of-Thought<br/>step-by-step reasoning,<br/>one path"] ~~~ TOT["Tree-of-Thought<br/>several candidate thoughts<br/>per step, explored as a tree"]
    end
    subgraph WF["With feedback — act, look, adjust"]
        direction LR
        REACT["ReAct<br/>Reason + Act: think, call a tool,<br/>observe, replan"] ~~~ REF["Reflexion<br/>self-critique,<br/>then retry"]
    end
    subgraph UP["Plan everything up front"]
        direction LR
        REW["ReWOO<br/>Reasoning WithOut Observation:<br/>fewer LLM calls, less adaptable"]
    end
    NF ~~~ WF ~~~ UP
    DEF["Agents Classic default = ReAct-style with CoT ·<br/>ReWOO needs custom orchestration (a Lambda you write)"]
    UP --> DEF

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class REACT run
    class COT,TOT,REF,REW opt
```

> **Hook:** *CoT = a line, ToT = a tree, ReAct = try and check, Reflexion = mark your own homework, ReWOO = plan first, then just execute.*

🖼️ [Open as image](diagrams/agentcore/04-planning-techniques.png)

---

## 5. ReAct vs ReWOO

```mermaid
flowchart TB
    subgraph RA["ReAct — one LLM call per step"]
        direction LR
        r1["LLM: think"] --> r2["Tool 1"] --> r3["LLM: observe,<br/>think again"] --> r4["Tool 2"] --> r5["LLM: observe,<br/>answer"]
    end
    subgraph RW["ReWOO — plan once, then run"]
        direction LR
        w1["LLM: write the<br/>whole plan"] --> w2["Tool 1"] --> w3["Tool 2"] --> w4["LLM: combine<br/>and answer"]
    end
    RA ~~~ RW
    CMP["ReAct: adapts when a tool surprises it, but more calls and latency ·<br/>ReWOO: fewer calls, lower latency, can't change course"]
    RW --> CMP

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class r1,r3,r5,w1,w4 run
    class r2,r4,w2,w3 ctrl
```

> **Hook:** *ReAct asks for directions at every corner; ReWOO prints the whole route before leaving. (ReWOO is from the course, not named in AWS docs.)*

🖼️ [Open as image](diagrams/agentcore/05-react-vs-rewoo.png)

---

## 6. Agent frameworks

```mermaid
flowchart LR
    Q{"What shape is<br/>the problem?"}
    Q -->|"One agent using tools,<br/>the model decides the order"| ST["🟩 Strands Agents<br/>AWS open source · Python, TS, Rust ·<br/>model-agnostic · MCP · @tool functions"]
    Q -->|"Complex, stateful,<br/>multi-step graph"| LG["LangGraph<br/>graph-based workflows"]
    Q -->|"A team of roles<br/>(researcher, writer)"| CR["CrewAI<br/>role-based multi-agent"]
    Q -->|"Send each request to<br/>the best agent"| AS["Agent Squad<br/>intent classifier + supervisor ·<br/>history in DynamoDB"]
    Q -->|"Fully managed, fastest to<br/>build, less customizable"| BA["🟥 Bedrock Agents Classic<br/>closed to new customers"]
    RUN["All open-source frameworks can run on<br/>AgentCore Runtime (also OpenAI Agents SDK,<br/>Google ADK, LlamaIndex)"]
    ST -.- RUN

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class ST run
    class LG,CR,AS opt
    class BA warn
```

> **Hook:** *Strands = tools in a loop · LangGraph = a graph · CrewAI = a crew of roles · Agent Squad = a switchboard.*

🖼️ [Open as image](diagrams/agentcore/06-agent-frameworks.png)

---

## 7. Do you need more than one agent?

```mermaid
flowchart TD
    Q{"Can one agent with a few<br/>tools and one prompt do it?"}
    Q -->|"yes"| ONE["🟩 One agent<br/>(or a deterministic workflow)"]
    Q -->|"no"| W{"Why not?"}
    W -->|"Too many tools —<br/>the model picks badly"| SPLIT["Split tools across<br/>specialist agents"]
    W -->|"Logic too complex<br/>for one prompt"| SUP["Supervisor + collaborators<br/>(orchestrator–workers)"]
    W -->|"Separate domains<br/>(HR, travel, billing)"| ROUTE["Router to domain agents"]
    SPLIT & SUP & ROUTE --> RULE["Give each agent a clear,<br/>non-overlapping role ·<br/>share context with AgentCore Memory"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class ONE run
    class SPLIT,SUP,ROUTE opt
```

> **Hook:** *More agents = more cost and more to test. Add agents only for too many tools or too much logic; otherwise keep it simple.*

🖼️ [Open as image](diagrams/agentcore/07-do-you-need-more-than-one-agent.png)

---

## 8. Short-term vs long-term memory

```mermaid
flowchart LR
    subgraph ST["Short-term — this conversation"]
        direction TB
        S1["Raw events in one session<br/>(the chat so far)"]
        S2["Keyed by session ID"]
        S3["Stores: in memory · DynamoDB ·<br/>ElastiCache · MemoryDB ·<br/>AgentCore Memory events"]
        S1 ~~~ S2 ~~~ S3
    end
    subgraph LT["Long-term — across conversations"]
        direction TB
        L1["Extracted insights: preferences,<br/>facts, session summaries"]
        L2["Keyed by user (actorId / memoryId)"]
        L3["Stores: AgentCore Memory records ·<br/>DynamoDB · Aurora · Mem0 ·<br/>a Knowledge Base"]
        L1 ~~~ L2 ~~~ L3
    end
    ST -->|"summarize / extract"| LT
    WHY["LLMs are stateless —<br/>memory is whatever you put back in the prompt"]
    LT -.- WHY

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class S1,S2,S3 opt
    class L1,L2,L3 run
```

> **Hook:** *Short-term = what we said today. Long-term = what you know about me ("non-smoking rooms, company uses Hilton").*

🖼️ [Open as image](diagrams/agentcore/08-short-term-vs-long-term-memory.png)

---

## 9. How AgentCore Memory builds long-term records

```mermaid
flowchart LR
    AG["Agent"] -->|"CreateEvent<br/>(each turn)"| EV[("Short-term memory<br/>raw events per session")]
    ING["IngestData<br/>(bulk import)"] --> EV
    EV -->|"async, in the background"| EX["Extraction<br/>per strategy"]
    EX --> CON["Consolidation<br/>merge with existing records"]
    CON --> REC[("Long-term memory records")]
    REC -->|"RetrieveMemoryRecords<br/>(semantic search)"| AG
    subgraph STR["Strategies"]
        direction TB
        K1["Semantic — facts"]
        K2["User preference"]
        K3["Summary"]
        K4["Episodic"]
        K5["Custom prompt override ·<br/>fully self-managed"]
        K1 ~~~ K2 ~~~ K3 ~~~ K4 ~~~ K5
    end
    EX -.- STR
    X["🟥 No strategy configured =<br/>no long-term records at all"]
    STR -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class REC run
    class EX,CON ctrl
    class X warn
```

> **Hook:** *Write events → strategies extract → consolidate → retrieve. Memory stores can be shared across agents. (Extraction/consolidation steps: AgentCore docs.)*

🖼️ [Open as image](diagrams/agentcore/09-how-agentcore-memory-builds-long-term-records.png)

---

## 10. AgentCore Memory with Strands

```mermaid
sequenceDiagram
    autonumber
    participant UI as Learner's chat tab
    participant A as Strands agent
    participant MEM as AgentCore Memory
    UI->>A: Open a chat (actorId = learner, new sessionId per tab)
    A->>MEM: Load preferences for this actorId
    loop each turn
        UI->>A: Message
        A->>MEM: Buffer events (flushed in batches of batch_size)
        A-->>UI: Answer
    end
    UI->>A: Close the tab
    A->>MEM: Close the memory session → flush the buffer
    Note over A,MEM: 🟥 Forget to close it and messages below batch_size are lost
    MEM->>MEM: User-preference strategy learns for next time
```

> **Hook:** *actorId = who, sessionId = which chat, user-preference strategy = learn about them, close the session = don't lose the tail.*

🖼️ [Open as image](diagrams/agentcore/10-agentcore-memory-with-strands.png)

---

## 11. MCP: the M×N problem

```mermaid
flowchart LR
    subgraph BEFORE["Without MCP: M × N custom integrations"]
        direction LR
        a1["App 1"] --- t1["Tool A"]
        a1 --- t2["Tool B"]
        a1 --- t3["Tool C"]
        a2["App 2"] --- t1
        a2 --- t2
        a2 --- t3
        a3["App 3"] --- t1
        a3 --- t2
        a3 --- t3
    end
    subgraph AFTER["With MCP: M + N"]
        direction LR
        b1["App 1"] --- P(("MCP"))
        b2["App 2"] --- P
        b3["App 3"] --- P
        P --- u1["Tool A server"]
        P --- u2["Tool B server"]
        P --- u3["Tool C server"]
    end
    BEFORE ~~~ AFTER

    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class a1,a2,a3,t1,t2,t3 warn
    class P,u1,u2,u3 run
```

> **Hook:** *MCP is "USB-C for AI": build each tool once, plug it into every app. 3 apps × 3 tools = 9 integrations before, 6 after.*

🖼️ [Open as image](diagrams/agentcore/11-mcp-the-m-n-problem.png)

---

## 12. MCP components

```mermaid
flowchart LR
    subgraph HOST["Host — IDE, chatbot, LLM app"]
        direction TB
        C1["MCP client 1"]
        C2["MCP client 2"]
        C1 ~~~ C2
    end
    C1 -->|"1:1 connection ·<br/>STDIO (local)"| S1["Local MCP server<br/>e.g. files, CLI"]
    C2 -->|"1:1 connection ·<br/>streamable HTTP + JSON-RPC 2.0"| S2["Remote MCP server<br/>e.g. Bedrock KB, CloudFormation"]
    subgraph EXPOSE["What a server exposes"]
        direction TB
        E1["Tools — actions"]
        E2["Resources — data"]
        E3["Prompts — templates"]
        E1 ~~~ E2 ~~~ E3
    end
    S2 -.- EXPOSE
    HOSTING["Host your own: Lambda (stateless, light) · ECS/Fargate (complex) ·<br/>API Gateway endpoint · AgentCore Runtime · front with AgentCore Gateway"]
    S2 -.- HOSTING

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class S1,S2 run
    class C1,C2 ctrl
```

> **Hook:** *Host holds clients; each client talks to one server; servers offer tools, resources and prompts. Local = STDIO, remote = HTTP.*

🖼️ [Open as image](diagrams/agentcore/12-mcp-components.png)

---

## 13. Agent protocols

```mermaid
flowchart LR
    USER(["User / front end"]) <-->|"AG-UI<br/>agent ↔ user interface"| AGENT["Your agent<br/>(AgentCore Runtime)"]
    AGENT <-->|"A2A<br/>agent ↔ agent"| OTHER["Another agent"]
    AGENT <-->|"MCP<br/>agent ↔ tools and data"| TOOLS["MCP servers /<br/>AgentCore Gateway"]
    AGENT -->|"OpenAPI schema<br/>describes an API"| API["REST APIs<br/>(Gateway target,<br/>Agents Classic action group)"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class AGENT run
    class TOOLS,OTHER,API opt
```

> **Hook:** *MCP = tools, A2A = other agents, AG-UI = the user's screen, OpenAPI = describe a REST API. AgentCore supports MCP, A2A and AG-UI.*

🖼️ [Open as image](diagrams/agentcore/13-agent-protocols.png)

---

## 14. From prototype to production

```mermaid
flowchart LR
    subgraph GAP["What a laptop prototype lacks"]
        direction TB
        G1["Scalable, isolated hosting"]
        G2["User sign-in and tool credentials"]
        G3["Safe tool access"]
        G4["Rules on what the agent may do"]
        G5["Memory across sessions"]
        G6["Web and code execution"]
        G7["Visibility and quality checks"]
        G1 ~~~ G2 ~~~ G3 ~~~ G4 ~~~ G5 ~~~ G6 ~~~ G7
    end
    subgraph AC["AgentCore service that fills it"]
        direction TB
        A1["Runtime / Harness"]
        A2["Identity"]
        A3["Gateway"]
        A4["Policy (Cedar)"]
        A5["Memory"]
        A6["Browser · Code Interpreter"]
        A7["Observability · Evaluations"]
        A1 ~~~ A2 ~~~ A3 ~~~ A4 ~~~ A5 ~~~ A6 ~~~ A7
    end
    GAP ==> AC
    MORE["Also: Optimization (A/B-tested prompt and tool changes) ·<br/>Payments (x402) · Web Search · AWS Agent Registry"]
    AC -.- MORE

    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class G1,G2,G3,G4,G5,G6,G7 warn
    class A1,A2,A3,A4,A5,A6,A7 run
```

> **Hook:** *Each AgentCore piece answers one "it works on my laptop, but…" problem. Use them together or one at a time, with any framework and any model.*

🖼️ [Open as image](diagrams/agentcore/14-from-prototype-to-production.png)

---

## 15. Three ways to build an agent on AWS

```mermaid
flowchart TD
    Q{"New agent?"}
    Q -->|"Standard agent: model + prompt + tools"| H["🟩 AgentCore harness (recommended)<br/>declare model, system prompt, tools ·<br/>AWS runs the loop, compute, memory,<br/>identity, tracing · microVM per session"]
    Q -->|"Custom orchestration or<br/>multi-agent supervisor"| R["Code-defined agent on<br/>AgentCore Runtime<br/>Strands, LangGraph, CrewAI …"]
    Q -->|"Existing Agents Classic agent"| C["🟥 Agents Classic: keeps working,<br/>no migration deadline, maintenance mode"]
    C -->|"AgentCore CLI can import<br/>the Classic configuration"| H
    HX["Harness sessions get their own filesystem and shell ·<br/>add skills from Git, S3 or the AWS catalog · bring your<br/>own container if needed (AgentCore docs)"]
    H -.- HX

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class H run
    class R opt
    class C warn
```

> **Hook:** *Config → harness. Code → Runtime. Classic → leave it or import it. Your models, KBs and Guardrails aren't affected by the Classic closure.*

🖼️ [Open as image](diagrams/agentcore/15-three-ways-to-build-an-agent-on-aws.png)

---

## 16. Deploying to AgentCore Runtime

```mermaid
flowchart LR
    CODE["Agent code<br/>(any framework)"] --> CLI["agentcore CLI"]
    CLI --> CB["CodeBuild<br/>builds the image"]
    CB --> ECR[("ECR")]
    ECR --> RT["AgentCore Runtime<br/>serverless endpoint"]
    subgraph CON["Container contract"]
        direction TB
        P1["Listen on 0.0.0.0:8080"]
        P2["POST /invocations<br/>JSON in · JSON or SSE out"]
        P3["GET /ping — health"]
        P4["/ws — optional WebSocket streaming"]
        P5["ARM64 by default<br/>(x86_64 on platform V2)"]
        P1 ~~~ P2 ~~~ P3 ~~~ P4 ~~~ P5
    end
    RT -.- CON
    RT --> OBS["Traces → CloudWatch<br/>GenAI Observability"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class RT run
    class CLI,CB ctrl
```

> **Hook:** *"Lambda for agents": 8080, /invocations, /ping. The CLI does build → push → deploy for you.*

🖼️ [Open as image](diagrams/agentcore/16-deploying-to-agentcore-runtime.png)

---

## 17. Runtime session lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: first InvokeAgentRuntime with a new runtimeSessionId → dedicated microVM
    Active --> Idle: request finished
    Idle --> Active: next call, same session ID (context kept)
    Idle --> Stopped: no activity (default 15 min)
    Active --> Stopped: max lifetime (default 8 h on microVMs)
    Idle --> Stopped: StopRuntimeSession
    Stopped --> [*]
    note right of Stopped
        Compute is ephemeral: memory and disk are gone.
        Keep files with session storage,
        keep knowledge with AgentCore Memory.
    end note
```

> **Hook:** *One session = one microVM, isolated from every other user. Idle 15 min or 8 h total → gone. Use a unique session ID per user. (Timings: AgentCore docs.)*

🖼️ [Open as image](diagrams/agentcore/17-runtime-session-lifecycle.png)

---

## 18. Inbound and outbound auth

```mermaid
flowchart LR
    U(["User / app"]) -->|"Inbound auth<br/>IAM SigV4 OR JWT bearer —<br/>one per runtime version, not both"| RT["Agent on<br/>AgentCore Runtime"]
    IDP["Cognito · Okta ·<br/>Entra ID · Auth0"] -.issues JWT.-> U
    RT -->|"Outbound auth<br/>OAuth tokens or API keys"| ID["AgentCore Identity<br/>the agent's own credentials"]
    ID --> T1["Google · GitHub · Slack ·<br/>Salesforce · Atlassian"]
    ID --> T2["Your APIs via Gateway"]
    PIN["Session pinning (platform V2): a session is bound to<br/>the user who created it (JWT sub + iss) — another user's<br/>request with the same session ID is rejected (AgentCore docs)"]
    RT -.- PIN

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class ID run
    class RT ctrl
```

> **Hook:** *Inbound = who may call the agent. Outbound = what the agent may call, with its own keys. Identity is "a Cognito user pool for agents".*

🖼️ [Open as image](diagrams/agentcore/18-inbound-and-outbound-auth.png)

---

## 19. Gateway: turning anything into MCP tools

```mermaid
flowchart LR
    AG["Agent<br/>(MCP client)"] -->|"MCP"| GW["🟩 AgentCore Gateway<br/>semantic tool selection ·<br/>Policy (Cedar) checks every call ·<br/>Identity handles OAuth to targets"]
    GW --> L["Lambda functions<br/>(toolSchema per tool)"]
    GW --> O["OpenAPI or Smithy APIs"]
    GW --> M["MCP targets — combined into<br/>one virtual MCP server"]
    GW --> H["HTTP targets — passed through"]
    GW --> I["Inference targets — model routing<br/>and fallback across providers"]
    NAME["Tool names are prefixed with the target:<br/>RefundTool___process_refund"]
    M -.- NAME

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class GW run
    class L,O,M,H,I ctrl
```

> **Hook:** *Gateway = one MCP front door for Lambda, APIs and other MCP servers. Exam cue: "turn our APIs / Lambda functions into tools for agents".*

🖼️ [Open as image](diagrams/agentcore/19-gateway-turning-anything-into-mcp-tools.png)

---

## 20. Gateway Lambda target

```mermaid
sequenceDiagram
    autonumber
    participant AG as Agent
    participant GW as AgentCore Gateway
    participant L as Lambda target
    AG->>GW: tools/call name = "OrdersTarget___get_order" {orderId}
    GW->>GW: Policy check (Cedar)
    GW->>L: Invoke · event = tool arguments {orderId}
    Note over L: context.bedrockAgentCoreToolName = "OrdersTarget___get_order"
    L->>L: Strip the "OrdersTarget___" prefix → dispatch to get_order
    L-->>GW: Result
    GW-->>AG: Tool result
    Note over GW,L: The target's toolSchema defines an inputSchema for each tool
```

> **Hook:** *Arguments arrive as event properties; the tool name is in the context, with a target___ prefix you must strip before dispatching.*

🖼️ [Open as image](diagrams/agentcore/20-gateway-lambda-target.png)

---

## 21. Policy: how a tool call is authorized

```mermaid
flowchart LR
    JWT["JWT claims<br/>sub · scope · role · department"] --> REQ
    CALL["MCP tool call<br/>RefundTool___process_refund<br/>{orderId, amount: 450}"] --> REQ
    REQ["Cedar request<br/>principal = OAuth user (sub)<br/>action = the tool<br/>resource = the gateway<br/>context.input = the arguments"] --> EVAL{"Evaluate policies<br/>outside the agent's code"}
    EVAL -->|"a permit matches,<br/>no forbid"| OK(["Allow → call the target"])
    EVAL -->|"no permit, or any forbid"| NO(["Deny"])
    EX["Example rule: permit refunds only when<br/>context.input.amount < 500 and role == 'admin'"]
    EVAL -.- EX

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class OK run
    class REQ,EVAL ctrl
    class NO warn
```

> **Hook:** *Who (JWT) + what (tool) + where (gateway) + with what (arguments) → Cedar decides. The agent can't talk its way past it. (Request shape: AgentCore docs.)*

🖼️ [Open as image](diagrams/agentcore/21-policy-how-a-tool-call-is-authorized.png)

---

## 22. Policy modes and Cedar rules

```mermaid
flowchart TB
    subgraph RULES["Cedar semantics"]
        direction LR
        D["Deny by default"] --> P["Only explicit permit<br/>rules allow"] --> F["Any forbid wins<br/>over a permit"]
    end
    subgraph MODES["Enforcement modes"]
        direction LR
        E["🟩 ENFORCE<br/>denied calls are blocked"] ~~~ LO["LOG_ONLY<br/>evaluates and logs,<br/>every call succeeds"]
    end
    subgraph WRITE["Ways to write policy"]
        direction LR
        W1["Cedar"] ~~~ W2["Dogwood<br/>(Cedar-compatible)"] ~~~ W3["Drafted from<br/>natural language"]
    end
    subgraph CHECK["What it can check"]
        direction LR
        K1["OAuth claims"] ~~~ K2["Tool arguments"] ~~~ K3["Guardrail scores"] ~~~ K4["Session history<br/>(temporal conditions)"]
    end
    RULES ~~~ MODES ~~~ WRITE ~~~ CHECK
    X["🟥 Restrict UpdateGateway — it can switch a gateway to LOG_ONLY"]
    CHECK --> X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class E run
    class LO opt
    class X warn
```

> **Hook:** *No permit = no. Forbid beats permit. Test in LOG_ONLY, run in ENFORCE, and lock down who can flip the switch.*

🖼️ [Open as image](diagrams/agentcore/22-policy-modes-and-cedar-rules.png)

---

## 23. Built-in tools

```mermaid
flowchart LR
    AG["Agent"] --> B["🌐 AgentCore Browser<br/>managed cloud browser ·<br/>clicks, forms, navigation"]
    AG --> CI["💻 AgentCore Code Interpreter<br/>Python · JavaScript · TypeScript<br/>in an isolated sandbox"]
    B --> U1["Web tasks with no API:<br/>portals, forms, scraping"]
    CI --> U2["Calculations, data analysis,<br/>charts, file conversions"]
    SAFE["Both run in AWS-managed isolation,<br/>never on your own servers"]
    CI -.- SAFE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class B,CI run
```

> **Hook:** *Browser = the agent's hands on the web. Code Interpreter = the agent's calculator and lab. Both are sandboxed.*

🖼️ [Open as image](diagrams/agentcore/23-built-in-tools.png)

---

## 24. MCP server on AgentCore Runtime

```mermaid
flowchart LR
    C1["Assistant A"] --> MCP
    C2["Assistant B"] --> MCP
    C3["Framework C"] --> MCP
    MCP["Your MCP server on AgentCore Runtime<br/>streamable HTTP · 0.0.0.0:8000/mcp"] --> OS[("e.g. OpenSearch<br/>vector search")]
    subgraph ST["Stateful MCP — use it for"]
        direction TB
        S1["Progress updates on long calls"]
        S2["Elicitation: ask the user for a<br/>missing parameter mid-call"]
        S1 ~~~ S2
    end
    MCP -.- ST
    TIP["Use the official MCP client session<br/>so every client stays portable"]
    C3 -.- TIP

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class MCP run
```

> **Hook:** *Several assistants, one tool interface → one MCP server. Agent containers use 8080/invocations; MCP servers use 8000/mcp.*

🖼️ [Open as image](diagrams/agentcore/24-mcp-server-on-agentcore-runtime.png)

---

## 25. Evaluations and observability

```mermaid
flowchart TB
    AG["Agent (on AgentCore or elsewhere)"] -->|"OpenTelemetry /<br/>OpenInference traces"| CW[("CloudWatch<br/>GenAI Observability:<br/>sessions · traces · spans")]
    CW --> EV
    subgraph EV["AgentCore Evaluations"]
        direction LR
        ON["Online<br/>scores sampled<br/>live traffic"] ~~~ OD["On-demand Evaluate API<br/>sessionSpans + reference inputs<br/>(good for CI)"] ~~~ BJ["Batch job<br/>over CloudWatch Logs ·<br/>works for agents outside AgentCore"]
    end
    subgraph JD["Judges"]
        direction LR
        J1["Built-in (can't be modified):<br/>correctness · helpfulness · faithfulness ·<br/>goal success · tool selection and<br/>parameter accuracy · harmfulness …"] ~~~ J2["Custom: judge model + prompt +<br/>scale + level (session, trace,<br/>tool call)"] ~~~ J3["Code-based in Lambda ·<br/>DeepEval, AutoEval"]
    end
    EV --> JD
    JD --> RES["Results in CloudWatch → alarm on scores"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class CW,RES run
    class ON,OD,BJ opt
```

> **Hook:** *Traces tell you what the agent did; evaluations tell you whether it did it well. Trajectory (expected tool sequence) and goal success are session-level checks.*

🖼️ [Open as image](diagrams/agentcore/25-evaluations-and-observability.png)

---

## 26. Anatomy of an Agents Classic agent

```mermaid
flowchart LR
    AG(("Bedrock agent<br/>(Classic)"))
    AG --- I["Instructions"]
    AG --- AGR["Action groups<br/>OpenAPI schema or function details ·<br/>Lambda or return of control"]
    AG --- KB["Knowledge Bases<br/>(agentic RAG)"]
    AG --- CI["Code Interpreter"]
    AG --- GR["Guardrails"]
    AG --- MEM["Memory<br/>session summaries"]
    AG --> AL["Alias = deployed snapshot<br/>on-demand or Provisioned Throughput<br/>(routingConfiguration)"]
    AL --> INV["InvokeAgent with the alias ID"]
    X["🟥 Closed to new customers since July 30, 2026"]
    AG -.- X

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class AGR,KB run
    class AL,INV ctrl
    class X warn
```

> **Hook:** *Instructions + action groups + KBs + code + guardrails + memory, published through an alias.*

🖼️ [Open as image](diagrams/agentcore/26-anatomy-of-an-agents-classic-agent.png)

---

## 27. Action groups

```mermaid
flowchart LR
    OA["Tool definition A<br/>OpenAPI 3.0.0 schema (not 3.1)<br/>in S3 or inline · unique operationIds"] --> EXEC{"Who runs it?"}
    FD["Tool definition B<br/>function details: name ·<br/>description · type · required"] --> EXEC
    EXEC -->|"Lambda"| L["Lambda handler dispatches on<br/>apiPath + httpMethod"]
    EXEC -->|"Return of control"| ROC["Your app runs the action<br/>and returns the result"]
    subgraph SAFE["Make it safe"]
        direction TB
        CONF["x-requireConfirmation on sensitive<br/>operations → user must confirm"]
        UI["AMAZON.UserInput action group:<br/>the agent asks for missing parameters<br/>(without it, it may invent them)"]
        CONF ~~~ UI
    end
    EXEC -.- SAFE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class L,ROC run
    class OA,FD opt
    class CONF warn
```

> **Hook:** *Descriptions matter: the model uses them to fill parameters. 3.0.0 not 3.1, confirm dangerous calls, and add UserInput so it asks instead of guessing.*

🖼️ [Open as image](diagrams/agentcore/27-action-groups.png)

---

## 28. Prompt templates and traces

```mermaid
flowchart LR
    IN(["User input"]) --> PRE["1 · Pre-processing<br/>validate: toxic or<br/>off-domain?"]
    PRE --> ORC["2 · Orchestration<br/>plan → call tool / KB /<br/>code → observe → replan"]
    ORC --> KBR["3 · KB response<br/>generation"]
    KBR --> POST["4 · Post-processing<br/>shape the final answer"]
    POST --> OUT(["Answer in chunk.bytes"])
    ADV["Advanced prompts: edit any template or switch a step off ·<br/>custom orchestration = your own Lambda (CustomOrchestrationTrace)"]
    ORC -.- ADV
    subgraph TR["InvokeAgent with enableTrace = true"]
        direction TB
        T1["Trace types: PreProcessing · Orchestration ·<br/>PostProcessing · CustomOrchestration ·<br/>RoutingClassifier · Failure · Guardrail"]
        T2["Persist trace events for auditors ·<br/>🟥 not reasoningContent / chain-of-thought"]
        T1 ~~~ T2
    end
    OUT ~~~ TR

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class PRE,KBR,POST ctrl
    class ORC run
```

> **Hook:** *Four templates: check it → plan it → answer from KB → polish it. Audit with traces, never with the model's raw reasoning.*

🖼️ [Open as image](diagrams/agentcore/28-prompt-templates-and-traces.png)

---

## 29. Agents Classic memory

```mermaid
sequenceDiagram
    autonumber
    participant U as User (memoryId = user-42)
    participant A as Agent
    participant M as Session summaries
    U->>A: Session 1: "I need non-smoking rooms" (sessionId A)
    U->>A: endSession = true (or idleSessionTimeout expires)
    A->>M: SESSION_SUMMARY stored under memoryId
    Note over M: Kept 1–365 days (default 30)
    U->>A: Session 2 next week (sessionId B, same memoryId)
    A->>M: Load summaries for this memoryId
    A-->>U: Books a non-smoking room without being told
```

> **Hook:** *sessionId = this chat (short-term). memoryId = this user (long-term summaries, 1–365 days, default 30).*

🖼️ [Open as image](diagrams/agentcore/29-agents-classic-memory.png)

---

## 30. Multi-agent collaboration (Classic)

```mermaid
flowchart TB
    U(["'Plan my business trip:<br/>check leave, book a hotel'"]) --> SUP["Supervisor agent<br/>plans and delegates"]
    SUP --> HR["HR collaborator<br/>leave balance tool"]
    SUP --> HOT["Hotel-booking collaborator<br/>booking API"]
    HR & HOT --> SUP
    SUP --> OUT(["One combined answer"])
    R1["Save the supervisor before adding collaborators ·<br/>clear, non-overlapping roles"]
    SUP -.- R1
    NEW["Today: build the same supervisor pattern<br/>as code on AgentCore Runtime"]
    OUT -.- NEW

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class SUP ctrl
    class HR,HOT run
```

> **Hook:** *One boss, specialist helpers, one answer. Save the boss first.*

🖼️ [Open as image](diagrams/agentcore/30-multi-agent-collaboration-classic.png)

---

## 31. Exam quick-pick

```mermaid
flowchart TB
    subgraph G2["Agents Classic and concepts"]
        direction LR
        Q8["Agent invents missing values"] --> A8["AMAZON.UserInput"]
        Q9["Confirm before a risky call"] --> A9["x-requireConfirmation"]
        Q10["Audit trail of decisions"] --> A10["enableTrace → persist traces"]
        Q11["Same tool for many assistants"] --> A11["One MCP server"]
        Q12["Fewer LLM calls than ReAct"] --> A12["ReWOO (custom orchestration)"]
        Q13["Keep user summaries 90 days"] --> A13["Memory, 1–365 days"]
        Q14["Too many tools for one agent"] --> A14["Multi-agent split"]
    end
    subgraph G1["AgentCore"]
        direction LR
        Q1["Deploy an agent from<br/>any framework"] --> A1["Runtime"]
        Q2["Standard agent,<br/>least code"] --> A2["Harness"]
        Q3["APIs / Lambda → agent tools"] --> A3["Gateway"]
        Q4["Agent's own OAuth to<br/>third-party tools"] --> A4["Identity (outbound)"]
        Q5["Rules on tool arguments"] --> A5["Policy (Cedar, ENFORCE)"]
        Q6["Remember users across sessions"] --> A6["Memory + a strategy"]
        Q7["Score agent quality in CI"] --> A7["Evaluate API"]
    end

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef a fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12,Q13,Q14 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12,A13,A14 a
```

> **Hook:** *Runtime runs, Harness simplifies, Gateway connects, Identity signs in, Policy says no, Memory remembers, Evaluations grade.*

🖼️ [Open as image](diagrams/agentcore/31-exam-quick-pick.png)
