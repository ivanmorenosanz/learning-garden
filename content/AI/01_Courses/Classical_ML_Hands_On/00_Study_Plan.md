---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Aurélien Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., O'Reilly, 2022), Part I, Chapters 1–9"
  - "Chen & Guestrin (2016), XGBoost: A Scalable Tree Boosting System, arXiv:1603.02754"
  - "Lundberg & Lee (2017), A Unified Approach to Interpreting Model Predictions, arXiv:1705.07874"
  - "McInnes, Healy & Melville (2018), UMAP: Uniform Manifold Approximation and Projection, arXiv:1802.03426"
related:
  - "[[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - machine-learning
  - classical-ml
  - scikit-learn
  - study-plan
created: 2026-12-24
updated: 2026-12-24
---

# 00 — Hands-on classical machine learning study plan (8 daily skills)

> Up: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]]

**In one sentence:** This plan turns you into a practitioner who can build a leakage-free pipeline, choose and read the right metric, fit linear and tree-ensemble models, calibrate and explain them, compress or cluster unlabeled data, and detect anomalies — one small, verifiable skill per day.

**If you remember only one thing:** Never report a model score until the data split is honest, every preprocessing step was fit inside the pipeline, the metric matches the cost of errors, and the learning curve or calibration plot explains why the score is what it is.

## How to use this plan

- Do one row of the daily skill ladder per session, in order; each row is one named, verifiable skill tied to one chapter note.
- Start with the 10–20 minute try-it-first cold drill, notes and AI closed, and produce its concrete artifact (a split, a metric table, a pipeline snippet, or a calculation) before opening the chapter.
- Read the linked chapter only after your cold-drill attempt; then paste your attempt into a Topic AI tutor prompt for critique.
- Finish with the Solo pass check with notes and AI closed; tick the tracker and schedule the D+1, D+3, D+7, and D+16 review dates.
- If the Solo pass check fails, redo the cold drill from scratch at the next session before advancing; repeat answers must be reconstructed, not recalled from the previous attempt.

## Setup checklist

