# AWS Databases Visual Guide

Pictures of the main ideas in the [databases deep dive](../service-deep-dives/databases.md), which was written from the official AWS guides. Each diagram has a one-line **memory hook** underneath. The diagrams are Mermaid, so they render on GitHub; PNG copies are in [`diagrams/databases/`](diagrams/databases/).

**Related guides:** [knowledge-bases-vector-stores.md](knowledge-bases-vector-stores.md#19-choosing-a-vector-store) (including [pgvector](knowledge-bases-vector-stores.md#28-aurora-postgresql-with-pgvector), [DynamoDB vector indexes](knowledge-bases-vector-stores.md#29-dynamodb-vector-indexes) and [semantic caching](knowledge-bases-vector-stores.md#31-semantic-caching)) · [lambda.md](lambda.md) · end-to-end designs: [architecture-diagrams.md](architecture-diagrams.md)

**Colour key:** 🟦 control / flow · 🟩 recommended / main path · 🟨 option to weigh · 🟥 trap, limit or failure path

---

## Contents

1. [AWS databases at a glance](#1-aws-databases-at-a-glance)
2. [Which database fits the job?](#2-which-database-fits-the-job)
3. [Bedrock Knowledge Base stores](#3-bedrock-knowledge-base-stores)
4. [Numbers to remember](#4-numbers-to-remember)
5. [Multi-AZ or read replica?](#5-multi-az-or-read-replica)
6. [Inside an Aurora cluster](#6-inside-an-aurora-cluster)
7. [Aurora serverless scales to zero](#7-aurora-serverless-scales-to-zero)
8. [Several Regions: Aurora or DynamoDB?](#8-several-regions-aurora-or-dynamodb)
9. [One SQL query, meaning plus facts](#9-one-sql-query-meaning-plus-facts)
10. [HNSW or IVFFlat?](#10-hnsw-or-ivfflat)
11. [Why pgvector returns too few rows](#11-why-pgvector-returns-too-few-rows)
12. [Aurora as a Knowledge Base store](#12-aurora-as-a-knowledge-base-store)
13. [Data API or RDS Proxy?](#13-data-api-or-rds-proxy)
14. [Chat history in DynamoDB](#14-chat-history-in-dynamodb)
15. [DynamoDB indexes](#15-dynamodb-indexes)
16. [Vector search in DynamoDB, per tenant](#16-vector-search-in-dynamodb-per-tenant)
17. [Keep embeddings fresh with Streams](#17-keep-embeddings-fresh-with-streams)
18. [DAX, ElastiCache or MemoryDB?](#18-dax-elasticache-or-memorydb)
19. [Lazy loading or write-through?](#19-lazy-loading-or-write-through)
20. [Tuning a semantic cache](#20-tuning-a-semantic-cache)
21. [Three caches that sound alike](#21-three-caches-that-sound-alike)
22. [Neptune Database or Neptune Analytics?](#22-neptune-database-or-neptune-analytics)
23. [How GraphRAG connects documents](#23-how-graphrag-connects-documents)
24. [RAG, SQL or graph?](#24-rag-sql-or-graph)
25. [Zero-ETL paths](#25-zero-etl-paths)
26. [Securing the data](#26-securing-the-data)
27. [One assistant, several databases](#27-one-assistant-several-databases)
28. [Exam quick-pick](#28-exam-quick-pick)

---

## 1. AWS databases at a glance

```mermaid
mindmap
  root((AWS databases))
    Relational
      RDS
      Aurora
      SQL joins and transactions
      pgvector
    Key-value
      DynamoDB
      Chat history
      Agent state
    In-memory
      ElastiCache
      MemoryDB
      Semantic cache
    Document
      DocumentDB
      MongoDB-compatible
    Graph
      Neptune
      Relationships
      GraphRAG
```

> **Hook:** *Tables, keys, memory, documents, graphs: five shapes of data, five kinds of database.*

🖼️ [Open as image](diagrams/databases/01-aws-databases-at-a-glance.png)

---

## 2. Which database fits the job?

```mermaid
flowchart LR
    A{"What does the<br/>GenAI app need?"}
    A -->|"Chat history,<br/>sessions, agent state"| B["DynamoDB"]
    A -->|"SQL joins<br/>plus vectors"| C["Aurora PostgreSQL<br/>+ pgvector"]
    A -->|"Reuse answers to<br/>similar questions"| E["ElastiCache for Valkey"]
    A -->|"Follow relationships<br/>between things"| F["Neptune Analytics"]
    A -->|"Existing MongoDB app<br/>plus vectors"| G["DocumentDB"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class A ctrl
    class B,C,E,F,G run
```

> **Hook:** *Match the database to the shape of the question, not to the word "vector".*

🖼️ [Open as image](diagrams/databases/02-which-database-fits-the-job.png)

---

## 3. Bedrock Knowledge Base stores

```mermaid
flowchart TB
    KB["Bedrock Knowledge Base<br/>needs a vector store"]
    KB --> Y1["🟩 Aurora PostgreSQL<br/>with pgvector"]
    KB --> Y2["🟩 Neptune Analytics<br/>GraphRAG"]
    KB -.->|"not supported"| N["🟥 DynamoDB<br/>DocumentDB<br/>ElastiCache<br/>MemoryDB"]
    N --> W["Write the retrieval<br/>code yourself"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class KB ctrl
    class Y1,Y2 run
    class N warn
    class W opt
```

> **Hook:** *Of the AWS databases, a Knowledge Base accepts only two: Aurora PostgreSQL and Neptune Analytics.*

🖼️ [Open as image](diagrams/databases/03-bedrock-knowledge-base-stores.png)

---

## 4. Numbers to remember

```mermaid
flowchart TB
    subgraph C["Vectors"]
        direction LR
        C1["pgvector index<br/>2,000 dimensions<br/>(4,000 with halfvec)"] ~~~ C2["DynamoDB vectors<br/>4,096 dimensions<br/>TopK up to 100"] ~~~ C3["Neptune Analytics<br/>1 vector index<br/>per graph"]
    end
    subgraph B["Aurora"]
        direction LR
        B1["15 replicas<br/>6 copies, 3 AZs"] ~~~ B2["Serverless<br/>0 to 384 ACUs"] ~~~ B3["Data API response<br/>1 MiB"]
    end
    subgraph A["DynamoDB"]
        direction LR
        A1["Item<br/>400 KB"] ~~~ A2["Streams keep<br/>24 hours"] ~~~ A3["Partition per second<br/>3,000 reads<br/>1,000 writes"]
    end
    A ~~~ B ~~~ C

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class A1,A2,A3 run
    class B1,B2,B3 ctrl
    class C1,C2,C3 opt
```

> **Hook:** *400 KB per item, 24 hours of stream, 15 replicas, 1 MiB over the Data API.*

🖼️ [Open as image](diagrams/databases/04-numbers-to-remember.png)

---

## 5. Multi-AZ or read replica?

```mermaid
flowchart LR
    subgraph M["Multi-AZ instance: stay available"]
        direction TB
        P1[("Primary")] -->|"synchronous copy"| S1[("Standby")]
        S1 -.- N1["🟥 Serves no reads"]
        S1 -.- N2["Fails over<br/>automatically"]
    end
    subgraph R["Read replica: scale reads"]
        direction TB
        P2[("Primary")] -->|"asynchronous copy"| S2[("Replica")]
        S2 -.- N3["Serves reads,<br/>may be slightly stale"]
        S2 -.- N4["You promote it<br/>yourself"]
    end
    M ~~~ R

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class P1,P2 ctrl
    class S1,S2,N2,N3 run
    class N1 warn
    class N4 opt
```

> **Hook:** *Multi-AZ is a spare tyre. A read replica is an extra lane.*

🖼️ [Open as image](diagrams/databases/05-multi-az-or-read-replica.png)

---

## 6. Inside an Aurora cluster

```mermaid
flowchart TB
    W["Writer endpoint"] --> WI["Writer instance"]
    R["Reader endpoint"] --> R1["Replica 1"] & R2["Replica 2<br/>(up to 15)"]
    WI --> V[("Shared storage volume<br/>6 copies across 3 AZs<br/>grows by itself")]
    R1 --> V
    R2 --> V

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class W,R ctrl
    class WI,R1,R2 run
    class V opt
```

> **Hook:** *Many instances, one shared volume. Writes use one door, reads use another.*

🖼️ [Open as image](diagrams/databases/06-inside-an-aurora-cluster.png)

---

## 7. Aurora serverless scales to zero

```mermaid
flowchart LR
    B["Busy<br/>more ACUs"] -->|"load drops"| L["Quiet<br/>fewer ACUs"]
    L -->|"no connections,<br/>minimum = 0"| Z["Paused at 0 ACUs<br/>pay for storage only"]
    Z -->|"new connection"| K["🟥 Wakes up<br/>about 15 seconds"]
    K --> B
    P["🟥 RDS Proxy attached?<br/>It never pauses"] -.- Z

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class B,L,Z run
    class K,P warn
```

> **Hook:** *Zero ACUs suits development. A live chatbot shouldn't wait 15 seconds to wake up.*

🖼️ [Open as image](diagrams/databases/07-aurora-serverless-scales-to-zero.png)

---

## 8. Several Regions: Aurora or DynamoDB?

```mermaid
flowchart LR
    subgraph A["Aurora Global Database"]
        direction TB
        A1[("Region 1<br/>reads + writes")] -->|"copy"| A2[("Region 2<br/>reads only")]
        A1 -->|"copy"| A3[("Region 3<br/>reads only")]
    end
    subgraph G["DynamoDB global tables"]
        direction TB
        G1[("Region 1<br/>reads + writes")] <--> G2[("Region 2<br/>reads + writes")]
        G1 <--> G3[("Region 3<br/>reads + writes")]
    end
    A ~~~ G

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class A1,G1,G2,G3 run
    class A2,A3 opt
```

> **Hook:** *Aurora Global: one Region writes. DynamoDB global tables: every Region writes.*

🖼️ [Open as image](diagrams/databases/08-several-regions-aurora-or-dynamodb.png)

---

## 9. One SQL query, meaning plus facts

```mermaid
flowchart LR
    Q(["Find approved legal<br/>documents about refunds"]) --> E["Embed the question"]
    E --> S["One SQL statement<br/>in Aurora PostgreSQL"]
    S --> J["JOIN<br/>chunks with documents"]
    S --> F["WHERE<br/>department = legal<br/>status = approved"]
    S --> V["ORDER BY<br/>vector distance"]
    J --> R(["Top 5 chunks"])
    F --> R
    V --> R

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class E,S ctrl
    class J,F,V run
```

> **Hook:** *pgvector lets one query ask "is it similar?" and "is it allowed?" together.*

🖼️ [Open as image](diagrams/databases/09-one-sql-query-meaning-plus-facts.png)

---

## 10. HNSW or IVFFlat?

```mermaid
flowchart TB
    Q{"Which pgvector index?"}
    Q -->|"best search quality,<br/>most RAG work"| H["🟩 HNSW<br/>faster search, better recall"]
    Q -->|"fast build,<br/>less memory"| I["🟨 IVFFlat<br/>lower recall"]
    H --> H1["Slower to build,<br/>uses more memory"]
    I --> I1["Load the data<br/>before you build it"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class Q ctrl
    class H run
    class I,H1,I1 opt
```

> **Hook:** *HNSW is the default choice for RAG, and Bedrock Knowledge Bases require it on Aurora.*

🖼️ [Open as image](diagrams/databases/10-hnsw-or-ivfflat.png)

---

## 11. Why pgvector returns too few rows

```mermaid
flowchart TB
    subgraph BAD["Default: filter after the search"]
        direction LR
        A1["HNSW finds<br/>40 nearest rows"] --> A2["Filter:<br/>department = legal"] --> A3["🟥 Only 2 rows left"]
    end
    subgraph GOOD["Iterative scan (pgvector 0.8.0 or later)"]
        direction LR
        B1["HNSW finds<br/>40 nearest rows"] --> B2["Filter:<br/>department = legal"] --> B3{"Enough rows?"}
        B3 -->|"no, scan more"| B1
        B3 -->|"yes"| B4["🟩 Full result"]
    end
    BAD ~~~ GOOD

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class A1,A2,B1,B2,B3 ctrl
    class A3 warn
    class B4 run
```

> **Hook:** *Strict filter, few results? Turn on iterative index scans.*

🖼️ [Open as image](diagrams/databases/11-why-pgvector-returns-too-few-rows.png)

---

## 12. Aurora as a Knowledge Base store

```mermaid
flowchart TB
    subgraph ONE["1. Prepare the cluster"]
        direction LR
        A1["Aurora PostgreSQL,<br/>same AWS account"] --> A2["pgvector 0.5.0<br/>or later"] --> A3["RDS Data API on"] --> A4["Credentials in<br/>Secrets Manager"]
    end
    subgraph TWO["2. Create the table yourself"]
        direction LR
        B1["embedding<br/>HNSW cosine index"] ~~~ B2["chunks<br/>GIN text index"] ~~~ B3["metadata<br/>JSON"] ~~~ B4["custom_metadata<br/>GIN index, for filters"]
    end
    ONE --> TWO --> KB["3. Create the<br/>Knowledge Base<br/>🟥 field mapping<br/>can't change later"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class A1,A2,A3,A4 ctrl
    class B1,B2,B3 run
    class B4 opt
    class KB warn
```

> **Hook:** *Version, Data API, secret, table. Then the Knowledge Base.*

🖼️ [Open as image](diagrams/databases/12-aurora-as-a-knowledge-base-store.png)

---

## 13. Data API or RDS Proxy?

```mermaid
flowchart TB
    L["Many Lambda functions"] --> X{"How to reach<br/>the database?"}
    X -->|"HTTPS call,<br/>no VPC setup"| D["RDS Data API<br/>Aurora only"]
    X -->|"heavy traffic,<br/>shared connections"| P["RDS Proxy<br/>RDS and Aurora"]
    D --> D1["🟥 1 MiB response<br/>writer instance only"]
    P --> P1["🟥 Lambda must be<br/>in the VPC"]
    X -.->|"direct connections"| N["🟥 Database runs out<br/>of connections"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class L,X ctrl
    class D,P run
    class D1,P1,N warn
```

> **Hook:** *Data API: SQL over HTTPS. RDS Proxy: a shared pool of connections.*

🖼️ [Open as image](diagrams/databases/13-data-api-or-rds-proxy.png)

---

## 14. Chat history in DynamoDB

```mermaid
flowchart LR
    Q["Query one session,<br/>newest N messages"] --> T
    subgraph T["Partition key: SESSION#9f2c"]
        direction TB
        I1["10:15:03 · user<br/>Where is my order?"] ~~~ I2["10:15:06 · assistant<br/>It ships today."] ~~~ I3["10:16:41 · user<br/>Can I change it?"]
    end
    T --> M["Send them to the model<br/>with the new question"]
    T -.- TTL["TTL clears old sessions<br/>🟥 can take a few days"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class Q ctrl
    class I1,I2,I3,M run
    class TTL warn
```

> **Hook:** *One item per message. One Query brings back the conversation, in order.*

🖼️ [Open as image](diagrams/databases/14-chat-history-in-dynamodb.png)

---

## 15. DynamoDB indexes

```mermaid
flowchart TB
    T[("DynamoDB table")]
    T --> G["GSI<br/>new partition key"]
    T --> L["LSI<br/>same partition key,<br/>new sort key"]
    T --> V["Vector index<br/>similar meaning"]
    G --> G1["Add at any time<br/>🟥 no strong reads"]
    L --> L1["Strong reads possible<br/>🟥 only at table creation"]
    V --> V1["SearchVectors API<br/>🟥 on-demand mode only"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class T ctrl
    class G,L,V run
    class G1,L1,V1 opt
```

> **Hook:** *GSI: a different key. LSI: a different order. Vector index: a similar meaning.*

🖼️ [Open as image](diagrams/databases/15-dynamodb-indexes.png)

---

## 16. Vector search in DynamoDB, per tenant

```mermaid
flowchart LR
    U(["User in tenant A"]) --> APP["Your app checks<br/>the user's tenant"]
    APP --> S["SearchVectors<br/>partition key = tenant A"]
    S --> A[("Tenant A vectors")]
    S -.-x B[("Tenant B vectors")]
    X["🟥 IAM LeadingKeys<br/>doesn't work with<br/>SearchVectors"] -.- APP

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class APP,S ctrl
    class A run
    class B opt
    class X warn
```

> **Hook:** *Each search covers exactly one partition key value. Your app must pick the right one.*

🖼️ [Open as image](diagrams/databases/16-vector-search-in-dynamodb-per-tenant.png)

---

## 17. Keep embeddings fresh with Streams

```mermaid
flowchart LR
    U["Product text<br/>changes"] --> T[("DynamoDB table")]
    T --> ST["DynamoDB Streams<br/>24 hours, in order<br/>per item"]
    ST --> L{"Lambda:<br/>did the text change?"}
    L -->|"yes"| E["Bedrock<br/>embedding model"]
    E -->|"write the<br/>new vector"| T
    L -->|"no"| X["🟥 Stop here, or it<br/>loops forever"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class U,L ctrl
    class T,ST,E run
    class X warn
```

> **Hook:** *DynamoDB never re-embeds for you. Streams plus Lambda does, if you guard against the loop.*

🖼️ [Open as image](diagrams/databases/17-keep-embeddings-fresh-with-streams.png)

---

## 18. DAX, ElastiCache or MemoryDB?

```mermaid
flowchart TB
    A{"What do you want<br/>from memory?"}
    A -->|"Faster reads of the same<br/>DynamoDB items"| D["DAX<br/>microseconds"]
    A -->|"A flexible cache, sessions,<br/>semantic cache"| E["ElastiCache<br/>for Valkey"]
    A -->|"A main database that<br/>lives in memory"| M["MemoryDB"]
    D --> D1["🟥 No vectors, no help<br/>with strong reads"]
    E --> E1["Durability is optional"]
    M --> M1["Durable across AZs<br/>🟥 vectors on one shard"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class A ctrl
    class D,E,M run
    class D1 warn
    class E1,M1 opt
```

> **Hook:** *DAX speeds up DynamoDB. ElastiCache is a cache. MemoryDB is a database.*

🖼️ [Open as image](diagrams/databases/18-dax-elasticache-or-memorydb.png)

---

## 19. Lazy loading or write-through?

```mermaid
flowchart TB
    subgraph L["Lazy loading: fill the cache after a miss"]
        direction LR
        L1["App"] -->|"1. look"| L2[("Cache")]
        L1 -->|"2. miss: read"| L3[("Database")]
        L1 -->|"3. store"| L2
    end
    subgraph W["Write-through: fill the cache on every write"]
        direction LR
        W1["App"] -->|"write"| W3[("Database")]
        W1 -->|"write"| W2[("Cache")]
    end
    L ~~~ W

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class L1,W1 ctrl
    class L2,W2 run
    class L3,W3 opt
```

> **Hook:** *Lazy loading can be stale. Write-through caches things nobody reads. Add a TTL to both.*

🖼️ [Open as image](diagrams/databases/19-lazy-loading-or-write-through.png)

---

## 20. Tuning a semantic cache

```mermaid
flowchart LR
    H["0.95<br/>~25% hits"] --> M["0.90<br/>~55% hits"] --> B["0.80<br/>~75% hits"] --> R["0.75<br/>~90% hits"]
    H --- H1["Medical, legal,<br/>financial"]
    M --- M1["General<br/>chatbots"]
    B --- B1["FAQ,<br/>IT support"]
    R --- R1["🟥 Highest risk of<br/>a wrong answer"]

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    class H,M run
    class B opt
    class R,R1 warn
    class H1,M1,B1 q
```

> **Hook:** *Start strict (0.90 to 0.95), then loosen while quality holds. Hit rates are AWS examples.*

🖼️ [Open as image](diagrams/databases/20-tuning-a-semantic-cache.png)

---

## 21. Three caches that sound alike

```mermaid
flowchart TB
    P(["New prompt"]) --> X{"What matches?"}
    X -->|"the exact request"| E["Exact-match cache<br/>DynamoDB or ElastiCache"]
    X -->|"a similar meaning"| S["Semantic cache<br/>Valkey or MemoryDB"]
    X -->|"the same prefix"| C["Bedrock<br/>prompt caching"]
    E --> N["🟩 Model not called"]
    S --> N
    C --> Y["🟨 Model still called,<br/>input costs less"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class X ctrl
    class E,S,N run
    class C,Y opt
```

> **Hook:** *Only prompt caching still calls the model.*

🖼️ [Open as image](diagrams/databases/21-three-caches-that-sound-alike.png)

---

## 22. Neptune Database or Neptune Analytics?

```mermaid
flowchart LR
    N{"Graph data"}
    N -->|"live app, many<br/>small queries"| D["Neptune Database"]
    N -->|"analyze the<br/>whole graph"| A["Neptune Analytics<br/>in memory"]
    D --> D1["🟥 No vector search<br/>No GraphRAG"]
    A --> A1["🟩 Graph algorithms<br/>Vector search<br/>Bedrock GraphRAG"]
    A --> A2["🟥 Vector index only<br/>at graph creation"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class N ctrl
    class D,A,A1 run
    class D1,A2 warn
```

> **Hook:** *Vectors or GraphRAG in the question? The answer is Analytics.*

🖼️ [Open as image](diagrams/databases/22-neptune-database-or-neptune-analytics.png)

---

## 23. How GraphRAG connects documents

```mermaid
flowchart TB
    Q(["Which customers does<br/>the recall affect?"]) -->|"1. vector search<br/>finds Document A"| G
    subgraph G["2. Follow the links in the graph"]
        direction LR
        C1["Document A<br/>Acme recalls part X"] -->|"part X"| C2["Document B<br/>Part X is in Pump 7"] -->|"Pump 7"| C3["Document C<br/>Pump 7 sold to Beta Ltd"]
    end
    G --> M["3. Model answers from<br/>all three documents"] --> A(["Beta Ltd"])

    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class C1,C2,C3 run
    class M ctrl
```

> **Hook:** *Vector search finds the first clue. The graph follows the trail.*

🖼️ [Open as image](diagrams/databases/23-how-graphrag-connects-documents.png)

---

## 24. RAG, SQL or graph?

```mermaid
flowchart TB
    Q{"What kind of question?"}
    Q -->|"What is our<br/>refund policy?"| R["RAG<br/>search documents"]
    Q -->|"How many refunds<br/>last month?"| S["Text-to-SQL<br/>exact numbers"]
    Q -->|"Which refunds share<br/>a supplier?"| G["GraphRAG<br/>connections"]
    S --> S1["Bedrock structured KB<br/>runs on Redshift"]
    S --> S2["Aurora or RDS:<br/>agent tool, read-only role"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class Q ctrl
    class R,S,G run
    class S1,S2 opt
```

> **Hook:** *Explain → RAG. Count → SQL. Connect → graph.*

🖼️ [Open as image](diagrams/databases/24-rag-sql-or-graph.png)

---

## 25. Zero-ETL paths

```mermaid
flowchart LR
    D[("DynamoDB")] --> O["OpenSearch"]
    M[("DocumentDB")] --> O
    O --> O1["Full-text and<br/>hybrid search"]
    A[("Aurora")] --> R["Redshift or<br/>SageMaker lakehouse"]
    R --> R1["Analytics, ML,<br/>text-to-SQL"]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class D,M,A ctrl
    class O,R run
    class O1,R1 opt
```

> **Hook:** *NoSQL goes to OpenSearch for search. Aurora goes to Redshift for analytics.*

🖼️ [Open as image](diagrams/databases/25-zero-etl-paths.png)

---

## 26. Securing the data

```mermaid
flowchart TB
    subgraph C["Data"]
        direction LR
        C1["Encrypt with KMS<br/>RDS: choose at creation"] ~~~ C2["Redact PII before<br/>saving chats"] ~~~ C3["Delete embeddings and<br/>cached answers too"]
    end
    subgraph B["Network"]
        direction LR
        B1["Most databases<br/>private subnets"] ~~~ B2["DynamoDB<br/>gateway endpoint (free)"] ~~~ B3["Data API<br/>interface endpoint"]
    end
    subgraph A["Access"]
        direction LR
        A1["Secrets Manager or<br/>IAM database sign-in"] ~~~ A2["DynamoDB rows<br/>LeadingKeys"] ~~~ A3["PostgreSQL rows<br/>row-level security"]
    end
    A ~~~ B ~~~ C

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef opt fill:#fef9c3,stroke:#a16207,color:#713f12
    class A1,A2,A3 ctrl
    class B1,B2,B3 run
    class C1,C2,C3 opt
```

> **Hook:** *Who gets in, which road they take, and what they can read.*

🖼️ [Open as image](diagrams/databases/26-securing-the-data.png)

---

## 27. One assistant, several databases

```mermaid
flowchart TB
    U(["User"]) --> API["API Gateway + Lambda"]
    API -->|"1. seen this<br/>question before?"| V[("Valkey<br/>semantic cache")]
    API -->|"2. load the<br/>conversation"| D[("DynamoDB<br/>chat history")]
    API -->|"3. ask"| B["Bedrock model"]
    B -->|"document search"| K[("Knowledge Base")]
    B -->|"order lookup tool"| A[("Aurora<br/>business data")]

    classDef ctrl fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class API ctrl
    class V,D,B,K,A run
```

> **Hook:** *Cache first, then memory, then the model with its documents and facts.*

🖼️ [Open as image](diagrams/databases/27-one-assistant-several-databases.png)

---

## 28. Exam quick-pick

```mermaid
flowchart TB
    subgraph G3["Operations"]
        direction LR
        Q9["Lambda uses up<br/>database connections"] --> A9["RDS Proxy"]
        Q10["Writes in every Region"] --> A10["DynamoDB<br/>global tables"]
        Q11["Relational database,<br/>idle at night"] --> A11["Aurora serverless"]
        Q12["Microsecond<br/>DynamoDB reads"] --> A12["DAX"]
    end
    subgraph G2["Search"]
        direction LR
        Q5["Hybrid search on<br/>DynamoDB data"] --> A5["Zero-ETL to<br/>OpenSearch"]
        Q6["Vectors for data already<br/>in DynamoDB"] --> A6["DynamoDB<br/>vector index"]
        Q7["Multi-hop questions"] --> A7["Neptune Analytics<br/>GraphRAG"]
        Q8["Exact totals"] --> A8["Text-to-SQL"]
    end
    subgraph G1["GenAI data"]
        direction LR
        Q1["Conversation history"] --> A1["DynamoDB + TTL"]
        Q2["Same question,<br/>different words"] --> A2["Semantic cache<br/>on Valkey"]
        Q3["PostgreSQL joins<br/>+ vectors"] --> A3["Aurora pgvector"]
        Q4["MongoDB app<br/>+ vectors"] --> A4["DocumentDB"]
    end

    classDef q fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef run fill:#dcfce7,stroke:#15803d,color:#14532d
    class Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12 q
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12 run
```

> **Hook:** *Read the cue, name the database.*

🖼️ [Open as image](diagrams/databases/28-exam-quick-pick.png)
