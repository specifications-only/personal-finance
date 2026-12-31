---
id: pipelines.ai-batch-and-metering
domain: pipelines
depends_on: [contracts.domain-model, contracts.ports-and-events, pipelines.classification-and-ml]
produces: [canonical-merchant-clustering, pii-redaction-gate, preflight-approval-flow, structured-batch-llm-engine, ai-call-ledger-and-telemetry]
---

# AI Batch Classification & Metering Pipeline

This specification defines the **Optional Large-Batch AI Fallback Pipeline** for residual unknown merchants left unresolved after the Non-AI Cascade ([Classification & Non-AI ML](./classification-and-ml.md)). The pipeline is strictly **provider-, model-, and host-agnostic**: outbound structured completions execute exclusively through `BatchLlmPort` using deployment-configured `provider_id`, `model_id`, and credentials declared in [QUERIES.md](../QUERIES.md).

**Core Governance Invariants:**
1. **Never Per-Transaction:** Generative AI is never called on individual transactions; unknowns always collapse into large canonical merchant clusters (dozens to `~100` clusters per single call).
2. **Zero Silent Calls:** Neither uploads, read-only bank syncs, nor scheduled jobs may invoke `BatchLlmPort` without an interactive browser Pre-Flight approval bound to a tamper-evident `preflight_hash`.
3. **Permanent Decay Toward Zero:** Confirmed AI clusters promote immediately into permanent local rules (`origin = 'ai_promoted'`), driving future AI calls for repeat merchants to `0` forever.

Related specifications: [Domain Model](../contracts/domain-model.md) · [Ports & Events](../contracts/ports-and-events.md) · [Classification & Non-AI ML](./classification-and-ml.md) · [Ingestion & Sync](./ingestion-and-sync.md) · [Build & Deploy Queries](../QUERIES.md).

---

## 1. Canonical Merchant Clustering & Batch Economics

Only transactions that remain `unclassified` after Stage 0–4, are unlocked (`user_locked = false`, `reconciled = false`), and are NOT omnibus/P2P (`is_omnibus_or_p2p = false`) enter clustering:

```mermaid
flowchart TD
    In["300 Multi-Bank Rows"]
    Local["250 Local Non-AI Resolved (Stages 0–4, 0 AI Calls)"]
    Bypass["10 Omnibus/P2P Rows -> Quick Review (0 AI Calls)"]
    Resid["40 Residual Unknown Rows"]
    Cluster["Canonical Clustering + Direction Split + Stem Merge -> 14 Unique Clusters"]
    Redact["Deterministic Pre-Egress PII Redaction + 7-Field Cluster Minimization"]
    PreFlight["Pre-Flight Approval Preview (preflight_hash + Zero-AI & Monthly Cap Check)"]
    LLM["1 Structured Batch Call via BatchLlmPort (provider_id / model_id)"]
    Validate["Strict Schema + Active Leaf Category + isSafeRegex Validation"]
    Promote["1-Click User Confirm -> Permanent ai_promoted Rule (0 Future AI Calls)"]

    In --> Local
    In --> Bypass
    In --> Resid --> Cluster --> Redact --> PreFlight
    PreFlight -->|"User Approves"| LLM --> Validate --> Promote
```

### Clustering & Near-Duplicate Stem Merge Rules

1. **Direction Partitioning:** Group residual rows by `(merchant_key, direction)` where `direction ∈ {'debit', 'credit'}` so inflows/refunds never merge with outflows under the same merchant key.
2. **Branch / Facilitator Stem Merge:** Compute `stem = computeMerchantStem(merchant_key)` stripping residual branch numbers and facilitator tokens; merge two clusters of the same `direction` when one stem is a word-boundary prefix of the other with `length(shorter_stem) >= 6` (e.g., `"blue bottle coffee"` absorbs `"blue bottle coffee oakland"`).
3. **Batch Packing:** Pack clusters into chunks of size `max_clusters_per_call` (clamped `[50, 150]`, default `100`), requiring `planned_ai_calls = ceil(unique_clusters / max_clusters_per_call)`.

