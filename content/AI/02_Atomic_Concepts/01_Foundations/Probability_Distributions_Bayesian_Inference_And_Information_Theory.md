---
type: concept
domain: AI
level: foundations
status: consolidated
sources:
  - "Deisenroth, M. P., Faisal, A. A., Ong, C. S. (2020). Mathematics for Machine Learning. Cambridge University Press, chapters 6, 8, 11."
  - "Prince, S. J. D. (2023/2026). Understanding Deep Learning. MIT Press, chapter 5."
  - "Shannon, C. E. (1948). A Mathematical Theory of Communication. Bell System Technical Journal, 27(3), 379–423."
  - "Dempster, A. P., Laird, N. M., Rubin, D. B. (1977). Maximum Likelihood from Incomplete Data via the EM Algorithm. Journal of the Royal Statistical Society: Series B, 39(1), 1–38."
related:
  - "[[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables|02 — Probability distributions and change of variables]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood|02 — Loss functions and maximum likelihood]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
tags:
  - ai
  - probability
  - bayesian-inference
  - information-theory
  - em-algorithm
  - atomic-concept
created: 2026-12-24
updated: 2026-12-24
---

# Probability, distributions, Bayesian inference, and information theory

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning]] · Group: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for machine learning]]

> [!abstract] Abstract
> Probabilistic modeling supplies the language that connects data, uncertainty, and learning objectives: a probability space defines random variables, Bayes' rule inverts a generative model into a posterior, and the exponential family unifies the Gaussian, Bernoulli, and categorical distributions used throughout machine learning [1][2]. Parameter estimation splits into maximum likelihood (MLE), maximum a posteriori (MAP), and full Bayesian posterior prediction, while latent-variable models such as Gaussian mixtures require the expectation–maximization (EM) algorithm to maximize an intractable marginal likelihood by iterating over a tractable surrogate [3]. Information theory completes the toolkit: Shannon entropy measures uncertainty, cross-entropy is the expected code length under a mismatched model, and KL divergence quantifies the directed cost of substituting one distribution for another, grounding modern loss functions and variational inference [4]. This note gives the formal definitions, worked examples, and implementation patterns needed to reason about every downstream probabilistic method in machine learning.

**In one sentence:** Probability encodes uncertainty over data and parameters, Bayes' rule updates beliefs, and information-theoretic divergences turn those beliefs into trainable loss functions.

**If you remember only one thing:** Every standard loss (least squares, cross-entropy, KL) is a negative log-likelihood or divergence under a specific distribution; matching the distribution to the data domain is the modeling decision that matters.

> [!info] New to probabilistic machine learning?
> Imagine a weather forecaster who gives you not one number but a distribution: "70% chance of rain." Bayes' rule is the arithmetic of updating that forecast when you see dark clouds; information theory measures how surprised you should be by the outcome; and EM is the strategy of guessing the hidden causes (is that dark cloud a storm or just fog?) and refining the guess until it stabilizes.

```mermaid
flowchart LR
    A["Data x"] --> B["Likelihood p(x | theta)"]
    P["Prior p(theta)"] --> C["Bayes rule: posterior p(theta | x)"]
    B --> C
    C --> D["MAP estimate argmax p(theta | x)"]
    C --> E["Posterior predictive p(x* | x)"]
    B --> F["MLE argmax p(x | theta)"]
    D --> G["Gradient training with regularizer"]
    F --> H["Negative log-likelihood loss"]
    H --> I["Cross-entropy and KL divergence"]
```

*Figure 1: The probabilistic inference pipeline. A likelihood links data to parameters, a prior regularizes or encodes belief, Bayes' rule yields the posterior, and the negative log-likelihood becomes the training objective whose expected value decomposes into entropy, cross-entropy, and KL divergence.*

## 1. Probability spaces and Bayes' rule

A probability space is a triple $(\Omega, \mathcal{F}, \Pr)$ where $\Omega$ is the sample space of outcomes, $\mathcal{F}$ is a sigma-algebra of measurable events, and $\Pr: \mathcal{F} \to [0, 1]$ is a normalized countably additive measure with $\Pr(\Omega) = 1$. A random variable $X: \Omega \to \mathcal{X}$ is a measurable function, and for continuous variables the distribution is described by a probability density $p(x)$ such that $\Pr(X \in A) = \int_A p(x)\,dx$.

