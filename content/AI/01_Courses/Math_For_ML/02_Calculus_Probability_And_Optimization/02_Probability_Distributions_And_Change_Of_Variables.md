---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Ch. 6 — Probability and Distributions"
  - "Kingma & Welling (2013), Auto-Encoding Variational Bayes"
  - "Dinh, Sohl-Dickstein & Bengio (2016), Density estimation using Real NVP"
  - "Kingma & Dhariwal (2018), Glow: Generative Flow with Invertible 1x1 Convolutions"
  - "Ho, Jain & Abbeel (2020), Denoising Diffusion Probabilistic Models"
  - "Song, Sohl-Dickstein, Kingma et al. (2020), Score-Based Generative Modeling through Stochastic Differential Equations"
related:
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/01_Vector_Calculus_Jacobians_And_Backpropagation|01 — Vector calculus, Jacobians, and backpropagation]]"
  - "[[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity|03 — Continuous optimization, Lagrange multipliers, and convexity]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, Bayesian inference, and information theory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
tags:
  - ai
  - math
  - probability
  - distributions
  - bayes
  - gaussian
  - exponential-family
  - change-of-variables
  - normalizing-flows
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Probability distributions and change of variables

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 2 — Calculus, probability, and optimization]] · Prev: [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/01_Vector_Calculus_Jacobians_And_Backpropagation|01 — Vector calculus, Jacobians, and backpropagation]] · Next: [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity|03 — Continuous optimization, Lagrange multipliers, and convexity]]

> [!abstract] Abstract
> Probabilistic modeling gives machine learning a language for uncertainty, data generation, and inference under incomplete information. Starting from probability spaces and random variables, the sum, product, and Bayes rules assemble joint, marginal, and conditional distributions, while expectations, covariances, conjugacy, and the exponential family yield compact summaries that close analytically [1]. This chapter derives Gaussian marginalization and conditioning, explains why Gaussian and Beta priors are conjugate and sufficient, and develops the change-of-variables formula whose Jacobian determinant defines likelihoods for normalizing flows and variational autoencoders [1][2][3][4]. These same tools govern diffusion models and score-based generative modeling, which repeatedly transform and condition distributions [5][6].

**In one sentence:** Probability calculus tells us how uncertainty combines, conditions, and transforms, and every modern generative model is an engineered chain of those three operations.

**If you remember only one thing:** Densities do not transform like functions under a nonlinear map; they pick up the absolute determinant of the Jacobian, and for a partition of a Gaussian the marginal is one block and the conditional is a Schur complement.

> [!info] New to probability distributions?
> Think of a weather forecast as a probability distribution over tomorrow's temperature. Conditioning is updating the forecast after you look out the window and notice it is raining; marginalization is ignoring humidity entirely and looking only at temperature; a change of variables is converting a forecast in degrees Celsius into one in degrees Fahrenheit, which stretches the scale and therefore changes the density height even though the underlying uncertainty did not change. A mixture model is a forecast office where several meteorologists each have a different forecast and a manager averages their predictions, and the responsibility of each meteorologist for a particular day is how much weight they get in hindsight.

```mermaid
flowchart TD
  J["Joint p(x, y)"] -->|"Sum rule: integrate y"| M["Marginal p(x)"]
  J -->|"Product rule: divide by p(y)"| C["Conditional p(x | y)"]
  P["Prior p(theta)"] -->|"Multiply by likelihood"| U["Unnormalized posterior"]
  L["Likelihood p(D | theta)"] --> U
  U -->|"Divide by evidence p(D)"| Q["Posterior p(theta | D)"]
  X["Base density p_Z(z)"] -->|"Invertible map x = f(z)"| Y["Transformed density p_X(x)"]
  Y -->|"Multiply by |det J|"| D["Density correction"]
```

*Figure 1: The three probability operations that recur across the book: sum and product rules produce marginal and conditional distributions, Bayes updates a prior with likelihood, and the change of variables transports a density through an invertible map.*

## 1. Probability spaces, random variables, and the three rules of probability

A probability space is a triple $(\Omega, \mathcal{T}, P)$, where $\Omega$ is the sample space of outcomes, $\mathcal{T}$ is a $\sigma$-algebra of measurable events, and $P$ is a probability measure assigning each event a number in $[0, 1]$ with $P(\Omega) = 1$ and countable additivity [1]. A random variable $X$ is a measurable function $X : \Omega \to \mathcal{T}$ that maps outcomes to values in a target space; the probability that $X$ falls in a set $A$ is $P(X \in A)$.

