# Budget Board — Code-Grounded Distillation

- **Repo:** `teelur/budget-board` (AGPL-3.0)
- **Stack:** C# / ASP.NET Core (`.NET 11.0`, EF Core 11, PostgreSQL 16, Quartz.NET 4, ML.NET 6) + React 19 / TypeScript / Vite 8 / Mantine 9 + `@teelur/budget-board-ui` + Recharts 3 + React Query 5.

## 1. Thesis & Core Paradigm

Budget Board is a self-hosted **Mint-style monthly category budgeter** that fixes Mint's backward-looking static bars by fusing three capabilities onto a single-entry Postgres ledger: **(1) recurring-rule forecast overlays** rendered directly onto budget bars and day-of-month pacing curves, **(2) per-user local ML.NET auto-categorization** (stored in Postgres Large Objects) paired with ReDoS-safe deterministic rules, and **(3) a customizable dashboard featuring a Metric Formula DSL** supporting custom billing-cycle date windows.

- **Paradigm:** Explicit monthly category limits & income targets (NOT zero-based envelopes), with opt-in per-category cumulative rollovers (`RolloverStartMonth`), explicit unbudgeted-category surfacing, and account-linked savings/debt goals with optional compound interest / amortization math.

## 2. Architecture & Sync/Runtime Model

| Layer | Implementation & Concurrency Model |
| --- | --- |
| **Deployment Topology** | 3-container Docker Compose (`compose.yml`): Nginx reverse-proxy + React SPA (`:6253`), ASP.NET Core WebAPI (`:8080`), PostgreSQL 16. |
| **Scheduled Sync (`SyncBackgroundJob.cs`)** | Quartz.NET `[DisallowConcurrentExecution]` cron every `SYNC_INTERVAL_HOURS` (default 8h) executing `SyncService.SyncAsync`: refreshes & syncs SimpleFIN + LunchFlow → `CompleteEligibleGoalsAsync` → `RunSavedAutomaticRulesAsync` → stamps `LastSync`. |
| **Async CSV Queue (`TransactionImportWorker.cs`, `TransactionImportService.cs`)** | BackgroundService polling Postgres `TransactionImportJob` (`jsonb` payload, client UUID idempotency key) every 2s via `FOR UPDATE SKIP LOCKED`, 10-minute lease heartbeats, `BatchSize = 100` with per-row fallback (captures up to 10 errors). |
| **Security & Auth (`Program.cs`)** | ASP.NET Identity cookie auth + OIDC, per-IP/user rate limits, `OutboundTargetAllowlist` + `PublicNetworkHttpHandler` blocking SSRF/private IPs on SimpleFIN requests (`MaxResponseContentBufferSize = 32 MiB`), `StringSanitizationInterceptor`. |
| **Notifications (`NotificationActivityService.cs`)** | Captures before/after `BudgetSnapshot` around transaction writes/syncs/imports; emits `BudgetWarning` strictly on threshold crossing (`BudgetWarningThreshold`, default 80%) and `GoalReached` via in-app Inbox SSE, Discord, ntfy, or webhooks. |

## 3. Data Model & Numeric Precision

**Single-entry, account-centric ledger with signed amounts** (expenses negative, income positive), separate dated `Balance` snapshots, and explicit 1:1 transfer pairing (`TransactionLink`).

