---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Aurélien Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., O'Reilly, 2022), Chapter 8"
  - "Karl Pearson (1901), On Lines and Planes of Closest Fit to Systems of Points in Space"
  - "Leland McInnes, John Healy, James Melville (2018), UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction, arXiv:1802.03426"
related:
  - "[[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability Distributions and Information Theory]]"
tags:
  - ai
  - machine-learning
  - classical-ml
  - dimensionality-reduction
  - pca
  - tsne
  - umap
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Manifold learning, kernel PCA, t-SNE, and UMAP

> Up: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]] · Theme: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On#Theme 2 — Ensembles, manifolds, and clustering|Ensembles, manifolds, and clustering]] · Prev: [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/01_Decision_Trees_Random_Forests_And_Gradient_Boosting|01 — Decision trees, random forests, and boosting]] · Next: [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/03_Unsupervised_Clustering_KMeans_DBSCAN_And_Anomaly_Detection|03 — Unsupervised clustering, K-Means, DBSCAN, and anomaly detection]]

> [!abstract] Abstract
> High-dimensional data concentrate near the shell of the unit cube, so pairwise distances lose contrast and density-based intuition fails — the curse of dimensionality. Géron's Chapter 8 answers with projections: linear **principal component analysis** finds the orthogonal subspace minimizing reconstruction error [1][2], randomized and incremental PCA scale it, kernel PCA extends it to nonlinear manifolds, and random projections preserve distances by the Johnson-Lindenstrauss lemma [1]. Nonlinear manifold methods — LLE, t-SNE, and UMAP — embed data by preserving local neighborhoods: t-SNE minimizes a Kullback-Leibler divergence between Gaussian input and Student-t embedding affinities, while UMAP constructs fuzzy simplicial sets over a Riemannian metric estimated from local distances [1][3]. The scope is dimensionality reduction for visualization, compression, denoising, and leakage-free feature construction, with explicit warnings about misreading two-dimensional embeddings.

**In one sentence:** This chapter teaches you when and how to compress or visualize high-dimensional data with PCA, kernel PCA, LLE, t-SNE, and UMAP — and which distances in their outputs you are allowed to trust.

**If you remember only one thing:** PCA is linear, global, invertible-in-subspace, and safe for features; t-SNE and UMAP are nonlinear, local, non-parametric-on-new-data visualization tools whose between-cluster distances and cluster sizes are not quantitative.

> [!info] New to dimensionality reduction?
> Picture a sheet of paper folded and crumpled into a ball, then pushed into three-dimensional space. High-dimensional data often lies on a lower-dimensional **manifold** like that sheet: locally flat, globally curved. PCA finds the flat viewing angle from which the sheet looks widest; LLE, t-SNE, and UMAP try to *unfold* the crumpled sheet so nearby points on the paper stay nearby in a flat two-dimensional map.

## 1. Curse of dimensionality and random projections

In one dimension, the unit interval $[0, 1]$ has length 1; in $d$ dimensions the unit hypercube has $2^d$ corners and almost all of its volume lies near its surface: the fraction of volume within distance $\epsilon$ of the boundary is $1 - (1 - 2\epsilon)^d$, which approaches 1 rapidly as $d$ grows. For example, with $\epsilon = 0.01$ and $d = 1000$, essentially no volume remains in the interior. Distances concentrate: the ratio of nearest to farthest neighbor distance approaches 1, so Euclidean distance and density thresholds become uninformative unless the data lies on a lower-dimensional manifold.

