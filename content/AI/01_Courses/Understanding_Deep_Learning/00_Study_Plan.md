---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Prince, S. J. D. (2023/2026). Understanding Deep Learning. MIT Press. ISBN 978-0-262-04864-4, chapters 1–21."
  - "Cybenko, G. (1989). Approximation by superpositions of a sigmoidal function. MCSS 2(4), 303–314."
  - "Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. Nature 323, 533–536."
  - "Kingma, D. P., Ba, J. (2014). Adam: A Method for Stochastic Optimization. arXiv:1412.6980."
  - "Loshchilov, I., Hutter, F. (2017). Decoupled Weight Decay Regularization. arXiv:1711.05101."
  - "Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention Is All You Need. arXiv:1706.03762."
  - "Nakkiran, P., Kaplun, G., Bansal, Y., et al. (2019). Deep Double Descent. arXiv:1912.02292."
  - "Kingma, D. P., Welling, M. (2013). Auto-Encoding Variational Bayes. arXiv:1312.6114."
  - "Ho, J., Jain, A., Abbeel, P. (2020). Denoising Diffusion Probabilistic Models. arXiv:2006.11239."
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning — course index]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks|01 — Supervised learning, shallow and deep networks]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood|02 — Loss functions and maximum likelihood]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam|03 — Fitting models: SGD, momentum, and Adam]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|04 — Gradients, backpropagation, and initialization]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - deep-learning
  - course
  - study-plan
  - understanding-deep-learning
created: 2026-12-24
updated: 2026-12-24
---

# 00 — Understanding deep learning study plan (16 days)

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning — course index]] · Start: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks|01 — Supervised learning, shallow and deep networks]]

**In one sentence:** This plan turns the twenty-one chapters of Prince's *Understanding Deep Learning* into sixteen daily skills — from piecewise-linear networks and maximum-likelihood losses through backpropagation, convolutions, transformers, graph networks, normalization, generative models, reinforcement learning, and theory and ethics — each anchored in a derivation, a runnable PyTorch check, and a closed-book pass standard.

**If you remember only one thing:** Every day ends with numbers you can derive and a script that reproduces them; if the script fails or the derivation cannot be written from memory, the day is not finished.

## How to use this plan

- Complete one day per session in order; attempt the try-it-first cold drill with notes and AI closed before reading the linked chapter note.
- After the cold drill, read the chapter note and run its Python/PyTorch snippets locally; record the exact output or error as evidence.
- Use one Topic AI tutor prompt per day for feedback or quizzing, and finish only when you pass the Solo pass check with notes and AI closed.
- For every failed Solo pass check, repeat the cold drill at the start of the next session before moving on.
- Log the date and confidence in the tracker, then schedule the D+1, D+3, D+7, and D+16 reviews.

## Setup checklist

