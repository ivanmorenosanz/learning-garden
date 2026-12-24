---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Aurélien Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., O'Reilly, 2022), Chapter 9"
  - "A. P. Dempster, N. M. Laird, D. B. Rubin (1977), Maximum Likelihood from Incomplete Data via the EM Algorithm"
related:
  - "[[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/03_Density_Estimation_With_GMMs_And_EM|Density Estimation with GMMs and EM]]"
tags:
  - ai
  - machine-learning
  - classical-ml
  - clustering
  - kmeans
  - dbscan
  - gaussian-mixtures
  - anomaly-detection
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Unsupervised clustering, K-Means, DBSCAN, and anomaly detection

> Up: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]] · Theme: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On#Theme 2 — Ensembles, manifolds, and clustering|Ensembles, manifolds, and clustering]] · Prev: [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/02_Manifold_Learning_Kernel_PCA_tSNE_And_UMAP|02 — Manifold learning, kernel PCA, t-SNE, and UMAP]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning — Stage 2]]

> [!abstract] Abstract
> Unsupervised learning extracts structure without labels: clustering partitions instances by similarity, while density estimation scores how typical a point is and therefore flags anomalies. Géron's Chapter 9 develops K-Means and K-Means++ seeding, evaluates clusters with inertia, silhouette score, and label-based consensus metrics, scales with mini-batch K-Means, covers density-based DBSCAN with core, border, and noise points, describes agglomerative hierarchical clustering, and closes with Gaussian mixture models (GMMs) fitted by the expectation-maximization algorithm [1][2]. GMMs provide soft cluster assignments and a generative density that detects anomalies via low-likelihood thresholds, while Bayesian GMMs with Dirichlet-process priors infer the effective number of components automatically [1]. The scope is the unsupervised toolkit that completes classical ML and prepares the transition to deep learning.

**In one sentence:** This chapter teaches you to cluster data with K-Means, DBSCAN, hierarchical methods, and Gaussian mixtures, to score cluster quality honestly, and to detect anomalies with density thresholds.

**If you remember only one thing:** Clustering has no ground-truth label — evaluate clusters with the silhouette score and downstream usefulness rather than inertia alone, choose density-based DBSCAN when clusters have irregular shapes and noise, and use GMMs when clusters are elliptical or you need soft assignments and anomaly scores.

> [!info] New to unsupervised clustering?
> Imagine sorting laundry with no instructions. **K-Means** is picking $k$ piles and assigning each garment to the nearest pile center, then recomputing centers until stable. **DBSCAN** instead groups garments that are "close enough" into dense neighborhoods and leaves lone socks as noise — no $k$ needed. A **Gaussian mixture** models each pile as a soft cloud with its own center, shape, and orientation, so a garment between two clouds gets partial membership and an unusually isolated garment gets a low density score.

## 1. K-Means, K-Means++, inertia, and silhouette evaluation

K-Means partitions $m$ instances into $k$ clusters by minimizing **inertia**, the sum of squared distances to the nearest centroid:

$$
\mathrm{Inertia} = \sum_{i=1}^{m} \min_{j=1..k} \left\| x^{(i)} - \mu_j \right\|^2
$$

| Symbol | Meaning |
| --- | --- |
| $x^{(i)}$ | Feature vector of instance $i$ |
| $\mu_j$ | Centroid (mean) of cluster $j$ |
| $k$ | Number of clusters chosen by the user |

The algorithm alternates two steps: assign each point to its nearest centroid, then recompute centroids as the mean of assigned points until assignments stop changing. Lloyd's algorithm is guaranteed to decrease inertia monotonically and converge to a local optimum, so initialization matters. **K-Means++** chooses initial centroids with probability proportional to squared distance to already-chosen centroids, reducing the odds of poor local minima; scikit-learn uses it by default with `n_init=10` restarts [1]. K-Means assumes roughly spherical, similarly sized clusters, requires feature scaling, and can be trapped by elongated or nested shapes.

Inertia decreases monotonically as $k$ grows and reaches zero when $k = m$, so it cannot select $k$ by minimization. The **silhouette score** compares each point's mean intra-cluster distance $a(i)$ with its mean distance to the nearest other cluster $b(i)$:

$$
s(i) = \frac{b(i) - a(i)}{\max\left(a(i), b(i)\right)} \in [-1, 1]
$$

