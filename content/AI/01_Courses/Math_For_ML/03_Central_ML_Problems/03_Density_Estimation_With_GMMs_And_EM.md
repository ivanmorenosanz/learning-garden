---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Ch. 11 — Density Estimation with Gaussian Mixture Models"
  - "A. P. Dempster, N. M. Laird, D. B. Rubin (1977), Maximum Likelihood from Incomplete Data via the EM Algorithm"
  - "Diederik P. Kingma, Max Welling (2013), Auto-Encoding Variational Bayes"
  - "Ian Goodfellow, Yoshua Bengio, Aaron Courville (2016), Deep Learning"
related:
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines|02 — PCA, GMMs, EM, and support vector machines]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/04_Support_Vector_Machines_And_Kernel_Methods|04 — Support vector machines and kernel methods]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|Variational autoencoders and the ELBO]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, Bayesian inference, and information theory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]]"
tags:
  - ai
  - math
  - density-estimation
  - gaussian-mixture-model
  - em-algorithm
  - elbo
  - variational-inference
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Density estimation, Gaussian mixture models, and EM

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 3 — Central ML problems]] · Prev: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines|02 — PCA, GMMs, EM, and support vector machines]] · Next: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/04_Support_Vector_Machines_And_Kernel_Methods|04 — Support vector machines and kernel methods]]

> [!abstract] Abstract
> Density estimation asks for a compact parametric probability distribution that explains a dataset, and a single Gaussian is too rigid for multimodal or clustered data [1]. A Gaussian mixture model (GMM) writes the density as a convex combination of $K$ weighted Gaussians and introduces a discrete latent indicator for which component generated each point [1][2]. Because the logarithm of a sum blocks a closed-form maximum-likelihood solution, the expectation–maximization (EM) algorithm alternates exact posterior responsibilities in the E-step with closed-form weighted parameter updates in the M-step, obtaining a monotone ascent on the log-likelihood through the evidence lower bound (ELBO) [1][2]. This chapter derives every update from first principles, proves monotonicity via Jensen's inequality and the KL decomposition, exposes the singular-covariance pathology and log-sum-exp stabilization, and implements a verified NumPy GMM before connecting the same bound to variational autoencoders [3][4].

**In one sentence:** A Gaussian mixture model represents a complex density as a convex combination of simple Gaussians, and EM maximizes its likelihood by alternating exact component posteriors with closed-form weighted Gaussian fits while monotonically increasing an ELBO.

**If you remember only one thing:** The E-step sets the variational distribution to the exact posterior (the responsibilities), the M-step maximizes the expected complete-data log-likelihood, and the gap between the log-likelihood and the ELBO is the KL divergence to that posterior.

> [!info] New to mixture models and latent variables?
> Picture a city at night seen from a satellite. A single bell curve is like one huge spotlight centered downtown: it cannot describe a city with three distinct neighborhoods. A mixture model places several floodlights with different positions, widths, and brightness weights, and their sum paints the city's density. The twist is that for each lit house we do not know which floodlight is responsible, so we write a latent label for the source. EM is the alternating ritual: first estimate how much each floodlight is responsible for each house given the current floodlights, then move and reshape each floodlight to better fit the houses it is responsible for. Repeat until the picture stops improving.

```mermaid
flowchart TD
  D["Observed data X = {x_1, ..., x_N}"] --> M["GMM density p(x) = sum_k pi_k N(x | mu_k, Sigma_k)"]
  Z["Discrete latent indicator z in {0,1}^K"] --> M
  M --> L["Log-likelihood log p(X | theta) = sum_n log sum_k pi_k N(x_n | mu_k, Sigma_k)"]
  L --> E["E-step: responsibilities r_nk = posterior p(z_nk = 1 | x_n, theta)"]
  E --> Q["Expected complete-data log-likelihood Q(theta | theta^(t))"]
  Q --> MS["M-step: closed-form updates for mu_k, Sigma_k, pi_k"]
  MS --> L
  E --> ELBO["ELBO = Q + entropy(q); gap = KL(q || posterior)"]
  ELBO --> VAE["Variational autoencoder: q_phi(z | x) learned by gradient ascent [3]"]
```

*Figure 1: The Gaussian mixture model, its latent-variable representation, the EM cycle, and the bridge from EM's exact ELBO to variational autoencoders.*

## 1. Density estimation and the Gaussian mixture model

Density estimation represents a dataset $\mathcal{X} = \{\mathbf{x}_1, \dots, \mathbf{x}_N\}$ with $\mathbf{x}_n \in \mathbb{R}^D$ by a parametric distribution $p(\mathbf{x} \mid \boldsymbol{\theta})$ that should assign high probability to regions where data concentrate and low probability elsewhere [1]. A single multivariate Gaussian

$$
\mathcal{N}(\mathbf{x} \mid \boldsymbol{\mu}, \boldsymbol{\Sigma}) = \frac{1}{(2\pi)^{D/2}\det(\boldsymbol{\Sigma})^{1/2}} \exp\!\left(-\frac{1}{2}(\mathbf{x}-\boldsymbol{\mu})^{\top}\boldsymbol{\Sigma}^{-1}(\mathbf{x}-\boldsymbol{\mu})\right)
$$

has only one mode, so it fails whenever the data contain several clusters or curved ridges [1]. Here $\mathbf{x}$ is a $D$-dimensional observation, $\boldsymbol{\mu} \in \mathbb{R}^D$ is the mean, $\boldsymbol{\Sigma} \in \mathbb{R}^{D \times D}$ is a symmetric positive definite covariance matrix, and $\det(\boldsymbol{\Sigma})$ is its determinant.

