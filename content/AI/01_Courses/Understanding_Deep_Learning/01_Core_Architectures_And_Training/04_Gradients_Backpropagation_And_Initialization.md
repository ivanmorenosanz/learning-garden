---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Prince, S. J. D. (2023/2026). Understanding Deep Learning. MIT Press. ISBN 978-0-262-04864-4, chapter 7."
  - "Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. Nature, 323, 533–536. DOI: 10.1038/323533a0."
  - "Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. AISTATS 2010, PMLR 9, 249–256."
  - "He, K., Zhang, X., Ren, S., Sun, J. (2015). Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification. arXiv:1502.01852."
  - "Goodfellow, I., Bengio, Y., Courville, A. (2016). Deep Learning. MIT Press, chapter 6."
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning — course index]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam|03 — Fitting models: SGD, momentum, and Adam]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization|01 — Performance, double descent, and regularization]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - deep-learning
  - backpropagation
  - autograd
  - initialization
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 04 — Gradients, backpropagation, and initialization

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Theme 1 — Core architectures and training]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/03_Fitting_Models_SGD_Momentum_And_Adam|03 — Fitting models: SGD, momentum, and Adam]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization|01 — Performance, double descent, and regularization]]

> [!abstract] Abstract
> Training a deep network requires the loss gradient with respect to every parameter at every iteration, which is infeasible to compute parameter-by-parameter for models with billions of weights. Backpropagation solves this by combining a forward pass that caches pre-activations and activations with a backward pass that applies the chain rule in reverse, reusing shared derivative terms so the cost is a small constant multiple of one forward pass [1][2]. The backward sweep alternates transposed weight multiplications with elementwise ReLU masks, producing weight gradients as outer products of cached layer inputs and upstream error signals; modern frameworks implement this via reverse-mode algorithmic differentiation on arbitrary acyclic graphs [3]. Initialization must keep activations and gradients at stable scale across depth: variance analysis yields He initialization $\sigma^2 = 2/D_h$ for ReLU and the Glorot–Bengio compromise $\sigma^2 = 2/(\mathrm{fan}_{in}+\mathrm{fan}_{out})$ for symmetric activations [4][5].

**In one sentence:** Backpropagation computes all parameter gradients in one forward and one backward sweep of a computational graph, and variance-preserving initialization keeps both passes numerically well-scaled through deep stacks.

**If you remember only one thing:** Each backward step is just "multiply by the transpose of the weight matrix, then zero out where the ReLU was inactive," and each weight gradient is the outer product of the outgoing error signal and the saved incoming activation.

> [!info] New to backpropagation?
> Imagine a factory assembly line where each station transforms a part and the final product is inspected against a target. To find who caused a defect, you start at the inspection and walk backward: how much did the last station's output matter? Then, knowing that, how much did the previous station's output matter? Backpropagation does exactly this — it sends one "blame signal" backward through the line, and every station records how much adjustment its own dials need based on the blame it receives and the part it saw when the item passed through.

```mermaid
flowchart LR
    subgraph Forward["Forward pass - store activations"]
        X["x"] --> F0["f0 = beta0 + Omega0 x"]
        F0 --> H1["h1 = a[f0]"]
        H1 --> F1["f1 = beta1 + Omega1 h1 ..."]
        F1 --> FK["fK -> loss l[fK, y]"]
    end
    subgraph Backward["Backward pass - reuse derivatives"]
        G["gK = d l / d fK"] --> W["d l / d Omega_k = g_k h_k^T"]
        G --> B["d l / d beta_k = g_k"]
        G --> P["g_{k-1} = 1[f_{k-1}>0] * (Omega_k^T g_k)"]
        P --> W
    end
```

*Figure 1: Backpropagation as two sweeps over the same computational graph. The forward pass evaluates the network and stores every pre-activation $f_k$ and activation $h_k$; the backward pass starts from the loss derivative with respect to the output, forms weight and bias gradients by outer products, and propagates the error signal to the previous layer by a transposed matrix multiply and a ReLU mask.*

## 1. Computational graphs and the forward pass

Consider a deep network with $K$ hidden layers, pre-activations $f_k$, and activations $h_k$:

$$f_0 = \beta_0 + \Omega_0 x_i, \qquad h_k = a[f_{k-1}]\ \text{for } k=1,\dots,K, \qquad f_k = \beta_k + \Omega_k h_k\ \text{for } k=1,\dots,K, \qquad \ell_i = l[f_K, y_i].$$