| Symbol | Meaning |
| --- | --- |
| $a(i)$ | Mean distance from point $i$ to other points in its own cluster |
| $b(i)$ | Mean distance from point $i$ to points in the nearest other cluster |
| $s(i)$ | Silhouette coefficient; near 1 well-clustered, near 0 boundary, negative misassigned |

The **elbow method** plots inertia against $k$ and looks for a bend, but the bend is ambiguous; silhouette score is quantitative but costs $O(m^2)$ unless sampled. When ground-truth labels exist for validation, external metrics include adjusted Rand index, normalized mutual information, and homogeneity/completeness; V-measure is their harmonic mean. Silhouette is geometry-only and can prefer convex clusters even when a density-based grouping is more useful.

```python
import numpy as np
from sklearn.datasets import make_blobs
from sklearn.cluster import KMeans, MiniBatchKMeans
from sklearn.metrics import silhouette_score

X, y_true = make_blobs(n_samples=1500, centers=4, cluster_std=0.8, random_state=42)
for k in range(2, 7):
    km = KMeans(n_clusters=k, n_init=10, random_state=42).fit(X)
    s = silhouette_score(X, km.labels_, sample_size=500, random_state=42)
    print(f"k={k}: inertia={km.inertia_:.1f} silhouette={s:.3f}")

kmeans = KMeans(n_clusters=4, n_init=10, random_state=42).fit(X)
centroids = kmeans.cluster_centers_

mbk = MiniBatchKMeans(n_clusters=4, batch_size=256, n_init=3, random_state=42).fit(X)
print("mini-batch inertia:", round(mbk.inertia_, 1), "full inertia:", round(kmeans.inertia_, 1))
```

**Mini-batch K-Means** updates centroids using random mini-batches rather than the full dataset, trading a small inertia increase for much lower memory and compute per iteration — the right choice for millions of points [1]. Hard assignment is a limitation for overlapping clusters; GMMs in section 4 provide soft assignments and elliptical covariance.

```mermaid
flowchart TD
    Q["Goal: group unlabeled points"] --> SHAPE{"Cluster shape and noise"}
    SHAPE -->|"roughly spherical, known k, large data"| KM["K-Means with K-Means++, n_init restarts"]
    SHAPE -->|"huge dataset, streaming or memory bound"| MBK["MiniBatch KMeans with batch_size"]
    SHAPE -->|"irregular shapes, arbitrary k, explicit noise"| DBSCAN["DBSCAN: eps and min_samples density"]
    SHAPE -->|"hierarchical structure or dendrogram needed"| HC["Agglomerative clustering with linkage and distance threshold"]
    SHAPE -->|"elliptical or overlapping clusters, soft assignment"| GMM["Gaussian Mixture via EM; BIC or Bayesian GMM for k"]
    KM --> EVAL["Evaluate: silhouette on sample, elbow, external metrics if labels exist"]
    MBK --> EVAL
    DBSCAN --> EVAL
    HC --> EVAL
    GMM --> ANOM["GMM density threshold for anomaly detection"]
    EVAL --> DOWN["Validate against downstream task or domain review"]
```

*Figure 1: Choosing an unsupervised clustering method. The decision depends on cluster geometry, need for a noise class, data scale, and whether soft assignments or densities are required [1].*

> [!warning] Technical rigor note
> Silhouette score is computed with Euclidean distance after standardization and therefore assumes convex, similarly dense clusters; it can rank $k=2$ above the true $k=4$ when clusters have unequal variance, and on high-dimensional data all pairwise distances concentrate [1]. Always scale features, inspect clusters in 2D with PCA only for visualization, and never call a cluster "the customer segment" without a downstream validation such as retention uplift or business review. K-Means cluster labels are permutation-invariant and unstable across random seeds; report stability across seeds before trusting a segmentation.

Before moving on, test how inertia and silhouette disagree on model selection.

> [!question]- Think first: Inertia values for $k = 1..5$ are 1200, 850, 800, 790, 770 while silhouette scores are 0.30, 0.62, 0.48, 0.40, 0.36. Which $k$ do you choose and why not $k = 5$?
> **Solution:** Choose $k = 2$, which maximizes silhouette at 0.62. Inertia always decreases with more clusters and would push toward $k = 5$ (or $k = m$ with zero inertia), but that over-segments the data; silhouette penalizes putting points in the wrong cluster because $a(i)$ approaches $b(i)$ when true clusters are split.

## 2. Density-based clustering: DBSCAN and hierarchical clustering

