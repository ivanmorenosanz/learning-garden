---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "AI Engineering from Scratch, Phase 03 — Deep Learning Core (lessons 01–13)"
  - "Goodfellow, Bengio, and Courville, Deep Learning (2016), Chapters 6–8"
  - "He et al. (2015) — Delving Deep into Rectifiers; Glorot and Bengio (2010) — Understanding the Difficulty of Training Deep Feedforward Neural Networks"
  - "Loshchilov and Hutter (2019) — Decoupled Weight Decay Regularization"
  - "Lin et al. (2017) — Focal Loss for Dense Object Detection"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
tags:
  - ai
  - ai-engineering
  - deep-learning
  - backpropagation
  - autograd
  - neural-networks
  - optimization
created: 2026-12-22
updated: 2026-12-22
---

# Deep Learning and Autograd

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#01 — Foundations and core models|01 — Foundations and core models]]

**In one sentence:** A neural network is a stack of weighted sums plus nonlinearities, and training it is gradient descent over a computation graph whose gradients come from reverse-mode automatic differentiation.

**If you remember only one thing:** Backpropagation is the chain rule applied in reverse over a DAG, caching each operation's local derivative so the whole network costs roughly one forward pass to differentiate, and every custom training loop must zero gradients between steps.

## 1. Intuition and mental model

A perceptron is one neuron making one hard decision: multiply inputs by weights, add a bias, and threshold the result. It is a linear classifier, so its decision boundary is a single line or hyperplane. That solves AND, OR, and NOT, and is mathematically unable to solve XOR because no single straight line separates `(0,0),(1,1)` from `(0,1),(1,0)`.

Stacking neurons into layers fixes this by learning new features. The hidden layer maps raw input into a space where the output neuron can draw a single separating line. A nonlinear activation between layers is what makes the composition more expressive than one big line; without it, stacked linear layers collapse back into a single linear map because matrix composition is still a matrix.

The everyday mental model for training is a factory line with quality inspectors walking backward. The forward pass builds the product (prediction) and records what each station did. The loss measures how far the product is from the target.

The backward pass asks each station how much it contributed to the defect and accumulates the blame per tool (weight). The optimizer then adjusts the tools.

The everyday mental model for training stability is the same factory line with signal amplification: if each station multiplies the signal by roughly 0.5, 50 stations later the signal is invisible; if each multiplies by 2, 50 stations later it explodes. Initialization, normalization, and learning-rate schedules exist to keep that signal in a usable range.

## 2. Internal mechanics (deep dive)

### 2.1 From the perceptron to multi-layer networks

The perceptron update is the classic rule: for each misclassified example, `weights[i] += lr * error * inputs[i]` and `bias += lr * error`. A single perceptron fails XOR; a three-neuron network combining OR, NAND, and AND solves it, showing that the fix is representational, not a tuning knob.

A layered network computes `z = sum(w * x) + bias` per neuron and applies an activation such as sigmoid. A 2-2-1 network with sigmoid units can be hand-tuned to solve XOR; a 2-8-1 network can learn a circular classification boundary. The bias shifts each neuron's activation threshold away from the origin; without it, every decision boundary is forced through zero and cannot fit an AND gate or a shifted region.

The **universal approximation theorem** states that a feedforward network with at least one hidden layer of enough neurons and a suitable nonlinear activation can approximate any continuous function on a compact domain to arbitrary accuracy. It is an existence statement: it says nothing about how many neurons are required, how much data is needed, or whether gradient descent will find the parameters.

Other pitfalls to keep straight while tracing a forward pass:

| Pitfall | What happens | How to spot it |
| --- | --- | --- |
| Missing nonlinearity | Layers collapse into one linear transform | XOR training never falls below chance |
| Wrong input width | Shape mismatch or silent garbage | Forward layer raises `ValueError` when weight width differs from input width |
| Too-small network | Underfits a curved boundary | Train and test accuracy both plateau low |
| Too-large network, no regularization | Memorizes noise | Train accuracy high, test accuracy drops |

