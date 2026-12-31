# Wallos — Technical Distillation

> **Repo:** `ellite/Wallos` (`v6.2.1`, `version.txt`) | **License:** GPL-3.0 | **Stack:** Zero-framework PHP 8.3 (`php-fpm`), direct `SQLite3` (`db/wallos.db`), Nginx, `dcron`, vanilla ES6 JS, vendored ApexCharts (`scripts/libs/apexcharts.min.js`), PWA service worker.

---

## 1. Thesis & Core Paradigm

- **Fixed-Obligation Scheduler, Not a Ledger:** Wallos deliberately omits accounts, balances, bank transactions, splits, and transfers. Instead, it models active/inactive recurring commitments (`subscriptions`) and advances each row's `next_payment` date in place.
- **Dual Fixed-Cost Budgeting:** Pairs a **normalized monthly burn-rate cap** (`user.budget`) with a **paycheck-aligned cash-requirement period budget** (`user.period_budget` + `use_custom_period`), answering *"how much cash must sit in checking from today until my next payday?"*
- **Zero-Framework Single-Container Footprint:** No Composer, no ORM, no Node bundler, no external DB—pure server-rendered PHP scripts opening SQLite directly, 77 transactional PHP migrations, `dcron` jobs, and a REST API reusing web endpoints via a session bridge (`includes/api_bridge.php`).

---

## 2. Architecture & Sync/Runtime Model

| Component | Mechanism | Key Details |
| :--- | :--- | :--- |
| **Container & Boot** | `Dockerfile` + `startup.sh` + `nginx.conf` | Alpine (`php:8.3-fpm-alpine` + `nginx` + `dcron` + `dumb-init`). On boot: creates `wallos.db` if missing/empty (`createdatabase.php`), runs pending migrations, installs `/etc/wallos/cronjobs`, and warms `updatenextpayment.php`, `updateexchange.php`, `checkforupdates.php`. Nginx sets `fastcgi_read_timeout 330s` for AI routes and blocks `*.db`, `/includes/`, `/.tmp/`. |
| **DB Access & Migrations** | Direct `SQLite3` (`includes/connect.php`, `includes/run_migrations.php`) | Opens `db/wallos.db` with `busyTimeout(5000)`. Requires SQLite `>= 3.16.0`. Runs 77 migration scripts (`migrations/000001.php`–`000078.php`, with `000049.php` absent), each wrapped in `BEGIN IMMEDIATE` / `COMMIT`. |
| **API Reuse Bridge** | `includes/api_bridge.php` | Validates `X-API-Key` (or `api_key` param), rejects masked secret placeholder `"********"`, aborts real session + strips `Set-Cookie`, populates transient in-memory `$_SESSION`, `chdir`s into `endpoints/`, and `require`s the web AJAX handler. |
| **Cron Topology (`cronjobs`)** | Standalone CLI PHP (`timeout 300`) | Daily: `01:00` `updatenextpayment.php`, `02:00` `updateexchange.php` (guarded by `wallos_rates_refreshed_today()`), `03:00` `cleanupresettokens.php`, `08:00` `sendcancellationnotifications.php`, `09:00` `sendnotifications.php`. Every 2m: verification/reset mail queues. Every 6h: `checkforupdates.php`. Weekly Mon `01:30`: `storetotalyearlycost.php`. Weekly Mon `03:30` / Monthly 1st `04:00`: `generaterecommendations.php`. |
| **SSRF Hardening** | `includes/ssrf_helper.php` | Blocks RFC 1918, RFC 6598 CGNAT (`100.64.0.0/10`), and embedded IPv4 in IPv6 transition forms (`::ffff:`, NAT64 `64:ff9b::`, 6to4 `2002::`, Teredo `2001::`); pins resolved IP via `CURLOPT_RESOLVE`; optional `SSRF_ALLOWLIST` env/DB override for local Ollama/webhooks. |

---

## 3. Data Model & Numeric Precision

Multi-tenancy is retrofitted via `user_id` (`id = 1` admin). Base schema in `endpoints/cronjobs/createdatabase.php` extended by 77 migrations:

| Table | Key Columns & Storage Types | Semantics |
| :--- | :--- | :--- |
| `subscriptions` | `price` **`REAL NOT NULL`**, `currency_id`, `cycle` (`1`=Daily, `2`=Weekly, `3`=Monthly, `4`=Yearly, `5`=One-time), `frequency` (`1..366`), `start_date`, `next_payment` (`DATE`), `anchor_date`, `auto_renew` (`1`/`0`), `paid_at`, `inactive`, `cancellation_date`, `replacement_subscription_id`, `folder_id`, `payment_method_id`, `category_id`, `payer_user_id`, `notify`, `notify_days_before` (`-1` global / `0..180`). | Active/inactive obligation rows; `next_payment` mutated in place on renewal. Indexed on `(user_id, inactive, next_payment)` and `(user_id, notify, inactive)`. |
| `subscription_categories` / `subscription_payers` | Junction tables (`migrations/000060.php`, `000061.php`). | Multi-category & shared-payer splits; primary `category_id`/`payer_user_id` columns on `subscriptions` mirror the first item for legacy sort/API compatibility. |
| `currencies` & `fixer` | `currencies.rate` stored as **`TEXT NOT NULL`** (relative to `user.main_currency = 1.0`), cast to PHP `(float)` in `WeakMap`-cached `wallos_currency_rates()`. | `fixer.provider`: `0`=Fixer.io, `1`=APILayer Fixer, `2`=Frankfurter (keyless ECB), `3`=AllRatesToday (keyless ECB). |
| `user` | `main_currency`, `budget` (monthly cap), `period_budget`, `budget_period_type`, `budget_period_anchor_date`, `budget_period_second_day`, `use_custom_period`, `api_key`, separate read-only `ical_token`. | Stores both budgeting modes and user display toggles. |
| `total_yearly_cost` | `user_id`, `date`, `cost` (`REAL`), `currency`. | Weekly annualized burn-rate snapshots (1 row/user/day) powering the cost trend chart. |
| `categories` / `folders` / `household` / `payment_methods` | Per-user lookup tables (17 seeded categories; lowest `id` acts as sentinel "No category"; colored `folders` pockets; 31 payment-rail labels with no balances). | Orthogonal grouping (`folder_id` vs multi-category) and per-payer email routing. |
| `ai_settings` / `ai_recommendations` + 11 notification tables | Per-user LLM configs (`chatgpt`, `gemini`, `openrouter`, `ollama`, `openai-compatible`) & generated advice; 11 outbound alert channel configs (SMTP, Discord, Telegram, Gotify, Pushover, Ntfy, Mattermost, PushPlus, ServerChan, WebPush VAPID, Webhooks). | Scheduled overlap audits + payment/cancellation/payday alerts. |

**Numeric Precision Reality:** All monetary values are IEEE-754 64-bit floats (`SQLite REAL` + PHP `float`); `currencies.rate` is stored as `TEXT` and cast to `(float)`. Zero integer-cents, `DECIMAL`, or `bcmath` arithmetic exists anywhere in the repo. `PRAGMA foreign_keys = ON` is never enabled in `includes/connect.php`.

---

## 4. Exact Algorithms & Formulas

- **Monthly Burn-Rate Normalization (`getPricePerMonth()` in `includes/stats_calculations.php` & duplicated in 3+ files):**
  - Daily (`cycle=1`): $\text{price} \times \frac{30}{f}$; Weekly (`cycle=2`): $\text{price} \times \frac{4.35}{f}$; Monthly (`cycle=3`): $\frac{\text{price}}{f}$; Yearly (`cycle=4`): $\frac{\text{price}}{12 f}$; One-time (`cycle=5`): $0$.
  - Annualized cost: $\text{totalCostPerMonth} \times 12$; Cost/day: $\frac{\text{totalCostPerMonth} \times 12}{365.25}$; Lifetime spend (`includes/stats_extra_calculations.php`): $\text{monthlyPrice} \times \frac{\text{daysActive}}{30.44}$.
