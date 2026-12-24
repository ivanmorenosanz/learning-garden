---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapters 14–16"
  - "Goodfellow et al. (2014), Generative Adversarial Networks, arXiv:1406.2661"
  - "Arjovsky et al. (2017), Wasserstein GAN, arXiv:1701.07875"
  - "Dinh et al. (2016), Density estimation using Real NVP, arXiv:1605.08803"
  - "Kingma & Dhariwal (2018), Glow: Generative Flow with Invertible 1x1 Convolutions, arXiv:1807.03039"
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative Models, RL, and Theory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative Models, Multimodal AI, and Diffusion]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|02 — Variational autoencoders and the ELBO]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|03 — Diffusion models and score matching]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - generative-models
  - gans
  - normalizing-flows
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Generative Models, GANs, and Normalizing Flows

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative Models, RL, and Theory]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/04_Graph_Neural_Networks|04 — Graph neural networks]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|02 — Variational autoencoders and the ELBO]]

> [!abstract] Abstract
> Unsupervised generative modeling asks a network to synthesize new samples from an unlabeled dataset, and every family makes a different trade-off between sample quality, coverage, latent structure, and the ability to evaluate a density. This chapter builds the taxonomy of explicit versus implicit density models, defines quality metrics such as the inception score, Fréchet inception distance, and manifold precision/recall, and then derives the two foundational explicit and implicit families of *Understanding Deep Learning* Chapters 14–16. Generative adversarial networks replace a likelihood with a two-player minimax game whose optimum minimizes the Jensen–Shannon divergence over the data distribution [2][1]; Wasserstein GANs swap that divergence for the earth-mover distance to restore gradients when supports barely overlap [3][1]. Normalizing flows instead compose invertible maps with tractable triangular Jacobians, giving exact log-likelihoods through the change-of-variables formula and practical coupling layers [4][5].

**In one sentence:** A generative model is a learned sampler, and the two classical extremes are implicit adversarial games that can only draw samples (GANs) and explicit invertible transforms that can both sample and score exact densities (normalizing flows).

**If you remember only one thing:** GANs trade likelihood for sharp implicit samples and suffer from unstable, non-covering training because Jensen–Shannon gradients vanish when distributions are disjoint, while normalizing flows trade architectural freedom for exact probabilities because every layer must be a bijection with a cheap Jacobian determinant.

> [!info] New to generative models?
> Imagine a forger trying to paint counterfeit banknotes while an inspector learns to spot fakes. Neither knows the "true" printing process; the forger improves only by reacting to the inspector's mistakes. That is a GAN. A normalizing flow is more like a reversible origami contract: every fold can be unfolded exactly, so you can measure precisely how much paper area each fold stretched.

```mermaid
flowchart TD
    U["Unsupervised learning: data x, no labels"] --> G["Generative models: synthesize new x"]
    G --> I["Implicit density: GANs"]
    G --> P["Probabilistic generative models: assign Pr(x)"]
    P --> L["Latent-variable models: z -> x"]
    L --> F["Normalizing flows: exact likelihood, invertible"]
    L --> V["Variational autoencoders: ELBO lower bound"]
    L --> D["Diffusion models: denoise over many steps"]
    P --> A["Autoregressive decoders: chain rule over tokens"]
    I --> M["Minimax game: generator vs discriminator"]
```

*Figure 1: Taxonomy of unsupervised generative models in Understanding Deep Learning Chapter 14, showing the split between implicit-density models (GANs) and probabilistic models that also evaluate $\Pr(x)$ through latent variables, autoregressive factorization, or denoising.*

---

## 1. Taxonomy of unsupervised and generative models

Unsupervised learning trains on a dataset $\{x_i\}_{i=1}^{I}$ without labels, and generative models restrict attention to learning a process that produces new examples with similar statistics. Latent-variable models introduce an unseen $z$ that captures the essential structure of $x$; models that map $z \to x$ start from a simple prior $\Pr(z)$, draw a latent sample, and push it through a network to obtain a new data point [1]. This direction is generative, whereas models that map $x \to z$ (such as $k$-means clustering) compress or explain observations.

