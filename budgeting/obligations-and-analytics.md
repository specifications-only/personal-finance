---
id: budgeting.obligations-and-analytics
domain: budgeting
depends_on: [contracts.domain-model, budgeting.liquidity-and-pacing]
produces: [paycheck-bridge-engine, anchor-day-recurrence, dual-layer-goals, card-statement-reconciliation, analytics-rollups]
---

# Obligations, Paycheck Bridge, Goals, Card Cycles & Analytics Rollups

This specification defines the forward-looking cash-flow engines and analytical rollups built atop the integer minor-unit ledger and liquidity basis in [Liquidity & Pacing](./liquidity-and-pacing.md): the **Paycheck Bridge** cash-flow timeline, drift-free **`anchor_day` clamping** recurrence engine, self-resetting cycle `paid_at` reconciliation with price-creep detection, **dual-layer sinking-fund goals** with exact bug-free completion math, **per-card credit card statement-cycle reconciliation**, and the **seven core analytics rollups**.

Related specifications: [Domain Model](../contracts/domain-model.md) · [Liquidity & Pacing](./liquidity-and-pacing.md) · [Comparative Synthesis](../comparative.md).

---

## 1. Paycheck Bridge: Payday-Anchored Cash-Flow Timeline

Calendar-month budgets break whenever large fixed obligations (rent on the 1st, semi-annual auto insurance) straddle biweekly or semi-monthly paydays. The **Paycheck Bridge** slices a rolling forward horizon (`default = 90 days`, `max = 12 months`, crossing calendar month and year boundaries seamlessly) into payday windows anchored to user-declared `pay_schedules`:

$$W_0 = [\text{today},\; p_1), \quad W_1 = [p_1,\; p_2), \quad \dots, \quad W_{K-1} = [p_{K-1},\; \text{horizon\_end})$$

where `today` is evaluated via an explicit injected logical clock (`clock_now` in `users.timezone`)—never raw host wall-clock time.

### 1.1 Per-Paycheck Bill Reservation & Backward Overflow Cascade

```text
Inputs:
  Liquid_Starting_Cash(W_0) = max(0, Available_Checking_Cash - Pending_Card_Payoffs - Funded_Sinking_Funds)
  Window_Capacity(W_0)      = Liquid_Starting_Cash(W_0)
  Window_Capacity(W_k)      = SUM(pay.estimated_net_minor for declared paydays landing on start of W_k)   (k >= 1)

Step 1 — Late-Bill Guard (prevents treating held cash for an overdue bill as surplus):
  For each active bill B, let p_prev be the most recent occurrence <= today and p_next be the next occurrence > today.
  If p_prev is unpaid in its cycle AND its predecessor WAS paid AND (today - p_prev) < (p_next - today):
    Add 1 active unpaid occurrence of B into W_0 (amount = B.expected_minor).

Step 2 — Integer-Ceiling Slicing:
  For each unpaid occurrence O of active bill B due on due_date in [today .. horizon_end):
    P = max(1, count of paydays strictly before due_date starting at p_1)   # If due in W_0, P = 1 assigned to W_0
    Remaining_Need = max(0, O.expected_minor - O.already_reserved_minor)
    Base_Slice     = (Remaining_Need + P - 1) / P                          # Integer ceiling
    Assign Base_Slice to earliest pay window(s) preceding due_date, settling remainder pennies on earliest window.

Step 3 — Backward Overflow Cascade (absorbs rent / annual shocks weeks ahead):
  For k = K - 1 down to 1:
    Window_Load(W_k) = SUM(bill slices assigned to W_k)
    If Window_Load(W_k) > Window_Capacity(W_k):
      Overflow = Window_Load(W_k) - Window_Capacity(W_k)
      Shift Overflow backward into W_{k-1} (capping W_k load at Window_Capacity(W_k))

  If Window_Load(W_0) > Window_Capacity(W_0):
    Paycheck_Bridge_Deficit = Window_Load(W_0) - Window_Capacity(W_0)   # Surfaced immediately as red shortfall
```

