**English** | [Русский](README.ru.md)

# Tier 2 · 4H · 03. A Distributed Tracing System

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4 h
> **Key aspects:** the trace and span model, instrumentation (automatic and manual, OpenTelemetry), context propagation (W3C traceparent, asynchronous code, queues, span links, baggage), sampling (head-based, tail-based, adaptive), a two-tier collection pipeline routing by trace_id, storing and searching traces, assembling a trace (late spans, clock skew), metrics from spans before sampling, the dependency graph, linking with metrics and logs, overhead and security
> **Builds on:** [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md#6-distributed-traces), [Tier 2 · 4H · 01 Metrics](../01_Design%20a%20Metrics%20and%20Alerting%20System/README.md#10-deep-dive-4-what-to-alert-on--slos-and-burn-rate), [Tier 2 · 4H · 02 Logs](../02_Design%20a%20Log%20Aggregation%20Pipeline/README.md#8-deep-dive-2-log-structure-and-processing), [Tier 2 · 4C · 04 Wide-column](../../C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md), [Tier 2 · 4G · 01 API Gateway](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/01_Design%20an%20API%20Gateway/README.md#14-deep-dive-8-gateway-reliability-security-and-observability)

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
7. [Deep Dive 1: Spans and Instrumentation](#7-deep-dive-1-spans-and-instrumentation)
8. [Deep Dive 2: Context Propagation](#8-deep-dive-2-context-propagation)
9. [Deep Dive 3: Sampling](#9-deep-dive-3-sampling)
10. [Deep Dive 4: The Collection Pipeline](#10-deep-dive-4-the-collection-pipeline)
11. [Deep Dive 5: Storage and Search](#11-deep-dive-5-storage-and-search)
12. [Deep Dive 6: Assembling and Analyzing Traces](#12-deep-dive-6-assembling-and-analyzing-traces)
13. [Deep Dive 7: Linking with Metrics and Logs](#13-deep-dive-7-linking-with-metrics-and-logs)
14. [Deep Dive 8: Overhead, Security and Operations](#14-deep-dive-8-overhead-security-and-operations)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In a microservice architecture, one user request passes through dozens of services. Metrics will show that "checkout got slow", logs that "payments had timeouts", but only **a trace** shows the whole path of a single request: which services it called, in what order, where it spent its time, and where it broke.

The main difficulties: tracing must **not disturb** services (overhead), must **connect** spans from dozens of processes into one picture (context propagation), and at the same time must **not cost** petabytes a day (sampling). The last one is the most interesting: how do you decide which traces to keep, when what's interesting (errors, slow requests) only becomes known at the end?

| What's tested | Where it shows up |
|:--------------|:------------------|
| The data model | Traces, spans, links |
| End-to-end context propagation | HTTP, gRPC, queues, asynchronous code |
| Sampling trade-offs | Head and tail sampling |
| Distributed aggregation | Gathering a trace's spans on one node |
| Storage | Search by trace_id and by attributes |
| Correlating signals | Exemplars, trace_id in logs |

> [!TIP]
> A good opening: "Keeping 100% of traces is impossible (I'll estimate it), so the central question is **sampling**. And so that sampling doesn't distort the picture, request metrics are computed **from every span before sampling**."

---

## 1. Problem Statement

> 🎤 "Design a distributed tracing system for a company: 5,000 services, 10 million requests per second at the edge, with each request touching 20 services on average. Engineers must be able to find the causes of slow and failed requests."

**Scenarios:**

```
A user complained about a slow checkout → using the trace_id from the response header — the full trace within seconds
Find traces: the checkout service, the POST /orders operation, duration > 2 s, in the last hour
An error in one of the 20 services → the trace with that error is definitely kept, even at 1% sampling
From a p99 latency graph → an example trace that produced that p99
From a trace → the logs of exactly that request across every service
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
| Load? | 10M requests/s, ~20 spans per request | 200M spans/s without sampling |
| What must be kept? | Every error and slow request; enough ordinary ones for statistics | Tail sampling |
| Languages and protocols? | Java, Go, Python, Node; HTTP, gRPC, Kafka | Instrumentation and propagation everywhere |
| Retention? | 7–14 days | Storage volume |
| Search? | By trace_id — instant; by service, operation, duration, status, attributes | Indexes |
| Overhead? | No more than 1–2% of services' CPU | A lightweight SDK, asynchronous export |
| Linking with metrics and logs? | Mandatory | Exemplars, trace_id in logs |

### Functional requirements

1. Instrumenting services (automatic for frameworks, manual for business logic).
2. Propagating the trace context across every protocol.
3. Collecting, sampling and storing spans.
4. Getting a trace by trace_id; searching traces by criteria.
5. Visualization (a waterfall diagram), a service dependency graph.
6. Per-service and per-operation metrics from spans.
7. Jumping between traces, metrics and logs.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Overhead | ≤ 1–2% CPU, no impact on latency | Tracing mustn't do harm |
| Best-effort | A tracing failure doesn't break services | An auxiliary system |
| Completeness of the interesting | Error and slow traces are almost always kept | That's why the system is built |
| Latency | A trace is available within ~1 minute | Investigating an ongoing outage |
| Cost | Manageable | A huge raw volume |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Without sampling:
  10M requests/s × 20 spans = 200M spans/s
  × ~500 B per span = 100 GB/s ≈ 8.6 PB per day ❌

1% head sampling:
  2M spans/s ≈ 1 GB/s ≈ 86 TB per day — manageable, but errors are lost 99% of the time

Tail sampling: keep every error (~0.5% of traces) + slow ones (~1%) + 0.1% of ordinary ones
  ≈ 1.6% of traces, but nearly everything interesting
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Keeping 100% is impossible | Sampling is mandatory |
| Errors mustn't be lost | Deciding after the trace completes (tail) |
| Tail needs to see every span of a trace | Routing spans by trace_id |
| Metrics must be accurate | Computed from 100% of spans before sampling |

---

## 4. API

⏱️ 2 min

### Propagating the context

```
An HTTP / gRPC header (W3C Trace Context):
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                │
             │  trace_id (16 bytes)              the parent span_id flags (01 = sampled)
             version

tracestate: vendor=…            ← extra data for tracing systems
baggage: tenant_id=t_8812       ← user-defined context (mind the size)
```

### The SDK

```python
with tracer.start_as_current_span("charge_payment", attributes={"order.id": "A1042"}) as span:
    try:
        result = payment_client.charge(order)       # the gRPC client creates a child span and propagates the context itself
        span.set_attribute("payment.provider", result.provider)
    except Timeout as e:
        span.record_exception(e)
        span.set_status(Status(StatusCode.ERROR))
        raise
```

### Queries

```http
GET /v1/traces/4bf92f3577b34da6a3ce929d0e0e4736
GET /v1/traces?service=checkout&operation=POST%20/orders&min_duration=2s&status=error&since=1h
```

---

## 5. Data Model

⏱️ 2 min

```
Span:
  trace_id, span_id, parent_span_id
  service, operation (name), kind (server / client / producer / consumer / internal)
  start_time, duration
  status (ok / error), attributes (key-value), events (timestamped), links (to other spans)

Trace = a tree (or a DAG with links) of spans sharing one trace_id
```

| Decision | Why |
|:---------|:----|
| trace_id — 16 random bytes | Uniqueness without coordination |
| parent_span_id | Building the tree |
| **Links** | Connecting to other traces (batch processing of messages from different traces) |
| Semantic conventions for attributes (`http.method`, `db.system`) | Uniform search across every service |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    S["🧩 Services + the SDK<br/>OpenTelemetry"] -->|"spans in batches,<br/>asynchronously"| A["📥 A node agent<br/>/ a sidecar"]
    A --> L1["⚖️ Collector tier 1:<br/>routing by trace_id"]
    L1 --> L2["🧠 Collector tier 2:<br/>buffering the trace,<br/>tail sampling"]
    A -->|"100% of spans"| SM["📈 Metrics from spans<br/>(RED, the dependency graph)"]
    L2 -->|"kept traces"| K[["📨 Kafka"]]
    K --> ST[("🗄️ The trace store<br/>by trace_id")]
    K --> IX[("🔎 The search index<br/>service, operation,<br/>duration, status")]
    Q["🖥️ Queries and UI"] --> ST & IX
    SM --> MET["The metrics system<br/>(+ exemplars)"]
```

🗣️ "Key decisions:
- **the SDK** creates spans, propagates the context, and exports in batches asynchronously;
- **the node agent** receives spans and computes **metrics from 100% of spans** before sampling;
- **the first collector tier** routes spans by a hash of the trace_id, so that **every span of a trace** reaches one second-tier collector;
- **the second tier** holds the trace in a buffer until it completes, and decides: keep it (an error, slow, a random share) or drop it;
- kept traces go into **a store keyed by trace_id** and into **an index for search**."

---

## 7. Deep Dive 1: Spans and Instrumentation

> 🎤 "What does a trace look like, and where do spans come from?"

### The waterfall

```
trace 4bf92f…                                     0 ms        500 ms      1,000 ms    1,500 ms
gateway         POST /orders                       ████████████████████████████████████  1,480 ms
  checkout      CreateOrder                          ██████████████████████████████████  1,440 ms
    inventory   Reserve                              ███                                    95 ms
    pricing     Quote                                   ██                                  60 ms
    payments    Charge                                    ████████████████████████████  1,210 ms  ❌
      provider  HTTP POST /charge (external)               ███████████████████████████  1,180 ms  timeout
    orders-db   INSERT                                                                  (never reached)
```

📘 One picture shows it: the time went into calling the external payment provider, which ended in a timeout. Metrics and logs separately would give only parts of this story.

### Instrumentation

| Method | What it covers | Pros | Cons |
|:-------|:---------------|:-----|:-----|
| **Automatic** (agents, libraries for frameworks) | HTTP servers and clients, gRPC, database drivers, queue clients | No code changes, coverage right away | Business logic isn't visible |
| **Manual** | Important business logic steps, attributes (order_id, tenant) | Meaningful spans | Work for the teams |

| Decision | Why |
|:---------|:----|
| **OpenTelemetry** as the standard SDK and protocol (OTLP) | No vendor lock-in; shared conventions |
| Semantic attribute conventions | Search works the same across every service |
| Not creating a span for every tiny function | Overhead and noise |

---

## 8. Deep Dive 2: Context Propagation

> 🎤 "How does a span in payments know it's part of the same trace as a span in the gateway?"

### Between processes

```
the gateway creates trace_id = 4bf92f…, span_id = a1
  → calls checkout with the header traceparent: 00-4bf92f…-a1-01
checkout creates span b2 with parent = a1
  → calls payments with traceparent: 00-4bf92f…-b2-01
payments creates span c3 with parent = b2
```

### Within a process

| Situation | Problem | Solution |
|:----------|:--------|:---------|
| Synchronous code | — | The context lives in thread-local storage / a context object |
| **Asynchronous code**, thread pools, coroutines | The context is "lost" when switching threads | Libraries that carry the context into tasks and callbacks |
| Manually starting a goroutine / task | A new span with no parent | Passing the context explicitly |

### Across queues

| Situation | Solution |
|:----------|:---------|
| Producer → message → consumer | The context in **the message headers**; the consumer's span is a child (or linked) |
| A consumer processes a batch of 100 messages from different traces | A span for the batch with **links** to the 100 source contexts — a tree node can't have 100 parents |
| The queue delay is minutes | Connecting via a link rather than as a parent: otherwise the trace "lasts" for hours |

### Breaks and trust boundaries

| Problem | Solution |
|:--------|:---------|
| One uninstrumented service "breaks" the chain | Automatic instrumentation by default, a "share of broken traces" metric |
| An external client sends its own traceparent | At the edge (the gateway), decide: start a new trace (keeping the external id as an attribute) — outsiders mustn't control sampling |
| **Baggage** grows | A size limit; no sensitive data (baggage goes into every call, including external ones) |

> [!WARNING]
> The most frequent cause of "incomplete traces" is losing the context in asynchronous code and queues. A 20-service trace falls apart into 5 unconnected pieces, and the value of tracing drops sharply.

---

## 9. Deep Dive 3: Sampling

> 🎤 "You can't keep everything. How do you choose which traces to keep?"

### Head-based

📘 The decision is made **at the start** of the trace (at the gateway): e.g. 1% at random. The `sampled` flag travels in the traceparent, and every service follows the decision.

| Pros | Cons |
|:-----|:-----|
| Cheap: spans that won't be kept aren't even exported | **The decision is made before the outcome is known**: 99% of errors are lost |
| Complete traces (every service agrees) | Rare endpoints hardly ever make it into the sample |

### Tail-based

📘 The decision is made **after the trace completes**: a collector gathers all of its spans and looks at whether there was an error, the duration, which services and operations took part.

```
Tail sampling rules:
  a span with status ERROR exists           → keep
  the root span's duration > 2 s            → keep
  the operation is rare (< 1 trace a minute) → keep
  otherwise                                  → keep with a probability of 0.1%
```

| Pros | Cons |
|:-----|:-----|
| **Every interesting** trace is kept | Every span of a trace must reach **one collector** |
| Flexible rules | An in-memory buffer during the wait (e.g. 30 s after the last span) |
| | Every span is exported from the services — network and CPU |

### How much memory tail sampling needs

```
If head sampling at 10% comes first (20M spans/s), followed by tail sampling at the collectors:
  20M spans/s × a 30 s wait × 500 B ≈ 300 GB of buffer across the whole collector cluster
Without head sampling — 10× more: 3 TB of memory → hence a hybrid is common
```

### Hybrids and adaptivity

| Technique | How |
|:----------|:----|
| **Head + tail** | Head sampling reduces the stream (e.g. 10%), and tail sampling picks the interesting ones from it; errors often still make it, since the SDK can mark them as "always keep" |
| **Adaptive** sampling | The rate per service and operation adjusts so that each operation gets a minimum number of traces per minute |
| Always keep flagged ones | A debug flag for specific requests (e.g. via a header from an engineer) |

> [!IMPORTANT]
> **Senior+ signal:** explain why head sampling loses errors, propose **tail sampling with routing by trace_id**, compute its memory cost — and then a hybrid. And separately: **metrics are computed from 100% of spans before sampling**, otherwise p99 and the error rate will be distorted.

---

## 10. Deep Dive 4: The Collection Pipeline

> 🎤 "How do you guarantee every span of a trace ends up on one collector?"

```mermaid
flowchart LR
    A1["Node 1's agent"] --> L1A["Tier 1"]
    A2["Node 2's agent"] --> L1B["Tier 1"]
    L1A & L1B -->|"hash(trace_id) → collector"| L2X["Tier 2: X<br/>(trace_id 0–33%)"]
    L1A & L1B --> L2Y["Tier 2: Y<br/>(34–66%)"]
    L1A & L1B --> L2Z["Tier 2: Z<br/>(67–100%)"]
```

| Decision | Why |
|:---------|:----|
| **The first tier** is stateless: it receives spans and sends them to a second-tier collector by **a consistent hash of the trace_id** | A trace's spans from different machines converge in one place |
| **The second tier** holds a buffer of traces and applies the rules | Tail sampling |
| Consistent hashing | Adding a collector moves only part of the traces |
| The SDK: asynchronous export, a bounded buffer, **dropping on overflow** | Tracing never blocks a request |
| Kafka after sampling | Smoothing bursts of writes to storage |
| A node agent | Fewer connections from each process, local metric aggregation |

📘 Tracing is **best-effort**: under overload it's better to lose some spans (and mark the trace as incomplete) than to slow down services.

---

## 11. Deep Dive 5: Storage and Search

> 🎤 "How do you store traces and find them quickly?"

### Two kinds of queries

| Query | How to serve it |
|:------|:----------------|
| **By trace_id** (the most frequent: from a log, from a response header, from an exemplar) | A key-value store, or blocks in object storage grouped by trace_id |
| **Search** by service, operation, duration, status, attributes | An index over a limited set of fields, or a columnar store |

### Storage options

| Approach | How | Characteristics |
|:---------|:----|:----------------|
| Wide-column (Cassandra) | The row key is the trace_id, spans are columns (see [wide-column](../../C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md)) | Fast by trace_id; search needs separate index tables |
| **Object storage in blocks** (Grafana Tempo's approach) | Blocks of traces + a trace_id bloom filter per block; a minimal index | Very cheap; lookup by trace_id = checking the bloom filters of blocks in the period |
| Columnar (ClickHouse) | Spans as rows with attribute columns | Fast search and aggregations by attribute |
| Elasticsearch | A full-text index of spans | Flexible search, expensive |

| Decision | Why |
|:---------|:----|
| Indexing a limited set of fields (service, operation, status, duration, a few key attributes) | An index of every attribute is too expensive |
| A retention of 7–14 days | Traces are for investigations, not history |
| "Finding traces" via metrics and logs | Exemplars and trace_id in logs are often more useful than search |

---

## 12. Deep Dive 6: Assembling and Analyzing Traces

### Assembly

| Problem | Solution |
|:--------|:---------|
| **Late spans** (asynchronous work, long operations) | A wait before the tail sampling decision; spans arriving after a trace is kept are appended by trace_id |
| **Clock skew** between machines: a child span "started" before its parent | The UI corrects using parent–child relations; clock synchronization (NTP) |
| Incomplete traces (lost spans) | Flag them in the UI, show the "gaps" |
| Very large traces (thousands of spans, batch jobs) | A span limit per trace, aggregating repetitive spans |

### Analysis

| Analysis | How |
|:---------|:----|
| **The critical path** | The sequence of spans that determines the total duration — what to speed up |
| **The service dependency graph** | From "client → server" pairs in spans — the real map of calls |
| **Metrics from spans (RED)** | Rate, errors, duration per service and operation — **from 100% of spans before sampling** |
| Comparing traces | A slow versus a fast trace of the same operation — where the difference is |

> [!WARNING]
> If you compute p99 and the error rate from **kept** traces after tail sampling, they'll be heavily distorted: mostly errors and slow traces are kept. Metrics come only from the full stream at the agents.

---

## 13. Deep Dive 7: Linking with Metrics and Logs

> 🎤 "How do you go from a graph or a log to a trace, and back?"

| Transition | Mechanism |
|:-----------|:----------|
| **Metric → trace** | **Exemplars**: the trace_id of one of the requests is attached to a point in a latency histogram; on a p99 graph you can click and open an example |
| **Log → trace** | trace_id and span_id in every log line (see [logs](../02_Design%20a%20Log%20Aggregation%20Pipeline/README.md#8-deep-dive-2-log-structure-and-processing)) |
| **Trace → logs** | A log query by trace_id over the trace's time span |
| A user-facing response → trace | The trace_id in the response header (or in the error text) — support finds the trace from a complaint |
| Trace → profile | Linking a span to a CPU profile from the same moment |

📘 It matters that exemplars and links point to **kept** traces: tail sampling must account for "this trace became an exemplar", or exemplars must be chosen from kept traces.

---

## 14. Deep Dive 8: Overhead, Security and Operations

### Overhead

| Decision | Why |
|:---------|:----|
| Asynchronous export in batches | No added request latency |
| A bounded buffer, dropping on overflow | No memory growth |
| Head sampling as a safety valve on very busy services | Reducing CPU and network |
| Not creating a span for every in-memory cache call | Noise and load |
| Measuring the SDK's overhead | The target is 1–2% CPU |

### Security

| Risk | Solution |
|:-----|:---------|
| Attributes containing sensitive data (SQL with parameters, authorization headers, request bodies) | Scrubbing in the SDK and the collector; recording request bodies is off by default |
| Baggage goes into external calls | Don't put secrets or personal data in it |
| Access to traces | Permissions per service and team |

### Operations

| Pipeline metric | What it shows |
|:----------------|:--------------|
| Dropped spans by reason | Overloaded SDKs or collectors |
| **The share of broken traces** | Context propagation problems |
| Trace availability latency | Freshness |
| Tail collectors' buffer usage | Whether more aggressive head sampling is needed |
| Cost per team | Showback |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| 100% of traces | Petabytes per day | Sampling |
| Head sampling only | 99% of errors lost | Tail sampling |
| A trace's spans on different collectors | Tail sampling is impossible | Routing by hash(trace_id) |
| The tail collectors' buffer overflows | Losses | Head sampling before tail, scaling |
| Metrics from kept traces | Distorted p99 and errors | Metrics from 100% of spans |
| Context lost in asynchronous code | Broken traces | Instrumented libraries, a breakage metric |
| Batch processing from a queue | A span with 100 parents | Links |
| Exporting blocks a request | Rising latency | Asynchronous export, dropping |
| An external traceparent | Outsiders controlling sampling | A new trace at the edge |
| Secrets in attributes | A leak | Scrubbing |
| Clock skew | Odd-looking waterfalls | Correction by relations, NTP |

---

## 16. What Changes at 10x Scale

> 🎤 "100 million requests per second?"

| Change | Why |
|:-------|:----|
| More aggressive adaptive head sampling | The volume before tail |
| Tail sampling per region | Cross-region traffic |
| Storing in object storage with a minimal index | Cost |
| More analytics from spans in the stream (metrics, the graph) and less trace storage | The price of storage |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Tracing basics | [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) | The basis |
| Metrics and SLOs | [Tier 2 · 4H · 01](../01_Design%20a%20Metrics%20and%20Alerting%20System/README.md) | Metrics from spans, exemplars |
| Structured logs | [Tier 2 · 4H · 02](../02_Design%20a%20Log%20Aggregation%20Pipeline/README.md) | trace_id in logs |
| Wide-column stores | [Tier 2 · 4C · 04](../../C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.md) | Storage by trace_id |
| The gateway as a trace's start | [Tier 2 · 4G · 01](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/01_Design%20an%20API%20Gateway/README.md) | The edge and trust |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **A trace and a span** | A request's path and its steps |
| **traceparent (W3C)** | The standard context header |
| **Baggage** | User-defined context across the whole chain |
| **Span links** | A connection to other traces without a "parent" relation |
| **Automatic instrumentation** | Framework spans without code changes |
| **OpenTelemetry, OTLP** | The SDK and protocol standard |
| **Head-based sampling** | Deciding at the start of a trace |
| **Tail-based sampling** | Deciding after a trace completes |
| **Adaptive sampling** | The rate adjusts to the operation |
| **Two-tier collectors** | Routing by trace_id, and sampling |
| **The critical path** | The spans that determine the duration |
| **Exemplars** | trace_ids attached to metric points |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Can a trace be assembled without context propagation?</b></summary>

Approximately — by matching calls by time and addresses (approaches based on eBPF and network traffic), but the accuracy is lower, especially with concurrent requests. eBPF is useful as a complement for automatic coverage without code changes.
</details>

<details>
<summary><b>How do you trace the frontend and mobile apps?</b></summary>

An SDK in the browser or app creates the root span and passes a traceparent to the API; the gateway decides whether to trust it. Client spans are sent in batches with sampling; often only key user actions are traced.
</details>

<details>
<summary><b>How does tracing differ from profiling?</b></summary>

Tracing shows a request's path between services and the time per stage; profiling shows where CPU and memory go inside a process (functions, allocations). Together: the trace shows a slow span, the profile shows why the code in it is slow.
</details>

<details>
<summary><b>What about very long processes (an order that takes days)?</b></summary>

One trace spanning days is impractical: it can't be "completed" for tail sampling. Each step of the process is a separate trace, connected via links and a shared process ID in the attributes (see [workflows](../../F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.md)).
</details>

<details>
<summary><b>How do you guarantee that the trace for a particular complaint is kept?</b></summary>

A debug flag (e.g. a special header from an engineer or support) — "always keep"; for user complaints — keep every error and slow trace (tail), and return the trace_id in the response so support can find it.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Keeping 100% of traces | Petabytes | Sampling |
| Head sampling only | Errors are lost | Tail or a hybrid |
| Tail sampling without routing by trace_id | Incomplete traces, wrong decisions | Two-tier collectors |
| Metrics from kept traces | Distortion | Metrics from 100% of spans |
| Synchronous span export | Request latency | Asynchronous, with dropping |
| Losing the context in asynchronous code | Broken traces | Instrumented libraries |
| Parents instead of links for batches | An impossible tree | Links |
| Trusting an external traceparent | Outsiders controlling sampling | A new trace at the edge |
| Secrets and request bodies in attributes | A leak | Scrubbing |
| No trace_id in logs | No jumping between traces and logs | trace_id in every record |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> 10M requests/s × 20 spans = 200M spans/s ≈ 100 GB/s ≈ 8.6 PB per day — you can't keep everything. The OpenTelemetry SDK: automatic instrumentation of frameworks + manual spans for business logic, semantic conventions, asynchronous batched export with dropping on overflow (best-effort, ≤ 1–2% CPU). The context — a W3C traceparent in HTTP/gRPC and in message headers, carried through asynchronous code, links for batch processing, bounded baggage; at the edge — a new trace rather than trusting an external id. RED metrics and the dependency graph are computed at the agents from 100% of spans before sampling. Sampling: head (cheap, but loses 99% of errors) → tail at the collectors (keep errors, slow traces, rare operations, 0.1% of ordinary ones) with a two-tier architecture: the first tier routes by a consistent hash of the trace_id, the second buffers the trace for ~30 s and decides; ~300 GB of memory with 10% head sampling → a hybrid and adaptive sampling. Storage: by trace_id (wide-column, or blocks in object storage with bloom filters) + a limited index for search, with 7–14 days of retention. Assembly: late spans, clock correction, the critical path. Links: exemplars in metrics, trace_id in logs and in user-facing responses. Scrubbing sensitive attributes, a broken-trace metric.

### Self-check

- [ ] I can explain the trace and span model with a waterfall example
- [ ] I can compare automatic and manual instrumentation
- [ ] I can break down a traceparent header
- [ ] I can propagate the context through asynchronous code and queues
- [ ] I can explain when links are needed
- [ ] I can compare head and tail sampling
- [ ] I can design two-tier collectors and compute the memory
- [ ] I can explain why metrics are computed before sampling
- [ ] I can choose a store for traces
- [ ] I can connect traces with metrics and logs

### Further reading

- Sigelman et al., *Dapper, a Large-Scale Distributed Systems Tracing Infrastructure* (Google, 2010)
- The W3C Trace Context recommendation
- OpenTelemetry documentation: the SDK, the Collector, the tail sampling processor
- Jaeger and Grafana Tempo documentation
- The [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) topic
