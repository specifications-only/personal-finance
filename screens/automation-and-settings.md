---
id: screens.automation-and-settings
domain: screens
depends_on: [pipelines.classification-and-ml, pipelines.ai-batch-and-metering, operations.auth-security-and-jobs, screens.shell-and-onboarding]
produces: [automation-rules-ml-screen, ai-ledger-settings-screen]
---

# Automation (Rules, Merchants & Local ML) & Settings (AI Ledger & Security) Screens

This specification defines the system curation and governance workspaces—**Rules, Merchants & Local ML (`/automation`)** and **AI Ledger & Settings (`/settings`)**. Both operate strictly inside the authenticated `user_id` boundary, enforce **`0` silent or background AI calls**, and expose transparent auditability over local non-AI models, batched AI usage, scheduled jobs, credentials, data export, and full account erasure.

> **Companion Specs:** [Classification & ML](../pipelines/classification-and-ml.md) · [AI Batch & Metering](../pipelines/ai-batch-and-metering.md) · [Auth, Security & Jobs](../operations/auth-security-and-jobs.md) · [Shell & Onboarding](./shell-and-onboarding.md) · [Ledger, Triage & Bills](./ledger-triage-and-bills.md) · [Build & Deploy Queries](../QUERIES.md)

---

## 1. Rules, Merchants & Local ML (`/automation`)

Browser control room for the **Non-AI-First** categorization engine, organized into three URL-synced tabs (`?tab=merchants|rules|classifier`). **Zero actions on `/automation` ever invoke the AI Batch Provider.**

### Tab 1: Canonical Merchant Directory & Non-Destructive Merge UI

```text
+----------------------------------------------------------------------------------------------------+
| /automation · [* Merchants *]  [ Rules Studio ]  [ Local Classifier ]     [Search merchants...]    |
| Filters: [All (148)] [Missing Default (11)] [Omnibus / P2P (8)] [Merged Aliases (14)]              |
| [x] 2 selected  |  [ Merge Selected -> ]                                                           |
+----------------------------------------------------------------------------------------------------+
| [ ] Merchant (Display / Key)        Default Category     Txns    Net Spend   Omnibus/P2P  Variants |
| -------------------------------------------------------------------------------------------------- |
| [x] Blue Bottle Coffee              [Coffee & Cafes  v]   24x     -$164.20   [OFF]        [3 raw v]|
|     key: blue_bottle_coffee                                                                        |
| [x] Blue Bottle #04 Oakland         [Coffee & Cafes  v]    5x      -$34.50   [OFF]        [1 raw v]|
|     key: sq_blue_bottle_04                                                                         |
| [ ] Amazon Marketplace              (Bypassed -> Triage)  42x   -$1,412.80   [ON ]        [6 raw v]|
|     key: amazon_marketplace                                                                        |
| [ ] Trader Joe's                    [Groceries       v]   48x   -$3,420.10   [OFF]        [4 raw v]|
+----------------------------------------------------------------------------------------------------+
```

- **Inline Curation:** Rename `display_name` (`PATCH /api/v1/merchants/{id}`), set leaf `default_category_id` (powers `merchant_memory` at `0` AI calls), click `Txns` to open filtered ledger rows on `/transactions`, and expand `[N raw v]` to view all folded bank descriptors and merged alias keys.
- **Omnibus / P2P Bypass Toggle (`is_omnibus_or_p2p`):** Pre-seeded for `Amazon`, `Target`, `Costco`, `Walmart`, `Sam's Club`, `Zelle`, `Venmo`, `PayPal`, `Cash App`, `Apple Cash`, and `ATM`. When `ON`, disables default auto-category assignment and routes every row directly to Quick Review (`0` ML guesses, `0` AI calls).
- **Non-Destructive Merge Modal (`POST /api/v1/merchants/merge`):** Selecting `>= 2` merchants opens a modal to pick the surviving target, previews combined count + folded keys, sets `merged_into_id = target_id` atomically in the Relational Store, repoints `transactions.merchant_id` and active rules to the survivor, and **never** mutates immutable `raw_description` or `user_locked` / `reconciled` categories.