**Bad:** one neuron on XOR, because a straight line cannot separate the diagonals.

**Good:** a hidden layer between input and output, so hidden units create the intermediate feature that makes the output linearly separable.

Stacking two linear layers without an activation adds no expressive power: a linear map followed by another linear map is still a single linear map because the composition of matrices is a matrix. The weights can be merged into one effective matrix, so you gain parameters but not new decision boundaries.

### 2.2 Backpropagation and the topological autodiff engine

Backpropagation is not a separate algorithm from the chain rule. If the network is a directed acyclic graph of simple operations, each operation knows its local derivative. Backprop walks from the final loss back to every parameter, multiplying local derivatives along the way and accumulating contributions from every path that uses the same value.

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

Manual backward passes are easy to get subtly wrong. A `gradient_check(model, x, y, criterion, eps=1e-4)` compares analytic gradients against central finite differences. That is the right habit: when a network will not learn, verify one batch and one gradient before blaming the data.

> [!warning] Production trap: a missing `zero_grad()` is a silent bug in custom training loops
> The loss may still decrease for a while because leaked gradients look like extra momentum, then training drifts or diverges. In from-scratch training loops, call `net.zero_grad()` before `total_loss.backward()`; frameworks such as PyTorch also require explicit `optimizer.zero_grad()` (or `set_to_none=True` with appropriate semantics).

The reset requirement is a direct consequence of how the engine accumulates gradients along graph paths.

> [!warning] Technical rigor note: order matters and accumulation is deliberate
> Reverse topological order guarantees every consumer has contributed before a node propagates its gradient to its own children. Leaving gradients accumulated across steps is sometimes used intentionally for gradient accumulation over micro-batches, but then the loop must explicitly divide loss and clear gradients at the correct boundary. Do not confuse deliberate micro-batch accumulation with a forgotten reset.

Understanding that graph structure also explains why the engine needs an explicit ordering step before any closure runs.

> [!question]- Think first: Why does `Value.backward()` need a topological sort instead of visiting nodes in creation order?
> **Solution:** A value can be used by more than one downstream operation, so its cumulative gradient is only final after all paths through it are processed. Reverse topological order guarantees every consumer contributes before the node propagates its gradient to its children.

### 2.3 Activations

Activations decide how each neuron's weighted sum becomes an output:

- **Sigmoid** $\sigma(z) = 1 / (1 + e^{-z})$ squashes to $(0, 1)$ but saturates at both ends, so its derivative $\sigma(z)(1 - \sigma(z))$ becomes tiny; deep networks with sigmoid suffer vanishing gradients.
- **Tanh** centers the range at zero $(-1, 1)$ but still saturates.
- **ReLU** $\max(0, z)$ is cheap and avoids positive-side saturation, but negative inputs produce a zero gradient and can permanently kill a neuron. **Dying ReLU** is detected by tracking the fraction of units outputting zero on a batch; Leaky ReLU (small negative slope) and Parametric ReLU reduce this failure.
- **GELU** $z \cdot \Phi(z)$ (smooth approximation with `tanh`) multiplies the input by the Gaussian CDF, giving smooth, near-zero negative gating and better behavior in transformers.
- **SiLU / Swish** $z \cdot \sigma(z)$ is a smooth self-gated activation used in modern models.
- **SwiGLU** is a gated feedforward block using two projections: `swish(W_gate x) * (W_value x)` then an output projection. It is a block design rather than a pointwise activation.
- **Softmax** turns a vector of scores into a probability distribution by exponentiating after subtracting the maximum for numerical stability.

Activation demos include `sigmoid`, `tanh`, `relu`, `leaky_relu`, `gelu`, `swish`, `softmax`, a `gradient_scan`, a vanishing-gradient experiment across depth, and a dead-neuron detector that reports the fraction of zero outputs.

### 2.4 Loss functions

Losses define what "wrong" means:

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

