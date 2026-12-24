---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Ch. 8 — When Models Meet Data; Ch. 9 — Linear Regression"
  - "Mikhail Belkin, Daniel Hsu, Siyuan Ma et al. (2018), Reconciling modern machine learning practice and the bias-variance trade-off"
  - "Preetum Nakkiran, Gal Kaplun, Yamini Bansal et al. (2019), Deep Double Descent"
  - "Ilya Loshchilov, Frank Hutter (2017), Decoupled Weight Decay Regularization"
related:
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity|03 — Continuous optimization, Lagrange multipliers, and convexity]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines|02 — PCA, GMMs, EM, and support vector machines]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, Bayesian inference, and information theory]]"
tags:
  - ai
  - math
  - machine-learning
  - linear-regression
  - maximum-likelihood
  - map
  - bayesian-inference
  - bias-variance
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Models, data, and linear regression

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 3 — Central ML problems]] · Prev: [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity|03 — Continuous optimization, Lagrange multipliers, and convexity]] · Next: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines|02 — PCA, GMMs, EM, and support vector machines]]

> [!abstract] Abstract
> Machine learning turns data into predictions through four interacting pillars: data, a model hypothesis class, a learning algorithm that selects parameters, and an evaluation protocol that estimates generalization. This chapter formalizes empirical risk minimization and its regularized variants, then shows that maximum likelihood with Gaussian noise recovers least squares, while a Gaussian prior turns the same objective into ridge regularization and maximum a posteriori estimation [1]. Bayesian linear regression closes the loop by maintaining a full posterior over parameters, yielding closed-form posterior predictions with calibrated uncertainty and a tractable marginal likelihood for model selection [1]. Finally, the bias–variance decomposition explains the underfitting–overfitting trade-off, while modern double-descent observations show its limits in overparameterized regimes [2][3].

**In one sentence:** Learning is choosing a hypothesis from a model class by minimizing a data-fit objective plus a complexity penalty, and linear regression is the Rosetta stone showing how squared error, Gaussian likelihood, ridge regularization, and Bayesian posteriors are the same idea seen through four lenses.

**If you remember only one thing:** MLE estimates one parameter vector by maximizing likelihood, MAP adds a prior as a penalty, and Bayesian inference keeps the whole posterior so predictions report both signal and parameter uncertainty.

> [!info] New to machine learning models?
> Think of fitting a trend line to points on a scatter plot. Data are the points, the model is the family of lines and curves you are willing to draw, learning is choosing the curve that makes the points look most likely under your noise assumption, and evaluation is checking how well the curve predicts points hidden from you. A prior is a nudge that says "prefer gentler, smaller-wiggle curves unless the data insist otherwise", like a rubber band tying the curve's bendiness to zero. Bayesian regression keeps every plausible curve alive with a readiness probability, so its predictions come with a cone of uncertainty that widens away from the observed points.

```mermaid
flowchart TD
  D["Data: X in R^{N x D}, y in R^N"] --> M["Model: hypothesis class H"]
  M --> L["Learning: minimize empirical risk + regularizer"]
  L --> P["Parameters theta_MLE or theta_MAP or posterior p(theta | X, y)"]
  P --> E["Evaluation: held-out loss, cross-validation, marginal likelihood"]
  E -->|"Choose model / hyperparameters"| M
  D -. "Probabilistic view: likelihood p(y | X, theta)" .-> L
  P -. "Bayesian view: posterior predictive p(y* | x*, X, y)" .-> E
```

*Figure 1: The four pillars of machine learning as a closed loop, with the probabilistic interpretation that turns squared-loss fitting into likelihood and posterior inference.*

## 1. Data, models, learning, and evaluation

Data in supervised learning are pairs $\{(\mathbf{x}_n, y_n)\}_{n=1}^{N}$, typically stacked into a design matrix $\mathbf{X} \in \mathbb{R}^{N \times D}$ whose rows are examples and a target vector $\mathbf{y} \in \mathbb{R}^{N}$ [1]. A model can be viewed either as a function $f : \mathbb{R}^D \to \mathbb{R}$ (or to class probabilities) from a hypothesis class $\mathcal{H}$, or as a probability distribution $p(y \mid \mathbf{x}, \boldsymbol{\theta})$ whose parameters $\boldsymbol{\theta}$ index the family. Both views are equivalent for many models: a deterministic linear predictor $\mathbf{w}^{\top}\mathbf{x}$ becomes a probabilistic model when augmented with Gaussian noise $y = \mathbf{w}^{\top}\mathbf{x} + \varepsilon$, $\varepsilon \sim \mathcal{N}(0, \sigma^2)$.

