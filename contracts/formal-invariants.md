---
id: contracts.formal-invariants
domain: contracts
depends_on: [contracts.domain-model, contracts.ports-and-events]
produces: [inductive-state-predicates, conservation-theorems, termination-theorems, lean4-proof-spec]
---

# Formal System Invariants & Proof Obligations

Formalizes the whole-system transition system $(\Sigma, \Sigma_0, \to)$, 10 inductive safety invariants (`I1`–`I10`) mapped 1:1 to global guarantees `G1`–`G10` in [README.md](../README.md), and 5 liveness, boundedness, convergence, and idempotency theorems (`T1`–`T5`). Sections 1–3 are expressed strictly in typed set theory and first-order logic, independent of any programming language or proof assistant; Section 4 provides the isolated Lean 4 formal-verification interface blueprint. Entities and units follow [domain-model.md](domain-model.md); port boundaries follow [ports-and-events.md](ports-and-events.md).

---

## 1. Whole-System State Space & Transition Alphabet

### 1.1 State Tuple $\Sigma$

Let $\mathcal{U}$ be the finite set of users (`user_id`), $\mathcal{A}$ accounts, $\mathcal{X}$ transactions, $\mathcal{C}$ categories, $\mathcal{I}$ import batches, and $\mathbb{Z}, \mathbb{N}$ standard integers. The global system state is the 10-tuple:

$$\Sigma = \langle U, A, L, I, M, R, B, F, K, J \rangle$$

| Component | Formal Structure | Key State Variables |
| :--- | :--- | :--- |
| $U$ (Identity & Sessions) | $\text{Users} \times \text{Identities} \times \text{Sessions}$ | `user_id`, `session_version` $\in \mathbb{N}^+$; `token_hash`, `revoked_at_ms`, `expires_at_ms`; `auth_identities(provider_id, external_subject)` |
| $A$ (Accounts & Sync) | $\mathcal{A} \to \text{AccountRecord}$ & $\text{SyncConn}$ | `user_id`, `kind`, `is_on_budget`, `currency_scale`, `opening_balance_minor`, `opening_balance_date`; `access_url_encrypted`, `provider_host`, `raw_bank_passwords = ∅` |
| $L$ (Core Ledger) | $\text{Tx} \times \text{Splits} \times \text{RejPairs} \times \text{Cats} \times \text{Merchants}$ | `amount_minor` $\in \mathbb{Z}\setminus\{0\}$, `raw_description`, `source_fitid`, `import_hash`, `category_id`, `transfer_pair_id`, `is_split_parent`, `user_locked`, `reconciled`, `classification_source`, `deleted_at_ms`; `is_omnibus_or_p2p`; `parent_id` (depth $\le 2$) |
| $I$ (Import Batches) | $\mathcal{I} \to \text{BatchState}$ | `user_id`, `account_id`, `status` $\in \{\text{staged}, \text{committed}, \text{rolled\_back}, \text{failed}\}$, `checksum_status` $\in \{\text{verified}, \text{mismatch}, \text{n\_a}\}$, `opening_minor`, `ending_minor`, `preflight_hash`, `raw_blob_key`, `staged_payload_key` |
| $M$ (Statistical ML) | $\mathcal{U} \to \text{ModelState}$ | `model_type` $\in \{\text{none}, \text{twcnb}, \text{logreg}\}$, `vocab` ($|V| \le 1536$), `weights`, `training_rows`, `score_scale`, `epochs_run` |
| $R$ (Deterministic Rules) | $\mathcal{U} \to \text{List}\langle\text{Rule}\rangle$ | `stage` $\in \{\text{pre}, \text{classify}, \text{post}\}$, `priority`, `regex_safe` $\in \mathbb{B}$, `stop_processing`, `origin` |
| $B$ (Monthly Budgets) | $(\mathcal{U} \times \text{IsoMonth} \times \mathcal{C}) \rightharpoonup \text{BudgetRow}$ | `target_minor` $\in \mathbb{N}$, `rollover_mode` $\in \{\text{reset}, \text{surplus\_only}, \text{full\_carry}\}$, `carry_in_minor`, `carry_out_minor`; `move_logs` |
| $F$ (Paychecks, Bills, Goals) | $\text{PaySchedules} \times \text{Bills} \times \text{Goals}$ | `anchor_day` $\in \{1..31\}$, `expected_minor`, `is_cc_autopay_transfer`, `next_due_date`; `target_minor`, `reserved_minor`, `used_minor` |
| $K$ (AI Governance & Runs) | $\text{AiSettings} \times \text{AiRuns} \times \text{AiClusters}$ | `zero_ai_mode`, `monthly_call_cap`, `max_clusters_per_call` $\in [50, 150]$, `status` $\in \{\text{dry\_run}, \text{running}, \text{succeeded}, \text{partial}, \text{failed}, \text{cap\_blocked}, \text{zero\_ai\_blocked}\}$, `calls_made`, `egress_payloads`, `redacted_audit_key` |
| $J$ (Blobs, Cache & Jobs) | $\text{BlobMap} \times \text{CacheMap} \times \text{Jobs}$ | Tenant-prefixed blob keys `users/{u}/...`, canonical cache keys, job lifecycle states |

### 1.2 Transition Relation $\Sigma \xrightarrow{\tau} \Sigma'$

The transition alphabet $\mathcal{T}$ partitions into 9 disjoint classes:

