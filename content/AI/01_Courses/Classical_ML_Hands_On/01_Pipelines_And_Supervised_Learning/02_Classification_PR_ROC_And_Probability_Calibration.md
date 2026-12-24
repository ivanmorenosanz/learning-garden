---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Aurélien Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., O'Reilly, 2022), Chapter 3"
related:
  - "[[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability Distributions and Information Theory]]"
tags:
  - ai
  - machine-learning
  - classical-ml
  - classification
  - metrics
  - calibration
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Classification, PR/ROC, and probability calibration

> Up: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]] · Theme: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On#Theme 1 — Pipelines and supervised learning|Pipelines and supervised learning]] · Prev: [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/01_End_To_End_ML_Pipelines_And_Feature_Engineering|01 — Pipelines and feature engineering]] · Next: [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/03_Linear_Regularized_And_Logistic_Models|03 — Linear, regularized, and logistic models]]

> [!abstract] Abstract
> Binary classification quality is not captured by accuracy when one class dominates, so Géron's Chapter 3 builds the measurement stack from the confusion matrix upward: precision, recall, F1, the precision–recall trade-off under threshold changes, ROC curves and AUC, and the PR curve that remains informative when positives are rare [1]. The chapter then generalizes to multiclass problems through one-vs-rest (OvR) and one-vs-one (OvO) strategies and distinguishes a classifier's *scores* from *calibrated probabilities*, which require calibration curves and post-hoc methods such as Platt scaling and isotonic regression [1]. The scope is evaluation and decision theory for classification models; the next chapter derives the linear and logistic estimators whose probabilities these tools calibrate.

**In one sentence:** This chapter teaches you to evaluate classifiers with the right metric for the class balance and error cost, tune the decision threshold deliberately, and turn uncalibrated scores into trustworthy probabilities.

**If you remember only one thing:** A classifier outputs a score, not a decision — choose precision or recall from the cost of mistakes, read PR-AUC when positives are rare, and never treat a sigmoid score as a calibrated probability without checking a calibration curve.

> [!info] New to classification metrics?
> Imagine a smoke alarm. **Recall** asks "of all real fires, how many did the alarm catch?" **Precision** asks "of all times the alarm rang, how many were real fires?" A hypersensitive alarm maximizes recall but floods you with false alarms; a mute alarm maximizes precision by never ringing. A **threshold** slides between those extremes, and a **calibrated probability** is the alarm stating "there is a 70% chance of fire" rather than just ringing.

## 1. From confusion matrices to precision, recall, and F1

For a binary task, fix the positive class (for example digit 5 in MNIST or a fraudulent transaction) and count true positives $TP$, false positives $FP$, true negatives $TN$, and false negatives $FN$.

*Table 1: Confusion matrix for a binary classifier with positive predictions in columns.*

| | Predicted negative | Predicted positive |
| --- | --- | --- |
| **Actual negative** | True negative $TN$ | False positive $FP$ (Type I) |
| **Actual positive** | False negative $FN$ (Type II) | True positive $TP$ |

Precision, recall, and their harmonic mean are defined as:

$$
\mathrm{Precision} = \frac{TP}{TP + FP}, \qquad
\mathrm{Recall} = \frac{TP}{TP + FN}, \qquad
F_1 = \frac{2}{\frac{1}{\mathrm{Precision}} + \frac{1}{\mathrm{Recall}}} = \frac{2TP}{2TP + FP + FN}
$$

| Symbol | Meaning |
| --- | --- |
| $TP$ | True positives: correctly flagged positives |
| $FP$ | False positives: negatives wrongly flagged |
| $FN$ | False negatives: positives missed |
| $TN$ | True negatives: negatives correctly cleared |
| $F_1$ | Harmonic mean of precision and recall; high only when both are high |

Accuracy, $(\mathrm{TP}+\mathrm{TN})/N$, is the wrong headline metric under imbalance. If 1 \% of transactions are fraud, a model that always predicts "not fraud" already achieves 99 \% accuracy while catching zero fraud. $F_1$ weights precision and recall equally, which is also a choice: a tumor screening test may accept 30 \% precision to reach 99 \% recall, while a video recommender for children may prefer high precision and tolerate lower recall [1].

