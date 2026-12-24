---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning, ISBN 978-1-63343-716-6 — Chapter 4"
  - "Ba, Kiros & Hinton (2016) — Layer Normalization"
  - "Zhang & Sennrich (2019) — Root Mean Square Layer Normalization"
  - "Hendrycks & Gimpel (2016) — Gaussian Error Linear Units (GELUs)"
  - "Shazeer (2020) — GLU Variants Improve Transformer"
  - "He et al. (2015) — Deep Residual Learning for Image Recognition"
  - "Vaswani et al. (2017) — Attention Is All You Need"
  - "Ioffe & Szegedy (2015) — Batch Normalization"
related:
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|02 — Coding attention mechanisms]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/02_Pretraining_Decoding_And_Weight_Loading|02 — Pretraining, decoding, and weight loading]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
tags:
  - ai
  - llm
  - gpt
  - transformer
  - architecture
  - pytorch
  - build-llm-from-scratch
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Implementing GPT from scratch

> Up: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Theme 2 — GPT pretraining and finetuning]] · Prev: [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|02 — Coding attention mechanisms]] · Next: [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/02_Pretraining_Decoding_And_Weight_Loading|02 — Pretraining, decoding, and weight loading]]

> [!abstract] Abstract
> A decoder-only GPT model is a stack of identical transformer blocks wrapped by token and positional embeddings, a final normalization, and a vocabulary projection that emits one logit vector per token position [1]. Raschka's Chapter 4 assembles this architecture from LayerNorm [2], GELU [4], a 4× feed-forward expansion, residual shortcuts [6], and causal multi-head attention [7], reproducing the 124-million-parameter GPT-2-small configuration. The chapter derives the exact parameter budget (163,009,536 untied parameters versus 124,412,160 with weight tying and relative to the original 117M report) and implements greedy autoregressive generation that maps logits to tokens one step at a time. This note also contrasts LayerNorm with RMSNorm [3] and BatchNorm [8], GELU with SwiGLU [5], and Pre-LN with Post-LN transformer blocks, making the design alternatives explicit before pretraining begins.

**In one sentence:** A GPT is token embeddings plus positional embeddings, repeated Pre-LN transformer blocks with causal attention and 4× GELU feed-forward networks linked by residual shortcuts, a final LayerNorm, and a vocabulary head that generates text one argmax token at a time.

**If you remember only one thing:** The transformer block preserves the shape `[batch, tokens, emb_dim]` end-to-end, and its residual plus normalization placement—not its raw parameter count—is what makes a 12-layer stack trainable.

> [!info] New to transformer architecture?
> Think of a GPT as a relay of editors working on a manuscript where every word sits on its own index card. Each transformer block does two things: the attention step lets every card read the cards before it, and the feed-forward step lets each card rewrite its own notes. The residual connection is a photocopy of the card made before editing, added back afterward so no original information is ever lost in transit. Normalization keeps every card's numbers in a well-behaved range, and the final linear head scores every possible next word on the vocabulary list.

The dataflow in Figure 1 is the entire chapter in one picture. Every later implementation detail is a precise answer to "what exactly happens inside one of these boxes, and how many numbers are stored in it?"

```mermaid
flowchart TB
    A["Input token IDs<br/>shape: batch x tokens"] --> B["Token embedding<br/>vocab x emb_dim"]
    A --> C["Positional embedding<br/>context x emb_dim"]
    B --> D["Add + dropout<br/>batch x tokens x emb_dim"]
    C --> D
    D --> E["Transformer block 1<br/>Pre-LN causal attention + 4x GELU FFN + residuals"]
    E --> F["Transformer block 2 ... N<br/>repeated n_layers times"]
    F --> G["Final LayerNorm"]
    G --> H["Output head<br/>emb_dim -> vocab_size, no bias"]
    H --> I["Logits<br/>batch x tokens x vocab_size"]
    I --> J["Take last position,<br/>softmax, argmax, append token"]
    J --> A
```

*Figure 1: The complete GPT forward and autoregressive generation loop. The model maps token IDs to one vocabulary-sized logit vector per position; a generation step selects the last position's next token and appends it to the context [1].*

## 1. The GPT-2 configuration and tensor contract

Raschka starts with a top-down placeholder (`DummyGPTModel`) so that the input and output shapes are fixed before the internals are implemented [1]. The model accepts a batch of integer token IDs of shape $[B, T]$ and returns logits of shape $[B, T, V]$ where $V = 50{,}257$ is the byte-pair-encoding vocabulary size of GPT-2. The small GPT-2 configuration is a seven-field dictionary whose values are the architecture's only hyperparameters.

```python
import torch
import torch.nn as nn

GPT_CONFIG_124M = {
    "vocab_size": 50257,      # GPT-2 BPE vocabulary
    "context_length": 1024,   # maximum positional index
    "emb_dim": 768,           # residual stream width
    "n_heads": 12,            # attention heads per block
    "n_layers": 12,           # repeated transformer blocks
    "drop_rate": 0.1,         # dropout during training
    "qkv_bias": False,        # bias in Q/K/V projections (True for OpenAI weights)
}

torch.manual_seed(123)
token_ids = torch.stack([
    torch.tensor([6109, 3626, 6100, 345]),   # "Every effort moves you"
    torch.tensor([6109, 1110, 6622, 257]),   # "Every day holds a"
])
```

Each field has an exact architectural meaning: `vocab_size` fixes the number of token embeddings and the output logit dimension, `context_length` bounds the positional embedding table and the causal mask, `emb_dim` is the width $d_{\text{model}}$ of every residual stream vector, `n_heads` divides $d_{\text{model}}$ into equal head projections, `n_layers` is the depth, `drop_rate` controls regularization in embeddings, attention, and residual branches, and `qkv_bias` toggles bias terms in the three query/key/value linear maps [1]. Keeping these names explicit avoids the silent shape errors that dominate LLM implementation bugs.