> [!note] Formal definition — conditional probability and Bayes' rule
> For events $A, B$ with $\Pr(B) > 0$, the conditional probability is $\Pr(A \mid B) = \Pr(A \cap B) / \Pr(B)$. For continuous random variables with densities, Bayes' rule states
>
> $$p(\theta \mid x) = \frac{p(x \mid \theta)\,p(\theta)}{p(x)}, \qquad p(x) = \int p(x \mid \theta)\,p(\theta)\,d\theta.$$
>
> Here $p(\theta)$ is the **prior**, $p(x \mid \theta)$ is the **likelihood** viewed as a function of $\theta$, $p(\theta \mid x)$ is the **posterior**, and $p(x)$ is the **evidence** or marginal likelihood.

A classic worked example fixes the intuition. Suppose a disease has prevalence $p(D) = 0.01$, a test has sensitivity $p(+ \mid D) = 0.95$ and false-positive rate $p(+ \mid \neg D) = 0.05$. Then the evidence is $p(+) = 0.95 \times 0.01 + 0.05 \times 0.99 = 0.059$, so the posterior is $p(D \mid +) = 0.0095 / 0.059 \approx 0.161$. Even with a positive test, the probability of disease is only 16.1% because the base rate is low. This base-rate effect is the single most common source of confusion in probabilistic reasoning and in imbalanced classification.

Independence and conditional independence control model complexity. Random variables $X$ and $Y$ are independent, written $X \perp Y$, when $p(x, y) = p(x)p(y)$ for all values; they are conditionally independent given $Z$ when $p(x, y \mid z) = p(x \mid z)\,p(y \mid z)$. Naive Bayes, hidden Markov models, and Bayesian networks all exploit conditional independence to factor a high-dimensional joint distribution into small local factors, making both inference and parameter estimation tractable.

The law of total probability and the chain rule are the two algebraic tools used constantly:
$$p(x) = \int p(x \mid y)\,p(y)\,dy, \qquad p(x_1, \ldots, x_n) = \prod_{i=1}^{n} p(x_i \mid x_1, \ldots, x_{i-1}).$$
Legends: $x$ is an observed variable, $y$ is a latent or auxiliary variable integrated out, and the product form follows by repeated application of the definition of conditional probability. Autoregressive language models are a direct application of the chain rule, predicting each token conditioned on all previous tokens [6].

## 2. Multivariate Gaussians, conjugacy, and the exponential family

The multivariate Gaussian is the workhorse distribution of continuous modeling because it is closed under linear transformations and conditioning, and its marginal and conditional distributions remain Gaussian. For $x \in \mathbb{R}^D$ with mean $\mu \in \mathbb{R}^D$ and covariance $\Sigma \in \mathbb{R}^{D \times D}$ positive definite,
$$\mathcal{N}(x \mid \mu, \Sigma) = \frac{1}{(2\pi)^{D/2} |\Sigma|^{1/2}} \exp\!\left(-\tfrac{1}{2}(x - \mu)^\top \Sigma^{-1}(x - \mu)\right).$$
Legends: $\mu$ is the center of mass, $\Sigma$ captures variance along each axis and correlation between axes, and $|\Sigma|$ denotes the determinant. The quadratic form in the exponent is the squared Mahalanobis distance.

Partition $x = [x_a, x_b]^\top$ with corresponding mean blocks and covariance blocks $\Sigma_{aa}, \Sigma_{ab}, \Sigma_{ba}, \Sigma_{bb}$. Then the marginal is $p(x_a) = \mathcal{N}(x_a \mid \mu_a, \Sigma_{aa})$ and the conditional is
$$p(x_a \mid x_b) = \mathcal{N}\!\left(x_a \mid \mu_a + \Sigma_{ab}\Sigma_{bb}^{-1}(x_b - \mu_b),\; \Sigma_{aa} - \Sigma_{ab}\Sigma_{bb}^{-1}\Sigma_{ba}\right).$$
Legends: $\Sigma_{ab}\Sigma_{bb}^{-1}$ is the regression gain matrix, and the conditional covariance is the Schur complement of $\Sigma_{bb}$ in $\Sigma$. Gaussian process regression, Kalman filtering, and linear-Gaussian latent variable models all reduce to this formula.

> [!note] Formal definition — conjugate prior
> A prior family $p(\theta \mid \eta)$ is **conjugate** to a likelihood $p(x \mid \theta)$ if the posterior $p(\theta \mid x)$ belongs to the same family as the prior, with updated hyperparameters. Conjugacy makes Bayesian updating closed-form and is equivalent to multiplying an exponential-family likelihood by an exponential-family prior with matching sufficient statistics.