```python
import numpy as np
from sklearn.metrics import (confusion_matrix, precision_score, recall_score,
                             f1_score, precision_recall_curve, roc_auc_score,
                             average_precision_score, brier_score_loss)

y_true = np.array([1]*10 + [0]*990)             # 1% prevalence
scores = np.random.default_rng(0).uniform(0, 1, size=1000)
scores[:8] = np.random.default_rng(1).uniform(0.6, 0.99, size=8)
y_pred = scores >= 0.75
tn, fp, fn, tp = confusion_matrix(y_true, y_pred).ravel()
print(dict(tp=int(tp), fp=int(fp), fn=int(fn), tn=int(tn)))
print("precision", precision_score(y_true, y_pred, zero_division=0))
print("recall", recall_score(y_true, y_pred))
print("F1", f1_score(y_true, y_pred))
prec, rec, thr = precision_recall_curve(y_true, scores)
print("PR-AUC (average precision)", average_precision_score(y_true, scores))
print("ROC-AUC", roc_auc_score(y_true, scores))
print("Brier", brier_score_loss(y_true, scores))
```

> [!note] Formal definition
> The **precision–recall curve** plots precision against recall as the decision threshold sweeps from $1$ down to $0$. Its area is summarized by **average precision**, $\mathrm{AP} = \sum_n (R_n - R_{n-1}) P_n$, the standard scalar for PR-AUC when the step-wise curve is interpolated. The **receiver operating characteristic (ROC) curve** plots true positive rate $\mathrm{TPR} = \mathrm{Recall}$ against false positive rate $\mathrm{FPR} = FP/(FP+TN)$; ROC-AUC is the probability that a randomly chosen positive is ranked above a randomly chosen negative.

The first checkpoint tests the tension between the two AUC summaries under imbalance.

> [!question]- Think first: A fraud model reports ROC-AUC = 0.98 and PR-AUC = 0.22 at a 1\% base rate. Which number should guide deployment, and why can both be true simultaneously?
> **Solution:** PR-AUC = 0.22 is the relevant signal. With 990 negatives, even a 2\% false-positive rate produces about 20 false alarms, swamping the 10 true positives and crushing precision; ROC-AUC stays high because FPR is divided by the huge negative count. When positives are rare, ROC-AUC is optimistic and precision–recall is the honest view [1].

## 2. Threshold tuning and the operating point

A classifier's `predict()` uses a default threshold of 0.5 (or 0 for decision functions). Moving the threshold trades precision against recall monotonically in expectation: raise it and precision tends to rise while recall falls; lower it and recall rises while precision falls [1]. The right operating point comes from a cost function, not from a default.

For costs $c_{FP}$ per false positive and $c_{FN}$ per false negative, expected cost at threshold $t$ is

$$
C(t) = c_{FP}\, FP(t) + c_{FN}\, FN(t)
$$

| Symbol | Meaning |
| --- | --- |
| $c_{FP}$ | Cost of a false alarm (for example \$1 unit of review time) |
| $c_{FN}$ | Cost of a missed positive (for example \$20 units of fraud loss) |
| $FP(t), FN(t)$ | Error counts produced by threshold $t$ on a calibration or validation set |

Choosing $t^* = \arg\min_t C(t)$ on validation data is optimal for that population; at prevalence $\pi$, the cost-optimal probability threshold is $t^* = c_{FP} / (c_{FP} + c_{FN})$ when probabilities are calibrated. Never pick the threshold on the locked test set.

```python
from sklearn.metrics import precision_recall_curve

prec, rec, thresholds = precision_recall_curve(y_val, s_val)
# Choose the threshold that maximizes F_beta or minimizes expected cost.
c_fp, c_fn = 1.0, 20.0
fp_counts = (rec * 0 + 1) * 0  # placeholder; compute directly from validation labels below
pred_grid = [s_val >= t for t in thresholds]
costs = [c_fp * np.sum((p == 1) & (y_val == 0)) + c_fn * np.sum((p == 0) & (y_val == 1))
         for p in pred_grid]
best_t = thresholds[int(np.argmin(costs))]
print("cost-optimal threshold:", best_t)
```

