---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Aurélien Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., O'Reilly, 2022), Chapters 1–2"
  - "A. P. Dempster, N. M. Laird, D. B. Rubin (1977), Maximum Likelihood from Incomplete Data via the EM Algorithm"
related:
  - "[[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
tags:
  - ai
  - machine-learning
  - classical-ml
  - scikit-learn
  - feature-engineering
  - pipelines
created: 2026-12-24
updated: 2026-12-24
---

# 01 — End-to-end ML pipelines and feature engineering

> Up: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]] · Theme: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On#Theme 1 — Pipelines and supervised learning|Pipelines and supervised learning]] · Prev: [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/02_Classification_PR_ROC_And_Probability_Calibration|02 — Classification, PR/ROC, and calibration]]

> [!abstract] Abstract
> An end-to-end machine-learning project is a statistical measurement problem before it is a modeling problem: the task, performance measure, and split must be fixed before a single model is compared. Géron's California housing walkthrough demonstrates the full sequence — framing, stratified sampling, exploratory analysis, missing-value treatment, feature scaling, categorical encoding, and a fitted `Pipeline` with `ColumnTransformer` searched by cross-validation [1]. The chapter's core technical claims are that every learned preprocessing statistic (median, mean and variance, category vocabulary, target-encoding prior) must be estimated inside training folds only to prevent data leakage, and that reproducible pipelines alone make cross-validated hyperparameter selection trustworthy. The scope is supervised tabular regression and the reusable feature-engineering machinery that every later chapter in this course assumes.

**In one sentence:** This chapter teaches you to frame a supervised ML task, split data honestly, and build a leakage-free, reproducible preprocessing and model-selection pipeline.

**If you remember only one thing:** Fit every transformer — imputer, scaler, encoder, target encoder — on the training fold only, inside a `Pipeline` that `cross_val_score` clones for you; anything computed on the full dataset before splitting is leakage.

> [!info] New to end-to-end ML projects?
> Think of preparing a patient for surgery: you do not diagnose using the operating room's own results, you do not let future measurements into the chart, and you do not re-instrument the patient differently at each follow-up. A train/test split is the locked chart; a `Pipeline` is the standardized instrument kit that is re-calibrated in every rehearsal (fold) and applied unchanged to the new patient (test set).

## 1. Framing the task, the measure, and the cost

Géron opens with Mitchell's engineering definition: a program learns from **experience** $E$ with respect to a **task** $T$ and a **performance measure** $P$ if its performance on $T$, measured by $P$, improves with $E$ [1]. Framing the project therefore means naming all three explicitly and deciding what an error costs before looking at any model.

For the California housing dataset the task is to predict the **median house value** of a district from eight numeric attributes plus the categorical `ocean_proximity`; the primary performance measure is root mean squared error (RMSE), which penalizes large errors quadratically:

$$
\mathrm{RMSE}(X, h) = \sqrt{\frac{1}{m} \sum_{i=1}^{m} \left( \hat{y}^{(i)} - y^{(i)} \right)^2}
$$

| Symbol | Meaning |
| --- | --- |
| $m$ | Number of instances evaluated |
| $y^{(i)}$ | True target for instance $i$ |
| $\hat{y}^{(i)} = h(x^{(i)})$ | Model prediction for instance $i$ |
| $h$ | Hypothesis or fitted model |

When many districts contain outliers, Géron notes that mean absolute error (MAE, $\frac{1}{m}\sum_i |\hat{y}^{(i)} - y^{(i)}|$) weights large errors linearly rather than quadratically and may be the more honest measure. The choice is a business decision: RMSE optimizes average behavior with quadratic sensitivity to outliers, while MAE optimizes typical error.

> [!note] Formal definition
> **Data leakage** is any information about the target or about the test population that enters training features or model-selection decisions through a path that will not exist at prediction time. **Stratified sampling** partitions a population into homogeneous subgroups (strata) and samples each stratum in the same proportion as the full population.

