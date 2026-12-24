---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6 — GPT-2 baseline architecture, Chapters 4–5"
  - "Jianlin Su et al. (2021), RoFormer: Enhanced Transformer with Rotary Position Embedding, arXiv:2104.09864"
  - "Bowen Peng et al. (2023), YaRN: Efficient Context Window Extension of Large Language Models, arXiv:2309.00071"
  - "Joshua Ainslie et al. (2023), GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints, arXiv:2305.13245"
  - "DeepSeek-AI et al. (2024), DeepSeek-V2, arXiv:2405.04434"
  - "DeepSeek-AI et al. (2024), DeepSeek-V3 Technical Report, arXiv:2412.19437"
  - "William Fedus et al. (2021), Switch Transformers, arXiv:2101.03961"
  - "Albert Q. Jiang et al. (2024), Mixtral of Experts, arXiv:2401.04088"
  - "Aaron Grattafiori et al. (2024), The Llama 3 Herd of Models, arXiv:2407.21783"
  - "An Yang et al. (2025), Qwen3 Technical Report, arXiv:2505.09388"
  - "Albert Gu & Tri Dao (2023), Mamba: Linear-Time Sequence Modeling with Selective State Spaces, arXiv:2312.00752"
  - "Hao Liu et al. (2023), Ring Attention with Blockwise Transformers for Near-Infinite Context, arXiv:2310.01889"
related:
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/02_LoRA_QLoRA_And_DoRA_From_Scratch|02 — LoRA, QLoRA, and DoRA from scratch]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch) (Stage 3B)]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU Architecture, CUDA, Roofline, and Distributed Training]]"
tags:
  - ai
  - llm
  - rope
  - gqa
  - mla
  - moe
  - mamba
  - llama3
  - qwen3
  - deepseek
  - architecture
  - build-llm-from-scratch
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Modern LLM architecture evolution: Llama 3, Qwen3, and DeepSeek

> Up: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Theme 3 — PEFT and modern LLM architectures]] · Prev: [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/02_LoRA_QLoRA_And_DoRA_From_Scratch|02 — LoRA, QLoRA, and DoRA from scratch]] · Next: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch) (Stage 3B)]]

> [!abstract] Abstract
> The GPT-2 architecture built in this course is a clean teaching baseline, but every major open-weight LLM released between 2023 and 2025 keeps its core decoder-only skeleton while replacing almost every internal component. Rotary Position Embeddings (RoPE) replace learned absolute positions and enable relative-position attention with context extension methods such as YaRN [1][2]; grouped-query attention (GQA) [3] and Multi-Head Latent Attention (MLA) [4] compress the KV cache that dominates long-context inference; RMSNorm with QK-Norm and SwiGLU feed-forward layers replace LayerNorm and GELU; and sparse Mixture-of-Experts (MoE) layers with learned routing scale parameter count far faster than per-token compute, as in Switch Transformers [5], Mixtral [6], and DeepSeek-V3's auxiliary-loss-free balancing and multi-token prediction [7]. The chapter compares Llama 3 [8], Qwen3 [9], and DeepSeek-V3 [7] on these axes, then surveys sub-quadratic alternatives—Mamba selective state spaces [10] and Ring Attention sequence parallelism [11]—that target the quadratic attention bottleneck itself.

**In one sentence:** Frontier LLM evolution kept the decoder-only transformer block but systematically upgraded its position encoding, KV-cache layout, normalization, activation, sparsity, and sequence-mixing primitives for longer context and cheaper inference.

**If you remember only one thing:** The GPT-2 block you implemented—embedding plus position, causal attention, feed-forward, residuals—is still the skeleton of every 2025 frontier LLM; what changed are the *inside* of each sublayer: RoPE, GQA/MLA, RMSNorm/QK-Norm, SwiGLU, sparse MoE, and sub-quadratic sequence mixers.

> [!info] New to modern LLM architectures?
> The GPT-2 you built is like a reliable 1970s sedan: every component is visible and it still drives. Frontier LLMs kept the same chassis—token embedding, stacked residual blocks, causal self-attention, feed-forward network, output logits—but swapped the engine parts: they moved from fixed seat positions to rotating angle dials (RoPE), replaced each passenger's private map with a shared map among small groups (GQA) or a compressed codebook (MLA), streamlined the cleanup step (RMSNorm), changed the gated fuel mixture (SwiGLU), and turned one large workshop into a dispatcher that sends each task to a few specialists (MoE). Other designs—Mamba and Ring Attention—try to change the road itself: linear-time scanning instead of quadratic all-to-all comparison, or splitting a long road across multiple machines in a ring.

```mermaid
flowchart LR
    GPT2["GPT-2 2019<br/>abs pos emb, MHA, LayerNorm, GELU, dense FFN"] --> LLAMA["Llama 3 2024<br/>RoPE, GQA, RMSNorm, SwiGLU, dense 8B-405B"]
    GPT2 --> QWEN["Qwen3 2025<br/>RoPE, GQA, QK-Norm, SwiGLU, dense + MoE, thinking modes"]
    GPT2 --> DS["DeepSeek-V3 2024<br/>RoPE, MLA, RMSNorm, SwiGLU, fine-grained MoE + MTP"]
    GPT2 --> ALT["Sub-quadratic and long-context<br/>Mamba selective SSM, Ring Attention"]
```

*Figure 1: Architectural evolution from the GPT-2 baseline of this course to Llama 3, Qwen3, DeepSeek-V3, and sub-quadratic sequence mixers. All retain the decoder-only causal transformer skeleton; the differences are concentrated in sublayer internals [7][8][9][10][11].*

## 1. What stays the same and what changes

Every model compared here is a decoder-only transformer: tokens become embeddings, a stack of blocks applies causal token mixing followed by position-wise feed-forward computation with residual connections, and a final norm and linear head produce vocabulary logits [12][8][9][7]. What changes is how each block handles *position*, *memory*, *normalization*, *nonlinearity*, and *capacity*. Table 1 summarizes the evolution on those five axes.

*Table 1: Architectural comparison from GPT-2 to modern open-weight LLMs.*

