# Personal Finance Workbench — Master Specification

A language-, framework-, host-, and LLM-vendor-agnostic, build-ready specification for a **multi-user, multi-bank personal budgeting and cash-flow workbench**: zero-credential browser statement upload (with Bank of America as a first-class institution plus 8 major US banks and a Custom CSV Column-Mapping Wizard), optional read-only bank sync, integer minor-unit ledger accounting with exact split conservation and cross-bank transfer pairing, **90–98% local non-AI categorization** (3-stage rules, recency-weighted merchant memory, curated US merchant dictionary, and per-user Complement Naive Bayes / Multinomial Logistic regression), **user-approved large-batch LLM fallback with radical call metering**, and calm derived-liquidity budgeting (`Free-to-Use`, `Cash on Hand Next to the Plan`, leaf-only rollovers, and `Paycheck Bridge`).

> **For downstream build agents:** Read this file, [comparative.md](comparative.md), and [QUERIES.md](QUERIES.md) first, then follow the dependency DAG below to design, implement, verify, and deploy domains in parallel. The `research/` directory is archival provenance and is excluded from build context.

---

## 1. Product Vision & Core Principles

1. **Statement-Upload Primary, Zero Bank Credentials Stored:** Users upload PDF, CSV, and QFX/OFX statements directly in the browser with **Bank of America** first-class support, 8 additional US bank profiles, and an interactive Custom CSV Column-Mapping Wizard. Every upload passes a penny-exact **Statement Checksum Gate** before mutating the ledger. An optional read-only sync connector (`ReadOnlyBankSyncPort`) may be enabled via [QUERIES.md](QUERIES.md) using AEAD-encrypted access tokens and strict SSRF allowlists—never storing raw bank usernames or passwords.
2. **Non-AI Models First (90–98% Zero-AI Resolution):** Transactions resolve locally before generative AI is ever considered: intra-bank and cross-bank transfer pairing -> 3-stage deterministic rules and recency-weighted merchant memory -> curated US merchant stem dictionary -> compact per-user statistical classifier (**TWCNB -> Calibrated Multinomial Logistic Regression** with `skip_self_labels` poison-loop immunity). Ambiguous **Omnibus & P2P merchants** (`Amazon`, `Target`, `Costco`, `Walmart`, `Zelle`, `Venmo`, `PayPal`, `Cash App`, `ATM`) bypass guessing straight to **Quick Review**.
3. **Large-Batch Approved AI Fallback & Radical Metering:** Residual unknown transactions are PII-scrubbed and collapsed into **large canonical merchant batches** (`50–150` unique clusters per call) behind a mandatory **Pre-Flight Approval Preview**, persistent **AI Call Telemetry Pill**, **Zero-AI Mode** kill switch, optional **Monthly Call Cap**, per-transaction **Provenance Badges**, and an immutable **AI Call Ledger**. Confirmed labels promote into permanent rules so repeat merchants incur **`0` AI calls forever**.
4. **Calm Derived-Liquidity Budgeting:** Signed 64-bit integer minor units (`Int64MinorUnits`) eliminate floating-point drift. Derived **`Free-to-Use`** cash (excluding double-counted credit-card autopays) sits beside monthly category plans (**`Cash on Hand Next to the Plan`**), leaf-only rollovers (`reset`, `surplus_only`, `full_carry`), bill-aware daily pacing, and a payday-anchored **`Paycheck Bridge`** with backward overflow cascading and drift-free `anchor_day` clamping.
5. **100% Portable Hexagonal Core & Strict Tenant Isolation:** Core contracts bind strictly to 7 abstract I/O ports (`RelationalStorePort`, `BlobStorePort`, `CacheStorePort`, `SchedulerPort`, `IdentityProviderPort`, `BatchLlmPort`, `ReadOnlyBankSyncPort`) and enforce leading-`user_id` isolation across relational tables, blobs, and caches. Runtime, database, hosting, auth, and LLM provider selections live solely in [QUERIES.md](QUERIES.md) and isolated deployment topologies in [operations/auth-security-and-jobs.md](operations/auth-security-and-jobs.md).
6. **Zero Dead-End States & Formal Proof Targets:** Every upload, sync run, AI batch, rollback, export, and cascading account erasure reaches a bounded terminal state backed by 10 inductive safety invariants (`I1`–`I10`) and 5 boundedness/termination theorems (`T1`–`T5`).

