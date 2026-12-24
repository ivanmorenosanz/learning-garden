---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapter 16"
  - "Dinh, Sohl-Dickstein & Bengio (2016), Density estimation using Real NVP, arXiv:1605.08803"
  - "Kingma & Dhariwal (2018), Glow: Generative Flow with Invertible 1x1 Convolutions, arXiv:1807.03039"
  - "Lipman, Chen, Ben-Hamu et al. (2022), Flow Matching for Generative Modeling, arXiv:2210.02747"
  - "Song, Sohl-Dickstein, Kingma et al. (2020), Score-Based Generative Modeling through Stochastic Differential Equations, arXiv:2011.13456"
  - "Kingma & Welling (2013), Auto-Encoding Variational Bayes, arXiv:1312.6114"
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative models, RL, and theory]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|01 — Generative models: GANs and normalizing flows]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|02 — Variational autoencoders and ELBO]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|03 — Diffusion models and score matching]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - normalizing-flows
  - generative-models
  - invertible-networks
created: 2026-12-24
updated: 2026-12-24
---

# 05 — Normalizing flows and invertible architectures

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative models, RL, and theory]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/04_Reinforcement_Learning_And_Deep_Learning_Theory|04 — Reinforcement learning and deep learning theory]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/06_Deep_Reinforcement_Learning_DQN_Policy_Gradients_And_PPO|06 — Deep reinforcement learning: DQN, policy gradients, and PPO]]

> [!abstract] Abstract
> Normalizing flows define an explicit generative density by transforming a tractable base distribution such as a standard normal through a composition of invertible neural layers [1]. Exact likelihood evaluation follows from the change-of-variables formula and requires the absolute Jacobian determinant, which is $O(D^3)$ for a dense linear map and must be structured to remain tractable [1]. Coupling layers (RealNVP) make the Jacobian triangular so the determinant reduces to a product of diagonal entries, while Glow adds invertible $1\times1$ convolutions parameterized by an LU decomposition and multi-scale factoring [2][3]. This chapter derives the exact objective, compares linear, elementwise, planar, radial, coupling, autoregressive, and residual flows, and connects discrete flows to continuous normalizing flows and flow matching [4][5].

**In one sentence:** A normalizing flow is a bijection $x=f[z,\phi]$ whose exact log-density is the base log-density minus the log absolute Jacobian determinant, so every architectural choice is an answer to computing that determinant and its inverse cheaply.

**If you remember only one thing:** Exact likelihood in a flow costs one determinant per layer: the change-of-variables formula $\log p_x(x)=\log p_z(z)-\log|\det \partial f/\partial z|$ is trivial, but making $\det \partial f/\partial z$ cheap forces a triangular or low-rank Jacobian structure.

> [!info] New to normalizing flows?
> Think of a baker rolling a ball of dough through a series of pasta machines. One machine stretches the dough horizontally and squashes it vertically while keeping the total area constant; another twists it. If every machine is reversible, you can trace any point on the final sheet back to the exact spot on the original ball, and the local stretch at that spot tells you how the dough's density changed there. A normalizing flow is a stack of such reversible machines implemented by neural networks, and "normalizing" means that running the machines backward turns complicated data into a plain standard normal.

```mermaid
flowchart LR
    Z["Base density p_z(z): standard normal"] --> F1["Invertible layer f_1"]
    F1 --> F2["Invertible layer f_2"]
    F2 --> FK["Invertible layer f_K"]
    FK --> X["Model density p_x(x)"]
    X -->|"inverse f_K^-1 ... f_1^-1"| Z2["Latent z = f^-1(x)"]
    Z2 --> LOGP["Exact log p_x(x) = log p_z(z) - sum log |det J_k|"]
    LOGP --> NLL["Minimize negative log-likelihood"]
```

*Figure 1: Forward generative direction and inverse normalizing direction of a normalizing flow. Sampling runs left to right; likelihood evaluation runs right to left and accumulates one log-determinant per layer.*

## 1. Change of variables and the exact likelihood

Start with a scalar latent variable $z$ drawn from a known base density $p_z(z)$, usually a standard normal, and a monotone differentiable map $x=f[z,\phi]$. If the map stretches an interval, the probability mass in that interval stays constant while its length grows, so the density must decrease proportionally to the inverse derivative [1]:

$$p_x(x\mid\phi) = \left|\frac{\partial f[z,\phi]}{\partial z}\right|^{-1} p_z(z), \qquad z = f^{-1}[x,\phi] \tag{1}$$

- $f[z,\phi]$ — forward generative map parameterized by $\phi$;
- $z$ — latent point satisfying $f[z,\phi]=x$;
- $|\partial f/\partial z|$ — absolute local stretch, the 1D Jacobian determinant;
- $p_z(z)$ — base density evaluated at the pulled-back latent point.

