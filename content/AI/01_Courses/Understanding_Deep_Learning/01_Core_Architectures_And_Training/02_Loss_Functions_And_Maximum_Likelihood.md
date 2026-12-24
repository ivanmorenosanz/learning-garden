---
type: course
domain: AI
level: fundamentals
status: consolidated
sources:
  - "Prince, S. J. D. (2023/2026). Understanding Deep Learning. MIT Press. ISBN 978-0-262-04864-4, chapter 5."
  - "Goodfellow, I., Bengio, Y., Courville, A. (2016). Deep Learning. MIT Press, chapter 3."
  - "Deisenroth, M. P., Faisal, A. A., Ong, C. S. (2020). Mathematics for Machine Learning. Cambridge University Press."
  - "Shannon, C. E. (1948). A Mathematical Theory of Communication. Bell System Technical Journal, 27(3), 379–423."
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning — course index]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks|01 — Supervised learning, shallow and deep networks]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam|03 — Fitting models: SGD, momentum, and Adam]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - deep-learning
  - loss-functions
  - maximum-likelihood
  - cross-entropy
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Loss functions and maximum likelihood

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Theme 1 — Core architectures and training]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks|01 — Supervised learning, shallow and deep networks]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam|03 — Fitting models: SGD, momentum, and Adam]]

> [!abstract] Abstract
> A loss function turns a predictive model into a measurable optimization objective, and maximum likelihood provides a single recipe that produces the standard losses of modern deep learning. The model predicts the parameters of a chosen output distribution rather than a point estimate, and training minimizes the negative log-likelihood over independent examples. Choosing a Gaussian yields least squares, a Bernoulli with logistic sigmoid yields binary cross-entropy, a categorical with softmax yields multiclass cross-entropy, and minimizing the negative log-likelihood is equivalent to minimizing the KL divergence from the empirical data distribution to the model distribution [1][2]. The same framework extends to learned variance for heteroscedastic regression, arbitrary output types, and multi-modal conditional densities through mixture density networks.

**In one sentence:** Maximum likelihood converts any output domain into a training objective: pick a distribution, predict its parameters with a network, and minimize negative log-likelihood.

**If you remember only one thing:** Least squares, binary cross-entropy, and softmax cross-entropy are not heuristics — they are the negative log-likelihood of Gaussian, Bernoulli, and categorical distributions under a network mapping.

> [!info] New to loss functions?
> Think of predicting a house price as giving a full opinion rather than one number: "I expect about 300k, and I would not be shocked within ±40k." Maximum likelihood grades the model by how much probability it assigned to the price that actually occurred. If the model is overconfident and wrong, the negative log-likelihood punishes it harshly; if it is appropriately uncertain, the penalty is mild.

```mermaid
flowchart LR
    A["Choose output distribution Pr(y | theta)"] --> B["Network predicts theta = f[x, phi]"]
    B --> C["Write likelihood of training data"]
    C --> D["Take log and negate: NLL loss"]
    D --> E["Minimize over phi with gradients"]
    B --> F["Inference: argmax_y Pr(y | theta)"]
```

*Figure 1: The maximum-likelihood recipe for constructing a loss. The choice of output distribution encodes the task's domain and noise model; the network produces distribution parameters, and training minimizes the negative log-likelihood while inference returns a point estimate or the full predictive distribution.*

## 1. From predictions to distributions

Supervised learning has so far treated the model $f[x, \phi]$ as directly outputting a prediction $y$. The maximum-likelihood view changes the meaning of the output: the model instead outputs one or more parameters $\theta = f[x, \phi]$ of a conditional probability distribution $\Pr(y \mid \theta)$ defined on the output domain. The training dataset $\{x_i, y_i\}$ should then have high probability under the corresponding predicted distributions.

