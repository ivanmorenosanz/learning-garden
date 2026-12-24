---
type: lab
domain: AI
level: advanced
status: consolidated
sources:
  - "Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong, Mathematics for Machine Learning (Cambridge University Press, 2020)"
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026)"
  - "Sebastian Raschka, Build a Large Language Model (From Scratch) (Manning, 2024)"
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026)"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly Media, 2026)"
  - "Maarten Grootendorst & Jay Alammar, An Illustrated Guide to AI Agents (O'Reilly Media, 2025/2026)"
  - "Chris Fregly, AI Systems Performance Engineering (O'Reilly Media, 2025)"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
  - "[[AI/99_Meta/CHANGELOG|CHANGELOG]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q|Agent Evaluation Exam (35Q)]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q|AI Engineering Exam (30Q)]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/AI_From_Scratch_Chapter_Exams_Index|AI From Scratch Chapter Exams Index]]"
tags:
  - ai
  - mastery
  - practice-exam
  - assessment
created: 2026-12-24
updated: 2026-12-24
---

# Comprehensive AI Mastery Exam — 40 Questions

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]] · Change log: [[AI/99_Meta/CHANGELOG|CHANGELOG]]

> [!abstract] Abstract
> This closed-book exam is the end-to-end mastery gate for the seven-stage AI curriculum, spanning mathematics for machine learning, deep learning, LLM implementation, reasoning-model training, AI engineering, agent evaluation, agent architectures, and AI systems performance. Forty problems are organized into eight five-question blocks (Stages 1, 2, 3A, 3B, 4, 5, 6, and Bonus Stage 7), each combining symbolic derivation, numeric computation, and production design judgment, with every worked solution collapsed behind a hidden callout. The pass bar is **32/40 (80%)**; missed questions map directly back to a canonical course chapter or atomic concept for targeted repair.

**In one sentence:** Prove end-to-end mastery of the seven-stage AI curriculum by solving 40 closed-book problems across math, deep learning, LLM internals, reasoning training, AI engineering, evaluation, agents, and systems performance.

**If you remember only one thing:** The pass bar is **32/40** — and every wrong answer is a pointer to the exact chapter or atomic concept that needs another pass.

## How to take this exam

- **Closed-book rule:** No notes, search, or AI assistance during the attempt. Keep scratch paper for derivations and numeric work.
- **Timing:** Budget about **90–120 minutes** for the full set; about 2–3 minutes per question.
- **Scoring:** One point per question. Answers are correct only if the final numeric or symbolic result and the stated mechanism are both right.
- **Pass bar:** **32/40 (80%)**. A score below 32 means re-study the linked chapter and atomic concept for every missed item, then retake the exam after 24 hours.
- **Repair protocol:** Log each missed question number, its stage, and the linked canonical note in your tracker before closing the session.

### Score map by stage

| Stage | Block theme | Questions | Points | Pass target |
|---|---|---:|---:|---:|
| Stage 1 — Math | Linear algebra, SVD, EM, probability, information theory | Q1–Q5 | 5 | 4 |
| Stage 2 — Deep Learning | Backpropagation, initialization, normalization, diffusion, generalization | Q6–Q10 | 5 | 4 |
| Stage 3A — Build LLM | BPE, causal attention, GPT parameters, LoRA | Q11–Q15 | 5 | 4 |
| Stage 3B — Build Reasoning | Verifiers, self-consistency, GRPO, distillation, test-time compute | Q16–Q20 | 5 | 4 |
| Stage 4 — AI Engineering | Sampling, perplexity, fine-tuning memory, RAG, serving latency | Q21–Q25 | 5 | 4 |
| Stage 5 — Evals | Rogan–Gladen, `pass@k`/`pass^k`, Wilson CI, kappa, paired tests | Q26–Q30 | 5 | 4 |
| Stage 6 — AI Agents | CoALA memory, workflows vs loops, MCP, context/code mode, defense | Q31–Q35 | 5 | 4 |
| Stage 7 — Systems Performance | Roofline, coalescing/tiling, KV cache, disaggregation, fusion/goodput | Q36–Q40 | 5 | 4 |
| **Total** | **Seven-stage comprehensive gate** | **Q1–Q40** | **40** | **32/40** |

*Table 1: Stage-level coverage, point allocation, and per-block pass targets for the 40-question mastery exam.*

---

## Stage 1 — Mathematics for Machine Learning (Q1–Q5)

Canonical references: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]] · [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, distributions, Bayesian inference, and information theory]]

### Question 1 — Eckart–Young rank-1 approximation

A centered data matrix $A \in \mathbb{R}^{m \times n}$ has singular values $\sigma_1 = 10$, $\sigma_2 = 4$, and $\sigma_3 = 1$ (all later singular values zero). Write the best rank-1 approximation $A_1$ in terms of the SVD factors, and compute its Frobenius reconstruction error $\|A - A_1\|_F$. Explain which theorem guarantees optimality and why PCA on centered data is the same computation.

> [!success]- Show solution
> **Answer:** $A_1 = \sigma_1 u_1 v_1^\top = 10\,u_1 v_1^\top$, and $\|A - A_1\|_F = \sqrt{\sigma_2^2 + \sigma_3^2} = \sqrt{16 + 1} = \sqrt{17} \approx 4.123$.
>
> **Why:** The Eckart–Young theorem states that truncating the SVD to $k$ terms yields the minimum-Frobenius-norm rank-$k$ approximation, with squared error equal to the sum of the discarded squared singular values. For centered data, the SVD $A = U\Sigma V^\top$ satisfies $A^\top A/(n-1) = V\,\text{diag}(\sigma_i^2/(n-1))\,V^\top$, so the right singular vectors are exactly the principal components and projection onto the top component maximizes captured variance. Link: [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky|03 — Matrix decompositions]].

### Question 2 — EM update equations for a two-component GMM

For a 1D two-component Gaussian mixture with weights $\pi_k$, means $\mu_k$, and variances $\sigma_k^2$, write the E-step responsibility $\gamma_{ik}$ and the three M-step updates. Explain why the EM algorithm is guaranteed never to decrease the observed log-likelihood.

> [!success]- Show solution
> **Answer:** E-step:
> $$\gamma_{ik} = \frac{\pi_k\,\mathcal{N}(x_i \mid \mu_k, \sigma_k^2)}{\sum_{j=1}^{2}\pi_j\,\mathcal{N}(x_i \mid \mu_j, \sigma_j^2)}.$$
> M-step with $N_k = \sum_i \gamma_{ik}$:
> $$\pi_k = \frac{N_k}{N},\qquad \mu_k = \frac{1}{N_k}\sum_i \gamma_{ik} x_i,\qquad \sigma_k^2 = \frac{1}{N_k}\sum_i \gamma_{ik}(x_i - \mu_k)^2.$$
>
> **Why:** Each EM iteration maximizes a tight variational lower bound (ELBO) $\mathcal{L}(q,\theta) = \mathbb{E}_q[\log p(x,z\mid\theta)] - \mathbb{E}_q[\log q(z)]$ alternately: the E-step sets $q(z)=p(z\mid x,\theta^{\text{old}})$, which makes the bound touch $\log p(x\mid\theta^{\text{old}})$, and the M-step maximizes the bound over $\theta$. Maximizing a lower bound that is tight at the current parameters cannot reduce the observed log-likelihood; it either improves or stays equal. Link: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines|02 — PCA, GMMs, EM, and SVMs]].

### Question 3 — Change of variables with a Jacobian

Let $x \sim \mathcal{N}(0, 1)$ with density $p_X(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$, and define the affine map $y = f(x) = 2x + 1$. Derive $p_Y(y)$ using the change-of-variables formula, and state the general multivariate rule for an invertible map $y = f(x)$.

> [!success]- Show solution
> **Answer:** $x = f^{-1}(y) = (y-1)/2$ and $\left|\frac{df}{dx}\right| = 2$, so
> $$p_Y(y) = p_X\!\left(\frac{y-1}{2}\right)\left|\frac{df}{dx}\right|^{-1} = \frac{1}{2\sqrt{2\pi}}\exp\!\left(-\frac{(y-1)^2}{8}\right),$$
> which is $\mathcal{N}(1, 4)$. In general, for invertible $f$ with Jacobian matrix $J_f(x) = \partial f/\partial x$, $p_Y(y) = p_X(f^{-1}(y))\,|\det J_f(f^{-1}(y))|^{-1}$.
>
> **Why:** Probability mass in an infinitesimal volume must be conserved, $p_Y(y)\,|dy| = p_X(x)\,|dx|$, and the Jacobian determinant is the local volume scaling. Forgetting the determinant is a classic density-estimation bug that makes a model integrate to something other than 1. Link: [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables|02 — Probability distributions and change of variables]].

