---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapter 11"
  - "He, Zhang, Ren & Sun (2015), Deep Residual Learning for Image Recognition, arXiv:1512.03385"
  - "Ioffe & Szegedy (2015), Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift, arXiv:1502.03167"
  - "Ba, Kiros & Hinton (2016), Layer Normalization, arXiv:1607.06450"
  - "Zhang & Sennrich (2019), Root Mean Square Layer Normalization, arXiv:1910.07467"
  - "He, Zhang, Ren & Sun (2015), Delving Deep into Rectifiers, arXiv:1502.01852"
  - "Glorot & Bengio (2010), Understanding the difficulty of training deep feedforward neural networks, AISTATS 2010"
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 2 — Generalization and modern architectures|Theme 2 — Generalization and modern architectures]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks|02 — Convolutional and residual networks]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|03 — Transformers and self-attention]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs|CNNs, ResNets, normalization, and GNNs]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - resnet
  - normalization
  - batchnorm
  - layernorm
created: 2026-12-24
updated: 2026-12-24
---

# 05 — Residual networks, BatchNorm, and modern normalization

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 2 — Generalization and modern architectures|Theme 2 — Generalization and modern architectures]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/04_Graph_Neural_Networks|04 — Graph neural networks]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|01 — Generative models: GANs and normalizing flows]]

> [!abstract] Abstract
> Plain deep networks fail to train beyond a few dozen layers even when their theoretical capacity is larger, and the failure appears on the training set rather than as a generalization gap [1]. Two coupled mechanisms explain the repair: residual connections add an identity path that keeps gradients short and smooth, while normalization layers re-center and rescale activations so that unnormalized residual sums do not explode exponentially with depth [1][2]. This chapter derives the shattered-gradient argument, the variance-doubling recursion of residual blocks, the training and inference semantics of Batch Normalization, and the statistics of LayerNorm, RMSNorm, GroupNorm, and query-key normalization [2][3][4][5]. It closes with pre-LN versus post-LN placement, DenseNet and U-Net skip topologies, and a runnable variance experiment.

**In one sentence:** Residual connections convert a deep stack into an ensemble of short paths with an identity gradient highway, and normalization layers keep forward activations and backward gradients at a controlled scale so that very deep networks remain trainable.

**If you remember only one thing:** A residual block computes $h_{l+1}=h_l+f[h_l,\phi_l]$, so gradients always contain an additive identity term $I$ and forward variance grows additively per block instead of multiplicatively — which is why normalization is the natural partner of the skip connection.

> [!info] New to residual networks and normalization?
> Imagine copying a document through a chain of thirteen editors. In a plain deep network, every editor must rewrite the entire document from scratch, so small mistakes compound and the final text no longer resembles the original. A residual connection gives every editor an "amendments only" copy: the original text passes through untouched, and each editor appends a short correction. Batch normalization is a copy editor who re-standardizes margins and font sizes after every desk, so the document never grows into an unreadably giant font.

```mermaid
flowchart LR
    X["h_l"] --> F["Residual branch f[h_l, phi_l]"]
    X -->|"identity skip"| ADD["Elementwise add: h_l + f"]
    F --> ADD
    ADD --> N["Normalization: BatchNorm / LayerNorm / RMSNorm"]
    N --> H["h_{l+1}"]
    H --> NEXT["Next block (repeat K times)"]
    NEXT --> OUT["Readout head"]
```

*Figure 1: Data flow of a residual block with normalization. The identity branch passes the input forward unchanged while the residual branch learns an additive update; the normalization stage controls the scale of the combined signal before the next block.*

## 1. The shattered-gradient problem in plain deep networks

A sequential network composes layers $h_1=f_1[x,\phi_1]$, $h_2=f_2[h_1,\phi_2]$, and so on, so the output is a nested composition $y=f_K[\cdots f_1[x,\phi_1]\cdots,\phi_K]$ [1]. Adding depth increases the number of linear regions a piecewise-linear network can represent, yet empirically a 56-layer convolutional network performs worse than a 20-layer one on both training and test data [1]. Because the training error is worse, the bottleneck is optimization, not overfitting.

The derivative of the output with respect to an early layer is a long product of local Jacobians:

$$\frac{\partial y}{\partial f_1} = \frac{\partial f_2}{\partial f_1}\,\frac{\partial f_3}{\partial f_2}\,\cdots\,\frac{\partial f_K}{\partial f_{K-1}} \tag{1}$$

- $f_k$ — output of layer $k$ (overloaded as both function and activation);
- $\partial f_{k+1}/\partial f_k$ — local Jacobian of the next layer evaluated at the forward activation;
- the product multiplies $K-1$ matrices whose entries are shaped by the ReLU mask at each layer.

