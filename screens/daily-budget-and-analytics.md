---
id: screens.daily-budget-and-analytics
domain: screens
depends_on: [budgeting.liquidity-and-pacing, budgeting.obligations-and-analytics, screens.shell-and-onboarding]
produces: [home-daily-checkin-screen, budget-planner-screen, analytics-reviews-screen]
---

# Daily Check-In, Budget Planner & Analytics Screens

This specification covers the three primary financial decision and review surfaces—**Home Daily Check-In (`/`)**, **Budget Planner (`/budget`)**, and **Analytics & Reviews (`/analytics`)**. Every figure is computed server-side in signed 64-bit integer minor units over split-expanded, transfer-excluded rows in the tenant-scoped **Relational Store** (with versioned **Cache Store** acceleration) and executes at **`0` AI calls**.

> **Companion Specs:** [Liquidity & Pacing](../budgeting/liquidity-and-pacing.md) · [Obligations & Analytics](../budgeting/obligations-and-analytics.md) · [Shell & Onboarding](./shell-and-onboarding.md) · [Ledger, Triage & Bills](./ledger-triage-and-bills.md) · [Automation & Settings](./automation-and-settings.md)

---

## 1. Home Daily Check-In (`/`)

The default post-login landing screen answers three daily questions in under 15 seconds across all linked institutions: **"What is safe to spend right now, am I pacing okay this month, and what hits before my next paycheck?"** One authenticated request (`GET /api/v1/dashboard/daily-checkin?month=YYYY-MM`) hydrates all modules with conditional `ETag` caching.

### Desktop Wireframe

```text
+----------------------------------------------------------------------------------------------------+
| OPERATIONAL PULSE                                                                    Dec 16, 2026  |
| You have $1,750 Free-to-Use across 4 accounts with $680 in bridge bills before Dec 26 payday;      |
| Dining Out is pacing hot ($7.00/day left) and Shopping projects $35 over.                          |
+----------------------------------------------------------------------------------------------------+
| QUICK TRIAGE STRIP (Shown ONLY when actionable; collapses to 0 banners on calm days; max 3 shown)  |
| [!] 6 Quick Review items waiting (Amazon/Zelle, transfer candidates)                    [Open ->]  |
| [*] 16 unknown merchants ready for 1 AI Batch call (Pre-Flight preview)              [Preview ->]  |
| [^] BofA Visa (••3019) statement closed Dec 14 — due to upload                        [Upload ->]  |
+----------------------------------------------------------------------------------------------------+
| CASH ON HAND & FREE-TO-USE               [Plan ->] | ACTIVE VARIABLE PACING (DAY 16 / 31) [All ->] |
|                                                    |                                               |
|   Free-to-Use (Real Safe Cash)     $1,750.00       |  Groceries                $340 / $700   [OK]  |
|   Safe to spend before Dec 26 payday               |  [==========|           ]  $22.50/day · 16d   |
|   ----------------------------------------------   |             ^ Today (52%)                     |
|   + Liquid Cash (2 accounts)       $7,400.00       |                                               |
|   - Unpaid Credit Cards (2)       -$1,820.00       |  Dining Out               $288 / $400  [Hot]  |
|   - Upcoming Bridge Bills           -$680.00       |  [===========|====      ]   $7.00/day · 16d   |
|   - Goal Earmarks (2 goals)       -$3,150.00       |                                               |
|   [v Hide Account Breakdown]                       |  Transport         $120 + $80 bill / $280     |
|     BofA Checking (••4821)        +$4,120.00       |  [========::|::::       ]   $5.00/day · 16d   |
|     Ally Savings (••9104)         +$3,280.00       |             ^ Today / ghost (upcoming bill)   |
|     BofA Visa (••3019)            -$1,180.00       |                                               |
|     Chase Sapphire (••7742)         -$640.00       |  Shopping          $240 + $95 bill / $300     |
|   * Editing monthly caps never alters Free-to-Use  |  [===========|======::::!] Proj +$35 over     |
|                                                    |                                               |
| PAYCHECK BRIDGE -> NEXT PAYDAY          [Bills ->] |  Unbudgeted Spend (1 cat)   $42.00 [Review ->]|
|   Start Cash (after CC & goals)    $2,430.00       |  * Paid fixed bills (Rent $2,200) excluded    |
|   Dec 18  Comcast (BofA Chk)  -$85  -> $2,345      |    from pace alerts to prevent Day-1 noise    |
|   Dec 21  Electric (BofA Chk) -$145 -> $2,200      |                                               |
|   Dec 23  Rent Reserve (Jan1) -$450 -> $1,750 *    |  Legend:  [===] Actual   [:::] Upcoming Bill  |
|   Dec 26  Payroll (BofA Chk) +$2850 -> $4,600      |           [ | ] Today Pace Marker             |
+----------------------------------------------------+-----------------------------------------------+
```