- Python 3.11 or newer: `python3 --version` must print 3.11+.
- Create an isolated environment: `python3 -m venv .venv && source .venv/bin/activate`.
- Install libraries: `pip install "torch>=2.2" numpy matplotlib jupyter` (NumPy and Matplotlib cover the plotting checks; PyTorch covers autograd and optimizers).
- Verify PyTorch and CPU or GPU execution: `python3 -c "import torch; print(torch.__version__, torch.cuda.is_available())"`.
- Confirm autograd works on a scalar: `python3 -c "import torch; x=torch.tensor(2.0, requires_grad=True); y=x**3; y.backward(); print(x.grad)"` must print `tensor(12.)`.
- Download the book's companion notebooks from the official site (udlbook.com) if you want interactive figures; the chapter notes here are self-contained.
- Keep every lab script in a local `udl_labs/` folder and seed random number generators (`torch.manual_seed(0)`, `np.random.default_rng(0)`) so results are reproducible.
- Optional GPU: set a hard spending cap if using cloud notebooks; all mandatory checks in Theme 1 run on CPU in seconds.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (10–20 min) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Characterize shallow ReLU networks as piecewise-linear functions and count linear regions | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks\|01 — Supervised learning, shallow and deep networks]] | For a 1D shallow ReLU network with $D=3$ hidden units, write the output equation, sketch the case where joints lie at $x=-1,0,1$, and compute the slope and intercept of each of the four regions from chosen $\theta,\phi$ values. Then derive the parameter count for a deep network with $K=3$ hidden layers of width $D=4$. | You write the general shallow equation $y=\phi_0+\sum_d\phi_d a[\theta_{d0}+\theta_{d1}x]$, state at most $D+1$ regions, compute the four region slopes from your numbers, and derive the deep region bound $(D+1)^K$ and parameter count $3D+1+(K-1)D(D+1)$ for scalar input/output. |
| Day 2 | Derive least squares, BCE, and softmax cross-entropy from maximum likelihood | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood\|02 — Loss functions and maximum likelihood]] | Starting from a Gaussian likelihood with mean $f[x,\phi]$ and fixed variance, derive the negative log-likelihood and show the variance cancels. Then compute the binary cross-entropy for $\lambda=0.8, y=1$ and for $\lambda=0.8, y=0$. | You derive $L=\sum_i (y_i-f_i)^2$ up to positive constants, compute BCE values $-\\ln 0.8 \approx 0.223$ and $-\\ln 0.2 \approx 1.609$, write the softmax formula and the log-sum-exp stable cross-entropy, and show $D_{\mathrm{KL}}(q\\|p)=H(q,p)-H(q)$. |
| Day 3 | Apply gradient descent, line search, and SGD on convex and non-convex losses | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam\|03 — Fitting models: SGD, momentum, and Adam]] | For $L(\phi)=\phi_0^2+\phi_1^2$ starting at $(2,3)$ with $\alpha=0.1$, compute two gradient-descent steps by hand. Then explain in one paragraph why a saddle point can stop a small-gradient stopping rule. | You compute $(1.6,2.4)$ then $(1.28,1.92)$, explain gradient descent's deterministic trajectory, define local minimum, saddle point, minibatch, epoch, and contrast full-batch with stochastic updates including why $\mathbb{E}[\nabla L_{B}]=\nabla L$. |
| Day 4 | Contrast momentum, Nesterov, Adam bias correction, and AdamW | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam\|03 — Fitting models: SGD, momentum, and Adam]] | Run Adam's first two steps on a scalar with $g_1=2, g_2=-1$, $\beta=0.9, \gamma=0.999, \alpha=0.01, \epsilon=10^{-8}$; compute $m_1,\tilde m_1,v_1,\tilde v_1$ and the first update. Then write the effective-weight-decay difference between Adam+L2 and AdamW. | You compute $m_1=0.2,\tilde m_1=2.0,v_1=0.004,\tilde v_1=4.0,\Delta\phi=-0.01$, write both Adam update equations and the bias-correction denominators, state $\hat m/(\sqrt{\hat v}+\epsilon)$, and explain decoupled weight decay $\phi\leftarrow\phi-\alpha\lambda\phi$ before the adaptive step. |
| Day 5 | Derive backpropagation for a two-layer ReLU MLP and verify against autograd | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization\|04 — Gradients, backpropagation, and initialization]] | For a network $h=a(W_1 x+b_1)$, $y=W_2 h+b_2$, $\ell=\frac12(y-t)^2$ with $W_1\in\mathbb R^{2\times2}$, write dimensions and the three backward equations for $\partial\ell/\partial W_2$, $\partial\ell/\partial b_2$, $\partial\ell/\partial W_1$. | You state $\partial\ell/\partial b_2=\partial\ell/\partial y$, $\partial\ell/\partial W_2=(\partial\ell/\partial y)h^T$, $\partial\ell/\partial h=W_2^T\partial\ell/\partial y$, $\partial\ell/\partial f_1=\mathbf{1}[f_1>0]\odot\partial\ell/\partial h$, $\partial\ell/\partial W_1=(\partial\ell/\partial f_1)x^T$, and verify the shapes match each parameter. |
| Day 6 | Derive He and Xavier initialization and diagnose vanishing or exploding gradients | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization\|04 — Gradients, backpropagation, and initialization]] | Starting from $\mathrm{Var}[f'_i]=\sum_j\sigma_\Omega^2\mathbb{E}[h_j^2]$ and $\mathbb{E}[h_j^2]=\sigma_f^2/2$ for ReLU, derive $\sigma_\Omega^2=2/D_h$. Then compute the standard deviation of weights for fan-in 256 under He and Xavier. | You derive the variance recursion step by step, state He $\sigma^2=2/D_h$, backward $2/D_{h'}$, compromise $4/(D_h+D_{h'})$, Xavier $2/(\mathrm{fan}_{in}+\mathrm{fan}_{out})$, compute $\sqrt{2/256}=0.0884$ and $\sqrt{2/512}=0.0625$, and explain why large init explodes and small init vanishes. |
| Day 7 | Diagnose underfitting, overfitting, and double descent on a validation curve | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization\|01 — Performance, double descent, and regularization]] | Given train/validation error pairs across model capacities, sketch the classical bias-variance curve and the double-descent curve, and identify the interpolation threshold. Then list three explicit regularizers and one implicit regularizer. | You define train, validation, test error, bias-variance decomposition, interpolation threshold, double descent (model-wise, sample-wise, epoch-wise), L1/L2/dropout/data augmentation, and explain early stopping and SGD noise as implicit regularization. |
| Day 8 | Compute convolution output shapes and trace one residual block | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks\|02 — Convolutional and residual networks]] | For a 32×32×3 frame, a 3×3 convolution with 16 filters, stride 1, padding 1, compute output shape and parameter count including bias; then add a residual shortcut and check shapes when channel, width, or stride changes. | You compute 32×32×16 output and $3\cdot3\cdot3\cdot16+16=448$ parameters, write the convolution and cross-correlation formulas, compute receptive field growth, and explain projection shortcuts, BatchNorm, LayerNorm, and why residuals ease optimization. |
| Day 9 | Compute scaled dot-product attention, multi-head shapes, and causal masking | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention\|03 — Transformers and self-attention]] | For 4 tokens, $d_{model}=8$, 2 heads, $d_k=4$, write the Q, K, V projection shapes, compute attention score matrix shape, and apply a causal mask before softmax. Explain why $\sqrt{d_k}$ is used. | You derive $\mathrm{softmax}(QK^T/\sqrt{d_k}+M)V$ with shapes, compute per-head $4\times4$ scores and concatenated $4\times8$ output, explain $\sqrt{d_k}$ variance scaling, mask value $-\infty$ before softmax, positional encodings, and the transformer block order. |
| Day 10 | Run one graph message-passing step and distinguish invariance from equivariance | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/04_Graph_Neural_Networks\|04 — Graph neural networks]] | For a 3-node graph with adjacency $\begin{bmatrix}0&1&1\\1&0&1\\1&1&0\end{bmatrix}$ and node features $H$, compute one sym-normalized $KH$ pass; then state where $K$ comes from and why permutation order does not matter. | You compute $\hat A=D^{-1/2}AD^{-1/2}$ or $\tilde D^{-1/2}\tilde A\tilde D^{-1/2}$ and one $KH$ step with dimensions, state permutation equivariance of node features and permutation invariance of graph readouts, and explain message passing, aggregation, and over-smoothing. |
| Day 11 | Compare GAN, normalizing flow, VAE, and diffusion objectives | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows\|01 — GANs and normalizing flows]] · [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO\|02 — VAEs and ELBO]] · [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching\|03 — Diffusion and score matching]] | Write the GAN minimax objective, the change-of-variables log-density for an invertible flow, the VAE ELBO, and the DDPM forward noising equation; then compute the ELBO difference from the marginal log-likelihood as $\mathrm{KL}(q\|p(z|x))$. | You write all four objectives from memory, state the reparameterization trick, explain mode collapse and Wasserstein distance, compute one flow log-determinant, write $\tilde x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon$, and explain score matching and classifier-free guidance. |
| Day 12 | Solve one MDP, derive REINFORCE, and connect theory to scaling | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/04_Reinforcement_Learning_And_Deep_Learning_Theory\|04 — Reinforcement learning and deep learning theory]] | Write the Bellman optimality equation, compute the value of a 2-state deterministic policy, derive the policy-gradient update for one trajectory with reward-to-go, and state three open questions from UDL Ch. 20. | You write the MDP tuple and Bellman equation, compute values and a policy-gradient step, distinguish on-policy from off-policy and Q-learning from SARSA, state NTK, double descent, scaling laws, lottery tickets, and grokking, and summarize why large networks train and generalize. |
| Day 13 | Diagnose shattered gradients and exploding residual variance; choose BatchNorm, LayerNorm, or RMSNorm | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/05_Residual_Networks_BatchNorm_And_Modern_Normalization\|05 — Residual networks, BatchNorm, and modern normalization]] | Derive why unnormalized residual variance doubles per block, compute the final variance of a 10-block residual net at initialization, then write the BatchNorm training and evaluation equations and the LayerNorm and RMSNorm formulas for a vector with nonzero mean. | You derive the path-sum derivative with the identity term, the variance recursion $\operatorname{Var}[h_{l+1}]\approx 2\operatorname{Var}[h_l]$, the BatchNorm train/eval distinction, the comparison of LayerNorm, RMSNorm, GroupNorm, QK-Norm, pre-LN vs post-LN, and the U-Net/DenseNet skip topologies with a correct variance script. |
| Day 14 | Derive exact flow likelihood and implement an affine coupling layer | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/05_Normalizing_Flows_And_Invertible_Architectures\|05 — Normalizing flows and invertible architectures]] | Write the multivariate change-of-variables log-density, compute the flow log-likelihood for a 1D affine map, explain why a dense linear Jacobian costs $O(D^3)$, and derive the triangular Jacobian and inverse of an affine coupling layer. | You derive Equation 2 and the composition of log-determinants, compare linear, elementwise, planar, radial, coupling, autoregressive, and residual flows, write the RealNVP coupling forward and inverse, explain Glow's LU $1\times1$ convolution and dequantization, connect flows to flow matching, and pass the coupling script. |
| Day 15 | Update a tabular MDP, derive REINFORCE, and apply the PPO clipped objective | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/06_Deep_Reinforcement_Learning_DQN_Policy_Gradients_And_PPO\|06 — Deep reinforcement learning: DQN, policy gradients, and PPO]] | Compute one SARSA and one Q-learning update from given numbers, derive the score-function gradient with a baseline, and evaluate the PPO clipped surrogate and its gradient for a ratio of 1.35 with $\epsilon=0.2$ for positive and negative advantages. | You write the Bellman expectation and optimality equations, contrast SARSA and Q-learning, explain DQN replay and target networks plus Double DQN bias, derive REINFORCE and variance reduction, explain actor-critic and GAE, compute PPO clip branches, and identify offline distributional shift. |
| Day 16 | Explain why overparameterized networks train and generalize, and analyze an ethics failure | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/07_Why_Deep_Learning_Works_Loss_Landscapes_And_AI_Ethics\|07 — Why deep learning works, loss landscapes, and AI ethics]] | State the two surprises of UDL Ch. 20, sketch double descent and explain the interpolation threshold, summarize the lottery ticket hypothesis and NTK limit, and analyze a biased hiring model with outer vs inner alignment and a mitigation plan. | You explain overparameterization, loss-landscape geometry, mode connectivity, double descent, flatness, grokking, lottery tickets, NTK, depth-vs-width, value alignment, bias sources, transparency, privacy, misuse, and responsible AI as collective action, and reproduce the double-descent script. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for Understanding Deep Learning (Simon J. D. Prince, MIT Press). Use only the chapter notes I paste from Learning/AI/01_Courses/Understanding_Deep_Learning and the verified papers they cite. Ask which day of the study plan I am working on. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly and cite the note section or equation that supports it.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of deep learning derivations and PyTorch code. Use only the Understanding Deep Learning notes I paste and the verified papers they cite. I will paste a derivation, numerical answer, or code snippet — piecewise-linear region count, maximum-likelihood loss, Adam update, backpropagation gradient, initialization variance, attention shape, ELBO, or diffusion loss. Do not rewrite it and do not produce a corrected version. Point to the single most important error, explain why it breaks the math or the run, and ask one guiding question. Cite the supporting note equation. Wait for my revision and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on Understanding Deep Learning. Use only the supplied Learning/AI/01_Courses/Understanding_Deep_Learning chapter notes and verified references. Ask one question at a time, mixing formal definitions, derivations, numerical calculations, and failure-mode scenarios: linear regions, universal approximation limits, least squares from Gaussian likelihood, heteroscedastic NLL, BCE/softmax stability, KL equivalence, local minima and saddles, SGD vs full batch, momentum, Adam bias correction and AdamW, backprop dimensions, vanishing/exploding gradients, He and Xavier initialization, double descent, convolutions, residuals, attention, graph message passing, GANs, flows, VAE ELBO, diffusion, RL, NTK, and scaling laws. Do not reveal the answer until I reply; then score, cite the note section, and resurface misses two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one deep learning idea — for example ReLU networks folding space, maximum likelihood producing cross-entropy, why Adam rescales gradients, how backpropagation reuses gradients, why initialization variance matters, or how a diffusion model reverses noise. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete numerical example. Do not fill gaps yourself; make me explain them. At the end, list the three weakest points in my explanation with the note section covering each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the Understanding Deep Learning chapter note I paste into 12 review cards using only that note and its cited verified papers. Output four blocks: D+1 with 5 cards on core definitions and equations, D+3 with 4 cards on derivations or numerical calculations, D+7 with 2 cards on implementation traps or failure modes, and D+16 with 1 synthesis card that combines two chapters. Put a one-sentence answer and the exact note section on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — Research Scientist reviewing a universal-approximation claim**