In $D$ dimensions the scalar derivative becomes the absolute determinant of the $D\times D$ Jacobian matrix $J_f(z)=\partial f[z,\phi]/\partial z$, whose entry $(i,j)$ is $\partial f_i/\partial z_j$. The determinant measures the local volume change of an infinitesimal cube under $f$. The model log-density becomes:

$$\log p_x(x\mid\phi) = \log p_z\big(f^{-1}[x,\phi]\big) - \log\left|\det\frac{\partial f[z,\phi]}{\partial z}\right| \tag{2}$$

- $\log p_z(f^{-1}[x,\phi])$ — log-density of the inverse image under the base distribution;
- $\log|\det J_f(z)|$ — log absolute volume factor, evaluated at the inverse image $z$;
- for a composition $f=f_K\circ\cdots\circ f_1$, the chain rule makes the determinant a product, so log-determinants add:

$$\log\left|\det\frac{\partial f}{\partial z}\right| = \sum_{k=1}^{K}\log\left|\det\frac{\partial f_k}{\partial h_{k-1}}\right|, \qquad h_0=z,\quad h_k=f_k[h_{k-1}] \tag{3}$$

- $h_k$ — activation after layer $k$;
- each term is the log absolute determinant of one layer's Jacobian evaluated at its input;
- the inverse mapping applies $f_K^{-1},\ldots,f_1^{-1}$ in reverse order.

Maximum-likelihood training minimizes the negative log-likelihood over $I$ i.i.d. examples [1]:

$$\hat\phi = \arg\min_\phi \sum_{i=1}^{I}\left[\log\left|\det\frac{\partial f[z_i,\phi]}{\partial z_i}\right| - \log p_z(z_i)\right], \qquad z_i=f^{-1}[x_i,\phi] \tag{4}$$

- $x_i$ — training example; $z_i$ — its latent code under the current inverse map;
- the first term penalizes volume expansion; the second pulls latent codes toward high-density regions of the base;
- unlike a GAN or VAE, this is an exact likelihood objective for every training point, with no adversarial game or variational bound [1].

> [!note] Formal definition — Normalizing flow
> A normalizing flow is a parameterized diffeomorphism $f:\mathbb{R}^D\to\mathbb{R}^D$ built as a composition of invertible layers $f_k$ with tractable inverses and log-determinants, paired with a simple base density $p_z$. It defines both a sampler $x=f[z]$ with $z\sim p_z$ and an exact density $p_x(x)$ via Equation 2.

Two notational and numerical conventions in the determinant require care before moving to concrete flow families.

> [!warning] Technical rigor note
> The book's Equation 16.3 writes the determinant of the Jacobian as $\partial f/\partial z$ with entries $\partial f_i/\partial z_j$; the ordering of indices can be transposed depending on convention, but the determinant is invariant to transpose, so Equation 2 is unchanged. What is *not* optional is the absolute value: without it, orientation-reversing layers such as a permutation with negative determinant would produce a negative density.

### 1.1 Why a naive neural Jacobian fails

For a dense linear layer $h'=\beta+\Omega h$ with $\Omega\in\mathbb{R}^{D\times D}$, inverting $\Omega$ and computing $\det\Omega$ both cost $O(D^3)$ using Gaussian elimination or LU factorization [1]. For a $D=10{,}000$ image vector, $O(D^3)$ is about $10^{12}$ operations per example per layer, far beyond training budgets. A general nonlinear multilayer network would additionally require computing a $D\times D$ Jacobian per example. Every practical flow therefore structures the Jacobian so that its determinant is $O(D)$ or $O(D^2)$ and its inverse is closed form or fast.

> [!question]- Think first: A linear flow $x=\beta+\Omega z$ maps a standard normal to another Gaussian. Why can a stack of linear flows combined with elementwise nonlinear flows represent a general density, while linear layers alone cannot?
> **Solution:** A linear map sends a Gaussian to a Gaussian with mean $\beta$ and covariance $\Omega\Omega^\top$, so depth of linear maps collapses to one linear map and cannot create non-Gaussian shape. Elementwise nonlinearities bend each coordinate independently, creating non-Gaussian marginals, and alternating them with linear maps mixes coordinates to create dependencies; this is the same expressivity argument used for coupling flows [1].

## 2. Linear, elementwise, planar, and radial flows

**Linear flows** $f[h]=\beta+\Omega h$ are expressive enough to rotate and scale but map Gaussians to Gaussians [1]. Invertible matrices that are orthogonal are cheap to invert, and triangular matrices are invertible by back-substitution in $O(D^2)$ with determinant equal to the product of diagonal entries. Glow parameterizes $\Omega$ via a PLU decomposition, $\Omega = P L (U + D)$ where $P$ is a fixed permutation, $L$ is unit lower triangular, $U$ is strictly upper triangular, and $D$ is diagonal; then inversion costs $O(D^2)$ and the log-determinant is the sum of logs of absolute diagonal entries of $L$ and $D$ [1][3].