For the Bernoulli likelihood with a Beta prior, $\theta \sim \mathrm{Beta}(\alpha, \beta)$ and $x_i \in \{0, 1\}$ with $k = \sum_i x_i$ successes out of $n$ trials gives $\theta \mid x \sim \mathrm{Beta}(\alpha + k, \beta + n - k)$. For example, a $\mathrm{Beta}(1, 1)$ uniform prior with 7 successes and 3 failures yields $\mathrm{Beta}(8, 4)$ with posterior mean $8/12 \approx 0.667$. For the Gaussian likelihood with known variance, a Gaussian prior on the mean yields a Gaussian posterior whose precision is the sum of prior precision and data precision:
$$\tau_{\text{post}} = \tau_0 + \frac{n}{\sigma^2}, \qquad \mu_{\text{post}} = \frac{\tau_0 \mu_0 + (n/\sigma^2)\bar{x}}{\tau_{\text{post}}}.$$
Legends: $\tau_0 = 1/\sigma_0^2$ is the prior precision, $\sigma^2$ is the observation variance, and $\bar{x}$ is the sample mean. The posterior mean is a precision-weighted average of prior mean and data mean, which is exactly ridge regression in disguise.

The **exponential family** unifies these cases. A distribution is in the exponential family if
$$p(x \mid \eta) = h(x) \exp\!\left(\eta^\top T(x) - A(\eta)\right),$$
where $\eta$ is the natural parameter, $T(x)$ is the vector of sufficient statistics, $h(x)$ is the base measure, and $A(\eta) = \log \int h(x)\exp(\eta^\top T(x))\,dx$ is the log-partition function. Legends: sufficient statistics summarize all information in the sample about $\eta$; $A(\eta)$ is convex and its gradient equals the expectation of $T(x)$. The Bernoulli, categorical, Poisson, exponential, and Gaussian distributions are all members, which is why generalized linear models share one fitting algorithm and why softmax is the natural link for categorical outputs [2].

> [!question]- Think first: Why is the Beta–Bernoulli posterior computed by simply adding successes and failures to the prior counts?
> **Solution:** The Bernoulli likelihood is $\theta^k (1-\theta)^{n-k}$ and the Beta prior is proportional to $\theta^{\alpha-1}(1-\theta)^{\beta-1}$; multiplying them gives $\theta^{k+\alpha-1}(1-\theta)^{n-k+\beta-1}$, which is again a Beta density with parameters $\alpha + k$ and $\beta + n - k$. The prior acts as pseudo-counts, and this closed-form update is exactly what conjugacy buys.

## 3. Change of variables and the Jacobian determinant

When a continuous random variable is transformed by a differentiable bijection $y = f(x)$, probability mass must be preserved, not density values. Integrating over a small region gives the change-of-variables formula
$$p_Y(y) = p_X(f^{-1}(y)) \left|\det \frac{\partial f^{-1}(y)}{\partial y}\right| = \frac{p_X(x)}{\left|\det J_f(x)\right|}, \qquad x = f^{-1}(y).$$
Legends: $J_f(x) = \partial f(x)/\partial x$ is the Jacobian matrix of partial derivatives, and its absolute determinant measures the local volume expansion or contraction of the map. In one dimension this reduces to $p_Y(y) = p_X(x)\,|dx/dy|$.

A worked example shows the trap. If $X \sim \mathrm{Uniform}(0, 1)$ and $Y = -\ln X$, then $x = e^{-y}$ and $|dx/dy| = e^{-y}$, so $p_Y(y) = e^{-y}$ for $y > 0$, an exponential distribution. A common error is to write $p_Y(y) = p_X(e^{-y}) = 1$, which integrates to infinity and is not a valid density. The Jacobian factor carries the entire volume correction.

Multivariate transformations appear in normalizing flows, where a flexible bijection maps a simple base density to a complex data density [7]. For a composition $x = f_K \circ \cdots \circ f_1(z)$, the log density is
$$\log p_X(x) = \log p_Z(z) - \sum_{k=1}^{K} \log \left|\det J_{f_k}(z_{k-1})\right|,$$
where $z_0 = z$ and $z_K = x$. Legends: each term is the log absolute determinant of one coupling or affine layer, and the total cost of evaluating a flow density is the cost of inverting the layers plus their determinants. Triangular or coupling Jacobians are chosen so the determinant is $O(D)$ instead of $O(D^3)$.

