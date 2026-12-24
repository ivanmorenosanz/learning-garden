---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Ch. 10 — Dimensionality Reduction with PCA; Ch. 11 — Density Estimation with Gaussian Mixture Models; Ch. 12 — Classification with Support Vector Machines"
  - "Karl Pearson (1901), On Lines and Planes of Closest Fit to Systems of Points in Space"
  - "Harold Hotelling (1933), Analysis of a Complex of Statistical Variables into Principal Components"
  - "A. P. Dempster, N. M. Laird, D. B. Rubin (1977), Maximum Likelihood from Incomplete Data via the EM Algorithm"
  - "Corinna Cortes, Vladimir Vapnik (1995), Support-Vector Networks"
  - "Diederik P. Kingma, Max Welling (2013), Auto-Encoding Variational Bayes"
related:
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|01 — Models, data, and linear regression]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/03_Density_Estimation_With_GMMs_And_EM|03 — Density estimation, Gaussian mixture models, and EM]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/04_Support_Vector_Machines_And_Kernel_Methods|04 — Support vector machines and kernel methods]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/05_Bayesian_Linear_Regression_And_Marginal_Likelihood|05 — Bayesian linear regression and marginal likelihood]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning (Stage 2)]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
tags:
  - ai
  - math
  - pca
  - gmm
  - em-algorithm
  - svm
  - kernels
  - dimensionality-reduction
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 02 — PCA, GMMs, EM, and support vector machines

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 3 — Central ML problems]] · Prev: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|01 — Models, data, and linear regression]] · Next: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/03_Density_Estimation_With_GMMs_And_EM|03 — Density estimation, Gaussian mixture models, and EM]]

> [!abstract] Abstract
> This chapter unifies four classic machine-learning problems through linear algebra, probability, and convex optimization. Principal component analysis (PCA) finds the subspace of maximal variance, which is simultaneously the subspace of minimal squared reconstruction error and the low-rank truncation of the data matrix's singular value decomposition [1][2][3]. Probabilistic PCA turns the same geometry into a latent-variable Gaussian model, and Gaussian mixture models extend single Gaussians into flexible multimodal densities whose maximum-likelihood parameters are found by the expectation–maximization (EM) algorithm, derived from Jensen's inequality and the evidence lower bound [1][4]. Support vector machines, in contrast, solve a convex maximum-margin classification problem whose dual depends only on inner products, unlocking the kernel trick for nonlinear boundaries [1][5]. These methods also form the conceptual bridge to variational autoencoders and modern deep generative and kernel models [6].

**In one sentence:** PCA compresses with eigenvectors, GMMs cluster softly with responsibilities and EM, and SVMs separate with maximum margins whose dual exposes kernels.

**If you remember only one thing:** PCA, PPCA, and GMMs are all Gaussian latent-variable stories with different linearity and mixture structure, EM is coordinate ascent on a lower bound whose E-step computes posterior responsibilities, and an SVM's dual turns examples into inner products so kernels can replace them.

> [!info] New to latent-variable models and margins?
> Imagine a cloud of points shaped like a flat pancake in 3D. PCA finds the tabletop on which the pancake lies: the first principal direction is the longest spread of the pancake, the second is perpendicular and next longest, and the discarded height direction contributes mostly noise. A Gaussian mixture model is like modeling a city's population density as a sum of several bell-shaped hills rather than one big blob; EM alternates between asking "given the current hills, which hill is each house likely to belong to?" and "given those soft assignments, where should each hill be centered and shaped?" An SVM is a street planner drawing the widest possible boulevard between two neighborhoods; only the houses right on the curb (support vectors) determine where the boulevard goes, and a kernel is a magic measuring tape that computes distances as if the neighborhood were mapped into a curved higher-dimensional space.

```mermaid
flowchart TD
  X["Data matrix X, centered"] --> PCA["PCA: eigenvectors of S = X X^T / N"]
  PCA --> SVD["SVD truncation: best rank-M reconstruction"]
  PCA --> PPCA["PPCA: x = B z + mu + noise, latent z ~ N(0, I)"]
  PPCA --> GMM["GMM: mixture of Gaussians with responsibilities"]
  GMM --> EM["EM: E-step responsibilities, M-step parameters"]
  EM --> ELBO["ELBO + KL = log p(x); monotone likelihood climb"]
  D["Labeled data (x_n, y_n)"] --> SVM["SVM: max margin primal QP"]
  SVM --> DUAL["Dual: alpha_n, inner products only"]
  DUAL --> KER["Kernel trick: k(x, z) = phi(x)^T phi(z)"]
```

*Figure 1: Conceptual map of Chapters 10–12. PCA and PPCA share a Gaussian latent geometry, GMMs add mixture components with EM inference, and SVMs move from primal margin optimization to a dual form that makes kernels possible.*

## 1. PCA: maximum variance, minimum reconstruction, and low-rank SVD

Let centered data be columns $\mathbf{x}_n \in \mathbb{R}^D$, $n = 1, \dots, N$, with data covariance matrix

$$
\mathbf{S} = \frac{1}{N}\sum_{n=1}^{N}\mathbf{x}_n\mathbf{x}_n^{\top} \in \mathbb{R}^{D \times D},
$$

where $\mathbf{x}_n$ has zero mean and $\mathbf{S}$ is symmetric positive semidefinite [1]. PCA seeks an orthonormal basis $\mathbf{B} = [\mathbf{b}_1, \dots, \mathbf{b}_M] \in \mathbb{R}^{D \times M}$ with $\mathbf{b}_i^{\top}\mathbf{b}_j = \delta_{ij}$ for an $M$-dimensional subspace, a code $\mathbf{z}_n = \mathbf{B}^{\top}\mathbf{x}_n \in \mathbb{R}^M$, and a reconstruction $\tilde{\mathbf{x}}_n = \mathbf{B}\mathbf{z}_n = \mathbf{B}\mathbf{B}^{\top}\mathbf{x}_n$ [1].

From the maximum-variance view, the first direction solves