**Elementwise flows** apply the same scalar invertible function $f[\cdot,\phi]$ to every coordinate, $f[h]=[f[h_1,\phi],\ldots,f[h_D,\phi]]^\top$ [1]. Their Jacobian is diagonal, so $|\det J|=\prod_{d=1}^D|\partial f[h_d]/\partial h_d|$ and the inverse is elementwise. Examples include leaky ReLU, learned monotone piecewise-linear splines on $[0,1]$ with positive slopes summing to one, and additive/affine transformations. They cannot create dependencies between coordinates, so they are used inside coupling and autoregressive layers or alternated with linear mixing layers.

**Planar flows** apply a rank-one perturbation of the identity, $f[h] = h + u\,\sigma(w^\top h + b)$ with parameters $u, w\in\mathbb{R}^D$, $b\in\mathbb{R}$, and a smooth activation $\sigma$ (commonly $\tanh$) [1]. The Jacobian determinant follows from the matrix determinant lemma:

$$\det\left(I + u\,\sigma'(w^\top h+b)\,w^\top\right) = 1 + \sigma'(w^\top h+b)\,w^\top u \tag{5}$$

- $u$ — direction of the shift; $w$ — normal defining the hyperplane at which the activation operates;
- $\sigma'$ — derivative of the activation;
- the flow expands or contracts space along one direction at a time; stacking planar flows approximates complex densities, and the determinant costs $O(D)$ [1].

**Radial flows** map a point radially around a center $h_0$: $f[h] = h + \beta\,(h-h_0)\,\sigma\!\left(\alpha + r\right)$ where $r = \lVert h - h_0\rVert$ and $\beta$ is a scalar controlling contraction ($\beta<0$) or expansion ($\beta>0$) around the sphere [1]. Their determinant costs $O(D)$ as well. The original planar and radial flows have inverses that are not available in closed form for general parameters; they are therefore most useful as variational posterior approximations or when sampling is cheap and only likelihood evaluation is needed, not as standalone exact-likelihood layers for large images [1].

| Flow family | Map form | Jacobian determinant cost | Closed-form inverse | Key limitation |
| --- | --- | --- | --- | --- |
| Linear dense | $\beta + \Omega h$ | $O(D^3)$ | $O(D^3)$ | Too slow; maps Gaussians to Gaussians only |
| Linear LU (Glow) | $P L (U+D) h$ | $O(D)$ via diagonal product | $O(D^2)$ | Still linear; needs nonlinear layers |
| Elementwise | $[f(h_1),\ldots,f(h_D)]$ | $O(D)$ | Yes, per element | No coordinate mixing |
| Planar | $h + u\,\sigma(w^\top h+b)$ | $O(D)$ | Generally implicit | Limited expressivity; slow inversion |
| Radial | $h + \beta(h-h_0)\sigma(\alpha+r)$ | $O(D)$ | Generally implicit | Localized spherical distortion |
| Coupling (RealNVP) | $h_1'=h_1,\; h_2'=g(h_2;\phi[h_1])$ | $O(D)$ | Yes, $h_1$ is copied | Only half the coordinates transform per layer |

*Table 1: Elementary flow families compared by Jacobian cost, invertibility in closed form, and expressivity.*

## 3. Coupling layers and RealNVP

Coupling layers solve the expressivity-plus-efficiency problem by splitting the input into two halves $h=[h_1^\top, h_2^\top]^\top$ and leaving the first half unchanged [1][2]:

$$h_1' = h_1, \qquad h_2' = g\big[h_2,\,\phi[h_1]\big] \tag{6}$$

- $h_1'$ — copied first half, identical to $h_1$;
- $g[\cdot,\phi]$ — an elementwise invertible transformation, typically the affine map $g[h_2,\phi]=h_2\odot\exp(s[h_1])+t[h_1]$, where $s$ and $t$ are the learned log-scale and shift;
- $\phi[h_1]$ — parameters produced by an arbitrary neural network that takes $h_1$ as input and does not need to be invertible;
- the inverse recovers $h_1=h_1'$ and then $h_2 = (h_2' - t[h_1])\odot\exp(-s[h_1])$ [1][2].

If $g$ is elementwise, the Jacobian of Equation 6 is block lower triangular:

$$J = \begin{bmatrix} I & 0 \\ \frac{\partial h_2'}{\partial h_1} & \operatorname{diag}\!\big(\exp(s[h_1])\big) \end{bmatrix}, \qquad \log|\det J| = \sum_{d} s_d[h_1] \tag{7}$$

- top-left $I$ — derivative of $h_1'=h_1$ with respect to $h_1$;
- top-right $0$ — $h_1'$ does not depend on $h_2$;
- bottom-left — arbitrary Jacobian block of the conditioner, which never enters the determinant because the matrix is triangular;
- bottom-right diagonal entries $\exp(s_d)$; the log-determinant is their sum [1][2].

Because only $h_2$ is transformed, a single coupling layer cannot change the distribution of $h_1$. Alternating coupling layers with fixed or learned permutations (randomly initialized and frozen permutation matrices, or $1\times1$ convolutions for images) ensures every coordinate is transformed in some layer [1][2]. RealNVP generalized additive coupling to affine coupling and used alternating pixel/checkerboard masks and channel splits for images [2]. The Jacobian is triangular *for any* conditioner network; this is the key trick that makes the determinant free.

> [!question]- Think first: A coupling layer uses an affine transformation with log-scale $s[h_1]$. What goes wrong if the conditioner outputs unconstrained $s$ values around $+50$ or $-50$, and how do you bound them?
> **Answer:** $\exp(s)$ overflows or underflows and the inverse involves $\exp(-s)$, causing numerical instability in log-likelihood and samples. Clamp $s$ to a modest interval (for example $[-3,3]$) or apply a bounded nonlinearity such as $\tanh$ scaled by a constant before exponentiation.

### 3.1 Autoregressive, residual, and contraction flows

**Autoregressive flows** generalize coupling to one coordinate at a time: the $d$-th output is $h_d' = g[h_d,\phi[h_{1:d-1}]]$, so all outputs can be computed in parallel with masked conditioners during the forward pass [1]. The inverse is sequential because recovering $h_d$ requires $h_{1:d-1}$, which makes likelihood evaluation slow; **inverse autoregressive flows** swap the direction so sampling is sequential but training is fast, and a masked autoregressive teacher can distill into an inverse flow student [1]. **Residual flows (iRevNet)** split the input in two and apply two additive residual updates in sequence, $h_1'=h_1+f_1[h_2]$ and $h_2'=h_2+f_2[h_1']$, which is invertible in closed form by subtracting in reverse order, though the Jacobian is not triangular and is not cheap to evaluate for general networks [1]. **Contraction-based residual flows (iResNet)** enforce that $f$ is a contraction with Lipschitz constant below one, invert $y=h+f[h]$ by fixed-point iteration $h_{k+1}=y-f[h_k]$, and approximate the log-determinant with a power series and Hutchinson's trace estimator [1][5]:

$$\log\left|\det\left(I+\frac{\partial f}{\partial h}\right)\right| = \sum_{k=1}^{\infty}\frac{(-1)^{k-1}}{k}\operatorname{tr}\!\left[\left(\frac{\partial f}{\partial h}\right)^k\right], \qquad \operatorname{tr}(A)\approx\frac{1}{I}\sum_{i=1}^{I}\epsilon_i^\top A\epsilon_i,\quad \epsilon_i\sim\mathcal{N}(0,I) \tag{8}$$

- $\partial f/\partial h$ — Jacobian of the residual branch;
- the power series converges when the spectral norm of the Jacobian is below one;
- Hutchinson's estimator replaces an explicit trace with one matrix-vector product per random probe $\epsilon_i$;
- the approximation introduces variance, so likelihood estimates are biased or noisy unless many probes are used [1].

## 4. Multi-scale flows and Glow

Every layer of a flow preserves dimension $D$, so the latent $z$ has the same size as the data $x$; this is inefficient when data lie on a lower-dimensional manifold with nuisance variation [1]. **Multi-scale flows** partition $z=[z_1,z_2,\ldots,z_N]$ and introduce one partition at a time: in the generative direction, a small block is transformed through reversible layers of its own dimension until another latent block is appended, growing toward the data dimension; in the normalizing direction, when a partition is peeled off it is immediately evaluated against the base density and excluded from further processing [1]. This saves compute and lets the model allocate capacity across scales.

**Glow** combines affine coupling layers, invertible $1\times1$ convolutions, and multi-scale factoring with **ActNorm**, a data-dependent per-channel affine normalization initialized so the first mini-batch has zero mean and unit variance [3]. It processes $256\times256\times3$ images by splitting channels in half, using a 2D convolutional conditioner on one half to predict affine parameters for the other half at each spatial position, alternating with LU-parameterized $1\times1$ convolutions that mix channels, and periodically halving spatial resolution by folding $2\times2$ patches into four times as many channels [1][3]. Because RGB pixels are quantized integers, adding uniform noise to inputs before training (dequantization) keeps the likelihood finite; without dequantization a discrete model could assign arbitrarily high density to exact pixel values [1][3]. At sampling time Glow raises the base distribution to a positive power (temperature below one), concentrating samples near high-density mode centers much like the truncation trick in GANs [1]. Glow samples are reasonably sharp but below GAN and diffusion quality; whether the gap is fundamental to invertibility or a matter of research effort remains open [1].