Probabilistic generative models go one step further and assign a probability $\Pr(x|\phi)$ to every observed point, trained by minimizing the negative log-likelihood over the dataset:

$$\mathcal{L}[\phi] = -\sum_{i=1}^{I} \log \Pr(x_i \mid \phi) \tag{1}$$

- $\mathcal{L}[\phi]$ — training loss for model parameters $\phi$;
- $x_i$ — the $i$-th training example;
- $\Pr(x_i\mid\phi)$ — model density evaluated at $x_i$.

Because densities integrate to one, raising probability near the training data forces mass down elsewhere, so likelihood implicitly penalizes implausible regions and gives a quantitative model comparison on held-out data [1]. GANs belong to the implicit subclass: they define only a sampling procedure $x^{*}=g[z,\theta]$ and never expose a normalized density.

> [!note] Formal definition
> **Explicit density model:** a model that provides an evaluable $\Pr(x|\phi)$ or a bound on it. **Implicit density model:** a model that provides samples from a learned distribution without an evaluable density. **Latent-variable model:** any model that introduces a latent $z$ with a known prior $\Pr(z)$ and a mapping between $z$ and $x$.

The canonical taxonomy, metrics, and architecture survey is maintained in the atomic note [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative Models, Multimodal AI, and Diffusion]].

---

## 2. What makes a good generative model, and how to measure it

The book lists six desirable properties: efficient sampling, high sample quality, coverage of the full data distribution, a well-behaved latent space, a disentangled latent space, and efficient likelihood evaluation [1]. No single family satisfies all six, and Table 1 summarizes the qualitative trade-offs from Chapter 14.

| Property | GAN | VAE | Normalizing flow | Diffusion |
|---|---|---|---|---|
| Efficient sampling | Yes (single pass) | Yes (single pass) | Yes (single pass) | No (many steps) |
| High sample quality | Yes | Moderate | Moderate | Yes |
| Coverage | Poor (mode collapse) | Partial | Good | Good |
| Well-behaved latent space | Yes | Partial | Yes | Poor |
| Disentangled latent space | Uncertain | Partial | Partial | No |
| Efficient exact likelihood | Not applicable | No (bound) | Yes | No (bound) |

*Table 1: Qualitative trade-offs of the four generative families in Understanding Deep Learning Chapter 14; entries follow the book's subjective assessment in Figure 14.3.*

Quantitative evaluation in image generation relies on four metrics. **Test likelihood** is the principled criterion for probabilistic models but is unavailable for GANs and only bounded for VAEs and diffusion; normalizing flows are the only family with exact, cheap likelihoods. The **inception score (IS)** uses a pretrained ImageNet classifier $p(y\mid x^{*})$ and rewards both sharp per-sample class predictions and uniform class usage across samples:

$$\mathrm{IS} = \exp\!\left(\frac{1}{I}\sum_{i=1}^{I} D_{\mathrm{KL}}\!\left[p(y\mid x_i^{*})\,\|\,p(y)\right]\right), \qquad p(y)=\frac{1}{I}\sum_{i=1}^{I} p(y\mid x_i^{*}) \tag{2}$$

- $x_i^{*}$ — generated sample $i$;
- $p(y\mid x_i^{*})$ — classifier's class distribution for sample $i$;
- $p(y)$ — average class distribution across the generated batch;
- $D_{\mathrm{KL}}$ — Kullback–Leibler divergence.

IS can be gamed by producing one perfect example per class and is sensitive to the classifier weights. The **Fréchet inception distance (FID)** embeds real and generated images in the deepest pooling layer of Inception and fits a multivariate Gaussian to each set, reporting the Fréchet distance between those Gaussians; it rewards diversity within classes but ignores any visual information the classifier discarded. **Manifold precision and recall** separate realism from coverage by approximating each distribution's support as the union of hyperspheres around its samples, where each radius is the distance to the $k$-th nearest neighbor: precision is the fraction of generated samples that fall inside the real manifold, and recall is the fraction of real samples that fall inside the generated manifold [1].