This shift solves three problems at once. First, it justifies the loss as a principled fit criterion. Second, it makes uncertainty explicit because the model predicts a distribution, not only a point. Third, it generalizes mechanically across tasks: change the output domain, pick the matching distribution, and the negative log-likelihood follows. The model parameters are chosen to maximize the likelihood of all training outputs, which under conditional independence factorizes as a product:

$$\hat\phi = \arg\max_{\phi}\prod_{i=1}^{I} \Pr(y_i \mid f[x_i, \phi]).$$

Here $I$ is the number of training examples, $y_i$ is the observed output for input $x_i$, and $\Pr(y_i \mid f[x_i,\phi])$ is the probability density or mass assigned to it by the predicted distribution. The product is the *likelihood* of the parameters as a function of $\phi$, and the two assumptions/interpretations are that every example uses the same distribution family and that the conditional outputs are independent given their inputs [1].

## 2. Negative log-likelihood

Products of many small probabilities underflow in finite-precision arithmetic and are numerically unpleasant. Because the logarithm is strictly increasing, maximizing the product is equivalent to maximizing the sum of log probabilities:

$$\log \prod_{i=1}^{I} \Pr(y_i \mid f[x_i,\phi]) = \sum_{i=1}^{I} \log \Pr(y_i \mid f[x_i,\phi]).$$

Converting the maximization into a minimization by multiplying by $-1$ gives the **negative log-likelihood (NLL)** loss, the default objective for training deep networks:

$$L[\phi] = -\sum_{i=1}^{I} \log \Pr\big(y_i \mid f[x_i, \phi]\big).$$

The symbols denote: $\Pr(\cdot)$ the density (continuous outputs) or probability mass (discrete outputs), $\log$ the natural logarithm (so loss units are nats), and $L[\phi]$ the scalar training loss. The model equation can also be written as $\ell_i = \ell[f[x_i,\phi], y_i] = -\log \Pr(y_i \mid f[x_i,\phi])$ for each training example, the form used by backpropagation in Chapter 04. At inference time, the network yields a full distribution; a point estimate is the mode $\hat y = \arg\max_y \Pr(y \mid f[x, \hat\phi])$, or the conditional mean when squared error is the right decision criterion [1].

> [!note] Formal definition
> **Maximum-likelihood estimator.** For a parametric conditional model $p_\phi(y \mid x)$, the maximum-likelihood estimator is $\hat\phi = \arg\max_\phi \sum_{i=1}^{I} \log p_\phi(y_i \mid x_i)$. Equivalently it minimizes the negative log-likelihood $L[\phi] = -\sum_i \log p_\phi(y_i \mid x_i)$.

## 3. Univariate Gaussian regression and least squares

For scalar regression $y \in \mathbb{R}$, choose the univariate normal distribution with mean $\mu$ and variance $\sigma^2$:

$$\Pr(y \mid \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\!\left(-\frac{(y-\mu)^2}{2\sigma^2}\right).$$

The network predicts the mean $\mu = f[x, \phi]$; for the basic case the variance $\sigma^2$ is a fixed constant. Substituting into the NLL and dropping terms that do not depend on $\phi$ gives:

$$L[\phi] = -\sum_{i=1}^{I} \log \Pr(y_i \mid f[x_i,\phi], \sigma^2) = \frac{1}{2\sigma^2}\sum_{i=1}^{I}\big(y_i - f[x_i,\phi]\big)^2 + \text{const}(\sigma^2).$$

Because $1/(2\sigma^2)$ is a positive constant with respect to $\phi$, minimizing this is equivalent to minimizing the least-squares loss $\sum_i (y_i - f[x_i,\phi])^2$ derived in Chapter 01. This is the first major payoff of the recipe: least squares follows naturally from a Gaussian noise assumption and independent examples. If $\sigma^2$ is also optimized, the MLE has a closed form in terms of the residuals, $\hat\sigma^2 = \frac{1}{I}\sum_i (y_i - f[x_i,\hat\phi])^2$, and it quantifies the residual uncertainty.

## 4. Heteroscedastic regression

Homoscedastic regression assumes the noise variance is the same for every input. In many real problems the uncertainty varies with $x$: a sensor far from calibration or a sparse region of input space should predict a wider distribution. **Heteroscedastic** regression lets the network predict both the mean and the variance:

$$\mu = f_1[x,\phi], \qquad \sigma^2 = f_2[x,\phi]^2, \qquad L[\phi] = -\sum_{i=1}^{I}\left[\log \frac{1}{\sqrt{2\pi\,f_2[x_i,\phi]^2}} - \frac{(y_i - f_1[x_i,\phi])^2}{2\,f_2[x_i,\phi]^2}\right].$$

Here $f_1$ predicts the mean and $f_2$ is the network's second output whose square guarantees a positive variance; the loss balances squared residual against predicted spread. A subtle but important behavior emerges: for a fixed mean error, the loss prefers large variance to make that error less surprising, so the variance term prevents a trivial collapse only because the $\log\sigma^2$ term penalizes inflating $\sigma^2$ everywhere. The model therefore learns to be wide where residuals are genuinely large and narrow where predictions are reliable [1].

> [!warning] Production / technical rigor note
> Prince writes the heteroscedastic formulation with $\sigma^2 = f_2^2$ and a $\sqrt{2\pi f_2^2}$ normalization. In code, predict the log-variance $s = f_2[x,\phi]$ and use $\frac{1}{2}e^{-s}(y-\mu)^2 + \frac{1}{2}s$ instead of squaring: squaring can produce vanishing gradients when $f_2\approx 0$ or overflow when $f_2$ is large. Also clamp or softly bound $s$ (for example $\pm 10$) to avoid dividing by near-zero variance during early training.

A worked numeric check: suppose $\mu=2.0$, $y=5.0$, and the network predicts $\sigma^2=4.0$. The Gaussian NLL is $\frac{1}{2}\log(2\pi\cdot 4) + \frac{(5-2)^2}{2\cdot4} = 1.612 + 1.125 = 2.737$ nats. If instead $\sigma^2=1.0$, the same residual costs $\frac{1}{2}\log(2\pi) + 4.5 = 5.419$ nats, so the wider predicted distribution is preferred for a 3-unit error; if $y=2.1$ with $\sigma^2=1.0$, the NLL is $0.919 + 0.005 = 0.924$, much better than the wide model's $1.612 + 0.001 = 1.613$. The loss thus rewards matching both location and scale.

## 5. Binary classification and Bernoulli cross-entropy

For binary labels $y \in \{0,1\}$, choose the Bernoulli distribution with parameter $\lambda \in [0,1]$, the probability that $y=1$:

$$\Pr(y \mid \lambda) = (1-\lambda)^{1-y}\lambda^{y}.$$

The network output is unconstrained, so map it through the logistic sigmoid $\lambda = \mathrm{sig}[f[x,\phi]] = 1/(1+e^{-f[x,\phi]})$. Taking negative log-likelihood yields the **binary cross-entropy (BCE)** loss:

$$L[\phi] = \sum_{i=1}^{I}\left[-\,(1-y_i)\log\big(1-\mathrm{sig}[f[x_i,\phi]]\big) - y_i\log\big(\mathrm{sig}[f[x_i,\phi]]\big)\right].$$

When $y_i=1$ only the second term survives and penalizes small $\lambda$; when $y_i=0$ only the first survives and penalizes large $\lambda$. The loss is exactly the NLL of a Bernoulli model, and at inference the decision is $\hat y = 1$ when $\lambda > 0.5$.

For numerical work, never compute $\log(\mathrm{sig}[z])$ naively. Using the identity $\log\mathrm{sig}[z] = -\log(1+e^{-z}) = z - \log(1+e^{z})$, the loss is stable through a softplus/log-sigmoid primitive. The same stabilization solves the saturation problem: when $z$ is large and positive for a negative example, the raw sigmoid is $1.0$, $\log(1-\lambda)=-\infty$, and the gradient vanishes; the stabilized expression still returns a finite large loss. The gradient with respect to the logit $z$ has the elegant form $\partial \ell/\partial z = \mathrm{sig}[z] - y$.

## 6. Multiclass classification and softmax cross-entropy

For $K$ classes $y \in \{1,\dots,K\}$, choose the categorical distribution with parameters $\lambda_1,\dots,\lambda_K$ satisfying $\lambda_k \ge 0$ and $\sum_k \lambda_k = 1$. The network outputs $K$ logits, mapped by the softmax:

$$\mathrm{softmax}_k[z] = \frac{e^{z_k}}{\sum_{k'=1}^{K} e^{z_{k'}}}, \qquad \Pr(y=k \mid x) = \mathrm{softmax}_k[f[x,\phi]].$$