**DBSCAN** defines clusters as connected regions of high density. Given radius $\varepsilon$ (`eps`) and minimum neighborhood size `min_samples`, each point is a **core point** if at least `min_samples` points lie within distance $\varepsilon$ (including itself). Points within $\varepsilon$ of a core point are **density-reachable**; transitively reachable core points form a cluster. Points not density-reachable from any core point are labeled **noise** ($-1$). Border points are within $\varepsilon$ of a core point but have fewer than `min_samples` neighbors themselves.

DBSCAN discovers arbitrary non-convex shapes such as moons and spirals, determines the number of clusters automatically, and explicitly flags outliers. Its weakness is a single global $\varepsilon$: when clusters have very different densities, no threshold works everywhere, and in high dimensions distances concentrate, so `eps` tuning becomes fragile [1].

```python
from sklearn.cluster import DBSCAN, AgglomerativeClustering
from sklearn.datasets import make_moons
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

Xm, ym = make_moons(n_samples=600, noise=0.06, random_state=42)
db = make_pipeline(StandardScaler(), DBSCAN(eps=0.25, min_samples=5)).fit(Xm)
labels = db[-1].labels_
print("clusters:", len(set(labels)) - (1 if -1 in labels else 0), "noise points:", int((labels == -1).sum()))

agg = AgglomerativeClustering(n_clusters=None, distance_threshold=0.6, linkage="ward")
agg_labels = agg.fit_predict(StandardScaler().fit_transform(Xm))
print("hierarchical found clusters:", len(set(agg_labels)))
```

**Hierarchical clustering** builds a tree (dendrogram) bottom-up: start with every point in its own cluster, repeatedly merge the two closest clusters by a **linkage** criterion — `ward` minimizes within-cluster variance increase, `average` uses mean pairwise distance, `complete` uses maximum pairwise distance, `single` uses minimum distance and can chain long thin clusters. Cutting the dendrogram at a distance threshold or requesting `n_clusters` yields flat clusters. Agglomerative clustering costs $O(m^2)$ memory and time for naive implementations, so it is limited to moderate datasets; `connectivity` matrices can impose spatial constraints.

*Table 1: Clustering algorithms compared on geometry, hyperparameters, and failure modes [1].*

| Algorithm | Hyperparameters | Cluster geometry | Noise handling | Main failure mode |
| --- | --- | --- | --- | --- |
| K-Means | $k$, `n_init` | Convex, isotropic, similar size | None | Elongated or nested clusters; local minima |
| Mini-batch K-Means | $k$, `batch_size` | Same as K-Means | None | Slight inertia loss; sensitive to batch size |
| DBSCAN | `eps`, `min_samples` | Arbitrary non-convex | Explicit label $-1$ | Varying density across clusters; high dimension |
| Hierarchical (agglomerative) | `n_clusters` or `distance_threshold`, `linkage` | Depends on linkage; `ward` convex | None | $O(m^2)$ memory; early merge errors irreversible |
| Gaussian mixture | $k$, covariance type, `reg_covar` | Full elliptical covariance | Low-likelihood threshold | Singular covariance; local optima; needs $k$ or BIC |
| Bayesian GMM | `n_components`, `weight_concentration_prior` | Elliptical, variable number active | Low-likelihood threshold | Prior sensitivity; converged components can still overfit |

## 3. Gaussian mixture models and anomaly detection

A **Gaussian mixture model** assumes data is drawn from a mixture of $K$ multivariate Gaussians with mixing weights $\pi_k$, means $\mu_k$, and covariance matrices $\Sigma_k$:

$$
p(x) = \sum_{k=1}^{K} \pi_k \, \mathcal{N}\left( x \mid \mu_k, \Sigma_k \right), \qquad
\sum_{k=1}^{K} \pi_k = 1
$$

| Symbol | Meaning |
| --- | --- |
| $\pi_k$ | Mixing weight (prior probability) of component $k$ |
| $\mu_k$ | Mean vector of component $k$ |
| $\Sigma_k$ | Covariance matrix of component $k$, controlling spread and orientation |
| $\mathcal{N}(x \mid \mu_k, \Sigma_k)$ | Multivariate Gaussian density |

Parameters are estimated by **expectation-maximization (EM)** [2]. The E-step computes for every point the responsibility $\gamma_{i,k}$ that component $k$ generated it:

$$
\gamma_{i,k} = \frac{\pi_k \, \mathcal{N}\left(x_i \mid \mu_k, \Sigma_k\right)}{\sum_{j=1}^{K} \pi_j \, \mathcal{N}\left(x_i \mid \mu_j, \Sigma_j\right)}
$$

The M-step re-estimates weights $\pi_k = \frac{1}{m}\sum_i \gamma_{i,k}$, means $\mu_k = \frac{\sum_i \gamma_{i,k} x_i}{\sum_i \gamma_{i,k}}$, and covariances $\Sigma_k$ from the same weighted statistics. The objective is the log-likelihood $\sum_i \log p(x_i)$, which EM increases monotonically but only to a local optimum; `n_init` restarts and `init_params="kmeans"` mitigate that. Covariance types trade flexibility against parameters: `"full"` learns any ellipse orientation and shape, `"tied"` shares one covariance across components, `"diagonal"` and `"spherical"` restrict structure for high dimensions.

GMMs yield two unsupervised outputs that K-Means cannot. **Soft clustering**: `predict_proba` gives responsibilities, so overlapping points get mixed membership. **Density estimation / anomaly detection**: `score_samples(X)` returns the log density $\log p(x)$; a threshold such as the 1st or 5th percentile of training log densities flags points in low-density regions as anomalies. This is exactly how Géron detects anomalies in the California housing or synthetic Gaussian data: fit a GMM, choose a density threshold from the training or validation distribution, and label points below it [1]. Note that this flags *statistical* outliers relative to the fitted density, not necessarily erroneous or fraudulent points.

```python
from sklearn.mixture import GaussianMixture, BayesianGaussianMixture
from sklearn.metrics import roc_auc_score

gmm = GaussianMixture(n_components=4, covariance_type="full", n_init=5, reg_covar=1e-4, random_state=42)
gmm.fit(X)
log_density = gmm.score_samples(X)
threshold = np.percentile(log_density, 2)          # flag bottom 2% as anomalies
anomalies = log_density < threshold
print("soft responsibilities shape:", gmm.predict_proba(X[:3]).round(2))
print("anomaly fraction:", anomalies.mean(), "BIC:", round(gmm.bic(X), 1))

# Bayesian GMM infers effective number of components via Dirichlet-process prior
bgmm = BayesianGaussianMixture(n_components=10, weight_concentration_prior_type="dirichlet_process",
                               weight_concentration_prior=1e-3, n_init=3, random_state=42)
bgmm.fit(X)
print("active components:", int((bgmm.weights_ > 0.01).sum()))
```

*Table 2: Gaussian mixture covariance types and their bias–variance trade-offs for clustering and density estimation.*

| `covariance_type` | Parameters per component | Cluster shape | Best when |
| --- | --- | --- | --- |
| `"spherical"` | 1 variance scalar | Circular, isotropic | Features standardized and clusters roughly round |
| `"diagonal"` | $d$ variances | Axis-aligned ellipse | Features have different scales but little correlation |
| `"tied"` | One shared $d \times d$ matrix | Ellipse with common orientation | All clusters share orientation and shape |
| `"full"` | $d \times d$ covariance | Arbitrarily rotated ellipse | Correlated features and differently oriented clusters; needs more data |

**Bayesian GMM** places a Dirichlet-process prior over mixing weights (`weight_concentration_prior_type="dirichlet_process"`), which allows the effective number of components to grow or shrink with the data; components not supported by data receive weights near zero [1]. A small concentration prior encourages fewer active components, while a large `weight_concentration_prior` spreads weight over many. Choose $K$ for standard GMM via BIC or AIC (BIC penalizes parameters more strongly), and inspect whether Bayesian GMM's active components are stable across seeds and priors.

```mermaid
flowchart TD
    D["Unlabeled data"] --> FIT["Fit GaussianMixture / BayesianGaussianMixture"]
    FIT --> E["E-step: responsibilities gamma_ik for every point and component"]
    E --> M["M-step: update weights pi_k, means mu_k, covariances Sigma_k"]
    M --> CHECK{"Log-likelihood converged?"}
    CHECK -->|"no"| E
    CHECK -->|"yes"| OUT1["Cluster assignment: argmax responsibility or soft predict_proba"]
    CHECK -->|"yes"| OUT2["Density score: log p(x) via score_samples"]
    OUT2 --> THR["Threshold from training/validation percentile"]
    THR --> ANOM["Flag low-density points as anomalies"]
    OUT1 --> BIC["Select K by BIC or use Bayesian GMM Dirichlet prior"]
```