## 2. Splitting without leakage

### 2.1 Stratified splits and the locked test set

Random sampling of 20,606 districts into 16,512 training rows and 4,124 test rows can easily over- or under-represent high-income districts. Géron therefore creates an `income_cat` stratum by binning `median_income` into five quantile-like buckets and uses `StratifiedShuffleSplit(test_size=0.2, random_state=42)`, producing test proportions within a fraction of a percent of the full dataset [1]. The dataset has 20,640 rows, `median_house_value` is capped at 500,001, and `median_income` correlates 0.688 with the target — a near proxy for price that the model must not be allowed to use unfairly in a deployment setting where income is unavailable.

*Table 1: Splitting and preprocessing decisions in Géron's housing project and the leakage risk each controls.*

| Stage | What is done [1] | Failure if skipped or done before the split |
| --- | --- | --- |
| Stratified split | 80/20 stratified on `income_cat`; delete `income_cat` afterwards | Under/over-represented high-income districts skew validation and test scores |
| Check correlation | Correlation matrix reveals `median_income` (0.688) and redundancy (`total_rooms` vs `households`) | Redundant or leaking features inflate training fit |
| Missing values | `total_bedrooms` has 207 NA rows; impute with training median via `SimpleImputer` | Dropping rows biases the sample; imputing on all data leaks fold statistics |
| Heavy tails | `log1p` / `PowerTransformer` on skewed totals and `median_income` | Linear models become sensitive to extreme right tails |
| Categorical encoding | `OneHotEncoder(handle_unknown="ignore")` learns categories from train only | `pd.get_dummies` produces inconsistent columns and silent unknown categories |
| Target encoding | Fit smoothed mean-target map on training folds only with an inner CV | Out-of-fold target means leak the label and overfit rare categories |
| Scaling | `StandardScaler` inside the pipeline after imputation | Distance- and gradient-based models are dominated by large-count columns |

### 2.2 The pipeline as a fitted state machine

Scikit-learn distinguishes **estimators** (objects with `fit`), **transformers** (estimators with `transform`), and **predictors** (estimators with `predict`). A `Pipeline` chains transformers and a final predictor and ensures that `fit_transform` called on training folds and `transform` called on held-out folds never share statistics. `ColumnTransformer` routes numeric and categorical columns to separate transformer branches and concatenates the results.

```python
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler, OneHotEncoder, FunctionTransformer
from sklearn.linear_model import Ridge
from sklearn.model_selection import StratifiedShuffleSplit, cross_val_score

# Toy mixed-type frame: keep the test split locked from this point on.
rng = np.random.default_rng(42)
n = 600
df = pd.DataFrame({
    "income": rng.lognormal(mean=1.0, sigma=0.5, size=n),
    "rooms": rng.integers(500, 6000, size=n).astype(float),
    "ocean": rng.choice(["NEAR BAY", "INLAND", "ISLAND"], size=n, p=[0.3, 0.68, 0.02]),
})
df.loc[rng.choice(n, 30, replace=False), "rooms"] = np.nan
df["price"] = 0.9 * df["income"] + 0.0005 * df["rooms"].fillna(df["rooms"].median()) \
              + np.where(df["ocean"] == "INLAND", -0.4, 0.2) + rng.normal(0, 0.3, n)

# Stratify on an income bucket, then drop the bucket feature.
df["income_cat"] = pd.qcut(df["income"], q=4, labels=False)
split = StratifiedShuffleSplit(n_splits=1, test_size=0.2, random_state=42)
train_idx, test_idx = next(split.split(df, df["income_cat"]))
train = df.loc[train_idx].drop(columns="income_cat").reset_index(drop=True)
test = df.loc[test_idx].drop(columns="income_cat").reset_index(drop=True)

num_cols = ["income", "rooms"]
cat_cols = ["ocean"]

log_rooms = FunctionTransformer(np.log1p, feature_names_out="one-to-one")
num_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("log_rooms", ColumnTransformer([("log", log_rooms, ["rooms"])], remainder="passthrough")),
    ("scaler", StandardScaler()),
])
cat_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("onehot", OneHotEncoder(handle_unknown="ignore")),
])
preprocess = ColumnTransformer([
    ("num", num_pipe, num_cols),
    ("cat", cat_pipe, cat_cols),
])
model = Pipeline([("prep", preprocess), ("ridge", Ridge(alpha=1.0))])

scores = cross_val_score(model, train, train["price"], cv=5, scoring="neg_root_mean_squared_error")
print("CV RMSE:", -scores.mean())           # statistics fitted inside every fold
model.fit(train, train["price"])
print("Test RMSE (unlocked once):", np.sqrt(np.mean((model.predict(test) - test["price"]) ** 2)))
```

