---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/03-deep-learning-core/01-the-perceptron/code/perceptron.py"
  - "phases/03-deep-learning-core/02-multi-layer-networks/code/main.py"
  - "phases/03-deep-learning-core/03-backpropagation/code/main.py"
  - "phases/03-deep-learning-core/04-activation-functions/code/main.py"
  - "phases/03-deep-learning-core/05-loss-functions/code/main.py"
  - "phases/03-deep-learning-core/06-optimizers/code/main.py"
  - "phases/03-deep-learning-core/07-regularization/code/main.py"
  - "phases/03-deep-learning-core/08-weight-initialization/code/main.py"
  - "phases/03-deep-learning-core/09-learning-rate-schedules/code/main.py"
  - "phases/03-deep-learning-core/10-mini-framework/code/main.py"
  - "phases/03-deep-learning-core/11-intro-to-pytorch/code/pytorch_intro.py"
  - "phases/03-deep-learning-core/12-intro-to-jax/code/jax_intro.py"
  - "phases/03-deep-learning-core/13-debugging-neural-networks/code/debug_neural_nets.py"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - deep-learning
  - backpropagation
  - autograd
  - neural-networks
created: 2026-12-22
updated: 2026-12-22
---


# 01 — Deep learning core and autograd

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 2 — Deep learning, vision, NLP, and speech|Theme 2 — Deep learning, vision, NLP, and speech]] · Prev: [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|03 — Classical ML and evaluation]] · Next: [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations|02 — Computer vision and audio foundations]]

**In one sentence:** A neural network is a stack of weighted sums plus nonlinearities, and training it is gradient descent over a computation graph whose gradients you can compute by hand or with an autograd engine.

**If you remember only one thing:** Backpropagation is the chain rule applied in reverse over a DAG, caching each operation's local derivative so the whole network costs roughly one forward pass to differentiate.

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling|01 — Repo architecture, setup, and tooling]] for the lesson layout and how to run code.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] for vectors, matrices, the chain rule, optimization, and numerical stability.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|03 — Classical ML and evaluation]] for loss, overfitting, train/test splits, and evaluation vocabulary.
- Basic Python functions, classes, and lists. No deep learning framework is required until Section 6.


## Theory anchors

Deep theory and math live in the canonical atomic concepts; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]

## 1. From the perceptron to a multi-layer network

A perceptron is one neuron that makes one hard decision: multiply inputs by weights, add a bias, and threshold the result. It is a linear classifier, so its decision boundary is a single line or hyperplane. That is useful for AND, OR, and NOT gates, and mathematically useless for XOR because no single straight line separates `(0,0),(1,1)` from `(0,1),(1,0)`.

Stacking neurons into layers fixes this by learning new features. The hidden layer maps the raw input into a space where the output neuron can draw a single separating line. Adding a nonlinear activation between layers is what makes the composition more expressive than one big line; without it, a stack of linear layers collapses back into one linear map.

The repo builds this in two steps. `phases/03-deep-learning-core/01-the-perceptron/code/perceptron.py` defines `class Perceptron` with `__init__(self, n_inputs, learning_rate=0.1)`, `predict(self, inputs)`, and `train(self, training_data, epochs=100)`. The update is the classic perceptron rule: for each misclassified example, `weights[i] += lr * error * inputs[i]` and `bias += lr * error`. `test_gate` runs AND, OR, NOT, and XOR, and the output shows the single perceptron failing XOR while the hard-coded `xor_network` (built from OR, NAND, and AND neurons) succeeds.

`phases/03-deep-learning-core/02-multi-layer-networks/code/main.py` then builds the first real layered network with `class Layer(n_inputs, n_neurons, weights=None, biases=None)` and `class Network(layers)`. `Layer.forward` computes `z = sum(w * x) + bias` per neuron and applies `sigmoid(z)`. Its demo hand-tunes a 2-2-1 network to solve XOR, then trains or evaluates a 2-8-1 network on a circle classification problem and reports the parameter count with `count_parameters()`.

**Failure mode:** a single layer cannot represent a non-separable boundary, no matter how long you train. The fix is architectural, not a tuning knob.

Other pitfalls to keep straight while you trace the code:

