---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapter 18"
  - "Ho, Jain & Abbeel (2020), Denoising Diffusion Probabilistic Models, arXiv:2006.11239"
  - "Song, Meng & Ermon (2020), Denoising Diffusion Implicit Models, arXiv:2010.02502"
  - "Song, Sohl-Dickstein, Kingma et al. (2020), Score-Based Generative Modeling through Stochastic Differential Equations, arXiv:2011.13456"
  - "Lipman, Chen, Ben-Hamu et al. (2022), Flow Matching for Generative Modeling, arXiv:2210.02747"
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative Models, RL, and Theory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative Models, Multimodal AI, and Diffusion]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|02 — Variational autoencoders and the ELBO]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/04_Reinforcement_Learning_And_Deep_Learning_Theory|04 — Reinforcement learning and deep learning theory]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - generative-models
  - diffusion
  - score-matching
  - flow-matching
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Diffusion Models and Score Matching

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative Models, RL, and Theory]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|02 — Variational autoencoders and the ELBO]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/04_Reinforcement_Learning_And_Deep_Learning_Theory|04 — Reinforcement learning and deep learning theory]]

> [!abstract] Abstract
> Diffusion models generate data by learning to invert a fixed Markov chain that gradually destroys structure in an observation with Gaussian noise. Because the forward noising kernel has a closed-form marginal $q(z_t\mid x)=\mathcal{N}(\sqrt{\bar\alpha_t}\,x,(1-\bar\alpha_t)I)$, the otherwise intractable variational bound simplifies to a sum of Gaussian KL terms whose optimization reduces to a simple weighted least-squares regression between injected noise and a neural denoiser [1][2]. Sampling reverses the chain either stochastically via the learned posterior or deterministically through the non-Markovian DDIM update, which enables far fewer steps without retraining [3]. This chapter also connects the discrete-time process to continuous-time score-based stochastic differential equations [4], develops the conditional velocity-regression view of flow matching [5], and explains classifier-free guidance as a practical interpolation between conditional and unconditional predictions.

**In one sentence:** A diffusion model trains a network to predict the noise that was added at a random step of a fixed forward noising process, then generates data by starting from pure noise and iteratively applying the corresponding reverse denoising steps.

**If you remember only one thing:** The entire training objective collapses to $\mathbb{E}_{t,x,\epsilon}\left[\|\epsilon - \epsilon_\theta(z_t,t)\|^2\right]$, because the forward kernel's Gaussian structure turns the variational lower bound into denoising regression and eliminates the need for a separate learned encoder.

> [!info] New to diffusion models?
> Imagine a photograph slowly dissolving into static through a sequence of tiny airbrush passes, each adding a little more pixel grain. A diffusion model trains a restorer to look at a grainy, partly dissolved image and guess exactly what grain was added. To create a new picture, start from pure static and repeatedly ask the restorer to subtract the grain it thinks it sees; after many small subtractions, a plausible new image emerges from noise.

```mermaid
flowchart LR
    X0["Data x = z_0"] --> Q1["Add noise beta_1"]
    Q1 --> Z1["z_1"]
    Z1 --> QD["... forward Markov chain ..."]
    QD --> ZT["z_T ~ N(0, I)"]
    ZT --> P1["Denoise: predict eps_theta(z_t, t)"]
    P1 --> ZTM["Ancestral or DDIM step to z_{t-1}"]
    ZTM --> P2["... repeat T steps ..."]
    P2 --> XH["Generated sample x_hat"]
    T["Timestep embedding t"] --> P1
```

*Figure 1: The forward noising chain (top) and learned reverse denoising chain (bottom) of a diffusion model, following Understanding Deep Learning Chapter 18; a time-conditioned network predicts noise at each step and the sampler integrates backward from the standard normal prior.*

---

## 1. The forward noising process

Diffusion models introduce $T$ latent variables $z_1,\dots,z_T$ between the data $x$ and a standard normal prior, with the data denoted $z_0=x$ in the sequence [1][2]. Each forward step attenuates the previous variable and adds a small amount of Gaussian noise controlled by a variance schedule $\beta_t\in(0,1)$:

$$q(z_1\mid x) = \mathcal{N}\!\left(z_1;\,\sqrt{1-\beta_1}\,x,\,\beta_1 I\right), \qquad q(z_t\mid z_{t-1}) = \mathcal{N}\!\left(z_t;\,\sqrt{1-\beta_t}\,z_{t-1},\,\beta_t I\right) \tag{1}$$

- $x$ — observed data example;
- $z_t$ — latent at step $t\in\{1,\dots,T\}$;
- $\beta_t$ — noise variance added at step $t$ (usually increasing with $t$);
- $I$ — identity covariance matrix.

The process is a Markov chain because $z_t$ depends on the past only through $z_{t-1}$, so the joint encoder distribution factorizes as $q(z_{1:T}\mid x)=q(z_1\mid x)\prod_{t=2}^{T}q(z_t\mid z_{t-1})$ [1][2]. With a suitable schedule and large $T$, all traces of $x$ vanish and $q(z_T\mid x)\approx q(z_T)=\mathcal{N}(0,I)$.

### 1.1 Closed-form diffusion kernel

Training does not replay all intermediate steps; it directly samples $z_t$ for a random $t$ using the **diffusion kernel** $q(z_t\mid x)$. Repeating the Gaussian composition $z_t=\sqrt{1-\beta_t}\,z_{t-1}+\sqrt{\beta_t}\,\epsilon_t$ and combining independent Gaussians yields:

$$z_t = \sqrt{\bar\alpha_t}\,x + \sqrt{1-\bar\alpha_t}\,\epsilon, \qquad \bar\alpha_t=\prod_{s=1}^{t}(1-\beta_s) \tag{2}$$

- $\bar\alpha_t$ — cumulative signal retention through step $t$;
- $\epsilon\sim\mathcal{N}(0,I)$ — the single equivalent noise sample;
- $\sqrt{1-\bar\alpha_t}$ — total noise standard deviation at step $t$.

Equivalently, $q(z_t\mid x)=\mathcal{N}\!\left(z_t;\,\sqrt{\bar\alpha_t}\,x,\,(1-\bar\alpha_t)I\right)$ [1][2]. Bypassing the intermediate variables makes minibatch training over random $(x,t)$ cheap: draw $t$, draw $\epsilon$, form $z_t$ by Equation 2, and regress on $\epsilon$.

> [!question]- Think first: Why is the diffusion kernel $q(z_t\mid x)$ Gaussian even though the chain has $t$ separate noise additions?
> **Solution:** A linear combination of independent Gaussian random variables is Gaussian, and its mean and variance add in quadrature. Substituting the recursion $t$ times gives mean $\sqrt{\prod_s(1-\beta_s)}\,x$ and total variance $1-\prod_s(1-\beta_s)$.

### 1.2 Reverse conditional and intractability

Bayes' rule gives $q(z_{t-1}\mid z_t)=q(z_t\mid z_{t-1})q(z_{t-1})/q(z_t)$, but both marginals $q(z_{t-1})$ and $q(z_t)$ require integrating over the unknown data distribution, so the reverse of the forward chain is intractable [1][2]. Conditioning on the original data, however, makes the reverse conditional Gaussian and gives it a closed form:

$$q(z_{t-1}\mid z_t,x) = \mathcal{N}\!\left(z_{t-1};\,\underbrace{\frac{(1-\bar\alpha_{t-1})\sqrt{1-\beta_t}}{1-\bar\alpha_t}\,z_t + \frac{\sqrt{\bar\alpha_{t-1}}\,\beta_t}{1-\bar\alpha_t}\,x}_{\mu_q(z_t,x)},\;\underbrace{\frac{\beta_t(1-\bar\alpha_{t-1})}{1-\bar\alpha_t}\,I}_{\text{variance}}\right) \tag{3}$$

- $\mu_q(z_t,x)$ — mean of the posterior over $z_{t-1}$ given both $z_t$ and the clean data $x$;
- the variance term depends only on the schedule $\beta_t$, not on the network.

This posterior is the target the learned reverse step imitates, and it is essential in deriving the ELBO for diffusion [1][2].

---

## 2. Reverse denoising network and the variational bound

