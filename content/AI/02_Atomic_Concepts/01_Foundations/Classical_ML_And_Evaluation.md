---
type: concept
domain: AI
level: fundamentals
status: consolidated
sources:
  - "AI Engineering from Scratch, Phase 02 — ML Fundamentals (lessons 02–21)"
  - "Hastie, Tibshirani, and Friedman, The Elements of Statistical Learning (2nd ed.)"
  - "James, Witten, Hastie, and Tibshirani, An Introduction to Statistical Learning (2nd ed.)"
  - "Chip Huyen, Designing Machine Learning Systems (O'Reilly Media, 2022)"
  - "Fawcett (2006) — An Introduction to ROC Analysis"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]"
tags:
  - ai
  - ai-engineering
  - machine-learning
  - classical-ml
  - evaluation
  - mlops
  - drift
created: 2026-12-22
updated: 2026-12-22
---

# Classical ML and Evaluation

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#01 — Foundations and core models|01 — Foundations and core models]]

**In one sentence:** Classical machine learning turns mathematics into decision systems through linear and probabilistic models, trees, margins, nearest neighbors, and ensembles, and those same models still carry most production AI on tabular data when paired with rigorous evaluation and reliable feature pipelines.

**If you remember only one thing:** A model is only as good as the evaluation that measures it and the data pipeline that feeds it; split data honestly, choose metrics that match the costs, prevent future information from leaking into training, and monitor drift and feature consistency after deployment.

## 1. Intuition and mental model

Classical machine learning starts from a simple contract: learn a mapping from input features $x$ to an output $y$ using labeled examples, then generalize to unseen inputs. The learning problem splits into two broad families.

**Supervised learning** has labels for every training example and learns either a continuous value (**regression**) or a category/probability (**classification**). **Unsupervised learning** has no labels and looks for structure such as clusters, low-dimensional manifolds, or anomalies. **Self-supervised learning** sits between them: labels are derived automatically from the input itself, as in next-token prediction.

The everyday mental model is a diagnosis workflow. A linear model asks "what weighted score separates these cases, and how confident is that score?" A tree asks a sequence of yes/no questions that split the population into purer buckets. An SVM asks "what is the widest street between the classes, and which borderline cases sit on its edge?" A k-NN classifier asks "who are the k most similar past cases, and how did they turn out?" An ensemble asks "can a committee of imperfect voters beat any one voter?"

Evaluation is the discipline of estimating how that decision system behaves on data it has not seen, and production ML is the discipline of keeping the distribution of that data consistent with what training assumed.

## 2. Internal mechanics (deep dive)

### 2.1 Taxonomy of learning problems

| Family | Labels | Typical tasks | Representative models in this note |
| --- | --- | --- | --- |
| Supervised regression | Continuous target | Price prediction, demand forecasting, latency estimates | Linear regression, ridge, regression trees, gradient-boosted trees |
| Supervised classification | Discrete class or probability | Fraud detection, spam, churn, triage routing | Logistic regression, decision trees, SVMs, k-NN, random forests, boosting |
| Unsupervised | None | Clustering, dimensionality reduction, anomaly detection | k-means, PCA, isolation forests, autoencoders |
| Self-supervised | Labels derived from inputs | Next-token prediction, masked-token prediction, contrastive pretraining | Transformer and embedding models |
| Reinforcement learning | Delayed reward from environment | Sequential control, planning, alignment post-training | See [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] |

The practical boundary is not the algorithm but the availability of labels and the cost of mistakes. Self-supervision makes raw text cheap to exploit at scale, while supervised tabular problems with expensive labels continue to favor classical models and careful feature engineering.

### 2.2 Linear and logistic regression

Regression predicts a continuous number from features. For one feature, fitting a line $y = wx + b$ under mean squared error has a closed-form slope:

$$
w = \frac{\text{Cov}(x, y)}{\text{Var}(x)} = \frac{\sum_i (x_i - \bar{x})(y_i - \bar{y})}{\sum_i (x_i - \bar{x})^2}, \qquad b = \bar{y} - w\bar{x}.
$$