> [!note] Formal definition — The GPT forward contract
> For a batch of token indices $\mathbf{X} \in \{0,\dots,V-1\}^{B\times T}$ with $T \le T_{\max}$:
>
> $$\mathbf{H}^{(0)} = \mathrm{Dropout}\!\left(\mathbf{E}_{\text{tok}}[\mathbf{X}] + \mathbf{E}_{\text{pos}}[0:T]\right), \qquad \mathbf{H}^{(\ell)} = \mathrm{Block}_\ell(\mathbf{H}^{(\ell-1)}), \qquad \mathbf{Z} = \mathbf{H}^{(L)} \mathbf{W}_{\text{out}}^{\top}$$
>
> where $\mathbf{E}_{\text{tok}}\in\mathbb{R}^{V\times d}$, $\mathbf{E}_{\text{pos}}\in\mathbb{R}^{T_{\max}\times d}$, $L = \text{n\_layers}$, and $\mathbf{Z}\in\mathbb{R}^{B\times T\times V}$ are the logits before normalization.
>
> - $B$: batch size; $T$: number of tokens in the supplied context; $V$: vocabulary size.
> - $\mathbf{E}_{\text{tok}}$: learned token embedding matrix; $\mathbf{E}_{\text{pos}}$: learned absolute positional embedding matrix (GPT-2 uses learned positions, not RoPE).
> - $\mathbf{H}^{(\ell)}\in\mathbb{R}^{B\times T\times d}$: residual-stream activations after block $\ell$; width $d$ never changes between blocks.
> - $\mathbf{W}_{\text{out}}\in\mathbb{R}^{V\times d}$: output head without bias; when weight tying is active, $\mathbf{W}_{\text{out}} = \mathbf{E}_{\text{tok}}$.

The positional embedding is indexed with `torch.arange(seq_len)` in the forward pass, so relative position is represented by absolute position IDs 0 through $T-1$ [1]. A forward pass through the placeholder already returns `torch.Size([2, 4, 50257])` for the two four-token inputs; every subsequent section replaces one placeholder with a trainable component while preserving this shape contract.

## 2. Layer normalization and its modern variants

Deep stacks suffer from vanishing or exploding gradients: without intervention, the scale and mean of activations drift across layers and training becomes brittle [1]. Layer normalization [2] stabilizes each token vector independently by centering and rescaling its features, then applying a learned element-wise affine transform. Because it normalizes across the feature dimension rather than the batch dimension, it works for any batch size and is well suited to distributed and memory-constrained training [1][2].