The generative model learns reverse conditionals with a neural network predicting the mean of each Gaussian step, $p(z_{t-1}\mid z_t,\phi_t)=\mathcal{N}\!\left(z_{t-1};\,f_t[z_t,\phi_t],\,\sigma_t^2 I\right)$, with predetermined variances $\sigma_t^2$ [1][2]. New samples are drawn by ancestral sampling: start with $z_T\sim\mathcal{N}(0,I)$, then repeatedly draw $z_{t-1}\sim p(z_{t-1}\mid z_t,\phi_t)$ down to $z_0=x$.

The joint distribution of data and latents is $p(x,z_{1:T}\mid\phi)=p(x\mid z_1,\phi_1)\prod_{t=2}^{T}p(z_{t-1}\mid z_t,\phi_t)\,p(z_T)$. Multiplying by the fixed encoder $q(z_{1:T}\mid x)$ and applying Jensen's inequality exactly as in the VAE yields the diffusion ELBO:

$$\log p(x\mid\phi_{1:T}) \ge \mathbb{E}_{q(z_{1:T}\mid x)}\!\left[\log p(x\mid z_1,\phi_1) + \sum_{t=2}^{T}\log\frac{p(z_{t-1}\mid z_t,\phi_t)}{q(z_{t-1}\mid z_t,x)}\right] \approx \mathbb{E}_{q(z_1\mid x)}[\log p(x\mid z_1)] - \sum_{t=2}^{T}\mathbb{E}_{q(z_t\mid x)}D_{\mathrm{KL}}\!\left[q(z_{t-1}\mid z_t,x)\,\|\,p(z_{t-1}\mid z_t,\phi_t)\right] \tag{4}$$

- $p(x\mid z_1,\phi_1)$ — reconstruction term (Gaussian around a first-step prediction);
- the KL terms compare the true posterior in Equation 3 with the learned reverse step;
- because the encoder $q$ has no parameters, the decoder must both approximate the posterior and maximize the bound [1][2].

Since both distributions in the KL are Gaussian, the divergence simplifies to a weighted squared difference between the posterior mean and the network's predicted mean, plus a constant independent of $\phi$. Instead of predicting the mean $\hat z_{t-1}$ directly, one can parameterize the network as a noise predictor $\hat\epsilon = g_t[z_t,\phi_t]$ and rewrite the mean using $x=\left(z_t-\sqrt{1-\bar\alpha_t}\,\epsilon\right)/\sqrt{\bar\alpha_t}$ [1][2]. This gives the **DDPM training objective**:

$$\mathcal{L}(\phi_{1:T}) = \sum_{i=1}^{I}\sum_{t=1}^{T}\frac{\beta_t^2}{(1-\bar\alpha_t)(1-\beta_t)^2\sigma_t^2}\left\|g_t[z_{it},\phi_t] - \epsilon_{it}\right\|^2 \tag{5}$$

- $z_{it}$ — noisy latent from Equation 2, $z_{it}=\sqrt{\bar\alpha_t}\,x_i+\sqrt{1-\bar\alpha_t}\,\epsilon_{it}$;
- $g_t[\cdot,\phi_t]$ — time-conditioned noise-prediction network;
- the leading coefficient — per-step weighting derived from the KL variance and $\sigma_t^2$.

In practice, the weighting is often dropped for simplicity, giving the unweighted noise-prediction loss $\mathbb{E}_{t,x,\epsilon}\|\epsilon-\epsilon_\theta(z_t,t)\|^2$, which works well and is the standard DDPM simplification [1][2].

### 2.1 Minimal DDPM scheduler and training step

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

torch.manual_seed(0)
device = "cuda" if torch.cuda.is_available() else "cpu"

T = 1000
betas = torch.linspace(1e-4, 0.02, T, device=device)
alphas = 1.0 - betas
alpha_bar = torch.cumprod(alphas, dim=0)

class Denoiser(nn.Module):
    def __init__(self, dim=2, hidden=128):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(dim + 1, hidden), nn.SiLU(),
            nn.Linear(hidden, hidden), nn.SiLU(),
            nn.Linear(hidden, dim),
        )

    def forward(self, z, t):
        # t: integer timesteps in [0, T-1]; embed as normalized scalar.
        t_emb = (t.float() / T)[:, None]
        return self.net(torch.cat([z, t_emb], dim=-1))

