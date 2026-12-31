# Firefly III — Code-Grounded Research Note

- **Repo**: `firefly-iii/firefly-iii` (inspected at `v6.7.24`) | **License**: AGPL-3.0-or-later (`composer.json`)
- **Stack**: PHP `>=8.5`, Laravel 13, `ext-bcmath` (`bcscale(12)`), MySQL/MariaDB/PostgreSQL/SQLite/SQL Server, optional Redis, Laravel Passport OAuth2, `league/fractal`, `gdbots/query-parser`, `symfony/expression-language`; hybrid UI: Blade + AdminLTE 4 + Bootstrap 5 + Tailwind 4 + `@alpinejs/csp` + Chart.js 4 + `chartjs-chart-sankey` + FullCalendar 7 + Leaflet (`resources/assets/v3/package.json`) plus legacy `public/v1/js/ff/*` jQuery scripts.

## 1. Thesis & Core Paradigm

- **Privacy-first, strictly deterministic double-entry personal ledger ("No AI, no cloud")**: Every economic event enforces balanced opposing legs (`-amount` source, `+amount` destination), modeling every merchant/employer as a first-class Expense/Revenue account.
- **Orthogonal spending limits, not cash envelopes**: Decouples **Budgets** (dated spending caps on withdrawals only), **Categories** (unbounded taxonomy on all txn types), **Tags** (M:N ad-hoc + optional geo-coords), **Piggy Banks** (virtual goal reservations over real accounts), **Bills/Subscriptions** (rule-matched recurring expense detectors), and **Recurrences** (active transaction generators).
- **Decoupled ingestion ecosystem**: Core ships zero bank parsers; external importers (e.g., `firefly-iii/data-importer`) write over REST API v1 via a two-phase batch protocol.

## 2. Architecture & Sync/Runtime Model

- **Monolithic Laravel 13 web + REST API v1**: Web controllers (`routes/web.php`) render Blade views; modern v3 pages (`resources/assets/v3/js/pages/`) call `/api/v1/*` (`routes/api.php`, Passport OAuth2/PATs) serialized via `league/fractal`. Multi-user isolation scopes queries by `User` + `UserGroup` (`app/Enums/UserRoleEnum.php`).
- **Write path**: All creates route through `TransactionGroupFactory` → `TransactionJournalFactory` → `TransactionFactory`, enforcing the legal source/dest matrix (`app/Validation/AccountValidator.php`, `config/firefly.php` `source_dests`).
- **Event-driven post-write pipeline** (`app/Listeners/Model/TransactionGroup/SupportsGroupProcessingTrait.php`): `CreatedSingleTransactionGroup` / `UpdatedSingleTransactionGroup` / `DestroyedSingleTransactionGroup` invoke listeners (`ProcessesNewTransactionGroup`, etc.) running: (1) `SearchRuleEngine` per journal, (2) `CreditRecalculateService`, (3) HMAC-SHA3-256 webhook queuing (`StandardWebhookSender`), (4) surgical `period_statistics` invalidation, and (5) running balance updates (`AccountBalanceCalculator`).
- **Two-phase batch import protocol** (`app/Api/V1/Controllers/System/BatchController.php`): Clients submit bulk rows with `batch_submission=true` (`transaction_journals.completed = false`), short-circuiting post-write listeners to avoid O(N²) recalculation; `POST /api/v1/system/batch/finish` gathers uncompleted journals and fires `UserRequestedBatchProcessing` once.
- **Daily cron orchestrator** (`app/Console/Commands/Tools/Cron.php`, HTTP `GET /api/v1/cron/{cliToken}`): Executes 6 jobs in `app/Support/Cronjobs/`: `AutoBudgetCronjob`, `RecurringCronjob`, `BillWarningCronjob`, `ExchangeRatesCronjob`, `WebhookCronjob`, `UpdateCheckCronjob`.

## 3. Data Model & Numeric Precision