> [!warning] Production / technical rigor note
> IS and FID are sample statistics over a fixed feature extractor, not estimates of the true density ratio. Small changes in Inception weights, image resizing, or sample size shift FID by several points, so FID numbers are only comparable when preprocessing, feature extractor, and $N$ are fixed. The book's warnings about FID ignoring fine-grained details remain true for modern text-to-image systems, where distributional metrics must be paired with human or model-based preference evaluation.

---

## 3. Generative adversarial networks

A GAN pairs a **generator** $g[z,\theta]$ that maps noise $z\sim \mathcal{N}(0,I)$ to samples $x^{*}$, and a **discriminator** $f[x,\phi]$ that outputs the estimated probability that $x$ is real [2]. The discriminator is trained to separate real from fake; the generator is trained to make the discriminator err. In the original formulation, the discriminator maximizes $\mathbb{E}_{x\sim p_{\text{data}}}[\log f(x)] + \mathbb{E}_{z}[\log(1-f(g(z)))]$ and the generator minimizes the complementary term, so the combined game is:

$$\min_{\theta}\max_{\phi}\; \mathbb{E}_{x\sim p_{\text{data}}}\!\left[\log f[x,\phi]\right] + \mathbb{E}_{z\sim p(z)}\!\left[\log\!\left(1 - f[g[z,\theta],\phi]\right)\right] \tag{3}$$

- $\theta$ — generator parameters;
- $\phi$ — discriminator parameters;
- $p_{\text{data}}$ — true data distribution;
- $p(z)$ — noise prior (usually standard normal).

For a fixed generator, the optimal discriminator is $f^{*}(x)=p_{\text{data}}(x)/\left(p_{\text{data}}(x)+p_{g}(x)\right)$. Substituting it back into Equation 3 leaves a function that differs from the Jensen–Shannon divergence $D_{\mathrm{JS}}[p_{g}\,\|\,p_{\text{data}}]$ only by constants [1]:

$$D_{\mathrm{JS}}[p_{g}\,\|\,p_{\text{data}}] = \tfrac{1}{2}D_{\mathrm{KL}}\!\left[p_{g}\,\Big\|\,\tfrac{p_{g}+p_{\text{data}}}{2}\right] + \tfrac{1}{2}D_{\mathrm{KL}}\!\left[p_{\text{data}}\,\Big\|\,\tfrac{p_{g}+p_{\text{data}}}{2}\right] \tag{4}$$

- $p_g$ — distribution induced by the generator;
- $p_{\text{data}}$ — true data distribution.

The first KL term penalizes generated mass where no real data exists (quality), and the second penalizes real data regions the generator fails to cover (coverage). At the global optimum $p_g=p_{\text{data}}$, the JS divergence is zero and the discriminator becomes indifferent with $f(x)=\tfrac{1}{2}$ everywhere [1].

### 3.1 Training instability, mode collapse, and Wasserstein GANs

When generated and real samples are separated in a low-dimensional support, the discriminator saturates and the generator's gradient vanishes, so learning stalls or oscillates wildly [3]. **Mode collapse** is the dual failure: the generator maps many $z$ values to a few plausible points and drops other training modes, which can still earn reasonable sample-quality scores while destroying coverage [1]. Practical stabilizers include minibatch discrimination (letting the discriminator compare samples within a batch), progressive growing (training $4\times4$ images before adding upsampling layers), and truncation (rejecting $z$ values beyond $\tau$ standard deviations to trade diversity for quality) [1].

The **Wasserstein GAN (WGAN)** replaces the JS divergence with the earth-mover distance, which remains continuous even when supports do not overlap [3]:

$$D_{w}[p_{\text{data}}, q] = \max_{f:\,\|f\|_{L}\le 1}\; \mathbb{E}_{x\sim p_{\text{data}}}[f[x]] - \mathbb{E}_{x^{*}\sim q}[f[x^{*}]] \tag{5}$$

- $D_w$ — Wasserstein distance;
- $f$ — any function with Lipschitz constant at most one;
- $q$ — generator distribution $p_g$.

