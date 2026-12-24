---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapter 17"
  - "Kingma & Welling (2013), Auto-Encoding Variational Bayes, arXiv:1312.6114"
  - "Dempster, Laird & Rubin (1977), Maximum Likelihood from Incomplete Data via the EM Algorithm"
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative Models, RL, and Theory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative Models, Multimodal AI, and Diffusion]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|01 — Generative models, GANs, and normalizing flows]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|03 — Diffusion models and score matching]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - generative-models
  - vae
  - variational-inference
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Variational Autoencoders and the ELBO

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative Models, RL, and Theory]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|01 — Generative models, GANs, and normalizing flows]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|03 — Diffusion models and score matching]]

> [!abstract] Abstract
> A variational autoencoder learns a nonlinear latent-variable generator $p(x\mid z,\phi)$ with a simple Gaussian prior, but the marginal likelihood $p(x\mid\phi)=\int p(x\mid z,\phi)p(z)\,dz$ has no closed form for a deep nonlinear decoder. This chapter derives the evidence lower bound (ELBO) by multiplying the marginal by an auxiliary proposal and applying Jensen's inequality, then rewrites the identical quantity as expected reconstruction log-likelihood minus the KL divergence from the encoder to the prior. Amortized variational inference encodes each observation with a learned Gaussian $q(z\mid x,\theta)$, and the reparameterization trick moves the stochasticity into an input noise variable so gradients flow through the latent sample [1][2]. The chapter closes with the VAE implementation, the KL-collapse diagnosis known as posterior collapse, and the $\beta$-VAE trade-off between reconstruction fidelity and latent regularization.

**In one sentence:** The VAE maximizes a tractable lower bound on data log-likelihood by jointly training an encoder $q(z\mid x)$ that approximates the intractable posterior and a decoder $p(x\mid z)$ that reconstructs observations from latent samples.

**If you remember only one thing:** The ELBO equals $\log p(x) - D_{\mathrm{KL}}[q(z\mid x)\,\|\,p(z\mid x)]$, so it is tight only when the encoder matches the true posterior, and because that posterior depends on $x$, the encoder must be amortized over data — the reparameterization trick is what makes that encoder trainable by backpropagation.

> [!info] New to variational autoencoders?
> Think of a translator working between two directions: a decoder paints detailed pictures from short index cards, while an encoder looks at pictures and guesses which index cards could have produced them. Because there are infinitely many plausible cards for each picture, the encoder outputs a small cloud of likely cards, and training maximizes how well the decoder's pictures resemble the originals while keeping the guessed cards close to a standard catalog of simple cards.

```mermaid
flowchart LR
    X["Observation x"] --> ENC["Encoder network q(z|x, theta)"]
    ENC --> MU["Mean mu(x)"]
    ENC --> VAR["Variance sigma^2(x)"]
    EPS["Noise eps ~ N(0, I)"] --> REP["Reparameterize: z = mu + sigma * eps"]
    MU --> REP
    VAR --> REP
    REP --> DEC["Decoder network p(x|z, phi)"]
    DEC --> RECON["Reconstruction loss: -log p(x|z, phi)"]
    REP --> KL["KL term: D_KL(q(z|x) || N(0, I))"]
    KL --> ELBO["Maximize ELBO = reconstruction - KL"]
    RECON --> ELBO
```

*Figure 1: The variational autoencoder architecture of Understanding Deep Learning Chapter 17, showing the amortized encoder producing a Gaussian proposal, the reparameterized latent sample, the decoder likelihood, and the two terms of the ELBO objective.*

---

## 1. Latent-variable generative models and the intractable marginal

A nonlinear latent-variable model defines a prior $p(z)=\mathcal{N}(0,I)$ over a low-dimensional latent variable and a conditional likelihood $p(x\mid z,\phi)=\mathcal{N}[f[z,\phi],\sigma^2 I]$ whose mean is a deep network $f[z,\phi]$ with known variance [2]. Generating a sample is easy: draw $z^{*}\sim p(z)$, then draw $x^{*}\sim p(x\mid z^{*},\phi)$. To evaluate the probability of an observed point, however, one must integrate over every latent value that could explain it:

