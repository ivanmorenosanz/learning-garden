---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Prince, S. J. D. (2023/2026). Understanding Deep Learning. MIT Press. ISBN 978-0-262-04864-4, chapters 1–21."
  - "Cybenko, G. (1989). Approximation by superpositions of a sigmoidal function. MCSS 2(4), 303–314."
  - "Hornik, K., Stinchcombe, M., White, H. (1989). Multilayer feedforward networks are universal approximators. Neural Networks 2(5), 359–366."
  - "Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. Nature 323, 533–536."
  - "Kingma, D. P., Ba, J. (2014). Adam: A Method for Stochastic Optimization. arXiv:1412.6980."
  - "Loshchilov, I., Hutter, F. (2017). Decoupled Weight Decay Regularization. arXiv:1711.05101."
  - "Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. AISTATS 2010."
  - "He, K., Zhang, X., Ren, S., Sun, J. (2015). Delving Deep into Rectifiers. arXiv:1502.01852."
  - "Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention Is All You Need. arXiv:1706.03762."
  - "He, K., Zhang, X., Ren, S., Sun, J. (2015). Deep Residual Learning for Image Recognition. arXiv:1512.03385."
  - "Kingma, D. P., Welling, M. (2013). Auto-Encoding Variational Bayes. arXiv:1312.6114."
  - "Goodfellow, I., Pouget-Abadie, J., Mirza, M., et al. (2014). Generative Adversarial Networks. arXiv:1406.2661."
  - "Ho, J., Jain, A., Abbeel, P. (2020). Denoising Diffusion Probabilistic Models. arXiv:2006.11239."
  - "Nakkiran, P., Kaplun, G., Bansal, Y., et al. (2019). Deep Double Descent. arXiv:1912.02292."
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks|01 — Supervised learning, shallow and deep networks]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood|02 — Loss functions and maximum likelihood]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam|03 — Fitting models: SGD, momentum, and Adam]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|04 — Gradients, backpropagation, and initialization]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - deep-learning
  - course
  - understanding-deep-learning
  - machine-learning
created: 2026-12-24
updated: 2026-12-24
---

# Understanding deep learning — course index

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Study plan: [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00 — Study plan]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]]

> [!abstract] Abstract
> This course is a chapter-by-chapter mastery track through Simon J. D. Prince's *Understanding Deep Learning* (MIT Press, 2023/2026), organized into sixteen conceptual chapters across three themes. It builds the subject from first principles: supervised and unsupervised problem formulation, shallow and deep piecewise-linear networks, maximum-likelihood loss functions, gradient-based optimization, and backpropagation with variance-preserving initialization. The later themes cover generalization and modern architectures (double descent, convolutions, residual bridges, normalization, transformers, graph networks), generative modeling (GANs, normalizing flows, VAEs, diffusion), reinforcement learning (DQN, policy gradients, PPO), and the open theory and ethics questions that explain why large networks train, generalize, and can diverge from human values. Every chapter pairs formal derivations and legends with runnable PyTorch code, minimal-ink comparison tables, hidden-solution exams, and verified primary references.

**In one sentence:** This index maps a sixteen-chapter path that turns the equations of deep learning — piecewise-linear networks, likelihood losses, stochastic optimizers, backpropagation, normalizing flows, policy gradients, and modern architectural and theory results — into working knowledge you can derive and code.

**If you remember only one thing:** A deep network is a differentiable composition of simple functions; training is maximum-likelihood loss minimization by gradient descent; every architectural advance is a disciplined way to shape that composition and its gradients.

## Start here

1. **[[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00 — Study plan]]** — the sixteen-day mastery ladder, setup checklist, six Topic AI tutor prompts, five role-play personas, and the D+1/D+3/D+7/D+16 review tracker.
2. **[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks|01 — Supervised learning, shallow and deep networks]]** (UDL Ch. 1–4) — begin here after the setup checklist.
3. Keep [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]] open as the canonical single-source-of-truth reference for tensor autograd mechanics.

## The 60-second mental model

Deep learning solves one engineering problem: choose the parameters $\phi$ of a differentiable function family $f[x, \phi]$ so that a scalar loss $L[\phi]$ is small on training data and remains small on unseen data. The first theme builds that machine end to end. Shallow networks partition the input space into convex polytopes with piecewise-linear output; depth composes these functions and folds space to create exponentially many regions per parameter. The loss is not arbitrary: maximum likelihood on an output distribution yields least squares for Gaussian regression, binary cross-entropy for Bernoulli labels, and categorical cross-entropy for softmax outputs. Training minimizes the loss with stochastic gradient estimates, momentum, and adaptive scaling such as Adam; backpropagation computes every gradient in one backward sweep of a computational graph, and variance-preserving initialization keeps forward activations and backward gradients at $O(1)$ across depth.

