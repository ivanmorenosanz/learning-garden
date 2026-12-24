---
type: lab
domain: AI
level: intermediate
status: consolidated
sources:
  - "Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020), Mathematics for Machine Learning, Cambridge University Press, ISBN 978-1-108-45514-5"
  - "Simon J. D. Prince (2023/2026), Understanding Deep Learning, MIT Press, ISBN 978-0-262-04864-4"
  - "Glorot & Bengio (2010), Understanding the difficulty of training deep feedforward neural networks, AISTATS 2010"
  - "He et al. (2015), Delving Deep into Rectifiers, arXiv:1502.01852"
  - "Ioffe & Szegedy (2015), Batch Normalization, arXiv:1502.03167"
  - "Ba, Kiros & Hinton (2016), Layer Normalization, arXiv:1607.06450"
  - "Loshchilov & Hutter (2017), Decoupled Weight Decay Regularization, arXiv:1711.05101"
  - "Nakkiran et al. (2019), Deep Double Descent, arXiv:1912.02292"
  - "He et al. (2015), Deep Residual Learning for Image Recognition, arXiv:1512.03385"
  - "Kipf & Welling (2016), Semi-Supervised Classification with Graph Convolutional Networks, arXiv:1609.02907"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Goodfellow et al. (2014), Generative Adversarial Networks, arXiv:1406.2661"
  - "Kingma & Dhariwal (2018), Glow, arXiv:1807.03039"
  - "Kingma & Welling (2013), Auto-Encoding Variational Bayes, arXiv:1312.6114"
  - "Ho, Jain & Abbeel (2020), Denoising Diffusion Probabilistic Models, arXiv:2006.11239"
  - "Lipman et al. (2022), Flow Matching for Generative Modeling, arXiv:2210.02747"
  - "Sutton & Barto (2018), Reinforcement Learning: An Introduction, 2nd ed., MIT Press"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]]"
  - "[[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs|Math and Deep Learning 6 Labs]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM, Reasoning, and Systems Performance Cheat Sheet]]"
tags:
  - ai
  - mathematics
  - deep-learning
  - cheat-sheet
  - decision-matrix
  - formulas
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Mathematics for Machine Learning and Understanding Deep Learning cheat sheet

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Companion: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Practice: [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs|Math and Deep Learning Labs]]

> [!abstract] Abstract
> This one-page desk reference condenses the formulas, decision rules, and common traps from *Mathematics for Machine Learning* [1] and *Understanding Deep Learning* [2]. It covers linear-algebra norms, projections, SVD, matrix calculus, Gaussian and Bayesian identities, constrained optimization with Lagrange multipliers and KKT conditions, PCA, EM, and SVMs, then maps the deep-learning side: maximum-likelihood losses, AdamW, initialization and normalization scaling, double descent, convolution and residual blocks, graph convolutions, Transformer attention, and the objectives of GANs, normalizing flows, VAEs, diffusion models, and reinforcement learning. Quick-selector tables tell you which tool to use for a given shape, objective, or failure mode.

**In one sentence:** Every core formula in classical and deep machine learning—from projections and matrix calculus to attention and diffusion—organized for rapid lookup and decision-making.

**If you remember only one thing:** Check dimensions, assumptions, and the optimizer or generative objective before plugging values into a formula; most deep-learning bugs are shape, scaling, or loss-sign errors, not missing obscure theorems.

## Tool selector flow

```mermaid
flowchart TD
    Q{"What is the task?"} -->|"Low-rank / projection"| SVD["SVD or Gram-Schmidt"]
    Q -->|"Unsupervised clusters"| EM["PCA + GMM / EM"]
    Q -->|"Constrained optimum"| KKT["Lagrange / KKT"]
    Q -->|"Supervised margin"| SVM["SVM / kernels"]
    Q -->|"Gradients"| AD["Reverse-mode autodiff"]
    Q -->|"Generative model"| GEN["GAN / Flow / VAE / Diffusion"]
    Q -->|"Sequential decisions"| RL["Policy gradient / Bellman"]
```

*Figure 1: Formula-to-tool selector for the classical and deep learning topics in this cheat sheet.*

## 1. Linear algebra, geometry, and decompositions