For a discrete random variable, the probability mass function (pmf) is $P(X = x)$, nonnegative, sums to one over the support, and every event is a countable sum of point probabilities. For a continuous random variable, the cumulative distribution function (cdf) is $F_X(x) = P(X \le x)$ and the probability density function (pdf) is its derivative where it exists; probabilities are integrals

$$
P(a \le X \le b) = \int_a^b f_X(x)\,\mathrm{d}x,
$$

where $f_X(x) \ge 0$ and $\int f_X(x)\,\mathrm{d}x = 1$. A pdf is a density, not a probability: it can exceed one, and the probability of an exact point is zero, which is why continuous models are manipulated through densities and integrals rather than point masses.

The sum rule, product rule, and Bayes' theorem follow from the same set-theoretic definition of conditional probability:

$$
p(x) = \int p(x, y)\,\mathrm{d}y, \qquad p(x, y) = p(y \mid x)\,p(x), \qquad p(y \mid x) = \frac{p(x \mid y)\,p(y)}{p(x)},
$$

where $p(x)$ is the marginal, $p(x, y)$ is the joint, $p(y \mid x)$ is the conditional, and the denominator $p(x) = \int p(x \mid y)p(y)\,\mathrm{d}y$ is the marginal likelihood or evidence. In Bayesian inference, $p(y)$ is the prior over parameters, $p(x \mid y)$ is the likelihood, $p(y \mid x)$ is the posterior, and $p(x)$ normalizes the posterior and serves as a model-selection score [1].

*Table 1: Discrete versus continuous random variables and the operations on them.*

| Property | Discrete | Continuous |
|---|---|---|
| Primitive object | pmf $P(X = x)$ | pdf $f_X(x)$ or cdf $F_X(x)$ |
| Event probability | Sum over points | Integral over region |
| Normalization | $\sum_x P(X = x) = 1$ | $\int f_X(x)\,\mathrm{d}x = 1$ |
| Point probability | Can be positive | Always zero |
| Sum rule | $\sum_y P(x, y)$ | $\int p(x, y)\,\mathrm{d}y$ |
| Transformations | Relabel events | Requires Jacobian correction |

**Bad:**

```text
Say "the probability that X equals 2.30 is 0.41" for a continuous variable
because the pdf peaks at 0.41.
```

**Good:**

```text
Say "the density at X = 2.30 is 0.41, so the probability of an interval
of width 0.01 around it is about 0.0041."
```

## 2. Expectations, covariances, and multivariate Gaussian conditioning

The expectation of a random variable is its probability-weighted average, and for a continuous variable $E[X] = \int x\,p(x)\,\mathrm{d}x$. For a function $g(X)$, $E[g(X)] = \int g(x)\,p(x)\,\mathrm{d}x$, and expectation is linear: $E[a X + b Y] = a E[X] + b E[Y]$ for constants $a, b$. Variance measures spread as $V[X] = E[(X - E[X])^2] = E[X^2] - E[X]^2$, with standard deviation $\sqrt{V[X]}$ in the same units as $X$.

For a vector $\mathbf{x} \in \mathbb{R}^D$, the covariance matrix is

$$
\operatorname{Cov}[\mathbf{x}] = E\left[(\mathbf{x} - E[\mathbf{x}])(\mathbf{x} - E[\mathbf{x}])^{\top}\right] \in \mathbb{R}^{D \times D},
$$

where diagonal entries are marginal variances and off-diagonal entries $\operatorname{Cov}[x_i, x_j]$ measure linear co-movement. The covariance is symmetric and positive semidefinite. Two random variables are independent if $p(x, y) = p(x)p(y)$; they are uncorrelated if $\operatorname{Cov}[x, y] = 0$. Independence implies zero correlation, but zero correlation does not imply independence in general, because covariance only detects linear dependence.

The multivariate Gaussian is the most important continuous distribution in this course:

$$
\mathcal{N}(\mathbf{x} \mid \boldsymbol{\mu}, \boldsymbol{\Sigma}) = \frac{1}{(2\pi)^{D/2}\sqrt{\det(\boldsymbol{\Sigma})}} \exp\left(-\frac{1}{2}(\mathbf{x} - \boldsymbol{\mu})^{\top}\boldsymbol{\Sigma}^{-1}(\mathbf{x} - \boldsymbol{\mu})\right),
$$

where $\boldsymbol{\mu} \in \mathbb{R}^D$ is the mean, $\boldsymbol{\Sigma} \in \mathbb{R}^{D \times D}$ is the positive definite covariance matrix, and $\det(\boldsymbol{\Sigma})$ is its determinant. Partition the vector into $\mathbf{x} = [\mathbf{x}_a, \mathbf{x}_b]^{\top}$ and the covariance compatibly as

