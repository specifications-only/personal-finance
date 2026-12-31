# Cashew — Code-Grounded Distillation

- **Repo:** `jameskokoska/Cashew` (GPL-3.0; v5.4.3+416)
- **Stack:** Flutter / Dart (`>=3.0.0`), Drift `^2.14.0` (SQLite native / `sql.js` WASM + IndexedDB web), `fl_chart ^0.68.0`, `provider ^6.1.2`, optional Google Drive API v3, Gmail API v1, Firebase Cloud Firestore.

## 1. Thesis & Core Paradigm

Cashew demonstrates that an **offline-first SQLite consumer app with zero bank-aggregator APIs and zero AI/ML** can feel remarkably responsive and guiding by pairing **time-adjusted pacing visualizations** (edge-clamped "Today" markers, upcoming "ghost" bar overlays, per-category pacing ticks, daily remaining allowances, and multi-period trend history) with a **local MRU title-to-category memory table** (`AssociatedTitles`) and a **serverless Google Drive SQLite-file sync engine**.

- **Paradigm:** Multi-period **spending caps & saving targets** (automatic filter-based or manual `addedTransactionsOnly` buckets) with per-category `%` or absolute sub-limits (`CategoryBudgetLimits`) and separate savings/loan `Objectives`. **No zero-based envelope rollover** — every period resets cleanly against `Budget.amount`.

## 2. Architecture & Sync/Runtime Model

| Subsystem | Runtime & Sync Mechanics |
| --- | --- |
| **Client-Only Runtime (`budget/lib/main.dart`)** | Single Flutter codebase for Android, iOS, and Web PWA (`sql-wasm.wasm`) with zero custom server. Local SQLite (`FinanceDatabase`, schema v46 in `tables.dart`) plus `SharedPreferences` mirrored into single-row `AppSettings.settingsJSON` for backup portability. |
| **Platform DB Executors (`database/platform/`)** | Native (`native.dart`): `MultiExecutor(read: NativeDatabase, write: NativeDatabase.createInBackground)`. Web (`web.dart`): `DriftWebStorage.indexedDbIfSupported` + `InMemoryWebStorage` for mounting remote peer sync DBs in RAM. |
| **Serverless Drive Sync (`struct/syncClient.dart`)** | Each device uploads its entire SQLite binary to Google Drive `appDataFolder` as `sync-<clientID>.sqlite` (debounced 5s on web). On sync, lists peer `sync-*.sqlite` files where `modifiedTime > dateOfLastSyncedWithClient[peer]`, downloads each full `.sqlite` into temporary `syncdb`, extracts rows with `dateTimeModified > lastSynced` across 8 tables + `DeleteLogs` tombstones, sorts `SyncLog`s chronologically, and replays in one Drift batch (`processSyncLogs`). |
| **Optional Shared Budgets (`struct/shareBudget.dart`)** | Opt-in Firebase Cloud Firestore collaboration (`sharedBudgets: false` by default in `defaultPreferences.dart`) syncing transactions tagged with `sharedKey` / `sharedReferenceBudgetPk`. |
| **Multi-Currency (`struct/currencyFunctions.dart`)** | Fetches USD-pivoted FX rates from `@fawazahmed0/currency-api` (cached in `appStateSettings["cachedCurrencyExchange"]`, user overrides in `customCurrencyAmounts`) and applies live ratio multipliers at query/render time. |

## 3. Data Model & Numeric Precision

**Single-entry signed-amount ledger** (`RealColumn amount` + redundant `BoolColumn income`) across 10 Drift tables (`budget/lib/database/tables.dart`, schema v46). **Not** double-entry and **no split transactions** (`billSplitter.dart` is an isolated receipt-splitting calculator persisted in `SharedPreferences`).

