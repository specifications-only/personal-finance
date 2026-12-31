---
id: pipelines.ingestion-and-sync
domain: pipelines
depends_on: [contracts.domain-model, contracts.ports-and-events]
produces: [multi-bank-parsers, statement-checksum-gate, three-pass-dedup, cross-bank-transfer-pairing, readonly-bank-sync]
---

# Bank Ingestion & Read-Only Sync Pipeline

This specification defines the multi-bank ingestion pipeline for personal finance statements and optional read-only bank aggregation. Statement upload is the primary, zero-credential ingestion path—supporting **Bank of America** as a first-class built-in profile across PDF, CSV, and QFX/OFX alongside eight other major US institutions and an interactive Custom CSV Column-Mapping Wizard—complemented by an optional, zero-bank-credential **`ReadOnlyBankSyncPort`** (SimpleFIN Bridge protocol).

All ingestion paths converge on the same authoritative server-side invariants: strict tenant scoping to the authenticated `user_id`, signed 64-bit integer minor units (`Int64MinorUnits`, where outflows/charges `< 0` and inflows/deposits/refunds `> 0`), penny-exact balance/checksum verification, deterministic descriptor normalization, tombstone-inclusive three-pass deduplication, intra-bank and cross-bank transfer pairing, and **zero automatic AI calls during ingestion**.

Related specifications: [Domain Model](../contracts/domain-model.md) · [Ports & Events](../contracts/ports-and-events.md) · [Classification & Non-AI ML](./classification-and-ml.md) · [AI Batch & Metering](./ai-batch-and-metering.md) · [Comparative Synthesis](../comparative.md) · [Build & Deploy Queries](../QUERIES.md).

---

## 1. End-to-End Ingestion Architecture & Trust Boundary

File parsing runs locally in the user's browser so heavy binary/text extraction stays off the API tier and users preview parsed rows before uploading. The API server never trusts client arithmetic: it binds `user_id` strictly from the authenticated session context, persists raw archives via `BlobStorePort` (with graceful fallback to `CacheStorePort` when unconfigured), re-verifies every statement checksum in `Int64MinorUnits`, and executes all relational mutations atomically via `RelationalStorePort`.

```mermaid
flowchart TD
    Upload["Browser Multi-Bank Upload (PDF, CSV, QFX/OFX)"]
    Sniff["Format Sniffing & Decoding (Magic Bytes, UTF-8 / Windows-1252, file_sha256)"]
    PreParse["Browser Pre-Parse (Spatial PDF, RFC-4180 CSV, SGML/XML OFX, or Custom Wizard)"]
    Archive["Archive Raw File (BlobStorePort: users/{user_id}/imports/{batch_id}/raw.{ext})"]
    AsyncOpt["Optional Async Chunk Queue (Large Multi-File Historical Archives)"]
    Checksum["Server Statement Checksum Gate (opening + credits - debits == closing)"]
    Fail["import_batches.status = failed (0 Ledger Mutations + Discrepancy Report)"]
    Norm["Descriptor Scrubbing & Canonical merchant_key + Omnibus/P2P Flag"]
    Dedup["Three-Pass Idempotent Dedup (source_fitid, Composite Fingerprint, Fuzzy Claim)"]
    Xfer["Intra-Bank & Cross-Bank Transfer Pairing (Opposite Minor Units within ±4d)"]
    NonAI["Non-AI Classification Cascade (Stages 0–5, 0 AI Calls)"]
    Stage["Stage Batch (users/{user_id}/imports/{batch_id}/staged.json or u:{user_id}:staged:{batch_id}) + Pre-Flight Preview"]
    Commit["Atomic Commit (RelationalStorePort) -> committed"]
    Undo["Atomic Rollback / Abort -> rolled_back"]

    Upload --> Sniff --> PreParse
    PreParse -->|"Stream Raw Bytes"| Archive
    PreParse -->|"Normalized Row Payload"| Checksum
    PreParse -.->|"Optional Large Archive"| AsyncOpt -.-> Checksum
    Archive --> Checksum
    Checksum -->|"Mismatch / Malformed"| Fail
    Checksum -->|"verified or n_a"| Norm
    Norm --> Dedup --> Xfer --> NonAI --> Stage
    Stage -->|"User Confirms (zero_ai, defer_unknowns, approve_ai_batch)"| Commit
    Stage -->|"User Cancels or TTL Expires"| Undo
    Commit -.->|"Post-Commit Undo"| Undo
```

### Browser vs. Server Authority Rules