### Tab 2: 3-Stage Rules Studio, Habit Promotions & Historical Dry-Run Sandbox

```text
+----------------------------------------------------------------------------------------------------+
| /automation · [ Merchants ]  [* Rules Studio *]  [ Local Classifier ]               [+ New Rule]   |
+----------------------------------------------------------------------------------------------------+
| 3-OF-LAST-5 HABIT & AI RULE PROMOTIONS (2 Ready -> 1-Click Permanent 0-AI-Call Rules)              |
|  [Habit · 4 of last 5] "philz coffee" -> Food > Coffee   [Accept 1-Click] [Edit in Sandbox] [x]    |
|  [From AI Batch #4]    "miso ramen"   -> Food > Dining   [Accept 1-Click] [Edit in Sandbox] [x]    |
+----------------------------------------------------------------------------------------------------+
| STAGE 1: PRE (Normalize Descriptor / Canonical Merchant)                                           |
|  ::  Strip BofA CHECKCARD Location Tail    [User]                    [Stop: OFF]  [ON]   412 hits  |
| STAGE 2: CLASSIFY (Assign Category / Route Transfer — First Match Locks Category)                  |
|  ::  Landlord Zelle Rent (-$2,500)         [User]                    [Stop: ON ]  [ON]    12 hits  |
|  ::  Trader Joe's -> Groceries             [Learned Habit]           [Stop: ON ]  [ON]    68 hits  |
|  ::  Blue Bottle -> Coffee & Cafes         [Promoted from AI]        [Stop: ON ]  [ON]    19 hits  |
| STAGE 3: POST (Fallback Tags & Notes)                                                              |
|  ::  Tag Reimbursable Travel Notes         [User]                    [Stop: OFF]  [ON]     9 hits  |
+----------------------------------------------------------------------------------------------------+
```

- **Ordered 3-Stage Execution & Provenance:** Drag-handle or Up/Down keyboard arrows reorder `priority` within `pre`, `classify`, and `post`. Origin badges distinguish `User`, `Learned Habit`, and `Promoted from AI`. Clicking `hits` opens matched transactions in `/transactions`.
- **Visible 3-of-Last-5 Habit Promotion Cards (`GET /api/v1/rules/suggestions`):** Automatically surfaces any non-omnibus merchant where `>= 3` of the last `5` human-confirmed rows share one leaf category and no active rule covers it, alongside confirmed AI Batch patterns not yet promoted. **`Accept 1-Click`** creates an enabled `0`-AI-call rule; **`Edit in Sandbox`** preloads it into the tester; **`Dismiss`** suppresses repeat suggestions.

#### Rule Editor Drawer, ReDoS Guard & Live Historical Dry-Run Sandbox

```text
+--------------------------------------------------------------------------+
| Rule Editor & Dry-Run Sandbox                                      [ X ] |
| Name: [ Landlord Zelle Rent ]   Stage: [ classify v ]  [x] Stop Process  |
| Match: (o) ALL (AND)   ( ) ANY (OR)                                      |
|   * [raw_description v] [safe_pattern v] [ZELLE.*RENT] [ReDoS: SAFE OK]  |
|   * [amount_minor    v] [between      v] [-2600.00] to [-2400.00]        |
|   * [direction       v] [eq           v] [outflow     v]   [+ Condition] |
| Actions:                                                                 |
|   * [Set Category v] -> [Housing > Rent v]                               |
|   * [Set Merchant v] -> [Landlord Rent   ]                 [+ Action]    |
|--------------------------------------------------------------------------|
| [Preview Historical Matches]  [x] Apply retroactively to unlocked rows   |
| Sandbox Result: 12 matched · 2 user_locked/reconciled rows shielded      |
|  2026-12-01 BofA Chk -$2,500 | Unclassified -> Housing > Rent [Unlocked] |
|  2026-11-01 BofA Chk -$2,500 | Rent         -> Rent           [Locked]   |
|                                                [Cancel]  [Save Rule]     |
+--------------------------------------------------------------------------+
```

