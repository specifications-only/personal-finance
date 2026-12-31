# Fava — Code-Grounded Research Note

- **Repo**: `beancount/fava` | **License**: MIT (`LICENSE`)
- **Stack**: Python 3.11+, Flask 3.1+, Cheroot WSGI, Beancount v3 (`>=3.2.0`), `beangulp>=0.2`, `beanquery`, `msgspec>=0.19`, `watchfiles>=0.20` (`pyproject.toml`); Svelte 5, TypeScript 6, D3 (`d3-array`/`axis`/`hierarchy`/`quadtree`/`scale`/`shape`/`time`), CodeMirror 6 + `web-tree-sitter` Beancount WASM (`frontend/package.json`).

## 1. Thesis & Core Paradigm

- **Plain-text double-entry accounting over Beancount v3**: `.beancount` text files on disk are the sole source of truth—zero relational DB, zero surrogate primary keys.
- **Declarative variance budgeting, not cash envelopes**: Budgets are effective-dated `custom "budget"` directives prorated to exact calendar-day rates and summed over arbitrary report windows (`src/fava/core/budgets.py`). No paycheck funding schedules, zero-based cash envelopes, savings goal buckets, or recurring bill generators.
- **URL-addressable analytical slicing**: Every report and chart shares global URL filters (`time`, `account`, `filter`, `conversion`, `interval`) evaluated over LRU-cached `FilteredLedger` slices (`src/fava/core/__init__.py`).

## 2. Architecture & Sync/Runtime Model

- **Stateless-over-files, stateful-in-memory WSGI server**: `fava.cli:main` (`src/fava/cli.py`) runs Cheroot in production (`--debug` uses Flask dev server), restricts `TRUSTED_HOSTS` to `["localhost", "127.0.0.1"]` on localhost against DNS rebinding (`_trusted_hosts`), and supports `--read-only`, `--incognito`, `--poll-watcher`, and `FAVA_*` env vars.
- **Multi-ledger slug routing & SPA bootstrap**: `create_app()` (`src/fava/application.py`) maintains one `FavaLedger` per file keyed by URL slug (`/<bfile>/...`). Minimal Jinja shells (`src/fava/templates/_layout.html`) embed `#ledger-data` and `#ledger-mtime` JSON scripts; the Svelte 5 SPA (`frontend/src/app.ts`) owns 16 client routes (`frontend/src/reports/routes.ts`) fetching `/<bfile>/api/*` (`src/fava/json_api.py`).
- **Typed JSON API & RFC 9457 errors**: `@api_endpoint` auto-validates query/body args via `msgspec`, returning `SuccessResponse(data, mtime)` or `ProblemDetails(title, status, detail)` (`application/problem+json`, `src/fava/json_api.py:82-104`).
- **Dual-thread file watching + reload**: `WatchfilesWatcher` (`src/fava/core/watcher.py`) runs two daemon threads: `_FilesWatchfilesThread` watching parent dirs **non-recursively** (catching atomic rename-on-save editors) and a recursive watcher for `documents` folders. Falls back to polling `Watcher` if any path component is a symlink (`choose_watcher_for_path`).
- **Live reload & caches**: `FavaLedger.changed()` acquires `_changed_lock`, calls `watcher.check()`, reloads via `load_uncached()`, clears `get_filtered` (`lru_cache(maxsize=16)`) and `get_entry` (`lru_cache(maxsize=16)`), and runs `load_file()` across all 11 `FavaModule` subsystems (`src/fava/core/__init__.py:372-447`). `FilteredLedger.account_journal` uses `lru_cache(maxsize=4)`. Frontend polls `/api/changed` every `5000` ms (`frontend/src/app.ts:116`).
- **Optimistic-locked text mutations**: `FileModule` (`src/fava/core/file.py`) serializes writes (`set_source`, `save_entry_slice`, `delete_entry_slice`, `insert_entries`, `insert_metadata`) under `threading.Lock()` with SHA-256 verification (`ExternallyChangedError`), preserving detected `\r\n`/`\n` newlines. External sync is delegated to Git/Syncthing; `src/fava/ext/auto_commit.py` hooks `after_*` write callbacks for Git auto-commits.