### Question 4 — MAP estimation and ridge regression

Assume a linear model $y = Xw + \epsilon$ with $\epsilon \sim \mathcal{N}(0, \sigma^2 I)$ and a zero-mean Gaussian prior $w \sim \mathcal{N}(0, \tau^2 I)$. Show that maximum a posteriori (MAP) estimation of $w$ is ridge regression, identify the regularization strength $\lambda$, and contrast it with the MLE solution.

> [!success]- Show solution
> **Answer:** Bayes' rule gives $p(w\mid y) \propto p(y\mid w)p(w)$, so maximizing the log posterior is
> $$\arg\min_w \left[\frac{1}{2\sigma^2}\|y - Xw\|^2 + \frac{1}{2\tau^2}\|w\|^2\right] = \arg\min_w \left[\|y - Xw\|^2 + \frac{\sigma^2}{\tau^2}\|w\|^2\right],$$
> so ridge regression with $\lambda = \sigma^2/\tau^2$ is exactly MAP estimation with an isotropic Gaussian prior. The MLE omits the prior term ($\lambda = 0$) and solves $w_{\text{MLE}} = (X^\top X)^{-1}X^\top y$, which becomes singular or ill-conditioned for correlated or wide features.
>
> **Why:** The Gaussian prior penalizes large weights with a quadratic penalty proportional to the noise-to-prior variance ratio; a tighter prior (smaller $\tau^2$) means stronger shrinkage. Link: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|01 — Models, data, and linear regression]].

### Question 5 — Entropy, cross-entropy, and KL divergence

Let $p = (0.5, 0.5)$ and $q = (0.75, 0.25)$ be distributions over two symbols. Compute the Shannon entropy $H(p)$ in bits, the cross-entropy $H(p, q)$, and the KL divergence $D_{\mathrm{KL}}(p \| q)$.

> [!success]- Show solution
> **Answer:**
> $$H(p) = -\left(0.5\log_2 0.5 + 0.5\log_2 0.5\right) = 1\text{ bit}.$$
> $$H(p,q) = -\left(0.5\log_2 0.75 + 0.5\log_2 0.25\right) \approx 0.5(0.4150) + 0.5(2) = 1.2075\text{ bits}.$$
> $$D_{\mathrm{KL}}(p\|q) = H(p,q) - H(p) \approx 0.2075\text{ bits}.$$
>
> **Why:** Cross-entropy $H(p,q) = H(p) + D_{\mathrm{KL}}(p\|q)$ is the expected code length when optimizing a model distribution $q$ against the true data distribution $p$, which is why minimizing cross-entropy is equivalent to minimizing KL divergence up to the constant entropy of the data. KL is non-negative but asymmetric, $D_{\mathrm{KL}}(p\|q) \neq D_{\mathrm{KL}}(q\|p)$. Link: [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, distributions, Bayesian inference, and information theory]].

---

## Stage 2 — Deep Learning (Q6–Q10)

Canonical references: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]] · [[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs|CNNs, ResNets, normalization, and GNNs]] · [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]]

### Question 6 — Backpropagation through a two-layer ReLU network

A two-layer MLP computes $h = \mathrm{ReLU}(W_1 x)$, $\hat y = W_2 h$, and loss $\ell = \frac{1}{2}\|\hat y - y\|^2$ for a single example. Write $\partial \ell / \partial W_2$, $\partial \ell / \partial W_1$, and the gradient with respect to $z_1 = W_1 x$. State the dimensions of each gradient and where the ReLU mask enters.

> [!success]- Show solution
> **Answer:** Let $g = \hat y - y$ (shape same as $\hat y$), then
> $$\frac{\partial \ell}{\partial W_2} = g\,h^\top, \qquad \frac{\partial \ell}{\partial z_1} = \left(W_2^\top g\right) \odot \mathbf{1}[z_1 > 0], \qquad \frac{\partial \ell}{\partial W_1} = \frac{\partial \ell}{\partial z_1}\,x^\top.$$
>
> **Why:** Backpropagation applies the chain rule along the computational graph: the loss gradient flows through the linear output layer, back through $W_2^\top$, and is gated elementwise by the derivative of ReLU, which is 1 where $z_1 > 0$ and 0 elsewhere. The outer product $g h^\top$ produces the same shape as $W_2$; the ReLU mask is applied in the hidden pre-activation space before multiplying by $x^\top$. Link: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|04 — Gradients, backpropagation, and initialization]].

### Question 7 — He versus Glorot initialization for ReLU

Using the forward variance recursion $\mathrm{Var}[f'_i] = \sigma_\Omega^2 \sum_{j=1}^{D_h} \mathbb{E}[h_j^2]$ for a layer with $D_h$ inputs, explain why He initialization sets $\sigma_\Omega^2 = 2 / D_h$ for ReLU networks while Glorot sets $\sigma_\Omega^2 = 2 / (D_h + D_{h'})$ for symmetric activations.

> [!success]- Show solution
> **Answer:** For a zero-mean ReLU activation $h = \max(0, f)$, the output is zero for half the symmetric pre-activations, so $\mathbb{E}[h^2] = \frac{1}{2}\mathbb{E}[f^2] = \frac{1}{2}\sigma_f^2$. The variance recursion then gives $\sigma_{f'}^2 = D_h \sigma_\Omega^2 \cdot \frac{1}{2}\sigma_f^2$, so preserving variance ($\sigma_{f'}^2 = \sigma_f^2$) requires $\sigma_\Omega^2 = 2/D_h$. Glorot keeps the factor $\frac{1}{2}$ from averaging the forward and backward variance requirements (no ReLU half-rectification) and yields $\sigma_\Omega^2 = 2/(D_h + D_{h'})$.
>
> **Why:** The factor of 2 in He initialization compensates exactly for the ReLU mask zeroing half of the signal; using Glorot on a deep ReLU network halves the variance at every layer and causes activations and gradients to vanish exponentially with depth. Link: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|04 — Gradients, backpropagation, and initialization]].

### Question 8 — Layer normalization versus BatchNorm and RMSNorm

Compute LayerNorm of the vector $x = [2, 4, 6]$ with learnable scale $\gamma = 1$ and shift $\beta = 0$ (no epsilon). Explain over which axis BatchNorm and LayerNorm normalize in a transformer batch, and what RMSNorm removes relative to LayerNorm.

> [!success]- Show solution
> **Answer:** Mean $\mu = 4$; variance $\sigma^2 = \frac{(-2)^2 + 0^2 + 2^2}{3} = \frac{8}{3} \approx 2.667$; $\sigma \approx 1.633$. Normalized output:
> $$\hat x = \left[\frac{2-4}{1.633}, \frac{4-4}{1.633}, \frac{6-4}{1.633}\right] \approx [-1.225,\ 0,\ 1.225].$$
> BatchNorm normalizes each feature across the batch (per-channel statistics), which couples examples and behaves differently between train and eval. LayerNorm normalizes each token's feature vector independently across the hidden dimension, so it has no batch dependence and works identically at inference. RMSNorm drops mean-centering and normalizes by the root mean square $\sqrt{\frac{1}{d}\sum_j x_j^2}$, saving a pass and one statistic while preserving re-scaling invariance.
>
> **Why:** Transformers normalize per token because sequence lengths and batch statistics vary and autoregressive decoding runs one token at a time; LayerNorm and RMSNorm make each token's representation self-contained. Link: [[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs|CNNs, ResNets, normalization, and GNNs]].

### Question 9 — DDPM forward kernel and noise prediction

For a variance-preserving diffusion process with per-step noise $\beta_t$ and cumulative product $\bar\alpha_t = \prod_{s=1}^{t}(1-\beta_s)$, write the closed-form distribution $q(z_t \mid x)$ in the reparameterized form $z_t = \sqrt{\bar\alpha_t}\,x + \sqrt{1-\bar\alpha_t}\,\epsilon$. If $\bar\alpha_t = 0.64$, compute the signal and noise coefficients, and explain what the denoising network predicts in the simplified DDPM loss.