| Table(s) | Key Columns / Relationships | Ledger Role |
|---|---|---|
| `accounts`, `account_meta` | `account_type_id`, `name`, `iban`, `virtual_balance`, `native_virtual_balance`, EAV `account_meta` | Every counterparty is an account (`Asset`, `Expense`, `Revenue`, `Cash`, `Loan`, `Debt`, `Mortgage`, `Initial balance`, `Reconciliation`, `Liability credit`). Credit cards = `Asset` with `account_role = ccAsset`. Expense/Revenue auto-create (`dynamic_creation_allowed`). |
| `transaction_groups` | `user_id`, `user_group_id`, `title` | Container for 1..N split `transaction_journals` (constrained to identical `transaction_type`). |
| `transaction_journals`, `journal_meta` | `transaction_group_id`, `transaction_type_id`, `bill_id`, `date`, `date_tz`, `order`, `completed` | Economic event (`Withdrawal`, `Deposit`, `Transfer`, `Opening balance`, `Reconciliation`, `Liability credit`); M:N pivots to `budgets`, `categories`, `tags`; meta holds `import_hash_v2`, SEPA, 6 date fields. |
| `transactions` | `account_id`, `amount`, `native_amount`, `foreign_amount`, `native_foreign_amount`, `balance_before`, `balance_after`, `balance_dirty` | Double-entry legs: `TransactionJournalFactory::createJournal()` **always** writes exact 2 opposing rows (`createNegative` source, `createPositive` dest). |
| `budgets`, `budget_limits`, `available_budgets`, `auto_budgets` | `budget_limits(start_date, end_date, amount, generated)`, `auto_budgets(auto_budget_type, amount, period)` | Withdrawal-only spending caps; `AvailableBudget` stores optional top-level envelope (not forced to match cash or sum of limits). |
| `piggy_banks`, `account_piggy_bank`, `piggy_bank_events` | `target_amount`, `target_date`, pivot `current_amount`/`native_current_amount` | Virtual savings slices spanning 1..N asset/liability accounts (`2024_11_30_075826_multi_piggy.php`). |
| `bills`, `recurrences` | `bills(amount_min, amount_max, repeat_freq, skip, end_date, extension_date)`; `recurrences_repetitions` | `bills` (v3: **Subscriptions**) passively detect recurring charges via Rules; `recurrences` actively mint journals with weekend shifting. |
| `period_statistics` | Polymorphic `primary`/`secondary`/`tertiary_statable`, `start`, `end`, `type`, `count`, `amount` | Materialized aggregate cache (`2025_09_25_175248_create_period_statistics.php`) invalidated on journal writes. |

- **Numeric precision**: All monetary SQL columns use **`DECIMAL(32, 12)`** (`2016_06_16_000002_create_main_tables.php`, `2024_12_19_061003_add_native_amount_column.php`). All math uses **`ext-bcmath`** strings with global **`bcscale(12)`** set in `bootstrap/app.php:67` (zero floats).
- **Pre-computed native & running columns**: `TransactionObserver` (`app/Handlers/Observer/TransactionObserver.php`) updates `native_*` across 9 financial tables on create/update; `AccountBalanceCalculator` materializes `balance_before`/`balance_after`.
- **Multi-currency transfer symmetry**: When `foreignCurrency != currency` on a `Transfer` OR between Asset and Liability (`TransactionJournalFactory.php:350-356`), the positive leg swaps `(currency, amount)` ↔ `(foreign_currency, foreign_amount)` so each account stores `amount` in its native currency.

## 4. Exact Algorithms & Formulas

### Three-Mode Auto-Budgets (`app/Jobs/CreateAutoBudgetLimits.php`, `app/Enums/AutoBudgetType.php`)
Runs only on calendar "magic days" (`isMagicDay()`: daily, Monday for `weekly`, day `1` for `monthly`, `01-01/04-01/07-01/10-01` for `quarterly`, `01-01/07-01` for `half_year`, `01-01` for `yearly`). Let $L_{t-1}$ = prior `BudgetLimit.amount`, $A$ = `AutoBudget.amount`, $S_{t-1} \le 0$ = prior `sumExpenses` (negative):