Negative log-likelihood gives the **multiclass cross-entropy** loss:

$$L[\phi] = -\sum_{i=1}^{I}\log \mathrm{softmax}_{y_i}[f[x_i,\phi]] = \sum_{i=1}^{I}\left(-f_{y_i}[x_i,\phi] + \log\sum_{k'=1}^{K} e^{f_{k'}[x_i,\phi]}\right).$$

The second expression is computed with the log-sum-exp trick: subtract $m = \max_k f_k$ from every logit before exponentiating, which leaves the result unchanged and prevents overflow. With stable log-softmax, the gradient with respect to the logits is simply $\partial\ell/\partial z = \mathrm{softmax}[z] - e_y$, where $e_y$ is the one-hot target vector [1][2].

| Task | Output domain | Distribution | Link / parameterization | Loss |
| --- | --- | --- | --- | --- |
| Univariate regression | $\mathbb{R}$ | Normal | Identity mean $f[x,\phi]$, fixed or learned $\sigma^2$ | Least squares / Gaussian NLL |
| Heteroscedastic regression | $\mathbb{R}$ | Normal with input-dependent $\sigma^2$ | Two outputs: mean and $\log\sigma^2$ | Gaussian NLL with variance term |
| Robust regression | $\mathbb{R}$ | Laplace or Student-$t$ | Identity location (and scale) | $\ell_1$-like / robust NLL |
| Binary classification | $\{0,1\}$ | Bernoulli | Sigmoid on single logit | Binary cross-entropy |
| Multiclass classification | $\{1,\dots,K\}$ | Categorical | Softmax on $K$ logits | Categorical cross-entropy |
| Counts | $\{0,1,2,\dots\}$ | Poisson | Exponential or softplus rate | Poisson NLL |
| Bounded proportion | $[0,1]$ | Beta | Two positive concentration outputs | Beta NLL |
| Direction | $(-\pi,\pi]$ | von Mises | Two outputs for $\mu$ and concentration | von Mises NLL |

*Table 1: Output types, matching distributions, parameterizations, and resulting losses for the maximum-likelihood recipe. Independence across output dimensions turns multivariate targets into sums of per-dimension losses.*

## 7. KL divergence and cross-entropy equivalence

The term "cross-entropy" comes from information theory [4]. Let $q(y)$ be the empirical distribution of the data, represented as point masses $q(y) = \frac{1}{I}\sum_{i=1}^{I}\delta[y - y_i]$, and let $p_\theta(y) = \Pr(y\mid \theta)$ be the model distribution. The Kullback-Leibler divergence measures the expected log-ratio:

$$D_{\mathrm{KL}}(q \| p) = \int q(y)\log \frac{q(y)}{p(y)}\,dy = \int q(y)\log q(y)\,dy - \int q(y)\log p(y)\,dy = H(q,p) - H(q).$$

Here $H(q) = -\int q\log q$ is the entropy of the data distribution (constant with respect to $\theta$), and $H(q,p) = -\int q \log p$ is the cross-entropy. Because $H(q)$ is constant, minimizing $D_{\mathrm{KL}}(q\|p)$ over $\theta$ is equivalent to minimizing cross-entropy, which is equivalent to minimizing negative log-likelihood:

$$\hat\theta = \arg\min_\theta D_{\mathrm{KL}}(q\|p_\theta) = \arg\min_\theta \left[-\frac{1}{I}\sum_{i=1}^{I}\log p_\theta(y_i)\right] + \text{const}.$$

So the cross-entropy loss is not a competing objective: it differs from NLL only by the constant data entropy and a positive scale factor $1/I$. The KL view explains why minimizing cross-entropy drives the model distribution toward the empirical one and why the gap $D_{\mathrm{KL}}$ is a useful diagnostic: the divergence is zero only when the model distribution matches the data distribution, and any mismatch appears as a positive excess cross-entropy above the data entropy.

> [!question]- Think first: A model predicts logits $(2.0, 0.0, -1.0)$ for a 3-class example whose true class is class 2 (index 1). Compute the softmax probabilities and the cross-entropy loss.
> **Solution:** Softmax probabilities: numerators $e^2=7.389$, $e^0=1$, $e^{-1}=0.368$; sum $8.757$; probabilities $(0.844, 0.114, 0.042)$. True class is index 1, so NLL $=-\log 0.114 = 2.170$ nats. Using log-sum-exp: $-\text{logit}_1 + \log\sum e^{z}=\;0 + \log 8.757 = 2.170$. The model is overconfident on class 1 and pays a large loss, and the gradient with respect to the logits is $(0.844, 0.114-1, 0.042) = (0.844, -0.886, 0.042)$.

## 8. Multiple outputs and mixture density networks

When the target $y$ is a vector, the standard choice is to assume conditional independence across output dimensions given $x$:

$$\Pr(y \mid f[x,\phi]) = \prod_{d=1}^{D_o}\Pr(y_d \mid f_d[x,\phi]), \qquad L[\phi] = -\sum_{i=1}^{I}\sum_{d=1}^{D_o}\log \Pr(y_{id}\mid f_d[x_i,\phi]).$$

This splits a multivariate regression or per-pixel classification into independent per-dimension losses. It is a modeling assumption, not a mathematical necessity: correlated outputs (wind direction and strength, or image pixels) can be modeled jointly with a genuinely multivariate distribution, at higher modeling and computational cost.

A distributional assumption of unimodality can be too restrictive: a conditional target may have several plausible modes, as when a robot arm has multiple inverse-kinematic configurations for the same end-effector position. A **mixture density network (MDN)** predicts the parameters of a mixture of $M$ components, for example $M$ Gaussians with weights $\pi_m = \mathrm{softmax}_m[z]$, means $\mu_m$, and variances $\sigma_m^2$:

$$\Pr(y\mid x) = \sum_{m=1}^{M}\pi_m(x)\,\mathcal{N}\big(y;\,\mu_m(x),\,\sigma_m^2(x)\big), \qquad L[\phi] = -\sum_{i=1}^{I}\log\sum_{m=1}^{M}\pi_m(x_i)\,\mathcal{N}\big(y_i;\,\mu_m(x_i),\,\sigma_m^2(x_i)\big).$$

The sum inside the log prevents the loss from decomposing into independent per-component regressions; instead components compete to explain each point, which is why the mixture can fit multimodal conditionals. At inference the network returns a full multimodal density rather than a single mean [1].