$$p(x\mid\phi) = \int p(x\mid z,\phi)\,p(z)\,dz \tag{1}$$

- $x$ — an observed data point;
- $z$ — latent variable with prior $p(z)$;
- $\phi$ — decoder parameters;
- $p(x\mid z,\phi)$ — Gaussian likelihood with mean $f[z,\phi]$ and variance $\sigma^2 I$.

This integral is intractable for nonlinear $f$: there is no closed form and no cheap numerical quadrature in high-dimensional latent spaces. Training by maximum likelihood would maximize $\sum_i \log p(x_i\mid\phi)$, so the central problem of this chapter is replacing that intractable log-likelihood with a quantity we can actually compute and differentiate [2].

> [!note] Formal definition
> **Evidence:** the marginal likelihood $p(x\mid\phi)$ of an observation under the model, so named because it is the denominator in Bayes' rule $p(z\mid x,\phi)=p(x\mid z,\phi)p(z)/p(x\mid\phi)$. **Posterior:** the conditional distribution $p(z\mid x,\phi)$ over latent causes given an observation. **Variational approximation:** a tractable family $q(z\mid x,\theta)$ chosen to approximate that posterior.

The EM algorithm handles latent-variable models with tractable posteriors [3]; the VAE generalizes the same latent-variable objective to deep decoders by learning the variational approximation with neural networks instead of deriving it analytically [2].

---

## 2. Deriving the evidence lower bound

### 2.1 Jensen's inequality

The logarithm is concave, so for any positive random variable $y$:

$$\log \mathbb{E}[y] \ge \mathbb{E}[\log y] \tag{2}$$

- $\mathbb{E}[\cdot]$ — expectation under the chosen distribution;
- $\log$ — natural logarithm.

This inequality holds for any distribution over $y$, which lets us insert an arbitrary positive function inside the expectation as long as it integrates to one — a probability distribution $q(z)$.

### 2.2 Multiplying by the proposal

Multiply and divide the marginal likelihood by an arbitrary proposal $q(z)$ and apply Jensen's inequality:

$$\log p(x\mid\phi) = \log \int \frac{q(z)\,p(x,z\mid\phi)}{q(z)}\,dz \ge \int q(z)\log\frac{p(x,z\mid\phi)}{q(z)}\,dz \tag{3}$$

- $p(x,z\mid\phi)=p(x\mid z,\phi)p(z)$ — joint distribution of data and latent;
- $q(z)$ — any probability density over $z$.

The right-hand side is the **evidence lower bound (ELBO)**. Because it equals the log-likelihood minus a nonnegative gap, maximizing the ELBO with respect to both sets of parameters pushes the model likelihood up [2]:

$$\mathrm{ELBO}[\theta,\phi] = \int q(z\mid\theta)\log\frac{p(x,z\mid\phi)}{q(z\mid\theta)}\,dz \tag{4}$$

### 2.3 Exact KL decomposition (tightness)

Factor the joint as $p(x,z\mid\phi)=p(z\mid x,\phi)\,p(x\mid\phi)$ inside the ELBO:

$$\mathrm{ELBO}[\theta,\phi] = \log p(x\mid\phi) + \int q(z\mid\theta)\log\frac{p(z\mid x,\phi)}{q(z\mid\theta)}\,dz = \log p(x\mid\phi) - D_{\mathrm{KL}}\!\left[q(z\mid\theta)\,\|\,p(z\mid x,\phi)\right] \tag{5}$$

- $D_{\mathrm{KL}}[q\,\|\,p] = \int q(z)\log\frac{q(z)}{p(z)}\,dz$ — Kullback–Leibler divergence, always nonnegative.

