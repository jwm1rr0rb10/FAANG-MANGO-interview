**English** | [Русский](README.ru.md)

# Tier 2 · 4E · 11. GPU Cluster Orchestration

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** gang scheduling and partial-allocation deadlocks, reservations and backfilling, topology-aware placement, fragmentation, multi-tenancy (guaranteed and borrowable quotas, hierarchical queues, fairness), preemption with checkpoints, sharing GPUs for small jobs (MIG, MPS, time-slicing), training and inference coexisting, node health and maintenance, the scheduler's architecture and utilization metrics
> **Builds on:** [Tier 2 · 4E · 10 Training Platform](../10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md#14-deep-dive-8-scheduling-priorities-and-cost), [Tier 2 · 4E · 09 Inference](../09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md#13-deep-dive-7-scaling-multi-tenancy-and-cost), [08-consensus](../../../01_Fundamentals/08_Consensus/README.md), [Tier 2 · 4C · 02 Coordination](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md), [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md)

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
7. [Deep Dive 1: Gang Scheduling](#7-deep-dive-1-gang-scheduling)
8. [Deep Dive 2: Topology and Fragmentation](#8-deep-dive-2-topology-and-fragmentation)
9. [Deep Dive 3: Multi-Tenancy and Fairness](#9-deep-dive-3-multi-tenancy-and-fairness)
10. [Deep Dive 4: Preemption and Checkpoints](#10-deep-dive-4-preemption-and-checkpoints)
11. [Deep Dive 5: Sharing GPUs for Small Jobs](#11-deep-dive-5-sharing-gpus-for-small-jobs)
12. [Deep Dive 6: Training and Inference in One Cluster](#12-deep-dive-6-training-and-inference-in-one-cluster)
13. [Deep Dive 7: Node Health, Failures and Maintenance](#13-deep-dive-7-node-health-failures-and-maintenance)
14. [Deep Dive 8: The Scheduler's Architecture and Metrics](#14-deep-dive-8-the-schedulers-architecture-and-metrics)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

An ordinary background job scheduler runs independent jobs on a schedule. A GPU cluster is a different problem: resources are **scarce and expensive**, jobs can be **enormous** (thousands of GPUs in one job, all of which must start at the same time), **network placement** determines training speed, and dozens of teams want their share. An idle GPU is a direct loss of money, and poor placement slows a week-long training run by tens of percent.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Distributed resource allocation | Gang scheduling, deadlocks, reservations |
| Accounting for topology | NVLink, racks, the network fabric |
| Packing problems | Fragmentation, bin-packing |
| Fairness | Quotas, borrowing, hierarchical queues |
| Lifecycle management | Preemption, checkpoints, restarts |
| Sharing hardware | MIG, MPS, time-slicing |
| Operations | Node health, maintenance, utilization metrics |

> [!TIP]
> Frame the goal as optimizing three quantities: **utilization** (GPUs aren't idle), **fairness** (teams get their share) and **wait time** for important jobs (large jobs don't starve). They conflict — and each scheduler mechanism chooses a trade-off among them.

---

## 1. Problem Statement

> 🎤 "Design orchestration for a 10,000-GPU cluster (1,250 servers with 8 GPUs each) shared by 50 teams: large training jobs (512 to 4,096 GPUs, weeks), fine-tuning (8–64 GPUs), evaluations and notebooks (1 GPU or a fraction of one), online inference with autoscaling."

**Scenarios:**

```
A pretraining job on 2,048 GPUs waits for a contiguous block to free up in one network zone
Team A is using 500 of its 2,000 GPUs → other teams temporarily take the remaining 1,500
Team A launches a large job → the borrowed GPUs are returned via preemption (after a checkpoint)
A researcher needs 1 GPU for a notebook → gets a slice of a GPU via MIG, without fragmenting training servers
At night inference shrinks → the freed GPUs are taken by preemptible training jobs
A server's InfiniBand link has degraded → it's taken out of service, and the job moves to a spare
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| API and data | 5 min |
| High-level design | 5 min |
| Deep dives | 27 min |
| Wrap-up | 3 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Cluster size? | 10,000 GPUs, 8-GPU servers, an InfiniBand fabric | A multi-level topology |
| Job types? | Large training, fine-tuning, evaluations, notebooks, inference | Different requirements and priorities |
| How many jobs? | ~5,000 per day, from minutes to weeks | A queue, scheduling within seconds |
| Teams? | 50, with quotas | Guaranteed and borrowable quotas |
| Preemption? | Yes, but with a warning for checkpointing | Graceful preemption |
| Different GPUs? | Several generations | Resource types in requests |
| The utilization target? | > 85% allocated and actually busy | Packing, borrowing, filling gaps |
| Inference? | Online services with daily fluctuations | Sharing with training |

### Functional requirements

1. Queues and admitting jobs with a resource request (the number and type of GPUs, topology, priority, preemptibility).
2. Gang scheduling for distributed jobs.
3. Topology-aware placement.
4. Team quotas, borrowing, fair sharing.
5. Preemption with a checkpoint signal and requeuing.
6. Sharing GPUs for small jobs.
7. Tracking node health, taking faulty nodes out, maintenance.
8. Usage accounting per team.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Utilization | > 85% | Idle expensive GPUs |
| Wait time | High-priority jobs start quickly; large ones don't starve | Research and products |
| Fairness | Teams get what's guaranteed | Trust in the platform |
| Decision speed | Seconds | Thousands of jobs per day |
| Scheduler reliability | A scheduler failure doesn't stop running jobs | Jobs run for weeks |

---

## 3. Capacity Estimates

⏱️ 3 min

```
The cluster:      1,250 servers × 8 GPUs = 10,000 GPUs
Jobs:             ~5,000 per day, in bursts (mornings, deadlines)
The distribution: a few enormous jobs (512–4,096 GPUs) occupy half the cluster;
                  thousands of small ones (1–64 GPUs) take the rest

The cost of idle time (illustratively):
  15% idle = 1,500 GPUs × ~$2/h × 8,760 h ≈ $26M per year
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Idle time costs tens of millions | Each percent of utilization matters |
| Enormous jobs coexist with small ones | Reservations, backfilling, protection against fragmentation |
| The number of nodes is hundreds to thousands | A centralized scheduler with full cluster state can cope |
| Jobs run for weeks | Node failures are inevitable — health management is needed |

---

## 4. API

⏱️ 2 min

```yaml
kind: GPUJob
team: research-llm
queue: research-llm/pretraining
priority_class: high                  # high | normal | preemptible
preemptible: false
resources:
  gpu_type: H100
  gpus: 2048
  gpus_per_node: 8                    # whole servers
topology:
  pack: network-pod                   # everything in one network zone
  tensor_group: node                  # groups of 8 on one server
max_runtime: 21d
preemption:
  signal: SIGUSR1                     # the "save a checkpoint" signal
  grace_period: 10m
```

```http
GET  /v1/queues/research-llm            → position in the queue, an estimated start time
GET  /v1/clusters/main/capacity         → free capacity by type and zone, fragmentation
PUT  /v1/teams/research-llm/quota       { guaranteed_gpus: 2000, max_borrow_gpus: 1000 }
```

---

## 5. Data Model

⏱️ 3 min

| Data | Store | Why |
|:-----|:------|:----|
| **The cluster inventory**: servers, GPUs, type, health, topology labels (server, rack, network zone, the fabric's "rail") | A strongly consistent store (etcd / a DB) | The scheduler's decisions |
| **Queues and quotas** (a hierarchy: organization → team → project) | A DB | Fairness |
| **Jobs**: the request, the state (QUEUED → ADMITTED → RUNNING → PREEMPTING → …), the assigned resources | A DB | The lifecycle |
| **Allocations** | A strongly consistent store | No GPU is allocated to two jobs |
| Usage records | An event store → analytics | Accounting GPU-hours per team |
| Node metrics | A TSDB | Health and utilization |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    U["👩‍💻 Teams"] --> API["🚪 The jobs API"]
    API --> ADM["🎫 Admission:<br/>quota checks,<br/>queuing"]
    ADM --> Q[("📋 Hierarchical queues")]
    Q --> SCH["🧠 The scheduler:<br/>queue ordering,<br/>gang + topology,<br/>preemption, backfilling"]
    SCH --> STATE[("📇 Cluster state<br/>inventory, allocations")]
    SCH -->|"assignments"| NA["🖥️ Node agents:<br/>starting containers,<br/>allocating GPUs"]
    NA --> STATE
    HL["🩺 The health service:<br/>checks, draining nodes,<br/>repairs"] --> STATE
    JC["⚙️ Job controllers:<br/>the training operator,<br/>the inference autoscaler"] --> API
    NA -->|"usage"| ACC["💰 GPU-hour accounting"]
```

🗣️ "Key components:
- **admission** checks the quota and puts the job into the right queue;
- **the scheduler** is the heart of the system: it chooses which job to run next (priorities, fairness), finds a placement for **the whole** job at once with topology in mind, plans **preemption** when needed, and **backfills** free slots with short jobs;
- **node agents** start containers and allocate GPUs;
- **the health service** takes faulty servers out of service;
- **job controllers** (the training operator, the inference autoscaler) work on top of the API;
- **accounting** of GPU-hours per team."

---

## 7. Deep Dive 1: Gang Scheduling

> 🎤 "Why can't you start a distributed job as GPUs free up?"

### A partial-allocation deadlock

```
Free: 16 GPUs
Job A: needs 16 GPUs     Job B: needs 16 GPUs

Without gang scheduling:
  A gets 8 GPUs and waits for 8 more
  B gets 8 GPUs and waits for 8 more
  → both hold 8 GPUs and wait forever; 16 GPUs sit idle ❌

With gang scheduling:
  A gets all 16 at once or nothing → A runs, B waits ✅
```

📘 **Gang scheduling** — a job gets **all** its resources at once or gets nothing. Distributed training can't start with part of its GPUs, and holding part of them means blocking them for others.

### Large jobs starving

```
A 2,048-GPU job waits in the queue
Small jobs (8–64 GPUs) constantly grab the GPUs that free up
→ 2,048 free GPUs never appear at the same time — the large job starves
```

### Reservations and backfilling

| Mechanism | How |
|:----------|:----|
| **A reservation** | For a large job at the head of the queue, the scheduler "books" resources: GPUs freeing up in the right zone are no longer handed to other jobs |
| **Backfilling** | While the reservation fills up, a short job can run on the "booked" GPUs if it's **guaranteed to finish** before the reservation is complete (per its declared maximum runtime) |
| Preempting for the reservation | If the wait is too long — preempt preemptible jobs in the right zone |

```
The reservation for job X will be complete by 14:00 (when the last needed GPUs free up)
It's now 12:00, and 300 of the 2,048 booked GPUs are free
Job Y: 64 GPUs, at most 1 h → can run (done by 13:00) ✅
Job Z: 64 GPUs, at most 6 h → can't run (it would delay X) ❌
```

> [!IMPORTANT]
> **Senior+ signal:** show the partial-allocation deadlock, then the problem of large jobs **starving**, and solve it with **reservations + backfilling** based on declared runtimes. It's an HPC scheduling classic, carried over to ML.

---

## 8. Deep Dive 2: Topology and Fragmentation

> 🎤 "A job needs 2,048 GPUs. Does it matter which ones?"

### The hierarchy

```
GPU → server (8 GPUs, NVLink: hundreds of GB/s between GPUs)
    → rack (several servers)
    → a network zone / an InfiniBand fabric "pod" (hundreds of servers at full bandwidth)
    → the whole cluster (between zones — less bandwidth, more hops)
```

| The job's requirement | Placement |
|:----------------------|:----------|
| Tensor parallelism (groups of 8) | A whole server — within NVLink |
| Pipeline parallelism | Neighboring servers (one rack or the closest ones) |
| Data parallelism | One network zone with full bandwidth |
| A small job on 1–4 GPUs | Any server, preferably one already partly occupied |

📘 A job scattered across different network zones can run noticeably slower because of communication (see how parallelism is placed in [the training platform](../10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md#8-deep-dive-2-parallelism)). So the scheduler **scores placement options** by the number of network hops and picks the best.

### Fragmentation

```
1,250 servers, 1,000 GPUs free, but:
  on 400 servers, 2–3 of 8 GPUs are free
→ a job needing whole servers has nowhere to go, even though "1,000 GPUs are free" ❌
```

| Solution | How |
|:---------|:----|
| **Packing small jobs** | Small jobs go first onto already partly occupied servers (best-fit), not onto empty ones |
| **A separate pool for small jobs** | Notebooks and evaluations go on dedicated servers (with MIG), without fragmenting training servers |
| Defragmentation | Preempting or moving small preemptible jobs to free up whole servers |
| A fragmentation metric | How many whole servers and whole zones are actually free |

---

## 9. Deep Dive 3: Multi-Tenancy and Fairness

> 🎤 "50 teams with quotas. How do you share the cluster fairly without leaving GPUs empty?"

### Guaranteed and borrowable quotas

```
Team A: 2,000 GPUs guaranteed, currently using 500
→ 1,500 of "its" GPUs are temporarily used by other teams as PREEMPTIBLE jobs
Team A launches a 1,500-GPU job → the borrowed capacity is returned via preemption
```

| Concept | Meaning |
|:--------|:--------|
| **A guaranteed quota** | A team can always get this much (possibly after preempting other teams' jobs) |
| **Borrowing** | Another team's unused quota is available, but jobs on it are preemptible |
| A borrowing limit | One team doesn't take the whole free cluster |

### Hierarchical queues

```
The organization
 ├─ Research (4,000)
 │    ├─ LLM (2,000)
 │    └─ Computer vision (2,000)
 └─ Products (6,000)
      ├─ Recommendations (3,000)
      └─ Search (3,000)
Unused capacity within "Research" is first shared among its teams, then outward
```

### Fairness over time

| Mechanism | How |
|:----------|:----|
| **Fair share with decay** | A team that used a lot recently gets lower priority in the queue; the history decays over time |
| Dominant Resource Fairness | Fairness across several resources (GPU, CPU, memory) — by each job's "dominant" resource |
| Priority classes | Within a team's quota — its own job priorities |

---

## 10. Deep Dive 4: Preemption and Checkpoints

> 🎤 "512 GPUs must be freed for a high-priority job. Whom do you preempt, and how?"

### When to preempt

| Reason | Example |
|:-------|:--------|
| A high-priority job | Urgent training before a release |
| Reclaiming a quota | The quota's owner launches its jobs |
| A large job's reservation has waited too long | Fighting starvation |
| Maintenance | Updating drivers on a rack |

### Choosing victims

| Criterion | Why |
|:----------|:----|
| Only preemptible classes (and borrowed resources) | Guarantees aren't violated |
| **The least lost work** | Jobs with a recent checkpoint, or ones that just started |
| The fewest jobs | Better to preempt one large job than ten small ones — or vice versa, depending on cost |
| The right topology | Free up exactly the zone where the new job will go |
| Protection against "ping-pong" | A minimum runtime before being preempted again |

### Graceful preemption

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant J as The job (victim)
    participant N as Node agent

    S->>J: A "save a checkpoint" signal (10-min grace period)
    J->>J: An asynchronous checkpoint
    J-->>S: Done (or the deadline passed)
    S->>N: Stop the containers, free the GPUs
    S->>S: The victim job → back into the queue (resumes from the checkpoint)
    S->>N: Start the high-priority job
```

📘 Preemption "costs" the work lost since the last checkpoint plus the restart time. Frequent, fast checkpoints (see [the training platform](../10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md#9-deep-dive-3-failures-and-checkpoints)) make preemption nearly free — which allows aggressively borrowing idle resources.

---

## 11. Deep Dive 5: Sharing GPUs for Small Jobs

> 🎤 "A researcher's notebook needs 10 GB of memory and a little compute. Give it a whole 80 GB GPU?"

| Method | How | Isolation | When |
|:-------|:----|:----------|:-----|
| **MIG** (Multi-Instance GPU) | Hardware partitioning of a GPU (A100/H100) into several instances with their own memory and compute units | ✅ Strong | Notebooks, small inference, evaluations — when predictability is needed |
| **MPS** | Several processes run kernels on one GPU concurrently | ⚠️ Weak (one process's error can affect others) | Trusted processes from one team |
| **Time-slicing** | The GPU is handed to processes in turn | ❌ No memory or performance isolation | Development, not production |

| Decision | Why |
|:---------|:----|
| Requesting fractional GPUs (`gpu: 1g.10gb`) | The user gets exactly what's needed |
| **A separate pool of servers for shared GPUs** | Don't fragment servers needed for large training jobs |
| MIG profiles change rarely (they require reconfiguration) | Plan profiles around demand |
| Idle timeouts for notebooks | A forgotten notebook doesn't hold a GPU for weeks |

---

## 12. Deep Dive 6: Training and Inference in One Cluster

> 🎤 "Inference needs many GPUs by day and few at night. Can the free GPUs be used at night?"

| Approach | Pros | Cons |
|:---------|:-----|:-----|
| Separate clusters | Simple isolation | Inference GPUs sit idle at night |
| **A shared cluster with priorities** ⭐ | At night, inference's free GPUs are taken by preemptible training jobs | Capacity must be returned quickly in the morning |

```
By day:   inference 3,000 GPUs (peak)
At night: inference 1,200 GPUs → 1,800 GPUs available for preemptible training
Morning:  the inference autoscaler requests capacity → training is preempted (with a checkpoint) → inference grows
```

| Decision | Why |
|:---------|:----|
| Inference — the highest priority | User traffic matters more |
| **A warm reserve** for inference | Preemption and startup take minutes — a small buffer covers fast spikes |
| Scaling inference ahead of a forecast | The morning ramp is predictable |
| Preemptible jobs with frequent checkpoints | Minimal losses when capacity is reclaimed |

---

## 13. Deep Dive 7: Node Health, Failures and Maintenance

> 🎤 "Across 10,000 GPUs something breaks every day. How do you manage that?"

### Health checks

| Check | What it catches |
|:------|:----------------|
| GPU driver errors (XID), memory errors (ECC) | Faulty GPUs |
| The state of NVLink and InfiniBand links | Degraded connectivity |
| Temperature, clock speeds | Overheating → stragglers |
| Performance tests (periodic, on free nodes) | Hidden degradation |
| Reports from jobs (communication timeouts on a specific node) | Problems visible only under load |

### The node lifecycle

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Suspect: errors, slow steps
    Suspect --> Draining: confirmed
    Draining --> Repair: jobs have moved
    Repair --> BurnIn: reboot, replacement, firmware
    BurnIn --> Healthy: tests passed
    BurnIn --> Repair: tests failed
```

| Decision | Why |
|:---------|:----|
| **Automatically draining** faulty nodes | Don't hand them to new jobs |
| Notifying the job controller | A distributed job restarts on spare nodes |
| **Burn-in before returning** | Don't put a half-fixed server back into service |
| A pool of spare servers | Fast replacement for large jobs |
| **Scheduled maintenance** (drivers, firmware) | Gradually, rack by rack, with draining and scheduling around long jobs |

---

## 14. Deep Dive 8: The Scheduler's Architecture and Metrics

### Architecture

| Decision | Why |
|:---------|:----|
| **A centralized scheduler** with full cluster state (like Google's Borg) | Gang scheduling and topology decisions need a global view; a thousand-plus nodes is manageable for one scheduler |
| A leader + standby replicas (leader election via consensus) | A scheduler failure doesn't stop the cluster (see [08-consensus](../../../01_Fundamentals/08_Consensus/README.md)) |
| **Running jobs don't depend on the scheduler** | Node agents keep running jobs when it's unavailable |
| The scheduling cycle | Sort the queues → find a placement for each job → commit the allocation atomically |
| Placement heuristics + exact optimization for enormous jobs | Speed versus quality |

### Implementations

| System | Characteristics |
|:-------|:----------------|
| **Slurm** | An HPC classic: gang scheduling, reservations, backfilling, topology |
| **Kubernetes + Kueue / Volcano** | Queues, quotas, gang scheduling on top of Kubernetes |
| Borg / in-house schedulers | Large companies with special requirements |

### Metrics

| Metric | Why it matters |
|:-------|:---------------|
| **The share of allocated GPUs** | How much is handed to jobs |
| **Actual utilization** (GPU compute activity) | An allocated GPU can sit idle (a notebook with no work, a job waiting for data) |
| Wait time by priority class | Fairness and starvation |
| **A fragmentation index** | How many whole servers and zones are available |
| The number of preemptions and lost GPU-hours | The cost of preemption |
| Large jobs' goodput | The overall benefit |
| GPU-hours per team | Accounting and budget planning |

> [!WARNING]
> "95% allocated" doesn't mean "95% used". Notebooks forgotten over the weekend and jobs waiting for data hold GPUs without benefit. You need to measure **actual** utilization and fight idle allocated GPUs (idle timeouts, alerts to owners).

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Partial allocation to two jobs | A deadlock | Gang scheduling |
| A large job never gets resources | Starvation | Reservations, backfilling, preemption |
| Scattered placement | Slow training | Topology awareness |
| Free GPUs are fragmented | Nowhere to place a large job | Best-fit, a separate pool for small jobs, defragmentation |
| A team holds an empty quota | Idle time | Borrowing by preemptible jobs |
| Preemption without warning | Lost work | A signal and a grace period for checkpointing |
| Preemption "ping-pong" | No progress | A minimum runtime |
| The morning inference ramp | User-facing delays | A warm reserve, scaling ahead |
| A faulty node in a job | Failures and slowdowns | Health checks, draining, burn-in |
| The scheduler fails | New jobs don't start | A leader + replicas; running jobs continue |

---

## 16. What Changes at 10x Scale

> 🎤 "100,000 GPUs across several data centers?"

| Change | Why |
|:-------|:----|
| **Cluster federation**: a top-level scheduler distributes jobs across data centers | One scheduler and one fabric can't cover everything |
| Accounting for power and cooling | A data center's power is a constraint |
| **A sharded scheduler** with optimistic concurrency (like Omega) | The scale of decisions |
| Automatic defragmentation and job migration | Fragmentation at enormous scale |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Training parallelism and checkpoints | [Tier 2 · 4E · 10](../10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md) | Placement requirements, cheap preemption |
| Packing models onto GPUs | [Tier 2 · 4E · 09](../09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.md) | MIG, MPS |
| Leader election | [08-consensus](../../../01_Fundamentals/08_Consensus/README.md) | Scheduler fault tolerance |
| A coordination service | [Tier 2 · 4C · 02](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md) | Storing cluster state, leader election |
| Metrics | [16-observability](../../../01_Fundamentals/16_Observability%20basics/README.md) | Utilization, wait times |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Gang scheduling** | All of a job's resources at once, or nothing |
| **A reservation** | Booking resources for a large job in the queue |
| **Backfilling** | Short jobs on booked resources, if they'll finish in time |
| **Topology-aware placement** | NVLink, racks, network zones |
| **Fragmentation** | Free GPUs scattered and unusable for large jobs |
| **Guaranteed and borrowable quotas** | Your own share, and temporary use of others' |
| **Hierarchical queues** | Organization → team → project |
| **Fair share with decay** | Priority based on recent usage |
| **Graceful preemption** | A signal, a checkpoint, then a stop |
| **MIG / MPS / time-slicing** | Ways to share a GPU |
| **Burn-in** | Testing a node before returning it to service |
| **Actual utilization versus allocation** | Handed to a job doesn't mean used |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you estimate a job's start time for the user?</b></summary>

The scheduler simulates the future: from running jobs' declared maximum runtimes and the priority queue, it computes when the resources will be available. The estimate is imprecise (jobs finish early, priority jobs arrive), but it helps with planning.
</details>

<details>
<summary><b>What about jobs that understate their maximum runtime to get backfilled?</b></summary>

Forcibly stop them when the declared time runs out (jobs must save checkpoints), take a team's estimation accuracy into account in future decisions, and where possible predict runtime from the history of similar jobs.
</details>

<details>
<summary><b>How do you support elastic jobs?</b></summary>

A job declares a range (e.g. 256–1,024 GPUs) and can resize on the fly: the scheduler gives it more when resources are free and takes some back when short, without stopping the whole job. It requires support in the training framework.
</details>

<details>
<summary><b>How do you handle different GPU generations?</b></summary>

The GPU type is part of the request; jobs that don't care about the type can list several acceptable ones; quotas are accounted in "normalized" GPUs (weighted by performance), so teams don't fight only over the newest models.
</details>

<details>
<summary><b>How do you organize chargeback between teams?</b></summary>

Account GPU-hours by type and priority (preemptible ones are cheaper), report by team and project, and bill costs internally; this encourages releasing unused resources and using the preemptible class.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Allocating GPUs to a distributed job piece by piece | Deadlocks | Gang scheduling |
| No reservations for large jobs | Starvation | Reservations + backfilling |
| Ignoring topology | Slow training | Placement by NVLink and network zones |
| Small jobs on empty servers | Fragmentation | Best-fit, a separate pool |
| Hard quotas with no borrowing | Idle time | Borrowing by preemptible jobs |
| Preemption without a signal | Lost work | A grace period for checkpointing |
| Time-slicing in production | No isolation | MIG |
| Separate clusters for inference and training | Idle time at night | A shared cluster with priorities |
| Putting a faulty node straight back after repair | Repeated failures | Burn-in |
| Measuring only the share of allocated GPUs | Hidden idle time | Actual utilization |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> A centralized scheduler (a leader with replicas via consensus) with full cluster state; running jobs don't depend on it. Gang scheduling — all of a job's GPUs at once or nothing (otherwise partial-allocation deadlocks); against large jobs starving — reserving resources and backfilling short jobs if they'll finish before the reservation fills, and, after a long wait, preemption. Topology-aware placement: tensor groups on one server (NVLink), pipeline groups on neighboring servers, the job in one network zone; against fragmentation — best-fit for small jobs, a separate MIG pool for notebooks and evaluations, defragmentation. Multi-tenancy: guaranteed quotas + borrowing other teams' idle GPUs with preemptible jobs, hierarchical queues, fair share with decay. Graceful preemption: a signal → a checkpoint within the grace period → a stop → the job back in the queue; choosing victims by the least lost work, with protection against "ping-pong". A cluster shared with inference: free capacity goes to preemptible training at night and is reclaimed in the morning, with a warm reserve. Health: checks (XID, ECC, NVLink, InfiniBand, temperature), draining, repair, burn-in, spare servers, scheduled maintenance rack by rack. Metrics: allocated versus actually used, wait time by priority, fragmentation, preemptions, goodput, GPU-hours per team.

### Self-check

- [ ] I can show a partial-allocation deadlock and explain gang scheduling
- [ ] I can explain large jobs starving, reservations and backfilling
- [ ] I can place a job by topology
- [ ] I can explain fragmentation and the measures against it
- [ ] I can design quotas with borrowing and hierarchical queues
- [ ] I can describe graceful preemption and choosing victims
- [ ] I can compare MIG, MPS and time-slicing
- [ ] I can organize training and inference coexisting
- [ ] I can describe the node lifecycle and maintenance
- [ ] I can name utilization metrics and why "allocated" ≠ "used"

### Further reading

- Verma et al., *Large-scale cluster management at Google with Borg* (EuroSys 2015)
- Schwarzkopf et al., *Omega: flexible, scalable schedulers for large compute clusters* (EuroSys 2013)
- Ghodsi et al., *Dominant Resource Fairness* (NSDI 2011)
- Jeon et al., *Analysis of Large-Scale Multi-Tenant GPU Clusters for DNN Training Workloads* (USENIX ATC 2019)
- Slurm (backfill, topology), Kueue and Volcano, and NVIDIA MIG documentation
- The [Tier 2 · 4E · 10](../10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md) walkthrough
