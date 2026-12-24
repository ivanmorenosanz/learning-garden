---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026), Chapter 2 (pp. 43–81), Appendix C (pp. 361–382), and Appendix D (pp. 383–389)"
  - "Yang, A., Li, A., Yang, B., et al. (2025). Qwen3 Technical Report. arXiv:2505.09388."
  - "Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention Is All You Need. arXiv:1706.03762."
  - "Su, J., Lu, Y., Pan, S., et al. (2021). RoFormer: Enhanced Transformer with Rotary Position Embedding. arXiv:2104.09864."
  - "Ainslie, J., Lee-Thorp, J., de Jong, M., et al. (2023). GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints. arXiv:2305.13245."
  - "Zhang, B., Sennrich, R. (2019). Root Mean Square Layer Normalization. arXiv:1910.07467."
  - "Shazeer, N. (2020). GLU Variants Improve Transformer. arXiv:2002.05202."
  - "Hoffmann, J., Borgeaud, S., Mensch, A., et al. (2022). Training Compute-Optimal Large Language Models. arXiv:2203.15556."
  - "Fedus, W., Zoph, B., Shazeer, N. (2021). Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity. arXiv:2101.03961."
  - "Peng, B., Quesnelle, J., Fan, H., et al. (2023). YaRN: Efficient Context Window Extension of Large Language Models. arXiv:2309.00071."
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|01 — Understanding reasoning models and text generation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]"
tags:
  - ai
  - reasoning-models
  - qwen3
  - kv-cache
  - gqa
  - rope
  - torch-compile
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Qwen3 architecture, KV cache, and torch.compile deep dive

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|Theme 1 — Foundations and verifiers]] · Prev: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/02_Evaluating_Reasoning_With_Math_Verifiers|02 — Evaluating reasoning with math verifiers]] · Next: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|01 — CoT, sampling, and self-consistency]]

> [!abstract] Abstract
> The reasoning techniques in this course all run on one specific dense decoder: Qwen3 0.6B and its larger siblings. This chapter dissects the complete architecture — pre-normalized blocks with RMSNorm, SwiGLU feed-forward networks, rotary position embeddings with $\theta_{\text{base}} = 10^6$, grouped-query attention with QK-Norm, and an explicit KV cache — and derives the memory and arithmetic consequences of each choice [1][2]. It then turns the book's source listings into quantitative engineering rules: exact KV-cache bytes per token per layer, prefill versus decode mask indexing and RoPE offsets, why GQA cuts cache memory and bandwidth by `group_size`, and how the same `Qwen3Model` code loads 1.7B–32B checkpoints and connects to the MoE branch of the Qwen3 family [1][2]. Finally, it analyzes `torch.compile` behavior, dynamic-shape guards, and the measured CPU/GPU throughput table so that readers can diagnose cache and compilation bugs rather than trusting benchmarks blindly.

**In one sentence:** Qwen3 is a modern decoder-only transformer whose RMSNorm, SwiGLU, RoPE, GQA, and QK-Norm choices are tightly coupled to a KV cache that turns generation from quadratic recomputation into linear per-token attention.

**If you remember only one thing:** The KV cache stores two tensors (keys and values) per layer per KV group; its size is $2 \cdot B \cdot L \cdot n_{\text{layers}} \cdot n_{\text{kv\_groups}} \cdot d_{\text{head}} \cdot \text{bytes}$, and every cached-decoding bug reduces to getting the RoPE offset, the causal mask, or the cache reset wrong.

> [!info] New to transformer architecture?
> Imagine a team of readers working through a long document. Each reader (a query head) asks questions of a shared reference shelf (the key/value groups), and because readers ask in a fixed order only earlier pages are available (causal masking). To avoid rereading the whole document for every new word, the team keeps a photocopy of every page's notes on a shelf beside the desk — that shelf is the KV cache. Grouping readers so that several share one shelf cuts storage and fetching time, which is exactly what grouped-query attention does.

```mermaid
flowchart TB
    IN["Token IDs (B, T)"] --> EMB["Token embedding: 151936 x 1024"]
    EMB --> BLK["28 x TransformerBlock"]
    subgraph BLOCK["One pre-normalized block"]
        N1["RMSNorm 1"] --> GQA["Grouped-query attention: 16 query heads, 8 KV groups, QK-Norm, RoPE"]
        GQA --> R1["Add residual"]
        R1 --> N2["RMSNorm 2"]
        N2 --> FF["SwiGLU feed-forward: fc1, fc2, fc3"]
        FF --> R2["Add residual"]
    end
    BLK --> FN["Final RMSNorm"]
    FN --> HEAD["Linear head: 1024 -> 151936 logits"]
    HEAD --> OUT["Next-token distribution"]
    CACHE["KV cache: one (K, V) pair per layer"] <--> GQA
    BLOCK -.-> BLK
```

*Figure 1: The Qwen3 data path with the three modern replacements over GPT-2: pre-normalization with RMSNorm, grouped-query attention with QK-Norm and RoPE, and a SwiGLU gated feed-forward network. The KV cache is read and appended by every attention layer during decoding.*

## 1. From GPT-2 to Qwen3: what changed and why

Qwen3 (2025) keeps the decoder-only transformer backbone introduced by Vaswani et al. (2017) but updates five design choices relative to GPT-2 (2019) [1][2][3]. LayerNorm becomes RMSNorm; learned absolute position embeddings become rotary position embeddings; multi-head attention becomes grouped-query attention; a two-layer GELU feed-forward becomes a three-projection SwiGLU; and an extra RMSNorm is applied to queries and keys before attention scores are computed [1]. The book's Appendix C implements each change from scratch in roughly 120 lines of PyTorch, and the same `Qwen3Model` class is reused unchanged from 0.6B up to 32B dense checkpoints [1].

*Table 1: Component-by-component evolution from GPT-2 (2019) to Qwen3 (2025), with the primary source for each mechanism.*

