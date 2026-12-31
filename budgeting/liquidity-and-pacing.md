---
id: budgeting.liquidity-and-pacing
domain: budgeting
depends_on: [contracts.domain-model, contracts.formal-invariants]
produces: [free-to-use-engine, cash-next-to-plan, rollover-engine, pacing-and-allowance-formulas, unbudgeted-leakage]
---

# Cash Liquidity, Rollovers & Category Pacing Engine

This specification defines the exact integer-minor-unit financial math governing real-time cash liquidity (`Free-to-Use`), **Cash on Hand Next to the Plan**, split conservation, transfer budget exclusions, three-mode monthly rollovers with strict parent/child anti-double-counting, mid-month bill-aware category pacing, daily-prorated multi-cadence targets, 4-layer rollover bar decomposition, unbudgeted leakage surfacing, and atomic inter-category budget moves.

All ledger arithmetic executes strictly in signed 64-bit integer minor units (`Int64MinorUnits`) with zero floating-point money state and strict tenant isolation per `user_id` via `RelationalStorePort`.

Related specifications: [Domain Model](../contracts/domain-model.md) · [Formal Invariants](../contracts/formal-invariants.md) · [Obligations & Analytics](./obligations-and-analytics.md) · [Comparative Synthesis](../comparative.md).

---

## 1. Integer Minor-Unit Basis & Deterministic Rounding Rules

Every monetary column and calculation uses `Int64MinorUnits` (e.g., USD cents: `$12.34 = 1234`, outflows `< 0`, inflows `> 0`, bounded within safe checked bounds `|v| <= 2^51 - 1`), evaluated in the user's configured IANA `users.timezone`.

### 1.1 Derived Account Balance Anchor

Live account balances are derived authoritatively on read—never relying on stale cached mutables:

$$\text{AccountBalance}(A) = A.\text{opening\_balance\_minor} + \sum_{\substack{t \in \text{Tx}(A) \\ t.\text{posted\_date} \ge A.\text{opening\_balance\_date} \\ t.\text{deleted\_at IS NULL}}} t.\text{amount\_minor}$$

### 1.2 Explicit Integer Rounding Discipline

| Calculation Class | Rounding Rule | Exact Integer Formula ($a \ge 0,\; b > 0$) | Financial Safety Rationale |
| :--- | :--- | :--- | :--- |
| **Safe-to-Spend Promise** (`daily_allowance_minor`) | **Floor** ($\lfloor a/b \rfloor$) | `a / b` (integer truncating floor for $a \ge 0$) | Never over-promises safe daily spending by a single penny. |
| **Cash Reservation** (`per_paycheck_slice_minor`) | **Ceiling** ($\lceil a/b \rceil$) | `(a + b - 1) / b` | Never under-reserves an upcoming bill or goal slice. |
| **Pacing & Pro-Rata Targets** (`expected_pace_minor`) | **Half-Up** | `(a * num + (den / 2)) / den` | Symmetrical visual pacing ticks and calendar proration. |
| **Proportional Sweeps / Split Weights** | **Largest-Remainder** | Assign $\lfloor w_i \cdot T / W \rfloor$; sort by fractional remainder desc (index tie-break); distribute remaining `+1` minor units until exact sum $= T$. | Conserves total minor units with `0`-cent rounding loss. |

---

## 2. Derived `Free-to-Use` & Cash on Hand Next to the Plan

Combining real multi-bank liquidity (`Free-to-Use`) with editable monthly category targets (`Cash on Hand Next to the Plan`) fixes the single-checking credit-card blind spot while keeping forecast plans cleanly decoupled from actual bank cash.

### 2.1 Derived `Free-to-Use` (Always Computed on Read)

`Free-to-Use` is **never stored as a cached mutable balance**; it derives directly on read from live `RelationalStorePort` ledger state across all active on-budget accounts (`is_archived = false`, `is_on_budget = true`):

```text
Available_Checking_Cash = SUM(AccountBalance(A) for on-budget A.kind IN ('checking', 'savings', 'cash'))

Pending_Card_Payoffs    = SUM(abs(min(0, AccountBalance(C))) for on-budget C.kind = 'credit_card')
                        + SUM(abs(tx.amount_minor) for opted-in unposted pending cash outflows not yet in AccountBalance)

Reserved_Upcoming_Bills = SUM(B.expected_minor for active unpaid recurring_bills B due in [today .. next_payday)
                              WHERE B.is_cc_autopay_transfer = false)

Funded_Sinking_Funds    = SUM(G.reserved_minor for goals G WHERE G.status IN ('active', 'funded'))

Free_to_Use             = Available_Checking_Cash
                        - Reserved_Upcoming_Bills
                        - Funded_Sinking_Funds
                        - Pending_Card_Payoffs
```

