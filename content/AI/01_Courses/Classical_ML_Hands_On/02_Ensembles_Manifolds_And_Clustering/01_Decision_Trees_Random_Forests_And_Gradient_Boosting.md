---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Aurélien Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., O'Reilly, 2022), Chapters 6–7"
  - "Tianqi Chen & Carlos Guestrin (2016), XGBoost: A Scalable Tree Boosting System, arXiv:1603.02754"
  - "Scott Lundberg & Su-In Lee (2017), A Unified Approach to Interpreting Model Predictions, arXiv:1705.07874"
related:
  - "[[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Ensemble_Methods_Gradient_Boosting_And_Feature_Engineering|Ensemble Methods, Gradient Boosting, and Feature Engineering]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
tags:
  - ai
  - machine-learning
  - classical-ml
  - decision-trees
  - random-forests
  - gradient-boosting
  - xgboost
  - shap
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Decision trees, random forests, and gradient boosting

> Up: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]] · Theme: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On#Theme 2 — Ensembles, manifolds, and clustering|Ensembles, manifolds, and clustering]] · Prev: [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/03_Linear_Regularized_And_Logistic_Models|03 — Linear, regularized, and logistic models]] · Next: [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/02_Manifold_Learning_Kernel_PCA_tSNE_And_UMAP|02 — Manifold learning, PCA, t-SNE, and UMAP]]

> [!abstract] Abstract
> Tree ensembles dominate tabular machine learning because they learn axis-aligned nonlinear interactions without feature scaling and combine many high-variance learners into a low-variance predictor. Géron's Chapters 6–7 develop CART classification and regression trees with Gini impurity or entropy splits and regularization, then build bagging and pasting, out-of-bag error, Random Forests, AdaBoost, Gradient Boosted Trees, and the XGBoost and LightGBM variants [1]. XGBoost formalizes boosting as regularized functional gradient descent, expanding the loss to second order with a Taylor approximation and deriving closed-form optimal leaf weights and split gains [2]. Lundberg and Lee's SHAP framework then attributes each prediction to features as Shapley values satisfying local accuracy and consistency [3]. The scope is the full tree-ensemble stack from a single stump to production boosting and explanation.

**In one sentence:** This chapter teaches you how decision trees split and overfit, how bagging and random forests average away variance, how gradient boosting fits residuals with second-order Newton steps and regularized leaf weights, and how SHAP explains every prediction fairly.

**If you remember only one thing:** A single deep tree has low bias and huge variance; forests average many decorrelated trees to kill variance, while boosting adds shallow trees sequentially to residuals to kill bias — and the learning rate, depth, and regularization that keep boosting honest matter more than the package you pick.

> [!info] New to tree ensembles?
> Think of a medical triage desk. A **single decision tree** is one nurse asking yes/no questions ("fever?", "cough?") until reaching a verdict; ask different nurses with slightly different experiences and average their diagnoses and you get a **random forest**. **Gradient boosting** instead hires a sequence of junior nurses: each new nurse is trained specifically on the mistakes the team has made so far, and the final diagnosis is the sum of all their small corrections.

## 1. CART: splitting, impurity, and regularization

A classification tree greedily searches for the feature $k$ and threshold $t_k$ that split the training set into subsets with the lowest weighted impurity. Two standard impurity measures for a node with class proportions $p_{i,k}$ are Gini impurity and entropy:

$$
G_i = 1 - \sum_{k=1}^{K} p_{i,k}^2, \qquad
H_i = -\sum_{k=1}^{K} p_{i,k} \log_2 p_{i,k}
$$

| Symbol | Meaning |
| --- | --- |
| $G_i$ | Gini impurity of node $i$; zero when the node is pure |
| $H_i$ | Shannon entropy of node $i$; zero for a pure node |
| $p_{i,k}$ | Fraction of training instances of class $k$ reaching node $i$ |
| $K$ | Number of classes |