model = Denoiser().to(device)
opt = torch.optim.Adam(model.parameters(), lr=1e-3)

def q_sample(x0, t, eps):
    ab = alpha_bar[t].view(-1, 1)
    return ab.sqrt() * x0 + (1.0 - ab).sqrt() * eps

# One training step on a 2D dataset.
x0 = torch.randn(128, 2, device=device)
t = torch.randint(0, T, (128,), device=device)
eps = torch.randn_like(x0)
z_t = q_sample(x0, t, eps)
pred_eps = model(z_t, t)
loss = F.mse_loss(pred_eps, eps)
opt.zero_grad(); loss.backward(); opt.step()

# Ancestral sampling from noise (all 1000 steps).
@torch.no_grad()
def sample(n):
    z = torch.randn(n, 2, device=device)
    for step in reversed(range(T)):
        t = torch.full((n,), step, device=device, dtype=torch.long)
        eps_hat = model(z, t)
        ab = alpha_bar[step]
        ab_prev = alpha_bar[step - 1] if step > 0 else torch.tensor(1.0, device=device)
        z0_hat = (z - (1 - ab).sqrt() * eps_hat) / ab.sqrt()
        if step > 0:
            beta = betas[step]
            mean = ((1 - ab_prev).sqrt() * beta * z0_hat + ab_prev.sqrt() * (1 - beta).sqrt() * z) / (1 - ab)
            z = mean + beta.sqrt() * torch.randn_like(z)
        else:
            z = z0_hat
    return z