A **mixture model** replaces the single base distribution with a convex combination of $K$ simple distributions:

$$
p(\mathbf{x} \mid \boldsymbol{\theta}) = \sum_{k=1}^{K} \pi_k\, p_k(\mathbf{x}), \qquad 0 \le \pi_k \le 1, \qquad \sum_{k=1}^{K}\pi_k = 1,
$$

where $\pi_k$ is the mixing weight of component $k$ and $p_k$ belongs to a parametric family [1]. Choosing Gaussians for the components yields a **Gaussian mixture model**:

$$
p(\mathbf{x} \mid \boldsymbol{\theta}) = \sum_{k=1}^{K} \pi_k\,\mathcal{N}(\mathbf{x} \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k), \qquad \boldsymbol{\theta} = \{\pi_k, \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k\}_{k=1}^{K}.
$$

The parameter set $\boldsymbol{\theta}$ collects all $K$ weights, $K$ mean vectors, and $K$ covariance matrices; the number of free parameters is $K - 1 + KD + K D(D+1)/2$ for unconstrained covariances [1]. For $K = 1$ the model collapses back to a single Gaussian, so the mixture is a strict generalization whose expressiveness grows with $K$.

**Worked example (MML running example).** Consider the one-dimensional dataset $\mathcal{X} = \{-3, -2.5, -1, 0, 2, 4, 5\}$ with $N = 7$ points and $K = 3$ components [1]. The book initializes

$$
p_1(x) = \mathcal{N}(x \mid -4, 1), \qquad p_2(x) = \mathcal{N}(x \mid 0, 0.2), \qquad p_3(x) = \mathcal{N}(x \mid 8, 3),
$$

with equal weights $\pi_1 = \pi_2 = \pi_3 = 1/3$. The third component starts far to the right of every observation; after one EM cycle its weight rises to roughly $0.42$ ($N_3/N \approx 2.934/7$) while the first component shifts right from $-4$ to about $-2.7$ toward the negative cluster, showing how responsibilities redistribute mass toward data.

*Table 1: Single Gaussian versus Gaussian mixture model for density estimation [1].*

| Property | Single Gaussian ($K = 1$) | Gaussian mixture ($K > 1$) |
|---|---|---|
| Density shape | Unimodal and ellipsoidal | Multimodal, flexible convex combination |
| Parameters | $\boldsymbol{\mu}, \boldsymbol{\Sigma}$ only | $\pi_k, \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k$ for each $k$ |
| Maximum likelihood | Closed form: sample mean and covariance | No closed form: coupled responsibilities |
| Latent interpretation | None | Discrete component indicator $z \in \{0,1\}^K$ |
| Typical pathologies | Underfitting multimodal data | Singular covariance collapse, local optima |

## 2. Maximum likelihood and component responsibilities

Because the observations are assumed independent and identically distributed, the likelihood factorizes as $p(\mathcal{X} \mid \boldsymbol{\theta}) = \prod_{n=1}^{N} p(\mathbf{x}_n \mid \boldsymbol{\theta})$, and the log-likelihood is

$$
\mathcal{L}(\boldsymbol{\theta}) = \log p(\mathcal{X} \mid \boldsymbol{\theta}) = \sum_{n=1}^{N} \log \left( \sum_{k=1}^{K} \pi_k\,\mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k) \right).
$$

The logarithm wraps a sum, so it cannot be moved inside the sum over components; differentiating and setting gradients to zero leaves the parameters coupled through every responsibility [1]. This structural obstruction is why a closed-form maximum-likelihood estimator does not exist even though each individual Gaussian has one.

Introduce a one-hot latent variable $\mathbf{z}_n \in \{0,1\}^K$ with $\sum_k z_{nk} = 1$, where $p(z_{nk} = 1) = \pi_k$ and $p(\mathbf{x}_n \mid z_{nk} = 1) = \mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$ [1]. Marginalizing the latent indicator recovers the GMM density:

$$
p(\mathbf{x}_n \mid \boldsymbol{\theta}) = \sum_{\mathbf{z}_n} p(\mathbf{x}_n \mid \mathbf{z}_n, \boldsymbol{\theta})\,p(\mathbf{z}_n \mid \boldsymbol{\theta}) = \sum_{k=1}^{K} \pi_k\,\mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k).
$$

Bayes' theorem over the discrete latent indicator gives the **responsibility**

$$
r_{nk} := p(z_{nk} = 1 \mid \mathbf{x}_n, \boldsymbol{\theta}) = \frac{\pi_k\,\mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)}{\sum_{j=1}^{K} \pi_j\,\mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}.
$$

Each $r_{nk} \ge 0$ and $\sum_{k=1}^{K} r_{nk} = 1$, so the row $\mathbf{r}_n \in \Delta^{K-1}$ is a probability vector over components and acts as a **soft assignment** of point $n$ [1]. The total responsibility of component $k$ is

$$
N_k := \sum_{n=1}^{N} r_{nk}, \qquad \sum_{k=1}^{K} N_k = N.
$$

For the book's running example, the initial responsibility matrix has row $n = 2$ (point $-2.5$) equal to $[1.0, 0.0, 0.0]$ and row $n = 3$ (point $-1$) equal to $[0.057, 0.943, 0.0]$, giving $N_1 = 2.058$, $N_2 = 2.008$, and $N_3 = 2.934$ [1]. Notice that point $-1$ is split softly between components 1 and 2 because it lies between their means.

