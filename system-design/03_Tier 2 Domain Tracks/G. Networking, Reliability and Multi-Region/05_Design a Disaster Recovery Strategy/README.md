**English** | [Русский](README.ru.md)

# Tier 2 · 4G · 05. A Disaster Recovery Strategy

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** HA versus DR, kinds of disasters, RPO and RTO, service tiers, the spectrum of strategies (backup & restore, pilot light, warm standby, active-active), synchronous and asynchronous replication and the real RPO, "replication isn't a backup", PITR and immutable backups against ransomware, testing restores, hidden dependencies and the recovery order, the failover process and fencing, failback, drills, cost and organization
> **Builds on:** [05-replication](../../../01_Fundamentals/05_Replication/README.md#3-synchronous-asynchronous-and-semi-synchronous-replication) ([failover](../../../01_Fundamentals/05_Replication/README.md#5-failover-when-the-leader-dies)), [Tier 2 · 4G · 02 Global LB](../02_Design%20a%20Global%20Load%20Balancing%20System/README.md#12-deep-dive-6-region-failure-and-draining), [Tier 2 · 4B · 05 Active-active](../../B.%20Consumer-Scale%20Social%20and%20Media/05_Design%20a%20Multi-Region%20Active-Active%20News%20Feed/README.md), [Tier 2 · 4C · 01 Object Storage](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md#14-deep-dive-8-storage-classes-replication-and-security), [08-consensus](../../../01_Fundamentals/08_Consensus/README.md#10-split-brain-and-fencing-tokens)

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
4. [The DR Policy as Configuration](#4-the-dr-policy-as-configuration)
5. [Data Model](#5-data-model)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: RPO, RTO and Service Tiers](#7-deep-dive-1-rpo-rto-and-service-tiers)
8. [Deep Dive 2: The Spectrum of Strategies](#8-deep-dive-2-the-spectrum-of-strategies)
9. [Deep Dive 3: Data Replication and the Real RPO](#9-deep-dive-3-data-replication-and-the-real-rpo)
10. [Deep Dive 4: Backups, Data Corruption and Ransomware](#10-deep-dive-4-backups-data-corruption-and-ransomware)
11. [Deep Dive 5: Dependencies and the Recovery Order](#11-deep-dive-5-dependencies-and-the-recovery-order)
12. [Deep Dive 6: The Failover and Failback Process](#12-deep-dive-6-the-failover-and-failback-process)
13. [Deep Dive 7: Drills and Testing](#13-deep-dive-7-drills-and-testing)
14. [Deep Dive 8: Cost, Organization and Compliance](#14-deep-dive-8-cost-organization-and-compliance)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

**High availability (HA)** protects against ordinary failures: a server, a disk or a zone fails, and the system fails over within seconds. **Disaster recovery (DR)** is about catastrophes: an entire region is lost, ransomware encrypts the databases, an engineer accidentally deletes a production table, a bug corrupts data for a week. These cases need different mechanisms and, above all, **decisions made in advance**: how much data we can afford to lose, how long we can be down, and how much we're willing to pay for that.

This problem is less about technology than about **trade-offs, processes and testing**: a DR plan that has never been rehearsed almost certainly won't work in a real disaster.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Business thinking | RPO/RTO, service tiers, cost |
| Distributed data | Synchronous and asynchronous replication |
| Security | Immutable backups, ransomware |
| Systems thinking | Hidden dependencies, the recovery order |
| Correctness | Fencing, split brain, lost writes |
| Operational maturity | Drills, testing restores |

> [!TIP]
> Start with two questions for the business: "**How much data can we lose?**" (RPO) and "**How long can we be down?**" (RTO) — separately for each service tier. Without those numbers, any choice of technology is guesswork.

---

## 1. Problem Statement

> 🎤 "Design a disaster recovery strategy for a company with 300 services: payments, orders, the catalog, analytics. It must survive losing an entire region, a ransomware attack, and the accidental deletion of a production database."

**Disaster scenarios:**

```
The eu-central region is entirely unavailable (power, network, a cloud provider error)
Ransomware obtained admin rights and is encrypting databases and backups
A buggy migration dropped a column in the orders table, and replication spread it to every replica
A bug spent a week writing wrong amounts into some orders
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| Policies and data | 4 min |
| High-level design | 5 min |
| Deep dives | 27 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| What's critical? | Payments and sign-in — to the maximum; orders and the catalog — important; analytics — can wait | Service tiers |
| How much data can be lost? | Payments — none; orders — about a minute; analytics — a day | RPO per tier |
| How long can we be down? | Payments — minutes; orders — an hour; analytics — a day or more | RTO per tier |
| Regions? | The primary in Europe, plus a second region | Cross-region replication |
| Data volumes? | Payments — a few TB, orders — tens of TB, analytics — petabytes | Restoring from backup won't be fast enough everywhere |
| Regulators? | Financial requirements: regular DR testing | Drills and reporting |
| Budget? | Limited — not everything can be active-active | Trade-offs per tier |

### Functional requirements

1. Define RPO and RTO for each service tier.
2. Choose a recovery strategy for each tier.
3. Backups with point-in-time recovery.
4. Protecting backups from deletion and encryption.
5. Failover and failback procedures, automated where possible.
6. Regular drills and restore testing.
7. Visibility of readiness: replication lag, backup success, the date of the last test.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| RPO and RTO | Met for every tier | A promise to the business |
| Independence | The DR region doesn't depend on the affected one | Otherwise DR doesn't work |
| Security | Backups can't be deleted even with production admin rights | Ransomware |
| Verifiability | Recovery has been tested in practice | An untested plan doesn't work |
| Cost | Proportional to criticality | The budget |

---

## 3. Estimates

⏱️ 4 min

### Time to restore from backup

```
Orders: 50 TB, restore speed ~1 GB/s
  50,000 GB / 1 GB/s = 50,000 s ≈ 14 hours
  → a 1-hour RTO can't be met by restoring from backup → a hot replica in another region is needed

Analytics: 5 PB, ~10 GB/s
  5,000,000 GB / 10 GB/s = 500,000 s ≈ 6 days
  → accept it, or use replicated storage, or restore by priority (fresh data first)

Payments: 5 TB — even 1.5 hours of restoring is too long for an RTO of minutes
  → a synchronous or near-synchronous replica + compute ready to run
```

### Cost (order of magnitude)

```
Backup & restore:  the cost of storing backups (a few % of infrastructure)
Pilot light:       a data replica + minimal infrastructure (~10–20%)
Warm standby:      a scaled-down running copy (~30–50%)
Active-active:     full capacity in two+ regions (~×2, with N+1 headroom)
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Restoring large data takes hours to days | Short RTOs need replicas, not backups |
| A short RPO requires continuous replication | A daily backup = up to a day of losses |
| Active-active is expensive | Only for the top tiers |
| Everyone needs backups | Against corruption and deletion, which replicate |

---

## 4. The DR Policy as Configuration

⏱️ 2 min

```yaml
kind: DisasterRecoveryPolicy
service: payments
tier: 0
rpo: 0s                      # no loss of acknowledged transactions
rto: 15m
strategy: active-active      # or warm-standby / pilot-light / backup-restore
replication:
  mode: synchronous-quorum   # a quorum across three regions
backups:
  full: daily
  continuous_log_archiving: true
  pitr_window: 35d
  immutable: true            # object lock
  vault_account: dr-vault    # a separate account
restore_test: weekly
dependencies: [identity, secrets, dns, kms]
runbook: runbooks/payments-region-failover.md
owner: payments-team
```

---

## 5. Data Model

⏱️ 2 min

| Data | Why |
|:-----|:----|
| **A service catalog with tiers** | Who promises what |
| **A dependency graph** | The recovery order, hidden dependencies |
| A backup catalog: where, when, checksums, encryption keys | Finding and verifying the right backup |
| Readiness metrics: replication lag, the last successful backup, the last restore test | Visibility of the real RPO and readiness |
| Runbooks (ideally as code) | Actions during a disaster |
| A drill log: measured RPO/RTO, problems found | Improvement |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    subgraph PRIMARY["The primary region"]
        APP1["🧩 Services"] --> DB1[("🗄️ Databases")]
    end
    subgraph DRR["The DR region"]
        APP2["🧩 Services<br/>(a full, scaled-down<br/>or switched-off copy)"] --> DB2[("🗄️ Replicas")]
        DEPS["🔐 Its own DNS, identity,<br/>secrets, keys, image registry"]
    end
    DB1 -->|"replication<br/>(synchronous / asynchronous)"| DB2
    DB1 -->|"backups and change<br/>logs (PITR)"| VAULT[("🧊 The backup vault<br/>a separate account,<br/>immutable")]
    GLB["🌍 Global load balancing"] --> APP1
    GLB -.->|"in a disaster"| APP2
    ORCH["🧭 The DR orchestrator:<br/>runbooks as code,<br/>checks, fencing"] --> GLB & DB2 & APP2
    MON["📊 DR readiness:<br/>lag, backups,<br/>restore tests"] --> ORCH
```

🗣️ "Key decisions:
- **service tiers** with different RPO/RTO and strategies: the top tier — active-active or warm standby, the middle — pilot light, the bottom — restoring from backup;
- **replication** into the DR region protects against losing a region;
- **backups with change logs** in a separate immutable vault protect against corruption, deletion and ransomware — things replication spreads instantly;
- **the DR region is self-sufficient**: its own DNS, identity, secrets, keys;
- **the orchestrator** runs runbooks as code, including fencing the old primary;
- **readiness** is visible continuously, and drills test it in practice."

---

## 7. Deep Dive 1: RPO, RTO and Service Tiers

> 🎤 "What are RPO and RTO, and how do you choose them?"

```
              disaster
                │
  ─────●────────┼──────────────────●────────→ time
   the last     │                 the service
   saved        │                 works again
   point        │
   ◄── RPO ───►│◄────── RTO ─────►
  (data lost)   (downtime)
```

| Metric | The question | Determined by |
|:-------|:-------------|:--------------|
| **RPO** (Recovery Point Objective) | How much data can be lost? | How often and how data is copied |
| **RTO** (Recovery Time Objective) | How quickly must we recover? | The readiness of infrastructure and processes |

### Service tiers

| Tier | Examples | RPO | RTO | Strategy |
|:-----|:---------|:----|:----|:---------|
| **0** | Payments, sign-in, keys | ~0 | minutes | Active-active / a synchronous quorum |
| **1** | Orders, the catalog, the cart | ~a minute | ~an hour | Warm standby, asynchronous replication |
| **2** | Recommendations, search | minutes to hours | hours | Pilot light or rebuilding from sources |
| **3** | Analytics, internal tools | a day | a day to a week | Backup & restore |

### Kinds of disasters

| Disaster | What protects against it |
|:---------|:-------------------------|
| A server, disk or zone failure | HA within the region |
| **Losing a region** | Replication to another region + failover |
| **Deleting or corrupting data** (human error, a bug) | Backups with point-in-time recovery |
| **Ransomware, an attacker with privileges** | Immutable backups in an isolated account |
| A whole cloud provider failing | Multi-cloud for the top tiers (expensive) |

> [!IMPORTANT]
> **Senior+ signal:** distinguish **HA from DR** and the different kinds of disasters. Cross-region replication protects against losing a region, but **not** against data deletion or ransomware — corruption replicates instantly. Both mechanisms are needed.

---

## 8. Deep Dive 2: The Spectrum of Strategies

> 🎤 "What strategies are there, and how do they differ?"

| Strategy | What exists in the DR region | RPO | RTO | Cost |
|:---------|:-----------------------------|:----|:----|:-----|
| **Backup & restore** | Only backups | Hours (to the last backup or log) | Hours to days | Low |
| **Pilot light** | Data replicas, with compute off or minimal | Seconds to minutes | Tens of minutes to hours (bringing up compute) | Low to medium |
| **Warm standby** | A scaled-down running copy of everything | Seconds to minutes | Minutes (scale up and switch) | Medium |
| **Active-active** | Full capacity, with traffic in both regions | ~0 to seconds | Seconds to minutes | High (~×2) |

```mermaid
flowchart LR
    BR["Backup & restore<br/>💰 · RTO: days"] --> PL["Pilot light<br/>💰💰 · RTO: hours"]
    PL --> WS["Warm standby<br/>💰💰💰 · RTO: minutes"]
    WS --> AA["Active-active<br/>💰💰💰💰 · RTO: seconds"]
```

| Subtlety | Why it matters |
|:---------|:---------------|
| A warm standby must be **scaled up** during failover | Autoscaling takes minutes, and cloud quotas may not allow it — check in advance |
| Pilot light requires deployment automation (infrastructure as code) | Bringing up 300 services by hand would take days |
| Active-active requires a decision about write conflicts | See [active-active](../../B.%20Consumer-Scale%20Social%20and%20Media/05_Design%20a%20Multi-Region%20Active-Active%20News%20Feed/README.md) |
| In active-active, each region has N+1 headroom | Otherwise losing one overloads the other (see [global load balancing](../02_Design%20a%20Global%20Load%20Balancing%20System/README.md#12-deep-dive-6-region-failure-and-draining)) |

---

## 9. Deep Dive 3: Data Replication and the Real RPO

> 🎤 "How do you guarantee an RPO of 0 for payments, and what does it cost?"

| Mode | RPO | The price |
|:-----|:----|:----------|
| **Synchronous** to another region | 0: a write is acknowledged after it's written in both regions | Every write waits for cross-region latency (e.g. +20–80 ms); a link failure blocks writes |
| **A synchronous quorum** across three regions (2 of 3) | 0 when one region is lost | The latency to the nearest second region; three regions are needed |
| **Asynchronous** | The replication lag (seconds) | On a disaster, the latest writes are lost |
| Semi-synchronous | Nearly 0 (at least one replica received it) | A compromise |

📘 The replication modes are covered in detail in [05-replication](../../../01_Fundamentals/05_Replication/README.md#3-synchronous-asynchronous-and-semi-synchronous-replication).

### The real RPO = the replication lag

```
Policy: an RPO of 1 minute, asynchronous replication
The lag is usually 2 seconds — all good
Peak load: the lag grew to 6 minutes
A disaster at that moment → 6 minutes of orders are lost, not 1 ❌
```

| Decision | Why |
|:---------|:----|
| **Monitoring the lag** as the RPO metric | The promise to the business is visible in real time |
| An alert if the lag exceeds the RPO | React before a disaster |
| Throttling writes when the lag is large (for critical systems) | Don't let the RPO go out of bounds |

### Writes lost during an asynchronous failover

| Problem | Solution |
|:--------|:---------|
| The client got "order accepted", but the write didn't reach the DR region | Idempotency keys — the client can retry; reconciling with external systems (the payment provider) |
| After the old region recovers, it holds "extra" writes | Reconcile and migrate them manually or automatically, rather than blindly overwriting |
| Payments | Reconciliation with banks and providers (see [the payment system](../../../02_Tier%201%20Core%20Classic/20_Design%20an%20Idempotent%20Payment%20System%20%28Stripe-like%29/README.md#12-deep-dive-6-reconciliation)) |

---

## 10. Deep Dive 4: Backups, Data Corruption and Ransomware

> 🎤 "We have a replica in another region. Why do we need backups?"

### Replication isn't a backup

```
14:02 A buggy migration ran DROP COLUMN total on the orders table
14:02 Replication delivered the change to every replica within seconds
→ the replicas in the DR region also lack the column ❌

Needed: restore the table as of 14:01:59 from a backup + change logs
```

### Point-in-time recovery (PITR)

```
A full backup (daily) + incremental ones + continuous archiving of the change log (WAL)
Restoring to 14:01:59 = the last full backup before that moment + the log up to 14:01:59
```

| Decision | Why |
|:---------|:----|
| **Continuous log archiving** | The RPO for corruption becomes seconds, not a day |
| A PITR window (e.g. 35 days) | Errors are often noticed late |
| Logical restoration of part of the data | Bring back one table or some rows without rolling back the whole database |
| Soft deletes in applications | Data deleted by a user can be restored without a backup |

### Ransomware

📘 Modern attacks target backups specifically: an attacker with admin rights first deletes or encrypts the backups, then the primary data.

| Measure | Why |
|:--------|:----|
| **Immutability** (object lock / WORM) with a retention period | Even an administrator can't delete a backup before it expires (see [object storage](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md#14-deep-dive-8-storage-classes-replication-and-security)) |
| **A separate account and credentials** for the backup vault | A production compromise doesn't grant access to the backups |
| Write-only access from production, with no deletion | Least privilege |
| **The 3-2-1 rule** | 3 copies, 2 different media or systems, 1 off-site (isolated) |
| Backup **encryption keys** — stored separately, with a backup of their own | Losing the keys = losing the backups |
| Anomaly detection (mass deletion, a spike in encryption) | An early warning |

### Testing restores

> [!WARNING]
> **An untested backup isn't a backup.** A common story: backups were "successfully" taken for years, but when a restore was attempted they turned out to be incomplete, corrupted or missing a key. You need automatic, regular restores into an isolated environment with data verification (checksums, row counts, application-level checks) and a measurement of the restore time.

---

## 11. Deep Dive 5: Dependencies and the Recovery Order

> 🎤 "The services are deployed in the DR region. Why might they fail to start?"

### Hidden dependencies

```
The orders service starts in the DR region:
  → fetches secrets from the secrets manager… which lives only in the primary region ❌
  → pulls a container image from the registry… in the primary region ❌
  → gets a token from the identity provider… in the primary region ❌
  → the DNS zone is managed by a service… in the primary region ❌
```

| Dependency | What's needed in the DR region |
|:-----------|:-------------------------------|
| DNS and global load balancing | Control that doesn't depend on the affected region |
| Identity and access | A replica of the identity provider |
| Secrets and keys (KMS) | Replicas of secrets and keys |
| The image registry, artifacts | A replica of the registry |
| CI/CD | The ability to deploy a fix without the primary region |
| Monitoring and logs | Visibility in the DR region |
| Configuration, feature flags | Replicas |

### The recovery order

```mermaid
flowchart LR
    N["Network, DNS"] --> I["Identity,<br/>secrets, keys"]
    I --> D["Data:<br/>promoting replicas"]
    D --> P["The platform:<br/>registry, configuration"]
    P --> T0["Tier 0:<br/>payments, sign-in"]
    T0 --> T1["Tier 1:<br/>orders, the catalog"]
    T1 --> T2["Tiers 2–3"]
```

| Problem | Solution |
|:--------|:---------|
| **Circular dependencies** (the secrets manager needs identity, and identity needs secrets) | Find them in advance via the graph; break them (static credentials for bootstrapping) |
| People's access when the sign-in system is down | **"Break-glass"** — emergency credentials stored separately, with auditing |
| Static stability | Running systems mustn't need the control plane to keep working |

> [!IMPORTANT]
> **Senior+ signal:** name **hidden dependencies** (secrets, identity, DNS, the image registry) as the main reason DR fails in practice. A service is "deployed" in the DR region but can't start, because one of the platform dependencies stayed in the affected one.

---

## 12. Deep Dive 6: The Failover and Failback Process

> 🎤 "The primary region has been unavailable for 10 minutes. Who decides to fail over, and how?"

### Automatic or human?

| Level | Decision | Why |
|:------|:---------|:----|
| HA within a region (a zone, a replica) | **Automatic** | Frequent events, a low cost of error |
| Failing over a region for tier 0 (active-active) | Automatically redistribute traffic | Both regions are already running |
| **Failing over the primary region for data** (warm standby, asynchronous replication) | **A human decision, automated execution** | A false failover means data loss and a hard failback; the region may come back in 5 minutes |

### The timeline (warm standby, asynchronous replication)

```
00:00  The region is unavailable
00:03  Alerts; the on-call confirms the scale and checks the replication lag (how much we'll lose)
00:10  A decision to fail over (by pre-agreed criteria)
00:11  Fencing: the old primary loses the right to write (revoking access, an epoch, network rules)
00:12  Promoting the replicas in the DR region to primaries
00:15  Scaling the warm standby up to full capacity
00:25  Switching traffic via global load balancing
00:30  Checks, monitoring, communicating with customers
RTO ≈ 30 min, RPO = the replication lag at the moment of the disaster
```

### Fencing

📘 If the old primary region "comes back to life" and keeps accepting writes, there will be **two primaries** (split brain) — the data diverges. So before promotion, the old primary is **cut off**: revoking credentials, bumping an epoch that the storage checks, network rules (see [fencing tokens](../../../01_Fundamentals/08_Consensus/README.md#10-split-brain-and-fencing-tokens)).

### Failback

| Step | Why |
|:-----|:----|
| Don't switch back right after the region recovers | The old region is stale and may hold diverging writes |
| Set up reverse replication DR → primary and wait for it to sync | The primary region's data is current |
| Reconcile the old region's "extra" writes | Writes that didn't reach DR during the failover |
| A planned switch at a convenient time | Without the pressure of a disaster |

---

## 13. Deep Dive 7: Drills and Testing

> 🎤 "How do you make sure all this will work?"

| Practice | How |
|:---------|:----|
| **Regular region evacuation drills** | Actually shift traffic and data to the DR region (first for some services, then more broadly), measuring the RTO and RPO |
| **Automated restore tests** | Restore backups into an isolated environment weekly and verify them |
| Tabletop exercises | Walk through a scenario with the team using the runbook: who does what, where the gaps are |
| Chaos engineering | Inject failures (a zone, a dependency) into production in a controlled way |
| **Runbooks as code** | The steps are automated and tested, not just described in a document |
| A findings log | Each drill produces a list of fixes with owners and deadlines |

> [!TIP]
> A good phrasing: "DR that has never been rehearsed is **a hypothesis**, not a capability. Regular drills turn it into a measured RTO and RPO."

---

## 14. Deep Dive 8: Cost, Organization and Compliance

### Cost

| Lever | How |
|:------|:----|
| A strategy per tier | Only tiers 0–1 use expensive strategies |
| Warm standby instead of active-active | A scaled-down copy + quotas for scaling up, verified in advance |
| Storage classes for backups | Cold classes for old copies |
| Rebuilding instead of copying | Derived data (search indexes, caches, recommendations) can be rebuilt from sources |

### Organization

| Decision | Why |
|:---------|:----|
| A DR owner for each service | Accountability |
| A service catalog with tiers and dependencies | The big picture |
| A central DR platform (backups, the vault, the orchestrator) | Uniformity |
| Clear criteria and authority for failing over | During a disaster there's no time to figure out who decides |
| A communication plan (customers, regulators, internal teams) | Part of recovery |

### Compliance

| Requirement | How to meet it |
|:------------|:---------------|
| Regular DR testing (financial regulators) | Drills with reports on the measured RTO/RPO |
| Data retention periods | Backup retention policies |
| The right to erasure (GDPR) versus immutable backups | A limited retention period, crypto-shredding (deleting the user's key) |
| Data residency | The DR region within the same jurisdiction |

### Visibility of readiness

A DR dashboard: replication lag per database (the real RPO), the success and age of the last backup, the date of the last successful restore test, the date of the last drill and the measured RTO, the state of dependencies in the DR region.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Restoring 50 TB from backup | An RTO of 14 hours | Replicas for tiers with a short RTO |
| Replication lag grew | A worse RPO than promised | Monitoring and alerts |
| Data deletion or corruption | Replicated everywhere | PITR from backups |
| Ransomware deletes the backups | Nothing to restore from | Immutability, a separate account |
| Encryption keys were lost | The backups are useless | Keys stored separately, with a backup |
| Backups were never restored | They turn out to be unusable | Automated restore tests |
| A dependency in the affected region | Services don't start in DR | A dependency map, platform replicas |
| People have no access | Can't manage anything | Break-glass |
| The old primary came back | Split brain | Fencing |
| No quota for scaling up | The warm standby can't grow | Checking quotas in advance, reservations |
| A hasty failback | Data loss | Reverse replication and reconciliation |
| The plan was never rehearsed | It fails during a disaster | Regular drills |

---

## 16. What Changes at 10x Scale

> 🎤 "3,000 services and several regions?"

| Change | Why |
|:-------|:----|
| **Cells** with independent recovery | A smaller disaster radius |
| Active-active as the standard for more tiers | A lower RTO, fewer manual decisions |
| Automatically checking DR readiness in CI (no dependencies on a single region) | Scale |
| Multi-cloud for the most critical systems | Protection against a provider failing |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Replication modes, failover | [05-replication](../../../01_Fundamentals/05_Replication/README.md) | The RPO |
| Region failure and draining | [Tier 2 · 4G · 02](../02_Design%20a%20Global%20Load%20Balancing%20System/README.md) | Shifting traffic |
| Active-active | [Tier 2 · 4B · 05](../../B.%20Consumer-Scale%20Social%20and%20Media/05_Design%20a%20Multi-Region%20Active-Active%20News%20Feed/README.md) | The top tier |
| Immutable storage | [Tier 2 · 4C · 01](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | Backups |
| Fencing | [08-consensus](../../../01_Fundamentals/08_Consensus/README.md) | Protection against two primaries |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **HA versus DR** | Ordinary failures versus disasters |
| **RPO** | How much data can be lost |
| **RTO** | How quickly we must recover |
| **Service tiers** | Different promises and strategies |
| **Backup & restore, pilot light, warm standby, active-active** | The spectrum of strategies |
| **PITR** | Point-in-time recovery |
| **An immutable backup** | Can't be deleted before it expires |
| **The 3-2-1 rule** | Three copies, two media, one off-site |
| **Hidden dependencies** | Platform services needed to start up |
| **Break-glass** | Emergency access |
| **Failback** | Returning to the primary region |
| **Evacuation drills** | Testing DR in practice |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Do you need multi-cloud for DR?</b></summary>

For most systems, no: several regions of one provider are enough, and multi-cloud doubles the complexity (different services, networks, security). It's justified for the most critical systems or when regulators require it; often people settle for storing backups with a second provider.
</details>

<details>
<summary><b>How do you recover data if an error was noticed a week later?</b></summary>

A full rollback of a week is impossible — every correct change would be lost. Bring up a copy of the database as of a point before the error alongside it, find the affected records, compute the correct values, and apply fixes to the current data. A change log (CDC) and auditing help.
</details>

<details>
<summary><b>How does DR combine with GDPR and data deletion?</b></summary>

Immutable backups can't be modified, so: a limited retention period (deleted data disappears as the backups expire), crypto-shredding (personal data is encrypted with a per-user key, and deleting the key makes it unreadable in every copy), and on restore — reapplying the log of deletions.
</details>

<details>
<summary><b>What do you do about SaaS dependencies (an external payment provider, email)?</b></summary>

Include them in the dependency map: does the provider have its own DR, which regions, is there a fallback provider for critical functions (a second payment gateway, a second email service), and how to switch.
</details>

<details>
<summary><b>How often should you run drills?</b></summary>

Backup restore tests — automatically, weekly or more often. Failing over individual services — monthly to quarterly. Evacuating a whole region — several times a year. The more often, the fewer surprises; the goal is to make failover a routine operation.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| One strategy for every service | Either expensive or unreliable | Tiers with different RPO/RTO |
| Treating replication as a backup | Corruption replicates | Backups with PITR |
| Backups in the same account | Ransomware will delete them | A separate account, immutability |
| Never restoring backups | They turn out to be unusable | Automated restore tests |
| Not watching replication lag | The real RPO is unknown | Monitoring it as the RPO metric |
| Forgetting secrets, DNS, identity | Services don't start in DR | A dependency map |
| Automatically failing over data on any failure | False failovers with data loss | A human decision, automated execution |
| Promoting without fencing | Split brain | Cut off the old primary |
| Failing back immediately | Data loss and divergence | Reverse replication, reconciliation |
| A plan without drills | It won't work | Regular drills |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> HA protects against ordinary failures, DR against disasters: losing a region, data deletion and corruption, ransomware. We start with RPO (how much data to lose) and RTO (how long to be down) per tier: tier 0 (payments, sign-in) — RPO ~0, RTO of minutes, active-active or a synchronous quorum across three regions; tier 1 — RPO ~a minute, RTO ~an hour, a warm standby with asynchronous replication; tier 2 — pilot light or rebuilding; tier 3 — backup & restore. Restoring 50 TB from backup takes ~14 hours, so a short RTO needs replicas; the real RPO = the replication lag — we monitor it and alert on it. Replication isn't a backup: PITR (full + incremental + continuous log archiving) protects against corruption, and immutable backups in a separate account, 3-2-1 and separately stored keys protect against ransomware; restores are tested automatically. The DR region is self-sufficient: DNS, identity, secrets, KMS, the image registry; the dependency graph sets the recovery order, with break-glass for people. Failing over data is a human decision by criteria with automated execution: fencing the old primary, promoting replicas, scaling up, shifting traffic; failback — via reverse replication and reconciliation. Regular drills turn the plan into a measured RTO/RPO; a readiness dashboard shows lag, backups and test dates.

### Self-check

- [ ] I can tell HA from DR, and the kinds of disasters
- [ ] I can explain RPO and RTO and set them per tier
- [ ] I can compare the four strategies by RPO, RTO and cost
- [ ] I can compute the time to restore from backup
- [ ] I can explain how the replication mode determines the RPO
- [ ] I can explain why replication isn't a backup, and describe PITR
- [ ] I can protect backups from ransomware
- [ ] I can find hidden dependencies and set the recovery order
- [ ] I can describe the failover process with fencing, and failback
- [ ] I can plan drills and readiness indicators

### Further reading

- AWS Whitepaper, *Disaster Recovery of Workloads on AWS: Recovery in the Cloud* (the backup & restore, pilot light, warm standby and multi-site strategies)
- The Google SRE Book, the chapters *Data Integrity* and *Managing Critical State*
- The Netflix Tech Blog — Chaos Engineering and region evacuation drills
- NIST SP 800-34, *Contingency Planning Guide for Federal Information Systems*
- The [05-replication](../../../01_Fundamentals/05_Replication/README.md) and [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) topics