$$
\boldsymbol{\Sigma} = \begin{bmatrix} \boldsymbol{\Sigma}_{aa} & \boldsymbol{\Sigma}_{ab} \\ \boldsymbol{\Sigma}_{ba} & \boldsymbol{\Sigma}_{bb} \end{bmatrix}.
$$

Then every marginal is Gaussian, and every conditional is Gaussian with a Schur-complement covariance [1]:

$$
p(\mathbf{x}_a) = \mathcal{N}(\mathbf{x}_a \mid \boldsymbol{\mu}_a, \boldsymbol{\Sigma}_{aa}),
$$

$$
p(\mathbf{x}_a \mid \mathbf{x}_b) = \mathcal{N}\left(\mathbf{x}_a \mid \boldsymbol{\mu}_a + \boldsymbol{\Sigma}_{ab}\boldsymbol{\Sigma}_{bb}^{-1}(\mathbf{x}_b - \boldsymbol{\mu}_b),\; \boldsymbol{\Sigma}_{aa} - \boldsymbol{\Sigma}_{ab}\boldsymbol{\Sigma}_{bb}^{-1}\boldsymbol{\Sigma}_{ba}\right).
$$

**Worked example (MML Example 6.6).** Consider the bivariate Gaussian with $\boldsymbol{\mu} = [0, 2]^{\top}$ and $\boldsymbol{\Sigma} = \begin{bmatrix} 0.3 & -1 \\ -1 & 5 \end{bmatrix}$. Conditioning on $x_2 = -1$ gives mean $0 + (-1)(1/5)(-1 - 2) = 0.6$ and variance $0.3 - (-1)(1/5)(-1) = 0.1$, so $p(x_1 \mid x_2 = -1) = \mathcal{N}(0.6, 0.1)$, while the marginal is $p(x_1) = \mathcal{N}(0, 0.3)$ [1]. Conditioning shrinks the variance because observing $x_2$ eliminates the uncertainty shared through the negative covariance.

A product of Gaussian densities is again Gaussian up to a scaling constant:

$$
\mathcal{N}(\mathbf{x} \mid \mathbf{a}, \mathbf{A})\,\mathcal{N}(\mathbf{x} \mid \mathbf{b}, \mathbf{B}) = c\,\mathcal{N}(\mathbf{x} \mid \mathbf{c}, \mathbf{C}),
$$

where $\mathbf{C} = (\mathbf{A}^{-1} + \mathbf{B}^{-1})^{-1}$, $\mathbf{c} = \mathbf{C}(\mathbf{A}^{-1}\mathbf{a} + \mathbf{B}^{-1}\mathbf{b})$, and $c = \mathcal{N}(\mathbf{a} \mid \mathbf{b}, \mathbf{A} + \mathbf{B})$ [1]. This identity is the algebraic engine behind conjugate Gaussian posteriors in linear regression and Kalman filtering.

```python
import numpy as np

def gaussian_conditional(mu, Sigma, a_idx, b_idx, x_b):
    """Exact conditional p(x_a | x_b) for a joint Gaussian."""
    mu_a, mu_b = mu[a_idx], mu[b_idx]
    S_aa = Sigma[np.ix_(a_idx, a_idx)]
    S_ab = Sigma[np.ix_(a_idx, b_idx)]
    S_bb = Sigma[np.ix_(b_idx, b_idx)]
    S_ba = Sigma[np.ix_(b_idx, a_idx)]
    gain = S_ab @ np.linalg.inv(S_bb)
    cond_mu = mu_a + gain @ (x_b - mu_b)
    cond_cov = S_aa - gain @ S_ba
    return cond_mu, cond_cov

mu = np.array([0.0, 2.0])
Sigma = np.array([[0.3, -1.0], [-1.0, 5.0]])
mu_cond, cov_cond = gaussian_conditional(mu, Sigma, [0], [1], np.array([-1.0]))
print("conditional:", np.round(mu_cond, 3), np.round(cov_cond, 3))
# conditional: mu=[0.6], covariance=0.1
print("marginal   :", mu[0], Sigma[0, 0])          # marginal   : 0.0 0.3

# Verify the conditional covariance by Monte Carlo conditioning on a narrow window.
rng = np.random.default_rng(0)
samples = rng.multivariate_normal(mu, Sigma, size=2_000_000)
mask = np.abs(samples[:, 1] + 1.0) < 0.05
print("empirical  :", samples[mask, 0].mean().round(3), samples[mask, 0].var().round(3))
# empirical  : ~0.6 ~0.1
```