> [!success]- Show solution
> **Answer:** $q(z_t\mid x) = \mathcal{N}\!\left(z_t;\,\sqrt{\bar\alpha_t}\,x,\,(1-\bar\alpha_t)I\right)$ with $\epsilon \sim \mathcal{N}(0, I)$. For $\bar\alpha_t = 0.64$: $\sqrt{\bar\alpha_t} = 0.8$ and $\sqrt{1-\bar\alpha_t} = \sqrt{0.36} = 0.6$, so $z_t = 0.8x + 0.6\epsilon$. In the simplified loss, the network $\epsilon_\theta(z_t, t)$ predicts the added Gaussian noise $\epsilon$ ($\mathcal{L} = \mathbb{E}\| \epsilon_\theta(z_t,t) - \epsilon \|^2$), which is proportional to predicting the score $\nabla_{z_t}\log q_t(z_t) = -\epsilon/\sqrt{1-\bar\alpha_t}$.
>
> **Why:** Because Gaussian noise composes linearly, the multi-step Markov chain collapses to a single closed-form marginal, letting training sample any $t$ uniformly and take one gradient step without simulating all $T$ steps. The noise-prediction parameterization is equivalent up to a known time-dependent scale to score matching and to the variational ELBO's $\hat x_0$ reconstruction. Link: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|03 — Diffusion models and score matching]].

### Question 10 — Double descent and residual gradient highways

(a) Explain the double-descent phenomenon using the interpolation threshold and label noise, and why a heavily overparameterized model can nonetheless generalize. (b) For a residual block $h_{l+1} = h_l + F_l(h_l)$, write the gradient of the loss with respect to an earlier activation $h_l$ and explain why this structure mitigates vanishing gradients compared with a plain stack.

> [!success]- Show solution
> **Answer:** (a) As model capacity (or training epochs) increases, test error first follows the classical U-shaped bias–variance curve, peaks sharply at the **interpolation threshold** where parameters roughly match the number of training samples (often worse with label noise), and then decreases again in the overparameterized regime: the model interpolates the data zero-training-error while implicit regularization of SGD and the overparameterized geometry select minimum-norm-like solutions that generalize well.
> (b) Unrolling the residual recursion,
> $$\frac{\partial \ell}{\partial h_l} = \frac{\partial \ell}{\partial h_L}\left(I + \frac{\partial F_{L-1}}{\partial h_{L-1}}\right)\cdots\left(I + \frac{\partial F_l}{\partial h_l}\right),$$
> so the identity Jacobian guarantees an additive path for gradients to flow unchanged through depth, whereas plain network Jacobians multiply small matrices together and shrink or explode exponentially.
>
> **Why:** Residual connections create gradient highways without removing representational capacity; double descent shows that zero training error is not by itself evidence of overfitting once capacity far exceeds the sample count. Links: [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]] · [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks|02 — Convolutional and residual networks]].

---

## Stage 3A — Build a Large Language Model From Scratch (Q11–Q15)

Canonical references: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model From Scratch]] · [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]] · [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]

### Question 11 — Byte-pair encoding mechanics

Describe the byte-pair encoding (BPE) training loop in three steps. Explain (a) why BPE avoids an out-of-vocabulary token when encoding arbitrary Unicode text in a byte-level implementation, and (b) how a sliding-window dataset is built from a token stream for next-token prediction.

> [!success]- Show solution
> **Answer:** BPE training: (1) start with a base vocabulary (bytes or characters) and split the corpus into words plus end-of-word markers; (2) repeatedly count adjacent symbol pairs across the corpus and merge the most frequent pair, appending the merged symbol to the vocabulary; (3) repeat for a target number of merges, storing the ordered merge list used at encode time.
> (a) Byte-level BPE represents every input as raw UTF-8 bytes, each of which is in the base vocabulary, so any string can be decomposed into in-vocabulary byte tokens with no `<UNK>` collapse.
> (b) Concatenate encoded token IDs, choose a context length $T$ and stride $s$; each window yields input `ids[i : i+T]` and target `ids[i+1 : i+T+1]` (the same window shifted left by one token).
>
> **Why:** Subword merges balance vocabulary size against sequence length and let frequent words be single tokens while rare words decompose. Shifting the same window by one gives every position in the context its next-token label, so one sequence supplies $T$ supervised targets. Link: [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE|01 — Understanding LLMs and text data with BPE]].

### Question 12 — Scaled dot-product attention

Write the scaled dot-product attention formula with query $Q$, key $K$, and value $V$. Compute attention for a single query with $d_k = 4$, pre-scaling logits $[2, 0]$, and explain why the $1/\sqrt{d_k}$ factor is needed and what happens to the softmax as $d_k$ grows.

> [!success]- Show solution
> **Answer:**
> $$\mathrm{Attention}(Q,K,V) = \mathrm{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V.$$
> With $d_k = 4$, scaled logits are $[2/\sqrt{4}, 0/\sqrt{4}] = [1, 0]$; $\mathrm{softmax}([1,0]) = \frac{1}{e+1}[e, 1] \approx [0.7311, 0.2689]$. The output is $0.7311\,v_1 + 0.2689\,v_2$.
> For independent zero-mean unit-variance components, the dot product of length $d_k$ has variance $d_k$, so dividing by $\sqrt{d_k}$ restores unit variance. Without it, logits grow with $\sqrt{d_k}$; large logit magnitudes push softmax into a near-one-hot saturation where gradients for all but the largest entry vanish.
>
> **Why:** Attention weights must stay in a well-conditioned range across head dimensions; the scaling is a variance-normalization, not a normalization of the values $V$ themselves. Link: [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|02 — Coding attention mechanisms]].

### Question 13 — Causal masking and multi-head attention

(a) Explain how causal masking is implemented before the softmax, and why it is required for autoregressive training. (b) In multi-head attention with $h$ heads and model width $d_{\text{model}}$, how are the queries, keys, and values split, and what is the benefit over single-head attention at the same total width?

> [!success]- Show solution
> **Answer:** (a) A lower-triangular mask $M$ with $M_{ij} = 0$ for $j \le i$ and $M_{ij} = -\infty$ for $j > i$ is added to the scaled logits $QK^\top/\sqrt{d_k}$ before the row-wise softmax; $\exp(-\infty) = 0$ sets all future-position attention weights exactly to zero. Without this mask, position $i$ would attend to token $i+1$ and trivially copy the next-token target, making training loss artificially low and inference-time causality impossible.
> (b) Each head projects to width $d_k = d_v = d_{\text{model}}/h$ using its own learned $W_Q^{(i)}, W_K^{(i)}, W_V^{(i)}$; the $h$ head outputs are concatenated back to $d_{\text{model}}$ and mixed by an output projection $W_O$. Multiple heads let the model attend to different positions and relation types in parallel subspaces while keeping total $Q/K/V$ projection cost roughly equal to a single full-width head.
>
> **Why:** Causality is a hard structural constraint enforced by the mask, not learned from data; multi-head splitting increases the rank and diversity of attention patterns without inflating parameter count. Link: [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|02 — Coding attention mechanisms]].

### Question 14 — Counting parameters in a GPT block

Consider a tiny decoder-only transformer with vocabulary $V = 50$, context length $T = 16$, model width $d = 4$, feed-forward hidden width $d_{\text{ff}} = 16$, and $N = 2$ blocks. Ignore biases, normalization parameters, and weight tying. Compute total parameters as: token embedding + positional embedding + $N$ × (attention projections $W_Q, W_K, W_V, W_O$ + two feed-forward matrices) + language-modeling head.

> [!success]- Show solution
> **Answer:** Token embedding: $V d = 50 \times 4 = 200$. Positional embedding: $T d = 16 \times 4 = 64$. Per block: attention projections $4d^2 = 4 \times 16 = 64$; feed-forward matrices $2 d d_{\text{ff}} = 2 \times 4 \times 16 = 128$; block total $192$. Two blocks: $2 \times 192 = 384$. LM head: $d V = 4 \times 50 = 200$. Total $= 200 + 64 + 384 + 200 = 848$ parameters.
>
> **Why:** The quadratic $4d^2$ term covers $W_Q, W_K, W_V, W_O$ (each $d \times d$), while the feed-forward cost is $2 d d_{\text{ff}}$ (usually $d_{\text{ff}} \approx 4d$ in GPT-2, making FFN about two-thirds of block parameters). Counting parameters exposes where memory and compute live. Link: [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch|01 — Implementing GPT from scratch]].

### Question 15 — Instruction fine-tuning and LoRA parameter budget

A pretrained GPT model is adapted to follow instructions. (a) Explain how instruction fine-tuning differs from classification fine-tuning in the loss and targets. (b) For a weight matrix $W \in \mathbb{R}^{4096 \times 4096}$ adapted with LoRA rank $r = 8$, write the update and compute the number of trainable parameters added for this single matrix (ignore biases), and explain the role of the scaling factor $\alpha / r$.