> [!question]- Think first: Why is $r_{nk}$ a posterior probability rather than a free clustering assignment, and what changes if we harden it to $\arg\max_k r_{nk}$?
> **Solution:** $r_{nk}$ is exactly $p(z_{nk} = 1 \mid \mathbf{x}_n, \boldsymbol{\theta})$ by Bayes' theorem, so it is fixed by the current parameters and the observed point; it is not an independent optimization variable. Hardening it to $\arg\max_k r_{nk}$ discards uncertainty and turns the M-step into $k$-means-style updates, losing the smooth gradients and monotone ELBO guarantee of soft EM.
>
> **Why:** Soft assignments preserve the exact posterior needed to make the KL gap vanish in the E-step; hard assignments approximate that posterior with a point mass.

## 3. The EM algorithm from Jensen's inequality and the ELBO

For any distribution $q(\mathbf{z})$ over the latent variables and any parameters $\boldsymbol{\theta}$, multiply and divide inside the marginal likelihood and apply Jensen's inequality to the concave logarithm:

$$
\log p(\mathbf{x} \mid \boldsymbol{\theta}) = \log \int q(\mathbf{z}) \frac{p(\mathbf{x}, \mathbf{z} \mid \boldsymbol{\theta})}{q(\mathbf{z})}\,\mathrm{d}\mathbf{z} \ge \int q(\mathbf{z}) \log \frac{p(\mathbf{x}, \mathbf{z} \mid \boldsymbol{\theta})}{q(\mathbf{z})}\,\mathrm{d}\mathbf{z} =: \mathcal{L}(q, \boldsymbol{\theta}).
$$

Here $q(\mathbf{z})$ is any variational distribution over latent variables, $\mathbf{x}$ collects the observations, $\mathbf{z}$ collects all latent indicators, and $\mathcal{L}(q, \boldsymbol{\theta})$ is the **evidence lower bound (ELBO)**. The gap is exactly a Kullback–Leibler divergence:

$$
\log p(\mathbf{x} \mid \boldsymbol{\theta}) = \mathcal{L}(q, \boldsymbol{\theta}) + \operatorname{KL}\!\left(q(\mathbf{z}) \,\|\, p(\mathbf{z} \mid \mathbf{x}, \boldsymbol{\theta})\right) \ge \mathcal{L}(q, \boldsymbol{\theta}),
$$

where $\operatorname{KL}(q \,\|\, p) = \int q(\mathbf{z}) \log \frac{q(\mathbf{z})}{p(\mathbf{z})}\,\mathrm{d}\mathbf{z} \ge 0$ with equality if and only if $q = p$ almost everywhere. This identity immediately dictates the two EM steps.

**E-step.** With $\boldsymbol{\theta}^{(t)}$ fixed, the log-likelihood is constant in $q$, so maximizing the ELBO over $q$ means minimizing the KL term. Its unique minimizer is the exact posterior

$$
q^{(t)}(\mathbf{z}) = p(\mathbf{z} \mid \mathbf{x}, \boldsymbol{\theta}^{(t)}), \qquad q^{(t)}(z_{nk} = 1) = r_{nk}^{(t)},
$$

which sets the KL gap to zero and raises the ELBO to the current log-likelihood [1][2].

**M-step.** With $q^{(t)}$ fixed, maximize the expected complete-data log-likelihood

$$
Q(\boldsymbol{\theta} \mid \boldsymbol{\theta}^{(t)}) = \mathbb{E}_{q^{(t)}}\left[\log p(\mathbf{x}, \mathbf{z} \mid \boldsymbol{\theta})\right] = \sum_{n=1}^{N} \sum_{k=1}^{K} r_{nk}^{(t)} \left( \log \pi_k + \log \mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k) \right).
$$

**Theorem (monotonicity of EM).** Every full EM iteration satisfies $\mathcal{L}(\boldsymbol{\theta}^{(t+1)}) \ge \mathcal{L}(\boldsymbol{\theta}^{(t)})$.

*Proof.* After the E-step, the ELBO equals the log-likelihood at $\boldsymbol{\theta}^{(t)}$ because the KL gap is zero. The M-step chooses $\boldsymbol{\theta}^{(t+1)} = \arg\max_{\boldsymbol{\theta}} Q(\boldsymbol{\theta} \mid \boldsymbol{\theta}^{(t)}) = \arg\max_{\boldsymbol{\theta}} \mathcal{L}(q^{(t)}, \boldsymbol{\theta})$, so $\mathcal{L}(q^{(t)}, \boldsymbol{\theta}^{(t+1)}) \ge \mathcal{L}(q^{(t)}, \boldsymbol{\theta}^{(t)}) = \log p(\mathbf{x} \mid \boldsymbol{\theta}^{(t)})$. Finally, for any $\boldsymbol{\theta}$, the KL gap is nonnegative, so $\log p(\mathbf{x} \mid \boldsymbol{\theta}^{(t+1)}) \ge \mathcal{L}(q^{(t)}, \boldsymbol{\theta}^{(t+1)})$. Chaining the inequalities proves the claim. $\square$

The proof guarantees monotone nondecrease of the log-likelihood, not convergence to the global optimum: fixed points satisfy stationarity but can be saddle points, local maxima, or boundary singularities [1][2].

