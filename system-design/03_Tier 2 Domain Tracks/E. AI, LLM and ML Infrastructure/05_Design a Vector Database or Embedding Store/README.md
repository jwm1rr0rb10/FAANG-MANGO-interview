**English** | [Русский](README.ru.md)

# Tier 2 · 4E · 05. A Vector Database / Embedding Store

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5–6 h
> **Key aspects:** exact and approximate nearest-neighbor search, distance metrics, HNSW from the inside, IVF and PQ quantization, in-memory and SSD-based indexes (DiskANN), metadata filtering during search, the write path (a log, growing and sealed segments), deletes and compaction, consistency levels, sharding and scatter-gather, multi-tenancy, hybrid search, benchmarking recall versus QPS
> **Builds on:** [15-search-basics](../../../01_Fundamentals/15_Search%20basics/README.md#11-vector-search), [Tier 2 · 4E · 03 RAG](../03_Design%20a%20RAG%20Pipeline/README.md#9-deep-dive-3-embeddings-and-the-vector-index), [Tier 2 · 4C · 04 Wide-column](../../C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md#7-deep-dive-1-the-lsm-write-path) (segments, as in LSM), [Tier 2 · 4C · 01 Object Storage](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md), [06-partitioning](../../../01_Fundamentals/06_Partitioning/README.md)

---

## 🗺️ How to Read This Walkthrough

The walkthrough follows an interview, but every step includes explanations: **why** a decision is made, **how** a mechanism works and **what happens** if you do it differently. The "📘 Explanation" blocks are theory right where you need it.

| Icon | Meaning |
|:----:|:--------|
| 🎤 | Interviewer |
| 🗣️ | What I (the candidate) say out loud |
| ✏️ | What I draw on the whiteboard |
| ⏱️ | Time budget for the step |
| 📘 | A detailed explanation of a concept |

Callouts: **TIP** — a good technique, **WARNING** — a trap, **IMPORTANT** — a Senior+ signal.

---

## 📑 Contents

0. [What This Problem Teaches](#0-what-this-problem-teaches)
1. [Problem Statement](#1-problem-statement)
2. [Clarifying Questions and Requirements](#2-clarifying-questions-and-requirements)
3. [Capacity Estimates](#3-capacity-estimates)
4. [API](#4-api)
5. [Data Model](#5-data-model)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: Exact and Approximate Search](#7-deep-dive-1-exact-and-approximate-search)
8. [Deep Dive 2: HNSW From the Inside](#8-deep-dive-2-hnsw-from-the-inside)
9. [Deep Dive 3: IVF and PQ Quantization](#9-deep-dive-3-ivf-and-pq-quantization)
10. [Deep Dive 4: Memory Versus Disk](#10-deep-dive-4-memory-versus-disk)
11. [Deep Dive 5: Metadata Filtering](#11-deep-dive-5-metadata-filtering)
12. [Deep Dive 6: The Write Path, Updates and Deletes](#12-deep-dive-6-the-write-path-updates-and-deletes)
13. [Deep Dive 7: Sharding, Replicas and Query Execution](#13-deep-dive-7-sharding-replicas-and-query-execution)
14. [Deep Dive 8: Hybrid Search, Benchmarking and Operations](#14-deep-dive-8-hybrid-search-benchmarking-and-operations)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In [RAG](../03_Design%20a%20RAG%20Pipeline/README.md) the vector index was a ready-made block. Here you have to **build it yourself**: store a billion vectors, find the nearest ones within tens of milliseconds, accept thousands of writes per second, filter by metadata, and not go broke on memory.

The problem combines **algorithms** (graph indexes, clustering, quantization) with **classic database infrastructure** (a log, segments, compaction, sharding). A good answer shows an understanding of both.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Approximate search algorithms | HNSW, IVF, PQ — how they work and what they cost |
| The accuracy — speed — memory trade-off | Recall@k versus QPS versus gigabytes |
| The memory hierarchy | RAM versus SSD |
| The difficulty of filtering | Pre- and post-filtering, selectivity |
| Storage internals | A log, segments, compaction — as in LSM |
| Distributed queries | Scatter-gather, replicas, tail latency |

> [!TIP]
> Start with the main trade-off: **accuracy (recall), latency and memory**. Every index is a choice of a point in that triangle, and the parameters (ef, nprobe, the PQ code size) move the point within it.

---

## 1. Problem Statement

> 🎤 "Design a vector database: a billion 768-dimensional vectors, 10,000 queries per second, k-nearest-neighbor search with metadata filtering, constant inserts and deletes."

**How it's used:**

```
upsert(collection="docs", id="chunk_81", vector=[0.12, -0.03, …], metadata={tenant: "acme", lang: "ru", date: "2026-11-02"})
query(collection="docs", vector=q, k=10, filter={tenant: "acme", lang: "ru"})
→ the 10 nearest passages within < 50 ms, only tenant acme's, in Russian
delete(collection="docs", id="chunk_81") → no longer returned in results
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 27 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many vectors, and what dimensionality? | 1B, 768, float32 | Terabytes in raw form |
| Queries? | 10,000/s, k = 10 | Distributed search |
| Latency? | p99 < 50 ms | An index in memory or on a fast SSD |
| Accuracy? | Recall@10 ≥ 0.95 | Approximate search, parameter tuning |
| Writes? | ~10,000 inserts/s, deletes, updates | A write path with segments |
| Freshness? | A new write is visible within seconds | A growing segment searched by brute force |
| Filters? | By tenant, language, dates and other fields | Filtering during search |
| The metric? | Cosine similarity | Normalizing vectors |
| Tenants? | Thousands, of different sizes | Isolation and packing |

### Functional requirements

1. Collections with a given dimensionality and metric.
2. Inserting, updating and deleting vectors with metadata.
3. k-nearest-neighbor search with a metadata filter.
4. Hybrid search (dense + sparse vectors).
5. Configurable read-after-write consistency.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Recall@10 | ≥ 0.95 | Search quality for RAG and recommendations |
| Latency | p99 < 50 ms | Online scenarios |
| Throughput | 10,000 queries/s, 10,000 inserts/s | Scale |
| Freshness | Seconds | New documents are searchable immediately |
| Cost | Minimal RAM per vector | Terabytes of memory are expensive |
| Durability | An acknowledged write isn't lost | It's a database |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Raw vectors:        1B × 768 × 4 B ≈ 3 TB (float32)
int8 quantization:  1B × 768 × 1 B ≈ 768 GB
PQ (96 bytes per vector): 1B × 96 B ≈ 96 GB
HNSW graph links:   ~2 × M neighbors × 4 B on the bottom layer; at M = 16 ≈ 128 B per vector ≈ 128 GB

Exact search for one query:
  1B × 768 multiply-adds ≈ 1.5 TFLOP
  × 10,000 queries/s → impossible with reasonable resources → approximate search
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| 3 TB of float32 in RAM is very expensive | Quantization, data on SSD, full vectors only for refinement |
| Exact search is impossible at this scale | ANN indexes |
| Graph links are hundreds of GB | Account for them when choosing HNSW |
| PQ compresses 32× | At the cost of accuracy → refinement with full vectors |

---

## 4. API

⏱️ 2 min

```http
POST /v1/collections
{ "name": "docs", "dim": 768, "metric": "cosine",
  "index": { "type": "HNSW", "M": 16, "ef_construction": 200 },
  "partition_key": "tenant", "fields": { "lang": "keyword", "date": "date" } }

POST /v1/collections/docs/upsert   { "items": [{ "id": "chunk_81", "vector": [...], "metadata": {...} }] }
POST /v1/collections/docs/delete   { "ids": ["chunk_81"] }  or  { "filter": { "doc_id": "d_9" } }
POST /v1/collections/docs/query
{ "vector": [...], "k": 10, "filter": { "tenant": "acme", "lang": "ru" },
  "search_params": { "ef": 128 }, "consistency": "bounded" }
→ { "results": [{ "id": "chunk_17", "score": 0.91, "metadata": {...} }, …] }
```

---

## 5. Data Model

⏱️ 3 min

```
A collection
  └─ Shards (by id hash or by a partition key)
       └─ Segments
            ├─ growing (in memory, no index, accepts writes)
            └─ sealed (immutable, with a built index, in object storage)

A segment stores:
  id → a vector (possibly quantized)
  metadata — by column (for fast filters and bitmaps)
  an index (HNSW / IVF-PQ)
  a deletion bitmap
```

📘 The "growing segment + immutable segments + compaction" structure is the same idea as the LSM tree in [the wide-column DB](../../C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md#7-deep-dive-1-the-lsm-write-path), only with segments carrying a vector index instead of SSTables.

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    C["👤 Client"] --> PX["🚪 Proxy<br/>(routing, merging top-k)"]
    PX -->|"write"| WAL[["📜 The write log<br/>(per shard)"]]
    WAL --> DN["✍️ Data nodes:<br/>growing segments,<br/>sealing"]
    DN --> OBJ[("🪣 Object storage<br/>segments and indexes")]
    DN -->|"a sealed segment"| IB["🏗️ Index building<br/>(HNSW / IVF-PQ)"]
    IB --> OBJ
    OBJ --> QN["🔎 Query nodes:<br/>load segments,<br/>search"]
    WAL -->|"fresh writes"| QN
    PX -->|"a query to every shard"| QN
    COORD[("🧭 The coordinator<br/>metadata (etcd)")] -.-> PX & DN & QN & IB
```

🗣️ "An architecture in the spirit of Milvus — separating writes, index building and search:
- **writes** go to **the log** (durability); data nodes accumulate **growing segments** and seal them by size;
- **index building** is a separate pool, with the result in object storage;
- **query nodes** load sealed segments with their indexes and read fresh writes from the log;
- **the proxy** sends a query to the shards and merges the top-k;
- **the coordinator** stores metadata: which segments are where."

---

## 7. Deep Dive 1: Exact and Approximate Search

> 🎤 "Why not compute the distance to every vector?"

### Metrics

| Metric | Formula (the idea) | When |
|:-------|:-------------------|:-----|
| Cosine similarity | The angle between vectors | Text embeddings |
| Dot product | The sum of coordinate products | Same as cosine if vectors are normalized; recommendation models |
| Euclidean (L2) | The length of the difference | Images, some models |

📘 If vectors are **normalized** to length 1 at insert time, cosine similarity turns into a dot product — the fastest operation.

### Exact search

| Scale | Exact search |
|:------|:-------------|
| Thousands to hundreds of thousands of vectors | ✅ Brute force with SIMD or on a GPU — milliseconds |
| A billion | ❌ ~1.5 TFLOP per query |

📘 **Approximate search (ANN)** sacrifices a small amount of accuracy for a speedup of thousands of times. Accuracy is measured by **recall@k**: the share of the true k nearest that were found.

```
The true 10 nearest: {a, b, c, d, e, f, g, h, i, j}
Found:               {a, b, c, d, e, f, g, h, x, y}
Recall@10 = 8 / 10 = 0.8
```

---

## 8. Deep Dive 2: HNSW From the Inside

> 🎤 "How does HNSW work?"

### The idea

📘 **HNSW** (Hierarchical Navigable Small World, Malkov and Yashunin, 2016) is a multi-layer graph. Each vector is a vertex connected to several of its nearest neighbors. Upper layers hold few vertices and long "jumps"; the bottom layer holds every vertex and short links. It resembles a skip list, but in multi-dimensional space.

```mermaid
flowchart TB
    subgraph L2["Layer 2 (few vertices)"]
        A2["A"] --- F2["F"]
    end
    subgraph L1["Layer 1"]
        A1["A"] --- C1["C"] --- F1["F"] --- H1["H"]
    end
    subgraph L0["Layer 0 (every vertex)"]
        A0["A"] --- B0["B"] --- C0["C"] --- D0["D"] --- E0["E"] --- F0["F"] --- G0["G"] --- H0["H"]
    end
    A2 -.-> A1
    F2 -.-> F1
    A1 -.-> A0
    C1 -.-> C0
    F1 -.-> F0
    H1 -.-> H0
```

### Search

```
1. Start at the entry point on the top layer
2. Greedily move to the neighbor closest to the query until nothing closer is found
3. Descend to the layer below from the vertex found
4. On the bottom layer — a "beam" search of width ef: keep the ef best candidates,
   expanding their neighbors while candidates keep improving
5. Return the k best of the ef
```

### Parameters

| Parameter | What it does | Larger → |
|:----------|:-------------|:---------|
| **M** | The number of links per vertex | Higher recall, more memory and build time |
| **ef_construction** | Search width during insertion | A better graph, slower builds |
| **ef (ef_search)** | Search width at query time | Higher recall, higher latency — **tuned per query** |

| HNSW's pros | Cons |
|:------------|:-----|
| High recall at low latency | Everything in memory: vectors + links |
| Incremental insertion | Deletion leaves "holes" in the graph |
| Simple tuning via ef | Building over billions takes a long time |

> [!IMPORTANT]
> **Senior+ signal:** explain that **ef is tuned per query**, while M and ef_construction are set at build time. So the recall/latency trade-off can be changed in production without rebuilding the index, but the graph's quality can't.

---

## 9. Deep Dive 3: IVF and PQ Quantization

> 🎤 "How do you fit a billion vectors into 100 GB?"

### IVF — the inverted file

```
Building: k-means splits vectors into nlist clusters (e.g. 65,536)
          → ~15,000 vectors per cluster on average
A query:  find the nprobe nearest centroids (e.g. 64)
          → scan only those clusters' vectors: ~1M instead of 1B
```

| Parameter | Larger → |
|:----------|:---------|
| nlist | Smaller clusters, faster scans, longer training |
| **nprobe** | Higher recall, slower (tuned per query) |

### PQ — product quantization

```
A 768-dimensional vector → 96 subvectors of 8 dimensions each
For each subvector position — a codebook of 256 "typical" subvectors (trained with k-means)
Each subvector is replaced by the number of its nearest codeword: 1 byte
A vector: 768 × 4 = 3,072 B  →  96 B  (32× smaller)
```

📘 **Fast distance (ADC)**: for a query, a table of distances is precomputed from each of its subvectors to all 256 codewords at each position (96 × 256 values). The distance to a compressed vector = a sum of 96 numbers from the table — with no decompression.

### IVF-PQ with refinement

```mermaid
flowchart LR
    Q["A query"] --> CEN["The nprobe nearest<br/>centroids"]
    CEN --> SCAN["Scanning PQ codes<br/>in the clusters (fast, approximate)"]
    SCAN --> TOP["The top 200 candidates"]
    TOP --> REF["Refinement with full<br/>vectors (RAM or SSD)"]
    REF --> K["The top 10"]
```

| Decision | Why |
|:---------|:----|
| PQ gives a coarse ranking | Quantization error lowers recall |
| **Refinement** with full vectors for the top N | Restores accuracy: full vectors are read only for 200 candidates |
| OPQ (a rotation before PQ) | Lower quantization error |

---

## 10. Deep Dive 4: Memory Versus Disk

> 🎤 "3 TB of RAM is expensive. What are the options?"

| Option | RAM for 1B | Latency | Recall | Comment |
|:-------|:-----------|:--------|:-------|:--------|
| HNSW, float32 | ~3.2 TB | Very low | High | Expensive |
| HNSW, int8 | ~0.9 TB | Low | Nearly as float32 | A good compromise |
| **IVF-PQ** + refinement from SSD | ~0.1–0.2 TB | Low to medium | High with refinement | Cheap |
| **DiskANN** | PQ codes in RAM (~0.1 TB), the graph and full vectors on SSD | Single-digit ms (a few SSD reads) | High | Microsoft: the Vamana graph, optimized for SSD |
| Tiered storage | Hot tenants in RAM, cold ones on SSD | Varies | — | Multi-tenancy |

📘 **DiskANN** (Microsoft, 2019) builds the graph so that search takes **few steps**, each step being one block read from the SSD. Memory holds only compressed PQ codes for navigation. That way a billion vectors are served by one machine with hundreds of GB of RAM and a fast NVMe drive.

> [!TIP]
> A good phrasing: "Choosing an index is choosing **where the full vectors live**: in RAM (HNSW), on SSD with navigation by compressed codes (DiskANN, IVF-PQ + refinement), or nowhere (PQ only, losing accuracy)."

---

## 11. Deep Dive 5: Metadata Filtering

> 🎤 "Find the 10 nearest, but only for tenant acme, in Russian. Why is that hard?"

### Three approaches

| Approach | How | When it breaks |
|:---------|:----|:---------------|
| **Post-filtering** | Find the k' = 100 nearest, then filter | If 1% of the data matches the filter, 1 of the 100 found remains — an incomplete result |
| **Pre-filtering + brute force** | Find every matching ID by filter, then exact search among them | Slow when millions match |
| **Filtering during traversal** ⭐ | A bitmap of allowed IDs; traversing the graph or clusters skips non-matching ones when emitting results | A very selective filter: the graph "breaks apart", and search wanders among filtered-out vertices |

### A planner based on selectivity

```
The filter's selectivity (the matching share) is estimated from metadata statistics:

  > 10%     → index search with a bitmap
  1–10%     → search with a larger ef / nprobe
  < 1%      → exact brute force over only the matching vectors (there are few)

Example: tenant acme = 0.05% of 1B = 500,000 vectors → exact brute force over 500K vectors
         with SIMD takes milliseconds
```

### Partitioning by key

📘 If almost every query filters on one field (e.g. **the tenant**), it's better to **partition the data by that field**: separate segments and indexes per tenant (or per group of small ones). Then the tenant filter is free, and isolation is stronger.

> [!WARNING]
> Post-filtering looks simple and passes tests on small data, but in multi-tenant production it returns **empty or incomplete** results for small tenants. It's a common mistake in homegrown solutions.

---

## 12. Deep Dive 6: The Write Path, Updates and Deletes

> 🎤 "10,000 inserts per second, and new vectors must be findable within seconds. How, if building an index takes minutes?"

### The write path

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Log
    participant D as Data node
    participant Q as Query node
    participant B as Index building

    C->>W: upsert (acknowledged after the log write)
    W->>D: into the growing segment
    W->>Q: into the growing segment on the query node
    Note over Q: The growing segment is searched by brute force — the vector is found within seconds
    D->>D: the segment reached its size → seal it
    D->>B: build HNSW / IVF-PQ
    B->>Q: load the sealed segment with its index
```

| Decision | Why |
|:---------|:----|
| Acknowledging after the write to **the log** | Durability |
| **The growing segment** is searched by brute force | It's small (e.g. up to 1M vectors) — fast, and freshness needs no index |
| Sealing by size or time | Segments of the right size for indexing |
| Index building in a separate pool | It doesn't interfere with search |

### Updates and deletes

| Operation | How |
|:----------|:----|
| A delete | A deletion bitmap (a tombstone); search skips deleted vectors; takes effect immediately |
| An update | Deleting the old vector + inserting the new one |
| **Compaction** | Merging segments, physically removing marked vectors, rebuilding the index — this is how "holes" in HNSW disappear |
| Deleting by filter | Find IDs by metadata → the bitmap |

### Read consistency

| Level | How | Cost |
|:------|:----|:-----|
| **Strong** | The query waits until the query node has applied the log up to the position at query time | Latency |
| **Bounded staleness** | Lag of up to N seconds is allowed | A balance |
| **Eventual** | No waiting | The fastest |
| "Your own writes" | The client passes the position of its last write | Read-your-writes for one client |

---

## 13. Deep Dive 7: Sharding, Replicas and Query Execution

> 🎤 "A billion vectors across dozens of nodes. How is a query executed?"

### Sharding

| Method | Pros | Cons |
|:-------|:-----|:-----|
| **By ID hash** ⭐ | Even load and size | Every query goes to **every** shard |
| By semantics (clusters) | A query goes only to the shards with nearby clusters | Uneven shards, hot clusters, harder rebalancing |
| By tenant | A tenant's query goes to its shard | Large tenants don't fit; small ones get packed |

### Scatter-gather

```
Proxy → a query to all N shards (each searches its own top-k) → merging N × k → the overall top-k

Each shard searches with the same ef: the overall recall is no worse than a shard's recall
```

| Decision | Why |
|:---------|:----|
| **Replicas** of shards | Throughput (QPS) and availability |
| Balancing by replica load | Evenness |
| Tail latency | A query waits for the slowest shard → hedging (retrying on another replica after p95) |
| Capping shard size | So a shard's index fits in a node's memory |

### Multi-tenancy

| Situation | Solution |
|:----------|:---------|
| Thousands of small tenants | Shared segments with a partition key, packing several tenants per node |
| A large tenant | Its own shards |
| A noisy neighbor | Per-tenant query and write limits |
| Data isolation | A mandatory tenant filter, enforced at the proxy |

---

## 14. Deep Dive 8: Hybrid Search, Benchmarking and Operations

### Hybrid search

📘 Dense vectors capture meaning; **sparse** ones (BM25, or learned ones like SPLADE) capture exact terms. The database stores both types, runs both searches and fuses the results with RRF (as in [RAG](../03_Design%20a%20RAG%20Pipeline/README.md#10-deep-dive-4-hybrid-search-and-reranking)). Storing sparse vectors is essentially an inverted index.

### Benchmarking

```
A recall@10 versus QPS curve for each index and parameter set
(as in ANN-Benchmarks), for example:

  HNSW ef=64:   recall 0.93, 15,000 QPS per node
  HNSW ef=128:  recall 0.97,  9,000 QPS
  HNSW ef=256:  recall 0.99,  5,000 QPS

Choose the smallest ef at which recall ≥ the target
```

| Practice | Why |
|:---------|:----|
| Measure on **your own data and queries** | Distributions strongly affect the result |
| Include filters in the benchmark | Filtered search behaves differently |
| **Monitoring recall in production** | Run exact search on a small sample of queries and compare — index degradation becomes visible |

### Operations

| Topic | Solution |
|:------|:---------|
| Changing the embedding model | A new collection alongside, dual writes, switching after validation |
| Rebuilding the index when parameters change | In the background, segment by segment |
| Backups | Segments in object storage + the log |
| Cost | Quantization, DiskANN, tiered storage |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Exact search over a billion | An impossible load | ANN indexes |
| 3 TB of RAM | Expensive | int8, PQ, DiskANN |
| PQ lowers recall | Worse quality | Refinement with full vectors |
| Post-filtering with a selective filter | Empty results | A selectivity-based planner, partitions by tenant |
| New vectors aren't found | Stale results | A growing segment searched by brute force |
| Frequent deletes in HNSW | A degraded graph | Deletion bitmaps and compaction |
| A slow shard | Tail latency for the whole query | Replicas, hedging |
| A large tenant | Skewed shards | Its own shards |
| Index degradation | A recall drop goes unnoticed | Monitoring recall on a sample |
| A query node fails | Some shards are unavailable | Replicas, loading segments from object storage |

---

## 16. What Changes at 10x Scale

> 🎤 "10 billion vectors?"

| Change | Why |
|:-------|:----|
| **SSD-based indexes by default** (DiskANN-like) | 30 TB of RAM is unaffordable |
| **GPU search** (FAISS, CAGRA) for batch and high-load scenarios | Throughput |
| **Semantic routing** across shards | Less fan-out |
| **Binary quantization** for the first stage | Even less memory, with refinement afterwards |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Vector search, ANN | [15-search-basics](../../../01_Fundamentals/15_Search%20basics/README.md#11-vector-search) | The basis |
| The vector index in RAG | [Tier 2 · 4E · 03](../03_Design%20a%20RAG%20Pipeline/README.md) | The main consumer |
| LSM, segments, compaction | [Tier 2 · 4C · 04](../../C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md) | The write path |
| Object storage | [Tier 2 · 4C · 01](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | Segments and indexes |
| Sharding | [06-partitioning](../../../01_Fundamentals/06_Partitioning/README.md) | Distributing vectors |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **ANN** | Approximate nearest-neighbor search |
| **Recall@k** | The share of the true k nearest among those found |
| **HNSW** | A multi-layer proximity graph |
| **M, ef_construction, ef** | HNSW's parameters |
| **IVF** | k-means clusters, scanning the nearest ones |
| **nlist, nprobe** | The number of clusters and the number scanned |
| **PQ** | Compressing subvectors into codebook indices |
| **ADC** | Distance via a lookup table, without decompression |
| **Refinement** | Recomputing candidates with full vectors |
| **DiskANN** | A graph on SSD with navigation by PQ codes |
| **Filter selectivity** | The share of data matching the filter |
| **Growing and sealed segments** | Fresh writes without an index, and immutable ones with an index |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Why a dedicated vector DB if there's pgvector?</b></summary>

For millions of vectors and moderate load, pgvector (HNSW and IVF in PostgreSQL) is an excellent choice: transactions, familiar filters, one database. A dedicated vector DB is needed at hundreds of millions to billions of vectors, under heavy search load, with complex filtering at scale, and when SSD-based indexes are required.
</details>

<details>
<summary><b>How do you search on GPUs?</b></summary>

Libraries like FAISS and NVIDIA cuVS (CAGRA — a graph index for GPUs) give very high throughput for batched queries. Good for offline jobs (building indexes, dedup) and services with enormous QPS; for single low-latency queries, CPUs are often more economical.
</details>

<details>
<summary><b>How does multi-vector search (e.g. ColBERT) work?</b></summary>

A document is represented not by one vector but by a vector per token; relevance is the sum of the maximum similarities of the query's tokens to the document's tokens. It's more accurate, but uses dozens of times more vectors; it's used as a reranking stage or with special compressed indexes.
</details>

<details>
<summary><b>How do you choose between HNSW and IVF-PQ?</b></summary>

HNSW — if the data fits in RAM (with int8) and you need minimal latency at high recall. IVF-PQ — if memory cost matters and refinement is acceptable; it handles bulk loading better (train the clusters and distribute). DiskANN — billions of vectors on one machine with an SSD.
</details>

<details>
<summary><b>How do you delete all of a tenant's vectors on a GDPR request?</b></summary>

A delete by filter → deletion bitmaps immediately (the data stops being returned) → compaction removes it physically; if the tenant lives in separate segments or shards, they're deleted whole. Backups — per their retention periods, or crypto-shredding.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Assuming ANN is exact | Missing relevant results | Measure recall, tune ef/nprobe |
| Keeping float32 in RAM at a billion | Terabytes of memory | Quantization, SSD |
| PQ without refinement | Low recall | Refinement with full vectors |
| Post-filtering for multi-tenancy | Empty results for small tenants | A planner, partitions by tenant |
| Building the index synchronously on insert | Slow writes | A growing segment + background builds |
| Physically deleting from HNSW right away | A damaged graph | Bitmaps + compaction |
| Not normalizing vectors for cosine | Wrong distances or extra computation | Normalizing at insert time |
| Benchmarking on someone else's data without filters | Surprises in production | Your own data and filters |
| No recall monitoring | Degradation goes unnoticed | Sampled exact search |
| Changing the embedding model in place | Incompatible vectors | A new collection, dual writes |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> A billion vectors × 768 × float32 = 3 TB, and exact search costs ~1.5 TFLOP per query, so it's ANN with a recall / latency / memory trade-off. HNSW is a multi-layer graph: a greedy descent from the top and a beam search of width ef on the bottom layer; M and ef_construction are set at build time, ef per query; everything in RAM (int8 brings it down to ~0.8 TB). IVF-PQ: k-means into nlist clusters, scanning the nprobe nearest, PQ compressing a vector to 96 bytes (96 subvectors × 1 byte), distance via lookup tables (ADC), refining the top 200 with full vectors from SSD. DiskANN — PQ codes in RAM, the graph and vectors on SSD. Filters: a bitmap during traversal, a selectivity-based planner (very selective filters — exact brute force over the matches), partitioning by tenant; post-filtering is dangerous. The write path is LSM-like: a log → a growing segment (brute force, freshness within seconds) → sealing → background index building → object storage → query nodes; deletes are bitmaps, then compaction; consistency levels range from strong to eventual. Sharding by ID hash, scatter-gather top-k, replicas and hedging, multi-tenancy with packing and limits. Hybrid search with sparse vectors and RRF; recall/QPS curves on your own data; monitoring recall with sampled exact search.

### Self-check

- [ ] I can compute the memory for a billion vectors in different formats
- [ ] I can explain recall@k and why ANN is needed
- [ ] I can explain search and insertion in HNSW and its parameters
- [ ] I can explain IVF, PQ and ADC with numbers
- [ ] I can explain refinement and DiskANN
- [ ] I can compare pre-filtering, post-filtering and filtering during traversal
- [ ] I can design a write path with freshness within seconds
- [ ] I can explain deletes and compaction
- [ ] I can describe sharding and scatter-gather
- [ ] I can tune an index from a recall/QPS curve and monitor recall

### Further reading

- Malkov, Yashunin, *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs* (2016)
- Jégou, Douze, Schmid, *Product Quantization for Nearest Neighbor Search* (TPAMI 2011)
- Subramanya et al., *DiskANN: Fast Accurate Billion-point Nearest Neighbor Search on a Single Node* (NeurIPS 2019)
- Wang et al., *Milvus: A Purpose-Built Vector Data Management System* (SIGMOD 2021)
- Johnson, Douze, Jégou, *Billion-scale similarity search with GPUs* (2017) — FAISS
- ANN-Benchmarks — comparing indexes
