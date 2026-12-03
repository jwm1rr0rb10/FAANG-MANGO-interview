**English** | [Русский](README.ru.md)

# Tier 2 · 4E · 08. A Feature Store

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** why a feature store is needed, feature definitions as code, batch, streaming and on-demand features, point-in-time correctness and future leakage, offline/online consistency, streaming aggregations with "tiles", an online store with millisecond latency, the offline store and backfills, generating training datasets, a registry, versions, monitoring
> **Builds on:** [Tier 2 · 4D · 05 Fraud](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.md#9-deep-dive-3-streaming-feature-computation), [Tier 2 · 4B · 01 TikTok Feed](../../B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.md#10-deep-dive-4-real-time-personalization), [Tier 2 · 4E · 07 Recommender](../07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md#11-deep-dive-5-offline-nearline-and-online), [Tier 1 · 16 Top-K](../../../02_Tier%201%20Core%20Classic/16_Design%20Top-K%20or%20Leaderboard%20or%20Trending/README.md#7-deep-dive-2-sliding-windows-and-decay), [09-messaging](../../../01_Fundamentals/09_Messaging/README.md)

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
7. [Deep Dive 1: Why a Feature Store Is Needed](#7-deep-dive-1-why-a-feature-store-is-needed)
8. [Deep Dive 2: Types of Features](#8-deep-dive-2-types-of-features)
9. [Deep Dive 3: Point-in-Time Correctness](#9-deep-dive-3-point-in-time-correctness)
10. [Deep Dive 4: Offline/Online Consistency](#10-deep-dive-4-offlineonline-consistency)
11. [Deep Dive 5: Streaming Aggregations at Scale](#11-deep-dive-5-streaming-aggregations-at-scale)
12. [Deep Dive 6: The Online Store and Serving](#12-deep-dive-6-the-online-store-and-serving)
13. [Deep Dive 7: The Offline Store, Backfills and Training Datasets](#13-deep-dive-7-the-offline-store-backfills-and-training-datasets)
14. [Deep Dive 8: The Registry, Governance and Monitoring](#14-deep-dive-8-the-registry-governance-and-monitoring)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In [anti-fraud](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.md), [the feed](../../B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.md) and [recommendations](../07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md) we kept mentioning the feature store as a ready-made block. Here you have to **design it**. It's a platform that solves three problems of ML in production:

1. **Training-serving skew**: a feature is computed by one program for training and another in production, and the model performs worse than in tests.
2. **Future leakage**: during training, a feature is accidentally computed from data that didn't exist at decision time.
3. **Duplication**: ten teams compute "a user's orders over 30 days" in different ways.

| What's tested | Where it shows up |
|:--------------|:------------------|
| The dual nature of data | Offline (history) and online (the latest value) |
| Time in data | Point-in-time joins, event time versus availability time |
| Stream processing | Sliding windows, tiles, late events |
| Low-latency stores | An online KV store at millions of reads per second |
| Batch processing | Backfills, generating training datasets |
| Platform thinking | A registry, versions, ownership, monitoring |

> [!TIP]
> A feature store's core promise in one sentence: "**One feature definition → the same values in training and in production, correct as of each event.**" Everything else is about keeping that promise.

---

## 1. Problem Statement

> 🎤 "Design a company-wide feature store: about 200 models (anti-fraud, ranking, delivery time estimates). Teams define features once; they're computed in batch and streaming, served online with low latency, and used to generate training datasets without leakage."

**Example features:**

```
user.orders_count_30d          ← batch, updated daily
card.txn_count_10m             ← streaming, updated within seconds
merchant.chargeback_rate_90d   ← batch
user_merchant.distance_km      ← on demand: coordinates from the request + the merchant's address
item.embedding_v3              ← batch, a 128-number vector
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 5 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many features and entities? | ~10,000 definitions; ~1B entities (users, items, devices, cards) | Terabytes in the online store |
| Online load? | ~2M entity reads per second; p99 < 10 ms per model request | A fast KV store, batched reads |
| Freshness? | Streaming — seconds; batch — daily | Two computation pipelines |
| Training datasets? | Up to billions of rows, correct as of each event | A distributed as-of join |
| New features? | History over 1–2 years must be computed for training | Backfills |
| Who writes features? | Data scientists and ML engineers, in Python/SQL | Declarative definitions |
| Multi-region? | Online serving in several regions | Replicating the online store |

### Functional requirements

1. Declarative feature definitions (source, transformation, window, entity, TTL).
2. Batch, streaming and on-demand computation.
3. Online serving of the latest values for a set of entities.
4. Generating training datasets with point-in-time correctness.
5. Backfilling history for new features.
6. A registry: search, owners, versions, lineage.
7. Monitoring freshness, quality and skew.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Online read latency | p99 < 10 ms | Features are part of the model's latency budget |
| Throughput | Millions of reads per second | Many models and requests |
| Freshness | Seconds for streaming features | Anti-fraud, personalization |
| Consistency | The same values offline and online | Otherwise the model degrades |
| Temporal correctness | No data from the future in training | Otherwise inflated test scores |
| Availability | High; degrading to default values | A store failure mustn't take models down |

---

## 3. Capacity Estimates

⏱️ 4 min

```
The online store:   1B entities × ~200 features × ~8 B ≈ 1.6 TB of values
                    + keys, timestamps, overhead → ~3–5 TB
Online reads:       ~2M entities/s (a model request reads ~10 entities × ~50 features)
Online writes:      streaming updates ~1M/s; batch materialization — hundreds of millions of rows daily

The offline store:  the history of values: daily snapshots of 1B × 200 × 365 — far too much
                    → store change logs and aggregates, partitioned by time
A training dataset: ~1B label rows × hundreds of features → a distributed as-of join (Spark)
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Terabytes of online data | A distributed KV store in memory or on SSD |
| Millions of reads per second | Batched multi-gets, a local cache of hot entities |
| History is enormous | Columnar tables by time, storing changes instead of snapshots |
| Training joins are billions of rows | An efficient distributed as-of join |

---

## 4. API

⏱️ 3 min

### Defining features

```python
card = Entity(name="card", key="card_id")

card_txn_stats = FeatureView(
    entity=card,
    source=KafkaSource(topic="transactions", timestamp="event_time"),
    aggregations=[
        Aggregation(column="amount", function="count", window="10m"),
        Aggregation(column="amount", function="sum",   window="1h"),
    ],
    online=True, offline=True, ttl="2d", owner="risk-team", version=3,
)

user_merchant_distance = OnDemandFeature(            # computed at request time
    inputs=[RequestField("lat"), RequestField("lon"), merchant_location],
    fn=lambda r: haversine(r.lat, r.lon, r.m_lat, r.m_lon),
)
```

### Usage

```http
POST /v1/online-features
{ "features": ["card_txn_stats:count_10m", "card_txn_stats:sum_1h", "user_merchant_distance"],
  "entities": { "card_id": ["c_81"], "merchant_id": ["m_17"] },
  "request_context": { "lat": 52.23, "lon": 21.01 } }
→ { "values": {...}, "timestamps": {...}, "missing": [] }

Offline (the SDK):
get_historical_features(entity_df=labels[card_id, merchant_id, event_time, label], features=[...])
→ a training dataset where each feature is as of its row's event_time
```

---

## 5. Data Model

⏱️ 3 min

| Component | What it stores | Store |
|:----------|:---------------|:------|
| **The registry** | Definitions, versions, owners, sources, lineage, which models use what | A DB |
| **The offline store** | The history of values: `entity_id, feature values, event_timestamp, available_at` | Columnar tables (Iceberg / Delta / Parquet), partitioned by time |
| **The online store** | The latest values: key `(entity type, id, feature group)` → values + timestamps | A low-latency KV store |
| **Streaming aggregate state** | Window tiles per entity | Flink state + the online KV store |
| **The served-feature log** | What the model actually received on each request | Kafka → the data lake |
| **Statistics** | Distributions, missing rates, freshness | A TSDB / a DB |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    subgraph Sources["Sources"]
        DWH[("🏛️ The data warehouse<br/>tables")]
        K[["📨 Kafka<br/>events"]]
    end

    REG["📒 The definitions registry"] -.->|"compilation"| BATCH & STREAM & OD

    DWH --> BATCH["⚙️ Batch computation<br/>(Spark)"]
    K --> STREAM["⚡ Streaming computation<br/>(Flink, window tiles)"]
    BATCH --> OFF[("🗃️ The offline store<br/>history")]
    BATCH -->|"materializing<br/>the latest values"| ON[("⚡ The online store<br/>KV")]
    STREAM --> ON
    STREAM --> OFF

    M["🧠 A model (serving)"] --> SRV["🔌 The serving service<br/>batched reads, a cache"]
    SRV --> ON
    SRV --> OD["🧮 On-demand features"]
    SRV -->|"a log of served values"| LOG[["📜 The feature log"]]
    LOG --> OFF

    TR["🏋️ Training"] --> PIT["⏱️ Dataset generation:<br/>a point-in-time join"]
    PIT --> OFF
    MON["📈 Monitoring"] -.-> OFF & ON
```

🗣️ "Key decisions:
- **the registry** holds declarative definitions; one definition compiles into both batch and streaming computation — that's the basis of consistency;
- **batch computation** writes history to the offline store and **materializes** the latest values online;
- **streaming computation** updates the online store within seconds and also writes history offline;
- **the serving service** reads features in batches, computes on-demand features and **logs the served values**;
- **training dataset generation** is a point-in-time join of labels with feature history;
- **monitoring** watches freshness, quality and skew."

---

## 7. Deep Dive 1: Why a Feature Store Is Needed

> 🎤 "Why not let teams compute features themselves?"

### Training-serving skew

```
Training (SQL in the data warehouse):
  orders_30d = COUNT(*) WHERE created_at > today − 30 days         ← by creation date, including cancelled orders

Production (service code in Java):
  orders_30d = orders with status PAID in the last 30 × 24 hours   ← by payment, excluding cancelled ones

The model trained on one distribution but sees another → quality in production is lower than in tests
```

### What a feature store provides

| Problem | Solution |
|:--------|:---------|
| Two pieces of code for one feature | **One definition** compiled into both paths |
| Future leakage in training | **A point-in-time join** built into dataset generation |
| Each team builds its own infrastructure | A shared platform: stores, streams, serving |
| Duplicate features | **A registry** with search: find and reuse |
| A feature broke and nobody noticed | Monitoring freshness and distributions |

📘 Well-known implementations: Michelangelo (Uber) — one of the first described ML platforms with a feature store; the open-source Feast and Chronon (Airbnb open-sourced Chronon in 2024); commercial ones — Tecton, as well as cloud providers' built-in offerings.

---

## 8. Deep Dive 2: Types of Features

> 🎤 "What kinds of features are there, and how are they computed?"

| Type | Example | How it's computed | Freshness | Cost |
|:-----|:--------|:------------------|:----------|:-----|
| **Batch** | A user's purchases over 30 days, a merchant's rating | Spark over warehouse tables, daily or hourly | Hours to a day | Cheap |
| **Streaming** | A card's transactions over 10 minutes | Flink over Kafka events, windows | Seconds | More expensive (constant work) |
| **On demand** | The distance from user to merchant, "time since the last sign-in" | In the serving service, from request data and stored features | Instant | Latency per request |
| **Embeddings** | An item vector, a user vector | Models, in batch | Hours to a day | Storage volume |

| How to choose | Rule |
|:--------------|:-----|
| You need to react to events from the last few minutes | Streaming |
| It depends on request data (coordinates, text) | On demand |
| It changes slowly | Batch |

> [!WARNING]
> On-demand features must also be **identical** in training: their function must be executable offline over historical request data — otherwise it's the same source of skew.

---

## 9. Deep Dive 3: Point-in-Time Correctness

> 🎤 "What is point-in-time correctness, and why does a model lie in tests without it?"

### An example

```
A label: a transaction on card c_81, November 10 at 14:05 — fraud

Which value of card.txn_count_1h should be used for this training row?

❌ The current value (November 30)            — data from the future
❌ The value from the November 10 23:59 snapshot — includes transactions AFTER 14:05 (including the attack itself)
✅ The value as of November 10 at 14:05        — exactly what the model would have seen at decision time
```

📘 If a feature "knows the future" during training (e.g. the day's transaction count, including subsequent fraudulent ones), the model shows excellent quality in tests and fails in production, where there is no future. That's **future leakage**.

### An as-of join

```
Labels:                             The history of card.txn_count_1h for c_81:
card   event_time        label      card   value  event_time
c_81   11-10 14:05        1         c_81   2      11-10 13:40
                                    c_81   5      11-10 14:02
                                    c_81   9      11-10 14:20   ← after the label, don't take it

The result: for the 14:05 label → value = 5 (the latest value with a time ≤ 14:05)
```

### Event time versus availability time

📘 The batch feature "merchant rating over 90 days" was computed **for** November 10, but **appeared** in the online store on November 11 at 03:00 (the nightly run). In production on November 10 at 14:05, the model saw **the previous day's** value. So the join must use **availability time** (`available_at`), not the time the value refers to.

| Timestamp | Meaning | For the join |
|:----------|:--------|:-------------|
| `event_timestamp` | The moment the value refers to | Not enough |
| `available_at` (`created_timestamp`) | When the value became available for serving | ✅ Use it: `available_at ≤ the label's time` |

> [!IMPORTANT]
> **Senior+ signal:** name the difference between a feature's event time and its **availability time**. Leakage often arises not from an obvious bug but because a batch feature is taken "for the same day" in training, even though in production it only appeared the next morning.

### Implementation

| Decision | Why |
|:---------|:----|
| A distributed as-of join (sorting by entity and time, then merging) | Billions of label rows |
| Partitioning by time | Read only the needed range of history |
| Pre-aggregated tiles for window features | Don't recompute windows for every label |

---

## 10. Deep Dive 4: Offline/Online Consistency

> 🎤 "How do you guarantee a feature's value is the same in training and in production?"

### Three levels of protection

| Level | How | Strength |
|:------|:----|:---------|
| **One definition → both paths** | A declarative definition compiles into both Spark (history) and Flink (streaming); the same window and aggregate logic (this is how Chronon and Tecton work) | Strong, but subtleties (late events, time zones) can differ |
| **One computation → both stores** | Streaming computation writes both online and offline; batch materializes online exactly what it wrote offline | Strong for these features |
| **The served-feature log** | The serving service records which values the model actually received; training uses those values | **The strongest**: the model learns from exactly what it saw |

### The served-feature log

```mermaid
sequenceDiagram
    participant M as Model
    participant S as Serving service
    participant L as Feature log
    participant T as Training

    M->>S: features for request r_9
    S-->>M: values (from the online store)
    S->>L: (r_9, time, values, versions)
    Note over L,T: Later, the label for r_9 arrives
    T->>L: join labels with served values by request_id
```

| The log's pros | Cons |
|:---------------|:-----|
| No skew by construction | Works only for features the model has already received — a new feature has no history (a backfill is needed) |
| Reproducibility | The log's volume |

### Verification

📘 A regular comparison: for a sample of entities, compare the online value with the offline value at the same moment. Skew above a threshold → an alert to the feature's owner.

---

## 11. Deep Dive 5: Streaming Aggregations at Scale

> 🎤 "How do you compute 'the sum of transactions over an hour' for a billion cards, updated within seconds?"

### Tiles

📘 Storing every event in the hour for each entity is expensive. Instead, the window is split into **tiles** (e.g. one per minute), and a partial aggregate is stored for each tile. On read, the window = the sum of the tiles (like the buckets in [Top-K](../../../02_Tier%201%20Core%20Classic/16_Design%20Top-K%20or%20Leaderboard%20or%20Trending/README.md#7-deep-dive-2-sliding-windows-and-decay)).

```
sum_1h for card c_81 at 14:05:30
  = Σ tiles 13:06 … 14:04 (59 full minutes)
  + the current 14:05 tile (partial)
  (+ for an exact window — part of the 13:05 tile)

Tiles are streamed into the online KV store; the serving service sums them on read
Large windows (30 days) — from hourly or daily tiles
```

| Decision | Why |
|:---------|:----|
| Tiles of different sizes for different windows | 10 minutes — per-minute tiles, 30 days — daily tiles |
| Aggregates that can be added | Sum, count, min/max; an average — as a sum and a count |
| Late events | An allowed-lateness window, updating the right tile by event time |
| Hot keys (a popular merchant) | Two-level aggregation: partial sums per partition, then a total |

### Backfilling streaming features

📘 Training needs a streaming feature's history over past years, when the stream didn't exist yet. The same tile logic runs **in batch** over historical events (from the data lake) — which is why the definition must compile into both batch and streaming computation.

---

## 12. Deep Dive 6: The Online Store and Serving

> 🎤 "How do you serve 50 features for 10 entities within a few milliseconds?"

### The key schema

| Option | Key | Pros | Cons |
|:-------|:----|:-----|:-----|
| A key per feature | `card:c_81:txn_count_10m` | Simple updates | Hundreds of reads per request |
| **A key per feature group** ⭐ | `card:c_81:txn_stats` → `{count_10m, sum_1h, …, ts}` | One read per group | Updating the whole group or by field |

### Serving

| Decision | Why |
|:---------|:----|
| **A batched multi-get** across all of a request's keys | One network operation instead of dozens |
| Parallel reads of different groups | Latency is the maximum, not the sum |
| **A local cache of hot entities** in the serving service (seconds) | Popular items and merchants are read constantly |
| **A TTL** on values | Better not to serve a stale feature than to serve a wrong one |
| **Default values** and a "missing" flag | The model is trained to handle missing values |
| On-demand features — in the same service | No extra network hop |

### Choosing a store

| Store | When |
|:------|:-----|
| Redis (a cluster) | Minimal latency, everything in memory — expensive at terabytes |
| Aerospike, ScyllaDB, DynamoDB | Terabytes on SSD with millisecond latency |
| An embedded KV store (RocksDB) in the service | Very low latency for local data |

📘 Multi-region: the online store is replicated to the serving regions; streaming updates are written in the events' region and replicated asynchronously — the replication lag adds to freshness.

---

## 13. Deep Dive 7: The Offline Store, Backfills and Training Datasets

### The offline store

| Decision | Why |
|:---------|:----|
| Columnar tables with transactions and snapshots (Iceberg, Delta) | Efficient reads, atomic updates, "time travel" |
| Partitioning by time (and by entity) | The as-of join reads only what's needed |
| Storing changes and tiles, not daily snapshots of everything | Volume |

### Backfilling a new feature

```
A new feature, "a user's share of cancelled orders over 90 days", needs 2 years of history:
1. Batch computation over historical events with the same logic
2. Writing the history to the offline store (with correct available_at values)
3. Materializing the latest values online
4. Enabling streaming or daily updates
```

| Subtlety | Solution |
|:---------|:---------|
| The cost of a multi-year backfill | Incrementally by partition, at lower priority than production computations |
| Historical data was modified | Use snapshots of the sources as of that time, if available |
| `available_at` for a backfill | Model the delay with which the feature would have appeared in production |

### Generating a training dataset

| Step | How |
|:-----|:----|
| The input | A labels table: entities, event time, the label |
| The as-of join | For each feature — the latest value with `available_at ≤ the label's time` |
| The result | A versioned dataset: feature versions + table snapshots → reproducibility |
| Reuse | Datasets are cached; a new feature is added via a join onto an existing dataset |

---

## 14. Deep Dive 8: The Registry, Governance and Monitoring

### The registry

| Capability | Why |
|:-----------|:----|
| Search by name, description, entity | Reuse instead of duplication |
| Owner and contacts | Who to notify about problems |
| **Lineage** (sources → features → models) | When a source changes, you can see which models are affected |
| **Versions** | Changing logic = a new version; models pin a version; the old one lives while in use |
| Documentation and statistics | Understanding a feature without reading code |

### Access and data

| Decision | Why |
|:---------|:----|
| Sensitivity labels (personal data) | Restricting access and use |
| Read permissions on feature groups | Not every model may use any data |
| Retention periods and deletion on a user's request | Data laws |

### Monitoring

| Metric | What it catches |
|:-------|:----------------|
| **Freshness** (lag behind events) | A stream or the nightly run stopped |
| The share of missing and default values | A broken source |
| **Distribution drift** (e.g. PSI) | Data changes that affect the model |
| **Online/offline skew** | A consistency violation |
| Serving latency and errors | Service health |

📘 Alerts go to **the feature's owner and the owners of dependent models** — thanks to lineage, it's known whom to notify.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A feature is computed differently in training and production | The model is worse than in tests | One definition, the served-feature log |
| Future leakage | Falsely high quality | An as-of join by availability time |
| The stream stopped | Stale features | Freshness monitoring, TTLs, default values |
| The online store is slow | Blowing the model's budget | Batched reads, a cache, timeouts |
| A hot entity | An overloaded key | A local cache, two-level aggregation |
| Late events | Inaccurate windows | An allowed-lateness window, updating tiles |
| A new feature with no history | Can't train | A backfill with the same logic |
| Changing a feature's logic | Models break | Versions, models pinning a version |
| A feature containing personal data | Violations | Labels, permissions, retention |
| Data drift | Models degrade | Distribution monitoring, alerts via lineage |

---

## 16. What Changes at 10x Scale

> 🎤 "10 billion entities and 20 million reads per second?"

| Change | Why |
|:-------|:----|
| **A tiered online store** (hot in memory, cold on SSD) | Cost |
| **Co-locating** features with model services | Network latency |
| **Shared tiles** for many features from one source | Less streaming computation |
| **Automatically choosing** what to materialize online (by usage) | Keep online only what's needed |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Streaming features, training-serving skew | [Tier 2 · 4D · 05](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.md), [Tier 2 · 4B · 01](../../B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.md) | The main consumers |
| Offline / nearline / online | [Tier 2 · 4E · 07](../07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md) | Freshness tiers |
| Sliding windows | [Tier 1 · 16](../../../02_Tier%201%20Core%20Classic/16_Design%20Top-K%20or%20Leaderboard%20or%20Trending/README.md) | Tiles |
| Kafka, streams | [09-messaging](../../../01_Fundamentals/09_Messaging/README.md) | Event sources |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **A feature store** | A platform for defining, computing, storing and serving features |
| **A feature definition as code** | A declarative description of the source, logic, window and entity |
| **The offline and online stores** | History for training and the latest values for serving |
| **Materialization** | Writing the latest values into the online store |
| **An on-demand feature** | Computed from request data at serving time |
| **Point-in-time correctness** | A training feature exactly as of the event's moment |
| **An as-of join** | The latest value with a time ≤ the label's time |
| **Availability time** | When the value could actually have been served |
| **The served-feature log** | The values the model received in production |
| **Tiles** | A window's partial aggregates, summed on read |
| **A backfill** | Computing a new feature's history |
| **Lineage** | The links between sources, features and models |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Do you need a feature store if there are five models?</b></summary>

Often not: discipline is enough — shared transformation libraries, logging features at serving time, careful time-based joins. A feature store pays off when there are many models and teams, features are reused, and streaming features and skew have become a recurring problem.
</details>

<details>
<summary><b>How does a feature store differ from an ordinary data warehouse?</b></summary>

A data warehouse stores history for analytics, but doesn't provide millisecond serving, streaming windows updated within seconds, point-in-time joins out of the box, or a guarantee of identical logic offline and online. A feature store often uses the data warehouse as its offline layer.
</details>

<details>
<summary><b>How do you store embeddings in a feature store?</b></summary>

As vector features with the embedding model's version: in the online store — for serving by key; for nearest-neighbor search — in a vector DB (see [4E · 05](../05_Design%20a%20Vector%20Database%20or%20Embedding%20Store/README.md)). Changing the embedding model means a new feature version and a recomputation.
</details>

<details>
<summary><b>What if the online store is unavailable?</b></summary>

The serving service returns default values with a "missing" flag; the model must be trained on such cases (missing values in the training data). For critical systems — a local cache of the latest values and degrading to rules (as in [anti-fraud](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.md#7-deep-dive-1-the-latency-budget-and-behavior-on-failure)).
</details>

<details>
<summary><b>How does a feature store work for LLM applications?</b></summary>

User and context features (the plan, history, preferences) are inserted into the prompt or used for model routing; the requirements are the same — freshness, consistency, and temporal correctness for training and evaluation.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Separate feature code for training and production | Skew | One definition, the feature log |
| Joining labels with current feature values | Future leakage | An as-of join |
| An as-of join by event time instead of availability time | Hidden leakage in batch features | `available_at ≤ the label's time` |
| Storing every window event for each entity | Enormous volume | Tiles |
| A key per feature in the online KV store | Hundreds of reads per request | Feature groups |
| No TTLs or default values | Stale or wrong values | TTLs, a missing flag |
| Changing a feature's logic in place | Trained models break | Versions |
| Backfilling with different logic than the stream | History and production diverge | One definition for both |
| No freshness monitoring | Models run on stale data | Freshness, drift, alerts |
| A feature store for two models | Needless complexity | Adopt it when scale justifies it |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> A feature store solves training-serving skew, future leakage and duplication: one declarative feature definition (source, logic, window, entity, TTL, version, owner) compiles into batch (Spark) and streaming (Flink) computation; on-demand features are computed in the serving service by the same function used offline. Batch computation writes history offline (columnar tables by time) and materializes the latest values online; streaming writes window tiles into the online KV store within seconds and history offline; a window = the sum of its tiles. Online: a key per feature group, batched multi-gets, a local cache of hot entities, TTLs, default values, p99 < 10 ms. Training: an as-of join of labels with history by the feature's **availability** time (not event time) — no leakage; the strongest consistency is the served-feature log. New features — a backfill with the same logic. A registry with search, versions, lineage and permissions; monitoring freshness, missing values, drift and online/offline skew, with alerts to owners and dependent models.

### Self-check

- [ ] I can explain the three problems a feature store solves
- [ ] I can compare batch, streaming and on-demand features
- [ ] I can explain point-in-time correctness with an example
- [ ] I can explain the difference between event time and availability time
- [ ] I can describe the three levels of offline/online consistency
- [ ] I can design tile-based streaming aggregations
- [ ] I can design an online store and millisecond serving
- [ ] I can describe a backfill and generating a training dataset
- [ ] I can describe the registry, versions and lineage
- [ ] I can list the metrics for monitoring features

### Further reading

- Hermann, Del Balso, *Meet Michelangelo: Uber's Machine Learning Platform* (Uber Engineering, 2017)
- Airbnb Engineering articles on Chronon (open-sourced in 2024)
- Feast and Tecton documentation
- Sculley et al., *Hidden Technical Debt in Machine Learning Systems* (NeurIPS 2015)
- The [Tier 2 · 4D · 05](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.md) and [Tier 2 · 4E · 07](../07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md) walkthroughs