### 1.2 Checking Trough Detection & No Premature Payday Debits

- **Intra-Window Checking Trough Detection:** Within every window $W_k$, walk chronological daily events $(d, \Delta_d)$ combining scheduled paydays ($+\text{estimated\_net\_minor}$) and due bill outflows ($-\text{expected\_minor}$, applying outflows **before** same-day inflows conservatively):
  $$\text{Trough}(W_k) = \min_{d \in W_k} \text{ProjectedBalance}(d), \qquad \text{TroughDate}(W_k) = \arg\min_{d \in W_k} \text{ProjectedBalance}(d)$$
  Flag `trough_warning = true` whenever $\text{Trough}(W_k) < \text{user\_min\_checking\_buffer\_minor}$ (default `0`), surfacing intra-period cash crunches even when end-of-window net balance is positive.
- **No Premature Unverified Payday Debits (`wait_for_deposit` Safety):** The Paycheck Bridge computes read-only reservations and recommendations; scheduled jobs MUST NEVER automatically debit checking cash or advance funding balances on an unverified payday before a real deposit posts (preventing false negative balances when bank sync or statement uploads lag payday).

---

## 2. Drift-Free `anchor_day` Clamping & Exact Calendar Recurrence

Inconsistent day-count constants (`30.44` vs. `30` vs. `4.35` vs. `365.25` across different views) cause recurring summaries and forecasts to contradict each other ([comparative.md](../comparative.md)). All scheduling uses **exact Gregorian calendar arithmetic** anchored to immutable `anchor_date` / `anchor_day` (`1..31`), bounded at `MAX_ADVANCE_ITERATIONS = 10_000`.

### 2.1 Exact Clamping Function (`add_months_clamped`)

```text
Function add_months_clamped(base_year, base_month, delta_months, anchor_day):
  total_months = (base_year * 12 + (base_month - 1)) + delta_months
  target_year  = floor(total_months / 12)
  target_month = (total_months mod 12) + 1
  clamped_day  = min(anchor_day, days_in_month(target_year, target_month))
  return Date(target_year, target_month, clamped_day)
```

Because `anchor_day` is never mutated when clamping, a bill anchored on day `31` steps cleanly: **`Jan 31 -> Feb 28` (or `Feb 29` in leap years) `-> Mar 31 -> Apr 30 -> May 31`**.

### 2.2 Multi-Cadence Occurrence Table

| Cadence | Occurrence Stepping Rule ($k = 0, 1, 2, \dots$) | Short-Month, Leap-Year & Weekend Handling |
| :--- | :--- | :--- |
| `weekly` | `anchor_date + (7 * frequency * k)` days | Exact 7-day calendar steps across month/year boundaries. |
| `biweekly` | `anchor_date + (14 * frequency * k)` days | Exact 14-day steps; automatically yields 3-paycheck / 3-bill months. |
| `semimonthly` | Month pairs `(clamp(anchor_day), clamp(second_day))` sorted ascending | **Deduplicates collapsed dates** (e.g., `30` + `31` in Feb both clamping to `Feb 28/29` emit 1 distinct date, preventing 0-day windows). |
| `monthly` | `add_months_clamped(anchor.Y, anchor.M, frequency * k, anchor_day)` | Exact `Jan 31 -> Feb 28/29 -> Mar 31` clamping without drift. |
| `quarterly` | `add_months_clamped(anchor.Y, anchor.M, 3 * frequency * k, anchor_day)` | Preserves quarter-end anchor day across 30/31/28-day months. |
| `annual` | `add_months_clamped(anchor.Y, anchor.M, 12 * frequency * k, anchor_day)` | Feb 29 clamps to Feb 28 in non-leap years and restores Feb 29 in leap years. |

