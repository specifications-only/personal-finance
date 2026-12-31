# Paisa — Technical Distillation

> **Repo:** `ananthakumaran/paisa` | **License:** AGPL-3.0+ | **Stack:** Go 1.26 (`gin`, `gorm`, `mattn/go-sqlite3`, `shopspring/decimal`, `google/btree`), Svelte 4 / SvelteKit 2 / TypeScript, D3 v7, Tabulator, CodeMirror 6 + Lezer, optional Wails v2 (`desktop/`).

---

## 1. Thesis & Core Paradigm

- **Authoritative Plain-Text Accounting (PTA) + Disposable SQLite Read-Cache:** Plain-text double-entry journals (`ledger`, `hledger`, or `beancount`) + JSON-Schema-validated `paisa.yaml` remain the single source of truth on disk. Paisa shells out to the accounting CLI to validate/parse text files, rebuilds a disposable SQLite index (`paisa.db`), and serves a D3-heavy static SPA embedded in one Go binary (`web/web.go`).
- **Checking-Anchored Monthly Envelope Budgeting:** Rather than storing budget targets in YAML or a DB table, Paisa ingests Ledger/hledger periodic transactions (`~ Monthly ...`) as `postings` with `forecast = true` (`internal/ledger/ledger.go`) and tracks cumulative envelope reservations against live `Assets:Checking` balance (`internal/server/budget.go`).
- **Account-Prefix Semantics:** Double-entry accounts carry behavior flags (`internal/model/posting/posting.go` `Behaviours()`): `Assets:*` (`Assets:Checking` = liquid cash), `Liabilities:*`, `Income:*` (`Income:Interest`, `Income:Dividend`, `Income:Capital Gains`), `Expenses:*` (`Expenses:Charges`, `Expenses:Tax`), `Equity:*`.

---

## 2. Architecture & Sync/Runtime Model

| Layer | Mechanism | Key Details |
| :--- | :--- | :--- |
| **CLI Engines** | `Ledger` interface (`LedgerCLI`, `HLedgerCLI`, `Beancount`) | Subprocesses `ledger` (can stage an embedded binary from `internal/binary/embed.go`), `hledger`, or `bean-check` + `bean-query` (`bean-report pricesdb` on Beancount 2.x). |
| **Write Path** | Validate → Backup → Write → Full Re-sync | `SaveFile` (`internal/server/editor.go`) writes temp file, validates via CLI, copies existing file to `*.backup.YYYY-MM-DD-HH-MM-SS.mmm`, writes target, runs `Sync(db, SyncRequest{Journal: true})`. |
| **Sync Pipeline** | `Sync` (`internal/server/sync.go`) | Calls `cache.Clear()` before and after (`defer`). `SyncJournal`: validates → upserts journal `P` prices (`commodity_type = "unknown"`) → deletes all rows in `postings` (`DELETE FROM postings`) and re-inserts row-by-row inside a GORM tx (`posting.UpsertAll`). `SyncCommodities`: topological quote-currency fetch (`OrderedPriceCommodities`) → `SyncCII`. `SyncPortfolios`: Indian MF X-ray holdings (`in-mfapi`, `com-finbodhi-mutualfund`). |
| **In-Memory Caches** | Global `sync.Once` structs | `pcache` (degree-2 Google B-Trees of `price.Price` per commodity in `internal/service/market.go`), `icache`/`irepaymentCache` (interest contra-postings by Unix day in `internal/service/interest.go`), TF-IDF vectors (`internal/prediction/tf_idf.go`). |
| **Persistent Cache** | SQLite `caches` table (`internal/model/cache/cache.go`) | 24-hour TTL binary memoization (`hashstructure` FormatV2 → `kelindar/binary` BLOB) used for `XIRR` and `APR` (`internal/service/xirr.go`). |
| **Auth & Runtime** | Single binary / Wails desktop | Optional `X-Auth: <user>:<pass>` constant-time SHA-256 check against `paisa.yaml` (`user_accounts`) with GCRA rate limit (`6/min`, burst `3`, `internal/server/server.go`); supports `readonly: true`. |

---

## 3. Data Model & Numeric Precision

No separate `transactions` table exists; `internal/model/transaction/transaction.go` groups flat `postings` by `transaction_id` in memory. All 7 SQLite tables (`AutoMigrate` in `internal/model/model.go`) are derived caches:

| Table | Struct / File | Key Columns & Types |
| :--- | :--- | :--- |
| `postings` | `posting.Posting` (`internal/model/posting/posting.go`) | `transaction_id` (Ledger: UUIDv5 `45964a1b-b24c-4a73-835a-9335a7aa7de5` of `fileName:xact.id` or `date:payee` for forecasts; hledger: `tindex`; Beancount: `id`), `date`, `payee`, `account`, `commodity`, `quantity` (`decimal.Decimal`), `amount` (`decimal.Decimal` in default currency), `status` (`cleared`/`pending`/`unmarked`), `tag_recurring`, `tag_period`, `file_name`, `transaction_begin_line`, `transaction_end_line`, `forecast` (`bool`). |
| `prices` | `price.Price` (`internal/model/price/price.go`) | `date`, `commodity_type` (`mutualfund`/`stock`/`metal`/`currency`/`nps`/`sif`/`unknown`), `commodity_id`, `commodity_name`, `value` (`decimal.Decimal`). Implements `btree.Item` ordered by `Date.Before`. |
| `portfolios` | `portfolio.Portfolio` | Mutual-fund underlying holdings (`parent_commodity_id`, `security_id`, `security_name`, `security_type`, `security_rating`, `security_industry`, `percentage`). |
| `caches` | `cache.Cache` | `hash_key` (`string`), `expires_at`, `value` (`BLOB`). |
| `ciis` | `cii.CII` | Indian Cost Inflation Index (`financial_year`, `cost_inflation_index`). |
| `schemes` / `nps_schemes` | `scheme.Scheme` | Autocomplete catalogs for Indian mutual funds and NPS. |

**Numeric Precision Boundaries:**
- **Exact decimal core:** `shopspring/decimal` for `Posting.Quantity`, `Posting.Amount`, `Price.Value`, FIFO lots, budget math, credit-card bills, and tax calculations; browser importer uses `bignumber.js` (`Amount` wrapper in `src/lib/amount.ts`, `ROUND_HALF_CEIL`).
- **Ledger CLI 1e8 trick:** `execLedgerCommand` exports `market(amount,date,'<currency>') * 100000000` and divides by `decimal.NewFromInt(100000000)` to bypass Ledger's 2-decimal display truncation (`internal/ledger/ledger.go:697,745`). Beancount uses `str(number(units(position)))` + `parseBeancountNumber` stripping `Decimal('...')` to avoid `bean-query`'s numeric CSV truncation.
- **Float64 leaks:** (1) `HLedgerPosting` deserializes JSON `aquantity.floatingPoint` into `float64` before `decimal.NewFromFloat` (`internal/ledger/ledger.go:804,925`); (2) `service.XIRR`/`APR` round cashflows via `.Round(4).InexactFloat64()` for float64 Newton-Raphson; (3) `prediction.buldIndex` formats amounts via `fmt.Sprintf("%f", p.Amount.InexactFloat64())`.

---

## 4. Exact Algorithms & Formulas

- **XIRR / APR (`internal/xirr/xirr.go`, `internal/service/xirr.go`):**
  - Sorts cashflows ascending; computes year fraction $t_i = \frac{\text{ms}(d_i - d_0)}{86{,}400{,}000 \times 365}$.
  - Newton-Raphson (`MAX_TRIES = 100`, `EPSILON = 1.0e-6`): $f(x) = \sum \frac{CF_i}{(1+x)^{t_i}}$, $f'(x) = \sum \frac{-t_i CF_i}{(1+x)^{t_i + 1}}$, $x_{k+1} = x_k - f(x_k)/f'(x_k)$.
  - Starts at `initialGuess = 0.1`; on non-convergence/NaN, sweeps `guess = -0.99` to `< 1.0` step `+0.01`; returns `decimal.NewFromFloat(x * 100).Round(2)` (or `0` silently on failure).
  - `service.XIRR`: zeroes postings where `IsInterest` or `IsInterestRepayment` (matched by exact date, negated amount, same payee), negates remaining posting amounts, appends terminal `marketAmount` (excluding `IsCapitalGains`) at `EndOfToday()`. `service.APR` uses un-negated liability postings + negated terminal `marketAmount`.
