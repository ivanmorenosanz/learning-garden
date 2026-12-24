---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapters 10–11"
  - "He et al. (2015) — Deep Residual Learning for Image Recognition"
  - "Ioffe & Szegedy (2015) — Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift"
  - "Ba et al. (2016) — Layer Normalization"
  - "Zhang & Sennrich (2019) — Root Mean Square Layer Normalization"
  - "LeCun et al. (1998) — Gradient-Based Learning Applied to Document Recognition"
  - "Krizhevsky et al. (2012) — ImageNet Classification with Deep Convolutional Neural Networks"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs|CNNs, ResNets, normalization, and GNNs]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization|01 — Performance, double descent, and regularization]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - cnn
  - resnet
  - normalization
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Convolutional and residual networks

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 2 — Generalization and modern architectures|02 — Generalization and modern architectures]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization|01 — Performance, double descent, and regularization]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|03 — Transformers and self-attention]]

> [!abstract] Abstract
> Images are high-dimensional, spatially correlated, and statistically stationary under translations, so fully connected networks waste parameters and fail to exploit these properties [1]. Convolutional layers share a small kernel across spatial positions, giving exact translation equivariance, increasing receptive fields with depth, and inducing a strong architectural inductive bias that dramatically improves generalization on grid-structured data [1]. Deeper stacks expose two new problems—shattered gradients and exploding activation variance through residual sums—which residual connections and normalization layers solve [1][2]. This chapter derives convolution mechanics and arithmetic, traces LeNet, AlexNet, VGG, and U-Net, and compares BatchNorm, LayerNorm, and RMSNorm in terms of their statistics, cost, and place in modern architectures [2][3][4][5].

**In one sentence:** Convolutions encode translation equivariance and local connectivity through shared kernels, while residual connections and normalization make very deep convolutional stacks trainable by providing short gradient paths and rescaling activations.

**If you remember only one thing:** Architectural structure is a prior: weight sharing in convolution restricts the hypothesis space to translation-equivariant functions, and skip connections turn a deep network into an ensemble of shorter paths whose direct identity term keeps gradients and forward variance controllable.

> [!info] New to convolutional and residual networks?
> A fully connected image classifier learns a separate weight for every pixel-to-neuron connection, like learning a different rule for spotting a cat at every coordinate of a photograph. A convolution instead uses one small stencil (for example a 3×3 pattern detector) slid across the whole image, so a cat's whisker detector works in any corner. Residual connections then act like shortcuts or express lanes in a very tall building: instead of forcing every signal to climb every staircase, there is a direct elevator from each floor to the next, so information and gradients can bypass difficult floors when needed. Normalization keeps every floor's signal at a predictable scale so the building does not blow up.

```mermaid
flowchart LR
    Img["Input image H x W x C"] --> Conv1["Conv 3x3 + ReLU: translation equivariant"]
    Conv1 --> Pool["Downsample: stride 2 or pooling"]
    Pool --> Block["Residual block: x + f(x)"]
    Block --> Norm["BatchNorm / LayerNorm / RMSNorm"]
    Norm --> Head["Global pooling or FC -> logits"]
    Enc["Encoder path"] --> Skip["Skip connection: concatenate or add features"]
    Skip --> Dec["Decoder path: transposed conv + U-Net skip"]
```

*Figure 1: The convolutional design space. Shared local kernels are stacked with downsampling to grow receptive fields; residual blocks add a skip path; decoder architectures reuse encoder features through skip connections.*

## 1. Translation equivariance and invariance

A function $f$ is **invariant** to a transformation $t$ when $f(t[\mathbf{x}]) = f(\mathbf{x})$, and **equivariant** (or covariant) when $f(t[\mathbf{x}]) = t(f[\mathbf{x}])$ [1].

- $\mathbf{x}$: input image or feature map.
- $t[\cdot]$: a geometric transformation such as a horizontal shift.
- Image classification wants invariance because a shifted tree is still a tree; per-pixel semantic segmentation wants equivariance because shifting the input should shift the predicted mask identically.

Convolution layers are exactly equivariant to translation (ignoring boundary effects), and pooling layers induce partial invariance to small shifts [1].