In a neural-network discriminator (now called the *critic*), the Lipschitz constraint is enforced by weight clipping or by a gradient penalty $\lambda(\|\nabla_{\hat{x}} f[\hat{x}]\|_2 - 1)^2$ on interpolated points $\hat{x}$ (WGAN-GP). The critic produces a meaningful scalar loss that correlates with sample quality and supplies gradients even when the generator and data distributions are far apart [3].

### 3.2 Minimal adversarial training step

The following PyTorch sketch implements one generator and critic update against a 1D or flattened-input distribution, showing the alternating schedule and detach discipline that GAN training requires.

```python
import torch
import torch.nn as nn

torch.manual_seed(0)
device = "cuda" if torch.cuda.is_available() else "cpu"

gen = nn.Sequential(nn.Linear(16, 64), nn.ReLU(), nn.Linear(64, 2)).to(device)
critic = nn.Sequential(nn.Linear(2, 64), nn.ReLU(), nn.Linear(64, 1)).to(device)

opt_g = torch.optim.Adam(gen.parameters(), lr=1e-3, betas=(0.5, 0.999))
opt_c = torch.optim.Adam(critic.parameters(), lr=1e-3, betas=(0.5, 0.999))

# Real data: two-mode Gaussian mixture.
def sample_real(n):
    centers = torch.tensor([[-2.0, 0.0], [2.0, 0.0]], device=device)
    idx = torch.randint(0, 2, (n,), device=device)
    noise = 0.3 * torch.randn(n, 2, device=device)
    return centers[idx] + noise

for step in range(2000):
    real = sample_real(128)

    # Critic step: maximize E[f(real)] - E[f(fake)] with small L2 penalty on weights.
    z = torch.randn(128, 16, device=device)
    fake = gen(z).detach()
    c_loss = critic(fake).mean() - critic(real).mean()
    opt_c.zero_grad(); c_loss.backward(); opt_c.step()
    for p in critic.parameters():
        p.data.mul_(0.999)  # crude weight clipping toward small norms

    # Generator step: minimize -E[f(fake)].
    z = torch.randn(128, 16, device=device)
    g_loss = -critic(gen(z)).mean()
    opt_g.zero_grad(); g_loss.backward(); opt_g.step()
```

> [!question]- Think first: If the generator's distribution has no overlap with the real data, why does the standard GAN generator gradient approach zero?
> **Solution:** The optimal discriminator is saturated at one on real data and zero on fake data, so $\log(1-f(g(z)))$ has near-zero derivative with respect to $g(z)$. The JS divergence has vanishing gradient in disjoint support, whereas the Wasserstein critic retains a slope because its Lipschitz constraint prevents saturation.

That saturation argument explains the appeal of the Wasserstein critic, but it says nothing about whether a low-scoring generator actually covers the dataset. Consider the next evaluation question.

> [!question]- Think first: A GAN achieves FID 5.0 while a neighbor gets FID 8.0. Does the first model necessarily cover the dataset better?
> **Solution:** No. FID mixes quality and coverage, and a mode-collapsed generator can still achieve low FID if its few modes are very realistic. Manifold precision/recall or per-mode coverage diagnostics are needed to separate realism from recall.

---

## 4. Normalizing flows

A normalizing flow constructs a complex density by transporting a simple base density such as $\mathcal{N}(0,I)$ through an invertible neural network $x=f[z,\phi]$ [4][5]. For a 1D transform, the change-of-variables formula states:

$$\Pr(x\mid\phi) = \left|\frac{\partial f[z,\phi]}{\partial z}\right|^{-1}\Pr(z), \qquad z = f^{-1}[x,\phi] \tag{6}$$

- $f[z,\phi]$ — invertible forward map from latent to data space;
- $f^{-1}[x,\phi]$ — normalizing direction from data to latent space;
- $\partial f/\partial z$ — local derivative measuring how much the map stretches the domain.

If a small change of input causes a larger change in output, the density shrinks, so the inverse Jacobian magnitude scales probability. In $D$ dimensions, the derivative becomes the $D\times D$ Jacobian $J=\partial f[z,\phi]/\partial z$, and its absolute determinant measures the local volume change:

$$\Pr(x\mid\phi) = \left|\det \frac{\partial f[z,\phi]}{\partial z}\right|^{-1}\Pr(z) \tag{7}$$

Training maximizes likelihood, or equivalently minimizes:

$$\hat{\phi} = \arg\min_{\phi}\sum_{i=1}^{I}\left[\log\left|\det \frac{\partial f[z_i,\phi]}{\partial z_i}\right| - \log \Pr(z_i)\right], \qquad z_i=f^{-1}[x_i,\phi] \tag{8}$$

- $x_i$ — training example $i$;
- $z_i$ — its exact inverse latent code;
- $\Pr(z_i)$ — base density evaluated at $z_i$.

Because the flow is a composition $x=f_K\circ\cdots\circ f_1[z]$, the determinant factors over layers:

$$\left|\det\frac{\partial f}{\partial z}\right| = \prod_{k=1}^{K}\left|\det\frac{\partial f_k[h_{k-1},\phi_k]}{\partial h_{k-1}}\right| \tag{9}$$

- $f_k$ — the $k$-th invertible layer;
- $h_{k-1}$ — activation entering layer $k$ (with $h_0=z$).

This factorization is what makes flows tractable, but it demands four design properties from every layer: expressiveness, invertibility, fast inversion, and fast Jacobian-log-det computation [1].

### 4.1 Invertible layers: linear, coupling, and Glow

A linear flow $f[h]=\beta+\Omega h$ is invertible iff $\Omega$ is nonsingular, with inverse $O(D^3)$ cost and determinant $\det\Omega$; restricting $\Omega$ to triangular or diagonal forms cuts cost to $O(D)$ or $O(D^2)$ but restricts expressiveness. Elementwise flows $h'_d=f_d(h_d)$ are trivially invertible with diagonal Jacobians but never mix dimensions.

The breakthrough is the **affine coupling layer** of RealNVP [4]. Split $h\in\mathbb{R}^D$ into $h_{1:d}$ and $h_{d+1:D}$, and set:

$$h'_{1:d} = h_{1:d}, \qquad h'_{d+1:D} = h_{d+1:D}\odot\exp(s[h_{1:d}]) + t[h_{1:d}] \tag{10}$$

- $s[\cdot], t[\cdot]$ — arbitrary scale and translation networks, which need not be invertible;
- $\odot$ — elementwise product.

The inverse is immediate and uses the same networks: $h_{1:d}=h'_{1:d}$ and $h_{d+1:D}=(h'_{d+1:D}-t[h'_{1:d}])\odot\exp(-s[h'_{1:d}])$. The Jacobian is block-triangular with identity on the top-left and $\mathrm{diag}(\exp s)$ on the bottom-right, so its log-determinant is simply $\sum_j s_j[h_{1:d}]$ — no $D\times D$ determinant is ever formed [4]. Alternating which half is transformed (and permuting or mixing dimensions between layers) lets all dimensions interact. **Glow** generalizes the permutation to an invertible $1\times1$ convolution (a learned channel-mixing matrix factorized via LU to keep determinant cost linear in channels) and uses actnorm layers for per-channel affine normalization, enabling high-resolution image likelihoods [5].

The following PyTorch module implements a full affine coupling block with a channel-flip permutation and the exact log-det used in Equation 9.