```mermaid
flowchart LR
  T["theta^(t): current pi, mu, Sigma"] --> E["E-step: r_nk = p(z_nk = 1 | x_n, theta^(t))"]
  E --> B["KL gap = 0, ELBO = log p(X | theta^(t))"]
  B --> M["M-step: maximize sum_n sum_k r_nk log(pi_k N(x_n | mu_k, Sigma_k))"]
  M --> U["theta^(t+1): log-likelihood >= previous"]
  U --> E
```

*Figure 2: Coordinate ascent on the ELBO. The E-step chooses the exact posterior and closes the KL gap; the M-step maximizes the expected complete-data log-likelihood under that posterior.*

*Table 2: The ELBO decomposition and what each EM step optimizes [1][2].*

| Step | Fixed quantity | Optimized quantity | Closed-form result | Effect on objective |
|---|---|---|---|---|
| E-step | $\boldsymbol{\theta}^{(t)}$ | $q(\mathbf{z})$ | $r_{nk} = p(z_{nk}=1 \mid \mathbf{x}_n, \boldsymbol{\theta}^{(t)})$ | KL gap becomes zero; ELBO reaches log-likelihood |
| M-step | $q = q^{(t)}$ | $\boldsymbol{\theta}$ | Weighted mean, covariance, and weight updates | $Q(\boldsymbol{\theta} \mid \boldsymbol{\theta}^{(t)})$ and ELBO nondecrease |
| Full iteration | — | both | $\boldsymbol{\theta}^{(t+1)}$ | $\log p(\mathcal{X} \mid \boldsymbol{\theta}^{(t+1)}) \ge \log p(\mathcal{X} \mid \boldsymbol{\theta}^{(t)})$ |

## 4. Closed-form M-step derivations

Maximizing $Q$ decouples into one weighted Gaussian problem per component. Write

$$
Q(\boldsymbol{\theta} \mid \boldsymbol{\theta}^{(t)}) = \sum_{k=1}^{K}\left[ N_k \log \pi_k - \frac{N_k D}{2}\log(2\pi) - \frac{N_k}{2}\log\det(\boldsymbol{\Sigma}_k) - \frac{1}{2}\sum_{n=1}^{N} r_{nk}(\mathbf{x}_n - \boldsymbol{\mu}_k)^{\top}\boldsymbol{\Sigma}_k^{-1}(\mathbf{x}_n - \boldsymbol{\mu}_k) \right],
$$

where all $r_{nk}$ and $N_k$ are frozen from the E-step.

**Mean update.** Differentiating the row for component $k$ with respect to $\boldsymbol{\mu}_k$ uses the identity $\frac{\partial}{\partial \boldsymbol{\mu}}(\mathbf{x}-\boldsymbol{\mu})^{\top}\boldsymbol{\Sigma}^{-1}(\mathbf{x}-\boldsymbol{\mu}) = -2\boldsymbol{\Sigma}^{-1}(\mathbf{x}-\boldsymbol{\mu})$. Setting the gradient to zero gives $\sum_n r_{nk}\boldsymbol{\Sigma}_k^{-1}(\mathbf{x}_n - \boldsymbol{\mu}_k) = \mathbf{0}$, and multiplying by $\boldsymbol{\Sigma}_k$ yields

$$
\boldsymbol{\mu}_k^{\text{new}} = \frac{1}{N_k}\sum_{n=1}^{N} r_{nk}\mathbf{x}_n.
$$

This is a responsibility-weighted sample average: each data point pulls $\boldsymbol{\mu}_k$ with strength $r_{nk}$ [1].

**Covariance update.** Differentiating with respect to the symmetric positive definite matrix $\boldsymbol{\Sigma}_k$ uses

$$
\frac{\partial}{\partial \boldsymbol{\Sigma}} \log\det(\boldsymbol{\Sigma}) = \boldsymbol{\Sigma}^{-1}, \qquad \frac{\partial}{\partial \boldsymbol{\Sigma}}(\mathbf{x}-\boldsymbol{\mu})^{\top}\boldsymbol{\Sigma}^{-1}(\mathbf{x}-\boldsymbol{\mu}) = -\boldsymbol{\Sigma}^{-1}(\mathbf{x}-\boldsymbol{\mu})(\mathbf{x}-\boldsymbol{\mu})^{\top}\boldsymbol{\Sigma}^{-1}.
$$

Stationarity of the $k$-th row gives

$$
-\frac{N_k}{2}\boldsymbol{\Sigma}_k^{-1} + \frac{1}{2}\boldsymbol{\Sigma}_k^{-1}\left(\sum_{n=1}^{N} r_{nk}(\mathbf{x}_n - \boldsymbol{\mu}_k)(\mathbf{x}_n - \boldsymbol{\mu}_k)^{\top}\right)\boldsymbol{\Sigma}_k^{-1} = \mathbf{0},
$$

and multiplying on the left and right by $\boldsymbol{\Sigma}_k$ yields

$$
\boldsymbol{\Sigma}_k^{\text{new}} = \frac{1}{N_k}\sum_{n=1}^{N} r_{nk}(\mathbf{x}_n - \boldsymbol{\mu}_k^{\text{new}})(\mathbf{x}_n - \boldsymbol{\mu}_k^{\text{new}})^{\top}.
$$

In the M-step, both the mean and covariance use the updated mean $\boldsymbol{\mu}_k^{\text{new}}$, since $Q$ is maximized over the pair jointly; using the old mean inside the covariance is a common implementation bug [1].

**Weight update.** Weights must satisfy the simplex constraint $\sum_k \pi_k = 1$, so form the Lagrangian