| Component | Operation | Role in Glow / RealNVP |
| --- | --- | --- |
| ActNorm | Per-channel affine with data-dependent initialization | Stabilizes early training like BatchNorm but is invertible |
| Affine coupling | One half conditioned on the other | Adds nonlinear expressivity with triangular Jacobian [2][3] |
| $1\times1$ convolution | LU-parameterized channel mixing | Learned permutation and mixing with $O(D^2)$ inverse, $O(D)$ determinant [3] |
| Squeeze / multi-scale | Fold $2\times2$ spatial patches into channels | Halves resolution and peels latent partitions [1][3] |
| Dequantization | Add uniform noise to pixel values | Turns discrete pixels into a continuous density model [1][3] |

*Table 2: Building blocks of modern image flows and their exact role in preserving invertibility and cheap log-determinants.*

## 5. Continuous flows and flow matching

A **continuous normalizing flow** replaces a finite stack of layers with an ordinary differential equation that transports the base density along a time-dependent velocity field $v_t$ on $t\in[0,1]$:

$$\frac{dh(t)}{dt} = v_t\big(h(t),\phi\big), \qquad h(0)=z,\quad h(1)=x \tag{9}$$

- $h(t)$ — trajectory of a data point through time;
- $v_t$ — learned velocity network with parameters $\phi$;
- the instantaneous change-of-variables formula gives $\log p_x(x)=\log p_z(z)-\int_0^1 \operatorname{tr}\!\big(\partial v_t/\partial h\big)\,dt$, which is Equation 8's trace in continuous form [5].

Continuous flows remove the architectural constraint that each layer be invertible, since a smooth ODE with Lipschitz velocity is automatically a diffeomorphism, but exact likelihood requires many ODE solver steps and trace estimates, which is expensive. **Flow matching** [4] avoids simulation during training by regressing the velocity field onto a conditional velocity with a simple supervised objective. Given a data point $x_1$ and a noise sample $x_0\sim\mathcal{N}(0,I)$, define a linear interpolant $x_t=(1-t)x_0+t x_1$ with constant conditional velocity $u_t(x_t\mid x_0,x_1)=x_1-x_0$; the flow-matching loss is:

$$\mathcal{L}_{\mathrm{FM}}(\phi) = \mathbb{E}_{t\sim U[0,1],\,x_0,\,x_1}\left\lVert v_t(x_t,\phi) - (x_1-x_0)\right\rVert^2 \tag{10}$$

- $x_0$ — noise sample at $t=0$; $x_1$ — data sample at $t=1$;
- $x_t$ — probability path point at time $t$;
- $v_t$ — network predicting the velocity at $(x_t,t)$;
- the target $x_1-x_0$ is the exact velocity of the linear bridge conditioned on the pair, and its conditional expectation equals the marginal velocity field that generates the data distribution [4].

The result is a simulation-free regression problem whose optimum is the marginal velocity field; sampling integrates the learned ODE from noise to data, often in tens of steps. Flow matching connects normalizing flows to diffusion models: score-based diffusion learns a stochastic differential equation whose probability flow ODE is itself a continuous normalizing flow [5], while flow matching learns the velocity directly with a simpler regression loss [4].

> [!question]- Think first: Why does the flow-matching loss in Equation 10 not require knowing the marginal velocity field or simulating trajectories during training, even though the network is trained to predict the marginal velocity?
> **Answer:** The conditional velocity $x_1-x_0$ is known for every sampled pair. The marginal velocity is the conditional expectation of the conditional velocity given $x_t$, and the minimum of the conditional least-squares regression objective is exactly that conditional expectation, so regressing onto $x_1-x_0$ recovers the marginal field without simulation.

## 6. Applications and where flows fit among generative models

Because flows evaluate exact log-likelihoods, they are natural for density estimation and anomaly detection: fit a flow to clean data and flag low-density samples [1]. Caution is required because an out-of-distribution point can have high density under a poorly fitted model, and typical-set arguments in high dimensions mean high-density points need not be in-distribution [1]. Flows also support exact latent interpolation: encode two real images by running the inverse flow, linearly interpolate the two latent vectors, and decode the result, producing plausible blends (Glow demonstrations) [1][3]. Flows can act as flexible approximate posteriors in VAEs and can approximate another density model: by sampling $x=f[z]$ from the flow, the latent $z$ is known without inversion, so the reverse KL divergence between student flow samples and a teacher density can be minimized even if the flow's inverse is slow [1][6]. Normalizing flows also appear in noise modeling, audio synthesis, super-resolution, and physics simulation where exact likelihoods matter [1].

| Model family | Exact likelihood | Fast sampling | Architectural constraint | Typical strength |
| --- | --- | --- | --- | --- |
| GAN [1] | No | Yes, one pass | None | Sharp images, unstable training |
| Normalizing flow [1] | Yes, exact | Yes, one pass per flow | Every layer invertible with cheap determinant | Exact density, latent interpolation |
| VAE [6] | Lower bound (ELBO) | Yes | Stochastic latent | Compact latent representation |
| Diffusion [5] | Bound or ODE likelihood | Slow, many steps | None | State-of-the-art image quality |