A **random projection** maps $\mathbb{R}^d \to \mathbb{R}^{d'}$ with a random matrix whose entries are i.i.d. Gaussian or sparse, preserving pairwise distances with high probability. The **Johnson-Lindenstrauss lemma** guarantees that for $m$ points and distortion $\epsilon \in (0, 1)$, choosing

$$
d' \geq \frac{8 \ln m}{\epsilon^2}
$$

suffices to embed all pairwise distances within factor $1 \pm \epsilon$ with high probability. The dependence on $m$ is only logarithmic, so even a few thousand points need far fewer than the original dimensions; scikit-learn exposes this bound in `johnson_lindenstrauss_min_dim(m, eps)`.

*Table 1: Dimensionality-reduction methods, what structure they preserve, and whether they support new data [1][3].*

| Method | Type | Objective / preserved quantity | Scales with new points (`transform`)? | Main use |
| --- | --- | --- | --- | --- |
| Randomized PCA | Linear, global | Top variance directions / reconstruction error | Yes, via learned components | Compression, denoising, feature extraction |
| Incremental PCA | Linear, batch | Same objective, fit in mini-batches | Yes | Out-of-core large datasets |
| Kernel PCA | Nonlinear, global | Variance in kernel feature space | Yes, via kernel with training data | Nonlinearly separable structure, denoising |
| Random projection | Linear, random | Approximate pairwise distances (JL bound) | Yes, fixed random matrix | Fast preprocessing when d is small vs n |
| LLE | Nonlinear, local | Local linear reconstruction weights | No (`fit_transform` only) | Manifold unfolding on dense data |
| t-SNE | Nonlinear, local | KL divergence between neighbor affinities | No (`fit_transform` only) | 2D/3D visualization only |
| UMAP | Nonlinear, local | Fuzzy topological cross-entropy | Limited transform with learned graph | 2D/3D visualization and exploratory clustering |

## 2. PCA: principal components, SVD, and variants

PCA finds orthonormal directions $w_1, \ldots, w_d$ ordered by variance of the centered projection $X w_i$, which is equivalent to minimizing average squared reconstruction error. The first principal component solves

$$
w_1 = \arg\max_{\|w\|=1} \frac{1}{m}\sum_{i=1}^{m} \left( x^{(i)\top} w \right)^2, \qquad
X = U \Sigma V^{\top}, \qquad C = \frac{1}{m-1} X^{\top} X = V \frac{\Sigma^2}{m-1} V^{\top}
$$

| Symbol | Meaning |
| --- | --- |
| $X$ | Centered data matrix ($m$ instances, $d$ features) |
| $w_i$ | $i$-th principal component direction (column of $V$) |
| $\sigma_i^2 / (m-1)$ | Variance explained by the $i$-th principal component |
| $U \Sigma V^{\top}$ | SVD of $X$; columns of $V$ are the principal axes |

The **explained variance ratio** of component $i$ is $\lambda_i / \sum_j \lambda_j$ where $\lambda_i = \sigma_i^2/(m-1)$ are eigenvalues of the covariance matrix. Kaiser's heuristic keeps components with explained variance above ~1/$d$ or plots cumulative variance to a target such as 95 \% [1]. PCA requires scaling when features have different units; otherwise a feature measured in thousands dominates variance and the first component simply points at it.

```python
import numpy as np
from sklearn.decomposition import PCA, KernelPCA, IncrementalPCA
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

rng = np.random.default_rng(0)
X = rng.normal(size=(500, 10))
X[:, 1] = 2.0 * X[:, 0] + 0.1 * rng.normal(size=500)   # strong linear dependence
pca = make_pipeline(StandardScaler(), PCA(n_components=0.95))
X_red = pca.fit_transform(X)
print("components kept for 95% variance:", X_red.shape[1])
print("explained variance ratios:", np.round(pca[-1].explained_variance_ratio_, 3))

# Reconstruct and measure error: information lost by dropping components
X_rec = pca.inverse_transform(X_red)
print("reconstruction MSE:", float(np.mean((X - X_rec) ** 2)))

# Kernel PCA with RBF kernel for nonlinear structure
kpca = make_pipeline(StandardScaler(), KernelPCA(n_components=2, kernel="rbf", gamma=0.1))
X_k = kpca.fit_transform(X)
```

**Randomized PCA** uses randomized SVD to approximate the top $k$ components in $O(m d k)$ instead of full $O(m d^2)$ SVD when $k \ll d$, and is scikit-learn's default for `PCA` when `n_components` is small relative to dimension [1]. **Incremental PCA** (`IncrementalPCA`) splits data into mini-batches and updates the subspace, allowing PCA on datasets larger than memory. **Kernel PCA** applies the kernel trick with an RBF or polynomial kernel to capture nonlinear structure; it solves eigen-decomposition of the $m \times m$ kernel matrix and supports `inverse_transform` and new-point projection through a kernel matrix against the training set.

```mermaid
flowchart TD
    X["Centered, scaled data X"] --> Q{"Dimensions and structure"}
    Q -->|"d small relative to n"| FULL["Exact PCA via full SVD of X: O(m d^2)"]
    Q -->|"Want few components k << d"| RAND["Randomized PCA: approximate top k in O(m d k)"]
    Q -->|"Dataset larger than memory"| INC["IncrementalPCA over mini-batches"]
    Q -->|"Nonlinear structure"| KPCA["KernelPCA: RBF or polynomial kernel trick"]
    FULL --> Z["Project Z = X V_k"]
    RAND --> Z
    INC --> Z
    KPCA --> Z
    Z --> E["Explained variance ratio and reconstruction error"]
    E --> USE["Compression, denoising, feature extraction for downstream models"]
```

*Figure 1: Choosing a PCA variant. The decision turns on dimension of the target subspace, dataset size relative to memory, and whether linear variance is sufficient [1].*

> [!warning] Technical rigor note
> PCA is linear and variance-maximizing: it ignores labels, can discard a low-variance direction that perfectly separates classes, and is sensitive to outliers and unscaled features [1]. Always center (built into `PCA`) and usually standardize features first; check that dropped components are not carrying class signal by validating downstream task performance. Do not confuse `explained_variance_ratio_` of a kernel PCA with a fraction of original input variance — kernel space variance is not input variance.

Before moving to nonlinear manifolds, test the Johnson-Lindenstrauss scaling bound.

> [!question]- Think first: On 1,000 points in 10,000 dimensions, you apply random projection to $d'$ dimensions with $\epsilon = 0.1$. Roughly how large must $d'$ be, and why is this surprising?
> **Solution:** $d' \geq 8 \ln m / \epsilon^2 = 8 \cdot \ln(1000) / 0.01 \approx 8 \cdot 6.9 \cdot 100 \approx 5,520$ for a conservative guarantee; even with tighter constants, the requirement depends only logarithmically on $m$ and not on the original 10,000 dimensions, so a few thousand random projections preserve distances among a thousand points much better than naive intuition suggests.

## 3. Nonlinear manifold learning: LLE, t-SNE, and UMAP

**Locally Linear Embedding (LLE)** constructs a low-dimensional embedding in two optimization steps. First, each training instance $x^{(i)}$ is reconstructed from its $k$ nearest neighbors with weights $W$ minimizing $\sum_i \|x^{(i)} - \sum_j W_{ij} x^{(j)}\|^2$ subject to $\sum_j W_{ij} = 1$; the weights are invariant to rotation, scaling, and translation, so they describe local geometry. Second, the embedding $Z$ keeps the same weights by minimizing $\sum_i \|z^{(i)} - \sum_j W_{ij} z^{(j)}\|^2$, which reduces to finding the bottom eigenvectors of a sparse matrix $(I - W)^{\top}(I - W)$ [1]. LLE preserves local geometry well but distorts long-range distances and produces a stretched band rather than a rectangle on the Swiss roll [1].

**t-SNE** converts pairwise Euclidean distances into neighbor probabilities in high-dimensional space using a Gaussian kernel per point with bandwidth $\sigma_i$ tuned so that the **perplexity** of the conditional distribution equals a target (typically 5–50):

$$
p_{j|i} = \frac{\exp\left( -\|x_i - x_j\|^2 / (2\sigma_i^2) \right)}{\sum_{k \neq i} \exp\left( -\|x_i - x_k\|^2 / (2\sigma_i^2) \right)}, \qquad
\mathrm{Perp}(P_i) = 2^{H(P_i)}, \qquad
q_{ij} = \frac{\left(1 + \|z_i - z_j\|^2\right)^{-1}}{\sum_{k \neq l} \left(1 + \|z_k - z_l\|^2\right)^{-1}}
$$

| Symbol | Meaning |
| --- | --- |
| $p_{j|i}$ | Conditional probability that $x_i$ picks $x_j$ as neighbor under a Gaussian centered at $x_i$ |
| $\sigma_i$ | Per-point bandwidth solved by binary search to match the target perplexity |
| $H(P_i) = -\sum_j p_{j|i}\log_2 p_{j|i}$ | Shannon entropy of neighbor distribution; perplexity is $2^H$ |
| $q_{ij}$ | Low-dimensional similarity from a heavy-tailed Student-t kernel with one degree of freedom |

t-SNE minimizes the Kullback-Leibler divergence between symmetrized input probabilities $p_{ij}$ and embedding probabilities $q_{ij}$:

$$
\mathrm{KL}(P \| Q) = \sum_{i \neq j} p_{ij} \log \frac{p_{ij}}{q_{ij}}
$$

The Student-t kernel in the embedding space has heavy tails, which allows moderately dissimilar points to sit farther apart in the 2D map and alleviates the **crowding problem** (the inability of a low-dimensional map to fit all points at the right density). t-SNE is non-convex and stochastic; results depend on perplexity, random seed, and initialization. Low perplexity fragments clusters into many small islands; high perplexity merges structure. Distances between clusters, cluster sizes, and even cluster shapes are not trustworthy; t-SNE is a visualization tool, not a clustering or density estimate.

**UMAP** [3] generalizes the same idea with stronger topological grounding. It first builds a **fuzzy simplicial set** in the input space: for each point, distances to its $k$ nearest neighbors define a local Riemannian metric scaled by the distance $\rho_i$ to its nearest neighbor, and the membership strength of an edge of length $d(x_i, x_j)$ is

$$
\mu_{i \to j} = \exp\left( -\frac{\max\left(0, d(x_i, x_j) - \rho_i\right)}{\sigma_i} \right)
$$

| Symbol | Meaning |
| --- | --- |
| $\rho_i$ | Distance from point $i$ to its nearest neighbor, enforcing local connectivity |
| $\sigma_i$ | Spreading scale chosen so the fuzzy cardinality of $i$'s neighborhood equals $\log_2 k$ |
| $\mu_{i \to j}$ | Membership strength of edge $(i, j)$ in the fuzzy graph |

The directed memberships are combined into an undirected fuzzy graph by a probabilistic t-conorm, $\mu_{ij} = \mu_{i\to j} + \mu_{j\to i} - \mu_{i\to j}\mu_{j\to i}$. UMAP's initialization places the graph in low dimension with spectral embedding (or random initialization), then optimizes a **fuzzy set cross-entropy** between the input fuzzy graph and a low-dimensional fuzzy graph with approximately uniform edge weights, using negative sampling and attractive/repulsive forces. This cross-entropy plays the role of t-SNE's KL divergence and gives UMAP its speed and ability to preserve more global structure — but UMAP still distorts global distances and cluster sizes, and its `transform` on new points is an approximation, not a true projective map.

```python
from sklearn.manifold import TSNE, LocallyLinearEmbedding
from sklearn.datasets import make_swiss_roll

X_swiss, _ = make_swiss_roll(n_samples=1000, noise=0.1, random_state=42)
lle = LocallyLinearEmbedding(n_components=2, n_neighbors=12, method="modified", random_state=42)
Z_lle = lle.fit_transform(X_swiss)
print("LLE reconstruction error:", round(lle.reconstruction_error_, 4))

tsne = TSNE(n_components=2, perplexity=30, learning_rate="auto", init="pca", random_state=42)
Z_tsne = tsne.fit_transform(X_swiss)     # visualization only; no transform method
print("t-SNE KL divergence:", round(tsne.kl_divergence_, 3))

# UMAP (pip install umap-learn)
import umap
reducer = umap.UMAP(n_neighbors=15, min_dist=0.1, n_components=2, random_state=42)
Z_umap = reducer.fit_transform(X_swiss)
```

```mermaid
flowchart LR
    H["High-dimensional points X"] --> LLEW["LLE step 1: local reconstruction weights W"]
    H --> TSNE_P["t-SNE: per-point Gaussian affinities p_ij (perplexity)"]
    H --> UMAP_G["UMAP: local metric rho_i, sigma_i -> fuzzy graph mu_ij"]
    LLEW --> LLEZ["LLE step 2: eigenvectors of (I - W)^T (I - W)"]
    TSNE_P --> TSNE_Z["Optimize 2D Student-t affinities q_ij to minimize KL(P || Q)"]
    UMAP_G --> UMAP_Z["Optimize fuzzy cross-entropy with attraction and repulsion"]
    LLEZ --> OUT["Low-dimensional embedding for exploration and visualization"]
    TSNE_Z --> OUT
    UMAP_Z --> OUT
    OUT --> RULE["Trust local neighborhoods; distrust between-cluster distance and cluster size"]
```

*Figure 2: Nonlinear manifold-learning pipeline. All three methods preserve local neighborhoods while making different global compromises; none yields a metric faithful global coordinate system [1][3].*

*Table 2: t-SNE and UMAP interpretation traps and the correct diagnostic.*

| Observation in a 2D embedding | Misread | Correct diagnosis or check |
| --- | --- | --- |
| Two clusters far apart | "They are semantically different / distance is large" | Between-cluster distance is not meaningful; test with a supervised/nearest-neighbor metric on original features |
| One cluster appears larger | "That class has more dense samples" | t-SNE/UMAP expand dense regions and shrink sparse ones; count true class frequencies |
| Low-perplexity t-SNE fragments a class | "Multiple subpopulations exist" | Re-run with perplexity 10, 30, 50 and multiple seeds; check stability before claiming subclusters |
| UMAP keeps more global shape than t-SNE | "UMAP distances are metric" | Both distort global geometry; use PCA or MDS when global distances matter |
| t-SNE/UMAP used as model features | "Compression for classification" | Fit only on training data inside CV; nonlinear embedding changes with seed and cannot safely transform unseen points |

Bad:

```python
# Leakage and misinterpretation: fit t-SNE on train+test, then cluster the picture.
Z_all = TSNE(n_components=2, perplexity=5, random_state=0).fit_transform(
    np.vstack([X_train, X_test]))
labels = KMeans(n_clusters=3).fit_predict(Z_all)     # clusters are an artifact of the drawing
print("cluster sizes:", np.bincount(labels))          # not class frequencies
```

Good:

```python
# Visualization on train only; downstream features come from PCA fit inside the pipeline.
from sklearn.pipeline import make_pipeline
from sklearn.decomposition import PCA
from sklearn.linear_model import LogisticRegression

vis = TSNE(n_components=2, perplexity=30, init="pca", random_state=42).fit_transform(X_train)
clf = make_pipeline(StandardScaler(), PCA(n_components=0.95, random_state=42),
                    LogisticRegression(max_iter=1000)).fit(X_train, y_train)
```

> [!question]- Think first: You increase t-SNE perplexity from 5 to 50 and the number of visible clusters drops from nine to three. Which plot is "true"?
> **Solution:** Neither is a ground truth: perplexity sets the effective neighborhood size over which the Gaussian affinities are computed. Perplexity 5 attends to tiny neighborhoods and fragments clusters; perplexity 50 smooths over larger neighborhoods and merges them. Report that cluster structure is perplexity-dependent and validate candidate groups with a quantitative method on the original features, such as silhouette score or supervised validation.

Now test whether UMAP's locally scaled fuzzy graph differs fundamentally from t-SNE's kernel.

> [!question]- Think first: Why does UMAP define membership as a directed then symmetrized fuzzy graph rather than a symmetric Gaussian kernel like t-SNE?
> **Solution:** UMAP wants the local neighborhood scale to adapt to varying density across the manifold: each point's nearest-neighbor distance $\rho_i$ and scale $\sigma_i$ are estimated separately, and directed memberships let dense and sparse regions each have proper local cardinality. Symmetrizing with the probabilistic t-conorm merges these asymmetric views into an undirected fuzzy graph while preserving the "either direction connects" semantics.

## Key takeaways

- In high dimensions, volume concentrates near the boundary and distances concentrate; lower-dimensional manifolds are the reason projection works.
- Johnson-Lindenstrauss guarantees distance preservation with $d' \geq 8\ln m/\epsilon^2$, logarithmic in point count and independent of original dimension.
- PCA is linear and global, solved by SVD; scale features first, inspect explained variance ratio and reconstruction error, and validate downstream performance.
- Randomized PCA approximates top components for $k \ll d$; incremental PCA handles out-of-core data; kernel PCA captures nonlinear structure through kernels.
- LLE preserves local reconstruction weights; it works only on dense data and distorts long-range geometry.
- t-SNE minimizes $\mathrm{KL}(P\|Q)$ between Gaussian input affinities (perplexity-tuned) and Student-t embedding affinities; it is a visualization tool with no valid between-cluster distances.
- UMAP builds fuzzy simplicial sets from locally scaled distances and optimizes fuzzy cross-entropy; it is faster and preserves more global structure but still distorts cluster sizes and distances.
- Never use t-SNE or UMAP as heuristic feature extractors in a supervised pipeline without fold-local fitting and validation.

## Chapter exam

Pass bar: complete Day 6 of [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00_Study_Plan]] before taking this exam. Answer all seven questions with notes and AI closed.