When parameters in $f_1$ move by a finite step, every subsequent activation shifts, so every Jacobian in the product is re-evaluated at a different point. The result is **shattered gradients**: for a 24-layer scalar network with 200 hidden units per layer, the gradient $\partial y/\partial x$ changes almost uncorrelated between nearby inputs, whereas a shallow network of the same width shows smooth, autocorrelated gradients [1]. Gradient descent assumes the loss surface is locally smooth enough that one step does not land in a completely unrelated region; shattered gradients violate that assumption.

> [!note] Formal definition — Shattered gradients
> The phenomenon in which the input-output gradient of a deep network decorrelates rapidly with input perturbation because the derivative in Equation 1 depends on all intermediate ReLU masks and is recomputed at displaced operating points after any parameter update. It is measured by the autocorrelation of $\partial y/\partial x$ as a function of input offset; deep plain ReLU stacks drive that autocorrelation toward zero at small offsets [1].

The correlation test motivates the architectural repair analyzed next: adding a parallel identity path changes which derivative terms survive.

> [!question]- Think first: Why does a residual connection reduce shattered gradients even though the residual branch $f_l$ still contains the same nonlinear layers?
> **Solution:** Unraveling the residual output produces an additive sum of paths of different lengths rather than one product of $K$ Jacobians. The derivative with respect to an early block contains an explicit identity term $I$ plus short chains of one, two, or three Jacobians, so the gradient is dominated by well-conditioned short products; longer chains contribute but are not the only route [1].

## 2. Residual connections as gradient highways and ensembles

A residual network replaces each direct transformation with an additive update:

$$h_1 = x + f_1[x,\phi_1], \qquad h_{l+1} = h_l + f_l[h_l,\phi_l] \tag{2}$$

- $h_l$ — representation entering block $l$;
- $f_l[\cdot,\phi_l]$ — residual branch, typically two convolutions or linear layers with activation and normalization, with output shape equal to $h_l$;
- the skip connection is the identity term that bypasses $f_l$.

Unrolling the recursion for four blocks yields $y = x + f_1[x] + f_2[x+f_1[x]] + \cdots$: the output is the input plus a sum of smaller sub-networks, one per block, each operating on the accumulated representation [1]. Equivalently, the network is an ensemble of $2^K$ paths through the computational graph, each path choosing at each block whether to pass through $f_l$ or skip it. Because every path has the skip option, the parameter gradients inherit an identity term [2]:

$$\frac{\partial y}{\partial f_1} = I + \frac{\partial f_2}{\partial f_1} + \left(\frac{\partial f_3}{\partial f_1} + \frac{\partial f_2}{\partial f_1}\frac{\partial f_3}{\partial f_2}\right) + \left(\frac{\partial f_4}{\partial f_1} + \frac{\partial f_2}{\partial f_1}\frac{\partial f_4}{\partial f_2} + \frac{\partial f_3}{\partial f_1}\frac{\partial f_4}{\partial f_3} + \frac{\partial f_2}{\partial f_1}\frac{\partial f_3}{\partial f_2}\frac{\partial f_4}{\partial f_3}\right) \tag{3}$$

- $I$ — identity Jacobian from the direct skip route;
- the remaining terms are the eight chain-rule products corresponding to paths through subsets of blocks;
- for $K$ blocks there are $2^K$ paths and $\binom{K}{d}$ paths of length $d$ [1].

He et al. [2] introduced this architecture as ResNet and trained 152-layer networks that won ImageNet classification. The original ResNet v1 block ordered convolution, BatchNorm, ReLU, convolution, BatchNorm, then added the skip and applied a final ReLU; the pre-activation variant (ResNet v2) orders BatchNorm, ReLU, convolution twice inside the branch so the skip path stays completely unmodified [1][2]. In practice the branch should end with a linear transformation rather than a ReLU, because a ReLU at the end can only add non-negative values; a network of such blocks could only increase activations [1].

> [!warning] Technical rigor note
> The "identity highway" claim does not mean every residual network is trivially well conditioned. If the branch $f_l$ is unnormalized and scales its activations, the sum in Equation 2 still accumulates variance, and the gradient in Equation 3 still contains exponentially many path terms. The identity term guarantees a usable first-order signal, not that long-path terms are harmless; normalization or branch scaling is still required, as Section 3 shows.