$$
\max_{\mathbf{b}_1} \mathbf{b}_1^{\top}\mathbf{S}\mathbf{b}_1 \quad \text{subject to} \quad \lVert \mathbf{b}_1 \rVert^2 = 1.
$$

With Lagrangian $\mathcal{L}(\mathbf{b}_1, \lambda_1) = \mathbf{b}_1^{\top}\mathbf{S}\mathbf{b}_1 + \lambda_1(1 - \mathbf{b}_1^{\top}\mathbf{b}_1)$, stationarity gives $\mathbf{S}\mathbf{b}_1 = \lambda_1 \mathbf{b}_1$, so the optimal direction is the eigenvector of $\mathbf{S}$ associated with its largest eigenvalue and the retained variance equals $\lambda_1$ [1]. Subtracting the contribution $\lambda_1\mathbf{b}_1\mathbf{b}_1^{\top}$ (deflation) and repeating yields the remaining principal components in decreasing eigenvalue order; the variance retained in the $M$-dimensional subspace is $\sum_{m=1}^{M}\lambda_m$.

From the projection view, minimize average squared reconstruction error:

$$
J_M = \frac{1}{N}\sum_{n=1}^{N}\lVert \mathbf{x}_n - \tilde{\mathbf{x}}_n \rVert^2 = \frac{1}{N}\sum_{n=1}^{N}\lVert \mathbf{x}_n - \mathbf{B}\mathbf{B}^{\top}\mathbf{x}_n \rVert^2.
$$

The minimum is achieved by the same top-$M$ eigenvectors of $\mathbf{S}$, and its value is the sum of the discarded eigenvalues,

$$
J_M = \sum_{j=M+1}^{D}\lambda_j,
$$

because the residual variance is the variance projected onto the orthogonal complement of the principal subspace [1]. The two views are therefore equivalent: maximizing retained variance and minimizing squared reconstruction error select the same subspace.

**Worked example.** For $D = 2$ with centered covariance $\mathbf{S} = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$, the eigenvalues solve $\det(\mathbf{S} - \lambda\mathbf{I}) = (2-\lambda)(1-\lambda) - 1 = \lambda^2 - 3\lambda + 1 = 0$, giving $\lambda_1 = (3 + \sqrt{5})/2 \approx 2.618$ and $\lambda_2 = (3 - \sqrt{5})/2 \approx 0.382$. Keeping only the first component retains about $87.3\%$ of total variance and incurs reconstruction error $\lambda_2 \approx 0.382$.

The SVD connection makes computation practical. For the centered data matrix $\mathbf{X} \in \mathbb{R}^{D \times N}$ (columns are examples), $\mathbf{S} = \frac{1}{N}\mathbf{X}\mathbf{X}^{\top}$ and the left singular vectors of $\mathbf{X}$ are the eigenvectors of $\mathbf{S}$. The best rank-$M$ approximation in spectral norm is obtained by truncating the SVD [1]:

$$
\tilde{\mathbf{X}}_M = \mathbf{U}_M \boldsymbol{\Sigma}_M \mathbf{V}_M^{\top}, \qquad \mathbf{U}_M \in \mathbb{R}^{D \times M}, \; \boldsymbol{\Sigma}_M \in \mathbb{R}^{M \times M}, \; \mathbf{V}_M \in \mathbb{R}^{N \times M},
$$

where $\mathbf{U}_M$ spans the principal subspace and the retained singular values squared determine the retained variances. The Eckart–Young theorem states this truncation is optimal for rank-$M$ spectral-norm approximation [1]. PCA also gives the linear autoencoder: code $\mathbf{z} = \mathbf{B}^{\top}\mathbf{x}$ and reconstruction $\tilde{\mathbf{x}} = \mathbf{B}\mathbf{z}$, and replacing the linear maps with nonlinear neural networks yields deep autoencoders.

*Table 1: Three equivalent views of PCA and where each is useful.*

| View | Objective | Solution | Practical use |
|---|---|---|---|
| Maximum variance | Maximize $\mathbf{b}^{\top}\mathbf{S}\mathbf{b}$ with $\lVert \mathbf{b}\rVert = 1$ | Top eigenvectors of $\mathbf{S}$ | Variance retention, whitening, compression |
| Minimum reconstruction | Minimize $\lVert \mathbf{x} - \mathbf{B}\mathbf{B}^{\top}\mathbf{x}\rVert^2$ | Same top eigenvectors; error $\sum_{j>M}\lambda_j$ | Denoising, autoencoder interpretation |
| Low-rank SVD | Minimize $\lVert \mathbf{X} - \mathbf{A}\rVert$ over rank $\le M$ | Truncated SVD $\mathbf{U}_M\boldsymbol{\Sigma}_M\mathbf{V}_M^{\top}$ | Numerical stability, randomized PCA, matrix approximation |

```python
import numpy as np

rng = np.random.default_rng(0)
# Generate correlated 2D data with variances 2.618 and 0.382
X = rng.normal(size=(2000, 2)) @ np.array([[1.4, 0.6], [-0.5, 0.4]])
X -= X.mean(axis=0, keepdims=True)

# View 1: covariance eigendecomposition
S = (X.T @ X) / len(X)
eigvals, eigvecs = np.linalg.eigh(S)
order = np.argsort(eigvals)[::-1]
eigvals, eigvecs = eigvals[order], eigvecs[:, order]
print("eigenvalues:", np.round(eigvals, 3))

# View 2: SVD of centered data (columns are examples)
U, sv, Vt = np.linalg.svd(X.T, full_matrices=False)
print("SVD variances:", np.round(sv ** 2 / len(X), 3))

# Reconstruction with M = 1
B = eigvecs[:, :1]
X_tilde = X @ B @ B.T
print("reconstruction MSE:", round(np.mean(np.sum((X - X_tilde) ** 2, axis=1)), 3))
print("discarded eigenvalue:", round(eigvals[1], 3))
```