The same formula underlies variational inference and the reparameterization trick. Sampling $z \sim q_\phi(z \mid x)$ can be written as $z = g_\phi(\epsilon, x)$ with $\epsilon \sim p(\epsilon)$ fixed; then expectations over $q_\phi$ become expectations over $\epsilon$, and gradients pass through $g_\phi$ without differentiating a density. This is the mechanism that makes stochastic variational inference and VAEs trainable with standard backpropagation [5].

## 4. Estimation: MLE, MAP, and posterior predictive

Given data $\mathcal{D} = \{x_i\}_{i=1}^n$, the three principal estimators differ in what they treat as random:

$$\hat{\theta}_{\text{MLE}} = \arg\max_\theta \sum_{i=1}^n \log p(x_i \mid \theta), \qquad \hat{\theta}_{\text{MAP}} = \arg\max_\theta \left[\sum_{i=1}^n \log p(x_i \mid \theta) + \log p(\theta)\right],$$
$$p(x_* \mid \mathcal{D}) = \int p(x_* \mid \theta)\,p(\theta \mid \mathcal{D})\,d\theta.$$
Legends: MLE uses only the likelihood, MAP adds a log-prior penalty that acts as regularization, and the Bayesian posterior predictive averages predictions over all plausible parameters weighted by the posterior. Under a Gaussian prior $\theta \sim \mathcal{N}(0, \tau^2 I)$, MAP equals L2-penalized MLE with penalty $\lambda = 1/\tau^2$; under a Laplace prior, MAP equals L1-penalized estimation.

A numerical comparison makes the difference concrete. Estimate a Bernoulli parameter from 3 successes in 10 trials. The MLE is $\hat{\theta} = 0.3$, which assigns probability zero to tails and is poorly calibrated for small samples. With a uniform $\mathrm{Beta}(1, 1)$ prior, the MAP is $3/10 = 0.3$ too, but with a $\mathrm{Beta}(2, 2)$ prior the posterior is $\mathrm{Beta}(5, 9)$, the MAP is $(5-1)/(5+9-2) = 4/12 \approx 0.333$, and the posterior mean is $5/14 \approx 0.357$. The posterior predictive for the next observation is
$$p(x_* = 1 \mid \mathcal{D}) = \int \theta\,p(\theta \mid \mathcal{D})\,d\theta = \mathbb{E}[\theta \mid \mathcal{D}] = \frac{\alpha + k}{\alpha + \beta + n}.$$
Legends: the integral collapses to the posterior mean for a Bernoulli draw, and the result is Laplace's rule of succession with pseudo-counts $\alpha, \beta$.

> [!warning] Production / technical rigor note
> MLE and MAP return a single point, so they hide parameter uncertainty. For small data, safety-critical decisions, or model-based active learning, use the posterior predictive or at least a Laplace approximation around the MAP. Also note that MAP is not invariant to reparameterization: a MAP estimate of $\theta$ differs from the transformed MAP of $\phi = g(\theta)$ unless $g$ has constant Jacobian, whereas the full posterior transforms correctly by the change-of-variables rule in Section 3.

## 5. Latent variable models: Gaussian mixtures and EM

A Gaussian mixture model (GMM) represents a multimodal density as a weighted sum of $K$ Gaussians:
$$p(x \mid \theta) = \sum_{k=1}^{K} \pi_k\,\mathcal{N}(x \mid \mu_k, \Sigma_k), \qquad \sum_{k=1}^{K} \pi_k = 1,\; \pi_k \ge 0.$$
Legends: $\pi_k$ is the mixing weight of component $k$, and $\mu_k, \Sigma_k$ are its mean and covariance; $\theta = \{\pi_k, \mu_k, \Sigma_k\}_{k=1}^K$ collects all parameters. The log-likelihood $\sum_i \log \sum_k \pi_k \mathcal{N}(x_i \mid \mu_k, \Sigma_k)$ has a log of a sum and no closed-form maximizer.

The EM algorithm introduces a latent indicator $z_i \in \{1, \ldots, K\}$ indicating which component generated $x_i$ [3]. Its two steps are:

- **E-step:** compute responsibilities $r_{ik} = p(z_i = k \mid x_i, \theta^{(t)}) = \pi_k \mathcal{N}(x_i \mid \mu_k, \Sigma_k) / \sum_{j} \pi_j \mathcal{N}(x_i \mid \mu_j, \Sigma_j)$.
- **M-step:** update $\pi_k = \frac{1}{n}\sum_i r_{ik}$, $\mu_k = \frac{\sum_i r_{ik} x_i}{\sum_i r_{ik}}$, and $\Sigma_k = \frac{\sum_i r_{ik}(x_i - \mu_k)(x_i - \mu_k)^\top}{\sum_i r_{ik}}$.

Each iteration maximizes a lower bound on the log-likelihood, the evidence lower bound (ELBO):
$$\log p(x \mid \theta) \ge \mathcal{L}(q, \theta) = \mathbb{E}_{q(z)}\left[\log p(x, z \mid \theta) - \log q(z)\right] = \log p(x \mid \theta) - \mathrm{KL}(q(z) \,\|\, p(z \mid x, \theta)).$$
Legends: $q(z)$ is any distribution over latent variables, $p(x, z \mid \theta) = p(x \mid z, \theta)p(z)$ is the complete-data likelihood, and the KL term is nonnegative, proving the bound. The E-step sets $q(z) = p(z \mid x, \theta)$, making the bound tight; the M-step increases the bound by maximizing the expected complete-data log-likelihood. This is why EM never decreases the observed log-likelihood and converges to a local optimum.

A small numeric pass with $K = 2$ and one-dimensional points $x = \{0, 4\}$ initialized at $\mu_1 = 0, \mu_2 = 1$ with equal unit variances and weights shows the idea. The responsibilities for $x = 0$ are $r_{1,1} = \mathcal{N}(0 \mid 0,1) / (\mathcal{N}(0\mid 0,1) + \mathcal{N}(0\mid 1,1)) = 0.399 / (0.399 + 0.242) \approx 0.622$ and $r_{1,2} \approx 0.378$. For $x = 4$ the Gaussian factors are $0.000134$ and $0.00443$, giving responsibilities of about $0.029$ and $0.971$. The M-step then pulls $\mu_1$ toward $0$ and $\mu_2$ toward $4$; repeated iterations converge to means near 0 and 4. In practice, because EM can converge slowly and to boundary solutions, initialize multiple times, floor covariance eigenvalues at $\epsilon$, and compare against the EM ELBO.

```python
import torch

def gmm_em(X: torch.Tensor, K: int, iters: int = 50, eps: float = 1e-6):
    """X: [N, D]; returns weights [K], means [K, D], covariances [K, D, D]."""
    N, D = X.shape
    means = X[torch.randperm(N)[:K]].clone()
    covs = torch.stack([torch.eye(D) * (0.1 + X.var(0).mean().item()) for _ in range(K)])
    weights = torch.full((K,), 1.0 / K)

    def log_prob(x, mu, cov):
        inv = torch.linalg.inv(cov + eps * torch.eye(D))
        diff = x - mu
        quad = (diff @ inv * diff).sum(-1)
        log_det = torch.logdet(cov + eps * torch.eye(D))
        return -0.5 * (D * torch.log(torch.tensor(2 * torch.pi)) + log_det + quad)

    for _ in range(iters):
        # E-step: log N(x_i | mu_k, Sigma_k) + log pi_k
        logits = torch.stack([
            torch.log(weights[k] + eps) + log_prob(X, means[k], covs[k])
            for k in range(K)
        ], dim=1)                                    # [N, K]
        resp = torch.softmax(logits, dim=1)
        nk = resp.sum(0) + eps                       # [K]

        # M-step
        weights = nk / nk.sum()
        means = (resp.T @ X) / nk[:, None]           # [K, D]
        for k in range(K):
            diff = X - means[k]
            covs[k] = (diff.T @ (diff * resp[:, k:k+1])) / nk[k]
            covs[k] += eps * torch.eye(D)            # numerical floor
    return weights, means, covs
```

The code mirrors the math: the log-sum-exp is handled by `softmax`, the covariance is floored with `eps` to preserve positive definiteness, and the returned parameters can be scored with the same Gaussian log density. In modern deep learning, the same EM/ELBO identity reappears in variational autoencoders, where an amortized encoder network approximates $q_\phi(z \mid x)$ and a decoder network represents $p_\theta(x \mid z)$ [5].

