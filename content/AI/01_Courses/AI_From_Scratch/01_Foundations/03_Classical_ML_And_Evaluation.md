---
type: course
domain: AI
level: fundamentals
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/02-ml-fundamentals/02-linear-regression/code/linear_regression.py"
  - "phases/02-ml-fundamentals/03-logistic-regression/code/logistic_regression.py"
  - "phases/02-ml-fundamentals/04-decision-trees/code/trees.py"
  - "phases/02-ml-fundamentals/05-support-vector-machines/code/svm.py"
  - "phases/02-ml-fundamentals/09-model-evaluation/code/evaluation.py"
  - "phases/02-ml-fundamentals/10-bias-variance/code/bias_variance.py"
  - "phases/02-ml-fundamentals/11-ensemble-methods/code/ensembles.py"
  - "phases/02-ml-fundamentals/20-model-monitoring-and-drift/code/main.py"
  - "phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/code/main.py"
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Cambridge University Press"
  - "Cortes & Vapnik (1995), Support-Vector Networks"
  - "Belkin, Hsu, Ma & Srebro (2018), Reconciling modern machine learning practice and the bias-variance trade-off, arXiv:1812.11118"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|Math for ML: models, data, and linear regression]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines|Math for ML: PCA, GMMs, EM, and SVMs]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization|UDL: performance, double descent, and regularization]]"
  - "[[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges|AI Engineering: evaluation methodology]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - machine-learning
  - classical-ml
  - evaluation
  - mlops
created: 2026-12-22
updated: 2026-12-24
---

# 03 — Classical ML and evaluation

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 1 — Foundations: setup, math, and classical ML|Theme 1 — Foundations]] · Prev: [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] · Next: [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|01 — Deep learning core and autograd]]

> [!abstract] Abstract
> Classical machine learning turns linear algebra and probability into decision systems through linear and probabilistic models, axis-aligned trees, maximum-margin classifiers, and ensemble combinations [1][2]. This chapter implements each model from scratch, then treats evaluation as a first-class design problem: honest splits, stratified cross-validation, threshold-dependent metrics, the bias-variance decomposition, and paired statistical comparisons [1]. The classical regime still governs production tabular systems, where drift monitoring and point-in-time feature stores determine whether offline accuracy survives serving [6]. The chapter closes with a leakage and skew experiment that makes the gap between naive latest joins and point-in-time joins measurable.

**In one sentence:** Classical machine learning turns math into decision systems through linear and probabilistic models, trees, margins, ensembles, and rigorous evaluation, and those same models still carry most production AI on tabular data.

**If you remember only one thing:** A model is only as good as the evaluation that measures it and the data pipeline that feeds it; always split data honestly, choose metrics that match the costs, and monitor drift and feature consistency after deployment.

> [!info] New to classical ML and evaluation?
> Think of a medical triage desk: a linear score is a checklist, a decision tree is a branching questionnaire, a support vector machine is a border guard standing as far as possible from both queues, and an ensemble is a committee vote. Evaluation is the audit that checks whether the desk works on new patients — not just the ones it memorized — and drift monitoring is the weekly check that the illness mix has not changed underneath it.

```mermaid
flowchart TD
  DATA["Features and labels"] --> SPLIT["Honest train / validation / test split"]
  SPLIT --> MODELS["Linear models, trees, SVMs, ensembles"]
  MODELS --> VAL["Cross-validation and metric choice"]
  VAL --> TEST["Frozen test-set evaluation"]
  TEST --> DEPLOY["Deployment"]
  DEPLOY --> MON["Drift monitoring and skew checks"]
  MON -->|"retrain or fix pipeline"| DATA
```

*Figure 1: The supervised classical-ML lifecycle used throughout the chapter: an honest split feeds model fitting and cross-validated selection, a frozen test set certifies the chosen model, and post-deployment drift and skew monitors close the loop back to data [1][6].*

## Prerequisites

- Complete [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] for vectors, gradients, probability, and numerical stability.
- Python 3.11+ and NumPy; confirm the route with `python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route ml-foundations`.
- Evaluation mindset from [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] is helpful background but not required.
- Orientation from [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]].

## Theory anchors

Deep theory and math live in the canonical atomic concepts and formal textbook courses; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]]
- [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|Math for ML: models, data, and linear regression]]
- [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines|Math for ML: PCA, GMMs, EM, and SVMs]]
- [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization|UDL: performance, double descent, and regularization]]

## 1. Regression from scratch

Regression predicts a continuous number from features. The simplest case is fitting a line $y = wx + b$ to points with noise, and the lesson's goal is to see how gradient descent and the closed-form normal equation arrive at the same answer from different directions. The loss is mean squared error:

$$L(w, b) = \frac{1}{n}\sum_{i=1}^{n}\left(w x_i + b - y_i\right)^2, \qquad \frac{\partial L}{\partial w} = \frac{2}{n}\sum_{i=1}^{n}\left(w x_i + b - y_i\right)x_i \tag{1}$$