| Boundary | Responsibilities | Hard Invariants |
| :--- | :--- | :--- |
| **Browser Pre-Parser** | Sniffs magic bytes (`%PDF-`, `OFXHEADER:`/`<OFX`, `<INTU.BID>` -> `qfx`, `.txt` OFX fallback); decodes strict UTF-8 with `Windows-1252` fallback (`CHARSET:1252`); matches built-in institution header fingerprints from `CacheStorePort`-backed institution catalog; computes `file_sha256`; renders interactive preview. | Client checksum/preview is advisory only; optional raw archival payload capped at `4 MiB` per file (larger files stream directly to `BlobStorePort` when configured). |
| **API Server (Authoritative)** | Derives `user_id` strictly from verified session; checks exact `(user_id, file_sha256)` duplicate uploads (`409 DUPLICATE_FILE_HASH` unless user explicitly confirms re-import); archives raw bytes under `users/{user_id}/imports/{batch_id}/raw.{ext}`; re-computes checksums, normalization, dedup, transfer pairing, and Non-AI staging. | **Zero** ledger mutations until explicit `commit`; **zero** `BatchLlmPort` invocations during upload, staging, or sync; every write scoped by `user_id`. |

---

## 2. Multi-Bank Parsers & Declarative Institution Profiles

All built-in profiles (`institutions.is_builtin = true`, `user_id IS NULL`) and user-saved custom profiles execute against a single declarative `parser_config_json` contract. Every parser normalizes signed cashflow into `Int64MinorUnits` (`outflow < 0`, `inflow > 0`).

### 2.1 RFC-4180 CSV State Machine

- Strips UTF-8 BOM (`0xEF 0xBB 0xBF`), supports quoted multiline fields and escaped `""`, auto-detects delimiters (`,`, `;`, `\t`) strictly outside quotes.
- Parses locale-safe amounts without float intermediates: strips currency symbols and group separators, handles accounting parentheses `(123.45)` -> `-12345`, trailing minus `123.45-`, Unicode minus `−`, and trailing `DR`/`CR` indicators; rejects `> 2` fractional digits for 2-decimal currencies.
- Validates calendar dates strictly in Gregorian UTC calendar space (rejects impossible dates such as `Feb 30` or `Apr 31`).

### 2.2 Bank of America First-Class Built-In Profiles

| BofA Format | Extraction & Quirk Handling | Integrity & Dedup Anchor |
| :--- | :--- | :--- |
| **Mobile App PDF** (Checking, Savings, Credit Card) | Spatial Y-row / X-column extractor (§3); parses Checking/Savings (`Deposits and other additions`, `Withdrawals and other subtractions`, 1- or 2-col `Checks`, `Service fees`) and Credit Card (`Payments and Other Credits`, `Purchases and Adjustments`, `Fees Charged`, `Interest Charged`, `Cash Advances`, `Balance Transfers`); resolves Dec->Jan year rollovers from statement period header. | Mandatory **Statement Checksum Gate** (`opening + credits - debits == closing` penny-exact). |
| **Web Checking / Savings CSV** | Skips 4–6 row summary preamble (`Beginning balance as of ...`, `Ending balance...`) and synthetic `Beginning balance` table row (rescuing `opening_balance_minor` from that row if preamble absent); decodes `Windows-1252` and quoted comma amounts; signed `Amount` + `Running Bal.`. | Mandatory row-to-row `Running Bal.` step checksum across entire file. |
| **Web Credit Card CSV** | Parses `Posted Date,Reference Number,Payee,Address,Amount`; normalizes purchase signs (`outflow < 0`, payments/refunds `> 0`); merges non-duplicate `Address` with `Payee` into immutable `raw_description`. | Stores `Reference Number` directly in `transactions.source_fitid`. |
| **QFX / OFX Web Connect** | Identified via `ORG` or `INTU.BID` (`2430`, `5959`, `6526`); parsed through the SGML v102 + `CHARSET:1252` + dotted-tag normalizer (§4). | Stores `<FITID>` in `source_fitid`; validates `<LEDGERBAL>` / `<AVAILBAL>` with timestamp guard. |

### 2.3 Eight Additional Major US Institution Declarative Profiles

