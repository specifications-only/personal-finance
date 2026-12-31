# Sure — Technical Distillation

> **Repo:** `we-promise/sure` (active continuation of Maybe Finance) | **License:** AGPL-3.0 | **Stack:** Ruby 3.4.13, Rails 8.1, PostgreSQL (UUID PKs, stored generated columns, advisory locks, optional `pgvector`), Redis + Sidekiq (`sidekiq-cron`, `sidekiq-unique-jobs`), Hotwire (Turbo + Stimulus), ViewComponent (`DS::*`/`UI::*`), Tailwind CSS, Importmap + D3 7.9.0 / `d3-sankey` 0.12.3.

---

## 1. Thesis & Core Paradigm

- **Single-Entry Materialized Ledger + Explicit Transfer Pairing:** Account-centric ledger storing `entries` delegated to `Transaction`, `Valuation`, or `Trade` (`app/models/entry.rb`), with daily `balances` and `holdings` materialized synchronously under row locks (`Balance::Materializer`). Explicit two-leg `Transfer` rows link opposing movements across accounts.
- **Forecast-First Envelopes Adjacent to Real Liquidity:** Monthly `Budget` allocations (`BudgetCategory`) remain pure forecast math—with opt-in materialized rollovers, ring-fenced subcategories, YNAB-style `move_allocation!`, and bill-aware pacing—while real `Available cash − Earmarked for goals = Free cash` is rendered *beside* the plan (`app/models/budget.rb`, `app/views/budgets/_available_cash.html.erb`).
- **Four-Tier Audited Categorization Pipeline:** Deterministic SQL `Rule::Runner` → L2-normalized TF-IDF 3-gram `SimilarMerchantFiller` → pure-Ruby Multinomial/Complement `BayesCategorizer` → capsule-isolated, metered `RubyLLM` structured pipeline, with `DataEnrichment` provenance and per-attribute `locked_attributes`.

---

## 2. Architecture & Sync/Runtime Model

| Subsystem | Mechanism | Key Details |
| :--- | :--- | :--- |
| **Monolith & APIs** | Thin controllers, fat domain models | Rails 8.1 monolith (`self_hosted`/`managed`); `/api/v1` (Doorkeeper OAuth + `X-Api-Key`); JSON-RPC 2.0 Streamable HTTP MCP server (`POST /mcp`); Tauri desktop (`desktop/`) + Flutter mobile (`mobile/`). |
| **Worker Capsules** | Isolated Sidekiq capsules (`config/sidekiq.yml`) | Default capsule (`scheduled`, `high`/`med`/`low_priority`); `ai_chat` capsule (`ai_interactive`); `ai` capsule (`ai_prompt`, `ai_background`). `Ai::Capsule.check!` forbids LLM calls on Puma web threads. |
| **Local-GPU Preemption** | `Ai::Gate` (`app/models/ai/gate.rb`) | When `Setting.ai_local_chat_first` is enabled, tracks host slots; `:interactive` interrupts running `:background`/`:prompt` sockets via `Socket::SHUT_RDWR` (capped at `MAX_INTERRUPTS = 2`) and holds slots while user types; `:background` raises `Ai::Error::Busy` immediately when full. |
| **Bank Sync Pipeline** | `Account::ProviderImportAdapter` | 27+ live providers (Plaid, SimpleFIN, SnapTrade, IBKR, Wise, EnableBanking, Akahu, Up, etc.). Unified choke point for dedup, pending→posted reconciliation, field-lock preservation, and post-sync `Balance::Materializer` + `auto_match_transfers!`. |
| **Concurrency Locks** | PostgreSQL row + advisory locks | `account.lock!` in `Balance::Materializer`; `pg_advisory_xact_lock(1_920_231_276, hashtext(...))` in `Budget::RolloverCalculator`; `pg_try_advisory_xact_lock` + 60s Redis retry guard in `AutoTransferMatchable`; ascending-ID row locks in `move_allocation!`, `Transfer::Matcher`, `merge_with_duplicate!`; family advisory lock in `Rule::Runner`. |
| **AI Routing & Metering** | `Ai::Routes::MATRIX` + `llm_usages` | Permanent feature keys (`chat`, `extract_pdf`, `categorize`, `shadow_categorize`, etc.) bind lane, capabilities, consent, and data manifest. Every HTTP call (including retries/cancels) logs tokens, cache tokens, status, and cost (`config/llm_pricing.yml`) via `Ai::Instrumentation::UsageSubscriber`. |

