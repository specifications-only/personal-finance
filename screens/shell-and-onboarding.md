---
id: screens.shell-and-onboarding
domain: screens
depends_on: [contracts.ports-and-events, pipelines.ai-batch-and-metering, operations.auth-security-and-jobs]
produces: [app-shell-navigation, telemetry-pill-spec, auth-onboarding-screens, five-design-paradigms]
---

# Web Application Shell, Auth, Onboarding & Design Paradigms

This specification defines the persistent, responsive **browser application shell**, **AI Call Telemetry Pill**, **Authentication (`/signin`)**, **First-Run Multi-Bank Onboarding (`/onboarding`)**, and the **5 Comparative Visual Design Paradigms**. Every screen is strictly framework-, styling-, host-, and AI-vendor-agnostic: clients communicate with the stateless `/api/v1` HTTP/JSON API backed by a tenant-isolated **Relational Store**, optional **Blob Store**, **Cache Store**, pluggable **Identity Provider / Sign-In**, optional **Read-Only Bank Sync**, and user-approved **AI Batch Provider**.

> **Companion Specs:** [Ports & Events](../contracts/ports-and-events.md) · [AI Batch & Metering](../pipelines/ai-batch-and-metering.md) · [Auth, Security & Jobs](../operations/auth-security-and-jobs.md) · [Build & Deploy Queries](../QUERIES.md) · [Daily, Budget & Analytics](./daily-budget-and-analytics.md) · [Ledger, Triage & Bills](./ledger-triage-and-bills.md) · [Automation & Settings](./automation-and-settings.md)

---

## 1. Navigation Map & Shell Gating

Every authenticated route checks session validity via `GET /api/v1/me` (hardened `HttpOnly`, `Secure`, `SameSite=Lax` session cookie verified against Relational Store + Cache). Unauthenticated sessions redirect to `/signin?return_to={validated_relative_path}`; newly provisioned users (`onboarding_completed_at_ms IS NULL`) redirect to `/onboarding`. Auth and onboarding render in a **chromeless shell**; all workspace routes mount inside the persistent responsive shell.

```mermaid
flowchart LR
    Boot["Browser Boot"] --> Config["GET /api/v1/auth/config + GET /api/v1/me"]
    Config -->|"401 Unauthenticated"| SignIn["/signin (Chromeless Shell)"]
    Config -->|"200 · onboarding_completed_at_ms IS NULL"| Onboard["/onboarding (Chromeless Shell)"]
    Config -->|"200 · Active Workspace"| Shell["Persistent Shell (Sidebar/Tabs + Top Bar + Telemetry Pill)"]
    Shell --> Pill["GET /api/v1/ai/telemetry-pill (Cached)"]
    Shell --> Alerts["GET /api/v1/alerts & /api/v1/jobs (ETag)"]
    Shell --> Canvas["Active Route Canvas + URL-Synced Filters"]
```

