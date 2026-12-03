**English** | [Русский](README.ru.md)

# Tier 2 · 4I · 03. A Privacy-Aware User Data Store

> **Level:** Advanced · **Interview time:** 45–60 min · **Study time:** ~5 h
> **Key aspects:** inventorying and classifying personal data, data lineage, minimization, field-level encryption with a per-user key, tokenization, searching encrypted fields, crypto-shredding, orchestrating data subject requests (erasure and export) across hundreds of systems, purpose-based access and an access log, data residency in regional cells, consent and retention, pseudonymization, logs, analytics, ML and responding to breaches
> **Builds on:** [Tier 2 · 4I · 02 Secrets](../02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md#12-deep-dive-6-encryption-as-a-service-and-pki) (envelope encryption, data keys), [Tier 2 · 4F · 04 Workflow](../../F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.md), [Tier 2 · 4G · 08 Multi-tenant](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md#11-deep-dive-5-the-tenant-lifecycle) (crypto-shredding, cells), [Tier 2 · 4H · 02 Logs](../../H.%20Observability/02_Design%20a%20Log%20Aggregation%20Pipeline/README.md#13-deep-dive-7-multi-tenancy-security-and-privacy), [Tier 2 · 4G · 05 DR](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md)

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
7. [Deep Dive 1: Inventorying and Classifying Data](#7-deep-dive-1-inventorying-and-classifying-data)
8. [Deep Dive 2: Encryption and Tokenization](#8-deep-dive-2-encryption-and-tokenization)
9. [Deep Dive 3: Crypto-Shredding](#9-deep-dive-3-crypto-shredding)
10. [Deep Dive 4: Orchestrating Erasure and Export Requests](#10-deep-dive-4-orchestrating-erasure-and-export-requests)
11. [Deep Dive 5: Purpose-Based Access and the Access Log](#11-deep-dive-5-purpose-based-access-and-the-access-log)
12. [Deep Dive 6: Data Residency](#12-deep-dive-6-data-residency)
13. [Deep Dive 7: Consent, Purposes and Retention](#13-deep-dive-7-consent-purposes-and-retention)
14. [Deep Dive 8: Logs, Analytics, ML and Breaches](#14-deep-dive-8-logs-analytics-ml-and-breaches)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Data laws (the GDPR in the EU, the CCPA in California, similar laws elsewhere) give users rights: to know what's stored about them, to get an export, to demand erasure, to withdraw consent. A company must know **where** personal data lives, **protect** it, store it **in the right country**, and be able to **erase** it **from everywhere** — including copies in analytics, search, caches, logs and backups.

The last part is the technically hard one: personal data spreads across hundreds of systems. A simple `DELETE FROM users` removes one row from one database, while copies remain in dozens of places.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Data governance | Inventory, classification, lineage |
| Cryptography | Field-level encryption, a per-user key, tokenization |
| Distributed processes | Erasure across hundreds of systems with confirmation |
| Immutable stores | Backups, data lakes, logs |
| Access control | Purpose-based access, an access log |
| Geography | Data residency |
| Processes | Consent, retention, breach response |

> [!TIP]
> The key idea: "You can't protect or erase what you don't know about. So the foundation is **a data catalog with lineage**, and the main technical technique for erasing immutable copies is **crypto-shredding**: encrypt a user's data with their own key, and delete the key."

---

## 1. Problem Statement

> 🎤 "A consumer platform with 500 million users in the EU, the US and India. 300 services store user data. Design a privacy platform: erasing a user's data on request from every system within 30 days, exporting their data, keeping data in the user's region, encryption, and an access log."

**Scenarios:**

```
A user from Germany clicked "delete account" → 30 days later their data is nowhere, including backups
A user requested "all my data" → an archive from every system via a secure link
An Indian user's profile and messages are stored only in the Indian region
A support agent opened a user's profile → a log entry: who, when, why
A breach of one service's database → card and passport numbers aren't exposed (tokens and encryption)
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
| Scale? | 500M users, 300 services with data | Erasure is a distributed process |
| Regions? | The EU, the US, India; data stays in the user's region | Regional cells |
| Deadline for requests? | Up to 30 days for erasure and export | Asynchronous orchestration |
| Sensitive data? | Payment cards, documents, health (in some products) | Tokenization, a separate store |
| Backups? | Immutable, 35 days | Crypto-shredding or retention expiry |
| Analytics and ML? | A data lake, recommendation models | Pseudonymization and erasure in derived data |
| Employees? | Support sees profiles | Purpose-based access, auditing |

### Functional requirements

1. A catalog of personal data: systems, datasets, fields, classification, owners, retention, region.
2. Encrypting sensitive fields; tokenizing especially sensitive ones.
3. Subject requests: erasure and export across every system, with tracking.
4. Residency: data is stored and processed in the user's region.
5. Consent and processing purposes.
6. A log of access to personal data.
7. Retention periods with automatic deletion.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Completeness of erasure | Every copy, including derived data and backups | The law |
| Provability | A confirmation from each system | A regulator's audit |
| Deadline | ≤ 30 days | The law |
| Confidentiality | A breach of one system reveals the minimum | The damage from breaches |
| Performance | Encryption doesn't break the product | Latency |
| Scale | Thousands of requests a day × hundreds of systems | Millions of tasks |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Erasure requests:  ~0.1% of users per month → 500,000 per month ≈ 17,000 per day
Systems:           × 300 services → ~5M erasure tasks per day
Exports:           ~50,000 per month, each collecting from hundreds of systems, archives of up to gigabytes

User keys:         500M data keys × ~32 B (larger in wrapped form) ≈ tens of GB
                   → a key cache in services, with KMS calls only for "unwrapping"

The access log:    every read of personal data by employees and services → a large stream of events
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| Millions of erasure tasks per day | A workflow orchestrator, idempotent handlers |
| Hundreds of systems | A mandatory contract for every system with personal data |
| Half a billion keys | A key hierarchy, caching |
| Immutable copies | Crypto-shredding |

---

## 4. API

⏱️ 2 min

### Data subject requests

```http
POST /v1/privacy/requests    { "user_id": "u_42", "type": "erasure" }       → { "request_id": "dsr_81", "due": "2026-12-30" }
POST /v1/privacy/requests    { "user_id": "u_42", "type": "export" }
GET  /v1/privacy/requests/dsr_81   → the status for each system
```

### The contract for each system holding personal data

```
interface PrivacyHandler {
  delete(user_id, request_id)  → { status: done | scheduled(until) | not_found }   // idempotent
  export(user_id, request_id)  → a link to an export fragment
}
Registering the system in the catalog: which datasets and fields hold personal data, classes, retention, region
```

### Accessing data

```http
GET /v1/users/u_42/profile
X-Access-Purpose: support-ticket:T-81244      ← a purpose is mandatory for employees
```

---

## 5. Data Model

⏱️ 3 min

| Data | Contents | Where |
|:-----|:---------|:------|
| **The data catalog** | System, dataset, field, class (personal / sensitive / payment), owner, retention, region, lineage | A catalog service |
| **User keys** | user_id → a wrapped data encryption key (DEK), region | A regional key store, with root keys in the region's KMS |
| The profile | Fields, with sensitive ones encrypted by the user's key | The user's region |
| **The token vault** | A token → the real value (a card, a document number), encrypted | A separate, isolated system |
| Consents | The user, the policy version, purposes, time | A consent service |
| Subject requests | request_id, type, status per system, deadlines | The orchestrator |
| The access log | Who, whose data, which fields, purpose, time | An immutable log |
| The home region | user_id → region | A global catalog (with no personal data) |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    U["👤 User"] --> RT["🧭 Routing<br/>by home region"]
    RT --> EU["🇪🇺 The EU cell"]
    RT --> IN["🇮🇳 The India cell"]

    subgraph CELL["Inside a cell"]
        SVC["🧩 Services"] --> PROF[("Profiles and content<br/>(fields encrypted<br/>with the user's key)")]
        SVC --> KEYS["🔑 The user key<br/>service"]
        KEYS --> KMS[("The region's KMS")]
        SVC --> TOK["🪙 The token vault<br/>(cards, documents)"]
        SVC --> AUD[("📜 The access log")]
    end
    EU --- SVC

    CAT["📚 The data catalog<br/>+ scanners + lineage"] -.-> SVC
    DSR["⚙️ The request orchestrator<br/>(erasure, export)"] -->|"calling the contract<br/>in each system"| SVC
    CONS["✅ The consent service"] -.-> SVC
```

🗣️ "Key decisions:
- **regional cells**: a user's data lives in their home region, routed via a global catalog that holds no personal data;
- **field-level encryption with the user's key**: user keys are wrapped by the region's KMS root key; deleting the key = crypto-shredding every copy;
- **tokenization** of cards and documents: the real values live only in an isolated token vault;
- **a data catalog** with scanners and lineage — we know where personal data lives;
- **a request orchestrator** calls the erasure and export contract in each system and tracks completion;
- **the access log** and **consents** are mandatory components."

---

## 7. Deep Dive 1: Inventorying and Classifying Data

> 🎤 "Where do you start if the company has 300 services and nobody knows where personal data lives?"

| Step | How |
|:-----|:----|
| **A data catalog** | Each system registers the datasets and fields holding personal data, owners, retention, region |
| **Classifying fields** | Ordinary personal data (name, email), **sensitive** (health, biometrics, documents), **payment**, pseudonymous identifiers |
| **Automated scanners** | Regularly scan databases, the data lake, logs and file stores to find unregistered personal data by patterns and models |
| **Lineage** | Where data is copied: from the profile → to search, caches, analytics, ML, emails, external processors |
| Checks when launching new systems | A store of personal data can't ship without registration and an erasure contract |

### Minimization

| Principle | Example |
|:----------|:--------|
| Don't collect more than needed | The birth year instead of the full date, if only the age is needed |
| Don't keep it longer than needed | Raw logs — days, not years |
| Use pseudonymous IDs instead of direct ones | In analytics — not an email, but a hash of the identifier |
| A purpose for each dataset | Delivery data isn't used for advertising without consent |

> [!IMPORTANT]
> **Senior+ signal:** start not with encryption but with **inventorying and lineage**. Erasing "from everywhere" is impossible without knowing where "everywhere" is. And the cheapest way to protect data is not to collect or copy more than needed.

---

## 8. Deep Dive 2: Encryption and Tokenization

> 🎤 "The disks are already encrypted by the cloud. Why isn't that enough?"

| Level | Protects against | Doesn't protect against |
|:------|:-----------------|:------------------------|
| Disk encryption | Theft of a physical medium | Anyone reading through the database or the application (a leaked dump, SQL injection, an employee's excess access) |
| **Field-level encryption** in the application | A leaked database dump, access to the database bypassing the application | A compromise of the application itself with access to the keys |
| **Tokenization** | Almost everything outside the token vault | — (the real values exist only in the token vault) |

### Field-level encryption with the user's key

```
Writing: user u_42's email
  1. Get u_42's data key (DEK): from the cache, or unwrap it via the region's KMS
  2. Encrypt the field: AES-GCM(DEK_u42, "alice@example.com")
  3. Write the ciphertext + the key version id

The hierarchy: the region's KMS root key → the user's data key → the user's fields
(the same envelope encryption principle as in the secrets system)
```

### Searching encrypted fields

| Task | Solution |
|:-----|:---------|
| Finding a user by email at sign-in | **A blind index**: HMAC(secret, the normalized email) is stored alongside; an equality lookup without decryption |
| Ranges and full-text search | Not on encrypted fields; move them into separate protected indexes, or forgo them |

### Tokenization

📘 A card number is replaced with **a token** (`tok_9f2c…`), and the real number is kept only in an isolated token vault with strict access. Hundreds of services work with the token and **fall out of scope** of the PCI DSS requirements: even a breach of their databases doesn't expose cards.

| Decision | Why |
|:---------|:----|
| The token vault is a separate system with minimal access | Shrinking the risk zone |
| Format-preserving tokens (the last 4 digits visible) | Interfaces and support work with the token |
| Detokenization only for the payment gateway | Least privilege |

---

## 9. Deep Dive 3: Crypto-Shredding

> 🎤 "Backups are immutable and kept for 35 days. How do you erase a user's data from them?"

📘 **Crypto-shredding**: all of a user's personal data is encrypted with **their own key**. To "erase" the data everywhere — in the main database, replicas, backups, immutable logs — it's enough to **destroy the key**. The ciphertexts remain, but they can no longer be decrypted.

```
Before erasure:
  database: email = enc(DEK_u42, …)
  backup:   email = enc(DEK_u42, …)        ← immutable
  log:      payload = enc(DEK_u42, …)      ← immutable
  keys:     u_42 → wrapped(DEK_u42)

Erasure: delete wrapped(DEK_u42) from the key store (and the caches)
After:   every copy is unreadable ciphertext ✅
```

| Condition | Why it matters |
|:----------|:---------------|
| **Every copy of the personal data** is encrypted with this key | An unencrypted copy in analytics stays readable |
| The keys themselves are stored with history and backups whose retention is shorter than the requirements | Otherwise the key "comes back" from a backup of the key store |
| Key deletion propagates to services' caches | A cached key still allows decryption |
| Derived data (aggregates, models) | Crypto-shredding doesn't touch it — separate measures are needed |

> [!WARNING]
> Crypto-shredding works only with discipline: every pipeline copying personal data must copy **the ciphertext**, not the decrypted values. One export "for convenience" in plaintext into the data lake — and the erasure promise is broken.

---

## 10. Deep Dive 4: Orchestrating Erasure and Export Requests

> 🎤 "How do you guarantee a user's data is erased from 300 systems, and prove it to a regulator?"

### The erasure process

```mermaid
flowchart LR
    R["An erasure request"] --> V["Verifying identity"]
    V --> G["A waiting period<br/>(account recovery)"]
    G --> F["The orchestrator: tasks<br/>for every system in the catalog"]
    F --> S1["System 1:<br/>delete → done"]
    F --> S2["System 2:<br/>delete → done"]
    F --> SN["System N:<br/>scheduled (until backups expire)"]
    S1 & S2 & SN --> C["Confirmations"]
    C --> K["Destroying the<br/>user's key"]
    K --> P["Proof of<br/>completion + audit"]
```

| Decision | Why |
|:---------|:----|
| **A workflow orchestrator** (durable execution) | The process lasts days, survives failures, retries steps (see [workflows](../../F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.md)) |
| The list of systems comes **from the catalog** | No system is forgotten |
| **An idempotent** delete contract | Retries are safe |
| Statuses: done / scheduled until a date / no data | An honest picture, including for immutable stores |
| Alerts for systems that miss the deadline | Keeping the 30-day promise |
| **Proof**: a log with each system's confirmation | A regulator's audit |
| External processors | Notification and confirmation from them |

### How different stores erase

| Store | Method |
|:------|:-------|
| Ordinary databases | Deleting or anonymizing rows |
| Caches | Invalidation |
| Search indexes | Deleting documents |
| **The data lake** (immutable files) | Row-level deletes in table formats (Iceberg / Delta) + compaction, or crypto-shredding |
| **Backups** | Crypto-shredding or retention expiry (with a ban on restoring erased records) |
| Logs | Short retention, minimal personal data, crypto-shredding |
| **ML models** | Excluding the data from the next training run; for sensitive cases — retraining |

### Export

📘 The same orchestrator calls `export` in every system, assembles the fragments into a machine-readable archive, encrypts it, and gives it to the user via a short-lived secure link after re-verifying their identity.

---

## 11. Deep Dive 5: Purpose-Based Access and the Access Log

> 🎤 "A support agent can open any profile. How do you prevent abuse?"

| Mechanism | How |
|:----------|:----|
| **Purpose-based access** | The employee states a reason (a ticket number); access is limited to that user and a time window |
| **Just-in-time access** | Elevated permissions are granted for hours on request, not permanently |
| **Masking** in tools | The last 4 digits of a card, part of an email are visible — the full value only when needed and with a log entry |
| Access only via service APIs | No direct queries against production databases |
| **Logging every read** of personal data | Who, whose data, which fields, the purpose, the time — immutably |
| Anomaly detection | An employee opened celebrities' profiles, mass viewing without tickets |
| An access history for the user (in some products) | Transparency |

> [!WARNING]
> Insider abuse (an employee looking at acquaintances' or celebrities' data) is a real and frequent threat. An access log without regular analysis and alerts is nearly useless.

---

## 12. Deep Dive 6: Data Residency

> 🎤 "EU users' data must be stored in the EU. How does that combine with a global product?"

| Decision | How |
|:---------|:----|
| The user's **home region** | Determined at sign-up (country), stored in a global catalog: user_id → region |
| **Regional cells** | The profile, content, the user's keys and their backups — only in the region's cells (see [cells](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md#9-deep-dive-3-routing-and-placing-tenants)) |
| A global catalog with no personal data | Only a pseudonymous id and the region |
| Cross-region requests | A service in another region asks the home region for data, rather than copying it locally |
| **A KMS in each region** | Keys don't leave the jurisdiction |
| DR within the jurisdiction | The backup region is in the EU too |
| Global features (friends across countries, search) | A minimal data set with a legal basis, or real-time queries |

| Complication | Solution |
|:-------------|:---------|
| The user moved | Moving their data to the new region (like moving a tenant) |
| A message between users from different regions | Store it in each participant's region, or per the product's and the law's rules |
| Support from another country | Access through tools, without copying the data |

---

## 13. Deep Dive 7: Consent, Purposes and Retention

### Consent

| Decision | Why |
|:---------|:----|
| A consent record: the user, the policy text version, purposes (marketing, personalization, analytics), time, method | Provability |
| **Checking consent in pipelines** | Marketing emails and advertising pipelines filter out users without consent |
| Withdrawing consent propagates as an event | Every consumer stops using the data for that purpose |
| Policy versions | A new purpose → a new consent |

### Retention

| Decision | Why |
|:---------|:----|
| A retention period for every dataset in the catalog | Don't keep things forever "just in case" |
| Automatic deletion on expiry (TTLs, lifecycle rules) | No manual work |
| Legal exceptions (accounting, disputes) | A legal hold — the data is locked but not deleted |

### Pseudonymization

📘 In analytics and ML, a **pseudonym** is used instead of the user_id: HMAC(the dataset's secret, user_id). Analysts don't see real identifiers; data from different datasets can't be linked without the secret; on erasure, pseudonymized data is erased too (pseudonymization isn't anonymization — it's still personal data). True anonymization is the next problem's topic.

---

## 14. Deep Dive 8: Logs, Analytics, ML and Breaches

| Area | Solution |
|:-----|:---------|
| **Logs** | Minimal personal data, redaction in the pipeline, short retention (see [logs](../../H.%20Observability/02_Design%20a%20Log%20Aggregation%20Pipeline/README.md#13-deep-dive-7-multi-tenancy-security-and-privacy)) |
| **The data lake** | Pseudonymous identifiers, sensitive fields encrypted, row-level deletes and compaction |
| **ML** | Versioned training sets with lineage; erased users are excluded from subsequent training |
| Test environments | No production data — synthetic or anonymized |
| External processors | Contracts, minimal data, tracked in the catalog |

### Responding to a breach

| Requirement | How to meet it |
|:------------|:---------------|
| Notify the regulator (in the EU — within 72 hours) | A response process, templates prepared in advance |
| Understand **which data and whose** was affected | The data catalog and lineage — without them it can't be answered |
| Assess the damage | Encrypted and tokenized data means lower risk |
| Notify users | The list of those affected from the catalog and logs |

### Privacy in the development process

| Practice | Why |
|:---------|:----|
| A privacy review for new features | Minimization and purpose before code is written |
| Libraries with field-level encryption and catalog registration "by default" | The right path is the easiest |
| CI checks: a new store of personal data without an erasure contract doesn't pass | Nothing gets lost |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| An unknown copy of the data | Erasure is incomplete | The catalog, scanners, lineage |
| Disk encryption only | A leaked dump exposes the data | Field-level encryption, tokenization |
| Searching an encrypted email | Impossible | A blind index |
| Immutable backups | A record can't be deleted | Crypto-shredding |
| A plaintext copy in analytics | Crypto-shredding doesn't work | Copy ciphertext, pseudonyms |
| A key restored from a backup of the key store | The data "comes back to life" | Short retention for key backups |
| A system didn't perform the erasure | A missed deadline | The orchestrator, alerts, confirmations |
| An employee abuses access | A leak | Purpose-based access, the log, anomalies |
| EU data in another region | A legal violation | Cells, a regional KMS |
| Withdrawn consent is ignored | A violation | Checks in pipelines, events |
| A breach without a catalog | The scale can't be determined within 72 hours | The catalog and lineage |

---

## 16. What Changes at 10x Scale

> 🎤 "5 billion users and thousands of services?"

| Change | Why |
|:-------|:----|
| A mandatory "privacy by default" data platform for every store | Thousands of systems can't be controlled manually |
| More regions and jurisdictions | New laws |
| Building lineage automatically from code and queries | Manual registration doesn't scale |
| Privacy-enhancing techniques in analytics | Anonymization and differential privacy (the next problem) |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Envelope encryption, data keys | [Tier 2 · 4I · 02](../02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md) | A per-user key |
| Durable execution | [Tier 2 · 4F · 04](../../F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.md) | Orchestrating erasure |
| Cells, crypto-shredding tenants | [Tier 2 · 4G · 08](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md) | Regions and erasure |
| Redaction in logs | [Tier 2 · 4H · 02](../../H.%20Observability/02_Design%20a%20Log%20Aggregation%20Pipeline/README.md) | Logs |
| Backups | [Tier 2 · 4G · 05](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md) | Immutable copies |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Personal and sensitive data** | Data classes with different protection |
| **A data catalog and lineage** | Where data lives and where it's copied |
| **Minimization** | Collecting and keeping only what's needed |
| **Field-level encryption** | Encryption in the application, not just on disk |
| **A blind index** | Equality search without decryption |
| **Tokenization** | Replacing a value with a token, with the real one in an isolated vault |
| **Crypto-shredding** | Deleting the key instead of every copy |
| **A data subject access request (DSAR)** | Erasure, export, access |
| **Purpose-based access** | Justifying and limiting employee access |
| **A home region, residency** | Storage within the user's jurisdiction |
| **Consent and processing purpose** | The legal basis for use |
| **Pseudonymization** | Replacing identifiers, though the data stays personal |
| **A legal hold** | A ban on deletion by law |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does pseudonymization differ from anonymization?</b></summary>

Pseudonymized data can be linked to a person given additional information (the HMAC secret, a mapping table) — legally it's still personal data. Anonymized data can't be linked to a person by reasonable means — the law's requirements don't apply to it. True anonymization is hard (see the next problem).
</details>

<details>
<summary><b>What about a user's data in other people's accounts (messages in a conversation)?</b></summary>

A balance of rights: a departed user's messages in shared chats usually remain with the other participants, but are de-identified (the name is replaced with "deleted user"). The product sets the rules together with lawyers.
</details>

<details>
<summary><b>How do you erase data from ML models?</b></summary>

Exclude erased users from training sets and retrain regularly; for models that memorize individual records (language models trained on user data) — more frequent retraining, filtering, "unlearning" methods. Simplest of all — don't train on personal data unless necessary.
</details>

<details>
<summary><b>How do you handle the rights to rectification and to restriction of processing?</b></summary>

Rectification — via the source system, with events propagated to the copies. Restricting processing — a flag on the user that pipelines check (the data is kept but not used for certain purposes), just like consents.
</details>

<details>
<summary><b>Is a separate key for every user really needed? It's expensive.</b></summary>

Data keys are cheap (tens of bytes); what would be expensive is KMS calls — so user keys are stored wrapped by the region's root key and cached. The alternative is a key per group of users, but then erasing one user requires re-encrypting the rest of the group.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Starting with encryption without an inventory | Unknown copies remain | A catalog and lineage |
| `DELETE FROM users` = erasure | Copies in analytics, search, backups | An orchestrator across every system |
| Disk encryption only | A leaked dump exposes everything | Field-level encryption |
| Cards in every service | A huge PCI scope | Tokenization |
| Immutable backups with plaintext data | Erasure is impossible | Crypto-shredding |
| Decrypted copies in the data lake | Crypto-shredding is useless | Ciphertext and pseudonyms |
| Employees with direct database access | Abuse with no trace | Purpose-based access via APIs, a log |
| One global database for every user | A residency violation | Regional cells |
| Consent as just a checkbox in the UI | Pipelines ignore it | Checks in pipelines |
| Keeping everything forever "just in case" | Risk and a violation | Retention periods |
| Treating pseudonymization as anonymization | A false sense of compliance | It's still personal data |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> The foundation is a catalog of personal data: systems, datasets, classified fields, owners, retention, region, the lineage of copies; scanners find what's unregistered; registration and an erasure contract are mandatory for new stores; minimization. Protection: field-level encryption in the application with the user's key (the DEK wrapped by the region's KMS root key, cached), a blind index for equality search, tokenizing cards and documents in an isolated vault. Erasure: crypto-shredding — destroying the user's key makes every copy unreadable, including immutable backups and logs, as long as ciphertext is stored everywhere. Subject requests: identity verification, a waiting period, a workflow orchestrator calling an idempotent delete/export contract in every system from the catalog (~17,000 requests × 300 systems ≈ 5M tasks a day), statuses and alerts, proof of completion; the data lake — row-level deletes and compaction, backups — crypto-shredding or expiry, ML — exclusion from training. Employee access — by purpose, just in time, with masking and a log of every read, plus anomaly analysis. Residency — a home region, regional cells and KMS, a global catalog with no personal data. Consent is checked in pipelines, retention is automatic, analytics uses pseudonymization. The catalog lets you determine a breach's scale within 72 hours.

### Self-check

- [ ] I can explain why the data inventory comes first
- [ ] I can classify personal data
- [ ] I can compare disk encryption, field-level encryption and tokenization
- [ ] I can enable search on an encrypted email
- [ ] I can explain crypto-shredding and its conditions
- [ ] I can design erasure orchestration across hundreds of systems
- [ ] I can erase data from a lake, backups and ML
- [ ] I can design purpose-based employee access and a log
- [ ] I can ensure data residency
- [ ] I can tell pseudonymization from anonymization

### Further reading

- The GDPR: articles 5 (principles), 15–22 (data subject rights), 25 (privacy by design), 33 (breach notification)
- Meta Engineering articles on its data deletion system (the Deletion Framework) and privacy infrastructure
- Uber / LinkedIn Engineering articles on data catalogs and lineage
- PCI DSS: tokenization and scope reduction
- The [Tier 2 · 4I · 02 Secrets](../02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.md) walkthrough
