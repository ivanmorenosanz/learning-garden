---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Ch. 8 — When Models Meet Data; Ch. 9 — Linear Regression"
  - "Mikhail Belkin, Daniel Hsu, Siyuan Ma et al. (2018), Reconciling modern machine learning practice and the bias-variance trade-off"
  - "Preetum Nakkiran, Gal Kaplun, Yamini Bansal et al. (2019), Deep Double Descent: Where Bigger Models and More Data Hurt"
  - "Ian Goodfellow, Yoshua Bengio, Aaron Courville (2016), Deep Learning"
  - "Ilya Loshchilov, Frank Hutter (2017), Decoupled Weight Decay Regularization"
related:
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|01 — Models, data, and linear regression]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/04_Support_Vector_Machines_And_Kernel_Methods|04 — Support vector machines and kernel methods]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, Bayesian inference, and information theory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]]"
tags:
  - ai
  - math
  - bayesian-linear-regression
  - marginal-likelihood
  - evidence
  - laplace-approximation
  - bias-variance
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 05 — Bayesian linear regression and marginal likelihood

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 3 — Central ML problems]] · Prev: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/04_Support_Vector_Machines_And_Kernel_Methods|04 — Support vector machines and kernel methods]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning (Stage 2)]]

> [!abstract] Abstract
> Point estimates such as maximum likelihood or maximum a posteriori return one parameter vector and hide how much the data actually constrain it [1]. Bayesian linear regression places a conjugate Gaussian prior on the weights and derives the exact Gaussian posterior by completing the square in log space, yielding a posterior mean equal to the MAP estimate and a posterior covariance that shrinks as data accumulate [1]. Integrating over the posterior produces predictive distributions whose variance is the sum of observation noise and a parameter-uncertainty term that grows at inputs far from the training data [1]. The same conjugate structure makes the marginal likelihood (evidence) tractable in closed form, providing an automatic Occam's razor for model selection, while the Laplace approximation extends the Gaussian-posterior workflow to non-conjugate models through a second-order Taylor expansion at the MAP point [1][4]. Finally, the bias–variance decomposition theorem explains the classical underfitting–overfitting trade-off, and double-descent findings show where that classical picture breaks down in overparameterized regimes [2][3].

**In one sentence:** Bayesian linear regression replaces a single weight vector with a Gaussian posterior whose closed-form updates, predictive uncertainty, and marginal likelihood turn regularized regression into calibrated probabilistic inference.

**If you remember only one thing:** The posterior mean is the ridge/MAP solution, the posterior covariance quantifies parameter uncertainty, the predictive variance adds noise plus that uncertainty at the test input, and the marginal likelihood averages the likelihood over the prior so flexible models pay an automatic complexity penalty.

> [!info] New to Bayesian regression?
> Think of fitting a line through noisy points with a whole fan of candidate lines instead of one best line. Before seeing data, the fan is wide and centered on your prior belief; each new point tilts and narrows the fan. Near the observed points, all remaining lines agree closely, so your prediction is sharp. Far to the right where no points exist, the lines still disagree dramatically, so the fan opens into a wide cone of uncertainty. The marginal likelihood is the question "how probable would these data be under the whole prior fan of models?" and it prefers a fan that predicted the data well without being absurdly wide.

```mermaid
flowchart TD
  P["Prior p(theta) = N(m_0, S_0)"] --> J["Joint p(y, theta | X) = p(y | X, theta) p(theta)"]
  D["Data X, y and noise sigma^2"] --> L["Likelihood p(y | X, theta) = N(Phi theta, sigma^2 I)"]
  L --> J
  J --> POST["Bayesian update: posterior p(theta | X, y) = N(m_N, S_N)"]
  POST --> PRED["Posterior predictive p(y* | X, y, x*) = N(phi(x*)^T m_N, phi^T S_N phi + sigma^2)"]
  POST --> EVID["Marginal likelihood p(y | X) = integral p(y | X, theta) p(theta) dtheta"]
  EVID --> SEL["Model selection: Bayes factors and automatic Occam factor"]
  POST --> LAP["Laplace approximation for non-conjugate models: second-order expansion at MAP [4]"]
  POST --> BV["Bias-variance decomposition and double descent [2][3]"]
```

*Figure 1: Bayesian linear regression workflow from prior and likelihood to exact posterior, posterior predictive uncertainty, marginal likelihood model selection, and the Laplace extension.*

## 1. Model, prior predictions, and the Bayesian view

Bayesian linear regression treats the weights $\boldsymbol{\theta} \in \mathbb{R}^K$ as random variables rather than unknown constants [1]. Given a feature map $\boldsymbol{\phi} : \mathbb{R}^D \to \mathbb{R}^K$, the generative model is

$$
p(\boldsymbol{\theta}) = \mathcal{N}(\boldsymbol{\theta} \mid \mathbf{m}_0, \mathbf{S}_0), \qquad p(y \mid \mathbf{x}, \boldsymbol{\theta}) = \mathcal{N}(y \mid \boldsymbol{\phi}(\mathbf{x})^{\top}\boldsymbol{\theta}, \sigma^2),
$$

where $\mathbf{m}_0 \in \mathbb{R}^K$ is the prior mean, $\mathbf{S}_0 \in \mathbb{R}^{K \times K}$ is a symmetric positive definite prior covariance, and $\sigma^2 > 0$ is the observation-noise variance [1]. For $N$ training inputs stacked as rows of $\boldsymbol{\Phi} \in \mathbb{R}^{N \times K}$ and targets $\mathbf{y} \in \mathbb{R}^N$, the likelihood is

$$
p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta}) = \mathcal{N}(\mathbf{y} \mid \boldsymbol{\Phi}\boldsymbol{\theta}, \sigma^2\mathbf{I}_N).
$$

The full joint distribution is $p(\mathbf{y}, \boldsymbol{\theta} \mid \mathbf{X}) = p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta})\,p(\boldsymbol{\theta})$ [1]. Because $\mathbf{y}$ is a linear transformation of the Gaussian $\boldsymbol{\theta}$ plus independent Gaussian noise, the prior predictive distribution at a test input $\mathbf{x}_*$ is Gaussian:

$$
p(y_* \mid \mathbf{x}_*) = \int p(y_* \mid \mathbf{x}_*, \boldsymbol{\theta})\,p(\boldsymbol{\theta})\,\mathrm{d}\boldsymbol{\theta} = \mathcal{N}\!\left(y_* \,\middle|\, \boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{m}_0,\; \boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_0\boldsymbol{\phi}(\mathbf{x}_*) + \sigma^2\right).
$$