> [!question]- Think first: You have $D = 1000$ features and $N = 200$ samples. Should you eigendecompose $\mathbf{S} \in \mathbb{R}^{1000 \times 1000}$ or use the SVD of $\mathbf{X} \in \mathbb{R}^{1000 \times 200}$? Why?
> **Solution:** Use the SVD of the $1000 \times 200$ data matrix (or eigendecompose $\mathbf{X}^{\top}\mathbf{X} \in \mathbb{R}^{200 \times 200}$). The rank of $\mathbf{S}$ is at most $N = 200$, and the SVD cost scales with the smaller dimension, making it cheaper and numerically more stable than forming and diagonalizing the $1000 \times 1000$ covariance matrix.
>
> **Why:** Computing $\mathbf{X}\mathbf{X}^{\top}$ squares the condition number and creates a much larger matrix; the compact SVD avoids both issues while giving the same principal subspace.

## 2. Probabilistic PCA and latent-variable Gaussian models

Probabilistic PCA (PPCA) gives PCA a generative interpretation with a continuous latent variable $\mathbf{z} \in \mathbb{R}^M$, $M < D$ [1]. The generative process is

$$
\mathbf{z} \sim \mathcal{N}(\mathbf{0}, \mathbf{I}_M), \qquad \mathbf{x} \mid \mathbf{z} \sim \mathcal{N}(\mathbf{B}\mathbf{z} + \boldsymbol{\mu}, \sigma^2 \mathbf{I}_D),
$$

where $\mathbf{B} \in \mathbb{R}^{D \times M}$ maps latent codes to observed space, $\boldsymbol{\mu} \in \mathbb{R}^D$ is the observation mean, and $\sigma^2$ is isotropic observation noise variance. Marginalizing out $\mathbf{z}$ (a linear-Gaussian transformation plus independent Gaussian noise) gives

$$
p(\mathbf{x}) = \int p(\mathbf{x} \mid \mathbf{z})p(\mathbf{z})\,\mathrm{d}\mathbf{z} = \mathcal{N}\left(\mathbf{x} \mid \boldsymbol{\mu},\; \mathbf{B}\mathbf{B}^{\top} + \sigma^2\mathbf{I}_D\right).
$$

The data covariance is $\mathbf{B}\mathbf{B}^{\top} + \sigma^2\mathbf{I}_D$, so PPCA models the data as lying near a linear subspace with isotropic noise around it. Closed-form maximum likelihood estimates are [1]

$$
\boldsymbol{\mu}_{\text{ML}} = \frac{1}{N}\sum_{n=1}^{N}\mathbf{x}_n, \qquad \mathbf{B}_{\text{ML}} = \mathbf{T}(\boldsymbol{\Lambda} - \sigma^2\mathbf{I}_M)^{1/2}\mathbf{R}, \qquad \sigma^2_{\text{ML}} = \frac{1}{D - M}\sum_{j=M+1}^{D}\lambda_j,
$$

where $\mathbf{T} \in \mathbb{R}^{D \times M}$ contains the top $M$ eigenvectors of the data covariance, $\boldsymbol{\Lambda} = \operatorname{diag}(\lambda_1, \dots, \lambda_M)$ their eigenvalues, and $\mathbf{R}$ is an arbitrary orthogonal rotation; the solution is unique only up to rotation. As $\sigma \to 0$, $\mathbf{B}_{\text{ML}} \to \mathbf{T}\boldsymbol{\Lambda}^{1/2}\mathbf{R}$ and PPCA reduces exactly to PCA. With positive noise, the posterior over latent variables

$$
p(\mathbf{z} \mid \mathbf{x}) = \mathcal{N}\left(\mathbf{z} \mid (\mathbf{B}^{\top}\mathbf{B} + \sigma^2\mathbf{I}_M)^{-1}\mathbf{B}^{\top}(\mathbf{x} - \boldsymbol{\mu}),\; \sigma^2(\mathbf{B}^{\top}\mathbf{B} + \sigma^2\mathbf{I}_M)^{-1}\right)
$$

is available in closed form, which is why PPCA can be trained by EM in streaming settings [1]. Allowing per-dimension noise variances yields factor analysis, while keeping isotropic noise and changing the latent prior to non-Gaussian distributions yields independent component analysis; deep nonlinear versions of the same encoder–decoder pattern become variational autoencoders [6].

## 3. Gaussian mixture models, the EM algorithm, and the ELBO

A Gaussian mixture model (GMM) with $K$ components has density

$$
p(\mathbf{x} \mid \boldsymbol{\theta}) = \sum_{k=1}^{K}\pi_k\,\mathcal{N}(\mathbf{x} \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k),
$$

where $\pi_k \ge 0$, $\sum_{k=1}^K \pi_k = 1$ are mixture weights and each component has mean $\boldsymbol{\mu}_k$ and covariance $\boldsymbol{\Sigma}_k$ [1]. For i.i.d. data the log-likelihood is

$$
\log p(\mathbf{X} \mid \boldsymbol{\theta}) = \sum_{n=1}^{N}\log\left(\sum_{k=1}^{K}\pi_k\,\mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)\right).
$$

The logarithm of a sum prevents a closed-form maximizer, unlike a single Gaussian. The key quantity is the responsibility of component $k$ for point $n$,

$$
r_{nk} = \frac{\pi_k\,\mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)}{\sum_{j=1}^{K}\pi_j\,\mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)},
$$

which is the posterior probability that component $k$ generated $\mathbf{x}_n$ [1]. Responsibilities form soft assignments ($\sum_k r_{nk} = 1$), in contrast to the hard assignments of $k$-means. Setting the derivatives of the log-likelihood to zero with fixed responsibilities yields the M-step updates,

$$
\mathbf{N}_k = \sum_{n=1}^{N} r_{nk}, \qquad \boldsymbol{\mu}_k = \frac{1}{N_k}\sum_{n=1}^{N} r_{nk}\mathbf{x}_n,
$$

$$
\boldsymbol{\Sigma}_k = \frac{1}{N_k}\sum_{n=1}^{N} r_{nk}(\mathbf{x}_n - \boldsymbol{\mu}_k)(\mathbf{x}_n - \boldsymbol{\mu}_k)^{\top}, \qquad \pi_k = \frac{N_k}{N},
$$