| Mode (`AutoBudgetType`) | Exact Formula (`bcmath` scale 12) | Rollover Semantics |
|---|---|---|
| `AUTO_BUDGET_RESET` (`1`) | $L_t = A$ | Fixed cap every period; ignores prior surplus/overspend. |
| `AUTO_BUDGET_ROLLOVER` (`2`) | $\text{left} = L_{t-1} + S_{t-1}$; if $\text{left} > 0$: $L_t = A + \text{left}$, else $L_t = A$ | Carries unspent surplus forward; **forgives overspending**. |
| `AUTO_BUDGET_ADJUSTED` (`3`) | $\text{avail} = L_{t-1} + A + S_{t-1}$; $L_t = \text{avail}$ if $\text{avail} \ge 0$ else `'1'` | Carries surplus & debt; floors severe deficit to `'1'`. |

### Daily Pacing & Left-to-Spend (`DateCalculation.php`, `Budget/IndexController.php`, `Summary/BasicController.php`)
- `activeDaysPassed(start, end)`: `start.diffInDays(today) + 1` if `start <= today <= end`, else full span `start.diffInDays(end) + 1`.
- `activeDaysLeft(start, end)`: `today.diffInDays(end) + 1` if `start <= today <= end`, else full span (min `1`).
- Budget row remaining: `left = bcadd(limit.amount, spentAmount)` (`spentAmount <= 0`); UI computes daily burn `spent / activeDaysPassed` and daily safe-to-spend `left / activeDaysLeft`.
- **Dashboard Left-to-Spend** (`Summary/BasicController::getLeftToSpendInfo`, L312–358): Sums `limit.amount + spentInCurrency` over all active `BudgetLimit` rows (not `AvailableBudget`), dividing by `days = today.diffInDays(end, true) + 1`.

### Search-Backed Rules Engine & Expression Language (`SearchRuleEngine.php`, `ActionExpression.php`, `CustomExpressionLanguage.php`)
- **Unified SQL search compilation**: Compiles `RuleTrigger`s into `OperatorQuerySearch` (`gdbots/query-parser`, SQL `LIKE`/equality—no regex; 100+ operators in `config/search.php`) with hardcoded result limit **`31_337`** (`SearchRuleEngine.php:239, 317`).
  - `strict = true` (AND): merges active triggers + injected `journal_id` into one query.
  - `strict = false` (OR): executes triggers in `order ASC`, unions & deduplicates by `(group.id, journal_ids)`, respecting trigger `stop_processing`.
- **3-level `stop_processing`**: (1) trigger halts OR triggers; (2) action halts remaining actions only if `actOnArray()` returned `true`; (3) rule halts remaining rules in the same `RuleGroup`. Dispatches `UpdatedSingleTransactionGroup` with `applyRules = false, fireWebhooks = false` to stop recursion.
- **Expression actions (`=...`)**: `ActionExpression` lints/evaluates Symfony ExpressionLanguage over whitelisted journal vars and 9 PHP functions (`min`, `max`, `substr`, `strlen`, `strpos`, `strtolower`, `strtoupper`, `ucfirst`, `ucwords`) (`CustomExpressionLanguage.php:36`).

### Running Balances & Webhooks
- `AccountBalanceCalculator::optimizedCalculation()` (`app/Support/Models/AccountBalanceCalculator.php`): Acquires `Cache::lock("ff3-running-balance-{$a}-{$c}", 600)` (30s block, 5s fallback sleep), seeds from `getLatestBalance(< notBefore)`, iterates deterministically `(date ASC, order DESC, id ASC, description ASC, amount ASC)`, computes `after = bcadd(before, amount)`, and persists via `saveQuietly()` to avoid `TransactionObserver` loops.
- **Webhooks**: `Sha3SignatureGenerator` computes `hash_hmac('sha3-256', "{$timestamp}.{$json}", $secret)` into header `Signature: t=<ts>,v1=<hex>` (`StandardWebhookSender.php`, `max_attempts = 3`, connect timeout `3.14s`, timeout `10s`).