### Core Modules & Invariants

1. **One-Sentence Operational Pulse Header:**
   - Deterministic priority composition: always leads with `Free-to-Use` and bridge obligations before `next_payday`, then appends the single highest-severity clause in strict order: (1) negative `Free-to-Use` or Paycheck Bridge Deficit, (2) any `over_budget` or `projected_over` category, (3) any `over_pace` variable category, (4) calm confirmation (*"all tracked variable categories are on pace"*).
   - Obeys the shell Privacy Mask (`[Mask $]`); clicking a referenced category or payday navigates directly to `/budget` or `/bills`.
2. **Cash on Hand Next to the Plan + `Free-to-Use` Hero Card:**
   - Exact equation from [Liquidity & Pacing](../budgeting/liquidity-and-pacing.md):
     ```text
     Free_to_Use = Liquid_Cash (On-budget Checking + Savings + Cash across all banks)
                 - Unpaid_CC_Balances (All on-budget credit cards)
                 - Upcoming_Cash_Bills (Unpaid bridge bills before next payday; excludes CC autopay transfers)
                 - Goal_Earmarks (Active & funded goal reserves)
     ```
   - **Double-Count & Off-Budget Guards:** Credit-card autopay transfers are excluded from `Upcoming_Cash_Bills` (card spend is already reflected in `Unpaid_CC_Balances`). Off-budget `off_budget_tracking` accounts (`is_on_budget = false`) are excluded from `Liquid_Cash`.
   - **Plan Independence & Shortfall Alert:** Changing monthly budget targets never mutates `Free-to-Use`. When `Free_to_Use < 0`, the hero figure switches to high-contrast danger styling showing the exact deficit even if variable bars look green.
   - **Expandable Breakdown:** Collapsed by default for a 15-second scan; expanding lists each active on-budget account with institution, `last4_label`, and derived balance.
3. **Active Variable Category Pacing Bars:**
   - Displays up to 6 pinned or highest-utilization variable leaf categories (excluding fixed bills like rent from Day-1 pace noise via the bill-aware guard).
   - Renders solid `Actual` fill, translucent `Unpaid_Bills_M` ghost bar (`Projected = Actual + Unpaid_Bills_M`), vertical `Today` pace line (`active_day / days_in_month`), live daily allowance (`floor(max(0, Effective_Budget - Projected) / remaining_days)` shown as `$X/day · Nd`), and calm status pill (`on_track`, `over_pace`, `projected_over`, `over_budget`).
   - Displays a muted **Unbudgeted Spend** footer row whenever any unbudgeted leaf has MTD spend (`Actual > 0`). Clicking any bar opens `/budget` focused on that category's drill-down drawer.
4. **Paycheck Bridge Mini-Timeline:**
   - Starts from unencumbered cash (`Liquid_Cash - Unpaid_CC_Balances - Goal_Earmarks`) and steps chronologically through `[today .. next_payday]`, showing unpaid cash bills, backward-cascaded reserves (`*`) pulled from oversized future pay windows, and the next paycheck deposit with running cash balance.
   - Highlights any row where running balance `< 0` (`Paycheck Bridge Deficit`) with a direct link to `/bills?tab=bridge`.