> [!question]- Think first: If $x_1$ and $x_2$ are jointly Gaussian with covariance $\begin{bmatrix} 4 & 0 \\ 0 & 9 \end{bmatrix}$, what is $p(x_1 \mid x_2)$ and why?
> **Solution:** The cross-covariance is zero, so the conditional mean is $\mu_1 + 0 \cdot 9^{-1}(x_2 - \mu_2) = \mu_1$ and conditional variance is $4 - 0 = 4$, identical to the marginal. For jointly Gaussian variables, zero covariance implies independence, so observing $x_2$ gives no information about $x_1$.

## 3. Conjugacy, sufficient statistics, and the exponential family

A prior $p(\boldsymbol{\theta})$ is conjugate for a likelihood $p(\mathbf{x} \mid \boldsymbol{\theta})$ when the posterior $p(\boldsymbol{\theta} \mid \mathbf{x})$ belongs to the same distribution family as the prior [1]. Conjugacy is valuable because Bayesian updating reduces to arithmetic on parameters rather than numerical integration, and it exposes exactly how data accumulate evidence.

For a Bernoulli likelihood $p(x \mid \theta) = \theta^x (1 - \theta)^{1-x}$ with $x \in \{0, 1\}$ and a Beta prior $p(\theta \mid \alpha, \beta) \propto \theta^{\alpha - 1}(1 - \theta)^{\beta - 1}$, multiplying prior and likelihood gives

$$
p(\theta \mid x, \alpha, \beta) \propto \theta^{\alpha + x - 1}(1 - \theta)^{\beta + (1 - x) - 1} = \operatorname{Beta}(\alpha + x, \beta + 1 - x),
$$

so each observation increments either $\alpha$ (a success) or $\beta$ (a failure). The same pattern holds for Binomial data with $h$ successes in $N$ trials: the posterior is $\operatorname{Beta}(\alpha + h, \beta + N - h)$ [1].

A statistic $\boldsymbol{\phi}(\mathbf{x})$ is sufficient for $\boldsymbol{\theta}$ if the likelihood factors as $p(\mathbf{x} \mid \boldsymbol{\theta}) = h(\mathbf{x})\,g_{\boldsymbol{\theta}}(\boldsymbol{\phi}(\mathbf{x}))$, meaning no information about $\boldsymbol{\theta}$ is lost when compressing the data to $\boldsymbol{\phi}$ (the Fisher–Neyman factorization theorem) [1]. Every distribution in the exponential family has the form

$$
p(\mathbf{x} \mid \boldsymbol{\theta}) = h(\mathbf{x}) \exp\left(\boldsymbol{\theta}^{\top}\boldsymbol{\phi}(\mathbf{x}) - A(\boldsymbol{\theta})\right),
$$

where $\boldsymbol{\theta} \in \mathbb{R}^D$ are natural parameters, $\boldsymbol{\phi}(\mathbf{x})$ are sufficient statistics, $h(\mathbf{x})$ is the base measure, and $A(\boldsymbol{\theta})$ is the log-partition function that normalizes the density. For the univariate Gaussian with $\boldsymbol{\phi}(x) = [x, x^2]^{\top}$, the natural parameters are $\boldsymbol{\theta} = [\mu/\sigma^2, -1/(2\sigma^2)]^{\top}$, confirming that the Gaussian is an exponential-family member [1]. Exponential families are important for three reasons: they have finite-dimensional sufficient statistics, every member has a conjugate prior, and the gradient of $A(\boldsymbol{\theta})$ equals the expected sufficient statistic, which makes maximum likelihood well behaved.

*Table 2: Common likelihood–prior conjugate pairs [1].*

| Likelihood | Conjugate prior | Posterior parameters updated by |
|---|---|---|
| Bernoulli / Binomial | Beta$(\alpha, \beta)$ | Successes add to $\alpha$, failures add to $\beta$ |
| Multinomial | Dirichlet$(\boldsymbol{\alpha})$ | Category counts add to the concentration vector |
| Univariate Gaussian (known variance, unknown mean) | Gaussian | Precision-weighted average of prior and sample mean |
| Univariate Gaussian (unknown mean and variance) | Gaussian–inverse-Gamma | Precision and variance statistics from sample mean and sum of squares |
| Multivariate Gaussian | Gaussian–inverse-Wishart | Precision matrix and sample covariance suffice |

