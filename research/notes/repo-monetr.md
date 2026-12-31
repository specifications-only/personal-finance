# monetr — Code-Grounded Research Note

- **Repo**: `monetr/monetr` | **License**: `FSL-1.1-MIT` (`LICENSE.md`, converts to MIT 2 years post-release)
- **Stack**: Go `1.27` (Echo v5, Bun ORM, `rrule-go`, `gofx`, `plaid-go/v51`, PASETO Ed25519) + React 19 / TypeScript 7 (Rsbuild, React Compiler, TanStack Query v5, TanStack Virtual, Wouter, Formik, Radix UI, Downshift; **zero charting libraries**) + PostgreSQL 17 (`go.mod`, `interface/package.json`).

## 1. Thesis & Core Paradigm

- **Bank-anchored, paycheck-driven virtual envelopes (Simple Bank "Free-to-Use" / Safe-to-Spend)**: Replaces monthly category caps and double-entry accounting with one checking-account question: *after setting aside exact per-paycheck contributions for every upcoming recurring bill and dated savings goal, how much of my bank-reported available balance is truly Free-to-Use right now?*
- **Zero-LLM local statistical automation**: Uses custom TF-IDF + DBSCAN + 4096-point FFT/IFFT (backed by AMD64 assembly kernels) + 2-of-3 behavioral majority voting to cluster merchants, discover recurring bills, suggest envelope links, and auto-assign charges.

## 2. Architecture & Sync/Runtime Model

- **Single embedded Go binary + Postgres-everything**: `monetr serve` embeds the built Rsbuild SPA via `//go:embed` (`server/ui/embed_ui.go`) and runs relational storage, job queuing, cron scheduling, and real-time pub/sub in PostgreSQL 17 (optional in-memory/Valkey cache; local FS/S3 storage; pluggable KMS: plaintext/AWS/Vault/OpenBao).
- **Transactional Postgres job queue** (`server/queue/postgres.go`): Workers (`numberOfWorkers = 4`, `maxAttempts = 5`, `attemptBackoff = 10s`, `jobTimeout = 2m`) claim jobs via `SELECT ... FOR UPDATE SKIP LOCKED`, deduplicate via FNV-32 signatures (`ON CONFLICT`), and support transactional `Enqueue` inside `RunInTransaction` (deep-cloning processor with `tx`).
- **Cron schedules** (`server/jobs/jobs.go`): `ProcessFundingSchedulesCron` (`0 0 * * * *`), `ProcessSpendingCron` (`0 30 * * * *`), `SyncPlaidCron` (`0 0 */12 * * *`), `SyncSimpleFinCron` (`0 47 * * * *`), `SyncLunchFlowCron` (`0 20 */6 * * *`), `RecoverStalledJobsCron` (`0 */15 * * * *`).
- **Real-time WebSocket progress & HTTP `QUERY`**: PG `LISTEN/NOTIFY` (`server/pubsub/`) streams OFX upload, SimpleFIN, and Lunch Flow sync statuses (`server/controller/transaction_uploads.go`). Forecasting uses REST + HTTP `QUERY` (`QUERY /forecast/next_funding`, `QUERY /forecast/spending`, `QUERY /forecast/initial`).

## 3. Data Model & Numeric Precision

