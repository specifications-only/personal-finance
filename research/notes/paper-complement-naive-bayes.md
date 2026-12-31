# Paper Note: Complement Naive Bayes (Rennie et al., ICML 2003)

- **Citation:** Jason D. M. Rennie, Lawrence Shih, Jaime Teevan, David R. Karger. *"Tackling the Poor Assumptions of Naive Bayes Text Classifiers."* ICML 2003, Washington DC, pp. 616–623.
- **Local PDF:** `personal-finance/research/papers/rennie-2003-complement-naive-bayes.pdf` (8 pages)
- **Relevance to Personal Finance:** Transaction categorization is a heavily class-skewed short-text classification problem (e.g., 200 grocery/restaurant rows vs. 2 insurance/tax rows) with strongly correlated multi-word tokens (`"SAN FRANCISCO"`, `"WHOLE FOODS"`, `"TRADER JOE"`). TWCNB achieves near-Linear-SVM accuracy with $O(|V| \cdot |C|)$ training, incremental updates, tiny serialized weights, and zero external ML runtime dependencies.

---

## 1. Baseline Multinomial Naive Bayes (MNB) & Its Two Systemic Errors

Given vocabulary $V$ ($n = |V|$), classes $c \in \{1,\dots,m\}$, word counts $f_i$ in document $d$, and Dirichlet prior $\alpha_i$ ($\alpha = \sum_{i=1}^n \alpha_i$, default $\alpha_i = 1$):

$$\hat{\theta}_{ci} = \frac{N_{ci} + \alpha_i}{N_c + \alpha}, \qquad \hat{w}_{ci} = \log \hat{\theta}_{ci}, \qquad l_{\text{MNB}}(d) = \arg\max_c \left[ \log \hat{p}(\theta_c) + \sum_i f_i \hat{w}_{ci} \right]$$

where $N_{ci}$ is occurrences of word $i$ in class $c$, $N_c = \sum_k N_{ck}$. (Rennie et al. drop class priors to uniform $\hat{p}(\theta_c)$ since word likelihoods dominate.)

### Error 1: Skewed Data Bias (§3.1)
- Because $\log(\cdot)$ is strictly concave, Jensen's inequality gives $\mathbb{E}[\hat{w}_{ci}] < \log \mathbb{E}[\hat{\theta}_{ci}]$.
- When class sample sizes are imbalanced, the concavity gap is larger for rare classes, shrinking their learned weights and systematically biasing MNB toward majority classes (proven via exact binomial enumeration in Table 1: even when $\theta_1 = 0.25 > \theta_2 = 0.20$, 1 sample of Class 1 vs. 2 samples of Class 2 yields $p(\hat{\theta}_2 > \hat{\theta}_1) = 0.27 > 0.24$).
- **Fix — Complement Naive Bayes (CNB):** Estimate parameters for class $c$ from **all documents NOT in class $c$** ($\tilde{c}$), equalizing effective sample counts across classes:
  $$\hat{\theta}_{\tilde{c}i} = \frac{N_{\tilde{c}i} + \alpha_i}{N_{\tilde{c}} + \alpha} = \frac{\sum_{j:\, y_j \neq c} d_{ij} + \alpha_i}{\sum_{j:\, y_j \neq c} \sum_k d_{kj} + \alpha}$$
  Assign a document to the class whose **complement** fits it worst:
  $$l_{\text{CNB}}(d) = \arg\max_c \left[ \log p(\vec{\theta}_c) - \sum_i f_i \log \hat{\theta}_{\tilde{c}i} \right]$$
- CNB also beats One-vs-All-but-One MNB (Eq. 7) because OVA retains the biased regular $\hat{\theta}_{ci}$ term.