```python
import torch
import torch.nn.functional as F

torch.manual_seed(0)

# 1) Binary cross-entropy: stable built-in vs manual log-sigmoid.
logits = torch.tensor([2.0, -1.0, 0.0], requires_grad=True)
targets = torch.tensor([1.0, 0.0, 1.0])
bce = F.binary_cross_entropy_with_logits(logits, targets)
manual = F.softplus(-logits) * targets + F.softplus(logits) * (1 - targets)
print("BCE:", (bce / 3).item(), "manual per-example mean:", manual.mean().item())

# 2) Multiclass softmax cross-entropy: built-in vs manual log-sum-exp.
logits3 = torch.tensor([[2.0, 0.0, -1.0]], requires_grad=True)
y = torch.tensor([1])
ce = F.cross_entropy(logits3, y)
stable = -logits3[0, 1] + torch.logsumexp(logits3[0], dim=0)
print("CE:", ce.item(), "stable:", stable.item())
ce.backward()
print("gradient wrt logits:", (logits3.grad - torch.softmax(logits3, dim=1) + F.one_hot(y, 3)).abs().max().item())

# 3) Heteroscedastic Gaussian NLL with predicted log-variance.
mu = torch.tensor([2.0, 2.0], requires_grad=True)
logvar = torch.tensor([1.386, 0.0], requires_grad=True)   # variances 4.0 and 1.0
ys = torch.tensor([5.0, 2.1])
nll = 0.5 * (torch.exp(-logvar) * (ys - mu) ** 2 + logvar + torch.log(torch.tensor(2 * torch.pi)))
print("heteroscedastic NLL per example:", nll.detach().numpy(), "mean:", nll.mean().item())

# 4) Mixture density network log-likelihood for 2 components, 1D target.
def mdn_nll(logits_pi, mus, logvars, target):
    log_pi = F.log_softmax(logits_pi, dim=-1)
    comp_logp = -0.5 * ((target - mus) ** 2 * torch.exp(-logvars) + logvars + torch.log(torch.tensor(2 * torch.pi)))
    return -torch.logsumexp(log_pi + comp_logp, dim=-1)

nll_mdn = mdn_nll(torch.tensor([0.2, 0.8]), torch.tensor([-2.0, 2.0]),
                  torch.tensor([0.0, 0.0]), torch.tensor(1.8))
print("MDN NLL at y=1.8:", nll_mdn.item())
```

The script demonstrates the stable implementations and the heteroscedastic numeric example: for the same mean prediction $2.0$, the example with $y=5.0$ prefers variance $4.0$ (loss $2.737$) while the example with $y=2.1$ prefers variance $1.0$ (loss $0.924$), matching the worked calculation in Section 4.

> [!question]- Think first: Why is minimizing binary cross-entropy with a sigmoid output equivalent to maximum likelihood, while minimizing squared error on the same sigmoid output is not?
> **Solution:** Sigmoid outputs estimate $\lambda = \Pr(y=1\mid x)$; the Bernoulli likelihood is $(1-\lambda)^{1-y}\lambda^y$, whose negative log is BCE. Squared error corresponds to assuming a Gaussian over a binary target, which misstates the domain and is not a valid Bernoulli likelihood; it also produces vanishing gradients when the sigmoid saturates because its derivative includes $\lambda(1-\lambda)$ a second time.

## Key takeaways

- Maximum likelihood: choose a distribution on the output domain, let the network predict its parameters, and minimize $-\sum_i \log \Pr(y_i\mid f[x_i,\phi])$ under conditional independence.
- A Gaussian with constant variance makes NLL equivalent to least squares; optimizing $\sigma^2$ gives a residual-variance estimate.
- Heteroscedastic regression predicts both $\mu$ and $\sigma^2$ (in log-variance form) and balances squared residuals against the spread term.
- Bernoulli with a logistic sigmoid yields binary cross-entropy; categorical with softmax yields multiclass cross-entropy; both have stable log-sum-exp/log-sigmoid implementations.
- Cross-entropy equals NLL plus a positive scaling, and minimizing either is equivalent to minimizing $D_{\mathrm{KL}}(q\|p_\theta)$ because data entropy is constant [1][2][4].
- Multiple outputs are usually modeled as conditionally independent sums of univariate losses; correlated or multimodal outputs require mixtures or genuinely multivariate distributions.
- Mixture density networks replace a single conditional Gaussian with a learned mixture and optimize NLL through the mixture sum.

## Chapter exam

Pass bar: answer all questions closed-book, derive each loss from its distribution, and run the stability checks; compare against [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00 — Study plan]] Day 2.

