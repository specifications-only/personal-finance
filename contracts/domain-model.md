---
id: contracts.domain-model
domain: contracts
depends_on: []
produces: [scalar-units, canonical-entities, blob-and-cache-namespaces, core-data-invariants]
---

# Domain Model & Canonical Schemas

Defines the portable scalar types, exact minor-unit monetary representations, canonical enumerations, multi-tenant (`user_id`-scoped) relational entities, canonical blob/cache key namespaces, and core data invariants shared across every domain in the workbench. All schemas are strictly language-, database-, host-, and LLM-vendor-agnostic; concrete deployment bindings live in [QUERIES.md](../QUERIES.md) and [operations/auth-security-and-jobs.md](../operations/auth-security-and-jobs.md).

---

## 1. Portable Scalar Types & Exact Units

Persistent fields NEVER store floating-point monetary amounts, raw bank login passwords, or uncalibrated float confidence scores.

| Abstract Type | Exact Representation & Unit | Constraints & Conversion Rules |
| :--- | :--- | :--- |
| `UUID` | 128-bit UUIDv7 (time-ordered, canonical 36-char lowercase hyphenated or opaque prefixed token) | Monotonically sortable by creation time; built-in institution profiles and starter categories may use deterministic SHA-256-derived IDs |
| `Int64MinorUnits` | Signed 64-bit integer currency minor units | Interchange safety bound: `\|v\| <= 2^51 - 1` (`2,251,799,813,685,247`) so JSON/53-bit-float presentation layers never lose precision. Outflows/charges `< 0`; inflows/deposits/refunds `> 0` |
| `Iso4217Currency` | 3-letter uppercase ISO-4217 code (`"USD"`, `"EUR"`, `"JPY"`, `"BHD"`) paired with `currency_scale: Int8 ∈ {0, 2, 3}` | Display value = `amount_minor / 10^currency_scale`. Scale `2` (USD): `$12.34 = 1234`; scale `0` (JPY): `¥1500 = 1500`; scale `3` (BHD): `1.250 = 1250` |
| `IsoDate` | Civil calendar date `YYYY-MM-DD` (no timezone offset) | Strictly validated against Gregorian leap-year rules (rejects `2026-02-30`). Governs `posted_date`, `transacted_date`, due dates, and paydays |
| `IsoMonth` | Calendar month key `YYYY-MM` | Governs monthly budget envelopes and monthly AI call cap windows |
| `UtcTimestampMs` | Signed 64-bit integer Unix epoch milliseconds (`>= 0`) | Internal authoritative event/audit clock; serialized as `Iso8601Utc` (`YYYY-MM-DDTHH:MM:SS.sssZ`) on external JSON wire envelopes |
| `Bps` | Unsigned integer basis points in `[0, 10000]` | Fixed-point ratio `value / 10000` (`0` = `0.00%`, `8500` = `85.00%`, `10000` = `100.00%`) for classification confidence, utilization, and pacing metrics |
| `Sha256Hex` | 64 lowercase hexadecimal ASCII characters | 256-bit SHA-256 digest for session token hashes, file hashes, dedup fingerprints, and preflight hashes |
| `IanaTimezone` | Valid IANA timezone identifier (e.g., `"America/Los_Angeles"`, `"UTC"`) | Governs `today` civil date and budget-month boundary per user |
| `Utf8Text` | Unicode NFC-normalized UTF-8 string | NUL (`U+0000`) forbidden; bounded per field; control chars stripped from display labels |
| `Bool` / `Int32` / `Int64` / `JsonDocument` | Standard fixed-width primitives & structured JSON | `Option<T>` denotes nullable/absent (`⊥`) |

### System-Wide Constant Bounds

| Constant | Value | Rationale |
| :--- | ---: | :--- |
| `MAX_SAFE_MINOR_UNITS` | `2_251_799_813_685_247` (`2^51 - 1`) | Prevents IEEE-754 float53 display rounding loss |
| `MAX_RAW_ARCHIVE_BYTES` | `4_194_304` (4 MiB) | Caps raw statement archival per upload |
| `STAGED_PAYLOAD_TTL_SEC` | `86_400` (24 h) | Bounded retention for uncommitted staged import payloads |
| `AI_AUDIT_TTL_SEC` | `2_592_000` (30 d) | Default retention for PII-redacted AI batch audit records |
| `SESSION_TTL_SEC` | `604_800` (7 d) | Default opaque session cookie lifetime |
| `FUZZY_DEDUP_WINDOW_DAYS` | `3` | Pass-C fuzzy duplicate overlap window (`±3` days) |
| `TRANSFER_PAIR_WINDOW_DAYS` | `4` | Automatic intra-bank and cross-bank transfer pairing window (`±4` days) |
| `SYNC_MAX_LOOKBACK_DAYS` | `89` | Maximum read-only bridge lookback window (`1..89` days; `30` incremental) |
| `ML_MIN_TRAINING_ROWS` | `50` | Minimum ground-truth rows before activating per-user TWCNB |
| `ML_LOGREG_THRESHOLD_ROWS` | `200` | Graduation threshold from TWCNB to Calibrated Multinomial LogReg |
| `ML_MAX_FEATURES` | `1_536` | Upper vocabulary bound keeping compact model JSON `<= 512 KiB` |
| `ML_AUTO_APPLY_BPS` | `8_500` (`0.85`) | Auto-apply threshold (`local_ml`); `6000..8499` routes to Quick Review hints |
| `AI_CLUSTERS_PER_CALL_RANGE` | `[50, 150]` (default `100`) | Large canonical batch packing bounds per single LLM request |
| `AI_MAX_BISECT_DEPTH` | `2` | Caps retry bisection on malformed responses (max `7` attempts/chunk; never per-row) |
| `RULE_REGEX_MAX_CHARS` | `200` (input `<= 500`, `<= 6` quantifiers) | Structural ReDoS immunity bound |

