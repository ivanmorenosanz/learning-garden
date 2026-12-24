---
type: concept
domain: AI
level: foundations
status: consolidated
sources:
  - "Prince, S. J. D. (2023/2026). Understanding Deep Learning. MIT Press, chapters 10, 11, 13."
  - "LeCun, Y., Bottou, L., Bengio, Y., Haffner, P. (1998). Gradient-Based Learning Applied to Document Recognition. Proceedings of the IEEE, 86(11), 2278–2324."
  - "Krizhevsky, A., Sutskever, I., Hinton, G. E. (2012). ImageNet Classification with Deep Convolutional Neural Networks. NeurIPS 2012."
  - "He, K., Zhang, X., Ren, S., Sun, J. (2015). Deep Residual Learning for Image Recognition. arXiv:1512.03385."
  - "Ioffe, S., Szegedy, C. (2015). Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift. arXiv:1502.03167."
  - "Ba, J. L., Kiros, J. R., Hinton, G. E. (2016). Layer Normalization. arXiv:1607.06450."
  - "Zhang, B., Sennrich, R. (2019). Root Mean Square Layer Normalization. arXiv:1910.07467."
  - "Kipf, T. N., Welling, M. (2016). Semi-Supervised Classification with Graph Convolutional Networks. arXiv:1609.02907."
  - "Veličković, P., Cucurull, G., Casanova, A., Romero, A., Liò, P., Bengio, Y. (2017). Graph Attention Networks. arXiv:1710.10903."
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks|02 — Convolutional and residual networks]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/04_Graph_Neural_Networks|04 — Graph neural networks]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, distributions, Bayesian inference, and information theory]]"
tags:
  - ai
  - cnn
  - resnet
  - normalization
  - graph-neural-networks
  - atomic-concept
created: 2026-12-24
updated: 2026-12-24
---

# CNNs, ResNets, normalization, and GNNs

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning]] · Group: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Theme 2 — Generalization and modern architectures]]

> [!abstract] Abstract
> Convolutional and graph neural networks build **inductive bias** into the architecture by sharing parameters across locations or neighborhoods, while residual connections and normalization layers make very deep stacks trainable. Convolution exploits translation equivariance and local receptive fields to reduce parameters from millions to a few thousand kernels, as demonstrated by LeNet [1] and AlexNet [2]; residual connections add an identity skip path that preserves gradient flow through hundreds of layers [3]; and BatchNorm, LayerNorm, and RMSNorm standardize pre-activations to stabilize optimization, with different batch and sequence behavior [4][5][6]. Graph neural networks generalize the same message-passing principle to irregular relational data through neighborhood aggregation in GCN [7] and learned attention weights in GAT [8], at the cost of over-smoothing when depth grows. This note connects the mathematical definitions, practical implementation details, and failure modes of these four architectural pillars.

**In one sentence:** Convolution and message passing encode locality and weight sharing, residual connections preserve gradient highways, and normalization layers keep deep activation scales well-conditioned.

**If you remember only one thing:** Architecture is a prior: convolution says nearby pixels and shared local features matter, residual connections say the default transformation should be close to identity, and normalization says the optimization landscape improves when activations have controlled first and second moments.

> [!info] New to modern network architecture?
> Picture a team inspecting a large photograph. A convolutional layer is a small magnifying glass passed over every patch with the same rule; a residual connection is a shortcut memo passed around each meeting so information is never lost; normalization is recalibrating every instrument to the same scale before measuring; and a graph network is the same team passing notes only to immediate neighbors in a social network.

```mermaid
flowchart LR
    X["Input x"] --> C["Conv + bias"]
    C --> N["Normalization: BatchNorm / LayerNorm / RMSNorm"]
    N --> A["Activation: ReLU / GELU"]
    A --> C2["Conv block"]
    C2 --> P["Pooling / stride downsampling"]
    X --> S["Identity skip connection"]
    A --> S
    S --> Y["Residual output y = F(x) + x"]
    G["Graph nodes + edges"] --> M["Message passing / neighbor aggregation"]
    M --> GU["Node embeddings"]
```

*Figure 1: The two core architectural stacks. Left: a convolutional residual block with normalization and activation, where the skip connection adds the block's residual function $F(x)$ to the identity path. Right: graph message passing, which aggregates features from one-hop neighbors and updates each node embedding.*