---

## 2. Spec Dependency DAG

All 14 domain specifications declare YAML frontmatter (`id`, `domain`, `depends_on`, `produces`) forming an acyclic build graph:

```mermaid
flowchart TD
  DM["contracts.domain-model"]
  PE["contracts.ports-and-events"]
  FI["contracts.formal-invariants"]

  IS["pipelines.ingestion-and-sync"]
  CM["pipelines.classification-and-ml"]
  AM["pipelines.ai-batch-and-metering"]

  LP["budgeting.liquidity-and-pacing"]
  OA["budgeting.obligations-and-analytics"]

  AS["operations.auth-security-and-jobs"]

  SO["screens.shell-and-onboarding"]
  DA["screens.daily-budget-and-analytics"]
  LT["screens.ledger-triage-and-bills"]
  AU["screens.automation-and-settings"]

  VF["verification.test-and-proof-suite"]

  DM --> PE
  DM --> FI
  PE --> FI

  DM --> IS
  PE --> IS
  DM --> CM
  IS --> CM
  DM --> AM
  PE --> AM
  CM --> AM

  DM --> LP
  FI --> LP
  DM --> OA
  LP --> OA

  DM --> AS
  PE --> AS
  FI --> AS

  PE --> SO
  AM --> SO
  AS --> SO

  LP --> DA
  OA --> DA
  SO --> DA

  IS --> LT
  AM --> LT
  OA --> LT
  SO --> LT

  CM --> AU
  AM --> AU
  AS --> AU
  SO --> AU

  FI --> VF
  IS --> VF
  CM --> VF
  AM --> VF
  LP --> VF
  OA --> VF
  AS --> VF
  LT --> VF
```

---

## 3. Specification Index