| Pitfall | What happens | How to spot it |
| --- | --- | --- |
| Missing nonlinearity | Layers collapse into one linear transform | XOR training never falls below chance |
| Wrong input width | Shape mismatch or silent garbage | `Layer.forward` raises `ValueError` when `len(weights[i]) != len(inputs)` |
| Too-small network | Underfits a curved boundary | Train and test accuracy both plateau low |
| Too-large network, no regularization | Memorizes noise | Train accuracy high, test accuracy drops |

**Bad:** one neuron on XOR, because a straight line cannot separate the diagonals.

**Good:** a hidden layer between input and output, so the hidden units create the intermediate feature that makes the output linearly separable.

> [!question]- Think first: Why does stacking two linear layers without an activation not add any expressive power?
> **Solution:** A linear map followed by another linear map is still a single linear map, because the composition of matrices is a matrix. The weights can be merged into one effective matrix, so you gain parameters but not new decision boundaries.

The nonlinearity is what prevents that collapse, and the bias is what lets each neuron place its threshold away from the origin.

> [!info] Why a bias matters
> The bias shifts the activation threshold away from the origin. Without it, every decision boundary is forced to pass through zero, which cannot fit an AND gate or a shifted region. The repo stores weights and biases separately in every layer and in both the perceptron and the autograd `Neuron`.

## 2. Backpropagation and autograd

Backpropagation is not a separate algorithm from the chain rule. If the network is a directed acyclic graph of simple operations, then each operation knows its local derivative (how its output moves when its input moves). Backprop walks from the final loss back to every parameter, multiplying local derivatives along the way and accumulating contributions from every path that uses the same value.

The repo implements this from scratch in `phases/03-deep-learning-core/03-backpropagation/code/main.py` with `class Value(data, children=(), op='')`. Each `Value` stores `data`, `grad`, `_backward` (the local gradient function), and `_children` (the operands). Operators `__add__`, `__mul__`, `__sub__`, and `__neg__` build new nodes and attach a closure that accumulates gradients into the operands. The `sigmoid` method attaches `(s * (1 - s)) * out.grad`. `Value.backward()` then does a topological sort with `build_topo`, sets the root gradient to `1.0`, and calls each node's `_backward` in reverse topological order.

On top of `Value`, the same file defines `class Neuron`, `class Layer`, and `class Network` with `parameters()` and `zero_grad()`. `train_xor` builds `Network([2, 4, 1])`, computes `mse_loss`, calls `total_loss.backward()`, and updates each parameter with `p.data -= learning_rate * p.grad`. `train_circle` repeats the same loop on generated circle data with a per-sample update and prints accuracy.

The central discipline is accumulation. Gradients are added into `.grad`, so you must zero them before each backward pass. Forget that and gradients from the previous step leak into the next one.

> [!warning] Production trap
> A missing `zero_grad()` is one of the most common silent bugs in custom training loops. The loss may still decrease for a while because the leaked gradients look like extra momentum, then training drifts or diverges. In `phases/03-deep-learning-core/03-backpropagation/code/main.py`, `net.zero_grad()` is called before `total_loss.backward()`; in the mini framework, the optimizer owns `zero_grad()`.

### How a computation graph flows backward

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

### Verifying gradients instead of trusting them

Manual backward passes are easy to get subtly wrong. `phases/03-deep-learning-core/13-debugging-neural-networks/code/debug_neural_nets.py` includes `gradient_check(model, x, y, criterion, eps=1e-4)`, which compares analytical gradients against finite differences. That is the right habit: when a network will not learn, verify one batch and one gradient before blaming the data.

> [!question]- Think first: Why does `Value.backward()` need a topological sort instead of visiting nodes in creation order?
> **Solution:** A value can be used by more than one downstream operation, so its cumulative gradient is only final after all paths through it have been processed. Reverse topological order guarantees every consumer contributes before the node propagates its gradient to its own children.

## 3. Activations, losses, and optimizers

Activations decide how each neuron's weighted sum becomes an output. Sigmoid squashes to `(0, 1)` but saturates at both ends, so its derivative can become tiny. Tanh centers the range at zero but still saturates.