> [!warning] Technical rigor note
> Géron's chapter uses `predict_proba` scores and `decision_function` outputs interchangeably for threshold selection [1]. They are not interchangeable: `decision_function` is an unbounded margin, `predict_proba` is bounded in $[0, 1]$, and only a calibrated probability makes the analytic threshold $c_{FP}/(c_{FP}+c_{FN})$ valid. On imbalanced data, optimize the threshold on out-of-fold validation predictions (`cross_val_predict`) rather than in-sample predictions, which are overconfident.

## 3. Multiclass strategies: OvR versus OvO

Some algorithms are natively multiclass (random forests, k-NN, naive Bayes); others are binary and must be combined. **One-vs-rest (OvR)** trains $N$ classifiers, one per class against the rest, and predicts $\arg\max_k s_k(x)$. **One-vs-one (OvO)** trains $N(N-1)/2$ pairwise classifiers and predicts by majority vote; it is attractive when training on the full dataset is expensive, since each classifier trains on only two classes of data [1].

*Table 2: OvR versus OvO for $N$ classes.*

| Property | One-vs-rest (OvR) | One-vs-one (OvO) |
| --- | --- | --- |
| Number of binary classifiers | $N$ | $N(N-1)/2$ |
| Training data per classifier | All instances, relabeled positive/negative | Only instances of the two classes |
| Scaling in $N$ | Linear in $N$ | Quadratic in $N$ |
| Prediction cost | Evaluate all $N$ classifiers | Evaluate all pairs and vote |
| Typical user | Logistic regression, linear SVM | Kernel SVM on large-$N$, few-instance-per-class data |
| Ambiguity | Ties and overlapping "rest" scores | Voting ties |

For $N = 10$ classes (MNIST), OvO trains 45 classifiers but each sees only 2 of 10 digits; for $N = 100$ it trains 4,950, where OvR's 100 is far cheaper. In scikit-learn, `SVC` uses OvO by default while `LogisticRegression` uses OvR or multinomial softmax, controlled in practice by the estimator family rather than by a single global switch.

```mermaid
flowchart TD
    S["Trained classifier"] --> T{"Binary or multiclass?"}
    T -->|"binary"| SCORE["Score or probability from decision_function / predict_proba"]
    T -->|"multiclass"| M["OvR: N classifiers argmax — or OvO: N(N-1)/2 pairwise vote"]
    SCORE --> BAL{"Severe class imbalance?"}
    M --> BAL
    BAL -->|"yes: positives < 5%"| PR["Report PR-AUC and precision/recall at chosen threshold"]
    BAL -->|"no"| ROC["Report ROC-AUC plus confusion matrix at operating threshold"]
    PR --> THR["Tune threshold on validation for cost cFP / cFN"]
    ROC --> THR
    THR --> CAL{"Are scores calibrated probabilities?"}
    CAL -->|"no"| CALIB["Fit Platt sigmoid or isotonic regression on held-out calibration set"]
    CAL -->|"yes"| SHIP["Evaluate Brier score and reliability diagram"]
    CALIB --> SHIP
```

*Figure 1: Classification evaluation workflow. Metric choice depends on class balance, threshold choice depends on cost, and probability reporting depends on a calibration check [1].*

```mermaid
flowchart LR
    SCORES["Validation scores or probabilities"] --> CURVES["Sweep threshold from 1 down to 0"]
    CURVES --> ROC["ROC curve: TPR vs FPR, ROC-AUC"]
    CURVES --> PR["PR curve: precision vs recall, average precision"]
    CURVES --> CM["Confusion matrix at chosen operating threshold"]
    ROC -->|"balanced classes"| DEC["Compare models by ROC-AUC"]
    PR -->|"rare positives"| DEC2["Compare models by PR-AUC and recall at fixed precision"]
    CM --> COST["Apply cost cFP and cFN on validation"]
    COST --> THR["Deploy threshold t* = cFP / (cFP + cFN) for calibrated probabilities"]
```

*Figure 2: From scores to calibrated operational decisions. ROC and PR curves summarize ranking across thresholds, the confusion matrix fixes an operating point, and the cost ratio selects the deployed threshold [1].*

Bad:

```python
# Report accuracy on a 1% fraud task with predict() at default 0.5.
print("accuracy:", (model.predict(X_test) == y_test).mean())   # 99% with zero fraud caught
```

Good:

```python
# Imbalance-aware reporting with a validation-tuned threshold.
proba = model.predict_proba(X_val)[:, 1]
ap = average_precision_score(y_val, proba)
precision, recall, _ = precision_recall_curve(y_val, proba)
print("PR-AUC:", ap)
print("recall at precision >= 0.80:", np.max(recall[precision >= 0.80]))
```

## 4. Probability calibration: scores are not probabilities

Many classifiers output scores whose ranking is good but whose numerical scale is wrong: logistic regression and softmax are trained under a proper scoring rule (log loss) and are reasonably calibrated internally; SVC margins, random forest vote fractions, and boosted tree margins are not. A model is **calibrated** if among examples assigned probability $p$, the observed positive rate is approximately $p$.

The **reliability diagram** buckets predicted probabilities and plots mean predicted probability against observed frequency; the **Brier score** is the mean squared error of predicted probabilities,

$$
\mathrm{Brier} = \frac{1}{m}\sum_{i=1}^{m} \left( \hat{p}^{(i)} - y^{(i)} \right)^2
$$

| Symbol | Meaning |
| --- | --- |
| $\hat{p}^{(i)}$ | Predicted probability of the positive class |
| $y^{(i)} \in \{0, 1\}$ | True binary label |
| $B$ | Brier score; lower is better, decomposed into reliability, resolution, and uncertainty |

**Platt scaling** fits a logistic sigmoid on the raw score: $p = \sigma(a s + b)$, a two-parameter parametric calibration that works well with small calibration sets and can correct monotonic squashing. **Isotonic regression** fits a nondecreasing piecewise-constant function by minimizing squared error under monotonicity, which is more flexible but overfits with few calibration samples. Both must be fit on data not used to train the base model — a held-out calibration set or out-of-fold predictions from cross-validation.

```python
from sklearn.calibration import CalibratedClassifierCV, calibration_curve

base = Pipeline([("prep", preprocess), ("rf", RandomForestClassifier(n_estimators=200, random_state=42))])
calibrated = CalibratedClassifierCV(base, method="isotonic", cv=5)
calibrated.fit(X_train, y_train)           # out-of-fold calibration internally
proba = calibrated.predict_proba(X_test)[:, 1]
print("Brier calibrated:", brier_score_loss(y_test, proba))
frac_pos, mean_pred = calibration_curve(y_test, proba, n_bins=10)
```

> [!question]- Think first: A random forest predicts 0.60 for 1,000 examples, but only 420 of them are positive. Name the calibration defect and the cheapest fix.
> **Solution:** The model is overconfident at that bin (mean predicted 0.60 vs observed 0.42), a reliability failure. Platt scaling on out-of-fold predictions is the cheapest fix when the calibration set is small; isotonic regression can capture non-sigmoid distortion if enough held-out data exist. Brier score includes this reliability component and should drop after calibration.

The second checkpoint contrasts calibration quality with ranking quality.

> [!question]- Think first: Why can isotonic regression hurt ranking metrics even while improving calibration?
> **Solution:** Isotonic regression creates flat plateaus where many inputs receive identical probabilities, introducing ties that reduce ROC-AUC and PR-AUC on tied pairs. It optimizes squared calibration error, not discrimination, so calibration and ranking are separate properties to check.

## Key takeaways

- Accuracy fails under class imbalance; report the confusion matrix plus precision, recall, and F1 at the actual operating threshold.
- Compute precision, recall, and F1 from $TP, FP, FN$; F1 is the harmonic mean and forces both terms to be high.
- Use the precision–recall curve and average precision when positives are rare; ROC-AUC can stay high while precision collapses.
- Decide the threshold from expected cost $c_{FP} FP + c_{FN} FN$ on validation predictions, never on the test set.
- OvR trains $N$ classifiers; OvO trains $N(N-1)/2$ pairwise classifiers on two-class subsets and wins when per-class training is expensive.
- Calibrated probabilities satisfy observed frequency ≈ predicted probability; check reliability diagrams and Brier score.
- Platt scaling fits a two-parameter sigmoid and is data-efficient; isotonic regression is flexible but needs more data and can create ties.

## Chapter exam

Pass bar: complete Day 2 of [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00_Study_Plan]] before taking this exam. Answer all seven questions with notes and AI closed.

### Question 1

