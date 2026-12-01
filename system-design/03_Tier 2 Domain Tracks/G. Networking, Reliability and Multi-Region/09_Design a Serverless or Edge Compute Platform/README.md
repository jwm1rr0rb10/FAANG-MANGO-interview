**English** | [Русский](README_RU.md)

# Tier 2 · 4G · 09. A Serverless / Edge Compute Platform

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** the invocation model (synchronous, asynchronous, event sources), routing to warm execution environments, isolation (containers, gVisor, Firecracker microVMs, isolates), cold starts and their components, the code cache and lazy loading, snapshots and warm pools, scaling by concurrency and to zero, placement on hosts, asynchronous invocations with retries and DLQs, polling queues and streams, limits and protecting dependencies, per-millisecond billing, versions and aliases, networking and reliability
> **Builds on:** [Tier 2 · 4G · 03 CDN Edge](../03-cdn-edge-compute/README.md#12-deep-dive-6-edge-functions) (edge functions and isolates), [Tier 2 · 4E · 04 Agents](../../4e-ai-ml-infra/04-agentic-system/README.md#10-deep-dive-4-sandboxed-code-execution) (sandboxes), [Tier 2 · 4F · 06 Autoscaling](../../4f-data-processing/06-autoscaling/README.md#14-deep-dive-8-the-platforms-architecture-and-observability) (scaling to zero), [Tier 2 · 4G · 08 Multi-tenant](../08-multi-tenant-saas/README.md#10-deep-dive-4-noisy-neighbors), [Tier 1 · 18 Message Queue](../../../tier-1/18-distributed-message-queue/README.md)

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
7. [Deep Dive 1: Invocation and Routing to Execution Environments](#7-deep-dive-1-invocation-and-routing-to-execution-environments)
8. [Deep Dive 2: Isolation](#8-deep-dive-2-isolation)
9. [Deep Dive 3: Cold Starts](#9-deep-dive-3-cold-starts)
10. [Deep Dive 4: Scaling and Placement](#10-deep-dive-4-scaling-and-placement)
11. [Deep Dive 5: Asynchronous Invocations and Event Sources](#11-deep-dive-5-asynchronous-invocations-and-event-sources)
12. [Deep Dive 6: Limits, Fairness and Protecting Dependencies](#12-deep-dive-6-limits-fairness-and-protecting-dependencies)
13. [Deep Dive 7: Billing and Observability](#13-deep-dive-7-billing-and-observability)
14. [Deep Dive 8: Versions, Networking, Reliability and the Edge](#14-deep-dive-8-versions-networking-reliability-and-the-edge)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

A serverless platform (like AWS Lambda, Google Cloud Run, Azure Functions) promises the customer: "Upload your code — we'll run it when a request arrives, scale it from zero to thousands of copies, and charge only for execution time." For the platform, this means: **millions of different customers' functions** on shared machines, **untrusted code** under strict isolation, starting a new copy within **milliseconds**, and near-full hardware utilization even though most functions sit idle most of the time.

In [the CDN](../03-cdn-edge-compute/README.md#12-deep-dive-6-edge-functions) we covered lightweight edge functions in isolates. Here it's a general platform: functions in any language, running for up to minutes, with access to the customer's network, asynchronous invocations and event sources.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Isolating untrusted code | MicroVMs, isolates, density |
| Startup latency | Cold starts, caching, snapshots |
| Resource scheduling | Placement, bin-packing, memory oversubscription |
| Scaling | From zero to thousands, bursts |
| Reliable delivery | Asynchronous invocations, retries, DLQs |
| Multi-tenancy | Quotas, fairness, protecting dependencies |
| Accounting | Per-millisecond billing |

> [!TIP]
> The key idea: "Serverless is **a scheduling problem**: keep enough warm environments that there are almost no cold starts, and few enough that you're not paying for idle memory. Everything else — isolation, the code cache, snapshots — is a way to make cold starts cheaper."

---

## 1. Problem Statement

> 🎤 "Design a serverless platform: customers upload functions (Node.js, Python, Java, Go, containers), and functions are invoked over HTTP, asynchronously, and from queues. A million functions, a peak of 10 million invocations per second, durations from milliseconds to 15 minutes, billing by execution time."

**Scenarios:**

```
An HTTP request → the resize-image function → a response in 80 ms (a warm environment)
A function hasn't been invoked for an hour → the first request: a cold start of ~200 ms for Python, seconds for Java without a snapshot
A sale: the checkout function goes from 10 to 5,000 concurrent copies within a minute
Messages in a queue → the function processes them in batches, failed ones go to a DLQ after retries
The customer pays: 2.3M invocations × 120 ms × 512 MB
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 27 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many functions and invocations? | ~1M functions, a peak of ~10M invocations/s | A huge fleet; most functions are rarely invoked |
| Duration? | ~100 ms on average, 15 minutes at most | Concurrency and timeouts |
| Languages? | Popular runtimes + container images | Different cold starts |
| Memory? | 128 MB – 10 GB per function | Packing onto hosts |
| The concurrency model? | One environment handles one request at a time (like Lambda) | The number of environments = concurrency |
| Isolation? | Different customers' code on the same machines | Strong isolation (microVMs) |
| Cold starts? | The target is hundreds of milliseconds for common runtimes | A cache, warm pools, snapshots |
| Event sources? | HTTP, asynchronous invocations, queues, streams | Polling components |

### Functional requirements

1. Uploading a function: code or an image, a runtime, memory, a timeout, variables.
2. Synchronous invocation (HTTP / API) and asynchronous invocation.
3. Event sources: queues, streams, schedules.
4. Automatic scaling from zero.
5. Versions, aliases, weighted routing between versions.
6. Concurrency limits per account and per function.
7. Logs, metrics, tracing.
8. Billing by execution time and memory.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Warm invocation overhead | Single-digit milliseconds | Unnoticeable to the customer |
| Cold start | Hundreds of ms (excluding the customer's code initialization) | User experience |
| Isolation | One customer's code can't reach another's | Security |
| Scaling | Thousands of new copies within seconds to minutes | Bursts |
| Utilization | High, despite idle functions | Economics |
| Availability | A host or zone failure goes unnoticed | The platform's promise |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Concurrency = rate × duration (Little's law):
  10M invocations/s × 0.1 s = 1M simultaneously running environments

Memory:   1M environments × 256 MB on average ≈ 256 TB of RAM
          a host with 512 GB of RAM → ~500 hosts just for running environments,
          plus warm idle environments, headroom, fault tolerance → thousands of hosts

Code:     a 50 MB function package; downloading it over 1 Gbps ≈ 0.4 s → unacceptable on a cold start
          → a code cache on hosts and in the zone

Functions: 1M functions, most invoked rarely → keeping them all warm is impossible
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A million simultaneous environments | Dense isolation with small overhead |
| Hundreds of TB of memory | Packing, oversubscription, quickly reclaiming idle environments |
| Downloading code takes hundreds of ms | A multi-tier cache, lazy loading |
| Most functions are cold | Cold starts must be cheap |

---

## 4. API

⏱️ 2 min

```http
POST /v1/functions
{ "name": "resize-image", "runtime": "python3.12", "code": "s3://…/resize.zip",
  "memory_mb": 512, "timeout_s": 30, "env": {...},
  "reserved_concurrency": 200, "provisioned_concurrency": 10 }

POST /v1/functions/resize-image:invoke        ← synchronous, the response in the body
X-Invocation-Type: RequestResponse

POST /v1/functions/send-email:invoke          ← asynchronous, 202 Accepted
X-Invocation-Type: Event

POST /v1/event-source-mappings
{ "function": "process-orders", "source": "queue://orders", "batch_size": 100 }

POST /v1/functions/checkout/aliases/live
{ "routing": { "v41": 0.9, "v42": 0.1 } }     ← a canary between versions
```

---

## 5. Data Model

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| Function metadata, versions, aliases | The control plane's replicated DB | Invocation configuration |
| Code and images | Object storage + caches in zones and on hosts | Fast startup |
| **Environment state** (function, host, idle / busy, when created) | In the assignment service's memory, sharded | Routing invocations |
| Asynchronous invocations | A durable queue | Don't lose events |
| Event source offsets | The polling components' store | Resuming after failures |
| Billing records | A stream → aggregation | Invoices |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    C["👤 Clients, HTTP"] --> FE["🚪 Frontend:<br/>authentication, limits"]
    FE --> AS["🧭 The assignment service:<br/>find an idle warm environment"]
    AS -->|"a warm one exists"| W1
    AS -->|"none — create one"| PL["📐 Placement:<br/>choose a host"]
    PL --> W1["🖥️ A worker host<br/>microVM environments"]
    W1 --> CC[("💾 The code cache<br/>host → zone → storage")]

    ASYNC["📨 Asynchronous invocations"] --> Q[["A durable queue"]]
    Q --> POLL["⚙️ Polling components"]
    SRC[["Customers' queues / streams"]] --> POLL
    POLL --> FE

    CP["🛠️ Control plane:<br/>functions, versions, configuration"] -.-> AS & PL
    W1 -->|"duration, logs, metrics"| METER["💳 Billing, observability"]
```

🗣️ "Key decisions:
- **the frontend** checks access and limits;
- **the assignment service** knows each function's idle warm environments and sends the invocation to one of them; if there are none — **placement** chooses a host and creates a new environment (a cold start);
- **worker hosts** run environments in **microVMs** with a code cache on disk;
- **asynchronous invocations and event sources** go through durable queues and polling components, which invoke functions along the same path;
- **the control plane** stores functions and versions; invocations don't depend on it in the moment;
- workers measure duration for **billing**."

---

## 7. Deep Dive 1: Invocation and Routing to Execution Environments

> 🎤 "A function invocation arrived. How do you find where to run it?"

### The concurrency model

| Model | How | Example |
|:------|:----|:--------|
| **One request per environment** | An environment handles one invocation at a time; concurrency = the number of environments | AWS Lambda |
| Several requests per instance | A container handles N requests concurrently | Google Cloud Run |

📘 The "one request per environment" model is simpler for isolation and accounting (an environment is busy for exactly the invocation's duration), but needs more environments at high concurrency.

### The assignment service

```
State for the resize-image function (version 7):
  environment e1 on host h12 — idle
  environment e2 on host h40 — busy until its invocation ends
  environment e3 on host h12 — idle

An invocation → take idle e1 (a lease for the invocation's duration) → send the request to h12 → e1 is busy
The invocation finished → e1 is idle again
None idle → ask placement for a new environment (a cold start)
```

| Decision | Why |
|:---------|:----|
| Environment state — in the assignment service's memory, **sharded by function** | Millions of decisions per second |
| A lease on the environment for the invocation's duration | An environment won't get two invocations at once; on failure — it's released when the lease expires |
| Prefer the "warmest", most recently used environment | The function's in-memory caches are hotter |
| Reclaiming idle environments after a few minutes | Returning memory |
| An assignment service shard fails | The new owner rebuilds state from the workers (they know their environments) |

---

## 8. Deep Dive 2: Isolation

> 🎤 "Thousands of customers' code runs on one host. How do you stop one from reading another's data?"

| Option | Isolation | Cold start | Memory overhead | Where |
|:-------|:----------|:-----------|:----------------|:------|
| Containers on a shared kernel | ⚠️ A kernel vulnerability = an escape | Fast | Small | Trusted code from one customer |
| gVisor | ✅ A user-space kernel | Fast | Small | A compromise |
| **MicroVMs (Firecracker)** ⭐ | ✅ A separate kernel, hardware virtualization | ~125 ms until the user process starts (per its creators) | ~5 MB per microVM | AWS Lambda, Fargate |
| V8 isolates / WASM | ✅ The engine's sandbox | Milliseconds or less | Very small | Edge functions (see [the CDN](../03-cdn-edge-compute/README.md#12-deep-dive-6-edge-functions)) |

📘 **Firecracker** was built by AWS specifically for serverless: a minimal virtual machine monitor without unnecessary devices, starting in a fraction of a second, with thousands of microVMs on one host. It provides VM-level isolation at a density close to containers.

### Defense in depth

| Layer | How |
|:------|:----|
| A microVM per environment | The main boundary |
| The VM monitor process in a sandbox (seccomp, cgroups, a jail) | A limit even after escaping the VM |
| Environments of one customer and of different customers | Always separate microVMs; optionally — hosts that don't mix customers with special requirements |
| Protection against side-channel attacks | Microcode updates, limiting how CPU cores are shared between customers |
| The network | Traffic isolation, no access to the platform's network |

> [!IMPORTANT]
> **Senior+ signal:** explain the **isolation versus cold start versus density** trade-off, and why microVMs like Firecracker became the standard for shared serverless platforms: VM-level isolation with startup and memory close to a container's.

---

## 9. Deep Dive 3: Cold Starts

> 🎤 "What does a cold start consist of, and how do you shorten it?"

### The components

```
1. Choose a host and allocate resources                  single-digit ms
2. Fetch the code or image (if not cached)               up to hundreds of ms – seconds
3. Start the microVM                                      ~100+ ms
4. Start the runtime (Python, the JVM)                    tens of ms – seconds (JVM)
5. Initialize the customer's code (imports, connections)  from ms to seconds — up to the customer
6. Run the invocation
```

### How to shorten it

| Stage | Solution |
|:------|:---------|
| Code | **A multi-tier cache**: the host's disk → the zone's cache → object storage; place the function on hosts that already have its code |
| Large images | **Lazy loading**: the image is split into blocks, and only the blocks actually read are fetched at startup (most of an image is never used); dedup of shared layers |
| The microVM | **A pool of pre-started "empty" microVMs** — only the code remains to be loaded |
| The runtime and the customer's code | **Snapshots**: an initialized environment (after steps 3–5) is saved, and a new start = restoring from the snapshot (AWS Lambda SnapStart's approach for Java) |
| Repeated invocations | Keep the environment warm for a few minutes after an invocation |
| Predictable traffic | **Provisioned concurrency** — a paid guarantee of warm environments |
| The customer's code | Recommendations: fewer dependencies, initialization outside the handler and lazily |

> [!WARNING]
> Snapshots have a trap: anything that was "unique" at initialization (random numbers, IDs, connections, the time) is **copied** into every restored environment. Such values must be refreshed after restoring — otherwise different environments get identical "random" tokens.

---

## 10. Deep Dive 4: Scaling and Placement

> 🎤 "The checkout function grew from 10 to 5,000 concurrent invocations within a minute. How does the platform handle it?"

### Scaling

| Decision | Why |
|:---------|:----|
| A new environment is created when none is idle | Scaling happens naturally, by invocation |
| **A growth rate limit** per function (so many new environments per second) | One function won't eat the whole region; cold starts don't cause a storm on the code cache |
| Idle environments are removed after minutes | **Scaling to zero** |
| Per-account quotas | Fairness |

### Placement

| Goal | Conflict |
|:-----|:---------|
| **Packing** — filling hosts densely | High utilization, fewer hosts |
| **Spreading** — a function's copies across different hosts and zones | A host failure doesn't kill every copy; fewer "noisy" coincidences |
| Code locality | Hosts that already cache the function's code start faster |

📘 Placement is a compromise among these goals: hosts with the code cached and free memory first, but no more than N copies of a function per host and spread across zones.

### Memory oversubscription

📘 A function with a 1 GB limit often uses 200 MB, and an idle environment even less. The platform can allocate more environments than there is physical memory, relying on usage statistics, and **reclaim** idle environments' memory (paging out, removing idle ones). This is the main economic lever of serverless — but it requires protection against everyone demanding their declared memory at once.

---

## 11. Deep Dive 5: Asynchronous Invocations and Event Sources

> 🎤 "A function is invoked asynchronously or from a queue. What if it fails?"

### Asynchronous invocations

```mermaid
sequenceDiagram
    participant C as Client
    participant FE as Frontend
    participant Q as Internal queue
    participant P as Poller
    participant F as Function
    participant D as DLQ / on-failure destination

    C->>FE: Invoke (Event)**English** | [Русский](README_RU.md)

# Tier 2 · 4G · 09. A Serverless / Edge Compute Platform

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** the invocation model (synchronous, asynchronous, event sources), routing to warm execution environments, isolation (containers, gVisor, Firecracker microVMs, isolates), cold starts and their components, the code cache and lazy loading, snapshots and warm pools, scaling by concurrency and to zero, placement on hosts, asynchronous invocations with retries and DLQs, polling queues and streams, limits and protecting dependencies, per-millisecond billing, versions and aliases, networking and reliability
> **Builds on:** [Tier 2 · 4G · 03 CDN Edge](../03-cdn-edge-compute/README.md#12-deep-dive-6-edge-functions) (edge functions and isolates), [Tier 2 · 4E · 04 Agents](../../4e-ai-ml-infra/04-agentic-system/README.md#10-deep-dive-4-sandboxed-code-execution) (sandboxes), [Tier 2 · 4F · 06 Autoscaling](../../4f-data-processing/06-autoscaling/README.md#14-deep-dive-8-the-platforms-architecture-and-observability) (scaling to zero), [Tier 2 · 4G · 08 Multi-tenant](../08-multi-tenant-saas/README.md#10-deep-dive-4-noisy-neighbors), [Tier 1 · 18 Message Queue](../../../tier-1/18-distributed-message-queue/README.md)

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
7. [Deep Dive 1: Invocation and Routing to Execution Environments](#7-deep-dive-1-invocation-and-routing-to-execution-environments)
8. [Deep Dive 2: Isolation](#8-deep-dive-2-isolation)
9. [Deep Dive 3: Cold Starts](#9-deep-dive-3-cold-starts)
10. [Deep Dive 4: Scaling and Placement](#10-deep-dive-4-scaling-and-placement)
11. [Deep Dive 5: Asynchronous Invocations and Event Sources](#11-deep-dive-5-asynchronous-invocations-and-event-sources)
12. [Deep Dive 6: Limits, Fairness and Protecting Dependencies](#12-deep-dive-6-limits-fairness-and-protecting-dependencies)
13. [Deep Dive 7: Billing and Observability](#13-deep-dive-7-billing-and-observability)
14. [Deep Dive 8: Versions, Networking, Reliability and the Edge](#14-deep-dive-8-versions-networking-reliability-and-the-edge)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

A serverless platform (like AWS Lambda, Google Cloud Run, Azure Functions) promises the customer: "Upload your code — we'll run it when a request arrives, scale it from zero to thousands of copies, and charge only for execution time." For the platform, this means: **millions of different customers' functions** on shared machines, **untrusted code** under strict isolation, starting a new copy within **milliseconds**, and near-full hardware utilization even though most functions sit idle most of the time.

In [the CDN](../03-cdn-edge-compute/README.md#12-deep-dive-6-edge-functions) we covered lightweight edge functions in isolates. Here it's a general platform: functions in any language, running for up to minutes, with access to the customer's network, asynchronous invocations and event sources.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Isolating untrusted code | MicroVMs, isolates, density |
| Startup latency | Cold starts, caching, snapshots |
| Resource scheduling | Placement, bin-packing, memory oversubscription |
| Scaling | From zero to thousands, bursts |
| Reliable delivery | Asynchronous invocations, retries, DLQs |
| Multi-tenancy | Quotas, fairness, protecting dependencies |
| Accounting | Per-millisecond billing |

> [!TIP]
> The key idea: "Serverless is **a scheduling problem**: keep enough warm environments that there are almost no cold starts, and few enough that you're not paying for idle memory. Everything else — isolation, the code cache, snapshots — is a way to make cold starts cheaper."

---

## 1. Problem Statement

> 🎤 "Design a serverless platform: customers upload functions (Node.js, Python, Java, Go, containers), and functions are invoked over HTTP, asynchronously, and from queues. A million functions, a peak of 10 million invocations per second, durations from milliseconds to 15 minutes, billing by execution time."

**Scenarios:**

```
An HTTP request → the resize-image function → a response in 80 ms (a warm environment)
A function hasn't been invoked for an hour → the first request: a cold start of ~200 ms for Python, seconds for Java without a snapshot
A sale: the checkout function goes from 10 to 5,000 concurrent copies within a minute
Messages in a queue → the function processes them in batches, failed ones go to a DLQ after retries
The customer pays: 2.3M invocations × 120 ms × 512 MB
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 27 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many functions and invocations? | ~1M functions, a peak of ~10M invocations/s | A huge fleet; most functions are rarely invoked |
| Duration? | ~100 ms on average, 15 minutes at most | Concurrency and timeouts |
| Languages? | Popular runtimes + container images | Different cold starts |
| Memory? | 128 MB – 10 GB per function | Packing onto hosts |
| The concurrency model? | One environment handles one request at a time (like Lambda) | The number of environments = concurrency |
| Isolation? | Different customers' code on the same machines | Strong isolation (microVMs) |
| Cold starts? | The target is hundreds of milliseconds for common runtimes | A cache, warm pools, snapshots |
| Event sources? | HTTP, asynchronous invocations, queues, streams | Polling components |

### Functional requirements

1. Uploading a function: code or an image, a runtime, memory, a timeout, variables.
2. Synchronous invocation (HTTP / API) and asynchronous invocation.
3. Event sources: queues, streams, schedules.
4. Automatic scaling from zero.
5. Versions, aliases, weighted routing between versions.
6. Concurrency limits per account and per function.
7. Logs, metrics, tracing.
8. Billing by execution time and memory.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Warm invocation overhead | Single-digit milliseconds | Unnoticeable to the customer |
| Cold start | Hundreds of ms (excluding the customer's code initialization) | User experience |
| Isolation | One customer's code can't reach another's | Security |
| Scaling | Thousands of new copies within seconds to minutes | Bursts |
| Utilization | High, despite idle functions | Economics |
| Availability | A host or zone failure goes unnoticed | The platform's promise |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Concurrency = rate × duration (Little's law):
  10M invocations/s × 0.1 s = 1M simultaneously running environments

Memory:   1M environments × 256 MB on average ≈ 256 TB of RAM
          a host with 512 GB of RAM → ~500 hosts just for running environments,
          plus warm idle environments, headroom, fault tolerance → thousands of hosts

Code:     a 50 MB function package; downloading it over 1 Gbps ≈ 0.4 s → unacceptable on a cold start
          → a code cache on hosts and in the zone

Functions: 1M functions, most invoked rarely → keeping them all warm is impossible
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A million simultaneous environments | Dense isolation with small overhead |
| Hundreds of TB of memory | Packing, oversubscription, quickly reclaiming idle environments |
| Downloading code takes hundreds of ms | A multi-tier cache, lazy loading |
| Most functions are cold | Cold starts must be cheap |

---

## 4. API

⏱️ 2 min

```http
POST /v1/functions
{ "name": "resize-image", "runtime": "python3.12", "code": "s3://…/resize.zip",
  "memory_mb": 512, "timeout_s": 30, "env": {...},
  "reserved_concurrency": 200, "provisioned_concurrency": 10 }

POST /v1/functions/resize-image:invoke        ← synchronous, the response in the body
X-Invocation-Type: RequestResponse

POST /v1/functions/send-email:invoke          ← asynchronous, 202 Accepted
X-Invocation-Type: Event

POST /v1/event-source-mappings
{ "function": "process-orders", "source": "queue://orders", "batch_size": 100 }

POST /v1/functions/checkout/aliases/live
{ "routing": { "v41": 0.9, "v42": 0.1 } }     ← a canary between versions
```

---

## 5. Data Model

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| Function metadata, versions, aliases | The control plane's replicated DB | Invocation configuration |
| Code and images | Object storage + caches in zones and on hosts | Fast startup |
| **Environment state** (function, host, idle / busy, when created) | In the assignment service's memory, sharded | Routing invocations |
| Asynchronous invocations | A durable queue | Don't lose events |
| Event source offsets | The polling components' store | Resuming after failures |
| Billing records | A stream → aggregation | Invoices |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    C["👤 Clients, HTTP"] --> FE["🚪 Frontend:<br/>authentication, limits"]
    FE --> AS["🧭 The assignment service:<br/>find an idle warm environment"]
    AS -->|"a warm one exists"| W1
    AS -->|"none — create one"| PL["📐 Placement:<br/>choose a host"]
    PL --> W1["🖥️ A worker host<br/>microVM environments"]
    W1 --> CC[("💾 The code cache<br/>host → zone → storage")]

    ASYNC["📨 Asynchronous invocations"] --> Q[["A durable queue"]]
    Q --> POLL["⚙️ Polling components"]
    SRC[["Customers' queues / streams"]] --> POLL
    POLL --> FE

    CP["🛠️ Control plane:<br/>functions, versions, configuration"] -.-> AS & PL
    W1 -->|"duration, logs, metrics"| METER["💳 Billing, observability"]
```

🗣️ "Key decisions:
- **the frontend** checks access and limits;
- **the assignment service** knows each function's idle warm environments and sends the invocation to one of them; if there are none — **placement** chooses a host and creates a new environment (a cold start);
- **worker hosts** run environments in **microVMs** with a code cache on disk;
- **asynchronous invocations and event sources** go through durable queues and polling components, which invoke functions along the same path;
- **the control plane** stores functions and versions; invocations don't depend on it in the moment;
- workers measure duration for **billing**."

---

## 7. Deep Dive 1: Invocation and Routing to Execution Environments

> 🎤 "A function invocation arrived. How do you find where to run it?"

### The concurrency model

| Model | How | Example |
|:------|:----|:--------|
| **One request per environment** | An environment handles one invocation at a time; concurrency = the number of environments | AWS Lambda |
| Several requests per instance | A container handles N requests concurrently | Google Cloud Run |

📘 The "one request per environment" model is simpler for isolation and accounting (an environment is busy for exactly the invocation's duration), but needs more environments at high concurrency.

### The assignment service

```
State for the resize-image function (version 7):
  environment e1 on host h12 — idle
  environment e2 on host h40 — busy until its invocation ends
  environment e3 on host h12 — idle

An invocation → take idle e1 (a lease for the invocation's duration) → send the request to h12 → e1 is busy
The invocation finished → e1 is idle again
None idle → ask placement for a new environment (a cold start)
```

| Decision | Why |
|:---------|:----|
| Environment state — in the assignment service's memory, **sharded by function** | Millions of decisions per second |
| A lease on the environment for the invocation's duration | An environment won't get two invocations at once; on failure — it's released when the lease expires |
| Prefer the "warmest", most recently used environment | The function's in-memory caches are hotter |
| Reclaiming idle environments after a few minutes | Returning memory |
| An assignment service shard fails | The new owner rebuilds state from the workers (they know their environments) |

---

## 8. Deep Dive 2: Isolation

> 🎤 "Thousands of customers' code runs on one host. How do you stop one from reading another's data?"

| Option | Isolation | Cold start | Memory overhead | Where |
|:-------|:----------|:-----------|:----------------|:------|
| Containers on a shared kernel | ⚠️ A kernel vulnerability = an escape | Fast | Small | Trusted code from one customer |
| gVisor | ✅ A user-space kernel | Fast | Small | A compromise |
| **MicroVMs (Firecracker)** ⭐ | ✅ A separate kernel, hardware virtualization | ~125 ms until the user process starts (per its creators) | ~5 MB per microVM | AWS Lambda, Fargate |
| V8 isolates / WASM | ✅ The engine's sandbox | Milliseconds or less | Very small | Edge functions (see [the CDN](../03-cdn-edge-compute/README.md#12-deep-dive-6-edge-functions)) |

📘 **Firecracker** was built by AWS specifically for serverless: a minimal virtual machine monitor without unnecessary devices, starting in a fraction of a second, with thousands of microVMs on one host. It provides VM-level isolation at a density close to containers.

### Defense in depth

| Layer | How |
|:------|:----|
| A microVM per environment | The main boundary |
| The VM monitor process in a sandbox (seccomp, cgroups, a jail) | A limit even after escaping the VM |
| Environments of one customer and of different customers | Always separate microVMs; optionally — hosts that don't mix customers with special requirements |
| Protection against side-channel attacks | Microcode updates, limiting how CPU cores are shared between customers |
| The network | Traffic isolation, no access to the platform's network |

> [!IMPORTANT]
> **Senior+ signal:** explain the **isolation versus cold start versus density** trade-off, and why microVMs like Firecracker became the standard for shared serverless platforms: VM-level isolation with startup and memory close to a container's.

---

## 9. Deep Dive 3: Cold Starts

> 🎤 "What does a cold start consist of, and how do you shorten it?"

### The components

```
1. Choose a host and allocate resources                  single-digit ms
2. Fetch the code or image (if not cached)               up to hundreds of ms – seconds
3. Start the microVM                                      ~100+ ms
4. Start the runtime (Python, the JVM)                    tens of ms – seconds (JVM)
5. Initialize the customer's code (imports, connections)  from ms to seconds — up to the customer
6. Run the invocation
```

### How to shorten it

| Stage | Solution |
|:------|:---------|
| Code | **A multi-tier cache**: the host's disk → the zone's cache → object storage; place the function on hosts that already have its code |
| Large images | **Lazy loading**: the image is split into blocks, and only the blocks actually read are fetched at startup (most of an image is never used); dedup of shared layers |
| The microVM | **A pool of pre-started "empty" microVMs** — only the code remains to be loaded |
| The runtime and the customer's code | **Snapshots**: an initialized environment (after steps 3–5) is saved, and a new start = restoring from the snapshot (AWS Lambda SnapStart's approach for Java) |
| Repeated invocations | Keep the environment warm for a few minutes after an invocation |
| Predictable traffic | **Provisioned concurrency** — a paid guarantee of warm environments |
| The customer's code | Recommendations: fewer dependencies, initialization outside the handler and lazily |

> [!WARNING]
> Snapshots have a trap: anything that was "unique" at initialization (random numbers, IDs, connections, the time) is **copied** into every restored environment. Such values must be refreshed after restoring — otherwise different environments get identical "random" tokens.

---

## 10. Deep Dive 4: Scaling and Placement

> 🎤 "The checkout function grew from 10 to 5,000 concurrent invocations within a minute. How does the platform handle it?"

### Scaling

| Decision | Why |
|:---------|:----|
| A new environment is created when none is idle | Scaling happens naturally, by invocation |
| **A growth rate limit** per function (so many new environments per second) | One function won't eat the whole region; cold starts don't cause a storm on the code cache |
| Idle environments are removed after minutes | **Scaling to zero** |
| Per-account quotas | Fairness |

### Placement

| Goal | Conflict |
|:-----|:---------|
| **Packing** — filling hosts densely | High utilization, fewer hosts |
| **Spreading** — a function's copies across different hosts and zones | A host failure doesn't kill every copy; fewer "noisy" coincidences |
| Code locality | Hosts that already cache the function's code start faster |

📘 Placement is a compromise among these goals: hosts with the code cached and free memory first, but no more than N copies of a function per host and spread across zones.

### Memory oversubscription

📘 A function with a 1 GB limit often uses 200 MB, and an idle environment even less. The platform can allocate more environments than there is physical memory, relying on usage statistics, and **reclaim** idle environments' memory (paging out, removing idle ones). This is the main economic lever of serverless — but it requires protection against everyone demanding their declared memory at once.

---

## 11. Deep Dive 5: Asynchronous Invocations and Event Sources

> 🎤 "A function is invoked asynchronously or from a queue. What if it fails?"

### Asynchronous invocations

```mermaid
sequenceDiagram
    participant C as Client
    participant FE as Frontend
    participant Q as Internal queue
    participant P as Poller
    participant F as Function
    participant D as DLQ / on-failure destination

    C->>FE: Invoke (Event)
    FE->>Q: Write the event
    FE-->>C: 202 Accepted
    P->>Q: Take the event
    P->>F: Invoke
    F-->>P: An error
    P->>P: Retry with a delay (up to 2 times)
    P->>D: After retries are exhausted
```

| Decision | Why |
|:---------|:----|
| The event is acknowledged after being written to a durable queue | Don't lose it |
| Retries with exponential backoff | Transient errors |
| A DLQ or an on-failure destination | Don't lose the event after retries |
| A maximum event age | Stale events aren't processed forever |
| **At-least-once** | The function must be **idempotent** (see [10-idempotency](../../../10-idempotency/README.md)) |

### Event sources (queues and streams)

| Decision | Why |
|:---------|:----|
| The platform's pollers read the customer's queue or stream | Functions shouldn't poll themselves |
| **Batches** (e.g. up to 100 messages) | Fewer invocations and lower cost |
| The number of pollers grows with the backlog | Scaling with load |
| For streams (Kafka, Kinesis): concurrency ≤ the number of partitions, ordering within a partition | Preserving order |
| The offset is committed **after** the batch is processed successfully | At-least-once |
| A "poison" message: splitting the batch in half to find the culprit; a DLQ | One bad item doesn't block a partition forever |

---

## 12. Deep Dive 6: Limits, Fairness and Protecting Dependencies

> 🎤 "A customer's function grew to 5,000 copies and took down their database. Whose problem is that, and what can the platform do?"

### Limits

| Limit | Why |
|:------|:----|
| Concurrency per account per region | Fairness between customers of a shared platform |
| **Reserved concurrency** per function | Guaranteed capacity for an important function **and** a ceiling — protecting dependencies |
| The growth rate | Smooth scaling |
| Timeout, memory, payload size | Resources |
| Exceeding them → a 429 rejection (sync) or a later retry (async) | Predictability |

### Protecting the customer's dependencies

```
The customer's database handles 500 connections
The function scaled to 5,000 copies, each opening a connection
→ the database refuses, the functions fail, retries increase the load ❌
```

| Solution | How |
|:---------|:----|
| **A concurrency ceiling** for the function | 200 copies — no more are created |
| **A connection proxy** to the database | Thousands of functions share a small connection pool |
| A queue between the events and the function | Smoothing the burst |

📘 It's the same problem as "scaling breaks a dependency" in [autoscaling](../../4f-data-processing/06-autoscaling/README.md): the easier it is to scale, the easier it is to overload whatever doesn't scale.

### Noisy neighbors on a host

| Mechanism | How |
|:----------|:----|
| CPU limits proportional to memory | Predictable performance |
| Network and disk limits per environment | Resource isolation |
| Spreading popular functions' copies across hosts | One function doesn't take over a host |

---

## 13. Deep Dive 7: Billing and Observability

### Billing

```
An invocation's cost = duration (rounded up to 1 ms) × memory (GB) × the price per GB-second + the price per request

Example: 2.3M invocations × 0.12 s × 0.5 GB = 138,000 GB-seconds
```

| Decision | Why |
|:---------|:----|
| **Measuring on the host** with a precise timer | Millisecond accuracy |
| Usage records → a stream → aggregation by account and function | Millions of records per second |
| Idempotent records | Resending doesn't double the bill |
| Cold starts: initialization may be billed separately | Fairness, and an incentive to initialize quickly |

### Observability

| Signal | How |
|:-------|:----|
| The function's logs | Streaming stdout/stderr into the customer's log store |
| Metrics | Invocations, errors, duration, concurrency, limit rejections, **the share of cold starts** |
| Tracing | The context is passed through invocations and events |
| For the platform | Host utilization, code cache hits, cold start time by runtime, placement errors |

---

## 14. Deep Dive 8: Versions, Networking, Reliability and the Edge

### Versions and aliases

| Decision | Why |
|:---------|:----|
| **Immutable versions** (code + configuration) | Reproducibility |
| An alias (`live`) points to a version | Callers don't change the address on deploy |
| **Weighted routing** between versions | A canary: 10% to the new version, rollback by changing the weights (see [deployment](../06-zero-downtime-deployment/README.md#9-deep-dive-3-canaries-and-automated-analysis)) |

### Accessing the customer's private network

📘 Functions often need to reach a database in the customer's private network. The naive approach — creating a network interface in the customer's network for each environment — produced cold starts of tens of seconds. The solution is **shared network interfaces** and translation on the platform's side: the interface is created once when the function is configured, and environments use it through an internal network layer.

### Reliability

| Decision | Why |
|:---------|:----|
| Hosts in several zones, with a function's copies spread out | A host or zone failure |
| **The data plane doesn't depend on the control plane** | Existing functions can still be invoked even if new ones can't be created |
| The assignment service rebuilds state from the workers | An assignment shard failure |
| Limiting the growth rate | Protection against a stampede of cold starts after a failure |

### The edge variant

📘 The same approach at the network edge (like edge functions in [the CDN](../03-cdn-edge-compute/README.md#12-deep-dive-6-edge-functions)): isolates instead of microVMs, hundreds of points of presence, strict CPU and memory limits, data via edge KV. The choice: regional serverless for heavy logic near the data, the edge for lightweight logic near the user.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Code is downloaded on every cold start | Hundreds of ms of latency | A multi-tier cache, lazy loading |
| A JVM function is cold | Seconds | Snapshots, provisioned concurrency |
| Identical "random" values after a snapshot | Vulnerabilities | Refreshing after restore |
| Containers on a shared kernel for others' code | Escaping isolation | MicroVMs |
| A function grows without bound | Overloading the region and the customer's dependencies | Growth limits, reserved concurrency |
| Thousands of connections to a database | The customer's database goes down | A ceiling, a connection proxy |
| An asynchronous event failed | Loss | A queue, retries, a DLQ |
| A poison message in a stream | A blocked partition | Batch splitting, a DLQ |
| A non-idempotent function | Double effects | Idempotency keys |
| Memory oversubscription | A shortage at peak | Statistics, removing idle environments, headroom |
| The control plane fails | Functions can't be changed | Invocations continue |

---

## 16. What Changes at 10x Scale

> 🎤 "100 million invocations per second?"

| Change | Why |
|:-------|:----|
| Cells with their own assignment services and hosts | Scale and blast radius |
| Predicting invocations and warming ahead of time | Fewer cold starts |
| Snapshots by default for every runtime | Cold starts closer to warm ones |
| Specialized hardware and denser microVMs | Cost |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Edge functions, isolates | [Tier 2 · 4G · 03](../03-cdn-edge-compute/README.md) | The edge variant |
| Sandboxes for untrusted code | [Tier 2 · 4E · 04](../../4e-ai-ml-infra/04-agentic-system/README.md) | MicroVMs |
| Scaling to zero, protecting dependencies | [Tier 2 · 4F · 06](../../4f-data-processing/06-autoscaling/README.md) | Scaling functions |
| Noisy neighbors | [Tier 2 · 4G · 08](../08-multi-tenant-saas/README.md) | Multi-tenant hosts |
| Queues, DLQs | [Tier 1 · 18](../../../tier-1/18-distributed-message-queue/README.md) | Asynchronous invocations |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **An execution environment** | An isolated instance of a function |
| **The assignment service** | Finds an idle warm environment for an invocation |
| **A cold and a warm start** | Creating a new environment versus reusing one |
| **Firecracker / a microVM** | A lightweight virtual machine for serverless |
| **Lazy image loading** | Fetching only the blocks that are used |
| **An environment snapshot** | Restoring an initialized environment |
| **Provisioned concurrency** | Guaranteed warm environments |
| **Reserved concurrency** | A guarantee and a ceiling for a function |
| **Memory oversubscription** | More environments than physical memory |
| **An event source mapping** | The platform polling a queue or stream |
| **A GB-second** | The billing unit |
| **An alias and weighted routing** | A canary between a function's versions |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does Lambda differ from Cloud Run (functions versus containers)?</b></summary>

Lambda: one environment — one request, short functions, deep integration with events. Cloud Run: a container handles many requests in parallel, closer to an ordinary web service that scales to zero. The former is simpler for accounting and isolation; the latter is more efficient for services with high concurrency and long I/O waits.
</details>

<details>
<summary><b>How do you support long-running tasks (hours)?</b></summary>

Functions are limited to minutes because the platform must move and reclaim resources. For long tasks — orchestrating steps (see [workflows](../../4f-data-processing/04-workflow-orchestration/README.md)): each step is a short function, with the state in a workflow engine; or a separate batch job service.
</details>

<details>
<summary><b>How does serverless affect the customer's costs?</b></summary>

For rare and uneven loads — cheaper (no paying for idle time). For constant high load — often more expensive than dedicated servers, because the price per GB-second is higher than that of a comparable machine. The break-even point depends on utilization.
</details>

<details>
<summary><b>How do functions keep state?</b></summary>

Environments are short-lived and can be removed at any time, so state lives in external stores (KV, databases, object storage). Local memory and disk can be used as a cache between invocations in the same warm environment, but must not be relied on.
</details>

<details>
<summary><b>How do you run GPU functions?</b></summary>

GPUs are expensive and slow to initialize (loading models), so a cold start takes seconds to minutes; warm pools, GPU memory snapshots and sharing GPUs among several functions help (see [the inference service](../../4e-ai-ml-infra/09-ml-inference-service/README.md)).
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Containers on a shared kernel for different customers' code | The risk of escaping isolation | MicroVMs |
| Downloading code on every cold start | Slow | A multi-tier cache, lazy loading |
| Keeping every function warm | An enormous memory cost | Warm recently invoked ones + snapshots + paid guarantees |
| Snapshots without refreshing unique values | Identical tokens across environments | Refreshing after restore |
| Unlimited function growth | Overloading the region and the customer's databases | Growth limits and reserved concurrency |
| Asynchronous events without a DLQ | Lost events | Retries and a DLQ |
| Non-idempotent functions | Double effects | Idempotency keys |
| A network interface per environment | Cold starts of tens of seconds | Shared interfaces |
| Invocations depend on the control plane | A control plane failure = every invocation fails | An independent data plane |
| Keeping state in the environment's memory | Lost when the environment is removed | External stores |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Serverless is a scheduling problem: concurrency = rate × duration (10M/s × 0.1 s = 1M environments, ~256 TB of memory). The frontend (authentication, limits) → the assignment service, sharded by function, holds environment state and hands the invocation to an idle warm environment with a lease; if there's none — placement chooses a host (the code cache, free memory, spread across hosts and zones) and creates an environment. Isolation — Firecracker microVMs (~125 ms, ~5 MB overhead) with defense in depth; isolates at the edge. Cold starts: a host → zone → storage code cache, lazy image loading, a pool of empty microVMs, snapshots of initialized environments (refreshing unique values), environments kept warm for minutes, paid provisioned concurrency. Scaling by invocation with a growth rate limit, and to zero; memory oversubscription. Asynchronous invocations — a durable queue, retries, a DLQ, idempotency; event sources — polling in batches, concurrency per partition, committing offsets after success, and splitting batches to isolate poison messages. Per-account limits and reserved concurrency as a ceiling to protect the customer's databases; connection proxies. Billing per millisecond × memory on the host; immutable versions and aliases with canaries; shared network interfaces for private networks; the data plane is independent of the control plane.

### Self-check

- [ ] I can compute concurrency and memory via Little's law
- [ ] I can describe routing an invocation to a warm environment
- [ ] I can compare isolation models and explain the choice of microVMs
- [ ] I can break a cold start into stages and shorten each
- [ ] I can explain the snapshot trap
- [ ] I can design placement and memory oversubscription
- [ ] I can design asynchronous invocations with retries and a DLQ
- [ ] I can describe processing queues and streams
- [ ] I can protect the customer's dependencies from a function's scaling
- [ ] I can describe billing, versions and the platform's reliability

### Further reading

- Agache et al., *Firecracker: Lightweight Virtualization for Serverless Applications* (NSDI 2020)
- Brooker et al., *On-demand Container Loading in AWS Lambda* (USENIX ATC 2023)
- AWS: *Security Overview of AWS Lambda* (a whitepaper); documentation on SnapStart and provisioned concurrency
- Shahrad et al., *Serverless in the Wild: Characterizing and Optimizing the Serverless Workload at a Large Cloud Provider* (USENIX ATC 2020)
- The [Tier 2 · 4G · 03 CDN Edge](../03-cdn-edge-compute/README.md) walkthrough
    FE->>Q: Write the event
    FE-->>C: 202 Accepted
    P->>Q: Take the event
    P->>F: Invoke
    F-->>P: An error
    P->>P: Retry with a delay (up to 2 times)
    P->>D: After retries are exhausted
```

| Decision | Why |
|:---------|:----|
| The event is acknowledged after being written to a durable queue | Don't lose it |
| Retries with exponential backoff | Transient errors |
| A DLQ or an on-failure destination | Don't lose the event after retries |
| A maximum event age | Stale events aren't processed forever |
| **At-least-once** | The function must be **idempotent** (see [10-idempotency](../../../10-idempotency/README.md)) |

### Event sources (queues and streams)

| Decision | Why |
|:---------|:----|
| The platform's pollers read the customer's queue or stream | Functions shouldn't poll themselves |
| **Batches** (e.g. up to 100 messages) | Fewer invocations and lower cost |
| The number of pollers grows with the backlog | Scaling with load |
| For streams (Kafka, Kinesis): concurrency ≤ the number of partitions, ordering within a partition | Preserving order |
| The offset is committed **after** the batch is processed successfully | At-least-once |
| A "poison" message: splitting the batch in half to find the culprit; a DLQ | One bad item doesn't block a partition forever |

---

## 12. Deep Dive 6: Limits, Fairness and Protecting Dependencies

> 🎤 "A customer's function grew to 5,000 copies and took down their database. Whose problem is that, and what can the platform do?"

### Limits

| Limit | Why |
|:------|:----|
| Concurrency per account per region | Fairness between customers of a shared platform |
| **Reserved concurrency** per function | Guaranteed capacity for an important function **and** a ceiling — protecting dependencies |
| The growth rate | Smooth scaling |
| Timeout, memory, payload size | Resources |
| Exceeding them → a 429 rejection (sync) or a later retry (async) | Predictability |

### Protecting the customer's dependencies

```
The customer's database handles 500 connections
The function scaled to 5,000 copies, each opening a connection
→ the database refuses, the functions fail, retries increase the load ❌
```

| Solution | How |
|:---------|:----|
| **A concurrency ceiling** for the function | 200 copies — no more are created |
| **A connection proxy** to the database | Thousands of functions share a small connection pool |
| A queue between the events and the function | Smoothing the burst |

📘 It's the same problem as "scaling breaks a dependency" in [autoscaling](../../4f-data-processing/06-autoscaling/README.md): the easier it is to scale, the easier it is to overload whatever doesn't scale.

### Noisy neighbors on a host

| Mechanism | How |
|:----------|:----|
| CPU limits proportional to memory | Predictable performance |
| Network and disk limits per environment | Resource isolation |
| Spreading popular functions' copies across hosts | One function doesn't take over a host |

---

## 13. Deep Dive 7: Billing and Observability

### Billing

```
An invocation's cost = duration (rounded up to 1 ms) × memory (GB) × the price per GB-second + the price per request

Example: 2.3M invocations × 0.12 s × 0.5 GB = 138,000 GB-seconds
```

| Decision | Why |
|:---------|:----|
| **Measuring on the host** with a precise timer | Millisecond accuracy |
| Usage records → a stream → aggregation by account and function | Millions of records per second |
| Idempotent records | Resending doesn't double the bill |
| Cold starts: initialization may be billed separately | Fairness, and an incentive to initialize quickly |

### Observability

| Signal | How |
|:-------|:----|
| The function's logs | Streaming stdout/stderr into the customer's log store |
| Metrics | Invocations, errors, duration, concurrency, limit rejections, **the share of cold starts** |
| Tracing | The context is passed through invocations and events |
| For the platform | Host utilization, code cache hits, cold start time by runtime, placement errors |

---

## 14. Deep Dive 8: Versions, Networking, Reliability and the Edge

### Versions and aliases

| Decision | Why |
|:---------|:----|
| **Immutable versions** (code + configuration) | Reproducibility |
| An alias (`live`) points to a version | Callers don't change the address on deploy |
| **Weighted routing** between versions | A canary: 10% to the new version, rollback by changing the weights (see [deployment](../06-zero-downtime-deployment/README.md#9-deep-dive-3-canaries-and-automated-analysis)) |

### Accessing the customer's private network

📘 Functions often need to reach a database in the customer's private network. The naive approach — creating a network interface in the customer's network for each environment — produced cold starts of tens of seconds. The solution is **shared network interfaces** and translation on the platform's side: the interface is created once when the function is configured, and environments use it through an internal network layer.

### Reliability

| Decision | Why |
|:---------|:----|
| Hosts in several zones, with a function's copies spread out | A host or zone failure |
| **The data plane doesn't depend on the control plane** | Existing functions can still be invoked even if new ones can't be created |
| The assignment service rebuilds state from the workers | An assignment shard failure |
| Limiting the growth rate | Protection against a stampede of cold starts after a failure |

### The edge variant

📘 The same approach at the network edge (like edge functions in [the CDN](../03-cdn-edge-compute/README.md#12-deep-dive-6-edge-functions)): isolates instead of microVMs, hundreds of points of presence, strict CPU and memory limits, data via edge KV. The choice: regional serverless for heavy logic near the data, the edge for lightweight logic near the user.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Code is downloaded on every cold start | Hundreds of ms of latency | A multi-tier cache, lazy loading |
| A JVM function is cold | Seconds | Snapshots, provisioned concurrency |
| Identical "random" values after a snapshot | Vulnerabilities | Refreshing after restore |
| Containers on a shared kernel for others' code | Escaping isolation | MicroVMs |
| A function grows without bound | Overloading the region and the customer's dependencies | Growth limits, reserved concurrency |
| Thousands of connections to a database | The customer's database goes down | A ceiling, a connection proxy |
| An asynchronous event failed | Loss | A queue, retries, a DLQ |
| A poison message in a stream | A blocked partition | Batch splitting, a DLQ |
| A non-idempotent function | Double effects | Idempotency keys |
| Memory oversubscription | A shortage at peak | Statistics, removing idle environments, headroom |
| The control plane fails | Functions can't be changed | Invocations continue |

---

## 16. What Changes at 10x Scale

> 🎤 "100 million invocations per second?"

| Change | Why |
|:-------|:----|
| Cells with their own assignment services and hosts | Scale and blast radius |
| Predicting invocations and warming ahead of time | Fewer cold starts |
| Snapshots by default for every runtime | Cold starts closer to warm ones |
| Specialized hardware and denser microVMs | Cost |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Edge functions, isolates | [Tier 2 · 4G · 03](../03-cdn-edge-compute/README.md) | The edge variant |
| Sandboxes for untrusted code | [Tier 2 · 4E · 04](../../4e-ai-ml-infra/04-agentic-system/README.md) | MicroVMs |
| Scaling to zero, protecting dependencies | [Tier 2 · 4F · 06](../../4f-data-processing/06-autoscaling/README.md) | Scaling functions |
| Noisy neighbors | [Tier 2 · 4G · 08](../08-multi-tenant-saas/README.md) | Multi-tenant hosts |
| Queues, DLQs | [Tier 1 · 18](../../../tier-1/18-distributed-message-queue/README.md) | Asynchronous invocations |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **An execution environment** | An isolated instance of a function |
| **The assignment service** | Finds an idle warm environment for an invocation |
| **A cold and a warm start** | Creating a new environment versus reusing one |
| **Firecracker / a microVM** | A lightweight virtual machine for serverless |
| **Lazy image loading** | Fetching only the blocks that are used |
| **An environment snapshot** | Restoring an initialized environment |
| **Provisioned concurrency** | Guaranteed warm environments |
| **Reserved concurrency** | A guarantee and a ceiling for a function |
| **Memory oversubscription** | More environments than physical memory |
| **An event source mapping** | The platform polling a queue or stream |
| **A GB-second** | The billing unit |
| **An alias and weighted routing** | A canary between a function's versions |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does Lambda differ from Cloud Run (functions versus containers)?</b></summary>

Lambda: one environment — one request, short functions, deep integration with events. Cloud Run: a container handles many requests in parallel, closer to an ordinary web service that scales to zero. The former is simpler for accounting and isolation; the latter is more efficient for services with high concurrency and long I/O waits.
</details>

<details>
<summary><b>How do you support long-running tasks (hours)?</b></summary>

Functions are limited to minutes because the platform must move and reclaim resources. For long tasks — orchestrating steps (see [workflows](../../4f-data-processing/04-workflow-orchestration/README.md)): each step is a short function, with the state in a workflow engine; or a separate batch job service.
</details>

<details>
<summary><b>How does serverless affect the customer's costs?</b></summary>

For rare and uneven loads — cheaper (no paying for idle time). For constant high load — often more expensive than dedicated servers, because the price per GB-second is higher than that of a comparable machine. The break-even point depends on utilization.
</details>

<details>
<summary><b>How do functions keep state?</b></summary>

Environments are short-lived and can be removed at any time, so state lives in external stores (KV, databases, object storage). Local memory and disk can be used as a cache between invocations in the same warm environment, but must not be relied on.
</details>

<details>
<summary><b>How do you run GPU functions?</b></summary>

GPUs are expensive and slow to initialize (loading models), so a cold start takes seconds to minutes; warm pools, GPU memory snapshots and sharing GPUs among several functions help (see [the inference service](../../4e-ai-ml-infra/09-ml-inference-service/README.md)).
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Containers on a shared kernel for different customers' code | The risk of escaping isolation | MicroVMs |
| Downloading code on every cold start | Slow | A multi-tier cache, lazy loading |
| Keeping every function warm | An enormous memory cost | Warm recently invoked ones + snapshots + paid guarantees |
| Snapshots without refreshing unique values | Identical tokens across environments | Refreshing after restore |
| Unlimited function growth | Overloading the region and the customer's databases | Growth limits and reserved concurrency |
| Asynchronous events without a DLQ | Lost events | Retries and a DLQ |
| Non-idempotent functions | Double effects | Idempotency keys |
| A network interface per environment | Cold starts of tens of seconds | Shared interfaces |
| Invocations depend on the control plane | A control plane failure = every invocation fails | An independent data plane |
| Keeping state in the environment's memory | Lost when the environment is removed | External stores |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Serverless is a scheduling problem: concurrency = rate × duration (10M/s × 0.1 s = 1M environments, ~256 TB of memory). The frontend (authentication, limits) → the assignment service, sharded by function, holds environment state and hands the invocation to an idle warm environment with a lease; if there's none — placement chooses a host (the code cache, free memory, spread across hosts and zones) and creates an environment. Isolation — Firecracker microVMs (~125 ms, ~5 MB overhead) with defense in depth; isolates at the edge. Cold starts: a host → zone → storage code cache, lazy image loading, a pool of empty microVMs, snapshots of initialized environments (refreshing unique values), environments kept warm for minutes, paid provisioned concurrency. Scaling by invocation with a growth rate limit, and to zero; memory oversubscription. Asynchronous invocations — a durable queue, retries, a DLQ, idempotency; event sources — polling in batches, concurrency per partition, committing offsets after success, and splitting batches to isolate poison messages. Per-account limits and reserved concurrency as a ceiling to protect the customer's databases; connection proxies. Billing per millisecond × memory on the host; immutable versions and aliases with canaries; shared network interfaces for private networks; the data plane is independent of the control plane.

### Self-check

- [ ] I can compute concurrency and memory via Little's law
- [ ] I can describe routing an invocation to a warm environment
- [ ] I can compare isolation models and explain the choice of microVMs
- [ ] I can break a cold start into stages and shorten each
- [ ] I can explain the snapshot trap
- [ ] I can design placement and memory oversubscription
- [ ] I can design asynchronous invocations with retries and a DLQ
- [ ] I can describe processing queues and streams
- [ ] I can protect the customer's dependencies from a function's scaling
- [ ] I can describe billing, versions and the platform's reliability

### Further reading

- Agache et al., *Firecracker: Lightweight Virtualization for Serverless Applications* (NSDI 2020)
- Brooker et al., *On-demand Container Loading in AWS Lambda* (USENIX ATC 2023)
- AWS: *Security Overview of AWS Lambda* (a whitepaper); documentation on SnapStart and provisioned concurrency
- Shahrad et al., *Serverless in the Wild: Characterizing and Optimizing the Serverless Workload at a Large Cloud Provider* (USENIX ATC 2020)
- The [Tier 2 · 4G · 03 CDN Edge](../03-cdn-edge-compute/README.md) walkthrough