- $\mathcal{T}_{\text{Auth}}$: `RegisterUser`, `OidcLogin`, `PasswordLogin`, `RevokeSession`, `BumpSessionVersion`, `ConnectReadOnlySync`.
- $\mathcal{T}_{\text{Import}}$: `UploadAndStage`, `MapCustomColumns`, `RunPreflight`, `CommitBatch`, `RollbackBatch`, `ExpireStagedBatch`.
- $\mathcal{T}_{\text{Sync}}$: `RunReadOnlySync` (always `0` AI calls; invokes same dedup + Non-AI cascade + balance calibration).
- $\mathcal{T}_{\text{Ledger}}$: `EditTransaction`, `ReplaceSplits`, `SoftDeleteTx`, `PairTransfer`, `UnpairTransfer`, `ResolveTriage`.
- $\mathcal{T}_{\text{Rules}}$: `CreateRule`, `EvaluateRules`, `PromoteHabitRule`, `PromoteAiRule`.
- $\mathcal{T}_{\text{ML}}$: `RetrainLocalModel`, `ScoreLocalModel`.
- $\mathcal{T}_{\text{AI}}$: `ApproveAndRunAiBatch`, `BisectRetryAiChunk`, `RecordAiOutcome`, `ResolveAiCluster`, `UpdateAiSettings`.
- $\mathcal{T}_{\text{Budget}}$: `UpsertLeafBudget`, `MoveBudgetAllocation`, `CloseMonthRollover`, `AdvanceRecurringBill`, `UpdateGoalEarmark`.
- $\mathcal{T}_{\text{Ops}}$: `CleanupExpiredKeys`, `ExportUserData`, `EraseUserAccount`.

### 1.3 Traceability to Global Guarantees (`README.md`)

| Global Guarantee | Formal Invariant | Supporting Theorems |
| :--- | :---: | :--- |
| **G1** Strict Tenant & Credential Isolation | `I1` | `T5` |
| **G2** Integer Minor-Unit & Split-Sum Conservation | `I2` | — |
| **G3** Symmetric Transfer Involution & Exclusion | `I3` | — |
| **G4** Soft-Delete Dedup Monotonicity & Lock Shield | `I4` | `T5` |
| **G5** Checksum Gate & Atomic Batch Commit/Rollback | `I5` | `T1`, `T5` |
| **G6** Ground-Truth ML Isolation & Omnibus/P2P Bypass | `I6` | `T3` |
| **G7** Pre-Flight AI Gate, Cap Safety & Pre-Egress Redaction | `I7` | `T4` |
| **G8** Derived `Free-to-Use` & Savings Reality Guard | `I8` | — |
| **G9** Leaf-Only Rollover & Drift-Free `anchor_day` Clamping | `I9` | — |
| **G10** Bounded Lifecycles & Canonical Key Consistency | `I10` | `T1`, `T2`, `T3`, `T4`, `T5` |

---

## 2. Ten Inductive Safety Invariants (`I1`–`I10`)