### Question 1

Compute the Johnson-Lindenstrauss minimum dimension for $m = 100$ points at $\epsilon = 0.2$, and for $m = 10,000$ at the same $\epsilon$.

> [!success]- Show solution
> **Answer:** $\ln 100 \approx 4.605$, so $d' \geq 8 \cdot 4.605 / 0.04 \approx 921$; for $m = 10,000$, $\ln 10,000 \approx 9.21$, so $d' \geq 8 \cdot 9.21 / 0.04 \approx 1,842$. The dimension grows only logarithmically in $m$.
>
> **Why:** The JL bound depends on the number of points, not the original dimension, which is why random projections can compress very high-dimensional data.

### Question 2

A PCA pipeline on unscaled features reports the first component explains 99.9 \% variance. What is the likely bug and the fix?

> [!success]- Show solution
> **Answer:** One large-magnitude feature (for example a count in thousands) dominates total variance, so the first component points along that column. Standardize features before PCA or use a domain-appropriate scaling, then re-check explained variance ratios.
>
> **Why:** PCA maximizes absolute variance, which is unit-dependent; without scaling, variance reflects measurement units rather than structure.

### Question 3

Explain the crowding problem and how t-SNE's Student-t kernel addresses it.

> [!success]- Show solution
> **Answer:** A low-dimensional space cannot fit all points of a high-dimensional distribution at proportional distances near the center, so moderately distant points would be forced to the same place. The heavy-tailed Student-t kernel $(1 + \|z_i - z_j\|^2)^{-1}$ decays more slowly than a Gaussian, allowing moderately dissimilar points to be placed farther apart while keeping close neighbors close.
>
> **Why:** Heavy tails give the embedding room to spread out medium-distance pairs without sacrificing local neighborhood probabilities.