For Géron's depth-2 iris tree, the root splits on petal width into a pure 50-sample *setosa* leaf and a 100-sample mixed node, which then splits into a 54-sample left child (49 *versicolor*, 5 *virginica*) and a 46-sample right child (1 *versicolor*, 45 *virginica*); the 54-sample child gives $G = 1 - (49/54)^2 - (5/54)^2 \approx 0.168$ and $H \approx 0.445$ [1]. Gini and entropy usually produce similar trees; Gini is slightly faster to compute and tends to isolate the most frequent class, while entropy tends to balance node shapes. Splitting minimizes the weighted sum $\frac{m_{\text{left}}}{m}G_{\text{left}} + \frac{m_{\text{right}}}{m}G_{\text{right}}$.

Regression trees fit the same greedy structure by minimizing mean squared error inside each node: a leaf predicts the mean target of its training instances, and CART chooses splits that minimize the weighted sum of child MSEs. Without constraints, trees grow until leaves are pure or hit a stopping rule, which produces zero training error and severe overfitting.

Regularization is therefore essential: limit `max_depth`, `min_samples_split`, `min_samples_leaf`, `max_leaf_nodes`, or `max_features`; or prune after full growth using **cost-complexity pruning** with penalty $\alpha$:

$$
R_\alpha(T) = R(T) + \alpha \, |T|_{leaves}
$$

| Symbol | Meaning |
| --- | --- |
| $R(T)$ | Total training impurity or MSE of tree $T$ |
| $|T|_{leaves}$ | Number of leaves in $T$ |
| $\alpha \geq 0$ | Complexity penalty traded off against fit by cross-validation |

```python
import numpy as np
from sklearn.datasets import load_iris
from sklearn.tree import DecisionTreeClassifier, export_text

iris = load_iris(as_frame=True)
X, y = iris.data, iris.target
tree = DecisionTreeClassifier(max_depth=3, criterion="gini", random_state=42).fit(X, y)
print("train accuracy:", tree.score(X, y))
print(export_text(tree, feature_names=list(X.columns), max_depth=2))

def gini(counts):
    p = np.asarray(counts, dtype=float) / np.sum(counts)
    return 1.0 - np.sum(p ** 2)

print("gini 49/5:", round(gini([49, 5, 0]), 3))   # 0.168
print("gini 1/54:", round(gini([1]), 3))          # 0.0
```

```mermaid
flowchart TD
    R["Root node: 150 samples (50 setosa, 50 versicolor, 50 virginica)"] --> P0["Left: 50 setosa samples, pure leaf (gini 0)"]
    R --> N0["Right: 100 samples (50 versicolor, 50 virginica)"]
    N0 --> L["Left: 54 samples (49 versicolor, 5 virginica), gini 0.168, entropy 0.445"]
    N0 --> RR["Right: 46 samples (1 versicolor, 45 virginica), gini 0.043"]
```

*Figure 1: A depth-2 CART classification tree on iris. Each split greedily minimizes the weighted child impurity; leaves output the majority class and its node probabilities [1].*

> [!warning] Technical rigor note
> Single trees trained to full depth have **zero training error** and memorized splits on individual points; the scikit-learn `score` on the training set is therefore meaningless as a quality estimate [1]. Depth alone is not the only overfitting control: `min_samples_leaf` changes the tree shape differently from `max_depth`, and cost-complexity pruning (`ccp_alpha`) should be chosen on validation data. Trees are also high-variance: changing a few rows can produce a completely different split hierarchy, which is the motivation for everything that follows.

The next checkpoint tests the impurity arithmetic before we move to ensembles.

> [!question]- Think first: A node holds 30 positives and 10 negatives. Compute its Gini impurity and the weighted Gini after a split into a pure 20-positive left child and a 10-positive/10-negative right child. Should the split be made?
> **Solution:** Parent Gini $= 1 - (0.75^2 + 0.25^2) = 0.375$. Left child: $G = 0$, weight $20/40 = 0.5$. Right child: 10/10, $G = 0.5$, weight $0.5$. Weighted child Gini $= 0.5(0) + 0.5(0.5) = 0.25 < 0.375$, so the impurity decreases by 0.125 and CART accepts the split.