| Optimizer | State per parameter | Update | Strength | Failure mode |
| --- | --- | --- | --- | --- |
| SGD | none | $\theta \leftarrow \theta - \eta g$ | Simple, generalizes well with tuning | Slow on ill-conditioned surfaces |
| SGD + momentum | velocity | $v \leftarrow \beta v + g$; $\theta \leftarrow \theta - \eta v$ | Smooths noise, speeds progress | Can overshoot and oscillate |
| Adam | first and second moments | bias-corrected $\hat{m}, \hat{v}$ scaled step | Fast, robust default | Can overfit or generalize slightly worse in some settings |
| AdamW | moments plus decoupled decay | Adam step plus direct decay $\theta \leftarrow \theta - \eta(\text{step} + \lambda \theta)$ | Adam plus cleaner regularization | Still needs a sane learning rate |

Adam tracks $m = \beta_1 m + (1 - \beta_1) g$ and $v = \beta_2 v + (1 - \beta_2) g^2$, with defaults $\beta_1 = 0.9$, $\beta_2 = 0.999$, $\epsilon = 10^{-8}$, and bias corrections $\hat{m} = m / (1 - \beta_1^t)$, $\hat{v} = v / (1 - \beta_2^t)$. Adam's bias correction matters most in the early steps: without it both moments are biased toward zero, `v` shrinks more strongly than `m`, and the uncorrected ratio is inflated so early updates are too large.

AdamW decouples weight decay from the adaptive update. In L2-regularized Adam, adding $\lambda \theta$ to the gradient lets the adaptive preconditioner scale the decay, so regularization strength depends on gradient history. In AdamW the decay term is applied directly to the parameter, giving a consistent penalty independent of the moment estimates. Modern transformer training uses AdamW with warmup and cosine decay as the standard default.

### 2.6 Regularization and normalization

A network that memorizes the training set does not generalize. Regularization pushes it toward simpler functions:

- **Dropout** randomly zeroes activations during training with probability $p$ and rescales survivors by $1 / (1 - p)$, which is inverted dropout. At evaluation time dropout is disabled. This is why `model.eval()` matters: leaving dropout on during evaluation makes predictions stochastic.
- **Weight decay** adds an L2 penalty on weights; with AdamW it is decoupled from the adaptive gradient step.
- **Batch normalization** normalizes each feature across the batch using batch mean and variance, then learns scale $\gamma$ and shift $\beta$. During training it tracks running mean and variance; at evaluation time it uses those running statistics so predictions are deterministic and independent of batch composition. BatchNorm behaves poorly with very small batches or sequence data where batch statistics are noisy.
- **Layer normalization** normalizes across features within each sample (all features of a token), so it is independent of batch composition and is the default for transformers and sequence models.
- **RMSNorm** divides by the root mean square without mean centering, keeping only the scale normalization plus a learned gain; it is cheaper than LayerNorm and widely used in modern LLMs.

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

The mini-framework mirrors PyTorch one-to-one: `Module` maps to `nn.Module`, `Sequential` to `nn.Sequential`, `DataLoader` to `torch.utils.data.DataLoader`, `Adam` to `torch.optim.Adam`, and the `zero_grad` then forward then loss then backward then step loop to the standard PyTorch loop. The JAX alternative is functional: parameters are an explicit pytree, `jax.value_and_grad` returns loss and gradient, and `jax.jit` compiles the training step.

**Bad:** call the model in `train()` mode for evaluation, so dropout keeps randomly zeroing units and batch norm keeps using batch statistics.

**Good:** call `model.eval()` before evaluation and `model.train()` before training.

> [!warning] Technical rigor note: normalization layers have different axes and evaluation behavior
> BatchNorm normalizes across the batch dimension per feature and depends on batch statistics at training time; LayerNorm normalizes across the feature dimension per sample and is identical in train and eval modes; RMSNorm drops mean subtraction. Confusing these is a common source of shape errors, train/eval mismatches, and throughput regressions. Also note that BatchNorm's running-statistics update schedule and `momentum` parameter conventions differ between frameworks.

That train/eval difference is the main reason normalization choice interacts with inference behavior.

### 2.7 Weight initialization