A loss function $\ell(y, f(\mathbf{x}))$ quantifies the cost of predicting $f(\mathbf{x})$ when the truth is $y$. The standard examples are squared loss $\ell(y, f(\mathbf{x})) = (y - f(\mathbf{x}))^2$ for regression, the absolute loss $|y - f(\mathbf{x})|$ which is more robust to outliers, the zero-one loss for classification, and the negative log-likelihood $-\log p(y \mid \mathbf{x}, \boldsymbol{\theta})$ which is the natural loss when the model is probabilistic [1]. Learning chooses parameters by minimizing the empirical risk

$$
R_{\text{emp}}(\boldsymbol{\theta}) = \frac{1}{N}\sum_{n=1}^{N} \ell\left(y_n, f(\mathbf{x}_n; \boldsymbol{\theta})\right),
$$

where $\boldsymbol{\theta} \in \Theta$ ranges over the chosen hypothesis class. The gap between training risk and expected risk on new data is the generalization gap, and a model that drives empirical risk to zero by memorizing noise is overfitting.

Regularization controls model complexity by adding a penalty $\lambda \Omega(\boldsymbol{\theta})$ to the empirical risk:

$$
\boldsymbol{\theta}^* = \arg\min_{\boldsymbol{\theta}} \frac{1}{N}\sum_{n=1}^{N} \ell\left(y_n, f(\mathbf{x}_n; \boldsymbol{\theta})\right) + \lambda \Omega(\boldsymbol{\theta}),
$$

where $\lambda \ge 0$ trades data fit against complexity, and $\Omega(\boldsymbol{\theta}) = \lVert \boldsymbol{\theta} \rVert_2^2$ gives ridge regression while $\Omega(\boldsymbol{\theta}) = \lVert \boldsymbol{\theta} \rVert_1$ gives the sparse LASSO [1]. Cross-validation estimates generalization by rotating which fold is held out, training on the remaining folds, and averaging validation error; nested cross-validation separates hyperparameter selection from performance estimation, and Bayesian model selection replaces the held-out loop with marginal likelihoods [1].

*Table 1: Losses, their probabilistic interpretations, and the parameter penalties they induce [1].*

| Empirical loss | Equivalent probabilistic assumption | MAP penalty if prior is conjugate |
|---|---|---|
| Squared error $(y - f)^2$ | Gaussian noise with constant variance | Gaussian prior $\mathcal{N}(\mathbf{0}, b^2 \mathbf{I})$ yields $\ell_2$ ridge penalty |
| Absolute error $|y - f|$ | Laplace noise | Laplace prior yields $\ell_1$ sparsity penalty |
| Negative log-likelihood (general) | Chosen likelihood $p(y \mid \mathbf{x}, \boldsymbol{\theta})$ | Any prior $p(\boldsymbol{\theta})$ adds $-\log p(\boldsymbol{\theta})$ |
| Cross-entropy / logistic | Bernoulli or categorical likelihood | Weight prior yields weight decay |

**Bad:**

```text
Fit a degree-15 polynomial to 10 noisy points by minimizing training MSE,
observe zero training error, and report it as the best model.
```

**Good:**

```text
Minimize regularized empirical risk, select the polynomial degree with
cross-validation or marginal likelihood, and report held-out error.
```

## 2. Maximum likelihood and maximum a posteriori estimation

For i.i.d. data $\mathbf{X} = \{\mathbf{x}_1, \dots, \mathbf{x}_N\}$ and targets $\mathbf{y}$, the likelihood is $p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta}) = \prod_{n=1}^{N} p(y_n \mid \mathbf{x}_n, \boldsymbol{\theta})$ [1]. Because products of many probabilities underflow, one maximizes the log-likelihood

$$
\boldsymbol{\theta}_{\text{ML}} \in \arg\max_{\boldsymbol{\theta}} \sum_{n=1}^{N} \log p(y_n \mid \mathbf{x}_n, \boldsymbol{\theta}),
$$