| Route | Nav Label | Placement (Desktop / Mobile) | Screen Spec |
| :--- | :--- | :--- | :--- |
| `/signin` | Sign In | Chromeless auth entry (OIDC SSO / Password / Local Single-User) | §5 below |
| `/onboarding` | Setup Wizard | Chromeless first-run setup (resumable & skippable) | §6 below |
| `/` | Daily Check-In | Primary — Desktop sidebar + Mobile Tab (`Home`) | [Daily, Budget & Analytics](./daily-budget-and-analytics.md#1-home-daily-check-in-) |
| `/budget` | Budget | Primary — Desktop sidebar + Mobile Tab (`Budget`) | [Daily, Budget & Analytics](./daily-budget-and-analytics.md#2-budget-planner-budget) |
| `/transactions` | Transactions | Primary — Desktop sidebar + Mobile Tab (`Ledger`) | [Ledger, Triage & Bills](./ledger-triage-and-bills.md#2-transactions--splits-transactions) |
| `/inbox` | Upload & Triage | Primary — Desktop sidebar + Mobile Tab (`Upload`) + badge | [Ledger, Triage & Bills](./ledger-triage-and-bills.md#3-inbox-import--triage-inbox) |
| `/bills` | Bills & Goals | Primary — Desktop sidebar + Mobile Tab (`Bills`) | [Ledger, Triage & Bills](./ledger-triage-and-bills.md#4-bills-paychecks--goals-bills) |
| `/analytics` | Analytics | Secondary — Desktop sidebar + Mobile `More` sheet | [Daily, Budget & Analytics](./daily-budget-and-analytics.md#3-analytics--reviews-analytics) |
| `/accounts` | Accounts | Secondary — Desktop sidebar + Mobile `More` sheet | [Ledger, Triage & Bills](./ledger-triage-and-bills.md#1-accounts--statements-accounts) |
| `/automation` | Rules & ML | Secondary — Desktop sidebar + Mobile `More` sheet | [Automation & Settings](./automation-and-settings.md#1-rules-merchants--local-ml-automation) |
| `/settings` | AI Ledger & Settings | Secondary — Desktop sidebar + Mobile `More` sheet + Pill link | [Automation & Settings](./automation-and-settings.md#2-ai-ledger--settings-settings) |

- **Contextual Sub-Routes & Drawers:** Deep links (`/accounts/{id}`, `/inbox/batch/{batch_id}`, `/settings/ai-ledger/{run_id}`) mount inside the parent screen or slide-over inspector so scroll position and filter state remain intact.
- **Restrained Badge Discipline:** Only `/inbox` shows a numeric counter (pending Quick Review Omnibus/P2P items + unconfirmed AI clusters + deferred unknown clusters). All other nav destinations remain badge-free to preserve daily calm.

---

## 2. Desktop & Mobile Responsive Shell

One responsive web shell spans desktop (`>= 1024px`, collapsible sidebar), tablet (`640–1023px`, compact icon rail), and mobile web (`< 640px`, 5-tab bottom bar + overflow sheet).

### Desktop Browser Shell Wireframe

```text
+------------------------------------------------------------------------------------------------------+
| [=] App  [Dec 2026 v] [All Accts v]  [Search / Cmd+K]  [Mask $] [+ Upload]                           |
|                                      [Non-AI 96% | AI Calls: 1/5 | Zero-AI: OFF v]  (•)  [Profile v] |
+------------------+------------------------------------------------------------+----------------------+
| PRIMARY          |                                                            | CONTEXT DRAWER       |
|  > Daily CheckIn |   [Optional Alert Banner: Checksum / Gap / Cap / Sync]     | (Slide-Over)         |
|    Budget        |                                                            |                      |
|    Transactions  |   Active Route Canvas                                      | - Live AI Call       |
|    Upload [6]    |   - Non-blocking shape-matched structural skeletons        |   Ledger Drawer      |
|    Bills & Goals |   - URL-synced ?month=YYYY-MM&account_id=... context       | - Quick Upload Drop  |
|                  |   - Keyboard-first focus & tabular numeral alignment       | - Txn / Split Detail |
| INSIGHTS & OPS   |                                                            | - Category DrillDown |
|    Analytics     |                                                            |                      |
|    Accounts      |                                                            | [Esc to close]       |
|    Rules & ML    |                                                            |                      |
|    AI & Settings |                                                            |                      |
| [< Collapse]     |                                                            |                      |
+------------------+------------------------------------------------------------+----------------------+
```

### Mobile Web Shell Wireframe

```text
+------------------------------------------+      +------------------------------------------+
| [Dec 2026 v] [96% | 1/5 v] (•) [U] [⋯]   |      |  More Destinations                  [X]  |
+------------------------------------------+      |  --------------------------------------  |
| [Optional Compact Freshness/Gap Banner]  |      |  * Analytics & Reviews        /analytics |
|                                          |      |  * Accounts & Statements      /accounts  |
|   Active Route Canvas                    |      |  * Rules, Merchants & ML     /automation |
|   (Single-column stacked cards,          |      |  * AI Call Ledger & Settings  /settings  |
|    sticky-first-column horizontal tables,|      |  * Privacy Mask [OFF] · Command Search   |
|    swipe- & thumb-friendly action bars)  |      |  --------------------------------------  |
|                                          |      |  [+ Upload Statement (PDF / CSV / QFX)]  |
|                                          |      +------------------------------------------+
+------------------------------------------+      (Opens via top-right [⋯] overflow sheet)
| Home  Budget  Ledger  Upload(6)  Bills   |
+------------------------------------------+
```

### Global Persistent Controls & Interactions

| Shell Control | Trigger / Shortcut | Behavior & Data Contract |
| :--- | :--- | :--- |
| **Global Search & Command Palette** | Click search box or `⌘K` / `Ctrl+K` (or `/` on ledger) | Instant modal searching routes (`Go to Budget`), accounts, merchants, categories, transactions (deep-linking to `/transactions?q=...`), and quick actions (`Upload Statement`, `Toggle Privacy Mask`, `Toggle Zero-AI Mode`, `Sync Connected Banks`, `Retrain Local ML`). |
| **Quick Upload CTA & Global Dropzone** | Click `[+ Upload]` or press `u` or drag files onto window | Opens file picker or full-viewport dropzone accepting `PDF`, `CSV`, `QFX`, `OFX`; routes directly into `/inbox` staging & Checksum Gate (`0` automatic AI calls). |
| **Period & Account Scope Selectors** | Top bar dropdowns | Sync to URL query params (`?month=YYYY-MM&account_id=...`) across period-scoped routes (`/`, `/budget`, `/analytics`, `/transactions`); ignored non-destructively on `/automation` and `/settings`. |
| **Privacy Mask Toggle (`[Mask $]`)** | Click button or `⌘⇧M` / `Ctrl+Shift+M` | Blurs all currency values across headers, cards, tables, and chart tooltips while keeping chart geometry, pacing lines, and deviation shading legible. |
| **Account / Profile Menu** | Top-right avatar/initials chip | Displays signed-in display name, email/username, auth mode badge, links to `/settings` (Account, Export & Erasure), `Sign Out` (`POST /api/v1/auth/logout`), and `Sign Out Everywhere` (`POST /api/v1/auth/logout-all`). |

### Keyboard, Accessibility & Shell Error States

- **Single-Key Navigation (when no input is focused):** `g h` Home, `g b` Budget, `g t` Transactions, `g i` Inbox/Upload, `g l` Bills, `g n` Analytics, `g a` Accounts, `g r` Automation, `g s` Settings; `j`/`k` list step; `u` Upload; `Esc` close active drawer/palette/modal.
- **Focus & Touch Guarantees:** Modals/drawers trap keyboard focus and return focus to their trigger on close; mobile touch targets enforce `>= 44×44` logical px with safe-area bottom insets.
- **Shell-Level Loading, Offline & Auth Recovery:**
  - *Initial Boot:* Renders lightweight shell frame + route-matched structural skeletons; polls active async jobs (`GET /api/v1/jobs`) with conditional `If-None-Match` (`304 Not Modified`) and stops automatically when idle.
  - *Session Revoked / Expired (`401 UNAUTHENTICATED`):* Preserves current relative path + query string and redirects to `/signin?reason=session_expired&return_to=...`.
  - *Offline / Transient API Failure:* Displays a non-blocking top status strip (`Connection lost — viewing cached data [Retry]`) without discarding unsaved form inputs.

---

## 3. Persistent AI Call Telemetry Pill & Live AI Ledger Drawer

Backed by `GET /api/v1/ai/telemetry-pill` (served from Cache Store `u:{user_id}:ai_pill:{YYYY-MM}` and invalidated synchronously on every AI run, policy save, or import commit), the **Telemetry Pill** renders permanently in the top bar across every workspace screen.

### Pill States & Labeling

| Mode / State | Desktop Label | Mobile Label | Semantic Cue |
| :--- | :--- | :--- | :--- |
| **Assisted (Normal)** | `[Non-AI: 96% \| AI Calls: 1/5 \| Zero-AI: OFF v]` | `[96% \| 1/5 v]` | Neutral surface; displays 30-day Non-AI resolution %, MTD calls vs optional cap (or `Uncapped`), and Zero-AI posture. |
| **Zero-AI Active** | `[Non-AI: 100% \| AI Calls: 0 \| Zero-AI: ON v]` | `[Zero-AI · 0 v]` | Calm positive badge confirming outbound AI Batch Provider egress is hard-blocked in UI and API (`403 ZERO_AI_MODE_ACTIVE`). |
| **Monthly Cap Reached** | `[Non-AI: 95% \| AI Calls: 5/5 CAP \| Zero-AI: OFF v]` | `[CAP 5/5 v]` | Caution badge indicating further unknowns route safely to Quick Review until UTC month rollover or cap increase. |
| **Telemetry Unavailable** | `[AI Telemetry: Retry v]` | `[AI: --]` | Muted fallback when cache/API is unreachable; never blocks navigation or local imports. |

### Live AI Ledger Slide-Over Drawer Wireframe

Clicking the pill opens a slide-over drawer over any screen without losing scroll or filter context:

```text
+-------------------------------------------------------------------------+
| AI Batch Governance · Dec 2026                                  [ X ]   |
| Provider: Configured AI Batch Provider (model_id) · Zero-PII Redacted   |
+-------------------------------------------------------------------------+
| Zero-AI Master Switch:  [ OFF  o--- ]  (Hard-blocks all outbound calls) |
|                                                                         |
| Non-AI Coverage (30d):  96.4%  (412 local / 15 AI-assisted / 18 triage) |
| AI Calls This Month:    1 / 5 cap   (4 all-time · 0 silent background)  |
| Learned-Rules ROI:      3 past calls -> 38 rules -> 540 free repeat tx  |
+-------------------------------------------------------------------------+
| RECENT RUNS (1:1 HTTP Billing Count)                                    |
|  #4 · Dec 09 · BofA Dec CSV  · 43 tx -> 14 clusters -> 1 call · 11 rules|
|  #3 · Nov 28 · Chase Nov QFX · cap_blocked           -> 0 calls         |
|  #2 · Nov 04 · BofA Nov PDF  · 61 tx -> 22 clusters -> 1 call · 19 rules|
+-------------------------------------------------------------------------+
| DEFERRED UNKNOWN QUEUE: 11 / 15 clusters (28 txns · 1 projected call)   |
|  [Preview Redacted Batch]              [Triage Manually (0 AI Calls)]   |
+-------------------------------------------------------------------------+
| [Open Full AI Call Ledger -> /settings]       [Edit Cap & Retention ->] |
+-------------------------------------------------------------------------+
```

---

## 4. Freshness, Gap & Actionable Alert Banners

Backed by `GET /api/v1/alerts` (`ETag`-cached), the shell exposes both a compact notification bell `(•)` popover and conditional top-of-canvas banners strictly for actionable integrity or freshness conditions (collapsing completely to `0` banners on calm days):

| Alert Kind | Trigger Condition | Banner / Popover Copy & Action |
| :--- | :--- | :--- |
| **Statement Freshness / Closing Gap** | Active account `> 35d` since latest committed statement, OR credit card `> 5d` past clamped `statement_closing_day`, OR internal gap between statement periods. | `"BofA Visa (••3019) cycle closed Dec 14 — upload statement"` → `[Upload -> /inbox?upload={acc_id}]` |
| **Checksum Mismatch Halted** | Any staged batch failed `Opening + Net Delta == Ending` verification. | `"Import batch halted: $12.40 statement checksum mismatch"` → `[Resolve -> /inbox/batch/{id}]` |
| **Optional Bank Sync Error** | Enabled Read-Only Bank Sync connection returned `partial` or `failed` status. | `"Read-Only Bank Sync reported 1 institution error"` → `[Inspect Sync -> /accounts]` |
| **Deferred AI Batch Ready** | `deferred_clusters >= min_batch_size` AND `zero_ai_mode = 0` AND cap headroom `> 0`. | `"16 unknown merchants ready for 1 batched AI call (Pre-Flight preview)"` → `[Preview -> /inbox?tab=preflight]` |
| **Pending Quick Review** | Unresolved Omnibus/P2P rows, medium-confidence ML hints, or pending AI clusters `> 0`. | `"6 Quick Review items waiting (Amazon/Zelle, transfer candidates)"` → `[Review -> /inbox?tab=review]` |
| **Cash Earmark / Bridge Alert** | `Free-to-Use < 0` OR any goal backing account buffer `< 0`. | `"Savings earmarks exceed Ally Savings balance by $120"` → `[Reconcile -> /bills?tab=goals]` |

---

## 5. Authentication Screen (`/signin`)

`/signin` renders in a chromeless layout hydrated by public capability discovery `GET /api/v1/auth/config` (`{ auth_mode, oidc_providers[], registration_enabled, simplefin_supported, llm_configured }`), allowing deployments configured via [`../QUERIES.md`](../QUERIES.md) to expose **Identity Provider / OIDC SSO**, **Username & Password Registration/Login**, **Both**, or automatic pass-through in **Local Single-User Mode**.

```text
+---------------------------------------------------------------------------------+
|  Personal Cashflow Ledger                        [Local Upload + Optional Sync] |
+---------------------------------------------------------------------------------+
|                                         |  +----------------------------------+ |
|  Know your safe-to-spend before         |  | [ Sign In ]   [ Create Account ] | |
|  every paycheck lands.                  |  +----------------------------------+ |
|                                         |  | [!] Optional inline error banner | |
|  * Zero bank passwords stored — upload  |  |                                  | |
|    PDF/CSV/QFX statements or connect    |  | (When OIDC SSO enabled:)         | |
|    optional read-only token sync.       |  | [ Continue with Identity Prov. ] | |
|  * Non-AI first: 90-98% resolved        |  | -------- or with password ------ | |
|    locally; Zero-AI Mode anytime.       |  |                                  | |
|  * Strict per-user data isolation,      |  | Username or Email                | |
|    full JSON/CSV export & full erasure. |  | [ you or you@example.com       ] | |
|                                         |  | Password                         | |
|                                         |  | [ •••••••••••••••       [Show] ] | |
|                                         |  |                                  | |
|                                         |  | [          Sign In             ] | |
|                                         |  +----------------------------------+ |
+---------------------------------------------------------------------------------+
```

### Auth Mode Variations & Create Account Fields

- **OIDC-Only Mode:** Hides tabs and password fields; shows single primary `Continue with <Identity Provider>` button (`GET /auth/oidc/{provider_id}/start?return_to=<relative_path>`, PKCE `S256`).
- **Password Mode (`Create Account` tab, shown when `registration_enabled = true`):** Captures `username` (`>= 3` chars, `[a-zA-Z0-9._-]`), optional `display_name`, optional `email`, `password` (`>= 8` chars with show/hide toggle), and `confirm_password`. Submits `POST /api/v1/auth/register` (PBKDF2/Argon2 password hashing per [Auth, Security & Jobs](../operations/auth-security-and-jobs.md)); redirects new users to `/onboarding`.
- **Sign-In Submission:** Submits `POST /api/v1/auth/login` (`{ identifier, password }`) with constant-time dummy verification on unknown users to prevent account enumeration; disables submit button with loading indicator during round-trip.
- **Returning Authenticated Redirect:** Visiting `/signin` with a valid session immediately redirects to `return_to` (validated strictly as same-origin relative path) or `/` (or `/onboarding` if incomplete).

### Sign-In Error, Empty & Loading States

| State / Query / Error Code | User-Facing Feedback | Recovery Path |
| :--- | :--- | :--- |
| **Config Loading** | Skeleton auth card (avoids flashing wrong login mode). | Resolves on `GET /api/v1/auth/config`; falls back to retry card on network failure. |
| **`?reason=session_expired`** | `"Your session expired or was revoked on another device. Sign in to continue."` | Preserves validated `return_to` path after login. |
| **`?error=oauth_cancelled` / `state_expired`** | `"Sign-in was cancelled or timed out after 10 minutes. Start a fresh sign-in."` | Clears stale auth state cookie; CTA immediately ready. |
| **`?error=unverified_email`** | `"Your Identity Provider account requires a verified email address."` | Fails closed with clear explanation. |
| **`401 INVALID_CREDENTIALS`** | `"Invalid username/email or password."` (never discloses which field failed) | Keeps identifier filled; clears password field and focuses it. |
| **`409 USERNAME_TAKEN`** | `"That username or email is already registered."` | Suggests switching to `Sign In` tab. |
| **`?error=account_erasing`** | `"This account is currently being permanently erased. Wait for completion before registering again."` | Fails closed until Relational/Blob/Cache purge finishes. |
| **`503 PROVIDER_UNAVAILABLE`** | `"Unable to reach the Identity Provider right now. Try again shortly."` | Preserves `return_to`; exposes retry button. |

---

## 6. First-Run Multi-Bank Onboarding Wizard (`/onboarding`)

Newly registered users (`onboarding_completed_at_ms IS NULL`) enter a **4-step resumable, skippable wizard**. Every step persists incrementally to the Relational Store under `user_id` so closing the tab resumes seamlessly; clicking **`Skip for now`** stamps `onboarding_completed_at_ms` and opens `/` (showing a dismissible `Finish bank setup` card until at least one account and statement exist).

```text
+---------------------------------------------------------------------------------+
| Setup: (1. Banks & Accounts) -> (2. Paycheck) -> (3. Import/Sync) -> (4. AI)    |
|                                                                  [Skip for now] |
+---------------------------------------------------------------------------------+
| Step 1 of 4: Choose Your Banks & Add Accounts                                   |
|                                                                                 |
| [ * Bank of America ]  First-Class: Mobile PDF (checksum), Web CSV, QFX/OFX     |
| [ Chase ]   [ Capital One ]   [ American Express ]   [ Citi ]                   |
| [ Wells Fargo ]   [ Discover ]   [ Ally ]   [ Apple Card ]                      |
| [ + Add Any Other Bank (Custom CSV Column-Mapping Wizard) ]                     |
|                                                                                 |
| Added Accounts (2)                                                              |
|  * BofA Advantage Checking (••4821) · Checking · Opening $3,420.00 (2026-12-01) |
|  * Chase Sapphire (••9014) · Credit Card · Close Day 18 · Due 15 · Lim $15,000  |
|                                                                                 |
| [+ Add another account]                                         [Continue ->]   |
+---------------------------------------------------------------------------------+
```

### Four Onboarding Panels & Data Contracts

| Step | Controls & Validation | Backing API & Guarantees |
| :--- | :--- | :--- |
| **1. Multi-Bank Accounts** | Bank picker (`GET /api/v1/institutions`: Bank of America first-class + 8 US banks + Custom CSV institution). Captures `name`, `kind` (`checking`, `savings`, `credit_card`, `cash`, `off_budget_tracking`), optional `last4_label` (never full account numbers), signed `opening_balance_minor` + `opening_balance_date`, and for credit cards: `statement_closing_day` (`1..31`), `payment_due_day` (`1..31`), `credit_limit_minor`. | `POST /api/v1/accounts`, `POST /api/v1/institutions/custom`. Adding `>= 2` accounts immediately enables intra-bank & cross-bank transfer pairing. |
| **2. Paycheck & Timezone** | Pre-fills browser-detected IANA `timezone` (editable dropdown). Optional paycheck schedule: `cadence` (`weekly`, `biweekly`, `semimonthly`, `monthly`), `anchor_date`, optional `second_payday`, `estimated_net_minor`, deposit `account_id`, and weekend roll-to-Friday toggle. Skippable for irregular income. | `PATCH /api/v1/me`, `POST /api/v1/pay-schedules`. Powers Paycheck Bridge & `Free-to-Use` calculations. |
| **3. Historical Bootstrap OR Optional Read-Only Bank Sync** | **Path A (Statement Upload — Always Available):** Drag-and-drop 1–3 monthly statements (`PDF`/`CSV`/`QFX`/`OFX`); runs browser pre-parse, Checksum Gate, dedup, transfer pairing, and non-AI funnel (`0` AI calls), displays Non-AI Coverage %, and seeds editable baseline leaf targets (`budgets.target_minor`) from historical averages. Unrecognized CSVs open the inline Custom CSV Column-Mapping Wizard.<br>**Path B (Optional Read-Only Bank Sync — Shown only when `simplefin_supported = true`):** Paste single-use setup token (e.g., SimpleFIN Bridge Setup Token) or Access URL + lookback window (`30d` / `89d`), encrypts token server-side (AES-256-GCM + strict HTTPS allowlist), auto-creates accounts, calibrates penny-exact opening balances, and classifies locally at `0` AI calls. | `POST /api/v1/imports/upload` -> `/preflight` -> `/commit` (`mode: "zero_ai"`), `PUT /api/v1/budgets/{month}`, OR `POST /api/v1/sync/simplefin/connect`. Zero bank passwords ever stored. |
| **4. AI Governance & Retention** | Choose **Assisted Batch Mode (Default)** (`monthly_call_cap`: `1`, `3`, `5` default, `10`, `25`, `Uncapped`; always pauses at Pre-Flight Approval) OR **Strict Zero-AI Mode** (`zero_ai_mode = 1`, `0` external calls ever). Select raw statement Blob Store retention (`immediate`, `30d`, `90d` default, `365d`, `keep`). | `PUT /api/v1/ai/settings` + `PATCH /api/v1/me` (`onboarding_completed_at_ms`). Activates top-bar Telemetry Pill and routes to `/`. |

### Onboarding Edge, Loading & Error States

- **Empty Bootstrap:** Users without statements ready click `Skip for now` on Step 3 and still configure AI preferences on Step 4; `/` renders an onboarding prompt card.
- **Checksum Mismatch During Bootstrap:** Highlights the single failing file with exact penny discrepancy while letting other verified files proceed or letting the user discard/fix column mapping.
- **Read-Only Sync Misconfiguration (`503 SYNC_UNAVAILABLE`):** Fails closed *before* claiming a single-use setup token so user tokens are never burned on misconfigured deployments, displaying a clear message and falling back seamlessly to Statement Upload.
- **Mid-Wizard Session Expiry (`401`):** Redirects to `/signin?reason=session_expired&return_to=/onboarding`; all already-saved accounts and schedules reload cleanly upon return.

---

## 7. Comparative Visual Design Paradigms (5 Reference Directions)

Core screen specs define **semantic data contracts, layouts, and selectable visualization modes** independent of visual styling. Downstream design and frontend agents can implement the default **Paycheck Horizon** direction or explore/theme-switch across all **5 explored visual paradigms** without changing any API or domain logic:

| Paradigm | Visual Identity & Semantic Palette | Typography & Density | Navigation & Chrome | Signature Hero & Display Focus |
| :--- | :--- | :--- | :--- | :--- |
| **1. Editorial Ledger** | Warm ivory broadsheet: `#FAF7F2` canvas, `#FFFFFF` paper cards, `#F2ECE1` linen tint, `#1F5E4B` sage positive, `#C24D33` terracotta alert, `#B07D2B` ochre warn; `4px` crisp corners, hairline rules. | Editorial serif headlines + clean sans UI body + tabular lining monospace figures. Calm, spacious print rhythm. | Sticky top broadsheet masthead with 6 primary links + right-aligned Telemetry Pill & utility controls. | Serif **One-Sentence Operational Pulse**, Cash on Hand beside calm variable pacing bars, ledger-grade print tables. |
| **2. Obsidian Command** | Dark FinTech cockpit: `#0B0D11` obsidian canvas, `#12161F` elevated panels, `#2EE59D` mint positive, `#38BDF8` cyan info, `#F59E0B` amber warn, `#F43F5E` crimson alert, `#A78BFA` violet AI accent. | Geometric sans UI + high-legibility monospace numerals & visible keycap badges (`⌘K`, `1–6`, `j`/`k`). Medium-high cockpit density. | Fixed `228px` collapsible left rail with numeric hotkeys (`1–6`), prominent `⌘K` command search bar, top telemetry strip. | Glowing **MTD Cumulative Burn Curve**, **Spending-vs-Normal Deviation Treemap**, keyboard-first rapid `/inbox` triage. |
| **3. Mint Bento** | Soft tactile bento: `#F3F6FA` mist canvas with subtle radial mint/lavender wash, `#FFFFFF` `24px`-radius bento tiles, `#10B981` mint, `#2563EB` cobalt, `#F43F5E` coral, `#6366F1` lavender. | Rounded humanist sans + monospace figures. Airy, approachable, consumer-friendly touch ergonomics. | Sticky floating top pill navigation bar + oversized action pills; mobile mirrors rounded bottom tabs. | Oversized **`Free-to-Use` Hero Bento Tile**, circular **Daily Allowance Rings**, **Outlier-Aware Daily Heatmap**. |
| **4. Gridline Precision** | Swiss technical workbench: stark `#FFFFFF` background, `#D9DEE7` 1px structural hairlines, `#0F172A` high-contrast ink, `#0052CC` Swiss blue, `#0A7F42` green, `#C81E1E` red; `2px` sharp corners. | Compact neo-grotesque sans (`13px` dense tables) + strictly right-aligned tabular monospace numbers. Maximum information density. | Ultra-compact `44px` top Swiss control bar (`Overview`, `Budget Grid`, `Analytics`, `Ledger`, `Import & AI`, `Statements & Bills`). | Explicit **Formula KPI Ribbon**, **3-to-6-Month Planning Grid**, **Collapsible Variance Tree**, **12-Month Matrix**, **CC Statement Cycles**. |
| **5. Paycheck Horizon** *(Reference Default)* | Dual-register runway: deep midnight-teal upper horizon band (`#091E23`/`#0E2A30` + `#2DD4BF` seafoam glow) anchored above a warm-mist analytical canvas (`#F5F7F6`, `#FFFFFF` cards, `#0D9488` teal, `#D97706` marigold, `#DC4C3E` rust). | Geometric grotesk display headings + neutral sans body + tabular monospace numerals. Balanced scanability + analytical depth. | Full-bleed midnight-teal top horizon band with pill navigation + collapsible utility/secondary links (expanded cleanly across all 9 workspace routes). | **14-Day Forward Cash Runway** hero chart, **Paycheck Bridge** timeline nodes, **Payday Calendar**, **12-Month Outlay Cap Chart**, color-coded **Provenance Badges**. |

### Portable Theme Token Contract

Any implemented paradigm MUST map onto a shared semantic token layer so component behavior, accessibility contrast (`>= 4.5:1` body text, `>= 3:1` UI graphics), and Privacy Mask blurring hold uniformly across themes:

- **Surfaces:** `surface.canvas`, `surface.card`, `surface.elevated`, `surface.hero_band`, `border.subtle`, `border.strong`.
- **Semantic Status:** `status.positive` (on-track / verified / Zero-AI), `status.caution` (over-pace / due soon / cap warning), `status.danger` (deficit / overspend / checksum mismatch / over-earmarked), `status.info` (upcoming ghost / scheduled transfer), `status.ai` (AI batch provenance — always visually distinct from local non-AI badges).
- **Typography:** `font.display`, `font.body`, `font.mono_tabular` (mandatory tabular lining figures on every currency amount, percentage, date, and count).
- **Motion & Calmness:** Respect OS reduced-motion preferences; reserve high-saturation red/amber strictly for genuine liquidity shortfalls, sustained pace overruns, checksum failures, or cap/sync errors.