| Concept | Formula | Decision rule / trap |
|---|---|---|
| $L_p$ norm | $\lVert x\rVert_p = (\sum_i \lvert x_i\rvert^p)^{1/p}$ | $p=2$ Euclidean; $p=1$ sparsity-inducing; $p=\infty$ max coordinate. |
| Inner product / angle | $\langle x,y\rangle = x^\top y = \|x\|\|y\|\cos\theta$ | Orthogonal iff inner product is zero; normalize before cosine similarity. |
| Orthogonal projection | $\operatorname{proj}_U(x) = U(U^\top U)^{-1}U^\top x$ | For orthonormal $U$: $UU^\top x$. Least squares residual is $x-\operatorname{proj}$. |
| Gram–Schmidt | $q_j = \frac{a_j - \sum_{i<j}\langle q_i,a_j\rangle q_i}{\|\cdot\|}$ | Reorthogonalize twice for numerical stability; zero column signals linear dependence. |
| SVD | $A = U\Sigma V^\top$, $\sigma_1\ge\dots\ge\sigma_r\ge0$ | Optimal rank-$k$ approximation $A_k=\sum_{i\le k}\sigma_i u_i v_i^\top$; $\|A-A_k\|_F^2=\sum_{i>k}\sigma_i^2$. |
| Pseudoinverse | $A^+ = V\Sigma^+ U^\top$ | Minimum-norm least-squares solution $\hat w=A^+y$; interpolates when $d\ge n$. |
| Eigendecomposition | $A=S\Lambda S^{-1}$; symmetric SPD: $A=Q\Lambda Q^\top$ | Only use eigendecomposition for square matrices; SVD works everywhere. |
| Matrix inverse identities | $(AB)^{-1}=B^{-1}A^{-1}$; $(A+\lambda I)^{-1}$ via Sherman–Morrison | Regularize before inverting singular covariance or Gram matrices. |
| Quadratic form derivative | $\nabla_x (x^\top A x)= (A+A^\top)x$ | Symmetric $A$ gives $2Ax$; check symmetry before dropping the factor. |
| Trace / determinant tricks | $\nabla_A \operatorname{tr}(AB)=B^\top$; $\log\det A=\operatorname{tr}\log A$ | Determinant of covariance controls Gaussian entropy and log-likelihood. |

## 2. Matrix calculus and autodiff rules

| Rule | Forward | Gradient / adjoint |
|---|---|---|
| Elementwise multiply | $z = x\odot y$ | $\partial L/\partial x = (\partial L/\partial z)\odot y$ |
| Matrix multiply | $Z = XW$ | $\nabla_X = G W^\top$, $\nabla_W = X^\top G$ where $G=\nabla_Z L$ |
| Bias broadcast | $Z = X + b$ | $\nabla_b = \sum_{\text{batch}} G$; sum over broadcast axes |
| ReLU | $z=\max(0,x)$ | $\partial L/\partial x = \partial L/\partial z \cdot \mathbb{1}[x>0]$ |
| Softmax + CE | $p=\operatorname{softmax}(z)$, $L=-\log p_y$ | $\partial L/\partial z = p - e_y$ (numerically stable form) |
| Sigmoid + BCE | $\sigma(z)=1/(1+e^{-z})$ | $\partial L/\partial z = \hat y - y$ |
| Tanh | $\tanh(z)$ | derivative $1-\tanh^2(z)$ |
| LayerNorm (per sample) | $\hat x=(x-\mu)/\sqrt{\sigma^2+\epsilon}$ | Mean-centering and variance scaling couple all features in one row |
| Reverse-mode autodiff | tape + reverse topological order | One backward pass gives all gradients at ~constant factor of forward; accumulate with `+=`. |

## 3. Probability, Bayes, and Gaussians