| Concern | Exact Representation & Invariants |
| --- | --- |
| **Numeric Precision** | **IEEE-754 64-bit floating point (`RealColumn` / Dart `double`)** for `Transactions.amount`, `Budgets.amount`, `CategoryBudgetLimits.amount`, and `Objectives.amount` — no fixed-point integer cents or decimal types. Multi-currency conversions multiply floats (`(1 / rateFrom) * rateTo`) dynamically at query time. |
| **Accounts (`Wallets`)** | `walletPk` (UUID; `"0"` default), `name`, `currency`, `decimals` (display only, default 2), `order`, `homePageWidgetDisplay` (JSON enum list pinning wallets to specific home widgets). |
| **Transactions (`Transactions`)** | `transactionPk` (UUID or deterministic `::predict::N`), `pairedTransactionFk` (self-FK), `name` (max 250), `amount`, `income`, `note` (max 500), `categoryFk`, `subCategoryFk`, `walletFk`, `dateCreated`, `originalDateDue`, `type` (`upcoming`/`subscription`/`repetitive`/`credit`/`debt`), `paid`, `skipPaid`, `reoccurrence`, `periodLength`, `endDate`, `createdAnotherFutureTransaction`, `methodAdded`, `objectiveFk`, `objectiveLoanFk`, `budgetFksExclude`. |
| **Categories & Title Memory** | `Categories` (`categoryPk`; `"0"` sentinel = Balance Correction / Transfers; 1-level hierarchy via `mainCategoryPk`). `AssociatedTitles` (`title`, `categoryFk`, `order` MRU rank, `isExactMatch` hardcoded `false`). |
| **Transfers & Balance Corrections (`tables.dart:3465`)** | Two rows assigned sentinel `categoryFk == "0"`, linked by `pairedTransactionFk` plus a ±1s opposite-polarity fallback (`getCloselyRelatedBalanceCorrectionTransaction`). Stamps negative legs at **`:30` seconds** and positive legs at **`:31` seconds** (`millisecond: 0, microsecond: 0`) for deterministic chronological ordering. |
| **Short-Term Credit/Debt vs Loans** | `credit` (forced negative) and `debt` (forced positive) start with `paid = true` so they affect account balances, then flip to `paid = false` on settlement so they net to 0. Long-term loans (`ObjectiveType.loan`) sum initial-polarity rows for principal and opposite-polarity rows for repayments via `objectiveLoanFk`. |
| **Budgets, Limits & Templates** | `Budgets` (`amount`, `startDate`, `endDate`, `periodLength`, `reoccurrence`, `income`, `addedTransactionsOnly`, `isAbsoluteSpendingLimit`, `walletFk`, `walletFks`, `categoryFks`, `categoryFksExclude`, `budgetTransactionFilters`, `memberTransactionFilters`); `CategoryBudgetLimits`; `ScannerTemplates`; `DeleteLogs`. |

## 4. Exact Algorithms & Formulas

### Budget Scope & Filter Algebra (`onlyShowIfFollowsFilters`, `tables.dart:6028`)
- Period window (`getBudgetDate`, `functions.dart:575`): Steps `startDate` by `periodLength` × (`daily`/`weekly`/`monthly`/`yearly`) or uses fixed `[startDate, endDate]` for `custom`.
- Inclusion: If `addedTransactionsOnly` or shared, requires `sharedReferenceBudgetPk == budgetPk`; otherwise matches `walletFks`, include/exclude `categoryFks`, `!budgetFksExclude.contains(budgetPk)`, and `BudgetTransactionFilters` defaults:
  - **ON by default:** `addedToOtherBudget`, `sharedToOtherBudget`, `addedToObjective`.
  - **OFF by default:** `includeIncome` (opposite-polarity inflows), `includeDebtAndCredit`, `includeBalanceCorrection` (`categoryFk == "0"`).

### Pacing & Daily Allowance Formulas (`budgetContainer.dart:434-480`, `budgetPage.dart`)
```text
polarity          = budget.income ? +1 : -1
remainingDays     = budgetRange.end.difference(today.justDay()).inDays + 1   // inclusive of today
amountPerDay      = ((totalAmount - budgetAmount) / remainingDays) * polarity
todayPercent      = elapsedDuration / totalPeriodDuration                    // positions TodayIndicator & dotProgress tick
ghostPercent      = upcomingUnpaidAmount / budgetAmount                      // stacked translucent overlay
expectedTargetY   = isActivePeriod ? budgetAmount * elapsedFraction : budgetAmount
```

### Idempotent Recurring Transaction Keys (`upcomingTransactionsFunctions.dart:192`)
- Auto-pay (`markSubscriptionsAsPaid`, capped at 50 recursive catch-up iterations) and manual pay/skip call `createNewSubscriptionTransaction`, halting if `newDate > endDate` or linked `Objective` reaches 100%.
- Next occurrence mints a **deterministic PK** via `updatePredictableKey`:
  - First repeat: `"<originalPk>::predict::1"`, then `"<base>::predict::<N+1>"` (also propagates predictable key to `pairedTransactionFk`). Prevents duplicate recurring entries when two offline devices auto-pay the same bill before Drive sync.

### Zero-AI MRU Title Memory (`getSimilarAssociatedTitles`, `tables.dart:2011`)
- Saving any transaction (manual, CSV batch, App Link) deletes and re-inserts `(title, categoryFk)` with `order = count` (MRU promotion).
- Three-tier lookup:
  1. `associated_titles.title COLLATE NOCASE LIKE '%<input>%' ORDER BY order DESC`
  2. Optional (`tryToCompleteSearch`): token word match `associated_titles.title COLLATE NOCASE IN (input.split(" "))` → inline `completePartialTitle`.
  3. Optional (`alsoSearchCategories`): `categories.name COLLATE NOCASE LIKE '%<input>%'`.