> [!note] Formal definition — Discrete 1D convolution
> For input vector $\mathbf{x}$ and kernel $\boldsymbol{\omega} = [\omega_1, \omega_2, \omega_3]^\top$ of size $K=3$ with stride one and dilation one, the output at position $i$ is
>
> $$z_i = \sum_{j=1}^{K}\omega_j\, x_{i+j-2} = \omega_1 x_{i-1} + \omega_2 x_i + \omega_3 x_{i+1},$$
>
> with out-of-range inputs zero-padded.
>
> - $z_i$: output pre-activation at position $i$.
> - $\omega_j$: shared kernel weight for the $j$-th tap; the same weights are used at every position.
> - Strictly this operation is cross-correlation; deep learning libraries call it convolution.

## 2. Arithmetic of convolutional layers

The kernel size $K$, stride $s$, dilation $d$, and padding determine the output length, parameter count, and receptive field. A dilated kernel of nominal size $K$ with dilation rate $d$ samples only every $d$-th input and has effective span $(K-1)d + 1$ using only $K$ weights [1].

For a 2D convolution with $C_i$ input channels, $C_o$ output channels, and kernel $K\times K$, the parameter count is $C_i C_o K^2$ weights plus $C_o$ biases. A fully connected layer mapping $HW C_i$ inputs to $HW C_o$ outputs would need $H^2W^2 C_i C_o$ weights; a 3×3 convolution on a $224\times224\times3$ image with 64 output channels needs $3\cdot64\cdot9 + 64 = 1{,}792$ parameters instead of millions.

> [!warning] Production / technical rigor note
> The book's convolution notation $\omega$ assumes a single shared kernel per output channel across all input channels as a full $C_i\times K\times K$ tensor. Depthwise separable convolutions factor this into per-channel spatial filters followed by $1\times1$ channel mixing, reducing cost from $K^2 C_i C_o$ to $K^2 C_i + C_i C_o$; modern mobile backbones rely on this factorisation and it changes the inductive bias slightly.

### 2.1 Receptive fields

The receptive field of a hidden unit is the region of the original input that influences it. With kernel size three and stride one, each layer adds two positions to the receptive field: layer 1 has length 3, layer 2 length 5, layer 3 length 7, and so on [1]. Strided or dilated convolutions grow the receptive field faster; a stack of $L$ layers with kernel $K$, stride one, and dilation one has receptive field $1 + L(K-1)$.

> [!question]- Think first: A 1D network has three layers: kernel 5/stride 2, kernel 3/stride 1, kernel 5/stride 1/dilation 2. What are the receptive field and output sizes for a length-64 zero-padded input?
> **Solution:** Track receptive field $r$ and cumulative stride (jump) $j$. Layer 1: output length 32 (padding keeps size at $64/2$), $r_1=5$, $j_1=2$. Layer 2 kernel 3 stride 1: output 32, $r_2 = r_1 + (3-1)j_1 = 5+2\cdot2 = 9$, jump stays 2. Layer 3 kernel 5 dilation 2 has effective kernel width $(5-1)\cdot2+1 = 9$: output 32, $r_3 = r_2 + (9-1)j_2 = 9 + 8\cdot2 = 25$. The final receptive field is 25 input positions. Tracking stride and dilation through the recursive jump formula is essential; naive kernel-sum arithmetic undercounts.

### 2.2 Downsampling, upsampling, and 1×1 convolutions

Downsampling by factor two uses stride-two convolutions, max pooling (maximum over each 2×2 window), or mean pooling [1]. Upsampling uses nearest-neighbor duplication, max unpooling (placing values back at argmax positions), bilinear interpolation, or transposed convolution, whose weight matrix is the transpose of a strided convolution matrix [1]. A $1\times1$ convolution applies a per-position fully connected layer across channels, changing channel count without spatial pooling [1].

## 3. Classic convolutional architectures

**LeNet** (LeCun et al., 1998) established the template of convolutional layers followed by pooling and fully connected layers for handwritten digit recognition, using sigmoid activations and average pooling [1][6].