- Python 3.11 or newer; verify with `python3 --version`.
- Create a lab folder and virtual environment: `python3 -m venv .venv && source .venv/bin/activate`.
- Install the core stack: `pip install numpy pandas scipy scikit-learn matplotlib seaborn joblib`.
- Install the optional booster and explanation libraries for Day 6: `pip install xgboost lightgbm shap`.
- Download or cache a tabular dataset (for example California housing or a small CSV you own with mixed numeric and categorical columns); keep it inside your lab folder.
- Create a private lab git repository (`git init`) with a `.gitignore` covering `.venv/`, `*.pkl`, and `*.joblib`.
- Optional: a Jupyter kernel or editor with inline plotting so learning curves, PR curves, and calibration plots render without leaving the lab.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (10–20 min) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Split honestly and build a leakage-free preprocessing pipeline | [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/01_End_To_End_ML_Pipelines_And_Feature_Engineering\|01 — Pipelines and feature engineering]] | Write a 12-line `ColumnTransformer` with `SimpleImputer`, `StandardScaler`, and `OneHotEncoder(handle_unknown="ignore")` inside a `Pipeline`; run it on a 5-row toy frame with one missing value and one unseen category in the test split, and state two preprocessing steps that would leak if fit before the split. | You explain stratified splitting, why scaling and imputation must be fit inside CV folds, the difference between `GridSearchCV` and `RandomizedSearchCV`, and why `log1p`/power transforms tame heavy tails; your pipeline fits in one `fit` call. |
| Day 2 | Compute classification metrics and tune the threshold | [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/02_Classification_PR_ROC_And_Probability_Calibration\|02 — Classification, PR/ROC, and calibration]] | Given 1000 samples with 10 positives, a classifier flags 50 as positive with 8 true positives: fill the 2×2 confusion matrix and compute precision, recall, F1, and the false-positive rate before reading the note. | Your numbers match precision = 0.16, recall = 0.80, F1 ≈ 0.267, FPR = 0.042; you explain why ROC-AUC can look high at 1% prevalence while PR-AUC exposes the false positives, and when OvR beats OvO. |
| Day 3 | Fit regularized linear models and read learning curves | [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/03_Linear_Regularized_And_Logistic_Models\|03 — Linear, regularized, and logistic models]] | Generate 50 noisy points on a line, fit degree-1 and degree-15 polynomial regressions, print train and validation RMSE, and sketch by hand what the learning curves look like for each. | You compare normal equation $O(n^3)$ vs SVD and SGD, explain Ridge $\ell_2$ vs Lasso $\ell_1$ sparsity geometry vs ElasticNet, read a high-train/low-validation curve as variance, and write logistic cross-entropy $-\frac{1}{m}\sum[y\log\hat{p}+(1-y)\log(1-\hat{p})]$. |
| Day 4 | Train CART trees, regularize them, and average with bagging | [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/03_Linear_Regularized_And_Logistic_Models\|03 — Linear, regularized, and logistic models (baseline)]] · [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/01_Decision_Trees_Random_Forests_And_Gradient_Boosting\|01 — Trees, forests, and boosting (CART and Bagging)]] | Compute the Gini impurity of a node with 49 class-A and 5 class-B samples, and of its children split 30/2 and 19/3; then explain why unconstrained CART overfits. | You compute Gini = 0.298 and explain `max_depth`, `min_samples_leaf`, cost-complexity $\alpha$, out-of-bag error as a free validation estimate, and why Random Forests decorrelate trees with feature subsampling. |
| Day 5 | Explain and compare boosting algorithms with a second-order objective | [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/01_Decision_Trees_Random_Forests_And_Gradient_Boosting\|01 — Trees, forests, and boosting (AdaBoost through XGBoost)]] | Write from memory the XGBoost regularized objective expanded to second order in $f_t(x_i)$, identify the optimal leaf weight $w_j^* = -G_j/(H_j+\lambda)$, and name one structural difference between LightGBM and XGBoost. | You contrast bagging (variance reduction, parallel) vs boosting (bias reduction, sequential), explain AdaBoost sample reweighting, derive the Taylor expansion with $g_i$ and $h_i$, and define SHAP local accuracy and consistency. |
| Day 6 | Reduce dimensionality with PCA, t-SNE, and UMAP without misreading the picture | [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/02_Manifold_Learning_Kernel_PCA_tSNE_And_UMAP\|02 — Manifold learning, kernel PCA, t-SNE, and UMAP]] | Project a random 2D swiss-roll-like cloud to 1D with PCA and predict whether between-cluster distances in a t-SNE plot of 100 points are meaningful. | You explain explained-variance ratio, randomized vs incremental vs kernel PCA, the Johnson-Lindenstrauss bound, LLE's two optimization steps, t-SNE KL divergence with perplexity, its crowding and non-metric-distance traps, and UMAP's fuzzy simplicial set construction. |
| Day 7 | Cluster and detect anomalies with K-Means, DBSCAN, and Gaussian mixtures | [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/03_Unsupervised_Clustering_KMeans_DBSCAN_And_Anomaly_Detection\|03 — Unsupervised clustering, K-Means, DBSCAN, and anomalies]] | Given K-Means inertia falling from 1200 to 850 to 800 to 790 for $k=1..4$ and silhouette scores 0.3, 0.62, 0.48, 0.40: pick $k$ and explain what inertia alone gets wrong. | You choose $k=2$ by silhouette, explain K-Means++ seeding, mini-batch K-Means, DBSCAN core/border/noise points and density reachability, hierarchical linkage, GMM density thresholding, and Bayesian GMM concentration priors. |
| Day 8 | Put the whole system together on one dataset and defend every choice | All six chapters in review order | Take a mixed-type tabular CSV, write one A4 protocol: split, metric, pipeline, baseline, ensemble, calibration, error-analysis plan, and one unsupervised EDA step; then fit and report the locked test score. | Your protocol names the cost of false positives vs false negatives, keeps the test set locked until the end, reports PR-AUC or RMSE with a baseline, shows one learning curve diagnosis, and states when to stop and move to Stage 2. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for hands-on classical machine learning using scikit-learn. Use only the chapter notes I supply from Learning/AI/01_Courses/Classical_ML_Hands_On. Ask me which daily skill row I am working on next. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly, and cite the note path that supports each confirmation.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of classical ML pipelines and analyses. Use only the chapter notes I paste from Learning/AI/01_Courses/Classical_ML_Hands_On. I will paste my attempt — a split, ColumnTransformer, metric calculation, learning-curve diagnosis, tree ensemble config, embedding plot interpretation, or clustering report. Do not rewrite it and do not produce a corrected version. Point to the single most important mistake, explain why it would leak information, bias a metric, or mislead interpretation, and ask one guiding question. Cite the source note for the rule. Wait for my revised attempt and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on hands-on classical machine learning. Use only Learning/AI/01_Courses/Classical_ML_Hands_On chapter notes and scikit-learn documentation. Ask one question at a time, mixing quick definition checks with hard scenarios: stratified splits and leakage, Pipeline and ColumnTransformer design, PR-AUC vs ROC-AUC at 1% prevalence, threshold tuning, OvR vs OvO, Brier score and Platt vs isotonic calibration, normal equation vs SVD vs SGD, Ridge vs Lasso vs ElasticNet, learning curves, logistic and softmax cross-entropy, CART Gini and entropy, bagging and out-of-bag error, Random Forests, AdaBoost, Gradient Boosted Trees, XGBoost second-order objective, LightGBM leaf-wise growth, SHAP values, curse of dimensionality, PCA, kernel PCA, LLE, t-SNE perplexity traps, UMAP fuzzy sets, K-Means++, silhouette, DBSCAN reachability, Gaussian mixtures, and Bayesian GMMs. Do not reveal the answer until I reply. After each reply, score it, cite the source, and resurface any missed concept two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one classical ML concept — for example data leakage, precision and recall, Ridge versus Lasso, a decision tree's Gini impurity, out-of-bag error, gradient boosting, a SHAP value, PCA, a t-SNE plot, K-Means inertia, DBSCAN noise points, or a Gaussian mixture anomaly score. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete example. Do not fill the gap yourself; make me explain it. At the end, list the three weakest points in my explanation with the note path that covers each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the chapter note I paste into 12 review cards using only that note and the references it cites. Output four blocks: D+1 with 5 cards on core definitions and formulas, D+3 with 4 cards on comparisons or calculations, D+7 with 2 cards on production traps, and D+16 with 1 synthesis card that mixes two themes (for example calibration with boosting, or PCA with clustering). Put a one-sentence answer and the source note path on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — Fraud operations lead demanding a recall target with 0.1% base rate**