> [!question]- Think first: Why does EM's E-step use the posterior over latent components rather than a hard assignment to the nearest mean?
> **Solution:** A hard assignment maximizes a different objective and ignores uncertainty; the soft responsibilities $r_{ik}$ are exactly the posterior $p(z_i = k \mid x_i, \theta)$, which makes the ELBO tight and guarantees the monotone increase of the observed log-likelihood. Hard k-means is the limit of EM with shared spherical covariance and zero temperature, and it can oscillate where soft EM converges.

## 6. Information theory: entropy, cross-entropy, and KL divergence

For a discrete random variable $X$ with distribution $p$, Shannon entropy is
$$H(p) = -\sum_{x} p(x) \log p(x) = \mathbb{E}_{X \sim p}[-\log p(X)],$$
measured in bits when the logarithm is base 2 and in nats when base $e$ [4]. Legends: $p(x)$ is the probability of outcome $x$, and the convention $0 \log 0 = 0$ applies. Entropy is the average surprisingness of samples, equivalently the expected number of bits needed to encode outcomes under the ideal code for $p$.

For two distributions $p$ and $q$ on the same support, the cross-entropy and Kullback–Leibler divergence are
$$H(p, q) = -\sum_x p(x)\log q(x), \qquad \mathrm{KL}(p \,\|\, q) = \sum_x p(x)\log \frac{p(x)}{q(x)} = H(p, q) - H(p).$$
Legends: $p$ is the true or empirical distribution, $q$ is the model distribution, and cross-entropy is the expected code length when encoding samples of $p$ with a code optimized for $q$. KL is nonnegative by Gibbs' inequality, equals zero if and only if $p = q$ almost everywhere, and is asymmetric: $\mathrm{KL}(p \,\|\, q) \ne \mathrm{KL}(q \,\|\, p)$ in general.

A worked example uses $p = (0.5, 0.5)$ and $q = (0.9, 0.1)$ with base-2 logs. Then $H(p) = 1$ bit. Since $-\log_2 0.9 = 0.152$ and $-\log_2 0.1 = 3.322$, the cross-entropy is $H(p, q) = 0.5(0.152) + 0.5(3.322) = 1.737$ bits, and $\mathrm{KL}(p \,\|\, q) = 1.737 - 1 = 0.737$ bits. The reversed divergence is $\mathrm{KL}(q \,\|\, p) = 0.9\log_2(0.9/0.5) + 0.1\log_2(0.1/0.5) = 0.9(0.848) + 0.1(-2.322) = 0.531$ bits, illustrating asymmetry.

In supervised learning with empirical distribution $\hat{p}$ over classes and model softmax $q_\theta$, minimizing cross-entropy over the dataset is exactly minimizing $\mathrm{KL}(\hat{p} \,\|\, q_\theta)$ because $H(\hat{p})$ does not depend on $\theta$:
$$\mathcal{L}(\theta) = -\frac{1}{n}\sum_{i=1}^n \sum_{c=1}^C y_{ic} \log q_\theta(c \mid x_i) = H(\hat{p}, q_\theta).$$
Legends: $y_{ic}$ is the one-hot target for example $i$ and class $c$, and $q_\theta(c \mid x_i)$ is the predicted probability. Optimizing this loss makes the model distribution approach the empirical distribution in KL, which is why cross-entropy is the default classification objective and why label smoothing is equivalent to mixing the target with a uniform distribution.

> [!question]- Think first: Why is the KL divergence not a metric even though it feels like a distance?
> **Solution:** It is nonnegative and zero only when the distributions coincide, but it is asymmetric and does not satisfy the triangle inequality. Forward KL $\mathrm{KL}(p \,\|\, q)$ penalizes $q$ for assigning near-zero mass where $p$ has mass (zero-avoiding), while reverse KL $\mathrm{KL}(q \,\|\, p)$ penalizes mass where $p$ has none (mode-seeking), which explains why the direction of KL changes whether a variational approximation covers or locks onto a mode.

## 7. Comparative map, traps, and troubleshooting

*Table 1: Probabilistic estimators and information-theoretic objectives compared.*

