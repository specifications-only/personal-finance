---
id: operations.auth-security-and-jobs
domain: operations
depends_on: [contracts.domain-model, contracts.ports-and-events, contracts.formal-invariants]
produces: [auth-and-tenancy-contract, security-privacy-recovery, background-job-schedules, reference-deployment-topologies]
---

# Authentication, Security, Privacy, Recovery & Scheduled Jobs

Defines the operational security, multi-tenant isolation, credential encryption, upload/export hardening, pre-egress privacy, recovery, and scheduled maintenance contracts over [domain-model.md](../contracts/domain-model.md), enforcing invariants `I1`, `I4`, `I5`, `I6`, `I7`, `I10` and theorems `T1`, `T2`, `T4`, `T5` from [formal-invariants.md](../contracts/formal-invariants.md). Normative contracts in Sections 1–4 are strictly host-, cloud-, and language-agnostic (expressed solely via ports from [ports-and-events.md](../contracts/ports-and-events.md)); concrete hosting and cost bindings are isolated exclusively in Section 5 per [QUERIES.md](../QUERIES.md).

---

## 1. Pluggable Authentication, Sessions, CSRF & Multi-Tenant Isolation

### 1.1 Pluggable `IdentityProviderPort` Modes

All identity verification executes through `IdentityProviderPort` and maps every authenticated principal 1:1 to an immutable, server-generated opaque `user_id` (`UUIDv7` or prefixed opaque ID). Mutable attributes (`email`, `username`, `display_name`) MUST NEVER serve as foreign keys, blob prefixes, or cache namespaces.

Public capability discovery exposes active host auth capabilities before login without leaking secrets:

```http
GET /api/v1/auth/config -> 200 { auth_mode, oidc_providers[], registration_enabled, simplefin_supported, llm_configured }
```

Three pluggable auth modes (plus `hybrid` combining OIDC + Password) are supported (selected at build/deploy via [QUERIES.md](../QUERIES.md) §3):

| Auth Mode | Identity Anchor & Verification Contract | Mandatory Cryptographic & Timing Controls |
| :--- | :--- | :--- |
| **OAuth 2.0 / OIDC + PKCE (`oidc`)** | Server-initiated authorization code flow (`GET /auth/oidc/{provider_id}/start` → `GET /auth/oidc/{provider_id}/callback`) requesting minimal scopes (`openid email profile`). Binds immutable `(provider_id, external_subject)` in `auth_identities` to `users.id`; email renames update metadata in place without duplicating or orphaning tenant data. | `code_verifier >= 32` CSPRNG bytes (`S256` challenge). Store `{nonce, code_verifier, sha256(txn_id), return_to}` in `CacheStorePort` at `oidc:{state_nonce}` (`600 s` TTL, **deleted immediately on first lookup**). Bind browser via `__Host-oauth-txn` cookie compared in constant time (blocks login-CSRF). Validate `return_to` is strictly a relative in-app path (`^/[^/\\]`). Fail closed unless JWKS signature (`global:oidc_jwks`, rate-limited refresh on unknown `kid`), `iss`, `aud`, `exp`/`iat` (`±60 s` skew), `nonce`, non-empty `sub`, and `email_verified == true` all pass. Discard upstream `access_token` immediately in memory. |
| **Username / Password (`password`)** | Case-insensitive unique `username` (`^[a-zA-Z0-9._@-]{3,40}$`) and `email`; password length `8..1024` chars. Endpoints: `POST /api/v1/auth/{register,login,change-password}`. | Hash via **PBKDF2-HMAC-SHA256 (`>= 100_000` iterations)** encoded as `pbkdf2_sha256$<iters>$<salt_b64url>$<hash_b64url>` **OR Argon2id** (`m >= 64 MiB`, `t >= 3`, `p >= 1`), with a fresh **16-byte CSPRNG random salt** per password. Verify using **constant-time equality**. On unknown username/email or null `password_hash`, **MUST execute the full key-derivation verify step against a preformatted dummy hash** before returning `401 INVALID_CREDENTIALS` to eliminate user-enumeration timing side channels. `change-password` with `revoke_other_sessions = true` increments `users.session_version`, revokes all sibling `sessions`, and updates the current session's `session_version` in one atomic transaction so the caller remains signed in. |
| **Single-User Local (`local`)** | Optional desktop/single-household deployment binding all requests to one provisioned local tenant (`user_id`). | Still populates `AuthenticatedContext.user_id` and enforces all tenant-scoping predicates structurally so switching to multi-tenant requires zero domain rewrites. |
| **Hybrid (`hybrid`)** | Enables both `oidc` and `password` simultaneously for the same deployment (`users.id` links optional `(oidc_provider, oidc_subject)` and optional `password_hash`). | Enforces every `oidc` and `password` cryptographic, PKCE, timing-equalization, and `session_version` invariant identically across both login paths. |

### 1.2 Opaque Cookie Sessions & Instant Global Revocation (`I1`)

Browser authentication MUST use opaque server-managed sessions rather than stateless client JWTs so revocation is instantaneous and zero user claims sit in browser cookies:

- **Hashed Opaque Tokens:** Mint a `256`-bit CSPRNG URL-safe token on login. Persist ONLY `token_hash = SHA-256(raw_token)` in `RelationalStorePort` (`sessions.token_hash`, `UNIQUE`) and `CacheStorePort` (`sess:{token_hash}`). Raw tokens MUST NEVER appear in URLs, client web storage, response JSON, or logs.
- **Hardened Cookie Attributes:** Issue `__Host-session` (on HTTPS origins; non-prefixed fallback only on `http://localhost` development) with `HttpOnly`, `Secure` (on HTTPS), `SameSite=Lax`, `Path=/`, and omitted `Domain`.
- **Bounded Lifetimes & Write Throttling:** Sliding inactivity TTL = `7` days; absolute cap `abs_exp = 30` days from initial login. Throttle sliding refresh writes (`expires_at` / `last_seen_at`) to at most once every `24` hours per active session to avoid cache write amplification.
- **Dual-Layer Verification (Immediate Revocation Despite Eventual Cache Consistency):**
  1. Fast lookup on `CacheStorePort` (`sess:{token_hash}`) rejects expired cached entries cleanly.
  2. Every authenticated request MUST ALSO verify the authoritative `RelationalStorePort` join (`sessions JOIN users ON users.id = sessions.user_id WHERE token_hash = ?`):
     - `sessions.revoked_at IS NULL`
     - `users.status == 'active'`
     - `sessions.expires_at > now`
     - `sessions.session_version == users.session_version`
  3. On mismatch, delete stale `sess:{token_hash}` and fail closed with `401 UNAUTHENTICATED`.
- **Revocation Controls:**
  - Single session (`POST /api/v1/auth/logout`, `DELETE /api/v1/auth/sessions/{id}`): stamp `sessions.revoked_at = now`, delete `sess:{token_hash}`, clear cookie if current.
  - Global revocation (`POST /api/v1/auth/logout-all`): in **one ACID transaction**, increment `users.session_version := session_version + 1` and stamp `revoked_at = now` on all active user sessions, then delete all user `sess:{token_hash}` cache keys and clear cookie. Every device fails closed immediately even if cache deletion lags.

### 1.3 CSRF Defense-in-Depth & HTTP Security Headers

- **Mutation CSRF Guard:** Every state-changing HTTP request (`POST`, `PUT`, `PATCH`, `DELETE`) — including **unauthenticated auth mutations** (`/api/v1/auth/register`, `/api/v1/auth/login`) — MUST enforce both checks before touching storage:
  1. Reject `Sec-Fetch-Site: cross-site` with `403 CSRF_FAILED`.
  2. When `Origin` (or `Referer` fallback) is present, parse its origin and reject any value not strictly matching canonical `app_origin` or request origin with `403 CSRF_FAILED`.
- **Mandatory Response Headers (All `/api/*` and `/auth/*` Responses):**

```http
Cache-Control: no-store, private
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; frame-ancestors 'none'; base-uri 'self'
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
```

### 1.4 Multi-Tenant Isolation & Single Canonical Storage Namespace (`I1`, `I10`)

```mermaid
flowchart LR
    Req["HTTPS Request + __Host-session"] --> Csrf["Origin & Sec-Fetch-Site Guard"]
    Csrf --> CacheChk["CacheStorePort Fast Check (sess:{token_hash})"]
    CacheChk --> RelGate["RelationalStorePort Revocation & session_version Gate"]
    RelGate --> Ctx["Immutable AuthenticatedContext { user_id, session_id, session_version }"]
    Ctx --> Rel["RelationalStorePort: WHERE user_id = ?"]
    Ctx --> Blob["BlobStorePort: users/{user_id}/..."]
    Ctx --> Cache["CacheStorePort: u:{user_id}:*"]
    Ctx --> Llm["BatchLlmPort: Single-User Cluster Batch + Cap"]
```

Fail-closed auth middleware injects an immutable `AuthenticatedContext { user_id, session_id, session_version, token_hash }`. Client-supplied `user_id` fields are strictly ignored. Cross-tenant resource lookups return **`404 NOT_FOUND`** (never `403`) to prevent cross-tenant ID existence disclosure.