| Component | GPT-2 (124M–1.5B, 2019) [12] | Llama 3 (8B–405B, 2024) [8] | Qwen3 (2025) [9] | DeepSeek-V3 (671B total / 37B active, 2024) [7] |
|---|---|---|---|---|
| Position encoding | Learned absolute positional embeddings | RoPE (rotary) | RoPE (rotary), context extension support | RoPE (rotary) |
| Attention | Multi-head attention (MHA) | Grouped-query attention (GQA) | GQA | Multi-Head Latent Attention (MLA) |
| KV cache per token | $2 n_{\text{layers}} n_{\text{heads}} d_h$ | $2 n_{\text{layers}} n_{\text{kv}} d_h$ | $2 n_{\text{layers}} n_{\text{kv}} d_h$ | $(d_c + d_h^R)\, n_{\text{layers}}$ compressed latent |
| Normalization | LayerNorm | RMSNorm, pre-norm | RMSNorm + QK-Norm | RMSNorm (and QK-style normalization in MLA paths) |
| Feed-forward nonlinearity | GELU | SwiGLU | SwiGLU | SwiGLU |
| Feed-forward sparsity | Dense | Dense | Dense and MoE variants | Fine-grained MoE: 256 routed + 1 shared expert, top-8 |
| Notable mechanism | Weight tying | 128K vocabulary, 128K context, 15T+ tokens | Hybrid thinking / non-thinking modes | Auxiliary-loss-free load balancing, Multi-Token Prediction |
| Training scale | ~40 GB text | 15T+ tokens [8] | Report-specific large-scale pretraining [9] | 14.8T tokens [7] |

## 2. Positional encoding: from learned embeddings to RoPE and YaRN

GPT-2 adds a learned vector $p_t\in\mathbb{R}^d$ to token $t$'s embedding, so the model must memorize every position up to its training length and extrapolates poorly beyond it [12]. **Rotary Position Embedding (RoPE)** instead rotates pairs of query and key dimensions by an angle proportional to the token position [1]. For dimension pair $(2i,2i+1)$, define the frequency
$$\theta_i = b^{-2i/d}, \qquad b = 10000\ \text{(base frequency)},$$
and rotate a vector pair $(x_{2i}, x_{2i+1})$ at position $m$ by
$$\begin{pmatrix}\tilde{x}_{2i}\\ \tilde{x}_{2i+1}\end{pmatrix} = \begin{pmatrix}\cos m\theta_i & -\sin m\theta_i\\ \sin m\theta_i & \cos m\theta_i\end{pmatrix}\begin{pmatrix}x_{2i}\\ x_{2i+1}\end{pmatrix}.$$
Applying the same rotation to queries and keys makes their dot product depend on the relative offset $m-n$ through trigonometric addition identities, so attention scores automatically encode relative distance while still using an absolute rotation per token [1]. The rotation is parameter-free, preserves vector norms, and is applied inside every attention layer to $Q$ and $K$ (not $V$).

- $d$: head dimension; $i\in\{0,\dots,d/2-1\}$: dimension-pair index; $b$: RoPE base frequency (typically 10,000, or larger for long-context models).
- $m$: token position; $\theta_i$: rotation rate for pair $i$; $R(\cdot)$: $2\times 2$ rotation matrix acting on each even/odd pair.

```python
import torch

def precompute_rope_freqs(head_dim, max_pos, base=10000.0, device="cpu"):
    # Frequencies for each dimension pair: theta_i = base^(-2i/d), i = 0..d/2-1
    i = torch.arange(0, head_dim, 2, dtype=torch.float32, device=device)
    theta = base ** (-i / head_dim)
    pos = torch.arange(max_pos, dtype=torch.float32, device=device)
    angles = torch.outer(pos, theta)                 # [max_pos, head_dim/2]
    return torch.cos(angles), torch.sin(angles)

def apply_rope(x, cos, sin, position_ids):
    # x: [B, H, T, head_dim]; cos/sin: [max_pos, head_dim/2]
    cos = cos[position_ids].unsqueeze(1)             # [B, 1, T, head_dim/2]
    sin = sin[position_ids].unsqueeze(1)
    x1, x2 = x[..., 0::2], x[..., 1::2]              # even/odd pairs
    rotated = torch.stack((x1 * cos - x2 * sin, x1 * sin + x2 * cos), dim=-1)
    return rotated.flatten(-2)

head_dim, T, B, H = 16, 8, 1, 2
cos, sin = precompute_rope_freqs(head_dim, max_pos=T)
q = torch.randn(B, H, T, head_dim)
pos = torch.arange(T).unsqueeze(0)
q_rot = apply_rope(q, cos, sin, pos)
assert torch.allclose(q_rot.norm(dim=-1), q.norm(dim=-1), atol=1e-5)  # norm preserved
print("RoPE shape:", q_rot.shape, "norm preserved:", True)
```

Long-context models extend RoPE beyond its pretraining length with **position interpolation** and **YaRN** [2]. YaRN combines three ideas: scaling the rotary frequencies by a factor that interpolates high-frequency dimensions less and low-frequency dimensions more (NTK-aware frequency scaling), a per-dimension ramp that blends extrapolation and interpolation, and an attention temperature correction $\sqrt{1/t}$ (with $t$ the scale factor) applied to the attention logits to counter the entropy change caused by longer contexts [2]. YaRN extends context windows with far less finetuning than retraining from scratch, and it is the mechanism many open-weight models expose through a `rope_scaling` configuration.

> [!warning] Production / technical rigor note
> RoPE frequency scaling is not a free context multiplier: attention scores still have to separate more positions, softmax attention still costs $O(T^2)$, and models degrade on *retrieval deep in the middle* of long contexts even when the window length is nominally supported [2]. YaRN's attention scaling factor must be applied consistently at inference, and a model extended with YaRN should be evaluated on long-context retrieval and reasoning benchmarks rather than perplexity alone.

The relative-position property is best understood by checking the rotation algebra directly.

> [!question]- Think first: Why does rotating queries and keys preserve the dot product's dependence on relative position, while rotating only queries would not?
> **Solution:** The dot product of two rotated 2-D pairs is $\langle R(m\theta)x, R(n\theta)y\rangle = \langle x, R((n-m)\theta)y\rangle$ because rotation matrices are orthogonal and compose: $R(m\theta)^\top R(n\theta) = R((n-m)\theta)$. Thus the interaction depends only on the difference $n-m$. Rotating only the query would leave the key unrotated, so the inner product would depend on $m$ and $n$ separately (and on the absolute query position), destroying translation invariance; the shared rotation on both sides is what creates relative encoding [1].

## 3. Attention memory: MHA $\rightarrow$ GQA $\rightarrow$ MLA

Inference cost for long sequences is dominated by the **KV cache**: for each generated token, every layer must store its keys and values so future tokens can attend to them [12]. With $n_{\text{layers}}$ layers, $n_{\text{heads}}$ heads, head dimension $d_h$, and $b$ bytes per element, standard MHA stores $2\, n_{\text{layers}} n_{\text{heads}} d_h b$ bytes per token. For a 70B-class model with 80 layers, 64 heads, $d_h=128$, and BF16 ($b=2$), that is $2 \times 80 \times 64 \times 128 \times 2 = 2{,}621{,}440$ bytes—about 2.6 MB per token, or 2.6 GB for a 1,024-token conversation before any batch dimension.