## 5. UI & Display Paradigms

| View / Report | Source Files | Visual Form & Pacing Signal |
|---|---|---|
| **Dashboard KPIs & Sankey** | `Summary/BasicController.php`, `resources/assets/v3/js/shared/sankey-chart.js` | 4 cards (`In +/- Out`, `Bills to Pay`, `Left to Spend / per day`, `Net Worth`), **5-stage Sankey** (`Revenue → Income Cat → Hub → Budget → Expense Cat → Merchant`), stacked budget columns (`spent`/`left`/`overspent`). |
| **Budgets Index & Drill-Down** | `Budget/IndexController.php`, `Chart/BudgetController.php` | **Dual 3-color stacked bars** (Available vs. Budgeted AND Budgeted vs. Spent), inline `BudgetLimit` edit, daily burn/safe-to-spend, single-limit **burn-down line chart** + 3 breakdown pies. |
| **Piggy Banks** | `piggy-banks/index.blade.php` | Striped goal bars, `suggested_savings_per_month`, and **"Account Status" reconciliation table** (`balance`, `left_for_piggy_banks`, `sum_of_piggy_banks`). |
| **Subscriptions (Bills)** | `Chart/BillController.php`, `app/Jobs/WarnAboutBills.php` | Actual payment bars overlaid with horizontal **`amount_min`/`amount_max` threshold lines**; renewal reminders at `[90, 30, 14, 7, 0]`d (`config/firefly.php:256`) and overdue alerts at `>= 6`d (`WarnAboutBills.php:185`). |
| **Financial Reports Suite (6)** | `reports/partials/balance.blade.php`, `app/Http/Controllers/Report/*` | Default (includes clickable **Budgets × Asset Accounts cross-tab matrix**), Audit (printable running-balance ledger), Budget, Category, Tag, and Expense/Revenue ("Double") reports. |

## 6. Real-World Bank Quirks & Edge Cases

- **Zero native bank/file parsers**: No CSV/OFX/QFX/MT940/Plaid/SimpleFIN/BofA code exists in core; EU roots show in `journal_meta_fields` (`sepa_cc`, `sepa_ct_op`, `sepa_ct_id`, `sepa_db`, `bunq_payment_id`) and 6 metadata date fields (`interest_date`, `book_date`, `process_date`, `due_date`, `payment_date`, `invoice_date`) (`config/firefly.php:767-801`).
- **Strict full-payload dedup (`import_hash_v2`)**: `TransactionJournalFactory::hashArray()` (`L499-512`) strips only `import_hash_v2`, `original_source`, `batch_submission`, JSON-encodes the entire row, and SHA-256 hashes it. `errorIfDuplicate()` (`L380-405`) checks `journal_meta` with `withTrashed()` (so deleted rows stay deleted on re-import)—but any minor description drift (pending→posted) or importing both sides of checking↔CC produces distinct hashes.
- **No automatic cross-account transfer pairing**: Requires the importer to resolve both Asset accounts or a post-import Rule calling `ConvertToTransfer` (`app/TransactionRules/Actions/ConvertToTransfer.php`), which rejects splits (`groupCount > 1`) and clears `bill_id`.

## 7. Failure Modes & Pitfalls to Prevent