- **FIFO Lot Matching (`internal/accounting/accounting.go` `FIFO`):**
  - Chronological queue `available` per account: positive postings append; negative postings consume `available[0]` FIFO—by `Amount` for currencies (`utils.IsCurrency`) or by `Quantity` for commodities (adjusting cost via `AddQuantity`, preserving unit price `p.Price() = Amount / Quantity`). Excess outflows beyond `available` are dropped.
- **Market Valuation & FX Conversion (`internal/service/market.go`, `internal/model/price_sync.go`, `internal/config/price.go`):**
  - Topological DFS (`OrderedPriceCommodities`) validates no duplicate sources or cycles (`Circular price dependency`) and fetches quote commodities before dependent securities.
  - Foreign-quoted commodity prices multiply each raw sample by `exchange.lookup(sample.Date)` (B-tree `DescendLessOrEqual`); samples predating quote history are omitted and surfaced as `priceCoverageGap` warnings.
  - Runtime valuation uses $O(\log n)$ B-tree `BTreeDescendFirstLessOrEqual` over `pricesTree` (scraper prices) falling back to `postingPricesTree` (journal `P` directives). `RunningBalance` iterates day-by-day (`start.AddDate(0,0,1)`) accumulating quantities per commodity.
- **Budget & Rollover (`internal/server/budget.go` `computeBudet`):**
  - Monthly loop over `forecastPostings`: `rollover = (Rollover == Yes) ? priorPositiveAvailable : 0`; `available = rollover + forecast - actual` (forced to `0` for `date < currentMonth` when rollover is off). Negative `available` resets carried balance to `0`.
  - Checking pool: `availableForBudgeting -= (availableThisMonth - rollover)` where `availableThisMonth = Σ max(0, account.Available)`. Deficit flagged if `availableForBudgeting < 0`.
- **Balanced Posting Pairing (`internal/accounting/pnl.go` `balancePostings`):**
  - Greedy 3-pass matching per transaction (`EPSILON = 0.01`): (1) exact same commodity + negated `Quantity`; (2) exact negated `Amount`; (3) opposite-sign `Amount`, splitting the larger leg via `p.Split(other.Amount.Neg())` and restarting (`goto RESTART`) until balanced.
- **Credit Card Billing Cycles (`internal/server/credit_card.go`, `internal/accounting/accounting.go`):**
  - `GroupByMonthlyBillingCycle`: if `p.Date.Day() > statementEndDay`, assigns to next month `YYYY-MM`, else current month.
  - Tracks cumulative `debitsRunningBalance` and `creditsRunningBalance`; marks earliest `unpaidBill` paid on posting date when `bills[unpaidBill].DebitsRunningBalance - creditsRunningBalance < 1` (1-unit bank rounding tolerance).
- **TF-IDF Account Predictor (`internal/prediction/tf_idf.go`, `src/lib/template_helpers.ts`):**
  - Tokenizes `amount + " " + payee` on `[ .()/:]+` (lowercased, no stemming). Per-account term weight: $\text{tf} = \frac{\text{freq}}{|\text{unique tokens in account}|}$, $\text{idf} = \ln\left(\frac{N_{\text{accounts}}}{1 + \text{df}(t)}\right) + 1$. Browser scores query via `compute-cosine-similarity`, filters by `prefix`, falls back to `<prefix>:Unknown`.
- **Goals, Recurring & Indian Capital Gains (`internal/server/goal/*.go`, `src/lib/transaction_sequence.ts`, `internal/taxation/tax.go`):**
  - FIRE target: `yearlyExpenses / SWR * 100` (auto `yearlyExpenses` = trailing 2-year sum of matching `Expenses:*` / `2`); Savings goals solve `PMT`/`NPER` client-side via `financial`.
  - Recurring (`; Recurring:` / `; Period:` tags): `@datasert/cronjs-matcher` generates future occurrences up to `now().add(36, "month")` (falling back to latest inter-transaction gap); `zip()` greedily aligns schedules to actuals by minimum day-diff to classify `Cleared`, `Cleared late`, `Past due`, `Upcoming`.
  - Indian tax (`tax.go`): Section 55(2)(ac) grandfathering (`FMV` on `2018-01-31`, `max(cost, min(FMV, sell))` for pre-`2018-02-01` equity), Section 50AA debt funds (`2023-04-01`), Finance Act reform (`2024-07-23`: equity LTCG `10%→12.5%`, STCG `15%→20%`, Section 112 LTCG `20%` indexed via CII → `12.5%` unindexed), leap-day `heldMoreThanYears` adjustment.