**AlexNet** (Krizhevsky et al., 2012) won ImageNet 2012 with eight hidden layers: five convolutional layers using ReLU, max pooling, dropout in the fully connected layers, data augmentation, SGD with momentum, and weight decay. It cut top-5 error to 16.4% from prior non-deep methods and contained about 60 million parameters, mostly in the fully connected head [1][7].

**VGG** (Simonyan & Zisserman, 2014) scaled depth to 19 hidden layers and 144 million parameters by stacking small $3\times3$ convolutions and max pooling, reducing top-5 error to 6.8% [1].

**Encoder–decoder / U-Net** semantic segmentation networks downsample to a bottleneck and upsample back to per-pixel class probabilities. U-Net adds skip connections that concatenate encoder feature maps to decoder features at the same scale; hourglass networks add residual processing on the skip branch and are used for pose-estimation heatmaps [1].

*Table 1: Layer families and their roles in convolutional networks [1].*

| Component | What it does | Typical setting | Trade-off |
|---|---|---|---|
| 1D/2D convolution | Weighted local sum, shared kernel | 3×3, padding "same" | Parameter-efficient, exact translation equivariance |
| Pooling / stride 2 | Downsamples spatial grid | 2×2 max pool or stride 2 | Larger receptive field, loses fine localization |
| 1×1 convolution | Mixes channels per position | Channel reduction or expansion | Cheap channel mixing, no spatial context |
| Transposed convolution | Upsamples feature map | Stride 2 decoder | Can create checkerboard artifacts |
| Skip connection | Adds or concatenates encoder features | U-Net, ResNet | Preserves high-resolution detail |

## 4. Shattered gradients and residual connections

Adding layers to a sequential network eventually hurts both training and test performance (for example, a 56-layer network underperforms a 20-layer network on CIFAR-10) [1][2]. One explanation is **shattered gradients**: in a deep stack, the derivative of the output with respect to an early layer is a long product of Jacobians evaluated at coupled locations, so a finite parameter step can produce an entirely different gradient. Empirically, nearby gradient directions decorrelate rapidly with depth [1].

Residual or skip connections define each layer as an additive update:

$$\mathbf{h}_{k+1} = \mathbf{h}_k + f_k(\mathbf{h}_k; \phi_k).$$

- $\mathbf{h}_k$: representation at block $k$.
- $f_k$: a small residual branch, typically two convolutions with normalization and activation.
- Unrolling four blocks yields the output as the input plus four smaller subnetworks and admits shorter paths; the Jacobian includes an identity term $I$ plus chains of varying lengths, so early layers receive direct gradients [1][2].

In residual blocks the typical order is normalization, activation, then linear/convolution (pre-activation), so the residual branch can add both positive and negative changes and the network starts with a plain linear layer to avoid clipping negative inputs at an initial ReLU [1].

> [!question]- Think first: Why does a residual connection not eliminate the need for careful initialization in an unscaled ResNet?
> **Solution:** With He initialization, the variance entering a residual branch is preserved, so adding the branch output back to its input roughly doubles each block's variance; across $L$ blocks variance grows exponentially. Without normalization or a $1/\sqrt{2}$ rescaling, activations and gradients can overflow or explode. Residual connections solve vanishing/short-path gradient flow, not forward variance growth.

## 5. BatchNorm, LayerNorm, and RMSNorm

**Batch normalization** standardizes each hidden unit using the mean and standard deviation computed over the batch (and spatial positions for convolutional channels), then applies learned scale $\gamma$ and offset $\delta$ [1][3]:

$$m_h = \frac{1}{|\mathcal{B}|}\sum_{i\in\mathcal{B}} h_i, \qquad s_h = \sqrt{\frac{1}{|\mathcal{B}|}\sum_{i\in\mathcal{B}}(h_i - m_h)^2}, \qquad \hat{h}_i = \gamma\,\frac{h_i - m_h}{s_h + \epsilon} + \delta.$$

- $\mathcal{B}$: mini-batch; $|\mathcal{B}|$: batch size.
- $m_h, s_h$: empirical batch mean and standard deviation for hidden unit $h$.
- $\gamma, \delta$: learned scale and shift per channel/unit (initialized to 1 and 0).
- $\epsilon$: small constant preventing division by zero.
- At inference, running statistics estimated over the training set are frozen.

