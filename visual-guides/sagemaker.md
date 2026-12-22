# Amazon SageMaker AI Visual Guide

Pictures of everything the [study notes](../notes/study-notes.md) cover about Amazon SageMaker AI (mainly [section 9](../notes/study-notes.md#9-managing-models-with-sagemaker-ai), plus the SageMaker parts of sections 4, 8, 11, 13 and 17). Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/sagemaker/`](diagrams/sagemaker/).

**Colour key:** 🟦 setup / governance · 🟩 recommended / current · 🟨 option to weigh · 🟥 limit, trap, or closed to new customers

> **Availability (checked December 2026):** since **July 30, 2026**, **Clarify, Model Monitor, Ground Truth, A2I, Role Manager**, Debugger, Geospatial, Mechanical Turk and Studio Lab are **closed to new customers**. Ground Truth Plus reached end of support on June 30, 2026. The exam may still use them as answers, so the diagrams show what they do **and** the replacement.

---

## Contents

**The platform**
1. [SageMaker AI at a glance](#1-sagemaker-ai-at-a-glance)
2. [The ML workflow](#2-the-ml-workflow)
3. [Bedrock or SageMaker?](#3-bedrock-or-sagemaker)

**Data**

4. [Preparing data](#4-preparing-data)
5. [Feature Store: online vs offline](#5-feature-store-online-vs-offline)
6. [Ground Truth labeling](#6-ground-truth-labeling)

**Deploying**

7. [Choosing an inference option](#7-choosing-an-inference-option)
8. [Asynchronous inference, step by step](#8-asynchronous-inference-step-by-step)
9. [Batch Transform tuning](#9-batch-transform-tuning)
10. [Many models on one endpoint](#10-many-models-on-one-endpoint)
11. [Deployment guardrails and shadow tests](#11-deployment-guardrails-and-shadow-tests)

**Hosting LLMs**

12. [Why LLM hosting is different](#12-why-llm-hosting-is-different)
13. [Loading a large model](#13-loading-a-large-model)
14. [Scaling an LLM endpoint](#14-scaling-an-llm-endpoint)
15. [Making models smaller](#15-making-models-smaller)

**MLOps**

16. [The FM customization lifecycle](#16-the-fm-customization-lifecycle)
17. [Model Registry approval](#17-model-registry-approval)
18. [Lineage tracking across accounts](#18-lineage-tracking-across-accounts)

**Responsible AI, governance and operations**

19. [Clarify, Model Monitor and A2I — and their replacements](#19-clarify-model-monitor-and-a2i--and-their-replacements)
20. [Model Monitor: the four drifts](#20-model-monitor-the-four-drifts)
21. [A2I human review loop](#21-a2i-human-review-loop)
22. [ML governance](#22-ml-governance)
23. [Monitoring an endpoint](#23-monitoring-an-endpoint)
24. [Resilience across Regions](#24-resilience-across-regions)
25. [Security and networking](#25-security-and-networking)
26. [Edge deployment](#26-edge-deployment)
27. [Exam quick-pick](#27-exam-quick-pick)

---

## 1. SageMaker AI at a glance

```mermaid
mindmap
  root((SageMaker AI))
    Data
      Data Wrangler in Canvas
      Processing jobs
      Feature Store
      Ground Truth - closed to new
    Build and train
      Training jobs
      JumpStart models
      Managed MLflow
      Pipelines
    Deploy
      Real-time endpoints
      Serverless inference
      Asynchronous inference
      Batch Transform
      Inference components
      Deployment guardrails
    LLM hosting
      LMI containers
      DJL Serving
      Triton and TorchServe
    MLOps
      Model Registry
      Lineage Tracking
      Unified Studio
    Responsible AI
      Clarify - closed to new
      Model Monitor - closed to new
      A2I - closed to new
    Governance
      Model Cards
      Model Dashboard
      Role Manager - closed to new
    Edge
      Neo and Greengrass
```

> **Hook:** *Bedrock rents you a model; SageMaker gives you the whole workshop — data, training, hosting and MLOps — and you run the machines.*

🖼️ [Open as image](diagrams/sagemaker/01-sagemaker-ai-at-a-glance.png)

---

## 2. The ML workflow

```mermaid
flowchart LR
    S3[("S3<br/>data and<br/>model artifacts")]
    ECR[("ECR<br/>training and<br/>inference images")]

    S3 --> PREP["Prepare<br/>Data Wrangler · Processing<br/>Feature Store"]
    PREP --> TRAIN["Train and evaluate<br/>training jobs · MLflow"]
    ECR --> TRAIN
    TRAIN --> REG["Register<br/>Model Registry<br/>+ Model Card"]
    REG --> DEP["Deploy<br/>endpoint · async<br/>batch · serverless"]
    ECR --> DEP
    DEP --> MON["Monitor<br/>CloudWatch · drift"]
    MON -.retrain.-> PREP

    PIPE["SageMaker Pipelines<br/>automates the whole loop"]
    PIPE -.-> TRAIN

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class S3,ECR ctrl
    class PREP,TRAIN,REG,DEP,MON run
```

> **Hook:** *Images from ECR, data from S3: prepare → train → register → deploy → monitor → (retrain).*

🖼️ [Open as image](diagrams/sagemaker/02-the-ml-workflow.png)

---

## 3. Bedrock or SageMaker?

```mermaid
flowchart TD
    Q{"What does the team need?"}
    Q -->|"Fastest time to value,<br/>no infrastructure,<br/>pay per token"| B["🟩 Amazon Bedrock"]
    Q -->|"Full control, open-weight or custom models,<br/>own instance types, network isolation"| J["SageMaker JumpStart / endpoints<br/>runs in your VPC<br/>pay per instance-hour"]
    Q -->|"Trained in SageMaker,<br/>want serverless hosting"| CMI["Bedrock Custom Model Import"]

    J --> E1["Evaluate with Clarify FM evaluation<br/>(closed to new customers)"]
    B --> E2["Evaluate with Bedrock Evaluations"]

    NB["🟥 SageMaker endpoints don't format input:<br/>your app sends the model's JSON (or CSV)"]
    J -.- NB

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class B,E2 run
    class J,CMI opt
    class NB,E1 warn
```

> **Hook:** *Bedrock = serverless, per token. SageMaker = your VPC, your instances, per hour. Trained in SageMaker but want serverless → Custom Model Import.*

🖼️ [Open as image](diagrams/sagemaker/03-bedrock-or-sagemaker.png)

---

## 4. Preparing data

```mermaid
flowchart LR
    SRC[("S3 · Athena · Redshift<br/>EMR · Snowflake · Databricks<br/>50+ SaaS sources")] --> DW

    subgraph DW["Data Wrangler (now in SageMaker Canvas)"]
        direction TB
        R["Data quality report<br/>target leakage · class imbalance<br/>outliers · duplicates"]
        T["300+ transforms<br/>or pandas / PySpark"]
        BAL["Balance: SMOTE,<br/>over/under-sampling"]
    end

    DW --> OUT1[("S3")]
    DW --> OUT2["Feature Store"]
    DW --> OUT3["Pipelines"]

    PROC["SageMaker Processing<br/>S3 → your container → S3<br/>(reuse an existing Python container)"]
    TROUBLE["🟥 Fails? Check the IAM role<br/>and instance quotas (Service Quotas)"]
    DW -.- TROUBLE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class R,T,BAL run
    class PROC opt
    class TROUBLE warn
```

> **Hook:** *Clicks → Data Wrangler. Your own code in your own container → Processing. "Leakage" or "imbalance" in a question → Data Wrangler's report.*

🖼️ [Open as image](diagrams/sagemaker/04-preparing-data.png)

---

## 5. Feature Store: online vs offline

```mermaid
flowchart LR
    ING["Ingest<br/>streaming or batch"] --> FG["Feature group<br/>tagged, searchable, reusable"]
    FG --> ON["🟩 Online store<br/>low-latency lookups"]
    FG --> OFF["Offline store in S3<br/>Glue or Iceberg tables"]
    ON --> RT(["Real-time inference"])
    OFF --> GLUE["Glue Data Catalog table<br/>created automatically"]
    GLUE --> ATH["Athena queries"]
    ATH --> TR(["Training datasets"])

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class ON run
    class OFF,GLUE opt
```

> **Hook:** *Online = serve now (milliseconds). Offline = train later (S3 + Athena).*

🖼️ [Open as image](diagrams/sagemaker/05-feature-store-online-vs-offline.png)

---

## 6. Ground Truth labeling

```mermaid
flowchart LR
    RAW[("Unlabeled data in S3")] --> GT{"Ground Truth job"}
    GT --> AUTO["Automated data labeling<br/>active learning<br/>up to 70% cheaper"]
    GT --> HUM["Human labelers"]
    HUM --> W1["Mechanical Turk"]
    HUM --> W2["Private team"]
    HUM --> W3["Vendors"]
    AUTO --> LAB[("Labeled dataset")]
    W1 & W2 & W3 --> LAB

    X1["🟥 Ground Truth: closed to new customers July 30, 2026"]
    X2["🟥 Ground Truth Plus: end of support June 30, 2026"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class AUTO run
    class X1,X2 warn
```

> **Hook:** *Ground Truth = labels. The model labels the easy items, humans label the hard ones.*

🖼️ [Open as image](diagrams/sagemaker/06-ground-truth-labeling.png)

---

## 7. Choosing an inference option

```mermaid
flowchart TD
    Q{"Traffic pattern?"}
    Q -->|"Steady, needs low latency"| RT["🟩 Real-time endpoint<br/>persistent instances<br/>autoscaling"]
    Q -->|"Intermittent, idle gaps,<br/>can accept cold starts"| SL["Serverless inference<br/>scales to zero"]
    Q -->|"Large payloads or long jobs,<br/>caller can wait"| AS["Asynchronous inference<br/>≤ 1 GB payload · ≤ 1 hour<br/>S3 in/out · SNS · scales to zero"]
    Q -->|"Score a whole dataset offline"| BT["Batch Transform<br/>no endpoint left running"]

    RT --> MM["Many models?<br/>→ see diagram 10"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class RT run
    class SL,AS,BT opt
```

> **Hook:** *Now → real-time. Sometimes → serverless. Big and slow → async. Everything at once → batch.*

🖼️ [Open as image](diagrams/sagemaker/07-choosing-an-inference-option.png)

---

## 8. Asynchronous inference, step by step

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S3I as S3 input
    participant EP as Async endpoint
    participant Q as Internal queue
    participant S3O as S3 output
    participant SNS as SNS topic
    C->>S3I: Upload payload (up to 1 GB)
    C->>EP: InvokeEndpointAsync(InputLocation)
    EP-->>C: OutputLocation (returns at once)
    EP->>Q: Queue the request
    Q->>EP: Process (up to 1 hour)
    EP->>S3O: Write result
    EP->>SNS: Success or error notification
    SNS-->>C: Notify
    Note over EP: Scales to zero when the queue is empty
```

> **Hook:** *Drop it in S3, get a receipt, hear back by SNS.*

🖼️ [Open as image](diagrams/sagemaker/08-asynchronous-inference-step-by-step.png)

---

## 9. Batch Transform tuning

```mermaid
flowchart TB
    subgraph JOB["The job"]
        direction LR
        IN[("S3 dataset")] --> BT["Batch Transform job"] --> OUT[("S3 predictions")]
    end
    subgraph KNOBS["Too slow? Turn these knobs"]
        direction LR
        K1["BatchStrategy =<br/>MultiRecord"] ~~~ K2["MaxConcurrentTransforms ↑"] ~~~ K3["MaxPayloadInMB<br/>(right-size)"] ~~~ K4["More instances"]
    end
    JOB --> KNOBS

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class K1,K2,K3 run
```

> **Hook:** *Batch Transform slow? MultiRecord, more concurrency, right-size the payload.*

🖼️ [Open as image](diagrams/sagemaker/09-batch-transform-tuning.png)

---

## 10. Many models on one endpoint

```mermaid
flowchart TB
    subgraph MME["Multi-model endpoint — many similar models"]
        direction LR
        M1["Model A"] ~~~ M2["Model B"] ~~~ M3["Model C"] ~~~ N1["same container,<br/>loaded from S3<br/>on demand"]
    end
    subgraph MCE["Multi-container endpoint — different frameworks"]
        direction LR
        C1["PyTorch container"] ~~~ C2["TensorFlow container"] ~~~ N2["invoke one<br/>directly"]
    end
    subgraph IC["🟩 Inference components — many LoRA adapters"]
        direction LR
        B["Base LLM"] --> A1["LoRA adapter 1"]
        B --> A2["LoRA adapter 2"]
        A1 ~~~ N3["each copy scales on its own<br/>can scale to zero<br/>metric: InvocationsPerCopy"]
    end
    subgraph PIPE["Inference pipeline — steps in sequence"]
        direction LR
        P1["Pre-process"] --> P2["Model"] --> P3["Post-process"]
    end
    MME ~~~ MCE ~~~ IC ~~~ PIPE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef note fill:#f8fafc,stroke:#94a3b8,color:#334155
    class B,A1,A2 run
    class M1,M2,M3,C1,C2,P1,P2,P3 opt
    class N1,N2,N3 note
```

> **Hook:** *Many similar models → multi-model. Different frameworks → multi-container. Many LoRA adapters on one base, each scaling alone → inference components. Steps in sequence → inference pipeline.*

🖼️ [Open as image](diagrams/sagemaker/10-many-models-on-one-endpoint.png)

---

## 11. Deployment guardrails and shadow tests

```mermaid
flowchart TB
    subgraph GR["Deployment guardrails (blue/green)"]
        direction LR
        AAO["All at once<br/>shift 100%"]
        CAN["🟩 Canary<br/>small slice → bake → rest"]
        LIN["Linear<br/>equal steps"]
    end
    GR --> AL{"CloudWatch alarm<br/>during baking?"}
    AL -->|"yes"| RB["Auto-rollback<br/>to the blue fleet"]
    AL -->|"no"| DONE["Green fleet takes all traffic"]

    subgraph SH["Shadow test — before release"]
        direction LR
        PRD["Production variant<br/>answers users"]
        SHV["Shadow variant<br/>gets a copy, answers nobody"]
    end
    SH --> CMP["Compare latency, errors, quality<br/>→ promote the shadow"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class CAN,DONE run
    class RB warn
```

> **Hook:** *Shadow = test with real traffic, zero user risk. Canary/linear = release a bit at a time; an alarm rolls it back automatically.*

🖼️ [Open as image](diagrams/sagemaker/11-deployment-guardrails-and-shadow-tests.png)

---

## 12. Why LLM hosting is different

```mermaid
flowchart TB
    subgraph GPU["1 · GPU memory is the real limit"]
        direction LR
        W["Model weights"] ~~~ KV["KV cache<br/>grows with context length<br/>× concurrent requests"]
    end
    subgraph TP0["2 · So capacity = token throughput, not CPU"]
        direction LR
        INST["Big LLM → ml.p4d.24xlarge (GPU)"] ~~~ INST2["Small NER model → ml.c5.9xlarge (CPU)"] ~~~ INST3["UltraServers:<br/>Trn2, P6e-GB200"]
    end
    subgraph FIX["3 · How to fit it and go fast"]
        direction LR
        LMI["🟩 LMI containers<br/>vLLM · TensorRT-LLM"] ~~~ TP["Tensor parallelism<br/>split across GPUs"] ~~~ CB["Continuous /<br/>rolling batching"] ~~~ QZ["Quantization<br/>fit a smaller GPU"]
    end
    subgraph SRV["Model servers to recognise"]
        direction LR
        S1["DJL Serving<br/>(built by Amazon)"] ~~~ S2["Triton"] ~~~ S3["TorchServe"] ~~~ S4["Deep Learning<br/>Containers"]
    end
    GPU --> TP0 --> FIX --> SRV

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class LMI,TP,CB,QZ run
    class KV warn
    class INST,INST2,INST3 opt
```

> **Hook:** *Classic ML runs out of CPU; LLMs run out of GPU memory (weights + KV cache). LMI + tensor parallelism + rolling batching.*

🖼️ [Open as image](diagrams/sagemaker/12-why-llm-hosting-is-different.png)

---

## 13. Loading a large model

```mermaid
flowchart TD
    A[("Model artifacts in S3")] --> B{"How big?"}
    B -->|"> 30 GB on an instance<br/>without local disk"| C["Raise VolumeSizeInGB<br/>above the model size"]
    B -->|"> 40 GB"| D["Raise ModelDataDownloadTimeoutInSeconds"]
    B -->|"Health check times out<br/>while loading"| E["Raise ContainerStartupHealthCheckTimeoutInSeconds"]
    A --> F["🟩 ModelDataSource: S3 prefix,<br/>CompressionType = None<br/>(uncompressed or pre-sharded → faster load)"]
    C & D & E & F --> G["Endpoint InService"]
    G --> H["Keep warm capacity<br/>for spiky traffic (loading takes minutes)"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class F,H run
    class C,D,E opt
```

> **Hook:** *30 → disk, 40 → download timeout, slow start → health-check timeout. Don't tar.gz a giant model.*

🖼️ [Open as image](diagrams/sagemaker/13-loading-a-large-model.png)

---

## 14. Scaling an LLM endpoint

```mermaid
flowchart TD
    Q{"Traffic shape?"}
    Q -->|"Token counts vary a lot"| T["🟩 Target tracking on a custom<br/>tokens-per-instance metric<br/>(or concurrent requests)"]
    Q -->|"Predictable daily peaks"| S["Scheduled scaling"]
    Q -->|"Long idle periods"| Z["Scale to zero:<br/>serverless · async ·<br/>inference components"]
    Q -->|"Many adapters, each with own load"| IC["Inference components<br/>scale per copy (InvocationsPerCopy)"]

    X["🟥 Invocations per instance or CPU<br/>misleads for LLMs — one request can be<br/>10 tokens or 10,000"]
    T -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class T run
    class S,Z,IC opt
    class X warn
```

> **Hook:** *Scale LLMs on tokens, not on request counts or CPU.*

🖼️ [Open as image](diagrams/sagemaker/14-scaling-an-llm-endpoint.png)

---

## 15. Making models smaller

```mermaid
flowchart LR
    BIG["Large model"] --> QZ["Quantization<br/>fewer bits per weight"]
    BIG --> PR["Pruning<br/>remove weights"]
    BIG --> KD["Knowledge distillation<br/>train a small student<br/>from the big teacher"]
    BIG --> LORA["LoRA / adapters<br/>train small add-on weights,<br/>share one base model"]
    QZ & PR & KD --> SM["Smaller, cheaper, faster model"]
    LORA --> ICX["Many adapters<br/>on one endpoint"]
    NOTE["Measure first — avoid premature optimization"]
    SM -.- NOTE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class SM,ICX run
```

> **Hook:** *Fewer bits (quantize), fewer weights (prune), smaller model (distill), small add-ons (LoRA).*

🖼️ [Open as image](diagrams/sagemaker/15-making-models-smaller.png)

---

## 16. The FM customization lifecycle

```mermaid
flowchart LR
    A["1 · Adapt<br/>LoRA / adapters"] --> V["2 · Version<br/>Model Registry<br/>package group"]
    V --> AP{"3 · Approve?"}
    AP -->|"Approved"| EB["EventBridge<br/>status-change event"]
    EB --> PL["4 · Deploy automatically<br/>SageMaker Pipelines /<br/>CodePipeline"]
    PL --> RS["5 · Release safely<br/>canary / linear<br/>+ shadow tests"]
    RS --> RB["6 · Roll back<br/>previous approved version<br/>or auto-rollback"]
    RS --> RET["7 · Retire and replace<br/>model IDs in AppConfig /<br/>Parameter Store"]
    AP -->|"Rejected"| A

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class A,PL,RS run
    class V,EB ctrl
```

> **Hook:** *Adapt → Version → Approve → EventBridge → Deploy → Release safely → Roll back / Retire.*

🖼️ [Open as image](diagrams/sagemaker/16-the-fm-customization-lifecycle.png)

---

## 17. Model Registry approval

```mermaid
stateDiagram-v2
    [*] --> PendingManualApproval: register model version
    PendingManualApproval --> Approved: reviewer approves
    PendingManualApproval --> Rejected: reviewer rejects
    Approved --> Rejected: problem found later
    Rejected --> Approved: fixed and re-reviewed
    Approved --> [*]: EventBridge → CI/CD deploys it
```

> **Hook:** *Every version starts Pending. "Approved" is the trigger EventBridge listens for.*

🖼️ [Open as image](diagrams/sagemaker/17-model-registry-approval.png)

---

## 18. Lineage tracking across accounts

```mermaid
flowchart LR
    subgraph A1["Account A (owner)"]
        E["Lineage entities<br/>trial component · trial · experiment<br/>context · action · artifact · association"]
        LG["Default lineage group"]
        E --> LG
    end
    LG -->|"share with AWS RAM<br/>(all entities or none)"| R["Account B<br/>accepts the share"]
    R --> QL["QueryLineage API"]

    X["🟥 AddAssociation links entities —<br/>it is NOT how you share them"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class LG,R run
    class E ctrl
    class X warn
```

> **Hook:** *Cross-account lineage = RAM share of the default lineage group.*

🖼️ [Open as image](diagrams/sagemaker/18-lineage-tracking-across-accounts.png)

---

## 19. Clarify, Model Monitor and A2I — and their replacements

```mermaid
flowchart TB
    subgraph OLD["🟥 Closed to new customers July 30, 2026 (still exam answers)"]
        direction LR
        CL["Clarify<br/>bias (pre- and post-training)<br/>+ explainability (SHAP)"]
        MM["Model Monitor<br/>data · model · bias ·<br/>feature-attribution drift"]
        A2["A2I<br/>human review of<br/>low-confidence results"]
        RM["Role Manager<br/>persona IAM roles"]
    end
    subgraph NEW["🟩 Suggested replacements"]
        direction LR
        CLn["Bias metrics in pandas / scikit-learn<br/>+ open-source SHAP + SageMaker MLflow<br/>+ Bedrock Evaluations for FMs"]
        MMn["Open-source SageMaker AI monitoring solutions<br/>(MLflow, Evidently AI, Athena, Lambda, EventBridge)<br/>+ QuickSight + CloudWatch"]
        A2n["No named AWS replacement:<br/>build a review step yourself<br/>(e.g. Step Functions waitForTaskToken)"]
        RMn["IAM roles · Identity Center permission sets ·<br/>IAM Access Analyzer · CloudFormation/CDK"]
    end
    CL --> CLn
    MM --> MMn
    A2 --> A2n
    RM --> RMn

    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class CL,MM,A2,RM warn
    class CLn,MMn,A2n,RMn run
```

> **Hook:** *Clarify = why and is it fair. Model Monitor = has it drifted. A2I = ask a human. On the exam they're still right; in new AWS accounts use the replacements.*

🖼️ [Open as image](diagrams/sagemaker/19-clarify-model-monitor-and-a2i-and-their-replacements.png)

---

## 20. Model Monitor: the four drifts

```mermaid
flowchart TD
    BASE["Baseline<br/>from training data"] --> JOB["Scheduled monitoring job<br/>on captured endpoint traffic"]
    JOB --> D1["Data quality<br/>statistics, missing columns, nulls"]
    JOB --> D2["Model quality<br/>accuracy, precision vs ground truth"]
    JOB --> D3["Bias drift<br/>(with Clarify)"]
    JOB --> D4["Feature attribution drift<br/>(NDCG, with Clarify)"]
    D1 & D2 & D3 & D4 --> CW["CloudWatch alarm"]
    CW --> ACT["Investigate or retrain<br/>(Pipelines)"]

    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class D1,D2,D3,D4 opt
    class ACT run
```

> **Hook:** *Data, Model, Bias, Attribution — "DMBA" — each compared against a baseline.*

🖼️ [Open as image](diagrams/sagemaker/20-model-monitor-the-four-drifts.png)

---

## 21. A2I human review loop

```mermaid
flowchart LR
    IN(["Document or image"]) --> ML["Textract / Rekognition /<br/>your model"]
    ML --> C{"Confidence<br/>≥ threshold?"}
    C -->|"yes"| OK(["Use the result"])
    C -->|"no — or random audit sample"| H["Human reviewer<br/>(A2I work team)"]
    H --> OK2(["Corrected result<br/>→ S3, can retrain the model"])

    X["🟥 A2I closed to new customers July 30, 2026"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class OK,OK2 run
    class X warn
```

> **Hook:** *Low confidence → a human checks it. Built in for Textract forms and Rekognition moderation.*

🖼️ [Open as image](diagrams/sagemaker/21-a2i-human-review-loop.png)

---

## 22. ML governance

```mermaid
flowchart TB
    subgraph MC["Model Cards (CreateModelCard)"]
        direction LR
        C1["Content: intended use,<br/>risk rating, evaluation,<br/>limitations"]
        C2["ModelCardStatus<br/>tracks approval"]
        C3["Immutable, versioned history<br/>· PDF export"]
    end
    T["🟥 Only CONTENT edits create a new version —<br/>status changes don't. Put new evidence in the content."]
    MC --- T

    MD["Model Dashboard<br/>every model in the account"]
    RM["🟥 Role Manager — closed to new customers"]
    EV["Compliance evidence:<br/>Model Cards + evaluation reports in S3<br/>+ Glue Data Catalog lineage + invocation logs"]

    MC --> EV
    MD --> EV

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class C1,C2,C3,MD ctrl
    class T,RM warn
    class EV run
```

> **Hook:** *Model Card = the model's passport. Change the evidence, not just the stamp.*

🖼️ [Open as image](diagrams/sagemaker/22-ml-governance.png)

---

## 23. Monitoring an endpoint

```mermaid
flowchart TB
    subgraph LAT["Where the time goes"]
        direction LR
        REQ(["Request"]) --> OV["SageMaker overhead<br/>OverheadLatency"] --> MOD["Your model container<br/>ModelLatency"] --> RES(["Response"])
    end
    subgraph CWM["CloudWatch AWS/SageMaker"]
        direction LR
        M1["Invocations ·<br/>InvocationsPerCopy"] ~~~ M2["4XX errors = caller's fault<br/>5XX errors = model/server fault"] ~~~ M4["CPU · GPU · memory<br/>utilization"]
    end
    subgraph AUD["Audit and threats"]
        direction LR
        CT["CloudTrail<br/>who changed endpoints"] ~~~ GD["GuardDuty AI Protection<br/>unusual model access"]
    end
    LAT --> CWM
    CWM ~~~ AUD

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class OV,MOD run
    class CT,GD ctrl
```

> **Hook:** *Slow? ModelLatency high → your model. OverheadLatency high → SageMaker's side. 4XX = caller, 5XX = model.*

🖼️ [Open as image](diagrams/sagemaker/23-monitoring-an-endpoint.png)

---

## 24. Resilience across Regions

```mermaid
flowchart TB
    U(["Users"]) --> R53{"Route 53<br/>failover routing<br/>+ health checks"}
    R53 -->|"primary"| E1["SageMaker endpoint<br/>Region A"]
    R53 -.->|"if A fails"| E2["SageMaker endpoint<br/>Region B"]
    S3A[("S3 artifacts<br/>Region A")] -->|"S3 Cross-Region Replication"| S3B[("S3 artifacts<br/>Region B")]
    S3A --> E1
    S3B --> E2

    NB["Bedrock cross-Region inference<br/>does NOT apply to SageMaker endpoints"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class E1 run
    class E2 opt
    class NB warn
```

> **Hook:** *Self-hosted models fail over the old way: two Regions, Route 53, replicated artifacts.*

🖼️ [Open as image](diagrams/sagemaker/24-resilience-across-regions.png)

---

## 25. Security and networking

```mermaid
flowchart LR
    subgraph VPC["Your VPC"]
        APP["App"] --> EP["SageMaker runtime<br/>interface endpoint<br/>(PrivateLink)"]
        EPT["Endpoint / training job<br/>in your subnets"]
    end
    EP --> SM["SageMaker AI"]
    SM --> EPT
    EPT --> S3G[("S3 via gateway endpoint")]

    D{"Container must call<br/>a VPC API?"}
    D -->|"yes"| VA["Endpoint with VPC access<br/>(not network isolation)"]
    D -->|"no internet at all"| NI["Network isolation"]

    K["KMS for volumes and artifacts ·<br/>IAM execution role, least privilege ·<br/>PrivateLink for sensitive training data"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class EP,VA run
    class K ctrl
    class NI warn
```

> **Hook:** *Network isolation blocks everything — including the VPC API your container needs. Then use VPC access instead.*

🖼️ [Open as image](diagrams/sagemaker/25-security-and-networking.png)

---

## 26. Edge deployment

```mermaid
flowchart LR
    M["Trained model"] --> NEO["SageMaker Neo<br/>compile once"]
    NEO --> T1["ARM"]
    NEO --> T2["Intel"]
    NEO --> T3["NVIDIA"]
    T1 & T2 & T3 --> GG["Deploy with<br/>AWS IoT Greengrass"]
    X["🟥 Edge Manager — discontinued April 26, 2024<br/>(a distractor if it appears)"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class NEO,GG run
    class X warn
```

> **Hook:** *Neo compiles, Greengrass ships. Edge Manager is gone.*

🖼️ [Open as image](diagrams/sagemaker/26-edge-deployment.png)

---

## 27. Exam quick-pick

```mermaid
flowchart TB
    subgraph G1["Data and training"]
        direction LR
        Q12["Leakage / imbalance report"] --> A12["Data Wrangler (Canvas)"]
        Q11["Reuse a Python container<br/>for preprocessing"] --> A11["SageMaker Processing"]
        Q9["Version + approve models"] --> A9["Model Registry"]
        Q10["Document intended use and risk"] --> A10["Model Cards"]
    end
    subgraph G2["Deploying"]
        direction LR
        Q7["1 GB payload, 1-hour job"] --> A7["Async inference"]
        Q6["Many LoRA adapters,<br/>each scaling on its own"] --> A6["Inference components"]
        Q4["Safe rollout with auto-rollback"] --> A4["Deployment guardrails<br/>canary / linear"]
        Q5["Test a new model on live traffic,<br/>no user impact"] --> A5["Shadow test"]
    end
    subgraph G3["Responsible AI and hosting"]
        direction LR
        Q1["Bias or explainability"] --> A1["Clarify"]
        Q2["Drift in production"] --> A2["Model Monitor"]
        Q3["Human check on low confidence"] --> A3["A2I"]
        Q8["Trained in SageMaker,<br/>want serverless"] --> A8["Bedrock Custom<br/>Model Import"]
    end

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef a fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12 a
```

> **Hook:** *Read the cue, name the tool — then check whether the question wants the classic answer or the current replacement.*

🖼️ [Open as image](diagrams/sagemaker/27-exam-quick-pick.png)