| Institution | Formats | Declarative `parser_config_json` Rules & Real-World Quirks |
| :--- | :--- | :--- |
| **Chase** | Checking & CC CSV, QFX/OFX | Checking: `Posting Date`, `Details`, `Amount`, `Balance`; appends `Check or Slip #` to description. CC: `Transaction Date` -> `transacted_date`, `Post Date` -> `posted_date`, signed `Amount`, merges non-redundant `Memo`. Strips `ORIG CO NAME:` / `PPD ID:`. |
| **Capital One** | CC & 360 Checking CSV, QFX/OFX | CC: split `Debit` / `Credit` columns merged into signed `amount_minor` (`-debit` / `+credit`). 360 Checking: unsigned `Transaction Amount` + `Transaction Type` (`Debit` -> `-`, `Credit` -> `+`). `Posted Date` anchors budget month. |
| **American Express** | CC CSV (minimal & extended), QFX/OFX | Inverted CC charge sign (`outflow_multiplier = -1`). Supports both `Date,Description,Amount` and extended (`Card Member`, `Extended Details`, `Reference`). **Strips surrounding single-quote padding** (`'32025...'` -> `32025...`) before storing `Reference` in `source_fitid`. Strips `AplPay` prefix. |
| **Citi** | Checking & CC CSV, QFX/OFX | Split `Debit` / `Credit` columns (`Status,Date,Description,Debit,Credit`, `MM/DD/YYYY`). **Mandatory Pending-Row Filter:** Rows where `Status != 'Cleared'` (e.g., `Pending`) are **explicitly excluded by default** (reported in pre-flight skipped count) so unsettled holds never distort posted balances or cause duplicates; opt-in toggle required to include pending rows. |
| **Wells Fargo** | Checking & CC CSV, QFX/OFX | **Headerless 5-column signature** `[Date, Amount, "*"|"", CheckNo, Description]` validated across the first 5 non-empty rows; appends `Check #<CheckNo>` when present; strips `PURCHASE AUTHORIZED ON MM/DD` and trailing `CARD ####`. |
| **Discover** | CC & Bank CSV, QFX/OFX | CC: inverted charge sign (`outflow_multiplier = -1`), maps `Trans. Date` / `Trans Date` -> `transacted_date`, `Post Date` -> `posted_date`. Bank: split `Debit` / `Credit`. |
| **Ally** | Checking & Savings CSV, QFX/OFX | Single-column signed `Date,Time,Amount,Type,Description`; forwards `Type` (`Transfer`, `Deposit`, `Withdrawal`) as a transfer/structural cue. |
| **Apple Card** | Monthly CSV & OFX | Columns `Transaction Date,Clearing Date,Description,Merchant,Category,Type,Amount (USD),Purchased By`. **`Type`-driven sign normalization:** `Payment` / `Credit` -> `+abs(amt)`; `Purchase` / `Installment` / `Interest` / `Debit` / `Fee` -> `-abs(amt)`; fallback `-raw_amt`. Maps `Clearing Date` -> `posted_date`, `Transaction Date` -> `transacted_date`, merges `Merchant` + `Description`. |

### 2.4 Browser Custom CSV Column-Mapping Wizard

When an uploaded CSV matches no built-in header fingerprint, the staging response returns `status = 'staged'` with `requires_column_mapping = true` and launches the browser mapping wizard:

- **Configurable Schema Fields:** Header row offset (preamble skip), delimiter, character encoding, date format, `posted_date` column, optional `transacted_date` column, one or more description columns, optional `source_fitid` / reference column, optional status filter (`skip_values`), and amount mode (`signed_single` with optional invert toggle, `split_debit_credit`, or `unsigned_plus_type_column`).
- **Live Preview & Reuse:** Renders live normalized rows (`posted_date`, `merchant_name`, signed `amount_minor`) before applying. Applying sets `requires_column_mapping = false` (staying `staged` with normalized preview rows) and optionally persists the mapping as a user-scoped custom institution profile (`is_builtin = false`, keyed by sorted lowercased header fingerprint) for automatic matching on future statements.

---

## 3. Spatial Y-Row / X-Column PDF Statement Parser

PDF statements lack tabular markup structure. The browser parser extracts positioned text spans `(text, x, y, width, height)` per page and reconstructs tables deterministically:

```text
Algorithm SpatialPdfTableExtract(pages):
  1. Group spans into visual rows:
     Sort page spans by y descending (top-to-bottom), then x ascending.
     Merge consecutive spans into the same row iff |span.y - row.anchor_y| <= Y_TOLERANCE
     (Y_TOLERANCE = min(2.6 pt, 0.5 * median_line_height)).
  2. Reconstruct row text & column tokens:
     Within each row, sort spans by x ascending.
     Insert space between span[k-1] and span[k] iff
       (span[k].x - (span[k-1].x + span[k-1].width)) > GAP_THRESHOLD (1.2 pt or 0.5 * avg_char_width).
     Record rightmost currency token x-coordinate as column anchor.
  3. Extract statement period & balance summary:
     Parse period header ("Month DD, YYYY - Month DD, YYYY" or "Month DD - Month DD, YYYY").
     When start_month > end_month (Dec -> Jan), assign start_year = end_year - 1;
     for each row dated MM/DD, assign year = (MM == 12 && start_month == 12) ? start_year : end_year.
  4. Filter boilerplate:
     Drop >= 25 known header/footer/page-number/summary-disclaimer patterns ("Page N of M",
     "continued on next page", "Customer Service", "Important Information", column header repeats).
  5. Section state machine:
     - Checking/Savings: tracks active section (Deposits [+], Withdrawals [-], Checks [-], Fees [-]);
       supports 1- or 2-column Checks layouts and joins wrapped continuation lines (ACH DES:/ID:/INDN:
       tails and wrapped trailing amounts) onto the active transaction row.
     - Credit Card: tracks 6 sections; negates Previous Balance and New Balance (preserving trailing
       "CR" credit balances as positive) so signed ledger balance convention holds identically;
       matches 3 row layouts: (a) TransDate + PostDate + Description + Ref4 + Acct4 + Amount,
       (b) TransDate + PostDate + Description + Amount, (c) SingleDate + Description + Amount.
```