| Topic | Formula | Notes |
|---|---|---|
| Bayes' rule | $p(x\mid y)=\frac{p(y\mid x)p(x)}{p(y)}$ | Posterior $\propto$ likelihood $\times$ prior; evidence is normalizer. |
| Multivariate Gaussian | $\mathcal{N}(x;\mu,\Sigma)=\frac{1}{(2\pi)^{d/2}\lvert\Sigma\rvert^{1/2}}\exp\!\big(-\tfrac12(x-\mu)^\top\Sigma^{-1}(x-\mu)\big)$ | Work in log space: $-\tfrac12(d\log 2\pi+\log\lvert\Sigma\rvert+\text{quadratic})$. |
| Gaussian conditioning | $\mu_{A\mid B}=\mu_A+\Sigma_{AB}\Sigma_{BB}^{-1}(x_B-\mu_B)$; $\Sigma_{A\mid B}=\Sigma_{AA}-\Sigma_{AB}\Sigma_{BB}^{-1}\Sigma_{BA}$ | Foundation of Kalman filtering and Gaussian processes. |
| Gaussian marginal | $x\sim\mathcal{N}(\mu,\Sigma)\Rightarrow Ax+b\sim\mathcal{N}(A\mu+b,A\Sigma A^\top)$ | Linear transformations stay Gaussian. |
| Gaussian entropy | $H=\tfrac12\log\!\big((2\pi e)^d\lvert\Sigma\rvert\big)$ | Maximum entropy for fixed covariance. |
| KL divergence (same dim) | $D_{\mathrm{KL}}(p\Vert q)=\mathbb{E}_p[\log p-\log q]\ge0$ | Not symmetric; zero iff $p=q$ a.e. |
| Diagonal Gaussian KL vs prior | $D_{\mathrm{KL}}(q\Vert\mathcal{N}(0,I))=-\tfrac12\sum_j(1+\log\sigma_j^2-\mu_j^2-\sigma_j^2)$ | Always computed per sample in VAEs. |
| Cross-entropy / NLL | $H(p,q)=-\sum_x p(x)\log q(x)$ | Minimizing NLL = maximizing likelihood = minimizing cross-entropy. |
| Change of variables | $p_X(x)=p_Z(f^{-1}(x))\left\lvert\det\frac{\partial f^{-1}}{\partial x}\right\rvert$ | Foundation of normalizing flows and reparameterization. |
| Reparameterization | $z=\mu+\sigma\odot\epsilon,\ \epsilon\sim\mathcal{N}(0,I)$ | Moves randomness outside parameters so gradients flow. |
| Jensen's inequality | $\log\mathbb{E}[Y]\ge\mathbb{E}[\log Y]$ | Derives the ELBO lower bound. |

## 4. Optimization, Lagrange, KKT, and losses

| Concept | Formula | Decision rule |
|---|---|---|
| Gradient descent | $\theta_{t+1}=\theta_t-\eta\nabla_\theta L$ | First-order; scale-sensitive; use normalization or adaptive optimizers. |
| Momentum / Nesterov | $v_t=\beta v_{t-1}+\nabla L$; $\theta_{t+1}=\theta_t-\eta v_t$ | Dampens oscillation in ravines; accelerates consistent directions. |
| Adam | $m_t=\beta_1 m_{t-1}+(1-\beta_1)g_t$, $v_t=\beta_2 v_{t-1}+(1-\beta_2)g_t^2$; $\hat m,\hat v$ bias-corrected; $\theta\leftarrow\theta-\eta\hat m/(\sqrt{\hat v}+\epsilon)$ | Default for transformers and sparse gradients. |
| AdamW | $\theta_{t+1}=(1-\eta\lambda)\theta_t-\eta\hat m/(\sqrt{\hat v}+\epsilon)$ | Decoupled weight decay; preferred over L2-in-loss coupling [7]. |
| Lagrange (equality) | $\mathcal{L}(x,\lambda)=f(x)+\lambda^\top g(x)$; $\nabla_x\mathcal{L}=0$, $g(x)=0$ | For inequality constraints use KKT: $\lambda_i\ge0$, $\mu_j g_j(x)=0$ (complementary slackness). |
| Convexity tests | Hessian PSD; composition rules: norm, max, log-sum-exp are convex | Each stationary point of a convex problem is globally optimal. |
| MLE | $\hat\theta=\arg\max_\theta\sum_i\log p(x_i\mid\theta)$ | Choose loss = negative log-likelihood. |
| Gaussian regression MLE | $L=\tfrac{1}{2\sigma^2}\sum_i(y_i-f(x_i))^2+\text{const}$ | MSE assumes homoscedastic Gaussian noise. |
| Bernoulli classification MLE | $L=\sum_i[y_i\log\hat y_i+(1-y_i)\log(1-\hat y_i)]$ | BCE; pair with sigmoid logits for stability. |
| Softmax cross-entropy | $L=-\log\frac{e^{z_y}}{\sum_c e^{z_c}}$ | Multi-class NLL; use log-sum-exp trick. |
| Huber loss | quadratic for $\lvert r\rvert\le\delta$, linear otherwise | Robust to outliers. |
| Regularized objective | $\min L(\theta)+\lambda\|\theta\|_2^2$ or $\lambda\|\theta\|_1$ | L2 shrinks weights; L1 induces sparsity. |

