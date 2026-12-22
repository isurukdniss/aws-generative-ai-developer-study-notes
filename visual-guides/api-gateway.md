# Amazon API Gateway Visual Guide

Pictures of everything in the [API Gateway deep dive](../service-deep-dives/api-gateway.md), which was written from the Amazon API Gateway Developer Guide. Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/api-gateway/`](diagrams/api-gateway/).

**Related guides:** [lambda.md](lambda.md) · [step-functions.md](step-functions.md) · [sqs-sns.md](sqs-sns.md) · API Gateway in end-to-end designs: [architecture-diagrams.md](architecture-diagrams.md)

**Colour key:** 🟦 control / configuration · 🟩 recommended / main path · 🟨 option to weigh · 🟥 trap or limit

---

## Contents

1. [API Gateway at a glance](#1-api-gateway-at-a-glance)
2. [REST, HTTP or WebSocket?](#2-rest-http-or-websocket)
3. [Limits to remember](#3-limits-to-remember)
4. [Endpoint types](#4-endpoint-types)
5. [Integration types](#5-integration-types)
6. [The life of a REST request](#6-the-life-of-a-rest-request)
7. [Choosing access control](#7-choosing-access-control)
8. [Lambda authorizer flow](#8-lambda-authorizer-flow)
9. [Four levels of throttling](#9-four-levels-of-throttling)
10. [Usage plans and API keys](#10-usage-plans-and-api-keys)
11. [Caching](#11-caching)
12. [Stages, deployments and canary releases](#12-stages-deployments-and-canary-releases)
13. [Response streaming](#13-response-streaming)
14. [Requests longer than 29 seconds](#14-requests-longer-than-29-seconds)
15. [Private API vs private integration](#15-private-api-vs-private-integration)
16. [WebSocket APIs](#16-websocket-apis)
17. [Monitoring: Latency vs IntegrationLatency](#17-monitoring-latency-vs-integrationlatency)
18. [API Gateway in GenAI architectures](#18-api-gateway-in-genai-architectures)
19. [Exam quick-pick](#19-exam-quick-pick)

---

## 1. API Gateway at a glance

```mermaid
mindmap
  root((API Gateway))
    API types
      REST
      HTTP
      WebSocket
    Endpoints
      Edge-optimized
      Regional
      Private
    Integrations
      Lambda proxy
      AWS service
      HTTP
      Mock
      VPC link
    Security
      IAM
      Resource policies
      Cognito and JWT
      Lambda authorizers
      WAF and mTLS
    Traffic
      Throttling
      Usage plans
      Caching
      Streaming
    Releases
      Stages
      Canary
    Monitoring
      Latency metrics
      Access logs
      X-Ray