## 1. Convolution, translation equivariance, and receptive fields

A two-dimensional convolution layer maps an input tensor $X \in \mathbb{R}^{C_{\text{in}} \times H \times W}$ to an output tensor of $C_{\text{out}}$ channels:
$$Y_{o,i,j} = b_o + \sum_{c=1}^{C_{\text{in}}} \sum_{u=-K}^{K} \sum_{v=-K}^{K} W_{o,c,u,v}\,X_{c,i+u,j+v}.$$
Legends: $W_{o,c,u,v}$ is the kernel weight for output channel $o$, input channel $c$, and spatial offset $(u, v)$; $K$ is the half-width so the kernel has size $(2K+1)^2$; $b_o$ is a per-channel bias. The same $W$ is applied at every spatial position, so the number of parameters is $C_{\text{out}} C_{\text{in}} (2K+1)^2$, independent of image resolution.

> [!note] Formal definition — equivariance and invariance
> A map $f$ is **equivariant** to a transformation $g$ if $f(g(x)) = g(f(x))$, and **invariant** if $f(g(x)) = f(x)$. Convolution with a kernel is equivariant to translations: shifting the input shifts the feature map by the same amount. Global pooling or strided downsampling followed by pooling approximates translation invariance, which is desirable for classification but not for localization tasks.

The receptive field of a unit is the set of input pixels that influence it. For a stack of $L$ convolutions each with kernel size $K_l$ and stride 1, the receptive field grows additively: $R_L = 1 + \sum_{l=1}^{L} (K_l - 1)$. With stride $s_l$, the recurrence is $R_l = R_{l-1} + (K_l - 1)\prod_{k=1}^{l-1} s_k$, so strided layers multiply the receptive field without extra parameters. This is why deep strided stacks reach a receptive field covering the whole image.

Pooling reduces spatial resolution and adds a small amount of translation tolerance. Max pooling $Y_{i,j} = \max_{(u,v) \in \mathcal{N}(i,j)} X_{u,v}$ over a $2 \times 2$ window with stride 2 halves each spatial dimension; average pooling smooths and is more common in modern backbones. Alias-free designs replace aggressive downsampling with anti-aliased filtering when small shifts must preserve predictions.

The parameter efficiency explains the historical leap. LeNet-5 used about 60,000 parameters to classify 32×32 digits [1]. AlexNet used roughly 60 million parameters and introduced ReLU, dropout, and GPU training to win ImageNet 2012 by a large margin [2]. He et al. showed that rectifier initialization (Kaiming initialization, $\mathrm{Var}(W) = 2/n_{\text{in}}$ for ReLU) is critical to prevent signal collapse in very deep rectified networks [9].

## 2. Residual connections and gradient highways

A residual block computes $y = F(x; \theta) + x$, where $F$ is usually two or three convolutions with normalization and activation and the skip path is the identity (or a $1 \times 1$ convolution if channel counts change). For a stack of $L$ residual blocks with $y_l = x_l + F_l(x_l)$ and $x_{l+1} = y_l$, unrolling gives
$$x_L = x_0 + \sum_{l=0}^{L-1} F_l(x_l).$$
This additive structure has two consequences. First, forward features are a sum of all intermediate residuals, so no block must carry the entire representation. Second, backpropagating a loss $\mathcal{L}$ gives
$$\frac{\partial \mathcal{L}}{\partial x_0} = \frac{\partial \mathcal{L}}{\partial x_L}\left(1 + \frac{\partial}{\partial x_0}\sum_{l=0}^{L-1} F_l(x_l)\right),$$
so the gradient contains an identity term $\partial \mathcal{L}/\partial x_L$ that bypasses every intermediate Jacobian. This term mitigates the vanishing-gradient problem that degrades plain deep stacks [3].

The vanishing-gradient intuition in a plain network is simple: if each layer's Jacobian has spectral norm below 1, then the product $\prod_{l=1}^{L} \partial x_{l+1}/\partial x_l$ decays exponentially in $L$. Residual connections add a constant path around the product, making the effective Jacobian a product of terms $(I + J_l)$ whose norm can stay near 1 even when each $J_l$ is small.

