---
id: contracts.ports-and-events
domain: contracts
depends_on: [contracts.domain-model]
produces: [hexagonal-port-interfaces, http-json-api-surface, institution-profile-schema, batch-llm-schema, domain-events, error-taxonomy]
---

# Hexagonal Ports, HTTP/JSON API Surface & Canonical Schemas

Defines the 7 portable hexagonal I/O ports isolating the headless core from infrastructure and vendors, the canonical browser-facing HTTP/JSON API route surface, the declarative Institution Format Profile JSON schema, the provider-agnostic Batch Classification JSON Schema, internal domain events, and error/idempotency contracts. All domain types reference [domain-model.md](domain-model.md).

---

## 1. Hexagonal Architecture & Concurrency Rules

```mermaid
flowchart LR
  UI["Responsive Web Browser (Desktop & Mobile + Client Pre-Parser)"]
  API["Authenticated HTTP/JSON API & CSRF Boundary"]
  CORE["Headless Domain Core (Ingestion, Rules/ML, AI Governance, Liquidity & Pacing)"]

  REL["RelationalStorePort"]
  BLOB["BlobStorePort (Optional)"]
  CACHE["CacheStorePort"]
  SCHED["SchedulerPort"]
  IDP["IdentityProviderPort"]
  LLM["BatchLlmPort (Optional / Zero-AI Default)"]
  SYNC["ReadOnlyBankSyncPort (Optional)"]

  UI -->|"HTTPS + __Host-session Cookie + Idempotency-Key"| API
  API --> CORE
  CORE --> REL
  CORE --> BLOB
  CORE --> CACHE
  SCHED -->|"Idempotent Per-User Triggers"| CORE
  API <--> IDP
  CORE -->|"Approved Redacted Batches Only"| LLM
  CORE -->|"Opt-In AEAD + SSRF-Allowlisted Sync"| SYNC
```

1. **Zero Storage Locks Across External I/O:** Relational transactions MUST NEVER be held open across `BatchLlmPort`, `ReadOnlyBankSyncPort`, `IdentityProviderPort`, or `BlobStorePort` network calls.
2. **Deterministic Ascending-ID Locking:** Any transaction mutating multiple rows (inter-category budget moves, transfer pairing/unpairing, merchant merges, split replacement) MUST lock or order target rows by ascending `(table_rank, id)` to prevent lock-order deadlocks.
3. **Graceful Optional Ports:** If `BlobStorePort` is unconfigured, staged payloads, ML weights, and redacted AI audits fall back transparently to canonical `CacheStorePort` keys (`u:{user_id}:...`) while raw statement archival disables cleanly. If `BatchLlmPort` is unconfigured, `zero_ai_mode` locks `true`. If `ReadOnlyBankSyncPort` lacks its encryption key, sync routes fail closed (`503 SYNC_UNAVAILABLE`) before claiming any external token.
4. **Zero Stub Adapters in Production:** Production deployments wire exclusively to real storage, auth, parser, and opt-in connector adapters; synthetic adapters exist strictly inside [verification/test-and-proof-suite.md](../verification/test-and-proof-suite.md).

---

## 2. Outbound Hexagonal Port Contracts (7 Ports)

### 2.1 `RelationalStorePort`

Authoritative ACID multi-tenant persistence for all 24 relational entities in [domain-model.md](domain-model.md).

| Operation | Inputs | Outputs | Preconditions / Semantics |
| :--- | :--- | :--- | :--- |
| `begin_tx` / `run_atomic_batch` | `user_id: UUID`, `mode: read_only \| read_write`, `statements/ops` | `TxHandle` / `BatchResult` | Enforces foreign keys (`ON`), `CHECK` constraints, and mandatory `user_id` scoping; rejects cross-tenant writes |
| `query_paginated` | `tx`, `user_id`, `filter`, `cursor: Option<Utf8Text>`, `limit: Int32` (`1..200`) | `Page<T>` (`data`, `next_cursor`, `has_more`) | Deterministic keyset order (e.g., `(posted_date DESC, id DESC)`) |
| `upsert_idempotency_key` | `tx`, `(user_id, method, path, key_hash)`, `request_sha256`, `response` | `IdempotencyOutcome` (`fresh \| replay(response) \| conflict`) | Atomic replay protection for non-idempotent `POST` mutations |
| `bump_ledger_version` | `tx`, `user_id` | `Int64` (new `ledger_version`) | Called inside every ledger/budget/goal write transaction to invalidate cached analytics cleanly |
| `erase_tenant_data` | `user_id` | `Int64` (deleted row count) | Deletes all tenant rows across all user-owned tables in FK-safe order within bounded batches; idempotent on retry |

### 2.2 `BlobStorePort` *(Optional)*

Private, tenant-prefixed binary/JSON artifact storage (`users/{user_id}/...`).

| Operation | Inputs | Outputs | Preconditions / Semantics |
| :--- | :--- | :--- | :--- |
| `is_configured` | — | `Bool` | Signals whether object storage is bound or fallback mode applies |
| `put_object` | `user_id`, `blob_key`, `content_type`, `bytes`, `max_bytes: Int32` | `Sha256Hex` | Rejects keys not prefixed `users/{user_id}/` or containing `..`/symlinks (`BLOB_PATH_FORBIDDEN`); enforces `<= 4 MiB` on raw statement uploads |
| `get_object` | `user_id`, `blob_key` | `Option<Bytes>` | Verifies strict `users/{user_id}/` prefix ownership |
| `delete_object` / `delete_user_prefix` | `user_id`, `blob_key` / `users/{user_id}/` | `Int32` (deleted count) | Idempotent; `delete_user_prefix` paginates until zero tenant blobs remain |