5. **Quick Triage Strip:**
   - Shows up to 3 actionable banners in strict priority order: (1) Quick Review queue count (`> 0`), (2) AI Batch Ready (suppressed whenever `zero_ai_mode = 1` or monthly cap remaining `== 0`), (3) Statement Upload Due (`statement_closing_day` passed without upload), (4) Cash Integrity / Checksum alert (negative goal buffer or failed batch).

### Mobile Stacking, Interactions & States (`/`)

- **Mobile Vertical Flow (`< 768px`):** Compact Top Shell → Operational Pulse → Collapsed Triage Summary Bar (expandable if `> 1` banner) → `Free-to-Use` Hero Card → Variable Category Pacing Bars → Paycheck Bridge Mini-Timeline.
- **Interactions:** Click/Enter on account breakdown toggle; click category row → `/budget?category={id}`; click bridge event → `/bills?tab=bridge`; click triage CTA → `/inbox?tab=review|preflight|upload`.
- **Empty State (No Accounts / No Statements):** Replaces zeroed cards with a calm setup card offering **`Upload First Statement`** (BofA PDF/CSV/QFX, 8 US banks, Custom CSV), optional **`Connect Read-Only Bank Sync`** (if supported), and **`Add Paycheck Schedule`**.
- **Loading State:** Layout-matched structural skeletons (1 pulse line, 1 hero block, 4 pacing tracks, 3 timeline rows); Telemetry Pill hydrates immediately from Cache Store.
- **Error State:** Non-destructive error card with **`Retry`** and cached timestamp if stale; `401` redirects to `/signin?return_to=/`.

---

## 2. Budget Planner (`/budget`)

The monthly planning and reallocation workspace operates on split-expanded, transfer-excluded integer-cent transactions alongside leaf-only `budgets` rows and scheduled `recurring_bills`.

### Sticky Month Navigator & Summary Header

```text
+----------------------------------------------------------------------------------------------------+
| [< Mar]   [ APRIL 2026 v ]   [May >]   (Today)      Actions: [Copy Last Month]  [Apply 3-Mo Avg]   |
+----------------------------------------------------------------------------------------------------+
| Projected Income  | Total Budgeted  | Actual Spent  | Upcoming Bills | Net Unbudgeted Cash Flow    |
|    $7,400.00      |   $5,950.00     |   $3,280.45   |   $1,140.00    | +$1,265.00 (Free: $1,750)   |
+----------------------------------------------------------------------------------------------------+
| Mode: (o) Pacing Bars  ( ) Multi-Month Grid  ( ) 4-Layer Rollover  ( ) Collapsible Variance Tree   |
| Filter: [All Categories v]  [Over / Near Pace]  [Show Rollovers]             Unbudgeted: $185.00   |
+----------------------------------------------------------------------------------------------------+
```

- **Month Navigator:** Keyboard arrows (`[` / `]`) or buttons step months; month picker shows compact surplus/deficit dots; supports future planning months and historical review.
- **`Copy Last Month` / `Apply 3-Month Average`:** Both preview leaf-level target diffs in a dry-run sheet before atomic write via `PUT /api/v1/budgets/{month}`, offering single-click Undo if rows were overwritten.

### Interactive 4-Mode Display Switcher

All four modes render the **exact same `user_id`-scoped integer-cent dataset** (`GET /api/v1/budgets/{month}?months=1..6&scope=monthly|cumulative`). Switching modes changes visual encoding only; active preference persists per user.

#### Mode 1: Pacing Bars (Default)

