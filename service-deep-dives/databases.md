# AWS Databases Notes

> 🖼️ **Prefer pictures?** The [databases visual guide](../visual-guides/databases.md) has diagrams of the main ideas in these notes.

Study notes on **AWS databases** for the AIP-C01 exam, written from the official AWS guides for each service (checked December 2026). They cover the seven database services on the [exam's in-scope list](https://docs.aws.amazon.com/aws-certification/latest/ai-professional-01/aip-01-in-scope-services.html): **Aurora, RDS, DynamoDB, DynamoDB Streams, ElastiCache, DocumentDB and Neptune**. MemoryDB is included for comparison because it appears in semantic caching questions.

The exam won't test you as a database administrator. It asks **which database fits a GenAI job**: storing vectors, chat history, cached answers, relationships or exact business facts.

> **Recent changes:** DynamoDB now has built-in **vector indexes**. ElastiCache for Valkey has **vector, full-text and hybrid search**, and an optional **durability** mode. Older material that says "DynamoDB can't do vector search" or "ElastiCache always loses data" is out of date.

> OpenSearch and S3 Vectors aren't databases on the exam list, so they're covered in the [study notes](../notes/study-notes.md) and the [vector store diagrams](../visual-guides/knowledge-bases-vector-stores.md#19-choosing-a-vector-store) instead.

---

## Contents

1. [The databases at a glance](#1-the-databases-at-a-glance)
2. [Limits to remember](#2-limits-to-remember)
3. [Amazon RDS](#3-amazon-rds)
4. [Amazon Aurora](#4-amazon-aurora)
5. [pgvector on Aurora and RDS](#5-pgvector-on-aurora-and-rds)
6. [Aurora as a Bedrock Knowledge Base store](#6-aurora-as-a-bedrock-knowledge-base-store)
7. [Calling models from SQL: Aurora machine learning](#7-calling-models-from-sql-aurora-machine-learning)
8. [Connecting: Data API vs RDS Proxy](#8-connecting-data-api-vs-rds-proxy)
9. [DynamoDB basics](#9-dynamodb-basics)
10. [DynamoDB for chat history and agent state](#10-dynamodb-for-chat-history-and-agent-state)
11. [DynamoDB vector indexes](#11-dynamodb-vector-indexes)
12. [DynamoDB Streams](#12-dynamodb-streams)
13. [ElastiCache and MemoryDB](#13-elasticache-and-memorydb)
14. [Semantic caching](#14-semantic-caching)
15. [Amazon DocumentDB](#15-amazon-documentdb)
16. [Amazon Neptune and GraphRAG](#16-amazon-neptune-and-graphrag)
17. [Vector search compared](#17-vector-search-compared)
18. [Moving data: zero-ETL and text-to-SQL](#18-moving-data-zero-etl-and-text-to-sql)
19. [Security](#19-security)
20. [Databases in GenAI architectures](#20-databases-in-genai-architectures)
21. [Exam cues and traps](#21-exam-cues-and-traps)

---

## 1. The databases at a glance

| Service | Type | Its GenAI job | Vector search |
|---|---|---|---|
| **RDS** | Relational, managed engines | Business data; pgvector on PostgreSQL | PostgreSQL + pgvector |
| **Aurora** | Relational, built for the cloud | **SQL + vectors** together; Bedrock KB store | Aurora PostgreSQL + pgvector |
| **DynamoDB** | Serverless key-value and document | **Chat history**, sessions, agent state, metadata | Built-in vector indexes |
| **ElastiCache** | In-memory | **Semantic cache**, sessions, rate limits | Valkey 8.2 and later |
| **MemoryDB** | Durable in-memory | Semantic cache that must not lose data | Yes |
| **DocumentDB** | JSON documents, MongoDB-compatible | Vectors beside existing MongoDB-style data | 5.0 and later |
| **Neptune** | Graph | **Relationships**, GraphRAG | **Neptune Analytics** |

**Which can be a Bedrock Knowledge Base vector store?** From this list, only **Aurora PostgreSQL** and **Neptune Analytics**. With the others, you write the retrieval code yourself.

> **First question to ask:** where does the data already live? The exam usually favors searching it there over adding a new database and a sync pipeline.

---

## 2. Limits to remember

| Item | Limit |
|---|---|
| DynamoDB item size | **400 KB** |
| DynamoDB partition | 3,000 read units and 1,000 write units per second |
| DynamoDB `Query` or `Scan` page | 1 MB |
| DynamoDB transaction | 100 items, 4 MB, one Region |
| DynamoDB vector indexes per table | 5 (adjustable to 20) |
| DynamoDB vector dimensions | 4,096 |
| DynamoDB vector `TopK` | **100**; response up to 16 MB, no pagination |
| DynamoDB Streams retention | **24 hours** |
| DAX item cache TTL | 5 minutes by default |
| Aurora storage | 256 TiB on newer engine versions |
| Aurora replicas | 15, plus 1 writer |
| Aurora serverless capacity | **0 to 384 ACUs** (1 ACU ≈ 2 GiB of memory) |
| Aurora Global Database | Up to 10 secondary Regions |
| RDS Data API response | **1 MiB** |
| IAM database authentication token | 15 minutes |
| pgvector indexed dimensions | 2,000 (`vector`), 4,000 (`halfvec`) |
| DocumentDB indexed vector dimensions | 2,000 |
| Neptune Analytics vector index | **1 per graph**, up to 65,535 dimensions |

---

## 3. Amazon RDS

Managed relational databases: **PostgreSQL, MySQL, MariaDB, Oracle, SQL Server and Db2**. AWS handles backups, patching and failover.

**Multi-AZ and read replicas solve different problems:**

| | **Multi-AZ instance** | **Read replica** |
|---|---|---|
| Purpose | **Availability** | **Read scaling** |
| Copying | Synchronous | Asynchronous, so reads can be stale |
| Serves reads? | **No**, the standby is idle | Yes |
| Failover | Automatic | You promote it yourself |

A **Multi-AZ DB cluster** has **two** standbys that can also serve reads.

**In GenAI systems**, RDS usually holds the exact facts a model must not invent, such as orders, balances and prices. An agent tool queries them. RDS can also keep records and metadata while the large files stay in **S3**.

---

## 4. Amazon Aurora

A MySQL- and PostgreSQL-compatible database with separate compute and storage.

- **Storage:** six copies across three Availability Zones. It grows by itself, and you pay for what you use.
- **Failover:** a replica takes over, typically in under 60 seconds and often under 30.
- **Endpoints:** the **writer** endpoint for writes, the **reader** endpoint to spread reads.

### Aurora serverless

- Capacity moves between a minimum and maximum number of **ACUs**, without dropping connections.
- **Scale to zero:** set the minimum to **0 ACUs** and idle instances pause. You then pay only for storage.
- **The catch:** waking up takes about **15 seconds**, and 30 or more after a day asleep. Fine for development, poor for a live chatbot.
- An attached **RDS Proxy** keeps connections open, so the instances never pause.

### Aurora Global Database

One primary Region takes writes; up to 10 secondary Regions serve local reads. RPO is typically seconds and RTO minutes. For **writes in every Region**, choose DynamoDB global tables instead.

### Optimized Reads

Uses fast local NVMe storage to extend the cache when data is bigger than memory. Aurora instances with local NVMe (such as R6gd and R8gd) support it. Large vector indexes are a good fit. The full tiered cache needs the **I/O-Optimized** cluster setting.

---

## 5. pgvector on Aurora and RDS

**pgvector** is a PostgreSQL extension that adds a `vector` column type and similarity search. One SQL statement can then combine meaning, exact filters and joins:

```sql
SELECT d.title, c.chunk
FROM   chunks c
JOIN   documents d ON d.id = c.doc_id
WHERE  d.department = 'legal' AND d.status = 'approved'
ORDER  BY c.embedding <=> $1      -- cosine distance to the query vector
LIMIT  5;
```

| Operator | Distance |
|---|---|
| `<=>` | **Cosine** |
| `<->` | Euclidean (L2) |
| `<#>` | Negative inner product |

**Index types**

| | **HNSW** | **IVFFlat** |
|---|---|---|
| Search speed and recall | Better | Lower |
| Build time and memory | Higher | Lower |
| Needs data before you build? | No | **Yes**, it groups existing rows |
| Pick it for | Most RAG work | Fast builds, tight memory |

**Things that go wrong**

- **No index** means PostgreSQL scans every row: exact, but slow at scale.
- **The operator must match the index.** An index built with `vector_cosine_ops` isn't used by `<->`.
- **A strict filter returns too few rows.** pgvector filters *after* the HNSW search. Turn on **iterative index scans** (pgvector 0.8.0 or later).
- **Too many dimensions.** Above 2,000, use `halfvec` or a smaller embedding.

---

## 6. Aurora as a Bedrock Knowledge Base store

**Checklist**

1. Aurora **PostgreSQL** with **pgvector 0.5.0 or later**.
2. **RDS Data API** turned on.
3. Database credentials in **AWS Secrets Manager**.
4. The cluster in the **same AWS account** as the knowledge base.
5. A table with these columns **before** you create the knowledge base:

| Column | Type | Index |
|---|---|---|
| `id` | UUID primary key | Primary key |
| `embedding` | `vector(n)` | **HNSW** with `vector_cosine_ops` (required) |
| `chunks` | text | **GIN** full-text (required) |
| `metadata` | JSON | None; Bedrock manages it |
| `custom_metadata` | JSONB (optional) | **GIN**, needed for metadata filters |

- `n` must equal the **embedding model's dimensions**.
- **Metadata filtering needs your own setup** in Aurora: either the one `custom_metadata` column, or a column for each attribute. Other vector stores don't need this.
- The field mapping **can't be changed** after the knowledge base is created.

---

## 7. Calling models from SQL: Aurora machine learning

The **`aws_ml`** extension lets SQL call AWS AI services:

| Service | Use |
|---|---|
| **Amazon Bedrock** | `aws_bedrock.invoke_model`, `aws_bedrock.invoke_model_get_embeddings` |
| **SageMaker AI** | Your own model endpoint (CSV input and output) |
| **Amazon Comprehend** | Sentiment |

```sql
SELECT aws_bedrock.invoke_model_get_embeddings(
  model_id     := 'amazon.titan-embed-text-v2:0',
  content_type := 'application/json',
  json_key     := 'embedding',
  model_input  := '{"inputText": "How do I reset my password?"}');
```

- Bedrock needs `aws_ml` **2.0** and an IAM role attached to the cluster.
- The service must be in the **same Region** as the cluster.
- Bedrock calls are **one at a time**, with no batching. For millions of rows, use Bedrock **batch inference** instead.

---

## 8. Connecting: Data API vs RDS Proxy

Lambda can open thousands of connections at once and overwhelm a relational database. There are two fixes:

| | **RDS Data API** | **RDS Proxy** |
|---|---|---|
| What it is | SQL over **HTTPS** | A shared **connection pool** |
| Works with | **Aurora** | RDS and Aurora |
| Lambda in a VPC? | **Not needed** | Needed |
| Sign-in | Secrets Manager + IAM | Secrets Manager or IAM |
| Watch out | 1 MiB response limit; runs on the **writer** only | Same VPC as the database, never public |
| Choose it for | Bedrock KBs, light serverless queries, agent tools | High-traffic Lambda apps; smoother failover |

---

## 9. DynamoDB basics

Serverless NoSQL with single-digit millisecond reads at any scale. No servers, no connections to manage, which suits Lambda.

**Keys**

- The **partition key** decides where an item is stored. Choose one with **many different values**.
- An optional **sort key** orders items that share a partition key.
- **`Query`** reads by key and is efficient. **`Scan`** reads the whole table; avoid it.

**Secondary indexes**

| | **GSI** (global) | **LSI** (local) |
|---|---|---|
| Partition key | Any attribute | Same as the table |
| Add later? | **Yes** | No, only when the table is created |
| Strong consistency | **No** | Yes |
| Per table | 20 (adjustable) | 5 |

**Capacity:** **on-demand** is the default and AWS's recommendation. **Provisioned** can cost less for steady, predictable traffic.

**Consistency:** reads are **eventually consistent** by default. Set `ConsistentRead` for the latest value, at twice the cost.

**Features to know**

| Feature | What it does |
|---|---|
| **TTL** | Deletes expired items for free, but **within a few days**, not on time. Filter out expired items when you read |
| **DAX** | In-memory cache with **microsecond** reads. Only helps eventually consistent reads |
| **Global tables** | **Every Region can write**. Eventually consistent by default, with a strong consistency option |
| **Conditional writes** | Write only if a condition holds. The basis of **idempotency** |
| **Point-in-time recovery** | Restore the table to an earlier moment |

**Items over 400 KB:** put the content in **S3** and store its key, compress it, or split it over several items.

---

## 10. DynamoDB for chat history and agent state

The exam guide names **DynamoDB for conversation history storage** (skill 1.6.2). A typical design:

| Attribute | Example | Why |
|---|---|---|
| Partition key | `SESSION#9f2c` | One `Query` returns the whole conversation |
| Sort key | `2026-12-22T10:15:03Z#msg-07` | Messages come back in order |
| `role`, `content` | `user`, "Where is my order?" | What you send back to the model |
| `tokens` | 212 | Helps trim history to a token budget |
| `expiresAt` | 1800489600 | **TTL** in Unix seconds clears old chats |

- **Newest messages only:** `Query` with `ScanIndexForward = false` and a `Limit`, then reverse the result.
- **Don't keep the whole chat in one item.** It heads for the 400 KB limit, and every write costs more.
- **All of a user's sessions:** add a GSI keyed on the user ID.
- **Isolate users:** the IAM condition **`dynamodb:LeadingKeys`** limits each person to their own partition keys.

**Other jobs:** idempotency keys, circuit breaker state, WebSocket connection IDs, prompt settings, feedback records and exact-match answer caches.

**DynamoDB or AgentCore Memory?** DynamoDB stores what you write and gives you full control. **AgentCore Memory** also extracts long-term facts and preferences for you. "Least effort long-term agent memory" → AgentCore Memory.

---

## 11. DynamoDB vector indexes

Similarity search on embeddings stored in your own items, with **no separate vector database or sync pipeline**.

- Read with the **`SearchVectors`** API. `Query`, `Scan`, PartiQL and DAX don't work on a vector index.
- **On-demand capacity only.**
- **Distance:** `COSINE` (safe default), `EUCLIDEAN` or `DOT_PRODUCT`.
- **Dimensions, distance function and projection are fixed** when you create the index.
- Search is **approximate**, and new writes reach the index **asynchronously**.

**Filtering**

| | Rule |
|---|---|
| **Partition key** (optional) | If the index has one, **every** search must give **exactly one** value. Use it for tenant ID |
| **Inline filters** | Up to 18 attributes. `=`, `<>`, `IN`, `AND`, `OR`, `NOT`; ranges and `BETWEEN` on numbers only |

**Traps**

- **DynamoDB doesn't create embeddings.** If the text changes, you must embed it again. Streams + Lambda does this well.
- **`dynamodb:LeadingKeys` doesn't work with `SearchVectors`.** Your application must enforce tenant isolation.
- **Changing embedding model?** Create a second index, backfill it, compare, then switch.
- **Need hybrid or full-text search?** Use zero-ETL to **OpenSearch**.

---

## 12. DynamoDB Streams

An ordered log of every change to a table's items, kept for **24 hours**.

- Each change appears **once**, and changes to the same item stay in order.
- Records can include the keys only, the new image, the old image, or both.
- **Lambda** is the usual reader. Its processing is **at least once**, so make it idempotent.

| | **DynamoDB Streams** | **Kinesis Data Streams for DynamoDB** |
|---|---|---|
| Retention | 24 hours | Up to 1 year |
| Readers per shard | 2 | 5, or 20 with enhanced fan-out |
| Choose it for | Lambda triggers | Long retention, many readers |

**GenAI pattern:** product description changes → stream → Lambda → embedding model → write the vector back. Skip changes where the text is the same, or the write-back **triggers itself forever**.

---

## 13. ElastiCache and MemoryDB

**ElastiCache** is a managed in-memory store with three engines: **Valkey**, **Redis OSS** and **Memcached**.

| | **Valkey / Redis OSS** | **Memcached** |
|---|---|---|
| Data types | Lists, hashes, sorted sets and more | Simple key-value |
| Replication and failover | Yes | No replication on node-based clusters |
| Vector search | **Valkey 8.2 and later** | No |
| Choose it for | Almost everything in GenAI | The simplest cache, multi-threaded |

- **Serverless** scales by itself. **Node-based** gives more control.
- **Search:** node-based clusters from Valkey 8.2 (vectors only), and **9.0** adds full-text and hybrid. Serverless caches need **9.0 or 9.1**.

**ElastiCache or MemoryDB?**

| | **ElastiCache** | **MemoryDB** |
|---|---|---|
| Main role | **Cache** in front of another store | **Primary database** in memory |
| Durability | Optional, on node-based Valkey | **Built in**, across AZs |
| Reads / writes | Microseconds | Microseconds / single-digit milliseconds |
| Vector search scaling | Cluster can have several shards | **Single shard only** |

**Caching strategies**

| Strategy | How | Trade-off |
|---|---|---|
| **Lazy loading** (cache-aside) | Fill the cache after a miss | Only useful data is cached, but it can go stale |
| **Write-through** | Update the cache on every write | Fresh, but caches data nobody reads |
| **TTL** | Expire entries | Add it to both |

**Other GenAI jobs:** short-term agent memory, tool result caching and rate limit counters. ElastiCache also offers **distributed KV caching**, which shares model attention state between GPU servers for **self-hosted** LLMs. That's unrelated to semantic caching.

---

## 14. Semantic caching

Reuse an earlier answer when a new question **means the same thing**.

1. Embed the new question.
2. Search the cache for a similar earlier question.
3. **Similar enough?** Return the stored answer; the LLM isn't called.
4. **Not similar enough?** Call the LLM, then store the question, answer and a TTL.

| Threshold | Hit rate (AWS example) | Suits |
|---|---|---|
| 0.95 | ~25% | Medical, legal, financial |
| 0.90 | ~55% | General chatbots |
| 0.80 | ~75% | FAQ and IT support |
| 0.75 | ~90% | High-volume repetitive questions |

**Start high (0.90 to 0.95)** and lower it while you check quality.

- **Wrong answers from the cache?** Raise the threshold. **Too few hits?** Lower it.
- **Multi-turn chat:** "Tell me more" means nothing alone. Embed the question **with** its context.
- **Personal or permission-based answers:** filter by tenant and user, or don't cache them. Otherwise one user can see another's answer.
- **Fast-changing answers** (stock, prices): use a short TTL or no cache.

**Don't mix up the caches**

| Cache | Matches | Model called? |
|---|---|---|
| **Exact-match** (DynamoDB or ElastiCache) | Identical request | No |
| **Semantic** (Valkey or MemoryDB) | Similar meaning | No |
| **Bedrock prompt caching** | Identical prompt **prefix** | **Yes**, with cheaper input |

---

## 15. Amazon DocumentDB

A managed JSON document database that works with **MongoDB** drivers and tools.

- Built like Aurora: storage across three AZs, one writer and up to **15 replicas**.
- **Vector search** needs version **5.0 or later** on an **instance-based** cluster, not an elastic cluster.
- **HNSW or IVFFlat**, with cosine, Euclidean or dot product, up to **2,000 dimensions** when indexed.
- **Change streams** record changes for 3 hours by default (up to 7 days) and can trigger **Lambda**.
- **Zero-ETL to OpenSearch** adds full-text and hybrid search.

**Choose it when** the application already uses MongoDB or needs flexible JSON with vectors alongside.

**It isn't a Bedrock Knowledge Base store.** MongoDB **Atlas** is, but that's a different, third-party product.

---

## 16. Amazon Neptune and GraphRAG

A **graph** stores things (nodes) and how they connect (edges). Use one when the question is about the **connections**.

| | **Neptune Database** | **Neptune Analytics** |
|---|---|---|
| Built for | Live transactions, many small queries | Analysis over the whole graph, **in memory** |
| Query languages | Gremlin, openCypher, SPARQL | openCypher |
| Graph algorithms | No | **Yes** (PageRank, communities, shortest path) |
| **Vector search** | No | **Yes** |
| **Bedrock GraphRAG** | No | **Yes** |

**Neptune Analytics vector index:** created **only when the graph is created**, one per graph, with fixed dimensions. Vector updates **aren't ACID**, so make them idempotent.

### GraphRAG with Bedrock Knowledge Bases

1. During ingestion, a model finds entities and relationships in your documents and builds the graph.
2. A query starts with a normal **vector search**.
3. It then **follows links** in the graph to related chunks, even in other documents.
4. The model answers from the combined context.

**Choose it for** multi-hop questions, such as "Which customers are affected by the supplier recall?" Plain vector search finds similar passages but doesn't connect them.

**Limits:** **Amazon S3** is the only data source, 1,000 files per data source (adjustable to 10,000), no custom graph building and no graph autoscaling.

---

## 17. Vector search compared

| | **Aurora pgvector** | **DynamoDB** | **ElastiCache Valkey** | **MemoryDB** | **DocumentDB** | **Neptune Analytics** |
|---|---|---|---|---|---|---|
| Best at | SQL joins + vectors | Vectors beside app data | Lowest latency | Durable, low latency | JSON + vectors | Relationships + vectors |
| Bedrock KB store | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ (GraphRAG) |
| Serverless | ✅ | ✅ | ✅ (9.0, 9.1) | ❌ | ❌ | Graph sessions stop when idle |
| Index | HNSW, IVFFlat | Managed | HNSW, FLAT | HNSW, FLAT | HNSW, IVFFlat | Managed |
| Max dimensions | 2,000 / 4,000 | 4,096 | 32,768 (4,096 serverless) | 32,768 | 2,000 | 65,535 |

**When none of them is the answer**

- **Hybrid search, huge scale or search analytics** → **OpenSearch**.
- **Lowest storage cost and rare queries** → **S3 Vectors**.
- **No vector store to manage** → a **managed Bedrock Knowledge Base**.

---

## 18. Moving data: zero-ETL and text-to-SQL

**Zero-ETL** copies data continuously without a pipeline to maintain:

| From | To | Why |
|---|---|---|
| **DynamoDB** | OpenSearch | Full-text and **hybrid search** |
| **DocumentDB** | OpenSearch | Same |
| **Aurora** | Redshift or SageMaker lakehouse | Analytics and ML |

**Text-to-SQL**: use it when the answer must be **exact**.

- A Bedrock **structured data** knowledge base turns questions into SQL. Its query engine is **Amazon Redshift**, over data in Redshift or the Glue Data Catalog. **It doesn't query Aurora or RDS directly.**
- For Aurora or RDS, either copy the data with zero-ETL or give an agent a **tool** that runs SQL.
- **Protect the database:** a **read-only** role, allowed tables only, row limits and timeouts. Treat SQL written by a model as untrusted.

| Question | Technique |
|---|---|
| "What is our refund policy?" | **RAG** over documents |
| "How many refunds last month?" | **Text-to-SQL** |
| "Which refunds link to the same supplier?" | **Graph** |

---

## 19. Security

| Need | Use |
|---|---|
| Encryption at rest | **KMS**. DynamoDB always encrypts. RDS and Aurora: choose it **at creation** |
| Encrypt an existing unencrypted RDS database | Snapshot → encrypted copy → restore |
| No passwords in code | **Secrets Manager** with rotation, or **IAM database authentication** |
| Private access to DynamoDB | **Gateway endpoint** (free) |
| Private access to the RDS Data API | **Interface endpoint** (PrivateLink) |
| Network isolation | RDS, Aurora, ElastiCache, DocumentDB and Neptune run in your **VPC**: private subnets and security groups |
| Per-user rows in DynamoDB | IAM **`dynamodb:LeadingKeys`** (not for `SearchVectors`) |
| Per-tenant rows in PostgreSQL | **Row-level security** |
| Track who read what | CloudTrail data events for DynamoDB; database audit logs for Aurora |

**Chat history is personal data.** Redact PII before storing it, set a TTL, and be able to delete everything for one user. **Embeddings and cached answers count too**, so delete those with the source.

---

## 20. Databases in GenAI architectures

| Goal | Design |
|---|---|
| **Serverless chatbot** | API Gateway → Lambda → Bedrock, history in **DynamoDB** with TTL |
| **RAG over documents and business tables** | Bedrock KB on **Aurora pgvector**, joined with SQL |
| **Cut cost on repeated questions** | **ElastiCache for Valkey** semantic cache in front of Bedrock |
| **Keep embeddings fresh** | **DynamoDB Streams** → Lambda → embedding model → vector index |
| **Multi-hop answers** | Bedrock KB with **Neptune Analytics** GraphRAG |
| **Agent looks up an order** | Agent tool → Lambda → **Data API** → Aurora |
| **Avoid paying twice for a retry** | **DynamoDB conditional write** on the request ID, before calling the model |
| **Circuit breaker for a failing model** | State in **DynamoDB**, checked by Step Functions |
| **Global chatbot** | **DynamoDB global tables** + Bedrock cross-Region inference |

**One system often uses several:** DynamoDB for sessions, Valkey for the cache, Aurora for business data, and a knowledge base for documents. Related notes: [Lambda](lambda.md), [Step Functions](step-functions.md), [Bedrock](bedrock.md), [SQS and SNS](sqs-sns.md).

---

## 21. Exam cues and traps

**Cues**

- **"Store conversation history, serverless, low latency"** → **DynamoDB**.
- **"Old sessions must expire automatically"** → **DynamoDB TTL**.
- **"Already on PostgreSQL; combine SQL joins with semantic search"** → **Aurora PostgreSQL + pgvector**.
- **"Many differently worded versions of the same question"** → **semantic cache** on ElastiCache for Valkey.
- **"Cache must survive a failure"** → **MemoryDB**, or Valkey with durability on.
- **"Relationships", "multi-hop", "connected entities"** → **Neptune Analytics** (GraphRAG).
- **"Existing MongoDB workload plus vector search"** → **DocumentDB**.
- **"Vectors for data already in DynamoDB, least overhead"** → **DynamoDB vector index**.
- **"Hybrid search on DynamoDB data"** → **zero-ETL to OpenSearch**.
- **"Re-embed records when they change"** → **DynamoDB Streams → Lambda**.
- **"Lambda exhausts database connections"** → **RDS Proxy** (or the Data API on Aurora).
- **"Microsecond reads from DynamoDB"** → **DAX**.
- **"Active in several Regions, with writes everywhere"** → **DynamoDB global tables**.
- **"Unpredictable relational load, idle at night"** → **Aurora serverless**, scaling to 0 ACUs.
- **"Exact numbers from tables"** → **text-to-SQL**, not vector search.

**Traps**

- A Bedrock KB can use **Aurora PostgreSQL**, not Aurora MySQL, and not DynamoDB, DocumentDB, ElastiCache or MemoryDB.
- An Aurora KB needs the **Data API on**, and **you** create the table, indexes and metadata columns.
- **Neptune Database** has no vector search. **Neptune Analytics** does.
- Neptune Analytics vector indexes can't be added to an existing graph.
- **DAX isn't a semantic cache**, and it doesn't speed up strongly consistent reads.
- **TTL isn't instant.** Expired items can stay for days.
- **GSIs can't do strongly consistent reads.**
- A **Multi-AZ standby** (single-standby type) doesn't serve reads.
- **Memcached** has no vector search.
- **Prompt caching still calls the model.** Semantic caching doesn't.
- Query and stored vectors must come from the **same embedding model** with the **same dimensions**.
- Changing the embedding model means **re-embedding everything**.