- $x_i, y_i$ — the $i$-th feature and target;
- $w, b$ — slope and intercept;
- $n$ — number of training examples;
- residual $(w x_i + b - y_i)$ — prediction minus actual, whose sign tells the update to lower or raise the weight.

A useful single-feature closed form is the normal equation: the covariance of $x$ and $y$ divided by the variance of $x$. For multiple features, scaling matters: a feature measured in thousands can dominate one measured in tenths, causing an ill-conditioned valley. Standardizing features and targets fixes that. Adding polynomial features lets a linear model fit a curve, and an L2 penalty shrinks weights (ridge regression adds `2 * alpha * w` to the gradient and `alpha * sum(w ** 2)` to the cost).

**Bad:**

```text
Train gradient descent on raw house features: size in square feet (500-3000)
and bedroom count (1-5), then blame the optimizer when it does not converge.
```

**Good:**

```text
Standardize features and target first, then compare plain and ridge regression
on the same scaled data.
```

`phases/02-ml-fundamentals/02-linear-regression/code/linear_regression.py` starts by generating 100 samples from `TRUE_W = 3.0`, `TRUE_B = 7.0` with Gaussian noise of `2.0`. Its `LinearRegression(learning_rate)` class implements `predict`, `compute_cost`, `compute_gradients` returning `dw` and `db`, `fit(X, y, epochs=1000, print_every=200)`, and `r_squared`.

`LinearRegressionNormal` computes the closed-form slope and intercept from centered sums. `MultipleLinearRegression` generalizes to a list of `weights` and `bias` and updates each feature's gradient in an inner loop. The `standardize(X)` helper returns scaled rows plus `means` and `stds`.

`PolynomialRegression(degree, learning_rate)` builds powers `x ** (d + 1)` in `make_features`. `RidgeRegression` includes the L2 term. The script finishes with train/test split R-squared and an optional scikit-learn comparison guarded by `try/except ImportError`.

Run the lesson from the repository root:

```bash
python3 phases/02-ml-fundamentals/02-linear-regression/code/linear_regression.py
```

> [!question]- Think first: Why does `linear_regression.py` standardize both `X_multi` and `y` before fitting `MultipleLinearRegression`, and what symptom appears without it?
> **Solution:** The three features have wildly different scales (size in hundreds to thousands, bedrooms in single digits, age in tens), and the target price is large. Unscaled features create an ill-conditioned loss surface, so the same learning rate updates some weights far more than others and convergence is slow or unstable. Standardizing makes the gradient steps comparable across parameters.

## 2. Classification: logistic regression, trees, and SVMs

Classification predicts a category or a probability. Logistic regression learns a linear score and passes it through the sigmoid, which maps any real number into $(0, 1)$, and optimizes log loss. Thresholding the probability at `0.5` is a default, not a law: moving the threshold trades precision against recall. Multi-class classification uses softmax, which turns a vector of scores into a normalized distribution over classes.

| Model family | Decision boundary or structure | Core objective | Strength | Main failure mode |
| --- | --- | --- | --- | --- |
| Linear / logistic regression | Linear score plus link function | MSE or log loss plus L2 | Fast, interpretable, calibrated baseline | Cannot represent nonlinear interactions without features |
| Decision tree | Axis-aligned recursive partition | Gini or entropy information gain | Interpretable, mixed feature types | High variance, overfits without depth limits |
| Random forest | Ensemble of bootstrap trees with feature sampling | Average vote or mean | Stable, low variance | Less interpretable, memory per tree |
| Support vector machine | Maximum-margin hyperplane in kernel space | Hinge loss plus margin penalty | Effective in high dimensions, sparse support set | Kernel and `C` sensitivity, scaling cost on large data |
| Boosting | Sequential reweighted or residual trees | Exponential or squared-error correction | Strong bias reduction | Overfits if learning rate or tree count is mistuned |

*Table 1: Comparative summary of the classical classification families implemented in Phase 02, their decision mechanism, objective, strength, and dominant failure mode [1][2].*

Trees partition the feature space with axis-aligned splits. At each node, the algorithm considers thresholds and picks the split that reduces impurity the most. Gini impurity and entropy both measure how mixed the labels are, and information gain is the parent impurity minus the weighted child impurity. A single deep tree is unstable: a small data change can produce a very different tree. Random forests fit many trees on bootstrap samples, randomize the features considered at each split with `max_features="sqrt"`, and average or vote, which reduces variance.

SVMs find the boundary with the widest margin [4]. Hinge loss is zero for points correctly classified beyond the margin and linear for points inside or misclassified, so only the points near the boundary, the support vectors, influence the final classifier. The regularization parameter trades margin width against training errors; the code expresses it as `lambda_param = 1 / (C * len(X_train))`. Kernels compute inner products in a higher-dimensional feature space without constructing those features explicitly, which is how a linear SVM learns circular boundaries.