---

## 3. Data Model & Numeric Precision

PostgreSQL UUID PKs (`gen_random_uuid()`) throughout (`db/schema.rb`). **Sign convention:** negative `entries.amount` = inflow (increases checking, pays down credit card); positive = outflow; `Valuation` stores absolute balances.

| Table | Precision & Key Constraints | Semantics |
| :--- | :--- | :--- |
| `accounts` | `balance`, `cash_balance` `decimal(19,4)`; stored generated `classification` (`'liability'` for `Loan`/`CreditCard`/`OtherLiability`, else `'asset'`); `CHECK cost_basis_method IN ('average','fifo')`. | Delegated `accountable` (6 asset + 3 liability types), `owner_id`, `AccountShare`, `locked_attributes` JSONB. |
| `entries` | `amount` `decimal(19,4)`; partial unique `(account_id, source, external_id)` and `(account_id, idempotency_key)`; `parent_entry_id` for splits. | Delegated `entryable` (`Transaction`/`Valuation`/`Trade`); `excluded`, `user_modified`, `import_locked`, `locked_attributes`, manual `reconciled_status` (`unreconciled`/`cleared`/`reconciled`) + statement `reconciled_at`/`reconciled_by_statement_id`. |
| `transactions` | `extra` JSONB (GIN-indexed, holds provider payloads/pending flags/`exchange_rate`/`manual_merge`/`potential_posted_match`); unique `extra->'goal'->>'pledge_id'`. | `kind` enum (`standard`, `funds_movement`, `cc_payment`, `loan_payment`, `one_time`, `investment_contribution`). `BUDGET_EXCLUDED_KINDS` = `funds_movement`, `one_time`, `cc_payment`; `UNCATEGORIZED_EXCLUDED_KINDS` = `funds_movement`, `cc_payment` (`loan_payment`/`investment_contribution` stay categorizable & budgeted). |
| `trades` / `holding_lots` / `holding_lot_disposals` | `qty` `decimal(34,18)`; `trades.price` `decimal(19,10)`; `trades.fee` `decimal(19,4)`; `unit_cost` `decimal(25,10)`; `manual_total_cost` `decimal(19,4)`. | Supports `average` and `fifo` lot books; `CHECK qty >= 0` (lots), `CHECK qty > 0` (disposals). |
| `balances` | All amounts `decimal(19,4)`; **stored generated columns** `start_balance`, `end_cash_balance`, `end_non_cash_balance`, `end_balance` using `flows_factor` (`+1` / `-1`). | Unique `(account_id, date, currency)`; batch-upserted in slices of `PERSIST_BATCH_SIZE = 2_000`. |
| `budgets` / `budget_categories` | `decimal(19,4)`; `CHECK rolled_over_amount >= 0`; partial unique `(family_id, start_date, end_date)` shared vs `(..., user_id)` personal. | Custom `month_start_day` (1–28); household (`user_id: NULL`) + personal budgets. |
| `exchange_rates` / `llm_usages` | `exchange_rates.rate` unbounded `decimal` (`CHECK rate > 0 AND rate <> 'NaN' AND rate::text <> 'Infinity'`); `llm_usages.estimated_cost` `decimal(10,6)`. | Unique `(from_currency, to_currency, date)`. |

**Currency Safety (`lib/money.rb`):** `Money` wraps `BigDecimal`. `strict_currency?` raises `Money::CurrencyMismatchError` in dev/test; in **production**, it warns/reports up to `REPORTED_MISMATCHES_LIMIT = 500` unique call sites and falls back to legacy behavior to avoid crashing live views. `exchange_to` checks `custom_rate` first, else `ExchangeRate.find_or_fetch_rate`, raising `ConversionError` on missing/`<= 0` rates.

---

## 4. Exact Algorithms & Formulas

