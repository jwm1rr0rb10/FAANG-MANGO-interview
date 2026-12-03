**English** | [Русский](README.ru.md)

# Tier 3 · 06. A Virtualization System (Like EC2 / vSphere / OpenStack)

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5–6 h
> **Key aspects:** how a hypervisor works (hardware virtualization of CPU and memory, emulation, virtio, SR-IOV, offload cards), tenant isolation and side channels, VM placement (multi-dimensional packing, fault domains, NUMA, optimistic claims, cells), resource overcommit and noisy neighbours, VM storage (local and network disks, images, snapshots), VM networking (overlay, mapping tables, security groups on the host), live migration (pre-copy, convergence, post-copy), the control plane, lifecycle, host failures and fencing
> **Builds on:** [Tier 2 · 4G · 09 Serverless](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/09_Design%20a%20Serverless%20or%20Edge%20Compute%20Platform/README.md#8-deep-dive-2-isolation), [Tier 2 · 4G · 08 Multi-tenant](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md#10-deep-dive-4-noisy-neighbors), [Tier 2 · 4E · 11 GPU Cluster](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#8-deep-dive-2-topology-and-fragmentation), [Fundamentals · 14 Storage](../../01_Fundamentals/14_Storage%20types/README.md#2-block-storage), [Tier 2 · 4C · 02 Coordination](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md#12-deep-dive-6-fencing-tokens)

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

> [!NOTE]
> This draws on public material: the papers on Xen, KVM, VMware ESX (memory management) and Firecracker, descriptions of AWS Nitro, the OpenStack Nova/Placement documentation, and "Live Migration of Virtual Machines" (Clark et al., 2005). The numbers are orders of magnitude for an interview.

---

## 📑 Contents

0. [What This Problem Teaches](#0-what-this-problem-teaches)
1. [Problem Statement](#1-problem-statement)
2. [Clarifying Questions and Requirements](#2-clarifying-questions-and-requirements)
3. [Capacity Estimates](#3-capacity-estimates)
4. [Interfaces](#4-interfaces)
5. [Data and State](#5-data-and-state)
6. [High-Level Design](#6-high-level-design)
7. [Deep Dive 1: How a Hypervisor Works](#7-deep-dive-1-how-a-hypervisor-works)
8. [Deep Dive 2: Isolation and Security](#8-deep-dive-2-isolation-and-security)
9. [Deep Dive 3: Placing VMs](#9-deep-dive-3-placing-vms)
10. [Deep Dive 4: Overcommit and Noisy Neighbours](#10-deep-dive-4-overcommit-and-noisy-neighbours)
11. [Deep Dive 5: VM Storage](#11-deep-dive-5-vm-storage)
12. [Deep Dive 6: VM Networking](#12-deep-dive-6-vm-networking)
13. [Deep Dive 7: Live Migration](#13-deep-dive-7-live-migration)
14. [Deep Dive 8: The Control Plane and Host Failures](#14-deep-dive-8-the-control-plane-and-host-failures)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

The cloud sells "computers on demand", but in reality it rents out **parts of physical servers** to people who do not know each other. A virtualization system is responsible for three things at once:

- **the illusion**: each VM sees its own processor, memory, disk and network card, although everything is shared;
- **isolation**: a tenant cannot read someone else's memory, slow a neighbour down or escape to the host;
- **efficiency**: millions of VMs are packed densely onto hundreds of thousands of servers, and servers can be maintained without stopping customers.

The problem combines **the low level** (how the processor runs guest code, how address translation works, why device emulation is slow) with **a distributed system** (placement across hundreds of thousands of hosts, the control plane, failures, migration).

| What is being tested | Where it shows up in the problem |
|:---------------------|:---------------------------------|
| Understanding virtualization | CPU, memory, devices |
| Multi-tenant security | Isolation, side channels |
| Placement algorithms | Multi-dimensional packing, fault domains |
| Resource management | Overcommit, QoS |
| Storage and networking as services | Network disks, overlays |
| Subtle distributed mechanics | Live migration, fencing |
| Control plane resilience | Cells, static stability |

> [!TIP]
> A good opening: "I will split this into a **data plane** — hosts with a hypervisor where VMs run — and a **control plane** — the API, placement, images, networking. VMs must keep running even if the control plane is unavailable. On the host I will move I/O into hardware offload cards, which gives near bare-metal performance and a smaller attack surface."

---

## 1. Problem Statement

> 🎤 "Design a virtual machine service for a public cloud: users launch VMs of different sizes, attach disks and networks, stop and delete them. A region has hundreds of thousands of servers."

**Scenarios:**

```
RunInstances(type=m.xlarge, count=10, image=ubuntu, subnet=..., placement=spread) → 10 VMs on different racks, running in ~30 s
A VM writes 10,000 IOPS to a network disk → the disk is replicated and survives a storage server failure
A host needs a kernel patch → its VMs are live-migrated to other hosts, customers do not notice
A host suddenly dies → VMs with auto-recovery restart on another host with the same disk and IP
A neighbour starts crypto-mining → our VM loses no performance (dedicated cores)
The control plane is down → running VMs keep running, and so do their network and disks
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 5 min |
| Interfaces and data | 3 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Region scale? | ~100k hosts, several availability zones | A placement hierarchy, cells |
| Host? | 2 sockets, 128 cores (256 threads), 1 TB RAM, some hosts with GPUs | Packing across several dimensions |
| VM types? | From 2 vCPUs to a whole host, dedicated and burstable | Different overcommit |
| Launches? | ~1M a day, peaks of ~100/s | A control plane sized for peaks |
| Disks? | Network block disks by default, local NVMe optionally | A block storage service |
| Host maintenance? | Patching without stopping customers | Live migration |
| Isolation? | Tenants are strangers, there are security requirements | Strong isolation |
| Bare metal? | Also needed | The hypervisor moved off the host |

### Functional requirements

1. Launching, stopping, rebooting and deleting VMs of different types.
2. Images: public and custom, fast start.
3. Block disks: attaching, snapshots, resizing.
4. Virtual networks: subnets, IPs, security groups.
5. Placement aware of zones, racks and groups (spread, cluster).
6. Live migration and auto-recovery.
7. VM metadata, console, monitoring, billing.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Performance | Virtualization overhead in the single-digit percent | Price per resource |
| Isolation | No data leakage or interference between tenants | Trust |
| Launch time | ~tens of seconds to OS boot | Elasticity |
| VM availability | Keep running when the control plane fails | Static stability |
| Maintenance | Without restarting customer VMs | SLA |
| Utilization | High packing density | Economics |

---

## 3. Capacity Estimates

⏱️ 5 min

```
Hosts:             100k × 256 vCPUs × 1 TB RAM
VMs:               on average 4 vCPUs / 16 GB → ~60 VMs per host → ~6M VMs in the region

Launches:          1M/day ≈ 12/s on average, peak ~100/s
                   each: placement + network + disk from an image + start
                   → the control plane must absorb bursts (customer autoscaling)

Live migration of a VM with 64 GB RAM, a memory "dirty" rate of 1 GB/s, a 25 Gbit/s link (~3.1 GB/s):
  round 1: 64 GB in ~20.5 s → ~20.5 GB dirtied meanwhile
  round 2: 20.5 GB in ~6.6 s → ~6.6 GB
  round 3: 6.6 GB in ~2.1 s → ~2.1 GB
  ... round 6: ~0.07 GB → pause the VM, copy the rest ≈ 22 ms of downtime
  in total: ~30 s, ~94 GB transferred
  if the dirty rate exceeds the bandwidth (say, 4 GB/s) → it never converges

Maintenance:       a kernel patch on 100k hosts, ~60 VMs per host → 6M migrations
                   in waves of 1% of hosts: ~100 waves

Host failures:     host MTBF ~3–5 years → ~60–90 failures a day in the region
                   → auto-recovery is a routine operation
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| 6M VMs, 100k hosts | Hierarchical placement, cells |
| Launch bursts | An asynchronous API, a scalable control plane |
| Migration converges only if dirtying < link speed | Convergence control, post-copy, throttling vCPUs |
| Dozens of host failures a day | Automatic recovery, fencing |
| Millions of migrations per maintenance | The alternative — live patching without migration |

---

## 4. Interfaces

⏱️ 2 min

```
POST /instances           { client_token, type, image_id, subnet_id, security_groups,
                            volumes, placement: {zone, group}, count } → 202 { instance_ids, state: pending }
POST /instances/{id}:stop | :start | :reboot
DELETE /instances/{id}
POST /volumes             { size, iops, zone } → volume_id
POST /volumes/{id}:attach { instance_id }
POST /volumes/{id}:snapshot
GET  http://169.254.169.254/... → metadata from inside the VM (role, temporary credentials, user-data)
```

| Interface | Properties |
|:----------|:-----------|
| API | Asynchronous: returns IDs and a pending state, the client polls |
| client_token | Idempotency: a retry does not create a second VM |
| Metadata service | Reachable only from inside the VM, protected against SSRF (a session token) |

---

## 5. Data and State

⏱️ 3 min

| Data | Where | Why |
|:-----|:------|:----|
| VM description (type, state, host, disks, network) | The control plane's transactional DB, per cell | The source of desired state |
| Host inventory and resources | The placement service | Resource claims |
| Images | Object storage + caches on hosts | Fast start |
| Block disks | A distributed block storage service | Independent of the host |
| Snapshots | Object storage (incremental) | Backups, clones |
| Network mappings (VM IP → host) | A mapping service + a cache on hosts | The overlay |
| Actual state on the host | The host agent | Reconciling with desired state |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    U["👤 API client"] --> API["API<br/>idempotency,<br/>authorization"]
    API --> DB["Desired state<br/>DB (cell)"]
    API --> PL["🧩 Placement<br/>host resources,<br/>claims"]
    API --> WF["Lifecycle<br/>orchestrator"]
    WF --> HA["Host agent"]
    WF --> VOL["💽 Block storage"]
    WF --> NETC["🌐 Network controller"]
    subgraph HOST["🖥️ Host"]
        HA --> HV["Hypervisor<br/>(thin)"]
        HV --> VM1["VM"]
        HV --> VM2["VM"]
        NIC["Offload card:<br/>network, disks,<br/>encryption"]
    end
    VM1 --- NIC
    VM2 --- NIC
    NIC --- VOL
    NIC --- FAB["Region network"]
    NETC -.->|"mappings"| NIC
```

🗣️ "The key decisions:
- the **control plane** stores desired state and asynchronously drives hosts towards it via agents; it is split into **cells** so that one cell's failure does not affect the whole region;
- **placement** is a separate service that atomically claims host resources for a VM;
- the **hypervisor is thin**, and networking, disks and encryption are handled by an **offload card** — a separate device with its own processor: the host CPU goes almost entirely to customers, and the attack surface shrinks;
- **disks are networked**: a VM can be restarted on another host with the same disk;
- **networking is an overlay**: VM virtual addresses are mapped to physical hosts, and security rules are applied on the host;
- **static stability**: running VMs, their network and disks do not depend on the control plane being available."

---

## 7. Deep Dive 1: How a Hypervisor Works

> 🎤 "How does a guest OS run on someone else's processor and believe it owns it?"

### CPU

📘 **Hardware virtualization.** Early hypervisors trapped privileged instructions in software (binary translation) or required a modified guest OS (paravirtualization in early Xen). Today processors (Intel VT-x, AMD-V) have a guest mode: the guest OS runs **directly on the processor** with its own "ring 0", and sensitive operations (device access, some registers) cause an **exit to the hypervisor** (a VM exit), which handles the operation and returns control. Each exit costs hundreds of nanoseconds to microseconds, so design comes down to **reducing the number of exits**.

### Memory

The guest OS believes it manages physical memory, but its "physical" addresses are virtual to the host. **Nested page tables** (Intel EPT, AMD NPT): the processor does two-level translation in hardware, "guest virtual → guest physical → host physical". A TLB miss is costlier, so **large pages** (2 MB, 1 GB) are used.

### Devices (the key to performance)

| Approach | How | Performance | Isolation |
|:---------|:----|:------------|:----------|
| **Full emulation** | The hypervisor impersonates a real NIC/disk, every access is an exit | Low | Lots of emulation code — attack surface |
| **Paravirtualization (virtio)** | The guest knows it is in a VM, and its driver exchanges data with the host via shared ring buffers | Good, few exits | Medium |
| **SR-IOV** | A physical card exposes several "virtual functions", one is handed to the VM directly | Close to bare metal | Hardware (IOMMU), but migration is harder |
| **Offload card** | A separate device implements virtio/NVMe for the guest and does networking, storage and encryption itself | Close to bare metal, the host CPU is free | Good: the logic is off the host |

### Hypervisor types

- **Type 1** (on bare metal: ESXi, Xen, KVM as part of the Linux kernel) — for clouds.
- **Type 2** (on top of an OS: VirtualBox) — for workstations.
- **KVM + a VMM**: KVM in the kernel handles CPU and memory virtualization, and a user-space process (QEMU, or a minimal one — Firecracker, Cloud Hypervisor) emulates devices.

> [!IMPORTANT]
> Senior+ signal: explain **why** clouds move I/O into separate hardware (AWS Nitro is a public example). Three wins at once: the host CPU is not spent on networking and disks (more is sold to customers), performance is close to non-virtualized, and the hypervisor becomes small — less code, fewer vulnerabilities. It also makes it possible to rent out **bare metal**: the offload card provides networking, disks and security even without a hypervisor.

---

## 8. Deep Dive 2: Isolation and Security

> 🎤 "Competitors' VMs share one server. What can go wrong?"

| Threat | Defence |
|:-------|:--------|
| **VM escape** through a bug in device emulation | A minimal device model (virtio only), VMMs in memory-safe languages, a sandboxed VMM (seccomp, a separate user, a jailer), moving devices into the offload card |
| **Side channels** (Spectre, L1TF, MDS) — reading others' data through caches and speculative execution | Never share a physical core (SMT threads) between tenants (**core scheduling**), flushing buffers on switches, microcode updates |
| **Residual data** | Zeroing memory and disks before handing them to the next tenant |
| **Cloud operator access** | No interactive host access, only audited APIs |
| **Tampered firmware/hypervisor** | A hardware root of trust, measured boot |
| **Not trusting the cloud itself** | Confidential computing (AMD SEV-SNP, Intel TDX): VM memory is encrypted with a key the hypervisor cannot access, plus attestation |

📘 **Why hyperthreads cannot be shared.** Two hardware threads of one core share the L1/L2 caches and execution units. Side-channel attacks let one thread infer the other's data. So vCPUs of different tenants never land on "sibling" threads of one core: a VM is given an even number of vCPUs that occupy whole cores.

### Isolation in serverless

For different customers' functions and containers — **micro-VMs** (Firecracker): VMs with a minimal device set, starting in ~100 ms, thousands per host ([4G · 09](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/09_Design%20a%20Serverless%20or%20Edge%20Compute%20Platform/README.md#8-deep-dive-2-isolation)). It is the same idea: the security boundary is hardware virtualization, not a kernel shared the way containers share it.

---

## 9. Deep Dive 3: Placing VMs

> 🎤 "A request for 10 VMs. Which of 100k hosts do they go on?"

### The hierarchy

```
Region → availability zones → cells (e.g. ~1–5k hosts) → racks → hosts → NUMA nodes
```

A request is first routed to a zone and a cell (by capacity and the customer's request), then a host is chosen within the cell.

### Filtering and weighing

```
1. Filter: hosts with the right hardware type, enough free vCPUs, RAM, disks, GPUs;
           a suitable hypervisor version; not under maintenance
2. Placement constraints:
   - spread: the group's VMs on different racks/hosts (fault domains)
   - cluster: the group's VMs close together (one low-latency network — for HPC)
   - partition: groups of partitions that share no racks
3. Weighing: packing (fill busy hosts first), balance, NUMA alignment,
             leave room for large types (fragmentation)
4. Claim: atomically take the host's resources
```

📘 **Pack densely or spread out?** Dense packing (best-fit) keeps whole hosts free for large VMs and lets empty hosts be powered off. Spreading (worst-fit) reduces neighbour interference and the blast radius of a host failure. Clouds usually pack densely but respect fault domains for one customer's groups. Multiple dimensions (CPU, RAM, disk, GPU) make the problem NP-hard — heuristics are used.

### Concurrent placement

Several schedulers choose hosts in parallel from a slightly stale view of resources. If two pick the same host, someone overbooks.

```
claim(host, resources, expected_generation)
  → OK if the host's generation has not changed (CAS)
  → Conflict → pick the next candidate
```

This is optimistic concurrency (as in the OpenStack Placement service): fast parallel decisions + an atomic check at claim time. It resembles [gang scheduling in a GPU cluster](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#8-deep-dive-2-topology-and-fragmentation), but the jobs are smaller and far more numerous.

### NUMA

A 32-vCPU VM with memory from the "other" socket is slower. The scheduler allocates vCPUs and memory from one NUMA node if the VM fits, and exposes to large VMs a virtual NUMA topology that mirrors the physical one.

> [!WARNING]
> Fragmentation: a host with 10 free vCPUs and 2 GB of RAM is useless. You need metrics for "how many VMs of each type still fit" (not just free cores) and periodic consolidation via live migration.

---

## 10. Deep Dive 4: Overcommit and Noisy Neighbours

> 🎤 "Can you sell more vCPUs than there are cores?"

| Resource | Overcommit | How to manage it |
|:---------|:-----------|:-----------------|
| **CPU, dedicated types** | No: a vCPU = a thread, pinned | Predictable performance |
| **CPU, burstable types** | Yes, e.g. 4:1 | **CPU credits**: a VM accumulates credits while idle and spends them under load; without credits it is capped at its baseline share |
| **Memory** | Usually not in a public cloud | Ballooning, page deduplication (KSM), compression — allow overcommit, but risk swapping and side channels (KSM) |
| **Disk and network** | Yes, with limits | A token bucket on each VM's IOPS and bandwidth |

📘 **Steal time.** If the hypervisor did not give a vCPU a physical core when the guest wanted to run, the guest OS sees it as "stolen" time (steal). Rising steal is the main sign of noisy neighbours on an overcommitted host and a signal for monitoring and migration.

### Noisy neighbours beyond the CPU

| Shared resource | Defence |
|:----------------|:--------|
| L3 cache, memory bandwidth | Cache partitioning (Intel CAT), memory bandwidth allocation (MBA) |
| Host network | Per-VM limits on the offload card |
| Disks | QoS in the storage service, separate queues |
| The hypervisor | Isolated cores for housekeeping |

More on noisy neighbours in SaaS — [4G · 08](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md#10-deep-dive-4-noisy-neighbors).

### Spot and preemptible VMs

Unused capacity is sold at a discount as **preemptible VMs**: when resources run short they get a warning (say, 2 minutes ahead) and are stopped. This raises utilization without overcommit.

---

## 11. Deep Dive 5: VM Storage

> 🎤 "Where do VM disks live, and how does a launch take seconds if the image is 10 GB?"

### Local and network disks

| | Local NVMe | Network block disk |
|:-|:-----------|:-------------------|
| Latency | Microseconds | ~hundreds of µs – 1 ms |
| Survives a host failure | No | Yes (replicated) |
| VM migration | Hard (copy the disk) | Easy (reattach) |
| Snapshots, resizing | Limited | Yes |
| Use | Caches, temporary data, databases with their own replication | The default |

### A network block disk

- A volume is split into **segments**, each replicated (usually 2–3 copies within a zone) across storage servers ([block storage](../../01_Fundamentals/14_Storage%20types/README.md#2-block-storage)).
- A write is acknowledged after it lands on the replicas.
- The host's offload card presents an ordinary NVMe device to the guest and talks over the network to the storage servers itself, with encryption.
- **A single writer**: a volume is attached to one VM; when the VM restarts on another host, the old attachment must be **cut off** (fencing by attachment generation), or two VMs will corrupt the file system.

### Images and fast start

```
An image (10 GB) in object storage
  → a new volume is created as a reference to the image (copy-on-write), not a copy
  → blocks are loaded lazily on first read (and in the background)
  → the VM starts within seconds without waiting for 10 GB to be copied
  → popular images are cached on storage servers and hosts
```

### Snapshots

Incremental: the first snapshot puts every block into object storage, later ones only the blocks changed since the previous snapshot. Restoring a volume from a snapshot uses the same lazy loading.

---

## 12. Deep Dive 6: VM Networking

> 🎤 "Two customers both use the 10.0.0.0/16 subnet. How does that work on one physical network?"

### The overlay

```
VM A (10.0.1.5, customer X's VPC) → a packet 10.0.1.5 → 10.0.2.7
  host A's offload card:
    1. check security groups (is it allowed)
    2. find which physical host 10.0.2.7 in VPC X is on (the mapping)
    3. encapsulate: an outer header host A → host B, with the VPC ID and the original packet inside
  the physical network delivers host A → host B
  host B's offload card: check this really is VPC X and the address belongs to a VM on this host → hand it to VM B
```

📘 **Why check at both ends.** The sender checks outbound rules; the receiver checks that the packet came from a legitimate host for that VPC and address (anti-spoofing). This isolates customers with identical addresses: addresses are unique only within a VPC.

### The mapping service

- The source of truth: (VPC, VM IP) → (physical host).
- Hosts keep a mapping cache and receive updates when VMs are launched, migrated and deleted.
- On a cache miss — ask the service; during migration the old host forwards packets to the new one for a while.

### Security groups and performance

- Rules are applied **on the host** (the offload card), not on a central firewall — it scales with the number of hosts.
- **Connection tracking** (stateful): replies to allowed outbound connections pass automatically.
- Bandwidth and PPS (packets per second) are limited per VM.

---

## 13. Deep Dive 7: Live Migration

> 🎤 "A host needs new microcode. How do you move 60 VMs without stopping them?"

### Pre-copy

```mermaid
sequenceDiagram
    participant S as Source host
    participant D as Destination host
    Note over S,D: Destination: claim resources,<br/>create an "empty" VM, attach network and disks
    S->>D: Round 1: all memory (64 GB), the VM keeps running
    Note over S: Track "dirty" pages
    S->>D: Round 2: pages changed during round 1
    S->>D: Rounds 3..N: smaller and smaller
    Note over S: The remainder is small (~70 MB) — pause the VM
    S->>D: Remaining memory + CPU and device state
    Note over D: Start the VM on the new host,<br/>announce the new location to the network
    D-->>S: Done, delete the source VM
```

From the estimates: 64 GB at a 1 GB/s dirty rate over a 3.1 GB/s link — ~30 s, ~94 GB transferred, **~22 ms of downtime**.

### Convergence

📘 **When pre-copy does not converge.** Each round lasts (remainder / bandwidth), and during it (dirty rate × time) gets dirtied. If dirtying is faster than the link, the remainder never shrinks. Solutions:
- **Auto-converge**: slow down the guest's vCPUs so it writes less (at the cost of a temporary performance drop);
- **Post-copy**: move the CPU state and start the VM on the new host immediately, pulling memory pages on demand when they are touched. It always converges, but if the network or either host fails mid-way, the VM is lost (its state is split across two hosts);
- **Compression and deduplication** of transferred pages, a separate fast network for migration.

### Network and disks during migration

- Network disks: reattach the volume to the destination host with an ownership switch (fencing the old attachment at the moment of the switch).
- Local disks: copy the disk before and during migration — much slower.
- Network: the mapping service is updated, the old host forwards late packets, TCP connections do not break.
- SR-IOV devices and GPUs are hard to migrate — such VMs are often not migrated but restarted with customer notification.

### Alternatives to migration

| Method | When |
|:-------|:-----|
| **Live patching** (the kernel or hypervisor without a reboot) | Security fixes — without migrating millions of VMs |
| **A scheduled event** for the customer | VMs that cannot be migrated — the customer restarts them in a window |
| **Live hypervisor update** | A new VMM process takes over a VM's state without stopping it |

> [!IMPORTANT]
> Senior+ signal: live migration is not just for maintenance. It is also used for **consolidation** (freeing hosts, fighting fragmentation), **escaping noisy neighbours** and **leaving degrading hardware** (rising memory errors) before it fails.

---

## 14. Deep Dive 8: The Control Plane and Host Failures

### The lifecycle as a state machine

```
pending → (placement, network, disk, start) → running → stopping → stopped → … → terminated
```

- The API records the desired state and immediately answers `pending`.
- The orchestrator runs the steps idempotently and retries on failure (like [workflows](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.md)).
- The host agent continuously **reconciles** actual state with desired state and fixes discrepancies.
- `client_token` makes retrying a request safe.

### Cells and static stability

- The control plane is split into **cells** — independent copies (their own DB, their own services), each serving a subset of hosts. A bad deployment or overload in one cell does not affect the others.
- **Static stability**: everything a running VM needs (network, disks, mappings, credentials) is already on the host and in the data plane. If the control plane is unavailable, you cannot launch a new VM, but existing ones keep running.
- Control plane changes roll out cell by cell and zone by zone ([zero-downtime](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md)).

### Host failure and auto-recovery

```mermaid
flowchart TD
    D["The host does not answer<br/>health checks"] --> Q{"Confirmed by<br/>several<br/>observers?"}
    Q -->|no| W["Wait — it may be<br/>a network glitch"]
    Q -->|yes| F["Fencing: cut the host<br/>off from network and storage<br/>(power / offload card)"]
    F --> R["Restart auto-recovery VMs<br/>on other hosts<br/>with the same volumes and IPs"]
    R --> N["Notify customers"]
```

📘 **Why fencing is mandatory.** If a host is unresponsive because of a network partition, its VMs may **still be running** and writing to network disks. Starting a copy of the VM on another host with the same volume would mean two writers and corrupted data. So first the old host is reliably "cut off" (powered off, blocked at the offload card and in the storage service by attachment generation — [fencing tokens](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md#12-deep-dive-6-fencing-tokens)), and only then are the VMs restarted.

### Capacity

- Headroom in every zone for auto-recovery and bursts.
- Demand forecasting by VM type, buying hardware months ahead.
- Per-customer limits (quotas) so one customer cannot take a zone's entire capacity.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we defend |
|:---------|:-------------|:--------------|
| Device emulation | Slow, a large attack surface | virtio, offload cards |
| Hyperthreads shared between tenants | Leakage through side channels | Core scheduling, whole cores |
| Two schedulers choose one host | Overbooked resources | Claims with a CAS on the generation |
| Fragmentation | Large VMs do not fit | Per-type accounting, consolidation via migration |
| Memory overcommit | Swapping, degradation | No memory overcommit by default |
| A noisy neighbour | Steal time, latency | Dedicated cores, credits, CAT/MBA, QoS |
| Migration does not converge | Endless migration | Auto-converge, post-copy |
| Post-copy and a network failure | The VM is lost | Use with care, a reliable migration network |
| A "dead" host that is still running | Two writers on a disk | Fencing before restart |
| The control plane is down | No VM launches | Cells; running VMs do not depend on it |
| A bad control plane deployment | A region outage | Cell-by-cell rollout |
| Copying the image at launch | A slow start | Copy-on-write, lazy loading |
| SSRF to the metadata service | Stolen credentials | A session token, a hop limit |

---

## 16. What Changes at 10x Scale

> 🎤 "A million hosts and 60M VMs?"

| Change | Why |
|:-------|:----|
| More, smaller cells | Limiting the blast radius |
| Two-level placement: a global cell choice + a local scheduler | Scale |
| Live patching instead of mass migrations | Millions of migrations are infeasible |
| Confidential computing by default | Requirements not to trust the operator |
| More specialized hardware (GPUs, accelerators) | New packing dimensions |
| Hardware overlay processing in the network | Bandwidth and PPS |

---

## 17. Key Concepts and New Terms

### What is applied

| Concept | Where it is covered | How it is applied here |
|:--------|:--------------------|:-----------------------|
| Micro-VMs, function isolation | [Tier 2 · 4G · 09](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/09_Design%20a%20Serverless%20or%20Edge%20Compute%20Platform/README.md) | Firecracker |
| Noisy neighbours | [Tier 2 · 4G · 08](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md) | Resource QoS |
| Topology-aware placement | [Tier 2 · 4E · 11](../../03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md) | Placement groups |
| Block storage | [Fundamentals · 14](../../01_Fundamentals/14_Storage%20types/README.md) | Network disks |
| Fencing | [Tier 2 · 4C · 02](../../03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md) | Host failure |
| Workflows | [Tier 2 · 4F · 04](../../03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.md) | The VM lifecycle |
| Staged rollout | [Tier 2 · 4G · 06](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.md) | Cell-by-cell rollout |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Type 1 / type 2 hypervisor** | On bare metal / on top of an OS |
| **VT-x / AMD-V, VM exit** | Hardware guest mode and exits to the hypervisor |
| **EPT / NPT** | Hardware two-level address translation |
| **virtio** | Paravirtual devices via shared rings |
| **SR-IOV, IOMMU** | Handing part of a physical device to a VM directly |
| **Offload card** | Separate hardware for networking, disks and security |
| **Core scheduling** | Never sharing a core between tenants |
| **Confidential computing** | VM memory encrypted from the hypervisor |
| **Placement groups** | spread / cluster / partition |
| **Steal time** | Time a vCPU waited for a physical core |
| **CPU credits** | Burstable performance |
| **Ballooning, KSM** | Memory overcommit mechanisms |
| **Copy-on-write images** | A volume as a reference to an image |
| **Overlay, mapping** | Virtual networks on top of a physical one |
| **Pre-copy / post-copy** | Live migration strategies |
| **Static stability** | The data plane works without the control plane |
| **Cell** | An independent copy of the control plane |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does a VM differ from a container in terms of isolation?</b></summary>

Containers share the host kernel: a kernel vulnerability is a shared risk for everyone. VMs have their own kernel, and the boundary is hardware virtualization and a small hypervisor. That is why multi-tenant platforms run different customers' containers inside micro-VMs or sandboxes (gVisor).
</details>

<details>
<summary><b>How do you rent GPUs to virtual machines?</b></summary>

Whole GPUs via PCI passthrough (IOMMU), partial ones by splitting into hardware instances (MIG) or vGPU. Live-migrating GPU VMs is hard, so they are usually restarted with notification. Placement accounts for GPU and network topology.
</details>

<details>
<summary><b>How does bare metal as a service work?</b></summary>

The customer gets the whole server with no hypervisor. Networking, disks and security are provided by the offload card, and after the lease the server is wiped and verified (firmware, disks) before it goes to the next customer.
</details>

<details>
<summary><b>How do you speed up launching thousands of VMs for autoscaling?</b></summary>

Pools of pre-built volumes from popular images, lazy block loading, memory snapshots of an already-booted VM (starting from a snapshot instead of booting the OS), batched placement.
</details>

<details>
<summary><b>How is this similar to OpenStack?</b></summary>

Nova is the compute control plane (API, scheduler, host agents, cells), Placement is the resource service with generation-based claims, Neutron handles networking, Cinder block disks, Glance images and Keystone identity. The same decomposition as in this walkthrough.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it is bad | ✅ How to do it right |
|:----------|:--------------|:---------------------|
| Full device emulation | Slow, vulnerable | virtio, offload cards |
| Sharing hyperthreads between tenants | Side channels | Core scheduling |
| Overcommitting memory "like the CPU" | Swapping, degradation | CPU only, for burstable types |
| One global scheduler without claims | Races | CAS claims, cells |
| Counting "free cores" | Fragmentation | Per-VM-type accounting |
| Copying the image before start | Slow | Copy-on-write, lazy loading |
| Restarting a VM without fencing | Double writes to the disk | Fencing by generation |
| Migration without convergence control | Never finishes | Auto-converge, post-copy |
| VMs depend on the control plane | Everything fails with it | Static stability |
| Global change rollouts | A region outage | Cells, waves |
| A central firewall | A bottleneck | Rules on the host |

---

## 20. Cheat Sheet and Self-Check

### The 30-second answer

> The data plane is hosts with a thin hypervisor (KVM + a minimal VMM); CPU and memory are virtualized in hardware (VT-x, EPT, large pages), and I/O goes through virtio/SR-IOV or an offload card that handles networking, disks and encryption and frees the host CPU (even for bare metal). Isolation: a minimal device model, a sandboxed VMM, no hyperthread sharing between tenants, zeroing, a hardware root of trust, confidential computing. The control plane is split into cells, with an asynchronous API and client_token, an orchestrator and agents reconciling desired and actual state; running VMs are statically stable. Placement: region → zone → cell → host → NUMA, filter and weigh, spread/cluster/partition groups, multi-dimensional packing, claims with a CAS on the generation, fighting fragmentation. Overcommit only the CPU of burstable types (credits), steal time as the signal, CAT/MBA and I/O QoS, spot. Disks are replicated network volumes with a single writer, copy-on-write images with lazy loading, incremental snapshots. Networking is an overlay with a mapping service and checks at both ends, security groups on the host. Pre-copy live migration: 64 GB at 1 GB/s of dirtying over a 3.1 GB/s link ≈ 30 s and ~22 ms of downtime; it does not converge if dirtying > link speed → auto-converge or post-copy; live patching as an alternative. Host failure: confirmation by several observers → fencing → restart with the same volumes and IPs.

### Self-check

- [ ] I can explain hardware virtualization of CPU and memory
- [ ] I can compare emulation, virtio, SR-IOV and offload cards
- [ ] I can list isolation threats and defences
- [ ] I can design placement with fault domains and NUMA
- [ ] I can explain concurrent resource claims
- [ ] I can describe CPU and memory overcommit and their risks
- [ ] I can design network disks and fast starts from images
- [ ] I can explain the VPC overlay network
- [ ] I can compute live migration rounds and the convergence condition
- [ ] I can describe auto-recovery with fencing
- [ ] I can explain cells and static stability

### Further reading

- Barham et al., *Xen and the Art of Virtualization* (SOSP 2003)
- Waldspurger, *Memory Resource Management in VMware ESX Server* (OSDI 2002) — ballooning, deduplication
- Clark et al., *Live Migration of Virtual Machines* (NSDI 2005)
- Agache et al., *Firecracker: Lightweight Virtualization for Serverless Applications* (NSDI 2020)
- AWS public material on the Nitro System and static stability
- The OpenStack Nova (cells v2) and Placement documentation
- The walkthroughs [Tier 2 · 4G · 09](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/09_Design%20a%20Serverless%20or%20Edge%20Compute%20Platform/README.md) and [Tier 2 · 4G · 08](../../03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md)