**Bad:**

```text
Fit a single unpruned decision tree on 200 samples, report its 100% training
accuracy, and deploy it as the final model.
```

**Good:**

```text
Limit max_depth, evaluate on a held-out split, and compare a bagged forest or
boosted ensemble that is stable across resampled data.
```

`phases/02-ml-fundamentals/03-logistic-regression/code/logistic_regression.py` defines `sigmoid(z)` with `z` clamped to `[-500, 500]`. `LogisticRegression(n_features, learning_rate)` has `predict_proba`, `predict(x, threshold=0.5)`, `compute_loss` using clamped probabilities `[1e-15, 1 - 1e-15]`, `fit`, and `accuracy`. The script generates two Gaussian clouds centered at `(2, 2)` and `(5, 5)`, shuffles them, splits 80/20, and trains. `ClassificationMetrics(y_true, y_pred)` computes `tp`, `tn`, `fp`, `fn`, `accuracy`, `precision`, `recall`, `f1`, and `print_report`. Later sections add `SoftmaxRegression(n_features, n_classes, learning_rate)` with a max-shifted `softmax`, `predict_proba`, `predict` via `probs.index(max(probs))`, and `fit`, plus a threshold sweep at `[0.3, 0.4, 0.5, 0.6, 0.7]` and a comparison showing why linear regression produces values outside `[0, 1]`.

`phases/02-ml-fundamentals/04-decision-trees/code/trees.py` implements the impurity measures `gini_impurity(labels)` and `entropy(labels)`, `information_gain(parent_labels, left_labels, right_labels, criterion="gini")`, `variance_reduction` and `_variance` for regression, and `majority_vote`. `DecisionTree(max_depth, min_samples_split, min_samples_leaf, criterion, max_features, task)` has `fit`, `predict`, recursive `_build`, `_make_leaf`, `_best_split`, `_split_data`, `_predict_one`, `print_tree`, and `feature_importances_`. `_best_split` handles `max_features="sqrt"` with `math.sqrt(self.n_features)` and integer values, and skips splits that violate `min_samples_leaf`. `RandomForest(n_trees, max_depth, min_samples_split, max_features, criterion, task)` generates bootstrap samples with `random.randint`, fits trees, aggregates votes or means, and averages `feature_importances_` across trees.

`phases/02-ml-fundamentals/05-support-vector-machines/code/svm.py` provides vector helpers `dot`, `vec_add`, `vec_sub`, `vec_scale`, `vec_norm`; kernels `linear_kernel`, `polynomial_kernel(x, z, degree=3, c=1.0)`, and `rbf_kernel(x, z, gamma=0.5)`; `hinge_loss` and `svm_objective`; and `LinearSVM(lr, lambda_param, n_epochs)` with `fit` (stochastic updates per shuffled sample), `predict`, `decision_function`, `margin_width` returning `2.0 / vec_norm(self.w)`, and `find_support_vectors`. Data generators include `generate_linear_data`, `generate_noisy_data`, and `generate_circular_data`; `compute_kernel_matrix(X, kernel_fn, **kwargs)` fills a symmetric kernel matrix. Demos compare hinge loss with logistic loss, sweep C values, inspect kernel values, show that polynomial feature augmentation helps circular data, list support vectors by margin, compare SVM and logistic regression, and relate data margin to generalization.

The tree and margin models share a common trade-off: capacity determines how much structure they can capture, and regularization or ensembling decides how much of that capacity survives contact with new data.

> [!question]- Think first: Why does an SVM with hinge loss produce a sparse model in terms of data influence, while logistic regression uses every training point?
> **Solution:** Hinge loss is exactly zero when a point's margin `y * f(x)` is at least 1, so its gradient is zero and it does not pull on the boundary. Logistic loss is never exactly zero, so every point exerts some gradient. The sparse consequence is visible in `find_support_vectors`: only points near the margin define the boundary.

## 3. Evaluation, cross-validation, and bias-variance

Evaluation exists to predict performance on data you have not seen. A single train/test split is a start, but it wastes data and is noisy. A train/validation/test split keeps hyperparameter tuning separate from final reporting. K-fold cross-validation repeats training on $k$ folds so every point serves as validation once. Stratified k-fold preserves class proportions in each fold, which matters when classes are imbalanced.

The metrics encode different costs:

$$\mathrm{Precision} = \frac{TP}{TP+FP}, \qquad \mathrm{Recall} = \frac{TP}{TP+FN}, \qquad F_1 = \frac{2\,\mathrm{Precision}\cdot\mathrm{Recall}}{\mathrm{Precision}+\mathrm{Recall}} \tag{2}$$

