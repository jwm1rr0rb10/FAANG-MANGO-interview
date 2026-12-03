**English** | [Русский](README.ru.md)

# Tier 3 · 03. Data Lakehouse (Iceberg / Delta Lake)

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** why a "lake" of files breaks (listing, no atomicity, partial writes), the table format as a metadata layer over Parquet, Iceberg's metadata tree and the Delta Lake log, snapshots and time travel, atomic commits via a catalog or a conditional write, optimistic concurrency and conflict resolution, query planning from manifest statistics, hidden partitioning and partition evolution, schema evolution by column IDs, copy-on-write and merge-on-read, position and equality deletes, MERGE and CDC, maintenance (compacting small files, expiring snapshots, orphans), the catalog, access control and many engines
> **Builds on:** [Tier 3 · 02 Columnar DB](../02_Design%20a%20Columnar%20Analytics%20Database%20%28BigQuery-like%29/README.md#13-deep-dive-7-loading-streaming-inserts-and-changes), [Tier 2 · 4C · 01 Object Storage](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md#9-deep-dive-3-strong-consistency), [Tier 2 · 4C · 02 Coordination](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md), [Tier 2 · 4F · 01 Stream Processing](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md#11-deep-dive-5-end-to-end-exactly-once), [Fundamentals · 14 Storage](../../01_Fundamentals/14_Storage%20types/README.md#13-object-storage-for-analytics)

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

---

## 📑 Contents

0. [What This Problem Teaches](#0-what-this-problem-teaches)
1. [Problem Statement](#1-problem-statement)
2. [Clarifying Questions and Requirements](#2-clarifying-questions-and-requirements)
3. [Capacity Estimates](#3-capacity-estimates)
4. [Interfaces](#4-interfaces)
5. [Data and Metadata Layers](#5-data-and-metadata-layers)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: Why a Directory of Files Is Not a Table](#7-deep-dive-1-why-a-directory-of-files-is-not-a-table)
8. [Deep Dive 2: Iceberg Metadata and the Delta Log](#8-deep-dive-2-iceberg-metadata-and-the-delta-log)
9. [Deep Dive 3: Atomic Commits and Concurrency](#9-deep-dive-3-atomic-commits-and-concurrency)
10. [Deep Dive 4: Reading, Pruning and Partitioning](#10-deep-dive-4-reading-pruning-and-partitioning)
11. [Deep Dive 5: Schema Evolution](#11-deep-dive-5-schema-evolution)
12. [Deep Dive 6: Row Changes, MERGE and CDC](#12-deep-dive-6-row-changes-merge-and-cdc)
13. [Deep Dive 7: Table Maintenance](#13-deep-dive-7-table-maintenance)
14. [Deep Dive 8: The Catalog, Access and Many Engines](#14-deep-dive-8-the-catalog-access-and-many-engines)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In the [previous problem](../02_Design%20a%20Columnar%20Analytics%20Database%20%28BigQuery-like%29/README.md) the data warehouse was a **closed system**: its own file format, its own metadata service, its own engine. That is convenient, but the data is locked inside: Spark, Flink, Trino and ML frameworks cannot read it directly.

A **data lake** solved the opposite problem: data sits in open files (Parquet) in object storage, and any engine can read it. But the lake lacked the main thing a database has: **atomicity, consistent snapshots, safe changes, a schema**. Two concurrent writes corrupted data, a reader saw half a load, and deleting one row meant rewriting a directory.

A **lakehouse** is open files + a **table format** (Iceberg, Delta Lake, Hudi): a metadata layer that turns a set of files into a table with ACID transactions. The key idea of the problem: **the whole "database" is metadata**. Data files are immutable, the table is a pointer to the current snapshot, and a transaction is an atomic swap of that pointer.

| What is being tested | Where it shows up in the problem |
|:---------------------|:---------------------------------|
| Understanding object storage's limits | Listing, atomicity, consistency |
| Designing metadata | The manifest tree, the commit log |
| Transactions without a database server | Optimistic concurrency, CAS |
| Isolation | Snapshots, serializability, conflicts |
| Evolution | Schema and partitions without rewriting data |
| Changing immutable data | CoW vs MoR, delete files |
| Operations | Compaction, snapshot expiry, orphans |

> [!TIP]
> A good opening: "Data files are immutable and live in object storage. The table is a **metadata tree** whose root describes the current snapshot: which files are in it and their statistics. A write creates new files and a new root, and **a commit is an atomic swap of the pointer** to the root in the catalog. Readers always see a whole snapshot, and writers compete optimistically."

---

## 1. Problem Statement

> 🎤 "Design a lakehouse: petabyte tables in object storage, in an open format, with ACID transactions, time travel and schema evolution. Spark, Flink, Trino and other engines must be able to read and write."

**Scenarios:**

```
A nightly Spark job writes 5 TB into the sales table → readers see either the old version or the new one in full
Flink writes an event stream, committing every minute → ~1 min freshness, exactly-once
A Trino query over a 1 PB table is planned in seconds, not minutes of listing
An analyst: SELECT ... FROM sales FOR VERSION AS OF <yesterday's snapshot> → time travel
A discount column is added, amount is renamed → old files are read without being rewritten
Partitioning changes from day to hour → no migration of old data
MERGE from a Postgres CDC stream → upserting 10M rows an hour
GDPR: delete user 42 → both from the current version and physically from the files
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| Interfaces and data | 3 min |
| High-level design | 5 min |
| Deep dives | 26 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Where is the data? | Object storage (S3, GCS, ADLS) | No rename, slow listing, but strong read-after-write consistency |
| Which engines? | Spark, Flink, Trino, plus cloud warehouses | An open spec, no shared execution server |
| Table size? | Up to petabytes, millions of files | Scalable metadata |
| Commit frequency? | Batch — hourly to daily, streaming — every minute | Competing writers, many snapshots |
| Isolation? | Serializable for writes, snapshots for reads | Conflict detection |
| Row changes? | MERGE, UPDATE, DELETE, CDC | Delete files, compaction |
| Time travel? | 7–30 days | Keeping old snapshots |
| Governance? | A single catalog, table- and column-level permissions | The catalog as a service |

### Functional requirements

1. Creating tables with a schema and partitioning.
2. Atomic inserts, overwrites, UPDATE/DELETE/MERGE.
3. Reading a consistent snapshot, time travel by version and by time.
4. Schema and partition evolution without rewriting data.
5. Incremental reads of changes (what was added between snapshots).
6. Maintenance: compaction, snapshot expiry, orphan removal.
7. A catalog: namespaces, permissions, table discovery.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Atomicity | A commit is visible in full or not at all | Integrity |
| Isolation | No dirty or partial reads, conflicting writes are not lost | Correctness |
| Planning | Seconds for a table with millions of files | Interactive queries |
| Openness | A spec, any engine | No vendor lock-in |
| Write throughput | Many concurrent writers into different partitions | Batch and streaming |
| Cost | No always-on database server, cheap storage | Lake economics |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Table:              1 PB, Parquet files of ~512 MB → ~2M data files

Naive lake (Hive directories):
  LIST in object storage: ~1,000 keys per request, ~50 ms
  2M files → 2,000 LIST requests ≈ 100 s sequentially
  (parallel by prefix is faster, but still minutes and money for every query)

Table format:
  a manifest entry for a file with column statistics ~1 KB
  2M entries → ~2 GB of manifests, ~8k files per ~8 MB manifest → ~250 manifests
  a query for 1 day out of 3 years: the manifest list → ~1/1,000 of manifests by partition ranges
  → read ~1 manifest instead of 2M LIST keys

Streaming writes:   Flink commits once a minute → 1,440 snapshots per day
                    100 parallel writers × 1 file per commit → 144k files per day
                    of ~5 MB each → small files → compaction is needed

Snapshots:          1,440 per day × 30 days of time travel = ~43k snapshots
                    → metadata grows, expiry is needed

Commits:            an atomic swap of one pointer per table
                    if a commit takes ~0.5–1 s (writing metadata + CAS),
                    one table handles a handful of commits per second
                    → many small commits into one table = conflicts and retries
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Listing does not scale | The file list is stored in metadata |
| Statistics in manifests | Pruning before opening files |
| Small files from streams | Regular compaction |
| Thousands of snapshots | Snapshot expiry, file deletion |
| One pointer per table | Optimistic concurrency, limiting commit frequency |

---

## 4. Interfaces

⏱️ 2 min

```sql
CREATE TABLE lake.sales (id BIGINT, ts TIMESTAMP, country STRING, amount DECIMAL(12,2))
USING iceberg PARTITIONED BY (days(ts), bucket(16, id));

INSERT INTO lake.sales SELECT ...;
MERGE INTO lake.sales t USING updates u ON t.id = u.id
  WHEN MATCHED THEN UPDATE SET * WHEN NOT MATCHED THEN INSERT *;
SELECT * FROM lake.sales FOR TIMESTAMP AS OF '2026-12-01 00:00:00';
ALTER TABLE lake.sales ADD COLUMN discount DECIMAL(12,2);
ALTER TABLE lake.sales REPLACE PARTITION FIELD days(ts) WITH hours(ts);
CALL system.rewrite_data_files('lake.sales');     -- compaction
CALL system.expire_snapshots('lake.sales', older_than => ...);
```

| Interface | What | Properties |
|:----------|:-----|:-----------|
| Engine → catalog | Load a table (current metadata), commit new metadata | REST API, atomic CAS |
| Engine → object storage | Read and write data and metadata files | Immutable objects, unique names |
| Catalog → engine | Temporary credentials scoped to the table's prefix | Credential vending |

---

## 5. Data and Metadata Layers

⏱️ 3 min

```
Catalog:         lake.sales → s3://.../metadata/v1043.metadata.json   (the only mutable thing)
Metadata:        v1043.metadata.json — schema(s), partition specs, snapshot list, current snapshot
Snapshot:        manifest list — the snapshot's manifests + partition ranges in each
Manifest:        a list of data/delete files + partition + column statistics (min/max, nulls, size)
Data files:      Parquet / ORC / Avro
Delete files:    which rows are deleted (positions or key values)
```

| Layer | Mutability | Why |
|:------|:-----------|:----|
| Pointer in the catalog | Swapped atomically | The commit point |
| Everything else | Immutable, new versions are new files | Snapshots, caching, safe concurrent reads |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    SP["Spark"] --> CAT["📇 Catalog<br/>(REST)<br/>pointer to metadata,<br/>permissions, credentials"]
    FL["Flink"] --> CAT
    TR["Trino"] --> CAT
    CAT --> MJ["metadata.json<br/>schema, partitions,<br/>snapshots"]
    MJ --> ML["Snapshot<br/>manifest list"]
    ML --> M1["Manifest 1<br/>files + statistics"]
    ML --> M2["Manifest 2"]
    M1 --> D1["Parquet"]
    M1 --> D2["Parquet"]
    M2 --> D3["Parquet"]
    M2 --> DEL["Delete file"]
    MAINT["🧹 Maintenance:<br/>compaction, expiry,<br/>orphans"] --> CAT
    subgraph OS["Object storage"]
        MJ
        ML
        M1
        M2
        D1
        D2
        D3
        DEL
    end
```

🗣️ "The key decisions:
- **data files and metadata are immutable** and live in object storage; every write creates new objects with unique names;
- **metadata is a tree**: metadata.json → the snapshot's manifest list → manifests → files. Unchanged manifests are reused by new snapshots, so a commit writes little;
- the **catalog** stores one thing: a pointer to the current metadata.json. A commit is an atomic compare-and-swap of that pointer;
- **engines** have no shared server: each reads metadata, plans and writes on its own. Consistency comes only from the CAS;
- **maintenance** consists of separate jobs that also commit new snapshots."

---

## 7. Deep Dive 1: Why a Directory of Files Is Not a Table

> 🎤 "Why not just put Parquet files into directories like `/sales/date=2026-12-01/`, as Hive does?"

| Problem | What happens | Consequence |
|:--------|:-------------|:------------|
| **Table = the result of LIST** | Finding the contents requires listing prefixes | Millions of files — minutes of planning |
| **No atomicity** | A job writes 1,000 files one after another | A reader sees a partial load |
| **No rename** | In object storage, rename = copy + delete | The "write to a temp directory and rename" trick is slow and not atomic |
| **A crashed job** | Half the files are left behind | Garbage, duplicates on retry |
| **Concurrent writers** | Two jobs overwrite a partition | One of them loses data |
| **Statistics elsewhere** | Hive Metastore only knows partitions | No file-level pruning |
| **Schema bound to positions or names** | Renaming a column breaks reading old files | Migrations = rewrites |
| **Partitions exposed to users** | You must write `WHERE date_col = ...`, not filter on `ts` | Mistakes and full scans |

📘 **The root of the problem.** In the Hive model, **the source of truth is the file system**: whatever is in the directory is in the table. A table format flips this: **the source of truth is metadata**. A file that sits in storage but is not referenced by the current snapshot does not exist for the table. This gives atomicity (write the files first, then add them to the snapshot in one action), no listing, and safety for crashed writes (half-written files are just orphans).

---

## 8. Deep Dive 2: Iceberg Metadata and the Delta Log

> 🎤 "How is metadata structured in Iceberg and in Delta Lake?"

### Iceberg: a tree

```
metadata.json (v1043)
 ├─ schemas: [schema-id 0, schema-id 1]       ← schema history
 ├─ partition-specs: [spec 0: days(ts), spec 1: hours(ts)]
 ├─ snapshots: [s1, s2, ..., s1043]           ← each points to its own manifest list
 └─ current-snapshot-id: s1043

manifest list (s1043)
 ├─ manifest A: partitions 2026-11-01..2026-11-30, added in s980
 ├─ manifest B: partitions 2026-12-01, added in s1043
 └─ ...

manifest B
 ├─ data file f1.parquet: partition=2026-12-01, rows=1.2M, min/max(amount)=..., null_count=...
 └─ delete file d1.parquet: position deletes for f0.parquet
```

A commit that adds files for December 2 writes a **new manifest**, a **new manifest list** (reusing old manifests by reference) and a **new metadata.json**. The write volume is kilobytes to megabytes, not proportional to the table.

### Delta Lake: a log

```
_delta_log/
  00000000000000001042.json   ← commit actions: add file, remove file, metaData, protocol
  00000000000000001043.json
  00000000000000001040.checkpoint.parquet   ← the full state at version 1040
  _last_checkpoint
```

Table state = the latest checkpoint + applying the JSON commits after it. Every N commits a new checkpoint is written so readers do not have to apply thousands of files.

| | Iceberg | Delta Lake |
|:-|:--------|:-----------|
| Structure | A tree (metadata → manifest list → manifests) | A linear log + checkpoints |
| Commit point | CAS of the pointer in the catalog | Atomic creation of the log file with the next number |
| Reuse | Manifests are shared between snapshots | A checkpoint is a full state snapshot |
| Planning at scale | Pruning manifests by partition ranges | Reading the checkpoint (Parquet, columns can be pruned) |

🗣️ "Both approaches yield the same thing — **a snapshot = an immutable list of files with statistics**. They differ in how they store history and where the atomicity point is. In an interview I would explain one in detail and show that I understand how the other differs."

> [!TIP]
> Hudi is the third popular format, historically focused on upserts and streaming writes (a timeline of actions, key indexes, copy-on-write and merge-on-read tables). The ideas are the same: immutable files + a log/metadata + an atomic commit.

---

## 9. Deep Dive 3: Atomic Commits and Concurrency

> 🎤 "There is no database server. How do two writers avoid corrupting the table?"

### Optimistic concurrency

```mermaid
sequenceDiagram
    participant W1 as Writer 1
    participant W2 as Writer 2
    participant C as Catalog
    participant S as Object storage
    W1->>C: Load table: current is v1043
    W2->>C: Load table: current is v1043
    W1->>S: Write data files, manifest, v1044-a.metadata.json
    W2->>S: Write data files, manifest, v1044-b.metadata.json
    W1->>C: CAS: if current is v1043, set v1044-a
    C-->>W1: OK, current is v1044-a
    W2->>C: CAS: if current is v1043, set v1044-b
    C-->>W2: Conflict: current is already v1044-a
    W2->>C: Load v1044-a, check for conflicts
    Note over W2: Added files to a different partition —<br/>no data conflict
    W2->>S: Write v1045.metadata.json on top of v1044-a<br/>(data files are reused)
    W2->>C: CAS: if current is v1044-a, set v1045
    C-->>W2: OK
```

1. The writer reads the current metadata (the base snapshot).
2. It writes data files and new metadata — this may take minutes.
3. It performs an **atomic CAS** of the pointer: "swap if the current one is still the base".
4. If someone got there first, it **checks for a conflict**, and if there is none it rebuilds only the metadata on top of the new snapshot and retries the CAS. Data files do not need to be rewritten.

### What counts as a conflict

| Writer 2's operation | What writer 1 did | Conflict? |
|:---------------------|:------------------|:----------|
| Adding files (append) | Anything | No — we just add our files |
| Overwriting partition X | Added files to partition X | Yes (under serializability) — we would erase their data |
| DELETE/UPDATE of files f1, f2 | Deleted or rewrote f1 | Yes — we depend on a file that no longer exists |
| DELETE/UPDATE by condition | Added files matching the condition | Under serializability — yes; under snapshot isolation — no |
| Compacting files f1..f10 | An UPDATE that rewrote f3 | Yes — compaction is abandoned and retried |

📘 **Serializability vs snapshot isolation.** Under serializable isolation the result must be as if commits ran one at a time: if an UPDATE of "all orders with status pending" competes with inserting a new pending order, that is a conflict. Under snapshot isolation the UPDATE is allowed to miss the concurrently inserted order. The formats let you choose the level per table or per operation.

### Where to get an atomic CAS

| Option | How |
|:-------|:----|
| **A catalog service** (REST, Nessie, Polaris, Glue, Hive Metastore) | A transactional database or a [coordination service](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md) stores the pointer and performs the CAS |
| **A conditional write to object storage** | "Create the object only if it does not exist yet" (put-if-absent): Delta creates `00…1044.json` — the second writer gets a rejection |
| **An external lock** | Before S3 had conditional writes, Delta used DynamoDB as a coordinator |

> [!IMPORTANT]
> Senior+ signal: correctness rests on **one** atomic operation, and everything else is immutable objects with unique names. That is why object storage's strong consistency ([4C · 01](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md#9-deep-dive-3-strong-consistency)) and an atomic put-if-absent matter so much: without them two writers could both "successfully" create version 1044.

### Commit frequency

One table, one pointer. If 100 streaming writers commit every second, most attempts conflict and retry. Solutions:
- **a single committer** per stream: parallel tasks write files and one coordinator commits (this is what the Flink sink does: files are written during a checkpoint, the commit happens after it, [exactly-once](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md#11-deep-dive-5-end-to-end-exactly-once));
- commit less often (once a minute, not once a second);
- separate tables for separate streams.

---

## 10. Deep Dive 4: Reading, Pruning and Partitioning

> 🎤 "A query for one day over a petabyte table. What does the engine read?"

### Planning

1. Catalog → the current metadata.json (or a snapshot for time travel).
2. Manifest list → discard manifests whose partition ranges do not overlap the filter.
3. Remaining manifests → discard files by partition and **column statistics** (min/max, nulls).
4. Get the list of files (and associated delete files) → distribute them across tasks.
5. Within files — prune row groups using Parquet statistics ([as in the columnar database](../02_Design%20a%20Columnar%20Analytics%20Database%20%28BigQuery-like%29/README.md#9-deep-dive-3-partitioning-clustering-and-pruning)).

Not a single LIST of data directories.

### Hidden partitioning (Iceberg)

In Hive, users see the partition column (`date_col`) and must filter on it, or they get a full scan. Iceberg stores a **transform**: `days(ts)`, `hours(ts)`, `bucket(16, id)`, `truncate(10, name)`. The user writes `WHERE ts >= '2026-12-01 10:00'`, and the planner works out which partitions match.

### Partition evolution

The data grew, and daily partitions became too large — we want hourly.

```
Snapshots before the change: files with spec 0 = days(ts)
After ALTER:                 new files with spec 1 = hours(ts)
Reading:                     each file knows its spec → the filter is applied to both
```

Old data is **not rewritten**. Each file in a manifest remembers which spec it was partitioned with, and the planner takes both into account. If desired, old data can be rewritten later by background compaction.

> [!WARNING]
> Partitioning can still hurt: partitions that are too small → many small files. For filters on high-cardinality columns, **sorting within files** (z-order / clustering during compaction) plus statistics is better than partitions.

---

## 11. Deep Dive 5: Schema Evolution

> 🎤 "How do you rename a column without rewriting a petabyte?"

### Column IDs

In Iceberg every column has a **permanent numeric ID**, recorded both in the table schema and in the Parquet files' metadata. Reads match columns **by ID**, not by name or position.

| Operation | How it works | Rewrite data? |
|:----------|:-------------|:--------------|
| Add a column | A new ID; old files lack it → read as NULL (or a default value) | No |
| Drop a column | The ID is removed from the schema; data in old files is ignored | No |
| Rename | The name changes, the ID stays | No |
| Widen a type | int → long, float → double, decimal(p) → decimal(p+k) | No |
| Narrow a type or change it incompatibly | Forbidden | — |
| Reorder | The order in the schema changes | No |

📘 **Why names and positions are dangerous.** Matching by name: drop the column `discount`, later add a new `discount` with a different meaning — old files "resurrect" the old values. Matching by position: dropping a column in the middle shifts all the ones after it. IDs rule out both mistakes. Delta Lake solves the same problem with column mapping mode (physical column names decoupled from logical ones).

### Schema control on write

- A write with an incompatible schema is rejected (enforcement).
- Explicit evolution on write is opt-in (`mergeSchema`): new columns are added, incompatible changes are an error.

---

## 12. Deep Dive 6: Row Changes, MERGE and CDC

> 🎤 "You need to update 10M rows an hour from a CDC stream. How do you do that on top of immutable files?"

### Two modes

| Mode | Write | Read | When |
|:-----|:------|:-----|:-----|
| **Copy-on-write (CoW)** | Every file containing changed rows is rewritten in full | Fast: just files | Rare large changes, many reads |
| **Merge-on-read (MoR)** | Only delete files and new row versions are written | Slower: deletes must be applied | Frequent small changes (CDC, streaming) |

Example: update 1 row in a 512 MB file. CoW — rewrite 512 MB. MoR — write a small delete file and a file with one new row.

### Kinds of deletes (Iceberg)

| Kind | What it stores | Pros | Cons |
|:-----|:---------------|:-----|:-----|
| **Position** | (file path, row number) | Cheap to apply | The writer must know where the row is (it has to read) |
| **Equality** | Key values: "delete rows where id = 42" | The writer does not read data — ideal for streams | The reader must compare every row against every delete — expensive until compacted |
| **Deletion vectors** | A bitmap of deleted positions per file (Delta DVs, Iceberg v3) | Compact, fast to apply | Requires engine support |

### MERGE

```
1. Find target rows: join the source (updates) with the table on the key
   — with statistics-based pruning: read only files that may contain the keys
2. For matches: delete the old versions (position deletes or rewrite the file), write new ones
3. For non-matches: insert
4. Atomic commit: new files + deletes in one snapshot
```

For MERGE to be cheap, the table must be **clustered by the key** (bucket(id) or sorting): then each key is looked up in few files.

### CDC

A change stream from an OLTP database (Debezium) → Flink → a MoR table with equality deletes on the primary key. Commits once a minute. Background compaction regularly turns equality deletes into position deletes or rewrites files — otherwise reads degrade.

### Reading changes

Snapshots let you ask "what changed between s1040 and s1043": which files were added and removed. This is an **incremental read** for downstream pipeline stages — without a full recomputation.

> [!WARNING]
> MoR shifts cost from writes to reads. If compaction falls behind, every query applies thousands of delete files and becomes many times slower. Monitoring "delete files per data file" is mandatory.

---

## 13. Deep Dive 7: Table Maintenance

> 🎤 "The table has been running for six months. What breaks if you do nothing?"

| Problem | Cause | Maintenance |
|:--------|:------|:------------|
| **Small files** | Streaming commits, many writers | **Compaction**: rewrite small files into large ones (~512 MB), sorting along the way (z-order) |
| **Accumulated deletes** | MoR | Compaction that applies the deletes |
| **Thousands of snapshots** | Every commit is a snapshot | **Snapshot expiry**: drop old snapshots and files referenced only by them |
| **Bloated manifests** | Many small manifests from frequent commits | **Manifest rewriting**: group by partition |
| **Orphans** | Crashed writes left files that never entered a snapshot | **Orphan removal**: files in storage absent from metadata, older than a threshold |
| **Old metadata.json files** | Every commit is a new file | Keep the last N |

📘 **Why orphan removal needs an age threshold.** A file missing from metadata may be (a) garbage from a crashed job or (b) a file from a write in progress that has not been committed yet. Only files older than the maximum write duration (say, 3 days) may be deleted — otherwise we delete the data of a commit that is about to happen.

### Compaction is a transaction too

Compaction reads files f1..f10, writes F, and commits "remove f1..f10, add F". If an UPDATE concurrently changed f3, the compaction commit conflicts and is retried. So:
- compaction runs per partition, in small groups;
- user writes take priority, compaction yields;
- in streaming tables, compact partitions that are no longer written to (yesterday's).

### GDPR and time travel

Deleting a row makes it invisible in the new snapshot, but **old snapshots and files still contain it**. Full deletion = DELETE → compaction that physically rewrites the files → expiring snapshots older than the retention period → removing old files. The time travel period must fit within the legal deletion deadline. An alternative is [crypto-shredding](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md#9-deep-dive-3-crypto-shredding) of sensitive columns.

---

## 14. Deep Dive 8: The Catalog, Access and Many Engines

### The catalog as a service

| Function | Why |
|:---------|:----|
| Namespaces and tables | Discovery |
| Atomic commit (CAS) | Transactions |
| Permissions on tables, columns, rows | Governance |
| **Credential vending** | The engine gets temporary access to this table's prefix only — no broad permissions on the whole store |
| Audit | Who read and changed what |
| Multi-table transactions (in some catalogs) | Atomic commit across several tables |

Iceberg's standardized **REST catalog** lets any engine work with any catalog through one protocol.

> [!WARNING]
> Permissions checked only in the engine can be bypassed by reading files directly from storage. A robust scheme: users have no direct bucket access, and engines receive temporary scoped credentials from the catalog after a permission check.

### Branches and tags

Snapshots are cheap pointers, so you can create **branches** (as in git): write data to an `audit` branch, check its quality, then atomically "merge" it into main — the write-audit-publish pattern. **Tags** pin snapshots for reproducibility (for example, the data a model was trained on).

### Many engines, one table

| Risk | Solution |
|:-----|:---------|
| Engines support different spec versions | A format version in the metadata, an engine refuses to write if it does not understand new features |
| Different conflict implementations | Shared spec rules for validation |
| Different formats (Iceberg vs Delta) | Compatibility layers: both formats' metadata over the same files (UniForm, XTable) |

### Compared with a closed warehouse

| | Closed warehouse ([Tier 3 · 02](../02_Design%20a%20Columnar%20Analytics%20Database%20%28BigQuery-like%29/README.md)) | Lakehouse |
|:-|:--------------------|:----------|
| Format | Internal | Open |
| Engines | One | Any |
| Metadata | Its own service | Files + a catalog |
| Optimizations | Deep, automatic | Must be configured and maintained |
| Lock-in | High | Low |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we defend |
|:---------|:-------------|:--------------|
| Listing directories to plan | Minutes per query | The file list in manifests |
| A job crashes midway | Partial data | Files are visible only after the commit |
| Two writers at once | Data loss | CAS + conflict checks |
| Storage without atomic put-if-absent | Two "successful" commits | A catalog service or an external lock |
| Frequent commits into one table | A retry storm | A single committer, commit less often |
| Small files | Slow reads, expensive metadata | Compaction |
| Accumulating equality deletes | Reads degrade | Regular compaction, monitoring |
| Thousands of snapshots | Bloated metadata, storage | Snapshot expiry |
| Orphan removal without a threshold | Deleted files of a write in progress | An age threshold |
| Renaming by name | Wrong data from old files | Column IDs |
| GDPR only logical | Data remains in old snapshots | Compaction + expiry + time travel period |
| Direct bucket access | Permissions bypassed | Credential vending by the catalog |

---

## 16. What Changes at 10x Scale

> 🎤 "10 PB per table and commits every few seconds?"

| Change | Why |
|:-------|:----|
| Metadata in a catalog service with plan caching | Reading manifests becomes the bottleneck |
| Deletion vectors instead of delete files | Faster delete application |
| Automatic maintenance as a service | Manual jobs cannot keep up |
| Buffering small commits in the catalog | The one-pointer limit |
| Multi-table transactions | Consistent changes to related tables |
| Acceleration services on top (caches, materialized views) | Interactivity |

---

## 17. Key Concepts and New Terms

### What is applied

| Concept | Where it is covered | How it is applied here |
|:--------|:--------------------|:-----------------------|
| Columnar format, pruning, delete vectors | [Tier 3 · 02](../02_Design%20a%20Columnar%20Analytics%20Database%20%28BigQuery-like%29/README.md) | Files and reads |
| Strong consistency, listing | [Tier 2 · 4C · 01](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | The basis of atomicity |
| CAS, coordination | [Tier 2 · 4C · 02](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md) | Committing in the catalog |
| Exactly-once, two-phase sink commit | [Tier 2 · 4F · 01](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) | Streaming writes |
| Crypto-shredding | [Tier 2 · 4I · 03](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md) | GDPR |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Lakehouse** | Open files + a table format with ACID |
| **Table format** | A metadata spec over files (Iceberg, Delta, Hudi) |
| **Snapshot** | An immutable list of files at commit time |
| **Manifest / manifest list** | Levels of Iceberg's metadata tree |
| **Delta log, checkpoint** | A linear commit history and a periodic full snapshot |
| **Optimistic concurrency** | Write without locks, check for conflicts at commit |
| **Put-if-absent** | A conditional object write as the atomic operation |
| **Hidden partitioning** | Partitions via column transforms |
| **Partition evolution** | Changing the partition scheme without rewriting |
| **Column IDs** | Matching columns by a permanent identifier |
| **CoW / MoR** | Rewrite the file vs write deletes |
| **Position / equality deletes** | Deleting by location vs by key value |
| **Compaction** | Merging small files and applying deletes |
| **Snapshot expiry** | Removing old versions |
| **Orphan files** | Files that never entered a snapshot |
| **Credential vending** | The catalog issuing temporary access to a table |
| **Write-audit-publish** | Write to a branch, validate, publish atomically |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you do time travel by time rather than by version?</b></summary>

Each snapshot in the metadata records its commit time. A query "as of T" picks the latest snapshot with time ≤ T. It works as long as the snapshot has not expired. For Delta — the commit log with timestamps.
</details>

<details>
<summary><b>How do you get exactly-once when writing from Flink?</b></summary>

Tasks write data files before the checkpoint and pass their list to a coordinator. After a successful checkpoint the coordinator commits a snapshot, recording the checkpoint ID in its properties. On restart it sees the last committed ID and does not commit twice — a two-phase sink commit.
</details>

<details>
<summary><b>How is a lakehouse better and worse than a closed warehouse?</b></summary>

Better: open formats, any engines (SQL, ML, streaming), no lock-in, cheap storage. Worse: more responsibility for maintenance (compaction, snapshots), fewer deep automatic optimizations, higher commit latency, frequent small changes cost more.
</details>

<details>
<summary><b>How do you change two tables atomically?</b></summary>

The base formats are atomic per table. Some catalogs provide multi-table transactions (Nessie — a catalog-level commit to a branch, atomic across many tables). Without that — the branch pattern or idempotent steps with version checks.
</details>

<details>
<summary><b>How do you choose a file size?</b></summary>

Too small — metadata and file-open overhead. Too large — worse parallelism and more expensive CoW rewrites. Typically 128 MB–1 GB, smaller for tables with frequent changes.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it is bad | ✅ How to do it right |
|:----------|:--------------|:---------------------|
| The source of truth is listing | Slow and not atomic | Metadata |
| Rename for atomicity in S3 | Copying, not atomic | Commit via a pointer |
| Locks for the duration of a write | Long writes block everyone | Optimistic concurrency |
| Redo the whole write on conflict | Expensive | Rebuild only the metadata |
| Matching columns by name | Mistakes on drop and rename | Column IDs |
| Partitions on high cardinality | Small files | Buckets, sorting |
| MoR without compaction | Read degradation | Regular compaction |
| Never expiring snapshots | Bloated metadata and storage | An expiry policy |
| Removing orphans immediately | Breaks writes in progress | An age threshold |
| Permissions only in the engine | Bypass via the bucket | Credential vending |
| Treating DELETE as enough for GDPR | Data in old snapshots | Compaction + expiry |

---

## 20. Cheat Sheet and Self-Check

### The 30-second answer

> Lakehouse = open files (Parquet) in object storage + a table format. The source of truth is metadata, not listing: 2M files take ~100 s to list, while manifests with statistics prune down to ~1 file. Iceberg: metadata.json (schemas, partition specs, snapshots) → manifest list → manifests (files + min/max) → data and delete files; Delta: a JSON log + checkpoints. Everything is immutable; a commit is an atomic CAS of the pointer in the catalog or a put-if-absent of the next log file. Optimistic concurrency: write files, on conflict check for overlap and rebuild only the metadata; serializability or snapshot isolation; frequent commits → a single committer. Reads: prune manifests and files by statistics, hidden partitioning via transforms, partition evolution without rewriting. Schema: column IDs — add/drop/rename/type widening without rewriting. Changes: CoW vs MoR, position and equality deletes and deletion vectors, MERGE with clustering by key, CDC from Debezium via Flink. Maintenance: compaction of small files, snapshot expiry, manifest rewriting, orphan removal with an age threshold; GDPR = DELETE + compaction + expiry. The catalog: REST, permissions, temporary credential vending, branches and tags (write-audit-publish), many engines.

### Self-check

- [ ] I can explain why Hive directories do not provide ACID
- [ ] I can draw Iceberg's metadata tree and the Delta log
- [ ] I can explain where a commit's atomicity point is
- [ ] I can walk through a conflict between two writers and the retry
- [ ] I can distinguish serializability from snapshot isolation
- [ ] I can describe query planning from manifests
- [ ] I can explain hidden partitioning and partition evolution
- [ ] I can explain schema evolution via column IDs
- [ ] I can compare CoW and MoR and the kinds of deletes
- [ ] I can list maintenance tasks and their risks
- [ ] I can explain full GDPR deletion in a lakehouse

### Further reading

- The Apache Iceberg specification (table spec, REST catalog spec)
- Armbrust et al., *Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores* (VLDB 2020)
- Armbrust et al., *Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics* (CIDR 2021)
- Apache Hudi documentation (timeline, copy-on-write and merge-on-read)
- Documentation on conditional writes in object stores (S3 conditional writes)
- The walkthrough [Tier 3 · 02](../02_Design%20a%20Columnar%20Analytics%20Database%20%28BigQuery-like%29/README.md) — the columnar format and query execution