Practically, pre-activation residual blocks, $y = x + F(\mathrm{Norm}(x))$, outperform post-activation blocks in very deep networks because the identity path remains completely unobstructed by normalization or nonlinearity. When a downsample changes shape, the skip becomes a $1 \times 1$ convolution with stride 2, or the feature map is padded with zeros. A common failure mode is forgetting to match dimensions and relying on a hidden broadcast error, which either crashes or silently replicates channels.

> [!question]- Think first: If a residual block learns $F(x) \approx 0$, what function does the network represent, and why is that easier to optimize than a plain stack?
> **Solution:** The block approaches the identity map, so adding depth cannot make the training loss worse in principle. A plain stack would need every layer to learn an identity transform through nonlinearities, which is difficult; the residual parameterization makes identity the default around initialization when weights are small.

## 3. Normalization layers: BatchNorm, LayerNorm, RMSNorm

Normalization layers standardize intermediate activations using statistics computed over a chosen set of axes, then apply a learnable affine transform. For activations $x$ and a set $S$ of elements over which statistics are aggregated:
$$\hat{x} = \frac{x - \mu_S}{\sqrt{\sigma_S^2 + \epsilon}}, \qquad y = \gamma \hat{x} + \beta,$$
where $\mu_S$ and $\sigma_S^2$ are the mean and variance over $S$, $\epsilon$ prevents division by zero, and $\gamma, \beta$ are learned per-feature scale and shift.

**BatchNorm** computes statistics across the batch and spatial dimensions for each channel [4]. For input $x_{n,c,h,w}$ with batch size $N$ and spatial size $H \times W$, it normalizes over the $N \times H \times W$ elements per channel:
$$\mu_c = \frac{1}{N H W}\sum_{n,h,w} x_{n,c,h,w}, \qquad \sigma_c^2 = \frac{1}{N H W}\sum_{n,h,w}(x_{n,c,h,w} - \mu_c)^2.$$
At inference time, BatchNorm uses running averages of $\mu_c$ and $\sigma_c^2$ accumulated during training, which makes predictions independent of batch composition. The training-time batch dependence is a feature for some image models (it acts as a regularizer) and a bug for small batches, distributed training with uneven shard sizes, or sequence lengths that vary across examples.

**LayerNorm** computes statistics over all features of a single example, typically the channel and spatial or sequence dimensions [5]. For a token representation $x \in \mathbb{R}^D$, it normalizes over the $D$ features for that token independently of the batch. This works identically during training and inference, handles batch size 1 cleanly, and has become the standard for Transformers. Its cost is that it removes cross-token mean information, which is why Pre-LN Transformers add a separate affine transform after normalization.

**RMSNorm** drops the mean-centering term and normalizes only by the root mean square [6]:
$$\bar{x} = \frac{x}{\sqrt{\frac{1}{D}\sum_{j=1}^{D} x_j^2 + \epsilon}}, \qquad y_j = \gamma_j \bar{x}_j.$$
Legends: $D$ is the feature dimension, $\epsilon$ is a small constant, and $\gamma_j$ is the learnable scale; there is no bias term. RMSNorm is cheaper than LayerNorm because it avoids computing and subtracting the mean, and large language models such as LLaMA and DeepSeek adopt it for that reason with negligible quality loss.

A worked numeric example illustrates the difference. Let two tokens have features $(1, 3)$ and $(100, 100)$. LayerNorm of the first token: mean 2, variance 1, so $\hat{x} = (-1, 1)$; for the second token: mean 100, variance 0, so $\hat{x} = (0, 0)$ before adding $\epsilon$, which floors the denominator. RMSNorm of the first token: $\mathrm{RMS} = \sqrt{(1+9)/2} = \sqrt{5} \approx 2.236$, giving $(0.447, 1.342)$; of the second: $\mathrm{RMS} = 100$, giving $(1, 1)$. RMSNorm preserves the positive direction of the second token, while LayerNorm collapses it to its mean.