---

## 2. Canonical Enumerations

| Enum | Allowed Values | Semantics |
| :--- | :--- | :--- |
| `AccountKind` | `checking`, `savings`, `credit_card`, `cash`, `off_budget_tracking` | Governs liquidity inclusion (`checking`/`savings`/`cash`), debt/billing cycle (`credit_card`), and off-budget net-worth tracking |
| `ImportFileFormat` | `pdf`, `csv`, `qfx`, `ofx` | Sniffed statement container format |
| `ChecksumStatus` | `verified`, `mismatch`, `n_a` | Server-side Statement Checksum Gate verdict |
| `ImportBatchStatus` | `staged`, `committed`, `rolled_back`, `failed` | Auditable import lifecycle |
| `CategoryKind` | `income`, `expense`, `transfer` | Budget polarity and inclusion class |
| `RolloverMode` | `reset`, `surplus_only`, `full_carry` | Leaf-category monthly carryover rule |
| `ClassificationSource` | `unclassified`, `user`, `rule`, `merchant_memory`, `static_dict`, `local_ml`, `ai_confirmed`, `ai_unverified`, `transfer_linker` | Per-transaction provenance powering badges and `skip_self_labels` training filter |
| `RuleStage` | `pre`, `classify`, `post` | Ordered deterministic rule pipeline phase |
| `RuleOrigin` | `user`, `learned`, `ai_promoted` | Distinguishes manual rules, 3-of-5 habit promotions, and confirmed AI cluster promotions |
| `RuleMatchMode` | `all`, `any` | Strict AND vs. OR condition evaluation |
| `PayCadence` | `weekly`, `biweekly`, `semimonthly`, `monthly` | Paycheck schedule frequency |
| `BillCadence` | `weekly`, `biweekly`, `monthly`, `quarterly`, `semiannual`, `annual` | Recurring obligation cadence |
| `BillStatus` | `active`, `paused`, `dismissed`, `canceled` | Recurring bill lifecycle |
| `GoalStatus` | `active`, `funded`, `completed`, `archived` | Sinking-fund goal lifecycle |
| `AiCallRunStatus` | `dry_run`, `running`, `succeeded`, `partial`, `failed`, `cap_blocked`, `zero_ai_blocked` | Unified AI batch execution and pre-flight governance status |
| `AiClusterDisposition` | `pending`, `confirmed`, `overridden`, `rejected` | User review state on each LLM-classified merchant cluster |
| `SyncConnectionStatus` | `active`, `error`, `disconnected` | Optional read-only bank sync connection state |
| `SyncRunStatus` | `running`, `succeeded`, `partial`, `failed` | Per-run read-only sync audit state |
| `JobStatus` | `queued`, `running`, `succeeded`, `failed` | Background maintenance & export job state |

---

## 3. Canonical Multi-Tenant Relational Entities

Every tenant-owned table MUST carry `user_id NOT NULL FK -> users(id)` and enforce foreign-key integrity at the storage engine level. All queries MUST predicate on `user_id = :authenticated_user_id`.

### 3.1 Identity & Session Entities

#### `users`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK; immutable internal tenant identifier (never mutated on email/provider change) |
| `email` | `Utf8Text` | `NOT NULL`; `UNIQUE(lower(email))` |
| `username` | `Option<Utf8Text>` | Nullable; `UNIQUE(lower(username)) WHERE username IS NOT NULL` (for password auth mode) |
| `password_hash` | `Option<Utf8Text>` | Nullable encoded KDF string (e.g., `pbkdf2_sha256$100000$<salt>$<hash>` or `argon2id$...`); never plaintext |
| `display_name` | `Utf8Text` | User profile name (`<= 120` chars) |
| `avatar_url` | `Option<Utf8Text>` | Optional HTTPS profile avatar URI |
| `timezone` | `IanaTimezone` | Default `'UTC'`; controls civil-date rollups and paydays |
| `default_currency` | `Iso4217Currency` | Default `'USD'` (`scale = 2`) |
| `session_version` | `Int64` | Default `1` (`>= 1`); incremented atomically to revoke all other/all sessions immediately |
| `ledger_version` | `Int64` | Default `1`; monotonically incremented on ledger/budget mutations to invalidate analytics caches |
| `status` | `Enum<active \| erasing>` | Default `'active'`; set `'erasing'` atomically at start of cascading account deletion |
| `raw_retention_days` | `Int32` | Default `90` (`0` = purge after commit, `30`, `90`, `365`, `-1` = keep indefinitely) |
| `onboarding_completed_at_ms` | `Option<UtcTimestampMs>` | Nullable; `⊥` routes authenticated users to `/onboarding` |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | `updated_at_ms >= created_at_ms` |

#### `auth_identities`
Decouples internal tenant identity from any single authentication provider (OIDC/OAuth2, local password, passkey, or local single-user mode).

| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` (CASCADE on erasure) |
| `provider_id` | `Utf8Text` | `NOT NULL` (e.g., `'oidc_primary'`, `'oidc_custom'`, `'local_password'`, `'passkey'`, `'local_single_user'`) |
| `external_subject` | `Utf8Text` | `NOT NULL`; immutable provider subject (`sub` or local identity ID); `UNIQUE(provider_id, external_subject)` |
| `email_verified` | `Bool` | Default `false`; required `true` before auto-linking an existing email account |
| `created_at_ms` / `last_login_at_ms` | `UtcTimestampMs` | Audit timestamps |

#### `sessions`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `token_hash` | `Sha256Hex` | `NOT NULL UNIQUE`; SHA-256 of 256-bit opaque cookie token (raw token never persisted) |
| `session_version` | `Int64` | Must equal `users.session_version` on every authenticated request |
| `auth_method` | `Utf8Text` | Originating `provider_id` |
| `expires_at_ms` | `UtcTimestampMs` | `expires_at_ms > created_at_ms` |
| `revoked_at_ms` | `Option<UtcTimestampMs>` | Irreversible once set; authoritative revocation barrier |
| `created_at_ms` / `last_seen_at_ms` | `UtcTimestampMs` | Audit timestamps |

---

### 3.2 Institutions, Accounts & Optional Read-Only Bank Sync

#### `institutions`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK (deterministic for built-in profiles) |
| `user_id` | `Option<UUID>` | `NULL` iff `is_builtin = true`; `FK -> users(id)` for Custom CSV Wizard profiles |
| `slug` | `Utf8Text` | `UNIQUE(COALESCE(user_id, '__builtin__'), slug)` (e.g., `'bank_of_america'`, `'chase'`, `'amex'`) |
| `display_name` | `Utf8Text` | Human-readable bank label |
| `is_builtin` | `Bool` | `true` iff `user_id IS NULL`; built-ins cover BofA (first-class) + 8 major US banks |
| `parser_config_json` | `JsonDocument` | Declarative Institution Format Profile conforming to [ports-and-events.md](ports-and-events.md) §4 |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | Metadata timestamps |

#### `accounts`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `institution_id` | `UUID` | `NOT NULL FK -> institutions(id)` |
| `name` | `Utf8Text` | Non-empty display label (`<= 120` chars) |
| `kind` | `AccountKind` | `checking | savings | credit_card | cash | off_budget_tracking` |
| `is_on_budget` | `Bool` | `true` for budget accounts; `false` iff `kind = off_budget_tracking` |
| `currency_code` / `currency_scale` | `Iso4217Currency` / `Int8` | Default `'USD'` / `2` |
| `last4_label` | `Option<Utf8Text>` | Optional 4-digit suffix (full account/card numbers NEVER stored) |
| `is_archived` | `Bool` | Default `false`; archived accounts stay legible in historical reports |
| `statement_closing_day` / `payment_due_day` | `Option<Int32>` | Nullable `1..31` credit-card cycle anchors (clamped per month) |
| `credit_limit_minor` | `Option<Int64MinorUnits>` | Nullable `>= 0` for credit utilization calculation |
| `opening_balance_minor` / `opening_balance_date` | `Int64MinorUnits` / `IsoDate` | Signed balance anchor (negative for opening card debt); synced accounts calibrate at `'1970-01-01'` |
| `external_provider_id` / `external_account_id` | `Option<Utf8Text>` | Optional read-only bridge mapping; `UNIQUE(user_id, external_provider_id, external_account_id)` when non-`⊥` |
| `external_org_name` / `external_balance_date` | `Option<Utf8Text>` / `Option<IsoDate>` | Last synced institution display name and reported balance date |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | Audit timestamps |

#### `simplefin_connections` *(Optional Read-Only Sync Protocol)*
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL UNIQUE FK -> users(id)` (at most one active bridge per user, or keyed per connection) |
| `provider_id` | `Utf8Text` | Default `'simplefin'` |
| `access_url_encrypted` | `Utf8Text` | AEAD ciphertext `v1$<12B-iv-b64url>$<ct-b64url>` (AES-256-GCM); plaintext NEVER persisted |
| `provider_host` | `Utf8Text` | Verified SSRF-allowlisted hostname (e.g., `beta-bridge.simplefin.org`) |
| `status` | `SyncConnectionStatus` | `active | error | disconnected` |
| `include_pending` | `Bool` | Default `false` (unsettled pending bank rows skipped unless opted in) |
| `last_synced_at_ms` | `Option<UtcTimestampMs>` | Last completed sync timestamp |
| `last_sync_error` | `Option<Utf8Text>` | Redacted diagnostic message (zero tokens/URLs) |
| `last_sync_summary_json` | `Option<JsonDocument>` | Compact summary counters from latest run |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | Audit timestamps |

#### `simplefin_sync_runs`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `connection_id` | `UUID` | `NOT NULL FK -> simplefin_connections(id)` |
| `trigger_source` | `Enum<manual \| scheduled>` | Invocation origin |
| `status` | `SyncRunStatus` | `running | succeeded | partial | failed` |
| `lookback_days` | `Int32` | Clamped `[1, 89]` (`89` initial, `30` incremental) |
| `accounts_synced` / `accounts_created` | `Int32` | Account processing counters (`>= 0`) |
| `tx_fetched` / `tx_inserted` / `tx_duplicates` | `Int32` | Transaction ingestion counters (`>= 0`) |
| `transfers_paired` / `non_ai_classified` / `unknown_remaining` | `Int32` | Zero-AI classification counters (`0` AI calls ever fired during sync) |
| `errors_json` | `Option<JsonDocument>` | Normalized v1 `errors[]` / v2 `errlist[]` warnings |
| `started_at_ms` / `completed_at_ms` | `UtcTimestampMs` / `Option<UtcTimestampMs>` | `completed_at_ms != ⊥ <=> status != running` |

---

### 3.3 Ingestion & Core Ledger Entities