- **ReDoS Safety Indicator:** Pattern fields validate live (and server-side) against linear-time regex safety rules: max pattern length (`<= 200` chars), rejects backreferences (`\1..\9`), adjacent quantifiers, quantified groups containing quantifiers/alternation, and excessive quantifier counts (`> 6`). Unsafe patterns display **`[ReDoS: UNSAFE — Simplify Pattern]`** and disable Save until fixed.
- **Dry-Run Sandbox (`POST /api/v1/rules/test-sandbox`):** Strictly read-only execution returning `matched_count`, `skipped_locked_count`, and side-by-side Before → After diffs across real historical ledger rows before saving.

### Tab 3: Per-User Local Classifier Health Inspector

```text
+----------------------------------------------------------------------------------------------------+
| /automation · [ Merchants ]  [ Rules Studio ]  [* Local Classifier *]                              |
+----------------------------------------------------------------------------------------------------+
| NON-AI RESOLUTION BREAKDOWN (Last 90 Days · 612 Active Transactions)                               |
| [===Xfer 9%===|=======Rules 41%=======|===Memory 21%===|==US Dict 12%==|===LocalML 13%===|AI 4%]   |
|  Transfers: 55   Rules: 251   Memory: 129   US Dictionary: 73   Local ML: 80   AI Batched: 24      |
|  Omnibus / P2P bypassed directly to Quick Review (0 AI calls): 31 rows (Amazon, Target, Zelle)     |
+----------------------------------------------------------------------------------------------------+
| PER-USER LOCAL CLASSIFIER HEALTH  (Artifact: 118 KB · Portable JSON · <2 ms score · 0 AI calls)    |
|                                                                                                    |
|  Active Model Tier:    [ Calibrated Multinomial LogReg ]                                           |
|                        Progression: Cold-Start Dict (<50) -> TWCNB (50-199) -> LogReg (>=200)      |
|  Human-Label Corpus:   486 verified rows  (user: 194 | rule: 162 | memory: 88 | ai_confirmed: 42)  |
|  Poison-Loop Guard:    [skip_self_labels: VERIFIED] — 149 unverified/omnibus rows excluded         |
|                        (Excludes: local_ml, static_dict, ai_unverified, unclassified, omnibus/P2P) |
|  Validation Metrics:   Holdout Macro-F1: 0.89 · Accuracy: 91.4% · Calibration: Validated (T=1.12)  |
|  Confidence Gates:     >= 0.85 Auto-Apply  |  0.60–0.84 Quick Review Hint  |  < 0.60 Unknown       |
|  Last Retrain:         2026-12-06 03:00 UTC  (Weekly Schedule · +14 new verified labels pending)   |
|                                                                                                    |
|  [ Retrain Local Classifier Now ]    [ Inspect AI Call Ledger -> /settings ]                       |
+----------------------------------------------------------------------------------------------------+
```

- **Cold-Start Progress State (`< 50` Verified Labels):** Shows a calm progress meter (`34 / 50 verified labels to unlock TWCNB`) noting that the Curated US Merchant Dictionary (`187` stems), rules, and merchant memory already cover most imports at `0` AI calls.
- **Manual Retrain (`POST /api/v1/ml/retrain`):** Runs the deterministic server training job immediately (bypassing the scheduled `>= 10` new-label threshold), writes updated weights atomically to Blob Store (or Cache fallback), and refreshes Macro-F1, calibration scale, and tier badge.
- **Empty / Loading / Error States:** Zero rules displays a starter suggestion card; invalid rule predicates highlight offending row inline; retrain cooldown (`429`) displays remaining wait seconds without losing status metrics.

---

## 2. AI Ledger & Settings (`/settings`)

Five-section workspace (sticky left rail on desktop, horizontal tab strip on mobile) also reachable via the top-bar Telemetry Pill drawer: **AI Call Ledger**, **AI Policy & Privacy**, **Categories & Banks**, **Background Jobs**, and **Account, Sessions & Data**.

