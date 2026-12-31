---
id: screens.ledger-triage-and-bills
domain: screens
depends_on: [pipelines.ingestion-and-sync, pipelines.ai-batch-and-metering, budgeting.obligations-and-analytics, screens.shell-and-onboarding]
produces: [accounts-statements-screen, transactions-splits-screen, inbox-import-triage-screen, bills-paychecks-goals-screen]
---

# Accounts, Transactions, Import/Triage & Bills/Goals Screens

This specification defines the four operational workflow screens—**Accounts & Statements (`/accounts`)**, **Transactions & Splits (`/transactions`)**, **Inbox, Import & Triage (`/inbox`)**, and **Bills, Paychecks & Goals (`/bills`)**. All balances, checksums, splits, and forecasts operate in signed 64-bit integer minor units scoped strictly to the authenticated `user_id`.

> **Companion Specs:** [Ingestion & Sync](../pipelines/ingestion-and-sync.md) · [AI Batch & Metering](../pipelines/ai-batch-and-metering.md) · [Obligations & Analytics](../budgeting/obligations-and-analytics.md) · [Shell & Onboarding](./shell-and-onboarding.md) · [Daily, Budget & Analytics](./daily-budget-and-analytics.md) · [Automation & Settings](./automation-and-settings.md)

---

## 1. Accounts & Statements (`/accounts`)

The multi-bank account hub, optional Read-Only Bank Sync console, per-card credit statement-cycle console, and statement checksum audit archive.

### Multi-Bank Overview & Optional Read-Only Bank Sync Wireframe

```text
+----------------------------------------------------------------------------------------------------+
| Accounts & Statements   Liquid Cash: $23,800.50 | Card Debt: -$3,820.15 | Net Cash: $19,980.35     |
|                         Off-Budget Tracking: $48,200.00      [+ Add Account]  [+ Upload Statement] |
+----------------------------------------------------------------------------------------------------+
| READ-ONLY BANK SYNC (Optional · Shown only when enabled by deployment; zero bank passwords stored) |
| Status: [Connected · Encrypted AES-256-GCM] · Last Sync: Apr 22 02:00 UTC · 4 accounts calibrated  |
| Actions: [Sync Now (30d)]  [Full Sync (89d)]  [Sync History (4) v]  [Disconnect (Keep Ledger)]     |
| (Disconnected state: Paste Single-Use Setup Token or HTTPS Access URL + Lookback [89d v] [Connect])|
+----------------------------------------------------------------------------------------------------+
| BANK OF AMERICA (Built-in: Mobile PDF · Checking/CC CSV · QFX/OFX)                                 |
| +-------------------------------+ +-------------------------------+ +----------------------------+ |
| | Checking ••4821    [checking] | | Savings ••7710      [savings] | | BofA Visa ••3309    [card] | |
| | $6,920.50                     | | $11,500.00                    | | -$1,140.15 / $15,000 lim   | |
| | Last import: Apr 15 · Fresh   | | Last import: Apr 10 · Fresh   | | Last import: Apr 14 · OK   | |
| | [Upload]  [Edit]  [Ledger ->] | | [Upload]  [Edit]  [Ledger ->] | | [Upload] [Cycle] [Edit]    | |
| +-------------------------------+ +-------------------------------+ +----------------------------+ |
| CHASE · AMEX · CAPITAL ONE · ALLY · CUSTOM CSV · TRACKING                                          |
| +-------------------------------+ +-------------------------------+ +----------------------------+ |
| | Chase Sapphire ••9012  [card] | | Ally Savings ••2014 [savings] | | 401k / Brokerage [tracking]| |
| | -$2,140.00 · [Synced Apr 22]  | | $4,200.00 · Feb 28 · Stale !  | | $48,200.00 (Excl. FreeCash)| |
| | [Upload]  [Cycle] [Ledger ->] | | [Upload]  [Edit]  [Ledger ->] | | [Update Bal] [Edit]        | |
| +-------------------------------+ +-------------------------------+ +----------------------------+ |
+----------------------------------------------------------------------------------------------------+
```

- **Derived-on-Read Balances & Account Kinds:** Supports `checking`, `savings`, `credit_card`, `cash`, and `off_budget_tracking` accounts. Every on-budget balance derives from `opening_balance_minor + SUM(non-deleted transactions)` so `/accounts` and `Free-to-Use` never drift. Freshness badges classify accounts as `Fresh <= 21d`, `Due Soon 22–34d`, or `Stale >= 35d`.
- **Optional Read-Only Bank Sync Card & Sync-Run History:**
  - Accepts a zero-bank-credential single-use Setup Token (e.g., SimpleFIN Bridge protocol) or HTTPS Access URL; server validates strict HTTPS host allowlist, encrypts credential with AES-256-GCM before storage, runs identical 3-pass dedup + non-AI cascade (`0` AI calls) + transfer pairing, and calibrates penny-exact opening balances (`reported_balance - SUM(tx)`).
  - Expandable **Sync-Run History** table lists timestamp, status (`succeeded` / `partial` / `failed`), accounts synced/created, transactions fetched/inserted/duplicates, transfers paired, non-AI classified, unknown remaining, and sanitized institution warnings.
  - **`Disconnect`** deletes the encrypted sync credential while preserving every imported account and transaction intact.