**Grouped-query attention (GQA)** reduces this by sharing one key head and one value head across a group of $g$ query heads, so there are $n_{\text{kv}} = n_{\text{heads}}/g$ KV heads instead of $n_{\text{heads}}$ [3]. Multi-query attention is the special case $n_{\text{kv}}=1$, while $n_{\text{kv}}=n_{\text{heads}}$ recovers MHA. GQA sits between the two: Ainslie et al. show that an existing MHA checkpoint can be *uptrained* into GQA by mean-pooling the key and value projection weights within each group and continuing pretraining for a small fraction of the original budget, recovering quality close to full MHA while cutting KV-cache size and attention memory bandwidth by roughly the group size [3]. Llama 3, Qwen3, and most open-weight models use GQA [8][9].

**Multi-Head Latent Attention (MLA)** in DeepSeek-V2 takes a different compression route [4]. Instead of storing full per-head keys and values, MLA down-projects the hidden state $\mathbf{h}_t\in\mathbb{R}^{d}$ into a low-dimensional latent vector $\mathbf{c}_t^{KV}\in\mathbb{R}^{d_c}$ that is cached, and reconstructs per-head keys and values with learned up-projections only when needed [4]:
$$\mathbf{c}_t^{KV} = W^{DKV}\mathbf{h}_t, \qquad \mathbf{k}_t^C = W^{UK}\mathbf{c}_t^{KV}, \qquad \mathbf{v}_t^C = W^{UV}\mathbf{c}_t^{KV}.$$
MLA also uses **decoupled RoPE**: a small shared rotary key component $\mathbf{k}_t^R = \mathrm{RoPE}(W^{KR}\mathbf{h}_t)$ of dimension $d_h^R$ (one vector per token per layer, shared across heads) is cached alongside $\mathbf{c}_t^{KV}$, so position information is not forced through the compressed latent [4]. The query is similarly compressed to $\mathbf{c}_t^Q$ and up-projected to per-head queries $\mathbf{q}_t^C$ plus a rotary query part $\mathbf{q}_t^R$. During inference, the up-projection matrices $W^{UK}$ and $W^{UV}$ can be absorbed into the query and output projections (a matrix-associativity optimization), so the model never materializes full K/V tensors per token at inference [4].

- $\mathbf{h}_t\in\mathbb{R}^d$: hidden state at token $t$; $W^{DKV}\in\mathbb{R}^{d_c\times d}$: down-projection to the cached latent $\mathbf{c}_t^{KV}\in\mathbb{R}^{d_c}$.
- $W^{UK}, W^{UV}$: up-projections from the latent back to per-head key and value spaces; $W^{KR}$: projection producing the decoupled rotary key $\mathbf{k}_t^R\in\mathbb{R}^{d_h^R}$.
- $d_c$: latent dimension (512 in DeepSeek-V2); $d_h^R$: shared rotary key dimension per token per layer (64 in DeepSeek-V2).

*Table 2: KV-cache bytes per token for a 70B-style configuration ($n_{\text{layers}}=80$, $n_{\text{heads}}=64$, $d_h=128$, BF16).*

| Attention | KV heads | Formula per token | Bytes per token | Relative to MHA |
|---|---|---|---|---|
| MHA | 64 | $2 L n_h d_h b$ | 2,621,440 (2.50 MiB) | 1.00x |
| GQA (group 8) | 8 | $2 L n_{kv} d_h b$ | 327,680 (0.31 MiB) | 0.125x |
| GQA (group 16) | 4 | $2 L n_{kv} d_h b$ | 163,840 (0.16 MiB) | 0.0625x |
| MQA | 1 | $2 L n_{kv} d_h b$ | 40,960 (0.04 MiB) | 0.0156x |
| MLA (illustrative $d_c=512$, $d_h^R=64$) | compressed latent | $L(d_c + d_h^R)b$ | 92,160 (0.09 MiB) | 0.035x |

Figure 2 visualizes the three cache layouts. MHA stores a separate K and V vector per query head; GQA shares K/V across groups; MLA stores one latent vector plus a small rotary key per token and reconstructs per-head tensors on the fly [3][4].

```mermaid
flowchart TB
    subgraph MHA["MHA: cache per head"]
        Q1["64 query heads"] --> K1["64 K heads + 64 V heads cached"]
    end
    subgraph GQA["GQA: share KV in groups"]
        Q2["64 query heads in 8 groups"] --> K2["8 K heads + 8 V heads cached"]
    end
    subgraph MLA["MLA: compressed latent cache"]
        Q3["Query compressed + up-projected"] --> K3["One latent c_KV: 512 dims + rotary key 64 dims per token"]
        K3 --> UP["Up-project W_UK, W_UV absorbed into Q and output projections at inference"]
    end
```

*Figure 2: KV-cache organization in MHA, GQA, and MLA. GQA shares key/value heads across groups of query heads [3]; MLA caches a single low-rank latent plus a decoupled rotary key and absorbs up-projections at inference [4].*

```python
def kv_cache_bytes(n_layers, n_heads, d_head, bytes_per_elem=2, n_kv_heads=None):
    n_kv = n_heads if n_kv_heads is None else n_kv_heads
    return 2 * n_layers * n_kv * d_head * bytes_per_elem

def mla_cache_bytes(n_layers, d_latent=512, d_rope=64, bytes_per_elem=2):
    return n_layers * (d_latent + d_rope) * bytes_per_elem

L, H, D = 80, 64, 128
mha = kv_cache_bytes(L, H, D)
gqa8 = kv_cache_bytes(L, H, D, n_kv_heads=8)
mla = mla_cache_bytes(L)
for name, val in (("MHA", mha), ("GQA-8", gqa8), ("MLA-demo", mla)):
    print(f"{name}: {val:,} bytes/token = {val/mha:.3%} of MHA")
```

> [!question]- Think first: GQA with group size 8 and MLA with a 512-dimensional latent both reduce KV cache dramatically. What is the fundamental difference in what each method compresses?
> **Solution:** GQA compresses *across heads*: query heads within a group share the same key and value vectors, reducing head count from $n_h$ to $n_{kv}$ but leaving each cached head vector at full dimension $d_h$. MLA compresses *within the feature dimension*: it projects the hidden state to a low-rank latent $\mathbf{c}^{KV}$ and reconstructs distinct per-head keys and values with up-projections, so heads remain independent in computation while the stored representation is low-dimensional; it additionally decouples a small rotary component to preserve positional information. GQA trades head diversity for cache size; MLA trades a low-rank bottleneck and extra projections for cache size while preserving per-head expressivity [3][4].

