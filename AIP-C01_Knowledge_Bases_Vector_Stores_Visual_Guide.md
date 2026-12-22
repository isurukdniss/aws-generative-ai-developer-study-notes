# Knowledge Bases and Vector Stores Visual Guide

Pictures of everything the [study notes](AIP-C01_Study_Notes.md) cover about RAG, Bedrock Knowledge Bases and vector stores: sections [2](AIP-C01_Study_Notes.md#2-rag-knowledge-bases-chunking--embeddings) and [5](AIP-C01_Study_Notes.md#5-vector-stores--databases), the vector store cheat sheet in section 14, and the tested details in 17.4 and 17.5. Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/kb-vector/`](diagrams/kb-vector/).

The [Bedrock Visual Guide](AIP-C01_Bedrock_Visual_Guide.md) has the one-page overview of Knowledge Bases; this guide goes a level deeper.

**Colour key:** 🟦 setup / ingestion · 🟩 recommended / query time · 🟨 option to weigh · 🟥 trap, limit or closed to new customers

---

## Contents

**RAG and Knowledge Bases**
1. [RAG and vector stores at a glance](#1-rag-and-vector-stores-at-a-glance)
2. [The RAG pipeline](#2-the-rag-pipeline)
3. [Ten RAG design decisions](#3-ten-rag-design-decisions)
4. [Knowledge Base types](#4-knowledge-base-types)
5. [Ingestion in detail](#5-ingestion-in-detail)
6. [Choosing a chunking strategy](#6-choosing-a-chunking-strategy)
7. [Hierarchical and semantic chunking](#7-hierarchical-and-semantic-chunking)
8. [Custom chunking with Lambda](#8-custom-chunking-with-lambda)
9. [Metadata sidecar files](#9-metadata-sidecar-files)
10. [Choosing an embedding model](#10-choosing-an-embedding-model)

**Querying**

11. [Which retrieval API?](#11-which-retrieval-api)
12. [Query handling techniques](#12-query-handling-techniques)
13. [Fixing poor retrieval](#13-fixing-poor-retrieval)
14. [Keeping a Knowledge Base fresh](#14-keeping-a-knowledge-base-fresh)
15. [Text-to-SQL over structured data](#15-text-to-sql-over-structured-data)
16. [Respecting document permissions](#16-respecting-document-permissions)
17. [Evaluating RAG](#17-evaluating-rag)
18. [The RAG triad](#18-the-rag-triad)

**Vector stores**

19. [Choosing a vector store](#19-choosing-a-vector-store)
20. [Cost vs latency map](#20-cost-vs-latency-map)
21. [How vector search works](#21-how-vector-search-works)
22. [HNSW tuning knobs](#22-hnsw-tuning-knobs)
23. [Shrinking vectors](#23-shrinking-vectors)
24. [OpenSearch managed domains](#24-opensearch-managed-domains)
25. [OpenSearch shard sizing](#25-opensearch-shard-sizing)
26. [OpenSearch Serverless](#26-opensearch-serverless)
27. [Amazon S3 Vectors](#27-amazon-s3-vectors)
28. [Aurora PostgreSQL with pgvector](#28-aurora-postgresql-with-pgvector)
29. [DynamoDB vector indexes](#29-dynamodb-vector-indexes)
30. [Keeping a vector index fresh](#30-keeping-a-vector-index-fresh)
31. [Semantic caching](#31-semantic-caching)
32. [Exam quick-pick](#32-exam-quick-pick)

---

## 1. RAG and vector stores at a glance

```mermaid
mindmap
  root((RAG on AWS))
    Knowledge Bases
      Managed KB
      Customer-managed KB
      Structured data store
      Neptune GraphRAG
    Ingestion
      Parse
      Chunk
      Embed
      Metadata sidecars
      StartIngestionJob
    Querying
      Retrieve
      RetrieveAndGenerate
      AgenticRetrieveStream
      GenerateQuery
      Hybrid search and reranking
    Evaluation
      Retrieve-only
      Retrieve-and-generate
      RAG triad
    Vector stores
      OpenSearch Serverless
      OpenSearch managed
      S3 Vectors
      Aurora pgvector
      DynamoDB vector indexes
      Neptune Analytics
      Pinecone, MongoDB, Redis
    Search internals
      KNN vs ANN
      HNSW and IVF
      Compression
      Shards
```

> **Hook:** *RAG = an open-book exam: index the book (ingest), find the right pages (retrieve), answer from them (generate).*

🖼️ [Open as image](diagrams/kb-vector/01-rag-and-vector-stores-at-a-glance.png)

---

## 2. The RAG pipeline

```mermaid
flowchart TB
    subgraph PRE["1 · Pre-retrieval"]
        direction LR
        P1["Index and chunk documents"]
        P2["Extract data, add metadata"]
        P3["Rewrite the query"]
        P1 ~~~ P2 ~~~ P3
    end
    subgraph RET["2 · Retrieval"]
        direction LR
        R1["Embed the query"]
        R2["KNN / ANN search<br/>top 5–20 chunks"]
        R1 ~~~ R2
    end
    subgraph POST["3 · Post-retrieval"]
        direction LR
        Q1["Rerank"]
        Q2["Keep the best 5–8"]
        Q1 ~~~ Q2
    end
    subgraph GEN["4 · Augment and generate"]
        direction LR
        G1["Chunks into the prompt"]
        G2["FM answers with citations"]
        G1 ~~~ G2
    end
    PRE --> RET --> POST --> GEN

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class P1,P2,P3 ctrl
    class R1,R2,Q1,Q2,G1,G2 run
```

> **Hook:** *Prepare → find → filter → answer. Pros: cheaper than fine-tuning, easy to update. Cons: only as good as the retrieval.*

🖼️ [Open as image](diagrams/kb-vector/02-the-rag-pipeline.png)

---

## 3. Ten RAG design decisions

```mermaid
flowchart TB
    subgraph BUILD["Build it"]
        direction LR
        D1["1 · Data source<br/>and type"] --> D2["2 · Chunking<br/>strategy"] --> D3["3 · Embedding<br/>model"] --> D4["4 · Vector<br/>database"] --> D5["5 · Reranking"] --> D6["6 · LLM<br/>selection"]
    end
    subgraph RUN["Run it safely"]
        direction LR
        D7["7 · Observability"] --> D8["8 · Evaluation"] --> D9["9 · Security"] --> D10["10 · Guardrails and<br/>responsible AI"]
    end
    BUILD --> RUN

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class D1,D2,D3,D4,D5 ctrl
    class D6 run
    class D7,D8,D9,D10 opt
```

> **Hook:** *Build it (1–6), then run it safely (7–10). Data → chunk → embed → store → rerank → model → watch → measure → secure → guard.*

🖼️ [Open as image](diagrams/kb-vector/03-ten-rag-design-decisions.png)

---

## 4. Knowledge Base types

```mermaid
flowchart TB
    KB(("Bedrock<br/>Knowledge Base"))
    KB --> M
    KB --> C
    KB --> O
    subgraph M["🟩 Managed KB — AWS recommends"]
        direction TB
        M1["AWS runs ingestion, storage,<br/>indexing, retrieval"]
        M2["Managed embedding model + reranker<br/>included (or bring float32, 1024-dim)"]
        M3["Connectors: S3, SharePoint, Confluence,<br/>Web Crawler, Google Drive, OneDrive, Custom"]
        M4["Document-level ACL filtering<br/>(not Web Crawler)"]
        M5["Agentic retrieval: multi-hop,<br/>decomposition, several KBs"]
        M1 ~~~ M2 ~~~ M3 ~~~ M4 ~~~ M5
    end
    subgraph C["🟨 Customer-managed KB"]
        direction TB
        C1["You choose and run the vector store"]
        C2["You control parsing, chunking, indexing"]
        C3["New connectors: S3 and Custom"]
        C4["🟥 From Sept 30, 2026: no NEW Confluence,<br/>SharePoint, Salesforce, Web Crawler connectors"]
        C1 ~~~ C2 ~~~ C3 ~~~ C4
    end
    subgraph O["Other types"]
        direction TB
        O1["Structured data store<br/>natural language → SQL"]
        O2["Neptune Analytics graph<br/>GraphRAG"]
        O3["🟥 Kendra GenAI index<br/>Kendra closed to new customers"]
        O1 ~~~ O2 ~~~ O3
    end

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class M1,M2,M3,M4,M5 run
    class C1,C2,C3 opt
    class C4,O3 warn
```

> **Hook:** *Managed = AWS does everything, including ACLs. Customer-managed = you pick the store and the chunking.*

🖼️ [Open as image](diagrams/kb-vector/04-knowledge-base-types.png)

---

## 5. Ingestion in detail

```mermaid
flowchart TB
    SRC[("Source files<br/>txt · md · html · doc/docx · csv · xls/xlsx · pdf<br/>≤ 50 MB each · JPEG/PNG ≤ 3.75 MB (S3/custom only)")]
    SRC --> PARSE
    subgraph PARSE["Parse"]
        direction LR
        PA1["Default<br/>text only"] ~~~ PA2["FM as parser<br/>Claude · Nova · Llama 4 vision"] ~~~ PA3["BDA parser<br/>(preview) media → text"]
    end
    PARSE --> CHUNK["Chunk<br/>default ~300 tokens · fixed · hierarchical ·<br/>semantic · none · custom Lambda"]
    CHUNK --> EMB["Embed<br/>same model later embeds queries"]
    EMB --> VS[("Vector store")]
    META["file.ext.metadata.json<br/>filter attributes"] -.-> VS
    JOB["StartIngestionJob<br/>incremental: new, changed, deleted"] -.runs.-> PARSE
    VS --> READY["🟥 New embeddings can take minutes to be<br/>queryable → readiness check with retries"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class CHUNK,EMB,JOB ctrl
    class READY warn
```

> **Hook:** *Parse → chunk → embed → store, run by StartIngestionJob. Tables or figures up to 10,000 characters can come back as a whole page or table.*

🖼️ [Open as image](diagrams/kb-vector/05-ingestion-in-detail.png)

---

## 6. Choosing a chunking strategy

```mermaid
flowchart TD
    Q{"What are the documents like?"}
    Q -->|"Tiny: FAQs,<br/>one-pagers"| N["No chunking<br/>one file = one chunk<br/>🟥 no page-number citations or<br/>page-number filtering"]
    Q -->|"General content,<br/>quick start"| F["🟩 Default / fixed-size<br/>~300 tokens · max tokens + overlap %<br/>keeps sentence boundaries"]
    Q -->|"Long and sectioned:<br/>legal, technical"| H["Hierarchical<br/>search child → return parent<br/>🟥 not with S3 Vectors"]
    Q -->|"High stakes,<br/>best accuracy"| S["Semantic<br/>FM splits on meaning<br/>🟥 FM cost at ingestion"]
    Q -->|"Own rules or<br/>per-chunk metadata"| L["Custom Lambda<br/>→ diagram 8"]
    Q -->|"Audio / video with<br/>Nova Multimodal Embeddings"| AV["Chunk by duration<br/>1–30 s, default 5 s"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class F run
    class N,H,S,L,AV opt
```

> **Hook:** *Small → none · Simple → fixed · Structured → hierarchical · Precise → semantic · Special → Lambda.*

🖼️ [Open as image](diagrams/kb-vector/06-choosing-a-chunking-strategy.png)

---

## 7. Hierarchical and semantic chunking

```mermaid
flowchart TB
    subgraph HIER["Hierarchical: precision of small chunks, context of big ones"]
        direction LR
        Q(["Query"]) --> C2["Child chunk 2<br/>(small, embedded)"]
        subgraph PAR["Parent chunk (large)"]
            C1["Child 1"]
            C2
            C3["Child 3"]
        end
        C2 -.replaced by.-> RET["The whole parent goes to the model<br/>(may return fewer results than requested:<br/>children can share a parent)"]
    end
    subgraph SEM["Semantic: the FM finds topic breaks"]
        direction LR
        S1["Max tokens<br/>per chunk"] ~~~ S2["Buffer size<br/>1 = sentence + its 2 neighbours<br/>(3 sentences)"] ~~~ S3["Breakpoint percentile<br/>higher = fewer, larger,<br/>more distinct chunks"]
    end
    HIER ~~~ SEM

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class C2,RET run
    class S1,S2,S3 opt
```

> **Hook:** *Hierarchical: search the sentence, read the section. Semantic: cut where the topic changes.*

🖼️ [Open as image](diagrams/kb-vector/07-hierarchical-and-semantic-chunking.png)

---

## 8. Custom chunking with Lambda

```mermaid
flowchart LR
    S3[("Source bucket")] --> KB["Ingestion job<br/>chunkingStrategy = NONE<br/>(or a built-in strategy)"]
    KB --> IB[("Intermediate<br/>S3 bucket")]
    IB --> L["Lambda<br/>CustomTransformationConfiguration<br/>step = POST_CHUNKING"]
    L -->|"your chunks +<br/>chunk-level metadata<br/>e.g. article_id"| IB
    IB --> EMB["Embed and store"]

    W["Web connectors pass Markdown (not HTML) to the Lambda ·<br/>e.g. turn HTML tags into &lt;SECTION_BREAK&gt; dividers"]
    L -.- W

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class L run
    class KB,EMB ctrl
```

> **Hook:** *NONE + Lambda = your own chunking with no FM cost. Built-in + Lambda = add per-chunk metadata.*

🖼️ [Open as image](diagrams/kb-vector/08-custom-chunking-with-lambda.png)

---

## 9. Metadata sidecar files

```mermaid
flowchart TB
    DOC["policy.pdf"] --- SC["policy.pdf.metadata.json<br/>same S3 location or metadataFilesPrefix<br/>each file < 10 KB"]
    SC --> F1
    SC --> F2
    subgraph F1["Simplified format"]
        S["{'metadataAttributes':<br/>{'department': 'finance'}}<br/>filter only, NOT embedded"]
    end
    subgraph F2["Typed format"]
        T["value: STRING · NUMBER ·<br/>BOOLEAN · STRING_LIST<br/>includeForEmbedding: true → embedded too"]
    end
    CSV["CSV: one file.csv.metadata.json ·<br/>RECORD_BASED_STRUCTURE_METADATA ·<br/>one content column, others = metadata ·<br/>each row = a chunk"]
    F1 & F2 --> Q["Query-time filters<br/>andAll / orAll · implicit filtering<br/>(model derives filters from the question)"]
    X["🟥 S3 object tags and user-defined<br/>object metadata are NOT used for filtering"]
    SC -.- X
    DOC -.- CSV

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class Q run
    class S,T,CSV opt
    class X warn
```

> **Hook:** *Sidecar = same name + .metadata.json. Put timestamps, source URI, author and tenant_id in it. includeForEmbedding only for fields that should change similarity.*

🖼️ [Open as image](diagrams/kb-vector/09-metadata-sidecar-files.png)

---

## 10. Choosing an embedding model

```mermaid
flowchart TD
    Q{"What are you embedding?"}
    Q -->|"English text,<br/>watch the cost"| T2["🟩 Titan Text Embeddings V2<br/>1024 (default) / 512 / 256<br/>float or binary"]
    Q -->|"Many languages"| CM["Cohere Embed Multilingual v3<br/>1024 · float or binary"]
    Q -->|"Text + images"| MM["Titan Multimodal G1 (1024)<br/>or Cohere Embed v3 multimodal"]
    Q -->|"Text, image,<br/>audio and video"| NV["Nova Multimodal Embeddings<br/>1024 · float"]
    Q -->|"Legacy"| G1["Titan Embeddings G1 – Text<br/>fixed 1536 · float"]

    X["🟥 Binary vectors → OpenSearch only<br/>(Serverless or managed). S3 Vectors stores float32."]
    T2 -.- X
    R["Changed the model? Re-embed EVERYTHING —<br/>queries and documents must use the same model"]
    X ~~~ R

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class T2 run
    class CM,MM,NV,G1 opt
    class X warn
```

> **Hook:** *Fewer dimensions = cheaper storage, some recall lost. Multimodal output length: 256 / 384 / 1024.*

🖼️ [Open as image](diagrams/kb-vector/10-choosing-an-embedding-model.png)

---

## 11. Which retrieval API?

```mermaid
flowchart TD
    Q{"What does the app need?"}
    Q -->|"Raw chunks: debug retrieval,<br/>own prompt, enforce JSON"| R["🟩 Retrieve<br/>content · metadata · location · score"]
    Q -->|"Finished answer with citations<br/>(customer-managed KB)"| RG["RetrieveAndGenerate<br/>citation spans + references"]
    Q -->|"Managed KB, multi-hop"| AR["AgenticRetrieveStream<br/>(managedSearchConfiguration)"]
    Q -->|"Expose the KB to agents"| GW["AgentCore Gateway<br/>managed KB connector (MCP)"]
    Q -->|"Just the SQL"| GQ["GenerateQuery<br/>structured data store"]
    Q -->|"Chat with ONE document,<br/>no KB"| EX["RetrieveAndGenerate<br/>external source · ≤ 10 MB bytes or S3<br/>no reranker"]

    X["🟥 RetrieveAndGenerate is NOT used with Managed KBs ·<br/>retrieval scores are not a factuality guarantee"]
    RG -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class R,RG run
    class AR,GW,GQ,EX opt
    class X warn
```

> **Hook:** *Retrieve = raw chunks. RetrieveAndGenerate = finished answer. Agentic = managed multi-hop. GenerateQuery = SQL.*

🖼️ [Open as image](diagrams/kb-vector/11-which-retrieval-api.png)

---

## 12. Query handling techniques

```mermaid
flowchart TB
    U(["'What about its price?'"]) --> RW["Query rewriting<br/>use chat history → standalone question"]
    RW --> EXP["Query expansion<br/>synonyms, related terms, HyDE<br/>(a hypothetical answer) → more recall"]
    EXP --> DEC{"Multi-part<br/>question?"}
    DEC -->|"yes"| DQ["Query decomposition<br/>sub-queries → Retrieve each → merge"]
    DEC -->|"no"| ONE["Single retrieval"]
    DQ --> PIPE
    ONE --> PIPE
    subgraph PIPE["Transformation pipeline — Step Functions"]
        direction LR
        C1["Classify"] --> C2["Route to the right KB<br/>(Choice state)"] --> C3["Parallel multi-index<br/>retrieval"] --> C4["Rerank"]
    end

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class RW,EXP,DQ run
    class C1,C2,C3,C4 opt
```

> **Hook:** *Rewrite (make it standalone) → expand (find more) → decompose (split it up) → route (right index).*

🖼️ [Open as image](diagrams/kb-vector/12-query-handling-techniques.png)

---

## 13. Fixing poor retrieval

```mermaid
flowchart LR
    P{"What's wrong?"}
    P -->|"Is it retrieval or generation?"| A1["Call Retrieve with a fixed test set<br/>inspect content, metadata, score"]
    P -->|"Exact IDs / codes ranked low"| A2["overrideSearchType = HYBRID<br/>+ bigger numberOfResults<br/>+ rerankingConfiguration"]
    P -->|"Right answer buried in noise"| A3["Rerank: 20–50 candidates → top 5–8<br/>Amazon Rerank 1.0 · Cohere Rerank 3.5"]
    P -->|"Wrong department / tenant"| A4["Metadata filter (sidecar files)"]
    P -->|"Multi-part question"| A5["Decompose → Retrieve per sub-query"]
    P -->|"Answers out of date"| A6["StartIngestionJob → poll GetIngestionJob<br/>(no recent jobs = nobody synced)"]
    P -->|"Pages mix unrelated topics"| A7["Chunk / embed per logical section,<br/>not per page"]

    X["🟥 Rerank is text only · Amazon Rerank isn't in us-east-1<br/>(use Cohere Rerank 3.5 there)"]
    A3 -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A1,A2,A3,A4,A5,A6,A7 run
    class X warn
```

> **Hook:** *Debug with Retrieve. Codes → hybrid. Noise → rerank. Wrong scope → filter. Stale → sync.*

🖼️ [Open as image](diagrams/kb-vector/13-fixing-poor-retrieval.png)

---

## 14. Keeping a Knowledge Base fresh

```mermaid
sequenceDiagram
    autonumber
    participant S3 as S3 source
    participant EB as EventBridge / schedule
    participant L as Lambda
    participant KB as Knowledge Base
    participant APP as App
    S3->>EB: Object created / changed / deleted
    EB->>L: Trigger (batch changes or run on a schedule)
    L->>KB: StartIngestionJob (incremental)
    loop until terminal status
        L->>KB: GetIngestionJob
        KB-->>L: IN_PROGRESS / COMPLETE
    end
    L->>KB: Readiness check: Retrieve a known document
    KB-->>L: Found (new embeddings can lag by minutes)
    APP->>KB: Retrieve / RetrieveAndGenerate
    Note over L,KB: Never recreate the data source or write to the vector store directly
```

> **Hook:** *Change → StartIngestionJob → poll GetIngestionJob → check it's queryable.*

🖼️ [Open as image](diagrams/kb-vector/14-keeping-a-knowledge-base-fresh.png)

---

## 15. Text-to-SQL over structured data

```mermaid
flowchart LR
    U(["'How many orders<br/>shipped last week?'"]) --> KB["KB structured data store<br/>Redshift + Glue Data Catalog<br/>+ Lake Formation"]
    KB -->|"Retrieve / RetrieveAndGenerate"| ANS(["Answer from real query results"])
    KB -->|"GenerateQuery"| SQL["Just the SQL<br/>→ run it in your own workflow"]
    AGT["Or an agent tool that runs SQL<br/>on Athena or Aurora"]
    SAFE["Read-only role · allow-listed tables ·<br/>row limit"]
    SQL -.- SAFE
    AGT -.- SAFE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class KB,ANS run
    class SAFE ctrl
```

> **Hook:** *Exact numbers (balances, counts, prices) come from SQL, never from the model's memory.*

🖼️ [Open as image](diagrams/kb-vector/15-text-to-sql-over-structured-data.png)

---

## 16. Respecting document permissions

```mermaid
flowchart LR
    SP[("SharePoint /<br/>Confluence<br/>with ACLs")] --> MKB["🟩 Managed KB<br/>native connector<br/>document-level permissions"]
    SCH["Scheduled<br/>StartIngestionJob"] -.-> MKB
    USER(["Signed-in user"]) -->|"user context passed<br/>at retrieval time"| MKB
    MKB --> OUT(["Only documents<br/>this user may see"])

    KEN["🟥 Kendra: the classic exam answer for<br/>'respect existing ACLs' — closed to new<br/>customers July 30, 2026"]
    MT["Multi-tenant with your own store:<br/>tenant_id metadata filter,<br/>or one index per tenant (S3 Vectors)"]
    MKB -.- KEN
    OUT -.- MT

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class MKB,OUT run
    class KEN warn
    class MT opt
```

> **Hook:** *Existing ACLs + SharePoint/Confluence → Managed KB (today) or Kendra (classic exam answer).*

🖼️ [Open as image](diagrams/kb-vector/16-respecting-document-permissions.png)

---

## 17. Evaluating RAG

```mermaid
flowchart TB
    DS[("Prompt dataset — JSONL in S3<br/>≤ 1,000 prompts · prompt + referenceResponses")] --> JOB{"Bedrock RAG<br/>evaluation job<br/>(LLM-as-a-judge)"}
    JOB --> RO
    JOB --> RG
    subgraph RO["Retrieve-only · single turn"]
        direction TB
        RO1["Builtin.ContextRelevance"]
        RO2["Builtin.ContextCoverage<br/>needs referenceResponses (ground truth)"]
    end
    subgraph RG["Retrieve-and-generate · up to 5 turns"]
        direction TB
        RG1["Correctness · Completeness"]
        RG2["Faithfulness"]
        RG3["Citation precision and coverage"]
        RG4["Helpfulness · coherence · harmfulness ·<br/>stereotyping · refusal"]
    end
    BYO["Bring your own responses:<br/>evaluate an external RAG system<br/>(Bedrock skips calling the KB)"] -.-> JOB
    RC["referenceContexts: only for custom metrics<br/>on precomputed retrieval datasets"]
    RO2 -.- RC

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class RO1,RO2 run
    class RG1,RG2,RG3,RG4 opt
```

> **Hook:** *Retrieve-only grades the search (relevance, coverage). Retrieve-and-generate grades the answer (correct, complete, faithful, cited).*

🖼️ [Open as image](diagrams/kb-vector/17-evaluating-rag.png)

---

## 18. The RAG triad

```mermaid
flowchart LR
    Q(["Query"]) <-->|"Context relevance<br/>did we fetch the right chunks?"| C[("Retrieved context")]
    C <-->|"Groundedness<br/>is the answer supported<br/>by the context?"| R(["Response"])
    Q <-->|"Answer relevance<br/>does it answer the question?"| R

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class Q,R run
    class C ctrl
```

> **Hook:** *Three pairs, three checks: query↔context, context↔response, query↔response.*

🖼️ [Open as image](diagrams/kb-vector/18-the-rag-triad.png)

---

## 19. Choosing a vector store

```mermaid
flowchart LR
    Q{"What does the question stress?"}
    Q -->|"Huge corpus, cost pressure,<br/>infrequent queries"| S3V["S3 Vectors<br/>up to ~90% cheaper"]
    Q -->|"Spiky traffic, minimal ops,<br/>binary vectors"| OSS["🟩 OpenSearch Serverless"]
    Q -->|"Fine-grained tuning:<br/>HNSW, shards, plugins"| OSM["OpenSearch managed cluster"]
    Q -->|"Already on Postgres,<br/>joins + transactions"| AUR["Aurora PostgreSQL + pgvector"]
    Q -->|"Graph relationships<br/>fraud rings, lineage"| NEP["Neptune Analytics<br/>GraphRAG"]
    Q -->|"Chat history and app data<br/>already in DynamoDB"| DDB["DynamoDB vector indexes"]
    Q -->|"Microseconds, semantic cache"| VAL["ElastiCache for Valkey /<br/>MemoryDB"]
    Q -->|"Existing ACLs,<br/>SharePoint"| MKB["Managed KB<br/>(classic answer: Kendra)"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class OSS run
    class S3V,OSM,AUR,NEP,DDB,VAL,MKB opt
```

> **Hook:** *Cost → S3 Vectors · Permissions → Managed KB (Kendra) · Relationships → Neptune · SQL → Aurora · Search → OpenSearch.*

🖼️ [Open as image](diagrams/kb-vector/19-choosing-a-vector-store.png)

---

## 20. Cost vs latency map

```mermaid
quadrantChart
    title Rough positions for memorising, not benchmarks
    x-axis Cheaper --> More expensive
    y-axis Slower --> Faster
    quadrant-1 Fast but pricey
    quadrant-2 Fast and cheap
    quadrant-3 Cheap, slower
    quadrant-4 Avoid
    S3 Vectors: [0.12, 0.25]
    Aurora pgvector: [0.40, 0.55]
    DynamoDB vectors: [0.45, 0.62]
    OpenSearch Serverless: [0.60, 0.72]
    OpenSearch managed: [0.72, 0.80]
    Valkey or MemoryDB: [0.85, 0.95]
```

> **Hook:** *S3 Vectors sits bottom-left (cheapest, sub-second cold / ~100 ms warm). In-memory stores sit top-right (microseconds, pay for RAM). Tiered design: S3 Vectors for cold data, OpenSearch for hot.*

🖼️ [Open as image](diagrams/kb-vector/20-cost-vs-latency-map.png)

---

## 21. How vector search works

```mermaid
flowchart TB
    T["'refund policy'"] --> E["Embedding model"] --> V["Dense vector<br/>[0.12, -0.40, …] hundreds to thousands of numbers"]
    V --> SEARCH{"Search type"}
    SEARCH -->|"Exact"| KNN["KNN: compare with every vector<br/>🟥 slow at scale"]
    SEARCH -->|"Approximate"| ANN["🟩 ANN"]
    ANN --> HNSW["HNSW graph<br/>fast, high recall, RAM-hungry"]
    ANN --> IVF["IVF clusters<br/>huge datasets, less memory,<br/>lower recall"]
    subgraph DIST["Distance metrics"]
        direction LR
        D1["Cosine<br/>(angle — safe default for text)"] ~~~ D2["Euclidean (L2)"] ~~~ D3["Dot product /<br/>inner product"]
    end
    HNSW ~~~ DIST
    SPARSE["Sparse vectors: huge, mostly zeros (keyword-like) ·<br/>dense vectors: compact, semantic — the usual choice"]
    V -.- SPARSE

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class ANN,HNSW run
    class IVF opt
    class KNN warn
```

> **Hook:** *Similar meaning = nearby vectors. Exact KNN doesn't scale; ANN (HNSW, IVF) does. OpenSearch engines: FAISS, NMSLib, Lucene.*

🖼️ [Open as image](diagrams/kb-vector/21-how-vector-search-works.png)

---

## 22. HNSW tuning knobs

```mermaid
flowchart LR
    subgraph K["Turn it UP and…"]
        direction TB
        M["M<br/>edges per node"] --> M2["better recall ·<br/>more memory"]
        EC["ef_construction<br/>graph build effort"] --> EC2["more accurate graph ·<br/>slower indexing"]
        ES["ef_search<br/>query search effort"] --> ES2["better recall ·<br/>slower queries"]
    end

    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class M,EC,ES opt
    class M2,EC2,ES2 run
```

> **Hook:** *M = memory, ef_construction = build time, ef_search = query time. Every knob trades speed or RAM for recall.*

🖼️ [Open as image](diagrams/kb-vector/22-hnsw-tuning-knobs.png)

---

## 23. Shrinking vectors

```mermaid
flowchart TD
    BIG["float32 vectors<br/>1024 dimensions"] --> Q{"How to shrink?"}
    Q -->|"Fewer dimensions"| DIM["Titan V2: 512 or 256<br/>halving dims ≈ halving memory"]
    Q -->|"Fewer bits per number"| FP16["FP16 scalar quantization<br/>(Faiss 16-bit) · 2× smaller"]
    Q -->|"1 bit per number"| BIN["Binary vectors<br/>32× smaller than float32<br/>OpenSearch only"]
    Q -->|"Keep vectors off RAM"| DISK["Disk-based vector search"]
    Q -->|"Cold data"| S3V["S3 Vectors tier"]

    TIP["🟥 Launch window too short for another relevance test?<br/>pick a configuration you ALREADY tested"]
    BIG -.- TIP

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class DIM,FP16,BIN,DISK,S3V run
    class TIP warn
```

> **Hook:** *Shorter (dimensions), lighter (FP16), tiny (binary), off-RAM (disk), cheaper storage (S3 Vectors) — each costs some recall.*

🖼️ [Open as image](diagrams/kb-vector/23-shrinking-vectors.png)

---

## 24. OpenSearch managed domains

```mermaid
flowchart TB
    subgraph TIERS["Storage tiers — ISM moves indices along"]
        direction LR
        HOT["Hot<br/>EBS / instance store"] --> UW["UltraWarm<br/>S3 + cache<br/>needs dedicated master"] --> COLD["Cold<br/>S3<br/>needs UltraWarm + master"]
    end
    subgraph OPS["Running it"]
        direction LR
        MASTER["3 dedicated master nodes<br/>avoid split brain"] ~~~ ISM["ISM job every 5–8 min<br/>delete · read-only · tier · snapshot"] ~~~ JVM["JVMMemoryPressure?<br/>fewer shards, delete old indices"]
    end
    subgraph SIZE["Sizing"]
        direction LR
        ST["Storage ≈ source ×<br/>(1 + replicas) × 1.45"] ~~~ DEF["Default: 5 primary shards<br/>+ 1 replica each"] ~~~ KNN["knn_vector up to<br/>10,000 dimensions ·<br/>GPU-accelerated indexing"]
    end
    TIERS ~~~ OPS ~~~ SIZE
    ANTI["🟥 Not for OLTP (use RDS / DynamoDB)<br/>or ad-hoc queries (use Athena)"]
    SIZE --> ANTI

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class HOT run
    class UW,COLD opt
    class ANTI warn
```

> **Hook:** *Managed = full control, but you size it: masters, shards, tiers. Not serverless, not automatic.*

🖼️ [Open as image](diagrams/kb-vector/24-opensearch-managed-domains.png)

---

## 25. OpenSearch shard sizing

```mermaid
flowchart TD
    Q{"What does the workload stress?"}
    Q -->|"Latency-sensitive search<br/>(p95 matters)"| A["10–30 GiB per primary shard"]
    Q -->|"Write-heavy<br/>(logs, big nightly loads)"| B["30–50 GiB per primary shard"]
    A & B --> F["Primary shards ≈<br/>(source data + growth) × 1.1 ÷ target shard size"]
    F --> PICK["🟥 Choose the primary shard count BEFORE ingestion —<br/>changing it means a reindex"]
    PICK --> FAN["Many domains? one index per product line,<br/>fan out and merge the top-k globally"]
    KQ["k-NN query for a global top-N:<br/>set size as well as k"]
    FAN -.- KQ

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A run
    class B opt
    class PICK warn
```

> **Hook:** *Search → small shards (10–30). Writes → bigger shards (30–50). Five default shards on a multi-TiB index = shards far too big.*

🖼️ [Open as image](diagrams/kb-vector/25-opensearch-shard-sizing.png)

---

## 26. OpenSearch Serverless

```mermaid
flowchart TB
    subgraph COL["Collection types"]
        direction LR
        C1["Search"] ~~~ C2["Time series"] ~~~ C3["🟩 Vector search"]
    end
    subgraph CAP["Capacity in OCUs (6 GiB memory + vCPU each)"]
        direction LR
        G["Collection group<br/>min / max OCUs for indexing<br/>and search separately<br/>min can be 0 (cold starts)"] ~~~ CL["Classic collection<br/>account-level capacity<br/>min 2 indexing + 2 search ·<br/>doesn't scale to zero"]
    end
    subgraph VS["Managed vs Serverless"]
        direction LR
        MG["Managed<br/>instance-hours · full tuning ·<br/>predictable latency<br/>cue: 'fine-grained control'"] ~~~ SL["Serverless<br/>OCU-hours + S3 storage ·<br/>limited tuning · auto sharding<br/>cue: 'unpredictable traffic'"]
    end
    COL ~~~ CAP ~~~ VS
    LIM["🟥 No cross-account access · no custom plugins ·<br/>automated snapshots only · always KMS-encrypted ·<br/>vectors up to 16,000 dimensions"]
    VS --> LIM

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class C3,G,SL run
    class CL,MG opt
    class LIM warn
```

> **Hook:** *"Can't scale to zero" assumes Classic collections. Collection groups can go to 0 OCUs.*

🖼️ [Open as image](diagrams/kb-vector/26-opensearch-serverless.png)

---

## 27. Amazon S3 Vectors

```mermaid
flowchart TB
    subgraph SETUP["Setup"]
        direction LR
        B["Vector bucket<br/>≤ 10,000 per Region"] --> I["Vector index<br/>dimensions 1–4,096 + distance metric<br/>≤ 2B vectors · CLASSIC or ENHANCED"] --> OPS["put_vectors / query_vectors<br/>+ metadata · top-K ≤ 10,000"]
    end
    subgraph BP["Best practices"]
        direction LR
        P1["Batches of ≤ 500<br/>vectors per call"] ~~~ P2["≤ 1,000 put/delete req/s<br/>or 2,500 vectors/s per index<br/>· retry on 429"] ~~~ P3["One index per tenant"] ~~~ P4["Non-filterable metadata<br/>for keys you don't filter on"]
    end
    subgraph MORE["Good to know"]
        direction LR
        F1["Strongly consistent writes ·<br/>sub-second cold, ~100 ms warm"] ~~~ F2["Full-text + hybrid search<br/>(not vector-only any more)"] ~~~ F3["ENHANCED: 100 KB metadata,<br/>40 KB filterable (CLASSIC: 40 KB / 2 KB)"]
    end
    SETUP ~~~ BP ~~~ MORE
    TIER["Tiered: S3 Vectors for rarely queried data, OpenSearch for hot data ·<br/>🟥 export to OpenSearch COPIES the data (pay for both)"]
    MORE --> TIER

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class B,I,OPS run
    class P1,P2,P3,P4 opt
```

> **Hook:** *Cheapest store for big, cold vector sets. Batch writes, one index per tenant, retry 429s. No hierarchical chunking (metadata limits).*

🖼️ [Open as image](diagrams/kb-vector/27-amazon-s3-vectors.png)

---

## 28. Aurora PostgreSQL with pgvector

```mermaid
flowchart LR
    subgraph WHY["Why choose it"]
        direction TB
        W1["Relational data + vectors"]
        W2["SQL joins, complex filters,<br/>transactions"]
        W3["Small to medium RAG on<br/>mostly structured data"]
        W1 ~~~ W2 ~~~ W3
    end
    subgraph REQ["To use it as a Bedrock KB store"]
        direction TB
        R1["pgvector 0.5.0 or later<br/>(for HNSW)"]
        R2["RDS Data API enabled"]
        R3["HNSW index with the cosine<br/>operator on the embedding column"]
        R4["Credentials in Secrets Manager"]
        R5["🟥 Create metadata columns yourself<br/>to filter on them"]
        R1 ~~~ R2 ~~~ R3 ~~~ R4 ~~~ R5
    end
    WHY --> REQ
    AUR["Aurora: 6 copies across 3 AZs ·<br/>up to 15 read replicas · failover < 30 s"]
    REQ -.- AUR

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class W1,W2,W3 run
    class R1,R2,R3,R4 ctrl
    class R5 warn
```

> **Hook:** *Already on Postgres and need joins → pgvector. Remember: 0.5.0+, Data API, HNSW cosine index, Secrets Manager.*

🖼️ [Open as image](diagrams/kb-vector/28-aurora-postgresql-with-pgvector.png)

---

## 29. DynamoDB vector indexes

```mermaid
flowchart TB
    T[("DynamoDB table<br/>chat history, app data")] --> VI["Vector index<br/>CreateTable / UpdateTable (VectorIndexes)<br/>≤ 5 per table (adjustable to 20)"]
    VI --> SV["SearchVectors API (ANN)<br/>COSINE · EUCLIDEAN · DOT_PRODUCT"]
    subgraph RULES["Rules"]
        direction LR
        R1["Up to 4,096 dimensions<br/>wrong count → write rejected"] ~~~ R2["🟥 On-demand mode only"] ~~~ R3["🟥 Not readable by Query, Scan,<br/>PartiQL or DAX"]
    end
    subgraph FIL["Filters"]
        direction LR
        F1["Partition key: equality only"] ~~~ F2["Inline attributes: = · <> · IN<br/>(numbers also ranges)"] ~~~ F3["Distance function and projection<br/>fixed at creation"]
    end
    SV ~~~ RULES ~~~ FIL
    ALT["Alternative: zero-ETL DynamoDB → OpenSearch<br/>to feed a Bedrock KB"]
    T -.- ALT

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class VI,SV run
    class R2,R3 warn
```

> **Hook:** *Data already in DynamoDB → search it in place: no separate vector DB, no sync pipeline.*

🖼️ [Open as image](diagrams/kb-vector/29-dynamodb-vector-indexes.png)

---

## 30. Keeping a vector index fresh

```mermaid
flowchart TB
    subgraph CHG["Detect changes"]
        direction LR
        D1["S3 events /<br/>EventBridge"] ~~~ D2["DynamoDB Streams<br/>→ Lambda"] ~~~ D3["SaaS webhooks"] ~~~ D4["Scheduled sync"]
    end
    CHG --> EMB["Lambda → Bedrock embeddings → vector store<br/>(or KB StartIngestionJob)"]
    EMB --> MAINT
    subgraph MAINT["Rebuild for drift or fragmentation (blue/green index)"]
        direction LR
        S["EventBridge<br/>schedule"] --> SF["Step Functions<br/>Lambda or ECS/Fargate"] --> NEW["Build a new index<br/>with fresh embeddings"] --> VAL{"Validate"} -->|"ok"| ALIAS["Swap the index alias"]
    end
    MAINT --> MON["Monitor: search latency, CPU / JVM pressure,<br/>shard health, OCUs · every chunk has a non-empty<br/>embedding of the right dimension"]
    X["🟥 AWS Batch appears in the course here —<br/>out of scope for the exam"]
    SF -.- X

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class ALIAS,EMB run
    class SF ctrl
    class X warn
```

> **Hook:** *Small changes → incremental updates. Big rebuild → new index, validate, swap the alias (zero downtime).*

🖼️ [Open as image](diagrams/kb-vector/30-keeping-a-vector-index-fresh.png)

---

## 31. Semantic caching

```mermaid
flowchart LR
    P(["New prompt"]) --> E["Embed the prompt"]
    E --> C{"Similar prompt in the cache?<br/>similarity > threshold"}
    C -->|"yes"| HIT(["Return the cached answer<br/>no model call"])
    C -->|"no"| FM["Call the FM"]
    FM --> STORE["Store prompt vector + answer<br/>ElastiCache for Valkey / MemoryDB"]
    STORE --> ANS(["Answer"])
    T["🟥 Tune the threshold: too loose returns the wrong answer ·<br/>check the overhead is worth it"]
    C -.- T

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class HIT run
    class T warn
```

> **Hook:** *Semantic cache matches meaning (can return someone else's answer). Prompt caching only reuses an identical prefix (never does).*

🖼️ [Open as image](diagrams/kb-vector/31-semantic-caching.png)

---

## 32. Exam quick-pick

```mermaid
flowchart TB
    subgraph G2["Vector stores"]
        direction LR
        Q7["Huge corpus, lowest cost"] --> A7["S3 Vectors"]
        Q8["Spiky traffic, no clusters"] --> A8["OpenSearch Serverless"]
        Q9["Binary embeddings"] --> A9["OpenSearch"]
        Q10["Postgres + joins"] --> A10["Aurora pgvector"]
        Q11["Graph relationships"] --> A11["Neptune Analytics"]
        Q12["Latency-sensitive shards"] --> A12["10–30 GiB"]
    end
    subgraph G1["Knowledge Bases"]
        direction LR
        Q1["Debug retrieval, own prompt"] --> A1["Retrieve"]
        Q2["Managed answer + citations"] --> A2["RetrieveAndGenerate"]
        Q3["Exact codes ranked too low"] --> A3["HYBRID + rerank"]
        Q4["Filter by department"] --> A4[".metadata.json sidecar"]
        Q5["Own chunking, no FM cost"] --> A5["NONE + Lambda POST_CHUNKING"]
        Q6["New docs not showing"] --> A6["StartIngestionJob"]
    end

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef a fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12 a
```

> **Hook:** *Read the cue, name the feature — most KB questions are really about retrieval quality or freshness.*

🖼️ [Open as image](diagrams/kb-vector/32-exam-quick-pick.png)