```python
import torch
import torch.nn as nn

class RMSNorm(nn.Module):
    def __init__(self, dim: int, eps: float = 1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(dim))

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Normalize over the last dimension only; works for any batch/sequence shape.
        rms = x.pow(2).mean(dim=-1, keepdim=True).add(self.eps).sqrt()
        return x / rms * self.weight

class ResidualBlock(nn.Module):
    def __init__(self, channels: int):
        super().__init__()
        self.norm1 = nn.GroupNorm(8, channels)       # batch-independent alternative
        self.conv1 = nn.Conv2d(channels, channels, 3, padding=1, bias=False)
        self.norm2 = nn.GroupNorm(8, channels)
        self.conv2 = nn.Conv2d(channels, channels, 3, padding=1, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        h = torch.relu(self.norm1(x))
        h = self.conv1(h)
        h = torch.relu(self.norm2(h))
        h = self.conv2(h)
        return x + h                                 # identity skip path

x = torch.randn(4, 32, 16, 16)
assert ResidualBlock(32)(x).shape == x.shape
assert RMSNorm(32)(torch.randn(2, 7, 32)).shape == (2, 7, 32)
print("residual block and RMSNorm shapes OK")
```

The code uses `GroupNorm` in the residual block because group normalization is batch-independent like LayerNorm but suited to convolutional feature maps, and it keeps the skip path free of normalization. The RMSNorm module shows the minimal reduction over the last axis and a learnable scale.

> [!warning] Production / technical rigor note
> BatchNorm with `momentum` updates running statistics every forward pass in training mode, and forgetting `model.eval()` leaves inference stochastic and batch-dependent. If you freeze a BatchNorm layer or fine-tune with a very small batch, consider switching to GroupNorm or SyncBatchNorm. Also note that the original BatchNorm paper attributed its gains to reducing internal covariate shift, a claim later challenged; batch-size and landscape effects explain much of the benefit, so do not treat the original causal story as settled.

The choice of normalization axis therefore tracks the structure of the data: images have consistent per-channel statistics across a batch, while language tokens need per-token normalization that is independent of batch composition.

> [!question]- Think first: Why does a Transformer use LayerNorm instead of BatchNorm?
> **Solution:** Token features vary in length and batch statistics across variable-length sequences are noisy, especially at inference when batch size is 1. LayerNorm normalizes each token across its feature dimension, so its behavior is identical across batch sizes and sequence padding, whereas BatchNorm's per-channel normalization couples tokens within a batch and requires running statistics that mismatch padded positions.

## 4. Message-passing Graph Neural Networks, GCN, GAT, and over-smoothing

A graph $G = (V, E)$ has node features $X \in \mathbb{R}^{N \times D}$, an adjacency matrix $A \in \{0, 1\}^{N \times N}$, and optionally edge features. A generic message-passing layer updates each node embedding $h_v$ as
$$m_v^{(k)} = \mathrm{AGG}_{u \in \mathcal{N}(v)} \left(\phi\left(h_v^{(k-1)}, h_u^{(k-1)}, e_{vu}\right)\right), \qquad h_v^{(k)} = \psi\left(h_v^{(k-1)}, m_v^{(k)}\right),$$
where $\mathcal{N}(v)$ is the set of neighbors, $\phi$ is a message function, $\mathrm{AGG}$ is a permutation-invariant operator such as sum, mean, or max, and $\psi$ is an update function. Legends: $k$ indexes layers, $e_{vu}$ is optional edge data, and stacking $K$ layers allows each node to aggregate information from its $K$-hop neighborhood.

The **graph convolutional network (GCN)** fixes a normalized mean aggregation [7]:
$$H^{(k+1)} = \sigma\!\left(\tilde{D}^{-1/2} \tilde{A} \tilde{D}^{-1/2} H^{(k)} W^{(k)}\right), \qquad \tilde{A} = A + I, \quad \tilde{D}_{ii} = \sum_j \tilde{A}_{ij}.$$
Legends: $\tilde{A}$ adds self-loops so each node retains its own features, $\tilde{D}$ is the degree matrix, the symmetric normalization prevents high-degree nodes from dominating, $W^{(k)}$ is a learned linear transformation, and $\sigma$ is a nonlinearity such as ReLU. This layer is a first-order approximation to spectral graph convolution and is local and linear in the adjacency, making it $O(|E|)$ per step.

The **graph attention network (GAT)** replaces fixed normalized weights with learned attention coefficients [8]:
$$\alpha_{vu} = \frac{\exp\!\left(\mathrm{LeakyReLU}\left(a^\top [W h_v \,\|\, W h_u]\right)\right)}{\sum_{u' \in \mathcal{N}(v) \cup \{v\}} \exp\!\left(\mathrm{LeakyReLU}\left(a^\top [W h_v \,\|\, W h_{u'}]\right)\right)}, \qquad h_v' = \sigma\!\left(\sum_{u \in \mathcal{N}(v) \cup \{v\}} \alpha_{vu} W h_u\right).$$
Legends: $W$ is a shared node feature projection, $a$ is a learnable attention vector, $\|$ denotes concatenation, and softmax normalizes weights over neighbors. GAT is anisotropic: neighbor contributions depend on both source and target features, and multiple attention heads can capture different relation patterns.

