**English** | [Русский](README.ru.md)

# Tier 2 · 4J · 03. A Fleet Management System

> **Level:** Hard · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** real-time vehicle tracking and a geospatial index, vehicle state (last known, data age), assigning jobs and consistency (one vehicle — one job), batch matching, routing and ETAs accounting for an EV's energy and charging stops, depot charging management under power limits and tariffs, remote commands (authorization, signatures, replay protection, TTLs, acknowledgments, safety on the vehicle's side), geofences with hysteresis, alerts and maintenance, working with offline vehicles, multi-tenancy and privacy
> **Builds on:** [Tier 1 · 11 Uber](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md#8-deep-dive-2-geospatial-indexes) ([matching](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md#10-deep-dive-4-matching-and-ride-offers)), [Tier 2 · 4J · 01 Telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md), [Tier 2 · 4J · 02 OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md#7-deep-dive-1-supply-chain-security), [Tier 2 · 4G · 08 Multi-tenant](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md), [10-idempotency](../../../01_Fundamentals/10_Idempotency/README.md)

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
7. [Deep Dive 1: Real-Time Tracking](#7-deep-dive-1-real-time-tracking)
8. [Deep Dive 2: Assigning Jobs](#8-deep-dive-2-assigning-jobs)
9. [Deep Dive 3: Routing and ETAs for EVs](#9-deep-dive-3-routing-and-etas-for-evs)
10. [Deep Dive 4: Charging Management](#10-deep-dive-4-charging-management)
11. [Deep Dive 5: Remote Commands](#11-deep-dive-5-remote-commands)
12. [Deep Dive 6: Geofences, Alerts and Maintenance](#12-deep-dive-6-geofences-alerts-and-maintenance)
13. [Deep Dive 7: Offline Vehicles and Consistency](#13-deep-dive-7-offline-vehicles-and-consistency)
14. [Deep Dive 8: Multi-Tenancy, Privacy and Scale](#14-deep-dive-8-multi-tenancy-privacy-and-scale)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

In [Uber](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md) we found the nearest driver and ran a trip. Fleet management is broader: companies (delivery, car sharing, corporate fleets, robotaxis) manage **hundreds of thousands of vehicles** that must be visible in real time, assigned to jobs, **charged** within power limits and tariffs, remotely unlocked and immobilized, and serviced before they break down.

The specifics of EVs and remote control make the problem more interesting: a route must account for **battery charge and charging stops**, and a remote "unlock" command is **a physical action** with a real cost of error, so it requires strict security and accounting for the fact that the vehicle may be offline.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Geospatial systems | A vehicle index, geofences |
| The state of distributed devices | Last known, age, offline |
| Consistency | One vehicle — one job |
| Optimization | Matching, routes, charging schedules |
| Command security | Signatures, replay protection, TTLs |
| Accounting for physical constraints | The battery, site power, on-vehicle safety |
| Multi-tenancy | Different customers' fleets |

> [!TIP]
> The key idea: "The vehicle is **the source of truth about its physical state** (where it is, how much charge it has, whether it's locked), and the server is the source of truth about **decisions** (which job is assigned, which command was sent). The link between them is unreliable, so everything comes with a data age, timeouts and acknowledgments."

---

## 1. Problem Statement

> 🎤 "Design a fleet management platform: 1 million vehicles belonging to different customers (delivery, car sharing, corporate fleets, a robotaxi pilot), mostly EVs. Needed: real-time tracking, assigning jobs, charge-aware routes, depot charging management, remote commands, geofences and alerts."

**Scenarios:**

```
A dispatcher sees their fleet's 2,000 vehicles on a map, updated every 5 seconds
A new delivery job → the nearest vehicle with enough charge for the route + a reserve is assigned
A 400 km route → the system inserts a stop at a fast charger, and the ETA accounts for charging time
50 vehicles charging at a depot whose site can handle 1 MW → by morning, those leaving earliest are charged
A car sharing customer taps "unlock" → the car opens within 2 seconds; the same command 3 hours later won't work
A vehicle left its allowed zone at night → an alert to the fleet manager
```

**Time plan:**

| Step | ⏱️ |
|:-----|:--:|
| Requirements | 5 min |
| Estimates | 3 min |
| API and data | 5 min |
| High-level design | 5 min |
| Deep dives | 25 min |
| Wrap-up | 2 min |

---

## 2. Clarifying Questions and Requirements

⏱️ 5 min

| My question | Interviewer's answer | What it changes and why |
|:------------|:---------------------|:------------------------|
| How many vehicles? | ~1M across hundreds of customers | Multi-tenancy, scale |
| Position frequency? | Every 5 s while moving, less often when parked | ~80,000 updates/s |
| Job types? | Deliveries, rides, relocations | Matching and routing |
| Vehicles? | Mostly EVs | Energy in routes, charging |
| Depots? | Sites with power limits | Charging schedules |
| Remote commands? | Unlock, lock, preconditioning, immobilizing | Command security |
| Connectivity? | Cellular, with dead zones and underground garages | Working offline |
| Privacy? | Drivers' locations outside working hours — not allowed | A privacy mode |

### Functional requirements

1. Ingesting vehicles' positions and state, a real-time map.
2. Finding vehicles near a point.
3. Jobs: creating, assigning, tracking, reassigning.
4. Routes and ETAs accounting for traffic and energy.
5. Charging management: depots, public stations, schedules.
6. Remote commands with acknowledgment.
7. Geofences, alerts, trip reports.
8. Predictive maintenance.
9. Roles and access for different customers.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Position freshness | Seconds | Dispatching |
| Assignment consistency | A vehicle never gets two jobs at once | Correct operations |
| Command latency | Seconds when connected | Car sharing: the customer is standing at the car |
| Command security | Only authorized, no replays, with a limited lifetime | Physical access to the vehicle |
| Availability | A platform failure doesn't stop the vehicles | Vehicles operate autonomously |
| Customer isolation | A customer sees only its own fleet | Multi-tenancy |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Vehicles:          1M; at peak ~40% moving → 400,000
Positions:         400,000 / 5 s = 80,000 updates/s, ~200 B → ~16 MB/s
Nearby searches:   thousands of queries/s from dispatching
ETAs and routes:   ~20,000 queries/s
Commands:          ~10,000 per minute (morning peaks in car sharing)
Geofences:         a check on every position update → 80,000/s × the number of nearby geofences

Energy (an example): a 75 kWh battery at 80% = 60 kWh; a 400 km route × 0.18 kWh/km = 72 kWh → charging is needed
A depot: 50 chargers × 150 kW = 7.5 MW of demand against a 1 MW site limit → ~20 kW per vehicle if all charge at once
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| 80,000 updates/s | Streaming ingestion, state in memory |
| Geo checks on every update | A cell-based index, checking only on cell changes |
| Charging demand 7.5× the limit | The charging schedule is an optimization problem |
| The battery constrains the route | Energy is part of routing |

---

## 4. API

⏱️ 2 min

### Vehicle ↔ platform (MQTT)

```
publish  fleet/{tenant}/{vehicle}/state     { ts, lat, lon, speed, heading, soc, status, odometer, seq }
subscribe fleet/{tenant}/{vehicle}/commands  ← signed commands
publish  fleet/{tenant}/{vehicle}/command-results  { command_id, result, ts }
```

### Dispatching

```http
POST /v1/jobs   { "type": "delivery", "pickup": {...}, "dropoff": {...}, "window": {...}, "vehicle_reqs": {...} }
GET  /v1/vehicles?near=52.23,21.01&radius=3km&status=available&min_soc=40
POST /v1/routes  { "vehicle": "v_81", "stops": [...], "energy_aware": true }
```

### Commands

```http
POST /v1/vehicles/v_81/commands
{ "type": "unlock", "ttl_s": 60, "idempotency_key": "rent-5521-unlock" }
→ 202 { "command_id": "cmd_9f", "status": "sent" }
GET  /v1/commands/cmd_9f   → { "status": "executed" | "failed" | "expired", "detail": "…" }
```

---

## 5. Data Model

⏱️ 3 min

| Data | Store | Why |
|:-----|:------|:----|
| The vehicle registry (customer, model, battery, equipment, keys) | A DB | Reference data |
| **Current state** (position, charge, status, last contact time, seq) | An in-memory store, sharded by vehicle | Read on every request |
| **The geo index**: a cell (H3) → vehicles | In memory, sharded by region | Nearby search |
| Position and trip history | A TSDB / data lake | Reports, investigations |
| **Jobs and assignments** | A transactional DB | Consistency |
| **Commands** (state: created → sent → delivered → executed / failed / expired) | A transactional DB | Tracking and auditing |
| Geofences (polygons) + a cell index | A DB + a cache | Containment checks |
| Charging sites, limits, schedules | A DB | Charging optimization |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    V["🚗 Vehicles"] -->|"MQTT, mTLS"| BR["📡 A broker cluster<br/>(persistent sessions)"]
    BR --> ING["State ingestion"]
    ING --> STATE[("⚡ Current state<br/>+ an H3 geo index")]
    ING --> STREAM["⚙️ Stream processing:<br/>geofences, alerts"]
    ING --> HIST[("🗃️ History")]
    DISP["🧭 Dispatching<br/>and matching"] --> STATE
    DISP --> ROUTE["🗺️ Routes and ETAs<br/>(traffic, energy)"]
    CHG["🔌 The charging optimizer"] --> STATE
    CMD["🔐 The command service:<br/>authorization, signing, TTL"] --> BR
    BR -->|"command results"| CMD
    BR -.->|"commands"| V
    STREAM --> ALERT["🚨 Alerts"]
    UI["🖥️ The fleet console<br/>and customer APIs"] --> DISP & CMD & STATE & CHG
```

🗣️ "Key decisions:
- **an MQTT broker cluster** holds persistent connections with vehicles: state flows up, commands flow down;
- each vehicle's **current state** lives in memory, with an H3 cell-based geo index; **history** lives in a separate store;
- **stream processing** checks geofences and alert rules;
- **dispatching** finds candidates in the geo index, requests energy-aware routes and ETAs, and assigns jobs with a consistency guarantee;
- **the charging optimizer** builds schedules for depots;
- **the command service** authorizes, signs, sends and tracks the execution of commands."

---

## 7. Deep Dive 1: Real-Time Tracking

> 🎤 "How do you show a million vehicles on a map with a latency of seconds?"

### Updates

| Decision | Why |
|:---------|:----|
| **An adaptive rate** | While moving — every 5 s, when parked — every few minutes, on a sharp change (a turn, a stop) — immediately |
| A persistent MQTT connection | Cheaper than an HTTP request per update; the same channel carries commands |
| A sequence number (seq) | Stale or repeated messages don't overwrite a newer state |
| GPS time | A correct ordering of events |

### State and the index

| Decision | Why |
|:---------|:----|
| **The last known state** in memory (sharded by vehicle_id) | Fast answers for the console and dispatching |
| **The data's age** ("last contact 3 minutes ago") | Honesty: the vehicle may have moved on |
| A geo index over **H3** cells | Nearby search — by the cells around a point (see [geo indexes](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md#8-deep-dive-2-geospatial-indexes)) |
| **Updating the index only on a cell change** | Most updates don't change the cell — less load |
| Map matching to the road graph | An exact position on the road for routes and ETAs |

### Display

📘 The dispatcher's console receives updates over WebSocket **only for the visible map area** and only for its own fleet; when zoomed out — clusters of vehicles instead of individual points.

---

## 8. Deep Dive 2: Assigning Jobs

> 🎤 "A new job. Which vehicle do you assign, and how do you avoid assigning one vehicle to two jobs?"

### Choosing candidates

```
1. The geo index: vehicles within a radius (cells around the point), status "available", the same customer
2. Filters: vehicle type, payload capacity, the driver's working hours
3. Energy: charge for the route to the point + the job + a reserve ≥ a threshold (otherwise — with charging, or excluded)
4. ETAs over the road network for the best N candidates
5. A score: ETA, remaining charge, load balancing, cost
```

### Consistency

| Problem | Solution |
|:--------|:---------|
| Two dispatchers (or two processes) assign the same vehicle at once | **A conditional update**: `UPDATE vehicles SET job = J WHERE id = V AND job IS NULL` — the second gets a refusal |
| The driver or vehicle didn't acknowledge the job | A timeout → the assignment is released, and the job goes to the next candidate |
| A job mustn't get two vehicles | A uniqueness constraint on a job's active assignment |
| A repeated assignment request | An idempotency key (see [10-idempotency](../../../01_Fundamentals/10_Idempotency/README.md)) |

### Greedy versus batch matching

| Approach | How | When |
|:---------|:----|:-----|
| **Greedy** | Each job immediately gets the best available vehicle | Few jobs, speed matters |
| **Batch** | Every few seconds, a set of jobs and vehicles is matched by optimization (the assignment problem, min-cost flow) | Many jobs: globally better (a greedy choice for the first job can "take" the vehicle that's ideal for the second) |

📘 More on ride offers and matching in [Uber](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md#10-deep-dive-4-matching-and-ride-offers). A fleet adds energy, working hours and vehicle types.

---

## 9. Deep Dive 3: Routing and ETAs for EVs

> 🎤 "The route is 400 km, but the charge only covers 330. How do you build the route and estimate the arrival time honestly?"

### Routing

| Decision | Why |
|:---------|:----|
| A road graph with preprocessing (contraction hierarchies) | A route within milliseconds on a continental graph |
| **Real-time traffic** as edge weights | Realistic times |
| ETAs corrected by a model (history, time of day, weather) | More accurate than the sum of edge times |
| A cache of popular routes | Load |

### Energy

```
A consumption model per edge: speed, elevation change, temperature (heating/cooling), load
Example: a 75 kWh battery, current charge 80% (60 kWh)
  a 400 km route × 0.18 kWh/km = 72 kWh → not enough
  with a 10% reserve on arrival → charging is needed

Choosing a stop: minimize the total time = driving + waiting at the charger + charging
```

### Non-linear charging

📘 Fast charging is quick up to about 60–80%, after which the power drops. So **two short stops** (charging from 10% to 60%) are often better than one long one to 100%. The router accounts for the specific model's charging curve and **station occupancy** (see the next problem on the charging network).

| Decision | Why |
|:---------|:----|
| A feasibility check: charge at every point ≥ the reserve | The vehicle won't get stranded on the road |
| Accounting for specific stations' power and availability | Waiting time |
| Recomputing when consumption deviates from the forecast | Cold, traffic jams, speed |
| Preconditioning the battery before fast charging | Faster charging |

---

## 10. Deep Dive 4: Charging Management

> 🎤 "A depot has 50 vehicles overnight, the site handles 1 MW, and in the morning everyone must leave with the required charge. How do you allocate the power?"

```
Demand: 50 chargers × 150 kW = 7.5 MW
The site limit: 1 MW → on average 20 kW per vehicle if all charge at once

Each vehicle: a departure time, the required charge, the current charge
  vehicle A: leaves at 06:00, needs +40 kWh → a minimum average power ≈ 40 / (6 h) ≈ 6.7 kW
  vehicle B: leaves at 04:30, needs +60 kWh → ≈ 13 kW
  …
→ a scheduling problem with deadlines and a total power limit
```

| Decision | Why |
|:---------|:----|
| **Scheduling by deadlines** (an earlier departure and more needed — a higher priority) | Everyone leaves on time |
| Limiting the site's (and each phase's) total power | Not tripping breakers or exceeding the grid contract |
| **Time-of-use tariffs** | Most charging in cheap night hours |
| Demand response | Reducing power at the utility's request, for a fee |
| Dynamic recomputation | A vehicle returned later, a job changed |
| Battery health | Not charging to 100% without need, especially for a long stay |
| Communicating with chargers (the OCPP protocol) | Controlling each charger's power |

📘 If the optimizer is unavailable, chargers keep working on the last schedule or a safe default mode (splitting the power evenly) — the vehicles still get charged.

---

## 11. Deep Dive 5: Remote Commands

> 🎤 "A car sharing customer taps 'unlock'. How do you make it fast and secure?"

### A command's path

```mermaid
sequenceDiagram
    participant U as Customer
    participant API as The command API
    participant CMD as The command service
    participant BR as Broker
    participant V as Vehicle

    U->>API: POST unlock (an idempotency key)
    API->>CMD: Check: is the customer renting this vehicle now? limits?
    CMD->>CMD: Sign: the command, vehicle_id, a nonce, a 60 s validity
    CMD->>BR: Send to the vehicle's channel
    BR->>V: The command
    V->>V: Verify the signature, validity, the nonce (unseen), safety conditions
    V->>V: Unlock
    V-->>BR: The result: executed
    BR-->>CMD: The result
    CMD-->>U: "The car is unlocked"
```

### Command security

| Mechanism | Why |
|:----------|:----|
| **Authorization** by role and context (an active rental, a fleet manager) | Only whoever is allowed, and only when allowed |
| **Signing the command**, verifying it on the vehicle | A forged command is rejected even if the broker is breached |
| **A nonce or counter + a validity period** | Protection against replaying an intercepted command |
| **A TTL** | "Unlock" 3 hours after the tap is dangerous — the command expires |
| **An idempotency key** | Tapping again doesn't create a second command |
| **Safety checks on the vehicle** | Immobilization isn't performed while moving — the vehicle decides on its own, regardless of the server |
| Rate limits | Protection against abuse |
| Auditing every command | Who, what, when, the result |

### The vehicle is asleep or offline

| Situation | Solution |
|:----------|:---------|
| The vehicle is in sleep mode | Waking it via an SMS or the carrier's push, then delivering over MQTT |
| No connectivity | The command waits in a queue until its TTL expires → status "expired", and the user gets an alternative (a key card, Bluetooth) |
| Local access | A digital key on the phone over Bluetooth works without a network |

> [!IMPORTANT]
> **Senior+ signal:** treat a remote command as **a physical action**: a signature and replay protection, a short TTL, and **the final safety decision is made by the vehicle**, not the server.

---

## 12. Deep Dive 6: Geofences, Alerts and Maintenance

### Geofences

```
Geofences are polygons (a depot, a service city, restricted zones)
The index: an H3 cell → the geofences intersecting it
When a vehicle changes cells: check point containment only against that cell's polygons
```

| Problem | Solution |
|:--------|:---------|
| **Flapping at a boundary** (the vehicle is parked at the edge, and coordinates jump around) | **Hysteresis**: an "exited" event only if outside the zone for longer than N seconds or farther than M meters |
| Huge polygons | Cells inside the polygon are marked "fully inside" — no check needed |
| Thousands of geofences per customer | A cell index instead of iterating |

### Alerts

| Example | Rule |
|:--------|:-----|
| Speeding | Speed > the segment's limit for longer than N seconds |
| Harsh driving | Accelerations from telemetry |
| Low charge | Charge below what the current job needs |
| Use at night | Movement outside working hours |
| Leaving a zone | A geofence event |

📘 Alerts go through dedup and grouping (as in [alerting](../../H.%20Observability/01_Design%20a%20Metrics%20and%20Alerting%20System/README.md)): a manager doesn't need 500 messages about one vehicle speeding in a day.

### Maintenance

| Decision | Why |
|:---------|:----|
| Predictive signals from telemetry (battery, brakes, tires) | Servicing before a breakdown (see [telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md#13-deep-dive-7-anomaly-detection)) |
| Error codes (DTCs) → tickets | Creating service requests automatically |
| Scheduling during idle time | The vehicle goes to service when it has no jobs |
| Blocking faulty vehicles from assignment | Safety |

---

## 13. Deep Dive 7: Offline Vehicles and Consistency

> 🎤 "A vehicle drove into an underground garage and disappeared for an hour. What does the system see?"

| Decision | Why |
|:---------|:----|
| **The last known state + its age** | The dispatcher sees "in garage X, 52 minutes ago" |
| An "offline" status after a threshold | Don't assign jobs to a vehicle that may be unreachable |
| Jobs with an acknowledgment timeout | Assigned to an offline vehicle → no acknowledgment → reassignment |
| **Commands with TTLs** | Stale commands aren't executed on reconnection |
| An event buffer on the vehicle | When the connection returns — the trip history is sent (see [telemetry](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md)) |
| **Reconciliation on reconnect** | The vehicle sends its current physical state, and the server sends current assignments and configuration |

### Who is the source of truth

| Data | Source of truth |
|:-----|:----------------|
| Position, charge, whether it's locked, whether it's moving | **The vehicle** |
| Which job is assigned, which commands were sent, who the renter is | **The server** |
| A conflict (the server thinks the vehicle is available, but it's on a trip) | The physical state from the vehicle wins; assignments are corrected |

> [!WARNING]
> You can't treat a vehicle as "available" just because the server thinks so: if the last state is old, the vehicle may already have left with a driver. Decisions based on stale data must account for its age.

---

## 14. Deep Dive 8: Multi-Tenancy, Privacy and Scale

### Multi-tenancy

| Decision | Why |
|:---------|:----|
| A customer (fleet) is a tenant, with isolated data and commands | See [multi-tenancy](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md) |
| Roles: fleet administrator, dispatcher, driver, car sharing customer | Different permissions for commands and data |
| API and command quotas | Noisy neighbors |
| MQTT topics with a tenant ID + broker permissions | A vehicle sees only its own channel |

### Privacy

| Measure | Why |
|:--------|:----|
| **A privacy mode** outside working hours | A driver's location during personal time isn't tracked (per the law and the contract) |
| Retention periods for trip history | Minimization |
| Role-based access to history, with auditing | Abuse |
| Coarsening in reports | Analytics without exact routes |

### Scale

| Decision | Why |
|:---------|:----|
| An MQTT broker cluster sharded by vehicle | A million persistent connections |
| State — sharded by vehicle_id, the geo index — sharded by region | Scaling reads and writes |
| Regional deployments | Latency and data residency |
| Static stability: vehicles and chargers work without the platform | A platform failure doesn't stop the fleet |

### Robotaxis

📘 Driverless vehicles add **remote assistance**: an operator receives low-latency video and sensor data and suggests a decision to the vehicle in a difficult situation (the vehicle remains responsible for driving safely), and dispatching accounts for the zones where autonomous operation is permitted.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| An HTTP request per update | Huge overhead | MQTT, persistent connections |
| Updating the index on every message | Load | Only on a cell change |
| Two vehicles for one job / two jobs for one vehicle | Operational errors | Conditional updates, uniqueness constraints |
| An offline vehicle got a job | A stuck job | An acknowledgment timeout, reassignment |
| A route ignoring charge | A vehicle stranded on the road | Energy in routing, a reserve |
| Everyone charging at once | Exceeding the site's power | A schedule with a power limit |
| Replaying an intercepted command | Unauthorized unlocking | A signature, a nonce, a validity period |
| A command executed hours later | An unlocked car with no customer | A TTL |
| The server sent an immobilization while moving | Danger | A safety check on the vehicle |
| Geofence flapping | A flood of alerts | Hysteresis, dedup |
| Decisions on stale state | Assigning a vehicle that has left | The data's age |
| Tracking outside work | A privacy violation | A privacy mode |

---

## 16. What Changes at 10x Scale

> 🎤 "10 million vehicles and a large share of robotaxis?"

| Change | Why |
|:-------|:----|
| Regional cells of brokers and state | Scale and blast radius |
| Predictive positioning (vehicles drive ahead to where demand will be) | Less waiting |
| Jointly optimizing jobs and charging | Energy becomes the fleet's constraint |
| Integrating with the power grid (vehicles as storage) | New opportunities and constraints |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Geo indexes, matching | [Tier 1 · 11](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md) | Finding and assigning vehicles |
| Telemetry, anomalies | [Tier 2 · 4J · 01](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) | Maintenance, history |
| Signatures and replay protection | [Tier 2 · 4J · 02](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) | Commands |
| Multi-tenancy | [Tier 2 · 4G · 08](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md) | Customers' fleets |
| Idempotency | [10-idempotency](../../../01_Fundamentals/10_Idempotency/README.md) | Assignments and commands |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **The last known state and its age** | Honest display under unreliable connectivity |
| **H3** | A hierarchical hexagonal grid for a geo index |
| **Map matching** | Snapping coordinates to the road |
| **A conditional assignment** | A vehicle gets a job only if it's available |
| **Batch matching** | Optimally matching a set of jobs and vehicles |
| **Energy-aware routing** | A route accounting for charge and charging stops |
| **The charging curve** | Non-linear charging speed |
| **Charging scheduling with a power limit** | Deadlines and the site's limit |
| **OCPP** | A protocol for controlling chargers |
| **A remote command with a TTL and a nonce** | A safe physical action |
| **Geofence hysteresis** | Protection against flapping at a boundary |
| **A privacy mode** | No tracking outside work |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you build an ETA that accounts for charging, for a delivery customer?</b></summary>

ETA = driving time with traffic + charging stops' time (per the charging curve and the forecast station occupancy) + time at the stops; a confidence range is reported to the customer, and it's recomputed during the trip.
</details>

<details>
<summary><b>How do you distribute car sharing vehicles across a city?</b></summary>

Forecasting demand by cell and time, relocation jobs (staff or autonomous relocation), incentives for customers to leave cars in the needed zones, accounting for charge — depleted cars are taken to charging.
</details>

<details>
<summary><b>What if the cellular network is unavailable across a whole district?</b></summary>

Vehicles keep operating autonomously and accumulate telemetry, jobs with timeouts move to other vehicles, car sharing customers unlock cars with a digital key over Bluetooth. After recovery — state reconciliation.
</details>

<details>
<summary><b>How do you protect the fleet from a mass breach via the platform?</b></summary>

Signing commands with keys in an HSM, verification on the vehicle, limits on bulk commands (e.g. "immobilize everything" requires approval from several people), separation of duties, auditing, anomaly detection on commands.
</details>

<details>
<summary><b>How do you account for drivers in a commercial fleet?</b></summary>

Working hours and rest laws (limits on driving time), qualifications and permits, binding a driver to a vehicle for a shift, safety scores from telemetry — all are constraints in matching.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Showing a position without its age | A false picture | The last contact next to the position |
| Updating the geo index on every message | Unnecessary load | Only on a cell change |
| Assignment without a conditional update | Double assignments | Compare-and-set |
| Waiting forever for an acknowledgment | Stuck jobs | A timeout and reassignment |
| Routing like a gasoline car | A vehicle out of charge en route | Energy, a reserve, charging stops |
| Charging "everyone at maximum" | Exceeding the site's limit | Scheduling with a power limit |
| Unsigned commands | Forgery via the broker | Signatures, verification on the vehicle |
| Commands with no expiry | Execution hours later | A TTL |
| The server decides on a physical action's safety | Risk while moving | The vehicle checks for itself |
| Geofences without hysteresis | A flood of alerts | Hysteresis |
| Tracking during personal time | A privacy violation | A privacy mode |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> The vehicle is the source of truth about physical state, the server about decisions; the link is unreliable. Tracking: MQTT with persistent sessions (state up, commands down), an adaptive rate (5 s while moving), seq and GPS time, the last known state in memory with its age, an H3 geo index updated only on cell changes, map matching; 400,000 moving vehicles → 80,000 updates/s. Assignment: candidates from the geo index, filters (type, driver hours, charge for the job + a reserve), ETAs, scoring; consistency — a conditional update (the vehicle is available) and a unique active assignment, an acknowledgment timeout, batch matching for a global optimum. Routes: a preprocessed road graph, traffic, a consumption model (400 km × 0.18 = 72 kWh with 60 available → charging), choosing stations by total time with the non-linear charging curve. Depots: 7.5 MW of demand against a 1 MW limit → scheduling by departure deadlines, night tariffs, OCPP, a safe default mode. Commands: context-based authorization, a signature, a nonce and a validity period, a TTL, idempotency, waking via SMS, a safety check on the vehicle, auditing. Geofences — a cell index with hysteresis; alerts with dedup; predictive maintenance. Multi-tenancy, a privacy mode, static stability.

### Self-check

- [ ] I can design position ingestion and current state
- [ ] I can explain the geo index and when to update it
- [ ] I can assign a job without double assignments
- [ ] I can compare greedy and batch matching
- [ ] I can build a route that accounts for charge and charging stops
- [ ] I can schedule depot charging under a power limit
- [ ] I can design a secure remote command
- [ ] I can implement geofences without flapping
- [ ] I can work with offline vehicles
- [ ] I can ensure multi-tenancy and privacy

### Further reading

- Uber Engineering: H3 — Hexagonal Hierarchical Spatial Index
- Geisberger et al., *Contraction Hierarchies* (2008) — fast routing
- The Open Charge Point Protocol (OCPP) — controlling chargers
- AWS IoT / MQTT: persistent sessions and device security
- The [Tier 1 · 11 Uber](../../../02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.md) and [Tier 2 · 4J · 01](../01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.md) walkthroughs