## 2. Bagging, out-of-bag error, and Random Forests

**Bagging** (bootstrap aggregating) trains $B$ trees on bootstrap samples drawn with replacement from the training set and averages their predictions (or votes for classification). If individual predictors are unbiased with variance $\sigma^2$ and pairwise correlation $\rho$, the variance of the average is

$$
\mathrm{Var}(\bar{p}) = \rho \sigma^2 + \frac{1 - \rho}{B} \sigma^2
$$

| Symbol | Meaning |
| --- | --- |
| $\sigma^2$ | Variance of a single predictor's prediction error |
| $\rho$ | Pairwise correlation between predictors' errors |
| $B$ | Number of bootstrap-trained predictors in the ensemble |

The formula shows two levers: increasing $B$ drives the second term to zero, but the first term $\rho\sigma^2$ only falls if you **decorrelate** the trees. **Random Forests** do exactly that by restricting each split to a random subset of `max_features` features, lowering $\rho$ and thus the irreducible variance floor [1].

Each bootstrap sample omits roughly $63.2\%$ of instances ($1 - (1 - 1/m)^m \to 1 - e^{-1}$). For each instance, its **out-of-bag (OOB)** prediction is the average vote of trees that did not see it; OOB score is therefore a nearly free, unbiased generalization estimate for large $B$.

```python
from sklearn.ensemble import BaggingClassifier, RandomForestClassifier
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split

X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.3, stratify=y, random_state=42)
bag = BaggingClassifier(DecisionTreeClassifier(), n_estimators=200, oob_score=True, random_state=42)
bag.fit(X_tr, y_tr)
print("bagging OOB:", bag.oob_score_, "test:", bag.score(X_te, y_te))

rf = RandomForestClassifier(n_estimators=300, max_features="sqrt", oob_score=True, n_jobs=-1, random_state=42)
rf.fit(X_tr, y_tr)
print("RF OOB:", rf.oob_score_, "test:", rf.score(X_te, y_te))
```

*Table 1: Bagging versus boosting — mechanism, parallelism, and error component targeted [1][2].*

| Property | Bagging / Random Forest | Boosting (AdaBoost, GBT, XGBoost) |
| --- | --- | --- |
| Training order | Independent in parallel | Sequential, each learner depends on previous |
| Base learner depth | Deep, low-bias high-variance trees | Shallow stumps or depth 3–8, high-bias learners |
| Mechanism | Bootstrap resampling and feature subsampling; average | Reweight samples or fit residual/negative-gradient targets |
| Error component reduced | Variance | Bias (and interactions) |
| Validation signal | Out-of-bag error | Learning curve on validation set, early stopping |
| Main risk | Correlated trees and slow inference | Overfitting if learning rate high and trees deep; slow sequential training |

> [!note] Formal definition
> **Random Forest** is a bagging ensemble of decision trees in which each split considers only a random subset of $k$ features; scikit-learn defaults to `max_features="sqrt"` for classification ($k = \lfloor\sqrt{n}\rfloor$) and `"auto"` ($k = n$) for regression in older versions, with `max_features=1.0` in 3rd-edition examples for regression [1]. **Feature importance by impurity** sums the impurity decrease weighted by the fraction of samples reaching each split that uses feature $j$; it is biased toward high-cardinality features and is not a causal effect.

## 3. AdaBoost and Gradient Boosted Trees

**AdaBoost** trains stumps sequentially, increasing the weight of instances misclassified by the previous learner and decreasing weights of correctly classified ones. Each learner receives a weight $\alpha_j$ based on its weighted error; the final prediction is a weighted majority vote. Misclassified hard examples dominate the next learner, so AdaBoost drives bias down quickly, though it is sensitive to label noise and outliers because it keeps upweighting hard mislabeled points [1].