## 4. Normalization and activation: RMSNorm, QK-Norm, and SwiGLU

GPT-2 uses LayerNorm, which centers and scales each token's hidden vector using mean and variance and then applies learnable gain and bias [12]. **RMSNorm** removes the mean subtraction and bias, normalizing only by the root mean square of the activations [13]:
$$\mathrm{RMSNorm}(\mathbf{x}) = \frac{\mathbf{x}}{\sqrt{\frac{1}{d}\sum_{i=1}^{d} x_i^2 + \epsilon}} \odot \boldsymbol{\gamma}.$$
RMSNorm has fewer operations, no centering dependency, and matches or improves LayerNorm in transformer language models while being faster on modern hardware [13]; it is used in Llama 3, Qwen3, and DeepSeek-V3 [8][9][7].

- $\mathbf{x}\in\mathbb{R}^d$: token hidden vector; $d$: hidden dimension; $\epsilon$: small stability constant (e.g. $10^{-6}$).
- $\boldsymbol{\gamma}\in\mathbb{R}^d$: learnable per-dimension gain; $\odot$: elementwise (Hadamard) product. **QK-Norm** additionally applies normalization (often RMSNorm) to each query and key head *before* computing attention scores, bounding the logit magnitudes $q^\top k / \sqrt{d_h}$ and stabilizing large-scale or long-context training [9].

The feed-forward network also changed. GPT-2 uses a two-layer MLP with GELU, $\mathrm{FFN}(\mathbf{x}) = W_2\,\mathrm{GELU}(W_1\mathbf{x})$ [12]. **SwiGLU** is a gated linear unit variant [14]: it computes two parallel projections, applies the SiLU (swish) nonlinearity to one, multiplies elementwise, and projects back:
$$\mathrm{SwiGLU}(\mathbf{x}) = W_{\text{down}}\big(\mathrm{SiLU}(W_{\text{gate}}\mathbf{x}) \odot W_{\text{up}}\mathbf{x}\big), \qquad \mathrm{SiLU}(z) = z\,\sigma(z).$$
Because SwiGLU has three weight matrices instead of two, implementations shrink the hidden dimension to roughly $\frac{8}{3}d$ (rounded to a hardware-friendly multiple) to keep parameter count comparable to a standard $4d$ FFN [8][14]. Llama 3, Qwen3, and DeepSeek-V3 all use SwiGLU [8][9][7].

- $W_{\text{gate}}, W_{\text{up}}\in\mathbb{R}^{h\times d}$: parallel projections from the model dimension $d$ to hidden width $h$; $W_{\text{down}}\in\mathbb{R}^{d\times h}$: output projection.
- $\mathrm{SiLU}(z)=z\sigma(z)$: sigmoid-gated linear unit; $\sigma$: logistic sigmoid; $\odot$: elementwise product.

```python
import torch.nn as nn

class RMSNorm(nn.Module):
    def __init__(self, dim, eps=1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(dim))

    def forward(self, x):
        # x: [..., dim]; normalize in float32 for stability, then cast back.
        x_f = x.float()
        rms = torch.rsqrt(x_f.pow(2).mean(dim=-1, keepdim=True) + self.eps)
        return (x_f * rms).to(x.dtype) * self.weight

class SwiGLU(nn.Module):
    def __init__(self, dim, hidden_dim=None):
        super().__init__()
        hidden_dim = hidden_dim or int(8 * dim / 3)
        self.gate = nn.Linear(dim, hidden_dim, bias=False)
        self.up = nn.Linear(dim, hidden_dim, bias=False)
        self.down = nn.Linear(hidden_dim, dim, bias=False)

    def forward(self, x):
        return self.down(torch.nn.functional.silu(self.gate(x)) * self.up(x))

block = nn.Sequential(nn.Linear(64, 64), RMSNorm(64), SwiGLU(64, 170))
x = torch.randn(2, 8, 64)
assert block(x).shape == x.shape
print("RMSNorm + SwiGLU block output shape:", block(x).shape)
```

> [!warning] Production / technical rigor note
> QK-Norm changes the scale of attention logits, so its learnable gain must be initialized consistently with the attention temperature and must not be accidentally shared across heads if the implementation expects per-head gains. RMSNorm computes the mean square in FP32 even when the model runs in BF16 to avoid underflow/overflow; and SwiGLU hidden dimensions should match the checkpoint's exact value (often a multiple of 128 or 256) rather than a naive `8*d//3` truncation, or state-dict loading will fail on shape mismatch.

## 5. Sparse Mixture-of-Experts: scaling capacity without scaling compute

A dense transformer activates every parameter for every token: a 70B dense model costs 70B multiply-adds per token per layer-equivalent. **Mixture-of-Experts (MoE)** replaces each dense FFN with $N$ expert FFNs and a router that selects a small top-$k$ subset per token, so total parameters grow with $N$ while activated parameters per token stay near $k/N$ of the total [5][6]. Switch Transformer showed that top-1 routing with a load-balancing auxiliary loss can scale to trillion-parameter sparsity efficiently [5]; Mixtral 8x7B uses 8 experts per layer with top-2 routing, 47B total parameters and about 13B active per token [6]; DeepSeek-V3 uses 256 routed experts plus 1 shared expert per layer with top-8 routing, 671B total parameters and 37B active per token [7].

For token representation $\mathbf{u}_t$ at layer $\ell$, an MoE layer computes
$$\mathbf{y}_t = \sum_{i \in \mathrm{TopK}(s_t)} g_{i,t}\,E_i(\mathbf{u}_t), \qquad g_{i,t} = \frac{\tilde{s}_{i,t}}{\sum_{j \in \mathrm{TopK}(s_t)} \tilde{s}_{j,t}},$$
where $E_i$ is expert $i$'s FFN (typically SwiGLU), $s_{i,t}$ is the router affinity score for expert $i$, and only the top-$k$ experts contribute [5][6][7]. Classic MoE training adds an auxiliary loss $\mathcal{L}_{\text{aux}} = \alpha N \sum_{i=1}^{N} f_i P_i$ that penalizes imbalanced token assignment, where $f_i$ is the fraction of tokens routed to expert $i$ and $P_i$ is the mean router probability for expert $i$ [5]. DeepSeek-V3 instead introduces **auxiliary-loss-free load balancing**: a per-expert bias $b_i$ is added to the affinity score only when choosing top-$k$ experts (not when computing gate weights), and after each training step $b_i$ is adjusted by a small step $\gamma$—decreased if expert $i$ is overloaded, increased if underloaded—so balancing is achieved by control rather than a gradient penalty that can conflict with language-modeling loss [7].