```text
  Category               Spent / Effective     Progress (Vertical "|" = Today: Apr 19)    Pacing
  ----------------------------------------------------------------------------------------------------
  HOUSING (Group · Sum)  $2,100 / $2,100       [===================|===========]   Fixed Paid
    Rent & Utilities     $2,100 / $2,100  (R)  [===================|===========]   Calm (Bill)
  FOOD & DINING (Sum)      $598 / $930         [===================|=::--------]   $22.25/day
    Groceries              $412 / $680    (+)  [==================:|::---------]   $16.91/day
    Dining Out             $186 / $250    (-)  [===================|===!-------]    $5.33/day (Pace!)
  SUBSCRIPTIONS (Sum)       $45 / $145         [=========::::::::::|:::::::::::]    $0.00/day
    Streaming & Cloud       $45 / $145    (-)  [=========::::::::::|:::::::::::]   $100 Bill Due
  Legend: [===] Actual   [:::] Ghost Upcoming Bills   | Today Pace Line   (!) Bill-Aware Warn
          Rollover: (-) reset   (+) surplus_only   (R) full_carry
```

#### Mode 2: Multi-Month Grid (`3 / 4 / 6 Mo` Selector; Swipeable Single-Month on Mobile)

```text
  Category            |   Feb 2026 (B / A / Av)    |   Mar 2026 (B / A / Av)    |  *Apr 2026* (B / A / Av)
  --------------------+----------------------------+----------------------------+---------------------------
  FOOD & DINING       |   $800 |  -$760 |   +$40   |   $850 |  -$810 |   +$80   |   $850 |  -$598 |  +$332
    Groceries     (+) |  [$600]|  -$560 |   +$40 > |  [$600]|  -$560 |   +$80 > |  [$600]|  -$412 |  +$268 >
    Dining Out    (-) |  [$200]|  -$200 |     $0   |  [$250]|  -$250 |     $0   |  [$250]|  -$186 |   +$64
  AUTO & TRAVEL       |   $250 |   -$90 |  +$160   |   $250 |  -$120 |  +$280   |   $250 |  -$410 |  +$110
    Car Maint.    (R) |  [$150]|     $0 |  +$150 > |  [$150]|   -$30 |  +$270 > |  [$150]|  -$320 |  +$100 >
    Fuel & Tolls  (-) |  [$100]|   -$90 |   +$10   |  [$100]|   -$90 |   +$10   | (o)[$100]| -$90 |   +$10
  Legend: [Target] Inline Editable   ">" Rollover Carry   (o) Underfunded-Only Goal/Bill Ring (hides when funded)
```

- **Underfunded-Only Goal / Bill Rings `(o)`:** Subtle progress ring renders *only* when `Effective_Budget < Scheduled_Bills_or_Goal_Need` and vanishes immediately once funded, keeping funded rows visually calm.

#### Mode 3: 4-Layer Rollover Bars (With Formula Hover Tooltip)

```text
  Category             Target  Carry-In  Spent   Left/Over   4-Layer Bar (Scaled to Max Layer)
  -----------------------------------------------------------------------------------------------
  Groceries       (+)   $600     +$80     $412    +$268      [============////////....          ]
  Car Maint.      (R)   $150    +$270     $320    +$100      [========@@@@@@@@@@..              ]
  Entertainment   (-)   $150       $0     $225     -$75      [============!!!!!!!!              ]
  Legend: [////] Hatched Target Ceiling   [====] Normal Spend (<= Target)
          [@@@@] Amber Rollover Buffer Consumed   [!!!!] Red Overspend (> Effective Budget)

  Hover Tooltip (Car Maint., Apr 2026 · full_carry):
  +----------------------------------------------------------------------+
  | Target ($150.00) + Carry-In (+$270.00) = Effective ($420.00)         |
  | Effective ($420.00) - Actual ($320.00) = Remaining (+$100.00)        |
  | Mode: full_carry -> Projected Carry-Out to May 2026: +$100.00        |
  +----------------------------------------------------------------------+
```

#### Mode 4: Collapsible Variance Tree (`Monthly` vs `Cumulative YTD`)

