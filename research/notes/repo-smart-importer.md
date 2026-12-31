# Repo Note: `smart_importer` (`beancount/smart_importer`)

- **Source:** `/Users/henneberger/finance/repos/smart_importer` (`pyproject.toml`, `smart_importer/{__init__,predictor,pipelines,entries,wrapper}.py`, `tests/{predictors,pipelines,entries}_test.py`)
- **Stack:** Python `>=3.10`, `beancount>=3`, `beangulp`, `scikit-learn>=1.0`, `numpy>=1.18.0`

---

## 1. Thesis & Core Paradigm
- **Local-only, on-the-fly supervised ML decorator for Beancount/Beangulp importers.** Rather than maintaining a persisted model artifact or calling external cloud APIs, `smart_importer` re-trains a lightweight scikit-learn text/feature pipeline from the user's historical ledger (`existing_entries`) at every import invocation and predicts missing transaction attributes (`payee` or balancing `postings`).
- **Two concrete predictors (`smart_importer/__init__.py`):**
  - `PredictPayees`: predicts `Transaction.payee` string (`attribute = "payee"`).
  - `PredictPostings`: predicts the full sorted account list of a transaction's postings (`" ".join(sorted(p.account for p in txn.postings))`) and appends missing empty-amount `Posting` legs via `update_postings`.

---

## 2. Architecture & Integration Model
- **Two composition modes:**
  1. **Beangulp Hook (`EntryPredictor.hook`):** Wraps a batch of `(filename, entries, account, importer)` tuples; iterates per imported file, filters `existing_entries` to that file's `account`, trains a fresh model, and mutates only `Transaction` entries while preserving non-transaction directives (`Balance`, `Note`, `Pad`, etc.) in original order via `merge_non_transaction_entries`.
  2. **Importer Decorator (`EntryPredictor.wrap` → `ImporterWrapper`):** Subclasses `beangulp.importer.Importer`, delegating `identify`, `account`, `date`, `filename`, `deduplicate`, `sort` unchanged, and intercepting `extract(filepath, existing)` to run `self.predictor.hook(...)`.
- **Thread safety:** `EntryPredictor.hook` guards shared mutable state (`self.training_data`, `self.open_accounts`, `self.pipeline`, `self.is_fitted`) with a single `threading.Lock()`.
- **No model persistence:** Rebuilds and fits from scratch per `(import run × file)`—zero stale model drift, automatically incorporating user corrections on the next import, at the cost of linear retrain time on large ledgers.

---

## 3. Data Model, Training Data Filtering & Target Encoding
- **Open-account lifecycle tracking (`load_open_accounts`):** Sorts all `existing_entries` chronologically (`beancount.core.data.sorted`), adds `Open` entries to `account_map`, and pops `Close` entries. Closed accounts are excluded from training targets.
- **Training filter (`training_data_filter(txn, account)`):** A historical transaction is included iff:
  1. `len(txn.postings) >= 2` (excludes incomplete/single-leg transactions).
  2. **Every** posting's account is currently open (`pos.account in self.open_accounts`).
  3. **No** posting's account is in `self.denylist_accounts`.
  4. At least one posting's account matches the import account prefix (`not account or pos.account.startswith(account)`).
- **Target encoding:**
  - `PredictPayees.targets`: `[getattr(entry, "payee") or "" for entry in training_data]`.
  - `PredictPostings.targets`: `[" ".join(sorted(p.account for p in txn.postings)) for txn in training_data]` — treats the entire multi-posting account tuple as a single flat multiclass string label!

---

## 4. Exact ML Pipeline, Feature Extraction & Formulas

Defined in `EntryPredictor.define_pipeline()` (`predictor.py`) and `pipelines.py`:

```text
Transaction[]
  └─ FeatureUnion(transformer_weights = {"narration": 0.8, "payee": 0.5, "date.day": 0.1})
       ├─ "narration" → AttrGetter("narration", default="") → StringVectorizer(CountVectorizer, ngram_range=(1,3))
       ├─ "payee"     → AttrGetter("payee",     default="") → StringVectorizer(CountVectorizer, ngram_range=(1,3))
       └─ "date.day"  → NumericTxnAttribute("date.day")     → 2D column vector [[day_of_month], ...]
  └─ SVC(kernel="linear")   # scikit-learn default C=1.0, OVO multiclass, NO probability calibration
```