**Worked example.** Start with $\operatorname{Beta}(2, 2)$ and observe 7 successes and 3 failures. The posterior is $\operatorname{Beta}(9, 5)$, whose mean moves from $2/4 = 0.5$ to $9/14 \approx 0.643$. As data grow, the sufficient counts dominate the prior and the posterior concentrates around the empirical frequency.

> [!warning] Technical rigor note
> Conjugacy is a modeling convenience, not a statement about truth. A conjugate prior can be overly restrictive, and choosing one solely so that integrals remain closed-form can hide misspecification. Exponential-family models are also linear in their natural parameters, which makes them interpretable but limits expressiveness compared with deep generative models; mixtures of Gaussians (Chapter 11) or neural density estimators escape the exponential family by composing simple members. Finally, "zero correlation implies independence" holds for jointly Gaussian variables but fails in general: a uniform on a circle has zero correlation between coordinates and is far from independent.

## 4. Change of variables and the Jacobian determinant

Suppose a continuous random vector $\mathbf{x} \in \mathbb{R}^D$ has density $p_X(\mathbf{x})$ and $\mathbf{y} = U(\mathbf{x})$ is a differentiable, invertible map with inverse $\mathbf{x} = U^{-1}(\mathbf{y})$. For the univariate case, differentiating the cdf gives

$$
p_Y(y) = p_X\left(U^{-1}(y)\right)\left|\frac{\mathrm{d}}{\mathrm{d}y}U^{-1}(y)\right|,
$$

where the absolute value handles both increasing and decreasing maps [1]. In multiple dimensions the derivative factor generalizes to the absolute determinant of the Jacobian of the inverse map:

$$
p_Y(\mathbf{y}) = p_X\left(U^{-1}(\mathbf{y})\right) \left|\det \frac{\partial U^{-1}(\mathbf{y})}{\partial \mathbf{y}}\right| = p_X(\mathbf{x}) \left|\det \frac{\partial U(\mathbf{x})}{\partial \mathbf{x}}\right|^{-1},
$$

where $\frac{\partial U}{\partial \mathbf{x}}$ is the $D \times D$ Jacobian matrix from Chapter 5 and $\left|\det(\cdot)\right|$ is the absolute determinant. The determinant is the local volume-scaling factor: when the map stretches a neighborhood, the density shrinks to keep total probability constant.

**Worked example (MML Example 6.16).** Let $X$ have density $f_X(x) = 3x^2$ on $[0, 1]$ and let $Y = X^2$. The inverse is $U^{-1}(y) = \sqrt{y}$ with derivative $1/(2\sqrt{y})$, so

$$
f_Y(y) = 3(\sqrt{y})^2 \cdot \frac{1}{2\sqrt{y}} = \frac{3}{2}\sqrt{y}, \qquad 0 \le y \le 1.
$$

The density is taller near $y = 1$ because squaring compresses larger values of $X$ into a narrower interval of $Y$. Equivalently, the cdf technique yields $F_Y(y) = P(X^2 \le y) = P(X \le \sqrt{y}) = (\sqrt{y})^3 = y^{3/2}$, and differentiating recovers the same density [1].

The probability integral transform is the special case $Y = F_X(X)$, which is uniform on $[0, 1]$ for any continuous $X$ with strictly monotonic cdf [1]. Its inverse is the basis of inverse-transform sampling: draw $u \sim \operatorname{Uniform}(0, 1)$ and return $F_X^{-1}(u)$. For multivariate Gaussians, sampling uses a related triangular factorization, $\mathbf{x} = \boldsymbol{\mu} + \mathbf{A}\mathbf{z}$ with $\mathbf{A}\mathbf{A}^{\top} = \boldsymbol{\Sigma}$ (for example a Cholesky factor) and $\mathbf{z} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$.

This formula is the defining equation of a normalizing flow [3][4]. If a generative model defines $\mathbf{x} = f_{\boldsymbol{\theta}}(\mathbf{z})$ for a simple base density $p_Z(\mathbf{z})$ such as a standard Gaussian, then the model's exact log-likelihood is

$$
\log p_X(\mathbf{x}) = \log p_Z(\mathbf{z}) + \log \left|\det \frac{\partial f_{\boldsymbol{\theta}}}{\partial \mathbf{z}}\right|^{-1} = \log p_Z(\mathbf{z}) - \log \left|\det \mathbf{J}_{f_{\boldsymbol{\theta}}}(\mathbf{z})\right|,
$$