```text
  Scope Toggle: [ (o) Monthly | ( ) Cumulative YTD ]
  Category Tree                       Effective Budget       Actual Spend       Inline Variance
  -----------------------------------------------------------------------------------------------
  v Food & Dining                            $930.00             $598.00             +$332.00
      Groceries         (surplus_only)       $680.00             $412.00             +$268.00
      Dining Out        (reset)              $250.00             $186.00              +$64.00
  > Housing             (collapsed)        $2,100.00           $2,100.00                $0.00
  v Shopping & Fun                           $300.00             $345.00              -$45.00
      Home Goods        (full_carry)         $150.00             $120.00              +$30.00
      Entertainment     (reset)              $150.00             $225.00              -$75.00  [Cover]
```

### Inline Allocation Controls, Move Modal & Unbudgeted Leakage

- **Inline Target Editing & Leaf-Only Guard:** Clicking any leaf target opens an inline numeric input accepting plain dollars or simple arithmetic (`400+50`, `600-75`), parsed to integer `target_minor` and persisted via `PUT /api/v1/budgets/{month}`. Parent groups are strictly read-only integer sums of their children (preventing parent/child rollover double-counting by construction).
- **Per-Leaf Rollover Selector:** Switches `reset` / `surplus_only` / `full_carry` inline and cascades forward `carry_in_minor` / `carry_out_minor`.
- **Move Allocation Modal (`[Cover]` or `[Move]`):**

```text
+-------------------------------------------------------------------+
| Move Budget Allocation · April 2026                         [ X ] |
| Destination: Entertainment (Currently -$75.00 overspent)          |
| Move Amount: [$75.00         ]   (Pre-filled to cover deficit)    |
| Source Leaf: [ Groceries (+$268.00 available)              v ]    |
| Audit Note:  [ Covered concert tickets from grocery surplus  ]    |
| Preview:     Groceries $600 -> $525 | Entertainment $150 -> $225  |
|                                   [Cancel]  [Confirm Atomic Move] |
+-------------------------------------------------------------------+
```

  Confirming invokes `POST /api/v1/budgets/{month}/move` to update both leaves in one atomic Relational Store transaction, cascade forward rollovers, and persist the audit note.

- **Unbudgeted Leakage Panel:** Automatically pinned below budgeted groups whenever any expense leaf (or `Uncategorized` row) has `Actual > 0` and `Effective_Budget == 0`:

```text
  v UNBUDGETED SPENDING LEAKAGE (3 items · $185.00 total) — Outside monthly plan
    Gifts & Donations        $95.00   (2 txns: BofA Chk, Amex)         [+ Set Target] [Cover]
    Parking & Tolls          $42.00   (4 txns: Chase Sapphire)         [+ Set Target] [Cover]
    Uncategorized (Review)   $48.00   (2 txns: Amazon, Venmo)          [Open Quick Review ->]
```

### 6-Month Category Drill-Down Drawer

Clicking any category row (in any of the 4 modes or Unbudgeted Leakage) opens a slide-over drawer (full-height bottom sheet on mobile) without losing scroll position:

```text
+-------------------------------------------------------+
| Groceries  (Food & Dining)                       [ X ]|
| Target: [$600.00]  Rollover: [surplus_only v]  [Move] |
+-------------------------------------------------------+
| 6-MONTH HISTORY (Avg: $564 | Target Ceiling: -- $600) |
|  $650 |                                               |
|  $600 +-------------------------------------------    | <- Target ALWAYS inside Y-axis extent
|       |  ###   ###   ####  ###   ###   ==::           |
|       |  Nov   Dec   Jan   Feb   Mar   Apr(MTD+Bill)  |
|  [Open Full Category Trend in Analytics ->]           |
+-------------------------------------------------------+
| ROLLOVER FORMULA (Apr 2026 · surplus_only)            |
|  Target $600.00 + Carry-In $80.00 - Spent $412.00     |
|  = $268.00 Left  -> Est. Carry-Out to May: +$268.00   |
+-------------------------------------------------------+
| LINKED RECURRING BILLS (1 Upcoming)                   |
|  [Upcoming] Apr 24  CSA Farm Box  $65.00 (BofA Visa)  |
+-------------------------------------------------------+
| APRIL TRANSACTIONS (4 of 6)     [View in Ledger ->]   |
|  Apr 14  Trader Joe's    -$84.20  Chase CC  [Rule]    |
|  Apr 11  Costco (Split) -$112.40  BofA CC   [Manual]  |
|  Apr 07  Local Market    -$51.10  BofA Chk  [AI #4]   |
|  Apr 03  Whole Foods     -$98.30  BofA CC   [Memory]  |
+-------------------------------------------------------+
```