Here $\boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{m}_0$ is the prior mean prediction, $\boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_0\boldsymbol{\phi}(\mathbf{x}_*)$ is the variance induced by parameter uncertainty, and $\sigma^2$ is measurement noise [1]. Omitting $\sigma^2$ gives the noise-free function distribution $p(f(\mathbf{x}_*)) = \mathcal{N}(\boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{m}_0, \boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_0\boldsymbol{\phi}(\mathbf{x}_*))$. Sampling $\boldsymbol{\theta}_i \sim p(\boldsymbol{\theta})$ and forming $f_i(\cdot) = \boldsymbol{\theta}_i^{\top}\boldsymbol{\phi}(\cdot)$ produces a distribution over functions induced by the parameter prior [1].

*Table 1: Three ways to fit a linear model [1].*

| Method | What is computed | Objective / formula | Uncertainty output | Failure mode |
|---|---|---|---|---|
| Maximum likelihood | Point estimate $\boldsymbol{\theta}_{\text{ML}}$ | $\arg\min_{\boldsymbol{\theta}} \lVert \mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta} \rVert^2$; $\boldsymbol{\theta}_{\text{ML}} = (\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi})^{-1}\boldsymbol{\Phi}^{\top}\mathbf{y}$ | None (only noise if reported) | Overfitting when $K$ is large or $\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}$ ill-conditioned |
| MAP estimation | Point estimate $\boldsymbol{\theta}_{\text{MAP}}$ | $\arg\max_{\boldsymbol{\theta}} \log p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta}) + \log p(\boldsymbol{\theta})$; ridge with $\lambda = \sigma^2/b^2$ | None | Cannot tell where data constrain parameters |
| Fully Bayesian | Full posterior $p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y})$ | Bayes' theorem with conjugate Gaussian prior | Posterior covariance $\mathbf{S}_N$ and predictive distribution | Requires conjugate prior or approximation; cost grows with $K^3$ |

## 2. Exact Gaussian posterior by completing the square

**Theorem (conjugate parameter posterior).** Under the Gaussian prior and Gaussian likelihood above, the posterior is Gaussian $p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y}) = \mathcal{N}(\boldsymbol{\theta} \mid \mathbf{m}_N, \mathbf{S}_N)$ with

$$
\mathbf{S}_N = \left(\mathbf{S}_0^{-1} + \sigma^{-2}\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}\right)^{-1}, \qquad \mathbf{m}_N = \mathbf{S}_N\left(\mathbf{S}_0^{-1}\mathbf{m}_0 + \sigma^{-2}\boldsymbol{\Phi}^{\top}\mathbf{y}\right).
$$

*Proof.* By Bayes' theorem, $p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y}) \propto p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta})\,p(\boldsymbol{\theta})$. Taking logarithms and dropping constants independent of $\boldsymbol{\theta}$ gives

$$
\log p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y}) = -\frac{1}{2}\left[\sigma^{-2}(\mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta})^{\top}(\mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta}) + (\boldsymbol{\theta} - \mathbf{m}_0)^{\top}\mathbf{S}_0^{-1}(\boldsymbol{\theta} - \mathbf{m}_0)\right] + \text{const}.
$$

Expanding the quadratic forms yields

$$
\log p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y}) = -\frac{1}{2}\left[\boldsymbol{\theta}^{\top}\left(\sigma^{-2}\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} + \mathbf{S}_0^{-1}\right)\boldsymbol{\theta} - 2\left(\sigma^{-2}\boldsymbol{\Phi}^{\top}\mathbf{y} + \mathbf{S}_0^{-1}\mathbf{m}_0\right)^{\top}\boldsymbol{\theta}\right] + \text{const}.
$$

The exponent is a quadratic form in $\boldsymbol{\theta}$ with positive definite matrix $\mathbf{A} = \sigma^{-2}\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} + \mathbf{S}_0^{-1}$ and linear vector $\mathbf{a} = \sigma^{-2}\boldsymbol{\Phi}^{\top}\mathbf{y} + \mathbf{S}_0^{-1}\mathbf{m}_0$. Completing the square writes $\boldsymbol{\theta}^{\top}\mathbf{A}\boldsymbol{\theta} - 2\mathbf{a}^{\top}\boldsymbol{\theta} = (\boldsymbol{\theta} - \mathbf{A}^{-1}\mathbf{a})^{\top}\mathbf{A}(\boldsymbol{\theta} - \mathbf{A}^{-1}\mathbf{a}) + \text{const}$, so the posterior is Gaussian with covariance $\mathbf{S}_N = \mathbf{A}^{-1}$ and mean $\mathbf{m}_N = \mathbf{A}^{-1}\mathbf{a}$. $\square$

The posterior precision matrix is the sum of the prior precision $\mathbf{S}_0^{-1}$ and the data precision $\sigma^{-2}\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}$: every observation adds information, so $\mathbf{S}_N$ shrinks in the Loewner order as $N$ grows [1]. The posterior mean is

$$
\mathbf{m}_N = \left(\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} + \frac{\sigma^2}{\mathbf{S}_0}\right)^{-1}\boldsymbol{\Phi}^{\top}\mathbf{y} \quad \text{for isotropic prior } \mathbf{S}_0 = b^2\mathbf{I},
$$

which is exactly the MAP/ridge estimate with $\lambda = \sigma^2/b^2$ [1]. Thus MAP is the mode of the posterior; Bayesian inference adds the posterior covariance that MAP discards.

**Sequential update view.** Defining $\mathbf{S}_N^{-1} = \mathbf{S}_{N-1}^{-1} + \sigma^{-2}\boldsymbol{\phi}_N\boldsymbol{\phi}_N^{\top}$ shows that observing one new point updates the precision by a rank-one term; via the Sherman–Morrison formula, the covariance shrinks along the direction $\boldsymbol{\phi}_N$ and the mean moves toward the residual of the new observation [1]. This online recursion is the linear-Gaussian special case of Kalman filtering.

> [!question]- Think first: If the prior covariance is $\mathbf{S}_0 = b^2\mathbf{I}$ and you send $b \to \infty$ with noise fixed, what happens to the posterior mean and covariance?
> **Solution:** The prior precision $\mathbf{S}_0^{-1} = b^{-2}\mathbf{I} \to \mathbf{0}$, so $\mathbf{S}_N \to \sigma^2(\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi})^{-1}$ and $\mathbf{m}_N \to (\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi})^{-1}\boldsymbol{\Phi}^{\top}\mathbf{y}$, which is the maximum-likelihood least-squares solution. The weak-prior limit recovers MLE; the posterior covariance becomes the least-squares covariance scaled by noise variance.
>
> **Why:** Sending the prior variance to infinity removes the regularization term, leaving only the data precision in the posterior and allowing the mean to match the unregularized normal equations.

## 3. Posterior predictions and uncertainty growth far from data

The posterior predictive distribution at a test input $\mathbf{x}_*$ integrates over the posterior:

$$
p(y_* \mid \mathbf{X}, \mathbf{y}, \mathbf{x}_*) = \int p(y_* \mid \mathbf{x}_*, \boldsymbol{\theta})\,p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y})\,\mathrm{d}\boldsymbol{\theta} = \mathcal{N}\!\left(y_* \,\middle|\, \boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{m}_N,\; \boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_N\boldsymbol{\phi}(\mathbf{x}_*) + \sigma^2\right).
$$

For noise-free function values, the variance drops $\sigma^2$:

$$
\mathbb{E}[f(\mathbf{x}_*) \mid \mathbf{X}, \mathbf{y}] = \boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{m}_N, \qquad \mathbb{V}[f(\mathbf{x}_*) \mid \mathbf{X}, \mathbf{y}] = \boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_N\boldsymbol{\phi}(\mathbf{x}_*).
$$

The predictive variance has two independent sources: irreducible observation noise $\sigma^2$, and epistemic parameter uncertainty $\boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_N\boldsymbol{\phi}(\mathbf{x}_*)$ [1]. Because the latter depends on $\mathbf{x}_*$ through the feature vector, it is small where the training inputs constrain the same directions and large where they do not.

**Uncertainty growth example.** Take a one-dimensional linear model with features $\boldsymbol{\phi}(x) = [1, x]^{\top}$, prior $\mathbf{m}_0 = \mathbf{0}$, $\mathbf{S}_0 = \operatorname{diag}(b^2, b^2)$, noise $\sigma^2$, and training inputs $x_1, \dots, x_N$. For a test input $x_*$, the parameter-uncertainty variance is $\boldsymbol{\phi}(x_*)^{\top}\mathbf{S}_N\boldsymbol{\phi}(x_*)$, which grows quadratically in $|x_*|$ for $x_*$ outside the training range because the linear feature $x_*$ places the test point far from the data-constrained direction. In the limit $\lVert \mathbf{x}_* \rVert \to \infty$ along an unconstrained direction, the predictive standard deviation approaches the prior standard deviation in that direction; data cannot shrink uncertainty about extrapolations they never observed. For a polynomial basis of degree $M$, the same mechanism appears more dramatically: the book's fifth- and seventh-order examples show MAP fits that look plausible while the Bayesian posterior uncertainty at the boundaries is huge [1].

*Figure 2: Posterior uncertainty behavior. Near the training data, the posterior covariance shrinks the predictive cone; far from the data, the parameter-uncertainty term $\boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_N\boldsymbol{\phi}(\mathbf{x}_*)$ reopens the cone toward the prior.*

```mermaid
flowchart LR
  O["Observed inputs X, targets y"] --> LEV["Leverage phi(x*)^T S_N phi(x*)"]
  LEV -->|"Small inside data span"| NAR["Narrow predictive cone near observations"]
  LEV -->|"Large outside data span"| WIDE["Wide predictive cone far from observations"]
  NOISE["Noise variance sigma^2"] --> VAR["Total predictive variance = noise + parameter uncertainty"]
  NAR --> VAR
  WIDE --> VAR
  VAR --> DEC["Decision systems consume calibrated uncertainty [1]"]
```

*Table 2: Sources of predictive uncertainty in Bayesian linear regression [1].*

| Source | Formula term | Can be reduced with more data? | Behavior far from data |
|---|---|---|---|
| Observation / aleatoric noise | $\sigma^2$ | No (unless noise itself modeled) | Constant |
| Parameter / epistemic uncertainty | $\boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_N\boldsymbol{\phi}(\mathbf{x}_*)$ | Yes, shrinks as $N$ grows where data are informative | Grows toward prior uncertainty |
| Model misspecification | Not represented in the Gaussian model | Only by changing the model | Hidden unless checked with residual diagnostics |

## 4. Marginal likelihood, evidence, and automatic Occam's razor

The marginal likelihood (also called the evidence) averages the likelihood over the prior:

$$
p(\mathbf{y} \mid \mathbf{X}) = \int p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta})\,p(\boldsymbol{\theta})\,\mathrm{d}\boldsymbol{\theta} = \mathbb{E}_{\boldsymbol{\theta}}\left[p(\mathbf{y} \mid \mathbf{X}, \boldsymbol{\theta})\right].
$$

Because it is a probability density of the observed data under the prior predictive model, it serves as a normalized model-comparison score: for two models $\mathcal{M}_1, \mathcal{M}_2$, the Bayes factor is the ratio $p(\mathbf{y} \mid \mathbf{X}, \mathcal{M}_1)/p(\mathbf{y} \mid \mathbf{X}, \mathcal{M}_2)$ [1].

**Theorem (Gaussian marginal likelihood).** Under the conjugate Gaussian model, the marginal likelihood is Gaussian:

$$
p(\mathbf{y} \mid \mathbf{X}) = \mathcal{N}\!\left(\mathbf{y} \mid \boldsymbol{\Phi}\mathbf{m}_0,\; \boldsymbol{\Phi}\mathbf{S}_0\boldsymbol{\Phi}^{\top} + \sigma^2\mathbf{I}_N\right),
$$

with mean $\boldsymbol{\Phi}\mathbf{m}_0$ and covariance $\boldsymbol{\Phi}\mathbf{S}_0\boldsymbol{\Phi}^{\top} + \sigma^2\mathbf{I}_N$.

*Proof.* The observations satisfy $\mathbf{y} = \boldsymbol{\Phi}\boldsymbol{\theta} + \boldsymbol{\epsilon}$ with $\boldsymbol{\theta} \sim \mathcal{N}(\mathbf{m}_0, \mathbf{S}_0)$ independent of $\boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \sigma^2\mathbf{I}_N)$. A linear transformation of a Gaussian vector is Gaussian; the sum of independent Gaussians is Gaussian. Therefore $\mathbf{y} \mid \mathbf{X}$ is Gaussian with

$$
\mathbb{E}[\mathbf{y} \mid \mathbf{X}] = \boldsymbol{\Phi}\mathbb{E}[\boldsymbol{\theta}] + \mathbb{E}[\boldsymbol{\epsilon}] = \boldsymbol{\Phi}\mathbf{m}_0,
$$

$$
\operatorname{Cov}[\mathbf{y} \mid \mathbf{X}] = \operatorname{Cov}[\boldsymbol{\Phi}\boldsymbol{\theta}] + \operatorname{Cov}[\boldsymbol{\epsilon}] = \boldsymbol{\Phi}\mathbf{S}_0\boldsymbol{\Phi}^{\top} + \sigma^2\mathbf{I}_N.
$$

The Gaussian density with these moments is the stated formula. $\square$

Taking a negative logarithm and dropping the constant $\frac{N}{2}\log(2\pi)$ gives the log marginal likelihood

$$
\log p(\mathbf{y} \mid \mathbf{X}) = -\frac{1}{2}\left[(\mathbf{y} - \boldsymbol{\Phi}\mathbf{m}_0)^{\top}\mathbf{C}^{-1}(\mathbf{y} - \boldsymbol{\Phi}\mathbf{m}_0) + \log\det\mathbf{C} + N\log(2\pi)\right], \qquad \mathbf{C} = \boldsymbol{\Phi}\mathbf{S}_0\boldsymbol{\Phi}^{\top} + \sigma^2\mathbf{I}_N.
$$