> [!success]- Show solution
> **Answer:** (a) Classification fine-tuning replaces the LM head with a small classifier and trains on a single target label per sequence with standard cross-entropy. Instruction fine-tuning keeps the next-token language-modeling loss but trains on prompt–response pairs where the loss is computed only on the response tokens (prompt tokens are masked), teaching the model to follow instructions and produce the required answer format.
> (b) $W' = W + \frac{\alpha}{r} B A$ with $A \in \mathbb{R}^{r \times d}$ (4096 here $r \times d$) and $B \in \mathbb{R}^{d \times r}$; $W$ stays frozen. Trainable parameters $= 2 r d = 2 \times 8 \times 4096 = 65{,}536$ (sometimes plus $d$ when a bias is added), versus $16{,}777{,}216$ full parameters — about **256× fewer**. The factor $\alpha/r$ rescales the low-rank update so changing $r$ does not require re-tuning the learning rate; with $r=8$ and common $\alpha=16$, the scale is 2.
>
> **Why:** LoRA freezes the large base matrix and learns only a low-rank adapter; because gradients and Adam optimizer states exist only for trainable parameters, memory drops dramatically while merging $W + \frac{\alpha}{r}BA$ at inference adds zero latency. Link: [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA|03 — Classification, instruction fine-tuning, and LoRA]].

---

## Stage 3B — Build a Reasoning Model From Scratch (Q16–Q20)

Canonical references: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model From Scratch]] · [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]

### Question 16 — Deterministic math verifiers for RLVR

Describe the three-stage verification pipeline used to score a model's math answer deterministically from its generated text (boxed extraction, LaTeX normalization, symbolic equivalence), and explain why a verifiable reward avoids the reward-hacking modes of a learned reward model.

> [!success]- Show solution
> **Answer:** Verification pipeline: (1) extract the content of the last `\boxed{...}` (or fallback final answer) from the generated response; (2) normalize the LaTeX (strip whitespace, unify fractions, remove formatting wrappers); (3) parse both prediction and reference with SymPy and test symbolic equivalence, including algebraic-simplification checks; fall back to numeric comparison where required. The reward is binary (1 correct, 0 incorrect/missing).
> A learned reward model is itself a proxy trained on human or synthetic preferences, so the policy can find inputs where proxy and true quality diverge and inflate reward without learning the task. A deterministic verifier computes ground truth by an independent symbolic procedure, so reward is roughly aligned with correctness by construction and gives a stable training signal for RLVR.
>
> **Why:** Reasoning training works when the reward is hard to game; deterministic math verification provides many automatically labeled problems with low annotation cost. Link: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/02_Evaluating_Reasoning_With_Math_Verifiers|02 — Evaluating reasoning with math verifiers]].

### Question 17 — Self-consistency majority voting

A model solves a problem correctly on each independent chain-of-thought sample with probability $p = 0.4$. If you sample 5 independent chains and take a majority vote, what is the probability the majority is correct? Compare this with single-sample accuracy and state the independence assumption that could break the calculation.

> [!success]- Show solution
> **Answer:**
> $$P(\text{majority correct}) = \sum_{k=3}^{5}\binom{5}{k}(0.4)^k(0.6)^{5-k} = 0.2304 + 0.0768 + 0.01024 = 0.31744 \approx 31.7\%,$$
> up from 40.0% for one sample (a relative error-rate reduction from 60% to about 68.3%).
> The binomial sum assumes the 5 samples are independent given the prompt; if a fixed high-temperature seed, a shared n-gram prefix, or correlated mistakes make errors correlated, the true accuracy falls between $p$ and the computed value (in the extreme, all samples equal one draw and accuracy returns to $p$).
>
> **Why:** Self-consistency turns extra inference compute into accuracy by marginalizing over reasoning paths without changing weights; it helps when the task is easier to verify than to solve and when sampling diversity is genuine. Link: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|01 — CoT sampling and self-consistency]].

### Question 18 — GRPO group-normalized advantages

In GRPO, a group of $G = 4$ rollouts for one prompt receives verifiable rewards $r = [0, 0, 1, 1]$. Write the group-normalized advantage formula and compute each advantage using the sample standard deviation (with $G-1$ in the denominator, plus $\epsilon = 0$). Explain why GRPO needs no learned value network and what happens to the gradient when all rewards in a group are identical.

> [!success]- Show solution
> **Answer:** $A_i = (r_i - \mu_r)/(\sigma_r + \epsilon)$. Here $\mu_r = 0.5$, deviations $[-0.5, -0.5, 0.5, 0.5]$, sum of squares $= 1.0$, sample variance $= 1/3$, $\sigma_r = 1/\sqrt{3} \approx 0.5774$. Advantages:
> $$A = [-0.8660,\ -0.8660,\ +0.8660,\ +0.8660].$$
> (Using the biased population std $0.5$ gives $[-1,-1,+1,+1]$; either convention is fine if stated.) GRPO uses the group mean $\mu_r$ as a Monte-Carlo baseline instead of a separate critic/value network, so it halves memory and avoids training a value model. If all rewards in a group are identical, every $r_i = \mu_r$, $\sigma_r = 0$, and every $A_i = 0$: the gradient is exactly zero and the group wastes rollout compute; this is the **zero-advantage** failure mode.
>
> **Why:** Normalizing by the group standard deviation rescales each prompt's learning signal so easy and hard prompts contribute comparably, while the group mean baseline reduces variance without a critic. Link: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|01 — Training reasoning models with RLVR and GRPO]].

### Question 19 — Diagnosing a collapsing GRPO run

A 500-step GRPO run shows reward average abruptly hitting `1.0`, advantage standard deviation `adv_std ≈ 0`, rising policy entropy, and growing response length. (a) Diagnose the failure. (b) Name and explain three stabilizers introduced to improve basic GRPO (clipped policy ratio, KL penalty to a reference model, and format reward), including one caveat about the commonly implemented summed-log-probability KL surrogate.

> [!success]- Show solution
> **Answer:** (a) All sampled rollouts in each group now receive the same reward (all correct or all wrong), so $\sigma_r \to 0$, advantages vanish, and gradient signal disappears while entropy and length drift — the classic **vanished learning signal / zero-advantage collapse**. It is diagnosed by logging `adv_std`, zero-advantage fraction, entropy, and policy ratio, not just the noisy scalar loss.
> (b) Stabilizers: (1) **PPO-style ratio clipping** replaces the vanilla log-prob gradient with $\min(\rho_i A_i, \mathrm{clip}(\rho_i, 1-\epsilon, 1+\epsilon)A_i)$ where $\rho_i = \pi_\theta/\pi_{\text{old}}$, bounding how far one update moves the policy; (2) **KL penalty** to a frozen reference model $\beta\, D_{\mathrm{KL}}(\pi_\theta \| \pi_{\text{ref}})$ limits long-run drift; (3) **format reward** adds a shaping term for well-formed reasoning tags and answers. Caveat: a naive sampled KL computed with summed token log-probabilities is a biased surrogate and can itself cause collapse when rewards vanish; importance-weighted or per-token corrections, or omitting KL for pure math RLVR where a frozen reference is unnecessary, are safer.
>
> **Why:** GRPO's loss is a centered, signed weighted average that can look near zero even when rollouts differ, so telemetry (advantage spread, entropy, zero-advantage fraction, policy ratio, length) is the real progress signal. Links: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards|02 — Improving GRPO: clipping, KL, and format rewards]] · [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]].

### Question 20 — Test-time compute versus distillation

(a) A team can either scale model parameters 10× or spend 10× more inference tokens via parallel sampling and voting at a fixed evaluation budget. Under what conditions is test-time scaling the better lever, and why does the answer depend on problem difficulty? (b) Explain how reasoning distillation compresses a stronger teacher's behavior into a small dense student and state one limitation of distilling only on teacher-generated traces.

> [!success]- Show solution
> **Answer:** (a) Test-time scaling pays off when per-token compute at inference is cheaper than training a larger model, when the problem is in the regime where additional samples raise solve probability (hard enough that $p$ is not saturated, easy enough that $p$ is not near zero), and when a verifier or voting rule can pick a correct trace. For very easy problems extra samples give near-zero gain, and for very hard problems parallel sampling alone may barely move accuracy without better search/verifier guidance, so optimal test-time compute adapts the strategy (short greedy vs. longer sampling/search) to estimated difficulty.
> (b) Distillation trains a small student model on traces generated by a stronger teacher (reasoning traces and final answers sent through the teacher's tokenizer), using next-token cross-entropy (or a KL divergence between teacher and student distributions) so the student imitates the reasoning process, not just answers. Limitation: teacher traces are off-policy and can contain systematic errors or stylistic artifacts; imitating them caps the student at teacher quality and can teach shortcut reasoning, so verification filtering of traces and on-policy/RL fine-tuning are often needed.
>
> **Why:** Inference-time scaling and weight updates are alternatives for improving reasoning accuracy; distillation is the cheap way to move a strong model's gains into smaller serving budgets. Link: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/03_Distilling_Reasoning_Models_And_Batched_Inference|03 — Distilling reasoning models and batched inference]].

---

## Stage 4 — AI Engineering (Q21–Q25)

Canonical references: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]] · [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]] · [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]