### Highlight-to-Create Delimiter Extraction (`addEmailTemplate.dart:41`)
- Users highlight merchant and amount substrings directly inside a captured email/notification (`SelectableText`); Cashew slices `characterPadding = 8` characters immediately before and after each selection into `ScannerTemplates` (`titleTransactionBefore/After`, `amountTransactionBefore/After`) — zero regex authoring.

## 5. UI & Display Paradigms

| Surface | Key Mechanism & Visual Encoding |
| --- | --- |
| **Signature "Today" Pacing Triad** | (1) `BudgetTimeline` + `BudgetProgress` (`budgetContainer.dart`): capsule bar with 40% inside/outside `%` flip, `ShakeAnimation` at `>100%`, translucent **`ghostPercent`** overlay for unpaid/upcoming bills, and edge-clamped **`TodayIndicator`** pill + 3px vertical line. (2) `CategoryEntry` + `ThinProgress` (`categoryEntry.dart`): 5px per-category bar with **`dotProgress` vertical pace tick** at `todayPercent / 100` + `CategoryIconPercent` ring. (3) `DaySpending` + `BudgetLineGraph`: `"$X/day for N more days"` + cumulative/daily curve, dashed expected target, prior 2-period ghost curves, and `"View to today"` vs `"View all days"` zoom toggle. |
| **Synchronized Donut Exploration** | `PieChartWrapper` (`pieChart.dart`) + `BudgetPage`: perimeter category-icon badges (hidden `<5%` until tapped), auto-lightness nudging on adjacent same-color slices, `"Show Subcategories"` explosion, and in-place bi-directional filtering with category rows, trajectory graph, and transaction list. |
| **History, Heatmaps & Goals** | `PastBudgetsPage` + `BudgetHistoryLineGraph` (8+ periods, shaded over-budget `cutOffY` fill, pinnable `watchedCategoriesOnBudget` overlays); `HomePageHeatMap` (GitHub-style 7-row scrollable calendar with 4-quartile red/green net cash-flow intensity & tap-to-inspect sheet); `HomePageLineGraph` (Dart `compute()` off-UI-thread + `resolutionThreshold = 500` downsampling); `ObjectivePage` 250px circular gauge + `confetti`; 13 reorderable home sections & Android `home_widget` tiles. |

## 6. Real-World Bank Quirks & Edge Cases

- **Zero Bank Aggregators & Zero Standard Bank Formats:** No Plaid, SimpleFIN, GoCardless, OFX/QFX, QIF, MT940, PDF, or Bank of America parser.
- **CSV / Google Sheets Importer (`widgets/importCSV.dart`):** Auto-detects encoding natively (`flutter_charset_detector`; UTF-8 on web); skips preamble rows via `_findListIndexWithMultipleNonEmptyStrings` (first row with `>3` non-empty cells); supports Mint `"Transaction Type"` (`credit`/`debit`) sign fixing; rewrites Google Sheets URLs to `/gviz/tq?tqx=out:csv`.
- **Raw Bank CSV Friction:** **Requires a `Category` column** (auto-creates unknown categories on miss; `AssociatedTitles` fallback is commented out at `importCSV.dart:925-942`), has **zero deduplication** (fresh UUID every row), and **zero transfer matching**.
- **App Links, Android Notifications & Gmail Scanner (`appLinks.dart`, `autoTransactionsPageEmail.dart`):** Deep links support single/batch JSON and `messageToParse` (iOS Shortcuts / Apple Pay / Tasker). Notification & Gmail scanning are off by default; Gmail tracks parsed message IDs in `SharedPreferences` and marks emails read; Android notifications only throttle by 350ms (`appLinksThrottler`) and push a prefilled form by default.

## 7. Failure Modes & Pitfalls to Prevent