```mermaid
flowchart TD
    A["Plain stack: product of K Jacobians"] -->|"deep plain ReLU"| B["Shattered gradients and training error rise"]
    A -->|"add identity skip"| C["Residual stack: I plus short path sums"]
    C --> D["Gradients stay coupled to early blocks"]
    C --> E["Forward variance doubles per block"]
    E -->|"normalize branch or sum"| F["BatchNorm / LayerNorm / RMSNorm restores scale"]
    F --> G["Trainable 100-plus layer networks"]
```

*Figure 2: Causal repair path from plain deep stacks to very deep residual networks. Skip connections fix gradient propagation, but they create exploding forward variance, which normalization then controls.*

## 3. Exploding variance in unnormalized residual networks

Variance-preserving initialization such as He initialization sets the weights of a ReLU layer to zero-mean Gaussian with variance $2/D_h$, where $D_h$ is the fan-in, so that the expected variance after a linear layer plus ReLU equals the input variance [1][6]. In a plain network this keeps activation variance at $O(1)$ across depth. In a residual network the branch output $f_l[h_l]$ and the identity $h_l$ are approximately uncorrelated at initialization, and the variance of a sum of uncorrelated variables is the sum of their variances [1]:

$$\operatorname{Var}[h_{l+1}] = \operatorname{Var}[h_l] + \operatorname{Var}[f_l[h_l]] \approx 2\,\operatorname{Var}[h_l] \quad\Longrightarrow\quad \operatorname{Var}[h_L] \approx 2^{L}\operatorname{Var}[h_0] \tag{4}$$

- $h_l$ — activation vector at block $l$;
- $L$ — number of residual blocks;
- the approximation assumes He initialization makes the branch preserve variance, $\operatorname{Var}[f_l[h_l]]\approx\operatorname{Var}[h_l]$, and branch-identity correlation is negligible at initialization.

For $L=50$ blocks, $2^{50}\approx 1.13\times 10^{15}$, so float32 values overflow long before depth 50 unless something compensates. The same argument runs backward through the gradient: each skip addition doubles gradient contributions, producing exploding gradients even though vanishing gradients are solved by the identity path [1]. Three remedies exist. A fixed rescaling multiplies the combined output by $1/\sqrt{2}$ after each block, which halves the variance growth but does not address shattered gradients. BatchNorm placed at the start of each branch normalizes the input to unit variance, after which a He-initialized branch outputs unit variance, so the combined variance grows linearly as $L$ rather than exponentially [1]. Zero-initialized or scaled residual branches (FixUp, SkipInit, Stable ResNet) achieve a similar effect by making the initial branch output near zero [1]. In modern transformer stacks, pre-LN residual streams instead trade exponential variance growth for linearly growing variance across depth, which is acceptable for hundreds of layers but still affects learning-rate scaling.

> [!question]- Think first: A 40-block unnormalized residual network uses He initialization and outputs activations with variance about $2^{40}\approx 10^{12}$. If you insert BatchNorm with $\gamma=1$ and $\delta=0$ at the start of every block, what variance do you predict at block $l$ and why?
> **Solution:** Each block normalizes its input to variance one, the He-initialized branch outputs variance one, and the skip adds the residual stream, so variance grows as $1 + l$ (linear in depth, around 41 at block 40). The side effect is that later blocks contribute a smaller fraction of the total variance, so at initialization the network behaves like a shallower network until training increases the scales $\gamma$ [1].

## 4. Batch Normalization: train-time statistics and inference semantics

Batch Normalization standardizes each hidden unit or channel using the mean and variance computed across the current minibatch, then applies a learned scale and offset [3]. For a scalar activation $h_i$ belonging to example $i$ in batch $\mathcal{B}$:

$$m_h = \frac{1}{|\mathcal{B}|}\sum_{i\in\mathcal{B}} h_i, \qquad s_h = \sqrt{\frac{1}{|\mathcal{B}|}\sum_{i\in\mathcal{B}}(h_i - m_h)^2}, \qquad \hat h_i = \gamma\,\frac{h_i - m_h}{s_h + \epsilon} + \delta \tag{5}$$

- $m_h, s_h$ — batch mean and batch standard deviation for one hidden unit;
- $\epsilon$ — small constant that prevents division by zero when all examples in the batch share the same value;
- $\gamma, \delta$ — learned scale and offset, one pair per hidden unit (or per channel), initialized to $\gamma=1$ and $\delta=0$.

For a fully connected network with $K$ layers of $D$ hidden units, BatchNorm adds $2KD$ parameters; for a convolutional network with $C$ channels it adds $2KC$ parameters, and statistics are averaged over batch elements and spatial positions jointly [1]. At inference time there is no minibatch to normalize against (and predictions must not depend on which examples happen to share a batch), so implementations freeze an exponential moving average of $m_h$ and $s_h$ collected during training, often called running mean and running variance [3]. Forgetting to switch a module from training mode to evaluation mode is one of the most common deployment bugs: the model produces batch-dependent, often wrong, logits on single examples.