### Section 1: Immutable AI Call Ledger & Redacted Payload Viewer

```text
+----------------------------------------------------------------------------------------------------+
| AI Call Ledger · Configured AI Batch Provider (model_id)        [Zero-AI Mode: OFF]  [Policy ->]   |
+-------------------+----------------+-------------------+--------------------+----------------------+
| AI Calls (Month)  | All-Time Calls | Non-AI Coverage   | Cluster Compress   | Learned-Rules ROI    |
| 1 / 5 cap         | 4 total        | 96.4% local       | 3.9x txns/cluster  | 3 calls -> 38 rules  |
| 4 remaining       | 0 silent calls | 0 AI on repeats   | 100 clusters max   | -> 540 free txns     |
+-------------------+----------------+-------------------+--------------------+----------------------+
| Run ID  Timestamp (UTC)   Import Batch     Status           Txns  Clusters Calls Tokens   Latency  |
| -------------------------------------------------------------------------------------------------- |
| air_04  2026-12-09 18:14  BofA Dec CSV     succeeded          43        14     1 820/320   680 ms  |
| air_03  2026-11-28 09:02  Chase Nov QFX    cap_blocked        12         5     0   0/0       0 ms  |
| air_02  2026-11-04 21:40  BofA Nov PDF     succeeded          61        22     1 1190/430  790 ms  |
| air_01  2026-10-18 14:05  Amex Oct CSV     zero_ai_blocked    18         7     0   0/0       0 ms  |
| air_00  2026-10-02 15:11  Initial Backfill partial            94        37     2 2110/780 1410 ms  |
|         Filter: [Date Range v] [Status: All (incl. failed/dry_run) v] [Import Batch v]             |
+----------------------------------------------------------------------------------------------------+
| DEFERRED UNKNOWN CLUSTER QUEUE · 7 / 15 clusters (19 txns · 1 projected call)                      |
| Progress: [##########..........] 47%   Redacted stems: "philz roastery" (4), "caltrain" (3), ...   |
| [ Preview & Run Early (Pre-Flight) ]               [ Triage Manually in Quick Review (0 AI) ]      |
+----------------------------------------------------------------------------------------------------+
```

#### Split Redacted Payload Viewer Drawer (`GET /api/v1/ai/runs/{run_id}`)

```text
+----------------------------------------------------------------------------------------------------+
| Payload Audit: air_04 · 2026-12-09 18:14 UTC · 1 HTTP call (680 ms) · [Zero PII Sent]      [Close] |
+----------------------------------------------+-----------------------------------------------------+
| Exact Redacted Outbound JSON                 | Validated Cluster Decisions                         |
| {                                            | cl_01 · "blue bottle coffee" (3 txns · 0.96)        |
|   "allowed_categories": ["Coffee & Cafes",   |   -> Food & Dining > Coffee & Cafes   [Confirmed]   |
|     "Dining Out", "Groceries", ...],         |      Promoted: Rule #38 (6 hits · 0 AI next)        |
|   "clusters": [{                             |                                                     |
|     "cluster_id": "cl_07",                   | cl_07 · "miso ramen house" (2 txns · 0.91)          |
|     "merchant_key": "miso ramen house",      |   -> Food & Dining > Dining Out       [Pending]     |
|     "samples": ["MISO RAMEN SAN JOSE CA"],   |      [Confirm & Promote Rule]  [Override v]         |
|     "tx_count": 2, "direction": "debit",     |                                                     |
|     "median_amount_minor": -2850             | cl_14 · "bay area plaza svc" (1 txn · 0.58)         |
|   }]                                         |   -> Low Confidence -> Quick Review   [Pending]     |
| }                                            |      [Assign Category v]       [Reject]             |
+----------------------------------------------+-----------------------------------------------------+
```

