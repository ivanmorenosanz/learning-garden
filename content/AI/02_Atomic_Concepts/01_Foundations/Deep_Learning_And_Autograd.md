---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "AI Engineering from Scratch, Phase 03 — Deep Learning Core (lessons 01–13)"
  - "Prince, Understanding Deep Learning (2023/2026), Chapters 3–7"
  - "Goodfellow, Bengio, and Courville, Deep Learning (2016), Chapters 6–8"
  - "He et al. (2015) — Delving Deep into Rectifiers; Glorot and Bengio (2010) — Understanding the Difficulty of Training Deep Feedforward Neural Networks"
  - "Loshchilov and Hutter (2019) — Decoupled Weight Decay Regularization"
  - "Lin et al. (2017) — Focal Loss for Dense Object Detection"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning course]]"
tags:
  - ai
  - ai-engineering
  - deep-learning
  - backpropagation
  - autograd
  - neural-networks
  - optimization
created: 2026-12-22
updated: 2026-12-24
---

# Deep Learning and Autograd

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#01 — Foundations and core models|01 — Foundations and core models]]

> [!abstract] Abstract
> A neural network composes affine maps with nonlinear activations, and training it is first-order optimization over a computation graph whose gradients come from reverse-mode automatic differentiation [1][2]. A practical recipe connects the pieces: choose a distribution over outputs, write its negative log-likelihood as the loss, select an output activation matching that distribution, and fit with a suitable optimizer [3]. Piecewise-linear networks tile input space into exponentially many linear regions bounded by the number of activations, which explains their expressive power yet leaves trainability dependent on initialization, normalization, and learning-rate schedules [3][4]. This note derives those mechanics, preserves the from-scratch autodiff engine, and catalogs the numerical failure modes that break real training runs.

**In one sentence:** A neural network is a stack of weighted sums plus nonlinearities, and training it is gradient descent over a computation graph whose gradients come from reverse-mode automatic differentiation.

**If you remember only one thing:** Backpropagation is the chain rule applied in reverse over a DAG, caching each operation's local derivative so the whole network costs roughly one forward pass to differentiate, and every custom training loop must zero gradients between steps.

## 1. Intuition and mental model

A perceptron is one neuron making one hard decision: multiply inputs by weights, add a bias, and threshold the result. It is a linear classifier, so its decision boundary is a single line or hyperplane. That solves AND, OR, and NOT, and is mathematically unable to solve XOR because no single straight line separates `(0,0),(1,1)` from `(0,1),(1,0)`.

Stacking neurons into layers fixes this by learning new features. The hidden layer maps raw input into a space where the output neuron can draw a single separating line. A nonlinear activation between layers is what makes the composition more expressive than one big line; without it, stacked linear layers collapse back into a single linear map because matrix composition is still a matrix.

The everyday mental model for training is a factory line with quality inspectors walking backward. The forward pass builds the product (prediction) and records what each station did. The loss measures how far the product is from the target. The backward pass asks each station how much it contributed to the defect and accumulates the blame per tool (weight). The optimizer then adjusts the tools.

The everyday mental model for training stability is the same factory line with signal amplification: if each station multiplies the signal by roughly 0.5, 50 stations later the signal is invisible; if each multiplies by 2, 50 stations later it explodes. Initialization, normalization, and learning-rate schedules exist to keep that signal in a usable range.

```mermaid
flowchart LR
  X["Input x"] --> A1["Affine W1 x + b1"]
  A1 --> H1["Activation ReLU or GELU"]
  H1 --> A2["Affine W2 h + b2"]
  A2 --> Y["Output activation and loss"]
  Y --> B["Backward pass: reverse-mode chain rule"]
  B --> G["Accumulated parameter gradients"]
  G --> O["Optimizer step: AdamW or SGD"]
  O --> A1
```
*Figure 1: Forward composition, loss evaluation, reverse-mode differentiation, and parameter update in one training step.*

## 2. Internal mechanics (deep dive)

### 2.1 From the perceptron to multi-layer networks

The perceptron update is the classic rule: for each misclassified example, `weights[i] += lr * error * inputs[i]` and `bias += lr * error`. A single perceptron fails XOR; a three-neuron network combining OR, NAND, and AND solves it, showing that the fix is representational, not a tuning knob.

A layered network computes `z = sum(w * x) + bias` per neuron and applies an activation such as sigmoid. A 2-2-1 network with sigmoid units can be hand-tuned to solve XOR; a 2-8-1 network can learn a circular classification boundary. The bias shifts each neuron's activation threshold away from the origin; without it, every decision boundary is forced through zero and cannot fit an AND gate or a shifted region.

The **universal approximation theorem** states that a feedforward network with at least one hidden layer of enough neurons and a suitable nonlinear activation can approximate any continuous function on a compact domain to arbitrary accuracy [5][6]. It is an existence statement: it says nothing about how many neurons are required, how much data is needed, or whether gradient descent will find the parameters.