- Scenario: I claim my shallow ReLU network can approximate any function and cite the universal approximation theorem; a reviewer challenges the claim for a high-dimensional target and a fixed parameter budget.
- Pressure source: paper review rebuttal deadline.
- Scoring dimensions: `theorem assumptions`, `width vs depth efficiency`, `empirical evidence`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Research Scientist reviewing my claim that a shallow ReLU network with D hidden units can approximate any continuous function. Use only the Understanding Deep Learning notes I paste and the verified papers they cite, and cite the source for every objection. Challenge my assumptions about compact domains, continuity, existence versus learnability, hidden-unit width, and the exponential linear-region advantage of depth. Ask one pointed question at a time, no hints. Score me 0-2 on theorem assumptions, width vs depth efficiency, and empirical evidence. End each round with exactly one fix rule.
```

**Persona 2 — ML Engineer reviewing a training loss bug**

- Scenario: my classifier loss produces NaN after a few steps and my regression model predicts zero variance; I propose clipping gradients and lowering the learning rate.
- Pressure source: production training run failing before launch.
- Scoring dimensions: `loss derivation`, `numerical stability`, `initialization and optimizer diagnosis`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are an ML Engineer reviewing my diagnosis of NaN classification loss and a heteroscedastic regression model whose predicted variance collapses. Use only the Understanding Deep Learning notes I paste and the verified papers they cite, and cite the source for every finding. Challenge my cross-entropy implementation for missing log-sum-exp or log-sigmoid stabilization, my sigmoid variance parameterization, my initialization variance, my learning-rate warmup, and my AdamW weight-decay placement. Ask one question at a time, no hints. Score me 0-2 on loss derivation, numerical stability, and initialization and optimizer diagnosis. End each round with exactly one fix rule.
```