### Question 4

A colleague claims a t-SNE plot shows class A is more prevalent than class B because the A island is larger. Refute this in two sentences.

> [!success]- Show solution
> **Answer:** t-SNE preserves local neighborhood probabilities, not global density or class proportions; it expands dense regions and contracts sparse ones, so visual area does not track sample count. Validate class proportions by counting labels in the original dataset and check separation with a quantitative classifier on original features.
>
> **Why:** The KL objective matches neighbor affinities, which are scale- and density-normalized per point through perplexity, so global area is unconstrained.

### Question 5

Compare LLE's two optimization steps and explain why weights are computed in high-dimensional space.

> [!success]- Show solution
> **Answer:** Step 1 finds weights $W_{ij}$ reconstructing each point from its $k$ nearest neighbors in high dimension, $\sum_i \|x_i - \sum_j W_{ij}x_j\|^2$ with $\sum_j W_{ij}=1$. Step 2 fixes those weights and finds low-dimensional coordinates $z_i$ minimizing the same reconstruction error, equivalent to bottom eigenvectors of $(I-W)^{\top}(I-W)$. Weights are invariant to local rotation, scaling, and translation, so they encode neighborhood geometry that can be reused unchanged in 2D.
>
> **Why:** If weights are fitted in the low-dimensional space too, the trivial solution $z_i = 0$ or arbitrary collapse appears; fixing high-dimensional weights preserves local structure.