---

## 4. SGML v102 + `CHARSET:1252` + Dotted-Tag OFX/QFX Normalizer

Grounded in real-world Bank of America QFX exports (`OFXSGML` v102) while explicitly preventing known prior-art bugs ([comparative.md](../comparative.md)):

1. **Header Peek & Encoding Selection:** Inspect ASCII header block before `<OFX>` for `CHARSET:1252` or `ENCODING:USASCII`; decode body using `Windows-1252` (else `UTF-8`).
2. **Dotted-Tag Sanitization & SGML-to-XML Normalization:** Strip dots inside tag names (`<INTU.BID>6526` -> `<INTUBID>6526`), synthesize closing tags for unclosed SGML leaf elements (`<TAG>value\n` -> `<TAG>value</TAG>`), and decode XML/HTML entities (`&amp;`, `&lt;`, `&#39;`, etc.).
3. **Calendar-Only Date Parsing:** Slice the leading `YYYYMMDD` digits of `<DTPOSTED>` / `<DTUSER>` directly into calendar dates, ignoring trailing timezone offsets (e.g., `[-5:EST]`) that cause US off-by-one day shifts when converted through UTC midnight.
4. **Amount Parsing & Unsigned-Exporter Safeguard:** Accept European comma decimals (`-12,34`) and accounting parentheses `(30.00)`. Inspect the batch's `<TRNAMT>` signs: if **every** row has `raw_amount > 0` AND the file contains both outflow `<TRNTYPE>` values (`DEBIT`, `POS`, `ATM`, `FEE`, `CHECK`, `SRVCHG`, `PAYMENT`, `CASH`, `XFER` out) and inflow `<TRNTYPE>` values (`CREDIT`, `DEP`, `INT`, `DIV`, `DIRECTDEP`), activate unsigned-exporter normalization assigning `-abs(amt)` to outflow types and `+abs(amt)` to inflow types. Otherwise preserve signed `<TRNAMT>` verbatim (never misclassifying negative `POS`/`ATM`/`FEE` rows as deposits).
5. **Preserved `<FITID>`, Merged `<NAME>` + `<MEMO>`, Safe `<TRNTYPE>CREDIT`:**
   - Retain `<FITID>` verbatim in `transactions.source_fitid`.
   - Combine `<NAME>` and `<MEMO>`: if both present and neither is a case-insensitive substring of the other, emit `"<NAME> - <MEMO>"`; never let `<MEMO>` silently overwrite `<NAME>`.
   - Treat `<TRNTYPE>CREDIT` inflows as signed positive inflows (never coercing them into empty-source transfers; credit card payments are handled cleanly by Cross-Bank Transfer Pairing in §8, leaving card merchant refunds intact as expense offsets).
6. **Balance Timestamp Guard:** Read `<LEDGERBAL><BALAMT>` and `<DTASOF>`; never allow an older uploaded OFX file (`DTASOF < account.last_balance_as_of`) to overwrite a newer account balance.

---

## 5. Penny-Exact Statement Checksum Gate

Every upload carrying balance anchors executes server-side checksum verification in `Int64MinorUnits` prior to staging:

```text
Statement-Anchored Gate (PDF & OFX with opening + closing anchors):
  credits_minor = SUM(tx.amount_minor WHERE tx.amount_minor > 0)
  debits_minor  = SUM(-tx.amount_minor WHERE tx.amount_minor < 0)
  diff_minor    = (opening_minor + credits_minor - debits_minor) - closing_minor
  PASS iff diff_minor == 0

Running-Balance Step Gate (Checking/Savings CSV with Running Bal. column):
  If opening_minor is present:
    PASS row 0 iff opening_minor + row[0].amount_minor == row[0].running_bal_minor
  For every consecutive row i in [1 .. N-1]:
    PASS row i iff row[i-1].running_bal_minor + row[i].amount_minor == row[i].running_bal_minor
```

| `checksum_status` | Condition | Pipeline Effect |
| :--- | :--- | :--- |
| `verified` | Exact `0` minor-unit discrepancy across statement or every running-balance step. | Proceeds to normalization and staging. |
| `mismatch` | Any non-zero `diff_minor` or broken running-balance step. | **Hard-blocks staging & commit** (`422 CHECKSUM_MISMATCH`); marks `import_batches.status = 'failed'`; writes `0` ledger rows; returns exact `expected_closing_minor`, `computed_closing_minor`, `diff_minor`, and offending row/section indices. |
| `n_a` | Format omits balance anchors (e.g., standard CC CSV without running balance). | Proceeds to normalization and staging; flagged in batch audit metadata. |

