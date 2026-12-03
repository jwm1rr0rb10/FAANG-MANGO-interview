**English** | [Русский](README.ru.md)

# Tier 2 · 4J · 04. A Charging Station Network (like Superchargers)

> **Level:** Medium · **Interview time:** 45 min · **Study time:** ~4 h
> **Key aspects:** connecting to stations via OCPP and their state, real-time availability and predicting occupancy from vehicles' routes, reservations versus a virtual queue and idle fees, allocating a site's power (shared cabinets, a transformer limit, storage), the session lifecycle and Plug & Charge, tariffs and payments (pre-authorization, roaming), stations operating without the cloud, maintenance, security and regulation
> **Builds on:** [Tier 2 · 4J · 03 Fleet Management](../03_Design%20a%20Fleet%20Management%20System/README.md#10-deep-dive-4-charging-management) (depot charging, OCPP), [Tier 1 · 20 Payment System](../../../02_Tier%201%20Core%20Classic/20_Design%20an%20Idempotent%20Payment%20System%20%28Stripe-like%29/README.md#8-deep-dive-2-the-payment-state-machine), [Tier 1 · 13 Ticketmaster](../../../02_Tier%201%20Core%20Classic/13_Design%20Ticketmaster%20or%20Hotel%20Booking/README.md), [Tier 2 · 4J · 02 OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md), [Tier 2 · 4I · 01 Auth](../../I.%20Security%20and%20Privacy/01_Design%20an%20Authentication%20and%20Authorization%20System/README.md)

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
7. [Deep Dive 1: Connecting to Stations and Their State](#7-deep-dive-1-connecting-to-stations-and-their-state)
8. [Deep Dive 2: Availability and Predicted Occupancy](#8-deep-dive-2-availability-and-predicted-occupancy)
9. [Deep Dive 3: Queues, Reservations and Idle Fees](#9-deep-dive-3-queues-reservations-and-idle-fees)
10. [Deep Dive 4: Allocating Power at a Site](#10-deep-dive-4-allocating-power-at-a-site)
11. [Deep Dive 5: The Charging Session and Plug & Charge](#11-deep-dive-5-the-charging-session-and-plug--charge)
12. [Deep Dive 6: Tariffs and Payments](#12-deep-dive-6-tariffs-and-payments)
13. [Deep Dive 7: Operating Without Connectivity, and Maintenance](#13-deep-dive-7-operating-without-connectivity-and-maintenance)
14. [Deep Dive 8: Security, Regulation and Growing the Network](#14-deep-dive-8-security-regulation-and-growing-the-network)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

A fast charging network is at once an IoT system (tens of thousands of devices), a system for reserving a contended resource, an energy system with hard physical constraints, and a payment system. The driver wants something simple: arrive, plug in and leave charged, without queuing or fiddling with cards.

In [fleet management](../03_Design%20a%20Fleet%20Management%20System/README.md#10-deep-dive-4-charging-management) we already scheduled depot charging, where vehicles' departure times are known. A public network is harder: arrivals are **unpredictable**, every vehicle has its own charging curve, and payment and the driver's experience must work **even without a connection to the cloud**.

| What's tested | Where it shows up |
|:--------------|:------------------|
| IoT protocols and device state | OCPP, heartbeats, statuses |
| Forecasting | Occupancy from vehicles' routes |
| Contention for a resource | Queues versus reservations |
| Physical constraints | Site power, charging curves |
| Payments | Pre-authorization, roaming, disputes |
| Autonomy at the edge | Working without the cloud |
| Securing critical infrastructure | Devices on the internet |

> [!TIP]
> A good opening: "I'll split this into **a local loop** (the station and the site controller — the session and power, which must work without the cloud) and **a cloud loop** (availability, forecasts, payments, analytics). Safety and charging must not depend on the cloud's availability."

---

## 1. Problem Statement

> 🎤 "Design a system for a fast charging network: 7,000 sites, 70,000 chargers worldwide. Vehicles and the app show free stalls, navigation routes through chargers, payment is automatic, and a site allocates limited power. The network is also open to other brands' vehicles."

**Scenarios:**

```
A driver plans a 600 km route → navigation chooses chargers using the occupancy forecast for the arrival time
A vehicle plugs in → it authenticates automatically with the vehicle's certificate, and charging starts without the app
A site: 12 chargers at 250 kW each, a 1.5 MW transformer → power is allocated by vehicles' needs
A vehicle finished charging but stays another 20 minutes while there's a queue → an idle fee
The site lost its connection to the cloud → vehicles still charge, and sessions sync later
Another brand's vehicle → payment via the app or a bank card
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
| Scale? | 7,000 sites, 70,000 chargers | Persistent connections, regions |
| Sessions per day? | ~700,000 (about 10 per charger) | Payments and accounting |
| The station protocol? | OCPP (a proprietary one is possible within our own network) | Standard messages |
| Who charges? | Our own vehicles and other brands' vehicles | Plug & Charge, the app, cards, roaming |
| Site power? | Limited by the transformer, with chargers sharing cabinets | Dynamic allocation |
| Reservations? | Our call | Queues versus reservations |
| Without connectivity? | Charging must work | Local authorization, offline sessions |
| Regulation? | Different countries: pricing rules, payment method requirements | Flexible tariffs and payment methods |

### Functional requirements

1. Connecting and monitoring chargers (statuses, errors, meter readings).
2. Real-time availability and an occupancy forecast.
3. Integration with vehicle navigation.
4. Sessions: authentication, start, stop, energy accounting.
5. Tariffs, payment, idle fees, invoices.
6. Allocating power at a site.
7. Working without a cloud connection.
8. Remote diagnostics and maintenance, station firmware updates.
9. Roaming with other networks.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Charging start | Seconds after plugging in | The driver's experience |
| Charging availability | Works when the cloud fails | A driver with an empty battery |
| Accounting correctness | The station's meter is the source of truth for billing | Money and the law |
| Security | Only authentic stations and vehicles | Critical infrastructure |
| Availability accuracy | Seconds of latency | Drivers' decisions |
| Site throughput | The most vehicles charged per hour | Economics and queues |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Chargers:         70,000 persistent WebSocket connections (OCPP)
Sessions:         ~700,000 per day; ~30,000 concurrent at peak
Readings:         every 30 s during a session → 30,000 / 30 = ~1,000 messages/s
Statuses:         changes on plug-in, start, end, errors — hundreds per second

Availability:     millions of vehicles with navigation; route-based queries → tens of thousands per second at peak
                  → a cache and aggregates, latency of seconds is acceptable

A site:           12 chargers × 250 kW = 3 MW of peak demand against a 1.5 MW transformer
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| A small stream of messages from stations | Load isn't the main problem; reliability and correctness are |
| Many availability queries | A cache, per-site aggregates |
| Peak demand twice the limit | Dynamic power allocation |
| Money on every session | Reliable accounting and reconciliation |

---

## 4. API

⏱️ 2 min

### Station ↔ backend (OCPP over WebSocket)

```
BootNotification        ← from the station on startup (model, firmware)
Heartbeat               ← every N seconds
StatusNotification      ← Available / Preparing / Charging / SuspendedEV / Finishing / Faulted
Authorize               ← a token (the vehicle's certificate, a card)
TransactionEvent        ← Started / Updated (readings) / Ended
MeterValues             ← energy, power, current, the vehicle's SoC
SetChargingProfile      → a power limit from the controller
RemoteStartTransaction  → a start from the app
UpdateFirmware          → updating the station's firmware
```

### The vehicle and the app

```http
GET  /v1/sites?along_route=<polyline>&arrival=...      → sites, free stalls, the forecast for the arrival time
GET  /v1/sites/S-412/availability                       → { "available": 3, "total": 12, "predicted_wait_min": 0 }
POST /v1/sites/S-412/arrival-intent  { "eta": "...", "expected_kwh": 45 }   ← from navigation
GET  /v1/sessions/ses_81                                → energy, cost, status
```

---

## 5. Data Model

⏱️ 2 min

| Data | Store | Why |
|:-----|:------|:----|
| Sites and chargers (coordinates, power, connectors, cabinets, the site limit) | A DB | Reference data |
| **A charger's current state** (status, session, power, last contact) | In memory + a replica | Real-time availability |
| **Sessions** (state, token, start, end, metered energy, cost) | A transactional DB | Money |
| Meter readings | A TSDB | Accounting and diagnostics |
| Tariffs (by country, site, time, membership) | A versioned DB | Correct prices |
| Payments and invoices | A payment system with a ledger | See [payments](../../../02_Tier%201%20Core%20Classic/20_Design%20an%20Idempotent%20Payment%20System%20%28Stripe-like%29/README.md) |
| Arrival intents (ETA, expected energy) | A cache with a TTL | The occupancy forecast |
| Authorization tokens and lists for offline mode | A DB → synced to stations | Working without connectivity |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    subgraph SITE["📍 A site"]
        CH["🔌 Chargers"] --> CTRL["🧠 The site controller:<br/>power allocation,<br/>local authorization"]
        CTRL --> BAT["🔋 Storage<br/>(optional)"]
    end
    CH -->|"OCPP / WebSocket, mTLS"| GW["📡 Regional<br/>OCPP gateways"]
    GW --> STATE[("⚡ Charger state")]
    GW --> SESS["🧾 The session service"]
    SESS --> BILL["💳 Tariffs and payments"]
    BILL --> ROAM["🌐 Roaming (OCPI)"]
    STATE --> AVAIL["📊 Availability<br/>and occupancy forecasts"]
    NAV["🚗 Vehicle navigation<br/>and the app"] --> AVAIL
    NAV -->|"arrival intents"| AVAIL
    STATE --> OPS["🛠️ Monitoring<br/>and maintenance"]
    OPS -->|"firmware, diagnostics"| GW
```

🗣️ "Key decisions:
- **the local loop**: chargers and the site controller allocate power and can authorize sessions without the cloud;
- **regional OCPP gateways** hold persistent, secure connections with stations;
- **charger state** lives in memory for real-time availability;
- **the session service** runs the session lifecycle, **tariffs and payments** compute the cost and charge the money, and **roaming** handles other networks' users;
- **availability and forecasting** combine current statuses with arrival intents from vehicles' navigation;
- **monitoring** detects faults and distributes firmware."

---

## 7. Deep Dive 1: Connecting to Stations and Their State

> 🎤 "How does the backend know whether a charger is free, busy or broken?"

| Mechanism | How |
|:----------|:----|
| **A persistent WebSocket connection** (OCPP) | The station connects to a gateway, with mutual authentication by certificates |
| **A heartbeat** | No messages for longer than a threshold → "offline" |
| **StatusNotification** | Every connector status change is sent immediately |
| State in memory, sharded by site | Fast answers |
| The last contact next to the status | Honesty during connectivity failures |
| Regional gateways | Latency and resilience |

### Statuses and what they mean

| Status | For the driver |
|:-------|:---------------|
| Available | Free |
| Preparing / Charging / SuspendedEV | Busy |
| Finishing | Will free up soon (or the vehicle is parked after charging) |
| Faulted / Unavailable | Not working — don't show it as free |
| Offline | Unknown — show it cautiously |

> [!WARNING]
> A charger that's "Available" per its last status but hasn't been in contact for 30 minutes can't be confidently shown as free. A driver arriving at a broken station is the worst experience in such a network.

---

## 8. Deep Dive 2: Availability and Predicted Occupancy

> 🎤 "There are 3 free stalls at the site now. Will they still be free in 40 minutes, when I arrive?"

### Arrival intents

📘 When a driver plans a route through a site, the vehicle's navigation reports **the expected arrival time and energy** to the network. This predicts occupancy better than history alone.

```
Site S-412: 12 stalls, 9 occupied now
Current sessions: 4 will finish within 15 minutes (by SoC and the charging curve)
Intents: 5 vehicles will arrive within 40 minutes, an average session of 25 minutes
History: at this time of day, another ~3 vehicles usually arrive without navigation

The forecast at arrival time (in 40 min): ~10–12 of 12 occupied → a risk of waiting
→ navigation suggests an alternative site 8 km away with a forecast of 5 free stalls
```

| Decision | Why |
|:---------|:----|
| Predicting current sessions' end by SoC and the charging curve | More accurate than the average duration |
| Arrival intents with a TTL | The driver changed their mind — the intent expires |
| A historical model for vehicles without navigation | Not everyone reports their arrival |
| **Recommending alternatives** in navigation | Spreading load between sites |
| An availability cache (refreshed every few seconds) | Tens of thousands of queries |
| Privacy: intents are aggregated and not kept long | A route is sensitive data |

> [!IMPORTANT]
> **Senior+ signal:** use **arrival intents from navigation** as the main forecasting signal, and close the loop — navigation, seeing the forecast, spreads vehicles across sites and itself reduces queues.

---

## 9. Deep Dive 3: Queues, Reservations and Idle Fees

> 🎤 "Why not let drivers reserve a stall?"

| Approach | Pros | Cons |
|:---------|:-----|:-----|
| **Reserving a slot** | Certainty for the driver | The stall sits idle while the reserver drives or runs late; arrival is unpredictable; no-shows |
| **A virtual queue** at the site | No idle stalls, first-come fairness | Requires being at the site |
| No queue | Simple | Conflicts, disputes at the site |

📘 For fast chargers, reservations are usually a bad deal: holding a stall for 15 minutes for a late vehicle reduces the site's throughput. Better are **forecasting + redirection** and **a virtual queue** once on site (with a queue position in the app or on the site's screen). Reservations make sense for slow depot chargers and for fleets under contract.

### Freeing up stalls

| Mechanism | How |
|:----------|:----|
| **An idle fee** | Charging is done, the vehicle stays → a per-minute fee (often only when the site is busy) |
| Notifying the driver | "Charging is almost complete" a few minutes ahead |
| **Capping the charge at busy sites** | E.g. at 80%: beyond that, charging is slow and occupies the stall disproportionately long |
| Accounting for the charging curve | A vehicle at 85% draws little power — it's worth letting it go |

---

## 10. Deep Dive 4: Allocating Power at a Site

> 🎤 "12 chargers at 250 kW each, a 1.5 MW transformer. How do you allocate the power?"

```
Peak demand: 12 × 250 kW = 3 MW, the limit 1.5 MW
But each vehicle's real demand depends on its SoC and battery temperature:
  a vehicle at 10% can take 250 kW
  a vehicle at 70% — ~100 kW
  a vehicle at 90% — ~30 kW
The sum of real needs is often below 3 MW, but at peak it can exceed the limit
```

| Decision | Why |
|:---------|:----|
| **A local site controller** | Decisions within hundreds of milliseconds, working without the cloud, physical safety |
| Allocating by **real demand** (the charging curve, SoC, temperature) | Power isn't wasted on vehicles that won't take it |
| Constraints at levels: transformer → cabinets → charger pairs → connector | Chargers often share power cabinets |
| Fairness and throughput | E.g. priority for vehicles with low SoC — they gain range faster |
| **Charging profiles** (SetChargingProfile) | The station limits power at the controller's command |
| **Storage** at the site | Smoothing peaks, reducing the grid's peak demand charges |
| Grid demand response | Reducing power at the utility's request |

📘 It's the same problem of allocating a constrained resource as [depot charging](../03_Design%20a%20Fleet%20Management%20System/README.md#10-deep-dive-4-charging-management), but without known deadlines: the goal is the most energy delivered and the least driver time, within physical limits.

---

## 11. Deep Dive 5: The Charging Session and Plug & Charge

> 🎤 "What happens from the moment of plugging in until the driver leaves?"

```mermaid
sequenceDiagram
    participant V as Vehicle
    participant C as Charger
    participant G as Backend (sessions)
    participant P as Payments

    V->>C: Plug-in, an ISO 15118 exchange
    V->>C: The contract certificate (Plug & Charge)
    C->>G: Authorize (a token / certificate)
    G->>P: Is the account active? Is there a payment method? Pre-authorization
    G-->>C: Allowed
    C->>G: TransactionEvent Started (the station's transaction id)
    loop every 30 s
        C->>G: MeterValues (kWh, kW, SoC)
    end
    V->>C: Target charge reached / the driver stopped
    C->>G: TransactionEvent Ended (the meter's total)
    G->>G: Accounting for idle time, computing the cost by tariff
    G->>P: Charging the final amount
```

### Plug & Charge

📘 Under **ISO 15118**, a vehicle stores **a contract certificate** and authenticates automatically on plug-in — with no app or card. It's both more convenient and more secure than RFID cards, which are easy to clone.

| Decision | Why |
|:---------|:----|
| The station generates the transaction id | Works even offline; an event with the same id doesn't create a second session (idempotency) |
| **The station's meter is the source of truth** for energy | A certified meter for billing |
| Signed meter readings (where the law requires it) | Billing the customer can verify |
| Session states | Authorized → in progress → finished → idle → closed → paid |
| Reconciling readings and totals | Missed messages don't distort the bill |

---

## 12. Deep Dive 6: Tariffs and Payments

> 🎤 "How do you charge for 700,000 sessions a day across different countries?"

### Tariffs

| Model | Example |
|:------|:--------|
| Per kWh | Where it's allowed and certified meters exist |
| Per minute by power tier | Where charging for energy is restricted by law |
| By time of day | Cheaper at night, more expensive at peak |
| Membership | A lower price with a subscription |
| An idle fee | Minutes after charging finished |
| Different prices for own and other vehicles | Commercial policy |

| Decision | Why |
|:---------|:----|
| **Versioned tariffs** | The price in effect at the session's time is preserved |
| The price is shown before the start | Transparency requirements and laws |
| Taxes and currencies per country | Invoices |

### Payments

| Decision | Why |
|:---------|:----|
| **Pre-authorization** at the start | A payment guarantee; the final amount isn't known in advance |
| Charging the final amount after the session | Idempotently, keyed by the session (see [the payment system](../../../02_Tier%201%20Core%20Classic/20_Design%20an%20Idempotent%20Payment%20System%20%28Stripe-like%29/README.md#8-deep-dive-2-the-payment-state-machine)) |
| A failed charge | Retries, a notification, restricting future sessions until paid |
| A double-entry ledger | Money |
| **On-site card payment** for guests | Other brands' vehicles, legal requirements in some countries |

### Roaming

📘 A user of another network charges at our stations via their operator: the **OCPI** protocol exchanges tariffs, authorization and **charge detail records** (CDRs) between networks, with settlement between the operators.

---

## 13. Deep Dive 7: Operating Without Connectivity, and Maintenance

> 🎤 "The site lost its connection to the cloud for 2 hours. Can vehicles still charge?"

### Offline mode

| Decision | How |
|:---------|:----|
| **A local authorization list** | Stations keep a cache of valid tokens and certificates, synced regularly |
| Starting a session locally | The charger or controller allows charging based on the cache |
| Storing transactions and readings | The station accumulates events and sends them once the connection returns (OCPP supports this) |
| **The power controller on site** | Allocation doesn't depend on the cloud |
| Limiting risk | Unknown tokens — per policy (allow with a limit, or refuse); the risk of non-payment is accounted for |
| Reconciliation after recovery | Sessions are matched, and charges are made |

> [!IMPORTANT]
> **Senior+ signal:** say that **a driver with an empty battery must not depend on the cloud**: local authorization, local power management and deferred syncing — that's static stability at the network edge.

### Maintenance

| Mechanism | Why |
|:----------|:----|
| Monitoring statuses and errors | Detecting faults |
| Anomalies in readings (power below expectations, frequent dropped sessions) | Hidden problems the station doesn't report |
| **Each charger's availability** as a metric | SLAs and repair priority |
| Remote diagnostics and restarts | Many problems are fixed without a site visit |
| Station firmware updates in stages | Like [vehicle OTA](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) |
| Technician tickets prioritized by site load | Fix what's needed most first |

---

## 14. Deep Dive 8: Security, Regulation and Growing the Network

### Security

| Risk | Protection |
|:-----|:-----------|
| A fake station or interception | Mutual TLS, station certificates |
| Breaking into a station over the network | Segmentation, a minimum of exposed services |
| Malicious firmware | Signed updates, secure boot |
| Cloning RFID cards | Plug & Charge with certificates, anomaly detection |
| A mass shutdown of the network via the backend | Permissions, confirming bulk operations, auditing |

### Regulation

| Topic | Example |
|:------|:--------|
| Price transparency | The price before charging starts |
| Payment methods | In some regions, new fast chargers must accept bank cards without registration (e.g. EU requirements) |
| Meters | Certified meters for charging by energy |
| Availability | Uptime reports for subsidized stations |

### Growing the network

📘 Data on sessions, queues and arrival intents shows where the network lacks capacity: sites with regular waits, route segments where vehicles arrive with low charge. That's the basis for deciding where to build new sites and where to add chargers.

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| An offline station shown as free | The driver arrives at a broken one | The last contact, a cautious status |
| A forecast from current occupancy only | A queue at arrival | Arrival intents, session ends |
| Reserving fast stalls | Idle stalls | Forecasting, redirection, a virtual queue |
| A vehicle stays after charging | A queue | An idle fee, notifications, an 80% cap |
| Peak demand above the limit | Protection trips, a shutdown | The site controller, charging profiles |
| The cloud is unavailable | No way to charge | Local authorization, offline sessions |
| A repeated transaction event | A double session or bill | A station-generated id, idempotency |
| Missed readings | A wrong bill | The station meter's total, reconciliation |
| A failed charge | Lost money | Pre-authorization, retries |
| A cloned card | Fraud | Plug & Charge |
| Malicious firmware | A network compromise | Signatures, secure boot |

---

## 16. What Changes at 10x Scale

> 🎤 "700,000 chargers and vehicles of every brand?"

| Change | Why |
|:-------|:----|
| Regional backend and gateway clusters | Scale and laws |
| Jointly optimizing every vehicle's route and sites' capacity | Global load distribution |
| Bidirectional charging (vehicle → grid) | New energy scenarios |
| Dynamic prices by load | Smoothing peaks |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Charging under a power limit, OCPP | [Tier 2 · 4J · 03](../03_Design%20a%20Fleet%20Management%20System/README.md) | The site controller |
| Payments, idempotency | [Tier 1 · 20](../../../02_Tier%201%20Core%20Classic/20_Design%20an%20Idempotent%20Payment%20System%20%28Stripe-like%29/README.md) | Charges |
| Contention for a resource | [Tier 1 · 13](../../../02_Tier%201%20Core%20Classic/13_Design%20Ticketmaster%20or%20Hotel%20Booking/README.md) | Queues versus reservations |
| Firmware updates | [Tier 2 · 4J · 02](../02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.md) | Stations |
| Certificates, authentication | [Tier 2 · 4I · 01](../../I.%20Security%20and%20Privacy/01_Design%20an%20Authentication%20and%20Authorization%20System/README.md) | Plug & Charge, mTLS |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **OCPP** | The protocol between a station and the backend |
| **StatusNotification, Heartbeat** | A station's statuses and liveness |
| **An arrival intent** | The ETA and energy from a vehicle's navigation |
| **An occupancy forecast** | Free stalls at arrival time |
| **A virtual queue** | Ordering at the site without reserving slots |
| **An idle fee** | An incentive to free up the stall |
| **The site controller** | Local power allocation |
| **A charging profile** | A station's power limit |
| **ISO 15118, Plug & Charge** | Automatic vehicle authentication by certificate |
| **Pre-authorization** | Holding an amount until the final charge |
| **OCPI, CDRs** | Roaming between networks and charge detail records |
| **A local authorization list** | Charging without the cloud |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How do you show availability in navigation without overloading the backend?</b></summary>

Per-site aggregates in a cache refreshed every few seconds, route queries served from a geo index of sites, and vehicles getting updates only for sites along their route.
</details>

<details>
<summary><b>How do you allocate power between two vehicles on paired chargers?</b></summary>

The pair shares a power module: the vehicle that plugged in first, or the one with lower SoC, gets more power, and the second gets the remainder; as the first saturates, power is reallocated. Drivers are advised to pick an unpaired stall if one is free.
</details>

<details>
<summary><b>What do you do with a vehicle that can't charge because of a compatibility error?</b></summary>

Detailed logs of the exchange (ISO 15118 / DIN), error codes, a retry with different parameters, collecting statistics by vehicle model and station firmware, fixing it via a station firmware update.
</details>

<details>
<summary><b>How do you ensure honest billing for customers?</b></summary>

Certified meters, signed readings (the customer can verify the signature), transparent tariffs, a detailed session receipt, a dispute process.
</details>

<details>
<summary><b>How do you integrate storage and solar panels at a site?</b></summary>

The site controller treats them as additional sources: it charges the storage at night or from solar and discharges it at peaks, reducing the grid's peak demand charges and making it possible to serve more vehicles with the same grid connection.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Trusting a status without the last contact | A broken station is "free" | Heartbeats and the status's age |
| A forecast from current stalls only | A queue at arrival | Arrival intents |
| Reserving fast stalls | Idle stalls | Forecasting and a virtual queue |
| No idle fee | Stalls occupied by charged vehicles | A fee and notifications |
| Power management only from the cloud | Dangerous and slow | A local controller |
| Splitting power evenly | Lost throughput | By real demand |
| Online-only authorization | No charging during a failure | A local list |
| A backend-generated session id | Doesn't work offline, duplicates | A station-generated id |
| Energy from messages rather than the meter | Billing errors | The station meter's total |
| Charging without pre-authorization | Unpaid sessions | Pre-authorization |
| Unsigned station firmware | A compromise | Signatures |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Two loops: local (chargers + the site controller — sessions and power without the cloud) and cloud (availability, forecasts, payments, analytics). 70,000 chargers over OCPP on WebSocket with mTLS via regional gateways: heartbeats, StatusNotification, TransactionEvent, MeterValues every 30 s (~1,000 messages/s), state in memory with the last contact's age. Availability: a cache of per-site aggregates + a forecast at arrival time from current sessions' ends (SoC and the charging curve), arrival intents from navigation, and history; navigation redirects to alternatives. Reserving fast stalls is a bad deal (idle stalls) — forecasting, a virtual queue, an idle fee, an 80% cap at busy sites. Power: 12 × 250 kW = 3 MW of demand against 1.5 MW — the site controller allocates by real demand across levels (transformer → cabinets → pairs), charging profiles, storage, grid demand response. The session: ISO 15118 Plug & Charge with the vehicle's certificate, authorization and pre-authorization, a station-generated transaction id (idempotent, offline-capable), the station's meter as the source of truth, the total under a versioned tariff, an idle fee, the charge; guests — a card or the app, other networks — OCPI and CDRs. Without the cloud — a local authorization list, accumulating transactions and reconciling. Monitoring each charger's availability, signed firmware, auditing.

### Self-check

- [ ] I can describe connecting stations via OCPP and their statuses
- [ ] I can build an occupancy forecast for the arrival time
- [ ] I can explain why reserving fast stalls is a bad deal
- [ ] I can design idle fees and freeing up stalls
- [ ] I can allocate a site's power by real demand
- [ ] I can describe a session with Plug & Charge
- [ ] I can design tariffs and payments with pre-authorization
- [ ] I can explain roaming between networks
- [ ] I can ensure charging without the cloud
- [ ] I can name the security risks and the measures against them

### Further reading

- The Open Charge Alliance: the OCPP 2.0.1 specification
- ISO 15118 (vehicle–station communication, Plug & Charge)
- OCPI — the Open Charge Point Interface (roaming)
- The EU Alternative Fuels Infrastructure Regulation (AFIR) — payment and price transparency requirements
- The [Tier 2 · 4J · 03](../03_Design%20a%20Fleet%20Management%20System/README.md) and [Tier 1 · 20](../../../02_Tier%201%20Core%20Classic/20_Design%20an%20Idempotent%20Payment%20System%20%28Stripe-like%29/README.md) walkthroughs