samples = sample(16)
```

> [!warning] Production / technical rigor note
> The train-time network takes the noisy latent $z_t$ and the discrete timestep $t$, while ancestral sampling must use the correct reverse variance $\sigma_t^2=\beta_t$ in DDPM or the learned $\tilde\beta_t=\beta_t(1-\bar\alpha_{t-1})/(1-\bar\alpha_t)$ variant; swapping the two changes the sample quality and the effective step size. The code above is a pedagogical 2D version; production image diffusion models predict a linear or cosine schedule, use a U-Net or DiT with sinusoidal time embeddings, and often operate in a VAE latent space.

The code above illustrates this reparameterization at the level of a single minibatch. Before deriving samplers, check why the prediction target itself matters.
> [!question]- Think first: Why does predicting $\epsilon$ rather than the clean image $x$ improve training at large timesteps $t$?
> **Solution:** At large $t$, $\bar\alpha_t\approx 0$, so $z_t$ contains almost no signal about $x$; recovering $x$ from $z_t$ is nearly impossible, whereas predicting the injected noise $\epsilon$ remains a well-posed regression because $\epsilon$ is still present with variance one in $z_t$. The noise parameterization keeps the target scale constant across timesteps.

---

## 3. Deterministic sampling with DDIM

Ancestral DDPM sampling needs all $T$ steps, often a thousand network evaluations, because each reverse transition is stochastic. **Denoising diffusion implicit models (DDIM)** observe that the training objective in Equation 5 depends only on the marginals $q(z_t\mid x)$, not on the particular Markov transition kernel, so one may choose a non-Markovian generative process that shares those marginals [3]. Using the current noisy latent $z_t$ and the network's predicted noise $\hat\epsilon_t$ to estimate the clean sample:

$$\hat x_0 = \frac{z_t - \sqrt{1-\bar\alpha_t}\,\hat\epsilon_\theta(z_t,t)}{\sqrt{\bar\alpha_t}} \tag{6}$$

DDIM defines a deterministic reverse update for any decreasing subsequence of timesteps:

$$z_{t-1} = \sqrt{\bar\alpha_{t-1}}\,\hat x_0 + \sqrt{1-\bar\alpha_{t-1}}\,\hat\epsilon_\theta(z_t,t) \tag{7}$$

- $\bar\alpha_{t-1}$ — cumulative retention at the previous (possibly skipped) timestep;
- $\hat x_0$ — predicted clean data from Equation 6;
- no added random noise when the stochasticity parameter $\eta=0$.

Setting $\eta=0$ makes sampling deterministic given $z_T$, which allows 20–50 steps with small quality loss, enables interpolation between latents, and supports inversion from an image back to noise for editing [3]. The diffusion ODE induced by DDIM is also the probability-flow ODE of the continuous-time formulation in the next section.

| Sampler | Reverse transition | Steps needed | Determinism | Use case |
|---|---|---|---|---|
| DDPM ancestral | Stochastic Gaussian posterior | ~1000 | Stochastic | Canonical high-quality sampling |
| DDIM ($\eta=0$) | Deterministic implicit update | ~20–50 | Deterministic given $z_T$ | Fast sampling, inversion, interpolation |
| Score SDE / ODE | Continuous-time integrator | Adaptive | Either | Unified theory, predictor–corrector samplers |

*Table 1: Comparison of diffusion samplers; all share the same trained denoiser objective and differ only in how the reverse transition is discretized.*

---

## 4. Continuous-time score-based formulation

The discrete chain generalizes to a continuous family of noise levels indexed by $t\in[0,T]$, governed by a forward stochastic differential equation [4]:

$$dz = f(z,t)\,dt + g(t)\,dw \tag{8}$$

- $f(z,t)$ — drift coefficient (for the variance-preserving diffusion, $f(z,t)=-\tfrac{1}{2}\beta(t)z$);
- $g(t)$ — diffusion coefficient;
- $dw$ — Brownian motion increment.

The reverse-time process is itself an SDE driven by the **score function** $\nabla_z \log q_t(z)$, the gradient of the log data density at noise level $t$:

$$dz = \left[f(z,t) - g(t)^2\,\nabla_z \log q_t(z)\right]dt + g(t)\,d\bar w \tag{9}$$

- $\nabla_z \log q_t(z)$ — score of the noised data distribution;
- $d\bar w$ — reverse-time Brownian motion.

The denoiser is intimately related to the score: for $q(z_t\mid x)=\mathcal{N}(\sqrt{\bar\alpha_t}x,(1-\bar\alpha_t)I)$, Tweedie's formula gives $\nabla_z \log q_t(z) = -\epsilon_\theta(z,t)/\sqrt{1-\bar\alpha_t}$, so predicting noise is equivalent to estimating the score [4]. **Score matching** trains a network directly to match this gradient without knowing the normalized density, and **denoising score matching** gives a closed-form objective over noised samples. Continuous-time formulations unify DDPM, DDIM (the probability-flow ODE), and predictor–corrector samplers under one lens: solve the reverse SDE or its associated ODE with any numerical integrator [4].

> [!question]- Think first: Why does the reverse-time SDE need the score function, and how can a network estimate it without access to the data density?
> **Solution:** The reverse drift requires $\nabla_z\log q_t(z)$ to undo the forward diffusion. The score is available without normalized densities because denoising score matching regresses a network on the noise added to samples, and for Gaussian perturbation the target score equals $-\epsilon/\sqrt{1-\bar\alpha_t}$, which is exactly what a noise predictor learns.

---

## 5. Flow matching and classifier-free guidance

### 5.1 Flow matching

Flow matching offers a simulation-free alternative to diffusion that trains a network to predict the velocity of a probability path transporting a simple prior $z_1\sim\mathcal{N}(0,I)$ to data $z_0\sim p_{\text{data}}$ [5]. The simplest choice is the linear (optimal-transport-like) conditional path between noise $x_1$ and data $x_0$:

$$x_t = (1-t)\,x_0 + t\,x_1, \qquad u_t = \frac{dx_t}{dt} = x_1 - x_0 \tag{10}$$

- $t\in[0,1]$ — interpolation time;
- $x_0$ — data sample;
- $x_1$ — noise sample;
- $u_t$ — constant velocity along the straight path.

The flow-matching loss regresses a network $v_\theta(x_t,t)$ on this conditional velocity:

$$\mathcal{L}_{\mathrm{FM}}(\theta) = \mathbb{E}_{t\sim U[0,1],\,x_0\sim p_{\text{data}},\,x_1\sim\mathcal{N}(0,I)}\left[\left\|v_\theta(x_t,t) - (x_1-x_0)\right\|^2\right] \tag{11}$$

Conditional flow matching is provably equivalent (up to a $t$-dependent constant) to regressing the marginal velocity field that generates the data distribution [5]. Sampling integrates the learned ordinary differential equation $dx/dt = v_\theta(x,t)$ backward from noise, typically with an ODE solver; straight paths reduce discretization error and need few function evaluations. Modern rectified-flow and flow-matching training schedules refine these paths for near-linear trajectories.

### 5.2 Classifier-free guidance

Conditional diffusion models are trained on pairs $(x,c)$ to predict noise given a conditioning signal $c$ such as text. **Classifier-free guidance (CFG)** trains the same network with condition dropout so it can evaluate both $\epsilon_\theta(z_t,t,c)$ and $\epsilon_\theta(z_t,t,\varnothing)$ for a null condition, then combines them at sampling time:

$$\tilde\epsilon = \epsilon_\theta(z_t,t,\varnothing) + w\left(\epsilon_\theta(z_t,t,c) - \epsilon_\theta(z_t,t,\varnothing)\right) \tag{12}$$

- $\epsilon_\theta(z_t,t,\varnothing)$ — unconditional noise prediction;
- $\epsilon_\theta(z_t,t,c)$ — conditional prediction;
- $w$ — guidance strength (typically $w>1$).

The CFG update amplifies the difference between conditional and unconditional predictions, increasing alignment with the prompt at the expense of diversity and, at large $w$, over-saturation and artifacts. It is the standard default in text-to-image and text-to-video diffusion systems and is closely related to preference-shaped sampling in later post-training pipelines.

### 5.3 Minimal flow-matching training step

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class VelocityNet(nn.Module):
    def __init__(self, dim=2, hidden=128):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(dim + 1, hidden), nn.SiLU(),
            nn.Linear(hidden, hidden), nn.SiLU(),
            nn.Linear(hidden, dim),
        )

    def forward(self, x_t, t):
        return self.net(torch.cat([x_t, t[:, None]], dim=-1))

v = VelocityNet()
opt = torch.optim.Adam(v.parameters(), lr=1e-3)

x0 = torch.randn(128, 2)                 # data batch
x1 = torch.randn(128, 2)                 # noise batch
t = torch.rand(128)                      # uniform in [0, 1]
x_t = (1 - t[:, None]) * x0 + t[:, None] * x1
target = x1 - x0
loss = F.mse_loss(v(x_t, t), target)
opt.zero_grad(); loss.backward(); opt.step()
```