$$
\widetilde{Q}(\boldsymbol{\pi}, \lambda) = \sum_{k=1}^{K} N_k \log \pi_k + \lambda\left(\sum_{k=1}^{K}\pi_k - 1\right).
$$

Differentiating with respect to $\pi_k$ gives $N_k/\pi_k + \lambda = 0$, so $\pi_k = -N_k/\lambda$. Summing over $k$ and using $\sum_k \pi_k = 1$ gives $-N/\lambda = 1$, hence $\lambda = -N$ and

$$
\pi_k^{\text{new}} = \frac{N_k}{N}.
$$

The mixture weight is the fraction of total responsibility assigned to component $k$ [1].

> [!question]- Think first: Starting from a single Gaussian fit, why does the first M-step not leave all components identical even with symmetric initialization?
> **Solution:** If all components share identical $\pi_k, \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k$, every responsibility column is identical ($r_{nk} = 1/K$), so the M-step keeps all components identical forever: the mixture is unidentifiable and stuck at a saddle. Breaking symmetry—for example by initializing means at different data points or with $k$-means++—is therefore essential.
>
> **Why:** The log-likelihood is invariant under permuting components, and symmetric critical points have zero gradient directions along which splitting the components increases the likelihood.

*Table 3: $k$-means as the isotropic, vanishing-noise limit of GMM EM [1].*

| Aspect | $k$-means clustering | Gaussian mixture EM |
|---|---|---|
| Assignment | Hard one-hot $\arg\min_k \lVert \mathbf{x}_n - \boldsymbol{\mu}_k \rVert^2$ | Soft responsibilities $r_{nk} \in [0,1]$ |
| Parameters per cluster | Centroid $\boldsymbol{\mu}_k$ | $\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k, \pi_k$ |
| Covariance assumption | Shared spherical $\boldsymbol{\Sigma}_k = \sigma^2 \mathbf{I}$ with $\sigma \to 0$ | Learned per-component covariance |
| Objective | Sum of within-cluster squared distances | Mixture log-likelihood |
| Convergence | Always finite termination to partition | Monotone nondecrease, may stall at local optimum |

## 5. Numerical stability, singularities, and practical failure modes

**Log-sum-exp stabilization.** Naive computation overflows or underflows when $\log \mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$ is very negative. Since $\log \sum_k \exp(a_k) = a_{\max} + \log \sum_k \exp(a_k - a_{\max})$, one computes log-weighted densities

$$
\ell_{nk} = \log \pi_k - \frac{D}{2}\log(2\pi) - \frac{1}{2}\log\det(\boldsymbol{\Sigma}_k) - \frac{1}{2}(\mathbf{x}_n - \boldsymbol{\mu}_k)^{\top}\boldsymbol{\Sigma}_k^{-1}(\mathbf{x}_n - \boldsymbol{\mu}_k),
$$

normalizes responsibilities in log space with $r_{nk} = \exp(\ell_{nk} - \operatorname{logsumexp}_j \ell_{nj})$, and evaluates the total log-likelihood as $\sum_n \operatorname{logsumexp}_k \ell_{nk}$. Using a Cholesky factorization $\boldsymbol{\Sigma}_k = \mathbf{L}_k\mathbf{L}_k^{\top}$ gives $\log\det\boldsymbol{\Sigma}_k = 2\sum_d \log (L_k)_{dd}$ and solves the quadratic form with triangular solves for better numerical stability than forming $\boldsymbol{\Sigma}_k^{-1}$.

**Singular covariance collapse.** The Gaussian density at a point diverges as $\det(\boldsymbol{\Sigma}_k) \to 0$. If a component is responsible for fewer than $D + 1$ effective points or all its assigned points are nearly coplanar, its covariance becomes singular and the likelihood can diverge toward infinity at those points [1]. Practical remedies include adding a small diagonal floor $\boldsymbol{\Sigma}_k \leftarrow \boldsymbol{\Sigma}_k + \epsilon \mathbf{I}$, using a Bayesian prior (inverse-Wishart, which adds a PSD term proportional to prior scatter), tying covariance matrices across components, or imposing a minimum component weight.

**Local optima and model selection.** EM descends a non-convex objective, so initialization matters; multiple random restarts or $k$-means-based initialization are standard. The number of components $K$ is a model-selection decision that cross-validation or penalized criteria such as BIC and AIC can guide, because increasing $K$ always improves training likelihood without necessarily improving generalization [1].

**Bad:**

```text
Compute exp(log_likelihood) directly, invert covariance with np.linalg.inv,
allow zero-weight components to fit one point with variance 1e-12, and stop
at the first restart.
```

**Good:**

```text
Work in log space with logsumexp, stabilize covariance with a small diagonal
floor or Cholesky, run multiple restarts (for example k-means++ seeds),
select K with held-out likelihood or BIC, and monitor the monotone log-likelihood.
```

> [!warning] Technical rigor note
> The monotone EM proof assumes the exact posterior is used in the E-step and that every M-step maximizes $Q$; under approximations or truncated optimization, monotonicity can fail. The book's running example reports log-likelihood values printed as positive numbers in its worked figure (it plots negative log-likelihood), so sign conventions must be checked when reproducing numbers. Also, a GMM with unbounded covariance parameters has no maximum when a component collapses on a data point; the likelihood supremum is infinite, not merely a poor local optimum, so regularization or a prior is mathematically necessary for a well-posed objective. Finally, EM's exact E-step is only tractable because the latent indicator is discrete and finite; for nonlinear continuous latents such as deep decoders, the posterior is intractable and one must resort to variational approximations or sampling [3][4].

