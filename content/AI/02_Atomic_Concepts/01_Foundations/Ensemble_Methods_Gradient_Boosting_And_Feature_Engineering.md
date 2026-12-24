---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chen and Guestrin (2016) — XGBoost: A Scalable Tree Boosting System"
  - "Lundberg and Lee (2017) — A Unified Approach to Interpreting Model Predictions"
  - "McInnes, Healy, and Melville (2018) — UMAP: Uniform Manifold Approximation and Projection"
  - "Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., 2022)"
  - "Hastie, Tibshirani, and Friedman, The Elements of Statistical Learning"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep Learning Theory, Double Descent, and Generalization]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - machine-learning
  - ensembles
  - gradient-boosting
  - feature-engineering
  - interpretability
created: 2026-12-24
updated: 2026-12-24
---

# Ensemble Methods, Gradient Boosting, and Feature Engineering

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: 01 — Foundations and core models

> [!abstract] Abstract
> Ensembles combine many imperfect predictors into one stronger predictor by reducing variance through bagging and decorrelation, or by reducing bias through sequential stagewise correction. Random forests average deep decision trees grown on bootstrap resamples with random feature subsets, while gradient boosted decision trees fit each new tree to the negative gradient of a loss and add it with a shrinkage factor [1]. XGBoost turns this into a regularized second-order Taylor objective with closed-form leaf weights and a greedy split gain [1], LightGBM accelerates the same family with histogram splits and leaf-wise growth, SHAP explains any model through Shapley-value attributions [2], and UMAP projects high-dimensional features into a low-dimensional manifold [3]. This note also covers leakage-free preprocessing pipelines, the failure mode that silently inflates validation scores when transformers are fitted before splitting [4].

**In one sentence:** Bagging averages decorrelated high-variance learners to reduce variance, gradient boosting adds shallow learners sequentially along the negative gradient to reduce bias, and both only work when feature engineering is fitted inside cross-validation folds.

**If you remember only one thing:** Fit every preprocessing step inside the training fold, and remember that boosting trades variance for bias reduction but will happily memorize noise if depth, learning rate, and early stopping are not controlled.

## 1. Intuition and formal definitions

A single deep decision tree has low bias and high variance: perturbing a few training labels can change the root split and therefore the whole tree. An ensemble turns that weakness into strength either by averaging many independent high-variance trees (**bagging**, used by random forests) or by chaining shallow trees so each one corrects the residual errors of the current ensemble (**boosting**, used by AdaBoost, gradient boosting, XGBoost, and LightGBM).

```mermaid
flowchart LR
  X["Raw features"] --> P["Preprocessing pipeline fit inside train fold"]
  P --> B["Bagging / Random Forest: bootstrap + feature subsampling"]
  P --> G["Gradient Boosting: residual fit + shrinkage"]
  B --> A["Variance reduction via averaging"]
  G --> C["Bias reduction via stagewise additive model"]
  A --> E["Ensemble prediction"]
  C --> E
  E --> S["SHAP attributions and calibration checks"]
```
*Figure 1: Two complementary ensemble mechanisms and the preprocessing pipeline that feeds both.*

### 1.1 Bias-variance decomposition and why averaging helps

For squared-error loss, expected test error at a point decomposes into irreducible noise, squared bias, and variance. Averaging $B$ identically distributed estimators with individual variance $\sigma^2$ and pairwise correlation $\rho$ yields variance:

$$
\operatorname{Var}\left(\frac{1}{B}\sum_{b=1}^{B} f_b(x)\right) = \rho \sigma^2 + \frac{1-\rho}{B}\sigma^2.
$$

| Symbol | Meaning |
| --- | --- |
| $B$ | Number of ensemble members |
| $\sigma^2$ | Variance of one member's prediction |
| $\rho$ | Average pairwise correlation between member predictions |
| $\rho\sigma^2$ | Irreducible variance floor even as $B \to \infty$ |

The formula explains both bagging and random forests: increasing $B$ shrinks only the second term, so the real lever is lowering $\rho$ by giving members different training samples and different feature subsets.

### 1.2 CART splitting and random forests

