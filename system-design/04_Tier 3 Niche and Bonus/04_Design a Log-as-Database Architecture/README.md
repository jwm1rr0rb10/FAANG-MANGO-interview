**English** | [Русский](README.ru.md)

# Tier 3 · 04. The Log-as-Database Architecture

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** an event log as the source of truth instead of mutable tables, event sourcing and aggregates, commands and events, enforcing invariants and optimistic concurrency on the aggregate version, the event store (partitions, ordering, durability, indefinite retention), materialized views (projections) and keeping them consistent with the log, replay and rebuilding views, aggregate snapshots, evolving event schemas, processes across aggregates (sagas) and exactly-once, read-your-writes, deleting personal data from an immutable log, when this approach is not needed
> **Builds on:** [Fundamentals · 09 Messaging](../../01_Fundamentals/09_Messaging/README.md#2-queue-vs-log), [Tier 1 · 18 Message Queue](../../02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.md#7-deep-dive-1-the-partitioned-log), [Fundamentals · 11 Distributed Transactions](../../01_Fundamentals/11_Distributed%20transactions/README.md#11-outbox-and-inbox), [Tier 2 · 4F · 01 Stream Processing](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md#11-deep-dive-5-end-to-end-exactly-once), [Tier 2 · 4D · 04 Ledger](../../03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/04_Design%20a%20Double-Entry%20Ledger%20or%20Wallet/README.md)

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
5. [Data Model: Events and Views](#5-data-model-events-and-views)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: The Log as the Source of Truth](#7-deep-dive-1-the-log-as-the-source-of-truth)
8. [Deep Dive 2: Commands, Invariants and Concurrency](#8-deep-dive-2-commands-invariants-and-concurrency)
9. [Deep Dive 3: The Event Store](#9-deep-dive-3-the-event-store)
10. [Deep Dive 4: Materialized Views](#10-deep-dive-4-materialized-views)
11. [Deep Dive 5: Replay, Rebuilds and Snapshots](#11-deep-dive-5-replay-rebuilds-and-snapshots)
12. [Deep Dive 6: Evolving Event Schemas](#12-deep-dive-6-evolving-event-schemas)
13. [Deep Dive 7: Processes Across Aggregates and Consistency](#13-deep-dive-7-processes-across-aggregates-and-consistency)
14. [Deep Dive 8: Deleting Data, Cost and When to Use It](#14-deep-dive-8-deleting-data-cost-and-when-to-use-it)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Every database already contains a log: the WAL in Postgres, the binlog in MySQL, the replication journal. Tables are just a **cache of the latest state** built from that log. The log-as-database architecture (popularized by Jay Kreps — "The Log" — and Martin Kleppmann — "Turning the Database Inside Out") makes this log **explicit and shared**:

- the source of truth is an **immutable, ordered sequence of events** ("order placed", "payment succeeded", "item shipped");
- every other store — Postgres for the API, Elasticsearch for search, Redis for caching, a warehouse for analytics — is a **derived view** built by reading the log;
- any view can be **rebuilt** from scratch by reading the log from the beginning.

This solves the dual-write problem (you write to one place — the log), gives a full audit trail and a "time machine", and lets you add new views retroactively. The price is eventual consistency between writes and reads, the difficulty of evolving events, deleting data from an immutable log, and engineering discipline.

| What is being tested | Where it shows up in the problem |
|:---------------------|:---------------------------------|
| Understanding logs and replication | The log as the source of truth |
| Domain modelling | Events, commands, aggregates |
| Concurrency | Aggregate versions, a single writer |
| Derived data | Projections, offsets, idempotency |
| Evolution | Event schemas, upcasting |
| Distributed processes | Sagas, exactly-once |
| Regulation | Deleting from an immutable log |

> [!TIP]
> A good opening: "I will write **facts** — events — into a partitioned log where ordering is guaranteed within an aggregate. Every read table is a projection that consumers build from the log, storing it together with their offset. A write checks invariants against the aggregate's state and commits the event with an expected version. A new feature is a new projection replayed from the start of the log."

---

## 1. Problem Statement

> 🎤 "Design an orders and accounts platform where the source of truth is an event log. You need read APIs, search, analytics and notifications. Explain how writes, reads, rebuilds and evolution work."

**Scenarios:**

```
POST /orders → validation → an OrderPlaced event in the log → the API returns 201
The "user's orders" projection in Postgres updates within ~100 ms
The Elasticsearch projection for support search updates within ~1 s
The notification service reads OrderShipped → sends an email (once)
A new analytics metric "time from payment to shipment" → a new projection over 5 years of log
A projection bug computed discounts wrongly → fix the code, rebuild the projection
A user opens "my orders" right after checkout → sees their order (read-your-writes)
A user asks for their data to be deleted (GDPR) → the log is immutable, but personal data must disappear
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| Interfaces and data | 4 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Volume? | ~50M events a day, peaks up to 10k/s | A partitioned log |
| How long to keep it? | Forever (audit, rebuilds) | Tiered storage, snapshots |
| How many readers? | Dozens of projections and services | A log with many independent consumers |
| Visibility latency? | Reading your own changes — immediately, the rest — seconds | Read-your-writes, acceptable eventual consistency |
| Strict invariants? | You cannot debit more than the balance or pay for an order twice | Checks on write, per-aggregate concurrency |
| Audit? | Full change history, who and why | An event = a fact with metadata |
| Regulation? | GDPR, deleting personal data | Crypto-shredding, moving PII out |
| External side effects? | Emails, payments at a provider | Do not repeat them on replay |

### Functional requirements

1. Accepting commands, checking invariants, writing events.
2. Storing events with ordering and indefinite retention.
3. Building and updating read projections.
4. Rebuilding projections and creating new ones from history.
5. Processes across aggregates (order → payment → reservation → shipment).
6. Evolving event schemas.
7. Deleting personal data.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Durability | An acknowledged event is never lost | It is the data |
| Ordering | Strict within an aggregate | State = a fold in order |
| Write latency | p99 < 50 ms | A synchronous API |
| Projection lag | p99 < 1–2 s | User experience |
| Rebuilds | A 5-year projection in hours, not weeks | Bug fixes, new features |
| Idempotency | A retried command or event does not duplicate the effect | Retries everywhere |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Events:           50M/day ≈ 580/s on average, peak ~10k/s
Event size:       ~1 KB (payload + metadata)
Volume:           50 GB/day → ~18 TB/year → ~90 TB over 5 years (× replication factor 3 in the hot tier)

Replaying the whole 5-year log (~90 TB):
  at 1 GB/s in total → ~25 h
  at 5 GB/s (100 partitions × 50 MB/s) → ~5 h
  → rebuilds are feasible but planned; partition-level parallelism is needed

An aggregate with a long history (e.g. an account with 1M operations):
  loading by folding: 1M events × ~5 µs = 5 s → unacceptable for every command
  → a state snapshot every ~1,000 events → load the snapshot + ≤ 1,000 events

Projections:      30 consumers × 10k events/s at peak = 300k event reads/s from the log
                  → the log must serve many independent read streams (sequential reads, page cache)
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A 10k/s peak with per-aggregate ordering | Partitioning by aggregate ID |
| 90 TB over 5 years | Tiered storage (hot + object storage) |
| Replay takes hours | Parallel rebuilds, blue/green projections |
| Long aggregates | Snapshots |
| Many consumers | A log with sequential reads, not a queue |

---

## 4. Interfaces

⏱️ 2 min

```
Commands (writes):
  POST /orders                    { idempotency_key, items, ... } → 201 { order_id, version, log_position }
  POST /orders/{id}/pay           { idempotency_key, expected_version } → 200 | 409 Conflict

Event store:
  append(stream_id, expected_version, events[]) → new_version, position | WrongExpectedVersion
  read(stream_id, from_version)                 → events
  subscribe(from_position)                      → a stream of all events (per partition)

Queries (reads from projections):
  GET /users/{id}/orders?min_position=123456    → wait until the projection reaches the position (read-your-writes)
  GET /search/orders?q=...
```

| Interface | Properties |
|:----------|:-----------|
| Command | Synchronous, idempotent, may be rejected on an invariant or a version |
| Event | Immutable, ordered within the aggregate's stream |
| Projection | Eventual consistency, knows its offset |

---

## 5. Data Model: Events and Views

⏱️ 3 min

```json
{
  "event_id": "01J…",                 // unique, for idempotency
  "stream_id": "order-8842",          // the aggregate
  "version": 3,                       // the event's number within the aggregate's stream
  "type": "OrderPaid",
  "schema_version": 2,
  "occurred_at": "2026-12-02T12:03:11Z",
  "causation_id": "cmd-…",            // which command caused it
  "correlation_id": "checkout-…",     // which process
  "actor": "user-42",
  "data": { "payment_id": "pay-…", "amount": "120.00", "currency": "PLN" }
}
```

| Store | What | Role |
|:------|:-----|:-----|
| Event log | All events | Source of truth |
| Aggregate snapshots | State at version N | Faster loading |
| Projections (Postgres, ES, Redis, warehouse) | Read views + offset | Derived, rebuildable |
| Idempotency table | Command key → result | Protection against retries |
| PII encryption key store | A key per data subject | Crypto-shredding |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    C["👤 Client"] --> CMD["Command handler:<br/>load aggregate,<br/>check invariants"]
    CMD --> LOG["📜 Event log<br/>partitioned by aggregate,<br/>retained forever"]
    CMD -.->|"snapshots"| SNAP["Aggregate<br/>snapshots"]
    LOG --> P1["Projection:<br/>orders in Postgres"]
    LOG --> P2["Projection:<br/>search in Elasticsearch"]
    LOG --> P3["Projection:<br/>analytics"]
    LOG --> PM["Process manager<br/>(saga)"]
    LOG --> NOTIF["Notifications"]
    PM -->|"commands"| CMD
    Q["👤 Queries"] --> P1
    Q --> P2
    LOG -.->|"old segments"| COLD["Object<br/>storage"]
```

🗣️ "The key decisions:
- **writes** go only through the command handler: it loads the aggregate (snapshot + recent events), checks invariants and appends events **with an expected version**;
- the **log** is partitioned by aggregate ID: ordering within an aggregate is strict, and partitions scale writes and reads;
- **projections** are independent consumers; each builds its own view and stores its offset **in the same transaction** as the data;
- **processes** across aggregates are run by process managers: they read events and send commands;
- **old segments** of the log move to object storage but remain readable for replay."

---

## 7. Deep Dive 1: The Log as the Source of Truth

> 🎤 "How is this different from an ordinary database with an orders table?"

### State vs history

| | A state table | An event log |
|:-|:--------------|:-------------|
| What is stored | The current state, the past is overwritten | All facts, state is derived |
| Why the order has this status | Unknown (without a separate audit) | Visible from the events |
| A new question about the past | Impossible if the data was not kept | Recompute from history |
| Several stores | Dual writes or CDC | Everyone reads one log |
| Wrong logic | Corrupted data forever | Fix the code and rebuild |

📘 **Dual writes are the main problem the log solves.** A service writes to Postgres and to Elasticsearch and sends an event to Kafka. If one write fails, the stores diverge forever, and writes from different threads land in different orders. The solutions: an [outbox](../../01_Fundamentals/11_Distributed%20transactions/README.md#11-outbox-and-inbox) or [CDC](../../01_Fundamentals/11_Distributed%20transactions/README.md#12-cdc-change-data-capture) from the database (the database's log becomes the shared one) — or the log as the primary write. In all three cases **there is exactly one place you write to**, and everything else is derived.

### Three degrees of "log as database"

| Approach | Source of truth | When |
|:---------|:----------------|:-----|
| **CDC** | DB tables; the log is their changes | An existing system that needs to distribute its data |
| **Outbox** | The DB + events in the same transaction | A service with its own DB publishing domain events |
| **Event sourcing** | The event log; tables are projections | History, audit and a complex domain matter (finance, orders) |

🗣️ "For accounts and orders I would choose event sourcing inside those services, and plain tables with CDC for simple reference data. Mixing is normal: event sourcing is a decision for specific aggregates, not a religion for the whole system."

### Events are facts

- Names in the past tense: `OrderPaid`, not `PayOrder`.
- An event carries **enough data** that projections do not need to call other services at processing time (otherwise a replay three years later would read data that has since changed).
- Events **never change**. A mistake is corrected with a new event (`PaymentRefunded`, `OrderCorrected`), as in accounting — a reversal, not an erasure ([ledger](../../03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/04_Design%20a%20Double-Entry%20Ledger%20or%20Wallet/README.md)).

---

## 8. Deep Dive 2: Commands, Invariants and Concurrency

> 🎤 "The log is append-only. How do you avoid charging twice?"

### The aggregate

An **aggregate** is a consistency boundary: a set of data whose invariants are checked atomically (an order, an account). The aggregate's event stream is `order-8842`, `account-17`.

### Handling a command

```mermaid
sequenceDiagram
    participant API as API
    participant H as Command handler
    participant ES as Event store
    API->>H: PayOrder(order-8842, idempotency_key)
    H->>ES: Read snapshot + events of order-8842
    ES-->>H: State: Placed, version 2
    Note over H: Invariant: only an order<br/>in status Placed can be paid
    H->>ES: append(order-8842, expected_version=2, OrderPaid)
    alt version is still 2
        ES-->>H: OK, version 3, position 991204
        H-->>API: 200, position 991204
    else someone wrote first
        ES-->>H: WrongExpectedVersion
        Note over H: Reread and re-check<br/>the invariant
    end
```

📘 **Optimistic concurrency on the version.** Two concurrent `PayOrder` commands both read version 2 and both check "status Placed", but only one can append with `expected_version=2`. The other gets a conflict, rereads (now the status is Paid) and is rejected. It is a CAS at the level of the aggregate's stream — like the table-pointer CAS in a [lakehouse](../03_Design%20a%20Data%20Lakehouse%20%28Iceberg%20or%20Delta%20Lake%29/README.md#9-deep-dive-3-atomic-commits-and-concurrency), but for one aggregate.

### The alternative — a single writer

All of an aggregate's commands are routed to one partition processed by **one thread** (like an actor). There are no conflicts, and ordering is natural. The price is routing and handing over partition ownership on failure (with [fencing](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md#12-deep-dive-6-fencing-tokens), or there will be two owners after a network split).

### Invariants across several aggregates

| Invariant | Problem | Solution |
|:----------|:--------|:---------|
| A unique email | The check spans all users, but the aggregate is one user | A separate "email reservation" aggregate (stream `email-<hash>`): reserve first, then create the user |
| Do not sell more than the stock | Stock is the product aggregate, the order is another aggregate | A saga: order → a "reserve" command to the product aggregate → an ok/fail event |
| A sum across several accounts | Not atomic across two streams | A transfer as a process with compensation, or a single "transfer" aggregate |

> [!WARNING]
> Checking an invariant against a **projection** is a trap: the projection lags, and two commands will both see "email is free". Invariants are checked only against the aggregate state loaded from the log, with version-based concurrency.

### Command idempotency

The client sends an `idempotency_key`. The handler stores key → result (or the key goes into the event's metadata and is checked against the stream). A retry returns the same result without creating a second event.

---

## 9. Deep Dive 3: The Event Store

> 🎤 "Where do you keep the log: Kafka, a dedicated event database or Postgres?"

| Option | Pros | Cons |
|:-------|:-----|:-----|
| **A Kafka-like log** | Huge throughput, many consumers, [partitions and replication](../../02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.md#7-deep-dive-1-the-partitioned-log), tiered storage | No per-aggregate-stream `expected_version` out of the box, reading one aggregate means scanning a partition |
| **A dedicated event store** (EventStoreDB and similar) | Per-aggregate streams, optimistic concurrency, subscriptions | A smaller ecosystem and scale |
| **A table in Postgres** (`stream_id, version, data`, unique index) | Transactions, version uniqueness gives concurrency, simple | Write scale of one DB, publishing to subscribers via CDC or polling |

🗣️ "A practical combination: **writes** go to an events table in a sharded transactional database (the unique key `(stream_id, version)` gives optimistic concurrency and fast aggregate reads), and **distribution** happens via CDC into a Kafka-like log that every projection reads. Then the Kafka log is an exact copy, ordered per aggregate."

### Partitioning and ordering

- Partition key = aggregate ID → all of an aggregate's events in one partition → ordering preserved.
- Ordering **between** aggregates is not guaranteed — and is not needed: projections that care about global ordering (rarely) use a position in a global sequence or a single-partition stream.
- A hot aggregate (say, a marketplace account with thousands of operations a second) bottlenecks one partition. The fix is to split the aggregate into several sub-accounts whose total is aggregated.

### Durability

- A write is acknowledged after replication to a quorum (`acks=all`, at least 2 in-sync replicas out of 3).
- **Indefinite retention**: retention = ∞, old segments move to object storage ([tiered storage](../../02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.md#13-deep-dive-7-retention-compaction-and-tiered-storage)).
- You **must not** enable key-based compaction on the event log: it keeps only the latest value per key and destroys history. Compaction suits state-snapshot topics, not a journal of facts.

> [!IMPORTANT]
> Senior+ signal: the event log is a **database**, not a "message bus". Database requirements apply to it: backups, indefinite retention, access control, disaster recovery. A misconfigured seven-day retention deletes the source of truth.

---

## 10. Deep Dive 4: Materialized Views

> 🎤 "How are read tables built, and how do you avoid losing or duplicating an event?"

### A projection

```
for event in log.subscribe(from=saved_offset):
    begin transaction (in the projection's store)
        apply(event)                 # UPDATE orders_view ... / INSERT ...
        save_offset(event.position)  # in the same transaction
    commit
```

📘 **Why the offset is stored with the data.** If you store the offset separately (say, a Kafka commit) after writing to Postgres, a crash in between causes reprocessing; before it, a loss. Writing "data + offset" atomically in one transaction gives **exactly-once in effect** without distributed transactions. If the store is not transactional (Elasticsearch), updates are made **idempotent**: the document stores the aggregate version, and an event with a version ≤ the stored one is skipped.

### Different projections, different stores

| Projection | Store | Why |
|:-----------|:------|:----|
| A user's orders | Postgres | API, filters, pagination |
| Support search | Elasticsearch | Full-text search |
| Account balance | Redis / Postgres | Fast reads |
| Analytics | A columnar warehouse / lakehouse | Reports ([Tier 3 · 02](../02_Design%20a%20Columnar%20Analytics%20Database%20%28BigQuery-like%29/README.md)) |
| A relationship graph for anti-fraud | A graph database | Relationships |

Each projection has **its own schema, optimal for its queries** (CQRS — separating the write model from the read models).

### Read-your-writes

A user placed an order and immediately opened "my orders", but the projection is 200 ms behind.

| Technique | How |
|:----------|:----|
| **Wait for a position** | The command returns the event's position, the read passes `min_position`; the projection waits until its offset ≥ the position (with a timeout) |
| **Answer from the command** | The client shows the command's result right away, without reading the projection |
| **Read the aggregate** | For a "single order" screen — load the aggregate from the log directly |

### Monitoring

The key metric is each projection's **lag** (head of log position − projection offset, in events and in seconds). A stalled projection is a silent failure: data goes stale with no errors.

> [!WARNING]
> A "poison" event on which a projection crashes stops it forever. You need an alert on lag, the ability to skip or park the event in a separate queue with an explicit decision, and a code fix followed by a rebuild.

---

## 11. Deep Dive 5: Replay, Rebuilds and Snapshots

> 🎤 "A bug was found in a projection, and a new team needs a new projection over 5 years. How?"

### Rebuilding (blue/green)

```mermaid
flowchart LR
    LOG["📜 Log"] --> V1["Projection v1<br/>(serving reads)"]
    LOG --> V2["Projection v2<br/>(replay from position 0)"]
    V2 -->|"caught up with the head"| SW["Switch reads<br/>to v2"]
    SW --> DROP["v1 is dropped"]
```

1. Start the new projection version into a **new store** (new tables or index), from position 0.
2. The old one keeps serving reads.
3. When the new one has caught up with the head (lag ≈ 0) and passed checks — switch reads over.
4. Drop the old one.

### Replay speed

From the estimates: ~90 TB over 5 years — 5 to 25 hours depending on parallelism. To speed it up:
- **parallel by partition** (ordering matters only within an aggregate);
- **batched writes** into the projection store (bulk inserts instead of row-by-row UPDATEs), indexes disabled during the load;
- reading old segments directly from object storage, bypassing the brokers;
- for analytical projections — a batch engine (Spark) over the log archive instead of a per-event consumer.

### Side effects during replay

A "notifications" projection would resend five years of emails on replay. The rule: **side effects** (emails, payments, external API calls) live only in handlers that are never rewound to the start, and they are idempotent (key = event_id, a table of what was sent). During rebuilds, "pure" projections are rewound and "effectful" ones are not.

### Aggregate snapshots

For an aggregate with a million events:

```
snapshot: { stream_id, version: 999000, state: {...}, snapshot_schema: 3 }
loading:  snapshot + events 999001..current
```

- Snapshots are a **cache**, not a source of truth: they can be deleted and recomputed.
- A snapshot is versioned together with the folding code: when the logic changes, old snapshots become invalid and are recomputed.

---

## 12. Deep Dive 6: Evolving Event Schemas

> 🎤 "The OrderPlaced event looked different five years ago. How do projections read it?"

The log is immutable, so **every version of an event lives forever**, and code has to read all of them.

| Technique | How |
|:----------|:----|
| **Compatible changes** | Add optional fields with defaults; do not remove fields or change their meaning |
| **A schema registry** | Each event references a schema version, the registry checks compatibility on publish (Avro/Protobuf) |
| **Upcasting** | On read, an old event is transformed into the current version (`OrderPlaced v1 → v2`: add `currency = 'PLN'`) — one transformation layer in front of all consumers |
| **A new type** | If the meaning changed — a new event (`OrderPlacedV2` or a different name), the old one remains |
| **Rewriting the log** | A last resort: copying the log into a new one with transformation. It breaks positions and the audit trail — avoid it |

> [!IMPORTANT]
> Senior+ signal: events are a **public contract** with the future, including consumers that do not exist yet. So they are designed like an API: clear names, business meaning, no internal implementation details (not "field status changed from 3 to 4" but "order paid").

### Internal and external events

- **Internal** (event sourcing of an aggregate) — detailed, owned by one service, can change along with the code via upcasting.
- **Integration** events (for other services) — a stable contract, published separately, often "enriched" and coarser.

Mixing them means every change to the internal model breaks other teams' services.

---

## 13. Deep Dive 7: Processes Across Aggregates and Consistency

> 🎤 "Checkout touches the order, the warehouse and payment. How do you do this without a distributed transaction?"

### A process manager (saga)

```mermaid
sequenceDiagram
    participant O as Order
    participant PM as Checkout process
    participant I as Warehouse
    participant P as Payment
    O->>PM: OrderPlaced
    PM->>I: ReserveStock
    I->>PM: StockReserved
    PM->>P: ChargePayment
    alt payment succeeded
        P->>PM: PaymentCaptured
        PM->>O: ConfirmOrder
    else declined
        P->>PM: PaymentFailed
        PM->>I: ReleaseStock
        PM->>O: CancelOrder
    end
```

- The process manager is itself an aggregate with its own event stream (its state is recovered after a crash).
- Each step is a command to another aggregate, and the reply is an event.
- Failures trigger **compensating commands** ([sagas](../../01_Fundamentals/11_Distributed%20transactions/README.md#6-sagas)).

### Exactly-once from log to log

A process reads an event and writes a command or event to another stream. To avoid duplicates on a crash:
- **receiver idempotency** on `causation_id` / `event_id` (the main technique);
- or log transactions: read-process-write atomically with the offset commit ([exactly-once in stream processing](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md#11-deep-dive-5-end-to-end-exactly-once)).

### What consistency you get

| Where | Consistency |
|:------|:------------|
| Within an aggregate | Strong (serializable by version) |
| Across aggregates | Eventual, via processes and compensation |
| Projections | Eventual, with read-your-writes by position |
| Between projections | May diverge temporarily (different lag) |

🗣️ "This must be said plainly: a screen may show an order in search before it shows up in the order list. If that is unacceptable for some screen, it reads one projection or waits for one position across all of them."

---

## 14. Deep Dive 8: Deleting Data, Cost and When to Use It

### GDPR in an immutable log

Deleting an event from the middle of the log breaks immutability, positions and rebuilds. Options:

| Approach | How | Downsides |
|:---------|:----|:----------|
| **Crypto-shredding** | An event's personal fields are encrypted with the subject's key; deletion = destroying the key ([4I · 03](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md#9-deep-dive-3-crypto-shredding)) | Managing millions of keys, projections must survive "unreadable" fields |
| **PII outside the log** | The event holds only a `customer_ref`, the data lives in a separate mutable store | Replay depends on an external store |
| **Rewriting segments** | Background rewriting of old segments without the subject's data | Complex, breaks "immutability" |

In addition: delete the data from **every projection** — for them it is an ordinary deletion (a `CustomerDataErased` event processed by projections) — and make sure a rebuild does not bring the data back (the key is destroyed, the fields are empty).

### Cost

| Item | How to manage it |
|:-----|:-----------------|
| Storing the log forever | Tiered storage, compression, object storage |
| Many projections | Each has its own store and compute; delete the unneeded ones |
| Replay | Plan it, do it in batch |
| Development complexity | Team training, templates, libraries |

### The benefits you pay for

- a full audit trail and explainability ("why is the balance this");
- new views and analytics retroactively;
- fixing bugs by rebuilding;
- debugging: reproduce the state at any moment;
- natural integration: other services subscribe to events.

### When it is **not** needed

- Simple CRUD where history has no value (a product catalogue, settings).
- The team is not ready for eventual consistency and event evolution.
- You need complex ad hoc queries with immediate consistency over all data — a DB with CDC for everything else is simpler.

> [!TIP]
> In an interview a strong answer sounds like this: "Event sourcing for aggregates where history is the business value (money, orders, permissions). Everything else is ordinary tables, and we get the integration log through an outbox or CDC."

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we defend |
|:---------|:-------------|:--------------|
| Dual writes to several stores | Permanent divergence | One log, everything else is projections |
| An invariant checked on a projection | Double charges, duplicate emails | Check against the aggregate with a version |
| Two commands at once | An invariant is violated | expected_version or a single writer |
| A 7-day retention by mistake | Loss of the source of truth | Indefinite retention, backups, config control |
| Key compaction on the log | Loss of history | Do not enable it on a journal of facts |
| Offset separate from data | Losses or duplicates | Atomically in one transaction, or idempotency |
| A poison event | The projection stops | Lag alerts, deferred processing |
| Replay sends emails | Thousands of emails | Effects are never rewound, idempotency |
| An aggregate with a million events | Slow commands | Snapshots |
| A hot aggregate | A partition bottleneck | Splitting the aggregate |
| An incompatible event change | Projections crash | Schema registry, upcasting |
| A user cannot see their order | Bad experience | Waiting for a position |
| GDPR | PII in an immutable log | Crypto-shredding, PII outside the log |

---

## 16. What Changes at 10x Scale

> 🎤 "500M events a day and hundreds of projections?"

| Change | Why |
|:-------|:----|
| More partitions, a sharded event store | Writes |
| Tiered storage and reading the archive directly from object storage | Volume and replay |
| Rebuilding projections with batch engines | Hours → minutes |
| A projection platform (templates, lag monitoring, self-service) | Hundreds of teams |
| A stricter split between internal and integration events | Coupling between teams |
| A catalogue of events and owners | Discovery and governance |

---

## 17. Key Concepts and New Terms

### What is applied

| Concept | Where it is covered | How it is applied here |
|:--------|:--------------------|:-----------------------|
| Queue vs log, outbox | [Fundamentals · 09](../../01_Fundamentals/09_Messaging/README.md) | The log as the foundation |
| Partitioned log, retention, tiered storage | [Tier 1 · 18](../../02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.md) | The event store |
| Sagas, outbox, CDC | [Fundamentals · 11](../../01_Fundamentals/11_Distributed%20transactions/README.md) | Processes and integration |
| Exactly-once | [Tier 2 · 4F · 01](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) | Projections and processes |
| Ledger, reversals | [Tier 2 · 4D · 04](../../03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/04_Design%20a%20Double-Entry%20Ledger%20or%20Wallet/README.md) | Correcting mistakes with new events |
| Fencing | [Tier 2 · 4C · 02](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md) | A single writer |
| Crypto-shredding | [Tier 2 · 4I · 03](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md) | GDPR |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Event sourcing** | State = a fold over immutable events |
| **Aggregate** | A consistency boundary and an event stream |
| **Command / event** | An intention (may be rejected) / an accomplished fact |
| **expected_version** | Optimistic concurrency on the aggregate's stream |
| **Projection** | A derived view built from the log |
| **CQRS** | Different models for writes and for reads |
| **Replay** | Rereading the log from the beginning |
| **Blue/green projections** | Rebuilding alongside and switching over |
| **Aggregate snapshot** | A cache of the state at a version |
| **Upcasting** | Transforming old event versions on read |
| **Process manager** | An aggregate coordinating steps across aggregates |
| **Log position** | For read-your-writes and offsets |
| **Internal / integration events** | A service's details / a public contract |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How is event sourcing different from CDC?</b></summary>

CDC publishes changes to table rows ("status: 3 → 4") — a technical log, while the source of truth remains the tables. Event sourcing stores domain facts ("order paid") as the source of truth. CDC is easier to retrofit into an existing system; event sourcing gives business meaning and a history of intent.
</details>

<details>
<summary><b>How do you produce a report "the state of all accounts on December 31"?</b></summary>

A projection replayed up to the position corresponding to December 31 23:59:59 (by `occurred_at` or by position), or a temporary projection that stops at that mark. For frequent queries — a projection storing state by date (bi-temporal).
</details>

<details>
<summary><b>What do you do with an event written by mistake?</b></summary>

Do not delete it. Append a compensating event (`PaymentReversed`, `OrderCorrected`), like a reversal in accounting. Projections process it as an ordinary fact. History stays honest: there was a mistake and its correction.
</details>

<details>
<summary><b>How do you test aggregates?</b></summary>

The given-when-then format: given (a list of past events) → when (a command) → then (the expected new events or an error). The tests do not depend on a database and are very readable. Projections are tested as a function "events → state".
</details>

<details>
<summary><b>Can you use Kafka as the only database?</b></summary>

You can for distributing and storing the log, but writes that enforce invariants need per-aggregate optimistic concurrency, which Kafka does not have at the key level. Solutions: a single writer per partition (with fencing), or writing to a transactional event store + CDC into Kafka.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it is bad | ✅ How to do it right |
|:----------|:--------------|:---------------------|
| Dual writes to a DB and a log | Divergence | One write point |
| Event sourcing for everything | Complexity without benefit | Only where history matters |
| Events as field changes | No business meaning, a fragile contract | Domain facts |
| Deleting or changing events | Lost history, broken replay | Compensating events |
| Invariants on projections | Races | On the aggregate with a version |
| Compaction or short retention | Loss of the source of truth | Indefinite retention |
| Offset separate from data | Duplicates and losses | One transaction or idempotency |
| Side effects during replay | Repeated emails and payments | Separate idempotent handlers |
| No snapshots for long aggregates | Slow commands | Snapshots |
| Breaking the event format | Projections crash | Compatibility, upcasting, a registry |
| Internal events exposed externally | Coupling between services | Separate integration events |
| Ignoring GDPR | Personal data forever | Crypto-shredding |

---

## 20. Cheat Sheet and Self-Check

### The 30-second answer

> The source of truth is an immutable log of domain events (past-tense facts with an ID, a version and a cause); tables are projections. This removes dual writes and gives an audit trail, time travel, rebuilds and new views retroactively. Writes: the command handler loads the aggregate (snapshot + tail of events), checks invariants and appends events with expected_version (or a single writer per partition with fencing), idempotency by command key; cross-aggregate invariants use reservation aggregates and sagas. Storage: partitions by aggregate ID, quorum replication, indefinite retention with tiered storage, no compaction; often an events table in a transactional DB + CDC into Kafka. Projections: the offset in the same transaction as the data, or idempotent updates by version, a schema tailored to queries (CQRS), lag monitoring, read-your-writes by waiting for a position. 50M events/day ≈ 90 TB over 5 years, replay 5–25 h → parallel by partition, bulk writes, blue/green. Side effects are never rewound. Evolution: compatible changes, a schema registry, upcasting, new types; internal and integration events kept separate. Processes across aggregates — process managers with compensation. GDPR — crypto-shredding or PII outside the log. Use it only where history is the business value.

### Self-check

- [ ] I can explain why a table is a cache of the log
- [ ] I can compare CDC, outbox and event sourcing
- [ ] I can design events as domain facts
- [ ] I can explain command handling with expected_version
- [ ] I can handle invariants across aggregates
- [ ] I can choose an event store and explain why without compaction
- [ ] I can build a projection with exactly-once effect
- [ ] I can provide read-your-writes
- [ ] I can plan a rebuild and protect side effects
- [ ] I can evolve event schemas
- [ ] I can delete personal data from an immutable log
- [ ] I can say when this approach is not needed

### Further reading

- Jay Kreps, *The Log: What every software engineer should know about real-time data's unifying abstraction* (2013)
- Martin Kleppmann, *Turning the Database Inside Out* (2014) and *Designing Data-Intensive Applications*, ch. 11–12
- Martin Fowler, *Event Sourcing* and *CQRS*
- Greg Young, *Versioning in an Event Sourced System*
- Vaughn Vernon, *Implementing Domain-Driven Design* — aggregates
- The walkthroughs [Tier 1 · 18](../../02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.md) and [Fundamentals · 11](../../01_Fundamentals/11_Distributed%20transactions/README.md)