**Bad:** "Diffusion is just a VAE with many layers." **Good:** "Diffusion is a variational latent-variable model whose encoder is a fixed noising Markov chain and whose bound reduces to denoising regression; unlike the VAE, the decoder network conditions on an explicit time index and the posterior variance is schedule-determined."

---

## 6. Why diffusion became the default generative model

Diffusion models combine stable regression training, strong sample quality, and good coverage, and they scale predictably to large image, video, and audio datasets; their main cost is slow iterative sampling [1][2][4]. Flow matching and consistency-style distillation attack that inference cost, while latent diffusion compresses images with a VAE before applying the diffusion process in latent space. See the cross-domain synthesis in [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative Models, Multimodal AI, and Diffusion]].

---

## Key takeaways

- The forward diffusion chain adds Gaussian noise with variance schedule $\beta_t$, giving $q(z_t\mid x)=\mathcal{N}(\sqrt{\bar\alpha_t}x,(1-\bar\alpha_t)I)$ in closed form.
- Conditioning on data makes the reverse posterior Gaussian, which lets the diffusion ELBO simplify to a sum of Gaussian KL terms.
- Parameterizing the network as a noise predictor yields the standard least-squares DDPM objective $\|\epsilon-\epsilon_\theta(z_t,t)\|^2$.
- DDIM changes only the sampling kernel and enables deterministic 20–50 step sampling without retraining.
- Continuous-time score-based SDEs unify diffusion models through the score function, which Tweedie's formula links to predicted noise.
- Flow matching trains a velocity field on straight conditional paths, acting as a simulation-free continuous-time generative framework.
- Classifier-free guidance interpolates conditional and unconditional noise predictions to strengthen prompt alignment at the cost of diversity.
- Diffusion's iterative cost is the main trade-off against its stable training and high sample quality.

---

## Chapter exam

Pass bar: reach at least 6 of 8 correct, showing derivations where required, before moving to [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]].

### Question 1