- **IMPORTANT FACT (contrary to folk memory):** `smart_importer` uses **`CountVectorizer(ngram_range=(1, 3))`** (raw term counts of word 1-, 2-, and 3-grams)—**NOT `TfidfVectorizer`**! And its classifier is **`SVC(kernel="linear")`** (default `C=1.0`, one-vs-one decision function, no `class_weight`, no `probability=True`).
- **Default feature weights (`__init__.py`):** `{"narration": 0.8, "payee": 0.5, "date.day": 0.1}`. Extensible via subclassing `weights` to support arbitrary attributes or metadata keys prefixed with `meta.<key>` (`txn_attr_getter`).
- **Tokenization (`StringVectorizer`):**
  - Default `token_pattern = r"(?u)\b\w\w+\b"` (Unicode word chars, minimum length 2; drops single-char tokens).
  - Supports custom `string_tokenizer: Callable[[str], list[str]]` (e.g., `jieba.cut` for CJK languages where whitespace tokenization fails).
  - Wraps `fit_transform` and `transform` in `try ... except ValueError: return numpy.zeros(shape=(len(raw_documents), 0))` to survive empty-vocabulary attributes (e.g., when all payees are empty `""` or only stop/punctuation tokens).
- **Degenerate target counts (`train_pipeline` / `process_transactions`):**
  - `0` unique targets: logs warning, `is_fitted = False`, returns transactions unchanged.
  - `1` unique target: sets `is_fitted = True` **without calling `SVC.fit`** (since `SVC` throws on 1-class training), and blindly applies `self.targets[0]` to every imported transaction.
  - `>= 2` unique targets: fits `FeatureUnion → SVC(kernel="linear")`.

---

## 5. Posting Application & Mutation Mechanics (`entries.py`)
- **`update_postings(transaction, accounts)`:**
  - **Strict guard:** If `len(transaction.postings) != 1`, returns `transaction` **completely unchanged** (will NOT overwrite placeholder legs like `Expenses:TODO` or already-balanced imports).
  - Creates empty-unit `Posting(account, None, None, None, None, None)` for every account in `accounts.split(" ")`.
  - If the original single posting's account appears in `accounts`, replaces its **first occurrence** with the original posting (preserving amount/cost/meta); otherwise appends the original posting at the end.
  - Because `PredictPostings.targets` joins accounts with `" "` (space), Beancount account names (which forbid spaces) split cleanly, and duplicate accounts in multi-leg transactions are preserved (`entries_test.py`).
- **`set_entry_attribute(entry, attribute, value, overwrite=False)`:**
  - Only writes if `value` is truthy (`""` predicted payee is ignored) AND (`not getattr(entry, attribute)` OR `overwrite=True`).
- **Numpy scalar serialization bug fix (`predictor.py:288` & `predictors_test.py:239`):**
  - `self.pipeline.predict(transactions).tolist()` explicitly converts `numpy.str_` scalars into plain Python `str` because strict JSON encoders (e.g., Fava) reject `numpy.str_` even though `isinstance(np.str_("x"), str)` is `True`.

---

## 6. Real-World Quirks, Limitations & Failure Modes