BatchNorm has four documented effects [1][3]. First, it makes the network invariant to rescaling the incoming weights and biases of each unit, because doubling the pre-activation doubles $s_h$ and cancels in Equation 5; this creates a family of equivalent weights, which is redundant but harmless. Second, it stabilizes forward propagation in residual nets by turning exponential variance growth into linear growth. Third, it smooths the loss landscape and permits larger learning rates; Ioffe and Szegedy's original "internal covariate shift" explanation has been challenged because artificially injecting covariate shift does not harm BatchNorm networks as much as the hypothesis predicts, while loss-surface smoothness correlates consistently with the benefit [1][3]. Fourth, batch statistics inject noise because each example is normalized using its batch peers, providing a mild regularization effect; this is why very large batches can reduce the regularization benefit, and Ghost BatchNorm deliberately computes statistics on a subset of a large batch [1].

> [!warning] Technical rigor note
> UDL Section 11.4 describes BatchNorm computing statistics over the whole training dataset at test time; in practice implementations update running estimates with momentum during training and use those frozen buffers at evaluation time. UDL also notes that BatchNorm can cause gradients in ReLU networks to scale by roughly $\sqrt{\pi/(\pi-1)}\approx 1.21$ per layer in the backward pass, so it is not a pure gradient cure; in residual networks the forward stabilization outweighs this backward inflation.

### 4.1 Why not BatchNorm everywhere?

BatchNorm ties an example's normalization to the other examples in its batch. This is a problem in three settings: small batches make $m_h$ and $s_h$ noisy; variable-length sequences in recurrent networks require storing statistics per time step; and distributed training with model parallelism may not expose a full batch on each device [1]. BatchNorm also behaves differently at train and test time, which complicates export to inference graphs. These constraints motivated normalization layers that compute statistics per example instead of per batch.

## 5. LayerNorm, RMSNorm, GroupNorm, and QK-Norm

**Layer Normalization** computes mean and variance for each example separately over all channels and spatial positions of a layer, then applies a per-channel learned scale and offset [4]:

$$\mu_i = \frac{1}{D}\sum_{d=1}^{D} h_{i,d}, \qquad \sigma_i^2 = \frac{1}{D}\sum_{d=1}^{D}(h_{i,d}-\mu_i)^2, \qquad \hat h_{i,d} = \gamma_d\,\frac{h_{i,d}-\mu_i}{\sqrt{\sigma_i^2+\epsilon}} + \delta_d \tag{6}$$

- $i$ — example index; $d$ — channel index within the example;
- $\mu_i,\sigma_i^2$ — per-example mean and variance across channels (and spatial positions in convolutional layers);
- $\gamma_d,\delta_d$ — per-channel learned scale and offset;
- no batch dependence, so training and inference semantics are identical and the layer works for batch size one and variable-length sequences.

**RMSNorm** drops the mean centering and normalizes only by the root mean square [5]:

$$\operatorname{RMS}(h_i) = \sqrt{\frac{1}{D}\sum_{d=1}^{D} h_{i,d}^2}, \qquad \hat h_{i,d} = \gamma_d\,\frac{h_{i,d}}{\operatorname{RMS}(h_i)+\epsilon} \tag{7}$$

- $\operatorname{RMS}(h_i)$ — root mean square of the example's activations;
- $\gamma_d$ — learned per-channel scale; the bias is often omitted because the following linear projection can absorb a constant shift;
- removing the mean removes one reduction pass and one subtraction per element, saving compute and memory bandwidth while retaining most of LayerNorm's stabilization benefit in transformer language models [5].

**GroupNorm** partitions channels into $G$ groups and computes mean and variance within each group for each example, giving a tunable interpolation between LayerNorm ($G=1$), InstanceNorm ($G=C$), and channel-wise statistics useful at small batch sizes [1]. **InstanceNorm** normalizes each channel across spatial positions alone; **GhostNorm** uses a subset of the batch to add noise; **Batch Renormalization** corrects batch statistics with running averages when batches are small [1].

In transformer attention, **QK-Norm** applies LayerNorm or RMSNorm to the query and key projections before computing $QK^\top/\sqrt{d_k}$. Because attention logits are inner products of vectors whose norms grow with training, normalizing $Q$ and $K$ bounds the logit temperature and prevents attention entropy collapse at high learning rates; this is a practical modern extension not covered in the 2023 edition of UDL but consistent with the normalization taxonomy above.