Derive $q(z_t\mid x)=\mathcal{N}(\sqrt{\bar\alpha_t}\,x,(1-\bar\alpha_t)I)$ from the recursion $z_t=\sqrt{1-\beta_t}\,z_{t-1}+\sqrt{\beta_t}\,\epsilon_t$.

> [!success]- Show solution
> **Answer:** Substituting recursively gives $z_t=\sqrt{\prod_{s=1}^t(1-\beta_s)}\,x+\sum_{k=1}^{t}\sqrt{\beta_k\prod_{s=k+1}^{t}(1-\beta_s)}\,\epsilon_k$. The noise terms are independent zero-mean Gaussians, so their variances sum to $1-\bar\alpha_t$, giving mean $\sqrt{\bar\alpha_t}\,x$ and covariance $(1-\bar\alpha_t)I$.
>
> **Why:** Linearity of independent Gaussians preserves normality, and the variance sum telescopes: $\bar\alpha_t + \sum_k \beta_k \bar\alpha_t/\bar\alpha_k = 1$. This closed-form kernel is what makes random-timestep training possible.

### Question 2

Show how the diffusion ELBO becomes a denoising regression objective when the reverse network predicts $\epsilon$ instead of the mean.

> [!success]- Show solution
> **Answer:** The KL between $q(z_{t-1}\mid z_t,x)$ and $p(z_{t-1}\mid z_t,\phi_t)$ is a variance-weighted squared error between their means. Substituting $x=(z_t-\sqrt{1-\bar\alpha_t}\epsilon)/\sqrt{\bar\alpha_t}$ and $f_t[z_t,\phi_t]=(z_t-\beta_t\hat\epsilon/\sqrt{1-\bar\alpha_t})/\sqrt{1-\beta_t}$ converts the error into a weighted squared difference between $\hat\epsilon$ and $\epsilon$, which is a regression loss; dropping the per-step weights gives the simplified DDPM objective.
>
> **Why:** Both distributions are Gaussian with the same schedule-determined variance, so their KL depends only on the squared mean difference. The linear reparameterization preserves the optimum while making the target scale constant across $t$.

### Question 3

A DDPM trained with 1000 timesteps gives excellent samples but inference is too slow. A colleague suggests retraining with only 50 timesteps. What alternative avoids retraining, and what is the trade-off?

> [!success]- Show solution
> **Answer:** Use DDIM sampling: retrain nothing, take a subsequence of 20–50 timesteps, and apply the deterministic update $z_{t-1}=\sqrt{\bar\alpha_{t-1}}\hat x_0+\sqrt{1-\bar\alpha_{t-1}}\hat\epsilon_\theta(z_t,t)$ with $\eta=0$. The trade-off is lower diversity and potential quality degradation compared with full ancestral sampling.
>
> **Why:** DDIM shares the forward marginals with DDPM, so the same trained denoiser is valid under the new non-Markovian reverse kernel. Skipping steps and removing stochasticity reduce function evaluations but change the sampling distribution's tail behavior and effective resolution of the trajectory.

### Question 4

Explain why the score function $\nabla_z\log q_t(z)$ can be learned from noised samples without ever computing the intractable normalizing constant of $q_t$.

> [!success]- Show solution
> **Answer:** Denoising score matching regresses a network on the score of the conditional kernel $q(z_t\mid x)$, which is analytic for Gaussian noising, and the expected conditional score equals the marginal score under expectation over $x$. In the diffusion parameterization this target is simply $-\epsilon/\sqrt{1-\bar\alpha_t}$, so a noise predictor learns the score.
>
> **Why:** The marginal score requires the density, but the conditional score requires only the known noising kernel. Denoising score matching proves that minimizing the conditional matching loss yields the same optimum as matching the intractable marginal score, which is why score-based and noise-prediction objectives coincide.

### Question 5

In flow matching with the linear path $x_t=(1-t)x_0+t x_1$, what is the regression target, and why is training called simulation-free?