- $TP$ — true positives, positives predicted positive;
- $FP$ — false positives, negatives predicted positive;
- $FN$ — false negatives, positives predicted negative;
- $TN$ — true negatives, negatives predicted negative.

When a dataset has 5% positives, a model that always predicts negative achieves 95% accuracy while having zero recall and zero F1. A ROC curve sweeps decision thresholds and plots true positive rate against false positive rate, and AUC measures the area under that curve. For regression, MSE, RMSE, MAE, and R-squared describe error at different scales, and a mean baseline is necessary to interpret R-squared.

The bias-variance decomposition explains the train/test gap. Expected squared error decomposes into squared bias, variance, and irreducible noise. High bias means the model is too simple and underfits; more data will not help. High variance means the model is too sensitive to the training sample and overfits; more data helps, and regularization reduces variance at the cost of some bias. Polynomial degree sweeps and L2 sweeps show the U-shaped total error curve, and learning curves show how train and validation error change as training size grows.

**Bad:**

```text
Tune the polynomial degree and regularization alpha by looking at the test set,
then report that chosen score as the final unbiased estimate.
```

**Good:**

```text
Choose degree and alpha on a validation split or k-fold CV, then evaluate the
frozen choice once on the held-out test set.
```

`phases/02-ml-fundamentals/09-model-evaluation/code/evaluation.py` implements `train_val_test_split(X, y, train_ratio=0.6, val_ratio=0.2, seed=42)`, `kfold_split(n, k=5, seed=42)`, and `stratified_kfold_split(y, k=5, seed=42)`. `cross_validate(X, y, model_fn, k=5, metric_fn=None, stratified=False)` instantiates a fresh model per fold.

Metric functions `confusion_matrix`, `accuracy`, `precision`, `recall`, `f1_score`, `roc_curve`, `auc_roc` (trapezoid integration over sorted points), `mse`, `rmse`, `mae`, and `r_squared` are implemented from scratch. `learning_curve` varies training sizes with a fixed validation slice.

The file includes `SimpleLogistic` and `SimpleLinearRegression` models plus data generators `make_classification_data`, `make_regression_data`, and `make_imbalanced_data` (default `minority_ratio=0.05`). Its main block demonstrates all metrics, 5-fold and stratified CV, the imbalanced-data accuracy trap, regression metrics against a mean baseline, a learning curve, and a paired t-statistic comparison of two models.

`phases/02-ml-fundamentals/10-bias-variance/code/bias_variance.py` uses the target `true_function(x) = sin(1.5x) + 0.5x`. `generate_data` samples $x$ and noisy $y$; `fit_polynomial` builds the design matrix `np.column_stack([x_train ** d for d in range(degree + 1)])` and either least-squares solves or solves `(X.T @ X + penalty)` with the intercept unpenalized for ridge; `predict_polynomial` applies the weights. `bias_variance_decomposition(degrees, n_bootstrap=200, n_train=30, noise_std=0.5, n_test=100, lam=0.0)` refits across bootstrap samples, computes `bias_sq`, `variance`, `noise`, and `total_error`, and returns a dictionary by degree. `print_decomposition` and `find_optimal` summarize results. The demos sweep polynomial degrees `1..15`, sweep ridge lambdas, sweep training sizes, diagnose underfit and overfit from train/test MSE gaps, plot learning curves for degrees 1, 5, and 12, and sweep ridge alpha on degree 15.

> [!warning] Technical rigor note — accuracy thresholds and model-selection statistics
> Reporting accuracy on an imbalanced dataset can hide a model that never identifies the minority class; `make_imbalanced_data` in `evaluation.py` demonstrates an always-negative baseline with 95% accuracy and zero recall. Pair accuracy with precision, recall, F1, or AUC, and use stratified splits. For paired model comparisons, the same paired t-statistic in `evaluation.py` is only a rough screen; reporting intervals requires care because fold estimates are correlated, and the McNemar test for correlated proportions or the Wilson interval for a single proportion are the classical tools when exact hypothesis-test framing matters [7][8]. Also note that the bias-variance U-curve is the textbook regime; double descent shows that variance can fall again past the interpolation threshold in overparameterized models [3][4].

Choosing the metric before training also prevents post-hoc rationalization, because the metric defines what counts as a good model for the problem.

> [!question]- Think first: A model has a large gap between training error and validation error, and adding more training data only slightly reduces the gap. Is the problem bias or variance, and what are two interventions?
> **Solution:** A large train-validation gap with low training error indicates high variance (overfitting). Two interventions are increasing regularization strength (for example higher L2 alpha) or reducing model capacity (for example lower polynomial degree, shallower trees, or fewer features). Adding data helps but its effect is shown by the learning curve.

## 4. Ensembles: bagging, boosting, and stacking