| Entity (`server/models/`) | ULID Prefix | Key Fields & Invariants |
|---|---|---|
| `Account` / `Link` | `acct_` / `link_` | Tenant root & aggregator link (`Plaid`, `SimpleFIN`, `Lunch Flow`, `Manual`). |
| `BankAccount` | `bac_` | Institution-authoritative `AvailableBalance`, `CurrentBalance`, `LimitBalance` (`int64` minor units). |
| `FundingSchedule` | `fund_` | Payday RFC 5545 `RuleSet`, `ExcludeWeekends`, `WaitForDeposit`, `EstimatedDeposit`, `NextRecurrence` (shifted) & `NextRecurrenceOriginal` (unshifted anchor). |
| `Spending` | `spnd_` | Unified envelope: `SpendingTypeExpense` (required `RuleSet`) or `SpendingTypeGoal` (`RuleSet == nil`). Tracks `TargetAmount`, `CurrentAmount`, `UsedAmount`, `NextContributionAmount`, `IsBehind`, `IsPaused`, `LastSpentFrom`. |
| `Transaction` | `txn_` | Single nullable `SpendingId`, `SpendingAmount`, provider FKs (`PlaidTransactionId`, `PendingPlaidTransactionId`, `SimpleFinTransactionId`, `LunchFlowTransactionId`), `UploadIdentifier` (OFX `FITID`), `TransactionClusterId`, `TransactionRecurringId`. |
| `TransactionCluster` / `TransactionRecurring` | `tcl_` / `txrc_` | DBSCAN merchant clusters and FFT-detected recurring series (`RuleSet`, `Confidence`, `Direction`, `Ended`, `AutoMatched`, `AutoAssign`, soft-delete `DeletedAt`). |

- **Numeric precision & sign convention**:
  - **All monetary columns are `int64` minor currency units** (cents for USD)—zero floats in ledger/envelope math. Division truncates toward zero via integer `/` (`amountNeeded / max(1, numberOfContributions)`).
  - **Plaid sign convention**: `Amount > 0` = debit/expense; `Amount < 0` = credit/deposit (`Transaction.IsAddition()`, `server/models/transaction.go:98-100`).
- **Structural omissions**: Multi-tenant composite PKs `(account_id, bank_account_id, <id>)`; **no transaction splits** (single `SpendingId`), **no inter-account transfers** (`POST .../spending/transfer` only reallocates *within* one `BankAccount`), and **deposits cannot be assigned to envelopes** (`server/controller/transactions.go:332`).

## 4. Exact Algorithms & Formulas

### Live Free-to-Use Invariant (`server/repository/balances.go:31-73`)
Never persisted—computed via SQL CTE:
$$\text{Free} = \text{AvailableBalance} - \sum_{\text{expense}} \text{CurrentAmount} - \sum_{\text{goal}} \text{CurrentAmount}$$

### Partial Deduction & Progress (`server/models/transaction.go:105-167`, `spending.go:83-92`)
- Assigning debit `t` to `spending`: $\text{alloc} = \min(\text{spending.CurrentAmount}, t.\text{Amount})$; $\text{spending.CurrentAmount} -= \text{alloc}$; saved in `t.SpendingAmount` so underfunded excess overflows into Free-to-Use and unassignment refunds exact `*existing.SpendingAmount`.
- `GetProgressAmount()`: `CurrentAmount` for expenses; `CurrentAmount + UsedAmount` for goals (partial goal spending increments `UsedAmount` without regressing progress).

### Per-Paycheck Contribution & Late-Bill Guard (`server/models/spending.go:255-421`, `funding_schedule.go`)
1. Next two paydays $(f_1, f_2)$ via `GetNextTwoContributionDatesAfter` (shifts Sat `-1d` / Sun `-2d` to Friday when `ExcludeWeekends`, anchored to unshifted `NextRecurrenceOriginal`).
2. Count unpaid occurrences in $[t_{\text{now}}, f_1)$ (`eventsBeforeFirst`) and $[f_1, f_2)$ (`eventsBeforeSecond`), dropping occurrences $\le \text{GetRecurrenceSpentFrom}$ (snaps `LastSpentFrom` to chronologically closest occurrence).
3. **Late-bill guard (`GetIsLate`)**: If the most recent past occurrence $p$ is unpaid while its predecessor *was* paid, and $t_{\text{now}} - p < \text{next} - t_{\text{now}}$, add `lateEvents = 1` to `eventsBeforeFirst` so held cash isn't mistaken for surplus.
4. **Behind detection**: $\text{IsBehind} = (\text{eventsBeforeFirst} > 0) \land (\text{Target} \times \text{eventsBeforeFirst} > \text{progress})$.
5. **Two-branch contribution**:
   - **Due next pay period (`eventsBeforeSecond > 0`)**:
     $$\text{afterCur} = \max(0, \text{progress} - \text{Target} \cdot \text{eventsBeforeFirst}), \quad \text{need} = \text{Target} \cdot \text{eventsBeforeSecond}$$
     $$\text{NextContribution} = \text{need} - \min(\text{afterCur}, \text{need})$$
   - **Multi-paycheck sinking fund (`eventsBeforeSecond == 0`)**:
     $$\text{needed} = \max\bigl(0, \text{Target} - \max(0, \text{progress} - \text{Target} \cdot \text{lateEvents})\bigr)$$
     $$\text{NextContribution} = \left\lfloor \frac{\text{needed}}{\max(1, N_{\text{paydays}}(\text{now}, \text{dueDate}))} \right\rfloor$$