---

## 5. UI & Display Paradigms

Virtually all charts are custom **D3 v7** SVG modules with dark/light theme adaptation, `textures` hatching, and tabular **Tippy.js** tooltips:

| Surface / Route | Primary Files | Visual Encodings & Interaction |
| :--- | :--- | :--- |
| **Budget** (`/expense/budget`) | `src/lib/budget.ts`, `BudgetCard.svelte` | Checking Balance / Available-or-Deficit / Projected Month-End KPIs + **4-layer horizontal SVG bar** (hatched green ceiling, solid green spend, amber rollover burn, red overspend) with hover posting table. |
| **Expenses** (`/expense/monthly`, `/yearly`) | `src/lib/expense/monthly.ts`, `yearly.ts` | **Monthly Calendar with Per-Day Category Donuts** + alpha-scaled totals; 12-month FY mini-pie grid; stacked bar timeline with step-after annual-average trendline and legend-click category isolation. |
| **Cash Flow & Income Stmt** (`/cash_flow/*`) | `src/lib/cash_flow.ts`, `income_statement.ts`, `recurring.ts` | Paired inflow/outflow stacked bars + `curveMonotoneX` checking balance line; **Circular Sankey** (`d3-sankey-circular`) with live Income/Expense depth sliders; horizontal waterfall bridge; 7-col Recurring Calendar + 4-pt mini-timeline. |
| **Net Worth & Allocation** (`/assets/*`) | `src/lib/networth.ts`, `allocation.ts`, `gain.ts`, `portfolio.ts` | SVG `<clipPath>` dual-line gain/loss difference chart with **Delaunay Voronoi** hover; target-vs-current allocation bullet charts (5%/10%/15% drift colors, flag pins, inline mini-treemaps), icicle partition, treemap, Tabulator tree tables, MF X-Ray. |
| **Cards, Goals, Tax, Sheets** (`/liabilities/*`, `/more/*`) | `src/lib/credit_cards.ts`, `goals.ts`, `harvest.ts`, `sheet/interpreter.ts` | Statement billing-cycle cards (`Opening + Debits − Credits = Due`, `PaidDate` badge); 25/50/75/100% milestone progress bars + browser ARIMA FIRE forecast; interactive Indian tax-harvest simulator; CodeMirror 6 Lezer Query DSL & live `{query}` Sheets notepad. |
| **Client-Side Importer & Bulk Edit** (`/ledger/*`) | `src/lib/pdf.ts`, `template_helpers.ts`, `bulk_edit.ts` | Parses CSV (`papaparse`), XLS/XLSX (`xlsx` / `xlsx-populate`), and positioned PDFs (`pdfjs-dist`: `yTolerance = minHeight / 2`, `WORD_SPACE_TOLERANCE = 0.5`) into an Excel-like `A, B, C` grid compiled via Handlebars (`ROW`, `SHEET`, `findAbove`/`findBelow`, `match`, `predictAccount`). Bulk `rename_account` rewrites `beginLine..endLine` spans with `@codemirror/merge` diff preview. |

---

## 6. Real-World Bank Quirks & Edge Cases

- **No Direct Bank Sync / No Dedup / No Transfer Matching:** Zero Plaid/SimpleFIN/OFX/QFX/MT940/BofA support. 14 built-in templates (`internal/model/template/templates/`) target Indian banks/brokers (HDFC, SBI, ICICI, IDFC PDF, Zerodha, Kuvera, Paytm, 26AS, NPS) plus legacy `Mint.handlebars`. Re-importing emits duplicates; checking↔credit-card payments require manual template filtering.
- **PTA Engine Quirks Handled in `internal/ledger/ledger.go`:**
  - Ledger CSV double-quote bug (`ledger/ledger#2007`): `bytes.ReplaceAll(output, `\"`, `""`)`.
  - Beancount `P` (padding) directives lack editable transaction line ranges (`record[Status] != "P"` guard); Beancount 2.x vs 3.x price query branching (`--version` prefix `"Beancount 2."`).
  - `hledger` and `beancount` price parsers invert reverse quotes (`1 / value` when `commodity == defaultCurrency`), whereas `parseLedgerPrices` skips them.
  - Forecast budgets work on Ledger (`--now <Y+3> --budget`) and hledger (`--forecast=<Y-3>..<Y+3> tag:_generated-transaction`), **not Beancount** (`Forecast: false` hardcoded).