Other pitfalls to keep straight while tracing a forward pass:

*Table 1: Forward-pass failure modes.*

| Pitfall | What happens | How to spot it |
| --- | --- | --- |
| Missing nonlinearity | Layers collapse into one linear transform | XOR training never falls below chance |
| Wrong input width | Shape mismatch or silent garbage | Forward layer raises `ValueError` when weight width differs from input width |
| Too-small network | Underfits a curved boundary | Train and test accuracy both plateau low |
| Too-large network, no regularization | Memorizes noise | Train accuracy high, test accuracy drops |
| Zero initialization | Symmetric neurons never differentiate | Every unit in a layer has identical weights |

**Bad:** one neuron on XOR, because a straight line cannot separate the diagonals.

**Good:** a hidden layer between input and output, so hidden units create the intermediate feature that makes the output linearly separable.

Stacking two linear layers without an activation adds no expressive power: a linear map followed by another linear map is still a single linear map because the composition of matrices is a matrix. The weights can be merged into one effective matrix, so you gain parameters but not new decision boundaries.

#### 2.1.1 Piecewise-linear regions and depth

For a network with ReLU-like activations, the output as a function of the input is piecewise linear: each unit defines a hyperplane where its pre-activation crosses zero, and the network is affine within each region cut out by the combined hyperplanes [3]. The number of linear regions grows at most polynomially in width but exponentially in depth for certain architectures, which is the geometric reason depth buys expressive power with fewer parameters than width alone. The bound counts regions, not learnable ones: gradient descent may occupy only a small fraction of them for a given dataset, and parameter-space symmetries such as neuron permutations mean many parameter vectors implement the same function [3].

> [!question]- Think first: Why can a deep ReLU network represent many more linear regions than a single wide ReLU layer with the same number of parameters, and why does that not guarantee better generalization?
> **Solution:** Each neuron adds a hyperplane that can split existing regions, so composing layers multiplies regions rather than adding them. The counting bound is an upper limit on representable functions, not a statement that the training algorithm finds a useful region assignment or that the learned function generalizes on limited data.

### 2.2 Backpropagation and the topological autodiff engine

Backpropagation is not a separate algorithm from the chain rule [2]. If the network is a directed acyclic graph of simple operations, each operation knows its local derivative. Backprop walks from the final loss back to every parameter, multiplying local derivatives along the way and accumulating contributions from every path that uses the same value.

A from-scratch engine defines `Value(data, children=(), op='')`. Each `Value` stores `data`, `grad`, `_backward` (the local gradient function), and `_children` (operands). Operators `__add__`, `__mul__`, `__sub__`, and `__neg__` build new nodes and attach a closure that accumulates gradients into the operands.

`sigmoid` attaches `(s * (1 - s)) * out.grad`; `exp`, `log`, `pow`, `tanh`, and `relu` follow the same pattern. `Value.backward()` builds a topological order with a `build_topo` traversal, sets the root gradient to `1.0`, and calls each node's `_backward` in reverse topological order. On top of `Value`, `Neuron`, `Layer`, and `Network` expose `parameters()` and `zero_grad()`.

The central discipline is accumulation. Gradients are added into `.grad` with `+=`, so you must zero them before each backward pass. Forget that and gradients from the previous step leak into the next one.

```mermaid
flowchart RL
  L["Loss (scalar)"] --> P["Prediction"]
  P --> A2["Activation 2 (sigmoid)"]
  A2 --> Z2["Weighted sum 2"]
  Z2 --> H1["Hidden output 1"]
  H1 --> A1["Activation 1 (sigmoid)"]
  A1 --> Z1["Weighted sum 1"]
  Z1 --> X["Inputs"]
  Z2 -. "dL/dW accumulate" .-> W2["Weights and biases 2"]
  Z1 -. "dL/dW accumulate" .-> W1["Weights and biases 1"]
```
*Figure 2: Reverse-mode differentiation through a two-layer network; gradient contributions accumulate into each layer's parameters.*

Manual backward passes are easy to get subtly wrong. A `gradient_check(model, x, y, criterion, eps=1e-4)` compares analytic gradients against central finite differences. That is the right habit: when a network will not learn, verify one batch and one gradient before blaming the data.

> [!warning] Technical rigor note — zero_grad, ordering, and accumulation
> A missing `zero_grad()` is a silent bug in custom training loops: the loss may still decrease for a while because leaked gradients look like extra momentum, then training drifts or diverges. Call `net.zero_grad()` before `total_loss.backward()`; frameworks such as PyTorch also require explicit `optimizer.zero_grad()` (or `set_to_none=True` with appropriate semantics). Reverse topological order guarantees every consumer has contributed before a node propagates its gradient to its own children. Leaving gradients accumulated across steps is sometimes used intentionally for gradient accumulation over micro-batches, but then the loop must explicitly divide loss and clear gradients at the correct boundary. Do not confuse deliberate micro-batch accumulation with a forgotten reset.