- **1:1 Billing Accounting:** Every actual outbound HTTP attempt (including bounded retries/bisects) increments `Calls`; `dry_run`, `zero_ai_blocked`, and `cap_blocked` strictly record `0` calls. Failed runs expose sanitized `error_message` and confirm affected rows stayed safely `unclassified` in Quick Review.

### Section 2: AI Policy & Privacy Controls (`GET/PUT /api/v1/ai/settings`)

| Setting | Control & Default | Server-Side Enforcement |
| :--- | :--- | :--- |
| **Zero-AI Mode Master Switch** | Toggle (`OFF` default / `ON`) | Hard-blocks every AI dispatch (`403 ZERO_AI_MODE_ACTIVE`), updates Telemetry Pill immediately, keeps Quick Review & local ML 100% functional. |
| **Optional Monthly Call Cap** | Selector (`1`, `3`, `5` default, `10`, `25`, `Uncapped`) | Checked atomically in Relational Store before every request/retry (`409 AI_MONTHLY_CAP_EXCEEDED`); resets on UTC month boundary. |
| **Max Clusters per Call** | Numeric slider (`50–150`, default `100`) | Governs canonical cluster chunk size per batch HTTP call. |
| **Min Deferred Batch Size** | Numeric input (`5–50`, default `15`) | Controls when the shell surfaces a "Deferred AI Batch Ready" alert (never auto-executes). |
| **Confidence & Rule Promotion** | Auto-apply threshold (default `0.85`), Auto-promote confirmed rules (`ON`) | Below-threshold AI clusters route to Quick Review; unverified AI rows never enter ML training. |
| **Raw Statement Blob Retention** | `Immediate Purge`, `30d`, `90d` (default), `365d`, `Keep` | Governs raw uploaded file lifecycle; normalized ledger rows, checksums, and dedup hashes remain intact. |

### Section 3: Category & Rollover Manager + Custom Bank Profile Manager

- **Two-Level Category & Rollover Manager (`income`, `expense`, protected `transfer`):**
  - Inline create/rename, drag/arrow `sort_order`, archive (`is_archived = 1`), and leaf-only `default_rollover_mode` (`reset`, `surplus_only`, `full_carry`).
  - **Parent/Child Mutual Exclusivity Guard:** Budget targets and rollover selectors render **strictly on leaf categories**; parent groups display a read-only `(Group Sum)` badge so parent/child rollover double-counting is structurally prevented.
  - **Referential Delete Guard:** Deleting a category referenced by transactions, splits, budgets, or rules is blocked, offering **`Archive`** or **`Bulk-Reassign & Delete`** in one atomic Relational Store transaction.
- **Built-In & Custom Bank Profile Manager (`GET /api/v1/institutions`):**
  - Lists read-only built-in US bank profiles (**Bank of America** PDF/CSV/QFX first-class + 8 built-in US banks) alongside tenant-owned **Custom CSV Profiles** (`source: "user_custom"`).
  - Supports inspecting/editing custom header offsets, delimiters, date formats, polarity flags, and pending-row filters, plus safe deletion (blocked if active accounts reference the profile). When optional Read-Only Bank Sync is enabled, displays a quick status chip linking to `/accounts`.

### Section 4: Background Jobs Status Strip (`GET /api/v1/jobs`)

| Scheduled Job | Cadence | Telemetry Displayed | Safe User Action |
| :--- | :--- | :--- | :--- |
| **Midnight Pace & Rollover** | Hourly (local `00:00`) | Last run UTC, health badge, rolled-over leaves, cache evictions | `Run Now` (`Idempotency-Key` + cooldown) |
| **Daily Transfer & Bill Sweep** | Daily (`02:00 UTC`) + post-import | Last run UTC, cross-bank `±4d` pairs linked, bills advanced | `Run Now` |
| **Read-Only Bank Sync** *(Optional)* | Daily (`02:00 UTC`, when connected) | Last run UTC, accounts calibrated, tx inserted/deduped | `Sync Now` |
| **Freshness & Bill-Due Check** | Daily (`12:00 UTC`) | Last run UTC, due/overdue alerts, deferred cluster count | `Run Now` |
| **Weekly Local ML Retrain** | Weekly (Sun `03:00 UTC`) | Last trained UTC, human-label count, active tier, Macro-F1 | `Retrain Now` |
| **Daily Cleanup & Retention** | Daily (`04:30 UTC`) | Last run UTC, expired sessions/exports & aged raw blobs purged | Read-only (system-managed) |