**Gradient boosting** generalizes boosting to arbitrary differentiable losses. Start with a constant prediction $F_0(x)$; at each iteration $t$, fit a new weak learner $h_t$ to the **negative gradient** (residual) of the loss with respect to the current prediction, then update $F_t = F_{t-1} + \nu h_t$ where $\nu$ is a small learning rate (shrinkage, typically 0.01–0.1). Géron's regression example fits trees to residuals of the previous ensemble, and early stopping on validation error guards against overfitting [1].

*Table 2: Major boosting implementations and their distinguishing mechanics [1][2].*

| Algorithm | Target of each base learner | Growth strategy | Key overfitting controls |
| --- | --- | --- | --- |
| AdaBoost | Reweighted samples, weighted vote | Stumps | `n_estimators`, `learning_rate`, noise-sensitive |
| Gradient Boosted Trees (sklearn) | Negative gradient (residual) | Level-wise depth-limited trees | `n_estimators`, `learning_rate`, `max_depth`, `subsample` |
| XGBoost | Second-order Taylor approx with $g_i, h_i$ | Depth-wise (default) with regularization | $\eta$, `max_depth`, $\lambda$, $\gamma$, `subsample`, `colsample_bytree` |
| LightGBM | Second-order gradient | Leaf-wise (best-first) | `num_leaves`, `min_data_in_leaf`, `max_depth`, feature bundling |

**XGBoost** [2] writes a regularized objective at boosting step $t$:

$$
\mathcal{L}^{(t)} = \sum_{i=1}^{m} \ell\!\left(y_i, \hat{y}_i^{(t-1)} + f_t(x_i)\right) + \Omega(f_t), \qquad
\Omega(f) = \gamma T + \frac{1}{2}\lambda \|w\|_2^2
$$

| Symbol | Meaning |
| --- | --- |
| $\hat{y}_i^{(t-1)}$ | Current ensemble prediction before adding tree $f_t$ |
| $f_t(x_i) = w_{q(x_i)}$ | Output of leaf $q(x_i)$ of the new tree evaluated at $x_i$ |
| $T$ | Number of leaves in $f_t$ |
| $w_j$ | Leaf weight or score for leaf $j$ |
| $\gamma, \lambda$ | Penalties on leaf count and leaf-weight $\ell_2$ norm |

Expanding the loss to second order with first derivative $g_i = \partial_{\hat{y}} \ell(y_i, \hat{y})$ and second derivative $h_i = \partial^2_{\hat{y}} \ell(y_i, \hat{y})$, grouping by leaves, and setting the derivative to zero yields the optimal leaf weight and structure score:

$$
w_j^* = -\frac{\sum_{i \in I_j} g_i}{\sum_{i \in I_j} h_i + \lambda}, \qquad
\tilde{\mathcal{L}}^{(t)}(q) = -\frac{1}{2}\sum_{j=1}^{T} \frac{\left(\sum_{i \in I_j} g_i\right)^2}{\sum_{i \in I_j} h_i + \lambda} + \gamma T
$$

| Symbol | Meaning |
| --- | --- |
| $I_j$ | Set of training instances routed to leaf $j$ |
| $G_j = \sum_{i\in I_j} g_i$ | First-order gradient sum in leaf $j$ |
| $H_j = \sum_{i\in I_j} h_i$ | Second-order Hessian sum in leaf $j$ |

The gain of splitting a leaf into left and right children follows directly:

$$
\mathrm{Gain} = \frac{1}{2}\left[ \frac{G_L^2}{H_L + \lambda} + \frac{G_R^2}{H_R + \lambda} - \frac{(G_L + G_R)^2}{H_L + H_R + \lambda} \right] - \gamma
$$

