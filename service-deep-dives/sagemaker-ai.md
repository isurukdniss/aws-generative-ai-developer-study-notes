# Amazon SageMaker AI Notes

> 🖼️ **Prefer pictures?** The [SageMaker AI visual guide](../visual-guides/sagemaker.md) has diagrams of most of these topics.

Study notes on **Amazon SageMaker AI** for the AIP-C01 exam, written from the [SageMaker AI Developer Guide](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html) (checked December 2026). On this exam, SageMaker AI is the answer when you need **control over the model or its infrastructure**: hosting open-weight models, deep fine-tuning, custom containers and MLOps. If a managed model and a simple API are enough, the answer is usually **Bedrock**.

> **Recent changes:** Several features have been **closed to new customers since July 30, 2026**: Clarify, Model Monitor, Ground Truth, A2I and Role Manager among them ([section 13](#13-features-closed-to-new-customers)). Newer additions: **serverless model customization**, **GenAI Evaluation**, **generative AI model monitoring**, **inference recommendations**, **cross-Region inference routing** and **OpenAI-compatible endpoints**. New features take time to reach an exam, so learn the classic ones first.

---

## Contents
1. [What SageMaker AI is](#1-what-sagemaker-ai-is)
2. [Bedrock or SageMaker AI?](#2-bedrock-or-sagemaker-ai)
3. [Limits to remember](#3-limits-to-remember)
4. [Preparing data](#4-preparing-data)
5. [Training](#5-training)
6. [Customizing foundation models](#6-customizing-foundation-models)
7. [The four inference options](#7-the-four-inference-options)
8. [Several models on one endpoint](#8-several-models-on-one-endpoint)
9. [Hosting LLMs](#9-hosting-llms)
10. [Auto scaling](#10-auto-scaling)
11. [Safe deployments and testing](#11-safe-deployments-and-testing)
12. [MLOps: registry, pipelines, MLflow, lineage](#12-mlops-registry-pipelines-mlflow-lineage)
13. [Features closed to new customers](#13-features-closed-to-new-customers)
14. [Evaluating and monitoring](#14-evaluating-and-monitoring)
15. [Security](#15-security)
16. [Cost](#16-cost)
17. [SageMaker AI in GenAI architectures](#17-sagemaker-ai-in-genai-architectures)
18. [Exam cues and traps](#18-exam-cues-and-traps)

---

## 1. What SageMaker AI is
- A managed service to **prepare data, train, customize, deploy and monitor** ML models and foundation models.
- **The names:** in December 2024 the service was renamed **SageMaker AI**. Plain **"Amazon SageMaker"** now means the wider platform for data, analytics and AI, used through **SageMaker Unified Studio**. APIs, IAM policies and CLI commands still say `sagemaker`.
- **How everything runs:** SageMaker pulls a **container image from ECR**, reads data or model files from **S3**, runs on **`ml.*` instances**, and acts through an **IAM execution role**.

| Part | What it's for |
|---|---|
| **Studio** | Web IDE: JupyterLab, Code Editor, jobs, endpoints |
| **Canvas** | No-code ML, and the home of **Data Wrangler** |
| **JumpStart** | Hub of pretrained and foundation models to deploy, fine-tune or evaluate |
| **Processing, training and transform jobs** | Temporary compute that starts, does one job and stops |
| **Endpoints** | Hosted models you invoke |
| **HyperPod** | Long-lived clusters for very large training and inference |
| **Pipelines, Model Registry, MLflow** | Automation, versions and approval, experiment tracking |

---

## 2. Bedrock or SageMaker AI?

| | **Bedrock** | **SageMaker AI** |
|---|---|---|
| Infrastructure | None to manage | You choose instances, containers and scaling |
| Pricing | Mostly per token | Mostly per **instance-hour** |
| Models | Catalog of managed models, plus imports | **Any** model: JumpStart, Hugging Face or your own |
| Built-in GenAI features | Knowledge Bases, Guardrails, Agents, Flows | None of these on the endpoint; you add them |
| Customization depth | Managed fine-tuning and distillation | Full control over method, data, code and hardware |
| Choose it for | Fastest start, variable traffic | Custom or open-weight models, special hardware, steady high volume, full network isolation |

**They work together**
- **Custom Model Import:** train in SageMaker AI, then run the model **serverless on Bedrock**. It uses on-demand throughput and supports only certain architectures. **Bedrock batch inference isn't supported** for imported models.
- Bedrock **Guardrails** can check text from a SageMaker model through the **`ApplyGuardrail`** API.

---

## 3. Limits to remember

| Item | Value |
|---|---|
| **Real-time** inference | Payload **25 MB**; **60 s** response, **8 minutes** when streaming |
| **Serverless** inference | Payload **4 MB**; **60 s**; memory **1 to 6 GB**; image up to **10 GB**; up to **200** concurrent per endpoint; **no GPU** |
| **Asynchronous** inference | Payload **1 GB**; up to **1 hour** |
| **Batch transform** | Datasets of many GB, runs for **days**; each mini-batch up to **100 MB** |
| Inference pipeline | **2 to 15** containers |
| Rolling deployment batch | **5% to 50%** of the fleet |
| Instance pools | Up to **5** instance types, in priority order |
| Managed Spot Training savings | Up to **90%** |
| Savings Plans | Up to **64%** |
| Warm pool keep-alive | Up to **60 minutes** per job |

---

## 4. Preparing data

| Tool | Use it for |
|---|---|
| **Processing jobs** | Run your own script or container for cleaning, feature engineering or evaluation. S3 in, S3 out |
| **Data Wrangler** (in Canvas) | Visual data preparation: import, profile and transform |
| **Feature Store** | Share the same features between training and inference |
| **Ground Truth** | Human labeling (closed to new customers) |

**Feature Store**
- **Online store:** the latest value, in milliseconds, for **real-time inference** (`GetRecord`).
- **Offline store:** full history in **S3**, for **training and batch**. Query it with Athena. Table format is **Glue** (default) or **Iceberg** (recommended; compaction makes queries faster).
- With both turned on, the stores stay in sync. That prevents **training-serving skew**, where the model sees different features in production than in training.
- The **in-memory** online tier doesn't replicate to an offline store.

---

## 5. Training

| Feature | What it does |
|---|---|
| **Training job** | Starts instances, trains, writes the model to S3 and shuts down |
| **Automatic model tuning** | Runs many jobs to find the best **hyperparameters** for a metric you choose |
| **Managed Spot Training** | Up to 90% cheaper on Spot capacity. Use **checkpoints to S3** so an interrupted job resumes. It **never falls back to On-Demand**: if there's no Spot capacity by `MaxWaitTimeInSeconds`, the job stops |
| **Warm pools** | Keep instances alive between jobs for faster restarts. You pay for them |
| **Training plans** | **Reserve GPU or Trainium capacity** for set dates, for training jobs, HyperPod, endpoints or Studio |
| **HyperPod** | A persistent, self-healing cluster (**Slurm or EKS**) that replaces faulty nodes and resumes jobs. For training that lasts weeks or uses many GPUs |

**Distributed training**
- **Data parallelism:** every GPU has a full copy of the model and a different slice of the data. Start here when the **dataset** is large.
- **Model parallelism:** the model is split across GPUs. Use it when the **model doesn't fit** on one GPU.

**Reading training data**
- **File mode** (default) downloads everything first. **Fast file mode** streams from S3 as needed, so jobs start sooner and need less disk. **FSx for Lustre** and EFS are also supported.

---

## 6. Customizing foundation models
Try the cheaper fix first: **prompt engineering → RAG → fine-tuning**. RAG adds **knowledge** that changes; fine-tuning changes **behavior** (style, format, a specific task).

**How the model learns**

| Technique | Training data | Best for |
|---|---|---|
| **SFT** (supervised fine-tuning) | Prompt and ideal response | Style, format, domain tasks |
| **DPO** (direct preference optimization) | Prompt with a **chosen** and a **rejected** response | Matching human preferences, avoiding bad outputs |
| **RLVR** (reinforcement learning, verifiable rewards) | Prompts and a **reward function in code** | Answers that can be checked: math, code, facts |
| **RLAIF** (reinforcement learning, AI feedback) | Prompts and an **LLM judge** | Subjective quality |
| **Multi-turn RL** | Prompts and an agent environment | Agents that work in several steps |
| **Distillation** | A **teacher** model's outputs | A smaller, cheaper, faster **student** |

**How much of the model changes**

| | **LoRA** | **Full fine-tuning (FFT)** |
|---|---|---|
| Trains | Small **adapter**; base weights stay frozen | **All** weights |
| Cost and time | Low | High |
| Output | Small file that still needs the base model (or merge it in) | Full model |
| Choose for | **Most cases**; many adapters on one base model | Large domain shifts with a big, high-quality dataset |
| Risk | Slightly less depth | **Catastrophic forgetting** on small datasets |

**Where it runs**

| | **Serverless customization** | **Training jobs** | **HyperPod** |
|---|---|---|---|
| Instances | None to pick | You pick them | Persistent cluster |
| Best for | Quick experiments and production jobs without operations work | Custom setups | Large-scale, long or repeated jobs |

- **Data format:** JSONL for SFT, DPO, RLVR and RLAIF.
- **Deployment:** customized **Amazon Nova** models deploy to **Bedrock**. Customized **open-weight** models deploy to **SageMaker endpoints**.
- **JumpStart private hubs** limit which foundation models your teams can use, and can be shared across accounts through AWS RAM.

---

## 7. The four inference options

| | **Real-time** | **Serverless** | **Asynchronous** | **Batch transform** |
|---|---|---|---|---|
| Traffic | Steady, low latency | **Intermittent**, unpredictable | Queued; caller can wait | A whole dataset, offline |
| Max payload | 25 MB | 4 MB | **1 GB** | Large datasets |
| Max time | 60 s (8 min streaming) | 60 s | **1 hour** | Days |
| Scales to zero | Only with **inference components** | **Yes** | **Yes** | No endpoint at all |
| GPU | Yes | **No** | Yes | Yes |
| Pay for | Instance time | Compute per request | Instance time | Instance time during the job |
| Watch out for | Idle cost | **Cold starts** | Results aren't immediate | Not for live requests |

- **Serverless:** remove cold starts with **Provisioned Concurrency**. No GPU and a 6 GB memory limit make it a poor fit for LLMs.
- **Asynchronous:** the request points to an object in **S3**, the response goes to S3, and **SNS** can send success and error notifications.
- **Batch transform:** set `SplitType` to `Line` to split files into mini-batches, then tune `MaxPayloadInMB` and `MaxConcurrentTransforms` for speed.
- **OpenAI-compatible API:** real-time endpoints accept Chat Completions requests, so existing OpenAI SDK, LangChain or Strands code needs only a new URL and a short-lived bearer token.

---

## 8. Several models on one endpoint

| Option | How it works | Choose it when |
|---|---|---|
| **Multi-model endpoint (MME)** | Many models share **one container**, loaded from S3 on demand | Hundreds of similar models with the **same framework**, some rarely used. Accepts cold starts |
| **Multi-container endpoint** | Different containers, each called directly or in sequence | Models with **different frameworks** |
| **Inference pipeline** | 2 to 15 containers run **in order** | Pre-processing → model → post-processing |
| **Inference components** | Each model gets its own CPU, GPU and memory share, copies and scaling | **Foundation models** sharing GPUs. Each can **scale to zero** |
| **Adapter inference components** | Many **LoRA adapters** on one base model | One base model with a variant per customer or task |
| **Production variants** | Several versions with **traffic weights** | **A/B testing** |

---

## 9. Hosting LLMs
**Why it's different:** an LLM is limited by **GPU memory** (weights plus the **KV cache**, which grows with context length and concurrency) and token throughput, not by CPU.

**Tools**
- **LMI (Large Model Inference) containers:** AWS containers for LLM serving. They support tensor parallelism (one model split over several GPUs) and continuous batching.
- **Stateful sessions:** send a user's requests to the same instance, so a long history doesn't travel with every call.
- **Instance pools:** list up to 5 instance types; SageMaker falls back when the first has no capacity.

**Settings for large models**

| Problem | Setting to raise |
|---|---|
| Model over **30 GB** on an instance without local disk | `VolumeSizeInGB` |
| Model over **40 GB**, download times out | `ModelDataDownloadTimeoutInSeconds` |
| Container fails its **health check** while loading | `ContainerStartupHealthCheckTimeoutInSeconds` |

**Optimization techniques**

| Technique | Gains | Cost |
|---|---|---|
| **Quantization** (AWQ, FP8, SmoothQuant) | Fits smaller, cheaper GPUs | May lose **accuracy** |
| **Speculative decoding** | A small draft model proposes tokens and the large one verifies them: **lower latency, same quality** | Needs a draft model (one is provided) |
| **Compilation** (TensorRT-LLM, Neuron) | Best speed on a given chip, no accuracy loss | Tied to that hardware |
| **Fast model loading** | Streams weights from S3 straight to the GPUs, so **scale-out is faster** | Preparation job first |

- **Inference recommendations** (generative AI models): you give the workload and one goal (cost, latency or throughput), and SageMaker benchmarks real configurations and returns ones ready to deploy.
- **Inference Recommender** does load testing and instance selection for general ML models.

---

## 10. Auto scaling
- **Target tracking** is the recommended policy. **Step scaling** gives more control and is needed to scale **out from zero**. **Scheduled scaling** handles known peaks.

| Metric | Use it for |
|---|---|
| `InvocationsPerInstance` | Standard models with similar requests |
| **`ConcurrentRequestsPerModel` / `ConcurrentRequestsPerCopy`** | **LLMs**: reported every **10 seconds** instead of every minute, so scaling reacts faster |
| `ApproximateBacklogSizePerInstance` | **Asynchronous** endpoints |

**Scaling to zero**
- **Serverless:** automatic.
- **Asynchronous:** supported. Requests wait in the queue while instances start.
- **Real-time:** only with **inference components** and a minimum of 0. Requests **fail** for the several minutes it takes to start an instance.

---

## 11. Safe deployments and testing
`UpdateEndpoint` does a **blue/green** deployment by default: the new fleet (green) starts beside the old one (blue), then traffic moves.

| Method | How traffic moves | Trade-off |
|---|---|---|
| **All at once** | 100% in one step | Fastest and cheapest, but an error hits everyone |
| **Canary** | A small part first, then the rest | Limits the damage |
| **Linear** | Equal steps | Safest, slowest, both fleets billed throughout |
| **Rolling** | Replaces 5% to 50% of the fleet at a time | **Needs less spare capacity**, which helps when GPUs are scarce |

- **Baking period + CloudWatch alarms = automatic rollback.** If an alarm fires while SageMaker is watching the new fleet, all traffic returns to the old one.
- These options work on **real-time and asynchronous** endpoints.

**A/B test or shadow test?**

| | **Production variants (A/B)** | **Shadow test** |
|---|---|---|
| Who sees the new model's answers | **Some users** | **Nobody**: it gets a copy of the traffic and you compare |
| Use it to | Measure business results | Check latency, errors and quality **without user risk** |

- Shadow tests don't support serverless, asynchronous, multi-model or multi-container endpoints.

---

## 12. MLOps: registry, pipelines, MLflow, lineage

| Tool | Role |
|---|---|
| **Model Registry** | Versions grouped by model, with metrics and an **approval status** |
| **SageMaker Pipelines** | Serverless orchestration of ML steps: process → train → evaluate → condition → register. No charge for the orchestration itself |
| **Managed MLflow** | Experiment tracking, model comparison and **GenAI tracing**. **MLflow Apps** are preferred over the older tracking servers |
| **ML Lineage Tracking** | Which data and code produced which model |
| **Projects** | Templates that set up repositories and CI/CD |
| **Model Cards** | Intended use, risk rating, training and evaluation details, for audits |
| **Model Dashboard** | All models in the account in one view |

**The approval flow**
1. A pipeline trains and evaluates a model, then registers it as `PendingManualApproval`.
2. A person, or a pipeline condition, sets it to **`Approved`** or `Rejected`.
3. The change starts CI/CD, usually **EventBridge → CodePipeline**, which deploys the model.
4. **Rollback:** with the project templates, changing an approved version to `Rejected` redeploys the latest version that's still approved.

- **Pipelines or Step Functions?** Pipelines for ML workflows inside SageMaker. **Step Functions** when the workflow spans many AWS services or needs human approval steps.

---

## 13. Features closed to new customers
Existing customers can keep using these. Older exam questions may still expect them as the answer, so know **what each one does**.

| Feature | What it does | What to use instead |
|---|---|---|
| **Clarify** | Detects **bias** and **explains predictions** (SHAP) | Open-source SHAP, SageMaker MLflow, Bedrock Evaluations for FMs |
| **Model Monitor** | Detects **drift**: data quality, model quality, bias, feature attribution | Open-source monitoring solutions + QuickSight + CloudWatch |
| **Ground Truth** | Human **data labeling** | No replacement named in the guide. Options: a labeling vendor or your own labeling tool |
| **Amazon A2I** | Human **review of low-confidence predictions** | No replacement named in the guide. Option: your own review step, such as a [Step Functions callback](step-functions.md#5-service-integrations-and-the-three-patterns) |
| **Role Manager** | Persona-based IAM roles | IAM Identity Center permission sets, IAM Access Analyzer |

> **Ground Truth vs A2I:** Ground Truth labels data **before training**. A2I reviews predictions **after deployment**.

---

## 14. Evaluating and monitoring

**Evaluating foundation models**

| Option | Use it when |
|---|---|
| **GenAI Evaluation** (SageMaker) | You want to compare models from **Bedrock and SageMaker** on the same criteria, with LLM judges or your own code. Doesn't evaluate agents |
| **Bedrock Evaluations** | Your models or knowledge bases are in Bedrock, or you need **human reviewers** |
| **Customization evaluation** | You're checking a fine-tuned model in the same workflow |

**Generative AI model monitoring**
- Scores a **sample of live requests and responses** against your criteria on a schedule, and stores the results in CloudWatch. It's separate from Model Monitor.
- Real-time endpoints only, in two US Regions at the time of writing. It doesn't evaluate **streaming** responses.

**CloudWatch metrics**

| Metric | Tells you |
|---|---|
| **`ModelLatency`** | Time spent in **your container**. If it's high, tune the model or the instance |
| **`OverheadLatency`** | Time added by **SageMaker** around the model |
| `Invocation4XXErrors` / `Invocation5XXErrors` | Bad requests / model or server failures |
| `GPUUtilization`, `GPUMemoryUtilization` | Whether the GPU or its memory is the bottleneck. Summed across GPUs, so 4 GPUs can show 400% |

- `ModelLatency` and `OverheadLatency` are reported in **microseconds**.
- Container logs go to **CloudWatch Logs**, API calls to **CloudTrail**, and job or endpoint state changes to **EventBridge**.

---

## 15. Security

| Need | Answer |
|---|---|
| What a job or endpoint may access | Its **execution role**, with least privilege |
| Reach private resources (databases, private S3 paths) | **`VpcConfig`** with your subnets and security groups |
| Call the SageMaker API or endpoint privately | **Interface VPC endpoints** (PrivateLink) for the API and the Runtime |
| **No outbound network at all** from the container | **`EnableNetworkIsolation`**. Not even S3; SageMaker copies the data in and out for you |
| Encryption at rest | On by default with AWS managed keys. Use a **customer managed KMS key** for control and **cross-account** access |
| Third-party model you don't fully trust | Network isolation (**required** for AWS Marketplace models) |

- Containers have **internet access by default**. Change that for sensitive data.
- **`VpcConfig` and PrivateLink solve different problems:** `VpcConfig` is how the container reaches **out**; the interface endpoint is how your application gets **in**.

---

## 16. Cost

| Situation | Saving |
|---|---|
| Training that can be interrupted | **Managed Spot Training** with checkpoints |
| Steady use for 1 or 3 years | **SageMaker AI Savings Plans** |
| Small model, irregular traffic | **Serverless inference** |
| Large jobs that can wait | **Asynchronous**, scaled to zero |
| No live requests | **Batch transform** |
| Many small or rarely used models | **Multi-model endpoint** |
| Several FMs with spare GPU capacity | **Inference components** |
| Oversized instances | **Inference recommendations** or Inference Recommender |
| Expensive GPUs | Quantization, distillation, or **Inferentia / Trainium** chips |

- An idle real-time endpoint **still costs money**. Delete test endpoints.

---

## 17. SageMaker AI in GenAI architectures

| Pattern | How it works |
|---|---|
| **Host an open-weight LLM** | JumpStart or your own weights → LMI container → real-time endpoint with response streaming |
| **Bedrock + SageMaker mix** | A router sends general requests to Bedrock and specialist ones to a fine-tuned SageMaker model |
| **One adapter per customer** | One base model plus a LoRA adapter inference component per tenant |
| **Train here, serve there** | Fine-tune in SageMaker → **Custom Model Import** → serverless on Bedrock |
| **Self-hosted embedding or reranking model** | A SageMaker endpoint called from your own RAG code |
| **Long document processing** | S3 → **asynchronous endpoint** → S3 → SNS |
| **Self-hosted model with safety checks** | Endpoint output → Bedrock **`ApplyGuardrail`** → user |
| **Continuous improvement** | Monitor → collect weak answers → fine-tune → evaluate → register → approve → canary |
| **Multi-Region availability** | Endpoints in two Regions behind an **inference router** or Route 53 failover |

**Cross-Region inference routing** gives you one API in front of your own endpoints in several Regions or accounts. It sends requests to a healthy destination with capacity. The limits: the router itself lives in **one Region**, and it **can't stream**. If data must stay in certain Regions, add only destinations in those Regions.

> Don't confuse it with **Bedrock cross-Region inference**, which works for Bedrock models through inference profiles.

See also the [SQS and SNS](sqs-sns.md), [Step Functions](step-functions.md) and [GenAI observability](genai-observability.md) notes.

---

## 18. Exam cues and traps
- **"No infrastructure to manage", "fastest way to use an FM"** → Bedrock, not SageMaker.
- **"Open-weight model", "custom container", "choose the instance type"** → SageMaker endpoint.
- **"Fine-tuned in SageMaker, wants serverless serving"** → Bedrock Custom Model Import.
- **"500 MB files, 20 minutes each"** → asynchronous inference.
- **"Score millions of records every night"** → batch transform.
- **"Small model, unpredictable traffic with idle periods"** → serverless inference. Add Provisioned Concurrency if cold starts hurt.
- **"Serverless endpoint for a large LLM"** → wrong: no GPU and only 6 GB of memory.
- **"Hundreds of similar models, most rarely used"** → multi-model endpoint.
- **"Several foundation models sharing GPUs, each scaling separately"** → inference components.
- **"A fine-tuned variant per customer at low cost"** → LoRA adapters on one base model.
- **"Test on live traffic without affecting users"** → shadow test. **"Send 10% of users"** → production variants or canary.
- **"Roll back automatically if errors rise"** → deployment guardrails with CloudWatch alarms.
- **"Not enough GPU capacity for a second fleet"** → rolling deployment.
- **"Endpoint fails while loading a 60 GB model"** → raise the download and health-check timeouts and the volume size.
- **"LLM endpoint scales too slowly"** → scale on **concurrent requests**, and use fast model loading.
- **"Cut LLM latency without losing quality"** → speculative decoding. **"Fit a smaller GPU"** → quantization.
- **"Preferred and rejected answers"** → DPO. **"Labeled prompt-response pairs"** → SFT. **"Small model copies a large one"** → distillation.
- **"Spot training job lost its progress"** → checkpoints to S3.
- **"Training for weeks on hundreds of GPUs, must survive hardware failures"** → HyperPod.
- **"Model doesn't fit on one GPU"** → model parallelism. **"Dataset is too large"** → data parallelism.
- **"Same features in training and inference"** → Feature Store.
- **"Only approved models may reach production"** → Model Registry approval status.
- **"Container must not reach the internet"** → network isolation.
- **"Detect bias" / "detect drift"** → Clarify / Model Monitor in older questions, or their replacements in newer ones.