```python
import numpy as np

def log_gaussian(X, mu, cov):
    """Stable log N(X | mu, cov) using Cholesky, shape (N,)."""
    d = X.shape[1]
    L = np.linalg.cholesky(cov)
    diff = X - mu
    # solve L y = diff^T
    y = np.linalg.solve(L, diff.T)
    quad = np.sum(y ** 2, axis=0)
    logdet = 2.0 * np.sum(np.log(np.diag(L)))
    return -0.5 * (d * np.log(2 * np.pi) + logdet + quad)

def logsumexp(a, axis=None, keepdims=False):
    a_max = np.max(a, axis=axis, keepdims=True)
    out = a_max + np.log(np.sum(np.exp(a - a_max), axis=axis, keepdims=True))
    if not keepdims:
        out = np.squeeze(out, axis=axis)
    return out

def gmm_loglik(X, pis, mus, covs):
    log_joint = np.stack(
        [np.log(pis[k]) + log_gaussian(X, mus[k], covs[k]) for k in range(len(pis))],
        axis=1,
    )
    return logsumexp(log_joint, axis=1).sum(), log_joint

def em_gmm(X, K=3, iters=100, reg=1e-4, seed=0):
    rng = np.random.default_rng(seed)
    N, D = X.shape
    # k-means++ style initialization of means
    mus = [X[rng.integers(N)]]
    for _ in range(1, K):
        d2 = np.min([np.sum((X - m) ** 2, axis=1) for m in mus], axis=0)
        probs = d2 / d2.sum()
        mus.append(X[rng.choice(N, p=probs)])
    mus = np.array(mus)
    covs = np.array([np.cov(X.T) + reg * np.eye(D) for _ in range(K)])
    pis = np.full(K, 1.0 / K)
    history = []
    for _ in range(iters):
        ll, log_joint = gmm_loglik(X, pis, mus, covs)
        history.append(ll)
        # E-step: responsibilities
        resp = np.exp(log_joint - logsumexp(log_joint, axis=1, keepdims=True))
        Nk = resp.sum(axis=0) + 1e-12
        # M-step
        mus = (resp.T @ X) / Nk[:, None]
        covs = np.empty((K, D, D))
        for k in range(K):
            diff = X - mus[k]
            covs[k] = (diff.T @ (resp[:, k:k+1] * diff)) / Nk[k] + reg * np.eye(D)
        pis = Nk / N
    ll, _ = gmm_loglik(X, pis, mus, covs)
    history.append(ll)
    return pis, mus, covs, np.array(history)

rng = np.random.default_rng(42)
X1 = rng.normal(loc=[-2.0, 0.0], scale=0.6, size=(120, 2))
X2 = rng.normal(loc=[2.0, 2.0], scale=0.8, size=(100, 2))
X3 = rng.normal(loc=[0.0, -2.0], scale=0.5, size=(80, 2))
X = np.vstack([X1, X2, X3])

pis, mus, covs, hist = em_gmm(X, K=3, iters=60, seed=7)
print("weights:", np.round(np.sort(pis), 3))
print("final log-likelihood:", round(hist[-1], 3))
print("monotone:", bool(np.all(np.diff(hist) >= -1e-6)))
assert np.all(np.diff(hist) >= -1e-6), "EM log-likelihood must be nondecreasing"
assert abs(pis.sum() - 1.0) < 1e-8
print("all GMM checks passed")
```

The script asserts each EM iteration does not decrease the log-likelihood, which is the numerical signature of the ELBO proof above. The same responsibility-and-expected-complete-data pattern appears in the [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|variational autoencoder and ELBO]] chapter, where the exact posterior of the E-step is replaced by a learned encoder $q_{\boldsymbol{\phi}}(\mathbf{z} \mid \mathbf{x})$ and the KL gap no longer vanishes [3].

> [!question]- Think first: In a VAE, why does replacing EM's exact E-step with a learned $q_{\boldsymbol{\phi}}(\mathbf{z} \mid \mathbf{x})$ break the monotone guarantee?
> **Solution:** EM's monotonicity relies on setting $q$ to the exact posterior so that the KL gap is exactly zero at the current parameters. With a flexible model, the encoder cannot in general match the true posterior, so a nonzero KL gap remains; the gradient of the ELBO is not the gradient of the exact log-likelihood, and optimizing $\boldsymbol{\phi}$ and $\boldsymbol{\theta}$ jointly by stochastic gradient ascent is not guaranteed to increase the true data log-likelihood at every step.
>
> **Why:** The ELBO is still a valid lower bound, but coordinate ascent is replaced by joint gradient optimization with approximation error and minibatch noise.

## Key takeaways