*Figure 2: Gaussian mixture clustering and anomaly detection. EM alternates responsibility computation and parameter updates; fitted densities provide both soft cluster memberships and anomaly scores [1][2].*

Bad:

```python
# Choosing k by minimizing inertia, and labeling anomaly score as fraud.
best = min(range(1, 20), key=lambda k: KMeans(n_clusters=k, random_state=0).fit(X).inertia_)
print("chosen k:", best)                             # always 19 here, zero inertia

anomalies = gmm.score_samples(X) < np.percentile(gmm.score_samples(X), 5)
print("fraud detected:", anomalies.sum())            # statistical outlier, not fraud
```

Good:

```python
# Select k by silhouette on a sample and BIC; validate anomalies with labeled data or humans.
sil = {k: silhouette_score(X, KMeans(n_clusters=k, n_init=10, random_state=0).fit_predict(X),
                           sample_size=500, random_state=0) for k in range(2, 8)}
best_k = max(sil, key=sil.get)

# If a small labeled anomaly set exists, evaluate the density threshold with ROC-AUC or PR-AUC.
```

> [!question]- Think first: Two clusters overlap strongly and have different covariance orientations. K-Means assigns every point hard to one cluster; which GMM feature models this, and how would you detect a point lying between both clusters?
> **Solution:** Use `covariance_type="full"` so each component has its own oriented covariance ellipse, and use `predict_proba`: a point between overlapping clusters receives responsibilities near 0.5/0.5 instead of an arbitrary hard label. Its density may still be reasonable because both components contribute, unlike a point far from both components whose log density falls below the threshold.

Now test how two clustering algorithms can both claim to be right on the same data.

> [!question]- Think first: DBSCAN labels 15 \% of a dataset as noise on a low-density feature region, but K-Means finds four clean clusters. Which result do you trust for segmenting customer baskets?
> **Solution:** Neither automatically. DBSCAN's global `eps` may be too tight for sparse legitimate regions, turning them into noise; K-Means imposes four convex clusters even if true groups are non-convex. Inspect the labeled noise points and try varying `eps`, `min_samples`, and scaling, or fit a GMM and compare silhouette on the non-noise subset and business interpretability before deciding; 15 \% noise is usually a tuning signal, not a finding.

## Key takeaways

- K-Means minimizes inertia by alternating assignments and centroid updates; K-Means++ seeding and `n_init` restarts reduce local-minima risk.
- Inertia decreases with $k$ and cannot choose $k$; use silhouette score, elbow inspection, and downstream validation instead.
- Mini-batch K-Means trades a little inertia for large-scale efficiency on millions of points.
- DBSCAN finds arbitrary-shaped clusters and explicit noise via `eps` and `min_samples` core-point density, but struggles with varying density and high dimension.
- Hierarchical clustering builds a dendrogram with `ward`, `average`, `complete`, or `single` linkage; it costs $O(m^2)$ and early merges are irreversible.
- Gaussian mixtures model elliptical, overlapping clusters with soft responsibilities via EM, fit with `full`, `tied`, `diagonal`, or `spherical` covariance.
- GMM `score_samples` yields log densities for anomaly detection by thresholding low-density points; anomalies are statistical outliers, not automatically errors or fraud.
- Bayesian GMMs with Dirichlet-process priors infer the effective number of components; compare with BIC-selected standard GMMs.

## Chapter exam

Pass bar: complete Day 7 of [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00_Study_Plan]] before taking this exam. Answer all seven questions with notes and AI closed.

### Question 1

Three points are at $(0,0)$, $(2,0)$, and $(10,0)$. K-Means runs with $k=2$, initialized with centroids at $(0,0)$ and $(10,0)$. Perform one iteration by hand and compute inertia.

> [!success]- Show solution
> **Answer:** Assignments: $(0,0)\to(0,0)$, $(2,0)\to(0,0)$, $(10,0)\to(10,0)$. New centroids: $(1,0)$ and $(10,0)$. Inertia $= 1^2 + 1^2 + 0^2 = 2$. The next iteration keeps the same assignments, so convergence is reached.
>
> **Why:** K-Means minimizes within-cluster squared distance; the centroid of assigned points is their mean, which is the optimal center for squared Euclidean error.

### Question 2

Why does inertia reach zero at $k=m$, and what does that imply for selecting $k$?

