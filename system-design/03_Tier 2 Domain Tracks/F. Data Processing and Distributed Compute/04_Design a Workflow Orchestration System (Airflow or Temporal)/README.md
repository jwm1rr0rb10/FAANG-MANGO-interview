**English** | [Русский](README.ru.md)

# Tier 2 · 4F · 04. A Workflow Orchestration System (Airflow / Temporal)

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4 h
> **Key aspects:** two styles of orchestration (scheduled DAGs and durable execution), task states and trigger rules, the logical date and idempotent tasks, backfill and catchup, waiting for data without occupying workers, the event history and deterministic replay, versioning long-lived processes, activities with retries and timeouts, the engine's architecture (history shards, task queues, timers), choosing a tool
> **Builds on:** [11-distributed-transactions](../../../01_Fundamentals/11_Distributed%20transactions/README.md#13-workflow-engines) (sagas and engines), [Tier 2 · 4F · 03 Job Scheduler](../03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md#9-deep-dive-3-exactly-once-in-practice), [Tier 2 · 4E · 04 Agents](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/04_Design%20an%20Agentic%20AI%20System/README.md#7-deep-dive-1-the-agent-loop-and-durable-execution), [Tier 2 · 4F · 02 Batch](../02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md), [10-idempotency](../../../01_Fundamentals/10_Idempotency/README.md)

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
7. [Deep Dive 1: DAGs, Task States and the Logical Date](#7-deep-dive-1-dags-task-states-and-the-logical-date)
8. [Deep Dive 2: Idempotent Tasks and Backfill](#8-deep-dive-2-idempotent-tasks-and-backfill)
9. [Deep Dive 3: Durable Execution and the Event History](#9-deep-dive-3-durable-execution-and-the-event-history)
10. [Deep Dive 4: Determinism and Versioning](#10-deep-dive-4-determinism-and-versioning)
11. [Deep Dive 5: Activities, Retries and Timeouts](#11-deep-dive-5-activities-retries-and-timeouts)
12. [Deep Dive 6: The Architecture of a Durable Execution Engine](#12-deep-dive-6-the-architecture-of-a-durable-execution-engine)
13. [Deep Dive 7: The Architecture of a Data Pipeline Orchestrator](#13-deep-dive-7-the-architecture-of-a-data-pipeline-orchestrator)
14. [Deep Dive 8: Observability, Multi-Tenancy and Choosing a Tool](#14-deep-dive-8-observability-multi-tenancy-and-choosing-a-tool)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

[The job scheduler](../03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md) runs **individual** jobs on time. A workflow orchestrator manages **multi-step processes** with dependencies, retries and state that may live from minutes to months.

In interviews, "workflow orchestration" hides two different worlds:

| Style | Example | A typical tool |
|:------|:--------|:---------------|
| **Scheduled data pipeline DAGs** | Every night: extract → clean → aggregate → refresh marts | Airflow, Dagster, Prefect |
| **Durable execution of business processes** | An order: payment → reservation → waiting up to 7 days for approval → shipping → returns | Temporal, Cadence, AWS Step Functions |

A strong answer shows both, how they differ, and their shared principles: **state outside the process, idempotent steps, retries, observability**.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Process models | A DAG versus code with durable state |
| Time in data | The logical date, backfill |
| Fault tolerance | Recovering after a worker crashes mid-process |
| Determinism | Replaying history |
| Code evolution | Versioning processes that live for months |
| The engine's architecture | History shards, task queues, timers |

> [!TIP]
> A good opening: "First I'll clarify which world we're in: **scheduled data pipelines** or **long-lived business processes**. They share principles but have different models and requirements."

---

## 1. Problem Statement

> 🎤 "Design a workflow orchestration platform for a company: nightly data pipelines of hundreds of tasks, and business processes like order processing that last for days and wait for people to act."

**Examples:**

```
The "daily_sales" data pipeline (every night at 02:00):
  extract_orders ─┐
  extract_refunds ┼─→ clean ─→ aggregate ─→ publish_dashboard
  extract_fx ─────┘                    └─→ train_forecast_model

The "order_fulfillment" business process:
  pay → reserve → if the total is > €10,000 — wait up to 7 days for a manager's approval
  → hand off to shipping → wait for delivery → close the order after 14 days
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
| Data pipelines? | ~50,000 DAG runs per day, ~5M tasks | A DAG scheduler, worker pools |
| Business processes? | ~10M active, living up to months | Durable state, timers |
| Waiting for people and external events? | Yes, signals and timeouts | Events into the process |
| Rerunning past periods? | Yes, backfill over months | The logical date, idempotent tasks |
| Worker failures? | The process must continue | State outside the worker |
| Code changes? | Frequent, with processes still running | Versioning |
| Visibility? | A UI: where a process is, why it failed | History, search |

### Functional requirements

1. Defining DAGs (dependencies, schedules) and processes as code.
2. Starting on a schedule, on an event, or manually.
3. Retries, timeouts, error handling, compensations.
4. Timers (wait N days), signals (external events), state queries.
5. Backfill and rerunning part of a DAG.
6. A UI, history, search, alerts.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Durability | A process's state isn't lost on failures | Processes live for months |
| Correctness | Side-effecting steps — effectively once | Money, orders |
| Scale | Millions of active processes, thousands of steps per second | Business growth |
| Latency | Seconds between a business process's steps | User experience |
| Evolution | Changing code without breaking running processes | Development doesn't stop |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Data pipelines:     5M tasks per day → ~60 tasks/s on average, peaking in the night hours
Business processes: 10M active × ~50 history events × ~1 KB ≈ 500 GB of history
                    ~1 event per hour per process → ~2,800 events/s, with peaks several times higher
Timers:             millions of pending timers (reminders, timeouts)
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Thousands of events per second | A sharded history store |
| Millions of timers | A separate timer queue with a time index |
| Tens of thousands of DAGs per night | A scalable scheduler and executors |
| Processes wait for days | Waiting doesn't occupy a worker |

---

## 4. API

⏱️ 3 min

### A data pipeline DAG (Airflow-style)

```python
with DAG("daily_sales", schedule="0 2 * * *", start_date=datetime(2026, 1, 1),
         catchup=True, max_active_runs=3) as dag:
    orders  = SparkJob("extract_orders",  partition="{{ ds }}")   # ds — the logical date
    refunds = SparkJob("extract_refunds", partition="{{ ds }}")
    fx      = HttpSensor("wait_fx_rates", deferrable=True)        # waits without occupying a worker
    clean   = SparkJob("clean",     partition="{{ ds }}", retries=3)
    agg     = SparkJob("aggregate", partition="{{ ds }}")
    [orders, refunds, fx] >> clean >> agg
```

### A process as code (Temporal-style)

```python
@workflow
def order_fulfillment(order):
    pay = activity(charge_payment, order, retry=RetryPolicy(max_attempts=5),
                   idempotency_key=f"{workflow.id}:charge")
    activity(reserve_stock, order)
    if order.total > 10_000:
        approved = workflow.wait_signal("manager_approval", timeout=days(7))
        if not approved:
            activity(refund_payment, pay)        # a compensation
            return "CANCELLED"
    activity(create_shipment, order)
    workflow.wait_signal("delivered", timeout=days(30))
    workflow.sleep(days(14))                     # a durable timer
    activity(close_order, order)
```

```http
POST /v1/workflows/order_fulfillment   { workflow_id: "order-A1042", input: {...} }
POST /v1/workflows/order-A1042/signals/manager_approval  { approved: true }
GET  /v1/workflows/order-A1042         → the current state, the history
```

---

## 5. Data Model

⏱️ 3 min

| Data | Style | Store |
|:-----|:------|:------|
| DAG definitions (code) | DAG | A repository → parsed definitions in a DB |
| `dag_runs` (a DAG + a logical date + a state) | DAG | A relational metadata DB |
| `task_instances` (a task + a run + an attempt + a state) | DAG | A relational metadata DB |
| **A process's event history** (append-only) | Durable | A DB sharded by workflow_id |
| A process's mutable state (a snapshot for fast reads) | Durable | The same DB, in the same transaction as the history |
| Task queues for workers | Both | The engine's queue service |
| Timers | Durable | A timer queue with a time index |
| Search attributes (status, customer) | Both | A search index |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    subgraph DAGWorld["Data pipelines"]
        SCHED["📅 The DAG scheduler<br/>creates runs on schedule,<br/>tracks dependencies"] --> META[("🗄️ Metadata:<br/>dag_runs, task_instances")]
        SCHED --> EXQ[["📨 A task queue"]]
        EXQ --> EW["⚙️ Executors<br/>(a pod per task, Spark, SQL)"]
        EW --> META
    end

    subgraph DurableWorld["Business processes"]
        FE["🚪 Frontend"] --> HIST["📜 The history service<br/>(shards by workflow_id)"]
        HIST --> HDB[("🗄️ Event history<br/>and state")]
        HIST --> MATCH["🔀 The task queue service"]
        MATCH --> WW["⚙️ Application workers<br/>(process code and activities)"]
        WW --> FE
        HIST --> TIMERS["⏲️ Timers"]
        TIMERS --> HIST
    end
    UI["🖥️ UI, search, alerts"] --> META & HIST
```

🗣️ "Two engines with shared principles:
- **data pipelines**: the scheduler creates DAG runs on schedule, tracks task dependencies and enqueues the ready ones; executors run the tasks (Spark, SQL, containers); all state lives in the metadata DB;
- **business processes**: the history service keeps **an event log** for each process; application workers take tasks from queues, run the process code and activities, and report results; timers wake processes up; when a worker crashes, state is **restored by replaying the history**."

---

## 7. Deep Dive 1: DAGs, Task States and the Logical Date

> 🎤 "How does the orchestrator decide which DAG task to run?"

### Task states

```mermaid
stateDiagram-v2
    [*] --> Scheduled: dependencies met
    Scheduled --> Queued: sent to the queue
    Queued --> Running: a worker took it
    Running --> Success
    Running --> UpForRetry: an error, attempts remain
    UpForRetry --> Scheduled: after a delay
    Running --> Failed: attempts exhausted
    Scheduled --> UpstreamFailed: a parent failed
    Scheduled --> Skipped: the branch wasn't taken
```

### Trigger rules

| Rule | When the task runs | Example |
|:-----|:-------------------|:--------|
| `all_success` (the default) | All parents succeeded | Aggregating after cleaning |
| `one_failed` | At least one parent failed | An error notification |
| `all_done` | All parents finished (in any way) | Cleaning up temporary data |
| `none_failed` | No failures (skips are fine) | After branching |

### The logical date

📘 A DAG run for **2026-11-29** processes data **for that date**, even if it runs on the 30th at 02:00 or a month later during a backfill. The logical date (the data interval) is passed to the tasks, and they read and write **that date's partition**.

| Decision | Why |
|:---------|:----|
| Tasks are parameterized by the logical date | The same code for a normal run and for a backfill |
| **Don't use "now"** in a task's logic | Otherwise rerunning for a past date processes the wrong data |
| Pools and parallelism limits | 500 tasks hitting one database mustn't take it down |

---

## 8. Deep Dive 2: Idempotent Tasks and Backfill

> 🎤 "A bug was found in the aggregation. The last 3 months must be recomputed. How?"

### Idempotent tasks

```
❌ INSERT INTO sales_daily SELECT … WHERE date = '{{ ds }}'
   → a rerun adds duplicates

✅ INSERT OVERWRITE sales_daily PARTITION (date = '{{ ds }}') SELECT …
   → a rerun overwrites the partition with the same result
```

📘 A pipeline task must produce **the same result** when rerun for the same logical date. Then retries, manual reruns and backfills are safe.

### Backfill

| Step | How |
|:-----|:----|
| Create DAG runs for the dates 2026-09-01…2026-11-29 | 90 logical dates |
| Limit parallelism (`max_active_runs`) | 90 simultaneous runs would overload the cluster and the databases |
| Run only the affected tasks and everything downstream | Don't recompute unaffected branches |
| Low priority | Don't interfere with the current nightly runs |

| Related concepts | Meaning |
|:-----------------|:--------|
| **Catchup** | A DAG enabled after a pause automatically creates the missed runs (can be disabled) |
| Clearing and rerunning a task | Rerunning a specific task and its descendants for a date |

### Waiting for data

📘 A task "wait until the partner's exchange rates appear" may wait for hours. If it occupies a worker slot, hundreds of waiting tasks will block the cluster. **Deferrable operators**: the task releases its slot, and a lightweight process (the triggerer) checks the condition asynchronously and returns the task to the queue once the data appears. The alternative is **data-aware triggering**: a DAG starts on the event "the partition is ready" rather than on a timer.

---

## 9. Deep Dive 3: Durable Execution and the Event History

> 🎤 "An order process waits 5 days for approval. Meanwhile workers restarted dozens of times. How does the process 'remember' where it stopped?"

### The event history

```
Process order-A1042:
  1  WorkflowStarted        { order }
  2  ActivityScheduled      charge_payment
  3  ActivityCompleted      charge_payment → { payment_id: p_77 }
  4  ActivityScheduled      reserve_stock
  5  ActivityCompleted      reserve_stock → ok
  6  SignalWaitStarted      manager_approval (a 7-day timeout)
     … 5 days, the workers restarted …
  7  SignalReceived         manager_approval → { approved: true }
  8  ActivityScheduled      create_shipment
```

### Replay

```mermaid
sequenceDiagram
    participant H as History service
    participant W as Worker (a new one)
    participant A as Activity

    H->>W: A task for process order-A1042 + the history (events 1–7)
    W->>W: Run the process code from the start
    Note over W: charge_payment → result from history (event 3), do NOT call it<br/>reserve_stock → from history (event 5)<br/>wait_signal → from history (event 7: approved)
    W->>W: Reached create_shipment — it isn't in the history
    W->>H: Command: schedule create_shipment
    H->>H: Record event 8
    H->>A: Enqueue the activity task
```

📘 **Durable execution**: the process code is an ordinary function, but each of its interactions with the outside world (an activity, a timer, a signal) is recorded in the history. After a failure, the code runs again, and the results of steps that already happened are taken from the history — this restores all of the state, including local variables. It's the same idea as [durable execution for agents](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/04_Design%20an%20Agentic%20AI%20System/README.md#7-deep-dive-1-the-agent-loop-and-durable-execution).

| Advantage | Why |
|:----------|:----|
| A process is ordinary code | Conditions, loops, error handling without a hand-written state machine |
| Waiting doesn't occupy a worker | The process "sleeps" as a history record and a timer |
| Recovery is automatic | Any worker can continue the process |
| A complete audit trail | The history — what happened and when |

---

## 10. Deep Dive 4: Determinism and Versioning

> 🎤 "Why must the process code be deterministic? And how do you change the code if processes live for months?"

### Determinism

📘 Replay works only if the code, when re-executed, makes **the same decisions** and issues **the same commands** in the same order. Otherwise the history and the code diverge.

| ❌ Not allowed in process code | ✅ Instead |
|:-------------------------------|:-----------|
| `datetime.now()` | `workflow.now()` — time from the history |
| `random()` | Engine functions that record the result in the history |
| Network calls, reading a DB | Activities |
| Iterating a set in an undefined order | A deterministic order |
| OS-level multithreading | The engine's built-in concurrency features |

### Versioning

```
A process started on October 1 with code v1: charge → reserve → ship
On October 15, v2 shipped: charge → fraud_check → reserve → ship
The process from October 1 continues on a v2 worker:
  during replay, after charge the v2 code calls fraud_check,
  but in the history, charge is followed by reserve → a history mismatch ❌
```

| Solution | How |
|:---------|:----|
| **A version marker in the code** | `if workflow.version("add-fraud-check") >= 1: fraud_check()` — old processes take the old branch, new ones the new branch; the version is recorded in the history |
| **Pinning a process to a worker build** | A process runs on workers of the build it started on; new processes go to the new build |
| Removing old branches | Once every process of the old version has finished |
| **Continue-as-new** | Endless processes (a multi-year subscription) periodically restart with fresh state — the history doesn't grow forever, and they pick up new code |

> [!IMPORTANT]
> **Senior+ signal:** name **determinism** as a requirement of replay, and **versioning** as the main operational difficulty of durable execution: processes live longer than the code between releases.

---

## 11. Deep Dive 5: Activities, Retries and Timeouts

> 🎤 "An activity charges money. The worker crashed after the charge but before reporting. What happens?"

📘 An activity runs **at least once**: if its result isn't recorded in the history, the engine retries it. So side-effecting activities must be **idempotent** — the key `workflow_id + activity_id` is passed to the payment service (like `run_id` in [the scheduler](../03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md#9-deep-dive-3-exactly-once-in-practice)).

### Timeouts

| Timeout | What it bounds | Why |
|:--------|:---------------|:----|
| Schedule-to-start | Waiting in the queue | No workers — notice quickly |
| **Start-to-close** | One attempt's execution | A hung call |
| **Heartbeat** | The interval between a long activity's heartbeats | A crashed worker is detected in seconds, not an hour |
| Schedule-to-close | The whole time, including retries | The step's overall budget |

### Retries and errors

| Decision | Why |
|:---------|:----|
| A retry policy with exponential backoff | Transient errors |
| **Non-retryable errors** (business errors: "the card was declined") | Don't retry; handle them in the process code |
| Compensations | Undoing completed steps — a saga (see [11-distributed-transactions](../../../01_Fundamentals/11_Distributed%20transactions/README.md#13-workflow-engines)) |
| Heartbeats carrying progress | Retrying a long activity resumes from the saved progress |

---

## 12. Deep Dive 6: The Architecture of a Durable Execution Engine

> 🎤 "How is an engine like Temporal itself built, for 10 million processes?"

| Component | Role |
|:----------|:-----|
| **Frontend** | Accepting API calls, limits, routing |
| **The history service** | Owns process shards (workflow_id → shard); appends events, keeps mutable state, schedules tasks and timers |
| **The task queue service** (matching) | Queues of process and activity tasks; workers take tasks via **long polling** |
| **Storage** | History and state (Cassandra, MySQL, PostgreSQL), sharded |
| **Application workers** | The process and activity code — run by the customer, not inside the engine |

### How it works

| Mechanism | Why |
|:----------|:----|
| A shard belongs to one history service host (membership, leases) | A process's events are handled sequentially, without conflicts |
| An event and the state change — **in one shard transaction** | Consistency |
| **A transfer queue** in the same transaction → then into the task queue service | Like an outbox: a task isn't lost or created without an event |
| **A timer queue** with a time index | Millions of timers fire on time (as in [the scheduler](../03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md#7-deep-dive-1-finding-jobs-that-are-due)) |
| Handing a task synchronously to a waiting worker | Minimal latency if a worker is already polling |
| Workers pull tasks themselves | Backpressure, and workers live in the customer's network |

---

## 13. Deep Dive 7: The Architecture of a Data Pipeline Orchestrator

> 🎤 "And how is an orchestrator like Airflow built?"

| Component | Role | Bottleneck |
|:----------|:-----|:-----------|
| **Parsing DAG files** | DAG code is executed to obtain the structure | Heavy top-level code in a DAG file slows down the whole scheduler |
| **The scheduler** | Creates runs, checks dependencies, enqueues tasks | The metadata DB |
| **The executor** | Celery (a worker pool) or Kubernetes (a pod per task) | Pod startup time |
| **The metadata DB** | Every state | The main bottleneck with many tasks |
| The triggerer | Async waiting for deferred tasks | — |

| Decision | Why |
|:---------|:----|
| **Several schedulers** with row locks (`SELECT … FOR UPDATE SKIP LOCKED`) | Fault tolerance and scale without double-scheduling |
| Lightweight DAG files | Fast parsing |
| Heavy work — in Spark, SQL, containers | The orchestrator only coordinates; it doesn't compute |
| Pools and limits | Protecting shared resources |
| SLAs and alerts | "The mart wasn't refreshed by 07:00" |

> [!WARNING]
> A common mistake is passing large data between tasks through the orchestrator's mechanism (XCom and the like). The orchestrator stores metadata; data must live in storage, with tasks passing references.

---

## 14. Deep Dive 8: Observability, Multi-Tenancy and Choosing a Tool

### Observability

| Capability | Why |
|:-----------|:----|
| A DAG graph with task states by date | Where the nightly pipeline failed |
| A process's history | Why an order got stuck |
| **Search by attributes** (customer, status, amount) | Find every order waiting for approval for more than 3 days |
| Metrics: task latency, retries, duration | Platform health |
| Alerts to owners | Failed DAGs, missed SLAs |

### Multi-tenancy

| Decision | Why |
|:---------|:----|
| Namespaces for teams | Isolating processes and quotas |
| Per-namespace rate limits | One looping process doesn't take down the engine |
| A team's own task queues and workers | Execution isolation |

### What to choose

| Task | Tool |
|:-----|:-----|
| Nightly data pipelines with dependencies and backfill | Airflow, Dagster |
| Long-lived business processes, sagas, waiting for people | Temporal, Cadence, Step Functions |
| Continuous event processing | [Stream processing](../01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) |
| Single jobs on a schedule | [The job scheduler](../03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md) |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| A non-idempotent pipeline task | Duplicates on retry | Overwriting the logical date's partition |
| "Now" inside a task | A wrong backfill | The logical date |
| A 90-day backfill all at once | An overloaded cluster | max_active_runs, low priority |
| Waiting tasks hold workers | Blockage | Deferrable operators, data-aware triggering |
| A process worker crashes | Lost state | The history and replay |
| Non-deterministic code | A history mismatch | Determinism rules, replay tests |
| Changing the code of running processes | Breakage | Version markers, pinning to a build |
| An endless history | Slow replay | Continue-as-new |
| Retrying a charging activity | A double charge | An idempotency key |
| The metadata DB is overloaded | Every DAG slows down | Lightweight DAGs, scaling the DB, fewer tiny tasks |

---

## 16. What Changes at 10x Scale

> 🎤 "100 million active processes and 50 million pipeline tasks per day?"

| Change | Why |
|:-------|:----|
| More history shards and engine clusters per namespace | Scale and isolation |
| Archiving finished histories to object storage | Volume |
| Pipeline orchestrator cells per team | One cluster's metadata DB can't cope |
| Data-aware triggering instead of schedules | Less idle waiting |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Sagas and workflow engines | [11-distributed-transactions](../../../01_Fundamentals/11_Distributed%20transactions/README.md) | The basis |
| Unique runs and idempotency | [Tier 2 · 4F · 03](../03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.md) | Activities, timers |
| Durable execution for agents | [Tier 2 · 4E · 04](../../E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/04_Design%20an%20Agentic%20AI%20System/README.md) | The same principle |
| Batch processing | [Tier 2 · 4F · 02](../02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.md) | What pipelines run |
| Idempotency | [10-idempotency](../../../01_Fundamentals/10_Idempotency/README.md) | Retrying steps |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **A DAG** | A graph of tasks with dependencies |
| **A trigger rule** | When a task runs relative to its parents |
| **The logical date** | The data period a run processes |
| **Backfill and catchup** | Runs for past periods |
| **A deferrable operator** | Waiting without occupying a worker |
| **Durable execution** | Process code with durable state |
| **The event history** | A log of the process's interactions with the world |
| **Replay** | Restoring state by re-executing the code |
| **Process determinism** | The same decisions on replay |
| **A version marker** | Branching the code for old and new processes |
| **Continue-as-new** | Restarting a long process with a fresh history |
| **An activity** | A side-effecting step, executed at least once |
| **Activity timeouts** | Schedule-to-start, start-to-close, heartbeat |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Why not write a business process as a state machine in a database with a queue?</b></summary>

You can, and for simple processes people do. But timers, retries, timeouts, compensations, versions, visibility and recovery then have to be hand-written for every process — with subtle bugs. An engine provides them once, for everyone.
</details>

<details>
<summary><b>How does Step Functions differ from Temporal?</b></summary>

Step Functions is a managed service where a process is described as a state machine in JSON/YAML; less to operate, but limited expressiveness and cloud lock-in. Temporal treats a process as code, with flexibility and portability, but the cluster must be operated (or a cloud version used).
</details>

<details>
<summary><b>How do you test durable execution processes?</b></summary>

Unit tests with mocked activities and controlled time (skipping 7 days instantly); **replay tests**: running the new code version over saved histories of real processes to catch determinism violations before rollout.
</details>

<details>
<summary><b>How do you "run a DAG when a partition appears in the lake"?</b></summary>

Data-aware triggering: the storage, or the pipeline writing the partition, publishes a "dataset updated" event, and the orchestrator starts the dependent DAGs. This beats sensors that periodically check whether the data exists.
</details>

<details>
<summary><b>Can durable execution be used for data pipelines?</b></summary>

It can, but pipeline tools provide data-specific conveniences: logical dates, backfill, visualization by date, integrations with Spark and storage. Conversely, Airflow is a poor fit for processes that wait weeks for events.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| One tool for everything | Inconvenience or unreliability | Pipelines and business processes — different tools |
| `INSERT` instead of overwriting a partition | Duplicates on retry | Idempotent tasks |
| "Now" inside tasks | A wrong backfill | The logical date |
| Sensors occupying workers | A blocked cluster | Deferrable operators |
| Heavy code at DAG parse time | A slow scheduler | Lightweight definitions |
| Passing data through the orchestrator | An overloaded metadata DB | References to storage |
| `now()` and network calls in process code | Broken replay | Activities and the engine's API |
| Changing code without versions | A history mismatch | Version markers |
| Non-idempotent activities | Double effects | Idempotency keys |
| Endless processes without continue-as-new | A huge history | Periodic restarts |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Two worlds. Data pipelines (Airflow): scheduled DAGs; the scheduler creates runs with a logical date, and tasks move through states (scheduled → queued → running → success / up_for_retry / failed / upstream_failed) by trigger rules; tasks are idempotent — they overwrite their logical date's partition and don't use "now", so retries and backfill are safe (with max_active_runs and low priority); waiting for data — via deferrable operators or event triggers; several schedulers with row locks, heavy work in Spark/SQL, data passed by reference. Business processes (Temporal): a process is ordinary code; every interaction (an activity, a timer, a signal) is an event in the history; after a failure, the code is replayed with results taken from the history — so the code is deterministic (time and randomness via the engine, I/O in activities), and changes go through version markers, pinning to a build, and continue-as-new. Activities — at-least-once with an idempotency key, schedule-to-start, start-to-close and heartbeat timeouts, non-retryable business errors and compensations. The engine: a history service with shards by workflow_id, the event + state + transfer queue in one transaction, a task queue service with long polling, a timer queue; search by attributes, namespaces and limits.

### Self-check

- [ ] I can tell data pipelines and durable execution apart
- [ ] I can describe task states and trigger rules
- [ ] I can explain the logical date and idempotent tasks
- [ ] I can plan a backfill
- [ ] I can explain waiting without occupying workers
- [ ] I can explain the event history and replay with an example
- [ ] I can name the rules of determinism
- [ ] I can change running processes' code via versions
- [ ] I can describe activity timeouts and idempotency
- [ ] I can describe the engine's architecture and choose a tool

### Further reading

- Temporal documentation: the event history, determinism, versioning
- Apache Airflow documentation: the logical date, backfill, deferrable operators
- Maxime Beauchemin, *Functional Data Engineering — a modern paradigm for batch data processing* (2018)
- Uber Engineering articles on Cadence
- The [11-distributed-transactions](../../../01_Fundamentals/11_Distributed%20transactions/README.md) topic