- A GMM is a convex combination of $K$ Gaussian densities whose parameters are the weights $\pi_k$, means $\boldsymbol{\mu}_k$, and covariances $\boldsymbol{\Sigma}_k$; it generalizes a single Gaussian but lacks a closed-form maximum-likelihood solution.
- The responsibility $r_{nk} = p(z_{nk} = 1 \mid \mathbf{x}_n, \boldsymbol{\theta})$ is the exact posterior probability that component $k$ generated point $n$ and serves as a soft assignment.
- Jensen's inequality yields the ELBO $\mathcal{L}(q, \boldsymbol{\theta})$, and the gap $\log p(\mathbf{x} \mid \boldsymbol{\theta}) - \mathcal{L}(q, \boldsymbol{\theta})$ is exactly $\operatorname{KL}(q \,\|\, p(\mathbf{z} \mid \mathbf{x}, \boldsymbol{\theta}))$.
- The E-step sets $q$ to the exact posterior (responsibilities), and the M-step maximizes the expected complete-data log-likelihood, giving closed-form updates $\boldsymbol{\mu}_k = \frac{1}{N_k}\sum_n r_{nk}\mathbf{x}_n$, $\boldsymbol{\Sigma}_k = \frac{1}{N_k}\sum_n r_{nk}(\mathbf{x}_n-\boldsymbol{\mu}_k)(\mathbf{x}_n-\boldsymbol{\mu}_k)^{\top}$, and $\pi_k = N_k/N$.
- Every full EM iteration is guaranteed not to decrease the log-likelihood, but convergence may be to a local optimum and depends on initialization and symmetry breaking.
- Numerical implementations must use log-sum-exp and Cholesky-based quadratic forms; a component collapsing onto a single point produces singular covariance and unbounded likelihood, so a diagonal floor, prior, or tied covariance is required.
- The variational autoencoder keeps the same ELBO decomposition but replaces the exact E-step with a learned approximate posterior $q_{\boldsymbol{\phi}}$, turning EM into stochastic variational inference with intractable posteriors [3].

## Chapter exam

Pass bar: solve at least 6 of 8 questions with notes and AI closed, and record your score in [[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]].

### Question 1

For the 1D data $\{-3, -2.5, -1, 0, 2, 4, 5\}$ with initial components $\mathcal{N}(-4,1)$, $\mathcal{N}(0,0.2)$, $\mathcal{N}(8,3)$ and equal weights, a point $x = -1$ has densities $\mathcal{N}(-1 \mid -4,1) \approx 0.00443$, $\mathcal{N}(-1 \mid 0,0.2) \approx 0.0629$, and $\mathcal{N}(-1 \mid 8,3) \approx 0.000371$. Compute its responsibility vector.

> [!success]- Show solution
> **Answer:** With equal weights the weights cancel in the numerator and denominator. The sum of densities is $0.00443 + 0.0629 + 0.000371 \approx 0.06770$, so $r = [0.00443, 0.0629, 0.000371] / 0.06770 \approx [0.0654, 0.9292, 0.0055]$. The responsibilities sum to 1.
>
> **Why:** Each component's responsibility is its weighted density divided by the mixture density at that point; the second component dominates because $-1$ is closest to its mean 0 relative to its small variance.

### Question 2

Derive the M-step update for the mixture weights from the Lagrangian $\widetilde{Q} = \sum_k N_k \log \pi_k + \lambda(\sum_k \pi_k - 1)$ and explain why $\lambda = -N$.

> [!success]- Show solution
> **Answer:** Stationarity in $\pi_k$ gives $N_k/\pi_k + \lambda = 0$, hence $\pi_k = -N_k/\lambda$. Summing over $k$ and enforcing $\sum_k \pi_k = 1$ gives $-\sum_k N_k/\lambda = -N/\lambda = 1$, so $\lambda = -N$ and $\pi_k = N_k/N$.
>
> **Why:** The simplex equality constraint ties all weights together through one Lagrange multiplier, and the sum of all responsibilities equals the number of data points $N$.

### Question 3

A colleague implements EM with responsibilities computed as $r_{nk} = \pi_k \mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$ without normalizing across $k$. What happens to the objective and the updates?

> [!success]- Show solution
> **Answer:** The rows no longer sum to 1, so $N_k = \sum_n r_{nk}$ does not sum to $N$, the weights $\pi_k = N_k/N$ do not sum to 1, and the quantity being maximized is no longer the expected complete-data log-likelihood under a valid posterior. The algorithm can diverge or drive weights above 1; the KL gap never becomes zero. Normalizing each row by $\sum_j \pi_j \mathcal{N}(\mathbf{x}_n \mid \boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)$ restores valid posteriors.
>
> **Why:** The E-step requires a valid probability distribution $q(\mathbf{z})$; unnormalized component likelihoods are not a distribution and invalidate Jensen's inequality and the M-step derivation.

### Question 4

Prove that EM's full iteration is monotone using the ELBO and KL decomposition. State exactly where each step's inequality comes from.

> [!success]- Show solution
> **Answer:** Write $\log p(\mathbf{x} \mid \boldsymbol{\theta}) = \mathcal{L}(q, \boldsymbol{\theta}) + \operatorname{KL}(q \,\|\, p(\mathbf{z} \mid \mathbf{x}, \boldsymbol{\theta})) \ge \mathcal{L}(q, \boldsymbol{\theta})$. In the E-step, choosing $q^{(t)}(\mathbf{z}) = p(\mathbf{z} \mid \mathbf{x}, \boldsymbol{\theta}^{(t)})$ makes the KL term zero, so $\mathcal{L}(q^{(t)}, \boldsymbol{\theta}^{(t)}) = \log p(\mathbf{x} \mid \boldsymbol{\theta}^{(t)})$. In the M-step, maximizing $Q = \mathcal{L}(q^{(t)}, \boldsymbol{\theta})$ gives $\mathcal{L}(q^{(t)}, \boldsymbol{\theta}^{(t+1)}) \ge \mathcal{L}(q^{(t)}, \boldsymbol{\theta}^{(t)})$. Finally, nonnegativity of KL gives $\log p(\mathbf{x} \mid \boldsymbol{\theta}^{(t+1)}) \ge \mathcal{L}(q^{(t)}, \boldsymbol{\theta}^{(t+1)})$, completing the chain.
>
> **Why:** The E-step and M-step are alternating exact maximizations of the same lower bound, and the bound is tight at the exact posterior.