## 3. Data Model & Numeric Precision

| Directive (`src/fava/beans/abc.py`) | Ledger Role & Fava Usage |
|---|---|
| `Open` / `Close` | Declares colon-delimited accounts under 5 roots (`Assets`, `Liabilities`, `Equity`, `Income`, `Expenses`), currency constraints, and `fava-uptodate-indication` metadata (`src/fava/core/accounts.py`). |
| `Transaction` | Atomic zero-sum event (`date`, `flag` `*`/`!`/synthetic `P/S/T/C/U/R/M`, `payee`, `narration`, `tags`, `links`, `meta`, 2+ `Posting`s). Splits = 3+ postings; transfers = postings between `Assets`/`Liabilities`. |
| `Balance` / `Pad` | Point-in-time balance assertions (`diff_amount` triggers failing red dot) and automatic padding directives. |
| `Custom` | Drives `custom "budget"`, `custom "fava-option"` (`fava_options.py`), `custom "fava-sidebar-link"`, and `custom "fava-extension"`. |
| `Commodity` / `Price` | Lot definitions and dated FX/market quotes indexed into `FavaPriceMap` (`src/fava/beans/prices.py`). |
| `Document` / `Note` / `Event` / `Query` | Auto-discovered receipts/statements, dated notes, ScatterPlot milestones, and saved BQL queries. |

- **Entry addressing**: Entries have no DB IDs; API addresses them by content hash (`hash_entry` in `src/fava/beans/funcs.py`) and edits locate text slices via `meta["filename"]` + `meta["lineno"]` (rejecting generated entries whose filename starts with `<` or `lineno == 0`, `src/fava/core/file.py:92-97`).
- **O(1) `CounterInventory`** (`src/fava/core/inventory.py`): Replaces Beancount's list-backed `Inventory` with `dict[tuple[str, Cost | None], Decimal]` (`CounterInventory`) and `dict[str, Decimal]` (`SimpleCounterInventory`), popping keys when `new_num == ZERO`.
- **Numeric precision split**:
  - **Backend**: Exact Python `decimal.Decimal` (28-digit default precision) across `CounterInventory`, `BudgetModule`, `FavaPriceMap`, and `Tree`. `DecimalFormatModule` (`src/fava/core/number.py:31`) caps display precision at `min(precision, 14)` ("half the default precision of Decimal"), deriving per-currency digits from Beancount `DisplayContext` (`Precision.MOST_COMMON`) overridden by `commodities.precisions`.
  - **Wire & Frontend**: `msgspec.json.Encoder` encodes `Decimal` as JSON strings (`src/fava/core/charts.py:57`); `frontend/src/lib/validation.ts:152-160` (`decimal` validator) parses them via `Number(json)` into IEEE-754 `number` for display/D3 scales.
- **Bidirectional `FavaPriceMap`** (`src/fava/beans/prices.py`): Indexes both forward `(base, quote)` and inverse `(quote, base)` (`Decimal(1) / rate`), retains the last quote per day (`_keep_last_per_day`), and performs O(log N) `bisect` date lookups.

## 4. Exact Algorithms & Formulas

### Daily-Prorated Effective-Dated Budgets (`src/fava/core/budgets.py`, `src/fava/util/date.py`)
- Directive: `YYYY-MM-DD custom "budget" <Account> "<period>" <number> <currency>`.
- Supported periods (`get_interval`, `src/fava/util/date.py:302-329`): `day`/`daily`, `week`/`weekly`, `month`/`monthly`, `quarter`/`quarterly`, `year`/`yearly`, plus `fiscal_year`/`fiscal_quarter` when `fiscal-year-end != 12-31` (`FiscalQuarter` requires `fye.start_day == 1`, else raises `FyeHasNoQuartersError`).
- Active budget on `day`: latest directive for `(account, currency)` with `date_start <= day` (`_matching_budgets`); `0.00` disables an earlier rule.
- Exact day-by-day sum across half-open `[date_from, date_to)`:
  $$\text{budget}(a, c, [d_0, d_1)) = \sum_{d \in [d_0, d_1)} \frac{\text{budget}_{a,c}(d).\text{number}}{\text{period.number\_of\_days}(d)}$$
  where `number_of_days(d) = (period.get_next(period.get_prev(d)) - period.get_prev(d)).days` (28/29/30/31-day months, 365/366-day years).