### Budget Planner Interactions & States

- **Keyboard / Mouse:** `Enter` commits inline target edit; `Esc` cancels edit or closes drawer/modal; `Tab` / `Shift+Tab` moves across leaf target cells in Grid mode; hover on 4-layer bar displays exact Rollover Formula Tooltip; `1–4` switches display modes when no input is focused.
- **Empty State:** When zero monthly targets exist for the selected month, offers 1-click **`Copy Last Month`**, **`Seed from 3-Month Averages`**, or **`Start with Starter Categories`**.
- **Loading State:** Preserves sticky header; renders skeleton category rows matching the active display mode.
- **Error States:** Invalid negative/non-numeric target or move exceeding available source shows inline validation; `409` concurrent modification refreshes month snapshot with a calm toast.

---

## 3. Analytics & Reviews (`/analytics`)

The exploratory cash-flow and review workbench reads from unified, read-only endpoints (`GET /api/v1/analytics/{view}` where `{view}` ∈ `deviation-treemap`, `sankey`, `burn-curve`, `heatmap`, `waterfall`, `annual-matrix`, `merchants`), cached per `(user_id, view, filter_hash, ledger_ver)` and guaranteed **`0` AI calls**.

### Sticky Filter Bar & Ledger Invariants

```text
+----------------------------------------------------------------------------------------------------+
| [ Range: This Month v ]  (This Mo | Last Mo | Quarter | YTD | Last 12 Mo | Custom From..To)        |
| [ Banks & Accounts: All On-Budget (4) v ]  (BofA Checking, BofA Visa, Chase Sapphire, Amex Gold)   |
|----------------------------------------------------------------------------------------------------|
| (i) Transfers Excluded: 6 paired transfers ($4,820.00 across BofA / Chase / Amex) excluded;        |
|     splits expanded penny-exact.                                   [Inspect Paired Transfers ->]   |
|----------------------------------------------------------------------------------------------------|
| Tabs: [ * Overview & Cash Flow ]   [ Annual & Merchant Insights ]   | Net: +$1,420 | Rate: 21.8%   |
+----------------------------------------------------------------------------------------------------+
```

- All filter parameters serialize into URL query state (`?range=...&from=...&to=...&account_ids=...&depth=...&sort_by=...`) for bookmarking and browser Back/Forward survival.

### Visualization 1: Spending-vs-Normal Deviation Treemap & Diverging Change Bars

Compares elapsed-day spend in the active window against the trailing 3–6 month baseline clipped strictly to the identical elapsed day.

```text
Spending vs. Normal (Day 1..18 vs. 6-Mo Elapsed Baseline)             Dollar Change vs. Normal
+-----------------------------------+-------------------+   Dining Out       |########## +$195 (+42%)
| Housing & Utilities  [-2% Norm]   | Groceries         |   Travel           |#####      +$98 (+31%)
| $2,150  (0% drift)                | $520  [+8% Norm]  |   Groceries        |##         +$38  (+8%)
+--------------------+--------------+-------------------+   Housing          |           -$40  (-2%)
| Dining Out         | Travel       | Subscriptions     |   Shopping     ####|          -$112 (-28%)
| $660  [+42% HIGH]  | $410 [+31%]  | $145  [New $0->+] |            <- Less | More ->
+--------------------+--------------+-------------------+
Shade Scale (6 Buckets): [<= -25%] [-25..-10%] [-10..+10%] [+10..+25%] [+25..+50%] [> +50%] + [New]
```

