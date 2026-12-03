**English** | [Русский](README.ru.md)

# Tier 2 · 4H · 02. A Log Aggregation Pipeline

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4 h
> **Key aspects:** collection agents (tailing files, multiline records, checkpoints, a disk buffer, backpressure), structured logs and linking to traces, processing (enrichment, redaction, sampling, metrics from logs), indexing strategies (a full-text index, a label index + scanning chunks, columnar storage), storage tiers and retention, the query engine, spikes during outages, multi-tenancy and privacy, cost
> **Builds on:** [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md#5-logs), [15-search-basics](../../../01_Fundamentals/15_Search%20basics/README.md#2-the-inverted-index) ([Lucene and Elasticsearch](../../../01_Fundamentals/15_Search%20basics/README.md#7-how-lucene-and-elasticsearch-work)), [Tier 2 · 4C · 01 Object Storage](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md), [09-messaging](../../../01_Fundamentals/09_Messaging/README.md), [Tier 2 · 4H · 01 Metrics](../01_Design%20a%20Metrics%20and%20Alerting%20System/README.md)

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
7. [Deep Dive 1: Collection Agents](#7-deep-dive-1-collection-agents)
8. [Deep Dive 2: Log Structure and Processing](#8-deep-dive-2-log-structure-and-processing)
9. [Deep Dive 3: Indexing Strategies](#9-deep-dive-3-indexing-strategies)
10. [Deep Dive 4: Storage Tiers and Retention](#10-deep-dive-4-storage-tiers-and-retention)
11. [Deep Dive 5: The Query Engine](#11-deep-dive-5-the-query-engine)
12. [Deep Dive 6: Reliability and Spikes](#12-deep-dive-6-reliability-and-spikes)
13. [Deep Dive 7: Multi-Tenancy, Security and Privacy](#13-deep-dive-7-multi-tenancy-security-and-privacy)
14. [Deep Dive 8: Cost and Operations](#14-deep-dive-8-cost-and-operations)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Logs are the most voluminous and most expensive observability signal. Each of hundreds of thousands of processes writes lines, and together that's tens of terabytes a day. An engineer during an outage wants to find "every checkout error containing timeout in the last hour" within seconds. The finance department wants it not to cost as much as a separate product. Lawyers want no passwords or card numbers in the logs.

The key choice in this problem is **how to index**: a full-text index over all the text gives fast search but doubles the cost of storage and ingestion; a minimal index is cheap, but finding a needle requires scanning gigabytes.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Collecting from a huge number of sources | Agents, buffers, checkpoints |
| Data pipelines | Kafka, processing, enrichment |
| Indexing trade-offs | A full-text index versus labels and scanning |
| Tiered storage | Hot, warm, archive |
| Distributed queries | Splitting by time, parallelism, limits |
| Resilience | Spikes during outages |
| Cost and privacy | Sampling, redaction, retention |

> [!TIP]
> A good opening: "First, the volume: **the cost of logs is determined by how much we ingest, index and store**. So the key decisions are what not to send at all, what to index, and what to simply store compressed and scan when needed."

---

## 1. Problem Statement

> 🎤 "Design a centralized logging system for a company: 5,000 services on 100,000 machines, about 50 TB of logs per day. Search over the last 7 days within seconds, retention of 30 days for investigations and a year for compliance."

**Scenarios:**

```
An outage: "every checkout ERROR containing 'timeout' in the last hour" → results in 2–3 seconds
A search by trace_id → every line from every service involved in the request
An auditor 8 months later: "access logs for payment data in March" → restored from the archive within hours
A card number accidentally ended up in the logs → it's masked before being stored
During an outage, log volume grew 10× → the system doesn't fall over or lose errors
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| API and data | 5 min |
| High-level design | 5 min |
| Deep dives | 22 min |
| Wrap-up | 5 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Volume? | ~50 TB per day uncompressed, peaks ×3 | Hundreds of MB to GB per second |
| Time to availability? | A line is searchable within ~10–30 s | Streaming ingestion |
| Search? | The last 7 days — within seconds; 30 days — within tens of seconds | Hot and warm storage |
| An archive? | A year for some logs (audit, payments) | Cold storage |
| Typical queries? | Filter by service, level, time + text; search by trace_id | Labels + text search |
| Format? | Mixed: JSON and plain text | Parsing and normalization |
| Sensitive data? | Passwords, card numbers and tokens must not be stored | Redaction |

### Functional requirements

1. Collecting logs from machines, containers and external sources.
2. Parsing, enrichment (service, pod, region), redaction.
3. Search by labels, time and text; a live tail.
4. Linking to traces via trace_id.
5. Storage by tier and retention; an archive with restoration.
6. Metrics and alerts from logs (basic).
7. Isolation and quotas per team.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Time to availability | ≤ 30 s | Investigating an ongoing outage |
| Search | Seconds over 7 days | Investigation speed |
| Ingestion reliability | No loss during spikes and storage failures | Logs are needed most during an outage |
| Cost | Minimal per GB | Huge volume |
| Privacy | Sensitive data isn't stored | The law and security |
| Impact on applications | The agent doesn't disturb the service | Collection mustn't take production down |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Volume:         50 TB per day → ~580 MB/s on average, peaks of ~1.7 GB/s
Lines:          at ~500 B per line → ~1.16M lines per second

Compression:    logs compress well (~10×) → ~5 TB per day
30 days:        ~150 TB of compressed data
A year of archive: ~1.8 PB of compressed data (if everything were kept) → archive only what's needed

A full-text index: comparable in size to the data itself
  → indexing everything = another ~5+ TB per day on expensive disks, plus a lot of CPU at ingestion
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A gigabyte per second at peak | Kafka as a buffer, horizontally scaled ingestion |
| Indexing all text is expensive | A label index for the main stream, a full index for a valuable minority |
| Hundreds of TB per month | Object storage, not SSDs |
| A year of archive is petabytes | Retention by log type, archiving only for compliance |

---

## 4. API

⏱️ 2 min

### Ingestion

```http
Agents send in batches (OTLP / a custom protocol), compressed:
POST /v1/logs
{ "resource": { "service": "checkout", "pod": "checkout-7f9c", "region": "eu-central" },
  "records": [
    { "ts": "2026-11-30T14:02:11.418Z", "level": "ERROR", "trace_id": "4bf92f…",
      "message": "payment provider timeout after 3000ms", "attributes": { "order_id": "A1042" } }
  ] }
```

### Queries

```
{service="checkout", level="ERROR", region="eu-central"} |= "timeout"           over the last hour
{service=~"checkout|payments"} | json | latency_ms > 2000                        over 15 minutes
{trace_id="4bf92f…"}                                                              every service
count_over_time({service="checkout", level="ERROR"}[1m])                          a metric from logs
```

---

## 5. Data Model

⏱️ 2 min

```
A log record:
  timestamp, service, host/pod, region, level, trace_id, span_id, message, attributes

A stream = a unique set of labels: {service, region, level, …}
A chunk = a compressed block of one stream's lines over a time span (e.g. 1–2 MB after compression)

The index:
  labels → streams → chunks (start and end time, a path in object storage)
  (+ optionally: a full-text index for selected logs)
```

| Decision | Why |
|:---------|:----|
| **Labels are low-cardinality** (service, region, level, environment) | The index stays small |
| trace_id, user_id, order_id are **not labels** but fields within the record | Otherwise millions of streams (the same problem as in [metrics](../01_Design%20a%20Metrics%20and%20Alerting%20System/README.md#8-deep-dive-2-the-pipeline-storage-and-cardinality)) |
| Chunks are compressed and immutable | Cheap to keep in object storage |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    APP["🧩 Services<br/>stdout / files"] --> AG["📥 A node agent:<br/>tailing, multiline,<br/>a disk buffer"]
    AG -->|"batches, compression"| K[["📨 Kafka<br/>a buffer"]]
    K --> PROC["⚙️ Processing:<br/>parsing, enrichment,<br/>redaction, sampling"]
    PROC --> ING["📝 Ingestion:<br/>streams → chunks,<br/>WAL, replication"]
    PROC -->|"metrics from logs"| MET["📈 Metrics"]
    ING --> IDX[("🗂️ The index<br/>labels → chunks")]
    ING -->|"flushing chunks"| OBJ[("🪣 Object storage<br/>warm → archive")]
    Q["🔍 The query frontend:<br/>splitting by time,<br/>limits, a cache"] --> QR["Query executors"]
    QR --> IDX & OBJ & ING
```

🗣️ "Key decisions:
- **an agent** on each node reads logs, joins multiline records, buffers to disk and sends in batches;
- **Kafka** smooths spikes and decouples collection from storage;
- **processing**: parsing, enriching with metadata, redacting sensitive data, sampling noisy logs, extracting metrics;
- **ingestion** groups lines into streams by labels and writes compressed chunks; **the index** covers labels only;
- chunks are flushed to **object storage**, and from there to the archive;
- **queries** are split by time and run in parallel, with fresh data taken from ingestion and older data from storage."

---

## 7. Deep Dive 1: Collection Agents

> 🎤 "How do you collect logs from 100,000 machines without disturbing the services?"

| Task | Solution |
|:-----|:---------|
| The source | Container stdout (files on the node), application files, the system journal |
| **Multiline records** | A Java stack trace is dozens of lines of one record → joining them by the pattern of a record's start |
| **Checkpoints** | The agent saves its position in each file → after a restart it continues with no loss or duplicates |
| File rotation | Tracking by file identity, not by name |
| **A disk buffer** | The receiver is unavailable → data accumulates locally rather than being lost |
| **Backpressure** | The buffer is full → the agent slows its reading (the file stays on disk) |
| Batching and compression | Fewer requests, less traffic |
| **Agent resource limits** | The agent's CPU and memory are capped — it mustn't take resources from the service |
| A per-service rate limit | One "chatty" service doesn't clog the whole node's channel |

📘 Popular agents: Fluent Bit, Vector, the OpenTelemetry Collector. In Kubernetes, the agent usually runs one per node and reads the logs of every pod on that node.

> [!WARNING]
> An agent without resource limits can, during a log spike, eat the node's CPU and memory and slow down the very service that's already in trouble. Limits and predictable behavior under overload are mandatory.

---

## 8. Deep Dive 2: Log Structure and Processing

> 🎤 "Logs are written in different formats. What do you do about that?"

### Structured logs

```
Unstructured:
  2026-11-30 14:02:11 ERROR payment provider timeout order=A1042 after 3000ms

Structured (JSON):
  {"ts":"2026-11-30T14:02:11.418Z","level":"ERROR","service":"checkout",
   "trace_id":"4bf92f…","msg":"payment provider timeout","order_id":"A1042","timeout_ms":3000}
```

| Decision | Why |
|:---------|:----|
| **Structured logs per a company standard** (shared fields) | Filtering by fields without regular expressions |
| **trace_id and span_id in every record** | Jumping from a log to a trace and back (see tracing) |
| Logging libraries with these fields by default | Uniformity without effort from teams |

### Processing in the pipeline

| Step | How |
|:-----|:----|
| Parsing | JSON; for text — patterns (grok-like) |
| **Enrichment** | Service, pod, namespace, region, version — from platform metadata |
| **Redaction** | Card numbers, tokens, passwords, emails — by patterns and field lists |
| Dropping | DEBUG in production, health checks, known noise |
| **Sampling** | Repetitive messages: keep, say, 1 in 100, marked with the rate |
| **Metrics from logs** | The error count per service is computed in the stream and sent as a metric — cheaper than searching logs every time |

> [!TIP]
> A rule: if a log line needs **an alert or a graph**, it's better turned into **a metric** at the processing stage or right in the code. Logs are for investigating specific events; metrics are for trends and alerts.

---

## 9. Deep Dive 3: Indexing Strategies

> 🎤 "How do you index 50 TB of logs a day so you can search quickly without going broke?"

| Strategy | How | Ingestion and storage | Search |
|:---------|:----|:----------------------|:-------|
| **A full-text index** (Elasticsearch, OpenSearch) | An inverted index over every word (see [15-search-basics](../../../01_Fundamentals/15_Search%20basics/README.md#2-the-inverted-index)) | Expensive: the index is comparable to the data, lots of CPU at ingestion, shards on SSD | Very fast search for any word |
| **A label index + scanning chunks** (Loki) | Only stream labels are indexed; the text sits in compressed chunks in object storage | Cheap: a small index, object storage | Filter by labels and time, then scan chunks in parallel — fast for narrow queries, slow for "a needle over a month" |
| **Columnar storage** (ClickHouse) | Fields are columns, with compression, skip indexes and token bloom filters | Medium: good compression | Fast aggregations and field filters, acceptable text search |

### How search works with a label index

```
Query: {service="checkout", level="ERROR"} |= "timeout" over the last hour

1. The index: labels → 12 streams (checkout × regions × ERROR)
2. Time: those streams over the hour → 60 chunks
3. In parallel: 60 executors download and decompress the chunks, searching for "timeout"
4. Merging and sorting by time
→ ~100 MB of compressed data scanned within a couple of seconds
```

### What to choose

| Logs | Strategy |
|:-----|:---------|
| The main application stream | A label index or columnar storage — cheap at huge volume |
| Security, audit, payments (a small share, needing fast search on any field) | A full-text index |
| Analytics over logs (distributions, aggregates) | Columnar storage |

> [!IMPORTANT]
> **Senior+ signal:** don't default to "Elasticsearch for everything"; explain that **a full index costs about as much as the data itself**, and propose a tiered scheme: a cheap label index for the bulk volume and a full index for a small, valuable part.

---

## 10. Deep Dive 4: Storage Tiers and Retention

> 🎤 "How do you keep 30 days and a year without going broke?"

| Tier | What | Where | Retention | Search speed |
|:-----|:-----|:------|:----------|:-------------|
| **Hot** | The last hours to days | Ingestion's memory and SSD, a cache | 1–3 days | Seconds |
| **Warm** | Up to 30 days | Object storage + a chunk cache on executors' SSDs | 30 days | Seconds to tens of seconds |
| **Archive** | Audit, payments, compliance | Cold object storage classes | A year or more | Restoring takes hours |

| Decision | Why |
|:---------|:----|
| **Retention by log type** | DEBUG — days, applications — 30 days, audit — a year+ |
| Retention by service and team | A team pays for what it keeps |
| Compacting small chunks | Small files are expensive to store and slow to read |
| Lifecycle rules in object storage | Automatic transition to a cold class and deletion (see [object storage](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md)) |
| Archive only what's required | A year of all logs is petabytes with no benefit |

---

## 11. Deep Dive 5: The Query Engine

> 🎤 "How do you run a query over 7 days of logs within seconds?"

| Mechanism | How |
|:----------|:----|
| **Time first** | Every query is bounded by time; without a range — rejected, or a default applies |
| Filtering by labels | Discarding unneeded streams via the index |
| **Splitting by time** | A 7-day query → 168 hourly subqueries run in parallel |
| Sharding by stream | Different executors take different chunks |
| A sorted merge | Merging the results by time |
| **Limits** | A maximum of lines in the response, bytes to scan, range duration — per tenant |
| A result cache | Repeated queries over past intervals (they don't change) |
| **A live tail** | Subscribing to a stream's new lines directly at ingestion |
| Linking to traces | From a log line — jumping to the trace by trace_id, and back |

```mermaid
flowchart LR
    U["A 7-day query"] --> F["The frontend:<br/>limits, a cache"]
    F --> S["Splitting into<br/>168 hourly subqueries"]
    S --> Q1["Executor 1"]
    S --> Q2["Executor 2"]
    S --> QN["Executor N"]
    Q1 & Q2 & QN -->|"index → chunks"| D[("The index + object<br/>storage + ingestion")]
    Q1 & Q2 & QN --> M["Merging by time"]
    M --> U
```

> [!WARNING]
> A query with no labels ("find the word error everywhere over a month") with a label index means scanning every chunk for a month — terabytes. You need scan limits, hints to the user, and, for such needs, a full-text index on the relevant share of logs.

---

## 12. Deep Dive 6: Reliability and Spikes

> 🎤 "During an outage, services start writing 10× more logs. How do you avoid losing exactly those?"

📘 Log volume grows precisely when something breaks: stack traces, retries, timeout errors. The logging system must withstand **spikes at the moment it's needed most**.

| Decision | How |
|:---------|:----|
| **Kafka as a buffer** | Ingestion can't keep up — data waits in Kafka (hours of headroom); latency grows, but nothing is lost |
| The agent's disk buffer | Temporary pipeline unavailability |
| **Prioritizing errors** | Under overload, DEBUG and INFO are dropped first, and ERRORs are kept |
| Per-service limits with sampling | A "chatty" service gets sampled rather than cut off entirely |
| Autoscaling ingestion | By Kafka lag |
| **A WAL and replication** at ingestion (e.g. 3 copies before flushing to storage) | An ingestion node failure doesn't lose recent lines |
| At-least-once + dedup by record ID | Retries after failures don't create duplicates |

### Monitoring the pipeline itself

| Metric | What it shows |
|:-------|:--------------|
| **Ingestion delay** (a line's time → searchable) | Freshness |
| Kafka lag | Whether ingestion keeps up |
| Dropped lines by reason | Where we lose data |
| Parse errors | Broken formats |
| Query latency and errors | The health of search |

---

## 13. Deep Dive 7: Multi-Tenancy, Security and Privacy

| Decision | Why |
|:---------|:----|
| **Tenants** = teams or namespaces | Isolating data and load |
| Quotas on ingestion and queries | One team doesn't clog the system |
| **Read permissions** by service and namespace | Not everyone sees the payment service's logs |
| **Redaction at the source and in the pipeline** | Sensitive data never reaches storage |
| Leak detection (scanning for card numbers, keys) | An alert to the team, deletion |
| Encryption at rest and in transit | Security |
| **Immutable audit logs** (WORM) | Regulatory requirements |

### Deleting personal data

📘 Chunks are immutable and compressed — deleting one user's lines is expensive (the chunks must be rewritten). So the main strategy is **not writing personal data to logs at all** (IDs instead of names and emails), short retention for logs that contain it, and, when needed, rewriting the affected chunks in the background.

---

## 14. Deep Dive 8: Cost and Operations

> 🎤 "The logging bill doubled over a quarter. What do you do?"

| Lever | Effect |
|:------|:-------|
| **Don't send what's unneeded** | Dropping DEBUG, health checks, repetitive noise — the cheapest byte is the one never ingested |
| Sampling repetitive messages | Less volume without losing signal |
| **Logs → metrics** | Counts and graphs are cheaper as metrics |
| A label index for the bulk volume | Indexing is the main cost |
| Retention by type | Less storage |
| Dynamic log levels | Enable DEBUG for one service during an investigation |
| **Cost attribution by team** | Teams see their volume and cost (showback) — an incentive to tidy up |

```
A report for the checkout team:
  ingestion 3.1 TB/day (12% of the company)
  41% of that is DEBUG "cache hit for key …"
  → disabling that line saves the team ~1.3 TB per day
```

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| An agent with no limits | Takes resources from the service | CPU and memory caps |
| The agent restarts | Lost or duplicated lines | Checkpoints |
| Stack traces split into lines | Unreadable records | Joining multiline records |
| The pipeline is unavailable | Lost logs | A disk buffer, Kafka |
| A spike during an outage | Losing the needed logs | Kafka, prioritizing ERROR, sampling |
| trace_id as a label | A stream and index explosion | Fields, not labels |
| A full index on everything | Double the cost | A label index + a full one for a small share |
| A label-less query over a month | Scanning terabytes | Limits and hints |
| A card number in the logs | A compliance violation | Redaction, scanning |
| A year of all logs in the archive | Petabytes | Retention by type |
| An ingestion node fails | Losing fresh lines | A WAL and replication |

---

## 16. What Changes at 10x Scale

> 🎤 "500 TB of logs per day?"

| Change | Why |
|:-------|:----|
| Processing and aggregation closer to the source (in agents) | Less traffic |
| Mandatory sampling for high-volume services | Cost |
| Regional logging clusters with federated search | Cross-region traffic and residency |
| More logs → metrics and traces | Cheaper for routine questions |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Logging basics | [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) | The basis |
| The inverted index, Elasticsearch | [15-search-basics](../../../01_Fundamentals/15_Search%20basics/README.md) | The full-text strategy |
| Object storage, lifecycle | [Tier 2 · 4C · 01](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | Chunks and the archive |
| Kafka, backpressure | [09-messaging](../../../01_Fundamentals/09_Messaging/README.md) | The buffer |
| Cardinality, metrics | [Tier 2 · 4H · 01](../01_Design%20a%20Metrics%20and%20Alerting%20System/README.md) | Labels and metrics from logs |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **A collection agent** | A process on a node that reads and ships logs |
| **A multiline record** | A stack trace as one record |
| **A checkpoint** | A read position for continuing without loss |
| **A structured log** | A record with fields (JSON) |
| **A stream and a chunk** | A set of labels, and a compressed block of lines |
| **A label index** | Only labels are indexed; text is scanned |
| **A full-text index** | An index over every word |
| **Storage tiers** | Hot, warm, archive |
| **Splitting a query by time** | Parallel subqueries |
| **A live tail** | A real-time stream of new lines |
| **Logs → metrics** | Counting in the pipeline instead of searching |
| **Showback** | Reporting teams' costs |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does Loki differ from Elasticsearch?</b></summary>

Elasticsearch indexes all the text — fast search for any word, but expensive ingestion and storage. Loki indexes only labels, storing the text as compressed chunks in object storage and scanning them at query time — several times cheaper, but searching a large range without good labels is slow.
</details>

<details>
<summary><b>How do you collect logs from mobile apps and browsers?</b></summary>

Through a separate ingestion endpoint with authentication and limits, in batches from the device (like analytics events — see [clickstream](../../F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md#7-deep-dive-1-collecting-events)), with strict sampling and redaction. Crash reports — via a separate system that groups by stack.
</details>

<details>
<summary><b>How do you set up alerts on logs?</b></summary>

A rule that regularly counts matches (e.g. `count_over_time` over ERRORs containing some text) and compares against a threshold. At scale it's cheaper to turn the needed events into metrics at the processing stage and alert on those metrics.
</details>

<details>
<summary><b>Should audit logs be stored separately?</b></summary>

Yes: they have different requirements — immutability, long retention, strict access, completeness (no sampling). A separate stream in the pipeline, routed into WORM storage and, if needed, a full-text index.
</details>

<details>
<summary><b>How do you connect logs, metrics and traces?</b></summary>

Shared IDs and labels: trace_id and span_id in logs, the same service and environment names across every signal, and links to traces from examples in metrics (exemplars). Then you can go from a graph to a trace, and from a trace to a specific request's logs.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Unstructured logs | Search only by regular expressions | JSON with standard fields |
| No trace_id in logs | Can't link to traces | trace_id in every record |
| High-cardinality values in labels | An index explosion | Fields within the record |
| A full-text index on everything | Double the cost | A tiered scheme |
| An agent without a disk buffer | Losses during failures | A buffer and backpressure |
| Sending straight to storage with no buffer | Losses during spikes | Kafka |
| The same retention for every log | Overpaying | Retention by type |
| Passwords and card numbers in logs | Violations | Redaction at the source |
| Graphs and alerts via log searches | Expensive and slow | Logs → metrics |
| No cost attribution by team | Volume only grows | Showback |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> 50 TB per day ≈ 580 MB/s, peaks of ~1.7 GB/s, ~1.16M lines/s; ~10× compression → ~5 TB per day, 150 TB over 30 days. Node agents: tailing files and stdout, joining multiline records, checkpoints, a disk buffer, backpressure, resource and rate limits. Kafka buffers spikes. Processing: structured logs with standard fields and trace_id, enrichment with metadata, redaction, dropping and sampling noise, metrics from logs. Indexing: only low-cardinality labels (service, region, level) → streams → compressed chunks in object storage, with search = filtering by labels and time + scanning chunks in parallel; a full index (Elasticsearch) only for a valuable share (audit, security), because it costs about as much as the data itself; columnar storage for analytics. Tiers: hot (days), warm (30 days in object storage with a cache), archive (a year, only for compliance). Queries: time first, splitting into hourly subqueries, parallel executors, scan limits, a cache, a live tail. Spikes during outages: Kafka, prioritizing ERROR, sampling, a WAL and replicated ingestion. Permissions by namespace, WORM for audit, showback of costs.

### Self-check

- [ ] I can compute log volume and throughput
- [ ] I can design a collection agent with no loss and no harm to the service
- [ ] I can explain the benefits of structured logs and trace_id
- [ ] I can describe the processing steps in the pipeline
- [ ] I can compare a full-text index, a label index and columnar storage
- [ ] I can explain what mustn't be a label
- [ ] I can design storage tiers and retention
- [ ] I can describe executing a query over 7 days
- [ ] I can protect the system from spikes during outages
- [ ] I can reduce the cost of logs

### Further reading

- Grafana Loki documentation: architecture, labels and chunks
- Elasticsearch / OpenSearch documentation: indexes, shards, lifecycle management (ILM)
- Fluent Bit, Vector, OpenTelemetry Collector documentation (logs)
- Uber Engineering articles on moving logs to ClickHouse
- The [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) topic