#### `import_batches`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `account_id` | `UUID` | `NOT NULL FK -> accounts(id)` |
| `institution_profile_id` | `Option<Utf8Text>` | Matched built-in or custom profile ID |
| `file_name` / `file_sha256` | `Utf8Text` / `Sha256Hex` | Original filename (sanitized) and content digest for exact-file duplicate warnings |
| `raw_blob_key` | `Option<Utf8Text>` | Optional `BlobStorePort` key (`users/{user_id}/imports/{batch_id}/raw.{ext}`); `⊥` if parse-only or `BlobStorePort` absent |
| `staged_payload_key` | `Option<Utf8Text>` | Canonical staging pointer (`users/{user_id}/imports/{batch_id}/staged.json` or fallback cache key `u:{user_id}:staged:{batch_id}`); cleared on commit/rollback/expiry |
| `file_format` | `ImportFileFormat` | `pdf | csv | qfx | ofx` |
| `checksum_status` | `ChecksumStatus` | `verified | mismatch | n_a` |
| `checksum_discrepancy_minor` | `Option<Int64MinorUnits>` | `0` when `verified`; non-zero when `mismatch` (blocks commit) |
| `status` | `ImportBatchStatus` | `staged | committed | rolled_back | failed` |
| `opening_minor` / `ending_minor` | `Option<Int64MinorUnits>` | Statement balance anchors when present |
| `preflight_hash` | `Option<Sha256Hex>` | Tamper-evident hash binding exact redacted cluster set & planned call count |
| `raw_row_count` / `inserted_count` / `duplicate_count` | `Int32` | Exact row accounting (`>= 0`) |
| `non_ai_count` / `quick_review_count` / `ai_count` | `Int32` | Per-batch resolution counters |
| `created_at_ms` / `committed_at_ms` / `rolled_back_at_ms` | `UtcTimestampMs` / `Option<UtcTimestampMs>` | Lifecycle timestamps |

#### `categories`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK (deterministic SHA-256 IDs for the 11-parent / 44-leaf starter taxonomy) |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `parent_id` | `Option<UUID>` | Self-FK; strict **max depth 2** (parent group has `parent_id = ⊥`; leaf has `parent_id != ⊥` whose parent has `parent_id = ⊥`). Transactions, splits, and budgets reference **leaf categories only** |
| `name` | `Utf8Text` | Non-empty (`<= 80` chars); unique `(user_id, COALESCE(parent_id, '__root__'), lower(name))` |
| `kind` | `CategoryKind` | `income | expense | transfer` |
| `default_rollover_mode` | `RolloverMode` | `reset | surplus_only | full_carry` |
| `icon_token` / `color_token` | `Option<Utf8Text>` | Theme-agnostic semantic presentation tokens |
| `sort_order` / `is_archived` | `Int32` / `Bool` | Display order; archived categories remain readable on historical rows but excluded from ML/AI targets |
| `created_at_ms` | `UtcTimestampMs` | Creation timestamp |

#### `merchants`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `merchant_key` | `Utf8Text` | `NOT NULL`; `UNIQUE(user_id, merchant_key)` canonical normalized lowercase ASCII key |
| `display_name` | `Utf8Text` | Clean Title-Case merchant label |
| `default_category_id` | `Option<UUID>` | Leaf `FK -> categories(id)`; zero-AI merchant memory target |
| `merged_into_id` | `Option<UUID>` | Acyclic self-FK -> `merchants(id)` resolving duplicate merchant aliases |
| `is_omnibus_or_p2p` | `Bool` | `true` for ambiguous multi-category/P2P rails (`amazon`, `target`, `costco`, `walmart`, `sams club`, `zelle`, `venmo`, `paypal`, `cash app`, `apple cash`, `atm`, etc.) |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | Audit timestamps |

#### `transactions`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `account_id` | `UUID` | `NOT NULL FK -> accounts(id)` |
| `import_batch_id` / `sync_run_id` | `Option<UUID>` | Provenance FKs -> `import_batches(id)` / `simplefin_sync_runs(id)` (both `⊥` for manual entries) |
| `source_fitid` | `Option<Utf8Text>` | Bank-native FITID / Reference / SimpleFIN transaction ID (retained across soft-delete for Pass-A dedup) |
| `import_hash` | `Option<Sha256Hex>` | `SHA-256(user_id \| account_id \| posted_date \| amount_minor \| merchant_key \| occurrence_seq)` (retained across soft-delete for Pass-B dedup) |
| `amount_minor` | `Int64MinorUnits` | `NOT NULL CHECK(amount_minor != 0)` (outflows `< 0`, inflows `> 0`) |
| `currency_code` | `Iso4217Currency` | Must match `accounts.currency_code` |
| `posted_date` / `transacted_date` | `IsoDate` / `Option<IsoDate>` | `posted_date` governs budgets & balances; `transacted_date` preserves swipe/purchase date |
| `raw_description` | `Utf8Text` | **Write-once immutable** original bank descriptor (never mutated post-ingestion) |
| `merchant_key` / `merchant_id` | `Utf8Text` / `Option<UUID>` | Canonical normalized key and FK -> `merchants(id)` |
| `category_id` | `Option<UUID>` | Leaf `FK -> categories(id)`; MUST be `⊥` whenever `is_split_parent = true` OR `transfer_pair_id != ⊥` |
| `transfer_pair_id` | `Option<UUID>` | Symmetric self-FK -> `transactions(id)` (same `user_id`, distinct `account_id`, exact opposite `amount_minor`) |
| `is_split_parent` | `Bool` | Default `false`; `true` iff `>= 2` rows exist in `transaction_splits` summing to `amount_minor` |
| `reconciled` / `user_locked` / `excluded_from_budget` | `Bool` | `reconciled = true` or `user_locked = true` shields row from all automated re-classification or import overwrite |
| `classification_source` | `ClassificationSource` | Exact provenance enum driving badges and ML `skip_self_labels` filter |
| `classification_confidence_bps` | `Bps` | `10000` for `user`/`rule`/`transfer_linker`; `0` for `unclassified` |
| `second_category_id` / `second_confidence_bps` | `Option<UUID>` / `Option<Bps>` | Runner-up ML/AI hint (or top hint on `0.60–0.84` Quick Review rows where `category_id = ⊥`) |
| `rule_id` / `ai_call_cluster_id` | `Option<UUID>` | Provenance FKs -> `rules(id)` / `ai_call_clusters(id)` |
| `tags_json` / `notes` | `Option<JsonDocument>` / `Option<Utf8Text>` | User tags list (`<= 10` tags) and freeform memo |
| `deleted_at_ms` | `Option<UtcTimestampMs>` | Soft-delete tombstone; preserves `source_fitid`, `import_hash`, `category_id`, and `tags_json` for lossless undo and non-resurrecting re-imports |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | Audit timestamps |