- **Weekend Shift Separation:** When `shift_weekends_to_friday = true` (common for paydays), compute display date `Sat -> Fri (-1d)`, `Sun -> Fri (-2d)` strictly from the unshifted anchor occurrence—never feeding the shifted date back into the next recurrence step.
- **Single Canonical Annualized Equivalent (Summary Display Only):** When a KPI card displays a normalized monthly equivalent burn rate, compute from one exact formula over annual occurrence count $N_{\text{yr}}$ (`52/f` weekly, `26/f` biweekly, `24` semimonthly, `12/f` monthly, `4/f` quarterly, `1/f` annual):
  $$\text{MonthlyEquivMinor} = \left\lfloor \frac{\text{expected\_minor} \cdot N_{\text{yr}} + 6}{12} \right\rfloor$$
  Never use approximate `30.44` or `4.35` multipliers anywhere in the engine.

---

## 3. Cycle `paid_at` Reconciliation, 12-Month Outlay Cap & Price-Creep Detection

### 3.1 Self-Resetting `paid_at` Cycle Detection

Marking a bill paid (automatically via posted ledger match or manually) stamps `paid_at` without destructively scrambling `anchor_day`. Let `[cycle_start, next_due]` be the active billing period from the preceding occurrence to `next_due_date`, and `next_cycle_due` be the occurrence immediately after `next_due_date`:

```text
Function is_paid_this_cycle(bill, today):
  if bill.paid_at IS NULL: return false
  if today > bill.next_due_date:    # Overdue window
    return bill.paid_at >= bill.next_due_date AND bill.paid_at < next_cycle_due
  else:                             # Active cycle
    return bill.paid_at >= cycle_start AND bill.paid_at <= bill.next_due_date
```

Once `next_due_date` rolls forward to the next cycle, `is_paid_this_cycle` automatically resets to `false` without manual clearing.

### 3.2 Posted-Ledger Matching & Price-Creep Alerts

- **Auto-Match Predicate:** Match posted non-deleted outflows (`tx.amount_minor < 0`) to active `recurring_bills` when `tx.merchant_key == bill.merchant_key` (and matching `account_id` if pinned), `|tx.posted_date - occurrence_date| <= 5 days`, and `abs(tx.amount_minor)` falls within `[bill.min_expected_minor, bill.max_expected_minor]` (or `±20%` of `bill.expected_minor` when explicit bounds are unset). Pair greedily 1-to-1 by smallest date delta, auto-linking ONLY when unambiguous (`exactly 1` candidate bill matches).
- **Non-Auto-Renew Stop Guard:** Bills with `auto_renew = false` project ONLY their explicit `next_due_date` occurrence and never project indefinitely into future months.
- **`min`/`max` Subscription Price-Creep Detection:** Whenever a matched posted debit falls outside `[min_expected_minor, max_expected_minor]` (e.g., `abs(tx.amount_minor) > max_expected_minor`), emit a `price_creep` alert recording `(bill_id, tx_id, expected_minor, actual_minor, delta_minor, delta_bps)` and prompt the user to update `expected_minor` or review the subscription.

### 3.3 12-Month Projected Outlay Cap Bar

Expands every active `recurring_bill` across rolling calendar months $[M_0 .. M_0 + 11]$ by summing exact calendar occurrences in each month (respecting `auto_renew = false` and `end_date`), outputting:
- `months[0..11]`: stacked minor-unit totals by bill/category (naturally revealing 3-occurrence biweekly months and annual renewal spikes).
- `monthly_cap_minor`: user's configured fixed-obligation cap line (ALWAYS included in chart `y_max`, §6).
- `heaviest_month`, `months_over_cap_count`, and `annual_projected_total_minor`.

---

## 4. Dual-Layer Sinking-Fund Goals & Bug-Free Completion Math

### 4.1 Dual-Layer Progress & Cash Solvency Check

```text
Funded_Ratio(G)      = min(1.0, (G.reserved_minor + G.used_minor) / max(1, G.target_minor))
Used_Ratio(G)        = min(1.0, G.used_minor / max(1, G.target_minor))
Remaining_To_Save(G) = max(0, G.target_minor - G.reserved_minor - G.used_minor)
```