| User Lifecycle Window | Typical Monthly Rows | Local Non-AI + Bypass | Unique Unknown Clusters | `BatchLlmPort` Calls |
| :--- | :---: | :---: | :---: | :---: |
| **Initial Historical Backfill** | `1,500–2,500` | `85–92%` (`0` AI calls) | `70–160` | `1–2` batched calls total |
| **Early Monthly Import** | `300` | `87%` (`0` AI calls) | `12–15` | `1` call (or deferred) |
| **Mature Steady State** | `200–300` | `96–99%` (`0` AI calls) | `0–8` | `0` calls (`1` quarterly deferred) |
| **Zero-AI Mode Enabled** | Any | `100%` local + Quick Review | Parked in Quick Review | **`0` guaranteed (API hard-blocked)** |

---

## 2. Deterministic Pre-Egress PII Redaction Gate

A single mandatory redaction chokepoint scrubs every cluster sample **before** constructing the Pre-Flight Approval Preview, **before** invoking `BatchLlmPort`, and **before** persisting the redacted audit archive (`BlobStorePort` key `users/{user_id}/ai-audits/{run_id}.json`, fallback `CacheStorePort` key `u:{user_id}:ai_audit:{run_id}`, 30-day TTL). This guarantees **byte-for-byte parity** between what the user inspects in the browser, what leaves the deployment boundary, and what is archived for audit.

| Sensitive Pattern Class | Examples Detected | Deterministic Scrubbing Rule |
| :--- | :--- | :--- |
| **Account, Card & Routing Numbers** | `CARD 4821`, `ACCT 991042`, masked `****1234`, `8–19` digit runs | Stripped completely. |
| **SSNs & Tax IDs** | `123-45-6789`, `SSN ...`, 9-digit hyphenated identifiers | Replaced with `[REDACTED_ID]`. |
| **Emails & Phone Numbers** | `user@domain.tld`, `415-555-0199`, `+1 (800) 555-0142` | Stripped completely. |
| **Street Numbers, Addresses & ZIPs** | `1420 MARKET ST`, `STE 200`, `PO BOX 441`, `94102-1104` | Street numbers, unit suffixes, PO boxes, and postal codes stripped. |
| **Personal Names (Wires / ACH / P2P)** | Text following `WIRE TO/FROM`, `ACH FROM`, `ZELLE`, `VENMO`, `TRANSFER TO/FROM`, `INDN:` | P2P bypassed locally; residual wire/ACH names replaced with `[REDACTED_NAME]`. |
| **Check, Auth & Trace Codes** | `CHECK #1042`, `CONF# 8A92F`, `REF ...`, `TRACE ...`, `AUTH ...`, `CO ID ...`, opaque `>= 5`-digit numbers | Stripped completely. |
| **Individual Row Amounts & Dates** | Per-transaction timestamps, running balances, and individual line amounts | Stripped completely; only the aggregated cluster-level `median_amount_minor` is emitted alongside `tx_count` and `direction`. |

**Strict Outbound Field Allowlist (`I7`):** Outbound cluster objects carry **strictly** the 7 minimized fields defined in [ports-and-events.md](../contracts/ports-and-events.md) §5.1—never `user_id`, email, institution/account names, exact transaction dates, running balances, unredacted `raw_description`, or personal `notes`:

```json
{
  "cluster_id": "cl_01",
  "merchant_key": "blue bottle coffee",
  "samples": ["BLUE BOTTLE COFFEE SAN FRANCISCO CA", "BLUE BOTTLE COFFEE OAKLAND CA"],
  "tx_count": 3,
  "direction": "debit",
  "median_amount_minor": -675,
  "account_kinds": ["checking", "credit_card"]
}
```

At most `2` distinct redacted `samples` per cluster are transmitted, each truncated to `<= 160` characters.

---

## 3. Pre-Flight Approval Flow, Zero-AI Mode & Monthly Cap

Every staged import or deferred batch with unresolved clusters pauses at the interactive **Pre-Flight Approval Preview** (`POST /api/v1/imports/{batch_id}/preflight` or `POST /api/v1/ai/deferred-batch/preview`):