---

## 6. Descriptor Scrubbing & Canonical Merchant Key

Every row preserves `raw_description` verbatim and immutable, then passes through a deterministic, linear-time normalization pipeline:

```text
raw_description (immutable)
  1. Extract transacted_date (if missing) from "CHECKCARD MMDD" or "PURCHASE AUTHORIZED ON MM/DD"
     (resolving Dec/Jan year rollover relative to posted_date).
  2. Strip bank transport wrappers:
     - BofA: CHECKCARD MMDD, PURCHASE AUTHORIZED ON MM/DD, DES:<x> ID:<x> INDN:<x> CO ID:<x>,
             SEC codes (PPD/WEB/CCD), Zelle Conf# <token>
     - Chase / Amex / Wells Fargo: ORIG CO NAME:, PPD ID:, AplPay, trailing CARD ####
  3. Strip payment-facilitator prefixes:
     SQ *, TST*, TOAST*, SP , AMZN MKTP US*<ref>, PAYPAL * (preserving "PAYPAL INST XFER")
  4. Strip store/location/reference tails:
     Fixed-width multi-space location tails, star ref codes (*2K4L198Q1), store numbers
     (#07604, STORE 142), phone numbers, trailing US city/state/ZIP tokens.
  5. Escape '#' -> '##' inside imported notes to prevent bogus auto-tag creation.
  6. Emit Title-Case merchant_name + lowercase ASCII alphanumeric canonical merchant_key.
  7. Flag is_omnibus_or_p2p = (merchant_key IN OMNIBUS_OR_P2P_KEYS).
```

**Canonical Omnibus & P2P Key Set (17 keys):** `amazon`, `amzn`, `amzn mktp`, `amazon marketplace`, `target`, `costco`, `walmart`, `wal mart`, `sams club`, `zelle`, `venmo`, `paypal`, `cash app`, `square cash`, `apple cash`, `atm withdrawal`, `atm`.

| Institution & Format | Immutable `raw_description` | `merchant_name` | Canonical `merchant_key` | Omnibus/P2P |
| :--- | :--- | :--- | :--- | :---: |
| BofA Checking CSV | `CHECKCARD 0412 STARBUCKS STORE 07604 SEATTLE WA` | `Starbucks` | `starbucks` | `false` |
| BofA Checking ACH | `VERIZON WIRELESS DES:PAYMENTS ID:994021 INDN:DOE JANE CO ID:123456` | `Verizon Wireless` | `verizon wireless` | `false` |
| BofA Zelle | `Zelle payment to Alex Rivera Conf# 9x8k2m1p` | `Zelle` | `zelle` | `true` |
| Chase CC CSV | `TST* BLUE BOTTLE COFFEE SAN FRANCISCO CA` | `Blue Bottle Coffee` | `blue bottle coffee` | `false` |
| Amex CC CSV | `AplPay AMZN MKTP US*2K4L198Q1 AMZN.COM/BILL WA` | `Amazon` | `amazon` | `true` |
| Capital One CSV | `SQ *LOCAL BIKE SHOP #042 AUSTIN TX` | `Local Bike Shop` | `local bike shop` | `false` |

---

## 7. Three-Pass Idempotent Deduplication

Re-uploading overlapping date windows, switching formats (CSV <-> PDF <-> QFX), or syncing via `ReadOnlyBankSyncPort` must never duplicate transactions or resurrect user-deleted entries. All three passes scope strictly to `(user_id, account_id)`.

**Pre-Pass Preparation:**
1. Before filtering, partition incoming rows by `(posted_date, amount_minor, merchant_key)` and assign deterministic `occurrence_seq = 0, 1, 2, ...` in stable file order. This ensures two legitimate identical same-day charges (e.g., two `$4.75` coffees on the same day) receive distinct fingerprints (`seq = 0`, `seq = 1`) so both survive first import and both deduplicate cleanly on re-upload.
2. Maintain an in-batch `claimed_existing_ids` set across all three passes so every existing row can be claimed **at most once** (strict 1-to-1 matching).