- **Broken Sync LWW Guard (`tables.dart:3695-3780`):** In `processSyncLogs`, every `UpdateLogType` branch runs `batch.update(..., where: tbl.dateTimeModified < syncLog.transactionDateTime)` immediately followed by an **unconditional** `batch.insert(..., mode: InsertMode.insertOrReplace)`. If a local row is newer, `update` touches 0 rows and `insertOrReplace` **silently overwrites the newer local row with stale peer data** (should be `insertOrIgnore`). Additionally, `DeleteLogType.ScannerTemplate` (L3684) omits the `dateTimeModified` guard entirely.
- **Float Arithmetic & Dynamic FX Drift (`tables.dart`, `currencyFunctions.dart`):** Storing amounts as SQLite `REAL` (`double`) risks cent-level rounding drift over long sums, and applying *today's* USD-pivot FX rate to historical transactions mutates past totals whenever rates fluctuate.
- **Inverted `AssociatedTitles` Match Direction & Dead `isExactMatch` (`tables.dart:404, 2025`):** Query checks `stored_title LIKE '%<input>%'` (good for autocomplete typing `"Starb"` → `"Starbucks"`, **useless** for noisy raw bank strings like `"SQ *BLUE BOTTLE 04/12 CA"` where `<input>` is longer than `stored_title`). `isExactMatch` column is hardcoded `false` everywhere and never inspected.
- **Fragile Transfer Sentinel & Timestamp Hack (`tables.dart:3465`):** Magic `categoryFk == "0"` + mutating timestamps to `:30`/`:31` seconds + ±1s fallback pairing breaks cleanly-reconciled bank exports and multiple transfers within one minute.
- **CSV Re-Import Duplication & Junk Category Creation (`importCSV.dart`):** Re-importing overlapping statement windows duplicates every row; unmapped category strings silently pollute `Categories`.
- **Whole-DB Sync Scaling (`syncClient.dart`):** Uploading/downloading full `.sqlite` binaries per peer on Google Drive scales poorly and risks OOM on web (`bin2str.encode` in `InMemoryWebStorage`).

## 8. Key Code Citations

| Repo-Relative Path | Grounded Role |
| --- | --- |
| `budget/lib/database/tables.dart` | Schema v46 (10 Drift tables), `onlyShowIfFollowsFilters` (L6028), `getSimilarAssociatedTitles` (L2011), `:30`/`:31` transfer stamps (L3465), `processSyncLogs` LWW bug (L3601–3780), `getCloselyRelatedBalanceCorrectionTransaction` (L7471) |
| `budget/lib/database/platform/native.dart` | Native SQLite `MultiExecutor` (foreground read / background write) |
| `budget/lib/database/platform/web.dart` | Web `sql.js` IndexedDB & `InMemoryWebStorage` sync DB executor |
| `budget/lib/struct/syncClient.dart` | Serverless Google Drive `appDataFolder` peer `.sqlite` diff sync |
| `budget/lib/struct/shareBudget.dart` | Optional Firebase Cloud Firestore shared-budget sync |
| `budget/lib/struct/defaultPreferences.dart` | Default feature flags (`sharedBudgets`, `notificationScanning`, `emailScanning` all `false`) |
| `budget/lib/struct/currencyFunctions.dart` | USD-pivot FX fetch (`@fawazahmed0/currency-api`) & query-time float multipliers |
| `budget/lib/struct/upcomingTransactionsFunctions.dart` | Auto-pay loop (`markSubscriptionsAsPaid` L610) & deterministic `updatePredictableKey` (`::predict::N` L192) |
| `budget/lib/functions.dart` | `getBudgetDate` (L575) period window stepping |
| `budget/lib/widgets/budgetContainer.dart` | `BudgetContainer`, `DaySpending` (L406), `BudgetProgress` (`ghostPercent` L673), `TodayIndicator` (L959) |
| `budget/lib/widgets/categoryEntry.dart` | `CategoryEntry`, `CategoryIconPercent`, `ThinProgress` (`dotProgress` pace tick) |
| `budget/lib/widgets/categoryLimits.dart` | Per-category `%` vs absolute limit allocator |
| `budget/lib/widgets/pieChart.dart` | `PieChartWrapper` interactive donut with badge hiding & adjacent color nudging |
| `budget/lib/widgets/lineGraph.dart` | `LineChartWrapper` cumulative/daily trajectory & target lines |
| `budget/lib/widgets/budgetHistoryLineGraph.dart` | Multi-period comparison curve with over-budget `cutOffY` shading |
| `budget/lib/pages/budgetPage.dart` | Synchronized budget detail view (timeline + donut + trajectory + list) |
| `budget/lib/pages/pastBudgetsPage.dart` | Historical multi-period budget comparison & pinned category overlays |
| `budget/lib/pages/homePage/homePageHeatmap.dart` | GitHub-style daily net cash-flow calendar heatmap |
| `budget/lib/pages/objectivePage.dart` | 250px circular goal/loan progress gauge & confetti |
| `budget/lib/pages/editAssociatedTitlesPage.dart` | Manual curation & drag-priority management for `AssociatedTitles` |
| `budget/lib/pages/addTransactionPage.dart` | Manual entry & live `AssociatedTitles` learning/autocomplete |
| `budget/lib/widgets/importCSV.dart` | CSV/Google Sheets importer, preamble skip, commented `AssociatedTitles` fallback (L925–942) |
| `budget/lib/widgets/util/appLinks.dart` | Deep-link single/batch/shortcut transaction ingestion |
| `budget/lib/pages/addEmailTemplate.dart` | Highlight-to-create `ScannerTemplates` (`characterPadding = 8` L41) |
| `budget/lib/pages/autoTransactionsPageEmail.dart` | Opt-in Gmail API v1 & Android notification scanner |