Gradient descent reaches the same solution iteratively. Each point contributes a residual `pred - actual`; a positive residual lowers the weight and a negative residual raises it. For multiple features, the cost is $J = \frac{1}{n}\sum_i (w \cdot x_i + b - y_i)^2$ with gradients $\frac{\partial J}{\partial w} = \frac{2}{n}\sum_i (\text{pred}_i - y_i) x_i$ and $\frac{\partial J}{\partial b} = \frac{2}{n}\sum_i (\text{pred}_i - y_i)$.

Feature scaling matters. A feature in the thousands dominates one in tenths, creating a narrow curved valley where a single learning rate is unstable for one dimension and too slow for another. Standardizing features (and often the target) puts gradient steps on comparable footing.

Adding polynomial features lets a linear model fit a curved relationship. Adding an L2 penalty gives ridge regression:

$$
J_{\text{ridge}} = \frac{1}{n}\sum_i (w \cdot x_i + b - y_i)^2 + \alpha \sum_j w_j^2,
$$

with weight gradient receiving an extra $2\alpha w_j$. This is equivalent to a Gaussian MAP prior pulling weights toward zero; the intercept is normally left unpenalized.

**Bad:**

```text
Train gradient descent on raw house features where size is 500-3000 square feet
and bedroom count is 1-5, then blame the optimizer when it does not converge.
```

**Good:**

```text
Standardize features and target first, then compare plain and ridge regression
on the same scaled data.
```

Logistic regression converts a linear score into a class probability through the sigmoid $\sigma(z) = 1 / (1 + e^{-z})$ and optimizes binary cross-entropy (log loss). Thresholding at `0.5` is a default, not a law; moving the threshold trades precision against recall. Multinomial logistic regression uses softmax over class scores. Numerically stable implementations clamp raw scores (for example to `[-500, 500]` before exponentiation) and clamp probabilities inside the log to `[1e-15, 1 - 1e-15]`, or compute the loss from logits directly.

A linear regression fit to a binary target can output values outside `[0, 1]`, which is why classification uses a link function with the right range.

> [!question]- Think first: Why standardize both `X` and `y` before fitting multiple linear regression, and what symptom appears without it?
> **Solution:** Features with wildly different units create an ill-conditioned loss surface, so a single learning rate updates large-scale parameters far more than small-scale ones and convergence is slow or unstable. Standardizing makes gradient steps comparable across parameters.

### 2.3 Trees, SVMs, and k-NN

**Decision trees** partition the feature space with axis-aligned splits. At each node the algorithm considers candidate thresholds and picks the split that reduces impurity the most. Gini impurity is $1 - \sum_k p_k^2$, entropy is $-\sum_k p_k \log p_k$, and information gain is parent impurity minus the weighted child impurity. For regression trees, variance reduction plays the same role. Midpoint thresholds between consecutive sorted values represent every distinct partition, so testing midpoints is sufficient. A single deep tree is unstable: a small data change can produce a very different tree. Constraints such as `max_depth`, `min_samples_split`, and `min_samples_leaf` control capacity.

**Support vector machines** find the boundary with the widest margin. The linear soft-margin objective trades hinge loss against weight norm:

$$
\min_{w,b} \; \lambda \lVert w \rVert^2 + \frac{1}{n}\sum_i \max\left(0, 1 - y_i (w \cdot x_i + b)\right).
$$

Hinge loss is zero for points correctly classified beyond the margin and linear for points inside or misclassified, so only points near the boundary, the support vectors, influence the final classifier. Margin width is $2 / \lVert w \rVert$. The regularization parameter $C$ controls the trade-off: larger $C$ penalizes training errors more strongly (narrower margin, fewer violations), while smaller $C$ widens the margin and tolerates more violations.

The from-scratch implementation expresses this as `lambda_param = 1 / (C * len(X_train))`, so small $C$ means large `lambda_param`. Kernels compute inner products in a higher-dimensional feature space without constructing those features explicitly: polynomial and RBF kernels let a linear SVM learn curved boundaries. Logistic regression uses every training point's gradient; hinge loss is exactly zero for well-classified points, which creates sparse data influence.