1. Server verifies `ai_settings.zero_ai_mode` and checks current-month `SUM(calls_made)` against `ai_settings.monthly_call_cap`.
2. Persists an `ai_call_runs` row with `status = 'dry_run'` (or `zero_ai_blocked` / `cap_blocked`), returning a tamper-evident `preflight_hash = SHA256(user_id | batch_id | provider_id | model_id | canonical_redacted_clusters_json | planned_ai_calls)`.
3. User explicitly selects one of three browser actions submitted with `preflight_hash` and `Idempotency-Key`:

| User Action | Commit Mode | `BatchLlmPort` Calls | Server Enforcement & Outcome |
| :--- | :--- | :---: | :--- |
| **Approve `N` Batch Call(s)** | `approve_ai_batch` | `N` | Atomically re-verifies `preflight_hash`, `zero_ai_mode == false`, and monthly cap headroom; invokes `BatchLlmPort`, validates response, and commits results. |
| **Defer to Batch Queue** | `defer_unknowns` | **`0`** | Commits all locally resolved rows immediately; parks unknown clusters in the user's cross-bank deferred queue (highlighted automatically whenever `unique_clusters < ai_settings.min_batch_size`, default `15`). |
| **Skip / Zero-AI Commit** | `zero_ai` | **`0`** | Commits all locally resolved rows immediately; routes unknowns directly to Quick Review for manual categorization. |

### Policy Hard Blocks

- **Zero-AI Mode (`ai_settings.zero_ai_mode = true`):**
  - **UI Layer:** Hides/disables approval controls and renders a persistent Zero-AI active badge.
  - **API Layer (Authoritative):** Any `approve_ai_batch` or `deferred-batch/execute` request returns `403 ZERO_AI_MODE_ACTIVE`, records `ai_call_runs(status = 'zero_ai_blocked', calls_made = 0)`, and invokes `BatchLlmPort` **0** times.
- **Monthly AI Call Cap (`ai_settings.monthly_call_cap`):**
  - Evaluated atomically inside a `RelationalStorePort` transaction scoped to `(user_id, YYYY-MM in user.timezone)` using a serialized per-user lock/conditional counter update so concurrent browser tabs cannot race past the cap:
    `used_calls_this_month + planned_ai_calls <= monthly_call_cap`.
  - Over-cap requests fail closed with `409 AI_MONTHLY_CAP_EXCEEDED`, recording `ai_call_runs(status = 'cap_blocked', calls_made = 0)`.

---

## 4. Provider-Agnostic `BatchLlmPort` & Strict Response Validation

### 4.1 Structured JSON Schema Invocation

`BatchLlmPort.classify_batch(request)` sends the deployment-configured `(provider_id, model_id)` (`temperature <= 0.1`, bounded `90s` network timeout), the user's live active leaf `allowed_categories[]`, the redacted `clusters[]`, and the canonical `draft/2020-12` JSON response schema defined in [ports-and-events.md](../contracts/ports-and-events.md) §5.2:

```json
{
  "type": "object",
  "required": ["classifications"],
  "additionalProperties": false,
  "properties": {
    "classifications": {
      "type": "array",
      "minItems": 1,
      "maxItems": 150,
      "items": {
        "type": "object",
        "required": [
          "cluster_id",
          "clean_merchant_name",
          "category",
          "confidence",
          "suggested_rule_pattern",
          "is_recurring_likely",
          "needs_review"
        ],
        "additionalProperties": false,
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

### 4.2 Pre-Commit Validation Gate (Zero Unvalidated Ledger Writes)

Before mutating any row in `RelationalStorePort`, the server validates every item in `classifications[]`:

1. **Strict Cluster Membership:** Every returned `cluster_id` MUST belong to the submitted chunk with zero duplicates; **any unrequested/hallucinated `cluster_id` is rejected**. Any submitted `cluster_id` omitted by the model defaults cleanly to `needs_review = true`, `disposition = 'pending'`.
2. **Active Leaf Category Check:** `category` MUST match an active leaf category path in `allowed_categories` owned by `user_id` (resolving deterministically to `predicted_category_id`). Any unrecognized or parent-group category downgrades that cluster to `predicted_category_id = NULL`, `needs_review = true`, `validation_error = 'INVALID_CATEGORY'` (never creating ad-hoc categories or failing valid sibling clusters).
3. **Confidence Bounds:** `confidence` MUST be finite and within `[0.0, 1.0]`; invalid values clamp to `0.0` with `needs_review = true`.
4. **Regex Safety Check:** Non-null `suggested_rule_pattern` MUST satisfy `isSafeRegex` ([Classification & Non-AI ML §3.2](./classification-and-ml.md#32-redos-safe-regex-validation-issaferegex)); unsafe patterns are stripped to `NULL` rather than persisted.
5. **No Auto-Created Bills:** `is_recurring_likely = true` surfaces strictly as an advisory hint in Quick Review—never silently creating `recurring_bills` rows.

### 4.3 Fault Handling & Exact Call Accounting

- **Bounded Bisection Only:** If `BatchLlmPort` returns malformed or truncated JSON, retry at most via bounded bisection (`max_bisect_depth = 2`, splitting the chunk in half) **only while cap headroom permits**—**never** degrading into per-transaction calls.
- **Exact Attempt Accounting:** **Every** outbound `BatchLlmPort` invocation attempt (including retries, bisections, timeouts, and upstream 4xx/5xx errors) increments `ai_call_runs.calls_made`, records `prompt_tokens`, `completion_tokens`, `latency_ms`, `provider_id`, `model_id`, and `redacted_audit_key`, and refreshes the Telemetry Pill cache immediately.

---

## 5. Unified `ai_call_runs` State Machine & Canonical Key Registry

### 5.1 Unified Status Enum & Transitions

All batch runs use one canonical status enum: `dry_run | running | succeeded | partial | failed | cap_blocked | zero_ai_blocked`.

```mermaid
stateDiagram-v2
    [*] --> zero_ai_blocked: Pre-flight / execute while zero_ai_mode = true
    [*] --> cap_blocked: Pre-flight / execute exceeds monthly_call_cap
    [*] --> dry_run: Pre-flight preview generated (preflight_hash issued)
    dry_run --> zero_ai_blocked: zero_ai_mode toggled ON before commit
    dry_run --> cap_blocked: Cap exhausted before commit
    dry_run --> running: User confirms approve_ai_batch (atomic cap reserve)
    running --> succeeded: All chunks validated & committed
    running --> partial: >= 1 chunk committed, remaining chunk(s) failed or cap-halted
    running --> failed: 0 chunks committed (upstream error / timeout / invalid JSON)
    partial --> [*]: Unprocessed clusters stay queued in deferred/Quick Review
    failed --> [*]: All clusters remain safely unclassified in Quick Review