where $\log$ is monotonic so the maximizer is unchanged. In linear regression with basis functions $\boldsymbol{\phi}(\mathbf{x}_n) \in \mathbb{R}^K$, stacked into the design matrix $\boldsymbol{\Phi} \in \mathbb{R}^{N \times K}$, and Gaussian noise $y_n = \boldsymbol{\phi}(\mathbf{x}_n)^{\top}\boldsymbol{\theta} + \varepsilon_n$ with $\varepsilon_n \sim \mathcal{N}(0, \sigma^2)$, the negative log-likelihood is

$$
-\log p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta}) = \frac{1}{2\sigma^2}\lVert \mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta} \rVert^2 + \frac{N}{2}\log(2\pi\sigma^2).
$$

Setting the gradient with respect to $\boldsymbol{\theta}$ to zero gives the normal equations $\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}\,\boldsymbol{\theta}_{\text{ML}} = \boldsymbol{\Phi}^{\top}\mathbf{y}$, and when $\boldsymbol{\Phi}$ has full column rank,

$$
\boldsymbol{\theta}_{\text{ML}} = \left(\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}\right)^{-1}\boldsymbol{\Phi}^{\top}\mathbf{y},
$$

which is the least-squares solution and requires $\operatorname{rank}(\boldsymbol{\Phi}) = K$ [1]. Maximizing with respect to the noise variance yields $\sigma^2_{\text{ML}} = \frac{1}{N}\sum_n (y_n - \boldsymbol{\phi}(\mathbf{x}_n)^{\top}\boldsymbol{\theta}_{\text{ML}})^2$; note the denominator is $N$, not $N - K$, so the MLE variance is biased downward in small samples [1].

Maximum likelihood overfits flexible models because it has no preference among parameter vectors that explain the data equally well; high-degree polynomials develop huge oscillating coefficients. Maximum a posteriori (MAP) estimation adds a prior $p(\boldsymbol{\theta})$ and maximizes the posterior

$$
\boldsymbol{\theta}_{\text{MAP}} \in \arg\min_{\boldsymbol{\theta}} \left\{ -\log p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta}) - \log p(\boldsymbol{\theta}) \right\},
$$

which is not the same as maximizing the likelihood: it is a compromise between the data and the prior [1]. With a zero-mean Gaussian prior $p(\boldsymbol{\theta}) = \mathcal{N}(\mathbf{0}, b^2\mathbf{I})$, the negative log-posterior becomes

$$
-\log p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y}) = \frac{1}{2\sigma^2}\lVert \mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta}\rVert^2 + \frac{1}{2b^2}\boldsymbol{\theta}^{\top}\boldsymbol{\theta} + \text{const},
$$

whose minimizer is

$$
\boldsymbol{\theta}_{\text{MAP}} = \left(\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} + \frac{\sigma^2}{b^2}\mathbf{I}\right)^{-1}\boldsymbol{\Phi}^{\top}\mathbf{y}.
$$

Comparing with MLE shows that MAP is exactly ridge regression with $\lambda = \sigma^2 / b^2$: the prior shrinks coefficients toward zero and guarantees the matrix inverse exists because the added term is strictly positive definite [1]. Higher-degree polynomial fits still oscillate at the edges even with a weak prior, so MAP mitigates but does not eliminate overfitting [1].

*Table 2: Comparing the three Gaussian linear-regression estimators.*

| Estimator | What is maximized | Closed-form solution | Uncertainty output |
|---|---|---|---|
| MLE | Likelihood $p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta})$ | $(\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi})^{-1}\boldsymbol{\Phi}^{\top}\mathbf{y}$ | None; point estimate only |
| MAP | Posterior $p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y})$ | $(\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} + \frac{\sigma^2}{b^2}\mathbf{I})^{-1}\boldsymbol{\Phi}^{\top}\mathbf{y}$ | None; equals posterior mean in conjugate case |
| Bayesian | Full posterior | $\mathbf{S}_N = (\mathbf{S}_0^{-1} + \sigma^{-2}\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi})^{-1}$, $\mathbf{m}_N = \mathbf{S}_N(\mathbf{S}_0^{-1}\mathbf{m}_0 + \sigma^{-2}\boldsymbol{\Phi}^{\top}\mathbf{y})$ | Posterior covariance and predictive variance |