```mermaid
flowchart LR
    D["Data pairs (x, y)"] --> M["Model family f[x, phi]"]
    M --> L["Likelihood loss L[phi]"]
    L --> B["Backpropagation: gradients"]
    B --> O["Optimizer: SGD / Momentum / Adam"]
    O -->|"parameter update"| M
    M --> P["Prediction or distribution"]
    P --> E["Evaluation: loss, generalization, architecture"]
```

*Figure 1: The end-to-end training loop of Theme 1, from data and model family through maximum-likelihood loss, backpropagated gradients, and optimizer updates, to prediction and evaluation. Themes 2 and 3 extend each box: architecture shapes $f$, regularization shapes generalization, and generative objectives reshape $L$.*

## Theme 1 — Core architectures and training

This theme follows UDL Chapters 1–7 and establishes the shared vocabulary for the rest of the course.

| # | Chapter | UDL chapters | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/01_Supervised_Learning_Shallow_And_Deep_Networks\|01 — Supervised learning, shallow and deep networks]] | 1–4 | Piecewise-linear shallow networks, universal approximation, deep composition and folding, linear-region counts | Cybenko 1989; Hornik et al. 1989 |
| 02 | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood\|02 — Loss functions and maximum likelihood]] | 5 | Distribution over outputs, negative log-likelihood, Gaussian least squares, heteroscedastic regression, Bernoulli BCE, categorical softmax, KL divergence, mixture density networks | Prince Ch. 5; Goodfellow et al. 2016 |
| 03 | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam\|03 — Fitting models: SGD, momentum, and Adam]] | 6 | Gradient descent, local minima and saddle points, SGD minibatch noise, classical and Nesterov momentum, Adam and AdamW, warmup and cosine schedules | Kingma & Ba 2014; Loshchilov & Hutter 2017; Boyd & Vandenberghe 2004 |
| 04 | [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization\|04 — Gradients, backpropagation, and initialization]] | 7 | Computational graphs, forward and backward sweeps, matrix derivatives, reverse-mode autodiff, vanishing/exploding gradients, He and Xavier initialization | Rumelhart et al. 1986; Glorot & Bengio 2010; He et al. 2015b |

## Theme 2 — Generalization and modern architectures

This theme follows UDL Chapters 8–13 and connects training mechanics to generalization and the architectural families used across supervised, unsupervised, and reinforcement learning.

| # | Chapter | UDL chapters | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization\|01 — Performance, double descent, and regularization]] | 8–9 | Train/validation/test error, bias-variance decomposition, underfitting and overfitting, double descent, explicit and implicit regularization | Nakkiran et al. 2019; Belkin et al. 2018; Srivastava et al. 2014 |
| 02 | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks\|02 — Convolutional and residual networks]] | 10–11 | Weight sharing, local receptive fields, pooling, residual bridges, identity shortcuts, Batch Normalization and Layer Normalization | LeCun et al. 1998; Krizhevsky et al. 2012; He et al. 2015a; Ioffe & Szegedy 2015 |
| 03 | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention\|03 — Transformers and self-attention]] | 12–13 | Scaled dot-product attention, multi-head projections, causal masking, positional encodings, transformer blocks, layerscale and normalization | Vaswani et al. 2017; Devlin et al. 2018; Su et al. 2021 |
| 04 | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/04_Graph_Neural_Networks\|04 — Graph neural networks]] | 13 | Adjacency-matrix message passing, permutation equivariance, graph convolutions, attention over graphs, invariants and equivariance | Kipf & Welling 2016; Veličković et al. 2017 |
| 05 | [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/05_Residual_Networks_BatchNorm_And_Modern_Normalization\|05 — Residual networks, BatchNorm, and modern normalization]] | 11 | Shattered gradients, residual skip highways, variance doubling in unnormalized residuals, BatchNorm train/eval statistics, LayerNorm, RMSNorm, QK-Norm, pre-LN vs post-LN, DenseNet/U-Net topologies | He et al. 2015a; He et al. 2015b; Ioffe & Szegedy 2015; Ba et al. 2016; Zhang & Sennrich 2019 |

## Theme 3 — Generative models, reinforcement learning, and theory

This theme follows UDL Chapters 14–21 and covers the unsupervised and decision-making paradigms together with the theory frontier.