A principled limitation is **over-smoothing**: with repeated neighborhood averaging, node representations converge toward a stationary distribution that depends only on graph connectivity, losing discriminative information. Formally, for a symmetric normalized adjacency $S = \tilde{D}^{-1/2}\tilde{A}\tilde{D}^{-1/2}$, repeated application drives $S^K H$ toward the top eigenvector of $S$ (the normalized degree vector), so nodes in the same connected component become indistinguishable. In practice, most GNNs use 2–4 layers, add residual connections, apply DropEdge or feature dropout, or use decoupled propagation schemes that separate feature transformation from smoothing.

```python
import torch
import torch.nn.functional as F

def gcn_layer(H: torch.Tensor, A: torch.Tensor, W: torch.Tensor, bias: torch.Tensor):
    """H: [N, D_in], A: [N, N] binary adjacency, W: [D_in, D_out]."""
    N = A.size(0)
    A_tilde = A + torch.eye(N, device=A.device)
    deg = A_tilde.sum(dim=1).clamp(min=1)
    norm = deg.pow(-0.5)
    S = norm[:, None] * A_tilde * norm[None, :]       # D^{-1/2} A~ D^{-1/2}
    Z = S @ H @ W + bias
    return F.relu(Z)

# Two-layer GCN on a tiny 4-node graph: 0-1, 1-2, 2-3, 3-0
A = torch.tensor([
    [0, 1, 0, 1],
    [1, 0, 1, 0],
    [0, 1, 0, 1],
    [1, 0, 1, 0],
], dtype=torch.float32)
H0 = torch.randn(4, 8)
W1 = torch.randn(8, 16) * 0.1
W2 = torch.randn(16, 4) * 0.1
H1 = gcn_layer(H0, A, W1, torch.zeros(16))
H2 = gcn_layer(H1, A, W2, torch.zeros(4))
print(H2.shape)  # [4, 4]

# Over-smoothing check: 20 layers of pure propagation (no nonlinearity)
deg = (A + torch.eye(4)).sum(1).pow(-0.5)
S = deg[:, None] * (A + torch.eye(4)) * deg[None, :]
H = H0.clone()
for _ in range(20):
    H = S @ H
pairwise = torch.cdist(H, H)
print("max pairwise node distance after deep propagation:", pairwise.max().item())
```

The second half of the snippet demonstrates over-smoothing numerically: after enough propagation steps, pairwise distances between node embeddings shrink toward zero even though the initial features were random.

> [!question]- Think first: Why does GAT use softmax over neighbors while GCN uses symmetric degree normalization?
> **Solution:** GCN's fixed $D^{-1/2} A D^{-1/2}$ scaling is a linear, isotropic smoothing that bounds the spectral norm and prevents high-degree nodes from exploding. GAT instead learns an anisotropic weighting per edge through exponentiated scores normalized by softmax, allowing the model to attend strongly to relevant neighbors and ignore noisy ones; both are permutation-equivariant aggregators over the neighborhood.

## 5. Comparative map and instrumentation

*Table 1: Convolution, residual, normalization, and graph layer design choices compared.*

| Mechanism | Formula core | Inductive bias / guarantee | Train vs eval difference | Typical failure mode |
|---|---|---|---|---|
| 2D convolution | Shared kernel $W_{o,c,u,v}$ | Local translation equivariance | None | Receptive field too small for global context |
| Residual skip | $y = x + F(x)$ | Identity grad path, additive features | None | Dimension mismatch; skip contains normalization that blocks path |
| BatchNorm | Stats over batch + spatial per channel | Batch-dependent regularization | Uses running mean/var at eval | Small batches, variable lengths, forgotten `.eval()` |
| LayerNorm | Stats over features per example | Batch-independent, stable at batch size 1 | None | Removes shared mean information across tokens |
| RMSNorm | Root-mean-square scale, no mean subtraction | Cheaper, scale-preserving direction | None | Outlier channels can dominate without mean centering |
| GCN | $D^{-1/2}\tilde{A}D^{-1/2} H W$ | Fixed isotropic neighbor smoothing | None | Over-smoothing at depth; degree bias |
| GAT | Softmax attention over neighbors | Learned anisotropic edge weights | None | Attention collapse to uniform; memory $O(|E| \cdot \text{heads})$ |