ReLU is cheap and avoids positive-side saturation, but negative inputs produce a zero gradient and can kill a neuron. Leaky ReLU, GELU, and Swish soften that failure. Softmax turns a vector of scores into a probability distribution by exponentiating after subtracting the maximum for numerical stability.

The repo collects them in `phases/03-deep-learning-core/04-activation-functions/code/main.py`: `sigmoid`, `sigmoid_derivative`, `tanh_act`, `relu`, `leaky_relu`, `gelu`, `swish`, `softmax`, plus `gradient_scan`, `vanishing_gradient_experiment`, and `dead_neuron_detector`. The last two make the failure modes measurable rather than anecdotal.

Losses define what "wrong" means. `phases/03-deep-learning-core/05-loss-functions/code/main.py` implements `mse`, `mse_gradient`, `binary_cross_entropy`, `bce_gradient`, `softmax`, `categorical_cross_entropy`, `cce_gradient`, `label_smoothed_cce`, and `contrastive_loss`.

MSE works for regression and simple demos, but pairing sigmoid outputs with MSE on classification gives weak gradients when the model is confidently wrong. Binary and categorical cross-entropy penalize confident mistakes much more sharply. Label smoothing softens the target so the model does not chase infinite confidence. Contrastive loss pulls a positive pair together and pushes negatives apart, which is the core idea behind embedding models later in the track.

Optimizers turn gradients into parameter updates. `phases/03-deep-learning-core/06-optimizers/code/main.py` defines `class SGD`, `class SGDMomentum(lr=0.01, beta=0.9)`, `class Adam(lr=0.001, beta1=0.9, beta2=0.999, epsilon=1e-8)`, and `class AdamW`, all exposing `step(params, grads)`.

SGD moves straight along the gradient. Momentum adds an exponentially weighted velocity so noisy gradients average out. Adam tracks first and second moments (`m` and `v`), bias-corrects them (`m_hat`, `v_hat`), and scales each parameter's step by `1 / (sqrt(v_hat) + epsilon)`. AdamW decouples weight decay from the adaptive update.

| Optimizer | State per parameter | Strength | Failure mode |
| --- | --- | --- | --- |
| SGD | none | Simple, generalizes well with tuning | Slow on ill-conditioned loss surfaces |
| SGD + momentum | velocity | Smooths noise and speeds progress | Can overshoot and oscillate |
| Adam | first and second moments | Fast, robust default | Can overfit or generalize slightly worse in some settings |
| AdamW | moments plus decoupled decay | Adam plus cleaner regularization | Still needs a sane learning rate |

**Bad:** train a sigmoid output with MSE and a learning rate of 10.0, then conclude the architecture is broken.

**Good:** match the loss to the output distribution (cross-entropy for classification), start with a conservative learning rate, and compare one optimizer change at a time.

> [!tip] Expert corner
> Adam's bias correction matters most in the first few steps. Without dividing by `1 - beta**t`, both moment estimates are biased toward zero, and the second moment shrinks more strongly than the first; the uncorrected `m / sqrt(v)` ratio is inflated, so early updates are too large. The repo makes that explicit with `m_hat` and `v_hat` so you can see exactly what the correction removes.

## 4. Regularization, initialization, and learning-rate schedules

A network that memorizes the training set does not generalize. Regularization pushes it toward simpler functions. Dropout randomly zeroes activations during training and rescales the survivors by `1 / (1 - p)`, which is inverted dropout. Weight decay adds an L2 penalty.

Batch normalization normalizes each feature across the batch and learns a scale `gamma` and shift `beta`. Layer normalization normalizes across features instead, and RMS normalization divides by the root mean square without mean centering. All of these appear in `phases/03-deep-learning-core/07-regularization/code/main.py` as `class Dropout(p=0.5)`, `l2_regularization`, `l2_gradient`, `class BatchNorm`, `class LayerNorm`, and `class RMSNorm`, with `RegularizedNetwork`.

Initialization controls whether signal survives the first forward pass. All-zero weights break symmetry: every neuron in a layer computes the same output and receives the same gradient, so they stay identical forever. Too-large random weights explode activations; too-small weights vanish. `phases/03-deep-learning-core/08-weight-initialization/code/main.py` implements `zero_init`, `random_init`, `xavier_init` (standard deviation `sqrt(2 / (fan_in + fan_out))`), and `kaiming_init` (standard deviation `sqrt(2 / fan_in)`), plus `forward_deep`, `symmetry_demo`, and `variance_analysis` to make the magnitude effects visible through 50 layers. The practical rule: Xavier for sigmoid and tanh, Kaiming for ReLU and GELU.

