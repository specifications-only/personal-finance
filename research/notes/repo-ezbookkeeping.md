# ezBookkeeping — Code-Grounded Distillation

- **Repo:** `mayswind/ezbookkeeping` (MIT; v2.3.0 inspected)
- **Stack:** Go (`gin`, `xorm`, `gocron/v2`, `urfave/cli/v3`) single-binary backend + SQLite / MySQL / PostgreSQL + Vue 3 / TypeScript / Pinia dual SPA (Vuetify 4 desktop + Framework7 9 mobile + ECharts 6 / Leaflet / Monaco Editor + PWA).

## 1. Thesis & Core Paradigm

ezBookkeeping is a resource-efficient, **single-binary Go + SQLite transaction ledger, reconciliation engine, and BI workbench** that deliberately omits formal budgeting (zero budget tables, zero category caps, zero envelopes, zero savings goals). Instead, it maximizes recording speed, strict ledger invariants, statement/billing-cycle reconciliation, run-rate pacing, sandboxed JS import pipelines, and native multi-provider LLM + MCP automation.

## 2. Architecture & Sync/Runtime Model

| Subsystem | Implementation & Runtime Behavior |
| --- | --- |
| **Single-Binary Server (`ezbookkeeping.go`, `cmd/webserver.go`)** | Serves REST `/api/v1/*.json`, Streamable HTTP JSON-RPC `/mcp`, and two separate Vue 3 Vite bundles (`desktop.html` Vuetify 4 / `mobile.html` Framework7 9) routed by `ua-parser-js` (`src/index-main.ts`), sharing Pinia stores (`src/stores/`). Auto-migrates 19 XORM tables on boot (`cmd/database.go`). |
| **Logical Data Stores (`pkg/datastore/datastore_container.go`)** | Single XORM `EngineGroup` split logically into `UserStore`, `TokenStore`, `UserDataStore` (SQLite `cache=shared&mode=rwc`, MySQL `utf8mb4`, Postgres). Pluggable object storage (`local_filesystem`, `s3`, `minio`, `webdav`) for receipts/avatars. |
| **ID Generation (`pkg/uuid/internal_generator.go`)** | Lock-free 63-bit Snowflake-style `int64`: `unixTime (32b) \| uuidType (4b) \| serverId (8b) \| seq (19b)` (up to **524,287 IDs/sec/type**, CAS-looped per type). Serialized as JSON strings (`json:",string"`) to prevent JS float53 precision loss. |
| **Sandboxed Execution (`<iframe sandbox="allow-scripts">`)** | Both custom JS import row parsers (`window.parse(row, idx)`) and AI-generated ECharts scripts execute inside a hidden isolated iframe communicating via `postMessage` without access to cookies/JWTs. |
| **Cron & Cloud Prefs (`pkg/cron/cron_jobs.go`)** | Only 2 `gocron/v2` jobs: `RemoveExpiredTokensJob` (daily 00:00) and `CreateScheduledTransactionJob` (every 15 min). ~40 UI preferences (including dashboard layouts) sync via `user_app_cloud_setting`. Auth: JWT, scoped API/MCP tokens (IP allowlists), TOTP 2FA, OIDC/OAuth2, client PIN/WebAuthn lock. |

## 3. Data Model & Numeric Precision

**Single-entry cash-flow ledger with paired transfer rows** (NOT double-entry) and soft deletes (`deleted`, `deleted_unix_time`) scoped by `uid` across 19 tables. **No split transactions** (1 `CategoryId` + 1 `AccountId` per row).