where the inverse map $\mathbf{z} = f_{\boldsymbol{\theta}}^{-1}(\mathbf{x})$ must exist and be tractable. Affine coupling layers in Real NVP [3] and invertible $1 \times 1$ convolutions in Glow [4] are designed so the Jacobian is triangular or cheap to factor, making the determinant efficient to compute. In variational autoencoders [2], the same Jacobian logic appears in the reparameterization trick and in the change of variables between the posterior and the standard Normal prior; in diffusion models [5][6], the forward noising process and reverse denoising process are repeatedly applied density transformations with tractable conditional Gaussians.

```mermaid
flowchart LR
  Z["z ~ N(0, I), simple density"] --> F1["Invertible layer f1"]
  F1 --> F2["Invertible layer f2"]
  F2 --> X["x ~ p_X, complex density"]
  X -. "log p_X(x) = log p_Z(z) - log |det J_f(z)|" .-> Z
  D1["Coupling blocks: exact inverse and triangular J"] -.-> F1
  D2["Log-det accumulated layer by layer"] -.-> F2
```

*Figure 2: Normalizing flow as a composition of invertible maps; the log-likelihood is obtained from the base density plus a log-Jacobian-determinant correction.*

```python
import numpy as np

# Affine change of variables in 2D and a simple invertible coupling flow layer
# Map z -> x = A z + b; check p_X(x) |det A| = p_Z(z).

rng = np.random.default_rng(42)
A = np.array([[1.5, 0.3], [0.0, 0.8]])
b = np.array([0.2, -0.4])

def log_normal(x):
    return -0.5 * (np.sum(x ** 2, axis=-1) + x.shape[-1] * np.log(2 * np.pi))

z = rng.normal(size=(100_000, 2))
x = z @ A.T + b
log_det_A = np.linalg.slogdet(A)[1]
log_pX = log_normal(np.linalg.solve(A, (x - b).T).T) - log_det_A
# Uniform check: average of p_X should be 1 for a density; compare to direct formula
log_pX_direct = log_normal(z) - log_det_A
assert np.allclose(log_pX, log_pX_direct)

# Real-NVP style coupling layer on 2D: x1 = z1, x2 = exp(s(z1)) z2 + t(z1)
s = lambda u: 0.3 * np.tanh(u)
t = lambda u: 0.1 * np.sin(u)
z1, z2 = z[:, 0], z[:, 1]
x1 = z1
x2 = np.exp(s(z1)) * z2 + t(z1)
log_det_coupling = s(z1)  # triangular Jacobian diag(1, exp(s(z1)))
log_p_flow = log_normal(np.stack([x1, x2], axis=1)) - log_det_coupling
print("log det coupling (first 3):", np.round(log_det_coupling[:3], 3))
print("mean log p_flow:", round(log_p_flow.mean(), 3))
# mean log p_flow: finite, and the layer is exactly invertible:
z2_back = np.exp(-s(x1)) * (x2 - t(x1))
assert np.allclose(z2_back, z2)
print("inverse recovered: OK")
```

> [!question]- Think first: A flow maps a 2D standard Gaussian through a linear map with matrix $A = \begin{bmatrix} 2 & 0 \\ 0 & 1/2 \end{bmatrix}$. By what factor does the density at a point change relative to the base density, and why is the determinant absolute?
> **Solution:** $\det A = 1$, so the density change factor is $|\det A|^{-1} = 1$; the map stretches one axis by 2 and shrinks the other by $1/2$, preserving area. If $A = \operatorname{diag}(2, 2)$, the determinant is 4 and the transformed density is one quarter of the base density at the corresponding preimage because the map expands area fourfold. The absolute value is required because orientations flip when $\det A < 0$, but probability densities must remain nonnegative.

The invertible case is now established; consider what happens when the map is not invertible.

> [!question]- Think first: Why can you not apply the simple change-of-variables formula to a map that collapses a 2D region onto a 1D line, such as infinite-width PPCA with zero noise?
> **Solution:** A collapsing map has a rank-deficient Jacobian, so its determinant is zero and the formula produces infinite density or division by zero; the transformed variable is not absolutely continuous with respect to 2D Lebesgue measure. Such a model needs either a noise term with positive variance, as in PPCA, or a lower-dimensional reference measure and a carefully defined disintegration.

## Key takeaways

- Probability spaces formalize outcomes and events; random variables turn them into pmfs for discrete data and pdfs/cdfs for continuous data.
- The sum rule marginalizes, the product rule factors joints into conditionals, and Bayes' theorem turns prior plus likelihood into posterior and evidence.
- Expectation is linear, variance measures spread, covariance measures linear co-movement, and independence is strictly stronger than zero correlation.
- Marginal and conditional distributions of a joint Gaussian are Gaussian; the marginal keeps the covariance block and the conditional uses a Schur-complement covariance.
- Conjugate priors make Bayesian updating algebraic, and exponential families unify distributions with finite-dimensional sufficient statistics and guaranteed conjugate priors.
- Density transformations require the absolute Jacobian determinant; this is the mathematical core of normalizing flows, reparameterized variational inference, and diffusion/score models.
- Affine Gaussian sampling uses a factor $\mathbf{A}$ with $\mathbf{A}\mathbf{A}^{\top} = \boldsymbol{\Sigma}$; the probability integral transform converts uniform samples into arbitrary continuous distributions via the inverse cdf.