- $\mathbf{u}_t$: token representation entering the MoE layer; $N$: number of routed experts; $k$: number of active experts per token.
- $E_i$: expert $i$'s feed-forward network; $s_{i,t}$: router affinity score for expert $i$ on token $t$; $\tilde{s}_{i,t}$: score transformed for gating (e.g. softmax or normalized sigmoid); $g_{i,t}$: gate weight summing to 1 over selected experts.
- $\mathcal{L}_{\text{aux}}$: auxiliary load-balancing loss; $f_i$: fraction of tokens routed to expert $i$; $P_i$: mean router probability for expert $i$; $\alpha$: balancing coefficient.

DeepSeek-V3 also introduces **Multi-Token Prediction (MTP)**: during pretraining, auxiliary modules predict the next $D$ tokens (the report uses $D=1$) sequentially, with each module taking the hidden state of the previous one and the embedding of the next token; the MTP losses are added to the main next-token loss as a training-time objective and can be dropped at inference, while the paper reports that MTP also supports speculative decoding [7]. Table 3 compares dense and sparse FFN designs.

*Table 3: Dense FFN versus sparse MoE configurations.*

| Model / design | Experts per layer | Active per token | Total vs active parameters | Balancing method | Notes |
|---|---|---|---|---|---|
| GPT-2 / Llama 3 dense [8][12] | 1 | 1 | Total = active | Not applicable | Every token uses all FFN weights |
| Switch Transformer [5] | $N$ | Top-1 | Active $\approx 1/N$ of total | Auxiliary load-balance loss | First trillion-parameter sparse scaling result |
| Mixtral 8x7B [6] | 8 | Top-2 | 47B total / ~13B active | Auxiliary loss during training | Per-layer router, SwiGLU experts |
| DeepSeek-V3 [7] | 256 routed + 1 shared | Top-8 routed + 1 shared | 671B total / 37B active | Auxiliary-loss-free bias adjustment | Fine-grained experts, Multi-Token Prediction |

```python
import torch.nn.functional as F

class MixtralStyleMoE(nn.Module):
    """Top-2 routed MoE with a load-balancing auxiliary loss (teaching version)."""
    def __init__(self, dim, hidden_dim, n_experts=8, top_k=2):
        super().__init__()
        self.top_k = top_k
        self.router = nn.Linear(dim, n_experts, bias=False)
        self.experts = nn.ModuleList([SwiGLU(dim, hidden_dim) for _ in range(n_experts)])

    def forward(self, x):
        # x: [N, dim] flattened tokens
        logits = self.router(x)                         # [N, E]
        probs = F.softmax(logits, dim=-1)
        topk_vals, topk_idx = probs.topk(self.top_k, dim=-1)
        gates = topk_vals / topk_vals.sum(dim=-1, keepdim=True)
        out = torch.zeros_like(x)
        for e, expert in enumerate(self.experts):
            mask = (topk_idx == e)
            if mask.any():
                rows, slots = torch.where(mask)
                out[rows] += gates[rows, slots].unsqueeze(-1) * expert(x[rows])
        # Auxiliary load-balancing loss: encourage uniform expert usage.
        token_frac = torch.bincount(topk_idx.flatten(), minlength=len(self.experts)).float() / (x.shape[0] * self.top_k)
        mean_prob = probs.mean(dim=0)
        aux_loss = len(self.experts) * (token_frac * mean_prob).sum()
        return out, aux_loss

moe = MixtralStyleMoE(dim=64, hidden_dim=96, n_experts=8, top_k=2)
tokens = torch.randn(16, 64)
y, aux = moe(tokens)
print("MoE output:", y.shape, "aux loss:", float(aux))
```

> [!warning] Production / technical rigor note
> MoE total parameter count is not the same as per-token compute: a 671B-parameter model with 37B active parameters has dense-model inference FLOPs near a 37B model, but it still must store and route through all 671B parameters, so memory capacity, expert-parallel communication, and routing load balance become the binding constraints [6][7]. Router collapse (sending most tokens to a few experts) wastes capacity and can destabilize training; auxiliary losses or bias-based balancing mitigate it, but expert imbalance can reappear at inference when the batch is small or domain-shifted. MoE also complicates finetuning and quantization because expert utilization is skewed and rarely used experts receive little gradient.

Routing granularity is the main design lever distinguishing Mixtral-style coarse experts from DeepSeek-V3's fine-grained layout.

> [!question]- Think first: DeepSeek-V3 uses top-8 of 256 routed experts plus one shared expert, while Mixtral uses top-2 of 8. Why might fine-grained experts with a shared expert improve parameter efficiency?
> **Solution:** Many small experts allow combinatorial specialization—each token routes to a different combination of 8 specialists rather than choosing 2 coarse ones, so the same active-parameter budget can express more distinct compute patterns. A shared expert that always runs captures common, frequent transformations that would otherwise be redundantly learned by every routed expert, freeing routed experts to specialize; this is analogous to separating common knowledge from sparse task-specific knowledge. The trade-off is more complex routing, larger all-to-all communication in distributed training, and more state to manage [7].

## 6. Beyond quadratic attention: Mamba and Ring Attention

Standard self-attention compares every query with every key, giving $O(T^2)$ time and memory in sequence length $T$ (or $O(T)$ decode memory via KV cache, but $O(T)$ per-token attention compute). Two complementary research directions attack this bottleneck. **Mamba** replaces attention with a selective state-space model (SSM) whose recurrence is linear in $T$ and whose state size is constant in $T$ [10]. A continuous-time SSM maps input $x(t)$ to output $y(t)$ through latent state $h(t)$ with $\dot{h}(t) = A h(t) + B x(t)$ and $y(t) = C h(t)$; discretizing with step $\Delta$ yields
$$h_t = \bar{A}_t h_{t-1} + \bar{B}_t x_t, \qquad y_t = C_t h_t,$$
where $\bar{A}_t, \bar{B}_t$ depend on $\Delta_t$ [10].

- $h_t\in\mathbb{R}^{N_{\text{state}}}$: recurrent hidden state at step $t$; $x_t$: scalar or vector input token; $y_t$: output.
- $\bar{A}_t, \bar{B}_t, C_t$: discretized state-transition, input, and output matrices; $\Delta_t$: input-dependent discretization step that makes the SSM selective. Mamba's **selection** mechanism makes $\Delta_t$, $B_t$, and $C_t$ functions of the current input token, allowing the model to decide dynamically what to write into, retain in, or read from the state—unlike earlier linear SSMs with input-independent dynamics [10]. This gives sequence mixing in $O(T)$ time and $O(1)$ state per token at inference, with hardware-aware parallel scans for efficient training, but it lacks attention's exact content-addressable lookup over the full context; recall-intensive and copying tasks remain harder for pure SSMs, motivating hybrid models that interleave SSM and attention layers [10].

