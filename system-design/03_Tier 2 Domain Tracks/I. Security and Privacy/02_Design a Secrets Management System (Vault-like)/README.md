**English** | [Русский](README.ru.md)

# Tier 2 · 4I · 02. A Secrets Management System (like Vault)

> **Level:** Hard · **Interview time:** 45–60 min · **Study time:** ~4–5 h
> **Key aspects:** the "secret zero" problem and workload identity, envelope encryption and sealing (Shamir, auto-unseal via KMS/HSM), path-based access policies, versioned static secrets, dynamic secrets with leases, rotation with two active versions, encryption as a service and key rotation, an internal PKI with short-lived certificates, a Raft cluster and replication, caching agents, an audit log with HMACs that fails closed, integrating with applications and responding to leaks
> **Builds on:** [Tier 2 · 4I · 01 Auth](../01_Design%20an%20Authentication%20and%20Authorization%20System/README.md#13-deep-dive-7-services-and-enterprise-sign-in) (service identity), [Tier 2 · 4G · 05 Disaster Recovery](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md#11-deep-dive-5-dependencies-and-the-recovery-order), [08-consensus](../../../01_Fundamentals/08_Consensus/README.md), [Tier 2 · 4C · 02 Coordination](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md), [Tier 2 · 4G · 08 Multi-tenant](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md#12-deep-dive-6-security-and-compliance)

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
7. [Deep Dive 1: "Secret Zero" and Authenticating Workloads](#7-deep-dive-1-secret-zero-and-authenticating-workloads)
8. [Deep Dive 2: Encryption and Sealing](#8-deep-dive-2-encryption-and-sealing)
9. [Deep Dive 3: Access Policies](#9-deep-dive-3-access-policies)
10. [Deep Dive 4: Dynamic Secrets and Leases](#10-deep-dive-4-dynamic-secrets-and-leases)
11. [Deep Dive 5: Rotating Static Secrets](#11-deep-dive-5-rotating-static-secrets)
12. [Deep Dive 6: Encryption as a Service and PKI](#12-deep-dive-6-encryption-as-a-service-and-pki)
13. [Deep Dive 7: Availability and Replication](#13-deep-dive-7-availability-and-replication)
14. [Deep Dive 8: Auditing, Integration and Responding to Leaks](#14-deep-dive-8-auditing-integration-and-responding-to-leaks)
15. [Bottlenecks and Failure Scenarios](#15-bottlenecks-and-failure-scenarios)
16. [What Changes at 10x Scale](#16-what-changes-at-10x-scale)
17. [Key Concepts and New Terms](#17-key-concepts-and-new-terms)
18. [Variations and Follow-Up Questions](#18-variations-and-follow-up-questions)
19. [Common Mistakes](#19-common-mistakes)
20. [Cheat Sheet and Self-Check](#20-cheat-sheet-and-self-check)

---

## 0. What This Problem Teaches

Every service has secrets: a database password, a payment API key, a TLS certificate's private key, a data encryption key. The typical picture without a management system: passwords in code and in Git, in environment variables, in shared chats, the same password for years, with no idea who knows it. One repository leaking means production access leaking.

A secrets management system solves this **centrally**: secrets are stored encrypted, handed out only to verified workloads per policy, **live briefly** and change automatically, and every access is recorded.

| What's tested | Where it shows up |
|:--------------|:------------------|
| Cryptography in practice | Envelope encryption, sealing, key rotation |
| Identity | The secret zero problem |
| Access control | Path-based policies, least privilege |
| The lifecycle | Leases, rotation, revocation |
| Distributed systems | Raft, replication, fault tolerance |
| Security versus availability | Client-side caches, a fail-closed audit |

> [!TIP]
> The key idea: "The best secret is **short-lived and unique to each workload**. Then a stolen secret expires soon, and the log shows where it leaked from. Encrypted storage is the necessary minimum, but not the main point."

---

## 1. Problem Statement

> 🎤 "Design a secrets management system for a company: 3,000 services, 50,000 running instances. The secrets are database credentials, external API keys, TLS certificates, encryption keys. The goals: not a single secret in code, automated rotation, a complete audit."

**Scenarios:**

```
An orders pod starts → proves its identity → gets a unique database login for 1 hour
The payment provider's key is rotated every 90 days with no downtime
A service encrypts card numbers without having access to the encryption key
An API key accidentally ended up in a public repository → its version is revoked within minutes, and the log shows who received it
The secrets system is unavailable for 10 minutes → running services keep working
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
| Scale? | 3,000 services, 50,000 instances, Kubernetes and VMs | Authenticating workloads via the platform |
| Types of secrets? | Database passwords, API keys, certificates, encryption keys | Different mechanisms |
| People? | Engineers read some secrets during incidents | Sign-in via SSO + MFA, special procedures |
| Rotation? | Automated, with no downtime | Two active versions, dynamic secrets |
| Auditing? | Every access, for regulators | A fail-closed audit |
| Availability? | Higher than the services that depend on it | A cluster, replicas, client-side caches |
| Regions? | Several | Replication, DR |

### Functional requirements

1. Storing versioned static secrets.
2. Authenticating workloads and people; access policies.
3. Dynamic secrets (database, cloud credentials) with leases.
4. Automated rotation of static secrets.
5. Encryption as a service (keys never leave the system).
6. Issuing short-lived certificates (PKI).
7. Revoking secrets and leases, including in bulk.
8. A complete audit log.

### Non-functional requirements

| Requirement | Target | Why |
|:------------|:-------|:----|
| Confidentiality | A storage leak reveals no secrets | Defense in depth |
| Least privilege | A service sees only its own secrets | Limiting a leak's blast radius |
| Availability | 99.99%+; a failure doesn't stop running services | A tier-0 dependency |
| Auditing | Every access recorded; no record — no access | Investigations and compliance |
| Latency | Milliseconds per read | Service startup |

---

## 3. Capacity Estimates

⏱️ 3 min

```
Workloads:          50,000 instances
Normal operation:   a read at startup + a renewal every ~15 min → 50,000 / 900 ≈ 55 requests/s
Bursts:             a mass rollout of 5,000 pods within a minute → thousands of requests per second
                    everything restarting at once after an outage → a "herd" of requests

Dynamic database credentials:
  a unique DB user per instance, a 1 h lease
  → creating and dropping tens of thousands of DB users an hour → load on the databases

Encryption as a service: ~20,000 operations/s (depends on the products)
Auditing:            every access → tens of thousands of events per second at peak
```

### Conclusions

| Conclusion | Design consequence |
|:-----------|:-------------------|
| The average load is low, bursts are large | Caching agents, limits and jitter at startup |
| Dynamic credentials load the databases | Sensible lease durations, connection pools |
| Encryption is a hot path | Data keys for encrypting large volumes locally |
| Auditing every request | A reliable, fast log |

---

## 4. API

⏱️ 2 min

```http
Authenticating a workload (Kubernetes):
POST /v1/auth/kubernetes/login   { "role": "orders", "jwt": "<the pod's service account token>" }
→ { "client_token": "s.Xy…", "policies": ["orders"], "ttl": "1h" }

A static secret:
GET  /v1/secret/data/payments/provider-api-key          → { "data": {...}, "version": 7 }

Dynamic database credentials:
POST /v1/database/creds/orders-readwrite
→ { "username": "v-orders-8f2c…", "password": "…", "lease_id": "database/creds/…/a1", "lease_duration": 3600 }
PUT  /v1/sys/leases/renew   { "lease_id": "…" }
PUT  /v1/sys/leases/revoke-prefix/database/creds/orders-readwrite

Encryption as a service:
POST /v1/transit/encrypt/cards   { "plaintext": "<base64>" }   → { "ciphertext": "vault:v3:…" }
POST /v1/transit/decrypt/cards   { "ciphertext": "vault:v3:…" }

A certificate:
POST /v1/pki/issue/internal   { "common_name": "orders.prod.svc", "ttl": "24h" }
```

---

## 5. Data Model

⏱️ 2 min

| Data | Contents | Store |
|:-----|:---------|:------|
| Static secrets | A path → versions (encrypted) + metadata | Replicated storage (Raft) |
| Policies | A path → allowed operations | The same |
| Sign-in method configuration | Which workloads get which role | The same |
| **Leases** | lease_id, what was issued, to whom, the expiry, how to revoke it | The same |
| **The keyring** | The storage encryption keys (encrypted with the root key) | The same |
| Transit keys | Versions of the encryption keys for applications | The same (encrypted) |
| The root key | Protected by Shamir splitting or a KMS/HSM | **Not** stored in the clear |
| The audit log | Every request, with secret values as HMACs | Audit devices → SIEM |

---

## 6. High-Level Design

⏱️ 5 min

```mermaid
flowchart TB
    APP["🧩 A service + an agent<br/>(cache, renewal)"] -->|"the pod's identity"| LB["⚖️ Load balancer"]
    HUM["👩‍💻 An engineer<br/>(SSO + MFA)"] --> LB
    LB --> ACT["🔐 The active node"]
    LB --> STB["Standby nodes<br/>(reads)"]
    ACT --> AUTH["Sign-in methods:<br/>Kubernetes, cloud IAM,<br/>SPIFFE, OIDC"]
    ACT --> ENG["Secrets engines:<br/>KV, databases,<br/>PKI, transit"]
    ACT --> BAR["🛡️ The encryption barrier"]
    BAR --> ST[("🗄️ Raft storage<br/>(all encrypted)")]
    KMS[("🔑 KMS / HSM<br/>the root key")] -.->|"unsealing"| BAR
    ACT --> AUD["📜 Auditing (fail-closed)"]
    AUD --> SIEM["SIEM"]
    ENG -->|"create / drop<br/>a user"| DB[("Databases")]
    ST -.->|"replication"| DR["🌍 A replica in another region"]
```

🗣️ "Key decisions:
- **workloads sign in with platform identity** (a service account token, cloud IAM, SPIFFE), and people via SSO with MFA; there are no secrets for signing in;
- **a cluster** on Raft: the active node handles writes, standbys serve reads;
- **an encryption barrier**: everything in storage is encrypted, and the root key is protected by a KMS/HSM or Shamir splitting;
- **secrets engines**: static (KV), dynamic (databases), PKI, encryption as a service;
- **auditing** of every request — and when it can't be written, the request is refused;
- **agents** on the services' side cache and renew secrets."

---

## 7. Deep Dive 1: "Secret Zero" and Authenticating Workloads

> 🎤 "To get a secret, a service must authenticate. With what? Another secret?"

📘 This is **the secret zero problem**: if accessing the secrets store requires a token, that token has to be stored somewhere too — and we're back where we started. The solution is to use an identity that **the platform already guarantees**.

| Platform | How a workload proves who it is | How the secrets system verifies it |
|:---------|:--------------------------------|:-----------------------------------|
| **Kubernetes** | The pod's service account token (short-lived, with an audience) | Via the Kubernetes API (TokenReview) or the cluster's public keys |
| **Cloud** | A signed VM identity document or an IAM role | Verifying the provider's signature |
| **SPIFFE** | A short-lived certificate with a SPIFFE ID | Verifying the chain of trust |
| **People** | Sign-in via corporate SSO + MFA | An OIDC provider (see [authentication](../01_Design%20an%20Authentication%20and%20Authorization%20System/README.md#13-deep-dive-7-services-and-enterprise-sign-in)) |

```
Pod orders-7f9c (service account orders in namespace prod):
  1. Reads its service account token (mounted by the platform)
  2. POST /auth/kubernetes/login { role: "orders", jwt }
  3. The system checks the token with Kubernetes: namespace = prod, sa = orders → the orders role
  4. Issues a 1-hour client token with the orders policy
```

| Decision | Why |
|:---------|:----|
| Binding the role to a **specific** namespace and service account | Another pod won't get orders' secrets |
| A short client token lifetime | A stolen token does limited damage |
| No long-lived tokens in configuration | Nothing to steal from the repository |

---

## 8. Deep Dive 2: Encryption and Sealing

> 🎤 "An attacker got a copy of the storage disk. What will they see?"

### The key hierarchy

```mermaid
flowchart LR
    RK["🔑 The root key<br/>(in a KMS/HSM or in Shamir shares)"] -->|"encrypts"| KR["The keyring<br/>(data encryption keys)"]
    KR -->|"encrypts"| DATA["Every storage record:<br/>secrets, policies, leases"]
```

📘 **Envelope encryption**: data is encrypted with data keys, and the data keys with the root key. Everything on disk is encrypted; decrypted keys exist only **in the memory** of running nodes. A copy of the disk is useless without the root key.

### Sealing and unsealing

| Method | How | Pros | Cons |
|:-------|:----|:-----|:-----|
| **Shamir** | The root key is split into 5 shares held by different people; any 3 are needed to unseal after a restart | No single person can obtain the key | Restarting a node requires people to be present |
| **Auto-unseal** via KMS / HSM | The root key is encrypted with a cloud KMS or HSM key; on startup, a node asks the KMS to decrypt it | Automatic restarts | Trusting the KMS; permissions on the KMS are needed |

| Decision | Why |
|:---------|:----|
| A "sealed" node serves nothing | A stolen or restarted node without the key is useless |
| The ability to seal the cluster in an emergency | On suspicion of compromise |
| Rotating data keys | New records — with the new key, old ones re-encrypted in the background |
| Recovery keys held by different people | In case the KMS becomes permanently unavailable |

> [!IMPORTANT]
> **Senior+ signal:** explain **envelope encryption** and **sealing**: compromising the storage or a backup reveals no secrets, and the root key is protected by splitting it among people or by an HSM.

---

## 9. Deep Dive 3: Access Policies

> 🎤 "How do you guarantee that the orders service can't read payments' secrets?"

```hcl
# the orders policy
path "secret/data/orders/*"              { capabilities = ["read"] }
path "database/creds/orders-readwrite"   { capabilities = ["read"] }
path "transit/encrypt/orders-pii"        { capabilities = ["update"] }
path "transit/decrypt/orders-pii"        { capabilities = ["update"] }
# everything else is denied by default
```

| Decision | Why |
|:---------|:----|
| **Deny by default**, explicit permissions by path | Least privilege |
| A policy per service, tied to its identity | A service sees only its own secrets |
| **Templated policies** (`secret/data/{{identity.name}}/*`) | One policy for thousands of services |
| Separating "encrypt" from "decrypt" | An ingestion service can encrypt cards but not read them |
| Separate, time-limited policies for people | Access during an incident, not permanently |
| **Approval by a second person** for critical secrets | Root keys, production databases |

---

## 10. Deep Dive 4: Dynamic Secrets and Leases

> 🎤 "How is a dynamic secret better than a password stored in the system and changed regularly?"

```
A static database password:
  one password shared by all 200 orders instances, changed every 90 days
  it leaks → the attacker works until the next rotation; who leaked it is unknown

Dynamic credentials:
  each instance gets ITS OWN database user for 1 hour
  it leaks → it works for ≤ 1 hour; the user name in the DB log shows which instance
```

### A lease

```mermaid
sequenceDiagram
    participant A as The orders pod's agent
    participant V as The secrets system
    participant DB as The database

    A->>V: Issue orders-readwrite credentials
    V->>DB: CREATE USER v-orders-8f2c… with the role's permissions, expiring in 1 h
    V-->>A: login, password, lease_id, ttl = 1 h
    loop every ~40 minutes
        A->>V: Renew the lease
        V-->>A: renewed (up to the maximum, e.g. 24 h)
    end
    Note over V: The lease expired or was revoked
    V->>DB: DROP USER v-orders-8f2c…
```

| Decision | Why |
|:---------|:----|
| **Unique credentials** per instance | Attribution and limiting damage |
| **A TTL and a maximum TTL** | Even renewable access eventually expires |
| **Revoking by prefix** | A service is compromised → revoke all of its leases with one command |
| Revoking when a pod stops | Not leaving unused users behind |

### Trade-offs

| Problem | Solution |
|:--------|:---------|
| Creating thousands of users loads the database | Lease durations of hours, not minutes; accounted for in planning |
| A connection pool holds connections as the old user | Refreshing credentials and recreating connections before expiry |
| The database or the secrets system is unavailable at startup | The agent retries and caches valid credentials |
| Databases that can't create users | Rotating static credentials (the next section) |

---

## 11. Deep Dive 5: Rotating Static Secrets

> 🎤 "An external payment API key can't be created per pod. How do you rotate it with no downtime?"

### Two active versions

```
Day 0:    key K7 is active, every service uses K7
Rotation:
  1. Create a new key K8 at the provider (most providers allow 2 active keys)
  2. Write K8 as a new version of the secret
  3. Agents notice the new version and update the file → services start using K8
  4. Wait a grace period (e.g. a day), and check in the log that nobody reads K7 anymore
  5. Revoke K7 at the provider
No downtime: at every moment at least one key is active and known to everyone
```

| Decision | Why |
|:---------|:----|
| **Secret versions** | Rolling back on a mistake, reading a specific version |
| Rotation on a schedule and on an event (a leak) | Regularity and a fast response |
| Automation via plugins for providers | No manual work |
| A "secret age" metric | Shows secrets that haven't changed in a long time |
| Services read the secret **at use or on notification**, not once at startup | Picking up a new version without a restart |

> [!WARNING]
> A rotation that requires changing it everywhere simultaneously ("we changed the password and everything broke") is the main reason secrets go unrotated for years. Two active versions and a gradual transition make rotation routine.

---

## 12. Deep Dive 6: Encryption as a Service and PKI

### Encryption as a service (transit)

> 🎤 "A service stores card numbers. How do you encrypt them so the key doesn't leak along with the service?"

| Decision | How |
|:---------|:----|
| The service **never gets the key** | It sends plaintext and receives ciphertext (and vice versa) |
| **The key version in the ciphertext** (`vault:v3:…`) | The key can be rotated: new data — v4, old data is decrypted with v3 |
| **Rewrapping** | Old ciphertexts are moved to the new version without revealing the plaintext to the service |
| A minimum decryption version | Old versions can be "retired" |
| Separate permissions to encrypt and decrypt | See policies |

📘 For **large data** (files, backups), sending everything through the secrets system is slow. **A data key** is used instead: the system issues a random key in plaintext and encrypted form; the service encrypts the data locally, stores the encrypted key alongside it, and wipes the plaintext key from memory. To decrypt, it asks the system to decrypt the key (envelope encryption on the application side).

### An internal PKI

| Decision | Why |
|:---------|:----|
| The system issues certificates for mTLS between services | No manual key handling |
| **A short lifetime** (hours to a day) | Revocation is barely needed — the certificate will expire soon on its own |
| The root certificate authority is offline, the intermediate one lives in the system | Compromising the intermediate doesn't affect the root |
| The private key is generated on the service's side (a signing request) | The key never leaves the workload |

---

## 13. Deep Dive 7: Availability and Replication

> 🎤 "If the secrets system goes down, won't the whole company stop working?"

### The cluster

| Decision | Why |
|:---------|:----|
| 3–5 nodes with **Raft** storage | Consensus, surviving a minority failure (see [08-consensus](../../../01_Fundamentals/08_Consensus/README.md)) |
| One active node handles writes | Consistency |
| **Standby nodes serve reads** | Scaling reads |
| Nodes in different zones | Zone failures |

### Regions

| Replica type | Purpose |
|:-------------|:--------|
| **Performance replicas** | In each region — local reads and local leases, latency and resilience |
| **A DR replica** | A full copy for failover when the primary cluster is lost |

### Static stability

| Decision | Why |
|:---------|:----|
| **Client-side agents cache** valid secrets and renew them ahead of time | A brief system outage doesn't stop services |
| Lease durations considerably longer than a possible outage | Time to recover |
| Jitter and limits during mass startup | A storm of requests after an outage doesn't take the system down |
| The secrets system comes **first** in the recovery order | Nothing starts without it (see [DR](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md#11-deep-dive-5-dependencies-and-the-recovery-order)) |

> [!WARNING]
> The trade-off: a client-side cache means a revoked secret may still be used from the cache for a while. So lifetimes are kept short, and for urgent revocations agents receive notifications.

---

## 14. Deep Dive 8: Auditing, Integration and Responding to Leaks

### Auditing

| Decision | Why |
|:---------|:----|
| Every request and response: who, what, when, from where, the result | Investigations and compliance |
| **Secret values as HMACs** | The log contains no plaintext secrets, but you can check whether a key found in a leak matches one that was issued |
| **Fail-closed**: if the log can't be written, the request is refused | Not a single unexplained access |
| Several audit devices | One failing doesn't stop the system |
| A stream into a SIEM, detection rules | Unusual access: a person reads many secrets, a service reads others' paths |

### Integrating with applications

| Method | Verdict |
|:-------|:--------|
| **A sidecar agent** writes secrets to an in-memory file (tmpfs) and updates it | ✅ The application reads a file and doesn't know about the system |
| A CSI driver mounts secrets as a volume | ✅ Similar |
| A library in the application | ✅ Flexible, but code in every language |
| **Environment variables** | ⚠️ Visible in process listings, dumps, error logs; not updated without a restart |
| A secret in the container image or code | ❌ Leaks along with the repository |

### Responding to a leak

```
A key was found in a public repository (a secret scanner in CI or an external service):
1. Via the HMAC in the log — which version it was and which workloads received it
2. Rotate: a new version → the agents pick it up
3. Revoke the old version at the provider
4. For dynamic secrets — revoke-prefix for the service
5. A postmortem: how the secret got into the code → a CI rule
```

| Prevention | How |
|:-----------|:----|
| **Secret scanning** in Git and CI | Blocking commits that contain keys |
| Never logging secrets | Masking in logging libraries |
| Emergency (break-glass) access | Separate recovery keys held by several people, with auditing |

---

## 15. Bottlenecks and Failure Scenarios

| Scenario | What happens | How we protect |
|:---------|:-------------|:---------------|
| An access token is stored in configuration | Secret zero leaks | Platform identity |
| A copy of the disk or a backup is stolen | Nothing is revealed | Envelope encryption, sealing |
| A service reads others' secrets | A wider leak | Deny by default, path policies |
| A shared static database password | A long leak with no attribution | Dynamic credentials |
| Rotation breaks services | Secrets go unrotated for years | Two active versions |
| The encryption key lives in the service | The key leaks with the service | Encryption as a service |
| Long-lived certificates | Hard revocation | Short-lived certificates |
| The secrets system fails | Services stop | Caching agents, replicas |
| A request storm after an outage | Overload | Limits, jitter |
| The audit wasn't written | An unexplained access | Fail-closed |
| Secrets in environment variables | Leaks via dumps and logs | Files in tmpfs |
| A key leaked into Git | A compromise | Scanning, fast rotation, the HMAC audit |

---

## 16. What Changes at 10x Scale

> 🎤 "500,000 workloads and dozens of regions?"

| Change | Why |
|:-------|:----|
| Namespaces for teams and tenants | Isolation and delegated management |
| More local performance replicas | Latency and resilience |
| Moving from secrets to identity: services reach databases and clouds with their identity (IAM authentication) and no passwords at all | Fewer secrets, less risk |
| Automatically finding unused and stale secrets | Hygiene |

---

## 17. Key Concepts and New Terms

### What's applied

| Concept | Where it's covered | How it applies here |
|:--------|:-------------------|:--------------------|
| Service identity, SPIFFE, SSO | [Tier 2 · 4I · 01](../01_Design%20an%20Authentication%20and%20Authorization%20System/README.md) | Signing in workloads and people |
| The recovery order | [Tier 2 · 4G · 05](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.md) | Secrets come first |
| Raft | [08-consensus](../../../01_Fundamentals/08_Consensus/README.md) | The cluster |
| A coordination service | [Tier 2 · 4C · 02](../../C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.md) | A similar architecture |
| Per-tenant keys, BYOK | [Tier 2 · 4G · 08](../../G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.md) | Envelope encryption |

### New terms in this problem

| Term | In short |
|:-----|:---------|
| **Secret zero** | What to authenticate with to get the first secret |
| **Workload identity** | Proof of "who I am" issued by the platform |
| **The encryption barrier** | Everything in storage is encrypted |
| **Sealing, Shamir, auto-unseal** | Protecting the root key |
| **A path-based policy** | Allowed operations on secret paths |
| **A dynamic secret** | Unique credentials created on demand |
| **A lease** | A secret's lifetime, with renewal and revocation |
| **Revoking by prefix** | Revoking a service's leases in bulk |
| **Rotation with two versions** | A transition with no downtime |
| **Encryption as a service (transit)** | The key never leaves the system |
| **A data key** | Encrypting large volumes locally |
| **Short-lived certificates** | Revocation is barely needed |
| **HMACs in the audit, fail-closed** | A safe and mandatory log |

---

## 18. Variations and Follow-Up Questions

<details>
<summary><b>How does this differ from a cloud KMS?</b></summary>

A KMS manages **encryption keys** and performs cryptographic operations (often in an HSM). A secrets system is broader: it stores arbitrary secrets, issues dynamic credentials and certificates, and manages leases and policies. They often work together: the KMS protects the secrets system's root key.
</details>

<details>
<summary><b>Why not store secrets in Kubernetes Secrets?</b></summary>

By default, Kubernetes Secrets are merely encoded (base64) and stored in etcd; you have to enable encryption and restrict permissions, and there's no rotation, no dynamic secrets, no detailed auditing and no leases. An external secrets system is often integrated with Kubernetes via agents or a CSI driver.
</details>

<details>
<summary><b>How do you hand secrets to CI/CD pipelines?</b></summary>

By the CI job's identity (the pipeline's OIDC token, signed by the CI platform): the system checks that it's a specific repository and branch and issues short-lived credentials. No long-lived secrets in CI settings.
</details>

<details>
<summary><b>How do you give engineers access to a production database during an incident?</b></summary>

Sign-in via SSO + MFA, a request with a justification, approval by a second person if needed, issuing short-lived dynamic credentials with session recording and auditing.
</details>

<details>
<summary><b>What if the secrets system itself is compromised (the active node is breached)?</b></summary>

That's the worst case: decrypted keys sit in the node's memory. Protection: a minimal attack surface (dedicated machines, no other software), sealing on suspicion, rotating the root key and data keys, rotating every secret according to the log, and short lifetimes that limit the value of anything stolen.
</details>

---

## 19. Common Mistakes

| ❌ Mistake | Why it's bad | ✅ Do this instead |
|:----------|:-------------|:------------------|
| Secrets in code and Git | They leak along with the repository | A secrets system + scanning |
| A long-lived token for accessing the system | Secret zero leaks | Platform identity |
| Storing unencrypted "because the network is closed" | A disk or backup leak | An encryption barrier |
| Broad policies "just in case" | One leak gives access to everything | Least privilege |
| One database password for every instance | No attribution, a long leak | Dynamic credentials |
| Rotation that changes everything at once | Secrets don't get rotated | Two versions |
| The encryption key in the service | The key leaks | Transit or data keys |
| Certificates valid for years | Hard revocation | Short-lived certificates |
| No client-side cache | A system failure = everything fails | Agents, static stability |
| Secrets in environment variables | Leaks via dumps | Files in tmpfs |
| Auditing "when possible" | Unexplained accesses | Fail-closed |

---

## 20. Cheat Sheet and Self-Check

### 30-second answer

> Secret zero is solved with platform identity: a pod signs in with its service account token (checked via Kubernetes), a VM with its cloud identity, services with SPIFFE, people with SSO + MFA; a short client token with a policy is issued. Raft storage (3–5 nodes, the active one for writes, standbys for reads) sits behind an envelope encryption barrier: data keys are encrypted with the root key, which is protected by Shamir (3 of 5) or auto-unseal via a KMS/HSM — a copy of the disk is useless. Path-based policies, deny by default, templates for thousands of services, separate permissions to encrypt and decrypt. Dynamic secrets: a unique DB user per instance with a 1 h lease, renewal up to a maximum, revoking by prefix, attribution in the DB log. Static ones — versions, and rotation with two active keys and no downtime. Transit: the key never leaves the system, the version is in the ciphertext, rewrapping; data keys for large volumes. PKI: short-lived certificates, the root CA offline. Availability: performance replicas per region, a DR replica, agents that cache and renew ahead of time, jitter during mass startup. Auditing every request with HMACs of values, fail-closed, a SIEM; integrating via an agent and tmpfs rather than environment variables; secret scanning in Git.

### Self-check

- [ ] I can explain the secret zero problem and its solution
- [ ] I can describe envelope encryption and sealing
- [ ] I can compare Shamir and auto-unseal
- [ ] I can write a least-privilege policy
- [ ] I can explain the benefits of dynamic secrets and their cost
- [ ] I can rotate a static secret with no downtime
- [ ] I can explain encryption as a service, key versions and data keys
- [ ] I can design an internal PKI with short-lived certificates
- [ ] I can ensure availability and static stability
- [ ] I can design auditing and a response to a leak

### Further reading

- HashiCorp Vault documentation: architecture, seal/unseal, secrets engines, leases, audit devices
- Shamir, *How to Share a Secret* (Communications of the ACM, 1979)
- AWS KMS: envelope encryption and data keys
- SPIFFE / SPIRE: workload identity
- The OWASP Secrets Management Cheat Sheet