| Port / Store | Isolation Rule & Canonical Keying | Enforcement Invariants |
| :--- | :--- | :--- |
| **`RelationalStorePort`** | Mandatory `user_id NOT NULL` on every tenant table + leading composite indexes `(user_id, ...)`. | Every repository query binds `WHERE user_id = ?` from `AuthenticatedContext` and verifies referenced foreign keys (`account_id`, `category_id`, `merchant_id`, `rule_id`) belong to the same `user_id`. Read-only built-in institution catalogs live strictly under `user_id IS NULL AND is_builtin = 1` and are never mutable or deletable by tenant routes. |
| **`BlobStorePort`** *(Optional)* | Strict prefix `users/{user_id}/...`:<br>• `users/{user_id}/imports/{batch_id}/raw.{ext}`<br>• `users/{user_id}/imports/{batch_id}/staged.json`<br>• `users/{user_id}/models/classifier.json`<br>• `users/{user_id}/ai-audits/{run_id}.json`<br>• `users/{user_id}/exports/{export_id}.zip` | Server-side path builder derives `{user_id}` solely from `AuthenticatedContext`; rejects `..`, `\`, NUL, and control characters (`BLOB_PATH_FORBIDDEN`). Bucket disables public access and bucket listing; downloads stream only after relational ownership verification or short-lived single-object signed URL. |
| **`CacheStorePort`** | **ONE Canonical Key Convention** shared by ALL writers, readers, and cleanup jobs ([domain-model.md](../contracts/domain-model.md) §5.2):<br>• `sess:{token_hash}` — cached session record (`7 d` TTL)<br>• `oidc:{state_nonce}` — single-use OIDC PKCE state (`600 s` TTL)<br>• `global:oidc_jwks`, `global:institutions`, `global:us_merchants` — read-only global catalogs<br>• `u:{user_id}:staged:{batch_id}` — fallback staged import payload (`24 h` TTL)<br>• `u:{user_id}:ml_model` — fallback compact local ML JSON when `BlobStorePort` unbound<br>• `u:{user_id}:ai_audit:{run_id}` — fallback redacted AI audit JSON (`30 d` TTL)<br>• `u:{user_id}:export:{export_id}` — fallback small export bundle (`24 h` TTL)<br>• `u:{user_id}:ai_pill:{YYYY-MM}` — cached monthly AI Telemetry Pill (`45 d` TTL)<br>• `u:{user_id}:dash:{YYYY-MM}`, `u:{user_id}:analytics:{view}:{range_hash}:{ledger_version}` — derived read caches<br>• `u:{user_id}:jobs` — per-user maintenance job run metadata<br>• `u:{user_id}:rl:{bucket}:{window_id}` — sliding-window rate-limit counter | **Anti-Key-Drift Mandate:** Every writer AND every cleanup/erasure handler MUST construct cache keys through one shared canonical key-builder module (explicitly forbidding divergent spellings such as `u:{uid}:staged:{id}` in upload routes vs `u:{uid}:staged_batch:{id}` in cleanup sweeps). Authoritative counters and ledger truth always reside in `RelationalStorePort`, never solely in cache. |
| **Per-User Local ML & `BatchLlmPort`** | Single-`user_id` training queries and single-`user_id` redacted merchant batches. | Cross-user corpora, shared learned weights, and multi-tenant pooled LLM prompts are strictly forbidden. |

### 1.5 Idempotent First-Time Provisioning

On first registration or first OIDC callback, an idempotent transaction (guarded by `UNIQUE` constraints on identity anchor) provisions: (1) `users` row (`session_version = 1`, `status = 'active'`, `raw_retention_days = 90`, `onboarding_completed = 0`), (2) starter two-level category taxonomy with deterministic per-leaf default rollover modes, and (3) default `ai_settings` row (`zero_ai_mode = 0`, `monthly_call_cap = 5`, `max_clusters_per_call = 100`, `min_batch_size = 15`).

---

## 2. Credential Security, Optional Read-Only Bank Sync & Upload/Export Hardening

### 2.1 Zero Bank-Credential Posture & Optional Read-Only SimpleFIN Bridge (`I1`)

- **Statement-Upload Primary Posture:** Multi-bank ingestion (Bank of America first-class plus Chase, Capital One, Amex, Citi, Wells Fargo, Discover, Ally, Apple Card, and Custom CSV Wizard) operates strictly on user-uploaded `PDF`, `CSV`, and `QFX`/`OFX` files. The platform NEVER collects, transmits, or stores bank usernames, passwords, MFA codes, or screen-scraping tokens.
- **Optional Read-Only `ReadOnlyBankSyncPort` (SimpleFIN Bridge Protocol):** When explicitly enabled in [QUERIES.md](../QUERIES.md) §4, users may optionally connect a read-only SimpleFIN Bridge Access URL or single-use Base64 Setup Token under four mandatory fail-closed controls:

| Security Control | Normative Specification | Defect / Attack Prevented |
| :--- | :--- | :--- |
| **Authenticated Encryption at Rest (`AES-256-GCM`)** | Encrypt Access URLs with **AES-256-GCM** using a 256-bit key derived via `SHA-256(SIMPLEFIN_ENCRYPTION_KEY)` (or `HKDF-SHA256`) and a fresh CSPRNG **12-byte IV** per encryption. Wire format: **`v1$<12B-iv-b64url>$<ct+16B-tag-b64url>`**. Reject payloads lacking version `v1`, `iv.len != 12`, or `ct.len < 16`. | Plaintext credential leakage on DB compromise; ciphertext tampering / padding-oracle forgery. |
| **Fail-Closed Pre-Claim Key Check** | Validate `SIMPLEFIN_ENCRYPTION_KEY` is present and non-empty **BEFORE** posting to claim a single-use Base64 Setup Token. | Prevents permanently burning a single-use Setup Token on a misconfigured deployment where encryption subsequently fails. |
| **Strict SSRF Host Allowlist (`is_allowed_sync_url`)** | Enforce on decoded claim URL, returned Access URL, AND every request (`max_redirects = 0` or re-validate every hop stripping `Authorization` cross-origin):<br>1. Scheme MUST be `https:` only.<br>2. Port MUST be empty or `443` only.<br>3. Reject empty hostname, trailing `.`, disallowed chars (only `[a-z0-9.-]`), IPv4 literals, IPv6 literals/brackets, single-token decimal/hex/octal obfuscated IPs, `localhost`, `*.localhost`, `*.local`, `*.internal`, RFC1918, link-local/IMDS (`169.254.0.0/16`), and CGNAT (`100.64.0.0/10`).<br>4. Hostname MUST equal `simplefin.org` OR end with `.simplefin.org`. | Blocks SSRF against internal networks, cloud metadata endpoints, arbitrary ports, and lookalike domains (`evil-simplefin.org`, `simplefin.org.attacker.tld`). |
| **URL Credential Stripping into `Authorization: Basic`** | Parse `username:password` from Access URL, clear `url.username = ""` and `url.password = ""`, and send explicit `Authorization: Basic <base64(user:pass)>` header over HTTPS (`25 s` claim timeout, `45 s` accounts timeout). | Avoids fetch-runtime rejection of credentialed URLs and prevents credential leakage in URL diagnostics/logs. |

- **Connect Reuse & Non-Destructive Disconnect:** Live-validate the claimed Access URL before committing `simplefin_connections` and reuse that initial account-set payload for the initial sync (avoiding double rate-limit hits). `DELETE /api/v1/sync/simplefin/disconnect` permanently deletes `access_url_encrypted` while keeping all imported accounts and transactions intact.

### 2.2 Upload, Regex & Export Hardening

- **File Format, Magic-Byte & Size Validation:** Allowlist strictly `PDF`, `CSV`, and `QFX`/`OFX`. Validate content via magic bytes (`%PDF-`, `OFXHEADER:` / `<OFX`, `INTU.BID`) rather than trusting file extensions; decode `UTF-8` with `Windows-1252` fallback (`CHARSET:1252`); reject password-encrypted or macro-bearing files; enforce strict single-file caps (`<= 15 MiB` PDF, `<= 10 MiB` CSV/QFX, `<= 4 MiB` optional inline raw archive). Client-side browser pre-parsing isolates untrusted document layout extraction per browser tab while server-side arithmetic enforces the penny-exact Statement Checksum Gate (`I5`).
- **CSV Formula-Injection Escaping on Export:** Before serializing any transaction description, merchant name, category, account name, or memo cell to CSV, check whether the trimmed string begins with `=`, `+`, `-`, `@`, horizontal tab (`0x09`), or carriage return (`0x0D`). If matched, prepend a neutral single quote (`'`) inside RFC-4180 double-quoting so spreadsheet applications never execute injected formulas.
- **ReDoS Protection (`is_safe_regex`):** Applied to every user-authored rule regex AND every AI-proposed `suggested_rule_pattern` prior to persistence and execution:
  - Reject patterns longer than `200` characters or evaluate inputs truncated to `<= 500` characters.
  - Reject backreferences (`\1`..`\9`), adjacent quantifiers (`++`, `**`, `*+`, `{2,}+`), quantified groups containing nested quantifiers or alternation (`(a+)+`, `(.+)*`, `(a|aa)+`), and patterns containing `> 6` repetition quantifiers (or execute exclusively on a linear-time non-backtracking automaton with a `<= 200 ms` match timeout).