- **Credit-Card Double-Count Guard:** Every posted credit card purchase immediately reduces `AccountBalance(C)` (increasing `Pending_Card_Payoffs`). Therefore:
  1. Scheduled credit card autopay transfers to on-budget cards are excluded from `Reserved_Upcoming_Bills`.
  2. Recurring bills already posted onto an on-budget credit card in the current cycle are marked paid so cash is never subtracted twice.
  3. Overpaid credit cards (`AccountBalance(C) > 0`) contribute `0` debt (`min(0, balance) = 0`).
- **Missing-FX Solvency Guard:** If any on-budget account holds a foreign currency lacking a valid positive exchange rate (`rate <= 0` or missing), `Free-to-Use` MUST surface an explicit `MISSING_FX_RATE` warning rather than silently summing 1:1 or displaying `$0`.

### 2.2 `Cash on Hand Next to the Plan`

Rendered directly alongside monthly category targets:

```text
Free_Cash_Next_To_Plan = Available_Checking_Cash - Funded_Sinking_Funds
```

- **Plan Independence Invariant:** Editing monthly category caps (`budgets.target_minor`) NEVER mutates `Free_to_Use` or `Free_Cash_Next_To_Plan`. Only real cash deposits, card charges, upcoming cash bills, or funded goal earmarks move liquidity.
- When `Free_to_Use < 0`, the system surfaces an explicit real cash shortfall (`abs(Free_to_Use)`) even if every monthly category budget bar appears green.

---

## 3. Canonical Spend Stream: Split Conservation & Transfer Exclusions

Every budget, pacing, rollover, and analytics calculation reads from one **Canonical Spend Stream** derived from `transactions` and `transaction_splits` (`deleted_at IS NULL`, bucketed by `posted_date` in `users.timezone`):

### 3.1 Split Conservation Invariant

When `tx.is_split_parent = true`:
1. The gross parent transaction is **excluded** from category spend, income, and budget rollups (avoiding double-counting).
2. Its child rows `transaction_splits` enter the Canonical Spend Stream with their individual `category_id` and signed `amount_minor`.
3. **Exact Conservation Predicate:** Every create/update of a split transaction enforces atomically in `RelationalStorePort`:
   $$\sum_{k=1}^{m} \text{split}_k.\text{amount\_minor} = \text{parent.amount\_minor} \qquad (m \ge 2)$$
   Split parents cannot be linked transfers; if one portion of a split moves cash to another account, that child leg carries the transfer link.

### 3.2 Transfer & Budget-Kind Exclusions

| `transaction_kind` | Description | Included in Account Balance | Included in Budget / Spend Pacing | Included in Uncategorized Triage |
| :--- | :--- | :---: | :---: | :---: |
| `standard` | Normal expenses, refunds, payroll, interest | Yes | **Yes** | **Yes** |
| `funds_movement` | Paired internal transfer between on-budget cash accounts (`checking <-> savings`) | Yes | **No** | **No** |
| `cc_payment` | Paired checking -> on-budget credit card payment | Yes | **No** | **No** |
| `one_time` | Explicit user-marked non-recurring windfall / pass-through reimbursement | Yes | **No** (excluded from monthly pace; visible in net cash flow) | No |
| `loan_payment` / `investment_contribution` / `savings_earmark` | Outflow crossing on-budget -> off-budget boundary (debt principal, brokerage, retirement) | Yes | **Yes** (explicitly budgetable cash outflow!) | **Yes** |

For any leaf expense category $C$ in month $M$:
$$\text{ActualSpend}(C, M) = \sum_{\substack{r \in \text{CanonicalStream}(C, M)}} (-r.\text{amount\_minor})$$
(positive when net outflow, reduced cleanly by same-category refunds; income leaf categories sum $+r.\text{amount\_minor}$).

---

## 4. Three-Mode Rollover Engine & Parent/Child Mutual Exclusivity

Each budgeted leaf category selects one explicit `rollover_mode` materialized into `(budgets.carry_in_minor, budgets.carry_out_minor)` per month $M$:

Let $\text{Effective}(C, M) = \text{target\_minor}(C, M) + \text{carry\_in\_minor}(C, M)$ and $\text{NetRemaining}(C, M) = \text{Effective}(C, M) - \text{ActualSpend}(C, M)$ for expense categories (for income categories, $\text{NetRemaining} = \text{ActualIncome}(C, M) - \text{Effective}(C, M)$ so surplus income is always **positive**, preventing the prior-art income-rollover sign inversion bug documented in [comparative.md](../comparative.md)).

### 4.1 Rollover Modes & Clamping Formulas (`M -> M+1`)