> [!note] Formal definition — Layer normalization
> For a feature vector $\mathbf{x}\in\mathbb{R}^{d}$ corresponding to one token, with learnable scale $\boldsymbol{\gamma}\in\mathbb{R}^{d}$ and shift $\boldsymbol{\beta}\in\mathbb{R}^{d}$:
>
> $$\mu = \frac{1}{d}\sum_{j=1}^{d} x_j, \qquad \sigma^{2} = \frac{1}{d}\sum_{j=1}^{d}(x_j-\mu)^{2}, \qquad \mathrm{LN}(\mathbf{x}) = \boldsymbol{\gamma}\odot\frac{\mathbf{x}-\mu}{\sqrt{\sigma^{2}+\varepsilon}} + \boldsymbol{\beta}.$$
>
> - $d$: embedding width (`emb_dim`); $\varepsilon = 10^{-5}$: numerical stabilizer preventing division by zero.
> - $\mu, \sigma^2$: per-token feature mean and biased variance (denominator $d$, not $d-1$, matching GPT-2's TensorFlow implementation) [1].
> - $\boldsymbol{\gamma}, \boldsymbol{\beta}$: trainable per-feature scale and shift, initialized to ones and zeros.
> - The normalization acts independently on each token and each batch element.

The code below implements both the reusable module and the RMSNorm variant used by modern LLMs [3]. Note that `unbiased=False` is a deliberate compatibility choice: for $d = 768$ the difference between dividing by $d$ and $d-1$ is tiny, but matching the pretrained normalization statistics matters when loading OpenAI weights [1].

```python
class LayerNorm(nn.Module):
    def __init__(self, emb_dim, eps=1e-5):
        super().__init__()
        self.eps = eps
        self.scale = nn.Parameter(torch.ones(emb_dim))
        self.shift = nn.Parameter(torch.zeros(emb_dim))

    def forward(self, x):
        mean = x.mean(dim=-1, keepdim=True)
        var = x.var(dim=-1, keepdim=True, unbiased=False)
        norm_x = (x - mean) / torch.sqrt(var + self.eps)
        return self.scale * norm_x + self.shift

class RMSNorm(nn.Module):
    def __init__(self, emb_dim, eps=1e-6):
        super().__init__()
        self.eps = eps
        self.scale = nn.Parameter(torch.ones(emb_dim))

    def forward(self, x):
        rms = torch.sqrt(x.pow(2).mean(dim=-1, keepdim=True) + self.eps)
        return self.scale * (x / rms)

torch.manual_seed(123)
batch = torch.randn(2, 5)
layer = nn.Sequential(nn.Linear(5, 6), nn.ReLU())
out = layer(batch)                          # shape [2, 6]
print("mean:", out.mean(dim=-1, keepdim=True).squeeze())
print("var: ", out.var(dim=-1, unbiased=False, keepdim=True).squeeze())
ln = LayerNorm(5)                           # matches batch's 5 features
out_ln = ln(batch)
print("normalized mean:", out_ln.mean(dim=-1, keepdim=True).squeeze())
print("normalized var: ", out_ln.var(dim=-1, unbiased=False, keepdim=True).squeeze())
```

A worked numeric example from the book pins down the normalization arithmetic [1]. The ReLU output for the first example is $\mathbf{x} = [0.2260, 0.3470, 0.0000, 0.2216, 0.0000, 0.0000]$ with $\mu = 0.1324$ and $\sigma^2 = 0.0231$. Subtracting the mean and dividing by $\sqrt{0.0231} \approx 0.1520$ yields $[0.6159, 1.4126, -0.8719, 0.5872, -0.8719, -0.8719]$, which has mean zero and variance one. Adding $\varepsilon$ to the variance slightly shrinks the magnitude only when $\sigma^2$ is near zero, which is exactly where the stabilizer is needed.

*Table 1: Normalization variants used in transformer stacks.*

| Property | LayerNorm [2] | RMSNorm [3] | BatchNorm [8] |
|---|---|---|---|
| Normalization axis | Features, per token | Features, per token | Batch, per feature |
| Centering (mean subtraction) | Yes | No | Yes (running mean) |
| Learnable parameters | Scale $\gamma$, shift $\beta$ | Scale $\gamma$ only | Scale $\gamma$, shift $\beta$ |
| Batch-size dependence | None | None | Strong in train mode |
| Main cost saved vs LayerNorm | — | Skips mean and shift | — |
| Typical use | GPT-2, BERT, original transformers | LLaMA-family, modern LLMs [3] | CNNs, older vision models |

RMSNorm drops the mean-centering and shift term, computing $\mathrm{RMSNorm}(\mathbf{x}) = \boldsymbol{\gamma}\odot \mathbf{x}/\sqrt{\frac{1}{d}\sum_j x_j^2 + \varepsilon}$. Zhang and Sennrich show this simplification preserves most of LayerNorm's training stabilization while reducing computation and parameters [3]; the trade-off is inconvenient for loading a GPT-2 checkpoint trained with full LayerNorm, which is why the GPT-2 implementation keeps `scale` and `shift`.

> [!question]- Think first: Why does LayerNorm compute statistics across the 768 features of a single token rather than across the batch?
> **Solution:** Each token's feature vector is normalized independently, so the result does not depend on batch size, padding, or which examples share a batch. This makes training and inference stable when batch sizes vary (for example, one sequence during generation) and avoids cross-example leakage, which is why transformer language models universally use feature-wise normalization [2][8].

## 3. GELU activations and the feed-forward block

The original transformer and GPT-2 do not use ReLU inside the feed-forward network; they use the Gaussian Error Linear Unit (GELU) [1][4]. GELU weights each input by the probability that a standard Gaussian variable is smaller than it, $\mathrm{GELU}(x) = x\,\Phi(x)$, where $\Phi$ is the standard normal CDF [4]. The exact CDF is rarely evaluated in model code; implementations use the tanh approximation that GPT-2 was trained with [1][4].

$$\mathrm{GELU}(x) = x\,\Phi(x) \;\approx\; 0.5\,x\left(1 + \tanh\!\left(\sqrt{\frac{2}{\pi}}\left(x + 0.044715\,x^{3}\right)\right)\right).$$

- $x$: pre-activation scalar or tensor element.
- $\Phi(x)$: standard normal cumulative distribution function, $\tfrac{1}{2}(1+\mathrm{erf}(x/\sqrt{2}))$.
- The cubic correction coefficient $0.044715$ and $\sqrt{2/\pi}$ are the constants used in the original GPT-2 implementation [1].

Unlike ReLU, which is exactly zero for all $x < 0$, GELU is smooth and has a small non-zero negative lobe; this gives gradients for negatively pre-activated units and removes the sharp corner at zero, which can ease optimization in deep stacks [1][4]. SwiGLU, introduced by Shazeer, generalizes the idea to gated linear units: $\mathrm{SwiGLU}(\mathbf{x}) = \mathrm{Swish}(\mathbf{x}\mathbf{W})\otimes(\mathbf{x}\mathbf{V})$ with $\mathrm{Swish}(z) = z\,\sigma(z)$ [5]. LLaMA-family models adopt SwiGLU with three linear projections and a $\tfrac{8}{3}d$ hidden width to keep parameter count comparable to a 4× two-layer GELU block [5][9].

```python
class GELU(nn.Module):
    def forward(self, x):
        return 0.5 * x * (1.0 + torch.tanh(
            torch.sqrt(torch.tensor(2.0 / torch.pi))
            * (x + 0.044715 * torch.pow(x, 3))
        ))

class FeedForward(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.layers = nn.Sequential(
            nn.Linear(cfg["emb_dim"], 4 * cfg["emb_dim"]),
            GELU(),
            nn.Linear(4 * cfg["emb_dim"], cfg["emb_dim"]),
        )

    def forward(self, x):
        return self.layers(x)

cfg = {"emb_dim": 768}
ffn = FeedForward(cfg)
print(ffn(torch.rand(2, 3, 768)).shape)  # torch.Size([2, 3, 768])
```

The feed-forward block expands each token vector from $d$ to $4d$, applies GELU element-wise, and contracts back to $d$ [1]. For GPT-2-small, $d = 768$ and the hidden width is $3072$; the two linear layers therefore contain

$$(768 \times 3072 + 3072) + (3072 \times 768 + 768) = 2{,}362{,}368 + 2{,}360{,}064 = 4{,}722{,}432 \text{ parameters.}$$

Because input and output shapes are identical, the block can be inserted anywhere in the residual stream without reshaping; attention mixes information across token positions, while the feed-forward network transforms each position independently [1]. The 4× expansion is the main source of model capacity per block: it is twice as large as the untied attention projections for the same $d$.

*Table 2: Activation and gating choices in transformer feed-forward blocks.*

| Activation / block | Formula | Parameters per block at $d=768$ | Notes |
|---|---|---|---|
| ReLU FFN | $\max(0, \mathbf{x}\mathbf{W}_1)$ | $4.72\text{M}$ (same shape, 4× width) | Piecewise linear, zero gradient for $x<0$ [1] |
| GELU FFN (GPT-2) | $\mathrm{GELU}(\mathbf{x}\mathbf{W}_1)\mathbf{W}_2$ | $4{,}722{,}432$ | Smooth ReLU approximation; 4× expansion [1][4] |
| SwiGLU FFN | $\mathrm{Swish}(\mathbf{x}\mathbf{W}_1)\otimes(\mathbf{x}\mathbf{W}_3)$ then $\mathbf{W}_2$ | $3 \times 768 \times 2048 \approx 4.72\text{M}$ if hidden $\approx \tfrac{8}{3}d$ | Three matrices; strong empirical gains [5][9] |

> [!question]- Think first: A layer has input width 768 and hidden width 3072. If you replace its GELU with SwiGLU but keep two linear matrices, what actually changes, and why does SwiGLU need three?
> **Solution:** With only two matrices there is no separate gate branch; SwiGLU computes two parallel projections, one passed through Swish and one linear, multiplies them element-wise, and projects back, so it requires three matrices. To match the parameter budget of a 4× GELU block, the gated hidden width is reduced to roughly $\tfrac{8}{3}d$ [5].

## 4. Residual shortcut connections

Stacking nonlinear layers causes gradients to shrink exponentially during backpropagation, a phenomenon called vanishing gradients [1]. Residual (shortcut) connections, introduced for very deep convolutional networks by He et al. [6], add a layer's input to its output: $\mathbf{y} = \mathbf{x} + F(\mathbf{x})$. Backpropagation then gives

$$\frac{\partial \mathcal{L}}{\partial \mathbf{x}} = \frac{\partial \mathcal{L}}{\partial \mathbf{y}}\left(\mathbf{I} + \frac{\partial F}{\partial \mathbf{x}}\right),$$

- $\mathbf{x}$: block input; $\mathbf{y}$: block output; $F$: the learned sublayer.
- $\mathbf{I}$: identity term that provides an unobstructed gradient path straight back to earlier layers.
- $\partial F/\partial\mathbf{x}$: Jacobian of the learned branch, which can be small but is now added to identity rather than multiplied by it.

Raschka demonstrates the effect with a five-layer MLP whose weights are initialized identically with and without shortcuts [1]. Without shortcuts, the mean absolute weight gradient falls from $5.05\times10^{-3}$ at the last layer to $2.02\times10^{-4}$ at the first, a roughly 25× attenuation. With shortcuts enabled, the first layer's mean absolute gradient is $0.222$ and the last layer's is $1.326$; the gradient no longer collapses toward the input. This is why every GPT block places residual connections around both attention and the feed-forward network [1][6].

```python
class ExampleDeepNeuralNetwork(nn.Module):
    def __init__(self, layer_sizes, use_shortcut):
        super().__init__()
        self.use_shortcut = use_shortcut
        self.layers = nn.ModuleList([
            nn.Sequential(nn.Linear(layer_sizes[i], layer_sizes[i + 1]), GELU())
            for i in range(len(layer_sizes) - 1)
        ])

    def forward(self, x):
        for layer in self.layers:
            out = layer(x)
            x = x + out if self.use_shortcut and out.shape == x.shape else out
        return x

def print_gradients(model, x):
    target = torch.tensor([0.0]).unsqueeze(0)
    loss = nn.MSELoss()(model(x), target)
    loss.backward()
    for name, param in model.named_parameters():
        if "weight" in name:
            print(f"{name}: mean |grad| = {param.grad.abs().mean().item():.6f}")
```

**Bad:** inserting a projection or normalization on the shortcut branch itself inside every residual addition, for example `x = LayerNorm(x) + sublayer(x)`, without a clear normalization scheme, which removes the clean identity path that residual learning depends on.

**Good:** keep the shortcut as an unmodified copy of the block input, apply normalization inside the branch before the sublayers (Pre-LN), and add the branch output back to the untouched residual stream [1][6].

> [!warning] Production / technical rigor note
> Residual connections explain why transformer depth scales: the identity path keeps gradients alive, but it also means the residual stream's variance grows with depth unless normalization is placed carefully. Modern implementations also use residual scaling or carefully initialized output projections (for example, scaling the second feed-forward projection by $1/\sqrt{2L}$ at initialization) to control this growth; Raschka's minimal `GPTModel` omits such tricks because 12 layers train stably with standard initialization and Pre-LN [1].

## 5. The transformer block: Pre-LN versus Post-LN

A transformer block combines causal multi-head attention, the feed-forward network, two LayerNorms, dropout, and two residual additions while preserving tensor shape [1]. The crucial design choice is *where* normalization sits relative to the residual branch. GPT-2 and most modern LLMs use Pre-LayerNorm, where normalization is applied to the input before attention and before the feed-forward network [1]. The original transformer of Vaswani et al. applied normalization after each sublayer's residual addition, known as Post-LayerNorm [7].

> [!note] Formal definition — Pre-LN transformer block
> With sublayer functions $A$ (causal multi-head attention) and $F$ (feed-forward network), normalization $\mathrm{LN}$, and dropout $D$:
>
> $$\mathbf{u} = \mathbf{x} + D\!\left(A(\mathrm{LN}_1(\mathbf{x}))\right), \qquad \mathbf{y} = \mathbf{u} + D\!\left(F(\mathrm{LN}_2(\mathbf{u}))\right).$$
>
> - $\mathbf{x}\in\mathbb{R}^{T\times d}$: block input; $\mathbf{y}\in\mathbb{R}^{T\times d}$: block output.
> - $\mathrm{LN}_1, \mathrm{LN}_2$: layer normalizations inside each branch, so the identity path never passes through a normalization.
> - $D$: dropout applied to the branch output before the residual addition; disabled in `eval()` mode.
> - In Post-LN, the equations instead read $\mathbf{u} = \mathrm{LN}_1(\mathbf{x} + D(A(\mathbf{x})))$ and $\mathbf{y} = \mathrm{LN}_2(\mathbf{u} + D(F(\mathbf{u})))$.

*Table 3: Pre-LN versus Post-LN transformer blocks.*

| Aspect | Pre-LN (GPT-2, modern LLMs) | Post-LN (original transformer [7]) |
|---|---|---|
| Normalization position | Before attention and FFN | After residual addition of each sublayer |
| Gradient through residual stream | Identity path unobstructed | Every residual sum passes through LN |
| Training stability at depth | Stable with standard init; often no warmup required | Sensitive to depth and learning rate; typically requires warmup |
| Final output normalization | Required (`final_norm` before head) | Already normalized at block output |
| Typical usage | GPT-2/3, LLaMA, most decoder-only LLMs | Original encoder-decoder transformer [7] |

Figure 2 shows the block dataflow for Pre-LN. The two normalization layers act only inside their branches; the residual stream carries the original signal forward and adds each branch's contribution.

```mermaid
flowchart TB
    X["Input x: tokens x d"] --> N1["LayerNorm 1"]
    X --> R1["Residual shortcut (identity)"]
    N1 --> ATT["Causal multi-head attention"]
    ATT --> D1["Dropout"]
    D1 --> ADD1["Add"]
    R1 --> ADD1
    ADD1 --> U["Intermediate u"]
    U --> N2["LayerNorm 2"]
    U --> R2["Residual shortcut (identity)"]
    N2 --> FFN["Feed-forward: d -> 4d -> d with GELU"]
    FFN --> D2["Dropout"]
    D2 --> ADD2["Add"]
    R2 --> ADD2
    ADD2 --> Y["Output y: tokens x d"]
```

*Figure 2: Pre-LayerNorm transformer block. Normalization acts inside each branch so the residual identity path carries gradients and unnormalized signal directly from block input to block output [1][6].*

```python
class TransformerBlock(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.att = MultiHeadAttention(
            d_in=cfg["emb_dim"],
            d_out=cfg["emb_dim"],
            context_length=cfg["context_length"],
            dropout=cfg["drop_rate"],
            num_heads=cfg["n_heads"],
            qkv_bias=cfg["qkv_bias"],
        )
        self.ff = FeedForward(cfg)
        self.norm1 = LayerNorm(cfg["emb_dim"])
        self.norm2 = LayerNorm(cfg["emb_dim"])
        self.drop_resid = nn.Dropout(cfg["drop_rate"])

    def forward(self, x):
        shortcut = x
        x = self.norm1(x)
        x = self.att(x)
        x = self.drop_resid(x)
        x = x + shortcut

        shortcut = x
        x = self.norm2(x)
        x = self.ff(x)
        x = self.drop_resid(x)
        x = x + shortcut
        return x
```

Passing a random tensor of shape `[2, 4, 768]` through one block returns `[2, 4, 768]`; the physical shape is unchanged while every output vector has been re-encoded with contextual information from preceding tokens [1]. Before counting the full model, it helps to count one block: the attention module has $3 \times 768^2 + (768^2 + 768) = 2{,}360{,}064$ parameters when `qkv_bias=False` and `out_proj` has its default bias, the feed-forward module has $4{,}722{,}432$, and the two LayerNorms add $2 \times (768 + 768) = 3{,}072$, for $7{,}085{,}568$ parameters per block.

> [!question]- Think first: Why is Post-LN harder to train at 24 or 48 layers than a 12-layer model, even when both use residual connections?
> **Solution:** In Post-LN every residual addition is immediately normalized, so the backward path still passes through normalization Jacobians at every layer and the output scale is coupled to residual growth. Pre-LN leaves an additive identity path unnormalized through all blocks and moves normalization into the branch, which keeps gradients well-scaled as depth grows [1][7].

## 6. Assembling GPTModel and counting parameters

With the block complete, `GPTModel` is a compact wrapper: token and positional embedding tables, embedding dropout, a sequential stack of `n_layers` transformer blocks, a final LayerNorm, and a bias-free linear output head from `emb_dim` to `vocab_size` [1]. The full self-contained implementation below includes the causal `MultiHeadAttention` from the attention chapter so the file can be executed as written.

```python
class MultiHeadAttention(nn.Module):
    def __init__(self, d_in, d_out, context_length, dropout, num_heads, qkv_bias=False):
        super().__init__()
        assert d_out % num_heads == 0, "d_out must be divisible by num_heads"
        self.d_out = d_out
        self.num_heads = num_heads
        self.head_dim = d_out // num_heads
        self.W_query = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_key = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_value = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.out_proj = nn.Linear(d_out, d_out)
        self.dropout = nn.Dropout(dropout)
        self.register_buffer(
            "mask",
            torch.triu(torch.ones(context_length, context_length), diagonal=1),
            persistent=False,
        )

    def forward(self, x):
        b, num_tokens, _ = x.shape
        q = self.W_query(x).view(b, num_tokens, self.num_heads, self.head_dim).transpose(1, 2)
        k = self.W_key(x).view(b, num_tokens, self.num_heads, self.head_dim).transpose(1, 2)
        v = self.W_value(x).view(b, num_tokens, self.num_heads, self.head_dim).transpose(1, 2)
        scores = q @ k.transpose(2, 3)
        mask = self.mask.bool()[:num_tokens, :num_tokens]
        scores = scores.masked_fill(mask, -torch.inf)
        weights = self.dropout(torch.softmax(scores / self.head_dim ** 0.5, dim=-1))
        context = (weights @ v).transpose(1, 2).contiguous().view(b, num_tokens, self.d_out)
        return self.out_proj(context)

class GPTModel(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.tok_emb = nn.Embedding(cfg["vocab_size"], cfg["emb_dim"])
        self.pos_emb = nn.Embedding(cfg["context_length"], cfg["emb_dim"])
        self.drop_emb = nn.Dropout(cfg["drop_rate"])
        self.trf_blocks = nn.Sequential(
            *[TransformerBlock(cfg) for _ in range(cfg["n_layers"])]
        )
        self.final_norm = LayerNorm(cfg["emb_dim"])
        self.out_head = nn.Linear(cfg["emb_dim"], cfg["vocab_size"], bias=False)

    def forward(self, in_idx):
        _, seq_len = in_idx.shape
        tok_embeds = self.tok_emb(in_idx)
        pos_ids = torch.arange(seq_len, device=in_idx.device)
        x = tok_embeds + self.pos_emb(pos_ids)
        x = self.drop_emb(x)
        x = self.trf_blocks(x)
        x = self.final_norm(x)
        return self.out_head(x)

torch.manual_seed(123)
model = GPTModel(GPT_CONFIG_124M)
logits = model(token_ids)
print(logits.shape)  # torch.Size([2, 4, 50257])
```

Counting parameters by hand exposes an apparent paradox that Raschka highlights [1]: `sum(p.numel() for p in model.parameters())` returns **163,009,536**, not 124 million. The discrepancy is the output head, whose weight matrix has shape $[50257, 768]$ and therefore duplicates the token embedding matrix's $50257 \times 768 = 38{,}597{,}376$ parameters.

> [!note] Formal definition — Exact GPT-2-small parameter budget
> With $V=50{,}257$, $d=768$, $T_{\max}=1024$, and $L=12$:
>
> $$P_{\text{untied}} = \underbrace{Vd}_{\text{token emb}} + \underbrace{T_{\max}d}_{\text{pos emb}} + L\underbrace{\left((4d^2 + d) + (8d^2 + 5d) + 4d\right)}_{\text{attention + FFN + 2 LN}} + \underbrace{2d}_{\text{final LN}} + \underbrace{Vd}_{\text{output head}}.$$
>
> - $Vd$: token embedding table; $T_{\max}d$: positional embedding table; $L$: number of transformer blocks; $d$: embedding width.
> - Per block with `qkv_bias=False`: attention $(4d^2 + d)$, feed-forward $(8d^2 + 5d)$, and two LayerNorms $4d$; summed this is $12d^2 + 10d = 7{,}085{,}568$ at $d=768$.
> - Concretely: $38{,}597{,}376 + 786{,}432 + 12(7{,}085{,}568) + 1{,}536 + 38{,}597{,}376 = 163{,}009{,}536$. Weight tying sets $\mathbf{W}_{\text{out}} = \mathbf{E}_{\text{tok}}$, removing one $Vd$ matrix and leaving $163{,}009{,}536 - 38{,}597{,}376 = 124{,}412{,}160$ unique parameters.

*Table 4: Exact parameter breakdown of the untied 124M-class GPT model.*

| Component | Shape / formula | Parameters |
|---|---|---|
| Token embedding | $50257 \times 768$ | 38,597,376 |
| Positional embedding | $1024 \times 768$ | 786,432 |
| Attention per block (`qkv_bias=False`) | $3 \cdot 768^2 + (768^2 + 768)$ | 2,360,064 |
| Feed-forward per block | $(768 \cdot 3072 + 3072) + (3072 \cdot 768 + 768)$ | 4,722,432 |
| Two LayerNorms per block | $2 \times 2 \times 768$ | 3,072 |
| All 12 blocks | $12 \times 7{,}085{,}568$ | 85,026,816 |
| Final LayerNorm | $2 \times 768$ | 1,536 |
| Output head (untied) | $50257 \times 768$, no bias | 38,597,376 |
| **Total (separate embeddings)** | sum of rows above | **163,009,536** |
| **Total with weight tying** | minus one $50257 \times 768$ matrix | **124,412,160** |

The original GPT-2 report quoted 117M parameters, later corrected to about 124M, and the table explains the exact 124,412,160 figure [1]. Tying weights halves embedding-related memory and forces the input and output token representations to share one geometry; Raschka notes that in practice separate input/output embeddings often train better, and modern LLMs commonly keep them untied [1]. When OpenAI's pretrained weights are loaded in the next note, `qkv_bias` flips to `True`, adding $3 \times 768 = 2{,}304$ parameters per block ($12 \times 2{,}304 = 27{,}648$ total) and moving the tied count to 124,439,808 and the untied count to 163,037,184. At 4 bytes per 32-bit float, the 163,009,536 untied parameters occupy

$$163{,}009{,}536 \times 4 / (1024^2) = 621.83\ \text{MB},$$

which is why even a small LLM is large in memory compared with its source code [1].

*Table 5: GPT-2 model sizes implemented by the same `GPTModel` class with different configs [1].*

| Model | `emb_dim` | `n_layers` | `n_heads` | Reported parameters |
|---|---|---|---|---|
| GPT-2 small | 768 | 12 | 12 | 124M tied (163M untied) |
| GPT-2 medium | 1024 | 24 | 16 | 355M |
| GPT-2 large | 1280 | 36 | 20 | 774M |
| GPT-2 XL | 1600 | 48 | 25 | 1558M |

> [!warning] Production / technical rigor note
> Chapter 4 uses 1,024-token context length to define `GPT_CONFIG_124M`, while the pretraining walkthrough in the next chapter reduces `context_length` to 256 for laptop-friendly training and later restores 1,024 when loading OpenAI weights [1]. Checkpointed weights and position embedding shapes are tied to `context_length`; a mismatch raises a shape error in `pos_emb` or silently changes positional behavior. The reported GPT-2 sizes in Chapter 4 (345M, 762M, 1542M) and Chapter 5 (355M, 774M, 1558M) differ by rounding/correction; always compute the exact count from the config for a given checkpoint.

The bias accounting above is small compared with the embedding matrices, but it is exactly the kind of mismatch that breaks checkpoint loading later.

> [!question]- Think first: Why does increasing `qkv_bias` from `False` to `True` add exactly 2,304 parameters per transformer block?
> **Solution:** Each of the three Q, K, and V linear projections gains one bias vector of length 768, while the output projection already has a bias in this implementation and LayerNorm parameters do not change. Thus $3 \times 768 = 2{,}304$ parameters per block, or 27,648 across 12 blocks. The flag exists mainly for compatibility with OpenAI's GPT-2 checkpoints.

## 7. Autoregressive greedy generation

Generation treats the trained model as a conditional next-token distribution. Given a context $\mathbf{x}_{1:t}$, the model produces logits at the final position, softmax converts them to probabilities, and the next token is chosen. In greedy decoding the choice is $\hat{x}_{t+1} = \arg\max_v \mathrm{softmax}(\mathbf{z}_{t})_v$, which equals $\arg\max_v z_{t,v}$ because softmax is strictly monotonic [1]. The new token is appended to the context and the loop repeats until `max_new_tokens` tokens have been produced.

```python
@torch.no_grad()
def generate_text_simple(model, idx, max_new_tokens, context_size):
    for _ in range(max_new_tokens):
        idx_cond = idx[:, -context_size:]
        logits = model(idx_cond)
        logits = logits[:, -1, :]
        probas = torch.softmax(logits, dim=-1)
        idx_next = torch.argmax(probas, dim=-1, keepdim=True)
        idx = torch.cat((idx, idx_next), dim=1)
    return idx

model.eval()
start = torch.tensor([15496, 11, 314, 716]).unsqueeze(0)  # "Hello, I am"
out = generate_text_simple(model, start, max_new_tokens=6, context_size=1024)
print(out.shape)  # torch.Size([1, 10])
```

The context crop `idx[:, -context_size:]` is mandatory once the sequence exceeds the model's positional table: feeding more than `context_length` tokens would index past the learned position embeddings [1]. Calling `model.eval()` disables dropout; failing to do so makes sampling stochastic even for greedy decoding and wastes computation. With randomly initialized weights, the output is gibberish (the book's run produces "Hello, I am Featureiman Byeswick..."), which is expected because no training has occurred yet [1].