A split is kept only if Gain $> 0$; the $\gamma$ term is a minimum loss-reduction threshold that prunes splits automatically. **LightGBM** grows trees **leaf-wise**: instead of splitting every node at the current level (depth-wise), it expands only the leaf with the largest loss reduction, producing fewer leaves for the same accuracy but a risk of deep unbalanced trees on small data; `num_leaves` and `min_data_in_leaf` are its primary controls. LightGBM also uses histogram binning and exclusive feature bundling for speed.

```python
# pip install xgboost lightgbm
import xgboost as xgb
from xgboost import XGBClassifier

dtrain = xgb.DMatrix(X_tr, label=y_tr)
dvalid = xgb.DMatrix(X_te, label=y_te)
params = {
    "objective": "multi:softprob", "num_class": 3, "eta": 0.05,
    "max_depth": 3, "subsample": 0.8, "colsample_bytree": 0.8,
    "lambda": 1.0, "gamma": 0.0, "eval_metric": "mlogloss",
}
booster = xgb.train(params, dtrain, num_boost_round=300,
                    evals=[(dvalid, "valid")], early_stopping_rounds=20, verbose_eval=False)
print("best iteration:", booster.best_iteration)
```

```mermaid
flowchart TD
    D["Training data: labels and features"] --> TR["Fit tree 1 to negative gradients (residuals)"]
    TR --> U1["Update predictions F1 = F0 + eta * h1"]
    U1 --> G["Compute gradients g_i and Hessians h_i at F1"]
    G --> TR2["Fit tree 2: choose splits by Gain > 0"]
    TR2 --> L["Optimal leaf weights w_j* = -G_j / (H_j + lambda)"]
    L --> U2["Update F2 = F1 + eta * h2"]
    U2 --> EARLY{"Validation loss improved?"}
    EARLY -->|"yes, continue"| G
    EARLY -->|"no, stop"| OUT["Ensemble prediction F_T(x) = sum of tree outputs"]
```

*Figure 2: Gradient boosting with second-order leaf weights. Each tree fits current gradients; split gain uses gradient and Hessian sums with $\lambda$ and $\gamma$ regularization, and early stopping selects the number of rounds [1][2].*

> [!question]- Think first: For squared error loss $\ell = \frac{1}{2}(y_i - \hat{y}_i)^2$, what are $g_i$ and $h_i$, and what does the optimal leaf weight become?
> **Solution:** $g_i = \partial_{\hat{y}} \ell = \hat{y}_i - y_i$ (negative residual) and $h_i = 1$ for every instance. Then $w_j^* = -G_j/(H_j + \lambda) = \sum_{i\in I_j}(y_i - \hat{y}_i)/(|I_j| + \lambda)$, a regularized mean residual in the leaf; for the logistic loss $h_i = \hat{p}_i(1-\hat{p}_i)$, so uncertain predictions near $\hat{p}_i = 0.5$ contribute a larger Hessian and smaller leaf updates, while confident errors produce larger Newton steps.

## 4. Explaining tree ensembles with SHAP

Impurity-based feature importance is global, biased by cardinality, and says nothing about a single prediction. **SHAP** [3] attributes a prediction $f(x)$ to features using Shapley values from cooperative game theory. With $M$ features, $N = \{1,\ldots,M\}$, and a set function $v(S)$ equal to the expected model output given the feature values in subset $S$ (marginalizing the rest over a background distribution), the SHAP value of feature $i$ is

$$
\phi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|!\,(M - |S| - 1)!}{M!} \left[ v(S \cup \{i\}) - v(S) \right], \qquad
f(x) = \phi_0 + \sum_{i=1}^{M} \phi_i
$$

| Symbol | Meaning |
| --- | --- |
| $\phi_i$ | SHAP attribution of feature $i$ for the prediction $f(x)$ |
| $S$ | Subset of features not containing $i$ |
| $v(S)$ | Expected model output using features in $S$ |
| $\phi_0 = \mathbb{E}[f(X)]$ | Base value (expected model output over background data) |