Learning rates rarely stay constant. `phases/03-deep-learning-core/09-learning-rate-schedules/code/main.py` defines `constant_schedule`, `step_decay_schedule`, `cosine_schedule`, `warmup_cosine_schedule`, and `one_cycle_schedule`, and `train_with_schedule` measures them on the same circle task. It also includes `lr_sensitivity` to show divergence at high learning rates and stalling at low ones. Warmup is especially useful with Adam because variance estimates are noisy at the start; a gradual ramp prevents an early destructive update.

| Schedule | Shape | Best for | Risk |
| --- | --- | --- | --- |
| Constant | flat | Debugging and very short runs | Either too high late or too low early |
| Step decay | jumps by gamma | Legacy CNN recipes | Decay points need retuning |
| Cosine | smooth curve to `lr_min` | Modern training runs | Needs a known total step budget |
| Warmup + cosine | linear ramp then cosine | Transformer and Adam training | Warmup too long wastes budget |
| 1cycle | ramp up then down | Fast single-cycle training | Sensitive to maximum learning rate |

**Bad:** initialize every layer with `random.gauss(0, 1.0)` and run 50 layers; the `magnitude_report` output for the 50-layer `forward_deep` run shows activations exploding or vanishing depending on the activation.

**Good:** match the initializer to the activation, keep variance near constant, and decay the learning rate over the run.

> [!question]- Think first: Why does BatchNorm use running statistics at evaluation time instead of batch statistics?
> **Solution:** Evaluation should be deterministic and independent of what other samples happen to share the batch. Using running means and variances accumulated during training makes a single sample's prediction identical regardless of batch composition.

## 5. Build your own mini framework

Once every component exists, the only thing left is an interface that composes them. `phases/03-deep-learning-core/10-mini-framework/code/main.py` defines `class Module` with `forward`, `backward`, `parameters`, `train`, and `eval`. `class Linear(fan_in, fan_out)` stores weights and biases plus matching gradient buffers and implements `forward`, `backward`, and `parameters`.

Activation modules `ReLU`, `Sigmoid`, and `Tanh` cache what they need for the backward pass. `Dropout(p=0.5)` and `BatchNorm(size)` respect the `training` flag. `class Sequential(*modules)` runs `forward` in order and `backward` in reverse, forwarding `train()` and `eval()` to every child.

The training utilities mirror PyTorch: `MSELoss` and `BCELoss` expose `__call__` and `backward`, `SGD` and `Adam` expose `step` and `zero_grad`, and `DataLoader(data, batch_size=32, shuffle=True)` yields `(inputs, targets)` batches with a `__len__` in batches. `train_framework`, `train_with_sgd`, and `train_with_dropout` train a 4-layer network on circle classification and print a comparison.

### Mini framework architecture

```mermaid
flowchart TD
    DL["DataLoader (shuffle and batch)"] --> SEQ["Sequential container"]
    SEQ --> LIN["Linear modules"]
    SEQ --> ACT["ReLU / Sigmoid / Tanh"]
    SEQ --> REG["Dropout / BatchNorm"]
    LOSS["MSELoss / BCELoss"] --> BWD["backward pass (reversed modules)"]
    OPT["SGD / Adam optimizer"] --> STEP["zero_grad, backward, step"]
    SEQ --> LOSS
    BWD --> OPT
```

The conceptual mapping to PyTorch is almost one-to-one. `Module` maps to `nn.Module`, `Sequential` to `nn.Sequential`, `DataLoader` to `torch.utils.data.DataLoader`, `Adam` to `torch.optim.Adam`, and the `zero_grad` then forward then loss then backward then step loop to the standard PyTorch loop. `phases/03-deep-learning-core/11-intro-to-pytorch/code/pytorch_intro.py` demonstrates the real versions with `MNISTModel`, `MNISTModelWithBatchNorm`, `train_one_epoch`, `evaluate`, and `run_experiment`. `phases/03-deep-learning-core/12-intro-to-jax/code/jax_intro.py` shows the functional alternative with `init_params`, `forward`, `loss_fn`, `@jax.jit train_step` using `jax.value_and_grad`, and demos for `jax.grad`, `jax.vmap`, and `jax.jit`.