### 2.3 Secrets & Sensitive Material Boundaries

| Secret / Sensitive Asset | Permitted Runtime Location | Hard Prohibition |
| :--- | :--- | :--- |
| **`LLM_API_KEY` (`BatchLlmPort`)** | Encrypted runtime secret binding; server memory strictly during user-approved batch dispatch. | NEVER sent to browsers, bundled into UI assets, persisted in relational/blob/cache stores, or logged. |
| **`SIMPLEFIN_ENCRYPTION_KEY` (`ReadOnlyBankSyncPort`)** | Encrypted runtime secret binding; server memory strictly during AES-256-GCM encrypt/decrypt. | NEVER stored alongside ciphertext, exposed in error messages, or defaulted to a fallback constant. |
| **OIDC Client Secret** | Encrypted runtime secret binding; server memory strictly during `/auth/oidc/{provider_id}/callback`. | NEVER logged, persisted in stores, or transmitted to clients. |
| **Raw Session Token** | Browser `__Host-session` cookie only; server stores solely `SHA-256(token)`. | NEVER placed in query strings, web storage, error payloads, or operational logs. |
| **Raw Bank Statements** | Private `BlobStorePort` under `users/{user_id}/imports/...` (subject to retention window). | NEVER publicly accessible, never indexed as binary blobs in relational tables, never sent directly to `BatchLlmPort`. |

---

## 3. Pre-Egress PII Redaction, Retention, Recovery, Export & Erasure

### 3.1 Single-Chokepoint Pre-Egress PII Scrubber & Zero-AI Gate (`I6`, `I7`)

Every unknown merchant cluster MUST pass through one deterministic server-side redactor (`redact_sample_description`) **before** rendering in the Pre-Flight Approval Preview, **before** dispatching to `BatchLlmPort`, and **before** writing the redacted audit artifact (`users/{user_id}/ai-audits/{run_id}.json`), guaranteeing byte-for-byte parity between preview and egress:

| Pattern Class Stripped | Replacement / Routing | Examples |
| :--- | :--- | :--- |
| **Omnibus & P2P Merchants** (`amazon`, `target`, `costco`, `walmart`, `sams club`, `zelle`, `venmo`, `paypal`, `cash app`, `apple cash`, `atm`) | Bypassed completely to Quick Review (**`0` AI calls**) | `AMZN MKTP US*...`, `ZELLE PAYMENT TO ...` |
| **Email Addresses** | `[EMAIL]` | `billing@example.org` → `[EMAIL]` |
| **Phone Numbers (US / Intl)** | `[PHONE]` | `(415) 555-0199`, `1-800-555-1212` → `[PHONE]` |
| **PO Boxes & Street Addresses** | `[ADDRESS]` | `742 EVERGREEN TER STE 200`, `PO BOX 412` → `[ADDRESS]` |
| **Personal Names (Wire / P2P / ACH `INDN:` / Transfer To\|From)** | `[NAME]` | `WIRE TO JANE DOE REF 991` → `WIRE TO [NAME] [REF]` |
| **Confirmation, Trace, Auth, Invoice & CO IDs** | `[REF]` / `ID:[REF]` | `CONF# 8A92F`, `CO ID:123456` → `[REF]` |
| **Check Numbers** | `CHECK [NUM]` | `CHECK #1042` → `CHECK [NUM]` (checks route to Quick Review) |
| **Masked Card / Account Suffixes** | `[CARD]` | `**** 4821`, `xxxx1234`, `ENDING IN 4821` → `[CARD]` |
| **Long Digit Sequences (`>= 5` digits)** | `[NUM]` | Account, routing, store, and trace numbers → `[NUM]` |

- **Field Minimization:** Outbound `BatchLlmPort` clusters contain strictly `<= 2` distinct redacted samples (`<= 160` chars each), `cluster_id`, `merchant_key`, `tx_count`, `direction`, `median_amount_minor`, `account_kinds`, and the user's leaf `allowed_categories` — NEVER `user_id`, email, institution/account names, exact dates, balances, or `notes`.
- **Hard Server-Side Gates (`I7`, `T4`):** Before initial dispatch AND before every bounded retry/bisection (`max_depth = 2`), verify in `RelationalStorePort`:
  - `ai_settings.zero_ai_mode == 0` (else `403 ZERO_AI_MODE_ACTIVE`, record `status = 'zero_ai_blocked'`, `calls_made = 0`).
  - `monthly_call_cap IS NULL OR (calls_used_month + planned_calls <= monthly_call_cap)` (else `409 AI_MONTHLY_CAP_EXCEEDED`, record `status = 'cap_blocked'`, `calls_made = 0`).
  - Valid user approval matching `preflight_hash`. Every actual outbound HTTP dispatch (including retries, bisections, timeouts, and upstream errors) increments `ai_call_runs.calls_made` 1:1.

### 3.2 Configurable Raw-Statement Retention, Recovery & Atomic Rollback (`T1`, `T5`)

| Capability | Normative Contract |
| :--- | :--- |
| **Raw-Statement Retention (`users.raw_retention_days`)** | User selects `0` (purge immediately upon verified commit), `30`, `90` (default), `365`, or `-1` (keep indefinitely). Purging deletes raw blobs under `users/{user_id}/imports/...` and sets `import_batches.raw_blob_key = NULL`, while preserving normalized transactions, statement checksums, `source_fitid`, and `import_hash` tombstones permanently. |
| **Point-in-Time Recovery (PITR)** | Production `RelationalStorePort` MUST enable continuous point-in-time recovery (`>= 7` days baseline, `>= 30` days recommended; concrete mechanism defined per topology in §5) to recover from operator error or faulty migrations without cross-tenant contamination. |
| **Atomic Import Rollback (`POST /api/v1/imports/{batch_id}/rollback`)** | Executes in **one ACID transaction**: (1) unlink any `transfer_pair_id` pointing to rows created by `batch_id`, (2) remove non-`user_locked` transactions created by `batch_id` (clearing their dedup fingerprints so a corrected statement re-imports cleanly; optionally cascade or preserve locked manual edits per policy), (3) detach batch-promoted rules referencing `batch_id`, (4) mark `import_batches.status = 'rolled_back'`, and (5) invalidate affected monthly summary caches. |
| **Soft-Delete Tombstones (`I4`)** | User transaction deletion sets `transactions.deleted_at = now` rather than physical removal so `source_fitid` and `import_hash` remain indexed and overlapping re-imports never resurrect deleted rows. |

### 3.3 Self-Service Full Export & Atomic Cascading Account Deletion (`I1`, `I10`, `T5`)