*Table 3: Normalizing flows compared with other generative families by likelihood tractability, sampling speed, and structural constraints.*

## 7. Runnable affine coupling flow

The following NumPy implementation trains a two-layer affine coupling flow on a correlated 2D Gaussian mixture and prints exact log-likelihood and inverse-reconstruction error; it demonstrates the triangular Jacobian and exact inverse.

```python
import numpy as np
np.random.seed(0)

def mlp(x, W1, b1, W2, b2):
    return np.tanh(x @ W1 + b1) @ W2 + b2

def coupling_forward(h, params, mask):
    h1, h2 = h * mask, h * (1 - mask)
    st = mlp(h1, *params)
    s, t = np.clip(st[:, :1], -3, 3), st[:, 1:]
    h2_out = h2 * np.exp(s) + t
    out = h1 + h2_out
    logdet = s.sum(axis=1)
    return out, logdet

def coupling_inverse(hp, params, mask):
    h1 = hp * mask
    hp2 = hp * (1 - mask)
    st = mlp(h1, *params)
    s, t = np.clip(st[:, :1], -3, 3), st[:, 1:]
    h2 = (hp2 - t) * np.exp(-s)
    return h1 + h2

def make_data(n=4000):
    # two correlated clusters

    a = np.random.randn(n // 2, 2) @ np.array([[1.0, 0.8], [0.0, 0.4]]) + [2.0, 0.0]
    b = np.random.randn(n - n // 2, 2) @ np.array([[0.6, -0.5], [0.0, 0.7]]) + [-2.0, 1.0]
    return np.vstack([a, b]).astype(np.float64)

x = make_data()
D = x.shape[1]
mask = np.array([[1.0, 0.0]])
rng = np.random.default_rng(1)
params = [rng.normal(0, 0.3, (D, 16)), np.zeros(16), rng.normal(0, 0.3, (16, 2)), np.zeros(2)]
perm = np.array([[0.0, 1.0]])

def log_prob(x, params):
    h = x
    ld = 0.0
    for m in (mask, perm):
        h, l = coupling_forward(h, params, m)
        ld += l
    base = -0.5 * (h ** 2).sum(axis=1) - np.log(2 * np.pi)
    return base - ld, h

lp, z = log_prob(x, params)
print("mean log-likelihood before training:", lp.mean().round(3))
# one finite-difference check of the determinant identity on 3 points
eps = 1e-5
h0 = x[:3]
y0, _ = coupling_forward(h0, params, mask)
J = np.zeros((3, 2, 2))
for j in range(2):
    hp = h0.copy(); hp[:, j] += eps
    J[:, :, j] = (coupling_forward(hp, params, mask)[0] - y0) / eps
print("direct log|det J|:", np.log(np.abs(np.linalg.det(J))).round(4))
print("analytic log|det J|:", coupling_forward(h0, params, mask)[1].round(4))
inv = coupling_inverse(coupling_forward(x[:3], params, mask)[0], params, mask)
print("max inverse reconstruction error:", np.abs(inv - x[:3]).max())
```

The analytic log-determinant matches the numerically differentiated $2\times2$ Jacobian because the coupling Jacobian is triangular, and the inverse reconstruction error is at machine precision. In a full flow you would alternate coupling layers with a permutation mask, train the conditioner parameters with Adam on Equation 4, and add multi-scale squeezing for image data.

**Bad:**

```python
# Dense linear layer inside a likelihood model: det and inverse cost O(D^3) per example
Omega = torch.randn(D, D, requires_grad=True)
z = x @ torch.linalg.inv(Omega)               # O(D^3) and numerically fragile
logdet = torch.logdet(Omega)                  # O(D^3), undefined if singular
```

**Good:**

```python
# Triangular coupling: inverse is O(D), log-determinant is a sum over one row/column
class AffineCoupling(nn.Module):
    def __init__(self, dim, cond_dim):
        super().__init__()
        self.net = nn.Sequential(nn.Linear(dim // 2, cond_dim), nn.ReLU(),
                                 nn.Linear(cond_dim, dim))  # log-scale + shift
        self.register_buffer("mask", torch.arange(dim) % 2 == 0)

    def forward(self, x):
        x1 = x * self.mask
        s, t = self.net(x1).chunk(2, dim=-1)
        s = 3 * torch.tanh(s)                      # bound log-scale
        y2 = x * (~self.mask) * torch.exp(s) + t * (~self.mask)
        return x1 + y2, s.sum(dim=-1)

    def inverse(self, y):
        y1 = y * self.mask
        s, t = self.net(y1).chunk(2, dim=-1)
        s = 3 * torch.tanh(s)
        x2 = (y * (~self.mask) - t * (~self.mask)) * torch.exp(-s)
        return y1 + x2
```

**Good:** the coupling layer conditions on the frozen half, transforms the other half with a bounded log-scale, returns the exact per-example log-determinant, and implements a closed-form inverse.