### Zero-LLM Merchant Clustering & FFT Recurrence Pipeline (`server/similar/`, `server/recurring/`)
1. **Tokenize & Sparse TF-IDF** (`tokenize.go`, `tfidf.go`): Concatenates `OriginalName` + `OriginalMerchantName`; strips numbers, vowel-less tokens, US states, length $\le 2$, and noise (`null`, `inc`, `merchant`, `name`, `us`, `check`); normalizes aliases (`amzn`/`amzncom` → `Amazon`, `youtubeprem` → `Youtube Premium`). Drops hapax words (`count == 1`), pads width to `VectorWidthAlignment = 32` (`calc.go:5`), computes `idf = log(docCount / (wc + 1))`, L2-normalizes, and sets 64-bit Bloom signature `1 << (index % 64)`.
2. **DBSCAN** (`dbscan.go`): `Epsilon = 0.5`, `MinNeighbors = 1`. Skips pairs with `(sigA & sigB) == 0` in O(1); computes squared Euclidean distance $\|a-b\|^2 = \|a\|^2 + \|b\|^2 - 2(a\cdot b)$ via `calc.SparseNeighbors32` (`sparse_neighbors_amd64.s`).
3. **FFT Recurrence** (`recurring.go`, `rule.go`): Splits debits/credits (`minimumNumberOfTransactions = 3`), trims before any gap $\ge 3\times$ median gap and $\ge 60$d, builds `FourierSize = 4096`-point complex time series (`paddingDays = 3`, `individualMagnitude = 1024`), runs `calc.FastFourierTransform` (`fourier_amd64.s`), evaluates 7 periods (`7`, `14`, `365.25/24`, `365.25/12`, `365.25/6`, `365.25/4`, `365.25`d). Gates: `periods >= 1.8`, `N >= 0.75*(periods+1)`, `|medianGap - P| <= tol*P` (`gapTolerance = 0.25`, `yearlyGapTolerance = 0.10`), `confidence = mag / (1024 * N) >= 0.6`. Isolates peak bin + mirror, runs `InverseFastFourierTransform`, and generates RRULE from last `12` txns—picking earliest day on period circle capped at `latestMonthDay = 28` (semi-monthly `15`d uses `semiMonthlyMajorityDays`, mapping month-end to `-1`).
4. **Auto-Match & Auto-Assign** (`recurring_jobs/`): 2-of-3 majority vote over last `3` debits links recurring series 1:1 to an Expense (`AutoMatched = true`). When `AutoAssign = true`, new txns dated $\ge \text{Midnight}(\text{CreatedAt})$ auto-deduct via `ProcessTransactionSpentFrom`.

## 5. UI & Display Paradigms

- **Zero charts anywhere**: No charting dependencies in `interface/package.json`; communicates via hero balances, color states, dual-layer bars, and narrative timelines.
- **Hero balance stack** (`BalanceFreeToUseAmount.tsx`): Checking/savings emphasize **Free-To-Use** (red when `< 0`), **Available**, and **Current**; credit cards hide Free-To-Use/Available and show **Current** + **Limit** only.
- **4-state Expense colors & 2-layer Goal bars** (`ExpenseItem.tsx`, `GoalItem.tsx`): Expenses color `$Current of $Target` green (`funded`), blue (`ahead`), red (`behind`), yellow (`overfunded`) without row progress bars. Goals stack green `(current + used) / target` with blue `used / target`.
- **Narrative Forecast Timelines** (`ExpenseTimeline.tsx`, `FundingTimeline.tsx`, `server/controller/forecast.go`): Chronological `<ol>` up to 12 months (default 90d) showing per-paycheck contributions, carried-forward negative Free-to-Use deficit, leftover estimate, and weekend shifts; `QUERY /forecast/initial` back-simulates mid-cycle starting balance.
- **Virtualized ledger + inline picker** (`TransactionItemSelectSpending.tsx`): Window-virtualized infinite scroll (`@tanstack/react-virtual`) with per-row Downshift combobox defaulting to `Free-To-Use`, showing envelope balances, lazy `"Suggested"` matches, and inline `"Create Expense"`.