| Domain | Spec File | ID | Purpose |
| :--- | :--- | :--- | :--- |
| **Root** | [comparative.md](comparative.md) | — | Cross-source synthesis across 11 repos, TWCNB paper & reference build lessons: adopted patterns & prevented pitfalls |
| **Root** | [QUERIES.md](QUERIES.md) | — | Concrete build, runtime, persistence, auth/secret, integration, cost & deployment parameters to resolve before coding |
| **Contracts** | [contracts/domain-model.md](contracts/domain-model.md) | `contracts.domain-model` | Exact minor-unit & date/bps scalar types, 24 `user_id`-scoped entities, blob/cache key namespaces, and core invariants |
| **Contracts** | [contracts/ports-and-events.md](contracts/ports-and-events.md) | `contracts.ports-and-events` | 7 hexagonal I/O ports, canonical HTTP/JSON API routes, Institution Format Profile & Batch LLM JSON schemas, error/idempotency contracts |
| **Contracts** | [contracts/formal-invariants.md](contracts/formal-invariants.md) | `contracts.formal-invariants` | Transition system $(\Sigma, \Sigma_0, \to)$, 10 inductive safety invariants (`I1`–`I10`), 5 termination/idempotence theorems (`T1`–`T5`), Lean 4 blueprint |
| **Pipelines** | [pipelines/ingestion-and-sync.md](pipelines/ingestion-and-sync.md) | `pipelines.ingestion-and-sync` | Browser pre-parse, BofA + 8 US bank profiles, Custom CSV Wizard, Checksum Gate, normalizer, 3-pass dedup, transfer pairing, optional read-only sync |
| **Pipelines** | [pipelines/classification-and-ml.md](pipelines/classification-and-ml.md) | `pipelines.classification-and-ml` | Non-AI cascade, 3-stage ReDoS-safe rules, 3-of-5 habit promoter, recency memory, 187-stem US dictionary, TWCNB/LogReg math, `skip_self_labels` |
| **Pipelines** | [pipelines/ai-batch-and-metering.md](pipelines/ai-batch-and-metering.md) | `pipelines.ai-batch-and-metering` | Canonical clustering, pre-egress PII scrubber, Pre-Flight Gate, Zero-AI Mode, Monthly Cap, bounded bisection, AI Call Ledger, rule promotion |
| **Budgeting** | [budgeting/liquidity-and-pacing.md](budgeting/liquidity-and-pacing.md) | `budgeting.liquidity-and-pacing` | Derived `Free-to-Use` (CC double-count guard), `Cash on Hand Next to the Plan`, bill-aware pacing, leaf-only 3-mode rollovers, atomic moves |
| **Budgeting** | [budgeting/obligations-and-analytics.md](budgeting/obligations-and-analytics.md) | `budgeting.obligations-and-analytics` | Payday generation, drift-free `anchor_day` clamping, Paycheck Bridge backward cascade, card cycles, dual-layer goals, 7 analytics views |
| **Operations** | [operations/auth-security-and-jobs.md](operations/auth-security-and-jobs.md) | `operations.auth-security-and-jobs` | Pluggable OIDC/password/local auth, session revocation, CSRF/SSRF/PII controls, scheduled jobs, optional blob fallback, export/erasure, reference topologies |
| **Screens** | [screens/shell-and-onboarding.md](screens/shell-and-onboarding.md) | `screens.shell-and-onboarding` | Responsive app shell, persistent Telemetry Pill, auth/onboarding flows, 5 selectable visual paradigms, calm UI rules & ASCII wireframes |
| **Screens** | [screens/daily-budget-and-analytics.md](screens/daily-budget-and-analytics.md) | `screens.daily-budget-and-analytics` | Daily Check-In / Runway home, 4 Budget Planner display modes, 7 Analytics visualizations, empty/error states & ASCII wireframes |
| **Screens** | [screens/ledger-triage-and-bills.md](screens/ledger-triage-and-bills.md) | `screens.ledger-triage-and-bills` | Multi-bank Ledger with Provenance Badges, Upload + Custom CSV Wizard + Pre-Flight modal, Quick Review triage, Paycheck Bridge, Bills & Goals |
| **Screens** | [screens/automation-and-settings.md](screens/automation-and-settings.md) | `screens.automation-and-settings` | Rules sandbox & 3-of-5 suggestions, Merchant merge/memory, Local ML status/retrain, AI Call Ledger & governance, Accounts, Sync, Export & Erasure |
| **Verification** | [verification/test-and-proof-suite.md](verification/test-and-proof-suite.md) | `verification.test-and-proof-suite` | Lean 4 proof targets, property/invariant/differential tests across parsers/ML/dedup/budget/tenancy, zero-stub enforcement, human QA checklist |

---

## 4. Global System Invariants (`G1`–`G10`)

Full mathematical predicates, base cases, and inductive proofs live in [contracts/formal-invariants.md](contracts/formal-invariants.md). Every implementation MUST preserve:

| Code | Invariant | Guarantee |
| :--- | :--- | :--- |
| **G1** | **Strict Tenant & Credential Isolation** | Every user-owned row, blob (`users/{user_id}/...`), and cache entry (`u:{user_id}:...`) is strictly scoped to an authenticated non-revoked session matching `users.session_version`. Zero raw bank passwords are ever stored; optional sync tokens are AEAD-encrypted and host-allowlisted. |
| **G2** | **Integer Minor-Unit & Split-Sum Conservation** | All persistent money uses signed 64-bit integer minor units (`Int64MinorUnits`, zero floats, `amount_minor != 0`). Split parents enforce `category_id = ⊥`, `transfer_pair_id = ⊥`, `|splits| >= 2`, and `SUM(splits.amount_minor) = parent.amount_minor` penny-exact. |
| **G3** | **Symmetric Transfer Involution & Exclusion** | Linked transfers satisfy `A.transfer_pair_id = B.id <=> B.transfer_pair_id = A.id`, `A.user_id = B.user_id`, `A.account_id != B.account_id`, `A.amount_minor + B.amount_minor = 0`, `category_id = ⊥`, exclusion from income/expense totals, and permanent rejection suppression. |
| **G4** | **Soft-Delete Dedup Monotonicity & Lock Shield** | `raw_description` is write-once at ingestion. Soft-deleting preserves `source_fitid` and `import_hash` tombstones so re-uploads never resurrect deleted rows. Rows with `user_locked = true` or `reconciled = true` are immutable to all automated classifiers. |
| **G5** | **Checksum Gate & Atomic Batch Commit/Rollback** | Statements carrying balance anchors MUST satisfy penny-exact checksum equality before committing; `mismatch` halts with `0` ledger writes. Batch rollback atomically reverts rows, transfer links, and dedup fingerprints for clean re-import. |
| **G6** | **Ground-Truth ML Isolation & Omnibus/P2P Bypass** | Per-user ML trains exclusively on active, non-transfer, non-split, non-omnibus rows in `{user, rule, merchant_memory, ai_confirmed}` (`skip_self_labels`). Omnibus/P2P merchants (`is_omnibus_or_p2p = true`) bypass static-dict, ML, and AI batching straight to Quick Review. |
| **G7** | **Pre-Flight AI Gate, Cap Safety & Pre-Egress Redaction** | Outbound `BatchLlmPort` calls require `zero_ai_mode = false`, `mtd_calls + planned <= cap`, valid confirmed `preflight_hash`, and deterministic pre-egress PII scrubbing + 7-field cluster minimization. Every outbound attempt logs immutably in `ai_call_runs`. |
| **G8** | **Derived `Free-to-Use` & Savings Reality Guard** | `Free-to-Use` is derived on read (`Liquid_Cash - Unpaid_CC_Balances - Upcoming_Cash_Bills - Goal_Earmarks`), strictly excluding on-budget credit-card autopay transfers from `Upcoming_Cash_Bills` to prevent double-counting, while flagging per-account goal earmark deficits. |
| **G9** | **Leaf-Only Rollover & Drift-Free `anchor_day` Clamping** | Budgets and rollovers attach exclusively to leaf categories (parent rows are read-only sums), inter-category moves conserve total planned allocation, and recurring dates clamp via `min(anchor_day, days_in_month(Y, M))` without mutating `anchor_day`. |
| **G10** | **Bounded Lifecycles & Canonical Key Consistency** | Every import, sync, AI batch, retrain, export, and cascading erasure reaches a bounded terminal state with actionable recovery, and writers/cleaners share one canonical blob/cache key constructor (zero orphaned staging keys). |

---

## 5. Parallel Build Waves (Recommended Execution Order)

1. **Wave 1 (Contracts & Formal Core):** `contracts.domain-model` -> `contracts.ports-and-events` -> `contracts.formal-invariants`
2. **Wave 2 (Core Engines & Operations — Parallel):**
   - Track A: `pipelines.ingestion-and-sync`
   - Track B: `budgeting.liquidity-and-pacing`
   - Track C: `operations.auth-security-and-jobs`
3. **Wave 3 (Classification, AI & Obligations — Parallel):**
   - Track A: `pipelines.classification-and-ml` -> `pipelines.ai-batch-and-metering`
   - Track B: `budgeting.obligations-and-analytics`
4. **Wave 4 (Presentation & Workflows — Parallel):**
   - `screens.shell-and-onboarding` -> (`screens.daily-budget-and-analytics`, `screens.ledger-triage-and-bills`, `screens.automation-and-settings`)
5. **Wave 5 (Verification & Formal Proofs):** `verification.test-and-proof-suite`