### 2.3 `CacheStorePort`

Low-latency TTL cache and optional fallback store for ephemeral artifacts; NEVER the sole source of truth for revocations or financial balances.

| Operation | Inputs | Outputs | Preconditions / Semantics |
| :--- | :--- | :--- | :--- |
| `get` / `put` / `delete` | `canonical_key`, `value: Bytes`, `ttl_sec: Int32` | `Option<Bytes>` / `Unit` | Key MUST originate from the canonical registry in [domain-model.md](domain-model.md) §5.2 |
| `increment_window` | `rate_key`, `window_sec: Int32`, `limit: Int32` | `Record<count: Int32, allowed: Bool, reset_at_ms: UtcTimestampMs>` | Enforces per-IP and per-user rate limits on auth, upload, and AI execute routes |
| `delete_user_keys` | `user_id`, `known_keys: List<Utf8Text>` | `Int32` | Removes tenant session, staging, pill, and model fallback entries during cascading erasure |

### 2.4 `SchedulerPort`

Periodic, idempotent background execution isolated per user.

| Operation | Inputs | Outputs | Preconditions / Semantics |
| :--- | :--- | :--- | :--- |
| `register_schedule` | `job_name`, `cron_utc`, `handler` | `Unit` | Canonical schedules: hourly/daily staged & session cleanup, daily `02:00 UTC` optional read-only bank sync, daily rollover & bill-advance sweep, weekly/threshold-triggered ML weight refresh |
| `enqueue_async_job` *(optional)* | `user_id`, `job_id`, `job_type`, `payload_json` | `Unit` | Optional offload for large multi-year historical archives or export ZIP assembly; falls back synchronously when queue worker is absent |
| `run_per_user_isolated` | `active_user_ids`, `fn(user_id)` | `Record<succeeded: Int32, failed: Int32>` | Catches per-user errors so one user's broken sync or malformed job never halts other tenants |

### 2.5 `IdentityProviderPort`

Pluggable multi-mode authentication supporting OIDC/OAuth2 PKCE, local username/password, hybrid, or single-user local mode.

| Operation | Inputs | Outputs | Preconditions / Semantics |
| :--- | :--- | :--- | :--- |
| `capabilities` | — | `AuthConfig` (`auth_mode: oidc \| password \| hybrid \| local`, `oidc_providers: List<Record<provider_id, display_name>>`, `registration_enabled: Bool`, `simplefin_supported: Bool`, `llm_configured: Bool`) | Exposed publicly via `GET /api/v1/auth/config` |
| `start_oidc_pkce` | `provider_id`, `redirect_uri`, `return_to` | `Record<authorize_url, state_nonce, code_verifier, nonce>` | Enforces S256 PKCE + relative `return_to` allowlist (prevents open redirects) |
| `verify_oidc_callback` | `provider_id`, `code`, `code_verifier`, `expected_nonce` | `VerifiedIdentity` (`provider_id`, `external_subject`, `email`, `email_verified`, `display_name`, `avatar_url`) | Validates JWT signature via cached JWKS, `iss`, `aud`, `exp`, and `nonce` |
| `hash_password` / `verify_password` | `plaintext`, `stored_hash: Option<Utf8Text>` | `Utf8Text` / `Bool` | PBKDF2-HMAC-SHA256 (`>= 100_000` iters, 16-byte CSPRNG salt, 256-bit digest) or Argon2id; constant-time comparison; when user absent (`stored_hash = ⊥`), MUST verify against a constant `DUMMY_PASSWORD_HASH` to equalize login latency |
| `mint_session_token` | — | `Record<raw_token: Utf8Text, token_hash: Sha256Hex>` | 256-bit CSPRNG opaque token; only `token_hash` persisted in `sessions` & `CacheStorePort` |

### 2.6 `BatchLlmPort` *(Optional — Zero-AI Default)*

Provider- and model-agnostic structured JSON batch classification over HTTPS (or local loopback endpoint if explicitly opted in via [QUERIES.md](../QUERIES.md)).

| Operation | Inputs | Outputs | Preconditions / Semantics |
| :--- | :--- | :--- | :--- |
| `metadata` | — | `Option<Record<provider_id, model_id, max_clusters_limit: Int32, configured: Bool>>` | Returns `⊥` / `configured = false` when no API key/endpoint is bound (locks Zero-AI Mode) |
| `classify_batch` | `BatchLlmRequest` (§5.1), `timeout_ms: Int32` (default `90_000`), `cancel` | `BatchLlmResponse` (`classifications[]`, `prompt_tokens`, `output_tokens`, `latency_ms`) | Strictly rejects unredacted or extra fields; uses `temperature <= 0.1` and strict JSON output format; disables HTTP redirects; never logs secrets |

### 2.7 `ReadOnlyBankSyncPort` *(Optional)*

Zero-bank-credential read-only account/transaction fetch (e.g., SimpleFIN Bridge protocol).