| Normalization | Statistics computed over | Train vs eval difference | Parameters per layer | Best fit |
| --- | --- | --- | --- | --- |
| BatchNorm [3] | Batch and spatial positions per channel | Yes: batch stats vs running stats | $2C$ | CNNs, large batches, vision |
| LayerNorm [4] | Channels per example (and spatial positions) | No | $2D$ | Transformers, sequence models, batch-size one |
| RMSNorm [5] | Root mean square over channels per example | No | $D$ (scale only) | Modern LLMs, speed-sensitive inference |
| GroupNorm [1] | Channels within each group per example | No | $2C$ | Small-batch vision, detection, segmentation |
| InstanceNorm [1] | Spatial positions per channel per example | No | $2C$ | Style transfer, image generation |

*Table 1: Normalization layers compared by the axis of statistics, inference behavior, parameter cost, and typical architecture.*

| Variant | Formula / placement | Primary benefit | Main cost or risk |
| --- | --- | --- | --- |
| Post-LN (original Transformer) | $h_{l+1}=\mathrm{LN}(h_l + f_l[h_l])$ | Strong final normalization, stable output head | Gradients near input layers can require warmup at depth |
| Pre-LN | $h_{l+1}=h_l + f_l[\mathrm{LN}(h_l)]$ | Clean identity path, stable training without long warmup | Residual stream variance grows with depth; final LN needed |
| Post-LN after residual sum | $h_{l+1}=\mathrm{LN}(h_l + f_l[h_l])$ | Normalizes combined activation every block | Normalization sits on identity path, weakens highway |
| Pre-activation ResNet v2 | $\mathrm{conv}\circ\mathrm{ReLU}\circ\mathrm{BN}$ inside branch [1][2] | Branch ends linearly, skip stays clean | Extra BN/ReLU at start of network |

*Table 2: Normalization placement in residual and transformer blocks. The operator order changes whether the identity path passes through normalization.*

> [!question]- Think first: Why does a transformer typically apply `LayerNorm` before the attention and MLP sublayers (pre-LN) instead of after the residual addition, and why does it still need a final normalization before the output head?
> **Solution:** Pre-LN keeps the residual stream as an unnormalized sum so gradients reach early tokens through an identity path without repeatedly differentiating through normalization Jacobians, which stabilizes deep stacks. The price is that residual-stream magnitude accumulates over $L$ blocks, so a final LayerNorm is placed before the language-model head to keep logits at a predictable scale.

### 5.1 Pre-LN versus Post-LN and branch scaling

The original transformer applied normalization after each residual addition (Post-LN), which works for moderate depth but requires learning-rate warmup and can diverge for very deep stacks [1]. Pre-LN moves normalization inside the residual branch, leaving the skip path untouched; this is the structural analogue of the pre-activation ResNet block and is the default in modern large language models. A residual stream with pre-LN grows in variance roughly linearly with depth, which is benign compared to exponential growth, but it means that rescaling initialization or adding a final normalization layer remains necessary. Branch scaling methods such as FixUp or SkipInit instead make the residual branch start near zero by initializing its last layer to zero or scaling it by $1/\sqrt{K}$; they avoid batch statistics but often lose the regularization that BatchNorm noise provides [1].

> [!question]- Think first: You train a ResNet-50 with BatchNorm and observe that validation accuracy collapses only when evaluating with batch size one, while training accuracy is high. What is the most likely bug, and what should you check?
> **Solution:** The model is still in training mode and normalizing single examples with noisy per-batch statistics instead of frozen running statistics, or the running statistics were never updated because the forward pass was wrapped in `torch.no_grad()` and the module was not updated correctly. Call `model.eval()` before validation and verify that BatchNorm running mean and variance are finite and non-zero.

## 6. Residual topologies: ResNet, DenseNet, U-Net, and hourglass

The residual block is a pattern rather than a single architecture. In ResNet, the basic block applies BatchNorm, ReLU, $3\times3$ convolution twice and adds the result to the input; the bottleneck block uses $1\times1$ convolution to reduce channels, a $3\times3$ convolution at reduced width, and a $1\times1$ convolution to restore channels, integrating a $3\times3$ spatial region with far fewer parameters [1]. When spatial resolution decreases by stride two or channel count changes, the skip path uses a projection (a $1\times1$ convolution with matching stride) or zero-padded channels so that shapes align before addition [1][2]. ResNet-200 with bottleneck blocks reached a 4.8% top-five error on ImageNet and was one of the first models to surpass human top-five accuracy [1].