- **Full Portable Export (`POST /api/v1/exports`):** Generates a private ZIP archive at `users/{user_id}/exports/{export_id}.zip` (auto-expiring after `24` hours) containing a schema-versioned `manifest.json` (`csv_formula_escaped: true`) plus JSON and formula-escaped RFC-4180 CSV exports of all 13 tenant datasets (`accounts`, custom `institutions`, `categories`, `merchants`, `transactions`, `transaction_splits`, `rules`, `budgets`, `pay_schedules`, `recurring_bills`, `goals`, `ai_settings`, `ai_call_runs`).
- **Atomic Cascading Account Erasure (`DELETE /api/v1/account`):** Requires explicit confirmation (`{ confirm_email, export_acknowledged: true }`) and executes three fail-closed phases:
  1. **Immediate Lock-Out (1 ACID Transaction):** Set `users.status = 'erasing'`, increment `users.session_version`, stamp `revoked_at = now` on all user `sessions`, clear `__Host-session`, and delete every `sess:{token_hash}` in `CacheStorePort`. Concurrent logins, imports, syncs, and background jobs reject `status != 'active'` immediately.
  2. **Cross-Store Cascading Purge:**
     - **Blob Store:** Paginated delete of every object under prefix `users/{user_id}/` (statements, staged payloads, ML weights, AI audits, exports).
     - **Cache Store:** Delete every user session hash `sess:{token_hash}` and paginated delete of every key under `u:{user_id}:*`.
     - **Relational Store:** Ordered FK-safe atomic batch delete scoped strictly to `WHERE user_id = ?`: `idempotency_keys` → `user_alerts` → `background_jobs` → `rejected_transfer_pairs` → `transaction_splits` → `UPDATE transactions SET transfer_pair_id = NULL` → `transactions` → `ai_call_clusters` → `ai_call_runs` → `ai_settings` → `rules` → `budget_move_logs` → `budgets` → `pay_schedules` → `recurring_bills` → `goals` → `simplefin_sync_runs` → `simplefin_connections` → `import_batches` → `merchants` → `categories` → `accounts` → `institutions` *(strictly `WHERE user_id = ?`, NEVER touching `user_id IS NULL` built-ins)* → `sessions` → `auth_identities` → `users`.
  3. **Resumable Completion & Clean Re-Registration:** Small accounts finish synchronously; large accounts may finish Step 2 in bounded chunks via the Daily Cleanup job while remaining locked (`status = 'erasing'`) until the `users` row deletes. Once deleted, re-registering with the same identity provisions a brand-new `user_id` with zero residue.

---

## 4. Background Scheduled Processes, Idempotency & Zero Dead-End States

### 4.1 Non-Negotiable Boundary: Zero Silent AI Calls

**No scheduled job or background worker may EVER invoke `BatchLlmPort`.** Automated background passes may only classify locally (`0` AI calls) and surface a passive `batch_ready` UI badge directing the user to the interactive Pre-Flight Approval Preview.

```mermaid
flowchart LR
    Sched["SchedulerPort (Hourly, Daily, Weekly)"]
    Manual["Authenticated Manual Triggers (Run Now / Retrain Now + Post-Import Hooks)"]

    subgraph Handlers["Stateless Idempotent Per-User Handlers (user_id-Scoped)"]
        J1["1. Hourly Timezone-Midnight Pace & Rollover"]
        J2["2. Daily Cross-Bank Transfer & Bill Sweep"]
        J3["3. Daily Statement Freshness & Gap Check"]
        J4["4. Optional Daily Read-Only Bank Sync"]
        J5["5. Weekly Local ML Retrain (skip_self_labels)"]
        J6["6. Daily Retention, Session & Staged Cleanup"]
    end

    Rel[("RelationalStorePort")]
    Blob[("BlobStorePort (Optional)")]
    Cache[("CacheStorePort (Canonical Keys)")]
    Sync["ReadOnlyBankSyncPort (Optional Read-Only)"]

    Sched --> J1 & J2 & J3 & J4 & J5 & J6
    Manual --> J1 & J2 & J3 & J4 & J5
    J1 & J2 & J3 & J5 & J6 --> Rel
    J4 --> Sync --> Rel
    J5 & J6 --> Blob
    J1 & J2 & J5 & J6 --> Cache
```

### 4.2 Authoritative Background Job Schedule Catalog (`I10`, `T5`)