## Chapter exam

Pass bar: solve at least 6 of 7 questions with notes and AI closed, and record your score in [[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]].

### Question 1

A disease has prevalence $P(D) = 0.01$. A test has sensitivity $P(+ \mid D) = 0.95$ and specificity $P(- \mid \neg D) = 0.90$. Compute $P(D \mid +)$ using Bayes' theorem and interpret the result.

> [!success]- Show solution
> **Answer:** $P(+ \mid \neg D) = 0.10$, so $P(+) = 0.95 \cdot 0.01 + 0.10 \cdot 0.99 = 0.0095 + 0.099 = 0.1085$. Then $P(D \mid +) = 0.0095 / 0.1085 \approx 0.0876$, only about 8.8%.
>
> **Why:** Although the test is accurate, the disease is rare, so most positive results come from false positives among the large healthy population; the evidence $P(+)$ in the denominator reflects both routes to a positive result.

### Question 2

Prove or disprove: if $\operatorname{Cov}[X, Y] = 0$, then $X$ and $Y$ are independent. Give a counterexample if false.

> [!success]- Show solution
> **Answer:** False in general. Let $X \sim \operatorname{Uniform}(-1, 1)$ and $Y = X^2$. Then $E[XY] = E[X^3] = 0$ and $E[X] = 0$, so $\operatorname{Cov}[X, Y] = 0$, but $Y$ is a deterministic function of $X$, so they are strongly dependent. The statement becomes true when $(X, Y)$ are jointly Gaussian.
>
> **Why:** Covariance measures only linear association; a symmetric nonlinear relationship can have zero linear covariance while retaining full dependence.

### Question 3

For a joint Gaussian with mean $[1, -1]^{\top}$ and covariance $\begin{bmatrix} 4 & 2 \\ 2 & 9 \end{bmatrix}$, find the conditional distribution $p(x_1 \mid x_2 = 5)$.

> [!success]- Show solution
> **Answer:** The conditional variance is $4 - 2 \cdot (1/9) \cdot 2 = 4 - 4/9 = 32/9 \approx 3.556$. The conditional mean is $1 + (2/9)(5 - (-1)) = 1 + 12/9 = 7/3 \approx 2.333$. So $p(x_1 \mid x_2 = 5) = \mathcal{N}(7/3, 32/9)$.
>
> **Why:** Apply the Gaussian conditioning formulas with $\Sigma_{aa}=4$, $\Sigma_{ab}=\Sigma_{ba}=2$, $\Sigma_{bb}=9$; noting $x_2 = 5$ is above its mean $2$ standard deviations shifts the conditional mean upward.

### Question 4

Derive the posterior for $\theta$ given $n$ Bernoulli observations with $k$ successes and a $\operatorname{Beta}(2, 3)$ prior. What is the posterior mean after $k = 8$ successes out of $n = 10$?

> [!success]- Show solution
> **Answer:** The likelihood is proportional to $\theta^k (1-\theta)^{n-k}$; multiplying by $\theta^{2-1}(1-\theta)^{3-1}$ yields $\operatorname{Beta}(2 + k, 3 + n - k)$. With $k=8, n=10$, the posterior is $\operatorname{Beta}(10, 5)$ with mean $10/15 = 2/3$.
>
> **Why:** Conjugacy makes the exponents add: successes update the first Beta parameter and failures update the second; the posterior mean is the ratio of pseudo-count parameters.

### Question 5

Let $X \sim \mathcal{N}(0, 1)$ and $Y = e^X$ (a log-normal variable). Derive the pdf of $Y$ using the change-of-variables formula and identify where a modeler might make a mistake.

> [!success]- Show solution
> **Answer:** The inverse is $x = \ln y$ with derivative $\mathrm{d}x/\mathrm{d}y = 1/y$ for $y > 0$. Therefore $f_Y(y) = \frac{1}{\sqrt{2\pi}} \exp\left(-\frac{(\ln y)^2}{2}\right)\frac{1}{y}$ for $y > 0$ and zero otherwise. A common mistake is forgetting the $1/y$ Jacobian factor and using the standard Gaussian density directly in $y$, which does not integrate to one and misstates the tails.
>
> **Why:** The exponential map stretches large values enormously, so probability mass per unit $y$ shrinks by the local derivative $1/y$; the absolute Jacobian accounts for that volume change.