Ensembles combine multiple models to get better predictions than any single member. Bagging trains models on bootstrap resamples and averages them, which mainly reduces variance. Random forests are bagging plus feature randomization, and the code in `trees.py` and `ensembles.py` both show the bootstrap pattern. Boosting trains models sequentially: each new model focuses on the errors the previous ensemble still makes. AdaBoost reweights examples and gives each weak learner a vote proportional to its accuracy; gradient boosting fits each new tree to the residual between the target and the current prediction, then adds it with a small learning rate.

Stacking trains several base models and learns a meta-model on their out-of-fold predictions. Using out-of-fold predictions is essential; if the meta-features came from base models evaluated on their own training data, the meta-learner would see overconfident predictions and overfit. The code builds meta-features with k folds, fits a small logistic-style meta-learner with gradient updates, then refits each base model on the full training data for inference.

**Bad:**

```text
Fit one deep decision tree, declare victory from its training score, and never
compare it with bagged or boosted variants.
```

**Good:**

```text
Compare a single tree, bagging, AdaBoost, and gradient boosting on the same
train/test split, and inspect how learning rate and number of trees interact.
```

`phases/02-ml-fundamentals/11-ensemble-methods/code/ensembles.py` implements `DecisionStump` (searches features, thresholds, and polarity under sample weights), `AdaBoostScratch(n_estimators=50)` (starts with uniform weights, computes `err` clipped to `[1e-10, 1 - 1e-10]`, `alpha = 0.5 * np.log((1 - err) / err)`, reweights with `np.exp(-alpha * y * pred)`, normalizes, and predicts with `np.sign` of the weighted sum), `TreeNode` and `SimpleRegressionTree(max_depth=3, min_samples_split=2)` (variance-reduction splits with a percentile cap on candidate thresholds), `GradientBoostingScratch(n_estimators=100, learning_rate=0.1, max_depth=3)` (initial mean prediction, residual trees, learning-rate updates), `BaggingClassifier(n_estimators=20, max_depth=5)` (bootstrap via `rng.choice(n, size=n, replace=True)`), and `StackingClassifier(base_models, meta_lr=0.1, n_folds=5)`. The demo functions compare single stumps and trees against boosted and bagged ensembles, sweep learning rates against tree counts, and optionally compare with scikit-learn `AdaBoostClassifier`, `RandomForestClassifier`, and `GradientBoostingClassifier`.

```mermaid
flowchart LR
  D["Training data"] --> B1["Bootstrap sample 1"] --> T1["Tree 1"]
  D --> B2["Bootstrap sample 2"] --> T2["Tree 2"]
  D --> B3["Bootstrap sample n"] --> T3["Tree n"]
  T1 --> A["Average or majority vote (bagging reduces variance)"]
  T2 --> A
  T3 --> A
  R["Residual y - current prediction"] --> S1["Small tree on residual"]
  S1 --> U["Add learning_rate * tree (boosting reduces bias)"]
  U --> R
```

*Figure 2: The two ensemble axes implemented in `ensembles.py`: parallel bagging on bootstrap samples reduces variance, while sequential boosting fits each tree to the residual and reduces bias.*

Run the ensembles lesson from the repository root:

```bash
python3 phases/02-ml-fundamentals/04-decision-trees/code/trees.py
python3 phases/02-ml-fundamentals/11-ensemble-methods/code/ensembles.py
```

## 5. Production ML: drift monitoring and feature stores

A model that works offline can fail in production because the world changes or because serving code computes features differently from training code. Input drift (also called covariate drift) happens when the distribution of features shifts while the relationship to the label stays the same. Concept drift happens when the relationship between features and label changes even if the input distribution looks normal. The difference matters because input monitors alone will stay quiet during concept drift.

| Drift type | What changes | What stays stable | Detector in the repo | Typical signal |
| --- | --- | --- | --- | --- |
| Covariate / input drift | $P(X)$ | $P(Y \mid X)$ | PSI, KS, chi-square on inputs | Input feature monitor alerts early |
| Concept drift | $P(Y \mid X)$ | $P(X)$ | Delayed labeled accuracy | Input monitors quiet, accuracy drops |
| Prior / label shift | $P(Y)$ | $P(X \mid Y)$ | Label distribution monitor | Class mix shifts, retrain or reweight |
| Training-serving skew | Feature computation path | Model weights | `detect_skew` on logged requests | Training and serving features disagree |

*Table 2: Comparative taxonomy of production distribution failures, the quantity that changes, the repository detector, and the observable signal each produces [6].*

Drift detection compares a reference distribution with a current window. Population stability index (PSI) bins both distributions using quantile edges from the reference and sums $(a - e) \ln(a / e)$, which is small when the distributions match and large when they differ. The Kolmogorov-Smirnov statistic measures the maximum gap between empirical CDFs and has a p-value from the large-sample Kolmogorov distribution. Categorical features use a chi-square test with Cramér's V as an association-strength measure. Alerts should require both statistical significance and a streak across windows; otherwise normal sampling noise triggers pages.

