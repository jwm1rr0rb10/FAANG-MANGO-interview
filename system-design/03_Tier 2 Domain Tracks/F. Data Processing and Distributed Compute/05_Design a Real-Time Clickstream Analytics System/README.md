**English** | [Русский](README.ru.md)

# Tier 2 · 4F · 05. Real-Time Clickstream Analytics

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4 h
> **Key aspects:** collecting events via SDKs (batching, offline, clock correction), in-stream enrichment (dedup, schema, bots, geolocation), stitching anonymous and signed-in users, sessions, choosing an OLAP store (Druid / Pinot / ClickHouse), raw events versus pre-aggregates, segmentation, funnel and retention queries, approximate unique counts, real-time dashboards, data quality and the tracking plan, privacy and GDPR deletion, cost
> **Builds on:** [Tier 1 · 17 Ad Click Aggregator](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md#11-deep-dive-5-the-aggregate-store-and-queries), [Tier 2 · 4F · 01 Stream Processing](../01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md#9-deep-dive-3-windows-triggers-and-state), [Tier 2 · 4C · 06 Time-series](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md#13-deep-dive-8-when-you-dont-need-a-tsdb), [Tier 2 · 4F · 02 Batch](../02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md#13-deep-dive-7-the-optimizer-and-data-formats), [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md)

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
7. [Deep Dive 1: Collecting Events](#7-deep-dive-1-collecting-events)
8. [Deep Dive 2: Stream Processing and Stitching Users](#8-deep-dive-2-stream-processing-and-stitching-users)
9. [Deep Dive 3: The OLAP Store](#9-deep-dive-3-the-olap-store)
10. [Deep Dive 4: Analytical Queries](#10-deep-dive-4-analytical-queries)
11. [Deep Dive 5: Real-Time Dashboards and Serving Queries](#11-deep-dive-5-real-time-dashboards-and-serving-queries)
12. [Deep Dive 6: Data Quality and the Tracking Plan](#12-deep-dive-6-data-quality-and-the-tracking-plan)
13. [Deep Dive 7: Privacy and Deleting Data](#13-deep-dive-7-privacy-and-deleting-data)
14. [Deep Dive 8: Cost and Scale](#14-deep-dive-8-cost-and-scale)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

[The click aggregator](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md) computed **predefined** metrics (clicks per ad per minute) with billing-grade accuracy. Product analytics (like Amplitude, Mixpanel, Google Analytics) is a different problem: analysts want to ask **arbitrary questions** about events — "how many users from Poland on Android added an item to the cart but didn't pay, after release 4.2?" — and get the answer within seconds over billions of events.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Collecting data from unreliable clients | Batching, offline, device clocks, ad blockers |
| Stream processing | Dedup, enrichment, sessions |
| Identity | Anonymous visitors → signed-in users |
| OLAP stores | Columnar storage, indexes, real-time ingestion |
| Analytical queries | Funnels, retention, unique users |
| Data quality | The tracking plan, schema control |
| Privacy | Consent, minimization, deletion |

> [!TIP]
> State the key trade-off: "**Pre-aggregates** are fast and cheap but answer only predefined questions; **raw events** answer any question but cost more. A good system keeps both: pre-aggregates for dashboards, raw events in a columnar OLAP store for exploration."

---

## 1. Problem Statement

> 🎤 "Design a product analytics system for an app with 100 million daily active users: collecting events (views, clicks, the cart, purchases), real-time dashboards (how many people are in the app right now, today's conversion), and ad-hoc analysis — segmentation, funnels, retention."

**Questions the system answers:**

```
"How many users are online right now, by country?"                     → updated every few seconds
"Conversion from product view → cart → payment today, by platform"     → a funnel
"What share of users who signed up in October came back after 7 days?" → retention
"The number of add-to-carts by app version after release 4.2"          → segmentation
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
| Event volume? | ~500,000/s on average, peaking at ~2M/s | Kafka, scalable ingestion |
| Event size? | ~1 KB with properties | ~43 TB per day uncompressed |
| Freshness? | Real-time dashboards — seconds | Stream processing, real-time ingestion into OLAP |
| Queries? | Arbitrary filters on any property, funnels, retention | Raw events in a columnar store |
| Query latency? | p95 < 2 s over the last 30 days | Hot data in OLAP |
| Retention? | 13 months | A data lake for history |
| Accuracy? | For product decisions, not money; approximate unique counts are fine | HyperLogLog, sampling |
| Privacy? | Consent, deletion on request | Minimization, deletion mechanisms |

### Functional requirements

1. SDKs for web and mobile, and a server-side collection API.
2. Enrichment: geolocation, device, session, user stitching.
3. Real-time dashboards.
4. Ad-hoc queries: segmentation, funnels, retention, paths.
5. A tracking plan and control over event schemas.
6. Deleting a user's data, retention periods.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Ingestion | 2M events/s at peak without loss | Traffic peaks |
| Freshness | Seconds for dashboards | Monitoring releases and campaigns |
| Query latency | p95 < 2 s over 30 days | Interactive analysis |
| Completeness | Minimal loss of events from clients | Correct conclusions |
| Cost | Reasonable at tens of TB per day | Scale |
| Privacy | GDPR and the like | The law |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Events:           500,000/s × 86,400 s ≈ 43B per day
Volume:           43B × 1 KB ≈ 43 TB per day uncompressed
                  columnar storage with compression (~10×) ≈ 4.3 TB per day
30 hot days in OLAP:       ~130 TB
13 months in the data lake: ~1.7 PB

Queries:          hundreds of analysts + thousands of dashboards; a 30-day query scans
                  billions of rows → only columnar storage, indexes and parallelism will do
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Tens of TB per day | Compression, columnar formats, tiered storage |
| Queries over billions of rows within seconds | A columnar OLAP store with indexes and distributed execution |
| Dashboards repeat the same queries | Pre-aggregates and a result cache |
| History is petabytes | A data lake, not OLAP |

---

## 4. API

⏱️ 2 min

### The SDK

```javascript
analytics.track("add_to_cart", { product_id: "p_81", price: 349, currency: "EUR", source: "search" });
analytics.identify("u_42", { plan: "premium" });     // after sign-in: link the anonymous visitor to the user
```

### Collection

```http
POST /v1/batch
{ "sent_at": "2026-11-30T14:05:31.200Z",
  "events": [
    { "event_id": "e7f…", "event": "add_to_cart", "anonymous_id": "a_9", "user_id": null,
      "timestamp": "2026-11-30T14:05:20.100Z", "properties": {...}, "context": { "app_version": "4.2.0", "os": "Android" } }
  ] }
→ 200 (right after the write to Kafka)
```

### Queries

```http
POST /v1/query/funnel
{ "steps": ["view_product", "add_to_cart", "purchase"], "window": "1h",
  "date_range": ["2026-11-30", "2026-11-30"], "group_by": "context.os" }
```

---

## 5. Data Model

⏱️ 3 min

```
events (a wide, denormalized table)
  event_id (UUID)         — dedup
  event_name
  event_time              — the corrected event time
  received_at             — the server's receive time
  anonymous_id, user_id, resolved_user_id   — identity
  session_id
  context: platform, os, app_version, country, city, device…   — columns
  properties              — typed columns for common ones, a JSON/map for the rest

users (profiles): resolved_user_id, properties, first dates
identity_map: anonymous_id → user_id (stitching)
tracking_plan: event → property schema, owner, version
```

| Decision | Why |
|:---------|:----|
| **A wide, denormalized table** | Analytical queries with no joins — fast in columnar stores |
| Common properties as separate columns | Efficient filters and compression |
| Rare properties in a map/JSON | Flexibility without a schema change for every event |
| `event_id` on every event | A resend by the SDK doesn't create duplicates |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    SDK["📱 SDKs<br/>web, iOS, Android, server"] --> COL["🚪 Collectors<br/>(edge, first-party domain)"]
    COL --> K[["📨 Kafka<br/>raw events"]]
    K --> STR["⚡ Stream processing:<br/>dedup, schema,<br/>bots, geo, stitching, sessions"]
    STR --> K2[["📨 Kafka<br/>processed events"]]
    K2 --> OLAP[("📊 Real-time OLAP<br/>Pinot / Druid / ClickHouse<br/>30 hot days")]
    K2 --> LAKE[("🗃️ The data lake<br/>Iceberg, 13 months")]
    STR --> RT[("⚡ Real-time counters<br/>online now")]
    Q["🔍 The query service<br/>routing, a cache"] --> OLAP & LAKE & RT
    DASH["📈 Dashboards and<br/>the analysis UI"] --> Q
```

🗣️ "Key decisions:
- **SDKs** collect events in batches, survive offline periods, and assign an `event_id`;
- **collectors** at the edge accept quickly and write to Kafka;
- **stream processing** dedups, validates the schema, filters out bots, adds geolocation, stitches users and builds sessions;
- processed events go to **a real-time OLAP store** (30 hot days) and to **the data lake** (the full history);
- the 'online now' counters are computed right in the stream;
- **the query service** routes: fresh data — to OLAP, long periods — to the lake, and caches results."

---

## 7. Deep Dive 1: Collecting Events

> 🎤 "A mobile app was offline, the phone's clock is wrong, and the user has an ad blocker. How do you collect events reliably?"

### The SDK

| Decision | Why |
|:---------|:----|
| **Batches** (every 10 s or 50 events) | Fewer requests, less battery |
| **An offline queue** on the device | Events are saved and sent once the network is back |
| Retries with backoff | The network is unreliable |
| **`event_id` (UUID)** | Resending a batch doesn't create duplicates |
| Sending on page close (`sendBeacon`) | The last events aren't lost |
| Capping the queue size | A week offline doesn't eat the memory |

### The device clock

📘 A phone's clock may be off by hours. Trusting it would shift events into other days. The fix — **correcting with three timestamps**:

```
timestamp   (the device clock at the event)        = 14:05:20
sent_at     (the device clock at sending)          = 14:05:31
received_at (the server clock at receipt)          = 14:12:40

The device clock's offset ≈ received_at − sent_at = +7 min 9 s (ignoring network delay)
The corrected event time = timestamp + offset = 14:12:29
```

### Ad blockers and losses

| Problem | Solution |
|:--------|:---------|
| Ad blockers cut requests to known analytics domains | **A collector on a first-party domain** (`events.shop.example`) or server-side sending |
| Critical events (purchases) mustn't be lost | Send them **from the server**, not only from the client |
| Too many tiny events (scrolling) | Client-side sampling, recording the rate |

### Consent

📘 The SDK doesn't send events (or sends only the strictly necessary ones) before the user consents, where the law requires it. The consent state is part of the event's context.

---

## 8. Deep Dive 2: Stream Processing and Stitching Users

> 🎤 "What happens to an event between Kafka and the store?"

| Step | How |
|:-----|:----|
| **Dedup** | By `event_id` over a window (e.g. 24 h) with per-key state (see [stream processing](../01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md#9-deep-dive-3-windows-triggers-and-state)) |
| **Schema validation** | Against the tracking plan: unknown events and wrong types go to quarantine, not the main table |
| **Bots** | Lists of known agents, behavioral signs (hundreds of events per second from one device) |
| **Geolocation** | Country and city from the IP, after which **the IP is dropped** (privacy) |
| The device | Parsing the User-Agent: OS, browser, device type |
| **Sessions** | A session window: 30 minutes of inactivity closes a session; `session_id` is added to events |
| **Stitching the user** | `anonymous_id` → `user_id` |

### Stitching anonymous and signed-in users

```
Anonymous visitor a_9: viewed 3 products, added one to the cart
Signed into account u_42 → an identify(a_9 → u_42) event
Then paid as u_42

Without stitching: the "view → cart → payment" funnel sees a_9 (no payment) and u_42 (only the payment) — conversion is understated ❌
With stitching: all of a_9's and u_42's events belong to resolved_user_id = u_42 ✅
```

| Approach | How | Trade-off |
|:---------|:----|:----------|
| **Stitching at write time** | a_9's new events after identify are immediately written with u_42 | a_9's past events stay unlinked |
| **Stitching at query time** | An `identity_map` table (an identity graph); the query replaces a_9 with u_42 via a join | Accurate for the whole history, but queries cost more |
| Periodic rewrites | A batch job updates `resolved_user_id` in the history | Delay, load |

> [!IMPORTANT]
> **Senior+ signal:** name the **identity stitching** problem and its effect on funnels and unique user counts. Without it, conversion is understated and the number of users is overstated (one person — several anonymous IDs on different devices).

---

## 9. Deep Dive 3: The OLAP Store

> 🎤 "Where do you store billions of events so that arbitrary queries run within seconds?"

### Requirements for the store

| Requirement | Why |
|:------------|:----|
| Columnar storage with compression | A query reads 3 of 200 columns |
| Indexes for filters | Filtering by country and version without a full scan |
| Real-time ingestion from Kafka | Events are visible within seconds |
| Distributed query execution | Billions of rows — on dozens of nodes in parallel |
| High query concurrency | Thousands of dashboards |

### Options

| System | Strengths | Characteristics |
|:-------|:----------|:----------------|
| **Apache Pinot** | Real-time ingestion from Kafka, rich indexes (inverted, bitmap, star-tree for pre-aggregation), low latency at high concurrency | Created at LinkedIn for user-facing analytics |
| **Apache Druid** | Real-time ingestion, time-based segments, pre-aggregation at ingestion | Similar to Pinot |
| **ClickHouse** | Very fast scans (MergeTree), flexible SQL, funnel functions | Batched ingestion, less suited to high-QPS concurrency without tuning |
| A cloud data warehouse (BigQuery, Snowflake) | Simplicity, huge scans | Freshness of minutes, cost under constant querying |

### Data layout

| Decision | Why |
|:---------|:----|
| Partitions (segments) by time | Queries are almost always bounded by a period |
| Sorting within by (event_name, event_time) or by user | Efficient filters and funnels |
| Skip indexes (min/max, bloom) | Skipping whole blocks |
| Dictionary encoding for string columns | Country, OS, version — few unique values |

### Raw events and pre-aggregates

| | Raw events | Pre-aggregates (cubes) |
|:-|:-----------|:-----------------------|
| Example | Every event with all its properties | The event count by (minute, event, country, platform) |
| Questions | Any | Only over the predefined dimensions |
| Speed and cost | More expensive | Hundreds of times cheaper |
| Use | Exploration, funnels | Dashboards |

📘 It's the same boundary as between [a TSDB and columnar databases](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md#13-deep-dive-8-when-you-dont-need-a-tsdb): pre-aggregates over bounded dimensions are cheap, while arbitrary high-cardinality slices need a columnar store of raw events.

---

## 10. Deep Dive 4: Analytical Queries

> 🎤 "How do you compute the funnel 'view → cart → payment' within an hour?"

### Segmentation

```sql
SELECT context_os, COUNT(*) AS events, uniqHLL(resolved_user_id) AS users
FROM events
WHERE event_name = 'add_to_cart' AND event_time >= '2026-11-30' AND context_country = 'PL'
GROUP BY context_os;
```

### A funnel

📘 For each user, you need to find **an ordered sequence** of steps within the window. That requires grouping events by user and walking through them in time order.

```
User u_42's events (in time order):
  14:00 view_product
  14:05 add_to_cart
  14:40 purchase            → reached step 3 within an hour ✅
User u_7:
  10:00 view_product
  12:30 add_to_cart         → step 2 falls outside the 1 h window from step 1 → only step 1

The result: step 1 — N1 users, step 2 — N2, step 3 — N3; conversion = N3 / N1
```

| Decision | Why |
|:---------|:----|
| Built-in funnel functions (e.g. `windowFunnel` in ClickHouse) | One pass over a user's events |
| Data sorted or distributed by user | Grouping without redistribution |
| Selecting only the funnel steps' events | Less data |

### Retention

```
A cohort: signed up in week W
Day N: the share of the cohort that performed any (or a target) event on day N
A matrix: cohorts as rows, days as columns
```

### Unique users

| Approach | How | Property |
|:---------|:----|:---------|
| An exact COUNT DISTINCT | The set of all IDs | Expensive in memory and time |
| **HyperLogLog** | A sketch of kilobytes, ~1–2% error | **Mergeable**: daily sketches combine into a monthly sketch |
| Theta sketches | Like HLL, plus set intersections and differences | "Users who did A but not B" |

> [!WARNING]
> Unique users can't be added up: 100 uniques on Monday + 100 on Tuesday ≠ 200 uniques over two days. Pre-aggregates must store **sketches**, not numbers.

---

## 11. Deep Dive 5: Real-Time Dashboards and Serving Queries

> 🎤 "Thousands of employees watch 'online now' and 'purchases today' on the main dashboard. How do you avoid taking down the store?"

| Decision | How |
|:---------|:----|
| **Counters in the stream** | "Online now" = unique users over the last 5 minutes — per-minute HLL sketches in stream processing, with the result in a fast store |
| **Pre-aggregates** for dashboards | Per-minute cubes over the main dimensions |
| **A query result cache** | Key = a normalized query + an aligned time interval; past intervals don't change |
| Incremental updates | Today's dashboard = the cache up to the last minute + computing the latest minute |
| Per-query limits | An analyst's heavy query doesn't slow everyone down |
| **Routing** | The last 30 days — OLAP; a year — the data lake (Trino/Spark) or monthly pre-aggregates |

```mermaid
flowchart LR
    Q["A query"] --> R{"The period and type"}
    R -->|"online now"| RT["Stream counters"]
    R -->|"≤ 30 days, a dashboard"| AGG["OLAP pre-aggregates"]
    R -->|"≤ 30 days, exploration"| RAW["OLAP raw events"]
    R -->|"> 30 days"| LAKE["The data lake<br/>(Trino / Spark)"]
```

---

## 12. Deep Dive 6: Data Quality and the Tracking Plan

> 🎤 "After an app release, the 'purchase' event stopped arriving. How do you notice before someone builds a wrong report?"

| Mechanism | How |
|:----------|:----|
| **A tracking plan** | A registry of events: names, properties and types, owners, versions — the source of truth |
| Generating typed SDK code from the plan | Typos in event names become impossible |
| CI checks | App tests verify that key events are sent with the right properties |
| **Validation in the stream** | Unknown events and wrong types go to quarantine, with an alert to the owner |
| **Volume monitoring** per event | A sharp drop or rise relative to normal (by day of week and hour) → an alert: "purchase dropped 95% after release 4.2" |
| Slicing by app version | You immediately see which version broke tracking |
| Fixing past data | Reprocessing partitions from the data lake and reloading OLAP segments |

---

## 13. Deep Dive 7: Privacy and Deleting Data

> 🎤 "A user asks to delete all their data. How do you do that in a columnar store with billions of rows?"

### Minimization

| Decision | Why |
|:---------|:----|
| Consent before collection (where required) | Lawfulness |
| The IP is dropped after geolocation | Don't keep more than needed |
| Personal data (email, phone) isn't sent as properties | The tracking plan forbids it |
| User IDs are internal, not emails | Lower risk |
| Thresholds for small groups in reports | You can't identify a specific person from a slice of 2 users |

### Deletion

| Store | How |
|:------|:----|
| OLAP (columnar) | Deleting by `resolved_user_id` is expensive (rewriting segments); done **in batches** (daily, over accumulated requests) |
| The data lake (Iceberg) | Row-level deletes followed by rewriting files |
| Kafka | A limited topic retention (days) |
| Backups | Retention periods or crypto-shredding |

| Decision | Why |
|:---------|:----|
| **Retention periods** (TTLs) on raw events | Less data — less risk and cost |
| A log of deletion requests and confirmation of completion | Compliance auditing |
| Pseudonymization | Deleting the "internal ID ↔ person" link makes events anonymous |

---

## 14. Deep Dive 8: Cost and Scale

| Lever | How |
|:------|:----|
| **Storage tiers** | 30 hot days in OLAP on SSD, warm data cheaper, history in the data lake |
| Compression and dictionaries | ~10× less space |
| Pre-aggregates for dashboards | Hundreds of times cheaper than queries over raw data |
| **Sampling** for exploratory queries | A query over 10% of users answers quickly and approximately |
| Approximate functions | HLL instead of exact uniques |
| Client-side sampling for very frequent events | Less data at the input |
| Reprocessing from the data lake | Changed the logic — recompute without recollecting (the Kappa architecture) |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A batch is resent | Duplicates | `event_id` and dedup |
| A wrong device clock | Events in the wrong days | Correction via sent_at and received_at |
| Ad blockers | Lost events | A first-party domain, server-side events |
| No identity stitching | Understated conversion, overstated users | identify and an identity graph |
| Unknown events | Junk in the tables | Validation against the tracking plan, quarantine |
| A release broke tracking | Wrong reports | Volume monitoring by event and version |
| Adding up uniques | Wrong numbers | HLL sketches |
| Thousands of dashboards | An overloaded OLAP store | Pre-aggregates, a cache, stream counters |
| A year of data in OLAP | Enormous cost | The data lake and routing |
| A deletion request | Breaking the law if ignored | Batched deletes, TTLs, a log |

---

## 16. What Changes at 10x Scale

> 🎤 "5 million events per second on average?"

| Change | Why |
|:-------|:----|
| **Regional collection** with local Kafka and OLAP | Latency and data laws |
| More pre-aggregation at ingestion | The cost of storing raw events |
| Mandatory sampling for some events | Volume |
| Splitting OLAP by product and team | Isolating load |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Event aggregation and the aggregate store | [Tier 1 · 17](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md) | Pre-aggregates |
| Stream processing, session windows | [Tier 2 · 4F · 01](../01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) | Enrichment and sessions |
| TSDBs versus columnar databases | [Tier 2 · 4C · 06](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md) | Choosing a store |
| Formats and the optimizer | [Tier 2 · 4F · 02](../02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md) | The data lake |
| Metrics and alerts | [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) | Monitoring data quality |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Product analytics** | Arbitrary questions about user behavior |
| **Device clock correction** | Via timestamp, sent_at and received_at |
| **A first-party domain collector** | Getting around ad blockers |
| **Identity stitching** | An anonymous → a signed-in user |
| **An identity graph** | The links between one person's IDs |
| **Sessionization** | Splitting events into sessions by inactivity |
| **Real-time OLAP** | Pinot, Druid, ClickHouse |
| **A wide, denormalized table** | Queries without joins |
| **A funnel** | A user's ordered steps within a window |
| **Cohort retention** | How groups of users come back |
| **HyperLogLog, a theta sketch** | Approximate, mergeable unique counts |
| **A tracking plan** | A registry of events and their schemas |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you compute user paths ("what do people do after the home page")?</b></summary>

For each session, build the sequence of events; aggregate "event → next event" transitions (a graph of transitions with frequencies) — for a dashboard that's a daily pre-aggregate. For arbitrary paths — queries over raw events sorted by session and time.
</details>

<details>
<summary><b>How do you run A/B tests on this system?</b></summary>

Experiment assignment is a user property or an exposure event; metrics are computed per group with proper statistics. To avoid bias, exposure is recorded at the moment the variant is shown, and metrics are computed for stitched users.
</details>

<details>
<summary><b>How does this differ from collecting logs?</b></summary>

Logs are technical, for debugging, unstructured, and kept briefly. Analytics events are product-level, with a strict schema from the tracking plan, kept for months, and analyzed by slicing across users.
</details>

<details>
<summary><b>Why not write events straight into a data warehouse (BigQuery, Snowflake)?</b></summary>

You can, if freshness in minutes is acceptable and queries aren't too frequent: streaming loads, SQL, no infrastructure of your own. For real-time dashboards with thousands of concurrent queries, specialized OLAP systems are cheaper and faster.
</details>

<details>
<summary><b>How do you link one person's website and mobile app events?</b></summary>

Through sign-in: identify on each device links its anonymous ID to a single user_id; the identity graph combines everything. Without sign-in — only probabilistic methods, which are restricted by privacy laws.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Trusting the device's time | Events in the wrong days | Correction with three timestamps |
| No event_id | Duplicates on retries | A UUID and dedup |
| Purchases only from the client | Losses due to ad blockers | Server-side events |
| No identity stitching | Wrong funnels | identify, an identity graph |
| Pre-aggregates only | New questions can't be answered | Plus raw events |
| Raw events only | Expensive dashboards | Plus pre-aggregates |
| Adding up unique users | Overcounting | HLL sketches |
| A year of data in hot OLAP | Enormous cost | Storage tiers, the data lake |
| No tracking plan | Chaos in names and types | A registry, code generation, checks |
| Storing IPs and personal data | Risks and violations | Minimization, TTLs, deletion |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> SDKs collect events in batches with an offline queue and a UUID event_id; time is corrected via timestamp, sent_at and received_at; first-party domain collectors write to Kafka; critical events (purchases) are sent from the server. Stream processing: dedup by event_id, validation against the tracking plan with a quarantine, filtering out bots, geolocation then dropping the IP, parsing the device, 30-minute inactivity sessions, stitching anonymous_id → user_id (identify and an identity graph — otherwise conversion is understated). Processed events go to real-time OLAP (Pinot / Druid / ClickHouse: columns, compression, indexes, time segments, a wide denormalized table) for 30 hot days and to the data lake (Iceberg) for 13 months. Queries: segmentation, funnels (ordered steps per user within a window), cohort retention; uniques — HLL/theta sketches (never add up numbers). Dashboards — stream counters, pre-aggregates, a cache of immutable intervals; routing: fresh data — OLAP, long periods — the lake. Quality — a tracking plan, CI checks, volume monitoring by event and version. Privacy — consent, minimization, TTLs, batched deletes. Cost — storage tiers, pre-aggregates, sampling.

### Self-check

- [ ] I can design reliable event collection from clients
- [ ] I can correct a device's clock
- [ ] I can list the stream processing steps
- [ ] I can explain identity stitching and its effect on metrics
- [ ] I can choose an OLAP store and a data layout
- [ ] I can explain why both raw events and pre-aggregates are needed
- [ ] I can compute a funnel and retention
- [ ] I can explain why uniques can't be added up
- [ ] I can design real-time dashboards
- [ ] I can ensure data quality and privacy

### Further reading

- Im et al., *Pinot: Realtime OLAP for 530 Million Users* (SIGMOD 2018)
- Yang et al., *Druid: A Real-time Analytical Data Store* (SIGMOD 2014)
- ClickHouse documentation: MergeTree, windowFunnel, uniqHLL12
- Flajolet et al., *HyperLogLog* (2007); Apache DataSketches documentation (theta)
- The [Tier 1 · 17](../../../02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.md) and [Tier 2 · 4F · 01](../01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) walkthroughs