*Explicit banner note:* **"Scheduled and manual background jobs execute at `0` external AI calls."**

### Section 5: Auth Sessions & Credentials, Self-Service Export & Cascading Account Erasure

```text
+----------------------------------------------------------------------------------------------------+
| Identity & Preferences · Alex Rivera (@alex · alex@example.com)                                    |
| Auth Methods: [OIDC SSO: Linked (Verified)]   [Password Login: Active -> Change Password]          |
| Timezone: [ America/Los_Angeles v ]   Default Currency: [ USD v ]             [Save Preferences]   |
+----------------------------------------------------------------------------------------------------+
| Active Sessions                                               [Sign Out]   [Sign Out Everywhere]   |
|  * Desktop Browser (Current)     Created 2026-12-26 17:10 UTC · Last seen 2m ago                   |
|  * Mobile Browser                Created 2026-12-20 08:41 UTC · Last seen 1d ago         [Revoke]  |
+----------------------------------------------------------------------------------------------------+
| Data Portability & Danger Zone                                                                     |
|  [Export All Data (JSON + Formula-Escaped CSV)]  -> Private download bundle (expires in 24h)       |
|  [Delete My Account & All Data]                  -> Type email/username + export ack · Irreversible|
+----------------------------------------------------------------------------------------------------+
```

- **Auth Credentials (Adapts to Deployment Auth Mode):**
  - Shows OIDC SSO link status (when OIDC enabled) and/or **`Change Password`** modal (when password auth enabled: current password, new password `>= 8` chars, confirm password, and checked-by-default **`Sign out other devices`** toggle bumping `users.session_version` while updating the current session in place so the user stays signed in via `POST /api/v1/auth/change-password`).
- **Session Revocation:** Per-device `DELETE /api/v1/auth/sessions/{id}`, **`Sign Out`** (`POST /api/v1/auth/logout`), and **`Sign Out Everywhere`** (`POST /api/v1/auth/logout-all` incrementing `users.session_version` across Relational Store + Cache for immediate cross-device invalidation).
- **Self-Service Full Export (`POST /api/v1/exports`):** Builds a tenant-scoped archive containing full JSON ledger/settings/rules/AI-ledger plus RFC-4180 formula-injection-escaped CSV tables, displaying progress state (`Building...` → `Download Bundle` with `24h` expiry countdown and retry on failure).
- **Cascading Account Erasure Modal (`DELETE /api/v1/account`):**
  - Requires (1) typing the exact account email/username (`confirm_identifier`) AND (2) checking `"I understand this permanently deletes all accounts, transactions, splits, rules, sync credentials, raw files, and AI audit records and cannot be undone."`
  - On confirm: immediately sets `users.status = 'erasing'`, bumps `session_version`, clears session cookie, redirects to a signed-out erasure confirmation notice, and cascades deletion across every tenant table in the Relational Store, all `users/{user_id}/` Blob Store objects, and all `u:{user_id}:*` Cache Store keys.

### Settings Empty, Loading & Error States

- **Fresh Account (`0` AI Calls):** Ledger KPIs display `0 / 5 cap`, `0 total`, `100% local`; empty audit table explains that the AI Batch Provider is never called without explicit Pre-Flight approval.
- **Zero-AI / Cap-Exhausted Banner:** Persistent status notice across `/settings`; `Preview & Run Early` disables cleanly while historical audit inspection and rule promotion remain fully interactive.
- **Export / Erasure / Password Errors:** Wrong current password or mismatched `confirm_identifier` shows inline field validation without closing modals; transient export failure surfaces **`Retry Export`**; `401` during session revocation cleanly routes to `/signin`.