Classification and regression trees (CART) recursively partition the feature space with axis-aligned threshold tests. For a node $S$ with class proportions $p_k$, Gini impurity is $1 - \sum_k p_k^2$ and entropy is $-\sum_k p_k \log_2 p_k$; for regression the impurity is the within-node variance. A candidate split $S_L, S_R$ is accepted when the impurity decrease is maximized:

$$
\Delta I = I(S) - \frac{|S_L|}{|S|}I(S_L) - \frac{|S_R|}{|S|}I(S_R).
$$

Only midpoints between consecutive sorted feature values need testing because the partition is constant between them. A **random forest** grows $B$ unpruned trees; each tree sees a bootstrap resample of rows and, at every split, searches only a random subset of $m$ features (often $m \approx \sqrt{d}$ for classification and $d/3$ for regression). Feature subsampling decorrelates trees, lowering $\rho$ in the variance formula while keeping bias nearly unchanged.

### 1.3 Gradient boosting as functional gradient descent

Gradient boosting builds an additive model $F_M(x) = F_0(x) + \sum_{m=1}^{M} \eta\, h_m(x)$ where each $h_m$ is a small tree fit to the pseudo-residual $r_{im} = -\partial L(y_i, F_{m-1}(x_i)) / \partial F_{m-1}(x_i)$ and $\eta$ is the learning rate (shrinkage). For squared loss the pseudo-residual equals $y_i - F_{m-1}(x_i)$; for logistic loss it equals $y_i - \sigma(F_{m-1}(x_i))$. Small $\eta$ (typically $0.01$ to $0.1$) requires more trees but substantially improves generalization. **Early stopping** on a validation fold is part of the algorithm, not an optimization afterthought.

### 1.4 XGBoost second-order objective and split gain

XGBoost adds L2 regularization on leaf weights and expands the loss to second order [1]:

$$
\mathcal{L}^{(t)} \approx \sum_{i=1}^{n} \left[ g_i f_t(x_i) + \frac{1}{2} h_i f_t(x_i)^2 \right] + \gamma T + \frac{1}{2}\lambda \sum_{j=1}^{T} w_j^2,
$$

where $g_i$ and $h_i$ are the first and second derivatives of the loss at the current prediction, $T$ is the number of leaves, $w_j$ is the weight of leaf $j$, and $\gamma, \lambda$ penalize tree complexity. Setting the derivative with respect to $w_j$ to zero gives the optimal leaf weight and the corresponding split gain used to choose splits:

$$
w_j^{*} = -\frac{\sum_{i \in I_j} g_i}{\sum_{i \in I_j} h_i + \lambda}, \qquad \text{Gain} = \frac{1}{2}\left[\frac{G_L^2}{H_L+\lambda} + \frac{G_R^2}{H_R+\lambda} - \frac{(G_L+G_R)^2}{H_L+H_R+\lambda}\right] - \gamma.
$$

| Symbol | Meaning |
| --- | --- |
| $g_i, h_i$ | First and second derivatives of loss for example $i$ |
| $G_L, H_L$ | Sum of $g_i$ and $h_i$ over the left child |
| $G_R, H_R$ | Sum of $g_i$ and $h_i$ over the right child |
| $\lambda$ | L2 leaf-weight penalty |
| $\gamma$ | Minimum gain required to make a split |