**DenseNet** replaces addition with concatenation: the input to layer $l$ is the concatenation of all earlier feature maps in the current resolution block, so every earlier layer has a direct path to the loss gradient [1]. Channels grow linearly with depth, which limits the number of layers unless a $1\times1$ bottleneck convolution reduces channels before each $3\times3$ convolution. Concatenation cannot continue across a downsampling operation because spatial sizes differ, so each resolution stage starts a new dense block [1]. DenseNet reuses features more flexibly than ResNet and is competitive at matched parameter count.

**U-Net** is an encoder-decoder hourglass for dense prediction such as semantic segmentation [1]. The encoder repeatedly downsamples to grow the receptive field and integrate global context; the decoder upsamples with transposed convolutions back to input resolution. Skip connections copy (concatenate) the encoder feature map at each scale to the decoder feature map at the same scale, supplying high-resolution detail that the bottleneck would otherwise have to memorize [1]. The original U-Net cropped encoder maps before concatenation because valid convolutions shrank spatial size; modern implementations pad convolutions instead. The network is fully convolutional and can therefore run on images of arbitrary size after training; U-Nets are now a standard backbone in diffusion models. **Hourglass** networks apply the same encoder-decoder idea with additional convolutions inside skip links and add rather than concatenate, and stacking several hourglasses alternates local and global reasoning for pose estimation [1].

> [!note] Formal definition — Skip connection topology
> An **additive skip** computes $h_{l+1}=h_l+g[h_l]$ and requires matching shapes, preserving channel width and encouraging the branch to learn a residual correction. A **concatenative skip** computes $h_{l+1}=[h_l;\,g[h_l]]$ and increases channel width, giving every later layer direct access to earlier features. Projection shortcuts apply a learned linear map $W_s h_l$ when shapes differ.

## 7. Runnable variance and normalization experiment

The following NumPy/PyTorch script reproduces the core claim of Section 3: unnormalized residual blocks double activation variance per block under He-scaled weights, a $1/\sqrt{2}$ branch scaling keeps variance constant, and pre-normalizing each block yields linear growth.

```python
import torch
import torch.nn as nn

torch.manual_seed(0)
D = 256
B = 512
L = 12

def run(mode):
    x = torch.randn(B, D)
    for _ in range(L):
        if mode == "batchnorm":
            x = nn.functional.batch_norm(x, None, None, training=True)
        # He-scaled linear + ReLU branch
        w = torch.randn(D, D) * (2.0 / D) ** 0.5
        branch = torch.relu(x @ w)
        if mode == "scaled":
            branch = branch * (1.0 / 2 ** 0.5)
        x = x + branch
    return x.var(dim=0).mean().item()

for mode in ("plain_residual", "scaled", "batchnorm"):
    var = run(mode)
    print(f"{mode:14s} final variance = {var:.3e}")

# PyTorch BatchNorm train/eval semantics
bn = nn.BatchNorm1d(4)
batch = torch.randn(8, 4) * 3 + 5
train_out = bn(batch)
print("train mean/std per channel:",
      train_out.mean(0).round(decimals=2).tolist(),
      train_out.std(0, unbiased=False).round(decimals=2).tolist())
print("running_mean after one batch:", bn.running_mean.round(decimals=2).tolist())
bn.eval()
print("eval on one example uses running stats:",
      bn(batch[:1]).detach().round(decimals=2).tolist())
```

With $D=256$ and $L=12$ the plain residual variance grows roughly as $2^{12}\approx 4096$ times the initial variance, the $\sqrt{1/2}$ branch scaling holds it near constant, and BatchNorm grows it linearly. The printed BatchNorm outputs confirm that training normalizes using current-batch statistics (mean near zero, standard deviation near one before affine parameters) while evaluation uses the stored running mean and variance.

```mermaid
flowchart LR
    T["Training forward pass"] --> S["Compute batch mean m_h and std s_h"]
    S --> N["Normalize: (h - m_h)/(s_h + eps)"]
    N --> A["Affine: gamma * h_hat + delta"]
    A --> U["Update running_mean and running_var buffers"]
    E["Evaluation forward pass"] --> R["Use frozen running_mean and running_var"]
    R --> N2["Normalize with frozen stats"]
    N2 --> A2["Apply same learned gamma and delta"]
```

*Figure 3: BatchNorm training versus evaluation data flow. Only the source of the normalizing statistics differs; the learned affine parameters are shared.*

### 7.1 Practical checklist

- Initialize ReLU residual branches with He scaling and zero biases; initialize the last layer of each residual branch to zero if you want an identity at step zero.
- Place BatchNorm before activation in convolutional residual blocks, and switch `model.eval()` for validation, export, and single-example inference.
- Prefer LayerNorm or RMSNorm when batch size is small, sequences vary in length, or train/eval behavior must be identical.
- Use a final normalization before the output head in deep pre-LN networks, and consider QK-Norm when attention logits grow unstable.
- Do not add a ReLU at the end of a residual branch; end it with a linear or convolution layer so the branch can subtract as well as add [1].