### Error 2: Weight Magnitude Errors from Feature Dependence (§3.2)
- MNB's independence assumption double-counts co-occurring words (e.g., `"San"` + `"Francisco"` contributes $2\times$ weight vs. `"Boston"`), inflating $\|\vec{w}_c\|_1$ for classes with strong phrase dependencies and causing those classes to dominate decisions.
- **Fix — Weight Normalization (WCNB, Eq. 8):** Normalize each class weight vector by its $L_1$ norm:
  $$\hat{w}_{\tilde{c}i} = \frac{\log \hat{\theta}_{\tilde{c}i}}{\sum_k \left|\log \hat{\theta}_{\tilde{c}k}\right|}$$
  (Notice $\log \hat{\theta}_{\tilde{c}i} < 0$ because $0 < \hat{\theta}_{\tilde{c}i} < 1$, so dividing by $\sum_k |\log \hat{\theta}_{\tilde{c}k}| > 0$ preserves negative sign.)

---

## 2. Text Distribution Transforms: TWCNB (§4 & Table 4)

Empirical text violates multinomial term frequency assumptions via **burstiness** (power-law heavy tails: e.g., $p(f_i = 9) = 10^{-4.34}$ empirically vs. $10^{-21.28}$ predicted by multinomial) and **document-length dominance**. Given raw count matrix $d_{ij}$ (word $i$ in training doc $j$) with labels $y_j$:

| Step | Formula | Purpose | Relative Impact (§4.4) |
| :--- | :--- | :--- | :--- |
| **1. Log TF (§4.1)** | $d_{ij} \leftarrow \log(d_{ij} + 1)$ | Maps power-law $p(f_i) \propto (1+f_i)^{\log \theta} = \theta^{\log(1+f_i)}$ into multinomial form (with $\log_2$, identity on $\{0,1\}$; log base cancels in Step 3) | 2nd most useful |
| **2. IDF (§4.2)** | $d_{ij} \leftarrow d_{ij} \cdot \log \frac{\sum_k 1}{\sum_k \delta_{ik}}$ ($\delta_{ik} = \mathbb{1}[d_{ik} > 0]$) | Down-weights ubiquitous stopwords / noisy boilerplate tokens (`DEBIT`, `PURCHASE`, `CARD`) | Least impactful of the 3, still positive |
| **3. $L_2$ Length Norm (§4.3)** | $d_{ij} \leftarrow \frac{d_{ij}}{\sqrt{\sum_k d_{kj}^2}}$ | Yields unit-length training vectors so verbose documents cannot dominate parameter sums | **Most useful** |
| **4. Complement Estimate (§3.1)** | $\hat{\theta}_{\tilde{c}i} = \frac{\sum_{j: y_j \neq c} d_{ij} + \alpha_i}{\sum_{j: y_j \neq c}\sum_k d_{kj} + \alpha}$ | Eliminates skewed-class concavity bias | Huge gain on skewed corpora |
| **5. Log Weight** | $w_{ci}^{\text{raw}} = \log \hat{\theta}_{\tilde{c}i}$ ($< 0$) | Linear decision boundary weight | — |
| **6. $L_1$ Weight Norm (§3.2)** | $w_{ci} = \frac{w_{ci}^{\text{raw}}}{\sum_k \|w_{ck}^{\text{raw}}\|}$ ($< 0$) | Neutralizes correlated multi-word phrase double-counting | Eliminates dependency bias |
| **7–8. Predict** | $l(t) = \arg\min_c \sum_i t_i w_{ci}$ (equivalently $\arg\max_c \sum_i t_i (-w_{ci})$) | Pick class whose complement poorly matches test vector $t$ | — |

---

## 3. Empirical Benchmarks (Tables 2 & 3)

| Dataset | Skew Profile | Metric | MNB | WCNB | TWCNB | Linear SVM ($C=10$) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **Industry Sector** (105 classes) | Moderate (27–102/class) | Accuracy | 0.582 | 0.889 | **0.923** | 0.934 |
| **20 Newsgroups** (20 classes) | Balanced (~1000/class) | Accuracy | 0.848 | 0.857 | **0.861** | 0.862 |
| **Reuters-21578 (micro)** (90 classes) | Heavy skew (1–2840/class) | P-R breakeven | 0.739 | 0.782 | **0.844** | 0.887 |
| **Reuters-21578 (macro)** (90 classes) | Heavy skew (rare-class sensitive) | P-R breakeven | 0.270 | 0.548 | **0.647** | 0.694 |