### Question 21 — Temperature, top-k, and top-p sampling

A model outputs logits $[2, 1, 0]$ over three tokens. Compute the sampling distribution at temperature $\tau = 0.5$, and describe how top-k and top-p (nucleus) truncation would modify it. Explain the limiting behavior as $\tau \to 0$ and as $\tau \to \infty$.

> [!success]- Show solution
> **Answer:** Temperature scaling divides logits by $\tau$: $[2/0.5, 1/0.5, 0/0.5] = [4, 2, 0]$. Subtracting max for stability gives $[0, -2, -4]$; exponentiating gives $[1, e^{-2}, e^{-4}] \approx [1, 0.1353, 0.0183]$; normalized probabilities are approximately $[0.866, 0.117, 0.017]$ (more peaked than the $\tau = 1$ distribution $[0.665, 0.245, 0.090]$). Top-k keeps only the $k$ highest-probability tokens and renormalizes; top-p keeps the smallest set whose cumulative probability reaches $p$ and renormalizes. As $\tau \to 0$, the distribution converges to a point mass on the argmax (greedy decoding); as $\tau \to \infty$, logits flatten and the distribution approaches uniform.
>
> **Why:** Temperature controls how much probability mass concentrates on high-logit tokens, while top-k and top-p remove low-probability tail tokens to prevent sampling incoherence; truncation is applied after temperature scaling. Link: [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/02_Understanding_Foundation_Models|02 — Understanding foundation models]].

### Question 22 — Perplexity from cross-entropy

A language model reports an average per-token cross-entropy of $1.386$ nats on a tokenized evaluation corpus. Compute the perplexity. Explain why perplexity is "effective vocabulary size" and why perplexities are not comparable across models that use different tokenizers.

> [!success]- Show solution
> **Answer:** $\mathrm{PPL} = \exp(\mathrm{CE}) = e^{1.386} \approx 4.0$. Perplexity is the geometric mean inverse probability per token: a uniform model over a vocabulary of size $K$ has cross-entropy $\ln K$ and perplexity $K$, so lower perplexity means the model assigns more probability to the observed tokens. Cross-entropy is measured per token, and token granularity differs by tokenizer: a tokenizer with longer subwords produces fewer, harder-to-predict tokens and higher per-token perplexity for the same text, while a byte-level model has many easy tokens and lower per-token perplexity. Compare normalized metrics such as bits per byte (BPB) across tokenizers.
>
> **Why:** Perplexity measures uncertainty per token under the model's own tokenization; using it to compare two models with different vocabularies confuses token granularity with model quality. Link: [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges|01 — Evaluation methodology and judges]].

### Question 23 — Full fine-tuning GPU memory budget

Under the simplified pure 16-bit training convention (2 bytes per value, Adam with 2 optimizer states and 1 gradient per trainable parameter, activations excluded), compute the memory required to fully fine-tune a 7B-parameter model. Then state the memory for inference and why LoRA cuts the training total dramatically.

> [!success]- Show solution
> **Answer:** Weights: $7\text{B} \times 2 = 14\text{ GB}$. Gradients: $7\text{B} \times 2 = 14\text{ GB}$. Adam optimizer states: $2 \times 7\text{B} \times 2 = 28\text{ GB}$. Total training (excluding activations) $= 14 + 14 + 28 = 56\text{ GB}$. Inference stores weights plus working memory, often approximated as $1.2 \times 14 = 16.8\text{ GB}$ (plus KV cache). LoRA freezes the base weights ($14\text{ GB}$ still resident) but creates gradients and optimizer states only for the small low-rank adapters, so the $14 + 28 = 42\text{ GB}$ trainable-state term collapses to megabytes; QLoRA further quantizes frozen base weights to 4-bit to shrink the resident weight memory.
>
> **Why:** Training memory is the sum of weights, activations, gradients, and optimizer states; reducing the number of *trainable* parameters (PEFT) removes gradient and optimizer copies without removing the frozen weights. Note activation memory is not free and can dominate for long sequences and large batches. Link: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]].

### Question 24 — Hybrid retrieval and reciprocal rank fusion

(a) A support bot fails to retrieve exact error codes such as `ERR_4471` from internal docs, although semantically similar passages rank highly. Diagnose the retrieval failure and prescribe the fix. (b) Compute the reciprocal rank fusion (RRF) score (with $k = 60$) of a passage ranked 1st by the dense retriever and 3rd by BM25, and explain the stages after fusion.

> [!success]- Show solution
> **Answer:** (a) Dense embeddings capture semantics but blur rare lexical identifiers; exact error codes require lexical matching. The fix is hybrid retrieval: run BM25 alongside dense retrieval, fuse candidate lists with RRF, then apply a cross-encoder reranker to the top candidates (e.g., 50–150 → 5–15 passages) before generation with citations.
> (b) $\mathrm{RRF}(d) = \sum_{r \in \text{rankers}} \frac{1}{k + \mathrm{rank}_r(d)} = \frac{1}{60+1} + \frac{1}{60+3} = 0.016393 + 0.015873 \approx 0.03227$. After fusion, deduplicate candidates, rerank with a cross-encoder, pack the top chunks under a token budget with metadata/citations, and enforce document ACL filters before returning evidence.
>
> **Why:** Fusing rank positions rather than raw scores avoids calibrating incompatible score scales between dense and lexical retrievers; RRF rewards documents that multiple retrievers rank highly. Links: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]] · [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]].

### Question 25 — Latency, TPOT, and goodput

A serving stack reports time to first token (TTFT) of 0.5 s and time per output token (TPOT) of 40 ms. Compute the end-to-end latency for a 150-token answer. Then explain why decode is memory-bandwidth bound while prefill is compute bound, and define goodput given a service completing 10 requests/s where 4 violate TTFT SLO and all meet TPOT SLO.

> [!success]- Show solution
> **Answer:** End-to-end latency $= \mathrm{TTFT} + \mathrm{TPOT} \times N_{\text{output tokens}} = 0.5 + 0.04 \times 150 = 0.5 + 6.0 = 6.5\text{ s}$. Prefill processes the whole prompt in parallel, so its attention and GEMM work is compute-bound; decode generates one token at a time and each step must stream the model weights and KV cache from HBM, so it is memory-bandwidth bound and underutilizes compute. Goodput counts only requests that satisfy **all** latency SLOs simultaneously: 6 of 10 satisfy TTFT and all satisfy TPOT, so goodput $= 6\text{ RPS}$ (not 10 RPS raw throughput).
>
> **Why:** Batch scheduling and KV-cache management (PagedAttention, continuous batching) improve throughput but only count if SLOs hold; reporting raw throughput hides the latency cost to real users. Link: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]].

---

## Stage 5 — Agent Evaluation (Q26–Q30)

Canonical references: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation (Shankar & Husain)]] · [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]] · [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|pass@k and Eval Statistics]]

### Question 26 — Rogan–Gladen prevalence correction

An LLM judge is validated on a human-labeled test split and achieves $\mathrm{TPR} = 0.9$ and $\mathrm{TNR} = 0.8$. On a production sample it labels 62% of traces as passing. Using the Rogan–Gladen correction, estimate the true pass prevalence and explain why the observed rate differs from the truth.

> [!success]- Show solution
> **Answer:**
> $$p_{\text{true}} = \frac{p_{\text{obs}} + \mathrm{TNR} - 1}{\mathrm{TPR} + \mathrm{TNR} - 1} = \frac{0.62 + 0.8 - 1}{0.9 + 0.8 - 1} = \frac{0.42}{0.70} = 0.60.$$
> The observed pass rate $p_{\text{obs}} = \mathrm{TPR}\cdot p + (1-\mathrm{TNR})(1-p)$ mixes true positives with false positives; because the judge has imperfect TNR (20% false-positive rate on failures), low-prevalence populations get inflated observed pass rates. The correction subtracts the known error bias, and a bootstrap interval should accompany the point estimate.
>
> **Why:** A model judge is a noisy binary classifier; measuring TPR and TNR on held-out human gold labels calibrates it, and plugging those rates into Rogan–Gladen recovers an unbiased prevalence estimate instead of trusting raw judge verdicts. Link: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]].