Here $x_i$ is the input example, $\Omega_0 \in \mathbb{R}^{D_1\times D_i}$ maps input to first hidden layer, $\Omega_k \in \mathbb{R}^{D_{k+1}\times D_k}$ for hidden layers, $\Omega_K \in \mathbb{R}^{D_o\times D_K}$ maps the last hidden layer to the output, $\beta_k$ are bias vectors, and $a[\cdot]=\mathrm{ReLU}[\cdot]$ acts elementwise. Note that $f_k$ is the batch-independent vector for one example and $y_i$ is its target; the total loss is $L[\phi] = \sum_i \ell_i$.

Two observations make backpropagation necessary and efficient [1]. First, a weight $\Omega_k$ multiplies the source activation $h_k$ before it contributes to the destination pre-activation; consequently the sensitivity of the loss to that weight is proportional to the activation value that was present during the forward pass. Second, changing any hidden layer ripples into all later layers and eventually the loss, so computing the effect of a parameter at layer $k$ requires derivative terms about layers $k+1,\dots,K$ — the same terms needed by every parameter in earlier layers. Caching them once during a forward pass is what makes the backward sweep cheap.

In the general deep network the forward pass is a sequence of operations on a directed acyclic computational graph. Each node is an elementary operation (affine map, ReLU, loss) that knows both how to compute its output from its inputs and how to compute the derivative of its output with respect to each input. Modern frameworks add a second, *reverse* pass over this graph known as reverse-mode algorithmic differentiation, which is mathematically identical to backpropagation [3].

## 2. The scalar toy example

Before matrix calculus, consider a scalar chain with eight parameters, $f[x,\phi]=\beta_3+\omega_3\cos[\beta_2+\omega_2\exp[\beta_1+\omega_1\sin[\beta_0+\omega_0 x]]]$, and loss $\ell_i=(f_3-y_i)^2$. The forward pass stores intermediate values $f_0=\beta_0+\omega_0 x_i$, $h_1=\sin[f_0]$, $f_1=\beta_1+\omega_1 h_1$, $h_2=\exp[f_1]$, $f_2=\beta_2+\omega_2 h_2$, $h_3=\cos[f_2]$, $f_3=\beta_3+\omega_3 h_3$, $\ell_i=(f_3-y_i)^2$.

The backward pass begins with $\partial\ell_i/\partial f_3 = 2(f_3-y_i)$ and repeatedly applies the chain rule to intermediate variables:

$$\frac{\partial\ell_i}{\partial h_3} = \frac{\partial f_3}{\partial h_3}\frac{\partial\ell_i}{\partial f_3} = \omega_3\frac{\partial\ell_i}{\partial f_3}, \qquad \frac{\partial\ell_i}{\partial f_2} = \frac{\partial h_3}{\partial f_2}\frac{\partial\ell_i}{\partial h_3} = -\sin[f_2]\,\omega_3\frac{\partial\ell_i}{\partial f_3},$$

and so on in reverse order. For each parameter, $\partial\ell_i/\partial\beta_k = \partial\ell_i/\partial f_k$ and $\partial\ell_i/\partial\omega_k = h_k\,\partial\ell_i/\partial f_k$ with $h_0=x_i$. Expanding one derivative directly by hand, for example $\partial\ell_i/\partial\omega_0$, produces a long product containing repeated exponential terms; the backward sweep reuses each shared term once, computing all eight derivatives in roughly the cost of the forward pass.

> [!question]- Think first: Why does the backward pass start from the loss rather than from the first layer, and what determines how much work it saves?
> **Solution:** The derivative of the loss with respect to early parameters depends on the derivatives of all later layers through the chain rule; computing those shared intermediate derivatives once from the output backward avoids recomputing them for each parameter. The savings come from shared subexpressions: without reuse, parameter count $P$ would require $O(P)$ separate chain-rule expansions, while reverse-mode AD computes all gradients in constant multiples of one forward pass when the graph is scalar-output.

## 3. Backpropagation for deep networks

Let $g_k = \partial \ell_i/\partial f_k$ denote the derivative of the single-example loss with respect to the pre-activations at layer $k$. The backward pass from $k=K$ down to $1$ is:

$$g_K = \frac{\partial \ell_i}{\partial f_K}, \qquad \frac{\partial\ell_i}{\partial\beta_k} = g_k, \qquad \frac{\partial\ell_i}{\partial\Omega_k} = g_k h_k^\top, \qquad g_{k-1} = \mathbf{1}[f_{k-1} > 0] \odot \left(\Omega_k^\top g_k\right).$$

Finally, for the first layer: $\partial\ell_i/\partial\beta_0 = g_0$ and $\partial\ell_i/\partial\Omega_0 = g_0 x_i^\top$. The symbols denote: $g_k \in \mathbb{R}^{D_{k+1}}$ the upstream derivative at pre-activation $f_k$, $\mathbf{1}[f_{k-1}>0]$ the elementwise ReLU mask (ones where the pre-activation exceeded zero, zeros elsewhere), $\odot$ elementwise multiplication, $\Omega_k^\top g_k$ the transpose matrix-vector product, and $g_k h_k^\top$ the outer product matrix of size $D_{k+1}\times D_k$ matching $\Omega_k$.

The dimensions confirm every equation. Suppose $\Omega_k$ is $D_{k+1}\times D_k$. Then $g_k$ is $D_{k+1}\times 1$, $h_k$ is $D_k\times 1$, so $g_k h_k^\top$ is $D_{k+1}\times D_k$, exactly the shape of $\Omega_k$; and $\Omega_k^\top g_k$ is $D_k\times 1$, then masked by $\mathbf{1}[f_{k-1}>0]$ of shape $D_k$ to give $g_{k-1}$. The two primitive operations of the backward sweep mirror the forward pass: forward multiplies by $\Omega_k$ and applies the activation; backward multiplies by $\Omega_k^\top$ and applies the activation derivative mask. In matrix-calculus terms $\partial f_k/\partial h_k = \Omega_k$ and $\partial f_k/\partial\Omega_k$ contracts with $h_k$ to give $g_k h_k^\top$.

For a minibatch, the per-example gradients are summed (or averaged) to form the optimizer gradient of $L$: $\partial L/\partial \Omega_k = \sum_{i\in B} g_{k,i} h_{k,i}^\top$. Batched implementations stack examples in the first tensor dimension so that the matrix multiplications become larger and GPU-friendly; the input to a framework is a tensor of shape $[\text{batch}, \text{features}]$ and for images becomes a 4D tensor $[\text{batch}, \text{channels}, \text{height}, \text{width}]$.

**Bad:** writing the weight gradient as `g_k @ h_k` (vector dot product) or forgetting the transpose on $\Omega_k^\top$ before multiplying the upstream error.

**Good:** matching every shape explicitly — `g_k.unsqueeze(1) @ h_k.unsqueeze(0)` yields the parameter-shaped outer product, and `Omega_k.T @ g_k` maps a $D_{k+1}$ error signal to a $D_k$ error signal before the ReLU mask is applied.

> [!note] Formal definition
> **Reverse-mode algorithmic differentiation (backpropagation).** For a scalar-output computation graph with nodes $v_1,\dots,v_n$ in topological order and node $v_n$ the output, the reverse pass computes $\bar v_j = \partial v_n/\partial v_j$ by initializing $\bar v_n=1$ and, for each node in reverse order, adding $\bar v_j\,\partial v_j/\partial v_i$ into $\bar v_i$ for every input $v_i$ of $v_j$. The total cost is proportional to the number of edges times the cost of a local derivative.

## 4. Vanishing and exploding gradients

Backpropagation turns training into two additional products per layer during the backward sweep. Quantitatively, the error signal contracts or expands according to the product of Jacobians across depth:

$$\frac{\partial \ell}{\partial f_k} = \left(\prod_{m=k+1}^{K} \mathbf{1}[f_{m-1}>0]\odot\Omega_m^\top\right)\frac{\partial \ell}{\partial f_K}.$$

If the typical singular values of these masks-and-transpose factors are below one, the gradient norm shrinks exponentially with depth — the **vanishing gradient** problem — so early layers receive tiny updates and learn slowly or not at all. If they are above one, the gradient norm grows exponentially — the **exploding gradient** problem — producing unstable updates and overflow. ReLU masks average about half the entries to zero per layer, reducing the effective contraction by a factor of roughly $1/2$ in expectation for activations, which is precisely why initialization variance must compensate by a factor of two relative to linear networks [4][5].

