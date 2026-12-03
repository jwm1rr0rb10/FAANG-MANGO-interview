**English** | [Русский](README.ru.md)

# Tier 3 · 02. A Columnar Analytics Database (Like BigQuery)

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5–6 h
> **Key aspects:** why columns for analytics, the storage format (row groups, encoding, compression, nested data, statistics), separating storage from compute, slots and the serverless model, partitioning, clustering and data pruning, vectorized execution and operating on compressed data, distributed execution (stages, shuffle, joins, aggregations, skew), a cost-based optimizer, loading and streaming inserts, UPDATE/DELETE on top of immutable files, multi-tenancy, query cost, caches and materialized views
> **Builds on:** [Fundamentals · 14 Storage](../../01_Fundamentals/14_Storage%20types/README.md#13-object-storage-for-analytics), [Tier 2 · 4F · 02 Batch](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md#9-deep-dive-3-shuffle), [Tier 2 · 4F · 05 Clickstream](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md#9-deep-dive-3-the-olap-store), [Tier 2 · 4C · 01 Object Storage](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md), [Tier 2 · 4G · 08 Multi-tenant](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md)

---

## 🗺️ How to Read This Walkthrough

The walkthrough is structured as an interview, but every step comes with explanations: **why** a decision is made, **how** the mechanism works, and **what happens** if you do it differently. The "📘 Explanation" blocks are theory delivered right where the problem needs it.

| Icon | Meaning |
|:----:|:--------|
| 🎤 | The interviewer speaking |
| 🗣️ | What I (the candidate) say out loud |
| ✏️ | What I draw on the board |
| ⏱️ | How much time to spend on the step |
| 📘 | A detailed explanation of a concept |

**TIP** blocks are good techniques, **WARNING** blocks are traps, **IMPORTANT** blocks are Senior+ signals.

> [!NOTE]
> This draws on public material: the Dremel papers (2010) and "Dremel: A Decade of Interactive SQL Analysis at Web Scale" (2020), BigQuery documentation, Snowflake (SIGMOD 2016), C-Store, MonetDB/X100, Parquet and ORC. The numbers are orders of magnitude for an interview.

---

## 📑 Contents

0. [What This Problem Teaches](#0-what-this-problem-teaches)
1. [Problem Statement](#1-problem-statement)
2. [Clarifying Questions and Requirements](#2-clarifying-questions-and-requirements)
3. [Capacity Estimates](#3-capacity-estimates)
4. [Interfaces](#4-interfaces)
5. [Data and Metadata](#5-data-and-metadata)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: The Columnar Storage Format](#7-deep-dive-1-the-columnar-storage-format)
8. [Deep Dive 2: Separating Storage from Compute](#8-deep-dive-2-separating-storage-from-compute)
9. [Deep Dive 3: Partitioning, Clustering and Pruning](#9-deep-dive-3-partitioning-clustering-and-pruning)
10. [Deep Dive 4: Vectorized Execution](#10-deep-dive-4-vectorized-execution)
11. [Deep Dive 5: Distributed Query Execution](#11-deep-dive-5-distributed-query-execution)
12. [Deep Dive 6: The Optimizer](#12-deep-dive-6-the-optimizer)
13. [Deep Dive 7: Loading, Streaming Inserts and Changes](#13-deep-dive-7-loading-streaming-inserts-and-changes)
14. [Deep Dive 8: Multi-Tenancy, Cost and Caches](#14-deep-dive-8-multi-tenancy-cost-and-caches)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

A transactional database (Postgres, MySQL) answers "show me order #123" — it reads **one whole row**. An analytical database answers "what was revenue by country last quarter" — it reads **billions of rows but only 2–3 columns** out of a hundred. That is a different workload, and it needs a different architecture.

The problem teaches four things:
- **Do not read what you do not need.** Columnar storage reads only the needed columns, compression reduces the bytes, partitions and statistics let you skip whole files. A good analytical database wins not by reading fast but by **not reading**.
- **Process what you did read efficiently.** Vectorized execution processes batches of values from one column, exploiting CPU caches and SIMD.
- **Scale compute separately from data.** Data lives in cheap object storage, compute is rented for the duration of a query.
- **Share resources across thousands of users** and account for cost fairly.

| What is being tested | Where it shows up in the problem |
|:---------------------|:---------------------------------|
| Understanding OLTP vs OLAP workloads | Rows vs columns |
| Formats and encoding | Row groups, dictionaries, RLE, statistics |
| Cloud system architecture | Separating storage from compute |
| Query execution | Vectorization, stages, shuffle, joins |
| Optimization | Pruning, join order, statistics |
| Changing immutable data | Delete vectors, compaction |
| Multi-tenancy and cost | Slots, quotas, paying per byte |

> [!TIP]
> A good opening: "The main principle is **read as few bytes as possible**: only the needed columns, compressed, only from the needed partitions and blocks. The second is **storage separate from compute**: data in object storage, thousands of stateless workers picking up tasks for the duration of a query. The third is **vectorized execution** on batches of values."

---

## 1. Problem Statement

> 🎤 "Design a cloud data warehouse like BigQuery: users load petabyte-scale tables and run SQL queries in seconds. No servers to manage."

**Scenarios:**

```
An analyst: SELECT country, SUM(revenue) FROM events WHERE date >= '2026-11-25' GROUP BY country
  → a 100 TB table, answered in 1–3 seconds
A data engineer loads 5 TB of Parquet files from object storage overnight
A service streams 1M events per second → they are visible to queries within seconds
A heavy JOIN of two 50 TB tables → minutes, without disturbing other teams' dashboards
GDPR: delete every row for user 42 from a 1 PB table
The same dashboard refreshes 1,000 times an hour → answered from cache
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 5 min |
| Interfaces and data | 3 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Data volume? | Thousands of customers, the largest tables are petabytes | Object storage, pruning |
| Query types? | Scans with filters, aggregations, joins; ad hoc and dashboards | Columns, vectorization, distributed execution |
| Latency? | Seconds for interactive, minutes for heavy queries | Not OLTP latencies |
| Transactions? | Batch loading and DML, no high-frequency row-level transactions | Immutable files + metadata |
| Streaming inserts? | Yes, freshness — seconds | A write buffer |
| Server management? | None, serverless | A compute pool shared by customers |
| Pricing model? | Per bytes scanned or per reserved slots | Per-query resource accounting |
| Format? | SQL, nested and repeated fields (JSON-like) | Encoding nested data |

### Functional requirements

1. DDL: tables, schemas, partitioning, clustering.
2. Loading: batch from files, streaming inserts.
3. SQL queries: filters, aggregations, joins, window functions, nested fields.
4. DML: INSERT, UPDATE, DELETE, MERGE.
5. A result cache, materialized views.
6. Access control, quotas, billing.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Interactive latency | Seconds at TB scale | Analysts work iteratively |
| Scale | Petabytes per table, thousands of concurrent queries | Large customers |
| Elasticity | Thousands of workers for one query within seconds | Serverless |
| Durability | Like object storage (11 nines) | Customer data |
| Isolation | One customer's heavy query does not take others down | A shared pool |
| Cost | Predictable, proportional to the work | Customer trust |

---

## 3. Capacity Estimates

⏱️ 5 min

```
Example table:     events, 1 trillion rows × 100 columns ≈ 100 TB (uncompressed)
                   ~1 TB per column on average

Query:             SELECT country, SUM(revenue) ... WHERE date within 7 days
                   needs 3 columns: date, country, revenue

Row storage:       read everything → 100 TB
Columnar:          3 columns → 3 TB
+ compression ×8:  ~375 GB
+ date partitions (7 of 365 days): ~7 GB

Throughput (example): 2,000 slots × ~200 MB/s = ~400 GB/s
  row storage:     100 TB / 400 GB/s ≈ 250 s
  columns + compression: 375 GB / 400 GB/s ≈ 1 s
  + partitions:    7 GB — scanning takes ~20 ms, the time goes to planning and startup

Cost (when paying per byte, on the order of ~$5–7 per TB at public clouds):
  no pruning:      100 TB → ~$600 per query
  with pruning:    7 GB → a few cents
  → table and query design is the user's money

Streaming inserts: 1M rows/s × 200 bytes = 200 MB/s for one table
                   → ~17 TB per day

Metadata:          a 1 PB table in ~256 MB files → ~4M files
                   statistics for every block of every column → hundreds of millions of entries
                   → metadata itself becomes "big data"
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| 3 of 100 columns are needed | Columnar storage |
| Compression gives ×5–10 | Per-column encoding, operating on compressed data |
| Partitions prune ~98% | Partitioning and block statistics |
| 400 GB/s per query | Thousands of workers, a shared pool |
| Query price = bytes | Pruning and caches directly save money |
| Millions of files | Scalable metadata |

---

## 4. Interfaces

⏱️ 2 min

```sql
CREATE TABLE analytics.events (
  event_time TIMESTAMP, user_id INT64, country STRING, revenue NUMERIC,
  device STRUCT<os STRING, model STRING>, items ARRAY<STRUCT<sku STRING, qty INT64>>
)
PARTITION BY DATE(event_time)
CLUSTER BY country, user_id;
```

```
POST /jobs        { query | load | extract | copy } → job_id
GET  /jobs/{id}   → status, statistics (bytes, slots, stages)
GET  /jobs/{id}/results?pageToken=...
POST /tables/{t}:insertAll | Storage Write API (a stream with acks, exactly-once via offsets)
Storage Read API  → parallel column reads by external engines (Spark and others)
```

| Interface | Properties |
|:----------|:-----------|
| Query | An asynchronous job, execution statistics for the user |
| Load | Batch, atomic: all files become visible at once or none do |
| Streaming write | Acks, stream offsets for idempotency |
| Storage read | Columnar batches (Arrow) directly, without the SQL engine |

---

## 5. Data and Metadata

⏱️ 3 min

| Data | Where | Why |
|:-----|:------|:----|
| Columnar table files | Distributed FS / [object storage](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | Cheap, durable, scalable |
| Streaming write buffer (row-oriented) | Replicated storage with a log | Fast small writes |
| Table metadata: schema, file list, versions | A transactional distributed store (like Spanner) | Atomic commits, snapshots |
| File and block statistics (min/max, null count, distinct values) | Metadata, itself columnar for large tables | Pruning without opening files |
| Intermediate shuffle data | A separate in-memory / on-disk tier | Exchange between stages |
| Result cache | Temporary storage | Repeated queries |
| Job log, billing | Internal tables | Accounting and audit |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    U["👤 SQL client,<br/>BI, notebooks"] --> API["API and<br/>job management"]
    API --> PLAN["🧠 Parser and<br/>optimizer"]
    PLAN --> META["📇 Metadata:<br/>schemas, files,<br/>statistics, snapshots"]
    PLAN --> SCHED["⏱️ Slot<br/>scheduler"]
    SCHED --> W1["⚙️ Stage 1<br/>workers"]
    SCHED --> W2["⚙️ Stage 2<br/>workers"]
    W1 --> SH["🔀 In-memory<br/>shuffle tier"]
    SH --> W2
    W1 --> ST["🗄️ Columnar<br/>storage"]
    W2 --> RES["Result<br/>and cache"]
    ING["📥 Loading and<br/>streaming writes"] --> BUF["Write buffer"]
    BUF -->|"background<br/>conversion"| ST
    ING --> META
    W1 -.->|"read fresh<br/>rows"| BUF
```

🗣️ "The key decisions:
- **storage separate from compute**: columnar files in distributed storage, workers stateless and shared by every customer;
- **metadata** is a separate transactional service: the schema, which files make up the current table version, statistics for pruning;
- the **optimizer** uses metadata to prune partitions and files before anything runs;
- a query is a **graph of stages**, and data flows between stages through a **shuffle tier**, not through workers' local disks;
- the **slot scheduler** divides compute among queries and customers;
- **streaming writes** go into a row-oriented buffer, background jobs move them into columnar files, and queries read both."

---

## 7. Deep Dive 1: The Columnar Storage Format

> 🎤 "What does a table file physically look like?"

### Rows vs columns

```
Row-oriented:      [t1, u1, PL, 10.0, ...][t2, u2, DE, 5.0, ...][t3, u3, PL, 7.5, ...]
Column-oriented:   date:    [t1, t2, t3, ...]
                   country: [PL, DE, PL, ...]
                   revenue: [10.0, 5.0, 7.5, ...]
```

| Property | Row-oriented | Column-oriented |
|:---------|:-------------|:----------------|
| Read one whole row | One read | A read from every column |
| Read 3 of 100 columns across all rows | Read everything | Read 3% |
| Compression | Heterogeneous values side by side — worse | Homogeneous values side by side — several times better |
| Insert one row | Cheap | Expensive (touches every column) |

### File structure (like Parquet / ORC / Capacitor)

```
File (~256 MB – 1 GB)
 ├─ Row group 1 (e.g. 1M rows)
 │   ├─ Column date:    pages (encoded, compressed) + min/max statistics
 │   ├─ Column country: dictionary + pages of indices + statistics
 │   └─ ...
 ├─ Row group 2
 └─ Footer: schema, column offsets, per-group statistics
```

- A **row group** is a chunk of rows within which columns are stored separately. It allows skipping chunks and reading in parallel.
- The **footer** is read first: from it you know which parts of the file are needed at all.

### Encoding

| Encoding | When | Example |
|:---------|:-----|:--------|
| **Dictionary** | Few distinct values | country: "PL"=0, "DE"=1 → store small numbers |
| **RLE** (run-length) | Consecutive repeats (especially after sorting) | PL ×10,000 → (PL, 10,000) |
| **Bit packing** | Small integers | Dictionary indices 0–200 → 8 bits instead of 64 |
| **Delta** | Monotonic values | Timestamps: differences instead of full values |
| **General compression** on top | Everything | LZ4/Zstd/Snappy |

📘 **Why encoding matters more than general compression.** A general compressor (Zstd) does not know these are numbers or that they are ordered. Encoding that understands the type and distribution compresses better and, crucially, lets you **compute directly on the encoded data**: the filter `country = 'PL'` becomes a comparison of small integers against a dictionary code, and for an RLE run one check covers thousands of rows.

### Nested and repeated fields

Dremel showed how to store nested records (`items ARRAY<STRUCT<sku, qty>>`) by column: each leaf field (`items.sku`, `items.qty`) is a separate column, and **repetition and definition levels** — small numbers next to each value — let you reconstruct which record and which array element it belongs to and where NULLs were. Parquet uses the same technique.

### Statistics

For each row group and page — min/max, null count, sometimes a Bloom filter and a distinct-value estimate. The query `WHERE revenue > 1000` skips groups where max(revenue) ≤ 1000 **without reading them** (zone maps).

---

## 8. Deep Dive 2: Separating Storage from Compute

> 🎤 "Why not keep the data on the disks of the same machines that compute, as classic MPP systems do?"

| Approach | Pros | Cons |
|:---------|:-----|:-----|
| **Classic MPP** (data sharded across node disks) | Read locality | Scaling compute = redistributing data, idle nodes are still paid for, a node failure affects data |
| **Separate storage** (object storage + stateless workers) | Compute scales in seconds, storage is cheap and nearly infinite, a shared worker pool for every customer | Reads go over the network, which needs a very fast network and caches |

🗣️ "Separation became possible thanks to data centre networks with enormous bisection bandwidth: reading from remote storage is almost as fast as a local disk if you read in parallel from thousands of machines. Public history: Google's Dremel on top of Colossus and the Jupiter network, Snowflake on top of S3."

### Slots

A **slot** is a unit of compute (roughly a CPU thread with memory). A query gets as many slots as its stages need and its quota allows — from dozens to thousands. Workers do not belong to customers: after a stage of one query they pick up a task from another.

### Caches to hide the network

| Cache | What | Why |
|:------|:-----|:----|
| Workers' local SSD | Hot columns and row groups | Repeated scans of the same tables |
| Metadata and footer cache | Schemas, offsets, statistics | Planning without extra reads |
| Result cache | Finished answers | Repeated queries |

> [!IMPORTANT]
> Senior+ signal: separating storage from compute makes the network the main resource, and **shuffle** its main consumer. That is why shuffle is moved into a separate tier (see §11) rather than written to workers' local disks: workers stay stateless, and their failure does not lose intermediate data.

---

## 9. Deep Dive 3: Partitioning, Clustering and Pruning

> 🎤 "How do you avoid reading years of data when you need the last day?"

### Three levels of pruning

| Level | How | What it prunes |
|:------|:----|:---------------|
| **Partitions** | The table is split by a column value (usually date). A filter on it skips whole partitions using metadata | ~98% for a one-week query over a year |
| **Clustering** | Within a partition, data is sorted by several columns (country, user_id) | Files and row groups with narrow min/max ranges |
| **Block statistics** | min/max, Bloom filters per group and page | Inside files |

📘 **Why clustering when you have partitions.** You cannot partition by `user_id`: millions of values → millions of tiny partitions. Clustering sorts data within a partition, so each file has a narrow `user_id` range and `WHERE user_id = 42` opens a few files instead of thousands. Sorting by several columns at once (z-order, Hilbert curves) preserves locality for filters on any of them.

### Maintaining clustering

New data arrives unsorted, and clustering degrades over time. Background **automatic reclustering** rewrites files — this costs resources, so it runs in the background and is not billed to the user as a query.

### Metadata as big data

For a petabyte table there are millions of files and hundreds of millions of statistics entries. Keeping them as a list and scanning it on every query is slow. The solution (publicly described for BigQuery as "Big Metadata"): metadata is itself stored **in columnar form** and pruned with the same mechanisms — by partitions and ranges.

> [!WARNING]
> Over-partitioning is a trap: hourly partitions over 10 years = 87,600 partitions of small files. Each one is overhead for metadata and opening files. The rule: a partition should hold at least hundreds of megabytes to gigabytes of data.

---

## 10. Deep Dive 4: Vectorized Execution

> 🎤 "The data has been read. How do you process it quickly?"

### The row-at-a-time model and its problem

The classic Volcano model: each operator calls `next()` on its child and gets **one row**. For a billion rows that is billions of virtual calls, branches and cache misses. The CPU spends more time interpreting the plan than doing useful work.

### Vectorization

Operators exchange **batches** (vectors) of values from one column — for example, 1,024–4,096 values:

```
filter(country_codes[0..4095] == code_PL) → a bitmask
sum(revenue[0..4095] where mask)
```

| Gain | Why |
|:-----|:----|
| Few calls | One call per thousands of values |
| CPU cache | A batch of one column fits entirely in L1/L2 |
| SIMD | One instruction processes 8–16 values |
| No branches | Masks instead of ifs |

The alternative is **code generation** (compiling the query into machine code, as in HyPer/Spark Tungsten). Modern systems often combine them: vectorized kernels + code generation for expressions.

### Operating on compressed data and late materialization

- A filter on a dictionary-encoded column compares codes, not strings; on an RLE run, once per run.
- **Late materialization**: first evaluate filters on the needed columns and get a list of matching positions, and only then read the other columns — **only at those positions**. If the filter kept 1% of rows, the other columns are read 100 times less.

### Aggregation

`GROUP BY country` is a hash table keyed by the group. With few distinct keys, the table fits in the CPU cache — very fast. With many, it is a partial aggregation on the worker, then a shuffle by key and a final aggregation (§11).

---

## 11. Deep Dive 5: Distributed Query Execution

> 🎤 "A query over 100 TB on thousands of workers. How does it run?"

### Stages

The optimizer turns a query into a **graph of stages** (as in [batch processing](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md#8-deep-dive-2-the-dag-stages-and-scheduling)). Example for `SELECT country, SUM(revenue) ... GROUP BY country`:

```mermaid
flowchart LR
    subgraph S1["Stage 1: scan and partial aggregation"]
        A1["Worker: files 1–100"]
        A2["Worker: files 101–200"]
        A3["Worker: ..."]
    end
    subgraph S2["Stage 2: final aggregation"]
        B1["Worker: keys hash 0"]
        B2["Worker: keys hash 1"]
    end
    A1 -->|"shuffle by country"| B1
    A1 --> B2
    A2 --> B1
    A2 --> B2
    A3 --> B1
    A3 --> B2
    B1 --> R["Result"]
    B2 --> R
```

- Stage 1: each worker reads its files, filters, partially aggregates (`PL → 1,230,000`), and sends small partial sums.
- Stage 2: each worker owns a share of the keys and adds up the partial sums.

### The shuffle tier

📘 **Why shuffle is separate.** In MapReduce, intermediate data is written to local disks and read by the next stage. If a worker fails, the data must be recomputed, and a worker cannot leave until its data has been fetched. In Dremel/BigQuery, shuffle is a **separate distributed in-memory tier** (spilling to disk): the producing stage writes into it, the consuming stage reads from it. Benefits: workers are stateless, stages can be restarted and replanned, and one stage's intermediate data can be read by as many workers as needed.

### Joins

| Strategy | When | How |
|:---------|:-----|:----|
| **Broadcast** | One table is small (≤ hundreds of MB) | Send the small one to every worker of the big one, join locally, no shuffle of the big table |
| **Hash shuffle** | Both are large | Both are redistributed by a hash of the join key, each worker joins its part |
| **Partition / cluster-aligned join** | Tables are split the same way by the key | No shuffle — matching parts are joined directly |

### Data skew

If 30% of rows have `country = 'US'`, the worker with that key becomes the bottleneck ([skew](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md#10-deep-dive-4-joins-and-data-skew)). Defences:
- partial aggregation before the shuffle (for aggregations the problem almost disappears);
- for joins — detect hot keys and split them (a hot key is spread over several workers, and the other side is broadcast for it);
- **dynamic replanning**: after a stage the real sizes are known, and the plan for later stages is adjusted (worker counts, join strategy).

### Failures

Stage tasks are idempotent (reading immutable files, writing to shuffle with an attempt ID). Slow or failed tasks are restarted on another worker, and slow ones are duplicated speculatively — as [in batch processing](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md#11-deep-dive-5-fault-tolerance).

---

## 12. Deep Dive 6: The Optimizer

> 🎤 "How is the plan chosen?"

| Optimization | What it does |
|:-------------|:-------------|
| **Column pruning** | Read only the columns the query needs (`SELECT *` is the enemy) |
| **Filter pushdown** | Filters move down to the scan and turn into partition and block pruning |
| **Partition pruning** | From metadata, before execution |
| **Join order** | Joins that shrink the data most come first |
| **Join strategy** | Broadcast vs shuffle based on size estimates |
| **Aggregation pushdown** | Partial aggregation before the join where possible |
| **Dynamic pruning** | A filter on a small table becomes a filter on the big table's keys at runtime (e.g. dates from a calendar table) |

### Statistics and their limits

A cost-based optimizer relies on estimates: row counts, distinct values, distributions. In a data warehouse statistics can be inaccurate (fresh streamed data, complex expressions). So **adaptivity** matters: the plan is refined using real sizes after each stage.

> [!TIP]
> In an interview it helps to show the query plan to the user: how many bytes each stage read, how much was pruned, where the skew is. It is both a debugging tool and a way to teach users to write cheap queries.

---

## 13. Deep Dive 7: Loading, Streaming Inserts and Changes

> 🎤 "Files are immutable. How do streaming inserts and UPDATE work, then?"

### Batch loading

1. Workers read the input files (CSV, JSON, Parquet), convert them to the internal columnar format, and write new files.
2. **An atomic commit** in the metadata: the new table version = old files + new ones. Until the commit, the new files are invisible.
3. Retrying a load with the same job ID does not duplicate data.

### Streaming inserts

Writing one row at a time into columnar files is bad: millions of tiny files. So:

```
Rows → write buffer (row-oriented, replicated, with a log) → visible to queries immediately
     → background conversion: accumulated rows are moved into columnar files, committed in metadata
     → rows are removed from the buffer
A query reads: the columnar files + the not-yet-converted tail of the buffer
```

Idempotency comes from a stream with **offsets**: the client writes rows with sequence numbers, and a retry at the same offset does not create a duplicate (as in [stream processing](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md)).

### UPDATE and DELETE

| Approach | How | Best when |
|:---------|:----|:----------|
| **Copy-on-write** | Affected files are rewritten in full without the deleted rows, a new version is committed | Rare large changes, fast reads |
| **Merge-on-read** | **Delete vectors** (which positions in which file are deleted) and new row versions are written; reads take them into account | Frequent small changes |
| **Background compaction** | Periodically the vectors are applied and files rewritten | So reads do not slow down |

**A GDPR deletion of user 42 from a 1 PB table:** thanks to clustering by `user_id`, few files are affected; the deletion is recorded as vectors and later physically applied by compaction. Important: old file versions (time travel) must also be purged once the retention period ends — otherwise the data is only "deleted" logically.

### Snapshots and time travel

Metadata keeps table versions: each is a list of files and delete vectors. A query reads **one snapshot** — a consistent state, even while a load runs in parallel. Old snapshots are available for a limited time (time travel, recovery after a mistaken DELETE). The next problem, on the lakehouse, covers this mechanism in detail.

---

## 14. Deep Dive 8: Multi-Tenancy, Cost and Caches

### Fair slot allocation

| Mechanism | What it gives |
|:----------|:--------------|
| **On demand** | A shared pool, a query gets slots up to the project's limit; billed per byte |
| **Reservations** | The customer buys N slots — guaranteed capacity, billed for slots rather than bytes |
| **Fair sharing** | Within a reservation, slots are split evenly between projects and queries ([fair share](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md)); idle slots are lent to others |
| **Priorities** | Interactive queries ahead of batch ones |
| **Quotas and limits** | Maximum bytes per query and per day, concurrent queries |

A heavy query does not get the whole cluster: its stages run slower when slots are scarce, but they do not disturb everyone else.

### Query cost and protecting the user

- Before execution — a **byte estimate** (dry run) from metadata: "this query will read 3.2 TB".
- A "do not run if more than X bytes" limit.
- Requiring a partition filter on large tables (without one, the query is rejected).

### Caches and acceleration

| Mechanism | How it works |
|:----------|:-------------|
| **Result cache** | Same query text + same table versions → a ready result, free. Any write to the table invalidates it |
| **Materialized views** | Precomputed aggregates, updated incrementally; the optimizer rewrites matching queries to use them automatically |
| **BI accelerator** | Hot tables in memory for dashboards with millisecond latency |
| **Approximate functions** | `APPROX_COUNT_DISTINCT` (HyperLogLog), quantiles via sketches — many times cheaper than exact |

> [!IMPORTANT]
> Senior+ signal: in a serverless model **optimization = saving the customer's money**. Pruning, clustering, caches and materialized views do not just speed queries up, they shrink the bill. A good system shows users what a query cost and how to make it cheaper.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we defend |
|:---------|:-------------|:--------------|
| `SELECT *` on a large table | Every column is read, a big bill | Column pruning, byte estimates, limits |
| No partition filter | Full table scan | Mandatory filter, warnings |
| Partitions too small | Metadata overhead | Rules, recommendations |
| Millions of small files from streams | Slow planning and reads | A write buffer + compaction |
| Key skew | One task holds up the stage | Partial aggregation, key splitting, replanning |
| Wrong size estimate | A poor join strategy | Adaptive execution |
| Worker failure | A task is lost | Stateless workers, restarts, shuffle outside workers |
| A heavy query takes everything | Dashboards slow down | Fair sharing, reservations |
| A GDPR deletion is only logical | Data remains in old versions | Physical compaction, time travel retention |
| A partial load is visible | Inconsistent results | Atomic commit in metadata |
| A retried streaming write | Duplicates | Offsets, idempotency |

---

## 16. What Changes at 10x Scale

> 🎤 "10 PB tables and 10× more queries?"

| Change | Why |
|:-------|:----|
| Hierarchical columnar metadata with its own pruning | Billions of statistics entries |
| More SSD caches and smarter placement of tasks near the cache | The network |
| Broader materialized views and automatic recommendations | Recurring heavy queries |
| Tiered storage (hot and cold data) | Cost |
| Open formats (Iceberg/Parquet) for external engines | The ecosystem, no lock-in |
| More approximate computation and sampling | Interactivity on huge volumes |

---

## 17. Key Concepts and New Terms

### What is applied

| Concept | Where it is covered | How it is applied here |
|:--------|:--------------------|:-----------------------|
| Object storage | [Fundamentals · 14](../../01_Fundamentals/14_Storage%20types/README.md), [Tier 2 · 4C · 01](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | Storing files |
| DAG, shuffle, skew, fault tolerance | [Tier 2 · 4F · 02](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md) | Query execution |
| OLAP stores | [Tier 2 · 4F · 05](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md) | Comparison with real-time OLAP |
| Stream processing, idempotency | [Tier 2 · 4F · 01](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) | Streaming inserts |
| Multi-tenancy, fair queues | [Tier 2 · 4G · 08](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md) | Slots |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **OLAP** | An analytical workload: many rows, few columns |
| **Columnar storage** | Values of one column are stored together |
| **Row group** | A chunk of rows within a file |
| **Dictionary encoding, RLE, bit packing** | Column encodings |
| **Repetition and definition levels** | Storing nested data by column |
| **Zone maps** | Per-block min/max for pruning |
| **Partitioning** | Splitting a table by a column value |
| **Clustering** | Sorting within partitions for pruning |
| **Slot** | A unit of compute |
| **Vectorized execution** | Processing batches of values |
| **Late materialization** | Reading the remaining columns only for filtered positions |
| **Shuffle tier** | Separate storage for intermediate data |
| **Broadcast join / hash join** | Join strategies |
| **Delete vectors** | Marks of deleted rows on top of immutable files |
| **Dry run** | Estimating bytes before execution |
| **Materialized view** | A precomputed result used automatically |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How is BigQuery different from ClickHouse or Druid?</b></summary>

ClickHouse, Druid and Pinot more often work with data on nodes' local disks and are optimized for millisecond dashboard queries at high query rates ([4F · 05](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md)). BigQuery and Snowflake are serverless, with separate storage, elastic for heavy ad hoc queries and joins of large tables. The boundary is blurring: both families have caches, object storage and accelerators.
</details>

<details>
<summary><b>How do you ensure a query sees consistent data while a load is running?</b></summary>

At the start, the query pins a metadata snapshot (a table version — a list of files and delete vectors) and reads only that. A load commits a new version atomically. This is snapshot isolation without locks.
</details>

<details>
<summary><b>How do you implement COUNT(DISTINCT user_id) over a trillion rows?</b></summary>

Exactly — via a shuffle by user_id and counting uniques in each part (expensive in memory and network). Approximately — HyperLogLog: each worker builds a sketch of a few KB, sketches are merged, error ~1%. For dashboards approximate is almost always enough.
</details>

<details>
<summary><b>How do you implement row- and column-level security?</b></summary>

Access policies in metadata: masking and denying columns, row filters based on user attributes. The optimizer adds policy filters to the plan before execution, and they are pushed into the scan like user filters.
</details>

<details>
<summary><b>Can you query data that lives in external files?</b></summary>

Yes: external tables over Parquet/ORC/Iceberg in object storage. Pruning works from the format's metadata (footers, statistics, Iceberg manifests). This is the bridge to the lakehouse architecture — the next problem.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it is bad | ✅ How to do it right |
|:----------|:--------------|:---------------------|
| Row storage for analytics | Read 100% instead of 3% | Columns |
| General compression only | You cannot compute on compressed data | Type-aware encoding |
| Data on compute nodes' disks | No elasticity | Separate storage |
| Row-at-a-time processing | Interpretation overhead | Vectorization |
| Shuffle on workers' local disks | A failure loses data, workers are not stateless | A separate shuffle tier |
| Partitions on high cardinality | Millions of tiny partitions | Clustering |
| Streaming straight into columnar files | Small files | A write buffer + conversion |
| UPDATE rewrites the whole table | Expensive | Delete vectors, affected files only |
| A static plan | Estimation errors | Adaptive execution |
| No customer isolation | Noisy neighbours | Slots, fair sharing |
| Hiding cost | Surprise bills | Dry run, limits |

---

## 20. Cheat Sheet and Self-Check

### The 30-second answer

> Analytics reads many rows and few columns → columnar storage: 3 of 100 columns is 3% of the bytes, encoding (dictionary, RLE, bit packing, delta) + compression ×5–10, date partitions prune ~98%: 100 TB → ~7 GB, seconds instead of ~250 s and cents instead of hundreds of dollars. A file: row groups, columns, pages, a footer with statistics (min/max, Bloom), nested fields via repetition and definition levels. Storage separate from compute: distributed storage + stateless workers, slots from a shared pool, fast networks and SSD caches. Metadata is a transactional service with snapshots, itself columnar for large tables. Clustering within partitions and zone maps. Vectorized execution in batches of ~1–4k values, SIMD, operating on compressed data, late materialization. A query is a graph of stages over an in-memory shuffle tier, partial aggregation, broadcast or hash join, skew handled by key splitting and adaptive replanning, task restarts. Loading is an atomic commit of a new version, streaming writes go to a row buffer with background conversion and offsets for idempotency, UPDATE/DELETE use delete vectors and compaction, plus time travel. Multi-tenancy: reservations and fair slot sharing, dry runs and byte limits, a result cache, materialized views, HLL.

### Self-check

- [ ] I can explain why columns win for analytics, with numbers
- [ ] I can describe the structure of a columnar file and its encodings
- [ ] I can explain how to store nested data by column
- [ ] I can justify separating storage from compute
- [ ] I can distinguish partitioning from clustering
- [ ] I can explain vectorization and late materialization
- [ ] I can break a query into stages and explain shuffle
- [ ] I can choose a join strategy and fight skew
- [ ] I can design streaming inserts and UPDATE on top of immutable files
- [ ] I can design slot allocation and protection against expensive queries

### Further reading

- Melnik et al., *Dremel: Interactive Analysis of Web-Scale Datasets* (VLDB 2010)
- Melnik et al., *Dremel: A Decade of Interactive SQL Analysis at Web Scale* (VLDB 2020)
- Dageville et al., *The Snowflake Elastic Data Warehouse* (SIGMOD 2016)
- Stonebraker et al., *C-Store: A Column-oriented DBMS* (VLDB 2005)
- Boncz, Zukowski, Nes, *MonetDB/X100: Hyper-Pipelining Query Execution* (CIDR 2005)
- Abadi et al., *The Design and Implementation of Modern Column-Oriented Database Systems* (2013)
- The Apache Parquet and Apache Arrow specifications