Equation 5 shows the ELBO is a lower bound because the KL term cannot be negative, and that it is **tight** when $q(z\mid\theta)=p(z\mid x,\phi)$ for the given $x$. The KL divergence is the gap between the bound and the true log-likelihood [2].

### 2.4 Reconstruction minus KL to prior

A third, more operational form factors the joint as $p(x,z\mid\phi)=p(x\mid z,\phi)p(z)$:

$$\mathrm{ELBO}[\theta,\phi] = \int q(z\mid\theta)\log p(x\mid z,\phi)\,dz - D_{\mathrm{KL}}\!\left[q(z\mid\theta)\,\|\,p(z)\right] \tag{6}$$

- First term: expected log-likelihood of reconstructing $x$ from latent samples (reconstruction fidelity, negative reconstruction error);
- Second term: KL divergence of the proposal from the prior $\mathcal{N}(0,I)$ (regularization of the latent code).

This is the objective actually implemented in a VAE: maximize reconstruction quality while keeping the encoded distribution close to the prior so that prior samples decode into realistic data [2].

> [!question]- Think first: For a fixed $\phi$, which proposal $q$ makes the ELBO tight, and why can the VAE not use that proposal directly?
> **Solution:** The tight proposal is the true posterior $p(z\mid x,\phi)$. It cannot be evaluated directly because Bayes' rule needs the intractable evidence $p(x\mid\phi)$ in the denominator, so the VAE instead approximates the posterior with a learned encoder $q(z\mid x,\theta)$.

---

## 3. Amortized variational inference

Choosing $q(z\mid\theta)$ with a single set of parameters independent of $x$ would force one distribution to explain every observation. Because the true posterior depends on each data point, the VAE amortizes inference: a second neural network $g[x,\theta]$ maps each observation to the parameters of a Gaussian proposal [2]:

$$q(z\mid x,\theta) = \mathcal{N}\!\left[z;\,\mu[x,\theta],\,\mathrm{diag}\!\left(\sigma^2[x,\theta]\right)\right] \tag{7}$$

- $\mu[x,\theta]$ — encoder-predicted mean vector;
- $\sigma^2[x,\theta]$ — encoder-predicted per-dimension variance (often parameterized as $\log \sigma^2$ for positivity);
- $\theta$ — encoder parameters shared across all data points.

Substituting Equation 7 into Equation 6 gives the VAE objective:

$$\mathrm{ELBO}[\theta,\phi] = \mathbb{E}_{q(z\mid x,\theta)}\!\left[\log p(x\mid z,\phi)\right] - D_{\mathrm{KL}}\!\left[q(z\mid x,\theta)\,\|\,p(z)\right] \tag{8}$$

Because both the proposal and the prior are diagonal Gaussians, the KL term has a closed form for each latent dimension $j$:

$$D_{\mathrm{KL}}\!\left[q(z_j\mid x,\theta)\,\|\,p(z_j)\right] = \tfrac{1}{2}\left(\mu_j^2 + \sigma_j^2 - 1 - \log \sigma_j^2\right) \tag{9}$$

- $\mu_j$ — encoded mean of dimension $j$;
- $\sigma_j^2$ — encoded variance of dimension $j$;
- $p(z_j)=\mathcal{N}(0,1)$ — standard normal prior.

Equation 9 is cheap and differentiable, and the reconstruction expectation is estimated with one or a few Monte Carlo samples $\hat{z}\sim q(z\mid x,\theta)$ per training example [2].

### 3.1 The reparameterization trick

Sampling $\hat{z}\sim \mathcal{N}(\mu,\mathrm{diag}(\sigma^2))$ is nondifferentiable with respect to $\mu$ and $\sigma$; if we write it as a direct random draw, no gradient flows back to the encoder. The **reparameterization trick** rewrites the sample as a deterministic function of the parameters and independent noise $\epsilon\sim\mathcal{N}(0,I)$:

$$z = \mu[x,\theta] + \sigma[x,\theta]\odot\epsilon \tag{10}$$

- $\epsilon$ — standard normal noise, independent of parameters;
- $\odot$ — elementwise product;
- $\mu,\sigma$ — outputs of the encoder network.

Now $\nabla_\theta \log p(x\mid z,\phi)$ flows through $\mu$ and $\sigma$ by the chain rule, giving a low-variance gradient estimator for the reconstruction term [1]. This single trick turns variational inference into standard stochastic gradient descent.

### 3.2 Worked numerical example

Consider a one-dimensional latent code with prior $\mathcal{N}(0,1)$, encoder outputs $\mu=0.5$ and $\sigma^2=0.25$ (so $\sigma=0.5$), and decoder reconstruction log-likelihood estimate $-1.2$ from one noise sample. The KL term is:

$$D_{\mathrm{KL}} = \tfrac{1}{2}\left(0.5^2 + 0.25 - 1 - \log 0.25\right) = \tfrac{1}{2}\left(0.25+0.25-1+1.3863\right) = 0.4431 \tag{11}$$

The ELBO is therefore $-1.2 - 0.4431 = -1.6431$, while the negative ELBO used as loss is $1.6431$. If the encoder collapsed to the prior ($\mu=0,\sigma^2=1$), the KL term would be zero and the optimization pressure would shift entirely to reconstruction [1][2].

> [!warning] Production / technical rigor note
> In practice the encoder outputs $\log\sigma^2$ rather than $\sigma^2$ to guarantee positivity and numerical stability; the decoder often outputs the parameters of a Bernoulli or discretized-logistic distribution for pixels, in which case the reconstruction term is a cross-entropy rather than a Gaussian squared error. The Gaussian form in Equation 8 assumes a fixed decoder variance $\sigma^2 I$; if the decoder variance is learned, it changes the balance between the two ELBO terms and should be reported.

---

## 4. A minimal trainable VAE in PyTorch

The code below implements a diagonal-Gaussian encoder, a Bernoulli decoder, the closed-form KL in Equation 9, the reparameterization trick in Equation 10, and the negative ELBO loss for flattened binary images.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

torch.manual_seed(0)
device = "cuda" if torch.cuda.is_available() else "cpu"

class VAE(nn.Module):
    def __init__(self, x_dim=784, z_dim=16, hidden=256):
        super().__init__()
        self.enc = nn.Sequential(nn.Linear(x_dim, hidden), nn.ReLU())
        self.enc_mu = nn.Linear(hidden, z_dim)
        self.enc_logvar = nn.Linear(hidden, z_dim)
        self.dec = nn.Sequential(
            nn.Linear(z_dim, hidden), nn.ReLU(),
            nn.Linear(hidden, x_dim),
        )

    def encode(self, x):
        h = self.enc(x)
        return self.enc_mu(h), self.enc_logvar(h).clamp(-8, 8)

    def reparameterize(self, mu, logvar):
        std = torch.exp(0.5 * logvar)
        eps = torch.randn_like(std)
        return mu + std * eps

    def forward(self, x):
        mu, logvar = self.encode(x)
        z = self.reparameterize(mu, logvar)
        logits = self.dec(z)
        recon = F.binary_cross_entropy_with_logits(logits, x, reduction="none").sum(dim=-1)
        kl = 0.5 * (mu.pow(2) + logvar.exp() - 1.0 - logvar).sum(dim=-1)
        return (recon + kl).mean()  # negative ELBO

model = VAE().to(device)
opt = torch.optim.Adam(model.parameters(), lr=1e-3)