Consider initializing biases to zero and every weight in $\Omega_k$ independently as $\mathcal{N}(0,\sigma_\Omega^2)$. If $\sigma_\Omega^2$ is tiny (say $10^{-5}$) and layer width is 100, each pre-activation is a sum of 100 terms with variance $100\times20\times10^{-5}\sigma_f^2 = 0.02\sigma_f^2$, so variance shrinks by about $50\times$ per layer and vanishes across 50 layers. If $\sigma_\Omega^2$ is huge (say $10^5$), the factor is $2\times10^5$ per layer and activations overflow to infinity within a couple of layers.

## 5. Variance-preserving initialization

To keep pre-activation variance constant across layers, analyze one affine-plus-activation step between adjacent pre-activations $f$ (dimension $D_h$) and $f'$ (dimension $D_{h'}$): $h=a[f]$ and $f'=\beta+\Omega h$. With zero-mean independent weights, biases of zero, and independence between weights and activations:

$$\mathbb{E}[f'_i] = 0, \qquad \mathrm{Var}[f'_i] = \sum_{j=1}^{D_h}\mathbb{E}[\Omega_{ij}^2]\,\mathbb{E}[h_j^2] = \sigma_\Omega^2\sum_{j=1}^{D_h}\mathbb{E}[h_j^2].$$

For ReLU and a symmetric pre-activation distribution, exactly half the pre-activations are clipped to zero, so $\mathbb{E}[h_j^2] = \tfrac12\mathbb{E}[f_j^2] = \tfrac12\sigma_f^2$. Substituting gives:

$$\sigma_{f'}^2 = \frac{1}{2}D_h\sigma_\Omega^2\sigma_f^2.$$

Setting $\sigma_{f'}^2=\sigma_f^2$ to preserve variance in the forward pass requires $\sigma_\Omega^2 = 2/D_h$, which is **He (Kaiming) initialization** for ReLU networks [5]. Repeating the argument for the backward pass multiplies by $\Omega^\top$ and requires $\sigma_\Omega^2 = 2/D_{h'}$ to preserve gradient variance; when $D_h \ne D_{h'}$ these two requirements conflict, and averaging the fan dimensions gives the compromise:

$$\sigma_\Omega^2 = \frac{4}{D_h + D_{h'}}.$$

This is the book's ReLU compromise. **Xavier/Glorot initialization** for saturation-free symmetric activations such as tanh assumes $\mathbb{E}[h_j^2]=\sigma_f^2$ (no half-clipping, so the factor $1/2$ is absent) and sets $\sigma_\Omega^2 = 2/(D_h+D_{h'}) = 2/(\mathrm{fan}_{in}+\mathrm{fan}_{out})$ [4]. Glorot and Bengio use the uniform variant with bound $a=\sqrt{6/(\mathrm{fan}_{in}+\mathrm{fan}_{out})}$ derived from this variance; both schemes normalize by the combined fan size, and the factor-of-two difference from the ReLU compromise reflects the half-rectified activation.

| Initialization | Target activation | Variance $\sigma_\Omega^2$ | Standard deviation | Uniform bound | Rationale |
| --- | --- | --- | --- | --- | --- |
| He / Kaiming | ReLU forward pass | $2/D_h = 2/\mathrm{fan}_{in}$ | $\sqrt{2/D_h}$ | $\sqrt{6/D_h}$ | Compensates ReLU clipping by factor 2; preserves forward variance |
| He backward | ReLU backward pass | $2/D_{h'} = 2/\mathrm{fan}_{out}$ | $\sqrt{2/D_{h'}}$ | $\sqrt{6/D_{h'}}$ | Preserves backward gradient variance |
| ReLU compromise (Prince) | ReLU both passes | $4/(D_h+D_{h'})$ | $\sqrt{4/(D_h+D_{h'})}$ | $\sqrt{12/(D_h+D_{h'})}$ | Averages forward and backward fan requirements |
| Xavier / Glorot | Tanh or sigmoid | $2/(D_h+D_{h'}) = 2/(\mathrm{fan}_{in}+\mathrm{fan}_{out})$ | $\sqrt{2/(\mathrm{fan}_{in}+\mathrm{fan}_{out})}$ | $\sqrt{6/(\mathrm{fan}_{in}+\mathrm{fan}_{out})}$ | Symmetric activations preserve variance under both passes [4] |
| Large constant | any | $O(1)$ or larger | — | — | Explodes activations and gradients with depth |
| Tiny constant | any | $\ll 1/D_h$ | — | — | Vanishes activations and gradients with depth |

*Table 1: Variance-preserving weight initialization schemes and their scaling rules. PyTorch implements the normal and uniform variants as `nn.init.kaiming_normal_`, `nn.init.kaiming_uniform_`, `nn.init.xavier_normal_`, and `nn.init.xavier_uniform_`; fan conventions and gain must be passed explicitly.*

A numeric check: for fan-in $D_h=256$, He initialization has standard deviation $\sqrt{2/256}=0.0884$, while Xavier for fan-in and fan-out both 256 has $\sqrt{2/(256+256)}=0.0625$. For a 50-layer ReLU network with width 100 and standard-normal inputs, He variance keeps the activation variance near its initial value at every layer, whereas variances $0.001$, $0.01$, $0.1$, and $1.0$ (relative to $2/100=0.02$) respectively decay to zero or explode within tens of layers, and the backward gradient variance follows the same trend [1].

> [!warning] Production / technical rigor note
> Initialization controls variance only at step zero and only under independence assumptions. Residual connections, normalization layers, non-ReLU activations (GELU, SiLU), and depth beyond a few dozen layers change the effective variance per block; the He scaling with gain is still a sensible default for ReLU/GELU stacks, but pairs of layers and residual branches should be initialized so the branch output starts small relative to the identity path (Theme 2 Chapter 02). Also, PyTorch's default `Linear` initialization is Kaiming-uniform over fan-in for weight but biases are uniform over fan-in; when re-implementing initialization from equations, specify count of connections explicitly to avoid the transpose confusion between `fan_in` and `fan_out`.

## 6. Autograd and verifying a manual backward pass

Deep learning frameworks do not require users to write the backward equations by hand; PyTorch records every operation on tensors with `requires_grad=True` and builds a graph whose backward traversal implements reverse-mode algorithmic differentiation [3]. Still, understanding the equations matters for diagnosing shape errors, NaNs, disconnected graphs, and silent gradient bugs. A robust engineering check is to compare a manual backward implementation with finite differences or with PyTorch autograd on random small layers, including non-square dimensions so transpose mistakes surface.

Finite-difference gradient check perturbs each parameter by $\varepsilon$: $\frac{\partial L}{\partial \theta_j}\approx \frac{L(\theta+\varepsilon e_j)-L(\theta-\varepsilon e_j)}{2\varepsilon}$, which costs two forward passes per parameter and is only practical for small test models. The central difference has error $O(\varepsilon^2)$; use `float64` and $\varepsilon\approx10^{-6}$ for synthetic checks.

```python
import torch
import torch.nn as nn

torch.manual_seed(0)

# 1) Manual forward/backward vs PyTorch autograd for a non-square 2-layer ReLU MLP.
x = torch.randn(3, 2, dtype=torch.float64)      # batch 3, input dim 2
y = torch.randn(3, 1, dtype=torch.float64)
W1 = torch.randn(4, 2, dtype=torch.float64, requires_grad=True)
b1 = torch.randn(4, dtype=torch.float64, requires_grad=True)
W2 = torch.randn(1, 4, dtype=torch.float64, requires_grad=True)
b2 = torch.randn(1, dtype=torch.float64, requires_grad=True)

f0 = x @ W1.T + b1          # (3, 4)
h1 = torch.relu(f0)
f1 = h1 @ W2.T + b2         # (3, 1)
loss_auto = 0.5 * ((f1 - y) ** 2).sum()
gW1_auto, gb1_auto, gW2_auto, gb2_auto = torch.autograd.grad(
    loss_auto, (W1, b1, W2, b2))

# Manual backward (per-example sum).
g_f1 = (f1 - y)                       # (3, 1)
g_W2 = g_f1.T @ h1                    # (1, 4)
g_b2 = g_f1.sum(dim=0)                # (1,)
g_h1 = g_f1 @ W2                      # (3, 4)
g_f0 = g_h1 * (f0 > 0)                # (3, 4)
g_W1 = g_f0.T @ x                     # (4, 2)
g_b1 = g_f0.sum(dim=0)                # (4,)
for name, a, b in [("W1", gW1_auto, g_W1), ("b1", gb1_auto, g_b1),
                   ("W2", gW2_auto, g_W2), ("b2", gb2_auto, g_b2)]:
    print(name, (a - b).abs().max().item())

# 2) Finite-difference check on one scalar parameter of W1.
eps = 1e-6
def loss_fn(w1):
    h = torch.relu(x @ w1.T + b1)
    return 0.5 * ((h @ W2.T + b2 - y) ** 2).sum()
W1_plus, W1_minus = W1.detach().clone(), W1.detach().clone()
W1_plus[0, 0] += eps; W1_minus[0, 0] -= eps
fd = (loss_fn(W1_plus) - loss_fn(W1_minus)) / (2 * eps)
print("finite diff:", fd.item(), "autograd:", gW1_auto[0, 0].item())

# 3) Forward variance across 50 layers for different initializations.
for std in (0.02, 0.1, 1.0):
    h = torch.randn(1000, 100)
    layers = [nn.Linear(100, 100) for _ in range(50)]
    with torch.no_grad():
        for layer in layers:
            nn.init.normal_(layer.weight, 0.0, std)
            nn.init.zeros_(layer.bias)
        variances = []
        for layer in layers:
            h = torch.relu(layer(h))
            variances.append(h.var(unbiased=False).item())
    print(f"std={std}: layer1 var={variances[0]:.4g}, layer50 var={variances[-1]:.4g}")
```

The manual and automatic gradients agree to machine precision, and the finite-difference check agrees to roughly $10^{-8}$–$10^{-9}$ in `float64`. The variance experiment reproduces the book's Figure 7.7 behavior: with 50 layers of width 100, He standard deviation is $\sqrt{2/100}=0.1414$, so `std=0.1` decays slowly, `std=0.02` collapses to zero rapidly, and `std=1.0` explodes.

> [!question]- Think first: A colleague's manual backward pass matches autograd when both layers are 8×8 but fails when the first layer is 8×16 and the second is 4×8. Where is the most likely error?
> **Solution:** A transpose or reduction axis is wrong. The backward signal from layer 2 has shape matching the *output* dimension of layer 1 (8), and must be multiplied by $W_2^\top$ of shape $8\times4$ to yield the 8-dimensional activation gradient; the weight gradient for $W_2$ is $g\,h_1^\top$ of shape $4\times8$, where $h_1$ has width 8. With square layers the shapes accidentally align even if a transpose is misplaced, while non-square layers expose it immediately.

## Key takeaways

- Backpropagation caches pre-activations and activations in a forward pass and computes all parameter gradients in one backward sweep by reusing shared chain-rule terms [2].
- For layer $k$, the gradient with respect to $\Omega_k$ is the outer product $g_k h_k^\top$, the bias gradient is $g_k$, and the upstream signal is the ReLU-masked transpose product $\mathbf{1}[f_{k-1}>0]\odot(\Omega_k^\top g_k)$.
- Reverse-mode algorithmic differentiation on acyclic computational graphs generalizes backpropagation to branching architectures; frameworks automate it with tensor autograd.
- Forward and backward variance recursion shows that weights with variance far from $O(1/D)$ cause exponential vanishing or explosion across depth.
- He initialization sets $\sigma_\Omega^2=2/D_h$ for ReLU forward variance; the forward-backward compromise is $4/(D_h+D_{h'})$, while Xavier/Glorot sets $2/(\mathrm{fan}_{in}+\mathrm{fan}_{out})$ for symmetric activations [4][5].
- Every manual backward implementation should be verified against autograd and finite differences on non-square dimensions in `float64`.
- Initialization is only the first step; residual connections, normalization, and activation choice control variance through the rest of training.

## Chapter exam

Pass bar: write the backward equations from memory with correct shapes, verify them in code, and derive the He variance recursion; compare against [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00 — Study plan]] Days 5–6.

### Question 1

For a 2-layer ReLU network $h=a(W_1 x)$, $y=W_2 h$ with $W_1\in\mathbb{R}^{4\times3}$, $x\in\mathbb{R}^3$, $W_2\in\mathbb{R}^{2\times4}$, and loss $\ell=\frac12\|y-t\|_2^2$, state the shape of every intermediate backward quantity and write the gradient formulas.

> [!success]- Show solution
> **Answer:** $h\in\mathbb{R}^4$, $y\in\mathbb{R}^2$, $g_y=y-t\in\mathbb{R}^2$. Then $\nabla_{W_2}\ell = g_y h^\top \in\mathbb{R}^{2\times4}$, $\nabla_{b_2}\ell = g_y$ (if a bias exists), $g_h = W_2^\top g_y \in\mathbb{R}^4$, $g_{f_1} = \mathbf{1}[f_1>0]\odot g_h\in\mathbb{R}^4$, $\nabla_{W_1}\ell = g_{f_1}x^\top\in\mathbb{R}^{4\times3}$, $\nabla_{b_1}\ell = g_{f_1}$.
>
> **Why:** Each gradient matrix must match the shape of the parameter matrix; the outer product of an upstream error vector and a saved activation vector always has the parameter matrix's shape.

### Question 2

Derive the scalar chain-rule backward pass for $f=\beta_2+\omega_2\cos[\beta_1+\omega_1\sin[\beta_0+\omega_0 x]]$ with loss $\ell=(f-y)^2$. Show $\partial\ell/\partial\omega_0$ using backprop variables and count how many times the cosine term is evaluated.

> [!success]- Show solution
> **Answer:** Define $f_0=\beta_0+\omega_0 x$, $h_1=\sin f_0$, $f_1=\beta_1+\omega_1 h_1$, $h_2=\cos f_1$, $f_2=\beta_2+\omega_2 h_2$. Then $g_{f_2}=2(f_2-y)$, $g_{h_2}=\omega_2 g_{f_2}$, $g_{f_1}=-\sin(f_1)\omega_2 g_{f_2}$, $g_{h_1}=\omega_1 g_{f_1}$, $g_{f_0}=\cos(f_0)\omega_1 g_{f_1}$, and $\partial\ell/\partial\omega_0 = g_{f_0}x = 2(f_2-y)\omega_2\omega_1 x\cos(f_0)(-\sin(f_1))$. Each intermediate activation is evaluated once and reused.
>
> **Why:** Backprop reuses the shared inner derivative terms; direct differentiation of the nested expression would expand a long product and recompute repeated terms for each parameter.

### Question 3

Starting from the variance recursion $\mathrm{Var}[f'_i]=\sigma_\Omega^2\sum_{j=1}^{D_h}\mathbb{E}[h_j^2]$, derive He initialization for ReLU and explain why the backward requirement differs when layers are not square.

> [!success]- Show solution
> **Answer:** For symmetric zero-mean pre-activations, ReLU zeros half the entries, so $\mathbb{E}[h_j^2]=\frac12\sigma_f^2$. Then $\sigma_{f'}^2=\frac12 D_h\sigma_\Omega^2\sigma_f^2$; preserving variance requires $\sigma_\Omega^2=2/D_h$. Backward multiplies by $\Omega^\top$ with dimension $D_{h'}$, giving $\sigma_\Omega^2=2/D_{h'}$ to preserve backward variance. When $D_h\ne D_{h'}$ both cannot hold; the compromise averages fans and gives $4/(D_h+D_{h'})$ for ReLU.
>
> **Why:** Forward sums $D_h$ terms (fan-in) while backward sums $D_{h'}$ terms (fan-out); a single weight matrix must serve both unless a compromise is chosen.

### Question 4

A 30-layer ReLU MLP with width 64 is initialized with $\mathcal{N}(0, 0.0005)$ weights and zero biases. Estimate the variance factor per layer at initialization and the approximate variance at the last layer relative to the input, and name the observed training symptom.

> [!success]- Show solution
> **Answer:** With ReLU, $\sigma_{f'}^2 = \frac12 D\sigma_\Omega^2\sigma_f^2 = \frac12\cdot64\cdot0.0005\,\sigma_f^2 = 0.016\,\sigma_f^2$ per layer. Over 30 layers the factor is $0.016^{30}\approx 10^{-54}$, so activations collapse to near zero by the last layer; gradients in early layers vanish similarly. Symptom: the loss barely decreases, early-layer gradients are numerically tiny, and the network behaves almost linearly with dead/negligible activations.
>
> **Why:** The correct He variance is $2/64=0.03125$; the chosen variance is about 64× too small, and exponential compounding across depth converts a modest per-layer error into complete vanishing.

### Question 5

Compare Xavier/Glorot and He initialization. For a layer with fan-in 512 and fan-out 128, give the standard deviations under each scheme (using the symmetric Xavier formula) and state which activation each targets.

> [!success]- Show solution
> **Answer:** He: $\sqrt{2/512}\approx0.0625$. Xavier: $\sqrt{2/(512+128)}=\sqrt{2/640}\approx0.0559$. Xavier targets symmetric, saturation-free activations such as tanh where $\mathbb{E}[h^2]=\sigma_f^2$ and balances forward and backward with $2/(\mathrm{fan}_{in}+\mathrm{fan}_{out})$ [4]. He targets ReLU and uses $2/\mathrm{fan}_{in}$ for forward variance because the rectifier halves second moments [5].
>
> **Why:** The extra factor of two in He compensates for rectified activations; using Xavier with ReLU halves the variance per layer on average because half the units are clipped.

### Question 6

You implement a manual backward pass in batch mode and get gradients that are exactly 3× larger than PyTorch's `cross_entropy` when batch size is 3. Is the code wrong? What should you check first?

> [!success]- Show solution
> **Answer:** Not necessarily — PyTorch's `cross_entropy` defaults to `reduction="mean"`, while a manual sum over the batch produces gradients 3× larger. Check the loss reduction used during the finite-difference or autograd comparison and align both (either use `reduction="sum"` or divide the manual loss by batch size). Only after reduction is aligned should remaining discrepancies be treated as transpose or mask bugs.
>
> **Why:** Scaling by batch size is a conventional reduction difference, not a derivative error; gradient checks must compare identical objectives and identical scalar losses.

### Question 7

Explain why a very deep network with residual shortcuts $h_{k+1}=h_k+\mathcal{F}[h_k]$ mitigates vanishing gradients even if the residual branch is initialized with small weights.

> [!success]- Show solution
> **Answer:** The Jacobian of the residual block with respect to its input is $I+\partial\mathcal{F}/\partial h_k$. The identity term gives every gradient a direct path to earlier layers without multiplying through many small-weight matrices, so $\partial\ell/\partial h_k$ stays $O(1)$ as long as the branch Jacobian is small; the model learns perturbations around the identity mapping rather than a full transform at each layer. This is the motivation for residual networks (He et al. 2015, Theme 2 Chapter 02).
>
> **Why:** Products of Jacobians with eigenvalues near one do not decay exponentially; the additive shortcut removes the requirement that every layer's Jacobian preserve norm, trading it for learning small residual corrections.

## References

[1] **Prince, S. J. D. (2023/2026).** *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4, chapter 7. — Primary source: training problem definition, derivative observations, scalar toy example, matrix backpropagation algorithm, algorithmic differentiation, vanishing/exploding gradients, and parameter initialization.

[2] **Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986).** *Learning representations by back-propagating errors.* Nature, 323, 533–536. DOI: 10.1038/323533a0. https://doi.org/10.1038/323533a0 — Landmark paper popularizing backpropagation as a practical way to learn internal representations in multilayer networks.

[3] **Goodfellow, I., Bengio, Y., Courville, A. (2016).** *Deep Learning.* MIT Press. ISBN 978-0-262-03561-3, chapter 6. — Modern reference on computational graphs, reverse-mode automatic differentiation, and backpropagation. https://www.deeplearningbook.org/

[4] **Glorot, X., Bengio, Y. (2010).** *Understanding the difficulty of training deep feedforward neural networks.* AISTATS 2010, PMLR 9, 249–256. https://proceedings.mlr.press/v9/glorot10a.html — Shows why improper initialization causes deep networks to train poorly and proposes variance-normalized initialization balancing fan-in and fan-out.

[5] **He, K., Zhang, X., Ren, S., Sun, J. (2015).** *Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification.* arXiv:1502.01852. https://arxiv.org/abs/1502.01852 — Introduces Kaiming/He initialization with $2/\mathrm{fan}_{in}$ scaling for rectifier networks.

[6] **Deisenroth, M. P., Faisal, A. A., Ong, C. S. (2020).** *Mathematics for Machine Learning.* Cambridge University Press. ISBN 978-1-108-45514-5. https://mml-book.github.io/ — Matrix calculus, probability, and variance identities used in the derivation.

**Next chapter:** Continue to [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization|01 — Performance, double descent, and regularization]].