but the responsibilities depend on all parameters, so these equations are not a closed-form solution [1]. Alternating between recomputing responsibilities and re-estimating parameters is the EM algorithm, which was formalized by Dempster, Laird, and Rubin [4] and for GMMs reduces to:

1. Initialize $\boldsymbol{\mu}_k$, $\boldsymbol{\Sigma}_k$, $\pi_k$.
2. **E-step:** compute $r_{nk}$ for every point and component using current parameters.
3. **M-step:** update $\boldsymbol{\mu}_k$, $\boldsymbol{\Sigma}_k$, $\pi_k$ with the weights $r_{nk}$.
4. Iterate until the log-likelihood or parameters stop changing.

EM is coordinate ascent on a lower bound. For observed data $\mathbf{x}$, latent variables $\mathbf{z}$, and an arbitrary distribution $q(\mathbf{z})$, Jensen's inequality on the concave logarithm gives

$$
\log p(\mathbf{x} \mid \boldsymbol{\theta}) = \log \int q(\mathbf{z})\frac{p(\mathbf{x}, \mathbf{z} \mid \boldsymbol{\theta})}{q(\mathbf{z})}\,\mathrm{d}\mathbf{z} \ge \int q(\mathbf{z})\log\frac{p(\mathbf{x}, \mathbf{z} \mid \boldsymbol{\theta})}{q(\mathbf{z})}\,\mathrm{d}\mathbf{z} \equiv \mathcal{L}(q, \boldsymbol{\theta}),
$$

where $\mathcal{L}(q, \boldsymbol{\theta})$ is the evidence lower bound (ELBO). The gap is exactly the Kullback–Leibler divergence:

$$
\log p(\mathbf{x} \mid \boldsymbol{\theta}) = \mathcal{L}(q, \boldsymbol{\theta}) + \operatorname{KL}\left(q(\mathbf{z}) \,\|\, p(\mathbf{z} \mid \mathbf{x}, \boldsymbol{\theta})\right) \ge \mathcal{L}(q, \boldsymbol{\theta}).
$$

The E-step sets $q(\mathbf{z})$ to the exact posterior $p(\mathbf{z} \mid \mathbf{x}, \boldsymbol{\theta}^{(t)})$, making the gap zero and raising the bound to the current log-likelihood; this posterior is exactly the responsibility vector in the GMM. The M-step maximizes the expected complete-data log-likelihood $Q(\boldsymbol{\theta} \mid \boldsymbol{\theta}^{(t)}) = E_{q}[\log p(\mathbf{x}, \mathbf{z} \mid \boldsymbol{\theta})]$, which is the standard EM update [1][4]. Every full EM iteration is guaranteed not to decrease the log-likelihood, but it can converge to local or boundary optima, which is why multiple random initializations are standard practice [1]. A component that collapses onto a single point makes its covariance singular and the likelihood diverge, so practitioners often add a small diagonal floor or share covariance parameters. The variational autoencoder relaxes the E-step to a learned approximate posterior $q_{\phi}(\mathbf{z} \mid \mathbf{x})$, making EM's lower bound the training objective of a deep generative model [6].

*Table 2: $k$-means as a limiting case of GMM EM.*

| Aspect | $k$-means clustering | Gaussian mixture EM |
|---|---|---|
| Assignment | Hard: each point belongs to one centroid | Soft: responsibilities $r_{nk} \in [0, 1]$ |
| Component parameters | Mean/centroid only | Mean $\boldsymbol{\mu}_k$ and covariance $\boldsymbol{\Sigma}_k$ |
| Covariance limit | Isotropic $\boldsymbol{\Sigma}_k = \sigma^2\mathbf{I}$ with $\sigma \to 0$ | Learned per-component covariances |
| Objective | Minimize within-cluster squared distance | Maximize mixture log-likelihood |
| E-step equivalent | Nearest-centroid assignment | Exact posterior responsibility |

```mermaid
flowchart LR
  T["Current parameters theta^(t)"] --> E["E-step: q(z) = p(z | x, theta^(t)), compute responsibilities r_nk"]
  E --> B["ELBO equals log p(x | theta^(t)), gap is zero"]
  B --> M["M-step: maximize E_q[log p(x, z | theta)]"]
  M --> U["New parameters theta^(t+1), log-likelihood nondecreasing"]
  U --> E
```

*Figure 2: The expectation–maximization cycle used by Gaussian mixtures and other latent-variable models.*

```python
import numpy as np

# 1D GMM on MML's running example: 7 points, K = 3 components
X = np.array([-3.0, -2.5, -1.0, 0.0, 2.0, 4.0, 5.0])

def gaussian_pdf(x, mu, var):
    return np.exp(-0.5 * (x - mu) ** 2 / var) / np.sqrt(2 * np.pi * var)

def em_gmm(X, K=3, iters=50):
    mus = np.array([-4.0, 0.0, 8.0])
    vars_ = np.array([1.0, 0.2, 3.0])
    pis = np.full(K, 1.0 / K)
    history = []
    for _ in range(iters):
        # E-step
        resp = np.stack([pis[k] * gaussian_pdf(X, mus[k], vars_[k]) for k in range(K)], axis=1)
        resp /= resp.sum(axis=1, keepdims=True)
        Nk = resp.sum(axis=0)
        # M-step
        mus = (resp * X[:, None]).sum(axis=0) / Nk
        vars_ = (resp * (X[:, None] - mus[None, :]) ** 2).sum(axis=0) / Nk
        pis = Nk / len(X)
        loglik = np.log(np.stack([pis[k] * gaussian_pdf(X, mus[k], vars_[k]) for k in range(K)], axis=1).sum(axis=1)).sum()
        history.append(loglik)
    return mus, vars_, pis, np.array(history)

mus, vars_, pis, history = em_gmm(X)
print("means :", np.round(mus, 3))
print("vars  :", np.round(vars_, 3))
print("weights:", np.round(pis, 3))
print("loglik monotonically nondecreasing:", bool(np.all(np.diff(history) >= -1e-10)))
print("final loglik:", round(history[-1], 3))
```

