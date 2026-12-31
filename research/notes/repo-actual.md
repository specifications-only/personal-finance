# Actual Budget — Code-Grounded Distillation

- **Repo:** `actualbudget/actual` (MIT; `packages/loot-core/package.json` ISC)
- **Stack:** TypeScript monorepo (Yarn 4, Node >=22.18), React 19 + Redux Toolkit + TanStack Query + Recharts 3 + Vite 8 (`packages/desktop-client`), local SQLite (`@sqlite.org/sqlite-wasm` on OPFS / `better-sqlite3`), Express sync & bank-proxy server (`packages/sync-server`), Protobuf + HLC CRDT (`packages/crdt`), Electron (`packages/desktop-electron`), Capacitor 8 (`packages/mobile-client`).

## 1. Thesis & Core Paradigm

Actual Budget models personal finance as a **local-first SQLite ledger driving an in-memory reactive spreadsheet DAG**. Every client holds the full database locally, syncs cell-level Last-Write-Wins CRDT deltas through an opaque (optionally AES-256-GCM E2EE) sync server, and evaluates all monthly budgets, rollovers, and "To Budget" pools via topologically sorted spreadsheet cells cached in SQLite.

- **Dual Budget Modes** (`budgetType` preference, default `'envelope'`):
  - **Envelope (Zero-Based):** Allocate available cash to expense envelopes (`zero_budgets`, `zero_budget_months`). Positive leftovers always roll over; overspending resets to `$0` and deducts from next month's `To Budget` unless per-category `carryover = 1`.
  - **Tracking (Income vs. Expense):** Budgets both income and expense categories independently (`reflect_budgets`); no global `To Budget` pool; balances roll over only when `carryover = 1`.

## 2. Architecture & Sync/Runtime Model

| Component | Runtime & Storage Mechanism |
| --- | --- |
| **Client Engine (`packages/loot-core`)** | Runs inside a browser Web Worker (`backend-worker.ts`, multi-tab coordinated by `browser-server/coordinator.ts`) or Node/Electron process, communicating with React UI over RPC (`platform/client/connection/`). |
| **Local SQLite** | Web: `@sqlite.org/sqlite-wasm` on OPFS (`engine.wasm.ts`, requires `COOP: same-origin` + `COEP: require-corp` headers), fallback `memory-idb` or legacy `sql.js` + `absurd-sql`. Electron/Node: native `better-sqlite3` (`index.electron.ts`) isolating derived spreadsheet cache in sibling `cache.sqlite`. |
| **CRDT & HLC Sync (`packages/crdt`, `server/sync/`)** | Every DB mutation emits `{dataset, row, column, value}` stamped with a 46-char collatable Hybrid Logical Clock (`ISO8601-COUNTER_HEX-NODE_ID`, `MAX_COUNTER = 0xFFFF`, `maxDrift = 5 min`, `timestamp.ts`), folded via MurmurHash v3 XOR into a pruned **base-3 Merkle trie** over minute buckets (`merkle.ts`, `prune(trie, n=2)`). Unknown future tables/columns defer to `messages_pending`. |
| **Sync & Bank-Proxy Server (`packages/sync-server`)** | Lightweight Express server storing Protobuf `messages_binary` + `messages_merkles` (`sync-simple.ts`), optional AES-256-GCM client-side E2EE (`encoder.ts`), password/OIDC/API-key auth, and SSRF-protected bank proxies (`/simplefin`, `/gocardless`, `/enablebanking`, `/pluggyai`, `/akahu`). |
| **Query & Reactive DAG** | Domain reads compile via **ActualQL (AQL)** (`server/aql/`) against SQLite views; CRDT sync listeners invoke `triggerBudgetChanges` (`server/budget/base.ts`) to invalidate and topologically recompute `Spreadsheet` cells (`server/spreadsheet/spreadsheet.ts`). |

## 3. Data Model & Numeric Precision

**Single-entry account ledger with linked mirror transfers and sparse monthly budget rows** (NOT double-entry). Soft deletes everywhere (`tombstone INTEGER DEFAULT 0`) allow idempotent CRDT replication.