#### `transaction_splits`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `parent_transaction_id` | `UUID` | `NOT NULL FK -> transactions(id)` (CASCADE on physical delete) |
| `category_id` | `UUID` | `NOT NULL` leaf `FK -> categories(id)` |
| `goal_id` | `Option<UUID>` | Optional `FK -> goals(id)` earmark attribution |
| `amount_minor` | `Int64MinorUnits` | `CHECK(amount_minor != 0)`; `SUM(amount_minor) == parent.amount_minor` |
| `memo` | `Option<Utf8Text>` | Optional line-item note (`<= 250` chars) |

#### `rejected_transfer_pairs`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `user_id`, `tx_a_id`, `tx_b_id` | `UUID`, `UUID`, `UUID` | Composite PK `(user_id, tx_a_id, tx_b_id)` with `CHECK(tx_a_id < tx_b_id)` permanently suppressing re-pairing of unlinked candidates |
| `created_at_ms` | `UtcTimestampMs` | Rejection timestamp |

---

### 3.4 Automation, Budgeting, Paychecks, Bills & Goals

#### `rules`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `name` | `Utf8Text` | Human-readable rule label (`<= 120` chars) |
| `stage` | `RuleStage` | `pre | classify | post` |
| `priority` | `Int32` | Ascending execution order within `stage` |
| `match_mode` | `RuleMatchMode` | `all` (AND) or `any` (OR) |
| `conditions_json` / `actions_json` | `JsonDocument` | Linear-time match AST (ReDoS-checked regexes only) and deterministic mutation actions |
| `stop_processing` | `Bool` | Halts remaining rules in current stage when matched |
| `origin` | `RuleOrigin` | `user | learned | ai_promoted` |
| `is_enabled` / `hit_count` / `last_matched_at_ms` | `Bool` / `Int64` / `Option<UtcTimestampMs>` | Execution telemetry |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | Audit timestamps |

#### `budgets` & `budget_move_logs`
| Table / Columns | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| **`budgets`:** `id`, `user_id`, `month_key`, `category_id` | `UUID`, `UUID`, `IsoMonth`, `UUID` | PK; `UNIQUE(user_id, month_key, category_id)`; `category_id` MUST be a **leaf** category (parent categories forbidden) |
| `target_minor`, `rollover_mode`, `carry_in_minor`, `carry_out_minor` | `Int64MinorUnits`, `RolloverMode`, `Int64MinorUnits`, `Int64MinorUnits` | `target_minor >= 0`; `carry_in_minor` & `carry_out_minor` materialized per leaf mode (`reset`/`surplus_only`/`full_carry`) |
| `notes`, `updated_at_ms` | `Option<Utf8Text>`, `UtcTimestampMs` | Optional planning memo and update timestamp |
| **`budget_move_logs`:** `id`, `user_id`, `month_key`, `from_category_id`, `to_category_id`, `amount_minor`, `memo`, `created_at_ms` | `UUID`, ..., `Int64MinorUnits` (`> 0`), `Option<Utf8Text>`, `UtcTimestampMs` | Immutable audit log of atomic inter-category budget reassignments (`from_category_id != to_category_id`) |

#### `pay_schedules`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id`, `user_id`, `account_id`, `name` | `UUID`, `UUID`, `UUID`, `Utf8Text` | PK; tenant & deposit account FKs; label |
| `cadence`, `anchor_date`, `second_payday` | `PayCadence`, `IsoDate`, `Option<Int32>` | `second_payday ∈ [1..31]` required iff `cadence = semimonthly` |
| `roll_weekends_to_friday` | `Bool` | Default `true`; shifts Sat/Sun occurrences to Friday without mutating `anchor_date` |
| `estimated_net_minor`, `is_active` | `Int64MinorUnits` (`> 0`), `Bool` | Expected net deposit powering `Paycheck Bridge` window capacity |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | Audit timestamps |

#### `recurring_bills`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id`, `user_id`, `account_id`, `category_id`, `merchant_key`, `name` | `UUID`, `UUID`, `Option<UUID>`, `Option<UUID>`, `Utf8Text`, `Utf8Text` | Tenant, payment account, leaf category, and normalized merchant matcher |
| `anchor_day`, `cadence` | `Int32` (`1..31`), `BillCadence` | Drift-free day clamped to `min(anchor_day, days_in_month(Y, M))` |
| `expected_minor`, `min_minor`, `max_minor` | `Int64MinorUnits` | `expected_minor > 0`; `0 < min_minor <= expected_minor <= max_minor` for price-creep alerts |
| `is_cc_autopay_transfer` | `Bool` | `true` iff bill pays an on-budget `credit_card` (excluded from `Upcoming_Cash_Bills` in `Free-to-Use` to prevent double counting) |
| `next_due_date`, `last_paid_date`, `already_reserved_minor`, `status` | `IsoDate`, `Option<IsoDate>`, `Int64MinorUnits` (`>= 0`), `BillStatus` | Self-resetting cycle tracking and Paycheck Bridge reservation state |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | Audit timestamps |