**LightGBM** keeps the same gain objective but changes the engineering: continuous features are bucketed into histograms (default 255 bins) so split search is $O(\#\text{bins})$ instead of $O(n \log n)$, leaves are grown **leaf-wise** by always splitting the leaf with the largest gain (deeper, more accurate but overfit-prone on small data unless `num_leaves` and `min_data_in_leaf` are capped), and Gradient-based One-Side Sampling (GOSS) keeps high-gradient examples while subsampling low-gradient ones. Leaf-wise growth reaches lower training loss for the same leaf count than level-wise growth but produces unbalanced trees that can memorize small datasets.

> [!question]- Think first: Why does XGBoost's objective include both $g_i$ and $h_i$ while classic gradient boosting uses only the gradient?
> **Solution:** The second derivative gives a local quadratic model of the loss, so leaf weights and split gains have closed-form Newton-step solutions that account for the curvature of each example. This makes the split decision more accurate and allows $h_i$ in the denominator to act like a per-example adaptive regularization.

### 1.5 SHAP: Shapley values for model attribution

SHAP assigns each feature $j$ a contribution $\phi_j(x)$ from cooperative game theory [2]:

$$
\phi_j(x) = \sum_{S \subseteq F \setminus \{j\}} \frac{|S|!\,(|F|-|S|-1)!}{|F|!}\left[ f_x(S \cup \{j\}) - f_x(S) \right],
$$

where $F$ is the set of all features, $S$ ranges over feature subsets, and $f_x(S)$ is the model output restricted to subset $S$ (for trees computed exactly by TreeSHAP in polynomial time). SHAP values satisfy **local accuracy** (they sum to the prediction minus the baseline), **missingness** (absent features get zero), and **consistency** (a feature whose marginal contribution increases never gets a lower attribution). Global importance is the mean absolute SHAP value across examples.

### 1.6 UMAP dimensionality reduction

UMAP constructs a fuzzy weighted $k$-nearest-neighbor graph in the original space with local connectivity $\rho_i$ and bandwidth $\sigma_i$, symmetrizes it into a fuzzy set, then optimizes a low-dimensional embedding by minimizing the fuzzy set cross-entropy between the original and embedded simplicial sets [3]. Practical defaults are `n_neighbors=15` (controls local versus global trade-off), `min_dist=0.1` (how tightly points may pack), and `metric="cosine"` or `"euclidean"`. UMAP is a **visualization and exploratory tool**; its axes, distances, and cluster sizes are not quantitatively meaningful, and `random_state` must be fixed for reproducibility.

### 1.7 Leakage-free preprocessing pipelines

Every transformer that estimates parameters from data (imputer medians, scaler means and standard deviations, target encodings, one-hot vocabularies, feature selectors, PCA loadings, SMOTE resampling) must be fitted **only on the training fold** and then applied to validation and test folds [4]. In scikit-learn this is enforced by `Pipeline` plus `ColumnTransformer` passed directly to `cross_val_score`; in custom code it means split-then-fit, never fit-then-split.

> [!question]- Think first: A team standardizes features on the full dataset, then runs 10-fold cross-validation and reports 0.2 higher accuracy than the holdout test set. What is the most likely cause?
> **Solution:** Information leakage from the validation folds into the scaler (and likely into other fitted transformers or feature selection). The mean and standard deviation embedded in the validation inputs came from the whole dataset including validation points, producing optimistic CV scores relative to a truly untouched test set.

## 2. Internal mechanics (deep dive)

```mermaid
flowchart TB
  S["Start with base score F_0(x)"] --> G["Compute gradients g_i and Hessians h_i"]
  G --> H["Histogram or exact split search"]
  H --> GN["Evaluate split gain with lambda and gamma"]
  GN --> L["Choose best split and grow tree"]
  L --> LW["Set leaf weights -G/(H+lambda)"]
  LW --> SH["Add shrinkage times tree to ensemble"]
  SH --> P{"Validation loss improved?"}
  P -->|Yes| G
  P -->|No| E["Early stop and keep best iteration"]
```
*Figure 2: The XGBoost training loop from pseudo-gradients and Hessians to early stopping.*

### 2.1 Worked XGBoost gain example

Suppose one split produces left child with $G_L = 2.0, H_L = 4.0$ and right child with $G_R = -1.0, H_R = 2.0$, with $\lambda = 1$ and $\gamma = 0$. The no-split score is $(2.0 - 1.0)^2 / (4.0 + 2.0 + 1) = 1/7 \approx 0.143$. The split score is:

$$
\frac{1}{2}\left[\frac{4}{5} + \frac{1}{3} - \frac{1}{7}\right] \approx \frac{1}{2}(0.800 + 0.333 - 0.143) \approx 0.495.
$$

The gain is positive, so the split is accepted; the left leaf weight is $w_L^* = -2/5 = -0.4$ and the right leaf weight is $w_R^* = 1/3 \approx 0.333$. Note how the denominator $H + \lambda$ shrinks leaf weights when a leaf contains few or low-curvature examples.

### 2.2 Minimal gradient boosting and bagging implementation

```python
import numpy as np

rng = np.random.default_rng(0)

def fit_stump(X, residual, min_leaf=5):
    """One regression stump: best threshold and two mean predictions."""
    order = np.argsort(X[:, 0])
    Xs, ys = X[order, 0], residual[order]
    best = (np.inf, None, ys.mean(), ys.mean())
    for i in range(min_leaf, len(Xs) - min_leaf):
        if Xs[i] == Xs[i - 1]:
            continue
        thr = 0.5 * (Xs[i] + Xs[i - 1])
        left, right = ys[:i], ys[i:]
        loss = len(left) * left.var() + len(right) * right.var()
        if loss < best[0]:
            best = (loss, thr, left.mean(), right.mean())
    return best[1], best[2], best[3]

def boosted_forest(X, y, n_rounds=50, lr=0.1):
    pred = np.full(len(y), y.mean())
    stumps = []
    for _ in range(n_rounds):
        res = y - pred  # negative gradient of squared loss
        thr, wl, wr = fit_stump(X, res)
        update = np.where(X[:, 0] <= thr, wl, wr)
        pred += lr * update
        stumps.append((thr, wl, wr))
    return y.mean(), stumps

X = rng.normal(size=(400, 2))
y = np.sin(2 * X[:, 0]) + 0.1 * rng.normal(size=400)
base, stumps = boosted_forest(X, y.reshape(-1, 1), n_rounds=60, lr=0.1)
print(f"learned {len(stumps)} sequential stumps, base={base:.3f}")
```

The loop mirrors all three core ideas: residuals are the negative gradient of squared loss, each stump is a shallow learner fit to those residuals, and the shrinkage factor `lr` prevents any single stump from dominating. Swap squared loss for log loss and the residual becomes $y - \sigma(F)$; swap stumps for depth-limited trees and the loop is gradient boosting in miniature.

### 2.3 Comparison of ensemble families

*Table 1: Ensemble families compared by mechanism, variance behavior, and typical use.*

| Family | Training order | Main effect | Key knobs | Typical strength | Failure mode |
| --- | --- | --- | --- | --- | --- |
| Bagging / Random Forest | Parallel, independent | Variance reduction via decorrelation | `n_estimators`, `max_features`, `max_depth` | Robust tabular baseline, minimal tuning, OOB error | High bias on smooth low-order functions; extrapolation fails |
| AdaBoost | Sequential, reweighted examples | Bias reduction, margin maximization | `n_estimators`, `learning_rate` | Strong on clean low-noise classification | Sensitive to label noise and outliers |
| Gradient Boosting / XGBoost | Sequential residual fit | Bias reduction with regularization | `learning_rate`, `max_depth`, `lambda`, `gamma`, `subsample` | Top accuracy on structured tabular data | Overfits noise without early stopping |
| LightGBM | Sequential, leaf-wise histogram | Fast bias reduction on large data | `num_leaves`, `min_data_in_leaf`, `feature_fraction` | High throughput on wide/sparse data | Leaf-wise trees memorize small datasets |
| Stacking / Blending | Two-level meta-learner | Combines diverse model biases | Base learners, meta-features, folds | Best when base models are genuinely diverse | Leakage through meta-feature construction |

*Table 2: Preprocessing steps and the leakage-safe pattern for each.*

| Preprocessing step | Fits parameters on | Leakage-safe pattern | Symptom if leaked |
| --- | --- | --- | --- |
| Imputation | Training fold only | `SimpleImputer` inside `Pipeline` | Validation score poisonously high |
| Standardization / min-max | Training fold only | `StandardScaler` inside `Pipeline` | Mild optimistic bias, unstable coefficients |
| Target encoding | Training fold with out-of-fold smoothing | Nested CV or K-fold encoder | Severe leakage, near-perfect CV, poor test |
| Feature selection | Training fold only | Select inside `Pipeline` before model | Selected features encode validation labels |
| Resampling (SMOTE, undersampling) | Training fold only, after split | Resample only training rows | Duplicated synthetic validation points |
| PCA / UMAP embedding | Training fold only | Fit transform on train, apply to test | Distorted splits, optimistic scores |

### 2.4 Leakage-free pipeline pattern

```python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.model_selection import cross_val_score

def build_pipeline(num_cols, cat_cols):
    pre = ColumnTransformer([
        ("num", Pipeline([("imp", SimpleImputer(strategy="median")),
                          ("sc", StandardScaler())]), num_cols),
        ("cat", Pipeline([("imp", SimpleImputer(strategy="most_frequent")),
                          ("oh", OneHotEncoder(handle_unknown="ignore"))]), cat_cols),
    ])
    return Pipeline([("pre", pre),
                     ("model", HistGradientBoostingClassifier(max_iter=300,
                                                              learning_rate=0.05))])
```

**Bad:** `scaler.fit(X); X = scaler.transform(X); cross_val_score(model, X, y)` — the scaler has already seen every validation fold.

**Good:** pass the unfitted `Pipeline` to `cross_val_score`; scikit-learn clones and fits the entire pipeline inside each fold, so no fold sees statistics from another.

> [!warning] Production / technical rigor note
> Tree ensembles do not need feature scaling for accuracy, but they are sensitive to feature **cardinality and representation**. One-hot encoding high-cardinality identifiers lets trees isolate individual rows and memorize; target encoding requires out-of-fold smoothing; and monotonic constraints are usually better expressed as domain knowledge than as post-hoc explanations. SHAP attributions are descriptive and can disagree across correlated features because Shapley values split credit by a cooperative-game rule, not by causality.

## 3. Cross-domain links

Ensemble methods connect to the broader learning system in several directions. The bias-variance decomposition and double-descent phenomena live in [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep Learning Theory, Double Descent, and Generalization]], while linear models, trees, and metric design are collected in [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]. Manifold learning with UMAP and nearest-neighbor graphs underlies the indexing and dimension-reduction material in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]. Optimization foundations appear in [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]], and production data-pipeline discipline appears in the [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering course]].