Cross-domain links: the matrix factorization and eigenvalue intuition behind graph propagation appear in [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky|Matrix decompositions, eigen, SVD, and Cholesky]]; normalization inside attention blocks is applied in [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|Coding attention mechanisms]] and [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|Transformers and self-attention]]; the training stability consequences of normalization are treated in [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]].

## 6. Traps, troubleshooting, and expert judgment

**Trap — normalization statistics axis.** BatchNorm, LayerNorm, InstanceNorm, and GroupNorm differ only in which axes are reduced: BatchNorm reduces $(N, H, W)$ per channel; LayerNorm reduces all non-batch axes per sample; InstanceNorm reduces $(H, W)$ per sample per channel; GroupNorm partitions channels into groups and reduces within each group per sample. A shape bug in a reshaped tensor silently computes statistics over the wrong axes, and training can still run while quality collapses. Unit-test normalization with a known tensor before scaling up.

**Trap — graph leakage and isolated nodes.** Node features must not include the labels being predicted, and message passing must respect train/validation/test splits when inductive or transductive settings differ. In transductive settings, unlabeled test nodes can legitimately appear in the graph structure but their labels cannot influence training; in inductive settings, test nodes are unseen subgraphs. Isolated nodes with degree 0 need self-loops or explicit fallback features, and directed or heterogeneous graphs need edge-type-specific weight matrices.

**Trap — receptive field and padding arithmetic.** For a convolution with kernel size $K$, dilation $d$, stride $s$, and padding $P$, the output spatial size is $\lfloor (H + 2P - d(K-1) - 1)/s \rfloor + 1$. Padding type matters: zero padding creates a fixed edge bias; reflect padding is preferable for image synthesis, while circular padding suits periodic signals. Depthwise-separable convolutions cut FLOPs substantially but are weaker on small kernels without enough channel mixing.

**Expert judgment — when to use what.** Use standard CNNs or hybrid vision backbones when data are images or local grids and the dataset is moderate; use Vision Transformers when data scale is large and global interactions matter [10]. Prefer Pre-LN Transformers with RMSNorm or LayerNorm over BatchNorm for sequence models. Add residual connections whenever depth exceeds roughly ten meaningful layers or when training instability appears. Use GNNs only when the relational structure is real and valuable; for dense tabular data or small graphs, graph structure can add noise, and simple MLPs or gradient-boosted trees often win. Keep GNN depth small unless you add residual or decoupled smoothing, and always evaluate on a held-out split that respects the graph's temporal or relational structure.

## Active recall

### Question 1
A convolutional layer has 64 input channels, 128 output channels, and a 3×3 kernel. How many trainable weights and biases does it have, and how does stride 2 affect the parameter count?

> [!success]- Show solution
> **Answer:** Weights: $128 \times 64 \times 3 \times 3 = 73{,}728$; biases: 128; total 73,856. Stride 2 does not change the parameter count at all.
>
> **Why:** Kernel weights are shared across all spatial positions, so only the output spatial resolution and compute change with stride, not the number of parameters.

### Question 2
A 100-layer plain convolutional network shows training loss much higher than a 20-layer network on the same data, while a 100-layer residual network matches or beats the 20-layer one. Explain this in terms of optimization, not overfitting.

> [!success]- Show solution
> **Answer:** This is an optimization gap: the deeper plain network cannot easily learn the identity mapping, so adding layers increases error even on the training set. Residual connections parameterize blocks as $x + F(x)$, making identity easy when $F \to 0$, and the gradient retains an additive identity path that avoids exponentially vanishing Jacobian products.
>
> **Why:** The residual paper's degradation phenomenon is distinguished from overfitting because it appears in training error; the fix changes the optimization landscape rather than regularization.

### Question 3
During evaluation, a model that used BatchNorm performs much worse with batch size 1 than with batch size 32, and accuracy fluctuates between runs. Diagnose the likely bug.