- Hierarchical rollup (`calculate_budget_children`): sums `calculate_budget` over `account` and all descendants matching `account_tester(account, with_children=True)`.
- Cumulative variance (`src/fava/json_api.py:812-835`): Account Report `Balances` (`accumulate=True`) sums actuals over `[date.min, date_range.end)` and budgets over `[first_date_range.begin, date_range.end)`, carrying forward prior unspent budget within the active time filter.

### Clamping, Balance Sheet Capping & Conversions (`tree.py`, `filters.py`, `conversion.py`)
- **Period clamping**: `TimeFilter.apply()` invokes Beancount's `clamp_opt(entries, begin, end, options)`, summarizing pre-period Income/Expenses into retained earnings while keeping Asset/Liability running balances.
- **Balance Sheet `Tree.cap()`** (`src/fava/core/tree.py:235-264`): Closes the sheet by inserting three Equity entries:
  1. `Equity:<current_conversions>` $\leftarrow -\text{AT\_COST}(\text{root.balance\_children})$
  2. `Equity:<unrealized_gains>` $\leftarrow -\text{root.balance\_children}$ (residual after step 1)
  3. `Equity:<current_earnings>` $\leftarrow \text{Income.balance\_children} + \text{Expenses.balance\_children}$
- **Conversions** (`src/fava/core/conversion.py`):

| Strategy | Formula / Rule |
|---|---|
| `UNITS` | Strips cost lot; sums `units.number` per `units.currency`. |
| `AT_COST` | `pos.units.number * pos.cost.number` in `pos.cost.currency` (else `pos.units`). |
| `AT_VALUE` | Market price `(units.currency, cost.currency)` at `date`; **falls back to cost** if unpriced (diverges from Beancount `convert.get_value`). |
| `_CurrencyConversion("C1,C2")` | Sequential `convert_position`: direct `(u, target)` rate, else 2-hop `(u, cost_ccy) * (cost_ccy, target)` via `cost.currency`. |

### BQL, Filter DSL & Exponential-Decay Ranking
- **BQL**: `QueryShell` (`src/fava/core/query_shell.py`) wraps `beanquery` under a `Lock`, whitelists 8 commands (`ALLOWED_SHELL_COMMANDS`), and auto-charts 2-column `(str, Inventory)` as hierarchy and `(date, Inventory)` as line/area (`frontend/src/charts/query-charts.ts`).
- **Date & Advanced Filter Parsers** (`src/fava/util/date_parser.py`, `src/fava/core/filter_parser.py`): Time supports `YYYY`, `YYYY-Q[1-4]`, `YYYY-W##`, `FY####`, variables (`year`, `quarter`, `month`, `week`, `day`, `fiscal_year`, `fiscal_quarter`) with `+/-` offsets and ranges (`start - end`). Advanced filter parses `,` (OR), space (AND), `-` (NOT), `#tag`, `^link`, `key:"regex"`, `key >= N`, `>= N` (`abs(units.number)`), and `any(...)`/`all(...)` posting quantifiers.
- **Payee/Account Decay Ranker** (`src/fava/util/ranking.py`): 1-year half-life `DEFAULT_RATE = math.log(2) / 365`, accumulated in log-space:
  $$s \leftarrow \max(s, r \cdot \text{ordinal}(d)) + \ln\bigl(1 + \exp(-|s - r \cdot \text{ordinal}(d)|)\bigr)$$
  Drives `AttributesModule` (`GET /api/payee_accounts`) alongside last-transaction cloning (`GET /api/payee_transaction` in `frontend/src/entry-forms/Transaction.svelte`).

## 5. UI & Display Paradigms

