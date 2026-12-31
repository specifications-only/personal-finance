---
id: pipelines.classification-and-ml
domain: pipelines
depends_on: [contracts.domain-model, pipelines.ingestion-and-sync]
produces: [non-ai-classification-cascade, rule-engine-and-habit-promoter, merchant-memory-ranker, twcnb-and-linear-classifier, omnibus-p2p-bypass]
---

# Non-AI Classification Cascade & Per-User Statistical ML

This specification defines the **Non-AI-First Classification Funnel** that categorizes **90–98%** of multi-bank personal transactions at **`0` AI calls** using deterministic domain primitives, transparent user rules, recency-weighted merchant memory, a curated US merchant dictionary, and a compact, pure-math per-user statistical classifier requiring zero external ML runtimes.

Every lookup, rule evaluation, memory table, and statistical artifact is strictly isolated by `user_id` and executes in `< 2 ms` per transaction using sparse arithmetic. Only the low-confidence, non-ambiguous residual tail graduates to optional, user-approved batch classification ([AI Batch & Metering](./ai-batch-and-metering.md)).

Related specifications: [Domain Model](../contracts/domain-model.md) · [Ingestion & Sync](./ingestion-and-sync.md) · [AI Batch & Metering](./ai-batch-and-metering.md) · [Comparative Synthesis](../comparative.md).

---

## 1. Six-Stage Non-AI-First Classification Cascade

Personal multi-bank spending follows a steep power law: housing, payroll, utilities, grocers, fuel, transit, subscriptions, and local regulars dominate monthly volume. Once [Ingestion & Sync](./ingestion-and-sync.md) produces clean `merchant_key` stems and signed `amount_minor` values, transactions traverse a strict precedence cascade.

**Immutability Gate (Pre-Cascade):** Any row with `user_locked = true` or `reconciled = true` exits immediately untouched (`0` AI calls, `0` automated mutations).

```mermaid
flowchart TD
    In["Normalized Transaction (user_id scoped)"] --> Lock{"user_locked or reconciled?"}
    Lock -->|"Yes"| Keep["Preserve Existing Label (0 AI Calls)"]
    Lock -->|"No"| S0["Stage 0: Transfers & Deterministic Bank Primitives"]
    S0 -->|"Matched"| Out0["transfer_linker / structural (0 AI Calls)"]
    S0 -->|"Unmatched"| S1["Stage 1: Per-User 3-Stage Rules (pre -> classify -> post)"]
    S1 -->|"Category/Transfer Claimed"| Out1["rule (0 AI Calls)"]
    S1 -->|"Unmatched"| S5Gate{"Stage 5 Gate: Omnibus or P2P Merchant? (Amazon, Target, Walmart, Costco, Zelle, Venmo, Cash App, PayPal, ATM)"}
    S5Gate -->|"Yes"| OutQR["Quick Review / Split Inbox (0 AI Calls; Bypass Memory, Dict, ML & AI)"]
    S5Gate -->|"No"| S2["Stage 2: Exponential-Decay Merchant Memory (Alias + Reversed Substring)"]
    S2 -->|"Hit"| Out2["merchant_memory (0 AI Calls)"]
    S2 -->|"Miss"| S3["Stage 3: Curated US Merchant Stem Dictionary (CacheStorePort)"]
    S3 -->|"Hit"| Out3["static_dict (0 AI Calls)"]
    S3 -->|"Miss"| S4["Stage 4: Pure-Math Per-User Classifier (50-199 TWCNB / >=200 L2 LogReg)"]
    S4 -->|"High Conf (>=0.85 & margin>=0.20)"| Out4["local_ml (0 AI Calls)"]
    S4 -->|"Medium Conf (0.60-0.84)"| OutHints["Quick Review with Top-2 Hints (0 AI Calls)"]
    S4 -->|"Low Conf (<0.60) / Untrained / OOV"| Tail["Residual Unknown Tail -> Pre-Flight AI Batching or Quick Review"]
```

