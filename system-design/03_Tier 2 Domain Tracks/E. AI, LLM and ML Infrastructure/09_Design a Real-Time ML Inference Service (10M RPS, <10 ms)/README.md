**English** | [Русский](README.ru.md)

# Tier 2 · 4E · 09. A Real-Time ML Inference Service (10M RPS, < 10 ms)

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** a 10 ms latency budget and tail latency under fan-out, CPU or GPU, model runtimes, dynamic batching, model optimization (quantization, distillation, compilation), huge embedding tables, rolling out and hot-swapping models, scaling and packing models onto GPUs, overload protection and fallback responses, monitoring
> **Builds on:** [Tier 2 · 4E · 01 LLM Serving](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md#9-deep-dive-3-batching-and-scheduling) (batching on GPUs), [Tier 2 · 4E · 08 Feature Store](../08_Design%20a%20Feature%20Store/README.md#12-deep-dive-6-the-online-store-and-serving), [Tier 2 · 4D · 07 RTB](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/07_Design%20an%20Ad%20Auction%20or%20Real-Time%20Bidding%20System/README.md#6-deep-dive-1-the-latency-budget), [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md), [01-scaling-basics](../../../01_Fundamentals/01_Scaling%20basics/README.md)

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
7. [Deep Dive 1: The 10 ms Budget and Tail Latency](#7-deep-dive-1-the-10-ms-budget-and-tail-latency)
8. [Deep Dive 2: CPU or GPU, and Runtimes](#8-deep-dive-2-cpu-or-gpu-and-runtimes)
9. [Deep Dive 3: Dynamic Batching](#9-deep-dive-3-dynamic-batching)
10. [Deep Dive 4: Optimizing Models](#10-deep-dive-4-optimizing-models)
11. [Deep Dive 5: Huge Embedding Tables](#11-deep-dive-5-huge-embedding-tables)
12. [Deep Dive 6: Rolling Out and Hot-Swapping Models](#12-deep-dive-6-rolling-out-and-hot-swapping-models)
13. [Deep Dive 7: Scaling, Multi-Tenancy and Cost](#13-deep-dive-7-scaling-multi-tenancy-and-cost)
14. [Deep Dive 8: Reliability and Monitoring](#14-deep-dive-8-reliability-and-monitoring)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In [LLM serving](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md) a request lasted seconds. Here we have **classic models** (feed ranking, ad CTR, anti-fraud, search) that are called **millions of times per second** and must respond within **milliseconds**. It's a different regime: every millisecond and every percent of hardware utilization costs money, and tail latency at p99 decides whether the whole product fits its budget.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Strict latency budgets | 10 ms, tail latency, fan-out |
| Choosing hardware | CPU versus GPU for different models |
| Batching | The latency versus throughput trade-off |
| Optimizing models | Quantization, distillation, compilation |
| Large data in memory | Embedding tables of hundreds of GB |
| Safe rollouts | Shadow mode, canaries, hot-swapping |
| Efficiency | Packing models onto GPUs, the cost per prediction |

> [!TIP]
> Frame the problem like this: "A model-serving platform is **routing + a runtime + rollouts**. Routing handles tail latency and overload, the runtime handles hardware efficiency (batching, optimization), and rollouts handle safe frequent updates."

---

## 1. Problem Statement

> 🎤 "Design an inference platform for the company's hundreds of models: feed ranking, ad CTR, anti-fraud, search. ~10M calls per second in total, p99 < 10 ms server-side. Models are updated often, some every hour."

**Example calls:**

```
Anti-fraud:  1 transaction → gradient boosting → a fraud probability                (CPU, ~0.1 ms)
Ad CTR:      1 request → 200 candidate ads → a neural network + embeddings            (GPU, ~3 ms)
The feed:    1 request → 500 candidates → a heavy ranking model                       (GPU, ~5 ms)
Search:      a query + 100 documents → a reranking model                               (GPU)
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
| How many models? | ~500, from megabytes to hundreds of GB (with embedding tables) | Different pools and strategies |
| Load? | ~10M calls/s in total, unevenly spread: a few models account for most | Scaling per model |
| Latency? | p99 < 10 ms server-side, including features | Every stage in milliseconds |
| Features? | Some passed by the client, some from the feature store | Reading features on the critical path |
| Updates? | From daily to hourly | Hot-swapping, automated validation |
| Availability? | 99.99%; on failure — a fallback response | Degradation instead of errors |
| Cost? | It matters: GPUs are the main expense | GPU utilization, optimization |

### Functional requirements

1. A model registry and version rollouts.
2. Online predictions over gRPC/HTTP for single objects and batches of candidates.
3. Fetching features (from the request and the feature store).
4. Traffic splitting: canaries, A/B, shadow mode.
5. Logging predictions (sampled).
6. Fallback responses on failures and overload.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Latency | p99 < 10 ms, p99.9 under control | Models are part of the product's budget |
| Throughput | 10M calls/s with headroom | The products' scale |
| Availability | 99.99% | Ranking and ads are revenue |
| Frequent updates | No downtime or latency spikes | Fresh models perform better |
| Efficiency | High GPU utilization | Cost |

---

## 3. Capacity Estimates

⏱️ 4 min

```
Small models on CPU (anti-fraud, boosting with ~1,000 trees):
  ~50 µs per object on a core
  at ~10M objects/s → 10M × 50 µs = 500 cores of pure computation
  × headroom and overhead (serialization, network) ~3 → ~1,500 cores

Ranking neural networks on GPUs:
  ~50 MFLOP per candidate × 200 candidates = 10 GFLOP per request
  a GPU delivers tens of TFLOPs in practice → thousands of requests/s per GPU with good batching
  100,000 ranking requests/s → on the order of 50–100 GPUs (depending on the model and optimizations)

Embedding tables (recommendation models):
  1B IDs × 64 × 4 B ≈ 256 GB → doesn't fit in one GPU's memory
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Small models — on CPUs | CPU pools, vectorized runtimes |
| Heavy neural networks — on GPUs | Batching to keep GPUs busy |
| Embedding tables are huge | Sharding, a cache of hot IDs, quantization |
| A few models account for most of the load | Optimize them first |

> [!NOTE]
> The numbers are approximate: real performance depends heavily on the model, hardware and optimizations.

---

## 4. API

⏱️ 2 min

```protobuf
service Inference {
  rpc Predict(PredictRequest) returns (PredictResponse);
}
message PredictRequest {
  string model = 1;              // "feed-ranker"
  string version = 2;            // empty → the active version per the traffic rules
  repeated Instance instances = 3;   // candidates (a batch)
  map<string, Feature> context = 4;  // the request's shared features (user, device)
  int32 deadline_ms = 5;         // the remaining budget
  string request_id = 6;
}
message PredictResponse { repeated float scores = 1; string served_version = 2; bool fallback = 3; }
```

| Decision | Why |
|:---------|:----|
| gRPC (a binary format, HTTP/2) | Less serialization overhead, multiplexing |
| **A batch of candidates in one call** | Shared features are sent once; the GPU processes the batch efficiently |
| **A deadline in the request** | The server doesn't spend resources on a request the client no longer waits for |
| A fallback flag | The client knows the response is degraded |

---

## 5. Data Model

⏱️ 2 min

| Data | Store | Why |
|:-----|:------|:----|
| **The model registry**: artifacts, the input signature, owner, quality metrics, resource requirements | A DB + object storage | Rollouts and auditing |
| Traffic configuration (versions, shares, shadow mode) | Versioned configuration | Changes without a deploy |
| Embedding tables | Sharded embedding servers, caches | Huge volume |
| The prediction log (sampled) | Kafka → a data lake | Training, drift monitoring |
| Metrics | A TSDB | Latency, utilization, quality |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    CL["🧩 Clients:<br/>the feed, ads, anti-fraud"] --> RT["🧭 Routing<br/>(by model, by load)"]
    RT --> CPU["🖥️ A CPU pool<br/>small models"]
    RT --> GPU["🎮 A GPU pool<br/>neural networks, batching"]
    GPU --> EMB["📚 Embedding servers<br/>(shards, a hot cache)"]
    CPU & GPU --> FS[("⚡ The feature store<br/>(online)")]

    REG[("📦 The model registry")] --> DEP["🚀 The rollout controller:<br/>validation, shadow, canary"]
    DEP --> CPU & GPU
    AS["📈 The autoscaler"] -.-> CPU & GPU
    CPU & GPU -->|"sampled predictions,<br/>metrics"| MON["📊 Monitoring and logging"]
```

🗣️ "Key decisions:
- **routing** that knows the models and the replicas' load: a request goes to the least loaded replica of the right model;
- **two pools**: CPUs for small models, GPUs with **dynamic batching** for neural networks;
- **embedding servers** for huge tables, with a cache of hot IDs;
- features — from the request and the online **feature store**;
- **a rollout controller**: validation, shadow traffic, canaries, hot-swapping;
- **an autoscaler** driven by load and latency, and **monitoring** of latency, utilization and prediction drift."

---

## 7. Deep Dive 1: The 10 ms Budget and Tail Latency

> 🎤 "How do you fit into 10 ms at p99?"

### The budget

```
The network client → server (same data center)     ~0.5–1 ms
Parsing the request and serialization              ~0.5 ms
Reading features (batched, in parallel)            ~2–3 ms
Waiting in the batcher's queue                     ≤ 1–2 ms
Computing the model                                ~2–4 ms
The response                                       ~0.5 ms
Total                                              ~6–10 ms
```

### Tail latency under fan-out

📘 If a request calls several services in parallel and waits for **all** of them, the overall latency is set by the slowest:

```
A request calls 10 model shards, each with p99 = 10 ms
The probability that all 10 respond within 10 ms = 0.99^10 ≈ 0.90
→ 10% of requests take longer than 10 ms: the overall p90 ≈ one shard's p99

For the overall p99 to be ≈ 10 ms, each shard needs p99.9 ≈ 10 ms (0.999^10 ≈ 0.99)
```

| Technique | How |
|:----------|:----|
| **Hedged requests** | If no response by p95 — send a copy to another replica and take the first response |
| Balancing by the fewest outstanding requests | Don't send to a replica with a queue |
| A deadline propagated down the chain | Each stage knows the remaining budget and can bail out immediately |
| Eliminating sources of pauses | Garbage collection pauses, "cold" caches, thermal throttling — at p99.9 they show up |
| Less fan-out | Co-locating features and the model, fewer network hops |

> [!IMPORTANT]
> **Senior+ signal:** compute fan-out's effect on tail latency (0.99^10 ≈ 0.90) and draw the conclusion: with parallel calls, what matters is **the components' p99.9**, not their p99. Hence hedging and the fight against rare pauses.

---

## 8. Deep Dive 2: CPU or GPU, and Runtimes

> 🎤 "What do you run the models on?"

| Model | Hardware | Why |
|:------|:---------|:----|
| Gradient boosting, logistic regression, small MLPs | **CPU** | Little computation; the overhead of moving data to a GPU outweighs the gain |
| Ranking neural networks over hundreds of candidates | **GPU** | Many matrix multiplications, batch well |
| Transformers for search and reranking | **GPU** | Heavy computation |
| A small model at very high QPS | CPUs with vectorization (AVX-512) or specialized accelerators | Cost |

### Runtimes

| Runtime | Characteristics |
|:--------|:----------------|
| **NVIDIA Triton Inference Server** | Several frameworks, dynamic batching, running several models concurrently, model ensembles |
| TensorFlow Serving, TorchServe | For their own frameworks |
| **ONNX Runtime** | A single format, optimizations for CPUs and GPUs |
| Compilers (TensorRT, XLA, TorchInductor) | Fusing operations, kernels optimized for the hardware |
| Specialized ones (treelite for trees) | Compiling boosted trees into fast machine code |

📘 A model is exported from the training framework into **an optimized serving format** (ONNX, a TensorRT engine): the graph is simplified, operations are fused, and fast kernels are chosen for the specific hardware.

---

## 9. Deep Dive 3: Dynamic Batching

> 🎤 "A GPU is efficient on batches, but requests arrive one at a time. What do you do?"

📘 **Dynamic batching**: the server collects arriving requests into a batch until it reaches `max_batch` **or** `max_queue_delay` elapses, then sends the whole batch to the GPU.

```
Without batching: 1 request = 2 ms on the GPU → ~500 requests/s per GPU (the GPU is almost idle)
A batch of 32:    32 requests = 4 ms on the GPU → ~8,000 requests/s per GPU
                  + up to 1 ms waiting for the batch to fill

The trade-off:    throughput ×16, latency +1–2 ms
```

| Parameter | Larger → |
|:----------|:---------|
| `max_batch` | Higher throughput, longer batch compute time |
| `max_queue_delay` | Bigger batches at low load, longer waiting |

| Decision | Why |
|:---------|:----|
| A waiting delay ≪ the budget | E.g. 1 ms out of 10 |
| **Adaptivity** | At high load batches fill quickly on their own; at low load — don't wait long |
| Aligning variable-length inputs | A batch needs a uniform shape — grouping by length reduces padding waste |
| Priority queues | Requests with short deadlines go first |
| A batch of candidates within a request | Ranking 200 candidates is already a natural batch |

📘 It's the same principle as in [LLM serving](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md#9-deep-dive-3-batching-and-scheduling): one access to the model's weights serves many inputs. The difference is that here a call is a single step, with no step-by-step generation, so classic dynamic batching suffices.

---

## 10. Deep Dive 4: Optimizing Models

> 🎤 "The model doesn't fit the budget. How do you speed it up without a complete rework?"

| Method | Effect | Cost |
|:-------|:-------|:-----|
| **FP16 / BF16** | ~2× less memory, faster on tensor cores | Almost no quality loss |
| **INT8 quantization** | ~4× less memory, a speedup | Calibration, quality checks |
| **Distillation** | A small student model learns from a large one | Training; a small quality loss |
| Pruning | Removing low-importance weights | Needs sparsity support to actually speed up |
| **Compilation and operator fusion** | Fewer memory accesses | Build time, restrictions on operations |
| **Precomputing parts of the model** | E.g. item embeddings computed in advance; online — only the user part and the interaction | The freshness of what's precomputed |
| A prediction cache | For repeated inputs | Rarely effective: inputs are usually unique |

| Practice | Why |
|:---------|:----|
| Every optimization passes **a quality check** on an offline set | A speedup mustn't quietly degrade the model |
| Profiling | Find the bottleneck: features, serialization or computation |
| Optimize the main models | A few models account for most of the cost |

---

## 11. Deep Dive 5: Huge Embedding Tables

> 🎤 "A recommendation model uses embeddings for a billion IDs — 256 GB. How do you serve it?"

📘 In recommendation models (like DLRM), most of the parameters are **embedding tables** for user, item and category IDs. The dense part of the network is small, while the tables are hundreds of gigabytes or more.

| Solution | How |
|:---------|:----|
| **Sharding the tables** across embedding servers | Each server holds part of the IDs; the model requests the rows it needs |
| **A cache of hot IDs** | The distribution is heavily skewed: a small share of IDs accounts for most lookups → they're kept in the GPU's or the model host's memory |
| Quantizing embeddings (int8, int4) | 4–8× less memory |
| Hashing IDs | A bounded table size at the cost of collisions |
| Batched row requests | One lookup per request, not per ID |
| A joint version | The dense part and the tables are updated **together** (one model version), otherwise the representations are incompatible |

```mermaid
flowchart LR
    REQ["A request:<br/>200 candidates"] --> MS["The model server<br/>(GPU)"]
    MS --> HOT["A cache of hot<br/>embeddings<br/>(GPU memory)"]
    MS -->|"misses"| E1["Embedding server 1"]
    MS -->|"misses"| E2["Embedding server 2"]
    HOT & E1 & E2 --> MS
    MS --> SC["Scores"]
```

---

## 12. Deep Dive 6: Rolling Out and Hot-Swapping Models

> 🎤 "The ads model is updated every hour. How do you roll it out without risk and without latency spikes?"

### The rollout pipeline

```mermaid
flowchart LR
    T["Training"] --> R["The registry:<br/>a new version"]
    R --> V["Checks:<br/>offline metrics,<br/>the signature, a latency test"]
    V --> SH["Shadow mode:<br/>predicts but isn't used,<br/>compared with the old one"]
    SH --> CA["Canary: 1–5% of traffic"]
    CA --> FULL["100%"]
    CA -->|"worse metrics"| RB["Rollback"]
```

| Stage | What's checked |
|:------|:---------------|
| Offline | Quality on a fresh set, no NaNs, the distribution of predictions |
| Compatibility | The input signature matches what clients and the feature store provide |
| **A latency test** | p99 on real hardware under real load |
| **Shadow mode** | Predictions on real traffic are compared with the old version |
| Canary | Online metrics (CTR, revenue, error rate) on part of the traffic |

### Hot-swapping

| Decision | Why |
|:---------|:----|
| The new version is loaded **alongside the old one** | No downtime |
| **Warm-up** before switching | The first requests to a "cold" model are slow (JIT compilation, caches, memory allocation) |
| An atomic traffic switch | No mixed state |
| The old version stays until confirmation | An instant rollback |
| Consistent versions across a model chain | The ranking and calibration models roll out together |

---

## 13. Deep Dive 7: Scaling, Multi-Tenancy and Cost

> 🎤 "500 models, most with little traffic. How do you avoid dedicating a GPU to each?"

### Packing models

| Technique | How |
|:----------|:----|
| **Several models on one GPU** | The runtime (e.g. Triton) executes several models concurrently |
| **Partitioning a GPU** (MIG on A100/H100) | Physically splitting it into isolated slices |
| MPS | Several processes sharing a GPU |
| **Loading on demand** | Rarely used models are loaded on the first request and evicted by LRU |
| CPUs for the "tail" | Low-traffic models on CPUs, if latency allows |

### Autoscaling

| Decision | Why |
|:---------|:----|
| Metrics: QPS, p99 latency, GPU utilization, queue depth | CPU utilization doesn't reflect a GPU bottleneck |
| **A warm reserve** of GPU nodes | Nodes and model loading take minutes to start |
| Capacity headroom | Traffic peaks and zone failures |
| Scaling ahead of known peaks | The feed's evening traffic, holidays |

### Isolation and cost

| Decision | Why |
|:---------|:----|
| Per-model quotas and priorities | A noisy neighbor doesn't degrade critical models |
| Separate pools for critical models | Ads and anti-fraud are isolated |
| **The cost per million predictions** per model | Shows which model to optimize |

---

## 14. Deep Dive 8: Reliability and Monitoring

### Overload protection and fallback responses

| Mechanism | How |
|:----------|:----|
| Balancing by the fewest outstanding requests | Replicas with a queue don't receive new ones |
| **Priority-based shedding** | Under overload, low-priority calls are dropped first |
| **A fallback response** | A simplified model, popularity, or default values — the client gets a response, not an error (with a flag) |
| Deadlines | A request whose budget has expired isn't processed |
| A timeout and fallback at the client | E.g. ranking the feed without the model — by freshness and popularity |
| Readiness checks | A model that's loaded **and warmed up** — only then does the replica receive traffic |

### Monitoring

| Metric | Why |
|:-------|:----|
| Latency p50/p99/p99.9 per model and version | SLOs |
| The rate of errors and fallback responses | Degradation |
| GPU utilization, memory, batch sizes | Efficiency and bottlenecks |
| **The distribution of predictions** | A sharp shift means broken features or a broken model |
| The share of missing features | Feature store problems |
| Online product metrics per version | CTR, conversion |

📘 The prediction log (a sample of requests with their features and responses) is used for drift monitoring and as training data — aligned with the [feature store](../08_Design%20a%20Feature%20Store/README.md#10-deep-dive-4-offlineonline-consistency)'s served-feature log.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Fan-out to 10 shards | p99 worse than each shard's | Hedging, the components' p99.9 |
| GPUs without batching | Low utilization, high cost | Dynamic batching |
| Waiting too long for a batch | Blowing the budget | `max_queue_delay` ≪ the budget |
| A cold new version | A latency spike on switching | Warm-up |
| Quantization degraded quality | Lost revenue | Quality checks, shadow, canary |
| An embedding table doesn't fit | Impossible to serve | Sharding, a hot cache, quantization |
| Mismatched versions of the tables and the network | Wrong predictions | A single model version |
| Overload | Timeouts for everyone | Priority-based shedding, fallback responses |
| A broken feature | A shift in predictions | Monitoring distributions and missing values |
| Hundreds of low-traffic models | Idle GPUs | Packing, loading on demand |

---

## 16. What Changes at 10x Scale

> 🎤 "100 million calls per second?"

| Change | Why |
|:-------|:----|
| **Specialized inference accelerators** | Cost and power consumption |
| **Co-locating** the model, features and embeddings | Fewer network hops |
| **Model cascades**: a cheap model filters, an expensive one for the few | Less heavy computation |
| **Automated optimization** (choosing quantization, batching) | Hundreds of models can't be tuned by hand |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Batching on GPUs | [Tier 2 · 4E · 01](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md) | Dynamic batching |
| Online features | [Tier 2 · 4E · 08](../08_Design%20a%20Feature%20Store/README.md) | Features on the critical path |
| A latency budget | [Tier 2 · 4D · 07](../../D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/07_Design%20an%20Ad%20Auction%20or%20Real-Time%20Bidding%20System/README.md) | Milliseconds |
| Hedging, load shedding | [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) | Tail latency and overload |
| Load balancing | [01-scaling-basics](../../../01_Fundamentals/01_Scaling%20basics/README.md) | By the fewest outstanding requests |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Tail latency under fan-out** | The overall p99 worsens with parallel calls |
| **A hedged request** | A copy to another replica if the first is slow |
| **A model runtime** | Triton, ONNX Runtime and the like |
| **Dynamic batching** | Collecting requests into a batch by size or time |
| **Quantization, distillation, pruning** | Methods for speeding up and shrinking models |
| **Model compilation** | Fusing operations, optimized kernels |
| **Embedding tables** | Most of a recommendation model's parameters |
| **A cache of hot IDs** | Frequent embeddings kept next to the model |
| **Shadow mode and canaries** | Safe rollouts |
| **Model warm-up** | Preparing before receiving traffic |
| **MIG / MPS** | Splitting a GPU between models |
| **A fallback response** | A simplified prediction on failure |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Does the client or the model server fetch the features?</b></summary>

If **the server** fetches them, clients are simpler and the features are guaranteed to match the model version (the server knows which are needed). If **the client** does, there are fewer network hops when the client already has the data, but a higher risk of skew. A common compromise: the client passes the request's shared features, and the server reads entity features from the feature store.
</details>

<details>
<summary><b>How do you serve a model that needs 50 ms with a 10 ms budget?</b></summary>

Options: optimization (quantization, distillation, compilation); a cascade — a lightweight model selects candidates and the heavy one is applied to a few; precomputing offline for some inputs (e.g. item embeddings); asynchronous application if the result can arrive later (reranking on the next request).
</details>

<details>
<summary><b>How do you run A/B tests of models?</b></summary>

Route traffic by user (stable for the experiment's duration) to different versions; the version is recorded in the prediction log and the product's events; analyze online metrics with proper statistics (see [the recommender system](../07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.md#13-deep-dive-7-evaluation-and-ab-tests)).
</details>

<details>
<summary><b>How is this different from LLM serving?</b></summary>

An LLM request lasts seconds, generates many steps, and is bound by memory for the KV cache and by memory bandwidth; here a call is a single pass within milliseconds, the load is millions of calls per second, and the key problems are tail latency, batching a single step, and huge embedding tables.
</details>

<details>
<summary><b>How do you serve models on the user's device?</b></summary>

Small quantized models (Core ML, TensorFlow Lite, ONNX Runtime Mobile) ship with the app or are downloaded; the pros are zero network latency and privacy; the cons are size limits, and they're harder to update and to monitor for quality.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Looking at components' p99 under fan-out | The overall p99 is worse | The components' p99.9, hedging |
| Everything on GPUs | Expensive for small models | CPUs for boosting and small MLPs |
| GPUs without batching | Idle, expensive hardware | Dynamic batching |
| A long batch waiting delay | Blowing the budget | A small `max_queue_delay` |
| Quantization without quality checks | A silent loss of revenue | Offline checks, shadow, canary |
| Switching to a cold model | A latency spike | Warm-up |
| Separate versions for tables and the network | Incompatible representations | A single version |
| A GPU per model | Low utilization | Packing, loading on demand |
| An error instead of a response under overload | A broken product | Fallback responses |
| Autoscaling on CPU | Doesn't see the GPU bottleneck | QPS, latency, GPU utilization, the queue |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> The platform = routing + a runtime + rollouts. The 10 ms budget: network ~1, features ~2–3 (batched from the feature store), batch waiting ≤ 1–2, computation ~2–4 ms; under fan-out the overall p99 is worse (0.99^10 ≈ 0.90), so you need the components' p99.9, hedging, balancing by the fewest outstanding requests, and deadlines propagated down the chain. Small models (boosting) run on CPUs with compilation; neural networks run on GPUs in Triton/ONNX/TensorRT with dynamic batching (a batch of 32 gives ×16 throughput at a cost of ~1–2 ms). Optimization: FP16/INT8, distillation, compilation, precomputing parts of the model — always with quality checks. Huge embedding tables — sharding across embedding servers, a cache of hot IDs in GPU memory, quantization, one version shared with the dense part. Rollouts: checks → shadow → canary → 100%, loading alongside the old version, warm-up, an atomic switch, an instant rollback. Packing models onto GPUs (concurrent execution, MIG, loading on demand), autoscaling on QPS, latency and GPU utilization with a warm reserve. Overload — priority-based shedding and fallback responses; monitoring latency, the distribution of predictions and missing features.

### Self-check

- [ ] I can break down the 10 ms budget
- [ ] I can compute fan-out's effect on tail latency
- [ ] I can choose CPU or GPU for different models
- [ ] I can explain dynamic batching and its parameters
- [ ] I can list model optimization methods and their costs
- [ ] I can design serving for embedding tables of hundreds of GB
- [ ] I can describe the rollout pipeline and hot-swapping
- [ ] I can pack hundreds of models onto GPUs
- [ ] I can design overload protection and fallback responses
- [ ] I can list the metrics for monitoring inference

### Further reading

- Dean, Barroso, *The Tail at Scale* (CACM 2013)
- Crankshaw et al., *Clipper: A Low-Latency Online Prediction Serving System* (NSDI 2017)
- Naumov et al., *Deep Learning Recommendation Model for Personalization and Recommendation Systems* (DLRM, 2019)
- NVIDIA Triton Inference Server and TensorRT documentation
- ONNX Runtime documentation
- The [Tier 2 · 4E · 01](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md) and [Tier 2 · 4E · 08](../08_Design%20a%20Feature%20Store/README.md) walkthroughs