> [!question]- Think first: You fit linear regression with Gaussian noise. What happens to $\boldsymbol{\theta}_{\text{MAP}}$ as the prior variance $b^2 \to \infty$ and as $b^2 \to 0$?
> **Solution:** As $b^2 \to \infty$ the prior $\mathcal{N}(\mathbf{0}, b^2\mathbf{I})$ becomes nearly flat, the penalty $\sigma^2/b^2 \to 0$, and $\boldsymbol{\theta}_{\text{MAP}} \to \boldsymbol{\theta}_{\text{ML}}$. As $b^2 \to 0$ the penalty $\sigma^2/b^2 \to \infty$ forces $\boldsymbol{\theta}_{\text{MAP}} \to \mathbf{0}$; the prior dominates and the data are ignored.

## 3. Bayesian linear regression

MLE and MAP return a single point estimate, which hides uncertainty about the parameter and cannot distinguish regions where data are plentiful from regions where they are absent. Bayesian linear regression maintains the posterior distribution $p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y}) \propto p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta})\,p(\boldsymbol{\theta})$ [1]. With prior $\boldsymbol{\theta} \sim \mathcal{N}(\mathbf{m}_0, \mathbf{S}_0)$ and likelihood $\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta} \sim \mathcal{N}(\boldsymbol{\Phi}\boldsymbol{\theta}, \sigma^2\mathbf{I})$, conjugacy gives a Gaussian posterior

$$
p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y}) = \mathcal{N}(\boldsymbol{\theta} \mid \mathbf{m}_N, \mathbf{S}_N),
$$

$$
\mathbf{S}_N = \left(\mathbf{S}_0^{-1} + \sigma^{-2}\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}\right)^{-1}, \qquad \mathbf{m}_N = \mathbf{S}_N\left(\mathbf{S}_0^{-1}\mathbf{m}_0 + \sigma^{-2}\boldsymbol{\Phi}^{\top}\mathbf{y}\right),
$$

where $\mathbf{m}_N$ and $\mathbf{S}_N$ are the posterior mean and covariance after $N$ observations [1]. The derivation completes the square in the sum of log-prior and log-likelihood, matching the quadratic form $\boldsymbol{\theta}^{\top}\mathbf{S}_N^{-1}\boldsymbol{\theta} - 2\mathbf{m}_N^{\top}\mathbf{S}_N^{-1}\boldsymbol{\theta}$; the posterior mean coincides with the MAP estimate for this conjugate model [1].

Predictions marginalize over the parameter posterior. For a test input $\mathbf{x}_*$ with feature vector $\boldsymbol{\phi}_* = \boldsymbol{\phi}(\mathbf{x}_*)$, the posterior predictive distribution is

$$
p(y_* \mid \mathbf{x}_*, \mathbf{X}, \mathbf{y}) = \int p(y_* \mid \mathbf{x}_*, \boldsymbol{\theta})\,p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y})\,\mathrm{d}\boldsymbol{\theta} = \mathcal{N}\left(y_* \mid \boldsymbol{\phi}_*^{\top}\mathbf{m}_N,\; \boldsymbol{\phi}_*^{\top}\mathbf{S}_N\boldsymbol{\phi}_* + \sigma^2\right),
$$

where the variance splits into $\boldsymbol{\phi}_*^{\top}\mathbf{S}_N\boldsymbol{\phi}_*$ from parameter uncertainty and $\sigma^2$ from observation noise [1]. The mean equals the prediction of $\boldsymbol{\theta}_{\text{MAP}}$, but the predictive variance grows as the test point moves away from the training inputs where $\boldsymbol{\phi}_*$ points in poorly constrained directions, producing the characteristic uncertainty cone. For the noise-free latent function $f(\mathbf{x}_*) = \boldsymbol{\phi}_*^{\top}\boldsymbol{\theta}$, the predictive distribution is $\mathcal{N}(\boldsymbol{\phi}_*^{\top}\mathbf{m}_N, \boldsymbol{\phi}_*^{\top}\mathbf{S}_N\boldsymbol{\phi}_*)$, and sampling functions $\boldsymbol{\theta}_i \sim p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y})$ shows the posterior over functions directly [1].

The marginal likelihood (evidence) integrates out the parameters:

$$
p(\mathbf{y} \mid \mathbf{X}) = \int p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta})\,p(\boldsymbol{\theta})\,\mathrm{d}\boldsymbol{\theta} = \mathcal{N}\left(\mathbf{y} \mid \boldsymbol{\Phi}\mathbf{m}_0,\; \sigma^2\mathbf{I} + \boldsymbol{\Phi}\mathbf{S}_0\boldsymbol{\Phi}^{\top}\right),
$$

where the covariance follows from linear-Gaussian propagation: the data are a linear transform of the prior plus independent noise [1]. Unlike the maximized likelihood, the marginal likelihood averages over all parameter settings under the prior, so it automatically penalizes overly flexible models that spread prior mass thinly across many explanations; this is the quantitative form of Occam's razor and enables Bayesian model comparison via Bayes factors [1].

```mermaid
flowchart LR
  TH["theta ~ N(m0, S0), latent parameter"] --> LN["f(x) = phi(x)^T theta, latent function"]
  LN --> Y["y_n ~ N(f(x_n), sigma^2), observed targets"]
  X["Inputs x_n, observed"] --> LN
  Y -. "Condition on y: posterior theta | X, y" .-> TH
  LN -. "Marginalize theta: posterior predictive" .-> Y
```

*Figure 2: Graphical view of Bayesian linear regression; solid arrows are the generative forward direction and dotted arrows are the inference direction used to form the posterior and posterior predictive.*

```python
import numpy as np

rng = np.random.default_rng(7)
N, D = 12, 1
x = np.sort(rng.uniform(-3, 3, size=N))
Phi = np.column_stack([np.ones_like(x), x, x ** 2])
true_theta = np.array([0.5, 1.0, -0.5])
sigma = 0.4
y = Phi @ true_theta + rng.normal(0, sigma, size=N)

# 1) MLE / least squares
theta_mle, *_ = np.linalg.lstsq(Phi, y, rcond=None)

# 2) MAP = ridge with Gaussian prior N(0, b^2 I)
b = 1.0
theta_map = np.linalg.solve(Phi.T @ Phi + (sigma ** 2 / b ** 2) * np.eye(3), Phi.T @ y)

# 3) Full Bayesian posterior with prior N(0, b^2 I)
m0 = np.zeros(3)
S0 = (b ** 2) * np.eye(3)
SN = np.linalg.inv(np.linalg.inv(S0) + (Phi.T @ Phi) / sigma ** 2)
mN = SN @ (np.linalg.inv(S0) @ m0 + (Phi.T @ y) / sigma ** 2)

# Posterior predictive at a test grid
x_test = np.linspace(-4, 4, 9)
Phi_test = np.column_stack([np.ones_like(x_test), x_test, x_test ** 2])
mean_pred = Phi_test @ mN
var_pred = np.einsum("ij,jk,ik->i", Phi_test, SN, Phi_test) + sigma ** 2
print("theta MLE :", np.round(theta_mle, 3))
print("theta MAP :", np.round(theta_map, 3))
print("post mean :", np.round(mN, 3))
print("pred mean :", np.round(mean_pred, 3))
print("pred std  :", np.round(np.sqrt(var_pred), 3))  # grows at the edges
assert np.allclose(mN, theta_map, atol=1e-10)  # posterior mean == MAP

# Marginal likelihood log evidence for the conjugate model
C = sigma ** 2 * np.eye(N) + Phi @ S0 @ Phi.T
sign, logdet = np.linalg.slogdet(C)
log_evidence = -0.5 * (N * np.log(2 * np.pi) + logdet + y @ np.linalg.solve(C, y))
print("log evidence:", round(log_evidence, 3))
```

> [!question]- Think first: Why does the Bayesian predictive variance grow at test inputs far from the training data, whereas the MAP prediction alone gives no warning?
> **Solution:** Far from the training feature vectors, the quadratic form $\boldsymbol{\phi}_*^{\top}\mathbf{S}_N\boldsymbol{\phi}_*$ is large because the posterior covariance retains uncertainty along directions not constrained by data; extrapolating along those directions amplifies parameter uncertainty. MAP reports only the mean $\boldsymbol{\phi}_*^{\top}\mathbf{m}_N$ and discards $\mathbf{S}_N$, so it cannot signal extrapolation risk.

## 4. The bias–variance decomposition and its modern limits

For squared loss, the expected test error of a learned predictor $\hat{f}(\mathbf{x})$ at a fixed input $\mathbf{x}$ over random training sets can be decomposed as

