**English** | [Русский](README.ru.md)

# Tier 2 · 4G · 04. Service Discovery

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~3–4 h
> **Key aspects:** the service registry, registration (self and third-party), leases and heartbeats, graceful shutdown, liveness and readiness probes, passive outlier detection, client-side and server-side discovery, DNS and the service mesh, CP or AP for the registry, propagating changes at scale (watches, deltas, EndpointSlices), zone-aware and subset-based balancing, static stability and panic mode, multi-cluster and service identity
> **Builds on:** [Tier 2 · 4C · 02 Coordination](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md#9-deep-dive-3-sessions-ephemeral-nodes-and-failure-detection) (ephemeral nodes and [watches](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md#10-deep-dive-4-watches)), [12-communication](../../../01_Fundamentals/12_Communication/README.md#11-api-gateway-bff-and-service-mesh), [Tier 2 · 4G · 01 API Gateway](../01_Design%20an%20API%20Gateway/README.md#12-deep-dive-6-the-control-plane-and-configuration), [Tier 2 · 4G · 02 Global LB](../02_Design%20a%20Global%20Load%20Balancing%20System/README.md#10-deep-dive-4-health-checks), [07-consistency-models](../../../01_Fundamentals/07_Consistency%20models/README.md)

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
7. [Deep Dive 1: Registration and Deregistration](#7-deep-dive-1-registration-and-deregistration)
8. [Deep Dive 2: Health Checks](#8-deep-dive-2-health-checks)
9. [Deep Dive 3: Ways of Discovering](#9-deep-dive-3-ways-of-discovering)
10. [Deep Dive 4: Registry Consistency](#10-deep-dive-4-registry-consistency)
11. [Deep Dive 5: Propagating Changes at Scale](#11-deep-dive-5-propagating-changes-at-scale)
12. [Deep Dive 6: Balancing, Zones and Subsets](#12-deep-dive-6-balancing-zones-and-subsets)
13. [Deep Dive 7: Failure Modes and Resilience](#13-deep-dive-7-failure-modes-and-resilience)
14. [Deep Dive 8: Multi-Cluster, Identity and Operations](#14-deep-dive-8-multi-cluster-identity-and-operations)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In a world of static servers, a service's address could be written into configuration. In the cloud and Kubernetes, instances **constantly appear and disappear**: deploys, autoscaling, machine failures, preemption. Service A needs to know, at every moment, **the current list of healthy instances** of service B — and to learn about changes within seconds.

The problem seems simple ("a registry of addresses"), but in an interview it tests an understanding of subtle things: what to do when the registry is unavailable, why an empty registry response is more dangerous than a stale one, how to avoid sending gigabytes on every deploy, and why a "deep" health check can take down the whole system.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Failure detection | Leases, heartbeats, health checks |
| CAP trade-offs | CP or AP for the registry |
| Propagating changes | Watches, deltas, splitting lists |
| Integration with balancing | Zones, weights, subsets |
| Resilience | Client-side caching, panic mode |
| Platform architecture | Kubernetes, the service mesh, multi-cluster |

> [!TIP]
> The key idea: "For service discovery, **availability matters more than strict consistency**: a client survives a stale list where some addresses are already dead, using retries and outlier detection; but an empty list or an unavailable registry means every call fails."

---

## 1. Problem Statement

> 🎤 "Design service discovery for a company: 2,000 services, ~100,000 instances in Kubernetes across three regions, plus some on virtual machines. Instances change constantly due to deploys and autoscaling. Service A must find healthy instances of service B, and changes must arrive within seconds."

**Scenarios:**

```
Deploying orders: 200 old pods are replaced with new ones over 10 minutes → callers mustn't see errors
A pod fails → within a few seconds requests stop going to it
A service in zone A calls service B → preferably B's instances in the same zone
The Kubernetes control plane is unavailable for 10 minutes → calls between services keep working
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
| How many instances? | ~100,000, 2,000 services | Scalable propagation |
| Rate of change? | A few per second on average; thousands per minute during mass deploys | Batching, deltas |
| Platforms? | Mostly Kubernetes, some on VMs | One registry for both |
| How do services call each other? | gRPC and HTTP; a service mesh for some | Several discovery methods |
| Propagation speed? | Changes reach callers within 5–10 s | Push, not polling once a minute |
| Regions and zones? | 3 regions, 3 zones each | Prefer the own zone, fail over to others |
| Security? | mTLS between services | Identity tied to discovery |

### Functional requirements

1. Registering instances (automatically by the platform or an agent).
2. Deregistering on shutdown and failure.
3. Health checks: whether an instance can take traffic.
4. Lookup: the list of a service's healthy instances with metadata (zone, version, weight).
5. Subscribing to changes.
6. Zone and region awareness, failing over to neighbors.
7. Metadata for canaries and routing by version.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Lookup latency | Microseconds (local) | On the path of every call |
| Propagation | Seconds | Deploys without errors |
| Availability | A registry failure doesn't stop calls | Otherwise everything fails |
| Scale | 100,000 instances, a million subscriptions | Growth |
| Security | You can't register under someone else's name | Traffic hijacking |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Instances:         100,000; a record ~200 B → ~20 MB for the whole registry — fits in memory
Changes:           ~3/s on average; a mass deploy — 1,000+/min
Subscribers:       100,000 clients × ~10 dependencies = ~1M subscriptions

Naive broadcasting:
  a service of 5,000 pods, the whole list ~500 KB
  each change to one pod → 500 KB × 10,000 subscribers = 5 GB of traffic per change ❗
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| The registry is small | Entirely in memory, with copies at the clients |
| A million subscriptions | Aggregating per node, a distribution hierarchy |
| Sending the full list on each change means gigabytes | Deltas, list splitting, batching |
| A lookup on every call | A local cache, no network request |

---

## 4. API

⏱️ 2 min

```http
Registration (usually done by the platform or an agent):
PUT /v1/services/orders/instances/orders-7f9c
{ "address": "10.4.17.23", "port": 8443, "zone": "eu-central-1a",
  "metadata": { "version": "v2.14", "canary": "false" }, "weight": 100,
  "lease_ttl": "15s" }
PUT /v1/services/orders/instances/orders-7f9c/heartbeat

Lookup and subscription:
GET  /v1/services/orders/instances?healthy=true&zone=eu-central-1a
WATCH /v1/services/orders  → a stream: { version: 81, added: [...], removed: [...], updated: [...] }

DNS:
orders.prod.svc.cluster.local → A records of healthy instances (or a virtual IP)
```

---

## 5. Data Model

⏱️ 2 min

```
service → instances:
  instance_id, address, port, zone, region,
  metadata (version, canary, protocol), weight,
  health: { ready, last_heartbeat, lease_expires_at },
  identity (the service name for mTLS)

A registry version (monotonically increasing) — for deltas and acknowledgments
```

| Decision | Why |
|:---------|:----|
| A lease with an expiry | A failed instance disappears on its own, with no explicit deregistration |
| Metadata in the record | Routing by version, zone, canary |
| A registry version | The client knows which changes it has already received |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    subgraph K8S["A Kubernetes cluster"]
        POD["🧩 Pods"] -->|"readiness"| KUBELET["kubelet:<br/>liveness / readiness probes"]
        KUBELET --> API["☸️ API server + etcd"]
        API --> EPC["The endpoints controller<br/>(EndpointSlices)"]
    end
    VM["🖥️ A VM + an agent"] -->|"registration,<br/>heartbeats"| REG
    EPC --> REG["📇 The registry / discovery control plane<br/>(e.g. istiod, Consul)"]
    REG -->|"pushing deltas<br/>(xDS / watch)"| SC["🔀 A sidecar / node agent<br/>or a client library"]
    SC --> APP["Service A"]
    SC -->|"balancing,<br/>outlier detection"| B["Service B's instances"]
    DNS["🌐 DNS (CoreDNS)"] -.->|"for simple clients"| APP
```

🗣️ "Key decisions:
- **registration is third-party**: in Kubernetes the platform does it itself (ready pods land in endpoints), and on VMs an agent does; the application knows nothing about the registry;
- **health** — readiness probes in the kubelet or agent, plus passive outlier detection on the caller's side;
- **the discovery control plane** watches the registry and **pushes deltas** to sidecar proxies or node agents; the caller has a local copy, so lookups need no network;
- for simple clients — **DNS**;
- when the control plane is unavailable, the data at the clients keeps working — **static stability**."

---

## 7. Deep Dive 1: Registration and Deregistration

> 🎤 "Who registers an instance in the registry: the service itself or the platform?"

| Approach | How | Pros | Cons |
|:---------|:----|:-----|:-----|
| **Self-registration** | The service calls the registry on startup and sends heartbeats (like Eureka clients) | The service itself knows when it's ready | A library in every language, registry logic in application code |
| **Third-party registration** ⭐ | The platform or an agent sees the instance and registers it (Kubernetes, the Consul agent) | The application doesn't know about the registry; uniform | Needs an agent or platform integration |

### Leases and heartbeats

📘 An instance registers with **a lease** (e.g. 15 s) and renews it with heartbeats. If the instance fails or loses the network, heartbeats stop, the lease expires, and the record is removed. It's the same mechanism as ephemeral nodes in [the coordination service](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md#9-deep-dive-3-sessions-ephemeral-nodes-and-failure-detection).

| Parameter | Trade-off |
|:----------|:----------|
| A short lease (5 s) | Failures are noticed quickly, but there are many heartbeats and a risk of false deregistration during a GC pause |
| A long lease (60 s) | Little load, but traffic goes to a dead instance for a minute |

### Graceful shutdown

```
Wrong: the process received SIGTERM → exited immediately
  → for a few more seconds callers keep sending it requests (their registry copy is stale) → errors

Right:
  1. The instance is marked "not ready" (readiness = false) / deregistered
  2. Wait until the change reaches the callers (a few seconds)
  3. Finish in-flight requests, close connections
  4. Exit the process
```

> [!WARNING]
> Errors "at the start of every deploy" almost always mean that an instance stops **before** callers learned it was leaving. The fix is a delay before stopping (preStop) and draining, not a faster registry.

---

## 8. Deep Dive 2: Health Checks

> 🎤 "How do you know an instance can be handed out to callers?"

### Kinds of probes

| Probe | The question | Action on failure |
|:------|:-------------|:------------------|
| **Liveness** | Is the process alive and not hung? | Restart it |
| **Readiness** | Is it ready to take traffic right now? | Remove it from the discovery list (don't restart it) |
| Startup | Has a long startup finished? | Until it passes, the other probes don't apply |

### Active and passive

| Type | How | Strength |
|:-----|:----|:---------|
| **Active** | An agent or the kubelet polls the instance periodically | Notices failures without traffic |
| **Passive (outlier detection)** | A caller sees 5 consecutive errors from an instance → ejects it for 30 s | Sees real problems from the caller's point of view (network, overload), reacting instantly |

📘 The best is a combination: the registry knows "the instance is alive and ready", and the client additionally ejects instances that actually respond with errors.

### A dangerous "deep" check

```
The orders service's readiness checks: "is the database available?"
The database becomes unavailable for a minute
→ EVERY orders instance becomes "not ready" at the same moment
→ the registry is empty → callers get "no instances" instead of fast errors or degradation
→ after the database recovers — every instance returns at once: a stampede ❌
```

> [!IMPORTANT]
> **Senior+ signal:** readiness should check **the instance's own ability** to serve requests, not the health of shared dependencies. A shared dependency failing makes every instance unhealthy at once — and discovery turns a partial problem into a complete outage.

---

## 9. Deep Dive 3: Ways of Discovering

> 🎤 "How does a caller learn the addresses?"

| Method | How | Pros | Cons |
|:-------|:----|:-----|:-----|
| **Client-side** | A library gets the list from the registry and picks an instance itself (Netflix's Eureka + Ribbon) | No extra network hop, smart balancing | A library in every language, updates across every service |
| **Server-side** | The call goes to a load balancer or a virtual IP, which knows the instances (a cloud LB, a Kubernetes Service via kube-proxy) | A simple client | An extra hop, the load balancer is a shared dependency, simple balancing |
| **DNS** | Service name → addresses | Works everywhere | TTL caching, little metadata, response size limits, no fast reaction |
| **A sidecar / service mesh** ⭐ | A local proxy (Envoy) next to the service receives instances via xDS and balances | Language-independent, smart balancing, mTLS and retries "for free" | An extra component, resources and complexity |

```mermaid
flowchart LR
    subgraph C1["Client-side"]
        A1["Service A<br/>+ a library"] --> B1["A B instance"]
    end
    subgraph C2["Server-side"]
        A2["Service A"] --> LB["A load balancer /<br/>a virtual IP"] --> B2["A B instance"]
    end
    subgraph C3["Sidecar"]
        A3["Service A"] --> P["A local proxy"] --> B3["A B instance"]
    end
```

📘 A service mesh is essentially client-side discovery moved out of a library into a separate process next to the service: smart balancing without code in every language.

---

## 10. Deep Dive 4: Registry Consistency

> 🎤 "Does the registry need to be strongly consistent?"

| Approach | Example | During a network partition |
|:---------|:--------|:---------------------------|
| **CP** | ZooKeeper, etcd, Consul (servers on Raft) | The minority side can't register and (with strict reads) can't answer — discovery "breaks" there |
| **AP** | Eureka: nodes replicate to each other without consensus | Each side answers, but the data may diverge |

📘 When Netflix built Eureka, it justified choosing AP this way: for service discovery, **it's better to return a possibly stale list than none at all**. A client survives a stale address by retrying on another instance; no answer means the call fails.

### Self-preservation mode

```
Within a minute, the registry stopped receiving heartbeats from 40% of instances
Option 1: 40% of instances failed at once — unlikely
Option 2: a network problem between the instances and the registry — more likely

Self-preservation mode: if too many heartbeats disappear at once — DON'T remove the records;
assume the problem is in the network, not the instances
```

### How Kubernetes does it

📘 Kubernetes stores its state in etcd (CP), but **the data plane doesn't depend on it in the moment**: kube-proxy and sidecar proxies hold the last known lists. If the control plane is unavailable, new changes don't propagate, but existing calls keep working — a combination of strict storage and available use.

---

## 11. Deep Dive 5: Propagating Changes at Scale

> 🎤 "A service has 5,000 pods and a deploy is underway. How do you avoid sending gigabytes to subscribers?"

### The problem with full broadcasting

```
The endpoints list of a 5,000-pod service: ~500 KB
Each change (a pod replaced) → the full list to all 10,000 subscribers = 5 GB
A deploy changes 5,000 pods → terabytes of traffic to the control plane and nodes ❌
```

### Solutions

| Solution | How |
|:---------|:----|
| **Splitting lists** (like Kubernetes EndpointSlices) | The list is split into slices of ~100 instances; a pod change touches one slice (~10 KB) |
| **Deltas** | Send "added / removed / changed" rather than the whole list (incremental xDS) |
| **Batching** | Changes over 100–500 ms are merged into one update — a deploy doesn't generate thousands of messages |
| **Aggregating per node** | One agent per machine subscribes on behalf of all its pods, rather than each pod separately |
| A distribution hierarchy | Regional relays reduce the load on the center |
| **Versions and acknowledgments** | The client acknowledges a version; after a disconnect — it fetches what it missed, or a full snapshot |
| Subscribing only to what's needed | A sidecar gets data only about the services its application calls, not all 2,000 |

> [!TIP]
> A good phrasing: "The cost of propagation = the rate of change × the update size × the number of subscribers. Each factor is reduced by its own technique: batching, deltas and slices, and subscribing only to dependencies."

---

## 12. Deep Dive 6: Balancing, Zones and Subsets

> 🎤 "Service A is in zone 1a. B has instances in all three zones. Where do you send traffic?"

### Zone awareness

| Decision | Why |
|:---------|:----|
| **Prefer the own zone** | Lower latency; cross-zone traffic in the cloud costs money |
| Spilling over to other zones when short | If the own zone has few healthy instances or they're overloaded |
| Proportionality | If A has many pods in zone 1a and B has few, a strict "own zone only" overloads B in 1a |
| Failing over to another region | When the whole region has no healthy instances |

### Subsets

```
Service A: 1,000 instances, service B: 1,000 instances
Each A holds connections to every B → 1,000,000 connections
→ memory, connection keepalives, load on B ❌

Subsets: each A connects to a subset of ~50 B instances,
chosen so that the load on B stays even
→ 50,000 connections
```

📘 Google described **deterministic subsetting** for its services: clients are divided into groups, each group gets its own set of backends, so each backend serves roughly the same number of clients.

### Metadata

| Metadata | Use |
|:---------|:----|
| Version | Routing part of the traffic to a canary |
| Weight | A new instance gets less traffic (warm-up) |
| Protocol | HTTP/1.1, HTTP/2, gRPC |

---

## 13. Deep Dive 7: Failure Modes and Resilience

> 🎤 "The registry is unavailable for 10 minutes. What happens to calls?"

| Failure | The dangerous reaction | The right reaction |
|:--------|:-----------------------|:-------------------|
| **The registry is unavailable** | Clients clear their cache and are left without addresses | **Use the last known list** (static stability); new changes can wait |
| **The registry returned an empty list** | Calls fail with "no instances" | Don't take an empty answer as truth if there used to be many instances; keep the previous list and raise an alert |
| **Most instances are "unhealthy"** | All traffic goes to the few "healthy" ones → they fall over | **Panic mode** (as in Envoy): if fewer than a threshold (e.g. 50%) are healthy, ignore health and spread across all — most likely the checks themselves are wrong |
| A stale address in the cache | A connection error | A retry on another instance, outlier detection |
| A mass deploy | A wave of changes | Batching, deltas, slices |
| A false deregistration due to a GC pause | The instance drops out of rotation | A sufficient lease, self-preservation |

> [!WARNING]
> The most dangerous design mistake is when a failure of **the discovery system** turns into a failure of **every call**. The data plane must keep working on the last known data, and suspicious answers (empty, "everything unhealthy") mustn't be applied blindly.

---

## 14. Deep Dive 8: Multi-Cluster, Identity and Operations

### Multi-cluster and regions

| Decision | Why |
|:---------|:----|
| Global service names (`orders.global`) | Calls independent of the cluster |
| Locality: own cluster → own zone → region → another region | Latency and cost |
| Failing over to another region when there are no healthy local instances | Resilience |
| Federating registries | Each cluster keeps its own registry and exchanges summaries — with no single global point of failure |

### Identity and security

| Decision | Why |
|:---------|:----|
| **Permissions to register** | Only payments service instances can register as payments — otherwise an attacker could hijack traffic |
| **The service identity in a certificate** (e.g. a SPIFFE ID) | With mTLS, the caller verifies that the other end really is orders, not just "an address from the registry" |
| Automatic issuance and rotation of certificates | Short-lived certificates |
| Policies on "who may call whom" | Discovery answers "where", authorization answers "may I" |

### Operations

| Metric | What it shows |
|:-------|:--------------|
| Propagation delay (change → received by clients) | Reaction speed |
| The number of healthy instances per service and zone | Capacity |
| The rate of changes and update sizes | Load on the control plane |
| The number of subscriptions and lagging clients | The health of distribution |
| Panic mode and self-preservation triggers | Problems with checks or the network |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Stopping without draining | Errors on every deploy | Deregister → wait → drain → stop |
| A deep readiness check | A dependency failing = every instance unhealthy | Check only the instance itself |
| The registry is unavailable | No addresses | The last known list at the clients |
| An empty registry response | Every call fails | Don't apply suspicious responses |
| "Everything unhealthy" | Overloading the few | Panic mode |
| Broadcasting full lists | Gigabytes per change | Slices, deltas, batching |
| A million connections | Memory and load | Subsets |
| Own zone only | Overload in the zone | Proportionality and spillover |
| Registering under someone else's name | Traffic hijacking | Permissions, identity in certificates |
| A CP registry during a partition | Discovery unavailable in the minority | Client-side caching, an AP layer for reads |

---

## 16. What Changes at 10x Scale

> 🎤 "A million instances and 20,000 services?"

| Change | Why |
|:-------|:----|
| A control plane hierarchy (center → regions → nodes) | The scale of distribution |
| Mandatory subscription to dependencies only | A sidecar can't hold the whole world |
| Cells with local discovery | Limiting the blast radius |
| Subsets by default | The number of connections |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Ephemeral nodes, watches | [Tier 2 · 4C · 02](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md) | Leases and subscriptions |
| The service mesh | [12-communication](../../../01_Fundamentals/12_Communication/README.md) | Sidecar discovery |
| Distributing configuration (xDS) | [Tier 2 · 4G · 01](../01_Design%20an%20API%20Gateway/README.md) | Propagating endpoints |
| Health checks, quorums | [Tier 2 · 4G · 02](../02_Design%20a%20Global%20Load%20Balancing%20System/README.md) | Instance health |
| Consistency models | [07-consistency-models](../../../01_Fundamentals/07_Consistency%20models/README.md) | CP versus AP |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **A service registry** | A list of service instances with metadata |
| **Self- and third-party registration** | The service registers itself, or the platform registers it |
| **A lease and a heartbeat** | A record lives as long as it's renewed |
| **Liveness, readiness, startup** | Alive, ready for traffic, finished starting |
| **Outlier detection** | The client ejects instances that return errors |
| **Client-side and server-side discovery** | The instance is chosen by the client or by a load balancer |
| **Self-preservation** | Not removing records on a mass loss of heartbeats |
| **EndpointSlices** | Splitting large instance lists |
| **Subsets** | Each client connects to a part of the backends |
| **Static stability** | Running on the last data when the control plane fails |
| **Panic mode** | Ignoring health when too few instances are healthy |
| **A SPIFFE ID** | A service's identity in a certificate |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Why not use only DNS?</b></summary>

DNS works everywhere, but responses are cached by TTL (often longer), it carries little metadata (zone, version, weight), responses have size limits, and clients usually use the first address — poor balancing. For simple cases DNS is enough; for fast reaction and smart balancing you need a push mechanism.
</details>

<details>
<summary><b>How do you discover stateful services (databases with a leader)?</b></summary>

Besides the list of instances, you need the role: who's the leader, who's a replica. The database cluster publishes the role itself (via a coordination service), and clients or proxies route writes to the leader and reads to the replicas. On a leader change, propagation speed and protection against writing to the old leader (fencing) matter.
</details>

<details>
<summary><b>How do you discover external services (SaaS, another team's databases)?</b></summary>

Register them as "external services" with fixed addresses or DNS names in the same registry — so that policies, mTLS (where possible) and observability are uniform.
</details>

<details>
<summary><b>How do discovery and canary deploys relate?</b></summary>

Version metadata in the registry lets proxies send a share of traffic to new-version instances; on problems, the canary's weight is lowered to zero without recreating instances.
</details>

<details>
<summary><b>How does Consul differ from Eureka?</b></summary>

Consul — servers on Raft (CP storage), agents on every node with health checks, DNS and an HTTP API, integration with a service mesh. Eureka — an AP registry with client self-registration and a self-preservation mode. The choice is between strictness and the simplicity of staying available during a partition.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Stopping an instance immediately | Errors on every deploy | Deregister → wait → drain |
| Readiness checks a shared database | A complete outage when the database fails | Check only the instance |
| A network request to the registry on every call | Latency, a dependency | A local cache, push updates |
| Clearing the cache when the registry is unavailable | Every call fails | Static stability |
| Applying an empty registry response | Every call fails | Protection against suspicious responses |
| The full list on every change | Gigabytes of traffic | Deltas, slices, batching |
| Every client to every backend | Millions of connections | Subsets |
| Strictly own zone only | Overload | Proportionality, spillover |
| Anyone can register | Traffic hijacking | Permissions and identity |
| Active checks only | A late reaction to real errors | Plus outlier detection |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Registration is third-party: Kubernetes itself adds ready pods to endpoints, and an agent does it on VMs; records live by a lease with heartbeats. Graceful shutdown: deregister (readiness = false) → wait for propagation → drain → stop. Health: liveness (restart), readiness (remove from rotation, checking only the instance itself, not shared dependencies) + passive outlier detection at the callers. Discovery: client-side (a library), server-side (a load balancer, a virtual IP), DNS (simple, but caching and little metadata), a sidecar / service mesh (Envoy receives instances via xDS). The registry: for discovery, availability matters more than strictness — AP, or CP storage with a data plane running on a cache; self-preservation on a mass loss of heartbeats. Scale: cost = rate × size × subscribers → batching, deltas, slices (EndpointSlices), per-node aggregation, subscribing only to dependencies. Balancing: the own zone with proportionality and spillover, subsets against a million connections, metadata for canaries. Resilience: the last known list when the registry fails, never applying empty responses, panic mode when "everything is unhealthy". Multi-cluster — locality and federation; security — permissions to register and identity in certificates for mTLS.

### Self-check

- [ ] I can compare self- and third-party registration
- [ ] I can explain leases and choose a duration
- [ ] I can describe an instance's graceful shutdown
- [ ] I can tell liveness from readiness and explain the danger of deep checks
- [ ] I can compare the four ways of discovering
- [ ] I can justify choosing CP or AP for the registry
- [ ] I can compute the cost of propagation and reduce it
- [ ] I can explain zone awareness and subsets
- [ ] I can list the failure modes and the protections
- [ ] I can connect discovery with identity and mTLS

### Further reading

- The Netflix Tech Blog — Eureka and the reasons for choosing AP
- Kubernetes documentation: Services, EndpointSlices, probes, Pod termination
- Envoy documentation: EDS / xDS, outlier detection, the panic threshold, zone-aware routing
- The Google SRE Book, the chapter *Load Balancing in the Datacenter* (subsetting)
- Consul and SPIFFE documentation