| Operation | Inputs | Outputs | Preconditions / Semantics |
| :--- | :--- | :--- | :--- |
| `is_ready` | — | `Bool` | Returns `true` ONLY when high-entropy encryption key is present (`fail-closed` before claiming single-use Setup Tokens!) |
| `validate_host_allowlist` | `url: Utf8Text` | `Result<VerifiedHost, DomainError>` | Enforces HTTPS only, port `443` only, rejects raw IPv4/IPv6/numeric-IP/localhost/RFC 1918/CGNAT, permits strictly allowlisted hosts (`simplefin.org` / `*.simplefin.org`); re-checked on every redirect hop |
| `claim_setup_token` | `base64_setup_token: Utf8Text` | `Record<access_url_encrypted, provider_host, initial_account_set>` | Verifies `is_ready() = true` BEFORE decoding/claiming token; validates claim URL & returned Access URL against SSRF allowlist; strips inline `user:pass@` into explicit `Authorization: Basic` header; pre-validates live fetch and returns `initial_account_set` to avoid double-fetching |
| `fetch_accounts` | `access_url_encrypted`, `start_epoch_sec: Int64`, `include_pending: Bool`, `timeout_ms: Int32` | `SyncAccountSet` (`accounts[]`, `transactions[]` with UTC-parsed `IsoDate`, `warnings[]` normalizing v1 `errors[]` & v2 `errlist[]`) | Decrypts in memory only (AES-256-GCM), strips inline URL credentials into `Authorization: Basic`, parses Unix seconds strictly in UTC |

---

## 3. Canonical HTTP/JSON API Surface

### 3.1 Transport, Auth, CSRF & Pagination Conventions