```mermaid
flowchart LR
    S["Start context<br/>Hello , I am"] --> E["Encode to token IDs"]
    E --> M["Forward pass<br/>crop to context_length"]
    M --> L["Take last-position logits"]
    L --> P["Softmax over vocabulary"]
    P --> G["Argmax = next token ID"]
    G --> A["Append token to context"]
    A --> Q{"max_new_tokens<br/>reached?"}
    Q -- "No" --> M
    Q -- "Yes" --> D["Decode token IDs to text"]
```

*Figure 3: Greedy autoregressive generation loop. Each iteration runs one forward pass on the current context, selects the most probable next token, and feeds it back as input [1].*

Greedy decoding is deterministic and easy to analyze, but it is not the only decoding rule: temperature scaling, top-k filtering, and nucleus sampling in the next note trade determinism for diversity and are critical for avoiding verbatim training-set memorization after pretraining [1].

## Key takeaways

- `GPT_CONFIG_124M` fixes vocabulary, context length, residual width $d=768$, 12 heads, 12 blocks, dropout, and QKV bias; every block preserves shape $[B,T,d]$ and the model returns logits $[B,T,V]$.
- LayerNorm normalizes each token's features independently with learned `scale` and `shift`, uses biased variance for GPT-2 compatibility, and is replaced by lighter RMSNorm in modern LLMs [2][3].
- GELU is a smooth, non-zero-for-negatives alternative to ReLU [4]; GPT-2's feed-forward block expands $d \to 4d \to d$ with GELU and holds 4,722,432 parameters at $d=768$.
- Residual shortcuts add the untouched block input to each sublayer output, preventing vanishing gradients and enabling deep stacks [6].
- GPT-2 uses Pre-LN transformer blocks: normalization sits inside attention and feed-forward branches, while the residual identity path stays unnormalized [1].
- The untied model has 163,009,536 parameters (621.83 MB in FP32); weight tying removes the duplicate 38,597,376-parameter output matrix and yields the canonical 124,412,160-parameter GPT-2-small count [1].
- Greedy generation crops context to `context_length`, takes the last-position logits, selects the argmax token, appends it, and repeats; untrained weights produce gibberish until pretraining [1].