### Question 1

Starting from the univariate Gaussian likelihood with mean $\mu = f[x,\phi]$ and variance $\sigma^2$, derive the negative log-likelihood and show exactly which terms disappear when minimizing over $\phi$.

> [!success]- Show solution
> **Answer:** $-\log\mathcal{N}(y;f,\sigma^2) = \frac{1}{2}\log(2\pi\sigma^2) + \frac{(y-f)^2}{2\sigma^2}$. Summed over $i$, the constant $\frac{I}{2}\log(2\pi\sigma^2)$ does not depend on $\phi$, and the factor $1/(2\sigma^2)$ is a positive constant, so the argmin over $\phi$ is the same as for $\sum_i (y_i - f[x_i,\phi])^2$.
>
> **Why:** Maximum likelihood ignores additive constants and positive multiplicative constants; keeping them would not change the optimum but does change reported loss values, so choose one convention consistently.

### Question 2

Compute the binary cross-entropy contribution for two examples sharing the same predicted probability $\lambda=0.9$: one with $y=1$ and one with $y=0$. What does the second value tell you about confident wrong predictions?

> [!success]- Show solution
> **Answer:** For $y=1$: $-\log 0.9 = 0.105$ nats. For $y=0$: $-\log(1-0.9) = -\log 0.1 = 2.303$ nats. The confident wrong prediction costs over twenty times the correct one, and the penalty grows without bound as $\lambda\to 1$ while $y=0$.
>
> **Why:** BCE is the negative log-likelihood of a Bernoulli; probability mass placed on the event that did not occur directly bounds the loss, and the logarithm makes the penalty logarithmic in probability but unbounded in logit magnitude.

### Question 3

Derive the softmax cross-entropy gradient with respect to the logits $z$ for a single example with true class $y$, and verify it sums to zero.

> [!success]- Show solution
> **Answer:** With $p_k = e^{z_k}/\sum_j e^{z_j}$, $\ell = -z_y + \log\sum_j e^{z_j}$. Then $\partial\ell/\partial z_k = -1[k=y] + e^{z_k}/\sum_j e^{z_j} = p_k - 1[k=y]$. Summing over $k$ gives $\sum_k p_k - 1 = 0$.
>
> **Why:** The gradient vanishes in the direction that adds a constant to every logit because softmax is invariant to logit shifts; this is the same reason the log-sum-exp implementation subtracts the maximum logit.

### Question 4

Explain why a heteroscedastic Gaussian model can "cheat" by predicting huge variance, and which term in the loss prevents an unbounded trivial solution.

> [!success]- Show solution
> **Answer:** For a fixed residual $r$, the NLL term $\frac{1}{2}r^2/\sigma^2$ decreases as $\sigma^2$ grows, so predicting huge $\sigma^2$ makes the residual look likely. The normalization term $\frac{1}{2}\log\sigma^2$ grows without bound as $\sigma^2$ grows and penalizes wide distributions on every example, so the model must widen only where the residual is sufficiently large relative to the log penalty. In log-variance form $s=\log\sigma^2$, the loss is $\frac{1}{2}e^{-s}r^2 + \frac{1}{2}s$.
>
> **Why:** Being a proper likelihood prevents both degenerate behaviors: collapsing $\sigma^2\to0$ on non-zero residuals explodes the first term, while blowing up $\sigma^2$ explodes the log term; the optimum balances them per example.

### Question 5

Show that minimizing cross-entropy with empirical point masses is equivalent to minimizing NLL, and explain what $D_{\mathrm{KL}}(q\|p)$ measures.