Initialization controls whether the signal survives the first forward pass. All-zero weights break symmetry: every neuron in a layer computes the same output and gets the same gradient, so they stay identical forever (one effective parameter). Too-large random weights explode activations; too-small weights vanish. Deep networks amplify these effects: an experiment through 50 layers shows activations exploding or vanishing depending on the activation and initializer.

Standard initializers scale variance by fan-in and fan-out:

- **Xavier / Glorot** (standard deviation $\sqrt{2 / (\text{fan\_in} + \text{fan\_out})}$) preserves variance for symmetric activations such as sigmoid and tanh.
- **He / Kaiming** (standard deviation $\sqrt{2 / \text{fan\_in}}$ for ReLU) compensates for ReLU zeroing half the activations, and is the right default for ReLU and GELU in deep feedforward and convolutional layers.

The practical rule: match the initializer to the activation, keep variance near constant across layers, and let normalization layers absorb residual scale differences.

> [!question]- Think first: Why does `zero_init` produce an "effective parameters: 1" result in a symmetry demo?
> **Solution:** Every neuron starts with the same weights and bias, receives the same output, and therefore the same gradient on every step, so they remain identical forever and behave as one unit. Random initialization breaks symmetry so different neurons can learn different features.

### 2.8 Learning-rate schedules

Learning rates rarely stay constant:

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
- **Goodfellow, Bengio, and Courville, Deep Learning (2016):** supplied the formal framing of backpropagation, activations, regularization, and optimization.
- **Glorot and Bengio (2010), He et al. (2015):** supplied Xavier and He/Kaiming initialization derivations.
- **Loshchilov and Hutter (2019):** supplied the AdamW decoupled weight decay formulation.
- **Lin et al. (2017):** supplied focal loss for class imbalance.
- **Evolution of this note:** consolidated the deep learning core chapter into one canonical atom, cross-linked to [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]] for calculus and stability and to [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]] for transformer-specific uses.

## Active recall

### Question 1

Why does a single perceptron fail on XOR, and what exact architectural change makes XOR solvable?

> [!info]- Solution
> **Answer:** XOR is not linearly separable, so no single line separates the classes. Adding a hidden layer with a nonlinear activation creates intermediate features that the output neuron can separate with one line, for example a 2-2-1 sigmoid network.
>
> **Why:** The fix is representational capacity, not training time; a nonlinear hidden layer changes the geometry of the decision boundary.

### Question 2

In `Value.backward()`, why is the root gradient seeded to `1.0`, and what fails if a custom training loop omits `zero_grad()`?

> [!info]- Solution
> **Answer:** The derivative of the scalar loss with respect to itself is 1.0, so every other gradient propagates as the chain-rule product from that root. Omitting `zero_grad()` lets gradients accumulate across steps because closures use `+=`, causing growing updates and eventual instability or NaNs.
>
> **Why:** Accumulation is deliberate for shared nodes within one backward pass; resetting between steps is the caller's responsibility.

### Question 3

A model has 99% training accuracy and 70% test accuracy. Which components do you check first, and which configuration mistake should you verify?

> [!info]- Solution
> **Answer:** Check dropout, weight decay/L2 settings, and capacity, then verify that `model.eval()` is called before evaluation. If dropout or BatchNorm stays in training mode, test behavior is stochastic and inconsistent.
>
> **Why:** Overfitting and train/eval mode confusion produce similar symptoms, and the mode bug is cheaper to rule out first.

### Question 4

You raise the learning rate from 0.5 to 50.0 and loss becomes NaN within a few epochs. What systematic checks give a principled fix instead of guessing?

> [!info]- Solution
> **Answer:** Run `find_learning_rate` to sweep rates and find where loss decreases reliably versus explodes, then verify stability with `overfit_one_batch` and `gradient_check`. Inspect per-layer gradient norms and add warmup, norm clipping, and stable cross-entropy if needed.
>
> **Why:** Symptom-driven debugging localizes the failure to optimization rather than data or architecture and replaces guesswork with an empirical sweep.