## 4. Traps and troubleshooting

| Trap | Why it happens | Fix |
| --- | --- | --- |
| Fitting scaler or encoder before CV | Convenience; pipelines feel verbose | Wrap all preprocessing in `Pipeline`; fit only on train |
| Random forest on extrapolation tasks | Trees predict flat constants outside training range | Use linear/neural models or residual hybrids for trend extrapolation |
| Boosting with too many rounds, no early stopping | Training loss keeps falling while validation loss rises | Use validation-based early stopping, lower learning rate |
| `max_features=all` in random forest | Trees become highly correlated, variance floor rises | Keep feature subsampling; add more trees instead |
| Leaf-wise LightGBM on small data | Greedy leaf splits overfit individual points | Cap `num_leaves`, raise `min_data_in_leaf` |
| Reading UMAP axes quantitatively | Nonlinear stress function does not preserve metric distances | Use UMAP for exploration; quantify distances in original space |
| Interpreting SHAP as causal effect | Correlated features split credit arbitrarily | Use interventional SHAP or design experiments for causal claims |

> [!question]- Think first: Your random forest gets 0.99 cross-validation accuracy but 0.72 on the held-out test set. The dataset has a high-cardinality customer ID and a timestamp column. What two checks come first?
> **Solution:** First check whether target encoding or any leakage-prone transformer was fitted outside the fold, and second check temporal splitting: if rows are randomly split, future timestamps and customer histories leak across folds. Drop or out-of-fold encode identifiers, sort by time, and use a time-based split before trusting the score.