$$
E\left[(y - \hat{f}(\mathbf{x}))^2\right] = \sigma_{\text{noise}}^2 + \left(E[\hat{f}(\mathbf{x})] - f_{\text{true}}(\mathbf{x})\right)^2 + V\left[\hat{f}(\mathbf{x})\right],
$$

where $\sigma_{\text{noise}}^2$ is irreducible noise variance, the squared bias measures how far the average predictor is from the true function, and the variance measures how much the predictor moves when the training set changes. This decomposition explains the classical U-shaped test error curve: simple models have high bias and low variance, flexible models have low bias and high variance, and ridge regularization adds a little bias to buy a larger reduction in variance. In linear regression with Gaussian prior, the shrinkage factor $\lambda = \sigma^2/b^2$ controls exactly this trade-off, and cross-validation or marginal likelihood selects it.

Deep learning complicates the picture. Belkin, Hsu, and Ma et al. show that in modern overparameterized regimes the test error can decrease again past the interpolation threshold, producing a double-descent curve rather than a simple U, and argue that the classical bias–variance trade-off must be reconsidered for highly overparameterized models [2]. Nakkiran, Kaplun, Bansal et al. empirically demonstrate deep double descent across architectures and datasets, where model-wise and epoch-wise double descent appear as capacity or training time crosses the interpolation threshold [3]. Regularization, explicit or implicit, still matters: decoupled weight decay in adaptive optimizers is not equivalent to L2 penalty and must be tuned separately [4].

> [!warning] Technical rigor note
> Deisenroth, Faisal, and Ong introduce the bias–variance trade-off and cross-validation in Chapter 8, but write out the full additive decomposition only briefly and do not cover double descent; the derivation above follows standard squared-loss decision theory, and the overparameterization critique comes from Belkin et al. [2] and Nakkiran et al. [3]. Also note that the closed-form Bayesian linear regression formulas assume a known noise variance $\sigma^2$ and conjugate Gaussian prior; when $\sigma^2$ is unknown, a Gaussian–inverse-Gamma prior is required, and for large feature dimension the $K \times K$ posterior covariance costs $O(K^3)$ to invert, motivating iterative or low-rank approximations.

```python
import numpy as np

# Monte Carlo bias-variance decomposition for polynomial regression
rng = np.random.default_rng(0)
x_test = 0.2
f_true = lambda x: np.sin(2 * x) + 0.5 * x
noise = 0.3
degree = 4
n_train = 15
reps = 2000

preds = []
for _ in range(reps):
    x = rng.uniform(-2, 2, size=n_train)
    y = f_true(x) + rng.normal(0, noise, size=n_train)
    Phi = np.vander(x, degree + 1, increasing=True)
    coefs, *_ = np.linalg.lstsq(Phi, y, rcond=None)
    preds.append(np.vander(np.array([x_test]), degree + 1, increasing=True) @ coefs)
preds = np.array(preds).ravel()
bias_sq = (preds.mean() - f_true(x_test)) ** 2
variance = preds.var()
noise_draws = rng.normal(0, noise, size=reps)
total = np.mean((preds - (f_true(x_test) + noise_draws)) ** 2)
print("bias^2   :", round(bias_sq, 4))
print("variance :", round(variance, 4))
print("total MC :", round(total, 4), "≈ bias^2 + variance + noise^2 =", round(bias_sq + variance + noise ** 2, 4))
# bias^2   : 0.0074
# variance : 0.0381
# total MC : 0.1366 ≈ bias^2 + variance + noise^2 = 0.1355
```

The Monte Carlo simulation confirms the decomposition numerically; now check your conceptual read of the two error regimes.

> [!question]- Think first: A model has very low training error and very high test error. Which component of the bias–variance decomposition dominates, and what are two interventions that change the balance?
> **Solution:** Variance dominates: the model fits noise that changes from training set to training set. Interventions include increasing training data (reduces variance), adding $\ell_2$ regularization or reducing model capacity (trades a little bias for lower variance), and ensembling or early stopping. If instead both training and test errors are high, bias dominates and the remedy is a more expressive model or better features.

## Key takeaways

