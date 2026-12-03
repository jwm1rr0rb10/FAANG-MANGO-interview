**English** | [Русский](README.ru.md)

# Tier 2 · 4E · 10. An LLM Training and Fine-Tuning Platform

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5–6 h
> **Key aspects:** computing training compute and memory, kinds of parallelism (data, ZeRO/FSDP, tensor, pipeline, expert) and their placement on the network, failures across thousands of GPUs and checkpoints (the interval via Young's formula), the data pipeline and dataset versions, training stability and stragglers, a fine-tuning service (LoRA), experiments and reproducibility, scheduling, priorities and cost
> **Builds on:** [Tier 2 · 4E · 01 LLM Serving](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md#12-deep-dive-6-large-models--parallelism-quantization-speculative-decoding), [Tier 2 · 4E · 06 Eval](../06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md), [Tier 2 · 4C · 01 Object Storage](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md), [Tier 1 · 14 Web Crawler](../../../02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.md#10-deep-dive-5-content-dedup), [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md)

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
7. [Deep Dive 1: Compute and Memory](#7-deep-dive-1-compute-and-memory)
8. [Deep Dive 2: Parallelism](#8-deep-dive-2-parallelism)
9. [Deep Dive 3: Failures and Checkpoints](#9-deep-dive-3-failures-and-checkpoints)
10. [Deep Dive 4: The Data Pipeline](#10-deep-dive-4-the-data-pipeline)
11. [Deep Dive 5: Training Stability and Monitoring](#11-deep-dive-5-training-stability-and-monitoring)
12. [Deep Dive 6: The Fine-Tuning Service](#12-deep-dive-6-the-fine-tuning-service)
13. [Deep Dive 7: Experiments, Reproducibility and Evaluation](#13-deep-dive-7-experiments-reproducibility-and-evaluation)
14. [Deep Dive 8: Scheduling, Priorities and Cost](#14-deep-dive-8-scheduling-priorities-and-cost)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Training a large language model is one of the most expensive computational tasks there is: thousands of GPUs work for weeks as **a single synchronous program**. If one machine out of hundreds breaks, everything stops. If the data is corrupted, weeks of compute are lost. A training platform must make such runs **reliable, reproducible and efficient** — while also serving hundreds of small fine-tuning jobs from product teams.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Back-of-the-envelope estimates | FLOPs, memory, time, checkpoint size |
| Distributed computing | Parallelism and network topology |
| Fault tolerance | Frequent failures, checkpoints, fast restarts |
| Data pipelines | Filtering, dedup, tokenization, versions |
| Observability | Loss spikes, stragglers, MFU |
| Multi-tenancy | One large run and hundreds of small jobs |
| Economics | Goodput, the cost of a GPU-hour |

> [!TIP]
> A good opening: "The platform's main metric is **goodput**: the share of GPU time that turns into useful training progress. It's eaten by failures (lost work and restart time), stalls on data, and inefficient parallelism. Each deep dive is about winning back part of the goodput."

---

## 1. Problem Statement

> 🎤 "Design a training platform for the company's researchers: pretraining a 70-billion-parameter model on ~2,000 GPUs, plus a fine-tuning service for product teams — hundreds of jobs per day on models from 7 to 70 billion parameters."

**Scenarios:**

```
A researcher launches pretraining of a 70B model on 2,048 GPUs over ~2 trillion tokens → ~2 weeks
At 03:14 a GPU in one server fails → the job restarts on its own from the latest checkpoint, without that server
At step 41,200 the loss spikes → rollback to a checkpoint, skipping a suspicious batch of data
The support team uploads 20,000 conversations → LoRA fine-tuning of an 8B model in 2 hours → an adapter in production
Six months later the model must be reproduced → the code, data, configuration and seed are known
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 5 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| The scale of pretraining? | 70B parameters, ~2 trillion tokens, ~2,000 H100-class GPUs | Weeks, 3D parallelism, frequent failures |
| Fine-tuning? | Hundreds of jobs per day, mostly LoRA | A queue of small jobs, packing |
| Hardware? | 8-GPU servers with NVLink, InfiniBand between servers | Topology determines parallelism |
| Storage? | Object storage + local NVMe | Checkpoints and data |
| Priorities? | The large run matters more; fine-tuning and evaluations are preemptible | A priority-aware scheduler |
| Reproducibility? | Mandatory | Versions of data, code, configurations |
| Data? | Web, code, licensed sources, in-house data | Filtering, dedup, tracking licenses |

### Functional requirements

1. Launching distributed training from a configuration (model, parallelism, data, hyperparameters).
2. Automatic recovery from failures.
3. A data pipeline: filtering, dedup, tokenization, mixtures, versions.
4. A fine-tuning service (full and LoRA) with an API for product teams.
5. Experiment tracking, automatic evaluation of checkpoints.
6. A model registry and handoff to serving.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Goodput | > 90% of GPU time is useful work | Each percent is tens of thousands of dollars |
| MFU | High (e.g. 40%+) | Compute efficiency |
| Recovery | Minutes after a failure | Thousands of GPUs are waiting |
| Reproducibility | Complete | Research and auditing |
| Isolation | Teams' jobs don't interfere | Multi-tenancy |

---

## 3. Capacity Estimates

⏱️ 5 min

```
Training compute ≈ 6 × N × D FLOPs   (N — parameters, D — tokens)
  6 × 70·10⁹ × 2·10¹² = 8.4·10²³ FLOPs

An H100-class GPU: ~989 TFLOP/s (BF16, dense compute, peak)
  at 40% MFU → ~4·10¹⁴ useful FLOP/s per GPU
  2,048 GPUs → ~8.1·10¹⁷ FLOP/s
  time = 8.4·10²³ / 8.1·10¹⁷ ≈ 1.04·10⁶ s ≈ 12 days (ignoring failures)

Training state memory (mixed precision + Adam), per parameter:
  BF16 weights 2 B + BF16 gradients 2 B + FP32 master weights 4 B + Adam moments 4 + 4 B = 16 B
  70·10⁹ × 16 B ≈ 1.12 TB (plus activations) → won't fit on one GPU (80 GB)
  sharded across 2,048 GPUs → ~0.55 GB of state per GPU + activations

A checkpoint (with optimizer state): ~1.1 TB

Failures (illustratively): if a server (8 GPUs) fails on average once every ~180 days,
  256 servers → a failure roughly every 180 × 24 / 256 ≈ 17 hours
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| The state is a terabyte | Sharding the state (ZeRO/FSDP) plus tensor/pipeline parallelism |
| Weeks of compute | Each percent of goodput is days of GPU time |
| A failure every few hours | Frequent checkpoints, automatic restarts, spare servers |
| A checkpoint is a terabyte | Parallel, asynchronous writes |

> [!NOTE]
> The 6ND formula and the MFU values are standard estimates for reasoning; real numbers depend on the architecture, context length and optimizations.

---

## 4. API

⏱️ 2 min

```yaml
# A pretraining job
kind: TrainingJob
model: { arch: decoder, params: 70B, config: llama-like-70b@v3 }
data: { mixture: pretrain-mix@2026-11-v4 }          # a version of the dataset mixture
parallelism: { tensor: 8, pipeline: 4, data: 64 }   # 8 × 4 × 64 = 2,048 GPUs
optimizer: { name: adamw, lr: 1.5e-4, warmup_steps: 2000 }
checkpoint: { interval_minutes: 60, keep_last: 5 }
priority: high
code: git@…/train@a1b2c3d
seed: 1234
```

```http
POST /v1/fine-tunes
{ "base_model": "chat-8b@v5", "method": "lora", "dataset": "support-dialogs@v3",
  "hyperparams": { "rank": 16, "epochs": 3, "lr": 2e-4 }, "eval_suite": "support-golden@v7" }
→ { "job_id": "ft_91", "status": "QUEUED" }
GET /v1/fine-tunes/ft_91      → status, metrics, the adapter artifact, evaluation results
```

---

## 5. Data Model

⏱️ 3 min

| Data | Store | Why |
|:-----|:------|:----|
| **The dataset registry**: versions, shard manifests, mixture weights, sources, licenses | A DB + object storage | Reproducibility and rights tracking |
| Tokenized shards | Object storage (+ an NVMe cache) | Fast streaming loads |
| **Experiments**: configurations, the code commit, the data version, the seed, metrics | An experiment tracking system | Comparison and reproducibility |
| **Checkpoints** (sharded) | Local NVMe → object storage | Recovery and evaluation |
| The model registry | A DB + object storage | Handoff to evaluation and serving |
| Server health state | A monitoring DB | Excluding faulty servers |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    subgraph Data["The data pipeline"]
        RAW[("📥 Raw data")] --> FLT["🧹 Filtering,<br/>dedup,<br/>removing personal data"]
        FLT --> TOK["🔤 Tokenization →<br/>shards"]
        TOK --> DS[("🗃️ Versioned datasets")]
    end

    U["👩‍🔬 A researcher / team"] --> API["🚪 The jobs API"]
    API --> SCH["📅 The GPU scheduler<br/>(gang scheduling, priorities)"]
    SCH --> JOB["⚙️ A training job<br/>2,048 GPUs, 3D parallelism"]
    DS -->|"streaming loads"| JOB
    JOB -->|"sharded checkpoints"| CK[("💾 NVMe → object storage")]
    JOB --> MON["📈 Monitoring:<br/>loss, MFU, GPU health"]
    MON --> CTRL["🔁 The recovery controller:<br/>exclude a node, restart"]
    CTRL --> SCH
    CK --> EVAL["🧪 Automatic evaluation"]
    EVAL --> REG[("📦 The model registry")]
    REG --> SERVE["🚀 Serving"]
    API --> FT["🎛️ The fine-tuning service<br/>(LoRA, a queue of small jobs)"]
    FT --> SCH
```

🗣️ "Key decisions:
- **the data pipeline** prepares versioned tokenized shards;
- **the scheduler** allocates all of a job's GPUs at once (gang scheduling), accounting for topology and priorities;
- **the training job** — 3D parallelism, streaming data loads, sharded asynchronous checkpoints;
- **monitoring and the recovery controller**: a failure → exclude the faulty server → take a spare → continue from the checkpoint;
- **checkpoints are evaluated automatically**, and the best ones go to the registry and to serving;
- **the fine-tuning service** is a separate stream of small, preemptible jobs."

---

## 7. Deep Dive 1: Compute and Memory

> 🎤 "How long will training take, and why doesn't the model fit on one GPU?"

### The 6ND formula

📘 For each training token, the model performs a forward pass (~2N FLOPs) and a backward pass (~4N FLOPs) — ~6N FLOPs per token in total. For N = 70B and D = 2 trillion tokens: **8.4·10²³ FLOPs**.

### MFU

📘 **MFU** (model FLOPs utilization) is the share of a GPU's peak performance actually spent on the model's useful computation. The rest is eaten by communication, waiting for data, and inefficient kernels. At 40% MFU on 2,048 GPUs, training takes ~12 days **without failures**.

### Memory

| Component | Bytes per parameter | For 70B |
|:----------|:--------------------|:--------|
| Weights (BF16) | 2 | 140 GB |
| Gradients (BF16) | 2 | 140 GB |
| Master weights (FP32) | 4 | 280 GB |
| Adam moments (FP32 × 2) | 8 | 560 GB |
| **Total state** | **16** | **~1.12 TB** |
| Activations | depend on the batch size and context length | tens to hundreds of GB |

📘 One GPU has 80 GB. So the state must be **split** across GPUs — hence the kinds of parallelism in the next section. Activations are saved through **recomputation** (activation checkpointing): some intermediate values aren't stored but recomputed during the backward pass.

---

## 8. Deep Dive 2: Parallelism

> 🎤 "How do you spread training across 2,048 GPUs?"

| Kind | What's split | Communication | Where |
|:-----|:-------------|:--------------|:------|
| **Data parallelism** | The data batch across model replicas | An all-reduce of gradients every step | Between groups of servers |
| **ZeRO / FSDP** | Optimizer state, gradients, weights — sharded across replicas | An all-gather of weights, a reduce-scatter of gradients | Together with data parallelism |
| **Tensor** | Each layer across GPUs | On every layer — a lot | **Within a server** (NVLink) |
| **Pipeline** | Layers in stages on different servers | Activations between stages | Between servers |
| **Expert** | MoE experts across GPUs | An all-to-all routing of tokens | MoE models |
| Sequence / context | A long sequence across GPUs | Exchanging parts of attention | Long context |

### Placing it on the topology

```
2,048 GPUs = 256 servers × 8 GPUs
Tensor   = 8  → within a server over NVLink (the "chattiest" link on the fastest channel)
Pipeline = 4  → 4 consecutive servers (neighbors on the network)
Data     = 64 → 64 copies of the pipeline, an all-reduce of gradients over InfiniBand
8 × 4 × 64 = 2,048
```

### The pipeline bubble

📘 In pipeline parallelism, stages wait for each other: while the first stage processes a microbatch, the last one sits idle — **a bubble**. The batch is split into many **microbatches**, with forward and backward passes interleaved, to keep the stages busy. The more microbatches relative to the number of stages, the smaller the bubble's share.

> [!IMPORTANT]
> **Senior+ signal:** tie the kinds of parallelism to **the network topology**: the most intensive communication (tensor) stays within a server over NVLink, pipeline communication goes between neighboring servers, and the data-parallel all-reduce spans the whole network, with computation and communication overlapped.

---

## 9. Deep Dive 3: Failures and Checkpoints

> 🎤 "Across 256 servers something breaks every few hours. How do you avoid losing weeks?"

### The nature of failures

📘 Training is synchronous: one failed GPU stops the entire run. In its Llama 3 report, Meta described hundreds of unplanned interruptions over ~54 days of pretraining, most of them related to hardware (GPUs, memory, the network). At this scale, failures are **the norm**, not the exception.

| Type | Example | Detection |
|:-----|:--------|:----------|
| An explicit failure | A GPU dropped out, a memory error, a server rebooted | A process error, a communication timeout (NCCL) |
| **A straggler** | One GPU overheated and runs slower — the whole synchronous step waits for it | Step-time metrics per rank |
| **Silent data corruption** | A faulty GPU computes incorrectly | Loss spikes, checksum checks, sampled duplicate computation |
| Network problems | A degraded InfiniBand link | Network monitoring, bandwidth tests |

### The checkpoint interval

```
Work lost on a failure ≈ half the interval + the restart time

Young's formula for the optimal interval:
  T ≈ √(2 × checkpoint_cost × MTBF)

Checkpoint cost (the training pause) = 2 min, the whole run's MTBF ≈ 17 h = 1,020 min
  T ≈ √(2 × 2 × 1,020) ≈ √4,080 ≈ 64 min
```

### Fast checkpoints

| Decision | Why |
|:---------|:----|
| **Sharded checkpoints** | Each rank writes its part in parallel — a terabyte in minutes, not hours |
| **Asynchronous writes** | State is copied to CPU memory (seconds), training continues, and the write happens in the background |
| Local NVMe first, then object storage | Fast writes and durable storage |
| Keeping the last few | Rolling back on a loss spike or corruption |
| Saving the data loader's state | Continuing from exactly the same position in the data |

### Fast restarts

| Decision | Why |
|:---------|:----|
| **Spare servers** in reserve | Don't wait for a repair: replace the failed one |
| **Health checks before launch** (burn-in, GPU and network tests) | Don't put faulty servers into a job |
| Automatically excluding a faulty server | The controller marks it and takes it out |
| Loading the checkpoint from neighbors' local disks or a cache | Faster than from object storage |

📘 **Goodput** = (useful training time) / (all allocated time). Losses: work after the last checkpoint, failure detection time, restarts, checkpoint pauses, data stalls.

---

## 10. Deep Dive 4: The Data Pipeline

> 🎤 "How do you prepare trillions of tokens?"

```mermaid
flowchart LR
    S["Sources:<br/>web, code, books,<br/>licensed"] --> L["Language and<br/>format filters"]
    L --> Q["Quality<br/>classifiers"]
    Q --> P["Removing<br/>personal data,<br/>toxic content"]
    P --> D["Dedup:<br/>exact and MinHash"]
    D --> C["Removing overlap<br/>with evaluation sets"]
    C --> T["Tokenization →<br/>shards"]
    T --> M["A weighted mixture<br/>+ a version manifest"]
```

| Decision | Why |
|:---------|:----|
| **Dedup** (exact by hash and approximate via MinHash) | Repeats lower quality and increase memorization (as in [the crawler](../../../02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.md#10-deep-dive-5-content-dedup)) |
| Quality classifiers | Keep useful text, remove junk |
| Removing personal data | Privacy |
| **Removing overlap with evaluation sets** | Otherwise evaluations are inflated — the model "saw the answers" |
| Tokenizing in advance into fixed-size shards | The loader spends no time processing text |
| **Weighted mixtures** (web 60%, code 20%, …) | The data's composition determines the model's abilities |
| **A version manifest** (the list of shards, weights, hashes) | Reproducibility |
| Tracking sources and licenses | The right to use the data |

### The data loader

| Requirement | Solution |
|:------------|:---------|
| GPUs mustn't wait for data | Prefetching and caching shards on NVMe |
| Determinism | The order is set by the seed and the position — recovery after a failure continues from the same place |
| Different ranks get different data | Shards are distributed across data-parallel replicas with no overlap |

---

## 11. Deep Dive 5: Training Stability and Monitoring

> 🎤 "At step 41,200 the loss shot up. What do you do?"

| Problem | Symptoms | Response |
|:--------|:---------|:---------|
| **A loss spike** | A sharp rise in loss, a growing gradient norm | Roll back to a checkpoint before the spike, skip the suspicious batch of data, sometimes lower the learning rate |
| Divergence (NaN) | Infinite values | Roll back, check the data and precision settings |
| **A straggler** | Some ranks' step time exceeds others' | Find and replace the server |
| Data stalls | GPUs wait for the loader | More prefetching, caching |
| Falling MFU | Less useful computation | Profiling: communication, kernels, data |

### What to monitor

| Metric | Why |
|:-------|:----|
| Loss, gradient norm, learning rate | Stability |
| Tokens per second, MFU | Efficiency |
| Step time per rank | Stragglers |
| GPU health: temperature, memory errors, clocks | Predicting failures |
| Goodput | The platform's overall efficiency |
| Evaluations on checkpoints | Model quality as training progresses |

---

## 12. Deep Dive 6: The Fine-Tuning Service

> 🎤 "Product teams need to fine-tune models on their own data. How do you make that a service?"

### Full fine-tuning versus LoRA

| | Full | **LoRA** |
|:-|:-----|:---------|
| What's trained | All weights | Small adapter matrices in the layers (a fraction of a percent of parameters) |
| Memory | As in training (16 B per parameter) | Base weights are frozen → many times less; QLoRA — the base in 4 bits |
| The result | A full copy of the model (140 GB for 70B) | An adapter of megabytes |
| Serving | A separate model per team | **Many adapters on one base model** (see [4E · 01](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md#18-variations-and-follow-up-questions)) |
| When | Deeply changing behavior | Most product tasks |

### The service

| Step | Solution |
|:-----|:---------|
| Validating data | Format, size, duplicates, personal data, leakage into evaluation sets |
| A queue | Jobs by priority and team quotas |
| **Packing** | Small jobs on part of a server (several jobs per server) |
| Preemptibility | Fine-tuning jobs save checkpoints and can be preempted by a large run |
| **Automatic evaluation** | After training — running the team's evaluation set against the base model |
| Rollout | The adapter goes to the registry → multi-adapter serving |

📘 The same service handles preference training (RLHF, DPO): data of "better / worse response" pairs, additional models (a reward model) and more complex pipelines, but the same infrastructure for jobs, checkpoints and evaluation.

---

## 13. Deep Dive 7: Experiments, Reproducibility and Evaluation

| Decision | Why |
|:---------|:----|
| **Every run records**: the code commit, the environment image, the data version, the configuration, the seed | Reproducing the model six months later |
| Tracking metrics by step | Comparing runs |
| **Automatic checkpoint evaluation** | A test suite runs on every Nth checkpoint (see [4E · 06](../06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md)) |
| Lineage | Data → run → checkpoint → model → rollout |
| Small trial runs | Validating a configuration on a small model before the large one |

> [!WARNING]
> Full bit-for-bit reproducibility across thousands of GPUs is nearly unattainable (non-determinism in parallel computation). The goal is **process reproducibility**: the same data, code and configuration produce a model of the same quality.

---

## 14. Deep Dive 8: Scheduling, Priorities and Cost

> 🎤 "How do you share the cluster between two-week pretraining and hundreds of small jobs?"

| Decision | Why |
|:---------|:----|
| **Gang scheduling** | A distributed job starts only once it has all its GPUs at once (covered in detail in problem 4E #11) |
| Topology-aware placement | Tensor and pipeline groups go on neighboring servers |
| **Priority classes** | Pretraining > production fine-tuning > experiments > evaluations |
| **Preemption** | Low-priority jobs stop, after saving a checkpoint, when the GPUs are needed |
| Team quotas | Fairness |
| Filling idle time | Free GPUs get preemptible jobs |
| Tracking GPU-hours by team and job | Cost and budget planning |

📘 Preemption is safe only thanks to **checkpoints**: a job that saved its state continues from the same place. So frequent checkpoints are needed not just for failures but also for flexible scheduling.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| One GPU fails | The whole run stops | Checkpoints, spare servers, automatic restarts |
| Slow checkpoints | Stalls or infrequent checkpoints | Sharded asynchronous writes, NVMe |
| A straggler | The whole step slows down | Per-rank metrics, replacing the server |
| Silent data corruption | Loss spikes, a corrupted model | Monitoring, rollback, sampled checks |
| A loss spike | Lost progress | Rollback, skipping data |
| GPUs wait for data | Low MFU | Prefetching, caching, tokenizing in advance |
| Tensor parallelism across servers | Slow communication | Topology-aware placement |
| Data overlapping evaluation sets | Falsely high quality | Removing the overlap |
| The model can't be reproduced | Lost trust | Versions of code, data, configurations |
| Small jobs block the large run | Idle time | Priorities and preemption |

---

## 16. What Changes at 10x Scale

> 🎤 "20,000 GPUs and a trillion-parameter model?"

| Change | Why |
|:-------|:----|
| **Failures every few tens of minutes** | Checkpoints into neighbors' memory, even faster restarts, training that survives losing nodes |
| **Training across several data centers** | One building's power limits |
| **MoE and expert parallelism** | More parameters at the same compute cost per token |
| **Automatically choosing parallelism** | Too many combinations to tune by hand |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Model parallelism at inference | [Tier 2 · 4E · 01](../01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.md) | Tensor and pipeline |
| Evaluating models | [Tier 2 · 4E · 06](../06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.md) | Evaluating checkpoints |
| Object storage | [Tier 2 · 4C · 01](../../C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.md) | Checkpoints and data |
| Dedup | [Tier 1 · 14](../../../02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.md) | Preparing data |
| Retries and recovery | [13-reliability-patterns](../../../01_Fundamentals/13_Reliability%20patterns/README.md) | Restarting after failures |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **6ND** | An estimate of training FLOPs |
| **MFU** | The share of peak performance spent on useful computation |
| **Goodput** | The share of time that produced useful progress |
| **ZeRO / FSDP** | Sharding the training state across replicas |
| **Tensor, pipeline, expert parallelism** | Ways to split a model |
| **The pipeline bubble** | Idle time in pipeline stages |
| **Activation checkpointing** | Recomputing activations instead of storing them |
| **A sharded asynchronous checkpoint** | Parallel writes in the background |
| **Young's formula** | The optimal checkpoint interval |
| **A straggler** | A slow GPU holding back a synchronous step |
| **Silent data corruption** | Wrong computation without an explicit error |
| **LoRA / QLoRA** | Fine-tuning small adapters |
| **Gang scheduling** | Starting a job only with all its resources at once |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Why not train asynchronously, so failures don't stop everyone?</b></summary>

Asynchronous schemes (each replica updates shared weights without waiting) worsen convergence and quality on large models. The industry uses synchronous training and compensates for failures with fast checkpoints and restarts; hybrid schemes that survive losing some replicas are being researched.
</details>

<details>
<summary><b>How do you choose the model size and the number of tokens?</b></summary>

By scaling laws (e.g. the Chinchilla work showed that for a given compute budget, the number of tokens should grow along with the model size). In practice, models are often "over-trained" on more tokens than is training-optimal, to get a smaller, cheaper-to-serve model of the same quality.
</details>

<details>
<summary><b>How do you store and distribute checkpoints for evaluation?</b></summary>

Checkpoints are written to object storage; evaluation needs only the weights (without the optimizer state) — a separate lightweight copy of them; evaluation jobs load it and run the test suite on separate, low-priority GPUs.
</details>

<details>
<summary><b>What if data must be removed from training (at a rights holder's request)?</b></summary>

Removing it from the dataset and creating a new mixture version is easy; removing it from an already-trained model is hard (retraining or special "unlearning" methods). That's why tracking sources and licenses before training is critical.
</details>

<details>
<summary><b>How do you spread training across clouds or data centers?</b></summary>

Synchronous training needs very fast links between all GPUs, so one job usually lives in one cluster. Independent jobs (different experiments, fine-tuning) are spread across sites, or schemes with infrequent synchronization are used.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Not computing the state's memory | The parallelism plan doesn't work | 16 B per parameter + activations |
| Tensor parallelism across servers | Communication kills the speed | Within a server over NVLink |
| Infrequent checkpoints | Hours of lost work on each failure | An interval via Young's formula |
| Synchronous, single-stream checkpoints | Long pauses | Sharded asynchronous ones |
| No spare servers | Waiting for repairs | A reserve, automatic replacement |
| Ignoring stragglers | The whole run slows down | Per-rank metrics |
| No dedup or cleaning | Worse quality, memorization | Filtering and MinHash |
| Overlap with evaluation sets | Inflated evaluations | Removing the overlap |
| No versions of data and code | Can't reproduce | Manifests and run records |
| A full fine-tune for every team | Expensive to train and serve | LoRA and shared base models |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Estimates: 6ND = 8.4·10²³ FLOPs for a 70B model on 2 trillion tokens; at 40% MFU on 2,048 H100s ≈ 12 days without failures; the state is 16 B/parameter ≈ 1.12 TB → sharding. 3D parallelism placed by topology: tensor 8 within a server (NVLink), pipeline 4 across neighboring servers (microbatches against the bubble), data 64 with ZeRO/FSDP and an all-reduce over InfiniBand; activation checkpointing. Failures are the norm (a failure every few hours across 256 servers): sharded asynchronous checkpoints (CPU → NVMe → object storage) at an interval set by Young's formula (√(2 × 2 min × 17 h) ≈ 1 h), the loader's state, spare servers, health checks, automatic restarts; stragglers and silent corruption caught via per-rank metrics and loss spikes, with rollback. Data: filtering, removing personal data, MinHash dedup, removing overlap with evaluation, tokenizing into shards, mixtures and version manifests, a deterministic loader with prefetching. Fine-tuning — a LoRA service with data validation, packing, preemption, automatic evaluation and adapter rollout. Reproducibility — the commit, image, data, configuration and seed; checkpoints evaluated automatically. Scheduling: topology-aware gang scheduling, priorities, preemption via checkpoints, quotas, tracking GPU-hours; the main metric is goodput.

### Self-check

- [ ] I can compute training FLOPs and time via 6ND and MFU
- [ ] I can compute the training state's memory
- [ ] I can explain the kinds of parallelism and place them on the topology
- [ ] I can explain the pipeline bubble
- [ ] I can list the types of failures and how to detect them
- [ ] I can compute the checkpoint interval via Young's formula
- [ ] I can describe fast checkpoints and fast restarts
- [ ] I can design a data pipeline and dataset versions
- [ ] I can design a LoRA-based fine-tuning service
- [ ] I can describe scheduling with priorities and preemption, and goodput

### Further reading

- Kaplan et al., *Scaling Laws for Neural Language Models* (2020); Hoffmann et al., *Training Compute-Optimal Large Language Models* (Chinchilla, 2022)
- Rajbhandari et al., *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models* (2020)
- Narayanan et al., *Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM* (2021)
- Meta, *The Llama 3 Herd of Models* (2024) — the sections on infrastructure and reliability
- Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models* (2021); Dettmers et al., *QLoRA* (2023)
- Young, *A First Order Approximation to the Optimum Checkpoint Interval* (CACM 1974)