## Chapter exam

Pass bar: answer all questions without consulting the notes, and verify any code on a small config; this exam aligns with the solo pass standard in [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

Compute the total number of parameters in one transformer block of a model with `emb_dim=512`, `n_heads=8`, `qkv_bias=False`, and a 4× GELU feed-forward network with bias on all linear layers, including two LayerNorms with scale and shift. Show the arithmetic.

> [!success]- Show solution
> **Answer:** Attention: three Q/K/V projections of $512 \times 512 = 262{,}144$ each give 786,432; output projection with bias is $512^2 + 512 = 262{,}656$; attention total $1{,}049{,}088$. FFN: first layer $512 \times 2048 + 2048 = 1{,}050{,}624$, second layer $2048 \times 512 + 512 = 1{,}049{,}088$, FFN total $2{,}099{,}712$. LayerNorms: $2 \times (512 + 512) = 2{,}048$. Block total: $1{,}049{,}088 + 2{,}099{,}712 + 2{,}048 = 3{,}150{,}848$.
>
> **Why:** Every linear layer contributes $d_{\text{in}}d_{\text{out}}$ weights plus $d_{\text{out}}$ bias; LayerNorm contributes one scale and one shift per feature. Forgetting the output-projection bias or LayerNorm parameters is the most common off-by-thousands error.

### Question 2

Explain why `LayerNorm` in the GPT implementation sets `unbiased=False` when computing variance, and why the choice does not materially affect a 768-dimensional model.

> [!success]- Show solution
> **Answer:** `unbiased=False` divides by $d$ instead of $d-1$, matching GPT-2's TensorFlow implementation so pretrained weight statistics line up; it is a biased sample-variance estimate. At $d=768$ the correction factor $d/(d-1) = 768/767 \approx 1.0013$ changes standard deviation by about 0.07%, which is negligible for learning but matters for exact checkpoint reproduction.
>
> **Why:** Layer normalization operates on large feature vectors, so Bessel's correction is numerically tiny; implementation compatibility with the original model's framework dominates the decision [1][2].

### Question 3

A colleague replaces GELU with ReLU in a deep transformer and observes that training still converges but slower. Give a mechanistic explanation using the shape of the two functions.

> [!success]- Show solution
> **Answer:** ReLU has a hard zero output and gradient for all negative pre-activations, so units that fall into the negative region stop receiving gradient and cannot recover. GELU is smooth and keeps a small non-zero gradient in the negative region, so negatively pre-activated units continue contributing and receive signal [1][4].
>
> **Why:** A sharper zero boundary can create dead units and less informative gradients; GELU's smooth tanh approximation preserves small negative responses and has continuous derivatives.

### Question 4

In the residual demonstration, the first layer's mean absolute gradient is $2.0\times10^{-4}$ without shortcuts and $0.22$ with shortcuts. Derive why the identity term in $\mathbf{y} = \mathbf{x} + F(\mathbf{x})$ prevents this collapse even if $\partial F/\partial\mathbf{x}$ is very small at every layer.

> [!success]- Show solution
> **Answer:** Without shortcuts, the chain rule multiplies layer Jacobians: $\partial\mathcal{L}/\partial\mathbf{x}_1 = \prod_{\ell} J_\ell$, and many factors with norm below one shrink the product exponentially. With shortcuts each layer's Jacobian is $\mathbf{I} + J_\ell$, whose expansion contains the identity product $\mathbf{I}$ plus terms involving $J_\ell$; the identity path carries the upstream gradient directly to layer one regardless of how small the learned branch gradients are [1][6].
>
> **Why:** Additive rather than purely multiplicative gradient propagation removes the exponential attenuation across depth.

### Question 5

A student sets `context_length=256`, trains a model, then tries to generate with a 300-token prompt using `generate_text_simple` without cropping the prompt. What happens, and how does the function avoid it?

> [!success]- Show solution
> **Answer:** The model indexes `pos_emb` with positions 0 to 299, but `pos_emb` only has 256 rows, so PyTorch raises an index-out-of-range error (or, if the table were sized differently, positional semantics would be wrong). `generate_text_simple` avoids this by slicing `idx[:, -context_size:]` before each forward pass, keeping only the most recent `context_size` tokens.
>
> **Why:** Learned absolute positional embeddings are fixed to `context_length`; generation must truncate the left of the context so every position ID stays within the table [1].

### Question 6

Show that weight tying reduces the parameter count of the untied 163,009,536-parameter GPT-2-small model to 124,412,160, and explain one why one might deliberately avoid tying in a modern from-scratch model.

> [!success]- Show solution
> **Answer:** The token embedding and output head both have shape $[50257, 768]$. Removing the output head's separate matrix subtracts $50257 \times 768 = 38{,}597{,}376$, leaving $163{,}009{,}536 - 38{,}597{,}376 = 124{,}412{,}160$. Avoiding tying lets input and output token representations specialize to different geometric roles (lookup versus next-token scoring) and is reported by Raschka to train better in practice; many modern LLMs leave them untied [1].
>
> **Why:** Weight tying saves memory and matches GPT-2's canonical count, but imposes a symmetry between input and output embedding spaces that optimization may not want.

### Question 7

Write the forward pass of a Pre-LN transformer block in equations, and modify it into a Post-LN block. Which version would you expect to need learning-rate warmup more strongly, and why?

> [!success]- Show solution
> **Answer:** Pre-LN: $\mathbf{u} = \mathbf{x} + D(A(\mathrm{LN}_1(\mathbf{x})))$, $\mathbf{y} = \mathbf{u} + D(F(\mathrm{LN}_2(\mathbf{u})))$. Post-LN: $\mathbf{u} = \mathrm{LN}_1(\mathbf{x} + D(A(\mathbf{x})))$, $\mathbf{y} = \mathrm{LN}_2(\mathbf{u} + D(F(\mathbf{u})))$. Post-LN typically needs stronger learning-rate warmup because every residual sum is immediately normalized, making early large updates and depth-dependent scale interactions less stable; Pre-LN's unnormalized identity path keeps gradients better behaved [1][7].
>
> **Why:** Warmup limits early step sizes, which matters more when normalization sits on the main gradient highway and residual growth is coupled to depth.

### Question 8

During generation you observe that outputs change every time even though you call `torch.argmax` on the logits. What two model-state or code causes should you check first?

> [!success]- Show solution
> **Answer:** First, check that `model.eval()` was called; in training mode dropout randomly zeroes activations and makes logits stochastic. Second, verify the context window logic and whether any sampling call (for example `torch.multinomial`) has replaced argmax; sample randomness or a missing `torch.no_grad()` is not required for determinism but dropout is the classic culprit.
>
> **Why:** Greedy argmax itself is deterministic given identical logits; dropout masks, stochastic layers, or multinomial sampling are the only sources of run-to-run variation in this loop.

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch).* Manning Publications, ISBN 978-1-63343-716-6. Chapter 4 — implementing GPT from scratch, LayerNorm, GELU, feed-forward networks, residuals, transformer blocks, parameter arithmetic, and greedy generation.