Feature stores solve training-serving skew. A registry versions feature definitions and records their owner and default. A backfill computes historical rows for snapshot days. The critical join is point-in-time: when building a training row for label day `d`, use the most recent feature snapshot at or before `d`, and optionally enforce a TTL so stale rows are dropped. A naive "latest snapshot" join leaks future information into training, inflating offline accuracy that collapses on day `d + 1`. At serving time, an online store holds the latest materialized row for an entity, checks TTL, and falls back to defaults when expired. A skew check compares the logged serving features against a point-in-time training join for the same requests and flags mismatches above tolerance.

**Bad:**

```text
Join every training label to the newest feature snapshot for that entity,
ignore TTL, and compute features again in a separate serving code path.
```

**Good:**

```text
Join labels to feature snapshots at or before the label day with a TTL, serve
from the same registry definitions through an online store, and run detect_skew
on logged requests.
```

`phases/02-ml-fundamentals/20-model-monitoring-and-drift/code/main.py` builds the drift pipeline from scratch. `quantile_edges(reference, bins=10)` picks reference quantiles; `bin_fractions(values, edges)` bins with `bisect.bisect_right`; `psi_from_fractions(expected, actual, eps=1e-4)` floors fractions at `eps` to avoid log of zero. `ks_statistic(sample_a, sample_b)` walks both sorted samples and tracks the maximum CDF gap; `ks_pvalue(d, n, m)` uses the effective sample size and a truncated Kolmogorov series. `_gamma_p_series` and `_gamma_q_fraction` support `chi2_sf(x, dof)`, which powers `chi_square_test(reference_counts, current_counts)` returning a `ChiSquareResult(statistic, dof, p_value, cramers_v)`.

The monitoring state object is `DriftMonitor(reference, numeric, categorical, bins=10)`, which precomputes edges and expected fractions. `SlidingWindow(size)` wraps a `collections.deque(maxlen=size)` and exposes `add`, `full`, and `column`. `AlertPolicy(n_tests, family_alpha=0.01, psi_warn=0.10, psi_drift=0.25, ks_drift=0.10, min_cramers_v=0.10, patience=2)` computes a Bonferroni-style per-test `alpha = family_alpha / n_tests`, classifies a feature as `drift`, `warn`, or `ok` in `level`, and tracks streak counts in `update`. `SEGMENTS` and `make_stream` inject a covariate drift between indices 3000 and 5000, a normal segment from 5000 to 6500, and a concept drift from 6500.

`run_monitoring` uses the first 2000 events as reference, fits a simple amount threshold with `fit_threshold`, slides a 500-event window with step 250, and calls `labeled_accuracy` with a 500-event label delay. `first_alert` finds the first alert for a named monitor after a given index. The printed summary shows the input monitor catching covariate drift and the delayed accuracy monitor catching concept drift while the input monitors stay quiet.

`phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/code/main.py` builds the feature store. `Event(entity, day, amount)`, `FeatureDefinition`, `FeatureRegistry`, `FeatureRow`, `LabelRow`, and `JoinedRow` are frozen dataclasses. `FeatureDefinition.compute(events, as_of)` filters events with `day <= as_of`, applies `window_days` as `day > as_of - window_days`, and supports aggregates `"count"`, `"sum"`, and `"days_since_last"`. `FeatureRegistry.register` raises if an existing `(name, version)` definition differs, forcing a version bump; `get` returns the latest version by default; `resolve` parses `name@version`; `compute` and `fill_defaults` share definitions across training and serving.

The data pipeline functions are `group_events`, `backfill(registry, names, events, days)`, `point_in_time_join(labels, rows, ttl_days=None)` using `bisect.bisect_right(days, label.day) - 1`, and `naive_latest_join(labels, rows)`. `OnlineStore(ttl_days)` implements `write`, `read(entity, now)` (returning `None` if the row is in the future or older than TTL), and `age`. `materialize(rows, store, up_to_day)`, `training_features`, `serving_features`, `log_serving_requests`, and `legacy_serving_features` model the two paths. `SkewReport` and `detect_skew(training, serving, features, tolerance=1e-6, max_mismatch_rate=0.01)` require identical request keys and report mismatch rate, mean absolute difference, and a flag. `build_registry` registers `purchases_30d` (count, 30 days), `spend_30d` (sum, 30 days), and `days_since_last_purchase` (default `365.0`); `make_events`, `make_labels`, `fit_idle_rule`, and `rule_accuracy` drive a churn-style demo with weekly snapshots and a 10-day TTL.

```mermaid
flowchart LR
  R["Reference window (first 2000 events)"] --> M["DriftMonitor: quantile edges and expected fractions"]
  W["SlidingWindow (500 events, step 250)"] --> M
  M --> P["PSI and KS for numeric; chi-square and Cramer's V for categorical"]
  P --> A["AlertPolicy: Bonferroni alpha and patience streak"]
  L["Labeled accuracy (labels delayed 500 events)"] --> A
  A --> O["WindowRow: metrics, levels, alert events"]
  O --> C["Compare covariate drift alert with delayed accuracy alert"]
```