| # | Job (`job_type`) | Trigger / Cron (UTC) & Manual Hook | Exact Per-User Work & Domain Rules | Idempotency, Retry Bounds & Zero-Dead-End Guarantee |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **`timezone_pace_rollover`** | Hourly (`5 * * * *`) + `POST /api/v1/jobs/timezone_pace_rollover/trigger` | Select `active` users whose IANA `users.timezone` local hour `== 00`. Evict `u:{user_id}:dash:{YYYY-MM}` and `u:{user_id}:ai_pill:{YYYY-MM}` caches so daily pace lines and `$X/day` advance. On local day `01`, compute prior month `carry_out_minor` per `rollover_mode` (`reset` = `0`, `surplus_only` = `max(0, Eff - Act)`, `full_carry` = `Eff - Act`) and materialize into new month's `carry_in_minor`. | Deterministic upsert on `(user_id, month_key, category_id)` from authoritative ledger rows; cache deletes are idempotent. Invalid IANA timezone falls back safely to UTC (never halts tick). |
| **2** | **`transfer_and_bill_sweep`** | Daily (`0 2 * * *`) + post-import commit hook + `POST /api/v1/jobs/transfer_and_bill_sweep/trigger` | Run `45–90` day cross-bank & intra-bank transfer pairing (`A.amount_minor + B.amount_minor == 0`, distinct `account_id`, `±4` days, `user_locked = 0`, absent from `rejected_transfer_pairs`). Advance all active `recurring_bills` where `next_due_date < today` using immutable `anchor_day` clamping (`Jan 31 → Feb 28/29 → Mar 31`). Update `[min_minor, max_minor]` price-creep bounds and flag simple recurring candidates (`>= 3` matching occurrences). | Matches strictly where `transfer_pair_id IS NULL`; bill advance loop bounded by hard safety cap **`<= 120` iterations** (prevents infinite loops on corrupted dates); monotonic `next_due_date >= today` guarantees re-runs are no-ops. |
| **3** | **`freshness_and_bill_check`** | Daily (`0 12 * * *`) + `POST /api/v1/jobs/freshness_and_bill_check/trigger` | Evaluate upcoming bills due before next payday against `Free-to-Use` liquidity (flag shortfalls); detect active credit-card accounts past `statement_closing_day` + grace window without a covering statement batch or with multi-week posting gaps; count open non-omnibus unclassified canonical clusters vs `ai_settings.min_batch_size` to raise a quiet UI `batch_ready` badge (**zero AI calls**). | Deterministic upsert on `(user_id, alert_type, ref_key)` updates alerts in place without duplicates; clears resolved alerts automatically when coverage or statements arrive. |
| **4** | **`bank_sync_poll`** *(Optional)* | Daily (`0 2 * * *`, when `ReadOnlyBankSyncPort` enabled) + `POST /api/v1/sync/simplefin/sync` | Iterate `simplefin_connections WHERE status != 'disconnected'` (isolated per-user error handling). Fetch incremental `30`-day lookback (clamped `1..89`), run exact 3-pass dedup + Non-AI cascade (`0` AI calls) + transfer pairing + penny-exact opening-balance calibration, and append `simplefin_sync_runs` audit row. | Exact `source_fitid` + 3-pass dedup prevents duplicate rows across retries. Transient upstream/timeout error (`<= 3` bounded retries with backoff) records `status = 'error'` and resumes next tick; `403` revoked token surfaces explicit reconnect CTA (zero silent stalls). |
| **5** | **`local_model_retrain`** | Weekly (`0 3 * * SUN`) + `POST /api/v1/ml/retrain` | Select users with `>= 50` ground-truth rows and `>= 10` newly confirmed labels since last train (delta check bypassed on manual `Retrain Now`). Apply strict **`skip_self_labels`** filter (`classification_source IN ('user', 'rule', 'merchant_memory', 'ai_confirmed')`, `deleted_at_ms IS NULL`, `transfer_pair_id IS NULL`, `is_split_parent = 0`, `is_omnibus_or_p2p = 0`). Fit TWCNB (`50–199`) or Calibrated Multinomial LogReg (`>= 200`), verify holdout metrics, and atomically overwrite `users/{user_id}/models/classifier.json` (or `u:{user_id}:ml_model`). | Pure function of current ground-truth rows + atomic single-object overwrite (`PUT`). Retrain failure leaves prior valid weights intact and logs `status = 'failed'` in `u:{user_id}:jobs` without affecting classification availability. |
| **6** | **`cleanup_and_retention`** | Daily (`30 4 * * *`, system-managed) | 1. Delete `sessions` where `(revoked_at_ms < now - 30d) OR (expires_at_ms < now - 30d)`.<br>2. Purge abandoned `import_batches` where `status = 'staged' AND created_at_ms < now - 24h`: delete raw blob, staged blob (`users/{user_id}/imports/{batch_id}/staged.json`), **canonical cache key `u:{user_id}:staged:{batch_id}`**, and relational batch row.<br>3. Enforce `users.raw_retention_days >= 0`: delete expired raw blobs and null `raw_blob_key`.<br>4. Delete `users/{user_id}/exports/*` older than `24 h` and fallback `u:{user_id}:ai_audit:*` older than `30 d`.<br>5. Resume/complete any interrupted `users.status = 'erasing'` account purges. | Timestamp-bounded deletes in chunks of `<= 500` rows; missing blob/cache keys treated as already cleaned (idempotent). Shared canonical key builder guarantees `u:{user_id}:staged:{batch_id}` and `users/{user_id}/imports/{batch_id}/staged.json` match upload writers 1:1 (zero orphaned leaks). |

### 4.3 Execution Guardrails & User-Facing Job Telemetry

- **Per-User Error Isolation & Bounded Pagination:** Every multi-tenant Cron tick iterates active users in cursor-paginated batches ordered by `user_id` inside per-user `try/catch` boundaries so one user's malformed data or upstream bank outage NEVER aborts maintenance for other tenants.
- **No Dead-End States:** Abandoned `staged` batches auto-purge at `24 h`; failed bank syncs record actionable error summaries and remain retryable; failed retrains preserve prior model weights; interrupted erasures resume on the next cleanup tick while staying locked out.
- **Shared Handler & Cooldown Parity:** Manual Web UI actions (`GET /api/v1/jobs`, `POST /api/v1/jobs/{job_type}/trigger`, `POST /api/v1/ml/retrain`) invoke the exact same per-user functions as scheduled triggers, strictly scoped to `AuthenticatedContext.user_id`, guarded by `Idempotency-Key` and a per-user cooldown (`>= 60 s`).

