**English** | [Русский](README.ru.md)

# Tier 2 · 4G · 06. A Zero-Downtime Deployment System

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4 h
> **Key aspects:** deployment strategies (rolling, blue-green, canary, shadow traffic, feature flags), the mechanics of gradual replacement and draining, canaries with automated analysis and statistics, rollback versus rolling forward, compatibility between versions N and N+1, schema migrations via expand–contract and online DDL, feature flags as separating deployment from release, waves across cells and regions, configuration as code, DORA metrics, stateful services
> **Builds on:** [Tier 2 · 4G · 04 Service Discovery](../04_Design%20a%20Service%20Discovery%20System/README.md#7-deep-dive-1-registration-and-deregistration) (graceful shutdown), [Tier 2 · 4G · 01 API Gateway](../01_Design%20an%20API%20Gateway/README.md#12-deep-dive-6-the-control-plane-and-configuration), [Tier 2 · 4E · 06 Eval](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md#8-deep-dive-2-datasets) (statistics), [Tier 2 · 4F · 06 Autoscaling](../../F.%20Data%20Processing%20and%20Distributed%20Compute/06_Design%20an%20Autoscaling%20System/README.md), [04-databases](../../../01_Fundamentals/04_Databases/README.md)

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
3. [Estimates](#3-estimates)
4. [API: Describing a Rollout](#4-api-describing-a-rollout)
5. [Data Model](#5-data-model)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: Deployment Strategies](#7-deep-dive-1-deployment-strategies)
8. [Deep Dive 2: Gradual Replacement and Draining](#8-deep-dive-2-gradual-replacement-and-draining)
9. [Deep Dive 3: Canaries and Automated Analysis](#9-deep-dive-3-canaries-and-automated-analysis)
10. [Deep Dive 4: Rollback and Version Compatibility](#10-deep-dive-4-rollback-and-version-compatibility)
11. [Deep Dive 5: Database Schema Migrations](#11-deep-dive-5-database-schema-migrations)
12. [Deep Dive 6: Feature Flags](#12-deep-dive-6-feature-flags)
13. [Deep Dive 7: Deploying at Scale](#13-deep-dive-7-deploying-at-scale)
14. [Deep Dive 8: Observability, Metrics and Stateful Services](#14-deep-dive-8-observability-metrics-and-stateful-services)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Most outages in large systems are caused by **changes**: a new version of code, configuration, a database migration. So the deployment system is the main reliability tool: it must let you ship changes **frequently**, **without downtime**, and in such a way that a bad change affects **the fewest users** and is rolled back **within minutes**.

The trickiest part isn't replacing containers but **compatibility**: during a rollout, the old and new versions run at the same time, and both must understand the same data, APIs and messages. The database is especially hard: a schema can't be "rolled back" as easily as code.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Deployment strategies | Rolling, blue-green, canary |
| Statistics and automation | Canary analysis, automatic rollback |
| Compatibility | Versions N and N+1 at the same time |
| Working with data | Expand–contract migrations, online DDL |
| Separating deployment from release | Feature flags |
| Limiting the blast radius | Waves, cells, bake time |

> [!TIP]
> A strong framing: "The goal isn't 'never ship anything bad' but **quickly noticing and limiting the damage**: a small percentage of traffic, automatic metric comparison, rollback within minutes, and changes that can be rolled back."

---

## 1. Problem Statement

> 🎤 "Design a deployment system for 500 services: about 1,000 deploys per day, with no downtime and the ability to roll back within minutes. Changes include code, configuration and database schemas."

**Scenarios:**

```
A new version of orders: 1% of traffic → 20 minutes of comparison with a baseline → 25% → 100% across regions
The new version raised the error rate → an automatic rollback after 6 minutes, with 1% of users affected
Renaming a column in a 2-billion-row table → with no locks and no downtime
A new feature ships switched off and is enabled for 5% of users by a flag
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 23 min |
| Wrap-up | 5 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many deploys? | ~1,000 per day across 500 services | Automation, no manual approvals for each |
| The platform? | Kubernetes in 3 regions, with cells inside the regions | Waves across cells and regions |
| Downtime? | Unacceptable | Gradual replacement, draining |
| Rollback? | Within minutes | A fast rollback path, compatibility |
| Databases? | PostgreSQL and MySQL, tables of up to billions of rows | Online migrations |
| Clients? | Web, mobile apps (old versions live for months) | Backward API compatibility |
| Configuration? | Changes often | The same pipeline for configuration |

### Functional requirements

1. A pipeline: build → an immutable artifact → environments → production.
2. Strategies: rolling, blue-green, canary; chosen per service.
3. Automated canary analysis and automatic rollback.
4. Waves across cells and regions, with bake time.
5. Schema migrations without downtime.
6. Feature flags.
7. Auditing: who shipped what, when; linking to incidents.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| No downtime | 0 errors caused by the rollout itself | Users don't notice releases |
| Blast radius | A bad change affects ≤ 1–5% of traffic before it's detected | Limiting damage |
| Rollback | ≤ 5 minutes | Fast recovery |
| Speed | From commit to production in hours, not weeks | Small, frequent changes are safer |
| Pipeline reliability | A fix can be shipped even when the platform is failing | An emergency path |

---

## 3. Estimates

⏱️ 3 min

```
Deploys:           1,000 per day → on average one every ~1.5 minutes
Duration:          a canary of 10–30 min + waves with bake time → a full rollout takes 1–4 hours
                   → dozens of rollouts run at the same time

Can a canary notice a problem?
  A service: 10,000 requests/s, a canary of 1% = 100 requests/s
  In 10 minutes the canary handles 60,000 requests
  A baseline error rate of 0.1% → 60 expected errors (spread ≈ √60 ≈ 7.7)
  The new version doubled errors to 0.2% → 120 errors
  A difference of 60 ≈ 7.7 standard deviations → noticeable with a huge margin ✅

  But for a service with 50 requests/s, a 1% canary = 0.5 requests/s → 300 requests in 10 minutes
  → 0.3 errors expected — statistically nothing is visible ❌ → a larger percentage or longer
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Dozens of parallel rollouts | Automated analysis, not people eyeballing graphs |
| A canary's power depends on traffic | The percentage and duration depend on the service's traffic volume |
| A rollout takes hours | Waves with bake time, automatic promotion |

---

## 4. API: Describing a Rollout

⏱️ 2 min

```yaml
kind: DeliveryPipeline
service: orders
artifact: registry.internal/orders@sha256:9f2c…     # an immutable image by digest
strategy: canary
stages:
  - env: staging
    tests: [integration, smoke]
  - env: prod
    waves:
      - { cells: [eu-central-cell-1], canary_steps: [1, 5, 25, 100], bake: 20m }
      - { regions: [eu-central], bake: 30m }
      - { regions: [eu-west, us-east], bake: 30m }
analysis:
  metrics:
    - { name: error_rate, max_increase: 0.1% }
    - { name: latency_p99, max_increase: 10% }
    - { name: orders_created_per_min, max_decrease: 5% }   # a business metric
  auto_rollback: true
freeze_windows: ["2026-12-24T00:00Z/2026-12-27T00:00Z"]
```

---

## 5. Data Model

⏱️ 2 min

| Data | Why |
|:-----|:----|
| **A release**: the artifact digest, the commit, configuration, author, time | Reproducibility and auditing |
| The rollout state per wave and cell | Which version is where right now |
| Canary analysis results | The justification for promotion or rollback |
| The history of changes (code, configuration, flags, migrations) | Linking to incidents |
| Schema migration state | Which expand–contract steps are done |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    DEV["👩‍💻 A commit"] --> CI["🔧 CI: build, tests,<br/>signing the artifact"]
    CI --> REG[("📦 The artifact registry<br/>(immutable digests)")]
    REG --> CD["🚀 The CD orchestrator<br/>(waves, strategies)"]
    CD --> STG["Staging"]
    STG --> W1["Wave 1:<br/>one cell, a canary"]
    W1 --> W2["Wave 2:<br/>a region"]
    W2 --> W3["Wave 3:<br/>the remaining regions"]
    MET["📊 Canary and<br/>baseline metrics"] --> ACA["🧪 Automated<br/>canary analysis"]
    ACA -->|"promote / roll back"| CD
    FF["🚩 The feature flag service"] -.-> W1 & W2 & W3
    MIG["🗄️ The migration orchestrator<br/>(expand–contract)"] -.-> CD
```

🗣️ "Key decisions:
- **CI** builds **an immutable artifact** (an image by digest) and signs it; the same artifact is then promoted through the environments;
- **the CD orchestrator** rolls out in **waves**: one cell with a canary → a region → the remaining regions, with **bake time** between waves;
- **automated canary analysis** compares the new version's metrics with a baseline and decides whether to promote or roll back;
- **feature flags** separate deploying code from enabling features;
- **schema migrations** run as separate expand–contract steps."

---

## 7. Deep Dive 1: Deployment Strategies

> 🎤 "What deployment strategies are there, and when do you use which?"

| Strategy | How | Pros | Cons |
|:---------|:----|:-----|:-----|
| Recreate | Stop all the old ones, start the new ones | Simple | **Downtime** |
| **Rolling** | Replace instances gradually | No extra capacity | Mixed versions; rollback is the same gradual replacement |
| **Blue-green** | Two full environments; switch traffic all at once | Instant rollback (switch back) | Double capacity; the database is shared — the schema must suit both |
| **Canary** ⭐ | First a small percentage, analysis, then more | Minimal blast radius, data-driven decisions | More complex, requires analysis |
| Shadow traffic | A copy of requests goes to the new version, with responses discarded | Testing on real traffic with no risk | Not for operations with side effects |
| **Feature flags** | The code is deployed, but the feature is off | Releasing without deploying, instant switch-off | Flag debt, code complexity |

```mermaid
flowchart LR
    subgraph BG["Blue-green"]
        LB1["Load balancer"] -->|"100%"| G["Green (new)"]
        LB1 -.->|"0%, ready to switch back"| B["Blue (old)"]
    end
    subgraph CAN["Canary"]
        LB2["Load balancer"] -->|"95%"| S["Stable"]
        LB2 -->|"5%"| C["Canary"]
    end
```

📘 In practice the strategies are combined: canaries for code, feature flags for features, blue-green for components where an instant rollback of the whole thing matters (e.g. proxies or gateways).

---

## 8. Deep Dive 2: Gradual Replacement and Draining

> 🎤 "How do you replace 200 pods without a single request failing?"

### Gradual replacement parameters

| Parameter | Meaning | Example |
|:----------|:--------|:--------|
| `maxSurge` | How many extra pods may be created beyond the desired count | 25% → temporarily up to 250 pods |
| `maxUnavailable` | How many pods may be unavailable | 0 → capacity doesn't drop |
| Readiness | A new pod receives traffic only once it's ready | No requests to starting pods |

### No errors when stopping old pods

```
1. The pod is marked "not ready" → removed from discovery
2. preStop: wait a few seconds for the change to reach the callers
3. In-flight requests finish (the termination period)
4. Long-lived connections are closed with a hint to reconnect
5. The process exits
```

📘 Graceful shutdown and change propagation are covered in detail in [service discovery](../04_Design%20a%20Service%20Discovery%20System/README.md#7-deep-dive-1-registration-and-deregistration).

### New pods

| Problem | Solution |
|:--------|:---------|
| A cold cache, JIT, connection pools | Warming up before readiness |
| A new pod immediately gets its full share of traffic | **Slow start**: the weight grows gradually |
| Capacity during a rollout | `maxUnavailable: 0` and headroom; a PodDisruptionBudget |

---

## 9. Deep Dive 3: Canaries and Automated Analysis

> 🎤 "How do you automatically decide that a canary is worse?"

### Comparing correctly

| Mistake | Why it's bad | Do this instead |
|:--------|:-------------|:----------------|
| Comparing the canary with "yesterday" | Traffic and behavior change over time | Compare at **the same time** |
| Comparing new canary pods with old production pods | New pods are "cleaner" (no memory leaks, warm/cold caches differ) | Bring up **a new baseline** running the old version at the same time as the canary (this is what Netflix's Kayenta does) |
| Eyeballing one graph | Doesn't scale to 1,000 rollouts | An automatic statistical test |

```
Production (the stable version)        — 90% of traffic
The baseline (the stable version)      — 5% of traffic, started at the same time as the canary
The canary (the new version)           — 5% of traffic
The comparison: canary versus baseline, under identical conditions
```

### Metrics

| Group | Examples |
|:------|:---------|
| Errors | The 5xx rate, exceptions, dependency failures |
| Latency | p50, p99 |
| Resources | CPU, memory (leaks), restarts |
| **Business metrics** | Orders created per minute, successful payments — they catch bugs that aren't visible technically |

### The decision

📘 For each metric — a statistical test (e.g. Mann–Whitney for latency distributions), a "better / same / worse" verdict, and an overall score. As the estimates showed, the test's **power** depends on traffic: low-traffic services need a larger canary percentage or more time (the same logic as [sample size in LLM evaluations](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md#8-deep-dive-2-datasets)).

### Steps and rollback

| Step | Bake time | Action on failure |
|:-----|:----------|:------------------|
| 1% | 10–20 min | Automatic rollback |
| 5% | 10–20 min | Automatic rollback |
| 25% | 10–20 min | Automatic rollback |
| 100% in the cell | The wave's bake time | Rolling back the wave |

| Decision | Why |
|:---------|:----|
| Pinning a user to a version | The user doesn't jump between versions from request to request |
| Halting on **any** alarm in the system | Don't promote a rollout during an incident |

---

## 10. Deep Dive 4: Rollback and Version Compatibility

> 🎤 "Why does a rollback sometimes not help, or break things even more?"

### Versions N and N+1 run together

📘 During any gradual rollout, old and new instances run **at the same time**: they read the same database, call the same services, exchange messages. So:

| Requirement | An example violation |
|:------------|:---------------------|
| **N+1 understands data written by N** | The new version crashes on the old record format |
| **N understands data written by N+1** (for rollback) | After a rollback, the old version can't read the new one's records |
| APIs are compatible both ways | The new version removed a field the old one relies on |
| Messages in queues are compatible | The new version publishes an event in a new format, and old consumers crash |

### Rules for compatible changes

| Rule | Why |
|:-----|:----|
| Only **additive** changes to APIs and message schemas | Old clients ignore new fields |
| The "tolerant reader": ignore unknown fields | New fields don't break old versions |
| Schema compatibility rules (Protobuf, Avro) in a schema registry, checked in CI | An incompatible change fails the build |
| Don't change the meaning of an existing field | Silent data corruption |
| Removal — only when nobody uses it (usage metrics) | Mobile clients live for months |

### Rolling back or rolling forward

| Situation | Action |
|:----------|:-------|
| The new version is broken, the data is compatible | **Roll back** — the fastest option |
| The new version already wrote data the old one doesn't understand | Rolling back is dangerous → **roll forward** (a quick patch) |
| The problem is in a feature behind a flag | Switch off the flag — faster than a rollback |

> [!IMPORTANT]
> **Senior+ signal:** a rollback is possible only if the change is **reversible**. So irreversible changes (dropping a column, changing a data format) are never shipped together with code — they're split into steps, each of which can be rolled back (the next section).

---

## 11. Deep Dive 5: Database Schema Migrations

> 🎤 "You need to rename the `total` column to `amount_cents` in a 2-billion-row table. How do you do it without downtime?"

### Why it can't be done in one step

```
ALTER TABLE orders RENAME COLUMN total TO amount_cents;
+ deploying code that reads amount_cents

During the gradual rollout, old instances read total → errors ❌
Rolling back the code → the old version looks for total, which no longer exists ❌
```

### Expand–contract (parallel change)

| Step | What we do | Can it be rolled back? |
|:-----|:-----------|:-----------------------|
| 1. **Expand** | Add the `amount_cents` column (nullable) | ✅ Old code doesn't notice it |
| 2. Dual writes | Ship code that writes to **both** columns and reads `total` | ✅ |
| 3. **Backfill** | Migrate old rows in batches, rate-limited | ✅ |
| 4. Switch reads | Ship code that reads `amount_cents` (still writing both) | ✅ The data is in both columns |
| 5. Stop writing the old one | The code writes only `amount_cents` | ✅ (the old column still exists) |
| 6. **Contract** | Drop `total` — only once no version of the code uses it | Irreversible, so it goes last and separately |

```mermaid
flowchart LR
    S1["1. Add<br/>the new column"] --> S2["2. Write<br/>to both"]
    S2 --> S3["3. Backfill<br/>old rows"]
    S3 --> S4["4. Read<br/>the new one"]
    S4 --> S5["5. Write<br/>only the new one"]
    S5 --> S6["6. Drop<br/>the old one"]
```

### Online DDL

| Problem | Solution |
|:--------|:---------|
| `ALTER TABLE` on a huge table locks it for hours | Online schema change tools (gh-ost, pt-online-schema-change for MySQL): a shadow table with the new schema is created, rows are copied in batches, changes are applied from the log, then an atomic swap |
| PostgreSQL: some operations are instant (adding a nullable column), some take locks | Know which operations are safe; create indexes `CONCURRENTLY` |
| Backfilling billions of rows loads the database | Batches, rate limiting, pausing when replica lag grows |
| Long lock waits during DDL | A lock-wait timeout, retrying |

> [!WARNING]
> A classic outage: a migration with a "simple" `ALTER TABLE` locked a popular table, every query to it queued up, connection pools were exhausted — and every service using that database went down. Migrations are changes too, and they must go through the same review process as code.

---

## 12. Deep Dive 6: Feature Flags

> 🎤 "How do you ship a big feature without risking every user at once?"

📘 **Feature flags separate deployment from release**: the code with the new feature is deployed switched off, and enabling it is a separate, instant, reversible decision.

| Capability | Example |
|:-----------|:--------|
| Gradual enablement | 1% → 10% → 50% → 100% of users |
| Targeting | Employees, beta testers, a country, a plan |
| **A kill switch** | Instantly switch the feature off on problems — without a deploy |
| Experiments | A/B tests with metrics |
| A dark launch | The feature runs, but the result isn't shown — testing the load |

### Architecture

| Decision | Why |
|:---------|:----|
| **Local evaluation** of flags in the SDK from cached rules | No network call per check; works when the flag service is unavailable |
| Pushing rule changes within seconds | A fast kill switch |
| Deterministic assignment (a hash of the user) | A user stays in the same group consistently |
| Flag changes — with auditing and gradually | Switching a flag to 100% is also a change that can break production |

### Flag debt

| Problem | Solution |
|:--------|:---------|
| Thousands of stale flags, combinations of branches | A flag lifetime, automatic reminders to remove them |
| A flag became permanent configuration | Move it into ordinary configuration |

---

## 13. Deep Dive 7: Deploying at Scale

> 🎤 "How do you roll out a change to 3 regions so that a bug doesn't hit everyone?"

### Waves

```
Wave 0: internal users / staging with real traffic
Wave 1: one cell in one region (a canary from 1% → 100%)
Wave 2: the whole first region
Wave 3: the remaining regions (one at a time)
Between waves — bake time (the time it takes slow problems to show: memory leaks, queues building up)
```

| Decision | Why |
|:---------|:----|
| **Cells** (isolated copies of the stack) | A bug in a cell affects only its users |
| Bake time between waves | Some problems show up after hours |
| Never roll out to every region at once | Otherwise one bug is a global outage |
| Limiting the number of simultaneous rollouts per region | Don't mix several changes — it's hard to find the culprit |
| **Freeze windows** | Holidays, major sales — emergency fixes only |

### Configuration is a deploy too

📘 Many major outages are caused by a **configuration** change, not code: a wrong routing rule, a limit, a flag. So configuration goes through the same pipeline: review, checks, waves, automatic rollback (see [the gateway's control plane](../01_Design%20an%20API%20Gateway/README.md#12-deep-dive-6-the-control-plane-and-configuration)).

### The supply chain

| Decision | Why |
|:---------|:----|
| **Immutable artifacts** by digest | Production runs exactly what was tested |
| Signing artifacts and verifying them at deploy time | An image can't be swapped |
| Reproducible builds, provenance | Auditing and security |
| **An emergency deploy path** | If the pipeline itself is broken — the ability to ship a fix with manual confirmation |

---

## 14. Deep Dive 8: Observability, Metrics and Stateful Services

### Observing changes

| Decision | Why |
|:---------|:----|
| **Deploy markers on dashboards** | You can see whether a rise in errors coincides with a change |
| A log of every change (code, configuration, flags, migrations) | The first question in an incident is "what changed?" |
| Automatically linking an incident to recent changes | Finding the cause faster |

### DORA metrics

| Metric | What it shows |
|:-------|:--------------|
| Deployment frequency | How often we deliver changes |
| Lead time from commit to production | Speed |
| **The change failure rate** | How many deploys caused problems |
| **Time to restore** | How quickly we fix things |

📘 DORA research shows that the best teams both deploy more often **and** have fewer failed changes: small, frequent changes are easier to verify and roll back.

### Stateful services

| System | Rollout specifics |
|:-------|:------------------|
| Databases with a leader | Replicas first, one at a time, then a planned leader switchover, then the old leader |
| Kafka, distributed stores | One node at a time, waiting for replication to recover before the next |
| Long-lived connections (WebSocket) | A gentle close with reconnection, spread over time |
| Mobile apps | Can't be rolled back — only flags and server-side compatibility; a staged release in the app stores |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Stopping without draining | Errors on every deploy | Readiness, preStop, a termination period |
| New pods get full traffic while cold | Rising latency | Warm-up, slow start |
| A canary on a low-traffic service | The problem isn't statistically visible | A larger percentage or more time |
| Comparing with "yesterday" | Wrong conclusions | A baseline at the same time |
| Incompatible versions N and N+1 | Errors during the rollout | Additive changes only, schema checks |
| An irreversible change shipped with code | Rollback is impossible | Expand–contract |
| ALTER on a huge table | A lock and a cascade | Online DDL, lock timeouts |
| Rolling out to every region at once | A global outage | Waves and cells |
| A configuration change without checks | An outage | Configuration through the pipeline |
| The deploy pipeline is broken | A fix can't be shipped | An emergency path |

---

## 16. What Changes at 10x Scale

> 🎤 "10,000 deploys per day?"

| Change | Why |
|:-------|:----|
| Fully automatic promotion and rollback | People can't keep up |
| More cells, a smaller blast radius | Safety |
| Scheduled release "trains" for related changes | Order |
| Predicting a change's risk (size, affected components) | Rolling out risky ones more carefully |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Graceful shutdown | [Tier 2 · 4G · 04](../04_Design%20a%20Service%20Discovery%20System/README.md) | Draining during replacement |
| Safely distributing configuration | [Tier 2 · 4G · 01](../01_Design%20an%20API%20Gateway/README.md) | Configuration as a deploy |
| Sample statistics | [Tier 2 · 4E · 06](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md) | Canary power |
| Capacity during a rollout | [Tier 2 · 4F · 06](../../F.%20Data%20Processing%20and%20Distributed%20Compute/06_Design%20an%20Autoscaling%20System/README.md) | maxSurge and headroom |
| Databases | [04-databases](../../../01_Fundamentals/04_Databases/README.md) | Migrations |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Rolling, blue-green, canary** | Deployment strategies |
| **maxSurge, maxUnavailable** | Gradual replacement parameters |
| **Slow start** | Gradually raising a new instance's weight |
| **Automated canary analysis** | Statistical comparison with a baseline |
| **The baseline** | The old version, started at the same time as the canary |
| **N and N+1 compatibility** | Two versions running together |
| **The tolerant reader** | Ignoring unknown fields |
| **Expand–contract** | A schema migration in reversible steps |
| **Online DDL** | Changing a schema without locking the table |
| **A feature flag and a kill switch** | Separating release from deployment |
| **Waves and bake time** | Gradual expansion with pauses |
| **DORA metrics** | Frequency, lead time, failure rate, restoration |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you roll out API changes for mobile apps?</b></summary>

Mobile versions can't be rolled back and live for months, so the server must support every API version in use: additive changes only, versioned endpoints, usage metrics for old versions, forced updates only for critical cases. New features are enabled by flags from the server.
</details>

<details>
<summary><b>How does deploying a monolith differ?</b></summary>

The same principles, but a larger blast radius: one deploy contains many teams' changes. Release trains, a flag per feature, canaries and fast rollback help; over time — extracting independently deployable parts.
</details>

<details>
<summary><b>How do you roll out changes to a machine learning model?</b></summary>

Like code: a model is a versioned artifact; shadow mode (it predicts but isn't used), a canary with business and quality metrics, and fast rollback to the previous model (see [the inference service](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md#12-deep-dive-6-rolling-out-and-hot-swapping-models)).
</details>

<details>
<summary><b>What if the canary shows no problems, but errors start after 100%?</b></summary>

The causes: scale effects (the new version puts more load on a dependency, noticeable only at 100%), slow problems (leaks), interactions between versions. Longer bake time, dependency metrics in the analysis, and smaller steps at the higher percentages help.
</details>

<details>
<summary><b>Do you need manual approval for each deploy?</b></summary>

No — at 1,000 deploys per day, manual approvals turn into a formality. Automated checks and analysis are better; manual confirmation is for risky changes (migrations, security changes) and for deploys during freeze windows.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Stopping pods without draining | Errors on every deploy | Readiness, preStop, a termination period |
| A canary without automated analysis | Manual review doesn't scale | Statistical comparison |
| Comparing the canary with old pods | Biased results | A new baseline |
| Technical metrics only | Missing business bugs | Plus business metrics |
| Removing things from APIs | Breaks old versions and clients | Additive changes only |
| A migration and code in one deploy | Rollback is impossible | Expand–contract |
| ALTER TABLE on a large table | A lock and a cascade | Online DDL |
| Rolling out to every region at once | A global outage | Waves, cells, bake time |
| Configuration changed by hand in production | A common cause of outages | Through the pipeline |
| Flags are never removed | Debt and complexity | A flag lifetime |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> A pipeline: CI builds a signed, immutable artifact (a digest), and the same one is promoted through the environments; CD rolls out in waves — one cell with a canary (1% → 5% → 25% → 100%) → a region → the remaining regions, with bake time; freeze windows and an emergency path. Replacement without errors: maxUnavailable 0 and maxSurge, readiness, warm-up and slow start, draining on shutdown (not ready → wait → finish → exit). The canary is compared with a new baseline at the same time on errors, latency, resources and business metrics with a statistical test; power depends on traffic (at 100 requests/s, doubling errors from 0.1% → 0.2% over 10 minutes shows up at ~7.7 σ; for low-traffic services — a larger percentage or more time); automatic rollback, and halting during incidents. Versions N and N+1 run together: additive API and message schema changes only, the tolerant reader, compatibility checks in CI; rollback only for reversible changes, otherwise roll forward or switch off a flag. Schemas: expand–contract (add → write both → backfill → read new → write new → drop the old one separately), online DDL and rate-limited batched backfills. Feature flags separate deployment from release: local evaluation, a kill switch, a lifetime. Configuration goes through the same pipeline; deploy markers on dashboards and DORA metrics.

### Self-check

- [ ] I can compare deployment strategies
- [ ] I can configure gradual replacement without errors
- [ ] I can design automated canary analysis
- [ ] I can estimate whether a canary will notice a problem at a given traffic level
- [ ] I can explain the compatibility requirements for versions N and N+1
- [ ] I can choose between rolling back and rolling forward
- [ ] I can rename a column via expand–contract
- [ ] I can explain online DDL and the risks of ALTER TABLE
- [ ] I can design feature flags
- [ ] I can organize rollout waves and configuration rollouts

### Further reading

- Netflix Tech Blog, *Automated Canary Analysis at Netflix with Kayenta* (2018)
- The Google SRE Book, the chapter *Release Engineering*; the SRE Workbook, *Canarying Releases*
- Martin Fowler, *ParallelChange* (expand–contract), *BlueGreenDeployment*, *FeatureToggle*
- GitHub Engineering, *gh-ost: GitHub's online schema migration tool for MySQL*
- Forsgren, Humble, Kim, *Accelerate* (DORA metrics)