**k-Nearest Neighbors** predicts by finding the $k$ closest training points under a distance metric and voting (classification) or averaging (regression). It is non-parametric and lazy: no training cost, expensive prediction, and sensitive to feature scaling, irrelevant dimensions, and the choice of $k$. Small $k$ has low bias and high variance; large $k$ has higher bias and lower variance. Standardizing features and choosing $k$ by cross-validation are mandatory defaults.

> [!warning] Technical rigor note: `C` and `lambda` conventions differ across libraries
> The relationship `lambda = 1 / (C * n)` is specific to this from-scratch demo objective. Libraries such as scikit-learn parameterize `C` directly as the inverse regularization strength on a slightly different average-loss objective, so the numeric value of `C` is not portable across implementations. Likewise, the from-scratch `gamma=0.5` RBF fixture is a teaching default, not a universal tuning value. Always check the library's objective and scale hyperparameters on validation data.

The shared trade-off across trees, margins, and neighbors is capacity versus stability: how much structure a model can capture versus how much of that structure survives contact with new data. It also explains why hinge loss produces a sparse model in terms of data influence: hinge loss is exactly zero when a point's margin $y f(x)$ is at least 1, so well-classified points do not pull on the boundary, while logistic loss never reaches exactly zero and every point contributes a small gradient.

### 2.4 Ensembles: bagging, boosting, and stacking

Ensembles combine multiple models to get better predictions than any single member. **Bagging** trains models on bootstrap resamples of the training set and averages or votes, which mainly reduces variance. **Random forests** are bagging plus feature randomization at each split (`max_features="sqrt"` for classification is a common default), which decorrelates trees further. Bootstrap sampling draws $n$ rows with replacement; roughly 63.2% of distinct rows appear in a bootstrap sample and the rest are out-of-bag.

**Boosting** trains models sequentially, each new model focusing on the errors the previous ensemble still makes, which mainly reduces bias. AdaBoost reweights examples and gives each weak learner a vote proportional to its accuracy:

$$
\alpha = \frac{1}{2}\ln\frac{1 - \text{err}}{\text{err}}, \qquad w_i \leftarrow w_i \exp(-\alpha y_i \hat{y}_i),
$$

with the weighted error clipped to `[1e-10, 1 - 1e-10]` so perfect or inverted stumps do not produce infinite weights. Gradient boosting fits each new tree to the residual between target and current prediction and adds it scaled by a small learning rate $\eta$:

$$
F_m(x) = F_{m-1}(x) + \eta \, h_m(x), \quad h_m \approx \text{residual}.
$$

Learning rate and number of estimators interact: lower learning rate usually requires more trees. **Stacking** trains several base models and learns a meta-model on their out-of-fold predictions. Out-of-fold predictions are essential; if meta-features come from base models evaluated on their own training rows, the meta-learner sees overconfident predictions and overfits. After generating out-of-fold meta-features with k folds, refit each base model on the full training data for inference.

```mermaid
flowchart LR
  D["Training data"] --> B1["Bootstrap sample 1"] --> T1["Tree 1"]
  D --> B2["Bootstrap sample 2"] --> T2["Tree 2"]
  D --> B3["Bootstrap sample n"] --> T3["Tree n"]
  T1 --> A["Average or majority vote (bagging reduces variance)"]
  T2 --> A
  T3 --> A
  R["Residual y minus current prediction"] --> S1["Small tree on residual"]
  S1 --> U["Add learning_rate times tree (boosting reduces bias)"]
  U --> R
```

**Bad:**

```text
Fit one deep decision tree, report its training accuracy as the result,
and never compare it with bagged or boosted variants.
```

**Good:**

```text
Tune tree depth on a validation split, then compare a single tree, random
forest, AdaBoost, and gradient boosting on the same held-out split.
```

### 2.5 Evaluation, cross-validation, and leakage prevention