# x_batch: float tensor of shape [B, 784] with values in {0, 1}.
x_batch = (torch.rand(64, 784, device=device) > 0.5).float()
loss = model(x_batch)
opt.zero_grad(); loss.backward(); opt.step()
print("negative ELBO:", loss.item())
```

The encoder outputs `logvar`, the reparameterization keeps the sampling path differentiable, and the loss sums pixel-wise Bernoulli negative log-likelihood plus the analytic KL. Sampling new data requires only drawing $z\sim\mathcal{N}(0,I)$ and passing it through `model.dec(z)` with a sigmoid probability [1][2].

---

## 5. Posterior collapse and the $\beta$-VAE trade-off

A common failure mode of VAE training is **posterior collapse**: the encoder learns $q(z\mid x,\theta)\approx p(z)=\mathcal{N}(0,I)$ for every $x$, the KL term goes to zero, and the decoder ignores $z$, producing blurry unconditional samples [1][2]. This happens when the decoder is powerful enough to model the data without the latent code, or when the KL term dominates early in training and switches the latent channel off. The inverse failure is a latent space with high KL but poor reconstruction — the encoder memorizes per-example codes that do not generalize.

| Objective balance | Encoder behavior | Decoder behavior | Typical symptom |
|---|---|---|---|
| Low KL weight ($\beta<1$) | Near-injective codes, high mutual information | Relies heavily on $z$ | Sharp reconstructions, irregular prior, poor unconditional samples |
| High KL weight ($\beta>1$) | Collapses toward prior | Ignores $z$ | Zero KL, unconditional blur, low latent information |
| Balanced objective | Matches posterior approximation | Uses broad latent structure | Reconstructions and prior samples both plausible |

*Table 1: The reconstruction–KL trade-off in VAEs; raising the KL weight above one is the $\beta$-VAE intervention, and lowering it below one trades prior regularity for reconstruction fidelity.*

The $\beta$-VAE family multiplies the KL term by a coefficient $\beta$ to emphasize disentanglement and prior regularity; the effect is a controlled pressure toward simpler, more independent latent dimensions at the cost of reconstruction detail. Annelated (cyclical) KL schedules and free-bits variants mitigate collapse by slowly ramping the KL weight or forcing a minimum per-dimension KL, and modern latent-variable models often use a weaker decoder or a learned prior to keep latent codes informative [1][2].

> [!question]- Think first: Why does a very powerful autoregressive decoder often trigger posterior collapse in a VAE?
> **Solution:** If the decoder can model $p(x\mid z)$ nearly independently of $z$, the reconstruction term is already low for any latent code, so the optimizer minimizes the KL term by setting $q(z\mid x)=p(z)$. The latent channel carries no gradient signal and collapses to the prior.

**Bad:** "Increase model capacity to fix blurry VAE samples." **Good:** "Check the reconstruction–KL balance first: if KL is near zero, the encoder is collapsed and more decoder capacity worsens the problem."

---

## 6. VAE in the generative-model landscape

Compared with the GAN and flow families of [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|Chapter 15–16]], the VAE provides a principled likelihood lower bound, a smooth and compact latent space useful for interpolation and representation learning, and a stable training objective, but its one-sample likelihood estimate is loose and its samples tend to be blurrier than adversarial or diffusion samples [2]. The ELBO derivation reappears almost unchanged in [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|Chapter 18]] for diffusion models, where the encoder is fixed rather than learned. For broader coverage of latent-variable and diffusion systems, see [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative Models, Multimodal AI, and Diffusion]].

---

## Key takeaways

- The marginal likelihood $p(x\mid\phi)=\int p(x\mid z,\phi)p(z)\,dz$ of a nonlinear latent-variable model is intractable.
- Jensen's inequality with an arbitrary proposal yields the ELBO $\int q(z)\log[p(x,z)/q(z)]\,dz \le \log p(x)$.
- The exact gap is $D_{\mathrm{KL}}[q(z\mid x)\,\|\,p(z\mid x)]$, so the bound is tight when the proposal equals the true posterior.
- The operational form is expected reconstruction log-likelihood minus $D_{\mathrm{KL}}[q(z\mid x)\,\|\,p(z)]$, with a closed-form Gaussian KL.
- Amortized inference trains one encoder network $q(z\mid x,\theta)$ shared across all data points.
- The reparameterization trick $z=\mu+\sigma\odot\epsilon$ makes sampling differentiable with respect to encoder parameters.
- Posterior collapse occurs when the KL term drives $q(z\mid x)$ to the prior and the decoder ignores the latent code; $\beta$-VAE and free-bits schedules control the trade-off.
- VAEs trade sample sharpness and exact likelihood for stable training, a smooth latent space, and a principled lower bound.

---

## Chapter exam

Pass bar: reach at least 6 of 8 correct, with full derivations where asked, before moving to [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]].

### Question 1

Starting from $\log p(x\mid\phi)$, derive the ELBO using Jensen's inequality and identify exactly where the inequality is applied.

> [!success]- Show solution
> **Answer:** Write $\log\int p(x,z\mid\phi)\,dz = \log\int q(z)\frac{p(x,z\mid\phi)}{q(z)}\,dz$ and apply Jensen's inequality $\log\mathbb{E}_{q}[\cdot]\ge \mathbb{E}_{q}\log[\cdot]$ to the positive integrand $p(x,z)/q(z)$, obtaining $\int q(z)\log\frac{p(x,z\mid\phi)}{q(z)}\,dz$.
>
> **Why:** Division and multiplication by $q(z)$ leaves the integral unchanged because $\int q=1$. The concavity of $\log$ gives the lower bound, and the gap to $\log p(x)$ is exactly $D_{\mathrm{KL}}[q(z)\,\|\,p(z\mid x,\phi)]$.

### Question 2

Prove that the ELBO is tight if and only if $q(z\mid x)=p(z\mid x,\phi)$.

> [!success]- Show solution
> **Answer:** From the decomposition $\mathrm{ELBO}=\log p(x)-D_{\mathrm{KL}}[q\,\|\,p(z\mid x)]$ and the fact that KL is zero iff the two distributions are equal almost everywhere, equality holds iff $q(z\mid x)=p(z\mid x,\phi)$.
>
> **Why:** The KL divergence is nonnegative and vanishes only for identical distributions. Any mismatch produces a positive gap that no choice of $\phi$ can remove at fixed $q$.

### Question 3

Compute the KL term for a 2D diagonal Gaussian proposal with $\mu=(0,1)$ and $\sigma^2=(1,0.25)$ against a standard normal prior.

> [!success]- Show solution
> **Answer:** $D_{\mathrm{KL}}=\tfrac{1}{2}\sum_j(\mu_j^2+\sigma_j^2-1-\log\sigma_j^2)=\tfrac{1}{2}[(0+1-1-0)+(1+0.25-1-\log 0.25)]=\tfrac{1}{2}(0+0.25+1.3863)=0.8181$.
>
> **Why:** The closed-form KL for diagonal Gaussians sums independent one-dimensional terms. Dimension one is already standard normal so contributes zero; dimension two contributes the full deviation.

### Question 4

A VAE is trained on images and produces realistic reconstructions from the test set but nonsense when sampling $z\sim\mathcal{N}(0,I)$. What is the likely diagnosis and what would you inspect first?

> [!success]- Show solution
> **Answer:** The aggregate posterior $q(z)=\mathbb{E}_x[q(z\mid x)]$ probably does not match the prior, so prior samples fall in low-density regions the decoder never saw. Inspect the per-dimension KL terms and compare the aggregate posterior moments with $\mathcal{N}(0,I)$; also check whether training is early or the KL weight is too low.
>
> **Why:** The ELBO penalizes $q(z\mid x)$ to the prior pointwise, but if the weight is too small or training is short, the encoder can use a subset of latent space while leaving prior mass in unused regions. Tightening KL, annealing, or using a learned prior aligns the aggregate posterior with the sampling distribution.

### Question 5

Explain why direct sampling $\hat{z}\sim\mathcal{N}(\mu,\sigma^2)$ blocks gradients to the encoder and how the reparameterization trick resolves this.

> [!success]- Show solution
> **Answer:** Sampling from a parameterized distribution is a nondifferentiable stochastic operation; no derivative of the sample with respect to $\mu$ or $\sigma$ is available. Writing $\hat{z}=\mu+\sigma\odot\epsilon$ with $\epsilon\sim\mathcal{N}(0,I)$ makes $\hat{z}$ a differentiable function of $\mu$ and $\sigma$, so the pathwise gradient estimator can flow through the encoder.
>
> **Why:** The distribution of $\mu+\sigma\epsilon$ is identical to $\mathcal{N}(\mu,\sigma^2)$, but now randomness enters only through the parameter-independent noise $\epsilon$. This produces lower variance than score-function (REINFORCE) estimators and enables standard backpropagation.

### Question 6

Why does the VAE encoder factor as $q(z\mid x,\theta)$ rather than a single $q(z\mid\theta)$?

> [!success]- Show solution
> **Answer:** The true posterior $p(z\mid x,\phi)$ depends on the observation, so a single data-independent proposal cannot be tight for more than one $x$. The encoder amortizes inference by mapping each $x$ to its own Gaussian parameters with shared weights.
>
> **Why:** Tightness requires $q(z\mid x)=p(z\mid x,\phi)$ for every $x$. Amortization shares statistical strength across the dataset while allowing per-example posteriors, at the cost of an approximation gap when one network cannot perfectly represent every posterior.

### Question 7

A colleague changes the decoder to a much deeper network and observes training loss dropping while KL falls to $10^{-4}$. Explain the mechanism and propose two concrete fixes.

> [!success]- Show solution
> **Answer:** This is posterior collapse: the powerful decoder models $x$ without $z$, so minimizing KL drives $q(z\mid x)$ to the prior and the latent channel becomes uninformative. Fixes include KL annealing or free-bits (forcing a minimum per-dimension KL), weakening the decoder or adding dropout, or using $\beta<1$ early in training.
>
> **Why:** Reconstruction and KL compete; a decoder that ignores $z$ makes $\log p(x\mid z,\theta)$ insensitive to $z$, removing any gradient incentive to keep latent information. Constraining decoder capacity or imposing a KL floor restores the information channel.

### Question 8

Compare the VAE and a normalizing flow on the same image dataset in terms of what each objective guarantees. Which would you choose for exact density-based outlier detection and why?

> [!success]- Show solution
> **Answer:** A normalizing flow provides exact log-likelihoods for any test point, so it is the right choice for calibrated outlier detection; a VAE optimizes only a lower bound whose tightness varies with the quality of the approximate posterior, so its reported likelihoods are not calibrated.
>
> **Why:** The flow's change-of-variables formula gives an unbiased exact density, while the VAE's ELBO differs from $\log p(x)$ by $D_{\mathrm{KL}}[q(z\mid x)\,\|\,p(z\mid x)]$, which is unknown per example. The VAE remains preferable when a compact, smooth latent space or fast one-pass sampling matters more than density calibration.

---

## References

[1] Kingma, D. P., & Welling, M. (2013). *Auto-Encoding Variational Bayes.* arXiv:1312.6114. https://arxiv.org/abs/1312.6114 — Introduces amortized variational inference, the reparameterization trick, and the VAE training objective.

[2] Prince, S. J. D. (2023/2026). *Understanding Deep Learning.* MIT Press, ISBN 978-0-262-04864-4. — Primary source for Chapter 17: latent-variable models, ELBO derivation, variational approximation, and VAE implementation.

[3] Dempster, A. P., Laird, N. M., & Rubin, D. B. (1977). *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B, 39(1), 1–38. — Classical expectation–maximization formulation for latent-variable likelihoods that variational inference generalizes.

---

**Next chapter:** [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|03 — Diffusion models and score matching]] reuses the same ELBO machinery with a fixed noising encoder to turn denoising into state-of-the-art generation.