Every invariant $I_k(\Sigma)$ holds at initial state (`Init`: $I_k(\Sigma_0)$) and is preserved across every transition (`Step`: $\forall \Sigma, \Sigma', \tau.\; I_k(\Sigma) \land (\Sigma \xrightarrow{\tau} \Sigma') \implies I_k(\Sigma')$). Unlisted transitions satisfy the frame condition.

### `I1` — Strict Tenant Isolation, Session Revocation & Credential Safety (`G1`)

**Predicate:** Let $\text{AuthValid}(s, \text{now}) \triangleq (s.\text{revoked\_at\_ms} = \bot) \land (\text{now} < s.\text{expires\_at\_ms}) \land (s.\text{session\_version} = U(s.\text{user\_id}).\text{session\_version})$.
$$I_1(\Sigma) \triangleq \Big(\forall r \in \text{AllTenantRows}(\Sigma),\, \forall \text{fk} \in \text{TenantRefs}(r): r.\text{user\_id} = \text{fk}.\text{user\_id}\Big)$$
$$\land\; \Big(\forall k \in \text{dom}(J.\text{blobs}): \exists u \in \mathcal{U}: \text{prefix}(\text{"users/"}\Vert u \Vert\text{"/"}, k)\Big)$$
$$\land\; \Big(\forall s \in U.\text{sessions}: s.\text{revoked\_at\_ms} \neq \bot \implies s'.\text{revoked\_at\_ms} = s.\text{revoked\_at\_ms}\Big)$$
$$\land\; \Big(\forall c \in A.\text{sync\_conns}: \text{IsAeadCiphertext}(c.\text{access\_url\_encrypted}) \land \text{IsAllowlistedHttpsHost}(c.\text{provider\_host}) \land A.\text{raw\_bank\_passwords} = \emptyset\Big)$$

- **Base Case (`Init`):** Empty tables, empty blobs, empty sessions, `raw_bank_passwords = ∅`.
- **Inductive Step (`Step`):** Every authenticated transition extracts `u := session.user_id` strictly after checking $\text{AuthValid}(s, \text{now})$ against the authoritative relational store and injects `user_id = u` on every read/write/blob prefix. `RevokeSession` only sets `revoked_at_ms` from `⊥` to `now` (never clears); `BumpSessionVersion` strictly increments `users.session_version` so prior versions fail $\text{AuthValid}$. `ConnectReadOnlySync` checks encryption key readiness and SSRF allowlist *before* claiming/persisting, and no schema field accepts raw bank login credentials.

---

### `I2` — Integer Minor-Unit Conservation & Exact Split-Sum Equality (`G2`)

**Predicate:** Let $M_{\max} = 2^{51} - 1$.
$$I_2(\Sigma) \triangleq \Big(\forall x \in L.\text{tx}: x.\text{amount\_minor} \in \mathbb{Z}\setminus\{0\} \land |x.\text{amount\_minor}| \le M_{\max}\Big)$$
$$\land\; \Big(\forall x \in L.\text{tx}: x.\text{is\_split\_parent} = \text{true} \implies x.\text{category\_id} = \bot \land x.\text{transfer\_pair\_id} = \bot \land |\text{Splits}(x)| \ge 2 \land \sum_{sp \in \text{Splits}(x)} sp.\text{amount\_minor} = x.\text{amount\_minor}\Big)$$
$$\land\; \Big(\forall x \in L.\text{tx}: x.\text{category\_id} \neq \bot \implies \text{IsLeaf}(L.\text{cats}, x.\text{category\_id})\Big)$$

- **Base Case (`Init`):** $L.\text{tx} = \emptyset$, $L.\text{splits} = \emptyset$.
- **Inductive Step (`Step`):** `CommitBatch`, `RunReadOnlySync`, and `EditTransaction` validate non-zero integer `amount_minor` within $[-M_{\max}, M_{\max}]$ and leaf-only `category_id`. `ReplaceSplits(x, S)` atomically requires $|S| \ge 2$, $\forall s \in S.\; s.\text{amount\_minor} \neq 0 \land \text{IsLeaf}(s.\text{category\_id})$, $\sum_{s \in S} s.\text{amount\_minor} = x.\text{amount\_minor}$, and sets `x.is_split_parent := true`, `x.category_id := ⊥`, `x.transfer_pair_id := ⊥` inside one ACID transaction (or rejects with `422 INVALID_SPLIT_SUM`).

---

### `I3` — Symmetric Transfer Involution, Zero-Sum Conservation & Rejection Suppression (`G3`)

**Predicate:**
$$I_3(\Sigma) \triangleq \forall a \in L.\text{tx}: a.\text{transfer\_pair\_id} = b \implies \Big(b \in L.\text{tx} \land b.\text{transfer\_pair\_id} = a.\text{id} \land a.\text{user\_id} = b.\text{user\_id} \land a.\text{account\_id} \neq b.\text{account\_id}$$
$$\land\; a.\text{amount\_minor} + b.\text{amount\_minor} = 0 \land a.\text{category\_id} = \bot \land b.\text{category\_id} = \bot \land \neg a.\text{is\_split\_parent} \land \neg b.\text{is\_split\_parent}$$
$$\land\; (a.\text{user\_id}, \min(a.\text{id}, b.\text{id}), \max(a.\text{id}, b.\text{id})) \notin L.\text{rejected\_pairs}\Big)$$

- **Base Case (`Init`):** $L.\text{tx} = \emptyset$, $L.\text{rejected\_pairs} = \emptyset$.
- **Inductive Step (`Step`):**
  - `PairTransfer(a, b)` locks `min(a.id, b.id)` then `max(a.id, b.id)`, enforces all preconditions (including non-split, distinct accounts, opposite exact cents, and absence from `rejected_transfer_pairs` unless explicit user manual pair removes the rejection), and writes both pointers and `category_id := ⊥` atomically.
  - `UnpairTransfer(a, b, suppress)` clears both `transfer_pair_id` pointers atomically and, if `suppress = true`, inserts `(u, min(a.id, b.id), max(a.id, b.id))` into `L.rejected_pairs`.
  - `RollbackBatch` unlinks any surviving counterparty leg in the same atomic transaction before deleting batch rows, preserving symmetry.

---

### `I4` — Soft-Delete Dedup Monotonicity, Immutable `raw_description` & Lock Shield (`G4`)

**Predicate:** Let $\text{Tombstones}(u, a) = \{x \in L.\text{tx} \mid x.\text{user\_id} = u \land x.\text{account\_id} = a \land x.\text{deleted\_at\_ms} \neq \bot\}$.
$$I_4(\Sigma, \tau, \Sigma') \triangleq \Big(\forall x \in L.\text{tx} \cap L'.\text{tx}: x'.\text{raw\_description} = x.\text{raw\_description}\Big)$$
$$\land\; \Big(\forall \tau \in \mathcal{T}_{\text{Auto}}:\; \forall x \in L.\text{tx}: (x.\text{user\_locked} \lor x.\text{reconciled}) \implies \text{UserEditableFields}(x') = \text{UserEditableFields}(x)\Big)$$
$$\land\; \Big(\forall \tau \in \{\text{CommitBatch}, \text{RunReadOnlySync}\},\, \forall x_{\text{new}} \in L'.\text{tx} \setminus L.\text{tx}:$$
$$\neg\exists t \in \text{Tombstones}(x_{\text{new}}.\text{user\_id}, x_{\text{new}}.\text{account\_id}): (x_{\text{new}}.\text{source\_fitid} \neq \bot \land x_{\text{new}}.\text{source\_fitid} = t.\text{source\_fitid}) \lor (x_{\text{new}}.\text{import\_hash} \neq \bot \land x_{\text{new}}.\text{import\_hash} = t.\text{import\_hash})\Big)$$
where $\mathcal{T}_{\text{Auto}} = \{\text{EvaluateRules}, \text{ScoreLocalModel}, \text{ApproveAndRunAiBatch}, \text{CommitBatch}, \text{RunReadOnlySync}\}$.

- **Base Case (`Init`):** $L.\text{tx} = \emptyset$.
- **Inductive Step (`Step`):** No transition in $\mathcal{T}$ modifies `raw_description` after row creation. `SoftDeleteTx` sets `deleted_at_ms := now` without clearing `source_fitid`, `import_hash`, `category_id`, or `tags_json`. Pass A and Pass B of dedup query all rows for `(user_id, account_id)` **without** filtering `deleted_at_ms IS NULL`, blocking re-insertion of any tombstoned `source_fitid` or `import_hash`. Every transition in $\mathcal{T}_{\text{Auto}}$ skips any row where `user_locked = true` or `reconciled = true`.

---

### `I5` — Statement Checksum Gate & Zero-Mutation Failure Safety (`G5`)

**Predicate:**
$$I_5(\Sigma) \triangleq \forall b \in I:$$
$$\Big(b.\text{checksum\_status} = \text{mismatch} \implies b.\text{status} = \text{failed} \land \{x \in L.\text{tx} \mid x.\text{import\_batch\_id} = b.\text{id}\} = \emptyset\Big)$$
$$\land\; \Big(b.\text{status} = \text{committed} \land b.\text{opening\_minor} \neq \bot \land b.\text{ending\_minor} \neq \bot \implies b.\text{checksum\_status} = \text{verified} \land b.\text{opening\_minor} + \sum_{r \in \text{RawRows}(b)} r.\text{amount\_minor} = b.\text{ending\_minor}\Big)$$
$$\land\; \Big(b.\text{status} = \text{rolled\_back} \implies \{x \in L.\text{tx} \mid x.\text{import\_batch\_id} = b.\text{id}\} = \emptyset\Big)$$

- **Base Case (`Init`):** $I = \emptyset$.
- **Inductive Step (`Step`):** `UploadAndStage` computes server-side integer-minor-unit checksums before writing any staged payload; if discrepancy $\neq 0$, it inserts `b` with `checksum_status = mismatch, status = failed` and zero rows in $L.\text{tx}$. `CommitBatch` requires `b.status = staged ∧ b.checksum_status ∈ {verified, n_a}`. `RollbackBatch` atomically unlinks transfer pairs and deletes all `transactions` with `import_batch_id = b.id` (clearing their dedup fingerprints so a corrected statement re-imports cleanly) and transitions `b.status := rolled_back`.

---

### `I6` — Ground-Truth ML Training Isolation (`skip_self_labels`) & Omnibus/P2P Bypass (`G6`)

**Predicate:** Let $\mathcal{S}_{\text{GT}} = \{\text{user}, \text{rule}, \text{merchant\_memory}, \text{ai\_confirmed}\}$ and $\mathcal{S}_{\text{Auto}} = \{\text{static\_dict}, \text{local\_ml}, \text{ai\_unverified}\}$.
$$I_6(\Sigma) \triangleq \Big(\forall u \in \mathcal{U},\, \forall x \in M(u).\text{training\_rows}:$$
$$x.\text{classification\_source} \in \mathcal{S}_{\text{GT}} \land x.\text{transfer\_pair\_id} = \bot \land \neg x.\text{is\_split\_parent} \land x.\text{deleted\_at\_ms} = \bot \land \neg\text{IsOmnibus}(u, x.\text{merchant\_key})\Big)$$
$$\land\; \Big(\forall x \in L.\text{tx}: \text{IsOmnibus}(x.\text{user\_id}, x.\text{merchant\_key}) \implies x.\text{classification\_source} \notin \mathcal{S}_{\text{Auto}}\Big)$$
$$\land\; \Big(\forall c \in K.\text{clusters}: \neg\text{IsOmnibus}(c.\text{user\_id}, c.\text{merchant\_key})\Big)$$

- **Base Case (`Init`):** $M(u).\text{training\_rows} = \emptyset$, $L.\text{tx} = \emptyset$, $K.\text{clusters} = \emptyset$.
- **Inductive Step (`Step`):** `RetrainLocalModel` selects training samples strictly by the $\mathcal{S}_{\text{GT}}$ + non-transfer + non-split + active + non-omnibus filter. The classification cascade short-circuits any row with `is_omnibus_or_p2p = true` straight to Quick Review *before* dictionary lookup, local ML scoring, or AI cluster aggregation, so no omnibus/P2P row can ever receive a label in $\mathcal{S}_{\text{Auto}}$ or enter `K.clusters`.

---

### `I7` — Pre-Flight AI Gate, Monthly Cap Conservation & Pre-Egress PII Redaction (`G7`)

**Predicate:** Let $\text{MtdCalls}(u, m) = \sum_{r \in K.\text{runs}(u, m)} r.\text{calls\_made}$.
$$I_7(\Sigma) \triangleq \Big(\forall r \in K.\text{runs}: r.\text{calls\_made} > 0 \implies \neg K.\text{settings}(r.\text{user\_id}).\text{zero\_ai\_mode}_{\text{at}(r)} \land \text{PreflightApproved}(r)\Big)$$
$$\land\; \Big(\forall u \in \mathcal{U},\, \forall m \in \text{IsoMonth}: K.\text{settings}(u).\text{monthly\_call\_cap} = C \neq \bot \implies \text{MtdCalls}(u, m) \le C\Big)$$
$$\land\; \Big(\forall p \in K.\text{egress\_payloads}: \text{KeysOf}(p.\text{clusters}) \subseteq \text{Allowed7Fields} \land \neg\text{ContainsForbiddenPii}(p)\Big)$$
where $\text{Allowed7Fields} = \{\text{cluster\_id}, \text{merchant\_key}, \text{samples}, \text{tx\_count}, \text{direction}, \text{median\_amount\_minor}, \text{account\_kinds}\}$ and $\text{ContainsForbiddenPii}$ tests absence of `user_id`, email, raw account/card PANs, phone numbers, street addresses, transaction dates, and running balances.

- **Base Case (`Init`):** $K.\text{runs} = \emptyset$, $K.\text{egress\_payloads} = \emptyset$, $\text{MtdCalls} = 0 \le C$.
- **Inductive Step (`Step`):** `ApproveAndRunAiBatch` runs an atomic pre-dispatch gate verifying: (1) `zero_ai_mode = false` (else inserts `zero_ai_blocked` with `calls_made = 0` and rejects `403`); (2) `preflight_hash` matches server-recomputed hash of the scrubbed cluster payload (else `409`); (3) if `monthly_call_cap = C`, `MtdCalls(u, m) + planned_calls <= C` (else inserts `cap_blocked` with `calls_made = 0` and rejects `409`); and (4) payload is serialized solely from the deterministic PII-scrubbed 7-field projection. Every actual outbound HTTP call increments `calls_made` inside `ai_call_runs` and stops immediately if cap headroom reaches `0` (so retries/bisections can NEVER breach `C`).

---

### `I8` — Derived `Free-to-Use` Non-Double-Counting & Savings Reality Conservation (`G8`)

**Predicate:** For any user $u$ on civil date $d$ with next payday $p_1$:
$$\text{Bal}(a) \triangleq a.\text{opening\_balance\_minor} + \sum_{\substack{x \in L.\text{tx}(u, a)\\ x.\text{deleted\_at\_ms} = \bot \\ x.\text{posted\_date} \ge a.\text{opening\_balance\_date}}} x.\text{amount\_minor}$$
$$I_8(\Sigma) \triangleq \forall u \in \mathcal{U}: \text{FreeToUse}(u, d) = \sum_{\substack{a \in \text{OnBudget}(u)\\ a.\text{kind} \in \{\text{checking,savings,cash}\}}} \text{Bal}(a) \;-\; \sum_{\substack{c \in \text{OnBudget}(u)\\ c.\text{kind} = \text{credit\_card}}} \left|\min(0, \text{Bal}(c))\right| \;-\; \sum_{\substack{b \in \text{ActiveUnpaidBills}(u, [d, p_1))\\ \neg b.\text{is\_cc\_autopay\_transfer}}} b.\text{expected\_minor} \;-\; \sum_{g \in \text{ActiveGoals}(u)} g.\text{reserved\_minor}$$
and for every backing account $a$, $\text{EarmarkDeficit}(a) = \max(0, \sum_{g \in \text{ActiveGoals}(u, a)} g.\text{reserved\_minor} - \text{Bal}(a))$ is computed identically on read, with $g.\text{reserved\_minor} \ge 0 \land g.\text{used\_minor} \ge 0$.

- **Base Case (`Init`):** All sums equal `0`; `FreeToUse = 0`, `EarmarkDeficit = 0`.
- **Inductive Step (`Step`):** `FreeToUse` and `Bal(a)` are pure read-side functions over $(A, L, F)$—never drifted persisted counters. Any on-budget credit card charge decreases $\text{Bal}(c)$ (increasing $|\min(0, \text{Bal}(c))|$ by exact charge cents), while any linked transfer paying that card adds $+k$ to $\text{Bal}(c)$ and $-k$ to $\text{Bal}(\text{checking})$, leaving $\text{Liquid\_Cash} - \text{Unpaid\_CC\_Balances}$ invariant (zero double-counting because `is_cc_autopay_transfer = true` bills are excluded from `Upcoming_Cash_Bills`). Editing `budgets` leaves $A, L, F$ unchanged, preserving `FreeToUse` (`Cash on Hand Next to the Plan` independence).

---

### `I9` — Leaf-Only Rollover Conservation & Drift-Free `anchor_day` Clamping (`G9`)

**Predicate:** Let $\text{ClampDay}(y, m, d_{\text{anchor}}) \triangleq \min(d_{\text{anchor}}, \text{DaysInMonth}(y, m))$.
$$I_9(\Sigma) \triangleq \Big(\forall (u, m, c) \in \text{dom}(B): \text{IsLeaf}(L.\text{cats}(u), c) \land B(u, m, c).\text{target\_minor} \ge 0\Big)$$
$$\land\; \Big(\forall \tau = \text{MoveBudgetAllocation}(u, m, c_1, c_2, \delta): \sum_{c} B'(u, m, c).\text{target\_minor} = \sum_{c} B(u, m, c).\text{target\_minor}\Big)$$
$$\land\; \Big(\forall b \in F.\text{bills}: b.\text{anchor\_day} \in \{1..31\} \land \text{DayOf}(b.\text{next\_due\_date}) = \text{ClampDay}(\text{Year}(b.\text{next\_due\_date}), \text{Month}(b.\text{next\_due\_date}), b.\text{anchor\_day})\Big)$$
and rollover propagation satisfies exact mode determinism:
$$B(u, m, c).\text{carry\_out\_minor} = \begin{cases} 0 & \text{if mode} = \text{reset} \\ \max(0, E - A) & \text{if mode} = \text{surplus\_only} \\ E - A & \text{if mode} = \text{full\_carry} \end{cases}$$
where $E = \text{target\_minor} + \text{carry\_in\_minor}$ and $A = \text{ActualSpend}(u, m, c)$.

- **Base Case (`Init`):** $\text{dom}(B) = \emptyset$, $F.\text{bills} = \emptyset$.
- **Inductive Step (`Step`):** `UpsertLeafBudget` rejects any non-leaf category (`422 LEAF_CATEGORY_REQUIRED`, `409 ROLLOVER_PARENT_FORBIDDEN`). `MoveBudgetAllocation` requires $c_1 \neq c_2$, $0 < \delta \le B(u, m, c_1).\text{target\_minor}$, decrements $c_1$ by $\delta$ and increments $c_2$ by $\delta$ atomically (`sum` conserved). `AdvanceRecurringBill` steps calendar month/year from immutable `b.anchor_day` and applies $\text{ClampDay}$ without mutating `b.anchor_day` (so `Jan 31 -> Feb 28 -> Mar 31`).

---

### `I10` — Bounded Lifecycles & Canonical Key Namespace Consistency (`G10`)

**Predicate:** Let $\text{CanonicalKeySet}(u)$ be the exact set of key patterns specified in [domain-model.md](domain-model.md) §5.2.
$$I_{10}(\Sigma) \triangleq \Big(\forall k \in \text{dom}(J.\text{cache}) \cup \text{dom}(J.\text{blobs}): \text{MatchesCanonicalRegistry}(k)\Big)$$
$$\land\; \Big(\forall b \in I: b.\text{status} \in \{\text{committed}, \text{rolled\_back}, \text{failed}\} \implies b.\text{staged\_payload\_key} = \bot\Big)$$
$$\land\; \Big(\forall r \in K.\text{runs}: r.\text{status} \neq \text{running} \iff r.\text{completed\_at\_ms} \neq \bot\Big)$$

- **Base Case (`Init`):** Empty maps, empty runs, empty batches.
- **Inductive Step (`Step`):** Every write to `BlobStorePort` or `CacheStorePort` constructs keys solely via canonical key functions (`staged_key(u, b) = "u:" || u || ":staged:" || b` or blob path `users/{u}/imports/{b}/staged.json`), used identically by `CommitBatch`, `RollbackBatch`, and `CleanupExpiredKeys`. Transitioning `import_batches.status` out of `staged` deletes `staged_payload_key` and sets the column to `⊥`. Startup / scheduled orphan sweeps transition stale `running` jobs/runs past wall timeout to `failed` with `completed_at_ms := now`.

---

## 3. Liveness, Boundedness, Convergence & Idempotency Theorems (`T1`–`T5`)

### `T1` — Bounded Import Pipeline & Statement Checksum Gate

```mermaid
stateDiagram-v2
  [*] --> failed : parse_error_or_checksum_mismatch
  [*] --> staged : parse_ok_and_checksum_verified_or_na
  staged --> staged : map_columns_or_preflight
  staged --> committed : commit_zero_ai_or_defer_or_approved_ai
  staged --> rolled_back : cancel_or_24h_ttl_expiry
  committed --> rolled_back : atomic_rollback
```

- **Theorem:** For any uploaded statement file of bounded size ($\le 4\text{ MiB}$ raw archival, $n$ extracted rows):
  1. **Bounded Stage Decision:** Parsing, normalization, and server-side Statement Checksum validation run in $O(n)$ steps and deterministically reach either `failed` (with `0` ledger rows written whenever `opening_minor + SUM(rows) != ending_minor` or step checksum fails) or `staged`.
  2. **Zero Stuck Staged Batches:** Every `staged` batch reaches `committed` or `rolled_back` either via user action or automatically upon `STAGED_PAYLOAD_TTL_SEC = 86_400` s cleanup sweep, deleting its exact canonical `staged_payload_key`.
- **Variant Function:** $\mu_{\text{imp}} = \text{phase\_rank}(\text{status}) \in \{2 \text{ (staged)}, 1 \text{ (committed)}, 0 \text{ (rolled\_back / failed)}\}$ plus bounded TTL countdown $\max(0, t_{\text{created}} + 86\,400\,000 - t_{\text{now}})$.

---

### `T2` — Bounded Rule Evaluation & ReDoS Immunity

- **Theorem:** Let $R_u$ be a user's enabled rules partitioned into `pre`, `classify`, `post` (ordered by ascending `priority`), and let every regex condition pass `isSafeRegex(p)` enforcing:
  1. $|p| \le 200$ characters, evaluated strictly against truncated input $|s| \le 500$ characters;
  2. Zero backreferences (`\1`–`\9`), zero adjacent quantifiers (`++`, `**`, `+*`), zero quantified groups containing inner quantifiers or unguarded alternation, and at most `6` quantifiers total (or execution on a DFA/linear-time regex engine).
  Then evaluating `EvaluateRules(u, tx)` executes **zero loops**, visits each rule at most once across the 3 stages, locks the first matching category in `classify` (preventing priority oscillation), and terminates in strictly bounded $O(|R_u| \cdot 500)$ time per transaction.
- **Variant Function:** $\mu_{\text{rules}} = |R_u| - \text{rule\_index} \in \mathbb{N}$ strictly decreases by $1$ on every rule step (`stop_processing` jumps immediately to the next stage).

---

### `T3` — Bounded TWCNB / Multinomial LogReg Retrain, Positive Weight Sign & Convergence

- **Theorem:** Let $N$ be the count of eligible ground-truth rows (`I6`) for user $u$ with $|C| \ge 2$ distinct active leaf categories and capped vocabulary $|V| \le \text{ML\_MAX\_FEATURES} = 1536$:
  1. **Exact TWCNB Sign Safety (Rennie et al. Table 4 Step 6 Fix):** With Dirichlet smoothing $\alpha_i = 1$ ($\alpha = |V|$), every complement probability satisfies $0 < \hat{\theta}_{\tilde{c}i} = \frac{N_{\tilde{c}i} + 1}{N_{\tilde{c}} + |V|} < 1$. Defining positive affinity weights $u_{ci} = -\log \hat{\theta}_{\tilde{c}i} > 0$ and normalizing by positive denominator $Z_c = \frac{1}{|V|}\sum_k |u_{ck}| > 0$ (or $L_1$ sum $\sum_k |u_{ck}| > 0$) guarantees strictly positive finite weights $w_{ci} = u_{ci} / Z_c > 0$, ensuring $\arg\max_c \sum_i t_i w_{ci}$ selects the class whose complement matches worst (structurally preventing the paper's omitted-absolute-value sign-flip bug).
  2. **OOV & Cold-Start Safety:** When $N < 50$ or $|C| < 2$, retraining emits `model_type = none`; when a test feature vector has $\|t\|_2 = 0$ (all tokens OOV), scoring emits `confidence_bps = 0` (`unclassified`) rather than arbitrary tie-breaking.
  3. **Bounded Retrain & Inference Time:**
     - For $50 \le N < 200$ (TWCNB): complement sums compute via $N_{\tilde{c}i} = N_{\text{total}, i} - N_{ci}$ in $O(|C| \cdot |V|)$ plus $7$-point NLL `score_scale` calibration grid $\{2, 4, 6, 8, 12, 16, 24\}$.
     - For $N \ge 200$ (Multinomial LogReg): deterministic seeded SGD runs bounded $E \in [16, 28]$ epochs with strictly decaying step size $\eta_e = \frac{1.6}{1 + 0.08 e}$ and $L_2$ weight decay, strictly terminating in $O(E \cdot N \cdot \bar{k} \cdot |C|)$ steps (where $\bar{k}$ is active features per row) with finite weights (NaN/Inf rejected before atomic artifact swap).
     - Inference runs in $O(\bar{k} \cdot |C|)$ sparse dot-product operations with zero external ML runtime.
- **Variant Function:** $\mu_{\text{train}} = (E - e) \cdot N + (N - i) \in \mathbb{N}$ strictly decreases across SGD iterations; TWCNB terminates in a single finite pass over $N$ docs + $|C|\cdot|V|$ weights + $7$ grid points.

---

### `T4` — Bounded AI Batch Execution, Bisection Depth & Cap / Zero-AI Gate

- **Theorem:** For any approved unknown cluster list $U$ of length $u = |U|$ with `max_clusters_per_call` $C_{\max} \in [50, 150]$:
  1. **Zero-AI Hard Guarantee:** If `ai_settings.zero_ai_mode = true` (or `BatchLlmPort` is unconfigured), `calls_made = 0` across all transitions.
  2. **Bounded Packing & Bisection:** $U$ partitions into $m = \lceil u / C_{\max} \rceil$ chunks. On malformed/truncated JSON from `BatchLlmPort`, each chunk bisects to depth at most `MAX_BISECT_DEPTH = 2` (yielding at most $1 + 2 + 4 = 7$ bounded attempts per chunk, and NEVER degenerating into $O(u)$ per-transaction calls), with every attempt gated by remaining `monthly_call_cap` headroom and per-request timeout `<= 90_000 ms`.
  3. **Guaranteed Terminal Outcome:** Every `ai_call_runs` record reaches terminal status $\in \{\text{succeeded}, \text{partial}, \text{failed}, \text{cap\_blocked}, \text{zero\_ai\_blocked}\}$ within at most $m \cdot 7 \cdot 90\,000$ ms (bounded further by remaining cap $C_{\text{rem}}$), leaving any unresolved clusters safely `unclassified` in Quick Review.
- **Variant Function:** $\mu_{\text{ai}} = (C_{\text{rem}} \text{ or } 7m) - \text{attempts\_made} \in \mathbb{N}$ strictly decreases on every outbound HTTP attempt; per-chunk recursion decreases $(2 - \text{depth}) \in \{0, 1, 2\}$.

---

### `T5` — Rollback, Re-Import & Cascading Account Erasure Idempotence

- **Theorem:**
  1. **Import Rollback Idempotence:** For any batch $b \in I$, $\text{Rollback}(\text{Rollback}(\Sigma, b), b) = \text{Rollback}(\Sigma, b)$. After the first rollback, zero rows in $L.\text{tx}$ reference `b`, all cross-account transfer links pointing into `b` are cleared, and `b.status = rolled_back`; re-invoking rollback is a pure no-op returning the recorded rollback summary.
  2. **Statement Re-Import Idempotence:** For any statement file $f$ imported into account $a$, $\text{Import}(\text{Import}(\Sigma, a, f), a, f)$ inserts **zero** additional rows into $L.\text{tx}$ (Passes A/B/C match every previously committed or soft-deleted row 1-to-1 via `source_fitid`, `import_hash` with pre-assigned same-day `occurrence_seq`, and 1-to-1 `claimed_ids` fuzzy matching).
  3. **Cascading Account Erasure Termination & Idempotence:** For any user $u \in \mathcal{U}$, `EraseUser(Σ, u)` executes in bounded paginated passes over `RelationalStorePort`, `BlobStorePort` (`users/{u}/`), and `CacheStorePort`, immediately bumps `session_version` + revokes all sessions, terminates with zero residual records/blobs/sessions owned by $u$, and satisfies $\text{EraseUser}(\text{EraseUser}(\Sigma, u), u) = \text{EraseUser}(\Sigma, u)$.
- **Variant Function:** $\mu_{\text{erase}} = |\text{TenantRows}(u)| + |\text{TenantBlobs}(u)| + |\text{TenantCacheKeys}(u)| \in \mathbb{N}$ strictly decreases on every non-empty batch delete until reaching `0`.

---

## 4. Lean 4 Formal Verification Interface Blueprint *(Optional Formal-Proof Target)*

> **Portability Boundary:** Sections 1–3 define the normative, tool-agnostic formal specification. This section isolates the optional Lean 4 module layout and theorem signatures for builds electing `Formal Verification Target = Lean 4` in [QUERIES.md](../QUERIES.md) and [verification/test-and-proof-suite.md](../verification/test-and-proof-suite.md). All proof modules MUST compile with **zero `sorry`**, **zero custom axioms**, and zero external I/O dependencies.

| Target | Lean 4 Module | Signature Sketch | Primary Proof Strategy |
| :--- | :--- | :--- | :--- |
| State & Step | `FinanceSpec.Core.State` | `structure SystemState` / `inductive Step : SystemState -> Action -> SystemState -> Prop` | Inductive relation over finite maps & lists |
| `I1` | `FinanceSpec.Auth.TenantIsolation` | `theorem tenant_and_cred_isolation (h : Step s a s') : I1 s -> I1 s'` | Case split on `Action`, prefix & revocation monotonicity |
| `I2` | `FinanceSpec.Ledger.Splits` | `theorem minor_units_and_split_conservation : I2 s -> Step s a s' -> I2 s'` | `omega`, `List.sum` equality over `Int64MinorUnits` |
| `I3` | `FinanceSpec.Ledger.Transfers` | `theorem transfer_involution_zero_sum : I3 s -> Step s a s' -> I3 s'` | Involution symmetry + `Int.add_neg_cancel` |
| `I4` | `FinanceSpec.Ledger.Tombstones` | `theorem dedup_monotone_and_lock_shield : I4 s -> Step s a s' -> I4 s'` | Frame proof on `raw_description`, guard elimination on `user_locked` |
| `I5` | `FinanceSpec.Import.ChecksumGate` | `theorem checksum_mismatch_blocks_commit : I5 s -> Step s a s' -> I5 s'` | Contradiction on `mismatch` guard + `Finset.empty` |
| `I6` | `FinanceSpec.ML.GroundTruth` | `theorem skip_self_labels_and_omnibus_bypass : I6 s -> Step s a s' -> I6 s'` | Subset inclusion on `ClassificationSource` enum |
| `I7` | `FinanceSpec.AI.Governance` | `theorem ai_cap_preflight_and_pii_bound : I7 s -> Step s a s' -> I7 s'` | `omega` on `mtdCalls + planned <= cap` + 7-key whitelist |
| `I8` | `FinanceSpec.Budget.FreeToUse` | `theorem free_to_use_no_cc_double_count : I8 s -> TransferCcPay s a s' -> freeToUse s' = freeToUse s` | `Int` cancellation: `(-k) - (-k) = 0` (`omega`) |
| `I9` | `FinanceSpec.Budget.RolloverClamp` | `theorem leaf_rollover_and_anchor_clamp : I9 s -> Step s a s' -> I9 s'` | Sum conservation on `move` + `Nat.min_le_right` on `daysInMonth` |
| `I10` | `FinanceSpec.Ops.CanonicalKeys` | `theorem canonical_keys_and_lifecycle : I10 s -> Step s a s' -> I10 s'` | Key constructor image membership + terminal state guard |
| `T1` | `FinanceSpec.Import.Bounded` | `theorem import_pipeline_terminates : b.status = .staged -> exists k, IsTerminal (stepImport k b)` | Well-founded induction on `mu_imp` |
| `T2` | `FinanceSpec.Rules.LinearSafe` | `theorem safe_rules_bounded (hr : AllSafeRegex rules) : evalSteps rules tx <= rules.length * 500` | Structural induction on `rules : List Rule` + `omega` |
| `T3` | `FinanceSpec.ML.TwcnbSign` | `theorem twcnb_weights_positive (h : 0 < theta /\ theta < 1) : 0 < -Real.log theta / Z` | `Real.log_neg`, `div_pos` + `termination_by (E - e)` |
| `T4` | `FinanceSpec.AI.BoundedBatch` | `theorem ai_bisect_bounded (d : Nat) (hd : d <= 2) : maxCalls d <= 7 /\ (zeroAi -> calls = 0)` | `omega` on binary tree recurrence $1 + 2 + 4 = 7$ |
| `T5` | `FinanceSpec.Ops.Idempotence` | `theorem rollback_reimport_erase_idempotent : rollback (rollback s b) b = rollback s b /\ erase (erase s u) u = erase s u` | `Finset.filter_filter` + fixed-point equality |