- The four pillars are data, model, learning, and evaluation; empirical risk minimization chooses parameters from a hypothesis class by minimizing average loss, and regularization adds a complexity penalty.
- Gaussian-noise maximum likelihood is exactly least squares and the normal equations; the MLE noise variance divides by $N$, and full column rank of $\boldsymbol{\Phi}$ is required.
- MAP with a Gaussian prior is exactly ridge regression with $\lambda = \sigma^2/b^2$, shrinking coefficients and guaranteeing invertibility of the posterior precision.
- Bayesian linear regression yields a Gaussian parameter posterior whose mean equals the MAP estimate and whose predictive variance decomposes into parameter uncertainty plus observation noise.
- The marginal likelihood averages the likelihood over the prior, penalizing overly flexible models and enabling Bayes-factor model selection.
- The squared-loss bias–variance decomposition splits expected error into irreducible noise, squared bias, and variance; overparameterized networks can exhibit double descent beyond the classical U-curve [2][3].
- Cross-validation, marginal likelihood, and Bayesian model evidence are three complementary tools for choosing model complexity rather than optimizing training error alone.

## Chapter exam

Pass bar: solve at least 6 of 7 questions with notes and AI closed, and record your score in [[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]].

### Question 1

Show that maximizing the Gaussian likelihood of $\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta} \sim \mathcal{N}(\boldsymbol{\Phi}\boldsymbol{\theta}, \sigma^2\mathbf{I})$ is equivalent to minimizing $\lVert \mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta}\rVert^2$ and derive the normal equations.

> [!success]- Show solution
> **Answer:** The log-likelihood is $-\frac{N}{2}\log(2\pi\sigma^2) - \frac{1}{2\sigma^2}\lVert \mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta}\rVert^2$. Only the last term depends on $\boldsymbol{\theta}$, so maximizing the likelihood is minimizing the squared residual. Setting the gradient $-2\boldsymbol{\Phi}^{\top}(\mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta})/\sigma^2 = 0$ gives $\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}\boldsymbol{\theta} = \boldsymbol{\Phi}^{\top}\mathbf{y}$.
>
> **Why:** The log transform is monotonic and the Gaussian exponent is quadratic in $\boldsymbol{\theta}$; this is why ordinary least squares and Gaussian maximum likelihood coincide.

### Question 2

You have 5 data points and fit a polynomial of degree 5. What happens to $\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}$ and the MLE, and how does a Gaussian prior change the situation?

> [!success]- Show solution
> **Answer:** With $N = 5$ points and $K = 6$ polynomial coefficients, $\boldsymbol{\Phi} \in \mathbb{R}^{5 \times 6}$ has rank at most 5, so $\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}$ is singular and the MLE is not unique (or infinite) while training error is zero. A Gaussian prior adds $\sigma^2/b^2 \mathbf{I}$ to the precision, making it strictly positive definite and giving a unique MAP/ridge solution that shrinks toward zero.
>
> **Why:** Adding a positive definite prior precision regularizes the singular normal matrix, turning an underdetermined interpolation problem into a well-posed penalized estimation problem.

### Question 3

Let prior variance $b^2 = 2$, noise variance $\sigma^2 = 0.5$, and $\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} = \operatorname{diag}(4, 1)$. Compute the MAP solution's shrinkage relative to MLE for $\boldsymbol{\Phi}^{\top}\mathbf{y} = [8, 2]^{\top}$.

> [!success]- Show solution
> **Answer:** Ridge parameter is $\lambda = \sigma^2/b^2 = 0.5/2 = 0.25$. MLE is $[8/4, 2/1] = [2, 2]$. MAP is $[(4 + 0.25)^{-1}8, (1 + 0.25)^{-1}2] = [8/4.25, 2/1.25] \approx [1.882, 1.6]$. The weaker-curvature second direction shrinks proportionally more (20% versus 5.9%).
>
> **Why:** Each eigen-direction is shrunk by $\lambda_i / (\lambda_i + \lambda)$, so directions with less Fisher information shrink more.

### Question 4

Explain why the posterior mean in Bayesian linear regression equals the MAP estimate, yet the Bayesian posterior predictive differs from a single MAP prediction.