```

**No Stuck `running` State:** Each `running` row records `lease_expires_at = started_at + 180s`. If an executor crashes mid-batch, the maintenance sweep transitions expired `running` rows to `partial` (if `>= 1` chunk committed) or `failed` (if `0` chunks committed), unlocking remaining clusters cleanly for retry or manual review.

### 5.2 Canonical Cache & Blob Key Registry

To eliminate producer/cleanup key-name drift ([comparative.md](../comparative.md)), every pipeline stage and scheduled cleanup job MUST reference these exact canonical namespaces from [domain-model.md](../contracts/domain-model.md) §5.2:

| Logical Artifact | `BlobStorePort` Key (Primary) | `CacheStorePort` Key (Cache / Fallback) | TTL |
| :--- | :--- | :--- | :---: |
| **Staged Import Payload** | `users/{user_id}/imports/{batch_id}/staged.json` *(optional)* | `u:{user_id}:staged:{batch_id}` | `24 h` |
| **Redacted AI Audit Payload** | `users/{user_id}/ai-audits/{run_id}.json` | `u:{user_id}:ai_audit:{run_id}` | `30 d` |
| **Per-User ML Model Weights** | `users/{user_id}/models/classifier.json` | `u:{user_id}:ml_model` | Read-through |
| **Monthly AI Telemetry Pill** | — | `u:{user_id}:ai_pill:{YYYY-MM}` | Invalidated on run |
| **Global US Merchant Dict** | — | `global:us_merchants` | Versioned refresh |

---

## 6. Permanent Rule Promotion, Provenance Badges & AI Accounting

### 6.1 Cluster Dispositions & Feedback Loop

| Cluster Outcome | Transaction Mutation | Cluster `disposition` | Rule Promotion & ML Training Effect |
| :--- | :--- | :---: | :--- |
| **High Confidence** (`confidence >= min_auto_apply_confidence` [default `0.85`] AND `needs_review == false`) | Unlocked member rows receive `category_id`, `classification_source = 'ai_unverified'`, `ai_call_cluster_id`. | `pending` | **Excluded** from Stage 4 ML training until confirmed (prevents self-labeling loops). |
| **Low Confidence / Validation Flag** | `category_id` stays `NULL`; rows sit in Quick Review with redacted AI hint. | `pending` | Zero rule promoted; excluded from ML training. |
| **1-Click User Confirm** | Member rows promote to `classification_source = 'ai_confirmed'`. | `confirmed` | Creates permanent `rules` row (`stage = 'classify'`, `origin = 'ai_promoted'`), updates `merchants.default_category_id`, increments `ai_call_runs.rules_promoted`, and enters ML training corpus (**`0` future AI calls on repeats**). |
| **User Override** | Member rows set to user's chosen leaf with `classification_source = 'user'` and `user_locked = true`. | `overridden` | Optionally creates a permanent user rule (`origin = 'user'`) so the correction wins locally forever. |

### 6.2 Per-Transaction Provenance Badges

Every transaction exposes its exact categorization origin and trust boundary:

| `classification_source` | Canonical Provenance Badge *(Compact)* | Auto-Locked | Eligible for Stage 4 ML Training |
| :--- | :--- | :---: | :---: |
| `user` | `Manual` *(with `L` lock indicator)* | Yes (`user_locked = true`) | **Yes** |
| `rule` (`user` / `learned` / `ai_promoted`) | `Rule` *(sub-label: `Learned Rule` / `AI-Promoted Rule`)* | No | **Yes** |
| `merchant_memory` | `Merchant Memory` *(`Memory`)* | No | **Yes** |
| `static_dict` | `US Merchant Dict` *(`Dictionary`)* | No | **No** |
| `local_ml` | `Local ML` *(with confidence `%`, e.g., `Local ML 94%`)* | No | **No** |
| `ai_confirmed` | `AI Confirmed` *(with run `#N`, e.g., `AI Confirmed #4`)* | No | **Yes** |
| `ai_unverified` | `AI Unverified` *(with run `#N` & `%`; 1-click Confirm / Edit)* | No | **No** |
| `transfer_linker` | `Transfer` | No | **No** |
| `unclassified` | `Needs Review` | No | **No** |

### 6.3 AI Call Accounting & Telemetry Metrics

Computed per `(user_id, YYYY-MM)` and lifetime from `RelationalStorePort` and cached at `u:{user_id}:ai_pill:{YYYY-MM}`:

```text
Non_AI_Resolution_Pct     = (rows_resolved_stages_0_to_4 * 1000 + total_categorizable / 2) / max(1, total_categorizable)   # tenths of %
Cluster_Compression_Ratio = rows_clustered_for_ai / max(1, unique_clusters_sent)
Rows_Per_AI_Call          = rows_clustered_for_ai / max(1, calls_made)
Learned_Rules_ROI_Hits    = SUM(rules.hit_count WHERE rules.origin = 'ai_promoted' AND user_id = uid)
Learned_Rules_ROI_Ratio   = Learned_Rules_ROI_Hits / max(1, total_lifetime_ai_calls_made)
Monthly_Cap_Headroom      = (monthly_call_cap IS NULL) ? UNLIMITED : max(0, monthly_call_cap - calls_made_this_month)
```

Users inspect every historical run (`provider_id`, `model_id`, `status`, `calls_made`, tokens, latency, `rules_promoted`, redacted audit payload), confirm/override pending clusters, trigger deferred batches, adjust `monthly_call_cap` / `min_batch_size` / `max_clusters_per_call`, or toggle `zero_ai_mode` directly from the AI Call Ledger & Settings view.