- **Anchor-Date Drift-Free Scheduling (`includes/payment_schedule.php`):**
  - `wallos_add_months($date, $months, $day)`: sets day to `1`, adds `$months`, clamps to `min($day, format('t'))`, preserving true billing day across short months (`Jan 31 → Feb 28 → Mar 31`).
  - `wallos_anchor_day($anchorDate, $nextPayment)`: trusts `anchor_date` only while `min($anchorDay, format('t')) === $nextDay` (external edits to `next_payment` override stale anchors).
  - `wallos_advance_payment()`: steps from `$original` via `$safety * $months * $frequency` (bounded at `10000` iterations, throwing `RuntimeException` if exceeded or non-advancing).
- **Self-Resetting `paid_at` Cycle Detection (`includes/payment_schedule.php` `isPaidThisCycle`):**
  - Marking paid writes today to `paid_at` without modifying `next_payment`. Computes `[start, end] = wallos_billing_period(...)`: if `today > next_payment` (overdue), paid iff `paid_at ∈ [next_payment, shift(next_payment, +1)]`; otherwise paid iff `paid_at ∈ [period[0], next_payment]`. Automatically resets when `next_payment` advances.
- **Paycheck-Aligned Cash Requirement (`includes/budget_period_calculations.php`):**
  - `getActiveBudgetPeriod()` supports `weekly` (7d), `fortnightly` (14d), `monthly` (clamped anchor day), and `semimonthly` (`anchorDay` + `secondDay` where `31` = month end; `getSemiMonthlyPeriodStarts()` deduplicates clamped dates so Feb 30/31 doesn't collapse to a 0-day period).
  - `computeAmountNeededInPeriod()`: walks actual occurrences (`getSubscriptionOccurrencesInRange()`) in `[today, periodEnd]` (`safetyCounter <= 10000`). Includes one-time items (`cycle=5`) due in range; non-auto-renew items (`auto_renew=0`) only count on their explicit `next_payment`.
  - Calendar month remaining payments (`includes/payments_due.php`): `intdiv($daysRemaining - 1, $interval) + 1` (`interval = f` for daily, `7*f` for weekly, `1` for monthly/yearly).
- **FX Conversion & Rebasing (`includes/currency_rates.php`, `endpoints/cronjobs/updateexchange.php`):**
  - Stored `rate` = foreign units per `1` main currency. Conversion: `wallos_convert_price = (float) $price / $rate`. Cached per `SQLite3` connection in a PHP `WeakMap`.
  - Switching `main_currency` calls `wallos_rebase_currency_rates()`: sets new base to `1.0` and divides all other rates by old base rate (`rate / :base`). Fixer/APILayer responses (base `EUR`) divide each rate by `$apiData['rates'][$mainCurrencyCode]`.
- **Fractional Splits, Net Savings & Price Histogram:**
  - Multi-payer / multi-category splits divide evenly (`fullPrice / N`, `fullPrice / M`); filtered stats multiply by overlap fraction `(|selected ∩ assigned| / |assigned|)`.
  - Net realized savings (`stats_calculations.php`): sums monthly cost of `inactive = 1` items, then subtracts each unique `replacement_subscription_id`'s monthly cost once.
  - Price histogram (`includes/price_histogram.php` `wallos_price_histogram`): Sturges' rule equal-width bins $k = \min(20, \lceil \log_2 n + 1 \rceil)$, scale-invariant across currencies.

- **Payday Summary & Scheduled LLM Overlap Audit (`endpoints/cronjobs/sendnotifications.php`, `endpoints/ai/generate_recommendations.php`):**
  - When `period_summary_at_period_start = 1`, daily notification cron detects `$today == $activeBudgetPeriod['start']` and sends `amount_for_pay_period` + `remaining` even on days without individual renewals.
  - LLM advisor serializes active recurring rows (excluding one-time items from cancellation advice) for 3–7 structured JSON savings tips targeting bundle overlaps, family-plan consolidation (gated on `>= 2` household members), and monthly-to-annual billing arbitrage.

---

## 5. UI & Display Paradigms

All 12 statistics charts render client-side via vendored **ApexCharts** (`scripts/stats.js`) driven by CSS theme variables (`--main-color`, `--text-color`, `--box-border-color`, `--error-color`):

| Page | Primary Files | Visual Encodings & Display Personalization |
| :--- | :--- | :--- |
| **Dashboard** | `index.php`, `includes/upcoming_payments.php`, `upcoming_cancellations.php` | Overdue Manual Renewals (hides `isPaidThisCycle`); Upcoming Payments (limit 3/5/10/20); Upcoming Cancellations; collapsible AI Recommendations accordion; 4 summary strips (Monthly Budget, Pay Period Budget w/ date range, Active Burn Rate, Net Realized Savings). |
| **Subscriptions** | `subscriptions.php`, `includes/list_subscriptions.php`, `subscription_details_popup.php` | Colored **Folder ("Pocket") Cards** (`--folder-color`, unfiltered count + monthly subtotal); List vs Flip-Card Grid toggle + mobile swipe trays; optional per-card **billing-cycle progress bar** (`getSubscriptionProgress()`); converted monthly + parenthetical native price; Bulk Edit toolbar; Markdown notes modal. |
| **Dual-Frame Calendar** | `calendar.php`, `scripts/calendar.js`, `api/subscriptions/get_ical_feed.php` | Standard month grid OR **Paycheck Period Grid** spanning month boundaries with short-month stamps on cell 1 and the 1st of crossed months (120-period lookback); over-budget warning banner; 3-KPI strip (count, frame total, remaining from today); read-only `ical_token` `.ics` feed (`RFC 5545` 75-octet folding + `VALARM`). |
| **Statistics** | `stats.php`, `scripts/stats.js`, `includes/price_histogram.php` | Smooth gradient Area Trend (dots only at all-time min/max); **12-Month Projected Cost** bars with red dashed `annotations.yaxis` budget line + `heaviest_month`/`months_over_budget` tiles; up to 7 interactive 55%-hole Donuts with clickable HTML pill legends (`.graph-legend`); Sturges Price Histogram; New-Per-Year bars; Top-10 Lifetime Spend horizontal bars. |
| **Display Toggles** | `includes/getsettings.php` | Independent user toggles: `monthly_price`, `convert_currency`, `show_original_price`, `show_subscription_progress`, `hide_disabled`, `disabled_to_bottom`, `week_starts_sunday`, `mobile_nav`. |

---

## 6. Real-World Bank Quirks & Edge Cases

- **Zero Bank Connectivity / Ingestion:** No Plaid, SimpleFIN, GoCardless, OFX/QFX, MT940, PDF, or Bank of America CSV parser; zero transaction deduplication or transfer matching. Data enters via UI forms, REST API (`api/subscriptions/set_subscriptions.php`), or atomic account JSON import (`wallos-user-data` v1 in `includes/user_data_transfer.php`: `WALLOS_DATA_MAX_BYTES = 20 MB`, `WALLOS_DATA_MAX_RECORDS = 5000`, `WALLOS_DATA_MAX_IMAGE_BYTES = 2 MB`, `WALLOS_DATA_MAX_IMAGE_PIXELS = 4_000_000` GD re-encode; strips secrets/API keys). CSV (`endpoints/subscriptions/export.php`) is **export-only** (RFC 4180 + UTF-8 BOM for Excel).
- **FX Provider Real-World Quirks (`updateexchange.php`):** Keyless ECB providers (`frankfurter.dev`, `allratestoday.com`) omit non-ECB currencies; Wallos tracks unpriced currencies in `$apiData['held']` and leaves prior rates intact rather than zeroing them, and surfaces Frankfurter's HTTP 422 invalid-currency wording directly.
- **AI Client Resilience (`includes/ai_client.php`):** 300s cURL timeout (`session_write_close()` prevents PHP session-lock starvation during slow local Ollama inference); `ai_decode_provider_response()` handles concatenated JSON / SSE delta fragments; `ai_extract_json()` strips Markdown fences and extracts the first complete balanced JSON document.
- **Date Clamping & Overdue Edge Cases:** Handles Feb 28/29 clamping for monthly/yearly anchors and semimonthly paydays (`30` + `31` collapsing to single Feb 28 start), plus overdue `paid_at` matching forward from missed due dates.

---

## 7. Failure Modes & Pitfalls to Prevent

1. **Silent 1:1 FX Mixing on Missing/Zero Rates:** `wallos_convert_price()` (`includes/currency_rates.php:100-110`) returns `(float) $price` untouched if a currency has no rate or `rate == 0`, silently adding unconverted foreign figures (e.g., JPY into USD) into totals.
2. **Snapshot-Over-Snapshot Mislabeled as "Month-over-Month":** `storetotalyearlycost.php` runs **weekly** (`30 1 * * 1`), yet `stats_extra_calculations.php:145-153` computes `$monthOverMonthDelta` by subtracting the last two points in `$totalMonthlyCostDataPoints`—yielding a **week-over-week** delta in normal operation.
3. **Inconsistent Conversion Constants & Split-Filter Leakage:** Four different time factors coexist (`30` days/mo & `4.35` wks/mo = `52.2` wks/yr in `getPricePerMonth`; `30.44` days/mo in lifetime spend; `365.25` days/yr in `costPerDay`). Furthermore, `stats_extra_calculations.php` and `computeAmountNeededInPeriod()` omit `$memberShare` fractional weighting applied in `stats_calculations.php`, and the 12-month projection loop ignores `auto_renew = 0` (projecting manual-renewal subscriptions forward indefinitely, unlike `budget_period_calculations.php`).
4. **Plaintext Fixer.io API Key & Unguarded Response Read:** `updateexchange.php:85` calls `http://data.fixer.io/...` over plaintext HTTP (leaking `access_key`), and line `105` reads `$apiData['rates'][$mainCurrencyCode]` *before* the `isset($apiData['rates'])` check on line `108` (PHP warning / null division on failed response).
5. **Unenforced SQLite Foreign Keys & Schema Typo:** `includes/connect.php` never runs `PRAGMA foreign_keys = ON`, and `createdatabase.php:48` omits a comma between two `FOREIGN KEY` constraints on `subscriptions`.
6. **Copy-Pasted Business Logic & Float Precision:** `getPricePerMonth()` is duplicated across 4+ files (`stats_calculations.php`, `list_subscriptions.php`, `storetotalyearlycost.php`, `generaterecommendations.php`), risking divergence; float `REAL` storage accumulates rounding noise over multi-year aggregates.
7. **Historical Spend Distortion:** Because `subscriptions` mutates `next_payment` and `price` in place with no transaction history, lifetime spend extrapolates backward from `start_date` using *today's* price and FX rate.

---

## 8. Key Code Citations

- **Runtime, Boot & DB:** `version.txt`, `Dockerfile`, `startup.sh`, `nginx.conf`, `cronjobs`, `includes/connect.php`, `includes/run_migrations.php`, `endpoints/cronjobs/createdatabase.php`
- **Scheduling & Period Budgeting:** `includes/payment_schedule.php`, `includes/budget_period_calculations.php`, `includes/payments_due.php`, `endpoints/cronjobs/updatenextpayment.php`, `endpoints/subscription/mark_paid.php`, `includes/subscription_actions.php`
- **Statistics, FX & Histograms:** `includes/stats_calculations.php`, `includes/stats_extra_calculations.php`, `includes/currency_rates.php`, `includes/price_histogram.php`, `endpoints/cronjobs/updateexchange.php`, `endpoints/cronjobs/storetotalyearlycost.php`, `includes/upcoming_cancellations.php`, `includes/upcoming_payments.php`
- **API, Transfer, AI & Security:** `includes/api_bridge.php`, `includes/user_data_transfer.php`, `includes/ai_client.php`, `includes/ssrf_helper.php`, `includes/ical_helper.php`, `api/subscriptions/get_ical_feed.php`, `endpoints/ai/generate_recommendations.php`, `endpoints/cronjobs/generaterecommendations.php`, `endpoints/cronjobs/sendnotifications.php`
- **Views & Charts:** `index.php`, `subscriptions.php`, `calendar.php`, `stats.php`, `scripts/stats.js`, `scripts/calendar.js`