- **No False Regression on Mid-Goal Spending:** Spending `s` minor units from a funded goal moves `s` atomically from `G.reserved_minor` to `G.used_minor` (`reserved -= s; used += s`). `Funded_Ratio` remains steady while the darker `Used_Ratio` overlay fills cleanly.
- **"Left for Goals" Cash Solvency Check:**
  - Per backing checking/savings account $A$:
    $$\text{LeftForGoals}(A) = \text{AccountBalance}(A) - \sum_{\substack{G \in \text{ActiveFundedGoals}(A)}} G.\text{reserved\_minor}$$
  - Global invariant: $\sum_{G \in \text{ActiveFundedGoals}} G.\text{reserved\_minor} \le \text{Available\_Checking\_Cash}$. Whenever $\text{LeftForGoals}(A) < 0$ (or global `< 0`), surface an explicit `goal_over_allocated_deficit_minor = abs(LeftForGoals)` alert prompting reserve rebalancing.

### 4.2 Bug-Free Goal Completion-Date & Required-Contribution Math

Explicitly prevents two concrete bugs observed in prior-art goal calculators ([comparative.md](../comparative.md)): (a) double-subtracting `initial_amount` when `apply_existing_balance = false`, and (b) feeding a non-positive argument into `ln(...)` causing `NaN` on negative-amortization debt payments.

Let $B_{\text{acct}}$ be the linked account balance (`Int64MinorUnits`), $B_0 = G.\text{initial\_balance\_minor}$ at goal creation, $T = G.\text{target\_minor} > 0$, $C = G.\text{monthly\_contribution\_minor} \ge 0$, and $r = \text{APR} / 12 \ge 0$ (balance-weighted across linked accounts; projection math uses 64-bit float/decimal purely for read-only estimates, rounding outputs back to integers):

```text
1. Effective Goal Progress (NO double-subtraction of initial_balance):
   - Savings goal:
       effective_balance = (apply_existing_balance) ? max(0, B_acct)
                                                    : max(0, B_acct - B_0)
       amount_left       = max(0, T - effective_balance)
   - Debt payoff goal (target is $0 debt):
       principal         = abs(min(0, B_acct))

2. Estimated Months to Completion (given monthly contribution C):
   - Savings:
       if amount_left == 0:                         return { status: "completed", months: 0 }
       if r == 0:
         if C <= 0:                                 return { status: "unreachable", months: NULL }
         return { status: "on_track", months: ceil(amount_left / C) }
       else (r > 0):
         if C == 0 AND effective_balance == 0:      return { status: "unreachable", months: NULL }
         num = C + r * T
         den = C + r * effective_balance
         if den <= 0 OR num <= den:                 return { status: "completed", months: 0 }
         return { status: "on_track", months: ceil(ln(num / den) / ln(1 + r)) }

   - Debt Payoff:
       if principal == 0:                           return { status: "completed", months: 0 }
       if r == 0:
         if C <= 0:                                 return { status: "unreachable", months: NULL }
         return { status: "on_track", months: ceil(principal / C) }
       else (r > 0):
         # MANDATORY log(<= 0) / NaN GUARD:
         if C <= principal * r:
           min_viable = floor(principal * r) + 1
           return { status: "negative_amortization", months: NULL, min_viable_payment_minor: min_viable }
         ratio = (C / r) / ((C / r) - principal)    # Strictly > 1.0 guaranteed!
         return { status: "on_track", months: ceil(ln(ratio) / ln(1 + r)) }

3. Required Monthly Contribution PMT (given target_date -> n >= 1 months remaining):
   - Zero-interest (r == 0):
       PMT_minor = ceil(remaining / n)              # remaining = amount_left (savings) or principal (debt)
   - Savings (r > 0):
       fv_existing = effective_balance * (1 + r)^n
       PMT_minor   = (fv_existing >= T) ? 0 : ceil(r * (T - fv_existing) / ((1 + r)^n - 1))
   - Debt (r > 0):
       PMT_minor   = ceil(principal * r * (1 + r)^n / ((1 + r)^n - 1))
```