> [!question]- Think first: In the ELBO decomposition, why does the E-step use the exact posterior rather than optimizing the M-step parameters jointly, and what changes in a VAE?
> **Solution:** For fixed parameters, the best $q(\mathbf{z})$ is the exact posterior because it sets the KL gap to zero and maximizes the ELBO at the current log-likelihood; the M-step then increases the expected complete-data log-likelihood with $q$ fixed. A VAE cannot compute the exact posterior for a nonlinear decoder, so it replaces it with a learned variational family $q_{\phi}(\mathbf{z} \mid \mathbf{x})$ and optimizes the ELBO jointly over $\phi$ and decoder parameters $\boldsymbol{\theta}$ by gradient descent.
>
> **Why:** EM splits a coupled maximization into two monotone coordinate steps with closed-form E-step; variational inference generalizes this to approximate posteriors and gradient optimization.

## 4. Support vector machines: maximum margin, hinge loss, and dual form

Given labeled data $\{(\mathbf{x}_n, y_n)\}_{n=1}^{N}$ with $y_n \in \{+1, -1\}$ and a hyperplane $\langle \mathbf{w}, \mathbf{x} \rangle + b = 0$, a separating classifier is $\operatorname{sign}(\langle \mathbf{w}, \mathbf{x} \rangle + b)$ [1]. Many hyperplanes separate linearly separable data, so the SVM selects the one with the largest geometric margin. The distance from a point to the hyperplane is $r = |\langle \mathbf{w}, \mathbf{x} \rangle + b|/\lVert \mathbf{w} \rVert$; requiring correct classification with margin at least $1$ after rescaling gives $y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) \ge 1$, and the closest points then sit at distance $1/\lVert \mathbf{w} \rVert$, giving total margin width $2/\lVert \mathbf{w} \rVert$ [1].

Maximizing $2/\lVert \mathbf{w} \rVert$ is equivalent to minimizing $\frac{1}{2}\lVert \mathbf{w} \rVert^2$, yielding the hard-margin primal quadratic program

$$
\min_{\mathbf{w}, b} \frac{1}{2}\lVert \mathbf{w} \rVert^2 \quad \text{subject to} \quad y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) \ge 1, \; n = 1, \dots, N.
$$

To handle noise and overlapping classes, the soft-margin SVM introduces slack variables $\xi_n \ge 0$ that allow points to violate the margin at a penalty $C$:

$$
\min_{\mathbf{w}, b, \boldsymbol{\xi}} \frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_{n=1}^{N}\xi_n \quad \text{subject to} \quad y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) \ge 1 - \xi_n, \; \xi_n \ge 0.
$$

Eliminating the slacks gives the unconstrained regularized empirical risk objective with the hinge loss [1]:

$$
\min_{\mathbf{w}, b} \frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_{n=1}^{N}\max\left\{0,\; 1 - y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b)\right\}.
$$

The hinge loss is convex and zero for points correctly classified beyond the margin, so only points inside the margin or misclassified contribute; the parameter $C$ trades margin width against training violations. The hinge loss is not differentiable at the kink $t = 1$, so optimization uses subgradients or treats the problem as a quadratic program [1].

**Bad:**

```text
Compare SVMs only on training accuracy, leave features in mixed units, and
pick the RBF bandwidth by eyeballing a single split.
```

**Good:**

```text
Standardize features, select C and kernel bandwidth with nested
cross-validation, and report held-out loss plus support-vector counts.
```

The Lagrangian of the soft-margin primal with multipliers $\alpha_n \ge 0$ for the margin constraints and $\gamma_n \ge 0$ for the slack constraints is [1]

$$
\mathcal{L}(\mathbf{w}, b, \boldsymbol{\xi}, \boldsymbol{\alpha}, \boldsymbol{\gamma}) = \frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_{n=1}^{N}\xi_n - \sum_{n=1}^{N}\alpha_n\left(y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) - 1 + \xi_n\right) - \sum_{n=1}^{N}\gamma_n\xi_n.
$$

Stationarity with respect to $\mathbf{w}$, $b$, and $\xi_n$ yields

$$
\mathbf{w} = \sum_{n=1}^{N}\alpha_n y_n \mathbf{x}_n, \qquad \sum_{n=1}^{N}\alpha_n y_n = 0, \qquad \alpha_n + \gamma_n = C.
$$

The first equation is the representer theorem for the SVM: the optimal weight vector lies in the span of the training examples, and examples with $\alpha_n > 0$ are the support vectors [1]. Substituting back yields the dual SVM

$$
\min_{\boldsymbol{\alpha}} \frac{1}{2}\sum_{i=1}^{N}\sum_{j=1}^{N} y_i y_j \alpha_i \alpha_j \langle \mathbf{x}_i, \mathbf{x}_j \rangle - \sum_{i=1}^{N}\alpha_i \quad \text{subject to} \quad 0 \le \alpha_i \le C, \; \sum_{i=1}^{N}\alpha_i y_i = 0,
$$

where $\alpha_i \le C$ follows from $\gamma_i = C - \alpha_i \ge 0$ [1]. This is a convex quadratic program with $N$ variables, versus $D + 1$ primal variables; complementary slackness gives $y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) = 1$ for $0 < \alpha_n < C$ (points on the margin), and $b$ is recovered from any such support vector. The dual depends on the data only through pairwise inner products $\langle \mathbf{x}_i, \mathbf{x}_j \rangle$, which is the doorway to kernels [1][5].

*Table 3: Primal versus dual SVM formulations [1].*