---

## 4. Critical Errata, Edge Cases & Personal-Finance Adaptation Notes

1. **CRITICAL ERRATUM in Paper's Table 4 Step 6 vs. Eq. (8):**
   - Eq. (8) correctly writes $\hat{w}_{ci} = \frac{\log \hat{\theta}_{ci}}{\sum_k |\log \hat{\theta}_{ck}|}$ (keeping $w_{ci} < 0$, which pairs with Step 8's $\arg\min_c \sum_i t_i w_{ci}$).
   - Table 4 Step 6 prints $w_{ci} = \frac{w_{ci}}{\sum_i w_{ci}}$ **without absolute-value bars**. Since every $w_{ci} < 0$, dividing by $\sum_i w_{ci} < 0$ flips all weights positive—turning $\arg\min_c$ into selecting the **worst** class!
   - **Safe canonical form for specs:** Define positive affinity weights $u_{ci} = -\log \hat{\theta}_{\tilde{c}i} > 0$, normalize $w_{ci} = \frac{u_{ci}}{\sum_k u_{ck}} > 0$, and predict $l(t) = \arg\max_c \sum_i t_i w_{ci}$ (matches `scikit-learn`'s `ComplementNB` convention).
2. **Non-Generative Scores (No Native Calibrated Probabilities):**
   - §1 & §3.2 explicitly warn that complement + weight normalization destroys the generative probabilistic interpretation (EM / Bayes posterior probabilities are invalid).
   - **Spec consequence:** To gate auto-apply vs. review triage (e.g., $\ge 0.90$ auto-apply, $0.70\text{–}0.89$ quick-review, $< 0.70$ unknown/LLM), raw dot-product scores $s_c = \sum_i t_i w_{ci}$ must be converted via temperature-scaled softmax or margin gating (e.g., requiring both high calibrated probability and minimum top-1 minus top-2 score margin) and empirically calibrated against labeled user transactions.
3. **Single-Class / Cold-Start Degeneracy:**
   - If $|C| < 2$, the complement set $\{j : y_j \neq c\}$ is empty for the lone class ($N_{\tilde{c}} = 0$, $\hat{\theta}_{\tilde{c}i} = \alpha_i/\alpha$ uniform for all words). Classifier must be bypassed when fewer than 2 distinct labeled categories (or minimum labeled sample threshold) exist.
4. **Zero-Vector / OOV Test Documents & Smoothing:**
   - If all tokens in a new bank descriptor are out-of-vocabulary, $t_i = 0$ for all $i \in V \implies s_c = 0$ for every class (tied score). Must emit `unclassified` / `confidence = 0` rather than arbitrary tie-break winner.
   - If IDF is computed on training corpus, guard against $df_i = 0$ or $df_i = N$ (a token appearing in every doc yields $\log(N/N) = 0$; use smooth IDF $\log\frac{N+1}{df_i+1} + 1$ if preserving non-zero signal is desired, or accept $\log(N/df_i) = 0$ as automatic stopword removal).
   - Guard against zero-norm document in Step 3 ($\sqrt{\sum_k d_{kj}^2} = 0$ when all words in doc $j$ have IDF $= 0$ or doc is empty): leave vector zero rather than dividing by 0.
5. **Short Bank Descriptor Adaptation:**
   - Bank descriptors are short (2–12 tokens) and often contain numeric store IDs, amount magnitudes, and account context. Supplementing word unigrams with character n-grams (or merchant-key stems) plus bucketed non-text categorical tokens (direction `debit`/`credit`, log-amount bucket, account kind) preserves TWCNB's exact linear algebra while giving bank-specific discriminative power.
   - In multi-class personal finance with $20\text{–}80$ categories, complement counts $N_{\tilde{c}i}$ can be computed in $O(|C|\cdot |V|)$ via total counts minus class counts: $N_{\tilde{c}i} = N_{\text{total}, i} - N_{ci}$, making full retraining sub-millisecond even in constrained runtimes.