### Question 5

A 2D GMM with $K = 4$ components is fitted to 30 points. After 20 iterations one component's covariance becomes numerically singular and the log-likelihood jumps from $-412$ to $+10^6$. Diagnose the mechanism and give three concrete fixes.

> [!success]- Show solution
> **Answer:** The component collapsed onto one or a few nearly identical points; its covariance determinant approaches zero, so the Gaussian density at those points diverges and the log-likelihood grows without bound. This is a degenerate supremum, not a good fit. Fixes: add a diagonal covariance floor $\boldsymbol{\Sigma}_k + \epsilon\mathbf{I}$, place an inverse-Wishart prior or other regularization on covariances, tie/share covariance matrices across components, enforce a minimum weight $N_k$ (merge or reinitialize dead components), or run multiple restarts and select a non-degenerate solution.
>
> **Why:** An unconstrained Gaussian mixture likelihood is unbounded when a component's covariance collapses on a data point; regularization or a prior makes the objective well-posed.

### Question 6

Explain how the EM algorithm for a GMM reduces to $k$-means in the limit of isotropic shared covariance $\boldsymbol{\Sigma}_k = \sigma^2\mathbf{I}$ with $\sigma \to 0$.

> [!success]- Show solution
> **Answer:** The log density of component $k$ is $-\frac{1}{2\sigma^2}\lVert \mathbf{x}_n - \boldsymbol{\mu}_k \rVert^2$ plus terms independent of $k$. As $\sigma \to 0$, the component with the smallest distance dominates the softmax responsibilities, so $r_{nk} \to 1$ for the nearest centroid and $0$ otherwise. The mean update becomes the ordinary centroid update, the covariance update becomes the shared within-cluster variance, and the weight update becomes the cluster proportion. The EM objective tends to the negative sum of within-cluster squared distances.
>
> **Why:** Softmax over $-\lVert \mathbf{x}_n - \boldsymbol{\mu}_k \rVert^2/(2\sigma^2)$ becomes a hard argmin as the inverse temperature $1/\sigma^2$ grows without bound.

### Question 7

Your log-likelihood evaluation returns `-inf` or `nan` after several EM iterations when clusters are well separated. What is the most likely numerical cause and how do you fix it?

> [!success]- Show solution
> **Answer:** Evaluating probabilities as a product of exp terms underflows to zero, and dividing zero by zero produces `nan`; or `log(sum_j pi_j N_j)` underflows when all component densities are tiny. Fix by computing log joint densities $\ell_{nk}$ with a Cholesky-based quadratic form and normalizing with log-sum-exp: $r_{nk} = \exp(\ell_{nk} - \operatorname{logsumexp}_j \ell_{nj})$, and evaluate the log-likelihood as $\sum_n \operatorname{logsumexp}_k \ell_{nk}$. Also keep a positive log-weight $\log \pi_k$ and guard against zero weights.
>
> **Why:** Log-sum-exp and Cholesky avoid overflow, underflow, and explicit matrix inversion, preserving ratio accuracy far from the means.

### Question 8

Describe the precise connection between a Gaussian mixture model trained by EM and a variational autoencoder, naming which object is exact in one and approximate in the other.

> [!success]- Show solution
> **Answer:** Both maximize the ELBO $\mathbb{E}_q[\log p(\mathbf{x}, \mathbf{z}) - \log q(\mathbf{z})]$ with respect to a latent-variable model. In a GMM, the latent variable is the discrete component indicator and the E-step computes the exact posterior $p(\mathbf{z} \mid \mathbf{x}, \boldsymbol{\theta})$ in closed form, making the KL gap zero at each E-step. In a VAE, the latent variable is continuous and the decoder is a neural network, so the posterior $p(\mathbf{z} \mid \mathbf{x}, \boldsymbol{\theta})$ is intractable; the encoder $q_{\boldsymbol{\phi}}(\mathbf{z} \mid \mathbf{x})$ approximates it and parameters are optimized jointly by stochastic gradients on the ELBO, so a nonzero KL gap can remain.
>
> **Why:** EM performs exact coordinate ascent on the ELBO with a tractable E-step; variational inference replaces exact inference with a learned approximate family when the model is deep and nonlinear.

## References

[1] **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020).** *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. https://mml-book.com — Primary textbook, Chapter 11 (*Density Estimation with Gaussian Mixture Models*), covering mixture models, responsibilities, closed-form mean/covariance/weight updates, EM, and the latent-variable perspective.

[2] **A. P. Dempster, N. M. Laird, D. B. Rubin (1977).** *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B, 39(1), 1–38. — Foundational paper formalizing the EM algorithm for maximum likelihood with missing or latent data.

[3] **Diederik P. Kingma, Max Welling (2013).** *Auto-Encoding Variational Bayes.* arXiv:1312.6114. https://arxiv.org/abs/1312.6114 — Introduces variational autoencoders and the reparameterized ELBO objective for latent-variable generative models with intractable posteriors.

[4] **Ian Goodfellow, Yoshua Bengio, Aaron Courville (2016).** *Deep Learning.* MIT Press. ISBN 978-0-262-03561-3. — Reference textbook for mixture models, EM, and deep generative model connections.

**Next chapter:** Continue to [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/04_Support_Vector_Machines_And_Kernel_Methods|04 — Support vector machines and kernel methods]], where the probabilistic density view gives way to a geometric maximum-margin classifier and its convex dual.