### Question 6

In a Real-NVP coupling layer on two variables, $x_1 = z_1$ and $x_2 = \exp(s(z_1)) z_2 + t(z_1)$, where $s$ and $t$ are arbitrary neural networks. Show that the Jacobian determinant is $\exp(s(z_1))$ and explain why this design is attractive.

> [!success]- Show solution
> **Answer:** Differentiating gives $\partial x_1/\partial z_1 = 1$, $\partial x_1/\partial z_2 = 0$, $\partial x_2/\partial z_1 = \exp(s)s'(z_1) z_2 + t'(z_1)$, and $\partial x_2/\partial z_2 = \exp(s)$. The Jacobian is lower triangular, so its determinant is the product of the diagonal, $\exp(s(z_1))$, and the log-determinant is simply $s(z_1)$. The inverse is $z_1 = x_1$ and $z_2 = \exp(-s(x_1))(x_2 - t(x_1))$, also cheap.
>
> **Why:** Triangular coupling avoids computing the inverse of the functions $s$ and $t$ and avoids a matrix determinant, while still allowing complex nonlinear transformations through composed layers.

### Question 7

A Gaussian mixture model has density $p(x) = \sum_{k=1}^K \pi_k \mathcal{N}(x \mid \mu_k, \sigma_k^2)$. Is $p(x)$ a member of the exponential family in $x$ with fixed parameters? What does your answer imply about sufficient statistics for the mixture parameters?

> [!success]- Show solution
> **Answer:** A finite mixture of Gaussians is generally not an exponential family in $x$ with a fixed-dimensional natural parameter vector indexed by the mixture parameters, because the sum of exponentials cannot be written as $\exp(\theta^{\top}\phi(x) - A(\theta))$ with $\phi$ independent of the parameters (each component's mean/variance would need its own quadratic term inside the logarithm of a sum). Consequently, there is no fixed low-dimensional sufficient statistic for the mixture parameters; exact EM updates still compute weighted sufficient statistics, but the weights (responsibilities) depend on all parameters, which is why no closed-form maximum likelihood exists.
>
> **Why:** Mixtures increase flexibility by averaging exponential-family members, at the cost of losing the exponential-family closure and closed-form inference; this motivates iterative EM or gradient-based training.

## References

[1] **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020).** *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. https://mml-book.com — Primary textbook, Chapter 6 (*Probability and Distributions*), covering probability spaces, discrete and continuous distributions, Bayes' theorem, summary statistics, Gaussian conditioning, conjugacy, sufficient statistics, exponential families, and change of variables.
[2] **Diederik P. Kingma, Max Welling (2013).** *Auto-Encoding Variational Bayes.* arXiv:1312.6114. https://arxiv.org/abs/1312.6114 — Introduces variational autoencoders and the reparameterization trick, relying on Gaussian latent variables, KL divergence, and change-of-variable reasoning.
[3] **Laurent Dinh, Jascha Sohl-Dickstein, Samy Bengio (2016).** *Density estimation using Real NVP.* arXiv:1605.08803. https://arxiv.org/abs/1605.08803 — Introduces affine coupling layers with triangular Jacobians to build tractable invertible normalizing flows.
[4] **Diederik P. Kingma, Prafulla Dhariwal (2018).** *Glow: Generative Flow with Invertible 1x1 Convolutions.* arXiv:1807.03039. https://arxiv.org/abs/1807.03039 — Scales normalizing flows with invertible $1 \times 1$ convolutions whose log-determinants are tractable.
[5] **Jonathan Ho, Ajay Jain, Pieter Abbeel (2020).** *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. https://arxiv.org/abs/2006.11239 — Formulates diffusion as a chain of Gaussian density transformations learned via a variational lower bound.
[6] **Yang Song, Jascha Sohl-Dickstein, Diederik P. Kingma, Abhishek Kumar, Stefano Ermon, Ben Poole (2020).** *Score-Based Generative Modeling through Stochastic Differential Equations.* arXiv:2011.13456. https://arxiv.org/abs/2011.13456 — Unifies score matching and diffusion under continuous-time SDEs that transport probability densities.

**Next chapter:** Continue to [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity|03 — Continuous optimization, Lagrange multipliers, and convexity]], where gradients from Chapter 5 and expectations from this chapter become algorithms that minimize loss and maximize likelihood.
