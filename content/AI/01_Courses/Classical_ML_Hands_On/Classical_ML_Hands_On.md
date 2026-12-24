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
  - "Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning 20(3)"
  - "Pearson (1901), On Lines and Planes of Closest Fit to Systems of Points in Space"
  - "Dempster, Laird & Rubin (1977), Maximum Likelihood from Incomplete Data via the EM Algorithm"
  - "Belkin, Hsu, Ma & Mandal (2018), Reconciling modern machine learning practice and the bias-variance trade-off, arXiv:1812.11118"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Ensemble_Methods_Gradient_Boosting_And_Feature_Engineering|Ensemble Methods, Gradient Boosting, and Feature Engineering]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - machine-learning
  - classical-ml
  - scikit-learn
  - course
created: 2026-12-24
updated: 2026-12-24
---

# Hands-On Classical Machine Learning — From Pipelines to Manifolds

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Study plan: [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00 — Study plan]] · Reference: [[AI/99_Meta/AI_Glossary|AI Glossary]]

> [!abstract] Abstract
> This bridge course turns the classical machine-learning half of Géron's *Hands-On Machine Learning* (3rd ed., Part I, Chapters 1–9) into a rigorous, implementable system for tabular and low-dimensional problems [1]. It moves from end-to-end project framing, stratified splitting, leakage-free `Pipeline` and `ColumnTransformer` design, and cross-validated hyperparameter search through classification metrics under severe imbalance, regularized linear and logistic models, tree ensembles up to XGBoost and LightGBM, manifold learning, and unsupervised clustering [1][2][3][4]. The unifying claim is that classical estimators remain the strongest default on structured tabular data precisely because their error, variance, and calibration behavior is analytically tractable, and that production quality is bounded by the data split and feature pipeline rather than by the estimator alone [1][8]. The expected outcome is the ability to build, diagnose, calibrate, and explain an end-to-end classical ML system and to know exactly when to graduate to the deep-learning track.

**In one sentence:** This course teaches you to build, validate, diagnose, and explain classical machine-learning systems end to end — from leakage-free preprocessing pipelines and disciplined metrics through linear models, tree ensembles, manifold learning, and clustering — grounded directly in Géron's Part I.

**If you remember only one thing:** Split honestly before you look, encode every preprocessing step inside a fitted pipeline so nothing leaks, choose the metric that matches the real cost of errors, and let the learning curves and calibration plots tell you whether you have a variance, bias, or data problem.

## Start here

- [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00 — Study plan (8-day mastery ladder)]] — **start here**; setup checklist, eight daily skills with cold drills and solo pass checks, all six tutor prompts, four role-play personas, and the D+1/D+3/D+7/D+16 tracker.
- [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/01_End_To_End_ML_Pipelines_And_Feature_Engineering|01 — End-to-end ML pipelines and feature engineering]] — the first chapter of Theme 1.

## The 60-second mental model

A classical ML project is a **funnel of decisions**, each of which can silently invalidate the next: define the task and the loss **before** touching the model, split a test set once and lock it, fit every imputation, scaling, and encoding step **only** on training folds, select the estimator and metric that match the asymmetric cost of mistakes, and then diagnose the fitted model with learning curves, residual analysis, calibration curves, and feature importances. On tabular data the winning sequence is usually **clean pipeline → linear or tree baseline → gradient-boosted trees → calibration and threshold tuning → error analysis**, with unsupervised tools (PCA, t-SNE, UMAP, clustering, anomaly detection) used for exploration, compression, and leakage-free feature construction [1][2][4].

```mermaid
flowchart TD
    A["Frame the task: T, P, and the cost of errors"] --> B["Stratified train / validation / test split — lock the test set"]
    B --> C["Preprocessing pipeline: impute, scale, encode, transform"]
    C --> D{"Supervised or unsupervised?"}
    D -->|"Supervised: regression or classification"| E["Linear baseline: Ridge, Lasso, Logistic"]
    D -->|"Supervised: nonlinear"| F["Tree ensembles: Random Forest, AdaBoost, Gradient Boosting, XGBoost"]
    E --> G["Cross-validation and hyperparameter search inside the pipeline"]
    F --> G
    G --> H["Diagnose: learning curves, PR / ROC, calibration, SHAP"]
    H -->|"variance high"| I["Regularize, prune, add data, or average ensembles"]
    H -->|"bias high"| J["Add features, interactions, or a stronger model"]
    I --> H
    J --> H
    H --> K["Final test-set evaluation and threshold choice"]
    D -->|"Unsupervised: structure or compression"| L["PCA, random projection, LLE, t-SNE, UMAP"]
    D -->|"Unsupervised: grouping or anomalies"| M["K-Means, DBSCAN, hierarchical, GMM density"]
    L --> N["Feed compact features back into supervised pipeline"]
    M --> N
    N --> C
```

*Figure 1: The master architecture of the course. Supervised work flows from framing and splitting through a fitted preprocessing pipeline to linear baselines and tree ensembles, then loops between diagnosis and remedies until the locked test set is evaluated once; unsupervised methods either compress or group data and feed features back into the supervised pipeline [1][2][4].*

## Theme 1 — Pipelines and supervised learning