- **Balance History Step-Line Chart:** Discrete `step-after` balance steps across `3M / 6M / 1Y / All` scoped to `Net Liquidity`, one institution, or a single account, with desaturated scheduled projection past `Today` and drag-to-zoom jump to `/transactions`.

### Per-Card Credit Card Statement-Cycle View

Reconciles every card independently along its clamped `statement_closing_day` (`[clamp(prev_close)+1 .. clamp(curr_close)]`):

```text
Card:  [BofA Visa ••3309 (Closes 14th)*]  [Chase Sapphire ••9012 (Closes 22nd)]  [Amex ••1004 (5th)]
Cycle: [< Mar 15 – Apr 14, 2026 (Closed) v >]          Checksum: [Verified · 0c diff vs. Statement]
Formula: Opening (-$920.10) + Debits (-$1,082.40) - Credits/Payments (+$920.10) = Due ($1,082.40)
+--------------------------+--------------------------+--------------------------+-------------------+
| STATEMENT BALANCE DUE    | UNBILLED CURRENT CYCLE   | CREDIT UTILIZATION       | PAYMENT DUE       |
| $1,082.40                | $57.75 (Apr 15 – Today)  | [=====>              ]   | May 11, 2026      |
| Matches statement ending | 3 posted · net of refund | $1,140 / $15,000 (7.6%)  | 9 days remaining  |
+--------------------------+--------------------------+--------------------------+-------------------+
| AUTOPAY TRANSFER: [Scheduled · May 11] Expected -$1,082.40 from BofA Checking ••4821               |
| Prior Cycle:      [Paid in full · Apr 10] BofA Checking ••4821 -> BofA Visa ••3309 [Inspect Pair]  |
| [Inspect 38 Cycle Charges -> /transactions]                        [Upload Next Statement -> /inbox]|
+----------------------------------------------------------------------------------------------------+
```

### Statement Archive, Date-Gap Flags & Safe Batch Rollback

| Uploaded | Account | Format | Statement Period | Opening -> Ending | Checksum | Rows (New/Dup) | Local / AI | Status & Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Apr 22 | Chase Sapphire ••9012 | `CSV` | Mar 23 -> Apr 22 | `N/A` | `N/A` | `64 / 2` | `62 / 2` | `Committed` · `[Rollback]` |
| Apr 15 | BofA Checking ••4821 | `PDF` | Mar 16 -> Apr 15 | `$6,110.20 -> $6,920.50` | `Verified` | `48 / 0` | `48 / 0` | `Committed` · `[Rollback]` |
| *Gap* | *Ally Savings ••2014* | *—* | *Mar 01 -> Apr 15 (46d)* | *Missing period* | *Date Gap* | *—* | *—* | `[Upload Missing ->]` |
| Mar 16 | BofA Checking ••4821 | `PDF` | Feb 15 -> Mar 15 | `$5,880.00 -> $6,110.20` | `Mismatch` | `0 / 0` | `0 / 0` | `Failed` · `[Inspect]` |

- **Gap Flag Rules:** Injects an amber row whenever consecutive committed batches have `next.period_start > prev.period_end + 1d` (internal gap), OR `today - latest_period_end > 35d`, OR a credit card is `> 5d` past clamped `statement_closing_day` with no committed statement.
- **Safe Batch Rollback Modal (`POST /api/v1/imports/{batch_id}/rollback` + `Idempotency-Key`):** Previews exact transaction count to revert, cross-bank transfer pairs to unlink, dedup fingerprints to clear (allowing clean re-upload), warning if any rows carry `user_locked = 1`, and confirmation that private raw archives and immutable historical AI Ledger billing counts stay intact.
- **Empty / Loading / Error States:** Zero accounts shows Bank of America + 8-bank + Custom CSV onboarding card; archived accounts toggle cleanly via `Show Archived` without altering active liquidity; sync or rollback errors render inline retry banners without mutating balances.

---

## 2. Transactions & Splits (`/transactions`)

Unified, cursor-paginated multi-bank ledger (`GET /api/v1/transactions`) backed by `user_id`-scoped Relational Store indexes.

### Desktop Ledger & Mobile Card Wireframes