## 5. Central ML algorithms: PCA, EM, SVM

| Method | Objective / update | Key property and trap |
|---|---|---|
| PCA | Eigendecompose $\Sigma=\frac1N X_c^\top X_c$; project $Z=X_c W_k$ | Directions maximize variance and minimize reconstruction error; center data first. |
| Whitening | $Z=X_c W\Lambda^{-1/2}$ | Decorrelates and unit-scales; must use training covariance at inference. |
| GMM likelihood | $p(x)=\sum_{k=1}^K\pi_k\mathcal{N}(x;\mu_k,\Sigma_k)$ | Soft assignments; needs covariance floor for numerical stability. |
| EM E-step | $r_{ik}=\frac{\pi_k\mathcal{N}(x_i;\mu_k,\Sigma_k)}{\sum_j\pi_j\mathcal{N}(x_i;\mu_j,\Sigma_j)}$ | Posterior responsibilities under current parameters. |
| EM M-step | $N_k=\sum_i r_{ik}$; $\pi_k=N_k/N$; $\mu_k=\frac{1}{N_k}\sum_i r_{ik}x_i$; $\Sigma_k=\frac{1}{N_k}\sum_i r_{ik}(x_i-\mu_k)(x_i-\mu_k)^\top$ | Observed-data log-likelihood is non-decreasing each iteration. |
| Hard vs soft clustering | $k$-means = EM with isotropic fixed covariance and hard $r_{ik}\in\{0,1\}$ | $k$-means assumes spherical clusters; GMM allows elliptical shapes. |
| SVM primal (soft margin) | $\min_{w,b,\xi}\ \tfrac12\|w\|^2+C\sum_i\xi_i$ s.t. $y_i(w^\top x_i+b)\ge1-\xi_i,\ \xi_i\ge0$ | Margins maximize; $C$ trades margin width vs violations. |
| SVM dual | $\max_\alpha \sum_i\alpha_i-\tfrac12\sum_{i,j}\alpha_i\alpha_j y_i y_j x_i^\top x_j$ s.t. $0\le\alpha_i\le C$, $\sum_i\alpha_i y_i=0$ | Only support vectors have $\alpha_i>0$; kernel trick replaces $x_i^\top x_j$ with $k(x_i,x_j)$. |

## 6. Deep learning: losses, optimization, initialization, normalization

| Topic | Formula / rule | Practical guidance |
|---|---|---|
| He initialization (ReLU) | $\operatorname{Var}(W)=2/\text{fan}_\text{in}$ | Preserves second moment through ReLU stacks; standard for ReLU CNNs/MLPs [4]. |
| Glorot / Xavier | $\operatorname{Var}(W)=2/(\text{fan}_\text{in}+\text{fan}_\text{out})$ | Balanced for linear/tanh/sigmoid; standard for Transformer linear layers. |
| BatchNorm | $\hat x=(x-\mu_B)/\sqrt{\sigma_B^2+\epsilon}$, then $\gamma\hat x+\beta$ | Normalizes across batch per feature; use running stats at inference; sensitive to small batch size [5]. |
| LayerNorm | Normalize across features within each example, then $\gamma,\beta$ | Batch-independent; standard in Transformers and sequence models [6]. |
| RMSNorm | $x/\sqrt{\tfrac1d\sum_j x_j^2+\epsilon}\odot\gamma$ | Drops mean centering; cheaper and common in modern LLMs. |
| Residual block | $y = x + F(x)$ | Identity path enables very deep training and gradient flow [8]. |
| Vanishing / exploding gradients | Product of Jacobians $\prod_l \partial h_l/\partial h_{l-1}$ | Use residual connections, normalization, appropriate init, gradient clipping. |
| Double descent | Test error peaks near interpolation threshold $d\approx n$, then falls for $d\gg n$ | With label noise; more data or larger overparameterized models can both help in different regimes [9]. |

## 7. Architectures: CNN, ResNet, GNN, Transformer