| Component | GPT-2 (2019) | Qwen3 (2025) | Why it matters in Qwen3 | Source |
| --- | --- | --- | --- | --- |
| Normalization | LayerNorm with bias, mean-centering | RMSNorm, no mean-centering, no bias by default; float32 accumulation | Cheaper reductions, better GPU communication, stable scales | [1][4] |
| Position handling | Learned absolute embedding added to tokens | RoPE rotates queries and keys by token position | Relative-position sensitivity with zero added parameters | [1][5] |
| Attention | Multi-head attention, one K/V head per query head | Grouped-query attention with 8 KV groups for 16 query heads | Halves KV-cache size and bandwidth with comparable quality | [1][6] |
| Attention stabilization | None inside attention | QK-Norm: RMSNorm on each query and key head before dot products | Bounds attention logits and stabilizes training | [1][2] |
| Feed-forward | Two linear layers with GELU | SwiGLU: $\operatorname{SiLU}(W_1 x) \odot (W_2 x)$ then $W_3$ | Gating raises expressivity with fewer parameters than doubled width | [1][7] |
| Output head | Weight-tied embedding matrix | Untied linear head $1024 \to 151{,}936$, bias-free | Standard modern Qwen3 checkpoint layout | [1] |

### 1.1 RMSNorm: cheaper normalization with float32 accumulation

RMSNorm scales each token vector by its root mean square rather than centering and dividing by standard deviation [4]. For a vector $x \in \mathbb{R}^{d}$ with learnable gain $\gamma \in \mathbb{R}^{d}$ and $\epsilon = 10^{-6}$:

$$\operatorname{RMSNorm}(x) = \frac{x}{\sqrt{\frac{1}{d}\sum_{i=1}^{d} x_i^2 + \epsilon}} \odot \gamma$$

Here $x_i$ is the $i$-th feature of one token, $d$ is the embedding dimension, $\epsilon$ prevents division by zero, and $\gamma$ is initialized to ones; the book's implementation omits the optional shift term and casts to float32 before computing the variance, then returns the original dtype [1]. Avoiding mean-centering removes one cross-feature reduction, which lowers GPU synchronization overhead at scale [1].

**Bad:** computing the RMS in bfloat16 during training and letting small activations underflow the reciprocal square root.

**Good:** promoting to float32 for the variance and `rsqrt`, multiplying by the gain, then casting back to the input dtype, exactly as the book's `qwen3_compatible=True` path does [1].

### 1.2 SwiGLU: gating beats raw parameter count

The feed-forward block is a gated linear unit with SiLU activation [7]. With input $x \in \mathbb{R}^{d_{\text{model}}}$, hidden width $d_{\text{ff}} = 3072$, and all biases disabled:

$$\operatorname{FFN}(x) = W_3\big(\operatorname{SiLU}(W_1 x) \odot W_2 x\big), \qquad \operatorname{SiLU}(u) = u\,\sigma(u)$$

Here $W_1, W_2 \in \mathbb{R}^{3072 \times 1024}$, $W_3 \in \mathbb{R}^{1024 \times 3072}$, $\sigma$ is the logistic sigmoid, and $\odot$ is element-wise multiplication [1]. At first glance three matrices look more expensive than GPT-2's two, but in Qwen3 0.6B each input projection is half the width a standard block would use: $3 \times 1024 \times 3072 = 9{,}437{,}184$ parameters versus $2 \times 1024 \times 6144 = 12{,}582{,}912$ for an equivalent two-layer block [1]. The gating product adds a multiplicative interaction that improves quality despite the smaller parameter count.

### 1.3 RoPE: rotary positions and the split-halves layout

RoPE encodes position $m$ by rotating pairs of query and key features by an angle proportional to $m$, so the dot product between a query at $m$ and a key at $n$ depends only on the relative offset $m-n$ [5]. The book's implementation precomputes inverse frequencies with $\theta_{\text{base}} = 1{,}000{,}000$ for Qwen3 (not GPT-2's $10{,}000$) and context length $40{,}960$ [1]:

$$\theta_k = \theta_{\text{base}}^{-2k/d_h}, \qquad k = 0, 1, \dots, \frac{d_h}{2} - 1$$

$$\operatorname{RoPE}(x, m) = \begin{pmatrix} x_1 \cos(m\theta) - x_2 \sin(m\theta) \\ x_1 \sin(m\theta) + x_2 \cos(m\theta) \end{pmatrix}$$

Here $d_h = 128$ is the head dimension, $\theta_k$ is the inverse frequency for dimension pair $k$, $x_1$ is the first half of the head vector, and $x_2$ is the second half [1]. The split-halves layout used in the book and Hugging Face Transformers is mathematically equivalent to the interleaved even/odd layout of the original paper; both pair dimensions into 2D rotations, differing only in which dimensions form a pair [1][5]. During cached decoding, `apply_rope` takes `offset=start_pos` so the new token receives the true sequence position rather than restarting from zero [1].

Qwen3 0.6B advertises a 40,960-token context although the model was trained on 32,768 tokens; the extra 8,192 slots reserve room for prompts alongside a 32,768-token generation budget [1]. Context-extension methods such as YaRN are not recommended for ordinary shorter prompts because they can slightly degrade quality below the native length [1][8].

### 1.4 GQA and QK-Norm

Grouped-query attention shares each key and value head across a group of query heads [6]. In Qwen3 0.6B there are 16 query heads and 8 KV groups, so `group_size = 2`: the query projection has $16 \times 128 = 2048$ output features while key and value projections each have $8 \times 128 = 1024$ [1]. GQA sits between multi-head attention (one KV head per query head) and multi-query attention (a single shared KV head); the original GQA paper shows that uptrained GQA matches MHA quality while cutting key/value storage [6]. Qwen3 also applies RMSNorm to each query head and each key head immediately before the attention dot product; this QK-Norm stabilizes attention logits during training [1][2]:

$$\operatorname{Attn}(Q, K, V) = \operatorname{softmax}\!\left(\frac{\operatorname{RoPE}(Q)\operatorname{RoPE}(K)^T}{\sqrt{d_h}} + M\right) V$$