| Concern | Exact Representation & Invariants |
| --- | --- |
| **Numeric Precision** | C# `decimal` (128-bit base-10 floating point, 28–29 digits) mapped via Npgsql/EF Core (no `HasPrecision` truncation in `UserDataContext.cs`) to Postgres unbounded `numeric`. Goal amortization temporarily casts to `double` for `Math.Log`/`Math.Pow`; ML.NET casts `Amount` to `float`. Dates use `DateOnly`. |
| **Accounts & Balances** | `Account` (`Source`: `Manual`/`SimpleFIN`/`LunchFlow`, `HideTransactions`, `HideAccount`, `InterestRate`, soft `Deleted`); `Balance` (`AccountID`, `Date`, `Amount`, upserted per date). Manual account writes auto-create a `Balance` row for `tx.Date` (inheriting preceding balance) and shift all `b.Date >= tx.Date`; synced accounts ignore transaction edits for balances. |
| **Transactions & Flat Categories** | `Transaction` (`ID`, `SyncID`, `Amount`, `Date`, `Category`, `Subcategory`, `MerchantName`, `Notes`, `Source`, `Deleted`, `AccountID`, `RecurringRuleID`). Categories are **flat strings** (not FKs) to unify built-in defaults (`TransactionCategoriesConstants.cs`) with user `Category` rows; emojis live separately in `CategoryIcon`. Special categories: `Transfer`, `Hide from Budgets`. |
| **Splits (`TransactionService.cs:444`)** | No parent/child schema. Rejects linked transfers and `|split| >= |orig|`; subtracts split from original and inserts a sibling `Transaction` copying `SyncID`, `Date`, `MerchantName`, `Source`, `AccountID` (reusing `SyncID` blocks re-import). |
| **1:1 Transfers (`TransactionLink.cs`)** | Unique FKs on `SourceTransactionID` and `TargetTransactionID`. Enforces `a.Amount == -b.Amount` within `±dateWindowDays` (default ±3, clamped `[0, 365]`), unifies both rows to the **earlier date** and common category (default `Transfer`), clears `RecurringRuleID`, and adjusts manual balances for date shifts. |
| **Budgets, Goals, Rules & Widgets** | `Budget` (`Month`, `Category`, `Limit`, `RolloverStartMonth?`); `Goal` (`Amount > 0` savings vs `Amount == 0, InitialAmount < 0` debt, M:N `Accounts`); `RecurringRule` (JSONB `Cadence`, `AmountMode`: `Fixed`/`Automatic`); TPH `AutomaticRule`/`RuleParameter`; `SimpleFinAccount`/`LunchFlowAccount` decoupled via optional 1:1 `LinkedAccountId`; `WidgetSettings` (desktop 12-col + mobile 1-col + JSONB config). |

## 4. Exact Algorithms & Formulas

### Monthly Budget Hierarchy & Cumulative Rollover (`BudgetService.cs`)
- **Spend Rollup (`BuildCategorySpendMapAsync`):** Excludes `HideTransactions`, `Deleted != null`, and `Hide from Budgets`; attributes each transaction to **both** its parent `Category` and distinct `Subcategory`.
- **Parent/Child Invariants:** Parent `Limit >= sum(child limits)` enforced on update (throws if lowered below children sum; raising a child auto-expands or creates parent). Rollover is **mutually exclusive** between a parent and its children (`HasRolloverConflict`); a parent without rollover displays the sum of its children's rollovers on read.
- **Rollover Formula (`CalculateRollover`):** Walks budgeted months from `max(RolloverStartMonth, earliestBudgetMonth)` through `month - 1`, skipping unbudgeted months (both surpluses and deficits carry forward):
  ```text
  sign = IsIncomeCategory(cat) ? +1 : -1
  rollover(M) = Σ_{m ∈ [start, M-1] where budget(m) exists} (budget(m).Limit - spend(m) * sign)
  ```

### Recurring Rule Matching & Forecasting (`RecurringRuleService.cs`)
- **Forecast Amount (`GetForecastAmount`):** Returns `rule.Amount` when `Fixed` or `< 2` non-deleted matched transactions; otherwise exact **median** of matched transaction amounts.
- **Auto-Match (`IsTransactionMatch`):** Same `AccountID`, alphanumeric-normalized case-insensitive equality on `MerchantName`/`Category`/`Subcategory`, amount within `±20%` (`MatchAmountTolerance = 0.2M`, exact 0 if expected 0), and unambiguous greedy nearest-distance bipartite pairing (`GetPairedOccurrences`) within `±5 days` (`MatchDateWindowDays = 5`). Only links if **exactly 1** active rule matches.
- **Forecast (`ReadForecastAsync`):** Projects all occurrences in `[max(monthStart, today), monthEnd]` absent from `GetPairedOccurrences.Values`.

### Goal Amortization & Interest (`GoalService.cs`)
- Balance-weighted APR across linked accounts with non-zero balances: `r = (Σ interestRate_i * bal_i / Σ bal_i) / 12`.
- Given target `CompleteDate` (`n` months left, `r > 0`):
  - **Debt (`Amount == 0`):** `PMT = P * r * (1+r)^n / ((1+r)^n - 1)` where `P = |totalBalance|`.
  - **Savings (`Amount > 0`):** `PMT = r * (Target - B * (1+r)^n) / ((1+r)^n - 1)`.
- Given `MonthlyContribution` `C` (`r > 0`):
  - **Debt:** `n = ceil(ln((C/r) / (C/r - P)) / ln(1+r))`.
  - **Savings:** `n = ceil(ln((C + r*Target) / (C + r*B)) / ln(1+r))`.