- **Balance & Lot Materialization (`app/models/balance/materializer.rb`, `app/models/holding/lot_book.rb`):**
  - **Forward vs Reverse:** Manual accounts materialize forward from opening anchor (supports incremental `window_start_date`); linked accounts materialize backward from live provider balance. Linked accounts without provider holdings snapshots derive holdings forward from trades—falling back to `:reverse` per security if forward `qty` ever goes negative (`incomplete_security_ids`, e.g., Plaid's 2-year trade window).
  - **Lot Book (`Holding::LotBook`):** Exact `BigDecimal` FIFO or pro-rata average cost; states pool cost to `COST_DIGITS = 34` significant digits on buys/splits after sales to prevent BigDecimal 3.3 quotient precision explosion; `OPENING_RESIDUAL_BOUND = 1e-12`; full liquidation resets pool to clean basis.
- **Budget Rollover & Bill-Aware Pacing (`app/models/budget/rollover_calculator.rb`, `app/models/budget_category.rb`):**
  - Forward chain serialized by `pg_advisory_xact_lock`, short-circuited by PostgreSQL `md5(string_agg(rows::text, '|' ORDER BY rows.id))` fingerprint cache. Per non-inheriting category: $\text{leftover} = \max(0, \text{budgeted} + \text{incoming} - \text{actual})$ (parent subtracts ring-fenced children's budget & actual to prevent double rollover). Currency change breaks carry (`0`). Upserts `update_only: %w[rolled_over_amount updated_at]`.
  - **Bill-excluded near-limit (`NEAR_LIMIT_PERCENT = 90`):** $\text{unplanned} = \text{spent} - \text{bills\_paid}$; warns iff $\text{unplanned} > 0 \land \frac{\text{unplanned}}{\text{available} + \text{unplanned}} \times 100 \ge 90$. Daily safe spend: $\text{available\_to\_spend} / \text{days\_remaining}$.
- **Transfer Auto-Matching (`app/models/family/auto_transfer_matchable.rb`, `app/models/transfer/matcher.rb`):**
  - 2-branch SQL `UNION ALL` ordered by `match_rank` (`0` = exact same-currency opposite amounts, `1` = cross-currency FX band), then shared bank reference (excluding 8-digit date strings `REFERENCE_DATE_PATTERN`), then `ABS(date_diff)`:
    - Auto-match: `date_window = 4` days, `DEFAULT_EXCHANGE_RATE_TOLERANCE = 0.10` (env cap `0.50`), restricts cross-currency to linked accounts or prior confirmed routes, requires compatible categories & common writer; exact matches displace pending cross-currency guesses under `FOR UPDATE NOWAIT`.
    - Manual dialog: `DATE_WINDOW = 30` days, tolerance `>= 0.10`. Inline "Transfer?" hint: `2` days, `0.03` (3%).
    - Cross-currency FX lookup prefers direct `(outflow→inflow)` rate, else derives through family currency: $\frac{\text{rate}(\text{out}\to\text{fam})}{\text{rate}(\text{in}\to\text{fam})}$, testing $\left|\frac{\text{inflow}}{\text{outflow} \times \text{rate}}\right| \in [1-\tau, 1+\tau]$.
- **Paycheck Planner (`app/models/recurring_transaction/paycheck_planner.rb`):**
  - Uses only manually declared income (`bill_type: :income, manual: true`) to slice windows `[today, payday_1), [payday_1, payday_2), ...`.
  - Leading bridge window (`income == 0`) compares `obligation_total` against Depository `cash_on_hand` (excluding tax-advantaged/report-excluded accounts; returns `nil` if any account lacks FX rate so unknown ≠ broke).
  - Chronologically funds each bill from its home window's `available[home]`; any `uncovered` overflow cascades backward into earlier income-bearing paychecks (`nearest first`), piling unabsorbable shortfall onto the earliest paycheck to surface deficits immediately.
- **TF-IDF Near-Duplicate Matcher (`app/models/family/similar_matcher.rb`, `bayes_settings.rb`):**
  - Strips digits and alphanumeric reference codes (`CODE = /\A(?=.*\p{L})(?=(?:.*\p{N}){2})/`), indexes words + padded character 3-grams (`GRAM = 3`), drops features with $\text{df} > \max(\lfloor N \cdot \text{common\_share} \rfloor, 50)$ (`MIN_DOCUMENT_CAP = 50`). Sublinear TF-IDF $(1 + \ln \text{tf}) \cdot (\ln \frac{N+1}{\text{df}+1} + 1)$, L2-normalized per view, averaged cosine (`weight * pool_weight / 2`). Copies merchant if $\ge 2$ neighbors (`similar_min_neighbours`, `similar_threshold = 0.9`) agree unanimously.
- **Multinomial / Complement Naive Bayes (`app/models/family/bayes_categorizer.rb`):**
  - Requires `MIN_TRAINING_TRANSACTIONS = 20`, `MIN_CATEGORIES = 2`, `min_category_examples = 5`, caps at `5_000` newest txns, excludes unconfirmed self-labels for `90` days (`skip_self_labels: true`) to prevent confirmation loops. Defaults to multinomial NB (`complement: false`, `smoothing: 1.0`, `threshold: 0.7`), tunable to Complement NB (Rennie et al. 2003):
    $$\log P(c) \mp \sum_t \log \frac{\text{count}_t(\cdot) + \alpha}{\text{total}_{f(t)}(\cdot) + \alpha |V_{f(t)}|} \mp \log P(\text{dir} \mid \cdot) \mp \log \mathcal{N}(\log_{10}|a|; \mu, \sigma^2)$$
    with empirical-Bayes variance shrinkage ($\sigma^2 = \frac{n s^2 + 2 s_{\text{all}}^2}{n + 2}$, floor `0.001`) and z-score clamp `AMOUNT_MAX_Z = 3.0`, softmax-normalized.
- **Deterministic Rules & Goal Pledges (`app/models/rule/runner.rb`, `app/models/rule/registry/transaction_resource.rb`, `app/models/goal_pledge.rb`):**
  - `Rule::Runner` evaluates top-to-bottom under a family PostgreSQL advisory lock (`MD5("rule_runner:#{family_id}") % 2**62`) with **10 condition filters** (`TransactionName` w/ `Rule::SafeRegex`, `Amount`, `Type`, `Merchant`, `Category`, `Tag`, `Details`, `AdditionalDetail`, `Notes`, `Account`) and **15 action executors** (including `SplitTransaction`, `SetAsTransferOrPayment`, `FillSimilarMerchants`, `BayesCategorize`, `AutoCategorize`, `AutoDetectMerchants`). Per-attribute `Claims` enforce top-rule-wins (except additive tags); `stop_processing` halts downstream rules.
  - `GoalPledge` (`DEFAULT_WINDOW_DAYS = 7`) auto-reconciles deposits against posted inflows, deposit trades, or non-investment `Valuation` positive deltas within `[created_at − 5d, max(created_at + 5d, expires_at)]` and amount tolerance `±$0.50 OR ±1%` (idempotent via unique `transactions.extra->'goal'->>'pledge_id'`).
- **Spending vs Normal (`app/models/income_statement/spending_comparison.rb`):**
  - Net spend = `max(0, expense - refund)` per category; `BASELINE_LENGTH = 1 year`, `MIN_BASELINE_DAYS = 28`, `MIN_CHANGE = 1`. For unfinished periods, averages the exact same elapsed day count from the 12 preceding month starts so day-1 rent matches day-1 rent; collapses subcategories into parent box if refund clamping makes children exceed parent total.

---

## 5. UI & Display Paradigms

Zero heavy charting wrappers—all interactive charts are custom **D3 7.9.0 / `d3-sankey`** Stimulus controllers paired with pure-SVG ViewComponents (`DS::Sparkline`, `DS::ProgressRing`), light/dark CSS tokens, and global `privacy-sensitive` blur:

| Surface | Primary Files | Visual Encodings & Interaction |
| :--- | :--- | :--- |
| **Budgets & Liquidity** | `app/views/budgets/_available_cash.html.erb`, `app/views/budget_categories/_budget_category.html.erb` | Interactive category donut + Budgeted/Actual tabs; Over-Budget vs On-Track envelope cards with bill-aware `Near limit` badge, rollover, `bills_reserved`, `$X/day left for N days`, Move Money modal; adjacent **Available − Earmarked = Free Cash** card. |
| **Dashboard Masonry** | `app/views/pages/dashboard.html.erb`, `sankey_chart_controller.js`, `spending_chart_controller.js` | Drag-reorderable half/full-width widgets (`208`/`288`/`416px` presets): Net Worth area/line; click-to-zoom multi-column **Cash Flow Sankey** (`Income → Cash Flow → Categories → Subcategories / Invested / Surplus`); cumulative **Spending Trend** elapsed-day overlay (vs 1–5 prior months); 6-mo grouped Money Flow bars; dual-ring Cashflow Donut; Proactive Insights feed. |
| **Reports** | `app/views/reports/_spending_vs_normal.html.erb`, `spending_treemap_controller.js` | **Spending vs Normal Treemap** (sized by net spend, shaded on 6-step diverging deviation palette) paired with CSS-subgrid diverging dollar-change bars; multi-series category trends; Net Worth stacked breakdown; Print/CSV/Google Sheets exports. |
| **Bills & Goals** | `app/views/bills/_month_pulse.html.erb`, `bills/paycheck.html.erb`, `goals/card_component.html.erb` | **Bills Month Pulse** (`$X left to pay`, `paid \| overdue \| upcoming` 6px bar, 4-up Next Up strip), 12-mo `DS::Sparkline` per bill, Paycheck Waterfall (bridge/reserve/shortfall cards), Goal `DS::ProgressRing` + compounding projection chart. |

---

## 6. Real-World Bank Quirks & Edge Cases

- **Bank of America / SimpleFIN Liability Sign Inversion (`app/models/simplefin_account/processor.rb`, `overpayment_analyzer.rb`):**
  - BofA Visa SimpleFIN feeds send **both `current_balance` and `available_balance` negative when debt is owed** (`-1200`, `-5000`) and both positive when overpaid (`+75`, `+5000`). Precedence: (1) `Loan` always trusts `observed.abs` (avoids analyzer returning `:unknown` and inverting loans into assets); (2) per-account `balance_sign_override` (`debt`/`credit`); (3) `OverpaymentAnalyzer` (120d window, `min_txns: 10`, `min_payments: 2`, `statement_guard_days: 5`, `7d` sticky cache, 10%/$5 net-vs-balance sanity check); (4) sign-only fallback (`both negative → +abs`, `both positive → -abs`, else `-observed`).
- **Pending → Posted Reconciliation (`app/models/account/provider_import_adapter.rb`, `app/models/transaction.rb`):**
  - Priority 1: Plaid explicit `pending_transaction_id`. Priority 2: backward-only exact amount+currency match (`date_window: 8`, only claims when **unambiguously 1 candidate**), preserving original pending date and recording `extra["auto_claimed_pending_ids"]`.
  - Same-ID ASPSPs (e.g., Revolut Italy via Enable Banking): explicitly clears stale pending flags even on `user_modified` entries.
  - Tip adjustments (post-save suggestions, never auto-claimed): medium confidence (`≤30%` higher posted, 3d window, unique merchant OR 3-word name) and low confidence (`>30%–100%`, requires BOTH merchant AND name) stored in `extra["potential_posted_match"]` for manual `merge_with_duplicate!`. Abandoned holds auto-excluded after 8 days (`Entry.stale_pending(days: 8)`).
- **Merchant + Raw Descriptor Preservation:** US Plaid/SimpleFIN feeds concatenate `"#{merchant_name} - #{original_description}"`; `keep_name_sources` prevents refreshing provider `extra` from breaking `=`/`!=` rules on protected entries.
- **Provider Quirks Handled Explicitly:** SnapTrade/Wealthsimple mislabeling bank deposits as `CONTRIBUTION` (gated to `investment? || crypto?`); split parents stay excluded from analytics (`excluding_split_parents`) but visible to bill matchers (`not_excluded_or_split_parent`); no OFX/QFX/MT940 parsers (uses CSV + 4-mode AI PDF extraction ladder `:pdf → :text → :images → :ocr`).

---

## 7. Failure Modes & Pitfalls to Prevent

1. **Lock-Order Deadlocks Across Budget/Transfer/Merge Flows:** Sure explicitly prevents deadlocks by (a) never calling `RolloverCalculator` (advisory lock) inside `move_allocation!` (row locks); (b) locking multiple rows in deterministic ascending `id` order (`move_allocation!`, `Transfer::Matcher#lock_and_reload!`, `merge_with_duplicate!`); (c) using `FOR UPDATE NOWAIT` + savepoints (`requires_new: true`) when displacing pending cross-currency transfers so PostgreSQL `RecordNotUnique` / `LockWaitTimeout` never aborts outer transactions (`PG::InFailedSqlTransaction`).
2. **Production Currency Mismatch Silent Fallback:** Because `Money.strict_currency?` is off in production, an unexchanged arithmetic bug logs a warning and silently computes wrong cross-currency figures—keep strict mode tested in CI.
3. **Self-Reinforcing Auto-Categorization Loops:** Without `skip_self_labels` (90-day grace) and `supersede_automatic_category_claims!`, Bayes/SimilarMatcher retrain on their own unconfirmed guesses and cement errors.
4. **PostgreSQL Boolean Cast Crash on Dirty JSONB:** `Transaction.pending_sql` avoids `(...->>'pending')::boolean` because an unexpected string (`"maybe"`) aborts the entire SQL query; uses `COALESCE(..., '') NOT IN (...)` matching ActiveModel's `FALSE_VALUES`.
5. **Re-Importing Matched Transfer Legs & Clobbering `kind`:** A provider re-importing a negative Loan leg would re-classify it as `loan_payment` and double-count both legs in budgets; `ProviderImportAdapter` derives `kind` from `transfer.kind_for_leg` on confirmed transfers.
6. **Bulk `update_all` Cache Drift:** Direct SQL updates skip `touch: true`, leaving `Family#entries_cache_version` stale; `Transaction.reassign_category!` locks `FOR UPDATE`, captures `RETURNING id`, supersedes AI/Bayes claims, and touches entries in 5,000-row batches.

---

## 8. Key Code Citations

- **Schema & Money:** `db/schema.rb`, `lib/money.rb`, `config/sidekiq.yml`, `config/importmap.rb`, `config/llm_pricing.yml`
- **Ledger, Materialization & Lots:** `app/models/entry.rb`, `app/models/transaction.rb`, `app/models/balance/materializer.rb`, `app/models/holding/lot_book.rb`, `app/models/holding/cost_basis_reconciler.rb`
- **Budgets, Goals & Paycheck Planner:** `app/models/budget.rb`, `app/models/budget_category.rb`, `app/models/budget/rollover_calculator.rb`, `app/models/goal.rb`, `app/models/goal_pledge.rb`, `app/models/recurring_transaction/paycheck_planner.rb`
- **Ingestion, Transfers & BofA/SimpleFIN:** `app/models/account/provider_import_adapter.rb`, `app/models/transfer/matcher.rb`, `app/models/family/auto_transfer_matchable.rb`, `app/models/simplefin_account/processor.rb`, `app/models/simplefin_account/liabilities/overpayment_analyzer.rb`
- **Rules, Local ML & AI Pipeline:** `app/models/rule/runner.rb`, `app/models/rule/registry/transaction_resource.rb`, `app/models/family/similar_matcher.rb`, `app/models/family/similar_merchant_filler.rb`, `app/models/family/bayes_categorizer.rb`, `app/models/family/bayes_settings.rb`, `app/models/ai/routes.rb`, `app/models/ai/gate.rb`, `app/models/ai/instrumentation/usage_subscriber.rb`, `app/models/transaction/category_provenance.rb`
- **Analytics & Views:** `app/models/income_statement/spending_comparison.rb`, `app/models/income_statement/sankey.rb`, `app/views/budgets/_available_cash.html.erb`, `app/views/bills/_month_pulse.html.erb`, `app/views/reports/_spending_vs_normal.html.erb`