**Persona 3 — Autograd Framework Author auditing a manual backward pass**

- Scenario: I submit a hand-written backward pass for a two-layer trainable-activation MLP; it matches autograd on a small batch but fails shape or gradient checks on non-square layers.
- Pressure source: merge review for a teaching library.
- Scoring dimensions: `matrix calculus and shapes`, `chain-rule reuse`, `gradient-check evidence`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are an Autograd Framework Author auditing my manual backpropagation code for a multi-layer MLP. Use only the Understanding Deep Learning notes I paste and the verified papers they cite, and cite the source for every finding. Pressure me on the forward stored activations, transpose placement in Omega^T and Omega_k^T, outer-product shapes for weight gradients, ReLU mask application before or after the transpose multiply, batch summation, and finite-difference gradient checks. Present one finding per turn, no hints. Score me 0-2 on matrix calculus and shapes, chain-rule reuse, and gradient-check evidence. End each round with exactly one fix rule.
```

**Persona 4 — Optimization Lead challenging an Adam convergence claim**

- Scenario: I claim Adam is always superior to SGD with momentum and needs no learning-rate schedule; the lead shows my validation loss diverges after a fast initial drop.
- Pressure source: model-release optimization sign-off.
- Scoring dimensions: `optimizer mechanics`, `bias correction and weight decay`, `schedule and generalization trade-off`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are an Optimization Lead challenging my claim that Adam with fixed learning rate is always better than SGD with momentum. Use only the Understanding Deep Learning notes I paste and the verified papers they cite, and cite the source for every challenge. Pressure me on the first-step bias-correction derivation, epsilon placement, AdamW decoupled weight decay versus L2 added to the gradient, why adaptive steps may generalize differently from SGD, minibatch noise, momentum horizon, and warmup plus cosine decay. Ask one challenge at a time, no hints. Score me 0-2 on optimizer mechanics, bias correction and weight decay, and schedule and generalization trade-off. End each round with exactly one fix rule.
```