### ML.NET Classifier & Deterministic Rules Engine
- **ML.NET (`AutomaticTransactionCategorizerHelper.cs`):** Per-user `SdcaNonCalibrated` multiclass trainer over `[OneHot(account), NormalizeText(lower, keepNumbers)→FeaturizeText(merchant_name), NormalizeBinning(amount)]` → label `subcategory ?? category`. Softmax probability `max(exp(s_i - max(s)) / Σ exp)` gated by `AutoCategorizerMinimumProbabilityPercentage / 100f` (default 70%). Serialized model ZIP stored in Postgres `pg_largeobject` (`ILargeObjectStore`).
- **Deterministic Rules (`AutomaticRuleConditionHandler.cs`, `AmountExpressionParser.cs`):** AND-ed conditions (`merchant`, `category`, `amount`, `date`, `account`) + sequential actions (`set` merchant/note/date/category/amount, `add`/`remove` tags, soft `delete`).
  - Regex safeguard: `RegexOptions.NonBacktracking`, `RegexMatchTimeout = 200ms`, `MaximumPatternLength = 256` (linear-time, ReDoS-proof).
  - Amount expression parser: recursive-descent `+ - * /` unary/parens over `decimal` with `amount` variable, `checked(...)` overflow detection, `MaximumExpressionLength = 256`, `MaximumTokenCount = 128`.

### Metric Formula DSL (`client/src/helpers/metricWidget.ts`)
- Parses `@source.metric(period_or_range, key=val...)` across 12 metrics (`transactions.sum/count/avg`, `budgets.total/spent/remaining/percent_used`, `goals.*`, `accounts.balance`).
- Supports named periods (`this_month`, `last_N_weeks/months/years`, `all_time`) and arbitrary calendar endpoints (`start=last_month:16,end=this_month:16`, `month[-2]:16`, `week[-1]:start`, day clamped to `daysInMonth`).

## 5. UI & Display Paradigms

| Surface | Key Mechanism & Visual Encoding |
| --- | --- |
| **Budgets Page** | Horizontal month-card strip (single/multi-month select, cash-flow badges, one-click Copy Previous, JSON template import/export); Income/Expense hierarchical `BudgetCard`s with **dual-layer progress bars** (`BudgetParentItem.tsx`: solid actual spend colored by warning threshold + **striped upcoming recurring forecast segment**), 4-line rollover tooltip (`This month + Rolled over - Spent = Left`), collapsed `UnbudgetedGroup` accordion + "No subcategory" row, sticky `BudgetSummaryCard`, slide-out `BudgetDetails` drawer (6-month lookback bar chart + average line + upcoming recurring list). |
| **Customizable Dashboard (`react-grid-layout`)** | 6 widgets on 12-col desktop / 1-col mobile grid: `AccountsWidget`, 3-tier `NetWorthWidget`, `TransactionTrendsWidget` (day 1–31 cumulative pacing vs last month + **dashed recurring-forecast tail**), `FlowsWidget` (5-layer Sankey: Income Sub → Income Parent → `Cash Available` → Expense Parent → Expense Sub + `Surplus`/`Deficit` routing), `UncategorizedTransactionsWidget` (15/page triage inbox + `BulkActionBar`), and `MetricWidget` (DSL KPI tile). |
| **Trends & Goals** | 8 chart tabs (multi-month pacing, two-ring inner-parent/outer-sub donut, Net Cash Flow, Sankey, Assets/Liabilities/Net Worth, Asset Values); Goal cards with global "Include Interest" toggle and inverted-Y debt payoff charts. |

## 6. Real-World Bank Quirks & Edge Cases

- **SimpleFIN (`SimpleFinService.cs`):** Lookback is `min(now - 1 month, oldest LastSync - 1 week)` capped at `MAX_SYNC_LOOKBACK_UNIX = 7689600` (89 days); optional per-account `SyncStartDate` and `ForceSyncLookbackMonths`. Deduplicates strictly by exact `Transaction.SyncID == transactionData.Id`.
- **SimpleFIN Pending Gap:** `QuerySimpleFinAccountDataAsync` **omits `pending=1`**, and `Transaction` has no `IsPending` flag. If a pending row ever arrives, it saves `TransactedAt` instead of `Posted`, never updates on posting if `SyncID` stays fixed, and duplicates if the bank rotates `SyncID` on posting.
- **LunchFlow (`LunchFlowService.cs`):** API-key polling against `/api/v1` (`/accounts`, `/transactions`, `/balance`), exact `SyncID` dedup.
- **CSV Import (`LoadCsv.tsx`, `transactionImport.ts`):** Client-side `PapaParse` (`header: true`, auto delimiter `, \t | ;`), supports single signed (+ Invert), split Income/Expense, or Debit/Credit type-indicator column, plus single-account override. **No OFX/QFX/QIF/PDF parsers and zero Bank of America presets:** BofA Checking CSVs (~6 preamble summary lines before header) fail `PapaParse(header: true)` unless manually stripped.
- **No Auto Transfer Linking:** Users manually pair via `TransactionLinkDialog` showing ±3-day opposite-amount candidates (`ReadTransactionLinkCandidatesAsync`).