> [!success]- Show solution
> **Answer:** For a Gaussian posterior the mode equals the mean, so $\mathbf{m}_N = \boldsymbol{\theta}_{\text{MAP}}$. But the posterior predictive integrates $p(y_* \mid \mathbf{x}_*, \boldsymbol{\theta})$ over the whole posterior, giving variance $\boldsymbol{\phi}_*^{\top}\mathbf{S}_N\boldsymbol{\phi}_* + \sigma^2$, whereas a MAP prediction reports only the mean $\boldsymbol{\phi}_*^{\top}\mathbf{m}_N$ and omits parameter uncertainty.
>
> **Why:** Conjugacy makes the posterior unimodal and symmetric so mean and mode coincide, but prediction under uncertainty is governed by the full variance, not only its center.

### Question 5

A model has log marginal likelihood $-120$ and training log-likelihood $-100$. A second, more flexible model has training log-likelihood $-85$ but log marginal likelihood $-130$. Which model does Bayesian model comparison favor, and why can the likelihood ranking disagree?

> [!success]- Show solution
> **Answer:** Bayesian comparison favors model 1 because $-120 > -130$ in log evidence. Model 2's higher likelihood is obtained by fitting noise with parameters that the prior mass must be spread across; the marginal likelihood penalizes that complexity (the Occam factor), so the extra likelihood gain does not survive after integrating parameters out.
>
> **Why:** The marginal likelihood is the prior-averaged likelihood, not the maximized likelihood; a flexible model has more parameter volume where likelihood is high but also spreads prior mass across many poor settings, lowering the average.

### Question 6

A colleague standardizes features, fits linear regression with squared loss, then notices outliers are distorting the fit. They switch to absolute loss and also add an $\ell_1$ penalty. Explain the probabilistic interpretation of both changes.

> [!success]- Show solution
> **Answer:** Absolute loss corresponds to a Laplace noise likelihood $p(y \mid \mathbf{x}) \propto \exp(-|y - f(\mathbf{x})|/b)$, which has heavier tails and is less sensitive to outliers than Gaussian noise. The $\ell_1$ parameter penalty corresponds to a Laplace prior on coefficients, which yields MAP sparsity by promoting exact zeros; in combination, the objective is robust to target outliers and produces sparse weights.
>
> **Why:** Negative log-likelihood turns noise assumptions into loss functions and priors into penalties; Laplace tails penalize large residuals linearly rather than quadratically.

### Question 7

A deep model with 100 million parameters achieves zero training error on 50,000 examples and its test error falls as width increases past the interpolation threshold. How does this contradict a naive bias–variance reading, and what additional concept explains it?

> [!success]- Show solution
> **Answer:** A naive U-curve says the minimum test error occurs before the model can interpolate, and that zero training error with many parameters should have very high variance and test error. Double descent shows test error can fall again in the overparameterized regime, as discussed by Belkin et al. [2] and Nakkiran et al. [3]; implicit regularization, ensembling effects, and the geometry of overparameterized winners explain why some interpolating solutions generalize well.
>
> **Why:** The classical decomposition assumes a fixed, well-specified complexity ordering; overparameterized training selects among many interpolating solutions via optimization dynamics and regularization, which changes the bias–variance balance in ways the two-parameter trade-off does not capture.

## References

[1] **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020).** *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. https://mml-book.com — Primary textbook, Chapter 8 (*When Models Meet Data*) and Chapter 9 (*Linear Regression*), covering empirical risk minimization, regularization, cross-validation, MLE, MAP, Bayesian linear regression, posterior predictive distributions, marginal likelihood, and Bayesian model selection.
[2] **Mikhail Belkin, Daniel Hsu, Siyuan Ma, Soumik Mandal (2018).** *Reconciling modern machine learning practice and the bias-variance trade-off.* arXiv:1812.11118. https://arxiv.org/abs/1812.11118 — Explains double descent and why classical bias–variance trade-off predictions fail in overparameterized models.
[3] **Preetum Nakkiran, Gal Kaplun, Yamini Bansal, Tristan Yang, Boaz Barak, Ilya Sutskever (2019).** *Deep Double Descent: Where Bigger Models and More Data Hurt.* arXiv:1912.02292. https://arxiv.org/abs/1912.02292 — Empirical study of model-wise and epoch-wise double descent in deep learning.
[4] **Ilya Loshchilov, Frank Hutter (2017).** *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — Shows that weight decay and L2 regularization diverge with adaptive optimizers and proposes AdamW.

**Next chapter:** Continue to [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines|02 — PCA, GMMs, EM, and support vector machines]], where the same linear-Gaussian and convex-optimization machinery yields dimensionality reduction, mixture density estimation, and maximum-margin classification.
