**English** | [Русский](README.ru.md)

# Tier 2 · 4F · 02. A Batch Processing Engine (MapReduce / Spark)

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** the MapReduce model and its limits, a DAG of stages and shuffle boundaries (narrow and wide dependencies), task scheduling and data locality, how shuffle works, joins (broadcast, sort-merge) and data skew, fault tolerance via lineage and speculative execution, committing results, memory management and spilling to disk, the query optimizer and adaptive execution, file formats, cluster management and multi-tenancy
> **Builds on:** [Tier 2 · 4C · 05 Distributed FS](../../C.%20Distributed%20Storage%20and%20Databases/05_Design%20a%20Distributed%20File%20System%20%28GFS%20or%20HDFS%29/README.md#14-deep-dive-8-small-files-data-locality-and-evolution), [Tier 2 · 4C · 01 Object Storage](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md), [Tier 2 · 4F · 01 Stream Processing](../01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md#7-deep-dive-1-the-dataflow-graph-and-parallelism), [Tier 2 · 4C · 03 Vitess](../../C.%20Distributed%20Storage%20and%20Databases/03_Design%20a%20Sharded%20SQL%20Database%20with%20Online%20Resharding%20%28Vitess-like%29/README.md#8-deep-dive-2-query-routing), [Tier 2 · 4E · 11 GPU Orchestration](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#9-deep-dive-3-multi-tenancy-and-fairness)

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
5. [The Execution Model](#5-the-execution-model)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: MapReduce and Its Limits](#7-deep-dive-1-mapreduce-and-its-limits)
8. [Deep Dive 2: The DAG, Stages and Scheduling](#8-deep-dive-2-the-dag-stages-and-scheduling)
9. [Deep Dive 3: Shuffle](#9-deep-dive-3-shuffle)
10. [Deep Dive 4: Joins and Data Skew](#10-deep-dive-4-joins-and-data-skew)
11. [Deep Dive 5: Fault Tolerance](#11-deep-dive-5-fault-tolerance)
12. [Deep Dive 6: Memory and Execution Efficiency](#12-deep-dive-6-memory-and-execution-efficiency)
13. [Deep Dive 7: The Optimizer and Data Formats](#13-deep-dive-7-the-optimizer-and-data-formats)
14. [Deep Dive 8: Cluster Management and Multi-Tenancy](#14-deep-dive-8-cluster-management-and-multi-tenancy)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Batch processing is the foundation of analytics, reporting and data preparation for ML: every night thousands of jobs read petabytes and compute aggregates, join tables, build features. An engine like Spark must **split the work into hundreds of thousands of tasks, move tens of terabytes between them, and survive machine failures** without restarting a multi-hour job from scratch.

In [stream processing](../01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) the data is infinite and latency is seconds. Here the data is **finite**, and what matters most is **throughput and cost**: processing as much data as possible on as little hardware as possible.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Distributed computing models | MapReduce, the DAG |
| Moving data | Shuffle — the most expensive operation |
| Locality | Computing next to the data |
| Handling skew | Hot keys in joins and aggregations |
| Fault tolerance without restarts | Lineage, retries, speculative execution |
| Query optimization | Pushdown, choosing a join, adaptive execution |
| Hardware efficiency | Memory, spilling to disk, columnar formats |

> [!TIP]
> The key idea: "**A batch job's cost is determined by how much data it reads and how much it moves through shuffle.**" Almost every optimization either reads less (pruning, pushdown, formats) or moves less (broadcast joins, pre-aggregation, the right partitioning).

---

## 1. Problem Statement

> 🎤 "Design a batch processing engine like Spark: every night, jobs process hundreds of terabytes of logs — aggregating user activity, joining with users and orders tables — and must finish within a couple of hours on a shared cluster."

**An example job:**

```sql
-- Daily user activity by country
SELECT u.country, e.event_type, COUNT(*) AS events, COUNT(DISTINCT e.user_id) AS users
FROM events e                                 -- 500 TB per day, Parquet, partitioned by date
JOIN users u ON e.user_id = u.user_id         -- 10 TB
WHERE e.date = '2026-11-29'
GROUP BY u.country, e.event_type;
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and the model | 5 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Data volume? | Petabytes in object storage (Parquet), hundreds of TB per day | Columnar reads, pruning |
| Jobs? | Thousands per day: SQL and programmatic | A shared cluster, queues |
| Deadlines? | Nightly jobs — within 1–2 hours | Throughput |
| Failures? | Don't restart the whole job | Lineage, task retries |
| Hardware? | A cluster on Kubernetes/YARN; cheap preemptible machines are allowed | Tolerating lost executors |
| Storage? | Object storage (not HDFS next to the compute) | Locality matters less, the network matters more |
| Results? | Tables in a data lake, written atomically | A commit protocol |

### Functional requirements

1. SQL and a programmatic API (DataFrames), user-defined functions.
2. Executing a graph of stages on a cluster.
3. Shuffle for grouping, joins, sorting.
4. Fault tolerance at the task and executor level.
5. Query optimization.
6. Atomically writing results to tables.
7. Multi-tenancy: queues, quotas, priorities.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Throughput | Hundreds of GB/s of reads across the cluster | Petabytes overnight |
| Scalability | Linear with the number of machines | Data growth |
| Fault tolerance | A machine failure ≠ a job restart | Multi-hour jobs |
| Cost | Minimal core-hours per TB | Thousands of jobs daily |
| Correctness | Deterministic results, no duplicates in output files | Reporting |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Input:            500 TB of events per day (Parquet)
Reading only the needed columns (column pruning, ~10%): ~50 TB
Object storage throughput available to the cluster: ~200 GB/s
  → reading 50 TB ≈ 250 s

Tasks:            ~256 MB of input per task → 50 TB / 256 MB ≈ 200,000 tasks in the read stage
Shuffle:          after filtering and projection, ~20 TB moves between stages
Shuffle blocks:   10,000 map tasks × 5,000 reduce partitions = 50M blocks ❗

The cluster:      ~2,000 executors × 8 cores = 16,000 cores
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Reading is the main cost | Columnar formats, partition and column pruning, filter pushdown |
| Hundreds of thousands of tasks | An efficient scheduler, tasks of about a hundred MB each |
| Shuffle is tens of TB and millions of blocks | Shuffle optimization, the right number of partitions, broadcast joins |
| Thousands of machines for hours | Failures are inevitable — task-level recovery |

---

## 4. API

⏱️ 2 min

```python
events = spark.read.parquet("s3://lake/events").where("date = '2026-11-29'")
users  = spark.read.table("lake.users")

result = (events.select("user_id", "event_type")             # column pruning
                .join(users.select("user_id", "country"), "user_id")
                .groupBy("country", "event_type")
                .agg(F.count("*").alias("events"),
                     F.countDistinct("user_id").alias("users")))

result.write.mode("overwrite").insertInto("lake.daily_activity")   # an atomic commit
```

📘 Transformations are **lazy**: a plan is built, and execution starts only on an action (a write, `count`, `collect`). This lets the optimizer see the whole query.

---

## 5. The Execution Model

⏱️ 3 min

| Component | Role |
|:----------|:-----|
| **The driver** | Builds the logical and physical plans, splits them into stages, hands out tasks, tracks execution |
| **Executors** | Processes on cluster machines: slots for tasks, memory for caching and computation, local disks for shuffle |
| **The cluster manager** | YARN / Kubernetes: allocates resources to executors |
| **Storage** | Object storage or a distributed FS — input and output |
| **The shuffle service** | Serves shuffle files even after an executor is gone |

```
A job → stages (separated by shuffles) → tasks (one per data partition)
```

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    U["👩‍💻 SQL / DataFrames"] --> DR["🧭 The driver:<br/>the optimizer, the DAG of stages,<br/>task scheduling"]
    DR --> CM["📦 The cluster manager<br/>(K8s / YARN)"]
    CM --> E1["⚙️ Executor 1"]
    CM --> E2["⚙️ Executor 2"]
    CM --> EN["⚙️ Executor N"]
    OBJ[("🪣 Object storage<br/>Parquet / Iceberg")] -->|"reading partitions"| E1 & E2 & EN
    E1 & E2 & EN -->|"shuffle files<br/>on local disks"| SS["🔀 The shuffle service"]
    SS -->|"reading blocks"| E1 & E2 & EN
    E1 & E2 & EN -->|"writing results<br/>(a commit protocol)"| OBJ
    DR -.->|"metrics, retries,<br/>speculative tasks"| E1 & E2 & EN
```

🗣️ "Key decisions:
- **the driver** optimizes the query, splits it into **stages** at shuffle boundaries, and hands **tasks** to executors with locality in mind;
- **executors** read their parts of the data from storage, run a chain of narrow transformations in memory, and write shuffle files to local disks;
- **the shuffle service** serves those files to the next stage's tasks — even if the executor has left;
- on failure, only the lost tasks are recomputed via **lineage**;
- the result is written via **a commit protocol** — atomically, without duplicates."

---

## 7. Deep Dive 1: MapReduce and Its Limits

> 🎤 "How does MapReduce work?"

### The model

```
Map:     (key, value) → a list of (key', value')
Shuffle: all values of one key' are gathered together (partitioning + sorting)
Reduce:  (key', a list of values) → a result

Word count:
  map("the cat sat on the mat") → (the,1) (cat,1) (sat,1) (on,1) (the,1) (mat,1)
  shuffle → (the,[1,1]) (cat,[1]) …
  reduce → (the,2) (cat,1) …
```

| Idea | Why it scales |
|:-----|:--------------|
| Maps are independent | In parallel on thousands of machines |
| Reduces by key are independent | Partitioning the keys |
| **A combiner** | Partial aggregation after map (locally) — less data in the shuffle |
| Retrying a failed task | Deterministic functions → the same result |

### The limits

| A MapReduce limitation | How Spark solves it |
|:-----------------------|:--------------------|
| One job = one map + one reduce | **A DAG of many stages** in one job |
| Each job's result is written to the FS (to disk, replicated) | Intermediate data in memory or on local disks, without replication |
| Iterative algorithms (ML) reread the data on each pass | **Caching** datasets in memory |
| A low-level API | DataFrames/SQL with an optimizer |

📘 MapReduce was described by Google in 2004; Hadoop made it open source. Spark (Zaharia et al., 2012) generalized the model to a DAG with fault tolerance via lineage (RDDs).

---

## 8. Deep Dive 2: The DAG, Stages and Scheduling

> 🎤 "How does a query turn into tasks on machines?"

### Narrow and wide dependencies

| Dependency | Example | Characteristic |
|:-----------|:--------|:---------------|
| **Narrow** | filter, map, select | Each output partition depends on one input partition → operations are **pipelined** within one task |
| **Wide** | groupBy, join, distinct, orderBy | An output partition depends on many input partitions → a **shuffle** is needed, which is a stage boundary |

```mermaid
flowchart LR
    subgraph S1["Stage 1 (200,000 tasks)"]
        R1["Read events"] --> F1["filter date"] --> P1["select columns"]
    end
    subgraph S2["Stage 2"]
        R2["Read users"] --> P2["select columns"]
    end
    subgraph S3["Stage 3 (5,000 tasks)"]
        J["join on user_id"] --> A["partial aggregation"]
    end
    subgraph S4["Stage 4"]
        G["final aggregation<br/>by country, event_type"]
    end
    P1 -->|"shuffle by user_id"| J
    P2 -->|"shuffle by user_id"| J
    A -->|"shuffle by group"| G
```

### Scheduling

| Level | What it does |
|:------|:-------------|
| **The DAG scheduler** | Launches a stage once all its parent stages are done |
| **The task scheduler** | Hands a stage's tasks to free executor slots |
| **Locality** | Preferences: in-process (data in the executor's cache) → on the node → in the rack → anywhere |
| **Delay scheduling** | Wait a little for a slot with local data before running the task on a non-local one |

📘 With object storage instead of HDFS, the data **doesn't live on the compute machines**, so input read locality barely matters — network bandwidth and shuffle become decisive (see the evolution in [the distributed FS](../../C.%20Distributed%20Storage%20and%20Databases/05_Design%20a%20Distributed%20File%20System%20%28GFS%20or%20HDFS%29/README.md#14-deep-dive-8-small-files-data-locality-and-evolution)).

---

## 9. Deep Dive 3: Shuffle

> 🎤 "What happens during a shuffle, and why is it expensive?"

### The mechanics

```
The map side (each of M tasks):
  for each record, compute the reduce partition: hash(key) % R
  buffer and sort by partition (and key); when memory runs short, spill to disk
  write ONE file with blocks per partition + an index of offsets

The reduce side (each of R tasks):
  fetch its block from the files of ALL M map tasks
  merge, aggregate or join
```

| Cost | Why |
|:-----|:----|
| Disk | Writing and reading all the moved data |
| Network | Data almost always crosses machines |
| **M × R blocks** | 10,000 × 5,000 = 50M small blocks → many random reads and connections |
| Serialization and compression | CPU |

### Optimizations

| Decision | Why |
|:---------|:----|
| **Map-side pre-aggregation** | Less data in the shuffle (like a combiner) |
| The right number of partitions | Too few — huge partitions spill to disk and a few tasks drag; too many — millions of tiny blocks and overhead |
| **Adaptively coalescing partitions** | Based on actual sizes after map, small reduce partitions are merged |
| **An external shuffle service** | Files are served by a separate process on the machine → an executor can be removed (dynamic allocation) without losing the shuffle |
| **Push-based shuffle** | Map tasks push blocks to remote nodes, where one partition's blocks are merged into a large file → reduce reads sequentially (LinkedIn described this approach — Magnet) |
| Compression | Less disk and network at the cost of CPU |
| Avoiding shuffle | Broadcast joins, data already partitioned and sorted by key (bucketing) |

> [!IMPORTANT]
> **Senior+ signal:** name the problem of **M × R small blocks** and the solutions (coalescing partitions, push-based shuffle), along with the main strategy — **avoiding shuffle** altogether where possible.

---

## 10. Deep Dive 4: Joins and Data Skew

> 🎤 "How do you join 500 TB of events with a users table? And what if one user has a billion events?"

### Join strategies

| Strategy | How | When |
|:---------|:----|:-----|
| **Broadcast hash join** | The small table is sent whole to every executor; the large one doesn't move | One side is small (hundreds of MB to a few GB) |
| **Sort-merge join** | Both sides are repartitioned by key (a shuffle) and sorted, then merged | Both sides are large |
| Shuffle hash join | A shuffle of both sides, a hash table of the smaller one in each partition | The smaller side fits in memory per partition |
| Bucketed join | Both tables are pre-partitioned and sorted by the join key | Frequent joins on the same key — no shuffle |

📘 A 10 TB users table won't fit in a broadcast → sort-merge join. But if you first filter to the needed users or take only two columns (`user_id`, `country` — say, 200 GB), the threshold may come within reach for a partial solution.

### Data skew

```
A shuffle by user_id: 5,000 reduce tasks
One "user" (a bot or a test account) accounts for 30% of events
→ one task processes 6 TB and takes 3 hours, while the other 4,999 finished in 5 minutes
```

| Solution | How |
|:---------|:----|
| **Salting the hot key** | The hot key on the large side is split into N sub-keys (`user_id + random(0..N)`), and the small side's row is replicated N times |
| **Adaptively splitting skewed partitions** | Using statistics after map, a huge partition is split into parts, and the matching part of the other side is duplicated (AQE skew join) |
| Handling hot keys separately | Hot keys via broadcast, the rest via an ordinary join, with the results combined |
| Filtering junk keys | Empty and test IDs are often the "hot" ones |

---

## 11. Deep Dive 5: Fault Tolerance

> 🎤 "A job has been running for 2 hours on 2,000 machines, and one machine failed. What happens?"

### Levels of recovery

| Failure | Recovery |
|:--------|:---------|
| **A task fails** | Retried on another executor (tasks are deterministic) |
| **An executor is lost** | Its current-stage tasks are retried; if its **shuffle files** are lost — the needed tasks of the parent stage are recomputed |
| Many executors lost (preemptible machines) | The same, en masse; an external shuffle service reduces losses |
| The driver fails | The whole job restarts (or from checkpoints of intermediate results) |

### Lineage

📘 Each dataset remembers **how it was derived** from the sources (a chain of transformations). A lost partition can be **recomputed** from its parents instead of storing copies of all intermediate data. For very long chains (iterative algorithms), an intermediate result is periodically saved to storage (a checkpoint), so recomputation doesn't go back to the very beginning.

### Straggling tasks

📘 One task out of thousands may take 10× longer (a slow disk, an overloaded machine). **Speculative execution**: if a task is noticeably slower than the stage's median, a copy of it is launched on another machine, and the result of whichever finishes first is taken.

### Committing results

| Problem | Solution |
|:--------|:---------|
| A retried or speculative task wrote a file twice | Tasks write to temporary paths, and the commit moves only the "winning" attempt's result |
| Renames in object storage are neither atomic nor fast | Manifest-based committers or **table formats** (Iceberg, Delta): new files are committed by an atomic update of the table's metadata |
| Readers mustn't see a partial result | An atomic table snapshot |

---

## 12. Deep Dive 6: Memory and Execution Efficiency

| Mechanism | How |
|:----------|:----|
| **Unified memory** | An executor's memory is split between computation (sorts, hash tables) and caching data, with flexible boundaries |
| **Spilling to disk** | If a sort or aggregation doesn't fit, parts are spilled to the local disk and merged; the task doesn't fail but slows down |
| A binary row format outside the JVM heap (Project Tungsten) | Less object overhead and fewer garbage collection pauses |
| **Whole-stage code generation** | A chain of operators is compiled into a single loop without virtual calls |
| **Vectorized columnar reads** | Parquet is read in batches of columns, efficiently for the CPU |
| Caching | A dataset used repeatedly is kept in executors' memory |

> [!WARNING]
> Heavy spilling to disk is a sign of wrong partitioning (partitions too large) or of skew. The "spill" metric in stages is one of the first signals when debugging a slow job.

---

## 13. Deep Dive 7: The Optimizer and Data Formats

> 🎤 "How does the engine make a query faster than the user wrote it?"

### The optimizer (like Catalyst)

| Optimization | Effect |
|:-------------|:-------|
| **Partition pruning** | `WHERE date = '2026-11-29'` → only that date's files are read |
| **Column pruning** | 3 of 200 columns are read |
| **Filter pushdown** into Parquet | Min/max statistics per row group let whole groups be skipped |
| Constant folding, simplifying expressions | Less computation |
| Choosing a join strategy by size | Broadcast, if a side is small |
| Cost-based join ordering | The most selective first |

### Adaptive execution (AQE)

📘 Statistics before execution are imprecise. **AQE** re-plans at stage boundaries based on **actual** data sizes: it switches a join to broadcast if a side turned out to be small; it coalesces small partitions; it splits skewed ones.

### Formats and data layout

| Decision | Why |
|:---------|:----|
| **A columnar format** (Parquet, ORC) with compression | Only what's needed is read, good compression |
| File sizes of ~128 MB – 1 GB | Small files mean overhead for opening and metadata; huge ones mean poor parallelism |
| Partitioning tables by date | Pruning |
| Sorting or Z-ordering by frequent filters | Effective pushdown |
| **Table formats** (Iceberg, Delta) | Atomic commits, snapshots, schema evolution, time travel |
| Compacting small files | Streaming writes create many small files |

---

## 14. Deep Dive 8: Cluster Management and Multi-Tenancy

| Decision | Why |
|:---------|:----|
| A cluster manager (Kubernetes, YARN) | Allocating resources to executors |
| **Dynamic allocation** | The number of executors grows with pending tasks and shrinks when idle (requires an external shuffle service) |
| Queues with quotas and fair sharing | Teams share the cluster (the same approach as in [the GPU cluster](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#9-deep-dive-3-multi-tenancy-and-fairness)) |
| **Preemptible machines for executors** | Several times cheaper; lost executors are survived via lineage; the driver runs on a regular machine |
| Job orchestration (Airflow and the like) | Dependencies between nightly jobs, deadlines (SLAs), retries |
| Tracking a job's cost | Core-hours, bytes read and moved |

### Monitoring

| Metric | What it shows |
|:-------|:--------------|
| Stage and task times, their distribution | Skew, stragglers |
| Shuffle volume and spilling to disk | Wrong partitions, unnecessary shuffles |
| Bytes read versus table sizes | Whether pruning works |
| Task retries and lost executors | Cluster reliability |
| Queue wait time | Insufficient capacity |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Reading every column and partition | Hours spent reading | Pruning, pushdown, columnar formats |
| A huge shuffle | Disks and the network overloaded | Broadcast, pre-aggregation, bucketing |
| M × R small blocks | A slow shuffle | Coalescing partitions, push-based shuffle |
| A hot key | One task runs for hours | Salting, AQE skew join |
| A straggling task | A stage waits on one task | Speculative execution |
| An executor is lost | Lost shuffle files | An external shuffle service, recomputing via lineage |
| Duplicates in output files | Wrong reports | A commit protocol, table formats |
| Running out of memory | Spilling to disk or failing | Partitioning, memory tuning |
| Small files | Slow reads | Compaction, the right file size |
| Imprecise statistics | A poor plan | AQE |

---

## 16. What Changes at 10x Scale

> 🎤 "10 petabytes per day?"

| Change | Why |
|:-------|:----|
| **A disaggregated shuffle service** (a separate cluster for shuffle data) | Independent scaling, resilience |
| **Incremental processing** instead of full recomputation | Process only new data |
| Vectorized native engines (execution in C++) | CPU efficiency |
| Caching hot tables on SSDs next to compute | Less reading from object storage |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| A distributed FS, locality | [Tier 2 · 4C · 05](../../C.%20Distributed%20Storage%20and%20Databases/05_Design%20a%20Distributed%20File%20System%20%28GFS%20or%20HDFS%29/README.md) | Storing and reading input |
| Object storage | [Tier 2 · 4C · 01](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | The data lake |
| An operator graph, hot keys | [Tier 2 · 4F · 01](../01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) | The comparison with streaming |
| Distributed queries | [Tier 2 · 4C · 03](../../C.%20Distributed%20Storage%20and%20Databases/03_Design%20a%20Sharded%20SQL%20Database%20with%20Online%20Resharding%20%28Vitess-like%29/README.md) | Scatter-gather, joins |
| Quotas and fairness | [Tier 2 · 4E · 11](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md) | Multi-tenancy |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **MapReduce** | Map → shuffle → reduce |
| **A combiner** | Map-side partial aggregation |
| **A DAG of stages** | A graph of stages separated by shuffles |
| **Narrow and wide dependencies** | Without a shuffle and with one |
| **Locality and delay scheduling** | Computing next to the data |
| **Shuffle** | Redistributing data between stages |
| **External and push-based shuffle** | Resilient and efficient shuffle variants |
| **Broadcast hash join, sort-merge join** | Join strategies |
| **Data skew and salting** | A hot key and splitting it |
| **Lineage** | How a dataset was derived — for recomputation |
| **Speculative execution** | A copy of a straggling task |
| **A commit protocol** | Writing results atomically without duplicates |
| **Spilling to disk** | Computation that didn't fit in memory |
| **Pruning and pushdown** | Reading less data |
| **AQE** | Re-planning based on actual statistics |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does Spark differ from MPP databases (Snowflake, BigQuery, Presto/Trino)?</b></summary>

MPP engines are optimized for interactive SQL: pipelined in-memory data transfer between operators and low latency, but less tolerance for failures in long queries (often the query restarts). Spark targets long jobs and complex transformations, with task-level recovery and a rich programmatic API. The lines are blurring: both use columnar execution and optimizers.
</details>

<details>
<summary><b>How do you compute COUNT(DISTINCT user_id) over billions of rows?</b></summary>

Exactly — via a shuffle by user_id (expensive). Approximately — with HyperLogLog: each task builds a small sketch and the sketches are merged — ~1% error with kilobytes of memory. For reports where some error is acceptable, approximate aggregates save orders of magnitude of resources.
</details>

<details>
<summary><b>Why not keep all the data in memory?</b></summary>

Petabytes don't fit in a cluster's memory, and memory is expensive. Caching makes sense for datasets read repeatedly (iterative algorithms, interactive analysis); for single-pass nightly jobs, data is streamed from storage.
</details>

<details>
<summary><b>How do you make nightly jobs incremental?</b></summary>

Process only new partitions (by date) and merge with previous aggregates; for mutable data — table formats' change streams (incremental reads in Iceberg/Delta). It's harder for queries that need full history (unique users over 30 days) — sketches help there.
</details>

<details>
<summary><b>How do you make batch reports reproducible?</b></summary>

Read specific table snapshots (versions in table formats), record the code version and run parameters, and write results as a new snapshot. Then recomputing for a past date gives the same result.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| `SELECT *` and reading every partition | Petabytes are read | Column and partition pruning |
| A sort-merge join with a small table | An unnecessary shuffle | A broadcast hash join |
| A fixed number of partitions for every job | Spilling or tiny blocks | Adaptive coalescing |
| Ignoring skew | One task — hours | Salting, AQE |
| No speculative execution | A stage waits on a straggler | Enable it with a threshold |
| Writing straight into the final directory | Duplicates from retries | A commit protocol, table formats |
| Millions of tiny output files | Slow reads later | Controlling file size, compaction |
| The driver on a preemptible machine | Losing the whole job | The driver on a reliable machine |
| Dynamic allocation without an external shuffle | Losing the shuffle when scaling down | An external shuffle service |
| Long lineage with no checkpoints | Recomputing from the very beginning | Periodic saves |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> A batch job's cost = bytes read + bytes shuffled. Read less: columnar Parquet, partition and column pruning, filter pushdown via statistics, table formats. The model: MapReduce (map → shuffle → reduce, a combiner) generalized into a DAG of stages — narrow dependencies are pipelined within a task, while wide ones (grouping, joins) are stage boundaries with a shuffle; the driver schedules tasks (~256 MB of input each) with locality and delay scheduling. Shuffle: map writes one file sorted by partition with an index, and reduce fetches its blocks from every map — M × R blocks, hence adaptive coalescing of partitions, external and push-based shuffle, pre-aggregation, and better still — avoiding shuffle (broadcast joins, bucketing). Joins: broadcast for a small side, sort-merge for large ones; skew — salting hot keys and AQE skew join. Failures: task retries, recomputing lost shuffle partitions via lineage, checkpoints for long chains, speculative copies of stragglers, a commit protocol and atomic table-format commits against duplicates. Memory: unified with flexible boundaries, spilling to disk, code generation, vectorized reads. AQE re-plans from actual statistics. The cluster: dynamic allocation, queues with quotas, preemptible machines for executors, orchestration with SLAs.

### Self-check

- [ ] I can explain MapReduce and its limits
- [ ] I can split a plan into stages by narrow and wide dependencies
- [ ] I can explain task scheduling and locality
- [ ] I can describe the mechanics of shuffle and the M × R problem
- [ ] I can choose a join strategy
- [ ] I can resolve data skew
- [ ] I can describe recovery via lineage and speculative execution
- [ ] I can explain the commit protocol and the role of table formats
- [ ] I can list read optimizations and AQE
- [ ] I can describe cluster management and monitoring batch jobs

### Further reading

- Dean, Ghemawat, *MapReduce: Simplified Data Processing on Large Clusters* (OSDI 2004)
- Zaharia et al., *Resilient Distributed Datasets* (NSDI 2012)
- Armbrust et al., *Spark SQL: Relational Data Processing in Spark* (SIGMOD 2015)
- Zaharia et al., *Delay Scheduling* (EuroSys 2010)
- Shen et al., *Magnet: Push-based Shuffle Service for Large-scale Data Processing* (VLDB 2020)
- Apache Spark documentation: AQE, shuffle tuning