Shape discipline is the other half of understanding a framework. `Linear.forward` stores `self.input`, and `Linear.backward` accumulates `bias_grads[i] += grad[i]` and `weight_grads[i][j] += grad[i] * self.input[j]`, then returns `input_grad[j] += grad[i] * self.weights[i][j]`. If the input width does not match `fan_in`, the earlier `Layer.forward` guard and the framework loops catch it before a silent wrong result.

**Bad:** call the model in `train()` mode for evaluation, so dropout keeps randomly zeroing units and batch norm keeps using the batch.

**Good:** call `model.eval()` before evaluation and `model.train()` before training.

> [!warning] Debugging first principles
> When loss is flat or NaN, do not guess. `phases/03-deep-learning-core/13-debugging-neural-networks/code/debug_neural_nets.py` contains `class NetworkDebugger`, `overfit_one_batch`, `find_learning_rate`, and `gradient_check`. Overfitting one batch is the fastest way to prove the model and loop can learn at all; a learning-rate sweep finds a region where loss moves; a gradient check proves the backward pass is correct.

Run those checks in order whenever a training run stalls: one batch, one learning-rate sweep, one gradient check. Each check rules out an entire class of bugs before you touch the architecture.

> [!question]- Think first: Why is `overfit_one_batch` a good first test when your loss is not decreasing?
> **Solution:** A single small batch should be memorized easily by a correct architecture and training loop. If the model cannot overfit one batch, the bug is in the model, loss, gradient, or optimizer, not in the dataset size or regularization.

## 6. Repo runbook: run, trace, and modify the core phase

Every lesson in phase 3 runs as a standalone Python script from the repository root. Most early lessons use only the standard library; the PyTorch and JAX lessons require their respective packages. Run the smallest lesson first, then follow the sequence.

```bash
# Perceptron: watch AND, OR, NOT succeed and XOR fail
python3 phases/03-deep-learning-core/01-the-perceptron/code/perceptron.py

# Multi-layer forward pass and hand-tuned XOR
python3 phases/03-deep-learning-core/02-multi-layer-networks/code/main.py

# Autograd Value class, XOR training, circle training
python3 phases/03-deep-learning-core/03-backpropagation/code/main.py

# Activation derivatives, vanishing gradients, dead ReLUs
python3 phases/03-deep-learning-core/04-activation-functions/code/main.py

# Losses and optimizers side by side
python3 phases/03-deep-learning-core/05-loss-functions/code/main.py
python3 phases/03-deep-learning-core/06-optimizers/code/main.py

# Regularization, initialization, and learning-rate schedules
python3 phases/03-deep-learning-core/07-regularization/code/main.py
python3 phases/03-deep-learning-core/08-weight-initialization/code/main.py
python3 phases/03-deep-learning-core/09-learning-rate-schedules/code/main.py

# Capstone framework, then PyTorch, JAX, and debugging tools
python3 phases/03-deep-learning-core/10-mini-framework/code/main.py
python3 phases/03-deep-learning-core/11-intro-to-pytorch/code/pytorch_intro.py
python3 phases/03-deep-learning-core/12-intro-to-jax/code/jax_intro.py
python3 phases/03-deep-learning-core/13-debugging-neural-networks/code/debug_neural_nets.py
```

To trace the autograd path, read `Value.backward()` in `phases/03-deep-learning-core/03-backpropagation/code/main.py` alongside the training loop in `train_xor`. To modify behavior safely, change one thing at a time: swap `sigmoid` for `relu` in `04-activation-functions`, raise `learning_rate` in `03-backpropagation` until the loss diverges, or replace `Adam` with `SGD` in `10-mini-framework` and compare the printed accuracies. Each experiment has a visible signal in the lesson output.