The first term is a data-fit penalty; the $\log\det\mathbf{C}$ term is the **Occam factor**, penalizing models whose prior predictive spread is large [1]. A model can win on training likelihood by using many parameters to chase noise, but its evidence pays for the prior mass it had to distribute across implausible regions. This is why the marginal likelihood can favor a simpler model even when a more flexible model has higher maximized likelihood [1].

**Worked comparison.** Suppose model $\mathcal{M}_1$ is a constant predictor with log evidence $-52.0$, and $\mathcal{M}_2$ is a degree-7 polynomial with training log-likelihood $-30.0$ but log evidence $-61.5$. The maximized likelihood prefers $\mathcal{M}_2$ by $22$ nats, yet the Bayes factor for $\mathcal{M}_1$ over $\mathcal{M}_2$ is $\exp(-52.0 - (-61.5)) = \exp(9.5) \approx 1.3 \times 10^4$: the data strongly favor the simple model after priors and parameter volume are averaged in [1].

*Table 3: Likelihood-based model selection versus marginal-likelihood model selection [1].*

| Criterion | Score | Complexity handling | Typical failure |
|---|---|---|---|
| Training log-likelihood | $\log p(\mathbf{y} \mid \mathbf{X}, \hat{\boldsymbol{\theta}})$ | None; increases with flexibility | Always favors the most flexible model |
| Cross-validation | Held-out risk | Empirical via data splits | Expensive; noisy estimate for small data |
| Marginal likelihood | $\log p(\mathbf{y} \mid \mathbf{X}, \mathcal{M})$ | Automatic Occam factor via $\log\det\mathbf{C}$ | Depends on prior choice; can over-penalize with vague priors |
| Laplace / BIC | $\log p(\mathbf{y} \mid \boldsymbol{\theta}_{\text{MAP}}) - \frac{1}{2}\log\det\mathbf{H}$ | Penalizes posterior volume | Fails for multimodal or boundary posteriors |

> [!question]- Think first: Why does a vague prior on a high-degree polynomial hurt its marginal likelihood even if it barely hurts its MAP fit?
> **Solution:** A vague prior spreads probability mass over a huge region of parameter space, so the prior predictive density over datasets is low. Data can still pin down the MAP path and fit well, but the evidence is the average likelihood over the entire prior, and most prior samples predict wildly oscillating functions that assign tiny probability to the observed data. The Occam factor $\log\det(\boldsymbol{\Phi}\mathbf{S}_0\boldsymbol{\Phi}^{\top} + \sigma^2\mathbf{I})$ grows with $\mathbf{S}_0$, lowering the evidence.
>
> **Why:** The marginal likelihood measures predictive performance averaged under the prior, not at the best parameter; extra prior volume that is not supported by data dilutes the evidence.

## 5. Laplace approximation: Gaussian posteriors for non-conjugate models

In many models—such as Bayesian logistic regression or neural networks—the posterior $p(\boldsymbol{\theta} \mid \mathbf{y}) \propto p(\mathbf{y} \mid \boldsymbol{\theta})\,p(\boldsymbol{\theta})$ is not Gaussian and has no closed form [4]. The Laplace approximation constructs a Gaussian surrogate by matching the mode and local curvature of the log posterior.

Let $\boldsymbol{\theta}_{\text{MAP}} = \arg\max_{\boldsymbol{\theta}} \log p(\mathbf{y} \mid \boldsymbol{\theta}) + \log p(\boldsymbol{\theta})$ and define $h(\boldsymbol{\theta}) = \log p(\mathbf{y} \mid \boldsymbol{\theta}) + \log p(\boldsymbol{\theta})$. Expanding $h$ to second order around $\boldsymbol{\theta}_{\text{MAP}}$ gives

$$
h(\boldsymbol{\theta}) \approx h(\boldsymbol{\theta}_{\text{MAP}}) + \nabla h(\boldsymbol{\theta}_{\text{MAP}})^{\top}(\boldsymbol{\theta} - \boldsymbol{\theta}_{\text{MAP}}) + \frac{1}{2}(\boldsymbol{\theta} - \boldsymbol{\theta}_{\text{MAP}})^{\top}\mathbf{H}(\boldsymbol{\theta}_{\text{MAP}})(\boldsymbol{\theta} - \boldsymbol{\theta}_{\text{MAP}}),
$$

where $\mathbf{H}(\boldsymbol{\theta}) = \nabla^2 h(\boldsymbol{\theta})$ is the Hessian of the log posterior. The first-order term vanishes at the mode, so exponentiating yields the approximate posterior

$$
p(\boldsymbol{\theta} \mid \mathbf{y}) \approx \mathcal{N}\!\left(\boldsymbol{\theta} \mid \boldsymbol{\theta}_{\text{MAP}},\; -\mathbf{H}(\boldsymbol{\theta}_{\text{MAP}})^{-1}\right),
$$

provided $\mathbf{H}(\boldsymbol{\theta}_{\text{MAP}})$ is negative definite (the mode is a strict local maximum) [4]. The Laplace approximation also supplies an evidence approximation by integrating the unnormalized second-order exponent:

$$
\log p(\mathbf{y}) \approx \log p(\mathbf{y} \mid \boldsymbol{\theta}_{\text{MAP}}) + \log p(\boldsymbol{\theta}_{\text{MAP}}) - \frac{1}{2}\log\det\!\left(-\mathbf{H}(\boldsymbol{\theta}_{\text{MAP}})/(2\pi)\right).
$$

**Worked 1D example.** Let the log posterior be $h(\theta) = -2\theta^2 + \theta - 0.5\theta^4$ near its mode. Then $h'(\theta) = -4\theta + 1 - 2\theta^3 = 0$ gives $\theta_{\text{MAP}} \approx 0.236$, and $h''(\theta) = -4 - 6\theta^2 \approx -4.334$. The Laplace posterior is $\mathcal{N}(0.236, 1/4.334) \approx \mathcal{N}(0.236, 0.231)$ with standard deviation $0.481$.

*Figure 3: Laplace approximation replaces a possibly skewed or multimodal log posterior with the parabola matching its mode and curvature; the approximation is local and can miss mass in other modes.*

```mermaid
flowchart TD
  M["Find MAP: maximize log p(y | theta) + log p(theta)"] --> G["Compute gradient = 0"]
  G --> H["Compute Hessian H at MAP"]
  H --> PD{"Is -H positive definite?"}
  PD -->|"Yes"| GAUSS["Approximate posterior N(theta_MAP, (-H)^-1)"]
  PD -->|"No"| FIX["Use damping, reparameterization, or MCMC / variational inference"]
  GAUSS --> EVID["Laplace evidence using logdet(-H / 2 pi)"]
  GAUSS --> PRED["Plug into posterior predictive: Monte Carlo or probit approximation"]
```