| Pass | Scope & Inclusion | Exact Matching Predicate | Purpose & Mutation Rules |
| :--- | :--- | :--- | :--- |
| **Pass 1: Native `source_fitid`** | `(user_id, account_id)` **including `deleted_at_ms IS NOT NULL` tombstones** | `incoming.source_fitid IS NOT NULL AND existing.source_fitid == incoming.source_fitid` | Lossless idempotency for OFX `<FITID>`, BofA/Amex `Reference Number`, and sync provider IDs. Soft-deleted rows stay suppressed forever. |
| **Pass 2: Composite Occurrence Fingerprint** | `(user_id, account_id)` **including `deleted_at_ms IS NOT NULL` tombstones** | `existing.import_hash == SHA256(user_id \| account_id \| posted_date \| amount_minor \| merchant_key \| occurrence_seq)` | Primary guard for CSV/PDF lacking native IDs. Handles identical same-day charges without false collisions and respects tombstones. |
| **Pass 3: Fuzzy Pending-to-Posted & Cross-Format Claim** | `(user_id, account_id)`, active unclaimed rows (`deleted_at_ms IS NULL`, `id NOT IN claimed_existing_ids`) | Exact `amount_minor`; `|incoming.posted_date - existing.posted_date| <= 3 days` (or up to `8 days` backward-only when claiming an unambiguous single `existing.is_pending = true` row); AND (`incoming.merchant_key == existing.merchant_key` OR token Jaccard `>= 0.50`). Ranked by nearest date distance, tie-breaking toward `existing.source_fitid IS NULL`. | Bridges CSV <-> PDF <-> QFX transitions and pending-to-posted ID rotations. **Strict ID Guard:** Skips any candidate where BOTH incoming and existing carry distinct non-null `source_fitid`s unless `existing.is_pending = true`. |

**Edit-Lock & Pending-Clear Preservation Invariants:**
- Matched rows with `user_locked = true` or `reconciled = true` are immutable: re-imports never overwrite `category_id`, `merchant_name`, splits, or notes—with one narrow exception: when a same-ID or claimed pending transaction posts, `is_pending` transitions `true -> false` and `posted_date` updates cleanly.
- Unlocked Pass 3 matches may back-fill missing `source_fitid` or `transacted_date` without overwriting user edits.
- Pending tip adjustments (posted debit `0% < delta <= 30%` higher within `3` days with matching merchant) are **never** auto-merged; they attach a `potential_posted_match_id` hint for 1-click user confirmation.

---

## 8. Intra-Bank & Cross-Bank Transfer Pairing

After deduplication and before category classification, the server scans across **all active accounts owned by `user_id`** (matching incoming rows against both batch siblings and existing ledger rows within a `90`-day active window) to detect intra-bank (e.g., BofA Checking <-> BofA Credit Card / Savings) and cross-bank (e.g., BofA Checking <-> Chase, Capital One, Amex, Citi, Wells Fargo, Discover, Ally, Apple Card) money movement.

### Candidate Predicate & Scoring

Two transactions `(A, B)` form a valid transfer candidate iff:
1. `A.user_id == B.user_id` AND `A.account_id != B.account_id`
2. `A.amount_minor + B.amount_minor == 0` (penny-exact opposite signs)
3. `|A.posted_date - B.posted_date| <= 4 days`
4. Neither row is deleted, split (`is_split_parent = false`), or already paired (`transfer_pair_id IS NULL`)
5. `(user_id, min(A.id, B.id), max(A.id, B.id))` is **absent** from `rejected_transfer_pairs`

Candidates are greedily matched 1-to-1 in descending composite score order:
- `+40` for transfer / credit-card autopay ACH cues (`ONLINE BANKING PAYMENT TO CRD`, `AUTOPAY`, `EPAYMENT`, `ONLINE TRANSFER`, `ACH PMT`, `CREDIT CARD BILL PAY`, `CHASE CREDIT CRD`, `AMEX EPAYMENT`, `CITI AUTOPAY`, `CAPITAL ONE MOBILE PMT`, `DISCOVER E-PAYMENT`, `APPLECARD GSBANK`, `TRANSFER TO/FROM`)
- `+25` for natural account-kind affinity (`checking <-> credit_card` or `checking <-> savings`)
- `+15` for same institution
- `-3 * |A.posted_date - B.posted_date|` date-distance penalty

### Auto-Confirmation vs. Pending Review & Safety Guards

| Outcome State | Trigger Condition | Ledger Effect |
| :--- | :--- | :--- |
| **`confirmed`** (auto-paired) | Score `>= 50` (cued checking <-> CC autopay ACH or checking <-> savings transfer) and passes all safety guards. | Sets symmetric `transfer_pair_id`, `classification_source = 'transfer_linker'`, `transaction_kind = 'cc_payment'` (if either leg is `credit_card`) or `'funds_movement'`, `category_id = NULL` (excluded from spend/income budgets; preserves exact balances). |
| **`pending`** (review card) | Valid opposite-amount pair lacking transfer cues (score `< 50`) or ambiguous multiple candidates. | Surfaces 1-click Confirm / Reject transfer card in Quick Review; leaves legs unpaired until confirmed. |
| **Rejected** | User unlinks or rejects a candidate (`suppress_future_match = true`). | Clears symmetric `transfer_pair_id` and inserts `(user_id, min(A.id, B.id), max(A.id, B.id))` into `rejected_transfer_pairs` so future uploads/syncs permanently suppress the pair. |