> [!warning] Technical rigor note
> Géron's chapter fits `SimpleImputer`, `StandardScaler`, and `OneHotEncoder` on the full training set for pedagogical clarity before introducing `Pipeline` [1]. In production this is safe only because the test set is untouched; the moment you cross-validate, replicating those steps outside `cross_val_score` computes fold statistics on validation data and produces optimistic scores. Target encoding is the most dangerous transformer: always compute category means out-of-fold with smoothing toward the global mean, for example $\tilde{\mu}_c = \frac{n_c \bar{y}_c + m \bar{y}}{n_c + m}$, because a raw mean-target map on training rows reproduces the label through the category identifier.

```mermaid
flowchart LR
    RAW["Raw table: numeric and categorical columns"] --> SPLIT["Stratified split on income_cat"]
    SPLIT --> TR["Training folds"] --> N1["Median imputer"]
    SPLIT --> TE["Locked test set — do not inspect"]
    TR --> NUM["Numeric branch: impute -> log1p -> scale"]
    TR --> CAT["Categorical branch: most-frequent impute -> one-hot"]
    NUM --> CT["ColumnTransformer concatenates branches"]
    CAT --> CT
    CT --> MODEL["Ridge / ensemble estimator"]
    MODEL --> CV["cross_val_score clones the whole pipeline per fold"]
    CV --> SEL["Select model and hyperparameters on CV only"]
    SEL --> FINAL["Refit on full training set, then evaluate once on locked test"]
    TE --> FINAL
```

*Figure 1: Leakage-free end-to-end pipeline. The split happens before any statistic is learned; numeric and categorical branches are fit inside each cross-validation fold and only the final selected configuration touches the locked test set [1].*

> [!question]- Think first: You standardize the full dataset before calling `cross_val_score`. The resulting validation RMSE drops by 8%. Where exactly did the leak happen?
> **Solution:** `StandardScaler.fit` used the mean and standard deviation of all rows, including each validation fold. Those two numbers encode information from the validation rows and give the model a slightly different, better-aligned representation than it would see on truly unseen data. Wrapping the scaler inside the `Pipeline` makes each fold compute its own mean and standard deviation from its training rows only.

## 3. Feature engineering: missing values, tails, and categories

Numerical attributes in real tabular data are rarely Gaussian and rarely complete. Géron's sequence is: inspect distributions, handle missing values, transform skewed distributions toward symmetry, then scale and combine features.