> [!success]- Show solution
> **Answer:** With one cluster per point, every centroid equals its point and every squared distance is zero. Inertia therefore decreases monotonically with $k$ and cannot be minimized to select $k$; choose $k$ by silhouette, BIC (for GMM), or downstream performance.
>
> **Why:** Inertia measures only compactness, not separation; more clusters always reduce compactness trivially.

### Question 3

Define core point, border point, and noise point in DBSCAN with `eps=0.5`, `min_samples=4`.

> [!success]- Show solution
> **Answer:** A core point has at least 4 points (including itself) within radius 0.5. A border point has fewer than 4 neighbors within 0.5 but lies within 0.5 of a core point and joins that cluster. A noise point is neither core nor within 0.5 of a core point and receives label $-1$.
>
> **Why:** Clusters are maximal density-connected sets; reachability requires passing through core points, which prevents thin bridges of low density from merging clusters.

### Question 4

A GMM with `covariance_type="spherical"` fits a dataset with strongly correlated features and elongated clusters. Predict the failure and the fix.

> [!success]- Show solution
> **Answer:** Spherical covariance forces isotropic, circular components and ignores feature correlation, so elongated clusters are split or merged incorrectly. Use `covariance_type="full"` (or `"tied"` if components share orientation) so each component learns a rotated elliptical covariance; add `reg_covar` if covariance becomes singular.
>
> **Why:** Full covariance models off-diagonal correlation and per-component rotation; regularization prevents near-zero eigenvalues on overlapping or sparse data.

### Question 5

Derive the E-step responsibility for a two-component GMM and explain why responsibilities are not hard labels.

> [!success]- Show solution
> **Answer:** For point $x_i$, $\gamma_{i,1} = \pi_1 \mathcal{N}(x_i\mid\mu_1,\Sigma_1) / [\pi_1 \mathcal{N}(x_i\mid\mu_1,\Sigma_1) + \pi_2 \mathcal{N}(x_i\mid\mu_2,\Sigma_2)]$ and $\gamma_{i,2} = 1 - \gamma_{i,1}$. It is the posterior probability that component 1 generated $x_i$ under the mixture model, so an ambiguous point can be 0.5/0.5 rather than forced into one cluster.
>
> **Why:** Responsibilities are soft sufficient statistics for the EM M-step; hard assignment would discard uncertainty and reduce to a K-Means-like update.

### Question 6

How does Bayesian GMM differ from selecting $K$ by BIC for a dataset with an unknown number of clusters?

> [!success]- Show solution
> **Answer:** Bayesian GMM places a Dirichlet-process prior over weights and fits a generously large `n_components`; the prior shrinks unsupported component weights toward zero, so the number of active components is inferred jointly. BIC fits several fixed-$K$ models and chooses the best penalized likelihood; both should be checked for stability across seeds and priors.
>
> **Why:** The Dirichlet-process prior is a shrinkage mechanism over component weights, while BIC adds an explicit complexity penalty to the maximized likelihood.

### Question 7

A team uses GMM `score_samples` to flag "fraud" in a transaction dataset and deploys the 2nd-percentile threshold. List two evaluation steps they skipped.

> [!success]- Show solution
> **Answer:** First, they assumed low density equals fraud without validating against labeled fraud or human review; anomalies may be legitimate high-value or seasonal transactions. Second, the threshold was chosen from the training density distribution without a held-out validation set or a cost analysis of false positives versus false negatives; they should compute PR-AUC on labeled outliers, inspect samples near the threshold, and choose the threshold on validation data under the business cost model.
>
> **Why:** Density anomaly detection is unsupervised and distribution-dependent; deployment requires label validation, threshold calibration on held-out data, and monitoring for drift in the density model.

## References

[1] Aurélien Géron (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* (3rd ed.), Chapter 9. O'Reilly Media. ISBN 978-1-098-12597-4. — K-Means, K-Means++, inertia and silhouette, mini-batch K-Means, DBSCAN, hierarchical clustering, Gaussian mixtures, Bayesian GMMs, and anomaly detection.

[2] A. P. Dempster, N. M. Laird, D. B. Rubin (1977). *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B, 39(1), 1–38 — expectation-maximization algorithm underlying Gaussian mixture fitting.

**Next chapter:** Stage 1B is complete. Continue to [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning — Stage 2]], starting with [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks|01 — Supervised learning: shallow and deep networks]].