| View / Component | Visual Mechanics | Budget / Financial UX Signal |
|---|---|---|
| **Interval Tree Table** (`IntervalTreeTable.svelte`, `Diff.svelte`) | Multi-column collapsible matrix (newest-first); column headers drill into `?time=`. | Primary budget view: `actual (+remaining)` green (`diff > 0`) / `(-over)` red; hover shows exact budget. Zero-spend budgeted accounts still render. |
| **Bar Chart** (`BarChart.svelte`, `bar.ts`) | `scaleBand` (capped at last `100` intervals in `src/fava/core/charts.py:137`) + `stackOffsetDiverging` + `Brush` zoom. | Translucent ghost `<rect class="budget" opacity="0.3">` in **Single Bars** mode only. Collapsing tree nodes (`$toggled_accounts`) dynamically merges child series. |
| **Hierarchy Charts** (`Treemap`/`Sunburst`/`Icicle.svelte`) | `d3-hierarchy` treemap/partition; internal nodes with direct postings become synthetic leaves. | Collapse state syncs with `$toggled_accounts`; area/arc proportional to spend. |
| **Line & Area Chart** (`LineChart.svelte`) | `scaleUtc` + `curveStepAfter` (discrete balance jumps) + `d3-quadtree` hover + `Brush`. | SVG `<feColorMatrix type="saturate" values="0.5" x={x(today)}>` desaturates future dates (`BarChart` uses CSS `filter: saturate(50%)`). |
| **Reconciliation Dots** (`src/fava/core/accounts.py`) | Opt-in via `fava-uptodate-indication` on `Open` directive. | `green` (passed `Balance`), `red` (failed `Balance` with `diff_amount`), `yellow` (unasserted txn after last balance) + grey stale dot + one-click `balance` copy. |
| **Import Workbench** (`Import.svelte`, `Extract.svelte`) | Split-pane file list + inline PDF/CSV/QFX preview; modal with `extract_cache` & navigation guard. | Groups entries by Status (`To import`/`Duplicates`), Accounts, or Payee; shows raw `__source__`; saves via `insert-entry` regex (`find_insert_position`). |

## 6. Real-World Bank Quirks & Edge Cases

- **Zero built-in bank parsers or aggregators**: No Plaid, SimpleFIN, OFX, CSV, or BofA parsers live in Fava. `IngestModule` (`src/fava/core/ingest.py`) executes user-supplied `import_config.py` via `runpy.run_path()`, validating `CONFIG: list[beangulp.Importer]` and `HOOKS` via `msgspec`, wrapped in `WrappedImporter` for runtime type checks.
- **Single-file extraction breaks transfer pairing**: `IngestModule.extract()` passes a 1-element list `[(filename, new_entries, account, importer)]` to `HOOKS` (`src/fava/core/ingest.py:404-406`). Pairing a checking withdrawal with a credit-card payment relies on `beangulp`'s `deduplicate(entries, existing=ledger.all_entries)` across ordered saves or custom `HOOKS` logic.
- **Discovery & insertion edge cases**: `import_data()` skips `IGNORE_DIRS` (`.git`, `.venv`, `node_modules`, etc.) and silently skips files `> 8 MiB` (`_FILE_TOO_LARGE_THRESHOLD = 8 * 1024 * 1024`). `find_insert_position()` (`src/fava/core/file.py:534-568`) iterates posting accounts in **reverse order**, ignores `insert-entry` options with `insert_option.date >= entry.date`, and matches descending by date.
- **No built-in rules/ML/LLM**: Automation lives in user Python `HOOKS` (e.g., payee dict in `contrib/personal_ledger/src/personal_ledger/importers.py`), `ExponentialDecayRanker`, or external `smart_importer`.

## 7. Failure Modes & Pitfalls to Prevent