**Ring Attention** attacks the same quadratic problem from the distributed-systems side [11]. It shards a long sequence into blocks distributed across $P$ devices arranged in a ring; each device holds one query block and its local key/value blocks, computes blockwise attention (using online softmax as in FlashAttention) while simultaneously sending its key/value block to the next device in the ring and receiving the previous device's block. Because communication of the next key/value block overlaps with computation on the current block, Ring Attention maintains exact attention while scaling the effective context length across device count and memory capacity—enabling near-infinite-context training in the paper's experiments [11]. It changes *where* attention runs (sequence parallelism) rather than *what* attention computes, so it composes with GQA, MLA, and FlashAttention kernels [11].

*Table 4: Sequence mixing approaches for long context.*

| Approach | Training complexity in $T$ | Inference state per token | Exact full-context retrieval | Main strength | Main limitation |
|---|---|---|---|---|---|
| Softmax attention + KV cache [12] | $O(T^2)$ compute, $O(T)$ memory per layer | $O(T)$ cached KV | Yes | Exact content-addressable recall | Quadratic compute; KV memory grows with $T$ |
| GQA / MLA attention [3][4] | $O(T^2)$ compute | Smaller $O(T)$ KV (shared or latent) | Yes | Cheap long-context serving with exact attention | Attention compute still quadratic in $T$ |
| Mamba selective SSM [10] | $O(T)$ scan | $O(1)$ recurrent state | Approximate, weaker on copying/recall | Linear-time long sequences; constant state | Limited exact recall; hybrid layers often needed |
| Ring Attention [11] | $O(T^2/P)$ per device, exact | $O(T)$ KV across ring | Yes | Scales context across devices with exact attention | Requires multi-device ring and communication orchestration |

> [!question]- Think first: A team needs a model that runs on a single laptop with a 2-million-token stream and exact retrieval of a specific sentence from the beginning. Which of these architectures fits, and what trade-off must they accept?
> **Solution:** None of the pure approaches fits comfortably: full attention (even GQA/MLA) has quadratic compute and grows the KV cache with $T$, which is prohibitive at 2M tokens on a laptop, while a pure Mamba model has constant state and linear compute but necessarily compresses the stream into a fixed-size state, so exact retrieval of an arbitrary sentence from the beginning is not guaranteed. A hybrid model combining SSMs with sparse attention or retrieval-augmented access to stored chunks offers a practical compromise, accepting either an approximate recurrent memory or an external retrieval index and some non-exact recall. Ring Attention requires multiple devices precisely to distribute the $O(T^2)$ work and KV storage [3][4][10][11].

## 7. Synthesis: what a 2026 frontier stack looks like

A modern frontier decoder-only model typically combines: RoPE with frequency scaling for position; GQA or MLA for KV-cache efficiency; pre-norm RMSNorm (sometimes with QK-Norm) for stability; SwiGLU FFNs; sparse MoE with balancing controls for capacity; and, in some models, multi-token prediction or hybrid SSM/attention layers for long-context efficiency [7][8][9][10]. Qwen3 illustrates the convergence further by offering dense and MoE variants and a hybrid thinking mode that lets the model switch between deliberate reasoning and direct answers within one model family [9]. Llama 3 demonstrates that a carefully tuned dense stack at 8B, 70B, and 405B with 128K vocabulary and long-context data remains competitive, while DeepSeek-V3 shows the MoE path's extreme total-to-active parameter ratio [7][8].

**Bad:** describing a frontier LLM as "just a bigger GPT-2" and estimating serving cost from total parameter count alone. This misses KV-cache growth (set by attention layout), active-parameter compute (set by MoE routing), and long-context positional behavior (set by RoPE scaling).

**Good:** reading architecture configs component by component—position encoding and scaling, attention type and KV head count, normalization placement, FFN type and hidden size, expert count and top-k, vocabulary size, and context length—then computing memory and FLOPs from those fields [3][4][7][8][9].

The same decoder backbone now becomes the substrate for reasoning-oriented post-training: reinforcement learning with verifiable rewards, long chain-of-thought generation, and test-time compute scaling. Those methods build on the architecture and finetuning stack you now have, and they are the subject of the next course.

## Key takeaways

- GPT-2's learned absolute positions are replaced by RoPE, which rotates query/key dimension pairs by position-dependent angles so attention scores depend on relative offsets; YaRN extends context by frequency scaling plus attention temperature correction [1][2].
- KV-cache memory is $2 L n_{\text{kv}} d_h b$ bytes per token; GQA shrinks $n_{\text{kv}}$ by sharing K/V heads across query groups, and MLA caches a low-rank latent plus a small decoupled rotary key with up-projections absorbed at inference [3][4].
- RMSNorm drops mean centering and bias; QK-Norm stabilizes attention logits; SwiGLU replaces GELU with a gated SiLU product and uses roughly $\frac{8}{3}d$ hidden width to match parameter count [8][9][13][14].
- Sparse MoE decouples total parameters from active compute: Switch uses top-1 routing with a load-balance loss, Mixtral uses top-2 of 8 experts, and DeepSeek-V3 uses 256 routed plus one shared expert, top-8 routing, auxiliary-loss-free bias balancing, and Multi-Token Prediction [5][6][7].
- Mamba replaces attention with an input-dependent selective SSM giving linear-time sequence mixing and constant inference state, at the cost of weaker exact recall; Ring Attention distributes exact blockwise attention around a device ring to scale context length [10][11].
- Llama 3, Qwen3, and DeepSeek-V3 all preserve the decoder-only skeleton while combining RoPE, efficient attention, RMSNorm, SwiGLU, and (for Qwen3 and DeepSeek-V3) MoE or hybrid thinking modes [7][8][9].

## Chapter exam

