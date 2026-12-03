**English** | [Русский](README.ru.md)

# Tier 2 · 4G · 08. A Multi-Tenant SaaS Platform

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** isolation models (silo, pool, bridge), data isolation in a shared database (tenant_id, row-level security), the tenant context from the token, routing and placement across cells, shuffle sharding, large tenants and the long tail, noisy neighbors (quotas, fair queues, database limits), the tenant lifecycle (onboarding, migration, deletion), per-tenant encryption keys and BYOK, data residency, schema migrations across thousands of shards, per-tenant observability, usage metering and billing
> **Builds on:** [Tier 2 · 4C · 03 Vitess](../../C.%20Distributed%20Storage%20and%20Databases/03_Design%20a%20Sharded%20SQL%20Database%20with%20Online%20Resharding%20%28Vitess-like%29/README.md#10-deep-dive-4-online-resharding) (sharding and [online schema changes](../../C.%20Distributed%20Storage%20and%20Databases/03_Design%20a%20Sharded%20SQL%20Database%20with%20Online%20Resharding%20%28Vitess-like%29/README.md#11-deep-dive-5-online-schema-changes)), [Tier 2 · 4G · 01 API Gateway](../01_Design%20an%20API%20Gateway/README.md#10-deep-dive-4-rate-limits-and-quotas), [Tier 2 · 4G · 06 Deployment](../06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#13-deep-dive-7-deploying-at-scale), [Tier 2 · 4E · 11 GPU Orchestration](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#9-deep-dive-3-multi-tenancy-and-fairness), [06-partitioning](../../../01_Fundamentals/06_Partitioning/README.md)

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
7. [Deep Dive 1: Isolation Models](#7-deep-dive-1-isolation-models)
8. [Deep Dive 2: Data Isolation in a Shared Database](#8-deep-dive-2-data-isolation-in-a-shared-database)
9. [Deep Dive 3: Routing and Placing Tenants](#9-deep-dive-3-routing-and-placing-tenants)
10. [Deep Dive 4: Noisy Neighbors](#10-deep-dive-4-noisy-neighbors)
11. [Deep Dive 5: The Tenant Lifecycle](#11-deep-dive-5-the-tenant-lifecycle)
12. [Deep Dive 6: Security and Compliance](#12-deep-dive-6-security-and-compliance)
13. [Deep Dive 7: Operating Thousands of Tenants](#13-deep-dive-7-operating-thousands-of-tenants)
14. [Deep Dive 8: Usage Metering and Billing](#14-deep-dive-8-usage-metering-and-billing)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

A SaaS product (a CRM, a business messenger, a store platform) serves thousands of customer companies — **tenants** — on shared infrastructure. That saves money but raises three perennial questions:

1. **Isolation**: one tenant's data must never reach another.
2. **Noisy neighbors**: one tenant mustn't slow down or take down the rest.
3. **Diversity**: tenants differ in size by a factor of millions, and large customers demand dedicated infrastructure, their own encryption keys, and data stored in their own country.

Every architectural decision here is a trade-off between **isolation** and **cost** (and operational complexity).

| What's tested | Where it shows up |
|:--------------|:------------------|
| Isolation models | Silo, pool, bridge at every layer |
| Data security | tenant_id, row-level security, leaks through caches |
| Sharding | Placing tenants, cells, shuffle sharding |
| Fairness | Quotas, fair queues |
| Operations | Migrations across thousands of databases, rollouts in waves |
| Business | Plans, usage metering, billing |

> [!TIP]
> A strong opening: "There's no single isolation model for everyone. **The long tail** of small tenants lives on shared resources (cheap), **large and regulated** ones get dedicated resources (isolated and expensive), and the architecture lets a tenant move between tiers without rewriting code."

---

## 1. Problem Statement

> 🎤 "Design a multi-tenant SaaS platform (e.g. a B2B system like a CRM): 100,000 tenants, from one-person companies to corporations with 100,000 employees. Regulated customers require dedicated infrastructure, and European ones require data stored in the EU."

**Scenarios:**

```
A small company signs up → within 10 seconds it has a workspace
A corporation starts a bulk import of 50M records → other tenants don't notice
A bank requires: a dedicated database, its own encryption keys, data only in the EU
A tenant grew 100× → it's moved to its own shard with no downtime
A company leaves → all of its data is deleted, including from backups
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 5 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many tenants? | ~100,000 | A database per tenant is unaffordable |
| The size distribution? | A power law: the top 100 generate half the load | Different isolation tiers |
| Regulated customers? | Yes: dedicated infrastructure, their own keys | A silo tier |
| Data residency? | The EU, the US, others later | Cells by region |
| Plans? | Free, business, enterprise | Limits and quotas per plan |
| SLA? | Enterprise — 99.95% with credits | Isolation from neighbors is critical |
| Customization? | Settings, custom fields, integrations | Per-tenant configuration |

### Functional requirements

1. Self-service onboarding of a tenant within seconds (for small ones).
2. Complete data isolation between tenants.
3. Several isolation tiers: shared, hybrid, dedicated.
4. Quotas and limits per plan.
5. Moving a tenant between shards and tiers with no downtime.
6. Deleting and exporting a tenant's data.
7. Usage metering and billing.
8. Enterprise features: SSO, audit logs, own keys, data residency.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Data isolation | Zero leaks between tenants | SaaS's main risk |
| Performance isolation | One tenant doesn't break others' SLAs | Noisy neighbors |
| Cost | Low per small tenant | The free plan and the long tail |
| Blast radius | A failure affects only some tenants | Cells |
| Operations | Migrations and rollouts on every shard, automatically | Thousands of databases |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Tenants:           100,000; a power-law distribution
                   ~99,000 small (1–50 users)
                   ~900 medium
                   ~100 large (up to 100,000 users) — half of all the load

A database per tenant:
  100,000 DBMS instances → enormous cost, monitoring, upgrades ❌

A schema per tenant in a shared database (PostgreSQL):
  100,000 schemas × hundreds of tables → a bloated DBMS catalog
  a migration: 100,000 schemas × ~2 s = ~55 hours per schema change ❌

Shared tables with tenant_id:
  tens to hundreds of shards, a migration runs once per shard ✅ (but isolation lives in code)
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A long tail of small tenants | Shared tables with tenant_id, sharded by tenant |
| Large tenants are half the load | Dedicated shards or cells for the biggest |
| Regulated customers | A dedicated tier (silo) |
| One tenant can overload a shared shard | Quotas, migration, shuffle sharding |

---

## 4. API

⏱️ 2 min

```http
GET /v1/contacts?limit=50
Authorization: Bearer <a token: org_id = t_8812, user_id = u_42, roles = [sales]>

→ the tenant is determined ONLY from the token, not from request parameters or client headers

Managing tenants (the control plane):
POST /v1/tenants            { name, plan, region: "eu" }       → t_8812, placed in cell eu-pool-3
POST /v1/tenants/t_8812/migrate   { target: "eu-dedicated-17" }
POST /v1/tenants/t_8812/export
DELETE /v1/tenants/t_8812         → deletion with confirmation and deadlines
```

> [!WARNING]
> Never take the tenant ID from the request body or parameters (`?tenant_id=…`) to determine access. Its source is **the verified token**. Otherwise changing a parameter is enough to read someone else's data.

---

## 5. Data Model

⏱️ 3 min

```
tenants (the catalog, control plane)
  tenant_id, name, plan, region, isolation_tier (pool | bridge | silo),
  cell, shard, status, kms_key_id, created_at

Application data (shared tables):
  contacts (tenant_id, contact_id, name, email, …)  PRIMARY KEY (tenant_id, contact_id)
  deals    (tenant_id, deal_id, contact_id, amount, …)
  → tenant_id is the first column of keys and indexes

usage_events: tenant_id, metric, quantity, ts, idempotency_key
```

| Decision | Why |
|:---------|:----|
| `tenant_id` in **every** table | Isolation and sharding |
| A composite primary key (tenant_id, id) | A tenant's data sits together physically, and queries are efficient |
| Indexes start with tenant_id | Every query filters by tenant |
| A separate tenant catalog | Routing and management |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    U["👤 Tenants' users"] --> EDGE["🌐 Edge / API Gateway:<br/>authentication,<br/>per-tenant limits"]
    EDGE --> RT["🧭 Router:<br/>tenant_id → cell"]
    DIR[("📇 The tenant catalog<br/>(cached in the router)")] --> RT
    RT --> P1["🏘️ Shared cell EU-1<br/>(thousands of small tenants)"]
    RT --> P2["🏘️ Shared cell US-1"]
    RT --> D1["🏦 A dedicated cell<br/>(a bank, own keys)"]

    subgraph CELL["Inside a cell"]
        APP["Services"] --> DB[("A sharded database<br/>tenant_id")]
        APP --> CACHE[("Cache")]
        APP --> Q[["Background job queues<br/>fair across tenants"]]
    end
    P1 --- APP

    CP["🛠️ Control plane:<br/>onboarding, placement,<br/>migration, configuration"] --> DIR & P1 & P2 & D1
    P1 & P2 & D1 -->|"usage events"| BILL["💳 Metering and billing"]
```

🗣️ "Key decisions:
- **cells** — independent full copies of the stack: shared (pool) ones for the long tail by region, and dedicated (silo) ones for large and regulated tenants;
- **the router** finds the cell in the (cached) catalog by the tenant_id from the token;
- inside a shared cell — **shared tables with tenant_id**, sharded by tenant, with enforced filtering (row-level security);
- **quotas and fair queues** protect against noisy neighbors;
- **the control plane** onboards, places and moves tenants;
- **usage metering** is the basis of billing."

---

## 7. Deep Dive 1: Isolation Models

> 🎤 "What multi-tenancy models exist?"

| Model | What's shared | Isolation | Cost per tenant | Operations |
|:------|:--------------|:----------|:----------------|:-----------|
| **Silo** | Nothing: its own stack and database | Maximal | High | Thousands of deployments |
| **Pool** | Everything: shared services and tables | In code and policies | Minimal | One stack |
| **Bridge (hybrid)** | Shared services, separate databases or schemas | Data — physically | Medium | Many databases |

### Isolation by layer

| Layer | Options |
|:------|:--------|
| Compute | Shared pods / dedicated node pools / a separate cluster |
| Data | Shared tables with tenant_id / a schema per tenant / a database per tenant |
| Network | Shared / separate networks and private connections |
| Keys | The platform's shared key / a key per tenant / the customer's key (BYOK) |

📘 In practice, models are **combined by plan**: free and business — pool, enterprise — bridge (a separate shard or database), regulated — silo (a separate cell). The key is that the application code is **the same** for every tier, with only the placement configuration differing.

> [!IMPORTANT]
> **Senior+ signal:** design an architecture where **the isolation tier is a property of placement, not of code**. Then moving a tenant from pool to silo is a control plane operation, not a separate product.

---

## 8. Deep Dive 2: Data Isolation in a Shared Database

> 🎤 "Every tenant is in the same tables. How do you guarantee a query never returns someone else's data?"

### Layers of protection

| Layer | How | What it protects against |
|:------|:----|:-------------------------|
| **Context from the token** | tenant_id is taken from the verified token and passed through every call | Tampered parameters |
| **The data access layer** | The ORM or repository automatically adds `WHERE tenant_id = ?` | A forgotten filter in some query |
| **Row-level security in the database** | A PostgreSQL policy: a row is visible only if its tenant_id matches a session variable | Bugs in code — even a wrong query won't return another tenant's data |
| **Tests** | Automated tests "a user of tenant A doesn't see B's data" on every endpoint | Regressions |

```sql
ALTER TABLE contacts ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON contacts
  USING (tenant_id = current_setting('app.tenant_id'));

-- on each transaction, the application sets:
SET LOCAL app.tenant_id = 't_8812';
SELECT * FROM contacts WHERE email LIKE '%@acme.com';   -- returns only t_8812's rows
```

### Where else data leaks

| Place | The mistake | Solution |
|:------|:------------|:---------|
| **The cache** | A key `contact:123` without the tenant — tenant B gets A's cached response | tenant_id in every cache key |
| The search index | Searching without a tenant filter | A mandatory filter, a per-tenant index for large ones |
| Background jobs | A job runs without the tenant context | The context in the job message, set before execution |
| Logs and analytics | A tenant's data is visible to every engineer | Masking, permissions |
| Files | A shared bucket with no tenant prefix | A prefix and access policies |
| IDs | Sequential IDs allow enumeration | Unpredictable IDs plus a tenant check |

> [!WARNING]
> Data most often leaks not through the main database (it's protected) but through **side stores**: the cache, search, file exports, logs. The tenant key must be present **everywhere** data is stored.

---

## 9. Deep Dive 3: Routing and Placing Tenants

> 🎤 "How do you decide where a tenant lives, and find it on every request?"

### The catalog and routing

| Decision | Why |
|:---------|:----|
| A catalog of `tenant_id → cell, shard` in a strongly consistent store | The source of truth about placement |
| **A catalog cache in the router** | A lookup within microseconds on every request |
| Invalidation on migration | The router won't send a request to the old shard |
| The catalog replicated across regions | Not a single global point of failure |

### Cells

📘 **A cell** is a full, independent copy of the stack (services, databases, queues) for a subset of tenants. A failure or a bad rollout in a cell affects only its tenants. Scaling means adding cells rather than growing one.

### Placement

| Tenant | Placement |
|:-------|:----------|
| A new small one | The region's least loaded shared cell |
| A growing one | Its own shard within a shared cell |
| A large one | A dedicated shard or cell |
| A regulated one | A dedicated cell, its own network and keys |

### Shuffle sharding

```
8 workers; each tenant is assigned 2 random workers out of 8
The number of combinations: C(8, 2) = 28

Tenant X sends "poison" requests and takes down its 2 workers
Another tenant loses service completely only if it has THE SAME 2 workers: ~1/28 of tenants
The rest lose at most one of their two workers and keep working
```

📘 Shuffle sharding (an approach described by AWS) drastically shrinks a "poison" tenant's blast radius compared with ordinary sharding, where every tenant on a shard goes down together.

---

## 10. Deep Dive 4: Noisy Neighbors

> 🎤 "One tenant started an import of 50 million records. Others on the same shard complain about slowness. What do you do?"

| Resource | Protection |
|:---------|:-----------|
| **The API** | Per-tenant rate and concurrency limits by plan (see [the gateway](../01_Design%20an%20API%20Gateway/README.md#10-deep-dive-4-rate-limits-and-quotas)) |
| **Background jobs** | A queue per tenant and **weighted fair selection** — one tenant's import doesn't block others' jobs |
| **The database** | Per-tenant limits on connections and concurrent queries, query timeouts, heavy operations (imports, reports) on replicas or in separate windows |
| The cache | Per-tenant memory quotas |
| Storage | Volume quotas per plan |
| Search | Separate indexes for large tenants |

### Fair queues

```
Without fairness:
  the queue: [A's import ×1,000,000] [B's report] [C's email]
  B and C wait until a million of A's jobs are processed ❌

With a queue per tenant and weighted round-robin selection:
  a worker takes in turn: A, B, C, A, A, B, … (weights by plan)
  B and C are processed within seconds, A's import runs at a limited rate ✅
```

### Detection and response

| Mechanism | How |
|:----------|:----|
| Per-tenant consumption metrics | Shows who's eating CPU, IO, connections |
| Automatic throttling | Exceeded the quota — a slowdown, not neighbors going down |
| **Moving a "heavy" tenant** | To its own shard with no downtime (next section) |
| Plan limits as a product decision | Large volumes — on the enterprise plan with dedicated resources |

---

## 11. Deep Dive 5: The Tenant Lifecycle

### Onboarding

| Tier | How | Time |
|:-----|:----|:-----|
| Pool | A catalog entry + initial data in a shared shard | Seconds |
| Bridge | Creating a database or shard from a template | Minutes |
| Silo | Deploying a cell with infrastructure as code | Hours |

### Moving between shards

> 🎤 "A tenant grew 100×. How do you move it to its own shard with no downtime?"

```mermaid
sequenceDiagram
    participant CP as Control plane
    participant SRC as The old shard
    participant DST as The new shard
    participant RT as Router

    CP->>DST: An initial copy of the tenant's data (a snapshot)
    SRC-->>DST: A change stream (CDC) — catching up
    CP->>CP: Lag ≈ 0
    CP->>SRC: Briefly block the tenant's writes (seconds)
    SRC-->>DST: The last changes
    CP->>RT: Catalog: t_8812 → the new shard
    CP->>DST: Allow writes
    CP->>SRC: Delete the tenant's data after verification
```

📘 It's the same technique as [online resharding](../../C.%20Distributed%20Storage%20and%20Databases/03_Design%20a%20Sharded%20SQL%20Database%20with%20Online%20Resharding%20%28Vitess-like%29/README.md#10-deep-dive-4-online-resharding): a copy + a change stream + a short switchover. Thanks to tenant_id in every table, a tenant's data is easy to extract.

### Deletion

| Step | Why |
|:-----|:----|
| A waiting period (e.g. 30 days) with the option to restore | Accidental deletion |
| Deleting from every store: databases, search, cache, files, analytics | Completeness |
| Backups: **crypto-shredding** — destroy the tenant's key, and the data in every backup becomes unreadable | Immutable backups can't be edited |
| Confirmation and a log | Compliance |

### Export

A tenant can export its data (portability, legal requirements) — a background job with rate limiting.

---

## 12. Deep Dive 6: Security and Compliance

### Encryption keys

| Option | How | For whom |
|:-------|:----|:---------|
| The platform's key | Everything is encrypted with shared keys | Small tenants |
| **A key per tenant** | Envelope encryption: data is encrypted with a data key, which is encrypted with the tenant's key in a KMS | Isolation, crypto-shredding |
| **BYOK** (the customer's key) | The tenant's key lives in the customer's KMS; the customer can revoke access | Banks, regulated industries |

📘 With BYOK the customer can revoke the key — and the platform can no longer read its data. It's a strong guarantee for the customer, but requires handling the "key unavailable" situation (the tenant's data is temporarily inaccessible).

### Other requirements

| Requirement | Solution |
|:------------|:---------|
| **Data residency** | Cells by region; an EU tenant is placed only in EU cells, including backups and logs |
| SSO and automatic user provisioning (SAML, OIDC, SCIM) | Enterprise customers manage access themselves |
| **Audit logs** for the tenant | Which of its users did what — available to the tenant's administrator |
| Support staff access to a tenant's data | Only with permission, temporarily, with auditing |
| Certifications (SOC 2, ISO 27001) | Processes and evidence of controls |

---

## 13. Deep Dive 7: Operating Thousands of Tenants

### Schema migrations

| Decision | Why |
|:---------|:----|
| Migrations are applied by **an orchestrator** to every shard and dedicated database | Doing it by hand is impossible |
| A schema version per shard | Shows what's applied where |
| Waves: the internal shard → small tenants → large → dedicated | Limiting the blast radius |
| Idempotent and backward-compatible migrations (expand–contract) | Retries and mixed versions (see [deployment](../06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#11-deep-dive-5-database-schema-migrations)) |
| Online changes for large shards | No locks |

### Rollouts

📘 Rollouts go **by cell**: first the cell with internal tenants (the company itself as a customer), then cells with small tenants, then enterprise and dedicated ones (see [deploying at scale](../06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md#13-deep-dive-7-deploying-at-scale)). Enterprise customers may get updates later, after verification.

### Per-tenant configuration

| Decision | Why |
|:---------|:----|
| Feature flags targeted by tenant | Features for particular customers, and beta programs |
| Settings and custom fields are data, not code | One codebase for everyone |
| Limiting customization | Special code for one customer is debt for years |

### Observability

| Problem | Solution |
|:--------|:---------|
| `tenant_id` labels in metrics with 100,000 tenants | A cardinality explosion (see [the TSDB](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md)) → metrics with tenant_id only for large tenants; the rest — in logs and traces |
| "What's happening for tenant X right now?" | Traces and logs with tenant_id, searchable by tenant |
| SLAs per tenant | Availability and latency for enterprise customers separately |

---

## 14. Deep Dive 8: Usage Metering and Billing

> 🎤 "Plans depend on the number of users, API calls and storage volume. How do you count?"

```mermaid
flowchart LR
    SVC["Services"] -->|"usage events<br/>(with an idempotency key)"| K[["📨 Kafka"]]
    K --> AGG["⚙️ Aggregation by tenant,<br/>metric and period"]
    AGG --> USG[("📊 Usage records")]
    USG --> QUOTA["🚦 Quota checks<br/>(near real time)"]
    USG --> INV["🧾 Invoices for the period"]
    INV --> REC["🔍 Reconciliation with logs"]
```

| Decision | Why |
|:---------|:----|
| Usage events with **an idempotency key** | A resend doesn't double the bill |
| Streaming aggregation (minutes) and batch (the period's total) | Quotas quickly, invoices accurately |
| Reconciling counters against primary logs | Money requires accuracy |
| Plan metrics: users (a snapshot at a date), API calls (a sum), storage (an average over the period) | Different metric types |
| Exceeding a limit: block, throttle, or charge overage | A product decision |

### Cost allocation

📘 An internal question: how much does serving a particular tenant cost? Shared resource costs are allocated in proportion to usage (CPU, requests, storage). This shows which tenants and plans lose money, and justifies limits.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| tenant_id from a request parameter | Reading someone else's data | Only from the token |
| A forgotten filter in a query | A leak | The access layer + row-level security + tests |
| A cache key without the tenant | A leak through the cache | tenant_id in every key |
| A database for each of 100,000 tenants | Cost, operations | Pool for the tail |
| A schema per tenant | Migrations taking tens of hours | Shared tables |
| One tenant's import | Slow for everyone on the shard | Quotas, fair queues |
| A "poison" tenant | A shared shard goes down | Shuffle sharding, cells |
| A tenant outgrew its shard | A hot shard | Online migration |
| Deletion with immutable backups | A compliance violation | Crypto-shredding |
| tenant_id in every metric | A cardinality explosion | Only for large tenants |
| Double-counting usage | Wrong invoices | Idempotency, reconciliation |

---

## 16. What Changes at 10x Scale

> 🎤 "A million tenants?"

| Change | Why |
|:-------|:----|
| More cells, automatic placement and balancing | Scale |
| Automatically moving growing tenants | Can't be done by hand |
| A global catalog with regional replicas | Routing latency |
| Predicting a tenant's growth | Allocating resources ahead of time |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Sharding, online resharding | [Tier 2 · 4C · 03](../../C.%20Distributed%20Storage%20and%20Databases/03_Design%20a%20Sharded%20SQL%20Database%20with%20Online%20Resharding%20%28Vitess-like%29/README.md) | Placement and migration |
| Limits and quotas | [Tier 2 · 4G · 01](../01_Design%20an%20API%20Gateway/README.md) | Noisy neighbors |
| Rollouts in waves, expand–contract | [Tier 2 · 4G · 06](../06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md) | Operations |
| Fairness, quotas | [Tier 2 · 4E · 11](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md) | Fair queues |
| Partitioning | [06-partitioning](../../../01_Fundamentals/06_Partitioning/README.md) | The tenant key |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **A tenant** | A SaaS customer company |
| **Silo, pool, bridge** | Isolation models |
| **The tenant context** | tenant_id from the token in every call |
| **Row-level security** | Filtering rows by a database policy |
| **The tenant catalog** | tenant_id → cell and shard |
| **A cell** | An independent copy of the stack for some tenants |
| **Shuffle sharding** | Random combinations of resources per tenant |
| **A noisy neighbor** | A tenant that disturbs others |
| **A fair queue** | Selecting jobs across tenants with weights |
| **Envelope encryption, BYOK** | A key per tenant, the customer's own key |
| **Crypto-shredding** | Destroying the key instead of the data |
| **Usage metering** | Metrics for quotas and billing |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>When do you choose a database per tenant?</b></summary>

When there are few tenants (hundreds), they're large or regulated, and full isolation is required, with separate backups and point-in-time recovery for a single customer. For tens of thousands of small tenants — shared tables.
</details>

<details>
<summary><b>How do you restore one tenant's data if it accidentally deleted records?</b></summary>

In a shared database you can't roll back the whole database for one customer. Bring up a point-in-time copy alongside, extract the tenant's rows by tenant_id, and put them back into the live database. Soft deletes in the application often solve this without backups.
</details>

<details>
<summary><b>How do you give a tenant its own fields and settings?</b></summary>

Field metadata (type, name) is stored as data; values — in a JSON column or an "entity — attribute — value" table; for filtering on custom fields — special indexes or a search engine. The code mustn't branch on particular tenants.
</details>

<details>
<summary><b>How do you handle queries spanning several tenants (internal analytics)?</b></summary>

A separate analytics path: data is exported into a data warehouse with access control and masking; product services don't run cross-tenant queries.
</details>

<details>
<summary><b>How does multi-tenancy in SaaS differ from multi-tenancy in a cluster?</b></summary>

In a cluster (Kubernetes, GPUs), tenants are teams within one company, and the main questions are quotas and fairness. In SaaS, tenants are different companies, and on top of fairness come strict data isolation, legal requirements, billing and SLAs.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| tenant_id from request parameters | Access to other tenants' data | Only from the token |
| Relying only on WHERE clauses in code | One forgotten filter — a leak | Plus row-level security and tests |
| Cache keys without the tenant | A leak through the cache | tenant_id in keys |
| One isolation model for everyone | Either expensive or unsafe for large tenants | Tiers by plan |
| A database per small tenant | Cost and operations | Pool |
| A shared job queue with no fairness | One tenant's import blocks everyone | Queues per tenant |
| No way to move a tenant | Hot shards forever | Online migration |
| Code with branches for specific customers | Debt and risks | Configuration as data |
| tenant_id in every metric | A cardinality explosion | Large tenants separately |
| Deleting "only from the database" | Data remains in backups and caches | Crypto-shredding, every store |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Isolation tiers by plan: pool (shared services and tables with tenant_id — for the long tail), bridge (a separate shard or database — for large tenants), silo (a dedicated cell — for regulated ones); the tier is a property of placement, not of code. The tenant context comes only from the verified token; data isolation: the access layer adds the filter, row-level security in the database, "A doesn't see B" tests, tenant_id in the keys of caches, search, files and jobs. The router finds the cell via a cached catalog; cells limit the blast radius, and shuffle sharding limits a "poison" tenant's (2 of 8 → 1/28). Noisy neighbors: API limits and quotas per plan, background job queues per tenant with weighted fair selection, connection and query limits in the database, moving heavy tenants online (a snapshot + CDC + a short catalog switchover). The lifecycle: onboarding within seconds in pool, export, deletion with crypto-shredding of the tenant's key. Security: envelope encryption with a key per tenant, BYOK, residency via regional cells, SSO/SCIM, auditing. Operations: a migration orchestrator across every shard in waves, rollouts by cell, metrics with tenant_id only for large tenants. Billing: usage events with idempotency → aggregates → quotas and invoices with reconciliation.

### Self-check

- [ ] I can compare silo, pool and bridge and choose by plan
- [ ] I can ensure data isolation in a shared database with several layers
- [ ] I can name the side channels where data leaks
- [ ] I can design the tenant catalog and routing
- [ ] I can explain cells and compute the effect of shuffle sharding
- [ ] I can protect tenants from noisy neighbors
- [ ] I can move a tenant between shards with no downtime
- [ ] I can delete a tenant's data completely, including from backups
- [ ] I can explain per-tenant keys and BYOK
- [ ] I can design usage metering and billing

### Further reading

- The AWS SaaS Lens (Well-Architected) and *SaaS Tenant Isolation Strategies* (a whitepaper)
- The AWS Builders' Library, *Workload isolation using shuffle-sharding*
- PostgreSQL documentation: Row Security Policies
- Salesforce, *The Force.com Multitenant Architecture* (metadata and custom fields)
- The [Tier 2 · 4C · 03 Vitess](../../C.%20Distributed%20Storage%20and%20Databases/03_Design%20a%20Sharded%20SQL%20Database%20with%20Online%20Resharding%20%28Vitess-like%29/README.md) and [Tier 2 · 4G · 06](../06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md) walkthroughs