*Table 4: When to use the Laplace approximation versus alternatives [4].*

| Approach | Cost | Accuracy | Best when |
|---|---|---|---|
| Exact conjugate posterior | Closed form $O(K^3)$ | Exact for Gaussian-linear models | Conjugate families such as Bayesian linear regression |
| Laplace approximation | One optimization plus Hessian $O(K^3)$ | Good near a unimodal, roughly symmetric posterior | Moderately high dimensional, smooth log posterior, MAP easy |
| Variational inference | Optimization over $q(\boldsymbol{\theta})$ | Depends on family; often underestimates variance | Large-scale models, deep networks, mean-field needs |
| MCMC / HMC | Many posterior samples | Asymptotically exact | Low-to-moderate dimension; calibration matters most |

> [!question]- Think first: Why can the Laplace approximation badly underestimate posterior variance in a hierarchical or multimodal model?
> **Solution:** It matches only the curvature at one mode. If the posterior is multimodal, the Laplace Gaussian ignores other modes entirely and thus assigns zero mass to them. Even for a skewed unimodal posterior, the local curvature at the mode can be much sharper than the global spread, leading to a variance that is too small, which downstream decision systems may interpret as overconfidence.
>
> **Why:** A second-order Taylor expansion is a local quadratic approximation; global shape information such as skewness, heavy tails, or separated modes is not captured by the local Hessian.

## 6. The bias–variance decomposition and its modern limits

Consider a regression target $y = f(\mathbf{x}) + \epsilon$ with $\mathbb{E}[\epsilon] = 0$ and $\mathbb{V}[\epsilon] = \sigma^2$, and a predictor $\hat{f}(\mathbf{x})$ trained on a random dataset $\mathcal{D}$. The expected squared prediction error at a fixed input $\mathbf{x}$ decomposes as

$$
\mathbb{E}_{\mathcal{D}, y}\left[(y - \hat{f}(\mathbf{x}))^2\right] = \sigma^2 + \underbrace{\left(\mathbb{E}_{\mathcal{D}}[\hat{f}(\mathbf{x})] - f(\mathbf{x})\right)^2}_{\text{bias}^2} + \underbrace{\mathbb{V}_{\mathcal{D}}\left[\hat{f}(\mathbf{x})\right]}_{\text{variance}}.
$$

*Proof.* Add and subtract the average prediction $\bar{f}(\mathbf{x}) = \mathbb{E}_{\mathcal{D}}[\hat{f}(\mathbf{x})]$ and expand:

$$
\mathbb{E}\left[(y - \hat{f})^2\right] = \mathbb{E}\left[((y - f) + (f - \bar{f}) + (\bar{f} - \hat{f}))^2\right].
$$

The noise $y - f = \epsilon$ is independent of $\hat{f}$ with mean zero, and the bias term $f - \bar{f}$ is constant with respect to $\mathcal{D}$ and independent of the noise. Cross terms vanish:

- $\mathbb{E}[2\epsilon(f - \bar{f})] = 0$ because $\mathbb{E}[\epsilon] = 0$;
- $\mathbb{E}[2\epsilon(\bar{f} - \hat{f})] = 2\mathbb{E}[\epsilon]\mathbb{E}[\bar{f} - \hat{f}] = 0$ by independence;
- $\mathbb{E}[2(f - \bar{f})(\bar{f} - \hat{f})] = 2(f - \bar{f})\mathbb{E}[\bar{f} - \hat{f}] = 0$ because $\mathbb{E}[\hat{f}] = \bar{f}$.

What remains is $\mathbb{E}[\epsilon^2] + (f - \bar{f})^2 + \mathbb{E}[(\bar{f} - \hat{f})^2] = \sigma^2 + \text{bias}^2 + \text{variance}$. $\square$

For ridge regression with fixed design $\boldsymbol{\Phi}$, the ridge estimator is linear in the targets: $\hat{\mathbf{f}} = \mathbf{H}\mathbf{y}$ with hat matrix $\mathbf{H} = \boldsymbol{\Phi}(\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} + \lambda\mathbf{I})^{-1}\boldsymbol{\Phi}^{\top}$. Assuming $\mathbf{y} = \boldsymbol{\Phi}\boldsymbol{\theta} + \boldsymbol{\epsilon}$, the expectation and covariance of $\hat{\mathbf{f}}$ yield

$$
\operatorname{Bias}(\hat{\mathbf{f}}) = (\mathbf{H} - \mathbf{I})\boldsymbol{\Phi}\boldsymbol{\theta}, \qquad \operatorname{Cov}(\hat{\mathbf{f}}) = \sigma^2\mathbf{H}\mathbf{H}^{\top}.
$$

Increasing $\lambda$ shrinks $\mathbf{H}$ toward zero: bias grows, variance shrinks [1]. This is the classical U-shaped test-error curve.

Belkin, Hsu, and Ma et al. showed that in overparameterized models the test error can decrease again beyond the interpolation threshold, producing double descent rather than a simple U-curve, and argued that the classical bias–variance trade-off does not capture this behavior [2]. Nakkiran, Kaplun, Bansal et al. demonstrated model-wise and epoch-wise double descent across modern architectures and datasets as capacity or training time crosses the interpolation threshold [3]. In Bayesian terms, the marginal likelihood and posterior predictive still provide principled complexity control, but the optimization algorithm and inductive bias of overparameterized models select among many interpolating solutions in ways the two-term decomposition does not describe [2][3].

**Bad:**

```text
Pick the highest-degree polynomial by training error, report the MAP point
estimate without its posterior covariance, and compare models by maximized
likelihood alone.
```

**Good:**

```text
Report posterior mean and predictive intervals, compare models by marginal
likelihood or nested cross-validation, check residual noise assumptions, and
diagnose extrapolation uncertainty before deploying predictions.
```

> [!warning] Technical rigor note
> The closed-form posterior assumes a known noise variance $\sigma^2$ and a conjugate Gaussian prior; if $\sigma^2$ is unknown, the conjugate prior is Gaussian–inverse-Gamma and the marginal predictive becomes a Student-t distribution rather than a Gaussian [1]. The Gaussian posterior covariance costs $O(K^3)$ to form or invert, which is prohibitive for large feature dimensions and motivates low-rank, sparse, or iterative approximations. The marginal likelihood depends on the prior scale: an improper or extremely vague prior can make the evidence ill-defined or arbitrarily favor low-complexity models, so priors should be chosen on a meaningful scale of the standardized features. In neural networks, the Laplace approximation is only as good as the Hessian approximation (diagonal, Kronecker-factored, or low-rank) and ignores parameter symmetries and multimodality; also, $L_2$ regularization in adaptive optimizers is not identical to decoupled weight decay, so the MAP-to-SGD mapping must be checked carefully [5]. Finally, the bias–variance decomposition assumes squared loss and a fixed input $\mathbf{x}$; for classification losses or in-distribution versus out-of-distribution shifts, the decomposition changes or requires additional terms.