| Method / quantity | Objective or definition | What it returns | Regularization / behavior | Canonical use |
|---|---|---|---|---|
| MLE | $\arg\max_\theta \sum_i \log p(x_i \mid \theta)$ | Point estimate | None; overfits small samples | Standard neural network training |
| MAP | $\arg\max_\theta \log p(\mathcal{D} \mid \theta) + \log p(\theta)$ | Point estimate | Prior acts as explicit penalty | Ridge, Lasso, Bayesian regularization |
| Bayesian posterior predictive | $\int p(x_* \mid \theta)p(\theta \mid \mathcal{D})\,d\theta$ | Predictive distribution | Captures parameter uncertainty | Gaussian processes, Bayesian optimization |
| EM | Alternate tight ELBO over $q$ and $\theta$ | Local MLE of latent-variable model | Monotone but local convergence | GMMs, HMMs, mixture density networks |
| Cross-entropy $H(p, q)$ | $-\sum_x p(x)\log q(x)$ | Scalar loss | Equals $H(p) + \mathrm{KL}(p \,\|\, q)$ | Classification, language modeling |
| KL divergence $\mathrm{KL}(p \,\|\, q)$ | $\sum_x p(x)\log \frac{p(x)}{q(x)}$ | Scalar divergence | Asymmetric, nonnegative | Variational inference, distillation, RL penalties |

Several traps recur in practice. First, confusing densities with probabilities: a continuous density can exceed 1, and only integrals over sets are probabilities. Second, forgetting the Jacobian in change of variables, which silently produces an unnormalized density. Third, mixing log bases: cross-entropy in nats and in bits differ by a factor of $\ln 2$, and PyTorch's `CrossEntropyLoss` uses natural log while many information-theory formulas use base 2. Fourth, numerical underflow in likelihood products: always compute log-likelihoods with log-sum-exp. Fifth, in EM, singular or collapsing covariance components: floor covariance eigenvalues and consider initialization from k-means.

> [!warning] Production / technical rigor note
> `torch.nn.CrossEntropyLoss` expects raw logits, not probabilities, and applies log-softmax internally. Passing softmax outputs into it computes a second softmax and destroys gradients. Similarly, `torch.distributions.Normal.log_prob` already includes the Gaussian normalization constant; summing a separate log-det term double-counts it.

Bad: computing a likelihood product $\prod_i p(x_i \mid \theta)$ directly and then taking $\log$, which underflows to zero for more than a few hundred examples.

Good: computing $\sum_i \log p(x_i \mid \theta)$ in log space and using `torch.logsumexp` for mixture responsibilities.

## 8. Expert judgment: when to use what

Use MLE with cross-entropy as the default for large neural networks where parameters vastly outnumber data and the prior is implicit in architecture, initialization, and data augmentation. Use MAP when you have a meaningful prior or need a cheap, principled regularizer that does not require posterior sampling. Choose full Bayesian inference only when uncertainty quantification is part of the deliverable, such as small-data scientific modeling, active learning, or safety-critical calibration; the cost is approximate inference (MCMC, Laplace, or variational methods) and a more complex evaluation pipeline.

Use mixture models and EM when the data are genuinely multimodal or when a latent cluster assignment is useful, but expect local optima, sensitivity to initialization, and a model-selection step for $K$ via BIC or held-out likelihood. Use information-theoretic divergences deliberately: forward KL for maximum-likelihood density fitting, reverse KL when mode-seeking or tractable sampling from the approximation matters, and Jensen–Shannon or Wasserstein alternatives when symmetry or stable gradients are required. For language models, cross-entropy per token is both the training loss and the bridge to perplexity, $\mathrm{PPL} = \exp(-\frac{1}{N}\sum_i \log p(x_i \mid x_{<i}))$, which is the geometric mean inverse probability per token.

## 9. Cross-domain links

- The calculus of probability transformations and Jacobians is developed in [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables|Probability distributions and change of variables]].
- The maximum-likelihood construction of standard losses is covered in [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood|Loss functions and maximum likelihood]].
- The ELBO and reparameterization gradient appear in [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|Variational autoencoders and ELBO]].
- Cross-entropy as the next-token training objective is applied in [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE|Understanding LLMs and text data with BPE]].
- KL penalties in reinforcement learning and reasoning-model training are analyzed in [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]].
- Generalization consequences of likelihood fitting and regularization are discussed in [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]].

## Active recall

### Question 1
A screening test has sensitivity 0.90, specificity 0.95, and disease prevalence 2%. What is the probability of disease given a positive test, and why is it lower than intuition suggests?

> [!success]- Show solution
> **Answer:** The false-positive contribution is $0.05 \times 0.98 = 0.049$, the true-positive contribution is $0.90 \times 0.02 = 0.018$, so $p(D \mid +) = 0.018 / (0.018 + 0.049) \approx 0.269$, about 27%.
>
> **Why:** Bayes' rule weights the likelihood by the base rate; a low prevalence makes false positives numerically dominate even when specificity is high.