**Persona 5 — Generative Modeling Tech Lead reviewing a latent-variable diagnosis**

- Scenario: my VAE reconstructions are blurry, my posterior collapses to the prior, and my diffusion sampler produces noisy samples; I propose simply increasing model width.
- Pressure source: generative feature review before a demo.
- Scoring dimensions: `objective derivation`, `ELBO and KL diagnosis`, `generative failure-mode evidence`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Generative Modeling Tech Lead reviewing my diagnosis of blurry VAE samples, posterior collapse, and noisy diffusion outputs. Use only the Understanding Deep Learning notes I paste and the verified papers they cite, and cite the source for every objection. Challenge my ELBO derivation, KL term, reparameterization trick, decoder likelihood choice, beta weighting, diffusion forward-noising schedule, reverse-variance parameterization, score matching, and guidance scale. Ask one question at a time, no hints. Score me 0-2 on objective derivation, ELBO and KL diagnosis, and generative failure-mode evidence. End each round with exactly one fix rule.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — Shallow and deep networks | | | | | | | |
| [ ] | Day 2 — Maximum-likelihood losses | | | | | | | |
| [ ] | Day 3 — Gradient descent and SGD | | | | | | | |
| [ ] | Day 4 — Momentum, Adam, AdamW | | | | | | | |
| [ ] | Day 5 — Backpropagation | | | | | | | |
| [ ] | Day 6 — Initialization and gradient flow | | | | | | | |
| [ ] | Day 7 — Generalization and double descent | | | | | | | |
| [ ] | Day 8 — Convolutions and residuals | | | | | | | |
| [ ] | Day 9 — Transformers and attention | | | | | | | |
| [ ] | Day 10 — Graph neural networks | | | | | | | |
| [ ] | Day 11 — Generative models | | | | | | | |
| [ ] | Day 12 — RL and deep learning theory | | | | | | | |
| [ ] | Day 13 — Residuals, BatchNorm, and modern normalization | | | | | | | |
| [ ] | Day 14 — Normalizing flows and invertible architectures | | | | | | | |
| [ ] | Day 15 — Deep RL: DQN, policy gradients, and PPO | | | | | | | |
| [ ] | Day 16 — Deep learning theory and AI ethics | | | | | | | |

**Solo pass rule:** A day is passed only when you reproduce the cold drill, every formula, and the script output with notes and AI closed; a failed pass repeats the drill before the next day.

**Public-safety reminder:** This course is published publicly; never add private data, internal names, or local paths to these notes or to any lab artifact you share.

## Next step

Start with [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks|01 — Supervised learning, shallow and deep networks]].