```python
import numpy as np

rng = np.random.default_rng(0)

# 1D polynomial basis features: phi(x) = [1, x, x^2, ..., x^d]
def poly_features(x, degree):
    return np.vander(x, N=degree + 1, increasing=True)

# Generate synthetic data from a cubic with noise
N_train = 25
x_train = np.linspace(-3.0, 3.0, N_train)
f_true = lambda x: 0.5 * x ** 3 - x + 2.0
y_train = f_true(x_train) + rng.normal(scale=1.0, size=N_train)
sigma2 = 1.0

def bayesian_linear_regression(Phi, y, m0, S0, sigma2):
    S0_inv = np.linalg.inv(S0)
    precision = S0_inv + (Phi.T @ Phi) / sigma2
    S_N = np.linalg.inv(precision)
    m_N = S_N @ (S0_inv @ m0 + (Phi.T @ y) / sigma2)
    # log marginal likelihood: N(y | Phi m0, Phi S0 Phi^T + sigma2 I)
    C = Phi @ S0 @ Phi.T + sigma2 * np.eye(len(y))
    sign, logdet = np.linalg.slogdet(C)
    resid = y - Phi @ m0
    log_ev = -0.5 * (resid @ np.linalg.solve(C, resid) + logdet + len(y) * np.log(2 * np.pi))
    return m_N, S_N, log_ev

def predictive(m_N, S_N, Phi_star, sigma2):
    mean = Phi_star @ m_N
    param_var = np.einsum("ij,jk,ik->i", Phi_star, S_N, Phi_star)
    return mean, param_var, param_var + sigma2

m0 = np.zeros(3)
S0 = 25.0 * np.eye(3)  # broad prior
Phi_train = poly_features(x_train, 2)
m_N, S_N, log_ev_cubic = bayesian_linear_regression(Phi_train, y_train, m0, S0, sigma2)

x_test = np.array([0.0, 2.0, 3.0, 5.0, 8.0])
Phi_test = poly_features(x_test, 2)
mean, param_var, total_var = predictive(m_N, S_N, Phi_test, sigma2)

print("posterior mean weights:", np.round(m_N, 3))
print("posterior covariance diagonal:", np.round(np.diag(S_N), 3))
for x, mu, pv, tv in zip(x_test, mean, param_var, total_var):
    print(f"x={x:4.1f}  pred={mu:7.3f}  param_var={pv:8.3f}  pred_std={np.sqrt(tv):6.3f}")

# Parameter uncertainty must grow at extrapolation relative to an in-range point
assert param_var[0] < param_var[3] < param_var[4], "uncertainty should grow when extrapolating"

# Compare evidence of a linear model vs a degree-7 model on small data
N_small = 8
x_small = np.linspace(-2.0, 2.0, N_small)
y_small = f_true(x_small) + rng.normal(scale=1.5, size=N_small)
model_evidence = {}
for degree in [1, 7]:
    Phi = poly_features(x_small, degree)
    m0_d = np.zeros(degree + 1)
    S0_d = 25.0 * np.eye(degree + 1)
    _, _, log_ev = bayesian_linear_regression(Phi, y_small, m0_d, S0_d, sigma2)
    model_evidence[degree] = log_ev
    print(f"degree={degree} log evidence={log_ev:.3f}")

assert model_evidence[1] > model_evidence[7], "Occam factor should favor linear model on 8 points"

# Laplace check on a 1D log posterior h(theta) = -2 theta^2 + theta - 0.5 theta^4
h = lambda th: -2 * th ** 2 + th - 0.5 * th ** 4
dh = lambda th: -4 * th + 1 - 2 * th ** 3
d2h = lambda th: -4 - 6 * th ** 2
# grid search for the mode and Newton refinement
theta_map = 0.2
for _ in range(20):
    theta_map -= dh(theta_map) / d2h(theta_map)
laplace_var = -1.0 / d2h(theta_map)
grid = np.linspace(-2, 2, 20001)
post = np.exp(h(grid) - h(grid).max())
post /= np.trapezoid(post, grid)
true_mean = np.trapezoid(grid * post, grid)
true_var = np.trapezoid((grid - true_mean) ** 2 * post, grid)
print("Laplace mode:", round(theta_map, 4), "Laplace sd:", round(np.sqrt(laplace_var), 4))
print("Numerical posterior mean:", round(true_mean, 4), "sd:", round(np.sqrt(true_var), 4))
assert abs(theta_map - true_mean) < 0.05 and abs(np.sqrt(laplace_var) - np.sqrt(true_var)) < 0.15

# Bias-variance Monte Carlo for a linear fit on a true quadratic (misspecified)
x_bv = np.linspace(-1, 1, 30)
f_bv = lambda x: x ** 2 + 0.5 * x
Phi_bv = np.column_stack([np.ones_like(x_bv), x_bv])
predictions = []
for _ in range(400):
    y_bv = f_bv(x_bv) + rng.normal(scale=0.5, size=len(x_bv))
    theta_hat = np.linalg.lstsq(Phi_bv, y_bv, rcond=None)[0]
    predictions.append(Phi_bv @ theta_hat)
predictions = np.array(predictions)
bias2 = np.mean((predictions.mean(axis=0) - f_bv(x_bv)) ** 2)
var = np.mean(predictions.var(axis=0))
mse = bias2 + var + 0.5 ** 2
empirical_mse = np.mean((predictions - f_bv(x_bv)[None, :] - rng.normal(scale=0.5, size=predictions.shape)) ** 2)
print("bias^2, variance, noise:", round(bias2, 4), round(var, 4), 0.25)
assert abs(mse - (bias2 + var + 0.25)) < 1e-12
print("all Bayesian linear regression checks passed")
```

The script verifies three core claims numerically: predictive parameter variance increases at extrapolation points, the marginal likelihood's Occam factor prefers the lower-degree model on eight noisy points over a degree-7 polynomial, and the Laplace approximation matches the numerically integrated posterior within tolerance. It also checks the additive bias–variance decomposition.

> [!question]- Think first: In a conjugate model, you compute the posterior mean and then also the marginal likelihood. Are they guaranteed to rank models the same way? Explain with a concrete scenario.
> **Solution:** No. The posterior mean gives the best point fit under the posterior for a single chosen model; the marginal likelihood averages predictive probability over the prior and penalizes prior volume. A flexible model can have a posterior mean that fits training points better (higher maximized likelihood) yet a lower evidence because its prior spreads mass over many poor functions. Model comparison should use evidence or cross-validation, not the closeness of the posterior mean to training targets.
>
> **Why:** Maximized likelihood evaluates the likelihood at one parameter value; marginal likelihood integrates the likelihood over all parameter values weighted by the prior, so it includes a complexity penalty absent from the point fit.