The same discipline extends to the graph traversal itself, where visiting order decides whether a node's gradient is complete before it propagates.

> [!question]- Think first: Why does `Value.backward()` need a topological sort instead of visiting nodes in creation order?
> **Solution:** A value can be used by more than one downstream operation, so its cumulative gradient is only final after all paths through it are processed. Reverse topological order guarantees every consumer contributes before the node propagates its gradient to its children.

### 2.3 Activations

Activations decide how each neuron's weighted sum becomes an output:

- **Sigmoid** $\sigma(z) = 1 / (1 + e^{-z})$ squashes to $(0, 1)$ but saturates at both ends, so its derivative $\sigma(z)(1 - \sigma(z))$ becomes tiny; deep networks with sigmoid suffer vanishing gradients.
- **Tanh** centers the range at zero $(-1, 1)$ but still saturates.
- **ReLU** $\max(0, z)$ is cheap and avoids positive-side saturation, but negative inputs produce a zero gradient and can permanently kill a neuron. **Dying ReLU** is detected by tracking the fraction of units outputting zero on a batch; Leaky ReLU (small negative slope) and Parametric ReLU reduce this failure.
- **GELU** $z \cdot \Phi(z)$ (smooth approximation with `tanh`) multiplies the input by the Gaussian CDF, giving smooth, near-zero negative gating and better behavior in transformers [7].
- **SiLU / Swish** $z \cdot \sigma(z)$ is a smooth self-gated activation used in modern models.
- **SwiGLU** is a gated feedforward block using two projections: `swish(W_gate x) * (W_value x)` then an output projection. It is a block design rather than a pointwise activation.
- **Softmax** turns a vector of scores into a probability distribution by exponentiating after subtracting the maximum for numerical stability.

Activation demos include `sigmoid`, `tanh`, `relu`, `leaky_relu`, `gelu`, `swish`, `softmax`, a `gradient_scan`, a vanishing-gradient experiment across depth, and a dead-neuron detector that reports the fraction of zero outputs.

### 2.4 Loss functions and the maximum-likelihood recipe

Losses define what "wrong" means. A single recipe derives them all [3]: assume the output distribution $p(y \mid f(x; \theta))$, then minimize negative log-likelihood $-\sum_i \log p(y_i \mid f(x_i; \theta))$.

| Output distribution | Activation / parameterization | Loss |
| --- | --- | --- |
| Gaussian with fixed variance | Linear output $\hat{y}$ | Mean squared error |
| Bernoulli | Sigmoid $\hat{y} = \sigma(z)$ | Binary cross-entropy |
| Categorical | Softmax over logits | Categorical cross-entropy |
| Diagonal Gaussian with learned variance | Mean and log-variance heads | Gaussian NLL |

- **Mean squared error** $L = \frac{1}{n}\sum_i (\hat{y}_i - y_i)^2$ works for regression; its gradient is $\frac{2}{n}(\hat{y} - y)$.
- **Binary cross-entropy** $L = -[y \log \hat{y} + (1 - y)\log(1 - \hat{y})]$ pairs with a sigmoid output for binary classification; its gradient with respect to the logit simplifies to $\hat{y} - y$.
- **Categorical cross-entropy** $L = -\log \hat{y}_{\text{true}}$ pairs with softmax for multiclass classification.
- **Label-smoothed cross-entropy** mixes the one-hot target with uniform mass $\epsilon / K$ per class so the model does not chase infinite confidence.
- **Focal loss** $L = -\alpha (1 - p_t)^{\gamma} \log(p_t)$ (typically $\gamma = 2$) down-weights easy examples and focuses on hard, misclassified ones, useful for extreme class imbalance.
- **Contrastive loss** pulls positive pairs together and pushes negatives apart, the core idea behind embedding models.

MSE paired with sigmoid outputs on classification gives weak gradients when the model is confidently wrong, because the sigmoid derivative shrinks at saturation; cross-entropy keeps a strong gradient that grows with the confidence of the error.

```python
# Logistic regression / binary classification gradient with BCE + sigmoid
# Combined derivative with respect to logit z is (p - y) / n
```

**Bad:** train a sigmoid output with MSE and a learning rate of 10.0, then conclude the architecture is broken.

**Good:** match the loss to the output distribution (cross-entropy for classification, MSE for regression, contrastive objectives for paired embeddings), start with a conservative learning rate, and compare one change at a time.