---

## 5. Per-Card Credit Card Statement-Cycle Reconciliation

Every active `credit_card` account maintains an independent rolling billing cycle configured by `statement_day` (`1..31`) and `due_day` (`1..31`), each clamped cleanly via `add_months_clamped` (preventing February 29–31 month-end overflow bugs):

```text
Last_Close_Date       = most recent clamped statement_day <= today
Prev_Close_Date       = clamped statement_day of the month immediately preceding Last_Close_Date
Closed_Cycle_Window   = (Prev_Close_Date, Last_Close_Date]    # Exclusive of prev close, inclusive of last close

Opening_Owed          = max(0, -AccountBalance_At(C, Prev_Close_Date))
Cycle_Debits          = SUM(-tx.amount_minor for tx in Closed_Cycle_Window WHERE tx.amount_minor < 0)
Cycle_Credits         = SUM( tx.amount_minor for tx in Closed_Cycle_Window WHERE tx.amount_minor > 0)
Statement_Due         = max(0, Opening_Owed + Cycle_Debits - Cycle_Credits)

# Exact signed-ledger identity:
#   Closing_Signed = AccountBalance_At(C, Prev_Close_Date) + SUM(tx.amount_minor in Closed_Cycle_Window)
#   Statement_Due == max(0, -Closing_Signed)

Unbilled_Charges      = SUM(-tx.amount_minor for tx.posted_date > Last_Close_Date AND tx.transfer_pair_id IS NULL)
Current_Balance_Owed  = max(0, -AccountBalance(C))
Utilization_TenthsPct = (credit_limit_minor > 0)
                        ? (Current_Balance_Owed * 1000 + (credit_limit_minor / 2)) / credit_limit_minor
                        : NULL
```

### Statement Payment Status State Machine

Sum confirmed payment credits (`tx.amount_minor > 0` AND `tx.transfer_pair_id IS NOT NULL`, posted in `(Last_Close_Date, next_due_date]`):

| Payment Status | Predicate |
| :--- | :--- |
| `paid_in_full` | `Statement_Due == 0` OR `Payments_Since_Close >= Statement_Due` |
| `partial` | `0 < Payments_Since_Close < Statement_Due` (escalates to `overdue` if `today > next_due_date`) |
| `scheduled` | `Payments_Since_Close == 0` AND `today <= next_due_date` AND active linked autopay bill scheduled `<= next_due_date` |
| `unpaid` | `Payments_Since_Close == 0` AND `today <= next_due_date` AND no linked autopay scheduled (warns within `5` days of `next_due_date`) |
| `overdue` | `Payments_Since_Close < Statement_Due` AND `today > next_due_date` |

When a PDF or OFX credit card statement is uploaded via [Ingestion & Sync](../pipelines/ingestion-and-sync.md), `Statement_Due` reconciles penny-exact against the statement's `closing_minor`.

---

## 6. Seven Analytics Rollups & Chart-Extent Invariant

All seven analytical rollups execute over the single Canonical Spend Stream (split-expanded, transfer-excluded, `deleted_at_ms IS NULL`, `Int64MinorUnits`) served via `GET /api/v1/analytics/{view}` and cached as read-only JSON snapshots via `CacheStorePort` keyed as `u:{user_id}:analytics:{view}:{range_hash}:{ledger_version}`.

### Global Chart Y-Axis Extent Invariant

> **Mandatory Anti-Clipping Guard:** Every chart displaying a budget target, monthly cap, or forecast line MUST compute its vertical axis maximum over **all** plotted values AND target/cap lines:
> $$y_{\max} = \max\bigl(\max(\text{actual\_series}),\; \max(\text{forecast\_series}),\; \max(\text{target\_cap\_lines})\bigr) \times (1 + \text{headroom})$$
> Target caps and budget thresholds are NEVER clipped above the visible chart domain ([comparative.md](../comparative.md)).

### Rollup Specifications & Guardrails