| Concern | Exact Representation & Invariants |
| --- | --- |
| **Fixed-Point Precision (`pkg/utils/converter.go`)** | Amounts stored as **`int64` minor units (×100)** bounded to `±999,999,999,999,999` (`±9.99T`, `models/transaction.go:13-14`). `ParseAmount` rejects `>2` decimal places (`ErrNumberInvalid`) and guards `integer > (math.MaxInt64 - decimals)/100` against `int64` wraparound. Historical balance replays and aggregations use Go **`*big.Int`** (`TransactionWithAccountBalance`); frontend uses `BigDecimal`. |
| **Unique Millisecond-Packed Timestamps (`pkg/utils/datetimes.go`, `services/transactions.go:2779`)** | `TransactionTime = unixSeconds * 1000 + seq` (`[unix*1000, unix*1000+999]`), enforced by `UNIQUE(UQE_transaction_uid_time)` on `(uid, transaction_time)`. On collision inside `doCreateTransaction`, rolls back to SQL `SAVEPOINT insert_transaction`, reads max `transaction_time` in that second, and inserts at `+1` (errors with `ErrTooMuchTransactionInOneSecond` at `max-1`, capping ~999 rows/sec). Guarantees deterministic keyset pagination and exact running-balance order. |
| **Accounts (`pkg/models/account.go`)** | 9 `AccountCategory` values split into Assets (7: Cash, Checking, Virtual, Receivables, Investment, Savings, CD) and Liabilities (2: CreditCard, Debt). 2-level hierarchy (`SINGLE_ACCOUNT=1`, `MULTI_SUB_ACCOUNTS=2`); parent containers reject direct postings (`ErrCannotAddTransactionToParentAccount`). Stores materialized `Balance int64` + `Extend` JSON BLOB (`LastReconciledTime`, `CreditCardStatementDate` 0–28, `CreditCardLimit`). |
| **Transactions & Transfers (`models/transaction.go`, `services/transactions.go`)** | `Type`: `MODIFY_BALANCE=1`, `INCOME=2`, `EXPENSE=3`, `TRANSFER_OUT=4`, `TRANSFER_IN=5`. Transfers atomically insert two rows: `TRANSFER_OUT` at `T` and `TRANSFER_IN` at `T+1` with cross-linked `RelatedId`. Same-currency transfers enforce `Amount == RelatedAccountAmount` and `>= 0`; cross-currency preserves exact FX amounts. |
| **Strict 2-Level Categories & Lean Scans** | `transaction_category` (`INCOME=1`/`EXPENSE=2`/`TRANSFER=3`): `isCategoryValid` forbids posting to primary categories (`ParentCategoryId == 0`); every transaction must reference a leaf subcategory matching its type. Long notes (up to 4 MiB `MEDIUMBLOB`) and up to 10 pictures live in separate tables (`transaction_notes`, `transaction_picture_info`); tags (max 10/tx) join via `transaction_tag_index` denormalizing `TransactionTime`. |
| **Materialized + Replay Balance & Reconciliation Lock** | `Account.Balance` updates atomically on writes; reconciliation & daily net-worth replay forward from opening `MODIFY_BALANCE` rows. Enforces: `MODIFY_BALANCE` only allowed on an empty account, and no transaction may be dated before a `MODIFY_BALANCE` entry (`ErrCannotAddTransactionBeforeBalanceModificationTransaction`). Optional `TransactionEditScope = LAST_RECONCILED_TIME_OR_LATER` freezes reconciled history. |

## 4. Exact Algorithms & Formulas

### Run-Rate Expense Pacing (Budget Substitute, `MonthlyExpenseProgressWidget.vue:68-70`)
```text
monthElapsedPercent  = currentGregorianDay / maxDayOfGregorianMonth
estimatedMonthEndExp = currentExpenseAmount.divide(monthElapsedPercent)   // BigDecimal, benchmarked vs lastMonthExpense
```

### Recurring Scheduled Transactions (`models/transaction_template.go`, `cron_jobs.go`)
- `TransactionTemplate` (`TemplateType = 2`) supports `DAILY`, `WEEKLY` (multi-weekday), `MONTHLY` (multi-day including negative offsets e.g. `-1` for month-end), `YEARLY` (multi-MMDD), and `EVERY_N_DAYS` with explicit IANA `ScheduledTimezoneName` and start/end bounds.
- `CreateScheduledTransactionJob` fires every 15 minutes and **auto-posts directly into the ledger** (`ScheduledCreated = true`; no pending-approval inbox, though `ScheduledTransactionCalendarWidget` previews upcoming occurrences).

### Import-Time Replace Rules Engine (`src/core/rule.ts`, `src/lib/rule.ts`)
- Ordered client-side rule chains stored per `ImportPreset` (`replaceRules` JSON) and executed during desktop `ImportTransactionCheckDataTab.vue` review.
- **11 Condition Fields:** `expenseCategory`, `incomeCategory`, `transferCategory`, `sourceAccount`, `destinationAccount`, `tag`, `amount`, `transferInAmount`, `description`, `descriptionCaseInsensitive`, `descriptionNormalized` (`src/core/text.ts`: Unicode NFKD + case fold + diacritic strip + Japanese hiragana→katakana).
- **17 Operators:** `is`, `isEmpty`, `isNotEmpty`, `equals`, `notEquals`, `contains`, `notContains`, `startsWith`, `notStartsWith`, `endsWith`, `notEndsWith`, `regexMatch`, `notRegexMatch`, `greaterThan`, `lessThan`, `between`, `notBetween`.
- **12 Actions:** `setTransactionType`, `set{Expense|Income|Transfer}Category`, `set{Source|Destination}Account`, `add/replace/deleteTag`, `set{Source|Destination}Amount` (sign flip `1`/`-1`), `setTimezone`.