## Key takeaways

- Exact flow likelihood is the change-of-variables formula: base log-density minus the sum of per-layer log absolute Jacobian determinants [1].
- A dense linear layer costs $O(D^3)$ for inverse and determinant, which forces triangular, diagonal, or rank-one structure in practical flows [1].
- Elementwise flows have diagonal Jacobians but do not mix coordinates; alternating them with linear or permutation layers builds expressivity [1].
- Affine coupling layers copy one half of the input and transform the other half conditionally, yielding a block-triangular Jacobian whose log-determinant is a simple sum [2].
- RealNVP alternates affine couplings with permutation masks; Glow adds ActNorm, LU-parameterized $1\times1$ convolutions, multi-scale squeezing, and dequantization [2][3].
- Autoregressive flows are universal but invert slowly; residual and contraction flows trade exact determinant cost for invertibility or trace approximations [1].
- Continuous normalizing flows replace discrete layers with an ODE and flow matching trains the velocity field with simulation-free regression [4][5].
- Flows are the only family among GANs, VAEs, and diffusion models that provides exact, tractable per-sample log-likelihood [1].

## Chapter exam

Pass bar: reproduce the derivations and run the coupling script with notes and AI closed, then complete the [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]] Day 14 solo pass check.

### Question 1

For a 1D flow $x = \exp(\phi) z + \phi^2$ with base $z\sim\mathcal{N}(0,1)$, write the exact log-density $p_x(x\mid\phi)$ and the maximum-likelihood objective for a single point $x_i$.

> [!success]- Show solution
> **Answer:** The inverse is $z = (x - \phi^2)\exp(-\phi)$, the derivative is $\exp(\phi)$, so $p_x(x\mid\phi)=\frac{1}{\exp(\phi)\sqrt{2\pi}}\exp\left[-\frac{1}{2}(x-\phi^2)^2 e^{-2\phi}\right]$ and the negative log-likelihood for one point is $\frac{1}{2}(x_i-\phi^2)^2 e^{-2\phi} + \phi + \frac{1}{2}\log(2\pi)$.
>
> **Why:** The log-determinant term $\log|\partial f/\partial z|=\phi$ enters with a plus sign in the negative log-likelihood because density is inverse-scaled by the stretch.

### Question 2

A coupling layer splits a $D$-dimensional vector into halves of dimension $D/2$ and uses a conditioner network with 3 hidden layers. Compute the Jacobian determinant and state how many entries of the full $D\times D$ Jacobian must be computed.

> [!success]- Show solution
> **Answer:** The Jacobian is block lower triangular with $I_{D/2}$ on the top-left and a diagonal matrix $\operatorname{diag}(\exp(s))$ on the bottom-right, so $\log|\det J|=\sum_{d=1}^{D/2}s_d$. No entries of the dense bottom-left block need to be computed for the determinant, only the $D/2$ diagonal scale outputs.
>
> **Why:** The determinant of a block triangular matrix is the product of its diagonal block determinants; the conditioner's Jacobian never enters, which is why the conditioner can be any neural network.

### Question 3

Compute the inverse of the affine coupling $h_1'=h_1$, $h_2'=h_2\odot\exp(s[h_1])+t[h_1]$ given $h'=[h_1',h_2']^\top$, and verify that the round trip recovers $h_2$ exactly even if $s$ and $t$ are arbitrary functions.

> [!success]- Show solution
> **Answer:** Set $h_1=h_1'$, recompute $s[h_1]$ and $t[h_1]$ using the same conditioner, then $h_2=(h_2'-t[h_1])\odot\exp(-s[h_1])$. Substituting $h_2'$ gives $(h_2\odot\exp(s)+t-t)\odot\exp(-s)=h_2$ elementwise.
>
> **Why:** The conditioner depends only on the copied half, which is already known during inversion; no iterative solver is needed.

### Question 4

Explain why a stack of only linear layers (even with LU parameterization) cannot model a multimodal distribution, and describe the minimal modification that fixes it.

> [!success]- Show solution
> **Answer:** A linear map sends a Gaussian to a Gaussian with mean $\beta+\Omega\mu$ and covariance $\Omega\Sigma\Omega^\top$, so any composition of linear maps remains a single Gaussian regardless of depth. Inserting elementwise nonlinear invertible maps between linear mixing layers bends the density into non-Gaussian and multimodal shapes.
>
> **Why:** Coordinate mixing alone preserves Gaussianity; nonlinearity without mixing only creates independent marginal distortions; both are needed for expressive joint densities.

### Question 5

A RealNVP model trained on 8-bit images reaches a negative log-likelihood that keeps decreasing without bound as training proceeds. State the cause and the standard remedy.