| Concern | Exact Representation & Invariants |
| --- | --- |
| **Monetary Precision** | `INTEGER` minor units (`IntegerAmount` in `shared/util.ts`), **always 2 implied decimals regardless of currency** (`¥1,500` stored as `150000`). Enforced by `safeNumber()` at `±MAX_SAFE_NUMBER = ±(2**51 - 1)` — intentionally 2 bits below `Number.MAX_SAFE_INTEGER` so float display division `N / 100` never loses precision. |
| **Dates & Months** | SQLite stores dates as `YYYYMMDD` integers (`db.toDateRepr`) and budget months as `YYYYMM` integers; AQL/JS boundary converts to `YYYY-MM-DD` / `YYYY-MM`. |
| **Accounts** | `accounts` (`offbudget = 0` feeds envelope budgets; `offbudget = 1` tracks investments/loans outside budget; `account_sync_source`, `last_reconciled`, `last_sync`, `account_group_id`). |
| **Transactions & Splits** | `transactions` (`acct`, `category`, `amount`, `description` [payee ID], `imported_description`, `financial_id` [`imported_id`], `transferred_id`, `isParent`, `isChild`, `parent_id`, `cleared`, `reconciled`, `raw_synced_data`). Views (`v_transactions_internal`, `v_transactions_internal_alive`, `v_transactions`) force parent `category = NULL`, hide children of tombstoned parents, and resolve merges via `payee_mapping` / `category_mapping` without rewriting history. |
| **Transfers (`transfer.ts`)** | Assigning a transfer payee (`payees.transfer_acct != NULL`) creates/updates/deletes a mirror row with `-amount` and cross-linked `transfer_id`. `clearCategory` strips `category` when `fromOffBudget === toOffBudget`, **preserving category** on transfers crossing the on-budget/off-budget boundary. Split parents cannot be transfers (child rows must carry transfers). |
| **Budgets, Rules & Schedules** | `zero_budgets` / `reflect_budgets` (`id = YYYYMM-<catId>`, `month`, `category`, `amount`, `carryover`, `goal`, `long_goal`), `zero_budget_months` (`id = YYYY-MM`, `buffered`). `schedules` back directly onto a `rules` row; `v_schedules` extracts `_payee`, `_account`, `_amount`, `_date` via `json_extract`. |

## 4. Exact Algorithms & Formulas

### Budget Horizon & Cold Seeding (`server/budget/base.ts`)
- Materializes sheets `budgetYYYYMM` from `subMonths(earliestTxOrNow, 3)` through `max(now + 12, min(latestAllocated + 3, now + 60))` (`MIN_MONTHS_AHEAD = 12`, `MONTHS_AFTER_LATEST_ALLOCATION = 3`, `MAX_MONTHS_AHEAD = 60`).
- Cold builds seed all `sum-amount-<catId>` cells via one grouped SQL scan (`getSumAmountsByMonth`: `GROUP BY t.category, t.date / 100 WHERE a.offbudget = 0`) instead of `N_cats × N_months` queries.

### Envelope & Tracking Formulas (`server/budget/envelope.ts`, `tracking.ts`)
```text
// Envelope mode (spent is negative for outflows; total-budgeted cell is stored NEGATED)
leftover(M, c)         = budgeted(M, c) + spent(M, c) + (carryover(M-1, c) ? leftover(M-1, c) : max(0, leftover(M-1, c)))
last-month-overspent(M)= Σ_{c: !carryover(M-1, c)} min(0, leftover(M-1, c))
total-budgeted(M)      = -Σ_{expense groups} group-budget(M, g)
buffered-auto(M)       = Σ_{income c: carryover(M, c)} sum-amount(M, c)
buffered-selected(M)   = buffered(M) !== 0 ? buffered(M) : buffered-auto(M)
from-last-month(M)     = to-budget(M-1) + buffered-selected(M-1)
available-funds(M)     = total-income(M) + from-last-month(M)
to-budget(M)           = available-funds(M) + last-month-overspent(M) + total-budgeted(M) - buffered-selected(M)

// Tracking mode (reflect_budgets; total-budgeted cell is POSITIVE)
leftover(M, c)         = (is_income ? budgeted - sumAmount : budgeted + sumAmount) + (carryover(M-1, c) ? leftover(M-1, c) : 0)
total-saved(M)         = total-budget-income(M) - total-budgeted(M)
real-saved(M)          = total-income(M) - (-total-spent(M))
```