| # | Rollup View (`{view}`) | Exact Integer-Minor-Unit Formula & Edge-Case Guardrails |
| :---: | :--- | :--- |
| **1** | **Spending-vs-Normal Deviation Treemap** (`deviation-treemap`) | Net category spend `A = max(0, expenses - refunds)` over elapsed days `1..d` of current period vs. trailing baseline `B = round_half_up(SUM_{k=1..N} A(M-k, 1..d), N)` over `N ∈ [3..12]` prior full months (`MIN_BASELINE_DAYS = 28`), comparing identical elapsed day counts so Day-1 rent matches Day-1 rent. `delta_pct = round_half_up((A - B) * 100, B)` bucketed into 6 diverging bands (`<= -25%`, `-25%..-10%`, `-10%..+10%`, `+10%..+25%`, `+25%..+50%`, `> +50%`; tags `new_spend` when `B == 0 && A > 0`). If refund clamping causes `SUM(child_net) > parent_net`, collapse subcategories into the parent box to preserve area conservation. |
| **2** | **Depth-Slider Cash-Flow Sankey** (`sankey`) | Transfer-excluded flow network configurable by `depth ∈ {1, 2, 3}`: `Income Leaves -> Income Hub -> Net Cash Flow -> Parent Expense Groups -> Leaf Expense Categories`. Closes flow conservation exactly via `Net_Savings = Total_Inflow - Total_Outflow` outflow node (when `>= 0`) or `Cash_Drawdown = Total_Outflow - Total_Inflow` inflow node (when `< 0`), enforcing exact Kirchhoff balance (`SUM(in) == SUM(out)`) at every internal node. |
| **3** | **MTD Cumulative Burn Curve + Forecast Tail** (`burn-curve`) | Solid line `C(d) = SUM(daily_outflows[1..d])` through `active_day`; dashed recurring forecast tail `C_proj(t) = C(active_day) + SUM(unpaid recurring_bills due in active_day+1..t)` for `t ∈ [active_day+1 .. D]`. Overlays prior-month curve, 3-month elapsed average, and monthly budget ceiling (all included in `y_max`). |
| **4** | **Outlier-Aware Daily Spending Heatmap & Per-Day Donuts** (`heatmap`) | Computes daily spend `D(date) >= 0` and per-category day shares across range. Over non-zero spend days `S`, computes robust upper intensity cap `cap = min(P95(S), Q3(S) + 1.5 * IQR(S))` (falling back to `P95(S)` when `|S| < 10`). Normalizes cell heat intensity against `min(D(date), cap)` and renders an explicit outlier marker badge whenever `D(date) > cap` so rent, tuition, or tax spikes never wash out everyday spending intensity; supports toggling into proportional per-day category donuts. |
| **5** | **Waterfall Income Statement** (`waterfall`) | Exact penny-reconciling cumulative offset chain: `0 -> +Gross_Income -> -Fixed_Recurring -> -Discretionary_Groups -> -Unbudgeted -> =Net_Cash_Flow`. Start offset `0` plus all intermediate deltas equals terminal `Net_Cash_Flow` to the exact minor unit. |
| **6** | **12-Month Category Matrix & Net Cash Flow** (`annual-matrix`) | Rolling 12-month parent/leaf spend matrix (`per-row` intensity scale, collapsible parents summing leaf rows non-destructively) paired with monthly `Inflow`, `Outflow`, `Net_Cash_Flow`, `Savings_Rate_Bps`, and exact calendar-month PoP/YoY deltas (zero weekly-to-MoM conflation; omits unpopulated future months without fabricating zero baselines). |
| **7** | **Canonical Merchant Leaderboard** (`merchants`) | Aggregates split-expanded, transfer-excluded outflows strictly by canonical `merchant_key` (resolving `merchants.merged_into_id` alias chains): `total_spend_minor`, `tx_count`, `avg_ticket_minor = round_half_up(total_spend_minor, tx_count)`, `share_bps`, and trailing 3-month spend delta; optional target cap comparison line always included in chart axis extents. |