**Bad:**

```python
# Plain 60-layer stack: training loss stalls near initialization
blocks = [nn.Linear(512, 512), nn.ReLU()] * 30   # no skip, no norm
```

**Good:**

```python
class ResidualBlock(nn.Module):
    def __init__(self, dim):
        super().__init__()
        self.norm = nn.LayerNorm(dim)
        self.fc1 = nn.Linear(dim, dim)
        self.fc2 = nn.Linear(dim, dim)
        nn.init.zeros_(self.fc2.weight)          # identity at init
        nn.init.zeros_(self.fc2.bias)

    def forward(self, x):
        return x + self.fc2(torch.relu(self.fc1(self.norm(x))))
```

**Good:** the residual branch is pre-normalized, ends with a linear layer, and starts at zero so the initial network computes the identity while gradients flow through the skip and the branch.

## Key takeaways

- Plain deep networks suffer shattered gradients: the long product of layer Jacobians decorrelates nearby gradients and degrades training error, not only test error [1].
- Residual connections produce $2^K$ paths and a derivative that always contains an identity term, keeping gradients coupled to early layers and smoothing the loss surface [1][2].
- Unnormalized residual sums double activation variance per block, $2^L$ growth, because identity and branch are approximately uncorrelated at initialization [1].
- BatchNorm normalizes per channel using batch and spatial statistics during training and frozen running statistics at inference, adding learned scale and offset per channel [3].
- LayerNorm normalizes per example across channels, RMSNorm drops mean centering to save compute, and GroupNorm/InstanceNorm interpolate between channel and spatial statistics [4][5].
- Pre-activation residual blocks and pre-LN transformer blocks keep the skip path free of normalization; modern stacks add final normalization and sometimes QK-Norm.
- DenseNet replaces additive skips with concatenation, while U-Net and hourglass networks use cross-scale skips for dense prediction and pose estimation [1].
- The variance experiment reproduces exponential growth, constant scaling, and linear BatchNorm growth in a few seconds on CPU.

## Chapter exam

Pass bar: reproduce the derivations and script outputs for this chapter with notes and AI closed, then complete the [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]] Day 13 solo pass check.

### Question 1

A 32-block plain ReLU network has loss that does not decrease after initialization even on a tiny training set. Its input-output gradient autocorrelation drops to near zero within a small input perturbation. Name the phenomenon and explain why adding a skip connection changes the derivative structure.

> [!success]- Show solution
> **Answer:** The phenomenon is shattered gradients. Without skips, $\partial y/\partial f_1$ is a single product of 32 layer Jacobians that are re-evaluated at displaced operating points after each update. With residual skips, the derivative becomes a sum over $2^K$ paths that includes the identity Jacobian $I$ and many short chains, so gradient magnitude and direction remain dominated by well-behaved terms.
>
> **Why:** The identity path bypasses the deep product entirely; it acts as an additive gradient highway rather than merely adding parameters.

### Question 2

Derive the number of residual paths of each length for $K=3$ blocks and verify the total equals $2^3$. Then explain why Veit et al. observed that deleting a single block in a trained ResNet only modestly degrades accuracy.

> [!success]- Show solution
> **Answer:** Path counts follow the binomial coefficients: length 0 there is 1 path, length 1 there are 3, length 2 there are 3, length 3 there is 1, and $1+3+3+1=8=2^3$. Deleting a block removes only paths through that block, leaving many other paths active; in a purely sequential network deleting one layer breaks every path.
>
> **Why:** The unraveled network is an ensemble of sub-networks of varying depth, so redundancy is structural rather than incidental.

### Question 3

Compute the expected variance at block 80 for an unnormalized residual network initialized with He weights and unit input variance, and state whether the result fits in float32 (maximum finite value $\approx 3.4\times10^{38}$).

> [!success]- Show solution
> **Answer:** Variance approximately $2^{80}\approx 1.2\times10^{24}$, which is far below float32 overflow, but the standard deviation is about $1.1\times10^{12}$ and gradients accumulate similarly; for 128 blocks variance is about $3.4\times10^{38}$ and float32 overflows.
>
> **Why:** Variance doubles per block, so overflow scales exponentially with depth; BatchNorm or branch scaling turns the exponent into a linear factor.

### Question 4

A BatchNorm-based classifier is exported to a mobile runtime and gives random predictions on single images but 90% accuracy on batches of 128. List two concrete causes and the fix.