### Templates, Cleanup Sweeps & Integer-Cent Rounding
- **Goal Templates (`goal-template.pegjs`, `goal-template.ts`, `schedule-template.ts`):** Supports `simple` (cap/hold/per-week/per-day), `percentage`, `periodic`, `by`/`spend` sinking funds, `schedule` (accumulating fractional monthly reserves tied to `@rschedule` recurring rules), `average`/`weeklyAverage`/`copy`, numeric priority tiers (`#template-1..N`), and proportional `distributeRemainder`.
- **Cleanup Sweeps (`cleanup-template.ts`):** Executes from persisted `categories.cleanup_def` JSON (`source`/`sink`/`overspend` per `cleanup_groups` or global); covers non-carryover overspent categories first, then splits leftover cents via **largest-remainder rounding** (`distributeByWeight`: floor shares, sort fractional remainders desc with index tie-break, add `+1` cent until exact sum).

### Three-Pass Deduplication (`matchTransactions` / `reconcileTransactions`, `server/accounts/sync.ts`)
1. Normalize + execute `runRules` **before** matching so payee renames participate in matching.
2. **Pass 1 (Exact `imported_id`):** Query `imported_id = ? AND account = ?` in `v_transactions` (when `reimportDeleted` [default `true`]) or `v_transactions_internal` (includes tombstones when `reimportDeleted = false`). Tracks `exactMatchedParentIds` to prevent fuzzy collisions with split children.
3. **Pass 2 (High-Fidelity Fuzzy):** Exact `amount`, same `account`, `date ∈ [d-7, d+7]`, **same `payee`**, sorted by `compareFuzzyMatchCandidates` (nearest date distance; tie-break prefers candidate with `imported_id == null`). `strictIdChecking = true` (file imports) rejects pairs with distinct non-null `imported_id`s; `strictIdChecking = false` (bank sync) permits matching across aggregator pending→posted ID rotations.
4. **Pass 3 (Low-Fidelity Fuzzy):** Same ±7-day exact-amount candidate pool, **any payee**, excluding `hasMatched` and `exactMatchedParentIds`.
5. **Merge Guard:** Reconciled (`reconciled = 1`) rows are never overwritten; otherwise user-edited fields win (`existing.payee || trans.payee`, `existing.category || trans.category`, `existing.notes || trans.notes`), `cleared` promotes to `true`, and parent `cleared`/`date` updates propagate to split children.

### Three-Stage Deterministic Rules & "3-of-5" Learner (`rule-utils.ts`, `transaction-rules.ts`)
- **Zero AI/ML.** Stages run `pre` → `null` → `post`. Within each stage, `rankRules` executes **least specific to most specific** so specific rules win last: operator scores (`is`/`isNot`: 10, `oneOf`/`notOneOf`: 9, `isapprox`/`isbetween`: 5, `gt`/`gte`/`lt`/`lte`: 1, `contains`/`matches`/`hasTags`/`onBudget`: 0), `×2` bonus if every condition is exact/set/approx, tie-broken by rule UUID.
- `isapprox` tolerances: `±2 days` for dates (`condition.ts:302`), `Math.round(Math.abs(n) * 0.075)` (±7.5%) for amounts (`shared/rules.ts:240`).
- In-memory indexes (`RuleIndexer`): `firstcharIndexer` (first char of `imported_payee`) + `payeeIndexer` (`payee` ID). Actions support Handlebars templates, HyperFormula (`BALANCE_OF("Acct")`), and cumulative-rounding `%` splits.
- **Category Learning (`getProbableCategory` / `updateCategoryRules`):** For payees with `learn_categories = 1`, scans the 5 most recent transactions within `[oldest - 180d, today + 180d]`; if any category occurs `>= 3` times, writes a visible default-stage rule.

## 5. UI & Display Paradigms

| Surface | Key Mechanism & Visual Encoding |
| --- | --- |
| **Multi-Month Budget Table** | `DynamicBudgetTable.tsx` displays 1–6 months side-by-side based on viewport width; sticky collapsible category groups; inline math-evaluating inputs; `GoalProgressRing.tsx` renders **only on underfunded rows** (disappears at 100%); `CarryoverIndicator` arrow; cover/transfer actions append timestamped audit entries to `budget-YYYY-MM` notes (`actions.ts`). |
| **Envelope vs Tracking Header** | Envelope (`BudgetSummary.tsx`): clickable `To Budget` hero figure with `Transfer`/`Cover`/`Hold for next month` popovers. Tracking: SVG circular `PieProgress` dials for Income/Expense + Projected vs Actual `Saved`. |
| **14-Widget Multi-Page Dashboard** | Persisted in `dashboard_pages`/`dashboard` (`react-grid-layout` + Recharts 3): **Spending Pacing** (day 1–28+ cumulative `AreaChart` vs prior month/budget/avg), **Budget Analysis** (budgeted vs spent vs balance), **Calendar Heatmap** (7-col daily spend grid), **Balance Forecast** (schedule-driven projection), **Net Worth** (trend/stacked), **Cash Flow**, **Sankey Flow**, **Age of Money** (FIFO cash age), **FIRE Crossover** (SWR vs Hampel/median/mean spend), **Monte Carlo Simulator** (multi-pot, progressive tax, Guyton-Klinger/Kitces/Bengen), **Custom Reports** (7 chart types), **Summary** & **HyperFormula KPI Cards** (`reports/reports/Formula.tsx`). |