## 6. Real-World Bank Quirks & Edge Cases

| Source | Sync & Dedup Mechanics | Quirks & Limits |
|---|---|---|
| **Plaid** (`sync_plaid.go`) | Cursor `/transactions/sync` (`10`-page cap); dual FKs (`PlaidTransactionId` + `PendingPlaidTransactionId`) cleanly link pending→posted & undelete briefly vanished pending txns (L335). | Recovers once (`maxNullCursorRestarts = 1`) on `TRANSACTIONS_SYNC_MUTATION_DURING_PAGINATION`; only uses `MerchantName` when `len(MerchantName) < len(Name)` (Domino's `"Mnuslindstrom"` quirk, L154-161). |
| **SimpleFIN** (`sync_simplefin.go`) | Matches `(SimpleFinId, ConnectionId)`; dedups on `simplefin_id` (incl. soft-deleted) + in-batch `seen` set; skips pending; inverts `amount *= -1`. | Insert-only (`TODO Handle updating transactions too!`). |
| **Lunch Flow** (`sync_lunch_flow.go`) | Dedupes on `lunch_flow_id`; inverts `amount *= -1`. | Insert-only (`TODO Handle updating transactions too!`). |
| **OFX / QFX** (`ofx/parse.go`, `process_ofx_upload.go`) | Custom SGML→XML tokenizer + IANA charset decoder + `1m` timeout; dedups strictly on `FITID` (`upload_identifier`); derives CC `LimitBalance = avail + (-ledger)` (L381-383). | Insert-only; coalesces `NAME`/`MEMO` for FI variance (NFCU vs. US Bank); no BofA-specific preset. |
| **CSV (WIP)** (`transaction_imports.go`) | Header-signature mapping reuse `sha256(join(sort(lower(headers)), ","))`; `PreviewCSVImport` works. | Final commit (`TransactionImportStatusPendingProcessing`) stubbed `// TODO Kick off processing` (L234). |

## 7. Failure Modes & Pitfalls to Prevent

- **OFX sign bug on non-DEBIT/CREDIT types** (`server/datasources/ofx/parse.go:142-160`): `ParseTransactionAmount` only forces sign for `TRNTYPE` `"DEBIT"` (`+Abs`) and `"CREDIT"` (`-Abs`); standard OFX outflow types (`POS`, `CHECK`, `ATM`, `FEE`, `PAYMENT`, `XFER`) hit `default: return amount, nil`, leaving negative OFX amounts negative—misclassified as **deposits** (`IsAddition() == true`).
- **OFX balance clobbering**: `syncBalances()` overwrites `CurrentBalance`/`AvailableBalance` without checking statement as-of timestamp—uploading an older file corrupts live balances.
- **Unreconciled amount edits & `LastSpentFrom` order bug** (`server/repository/transaction.go:654, 714-750`): (1) `ProcessTransactionSpentFrom` ignores edits changing `Transaction.Amount` without changing `SpendingId` (including Plaid pending→posted tip adjustments); (2) on unassign/change, `CalculateNextContribution` executes **before** rolling back `LastSpentFrom`, leaving a stale next contribution.
- **Unchecked negative Free-to-Use & `WaitForDeposit` clock bug**: `ProcessFundingSchedule` (`process_funding_schedules.go:275-282`) adds `NextContributionAmount` unconditionally even if bank sync lags payday; `GetRecentDepositTransactions` (`transaction.go:588`) uses wall-clock `time.Now().Add(-24h)` instead of `r.clock.Now()`.
- **Plaid null-cursor recovery misses deletions**: Resetting cursor to `nil` on `TRANSACTIONS_SYNC_MUTATION_DURING_PAGINATION` does not emit `removed` items (`deletesMayBeMissed: true`, `sync_plaid.go:774-797`); hitting the 10-page cap stops mid-sync (`exitedMidPagination`).
- **TF-IDF IDF bug & unimplemented rules**: `tfidf.go:230` computes `log(docCount / (totalWordCount + 1))` using total term occurrences rather than document frequency (can go negative for repeated words); `models.TransactionRule` is unimplemented (`calculate_transaction_clusters.go:151` logs placeholder).
- **Credit card budgeting blind spot**: Hiding Free-to-Use on credit cards with no CC payment reservation envelope or checking↔CC transfer pairing breaks daily credit-card-spend workflows.

## 8. Key Code Citations

| Area | Relative Repo Path | Key Symbols / Lines |
|---|---|---|
| Queue, cron & embed | `server/queue/postgres.go`, `server/jobs/jobs.go`, `server/ui/embed_ui.go` | `FOR UPDATE SKIP LOCKED`, `numberOfWorkers=4`, `maxAttempts=5`, `RegisterJobs` |
| Free-to-Use & envelope math | `server/repository/balances.go`, `server/models/spending.go`, `server/models/funding_schedule.go`, `server/models/transaction.go` | `GetBalances`, `calculateNextContribution`, `GetIsLate`, `GetRecurrenceSpentFrom`, `AddSpendingToTransaction` |
| Funding & spending jobs | `server/funding/funding_jobs/process_funding_schedules.go`, `server/spending/spending_jobs/process_spending.go`, `server/repository/transaction.go` | `ProcessFundingSchedule`, `ProcessSpending`, `ProcessTransactionSpentFrom` (L599-755) |
| Forecasting | `server/forecast/spending.go`, `server/controller/forecast.go` | `GetSpendingEventsBetween`, `getStartingAllocation`, 90d default / 12m max |
| Aggregators & OFX/CSV | `server/datasources/plaid/plaid_jobs/sync_plaid.go`, `server/datasources/simplefin/simplefin_jobs/sync_simplefin.go`, `server/datasources/lunch_flow/lunch_flow_jobs/sync_lunch_flow.go`, `server/datasources/ofx/parse.go`, `server/datasources/ofx/ofx_jobs/process_ofx_upload.go`, `server/controller/transaction_imports.go` | `maxNullCursorRestarts=1`, `ParseTransactionAmount` (L142), `syncBalances` (L381), `patchTransactionImport` (L234) |
| Clustering & FFT recurrence | `server/similar/tokenize.go`, `server/similar/tfidf.go`, `server/similar/dbscan.go`, `server/recurring/recurring.go`, `server/recurring/rule.go`, `server/internal/calc/fourier.go`, `server/internal/calc/calc.go` | `Tokenize`, `TFIDF.GetDocuments`, `DBSCAN` (`Epsilon=0.5`), `DetectRecurringTransactions`, `GenerateRuleSet` (`latestMonthDay=28`), `FourierSize=4096` |
| Auto-match & auto-assign | `server/recurring/recurring_jobs/match_recurring_transactions_to_spending.go`, `server/recurring/recurring_jobs/auto_assign_recurring_transactions.go`, `server/similar/similar_jobs/calculate_transaction_clusters.go` | 2-of-3 vote, `AutoAssignRecurringTransactions`, `TransactionRule` placeholder (L151) |
| UI displays | `interface/src/components/Layout/BalanceFreeToUseAmount.tsx`, `interface/src/components/expenses/ExpenseItem.tsx`, `interface/src/components/goals/GoalItem.tsx`, `interface/src/components/funding/FundingTimeline.tsx`, `interface/src/components/transactions/TransactionItemSelectSpending.tsx` | Hero Free-to-Use, 4-state colors, 2-layer goal bars, narrative timelines, inline picker |