| Architecture | Core equation | Shapes / notes |
|---|---|---|
| 2D convolution | $(W*X)_{i,j,c_\text{out}}=\sum_{u,v,c_\text{in}}W_{u,v,c_\text{in},c_\text{out}}X_{i+u,j+v,c_\text{in}}+b$ | Output $H'=\lfloor(H+2p-k)/s\rfloor+1$; weight sharing and locality. |
| ResNet | $y = x + F(x;W)$; projection shortcut if dimensions differ | $1\times1$ conv adjusts channel count for residual add [8]. |
| GCN layer | $H^{(l+1)}=\sigma\!\big(\tilde D^{-1/2}\tilde A\tilde D^{-1/2}H^{(l)}W^{(l)}\big)$ | $\tilde A=A+I$ adds self-loops; symmetric normalization controls degree scaling [10]. |
| Graph attention | $\alpha_{ij}=\operatorname{softmax}_j(\operatorname{LeakyReLU}(a^\top[Wh_i\Vert Wh_j]))$ | Neighbors weighted by learned attention. |
| Scaled dot-product attention | $\operatorname{Attn}(Q,K,V)=\operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}+M\right)V$ | Scale prevents softmax saturation; causal mask sets future positions to $-\infty$ [11]. |
| Multi-head attention | $\operatorname{Concat}(\text{head}_1,\dots,\text{head}_h)W^O$; $\text{head}_i=\operatorname{Attn}(QW_i^Q,KW_i^K,VW_i^V)$ | Each head uses $d_k=d_\text{model}/h$; cost $O(n^2 d)$ in sequence length $n$. |
| Transformer block | $x\leftarrow x+\operatorname{MHA}(\operatorname{LN}(x))$; $x\leftarrow x+\operatorname{FFN}(\operatorname{LN}(x))$ | Pre-LN is standard for stability; FFN expands $d\to4d\to d$. |
| Positional encoding | Sinusoidal PE or learned embeddings or RoPE rotations | Attention is permutation-invariant without position information. |

## 8. Generative models and reinforcement learning