### Question 2
Let $X \sim \mathcal{N}(0, 1)$ and $Y = e^X$. Write the density of $Y$ and identify the Jacobian factor.

> [!success]- Show solution
> **Answer:** $X = \ln Y$ and $|dx/dy| = 1/y$, so $p_Y(y) = \frac{1}{y\sqrt{2\pi}}\exp(-(\ln y)^2 / 2)$ for $y > 0$, a log-normal density.
>
> **Why:** Change of variables multiplies the base density by the absolute inverse Jacobian determinant; omitting $1/y$ gives a density that does not integrate to one.

### Question 3
You fit a 2-component GMM to data and the observed log-likelihood plateaus at a suspiciously low value with one component collapsing onto a single point. What went wrong and how do you fix it?

> [!success]- Show solution
> **Answer:** A component covariance became nearly singular, so its Gaussian density spikes at that point and the likelihood diverges. Fix by flooring covariance eigenvalues (e.g., adding $\epsilon I$), enforcing a minimum mixture weight, and reinitializing with multiple restarts such as k-means++.
>
> **Why:** The Gaussian log-likelihood is unbounded above when a component mean coincides with a data point and its variance tends to zero; this is a classic degeneracy of unregularized EM.

### Question 4
A classifier outputs softmax probabilities $q = (0.8, 0.2)$ for a true one-hot label $p = (1, 0)$. Compute the cross-entropy loss in nats and state its relationship to KL divergence.

> [!success]- Show solution
> **Answer:** Loss $= -\ln 0.8 \approx 0.223$ nats. Since $H(p) = 0$ for a one-hot target, $\mathrm{KL}(p \,\|\, q) = H(p, q) - H(p) = 0.223$ nats.
>
> **Why:** Cross-entropy with one-hot targets equals the negative log-probability of the correct class, and its minimum over all model distributions is zero; the gradient with respect to logits is $q - p$.

### Question 5
A colleague reports an "exponential prior with rate $\lambda$" applied as an L2 penalty $\frac{\lambda}{2}\|\theta\|^2$ in MAP estimation. Is that correct, and what prior actually produces that penalty?

> [!success]- Show solution
> **Answer:** No. A Gaussian prior $\theta \sim \mathcal{N}(0, \tau^2 I)$ has log-density $-\|\theta\|^2/(2\tau^2) + \text{const}$, which yields the L2 penalty with $\lambda = 1/\tau^2$. An exponential prior has support $\theta \ge 0$ and log-density $-\lambda\theta$, producing an L1-style linear penalty and a positivity constraint, not L2.
>
> **Why:** MAP regularization is exactly the negative log-prior; the shape of the penalty identifies the prior family, and an exponential prior is inappropriate for unconstrained parameters that can be negative.

## References

[1] Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020). *Mathematics for Machine Learning.* Cambridge University Press. ISBN 978-1-108-45514-5. Primary text for probability spaces, multivariate Gaussians, conjugacy, the exponential family, and change of variables (chapters 6, 8, 11).

[2] Simon J. D. Prince (2023/2026). *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4. Primary text connecting probabilistic distributions to deep learning losses (chapter 5).

[3] A. P. Dempster, N. M. Laird, D. B. Rubin (1977). *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B, 39(1), 1–38. https://doi.org/10.1111/j.2517-6161.1977.tb01600.x — Introduces the expectation–maximization algorithm and proves monotone likelihood increase for incomplete-data models.

[4] Claude E. Shannon (1948). *A Mathematical Theory of Communication.* Bell System Technical Journal, 27(3), 379–423. https://doi.org/10.1002/j.1538-7305.1948.tb01338.x — Founds information theory with entropy, channel capacity, and the source coding theorem.

[5] Diederik P. Kingma, Max Welling (2013). *Auto-Encoding Variational Bayes.* arXiv:1312.6114. https://arxiv.org/abs/1312.6114 — Introduces the reparameterization trick and amortized variational inference using the ELBO.

[6] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Introduces the Transformer and autoregressive factorized sequence modeling.

[7] Diederik P. Kingma, Prafulla Dhariwal (2018). *Glow: Generative Flow with Invertible 1x1 Convolutions.* arXiv:1807.03039. https://arxiv.org/abs/1807.03039 — Demonstrates exact likelihood evaluation of normalizing flows via change of variables and Jacobian determinants.

**Next concept:** [[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs|CNNs, ResNets, normalization, and GNNs]]