### Question 6

A team fits UMAP on all labeled data and uses the two embedding coordinates as features in a classifier, reaching 95\% validation accuracy. Name two methodological problems.

> [!success]- Show solution
> **Answer:** First, UMAP was fit on train and validation together, so validation information leaked into feature construction (and UMAP has no true out-of-sample transform). Second, the embedding is stochastic and hyperparameter-sensitive, so accuracy may not generalize; if embeddings are used, fit UMAP inside each CV fold on training data only and validate stability across seeds, or prefer PCA for reproducible features.
>
> **Why:** Unsupervised preprocessing still learns from the validation distribution; fold-local fitting is required just as for scaling or imputation.

### Question 7

What does UMAP's fuzzy membership $\mu_{i \to j} = \exp(-\max(0, d(x_i,x_j)-\rho_i)/\sigma_i)$ contribute compared with using a constant Gaussian bandwidth?

> [!success]- Show solution
> **Answer:** Subtracting $\rho_i$ enforces local connectivity so each point connects to its nearest neighbor with membership 1, and $\sigma_i$ is calibrated per point so the fuzzy neighborhood cardinality equals $\log_2 k$. A constant bandwidth fails when density varies across the manifold, either leaving sparse regions disconnected or over-connecting dense regions.
>
> **Why:** UMAP's local Riemannian metric adapts the neighborhood scale to density, which is central to its manifold approximation assumption.

## References

[1] Aurélien Géron (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* (3rd ed.), Chapter 8. O'Reilly Media. ISBN 978-1-098-12597-4. — Curse of dimensionality, PCA variants, random projection, LLE, t-SNE, and UMAP overview.

[2] Karl Pearson (1901). *On Lines and Planes of Closest Fit to Systems of Points in Space.* Philosophical Magazine, 2(11), 559–572 — original formulation of principal component analysis as best-fit lines in least-squares sense.

[3] Leland McInnes, John Healy, James Melville (2018). *UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction.* arXiv:1802.03426. https://arxiv.org/abs/1802.03426 — fuzzy simplicial set construction, local Riemannian metric, and fuzzy cross-entropy optimization.

**Next chapter:** [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/03_Unsupervised_Clustering_KMeans_DBSCAN_And_Anomaly_Detection|03 — Unsupervised clustering, K-Means, DBSCAN, and anomaly detection]].