> [!warning] Technical rigor note: reported MSE vs half-MSE factors differ by convention
> Some derivations use $L = \frac{1}{2}(\hat{y} - y)^2$ so the gradient is $\hat{y} - y$; averaged implementations use $\frac{1}{n}$ and produce $\frac{2}{n}(\hat{y} - y)$. Either is fine for training if the learning rate is tuned accordingly, but comparing gradient magnitudes across notes or frameworks requires checking which convention is used.

### 2.5 Optimizers

Optimizers turn gradients into parameter updates:

*Table 2: Optimizer comparison.*

| Optimizer | State per parameter | Update | Strength | Failure mode |
| --- | --- | --- | --- | --- |
| SGD | none | $\theta \leftarrow \theta - \eta g$ | Simple, generalizes well with tuning | Slow on ill-conditioned surfaces |
| SGD + momentum | velocity | $v \leftarrow \beta v + g$; $\theta \leftarrow \theta - \eta v$ | Smooths noise, speeds progress | Can overshoot and oscillate |
| Adam | first and second moments | bias-corrected $\hat{m}, \hat{v}$ scaled step | Fast, robust default | Can overfit or generalize slightly worse in some settings |
| AdamW | moments plus decoupled decay | Adam step plus direct decay $\theta \leftarrow \theta - \eta(\text{step} + \lambda \theta)$ | Adam plus cleaner regularization | Still needs a sane learning rate |

| Symbol | Meaning |
| --- | --- |
| $\theta$ | Parameter tensor being updated |
| $\eta$ | Learning rate |
| $g$ | Gradient of the loss at the current step |
| $m, v$ | First and second moment estimates |
| $\lambda$ | Decoupled weight-decay coefficient |

Adam tracks $m = \beta_1 m + (1 - \beta_1) g$ and $v = \beta_2 v + (1 - \beta_2) g^2$, with defaults $\beta_1 = 0.9$, $\beta_2 = 0.999$, $\epsilon = 10^{-8}$, and bias corrections $\hat{m} = m / (1 - \beta_1^t)$, $\hat{v} = v / (1 - \beta_2^t)$ [8]. Adam's bias correction matters most in the early steps: without it both moments are biased toward zero, `v` shrinks more strongly than `m`, and the uncorrected ratio is inflated so early updates are too large.

AdamW decouples weight decay from the adaptive update [9]. In L2-regularized Adam, adding $\lambda \theta$ to the gradient lets the adaptive preconditioner scale the decay, so regularization strength depends on gradient history. In AdamW the decay term is applied directly to the parameter, giving a consistent penalty independent of the moment estimates. Modern transformer training uses AdamW with warmup and cosine decay as the standard default.

### 2.6 Regularization and normalization

A network that memorizes the training set does not generalize. Regularization pushes it toward simpler functions:

- **Dropout** randomly zeroes activations during training with probability $p$ and rescales survivors by $1 / (1 - p)$, which is inverted dropout [10]. At evaluation time dropout is disabled. This is why `model.eval()` matters: leaving dropout on during evaluation makes predictions stochastic.
- **Weight decay** adds an L2 penalty on weights; with AdamW it is decoupled from the adaptive gradient step.
- **Batch normalization** normalizes each feature across the batch using batch mean and variance, then learns scale $\gamma$ and shift $\beta$ [11]. During training it tracks running mean and variance; at evaluation time it uses those running statistics so predictions are deterministic and independent of batch composition. BatchNorm behaves poorly with very small batches or sequence data where batch statistics are noisy.
- **Layer normalization** normalizes across features within each sample (all features of a token), so it is independent of batch composition and is the default for transformers and sequence models [12].
- **RMSNorm** divides by the root mean square without mean centering, keeping only the scale normalization plus a learned gain; it is cheaper than LayerNorm and widely used in modern LLMs [13].

```mermaid
flowchart TB
  DL["DataLoader (shuffle and batch)"] --> SEQ["Sequential container"]
  SEQ --> LIN["Linear modules"]
  SEQ --> ACT["ReLU / Sigmoid / Tanh"]
  SEQ --> REG["Dropout / Norm layers"]
  LOSS["MSELoss / BCE / Cross-entropy"] --> BWD["backward pass (reversed modules)"]
  OPT["SGD / AdamW optimizer"] --> STEP["zero_grad, backward, step"]
  SEQ --> LOSS
  BWD --> OPT
```
*Figure 3: Mini-framework control flow mirroring the PyTorch training loop.*

The mini-framework mirrors PyTorch one-to-one: `Module` maps to `nn.Module`, `Sequential` to `nn.Sequential`, `DataLoader` to `torch.utils.data.DataLoader`, `Adam` to `torch.optim.Adam`, and the `zero_grad` then forward then loss then backward then step loop to the standard PyTorch loop. The JAX alternative is functional: parameters are an explicit pytree, `jax.value_and_grad` returns loss and gradient, and `jax.jit` compiles the training step.