BatchNorm stabilizes forward variance in ResNets (variance grows linearly instead of exponentially at initialization), smooths the loss surface, permits higher learning rates, and injects batch-dependent noise that regularizes [1][3]. Its original "internal covariate shift" explanation is contested; subsequent work attributes the benefit mainly to smoother loss landscape and scale invariance [1].

**Layer normalization** avoids batch dependence by computing statistics per example across channels and spatial positions, preserving a learned per-channel scale and offset; it works for variable-length sequences and small batches and is the standard in transformers [1][4]. **RMS normalization** drops the mean-centering and uses only the root-mean-square of the activations, reducing computation while retaining scale invariance [5]:

$$\hat{h}_i = \frac{h_i}{\sqrt{\frac{1}{D}\sum_{j=1}^{D} h_j^2 + \epsilon}}\,\gamma_i.$$

- $D$: number of features normalized per token/example.
- $\gamma_i$: learned per-feature scale (no bias in standard RMSNorm).
- No mean subtraction; this is cheaper and empirically competitive in large language models.

```python
import torch
import torch.nn as nn

class RMSNorm(nn.Module):
    def __init__(self, d: int, eps: float = 1e-6):
        super().__init__()
        self.weight = nn.Parameter(torch.ones(d))
        self.eps = eps

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x: (..., D)
        rms = torch.rsqrt(x.pow(2).mean(dim=-1, keepdim=True) + self.eps)
        return x * rms * self.weight

class ResidualBlock(nn.Module):
    def __init__(self, channels: int):
        super().__init__()
        self.norm1 = nn.GroupNorm(8, channels)
        self.conv1 = nn.Conv2d(channels, channels, 3, padding=1)
        self.norm2 = nn.GroupNorm(8, channels)
        self.conv2 = nn.Conv2d(channels, channels, 3, padding=1)

    def forward(self, x):
        h = self.conv1(torch.relu(self.norm1(x)))
        h = self.conv2(torch.relu(self.norm2(h)))
        return x + h  # identity path keeps gradients and variance controllable

x = torch.randn(4, 32, 16, 16)
block = ResidualBlock(32)
print(block(x).shape, RMSNorm(128)(torch.randn(4, 16, 128)).shape)
```

*Table 2: Normalization schemes compared [1][4][5].*

| Scheme | Statistics computed over | Batch dependency | Typical use | Notes |
|---|---|---|---|---|
| BatchNorm | Batch and spatial positions per channel | Yes | CNNs, ResNets | Needs running stats at inference; poor for small batches or variable length |
| LayerNorm | Channels and spatial positions per example | No | Transformers, RNNs | Standard for sequence models; mean-centering plus learned scale and offset |
| RMSNorm | Channels per example, second moment only | No | Modern LLMs (LLaMA-style) | Drops mean subtraction and bias; cheaper, scale-invariant |
| GroupNorm | Channel groups and spatial positions per example | No | Diffusion UNets, small-batch vision | Interpolates between LayerNorm and InstanceNorm |
| InstanceNorm | Spatial positions per channel per example | No | Style transfer | Removes per-instance contrast information |

> [!question]- Think first: Why is BatchNorm problematic for a transformer language model trained with sequence packing and variable-length batches?
> **Solution:** BatchNorm mixes statistics across examples, so a token's normalized value depends on unrelated sequences in the batch; padding and variable lengths corrupt those statistics, and autoregressive inference with batch size one has no meaningful batch statistics. LayerNorm and RMSNorm normalize each token independently across its feature dimension, so they are invariant to batch composition and work identically at inference.

## Key takeaways