- **Interactions:** Tile area encodes spend magnitude; fill encodes deviation bucket (`New` when baseline is `$0`). Hover reveals exact `Actual`, `Baseline`, and `Delta`; click drills to `/transactions?category_id=...` or opens the category in `/budget`.

### Visualization 2: Depth-Slider Cash-Flow Sankey

Maps every transfer-excluded dollar from inflows to expense destinations and net savings (or draws `Cash Drawdown` on the left when outflows exceed inflows).

```text
Depth Slider: [ (1) Parent Groups ----o---- (2) Parent + Subcategories ]    (Transfers Excluded)

Paychecks ($6,100) ===\                                   /=== Fixed Bills ($2,450) ---> Rent ($2,100), Utils ($350)
                       +==> Net Cash Available ($6,520) ==+=== Variable ($2,650)    ---> Groceries, Dining, Travel
Side / Refunds ($420)=/                                   \=== Savings & Goals ($1,420) -> Emergency + Free Cash
```

- **Interactions:** Depth slider/toggle switches live between 3-column parent view and 4-column leaf view (auto-collapses to parent depth on mobile `< 640px`). Clicking any node isolates connected paths and shows `%` of net income; secondary click jumps to matching rows in `/transactions`.

### Visualization 3: MTD Cumulative Burn Curve

Combines solid current-month burn, prior 1–3 month ghost curves clipped to `active_day` in the headline comparison, and a dashed unpaid recurring-bill tail—strictly including the budget ceiling in Y-axis bounds so target lines never clip.

```text
Cumulative Outflow ($4,200 Budget Ceiling)  Headline: "$185 under last mo at Day 18"  [View: Full Mo v]
$4.5k |                                                           /---- (Budget Ceiling: $4,200 in Y-extent)
$3.0k |                                       *=======- - - - - /       (Solid: Actual | Dash: Recurring Tail)
$1.5k |                      .....****========| : : : : :     /         (Dotted: Prior 1-3 Mo Ghost Curves)
  $0  +----+---------+-------+----------------+---+---------+---+
     Day 1         Day 6   Day 12     Today (Day 18)      Day 30
```

- **Interactions:** Toggle `To Today` vs `Full Month (with Recurring Tail)`, filter to a single category, and hover/scrub any day for exact cumulative actual, projected tail, ceiling, and prior-month spread.

### Visualization 4: Outlier-Aware Daily Spending Heatmap & Per-Day Donut Calendar

Isolates days exceeding the 95th-percentile non-zero spend (`P95`, e.g., Day-1 rent) with a dedicated `[!]` ring while normalizing all other days across `0..P95` so routine daily contrast stays crisp.

```text
April 2026   Mode: [ * Outlier Heatmap ] [ Per-Day Category Donuts ]   P95 Outlier Cutoff: > $380 ([!])
 Sun    Mon    Tue    Wed    Thu    Fri    Sat
                     [1 !]  [2 .]  [3 o]  [4 #]     Heatmap Legend:  . $1-$35     o $36-$120
                     $2,150  $18    $84    $165                      # $121-$380  [!] Outlier (>P95)
[5 o]  [6  ]  [7 .]  [8 o]  [9 #]  [10 #] [11 o]    Donut Mode: Each day cell renders a proportional
 $62    $0     $24    $91    $210   $245   $118     category-colored ring (hover = top 3 categories)
```

- **Interactions:** Toggle between `Outlier Heatmap` and `Per-Day Category Donuts`; click/tap any day cell to open a contextual Day Drawer listing every posted transaction, account chip, and category with direct link to `/transactions?from=D&to=D`.

### Visualization 5: Horizontal Waterfall Income Statement