Pass bar: answer every question from memory, including KV-cache byte arithmetic, RoPE/MLA equations, and MoE active-parameter reasoning; this exam aligns with the solo pass standard in [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

Derive why the dot product of RoPE-rotated query $\tilde{\mathbf{q}}_m = R(m\theta)\mathbf{q}$ and key $\tilde{\mathbf{k}}_n = R(n\theta)\mathbf{k}$ for a single 2-D pair depends only on $m-n$. What happens to the norms of $\tilde{\mathbf{q}}_m$ and $\tilde{\mathbf{k}}_n$?

> [!success]- Show solution
> **Answer:** Using orthogonality, $R(m\theta)^\top R(n\theta) = R(-m\theta)R(n\theta) = R((n-m)\theta)$. Therefore $\tilde{\mathbf{q}}_m^\top \tilde{\mathbf{k}}_n = \mathbf{q}^\top R((n-m)\theta)\mathbf{k}$, a function only of the relative offset $n-m$. Rotation preserves Euclidean norm, so $\|\tilde{\mathbf{q}}_m\|_2 = \|\mathbf{q}\|_2$ and $\|\tilde{\mathbf{k}}_n\|_2 = \|\mathbf{k}\|_2$ for every position; only the direction of each 2-D subvector changes.
>
> **Why:** Relative-position encoding emerges from a shared rotation applied to both sides; parameter-free rotations avoid any length extrapolation table and keep attention logits well-scaled [1].

### Question 2

A model has 60 layers, 48 query heads, head dimension 128, BF16 KV cache, and uses GQA with 8 KV heads. A 4,096-token request is served with batch size 1. Compute the KV cache size in GiB. What would it be with MHA, and with MLA using a 512-dimensional latent plus a 64-dimensional rotary key per token?

> [!success]- Show solution
> **Answer:** Per token for GQA: $2 \times 60 \times 8 \times 128 \times 2 = 245{,}760$ bytes. For 4,096 tokens: $245{,}760 \times 4{,}096 = 1{,}006{,}632{,}960$ bytes $\approx 0.94$ GiB. For MHA ($n_{kv}=48$): $2 \times 60 \times 48 \times 128 \times 2 \times 4{,}096 = 6{,}039{,}797{,}760$ bytes $\approx 5.63$ GiB (8x larger). For MLA: $(512 + 64) \times 2 \times 60 = 69{,}120$ bytes/token, times 4,096 $= 283{,}115{,}520$ bytes $\approx 0.26$ GiB.
>
> **Why:** The cache formula is linear in pool size and sequence length; GQA reduces the KV-head count by the group factor, while MLA reduces the stored dimension per token to the latent plus rotary key [3][4].

### Question 3

Primary RMSNorm is defined as $\mathbf{y} = \mathbf{x}/\sqrt{\frac{1}{d}\sum_i x_i^2 + \epsilon} \odot \boldsymbol{\gamma}$. For $\mathbf{x} = [3, 0, 4]$ and $\boldsymbol{\gamma} = [1, 1, 1]$ with $\epsilon = 0$, compute the RMSNorm output. What would LayerNorm without bias produce for the same input?

> [!success]- Show solution
> **Answer:** Mean square $= (9 + 0 + 16)/3 = 25/3$, RMS $= \sqrt{25/3} \approx 2.8868$. RMSNorm output $= [3, 0, 4]/2.8868 \approx [1.0392, 0, 1.3856]$. LayerNorm first centers: mean $= 7/3 \approx 2.3333$, centered $[2/3, -7/3, 5/3]$, variance $= ((4/9)+(49/9)+(25/9))/3 = 78/27 \approx 2.8889$, standard deviation $\approx 1.6997$; normalized output $\approx [0.3922, -1.3728, 0.9806]$. The two differ because LayerNorm removes the mean, and the centered vector has different geometry from the uncentered input.
>
> **Why:** RMSNorm scales by root-mean-square only, so it preserves the direction/anchor of the input vector without centering; LayerNorm projects out the component along the all-ones direction and rescales by standard deviation [13].

### Question 4

Explain why SwiGLU uses three weight matrices and why implementations often set the hidden dimension to roughly $\frac{8}{3}d$ instead of $4d$. Compute the parameter ratio for a SwiGLU FFN with hidden dimension $h = 8d/3$ versus a GELU FFN with hidden dimension $4d$ (ignore biases).

> [!success]- Show solution
> **Answer:** SwiGLU computes $W_{\text{down}}(\mathrm{SiLU}(W_{\text{gate}}x)\odot W_{\text{up}}x)$, requiring three matrices of sizes $d\times h$, $d\times h$, and $h\times d$, so $3dh$ parameters, while a GELU FFN has two matrices of sizes $d\times 4d$ and $4d\times d$, totaling $8d^2$. Setting $h = 8d/3$ makes $3d(8d/3) = 8d^2$, matching the standard 4x MLP's parameter count and FLOPs while gaining the gated nonlinearity; this is why Llama-style models use roughly $\frac{8}{3}d$ hidden width [8][14].
>
> **Why:** The gate, up, and down projections each cost $dh$ parameters, so the hidden width must shrink by a factor of $2/3$ relative to a two-matrix MLP of width $4d$ to keep the block budget constant [14].

### Question 5

DeepSeek-V3 reports 671B total parameters and 37B activated parameters per token. Explain how both numbers can be true, estimate the ratio of activated to total parameters, and state two reasons the model still cannot be served on a GPU that holds only 37B parameters.

> [!success]- Show solution
> **Answer:** Each layer has 256 routed experts (plus one shared expert), but each token routes to only top-8 routed experts; only those 8 experts plus the shared expert execute for that token, so compute per token matches a dense model of roughly 37B parameters while weights for all 256 experts must exist in memory, giving 671B total parameters. The ratio is $37/671 \approx 5.5\%$. Serving still needs memory for all 671B expert weights (even in 4-bit, hundreds of GB), plus expert-parallel communication and routing infrastructure, and the sharing patterns may be uneven across a batch; the active-parameter count governs FLOPs, not storage [7].
>
> **Why:** MoE decouples parameter capacity from per-token FLOPs; total memory is set by all experts, while active compute is set by the selected experts [6][7].

### Question 6

In an MoE layer with $N$ experts and top-1 routing, the router sends 90% of tokens to expert 1. Write the auxiliary load-balancing loss and explain how it penalizes this collapse. How does DeepSeek-V3's bias-adjustment scheme differ?

> [!success]- Show solution
> **Answer:** The auxiliary loss is $\mathcal{L}_{\text{aux}} = \alpha N \sum_{i=1}^{N} f_i P_i$, where $f_i$ is the fraction of tokens routed to expert $i$ and $P_i$ is the mean router probability for expert $i$ over the batch [5]. If expert 1 receives 90% of tokens, $f_1 \approx 0.9$ and the router's mean probability $P_1$ must also be high for tokens to be assigned there, so the product $f_1 P_1$ is large and the gradient pushes the router to reduce $P_1$; because the loss is minimized when $f_i = P_i = 1/N$ (the uniform distribution), it penalizes concentration across experts. DeepSeek-V3 instead adjusts a per-expert bias $b_i$ added only for top-$k$ selection (not for gating weights): overloaded experts get $b_i$ decreased and underloaded experts get $b_i$ increased by $\gamma$ each step, steering assignment toward balance without adding a gradient term that fights the language-modeling objective [7].
>
> **Why:** The auxiliary loss couples balancing to router probabilities through gradients and can conflict with the main objective; bias feedback balances assignments directly while leaving gate weights trained by the primary loss [5][7].

### Question 7

Compare Mamba and Ring Attention as responses to the $O(T^2)$ attention bottleneck. For a 1M-token prompt on one GPU versus eight GPUs, explain which is applicable and why.

> [!success]- Show solution
> **Answer:** Mamba replaces attention with an input-dependent selective state-space recurrence that computes sequence mixing in $O(T)$ time with a fixed-size state, so it can process a 1M-token stream on a single GPU's memory budget and even in streaming fashion; however, its compressed state cannot guarantee exact retrieval of arbitrary tokens from the distant past, unlike full attention [10]. Ring Attention keeps exact attention but shards the sequence across devices in a ring, computing blockwise attention with online softmax while passing K/V blocks around and overlapping communication with computation; it is applicable across 8 GPUs to train or serve much longer sequences than a single device's KV memory allows, but on one GPU the ring has no benefit—single-GPU memory for full $T$-token KV and $O(T^2)$ compute still bind [11]. Thus for one GPU, Mamba (or a hybrid with sparse attention) is the relevant option; for eight GPUs needing exact long-context attention, Ring Attention fits.
>
> **Why:** Mamba changes the asymptotic sequence-mixing operation to linear time with constant state, trading exact recall; Ring Attention parallelizes exact quadratic attention across devices, trading hardware scale and communication for context length [10][11].

### Question 8

A developer takes a trained Llama 3-style model and replaces its RMSNorm with LayerNorm, swaps SwiGLU for a GELU MLP of the same hidden width, and removes QK-Norm, claiming these are mathematically equivalent up to constants. Explain what breaks numerically and functionally, and how to convert the weights correctly.

> [!success]- Show solution
> **Answer:** LayerNorm introduces mean subtraction and a bias term that RMSNorm does not have, so simply swapping modules changes the function; to convert, one must account for the centering (which changes the effective weight matrix by projecting out the all-ones direction) and initialize the LayerNorm bias to zero and gain appropriately—there is no exact constant factor equivalence in general. Swapping SwiGLU for a GELU MLP is not equivalent because SwiGLU multiplies a gated SiLU projection with a separate up-projection and has three weight matrices; a same-width two-matrix GELU MLP has $2dh$ parameters instead of $3dh$ and cannot load the SwiGLU checkpoint weights at all. Removing QK-Norm allows attention logit magnitudes to grow unbounded at long context and large scale, risking training instability and attention entropy collapse. The correct approach is to keep the architecture or perform a careful distillation/uptraining conversion with matching shapes and validation against the original logits, rather than assuming equivalence.
>
> **Why:** These components define learned parameter shapes and normalization geometry, not cosmetic implementation details; zero-shot "simplifications" break state-dict compatibility and change the optimization landscape [8][9][13][14].

## References

[1] Jianlin Su, Yu Lu, Shengfeng Pan et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — introduces rotary position embeddings that encode relative position through rotation of query and key subspaces.

[2] Bowen Peng, Jeffrey Quesnelle, Honglu Fan et al. (2023). *YaRN: Efficient Context Window Extension of Large Language Models.* arXiv:2309.00071. https://arxiv.org/abs/2309.00071 — extends RoPE context windows with NTK-aware frequency scaling, interpolation ramps, and attention temperature correction.

[3] Joshua Ainslie, James Lee-Thorp, Michiel de Jong et al. (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — shares key/value heads across groups of query heads and uptrains existing MHA checkpoints to GQA.

[4] DeepSeek-AI, Aixin Liu, Bei Feng et al. (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model.* arXiv:2405.04434. https://arxiv.org/abs/2405.04434 — introduces Multi-Head Latent Attention with low-rank KV compression and decoupled RoPE for efficient long-context inference.

[5] William Fedus, Barret Zoph, and Noam Shazeer (2021). *Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity.* arXiv:2101.03961. https://arxiv.org/abs/2101.03961 — top-1 sparse MoE routing with an auxiliary load-balancing loss at trillion-parameter scale.

[6] Albert Q. Jiang, Alexandre Sablayrolles, Antoine Roux et al. (2024). *Mixtral of Experts.* arXiv:2401.04088. https://arxiv.org/abs/2401.04088 — 8-expert top-2 sparse MoE language model with 47B total and ~13B active parameters.

[7] DeepSeek-AI, Aixin Liu, Bei Feng et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — 671B-total / 37B-active MoE with MLA, auxiliary-loss-free load balancing, and Multi-Token Prediction.

[8] Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri et al. (2024). *The Llama 3 Herd of Models.* arXiv:2407.21783. https://arxiv.org/abs/2407.21783 — open-weight dense Llama 3 models using RoPE, GQA, RMSNorm, SwiGLU, 128K vocabulary, and long-context training.

[9] An Yang, Anfeng Li, Baosong Yang et al. (2025). *Qwen3 Technical Report.* arXiv:2505.09388. https://arxiv.org/abs/2505.09388 — Qwen3 model family with GQA, QK-Norm, SwiGLU, dense and MoE variants, and hybrid thinking modes.

[10] Albert Gu, Tri Dao (2023). *Mamba: Linear-Time Sequence Modeling with Selective State Spaces.* arXiv:2312.00752. https://arxiv.org/abs/2312.00752 — input-dependent selective SSM with linear-time sequence mixing and constant-size inference state.

[11] Hao Liu, Matei Zaharia, Pieter Abbeel (2023). *Ring Attention with Blockwise Transformers for Near-Infinite Context.* arXiv:2310.01889. https://arxiv.org/abs/2310.01889 — distributes exact blockwise attention around a device ring to scale context length across devices.

[12] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch).* Manning Publications, ISBN 978-1-63343-716-6. Chapters 4–5 — GPT-2 architecture baseline used as the comparison point for all modern variants.

[13] Biao Zhang, Rico Sennrich (2019). *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — RMSNorm removes LayerNorm's mean centering and bias while matching or improving transformer performance.

[14] Noam Shazeer (2020). *GLU Variants Improve Transformer.* arXiv:2002.05202. https://arxiv.org/abs/2002.05202 — introduces gated linear unit feed-forward variants including SwiGLU for transformer blocks.

**Next chapter:** Continue to [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch) (Stage 3B)]].