## 5. Expert judgment

Use **gradient boosted trees** (XGBoost, LightGBM, CatBoost, HistGradientBoosting) as the default for tabular supervised tasks with mixed numeric and categorical features, non-smooth interactions, and moderate dataset size; their accuracy per unit of engineering effort remains hard to beat. Prefer **random forests** when you want a near-zero-tuning, robust baseline with built-in out-of-bag error estimates and tolerance for noisy labels and missing values. Use **linear or generalized additive models** when interpretability, calibrated extrapolation, or auditability matters more than raw accuracy. Use **SHAP** for exploratory attribution and model debugging, not as a substitute for causal evidence. Use **UMAP** after feature engineering and embedding extraction to inspect clusters and failure modes, always alongside metrics computed in the original feature space.

## 6. Active recall

### Question 1 — Leakage diagnosis

You evaluate a churn pipeline with 5-fold CV and get 0.94 AUC; the untouched test set gives 0.81. The pipeline imputes missing income with the column mean and applies target encoding to `zip_code` before splitting. Name the two leaks and the corrected workflow.

> [!success]- Show solution
> **Answer:** Both the global median imputation and the target encoding were fitted on all rows, so validation-fold target statistics and income distributions entered training features. Target encoding is the more severe leak because each encoded value directly contains the row's own label. The corrected workflow splits first (ideally stratified by time if churn is temporal), fits imputation and an out-of-fold smoothed target encoder inside each training fold via a `Pipeline`, and evaluates on the untouched holdout only once.