| Model / method | Objective or training signal | Sampling / inference |
|---|---|---|
| GAN | $\min_G\max_D\ \mathbb{E}_{x}[\log D(x)]+\mathbb{E}_{z}[\log(1-D(G(z)))]$ | Adversarial; mode collapse and unstable training are common [12]. |
| Wasserstein GAN | Earth-mover distance approximate with 1-Lipschitz critic via weight clipping or gradient penalty | Smoother gradients than JS-divergence GAN. |
| Normalizing flow | $\log p_X(x)=\log p_Z(f^{-1}(x))+\sum_i\log\lvert\det J_{f_i^{-1}}\rvert$ | Exact likelihood; invertible architectures (e.g., coupling + $1\times1$ conv) [13]. |
| VAE ELBO | $\log p(x)\ge \mathbb{E}_{q(z\mid x)}[\log p(x\mid z)]-D_{\mathrm{KL}}(q(z\mid x)\Vert p(z))$ | Reparameterized amortized inference; balance reconstruction vs KL ($\beta$-VAE) [14]. |
| DDPM forward | $q(x_t\mid x_0)=\mathcal{N}(\sqrt{\bar\alpha_t}x_0,(1-\bar\alpha_t)I)$; $\bar\alpha_t=\prod_{s\le t}(1-\beta_s)$ | Closed-form noising; choose schedule to reach near-zero $\bar\alpha_T$. |
| DDPM reverse posterior | $\mu_t=\frac{\sqrt{\bar\alpha_{t-1}}\beta_t}{1-\bar\alpha_t}\hat x_0+\frac{\sqrt{\alpha_t}(1-\bar\alpha_{t-1})}{1-\bar\alpha_t}x_t$; $\tilde\beta_t=\frac{1-\bar\alpha_{t-1}}{1-\bar\alpha_t}\beta_t$ | Noise-prediction network $\epsilon_\theta(x_t,t)$ trained with simple MSE [15]. |
| DDPM training loss | $\mathbb{E}_{x_0,t,\epsilon}\big[\|\epsilon-\epsilon_\theta(\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon,t)\|^2\big]$ | Equivalent to a weighted variational bound; simple and stable. |
| Flow matching | Regress velocity $v_\theta(x_t,t)$ to $x_1-x_0$ along $x_t=(1-t)x_0+t x_1$ | Simulation-free CNF training; straight paths for fast sampling [16]. |
| RL return | $G_t=\sum_{k=0}^\infty\gamma^k R_{t+k}$ | Discount $\gamma\in[0,1)$ balances immediate vs long-term reward. |
| Policy gradient | $\nabla_\theta J(\theta)=\mathbb{E}[\nabla_\theta\log\pi_\theta(a_t\mid s_t)\,G_t]$ | High variance; subtract baseline to reduce variance without adding bias. |
| Bellman optimality | $V^*(s)=\max_a\sum_{s'}P(s'\mid s,a)[R(s,a,s')+\gamma V^*(s')]$ | Dynamic programming and $Q$-learning target. |
| TD / $Q$-learning target | $y=r+\gamma\max_{a'}Q(s',a')$; loss $(Q(s,a)-y)^2$ | Off-policy value learning; bootstrap target should be target-network stabilized. |

## 9. Decision selectors and traps

| Question | Use this | Avoid this |
|---|---|---|
| Compress a matrix by rank | Truncated SVD | Eigendecomposition without centering or on non-square matrices |
| Label unlabeled continuous data into elliptical clusters | GMM with EM | $k$-means if cluster covariances differ strongly |
| Reduce dimensionality for downstream models | PCA (linear) or autoencoder (nonlinear) | PCA before feature scaling when units differ |
| Constrained optimization with inequalities | KKT conditions / convex solver | Dropping constraints or ignoring multiplier sign |
| Classifier with clear margin and kernel flexibility | SVM (linear or RBF kernel) | Deep network when dataset is small and tabular |
| Deep network not converging | Check init, normalization, LR, gradient norms, loss sign | Randomly increasing depth or learning rate |
| Very deep CNN | Residual connections + BatchNorm/LayerNorm | Plain stacked ReLU convolution layers without normalization |
| Need exact likelihood density | Normalizing flow or autoregressive model | GAN (implicit likelihood) or vanilla VAE (lower bound only) |
| Need fast high-quality image synthesis | Diffusion model | GANs if training stability is a hard constraint |
| Need calibrated probabilistic latent representation | VAE with tuned KL weight | Deterministic autoencoder for likelihood claims |

> [!question]- Think first: Why does subtracting the mean before PCA change the resulting components?
> **Solution:** PCA maximizes variance around the mean; without centering, the first principal component aligns with the offset from the origin rather than the direction of maximum covariance, so the subspace mixes the mean direction with true variance directions. Always center before covariance eigendecomposition or SVD.

Before checking the gradient derivation in the challenge, verify the shapes of every matrix on paper.

> [!success]- Show solution: Challenge — reconstruct the full reverse-mode gradient of a two-layer affine-ReLU MSE network on paper
> **Answer:** With $H = \operatorname{ReLU}(XW_1+b_1)$, $\hat Y=HW_2+b_2$, $L=\frac1N\|\hat Y-Y\|_F^2$, the adjoint is $G=\frac{2}{N}(\hat Y-Y)$, then $\nabla W_2=H^\top G$, $\nabla b_2=\sum G$, $\nabla H=G W_2^\top$, $\nabla_{\text{pre}}= \nabla H\odot\mathbb{1}[H>0]$, $\nabla W_1=X^\top\nabla_{\text{pre}}$, and $\nabla b_1=\sum\nabla_{\text{pre}}$. Check every shape against matrix dimensions and verify against finite differences.
>
> **Why:** Reverse-mode autodiff applies the chain rule through local Jacobians in reverse topological order; writing the adjoint recurrences explicitly catches transpose, broadcast-sum, and ReLU-mask bugs.

## 10. Formula-to-lab map

| Cheat-sheet section | Verified lab | Key assertion |
|---|---|---|
| §1 Linear algebra / SVD | [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs\|Lab 1 (SVD)]] | Orthogonality error `< 1e-12`; Frobenius error equals discarded singular energy |
| §5 PCA / EM | [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs\|Lab 2 (PCA+EM)]] | EM log-likelihood non-decreasing; recovered means within `0.1` |
| §2 Matrix calculus | [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs\|Lab 3 (Autograd)]] | Relative gradient error `< 1e-6` vs finite differences |
| §6 Init / normalization | [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs\|Lab 4 (Init+Norm)]] | He RMS near 1; BN/LN mean 0 variance 1 |
| §6 Double descent | [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs\|Lab 5 (Double descent)]] | Peak near $d=n_\text{train}$ with second descent |
| §8 VAE / diffusion | [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs\|Lab 6 (DDPM+VAE)]] | Oracle reverse sampler recovers Gaussian; KL matches MC |