Here $Q$ has 16 heads, $K$ and $V$ have 8 grouped heads repeated twice via `repeat_interleave`, $d_h = 128$, $M$ is the causal mask with zero on and below the diagonal and $-\infty$ above it, and the softmax is row-wise [1]. After the attention output is reshaped to $2048$ features, `out_proj` maps it back to $1024$ [1]. RMSNorm, GQA, and the full pre-normalized block appear below as a compact reference implementation whose parameter counts match the 0.6B configuration.

> [!question]- Think first: Qwen3 0.6B has 16 query heads and 8 KV groups with head dimension 128. If you converted the model to plain multi-head attention with 16 KV heads, by what factor would the KV cache grow, and which tensors would change shape?
> **Solution:** The cache would double. Under standard MHA every query head owns a key and value head, so the cache stores 16 KV heads instead of 8; key-valued tensors per token per layer grow from $2 \times 8 \times 128$ to $2 \times 16 \times 128$ features. Query and output-projection shapes would stay at 2048 features, but `W_key` and `W_value` outputs would double from 1024 to 2048, and `repeat_interleave` would disappear.

## 2. The Qwen3 block in runnable PyTorch

The listing below is a self-contained reference for the 0.6B block dimensions. It implements `RMSNorm`, split-halves RoPE, grouped-query attention with QK-Norm and a simple tuple-based KV cache, and a SwiGLU feed-forward network. The final test checks that cached decoding produces the same next-token logits as a full uncached forward pass — the invariant every implementation must preserve.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class RMSNorm(nn.Module):
    def __init__(self, emb_dim, eps=1e-6):
        super().__init__()
        self.eps = eps
        self.scale = nn.Parameter(torch.ones(emb_dim))

    def forward(self, x):
        input_dtype = x.dtype
        x = x.to(torch.float32)
        variance = x.pow(2).mean(dim=-1, keepdim=True)
        norm_x = x * torch.rsqrt(variance + self.eps)
        return (norm_x * self.scale).to(input_dtype)

def rope_params(head_dim, theta_base=1_000_000.0, context_length=4096):
    assert head_dim % 2 == 0
    inv_freq = 1.0 / (theta_base ** (
        torch.arange(0, head_dim, 2, dtype=torch.float32) / head_dim
    ))
    positions = torch.arange(context_length, dtype=torch.float32)
    angles = positions[:, None] * inv_freq[None, :]
    angles = torch.cat([angles, angles], dim=1)
    return torch.cos(angles), torch.sin(angles)