SHAP values uniquely satisfy **local accuracy** ($f(x) = \phi_0 + \sum_i \phi_i$), **missingness** (a feature absent from the input receives zero attribution), and **consistency** (if a model changes so that a feature's marginal contribution increases, its SHAP value does not decrease) [3]. TreeSHAP computes exact tree SHAP values in polynomial time for tree ensembles, enabling both local waterfall explanations and global feature rankings from mean $|\phi_i|$.

```python
# pip install shap
import shap
explainer = shap.TreeExplainer(rf)
shap_values = explainer.shap_values(X_te)
# For a single row and its base value:
print("base value:", explainer.expected_value)
print("sum of attributions + base:", shap_values[0].sum(axis=-1) + np.asarray(explainer.expected_value))
```

```mermaid
flowchart LR
    M["Trained tree ensemble"] --> P["Prediction f(x)"]
    B["Background dataset"] --> E["v(S): expected output with subset S"]
    P --> SH["Exact TreeSHAP: weighted marginal contributions over coalitions"]
    E --> SH
    SH --> L["Local waterfall: phi_0 + sum(phi_i) = f(x)"]
    SH --> G["Global summary: mean |phi_i| and dependence plots"]
    L --> R["Explain an individual credit or fraud decision"]
    G --> R2["Rank features consistently across the model"]
```

*Figure 3: SHAP explanation pipeline. A background set defines the subset value function $v(S)$; TreeSHAP computes exact Shapley attributions that decompose each prediction additively and satisfy consistency [3].*

Bad:

```python
# Unregularized deep trees with default learning rate and no early stopping.
gbt = GradientBoostingClassifier(n_estimators=500, learning_rate=1.0, max_depth=None)
gbt.fit(X_train, y_train)       # training error 0, validation error rises after ~40 rounds
```

Good:

```python
# Shallow trees, small learning rate, subsampling, and validation early stopping.
gbt = GradientBoostingClassifier(
    n_estimators=1000, learning_rate=0.05, max_depth=3,
    subsample=0.8, max_features="sqrt", n_iter_no_change=20,
    validation_fraction=0.15, random_state=42,
).fit(X_train, y_train)
print("best n_estimators:", gbt.n_estimators_, "val score:", gbt.best_validation_score_ if hasattr(gbt, "best_validation_score_") else "n/a")
```

> [!warning] Technical rigor note
> SHAP values explain the **model**, not causal reality: a correlated feature pair splits attribution arbitrarily, and the background distribution choice changes $\phi_0$ and individual $\phi_i$ while preserving the sum [3]. Impurity importance (`feature_importances_`) and permutation importance can disagree with SHAP on correlated features; for regulatory or debugging claims prefer SHAP plus a causal experiment. Also note that LightGBM's leaf-wise growth can create deep leaves with few samples on small datasets; monitor `num_leaves` against validation loss rather than assuming it always beats depth-wise growth.

Two checkpoints follow: one on additive attribution arithmetic, one on ensemble sizing.

> [!question]- Think first: A SHAP waterfall shows $\phi_0 = 0.10$, $\phi_{\text{income}} = +0.35$, $\phi_{\text{debt}} = -0.15$, and no other features. What is the model prediction, and what does consistency guarantee if a feature becomes more influential?
> **Solution:** $f(x) = 0.10 + 0.35 - 0.15 = 0.30$. Consistency guarantees that increasing the feature's marginal contribution (in the sense of $v(S\cup\{i\}) - v(S)$ for all $S$) cannot decrease its SHAP value $\phi_i$, unlike heuristic importance splits; the sum-to-prediction property is local accuracy.

Now check whether more trees or lower correlation is the better lever.

> [!question]- Think first: A random forest has 1,000 trees and validation accuracy is barely better than 200 trees, while OOB error tracks validation error closely. Should you add more trees or change depth?
> **Solution:** More trees will produce a tiny variance reduction at linear cost in inference, so 200 is sufficient; if validation error still lags acceptable level, attack the irreducible $\rho\sigma^2$ term by lowering `max_features` or using boosting to reduce bias. OOB agreement confirms validation is trustworthy and no leakage.

## Key takeaways

- CART greedily splits to minimize weighted Gini or entropy impurity (MSE for regression) and outputs the majority class or leaf mean.
- Unconstrained trees memorize training data; `max_depth`, `min_samples_leaf`, `max_features`, and cost-complexity pruning $\alpha$ control complexity.
- Bagging averages bootstrap trees; its variance is $\rho\sigma^2 + (1-\rho)\sigma^2/B$, so Random Forests lower $\rho$ with per-split feature subsampling.
- OOB error is a free, nearly unbiased validation estimate from trees that did not see each row.
- AdaBoost reweights misclassified instances; Gradient Boosting fits successive trees to negative gradients with shrinkage $\nu$.
- XGBoost regularizes the second-order Taylor expansion, with optimal leaf weight $w_j^* = -G_j/(H_j+\lambda)$ and split gain thresholded by $\gamma$; LightGBM grows leaf-wise by best gain.
- SHAP values are unique additive Shapley attributions satisfying local accuracy, missingness, and consistency; they explain the model, not causality.

## Chapter exam

Pass bar: complete Days 4–5 of [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00_Study_Plan]] before taking this exam. Answer all eight questions with notes and AI closed.