## 7. Failure Modes & Pitfalls to Prevent

- **Goal Completion Date Algebra Bug (`GoalService.cs:417` vs `499`):** `EstimateGoalCompleteDate` computes `amountLeft = goal.Amount - goal.InitialAmount - totalBalance` instead of `goal.Amount - (totalBalance - goal.InitialAmount)` (double-subtracting `InitialAmount` when `ApplyExistingBalanceTowardsGoal = false`). Debt `Math.Log` formula at L436 also produces `NaN` when `monthlyContribution <= amountLeft * r`.
- **ML.NET Overwrites Explicit Categories & Loads LOB Per Row (`TransactionService.cs:78`, `AutomaticTransactionCategorizerService.cs:81`):** `CreateTransactionAsync` runs `AutoCategorizeTransactionAsync` unconditionally — even during `SplitTransactionAsync` and `ImportTransactionsAsync` when `Category` is already set — and fetches the full user graph + reads Postgres `pg_largeobject` + builds a new `PredictionEngine` on **every single row**.
- **Rules Timing Asymmetry (`SyncService.cs:86`):** Saved `AutomaticRule`s run in bulk after external bank sync, **not** after CSV import jobs finish.
- **Parent Budget Double-Add Bug (`BudgetService.cs:1088`):** `UpdateParentBudgetLimit` checks `if (parentBudget.Limit < parentBudget.Limit + childBudget.Limit)` (always true for positive child limits) and blindly adds `childBudget.Limit` instead of clamping to `sum(children)`.
- **Income Rollover Sign Inversion (`BudgetService.cs:1058`):** `Limit - (spend * +1)` makes income surplus negative rollover and income shortfall positive rollover.
- **Lossy Soft-Delete Restore (`TransactionService.cs:402`):** `DeleteTransactionsAsync` nulls `Category`/`Subcategory` and strips all tags, so `RestoreTransactionsAsync` restores uncategorized, untagged rows.
- **Unconsumed CSV Duplicate Matches (`client/src/helpers/transactionImport.ts:171`):** `candidates?.find(...)` never removes matched existing rows, so two legitimate identical same-day charges both collide against one existing transaction.
- **Culture-Dependent Amount Parse (`SimpleFinService.cs:784`):** `decimal.Parse(transactionData.Amount)` omits `CultureInfo.InvariantCulture` (breaks under comma-decimal locales). Also `metricWidget.ts:614` rejects custom `start=/end=` ranges on `@budgets`/`@goals`/`@accounts`.

## 8. Key Code Citations