### Prompt-Injected Multi-Provider LLM & Built-In MCP (`pkg/llm/`, `pkg/mcp/`)
- 3 independent LLM slots (`TextRecognition`, `ReceiptImageRecognition`, `CodingAssistant`) across **9 providers** (OpenAI Responses, OpenAI-compatible Chat/Responses, Anthropic, Anthropic-compatible, OpenRouter, Google AI Gemini, Ollama, LM Studio). Injects the user's live visible leaf categories, accounts, tags, and timestamp into Go templates (`templates/prompt/*.tmpl`) requesting strict JSON mapped back to entity IDs.
- Built-in `/mcp` JSON-RPC server with per-token tool ACLs (`MCPTokenContext.EnabledTools`) exposing **8 schema-typed tools** (`query_all_accounts`, `query_all_accounts_balance`, `query_all_transaction_categories`, `query_all_transaction_tags`, `query_latest_exchange_rates`, `query_transactions`, `add_transaction`, `delete_transaction`), plus companion CLI Agent Skill (`skills/ezbookkeeping/`).

## 5. UI & Display Paradigms

| Surface | Key Mechanism & Visual Encoding |
| --- | --- |
| **Overview Dashboards** | Desktop 12-col draggable/resizable grid (up to 100 widgets, cloud-synced) vs. mobile vertical stack across **15 widget types**: `AssetSummary`, `AccountBalanceList` (`CreditCardLimit` available credit), `AccountUnreconciledTransactions` (count after `LastReconciledTime`), `MonthlyExpenseOverview`, `MonthlyExpenseProgress` (elapsed bar + linear month-end estimate vs last month), `PeriodIncomeExpense`, `PeriodNetIncomeAndSavingsRate`, `IncomeExpenseTrend`, `NetAssetsTrend`, `ExpenseCategoryRanking`, `RecentTransactions`, `TransactionCalendar`, **`TransactionCalendarHeatmap`** (dedicated **Outlier Coloring** — `TopCount` or `AboveAmount` — so rent/mortgage days don't wash out daily coffee intensity), `ScheduledTransactionCalendar`, and mobile `AddTransactionButton`. |
| **Statistics & Reconciliation** | Categorical (Sankey Income→Accounts→Expenses, Pie/SVG Donut, Ranked Bars, Radar), Trends (Area/Column/Bubble with **YoY** & **PoP** tooltip deltas), Asset Trends, and per-account `ReconciliationStatementDialog.vue` supporting **Area, Smooth Area, Column, Boxplot, and OHLC Candlestick** charts with **`BillingCycle`** granularity anchored to `CreditCardStatementDate`. |
| **Insights Explorer (BI Workbench)** | Desktop-only OLAP builder (`ExplorerPage.vue`): nested `AND`/`OR` queries (17 fields × 27 operators incl. regex), **20 chart types** (Treemap, Sunburst, 2D Matrix Heatmap, Calendar Heatmap, Leaflet Geo Heatmap, **Sandboxed AI Custom ECharts** via Monaco), **36 dimensions** (Jenks natural breaks / log / std-dev amount binning), **38 metrics** (median, P10/P90/P95/P99, MAD, IQR, Pareto 80%, skewness, kurtosis, Gini, HHI), and inline bulk-edit table. |

## 6. Real-World Bank Quirks & Edge Cases

- **22+ File Importers, Zero Live Bank Aggregators (`pkg/converters/transaction_data_converters.go`):** Native CSV/TSV/JSON, Custom CSV/TSV/SSV (45+ charsets via `golang.org/x/text`), XLSX/XLS, OFX 1.x (custom SGML decoder `sgml_decoder.go` handling headerless `<OFX>` and UTF-8) / OFX 2.x / QFX, QIF (`ymd`/`mdy`/`dmy`), IIF, CAMT.052/053, MT940, Alipay, WeChat Pay, JD Finance, GnuCash, Firefly III, Beancount (with arithmetic evaluator), Feidee MyMoney, plus `ai_txt` / `ai_image` batch extraction.
- **Bank of America QFX `<TRNTYPE>CREDIT` Misclassification (`ofx_data.go:53`, `ofx_transaction_data_table.go:189-205`):** Maps `CREDIT` initially to `EXPENSE`, then forcibly turns any `>= 0` amount when `FromCreditAccount || TransactionType == "CREDIT"` into **`TRANSFER` with empty source account** (`ACCOUNT_NAME = ""`, `RELATED_ACCOUNT_NAME = FromAccountId`). Breaks BofA Checking payroll/ACH/Zelle credits (tagged `CREDIT`) AND turns BofA Credit Card merchant refunds/cashback into broken Transfers instead of Income/Expense offsets.
- **QFX Description Precedence (`ofx_transaction_data_table.go:208-215`):** Takes `MEMO` if non-empty and completely discards `NAME` and `PAYEE.NAME` (losing clean merchant names whenever `MEMO` is populated).
- **BoA Checking CSV Requires Sandboxed JS Preset (`custom_transaction_data_dsv_file_importer.go:190`):** Standard DSV column mapper strictly requires a `TRANSACTION_TYPE` column (`ErrMissingRequiredFieldInHeaderRow`) and cannot infer type from signed `Amount` (`+`/`-`) nor skip BoA's 6-line summary preamble. Solved via saved `ImportPreset` (`AutoExecuteScript = true`) running a short JS `window.parse(row, idx)` script.

## 7. Failure Modes & Pitfalls to Prevent

- **Zero Historical Deduplication (`ofx_data.go:154`, `in_memory_duplicate_checker.go`, `pkg/api/transactions.go:3014`):** OFX/QFX `<FITID>` (`TransactionId`) is parsed **only for error log IDs** (`id:<FITID>`) and is **never stored** in the `transaction` table. `InMemoryDuplicateChecker` only blocks duplicate HTTP retries of the same transient `ClientSessionId` in `go-cache` — re-importing overlapping statement ranges silently duplicates every overlapping transaction.
- **No Cross-Account Transfer Matching on Import:** Importing Checking + Credit Card files separately never pairs the checking debit with the card payment credit.
- **Import-Only, Per-Preset Rules (`src/core/rule.ts`):** Replace rules run exclusively inside the desktop import review dialog and are scoped to individual `ImportPreset`s — never triggered on manual entry, mobile, scheduled jobs, or MCP writes.
- **No Budget / Envelope / Split Support:** Must build monthly category limits/rollovers and split transactions from scratch if budgeting or multi-category receipts (Costco/Target) are required.
- **Timestamp Capacity & `MODIFY_BALANCE` Ordering Constraints (`services/transactions.go:2737, 2811`):** Bulk imports exceeding ~999 rows with identical second timestamps hit `ErrTooMuchTransactionInOneSecond` (transfers consume 2 slots), and backfilling transactions older than an account's initial `MODIFY_BALANCE` row is rejected.
- **Dual-UI Maintenance Tax:** Maintaining two independent component stacks (Vuetify 4 desktop + Framework7 9 mobile) duplicates every view; Insights Explorer, Sankey, Radar, and import wizards exist on desktop only.

## 8. Key Code Citations

| Repo-Relative Path | Grounded Role |
| --- | --- |
| `ezbookkeeping.go` | Single-binary CLI entry point |
| `cmd/webserver.go` | Gin HTTP server, REST `/api/v1/*.json`, `/mcp`, static dual-SPA hosting |
| `cmd/database.go` | 19-table XORM `SyncStructs` auto-migration |
| `pkg/datastore/datastore_container.go` | Logical 3-store wrapper (`UserStore`, `TokenStore`, `UserDataStore`) |
| `pkg/models/account.go` | 9 account categories (Asset/Liability), 2-level hierarchy, `AccountExtend` JSON BLOB |
| `pkg/models/transaction.go` | `int64` ±9.99T bounds, 5 DB types, `UNIQUE(UQE_transaction_uid_time)`, `*big.Int` balances |
| `pkg/models/transaction_category.go` | Strict 2-level Income/Expense/Transfer category model |
| `pkg/models/transaction_template.go` | Unified quick-entry (`NORMAL=1`) & recurring (`SCHEDULE=2`) template schema |
| `pkg/models/user.go` | `TransactionEditScope` (`LAST_RECONCILED_TIME_OR_LATER` lock window) |
| `pkg/models/import_preset.go` | Persisted per-bank import pipeline (JS scripts, mappings, replace rules) |
| `pkg/models/explorer.go` | Saved Insights Explorer BI queries & chart specs |
| `pkg/utils/converter.go` | Fixed-point `ParseAmount` (max 2 decimals, overflow guard) & `FormatBigIntAmount` |
| `pkg/utils/datetimes.go` | Millisecond-packed `TransactionTime` (`unix*1000 + seq`) helpers |
| `pkg/uuid/internal_generator.go` | Lock-free 63-bit Snowflake `int64` ID generator (524,287/sec/type) |
| `pkg/services/transactions.go` | `doCreateTransaction` (L2689), `SAVEPOINT insert_transaction` (L2779), transfer pairing, `MODIFY_BALANCE` guards |
| `pkg/cron/cron_jobs.go` | `RemoveExpiredTokensJob` (daily) & `CreateScheduledTransactionJob` (15m) |
| `pkg/duplicatechecker/in_memory_duplicate_checker.go` | Transient `go-cache` `ClientSessionId` retry guard (no historical dedup) |
| `pkg/api/transactions.go` | `ClientSessionId` submission check (L1387, L3014) |
| `pkg/converters/transaction_data_converters.go` | Registry of 22+ bank/app/AI file importers |
| `pkg/converters/converter/data_table_transaction_data_importer.go` | Unified `TransactionDataTable` streaming importer |
| `pkg/converters/ofx/ofx_data.go` | OFX `TRNTYPE` map (`CREDIT` → `EXPENSE` L53) & non-persisted `FITID` (L154) |
| `pkg/converters/ofx/ofx_transaction_data_table.go` | `CREDIT`/CC → `TRANSFER` coercion (L189–205) & `MEMO` > `NAME` precedence (L208–215) |
| `pkg/converters/sgml/sgml_decoder.go` | Custom OFX 1.x SGML parser |
| `pkg/converters/custom/custom_transaction_data_dsv_file_importer.go` | 45+ charset DSV importer requiring `TRANSACTION_TYPE` column (L190) |
| `src/core/rule.ts` | Import replace rules schema (11 fields, 17 operators, 12 actions) |
| `src/lib/rule.ts` | Client-side ordered replace rule evaluator |
| `src/core/text.ts` | NFKD / diacritic / hiragana→katakana text normalization |
| `pkg/api/large_language_models.go` | Prompt-injected LLM text/receipt/code endpoints |
| `pkg/llm/large_language_model_provider_container.go` | 9-provider LLM container & slot wiring |
| `pkg/llm/provider/large_language_model_provider.go` | LLM provider interface (`pkg/llm/provider/`) |
| `pkg/mcp/mcp_container.go` | Built-in Streamable HTTP JSON-RPC `/mcp` server (8 schema-typed tools) |
| `src/views/desktop/overview/OverviewDashboard.vue` | 12-col customizable desktop widget grid |
| `src/views/desktop/overview/widgets/MonthlyExpenseProgressWidget.vue` | Run-rate month-end expense projection (`BigDecimal`) |
| `src/views/desktop/overview/widgets/TransactionCalendarHeatmapWidget.vue` | Outlier-aware daily spending heatmap |
| `src/views/desktop/accounts/list/dialogs/ReconciliationStatementDialog.vue` | Statement & credit-card `BillingCycle` reconciliation with Boxplot/Candlestick charts |
| `src/components/desktop/AccountAndCategorySankeyChart.vue` | Income → Accounts → Expense Sankey diagram |
| `src/core/statistics.ts` | Analysis modes, YoY/PoP deltas, `BillingCycle` aggregation |
| `src/core/explorer.ts` | 20 chart types, 36 dimensions, 38 statistical metrics |
| `src/views/desktop/insights/ExplorerPage.vue` | Client-side BI workbench + sandboxed AI custom ECharts |
| `src/views/desktop/transactions/import/ImportDialog.vue` | Multi-step desktop import wizard |
| `src/views/desktop/transactions/import/tabs/ImportTransactionCheckDataTab.vue` | Import review & preset replace-rule execution |
| `src/views/desktop/transactions/import/tabs/ImportTransactionExecuteCustomScriptTab.vue` | Sandboxed iframe `window.parse(row, idx)` custom CSV script runner |