### Question 1

Compute the Gini impurity of a node with 20 class-0, 15 class-1, and 5 class-2 instances.

> [!success]- Show solution
> **Answer:** Total 40; proportions 0.5, 0.375, 0.125. $G = 1 - (0.25 + 0.140625 + 0.015625) = 1 - 0.40625 = 0.59375$.
>
> **Why:** Gini is one minus the sum of squared class probabilities; it is maximized for uniform classes and zero for pure nodes.

### Question 2

A bagged ensemble has 100 trees with individual error variance $\sigma^2 = 4$ and pairwise correlation $\rho = 0.25$. Compute ensemble variance for $B = 100$, and for $\rho = 0.05$. What does this imply for Random Forest design?

> [!success]- Show solution
> **Answer:** For $\rho = 0.25$: $0.25\cdot4 + 0.75\cdot4/100 = 1 + 0.03 = 1.03$. For $\rho = 0.05$: $0.2 + 0.95\cdot4/100 = 0.238$. The floor is set by $\rho\sigma^2$, so decorrelating trees via feature subsampling matters far more than adding trees beyond a few hundred.
>
> **Why:** Independent averaging kills only the $(1-\rho)/B$ term; the correlated component persists even as $B \to \infty$.

### Question 3

Derive the XGBoost optimal leaf weight for binary logistic loss from the generic formula.

> [!success]- Show solution
> **Answer:** For $p = \sigma(\hat{y})$, $g_i = p_i - y_i$ and $h_i = p_i(1-p_i)$, so $w_j^* = -\sum_{i\in I_j}(p_i - y_i) / (\sum_{i\in I_j} p_i(1-p_i) + \lambda)$. This is a Newton step: large Hessian weights confident leaves less, and $\lambda$ shrinks the update toward zero.
>
> **Why:** The second-order Taylor expansion turns the leaf-value optimization into a quadratic with closed-form minimizer, which is why XGBoost converges faster than first-order gradient boosting.

### Question 4

Explain why LightGBM can fit training data more tightly than XGBoost at the same number of leaves, and name one risk this creates.

> [!success]- Show solution
> **Answer:** LightGBM grows leaf-wise, always splitting the leaf with the largest gain, which reduces loss more per split than depth-wise level growth. The risk is deep, unbalanced trees that fit small leaf groups and overfit; control with `min_data_in_leaf`, `num_leaves`, and validation early stopping.
>
> **Why:** Greedy best-first growth optimizes training loss per leaf but not generalization; leaf count alone does not bound depth.