**Mandatory Safety Guards:**
- **Credit-Card Refund Guard:** A positive credit card row (`amount_minor > 0`) matching refund cues (`REFUND`, `RETURN`, `REVERSAL`, `CREDIT VOUCHER`) or lacking both a matching checking outflow and payment cues remains an **expense refund** in its spending category.
- **Unrelated-Deposit Guard:** A negative credit card purchase (`amount_minor < 0`) paired against a positive checking deposit (`amount_minor > 0`) is **never** auto-paired without explicit transfer cues.
- **Re-Import Kind Protection:** Re-importing either leg of an already-`confirmed` transfer preserves its `transfer_pair_id` and `transaction_kind` (never clobbering it back to `standard` or double-counting loan legs).

---

## 9. Optional Read-Only Bank Sync (`ReadOnlyBankSyncPort` — SimpleFIN Bridge)

When enabled in [QUERIES.md](../QUERIES.md), users may optionally link a read-only SimpleFIN Bridge connection without ever entering bank usernames or passwords into this application.

### 9.1 Security, Secret Encryption & SSRF Protection

1. **Fail-Closed Key Check Before Token Claim:** SimpleFIN Setup Tokens (Base64-encoded single-use claim URLs) burn permanently on first HTTP POST. Before performing the claim request, the server **MUST** verify that `SIMPLEFIN_ENCRYPTION_KEY` (declared in [QUERIES.md](../QUERIES.md)) is configured and non-empty; if missing, abort immediately with `503 SYNC_UNAVAILABLE` (`encryption_key_missing`) without touching the token.
2. **Strict SSRF Host Allowlist:** Every outbound URL (claim URL, claimed Access URL, and up to `5` manual redirect hops) MUST pass `isAllowedSimpleFinUrl`:
   - Scheme strictly `https://` and port strictly `443`.
   - Reject IPv4 literals, IPv6 literals, numeric/hex IP encodings, `localhost`, `.local`, `.internal`, RFC 1918, RFC 6598 CGNAT (`100.64.0.0/10`), and link-local ranges (including embedded IPv4-in-IPv6 forms).
   - Hostname strictly `simplefin.org` or `*.simplefin.org`.
   - Strip `Authorization` header on any cross-origin redirect.
3. **AES-256-GCM Encryption at Rest:** Encrypt the claimed Access URL using `AES-256-GCM` with a fresh 96-bit (12-byte) CSPRNG IV and 256-bit key derived via `SHA-256(SIMPLEFIN_ENCRYPTION_KEY)`, serialized as `v1$<iv_b64url>$<ciphertext_plus_tag_b64url>`. Never log plaintext Access URLs or return them to clients.
4. **Inline Credentials Header Stripping:** SimpleFIN Access URLs embed `https://user:pass@host/...`. Because strict HTTP clients reject URLs with inline credentials, strip `user:pass` from the request URL and transmit an explicit `Authorization: Basic <base64(user:pass)>` header.
5. **Live Pre-Validation & Payload Reuse:** Validate the claimed Access URL with an initial `GET /accounts` request **before** persisting the connection, and pass that `preFetchedAccountSet` directly into the initial sync so connection setup consumes only `1` upstream rate-limited call instead of `2`.

### 9.2 Sync Protocol, Lookback, Date Conversion & Penny-Exact Calibration

- **v1 & v2 Error Parsing:** Parse both SimpleFIN v1 `errors: string[]` and v2 `errlist: { code, description, account? }[]` arrays, recording per-account warnings without aborting healthy accounts.
- **Lookback Window:** Clamped strictly to `[1, 89]` days (`89` days on initial connection, `30` days on incremental syncs).
- **Pending & UTC Date Conversion:** Exclude pending rows unless the user explicitly enables `include_pending`; parse Unix epoch seconds strictly in **UTC** (`YYYY-MM-DD`) so evening US timestamps do not shift backward by one day. Deduplicate subsumed `payee`/`description`/`memo` substrings before constructing `raw_description`.
- **Account Mapping & Liability Polarity Guard:** Map `org` metadata to the built-in 9-bank catalog (or auto-create a custom institution) and infer `credit_card` / `savings` / `checking`. Explicitly handle Bank of America SimpleFIN dual-negative liability balances (where both `balance` and `available-balance` arrive negative for owed debt and positive for overpayments) via per-account `balance_sign_override` + loan/CC polarity check.
- **0-AI Ingestion:** Pass fetched transactions through the exact same Descriptor Normalization (§6), Three-Pass Deduplication (§7), 90-day Cross-Bank Transfer Pairing (§8), and Non-AI Classification Cascade ([Classification & Non-AI ML](./classification-and-ml.md))—guaranteeing **`0` AI calls** during interactive or scheduled syncs. Unresolved unknowns land cleanly in Quick Review / Deferred Queue.
- **Penny-Exact Opening Balance Calibration:** On every synced account, reconcile the derived ledger balance to SimpleFIN's reported live balance without inserting synthetic adjustment transactions:
  ```text
  account.opening_balance_date  = '1970-01-01'
  account.opening_balance_minor = reported_balance_minor
                                  - SUM(tx.amount_minor WHERE tx.account_id = account.id AND tx.deleted_at IS NULL)
  ```