> **Precedence Rationale for Stage 5 (Omnibus & P2P Bypass):** Explicit **Stage 1 user rules** ALWAYS evaluate first so a targeted rule (e.g., `merchant_key == 'zelle' AND amount_minor == -240000 -> Rent`) succeeds deterministically. If no Stage 1 rule matches an `is_omnibus_or_p2p = true` merchant, **Stage 5** short-circuits Stages 2, 3, 4, and AI batching straight to Quick Review—preventing blind merchant memory, static dictionaries, statistical ML, or an LLM from guessing on multi-purpose descriptors.

---

## 2. Stage 0: Transfers & Deterministic Bank Primitives

Before merchant categorization executes:

1. **Paired Transfers (`transfer_linker`):** Any transaction carrying a confirmed `transfer_pair_id` from [Ingestion & Sync §8](./ingestion-and-sync.md#8-intra-bank--cross-bank-transfer-pairing) receives `classification_source = 'transfer_linker'`, `category_id = NULL`, and `transaction_kind IN ('funds_movement', 'cc_payment')`.
2. **Deterministic Bank-Native Primitives:** Recognizes unmistakable institution-level events using `(amount_minor sign, account.kind, descriptor cue)`:
   - Payroll direct deposits (`DIRECT DEP`, `PAYROLL`, `ADP`, `GUSTO`, `WORKDAY` with `amount_minor > 0` on `checking`/`savings`) -> user's default Income/Payroll leaf.
   - Bank/savings interest credits (`INTEREST EARNED`, `INTEREST PAID`, `APY CREDIT` with `amount_minor > 0`) -> Interest Income leaf.
   - Card statement credits / cashback (`CASH BACK`, `REWARDS REDEMPTION` with `amount_minor > 0` on `credit_card`) -> Cashback/Rewards leaf.
   - Bank fees (`MONTHLY MAINTENANCE FEE`, `OVERDRAFT FEE`, `WIRE FEE`, `FOREIGN TRANSACTION FEE`, `ATM OPERATOR FEE` with `amount_minor < 0`) -> Bank Fees leaf.

---

## 3. Stage 1: Per-User 3-Stage Rules Engine & Habit Promoter

Combines staged execution, strict boolean predicates, linear-time regex safety, read-only dry-run sandboxing, and transparent habit learning.

### 3.1 Three Execution Stages & Predicate Model

Rules execute in strict stage order **`pre` -> `classify` -> `post`**, ordered within each stage by ascending `priority` (tie-broken by specificity score: exact/set predicates outrank substring/regex predicates, then rule ID):

| Stage | Allowed Actions | Purpose & Claim Semantics |
| :--- | :--- | :--- |
| **`pre`** | Rewrite `merchant_name` / `merchant_key`, strip noisy descriptor substrings, attach normalized metadata. | Runs before matching and classification so messy descriptors normalize into canonical merchants. |
| **`classify`** | Assign leaf `category_id`, apply split template, set `transaction_kind`, set `merchant_id`, append note. | **First-category-claim wins:** once a `classify` rule sets `category_id` (or transfer kind), lower-priority `classify` rules cannot overwrite `category_id` (additive actions like tags still run unless `stop_processing = true`). |
| **`post`** | Add/remove tags, append/format notes, set review flag, apply final catch-all overrides. | Runs after categorization for cross-cutting tagging (e.g., `#tax-deductible`, `#reimbursable`). |

- **Predicates:** Arbitrary `AND` (`match_mode = 'all'`) or `OR` (`match_mode = 'any'`) condition groups over `merchant_key`, `raw_description`, `merchant_name`, `amount_minor` (`eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `is_approx` within `±7.5%`), `direction` (`debit`/`credit`), `account_id`, `account_kind`, `posted_date` (day-of-month or range), and `notes`.
- **Short-Circuit (`stop_processing`):** Halts remaining rules in the current stage when a rule fires (and at condition level, halts remaining `OR` checks on first hit).

### 3.2 ReDoS-Safe Regex Validation (`isSafeRegex`)

All user-authored and AI-suggested regex patterns MUST pass validation before saving and run on a linear-time non-backtracking automaton (preventing catastrophic backtracking DoS):

```text
Predicate isSafeRegex(pattern):
  1. 1 <= length(pattern) <= 200 (hard ceiling 256 chars); target input truncated/capped at 500 chars.
  2. Reject backreferences (\1 .. \9) and lookahead/lookbehind assertions ((?=...), (?!...), (?<=...), (?<!...)).
  3. Reject nested or adjacent quantifiers (e.g., (a+)+, (a*)*, a++, a?+).
  4. Reject any quantified group containing internal quantifiers or overlapping alternation (e.g., (a|aa)+).
  5. Reject patterns with > 6 total quantifier operators (*, +, ?, {m,n}).
  6. Execute exclusively via a linear-time non-backtracking regex engine (or bounded 50ms match timeout).
```

### 3.3 Historical Dry-Run Sandbox

Before activating or editing any rule, `POST /api/v1/rules/test-sandbox` evaluates the candidate rule read-only against the user's existing ledger and returns:
- `matched_count`: total matching active transactions.
- `would_change_count`: unlocked, non-reconciled rows whose category/merchant/tags would actually change.
- `locked_skipped_count`: matching rows skipped because `user_locked = true` or `reconciled = true`.
- `sample_diffs[]`: up to `25` concrete before/after transaction previews.
Zero ledger rows are mutated during dry-run.

### 3.4 Visible "3-of-Last-5" Habit Promoter

Whenever a user manually assigns or confirms a leaf category on a non-omnibus merchant (`is_omnibus_or_p2p = false`) that is not already covered by an active `classify`-stage rule:

1. Query the `5` most recent human-confirmed transactions (`classification_source IN ('user', 'ai_confirmed')`, `deleted_at_ms IS NULL`, `is_split_parent = false`, `transfer_pair_id IS NULL`) for that canonical `merchant_key` within `[oldest - 180d, today + 180d]`.
2. If any single leaf `category_id` appears in **`>= 3` of those last `5`** rows, emit a **visible, editable** habit rule (`stage = 'classify'`, `origin = 'learned'`, predicate `merchant_key == <key>`)—either promoted transparently with an undo toast or queued as a 1-click approval card per user preference.
3. Because the learned habit becomes a first-class row in `rules`, users can inspect, edit, narrow (e.g., add an amount bound), or disable it anytime—zero hidden black-box caches.

---

## 4. Stage 2: Exponential-Decay Recency-Weighted Merchant Memory

For non-omnibus merchants without an explicit Stage 1 rule, Stage 2 queries the user's canonical `merchants` table (resolving alias chains via `merchants.merged_into_id` so `"TRADER JOE S #112"` and `"TRADER JOES 044"` share one memory record):

### 4.1 Log-Space Exponential Recency Decay

Instead of brittle "last-seen wins" or unweighted historical counts, each human-confirmed `(merchant, category)` association accumulates an exponential-decay weight with half-life `H = 365 days` (decay rate $r = \ln(2) / 365$), updated numerically stably in log-space across chronological ordinal day $t$:

$$s_{m,c} \leftarrow \max(s_{m,c},\; r \cdot t) + \ln\!\Bigl(1 + \exp\!\bigl(-|s_{m,c} - r \cdot t|\bigr)\Bigr)$$

When a user switches a merchant's category (e.g., a gym adds a cafe or a pharmacy shifts from Medical to Household), newer confirmed entries naturally outrank older ones without deleting historical records. Stage 2 auto-applies the winning leaf category (`classification_source = 'merchant_memory'`) when the top candidate's normalized decay share exceeds `0.70` (or matches an explicit `merchants.default_category_id`).

### 4.2 Reversed Substring Matching

When exact `merchant_key` lookup misses, Stage 2 performs **reversed substring matching**: testing whether the incoming normalized descriptor *contains* a stored canonical merchant stem (`length(stored_stem) >= 4` and word-boundary aligned):

```text
Correct (Reversed):   incoming_normalized_descriptor CONTAINS stored_merchant_stem
Broken  (Prior Art):  stored_merchant_stem CONTAINS incoming_normalized_descriptor   # Fails on verbose bank strings!
```

This explicitly prevents the inverted lookup defect where verbose strings such as `"SQ *BLUE BOTTLE 04/12 OAKLAND CA"` fail to match a stored `"blue bottle"` title ([comparative.md](../comparative.md)).

---

## 5. Stage 3: Curated US Merchant Stem Dictionary (`CacheStorePort`)

A read-only global catalog cached via `CacheStorePort` under canonical key `global:us_merchants` solves Day-1 cold start before a user has personal history, resolving **~45–65%** of a first-time upload at `0` AI calls (`classification_source = 'static_dict'`).

- **Coverage (~187+ national stems):** Maps curated US stems to canonical starter `(parent_category, leaf_category)` across Groceries, Coffee, Restaurants/Delivery, Gas/EV, Rideshare/Transit/Parking/Auto Insurance, Housing/Utilities/Home, Telecom/Streaming/Software/News, Health/Pharmacy/Fitness, Travel, and Retail/Entertainment.
- **Longest-Stem-First Ordering:** Entries are pre-sorted descending by stem length so `"costco gas"` resolves to Fuel before `"costco"` hits Omnibus Bypass, and `"uber eats"` resolves to Delivery before `"uber "` resolves to Rideshare.
- **Dynamic Word Boundaries:**
  - Stems of length `<= 5` enforce a leading word boundary (`(^|[^a-z0-9])`).
  - Trailing-space or `<= 4`-character stems (e.g., `"bp "`, `"76 "`, `"att "`, `"nyt "`, `"rei "`, `"amc "`) enforce a trailing word boundary (`($|[^a-z0-9])`) to prevent false matches inside unrelated words.
- **Dual-Surface Matching:** Evaluates against **both** lowercased `raw_description` (preserving punctuated stems like `apple.com/bill`, `pg&e`, `at&t`, `t-mobile`, `booking.com`) and canonical alphanumeric `merchant_key`.

---

## 6. Stage 4: Pure-Math Per-User Statistical Classifier

When Stages 0–3 miss (and Stage 5 did not bypass), a compact per-user statistical model executes pure sparse linear algebra directly inside the application runtime—zero heavy ML dependencies, `< 2 ms` inference, and `~50–300 KB` JSON weights stored in `BlobStorePort` (`users/{user_id}/models/classifier.json`) with read-through / fallback caching in `CacheStorePort` (`u:{user_id}:ml_model`).

### 6.1 Bounded, Explicitly Scaled Feature Representation (`MAX_FEATURES = 1536`)

Prior-art linear classifiers frequently degrade when raw unscaled continuous integers (such as `date.day` in `[1..31]`) are concatenated with sparse bag-of-words counts, allowing calendar day to overpower merchant text ([comparative.md](../comparative.md)). This pipeline enforces strict feature scaling and discretization across a bounded vocabulary (`MAX_FEATURES = 1536`):

| Feature Group | Construction | Group Weight | Vocabulary Priority |
| :--- | :--- | :---: | :---: |
| **Direction** | Binary indicators `sign:debit`, `sign:credit` | `1.5` | 1 (always retained) |
| **Account Kind** | One-hot `acct:checking`, `acct:credit_card`, `acct:savings`, `acct:cash` | `1.0` | 1 (always retained) |
| **Magnitude Bucket & Roundness** | Discretized `mag:log2:<k>` where $k = \text{round}(\log_2(1 + |\text{amount\_minor}| / 100))$ + binary `amt:round` (exact whole dollar `amount_minor % 100 == 0`) | `1.2` / `0.8` | 1 (always retained) |
| **Calendar Band** | Discretized 5-band day-of-month indicator (`dom:start` 1–5, `dom:early` 6–10, `dom:mid` 11–20, `dom:late` 21–25, `dom:end` 26–31) — **never raw unscaled `1..31`** | `0.7` | 1 (always retained) |
| **Canonical Merchant Words** | Word unigrams & bigrams over `merchant_key` (`df >= 2`) | `1.5` | 2 |
| **Supplemental Raw Words** | Alphanumeric words from scrubbed `raw_description` (`df >= 2`) | `0.75` | 3 |
| **Character N-Grams (`char_wb`)** | Word-boundary padded character 3–5 n-grams over `merchant_key` (`df >= 2`) | `1.0` | 4 (fills remaining slots up to `1536`) |

**Zero-Norm Guard:** For any document vector $\mathbf{x}$, lexical features apply sublinear TF and smooth IDF $\text{idf}_i = \ln\!\frac{N + 1}{\text{df}_i + 1} + 1$, followed by unit $L_2$ normalization $\mathbf{x}_{\text{lex}} \leftarrow \mathbf{x}_{\text{lex}} / \|\mathbf{x}_{\text{lex}}\|_2$ ONLY when $\|\mathbf{x}_{\text{lex}}\|_2 > 0$; if $\|\mathbf{x}_{\text{lex}}\|_2 == 0$, the lexical sub-vector stays all-zero (never dividing by `0`).

### 6.2 Tier 4A (`50–199` Human-Labeled Rows): TWCNB (Rennie et al., ICML 2003)

Transaction corpora are heavily class-skewed (hundreds of Grocery/Dining rows vs. 2–5 Insurance/Tax rows) with correlated multi-word tokens. **Transformed Weight-Normalized Complement Naive Bayes (TWCNB)** eliminates skewed-class concavity bias and phrase double-counting in $O(|C| \cdot |V|)$ training time.

Given training matrix $d_{ij} \ge 0$ (feature $i$ in training row $j$, class $y_j \in C$) and Dirichlet smoothing $\alpha_i = 1$, $\alpha = \sum_{i \in V} \alpha_i = |V|$:

1. **Log-TF Transform:** $d_{ij} \leftarrow \ln(d_{ij} + 1)$
2. **Smooth IDF Weighting:** $d_{ij} \leftarrow d_{ij} \cdot \left(\ln\frac{N + 1}{\text{df}_i + 1} + 1\right)$
3. **$L_2$ Length Normalization (Zero-Norm Guarded):** $d_{ij} \leftarrow \frac{d_{ij}}{\sqrt{\sum_k d_{kj}^2}}$ if $\sum_k d_{kj}^2 > 0$, else $0$
4. **Complement Parameter Estimate ($O(|C| \cdot |V|)$):** Compute $N_{\text{total}, i} = \sum_{j=1}^N d_{ij}$ and $N_{ci} = \sum_{j:\, y_j = c} d_{ij}$, then:
   $$N_{\tilde{c}i} = N_{\text{total}, i} - N_{ci}, \qquad \hat{\theta}_{\tilde{c}i} = \frac{N_{\tilde{c}i} + \alpha_i}{\sum_{k \in V} N_{\tilde{c}k} + \alpha}$$
5. **Mandatory Table 4 Step 6 Erratum Fix & Positive Affinity Weights:**
   > **Critical Erratum Guard (Rennie et al., ICML 2003):** Table 4 Step 6 of the published paper wrote $w_{ci} = w_{ci} / \sum_k w_{ck}$ *without* absolute-value bars around the negative denominator (contradicting Eq. 8), flipping all weights positive and causing $\arg\min_c$ to predict the **worst** class! Every implementation MUST use the canonical positive-affinity formulation below:

   $$u_{ci} = -\log \hat{\theta}_{\tilde{c}i} > 0, \qquad w_{ci} = \frac{u_{ci}}{\sum_{k \in V} u_{ck}} > 0$$

   *(Implementation stability note: multiplying all $w_{ci}$ by a positive constant $|V|$ — i.e., normalizing by the mean $\frac{1}{|V|}\sum_k u_{ck}$ — keeps weights $O(1)$ independent of vocabulary size without changing ranking; optionally subtracting the per-feature cross-class mean centers logits prior to softmax.)*
6. **Prediction & Validation-NLL `score_scale` Calibration:**
   Raw dot-product scores $s_c(t) = \sum_i t_i w_{ci}$ (plus optional mild prior term $0.25 \log \hat{p}(c)$) are non-generative; predict $\hat{y}(t) = \arg\max_c s_c(t)$ and convert to calibrated probabilities via temperature/scale parameter `score_scale` ($\tau \in \{2, 4, 6, 8, 12, 16, 24\}$) chosen by minimizing held-out validation negative log-likelihood (NLL):
   $$P(c \mid t) = \frac{\exp\!\bigl(\tau \cdot (s_c(t) - s_{\max})\bigr)}{\sum_{k \in C} \exp\!\bigl(\tau \cdot (s_k(t) - s_{\max})\bigr)}, \qquad \tau^* = \arg\min_{\tau} \left[ -\frac{1}{|D_{\text{val}}|} \sum_{(t, y) \in D_{\text{val}}} \log P_{\tau}(y \mid t) \right]$$

### 6.3 Mandatory TWCNB & ML Degeneracy Guards

1. **Single-Class Guard (`|C| >= 2`):** If fewer than `2` distinct active leaf categories exist in the eligible training set (where the complement set $\tilde{c}$ would be empty), Stage 4 MUST remain `inactive`—never blindly assigning a lone category to all future rows.
2. **Zero-Vector / OOV Abstention:** If a test transaction has zero active in-vocabulary lexical features ($\|\mathbf{t}_{\text{lex}}\|_2 == 0$) OR tied maximum scores ($s_{(1)} - s_{(2)} == 0$), immediately abstain (`confidence = 0.0`, route to `unclassified`)—never break ties arbitrarily into a random category.

### 6.4 Tier 4B (`>= 200` Human-Labeled Rows): Calibrated $L_2$-Regularized SGD Multinomial Logistic Regression

Once a user crosses `200` eligible human-labeled rows (across `>= 2` active leaf categories), retraining graduates automatically to an $L_2$-regularized Multinomial Logistic Regression classifier over the exact same bounded `MAX_FEATURES = 1536` feature space:

- **Training:** Deterministic seeded PRNG shuffle across `16–28` SGD epochs with decaying step size $\eta_e = \frac{1.6}{1 + 0.08 e}$ and per-epoch $L_2$ weight decay $\lambda$ (`1e-4`).
- **Validation & Temperature Calibration:** Stratified `80/20` holdout split computes out-of-sample accuracy and fits scalar temperature $T > 0$ minimizing validation NLL (`P(c | t) = softmax(logit(c) / T)`). Only if holdout validation passes quality floors does the trainer refit on `100%` of eligible rows and atomically publish `classifier.json`.
- **Portable Artifact Schema (`users/{user_id}/models/classifier.json`):** Stores `schema_version`, `model_type` (`none | twcnb | logreg`), `trained_row_count`, `score_scale_or_temp`, `classes[]`, `bias[]`, `idf{}`, and sparse `weights{feature -> float[]}` rounded to 4 decimal places.

### 6.5 Three-Band Confidence + Margin Gate

| Band | Condition | Action | `classification_source` | AI Calls |
| :--- | :--- | :--- | :--- | :---: |
| **Auto-Apply** | Non-OOV AND $P_{(1)} \ge 0.85$ AND $(P_{(1)} - P_{(2)}) \ge 0.20$ | Apply top leaf category locally; show `Local ML` Provenance Badge. | `local_ml` | `0` |
| **Medium (Review Hints)** | Non-OOV AND $0.60 \le P_{(1)} < 0.85$ (or margin `< 0.20`) | Leave `category_id = NULL`; route to Quick Review with top-2 one-click suggestion chips. | `unclassified` | `0` |
| **Low / OOV / Untrained** | $P_{(1)} < 0.60$, OOV abstention, or `< 50` labeled rows (`|C| < 2`) | Group into canonical `merchant_key` cluster for Pre-Flight AI Batching (or Quick Review in Zero-AI Mode). | `unclassified` | `0` locally |

### 6.6 Strict `skip_self_labels` Poison-Loop Guard & Retraining Lifecycle

To prevent automated predictions from reinforcing their own errors during retraining:

```text
Training Eligibility Invariant (per user_id):
  INCLUDE ROW iff:
    classification_source IN ('user', 'rule', 'merchant_memory', 'ai_confirmed')
    AND deleted_at IS NULL
    AND transfer_pair_id IS NULL
    AND is_split_parent = false
    AND category.is_active = true          # Filter archived target categories, NOT closed historical source bank accounts!
    AND merchant.is_omnibus_or_p2p = false

  STRICTLY EXCLUDED FROM TRAINING CORPUS:
    classification_source IN ('unclassified', 'static_dict', 'local_ml', 'ai_unverified', 'transfer_linker')
```

> **Closed Source-Account Preservation:** Unlike prior-art classifiers that discard historical transactions whenever an old credit card is closed ([comparative.md](../comparative.md)), training eligibility filters on active *target categories*, retaining valuable merchant history from closed source accounts.

```mermaid
stateDiagram-v2
    [*] --> untrained: < 50 eligible rows or |C| < 2
    untrained --> training: Crosses 50 eligible rows & |C| >= 2
    active --> training: >= 10 new human labels or crosses 200-row graduation
    training --> active: Holdout NLL/accuracy gate passes -> atomic swap in BlobStorePort/CacheStorePort
    training --> active: Validation fails -> keep prior active model + log metric
    training --> untrained: Validation fails with no prior model
```

---

## 7. Stage 5: Omnibus & P2P Bypass

Merchants whose bank descriptors cannot disambiguate the underlying expense category (`Amazon`, `Target`, `Walmart`, `Costco`, `Sam's Club`, `Zelle`, `Venmo`, `Cash App`, `Apple Cash`, `PayPal` P2P, `ATM`, plus any merchant toggled `is_omnibus_or_p2p = true` by the user) obey four strict rules:

1. **Stage 1 Rules Honored:** Explicit user-authored rules (such as a recurring exact-amount `Zelle` rent payment or a specific `Costco Gas` rule) still execute deterministically.
2. **Stages 2–4 & AI Bypassed:** Unmatched omnibus/P2P rows skip merchant memory, static dictionary fallback, statistical ML, and `BatchLlmPort` batching completely.
3. **Quick Review with One-Click Split:** Rows land directly in Quick Review (`classification_source = 'unclassified'`, `0` AI calls) with inline multi-category split entry for mixed baskets (e.g., Target groceries + household goods).
4. **Zero Habit / ML Pollution:** Confirming or splitting an omnibus/P2P transaction never triggers the 3-of-last-5 habit promoter and never enters the Stage 4 ML training corpus.

---

## 8. Lifecycle Resolution Expectations

| User Stage | Eligible Human-Labeled Rows | Active Non-AI Stack | Statistical Model | Expected Non-AI Resolution (`0` AI Calls) |
| :--- | :---: | :--- | :--- | :---: |
| **Cold Start** | `< 50` | Stage 0 + Stage 1 + Stage 2 + Stage 3 (`global:us_merchants`) + Stage 5 Bypass | Inactive (`\|C\| < 2` or `< 50` guard) | **45–65%** immediately |
| **Early Personalization** | `50–199` | Stages 0–3 + 3-of-5 Habit Promoter + Stage 5 Bypass | **TWCNB** (Erratum-fixed + NLL `score_scale`) | **82–92%** |
| **Steady State** | `>= 200` | Full 3-stage rules + Recency memory + Dict + Stage 5 Bypass | **Calibrated $L_2$ SGD Multinomial LogReg** | **94–98%** |