### Question 5

A model has 1,000 rows and 900 features; a Random Forest with `max_features="sqrt"` beats bagging on validation. Explain the mechanism in one formula.

> [!success]- Show solution
> **Answer:** Feature subsampling lowers pairwise tree correlation $\rho$, reducing the ensemble variance floor $\rho\sigma^2 + (1-\rho)\sigma^2/B$; with many noisy features bagging's trees are highly correlated because they all split on the same dominant predictors.
>
> **Why:** With 900 features, restricting each split to $\approx 30$ candidate features forces diverse trees and decorrelates errors.

### Question 6

A SHAP waterfall for one loan application shows $\phi_0 = -1.2$, $\phi_{\text{debt}} = +0.9$, $\phi_{\text{income}} = -0.4$, and the model output is the log-odds of default. Compute the prediction-logit and explain whether $+0.9$ proves debt causes default.

> [!success]- Show solution
> **Answer:** Logit $= -1.2 + 0.9 - 0.4 = -0.7$. No: SHAP explains the trained model's attribution conditional on the background distribution; correlated features share credit, and causation requires an intervention or experiment.
>
> **Why:** Shapley values satisfy local accuracy and consistency for the model function but are not causal effects and depend on the feature-distribution background.

### Question 7

A Gradient Boosted Tree with `learning_rate=1.0` and `n_estimators=500` achieves training error 0.0 and validation error rising after round 40. Diagnose and give three fixes.

> [!success]- Show solution
> **Answer:** Severe variance/overfitting from large step size and too many trees; validation rises because it memorizes training noise. Fixes: lower `learning_rate` (0.01–0.1) and use more rounds with early stopping; limit `max_depth` or use stumps; add `subsample`, `colsample_bytree`, and $\lambda$ and $\gamma$ regularization and monitor the validation loss curve.
>
> **Why:** Boosting has no built-in validation stopping; shrinkage and complexity limits prevent later trees from fitting noise.

### Question 8

Explain the difference between impurity feature importance and permutation importance, and which one you would report with SHAP in a regulated credit decision.

> [!success]- Show solution
> **Answer:** Impurity importance sums in-sample impurity decreases weighted by node coverage, biased toward high-cardinality features and blind to generalization. Permutation importance measures validation loss increase after shuffling a column, is model-agnostic and out-of-sample, but can mask correlated features. Report SHAP (local additive attributions) alongside permutation importance on validation, and disclose feature correlations to the reviewers.
>
> **Why:** Each method measures a different object — training split frequency versus held-out performance versus game-theoretic attribution — so regulated explanation benefits from SHAP plus an out-of-sample sanity check.

## References

[1] Aurélien Géron (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* (3rd ed.), Chapters 6–7. O'Reilly Media. ISBN 978-1-098-12597-4. — CART trees, Gini/entropy, regularization and pruning, bagging and pasting, out-of-bag error, Random Forests, AdaBoost, Gradient Boosted Trees, XGBoost and LightGBM variants.

[2] Tianqi Chen, Carlos Guestrin (2016). *XGBoost: A Scalable Tree Boosting System.* arXiv:1603.02754. https://arxiv.org/abs/1603.02754 — second-order Taylor objective, regularized leaf weights and split gain, weighted quantile sketch, sparsity-aware splitting.

[3] Scott Lundberg, Su-In Lee (2017). *A Unified Approach to Interpreting Model Predictions.* arXiv:1705.07874. https://arxiv.org/abs/1705.07874 — SHAP values satisfying local accuracy, missingness, and consistency, with exact TreeSHAP for tree ensembles.

**Next chapter:** [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/02_Manifold_Learning_Kernel_PCA_tSNE_And_UMAP|02 — Manifold learning, kernel PCA, t-SNE, and UMAP]].