[2] Jimmy Lei Ba, Jamie Ryan Kiros, and Geoffrey E. Hinton (2016). *Layer Normalization.* arXiv:1607.06450. https://arxiv.org/abs/1607.06450 — introduces layer normalization that normalizes summed inputs within a layer independently of batch size.

[3] Biao Zhang and Rico Sennrich (2019). *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — removes mean centering and shift from LayerNorm to reduce computation with comparable stabilization.

[4] Dan Hendrycks and Kevin Gimpel (2016). *Gaussian Error Linear Units (GELUs).* arXiv:1606.08415. https://arxiv.org/abs/1606.08415 — introduces GELU as $x\Phi(x)$ and the tanh approximation used in GPT-style models.

[5] Noam Shazeer (2020). *GLU Variants Improve Transformer.* arXiv:2002.05202. https://arxiv.org/abs/2002.05202 — compares gated linear units including SwiGLU for transformer feed-forward networks.

[6] Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun (2015). *Deep Residual Learning for Image Recognition.* arXiv:1512.03385. https://arxiv.org/abs/1512.03385 — introduces residual shortcut connections to train very deep networks.

[7] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, and Illia Polosukhin (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — original transformer architecture with multi-head attention and Post-LN sublayers.

[8] Sergey Ioffe and Christian Szegedy (2015). *Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift.* arXiv:1502.03167. https://arxiv.org/abs/1502.03167 — batch-wise normalization baseline contrasted with feature-wise LayerNorm.

[9] Hugo Touvron, Thibaut Lavril, Gautier Izacard, Xavier Martinet, Marie-Anne Lachaux, Timothée Lacroix, Baptiste Rozière, Naman Goyal, Eric Hambro, Faisal Azhar, Aurelien Rodriguez, Armand Joulin, Edouard Grave, and Guillaume Lample (2023). *LLaMA: Open and Efficient Foundation Language Models.* arXiv:2302.13971. https://arxiv.org/abs/2302.13971 — open LLM family that pairs RMSNorm and SwiGLU feed-forward blocks.

**Next chapter:** [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/02_Pretraining_Decoding_And_Weight_Loading|02 — Pretraining, decoding, and weight loading]]