```text
Net Income        [================================================]  +$6,520  (100.0%)
  - Fixed Bills                             [==============]          -$2,450  (-37.6%)
  - Food & Dining                    [=======]                        -$1,180  (-18.1%)
  - Variable & Lifestyle      [======]                                -$1,140  (-17.5%)
  - Unbudgeted              [==]                                       -$330   (-5.1%)
----------------------------------------------------------------------------------------
= Net Savings     [=========]                                         +$1,420  (Savings Rate: 21.8%)
```

- **Interactions:** Hovering a step shows `%` of net income and top 3 leaf categories; clicking drills to `/transactions` or opens matching targets on `/budget`. Unbudgeted spend always renders as an explicit step.

### Visualization 6 & 7 (`Annual & Merchant Insights` Tab): 12-Mo Matrix, Net Cash Flow & Canonical Merchant Leaderboard

```text
+----------------------------------------------------------------------------------------------------+
| 12-MONTH CATEGORY COMPARISON HEATMAP (Click parent to expand/collapse; per-row intensity scale)    |
| Category          May  Jun  Jul  Aug  Sep  Oct  Nov  Dec  Jan  Feb  Mar  Apr  | 12-Mo Avg | Trend  |
| v Food & Dining   [o]  [o]  [#]  [o]  [o]  [#]  [#]  [!]  [o]  [o]  [#]  [#]  |   $1,090  |  +8%   |
|   Groceries       [o]  [o]  [o]  [o]  [o]  [o]  [#]  [#]  [o]  [o]  [o]  [o]  |     $640  |  +2%   |
|   Dining Out      [.]  [o]  [#]  [o]  [o]  [#]  [#]  [!]  [.]  [o]  [#]  [#]  |     $450  | +19%   |
| > Travel & Auto   [.]  [!]  [o]  [.]  [.]  [o]  [!]  [o]  [.]  [.]  [o]  [#]  |     $385  |  -4%   |
+----------------------------------------------------------------------------------------------------+
| MONTHLY NET CASH FLOW & SAVINGS RATE (12 Mo)  | CANONICAL MERCHANT LEADERBOARD [* Spend | Visits]  |
|   +$2k |   +    +         +    +    +   +     | 1. Trader Joe's   $3,420 | 48x ($71) | BofA+Chase  |
|    $0  +--+----+----+----+----+----+----+--   | 2. Whole Foods    $2,180 | 31x ($70) | Amex        |
|   -$1k |             -                        | 3. Delta Air      $1,640 |  4x ($410)| Chase       |
|   Bars: Inflow vs Outflow | Line: Savings %   | 4. Blue Bottle      $612 | 76x ($8)  | BofA        |
|   Hover: Exact Net $, PoP % & YoY % deltas    | (Unified by merchant_key -> Click for Ledger)      |
+----------------------------------------------------------------------------------------------------+
```

### Analytics Empty, Loading, Error & Edge States

| Condition | Screen Behavior & Safeguard |
| :--- | :--- |
| **Unreviewed / Omnibus Rows in Range** | Inline chip (`N uncategorized rows in range -> Review`) linking to `/inbox?tab=review`; rows group under explicit **Unclassified** so unreviewed Amazon/Target/Zelle charges never silently understate spend. |
| **Short History (`< 3` Months)** | **Deviation Treemap** compares against available full prior months (or active monthly budget caps in Month 1); **12-Month Matrix** plots active months only without fabricating zero baselines. |
| **Credit-Card-Only Account Filter** | Hides the `Net Income` column on Sankey and Waterfall and switches cleanly to **Card Outflow Breakdown**, preserving transfer-excluded card payment guards. |
| **Zero Transactions in Selected Slice** | Calm empty panel showing active date/account filters with **`Reset Filters`** and **`Upload Statement`** actions. |
| **Loading / Partial View Error** | Per-chart structural skeletons allow fast charts to paint immediately; an isolated chart failure renders an inline **`Retry Chart`** card without blocking sibling visuals. |
| **Mobile Web Layout** | Filter bar collapses to compact pills; Treemap stacks above Diverging Bars; Sankey locks to parent depth; 12-Month Matrix scrolls horizontally with sticky Category column; day clicks open bottom sheets. |