| # | Chapter | UDL chapters | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows\|01 — Generative models: GANs and normalizing flows]] | 14–16 | Implicit vs explicit density, adversarial minimax training, mode collapse, invertible couplings, change-of-variables Jacobian determinants | Goodfellow et al. 2014; Arjovsky et al. 2017; Dinh et al. 2016; Kingma & Dhariwal 2018 |
| 02 | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO\|02 — Variational autoencoders and ELBO]] | 17–18 | Latent-variable marginal likelihood, variational bound, KL term, reparameterization trick, amortized inference | Kingma & Welling 2013; Ho et al. 2020 |
| 03 | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching\|03 — Diffusion models and score matching]] | 18 | Forward noising process, reverse denoising, variational bound, denoising score matching, SDE and flow-matching formulations | Ho et al. 2020; Song et al. 2019; Song et al. 2020; Lipman et al. 2022 |
| 04 | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/04_Reinforcement_Learning_And_Deep_Learning_Theory\|04 — Reinforcement learning and deep learning theory]] | 19–21 | Markov decision processes, temporal credit assignment, policy gradients and Q-learning, NTK, double descent, scaling laws, lottery tickets, grokking | Sutton & Barto 2018; Mnih et al. 2013; Jacot et al. 2018; Kaplan et al. 2020; Frankle & Carbin 2018 |
| 05 | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/05_Normalizing_Flows_And_Invertible_Architectures\|05 — Normalizing flows and invertible architectures]] | 16 | Exact change-of-variables log-likelihood, Jacobian cost, linear/elementwise/planar/radial flows, affine coupling layers and RealNVP, Glow LU $1\times1$ convolutions, multi-scale factoring, continuous normalizing flows and flow matching | Dinh et al. 2016; Kingma & Dhariwal 2018; Lipman et al. 2022; Song et al. 2020 |
| 06 | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/06_Deep_Reinforcement_Learning_DQN_Policy_Gradients_And_PPO\|06 — Deep reinforcement learning: DQN, policy gradients, and PPO]] | 19 | MDPs and Bellman equations, SARSA vs Q-learning, fitted Q-learning, DQN replay and target networks, Double DQN, REINFORCE and baselines, actor-critic and GAE, PPO clipped surrogate, offline RL and decision transformers | Mnih et al. 2013; Schulman et al. 2017; Ouyang et al. 2022; Rafailov et al. 2023 |
| 07 | [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/07_Why_Deep_Learning_Works_Loss_Landscapes_And_AI_Ethics\|07 — Why deep learning works, loss landscapes, and AI ethics]] | 20–21 | Trainability and generalization puzzles, overparameterization, loss-landscape geometry and mode connectivity, double descent, lottery tickets, NTK, flatness and grokking, value alignment, bias and fairness, transparency, privacy, misuse, responsible AI collective action | Belkin et al. 2018; Nakkiran et al. 2019; Frankle & Carbin 2018; Jacot et al. 2018; Hinton et al. 2015 |

## Canonical atomic concepts

Each chapter develops its own derivations and code, but the long-lived definitions live in the vault's atomic concept notes. Read the relevant atomic concept before deep-diving a chapter that leans on it.

| Atomic concept | Canonical note | Used by |
| --- | --- | --- |
| Deep learning, autograd, and training loops | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep learning and autograd]] | Theme 1 Ch. 01–04 |
| Linear algebra, calculus, and probability prerequisites | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] | Theme 1 Ch. 01–04 |
| Classical ML baselines and evaluation | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and evaluation]] | Theme 2 Ch. 01 |
| Transformers and attention mechanics | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers and KV cache]] | Theme 2 Ch. 03 |
| Generative models and diffusion | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative models and diffusion]] | Theme 3 Ch. 01–03 |
| Reinforcement learning and post-training | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and post-training]] | Theme 3 Ch. 04 |

## How this course connects to the rest of Learning/AI

- **Neural-network and autograd core:** [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|AI From Scratch — Deep learning core and autograd]] covers the practical build-from-scratch counterpart to Theme 1.
- **Transformers and scaling:** [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|Theme 2 Ch. 03]] links to [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers and KV cache]] and [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|Transformers, attention, and scaling]] for serving and attention implementation.
- **Generative modeling:** Theme 3 pairs with [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow|Generative models: VAE, GAN, diffusion, and flow]] and the atomic note [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]].
- **Reinforcement learning and post-training:** Theme 3 Ch. 04 links to [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]] and [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations|Reinforcement learning and post-training foundations]] for RLHF, PPO, and DPO.
- **Evaluation and engineering practice:** The generalization and evaluation material connects to [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-judge and human calibration]] and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and outcome graders]] when model quality must be measured on real systems.

**Next step:** Open [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00 — Study plan]] and complete its setup checklist before starting Chapter 01.