**Bad:** call the model in `train()` mode for evaluation, so dropout keeps randomly zeroing units and batch norm keeps using batch statistics.

**Good:** call `model.eval()` before evaluation and `model.train()` before training.

> [!warning] Technical rigor note: normalization layers have different axes and evaluation behavior
> BatchNorm normalizes across the batch dimension per feature and depends on batch statistics at training time; LayerNorm normalizes across the feature dimension per sample and is identical in train and eval modes; RMSNorm drops mean subtraction. Confusing these is a common source of shape errors, train/eval mismatches, and throughput regressions. Also note that BatchNorm's running-statistics update schedule and `momentum` parameter conventions differ between frameworks.

That train/eval difference is the main reason normalization choice interacts with inference behavior.

### 2.7 Weight initialization

Initialization controls whether the signal survives the first forward pass. All-zero weights break symmetry: every neuron in a layer computes the same output and gets the same gradient, so they stay identical forever (one effective parameter). Too-large random weights explode activations; too-small weights vanish. Deep networks amplify these effects: an experiment through 50 layers shows activations exploding or vanishing depending on the activation and initializer [3].

Standard initializers scale variance by fan-in and fan-out:

- **Xavier / Glorot** (standard deviation $\sqrt{2 / (\text{fan\_in} + \text{fan\_out})}$) preserves variance for symmetric activations such as sigmoid and tanh [4].
- **He / Kaiming** (standard deviation $\sqrt{2 / \text{fan\_in}}$ for ReLU) compensates for ReLU zeroing half the activations, and is the right default for ReLU and GELU in deep feedforward and convolutional layers [14].

The derivation assumes independent zero-mean weights and inputs and asks that the variance of each layer's output match the variance of its input; the factor of 2 in He initialization accounts for the second moment of ReLU, whose output variance is half the input variance under a symmetric distribution. The practical rule: match the initializer to the activation, keep variance near constant across layers, and let normalization layers absorb residual scale differences.

> [!question]- Think first: Why does `zero_init` produce an "effective parameters: 1" result in a symmetry demo?
> **Solution:** Every neuron starts with the same weights and bias, receives the same output, and therefore the same gradient on every step, so they remain identical forever and behave as one unit. Random initialization breaks symmetry so different neurons can learn different features.

### 2.8 Learning-rate schedules

Learning rates rarely stay constant:

*Table 3: Learning-rate schedule comparison.*

| Schedule | Shape | Best for | Risk |
| --- | --- | --- | --- |
| Constant | flat | Debugging and very short runs | Either too high late or too low early |
| Step decay | jumps by gamma at milestones | Legacy CNN recipes | Decay points need retuning |
| Cosine | smooth curve from $\eta_{\max}$ to $\eta_{\min}$ | Modern training runs | Needs a known total step budget |
| Warmup + cosine | linear ramp then cosine decay | Transformer and AdamW training | Warmup too long wastes budget |
| 1cycle | ramp up then down | Fast single-cycle training | Sensitive to maximum learning rate |

Cosine decay over $T$ steps is $\eta_t = \eta_{\min} + \frac{1}{2}(\eta_{\max} - \eta_{\min})(1 + \cos(\pi t / T))$. Warmup is especially useful with Adam and AdamW because moment estimates are noisy at the start; a gradual ramp prevents an early destructive update.

**Bad:** initialize every layer with `random.gauss(0, 1.0)` and run 50 layers; activations explode or vanish.

**Good:** match the initializer to the activation, keep variance near constant, and decay the learning rate over the run with warmup when using adaptive optimizers.

### 2.9 Systematic debugging of NaN, exploding, and vanishing gradients

When loss is flat or NaN, do not guess or change architecture randomly. Run checks in order:

1. **Overfit one batch.** A small batch should be memorized by a correct architecture and training loop. If the model cannot overfit one batch, the bug is in the model, loss, gradient, or optimizer, not dataset size or regularization.
2. **Sweep learning rate.** A short sweep finds a region where loss moves downward reliably versus exploding or stalling. Symptom: changing learning rate from 0.5 to 50.0 produces NaN within epochs; `find_learning_rate` replaces guessing with an empirical range.
3. **Check gradients.** Finite-difference `gradient_check` proves the backward pass matches the forward pass; verify one batch and one parameter before blaming data.
4. **Inspect activation and gradient magnitudes by layer.** Vanishing gradients show exponentially shrinking norms toward the input; exploding gradients show growing norms and overflow; dying ReLU shows a high fraction of zero activations.
5. **Check inputs and labels.** NaNs or extreme values in data, wrong label range (for example labels outside `[0, 1]` for BCE), or mismatched shapes.
6. **Apply the targeted fix.** Lower learning rate, add warmup, clip gradients by norm, switch to stable loss (BCE with logits, log-softmax cross-entropy), add normalization, verify initialization, check for missing `zero_grad()`.