| Pitfall / Failure Mode | Root Cause in Code | Impact / Lesson for Spec |
| :--- | :--- | :--- |
| **Zero confidence score / forced prediction** | `SVC(kernel="linear")` has no probability calibration or reject threshold; every OOV / brand-new merchant is forced into the nearest class (in `predictors_test.py`, `"Axe Throwing with Joe"`—whose training row was denylisted—is silently misclassified as `Expenses:Food:Groceries`!). | **Must** expose calibrated confidence + margin and route low-confidence / OOV descriptors to `unclassified` or human/LLM triage instead of silent mislabeling. |
| **Unscaled numeric feature (`date.day` ∈ [1..31]) vs. count features** | `NumericTxnAttribute("date.day")` feeds raw integers `1..31` (multiplied by `0.1` → `0.1..3.1`) alongside raw word counts (`0/1` × `0.8`). Without standardization, day-of-month can overpower sparse narration tokens! (In `predictors_test.py`, `"Uncle Boons"` with empty narration on day 12 is predicted `Groceries` instead of `Restaurant`.) | Never mix raw unscaled continuous integers with sparse bag-of-words counts inside linear dot-product models; discretize/bucket or normalize all features to comparable scales. |
| **Amount completely ignored** | Default `weights` omits transaction amount and direction (inflow vs. outflow). A refund or paycheck from a familiar merchant gets the same expense category unless amount/direction is a feature. | Include signed direction (`debit`/`credit`) and log-amount bucket as explicit features. |
| **Closed-account cascade deletes training history** | `training_data_filter` drops any historical transaction touching *any* closed account. Closing an old credit card or deprecating a single sub-account erases all merchant training signal from those rows. | Separate account-lifecycle closure from merchant/category training eligibility (filter *target* archived categories, not historical *source* bank accounts). |
| **No merchant normalization / noise stripping** | Raw `narration` goes directly into `CountVectorizer` with `(1,3)` word n-grams; store numbers (`#0482`), card prefixes (`POS DEBIT`, `SQ *`), and city/state noise fragment vocabulary. | Normalize descriptors into canonical `merchant_key` stems + separate character/word n-grams before ML. |
| **Space-delimited multi-posting target explosion** | `PredictPostings` encodes sorted account tuples as atomic classes; cannot handle arbitrary split amounts (leaves all predicted legs `None`) and fragments training samples across split combinations. | Separate single-category classification from explicit split templates / split-child ledger rows. |
| **1-class blind override** | When `len(set(targets)) == 1`, applies that lone target to 100% of imported transactions regardless of similarity. | Enforce minimum class count ($\ge 2$) and minimum labeled-sample count before enabling local ML. |
| **No transfer / omnibus-merchant guard** | Treats Amazon/Target/Zelle/Venmo identically to single-purpose merchants, confidently guessing whichever category appeared most often historically. | Maintain explicit omnibus/P2P guardrails that suppress blind merchant-memory and auto-apply ML. |
| **Quadratic/slow retraining on huge ledgers** | Re-fits `SVC` (libsvm, $O(n^2)$–$O(n^3)$ in worst case) on every single file import with no incremental state. | Use linear-time models (e.g., TWCNB / linear hashing) with cached per-user weights rebuilt asynchronously or incrementally. |

---

## 7. Key Code Citations
- `smart_importer/__init__.py` — `PredictPayees`, `PredictPostings`, default feature `weights` (`narration: 0.8`, `payee: 0.5`, `date.day: 0.1`), space-joined sorted posting target encoding.
- `smart_importer/predictor.py` — `EntryPredictor.hook`, `load_open_accounts`, `training_data_filter`, `define_pipeline` (`FeatureUnion` + `SVC(kernel="linear")`), `train_pipeline` (0/1/N target branches), `process_transactions` (`.tolist()` numpy scalar fix).
- `smart_importer/pipelines.py` — `txn_attr_getter` (`meta.*` support), `NumericTxnAttribute`, `AttrGetter`, `StringVectorizer` (`CountVectorizer(ngram_range=(1, 3))` + empty-vocab `ValueError` fallback), `get_pipeline`.
- `smart_importer/entries.py` — `update_postings` (strict `len == 1` guard), `set_entry_attribute` (`overwrite` semantics), `merge_non_transaction_entries`.
- `smart_importer/wrapper.py` — `ImporterWrapper` delegating `beangulp.importer.Importer` methods around `extract`.
- `tests/predictors_test.py` — Demonstrates OOV misclassification (`"Axe Throwing with Joe"` → `Groceries`), closed-account filtering (`Expenses:Auto:Diesel`), denylist filtering, and `type(payee) is str` regression test.