```

> **Hook:** *API Gateway = the front door: who gets in, how fast, in what shape, and to which backend.*

🖼️ [Open as image](diagrams/api-gateway/01-api-gateway-at-a-glance.png)

---

## 2. REST, HTTP or WebSocket?

```mermaid
flowchart TD
    Q{"What does the API need?"}
    Q -->|"Server pushes to the client ·<br/>two-way, real time"| WS["WebSocket API"]
    Q -->|"Any of: API keys + usage plans · request validation ·<br/>WAF · caching · private endpoint · streaming ·<br/>canary · X-Ray · VTL transformation"| REST["🟩 REST API<br/>full feature set"]
    Q -->|"None of those · JWT auth ·<br/>cheapest and lowest latency"| HTTP["HTTP API<br/>Regional only · auto-deploy ·<br/>Cloud Map private integrations"]
    HTTP -.- X["🟥 No usage plans, validation,<br/>WAF, caching or streaming"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class REST run
    class HTTP,WS opt
    class X warn
```

> **Hook:** *REST = everything. HTTP = cheap and simple. WebSocket = the server talks back. One REST-only feature in the question → REST.*

🖼️ [Open as image](diagrams/api-gateway/02-rest-http-or-websocket.png)

---

## 3. Limits to remember

```mermaid
flowchart TB
    subgraph TM["Timeouts"]
        direction LR
        T1["REST integration<br/>29 s (Regional/private can be raised)"] ~~~ T2["HTTP API<br/>30 s, fixed"] ~~~ T3["Streamed REST response<br/>up to 15 min"]
    end
    subgraph SZ["Sizes"]
        direction LR
        S1["Payload<br/>10 MB"] ~~~ S2["WebSocket<br/>128 KB message · 32 KB frames"] ~~~ S3["Cached response<br/>1 MB"]
    end
    subgraph TH["Throttling"]
        direction LR
        H1["Account per Region<br/>10,000 RPS · 5,000 burst"] ~~~ H2["WebSocket<br/>500 new connections/s"] ~~~ H3["Over the limit →<br/>429 Too Many Requests"]
    end
    subgraph CT["Counts and durations"]
        direction LR
        C1["Cache TTL<br/>300 s default · 3,600 s max"] ~~~ C2["WebSocket connection<br/>2 h max · 10 min idle"] ~~~ C3["10 stages · 300 resources ·<br/>10 authorizers per API"]
    end
    TM ~~~ SZ ~~~ TH ~~~ CT

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class T1,T2,T3,S1,S2,S3,H1,H2,C1,C2,C3 ctrl
    class H3 warn
```

> **Hook:** *29 s, 10 MB, 10,000 RPS / 5,000 burst, 300 s cache, 2 h WebSocket. Streaming stretches REST to 15 minutes.*

🖼️ [Open as image](diagrams/api-gateway/03-limits-to-remember.png)

---

## 4. Endpoint types

```mermaid
flowchart LR
    subgraph EO["Edge-optimized · REST default"]
        direction TB
        E1["Clients worldwide"] --> E2["Nearest CloudFront POP"] --> E3["API in one Region"]
        E4["Custom domain certificate<br/>🟥 must be in us-east-1"]
    end
    subgraph RG["Regional"]
        direction TB
        R1["Clients in the same Region"] --> R2["API"]
        R3["Or put your own CloudFront in front ·<br/>certificate in the API's Region"]
    end
    subgraph PV["Private"]
        direction TB
        P1["Clients in a VPC"] --> P2["execute-api<br/>interface endpoint"] --> P3["API"]
        P4["Resource policy required"]
    end
    EO ~~~ RG ~~~ PV

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class E3,R2,P3 run
    class E2,P2 ctrl
    class E4 warn
```

> **Hook:** *Edge = CloudFront built in (cert in us-east-1). Regional = bring your own CloudFront. Private = only from your VPC.*

🖼️ [Open as image](diagrams/api-gateway/04-endpoint-types.png)

---

## 5. Integration types

```mermaid
flowchart TB
    API(["Method"]) --> P["🟩 AWS_PROXY<br/>Lambda gets the whole request ·<br/>returns statusCode, headers, body"]
    API --> A["AWS (non-proxy)<br/>call a service directly with mapping templates:<br/>EventBridge PutEvents · StartExecution ·<br/>SQS · DynamoDB · S3 — no Lambda"]
    API --> H["HTTP_PROXY / HTTP<br/>forward to an HTTP endpoint"]
    API --> M["MOCK<br/>API Gateway answers itself ·<br/>testing, CORS preflight"]
    API --> V["Private<br/>NLB / ALB (Cloud Map for HTTP APIs)<br/>through a VPC link"]
    ASY["Async Lambda from REST:<br/>header X-Amz-Invocation-Type: Event"]
    P -.- ASY

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class P run
    class A,H,M,V opt
```

> **Hook:** *Proxy = pass it all to Lambda. AWS = skip Lambda and call the service. Mock = answer yourself. VPC link = reach inside a VPC.*

🖼️ [Open as image](diagrams/api-gateway/05-integration-types.png)

---

## 6. The life of a REST request

```mermaid
flowchart TB
    C(["Client"]) --> IN
    subgraph IN["1 · Checks before the backend — reject early, pay less"]
        direction LR
        WAF["AWS WAF"] --> TH["Throttling<br/>account · stage · method ·<br/>usage plan"] --> AU["Authorization<br/>IAM · Cognito · JWT ·<br/>Lambda authorizer"] --> VAL["Request validator<br/>params + JSON Schema"]
        TH -->|"over limit"| E429(["429"])
        VAL -->|"invalid"| E400(["400 · no backend cost"])
    end
    IN -->|"valid"| OUT
    subgraph OUT["2 · Cache and backend"]
        direction LR
        CA{"Cache hit?"} -->|"no"| IR["Integration request<br/>mapping template (VTL)"] --> BE["Backend<br/>Lambda · AWS service · HTTP"] --> IRS["Integration response<br/>map errors"] --> RESP(["Method response"])
        CA -->|"yes"| RESP
    end

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class BE run
    class WAF,TH,AU,VAL,IR,IRS ctrl
    class E400,E429 warn
```

> **Hook:** *Filter (WAF) → slow down (throttle) → check who (auth) → check what (validate) → cache → reshape → backend. Reject early, pay less.*

🖼️ [Open as image](diagrams/api-gateway/06-the-life-of-a-rest-request.png)

---

## 7. Choosing access control

```mermaid
flowchart TD
    Q{"Who is calling?"}
    Q -->|"AWS principals: services,<br/>roles, other accounts"| IAM["IAM · SigV4"]
    Q -->|"App users in a<br/>Cognito user pool"| COG["Cognito authorizer (REST)<br/>or JWT authorizer"]
    Q -->|"Users of any OIDC / OAuth IdP<br/>Okta, Entra ID…"| JWT["JWT authorizer<br/>no code: issuer, audience, scopes"]
    Q -->|"Custom logic, header tokens,<br/>fine-grained rules"| LA["Lambda authorizer<br/>TOKEN or REQUEST · returns an IAM policy ·<br/>can call Verified Permissions"]
    Q -->|"Limit by account, IP, VPC<br/>or VPC endpoint"| RP["Resource policy (REST)<br/>aws:SourceVpce"]
    Q -->|"Clients with certificates"| MT["Mutual TLS"]
    X["🟥 API keys are NOT authorization —<br/>they only identify clients for usage plans"]
    LA ~~~ X

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class IAM,COG,JWT,LA,RP,MT ctrl
    class X warn
```

> **Hook:** *AWS caller → IAM. App user → Cognito/JWT. Weird rules → Lambda authorizer. Network fence → resource policy. API key → not security.*

🖼️ [Open as image](diagrams/api-gateway/07-choosing-access-control.png)

---

## 8. Lambda authorizer flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as API Gateway
    participant A as Lambda authorizer
    participant B as Backend
    C->>G: Request with token (TOKEN) or headers/query (REQUEST)
    G->>G: Policy cached for this identity?
    alt not cached
        G->>A: Token / request context
        A-->>G: IAM policy (Allow/Deny) + context
        Note over G: Cache result: default 300 s, max 1 h
    end
    alt Allow
        G->>B: Forward request
        B-->>C: Response
    else Deny
        G-->>C: 403
    end
```

> **Hook:** *The authorizer returns a policy, not a yes/no; API Gateway caches it so the next call skips the Lambda.*

🖼️ [Open as image](diagrams/api-gateway/08-lambda-authorizer-flow.png)

---

## 9. Four levels of throttling

```mermaid
flowchart TB
    L1["1 · AWS Regional limits<br/>fixed"] --> L2["2 · Account, per Region<br/>10,000 RPS · 5,000 burst (raisable)"]
    L2 --> L3["3 · Per API stage and per method"]
    L3 --> L4["4 · Per client · usage plan"]
    L4 --> R(["Request allowed"])
    TB["Token bucket: steady rate + burst ·<br/>narrowest limit wins · over it → 429"]
    L3 -.- TB

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class L1,L2,L3 ctrl
    class L4,R run
```

> **Hook:** *Region → account → stage/method → client. Like a funnel: the narrowest neck decides. 429 means a neck was too narrow.*

🖼️ [Open as image](diagrams/api-gateway/09-four-levels-of-throttling.png)

---

## 10. Usage plans and API keys

```mermaid
flowchart LR
    subgraph CL["Clients"]
        direction TB
        K1["Partner A<br/>x-api-key: aaa"] ~~~ K2["Partner B<br/>x-api-key: bbb"]
    end
    K1 --> GOLD["Usage plan Gold<br/>throttle 100 RPS · burst 200 ·<br/>quota 1M requests / month"]
    K2 --> FREE["Usage plan Free<br/>throttle 5 RPS · burst 10 ·<br/>quota 10,000 / month"]
    GOLD & FREE --> ST["API stages and methods"]
    AUTH["Still add real auth:<br/>IAM · Cognito · JWT · Lambda authorizer"]
    ST -.- AUTH

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class GOLD run
    class FREE opt
```

> **Hook:** *Different limits per customer → usage plans (throttle + quota) keyed by API key. REST only.*

🖼️ [Open as image](diagrams/api-gateway/10-usage-plans-and-api-keys.png)

---

## 11. Caching

```mermaid
flowchart LR
    R(["GET /answer?q=..."]) --> C{"Stage cache<br/>key = path + chosen<br/>headers / query strings"}
    C -->|"hit"| HIT(["Cached response ·<br/>no backend call"])
    C -->|"miss"| BE["Backend"] --> STORE["Store for TTL<br/>300 s default · 3,600 s max"]
    STORE --> OUT(["Response"])
    subgraph NOTE["Know"]
        direction TB
        N1["REST only · per stage · from 0.5 GB · billed hourly"]
        N2["Watch CacheHitCount / CacheMissCount"]
        N3["🟥 Not with streaming · only identical requests —<br/>similar prompts need semantic caching"]
        N1 ~~~ N2 ~~~ N3
    end
    OUT ~~~ NOTE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class HIT run
    class C,STORE ctrl
```

> **Hook:** *The API cache only remembers exact repeats. "What's the refund policy?" and "How do refunds work?" both miss.*

🖼️ [Open as image](diagrams/api-gateway/11-caching.png)

---

## 12. Stages, deployments and canary releases

```mermaid
flowchart LR
    D1["Deployment 1<br/>snapshot"] --> PROD
    D2["Deployment 2<br/>snapshot"] -.->|"canary 10%"| PROD
    subgraph PROD["Stage prod"]
        direction TB
        S1["Own settings: logging,<br/>throttling, caching"]
        S2["Stage variable<br/>alias = live"]
        S1 ~~~ S2
    end
    PROD -->|"function:myfn:${stageVariables.alias}"| LA["Lambda alias live"]
    PROM["Compare metrics →<br/>promote or disable the canary"]
    D2 -.- PROM
    X["🟥 Stage variables need a stage update —<br/>runtime model switching → AppConfig"]
    S2 -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class D1,LA run
    class D2 ctrl
    class X warn
```

> **Hook:** *Deployment = a photo of the API; stage = the frame it hangs in. Canary = hang the new photo for 10% of visitors first.*

🖼️ [Open as image](diagrams/api-gateway/12-stages-deployments-and-canary-releases.png)

---

## 13. Response streaming

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as REST API<br/>transfer mode STREAM
    participant L as Lambda
    participant B as Bedrock
    C->>G: POST /chat
    G->>L: InvokeWithResponseStream<br/>URI ends /response-streaming-invocations
    L->>B: ConverseStream
    loop each contentBlockDelta
        B-->>L: delta
        L-->>G: SSE frame
        G-->>C: SSE frame
    end
    Note over G: REST only · AWS_PROXY or HTTP_PROXY · up to 15 min
    Note over G: No caching, content encoding or VTL response mapping
```

> **Hook:** *STREAM mode = first token fast, bodies over 10 MB, and past 29 s — without WebSockets.*

🖼️ [Open as image](diagrams/api-gateway/13-response-streaming.png)

---

## 14. Requests longer than 29 seconds

```mermaid
flowchart TD
    Q{"Backend takes longer<br/>than 29 s"}
    Q -->|"Client wants the answer<br/>as it's generated"| S["🟩 Response streaming<br/>REST STREAM · up to 15 min"]
    Q -->|"Client can come back later"| A["🟩 Go async<br/>X-Amz-Invocation-Type: Event ·<br/>Step Functions · Bedrock StartAsyncInvoke"]
    Q -->|"Just a bit longer"| T["Raise the timeout<br/>Regional/private REST only ·<br/>costs throttle quota"]
    Q -->|"Long-lived HTTP service"| E["ALB → ECS"]
    X["🟥 HTTP APIs are capped at 30 s ·<br/>edge-optimized can't be raised"]
    T -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class S,A run
    class T,E opt
    class X warn
```

> **Hook:** *Too slow for 29 s? Stream it, queue it, stretch it (Regional only), or move it to ALB.*

🖼️ [Open as image](diagrams/api-gateway/14-requests-longer-than-29-seconds.png)

---

## 15. Private API vs private integration

```mermaid
flowchart TB
    subgraph IN["Private API · inbound private"]
        direction LR
        V1["Client in a VPC<br/>(or on-premises via DX/VPN)"] --> EP["execute-api<br/>interface endpoint"] --> API1["Private API<br/>resource policy: aws:SourceVpce"]
    end
    subgraph OUT["Private integration · outbound private"]
        direction LR
        U["Public client"] --> API2["Public or private API"] --> VL["VPC link"] --> NLB["NLB / ALB<br/>in your VPC"]
    end
    IN ~~~ OUT

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class API1,API2 run
    class EP,VL ctrl
```

> **Hook:** *Private API = who can reach the API (only your VPC). Private integration = what the API can reach (your VPC's load balancers).*

🖼️ [Open as image](diagrams/api-gateway/15-private-api-vs-private-integration.png)

---

## 16. WebSocket APIs

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser
    participant W as WebSocket API
    participant L as Lambda
    participant D as DynamoDB
    C->>W: connect
    W->>L: $connect (authorize here)
    L->>D: store connectionId
    C->>W: {"action":"ask", ...}
    W->>L: route chosen by $request.body.action
    L-->>W: POST @connections/{connectionId} "step 1 done"
    W-->>C: push update
    L-->>W: POST @connections/{connectionId} "final answer"
    W-->>C: push update
    C->>W: close
    W->>L: $disconnect → delete connectionId
    Note over C,W: 2 h max connection · 10 min idle · 128 KB messages
```

> **Hook:** *$connect saves the ID, @connections pushes to it, $disconnect cleans up. For a one-way token stream, REST streaming is simpler.*

🖼️ [Open as image](diagrams/api-gateway/16-websocket-apis.png)

---

## 17. Monitoring: Latency vs IntegrationLatency

```mermaid
flowchart LR
    C(["Client"]) --> G["API Gateway<br/>auth · validation · mapping"]
    G --> B["Backend / model"]
    B --> G
    G --> C
    G -.- LAT["Latency = whole time inside API Gateway"]
    B -.- IL["IntegrationLatency = backend time only"]
    subgraph DX["Diagnose"]
        direction TB
        D1["High Latency, normal IntegrationLatency →<br/>authorizers or transformations"]
        D2["High IntegrationLatency →<br/>slow backend or model"]
        D1 ~~~ D2
    end
    IL ~~~ DX
    subgraph OTH["Also"]
        direction TB
        O1["Count · 4XXError · 5XXError ·<br/>CacheHitCount / Miss"]
        O2["Execution logs + access logs<br/>($context variables)"]
        O3["X-Ray (REST)"]
        O1 ~~~ O2 ~~~ O3
    end
    DX ~~~ OTH

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class G ctrl
    class B run
```

> **Hook:** *Latency minus IntegrationLatency = API Gateway's own overhead.*

🖼️ [Open as image](diagrams/api-gateway/17-monitoring-latency-vs-integrationlatency.png)

---

## 18. API Gateway in GenAI architectures

```mermaid
flowchart TB
    AG(("API Gateway"))
    subgraph R0["Front door"]
        direction LR
        P1["Chatbot front door<br/>REST + WAF + Cognito/JWT +<br/>validation → Lambda → Bedrock"] ~~~ P2["Cheap input checks<br/>JSON Schema before any tokens"] ~~~ P3["Per-tenant limits<br/>usage plans + CountTokens budgets"] ~~~ P4["Internal-only GenAI API<br/>private API + endpoint"]
    end
    subgraph R1["Responses"]
        direction LR
        P5["Streaming chat<br/>REST STREAM + ConverseStream"] ~~~ P6["Long jobs<br/>async invoke · Step Functions ·<br/>StartAsyncInvoke"] ~~~ P7["Real-time agent updates<br/>WebSocket + @connections"]
    end
    subgraph R2["Backends and releases"]
        direction LR
        P8["No-Lambda async<br/>EventBridge · SQS · Step Functions"] ~~~ P9["Model switching<br/>Lambda adapter + AppConfig"] ~~~ P10["Agent tools<br/>REST API as AgentCore Gateway target"] ~~~ P11["Safe releases<br/>canary stages · alias shifting"]
    end
    AG --> R0
    R0 ~~~ R1 ~~~ R2

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class P1,P2,P3,P4,P5,P6,P7,P8,P9,P10,P11 run
```

> **Hook:** *In GenAI apps API Gateway guards the door, checks inputs before you pay for tokens, rations each tenant, and streams the answer back.*

🖼️ [Open as image](diagrams/api-gateway/18-api-gateway-in-genai-architectures.png)

---

## 19. Exam quick-pick

```mermaid
flowchart TB
    subgraph G3["Networking and operations"]
        direction LR
        Q9["Only reachable from our VPC"] --> A9["Private API + execute-api<br/>endpoint + resource policy"]
        Q10["Backend in a private VPC"] --> A10["Private integration<br/>VPC link"]
        Q11["Edge custom domain cert"] --> A11["ACM in us-east-1"]
        Q12["Gateway vs backend time"] --> A12["Latency vs<br/>IntegrationLatency"]
    end
    subgraph G2["Traffic and responses"]
        direction LR
        Q5["Takes longer than 29 s"] --> A5["Stream · async ·<br/>raise Regional timeout"]
        Q6["Stream answer, no WebSocket"] --> A6["REST STREAM +<br/>Lambda proxy"]
        Q7["429 Too Many Requests"] --> A7["Throttling or Lambda<br/>concurrency"]
        Q8["Push progress to browser"] --> A8["WebSocket API<br/>@connections"]
    end
    subgraph G1["Choosing and protecting"]
        direction LR
        Q1["API keys, validation, WAF,<br/>caching, private"] --> A1["REST API"]
        Q2["Simple, cheapest, JWT"] --> A2["HTTP API"]
        Q3["Reject malformed payloads"] --> A3["Request validator<br/>JSON Schema"]
        Q4["Limits per partner"] --> A4["Usage plans<br/>+ API keys"]
    end

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef a fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12 a
```

> **Hook:** *REST for features, HTTP for price, validators to reject early, usage plans per client, streaming past 29 s, AppConfig (not stage variables) to switch models.*

🖼️ [Open as image](diagrams/api-gateway/19-exam-quick-pick.png)