---

## 5. Reference Deployment Topologies *(Isolated Host, Persistence & Cost Bindings)*

> **Portability Isolation Boundary:** Everything in Sections 1–4 is strictly host-, cloud-, and language-agnostic. Concrete vendor primitives, resource tiers, and cost budgets below are isolated reference mappings corresponding to the operator's selection in [QUERIES.md](../QUERIES.md) §2.

### 5.1 Topology Comparison Matrix

| Dimension | Topology A: Serverless Edge (`$0–$5/mo`) | Topology B: Self-Hosted Single-Node Container (`$0` local / `$5–$12/mo` VPS) | Topology C: Managed PaaS + Managed DB (`$15–$40/mo`) |
| :--- | :--- | :--- | :--- |
| **Compute & Web UI** | Stateless Edge Functions + Static Web Assets (e.g., Cloudflare Workers + Static Assets) | Single container / Compose binary serving static SPA + HTTP API behind TLS reverse proxy | Stateless horizontally scalable app containers + CDN static assets |
| **`RelationalStorePort`** | Serverless SQLite (e.g., Cloudflare D1: `5 GB` Free, `5M` reads/d, `100k` writes/d; Paid `$5/mo`: `25B` reads/mo, `50M` writes/mo) | Embedded SQLite (`WAL`, `foreign_keys = ON`, `secure_delete = ON`, `temp_store = MEMORY`, `busy_timeout = 5000 ms`) OR PostgreSQL 16/17 | Managed PostgreSQL 16/17 with automated failover & read replicas |
| **`BlobStorePort`** | Zero-egress Object Storage (e.g., Cloudflare R2: `10 GB`, `$0` egress; **optional** with automatic fallback to KV for weights/staging/audits) | Owner-only (`0700`/`0600`) encrypted local volume OR self-hosted S3-compatible store (MinIO) | Private S3-compatible object bucket with lifecycle expiration rules |
| **`CacheStorePort`** | Global Edge KV (e.g., Cloudflare KV: `100k` reads/d, `1k` writes/d Free; `10M` reads / `1M` writes Paid) | In-process LRU cache (single-node) or local Valkey/Redis | Managed Redis / Valkey |
| **`SchedulerPort`** | Native Cron Triggers (`5 * * * *`, `0 2 * * *`, `0 12 * * *`, `0 3 * * SUN`, `30 4 * * *`) + optional Queues for huge multi-year archives | Embedded scheduler / `dcron` + Postgres `FOR UPDATE SKIP LOCKED` (or serialized SQLite writer lock) | Managed cron trigger service + managed job queue |
| **Point-in-Time Recovery** | Platform Time Travel (`7` days Free / `30` days Paid) | Streaming WAL backup (e.g., Litestream / pgBackRest) to encrypted off-box bucket | Continuous managed PostgreSQL PITR (`7–35` days) |
| **Typical Hosting Cost** | **`$0/mo`** (1–4 household users) · **`$5/mo`** (25–100 users) | **`$0/mo`** (home server) · **`$5–$12/mo`** (small VPS) | **`$15–$40/mo`** (managed small SaaS) |

### 5.2 Topology A (`$0–$5/mo` Serverless Edge) Free-Tier Engineering Habits

Deployments selecting Topology A stay effortlessly inside the **`$0/month`** Free Tier (and scale cleanly to `$5/month` Paid with zero code rewrites) by observing four operational habits:

1. **Client-Side Statement Pre-Parsing (Keep Edge CPU `< 10 ms`):** PDF layout/table extraction, multi-bank CSV/QFX parsing, Custom CSV Column-Mapping Wizard previews, and `file_sha256` hashing execute inside the browser tab; the server receives chunked normalized rows (`50–100`/batch) alongside optional raw blob archival, keeping server-side validation and non-AI classification under `2–5 ms` CPU.
2. **Batched Relational Writes & `user_id`-Leading Indexes:** Execute statement commits, transfer pairings, and rollups inside single multi-statement atomic batches (`<= 50` statements/chunk) rather than per-row write loops, keeping a full monthly multi-bank import (`300–500` rows) to a tiny fraction of the `100k`/day write budget.
3. **Cache Write Discipline (`<= 1k` Free Writes/Day):** Throttle session TTL refreshes to `<= 1` write per 24h per active device; keep authoritative monthly AI call counts and ledgers strictly in the relational store; update `u:{user_id}:ai_pill:{YYYY-MM}` and dashboard caches only at commit/mutation boundaries rather than on reads.
4. **Separate, Near-Zero Optional `BatchLlmPort` Spend:** Hosting cost stays completely decoupled from optional generative fallback (`$0/mo` in Zero-AI Mode; steady-state `0–1` large batched calls/user/month across up to `100` redacted merchant clusters per call, decaying toward `$0` as confirmed labels promote into permanent local rules).

All authentication, tenant-isolation, encryption, SSRF, PII-redaction, retention, erasure, and background-job invariants in this document are verified continuously by Layers 1, 2, and 4 of [test-and-proof-suite.md](../verification/test-and-proof-suite.md).