- **Locale & Credit Card Quirks:** `src/lib/amount.ts` strips locale group separators, converts `(123.45)` accounting negatives and Unicode minus `−`, and preserves scientific exponents only when flanked by digits. `computeBills` tolerates `< 1.00` currency-unit rounding drift when marking bills paid.

---

## 7. Failure Modes & Pitfalls to Prevent

1. **`log.Fatal` in HTTP Request Paths:** `service.GetUnitPrice` (`internal/service/market.go:78,87`), `buildCreditCard` (`internal/server/credit_card.go:88`), `posting.UpsertAll`, and `editor.go` call `log.Fatal`, killing the server on a missing commodity price, malformed expiration date, or I/O error.
2. **Non-Atomic `sync.Once` Cache Reset Races:** `ClearPriceCache()`, `prediction.ClearCache()`, and `ClearInterestCache()` reassign global structs containing `sync.Once` (`pcache = priceCache{}`) without a mutex/atomic pointer—data race if HTTP traffic overlaps `POST /api/sync`.
3. **Budget Parent Consumes Child (`popExpenses` Order Bug):** `computeBudet` sorts forecast accounts lexicographically (`Expenses:Food` before `Expenses:Food:Dining`) and `popExpenses` mutates/deletes matching child entries from `expensesByAccount`—budgeting both parent and child zeroes the child's actuals.
4. **Future Forecast Deduction in `/api/budget`:** `GetBudget` (called by `/expense/budget`) does not cap forecast postings to current month (`GetCurrentBudget` does via `.UntilThisMonthEnd()`), so `availableForBudgeting` deducts unspent forecasts years into the future.
5. **`Income:Capital Gains` vs `Income:CapitalGains` Mismatch:** `posting.Behaviours()` checks `"Income:Capital Gains"` (with space), while `service.IsCapitalGains`, `doctor.go` (`NotLike("Income:CapitalGains:%")`), and `goal/*.go` check `"Income:CapitalGains"` (no space).
6. **Month-End Overflow in Credit Card Statements:** `statementEndDate.AddDate(0, 0, StatementEndDay-1)` (`internal/server/credit_card.go:123`) overflows into March when `StatementEndDay` is 29–31 in February.
7. **Silent Failures & Precision Traps:** `xirr.calculateXIRR` silently returns `0` on non-convergence; `RunningBalance` silently adds raw commodity `quantity` when `GetUnitPrice` returns `0`; `doctor.go`'s `ruleExchangePriceMissing` has unreachable check logic (`externalPrice.CommodityName != p.Commodity`) after calling `GetUnitPrice`; `UpsertAll` does N individual SQLite inserts instead of batched bulk inserts; `AutoMigrate` registers `&price.Price{}` twice (`internal/model/model.go:28,30`).

---

## 8. Key Code Citations

- **Entry & Server:** `paisa.go`, `web/web.go`, `desktop/main.go`, `internal/binary/embed.go`, `internal/server/server.go`, `internal/server/sync.go`, `internal/server/editor.go`
- **PTA Engines & Models:** `internal/ledger/ledger.go`, `internal/model/model.go`, `internal/model/posting/posting.go`, `internal/model/price/price.go`, `internal/model/price_sync.go`, `internal/model/cache/cache.go`, `internal/config/price.go`
- **Accounting, Valuation & Analytics:** `internal/accounting/accounting.go`, `internal/accounting/pnl.go`, `internal/service/market.go`, `internal/service/xirr.go`, `internal/service/interest.go`, `internal/xirr/xirr.go`, `internal/taxation/tax.go`
- **Budget, Cards, Goals, Diagnostics, ML:** `internal/server/budget.go`, `internal/server/credit_card.go`, `internal/server/doctor.go`, `internal/server/goal/retirement.go`, `internal/server/goal/savings.go`, `internal/prediction/tf_idf.go`
- **Frontend & Importer:** `src/lib/amount.ts`, `src/lib/pdf.ts`, `src/lib/template_helpers.ts`, `src/lib/transaction_sequence.ts`, `src/lib/budget.ts`, `src/lib/cash_flow.ts`, `src/lib/expense/monthly.ts`, `src/lib/networth.ts`, `src/lib/allocation.ts`, `src/lib/bulk_edit.ts`, `src/lib/search/parser/query.grammar`, `src/lib/sheet/interpreter.ts`