- **Sync Run Audit Log & Safe Disconnect:** Every run writes a `simplefin_sync_runs` row recording `started_at_ms`, `completed_at_ms`, `status`, `accounts_synced`, `accounts_created`, `tx_fetched`, `tx_inserted`, `tx_duplicates`, `transfers_paired`, `non_ai_classified`, `unknown_remaining`, and `errors_json`. Daily scheduled sync (`02:00 UTC`) isolates failures per `user_id`. Disconnecting deletes the encrypted Access URL immediately while preserving all imported accounts and historical transactions.

---

## 10. Explicit State Machines & Failure Recovery (No Dead-End States)

### 10.1 Statement Import Batch Lifecycle (`import_batches.status`)

Canonical enum values match [domain-model.md](../contracts/domain-model.md) (`staged | committed | rolled_back | failed`). Unknown CSV headers enter `staged` with `requires_column_mapping = true` until `POST /api/v1/imports/{batch_id}/map-columns` completes.

```mermaid
stateDiagram-v2
    [*] --> failed: Malformed / 422 CHECKSUM_MISMATCH
    [*] --> staged: POST /api/v1/imports/upload (verified/n_a or requires_column_mapping=true)
    staged --> staged: POST /api/v1/imports/{batch_id}/map-columns or /preflight
    staged --> failed: Invalid mapping / Checksum mismatch
    staged --> committed: POST /api/v1/imports/{batch_id}/commit (preflight_hash + Idempotency-Key)
    staged --> rolled_back: User cancels or 24h TTL cleanup
    committed --> rolled_back: POST /api/v1/imports/{batch_id}/rollback (atomic ledger undo)
    failed --> [*]: User corrects & re-uploads
    rolled_back --> [*]: Clean re-import permitted
```

| State | Side Effects | Recovery / Exit Guarantee |
| :--- | :--- | :--- |
| `staged` *(mapping pending)* | Raw file archived; `requires_column_mapping = true` awaiting user column map. | User submits `POST /api/v1/imports/{batch_id}/map-columns` (clears flag), cancels (`-> rolled_back`), or 24h TTL cleanup purges staging key (`users/{user_id}/imports/{batch_id}/staged.json` / `u:{user_id}:staged:{batch_id}`). |
| `staged` *(ready)* | Staged payload stored at `users/{user_id}/imports/{batch_id}/staged.json` (or cache fallback `u:{user_id}:staged:{batch_id}`, 24h TTL); `0` ledger rows; `0` AI calls. | User commits (`-> committed`), cancels (`-> rolled_back`), or 24h TTL cleanup expires cleanly. |
| `committed` | Atomic `RelationalStorePort` commit of transactions, symmetric transfer links, and cache invalidation; staging key deleted. | Reversible anytime via `POST /api/v1/imports/{batch_id}/rollback`: unlinks `transfer_pair_id`s, removes batch-created rows (clearing their dedup fingerprints so a corrected file re-imports cleanly), detaches batch-promoted rules, recomputes rollups, retains audit row + raw blob. |
| `failed` | Zero ledger mutations; structured error diagnostics persisted. | User fixes file/settings and re-uploads freely (failed `file_sha256` never triggers `409 DUPLICATE_FILE_HASH`). |

### 10.2 Read-Only Bank Sync Connection Lifecycle (`simplefin_connections.status`)

Canonical persisted states match [domain-model.md](../contracts/domain-model.md) (`active | error | disconnected`); transient `validating` and `syncing` phases are short-lived runtime leases bounded by a `5`-minute timeout.

```mermaid
stateDiagram-v2
    [*] --> disconnected
    disconnected --> active: POST /api/v1/sync/simplefin/connect (key check + live verify + 89d sync)
    disconnected --> disconnected: Invalid token / SSRF block / Live check failed
    active --> active: POST /api/v1/sync/simplefin/sync or daily schedule succeeded
    active --> error: Upstream / partial / auth-revoked error or 5m lease timeout
    error --> active: Retry succeeds or fresh Setup Token connected
    active --> disconnected: DELETE /api/v1/sync/simplefin/disconnect (data preserved)
    error --> disconnected: DELETE /api/v1/sync/simplefin/disconnect (data preserved)
```

Every active sync run holds a bounded `5`-minute runtime lease so a crashed executor never traps a connection; the next sync or maintenance sweep transitions expired `running` entries in `simplefin_sync_runs` to `failed` and sets `simplefin_connections.status = 'error'` with a clear retry or reconnect action.