| `rollover_mode` | `carry_out_minor(C, M)` Formula | Financial Semantics & Bounds |
| :--- | :--- | :--- |
| **`reset`** | `0` | Unused surplus expires and overspend clears at month-end. Best for fixed discretionary caps (dining, entertainment). |
| **`surplus_only`** | `max(0, NetRemaining(C, M))` | Unspent positive surplus carries forward (`>= 0`); overspend is forgiven at month-end. Best for groceries, clothing, home upkeep. |
| **`full_carry`** | `NetRemaining(C, M)` *(optionally clamped to `[carry_min_minor, carry_max_minor]`)* | Carries both surplus (`> 0`) and overspend deficit (`< 0`) across months (default unbounded signed carry per [formal-invariants.md](../contracts/formal-invariants.md) `I9`, with optional explicit floor/ceiling clamping so severe one-time debt never produces an unworkable negative cap unless allowed). |

Next month inherits `carry_in_minor(C, M+1) = carry_out_minor(C, M)` (resetting to `0` if the category's base currency changes between `M` and `M+1`).

### 4.2 Parent/Child Anti-Double-Counting & Limit Clamping Invariants

1. **Strict Mutual Exclusivity:** Rollover MUST NEVER be enabled simultaneously on a parent group and any of its child subcategories (`NOT (parent.rollover_enabled AND EXISTS child: child.rollover_enabled)`). Canonical storage enforces `rollover_mode` exclusively on **leaf categories**; parent groups render read-only integer sums of their children's `target_minor`, `carry_in_minor`, `ActualSpend`, and `carry_out_minor`.
2. **Parent Limit Floor Clamping (No Double-Add):** When a UI displays or edits an explicit parent group envelope ceiling `parent.limit_minor`, enforce:
   $$\text{parent.limit\_minor} \ge \sum_{c \in \text{children}(p)} c.\text{limit\_minor}$$
   Raising a child limit sets `parent.limit_minor = max(parent.limit_minor, SUM(child.limit_minor))` — **never** naively adding `parent.limit_minor += child.limit_minor` (explicitly preventing the parent-budget double-add defect in [comparative.md](../comparative.md)). Lowering a parent limit below `SUM(child.limit_minor)` is rejected with `422 PARENT_LIMIT_BELOW_CHILDREN`.
3. **Non-Destructive Spend Attribution:** Parent actuals compute purely as $\sum_{c \in \text{children}(p)} \text{ActualSpend}(c, M)$ without mutating or popping child maps, guaranteeing children never zero out when a parent is displayed.
4. **Bounded Forward Cascade:** Any backdated transaction or budget edit in month $M_0$ recomputes `carry_out_minor` forward solely for the affected category across $[M_0 .. M_{\text{active}}]$ serialized under a per-`(user_id, category_id)` lock.

---

## 5. Mid-Month Pacing Triad, Bill-Aware Warnings & Multi-Cadence Proration

### 5.1 Mid-Month Pacing Triad & Daily Allowance

Evaluated for month $M$ of length $D = \text{days\_in\_month}(M)$ in `users.timezone`:

```text
active_day =
  0   if M > current_month
  D   if M < current_month
  day_of_month(today)  if M == current_month

Today_Elapsed_Ratio  = active_day / D                                    # Positions global Today marker & per-category ticks
Effective_Budget     = target_minor + carry_in_minor
Expected_Pace_Minor  = (Effective_Budget * active_day + (D / 2)) / D     # Half-up integer rounding
Unpaid_Bills_M       = SUM(B.expected_minor for active unpaid bills in category C due in M)
Projected_Spend      = ActualSpend + Unpaid_Bills_M                      # Ghost overlay bar
Remaining_Days       = (M == current_month) ? max(1, D - active_day + 1)
                     : (M >  current_month) ? D
                     : 1                                                 # Explicit past/future guard (no absolute-diff bug!)
Daily_Allowance      = (M < current_month)  ? 0
                     : max(0, Effective_Budget - Projected_Spend) / Remaining_Days   # Floor division -> safe $X/day
```

### 5.2 Bill-Aware `near_limit` & Pace Alert Suppression

Paying a fixed monthly obligation (rent, mortgage, car insurance) on Day 1 must NEVER fire false pace or near-limit alerts. Separate already-paid fixed bills (`Paid_Fixed_M = SUM(matched paid recurring_bills debits in C during M)`) before evaluating discretionary pace:

```text
Discretionary_Budget = max(0, Effective_Budget - Paid_Fixed_M)
Discretionary_Actual = max(0, ActualSpend - Paid_Fixed_M)
Discretionary_Pace   = (Discretionary_Budget * active_day + (D / 2)) / D

Near_Limit_Triggered = (Discretionary_Actual > 0)
                   AND (Discretionary_Budget > 0)
                   AND (Discretionary_Actual * 100 >= NEAR_LIMIT_PCT * Discretionary_Budget)   # default NEAR_LIMIT_PCT = 90
```

| Category Status | Exact Predicate (Highest Precedence First) | Visual Signal |
| :--- | :--- | :--- |
| `over_budget` | `ActualSpend > Effective_Budget` | Solid overspend alert (`overspend_minor` delta) |
| `projected_over` | `Projected_Spend > Effective_Budget` | Ghost upcoming-bill overflow warning |
| `near_limit` | `Near_Limit_Triggered == true` | Calm amber `Near limit` badge |
| `over_pace` | `M == current_month AND active_day > 3 AND Discretionary_Actual > Discretionary_Pace` | Soft pace-tick drift cue (suppressed Days 1–3 grace floor) |
| `on_track` | Otherwise | Calm neutral / healthy status |

### 5.3 Daily-Prorated Multi-Cadence Target Comparison

When comparing budgets across custom report windows $[d_0, d_1)$ or combining targets of differing cadences (`daily`, `weekly`, `monthly`, `quarterly`, `annual`), sum exact calendar-day rates across each day $d \in [d_0, d_1)$ using exact period lengths (`28/29/30/31` days/month, `365/366` days/year — zero `30.44` approximations):

$$\text{ProratedTarget}(C, [d_0, d_1)) = \left\lfloor \left(\sum_{d \in [d_0, d_1)} \frac{\text{active\_target\_minor}(C, d)}{\text{calendar\_days\_in\_period}(d)}\right) + \frac{1}{2} \right\rfloor$$

Executed in exact rational arithmetic (common denominator `LCM` over active period lengths in the window, rounding half-up once at the end) so summing across a complete month or leap year equals the exact integer `target_minor` with `0` drift.

### 5.4 Four-Layer Rollover Bar Decomposition

Every budgeted leaf row decomposes into exact non-negative integer segments for rendering:

| Layer | Exact Integer Formula | Visual Role |
| :--- | :--- | :--- |
| **1. Ceiling** | `ceiling_minor = max(0, Effective_Budget)` | Total available budget envelope (`target + carry_in`) |
| **2. Spend** | `spend_minor = max(0, ActualSpend)` | Solid actual outflow to date |
| **3. Rollover Draw** | `rollover_draw_minor = min(spend_minor, max(0, carry_in_minor))` | Portion of spend absorbed by prior-month rolled-over surplus |
| **4. Overspend** | `overspend_minor = max(0, spend_minor - ceiling_minor)` | Excess beyond ceiling |
| *(Optional Ghost)* | `upcoming_bills_minor = Unpaid_Bills_M` | Translucent/striped scheduled unpaid obligations in month |

---

## 6. Unbudgeted Leakage Group & Inter-Category Move Audit Trail

### 6.1 Explicit Unbudgeted Leakage Group

Every active non-transfer, non-hidden expense leaf category with no budget row for month $M$ (or `Effective_Budget == 0`) AND `ActualSpend(C, M) > 0` MUST render inside an explicit **Unbudgeted** summary group:

```text
Unbudgeted_Total(M) = SUM(ActualSpend(C, M) for leaf expense C WHERE Effective_Budget(C, M) == 0 AND ActualSpend(C, M) > 0)
```

This guarantees unplanned spending leakage never disappears from monthly totals and offers 1-click "Assign Budget Cap" or "Cover from Category" remediation.

### 6.2 Atomic Inter-Category Allocation Move & Audit Trail

Moving `delta_minor > 0` from leaf category `A` to leaf category `B` (`A != B`) in `month_key`:

1. **Deterministic Lock Order (Deadlock Prevention):** Inside a `RelationalStorePort` transaction, lock the budget rows of `min(A, B)` first, then `max(A, B)` (strictly preventing AB-BA deadlocks under concurrent moves).
2. **Headroom Validation:** Verify `A.target_minor >= delta_minor` (or `Effective(A, M) - ActualSpend(A, M) >= delta_minor` per policy); reject with `422 INSUFFICIENT_BUDGET_HEADROOM` if violated.
3. **Zero-Sum Conservation Update:** Apply `A.target_minor -= delta_minor` and `B.target_minor += delta_minor` so $\sum_c \text{target\_minor}(c, M)$ is strictly conserved.
4. **Immutable Audit Trail:** Insert a `budget_move_logs` row recording `(id, user_id, month_key, from_category_id, to_category_id, amount_minor, memo, created_at_ms)` surfaced in the month's budget history.
5. **Post-Commit Rollover Cascade:** Commit the row-lock transaction first, then invoke the bounded forward rollover cascade for `A` and `B` across `[M .. M_active]` outside the move transaction so rollover advisory locks never nest inside row locks.