*Prevent leakage, encode features reproducibly, choose metrics that survive class imbalance, and understand linear, regularized, and logistic models from first principles.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/01_End_To_End_ML_Pipelines_And_Feature_Engineering\|01 — End-to-end ML pipelines and feature engineering]] | Frame a project with task, performance measure, and error cost; perform stratified splitting; prevent train/test leakage; build `Pipeline` and `ColumnTransformer` objects with imputation, log/power transforms, one-hot and target encoding; run cross-validation and `GridSearchCV` / `RandomizedSearchCV` without refitting outside the folds. |
| [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/02_Classification_PR_ROC_And_Probability_Calibration\|02 — Classification, PR/ROC, and probability calibration]] | Read confusion matrices; compute precision, recall, F1, and threshold trade-offs; explain why ROC-AUC misleads under severe class imbalance and PR-AUC does not; choose OvR vs OvO multiclass; score probabilities with Brier score and calibrate them with Platt scaling or isotonic regression. |
| [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/03_Linear_Regularized_And_Logistic_Models\|03 — Linear, regularized, and logistic models]] | Compare the normal equation, SVD, batch, mini-batch, and SGD; fit polynomial regression and read learning curves; explain Ridge $\ell_2$ vs Lasso $\ell_1$ sparsity geometry vs ElasticNet; apply early stopping; derive and train logistic and softmax cross-entropy regression. |

## Theme 2 — Ensembles, manifolds, and clustering

*Combine weak learners into strong ones, explain their predictions with SHAP, compress high-dimensional data without losing structure, and detect groups and anomalies without labels.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/01_Decision_Trees_Random_Forests_And_Gradient_Boosting\|01 — Decision trees, random forests, and gradient boosting]] | Train CART trees with Gini or entropy splitting; regularize depth and leaf size; derive Bagging and out-of-bag error; build Random Forests; explain AdaBoost and Gradient Boosted Trees; write the XGBoost second-order Taylor objective; contrast LightGBM leaf-wise growth; interpret predictions with SHAP Shapley values. |
| [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/02_Manifold_Learning_Kernel_PCA_tSNE_And_UMAP\|02 — Manifold learning, kernel PCA, t-SNE, and UMAP]] | Explain the curse of dimensionality and the Johnson-Lindenstrauss bound; apply randomized, incremental, and kernel PCA; run LLE; derive t-SNE's KL objective and explain perplexity and crowding traps; describe UMAP's fuzzy topological construction. |
| [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/03_Unsupervised_Clustering_KMeans_DBSCAN_And_Anomaly_Detection\|03 — Unsupervised clustering, K-Means, DBSCAN, and anomaly detection]] | Run K-Means and K-Means++; compare inertia with silhouette score; use mini-batch K-Means; apply DBSCAN density reachability and hierarchical clustering; fit Gaussian mixture models for density-based anomaly detection and Bayesian GMMs. |

## Canonical atomic concepts

Every chapter links the following single-source-of-truth notes in `02_Atomic_Concepts/` for deep mechanics, formulas, and worked code instead of duplicating the full deep dive:

- [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]] — estimators, evaluation design, leakage, and drift in one reference.
- [[AI/02_Atomic_Concepts/01_Foundations/Ensemble_Methods_Gradient_Boosting_And_Feature_Engineering|Ensemble Methods, Gradient Boosting, and Feature Engineering]] — bagging, boosting, XGBoost, SHAP, and feature engineering reference.
- [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]] — linear algebra, SVD, probability, and optimization foundations.
- [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability Distributions, Bayesian Inference, and Information Theory]] — entropy, KL divergence, and likelihood foundations for trees, t-SNE, and GMMs.
- [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]] — how the same loss and gradient mechanics scale to neural networks.

## How this course connects to the rest of Learning/AI

- [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] — the linear algebra, calculus, and optimization behind the normal equation, PCA, SVD, and EM.
- [[AI/01_Courses/AI_From_Scratch/INDEX|AI from Scratch]] — the broader track whose evaluation chapter this course grounds in working code.
- [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] — Stage 2 continuation: neural networks, optimization, and generalization pick up where regularized linear models and learning curves leave off.
- [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]] — embeddings are manifold-learning and compression ideas applied to discrete text.

## References

[1] Aurélien Géron (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* (3rd ed.). O'Reilly Media. ISBN 978-1-098-12597-4. — Primary textbook for Part I, Chapters 1–9.

[2] Tianqi Chen, Carlos Guestrin (2016). *XGBoost: A Scalable Tree Boosting System.* arXiv:1603.02754. https://arxiv.org/abs/1603.02754 — second-order Taylor objective, regularized tree boosting, and weighted quantile sketch.

[3] Scott Lundberg, Su-In Lee (2017). *A Unified Approach to Interpreting Model Predictions.* arXiv:1705.07874. https://arxiv.org/abs/1705.07874 — SHAP values from Shapley values with local accuracy and consistency.

[4] Leland McInnes, John Healy, James Melville (2018). *UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction.* arXiv:1802.03426. https://arxiv.org/abs/1802.03426 — fuzzy simplicial set manifold learning and the UMAP algorithm.

[5] Corinna Cortes, Vladimir Vapnik (1995). *Support-Vector Networks.* Machine Learning, 20(3), 273–297. DOI: 10.1007/BF00994018 — margin maximization and support vectors.

[6] Karl Pearson (1901). *On Lines and Planes of Closest Fit to Systems of Points in Space.* Philosophical Magazine, 2(11), 559–572 — original principal component construction.

[7] A. P. Dempster, N. M. Laird, D. B. Rubin (1977). *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B, 39(1), 1–38 — EM algorithm underlying Gaussian mixture fitting.

[8] Mikhail Belkin, Daniel Hsu, Siyuan Ma, Soumik Mandal (2018). *Reconciling modern machine learning practice and the bias-variance trade-off.* arXiv:1812.11118. https://arxiv.org/abs/1812.11118 — double-descent reconciliation of classical bias-variance with modern practice.