Frameworks wrap these diagnostics: `NetworkDebugger`, `overfit_one_batch`, `find_learning_rate`, and `gradient_check`. Every training run should be reproducible from seed, config, data version, and code commit.

**Bad:**

```text
Loss is NaN, so immediately double the model size and rewrite the data loader.
```

**Good:**

```text
Overfit one batch, sweep learning rate, run a gradient check, inspect
per-layer activation and gradient norms, then fix the specific failure.
```

> [!question]- Think first: Why is `overfit_one_batch` a good first test when loss is not decreasing?
> **Solution:** A single small batch should be memorized easily by a correct architecture and training loop. If the model cannot overfit one batch, the bug is in the model, loss, gradient, or optimizer, not dataset size or regularization.

### 2.10 Build-your-own mini framework

Once every component exists, an interface composes them. `Module` has `forward`, `backward`, `parameters`, `train`, and `eval`. `Linear(fan_in, fan_out)` stores weights and biases plus matching gradient buffers; `forward` caches `self.input`, `backward` accumulates `bias_grads[i] += grad[i]` and `weight_grads[i][j] += grad[i] * self.input[j]`, then returns input gradients `input_grad[j] += grad[i] * self.weights[i][j]`.

Activation modules cache what they need for the backward pass. `Dropout(p)` and `BatchNorm(size)` respect the `training` flag. `Sequential(*modules)` runs forward in order and backward in reverse, forwarding `train()` and `eval()`.

Training utilities mirror PyTorch: `MSELoss` and `BCELoss` expose `__call__` and `backward`; `SGD` and `Adam` expose `step` and `zero_grad`; `DataLoader(data, batch_size=32, shuffle=True)` yields batches. Shape discipline is the other half of framework mastery: if input width does not match `fan_in`, an explicit guard should catch it before a silent wrong result.

## 3. Cross-domain connections

- **Observability of training runs:** [[Self-Hosting/06_Observability_Monitoring_and_Alerting|Observability, Monitoring, and Alerting]] covers metrics, logs, and alert routing; training runs need the same per-step loss, gradient-norm, and throughput telemetry to detect NaNs and regressions early.
- **Alerting on non-finite metrics:** [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] illustrates threshold alerts and metric dimensions; NaN loss, diverging gradient norms, and dead-unit fractions are alert conditions during training and evaluation.
- **Configuration drift and reproducibility:** [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|Terraform State Surgery, Refactoring, Import, and Drift]] shows how configuration drift breaks reproducibility; training reproduces only when seed, data version, hyperparameters, and code commit are versioned together.
- **Numerical pipeline debugging:** [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture, Indexing, and SPL Essentials]] teaches querying and aggregating metrics across events; the same slicing by layer or step isolates where a gradient abnormality begins.

## 4. Common traps and troubleshooting

- **Missing nonlinearity.** Symptom: XOR or nonlinear boundary never learned even with more layers. Cause: stacked linear layers collapse. Fix: add a nonlinear activation between layers.
- **Missing `zero_grad()`.** Symptom: loss decreases briefly then diverges; gradients grow across steps. Fix: zero gradients before backward or accumulate micro-batches deliberately.
- **Gradient overwrite (`=` instead of `+=`).** Symptom: wrong gradients only when a value is reused. Fix: accumulate with `+=` and test with `x * x + x * x`.
- **Wrong loss/activation pairing.** Symptom: learning stalls when confidently wrong. Cause: sigmoid or softmax paired with MSE. Fix: cross-entropy from logits; label smoothing or focal loss when confidence or imbalance is an issue.
- **Dead ReLU units.** Symptom: large fraction of activations exactly zero and no learning. Fix: check dead-neuron fraction, lower learning rate, use Leaky ReLU, GELU, or SiLU, verify initialization.
- **Exploding gradients or NaN.** Symptom: loss becomes `inf` or `nan` within steps. Fix: lower learning rate, add warmup, clip by norm, stabilize softmax/cross-entropy, check inputs for NaNs and label range.
- **Vanishing gradients.** Symptom: early layers barely change across deep sigmoid/tanh stacks. Fix: use ReLU-family activations, He/Xavier initialization, normalization, residual connections, and verify per-layer gradient norms.
- **Train/eval mode confusion.** Symptom: evaluation accuracy fluctuates or drops sharply. Cause: dropout or BatchNorm left in training mode. Fix: call `model.eval()` before evaluation and `model.train()` before training.
- **Symmetry from zero initialization.** Symptom: every neuron in a layer learns the same weights. Fix: random Xavier or He initialization.
- **Learning-rate schedule mismatch.** Symptom: unstable early training with AdamW or stalled late training. Fix: warmup plus cosine decay with a known total step budget.

**Bad:**

```text
Debug a flat loss by rewriting the model, without overfitting one batch,
sweeping the learning rate, or running a gradient check.
```