Evaluation exists to predict performance on data you have not seen. A single train/test split is a start but wastes data and is noisy. A train/validation/test split keeps hyperparameter tuning separate from final reporting. K-fold cross-validation retrains on $k$ folds so every point serves as validation once and the metric is averaged.

Stratified k-fold preserves class proportions in each fold, which matters for imbalanced classes. For time series and temporal data, random k-fold leaks the future; use forward-chaining or time-ordered splits, and place every preprocessing step (scaling, imputation, feature selection, target encoding) inside the training fold only.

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

Classification metrics encode different costs. Let TP, TN, FP, FN be counts at a chosen threshold:

- Accuracy $= (TP + TN) / (TP + TN + FP + FN)$, misleading on imbalanced data.
- Precision $= TP / (TP + FP)$, the fraction of positive predictions that are correct.
- Recall (sensitivity, TPR) $= TP / (TP + FN)$, the fraction of actual positives found.
- F1 $= 2 \cdot \text{Precision} \cdot \text{Recall} / (\text{Precision} + \text{Recall})$, the harmonic mean.
- Specificity (TNR) $= TN / (TN + FP)$; false positive rate $= 1 - \text{TNR}$.
- ROC curve plots TPR against FPR across thresholds; ROC-AUC is the probability that a randomly chosen positive scores higher than a randomly chosen negative.
- PR curve plots precision against recall across thresholds; PR-AUC summarizes performance on the positive class and is more informative than ROC-AUC when positives are rare.
- Average precision is the step-wise precision-recall area used in retrieval; see [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]].

Regression metrics are MSE, RMSE, MAE, and $R^2 = 1 - \text{SSE}/\text{SST}$. A mean baseline is necessary to interpret $R^2$; $R^2 = 0$ means no better than predicting the mean.

> [!warning] Technical rigor note: ROC-AUC looks optimistic on imbalanced data
> ROC-AUC stays high when negatives dominate because the false positive rate has a huge denominator; a model can look strong on ROC-AUC while performing poorly on the minority class. Report PR-AUC, precision, recall, and F1 at the operating threshold alongside ROC-AUC, and use stratified splits. Also remember that accuracy on a 5% positive dataset is 95% for an always-negative model that has zero recall and zero F1.

Metric choice and split design therefore belong in the problem statement before any model is trained.

> [!question]- Think first: A model has low training error and a large train-validation gap, and adding more training data only slightly reduces that gap. Is the problem bias or variance, and what are two interventions?
> **Solution:** A large gap with low training error indicates high variance (overfitting). Interventions include stronger regularization (higher L2 alpha) and reduced model capacity (lower polynomial degree, shallower trees, fewer features). More data would reduce variance, but the learning curve shows how slowly.

### 2.6 Bias-variance tradeoff

Expected squared error for a new input decomposes as:

$$
\mathbb{E}[(y - \hat{f}(x))^2] = \text{Bias}^2 + \text{Variance} + \sigma^2.
$$

Bias is systematic error from wrong assumptions; variance is sensitivity to the particular training sample; noise is irreducible. High bias means the model is too simple and underfits: training and validation errors are both high and close together, and more data does not help. High variance means the model is too sensitive and overfits: training error is low and validation error is much higher, and more data, regularization, or ensembling helps.

Polynomial degree sweeps and L2 sweeps produce the classic U-shaped total error curve: as capacity increases, bias falls and variance rises. Learning curves plot train and validation error against training set size; the gap shrinking with more data diagnoses variance, while curves converging to a high floor diagnose bias.

### 2.7 Feature stores, point-in-time joins, and training-serving skew

A model that works offline can fail in production because serving code computes features differently from training code (**training-serving skew**). A feature store prevents this by centralizing versioned feature definitions:

- A **registry** versions feature definitions and records owner, computation logic, and default value. Registering a changed definition under the same `(name, version)` should raise an error and force a version bump.
- A **backfill** computes historical feature snapshots for past entity-days.
- An **offline store** holds historical snapshots for training; an **online store** holds the latest materialized row per entity for low-latency serving.
- The critical join is **point-in-time**: when building a training row for label day $d$, use the most recent feature snapshot at or before $d$ (for example with `bisect_right`, index of the last snapshot with day $\le d$). Optionally enforce a **TTL** so stale rows beyond the limit are dropped or replaced by defaults.
- At serving time, the online store checks TTL and falls back to defaults when expired.
- A **skew check** compares logged serving features against a point-in-time training join for the same request keys and flags mismatches above a tolerance (for example mismatch rate > 1% or mean absolute difference > tolerance).

A naive "latest snapshot" join leaks future information into training: labels from day 100 receive feature values computed later, so offline accuracy is inflated and performance collapses the next day.

**Bad:**

```text
Join every training label to the newest feature snapshot for that entity,
ignore TTL, and compute features again in a separate serving code path.
```

**Good:**

```text
Join labels to feature snapshots at or before the label day with a TTL, serve
from the same registry definitions through an online store, and run skew
checks on logged requests.
```

A naive latest-snapshot join inflates offline accuracy for exactly this reason: it attaches the newest snapshot to every label, so earlier labels see future events and the model learns thresholds tuned to leaked information. On genuinely new labels after day $d$, those future clues do not exist, so performance drops. Point-in-time joining selects the latest snapshot at or before the label day and enforces TTL, matching what serving can know.

### 2.8 Data drift, monitoring, and alerting

Production data changes. **Input drift (covariate drift)** shifts the distribution of features while the feature-label relationship stays the same. **Concept drift** changes the relationship between features and labels even when the input distribution looks normal. Input monitors alone stay quiet during concept drift, so outcome monitoring with delayed labels is required.

Drift detection compares a reference window with a sliding current window:

- **Population stability index (PSI)** bins both distributions using quantile edges from the reference and sums $(a - e)\ln(a / e)$, flooring fractions at a small epsilon to avoid log of zero. Common heuristics: below 0.10 stable, 0.10–0.25 warning, above 0.25 drift.
- **Kolmogorov-Smirnov (KS)** statistic is the maximum gap between empirical CDFs, with a large-sample p-value.
- **Chi-square test** with Cramér's $V$ handles categorical features; Cramér's $V$ measures association strength.
- **Alert policy**: multiple simultaneous tests inflate false alarms, so apply a Bonferroni-style per-test alpha (`family_alpha / n_tests`), require both statistical significance and a streak across consecutive windows (`patience`), and separate warning from drift levels.

A typical pipeline uses a reference window (for example the first 2,000 events), a sliding window (for example 500 events stepped by 250), input monitors for features, and a delayed accuracy monitor for labels (for example a 500-event label delay). Covariate drift triggers the input monitor; concept drift is caught only by the delayed accuracy monitor.

```mermaid
flowchart LR
  R["Reference window (first events)"] --> M["DriftMonitor: quantile edges and expected fractions"]
  W["SlidingWindow (500 events, step 250)"] --> M
  M --> P["PSI and KS for numeric; chi-square and Cramer's V for categorical"]
  P --> A["AlertPolicy: Bonferroni alpha and patience streak"]
  L["Labeled accuracy (labels delayed)"] --> A
  A --> O["Window metrics, levels, alert events"]
  O --> C["Compare covariate drift alert with delayed accuracy alert"]
```

> [!warning] Technical rigor note: drift thresholds and test choices are heuristics, not laws
> PSI warning/drift cutoffs around 0.10 and 0.25, KS drift cutoffs around 0.10, and minimum Cramér's $V$ values are starting heuristics that depend on sample size, bin count, and business cost; small windows make KS and chi-square noisy. KS and PSI detect distribution shifts but not label-relationship changes, and delayed labels mean concept drift is detected late by construction. Calibrate thresholds against labeled incidents and combine statistical significance with patience streaks.

Separating input monitors from outcome monitors makes both failure modes observable.

> [!question]- Think first: During an incident, PSI for every input feature stays below the warning threshold, yet accuracy drops sharply. What drift type is most likely?
> **Solution:** Concept drift: the relationship between features and labels changed while the input distribution stayed similar. Input monitors compare feature distributions against a reference and cannot see a changed conditional relationship without labels, so only the delayed accuracy monitor catches it.