```python
import torch
import torch.nn as nn

class AffineCoupling(nn.Module):
    def __init__(self, dim, hidden=64):
        super().__init__()
        self.split = dim // 2
        self.net = nn.Sequential(
            nn.Linear(self.split, hidden), nn.ReLU(),
            nn.Linear(hidden, hidden), nn.ReLU(),
            nn.Linear(hidden, 2 * (dim - self.split)),
        )

    def forward(self, x):
        x1, x2 = x[:, :self.split], x[:, self.split:]
        s, t = self.net(x1).chunk(2, dim=-1)
        s = torch.tanh(s) * 2.0            # bound scale for numerical stability
        y2 = x2 * torch.exp(s) + t
        log_det = s.sum(dim=-1)
        return torch.cat([x1, y2], dim=-1), log_det

    def inverse(self, y):
        y1, y2 = y[:, :self.split], y[:, self.split:]
        s, t = self.net(y1).chunk(2, dim=-1)
        s = torch.tanh(s) * 2.0
        x2 = (y2 - t) * torch.exp(-s)
        return torch.cat([y1, x2], dim=-1)

class Flow(nn.Module):
    def __init__(self, dim=4, layers=4):
        super().__init__()
        self.layers = nn.ModuleList([AffineCoupling(dim) for _ in range(layers)])
        self.register_buffer("perm", torch.arange(dim - 1, -1, -1))

    def log_prob(self, x):
        z, log_det = x, torch.zeros(x.shape[0])
        for layer in self.layers:
            z, ld = layer(z)
            log_det = log_det + ld
            z = z[:, self.perm]
        base = -0.5 * (z ** 2 + torch.log(torch.tensor(2 * torch.pi))).sum(dim=-1)
        return base + log_det

flow = Flow(dim=4)
x = torch.randn(8, 4)
loss = -flow.log_prob(x).mean()
loss.backward()
```

> [!warning] Production / technical rigor note
> The Jacobian log-det in a coupling layer is computed in the forward (data-generating) direction, and the log-probability uses that forward log-det while the inverse pass is used only to recover $z$. Mixing up the sign (subtracting instead of adding $\log|\det|$) silently trains a model that fits the inverse density. Also bound the scale $s$ (as the `tanh` above does); unbounded scales overflow during training.

That directional convention is the main bookkeeping trap when implementing flow likelihoods. Have you internalized why coupling layers can stay expressive?
> [!question]- Think first: Why must the two subnetworks $s$ and $t$ inside an affine coupling layer *not* be invertible?
> **Solution:** They only transform the unchanged half. Inversion recovers the untouched half first, then re-evaluates the same networks to undo the affine transform of the other half. That is why expressive arbitrary networks can be used inside a bijective layer.

---

## 5. Comparing the two families in practice

GANs remain attractive when single-step sampling speed matters and the data are perceptual (images, audio), and architectures such as StyleGAN add style-based latent modulation and progressive resolution to push image fidelity, while discriminator-side techniques such as spectral normalization stabilize training [1]. Flows are attractive when exact likelihoods, invertibility, latent-space manipulation, or density-based anomaly scoring matter, such as in scientific density estimation and exact latent-variable inference, at the price of architectural constraints, memory for activations, and equal latent/data dimensionality unless multi-scale partitioning is used [4][1].

**Bad:** "A GAN with low FID has learned the data distribution." **Good:** "A GAN with low FID produces realistic samples, but unless coverage and recall are measured separately, mode collapse remains possible." Likewise, **Bad:** "Any invertible network is a normalizing flow." **Good:** "A normalizing flow is an invertible network whose Jacobian determinant is cheap enough to evaluate inside the likelihood objective."

The likelihood-free versus likelihood-based split recurs across [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|the next chapter]] (VAEs optimize a likelihood lower bound) and [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|diffusion models]] (a multi-step variational chain).

---

## Key takeaways

- Unsupervised generative models either provide an implicit sampler (GAN) or an explicit density, and likelihood-based models train by minimizing negative log-likelihood $\mathcal{L}[\phi]=-\sum_i \log \Pr(x_i\mid\phi)$.
- The six desirable properties — sampling efficiency, quality, coverage, latent smoothness, disentanglement, and likelihood efficiency — cannot all be maximized by one family.
- FID and inception score are image-specific, feature-extractor-dependent metrics; precision/recall separates sample realism from distribution coverage.
- The GAN minimax objective attains its optimum when $p_g=p_{\text{data}}$, at which point the discriminator is $1/2$ everywhere and the game minimizes the Jensen–Shannon divergence.
- Standard GAN training is unstable because JS gradients vanish under disjoint supports; Wasserstein GANs replace JS with the earth-mover distance and enforce a Lipschitz critic via weight clipping or a gradient penalty.
- Normalizing flows compute exact densities through the change-of-variables formula $\Pr(x)=\left|\det \partial f/\partial z\right|^{-1}\Pr(z)$.
- Affine coupling layers (RealNVP) and invertible $1\times1$ convolutions (Glow) make the log-determinant cheap by construction.
- Coverage (mode collapse) and architectural expressiveness (bijectivity constraints) are the central failure modes to diagnose for GANs and flows respectively.

