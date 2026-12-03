**English** | [Русский](README.ru.md)

# Tier 2 · 4C · 06. A Time-Series Store for Billions of Points per Second

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5–6 h
> **Key aspects:** the series-and-labels model, the high-cardinality problem, Gorilla compression (delta-of-delta and XOR), an in-memory head block and immutable blocks, an inverted index over labels, the query engine and aggregations, sharding ingestion, downsampling and storage tiers, late data and counter resets, comparison with columnar databases
> **Builds on:** [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md), [Tier 2 · 4C · 04 Wide-column](../04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md#9-deep-dive-3-compaction-and-amplification), [Tier 2 · 4C · 01 Object Storage](../01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md), [Tier 1 · 16 Top-K](../../../02_Tier%201%20Core%20Classic/16_Design%20Top-K%20or%20Leaderboard%20or%20Trending/README.md#7-deep-dive-2-sliding-windows-and-decay), [15-search-basics](../../../01_Fundamentals/15_Search%20basics/README.md)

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
4. [The Data Model and API](#4-the-data-model-and-api)
5. [High-Level Design](#5-high-level-design)
6. [Deep Dive 1: Cardinality](#6-deep-dive-1-cardinality)
7. [Deep Dive 2: Gorilla Compression](#7-deep-dive-2-gorilla-compression)
8. [Deep Dive 3: The Storage Layout — the Head Block and Blocks](#8-deep-dive-3-the-storage-layout--the-head-block-and-blocks)
9. [Deep Dive 4: The Label Index and Query Execution](#9-deep-dive-4-the-label-index-and-query-execution)
10. [Deep Dive 5: Ingesting a Billion Points per Second](#10-deep-dive-5-ingesting-a-billion-points-per-second)
11. [Deep Dive 6: Downsampling and Storage Tiers](#11-deep-dive-6-downsampling-and-storage-tiers)
12. [Deep Dive 7: Correctness — Late Data, Counters, Alerts](#12-deep-dive-7-correctness--late-data-counters-alerts)
13. [Deep Dive 8: When You Don't Need a TSDB](#13-deep-dive-8-when-you-dont-need-a-tsdb)
14. [Bottlenecks and Failure Scenarios](#14-bottlenecks-and-failure-scenarios)
15. [What Changes at 10x Scale](#15-what-changes-at-10x-scale)
16. [Key Concepts and New Terms](#16-key-concepts-and-new-terms)
17. [Variations and Follow-Up Questions](#17-variations-and-follow-up-questions)
18. [Common Mistakes](#18-common-mistakes)
19. [Cheat Sheet and Self-Check](#19-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Monitoring metrics are a special kind of data: points arrive **continuously** and almost always **in time order**, nobody modifies them, fresh data is needed instantly (alerts), and old data rarely and in aggregated form. A general-purpose database can't handle this load; specialized time-series databases (TSDBs) exploit these properties to store a point in ~1–2 bytes and answer queries over millions of series in a fraction of a second.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Exploiting the data's properties | Compression that accounts for regular intervals and smooth values |
| Indexing | An inverted index over labels |
| Modeling hazards | Cardinality explosions |
| Distributed ingestion | Sharding by series, in-memory replication |
| Tiered storage | Memory → object storage, downsampling |
| Distributed queries | Partial aggregations, caching immutable ranges |
| Correctness subtleties | Counter resets, late points, stale series |

> [!TIP]
> The key observation for the interview: **the system's cost is determined by the number of active series, not the number of points**. Each series is an index entry, an in-memory buffer and metadata. So cardinality is the first thing worth raising.

---

## 1. Problem Statement

> 🎤 "Design a metrics platform for a large company: services and servers send metrics, about a billion points per second in total. You need dashboards, alerts on fresh data, and trends over years."

**How it's used:**

```
A service exports:  http_requests_total{service="api", region="eu", status="500", pod="api-7f"} 18342
A dashboard:        sum by (region) (rate(http_requests_total{service="api", status="500"}[5m]))
                    over the last 6 hours, with a 30 s step
An alert:           every 30 s: if the error rate > 2% over 5 minutes — notify
A report:           average p99 latency by month over 3 years
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| The model and API | 4 min |
| High-level design | 6 min |
| Deep dives | 25–30 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many points? | ~1B per second | Sharded ingestion, compression |
| How many active series? | ~1B, one point per second on average | Memory and the index scale with series |
| Visibility latency? | Seconds — for alerts | Fresh data in memory |
| Retention? | Raw — 15 days, aggregates — years | Downsampling, storage tiers |
| Is losing points acceptable? | A few — yes; mass loss — no | In-memory replication or a log, but no strict transactions |
| Multi-tenancy? | Many teams with quotas | Per-tenant limits |
| A query language? | PromQL-like | Aggregations over labels and time |

### Functional requirements

1. Ingesting points for labeled series.
2. Queries by label selection and time range, with aggregations.
3. Alert rules and precomputed aggregates.
4. Storing raw data and aggregates at different resolutions.
5. Per-tenant quotas and cardinality limits.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Ingestion throughput | 1B points/s with headroom | Infrastructure growth |
| Visibility latency | ≤ ~10 s | Alerts |
| Query latency | < 1 s for dashboards over hours | On-call engineers' work |
| Availability | Higher than the observed systems | Monitoring is needed **precisely during outages** |
| Cost | Bytes per point, not dozens of bytes | Petabytes |

---

## 3. Capacity Estimates

⏱️ 4 min

```
An uncompressed point:   8 B time + 8 B value = 16 B
The uncompressed stream: 1B × 16 B = 16 GB/s ≈ 1.4 PB per day

With Gorilla compression: ~1.37 B per point (an estimate from Facebook's paper) → ~1.4 GB/s ≈ 118 TB per day
15 days of raw data:      ≈ 1.8 PB (× replication)

Hot data in memory (the last 2 hours):
                         1B series × 7,200 points × 1.37 B ≈ 10 TB of memory across the cluster

The series index:        1B series × ~200 B (labels) ≈ 200 GB
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Compression shrinks volume ~10× | Specialized encoding instead of general-purpose algorithms |
| Hot hours are tens of TB of memory | Hundreds of ingestion nodes; the last hours in memory |
| Series cost memory and index space | Cardinality limits are mandatory |
| Raw data is petabytes | Object storage, downsampling for long retention |

---

## 4. The Data Model and API

⏱️ 4 min

### A series

```
A series = a metric name + a set of labels
  http_requests_total{service="api", region="eu", status="500", pod="api-7f"}

Series ID = a hash of the sorted label set
The series' points: [(t1, v1), (t2, v2), …] — in ascending time order
```

| Metric type | Example | Characteristics |
|:------------|:--------|:----------------|
| A counter | Number of requests | Only grows; resets when the process restarts |
| A gauge | Memory, temperature | Goes up and down |
| A histogram | Latency by bucket | Several bucket series; quantiles computed at query time |

### API

```http
POST /api/v1/push           ← a batch: labeled series + points (compressed, protobuf)
GET  /api/v1/query_range?query=sum by (region)(rate(http_requests_total{status="500"}[5m]))
                        &start=…&end=…&step=30s
GET  /api/v1/series?match[]=http_requests_total{service="api"}
GET  /api/v1/label/pod/values
```

---

## 5. High-Level Design

⏱️ 6 min

```mermaid
flowchart LR
    A["📡 Agents and collectors<br/>in every cluster"] --> GW["🚪 Ingestion gateways<br/>validation, quotas,<br/>cardinality limits"]
    GW --> ING["🧠 Ingesters<br/>sharded by series ID,<br/>×3 replicas,<br/>an in-memory head block + WAL"]
    ING -->|"every 2 h:<br/>an immutable block"| OBJ[("🪣 Object storage<br/>blocks + indexes")]
    OBJ --> CMP["🗜️ Compactor<br/>merging blocks,<br/>downsampling, deletion"]
    CMP --> OBJ

    Q["🔍 Query frontend<br/>splitting by time,<br/>a results cache"] --> QR["Querier<br/>partial aggregations"]
    QR -->|"recent hours"| ING
    QR -->|"history"| SG["📦 Store gateways<br/>index and chunk caches"]
    SG --> OBJ
    RU["🚨 Ruler<br/>alerts and rules"] --> QR
```

🗣️ "An architecture in the spirit of Cortex / Thanos / Mimir:
- **gateways** validate data and apply quotas and **cardinality limits**;
- **ingesters** are sharded by series ID: they keep the last ~2 hours in memory (compressed), write a log, and each series is replicated to 3 ingesters;
- every 2 hours the head block becomes **an immutable block** (compressed data + a label index) and goes to **object storage**;
- **the compactor** merges blocks and builds lower-resolution aggregates;
- **queries** are split by time: recent data from the ingesters, history via store gateways from object storage; results for past ranges are cached;
- **the ruler** evaluates alerts and precomputed rules."

---

## 6. Deep Dive 1: Cardinality

> 🎤 "A team added a `user_id` label to the request metric. What happens?"

### A cardinality explosion

```
http_requests_total with labels:
  service (10) × endpoint (50) × status (5) × pod (100) = 250,000 series

Adding user_id (1,000,000 values):
  250,000 × 1,000,000 = 250,000,000,000 series 💥
```

📘 Every **new combination** of label values is a new series: an index entry, an in-memory buffer on an ingester (kilobytes), metadata. The number of points may barely grow — it's the number of series that grows, and that's what kills memory and the index.

### Protection

| Measure | How |
|:--------|:----|
| **A per-tenant active series limit** | The gateway rejects new series beyond the quota |
| A per-metric series limit | One bad metric doesn't eat the whole quota |
| **Forbidding unbounded labels** | user_id, request_id, the full URL, email — not labels |
| Aggregating at the agent | Drop unneeded labels before sending |
| Cardinality monitoring | The top metrics and labels by series count; an alert on sharp growth |
| A different store for high-cardinality data | Events and traces go to a columnar database (deep dive 8) |

### Series churn

📘 Even bounded cardinality is dangerous if series **change often**: every Kubernetes deploy creates new pods with new values of the `pod` label. Old series stop updating but live on in the head block until it closes — and forever in the block's index. High churn grows the index and memory just like high cardinality.

> [!IMPORTANT]
> **Senior+ signal:** name cardinality and series churn as **the main** constraints of a TSDB, and propose concrete product-level measures (quotas, forbidden labels) — not just storage-level ones.

---

## 7. Deep Dive 2: Gorilla Compression

> 🎤 "How do you store a point in 1–2 bytes instead of 16?"

📘 Facebook described the Gorilla system (2015), which compresses points to ~1.37 bytes on average, using two observations: points arrive at **regular** intervals, and neighboring points' values are **similar**.

### Time: delta-of-delta

```
Timestamps:            1000   1010   1020   1030   1041
Deltas:                       10     10     10     11
Delta of deltas:                     0      0      1

Encoding the delta of deltas:
  0          → 1 bit "0"
  small      → a 2-bit prefix + a 7-bit value
  larger     → longer prefixes

Regular collection (every 10 s) → almost every point costs 1 bit of time
```

### Values: XOR with the previous one

```
Value:  12.0  →  0x4028000000000000
Value:  12.0  →  0x4028000000000000
XOR        =     0x0000000000000000  → 1 bit "0" (the value didn't change)

Value:  24.0  →  0x4038000000000000
XOR with 12.0 =  0x0010000000000000  → many leading and trailing zeros
                                       → store only the "meaningful" bits in the middle
                                       + the zero counts (or nothing, if the window matches the previous one)
```

📘 **Why XOR works.** Close floating-point numbers share their sign, exponent and high mantissa bits — so XOR yields long runs of zeros. Only the differing bits are stored.

| Data property | The gain |
|:--------------|:---------|
| A regular interval | Time ≈ 1 bit per point |
| The value didn't change (common for gauges and rarely updated counters) | 1 bit |
| The value changed slightly | A dozen bits |
| Random values | Compress poorly — but they're rare in metrics |

| Trade-off | Explanation |
|:----------|:------------|
| Compression is streaming | To read a point in the middle of a chunk you must decompress the chunk from the start — so chunks are small (e.g. 120 points or 2 hours) |
| Append-only | Suits metrics; poor for retroactive edits |

---

## 8. Deep Dive 3: The Storage Layout — the Head Block and Blocks

> 🎤 "How do points travel from an ingester to long-term storage?"

📘 The Prometheus TSDB approach (and that of distributed systems built on it):

```mermaid
flowchart LR
    W["Points"] --> WAL["The log (WAL)"]
    W --> HEAD["The in-memory head block<br/>for each series —<br/>a compressed Gorilla chunk"]
    HEAD -->|"every 2 h"| BLK["An immutable 2 h block:<br/>chunks + a label index<br/>+ metadata"]
    BLK --> OBJ[("Object storage")]
    OBJ --> C["Compaction:<br/>2 h → 12 h → 24 h …"]
```

| Element | What it is |
|:--------|:-----------|
| **The head block** | The last ~2 hours: each series' compressed chunks and an in-memory index; accepts writes |
| **The WAL** | Rebuilding the head block after an ingester restart |
| **A block** | An immutable directory for a time range: chunk files, **an index** (labels → series → chunks), metadata |
| **Compaction** | Merging adjacent blocks into longer ones: fewer files and less index duplication; removing marked data |
| **Retention-based deletion** | A whole block at a time — no rewriting (like time-window compaction in [wide-column](../04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md#9-deep-dive-3-compaction-and-amplification)) |

| Why blocks by time | Explanation |
|:-------------------|:------------|
| A "last 6 hours" query reads only 3–4 blocks | Time-based pruning is free |
| Blocks are immutable | Easy to cache, replicate and keep in object storage |
| Deleting old data means deleting a directory | Cheap |

---

## 9. Deep Dive 4: The Label Index and Query Execution

> 🎤 "How do you execute `sum by (region)(rate(http_requests_total{service="api", status="500"}[5m]))`?"

### An inverted index

📘 As in a search engine ([15-search-basics](../../../01_Fundamentals/15_Search%20basics/README.md)): for each **label = value** pair, a sorted list of series IDs is stored (**a posting list**).

```
__name__="http_requests_total"  → [3, 7, 12, 18, 25, 31, 44, …]
service="api"                   → [3, 7, 9, 18, 31, …]
status="500"                    → [7, 18, 52, …]

Intersecting the sorted lists → [7, 18]
```

### The execution plan

```mermaid
flowchart TB
    Q["A query over 6 hours"] --> F["Query frontend:<br/>split into intervals<br/>(e.g. 2 hours each)"]
    F --> C{"The results cache<br/>for past intervals"}
    C -->|"miss"| QR["Querier"]
    QR --> I["Ingesters: the recent interval"]
    QR --> S["Store gateways: past blocks"]
    I & S --> P["Partial aggregation at the source:<br/>rate per series,<br/>sum by region"]
    P --> M["Merging the partial sums"]
```

| Technique | Why |
|:----------|:----|
| **Splitting by time** | Parallel execution; cache reuse |
| **A results cache** for past intervals | Past data is immutable — an interval computed once never needs recomputing |
| **Partial aggregation** at the source | Sums by `region` cross the network, not millions of points |
| Step alignment | Identical queries hit the cache |
| Query limits | Series count, point count, duration — one heavy query can't take the system down |

> [!WARNING]
> Quantiles (p99) can't be averaged across shards or time. Histograms store **per-bucket counters**; the buckets are summed, and the quantile is computed at the end — that's correct.

---

## 10. Deep Dive 5: Ingesting a Billion Points per Second

> 🎤 "How do you distribute ingestion and avoid losing data when an ingester fails?"

| Decision | How |
|:---------|:----|
| **Sharding by series ID** | A ring of ingesters (consistent hashing): all of a series' points go to the same ingesters → the series' chunk lives in one place |
| **×3 replication** | The gateway writes a point to 3 ingesters; success on 2 acknowledgments |
| An alternative | A log in Kafka as the source of truth, with ingesters consuming from it (simpler recovery) |
| **Batching** | Agents send batches of compressed points |
| Dedup for HA collectors | Two Prometheus copies for reliability send the same points → accept from one (electing a "leader" by the replica label) |
| Per-tenant limits | Ingestion rate, series, batch size |
| Backpressure | On overload — `429`; agents buffer and retry |

### Rebalancing the ring

📘 When an ingester is added, some series move to it. Their chunks for the current 2 hours stay on the old ingesters until the block closes — queries consult both. After the blocks are uploaded, the data is combined during compaction (duplicate points from replicas are removed).

---

## 11. Deep Dive 6: Downsampling and Storage Tiers

> 🎤 "Storing raw points every second for 3 years is too expensive. What do you do?"

### Lower-resolution aggregates

```
Raw:            a point per second
5-minute:       for every 5 minutes: min, max, sum, count, last
1-hour:         the same per hour

The average over any period = Σ sum / Σ count  (not an average of averages!)
```

| What to store in an aggregate | Why |
|:------------------------------|:----|
| **sum and count** | Allow a correct average over any larger period |
| min, max | Peaks aren't lost to smoothing |
| The last value (for counters) | Computing rate at coarse resolution |
| Histograms — buckets | Quantiles at coarse resolution |

### Storage tiers

| Tier | Data | Where | Retention |
|:-----|:-----|:------|:----------|
| Hot | The last 2 hours, raw | Ingesters' memory | Hours |
| Warm | Raw blocks | Object storage + an SSD cache on store gateways | 15 days |
| Cold | 5-minute aggregates | Object storage | A year |
| Archive | 1-hour aggregates | Object storage, a cheap class | Years |

| Decision | Why |
|:---------|:----|
| The query picks the resolution by range | A yearly chart is built from hourly aggregates, not 31B points |
| The compactor does the downsampling | A background job over immutable blocks |

---

## 12. Deep Dive 7: Correctness — Late Data, Counters, Alerts

> 🎤 "What correctness subtleties do metrics have?"

### Counter resets

```
A request counter:  100, 150, 200, [process restart] 5, 40, 90

A naive difference over the period: 90 − 100 = −10 ❌
rate() detects a decrease as a reset:
  before the reset: 200 − 100 = 100;  after: 90 (from zero) → 190 in total ✅
```

### Late and out-of-order points

| Situation | Solution |
|:----------|:---------|
| A point older than the series' last one | Classically rejected (compression only appends); modern systems accept it within a window (e.g. up to an hour) via a separate buffer |
| An agent buffered data during a network failure | A window for accepting late points |
| Clock skew | The collector sets the timestamp; NTP monitoring |

### Stale series

📘 A pod disappeared (a deploy) — its series stopped updating. A "current value" query shouldn't keep showing the dead pod's last value for another 5 minutes. The fix — **staleness markers**: when a target disappears, the collector writes a special value, and the series stops participating in queries.

### Alerts

| Decision | Why |
|:---------|:----|
| The ruler reads fresh data directly from the ingesters | Minimal delay |
| Alerts don't depend on query caches | Freshness matters more than speed |
| **Monitoring the monitoring** | A separate small independent system watching the main one (meta-monitoring) |
| An alert on **missing** data | A silent collection failure must be visible |

> [!TIP]
> A metrics platform must be **more reliable** than the systems it watches: during a major outage everyone opens dashboards at once. Hence isolation (its own cluster, its own dependencies) and protection against a flood of queries.

---

## 13. Deep Dive 8: When You Don't Need a TSDB

> 🎤 "Why not store all of this in ClickHouse? And how does a TSDB differ from a log store?"

| | A TSDB (Prometheus, Mimir, Gorilla, Monarch) | A columnar OLAP database (ClickHouse, Druid) |
|:-|:---------------------------------------------|:---------------------------------------------|
| Data | Numeric series with bounded cardinality | Wide events with many fields, high cardinality |
| Compression | ~1–2 B per point | Good, but usually more per point |
| Queries | Aggregations over labels and time, rate, quantiles | Arbitrary grouping by any field |
| High cardinality (user_id) | Poor | Good |
| Where | Infrastructure monitoring, alerts | Event analytics, "wide events", logs |

📘 Observability includes **metrics, logs and traces** (see [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md)). Logs and traces are high-cardinality events; columnar databases or specialized stores that index only labels (like Loki) suit them better than a TSDB.

### Well-known systems

| System | Characteristic |
|:-------|:---------------|
| **Gorilla** (Facebook) | XOR and delta-of-delta compression, the last ~26 h in memory |
| **Monarch** (Google) | A global in-memory monitoring system, a hierarchy of zones and aggregation |
| **M3** (Uber) | A distributed TSDB with aggregation at ingestion |
| **Prometheus + Thanos / Cortex / Mimir** | An open ecosystem: a local TSDB + long-term storage in object storage |

---

## 14. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A cardinality explosion | Ingester memory, the index | Limits, forbidden labels, cardinality monitoring |
| High series churn | A growing index | Limits, aggregation at the agent |
| An ingester fails | Losing fresh data | ×3 replication or a Kafka log, the WAL |
| A heavy query | Overloaded queriers | Limits, splitting, partial aggregations |
| A flood of dashboards during an outage | Query overload | A results cache, alert priority, isolation |
| A counter reset | Negative values | Reset handling in rate |
| Late points | Rejection or wrong order | A late-arrival window |
| An average from aggregates | A wrong result | Storing sum and count |
| A quantile of quantiles | A wrong result | Histograms with buckets |
| The platform itself fails | Blindness during an outage | Meta-monitoring, isolation |

---

## 15. What Changes at 10x Scale

> 🎤 "10 billion points per second?"

| Change | Why |
|:-------|:----|
| **Aggregation at ingestion** (as in M3, Monarch) | Store only the needed aggregates, not every raw series |
| **A hierarchy of regions** with local clusters | Data stays close to its source; global queries combine results |
| **Sampling** for low-priority metrics | Cost |
| **More aggressive storage tiers** | Petabytes of raw data |

---

## 16. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Metrics, logs, traces, SLOs | [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) | The system's purpose |
| Time-window compaction | [Tier 2 · 4C · 04](../04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md#9-deep-dive-3-compaction-and-amplification) | Blocks and retention-based deletion |
| Object storage | [Tier 2 · 4C · 01](../01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | Long-term blocks |
| Sliding windows | [Tier 1 · 16](../../../02_Tier%201%20Core%20Classic/16_Design%20Top-K%20or%20Leaderboard%20or%20Trending/README.md#7-deep-dive-2-sliding-windows-and-decay) | rate over a window |
| An inverted index | [15-search-basics](../../../01_Fundamentals/15_Search%20basics/README.md) | The label index |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **A series** | A metric name + a label set; a stream of points |
| **Cardinality** | The number of active series |
| **Series churn** | New series frequently replacing old ones |
| **Delta-of-delta** | Encoding time via the difference of differences |
| **XOR value compression** | Storing only the differing bits of neighboring values |
| **The head block** | The last hours in memory, accepting writes |
| **A block** | Immutable data for a time range, with an index |
| **A posting list** | A sorted list of series IDs for a label = value pair |
| **Partial aggregation** | Aggregating at the source before sending over the network |
| **Downsampling** | Lower-resolution aggregates for long retention |
| **A staleness marker** | A sign that a series has disappeared |
| **A counter reset** | A counter dropping to zero on a process restart |

---

## 17. Variations and Follow-Up Questions

<details>
<summary><b>Why not store metrics in Cassandra or Bigtable?</b></summary>

You can, and early systems did (row key = series + time interval). But a specialized TSDB wins thanks to metrics-specific compression (Gorilla), an inverted index over labels, and a query language with rate and quantiles. A wide-column database remains a good bottom storage layer for a custom TSDB.
</details>

<details>
<summary><b>Pull or push for collecting metrics?</b></summary>

Pull (Prometheus scraping targets) simplifies detecting "the target is down" and controlling load; push suits short-lived jobs and networks behind NAT. At scale they're often combined: local collectors scrape targets and push the data to central storage.
</details>

<details>
<summary><b>How do you compute latency quantiles across a whole cluster?</b></summary>

Store histograms (counters per latency bucket), sum the buckets across every instance, and compute the quantile from the summed histogram. Accuracy depends on the bucket boundaries; modern "native" histograms use exponential buckets for good accuracy and compact storage.
</details>

<details>
<summary><b>What if a team truly needs a metric per user_id?</b></summary>

That's not a metric but an event: send events with user_id to an analytical columnar database, and send aggregates to the TSDB (e.g. the number of active users via HyperLogLog, or per segment).
</details>

<details>
<summary><b>How do you monitor the monitoring system itself?</b></summary>

A separate small independent deployment (in another region, with its own dependencies) watches the main one's key indicators: ingestion latency, write errors, compactor lag, data freshness. Plus an external "heartbeat": a test metric whose absence triggers an alert.
</details>

---

## 18. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Labels with unbounded values | A cardinality explosion | Forbidding them, limits, events in a separate store |
| Sizing the system by point count | Series drive the cost | Count active series and churn |
| General-purpose compression | Several times worse | Gorilla: delta-of-delta and XOR |
| Keeping all raw data for years | Petabytes | Downsampling, storage tiers |
| An average of averages in aggregates | Wrong | sum and count |
| A quantile of quantiles | Wrong | Histograms |
| A counter difference ignoring resets | Negative values | rate with reset handling |
| Recomputing past intervals on every query | Unnecessary load | Caching immutable intervals |
| Sending raw points to the querier | Network and memory | Partial aggregation at the source |
| Monitoring sharing dependencies with the observed systems | Blindness during an outage | Isolation, meta-monitoring |

---

## 19. Cheat Sheet and Self-Check

### 30-second answer

> A TSDB's cost is set by active series (metric + labels), not points: per-tenant cardinality and churn limits, and forbidding labels like user_id. Gorilla compression: time — delta-of-delta (a regular interval ≈ 1 bit), values — XOR with the previous value (storing only the differing bits) → ~1.37 B per point instead of 16. Ingestion: gateways with quotas → ingesters sharded by series ID on a ring, ×3 replication (or Kafka), a head block of the last ~2 hours in memory + a WAL → every 2 hours an immutable block (chunks + an inverted label index) into object storage → the compactor merges blocks, deletes by retention a whole block at a time, and builds 5-minute and hourly aggregates (min, max, sum, count). A query: intersecting posting lists by label, splitting by time, caching immutable intervals, partial aggregation at ingesters and store gateways. Correctness: rate handles counter resets, staleness markers for vanished series, a window for late points, quantiles from histograms. Alerts run on fresh ingester data; meta-monitoring. High-cardinality events go to a columnar database.

### Self-check

- [ ] I can compute the stream, the compressed volume and the memory for hot data
- [ ] I can explain why cardinality drives cost, and give an example of an explosion
- [ ] I can explain series churn
- [ ] I can explain delta-of-delta and XOR compression with an example
- [ ] I can describe the head block, blocks and compaction
- [ ] I can execute a query via the inverted index and partial aggregations
- [ ] I can design sharded ingestion with replication
- [ ] I can design downsampling and explain why sum and count are needed
- [ ] I can explain counter resets, staleness markers and late points
- [ ] I can compare a TSDB with a columnar database

### Further reading

- Pelkonen et al., *Gorilla: A Fast, Scalable, In-Memory Time Series Database* (VLDB 2015)
- Adams et al., *Monarch: Google's Planet-Scale In-Memory Time Series Database* (VLDB 2020)
- Fabian Reinartz, *Writing a Time Series Database from Scratch* (2017) — the Prometheus TSDB design
- Grafana Mimir / Thanos / Cortex documentation — architecture
- Uber Engineering articles on M3
- The [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) topic