> [!success]- Show solution
> **Answer:** The model was probably left in training mode (or the running statistics are stale/untrained), so inference normalizes using the single example's statistics instead of accumulated running mean and variance. Call `model.eval()` and verify `running_mean`/`running_var` were updated during training.
>
> **Why:** BatchNorm's training forward pass normalizes by current-batch moments and updates running statistics; eval mode must use fixed statistics for deterministic per-example predictions.

### Question 4
A 6-layer GCN on a citation graph achieves high training accuracy but its node embeddings become nearly identical after layer 5, and validation accuracy drops. What is happening and what are two fixes?

> [!success]- Show solution
> **Answer:** Over-smoothing: repeated normalized adjacency propagation drives embeddings toward the dominant graph eigenvector, erasing node-specific signal. Fixes include reducing depth to 2–4 layers, adding residual connections (or initial residual/APPNP-style propagation), using DropEdge or feature dropout during training, or decoupling feature transformation from propagation.
>
> **Why:** Normalized message passing contracts the non-dominant spectrum; after enough steps, only connectivity (degree) information survives.

### Question 5
Compute LayerNorm and RMSNorm of the vector $x = (2, 4, 6)$ with $\gamma = 1$, $\beta = 0$, and $\epsilon \approx 0$.

> [!success]- Show solution
> **Answer:** LayerNorm: mean $= 4$, variance $= \frac{4+0+4}{3} = 8/3 \approx 2.667$, std $\approx 1.633$, so $\hat{x} \approx (-1.225, 0, 1.225)$. RMSNorm: $\mathrm{RMS} = \sqrt{(4+16+36)/3} = \sqrt{56/3} \approx 4.320$, so $\bar{x} \approx (0.463, 0.926, 1.389)$.
>
> **Why:** LayerNorm subtracts the mean before dividing by standard deviation; RMSNorm skips centering and divides by the root mean square, preserving the positive offset of the vector.

## References

[1] Yann LeCun, Léon Bottou, Yoshua Bengio, Patrick Haffner (1998). *Gradient-Based Learning Applied to Document Recognition.* Proceedings of the IEEE, 86(11), 2278–2324. https://doi.org/10.1109/5.726791 — Introduces LeNet-5 and the convolutional architecture for handwritten digit recognition.

[2] Alex Krizhevsky, Ilya Sutskever, Geoffrey E. Hinton (2012). *ImageNet Classification with Deep Convolutional Neural Networks.* NeurIPS 2012. https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks — AlexNet; ReLU, dropout, data augmentation, and GPU training.

[3] Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun (2015). *Deep Residual Learning for Image Recognition.* arXiv:1512.03385. https://arxiv.org/abs/1512.03385 — Introduces ResNet and the degradation/identity-mapping analysis.

[4] Sergey Ioffe, Christian Szegedy (2015). *Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift.* arXiv:1502.03167. https://arxiv.org/abs/1502.03167 — Introduces batch normalization.

[5] Jimmy Lei Ba, Jamie Ryan Kiros, Geoffrey E. Hinton (2016). *Layer Normalization.* arXiv:1607.06450. https://arxiv.org/abs/1607.06450 — Introduces layer normalization over features per example.

[6] Biao Zhang, Rico Sennrich (2019). *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — Introduces RMSNorm for cheaper normalization without mean centering.

[7] Thomas N. Kipf, Max Welling (2016). *Semi-Supervised Classification with Graph Convolutional Networks.* arXiv:1609.02907. https://arxiv.org/abs/1609.02907 — Introduces the normalized-adjacency GCN layer.

[8] Petar Veličković, Guillem Cucurull, Arantxa Casanova, Adriana Romero, Pietro Liò, Yoshua Bengio (2017). *Graph Attention Networks.* arXiv:1710.10903. https://arxiv.org/abs/1710.10903 — Introduces graph attention layers with learned neighbor weights.

[9] Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun (2015). *Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification.* arXiv:1502.01852. https://arxiv.org/abs/1502.01852 — Introduces PReLU and the Kaiming initialization for rectified networks.

[10] Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov et al. (2020). *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.* arXiv:2010.11929. https://arxiv.org/abs/2010.11929 — Shows pure Transformer image classification works at scale.

[11] Simon J. D. Prince (2023/2026). *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4. Primary textbook chapters on convolutional networks, residual networks, normalization, and graph neural networks.

**Next concept:** [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]]