---

## Chapter exam

Pass bar: reach at least 6 of 8 correct and explain every mechanism before moving to [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]].

### Question 1

A discriminator outputs constant $0.5$ on every real and generated sample at the end of GAN training. What does this imply about $p_g$ relative to $p_{\text{data}}$, and is this outcome achievable in practice?

> [!success]- Show solution
> **Answer:** It implies the optimal discriminator cannot distinguish real from fake, so $p_g=p_{\text{data}}$ and the JS divergence is zero.
>
> **Why:** The optimal discriminator for fixed $p_g$ is $p_{\text{data}}/(p_{\text{data}}+p_g)$, which equals $0.5$ only when the densities match pointwise. In practice exact equality is rare; a critic near $0.5$ can also indicate a capacity-limited or regularized discriminator, so it is evidence of convergence only together with coverage diagnostics.

### Question 2

Derive the optimal discriminator $f^{*}(x)$ for the standard GAN objective in Equation 3 and show why substituting it yields the JS divergence.

> [!success]- Show solution
> **Answer:** For fixed $p_g$, pointwise maximization gives $f^{*}(x)=p_{\text{data}}(x)/(p_{\text{data}}(x)+p_g(x))$; substituting yields $2D_{\mathrm{JS}}[p_{\text{data}}\,\|\,p_g] - 2\log 2$.
>
> **Why:** The integrand $p_{\text{data}}\log f + p_g\log(1-f)$ is maximized by setting its derivative $p_{\text{data}}/f - p_g/(1-f)$ to zero. The resulting expression splits into two KL divergences of each distribution against their average, which is exactly the JS divergence up to constants.

### Question 3

A colleague proposes evaluating a normalizing flow on 32×32 images with full $32\times32\times3$ dimensional permutation matrices between coupling layers. What is the computational bottleneck and what do RealNVP and Glow do instead?

> [!success]- Show solution
> **Answer:** Dense linear layers and full permutations require $O(D^3)$ determinant/inversion with $D=3072$, which is prohibitive. RealNVP alternates coupling halves and cheap fixed permutations, while Glow uses invertible $1\times1$ convolutions (with an LU factorization) and actnorm to mix channels cheaply.
>
> **Why:** Flows require both fast inversion and fast log-determinant at every training step. Coupling-layer triangular Jacobians reduce the determinant to a sum of scale outputs, and $1\times1$ convolutions act only across channels with a determinant computable in $O(C^2)$ or $O(C)$ via LU.

### Question 4

Compute the log-likelihood of a 2D affine coupling layer with $s=(0.2,-0.1)$ applied to the second half of a sample, given base log-density $\log \Pr(z)=-1.5$. What is the model log-density?

> [!success]- Show solution
> **Answer:** The forward log-determinant is $0.2+(-0.1)=0.1$, so $\log\Pr(x)=-1.5+0.1=-1.4$.
>
> **Why:** For a coupling layer the log-Jacobian determinant is the sum of the scale outputs on the transformed half. The density in data space is base density times the forward Jacobian magnitude, hence adding the log-determinant in the forward direction.

### Question 5

Why does a Wasserstein critic avoid the vanishing-gradient problem of the standard GAN discriminator, and what constraint makes the dual objective valid?

> [!success]- Show solution
> **Answer:** The Wasserstein distance measures the cost of transporting mass between distributions and remains continuous and differentiable when supports are disjoint. Its dual form requires the critic $f$ to be 1-Lipschitz, enforced by weight clipping or a gradient penalty.
>
> **Why:** The Kantorovich–Rubinstein dual expresses the earth-mover distance as a supremum over 1-Lipschitz functions. A bounded slope means the critic's output changes at most linearly with how far generated samples are from real ones, so the generator receives a nonzero gradient even with zero overlap.

