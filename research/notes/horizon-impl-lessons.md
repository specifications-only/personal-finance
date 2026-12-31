# Implementation Lessons: Horizon App, 5 UI Paradigms & Architecture Decoupling Inventory

- **Sources Inspected:**
  - `/Users/henneberger/finance/app/` (`migrations/0001_init.sql`, `0002_password_auth_and_simplefin.sql`, `shared/*`, `worker/**/*`, `web/src/lib/parsers/*`, `web/src/App.tsx`, `web/src/styles/horizon.css`, `tests/core.test.ts`, `wrangler.jsonc`, `package.json`)
  - `/Users/henneberger/finance/designs/` (`index.html` + 5 interactive prototypes)
  - `/Users/henneberger/finance/architecture/` (all 26 specification documents)

---

## 1. Concrete Evolutions Beyond `~/finance/architecture/`

The shipped implementation (`~/finance/app/`) validated the architecture and introduced several important real-world evolutions and practical engineering lessons:

### A. Username/Password Auth Alongside (and Replacing) Google-Only OIDC
- **Migration (`0002_password_auth_and_simplefin.sql`):** Added `username TEXT`, `password_hash TEXT`, `UNIQUE(lower(username)) WHERE username IS NOT NULL`, and `UNIQUE(lower(email))` to `users` while keeping `google_sub` populated with `'local:<user_id>'` for non-destructive backward compatibility.
- **Password Crypto (`worker/auth/password.ts`):** Uses Web Crypto PBKDF2-HMAC-SHA256 (`100,000` iterations, 16-byte CSPRNG salt, 256-bit digest, encoded as `pbkdf2_sha256$100000$<salt_b64url>$<hash_b64url>`), constant-time string compare (`constantTimeEqual`), and a `DUMMY_PASSWORD_HASH` verification branch on unknown users to equalize login timing.
- **Session & Auth Surface (`worker/auth/middleware.ts`, `password.ts`):**
  - Public capability discovery endpoint `GET /api/v1/auth/config` (`auth_mode`, `registration_enabled`, `simplefin_supported`).
  - `POST /api/v1/auth/register`, `/login`, `/change-password` (with `revoke_other_sessions` incrementing `users.session_version` while updating the current session's version in place so the user stays signed in).
  - Opaque 256-bit session cookie (`__Host-session` on HTTPS, `HttpOnly`, `Secure`, `SameSite=Lax`, 7-day TTL), SHA-256 hashed in DB + KV; every protected request checks KV fast-path **and** authoritative relational `sessions.revoked_at IS NULL` + `session_version` match for immediate revocation.
  - CSRF defense-in-depth checks both `Sec-Fetch-Site: cross-site` and `Origin` header on both public auth POSTs and authenticated mutations.
- **Spec lesson:** Auth should be an **abstract identity port** supporting pluggable providers (OIDC/OAuth2, local password/passkey, or single-user local mode selected via `QUERIES.md`), never hardcoded to `google_sub`.

### B. Optional Read-Only SimpleFIN Bridge Connector
- Whereas `~/finance/architecture/overview.md` originally excluded all aggregators, `app/` added an **optional, zero-bank-credential read-only SimpleFIN Bridge connector** (`0002_password_auth_and_simplefin.sql`, `worker/simplefin/{crypto,client,sync}.ts`, `worker/routes/simplefin.ts`):
  - **Schema additions:** `accounts.simplefin_{account_id, org_name, balance_date}` (`UNIQUE(user_id, simplefin_account_id)`), `simplefin_connections` (`access_url_encrypted`, `provider_host`, `status`, `last_synced_at`, `last_sync_error`, `last_sync_summary_json`), and `simplefin_sync_runs` (per-run audit counters: accounts synced/created, tx fetched/inserted/duplicates, transfers paired, non-AI classified, unknown remaining, `errors_json`).
  - **Credential Security (`crypto.ts`, `client.ts`):**
    - Encrypts Access URL with Web Crypto **AES-256-GCM** (`v1$<12B-iv-b64url>$<ct-b64url>`, key derived via `SHA-256(ENCRYPTION_KEY)`). Fails closed if `ENCRYPTION_KEY` is missing **before** claiming a single-use Base64 Setup Token (preventing burned tokens on misconfigured deploys).
    - Strict SSRF host allowlist (`isAllowedSimpleFinUrl`): HTTPS only, port 443 only, rejects IPv4/IPv6/numeric-IP/localhost/internal hosts, restricts strictly to `simplefin.org` or `*.simplefin.org`.
    - **Critical Fetch Quirk:** Strips inline `username:password` credentials from the Access URL and sends an explicit `Authorization: Basic ...` header (Fetch implementations such as Workers reject URLs with embedded credentials).
    - Pre-validates claimed Access URL live before saving, and reuses the initial fetch payload during `/connect` (`preFetchedAccountSet`) to avoid double-hitting SimpleFIN's rate limits.
  - **Sync & Balance Calibration (`sync.ts`):**
    - Supports both SimpleFIN v1 `errors[]` and v2 `errlist[]` (`code`/`description`/`account`); lookback clamped `1..89` days (89d initial, 30d incremental); excludes pending rows unless opted in; parses Unix seconds in **UTC** to prevent US-timezone off-by-one date shifts; deduplicates subsumed `payee`/`description`/`memo` substrings.
    - Maps `org` to built-in 9-bank catalog or creates custom institution; infers `credit_card` / `savings` / `checking` from account name or negative balance; runs the exact same 3-pass dedup + Non-AI cascade (`0` AI calls) + 90-day transfer pairing.
    - **Penny-Exact Balance Calibration:** Sets `opening_balance_date = '1970-01-01'` and `opening_balance_cents = reportedBalanceCents - SUM(all non-deleted tx)` so derived ledger balances always equal SimpleFIN's live balance to the exact penny without synthetic adjustment rows.
    - Daily `02:00 UTC` scheduled sync isolates per-user errors; `DELETE /api/v1/simplefin/disconnect` deletes credentials while preserving imported accounts & transactions.

### C. Graceful Storage Degradation (Optional Object Store)
- In `wrangler.jsonc` and `worker/env.ts`, object storage (`BUCKET?: R2Bucket`) is **optional**: when unavailable, ML weights (`u:<uid>:ml_model`), staged import payloads (`u:<uid>:staged:<batchId>`, 24h TTL), and redacted AI audit JSON (`u:<uid>:ai_audit:<runId>`, 30d TTL) automatically fall back to key-value storage.
- **Bug caught in implementation (`cron/scheduled.ts:396` vs `routes/imports.ts:111`):** `imports.ts` writes staged KV keys under `u:${userId}:staged:${batchId}`, whereas `cron/scheduled.ts` cleanup deletes `u:${userId}:staged_batch:${batchId}` (key-name mismatch leaves orphaned keys until 24h TTL expires). **Spec lesson:** Define canonical key/namespace constants once in a single contract.

### D. Curated US Merchant Dictionary & Starter Taxonomy
- **`shared/us-merchants.ts`:** Contains **187** curated US merchant stem entries (`US_MERCHANT_SEEDS`) mapped to `(cleanName, parentCategory, subcategory)` across Groceries, Coffee, Restaurants/Delivery, Gas/EV, Rideshare/Transit/Parking/Auto Insurance, Housing/Utilities/Home, Telecom/Streaming/Software/News, Health/Fitness, Travel, and Shopping/Entertainment.
  - Pre-sorted **longest-stem-first** so `"costco gas"` beats `"costco"` and `"uber eats"` beats `"uber "`.
  - Short stems (`<= 5` chars) enforce word-start boundary; trailing-space or `<= 4`-char stems (`"bp "`, `"76 "`, `"att "`, `"nyt "`, `"rei "`, `"amc "`) enforce word-end boundary.
  - Matched against **both** raw lowercased description (preserving punctuated stems like `apple.com/bill`, `pg&e`, `at&t`, `t-mobile`, `booking.com`) and canonical alphanumeric `merchant_key`.
- **`shared/institutions.ts`:** Explicit 17-item `OMNIBUS_OR_P2P_KEYS` set (`amazon`, `amzn`, `amzn mktp`, `amazon marketplace`, `target`, `costco`, `walmart`, `wal mart`, `sams club`, `zelle`, `venmo`, `paypal`, `cash app`, `square cash`, `apple cash`, `atm withdrawal`, `atm`).
- **`worker/auth/seed.ts`:** Seeds 11 parent category groups / 44 leaf subcategories (`STARTER_CATEGORY_TAXONOMY`) with deterministic SHA-256 IDs (`cat_<20hex>`) and sensible per-leaf default rollover modes (`reset` vs `surplus_only` vs `full_carry`).

### E. Classification, ML, PII Redaction & Dedup Refinements
- **Pure Portable Statistical Classifier (`worker/classify/local-ml.ts`):**
  - Zero external ML runtime; capped `MAX_FEATURES = 1536` (prioritizing structural > word > raw-word > char n-gram features); `MIN_ROWS_FOR_ML = 50`, `LOGREG_THRESHOLD_ROWS = 200`.
  - Feature weights: `merchant_key` word 1–2 grams (`1.5`), supplemental raw words (`0.75`), word-boundary padded `char_wb` 3–5 n-grams (`1.0`), sublinear TF `1 + ln(tf)`, smooth IDF `ln((N+1)/(df+1)) + 1`, unit $L_2$ norm, `mag:log2` (`1.2`), `amt:round` (`0.8`), `sign:debit|credit` (`1.5`), `dom:start|early|mid|late|end` (`0.7`), `acct:<kind>` (`1.0`).
  - **CNB (`50–199` rows):** Computes positive $w_{ci} = -\log\hat{\theta}_{\tilde{c}i}$, divides by **mean** $|w_{c\cdot}|$ (keeping weights $O(1)$ independent of $|V|$), subtracts per-feature column mean across classes, adds `0.25 * log(prior)`, and calibrates `score_scale ∈ {2,4,6,8,12,16,24}` via minimum validation NLL before temperature softmax.
  - **Multinomial LogReg (`>= 200` rows):** Deterministic `mulberry32` PRNG + Fisher-Yates SGD (`16–28` epochs, `lr = 1.6 / (1 + 0.08 * epoch)`, per-epoch $L_2$ decay), stratified 80/20 holdout evaluation before 100% refit.
  - **Confidence gate (`pipeline.ts`):** `>= 0.85` auto `local_ml`; `0.60–0.84` `quick_review_ml` (leaves `category_id = NULL`, stores top hint in `second_category_id` / `second_confidence` for 1-click review); `< 0.60` `unknown_rows` eligible for AI batching.
- **Rules & Habit Learning (`worker/classify/rules.ts`):**
  - Explicit `isSafeRegex` ReDoS guard (max 200 chars, max 500-char input, rejects backreferences `\1..\9`, adjacent quantifiers, quantified groups containing quantifiers/alternation, `> 6` quantifiers).
  - Three stages (`pre` → `classify` → `post`); within `classify`, first category/transfer rule locks category so lower-priority rules don't overwrite; Actual-style **3-of-last-5** habit rule suggestions exclude omnibus/P2P keys and already-covered merchants.
- **Descriptor Normalizer (`worker/ingest/normalize.ts`):** Handles Zelle counterparties, Chase `ORIG CO NAME:`, BofA `DES:/ID:/INDN:/CO ID:`, ACH SEC tails (`PPD`/`WEB`/`CCD`), POS prefixes (`SQ *`, `TST*`, `TOAST*`, `PAYPAL *` except `INST XFER`), fixed-width multi-space location tails, star ref codes (`AMZN MKTP US*2M81...`), store numbers + trailing city/state/ZIP/phone, plus transacted-date extraction (`CHECKCARD MMDD` with Dec/Jan rollover).
- **3-Pass Dedup (`worker/ingest/dedup.ts`) & Transfer Pairing (`worker/ingest/transfers.ts`):**
  - Pre-assigns deterministic per-`(posted_date, amount_cents, merchant_key)` occurrence sequence `seq = 0, 1, ...` **before** filtering so two identical same-day coffees both survive first import and both deduplicate on re-upload.
  - Tracks `matchedExistingTxIds` across Passes A/B/C so Pass C (`±3` days exact-amount + merchant token Jaccard `>= 0.5`) performs strict 1-to-1 matching against unused DB rows; Passes A & B explicitly include soft-deleted rows.
  - Transfer pairing (`±4` days, distinct accounts, opposite exact cents) scores pairs by cue presence + account-kind affinity + date proximity + same-institution bonus, and guards against mis-pairing CC refunds (`hasRefundCue`) or CC purchase + unrelated checking deposit without transfer cues.
- **AI Batching & PII Scrubber (`worker/ai/{deepseek,pii-redact}.ts`):**
  - Single egress chokepoint (`redactSampleDescription`) strips emails, phones, PO boxes & street addresses, names after `ZELLE`/`VENMO`/`WIRE`/`TRANSFER TO|FROM`/`INDN:`, `CONF#`/`REF`/`TRACE`/`AUTH`/`CO ID`, check numbers, masked card/acct numbers, and `>= 5`-digit numbers, capping samples at 160 chars.
  - Clusters split by `direction` (`debit`/`credit`) and merge branch stems (`computeMerchantStem` + `>= 6`-char word-boundary prefix match); chunk size clamped `50..150` (default `100`).
  - Minor drift vs architecture: model default changed from `deepseek-flash-4.1` to `deepseek-flash` with `effort: 'low'`, `temperature: 0.1`, `90s` timeout; `ai_call_runs.status` uses `dry_run` + `partial` (instead of `preview`).

### F. Real-World Multi-Bank Parser Quirks (`web/src/lib/parsers/{index,csv,ofx,pdf}.ts`)
- **Format Sniffing & Decoding (`index.ts`):** Magic-byte sniffing (`%PDF-`, `OFXHEADER:`/`<OFX`, `INTU.BID` → `qfx`), `.txt` OFX detection, strict UTF-8 decoding with `windows-1252` fallback (`CHARSET:1252`), 4 MiB cap on optional raw archival base64 upload.
- **CSV Engine (`csv.ts` — 14 detection branches covering 9 US banks + custom wizard):**
  - RFC-4180 state machine handling UTF-8 BOM, quoted multiline fields, escaped `""`, auto-delimiter (`,` / `;` / `\t` outside quotes), accounting parens `(123.45)`, trailing minus `123.45-`, trailing `DR`/`CR`, and UTC calendar date validation (rejects invalid dates like Feb 30).
  - **BofA Checking/Savings:** 4–6 row summary preamble (`Beginning balance as of ...`, `Ending balance...`) + synthetic `Beginning balance` row skipped inside table (rescuing opening balance if preamble absent); signed `Amount` + `Running Bal.`.
  - **BofA Credit Card:** `Posted Date,Reference Number,Payee,Address,Amount`; `Reference Number` → `source_fitid`; merges non-duplicate `Address` into `raw_description`; signed.
  - **Apple Card:** `Transaction Date,Clearing Date,Description,Merchant,Category,Type,Amount (USD),Purchased By`; purchases positive / payments negative, normalized primarily via `Type` column (`Payment`/`Credit` positive; `Purchase`/`Installment`/`Interest`/`Debit`/`Fee` negative; fallback `-rawAmt`).
  - **Chase Bank & CC:** Bank uses `Posting Date` + `Check or Slip #` appended to description; CC uses `Transaction Date` + `Post Date` + non-redundant `Memo` merge.
  - **Capital One CC & 360 Bank:** CC splits `Debit`/`Credit` columns; 360 Bank uses unsigned `Transaction Amount` + `Transaction Type` (`Debit`/`Credit`).
  - **Citi:** Split `Debit`/`Credit` (`Status,Date,Description,Debit,Credit`) — *note:* implemented parser does not yet filter `Status = Pending` (gap vs architecture spec!).
  - **Discover Card & Bank:** Card has `Trans. Date`/`Trans Date` + `Post Date` with **inverted CC signs** (`-rawAmt`); Bank uses split `Debit`/`Credit`.
  - **Ally Bank:** `Date, Time, Amount, Type, Description` (signed).
  - **American Express:** Inverted CC signs (`-rawAmt`); supports both minimal (`Date,Description,Amount`) and extended (`Card Member`, `Extended Details`, `Reference`) exports; **strips single-quote padding** (`'32025...'`) around `Reference` before storing as `source_fitid`.
  - **Wells Fargo:** Headerless 5-column signature `[date, amount, "*"|"", checkNum, desc]` verified across first 5 non-empty rows; appends `Check #<num>`.
- **OFX/QFX (`ofx.ts`):** Supports unclosed OFX 1.x SGML and OFX 2.x XML, dotted tags (`<INTU.BID>`), XML/HTML entities, European comma decimals (`-12,34`), calendar-only `YYYYMMDD` slice (avoids timezone day-shift), clean `<NAME>` + non-redundant `<MEMO>` concatenation (never overwrites `<NAME>`), preserves `<TRNTYPE>CREDIT` sign, and detects non-standard unsigned exporters (all-positive amounts with both `DEBIT`/`POS`/`FEE` and `CREDIT`/`DEP` types). Identifies BofA via `ORG` or `INTU.BID` (`2430`, `5959`).
- **PDF (`pdf.ts`):** Browser `pdfjs-dist` `(x, y)` span grouping (`Y_TOLERANCE = 2.6`, gap-based space insertion `> 1.2`); period parser resolving `"Month DD - Month DD, YYYY"` Dec→Jan rollovers; 25+ boilerplate line filters; **BofA Checking PDF** handles 4 sections including 1- or 2-column `Checks` rows and wrapped multi-line ACH metadata/amounts; **BofA Credit Card PDF** handles 6 sections, negates `Previous Balance`/`New Balance` (handling `CR` credit balances) so `opening_cents + sum(rows) === ending_cents` holds identically, and matches 3 row layouts (2-date + Ref4 + Acct4, 2-date, 1-date).

### G. Test Suite Coverage & Gaps (`tests/core.test.ts`)
- **Covered (8 unit tests):** BofA Checking CSV preamble + penny checksum; BofA QFX SGML dotted tags + FITID/CREDIT; BofA descriptor normalization + omnibus flag; PII redaction + branch clustering + omnibus exclusion; `anchor_day` Jan 31→Feb 28→Mar 31 clamping + biweekly paydays; PBKDF2-SHA256 hash/verify; AES-256-GCM encrypt/decrypt; SimpleFIN SSRF allowlist.
- **Unverified gaps (must be covered in spec's `verification/` suite):** Local ML (CNB sign/normalization, LogReg convergence, poison-loop exclusion, cold-start threshold), 3-pass dedup (same-day repeat charges, soft-delete tombstones, ±3d fuzzy 1-to-1 claim), transfer pairing/unpairing & CC refund guard, budget engine (`Free-to-Use` CC double-count guard, Paycheck Bridge backward overflow cascade, 3 rollover modes, split-parent sum equality), PDF/other-8-bank CSV parsers, and multi-tenant isolation.

---

## 2. The 5 UI Design Paradigms (`~/finance/designs/`)

All 5 interactive prototypes share the same 6-area functional architecture (Daily Check-In/Runway, Budget, Analytics, Transactions/Ledger, Upload/Inbox Triage, Bills & Goals + persistent AI Telemetry Pill) while exploring five radically distinct visual, navigational, and display paradigms:

| Paradigm (`folder`) | Aesthetic & Palette | Typography | Navigation & Layout | Signature Display Modes & Hero Focus |
| :--- | :--- | :--- | :--- | :--- |
| **1. Editorial Ledger** (`editorial-ledger`, *"Ledger & Loom"*) | Warm ivory broadsheet (`#FAF7F2` canvas, `#FFFFFF` cards, `#F2ECE1` linen, `#1F5E4B` sage, `#C24D33` terracotta, `#B07D2B` gold, `4px` crisp corners) | `Instrument Serif` editorial headlines + `Inter` body + `IBM Plex Mono` tabular numerals | Sticky top broadsheet masthead with 6 tabs (`Daily Check-In`, `Budget`, `Analytics`, `Transactions`, `Upload`, `Bills & Goals`) + right AI pill | Serif one-sentence **Operational Pulse**, calm Cash on Hand next to variable category pacing, print-like tables |
| **2. Obsidian Command** (`obsidian-command`, *"Obsidian Command"*) | Dark FinTech cockpit (`#0B0D11` canvas, `#12161F` panels, `#2EE59D` mint, `#38BDF8` cyan, `#F59E0B` amber, `#F43F5E` crimson, `#A78BFA` violet) | `Plus Jakarta Sans` UI + `JetBrains Mono` numerals & keycaps | Fixed `228px` slim left sidebar with `1–6` numeric hotkeys (`Home`, `Budget`, `Analytics`, `Ledger`, `Inbox`, `Bills & Goals`) + `⌘K` command search | Glowing MTD cumulative **Burn Curve**, **Spending-vs-Normal Deviation Treemap**, keyboard-driven rapid inbox triage |
| **3. Mint Bento** (`mint-bento`, *"Mintly"*) | Soft tactile bento (`#F3F6FA` mist with radial mint/lavender glow, `#FFFFFF` `24px`-radius cards, `#10B981` mint, `#2563EB` cobalt, `#F43F5E` coral, `#6366F1` lavender) | `DM Sans` rounded humanist + `JetBrains Mono` numerals | Sticky floating top pill bar (`Home`, `Budget`, `Analytics`, `Transactions`, `Upload`, `Bills & Goals`) | Oversized **Free-to-Use** hero bento tile, circular **Daily Allowance Rings**, **Outlier-Aware Daily Heatmap** |
| **4. Gridline Precision** (`gridline-precision`, *"GRIDLINE"*) | Swiss technical workbench (stark `#FFFFFF` bg, `#D9DEE7` hairlines, `#0F172A` ink, `#0052CC` Swiss blue, `#0A7F42` green, `#C81E1E` red, `2px` sharp corners) | `IBM Plex Sans` (`13px` dense) + `IBM Plex Mono` tabular alignment | Compact `44px` top Swiss strip (`Overview`, `Budget Grid`, `Analytics`, `Ledger`, `Import & AI`, `Statements & Bills`) | Explicit **Formula KPI Ribbon**, **3-Month Budget Planning Grid**, **Variance Tree**, **12-Month Matrix**, and **Credit Card Statement Cycles** |
| **5. Paycheck Horizon** (`paycheck-horizon`, *"Paycheck Horizon"*) *(Selected for `app/`)* | Deep midnight-teal upper horizon band (`#091E23`/`#0E2A30` + `#2DD4BF` seafoam glow) paired with warm-mist lower analytical canvas (`#F5F7F6`, `#FFFFFF` cards, `#0D9488` teal, `#D97706` marigold, `#DC4C3E` rust) | `Space Grotesk` display + `Inter` body + `IBM Plex Mono` numerals | Full-bleed dark teal header band with pill nav (`Runway`, `Budget`, `Bill Calendar`, `Analytics`, `Transactions`, `Upload & Triage`; expanded in `app/` to 9 routes adding `/accounts`, `/automation`, `/settings`) | **14-Day Forward Cash Runway** hero chart, **Paycheck Bridge** timeline nodes, **Payday Calendar**, **12-Month Recurring Cap Chart**, and color-coded **Provenance Badges** |

- **Spec takeaway:** Core screen specs should stay **theme-agnostic** (defining semantic data contracts, layouts, ASCII wireframes, and selectable visualization/display modes — e.g., the 4 Budget Planner modes and 7 Analytics views), while documenting these 5 visual paradigms as selectable presentation themes so downstream UI builds can adopt Paycheck Horizon or explore alternatives cleanly.

---

## 3. Architecture Decoupling Inventory & Checklist (All 26 Docs in `~/finance/architecture/`)

Scanning all 26 markdown files in `/Users/henneberger/finance/architecture/` revealed **host, runtime, auth-provider, and LLM-vendor coupling leaked into 26 of 26 documents** (even core domain, pipeline, and screen specs).

### Inventory of Couplings Found Across the 26 Docs

| Coupling Category | Leak Scope (out of 26 docs) | Concrete Vendor/Host Bindings Found | Decoupled Core Abstraction | Where Concrete Binding Belongs |
| :--- | :---: | :--- | :--- | :--- |
| **Compute & Web Hosting** | **26 / 26** | `Cloudflare Workers`, `Static Web Assets`, `ASSETS`, `Edge`, `10 ms CPU ceiling`, `Wrangler` | Stateless HTTP/JSON API Server + Static Web Frontend + Client-Side Statement Pre-Parser (with latency/CPU budget targets, not vendor limits) | `QUERIES.md` + `operations/` deployment profile |
| **Relational Database** | **26 / 26** | `Cloudflare D1`, `D1Database`, `SQLite`, `D1 Time Travel`, `5 GB / 5M reads / 100k writes` | Portable ACID Relational Store (`user_id`-scoped tables, composite indexes, integer-cent types, atomic batches, point-in-time recovery capability) | `QUERIES.md` + `operations/persistence-and-cost.md` |
| **Object / Blob Storage** | **22 / 26** | `Cloudflare R2`, `R2Bucket`, `r2_object_key`, `staged_payload_r2_key`, `redacted_payload_r2_key`, `$0 egress` | Abstract **Blob Store Port** (`blob_key`, optional with cache/DB fallback; logical namespaces `users/{user_id}/{statements,models,ai-audits,exports}/...`) | `QUERIES.md` + `operations/persistence-and-cost.md` |
| **Cache / Ephemeral KV** | **25 / 26** | `Cloudflare KV`, `KVNamespace`, `1k writes/day`, `60s eventual consistency` | Abstract **Key-Value Cache Port** (TTL-scoped ephemeral state, read-through summary cache, optional single-store fallback; authoritative state always in relational DB) | `QUERIES.md` + `operations/persistence-and-cost.md` |
| **Scheduler & Async Jobs** | **22 / 26** | `Cloudflare Cron Triggers`, `scheduled()`, `Cloudflare Queues` | Abstract **Scheduled Job & Optional Async Worker Port** (idempotent per-user handlers triggered on hourly/daily/weekly cadences + manual API trigger) | `operations/background-processes.md` |
| **Identity Provider** | **25 / 26** | `Google Login`, `Google OAuth 2.0 / OIDC`, `google_sub`, `accounts.google.com`, `global:google_jwks` | Abstract **Identity & Session Port**: `users.id` immutable opaque PK; pluggable auth methods (`oidc_subject` / `password_hash` / `local_single_user`), opaque hashed sessions, CSRF/Origin checks | `QUERIES.md` (auth choice) + `operations/auth-and-tenancy.md` |
| **Generative LLM Provider** | **24 / 26** | `DeepSeek Flash 4.1`, `deepseek-flash-4.1`, `deepseek-flash`, `DEEPSEEK_API_KEY`, `api.deepseek.com` | Abstract **Structured Batch LLM Port** (`llm_provider`, `model_id`, `LLM_API_KEY` secret, strict JSON Schema contract, Pre-Flight Gate, Zero-AI Mode, Monthly Call Cap, immutable AI Call Ledger) | `QUERIES.md` (model/provider/key) + `operations/ai-governance.md` |
| **Bank Sync Posture** | **2 / 26** | Explicit ban on SimpleFIN/Plaid in `overview.md` & `privacy-security-and-recovery.md` | **Statement-Upload Primary + Optional Read-Only Connector Port** (e.g., SimpleFIN Bridge with AES-256-GCM secret encryption + SSRF host allowlist, zero bank credentials ever stored) | `QUERIES.md` + `pipelines/bank-ingestion.md` + `operations/` |

### Mandatory Decoupling Checklist for Main Spec Authoring Wave
1. **Rename vendor-specific schema columns everywhere in core contracts:**
   - `r2_object_key` → `raw_blob_key`; `staged_payload_r2_key` → `staged_payload_key`; `redacted_payload_r2_key` → `redacted_audit_key`.
   - `google_sub` → `external_auth_identities(provider, subject)` or nullable `oidc_provider`/`oidc_subject` alongside optional `username`/`password_hash`.
   - `ai_settings.model_id` default `'deepseek-flash-4.1'` → abstract configurable `model_id` (populated from `QUERIES.md`).
2. **Purge vendor nouns from core domains (`contracts/`, `engine/`, `pipelines/`, `screens/`, `verification/`):**
   - Zero occurrences of `Cloudflare`, `Workers`, `D1`, `R2`, `KV`, `Cron Triggers`, `Queues`, `Wrangler`, `Hono`, `React`, `TypeScript`, `Vite`, `Vitest`, `pdfjs-dist`, `Google Login`, or `DeepSeek` in core domain/engine/pipeline/screen specs.
   - Replace with portable port names: `Relational Store`, `Blob Store (optional)`, `Cache Store`, `Scheduler`, `Identity Provider`, `Batch LLM Provider`, `Read-Only Bank Sync Adapter (optional)`.
3. **Isolate deployment, cost, and provider choices strictly into `QUERIES.md` and `operations/`:**
   - `QUERIES.md` captures implementation language/framework, hosting tier, relational/blob/cache backing, auth mode + secret env names, LLM provider/model/endpoint/key (or Zero-AI default), optional SimpleFIN Bridge toggle + encryption key, and live deployment target.
   - `operations/` documents portable operational invariants (multi-tenancy, session revocation, SSRF/PII/CSRF security, idempotent cron cadences, AI metering, backups/export/erasure) with a clearly separated **Reference Deployment Topology** subsection (e.g., Serverless Edge vs. Container/VPS) rather than weaving vendor names into core logic.
4. **Unify drifted constants & contracts caught between `architecture/` and `app/`:**
   - Standardize AI run statuses (`dry_run` vs `preview`, plus `partial`, `zero_ai_skipped`, `cap_blocked`, `succeeded`, `failed`).
   - Standardize Citi pending-row filtering (`Status != Cleared` skip option).
   - Standardize key naming across all staging/cache producers and cleanup jobs (fixing the `staged:` vs `staged_batch:` bug found in `app/`).
   - Include formal invariants (`contracts/formal-invariants.md`) covering integer-cent conservation, split-sum equality, symmetric transfer exclusion, soft-delete dedup monotonicity, poison-loop training isolation, `Free-to-Use` non-double-counting, anchor-day clamping, and AI call cap safety.