### Question 2 — Bagging versus boosting

A dataset has 20,000 rows, 8 noisy numeric features, and a smooth nonlinear target. Compare expected behavior of a deep random forest and a shallow boosted ensemble at 500 trees with learning rate 0.05.

> [!success]- Show solution
> **Answer:** The random forest averages deep trees and mainly reduces variance; on a smooth target with noisy labels it is robust but may plateau slightly above the boosting error because deep trees add bias from stepwise partitions. The shallow boosted ensemble with small learning rate builds an additive step function that fits the smooth structure with lower bias and is regularized by shrinkage, typically achieving lower validation error, provided early stopping is used. If noise is high and the signal nearly linear, boosting may overfit earlier, so the random forest plus a ridge baseline remain necessary comparisons.

### Question 3 — XGBoost regularized objective

Show why adding $\lambda$ to the denominator of leaf weights acts as a per-leaf shrinkage and explain the role of $\gamma$ in split acceptance.

> [!success]- Show solution
> **Answer:** The optimal leaf weight $w_j^* = -G_j/(H_j+\lambda)$ shrinks proportionally to the total curvature $H_j$ of the leaf's examples; a leaf with few examples has small $H_j$, so $\lambda$ dominates and forces its weight toward zero unless the gradient evidence is strong. The term $\gamma$ subtracts a fixed cost from the split gain, so a split is accepted only if its impurity improvement exceeds $\gamma$, pruning weak splits that would add leaves without real gain.

### Question 4 — SHAP consistency

Feature A and feature B are perfectly correlated copies. What happens to their individual SHAP values, and why does this not mean the model ignores either feature?

> [!success]- Show solution
> **Answer:** Because Shapley values average over all feature orderings, perfectly duplicated features split their combined credit roughly evenly, and the exact split depends on the model's internal use of each copy. The model may rely on only one copy at inference, but attribution cannot distinguish them from predictions alone; drop one duplicate or use grouped attributions to avoid misleading conclusions.

### Question 5 — LightGBM leaf-wise overfitting

You switch from level-wise XGBoost to LightGBM with defaults and see training AUC rise to 0.999 while validation AUC drops from 0.88 to 0.83. Explain the mechanism and two concrete fixes.

> [!success]- Show solution
> **Answer:** Leaf-wise growth repeatedly splits the single highest-gain leaf, producing deep, unbalanced branches that can isolate small groups of examples and memorize them; default `num_leaves=31` with no depth or minimum-data constraint is aggressive on smaller datasets. Fix by lowering `num_leaves` (for example to 15), raising `min_data_in_leaf` (for example to 50 to 100), and adding `feature_fraction` subsampling plus early stopping on a validation fold.

## References

[1] Tianqi Chen and Carlos Guestrin (2016). *XGBoost: A Scalable Tree Boosting System.* arXiv:1603.02754. https://arxiv.org/abs/1603.02754 — Regularized second-order tree boosting objective, exact greedy and approximate split finding, weighted quantile sketch, and sparse-aware systems design.

[2] Scott Lundberg and Su-In Lee (2017). *A Unified Approach to Interpreting Model Predictions.* arXiv:1705.07874. https://arxiv.org/abs/1705.07874 — Defines SHAP, unifies additive feature attribution methods under Shapley values, and introduces TreeSHAP.

[3] Leland McInnes, John Healy, and James Melville (2018). *UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction.* arXiv:1802.03426. https://arxiv.org/abs/1802.03426 — Fuzzy simplicial set construction and cross-entropy optimization for manifold-preserving dimensionality reduction.

[4] Aurélien Géron (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly Media. ISBN 978-1-098-12597-4 — Practical chapters on ensembles, gradient boosting, pipelines, and leakage-safe cross-validation.