- Scenario: you report ROC-AUC = 0.97 on a fraud model, and the lead wants a 90% recall threshold deployed tomorrow while the business tolerates at most 5 false alerts per 1,000 transactions.
- Pressure source: deployment go/no-go authority with regulatory reporting.
- Scoring dimensions: `imbalance-aware metrics`, `threshold and cost analysis`, `calibration honesty`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

**Persona 2 — Principal ML engineer challenging data leakage in your feature pipeline**

- Scenario: your validation PR-AUC is 0.91 and the lead asks you to prove that target encoding, imputation, and scaling were fit strictly inside every cross-validation fold and that no future information entered the features.
- Pressure source: peer review authority over the production pipeline.
- Scoring dimensions: `split integrity`, `fold-local fitting`, `reproducible pipeline`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

**Persona 3 — Risk committee questioning a gradient-boosted tree credit decision**

- Scenario: you must defend a credit model to a committee that needs per-applicant explanations, monotonicity reasoning, and a statement on how LightGBM leaf-wise growth affects overfitting relative to XGBoost.
- Pressure source: audit and compliance veto.
- Scoring dimensions: `SHAP interpretation`, `boosting mechanics`, `overfitting controls`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

**Persona 4 — Research reviewer challenging a t-SNE and UMAP figure**

- Scenario: your paper claims three clusters are separated based on a t-SNE plot with perplexity 5, and the reviewer asks whether distances, cluster sizes, and the UMAP/Johnson-Lindenstrauss claims are statistically defensible.
- Pressure source: peer-review rejection power.
- Scoring dimensions: `manifold-learning theory`, `embedding-reading traps`, `quantitative validation`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — leakage-free split and pipeline | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 2 — classification metrics and thresholds | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 3 — regularized linear and logistic models | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 4 — CART trees, bagging, and Random Forests | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 5 — boosting, XGBoost, LightGBM, SHAP | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 6 — PCA, t-SNE, and UMAP | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 7 — K-Means, DBSCAN, and GMM anomalies | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 8 — end-to-end system defense | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |

A Solo pass counts only when you reproduce the day's calculations and design choices with notes and AI closed and state the main failure mode unprompted. Keep this plan public-safe: never paste private datasets, customer records, employer names, credentials, or internal paths into notes, drills, or tutor prompts.

## Next step

Start Day 1 now: [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/01_End_To_End_ML_Pipelines_And_Feature_Engineering|01 — End-to-end ML pipelines and feature engineering]].