#### `goals`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id`, `user_id`, `account_id`, `name`, `status` | `UUID`, `UUID`, `UUID`, `Utf8Text`, `GoalStatus` | Linked to a liquid backing account (`checking`/`savings`/`cash`) |
| `target_minor`, `reserved_minor`, `used_minor` | `Int64MinorUnits` | `target_minor > 0`, `reserved_minor >= 0`, `used_minor >= 0` (dual-layer `reserved + used` progress) |
| `target_date`, `paycheck_contribution_minor` | `Option<IsoDate>`, `Int64MinorUnits` (`>= 0`) | Optional deadline and per-paycheck sinking slice |
| `created_at_ms` / `updated_at_ms` | `UtcTimestampMs` | Audit timestamps |

---

### 3.5 AI Governance & Call Audit Entities

#### `ai_settings`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `user_id` | `UUID` | PK & 1:1 `FK -> users(id)` |
| `zero_ai_mode` | `Bool` | Hard kill switch enforced in API & background jobs; forced `true` whenever no `BatchLlmPort` provider is configured |
| `monthly_call_cap` | `Option<Int32>` | Nullable (`>= 0`; `⊥` = uncapped); checked against MTD `SUM(ai_call_runs.calls_made)` |
| `max_clusters_per_call` | `Int32` | Clamped `[50, 150]`, default `100` |
| `min_batch_size` | `Int32` | Default `15` (below threshold UI highlights "Defer to Batch Queue") |
| `min_auto_apply_confidence_bps` | `Bps` | Default `8500` (`0.85`) |
| `auto_promote_confirmed_rules` | `Bool` | Default `true` |
| `provider_id` / `model_id` | `Option<Utf8Text>` | Configured abstract adapter & model IDs populated from deployment config / [QUERIES.md](../QUERIES.md) |
| `updated_at_ms` | `UtcTimestampMs` | Last update timestamp |

#### `ai_call_runs`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id` | `UUID` | PK |
| `user_id` | `UUID` | `NOT NULL FK -> users(id)` |
| `import_batch_id` | `Option<UUID>` | Nullable `FK -> import_batches(id)` (`⊥` for cross-import deferred batches) |
| `provider_id` / `model_id` | `Utf8Text` | Exact `BatchLlmPort` provider and model invoked (or configured at pre-flight) |
| `status` | `AiCallRunStatus` | Unified enum: **`dry_run | running | succeeded | partial | failed | cap_blocked | zero_ai_blocked`** |
| `preflight_hash` | `Sha256Hex` | SHA-256 over canonical redacted cluster payload + planned call count |
| `input_tx_count` / `unique_clusters` / `calls_made` / `rules_promoted` | `Int32` | Exact audit counters (`calls_made = 0` for `dry_run`, `cap_blocked`, `zero_ai_blocked`) |
| `prompt_tokens` / `output_tokens` / `latency_ms` | `Int32` / `Int32` / `Int64` | Provider usage telemetry (`>= 0`) |
| `redacted_audit_key` | `Option<Utf8Text>` | Canonical key (`users/{user_id}/ai-audits/{run_id}.json` or fallback `u:{user_id}:ai_audit:{run_id}`) holding exact PII-scrubbed request/response |
| `error_code` / `error_message` | `Option<Utf8Text>` | Redacted diagnostic error when `status ∈ {partial, failed, cap_blocked, zero_ai_blocked}` |
| `created_at_ms` / `completed_at_ms` | `UtcTimestampMs` / `Option<UtcTimestampMs>` | `completed_at_ms != ⊥ <=> status != running` |

#### `ai_call_clusters`
| Column | Type | Constraints & Semantics |
| :--- | :--- | :--- |
| `id`, `user_id`, `run_id` | `UUID` | PK, tenant FK, and `FK -> ai_call_runs(id)` |
| `merchant_key`, `direction` | `Utf8Text`, `Enum<debit \| credit>` | Canonical cluster key split by sign direction |
| `scrubbed_samples_json` | `JsonDocument` | `1..2` PII-scrubbed samples (`<= 160` chars each), byte-identical to outbound payload |
| `tx_count`, `median_amount_minor` | `Int32`, `Int64MinorUnits` | Member count (`>= 1`) and signed median amount |
| `predicted_category_id`, `clean_merchant_name`, `confidence_bps` | `Option<UUID>`, `Option<Utf8Text>`, `Bps` | Validated active leaf category FK, clean label, calibrated score |
| `suggested_rule_pattern`, `is_recurring_likely`, `needs_review` | `Option<Utf8Text>`, `Bool`, `Bool` | ReDoS-validated rule pattern, advisory recurrence flag, validation/review flag |
| `disposition`, `created_rule_id` | `AiClusterDisposition`, `Option<UUID>` | `pending | confirmed | overridden | rejected`; promoted `FK -> rules(id)` |
| `created_at_ms` / `resolved_at_ms` | `UtcTimestampMs` / `Option<UtcTimestampMs>` | Audit timestamps |

---

### 3.6 Operational Support Entities