| File | What it proves | Primary symbols |
| --- | --- | --- |
| `phases/03-deep-learning-core/01-the-perceptron/code/perceptron.py` | Linear separability and XOR failure | `Perceptron`, `test_gate`, `xor_network` |
| `phases/03-deep-learning-core/02-multi-layer-networks/code/main.py` | Forward pass and hidden-layer expressivity | `Layer`, `Network`, `count_parameters` |
| `phases/03-deep-learning-core/03-backpropagation/code/main.py` | Reverse-mode autodiff from scratch | `Value`, `mse_loss`, `Neuron`, `Network` |
| `phases/03-deep-learning-core/06-optimizers/code/main.py` | Update-rule differences | `SGD`, `SGDMomentum`, `Adam`, `AdamW` |
| `phases/03-deep-learning-core/08-weight-initialization/code/main.py` | Signal propagation across depth | `xavier_init`, `kaiming_init`, `forward_deep` |
| `phases/03-deep-learning-core/10-mini-framework/code/main.py` | Composable framework design | `Module`, `Linear`, `Sequential`, `DataLoader` |
| `phases/03-deep-learning-core/13-debugging-neural-networks/code/debug_neural_nets.py` | Systematic diagnosis | `NetworkDebugger`, `overfit_one_batch`, `gradient_check` |

## Key takeaways

- A single perceptron is a linear classifier; XOR is impossible for one layer and solvable once a hidden layer with a nonlinearity exists.
- Forward pass is `z = Wx + b` followed by an activation; the choice of activation controls saturation, gradient flow, and dead units.
- Backpropagation is the chain rule over a DAG; each node stores a local derivative and gradients accumulate, so you must zero them between steps.
- Losses must match the output distribution: cross-entropy for classification, MSE for regression, contrastive objectives for paired embeddings.
- SGD, momentum, Adam, and AdamW differ in state and scaling; AdamW decouples weight decay from the adaptive update.
- Initialization and normalization protect signal magnitude across depth; Xavier pairs with sigmoid or tanh, Kaiming with ReLU or GELU.
- A reusable framework is just `Module` plus `forward`, `backward`, `parameters`, and `train` or `eval` mode, wired into an optimizer and a data loader.
- Debugging starts with `overfit_one_batch`, a learning-rate sweep, and a finite-difference gradient check, not with random architecture changes.

## Chapter exam

Pass bar: score at least 6 of 8 before moving on, and mark any misses against [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]. Answer each question before opening the solution.

### Question 1

Why does a single perceptron fail on XOR, and what exact change in `phases/03-deep-learning-core/02-multi-layer-networks/code/main.py` makes XOR solvable?

> [!success]- Show solution
> **Answer:** XOR is not linearly separable, so no single line `w1*x1 + w2*x2 + b = 0` separates the classes. The script adds a hidden `Layer` with two neurons and a sigmoid before the output `Layer`, creating features that the output neuron can separate with one line. The hand-tuned 2-2-1 network prints `XOR solved: True`.
>
> **Why:** The fix is representational capacity, not training time; a nonlinear hidden layer changes the geometry of the decision boundary.

### Question 2

In `Value.backward()`, why is the root gradient set to `1.0` before the reverse loop?

> [!success]- Show solution
> **Answer:** The output of `backward()` is the derivative of the scalar loss with respect to itself, which is `1.0`. Every other gradient is then the chain-rule product from that root, accumulated over all paths.
>
> **Why:** Starting from any other seed value would scale every parameter gradient incorrectly while still producing finite numbers, a silent bug.

### Question 3

You train sigmoid outputs with MSE and see the loss barely move when predictions are confidently wrong. Which function in `phases/03-deep-learning-core/05-loss-functions/code/main.py` should you switch to and why?

> [!success]- Show solution
> **Answer:** Switch to `binary_cross_entropy` and `bce_gradient`. When a sigmoid output is near 0 or 1 and wrong, MSE plus the sigmoid derivative shrinks the gradient toward zero, whereas cross-entropy keeps a strong gradient that grows with the confidence of the error.
>
> **Why:** Loss geometry and activation derivative interact; matching them is part of correctness, not tuning.

### Question 4

Explain what `Adam.step` computes with `m_hat` and `v_hat`, and what breaks if you remove the bias correction.