- **Imputation.** `SimpleImputer(strategy="median")` stores the training median and fills missing test values with it; `add_indicator=True` adds binary missingness columns when missingness itself is informative. Never use `strategy="mean"` on heavy-tailed columns.
- **Heavy-tailed transforms.** `np.log1p` maps nonnegative counts into a compressed scale; `PowerTransformer` estimates a Box-Cox or Yeo-Johnson exponent $\lambda$ from training data and applies $x \mapsto (x^\lambda - 1)/\lambda$ for $\lambda \neq 0$ (Yeo-Johnson handles negatives). Both must sit inside the pipeline so $\lambda$ is fold-local.
- **Scaling.** `StandardScaler` subtracts mean and divides by standard deviation; `MinMaxScaler` maps to $[0, 1]$ but is sensitive to outliers. Tree models do not need scaling, but linear, SVM, k-NN, and neural models do.
- **One-hot encoding.** `OneHotEncoder(handle_unknown="ignore", sparse_output=False)` learns the category vocabulary during `fit` and emits zero rows for unseen categories at `transform` time instead of raising an error. `pd.get_dummies` on the full frame leaks categories across splits and creates misaligned train/test columns.
- **Feature combinations.** Ratio features (rooms per household, population per household) express domain knowledge; Géron's `add_bedrooms_per_room` experiment is a hyperparameter-like feature-engineering choice that must be validated by CV, not intuition.

```mermaid
flowchart TD
    Q1["Is the column numeric?"] -->|"yes"| M1{"Missing values?"}
    Q1 -->|"no: category"| C1["Most-frequent imputer or missing token"]
    M1 -->|"yes"| I1["Median imputer + optional missing indicator"]
    M1 -->|"no"| T1{"Skewed, heavy tail?"}
    I1 --> T1
    T1 -->|"yes, nonnegative"| L1["log1p or PowerTransformer fit on train"]
    T1 -->|"no"| S1{"Scale-sensitive model?"}
    L1 --> S1
    S1 -->|"yes: linear, SVM, kNN, NN"| Z1["StandardScaler"]
    S1 -->|"no: trees"| KEEP["Keep raw numeric values"]
    C1 --> O1{"High cardinality?"}
    O1 -->|"low"| OH["OneHotEncoder(handle_unknown='ignore')"]
    O1 -->|"high"| TE["Out-of-fold smoothed target encoding or hashing"]
```

*Figure 2: Feature-engineering decision tree for tabular data. Every transform shown is a learned step and therefore must live inside the training fold [1].*

Bad:

```python
# LEAKAGE: statistics and category vocabulary learned on train+test together.
scaler = StandardScaler().fit(pd.concat([train[num], test[num]]))
train[num] = scaler.transform(train[num]); test[num] = scaler.transform(test[num])
y_mean = train.groupby("ocean")["price"].mean()      # target encoding without OOF
train["ocean_te"] = train["ocean"].map(y_mean)        # label leaks via own mean
```

Good:

```python
# Every learned statistic is fit inside training folds via cross_val_score.
model = Pipeline([
    ("prep", ColumnTransformer([
        ("num", Pipeline([("imp", SimpleImputer(strategy="median")), ("sc", StandardScaler())]), num_cols),
        ("cat", OneHotEncoder(handle_unknown="ignore"), cat_cols),
    ])),
    ("ridge", Ridge(alpha=1.0)),
])
```

*Table 2: Classic feature transforms, what they learn from data, and where they are safe or unsafe.*

| Transform | Learned parameter | Fit on train only? | Typical failure mode |
| --- | --- | --- | --- |
| `SimpleImputer(median)` | Per-column median | Yes | Mean on heavy tails; median on test computed after split |
| `StandardScaler` | Mean and std per column | Yes | Scaling before CV folds inflates scores |
| `PowerTransformer` | Yeo-Johnson / Box-Cox $\lambda$ | Yes | Fitting $\lambda$ on full data leaks distribution shape |
| `OneHotEncoder(handle_unknown="ignore")` | Category vocabulary | Yes | `get_dummies` column mismatch at serving time |
| Smoothed target encoding | Per-category mean and count | Yes, out-of-fold | Raw target mean memorizes labels; rare categories explode |
| `PolynomialFeatures` | Degree and interaction schema | No statistics, but schema fixed | Combinatorial blow-up in high dimension |