| Property | Primal SVM | Dual SVM |
|---|---|---|
| Variables | $\mathbf{w} \in \mathbb{R}^D$, $b$, slacks $\boldsymbol{\xi}$ | $\alpha_1, \dots, \alpha_N$ |
| Objective | $\frac{1}{2}\lVert \mathbf{w}\rVert^2 + C\sum \xi_n$ | $\frac{1}{2}\sum_{ij} y_i y_j \alpha_i \alpha_j \langle \mathbf{x}_i, \mathbf{x}_j \rangle - \sum_i \alpha_i$ |
| Constraints | $y_n(\mathbf{w}^{\top}\mathbf{x}_n + b) \ge 1 - \xi_n$, $\xi_n \ge 0$ | $0 \le \alpha_n \le C$, $\sum_n \alpha_n y_n = 0$ |
| Data access | Explicit features $\mathbf{x}_n$ | Only inner products |
| Solution support | All features can contribute | Only support vectors ($\alpha_n > 0$) |
| Kernel extension | Requires explicit $\phi(\mathbf{x}_n)$ | Replace $\langle \mathbf{x}_i, \mathbf{x}_j \rangle$ by $k(\mathbf{x}_i, \mathbf{x}_j)$ |

## 5. Kernels and the kernel trick

A kernel is a symmetric function $k : \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ that can be written as

$$
k(\mathbf{x}_i, \mathbf{x}_j) = \langle \phi(\mathbf{x}_i), \phi(\mathbf{x}_j) \rangle_{\mathcal{H}}
$$

for some feature map $\phi : \mathcal{X} \to \mathcal{H}$ into a Hilbert space [1]. The dual SVM then becomes a linear classifier in the implicit feature space, while all computations stay in the original input space: the decision function is

$$
f(\mathbf{x}) = \sum_{n=1}^{N}\alpha_n y_n k(\mathbf{x}_n, \mathbf{x}) + b,
$$