- **Base Paths & Encoding:** All JSON resources live under `/api/v1/*` (`application/json; charset=utf-8`); browser OIDC redirects live under `/auth/oidc/*`; raw file uploads use `multipart/form-data` (or short-lived presigned binary `PUT`); exports return `application/zip`, `application/json`, or `text/csv`.
- **Session & Tenant Scoping:** Protected routes validate the `__Host-session` cookie (`HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, 7-day TTL) via `CacheStorePort` fast-path AND authoritative `RelationalStorePort` check (`sessions.revoked_at_ms IS NULL`, `expires_at_ms > now`, `sessions.session_version == users.session_version`). Client-supplied `user_id` fields are ignored; foreign tenant IDs return `404 NOT_FOUND` (no existence oracle).
- **CSRF Defense-in-Depth:** Every state-changing request (`POST`, `PUT`, `PATCH`, `DELETE`) — including public `/api/v1/auth/login` and `/api/v1/auth/register` — rejects `Sec-Fetch-Site: cross-site` AND verifies `Origin` (or `Referer`) matches configured `APP_ORIGIN` (`403 CSRF_FAILED`).
- **Pagination, ETag & Idempotency:** List routes use opaque cursor pagination `{ "data": [...], "page": { "next_cursor": "..." | null, "has_more": false } }`. Polling endpoints (`GET /api/v1/imports/{id}`, `GET /api/v1/jobs`) support `ETag` / `If-None-Match` (`304`). Non-idempotent `POST` mutations honor `Idempotency-Key` scoped to `(user_id, method, path, sha256(key))`.

### 3.2 Auth & Account Routes

| Method & Path | Purpose | Key Request Inputs | Response Contract |
| :--- | :--- | :--- | :--- |
| `GET /api/v1/auth/config` | Public auth & connector capability discovery. | None. | `200` `{ auth_mode, oidc_providers[], registration_enabled, simplefin_supported, llm_configured }` |
| `GET /auth/oidc/{provider_id}/start` | Initiate OIDC + S256 PKCE login. | Optional relative `?return_to=/...`. | `302` redirect to provider; stores `oidc:{state_nonce}` (`10 min` TTL) |
| `GET /auth/oidc/{provider_id}/callback` | Verify OIDC `id_token`, upsert `users` + `auth_identities`, mint session. | Query `code`, `state`. | `302` to `return_to`; sets `__Host-session` cookie |
| `POST /api/v1/auth/register` | Register local username/password account *(when enabled)*. | `{ email, username, password, display_name?, timezone? }`. | `201` user profile + sets `__Host-session` cookie + seeds starter taxonomy |
| `POST /api/v1/auth/login` | Authenticate local username/email + password (timing-equalized). | `{ identifier, password }`. | `200` user profile + sets `__Host-session` cookie |
| `POST /api/v1/auth/change-password` | Rotate password & optionally revoke all other sessions. | `{ current_password, new_password, revoke_other_sessions?: true }`. | `200` `{ updated: true, revoked_other_sessions }` (increments `users.session_version` and updates current session in place) |
| `POST /api/v1/auth/logout` / `.../logout-all` | Revoke current session or all sessions for signed-in user. | None. | `204` / `200` `{ revoked_count }` + clears `__Host-session` |
| `GET /api/v1/auth/sessions` / `DELETE /api/v1/auth/sessions/{id}` | List active sessions or revoke one specific device session. | Path `id` on DELETE. | `200` `{ data: [...] }` / `204` (clears cookie if current session) |
| `GET /api/v1/me` / `PATCH /api/v1/me` | Read or update user profile, timezone, currency, and governance summary. | PATCH `{ display_name?, timezone?, default_currency? }`. | `200` `{ user_id, email, username, display_name, timezone, default_currency, zero_ai_mode, monthly_call_cap }` |
| `DELETE /api/v1/account` | Permanent cascading erasure across relational, blob, and cache stores. | `{ confirm_email, export_acknowledged: true }`. | `202` `{ job_id, status: "queued" }` + revokes all sessions immediately |

### 3.3 Institutions, Accounts & Optional Read-Only Bank Sync

| Method & Path | Purpose | Key Request Inputs | Response Contract |
| :--- | :--- | :--- | :--- |
| `GET /api/v1/institutions` | List built-in profiles (BofA first-class + 8 US banks) & user custom profiles. | Optional `?format=pdf\|csv\|qfx\|ofx`. | `200` `{ builtin: [...], custom: [...] }` |
| `POST /api/v1/institutions/custom` | Persist a reusable Custom CSV Column-Mapping profile. | Declarative Institution Format Profile JSON (§4). | `201` `{ id, slug, display_name }` |
| `GET /api/v1/accounts` / `POST` | List accounts with derived `balance_minor`, or create an account. | POST `{ institution_id, name, kind, currency_code?, last4_label?, opening_balance_minor, opening_balance_date, statement_closing_day?, payment_due_day?, credit_limit_minor? }`. | `200` `{ data: [...] }` / `201` created account |
| `PATCH /api/v1/accounts/{id}` / `DELETE` | Update account metadata/cycle anchors, archive, or delete (`?cascade=true`). | PATCH `{ name?, credit_limit_minor?, statement_closing_day?, payment_due_day?, is_archived? }`. | `200` updated account or `{ id, deleted: true }` |
| `GET /api/v1/accounts/{id}/statement-cycles` | Statement billing periods, card utilization, and payment status. | Optional `?from=YYYY-MM-DD&to=YYYY-MM-DD`. | `200` `{ account_id, cycles: [{ cycle_start, cycle_end, statement_balance_minor, credits_since_close_minor, payment_status, checksum_verified }] }` |
| `GET /api/v1/sync/simplefin/status` | Check optional read-only bridge readiness, connection status, and latest run. | None. | `200` `{ supported, connected, provider_host?, status?, include_pending?, last_synced_at_ms?, last_sync_summary? }` |
| `POST /api/v1/sync/simplefin/connect` | Claim single-use Setup Token (fail-closed if key missing), encrypt, validate & initial sync. | `Idempotency-Key`; `{ setup_token, include_pending?: false }`. | `201` `{ connection_id, provider_host, initial_sync_run }` |
| `POST /api/v1/sync/simplefin/sync` / `GET .../runs` | Trigger manual incremental read-only sync (`0` AI calls) or list run history. | POST optional `{ lookback_days?: 30, include_pending?: boolean }`. | `200`/`202` `{ run_id, status, accounts_synced, tx_inserted, tx_duplicates, transfers_paired, non_ai_classified, unknown_remaining, warnings[] }` |
| `DELETE /api/v1/sync/simplefin/disconnect` | Delete encrypted bridge credentials while preserving all imported accounts & ledger rows. | None. | `200` `{ disconnected: true, preserved_accounts }` |

### 3.4 Imports, Staging, Pre-Flight, Commit & Rollback

| Method & Path | Purpose | Key Request Inputs | Response Contract |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/imports/upload` | Validate checksum, optionally archive raw file (`<= 4 MiB`), stage normalized rows. | `multipart/form-data` (`file`, `account_id`, `profile_id?`, optional `client_extracted_rows_json`) or JSON payload. | `201` `{ batch_id, status, file_sha256, duplicate_of_batch_id?, detected_profile_id, checksum: { status, discrepancy_minor }, requires_column_mapping }` |
| `GET /api/v1/imports/{batch_id}` | Poll staging status, checksum verdict, dedup counts, and pre-flight summary (`ETag`-aware). | Path `batch_id`. | `200` `{ batch_id, status, checksum, counts, requires_column_mapping, preflight? }` |
| `POST /api/v1/imports/{batch_id}/map-columns` | Apply Custom CSV Wizard mapping and optionally save reusable profile. | `{ column_map, header_row_offset, delimiter, encoding, date_format, amount_sign_rules, save_as_profile_name? }`. | `200` `{ batch_id, status: "staged", preview_rows[], saved_institution_id? }` |
| `POST /api/v1/imports/{batch_id}/preflight` | Run all Non-AI tiers + Omnibus/P2P bypass + PII scrubber; emit `dry_run` plan & `preflight_hash` (`0` AI calls). | Optional `{ max_clusters_per_call?: 100 }`. | `200` `{ preflight_hash, total_new_rows, local_resolved_by_tier, quick_review_bypass_rows, unresolved_rows, unique_unknown_clusters, planned_ai_calls, policy_state, sample_redacted_clusters[] }` |
| `POST /api/v1/imports/{batch_id}/commit` | Atomically commit staged batch under user's chosen policy. | `Idempotency-Key`; `{ mode: "zero_ai" \| "defer_unknowns" \| "approve_ai_batch", preflight_hash, approved_ai_calls?, auto_pair_transfers?: true }`. | `200` or `202` `{ batch_id, status: "committed", committed_count, deferred_unknown_count, paired_transfers_count, ai_run_id? }` |
| `POST /api/v1/imports/{batch_id}/rollback` | Atomically undo staged or committed batch rows, transfer links, and batch-origin dedup fingerprints. | `Idempotency-Key`; optional `{ reason }`. | `200` `{ batch_id, status: "rolled_back", reverted_transactions, unlinked_transfers }` |

### 3.5 Transactions, Splits, Transfers & Triage

| Method & Path | Purpose | Key Request Inputs | Response Contract |
| :--- | :--- | :--- | :--- |
| `GET /api/v1/transactions` / `POST` | Paginated multi-bank ledger search, or create manual transaction. | GET query `account_id`, `category_id`, `merchant_id`, `from`, `to`, `provenance`, `unreviewed_only`, `q`, `cursor`, `limit`. | `200` cursor page with `classification_source`, `user_locked`, `transfer_pair_id`, `is_split_parent` / `201` created row |
| `GET` / `PATCH` / `DELETE /api/v1/transactions/{id}` | Inspect provenance trace, edit fields (sets `user_locked = true`), or soft-delete (preserves dedup tombstones). | PATCH `{ category_id?, merchant_id?, display_name?, notes?, tags?, excluded_from_budget?, reconciled?, create_rule_from_edit? }`. | `200` detail + `splits[]` + `provenance_trace` / `{ id, soft_deleted: true }` |
| `PUT /api/v1/transactions/{id}/splits` | Atomically replace category splits (`SUM(amount_minor) == parent.amount_minor`, `>= 2` rows). | `{ splits: [{ category_id, amount_minor, memo?, goal_id? }] }`. | `200` updated parent + `splits[]` (or `422 INVALID_SPLIT_SUM`) |
| `POST /api/v1/transactions/bulk` | Bulk recategorize, tag, mark reviewed, lock/unlock, or soft-delete. | `Idempotency-Key`; `{ transaction_ids[], action, payload }`. | `200` `{ updated_count, skipped_locked_count }` |
| `POST /api/v1/transfers/pair` / `DELETE /api/v1/transfers/{pair_id}` | Pair two opposite-minor-unit rows across distinct accounts, or unlink & optionally suppress future matching. | POST `{ outflow_transaction_id, inflow_transaction_id }`; DELETE `?suppress_future_match=true`. | `201` `{ pair_id, amount_minor, cross_institution }` / `200` `{ unlinked: true, suppressed }` |
| `GET /api/v1/triage/queue` / `POST /api/v1/triage/{id}/resolve` | Load Quick Review inbox (omnibus/P2P, medium-confidence ML `0.60–0.84`, deferred unknowns, transfer candidates) and resolve. | POST `{ resolution: "categorize" \| "split" \| "confirm_transfer" \| "reject_transfer" \| "exclude", category_id?, splits?, merchant_name?, promote_rule?, apply_to_similar_open? }`. | `200` cursor page / `{ resolved_ids[], promoted_rule_id?, remaining_queue_count }` |

### 3.6 Budgets, Analytics, Paychecks, Bills & Goals

| Method & Path | Purpose | Key Request Inputs | Response Contract |
| :--- | :--- | :--- | :--- |
| `GET /api/v1/dashboard/daily-checkin` | Aggregate home payload: derived `Free-to-Use`, Cash on Hand vs. Plan, bill-aware daily allowance, triage count, Telemetry Pill. | Optional `?month=YYYY-MM`. | `200` `{ free_to_use_minor, liquid_cash_minor, unpaid_cc_minor, upcoming_cash_bills_minor, goal_earmarks_minor, daily_allowance_minor, budget_health[], next_bills[], triage_count, ai_telemetry }` |
| `GET` / `PUT /api/v1/budgets/{month}` / `POST .../move` | Read/upsert leaf monthly budgets (`reset`/`surplus_only`/`full_carry`), or atomically move allocation between two leaf categories. | PUT `{ categories: [{ category_id, target_minor, rollover_mode }] }`; POST move `{ from_category_id, to_category_id, amount_minor, memo? }`. | `200` monthly plan with `carry_in_minor`, `actual_minor`, `unpaid_bills_minor`, `daily_allowance_minor`, `pace_status`, `unbudgeted[]` |
| `GET /api/v1/analytics/{view}` | Serve split-expanded, transfer-excluded datasets: `deviation-treemap`, `sankey`, `burn-curve`, `heatmap` *(includes per-day category donuts)*, `waterfall`, `annual-matrix`, `merchants`. | Query `from`, `to`, `account_ids?`, `depth?`, `sort_by?`. | `200` `{ view, range, ledger_version, series, totals }` |
| `GET/POST/PATCH/DELETE /api/v1/pay-schedules` | CRUD paycheck cadences with weekend roll-to-Friday & clamped anchor dates. | `{ account_id, name, cadence, anchor_date, second_payday?, roll_weekends_to_friday, estimated_net_minor }`. | `200`/`201` schedule + computed `next_payday` |
| `GET/POST/PATCH/DELETE /api/v1/recurring-bills` | CRUD recurring obligations with `anchor_day` clamping, `min`/`max` bounds, and `is_cc_autopay_transfer`. | `{ account_id?, category_id?, merchant_key, name, anchor_day, cadence, expected_minor, min_minor?, max_minor?, is_cc_autopay_transfer?, mark_paid_date? }`. | `200`/`201` bill + `next_due_date` + `coverage_status` |
| `GET /api/v1/forecast/paycheck-bridge` / `.../annual-bills` | Paycheck Bridge with backward overflow cascade (`?horizon_days=90`) or 12-month clamped bill cap projection (`?start_month=YYYY-MM`). | Optional horizon params. | `200` pay-window bridge (`windows[]`, `bridge_deficit_minor`) or 12-month schedule |
| `GET/POST/PATCH/DELETE /api/v1/goals` & `GET /api/v1/goals/savings-reconciliation` | CRUD dual-layer sinking goals (`reserved_minor + used_minor`) and verify per-account earmark cash reality. | `{ account_id, name, target_minor, reserved_minor?, used_minor?, target_date?, paycheck_contribution_minor? }`. | `200`/`201` goal or `{ accounts: [{ account_id, balance_minor, earmarked_minor, unallocated_buffer_minor, deficit_minor }] }` |

### 3.7 Merchants, Rules, Local ML, AI Metering, Jobs & Exports

| Method & Path | Purpose | Key Request Inputs | Response Contract |
| :--- | :--- | :--- | :--- |
| `GET /api/v1/merchants`, `PATCH /api/v1/merchants/{id}` & `POST /api/v1/merchants/merge` | Manage canonical merchants, defaults, omnibus toggles, and alias merging. | Merge `{ source_merchant_ids[], target_merchant_id }`. | `200` paginated list / updated merchant / `{ transactions_updated }` |
| `GET/POST/PATCH/DELETE /api/v1/rules`, `POST .../test-sandbox`, `GET .../suggestions` | CRUD 3-stage ReDoS-checked rules, live dry-run sandbox, and 3-of-5 habit / unpromoted AI suggestions. | Sandbox `{ rule_draft, sample_limit?: 50 }`. | `200`/`201` rule / `{ matched_count, sample_diffs[] }` / `{ suggestions[] }` |
| `GET /api/v1/ml/status` / `POST /api/v1/ml/retrain` | Inspect per-user TWCNB / LogReg status (trained rows, holdout F1, model type) or trigger retrain. | POST optional `{ force?: boolean }`. | `200` `{ model_type, trained_row_count, holdout_f1_bps, trained_at_ms, ready }` / `202` `{ job_id }` |
| `GET /api/v1/ai/telemetry-pill` | Lightweight cached snapshot for top-bar AI Call Telemetry Pill. | None. | `200` `{ calls_this_month, monthly_cap, calls_lifetime, zero_ai_mode, local_resolution_bps_30d, deferred_unknown_clusters, provider_id, model_id }` |
| `GET /api/v1/ai/runs` / `GET /api/v1/ai/runs/{run_id}` | Browse immutable AI Call Ledger or inspect one run's redacted audit + clusters. | Query `from`, `to`, `status`, `batch_id`, `cursor`, `limit`. | `200` paginated runs / run detail + `clusters[]` + redacted payload |
| `POST /api/v1/ai/clusters/{cluster_id}/disposition` | Confirm, override, or reject a cluster; confirmation promotes permanent `ai_promoted` rule (`0` future AI calls). | `{ disposition: "confirmed" \| "overridden" \| "rejected", override_category_id?, override_merchant_name?, promote_to_rule: true, apply_to_cluster_rows: true }`. | `200` `{ cluster_id, disposition, updated_transactions, promoted_rule_id? }` |
| `GET/PUT /api/v1/ai/settings` | Read or update Zero-AI Mode, Monthly Cap, batch sizing, and auto-apply confidence. | PUT `{ zero_ai_mode, monthly_call_cap, max_clusters_per_call, min_batch_size, min_auto_apply_confidence_bps, auto_promote_confirmed_rules }`. | `200` persisted settings + active read-only `provider_id` / `model_id` |
| `POST /api/v1/ai/deferred-batch/preview` / `.../execute` | Preview combined deferred unknown clusters across imports, then run on explicit confirmation. | Execute: `Idempotency-Key`; `{ preflight_hash, approved_ai_calls }`. | `200` dry-run plan / `202` `{ run_id, job_id, status: "running" }` |
| `GET /api/v1/jobs`, `POST /api/v1/jobs/{job_type}/trigger`, `GET /api/v1/alerts`, `POST /api/v1/exports` | Poll jobs, manually run eligible maintenance jobs, read/dismiss alerts, generate portable CSV/JSON export bundles. | Exports: `Idempotency-Key`; `{ format: "csv" \| "json_bundle", include_ai_ledger: true, from?, to? }`. | `200`/`202` job status, alerts list, or export job resolving to authenticated download |

---

## 4. Declarative Institution Format Profile JSON Schema (`draft/2020-12`)

Built-in profiles (Bank of America Checking/Savings/Credit Card across PDF, CSV, QFX/OFX; Chase, Capital One, Amex, Citi, Wells Fargo, Discover, Ally, Apple Card) and user-saved Custom CSV Wizard profiles share one portable manifest:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "InstitutionFormatProfile",
  "type": "object",
  "additionalProperties": false,
  "required": ["profile_id", "institution_slug", "display_name", "source", "account_types", "format", "amount_sign_rules"],
  "properties": {
    "profile_id": { "type": "string", "minLength": 3, "maxLength": 100 },
    "institution_slug": { "type": "string", "pattern": "^[a-z0-9_]+$" },
    "display_name": { "type": "string", "minLength": 1, "maxLength": 120 },
    "source": { "enum": ["builtin", "user_custom"] },
    "account_types": { "type": "array", "minItems": 1, "items": { "enum": ["checking", "savings", "credit_card", "cash"] } },
    "format": { "enum": ["csv", "pdf", "qfx", "ofx"] },
    "detection_headers": { "type": "array", "items": { "type": "string" } },
    "tabular_rules": {
      "type": "object",
      "properties": {
        "header_row_offset": { "type": "integer", "minimum": 0, "maximum": 50 },
        "headerless_column_count": { "type": "integer", "minimum": 3, "maximum": 20 },
        "delimiter": { "enum": [",", ";", "\t", "auto"] },
        "encoding": { "enum": ["utf-8", "windows-1252", "auto"] },
        "date_format": { "type": "string" },
        "skip_row_patterns": { "type": "array", "items": { "type": "string", "maxLength": 200 } },
        "status_filter": { "type": "object", "properties": { "column": { "type": "string" }, "exclude_values": { "type": "array", "items": { "type": "string" } } } },
        "column_map": { "type": "object", "additionalProperties": { "type": ["string", "integer"] } }
      }
    },
    "ofx_rules": {
      "type": "object",
      "properties": {
        "charset_fallback": { "type": "string" },
        "intu_bids": { "type": "array", "items": { "type": "string" } },
        "strip_dotted_tags": { "type": "boolean" },
        "merge_name_and_memo": { "type": "boolean" },
        "preserve_credit_sign": { "type": "boolean" }
      }
    },
    "pdf_rules": {
      "type": "object",
      "properties": {
        "y_tolerance": { "type": "number", "minimum": 0.5, "maximum": 10.0 },
        "sections": { "type": "array", "items": { "type": "string" } },
        "negate_credit_card_balances": { "type": "boolean" }
      }
    },
    "amount_sign_rules": {
      "type": "object",
      "required": ["mode"],
      "properties": {
        "mode": { "enum": ["signed_single_column", "inverted_cc_single_column", "split_debit_credit", "unsigned_with_type_column"] },
        "outflow_multiplier": { "enum": [-1, 1] },
        "decimal_separator": { "enum": [".", ","] }
      }
    },
    "descriptor_cleanup_patterns": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["pattern", "replacement"],
        "properties": { "pattern": { "type": "string", "maxLength": 200 }, "replacement": { "type": "string", "maxLength": 80 } }
      }
    },
    "checksum_rules": {
      "type": "object",
      "properties": {
        "enabled": { "type": "boolean" },
        "equation": { "enum": ["opening_plus_net_equals_ending", "running_balance_step_match", "none"] },
        "block_commit_on_mismatch": { "type": "boolean" }
      }
    }
  }
}
```

### Reference Built-In Example: Bank of America Checking CSV

```json
{
  "profile_id": "bofa.checking.csv.v1",
  "institution_slug": "bank_of_america",
  "display_name": "Bank of America — Checking & Savings (Web CSV)",
  "source": "builtin",
  "account_types": ["checking", "savings"],
  "format": "csv",
  "detection_headers": ["Date", "Description", "Amount", "Running Bal."],
  "tabular_rules": {
    "header_row_offset": 6,
    "delimiter": ",",
    "encoding": "windows-1252",
    "date_format": "MM/DD/YYYY",
    "skip_row_patterns": ["^Beginning balance as of"],
    "column_map": { "posted_date": "Date", "description": "Description", "amount": "Amount", "running_balance": "Running Bal." }
  },
  "amount_sign_rules": { "mode": "signed_single_column", "outflow_multiplier": 1, "decimal_separator": "." },
  "descriptor_cleanup_patterns": [
    { "pattern": "^CHECKCARD\\s+\\d{4}\\s+", "replacement": "" },
    { "pattern": "^PURCHASE\\s+AUTHORIZED\\s+ON\\s+\\d{2}/\\d{2}\\s+", "replacement": "" },
    { "pattern": "\\s+DES:.*$", "replacement": "" },
    { "pattern": "\\s+CARD\\s+\\d{4}$", "replacement": "" }
  ],
  "checksum_rules": { "enabled": true, "equation": "running_balance_step_match", "block_commit_on_mismatch": true }
}
```

---

## 5. Provider-Agnostic Batch Classification JSON Schema (`draft/2020-12`)

Every `BatchLlmPort` adapter translates this canonical request/response contract to its configured `provider_id` / `model_id` without altering payload minimization or validation semantics.

### 5.1 Canonical Minimized Request Payload (Strict 7-Field Clusters)

Forbidden outbound fields: `user_id`, email, institution/account names, exact transaction dates, running balances, raw unredacted descriptions, account/card numbers, or personal `notes`.

```json
{
  "allowed_categories": [
    "Food & Dining > Coffee & Cafes",
    "Food & Dining > Groceries",
    "Transportation > Tolls & Parking",
    "Subscriptions & Media > Software & Cloud"
  ],
  "clusters": [
    {
      "cluster_id": "cl_01",
      "merchant_key": "blue bottle coffee",
      "samples": ["BLUE BOTTLE COFFEE SAN FRANCISCO CA", "SQ *BLUE BOTTLE COFFEE OAKLAND CA"],
      "tx_count": 3,
      "direction": "debit",
      "median_amount_minor": -675,
      "account_kinds": ["checking", "credit_card"]
    }
  ]
}
```

### 5.2 Structured Response Validation Schema (`draft/2020-12`)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "BatchMerchantClassificationResponse",
  "type": "object",
  "additionalProperties": false,
  "required": ["classifications"],
  "properties": {
    "classifications": {
      "type": "array",
      "minItems": 1,
      "maxItems": 150,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": [
          "cluster_id",
          "clean_merchant_name",
          "category",
          "confidence",
          "suggested_rule_pattern",
          "is_recurring_likely",
          "needs_review"
        ],
        "properties": {
          "cluster_id": { "type": "string", "pattern": "^cl_[0-9]{2,4}$" },
          "clean_merchant_name": { "type": "string", "minLength": 1, "maxLength": 80 },
          "category": { "type": "string", "minLength": 1, "maxLength": 120 },
          "confidence": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
          "suggested_rule_pattern": { "type": "string", "minLength": 2, "maxLength": 120 },
          "is_recurring_likely": { "type": "boolean" },
          "needs_review": { "type": "boolean" }
        }
      }
    }
  }
}
```