> [!question]- Think first: A column has 4,000 unique ZIP codes. Why is one-hot encoding a poor default, and what must a target-encoded replacement do to stay honest?
> **Solution:** One-hot produces 4,000 sparse columns with cold-start and high variance for rare codes. A target-encoded replacement must estimate each code's target mean out-of-fold with a smoothing prior toward the global mean and shrink rare codes, and it must be refit inside every CV fold; otherwise the category's own labels enter its feature value.

## 4. Exploratory analysis and hyperparameter search

Before modeling, Géron visualizes geographic scatter, the correlation matrix, and attribute combinations to catch capped targets, geographic patterns, and correlated columns [1]. Visualization suggests features; cross-validation decides whether they help.

Model selection wraps the entire pipeline in `GridSearchCV` (exhaustive over a parameter grid) or `RandomizedSearchCV` (samples from distributions with a fixed iteration budget). Both refit a fresh clone of the pipeline on every fold, so preprocessing and estimator hyperparameters are selected jointly. Parameters are addressed with double underscores (`prep__num__imputer__strategy`, `ridge__alpha`), and the returned `best_estimator_` is already refit on the full training set.

```python
from sklearn.model_selection import RandomizedSearchCV
from scipy.stats import loguniform

param_distribs = {
    "prep__num__imputer__strategy": ["median", "mean"],
    "ridge__alpha": loguniform(1e-2, 1e2),
}
search = RandomizedSearchCV(
    model, param_distributions=param_distribs, n_iter=20,
    scoring="neg_root_mean_squared_error", cv=5, random_state=42, n_jobs=-1,
)
search.fit(train, train["price"])
print(search.best_params_, -search.best_score_)
```

> [!question]- Think first: You tune a threshold or a feature-selection count on the test set "just to check." How many times may you evaluate on the locked test set?
> **Solution:** Once, after all model selection, hyperparameter search, calibration, and threshold choices are finalized on validation or cross-validation. Every extra peek turns the test set into a validation set and makes the reported score an optimistic selection statistic rather than an unbiased estimate of generalization error.

## Key takeaways

- Frame task $T$, performance measure $P$, and the business cost of errors before touching data or models.
- Split a test set once and lock it; stratify on a target-correlated bin such as `income_cat` and delete the bin afterward.
- Any statistic computed on full data before the split — imputation, scaling, power transforms, category vocabularies, target encodings — is data leakage.
- Put every preprocessing step inside a `Pipeline`; `ColumnTransformer` routes numeric and categorical branches and remembers learned state.
- One-hot encoding with `handle_unknown="ignore"` beats `pd.get_dummies` for production consistency; use out-of-fold smoothed target encoding for high-cardinality categories.
- `cross_val_score`, `GridSearchCV`, and `RandomizedSearchCV` clone the whole pipeline per fold and select preprocessing and model hyperparameters jointly.
- Explore with correlation, scatter, and residual checks, but let cross-validation decide which engineered features survive.

## Chapter exam

Pass bar: complete Days 1–2 of [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00_Study_Plan]] (cold drills and solo pass) before taking this exam. Answer all seven questions with notes and AI closed.

### Question 1

A colleague computes the median of `total_bedrooms` on the full 20,640-row dataframe, fills all missing values, then splits 80/20 and reports cross-validation RMSE. Explain the leak and the direction of bias.

> [!success]- Show solution
> **Answer:** The median was computed using test rows, so test target-correlated feature values influenced the training imputation; the reported CV RMSE is optimistically biased.
>
> **Why:** Even a single scalar statistic shared across rows transmits distributional information from validation or test rows; the `Pipeline` fixes this by fitting `SimpleImputer` inside each fold.

### Question 2

The housing target is capped at 500,001 and `median_income` correlates 0.688 with it. Give one design consequence for metrics and one for features.

> [!success]- Show solution
> **Answer:** Metrics: errors on capped expensive districts are bounded and residual analysis must inspect the cap; a model may systematically underpredict expensive districts. Features: `median_income` is a strong near-proxy, and its relationship is nonlinear, so a log or polynomial transform or tree model is warranted; any leakage of income-derived target statistics must be excluded.
>
> **Why:** Capped targets distort quadratic loss and residual plots, and nonlinear monotone relationships degrade linear models without transformation.