```text
+----------------------------------------------------------------------------------------------------+
| [Search raw description, merchant, or notes...               ] [Saved Views v] [+ Manual] [Import] |
| Chips: [Account v] [Category v] [Dec 2026 v] [Amount v] [Provenance v] [Transfers] [Splits] [Rev]  |
| Showing 142 rows · Net Spend (excl. paired transfers): -$4,218.40                                  |
+----------------------------------------------------------------------------------------------------+
| [x] 2 selected | [Assign Category v] [Add Tag/Note] [Lock] [Reconcile] [Create Rule] [Delete]      |
+----------------------------------------------------------------------------------------------------+
| [ ] Date       Merchant (expand for raw)       Account / Bank    Category       Provenance  St Amt |
| -------------------------------------------------------------------------------------------------- |
| [x] 2026-12-14 Trader Joe's                    [BofA · Checking] [Groceries  v] [Rule]      L -$74 |
|                `- CHECKCARD 1214 TRADER JOE S #112 SAN JOSE CA                                     |
| [x] 2026-12-13 Miso Ramen House                [Chase · Sapph.]  [Dining Out v] [AI Unver. #4] -$28 |
| [ ] 2026-12-12 Amazon Marketplace  (Split · 3) [BofA · Visa]     [Split (3)  v] [Manual]    L -$86 |
| [ ] 2026-12-11 BofA Checking <-> Chase Sapph.  [BofA · Checking] [Transfer]     [Transfer]  R-$850 |
| [ ] 2026-12-10 Local Bike Coop                 [Amex · Gold]     [Fitness    v] [LocalML94%]  -$38 |
| [ ] 2026-12-09 Shell Oil                       [BofA · Visa]     [Gas & Fuel v] [Dictionary]  -$52 |
| [ ] 2026-12-08 Blue Bottle Coffee              [BofA · Checking] [Coffee     v] [Memory]       -$7 |
| [ ] 2026-12-07 Zelle Transfer — Alex M.        [BofA · Checking] [Unclassified] [Needs Rev.] -$120 |
+----------------------------------------------------------------------------------------------------+
  Status Icons: L = user_locked (shielded from automated updates) · R = reconciled to bank statement
```

- **Mobile Web Layout:** Collapses rows into stacked cards (Merchant + signed Amount on row 1; Date + Account pill + `L`/`R` icon on row 2; inline Category picker + Provenance Badge on row 3); tapping opens full-height Detail/Split Drawer; `Select` reveals sticky bottom Bulk Bar.

### Per-Row Provenance Badges Contract

Matches canonical badges in [ai-batch-and-metering.md](../pipelines/ai-batch-and-metering.md) §6.2:

| Canonical Badge *(Compact)* | `classification_source` | AI Calls | Interactive Behavior |
| :--- | :--- | :--- | :--- |
| `Manual` *(with `L` lock icon)* | `user` | `0` | Human-edited or split; sets `user_locked = 1` & enters ML ground-truth corpus. |
| `Rule` *(`Learned Rule` / `AI-Promoted Rule`)* | `rule` | `0` | Tooltip shows rule name, origin & priority; click opens rule in `/automation?tab=rules`. |
| `Transfer` | `transfer_linker` | `0` | Paired net-zero leg across two user accounts; excluded from spend/income. |
| `Merchant Memory` *(`Memory`)* | `merchant_memory` | `0` | Per-user canonical merchant memory / merged alias match. |
| `US Merchant Dict` *(`Dictionary`)* | `static_dict` | `0` | Curated US merchant stem dictionary match (`0` ML/AI needed). |
| `Local ML` *(e.g., `Local ML 94%`)* | `local_ml` | `0` | Per-user statistical classifier calibrated score (`>= 0.85` auto; excluded from self-training). |
| `AI Confirmed` *(e.g., `AI Confirmed #4`)* | `ai_confirmed` | Batched | Human-confirmed AI cluster; promoted to permanent rule & eligible for local ML ground truth. |
| `AI Unverified` *(e.g., `AI Unverified #4 · 95%`)* | `ai_unverified` | Batched | Pulses subtly; click opens Detail Drawer to Confirm & Promote Rule (`0` future calls) or inspect redacted audit in `/settings`. |
| `Needs Review` | `unclassified` | `0` | Awaiting triage (Omnibus/P2P bypass, `0.60–0.84` ML hint, Zero-AI Mode, or deferred batch). |

### Bulk Action Bar (`POST /api/v1/transactions/bulk`)

Supports Shift-click range selection and *Select Page*: **Bulk Assign Category** (sets `user_locked = 1`, skips split parents/transfers with inline count notice), **Bulk Tag / Note**, **Lock / Unlock**, **Mark Reconciled**, **Create Rule from Selection** (pre-fills `/automation` Rule Sandbox with shared merchant/descriptor tokens), and **Soft-Delete** (sets `deleted_at` while retaining `source_fitid` and `import_hash` tombstones so overlapping re-uploads never resurrect deleted rows).

### Transaction Detail, Penny-Exact Split Editor & Transfer Pairing Drawer

```text
+--------------------------------------------------------------------+
| Transaction Detail                                       [Close X] |
| Amazon Marketplace                                        -$86.40  |
| 2026-12-12 · [BofA · Visa]         [L Locked: ON]  [R Reconciled]  |
| ------------------------------------------------------------------ |
| Immutable Provenance                                               |
|   Raw Descriptor : AMZN MKTP US*2M819K0 SEATTLE WA                 |
|   Canonical Key  : amazon_marketplace (Omnibus / P2P Bypass)       |
|   Import Batch   : imp_9f2a · BofA CC CSV (Checksum N/A) ->        |
|   Explanation    : "Split manually across 3 categories"            |
|   (If AI Batch)  : [Confirm & Promote Rule]   [View Redacted Audit]|
| ------------------------------------------------------------------ |
| Split Editor (Enforces SUM(splits) == -$86.40)  [Split Mode: ON]   |
|   * [Household Supplies   v]  [-$34.20]  [Paper goods   ]    [x]   |
|   * [Books & Education    v]  [-$28.00]  [Tech handbook ]    [x]   |
|   * [Electronics          v]  [-$24.20]  [USB-C cable   ]    [x]   |
|   [+ Add Split Line]                                               |
|   Remainder Bar: [======================] $0.00 remaining (Ready)  |
|                                           [Cancel]  [Save Splits]  |
| ------------------------------------------------------------------ |
| Cross-Bank & Intra-Bank Transfer Pairing                           |
|   Unpaired: [Pair with Matching Opposite-Sign Leg (+$86.40) v]     |
|   Paired:   Linked <-> [Chase · Sapphire] +$850.00 (Dec 12)        |
|             [Jump to Paired Leg ->]  [Unlink & Reject Transfer]    |
+--------------------------------------------------------------------+
```

- **Split Sum Invariant:** Remainder recalculates `parent.amount_minor - SUM(splits.amount_minor)` on every keystroke in integer minor units. **`Save Splits`** stays disabled until remainder equals `0` minor units; server independently enforces exact sum on `PUT /api/v1/transactions/{id}/splits` (`422 INVALID_SPLIT_SUM` on mismatch), sets `is_split_parent = 1`, clears parent `category_id` & `transfer_pair_id`, and sets `user_locked = 1`.
- **Transfer Pairing & Reject-Transfer:** Manual pairing (`POST /api/v1/transfers/pair`) links opposite-sign legs across distinct accounts (`A.amount_minor + B.amount_minor == 0`). **`Unlink & Reject Transfer`** (`DELETE /api/v1/transfers/{pair_id}?suppress_future_match=true`) clears both links and inserts `(user_id, min(A,B), max(A,B))` into `rejected_transfer_pairs` so future imports or background sweeps never re-link them.
- **Empty / Loading / Error States:** Filter zero-match shows active filter chips + `[Clear Filters]`; cursor pagination loads smoothly without losing selection; `422 INVALID_SPLIT_SUM` or `409 RECONCILED_LOCKED` displays inline actionable banners.

---

## 3. Inbox, Import & Triage (`/inbox`)

Three-tab ingestion and review workspace: **Upload & Staging**, **Pre-Flight Approval**, and **Quick Review** (plus a shortcut to Read-Only Bank Sync when enabled).

```mermaid
flowchart LR
    Drop["Upload & Staging (Multi-File PDF/CSV/QFX/OFX)"] --> Parse["Browser Pre-Parse + Optional Blob Archive"]
    Parse -->|"Unknown CSV"| Wizard["Custom CSV Column-Mapping Wizard"]
    Parse -->|"Known Profile"| Gate["Server Checksum Gate + 3-Pass Dedup + Transfer Pairing"]
    Wizard --> Gate
    Gate -->|"Mismatch"| Halted["422 Checksum Mismatch (Commit Blocked)"]
    Gate -->|"Verified / N/A"| PreFlight["Interactive Pre-Flight AI Batch Modal (0 Silent Calls)"]
    PreFlight -->|"Approve / Defer / Manual / Zero-AI"| Commit["Atomic Commit (or Rollback)"]
    Commit --> Queue["Quick Review & Omnibus Keyboard Queue"]
```

### Tab 1: Multi-File Upload, Browser Pre-Parse Inspector & Checksum Gate

```text
+---------------------------------------------------------------------------------+
| Upload & Staging  |  [ Drop Multiple PDF, CSV, QFX, OFX Files  /  Browse... ]   |
| Built-In: Bank of America (PDF/CSV/QFX), Chase, CapOne, Amex, Citi + Custom CSV |
+---------------------------------------------------------------------------------+
| Staged Queue (2 files):                                                         |
| 1. bofa_checking_dec2026.pdf · [Bank of America — Mobile PDF] · [BofA Chk v]    |
|    Checksum: [Verified: $4,120.10 + $6,400.00 - $5,892.45 == $4,627.65 ($0.00)] |
|    Result:   168 new · 12 duplicates skipped · 6 transfers auto-paired          |
|    Pair:     BofA Checking -$850.00 <-> Chase Sapphire +$850.00 [Unlink]        |
| 2. regional_cu_dec2026.csv   · [Unrecognized CSV] -> [Open Mapping Wizard]      |
|                                       [Discard / Rollback]  [Run Pre-Flight ->] |
+---------------------------------------------------------------------------------+
```

- **Browser Pre-Parse Inspector:** Sniffs magic bytes (`%PDF-`, `OFXHEADER:`/`<OFX`, `INTU.BID`), decodes UTF-8 with `windows-1252` fallback, computes `file_sha256`, extracts rows client-side, and optionally archives raw files in the private Blob Store (falling back gracefully to Cache Store when Blob Store is omitted).
- **Checksum Gate Mismatch Resolution Flow:** Server verifies `Opening + Additions - Subtractions == Ending` (PDF/OFX) or row-to-row `Running Bal.` (Checking CSV) in integer cents. On `422 CHECKSUM_MISMATCH`, commit locks hard and shows a diagnostic card (`Opening`, `Computed Net Delta`, `Statement Ending`, `Exact Penny Discrepancy`, plus suspect lines) with three safe recovery paths: (1) **Re-export unedited statement**, (2) **Adjust CSV Column Mapping** (for CSVs), or (3) **Discard Batch**.

### Custom CSV Column-Mapping Wizard

Opens automatically when `requires_column_mapping: true`:

```text
+---------------------------------------------------------------------------------+
| Custom CSV Column-Mapping Wizard · "regional_cu_dec2026.csv"                    |
|---------------------------------------------------------------------------------|
| Header Row: [ Row 4 v ]   Delimiter: [ Comma , v ]   Date Format: [ MM/DD/YYYY ]|
| Date Col:   [ Post Date v ]   Description: [ Memo / Payee v ]  Ref ID: [ None ] |
| Amount Mode: ( ) Single Signed Col   (*) Separate Debit & Credit Columns        |
|   Debit Col: [ Withdrawal v ]   Credit Col: [ Deposit v ]   Balance: [ Bal v ]  |
| Polarity: [x] Invert positive card charges to negative outflows                 |
| Filter:   [x] Skip rows where Status != Cleared / Posted                        |
|---------------------------------------------------------------------------------|
| Live Normalized Preview (First 10 Rows — Signed Minor Units · 0 Parse Errors):  |
|   2026-12-14 | TRADER JOES #112       -> Trader Joe's         |  -$74.20        |
|   2026-12-12 | ONLINE PAYMENT THANK U -> Online Payment       | +$850.00        |
|---------------------------------------------------------------------------------|
| [x] Save reusable institution profile: [ Regional Credit Union Checking       ] |
|                                    [Cancel Batch]  [Apply & Run Pre-Flight ->]  |
+---------------------------------------------------------------------------------+
```

### Tab 2: Interactive Pre-Flight AI Batch Approval Modal / Card

**Zero-Silent-Call Invariant:** Staging pauses here (`POST /api/v1/imports/{batch_id}/preflight`) with a tamper-evident `preflight_hash` so the user inspects exact local resolution and PII-redacted outbound clusters before deciding:

```text
+---------------------------------------------------------------------------------+
| Pre-Flight AI Batch Approval · 298 New Rows · AI Batch Provider (model_id)      |
| Monthly Call Cap: [ 1 / 5 used · 4 remaining ]      Zero-AI Mode: [ OFF ]       |
+---------------------------------------------------------------------------------+
| Resolved Locally (0 AI Calls) ................................. 237 rows (79.5%)|
|   Transfers: 14  |  Rules & Memory: 148  |  US Dictionary: 49  |  Local ML: 26  |
| Omnibus & P2P Bypass -> Quick Review (0 AI Calls) .............  18 rows  (6.0%)|
|   Amazon (9), Target (4), Costco (2), Zelle (2), Venmo (1)                      |
| Residual Unknowns -> Canonical Merchant Clusters ..............  43 rows (14.4%)|
|   Cluster Compression: 43 rows -> 14 unique clusters -> 1 AI Batch Call         |
|                                                                                 |
| [v] PII-Redacted Cluster Preview (Exact Sanitized Text Leaving Boundary)        |
|   cl_01 | "blue bottle coffee" (3x, debit, median -$6.75, checking/cc)          |
|         | samples: ["BLUE BOTTLE COFFEE SAN FRANCISCO CA", "SQ *BLUE BOTTLE"]   |
|   cl_02 | "miso ramen house"   (2x, debit, median -$28.50, credit_card)         |
|         | samples: ["MISO RAMEN HOUSE SAN JOSE CA"]                             |
|   (0 account numbers, card numbers, check IDs, addresses, or PII names sent)    |
+---------------------------------------------------------------------------------+
| [ Approve 1 AI Batch Call ]  [ Defer to Batch Queue (0 AI) ]                    |
| [ Review Manually (0 AI) ]   [ Enable Zero-AI Mode & Commit Locally ]           |
+---------------------------------------------------------------------------------+
```

- **`Approve N AI Batch Call(s)`** (`mode: "approve_ai_batch"`): Disabled when `zero_ai_mode = 1` or monthly cap headroom `== 0`. Server re-checks `preflight_hash`, Zero-AI flag, and monthly cap before dispatch; logs 1:1 to AI Call Ledger.
- **`Defer to Batch Queue (0 AI)`** (`mode: "defer_unknowns"`): Commits all locally resolved rows immediately and parks unknown clusters to batch with later imports.
- **`Review Manually (0 AI)`** (`mode: "zero_ai"`): Commits immediately and sends unknowns directly to Quick Review.
- **`Enable Zero-AI Mode & Commit Locally`:** Persists `zero_ai_mode = 1`, updates the top-bar Telemetry Pill immediately, and commits locally at `0` AI calls.

### Tab 3: Quick Review & Omnibus Triage Keyboard Queue

```text
+---------------------------------------------------------------------------------+
| Quick Review Queue (19 open)                                                    |
| [ All (19) ]  [ Local ML (4) ]  [ Omnibus & P2P (6) ]  [ AI Batch Pending (9) ] |
+---------------------------------------------------------------------------------+
| > [AI Batch #4 · 95%]  Miso Ramen House · 3 txns · -$85.50 total  (Dining Out)  |
|     [x] Promote permanent rule ("miso ramen house" -> Dining Out · 0 AI future) |
|     [ Confirm (Enter) ]   [ Change Category ]   [ View Redacted Audit ]         |
|---------------------------------------------------------------------------------|
|   [Omnibus · 0 AI]     Amazon Marketplace · 2026-12-13 · -$64.40  (Unassigned)  |
|     Chips: [ Household ] [ Electronics ] [ Books ]   [ Split (s) ]  [ Note ]    |
|---------------------------------------------------------------------------------|
|   [Local ML · 78%]     Local Bike Coop    · 2026-12-10 · -$38.00                |
|     Top-2: [ 1: Fitness 78% ]  [ 2: Transportation 14% ]   [ Create Rule (r) ]  |
+---------------------------------------------------------------------------------+
| Keys: j/k Move · Enter Confirm · 1/2 ML Chip · s Split · r Rule · x Transfer/Ex |
+---------------------------------------------------------------------------------+
```

- **Omnibus & P2P Safeguard:** Never auto-promotes blanket merchant rules for `Amazon`, `Target`, `Costco`, `Walmart`, `Zelle`, `Venmo`, `PayPal`, or `ATM`; prioritizes 1-click **Split (`s`)**, category chips, or cross-bank transfer confirmation.
- **1-Click AI Cluster Confirm & Rule Promotion:** `POST /api/v1/ai/clusters/{cluster_id}/disposition` upgrades rows from `ai_unverified` to `ai_confirmed` (eligible for local ML ground truth) and mints a permanent `ai_promoted` rule + merchant memory default so future imports cost `0` AI calls.

### Inbox Governance Error, Empty & Recovery States

| Trigger / Code | UI Feedback | Safe Recovery |
| :--- | :--- | :--- |
| **`409 DUPLICATE_FILE_HASH`** | Amber banner linking to existing `import_batch_id` & upload timestamp. | Inspect existing batch, discard, or confirm re-import (3-pass dedup still guards ledger). |
| **`422 CHECKSUM_MISMATCH`** | Red blocking gate with exact opening/delta/ending discrepancy. | Re-export clean file, edit CSV column mapping, or discard batch. |
| **`403 ZERO_AI_MODE_ACTIVE`** | Approve button disabled with `Zero-AI Mode ON` badge. | Click `Review Manually (0 AI)` or adjust policy in `/settings`. |
| **`409 AI_MONTHLY_CAP_EXCEEDED`** | Cap bar highlights `0 remaining`; Approve disabled. | Click `Defer to Batch Queue (0 AI)` or `Review Manually (0 AI)` — imports never block. |
| **`502 AI_UPSTREAM_ERROR`** | Warning confirming local rows committed safely while AI batch failed. | Failed attempt logged in AI Call Ledger; remaining rows land safely in Quick Review. |
| **Stale `preflight_hash`** | Notice that rules/accounts/cap changed since staging. | 1-click `Refresh Pre-Flight` recomputes exact cluster count & hash. |
| **Empty Queue ("Inbox Zero")** | Calm confirmation (*"All transactions reviewed — 0 items waiting"*) + link to `/` or `/budget`. | Quick Upload dropzone remains one click away. |

---

## 4. Bills, Paychecks & Goals (`/bills`)

Forward-looking cash-timing and solvency workspace across three URL-synced tabs (`?tab=bridge|recurring|goals`) executing deterministically at **`0` AI calls**.

### Persistent Header & Tab 1: Payday-to-Payday Calendar + Paycheck Bridge Timeline

```text
+----------------------------------------------------------------------------------------------------+
| [* Calendar & Paycheck Bridge *]  [ Recurring & Subscriptions ]  [ Goals & Sinking Funds ] [+ Bill]|
| Month Pulse: $685 needed before Fri May 15 | [======= Paid =======|== Upcoming ==] | Free: $1,420  |
+---------------------------------------------------+------------------------------------------------+
| PAYDAY-TO-PAYDAY CALENDAR (Apr 24 – May 07)       | PAYCHECK BRIDGE TIMELINE (30 / 60 / 90 Days)   |
| [< Prev] [Biweekly · BofA Chk] [Cal Mo] [Next >]  |                                                |
| ------------------------------------------------- | (*) TODAY  May 04                              |
|  FRI APR 24  SAT 25     SUN 26     MON 27         |     Starting Free-to-Use:             $1,420   |
|  ($) Payday  --         --         [v] Gym -$55   |                                                |
|  +$2,200                                          |  o  May 04 [OVERDUE]  Fiber Internet    -$80   |
| ------------------------------------------------- |  o  May 09 [UPCOMING] Auto Insurance   -$145   |
|  FRI MAY 01  SAT 02     SUN 03     MON 04 (TODAY) |  o  May 12 [UPCOMING] Electric Util    -$110   |
|  [v] Rent    --         --         [!] Internet   |  o  May 14 [RESERVE]  Jun 1 Rent       -$350 * |
|  -$2,400                           -$80 (1d late) |     *Backward-cascaded from May 29 paycheck    |
|  BofA Chk                          BofA Chk       |     ------------------------------------------ |
| ------------------------------------------------- |     Pre-Payday Cash Trough:             +$735  |
|  SAT 09      TUE 12     THU 14                    |                                                |
|  [ ] AutoIns [ ] Elec   [R] Rent Reserve ($350)   | ($) FRI MAY 15 PAYCHECK (BofA Chk)    +$2,200  |
|  -$145 BofA  -$110 BofA                           |  o  May 18 [UPCOMING] Phone Plan        -$65   |
|                                                   |  o  May 25 [RESERVE]  Jun 1 Rent     -$1,200 * |
| Cash Needed Before May 15: $685 (Surplus +$735)   |  o  May 28 [GOAL]     Emergency+Trip   -$300   |
| Legend: [v] Paid  [ ] Upcoming  [!] Overdue       |     Post-Bill Balance:                +$1,370  |
|         [R] Backward-Cascaded Reserve             | (Any trough < $0 flags red Bridge Deficit!)    |
+---------------------------------------------------+------------------------------------------------+
```

- **Cross-Month Framing & Clamped Schedules:** Pay windows spanning month boundaries stamp explicit month tags (`APR 24`, `MAY 01`). Due dates advance strictly via `anchor_day` clamping (`Jan 31 -> Feb 28 -> Mar 31`). Self-resetting `Paid` badges auto-reconcile from posted debits; CC autopays remain visible as reminders without double-counting against `Unpaid_CC_Balances`.
- **Exposed Cash Troughs:** Backward overflow cascades reserve chunks of oversized bills (like rent or annual insurance) into earlier paychecks as `[RESERVE]` lines; any pay window dipping below `$0` highlights in red with direct edit actions (`Adjust Reserves`, `Edit Pay Schedule`).

### Tab 2: 12-Month Recurring Outlay Cap Chart & `min`/`max` Price-Creep Monitor

```text
+----------------------------------------------------------------------------------------------------+
| 12-MONTH RECURRING OUTLAYS (May 2026 – Apr 2027)   [Account: All v]  [Monthly Cap: $3,200/mo]      |
| $4,200 |                                [##]  <- Heaviest: Oct ($4,080 · Insurance + Annual Cloud) |
| $3,600 |                    [##]        [##]                    [##]                               |
| $3,200 +--------------------[##]--------[##]--------------------[##]-------- Fixed-Bill Cap -------|
| $2,400 |  [##]  [##]  [##]  [##]  [##]  [##]  [##]  [##]  [##]  [##]  [##]  [##]                   |
|        +-------------------------------------------------------------------------------------------|
|           May   Jun   Jul   Aug   Sep   Oct   Nov   Dec   Jan   Feb   Mar   Apr                    |
| Heaviest: Oct ($4,080) | Months Over Cap: 3 | Normalized Monthly: $3,045 | Annualized: $36,540     |
+----------------------------------------------------------------------------------------------------+
| SUBSCRIPTIONS & PRICE-CREEP MONITOR                     Canceled Savings: $48/mo ($576/yr saved)   |
| Obligation        Account     Cadence   Next Due  Expected   Annual    Price-Creep / Actions       |
| -------------------------------------------------------------------------------------------------- |
| Cloud Storage     Chase CC    Monthly   May 18     $15.99   $191.88   [+$3.00 HIKE! Band] [Pause]  |
| Auto Insurance    BofA Chk    Semi-Ann  Oct 12    $780.00 $1,560.00   [In Band $740-$800] [Edit]   |
| Fiber Internet    BofA Chk    Monthly   May 04     $80.00   $960.00   [Overdue] [Mark Paid] [Edit] |
| Suggested Candidates (2 detected by relational sweep): "Spotify $11.99/mo" [Track Bill] [Dismiss]  |
+----------------------------------------------------------------------------------------------------+
```

- **Cap Always Visible:** The horizontal Monthly Fixed-Bill Cap line is always included in the chart's Y-axis extent. Clicking any monthly bar filters the Subscriptions List below to obligations hitting in that month.
- **Price-Creep Slide-Over Band:** Clicking a `[HIKE!]` badge opens a compact drawer plotting matched historical debits against horizontal `min_minor` and `max_minor` guardrails, with 1-click **`Update Expected Band`** or **`Schedule Cancellation`**.

### Tab 3: Dual-Layer Sinking-Fund Goals & "Left for Goals" Cash Solvency Strip

```text
+----------------------------------------------------------------------------------------------------+
| DUAL-LAYER SINKING-FUND GOALS ([###] Used  [===] Reserved  [...] Remaining)           [+ Add Goal] |
|                                                                                                    |
|  Japan Trip Fund  (Ally High-Yield Savings)                  Target: $3,000  |  Due: Oct 15, 2026  |
|  [######================........]  73% Funded ($600 used + $1,600 reserved / $3,000)               |
|  Pace: $100 / Paycheck · Projected Complete: Aug 21, 2026 [On Track]   [+ Contribute] [Log Spend]  |
|                                                                                                    |
|  Emergency Fund   (BofA Advantage Savings)                   Target: $12,000 |  Ongoing Reserve    |
|  [========================......]  80% Funded ($0 used + $9,600 reserved / $12,000)                |
|  Pace: $200 / Paycheck · Projected Complete: Oct 16, 2026 [On Track]   [+ Contribute] [Pause]      |
+----------------------------------------------------------------------------------------------------+
| "LEFT FOR GOALS" MULTI-ACCOUNT CASH SOLVENCY STRIP                                                 |
|  Backing Account           | Real Cash Bal | Earmarked Reserved | Left for Goals Buffer | Solvency |
|  --------------------------+---------------+--------------------+-----------------------+----------+
|  BofA Advantage Savings    |    $11,450.00 |          $9,600.00 |            +$1,850.00 | [OK]     |
|  Ally High-Yield Savings   |     $4,200.00 |          $3,100.00 |            +$1,100.00 | [OK]     |
|  BofA Checking (Goal Hold) |     $3,620.00 |            $450.00 |            +$3,170.00 | [OK]     |
|  TOTAL BACKING ACCOUNTS    |    $19,270.00 |         $13,150.00 |            +$6,120.00 | [SOLVENT]|
+----------------------------------------------------------------------------------------------------+
```

- **No False Regression on Partial Spend:** Logging `$600` spend moves `60000` minor units from `reserved_minor` to `used_minor`; total funded progress `(reserved_minor + used_minor) / target_minor` remains steady while the `Used` layer fills cleanly.
- **Solvency Deficit Guard:** If withdrawals or updated statements push `Account_Balance(A) - Earmarked(A) < 0`, the row switches to alert red (`Over-Earmarked by -$X`) with inline actions to **`Trim Reserves`** or **`Inspect Account -> /accounts`**.
- **Empty / Loading / Error States:**
  - *No Pay Schedule:* Calendar defaults cleanly to Calendar Month with an inline **`Add Paycheck Schedule`** prompt to unlock Payday framing & Paycheck Bridge.
  - *Zero Bills / Zero Goals:* Shows detected recurring candidates (if any) or calm single-action empty cards (`+ Add First Recurring Bill`, `+ Create First Sinking Fund`).
  - *Mutation Sync:* All bill/pay-schedule/goal edits invalidate cached dashboard rollups synchronously so `/` and `/budget` reflect updated `Free-to-Use` and ghost overlays immediately.
