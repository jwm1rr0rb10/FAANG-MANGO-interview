**English** | [Русский](README.ru.md)

# Tier 2 · 4F · 01. A Stream Processing Pipeline (like Flink)

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5–6 h
> **Key aspects:** the dataflow graph and parallelism, repartitioning by key and hot keys, event time and watermarks, windows and triggers, state and state backends, distributed snapshots on barriers (aligned and unaligned checkpoints), end-to-end exactly-once (two-phase commit in the sink), backpressure, scaling via key groups, savepoints and job upgrades, stream joins, operating the platform
> **Builds on:** [Tier 1 · 17 Ad Click Aggregator](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md#8-deep-dive-2-end-to-end-exactly-once) (exactly-once and [windows](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md#9-deep-dive-3-event-time-windows-and-lateness)), [09-messaging](../../../01_Fundamentals/09_Messaging/README.md#10-backpressure-and-flow-control), [Tier 2 · 4E · 08 Feature Store](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/08_Design%20a%20Feature%20Store/README.md#11-deep-dive-5-streaming-aggregations-at-scale), [Tier 2 · 4C · 04 Wide-column](../../C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md#7-deep-dive-1-the-lsm-write-path) (RocksDB is an LSM), [08-consensus](../../../01_Fundamentals/08_Consensus/README.md)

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
7. [Deep Dive 1: The Dataflow Graph and Parallelism](#7-deep-dive-1-the-dataflow-graph-and-parallelism)
8. [Deep Dive 2: Time and Watermarks](#8-deep-dive-2-time-and-watermarks)
9. [Deep Dive 3: Windows, Triggers and State](#9-deep-dive-3-windows-triggers-and-state)
10. [Deep Dive 4: Checkpoints on Barriers](#10-deep-dive-4-checkpoints-on-barriers)
11. [Deep Dive 5: End-to-End Exactly-Once](#11-deep-dive-5-end-to-end-exactly-once)
12. [Deep Dive 6: Backpressure](#12-deep-dive-6-backpressure)
13. [Deep Dive 7: Scaling, Upgrades and Savepoints](#13-deep-dive-7-scaling-upgrades-and-savepoints)
14. [Deep Dive 8: Stream Joins and Operating the Platform](#14-deep-dive-8-stream-joins-and-operating-the-platform)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In [the click aggregator](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md) and [the feature store](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/08_Design%20a%20Feature%20Store/README.md) we used stream processing as a ready-made tool. Here you need to understand **how the engine itself works**: how it splits work across hundreds of machines, understands time, stores terabytes of state, survives failures without losing or duplicating results, and changes scale without losing state.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Distributed computing | An operator graph, parallelism, repartitioning |
| Time in distributed systems | Event time, watermarks, lateness |
| State at scale | State backends, TTLs, terabytes |
| Fault tolerance | Distributed snapshots, recovery |
| Delivery semantics | Exactly-once from source to sink |
| Flow control | Backpressure |
| Operations | Scaling, upgrades, monitoring |

> [!TIP]
> The engine's key idea in one sentence: "**A replayable source + a consistent state snapshot + a transactional or idempotent sink = exactly-once.**" Almost every deep dive is about implementing one of those three parts.

---

## 1. Problem Statement

> 🎤 "Design a stream processing engine and platform like Apache Flink: teams write jobs (per-minute click aggregations, anti-fraud features, user sessions), and the engine processes ~10 million events per second with seconds of latency and an exactly-once guarantee."

**An example job:**

```
Source:     the Kafka topic clicks (10M events/s)
Logic:      for each ad — the number of clicks in each minute (by event time),
            with late clicks (up to 1 hour) updating the result
Sink:       the Kafka topic ad_clicks_per_minute → dashboards and billing
Guarantee:  each click is counted exactly once, even with failures
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| API and the model | 6 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Load? | ~10M events/s, ~1 KB each | ~10 GB/s, hundreds of parallel tasks |
| Latency? | Results within seconds | Stream processing, not batch |
| State? | Up to terabytes (per-key aggregates, joins) | An on-disk state backend |
| Guarantee? | Exactly-once for results | Snapshots + a transactional sink |
| Lateness? | Up to 1 hour | Watermarks and allowed lateness |
| Recovery? | A minute after a failure | Frequent checkpoints, fast restarts |
| Changes? | Updating job code and scale without losing state | Savepoints, key groups |
| Sources and sinks? | Kafka, databases, object storage | Connectors with different guarantees |

### Functional requirements

1. An API for jobs (programmatic and SQL): sources, transformations, windows, joins, sinks.
2. Processing by event time, watermarks, late events.
3. Per-key state with TTLs.
4. Checkpoints and recovery.
5. Exactly-once with supporting sinks.
6. Scaling and upgrading jobs while preserving state.
7. A platform for many teams: launching, monitoring, alerts.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Throughput | 10M events/s, scaling linearly | Scale |
| Latency | Seconds from event to result | Dashboards, anti-fraud |
| Correctness | Exactly-once, correct event-time windows | Billing |
| Recovery | ≤ ~1 minute | Fresh results |
| State | Terabytes | Long windows, joins |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Input:             10M events/s × 1 KB = 10 GB/s
Parallelism:       one parallel task ~50,000 events/s on a simple aggregation
                   → ~200 parallel instances per operator (more for heavy ones)
State:             1B keys × ~1 KB ≈ 1 TB → RocksDB on local SSDs
Checkpoints:       every 30–60 s; a full 1 TB snapshot is too heavy →
                   incremental ones: only new files with changes are uploaded
Repartitioning:    keyBy sends almost every event over the network → 10 GB/s of network exchange
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Hundreds of parallel tasks | Splitting the graph into subtasks, distributing them across workers |
| A terabyte of state | An on-disk backend (RocksDB), incremental snapshots |
| Frequent checkpoints | Asynchronous, not halting processing |
| Huge network exchange | Efficient buffers, compression, local pre-aggregation |

---

## 4. API

⏱️ 3 min

### The programmatic API

```java
DataStream<Click> clicks = env.fromSource(
    KafkaSource.of("clicks"),
    WatermarkStrategy.<Click>forBoundedOutOfOrderness(Duration.ofSeconds(10))
        .withTimestampAssigner((c, ts) -> c.eventTime)
        .withIdleness(Duration.ofMinutes(1)),
    "clicks");

clicks
    .keyBy(c -> c.adId)
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .allowedLateness(Time.hours(1))
    .sideOutputLateData(tooLateTag)
    .aggregate(new CountAgg())
    .sinkTo(KafkaSink.exactlyOnce("ad_clicks_per_minute"));
```

### SQL

```sql
SELECT ad_id, window_start, COUNT(*) AS clicks
FROM TABLE(TUMBLE(TABLE clicks, DESCRIPTOR(event_time), INTERVAL '1' MINUTE))
GROUP BY ad_id, window_start, window_end;
```

---

## 5. The Execution Model

⏱️ 3 min

```
The logical graph (job graph):   Source → keyBy → Window/aggregate → Sink
The physical graph (execution graph): each operator × parallelism = subtasks
  Source ×100 (by the number of Kafka partitions) → Window ×200 → Sink ×50

Workers (TaskManagers): slots for subtasks, local state
The coordinator (JobManager): scheduling, coordinating checkpoints, recovery
Checkpoint storage: object storage
```

| Component | Role |
|:----------|:-----|
| **The job coordinator** | Builds the physical graph, hands out subtasks, coordinates checkpoints, restarts on failures; fault-tolerant through leader election (ZooKeeper / Kubernetes) |
| **Workers** | Run subtasks, keep state locally, exchange data over the network |
| **The state backend** | In memory (fast, bounded by memory) or RocksDB (terabytes on disk) |
| **Checkpoint storage** | Object storage for snapshots |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    K[["📨 Kafka<br/>100 partitions"]] --> S["Sources ×100<br/>(offsets in the snapshot)"]
    S -->|"keyBy(ad_id)<br/>repartitioning"| W["Windows / aggregates ×200<br/>state in RocksDB"]
    W --> SK["Sinks ×50<br/>(Kafka transactions)"]
    SK --> OUT[["📨 Kafka<br/>results"]]

    JM["🧭 The coordinator<br/>(JobManager, leader)"] -.->|"checkpoint barriers"| S
    W -.->|"asynchronous snapshots"| CK[("🪣 Object storage<br/>checkpoints")]
    S -.-> CK
    SK -.-> CK
    ZK[("🔒 ZooKeeper / K8s<br/>leader election")] -.-> JM
```

🗣️ "Key decisions:
- **sources** read Kafka partitions and record offsets — the source is **replayable**;
- **keyBy** repartitions events so all of a key's events land in one subtask — where its state lives;
- **window operators** keep state in RocksDB on local SSDs;
- **the coordinator** periodically triggers **a barrier checkpoint**: state and offset snapshots are written asynchronously to object storage;
- **the sink** writes results in Kafka transactions committed when the checkpoint completes — exactly-once;
- the coordinator is fault-tolerant via leader election."

---

## 7. Deep Dive 1: The Dataflow Graph and Parallelism

> 🎤 "How is a job spread across hundreds of machines?"

### Ways of passing data between operators

| Method | How | When |
|:-------|:----|:-----|
| **Forward** | Subtask i → subtask i, with no network (if in one chain) | map, filter after the source |
| **By key** (keyBy, hash) | The key's hash → a subtask | Aggregates, windows, per-key state |
| Broadcast | Each event to every subtask | Rules, reference data |
| Rebalance | Round-robin | Evening out skew without a key |

📘 **Operator chaining**: consecutive operators with forward passing are merged into one task — no serialization or network between them.

### Hot keys

```
One ad gets 20% of all clicks → its subtask receives 2M events/s
The other 199 subtasks are half idle → the whole graph is capped by one subtask
```

| Solution | How |
|:---------|:----|
| **Two-phase aggregation** | First a local partial sum in each subtask before repartitioning (or by key + a random salt), then combining the partial sums by the real key |
| Salting the key | `ad_id + random(0..15)` → 16 subtasks compute parts, then a second stage adds them up |
| Mini-batches | Accumulating in memory before updating state |

> [!IMPORTANT]
> **Senior+ signal:** notice that a streaming job runs at the speed of **its busiest subtask**, and propose two-phase aggregation for hot keys.

---

## 8. Deep Dive 2: Time and Watermarks

> 🎤 "Clicks arrive late and out of order. How do you count 'clicks in the 12:00 minute'?"

### Three kinds of time

| Time | What it is | The problem |
|:-----|:-----------|:------------|
| **Event time** | When the click happened (on the device) | Events arrive out of order and late |
| Ingestion time | When the event entered the system | Depends on network delays |
| Processing time | When the operator processed it | Depends on load and failures — results aren't reproducible |

📘 Correct, reproducible results use **event time**: reprocessing the same data gives the same result.

### A watermark

📘 **A watermark** with timestamp T asserts "there will be (almost) no more events earlier than T". On receiving a watermark ≥ 12:01, an operator can close the window [12:00, 12:01) and emit the result.

```
Generation at the source: watermark = the maximum event time seen − the allowed out-of-orderness (10 s)

Events seen with times: 12:00:05, 12:00:42, 12:00:31, 12:01:08
→ watermark = 12:01:08 − 10 s = 12:00:58 → the 12:00 window is still open
12:01:15 arrives → watermark = 12:01:05 ≥ 12:01 → the window [12:00, 12:01) closes, and the result is emitted
```

### Propagation

| Rule | Why |
|:-----|:----|
| An operator's watermark = **the minimum** of all its inputs' watermarks | A window can't close while any input may still send old events |
| **Idle partitions** | A partition with no events doesn't advance the watermark → the whole graph stalls; idleness detection excludes it from the minimum |

### Late events

| Lateness | Handling |
|:---------|:---------|
| Before the watermark | Normal processing |
| After the window closed, within the **allowed lateness** (1 h) | The window is recomputed and an **updated** result is emitted |
| Later than allowed | A side output — into a separate stream for reconciliation |

📘 The trade-off: small out-of-orderness — fast results but more late events; large — fewer late events but higher latency. More on windows and lateness from the product side in [the click aggregator](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md#9-deep-dive-3-event-time-windows-and-lateness).

---

## 9. Deep Dive 3: Windows, Triggers and State

> 🎤 "What kinds of windows are there, and where is their state kept?"

### Windows

| Window | Example | Characteristic |
|:-------|:--------|:---------------|
| **Tumbling** | Clicks per minute | An event belongs to one window |
| **Sliding** | Over the last 10 minutes, updated every minute | An event belongs to 10 windows → keep per-minute partial aggregates and sum them |
| **Session** | A user's session until 30 minutes of inactivity | Windows merge as events arrive; boundaries aren't known in advance |
| Global + a custom trigger | "Every 1,000 events" | Complete freedom |

### Triggers

| Trigger | Why |
|:--------|:----|
| On the watermark (the default) | The final result |
| **Early firings** (every 10 s) | Preliminary results for dashboards before the window closes |
| On late events | Updated results |

### State

| Type | Example |
|:-----|:--------|
| A value | A counter per key |
| A list | A session's events |
| A map | Features per key |
| Window state | A partial aggregate for each open window |

| Decision | Why |
|:---------|:----|
| **A state TTL** | Keys not seen for N days are deleted — otherwise state grows forever |
| An **in-memory** backend | Minimal latency, but bounded by memory, with long garbage collection pauses |
| **RocksDB** | Terabytes on a local SSD, an LSM tree (see [wide-column](../../C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md#7-deep-dive-1-the-lsm-write-path)); the cost is serialization on every access |
| State kept **locally** in the subtask | Access without the network — a key property of stream processors |

---

## 10. Deep Dive 4: Checkpoints on Barriers

> 🎤 "How do you take a consistent snapshot of 200 subtasks' state without stopping the stream?"

### The problem

📘 You need a snapshot in which the state of **every** operator corresponds to processing **the same** prefix of the input. Stopping the whole stream to take a snapshot means idling for seconds every 30 s. Snapshotting operators at different moments yields an inconsistent state (one operator has already counted an event, another hasn't yet).

### Barriers

📘 Flink uses asynchronous snapshots on **barriers** — a variant of the Chandy–Lamport distributed snapshot algorithm. The coordinator injects special marker barriers into the stream; they travel with the data and divide the stream into "before the checkpoint" and "after".

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant S as Sources
    participant W as Window operator
    participant K as Sink
    participant ST as Storage

    C->>S: Start checkpoint 42
    S->>S: Record the Kafka offsets
    S->>W: Barrier 42 (in the stream, after all the "before" events)
    Note over W: Alignment: wait for barrier 42<br/>from ALL inputs, buffering inputs<br/>where the barrier already arrived
    W->>W: Snapshot the state (asynchronously)
    W->>K: Barrier 42
    K->>K: Pre-commit the transaction
    S-->>C: Done
    W-->>C: Done
    K-->>C: Done
    C->>ST: Checkpoint 42 complete
    C->>K: Commit the transactions
```

| Property | Why it matters |
|:---------|:---------------|
| Barriers travel **in the stream** | Everything before the barrier is in the snapshot; everything after isn't |
| **Alignment** on operators with several inputs | Otherwise some "post-checkpoint" events would land in the snapshot |
| **Asynchronous** snapshot writes | Processing continues; state is captured by copy-on-write or a RocksDB snapshot |
| Source offsets in the snapshot | On recovery, reading starts exactly from them |

### Unaligned checkpoints

📘 Under backpressure, a barrier sits in queues for a long time, and alignment delays the checkpoint by minutes. **An unaligned** checkpoint lets the barrier "overtake" buffered data, while the data "in flight" itself is saved into the snapshot. The checkpoint is fast, but the snapshot is larger.

### Incremental checkpoints

📘 RocksDB keeps data in immutable SST files. An incremental checkpoint uploads **only the new files** since the last snapshot — with terabytes of state that's gigabytes, not a terabyte.

### Recovery

```
A worker fails → the coordinator:
1. Stops all subtasks (or the affected region)
2. Loads the state of the last completed checkpoint
3. Resets the sources to the saved offsets
4. Resumes processing → events after the checkpoint are processed again,
   but state was rolled back — the result is as if the failure never happened
```

---

## 11. Deep Dive 5: End-to-End Exactly-Once

> 🎤 "State is restored, but events after the checkpoint were processed twice. Will the sink get duplicates?"

### Three parts

| Part | How it's ensured |
|:-----|:-----------------|
| **A replayable source** | Kafka with saved offsets — can be read again |
| **Consistent state** | Barrier checkpoints — rolling back to the snapshot |
| **A sink with no duplicates** | Idempotent or transactional |

### Sinks

| Option | How | Trade-off |
|:-------|:----|:----------|
| **Idempotent** | Writing by key (ad + window) with overwrites: a repeat gives the same result | Needs a sink with upserts; intermediate values may be visible |
| **Transactional (two-phase commit)** | Writing in a transaction; pre-committing on the barrier; committing when the checkpoint completes | Results are visible only after the checkpoint → latency = the checkpoint interval |

```
Kafka transactions:
  between checkpoints 41 and 42: the sink writes into transaction T42
  barrier 42 → pre-commit T42 (the data is written but not visible)
  the coordinator: checkpoint 42 complete → commit T42 (the data becomes visible)
  a failure before completion → T42 is aborted; after recovery the events are reprocessed in a new transaction

Consumers read with isolation.level = read_committed — they see only committed data
```

> [!WARNING]
> Exactly-once is about **results in the sink**, not "each event is physically processed once": after a failure, events are processed again. Side effects outside the sink (calling an external API from an operator) will repeat — they must be made idempotent.

More on the end-to-end guarantee from the product side in [the click aggregator](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md#8-deep-dive-2-end-to-end-exactly-once).

---

## 12. Deep Dive 6: Backpressure

> 🎤 "The sink (a database) slowed down. What happens to the stream?"

```
The database is slow → the sink can't keep up → its input buffers fill
→ the window operator can't send data → its buffers fill
→ … → the source stops receiving "credits" → reads Kafka more slowly
→ the lag in Kafka grows, but no data is lost and memory doesn't overflow
```

| Mechanism | How |
|:----------|:----|
| **Credit-based flow control** | The receiver tells the sender how many buffers are free; the sender sends no more than that |
| Kafka as a buffer | The source reads more slowly, and the data waits in the topic (see [09-messaging](../../../01_Fundamentals/09_Messaging/README.md#10-backpressure-and-flow-control)) |
| Monitoring | Which operator is "slow" — the bottleneck |
| The response | Scaling the bottleneck operator, async I/O to external systems, batched writes to the database |

📘 Backpressure is **correct** behavior: the system doesn't crash or lose data — it slows down. The problem is when it's constant: the lag grows without bound, and results go stale.

---

## 13. Deep Dive 7: Scaling, Upgrades and Savepoints

> 🎤 "Load has doubled. How do you increase parallelism from 200 to 400 without losing a terabyte of state?"

### Key groups

📘 If keys are distributed by `hash(key) % parallelism`, changing the parallelism shuffles almost every key. So the key space is split into **key groups** — a fixed number (the maximum parallelism, e.g. 4,096). Key → group (`hash(key) % 4096`) never changes; subtasks receive **ranges of groups**.

```
Parallelism 200: subtask 0 — groups 0–20, subtask 1 — groups 21–40, …
Parallelism 400: subtask 0 — groups 0–10, subtask 1 — groups 11–20, …
Each group's state moves as a whole — no rehashing of keys
```

| Decision | Why |
|:---------|:----|
| The maximum parallelism is set in advance | It can't be changed without fully rebuilding state |
| Scaling = a snapshot → a restart with the new parallelism → loading the groups | State is preserved |
| Autoscaling based on lag and load | Reacting to load growth |

### Savepoints and upgrades

| Step | How |
|:-----|:----|
| **A savepoint** | A manual, consistent snapshot in a portable format |
| Upgrading the code | Stop the job with a savepoint → deploy the new version → start from the savepoint |
| **Operator IDs** | State is tied to stable operator IDs, not their order in the code |
| State schema evolution | Adding fields is compatible; incompatible changes need a migration |
| Rollback | Starting the old version from the same savepoint |

> [!TIP]
> Give every stateful operator an explicit, stable ID from day one — otherwise, when the code changes, the engine can't match up the state, and an upgrade will require losing state.

---

## 14. Deep Dive 8: Stream Joins and Operating the Platform

### Joins

| Kind | How | State |
|:-----|:----|:------|
| **An interval stream join** | A click is joined with an impression of the same ad within 30 minutes | Both streams are buffered for the interval |
| **A stream + a changing table** | An event is enriched with the user's current data from a change stream (CDC) | The table's latest version in state |
| A point-in-time join | An event + the reference data's version as of the event's time | The table's versions over time |
| An async lookup in an external system | Enrichment from a database or a service | No state, but latency and load on the external system |

### Operating the platform

| Topic | Solution |
|:------|:---------|
| Launching jobs | A Kubernetes operator: a job = a resource, deployment, scaling |
| Coordinator fault tolerance | Leader election, metadata in a store (see [08-consensus](../../../01_Fundamentals/08_Consensus/README.md)) |
| Isolating teams | Separate job clusters or namespaces, quotas |
| A SQL interface | Analysts write jobs without programming |

### Monitoring

| Metric | What it shows |
|:-------|:--------------|
| **Consumer lag** in Kafka | Whether the job keeps up |
| Checkpoint duration, size and failures | The health of fault tolerance |
| Backpressure per operator | Bottlenecks |
| **Watermark lag** behind real time | Result latency |
| The number of late and dropped events | Whether time settings are right |
| State size | Growth, whether the TTL works |

### Alternatives

| System | Characteristics |
|:-------|:----------------|
| **Apache Flink** | Per-event stream processing, barrier checkpoints, rich state |
| **Kafka Streams** | A library inside the application, Kafka only, state in a local RocksDB with a changelog in Kafka |
| **Spark Structured Streaming** | Micro-batches (latency of hundreds of ms to seconds), an API shared with batch processing |
| **The Beam / Dataflow model** | A unified model of windows, triggers and watermarks for batch and streaming |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A hot key | One subtask caps everything | Two-phase aggregation, salting |
| An idle partition | The watermark stalls, windows don't close | Idleness detection |
| Late events | Wrong results | Allowed lateness, a side output |
| State grows without bound | Disk and memory | A state TTL |
| Backpressure during a checkpoint | The checkpoint takes minutes | Unaligned checkpoints |
| Terabyte snapshots | Long checkpoints | Incremental RocksDB checkpoints |
| A node fails | Lost state | Recovery from a checkpoint, replaying the source |
| Duplicates in the sink after a failure | Wrong billing | A transactional or idempotent sink |
| A slow external system | Constant backpressure | Async I/O, batching, scaling |
| A code change | Lost state | Savepoints, stable operator IDs |

---

## 16. What Changes at 10x Scale

> 🎤 "100 million events per second?"

| Change | Why |
|:-------|:----|
| **Separating compute from state** (remote state in object storage with a local cache) | Fast scaling without moving terabytes |
| More pre-aggregation at the sources | Less network exchange |
| Multi-tier jobs (regional → global) | Scale and latency |
| Automatic parallelism tuning | Hundreds of jobs |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Exactly-once, windows in a product | [Tier 1 · 17](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md) | The product side |
| Kafka, backpressure | [09-messaging](../../../01_Fundamentals/09_Messaging/README.md) | The source and the sink |
| Streaming features, tiles | [Tier 2 · 4E · 08](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/08_Design%20a%20Feature%20Store/README.md) | An application |
| LSM trees | [Tier 2 · 4C · 04](../../C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md) | RocksDB |
| Leader election | [08-consensus](../../../01_Fundamentals/08_Consensus/README.md) | Coordinator fault tolerance |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **A dataflow graph** | Operators and the links between them |
| **A subtask** | A parallel instance of an operator |
| **keyBy** | Repartitioning events by key |
| **Operator chaining** | Merging operators into one task with no network |
| **Event time and processing time** | When it happened versus when it was processed |
| **A watermark** | The boundary "nothing older will arrive" |
| **Allowed lateness** | A window is recomputed for late events |
| **A session window** | A window until a period of inactivity |
| **A state backend** | Memory or RocksDB |
| **A checkpoint barrier** | A marker that divides the stream for a consistent snapshot |
| **Barrier alignment** | Waiting for the barrier from every input |
| **Unaligned and incremental checkpoints** | Fast snapshots under backpressure and with large state |
| **Two-phase commit in the sink** | Transactions committed when a checkpoint completes |
| **Key groups** | A fixed partitioning of the key space for scaling |
| **A savepoint** | A manual, portable snapshot for upgrades |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does per-event stream processing differ from micro-batches?</b></summary>

Micro-batches (Spark Structured Streaming) collect events over a short interval and process them as a small batch job: simpler, an API shared with batch processing, latency of hundreds of milliseconds and up. Per-event processing (Flink) gives lower latency and more flexible windows and state, but is more complex.
</details>

<details>
<summary><b>What are the Kappa and Lambda architectures?</b></summary>

Lambda — separate batch (accurate) and streaming (fast) pipelines with merged results: duplicated logic. Kappa — only a streaming pipeline; to recompute history, the stream is replayed from a durable log (Kafka with long retention, or object storage). Engines with accurate event-time processing made Kappa practical.
</details>

<details>
<summary><b>How do you reprocess history after fixing a bug in the logic?</b></summary>

Start the new job version reading from the beginning of the needed period (Kafka with enough retention, or an archive in object storage), write to a new sink, reconcile, and switch consumers over. Thanks to event time, the result is the same as if the logic had been correct from the start.
</details>

<details>
<summary><b>Why doesn't Kafka Streams need a separate cluster?</b></summary>

It's a library: processing runs in your application's instances, Kafka partitions are spread across them by a consumer group, and state lives in a local RocksDB with a changelog in a separate Kafka topic for recovery. It's simpler to operate, but tied to Kafka and less flexible for complex graphs.
</details>

<details>
<summary><b>How do you handle events with wildly varying lateness (mobile devices offline for a week)?</b></summary>

Keeping windows open for a week is expensive. Typically: the main job allows lateness of hours, while very late events go through a side output into a separate reconciliation pipeline that corrects the final aggregates (e.g. a daily batch recomputation).
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Windows by processing time | Results depend on delays and aren't reproducible | Event time and watermarks |
| Ignoring hot keys | One subtask slows everything | Two-phase aggregation |
| No idle-partition detection | Windows don't close | withIdleness |
| State without a TTL | Unbounded growth | A TTL |
| Full checkpoints of terabyte state | Long snapshots | Incremental ones |
| Assuming a checkpoint = exactly-once in the sink | Duplicates in the output | A transactional or idempotent sink |
| Side effects in operators | They repeat after a failure | Idempotency, or moving them into the sink |
| `hash % parallelism` for state | Scaling shuffles everything | Key groups |
| Operators without stable IDs | Can't upgrade while preserving state | Explicit IDs |
| Ignoring constant backpressure | A growing lag | Monitoring and removing bottlenecks |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Exactly-once = a replayable source (Kafka with offsets in the snapshot) + a consistent state snapshot + a transactional or idempotent sink. The operator graph unfolds into subtasks; keyBy sends all of a key's events to one subtask, where its state lives (memory or RocksDB on a local SSD, with a TTL); hot keys — via two-phase aggregation. Event time: watermark = the maximum seen − the allowed out-of-orderness, propagated as the minimum over inputs, with idle partitions excluded; windows (tumbling, sliding, session) close on the watermark, allowed lateness updates the result, very late events go to a side output; early triggers give preliminary results. Barrier checkpoints (a Chandy–Lamport variant): the coordinator injects barriers into the sources, and operators align them on their inputs and snapshot state asynchronously; under backpressure — unaligned checkpoints; terabyte state — incremental (new SST files). Recovery: roll back to the snapshot, reset offsets, replay. The Kafka sink — a two-phase commit when the checkpoint completes, with read_committed consumers. Backpressure — credit-based flow control up to the source, with Kafka as the buffer. Scaling — fixed key groups; upgrades — savepoints with stable operator IDs. Monitoring: lag, checkpoints, backpressure, watermark lag, lateness, state size.

### Self-check

- [ ] I can explain the three parts of exactly-once
- [ ] I can describe the ways of passing data between operators, and chaining
- [ ] I can solve the hot-key problem
- [ ] I can explain event time and the watermark with an example
- [ ] I can explain watermark propagation and idle partitions
- [ ] I can compare kinds of windows and triggers
- [ ] I can choose a state backend
- [ ] I can draw a barrier checkpoint and explain alignment
- [ ] I can explain unaligned and incremental checkpoints
- [ ] I can describe a two-phase commit in a Kafka sink
- [ ] I can explain backpressure, key groups and savepoints

### Further reading

- Carbone et al., *Lightweight Asynchronous Snapshots for Distributed Dataflows* (2015)
- Carbone et al., *Apache Flink: Stream and Batch Processing in a Single Engine* (2015)
- Akidau et al., *The Dataflow Model* (VLDB 2015)
- Akidau, Chernyak, Lax, *Streaming Systems* (O'Reilly, 2018)
- Chandy, Lamport, *Distributed Snapshots: Determining Global States of Distributed Systems* (1985)
- Apache Flink documentation: checkpoints, state, watermarks