**Post-Parse Guard:** Before writing any cluster row, the core verifies: (1) every returned `cluster_id` is unique and exists in the request; (2) `category` matches an active leaf in `allowed_categories`; (3) `suggested_rule_pattern` passes linear-time ReDoS safety validation. Any cluster failing validation downgrades safely to `needs_review = true`, `predicted_category_id = ⊥`, `disposition = 'pending'`.

---

## 6. Domain Events, Error Envelope & Idempotency Contracts

### 6.1 Internal Domain Events

Emitted strictly *after* the originating relational transaction commits:

| Event | Trigger | Subscribers / Side Effects |
| :--- | :--- | :--- |
| `ImportBatchCommitted` | `POST /imports/{id}/commit` | Bump `users.ledger_version`, invalidate analytics caches, delete staged payload key, optionally schedule ML retrain if ground-truth count crossed threshold |
| `ImportBatchRolledBack` | `POST /imports/{id}/rollback` | Bump `users.ledger_version`, recompute affected category rollovers, delete staged payload key |
| `LedgerMutated` | Transaction edit, split, transfer pair/unpair, bulk action, sync run | Bump `users.ledger_version`, recompute forward carryovers for touched `(month_key, category_id)` only, emit `pace_warning` / `bill_price_creep` alerts on threshold crossing |
| `AiCallRunRecorded` | Any `ai_call_runs` insert/update | Refresh `u:{user_id}:ai_pill:{YYYY-MM}` immediately; emit `ai_cap_near` alert at `>= 80%` monthly cap |
| `SessionVersionBumped` | Password change, logout-all, account erasure | Immediately invalidates all prior sessions on next auth verification regardless of cache staleness |