> [!success]- Show solution
> **Answer:** `m` is the exponential moving average of gradients and `v` is the moving average of squared gradients. `m_hat = m / (1 - beta1**t)` and `v_hat = v / (1 - beta2**t)` correct the zero initialization bias. Without correction, both estimates are too small early, but `v` shrinks more strongly than `m`, so the uncorrected `m / sqrt(v)` ratio is inflated and early updates are too large. Dividing by the uncorrected `sqrt(v)` makes the early step scaling inaccurate and can destabilize training.
>
> **Why:** Adam's per-parameter scaling assumes unbiased moment estimates; the correction is what makes the first few steps behave sensibly.

### Question 5

In `phases/03-deep-learning-core/08-weight-initialization/code/main.py`, why does `zero_init` produce an "effective parameters: 1" result in `symmetry_demo`?

> [!success]- Show solution
> **Answer:** Every neuron in the layer starts with the same weights and bias, receives the same output, and therefore the same gradient on every step, so they remain identical forever. All neurons move as one effective unit.
>
> **Why:** Random initialization breaks symmetry so different neurons can learn different features; zero initialization cannot.

### Question 6

A model has 99 percent training accuracy and 70 percent test accuracy. Which components in `phases/03-deep-learning-core/07-regularization/code/main.py` and `10-mini-framework/code/main.py` would you check first, and what is one configuration mistake to verify?

> [!success]- Show solution
> **Answer:** Check `Dropout`, `l2_regularization`, and weight decay settings, then verify that `model.eval()` is called before computing test accuracy. If `Dropout` or `BatchNorm` stays in training mode during evaluation, test behavior is stochastic and inconsistent.
>
> **Why:** Overfitting and train/eval mode confusion produce the same symptom, and the mode bug is cheaper to rule out first.

### Question 7

Why does `phases/03-deep-learning-core/03-backpropagation/code/main.py` call `net.zero_grad()` before `total_loss.backward()`, and what would the output look like if that call were removed?

> [!success]- Show solution
> **Answer:** The closures in `Value` accumulate with `+=` into `.grad`, so previous gradients must be cleared. Without `zero_grad()`, gradients from earlier epochs would keep growing, causing unstable updates, overshooting, and eventually divergence or NaNs.
>
> **Why:** Accumulation is deliberate so shared values sum contributions; the user is responsible for resetting between steps.

### Question 8

You change `learning_rate` from 0.5 to 50.0 in `train_circle` and the loss becomes NaN within a few epochs. Which single experiment in `13-debugging-neural-networks/code/debug_neural_nets.py` gives you a principled starting range instead of guessing?

> [!success]- Show solution
> **Answer:** Use `find_learning_rate`. It sweeps learning rates and reports where the loss starts to decrease reliably versus where it explodes or stalls, giving a range to refine.
>
> **Why:** Symptom-driven debugging narrows the failure to the learning rate and replaces guesswork with an empirical sweep.

## Build and experiment task

Goal: build a tiny autograd experiment on top of the repo's `Value` class and prove every gradient against finite differences.

1. Read `phases/03-deep-learning-core/03-backpropagation/code/main.py` and copy `Value`, `Network`, `Neuron`, `Layer`, and `mse_loss` into a temporary script you control.
2. Add a helper that computes a scalar loss for a fixed input and target, calls `loss.backward()`, and collects every `p.grad` from `net.parameters()`.
3. For each parameter, perturb `p.data` by `+1e-5` and `-1e-5`, recompute the loss without calling `backward()`, and estimate `(L_plus - L_minus) / (2e-5)`.
4. Compare the numerical estimate with the autograd `.grad`. They should match within roughly `1e-4` relative error.
5. Then change `sigmoid` in `Neuron.__call__` to a small ReLU and repeat. The gradient check should still pass on the same input; if you use an input where every ReLU unit is active, the pass is clean.
6. Finally, run `python3 phases/03-deep-learning-core/10-mini-framework/code/main.py` and record the Adam, SGD, and dropout accuracies printed by the framework.

**Verification criteria:** every parameter's numerical and analytical gradient matches within `1e-4`, the ReLU variant does not crash, and you can explain any mismatch (for example, a non-differentiable point at zero) instead of dismissing it.

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations|02 — Computer vision and audio foundations]]