> [!success]- Show solution
> **Answer:** The runtime is applying training-mode normalization using single-example statistics instead of the frozen running mean and variance, or the running statistics were never initialized/updated (for example, the model was never switched to train mode or the forward pass bypassed BatchNorm state updates). The fix is to fold or export the running statistics and invoke evaluation mode, then verify outputs match the training-framework evaluation outputs on one example.
>
> **Why:** BatchNorm's train and inference graphs compute different statistics; single-example batch statistics are degenerate (zero variance without $\epsilon$ handling).

### Question 5

Compare LayerNorm and RMSNorm on an input $h=[3, -1, 1, -3]$ with scale $\gamma=1$ and $\epsilon=0$. Compute both normalized outputs and state which terms differ.

> [!success]- Show solution
> **Answer:** LayerNorm has mean zero and variance $(9+1+1+9)/4=5$, so output is $h/\sqrt{5}\approx[1.342,-0.447,0.447,-1.342]$. RMSNorm normalizes by $\sqrt{(9+1+1+9)/4}=\sqrt{5}$ and does not subtract the mean, giving the same values here because the mean is zero. For a shifted vector like $[4,0,2,-2]$ the mean is 1 and LayerNorm subtracts it whereas RMSNorm does not.
>
> **Why:** RMSNorm removes only the mean-centering step; when the vector is already zero-mean the two agree, otherwise their outputs differ by a constant shift scaled by the RMS.

### Question 6

A team replaces a ResNet block's final $3\times3$ convolution plus ReLU with BatchNorm plus ReLU placed after the residual addition (Post-LN style). Explain one benefit and one risk of moving normalization onto the skip path.

> [!success]- Show solution
> **Answer:** Post-LN normalizes the combined activation each block, keeping the residual stream at bounded variance and improving stability of the output magnitude; the risk is that the identity highway now passes through a nonlinear normalization Jacobian, which weakens direct gradient flow to early layers and can require learning-rate warmup in deep stacks.
>
> **Why:** Pre-LN leaves the skip path as an exact identity, while Post-LN normalizes the sum after addition; the trade-off is gradient highway purity versus bounded residual-stream variance.

### Question 7

Design a normalization scheme for a transformer that must train with micro-batches of size one, support variable-length sequences, and run fast at inference. Justify the choices using statistics axes and costs.

> [!success]- Show solution
> **Answer:** Use RMSNorm or LayerNorm rather than BatchNorm because both compute per-example statistics over channels and therefore give identical behavior at batch size one and variable sequence steps; RMSNorm saves the mean reduction pass and has one scale parameter per channel. Apply it pre-norm inside attention and MLP branches, keep a final normalization before the head, and consider QK-Norm on queries and keys to bound attention-logit scale.
>
> **Why:** BatchNorm's per-batch statistics fail at micro-batch one and differ between train and evaluation, whereas per-example normalization is batch-independent and sequence-length agnostic.

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning*, Chapter 11 "Residual networks". MIT Press. ISBN 978-0-262-04864-4. Primary book chapter deriving residual connections, shattered gradients, BatchNorm, ResNet, DenseNet, and U-Net.

[2] He, K., Zhang, X., Ren, S., & Sun, J. (2015). *Deep Residual Learning for Image Recognition.* arXiv:1512.03385. https://arxiv.org/abs/1512.03385 — Introduces residual skip connections and 152-layer ResNet.

[3] Ioffe, S., & Szegedy, C. (2015). *Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift.* arXiv:1502.03167. https://arxiv.org/abs/1502.03167 — Introduces BatchNorm with learned scale and offset and training/inference statistics.

[4] Ba, J. L., Kiros, J. R., & Hinton, G. E. (2016). *Layer Normalization.* arXiv:1607.06450. https://arxiv.org/abs/1607.06450 — Introduces per-example channel normalization for recurrent and feedforward models.

[5] Zhang, B., & Sennrich, R. (2019). *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — Introduces RMSNorm, removing mean centering from LayerNorm.

[6] He, K., Zhang, X., Ren, S., & Sun, J. (2015). *Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification.* arXiv:1502.01852. https://arxiv.org/abs/1502.01852 — Derives He initialization with variance $2/D_h$ for ReLU networks.

[7] Glorot, X., & Bengio, Y. (2010). *Understanding the difficulty of training deep feedforward neural networks.* AISTATS 2010, PMLR 9, 249–256 — Establishes variance-preserving initialization baselines.

**Next chapter:** Continue to [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|01 — Generative models: GANs and normalizing flows]] to see how the same invertibility and normalization machinery powers generative modeling.