*Figure 3: The drift-monitoring pipeline in `20-model-monitoring-and-drift/code/main.py`, showing how input monitors catch covariate drift while delayed labeled accuracy is required to catch concept drift.*

> [!question]- Think first: Why does `naive_latest_join` inflate offline accuracy compared with `point_in_time_join`, and why does that lead to a production drop?
> **Solution:** `naive_latest_join` attaches the newest snapshot for each entity to every label, so labels from day 100 receive feature values computed on a later day, effectively leaking future events into training. `fit_idle_rule` learns a threshold tuned to leaked information, which then performs worse on genuinely new labels from a later day. Point-in-time joining uses `bisect_right` to select the latest snapshot at or before the label day and enforces the TTL, matching what serving can actually know.

## Build and experiment task

Make point-in-time leakage visible and fix it, then verify the skew detector.

1. Run the two production lessons to see the baseline behavior:

   ```bash
   python3 phases/02-ml-fundamentals/20-model-monitoring-and-drift/code/main.py
   python3 phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/code/main.py
   ```

2. In `phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/code/main.py`, locate the line where `detect_skew` compares `training_view` and `store_log`. Change the training view to use `naive_latest_join` for the logged requests instead of `point_in_time_join`, then rerun.

3. Record how the mismatch rate for at least one feature changes, and explain which feature is most affected and why.

4. Restore the point-in-time join, and then modify `TTL_DAYS` from `10` to `3`. Rerun and note how the skew report and the online store expiry behavior change.

5. Add one assertion or print that confirms the logged request keys in `training_view` and `store_log` are identical, matching the `set(training) != set(serving)` guard in `detect_skew`.

**Verification criteria:** The default run shows the naive join using future snapshots and lower later-day accuracy than the point-in-time join; your naive-training skew test flags at least one feature with mismatches; after reducing `TTL_DAYS`, the online store reports more expired rows and defaults; and the script exits 0.

## Key takeaways

- Linear regression, logistic regression, and softmax regression are linear scores with different output links and losses; scaling inputs makes gradient descent well-behaved.
- Trees split on maximum information gain, but single trees are unstable; random forests reduce variance through bootstrap resampling and feature randomization.
- SVMs maximize margin with hinge loss; only support vectors define the boundary, and kernels enable nonlinear boundaries without explicit feature expansion.
- Evaluation needs honest splits, stratified k-fold for imbalanced classes, and metrics that expose the real costs instead of relying on accuracy alone.
- Bias-variance decomposition explains underfitting and overfitting; regularization reduces variance, while more data helps variance but not high bias.
- Bagging reduces variance, boosting reduces bias, and stacking learns from out-of-fold base predictions.
- Drift monitoring must separate input drift from concept drift, which requires outcome metrics with delayed labels, and alert logic needs patience streaks to suppress noise.
- Feature stores prevent training-serving skew through versioned definitions, point-in-time joins, TTL-aware online stores, and explicit skew checks.

## Chapter exam

Pass bar: answer at least 6 of 8 correctly before moving on. Revisit [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] if you miss more than two.

### Question 1

In `linear_regression.py`, what happens to the weight update if features are unscaled and the learning rate is chosen for a small feature?

> [!success]- Show solution
> **Answer:** A large-scale feature produces a much larger gradient than a small-scale feature, so with a learning rate small enough to be stable for the large feature, the small feature learns very slowly. Either the large feature overwhelms the loss surface or convergence appears stalled.
>
> **Why:** Gradient magnitude scales with feature magnitude; standardized features put all parameters on comparable footing.

### Question 2

Why does logistic regression clamp probabilities to `[1e-15, 1 - 1e-15]` inside `compute_loss`, and why does `SoftmaxRegression.softmax` subtract `max_score` before taking `math.exp`?

> [!success]- Show solution
> **Answer:** Clamping prevents `math.log(0)` when a prediction saturates at 0 or 1, which would produce negative infinity and poison the average loss. Subtracting `max_score` keeps exponents at or below zero, preventing overflow while leaving the softmax ratios unchanged.
>
> **Why:** Both are numerical-stability guards for the logarithmic and exponential parts of the cross-entropy loss.

### Question 3

In `trees.py`, why does `_best_split` consider thresholds as midpoints `(values[i] + values[i + 1]) / 2.0` rather than every raw feature value?

> [!success]- Show solution
> **Answer:** Between two consecutive sorted unique values, any threshold produces the same partition. Testing the midpoint is sufficient and halves the candidate set, while still finding the optimal split.
>
> **Why:** Axis-aligned splits only depend on which points fall left and right; the midpoint represents that partition with a clean floating-point boundary.