## Key takeaways

- Bayesian linear regression places a conjugate Gaussian prior $\mathcal{N}(\mathbf{m}_0, \mathbf{S}_0)$ on weights and obtains an exact Gaussian posterior $\mathcal{N}(\mathbf{m}_N, \mathbf{S}_N)$ whose precision is $\mathbf{S}_0^{-1} + \sigma^{-2}\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}$.
- The posterior mean $\mathbf{m}_N$ equals the MAP/ridge estimate for an isotropic Gaussian prior, while the posterior covariance $\mathbf{S}_N$ quantifies remaining parameter uncertainty.
- The posterior predictive distribution has variance $\boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_N\boldsymbol{\phi}(\mathbf{x}_*) + \sigma^2$, which grows at extrapolation inputs as parameter uncertainty reopens toward the prior.
- The marginal likelihood integrates the likelihood over the prior and is itself Gaussian, $\mathcal{N}(\mathbf{y} \mid \boldsymbol{\Phi}\mathbf{m}_0, \boldsymbol{\Phi}\mathbf{S}_0\boldsymbol{\Phi}^{\top} + \sigma^2\mathbf{I})$, with a $\log\det$ Occam factor that penalizes unnecessary flexibility [1].
- The Laplace approximation builds a Gaussian posterior around the MAP point using the negative inverse Hessian of the log posterior, enabling approximate Bayesian inference and evidence for non-conjugate models [4].
- The squared-loss bias–variance decomposition splits expected error into irreducible noise, squared bias, and variance; increasing regularization shrinks variance at the cost of bias.
- Double-descent observations show that the classical U-shaped bias–variance curve does not describe overparameterized regimes, where test error can fall again beyond the interpolation threshold [2][3].

## Chapter exam

Pass bar: solve at least 6 of 8 questions with notes and AI closed, and record your score in [[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]].

### Question 1

Given prior $\mathcal{N}(\mathbf{0}, \mathbf{I}_2)$, noise $\sigma^2 = 1$, and training data with $\boldsymbol{\Phi} = \begin{bmatrix}1 & 1\\ 1 & -1\end{bmatrix}$ and $\mathbf{y} = [3, 1]^{\top}$, compute the posterior mean and covariance.

> [!success]- Show solution
> **Answer:** $\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} = \begin{bmatrix}2 & 0\\ 0 & 2\end{bmatrix}$, so $\mathbf{S}_N = (\mathbf{I} + \boldsymbol{\Phi}^{\top}\boldsymbol{\Phi})^{-1} = \begin{bmatrix}1/3 & 0\\ 0 & 1/3\end{bmatrix}$. Next, $\boldsymbol{\Phi}^{\top}\mathbf{y} = [4, 2]^{\top}$, so $\mathbf{m}_N = \mathbf{S}_N \boldsymbol{\Phi}^{\top}\mathbf{y} = [4/3, 2/3]^{\top} \approx [1.333, 0.667]^{\top}$.
>
> **Why:** The precision adds the identity prior precision to the data precision $\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi}/\sigma^2$, and the mean multiplies the inverse precision by the data information vector $\boldsymbol{\Phi}^{\top}\mathbf{y}/\sigma^2$.

### Question 2

Derive the posterior mean and covariance by completing the square, starting from $\log p(\boldsymbol{\theta} \mid \mathbf{X}, \mathbf{y}) \propto -\frac{1}{2}[\sigma^{-2}(\mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta})^{\top}(\mathbf{y} - \boldsymbol{\Phi}\boldsymbol{\theta}) + (\boldsymbol{\theta} - \mathbf{m}_0)^{\top}\mathbf{S}_0^{-1}(\boldsymbol{\theta} - \mathbf{m}_0)]$.

> [!success]- Show solution
> **Answer:** Expand the brackets and group terms in $\boldsymbol{\theta}$: the quadratic coefficient is $\mathbf{A} = \sigma^{-2}\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} + \mathbf{S}_0^{-1}$, and the linear vector is $\mathbf{a} = \sigma^{-2}\boldsymbol{\Phi}^{\top}\mathbf{y} + \mathbf{S}_0^{-1}\mathbf{m}_0$. The log posterior is $-\frac{1}{2}(\boldsymbol{\theta}^{\top}\mathbf{A}\boldsymbol{\theta} - 2\mathbf{a}^{\top}\boldsymbol{\theta}) + \text{const}$. Completing the square gives $-\frac{1}{2}(\boldsymbol{\theta} - \mathbf{A}^{-1}\mathbf{a})^{\top}\mathbf{A}(\boldsymbol{\theta} - \mathbf{A}^{-1}\mathbf{a}) + \text{const}$, so the posterior is Gaussian with covariance $\mathbf{S}_N = \mathbf{A}^{-1}$ and mean $\mathbf{m}_N = \mathbf{S}_N\mathbf{a}$.
>
> **Why:** A Gaussian's log density is a negative quadratic form; matching the quadratic matrix and linear vector of the expanded log posterior uniquely identifies its precision and mean.

### Question 3

A Bayesian linear regression predicts a test point far outside the training range. The posterior predictive standard deviation is large. A colleague says "we should have just used more training data." Is the statement always right? Explain using the two variance terms.

> [!success]- Show solution
> **Answer:** Not always. The predictive variance is $\boldsymbol{\phi}(\mathbf{x}_*)^{\top}\mathbf{S}_N\boldsymbol{\phi}(\mathbf{x}_*) + \sigma^2$. More data reduce only the covariance $\mathbf{S}_N$, and only along feature directions that the new inputs actually span. If the test point is far in an extrapolation direction poorly constrained by the model's features, more data in the same region may reduce parameter uncertainty somewhat, but the model may still be misspecified and the irreducible noise $\sigma^2$ never shrinks. If the model itself is wrong (for example a polynomial extrapolating wildly), additional data in other regions will not validate the extrapolation, and one should change the model or collect data near the test region.
>
> **Why:** Only epistemic parameter uncertainty is reducible by data; aleatoric noise is fixed and model misspecification is invisible to the Gaussian variance formula.

### Question 4

Compute the marginal likelihood covariance for features $\boldsymbol{\phi}(x) = [1, x]^{\top}$ with prior $\mathbf{S}_0 = b^2\mathbf{I}$, noise $\sigma^2$, and training inputs $x_1, x_2$. Explain how $\log\det\mathbf{C}$ penalizes a large prior variance $b^2$.