## 6. Real-World Bank Quirks & Edge Cases

- **Bank of America OFX/QFX (`ofx2json.ts`, `mocks/files/data.ofx`):** Actual's own test fixtures are anonymized BofA QFX files (`OFXSGML` v102, `ENCODING:USASCII`, `CHARSET:1252`, `<INTU.BID>6526`). Handled via: (a) ASCII header peek selecting `windows-1252`/`iso-8859-1` (`decodeOfxBytes`), (b) stripping dots inside tag names (`.replace(/\.(?=[^<>]*>)/g, '')`) for `<INTU.BID>`, (c) synthesizing SGML closing tags (`sgml2Xml`), (d) parsing `(30.00)` negatives and comma decimals (`parseOfxAmount`), and (e) `pre`-stage rules cleaning truncated 32-char `<NAME>` / `DES:... ID:...` strings.
- **SimpleFIN Bridge (`app-simplefin.ts`):** Requests `pending=1`; classifies pending via `trans.pending ?? trans.posted === 0` (`transacted_at` for pending, `posted` for booked); manually follows up to 5 redirects validating every hop against SSRF (`assertUrlAllowed`, stripping `Authorization` cross-origin); 89-day sync cap (`getAccountSyncStartDate`).
- **Hash-Tag Escaping (`sync.ts:575`):** Bank sync escapes `#` → `##` in imported `notes` so raw bank strings like `STORE #1234` do not spawn bogus `#1234` tags.
- **EU Aggregators (`app-gocardless/banks/`, `app-enablebanking/banks/`):** 45+ per-bank normalizers handling inconsistent booking/value dates, creditor/debtor swaps, and sign quirks; CAMT.053 XML honors declared header encoding; per-account `custom-sync-mapping.ts` splits field mappings for `payment` vs `deposit`.
- **No Auto Cross-Account Transfer Dedup:** Relies on rules setting a transfer payee so `transfer.ts` inserts the mirror row, which Pass 2/3 fuzzy matching merges when the second account imports.

## 7. Failure Modes & Pitfalls to Prevent

- **SimpleFIN Adapter Bugs (`app-simplefin.ts:390-392`):** Hardcodes `currency: 'USD'` on all transactions, assigns `newTrans.valueDate = newTrans.bookingDate` (both undefined), and throws if a pending transaction omits `transacted_at` (`dateToUse === undefined`).
- **Default `reimportDeleted = true` (`sync.ts:751`):** Unless per-account `sync-reimport-deleted-<acct>` is set to `false`, deleting a synced transaction causes the next sync to re-import it.
- **Manual vs Auto Buffer Precedence (`envelope.ts:171`):** Any non-zero manual `buffered` value completely overrides `buffered-auto` rather than summing with it.
- **CRDT Merkle Pruning & Clock Drift (`merkle.ts:99`, `timestamp.ts:199`):** Lossy base-3 pruning (`prune(trie, 2)`) can require multiple round-trips to converge older out-of-order writes; HLC rejects peers drifting `> 5 minutes` (`ClockDriftError`).
- **Single-User Over-Engineering Trap:** CRDT tombstones, `payee_mapping`/`category_mapping` indirection, OPFS WASM SQLite worker + COOP/COEP headers, dual `notes`/`ui` template parsers, and dual budget engines add heavy complexity unnecessary outside multi-device E2EE browser sync.

## 8. Key Code Citations