### 6.2 Canonical Error Envelope & Status Mapping

All API errors return one uniform JSON envelope (raw stack traces, SQL errors, bearer tokens, and PII are NEVER serialized):

```json
{
  "error": {
    "code": "AI_MONTHLY_CAP_EXCEEDED",
    "message": "This batch requires 1 AI call, but 0 remain under your monthly cap.",
    "details": { "planned_calls": 1, "remaining_cap": 0 }
  }
}
```

| HTTP Status | Canonical Error Codes | Retry / Recovery Semantics |
| :--- | :--- | :--- |
| `400` | `VALIDATION_ERROR`, `UNSAFE_REGEX_PATTERN`, `INVALID_DATE`, `INVALID_CURRENCY_SCALE` | Fix request payload; never retry blindly |
| `401` | `UNAUTHENTICATED`, `SESSION_EXPIRED`, `SESSION_REVOKED` | Redirect to sign-in; clear invalid cookie |
| `403` | `CSRF_FAILED`, `ZERO_AI_MODE_ACTIVE`, `REGISTRATION_DISABLED`, `BLOB_PATH_FORBIDDEN`, `SSRF_HOST_BLOCKED` | Enforce policy; user must adjust setting or re-authenticate |
| `404` | `NOT_FOUND` | Returned identically for missing and cross-tenant resources |
| `409` | `DUPLICATE_FILE_HASH`, `IDEMPOTENCY_CONFLICT`, `PREFLIGHT_HASH_MISMATCH`, `AI_MONTHLY_CAP_EXCEEDED`, `ROLLOVER_PARENT_FORBIDDEN` | Refresh preflight/state or confirm explicit action |
| `422` | `CHECKSUM_MISMATCH`, `UNMAPPED_COLUMNS`, `INVALID_SPLIT_SUM`, `INVALID_TRANSFER_PAIR`, `LEAF_CATEGORY_REQUIRED` | Surface exact discrepancy (e.g., `discrepancy_minor`) for user correction |
| `429` | `RATE_LIMITED` | Respect `Retry-After` seconds |
| `502` / `503` | `AI_UPSTREAM_ERROR`, `AI_TIMEOUT`, `SYNC_UPSTREAM_ERROR`, `SYNC_UNAVAILABLE` | Rows remain safely `unclassified` in Quick Review; retry manually or inspect ledger |