- Convolution enforces translation equivariance by sharing kernels across positions, exacting a strong inductive bias that reduces parameters and improves sample efficiency on grid data.
- Output size, parameter count, and receptive field follow from kernel size, stride, dilation, padding, and input/output channels; track them explicitly when designing architectures.
- Downsampling grows receptive fields and upsampling restores spatial resolution; 1×1 convolutions mix channels; transposed convolutions are the transpose linear map of strided convolutions.
- Classic CNNs (LeNet, AlexNet, VGG) scale depth and data augmentation; U-Net adds encoder–decoder skip connections for dense prediction.
- Shattered gradients and exploding activation variance limit sequential depth; residual connections add identity paths that shorten gradient routes and smooth the loss surface.
- BatchNorm normalizes across the batch, LayerNorm across features per example, and RMSNorm uses only the RMS across features; transformers favor LayerNorm/RMSNorm because they are batch-independent and cheaper.

## Chapter exam

Pass bar: answer every question below from first principles; this exam aligns with the §5 solo pass standard in [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]].

### Question 1

A 2D convolution takes a $32\times32\times3$ RGB image with kernel $5\times5$, 16 output channels, stride 1, and zero-padding 2. Compute the output shape and the exact number of weights and biases.

> [!success]- Show solution
> **Answer:** Output spatial size is $32\times32$ (padding 2 with stride 1 preserves size for odd kernel 5), so output is $32\times32\times16$. Weights: $C_i \cdot C_o \cdot K^2 = 3 \cdot 16 \cdot 25 = 1{,}200$. Biases: $C_o = 16$. Total trainable parameters $= 1{,}216$.
>
> **Why:** Each output channel uses a distinct $3\times5\times5$ kernel over all input channels plus one bias. Parameter count is independent of spatial resolution.

### Question 2

Explain the difference between invariance and equivariance and give the appropriate requirement for (a) image classification and (b) semantic segmentation.

> [!success]- Show solution
> **Answer:** (a) Classification requires invariance: $f(t[\mathbf{x}]) = f(\mathbf{x})$, because the label does not change under translation. (b) Segmentation requires equivariance: $f(t[\mathbf{x}]) = t(f[\mathbf{x}])$, because the predicted pixel mask must shift with the input.
>
> **Why:** Classification discards spatial position; dense prediction preserves it. Convolution is equivariant by construction, while global pooling or a classifier head adds invariance.

### Question 3

Why does a 56-layer plain CNN underperform a 20-layer plain CNN on both training and test error, and how does a residual connection change the gradient structure?

> [!success]- Show solution
> **Answer:** The problem is optimization, not just capacity: deep plain stacks suffer shattered gradients and unstable forward dynamics, so training error is worse. A residual block computes $h_{k+1}=h_k+f_k(h_k)$, whose Jacobian contains an identity term $I$ plus shorter derivative chains; gradients reach early layers directly and the loss surface is smoother, so deeper residual networks train effectively.
>
> **Why:** The identity path prevents gradients from having to traverse a single long product of Jacobians; unrolling shows the network as a sum over paths of varying length, and shorter paths dominate learning.

### Question 4

With He initialization and ReLU, why does activation variance grow exponentially in a residual network without normalization? How does BatchNorm change the growth, and what side effect occurs at initialization?

> [!success]- Show solution
> **Answer:** Each residual branch preserves variance under He initialization, so adding the branch output back to its input roughly doubles the variance at each block, giving $2^L$ growth. Placing BatchNorm as the first step of each residual block keeps branch output variance at one, so total variance grows linearly with depth. At initialization the later blocks are dominated by the identity path, making the network effectively shallower at the start of training.
>
> **Why:** Uncorrelated additive branches sum variances. Linear growth avoids numerical overflow while allowing the network to learn deeper effective depth by increasing learned scales.

### Question 5

A model uses BatchNorm and is deployed with batch size 1. What fails, and how would LayerNorm or RMSNorm fix it?

> [!success]- Show solution
> **Answer:** BatchNorm's normalization statistics are computed from the batch; with batch size 1, mean and variance are degenerate (variance zero, relying on $\epsilon$) and differ from training-time running statistics, causing a train/test mismatch. LayerNorm computes mean and variance over features per example, independent of the batch, and RMSNorm uses the per-example feature RMS, so both behave consistently for batch size 1 and variable lengths.
>
> **Why:** Batch statistics inject cross-example coupling. Layer/RMS normalization are per-token or per-example operators, which are well-defined for any batch size and sequence length.

### Question 6