def apply_rope(x, cos, sin, offset=0):
    b, h, seq_len, head_dim = x.shape
    x1, x2 = x[..., : head_dim // 2], x[..., head_dim // 2 :]
    c = cos[offset: offset + seq_len].unsqueeze(0).unsqueeze(0)
    s = sin[offset: offset + seq_len].unsqueeze(0).unsqueeze(0)
    rotated = torch.cat((-x2, x1), dim=-1)
    return ((x * c) + (rotated * s)).to(dtype=x.dtype)

class GroupedQueryAttention(nn.Module):
    def __init__(self, d_in=1024, num_heads=16, num_kv_groups=8,
                 head_dim=128, qk_norm=True):
        super().__init__()
        assert num_heads % num_kv_groups == 0
        self.num_heads = num_heads
        self.num_kv_groups = num_kv_groups
        self.group_size = num_heads // num_kv_groups
        self.head_dim = head_dim
        self.d_out = num_heads * head_dim
        self.W_query = nn.Linear(d_in, self.d_out, bias=False)
        self.W_key = nn.Linear(d_in, num_kv_groups * head_dim, bias=False)
        self.W_value = nn.Linear(d_in, num_kv_groups * head_dim, bias=False)
        self.out_proj = nn.Linear(self.d_out, d_in, bias=False)
        self.q_norm = RMSNorm(head_dim) if qk_norm else None
        self.k_norm = RMSNorm(head_dim) if qk_norm else None

    def forward(self, x, cos, sin, start_pos=0, cache=None):
        b, t, _ = x.shape
        q = self.W_query(x).view(b, t, self.num_heads, self.head_dim).transpose(1, 2)
        k_new = self.W_key(x).view(b, t, self.num_kv_groups, self.head_dim).transpose(1, 2)
        v_new = self.W_value(x).view(b, t, self.num_kv_groups, self.head_dim).transpose(1, 2)
        if self.q_norm is not None:
            q = self.q_norm(q)
            k_new = self.k_norm(k_new)
        q = apply_rope(q, cos, sin, offset=start_pos)
        k_new = apply_rope(k_new, cos, sin, offset=start_pos)
        if cache is not None:
            k = torch.cat([cache[0], k_new], dim=2)
            v = torch.cat([cache[1], v_new], dim=2)
        else:
            k, v = k_new, v_new
        next_cache = (k, v)
        k_rep = k.repeat_interleave(self.group_size, dim=1)
        v_rep = v.repeat_interleave(self.group_size, dim=1)
        scores = (q @ k_rep.transpose(2, 3)) / (self.head_dim ** 0.5)
        total_len = k.shape[2]
        causal = torch.triu(
            torch.ones(total_len, total_len, dtype=torch.bool), diagonal=1
        )
        # During decode (t=1), the single query attends to all cached positions.
        if t == 1:
            mask = torch.zeros_like(scores, dtype=torch.bool)
        else:
            rows = total_len - t
            mask = causal[rows:total_len, :total_len]
            mask = mask[None, None, :, :]
        scores = scores.masked_fill(mask, float("-inf"))
        weights = torch.softmax(scores, dim=-1)
        ctx = (weights @ v_rep).transpose(1, 2).reshape(b, t, self.d_out)
        return self.out_proj(ctx), next_cache

class FeedForward(nn.Module):
    def __init__(self, emb_dim=1024, hidden_dim=3072):
        super().__init__()
        self.fc1 = nn.Linear(emb_dim, hidden_dim, bias=False)
        self.fc2 = nn.Linear(emb_dim, hidden_dim, bias=False)
        self.fc3 = nn.Linear(hidden_dim, emb_dim, bias=False)

    def forward(self, x):
        return self.fc3(F.silu(self.fc1(x)) * self.fc2(x))

# Invariant test: cached step-by-step logits match one full forward pass.
torch.manual_seed(0)
attn = GroupedQueryAttention().eval()
cos, sin = rope_params(128, context_length=64)
x = torch.randn(1, 12, 1024)
with torch.no_grad():
    full_out, _ = attn(x, cos, sin, start_pos=0, cache=None)
    cache, outs = None, []
    for i in range(12):
        y, cache = attn(x[:, i:i+1], cos, sin, start_pos=i, cache=cache)
        outs.append(y)
    cached_out = torch.cat(outs, dim=1)
print("max abs diff:", (full_out - cached_out).abs().max().item())
```

The test prints a maximum absolute difference on the order of $10^{-6}$ in float32; if it is large, the mask slice or RoPE offset is wrong. Notice that the prefill branch masks the whole $T \times T$ block, while the single-token decode branch needs no causal triangle because its one query may attend to every cached position [1].

## 3. KV-cache indexing: prefill versus decode

The book's `Qwen3Model.forward` distinguishes two regimes through `self.current_pos`, a scalar that tracks how many tokens are already cached [1]. Without a cache, `pos_start = 0` and the mask is a $T \times T$ upper-triangular matrix, later broadcast to shape $(1, 1, T, T)$. With a cache, `pos_start` is the cache length $K$, `pos_end = K + T`, and the mask is sliced from a $L \times L$ triangular matrix where $L = K + T$ as rows `[K:L, :L]`, giving shape $(1, 1, T, K + T)$; each new query sees all $K$ cached keys plus the causal prefix among the $T$ new tokens [1]. After the block loop, the cache is updated in place through `KVCache.update(layer_idx, next_cache)` and `reset_kv_cache()` sets `current_pos = 0` [1].

```mermaid
flowchart LR
    subgraph PREFILL["Prefill: one call with T prompt tokens"]
        P1["input_ids: shape (B, T)"] --> P2["RoPE positions 0 to T-1"]
        P2 --> P3["Causal mask: (1, 1, T, T)"]
        P3 --> P4["Store K, V for all T tokens"]
        P4 --> P5["current_pos = T"]
    end
    subgraph DECODE["Decode: one token per call"]
        D1["next_token: shape (B, 1)"] --> D2["RoPE offset = current_pos"]
        D2 --> D3["Mask: (1, 1, 1, K+1), all valid"]
        D3 --> D4["Concatenate new K, V with cache along dim 2"]
        D4 --> D5["current_pos += 1"]
    end
    P5 --> D1
    D4 --> L1["Logits at last position -> sample next token"]
```

*Figure 2: Prefill and decode views of the same attention layer. The prefill pass builds the cache and materializes a square causal mask; each decode pass feeds one token, rotates it at position `current_pos`, and appends its keys and values to the cached tensors.*

### 3.1 Exact cache memory math

For a batch of $B$ sequences at context length $L$, each layer stores keys and values for $n_{\text{kv\_groups}}$ heads of dimension $d_{\text{head}}$ in a given dtype of $b$ bytes per element:

$$M_{\text{KV}} = 2 \cdot B \cdot L \cdot n_{\text{layers}} \cdot n_{\text{kv\_groups}} \cdot d_{\text{head}} \cdot b$$

Here the leading factor 2 accounts for both keys and values, $n_{\text{layers}}$ is the number of transformer blocks, and $b = 2$ for bfloat16 or float16 [1]. For Qwen3 0.6B with 28 layers, 8 KV groups, and $d_{\text{head}} = 128$, one token costs $2 \times 8 \times 128 \times 2 = 4096$ bytes per layer, or $28 \times 4096 = 114{,}688$ bytes ($112$ KiB) across all layers. A 4096-token sequence therefore needs $4096 \times 112$ KiB $= 448$ MiB of cache, and a batch of 8 sequences at length 2048 needs $8 \times 2048 \times 114{,}688 = 1{,}879{,}048{,}192$ bytes, about $1.75$ GiB.

*Table 2: KV-cache memory and attention-shape comparison for Qwen3 0.6B at bfloat16, using 28 layers, $d_{\text{head}} = 128$, and $L = 4096$ tokens per sequence.*

| Attention variant | KV groups | Bytes per token per layer | Bytes per token, all layers | Cache, 1 sequence at L=4096 | Cache, batch 8 at L=2048 |
| --- | --- | --- | --- | --- | --- |
| Multi-head (MHA) | 16 | 8192 | 229,376 (224 KiB) | 896 MiB | 3.50 GiB |
| Grouped-query (Qwen3) | 8 | 4096 | 114,688 (112 KiB) | 448 MiB | 1.75 GiB |
| Multi-query (MQA) | 1 | 512 | 14,336 (14 KiB) | 56 MiB | 224 MiB |

The same formula scales sharply with model size. For Qwen3 32B with 64 layers and 8 KV groups, one bfloat16 token costs $2 \times 8 \times 128 \times 2 \times 64 = 262{,}144$ bytes ($256$ KiB); a single 32,768-token context therefore requires $32{,}768 \times 256$ KiB $= 8$ GiB of KV cache, while an MHA version with 64 KV groups would require $64$ GiB for the same sequence [2]. At long contexts and large batches the cache overtakes the weights as the dominant memory consumer, which is why paged allocation and cache quantization exist in production serving stacks [9].

**Bad:** estimating serving memory only as `parameters × 2 bytes` and then discovering at runtime that a batch of long reasoning traces runs out of memory.

**Good:** summing weights, KV cache, activations, and framework buffers, using the cache formula above per batch and context length before selecting batch size [1][9].

### 3.2 Why the cache changes attention work, not the model

Uncached generation recomputes keys, values, and scores for every prior token at every step. For a prompt of $T$ tokens and $N$ generated tokens, per-layer attention-score work without a cache scales as $\sum_{s=0}^{N-1} O((T+s)^2) = O(T^2 N + T N^2 + N^3)$, while a cached prefill plus decode loop costs $O(T^2) + \sum_{s=0}^{N-1} O(T+s) = O(T^2 + T N + N^2)$ [1]. The KV cache does not change the mathematical function: with correct masks, positions, and resets, cached and uncached forward passes are identical. Its real-world effect is even larger than the FLOP count suggests because decode steps are memory-bandwidth-bound — each generated token must read the entire cache of keys and values from memory, so halving KV heads with GQA halves that read traffic at every step [6]. The atomic treatment of attention variants and cache mechanics lives in [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]].

> [!question]- Think first: A batch of 4 sequences uses Qwen3 0.6B at context length 8192 in float16. Compute the KV-cache size in GiB. If you switch to storing the cache in 8-bit keys and values with per-head scales, how does the cache change and what is the trade-off?
> **Solution:** Using $M_{\text{KV}} = 2 \cdot B \cdot L \cdot n_{\text{layers}} \cdot n_{\text{kv\_groups}} \cdot d_{\text{head}} \cdot b$ with $B=4$, $L=8192$, $n_{\text{layers}}=28$, $n_{\text{kv\_groups}}=8$, $d_{\text{head}}=128$, $b=2$: each token costs 114,688 bytes; total tokens $4 \times 8192 = 32{,}768$; product is $3{,}758{,}096{,}384$ bytes $= 3.5$ GiB. Quantizing to 1 byte per element halves the cache to 1.75 GiB (plus small scale overhead), trading memory bandwidth and capacity for quantization error in attention scores and values that can lower long-context accuracy.

## 4. Scaling from Qwen3 0.6B to 8B, 32B, and MoE

Appendix D shows that moving to larger dense Qwen3 checkpoints is a configuration and checkpoint-loading change, not a new architecture [1]. The repository provides dictionaries `QWEN3_CONFIG_1_7B`, `QWEN3_CONFIG_4B`, `QWEN3_CONFIG_8B`, `QWEN3_CONFIG_14B`, and `QWEN3_CONFIG_32B`, while the model code, RoPE, GQA, RMSNorm, SwiGLU, and KV-cache logic remain the same [1]. Larger official checkpoints ship as safetensors files, sometimes sharded through `model.safetensors.index.json`; the helper `download_from_huggingface_from_snapshots` downloads the snapshot and `load_hf_weights_into_qwen` maps Hugging Face parameter names onto the from-scratch module names [1]. The tokenizer file is copied from the snapshot's generic `tokenizer.json` to a distinguishable `tokenizer-base.json` or `tokenizer-reasoning.json`, and reasoning variants require `apply_chat_template=True`, `add_generation_prompt=True`, and `add_thinking=True` [1].

*Table 3: Qwen3 dense variants reported in Appendix D and the Qwen3 technical report, with approximate bfloat16 weight memory (2 bytes per parameter).*

| Model | Layers | $d_{\text{model}}$ | $d_{\text{ff}}$ | Query heads | KV groups | Weight memory (bf16) |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen3 0.6B | 28 | 1024 | 3072 | 16 | 8 | ~1.2 GB |
| Qwen3 1.7B | 28 | 2048 | 6144 | 16 | 8 | ~3.4 GB |
| Qwen3 4B | 32 | 2560 | 9728 | 32 | 8 | ~8 GB |
| Qwen3 8B | 28 | 4096 | 12288 | 32 | 8 | ~16 GB |
| Qwen3 14B | 40 | 5120 | 17408 | 40 | 8 | ~28 GB |
| Qwen3 32B | 64 | 5120 | 25600 | 64 | 8 | ~64 GB |

The 1.7B, 4B, 8B, 14B, and 32B dimensions are those shown in Appendix D Figure D.1 and the memory column is Appendix D Table D.2; KV groups and context length follow the Qwen3 technical report [1][2]. These weight numbers are lower bounds: activations, temporary buffers, the KV cache, and duplicate tensors during loading all add to peak memory [1]. Moving up the ladder is governed by pretraining compute-optimal scaling laws (Chinchilla) and stabilized by architectural scaling choices; for a fixed training budget, larger models require proportionally more data to stay compute-optimal [10].

Beyond the dense family, Qwen3 also includes sparse mixture-of-experts (MoE) variants such as 30B-A3B and 235B-A22B that activate only a fraction of parameters per token [2]. The book's `Qwen3Model` does not implement MoE routing, but the architectural idea is the same transformer block with the feed-forward module replaced by a router and several experts; SwiGLU-style experts and top-$k$ routing are the established recipe from Switch Transformers and modern MoE models [11]. For the reasoning course, the dense 0.6B model is the teaching vehicle; the 4B model is the book's worked larger example, and the 8B/32B models are natural next steps when hardware allows [1].

### 4.1 Context extension and the 40,960-token budget

Qwen3 0.6B's configuration sets `context_length = 40_960`, while the model was originally trained on 32,768 tokens; the extra 8,192 positions reserve room for prompts while leaving the full 32,768 tokens available for generation [1]. RoPE tables are precomputed for the configured context length and stored as non-persistent buffers, so they travel with the device but are not written into checkpoints [1]. Techniques such as YaRN scale RoPE frequencies and attention temperature to extend context windows beyond the pretraining length [8], but the Qwen3 report advises against enabling them routinely because they can slightly degrade performance in shorter contexts; the book's appendix repeats this caution [1][2].

> [!warning] Production / technical rigor note
> Appendix D's memory table counts only weights. A production deployment must also budget KV cache, activations, and load-time duplication; for long reasoning traces the KV cache can exceed the weights. The book's `torch.cat` cache growth is simple and correct but causes repeated allocations and copies; serving systems preallocate contiguous blocks or page them like virtual memory [1][9]. Also avoid assuming that a larger dense checkpoint is strictly better for a fixed latency budget — a 32B model at batch size 1 can be slower per token than a 4B model and still be memory-bound on weight reads.

## 5. `torch.compile`: modes, dynamic shapes, and measured throughput

`torch.compile` traces the model's operations with TorchDynamo into a graph and hands it to a backend (Inductor by default) that fuses pointwise operations, reduces Python dispatch overhead, and emits optimized kernels [1]. The book's measured gains are large on CPU and smaller on GPU for this tiny model: compilation alone raises Mac Mini M4 CPU decoding from 5 to 6 tokens/sec, KV caching raises it to 28 tokens/sec, and cache plus compile reaches 68 tokens/sec; on an H100, regular decoding is 51 tokens/sec and compiled regular decoding is 164 tokens/sec, while the compiled cached run was 141 tokens/sec at cache size 1 [1]. That last row is a useful warning: the asymptotically superior cache can lose to a compiled uncached path at short generation lengths on GPU when the cache grows by concatenation and the batch is one [1].

```python
import torch

# The book's compiler flags and model preparation pattern.
torch._dynamo.config.allow_unspec_int_on_nn_module = True
model = model.eval()
compiled = torch.compile(model)          # default mode; first call warms up

# Warm-up before timing: compilation happens on the first invocation.
with torch.inference_mode():
    _ = compiled(torch.tensor([[1, 2, 3]], dtype=torch.long))
    start = torch.cuda.Event(enable_timing=True)
    end = torch.cuda.Event(enable_timing=True)
    start.record()
    out = compiled(torch.tensor([[4]], dtype=torch.long))
    end.record()
    torch.cuda.synchronize()
    print("decode step ms:", start.elapsed_time(end))
```

The flag `allow_unspec_int_on_nn_module = True` lets Dynamo specialize on Python integer state such as `current_pos` without repeatedly guarding on an unspecified attribute; the book's appendices show it in the evaluation and Chainlit scripts [1]. In PyTorch semantics, `torch.compile` supports several modes: default balances compile time and speed; `reduce-overhead` uses CUDA graphs to cut launch overhead for small static shapes; `max-autotune` searches kernel configurations at the cost of long compile time; and `dynamic=True` (or dynamic shapes) allows changing sequence lengths without recompilation at the cost of some optimization. Cache tensors that grow by `torch.cat` change shape every decode step; with static-shape compilation this can trigger recompilation or graph breaks unless shapes are marked dynamic or the cache is preallocated. Warm-up calls must be excluded from latency measurements because compilation dominates the first invocation [1].

*Table 4: `torch.compile` operational properties and their practical consequences for a KV-cached Qwen3 loop.*

| Property | Behavior | Consequence for Qwen3 decoding | Mitigation |
| --- | --- | --- | --- |
| First-call compilation | Graph capture and kernel codegen happen on first invocation | First token is slow; benchmark without warm-up is misleading | Run a warm-up forward pass before timing [1] |
| Python state guards | Module attributes like `current_pos` may be specialized or cause recompilation | Cache counter changes can trigger repeated recompiles | Set `allow_unspec_int_on_nn_module = True` [1] |
| Dynamic tensor shapes | `torch.cat` makes cache length change every step | Static graphs recompile on shape changes | Preallocate cache buffers or use dynamic shapes |
| CUDA graphs (`reduce-overhead`) | Replays captured kernels for identical shapes | Helps small-batch launch-bound decode; fragile with changing shapes | Use static buffers and stable batch size |
| Memory overhead | Inductor may keep extra buffers and compiled graphs | GPU memory rises from 1.55 GB to 1.81 GB in the book's run [1] | Account for compile memory in batch planning |

**Bad:** timing the first call of a freshly compiled generation loop and concluding that compilation made the model slower.

**Good:** warming up, fixing seeds and prompt lengths, measuring steady-state tokens per second, and reporting hardware, dtype, batch size, and whether the KV cache was preallocated [1].

## 6. Tokenizer and checkpoint conventions

The Qwen3 tokenizer in Appendix C is a thin wrapper around Hugging Face `tokenizers` that preserves special tokens by splitting text on a regex for `<|...|>` markers before subword encoding [1]. It distinguishes base and reasoning checkpoints by filename: files containing `base` without `reasoning` use `<|endoftext|>` as the end-of-sequence token, while reasoning files use `<|im_end|>`; the padding token is `<|endoftext|>` [1]. When `apply_chat_template=True` the tokenizer wraps the user message as `<|im_start|>user ... <im_end|>\n` and optionally appends `<|im_start|>assistant`; with `add_thinking=True` it stops right after the newline, whereas with `add_thinking=False` it inserts an empty `think` block so the hybrid reasoning model can answer without a reasoning trace [1]. Getting this convention wrong is a common source of "the model works in a notebook but not in my app" bugs because base and reasoning checkpoints expect different end tokens and prompt formats.

> [!question]- Think first: You load a chapter 8 distillation checkpoint by pointing the chat script at a custom checkpoint path, but the model repeats the question and never produces a boxed answer. What tokenizer settings and end-of-sequence tokens should you check?
> **Solution:** Distillation traces were formatted with the reasoning tokenizer and `think` tags, so the chat script must keep `WHICH_MODEL = "reasoning"`, which loads `tokenizer-reasoning.json` with chat template, generation prompt, and thinking enabled, and expects `<|im_end|>` as EOS. Mixing in the base tokenizer, omitting the chat template, or stopping only on `<|endoftext|>` changes the prompt distribution the student saw during training and can cause degenerate continuations [1].

## 7. Architecture, cache, and compile checklist

When reproducing the book's speedups, separate the three effects: the KV cache changes algorithmic work; GQA changes cache size and memory traffic; `torch.compile` changes kernel efficiency for a fixed algorithm. A clean experiment varies one factor at a time and verifies equivalence between cached and uncached greedy outputs [1]. For long reasoning traces, the KV cache is mandatory; for tiny models and single short sequences on GPU, compilation and cache implementation details decide whether the asymptotic win appears [1]. The production follow-up lives in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]], while the reasoning-specific use of this substrate continues in Theme 2 and Theme 3.

> [!question]- Think first: You want to run Qwen3 32B with 16,384-token reasoning traces at batch size 4 on a GPU with 80 GB. Estimate weight memory and KV-cache memory in bfloat16 and decide whether the batch fits, naming the levers you would pull first.
> **Solution:** Weights are about 64 GB. The KV cache is $2 \times 4 \times 16384 \times 64 \times 8 \times 128 \times 2 = 17{,}179{,}869{,}184$ bytes $= 16$ GiB, already pushing total memory to roughly 80 GB before activations and temporary buffers. Levers: use the 14B or 8B model, reduce batch size or truncate traces, quantize or page the KV cache, offload to CPU with paged attention, or serve with a framework that streams experts and shares prefixes; simply lowering precision of activations and cache to fp8 int8 helps roughly 2× in cache memory but requires accuracy checks [1][9].

## Key takeaways

- Qwen3 replaces LayerNorm with RMSNorm, learned positions with RoPE ($\theta_{\text{base}} = 10^6$), MHA with GQA (8 KV groups for 16 query heads in 0.6B), and GELU MLP with SwiGLU, and adds QK-Norm for attention stability [1][2].
- RMSNorm needs no mean-centering or bias and accumulates statistics in float32; SwiGLU has fewer parameters than a doubled-width two-layer MLP while adding a gating interaction [1][4][7].
- GQA shares each key/value projection across `group_size` query heads, halving KV-cache size and memory-read traffic relative to MHA in Qwen3 0.6B [1][6].
- The KV cache stores keys and values per layer per KV group: $M_{\text{KV}} = 2 \cdot B \cdot L \cdot n_{\text{layers}} \cdot n_{\text{kv\_groups}} \cdot d_{\text{head}} \cdot b$; the book's 0.6B cache is 112 KiB per token and reaches 448 MiB for a 4096-token sequence [1].
- Prefill uses a $T \times T$ causal mask starting at position 0 and fills the cache; each decode step passes one token with RoPE offset equal to `current_pos`, uses an all-valid mask against $K+1$ cached positions, and appends its keys and values [1].
- Cached and uncached greedy decoding must produce identical logits and tokens; RoPE offsets, causal mask slices, and cache resets are the three classic bug sites.
- Larger Qwen3 dense checkpoints reuse the same code through configuration dictionaries and safetensors shard loading; Qwen3 also has MoE variants outside the book's model code [1][2].
- `torch.compile` fuses operations and cuts dispatch overhead; warm-up, dynamic-shape guards, `allow_unspec_int_on_nn_module`, and CUDA-graph modes explain most compile-time surprises [1].

## Chapter exam

Pass bar: reproduce the derivations, parameter counts, cache bytes, and cached-decoding invariants from memory; see [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

Compute the parameter count of one Qwen3 0.6B transformer block's attention module and feed-forward module from the configuration (`emb_dim=1024`, 16 query heads, 8 KV groups, `head_dim=128`, `hidden_dim=3072`) and explain why the held-out output projection has the shape it has.

> [!success]- Show solution
> **Answer:** Attention: $W_q$ is $1024 \times (16 \times 128) = 1024 \times 2048 = 2{,}097{,}152$; $W_k$ and $W_v$ are each $1024 \times (8 \times 128) = 1024 \times 1024 = 1{,}048{,}576$; `out_proj` is $2048 \times 1024 = 2{,}097{,}152$; total attention projections $= 6{,}291{,}456$ parameters, plus the two QK-Norm gains of 128 each. Feed-forward: three matrices of $1024 \times 3072$ give $3 \times 3{,}145{,}728 = 9{,}437{,}184$. The output projection maps the concatenated 16 query-head context vectors of width 128 (total 2048) back to the residual width 1024.
>
> **Why:** Query head count sets the query/output-projection width; KV group count sets the smaller key/value-projection width, which is the parameter saving from GQA.

### Question 2

A teammate argues that Qwen3's three-matrix feed-forward must have more parameters than GPT-2's two-matrix one because it has three layers. Refute the argument with the Qwen3 0.6B numbers and state the benefit of gating.

> [!success]- Show solution
> **Answer:** Qwen3 uses $3 \times 1024 \times 3072 = 9{,}437{,}184$ parameters; a standard two-layer MLP at twice the hidden width $6144$ uses $2 \times 1024 \times 6144 = 12{,}582{,}912$. The SwiGLU block has about 25% fewer parameters while gaining the element-wise gate $\operatorname{SiLU}(W_1 x) \odot W_2 x$, which increases expressivity.
>
> **Why:** In gated linear units the two input projections split the width instead of duplicating a wide hidden layer; the multiplicative interaction, not raw depth, drives the quality gain [1][7].

### Question 3

Derive the per-token KV-cache memory of Qwen3 0.6B in bfloat16 and compute the total cache for a batch of 8 sequences of 2048 tokens. Contrast the result with plain MHA at 16 KV heads.

> [!success]- Show solution
> **Answer:** Per token per layer: $2 \times 8 \times 128 \times 2 = 4096$ bytes; times 28 layers $= 114{,}688$ bytes ($112$ KiB). Batch 8 at 2048 tokens: $8 \times 2048 \times 114{,}688 = 1{,}879{,}048{,}192$ bytes $\approx 1.75$ GiB. With MHA at 16 KV heads the per-token cost doubles to 229,376 bytes and the batch cache becomes 3.50 GiB.
>
> **Why:** The factor 2 counts keys and values, and KV groups — not query heads — determine how many key/value vectors are stored per layer.

### Question 4

During cached decoding, the mask has shape $(1, 1, 1, K+1)$ and RoPE receives `offset=K`. Explain what goes wrong if the code instead passes the full prompt plus new tokens with a non-empty cache, or uses `offset=0` for each new token.

> [!success]- Show solution
> **Answer:** Passing the full sequence with a non-empty cache appends duplicate keys and values for all prompt tokens, so the query attends over repeated history and positions shift; using `offset=0` rotates the new token as if it sat at position 0, so its relative distances to cached keys are wrong. The invariant is that each decode call must process exactly the uncached token(s), with position indices equal to the cumulative token count already processed, and the mask must allow attention to all $K$ cached keys plus the current token.
>
> **Why:** Causal attention makes past K/V reusable only if each token is written exactly once at its true sequence position; either mistake changes the attention distribution and breaks cached/uncached equivalence [1].

### Question 5

Explain why the `Qwen3Model.forward` prefill mask has shape $(1, 1, T, T)$ while the cached branch slices a triangular mask to shape $(1, 1, T, K+T)$. What must be true for the mask when $T=1$?

> [!success]- Show solution
> **Answer:** In prefill there are no cached tokens, so every query position $i$ attends only to keys at positions $0 \dots i$, which is exactly an upper-triangular mask of size $T \times T$. With a cache of length $K$ and $T$ new tokens, the full causal mask is $(K+T) \times (K+T)$; taking only the rows for the new positions gives $T \times (K+T)$, allowing each new query to see all $K$ cached keys plus the valid new prefix. When $T=1$ at decode, the single row attends to all $K+1$ positions, so no entry is masked.
>
> **Why:** The cache extends the key axis while only the new query rows are computed; broadcasting `(1, 1, T, K+T)` over batch and heads is just a memory-shape convenience [1].

### Question 6

The book reports that on a Mac Mini M4 CPU, decoding is 5 tokens/sec regular, 6 tokens/sec compiled regular, 28 tokens/sec with KV cache, and 68 tokens/sec with cache plus compile; on an H100, the compiled uncached model (164 tokens/sec) beats the cached model (141 tokens/sec). Explain why the components combine multiplicatively on CPU but not on GPU, and what measurement you would run next.

> [!success]- Show solution
> **Answer:** CPU decoding is latency- and dispatch-bound, so removing recomputation with the KV cache (5.6×) and fusing kernels with `torch.compile` (another ~2.4×) compound to 13.6×. On GPU at batch size 1, the model is tiny and the book's cache grows through `torch.cat`, which allocates and copies and is slower than recomputing the short sequence within a compiled graph; the uncompiled cached path is memory-bound on cache reads. Next measurement: benchmark long outputs and larger batches, preallocate the cache to fixed size, and time steady-state after warm-up on the target hardware [1].
>
> **Why:** Asymptotic complexity dominates only after constant factors and hardware utilization are accounted for; the measurement regime decides which constant dominates.

### Question 7

A colleague converts the book's `Qwen3Model` to run Qwen3 4B and 8B checkpoints. List the exact configuration, checkpoint, and tokenizer changes required, and state why the model code does not need editing.

> [!success]- Show solution
> **Answer:** (1) select the matching configuration dictionary (`QWEN3_CONFIG_4B` or `QWEN3_CONFIG_8B`) for dimensions; (2) download the official Hugging Face snapshot (safetensors, possibly sharded) and load weights with `load_hf_weights_into_qwen` mapping names; (3) copy `tokenizer.json` to a base or reasoning tokenizer filename and instantiate `Qwen3Tokenizer` with the matching flags — base tokenizer for base checkpoints, `apply_chat_template=True`, `add_generation_prompt=True`, `add_thinking=True` for reasoning. The architecture class is parameterized by the config dictionary, so RMSNorm, RoPE, GQA, SwiGLU, and cache code are identical across dense sizes.
>
> **Why:** Qwen3 dense variants differ only in dimensions and weights; code reuse is possible because every size follows the same block design and tensor layout [1].

### Question 8

You must serve Qwen3 32B at 32,768-token context with bfloat16 weights. Give the weight and KV-cache memory per sequence, and design a deployment plan that fits a single 80 GB GPU without violating output quality.

> [!success]- Show solution
> **Answer:** Weights are about 64 GB. KV cache per sequence: per token per layer $2 \times 8 \times 128 \times 2 = 4096$ bytes; times 64 layers $= 262{,}144$ bytes ($256$ KiB) per token; times 32,768 tokens $= 8$ GiB per sequence. Weights plus one full-context cache already total roughly 72 GiB, leaving little room for activations and framework buffers. Plan: use the 14B or 8B model with the same tokenizer, or quantize weights and KV cache, limit maximum context to a budget that fits, serve with paged or quantized KV cache and prefix sharing, and keep a batch size of one for full-length traces; validate accuracy after every compression step [1][2][9].
>
> **Why:** At long context, KV cache scales linearly with length and can rival weight memory; the 8 KV-head design already provides an 8× saving over 64-head MHA, and further savings must come from model size, precision, or context policy.

## References

[1] **Sebastian Raschka (2026).** *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. Primary textbook: Chapter 2 (sequential decoding, KV cache, `torch.compile`), Appendix C (Qwen3 source listings, 0.6B configuration, tokenizer), Appendix D (larger dense Qwen3 checkpoints and memory table).

[2] **An Yang, Anfeng Li, Baosong Yang et al. (2025).** *Qwen3 Technical Report.* arXiv:2505.09388. https://arxiv.org/abs/2505.09388 — Documents the Qwen3 dense and MoE families, GQA configuration, hybrid thinking modes, context handling, and pretraining details.

[3] **Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017).** *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Introduces the transformer decoder stack with self-attention, residuals, and normalization layers.

[4] **Biao Zhang, Rico Sennrich (2019).** *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — Defines RMSNorm, removing mean-centering and bias while retaining normalization benefits.

[5] **Jianlin Su, Yu Lu, Shengfeng Pan et al. (2021).** *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — Introduces rotary position embeddings whose query-key products encode relative positions.

[6] **Joshua Ainslie, James Lee-Thorp, Michiel de Jong et al. (2023).** *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — Defines grouped-query attention and shows it matches MHA quality with fewer key/value heads.

[7] **Noam Shazeer (2020).** *GLU Variants Improve Transformer.* arXiv:2002.05202. https://arxiv.org/abs/2002.05202 — Introduces gated linear unit variants such as SwiGLU for transformer feed-forward blocks.

[8] **Bowen Peng, Jeffrey Quesnelle, Honglu Fan et al. (2023).** *YaRN: Efficient Context Window Extension of Large Language Models.* arXiv:2309.00071. https://arxiv.org/abs/2309.00071 — Proposes rotary frequency scaling for extending context windows.

[9] **Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023).** *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — Introduces paged KV-cache management for high-throughput serving.

[10] **Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch et al. (2022).** *Training Compute-Optimal Large Language Models.* arXiv:2203.15556. https://arxiv.org/abs/2203.15556 — Establishes compute-optimal scaling laws balancing model size and training tokens.

[11] **William Fedus, Barret Zoph, Noam Shazeer (2021).** *Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity.* arXiv:2101.03961. https://arxiv.org/abs/2101.03961 — Introduces top-1 routed sparse mixture-of-experts transformer blocks.

**Next chapter:** With the Qwen3 execution substrate understood down to the KV-cache byte, continue to inference-time scaling in [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|01 — CoT, sampling, and self-consistency]].