> [!success]- Show solution
> **Answer:** With $q(y)=\frac{1}{I}\sum_i \delta[y-y_i]$, the cross-entropy is $H(q,p_\theta) = -\frac{1}{I}\sum_i \log p_\theta(y_i)$, which is the average NLL plus a positive constant $1/I$. The data entropy $H(q)$ does not depend on $\theta$, so $D_{\mathrm{KL}}(q\|p_\theta) = H(q,p_\theta) - H(q)$ is minimized by the same $\theta$ as NLL. The divergence measures the expected log-ratio $\log(q/p)$, i.e. the extra nats incurred by coding data with the model instead of the true distribution.
>
> **Why:** The KL divergence is non-negative and zero only when $p=q$ almost everywhere, so it is a proper distance-like objective whose empirical minimizer matches the data distribution; the constant entropy explains why cross-entropy and NLL have identical gradients.

### Question 6

A regression dataset has two equally likely modes for some inputs. You fit a homoscedastic Gaussian model and get a large loss. Propose two principled fixes from the maximum-likelihood recipe and state the trade-off of each.

> [!success]- Show solution
> **Answer:** (a) Use a heteroscedastic Gaussian: learns input-dependent spread but is still unimodal and will place its mean between the modes, incurring large NLL at both. (b) Use a mixture density network: a mixture of Gaussians with learned weights, means, and variances can represent both modes, at the cost of more outputs ($3M$ per target for equal-variance mixtures, plus a softmax weight vector), local optima, and slower convergence; training uses $-\log\sum_m \pi_m\mathcal{N}_m$.
>
> **Why:** The likelihood only matches the model family's support and shape; a unimodal Gaussian cannot represent a bimodal conditional no matter how its variance is learned, whereas the mixture enlarges the family at extra parameters and optimization difficulty.

### Question 7

Design a loss and output parameterization for predicting a non-negative count $y\in\{0,1,2,\dots\}$ alongside a real-valued measurement $t\in\mathbb{R}$. Give the final loss formula and explain any assumption.

> [!success]- Show solution
> **Answer:** Use a Poisson distribution for counts with rate $\lambda = \mathrm{softplus}[f_1[x,\phi]]$ or $\lambda=e^{f_1[x,\phi]}$, whose NLL is $\lambda - y\log\lambda + \log(y!)$. Use a Gaussian for the measurement with $\mu=f_2[x,\phi]$ and log-variance $s=f_3[x,\phi]$, whose NLL is $\frac{1}{2}e^{-s}(t-\mu)^2 + \frac{1}{2}s + \text{const}$. Assuming conditional independence given $x$, the total loss is the sum of the two per-example NLLs. If counts and measurement are correlated given $x$, this factorized loss is only an approximation and a joint model is needed.
>
> **Why:** The recipe applies distribution-by-distribution; independence converts the joint negative log-likelihood of a product into a sum, and each domain requires a valid positive parameterization (softplus/exp for rate, exp for variance).

## References

[1] **Prince, S. J. D. (2023/2026).** *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4, chapter 5. — Primary source: maximum-likelihood recipe, Gaussian regression, heteroscedastic regression, binary and multiclass cross-entropy, multiple outputs, KL divergence, and mixture density networks.

[2] **Goodfellow, I., Bengio, Y., Courville, A. (2016).** *Deep Learning.* MIT Press. ISBN 978-0-262-03561-3, chapter 3. — Probability theory and information theory background for maximum likelihood and cross-entropy losses. https://www.deeplearningbook.org/

[3] **Deisenroth, M. P., Faisal, A. A., Ong, C. S. (2020).** *Mathematics for Machine Learning.* Cambridge University Press. ISBN 978-1-108-45514-5. — Rigorous linear algebra, probability, and optimization prerequisites for deriving maximum likelihood. https://mml-book.github.io/

[4] **Shannon, C. E. (1948).** *A Mathematical Theory of Communication.* Bell System Technical Journal, 27(3), 379–423. DOI: 10.1002/j.1538-7305.1948.tb01338.x. https://doi.org/10.1002/j.1538-7305.1948.tb01338.x — Original definition of entropy and cross-entropy used in Section 7.

**Next chapter:** Continue to [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam|03 — Fitting models: SGD, momentum, and Adam]].