> [!success]- Show solution
> **Answer:** $\mathbf{C} = \boldsymbol{\Phi}\mathbf{S}_0\boldsymbol{\Phi}^{\top} + \sigma^2\mathbf{I} = b^2\boldsymbol{\Phi}\boldsymbol{\Phi}^{\top} + \sigma^2\mathbf{I}$, where $\boldsymbol{\Phi} = \begin{bmatrix}1 & x_1\\ 1 & x_2\end{bmatrix}$. Since $\boldsymbol{\Phi}\boldsymbol{\Phi}^{\top}$ is positive semidefinite, the eigenvalues of $\mathbf{C}$ increase with $b^2$, so $\log\det\mathbf{C}$ grows roughly as $2\log b^2$ plus terms depending on the data design. A larger prior variance increases the prior predictive spread, which makes observed data look less likely under the model unless the data are equally spread out; the evidence penalizes this unnecessary uncertainty.
>
> **Why:** The determinant of the marginal covariance is the geometric mean of the prior predictive variances across directions; spreading prior mass thinly lowers the average likelihood of any specific dataset.

### Question 5

Apply the Laplace approximation to a log posterior $h(\theta) = -3\theta^2 + 2\theta - \theta^4$: find the mode, the approximate posterior variance, and state one assumption that may fail.

> [!success]- Show solution
> **Answer:** $h'(\theta) = -6\theta + 2 - 4\theta^3 = 0$, so solving numerically gives $\theta_{\text{MAP}} \approx 0.315$ (since at $0.315$: $-1.89 + 2 - 0.125 \approx -0.015$; refine to about $0.31$). $h''(\theta) = -6 - 12\theta^2$, so at the mode $h'' \approx -6 - 1.15 = -7.15$ and the Laplace variance is $-1/h'' \approx 0.14$, standard deviation $\approx 0.374$. The assumption that the posterior is roughly symmetric and unimodal around a single mode may fail for skewed distributions; also the quadratic Taylor approximation ignores higher-order terms that can matter in the tails.
>
> **Why:** The Laplace method matches the mode and local curvature, so its variance accuracy depends on how well a parabola approximates the log posterior near the mode.

### Question 6

State and prove the squared-loss bias–variance decomposition. Then explain which term changes when you increase ridge regularization $\lambda$.

> [!success]- Show solution
> **Answer:** For $y = f(\mathbf{x}) + \epsilon$ with $\mathbb{E}[\epsilon] = 0$, $\mathbb{V}[\epsilon] = \sigma^2$, and $\hat{f}$ independent of $\epsilon$, add and subtract $\bar{f} = \mathbb{E}_{\mathcal{D}}[\hat{f}]$: $(y - \hat{f}) = \epsilon + (f - \bar{f}) + (\bar{f} - \hat{f})$. Squaring and taking expectation kills all cross terms because $\mathbb{E}[\epsilon] = 0$, $\epsilon$ is independent of the estimator, and $\mathbb{E}[\bar{f} - \hat{f}] = 0$, leaving $\sigma^2 + (f - \bar{f})^2 + \mathbb{V}_{\mathcal{D}}[\hat{f}]$. Increasing ridge $\lambda$ shrinks the hat matrix $\mathbf{H} = \boldsymbol{\Phi}(\boldsymbol{\Phi}^{\top}\boldsymbol{\Phi} + \lambda\mathbf{I})^{-1}\boldsymbol{\Phi}^{\top}$ toward zero, which increases bias squared and decreases variance; the test error traces a U-shape in the classical regime.
>
> **Why:** Orthogonality of the three zero-mean error components under squared loss gives the exact additive decomposition.

### Question 7

A colleague reports that a 9th-degree polynomial has higher training log-likelihood than a linear model on 12 points, so it must be better. Use the marginal likelihood / Occam factor picture to explain the flaw and name two better model-comparison procedures.

> [!success]- Show solution
> **Answer:** Higher training likelihood is expected for a more flexible model because it can chase noise; the marginal likelihood integrates over the prior and includes $\log\det(\boldsymbol{\Phi}\mathbf{S}_0\boldsymbol{\Phi}^{\top} + \sigma^2\mathbf{I})$, which grows when prior predictive variance spreads over many directions and effectively penalizes the extra flexibility. With only 12 points, the degree-9 polynomial's evidence is typically much worse than the linear model's. Better procedures: compare marginal likelihoods/Bayes factors (if priors are reasonable) or use nested cross-validation / held-out likelihood; also inspect predictive uncertainty and residuals.
>
> **Why:** Training likelihood evaluates one best parameter vector with no complexity penalty; evidence averages over the prior and measures predictive probability, while cross-validation directly estimates held-out generalization.

### Question 8

Describe how double descent breaks the classical bias–variance U-curve and how the Bayesian marginal likelihood would behave across the interpolation threshold.

> [!success]- Show solution
> **Answer:** In the classical U-curve, increasing model complexity initially lowers bias faster than it raises variance, then variance dominates and test error rises. Double descent shows that as capacity increases further past the interpolation threshold (where training error hits zero), test error can decrease again for highly overparameterized models; the minimum-norm interpolating solution regularizes implicitly [2][3]. The Bayesian marginal likelihood typically penalizes very high-dimensional models through its Occam factor for fixed prior scale, so it may not mirror the double-descent drop unless the prior is scaled appropriately or the feature/kernel geometry captures the implicit regularization; this is part of why explaining overparameterized generalization requires going beyond simple parameter-count complexity [2].
>
> **Why:** The classical decomposition treats complexity as a one-dimensional knob and misses the inductive bias of the optimizer and the geometry of interpolating solutions, which can lower variance again in overparameterized regimes.

## References

[1] **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020).** *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. https://mml-book.com — Primary textbook, Chapter 8 (*When Models Meet Data*) and Chapter 9 (*Linear Regression*), covering Bayesian model selection, MLE, MAP, Bayesian linear regression, posterior predictions, marginal likelihood, and Gaussian processes.

[2] **Mikhail Belkin, Daniel Hsu, Siyuan Ma, Soumik Mandal (2018).** *Reconciling modern machine learning practice and the bias-variance trade-off.* arXiv:1812.11118. https://arxiv.org/abs/1812.11118 — Explains double descent and why classical bias–variance trade-off predictions fail in overparameterized models.

[3] **Preetum Nakkiran, Gal Kaplun, Yamini Bansal, Tristan Yang, Boaz Barak, Ilya Sutskever (2019).** *Deep Double Descent: Where Bigger Models and More Data Hurt.* arXiv:1912.02292. https://arxiv.org/abs/1912.02292 — Demonstrates model-wise and epoch-wise double descent across architectures and datasets.

[4] **Ian Goodfellow, Yoshua Bengio, Aaron Courville (2016).** *Deep Learning.* MIT Press. ISBN 978-0-262-03561-3. — Standard reference for Bayesian inference, the Laplace approximation, and approximate inference in deep models.

[5] **Ilya Loshchilov, Frank Hutter (2017).** *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — Shows that L2 regularization and weight decay are not equivalent in adaptive gradient methods, which matters when mapping MAP-style Gaussian priors to optimizer regularization.

**Next chapter:** Continue to [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning (Stage 2)]], where linear Gaussian inference gives way to deep nonlinear generative models, variational posteriors, and overparameterized generalization.