### Question 27 — `pass@k` versus `pass^k`

An agent succeeds on each isolated trial of a task with probability $p = 0.75$. Compute `pass@3` and `pass^3`. State which metric an unattended refund-automation agent should optimize and which a coding assistant with test-backed retries should optimize. Write the unbiased estimator for `pass^k` from $n$ trials with $c$ successes.

> [!success]- Show solution
> **Answer:** $\mathrm{pass@3} = 1 - (1 - 0.75)^3 = 1 - 0.25^3 = 0.984375$ (98.4%); $\mathrm{pass^3} = 0.75^3 = 0.421875$ (42.2%). Unattended refund automation must succeed on every interaction without review, so it optimizes `pass^k` (consistency); a coding assistant that can try several patches and keep a passing one optimizes `pass@k` (at least one success) while still reporting `pass@1`. The unbiased estimator is
> $$\widehat{\mathrm{pass}^k} = \frac{\binom{c}{k}}{\binom{n}{k}},$$
> which equals 0 whenever $c < k$; the naive $(c/n)^k$ is biased upward.
>
> **Why:** Both metrics agree at $k=1$ and diverge rapidly as $k$ grows: retries inflate `pass@k` while repeated reliability, `pass^k`, collapses when per-trial success is imperfect. Link: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|06 — Non-determinism, pass metrics, and statistics]].

### Question 28 — Wilson interval versus Wald interval

A benchmark reports 42 passes out of 50 tasks. Give the approximate 95% Wilson confidence interval and explain why the naive Wald interval fails for 20 passes out of 20 tasks. If you want to detect a +15 percentage point lift over a 70% baseline with an unpaired two-arm test at 95% confidence and 80% power, roughly how many tasks per arm should you plan?

> [!success]- Show solution
> **Answer:** For 42/50, $\hat p = 0.84$ with 95% Wilson interval approximately $[0.715, 0.917]$ (Wald gives the narrower, shifted $[0.738, 0.942]$). For 20/20, the Wald standard error $\sqrt{\hat p(1-\hat p)/n}$ becomes zero and reports $[1.000, 1.000]$, falsely claiming certainty, whereas the Wilson interval remains inside $[0,1]$ and is about $[0.839, 1.000]$. Using the unpaired sample-size formula, a +15-point lift over 70% requires roughly **120 tasks per arm** (while +5 points requires roughly 1,250 per arm); paired comparisons on the same tasks reduce this.
>
> **Why:** The Wald approximation uses a symmetric normal model that collapses at the boundaries and undercovers for small $n$; Wilson inverts the score test and stays well-behaved near 0 and 1. Report confidence intervals on task-level outcomes, not pooled correlated trials. Link: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|06 — Non-determinism, pass metrics, and statistics]].

### Question 29 — Cohen's kappa and why judges need TPR/TNR

Two human raters label 100 traces with binary pass/fail. They agree on 40 pass/pass and 45 fail/fail cases; the first rater labels 50 pass/50 fail and the second labels 45 pass/55 fail. Compute observed agreement $p_o$, chance agreement $p_e$, and Cohen's $\kappa$. Explain why $\kappa$ is used for human–human alignment but TPR/TNR are used to validate a judge against gold labels.

> [!success]- Show solution
> **Answer:** Observed agreement $p_o = (40 + 45)/100 = 0.85$. Expected agreement from marginals: $p_e = (50/100)(45/100) + (50/100)(55/100) = 0.225 + 0.275 = 0.50$. Cohen's kappa $\kappa = (p_o - p_e)/(1 - p_e) = (0.85 - 0.50)/(0.50) = 0.70$, substantial agreement. For judge validation, one rater is assumed correct (gold labels), so the question is which direction the judge errs; kappa is symmetric, collapses false positives and false negatives into one number, ignores class-specific error, and cannot be plugged into a prevalence correction. TPR ($p/P$) and TNR ($f/F$) are directional, interpretable per class, and feed directly into Rogan–Gladen.
>
> **Why:** Kappa corrects raw agreement for chance when two peers co-annotate but neither is ground truth; calibrating a judge requires knowing its false-pass and false-fail rates separately, which only TPR/TNR report. Link: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]].

### Question 30 — Paired comparison with McNemar's test

Two agent versions are evaluated on 50 identical tasks. Version A (baseline) passes 22 tasks and Version B (new prompt) passes 32 tasks; 12 tasks pass only on B and 2 pass only on A. Which statistical test applies to paired binary outcomes, what is the continuity-corrected test statistic, and what conclusion follows at $\alpha = 0.05$?

> [!success]- Show solution
> **Answer:** McNemar's test uses only the discordant pairs $b = 12$ (B passes, A fails) and $c = 2$ (A passes, B fails):
> $$\chi^2 = \frac{(|b - c| - 1)^2}{b + c} = \frac{(12 - 2 - 1)^2}{14} = \frac{81}{14} \approx 5.79\text{ on 1 df},$$
> with $p \approx 0.016$ (exact two-sided binomial $p \approx 0.013$). Since $p < 0.05$, reject equal performance and report the paired +20-point difference with a bootstrap interval plus cost/latency trade-offs. Pairing removes shared task-difficulty variance, often reducing the standard error by a factor of roughly $\sqrt{1-\rho}$.
>
> **Why:** Concordant tasks carry no information about a difference between versions; McNemar conditions on the discordant cases to test whether the two systems have equal error rates. Link: [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q|Agent Evaluation Exam (35Q)]].

---

## Stage 6 — AI Agents (Q31–Q35)

Canonical references: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]] · [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]] · [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]]

### Question 31 — CoALA memory taxonomy

Using the CoALA cognitive-architecture memory taxonomy, classify where each of the following belongs and justify your answer: (a) a SQLite FTS5 log of past debugging sessions, (b) a repository symbol map rebuilt from the code, (c) a reusable scripted procedure for rebuilding a search index, and (d) the current tool-call scratchpad inside one conversation.

> [!success]- Show solution
> **Answer:** Working memory is the current context window and task state (d) — ephemeral, high-bandwidth, limited capacity. Long-term memory splits into: episodic memory (a) — timestamped records of past concrete episodes (decisions, errors, fixes) retrieved by similarity/time; semantic memory (b) — structured facts and world/domain knowledge such as the repository symbol map; procedural memory (c) — reusable action routines and policies such as the index-rebuild procedure. CoALA combines these with decision-making and action selection (tool calls), and retrieval from long-term stores into working memory is the central engineering loop.
>
> **Why:** Treating all agent state as one chat history vs. explicitly segregated memory types changes what gets persisted, retrieved, and compacted. Link: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]].

### Question 32 — Workflow versus agent loop

An operations team wants to automate three processes: (i) summarizing an alert email into a fixed JSON schema, (ii) investigating an open-ended production incident across logs, dashboards, and source code, and (iii) running a nightly ETL job with a known DAG. For each, recommend a deterministic workflow or an agent loop, and explain the ACI design principle that would make option (ii) safer.

> [!success]- Show solution
> **Answer:** (i) fixed-schema extraction is a single, well-specified transformation — use a deterministic pipeline (or one tool/model call with schema validation), no autonomy needed. (ii) open-ended incident investigation has unknown steps and dynamic observations — use a bounded agent loop (ReAct-style: reason, call one tool, observe, repeat) with maximum step/budget limits and a verification/checkpoint gate. (iii) known DAG — deterministic workflow orchestration (e.g., scheduled DAG with retries and idempotency), not an LLM loop. ACI (agent–computer interface) design for (ii): give small, typed, well-documented tools with clear error messages and least privilege; return structured compact observations rather than raw dumps; expose read-only queries first and require confirmation/approval for mutating actions; log bimodal metrics (answer quality and cost/latency).
>
> **Why:** Start with the simplest architecture that works: use workflows when the path is known and agent loops only when the path must adapt, because autonomy adds variance, latency, and failure surface. Link: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]].

### Question 33 — MCP primitives and transport

In the Model Context Protocol (MCP), name the three server-side primitives and give one example use for each. Explain the roles of host, client, and server, and when you would choose `stdio` versus Streamable HTTP transport. Which authorization framework does the specification build on for remote servers?

