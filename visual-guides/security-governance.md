# Security and Governance Visual Guide

Pictures of everything the [study notes](../notes/study-notes.md) cover about security, identity, compliance, responsible AI and governance for GenAI on AWS. Most of it comes from sections [12](../notes/study-notes.md#12-security-identity--compliance) and [11](../notes/study-notes.md#11-governance-evaluation--qa), plus the Guardrails, PII, agent-safety and compliance parts of sections 3, 6 and 17. Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/security/`](diagrams/security/).

**Colour key:** 🟦 identity / governance control · 🟩 recommended · 🟨 option to weigh · 🟥 trap, limit, or out of scope

> **Out of scope for the exam** (don't pick them as the answer on their own): Direct Connect, Site-to-Site VPN, Transit Gateway and Trusted Advisor. They appear here only as context.

---

## Contents

**Foundations**
1. [Security and governance at a glance](#1-security-and-governance-at-a-glance)
2. [Shared responsibility for GenAI](#2-shared-responsibility-for-genai)
3. [GenAI Security Scoping Matrix](#3-genai-security-scoping-matrix)

**Protecting prompts and responses**

4. [Defense in depth for one request](#4-defense-in-depth-for-one-request)
5. [Prompt attacks and what stops them](#5-prompt-attacks-and-what-stops-them)
6. [The PII pipeline](#6-the-pii-pipeline)
7. [Masking, anonymization and hashing](#7-masking-anonymization-and-hashing)

**Identity and access**

8. [Who signs in, and with what](#8-who-signs-in-and-with-what)
9. [IAM building blocks](#9-iam-building-blocks)
10. [Controlling who can call which model](#10-controlling-who-can-call-which-model)
11. [Control Tower controls](#11-control-tower-controls)
12. [The GenAI gateway](#12-the-genai-gateway)

**Data and network**

13. [Encryption with KMS](#13-encryption-with-kms)
14. [Secrets](#14-secrets)
15. [Private network paths](#15-private-network-paths)
16. [Security groups vs NACLs](#16-security-groups-vs-nacls)
17. [Edge protection with WAF](#17-edge-protection-with-waf)
18. [Data governance and access to documents](#18-data-governance-and-access-to-documents)
19. [Cross-account patterns](#19-cross-account-patterns)

**Detect, audit and prove**

20. [Config vs CloudTrail vs CloudWatch](#20-config-vs-cloudtrail-vs-cloudwatch)
21. [Threat detection and posture](#21-threat-detection-and-posture)
22. [Keeping telemetry private](#22-keeping-telemetry-private)
23. [Compliance evidence](#23-compliance-evidence)
24. [Regulations and standards](#24-regulations-and-standards)

**Responsible and governed AI**

25. [Responsible AI: eight dimensions](#25-responsible-ai-eight-dimensions)
26. [Safeguarded agents](#26-safeguarded-agents)
27. [Governed delivery: CI/CD and approved stacks](#27-governed-delivery-cicd-and-approved-stacks)
28. [Well-Architected GenAI Lens](#28-well-architected-genai-lens)
29. [Exam quick-pick](#29-exam-quick-pick)

---

## 1. Security and governance at a glance

```mermaid
mindmap
  root((Security and governance))
    Identity
      IAM roles and policies
      IAM Identity Center
      Cognito
      AgentCore Identity
    Access to models
      Approved model ARNs
      SCPs
      GuardrailIdentifier condition
      GenAI gateway
    Prompt safety
      Guardrails
      ApplyGuardrail
      guardContent tags
    Data protection
      KMS and Encryption SDK
      Macie and Comprehend
      Masking and hashing
      Secrets Manager
    Network
      VPC endpoints
      PrivateLink
      WAF
    Detect and audit
      CloudTrail
      Config
      GuardDuty AI Protection
      Inspector
    Compliance
      Audit Manager
      Artifact
      Model Cards
    Responsible AI
      Eight dimensions
      Human review
    Multi-account
      Organizations
      Control Tower controls
      Service Catalog
```

> **Hook:** *Who (identity) · What they can call (access) · What they send (prompt safety) · Where it travels (network) · What gets stored (data) · Proof (audit and compliance).*

🖼️ [Open as image](diagrams/security/01-security-and-governance-at-a-glance.png)

---

## 2. Shared responsibility for GenAI

```mermaid
flowchart TB
    subgraph AWS["🟦 AWS is responsible for"]
        direction LR
        A1["Infrastructure, Regions,<br/>hardware, hypervisor"] ~~~ A2["Bedrock service security,<br/>model hosting"] ~~~ A3["Not training models<br/>on your data"]
    end
    subgraph YOU["🟩 You are responsible for"]
        direction LR
        Y1["IAM, least privilege"] ~~~ Y2["Prompt-injection defense<br/>(like SQL injection)"] ~~~ Y3["Data classification,<br/>PII, encryption choices"] ~~~ Y4["Guardrails config,<br/>logging, retention"]
    end
    AWS ~~~ YOU
    YOU --> HOW["Validate and sanitize input · least privilege ·<br/>pen testing, SAST, DAST · keep SDKs updated"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A1,A2,A3 ctrl
    class Y1,Y3,Y4 run
    class Y2 warn
```

> **Hook:** *AWS secures the model service; you secure what you send it. Prompt injection is your SQL injection.*

🖼️ [Open as image](diagrams/security/02-shared-responsibility-for-genai.png)

---

## 3. GenAI Security Scoping Matrix

```mermaid
flowchart LR
    S1["1 · Consumer app<br/>public chat website<br/>own nothing"] --> S2["2 · Enterprise app<br/>SaaS with GenAI<br/>enterprise agreement"]
    S2 --> S3["3 · Pre-trained model<br/>your app on an FM API<br/>e.g. RAG on Bedrock"]
    S3 --> S4["4 · Fine-tuned model<br/>FM + your data"]
    S4 --> S5["5 · Self-trained model<br/>own everything"]

    classDef c1 fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef c2 fill:#ecfccb,stroke:#4d7c0f,color:#365314
    classDef c3 fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef c4 fill:#ffedd5,stroke:#c2410c,color:#7c2d12
    classDef c5 fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class S1 c1
    class S2 c2
    class S3 c3
    class S4 c4
    class S5 c5
```

> **Hook:** *Left to right = more ownership of the model and data = more security work for you. Most Bedrock apps are scope 3; fine-tuning is scope 4.*

🖼️ [Open as image](diagrams/security/03-genai-security-scoping-matrix.png)

---

## 4. Defense in depth for one request

```mermaid
flowchart TB
    U(["User"]) --> L1
    subgraph L1["1 · Edge"]
        direction LR
        W["WAF<br/>SQLi, XSS, rate, geo"] --> AG["API Gateway<br/>authorizer · JSON Schema validation<br/>· throttling"]
    end
    L1 --> L2
    subgraph L2["2 · Before the model"]
        direction LR
        CP["Comprehend<br/>DetectPiiEntities → redact"] --> AI["ApplyGuardrail<br/>source = INPUT"] --> LV["Lambda validator<br/>dynamic rules"]
    end
    L2 --> L3
    subgraph L3["3 · The model call"]
        direction LR
        BR["Bedrock + guardrail<br/>role with least privilege"]
    end
    L3 --> L4
    subgraph L4["4 · After the model"]
        direction LR
        AO["ApplyGuardrail<br/>source = OUTPUT"] --> HR["Human review<br/>only for flagged cases"]
    end
    L4 --> R(["Response"])

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class W,AG ctrl
    class CP,AI,BR,AO run
```

> **Hook:** *Edge → clean the input → guarded model → check the output. No single layer is enough.*

🖼️ [Open as image](diagrams/security/04-defense-in-depth-for-one-request.png)

---

## 5. Prompt attacks and what stops them

```mermaid
flowchart TB
    subgraph ATT["Attacks"]
        direction LR
        J["Jailbreak<br/>'Do Anything Now'"] ~~~ PI["Direct injection<br/>'ignore the above…'"] ~~~ II["Indirect injection<br/>instructions hidden in<br/>a PDF that RAG retrieves"] ~~~ PL["Prompt leakage<br/>'show your instructions'"]
    end
    ATT --> DEF
    subgraph DEF["🟩 Defense"]
        direction LR
        F["Guardrails PROMPT_ATTACK filter<br/>inputStrength · inputAction = BLOCK"] ~~~ T["InvokeModel? wrap user input in<br/>guardContent tags — else no check"] ~~~ ST["Prompt leakage detection<br/>= Standard tier only"]
    end
    DEF --> NOT
    subgraph NOT["🟥 Not the fix"]
        direction LR
        N1["Denied topics"] ~~~ N2["Word filters"] ~~~ N3["Unchecked tool results<br/>→ ApplyGuardrail them"]
    end

    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class J,PI,II,PL opt
    class F,T,ST run
    class N1,N2,N3 warn
```

> **Hook:** *Injection → prompt-attack filter (Standard tier, guardContent tags on InvokeModel). Denied topics and word filters don't catch it.*

🖼️ [Open as image](diagrams/security/05-prompt-attacks-and-what-stops-them.png)

---

## 6. The PII pipeline

```mermaid
flowchart LR
    subgraph WHERE["Where is the PII?"]
        direction TB
        Q1["Files sitting in S3"]
        Q2["Free text going<br/>to the model"]
        Q3["Model responses"]
        Q4["Data past its<br/>retention date"]
        Q5["Logs and traces"]
    end
    Q1 --> A1["Macie<br/>discovers PII in S3 only<br/>→ EventBridge / Security Hub"]
    Q2 --> A2["Lambda + Comprehend<br/>DetectPiiEntities<br/>redact or mask"]
    Q3 --> A3["Guardrails sensitive-info filter<br/>MASK (keep it useful) or BLOCK<br/>+ custom regex for internal IDs"]
    Q4 --> A4["S3 Lifecycle expiration<br/>🟥 not Object Lock<br/>(that prevents deletion)"]
    Q5 --> A5["🟥 Masking doesn't clean logs:<br/>disable invocation logging for the workload<br/>or sanitize fields · tokenize tool args"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A1,A2,A3,A4 run
    class A5 warn
```

> **Hook:** *At rest in S3 → Macie. On the way in → Comprehend. On the way out → Guardrails. Time's up → Lifecycle. And the logs still hold the original.*

🖼️ [Open as image](diagrams/security/06-the-pii-pipeline.png)

---

## 7. Masking, anonymization and hashing

```mermaid
flowchart TD
    Q{"What do you need to keep?"}
    Q -->|"Partly readable value<br/>e.g. card ending 1234"| M["Masking<br/>•••• •••• •••• 1234<br/>(Glue DataBrew, Redshift masking)"]
    Q -->|"Nothing identifying"| AN["Anonymization<br/>random replace · shuffle · delete<br/>or don't import it at all"]
    Q -->|"Match records without<br/>seeing the value"| H["Hashing + a unique salt per user<br/>defeats rainbow tables · rotate salts"]
    Q -->|"Encrypt before storing<br/>(prompts, docs, embeddings)"| ESDK["AWS Encryption SDK<br/>client-side envelope encryption<br/>with KMS keys"]
    Q -->|"PII inside model text"| RED["Token-level redaction<br/>regex / Comprehend NER<br/>pre- and post-processing · at ingestion too"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class M,AN,H opt
    class ESDK,RED run
```

> **Hook:** *Mask = hide part. Anonymize = remove the link. Hash + salt = compare without revealing.*

🖼️ [Open as image](diagrams/security/07-masking-anonymization-and-hashing.png)

---

## 8. Who signs in, and with what

```mermaid
flowchart TB
    subgraph WF["Employees (workforce)"]
        direction LR
        IDP["Okta / Entra ID<br/>SAML or OIDC"] --> IC["IAM Identity Center<br/>SSO · permission sets · ABAC"] --> TIP["Trusted identity propagation<br/>user identity reaches data services"]
    end
    subgraph CU["Customers (app users)"]
        direction LR
        UP["Cognito User Pool<br/>sign-in, tokens"] --> IP["Cognito Identity Pool<br/>temporary AWS credentials<br/>(e.g. DynamoDB row-level)"]
    end
    subgraph AG["Agents"]
        direction LR
        IN["Inbound: IAM SigV4<br/>or JWT (Cognito)"] --> AID["AgentCore Identity"] --> OUT["Outbound: agent's own<br/>OAuth tokens / API keys"]
    end
    subgraph SV["Services and code"]
        direction LR
        R["IAM roles<br/>temporary credentials<br/>Lambda, Bedrock, agents"]
    end
    WF ~~~ CU ~~~ AG ~~~ SV

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class IC,UP,IP,AID ctrl
    class R run
```

> **Hook:** *Staff → Identity Center. Customers → Cognito. Agents → AgentCore Identity. Code → roles, never long-term keys.*

🖼️ [Open as image](diagrams/security/08-who-signs-in-and-with-what.png)

---

## 9. IAM building blocks

```mermaid
flowchart LR
    subgraph WHO["Principals"]
        direction TB
        U["Users and groups<br/>🟥 long-term credentials"]
        R["🟩 Roles<br/>temporary credentials<br/>assumed by services and apps"]
    end
    subgraph POL["Policy JSON"]
        direction TB
        P["Version · Statement<br/>Effect · Principal · Action<br/>Resource · Condition"]
    end
    WHO --> POL
    POL --> LP["Least privilege:<br/>start broad in dev,<br/>then lock down"]
    AA["IAM Access Analyzer<br/>generates a policy from<br/>actual access activity"] --> LP
    PB["Permissions boundaries<br/>cap what a role can ever do"] --> LP
    MFA["MFA · password policy"] -.-> U

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class R,LP run
    class P,AA,PB ctrl
    class U warn
```

> **Hook:** *Roles over users. Access Analyzer writes the least-privilege policy for you from what was actually used.*

🖼️ [Open as image](diagrams/security/09-iam-building-blocks.png)

---

## 10. Controlling who can call which model

```mermaid
flowchart TB
    ORG["AWS Organizations"] --> SCP["SCP<br/>deny unapproved models<br/>account-wide"]
    ORG --> BP["Bedrock policies<br/>apply versioned guardrails centrally"]
    SCP --> ACC
    BP --> ACC
    subgraph ACC["In each account"]
        direction LR
        ID["IAM policy<br/>bedrock:InvokeModel only on<br/>approved model / inference profile ARNs"] ~~~ ABAC["ABAC<br/>team tags in conditions"] ~~~ GI["Condition key<br/>bedrock:GuardrailIdentifier<br/>= caller must attach the guardrail"]
    end
    ACC --> CALL(["Allowed model call,<br/>always guarded"])

    CRI["Cross-Region inference?<br/>SCP must allow every destination Region<br/>(global: aws:RequestedRegion = unspecified)"]
    SCP -.- CRI

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class SCP,BP,ID,ABAC,GI ctrl
    class CALL run
    class CRI opt
```

> **Hook:** *SCP sets the ceiling, IAM grants the model ARN, GuardrailIdentifier forces the guardrail.*

🖼️ [Open as image](diagrams/security/10-controlling-who-can-call-which-model.png)

---

## 11. Control Tower controls

```mermaid
flowchart LR
    CT["Control Tower<br/>multi-account landing zone<br/>'guardrails' are now 'controls'<br/>applied per OU"] --> PR
    CT --> PA
    CT --> DE
    PR["🟦 Preventive<br/>SCPs (and RCPs)<br/>stop the action"]
    PA["🟨 Proactive<br/>CloudFormation hooks<br/>check before provisioning"]
    DE["🟩 Detective<br/>AWS Config rules<br/>find it after the fact"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class PR ctrl
    class PA opt
    class DE run
```

> **Hook:** *Preventive = block (SCP). Proactive = check the template (hooks). Detective = report drift (Config).*

🖼️ [Open as image](diagrams/security/11-control-tower-controls.png)

---

## 12. The GenAI gateway

```mermaid
flowchart LR
    T1(["Team A app"]) --> APIGW
    T2(["Team B app"]) --> APIGW
    APIGW["API Gateway<br/>WAF · authorizer<br/>usage plans + API keys"] --> L["Lambda gateway<br/>route to model · apply Guardrails<br/>count tokens per team · quotas · log"]
    L --> B["Bedrock"]
    L --> S["SageMaker endpoint"]
    L --> CFG["AppConfig<br/>routing rules, failover flags"]
    L --> OBS["CloudWatch metrics<br/>per team"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class APIGW,L run
    class CFG,OBS ctrl
```

> **Hook:** *One front door for every model: auth, routing, cost tracking, rate limits, safety and observability. Teams never call models directly.*

🖼️ [Open as image](diagrams/security/12-the-genai-gateway.png)

---

## 13. Encryption with KMS

```mermaid
flowchart TB
    subgraph KEYS["KMS key types"]
        direction LR
        K1["AWS-owned<br/>invisible to you"] ~~~ K2["AWS-managed<br/>aws/service · rotated yearly"] ~~~ K3["🟩 Customer-managed<br/>$1/month · your policy<br/>optional rotation"]
    end
    KEYS --> ENV
    subgraph ENV["Envelope encryption"]
        direction LR
        KEK["KMS key"] -->|"encrypts"| DK["Data key"] -->|"encrypts"| D["Your data<br/>docs, prompts, embeddings"]
    end
    ENV --> AUD["Every key use is logged in CloudTrail"]
    SYM["Symmetric AES-256 (default)<br/>or asymmetric"]
    K3 -.- SYM

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class K3 run
    class KEK,AUD ctrl
```

> **Hook:** *Need control over the key policy or audit of every use → customer-managed key. The KMS key wraps a data key; the data key encrypts the data.*

🖼️ [Open as image](diagrams/security/13-encryption-with-kms.png)

---

## 14. Secrets

```mermaid
flowchart TD
    Q{"What are you storing?"}
    Q -->|"Database passwords,<br/>API keys that must rotate"| SM["🟩 Secrets Manager<br/>automatic rotation via Lambda<br/>RDS integration · multi-Region replicas"]
    Q -->|"Config values,<br/>simple secrets"| PS["SSM Parameter Store<br/>simpler, cheaper"]
    Q -->|"An agent's credentials<br/>for third-party tools"| AI["AgentCore Identity<br/>OAuth tokens / API keys"]
    Q -->|"Model IDs, feature flags"| AC["AppConfig<br/>change without redeploying"]

    X["🟥 Never hard-code keys or put them<br/>in Lambda environment variables in plain text"]
    SM -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class SM run
    class PS,AI,AC opt
    class X warn
```

> **Hook:** *Rotates → Secrets Manager. Just config → Parameter Store. Agent's tool login → AgentCore Identity.*

🖼️ [Open as image](diagrams/security/14-secrets.png)

---

## 15. Private network paths

```mermaid
flowchart LR
    subgraph VPC["Your VPC (private subnets, no IGW or NAT needed)"]
        direction TB
        APP["App / Lambda"]
        IE["Interface endpoint (ENI)<br/>bedrock-runtime · SageMaker<br/>Comprehend Medical · CloudWatch Logs<br/>+ private DNS + endpoint policy"]
        GE["Gateway endpoint<br/>S3 and DynamoDB only · free"]
        APP --> IE
        APP --> GE
    end
    IE -->|"PrivateLink<br/>stays on the AWS network"| SVC["AWS service"]
    GE --> S3[("S3 / DynamoDB")]

    ONP["On-premises → Direct Connect / VPN<br/>🟥 out of scope as answers"]
    ONP -.-> VPC
    NB["PrivateLink to your own service:<br/>NLB on the provider side, ENI on the consumer side"]
    SVC -.- NB

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class IE,GE run
    class ONP warn
```

> **Hook:** *S3 and DynamoDB → gateway endpoint (free). Everything else, Bedrock included → interface endpoint. Sensitive training data → PrivateLink.*

🖼️ [Open as image](diagrams/security/15-private-network-paths.png)

---

## 16. Security groups vs NACLs

```mermaid
flowchart LR
    NET(["Traffic"]) --> NACL["NACL — subnet level<br/>STATELESS: allow return traffic too<br/>allow AND deny rules<br/>rules evaluated in number order"]
    NACL --> SG["Security group — ENI level<br/>STATEFUL: return traffic automatic<br/>allow rules only"]
    SG --> I["Instance / ENI"]
    FL["VPC Flow Logs<br/>record accepted and rejected traffic"]
    NACL -.- FL

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class NACL ctrl
    class SG run
```

> **Hook:** *Need to DENY an IP → NACL. Security groups can only allow.*

🖼️ [Open as image](diagrams/security/16-security-groups-vs-nacls.png)

---

## 17. Edge protection with WAF

```mermaid
flowchart LR
    subgraph RULES["WAF rules (layer 7)"]
        direction TB
        R1["SQL injection"]
        R2["Cross-site scripting"]
        R3["Rate-based rules"]
        R4["Geo blocking · IP sets"]
    end
    RULES --> WAF{"AWS WAF"}
    WAF --> T1["API Gateway"]
    WAF --> T2["ALB"]
    WAF --> T3["CloudFront"]
    WAF --> T4["AppSync"]
    WAF --> T5["Cognito"]
    WAF -.-> USE["Use it in front of<br/>customer-facing chatbots"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class WAF,USE run
```

> **Hook:** *WAF guards the HTTP front door; Guardrails guard the prompt behind it. A public chatbot needs both.*

🖼️ [Open as image](diagrams/security/17-edge-protection-with-waf.png)

---

## 18. Data governance and access to documents

```mermaid
flowchart TB
    subgraph LAKE["Data lake"]
        direction LR
        GDC["Glue Data Catalog<br/>lineage: where data came from,<br/>how it was transformed"] --> LF["Lake Formation<br/>row, column, cell filters<br/>tag-based policies · RAM sharing"]
    end
    subgraph RAG["RAG answers only from what the user may see"]
        direction LR
        MKB["Managed KB<br/>document-level ACL filtering"] ~~~ META["Metadata filters<br/>(department, tenant)"] ~~~ SRC["Source URI, version, owner<br/>in chunk metadata → citations"]
    end
    subgraph APPS["Managed assistants"]
        direction LR
        QB["Q Business / Kendra<br/>source ACLs<br/>🟥 closed to new customers"] ~~~ QK["AWS Quick<br/>Identity Center · row-level security"]
    end
    LAKE ~~~ RAG ~~~ APPS

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class MKB,SRC,QK run
    class GDC,LF,META ctrl
    class QB warn
```

> **Hook:** *Tables → Lake Formation filters. Documents → KB ACLs and metadata filters. Always carry the source with the chunk.*

🖼️ [Open as image](diagrams/security/18-data-governance-and-access-to-documents.png)

---

## 19. Cross-account patterns

```mermaid
flowchart TB
    subgraph P1["OpenSearch in account A, Bedrock in account B"]
        direction LR
        OS["OpenSearch<br/>remote-inference ML connector"] -->|"assumes role"| ROLE["IAM role in account B<br/>allows bedrock:InvokeModel"] --> BR["Bedrock embeddings"]
    end
    subgraph P2["Share ML lineage"]
        direction LR
        LG["Default lineage group"] -->|"AWS RAM"| ACC2["Other account accepts"]
    end
    subgraph P3["Share governed data"]
        direction LR
        LFD["Lake Formation tables"] -->|"AWS RAM"| ACC3["Consumer account"]
    end
    subgraph P4["Central monitoring"]
        direction LR
        LOGS["Invocation logs (same account and Region)"] -->|"cross-account observability<br/>or S3 replication"| CEN["Central account"]
    end
    P1 ~~~ P2 ~~~ P3 ~~~ P4

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class ROLE ctrl
    class BR,ACC2,ACC3,CEN run
```

> **Hook:** *Calling across accounts → a role in the target account. Sharing resources across accounts → AWS RAM.*

🖼️ [Open as image](diagrams/security/19-cross-account-patterns.png)

---

## 20. Config vs CloudTrail vs CloudWatch

```mermaid
flowchart TB
    subgraph CFG["AWS Config — WHAT changed"]
        direction LR
        C1["Resource configuration history"] ~~~ C2["Rules + remediation<br/>e.g. invocation logging turned off"]
    end
    subgraph CT["CloudTrail — WHO did it, WHEN"]
        direction LR
        T1["Management events<br/>on by default · InvokeModel, Converse"] ~~~ T2["Data events<br/>off by default · S3 objects, Lambda,<br/>InvokeAgent"] ~~~ T3["Insights events<br/>unusual API activity"]
    end
    subgraph CW["CloudWatch — HOW it's running"]
        direction LR
        W1["Metrics · alarms"] ~~~ W2["Logs · Logs Insights"] ~~~ W3["Dashboards"]
    end
    CFG ~~~ CT ~~~ CW
    RET["CloudTrail keeps 90 days →<br/>trail to S3 + Athena for longer"]
    CT --> RET

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class C1,C2 opt
    class T1,T2,T3 ctrl
    class W1,W2,W3 run
```

> **Hook:** *Config = what. CloudTrail = who. CloudWatch = how.*

🖼️ [Open as image](diagrams/security/20-config-vs-cloudtrail-vs-cloudwatch.png)

---

## 21. Threat detection and posture

```mermaid
flowchart LR
    GD["GuardDuty AI Protection<br/>reads CloudTrail for Bedrock,<br/>AgentCore, SageMaker AI<br/>credential misuse · guardrail removal ·<br/>unusual model access"] --> SH
    INS["Inspector<br/>vulnerabilities and network exposure<br/>EC2 · ECR images (also in CI/CD) · Lambda"] --> SH
    MAC["Macie<br/>PII in S3"] --> SH
    CFGR["Config rules<br/>misconfigurations"] --> SH
    SH["Security Hub<br/>one place for findings"] --> EB["EventBridge<br/>→ automated remediation"]
    TA["Trusted Advisor<br/>🟥 out of scope as an answer"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class GD,INS,MAC run
    class SH,EB ctrl
    class TA warn
```

> **Hook:** *GuardDuty = threats. Inspector = vulnerabilities. Macie = PII in S3. Security Hub = all of them in one list.*

🖼️ [Open as image](diagrams/security/21-threat-detection-and-posture.png)

---

## 22. Keeping telemetry private

```mermaid
flowchart TB
    P["Prompts and responses in logs<br/>and traces can hold PII"] --> F1 & F2 & F3 & F4
    F1["CloudWatch Logs<br/>data protection policies<br/>(mask / audit)"]
    F2["Guardrails sensitive-info filter<br/>before logging · or drop content<br/>from spans"]
    F3["KMS on log groups and S3 ·<br/>separate IAM access for logs"]
    F4["VPC endpoints for Bedrock,<br/>CloudWatch Logs and X-Ray"]
    F1 & F2 & F3 & F4 --> W["Watch the controls:<br/>Config rule if logging is disabled ·<br/>GuardDuty on CloudTrail"]
    N["Invocation logging destination must be in<br/>the same account and Region"]
    W -.- N

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class F1,F2,F3,F4 run
    class P warn
```

> **Hook:** *Observability data is sensitive data: mask it, encrypt it, keep it private, and alarm if logging changes.*

🖼️ [Open as image](diagrams/security/22-keeping-telemetry-private.png)

---

## 23. Compliance evidence

```mermaid
flowchart TB
    subgraph AWSP["Proof about AWS"]
        direction LR
        ART["AWS Artifact<br/>download AWS's ISO, PCI DSS,<br/>SOC reports and agreements"]
    end
    subgraph YOURS["Proof about YOUR workload"]
        direction LR
        AM["Audit Manager<br/>GenAI Best Practices Framework v2<br/>each workload account + Region<br/>automated + manual evidence"] ~~~ MC["SageMaker Model Cards<br/>intended use · risk · evaluation<br/>versioned, PDF export"] ~~~ EV["Evaluation reports in S3 ·<br/>Glue Data Catalog lineage ·<br/>Bedrock invocation logs"]
    end
    AWSP ~~~ YOURS
    YOURS --> X["🟥 Audit Manager collects evidence —<br/>it is NOT a compliance certification"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class AM,MC,EV run
    class ART ctrl
    class X warn
```

> **Hook:** *Artifact = AWS's homework. Audit Manager = collecting yours. Neither makes you compliant by itself.*

🖼️ [Open as image](diagrams/security/23-compliance-evidence.png)

---

## 24. Regulations and standards

```mermaid
mindmap
  root((Rules to know))
    Data protection and industry
      HIPAA - health data
      PCI DSS - card data
      GDPR - EU personal data
      CCPA - California consumers
    Assurance programs
      SOC 1 - financial reporting
      SOC 2 - internal controls
      SOC 3 - public SOC 2 summary
      FedRAMP - US government
    AI-specific
      EU AI Act - risk-based, first comprehensive AI law
      Algorithmic Accountability Act - US impact assessments
      ISO IEC 42001 2023 - AI management systems
```

> **Hook:** *Data laws (HIPAA, PCI, GDPR, CCPA), audit reports (SOC 1/2/3, FedRAMP), AI rules (EU AI Act, AAA, ISO 42001).*

🖼️ [Open as image](diagrams/security/24-regulations-and-standards.png)

---

## 25. Responsible AI: eight dimensions

```mermaid
flowchart TB
    subgraph D["Dimension → AWS tool"]
        direction LR
        V["Veracity and robustness"] --> V2["Bedrock evaluations (robustness)<br/>+ contextual grounding"]
        S["Safety"] --> S2["Guardrails content filters<br/>+ toxicity evaluation"]
        P["Privacy and security"] --> P2["Guardrails PII filters ·<br/>Macie · Comprehend"]
        E["Explainability"] --> E2["SageMaker Clarify*"]
        F["Fairness"] --> F2["SageMaker Clarify* (bias) ·<br/>BOLD dataset in Bedrock evals"]
        T["Transparency"] --> T2["Model Cards ·<br/>AI Service Cards"]
        C["Controllability"] --> C2["Model Monitor* · A2I* ·<br/>human approval steps"]
        G["Governance"] --> G2["ML governance ·<br/>Audit Manager"]
    end
    N["* closed to new customers July 30, 2026 —<br/>still valid exam answers"]
    D ~~~ N

    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class V,S,P,E,F,T,C,G opt
    class V2,S2,P2,E2,F2,T2,C2,G2 run
```

> **Hook:** *"Very Safe Private Explanations Fairly Told, Controlled and Governed." Watermarking isn't a Guardrails feature — Amazon image models embed it themselves.*

🖼️ [Open as image](diagrams/security/25-responsible-ai-eight-dimensions.png)

---

## 26. Safeguarded agents

```mermaid
flowchart TB
    subgraph STOP["Stopping conditions"]
        direction LR
        S1["Max iterations<br/>(loop counter / max cycles)"] ~~~ S2["Token or cost<br/>budget per task"] ~~~ S3["Wall-clock time"] ~~~ S4["Goal check passes<br/>→ stop now"]
    end
    subgraph TO["Timeouts"]
        direction LR
        T1["TimeoutSeconds<br/>on Task states"] ~~~ T2["HeartbeatSeconds<br/>on callbacks"] ~~~ T3["Lambda timeout ·<br/>SDK read timeout"]
    end
    subgraph BND["Boundaries"]
        direction LR
        B1["Least-privilege IAM<br/>role per tool"] ~~~ B2["Permissions<br/>boundaries"] ~~~ B3["AgentCore Policy (Cedar)<br/>deny by default, outside<br/>the agent's code"] ~~~ B4["Guardrails on tool<br/>inputs and outputs"]
    end
    subgraph HUM["Humans and failures"]
        direction LR
        H1["Human approval<br/>.waitForTaskToken<br/>before payments, deletes"] ~~~ H2["Circuit breakers on<br/>failing tools and models"] ~~~ H3["Risky action groups:<br/>x-requireConfirmation"]
    end
    STOP ~~~ TO ~~~ BND ~~~ HUM

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class B1,B2,B3,B4 ctrl
    class H1 run
```

> **Hook:** *An agent needs brakes (stopping conditions), a clock (timeouts), a fence (boundaries) and a supervisor (human approval).*

🖼️ [Open as image](diagrams/security/26-safeguarded-agents.png)

---

## 27. Governed delivery: CI/CD and approved stacks

```mermaid
flowchart LR
    SRC["Code + prompts<br/>in Git"] --> CP["CodePipeline"]
    CP --> CB["CodeBuild<br/>unit tests · prompt regression ·<br/>evaluation jobs · Inspector image scan"]
    CB --> GATE{"Quality gate<br/>scores and scans pass?"}
    GATE -->|"no"| STOPX["Block the release"]
    GATE -->|"yes"| IAC["Deploy with<br/>CloudFormation / CDK"]
    IAC --> CAN["Canary release<br/>auto-rollback on alarms"]

    SC["Service Catalog<br/>pre-approved GenAI stacks<br/>teams launch themselves"]
    CDK["Reusable CDK constructs<br/>for approved patterns"]
    SC -.-> IAC
    CDK -.-> IAC

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class CB,CAN run
    class SC,CDK ctrl
    class STOPX warn
```

> **Hook:** *Security scans and prompt regression tests are build steps, not afterthoughts. Service Catalog = the approved menu.*

🖼️ [Open as image](diagrams/security/27-governed-delivery-ci-cd-and-approved-stacks.png)

---

## 28. Well-Architected GenAI Lens

```mermaid
flowchart TB
    subgraph LIFE["GenAI lifecycle (each phase checked against every pillar)"]
        direction LR
        L1["Scoping"] --> L2["Model selection"] --> L3["Model customization"] --> L4["Development and integration"] --> L5["Deployment"] --> L6["Continuous improvement"]
    end
    subgraph PIL["Six pillars"]
        direction LR
        P1["Operational excellence"] ~~~ P2["Security"] ~~~ P3["Reliability"] ~~~ P4["Performance efficiency"] ~~~ P5["Cost optimization"] ~~~ P6["Sustainability"]
    end
    LIFE ~~~ PIL
    PIL --> WAT["Well-Architected Tool:<br/>review template with the GenAI Lens<br/>+ a custom lens shared with the OU<br/>in the same Region"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class P2 run
    class WAT ctrl
```

> **Hook:** *Scope → Select → Customize → Develop → Deploy → Improve, checked against six pillars.*

🖼️ [Open as image](diagrams/security/28-well-architected-genai-lens.png)

---

## 29. Exam quick-pick

```mermaid
flowchart TB
    subgraph G1["Identity and access"]
        direction LR
        Q1["Employees sign in with Okta / Entra"] --> A1["IAM Identity Center"]
        Q2["App users sign in"] --> A2["Cognito"]
        Q3["Least-privilege policy from usage"] --> A3["IAM Access Analyzer"]
        Q4["Block unapproved models org-wide"] --> A4["SCP"]
        Q5["Force a guardrail on every call"] --> A5["bedrock:GuardrailIdentifier"]
    end
    subgraph G2["Data and network"]
        direction LR
        Q6["PII in S3 files"] --> A6["Macie"]
        Q7["PII in text before the model"] --> A7["Comprehend"]
        Q8["Private path to Bedrock"] --> A8["Interface endpoint"]
        Q9["Rotating DB password"] --> A9["Secrets Manager"]
        Q10["Row / column access to tables"] --> A10["Lake Formation"]
    end
    subgraph G3["Detect and prove"]
        direction LR
        Q11["Who called the model?"] --> A11["CloudTrail"]
        Q12["Config drifted from policy"] --> A12["AWS Config"]
        Q13["Stolen keys, model abuse"] --> A13["GuardDuty"]
        Q14["Download AWS's SOC report"] --> A14["AWS Artifact"]
        Q15["Collect evidence for a framework"] --> A15["Audit Manager"]
    end

    G1 ~~~ G2 ~~~ G3

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef a fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12,Q13,Q14,Q15 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12,A13,A14,A15 a
```

> **Hook:** *Read the cue, name the service — then check it isn't on the out-of-scope list.*

🖼️ [Open as image](diagrams/security/29-exam-quick-pick.png)