so nonlinear patterns in the original features can be separated by a linear hyperplane in the transformed feature space. This is the kernel trick: the algorithm never needs explicit $\phi(\mathbf{x})$ vectors, only pairwise kernel values. A symmetric kernel corresponds to a valid inner product exactly when its Gram matrix $K_{ij} = k(\mathbf{x}_i, \mathbf{x}_j)$ is positive semidefinite for every finite set of inputs (Mercer's condition) [1][5].

Common choices are the polynomial kernel $k(\mathbf{x}, \mathbf{z}) = (\mathbf{x}^{\top}\mathbf{z} + c)^d$, whose explicit feature dimension grows combinatorially in $d$ while evaluation costs one dot product, and the Gaussian radial basis function kernel $k(\mathbf{x}, \mathbf{z}) = \exp\left(-\lVert \mathbf{x} - \mathbf{z} \rVert^2 / (2\ell^2)\right)$, whose feature space is infinite-dimensional [1]. The linear kernel recovers the ordinary linear SVM. Kernel choice and bandwidth or degree are hyperparameters typically selected by nested cross-validation, and the same kernelized dual machinery extends to any object representable by a valid similarity kernel, including strings, graphs, and distributions [1].

```mermaid
flowchart TD
  P["Primal: max 2/||w||, soft slack C"] --> Q["Convex QP in w, b, xi"]
  Q --> L["Lagrangian with alpha_n >= 0"]
  L --> D["Dual: max sum alpha - 1/2 sum alpha_i alpha_j y_i y_j ⟨x_i, x_j⟩"]
  D --> S["Support vectors: alpha_n > 0; w = sum alpha_n y_n x_n"]
  D --> K["Kernel trick: replace ⟨x_i, x_j⟩ with k(x_i, x_j)"]
  K --> G["Decision f(x) = sum alpha_n y_n k(x_n, x) + b"]
  G --> M["RBF kernel, polynomial kernel, custom similarity"]
```

*Figure 3: The path from the SVM primal to the kernelized decision function.*

```python
import numpy as np

# Linear SVM via subgradient descent on the hinge-loss + L2 objective
X = np.array([[2.0, 2.0], [2.5, 3.0], [3.0, 2.5], [0.0, 0.0], [-0.5, 1.0], [1.0, -0.5]])
y = np.array([1.0, 1.0, 1.0, -1.0, -1.0, -1.0])
C = 1.0
w, b = np.zeros(2), 0.0
for epoch in range(2000):
    # Subgradient per example
    for xi, yi in zip(X, y):
        margin = yi * (w @ xi + b)
        grad_w = w.copy()          # from 1/2 ||w||^2
        grad_b = 0.0
        if margin < 1:
            grad_w -= C * yi * xi
            grad_b -= C * yi
        w -= 0.01 * grad_w / len(X)
        b -= 0.01 * grad_b / len(X)

print("w :", np.round(w, 3))
print("b :", round(b, 3))
print("margin width:", round(2 / np.linalg.norm(w), 3))
print("predictions :", np.sign(X @ w + b))
assert np.array_equal(np.sign(X @ w + b), y)

# Kernel validity check: RBF Gram matrix must be positive semidefinite
def rbf_kernel(A, B, lengthscale=1.0):
    d2 = np.sum(A ** 2, axis=1)[:, None] + np.sum(B ** 2, axis=1)[None, :] - 2 * A @ B.T
    return np.exp(-d2 / (2 * lengthscale ** 2))

K = rbf_kernel(X, X, lengthscale=1.5)
eigvals = np.linalg.eigvalsh(K)
print("min RBF Gram eigenvalue:", round(eigvals.min(), 6))  # >= 0 means valid kernel
assert eigvals.min() >= -1e-10
```

> [!warning] Technical rigor note
> MML's SVM derivation assumes a separable or softly penalized linear hyperplane and notes that the hinge loss is non-differentiable at the margin; in practice, dual QP solvers (SMO-style coordinate ascent) scale better than generic interior-point solvers, and `C` interacts with feature scaling so kernels require standardized inputs. The book also treats PCA, PPCA, and GMMs as separate chapters; the PPCA likelihood and the GMM EM derivation share the same Gaussian algebra, but PPCA's closed-form solution exists because the latent variable is continuous and linear, whereas GMM responsibilities create a coupled non-closed-form system. Finally, EM guarantees monotone likelihood but not global optimality or correct cluster count; singular covariances, initialization sensitivity, and local optima are practical failure modes that require regularization, restarts, or Bayesian model selection. Mercer's condition is stated informally here; strictly, a continuous symmetric kernel is positive definite if every finite Gram matrix is PSD, and RBF kernels are universal approximators on compact domains but still require bandwidth tuning.

## Key takeaways

- PCA maximizes projected variance over orthonormal directions, equivalently minimizes squared reconstruction error; the optimum is the top eigenvectors of the covariance matrix, and the residual error is the sum of discarded eigenvalues.
- The truncated SVD of the centered data matrix gives the same principal subspace and is numerically preferable when $N < D$.
- PPCA is the Gaussian latent-variable generalization $\mathbf{x} = \mathbf{B}\mathbf{z} + \boldsymbol{\mu} + \boldsymbol{\epsilon}$ with isotropic noise; its marginal covariance is $\mathbf{B}\mathbf{B}^{\top} + \sigma^2\mathbf{I}$, and setting $\sigma \to 0$ recovers PCA.
- A GMM represents a density as a weighted sum of Gaussians; its log-likelihood has no closed form, but EM alternates between responsibilities (E-step) and weighted parameter updates (M-step).
- The ELBO decomposition $\log p = \mathcal{L}(q, \theta) + \operatorname{KL}(q \,\|\, p(z \mid x))$ shows why the E-step sets $q$ to the exact posterior and why EM is monotone; VAEs generalize this by learning an approximate posterior.
- The SVM finds the maximum-margin hyperplane by solving a convex QP; the soft-margin form is regularized empirical risk with hinge loss, and support vectors are the examples with $\alpha_n > 0$.
- The SVM dual depends on data only through inner products, so replacing the inner product with a valid kernel $k(\mathbf{x}_i, \mathbf{x}_j) = \langle \phi(\mathbf{x}_i), \phi(\mathbf{x}_j) \rangle$ yields nonlinear decision boundaries without explicit feature expansion.
- These classical methods expose the core design trade-offs that deep learning scales up: linear latent codes (PCA/PPCA/autoencoders), mixture likelihoods with latent inference (GMM/EM/VAE), and margin-based convex objectives with dual kernel representations.

## Chapter exam

Pass bar: solve at least 6 of 8 questions with notes and AI closed, and record your score in [[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]].

### Question 1

For centered covariance $\mathbf{S} = \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$, find the eigenvalues, the fraction of variance retained by the first principal component, and the reconstruction error when projecting to one dimension.

> [!success]- Show solution
> **Answer:** The characteristic equation is $(5-\lambda)(2-\lambda) - 4 = \lambda^2 - 7\lambda + 6 = 0$, so $\lambda_1 = 6$ and $\lambda_2 = 1$. The first component retains $6/7 \approx 85.7\%$ of total variance, and the average squared reconstruction error is the discarded eigenvalue $\lambda_2 = 1$.
>
> **Why:** Each principal direction contributes its eigenvalue to total variance; discarding the second eigenvector leaves exactly its eigenvalue as residual squared error.

### Question 2

Two centered datasets have covariance matrices with identical eigenvalues but different eigenvectors. Do they have the same principal subspace, and what does PPCA add beyond PCA?

> [!success]- Show solution
> **Answer:** No: the eigenvalues are the same, so both datasets retain the same fraction of variance in an $M$-dimensional projection, but the principal directions (eigenvectors) differ, so the optimal subspace is different in coordinate space. PPCA adds an isotropic Gaussian noise model $\mathbf{x} = \mathbf{B}\mathbf{z} + \boldsymbol{\mu} + \boldsymbol{\epsilon}$ with $\mathbf{z} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$, giving a likelihood-based generative interpretation, a posterior over latent codes, an EM algorithm for streaming data, and an estimate of the noise variance $\sigma^2_{\text{ML}}$ from the discarded eigenvalues.
>
> **Why:** Eigenvalues determine how much variance each direction carries while eigenvectors determine which directions those are; PPCA turns the geometric subspace into a probabilistic latent-variable model.
>
### Question 3

A GMM with three components fits data with one component whose covariance becomes singular after several EM iterations. Explain why the likelihood can diverge and give two mitigations.

> [!success]- Show solution
> **Answer:** If one component collapses onto a single data point, its covariance determinant approaches zero and the Gaussian density at that point grows without bound, making the log-likelihood diverge to infinity; this degenerate solution fits one point perfectly with a spike. Mitigations include adding a small positive diagonal elevation (covariance floor) or tying/sharing covariance matrices across components, using a Bayesian prior on covariances, or restricting weights/covariances; multiple restarts also avoid collapsing initializations.
>
> **Why:** Gaussian likelihoods are unbounded as variance goes to zero at a point; regularization or shared covariance prevents the singularity while keeping the model finite.

### Question 4

One EM iteration on data $\{-1, 0, 1\}$ with responsibilities $r_{n1} = [0.8, 0.2, 0.1]$ and $r_{n2} = [0.2, 0.8, 0.9]$ has initial component parameters $\mu_1 = -1$, $\mu_2 = 1$. Compute the updated means and mixture weights $N_1, N_2$ for this M-step.

> [!success]- Show solution
> **Answer:** $N_1 = 0.8 + 0.2 + 0.1 = 1.1$ and $N_2 = 0.2 + 0.8 + 0.9 = 1.9$. Updated means: $\mu_1 = (0.8(-1) + 0.2(0) + 0.1(1))/1.1 = -0.7/1.1 \approx -0.636$; $\mu_2 = (0.2(-1) + 0.8(0) + 0.9(1))/1.9 = 0.7/1.9 \approx 0.368$. Weights are $\pi_1 = 1.1/3 \approx 0.367$ and $\pi_2 = 1.9/3 \approx 0.633$.
>
> **Why:** The M-step is a responsibility-weighted average of the data for each component mean and total responsibility over $N$ for the weights.

### Question 5

Derive the ELBO identity and explain why the E-step is exact posterior inference. Use the notation $p(\mathbf{x}, \mathbf{z} \mid \theta)$ and $q(\mathbf{z})$.

> [!success]- Show solution
> **Answer:** Since $p(\mathbf{x} \mid \theta) = \int p(\mathbf{x}, \mathbf{z} \mid \theta)\,\mathrm{d}\mathbf{z} = \int q(\mathbf{z}) \frac{p(\mathbf{x}, \mathbf{z} \mid \theta)}{q(\mathbf{z})}\,\mathrm{d}\mathbf{z}$, Jensen's inequality gives $\log p(\mathbf{x} \mid \theta) \ge E_q[\log \frac{p(\mathbf{x}, \mathbf{z} \mid \theta)}{q(\mathbf{z})}]$. The difference between the left side and the bound equals
>
> $\int q(\mathbf{z}) \log \frac{q(\mathbf{z})}{p(\mathbf{z} \mid \mathbf{x}, \theta)}\,\mathrm{d}\mathbf{z} = \operatorname{KL}(q \,\|\, p(\mathbf{z} \mid \mathbf{x}, \theta))$.
>
> Setting $q(\mathbf{z}) = p(\mathbf{z} \mid \mathbf{x}, \theta^{(t)})$ makes this KL zero, so the ELBO equals the true log-likelihood at the current parameters, and the M-step then increases it.
>
> **Why:** The KL gap is nonnegative and vanishes exactly at the true posterior, which is the definition of the E-step; maximizing the expected complete-data log-likelihood under that posterior is the M-step.

### Question 6

A soft-margin SVM is trained with a very large $C$. What happens to the margin, the number of support vectors, and training errors? Explain via the primal objective.

> [!success]- Show solution
> **Answer:** Large $C$ heavily penalizes slack variables, so the optimizer prioritizes satisfying $y_n(\mathbf{w}^{\top}\mathbf{x}_n + b) \ge 1 - \xi_n$ with small $\xi_n$; the margin $2/\lVert \mathbf{w}\rVert$ becomes narrower, training errors decrease, and typically more points become support vectors (including boundary violators with $\alpha_n = C$). With very large $C$ the model approaches the hard-margin classifier and risks overfitting.
>
> **Why:** The primal trades $\frac{1}{2}\lVert \mathbf{w}\rVert^2$ against $C\sum\xi_n$; increasing $C$ shifts weight from margin width to violation penalty.

### Question 7

For a one-dimensional dataset with labels $y = [+1, -1]$, points $x = [1, -1]$, train a hard-margin SVM. Find $w$, $b$, the margin width, and the support vectors.

> [!success]- Show solution
> **Answer:** Minimize $\frac{1}{2}w^2$ subject to $w \cdot 1 + b \ge 1$ and $w \cdot (-1) + b \le -1$. At the optimum both constraints are active: $w + b = 1$ and $-w + b = -1$. Adding gives $2b = 0$, so $b = 0$, and then $w = 1$. The margin width is $2/|w| = 2$, and both points lie on the margin, so both are support vectors.
>
> **Why:** The maximum-margin hyperplane in 1D is the midpoint between the nearest opposite-class points, with the margin boundaries at $\pm 1$; both constraints are active.
>
### Question 8

Explain why the dual SVM makes the kernel trick possible, and state one condition a function must satisfy to be a valid kernel. Give an example kernel and one caveat when using it.

> [!success]- Show solution
> **Answer:** In the dual, the primal features $\mathbf{x}_i$ appear only inside inner products $\langle \mathbf{x}_i, \mathbf{x}_j \rangle$; replacing each inner product with a kernel $k(\mathbf{x}_i, \mathbf{x}_j)$ implicitly maps data to a feature space where a linear SVM corresponds to a nonlinear boundary in the original space, without ever constructing $\phi(\mathbf{x})$. A valid kernel must be symmetric and have a positive semidefinite Gram matrix for every finite sample (Mercer's condition). An RBF kernel $k(\mathbf{x}, \mathbf{z}) = \exp(-\lVert \mathbf{x} - \mathbf{z}\rVert^2/(2\ell^2))$ is valid for all bandwidths $\ell > 0$, but its bandwidth critically controls smoothness and overfitting, and its infinite-dimensional feature space makes explicit computation impossible.
>
> **Why:** The dual derivation eliminates $\mathbf{w}$ in favor of inner products between training examples, and the representer theorem's structure means any valid positive definite similarity can stand in for the Euclidean inner product.

## References

[1] **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020).** *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. https://mml-book.com — Primary textbook, Chapter 10 (*Dimensionality Reduction with Principal Component Analysis*), Chapter 11 (*Density Estimation with Gaussian Mixture Models*), and Chapter 12 (*Classification with Support Vector Machines*).
[2] **Karl Pearson (1901).** *On Lines and Planes of Closest Fit to Systems of Points in Space.* Philosophical Magazine, 2(11), 559–572. — Early formulation of principal component analysis as orthogonal lines and planes of best fit.
[3] **Harold Hotelling (1933).** *Analysis of a Complex of Statistical Variables into Principal Components.* Journal of Educational Psychology, 24(6), 417–441. — Formalized principal components as eigenvectors of the covariance/correlation matrix and popularized the method in statistics.
[4] **A. P. Dempster, N. M. Laird, D. B. Rubin (1977).** *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B, 39(1), 1–38. — Foundational paper formalizing the EM algorithm for maximum likelihood with latent or missing data.
[5] **Corinna Cortes, Vladimir Vapnik (1995).** *Support-Vector Networks.* Machine Learning, 20(3), 273–297. DOI: 10.1007/BF00994018. https://doi.org/10.1007/BF00994018 — Introduces the soft-margin support vector machine and its dual kernel formulation.
[6] **Diederik P. Kingma, Max Welling (2013).** *Auto-Encoding Variational Bayes.* arXiv:1312.6114. https://arxiv.org/abs/1312.6114 — Introduces variational autoencoders, which combine latent-variable generative models with amortized variational inference and the ELBO.

**Next chapter:** Continue to [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/03_Density_Estimation_With_GMMs_And_EM|03 — Density estimation, Gaussian mixture models, and EM]], where the overview's GMM and ELBO formulas are derived in full detail with closed-form M-step proofs, numerical stability, and a runnable EM implementation.
