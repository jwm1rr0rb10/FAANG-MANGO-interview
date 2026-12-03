**English** | [Русский](README.ru.md)

# Tier 3 · 07. Hybrid Cloud Infrastructure

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** why hybrid and what goes where (data gravity, latency, regulation, cost, elasticity), network connectivity (dedicated links, VPN, BGP, an address plan, hybrid DNS), identity federation for people and workloads, data synchronization (CDC, the initial load, a single writer), a unified platform (Kubernetes, GitOps, IaC, policy as code), service communication across the boundary (mesh, mTLS, "chatty" calls), observability and security, key management, link failures and DR, cost and an exit strategy
> **Builds on:** [Tier 2 · 4G · 05 Disaster Recovery](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md#8-deep-dive-2-the-spectrum-of-strategies), [Tier 2 · 4I · 01 Auth](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/01_Design%20an%20Authentication%20and%20Authorization%20System/README.md#13-deep-dive-7-services-and-enterprise-sign-in), [Tier 2 · 4I · 02 Secrets](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md#7-deep-dive-1-secret-zero-and-authenticating-workloads), [Fundamentals · 11 CDC](../../01_Fundamentals/11_Distributed%20transactions/README.md#12-cdc-change-data-capture), [Tier 2 · 4G · 04 Service Discovery](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md#14-deep-dive-8-multi-cluster-identity-and-operations)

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
5. [Data and Where It Lives](#5-data-and-where-it-lives)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: What Goes Where](#7-deep-dive-1-what-goes-where)
8. [Deep Dive 2: Network Connectivity](#8-deep-dive-2-network-connectivity)
9. [Deep Dive 3: Identity Federation](#9-deep-dive-3-identity-federation)
10. [Deep Dive 4: Data Synchronization](#10-deep-dive-4-data-synchronization)
11. [Deep Dive 5: A Unified Platform](#11-deep-dive-5-a-unified-platform)
12. [Deep Dive 6: Service Communication Across the Boundary](#12-deep-dive-6-service-communication-across-the-boundary)
13. [Deep Dive 7: Observability, Security and Keys](#13-deep-dive-7-observability-security-and-keys)
14. [Deep Dive 8: Failures, DR and Cost](#14-deep-dive-8-failures-dr-and-cost)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Most large companies do not live "only in the cloud". A bank has its core and mainframe in its own data centres, a factory has production control systems next to the shop floor, a telco has network equipment. New digital services, analytics and ML are easier to build in the cloud. **Hybrid infrastructure** connects these worlds so they work as one platform.

This problem is not about a single algorithm but about **engineering trade-offs at the boundary**:
- the boundary between environments is **a network with latency and limited bandwidth** that can fail;
- **data is heavy**: it is expensive and slow to move, and you pay for egress;
- **identity and policies** must be unified, or you end up with two unrelated security systems;
- **teams** must work the same way in both environments, or operating costs double.

| What is being tested | Where it shows up in the problem |
|:---------------------|:---------------------------------|
| Architectural thinking and trade-offs | What goes where |
| Networking | Links, BGP, addresses, DNS |
| Security and identity | Federation, keyless workloads |
| Distributed data | CDC, a single writer, replication lag |
| Platform engineering | Kubernetes, GitOps, IaC, policies |
| Reliability | Link failure, static stability, DR |
| Economics | Egress, utilization, exit |

> [!TIP]
> A good opening: "First I will decide **which workloads go where** and why — by data, latency, regulation and elasticity. Then I will build **a shared foundation**: a reliable network with no overlapping addresses, a single identity, a single deployment and observability platform. The main rule is to minimize chatty interaction across the boundary and to make each side survive a link failure."

---

## 1. Problem Statement

> 🎤 "A bank with two of its own data centres wants to use the public cloud. The core banking system and the mainframe stay in-house. The new mobile app, analytics and ML go to the cloud. Design the hybrid infrastructure: network, identity, data, deployment, security, fault tolerance."

**Scenarios:**

```
The mobile app in the cloud shows a balance → a request to the on-prem core via a dedicated link, ~15 ms
Transactions from the on-prem core → CDC → cloud storage for analytics and anti-fraud, lag < 1 min
A developer deploys a service the same way (GitOps) to on-prem Kubernetes and to cloud Kubernetes
An employee signs in with corporate SSO and gets role-based access to resources in both environments
A pod in the cloud reaches an on-prem database without a static password — via workload identity federation
The link between the DC and the cloud is down → the mobile app shows a cached balance, payments are queued
At quarter end, risk calculations need 5,000 cores for 2 days → they run in the cloud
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
| What must stay on-prem? | The core, the mainframe, some personal data by regulation | The boundary is defined by data |
| Distance to the cloud? | A cloud region in the same city, ~5–20 ms | Synchronous calls are possible but costly in volume |
| How many clouds? | One primary, a second one later | Abstractions, but not a "lowest common denominator" |
| Regulatory requirements? | Customer data in-country, control of encryption keys, auditing | Residency, own keys |
| What platform is on-prem today? | VMware and some Kubernetes | A unified platform on Kubernetes |
| Identity? | A corporate directory (AD) + SSO | Federation |
| Availability? | Mobile app 99.95%, core 99.99% | A link failure must not take everything down |
| Budget? | Cloud spend must be controlled | FinOps, egress |

### Functional requirements

1. Reliable network connectivity between the DCs and the cloud.
2. A single identity for people and workloads, the same roles and policies.
3. Replicating data from on-prem to the cloud (and back where needed).
4. A single way to deploy and manage configuration.
5. Service communication across the boundary with encryption and discovery.
6. Unified observability, auditing, secrets and key management.
7. Bursting peak workloads and DR into the cloud.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Links | Redundant, no single point of failure | The boundary is critical |
| Cross-boundary latency | ~5–20 ms, stable | Synchronous calls |
| Replication lag | < 1 min for analytics and anti-fraud | Freshness |
| Security | Zero trust, encryption, keys under the bank's control | The regulator |
| Independence of the sides | Link failure → degradation, not an outage | Availability |
| Cost | Transparent, no traffic surprises | Budget |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Links:             2 DCs × 2 dedicated 10 Gbit/s links into two different cloud connection points
                   usable throughput ~70% → ~0.9 GB/s per link

Initial data load:
                   the 50 TB core DB over one link → ~16 h
                   a 1 PB archive → ~13 days over the network → physical transfer (a data transfer appliance)

CDC:               200 GB of changes a day → ~2.3 MB/s on average, peak ×10 → ~25 MB/s
                   → the link is not the bottleneck, but lag depends on peaks and outages

Chattiness:        a mobile request making 20 sequential calls to on-prem at 10 ms each
                   → +200 ms of latency from the network alone
                   → aggregating APIs, caches, asynchrony

Egress:            100 TB a month out of the cloud × ~$0.02–0.09 per GB → ~$2–9k a month
                   → push data INTO the cloud (ingress is usually free), not back out

Peak compute:      5,000 cores × 48 h in the cloud vs buying hardware that sits idle 95% of the time
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| The initial load is large | Physical transfer + CDC to catch up |
| Cross-boundary latency is noticeable | Few synchronous calls, aggregating APIs |
| Egress costs money | Process where the data is, rather than pumping it |
| The link is a shared resource | QoS, monitoring, redundancy |
| Peaks are rare | The cloud for peaks, own hardware for the baseline |

---

## 4. Interfaces

⏱️ 2 min

| Interface | What | Properties |
|:----------|:-----|:-----------|
| DC ↔ cloud network | Dedicated links + a backup VPN, BGP | Redundancy, encryption (MACsec / IPsec) |
| DNS | Conditional zone forwarding in both directions | Names resolve in both environments |
| IdP → cloud | SAML / OIDC federation | Roles from directory groups |
| Workload → cloud / on-prem | Workload OIDC tokens, SPIFFE | No static keys |
| Git → clusters | GitOps agents in every cluster | Identical deployment |
| On-prem DB → cloud | A CDC stream (Kafka) | Ordered, with positions |
| Service ↔ service | mTLS through east-west gateways | Discovery, policies |

---

## 5. Data and Where It Lives

⏱️ 3 min

| Data | Source of truth | Copies | Why |
|:-----|:----------------|:-------|:----|
| Accounts and postings | The on-prem core | CDC → cloud (read-only) | Regulation, the mainframe |
| Customer personal data | On-prem | Tokenized / pseudonymized copies in the cloud | Minimization |
| Mobile app events | The cloud | Aggregates → on-prem if needed | Created in the cloud |
| Analytical store | The cloud | — | Elasticity |
| Anti-fraud models | Trained in the cloud | Deployed to both sides | Inference next to transactions |
| Secrets and keys | The bank's own HSM / KMS | Wrapped keys in the cloud | Key control |
| Configuration and manifests | Git | Clusters in both environments | GitOps |

🗣️ "The main data rule: **each dataset has exactly one source of truth and one writer**. Copies in the other environment are read-only. Two-way replication with writes on both sides breeds conflicts that are better avoided by design."

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    subgraph ONP["🏢 On-prem: 2 DCs"]
        CORE["Core banking,<br/>mainframe"]
        K8S1["On-prem<br/>Kubernetes"]
        HSM["HSM / KMS<br/>bank's keys"]
        IDP["Corporate<br/>directory and SSO"]
        CDC["CDC → Kafka"]
    end
    subgraph CLOUD["☁️ Public cloud"]
        K8S2["Cloud<br/>Kubernetes"]
        APP["Mobile<br/>backend"]
        DWH["Analytics,<br/>anti-fraud, ML"]
        BURST["Peak<br/>calculations"]
    end
    CORE --> CDC
    CDC -->|"change stream"| DWH
    APP -->|"aggregating API,<br/>mTLS"| CORE
    IDP -.->|"federation<br/>SAML / OIDC"| CLOUD
    HSM -.->|"keys under<br/>the bank's control"| CLOUD
    GIT["📜 Git: manifests,<br/>policies, IaC"] --> K8S1
    GIT --> K8S2
    OBS["📊 Unified<br/>observability and SIEM"] --- ONP
    OBS --- CLOUD
    ONP ===|"2 × 2 dedicated links<br/>+ backup VPN"| CLOUD
```

🗣️ "The key decisions:
- **the boundary follows the data**: the core and regulated data on-prem, new services and analytics in the cloud;
- **network**: redundant dedicated links from both DCs, BGP, a single non-overlapping address plan, hybrid DNS;
- **one identity**: the corporate IdP is federated with the cloud, and workloads get short-lived tokens instead of keys;
- **data flows as a stream** of CDC from the core into the cloud; the cloud reads copies and writes to the core only through APIs;
- **one platform**: Kubernetes in both environments, GitOps deployment, infrastructure as code, policy as code;
- **each side is statically stable**: if the link fails, it keeps working in a degraded mode."

---

## 7. Deep Dive 1: What Goes Where

> 🎤 "Why not move everything to the cloud? Or keep everything in-house?"

### Factors

| Factor | Pulls on-prem | Pulls to the cloud |
|:-------|:--------------|:-------------------|
| **Data gravity** | Huge data is already here, moving it is expensive | Data is created in the cloud |
| **Latency** | Needs proximity to the mainframe, equipment, the shop floor | Users nationwide, CDN, edge |
| **Regulation** | Requirements on location and control | A cloud with certifications and an in-country region |
| **Load profile** | Steady, high utilization | Spiky, seasonal, experimental |
| **Cost** | Long-term steady load is cheaper on own hardware | No capex, pay per use |
| **Development speed** | — | Managed services (DBs, ML, queues) |
| **Legacy** | Mainframe, licences, specialized hardware | — |

### Typical hybrid patterns

| Pattern | How | Example |
|:--------|:----|:--------|
| **Tiered application** | Front end and API in the cloud, the system of record on-prem | The bank's mobile app |
| **Data to the cloud for analytics** | CDC and exports → a cloud store | Analytics, anti-fraud, ML |
| **Cloud bursting** | Baseline on-prem, peaks in the cloud | Quarterly risk calculations |
| **DR to the cloud** | A copy in the cloud, started in a disaster | [DR strategies](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md#8-deep-dive-2-the-spectrum-of-strategies) |
| **Edge + cloud** | Processing next to equipment, aggregates to the cloud | Factories, stores |
| **Staged migration** | Hybrid as a transitional state | Moving services one by one |

> [!WARNING]
> The anti-pattern is splitting a chatty application **by layer**: the service in the cloud, its DB on-prem, 50 queries per operation. Every query adds 10 ms, and when the link fails the application is dead. Split along **domain boundaries**, where interaction is infrequent and coarse-grained.

---

## 8. Deep Dive 2: Network Connectivity

> 🎤 "How do you connect two DCs to the cloud reliably?"

### Links

| Option | Properties | Use |
|:-------|:-----------|:----|
| **A dedicated link** (Direct Connect, ExpressRoute, Interconnect) | A private link to the cloud, stable latency, 1–100 Gbit/s | The primary path |
| **IPsec VPN over the internet** | Quick to set up, variable latency, lower bandwidth | Backup, small volumes |
| **SD-WAN** | Managing many links and sites | Branches, stores |

**Redundancy**: from each DC, two links into **different** cloud connection points, over different physical routes (different carriers, different cable paths). Plus a VPN over the internet as the last resort. Routing uses **BGP**: when a link fails, routes switch over automatically; priorities are set with BGP attributes (AS path, local preference).

### The address plan

📘 **Why overlapping addresses are a disaster.** If a cloud VPC and a DC use the same private ranges (say, 10.0.0.0/16), routing between them is impossible without NAT, and NAT breaks service discovery, auditing and IP-based mTLS. The address plan is made **centrally, before the first VPC**: ranges for each DC, cloud region and environment, with room to grow. It is managed through IPAM.

### Topology in the cloud

- **Hub and spoke** (a transit gateway): links from the DCs land on a central hub, and application VPCs attach to the hub. Centralized rules, traffic inspection, one place for routes.
- Segmentation: production, test and regulated workloads in separate routing segments.

### DNS

- On-prem zones resolve from the cloud (conditional forwarding to the DC's DNS) and vice versa.
- Identical service names regardless of where a service runs — the basis for portability.

### Encryption and inspection

- Encryption on the link: MACsec (at the link layer) or IPsec over the dedicated link.
- Plus mTLS between services — zero trust: do not trust the network, even a private one (§12).

> [!TIP]
> Size bandwidth for the **worst** case: if one DC fails, all traffic goes through the other DC's links. Each link must handle both DCs' load, or a failure turns into an overload.

---

## 9. Deep Dive 3: Identity Federation

> 🎤 "How do you give people and services access in both environments without two sets of accounts?"

### People

```
The corporate directory (AD/LDAP) — the source of truth about employees and groups
  → the corporate IdP (SSO, MFA)
  → federation with the cloud (SAML / OIDC): the group "payments-dev" → a role in a cloud account
  → the same IdP for on-prem and cloud Kubernetes (OIDC), for consoles and tools
```

- **No local accounts** in the cloud (except emergency ones).
- **Offboarding** — disabling the user in the directory closes access everywhere.
- **Temporary access**: elevating privileges on request for a limited time (just-in-time), with auditing.
- **Break-glass**: emergency accounts for when the IdP is unavailable — kept in a vault, with alerts on use.

More on enterprise sign-in — [4I · 01](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/01_Design%20an%20Authentication%20and%20Authorization%20System/README.md#13-deep-dive-7-services-and-enterprise-sign-in).

### Workloads (services)

📘 **The problem with long-lived keys.** An on-prem service needs access to cloud storage. The easy path is to create an access key and put it in a config file. That is "secret zero": the key lives for years, leaks and is hard to rotate ([4I · 02](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md#7-deep-dive-1-secret-zero-and-authenticating-workloads)).

**Workload identity federation**:
```
A pod in on-prem Kubernetes gets a signed service account token (OIDC, issued by the cluster)
  → the cloud trusts that issuer (the cluster's public keys are registered)
  → the token is exchanged for short-lived cloud credentials (minutes to an hour) with a role mapped from the service account
  → no stored keys
```

The same works the other way: a cloud workload gets its platform's token and exchanges it for access to on-prem services or the secrets store.

**SPIFFE** provides uniform service identifiers (`spiffe://bank/payments/api`) and certificates for mTLS in both environments — one service identity model everywhere.

### Unified access policies

Roles and policies are described **once** as code and applied in both environments: cloud IAM, Kubernetes RBAC, mesh policies. Otherwise "payments-dev" in the cloud and on-prem will drift apart in meaning over time.

---

## 10. Deep Dive 4: Data Synchronization

> 🎤 "Analytics and anti-fraud in the cloud need transactions from the core. How?"

### Initial load + change stream

```mermaid
flowchart LR
    DB["On-prem core DB"] -->|"1. Snapshot<br/>(or a data transfer<br/>appliance)"| LAKE["Cloud<br/>store"]
    DB -->|"2. CDC from the DB log<br/>from the snapshot position"| K["Kafka /<br/>change stream"]
    K -->|"over the link"| CK["Stream in the cloud"]
    CK --> LAKE
    CK --> FRAUD["Real-time<br/>anti-fraud"]
```

1. **A snapshot** at a fixed DB log position. 50 TB over the network takes ~16 hours; a petabyte archive goes on a physical appliance.
2. **CDC** ([Change Data Capture](../../01_Fundamentals/11_Distributed%20transactions/README.md#12-cdc-change-data-capture)) reads the transaction log from the snapshot position and streams the changes — ~2.3 MB/s on average.
3. In the cloud the stream is applied to the store (a [lakehouse](../03_Design%20a%20Data%20Lakehouse%20%28Iceberg%20or%20Delta%20Lake%29/README.md#12-deep-dive-6-row-changes-merge-and-cdc) or a columnar warehouse) and fed to anti-fraud in parallel.

### Consistency rules

| Rule | Why |
|:-----|:----|
| **One writer per dataset** | Two-way writes → conflicts that resolve badly |
| **Read-only copies** | The cloud does not write to the accounts copy; changes go through the core's API |
| **Lag as a metric** | Consumers know how fresh the data is and show it |
| **Ordering by key** | CDC is partitioned by key (account), preserving the order of changes |
| **Idempotent application** | A replay after a link outage does not duplicate |

### What happens when the link fails

- CDC accumulates changes on-prem (Kafka with hours to days of retention headroom).
- After recovery it catches up. Link bandwidth must allow catching up on the backlog (peak × outage duration) in reasonable time.
- Cloud consumers see the lag growing and degrade deliberately (anti-fraud falls back to rules over stale profiles, flagging its decisions).

### Minimizing personal data

Only the needed fields go to the cloud, and personal data is **tokenized or pseudonymized** ([the privacy store](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md#8-deep-dive-2-encryption-and-tokenization)): analytics does not need the customer's name, a stable token is enough. The detokenization service stays on-prem.

> [!IMPORTANT]
> Senior+ signal: "move compute to the data, not data to the compute". If a report needs data that lives on-prem and the result is small, running it on-prem and transferring the result is cheaper and safer than copying the raw data to the cloud.

---

## 11. Deep Dive 5: A Unified Platform

> 🎤 "How do you keep teams from having to learn two different infrastructures?"

### A common abstraction layer

| Layer | Solution | Why |
|:------|:---------|:----|
| Compute | Kubernetes in both environments (self-run on-prem, managed in the cloud) | One deployment API |
| Deployment | GitOps: desired state in Git, agents in every cluster apply it | Identical, with audit and rollback |
| Infrastructure | IaC (Terraform/OpenTofu, Crossplane) with modules per environment | Reproducibility |
| Policies | Policy as code (OPA/Gatekeeper, Kyverno), the same everywhere | Nothing insecure can be deployed on either side |
| Artifacts | An image registry replicated to both environments, signed images | Fast and trusted |
| Cluster fleet management | A single console and cluster inventory | Hundreds of clusters |

### Not the lowest common denominator

🗣️ "Full portability — 'everything works the same everywhere' — is expensive: giving up the cloud's managed services in favour of what can also run on-prem. I would distinguish:
- **a portable core** — compute, deployment, identity, observability, policies;
- **environment-specific** — managed DBs and ML services in the cloud, the mainframe on-prem — used where it pays off, with the lock-in understood."

### Golden paths

The platform team provides service templates ("create a service" → a repository, a pipeline, manifests, monitoring, policies) where the environment is a parameter. Product teams do not think about network and IAM details.

> [!WARNING]
> Configuration drift: "manual console changes" in one environment that are not in Git gradually make the environments differ, and moving a workload during an incident fails. GitOps with automatic drift correction and no manual changes in production.

---

## 12. Deep Dive 6: Service Communication Across the Boundary

> 🎤 "The mobile backend in the cloud calls the core on-prem. How do you make that reliable and secure?"

### Aggregating APIs instead of chatter

From the estimates: 20 sequential calls at 10 ms = +200 ms. Solutions:
- **an aggregating API on the core side**: "give me everything for the home screen" in one call;
- **cached copies** in the cloud for immutable and rarely changing data (reference data, transaction history from CDC);
- **asynchrony** for writes: a payment is a command on a queue, the client gets "accepted", the result arrives as an event.

### A service mesh across clusters

- Cross-cluster service discovery ([multi-cluster](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md#14-deep-dive-8-multi-cluster-identity-and-operations)): `core-api.bank` resolves to the right environment.
- **East-west gateways**: cross-environment traffic goes through dedicated gateways at the boundary — a single point for policies, observability and rate limiting.
- **mTLS** with SPIFFE identities and "who may call whom" policies.

### Resilience

| Mechanism | Why |
|:----------|:----|
| Timeouts and retry budgets | The cross-boundary network is slower and less reliable |
| Circuit breakers | Do not hammer the core while it is degraded |
| Rate limiting at the gateway | An autoscaling cloud service can "flood" a core that does not scale |
| Queues for writes | Survive a link failure |

> [!IMPORTANT]
> Senior+ signal: the cloud scales elastically, the on-prem system does not. Autoscaling the mobile backend to 500 pods at a peak can bring down the bank's core. The defence is **rate limiting and queues at the boundary**, sized to the capacity of the weaker side.

---

## 13. Deep Dive 7: Observability, Security and Keys

### Unified observability

- Metrics, logs and traces from both environments go to one system ([observability](../../01_Fundamentals/16_Observability%20basics/README.md)), labelled by environment.
- **End-to-end traces** across the boundary: a request from the mobile app to the core is visible in full, including time spent on the link.
- Monitoring **the link itself**: latency, loss, utilization, BGP session state.
- The SIEM receives audit logs from cloud IAM, Kubernetes, the IdP and the network — a single security picture.

### Security

| Measure | How |
|:--------|:----|
| Zero trust | Do not trust the network: mTLS, authorization on every call |
| Segmentation | Production apart, regulated workloads apart, rules between segments |
| Cloud guardrails | Organization policies: no public buckets, allowed regions only, no user access keys |
| Secrets | A single secrets store, dynamic credentials |
| Images | Signing, scanning, only signed images allowed |

### Encryption keys

The regulator requires the bank to control the keys to its data in the cloud.

| Model | How | Control |
|:------|:----|:--------|
| Cloud-managed keys (default) | The cloud KMS creates and stores them | Minimal |
| **BYOK** | The bank generates the key in its HSM and imports it into the cloud KMS | Medium: it can be revoked |
| **HYOK / external KMS** | The key stays in the bank's HSM, and the cloud calls an external interface to wrap/unwrap data keys | Maximum: switch it off and the cloud cannot decrypt |

The price of HYOK is that cloud services depend on the bank's HSM and the link being available: if the link fails, encrypted data is inaccessible. This must be factored into the fault-tolerance architecture.

---

## 14. Deep Dive 8: Failures, DR and Cost

### Link failure

```mermaid
flowchart TD
    L["All DC ↔ cloud links<br/>are down"] --> ON["On-prem: the core runs,<br/>CDC accumulates changes"]
    L --> CL["Cloud: the mobile backend runs<br/>in a degraded mode"]
    CL --> R1["Balance and history —<br/>from copies, with a timestamp"]
    CL --> R2["Payments — queued,<br/>status 'processing'"]
    CL --> R3["Sign-in — with already issued tokens,<br/>new sign-ins depend on the IdP"]
    ON --> REC["Recovery:<br/>CDC catches up, queues<br/>are sent to the core"]
    CL --> REC
```

📘 **Static stability on each side.** Each environment must have everything it needs locally: data copies, secrets with enough remaining lifetime, an IdP replica or long-enough tokens, DNS. Then a link failure degrades features rather than stopping everything. **Identity** is especially important: if the IdP exists only on-prem, nobody can sign in to the cloud when the link is down. The fix is an IdP replica in the cloud or a cloud IdP synchronized with the directory.

### Split-brain

If a system runs active-active in both environments and the link fails, both sides may keep accepting writes to the same dataset — and they diverge. Hence the "one writer" rule (§10) and an explicit decision on which side is primary for each dataset.

### DR to the cloud

- The cloud is a cheap backup site for systems that do not have to be on-prem: [pilot light or warm standby](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md#8-deep-dive-2-the-spectrum-of-strategies), with data replicated and infrastructure described as code and brought up on command.
- For the core — the second on-prem DC (regulation), with the cloud as a third tier for selected components.
- Regular **drills**: the failover is actually executed, otherwise DR does not work.

### Cost (FinOps)

| Item | How to manage it |
|:-----|:-----------------|
| Egress | Process next to the data, compression, caches, no shuttling data back and forth |
| Idle cloud resources | Autoscaling, switching off unused resources, schedules for test environments |
| Steady load in the cloud | Reservations / committed-use discounts |
| Links | Sized to real utilization plus failover headroom |
| Own hardware | High utilization, otherwise it costs more than the cloud |
| Transparency | Cost tags by team and product, reports |

### An exit strategy

Regulators require a plan for leaving a cloud provider. A portable platform core (Kubernetes, IaC, open data formats such as [Iceberg](../03_Design%20a%20Data%20Lakehouse%20%28Iceberg%20or%20Delta%20Lake%29/README.md)) makes an exit real rather than theoretical. Lock-in to managed services is documented and assessed.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we defend |
|:---------|:-------------|:--------------|
| One link / one carrier | Loss of connectivity | 2 × 2 links, different routes, a backup VPN |
| Overlapping addresses | No routing without NAT | Central IPAM before starting |
| Chatty calls across the boundary | High latency | Aggregating APIs, caches, asynchrony |
| The cloud floods the core | The core goes down | Rate limiting and queues at the boundary |
| Long-lived access keys | Leaks | Workload identity federation |
| The IdP exists only on-prem | Nobody signs in to the cloud when the link fails | An IdP replica, long-lived tokens |
| Two-way writes | Conflicts, split-brain | One writer per dataset |
| CDC lag after an outage | Stale data | Retention headroom, bandwidth to catch up, a lag metric |
| Raw personal data in the cloud | A regulatory breach | Tokenization, minimization |
| Manual changes in one environment | Drift, DR does not work | GitOps |
| HYOK during a link failure | Cloud data cannot be decrypted | Account for it in the design, cache data keys |
| A surprise traffic bill | Budget | Process at the data, cost monitoring |

---

## 16. What Changes at 10x Scale

> 🎤 "Dozens of sites (branches, factories, edge) and two clouds?"

| Change | Why |
|:-------|:----|
| A transit network between clouds and sites (cloud WAN, SD-WAN) | Many connections |
| Fleet management for hundreds of clusters | Platform scale |
| Edge sites with static stability and periodic sync | Unreliable connectivity |
| A single data catalogue and residency policies | Data in many places |
| Multi-cloud identity and policies | Two IAMs |
| Automated site-failure drills | Too many combinations to test by hand |

---

## 17. Key Concepts and New Terms

### What is applied

| Concept | Where it is covered | How it is applied here |
|:--------|:--------------------|:-----------------------|
| DR strategies, RPO/RTO | [Tier 2 · 4G · 05](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md) | The cloud as a backup site |
| SSO, federation, OIDC | [Tier 2 · 4I · 01](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/01_Design%20an%20Authentication%20and%20Authorization%20System/README.md) | Access for people |
| Secret zero, dynamic credentials | [Tier 2 · 4I · 02](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md) | Access for workloads |
| Tokenization, residency | [Tier 2 · 4I · 03](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md) | Data in the cloud |
| CDC | [Fundamentals · 11](../../01_Fundamentals/11_Distributed%20transactions/README.md) | Synchronization |
| Multi-cluster, SPIFFE | [Tier 2 · 4G · 04](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.md) | Service communication |
| Lakehouse, open formats | [Tier 3 · 03](../03_Design%20a%20Data%20Lakehouse%20%28Iceberg%20or%20Delta%20Lake%29/README.md) | Analytics and exit |
| Observability | [Fundamentals · 16](../../01_Fundamentals/16_Observability%20basics/README.md) | Unified telemetry |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Hybrid cloud** | Own infrastructure + a public cloud as one platform |
| **Data gravity** | Compute is pulled to where the data is |
| **Dedicated link** | A private connection to the cloud |
| **BGP** | A protocol for exchanging routes and failing over links |
| **IPAM** | Centralized address management |
| **Hub and spoke / transit gateway** | A central routing point in the cloud |
| **Workload identity federation** | Exchanging a platform token for short-lived credentials |
| **East-west gateway** | A point for cross-cluster traffic with policies |
| **Cloud bursting** | Moving peak load to the cloud |
| **BYOK / HYOK** | Your own key, imported / kept in-house |
| **Configuration drift** | Actual state diverging from the described state |
| **FinOps** | Managing cloud costs |
| **Exit strategy** | A plan for leaving a provider |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How is hybrid cloud different from multi-cloud?</b></summary>

Hybrid is own infrastructure + a cloud; multi-cloud is several public clouds. The problems are similar (network, identity, data, a unified platform), but multi-cloud has no "own hardware" and instead has different IAMs, networks and managed services. Multi-cloud for "resilience" is usually more expensive than multi-region within one cloud.
</details>

<details>
<summary><b>How do you move an application from the DC to the cloud with minimal downtime?</b></summary>

Replicate data (CDC) to the cloud, deploy the application in the cloud next to the copy, validate it in shadow mode, switch traffic (DNS/load balancer) with a write freeze of a few minutes, reverse the replication direction in case of rollback, then switch off the old one.
</details>

<details>
<summary><b>What about provider offerings that put "the cloud in your DC" (Outposts, Azure Stack)?</b></summary>

These are the provider's racks in your DC with the same API as the cloud. Pros: a single API, proximity to on-prem data. Cons: dependence on management from the cloud region (a link is needed), a limited set of services, cost. It fits when you need proximity to data and a single API rather than full autonomy.
</details>

<details>
<summary><b>How do you ensure customer data does not leave the country?</b></summary>

An in-country cloud region, organization policies forbidding resources in other regions, data classification and placement policies, checking replication and backup paths (they must not leave the country either), auditing. Personal data is tokenized and keys are under the bank's control.
</details>

<details>
<summary><b>How do you organize the teams?</b></summary>

A platform team owns the shared foundation (network, identity, Kubernetes, GitOps, observability, policies) and provides golden paths. Product teams use self-service and own their services. A cloud centre of excellence sets standards, and a FinOps function provides cost transparency.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it is bad | ✅ How to do it right |
|:----------|:--------------|:---------------------|
| Splitting an application by layer across the boundary | Chattiness, latency, fragility | Split by domain |
| A single link | A single point of failure | Redundancy, different routes |
| Overlapping addresses | Routing becomes impossible | IPAM up front |
| Separate accounts in each environment | Access diverges | Federation with the IdP |
| Access keys in configs | Leaks | Workload federation |
| Two-way data writes | Conflicts | One writer |
| Raw personal data in the cloud | Regulation | Tokenization |
| The "lowest common denominator" | The cloud's strengths go unused | A portable core + deliberate lock-in |
| Manual changes | Drift | GitOps |
| A cloud that does not throttle load on on-prem | The core goes down | Rate limiting, queues |
| Ignoring egress | Surprise bills | Process at the data |
| An IdP on only one side | Sign-in fails when the link fails | A replica, static stability |

---

## 20. Cheat Sheet and Self-Check

### The 30-second answer

> Hybrid — the boundary follows data and requirements: the core, the mainframe and regulated data on-prem; new services, analytics, ML and peaks in the cloud; split by domain, not by layer (20 calls × 10 ms = +200 ms). Network: from each DC two dedicated links into different cloud connection points over different routes + a backup VPN, BGP, hub and spoke, a single non-overlapping address plan (IPAM), hybrid DNS, link encryption plus mTLS. Identity: corporate directory → IdP → SAML/OIDC federation with the cloud and Kubernetes, just-in-time access, break-glass; workloads use identity federation (a cluster token → short-lived cloud credentials), SPIFFE; policy as code applied the same everywhere. Data: one source of truth and one writer, a snapshot (50 TB ≈ 16 h, petabytes on an appliance) + CDC (~2.3 MB/s), read-only copies, tokenized personal data, compute to the data (egress costs money). Platform: Kubernetes in both environments, GitOps, IaC, an image registry, golden paths, a portable core + deliberate lock-in. The boundary: aggregating APIs, caches, queues, east-west gateways, rate limiting sized to the weaker side. Unified observability and SIEM, keys via BYOK/HYOK with the dependency accounted for. Link failure: each side is statically stable (data, tokens, IdP), writes are queued, CDC catches up; DR to the cloud with drills; FinOps and an exit strategy.

### Self-check

- [ ] I can justify what goes on-prem and what goes to the cloud
- [ ] I can name hybrid patterns and the split-by-layer anti-pattern
- [ ] I can design redundant network connectivity
- [ ] I can explain why the address plan is made up front
- [ ] I can design federation for people and workloads
- [ ] I can set up data synchronization with a single writer
- [ ] I can build a unified deployment platform
- [ ] I can protect on-prem from the cloud's elasticity
- [ ] I can choose a key management model
- [ ] I can describe behaviour during a link failure
- [ ] I can manage cost and explain an exit strategy

### Further reading

- AWS Direct Connect / Azure ExpressRoute / Google Cloud Interconnect documentation — redundancy architectures
- Workload identity federation documentation (AWS IAM Roles Anywhere, GCP Workload Identity Federation, Azure Workload Identity)
- The SPIFFE/SPIRE specification
- OpenGitOps — GitOps principles
- The Well-Architected Frameworks (AWS, Azure, Google) — sections on hybrid and multi-cloud architectures
- The FinOps Foundation — cost management practices
- The walkthroughs [Tier 2 · 4G · 05](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md) and [Tier 2 · 4I · 02](../../03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md)