| Table | Key Columns & Constraints | Purpose |
| :--- | :--- | :--- |
| `background_jobs` | `id`, `user_id`, `job_type` (`parse_import \| ai_batch \| ml_retrain \| recurrence_scan \| simplefin_sync \| export_archive \| account_erasure`), `status` (`JobStatus`), `progress_bps`, `result_ref`, `error_code`, `created_at_ms`, `completed_at_ms` | Uniform status polling (`GET /api/v1/jobs`) and startup reconciliation of orphaned `running` jobs |
| `user_alerts` | `id`, `user_id`, `alert_kind` (`pace_warning \| bill_price_creep \| bill_overdue \| checksum_mismatch \| ai_cap_near \| earmark_deficit \| sync_error`), `severity`, `entity_ref`, `payload_json`, `dismissed_at_ms`, `created_at_ms` | Actionable non-intrusive inbox & dashboard notifications |
| `idempotency_keys` | PK `(user_id, method, path, key_hash)`, `request_sha256`, `response_status`, `response_body_json`, `expires_at_ms` | Guarantees safe retries on `POST` commits, AI runs, transfers, bulk mutations, and exports (returns `409 IDEMPOTENCY_CONFLICT` if body differs) |

---

## 4. Conceptual Entity-Relationship Diagram

```mermaid
erDiagram
  users ||--o{ auth_identities : "authenticates_via"
  users ||--o{ sessions : "holds"
  users ||--o{ institutions : "customizes"
  users ||--o{ accounts : "owns"
  users ||--o| simplefin_connections : "links_readonly"
  simplefin_connections ||--o{ simplefin_sync_runs : "executes"
  users ||--o{ import_batches : "uploads"
  users ||--o{ categories : "defines"
  users ||--o{ merchants : "remembers"
  users ||--o{ transactions : "records"
  users ||--o{ rules : "automates"
  users ||--o{ budgets : "plans"
  users ||--o{ budget_move_logs : "rebalances"
  users ||--o{ pay_schedules : "earns_on"
  users ||--o{ recurring_bills : "tracks"
  users ||--o{ goals : "earmarks"
  users ||--|| ai_settings : "governs"
  users ||--o{ ai_call_runs : "audits"

  institutions ||--o{ accounts : "hosts"
  accounts ||--o{ import_batches : "ingests"
  accounts ||--o{ transactions : "posts"
  accounts ||--o{ pay_schedules : "receives"
  accounts ||--o{ recurring_bills : "pays"
  accounts ||--o{ goals : "backs"

  import_batches ||--o{ transactions : "creates"
  import_batches ||--o{ ai_call_runs : "triggers"
  simplefin_sync_runs ||--o{ transactions : "syncs"
  categories ||--o{ categories : "groups_2_level"
  categories ||--o{ transactions : "classifies_leaf"
  categories ||--o{ transaction_splits : "allocates_leaf"
  categories ||--o{ budgets : "targets_leaf"
  merchants ||--o{ merchants : "merges_into"
  merchants ||--o{ transactions : "labels"
  transactions ||--o{ transaction_splits : "splits_into"
  transactions |o--o| transactions : "transfer_pair"
  transactions ||--o{ rejected_transfer_pairs : "suppresses"
  rules ||--o{ transactions : "matched_by"
  ai_call_runs ||--o{ ai_call_clusters : "batches"
  ai_call_clusters |o--o| rules : "promotes"
  ai_call_clusters ||--o{ transactions : "labels"
```

---

## 5. Index Strategy & Canonical Blob / Cache Key Namespaces

### 5.1 Leading-`user_id` Composite Indexes

| Table | Required Composite Indexes | Primary Query Served |
| :--- | :--- | :--- |
| `transactions` | `(user_id, deleted_at_ms, posted_date DESC)`, `(user_id, account_id, posted_date DESC)`, `(user_id, account_id, source_fitid)`, `(user_id, account_id, import_hash)` | Ledger feed, account balance derivation, Pass-A/Pass-B soft-delete-inclusive dedup |
| `transactions` | `(user_id, category_id, posted_date)`, `(user_id, merchant_key)`, `(user_id, classification_source)` | Monthly spend rollups, merchant memory fan-out, Quick Review, ML training scans |
| `transaction_splits` | `(user_id, parent_transaction_id)`, `(user_id, category_id)` | Split hydration & split-expanded budget/analytics rollups |
| `rules` / `budgets` / `recurring_bills` | `rules(user_id, stage, is_enabled, priority ASC)`; `budgets UNIQUE(user_id, month_key, category_id)`; `recurring_bills(user_id, status, next_due_date)` | Ordered 3-stage rules, `O(1)` envelope lookup, scheduled bill advancement |
| `ai_call_runs` / `ai_call_clusters` | `ai_call_runs(user_id, created_at_ms DESC)`; `ai_call_clusters(user_id, run_id)`, `(user_id, disposition)` | MTD AI cap verification, AI Call Ledger, pending cluster confirmation |
| `sessions` / `simplefin_sync_runs` | `sessions UNIQUE(token_hash)`, `(user_id, revoked_at_ms)`; `simplefin_sync_runs(user_id, started_at_ms DESC)` | Fast session lookup/revocation and sync audit history |

### 5.2 Canonical Blob & Cache Key Registry (Single Source of Truth)

To eliminate producer/cleaner key-name drift (such as mismatched staging prefixes leaking orphaned entries), **every** writer, reader, and scheduled cleanup job MUST derive keys exclusively from these canonical templates:

| Artifact | Primary `BlobStorePort` Key | Fallback `CacheStorePort` Key *(when BlobStore unconfigured)* | TTL / Lifecycle |
| :--- | :--- | :--- | :--- |
| **Raw Uploaded Statement** | `users/{user_id}/imports/{batch_id}/raw.{ext}` (`raw_blob_key`) | *None (parse-only when BlobStore absent; `raw_blob_key = ⊥`)* | Retained until user delete / erasure (max `4 MiB`) |
| **Staged Import Payload** | `users/{user_id}/imports/{batch_id}/staged.json` (`staged_payload_key`) | `u:{user_id}:staged:{batch_id}` | `24 h` TTL; deleted on commit, rollback, or scheduled sweep |
| **Per-User ML Weights JSON** | `users/{user_id}/models/classifier.json` | `u:{user_id}:ml_model` | Overwritten atomically on holdout-validated retrain |
| **Redacted AI Batch Audit** | `users/{user_id}/ai-audits/{run_id}.json` (`redacted_audit_key`) | `u:{user_id}:ai_audit:{run_id}` | `30 d` default TTL or retained per user policy |
| **Export ZIP / JSON Archive** | `users/{user_id}/exports/{export_id}.zip` | `u:{user_id}:export:{export_id}` *(small exports only)* | `24 h` TTL after generation |
| **Session Cache Entry** | *N/A* | `sess:{token_hash}` | Session TTL (verified against DB `session_version` & `revoked_at_ms`) |
| **OIDC PKCE State** | *N/A* | `oidc:{state_nonce}` | `10 min` single-use TTL |
| **OIDC Provider JWKS** | *N/A* | `global:oidc_jwks` | Read-only cached JWKS (rate-limited refresh on unknown `kid`) |
| **Built-In Institution Catalog** | *N/A* | `global:institutions` | Read-only shared catalog |
| **Curated US Merchant Dict** | *N/A* | `global:us_merchants` | Read-only 187-stem + 17-omnibus/P2P shared catalog |
| **Top-Bar AI Telemetry Pill** | *N/A* | `u:{user_id}:ai_pill:{YYYY-MM}` | Refreshed immediately on any `ai_call_runs` commit or `ai_settings` change |
| **Monthly Dashboard Snapshot** | *N/A* | `u:{user_id}:dash:{YYYY-MM}` | Evicted on ledger/budget mutation or local midnight rollover |
| **Analytics Snapshot Cache** | *N/A* | `u:{user_id}:analytics:{view}:{range_hash}:{ledger_version}` | Auto-invalidated when `users.ledger_version` increments |
| **Per-User Job Run Metadata** | *N/A* | `u:{user_id}:jobs` | Compact per-user maintenance job run status cache |
| **Rate-Limit Counter** | *N/A* | `u:{user_id}:rl:{bucket}:{window_id}` | Sliding window TTL |

---

## 6. Core Data Invariants & Derived Ledger Equations

All equations execute strictly in signed `Int64MinorUnits` (zero floating-point accumulation):

```text
Account_Balance(A)        = A.opening_balance_minor
                            + SUM(tx.amount_minor WHERE tx.account_id = A.id
                                  AND tx.posted_date >= A.opening_balance_date
                                  AND tx.deleted_at_ms IS NULL)

Sync_Balance_Calibration  = opening_balance_date := '1970-01-01'
                            opening_balance_minor := reported_balance_minor
                                                     - SUM(tx.amount_minor WHERE tx.account_id = A.id AND tx.deleted_at_ms IS NULL)

Split_Sum_Equality(P)     = (P.is_split_parent = true) ==>
                              P.category_id IS NULL
                              AND P.transfer_pair_id IS NULL
                              AND COUNT(splits WHERE parent_transaction_id = P.id) >= 2
                              AND SUM(splits.amount_minor WHERE parent_transaction_id = P.id) == P.amount_minor

Transfer_Symmetry(A, B)   = (A.transfer_pair_id = B.id) <==>
                              (B.transfer_pair_id = A.id
                               AND A.user_id = B.user_id
                               AND A.account_id != B.account_id
                               AND A.amount_minor + B.amount_minor == 0
                               AND A.category_id IS NULL AND B.category_id IS NULL
                               AND A.is_split_parent = false AND B.is_split_parent = false)

Ground_Truth_ML_Filter    = classification_source IN {'user', 'rule', 'merchant_memory', 'ai_confirmed'}
                            AND transfer_pair_id IS NULL AND is_split_parent = false
                            AND deleted_at_ms IS NULL AND merchant.is_omnibus_or_p2p = false

Excluded_From_ML_Train    = {'unclassified', 'static_dict', 'local_ml', 'ai_unverified', 'transfer_linker'}

Liquid_Cash               = SUM(Account_Balance(A) for on-budget active A.kind IN {'checking', 'savings', 'cash'})
Unpaid_CC_Balances        = SUM(abs(min(0, Account_Balance(C))) for on-budget active C.kind = 'credit_card')
Upcoming_Cash_Bills       = SUM(B.expected_minor for active unpaid B due in [today .. next_payday)
                                WHERE B.is_cc_autopay_transfer = false)
Goal_Earmarks             = SUM(G.reserved_minor for G.status IN {'active', 'funded'})
Free_to_Use_Minor         = Liquid_Cash - Unpaid_CC_Balances - Upcoming_Cash_Bills - Goal_Earmarks

Goal_Progress_Bps(G)      = min(10000, floor(((G.reserved_minor + G.used_minor) * 10000) / G.target_minor))
Unallocated_Buffer(A)     = Account_Balance(A) - SUM(G.reserved_minor WHERE G.account_id = A.id AND G.status IN {'active', 'funded'})
```

Formal inductive proofs and transition guards over these invariants live in [formal-invariants.md](formal-invariants.md); port boundaries and wire contracts live in [ports-and-events.md](ports-and-events.md).