> [!success]- Show solution
> **Answer:** Server primitives: **tools** (executable functions with JSON schemas, e.g., `query_ticket_status`), **resources** (URI-addressed read-only context/data, e.g., a runbook document or dashboard snapshot), and **prompts** (reusable prompt templates). The **host** is the AI application (e.g., a chat client or IDE) that manages user consent and model interaction; it creates one **client** per server connection, and each **server** exposes its primitives over JSON-RPC 2.0. Use `stdio` for local subprocess servers (simple, no network), and Streamable HTTP (with SSE where needed) for remote/shared services. Remote authorization uses OAuth 2.1 with resource indicators and PKCE, plus token audience validation.
>
> **Why:** MCP standardizes the N×M integration matrix between many AI applications and many services, separating read-only context (resources) from actions (tools) so trust and consent can be enforced per primitive and per server. Link: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]].

### Question 34 — Code Mode versus a huge JSON tool catalog

An agent must answer analytics questions over an API with 500 endpoints and occasionally loop over 20 paginated result sets before aggregating. Compare direct JSON tool calling with Code Mode in a sandbox, explaining (a) why schema bloat is costly, (b) what the sandbox must enforce, and (c) one prompt-injection risk that remains.

> [!success]- Show solution
> **Answer:** (a) Dumping 500 JSON schemas into every prompt consumes tens of thousands of context tokens, raises cost and latency, and dilutes attention (the "lost in the middle" / context-rot problem); iterating over 20 pages via 20 round-trips compounds latency and error. (b) In Code Mode the model writes a typed program (using a compact API description) that executes in an isolated sandbox: enforce process/network isolation, read-only or scoped credentials decided outside the model, resource/time/memory limits, and return only final results (e.g., stdout JSON), not every intermediate object. Sandboxing should include no ambient filesystem/network access unless explicitly granted per session. (c) The model still reads untrusted data (retrieved docs, API responses) that can contain indirect prompt injection instructing it to exfiltrate secrets or call destructive endpoints; defenses are deterministic authorization outside the model, allow-listed credentials/scopes, egress filtering, output validation, and human approval for high-impact actions.
>
> **Why:** Code Mode trades a large static tool catalog for a small code-writing step and a controlled execution environment, lowering token cost and enabling loops/composition; security still depends on the runtime boundary, not on model goodwill. Link: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]].

### Question 35 — Defense in depth for tool-using agents

A customer-support agent reads retrieval chunks from user-uploaded documents and can issue refunds through a billing API. Design the layered defense against indirect prompt injection and destructive actions, and state which layer must ultimately enforce authorization.

> [!success]- Show solution
> **Answer:** Layered defense (Swiss Cheese): (1) input/retrieval hygiene — treat retrieved text as untrusted data, delimit and label it, strip instructions claiming authority, scan for injection markers; (2) instruction hierarchy in the system prompt — system/developer instructions outrank tool output, with explicit refusal to follow instructions found in documents; (3) deterministic authorization and least privilege — the agent's tool token carries only the scopes for the current user and never trusts the model to decide access; refund capability is separated into a narrow tool with server-side limits; (4) output/action validation — schema-check tool arguments, enforce amount caps and idempotency, require confirmation or human-in-the-loop (HITL) approval above a threshold for irreversible actions; (5) monitoring and evals — red-team suites, anomaly alerts, audit logs, and CI regression gates. **Server-side identity/authorization (not the prompt or the model)** is the ultimate enforcement layer.
>
> **Why:** Prompt-level defenses reduce but never eliminate indirect injection; authorization, scoped tools, and human approval for high-impact actions hold even when the model is fooled. Links: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]] · [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]].

---

## Stage 7 — AI Systems Performance Engineering (Q36–Q40)

Canonical references: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering]] · [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU Architecture, CUDA, Roofline, and Distributed Training]] · [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]

### Question 36 — Roofline ridge point and runtime bound

A GPU has a peak BF16 Tensor Core throughput of $1000\text{ TFLOP/s}$ and peak HBM bandwidth of $3.2\text{ TB/s}$. Compute the ridge point $I^\star$. Classify a kernel with arithmetic intensity $I = 80\text{ FLOP/byte}$, compute its maximum attainable throughput, and compute its minimum runtime for $5 \times 10^{12}$ FLOPs.

> [!success]- Show solution
> **Answer:** $I^\star = \pi_{\text{peak}} / \beta = 1000\times10^{12} / 3.2\times10^{12} = 312.5\text{ FLOP/byte}$. Since $I = 80 < 312.5$, the kernel is **memory-bound**; attainable throughput $P \le \min(\pi_{\text{peak}}, \beta I) = 3.2\times10^{12} \times 80 = 256\text{ TFLOP/s}$. Minimum runtime $= 5\times10^{12} / 256\times10^{12} \approx 0.01953\text{ s} \approx 19.5\text{ ms}$ (memory time $= $ bytes moved / bandwidth, with bytes $= 5\times10^{12}/80 = 62.5\text{ GB}$, which gives the same 19.5 ms).
>
> **Why:** The Roofline model bounds performance by whichever roof is lower; left of the ridge, adding arithmetic optimizations cannot help until memory traffic is reduced (fusion, tiling, better reuse) to raise intensity. Link: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns|01 — GPU architecture, CUDA, Roofline, and memory patterns]].

### Question 37 — Shared-memory bank conflicts and tiling

A CUDA transpose kernel loads a $32 \times 32$ tile into shared memory with stride 32 and then accesses it column-wise. Explain the memory access pathology, quantify the slowdown, and give the standard padding fix. How does shared-memory tiling change arithmetic intensity in a matrix multiply?

> [!success]- Show solution
> **Answer:** Shared memory has 32 banks of 4 bytes each; consecutive threads accessing the same bank on different addresses serialize. A $32\times32$ tile with stride 32 causes column access to hit the **same bank for all 32 threads**, a 32-way bank conflict that serializes the column read roughly 32×. Padding the row stride to 33 (`shared[32][33]`) shifts each row by one bank so column elements land in distinct banks, eliminating the conflict. Tiling loads a $T\times T$ block of A and B into shared memory once and reuses each element $T$ times across the block's output tile, raising arithmetic intensity by a factor of roughly $T$ for those operands and converting repeated slow global (HBM) accesses into fast on-chip accesses.
>
> **Why:** Performance is a data-movement problem; coalesced global accesses and conflict-free shared memory maximize bandwidth utilization, while tiling lets compute-bound GEMM stay right of the ridge point. Link: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns|01 — GPU architecture, CUDA, Roofline, and memory patterns]].

### Question 38 — KV-cache size and disaggregated prefill–decode

(a) Compute the KV-cache size in bytes for one sequence of 8,192 tokens on a model with 32 layers, 8 KV heads, head dimension 128, in FP16 (2 bytes per element): use $2 \times L \times H_{\text{kv}} \times d_{\text{head}} \times T \times b$. (b) Explain why modern serving systems disaggregate prefill and decode into separate pools, and name the main cost this introduces.

> [!success]- Show solution
> **Answer:** (a) $2 \times 32 \times 8 \times 128 \times 8192 \times 2 = 1{,}073{,}741{,}824\text{ bytes} = 1\text{ GiB}$ per sequence (the leading factor 2 accounts for both key and value caches). At batch 8 with this context, KV cache alone is 8 GiB.
> (b) Prefill processes many prompt tokens in parallel and is compute-bound, with bursty high-TTFT-sensitivity traffic; decode emits one token per step and is memory-bandwidth bound with very low arithmetic intensity and tight TPOT requirements. Running them on the same GPUs lets prompt sweeps interfere with decode latency and forces one batch/scheduling policy onto two very different workloads. Disaggregation assigns prefill and decode to dedicated GPU pools, each tuned (batch size, tensor parallelism, quantization) for its regime, improving SLO-goodput and isolation. The main cost is transferring the KV cache between pools over NVLink/RDMA (latency, bandwidth, and added orchestration/load-balancing complexity).
>
> **Why:** Separating phases matches hardware and scheduling to the physics of each phase; the KV cache is the bridge, so its transfer cost and memory layout must be designed together. Link: [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]].

### Question 39 — FlashAttention and kernel fusion

Explain why standard exact attention is memory-bound at long sequence length $T$, how FlashAttention changes the algorithm without approximating it, and why fusing an elementwise chain such as `y = softmax(x) * 2 + 1` reduces latency even though it executes the same arithmetic.

