**English** | [Русский](README.ru.md)

# Tier 3 · 05. A High-Performance Computing Cluster

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** how HPC differs from cloud distributed systems, the MPI model and domain decomposition, strong and weak scaling (Amdahl and Gustafson), a low-latency interconnect (RDMA, kernel bypass, fat-tree and dragonfly topologies, adaptive routing), collective operations and the α–β model, OS noise, a batch scheduler (queues, backfilling, fair-share, topology-aware placement), a parallel file system and burst buffers, failures at scale and checkpoint/restart (Young's formula), the node and software environment (NUMA, pinning, modules, containers), power and cooling, HPC in the cloud
> **Builds on:** [Tier 2 · 4E · 11 GPU Cluster](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#8-deep-dive-2-topology-and-fragmentation), [Tier 2 · 4E · 10 LLM Training](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md#9-deep-dive-3-failures-and-checkpoints), [Tier 2 · 4C · 05 Distributed FS](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/05_Design%20a%20Distributed%20File%20System%20%28GFS%20or%20HDFS%29/README.md), [Tier 2 · 4F · 03 Job Scheduler](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md#12-deep-dive-6-priorities-fairness-and-preemption), [Tier 2 · 4J · 05 Safety-critical](../../03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md)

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
5. [Components and Data](#5-components-and-data)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: The Parallel Model and Scalability](#7-deep-dive-1-the-parallel-model-and-scalability)
8. [Deep Dive 2: The Interconnect](#8-deep-dive-2-the-interconnect)
9. [Deep Dive 3: Collective Operations and Noise](#9-deep-dive-3-collective-operations-and-noise)
10. [Deep Dive 4: The Scheduler and Job Placement](#10-deep-dive-4-the-scheduler-and-job-placement)
11. [Deep Dive 5: The Parallel File System and I/O](#11-deep-dive-5-the-parallel-file-system-and-io)
12. [Deep Dive 6: Failures and Checkpoint/Restart](#12-deep-dive-6-failures-and-checkpointrestart)
13. [Deep Dive 7: The Node and the Software Environment](#13-deep-dive-7-the-node-and-the-software-environment)
14. [Deep Dive 8: Power, Multi-Tenancy and the Cloud](#14-deep-dive-8-power-multi-tenancy-and-the-cloud)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Almost every problem so far has been about **throughput of independent requests**: a million users, each request living on its own, a server failure being a minor event. HPC (high-performance computing) is the opposite world: **one job** (simulating weather, fusion, the aerodynamics of a wing) runs on **thousands of nodes at once**, and the nodes constantly exchange data. The job runs at the speed of **its slowest node**, and the failure of **any** node stops the whole job.

Hence different priorities:
- **network latency in microseconds** matters more than per-request throughput;
- **synchrony**: every process takes a step, exchanges data, takes the next step — jitter on one slows everyone;
- **failures** are not handled by replication but survived via **checkpoints**;
- the **scheduler** hands one job thousands of nodes at once and must keep the cluster 90%+ busy, because it costs hundreds of millions.

This is a problem in **the engineering physics of computation**: latency, bandwidth, scalability and the probability of failure at scale.

| What is being tested | Where it shows up in the problem |
|:---------------------|:---------------------------------|
| Understanding tightly coupled computation | MPI, synchronous steps |
| Scaling laws | Amdahl, Gustafson, strong and weak |
| Low-latency networks | RDMA, topologies, collectives |
| Scheduling an expensive resource | Backfilling, fair-share, topology |
| I/O at scale | Parallel FS, burst buffer |
| Reliability through recovery | Checkpoint/restart, Young's formula |
| Efficiency and power | Utilization, PUE, power capping |

> [!TIP]
> A good opening: "In HPC one job occupies thousands of nodes and runs at the speed of the slowest. So I design for three things: **a network with microsecond latency and high bandwidth** for exchanges between steps, **a scheduler** that packs large jobs without idle time, and **checkpoint/restart**, because with thousands of nodes a failure happens every few hours."

---

## 1. Problem Statement

> 🎤 "Design an HPC cluster for a research centre: climate modelling, fluid dynamics, molecular dynamics, and some ML training. Hundreds of user groups. You need compute, network, storage, scheduling and reliability."

**Scenarios:**

```
A climate model on 4,000 nodes runs for 48 hours, exchanging boundaries with neighbours every ~10 ms step
Hundreds of small jobs on 1–16 nodes (parameter sweeps) fill the gaps between large ones
A node dies at hour 30 of a large job → restart from a checkpoint, < 1 h lost
A thousand processes write a 1.3 PB checkpoint at once → the burst buffer absorbs it in ~30 s
Group A has used up its quarterly hours quota → its jobs sit lower in the queue but are not forbidden
In summer cooling is at its limit → the cluster's power is capped without stopping jobs
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 5 min |
| Interfaces and components | 3 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Scale? | ~5,000 nodes: 2 CPUs of 64 cores, 512 GB, some nodes with 4 GPUs | Network and scheduling for thousands of nodes |
| Job profile? | Large MPI jobs on thousands of nodes + many small ones | Backfilling, packing |
| Latency sensitivity? | Exchanges every few milliseconds, small messages | An interconnect with ~1–2 µs |
| Storage? | Tens of PB, checkpoints up to a petabyte | A parallel FS, a burst buffer |
| Job duration? | Minutes to 48 hours (the limit) | Checkpoint/restart is mandatory |
| Users? | Hundreds of groups with hour quotas | Fair-share, accounting |
| Power budget? | ~15 MW | Power capping, cooling |
| Cloud? | Own hardware, bursts to the cloud | A hybrid option |

### Functional requirements

1. A batch queue: submitting, scheduling, running and accounting for jobs.
2. Allocating thousands of nodes to one job at once, topology-aware.
3. A high-speed network for MPI and collective operations.
4. A parallel FS for shared data and checkpoints.
5. Checkpoint/restart and handling node failures.
6. A software environment: compilers, MPI, libraries, containers.
7. Quotas, priorities, usage reports.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Utilization | > 90% of node-hours | The cluster is very expensive |
| MPI latency | ~1–2 µs per small message | Frequent synchronization |
| Bandwidth | 200–400 Gbit/s per node | Large exchanges |
| Scaling efficiency | > 70–80% on thousands of nodes for well-written codes | The point of the cluster |
| Loss on failure | < 1 h of computation | Checkpoints |
| I/O | A ~1 PB checkpoint within a minute | Otherwise checkpointing eats the time |

---

## 3. Capacity Estimates

⏱️ 5 min

```
Nodes:             5,000 × (128 cores, 512 GB) → 640k cores, 2.5 PB of RAM

Reliability:       MTBF of one node ~5 years ≈ 43,800 h
                   cluster MTBF ≈ 43,800 / 5,000 ≈ 8.8 h
                   a job on every node for 24 h → ~2.7 failures expected
                   → without checkpoints large jobs almost never finish

Checkpoint:        50% of every node's memory → ~1.3 PB
                   to the FS at 10 TB/s → ~128 s
                   to a burst buffer at 50 TB/s → ~26 s

Interval (Young's formula): τ ≈ √(2 × δ × M)
                   δ = 128 s, M = 8.8 h → τ ≈ 47 min, overhead ≈ 9%
                   δ = 26 s → τ ≈ 21 min, overhead ≈ 4%
                   → fast checkpoint I/O = less loss

Allreduce of 1 GB on 5,000 nodes at 25 GB/s per node (200 Gbit/s), 2 µs latency:
                   ring: bandwidth part ≈ 2 × 1 GB / 25 GB/s ≈ 80 ms,
                         latency part ≈ 2 × 5,000 × 2 µs ≈ 20 ms
                   a tree for small messages: ~2 × log₂(5,000) × 2 µs ≈ 50 µs
                   → the algorithm depends on message size

Amdahl:            0.1% serial fraction → maximum speedup on 5,000 nodes ≈ 833×, not 5,000×

Power:             5,000 nodes × ~2.5 kW (including GPU nodes) ≈ 12.5 MW + cooling (PUE ~1.1) ≈ 14 MW
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A failure every ~9 h | Checkpoint/restart, fast I/O |
| Petabyte-sized checkpoints | A burst buffer, parallel writes |
| Microseconds matter | RDMA, kernel bypass, low-latency switches |
| Collectives depend on message size | Different algorithms, offload to the network |
| The serial fraction kills scaling | Profiling, weak scaling |
| Megawatts | Power capping, liquid cooling |

---

## 4. Interfaces

⏱️ 2 min

```bash
#!/bin/bash
#SBATCH --job-name=climate-run
#SBATCH --nodes=4000
#SBATCH --ntasks-per-node=128
#SBATCH --time=48:00:00
#SBATCH --account=climate-group
#SBATCH --switches=8@00:30:00        # at most 8 switch groups, wait up to 30 min for that
#SBATCH --signal=USR1@600            # a signal 10 min before the limit — time to write a checkpoint
srun ./model --restart-from=$CKPT_DIR/latest
```

| Interface | What | Properties |
|:----------|:-----|:-----------|
| User → scheduler | sbatch / srun / squeue / sacct | A batch model, a time estimate |
| Scheduler → nodes | Launching processes, allocating resources, cgroups | Simultaneous start on thousands of nodes |
| Process ↔ process | MPI over RDMA | Microseconds |
| Processes → FS | POSIX / MPI-IO / libraries (HDF5) | Parallel writes |
| Monitoring → scheduler | Node health | Taking sick nodes out of service |

---

## 5. Components and Data

⏱️ 3 min

| Component | What | Why |
|:----------|:-----|:----|
| Compute nodes | CPUs, some with GPUs, a minimal OS | Computation without interference |
| Interconnect | InfiniBand / Slingshot, fat-tree or dragonfly | Low latency, high bandwidth |
| Management network | Separate Ethernet | Booting, monitoring, does not interfere with MPI |
| Login nodes | SSH, compiling, submitting jobs | Users stay off compute nodes |
| Scheduler (Slurm) | Controller + backup, accounting database | Queues, allocation, accounting |
| Parallel FS (Lustre / GPFS) | Metadata servers, data servers and targets | Shared data and checkpoints |
| Burst buffer | An NVMe tier close to compute | Fast checkpoints |
| Archive | Tape / object storage | Long-term retention of results |
| Monitoring | Node, network and power metrics | Health, efficiency |

| Data | Where |
|:-----|:------|
| Home directories, code | A small reliable FS with backups |
| Working space (scratch) | The parallel FS, no backups, purged by age |
| Checkpoints | Burst buffer → parallel FS |
| Results to keep | The archive |
| Usage accounting | The scheduler's database |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    U["👤 Users"] --> LOGIN["Login nodes<br/>compiling,<br/>submitting jobs"]
    LOGIN --> SCHED["⏱️ Scheduler<br/>queues, backfilling,<br/>fair-share, topology"]
    SCHED --> CN["🖥️ Compute nodes<br/>5,000, CPU and GPU"]
    CN ---|"MPI, RDMA<br/>~1–2 µs"| NET["🔀 Interconnect<br/>fat-tree / dragonfly"]
    CN --> BB["⚡ Burst buffer<br/>NVMe"]
    BB --> PFS["🗄️ Parallel FS<br/>metadata + data targets"]
    CN --> PFS
    PFS --> ARCH["📼 Archive"]
    MON["📊 Health and<br/>power monitoring"] --> SCHED
    MON -.-> CN
```

🗣️ "The key decisions:
- **compute nodes** are isolated from users: they only compute, the OS is minimal, and background processes are reduced to zero;
- the **interconnect** is a separate RDMA network: data moves memory to memory without the kernel, at ~1–2 µs latency;
- the **scheduler** gives one job thousands of nodes, packs small jobs into the gaps (backfilling), and accounts for quotas and network topology;
- **storage is tiered**: an NVMe burst buffer for fast checkpoints, a parallel FS for working data, an archive for long-term retention;
- **monitoring** takes sick nodes out before they bring down a large job."

---

## 7. Deep Dive 1: The Parallel Model and Scalability

> 🎤 "How does one job use 4,000 nodes?"

### MPI and domain decomposition

Most scientific codes are **SPMD** (single program, multiple data): one program is launched as hundreds of thousands of processes (ranks), each responsible for its own piece of the problem.

```
A climate model: an atmosphere grid of 10,000 × 5,000 × 100 cells
  split into 512,000 blocks → each rank computes its own block
  every time step:
    1. compute the physics in its block (local, lots of computation)
    2. exchange the "halo" — boundary cells — with neighbours (point to point, MPI_Send/Recv)
    3. occasionally — a global operation (total energy, maximum velocity for the time step) — allreduce
```

📘 **The ratio of computation to communication.** A block with side n holds n³ cells (volume — computation) but exchanges n² boundary cells (surface — network). The bigger the block per rank, the better the ratio. With very fine decomposition the blocks are small, the surface is relatively larger, and the network starts to dominate — scaling stops.

### Strong and weak scaling

| Kind | What is fixed | Question | Law |
|:-----|:--------------|:---------|:----|
| **Strong** | Problem size | How much faster on N nodes? | Amdahl: S = 1 / (s + (1 − s)/N) |
| **Weak** | Size per node | Can you solve an N times larger problem in the same time? | Gustafson: S = s + (1 − s) × N |

From the estimates: a 0.1% serial fraction (I/O on one rank, initialization, global synchronization) caps strong speedup at ~833× on 5,000 nodes. So large jobs usually scale **weakly**: more nodes → a finer grid and a more accurate model, rather than the same model faster.

> [!IMPORTANT]
> Senior+ signal: assess efficiency, not just speedup. Efficiency = speedup / N. If a job on 4,000 nodes runs only 1.5× faster than on 2,000, half the nodes are effectively idle, and the scheduler is better off giving it 2,000 and the rest to another job.

### Hybrid parallelism

Within a node — threads (OpenMP) or GPUs (CUDA); across nodes — MPI. Fewer MPI ranks → fewer messages and less memory for buffers.

---

## 8. Deep Dive 2: The Interconnect

> 🎤 "Why not use ordinary Ethernet and TCP, as in a data centre?"

### Where time goes in the ordinary stack

| Source | TCP/IP through the kernel | RDMA |
|:-------|:--------------------------|:-----|
| System calls and copies | Yes, several copies | No — the NIC writes straight into the process's memory |
| Kernel processing | Yes | No (kernel bypass) |
| Small-message latency | ~10–50 µs | ~1–2 µs |
| CPU load | Significant | Almost zero |

**RDMA** (remote direct memory access) — the NIC reads and writes a remote node's memory without involving its CPU. Technologies: InfiniBand, HPE Slingshot, RoCE (RDMA over Ethernet, which requires a lossless network).

📘 **Why microseconds matter.** If a model step is 10 ms of computation and 3 exchanges of 20 µs, the network is 0.6% of the time. With TCP at 50 µs plus jitter it is 1.5% plus unpredictable tails. For a code with thousands of small synchronizations per step, the difference is a multiple. Plus bandwidth: each node needs 200–400 Gbit/s so large exchanges do not stall.

### Topologies

| Topology | How | Pros | Cons |
|:---------|:----|:-----|:-----|
| **Fat-tree (Clos)** | A multi-level tree whose bandwidth grows towards the root | Full bisection bandwidth, predictable | Many switches and cables, expensive at scale |
| **Dragonfly** | Groups with an all-to-all local network, groups connected directly by global links | A small diameter (≤ 3 hops), fewer expensive optical cables | Needs adaptive routing, sensitive to uneven traffic |
| **Torus (3D/5D/6D)** | Nodes in a lattice with neighbours | Excellent for neighbour exchanges | A large diameter, poor for all-to-all |

### Routing and congestion

- **Adaptive routing**: packets take less loaded paths rather than one fixed path.
- **Congestion control**: one job with heavy all-to-all traffic must not "flood" its neighbours' network.
- **Job isolation**: placing a job within a few switch groups reduces mutual interference (§10).

> [!TIP]
> Compare with a [GPU cluster for training](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#8-deep-dive-2-topology-and-fragmentation): RDMA and topology-aware placement there too, but large gradient allreduces dominate. Classic HPC has more small neighbour exchanges, so latency matters more.

---

## 9. Deep Dive 3: Collective Operations and Noise

> 🎤 "How do you do an allreduce over 500k processes?"

### The α–β model

The time to send a message of size m: **T = α + m/β**, where α is the latency (startup cost) and β the bandwidth.

| Allreduce algorithm | Time (P processes, data S) | When |
|:--------------------|:---------------------------|:-----|
| **Tree / recursive doubling** | ~2 log₂P × α + 2 log₂P × S/β | Small messages: latency dominates |
| **Ring** | ~2(P − 1) × α + 2 × S/β | Large ones: bandwidth-optimal, but the latency part grows with P |
| **Hierarchical** | Within the node → across nodes → back | Almost always in practice |

From the estimates: for 1 GB, a ring takes ~80 ms of transfer and ~20 ms of latency; for 8 bytes (one sum), a tree takes ~50 µs. MPI libraries choose the algorithm by message size and process count.

### Offloading to the network

Switches can perform the reduction themselves (for example, SHARP in InfiniBand): data is summed on its way up the switch tree. Latency and node load drop, because the data crosses the network once.

### OS noise and jitter

📘 **Why a background process on one node slows the whole job.** Before a collective, every rank waits for the slowest. If a monitoring daemon wakes up for 1 ms once a second on every node, then with 5,000 nodes nearly every step has at least one delayed node. One node's delays become everyone's delay — the same effect as the [fan-out tail](../01_Design%20Google%20Search%20%28full%20engine%29/README.md#10-deep-dive-4-sharding-and-serving-a-query) in search.

Fighting noise:
- a minimal OS on compute nodes, no extra daemons;
- dedicated cores for the OS and housekeeping (core specialization), the rest for the job only;
- synchronizing background activity (all nodes do it at the same time rather than at random);
- NIC interrupts pinned to housekeeping cores.

---

## 10. Deep Dive 4: The Scheduler and Job Placement

> 🎤 "The queue has a 4,000-node job and hundreds of small ones. How do you keep utilization at 90%+?"

### The batch model

A user submits a job with a **node count and a time estimate**. The scheduler decides when and where to run it. Nodes are allocated **exclusively** (usually) — no neighbours on the same node, so there is no interference.

### The problem of large jobs

To start a 4,000-node job, 4,000 nodes must be free **at the same time**. If you simply wait, nodes sit idle for hours until the last jobs finish.

### Backfilling

```mermaid
flowchart LR
    subgraph T["Time →"]
        A["Now: 1,500 nodes free"]
        B["In 3 h another 2,500 free up<br/>→ reservation for the 4,000-node job"]
    end
    Q1["4,000-node job<br/>(first in the queue)"] -->|"reservation at +3 h"| B
    Q2["200-node job, 2 h"] -->|"fits before the reservation"| A
    Q3["1,000-node job, 5 h"] -.->|"does not fit:<br/>would delay the reservation"| X["Waits"]
```

- The scheduler **reserves** a start time for the first large job (when enough nodes will be free).
- Small jobs that **finish before the reservation** run on the idle nodes right now.
- **Conservative backfilling**: delay no reserved job; **EASY**: delay only the first one.

📘 **Why the user's time estimate matters.** Backfilling works from the declared time limit. Users often set the maximum "just in case" — then small jobs look long and do not fit the gaps. Incentives: jobs with smaller limits get an advantage in backfilling; statistics show users the real run times of their jobs.

### Priority and fair-share

```
priority = w₁ × age + w₂ × fair-share + w₃ × size + w₄ × QOS
fair-share: the more a group has used relative to its share, the lower its priority (decaying over time)
```

- Group quotas are shares of the cluster and/or a node-hour budget per period.
- Overspending does not forbid running, it lowers priority: free nodes must not sit idle ([fairness](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md#12-deep-dive-6-priorities-fairness-and-preemption)).
- QOS: "urgent" jobs (say, an operational weather forecast) with a guaranteed start.

### Topology-aware placement

A job is best placed **compactly**: in the fewest switch groups (dragonfly) or under the fewest top-level switches (fat-tree). Fewer hops, less interference from other jobs. The trade-off: wait for a compact placement (`--switches=8@00:30:00`) or start scattered now.

### Preemption

In HPC preemption is rare and expensive (a job loses progress since its last checkpoint). It is used for urgent jobs or in "preemptible" queues at a lower price — like [preemption in a GPU cluster](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#10-deep-dive-4-preemption-and-checkpoints).

---

## 11. Deep Dive 5: The Parallel File System and I/O

> 🎤 "A hundred thousand processes write at once. How do you keep storage from falling over?"

### Structure (like Lustre)

| Component | Role |
|:----------|:-----|
| **Metadata servers (MDS/MDT)** | The namespace, permissions, file layout |
| **Object servers (OSS/OST)** | Store file data in stripes |
| **Client on the nodes** | Gets a file's layout from the MDS, then reads/writes directly to the OSSs in parallel |

**Striping**: a file is split into stripes spread across many OSTs. A large file is written to every server at once — bandwidth adds up. It resembles a [distributed FS](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/05_Design%20a%20Distributed%20File%20System%20%28GFS%20or%20HDFS%29/README.md), but with POSIX semantics and optimized for many clients writing one file in parallel.

### The bottleneck — metadata

```
100,000 ranks × open/create of their own file at the same moment = 100k metadata operations
→ the metadata server becomes the bottleneck, latency for the whole cluster, including other people's jobs
```

| Write pattern | How | Problem |
|:--------------|:----|:--------|
| **N–N** (a file per process) | 100k files | Metadata load, millions of small files |
| **N–1** (a shared file) | Everyone writes into one file at their own offsets | Contention for stripe locks |
| **N–M** (aggregators) | Some processes gather data and write M files | A compromise — usually the best |

Collective **MPI-IO** and libraries (HDF5, ADIOS) implement aggregation automatically: data is gathered at aggregators and written in large aligned blocks.

### The burst buffer

A tier of NVMe drives next to the compute nodes (in the nodes or on separate servers on the same network):
- a checkpoint is written to the burst buffer several times faster (from the estimates: ~26 s versus ~128 s);
- the job carries on computing right away;
- data is **drained asynchronously** to the parallel FS while computation continues;
- before a job starts, its input data can be pre-loaded into the burst buffer (stage-in), and results unloaded afterwards (stage-out).

> [!WARNING]
> A classic HPC incident — one job with millions of small files (`ls` in a directory with a million files, each rank logging to its own file) overloads the metadata server, and the **whole** FS slows down for every user. Defences: quotas on file counts, monitoring metadata operations per job, multiple metadata servers, user education.

---

## 12. Deep Dive 6: Failures and Checkpoint/Restart

> 🎤 "The cluster loses a node every 9 hours. How does a 48-hour job finish?"

### Why not replication

On the web, a server failure is handled by a replica. In an MPI job every rank holds the **unique** state of its piece of the model in memory, and all ranks depend on each other at every step. Duplicating computation means doubling the cluster's cost. So the standard is **checkpoints**: periodically save state, and on failure restart the job from the latest one.

### The checkpoint interval

📘 **Young's formula.** Checkpoint too often and time goes into writing. Too rarely and a failure loses a lot of computation. The optimum is **τ ≈ √(2δM)**, where δ is the write time and M the mean time between failures (Daly's refinement accounts for restart time). From the estimates: with δ = 128 s and M = 8.8 h — every ~47 min, ~9% overhead; speeding the write up to 26 s (burst buffer) — every ~21 min, ~4%.

### Checkpoint levels

| Level | Where | Survives | Speed |
|:------|:------|:---------|:------|
| 1 | The node's local memory / NVMe | A software crash of a process | Very fast |
| 2 | A copy on a neighbouring node (or erasure coding across a group) | Loss of one node | Fast |
| 3 | Burst buffer | Loss of several nodes | Fast |
| 4 | Parallel FS | Loss of a rack or the burst buffer | Slower |

Frequent cheap levels + rare expensive ones (multi-level checkpoint libraries such as SCR).

### Application-level vs system-level

| Approach | How | Pros | Cons |
|:---------|:----|:-----|:-----|
| **Application-level** | The code saves the data it needs (the model fields) | Small, portable checkpoints | Must be written into each code |
| **System-level** (a whole-process snapshot) | A tool saves the process's entire memory | Transparent | Huge, fragile with RDMA networks and GPUs |

In practice — application-level.

### Handling a failure

```mermaid
sequenceDiagram
    participant N as Node 1734
    participant MON as Monitoring
    participant S as Scheduler
    participant J as Job
    N->>MON: ECC memory errors rising
    MON->>S: Mark the node "drain after the job"
    Note over N: 2 h later the node crashes
    J->>S: The rank on node 1734 is not responding, the job ended
    S->>S: Exclude node 1734
    S->>J: Restart from the latest checkpoint<br/>on the same nodes + a spare
```

- **Health checks** before a job starts (memory, network, GPU, FS) — do not start on a sick node.
- **Failure prediction** from symptoms (rising correctable memory errors, temperature) — drain the node early.
- **Spare nodes** in the allocation: the job restarts immediately without queueing again.
- **Automatic restart**: the job script finds the latest complete checkpoint.

> [!IMPORTANT]
> Senior+ signal: check checkpoint **integrity** (checksums, a "write complete" marker). A failure during a checkpoint write leaves a partial file — restarting from it is worse than from the previous one. Keep at least the last two.

---

## 13. Deep Dive 7: The Node and the Software Environment

### The node

| Topic | What to do |
|:------|:-----------|
| **NUMA** | Memory is closer to one socket. Processes and their memory are bound to their NUMA domain, otherwise accesses to "remote" memory are slower |
| **Pinning** | Rank → fixed cores, so the OS does not migrate it and lose its caches |
| **Huge pages** | Fewer TLB misses for large arrays, needed for RDMA memory registration |
| **GPUs** | GPU nodes with direct GPU–GPU and GPU–network links (GPUDirect RDMA) — data goes from GPU memory to the network without a copy through CPU memory |
| **NICs** | Next to the corresponding socket / GPU |

### The software environment

Hundreds of groups want different compilers, MPI versions and libraries (BLAS, FFT, PETSc), all optimized for the specific hardware.

| Tool | Why |
|:-----|:----|
| **Environment modules** (Lmod) | `module load gcc/13 openmpi/5` — choosing versions without conflicts |
| **Spack / EasyBuild** | Building thousands of packages with dependencies and CPU-specific optimization |
| **HPC containers** (Apptainer/Singularity) | Portability, no root, work with the host's MPI and GPUs |
| **Performance tools** | Profilers, MPI tracing — find out where scalability is lost |

> [!WARNING]
> A container with "its own" MPI built without support for the cluster's network will run over TCP — tens of times slower. HPC containers must use the host's MPI and network drivers (a compatible ABI or bind-mounting the libraries).

---

## 14. Deep Dive 8: Power, Multi-Tenancy and the Cloud

### Power and cooling

| Measure | Why |
|:--------|:----|
| **Liquid cooling** (direct-to-chip) | 50–100+ kW per rack, PUE ~1.05–1.1 |
| **Power capping** | The scheduler keeps total power below the limit: it caps frequencies or defers jobs |
| **Energy accounting** | Energy reports per job and group |
| **Per-job frequencies** | Memory-bound jobs lose no speed at a lower CPU frequency but save energy |

### Multi-tenancy and security

- Nodes are allocated to jobs exclusively and scrubbed afterwards (memory, local disks, GPUs).
- Data isolation — FS permissions and projects; classified projects — separate cluster partitions.
- The management network is separate from the job network; login nodes are the only external access point (MFA).
- Account for everything: node-hours, GPU-hours, energy, storage — per group and project.

### HPC in the cloud

| | Own hardware | Cloud |
|:-|:-------------|:------|
| Cost at high utilization | Lower | Higher |
| Elasticity and bursts | No | Yes |
| Interconnect | The best available | Special networks (EFA and equivalents) within placement groups, usually at smaller scale |
| New hardware | Every 5 years | Immediately |

🗣️ "A **hybrid** makes sense: steady load on our own cluster at 90% utilization; bursts and jobs that are loosely coupled across nodes (parameter sweeps, ensembles) go to the cloud. Tightly coupled jobs on thousands of nodes in the cloud are limited by network quality and the availability of large amounts of capacity at once."

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we defend |
|:---------|:-------------|:--------------|
| A node failure in a 4,000-node job | The job crashes | Checkpoints, spare nodes, automatic restart |
| Checkpoints are too slow | Overhead > 10% | Burst buffer, multi-level checkpoints |
| A partial checkpoint | Restart from corrupted data | Checksums, keep the last two |
| OS noise | Scaling breaks | Minimal OS, dedicated cores |
| A million small files | The FS slows for everyone | File-count quotas, aggregated I/O |
| A large job waits forever | Idle nodes or starvation | Reservation + backfilling |
| Inflated time estimates | Backfilling does not work | Incentives, statistics |
| Scattered placement | Network interference, slower | Topology-aware placement |
| One job congests the network | Neighbours slow down | Adaptive routing, isolation |
| A container with MPI over TCP | Many times slower | The host's MPI and drivers |
| Exceeding the power budget | Shutdown or overheating | Power capping in the scheduler |
| The scheduler controller fails | No new jobs can start | A backup controller; running jobs continue |

---

## 16. What Changes at 10x Scale

> 🎤 "An exascale machine: 50,000 nodes?"

| Change | Why |
|:-------|:----|
| Cluster MTBF ~1 h → checkpoints into neighbours' memory, failure-tolerant algorithms | Failures are constant |
| Even more collective offload to the network | The latency part grows with node count |
| Dragonfly with adaptive routing instead of a full fat-tree | The cost of cables and switches |
| Tiered storage, on-the-fly I/O (in situ analysis instead of writing everything) | Data cannot be written fast enough |
| Power capping as a primary scheduling resource | 30+ MW |
| GPUs and accelerators dominate | Energy efficiency of computation |

---

## 17. Key Concepts and New Terms

### What is applied

| Concept | Where it is covered | How it is applied here |
|:--------|:--------------------|:-----------------------|
| Gang scheduling, topology, preemption | [Tier 2 · 4E · 11](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md) | Scheduling and placement |
| Training checkpoints, failures | [Tier 2 · 4E · 10](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md) | Checkpoint/restart |
| Distributed FS | [Tier 2 · 4C · 05](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/05_Design%20a%20Distributed%20File%20System%20%28GFS%20or%20HDFS%29/README.md) | The parallel FS |
| Priorities and fairness | [Tier 2 · 4F · 03](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md) | Fair-share |
| Fan-out tail latency | [Tier 3 · 01](../01_Design%20Google%20Search%20%28full%20engine%29/README.md) | OS noise |
| Determinism and real time | [Tier 2 · 4J · 05](../../03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.md) | Node predictability |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **MPI, rank, SPMD** | The model of a parallel program made of many processes |
| **Domain decomposition, halo** | Splitting the grid and exchanging boundaries |
| **Strong / weak scaling** | The same problem faster / a bigger problem in the same time |
| **Amdahl's and Gustafson's laws** | Limits on speedup |
| **RDMA, kernel bypass** | Direct access to a remote node's memory |
| **Fat-tree, dragonfly, torus** | Interconnect topologies |
| **The α–β model** | Latency + size/bandwidth |
| **Allreduce: ring, tree** | Collective reduction algorithms |
| **OS noise** | Background activity that slows synchronous jobs |
| **Backfilling** | Running small jobs in the gaps without delaying large ones |
| **Fair-share** | Priority based on the share already used |
| **Striping** | Splitting a file across many servers |
| **Burst buffer** | A fast NVMe tier for checkpoints |
| **Checkpoint/restart, Young's formula** | Saving state and the optimal interval |
| **NUMA, pinning** | Memory and core locality |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How is an HPC cluster different from a Kubernetes cluster?</b></summary>

Kubernetes is optimized for long-lived independent services and elasticity; HPC for tightly coupled batch jobs that need thousands of nodes at once, exclusively and topology-aware. In Kubernetes a pod failure is normal and handled by replicas; in HPC a node failure stops the job. The two are converging: gang scheduling and RDMA in Kubernetes for ML.
</details>

<details>
<summary><b>How do you run an ensemble of 10,000 small independent simulations?</b></summary>

Not as separate jobs in the scheduler (10,000 entries would overload it) but as a job array or "pipeline" jobs: one job on N nodes with a manager inside that hands out simulations. Such jobs can also be sent to the cloud.
</details>

<details>
<summary><b>Why do GPU nodes matter so much now?</b></summary>

Better compute per watt for dense linear algebra, which is common in both science and ML. The price is rewriting codes and an even bigger role for the network: GPUs compute faster, so the share of time spent on exchanges grows.
</details>

<details>
<summary><b>How do you ensure scientific results are reproducible?</b></summary>

Pinned software versions (modules, containers, Spack environments), recording job parameters and versions, deterministic algorithms where possible (the order of summation in reductions affects floating-point results), keeping the input data and checksums.
</details>

<details>
<summary><b>What do you do with a job that scales poorly?</b></summary>

Profile it: where does time go — computation, exchanges, waiting, I/O. Typical causes: a serial part, load imbalance between ranks, frequent small global synchronizations, I/O on one rank. The scheduler should give it as many nodes as keep efficiency acceptable.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it is bad | ✅ How to do it right |
|:----------|:--------------|:---------------------|
| TCP/Ethernet for MPI | Latency 10–50× higher | An RDMA interconnect |
| Expecting linear speedup | Amdahl | Weak scaling, measure efficiency |
| Replication for fault tolerance | Doubles the cost | Checkpoint/restart |
| Checkpoints "once a day" | A failure every ~9 h | Young's formula |
| Writing checkpoints straight to the FS | Slow | A burst buffer, levels |
| A file per rank | Metadata overload | Aggregated I/O |
| A simple FIFO queue | Idle nodes | Reservations and backfilling |
| Ignoring topology | Slow exchanges, interference | Compact placement |
| A full OS on the nodes | Noise | A minimal OS, dedicated cores |
| A container with its own MPI | Runs over TCP | The host's MPI |
| Ignoring power | Exceeding the limit | Power capping |

---

## 20. Cheat Sheet and Self-Check

### The 30-second answer

> HPC: one job on thousands of nodes runs at the speed of the slowest, and the failure of any node stops it. The model is MPI SPMD, domain decomposition, halo exchanges with neighbours and global allreduces; scaling is limited by Amdahl (0.1% serial → ~833× on 5,000 nodes), hence weak scaling and watching efficiency. The interconnect: RDMA with kernel bypass, ~1–2 µs and 200–400 Gbit/s per node, fat-tree or dragonfly with adaptive routing; collectives follow the α–β model — a tree for small messages, a ring for large ones, offload into the switches; OS noise is removed with a minimal OS and dedicated cores. The scheduler: a batch queue with exclusive nodes, a reservation for large jobs + backfilling of small ones by declared time, fair-share by used share, topology-aware placement. Storage: a parallel FS with striping across servers, metadata as the bottleneck (aggregated I/O, file-count quotas), an NVMe burst buffer. Failures: cluster MTBF ~9 h → multi-level application-level checkpoints, Young's interval √(2δM) (47 min and 9% at a 128 s write, 21 min and 4% at 26 s), health checks, spare nodes, integrity checks. The node: NUMA, pinning, huge pages, GPUDirect; the environment — modules, Spack, containers using the host's MPI. ~14 MW: liquid cooling, power capping; a hybrid with the cloud for bursts and loosely coupled jobs.

### Self-check

- [ ] I can explain how HPC jobs differ from web workloads
- [ ] I can describe domain decomposition and halo exchange
- [ ] I can apply Amdahl's and Gustafson's laws
- [ ] I can explain RDMA and why microseconds matter
- [ ] I can compare fat-tree, dragonfly and torus
- [ ] I can choose an allreduce algorithm using the α–β model
- [ ] I can explain OS noise and how to fight it
- [ ] I can describe backfilling and fair-share
- [ ] I can design I/O to a parallel FS and a burst buffer
- [ ] I can compute the cluster MTBF and the checkpoint interval
- [ ] I can design the software environment and energy accounting

### Further reading

- Gropp, Lusk, Skjellum, *Using MPI* — MPI fundamentals
- Thakur, Rabenseifner, Gropp, *Optimization of Collective Communication Operations in MPICH* (2005)
- Kim, Dally, Scott, Abts, *Technology-Driven, Highly-Scalable Dragonfly Topology* (ISCA 2008)
- Young, *A First Order Approximation to the Optimum Checkpoint Interval* (1974); Daly, *A Higher Order Estimate of the Optimum Checkpoint Interval for Restart Dumps* (2006)
- Petrini, Kerbyson, Pakin, *The Case of the Missing Supercomputer Performance* (SC 2003) — OS noise
- Slurm documentation (backfill, fair-share, topology) and Lustre documentation (striping)
- The walkthroughs [Tier 2 · 4E · 11](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md) and [Tier 2 · 4E · 10](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.md)
