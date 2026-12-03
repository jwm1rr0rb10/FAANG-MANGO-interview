**English** | [Русский](README.ru.md)

# Tier 2 · 4J · 01. A Telemetry Pipeline for Millions of Sensors

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** on-device collection (a ring buffer, a "black box", priority queues), the data transfer budget, encoding and compressing time series, selective upload and fleet campaigns (triggers), intermittent connectivity and edge ingestion, device identity, decoding via a signal catalog and firmware versions, device time and late data, storage (a lake, a TSDB, a vehicle's timeline), anomaly detection on board and across the fleet, the specifics of rocket telemetry (a narrow link, a prioritized stream, a full onboard recorder), security and privacy
> **Builds on:** [Tier 2 · 4C · 06 Time-series DB](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md#7-deep-dive-2-gorilla-compression), [Tier 2 · 4F · 01 Stream Processing](../../F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md#8-deep-dive-2-time-and-watermarks), [Tier 2 · 4F · 05 Clickstream](../../F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md#7-deep-dive-1-collecting-events), [Tier 2 · 4H · 02 Logs](../../H.%20Observability/02_Design%20a%20Log%20Aggregation%20Pipeline/README.md), [Tier 2 · 4G · 07 Experimentation](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md)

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
7. [Deep Dive 1: On-Device Collection and Buffering](#7-deep-dive-1-on-device-collection-and-buffering)
8. [Deep Dive 2: Encoding and Compression](#8-deep-dive-2-encoding-and-compression)
9. [Deep Dive 3: Selective Upload and Fleet Campaigns](#9-deep-dive-3-selective-upload-and-fleet-campaigns)
10. [Deep Dive 4: Connectivity and Ingestion](#10-deep-dive-4-connectivity-and-ingestion)
11. [Deep Dive 5: Processing: Decoding, Time, Duplicates](#11-deep-dive-5-processing-decoding-time-duplicates)
12. [Deep Dive 6: Storage and Queries](#12-deep-dive-6-storage-and-queries)
13. [Deep Dive 7: Anomaly Detection](#13-deep-dive-7-anomaly-detection)
14. [Deep Dive 8: Rocket Telemetry, Security and Privacy](#14-deep-dive-8-rocket-telemetry-security-and-privacy)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

We collected server metrics in [the metrics system](../../H.%20Observability/01_Design%20a%20Metrics%20and%20Alerting%20System/README.md) — there the servers are close by, and the network is fast and free. Vehicle and rocket telemetry works differently: **devices move**, connectivity is **intermittent and metered**, and **orders of magnitude more** data is produced on board than can be transmitted. The main question here isn't "how to store it" but **"what exactly to send"**.

Companies with large vehicle fleets have publicly described a "data engine" approach: vehicles collect everything locally and upload to the cloud mostly what engineers need — via **triggers** and **campaigns**. Rocket telemetry applies the same idea in an extreme form: the full stream is written to an onboard recorder, and only a prioritized part travels over the narrow radio link in real time.

| What's tested | Where it shows up |
|:--------------|:------------------|
| "Edge-first" thinking | Buffering, priorities, on-device decisions |
| Working with a constrained link | The transfer budget, compression, selection |
| Encoding time series | Deltas, quantization, sending on change |
| Distributed device configuration | Campaigns, triggers, signed settings |
| Ingesting from millions of devices | Intermittent connectivity, duplicates, ordering |
| Working with time | Device clocks, delays of days |
| Fleet analytics | Anomalies, cohort comparison |

> [!TIP]
> A good opening: "I'll compute how much data is produced on board and how much we can transmit. The tens-of-times gap determines the architecture: **the decision about what to send is made on the device**, and the cloud steers those decisions through campaigns."

---

## 1. Problem Statement

> 🎤 "Design a telemetry pipeline for a fleet of 5 million vehicles: each has ~5,000 signals (speed, battery, temperatures, driver assistance systems), some at up to 100 Hz. Connectivity is cellular (metered) and Wi-Fi at home. Separately: how would you build telemetry for a rocket launch — thousands of sensors at high rates and a narrow link to the ground?"

**Scenarios:**

```
A vehicle drives without coverage for 2 hours in the mountains → data accumulates on board and uploads once coverage returns
Hard braking > 0.8 g → 10 seconds before and after the event, for key signals, are sent with priority
Engineers: "collect 1,000 cases of emergency braking on wet roads from model X vehicles"
One battery cell's voltage slowly diverges from the others → a service warning weeks before failure
New firmware on 1% of the fleet raised the motor temperature → detected by comparing cohorts within a day
A rocket: mission control sees key parameters in real time with < 1 s latency, and the full data after the flight
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 4 min |
| API and data | 4 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| Fleet size? | 5M vehicles | Millions of connections |
| Signals? | ~5,000 per vehicle, at rates from 0.1 to 100 Hz | A huge volume on board |
| Connectivity? | Cellular with a cap, Wi-Fi at home | A transfer budget, offloading via Wi-Fi |
| What's urgent? | Safety events, critical failures — minutes | Priorities |
| What's for engineers? | Targeted data collection by condition | Campaigns and triggers |
| Onboard storage? | Hundreds of MB to a few GB for telemetry | A ring buffer, queues |
| Privacy? | Location is sensitive data | Minimization, consent |
| The rocket? | Thousands of channels at up to 1 kHz, a link of a few Mbps | A prioritized stream + an onboard recorder |

### Functional requirements

1. Collecting signals on board at configurable rates.
2. Buffering when there's no connectivity, with prioritized upload.
3. Event snapshots (a "black box": before and after an event).
4. Campaigns: remotely specifying which data to collect, under which conditions, from which vehicles.
5. Ingestion, decoding, storage, queries.
6. Anomaly detection on board and across the fleet.
7. A specific vehicle's timeline for service and support.
8. Real-time launch telemetry with full recovery after the flight.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| The transfer budget | E.g. ≤ 50 MB per day over cellular per vehicle | The cost of connectivity |
| Urgent event latency | Minutes (when connected) | Safety |
| No loss of what matters | Urgent data survives a lack of connectivity | Investigations |
| Impact on the vehicle | Collection doesn't disturb onboard systems | Safety |
| Scale | Millions of devices, GB/s of ingestion | The fleet grows |
| Security | Authentic devices and signed settings | Forged data and commands |

---

## 3. Capacity Estimates

⏱️ 4 min

### How much is produced on board

```
5,000 signals × 10 Hz on average × 4 B = 200 KB/s per vehicle
Per hour of driving: 720 MB
The fleet: 5M vehicles × ~1 h of driving a day × 720 MB ≈ 3.6 PB per day ❌ impossible to transmit
```

### How much can be transmitted

```
A budget of 50 MB per day per vehicle → 5M × 50 MB = 250 TB per day
→ ~2.9 GB/s of ingestion on average, peaking during commute hours
The volume must shrink ~15×: compression + aggregation + selective upload
```

### The rocket

```
5,000 channels × 1,000 Hz × 2 B = 10 MB/s ≈ 80 Mbps
The radio link to the ground is a few Mbps → only a small, prioritized part is sent in real time
The full stream goes to the onboard recorder
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Tens of times more is produced than can be sent | On-device decisions, campaigns, priorities |
| Hundreds of TB per day at ingestion | Scalable ingestion, Kafka, a data lake |
| Connectivity is intermittent | Buffers, retries, duplicates, delays |
| The rocket's link is narrow | A prioritized stream + a recorder |

---

## 4. API

⏱️ 2 min

### Device → cloud

```protobuf
message TelemetryBatch {
  string vehicle_id = 1;
  uint64 seq = 2;                 // a monotonic batch number — for duplicates and gaps
  string firmware = 3;            // the version → the signal schema
  int64  base_time_ns = 4;        // the batch's start time (GPS)
  repeated SignalChunk chunks = 5;
  Priority priority = 6;          // SAFETY | DIAGNOSTIC | CAMPAIGN | ROUTINE
}
message SignalChunk {
  uint32 signal_id = 1;           // from the signal catalog
  bytes  encoded = 2;             // time deltas + quantized values, compressed
}
```

### Cloud → device: a campaign

```yaml
campaign: hard-braking-rain-2026-11
target: { model: X, firmware: ">=2026.44", fraction: 0.01, region: [EU] }
trigger: "decel_g > 0.8 AND wiper_state != OFF"
capture: { signals: [speed, decel_g, brake_pressure, abs_state, wiper_state], pre: 10s, post: 10s }
limits: { max_events_per_vehicle: 3, upload: wifi_preferred, expires: 2026-12-15 }
signature: <the campaign service's signature>
```

### Engineers' queries

```sql
SELECT vehicle_id, ts, cell_voltage_min, cell_voltage_max
FROM telemetry.battery WHERE model = 'X' AND date = '2026-11-30' AND cell_voltage_max - cell_voltage_min > 0.15;
```

---

## 5. Data Model

⏱️ 2 min

| Data | Where | Why |
|:-----|:------|:----|
| **The signal catalog** (id, name, units, type, resolution, rate, priority, firmware versions) | A schema registry | Decoding and consistency |
| A ring buffer of the last minutes | RAM / flash on board | A "black box" for events |
| Upload queues by priority | Flash on board | Surviving a lack of connectivity |
| A device registry (model, firmware, region, certificate) | A DB | Authentication and targeting |
| Campaigns and their results | A DB + storage | Managing collection |
| **Raw data** | A lake (Parquet), partitioned by date, model, signal group | The main archive |
| Fleet aggregates | A TSDB | Dashboards and alerts |
| Events (trigger firings, failures) | An event store | Investigations, anomalies |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart LR
    subgraph CAR["🚗 The vehicle"]
        ECU["ECUs and sensors<br/>(CAN / Ethernet buses)"] --> COL["The collector:<br/>rates, a ring buffer,<br/>rules and triggers"]
        COL --> Q["Upload queues<br/>by priority (flash)"]
    end
    Q -->|"cellular / Wi-Fi<br/>mTLS"| EDGE["🌐 Regional<br/>ingestion points"]
    EDGE --> K[["📨 Kafka"]]
    K --> PROC["⚙️ Processing:<br/>decoding via the catalog,<br/>time, duplicates, enrichment"]
    PROC --> LAKE[("🗃️ The data lake<br/>(raw signals)")]
    PROC --> TSDB[("📈 TSDB<br/>fleet aggregates")]
    PROC --> ANOM["🔎 Anomalies<br/>and cohort comparison"]
    ANOM --> ALERT["🚨 Alerts, service"]
    CAMP["🎯 The campaign service"] -->|"signed configurations"| EDGE
    EDGE -.->|"distributing configurations"| COL
    CAT[("📚 The signal catalog")] -.-> PROC
```

🗣️ "Key decisions:
- **on board**, the collector samples signals at the required rates, keeps a ring buffer of the last minutes, evaluates rules and campaign triggers, and puts data into **priority queues** on flash;
- **upload** — over cellular for urgent data, over Wi-Fi for bulk data; the connection uses mTLS with the device's certificate;
- **regional ingestion points** → Kafka → **processing** with decoding via the signal catalog and firmware version, time correction, dedup;
- **a data lake** for raw data, **a TSDB** for fleet aggregates, **anomalies** — comparing vehicles and cohorts;
- **the campaign service** distributes signed collection configurations to a selected part of the fleet."

---

## 7. Deep Dive 1: On-Device Collection and Buffering

> 🎤 "There's no connectivity for two hours. How do you avoid losing what matters?"

### The ring buffer and the "black box"

```
A ring buffer in RAM: the last ~60 seconds of every key signal at a high rate
An event (hard braking, an airbag deployment, a system error):
  → a snapshot: 10–30 s before the event (from the buffer) + 10–30 s after
  → into a high-priority queue
Without events, the buffer simply gets overwritten — nothing is stored or sent
```

### Priority queues

| Priority | What | Policy |
|:---------|:-----|:-------|
| **SAFETY** | Crashes, safety system activations | Immediately on any connectivity, kept until acknowledged |
| **DIAGNOSTIC** | Error codes, component failures | Quickly, over cellular |
| CAMPAIGN | Campaign data | Usually over Wi-Fi, within the budget |
| ROUTINE | Aggregates (per-minute averages) | Over Wi-Fi or within a small cellular budget |

| Decision | Why |
|:---------|:----|
| **Persistent queues on flash** | A vehicle reboot doesn't lose data |
| A flash space budget | On overflow, low-priority data is deleted first |
| **Accounting for flash wear** | Frequent rewriting wears out memory — write in batches, cap the volume |
| Server acknowledgment before deletion | No loss |
| A collector with limited CPU and memory | Don't disturb onboard systems |
| Isolation from critical systems | Telemetry collection must not affect vehicle control |

---

## 8. Deep Dive 2: Encoding and Compression

> 🎤 "How do you shrink the volume several times over without losing important information?"

### Techniques

| Technique | How | Effect |
|:----------|:----|:-------|
| **Time deltas** | Samples are regular (every 10 ms) → the delta-of-delta is almost always 0 | Time is almost free (as in [Gorilla](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md#7-deep-dive-2-gorilla-compression)) |
| **Quantization** | A value at the sensor's resolution: speed with 0.1 km/h precision → int16, not float32 | 2× |
| **Value deltas** | Slowly changing signals → small differences → variable length | Often 1 byte per sample |
| **Sending on change** (a deadband) | Send only if the value changed by more than a threshold | Temperatures and states — tens of times |
| **Aggregation** | For routine data — min, max, average per minute instead of 6,000 samples | Hundreds of times |
| Columnar packing per signal | Similar values side by side — better compression | 2–3× |
| General compression (zstd) on top | Residual redundancy | 1.5–3× |

### An example

```
Wheel speed, 100 Hz:
  float32 + an int64 timestamp per sample:  1,200 B/s
  time as delta-of-delta ≈ 0, the value as int16 with a 0.1 step:  ~200 B/s
  value deltas (variable length, ~1 byte):  ~100 B/s
  + zstd per batch:  ~50 B/s
→ ~24× smaller with no loss of sensor precision
```

> [!WARNING]
> Aggregation and sending on change **lose** information: a per-minute average hides a brief spike. So for events, a full snapshot from the ring buffer is kept, and aggregates are only for the routine picture.

---

## 9. Deep Dive 3: Selective Upload and Fleet Campaigns

> 🎤 "Engineers need thousands of cases of a specific on-road situation. How do you collect them without uploading everything?"

### Campaigns

```mermaid
sequenceDiagram
    participant E as Engineer
    participant C as The campaign service
    participant V as Vehicles (1% of model X)
    participant L as The data lake

    E->>C: A condition, signals, a window, a goal (1,000 events), a deadline
    C->>C: Checks: budget, privacy, load on vehicles, signature
    C->>V: A signed trigger configuration
    V->>V: The trigger fires on board → a snapshot from the ring buffer
    V->>L: Upload (Wi-Fi preferred)
    C->>C: An event counter, the goal is reached → the campaign stops
    L-->>E: The dataset is ready
```

| Decision | Why |
|:---------|:----|
| **The condition is evaluated on board** | Only interesting moments are sent, not everything |
| **Targeting**: model, firmware, region, a share of the fleet | The right vehicles, limited load |
| **Limits**: events per vehicle, volume, deadline | The connectivity and flash budget |
| Stopping when the goal is reached | Don't collect more than needed |
| Signing the configuration | A trigger can't be swapped to siphon off others' data |
| A privacy review | E.g. no recording of cabin cameras or exact routes without necessity |

📘 Companies with large fleets have described this approach as a "data engine" for machine learning: the model makes mistakes in a rare situation → engineers describe it → a campaign collects similar cases across the whole fleet → the data is labeled → the model is retrained.

---

## 10. Deep Dive 4: Connectivity and Ingestion

> 🎤 "Millions of vehicles connect over unreliable cellular networks. How do you organize ingestion?"

| Task | Solution |
|:-----|:---------|
| The protocol | Batches over MQTT or gRPC/HTTP2 on top of TLS; a persistent connection where coverage allows |
| **Device identity** | A unique certificate per vehicle, with the key in a secure module — mTLS; one vehicle's stolen certificate doesn't grant access to others |
| **Idempotent upload** | A batch number (seq) → the server accepts a retry without a duplicate |
| Large files (snapshots, video) | Resumable upload in parts |
| **Choosing the channel** | Urgent — cellular; bulk — wait for Wi-Fi |
| Regional ingestion points | Closer to the vehicles, data residency |
| **Backpressure** | The server is overloaded → "retry later" → the vehicle keeps accumulating in its queue |
| **A connection stampede** | The morning, when millions of vehicles head out, or recovery after an outage → random delays (jitter) and limits |

```
A 30-minute ingestion outage:
  vehicles accumulate data in their queues (flash is sized for hours)
  after recovery — connections spread out over time, urgent data first
  Kafka and processing catch up on the backlog
```

---

## 11. Deep Dive 5: Processing: Decoding, Time, Duplicates

### Decoding via the catalog

📘 Signal id 4711 may mean one thing in firmware 2026.40 and another in 2026.44 (the scale or units changed). So decoding uses **a versioned signal catalog**: (firmware, signal_id) → name, type, scale, units. New firmware doesn't ship without a catalog update.

### Time

| Problem | Solution |
|:--------|:---------|
| The vehicle's clock is inaccurate | GPS time when available; otherwise correction via send and receive times (as in [clickstream](../../F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md#7-deep-dive-1-collecting-events)) |
| Data arrives hours or days later | Processing by **event time**, windows with allowed lateness (see [stream processing](../../F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md#8-deep-dive-2-time-and-watermarks)), recomputing daily aggregates |
| Ordering | By event time and seq, not by receive time |

### Duplicates and gaps

| Decision | Why |
|:---------|:----|
| Dedup by (vehicle_id, seq) | A re-upload after a dropped connection |
| Detecting gaps in seq | Lost batches become visible — an alert on systematic losses |
| Enrichment | Model, firmware, region, vehicle configuration — from the registry |

---

## 12. Deep Dive 6: Storage and Queries

> 🎤 "Where do you store hundreds of terabytes a day, and how does an engineer find one vehicle's data?"

| Store | What | Why |
|:------|:-----|:----|
| **The data lake** (Parquet / Iceberg) | Raw signals, partitioned by date and model, sorted by vehicle and time | Cheap, large analytical queries (Spark, Trino) |
| **A TSDB** | Fleet aggregates: average temperature by model and region, error rates by firmware | Dashboards and alerts |
| **A vehicle's timeline** | One vehicle's events, errors, updates, service visits | Support and service: "what happened to vehicle X" |
| An event store | Trigger firings, snapshots | Investigations |

> [!WARNING]
> A vehicle_id label in a TSDB with 5M vehicles × thousands of signals is a cardinality explosion (see [the TSDB](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md#6-deep-dive-1-cardinality)). Per-vehicle data goes into the lake and columnar stores, while the TSDB holds aggregates by model, region and firmware.

| Decision | Why |
|:---------|:----|
| Storage tiers and retention by data type | Raw high-rate data — months, aggregates — years, safety events — longer |
| A columnar format with good compression | Volume and scan speed |
| Indexes by vehicle and time | Fast "one vehicle for one day" queries |

---

## 13. Deep Dive 7: Anomaly Detection

> 🎤 "How do you notice that a battery is about to fail, or that new firmware broke something?"

### On board

| Mechanism | Why |
|:----------|:----|
| Thresholds and rate of change | An immediate reaction and an event snapshot |
| Lightweight models on the device | Recognizing complex patterns without transmitting data |
| An upload trigger on an anomaly | Detailed data on exactly this case |

### In the cloud

| Approach | Example |
|:---------|:--------|
| **Comparing a vehicle with itself over time** | A cell's voltage slowly diverges from its neighbors → a warning weeks ahead |
| **Comparing with similar vehicles** | The temperature is higher than for vehicles of the same model in the same climate |
| **Comparing firmware cohorts** | New firmware on 1% of the fleet: the cohort's metrics against a control (like [experiments](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md)) → a regression is visible within a day |
| Failure prediction models | Planned maintenance instead of a breakdown |

| Decision | Why |
|:---------|:----|
| Accounting for context (climate, driving style, vehicle age) | Fewer false positives |
| A confidence threshold and confirmation | The owner doesn't get false alarms |
| Feedback from service (whether the failure was confirmed) | Improving the models |

> [!IMPORTANT]
> **Senior+ signal:** connect telemetry with **firmware rollouts**: an update is rolled out to a small share of the fleet, and comparing cohorts via telemetry is the main way to catch a regression before it affects everyone (the next problem — OTA updates).

---

## 14. Deep Dive 8: Rocket Telemetry, Security and Privacy

### Launch telemetry

| Characteristic | Solution |
|:---------------|:---------|
| Thousands of high-rate channels, a link many times narrower | **A prioritized real-time stream**: critical parameters (pressures, temperatures, trajectory, engine state) in fixed slots of the telemetry frame |
| Full data is needed for analysis | **An onboard recorder** writes everything; the data is recovered after the flight (a later downlink, a recovered stage) |
| Latency for mission control | < 1 second from sensor to screen; real-time limit checking |
| Ground stations | Handing the stream between stations along the trajectory, merging streams with dedup |
| Interference and losses | Checksums (CRC), forward error correction (FEC), frame numbers |
| An in-flight anomaly | Automatically reallocating frame priorities to the subsystem with the problem |

📘 The main idea is the same as for vehicles: **everything is written on board, and the prioritized part goes over the link**, with priorities that can change based on events.

### Security

| Measure | Why |
|:--------|:----|
| A certificate and a key in a secure module on every device | Forging data on behalf of a vehicle |
| **Signed configurations and campaigns** | An attacker can't send out a "upload everything" trigger |
| Encryption in transit and at rest | Confidentiality |
| Revoking compromised devices' certificates | Isolation |

### Privacy

| Measure | Why |
|:--------|:----|
| Location — minimal, and with consent | Routes reveal home, work, habits |
| Coarsening coordinates in aggregates | Analytics without exact routes |
| Cameras and the cabin — only under explicit rules and consents | Especially sensitive data |
| Tracking the data in a catalog and deleting it on request | See [the privacy-aware store](../../I.%20Security%20and%20Privacy/03_Design%20Privacy-Aware%20User%20Data%20Storage/README.md) |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| Sending everything | Petabytes per day, enormous bills | On-board decisions, campaigns, compression |
| No connectivity for hours | Data loss | Persistent priority queues |
| Flash is full | Losing what matters | Delete low-priority data first |
| Flash wear | A vehicle memory failure | Batched writes, limits |
| Aggregates hide spikes | Missed events | Snapshots from the ring buffer |
| A connection stampede after an outage | Ingestion overload | Jitter, backpressure |
| A re-upload | Duplicates | seq and dedup |
| A wrong clock | Data in the wrong time | GPS time, correction |
| New firmware changed the signals | Wrong decoding | A versioned signal catalog |
| vehicle_id in the TSDB | A cardinality explosion | The lake for vehicles, the TSDB for aggregates |
| A forged trigger | Mass data extraction | Signed configurations |
| The rocket's narrow link | Losing critical real-time data | Priority slots, a recorder |

---

## 16. What Changes at 10x Scale

> 🎤 "50 million vehicles and 10× more signals?"

| Change | Why |
|:-------|:----|
| More computation and models on board | The link doesn't grow as fast |
| Federated analytics (aggregates computed on vehicles) | Less transmission and better privacy |
| Regional ingestion and storage clusters | Scale and residency |
| Automatically generating campaigns from model errors | Speeding up the "data engine" |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Time-series compression, cardinality | [Tier 2 · 4C · 06](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md) | Encoding, the TSDB |
| Event time, lateness | [Tier 2 · 4F · 01](../../F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) | Processing |
| Collecting from unreliable clients | [Tier 2 · 4F · 05](../../F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.md) | Buffers, clock correction |
| Pipelines with priorities and spikes | [Tier 2 · 4H · 02](../../H.%20Observability/02_Design%20a%20Log%20Aggregation%20Pipeline/README.md) | Ingestion |
| Cohort comparison | [Tier 2 · 4G · 07](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.md) | Firmware regressions |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Edge-first** | Decisions about data are made on the device |
| **A ring buffer / a "black box"** | The last minutes, for event snapshots |
| **Priority queues** | Urgent first, routine with what's left |
| **A transfer budget** | A per-device daily data cap |
| **Quantization, a deadband** | The sensor's resolution, sending on change |
| **A campaign and a trigger** | A remotely specified data collection condition |
| **The data engine** | The cycle: model error → collecting cases → training |
| **A versioned signal catalog** | Decoding per firmware |
| **Comparing firmware cohorts** | Detecting regressions |
| **A prioritized stream and an onboard recorder** | Rocket telemetry |
| **CRC, FEC** | Detecting and correcting link errors |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>Why not send everything over Wi-Fi, since it's free at home?</b></summary>

Not every vehicle is regularly on Wi-Fi, home links are limited, and storing petabytes a day in the cloud is expensive and pointless — engineers need specific situations, not everything. Wi-Fi is used for bulky but selected data.
</details>

<details>
<summary><b>How do you handle video from vehicle cameras?</b></summary>

Video is the most voluminous type: only short clips per campaign triggers, on-board compression, upload over Wi-Fi, strict privacy rules (faces, license plates), a separate pipeline for labeling and training.
</details>

<details>
<summary><b>How do you send a vehicle a remote command (e.g. "upload diagnostics now")?</b></summary>

Through the same control channel as campaigns: a signed, time-limited command, verified on the vehicle, with an acknowledgment of execution and a log. More on remote commands in the fleet management problem.
</details>

<details>
<summary><b>How is telemetry connected to OTA updates?</b></summary>

An update is rolled out in stages, and cohort telemetry shows whether metrics got worse (errors, temperature, energy consumption). A regression → halting the rollout and rolling back. That's the next problem's topic.
</details>

<details>
<summary><b>How does IoT sensor telemetry (factories, smart meters) differ from vehicles?</b></summary>

Stationary sensors usually have stable connectivity, fewer signals and less on-board compute; a gateway on site often aggregates and buffers. The principles are the same: buffering, compression, priorities, device identity.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Designing it like server metrics | Ignoring the narrow, metered link | Edge-first |
| Sending every signal | Petabytes and bills | Campaigns, aggregates, compression |
| Keeping the queue only in RAM | Loss on reboot | Persistent queues |
| One queue with no priorities | Routine data crowds out safety events | Priorities |
| Aggregates only | Spikes and events are lost | Snapshots from the ring buffer |
| float64 for every sample | Wasted volume | Quantization, deltas |
| Unsigned campaigns | A way to siphon off fleet data | Signatures |
| Receive time instead of event time | Wrong ordering and windows | GPS time, event time |
| Decoding without firmware versions | Wrong values | A signal catalog |
| vehicle_id as a TSDB label | A cardinality explosion | The lake + aggregates |
| Exact routes with no need for them | A privacy violation | Minimization and coarsening |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> On board, 5,000 signals × 10 Hz × 4 B = 200 KB/s are produced (720 MB per hour of driving, ~3.6 PB a day across the fleet), but only ~50 MB per vehicle per day can be sent (250 TB, ~2.9 GB/s) → an edge-first architecture. The vehicle's collector: rates per the catalog, a ring buffer of the last minutes (a "black box" before and after an event), persistent priority queues on flash (safety > diagnostics > campaigns > routine), accounting for wear, isolation from onboard systems. Encoding: delta-of-delta time, quantization to the sensor's resolution, value deltas, a deadband, aggregates for routine data, columnar packing + zstd (wheel speed ~24× smaller). Campaigns: signed triggers on part of the fleet, the condition evaluated on board, limits and a deadline, upload over Wi-Fi, stopping once the goal is reached — the "data engine". Ingestion: mTLS with the device's certificate, idempotent batches by seq, resumable uploads, backpressure and jitter against stampedes. Processing: decoding via a versioned catalog per firmware, GPS time, event time and allowed lateness, dedup. Storage: the lake for raw data and per-vehicle data, a TSDB for fleet aggregates, a vehicle timeline. Anomalies: on board and in the cloud — comparing with itself, similar vehicles and firmware cohorts. Rockets: prioritized frame slots in real time (< 1 s), a full onboard recorder, CRC/FEC, handoffs between stations.

### Self-check

- [ ] I can compute the gap between on-board volume and the transfer budget
- [ ] I can design a ring buffer and priority queues
- [ ] I can explain the encoding techniques and compute the compression
- [ ] I can design campaigns and triggers
- [ ] I can organize ingestion from millions of intermittently connected devices
- [ ] I can explain device identity and signed configurations
- [ ] I can solve the problems of time, duplicates and signal versions
- [ ] I can choose stores for different queries
- [ ] I can detect anomalies and firmware regressions
- [ ] I can describe the specifics of rocket telemetry

### Further reading

- Pelkonen et al., *Gorilla: A Fast, Scalable, In-Memory Time Series Database* (Facebook, VLDB 2015) — encoding series
- Public talks by electric vehicle makers on collecting fleet data for machine learning (the "data engine", triggers)
- AWS IoT FleetWise and Azure IoT documentation on vehicle data collection campaigns
- The CCSDS space telemetry standards (telemetry frames, error correction codes)
- The [Tier 2 · 4C · 06](../../C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.md) and [Tier 2 · 4F · 01](../../F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.md) walkthroughs