### Question 6

Explain how manifold precision and recall differ from FID, and construct a scenario where FID is low but one of the two is low.

> [!success]- Show solution
> **Answer:** FID is a single aggregate distance between feature-space Gaussians, while precision measures the fraction of generated samples inside the real manifold and recall measures the fraction of real samples inside the generated manifold. A generator that produces only a few very realistic modes earns low FID (high precision) but low recall.
>
> **Why:** FID mixes fidelity and diversity into one scalar. Manifold estimation uses $k$-nearest-neighbor hyperspheres in feature space, so precision isolates realism and recall isolates coverage; realistic-but-collapsed generators therefore show high precision and low recall.

### Question 7

Write the exact change-of-variables expression for a flow and identify the sign error in the loss $-\log\Pr(z) - \log|\det \partial f/\partial z|$.

> [!success]- Show solution
> **Answer:** The correct negative log-likelihood is $-\log p(x)= -\log\Pr(z) + \log|\det \partial f/\partial z|$. The written loss uses a minus sign on the log-determinant, which treats the density as $p(x)=\Pr(z)/|\det|$ instead of $p(x)=\Pr(z)/|\det|^{-1}$—equivalently it fits the inverse map.
>
> **Why:** From $p(x)\,|\det \partial f/\partial z| = \Pr(z)$ we get $p(x)=\Pr(z)\,|\det \partial f/\partial z|^{-1}$, so $-\log p(x) = -\log\Pr(z) + \log|\det \partial f/\partial z|$. Flipping the sign rewards volume expansion instead of penalizing it, producing degenerate densities.

### Question 8

Design a one-dimensional density model for a scientific sensor with rare anomalies that must output calibrated log-likelihoods for each observation, not just generate samples. Which family from this chapter fits, and what sacrifice does it require?

> [!success]- Show solution
> **Answer:** A normalizing flow, because it is the only family here with exact, efficient likelihood evaluation for arbitrary new points. The sacrifice is architectural: every layer must be invertible with a tractable Jacobian determinant, restricting model design relative to unrestricted GAN generators or VAEs.
>
> **Why:** Anomaly thresholding requires calibrated densities at arbitrary test points, which GANs cannot provide and VAEs/diffusion only bound. Coupling-based flows provide exact log-density at the cost of bijectivity, equal latent/data dimension (unless multi-scale), and constrained mixing layers.

---

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning.* MIT Press, ISBN 978-0-262-04864-4. — Primary source for Chapters 14–16: generative taxonomy, sample-quality metrics, GAN stability techniques, and flow theory.

[2] Goodfellow, I. J., Pouget-Abadie, J., Mirza, M., et al. (2014). *Generative Adversarial Networks.* arXiv:1406.2661. https://arxiv.org/abs/1406.2661 — Introduces the generator–discriminator minimax game and shows its optimum recovers the data distribution.

[3] Arjovsky, M., Chintala, S., & Bottou, L. (2017). *Wasserstein GAN.* arXiv:1701.07875. https://arxiv.org/abs/1701.07875 — Replaces the Jensen–Shannon objective with the earth-mover distance and a Lipschitz-constrained critic.

[4] Dinh, L., Sohl-Dickstein, J., & Bengio, S. (2016). *Density estimation using Real NVP.* arXiv:1605.08803. https://arxiv.org/abs/1605.08803 — Introduces affine coupling layers and multi-scale normalizing-flow architecture.

[5] Kingma, D. P., & Dhariwal, P. (2018). *Glow: Generative Flow with Invertible 1x1 Convolutions.* arXiv:1807.03039. https://arxiv.org/abs/1807.03039 — Adds actnorm layers and invertible $1\times1$ convolutions for high-resolution flow models.

[6] Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning.* MIT Press. — Background on generative modeling, adversarial objectives, and likelihood-free training.

---

**Next chapter:** [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|02 — Variational autoencoders and the ELBO]] derives the lower bound that makes latent-variable generative models trainable with a single encoder network.