A classifier on 10,000 samples with 100 positives makes 80 true positives and 240 false positives. Compute precision, recall, F1, and FPR.

> [!success]- Show solution
> **Answer:** Precision $= 80/320 = 0.25$; recall $= 80/100 = 0.80$; F1 $= 2(0.25)(0.80)/(1.05) \approx 0.381$; FPR $= 240/9900 \approx 0.024$.
>
> **Why:** Only 30 \% of alarms are real, and the low 2.4 \% FPR hides how many false alarms occur when negatives are numerous.

### Question 2

Explain why ROC-AUC can be 0.95 while PR-AUC is 0.15 at a 1\% positive rate.

> [!success]- Show solution
> **Answer:** ROC-AUC measures ranking across all pairs and normalizes false positives by the large negative class; PR-AUC normalizes precision by $TP+FP$, so the same absolute number of false positives dominates precision when true positives are few.
>
> **Why:** The two curves weight the negative class differently; with rare positives, precision–recall is the deployment-relevant summary.

### Question 3

A false negative costs 50 times a false positive, and validation probabilities are calibrated. Derive the cost-optimal probability threshold.

> [!success]- Show solution
> **Answer:** Predict positive when $p \cdot c_{FN} > (1-p) \cdot c_{FP}$, so $p > c_{FP}/(c_{FP}+c_{FN}) = 1/51 \approx 0.0196$.
>
> **Why:** Expected cost of a positive decision is $(1-p)c_{FP}$; expected cost of a negative decision is $p\,c_{FN}$; equating them gives the threshold, which is valid only for calibrated probabilities.

### Question 4

A kernel SVM must classify 20 classes with 500 instances each. Compare OvR and OvO training counts and recommend one.

> [!success]- Show solution
> **Answer:** OvR trains 20 classifiers on all classes; OvO trains $20\cdot19/2 = 190$ classifiers, each on 1,000 instances of two classes. OvO keeps each quadratic kernel problem small and is the standard SVM choice here; if $N$ were 200 classes, OvR's linear count becomes far more attractive.
>
> **Why:** Per-classifier training cost for kernel methods grows steeply with instance count, so splitting into pairwise problems is cheaper up to moderate $N$.

### Question 5

A random forest's reliability curve sits below the diagonal at high predicted probabilities (predicts 0.9, observes 0.7). What does this mean and which calibrator fits a two-parameter correction?

> [!success]- Show solution
> **Answer:** The forest is overconfident in its high-probability bin; predictions should be shrunk. Platt scaling, $p = \sigma(as + b)$, fits exactly a two-parameter monotone sigmoid correction on held-out scores.
>
> **Why:** Forest vote fractions reflect tree agreement, not frequency of correctness; Platt scaling recalibrates the score scale while preserving ranking.

### Question 6

Write code to pick a threshold for an $F_2$ score on validation predictions and explain why $F_2$ differs from $F_1$.

> [!success]- Show solution
> **Answer:** Use `precision_recall_curve(y_val, proba)`, compute $F_\beta = (1+\beta^2)PR/(\beta^2 P + R)$ with $\beta=2$ for each threshold, and pick $\arg\max$. $F_2$ weights recall four times as strongly as precision, appropriate when misses are costlier than false alarms.
>
> **Why:** The $\beta$ parameter encodes asymmetric error costs; $\beta > 1$ favors recall, $\beta < 1$ favors precision.

### Question 7

Why must isotonic calibration use out-of-fold predictions rather than in-sample training probabilities?

> [!success]- Show solution
> **Answer:** In-sample probabilities are overfitted (too sharp and too accurate), so calibrating on them maps scores toward an unrealistically low error rate and fails on new data; out-of-fold predictions simulate the distribution of scores the deployed model produces.
>
> **Why:** Calibration is a property of the model's predictions on unseen data; fitting the calibrator on the same data that trained the base model measures the wrong distribution.

## References

[1] Aurélien Géron (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* (3rd ed.), Chapter 3. O'Reilly Media. ISBN 978-1-098-12597-4. — Confusion matrices, precision/recall/F1, PR and ROC curves, multiclass OvR/OvO, and probability calibration.

**Next chapter:** [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/03_Linear_Regularized_And_Logistic_Models|03 — Linear, regularized, and logistic models]].