| Repo-Relative Path | Grounded Role |
| --- | --- |
| `server/BudgetBoard.Database/Data/UserDataContext.cs` | EF Core context, JSONB configs, Npgsql unbounded `decimal` mapping |
| `server/BudgetBoard.Database/Models/Transaction.cs` | Core single-entry transaction entity (`decimal Amount`, `DateOnly Date`, flat categories) |
| `server/BudgetBoard.Database/Models/Account.cs` | Account entity (`Source`, `InterestRate`, `HideTransactions`, `HideAccount`) |
| `server/BudgetBoard.Database/Models/Balance.cs` | Dated balance snapshot entity |
| `server/BudgetBoard.Database/Models/Budget.cs` | Monthly budget entity (`Month`, `Category`, `Limit`, `RolloverStartMonth`) |
| `server/BudgetBoard.Database/Models/Goal.cs` | Dual-mode savings/debt goal entity (`Amount`, `InitialAmount`, `CompleteDate`, `MonthlyContribution`) |
| `server/BudgetBoard.Database/Models/TransactionLink.cs` | Strict 1:1 transfer link join entity |
| `server/BudgetBoard.Database/Models/RecurringRule.cs` | Recurring bill/income rule entity with JSONB `Cadence` |
| `server/BudgetBoard.Service/BudgetService.cs` | Parent/child invariants, `BuildCategorySpendMapAsync`, `CalculateRollover`, `UpdateParentBudgetLimit` |
| `server/BudgetBoard.Service/GoalService.cs` | Savings/debt amortization (`EstimateGoalCompleteDate` L417 bug, `EstimateGoalMonthlyContribution`) |
| `server/BudgetBoard.Service/Helpers/GoalProgressHelpers.cs` | Effective goal target & percent-complete calculation |
| `server/BudgetBoard.Service/RecurringRuleService.cs` | `±5d`/`±20%` auto-match, greedy bipartite `GetPairedOccurrences`, median amount, `ReadForecastAsync` |
| `server/BudgetBoard.Service/Helpers/RecurringRuleOccurrenceCalculator.cs` | `Interval` / `PerUnit` cadence occurrence expansion |
| `server/BudgetBoard.Service/TransactionService.cs` | Manual balance propagation, sibling `SplitTransactionAsync`, 1:1 `LinkTransactionsAsync`, `ImportTransactionsAsync` |
| `server/BudgetBoard.Service/TransactionImportService.cs` | Async CSV job chunking (`BatchSize = 100`) & per-row error fallback |
| `server/BudgetBoard.WebAPI/Jobs/TransactionImportWorker.cs` | Postgres `FOR UPDATE SKIP LOCKED` import queue worker |
| `server/BudgetBoard.WebAPI/Jobs/SyncBackgroundJob.cs` | Quartz.NET `[DisallowConcurrentExecution]` periodic sync job |
| `server/BudgetBoard.Service/SyncService.cs` | Sync orchestration: SimpleFIN + LunchFlow → Goals → AutomaticRules |
| `server/BudgetBoard.Service/SimpleFinService.cs` | SimpleFIN client, 89-day `MAX_SYNC_LOOKBACK_UNIX`, `SyncID` dedup, culture-sensitive parse L784 |
| `server/BudgetBoard.Service/LunchFlowService.cs` | LunchFlow API v1 account/transaction/balance sync |
| `server/BudgetBoard.Service/Helpers/OutboundTargetAllowlist.cs` | SSRF host allowlist for external sync requests |
| `server/BudgetBoard.Service/Helpers/PublicNetworkHttpHandler.cs` | Private-IP blocking HTTP handler |
| `server/BudgetBoard.Service/NotificationActivityService.cs` | Before/after `BudgetSnapshot` threshold-crossing alert dispatcher |
| `server/BudgetBoard.Service/AutomaticTransactionCategorizerService.cs` | Per-user ML.NET training, Postgres LOB storage, threshold-gated prediction |
| `server/BudgetBoard.Service/Helpers/AutomaticTransactionCategorizerHelper.cs` | `SdcaNonCalibrated` pipeline (`OneHot`, `FeaturizeText`, `NormalizeBinning`) & softmax |
| `server/BudgetBoard.Service/AutomaticRuleService.cs` | Deterministic rules orchestration |
| `server/BudgetBoard.Service/Helpers/AutomaticRuleConditionHandler.cs` | ReDoS-safe `RegexOptions.NonBacktracking` (200ms timeout, 256-char cap) & condition filters |
| `server/BudgetBoard.Service/Helpers/AutomaticRuleActionHandler.cs` | Rule mutation actions (category, merchant, tags, amount expressions, soft delete) |
| `server/BudgetBoard.Service/Helpers/AmountExpressionParser.cs` | Checked recursive-descent `decimal` arithmetic parser (256 chars, 128 tokens) |
| `server/BudgetBoard.Service/Models/TransactionCategoriesConstants.cs` | Built-in category taxonomy + `Transfer` / `Hide from Budgets` constants |
| `client/src/helpers/metricWidget.ts` | Metric Formula DSL parser & calendar billing-window resolver |
| `client/src/helpers/transactionImport.ts` | Client-side CSV duplicate hash matcher |
| `client/src/app/Authorized/PageContent/Transactions/TransactionsHeader/ImportTransactionsModal/LoadCsv/LoadCsv.tsx` | `PapaParse` CSV ingestion entry (`header: true`) |
| `client/src/app/Authorized/PageContent/Budgets/BudgetsContent/BudgetsGroup/BudgetCard/BudgetParentItem/BudgetParentItem.tsx` | Dual-layer actual + striped recurring-forecast progress bar |
| `client/src/components/Charts/TransactionTrendsChart/TransactionTrendsChart.tsx` | Day-of-month cumulative spending pacing curve with dashed forecast tail |
| `client/src/components/Charts/FlowsChart/FlowsChart.tsx` | 5-layer income-to-expense Sankey cash-flow chart |