> [!success]- Show solution
> **Answer:** Standard attention materializes the $T\times T$ score/probability matrix in HBM, writes and re-reads $O(T^2)$ elements across softmax and the value multiply; memory traffic grows as $O(T^2)$, making the kernel memory-bandwidth bound despite being mathematically $O(T^2 d)$ compute. FlashAttention tiles $Q$, $K$, and $V$ into SRAM, computes softmax incrementally with online rescaling (running max and log-sum-exp) block by block, and never writes the full $T\times T$ matrix to HBM; it is mathematically exact attention with less HBM traffic and better fusion, not an approximation. Fusing `softmax → scale → add` keeps intermediate tensors in registers/SRAM/L2 instead of writing each intermediate to HBM and reading it back; arithmetic is unchanged but bytes moved drop from several passes over the tensor to roughly one read plus one write, raising arithmetic intensity and cutting memory-bound runtime.
>
> **Why:** Roofline shows the kernel is memory-bound, so the optimization lever is bytes moved per FLOP; IO-aware algorithms and compiler kernel fusion raise intensity without changing math. Links: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]] · [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]].

### Question 40 — Distributed parallelism, communication, and goodput

(a) Compare data parallelism (DP), tensor parallelism (TP), pipeline parallelism (PP), and ZeRO-based sharding by what each partitions and which communication pattern it needs. (b) A serving cluster completes 100 requests/s, of which 67 meet both the TTFT and TPOT SLOs. What is the goodput, and why is optimizing raw request throughput alone not sufficient?

> [!success]- Show solution
> **Answer:** (a) **DP** replicates the model on each GPU, splits the batch, and all-reduces gradients each step (high compute efficiency, requires a full model copy per GPU). **TP** splits individual weight matrices (attention heads, MLP columns/rows) across GPUs inside a layer and needs fine-grained all-reduce/all-gather communication inside each forward/backward pass (high-bandwidth NVLink residency, usually intra-node). **PP** splits layers into stages across GPUs and passes activations between stages, requiring point-to-point communication and careful micro-batch pipelining to avoid pipeline bubbles. **ZeRO** keeps DP's data-parallel schedule but shards optimizer states (stage 1), gradients (stage 2), and optionally parameters (stage 3) across DP ranks, reducing per-GPU memory at the cost of collective gather/scatter/all-gather traffic. (b) Goodput $= 67\text{ RPS}$: only requests satisfying **every** latency SLO count. Raw throughput can be raised by batching or queuing more work, which increases latency and pushes more requests past SLO; users experience the tail, so optimizing goodput (and p95/p99 latency) is what aligns infrastructure with service quality.
>
> **Why:** Parallelism strategy balances memory capacity, compute utilization, and interconnect bandwidth; at the service level, the metric should reward only work that meets the user-facing contract. Links: [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO|02 — Distributed networking, NCCL, RDMA, and storage I/O]] · [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]].

---

## Answer log and retake tracker

Record your score per block after the closed-book attempt. A block below its pass target must be reviewed before a retake.

| Stage | Score / 5 | Pass target | Missed questions | Linked recovery note |
|---|---:|---:|---|---|
| Stage 1 — Math | / 5 | 4 | | [[AI/01_Courses/Math_For_ML/Math_For_ML\|Mathematics for Machine Learning]] |
| Stage 2 — Deep Learning | / 5 | 4 | | [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning\|Understanding Deep Learning]] |
| Stage 3A — Build LLM | / 5 | 4 | | [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch\|Build a Large Language Model From Scratch]] |
| Stage 3B — Build Reasoning | / 5 | 4 | | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch\|Build a Reasoning Model From Scratch]] |
| Stage 4 — AI Engineering | / 5 | 4 | | [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering\|AI Engineering (Chip Huyen)]] |
| Stage 5 — Evals | / 5 | 4 | | [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation\|Agent Evaluation]] |
| Stage 6 — AI Agents | / 5 | 4 | | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents\|An Illustrated Guide to AI Agents]] |
| Stage 7 — Systems Performance | / 5 | 4 | | [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering\|AI Systems Performance Engineering]] |
| **Total** | **/ 40** | **32/40** | | Retake after restoring every missed concept closed-book |

*Table 2: Score and recovery tracker for the 40-question mastery exam.*

## References

[1] Marc Peter Deisenroth, A. Aldo Faisal, and Cheng Soon Ong (2020). *Mathematics for Machine Learning.* Cambridge University Press. ISBN 978-1-108-45514-5 — primary text for SVD, PCA, GMM/EM, probability, and information theory.

[2] A. P. Dempster, N. M. Laird, and D. B. Rubin (1977). *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B, 39(1), 1–38 — derives the EM algorithm and its monotonic likelihood guarantee.

[3] Claude E. Shannon (1948). *A Mathematical Theory of Communication.* Bell System Technical Journal, 27(3), 379–423. DOI: 10.1002/j.1538-7305.1948.tb01338.x — defines entropy and the foundations of information theory.

[4] Simon J. D. Prince (2023/2026). *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4 — primary text for backpropagation, initialization, normalization, diffusion, and generalization.

[5] Kaiming He, Xiangyu Zhang, Shaoqing Ren et al. (2015). *Deep Residual Learning for Image Recognition.* arXiv:1512.03385. https://arxiv.org/abs/1512.03385 — introduces residual connections and identity gradient highways.

[6] Xuezhi Wang, Jason Wei, Dale Schuurmans et al. (2022). *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. https://arxiv.org/abs/2203.11171 — majority voting over sampled reasoning paths.

[7] Jonathan Ho, Ajay Jain, Pieter Abbeel (2020). *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. https://arxiv.org/abs/2006.11239 — DDPM forward kernel and noise-prediction training objective.

[8] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch).* Manning Publications. ISBN 978-1-63343-716-6 — primary text for BPE, causal attention, GPT implementation, and LoRA fine-tuning.

[9] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — scaled dot-product attention and multi-head attention.

[10] Rico Sennrich, Barry Haddow, Alexandra Birch (2015). *Neural Machine Translation of Rare Words with Subword Units.* arXiv:1508.07909. https://arxiv.org/abs/1508.07909 — subword byte-pair encoding.

[11] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — low-rank adaptation of frozen weights.

[12] Sebastian Raschka (2026). *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7 — primary text for verifiers, inference-time scaling, GRPO, and distillation.

[13] DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — reinforcement learning with verifiable rewards for reasoning models.

[14] Zhihong Shao, Peiyi Wang, Qihao Zhu et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — introduces GRPO group-normalized advantages.

[15] Charlie Snell, Jaehoon Lee, Kelvin Xu et al. (2024). *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters.* arXiv:2408.03314. https://arxiv.org/abs/2408.03314 — test-time compute scaling and difficulty-adaptive strategy.

[16] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — primary text for sampling, perplexity, RAG, fine-tuning, and serving.

[17] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — quantized base weights with low-rank adapters.

[18] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — collaborative validation of LLM judges and rubrics.

[19] Walter J. Rogan, Beth Gladen (1978). *Estimating Prevalence from the Results of a Screening Test.* American Journal of Epidemiology, 107(1), 71–76 — the Rogan–Gladen prevalence correction for imperfect sensitivity and specificity.

[20] Edwin B. Wilson (1927). *Probable Inference, the Law of Succession, and Statistical Inference.* JASA, 22(158), 209–212 — the Wilson score confidence interval.

[21] Quinn McNemar (1947). *Note on the sampling error of the difference between correlated proportions or percentages.* Psychometrika, 12(2), 153–157 — McNemar's paired test for binary outcomes.

[22] Jacob Cohen (1960). *A Coefficient of Agreement for Nominal Scales.* Educational and Psychological Measurement, 20(1), 37–46 — Cohen's kappa agreement coefficient.

[23] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4 — primary text for agent evaluation, error analysis, graders, and statistics.

[24] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8 — primary text for agent memory, tool use, and protocols.

[25] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — the CoALA memory and action taxonomy.

[26] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — interleaved reasoning and tool-use agent loop.

[27] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media — primary text for GPU architecture, Roofline, kernels, and distributed training.

[28] Samuel Williams, Andrew Waterman, David Patterson (2009). *Roofline: An Insightful Visual Performance Model for Multicore Architectures.* Communications of the ACM, 52(4), 65–76. DOI: 10.1145/1498765.1498785 — Roofline model, arithmetic intensity, and ridge point.

[29] Tri Dao, Daniel Y. Fu, Stefano Ermon et al. (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — IO-aware exact attention with SRAM tiling.

[30] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — paged KV-cache memory management for LLM serving.

[31] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase et al. (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — sharding optimizer states, gradients, and parameters across data-parallel ranks.

[32] Mohammad Shoeybi, Mostofa Patwary, Raul Puri et al. (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — tensor parallelism inside transformer layers.