- **Calendar-locked auto-budgets**: `CreateAutoBudgetLimits::isMagicDay()` hardcodes calendar boundaries (1st of month / Monday)—cannot align with biweekly paydays or custom billing cycles.
- **Dashboard `getLeftToSpendInfo()` edge bugs** (`Summary/BasicController.php:312-358`): Sums `BudgetLimit`s (never reads `AvailableBudget`) and computes `$days = (int) $today->diffInDays($end, true) + 1` with `absolute=true`, yielding wrong `perDay` denominators for past/future periods.
- **Queued/CLI `period_statistics` staleness** (`SupportsGroupProcessingTrait.php:123-126`): `removePeriodStatistics()` early-returns if `!auth()->check()`, risking stale aggregates after unauthenticated cron/queue mutations.
- **`ConvertToTransfer` cross-currency bug** (`app/TransactionRules/Actions/ConvertToTransfer.php:247`): Reads `$sourceCurrency->transaction_currency_id` on a `TransactionCurrency` model (PK is `id`), nulling `foreign_currency_id` when converting cross-currency withdrawals to transfers.
- **Rule & batch subtle quirks**: (1) `SearchRuleEngine` silently caps queries at `31_337`; (2) `findNonStrictRule` (L221) omits the leading-`-` strip that `findStrictRule` (L289) performs before `needs_context` lookup; (3) `BatchController::finishBatch()` (L85) uses `'true' === $request->input('apply_rules')` (strict string check); (4) `errorIfDuplicate()` matches `journal_meta.data` without filtering `name = 'import_hash_v2'`.
- **Hybrid v1/v3 frontend split**: Coexisting legacy jQuery (`public/v1/js/ff/*`) and Vite/Alpine v3 doubles UI maintenance.

## 8. Key Code Citations

| Area | Relative Repo Path | Key Symbols / Lines |
|---|---|---|
| Global precision & config | `bootstrap/app.php`, `config/firefly.php` | `bcscale(12)` (L67), `source_dests`, `bill_reminder_periods`, `journal_meta_fields` |
| Schema & read caches | `database/migrations/2016_06_16_000002_create_main_tables.php`, `database/migrations/2024_12_19_061003_add_native_amount_column.php`, `database/migrations/2025_09_25_175248_create_period_statistics.php` | `DECIMAL(32, 12)`, 9 `native_*` tables, `period_statistics` |
| Double-entry factory & dedup | `app/Factory/TransactionJournalFactory.php`, `app/Validation/AccountValidator.php` | `createJournal` (L350 swap), `errorIfDuplicate` (L380 `withTrashed`), `hashArray` (L499) |
| Post-write & running balance | `app/Listeners/Model/TransactionGroup/SupportsGroupProcessingTrait.php`, `app/Support/Models/AccountBalanceCalculator.php`, `app/Handlers/Observer/TransactionObserver.php` | `processRules`, `removePeriodStatistics` (L123), `optimizedCalculation` (`saveQuietly`) |
| Batch API & summary KPIs | `app/Api/V1/Controllers/System/BatchController.php`, `app/Api/V1/Controllers/Summary/BasicController.php` | `finishBatch` (L85), `getLeftToSpendInfo` (L312-358) |
| Auto-budgets & pacing | `app/Jobs/CreateAutoBudgetLimits.php`, `app/Enums/AutoBudgetType.php`, `app/Support/Http/Controllers/DateCalculation.php`, `app/Http/Controllers/Budget/IndexController.php` | `createRollover`, `createAdjustedLimit` (floor `'1'`), `isMagicDay`, `activeDaysLeft/Passed` |
| Rules & expression engine | `app/TransactionRules/Engine/SearchRuleEngine.php`, `app/TransactionRules/Expressions/ActionExpression.php`, `app/TransactionRules/Engine/CustomExpressionLanguage.php`, `app/TransactionRules/Actions/ConvertToTransfer.php` | `findStrictRule`, `findNonStrictRule` (`31_337`), `CustomExpressionLanguage` (9 fns), `convertWithdrawalArray` (L247) |
| Bills, webhooks & UI charts | `app/Jobs/WarnAboutBills.php`, `app/Helpers/Webhook/Sha3SignatureGenerator.php`, `app/Services/Webhook/StandardWebhookSender.php`, `resources/assets/v3/js/shared/sankey-chart.js`, `resources/views/reports/partials/balance.blade.php` | `needsOverdueAlert` (`>= 6`), `sha3-256`, Sankey, cross-tab matrix |