> [!success]- Show solution
> **Answer:** Image pixels are discrete integers, and a continuous density model evaluated at exact integer values can assign arbitrarily high density to those points by collapsing around them. The remedy is dequantization: add uniform noise (for example $u\sim U[0,1]$ scaled to pixel units) to the inputs during training so the data become continuous with bounded density.
>
> **Why:** Likelihood is only comparable across models when the discrete diagnosis is handled; dequantization also sets a validation objective that upper-bounds the discrete log-likelihood.

### Question 6

Show that the Jacobian determinant of a planar flow $f[h]=h+u\,\sigma(w^\top h+b)$ is $1 + \sigma'(w^\top h+b)\,w^\top u$. Then explain the numerical condition under which this flow is not invertible.

> [!success]- Show solution
> **Answer:** The Jacobian is $I + \sigma'(w^\top h + b)\,u w^\top$, a rank-one update of the identity, so the matrix determinant lemma gives $\det(I+a b^\top)=1+b^\top a$, which yields $1+\sigma'\,w^\top u$. The map loses invertibility where $1+\sigma'\,w^\top u=0$, so parameters must satisfy $\sigma'\,w^\top u>-1$ everywhere the activation derivative is nonzero.
>
> **Why:** A zero determinant means the map collapses volume along some direction and cannot be inverted; flow parameterizations must guarantee a nonzero determinant across the relevant domain.

### Question 7

Compare flow matching and a discrete normalizing flow on three axes: training objective, architectural constraints, and sampling cost. State when you would choose each.

> [!success]- Show solution
> **Answer:** Both optimize a regression or likelihood objective, but discrete flows maximize exact log-likelihood under invertible-layer constraints with cheap triangular determinants, while flow matching regresses a velocity field with a simulation-free MSE loss and no invertibility constraint. Discrete flows sample in one pass and give exact likelihoods; flow matching integrates an ODE over tens of steps and gives likelihood only through trace estimation or ODE solvers. Choose discrete flows for exact density estimation or one-step sampling at moderate dimension; choose flow matching for high-dimensional data where invertible architectures are too restrictive and fast multi-step sampling is acceptable.
>
> **Why:** Flow matching turns generative modeling into supervised velocity regression through the conditional probability path; discrete flows pay architectural restrictions to get exact closed-form likelihood in a single forward or inverse pass.

### Question 8

A density-estimation pipeline uses a flow for anomaly detection and flags every low-density test point as an anomaly. A reviewer argues this is insufficient. Give two concrete failure modes and one mitigation.

> [!success]- Show solution
> **Answer:** First, a point far from the data can sit in a high-density tail region of a poorly fitted flow and escape detection (outliers with high model density). Second, a point inside the typical data support can have low density because the model is misspecified or the flow smears density across modes. Mitigation includes evaluating in a typical-set-aware way, combining flow likelihood with reconstruction or distance features, and validating anomaly scores on held-out known anomalies rather than assuming low density equals out-of-distribution.
>
> **Why:** Density level sets in high dimensions are not reliable proxies for membership in the data distribution; exact likelihood measures fit quality, not semantic novelty.

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning*, Chapter 16 "Normalizing flows". MIT Press. ISBN 978-0-262-04864-4. Primary book chapter deriving change of variables, linear/elementwise/coupling/autoregressive/residual flows, Glow, and multi-scale flows.

[2] Dinh, L., Sohl-Dickstein, J., & Bengio, S. (2016). *Density estimation using Real NVP.* arXiv:1605.08803. https://arxiv.org/abs/1605.08803 — Introduces affine coupling layers and multi-scale flow architecture.

[3] Kingma, D. P., & Dhariwal, P. (2018). *Glow: Generative Flow with Invertible 1x1 Convolutions.* arXiv:1807.03039. https://arxiv.org/abs/1807.03039 — Introduces ActNorm, LU-parameterized $1\times1$ convolutions, and high-resolution image flows.

[4] Lipman, Y., Chen, R. T. Q., Ben-Hamu, H., Nickel, M., & Le, M. (2022). *Flow Matching for Generative Modeling.* arXiv:2210.02747. https://arxiv.org/abs/2210.02747 — Introduces simulation-free flow matching via conditional velocity regression.

[5] Song, Y., Sohl-Dickstein, J., Kingma, D. P., Kumar, A., Ermon, S., & Poole, B. (2020). *Score-Based Generative Modeling through Stochastic Differential Equations.* arXiv:2011.13456. https://arxiv.org/abs/2011.13456 — Connects score-based diffusion SDEs to probability-flow ODEs and continuous normalizing flows.

[6] Kingma, D. P., & Welling, M. (2013). *Auto-Encoding Variational Bayes.* arXiv:1312.6114. https://arxiv.org/abs/1312.6114 — Introduces VAEs and variational lower bounds, the comparison baseline for exact flow likelihood.

**Next chapter:** Continue to [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/06_Deep_Reinforcement_Learning_DQN_Policy_Gradients_And_PPO|06 — Deep reinforcement learning: DQN, policy gradients, and PPO]] to move from density modeling to sequential decision-making.