- **Hidden & clipped budgets in `BarChart.svelte`**: (1) `bar_chart_mode` defaults to `"stacked"` (`frontend/src/stores/chart.ts:52`), hiding `.budget` rects on multi-account views until switched to `"single"`; (2) `y_extent` (`BarChart.svelte:68-75`) measures only `d.value`, never `d.budget`, clipping ghost budget bars above max actuals; (3) `ChartModule.interval_totals()` (`src/fava/core/charts.py:163-171`) emits `{}` budgets whenever `accounts` is a `tuple` (e.g., `Net Profit` passing `(Income, Expenses)`).
- **Full-ledger reload bottleneck & stale write windows**: Every file edit triggers full Beancount re-parsing under `_changed_lock`; `save_entry_slice`/`delete_entry_slice` call `watcher.notify()` instead of immediate `load_file()`, leaving a brief stale window until the next poll/request.
- **Encrypted ledgers cannot reload**: `FavaLedger.changed()` returns `False` when `is_encrypted_file(path)` is true (`src/fava/core/__init__.py:495-496`), and `watcher.update()` is skipped.
- **Symlink polling fallback**: Any symlink in the ledger path switches `WatchfilesWatcher` to `Watcher`, which only inspects directory mtimes for document folders (missing in-place file edits).
- **Arbitrary code execution via `import_config.py`**: `runpy.run_path()` executes arbitrary Python in-process—strictly single-user/local-trusted.
- **Frontend IEEE-754 downcast**: `Number(json)` in `frontend/src/lib/validation.ts:154` truncates precision past 53 bits (`~15–17` digits) in browser charts/tables while backend `Decimal` remains exact.

## 8. Key Code Citations

| Area | Relative Repo Path | Key Symbols / Lines |
|---|---|---|
| CLI & WSGI security | `src/fava/cli.py` | `_trusted_hosts`, `main` (Cheroot, `FAVA_*`) |
| Ledger & module lifecycle | `src/fava/core/__init__.py` | `FavaLedger`, `FilteredLedger`, `changed()`, `interval_balances()` |
| Budget proration & rollup | `src/fava/core/budgets.py` | `parse_budgets`, `_matching_budgets`, `calculate_budget`, `calculate_budget_children` |
| Calendar/fiscal intervals | `src/fava/util/date.py`, `src/fava/util/date_parser.py` | `Interval.number_of_days`, `FiscalYearEnd`, `FiscalQuarter`, `get_interval` |
| Fast inventory & conversions | `src/fava/core/inventory.py`, `src/fava/core/conversion.py` | `CounterInventory`, `SimpleCounterInventory`, `AT_COST`, `AT_VALUE`, `convert_position` |
| Account tree & BS capping | `src/fava/core/tree.py` | `Tree`, `TreeNode`, `Tree.cap()`, `Tree.net_profit()` |
| Prices & formatting | `src/fava/beans/prices.py`, `src/fava/core/number.py` | `FavaPriceMap`, `get_locale_format` (`min(precision, 14)`) |
| Optimistic file edits & watcher | `src/fava/core/file.py`, `src/fava/core/watcher.py` | `FileModule`, `find_insert_position`, `WatchfilesWatcher`, `choose_watcher_for_path` |
| Filters, BQL & ranking | `src/fava/core/filters.py`, `src/fava/core/filter_parser.py`, `src/fava/core/query_shell.py`, `src/fava/util/ranking.py` | `TimeFilter`, `parse_filter`, `FavaBQLShell`, `ExponentialDecayRanker` |
| API & charts backend | `src/fava/json_api.py`, `src/fava/core/charts.py`, `src/fava/core/accounts.py` | `ProblemDetails`, `get_account_report`, `ChartModule.interval_totals` (100-cap), `uptodate_status` |
| Ingest pipeline | `src/fava/core/ingest.py` | `load_import_config`, `extract_from_file`, `IngestModule`, `_FILE_TOO_LARGE_THRESHOLD` |
| Frontend charts & caveats | `frontend/src/charts/BarChart.svelte`, `frontend/src/charts/bar.ts`, `frontend/src/charts/LineChart.svelte`, `frontend/src/stores/chart.ts`, `frontend/src/lib/validation.ts` | `y_extent` (L68-75), `bar_chart_mode` (L52), `feColorMatrix`, `decimal` validator |