## References

[1] Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020). *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. Primary source for linear algebra, vector calculus, probability, optimization, PCA, GMM, and SVM formulas. https://mml-book.github.io/

[2] Simon J. D. Prince (2023/2026). *Understanding Deep Learning.* MIT Press, ISBN 978-0-262-04864-4. Primary source for losses, optimization, initialization, normalization, double descent, architecture, generative, and RL formulas. https://udlbook.github.io/udlbook/

[3] Xavier Glorot, Yoshua Bengio (2010). *Understanding the difficulty of training deep feedforward neural networks.* AISTATS 2010, PMLR 9, 249–256. Introduces Xavier/Glorot initialization.

[4] Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun (2015). *Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification.* arXiv:1502.01852. Introduces He initialization for ReLU networks. https://arxiv.org/abs/1512.01852

[5] Sergey Ioffe, Christian Szegedy (2015). *Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift.* arXiv:1502.03167. Introduces batch normalization. https://arxiv.org/abs/1502.03167

[6] Jimmy Lei Ba, Jamie Ryan Kiros, Geoffrey E. Hinton (2016). *Layer Normalization.* arXiv:1607.06450. Introduces layer normalization. https://arxiv.org/abs/1607.06450

[7] Ilya Loshchilov, Frank Hutter (2017). *Decoupled Weight Decay Regularization.* arXiv:1711.05101. Introduces AdamW and decoupled weight decay. https://arxiv.org/abs/1711.05101

[8] Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun (2015). *Deep Residual Learning for Image Recognition.* arXiv:1512.03385. Introduces residual networks. https://arxiv.org/abs/1512.03385

[9] Preetum Nakkiran, Gal Kaplun, Yamini Bansal, Tristan Yang, Boaz Barak, Ilya Sutskever (2019). *Deep Double Descent: Where Bigger Models and More Data Hurt.* arXiv:1912.02292. Describes the double-descent phenomenon. https://arxiv.org/abs/1912.02292

[10] Thomas N. Kipf, Max Welling (2016). *Semi-Supervised Classification with Graph Convolutional Networks.* arXiv:1609.02907. Introduces graph convolutional networks. https://arxiv.org/abs/1609.02907

[11] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, Illia Polosukhin (2017). *Attention Is All You Need.* arXiv:1706.03762. Introduces scaled dot-product multi-head attention and the Transformer. https://arxiv.org/abs/1706.03762

[12] Ian J. Goodfellow, Jean Pouget-Abadie, Mehdi Mirza, Bing Xu, David Warde-Farley, Sherjil Ozair, Aaron Courville, Yoshua Bengio (2014). *Generative Adversarial Networks.* arXiv:1406.2661. Introduces adversarial generative training. https://arxiv.org/abs/1406.2661

[13] Diederik P. Kingma, Prafulla Dhariwal (2018). *Glow: Generative Flow with Invertible 1x1 Convolutions.* arXiv:1807.03039. Advances invertible normalizing flows. https://arxiv.org/abs/1807.03039

[14] Diederik P. Kingma, Max Welling (2013). *Auto-Encoding Variational Bayes.* arXiv:1312.6114. Introduces the VAE and ELBO with reparameterization. https://arxiv.org/abs/1312.6114

[15] Jonathan Ho, Ajay Jain, Pieter Abbeel (2020). *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. Introduces DDPM forward/reverse equations and loss. https://arxiv.org/abs/2006.11239

[16] Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, Maximilian Nickel, Matt Le (2022). *Flow Matching for Generative Modeling.* arXiv:2210.02747. Introduces simulation-free flow matching. https://arxiv.org/abs/2210.02747

[17] Richard S. Sutton, Andrew G. Barto (2018). *Reinforcement Learning: An Introduction* (2nd ed.). MIT Press. Primary source for returns, Bellman equations, policy gradients, and temporal-difference learning.

**Next chapter:** Continue to the [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM, Reasoning, and Systems Performance Cheat Sheet]] for tokenization, attention sizing, GRPO, agents, MCP, roofline, and disaggregated serving formulas.