**Good:**

```text
Run overfit_one_batch, find_learning_rate, and gradient_check in that order,
then inspect per-layer activation and gradient norms before editing code.
```

## 5. Expert judgment (when to use and when not to)

*Table 4: Modern deep-learning defaults and when to deviate.*

| Choice | Default in modern practice | When to deviate |
| --- | --- | --- |
| Activation | GELU or SiLU for transformers; ReLU-family for CNNs and MLPs | Sigmoid/tanh only in shallow networks or gated outputs that need bounded range |
| Output loss | Cross-entropy for classification, MSE for regression, focal loss for extreme imbalance | Contrastive or ranking losses for embeddings and retrieval |
| Optimizer | AdamW with decoupled weight decay, warmup, and cosine decay | Tuned SGD with momentum when generalization matters more than convergence speed or compute is very constrained |
| Normalization | LayerNorm or RMSNorm in sequence models | BatchNorm in CNNs with reasonable batch sizes |
| Initialization | He/Kaiming for ReLU/GELU, Xavier for sigmoid/tanh | Pretrained checkpoints where initialization is irrelevant after loading |
| Gradient control | Norm clipping when gradients spike or in recurrent/transformer training | Value clipping only when per-element bounds are explicitly required |
| Debugging order | One batch, learning-rate sweep, gradient check, per-layer norms | Never start with architecture changes |

Trade-offs are real. Adam and AdamW converge fast and tolerate rough learning rates at the cost of extra memory (two moment buffers per parameter) and occasional slight generalization gaps compared with well-tuned SGD.

LayerNorm and RMSNorm add compute and latency in exchange for stable deep training. Dropout is cheap but interacts poorly with some architectures when applied to the wrong dimension; weight decay is often the cleaner regularizer. Mixed precision and large batch sizes trade numerical care and tuning effort for throughput.

Anti-patterns include treating universal approximation as a guarantee about trainability, using accuracy or loss on one batch as evidence of generalization, leaving evaluation mode wrong, and applying regularization before fixing data or optimization bugs.

## 6. Sources and evolution

- **AI Engineering from Scratch, Phase 03 (Deep Learning Core):** supplied the perceptron and XOR demonstration, layered forward pass, from-scratch `Value` autograd engine and topological backward pass, activation/loss/optimizer implementations, regularization and normalization classes, Xavier/He initialization experiments, learning-rate schedules, mini framework, PyTorch/JAX introductions, and the debugging toolkit (`NetworkDebugger`, `overfit_one_batch`, `find_learning_rate`, `gradient_check`).
- **Prince, Understanding Deep Learning (2023/2026), Chapters 3–7:** supplied the maximum-likelihood loss recipe, piecewise-linear region analysis and depth efficiency, initialization variance derivations, and optimization framing [3].
- **Goodfellow, Bengio, and Courville, Deep Learning (2016):** supplied the formal framing of backpropagation, activations, regularization, and optimization [1].
- **Glorot and Bengio (2010), He et al. (2015):** supplied Xavier and He/Kaiming initialization derivations [4][14].
- **Loshchilov and Hutter (2019):** supplied the AdamW decoupled weight decay formulation [9].
- **Lin et al. (2017):** supplied focal loss for class imbalance (background reading).
- **Evolution of this note:** consolidated the deep learning core chapter into one canonical atom, cross-linked to [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]] for calculus and stability and to [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]] for transformer-specific uses.

## Active recall

### Question 1

Why does a single perceptron fail on XOR, and what exact architectural change makes XOR solvable?

> [!success]- Show solution
> **Answer:** XOR is not linearly separable, so no single line separates the classes. Adding a hidden layer with a nonlinear activation creates intermediate features that the output neuron can separate with one line, for example a 2-2-1 sigmoid network.
>
> **Why:** The fix is representational capacity, not training time; a nonlinear hidden layer changes the geometry of the decision boundary.

### Question 2

In `Value.backward()`, why is the root gradient seeded to `1.0`, and what fails if a custom training loop omits `zero_grad()`?

> [!success]- Show solution
> **Answer:** The derivative of the scalar loss with respect to itself is 1.0, so every other gradient propagates as the chain-rule product from that root. Omitting `zero_grad()` lets gradients accumulate across steps because closures use `+=`, causing growing updates and eventual instability or NaNs.
>
> **Why:** Accumulation is deliberate for shared nodes within one backward pass; resetting between steps is the caller's responsibility.

### Question 3

A model has 99% training accuracy and 70% test accuracy. Which components do you check first, and which configuration mistake should you verify?

> [!success]- Show solution
> **Answer:** Check dropout, weight decay/L2 settings, and capacity, then verify that `model.eval()` is called before evaluation. If dropout or BatchNorm stays in training mode, test behavior is stochastic and inconsistent.
>
> **Why:** Overfitting and train/eval mode confusion produce similar symptoms, and the mode bug is cheaper to rule out first.