## 3. Cross-domain connections

- **Drift and desired state:** [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|Terraform State Surgery, Refactoring, Import, and Drift]] detects divergence between intended and observed state; production drift monitoring applies the same reference-versus-current comparison to distributions and outcomes.
- **Metrics and alerting:** [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] supplies the alerting and threshold patterns reused by drift policies such as Bonferroni-corrected per-test alpha and patience streaks.
- **Observability pipelines:** [[Self-Hosting/06_Observability_Monitoring_and_Alerting|Observability, Monitoring, and Alerting]] covers metric collection and alert routing; model monitoring feeds the same dashboards and escalation channels with PSI, KS, and delayed accuracy metrics.
- **Search scoring:** [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture, Indexing, and SPL Essentials]] ranks documents with weighted term scoring, the classical foundation behind the precision/recall and ranking metrics used for retrieval and recommendation systems.
- **Statistical decisions under uncertainty:** [[Core Knowledge/High Availability/01_HA_Fundamentals|High Availability Fundamentals]] reasons about correlated failures and redundancy; ensemble methods apply the same principle of combining imperfect components to reduce variance.

## 4. Common traps and troubleshooting

- **Accuracy trap on imbalanced data.** Symptom: 95%+ accuracy with zero minority detection. Fix: report precision, recall, F1, PR-AUC, and per-class confusion matrices; use stratified splits and class weights or resampling.
- **Test-set leakage.** Symptom: offline metrics far above production. Causes: tuning on test, fitting scalers or encoders before splitting, random splits on time-ordered data, target leakage in features. Fix: single held-out test touched once, pipeline-scoped preprocessing, time-aware splits.
- **Point-in-time leakage.** Symptom: training accuracy high but next-day accuracy drops. Cause: joining label rows to future snapshots. Fix: point-in-time join with `bisect_right` and TTL enforcement.
- **Training-serving skew.** Symptom: online predictions degrade despite clean offline metrics. Cause: two feature implementations or stale online rows. Fix: shared registry definitions, online TTL and defaults, logged-request skew checks.
- **Unstable single tree or overfit boosting.** Symptom: perfect train score, poor validation; or validation error rising with more boosting rounds. Fix: prune depth/min_samples_leaf, switch to bagged forest, use early stopping on validation and lower learning rate for boosting.
- **Threshold chosen by default.** Symptom: good ROC-AUC but unusable business outcomes. Fix: pick the threshold from precision/recall/cost analysis on validation data and monitor it.
- **Feature-scale blindness.** Symptom: k-NN or gradient-based linear models ignoring a small-scale feature. Fix: standardize or normalize features and verify distance metrics.
- **Alert fatigue or late drift detection.** Symptom: pages from normal sampling noise, or undetected concept drift. Fix: Bonferroni alpha, patience streaks, separate input and outcome monitors with delayed labels.

**Bad:**

```text
Report "the model has 97% accuracy" on a 3%-positive dataset without
precision, recall, PR-AUC, or a confusion matrix.
```

**Good:**

```text
Report confusion matrix, precision, recall, F1, and PR-AUC at the chosen
threshold on a held-out split, plus per-cohort error analysis.
```

## 5. Expert judgment (when to use and when not to)

| Model / technique | Best when | Weak when |
| --- | --- | --- |
| Linear / logistic regression | Interpretability, calibrated baselines, linear or near-linear signal, small data | Strong nonlinear interactions or high-order feature crosses |
| Ridge / L2 regularization | Many correlated features, unstable coefficients | True sparsity needed (use L1 / elastic net instead) |
| Decision tree (shallow) | Fast interpretable rules, mixed feature types | High accuracy alone; single deep trees are unstable |
| Random forest | Tabular data with noise, strong default baseline, robust to scaling | Very high-dimensional sparse text; latency-constrained tiny models |
| Gradient boosting (GBDT) | Tabular accuracy leader, mixed types, handles missing values | Sensitive to learning rate and tree count; slower to train; can overfit without early stopping |
| Linear SVM | High-dimensional sparse data such as text | Very large training sets with nonlinear kernels |
| Kernel SVM | Small-to-medium datasets with smooth nonlinear boundary | Millions of rows (O(n^2) kernel costs) |
| k-NN | Tiny datasets, low dimensions, non-parametric baseline | High dimensions, large data, latency-sensitive inference, unscaled features |