### Question 3

A model uses `StandardScaler` and then `RandomizedSearchCV` tunes `alpha` over 30 iterations, reporting `best_score_`. Why is it wrong to also tune the number of polynomial features after seeing the test score?

> [!success]- Show solution
> **Answer:** Because each test-set evaluation becomes a selection decision; choosing the feature count after peeking converts the test set into a validation set and makes the final score optimistically biased.
>
> **Why:** Test data must be spent once, after all choices are frozen on CV folds.

### Question 4

A high-cardinality categorical column has 2,000 job titles and a 3% positive rate. Write the smoothed target-encoding formula and explain the role of the smoothing constant $m$.

> [!success]- Show solution
> **Answer:** $\tilde{\mu}_c = \frac{n_c \bar{y}_c + m \bar{y}}{n_c + m}$, where $n_c$ is the count for category $c$, $\bar{y}_c$ its out-of-fold target mean, $\bar{y}$ the global mean, and $m$ a pseudo-count. Large $m$ shrinks rare categories toward the global mean, reducing variance at the cost of bias.
>
> **Why:** Without smoothing, a category seen once with a positive label gets an extreme feature value that memorizes the label; smoothing regularizes rare categories, and out-of-fold computation prevents self-leakage.

### Question 5

You add a binary indicator for missing `total_bedrooms` and RMSE improves by 0.4%. Is this evidence the indicator is useful?

> [!success]- Show solution
> **Answer:** Only if the comparison was made on identical CV folds with the indicator defined before the split and the pipeline refit inside each fold; a single 0.4\% improvement on one split is weak evidence and needs repeated CV or a paired comparison.
>
> **Why:** Small gains can be split noise, and missingness indicators are legitimate features only if missingness is expected at serving time with the same mechanism.

### Question 6

Explain why `OneHotEncoder` learned on training and applied to test with `handle_unknown="ignore"` is safer than `pd.get_dummies` for a column such as `ocean_proximity`.

> [!success]- Show solution
> **Answer:** `OneHotEncoder` stores the training category order and produces the same number of columns on test and at serving time, mapping unknown categories to all zeros; `pd.get_dummies` on each split produces different columns when a category is absent and breaks model input shape.
>
> **Why:** A fitted transformer is a versioned contract between training and inference; ad hoc encoding silently breaks column alignment.

### Question 7

Design a one-paragraph protocol for a new tabular churn dataset with 2% positives, 80k rows, mixed types, and a cost model where a false negative costs 20 times a false positive. Name the split, the metric, and one model-selection rule.

> [!success]- Show solution
> **Answer:** Stratify an 80/10/10 train/validation/test split on churn and lock the test set; because positives are 2\%, choose PR-AUC for model comparison and tune the decision threshold on validation to minimize the asymmetric cost $20\cdot FN + 1\cdot FP$; keep all imputation, scaling, one-hot, and target encoding inside a `Pipeline` cross-validated on train/validation, and touch test once at the end.
>
> **Why:** Stratification preserves the rare positive rate, PR-AUC exposes false-positive performance that ROC-AUC hides at low prevalence, and threshold optimization converts probabilities into decisions under the stated cost ratio.

## References

[1] Aurélien Géron (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* (3rd ed.), Chapters 1–2. O'Reilly Media. ISBN 978-1-098-12597-4. — Machine-learning landscape, California housing end-to-end project, stratified splitting, and preprocessing pipelines.

[2] A. P. Dempster, N. M. Laird, D. B. Rubin (1977). *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B, 39(1), 1–38. — Iterative handling of missing data that underpins principled imputation and later Gaussian mixture models.

**Next chapter:** [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/02_Classification_PR_ROC_And_Probability_Calibration|02 — Classification, PR/ROC, and probability calibration]].