### Question 4

You raise the learning rate from 0.5 to 50.0 and loss becomes NaN within a few epochs. What systematic checks give a principled fix instead of guessing?

> [!success]- Show solution
> **Answer:** Run `find_learning_rate` to sweep rates and find where loss decreases reliably versus explodes, then verify stability with `overfit_one_batch` and `gradient_check`. Inspect per-layer gradient norms and add warmup, norm clipping, and stable cross-entropy if needed.
>
> **Why:** Symptom-driven debugging localizes the failure to optimization rather than data or architecture and replaces guesswork with an empirical sweep.

### Question 5

Derive the loss and output activation for a binary classification network from the maximum-likelihood recipe, and explain why MSE is a poor substitute.

> [!success]- Show solution
> **Answer:** Model $y \mid x \sim \text{Bernoulli}(\sigma(z))$; negative log-likelihood is $-[y\log p + (1-y)\log(1-p)]$ = binary cross-entropy with logit gradient $p - y$. MSE does not match the Bernoulli likelihood, and its gradient through the sigmoid includes $\sigma'(z)$, which vanishes when the model is confidently wrong.
>
> **Why:** Choosing the distribution first fixes both the activation and the loss so that the gradient stays proportional to the prediction error.

### Question 6

A 6-layer ReLU MLP with He initialization still has vanishing gradients toward the input after adding batch normalization. Give two plausible causes and checks.

> [!success]- Show solution
> **Answer:** Possible causes include an output-layer loss/activation mismatch that saturates upstream, normalization placement after the activation with no residual path, or a learning rate so large that many ReLUs die. Check per-layer gradient norms and dead-unit fractions, verify loss-from-logits, and confirm BatchNorm is in training mode during training.
>
> **Why:** He initialization preserves variance only for zero-mean symmetric inputs and active ReLUs; saturation, dead units, or misplaced normalization break the variance argument.

## References

1. **Ian Goodfellow, Yoshua Bengio, Aaron Courville (2016).** *Deep Learning.* MIT Press — canonical textbook for backpropagation, activations, regularization, and optimization [1].
2. **David E. Rumelhart, Geoffrey E. Hinton, Ronald J. Williams (1986).** *Learning representations by back-propagating errors.* Nature, 323, 533–536. DOI: 10.1038/323533a0 — popularized backpropagation for multilayer networks [2].
3. **Simon J. D. Prince (2023/2026).** *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4 — maximum-likelihood recipe, piecewise-linear regions, initialization, and training diagnostics [3].
4. **Xavier Glorot, Yoshua Bengio (2010).** *Understanding the difficulty of training deep feedforward neural networks.* AISTATS 2010, PMLR 9, 249–256 — Xavier initialization variance analysis [4].
5. **George Cybenko (1989).** *Approximation by superpositions of a sigmoidal function.* Mathematics of Control, Signals and Systems, 2(4), 303–314 — universal approximation for sigmoidal networks [5].
6. **Kurt Hornik, Maxwell Stinchcombe, Halbert White (1989).** *Multilayer feedforward networks are universal approximators.* Neural Networks, 2(5), 359–366 — general universal approximation result [6].
7. **Dan Hendrycks, Kevin Gimpel (2016).** *Gaussian Error Linear Units (GELUs).* arXiv:1606.08415. https://arxiv.org/abs/1606.08415 — introduces the GELU activation [7].
8. **Diederik P. Kingma, Jimmy Ba (2014).** *Adam: A Method for Stochastic Optimization.* arXiv:1412.6980. https://arxiv.org/abs/1412.6980 — adaptive moment estimation [8].
9. **Ilya Loshchilov, Frank Hutter (2017).** *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — AdamW and decoupled weight decay [9].
10. **Nitish Srivastava, Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever, Ruslan Salakhutdinov (2014).** *Dropout: A Simple Way to Prevent Neural Networks from Overfitting.* JMLR, 15(56), 1929–1958 — inverted dropout regularization [10].
11. **Sergey Ioffe, Christian Szegedy (2015).** *Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift.* arXiv:1502.03167. https://arxiv.org/abs/1502.03167 — batch normalization [11].
12. **Jimmy Lei Ba, Jamie Ryan Kiros, Geoffrey E. Hinton (2016).** *Layer Normalization.* arXiv:1607.06450. https://arxiv.org/abs/1607.06450 — layer normalization [12].
13. **Biao Zhang, Rico Sennrich (2019).** *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — RMSNorm [13].
14. **Kaiming He, Xiangyu Zhang, Shaoqing Ren et al. (2015).** *Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification.* arXiv:1502.01852. https://arxiv.org/abs/1502.01852 — He/Kaiming initialization for ReLU networks [14].
