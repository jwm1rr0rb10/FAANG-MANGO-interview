**English** | [Русский](README.ru.md)

# Tier 2 · 4F · 03. A Distributed Job Scheduler (Cron at Scale)

> **Level:** Hard · **Interview time:** 45–60 min · **Study time:** ~4–5 h
> **Key aspects:** finding jobs that are due and the timing wheel, "top of the hour" peaks, splitting jobs among schedulers with leases and fencing, "exactly once" in practice (a unique run + retries + idempotency), queues and workers with leases, protecting target systems, policies for retries, overlapping runs and missed runs, priorities and fairness between tenants, time zones and daylight saving time, dependencies and observability
> **Builds on:** [08-consensus](../../../01_Fundamentals/08_Consensus/README.md#10-split-brain-and-fencing-tokens), [10-idempotency](../../../01_Fundamentals/10_Idempotency/README.md), [Tier 2 · 4C · 02 Coordination](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md), [11-distributed-transactions](../../../01_Fundamentals/11_Distributed%20transactions/README.md#13-workflow-engines), [Tier 1 · 18 Message Queue](../../../02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.md)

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
7. [Deep Dive 1: Finding Jobs That Are Due](#7-deep-dive-1-finding-jobs-that-are-due)
8. [Deep Dive 2: Splitting Work Among Schedulers, and Leases](#8-deep-dive-2-splitting-work-among-schedulers-and-leases)
9. [Deep Dive 3: "Exactly Once" in Practice](#9-deep-dive-3-exactly-once-in-practice)
10. [Deep Dive 4: Queues, Workers and Protecting Target Systems](#10-deep-dive-4-queues-workers-and-protecting-target-systems)
11. [Deep Dive 5: Retries and Run Policies](#11-deep-dive-5-retries-and-run-policies)
12. [Deep Dive 6: Priorities, Fairness and Preemption](#12-deep-dive-6-priorities-fairness-and-preemption)
13. [Deep Dive 7: Time, Time Zones and Daylight Saving Time](#13-deep-dive-7-time-time-zones-and-daylight-saving-time)
14. [Deep Dive 8: Dependencies, Observability and Scale](#14-deep-dive-8-dependencies-observability-and-scale)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Cron on one machine is a line in a crontab. Cron for a whole company is **10 million jobs** that must start **on time**, **not be missed** when schedulers fail, **not run twice** (sending a customer two identical emails is bad), retry on errors, and not cause a "stampede" at 00:00 when thousands of teams picked the same time.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Working with time | Finding what's due, timing wheels, time zones |
| Coordination | Splitting work among schedulers, leases, fencing |
| Execution semantics | At-most-once, at-least-once, "effectively once" |
| Queues and workers | Leases, timeouts, backpressure |
| Fault tolerance | Retries, missed runs, scheduler failures |
| Fairness | Tenants, priorities, peaks |

> [!TIP]
> The key idea: "**Running exactly once can't be guaranteed; what can be guaranteed is that a run is created exactly once, executed at least once, and that the target sees a single run ID.** Together that gives effectively once."

---

## 1. Problem Statement

> 🎤 "Design a distributed job scheduler for a company: teams register recurring jobs on cron schedules and delayed one-off jobs ('send a reminder tomorrow at 18:00'). 10 million jobs, peaks of up to 100,000 runs per second, with jobs executed on worker pools or by calling HTTP endpoints."

**Example jobs:**

```
"*/5 * * * *"                  → refresh the exchange-rate cache every 5 minutes
"0 2 * * *" in Europe/Warsaw   → build a report every day at 02:00 Warsaw time
at 2026-11-30T18:00Z           → send a user an abandoned-cart reminder
"0 * * * *" for 50,000 jobs    → everyone wants "the top of the hour"
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| API and data | 5 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 5 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many jobs? | ~10M registered | You can't scan everything every second |
| Runs? | ~500M per day, peaks of up to 100,000/s at the top of the hour | Smoothing peaks, scalable dispatch |
| Accuracy? | A run within ~1 s of its scheduled time | A timing wheel, preloaded jobs |
| What runs? | Containers on worker pools, or HTTP calls | Two execution methods |
| Duration? | From milliseconds to hours | Leases with renewal |
| Duplicates? | Unacceptable for many jobs | Unique runs, idempotency |
| Missed runs? | Unacceptable | Recovery after failures |
| Tenants? | Hundreds of teams | Quotas, fairness |

### Functional requirements

1. Registering jobs: cron with a time zone, or a one-off time; a target (a container, HTTP, a queue); parameters.
2. Running at the scheduled time.
3. Retries per policy; policies for overlapping and missed runs.
4. Pause, resume, trigger manually, cancel.
5. Run history, logs, alerts.
6. Tenant quotas and priorities.
7. Dependencies between jobs (basic).

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Run accuracy | p99 start delay < a few seconds | Reminders, reports |
| Reliability | Not a single missed run | Business processes |
| No duplicates | Effectively once | Money, emails |
| Availability | A scheduler node failure doesn't stop runs | Shared infrastructure |
| Scale | 100,000 runs/s at peak | Top-of-the-hour peaks |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Jobs:              10M definitions × ~2 KB ≈ 20 GB
Runs:              ~500M per day → ~6,000/s on average
Peaks:             "0 * * * *" and "0 0 * * *" — tens of thousands of jobs in one second → up to 100,000/s
History:           500M × ~500 B ≈ 250 GB per day; 30 days ≈ 7.5 TB
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Definitions are tens of GB | They fit in a sharded DB |
| Peaks are 15–20× the average | Preloading runs, smoothing, scaling dispatch |
| History is terabytes | A separate store with a limited retention |
| Scanning 10M jobs every second is impossible | An index on the next run time |

---

## 4. API

⏱️ 2 min

```http
POST /v1/jobs
{
  "name": "daily-report", "tenant": "analytics",
  "schedule": { "cron": "0 2 * * *", "timezone": "Europe/Warsaw" },   // or "at": "2026-11-30T18:00:00Z"
  "target": { "type": "http", "url": "https://reports.internal/run", "method": "POST" },
  "payload": { "report": "sales" },
  "retry": { "max_attempts": 5, "backoff": "exponential", "initial_s": 30 },
  "timeout_s": 3600,
  "concurrency_policy": "forbid",          // allow | forbid | replace
  "catchup_policy": "latest_only",         // all | latest_only | skip
  "priority": "normal",
  "jitter_s": 0
}
→ 201 { "job_id": "job_81", "next_fire_time": "2026-11-30T01:00:00Z" }

GET  /v1/jobs/job_81/runs                 ← run history
POST /v1/jobs/job_81:pause | :resume | :trigger
```

📘 The target receives the header `X-Run-Id: job_81@2026-11-30T01:00:00Z` — an idempotency key (deep dive 3).

---

## 5. Data Model

⏱️ 3 min

```
jobs (sharded by job_id)
  job_id, tenant, schedule (cron | at), timezone, target, payload, policies,
  status (ACTIVE | PAUSED | DELETED), next_fire_time, version

due_index (a time index)
  (time_bucket = the minute of next_fire_time, shard, job_id)

runs (sharded by job_id)
  run_id = job_id + scheduled_time   ← UNIQUE
  state: SCHEDULED | QUEUED | RUNNING | SUCCEEDED | FAILED | RETRY_WAIT | SKIPPED
  attempt, worker_id, lease_expires_at, started_at, finished_at, result

tenants
  quotas: max_concurrent, max_rate, priority_weight
```

| Decision | Why |
|:---------|:----|
| `run_id` is derived deterministically from the job and the scheduled time | Creating the same run again is impossible — a unique key |
| An index by the minute of the next run | Finding "what runs in the next few minutes" without scanning everything |
| `version` on the job | Changing the schedule doesn't conflict with an already-scheduled run |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    U["👩‍💻 Teams"] --> API["🚪 The jobs API"]
    API --> DB[("🗄️ Jobs and the time index<br/>(shards)")]
    COORD[("🔒 Coordination<br/>shard leases, epochs")] -.-> SCH
    DB --> SCH["⏲️ Schedulers<br/>each owns shards,<br/>a timing wheel"]
    SCH -->|"create a run<br/>(a unique run_id)"| RUNS[("📜 Runs")]
    SCH --> Q[["📨 Dispatch queues<br/>by priority and tenant"]]
    Q --> WP["⚙️ Worker pools<br/>(a lease per run)"]
    Q --> HD["🌐 HTTP dispatchers<br/>per-target limits"]
    WP & HD -->|"the result"| RUNS
    RUNS --> RS["🔁 Retries<br/>(delayed runs)"]
    RS --> Q
    RUNS --> MON["📊 Monitoring:<br/>start delay, errors"]
```

🗣️ "Key decisions:
- jobs live in a sharded DB with **an index on the next run time**;
- **schedulers** split the shards among themselves via **leases** in a coordination service; each preloads its shards' upcoming runs into **a timing wheel**;
- at run time, a record **with a unique run_id** is created, plus a message in **a dispatch queue**;
- **workers** take runs with a lease and execute them, and **HTTP dispatchers** call targets with limits;
- results, **retries** and history live in the runs table."

---

## 7. Deep Dive 1: Finding Jobs That Are Due

> 🎤 "10 million jobs. How do you know every second which ones to run?"

### The time index

```
Bad:   SELECT * FROM jobs WHERE next_fire_time <= now()   — over 10M rows every second

Good:  an index on (the minute of next_fire_time, shard, job_id)
       once a minute, a scheduler reads its shards' jobs for the next 2–5 minutes
       and puts them into an in-memory timing wheel
```

### The timing wheel

📘 **A timing wheel**: a circular array of slots, e.g. 60 slots of one second each. Every second the pointer moves to the next slot and fires the jobs in it. For distant deadlines — a hierarchy of wheels (seconds, minutes, hours). Insertion and firing are O(1).

```
The seconds wheel: [0][1][2]…[59]
  slot 17 → [job_81, job_204, job_9]
  the pointer reaches 17 → create runs for these jobs
```

### After firing

```
1. Create the run (run_id = job_id + scheduled_time) — if it already exists, skip
2. Send it to the queue
3. Compute the next time from the cron expression and time zone → update next_fire_time and the index
```

### Top-of-the-hour peaks

| Decision | Why |
|:---------|:----|
| **Preloading** runs minutes ahead | The 00:00 peak doesn't require reading from the DB in that second |
| Creating run records slightly in advance (with the scheduled time) | Smoothing the load on the DB |
| **Voluntary spread** (`jitter_s`) | Jobs that don't care about the exact second are spread evenly over a window (like "H" in Jenkins schedules) |
| Scaling dispatchers and workers for the peak | Queues smooth a short burst |

---

## 8. Deep Dive 2: Splitting Work Among Schedulers, and Leases

> 🎤 "There are several schedulers. How do you guarantee two of them don't run the same job, and that a failed scheduler's jobs aren't lost?"

### Shards and ownership

```
The job space → 1,024 shards (by hash of job_id)
Each shard at any moment belongs to ONE scheduler — via a lease in the coordination service
A scheduler renews its leases; if it fails, the leases expire and other schedulers take the shards
```

| Decision | Why |
|:---------|:----|
| A time-limited lease per shard | Automatic failover (see [the coordination service](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md)) |
| **A fencing token** (the lease's epoch) in every write | A scheduler that "wakes up" after a garbage collection pause with an expired lease can't create runs — the DB rejects a write with an old epoch (see [08-consensus](../../../01_Fundamentals/08_Consensus/README.md#10-split-brain-and-fencing-tokens)) |
| The new owner scans the shard from the last committed time | Runs the failed scheduler should have created aren't lost |
| Balancing shards among schedulers | Even load |

> [!WARNING]
> A lease without fencing doesn't protect against duplicates: the old owner may believe for a few more seconds that the lease is still its own. Protection comes from **a check on the write side** — an epoch or a unique run key.

📘 Google described a distributed cron in which the scheduler's state (which runs have already been executed) is stored via Paxos across replicas, so a new leader knows exactly what has already run and neither misses nor duplicates runs.

---

## 9. Deep Dive 3: "Exactly Once" in Practice

> 🎤 "How do you guarantee a reminder is sent exactly once?"

📘 In a distributed system you can't guarantee that **a side effect** happens exactly once: a worker may send the email and crash before reporting success. So the guarantee is assembled from three parts:

| Part | How | It gives |
|:-----|:----|:---------|
| **Creating a run at most once** | `run_id = job_id + scheduled_time` with a unique key in the DB | Two schedulers or a retry won't create a second run |
| **Executing at least once** | A lease on execution, retrying when the lease expires or on error | The run won't be lost |
| **Target idempotency** | The target receives `run_id` and doesn't re-execute a run already done | Effectively once |

### A failure scenario

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant T as Target (the email service)

    S->>S: Create run job_81@18:00 (unique)
    W1->>S: Take the run (a 60 s lease)
    W1->>T: Send the email (X-Run-Id: job_81@18:00)
    T->>T: Record the run_id, send
    Note over W1: Worker 1 crashed before reporting
    Note over S: The lease expired → the run is available again
    W2->>S: Take the run (attempt 2)
    W2->>T: Send the email (the same X-Run-Id)
    T-->>W2: Already done (a duplicate by run_id)
    W2->>S: Success
```

> [!IMPORTANT]
> **Senior+ signal:** say honestly that exactly-once execution doesn't exist, and assemble "effectively once" from **a unique run + at-least-once execution + idempotency by run_id** on the target's side (see [10-idempotency](../../../01_Fundamentals/10_Idempotency/README.md)).

| Job type | Semantics |
|:---------|:----------|
| Naturally idempotent (refresh a cache) | At-least-once is enough |
| Non-idempotent, the target supports a key | Effectively once |
| Non-idempotent, the target doesn't support a key | At-most-once: no automatic retries after "possibly executed", manual review |

---

## 10. Deep Dive 4: Queues, Workers and Protecting Target Systems

### Queues and workers

| Decision | Why |
|:---------|:----|
| Queues per priority class (and per tenant) | Important runs don't wait behind bulk ones |
| **Workers pull** runs themselves | Natural backpressure: a worker takes work when it's free |
| **A lease** (visibility timeout) per run | A crashed worker doesn't hold a run forever |
| **A heartbeat** for long jobs | A 2-hour job renews its lease rather than getting a fixed timeout |
| An execution timeout | A hung job is killed |

### Protecting target systems

```
02:00 — 50,000 jobs from different teams call the same internal reporting service
→ the service goes down, every job retries, and the load grows even more ❌
```

| Solution | How |
|:---------|:----|
| **A per-target concurrency limit** | A dispatcher holds no more than N requests to one endpoint |
| A per-target rate limit | No more than M requests per second |
| A per-target circuit breaker | On a burst of errors — a pause, not a flood of retries |
| Spreading times | Jobs that tolerate a shift are spread over a window |

---

## 11. Deep Dive 5: Retries and Run Policies

### Retries

| Decision | Why |
|:---------|:----|
| Exponential backoff with **jitter** | Retries don't synchronize into new peaks |
| A maximum number of attempts | A bug in the code isn't retried forever |
| Distinguishing errors | 4xx (a bad request) — no retries; 5xx, timeouts — with retries |
| A "dead" run queue and an alert to the owner | Manual review |

### The overlapping-runs policy

📘 A job that runs "every 5 minutes" sometimes takes 7 minutes. What happens to the next run?

| Policy | Behavior | When |
|:-------|:---------|:-----|
| `allow` | Run in parallel | Independent runs |
| `forbid` | Skip the new one while the previous one is running | Jobs that mustn't run concurrently (ETL into one table) |
| `replace` | Stop the previous one, start the new one | Only freshness matters |

### The missed-runs policy

📘 The scheduler or the job was unavailable for 3 hours. An hourly job missed 3 runs.

| Policy | Behavior | When |
|:-------|:---------|:-----|
| `all` | Run every missed one | Every run matters (hourly reports) |
| `latest_only` | Run only the latest | The current state matters (syncing) |
| `skip` | Nothing; wait for the next one | Unimportant periodic jobs |

---

## 12. Deep Dive 6: Priorities, Fairness and Preemption

> 🎤 "One team scheduled a million jobs for 00:00. Nobody else should suffer."

| Mechanism | How |
|:----------|:----|
| **Tenant quotas** | A maximum number of concurrent runs and a rate |
| **Weighted fair queuing** | The dispatcher takes runs from tenants' queues by weight rather than in arrival order — one team's million jobs don't block others |
| Priority classes | Critical (billing, security) > normal > background |
| Checks at registration | A warning or a rejection if a new job would exceed the quota at peak |
| **Preemption** on shared pools | Long low-priority jobs are interrupted with a signal (with a chance to save state) if resources are needed for critical ones |
| Separate pools for critical jobs | Isolation |

📘 The same ideas as in [the GPU cluster](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.md#9-deep-dive-3-multi-tenancy-and-fairness), except that jobs are shorter and there are far more of them.

---

## 13. Deep Dive 7: Time, Time Zones and Daylight Saving Time

> 🎤 "A job runs 'every day at 02:30 Warsaw time'. What happens on the day clocks move to summer time?"

### Daylight saving time

```
In spring in Europe, clocks jump from 02:00 to 03:00 → 02:30 does NOT exist that day
In autumn, from 03:00 back to 02:00 → 02:30 happens TWICE
```

| Situation | Policy options |
|:----------|:---------------|
| The time doesn't exist | Run at the first existing moment afterwards (03:00) — the usual choice; or skip |
| The time happens twice | Run once (at the first occurrence) — the usual choice; or twice |

| Decision | Why |
|:---------|:----|
| The schedule is stored **with its time zone**, not in UTC | "02:00 Warsaw time" must stay 02:00 local time all year round |
| The next time is computed by a library with a time zone database (IANA) | Countries' rules change; the database is updated |
| `scheduled_time` is stored in UTC | An unambiguous run identifier |

### Server clocks

| Problem | Solution |
|:--------|:---------|
| Clock skew between schedulers | NTP synchronization; a run is defined by the logical `scheduled_time`, not by "what time it is on this server" |
| A shard moving to another scheduler | The new owner continues from the last committed time, not from its own current time |

---

## 14. Deep Dive 8: Dependencies, Observability and Scale

### Dependencies

📘 "Job B after A succeeds" is already **a workflow** (a DAG). Simple dependencies are supported by the scheduler (triggering on a completion event); complex ones are handed to a workflow engine (Airflow, Temporal; see [11-distributed-transactions](../../../01_Fundamentals/11_Distributed%20transactions/README.md#13-workflow-engines)), with the scheduler launching the whole workflow on schedule.

### Observability

| Metric | What it shows |
|:-------|:--------------|
| **Start delay** (actual start − scheduled time) | Whether the system keeps up, especially at peaks |
| The success rate per job | Problems with jobs |
| Missed runs | Scheduler failures |
| Queue depth by priority and tenant | Insufficient workers |
| Retries and "dead" runs | Unstable targets |
| Alerts to job owners | A job fails N times in a row or hasn't run for longer than expected |

### Scale

| Decision | Why |
|:---------|:----|
| More shards and schedulers | Growth in the number of jobs |
| Run history in a separate store with a TTL | Volume |
| Horizontally scalable queues and workers | Peaks |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Scanning every job | An overloaded DB | A time index, preloading |
| The 00:00 peak | Start delays | Preloading, spread, scaling, queues |
| A scheduler fails | Missed runs | Shard leases; the new owner scans from the last point |
| Two schedulers on one shard | Duplicates | Fencing epochs, a unique run_id |
| A worker crashed mid-execution | A stuck run | A lease, a retry |
| Retrying a non-idempotent job | A double effect | run_id as the target's idempotency key |
| Every job hits one target | The target goes down | Per-target limits and a circuit breaker |
| A job longer than its interval | Overlapping runs | An overlapping-runs policy |
| The system was down | Missed runs | A missed-runs policy |
| A daylight saving switch | A missed or doubled run | An explicit policy, a time zone database |

---

## 16. What Changes at 10x Scale

> 🎤 "100 million jobs and a million runs per second?"

| Change | Why |
|:-------|:----|
| **Regional schedulers** with jobs in their own region | Latency and failure isolation |
| A hierarchy of timing wheels backed by SSD | More scheduled work within the near horizon |
| Dispatching directly into target services' queues | Fewer intermediate hops |
| Automatic peak smoothing | For jobs that don't need an exact second |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Leases and fencing | [08-consensus](../../../01_Fundamentals/08_Consensus/README.md) | Shard ownership |
| Idempotency | [10-idempotency](../../../01_Fundamentals/10_Idempotency/README.md) | Effectively once |
| A coordination service | [Tier 2 · 4C · 02](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md) | Shard leases |
| Workflow engines | [11-distributed-transactions](../../../01_Fundamentals/11_Distributed%20transactions/README.md) | Dependencies |
| Queues with a visibility timeout | [Tier 1 · 18](../../../02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.md) | Dispatching runs |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **An index on the next run time** | Quickly finding what's due |
| **A timing wheel** | A circular array for O(1) firing |
| **A deterministic run_id** | job_id + the scheduled time, unique |
| **A shard lease with an epoch** | Owning part of the jobs, with protection against duplicates |
| **Effectively once** | A unique run + retries + target idempotency |
| **An execution lease with a heartbeat** | A worker holds a run while it's alive |
| **Per-target limits** | Protecting the services being called |
| **An overlapping-runs policy** | allow, forbid, replace |
| **A missed-runs policy** | all, latest_only, skip |
| **Jitter** | Smoothing peaks |
| **Weighted fair queuing** | Equal chances for tenants |
| **Start delay** | The main accuracy metric |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do delayed jobs (in 30 minutes) differ from cron?</b></summary>

A delayed job fires once; it's enough to put it in the time index and the timing wheel. A cron job computes its next time after each firing. For a very large number of delayed jobs (billions of reminders), specialized delay queues or stores with a secondary time index are used.
</details>

<details>
<summary><b>Why not just use a queue with delayed messages?</b></summary>

For one-off jobs it's often enough. But queues usually cap the maximum delay and don't support cron, changing a schedule, pausing, policies for overlapping and missed runs, history, or tenant quotas — which is what a dedicated scheduler provides.
</details>

<details>
<summary><b>How do you change the schedule of a job that already has a scheduled run?</b></summary>

The job's version is incremented; a run created under the old version that hasn't started yet is cancelled (or checks the version before starting); the next time is computed from the new schedule.
</details>

<details>
<summary><b>How do you run a job on every server (e.g. cleaning up logs)?</b></summary>

That's not a scheduler job but a deployment concern: agents on the servers with a local schedule, or broadcasting a run where each agent does its part. A central scheduler fits "one run per job".
</details>

<details>
<summary><b>How do you achieve millisecond accuracy?</b></summary>

For most jobs a second is enough. If milliseconds are needed — preload runs into workers' memory ahead of time and fire them by a local timer with synchronized clocks; but the network and queues add jitter, so such requirements are usually solved differently.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Scanning every job every second | An overloaded DB | A time index, a timing wheel |
| A single scheduler | A single point of failure | Shards with leases |
| A lease without fencing | Duplicates after a pause | Epochs, a unique run_id |
| Promising exactly-once execution | Impossible | Effectively once via idempotency |
| A random run_id | A retry creates a new run | Deterministic, from the job and the time |
| A fixed timeout for long jobs | False retries | A lease with a heartbeat |
| No per-target limits | A stampede at 02:00 | Limits, jitter, a circuit breaker |
| Retries without jitter | Synchronized waves | Exponential backoff with jitter |
| Storing the schedule in UTC | A shift with daylight saving time | The time zone in the schedule |
| No missed-runs policy | An unexpected flood or lost runs | An explicit policy |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Jobs live in a sharded DB with an index on the minute of the next run; schedulers own shards via leases with fencing epochs in a coordination service, load upcoming runs into a timing wheel once a minute (O(1)), and on firing create a run with a deterministic unique run_id = job_id + scheduled_time and enqueue it, then compute the next time from the cron expression in the job's time zone. A scheduler fails — its lease expires and the new owner continues from the last committed time; duplicates are prevented by the unique run_id and epochs. Effectively once = a unique run + at-least-once execution (workers take runs with a lease and a heartbeat, retrying when it expires) + target idempotency by run_id. Queues by priority and tenant with weighted fairness, quotas, per-target limits and circuit breakers, jitter for top-of-the-hour peaks. Retries — exponential with jitter, distinguishing errors, a "dead" queue and alerts; policies for overlapping (allow / forbid / replace) and missed (all / latest_only / skip) runs. Daylight saving time — an explicit policy for nonexistent and doubled times, a time zone database. Dependencies — a workflow engine. The main metric is start delay.

### Self-check

- [ ] I can explain how to find jobs that are due
- [ ] I can explain the timing wheel
- [ ] I can smooth the top-of-the-hour peak
- [ ] I can split jobs among schedulers with leases and fencing
- [ ] I can explain why exactly-once execution is impossible and assemble "effectively once"
- [ ] I can describe workers with leases and heartbeats
- [ ] I can protect target systems
- [ ] I can choose policies for retries, overlapping and missed runs
- [ ] I can ensure fairness between tenants
- [ ] I can handle a daylight saving time switch

### Further reading

- Google SRE, *Distributed Periodic Scheduling with Cron* (a chapter of the Site Reliability Engineering book) and the article *Reliable Cron across the Planet* (ACM Queue, 2015)
- Varghese, Lauck, *Hashed and Hierarchical Timing Wheels* (SOSP 1987)
- Kleppmann, *How to do distributed locking* (2016) — leases and fencing
- Kubernetes CronJob documentation (the concurrency and missed-run policies)
- The [Tier 1 · 18 Message Queue](../../../02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.md) walkthrough