| Repo-Relative Path | Grounded Role |
| --- | --- |
| `packages/loot-core/src/server/sql/init.sql` | Base SQLite tables (`transactions`, `accounts`, `categories`, `messages_crdt`, `category_mapping`) |
| `packages/loot-core/src/server/aql/schema/index.ts` | AQL schema & SQLite views (`v_transactions_internal_alive`, `v_transactions`, `v_schedules`, `v_payees`) |
| `packages/loot-core/src/shared/util.ts` | `MAX_SAFE_NUMBER = 2**51 - 1`, `safeNumber`, `amountToInteger`, `looselyParseAmount` |
| `packages/crdt/src/crdt/timestamp.ts` | 46-char HLC `Timestamp`, 5-min `maxDrift`, `ClockDriftError`, `MAX_COUNTER = 0xFFFF` |
| `packages/crdt/src/crdt/merkle.ts` | Base-3 minute-bucket Merkle trie (`insert`, `diff`, lossy `prune(trie, 2)`) |
| `packages/loot-core/src/server/sync/encoder.ts` | Client-side AES-256-GCM E2EE message encoding |
| `packages/sync-server/src/sync-simple.ts` | Server-side opaque Protobuf `messages_binary` + `messages_merkles` store |
| `packages/loot-core/src/server/spreadsheet/spreadsheet.ts` | Topological reactive spreadsheet DAG engine |
| `packages/loot-core/src/server/budget/base.ts` | Horizon bounds (`-3..+12..+60m`), cold-load `getSumAmountsByMonth`, `triggerBudgetChanges` |
| `packages/loot-core/src/server/budget/envelope.ts` | Zero-based envelope cell formulas (`leftover`, negated `total-budgeted`, `to-budget`, `buffered-selected`) |
| `packages/loot-core/src/server/budget/tracking.ts` | Tracking budget mode formulas (`reflect_budgets`, `total-saved`, `real-saved`) |
| `packages/loot-core/src/server/budget/actions.ts` | Budget transfer/cover actions + monthly audit-note logging |
| `packages/loot-core/src/server/budget/goal-template.pegjs` | Peggy grammar for `#template` / `#goal` funding directives |
| `packages/loot-core/src/server/budget/goal-template.ts` | Priority-tier template evaluation & `distributeRemainder` |
| `packages/loot-core/src/server/budget/schedule-template.ts` | Sinking-fund reserve math tied to recurring schedules |
| `packages/loot-core/src/server/budget/cleanup-template.ts` | `categories.cleanup_def` execution & `distributeByWeight` largest-remainder rounding |
| `packages/loot-core/src/server/accounts/sync.ts` | 3-pass `matchTransactions`, `compareFuzzyMatchCandidates`, `reconcileTransactions`, `#`→`##` escaping |
| `packages/loot-core/src/server/transactions/transfer.ts` | Linked mirror transfer lifecycle & on/off-budget `clearCategory` rule |
| `packages/loot-core/src/server/transactions/import/parse-file.ts` | CSV/TSV/XLSX/OFX/QFX/QIF/CAMT.053 parser entry & `parseOfxAmount` |
| `packages/loot-core/src/server/transactions/import/ofx2json.ts` | BofA SGML-to-XML fixer (`sgml2Xml`, dotted tag strip, `decodeOfxBytes` CP-1252) |
| `packages/sync-server/src/app-simplefin/app-simplefin.ts` | SimpleFIN proxy, SSRF redirect loop, `pending ?? posted === 0` classification |
| `packages/loot-core/src/server/rules/rule-utils.ts` | `OP_SCORES`, `computeScore`, `rankRules` specificity ordering |
| `packages/loot-core/src/server/rules/condition.ts` | Condition evaluator (`±2d` `isapprox` date, tags, `@rschedule` recurrence) |
| `packages/loot-core/src/shared/rules.ts` | Shared rule operators & `getApproxNumberThreshold` (±7.5%) |
| `packages/loot-core/src/server/rules/rule-indexer.ts` | In-memory `RuleIndexer` (`firstchar` / `payee`) |
| `packages/loot-core/src/server/transactions/transaction-rules.ts` | `runRules`, `updatePayeeRenameRule`, `getProbableCategory` / `updateCategoryRules` (3-of-5) |
| `packages/desktop-client/src/components/budget/DynamicBudgetTable.tsx` | Responsive 1–6 month side-by-side budget grid |
| `packages/desktop-client/src/components/budget/GoalProgressRing.tsx` | Underfunded-only pie-wedge goal indicator |
| `packages/desktop-client/src/components/reports/reports/Spending.tsx` | Day-of-month cumulative spending pacing report |
| `packages/desktop-client/src/components/reports/reports/Formula.tsx` | HyperFormula multi-query KPI card report |