> [!success]- Show solution
> **Answer:** The target velocity is $u_t=x_1-x_0$, a constant along the straight path. Training samples $(x_0,x_1,t)$ directly, forms $x_t$ in one step, and regresses $v_\theta(x_t,t)$ on $u_t$; no ODE solver or reverse simulation is required.
>
> **Why:** Conditional flow matching replaces the intractable marginal velocity target with a conditional path whose velocity is known analytically. The used pair $(x_0,x_1)$ defines an independent sample, so the loss is a standard supervised regression over closed-form interpolations.

### Question 6

A text-to-image model's outputs look correct but too uniform at guidance weight $w=1$. What happens if you raise $w$ to 7, and how does the CFG formula explain the gain and the failure mode?

> [!success]- Show solution
> **Answer:** Raising $w$ amplifies the conditional-minus-unconditional component of the noise prediction, improving prompt adherence and visual contrast but reducing sample diversity and eventually causing oversaturation and artifacts. The formula $\tilde\epsilon=\epsilon_\theta(z_t,t,\varnothing) + w\left(\epsilon_\theta(z_t,t,c) - \epsilon_\theta(z_t,t,\varnothing)\right)$ extrapolates beyond the conditional prediction as $w$ grows.
>
> **Why:** At $w=1$ the model uses the conditional prediction; at $w>1$ it moves further along the conditional direction, trading sample probability mass for condition alignment. The bias toward high-density conditional regions narrows diversity and exaggerates image statistics.

### Question 7

Compare the training objective and inference cost of DDPM, DDIM, and flow matching.

> [!success]- Show solution
> **Answer:** DDPM trains an $\epsilon$ predictor and samples stochastically over ~1000 steps; DDIM uses the same trained objective but a deterministic non-Markovian update over ~20–50 steps; flow matching trains a velocity predictor on straight interpolation paths and samples by integrating an ODE in typically 10–100+ steps depending on the solver.
>
> **Why:** DDPM and DDIM differ only in the reverse kernel, so their training cost is identical. Flow matching changes the probability path and regression target, which yields straighter trajectories and lower discretization error but still requires iterative integration.

### Question 8

Why does the diffusion model avoid posterior collapse that plagues VAEs, even though both optimize an ELBO?

> [!success]- Show solution
> **Answer:** In diffusion, the encoder is a fixed, parameter-free noising Markov chain whose posterior is always informative and analytically Gaussian; the network only fits reverse conditionals at every noise level, so there is no learned encoder that can choose to match the prior and switch off the latent code.
>
> **Why:** Posterior collapse in VAEs happens when the learned encoder sets $q(z\mid x)=p(z)$ to minimize KL. Diffusion has no learnable encoder; the latent variables $z_t$ retain a deterministic invertible signal path to $x$ at small $t$, and the multi-step bound spreads the objective across many Gaussian comparison terms.

---

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning.* MIT Press, ISBN 978-0-262-04864-4. — Primary source for Chapter 18: diffusion kernel derivation, ELBO simplification, noise reparameterization, and implementation details.

[2] Ho, J., Jain, A., & Abbeel, P. (2020). *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. https://arxiv.org/abs/2006.11239 — Defines the DDPM forward chain, closed-form diffusion kernel, variational bound, and simplified noise-prediction objective.

[3] Song, J., Meng, C., & Ermon, S. (2020). *Denoising Diffusion Implicit Models.* arXiv:2010.02502. https://arxiv.org/abs/2010.02502 — Introduces non-Markovian deterministic DDIM sampling that reuses a DDPM-trained network with far fewer steps.

[4] Song, Y., Sohl-Dickstein, J., Kingma, D. P., et al. (2020). *Score-Based Generative Modeling through Stochastic Differential Equations.* arXiv:2011.13456. https://arxiv.org/abs/2011.13456 — Unifies discrete diffusion and score matching in continuous time via forward and reverse SDEs and probability-flow ODEs.

[5] Lipman, Y., Chen, R. T. Q., Ben-Hamu, H., et al. (2022). *Flow Matching for Generative Modeling.* arXiv:2210.02747. https://arxiv.org/abs/2210.02747 — Introduces conditional flow matching and simulation-free training of continuous normalizing flows.

---

**Next chapter:** [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/04_Reinforcement_Learning_And_Deep_Learning_Theory|04 — Reinforcement learning and deep learning theory]] turns to sequential decisions, policy optimization, and the open theoretical questions of why deep networks train and generalize at all.