Compare standard vs. bottleneck residual blocks in parameter count for a $C \to C$ channel transformation with $3\times3$ convolutions, using a bottleneck width of $C/4$.

> [!success]- Show solution
> **Answer:** Standard block with two $3\times3$ convolutions uses $2 \cdot 9 C^2 = 18C^2$ weights (ignoring biases). Bottleneck uses $1\times1$ $C\to C/4$ ($C^2/4$), $3\times3$ at width $C/4$ ($9C^2/16$), and $1\times1$ $C/4\to C$ ($C^2/4$), totaling $(4/16+9/16+4/16)C^2 = 17C^2/16 \approx 1.06C^2$ weights, roughly 17× fewer at large $C$.
>
> **Why:** The $1\times1$ stages compress and restore channels, so the expensive $3\times3$ convolution operates on a much narrower representation while keeping the same $3\times3$ spatial receptive field.

### Question 7

You are training a U-Net for cell segmentation and the boundaries are blurry. Propose two architectural fixes and explain why they help.

> [!success]- Show solution
> **Answer:** (1) Ensure encoder-to-decoder skip connections concatenate high-resolution features at each scale (not just the bottleneck); (2) use transposed convolution or bilinear interpolation plus convolution carefully and consider GroupNorm to stabilize small-batch training. The skip connections restore spatial detail lost during downsampling, and smoother upsampling reduces checkerboard artifacts that blur boundaries.
>
> **Why:** Downsampling enlarges receptive fields at the cost of localization; U-Net skips recover that localization. Transposed convolution with stride two can produce non-uniform overlap patterns, so combining it with learned interpolation or careful kernel design improves boundary precision.

### Question 8

Derive why BatchNorm makes a network invariant to scaling an upstream weight matrix by a constant $c > 0$, and state one practical consequence for optimization.

> [!success]- Show solution
> **Answer:** Scaling weights by $c$ scales the pre-activation $h$ by $c$ (ignoring bias). The batch standard deviation $s_h$ also scales by $c$, and the numerator $h - m_h$ scales by $c$; their ratio is unchanged before the learned $\gamma,\delta$ transform. Thus parameters along that scaling direction produce identical outputs. Consequence: the loss landscape is flat along weight-scale directions, which allows larger learning rates and reduces sensitivity to weight initialization scale, though it creates parameter redundancy.
>
> **Why:** The normalization divides out the magnitude of the activation tensor, leaving only direction and learned scale; this scale invariance is a major source of BatchNorm's optimization benefit.

## References

[1] Simon J. D. Prince (2023/2026). *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4. Chapters 10–11 — convolutions, invariance/equivariance, receptive fields, classic architectures, residual networks, normalization.

[2] Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun (2015). *Deep Residual Learning for Image Recognition.* arXiv:1512.03385. https://arxiv.org/abs/1512.03385 — introduces residual connections and ResNet architectures.

[3] Sergey Ioffe and Christian Szegedy (2015). *Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift.* arXiv:1502.03167. https://arxiv.org/abs/1502.03167 — introduces BatchNorm and documents faster convergence and higher learning rates.

[4] Jimmy Lei Ba, Jamie Ryan Kiros, and Geoffrey E. Hinton (2016). *Layer Normalization.* arXiv:1607.06450. https://arxiv.org/abs/1607.06450 — introduces per-example feature normalization independent of batch size.

[5] Biao Zhang and Rico Sennrich (2019). *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — introduces RMSNorm, dropping mean centering while retaining scale invariance.

[6] Yann LeCun, Léon Bottou, Yoshua Bengio, and Patrick Haffner (1998). *Gradient-Based Learning Applied to Document Recognition.* Proceedings of the IEEE, 86(11), 2278–2324. DOI: 10.1109/5.726791 — LeNet and the convolutional document-recognition pipeline.

[7] Alex Krizhevsky, Ilya Sutskever, and Geoffrey E. Hinton (2012). *ImageNet Classification with Deep Convolutional Neural Networks.* NeurIPS 2012 — AlexNet, the breakthrough deep CNN for ImageNet.

**Next chapter:** [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|03 — Transformers and self-attention]]