Start with a simple interpretable baseline, measure residual errors, and add capacity only when the error structure demands it. On tabular data, a well-tuned gradient-boosted tree ensemble is often the strongest classical default, while deep learning dominates unstructured data such as text, images, and audio. Evaluation design is not overhead: choosing metrics and splits before training prevents post-hoc rationalization and reveals which errors actually matter.

Anti-patterns include deploying a single unpruned tree because it scored 100% on training data, adding complex features before fixing leakage, and relying on a single accuracy number for a business decision with asymmetric costs.

## 6. Sources and evolution

- **AI Engineering from Scratch, Phase 02 (ML Fundamentals):** supplied the from-scratch regression, logistic/softmax regression, decision tree, SVM, evaluation metrics, bias-variance decomposition, ensembles, drift monitor, and feature store implementations, including the bad/good contrasts and the metric definitions.
- **Hastie, Tibshirani, and Friedman, Elements of Statistical Learning; James et al., ISLR:** supplied the formal treatment of bias-variance decomposition, regularization, tree impurity, bagging/boosting, and k-NN.
- **Chip Huyen, Designing Machine Learning Systems:** supplied production framing for feature stores, training-serving skew, drift monitoring, and data leakage.
- **Fawcett (2006):** supplied the ROC/AUC interpretation and imbalanced-data caveats.
- **Evolution of this note:** consolidated from the classical ML chapter into one canonical atom; superseded toy hyperparameter values are labeled as fixtures and drift thresholds as heuristics.

## Active recall

### Question 1

An SVM is trained with a very small `C` value on noisy data. What happens to margin width, training accuracy, and support vector count, and why?

> [!info]- Solution
> **Answer:** Small `C` means stronger weight regularization (larger `lambda_param`), so the margin `2 / ||w||` widens, training accuracy may drop, and more points fall inside the margin as support vectors because violations are tolerated.
>
> **Why:** The objective trades margin width against hinge-loss violations; smaller `C` shifts emphasis from fitting every point to keeping a wide margin.

### Question 2

Why does a naive latest-snapshot feature join inflate offline metrics, and what two mechanisms in a feature store prevent the production drop?

> [!info]- Solution
> **Answer:** The naive join gives each label the newest feature snapshot for its entity, including events after the label date, so future information leaks into training. A point-in-time join (latest snapshot at or before the label day) plus a TTL and shared versioned definitions through an online store prevents the leak.
>
> **Why:** Serving can only use information available at prediction time; enforcing the same temporal boundary and computation logic in training and serving keeps offline metrics honest.

### Question 3

A model has 99% training accuracy and 70% test accuracy. Is the problem bias or variance, and what are two concrete first interventions?

> [!info]- Solution
> **Answer:** High variance (overfitting). Two interventions are stronger regularization (higher L2 alpha or tree constraints) and reducing model capacity (lower polynomial degree, shallower trees, fewer features); more data or bagging also helps.
>
> **Why:** Low training error with a large validation gap means the model memorized sample-specific noise rather than the generalizable signal.

### Question 4

PSI for all input features stays below the warning threshold during an incident while labeled accuracy drops. Which drift type is this and why do input monitors miss it?

> [!info]- Solution
> **Answer:** Concept drift. The conditional relationship $P(y \mid x)$ changed while the feature distribution $P(x)$ stayed similar, so distribution-only monitors see nothing and only the delayed labeled-accuracy monitor detects the change.
>
> **Why:** Input monitors compare feature distributions to a reference window; they cannot observe label relationships without labels, which arrive late in production.