### Question 4

An SVM is trained with a very small `C` value on noisy data. What should happen to margin width, training accuracy, and support vector count, and why?

> [!success]- Show solution
> **Answer:** Small `C` means a large `lambda_param`, which penalizes large weights more strongly. The margin `2 / ||w||` becomes wider, training accuracy may drop, and more points often end up inside the margin as support vectors because the model tolerates more violations.
>
> **Why:** The regularization trade-off in `demo_c_parameter` sets `lambda_param = 1.0 / (c * len(X_train))`, so smaller `C` shifts emphasis from fitting errors to margin width.

### Question 5

In `evaluation.py`, `make_imbalanced_data` produces roughly 5% positives. Why does the always-negative baseline have high accuracy but zero F1?

> [!success]- Show solution
> **Answer:** Accuracy is the share of all predictions that are correct, so predicting negative for everyone matches about 95% of labels. Precision and recall are both zero because no positive was predicted, making F1 `2 * p * r / (p + r)` equal to zero.
>
> **Why:** Accuracy weights both classes by their frequency, while F1 focuses on minority-class correctness.

### Question 6

In `bias_variance.py`, `demo_data_size_effect` fixes degree 5 and increases `n_train`. What happens to bias, variance, and total error, and when would adding data not help?

> [!success]- Show solution
> **Answer:** Variance decreases as training set size grows, bias stays roughly fixed, and total error decreases toward the bias plus noise floor. Adding data will not help when the model has high bias, such as degree 1 on a curved target, because the dominant error comes from lack of capacity.
>
> **Why:** The learning-curve demos show the degree-1 curves converging to a high error with a small gap, whereas higher-degree curves benefit from more data.

### Question 7

In `ensembles.py`, why does `AdaBoostScratch` clip the weighted error to `[1e-10, 1 - 1e-10]` before computing `alpha`?

> [!success]- Show solution
> **Answer:** If a stump classifies perfectly, `err` is zero and `np.log((1 - err) / err)` would be infinite; if it is always wrong, `err` is one and the log is negative infinity. Clipping keeps `alpha` finite and the weight updates numerically valid.
>
> **Why:** Perfect or totally inverted stumps are possible on small or separable datasets, so the boosting update must be bounded.

### Question 8

During an incident, PSI for an input feature stays below the warning threshold, yet accuracy has dropped sharply. What drift type is most likely, and where in `phases/02-ml-fundamentals/20-model-monitoring-and-drift/code/main.py` is that scenario modeled?

> [!success]- Show solution
> **Answer:** Concept drift is the likely cause: the relationship between features and labels changed while the input distribution stayed similar. `SEGMENTS` models it from index 6500, and `run_monitoring` detects it through the delayed `labeled_accuracy` check rather than the input monitors.
>
> **Why:** Input monitors compare feature distributions against a reference and cannot see a changed conditional relationship without labels; accuracy needs the 500-event label delay to arrive.

## References

[1] Deisenroth, M. P., Faisal, A. A., & Ong, C. S. (2020). *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. — Primary theory companion for linear regression, classification, PCA, GMM/EM, and support vector machines.

[2] Cortes, C., & Vapnik, V. (1995). *Support-Vector Networks.* Machine Learning, 20(3), 273–297. DOI: 10.1007/BF00994018. — Introduces the maximum-margin classifier and support-vector formulation implemented in `svm.py`.

[3] Belkin, M., Hsu, D., Ma, S., & Srebro, N. (2018). *Reconciling modern machine learning practice and the bias-variance trade-off.* arXiv:1812.11118. https://arxiv.org/abs/1812.11118 — Explains double descent and why the classical U-curve is not the whole generalization story.

[4] Nakkiran, P., Kaplun, G., Bansal, Y., et al. (2019). *Deep Double Descent: Where Bigger Models and More Data Hurt.* arXiv:1912.02292. https://arxiv.org/abs/1912.02292 — Empirical study of double descent across model size, data size, and training time.

[5] Robertson, S., & Zaragoza, H. (2009). *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389. — Reference for probabilistic ranking and evaluation metrics used in retrieval lessons later in the track.

[6] Huyen, C. (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media, ISBN 978-1-098-16630-4. — Engineering context for offline evaluation, drift monitoring, and production data pipelines.

[7] McNemar, Q. (1947). *Note on the sampling error of the difference between correlated proportions or percentages.* Psychometrika, 12(2), 153–157. — Classical paired test for comparing two classifiers on the same test set.

[8] Wilson, E. B. (1927). *Probable Inference, the Law of Succession, and Statistical Inference.* JASA, 22(158), 209–212. — Score interval for a proportion, used for confidence intervals on accuracy and error rates.

---

**Next chapter:** Continue to [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|01 — Deep learning core and autograd]], where the linear models from this chapter become layered networks trained by backpropagation.
