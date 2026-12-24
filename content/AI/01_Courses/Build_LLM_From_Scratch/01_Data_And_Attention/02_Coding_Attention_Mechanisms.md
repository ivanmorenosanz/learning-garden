---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6 — Chapter 3"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Ainslie et al. (2023), GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints, arXiv:2305.13245"
  - "Dao, Fu, Ermon et al. (2022), FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness, arXiv:2205.14135"
  - "Dao (2023), FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning, arXiv:2307.08691"
related:
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
tags:
  - ai
  - llm
  - attention
  - transformers
  - causal-mask
  - multi-head
  - pytorch
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Coding attention mechanisms

> Up: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] · Theme: Data and Attention · Prev: [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE|01 — Understanding LLMs and text data with BPE]] · Next: [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch|01 — Implementing a GPT model from scratch]]

> [!abstract] Abstract
> Recurrent encoder-decoder models compress an entire input sentence into a single hidden state, losing long-range dependencies before decoding begins. Self-attention replaces that bottleneck by computing each token's context vector as a weighted sum over all sequence positions, first as a weightless dot-product toy and then as trainable scaled dot-product attention with query, key, and value projections [1][2]. This chapter derives the attention equations, implements scaled dot-product attention with the $\sqrt{d_k}$ factor, introduces a causal upper-triangular $-\infty$ mask plus attention dropout to prevent future-token leakage during autoregressive training, and packages the result in a batched `CausalAttention` class. It then generalizes to multi-head attention through a single fused projection reshaped to `(b, num_heads, num_tokens, head_dim)`, and situates the design within modern grouped-query attention [3] and IO-aware exact attention [4][5].

**In one sentence:** Attention lets every token build its representation by weighting the value vectors of other tokens according to query-key similarity, scaled by $\sqrt{d_k}$ and masked to respect left-to-right causality.

**If you remember only one thing:** Attention is $\operatorname{softmax}(QK^\top/\sqrt{d_k})V$ with a causal mask; multi-head attention is the same equation run on reshaped parallel projections of $Q$, $K$, and $V$, and masking before softmax is numerically equivalent to removing future positions.

> [!info] New to attention?
> Think of a crowded meeting where each person asks a question (their *query*) and everyone wears a name tag describing what they know (their *key*). Each person scans the name tags, decides how relevant each colleague is (attention scores), turns those scores into percentages (softmax), and then writes down a weighted blend of what those colleagues actually said (their *value*). In *causal* attention, nobody is allowed to hear people who have not spoken yet, so the blend only includes earlier turns; and in *multi-head* attention, several listeners independently do this at once, each focusing on a different kind of relevance.

```mermaid
flowchart LR
    X["Input embeddings X: (T, d_in)"] --> Q["Queries Q = X W_q^T"]
    X --> K["Keys K = X W_k^T"]
    X --> V["Values V = X W_v^T"]
    Q --> S["Scaled scores: Q K^T / sqrt(d_k)"]
    K --> S
    S --> M["Causal mask: future scores -> -inf"]
    M --> A["Row softmax + dropout: attention weights A"]
    A --> C["Context vectors Z = A V"]
    V --> C
```

*Figure 1: Scaled dot-product self-attention dataflow. Input embeddings are linearly projected into queries, keys, and values; scaled query-key scores are causally masked, normalized by row softmax, regularized by dropout, and used to weight the value vectors [1][2].*

## 1. Why recurrence loses long-range dependencies

Before transformers, encoder-decoder recurrent neural networks (RNNs) were the standard architecture for sequence-to-sequence tasks such as translation. The encoder reads the source sentence token by token, updating a hidden state at each step so that the final hidden state supposedly summarizes the entire input; the decoder initializes from that state and generates target tokens one at a time [1]. The structural flaw is that the decoder has no direct access to earlier encoder hidden states—everything must pass through the single final state. Information from tokens far from the end of the source sentence is compressed repeatedly and degrades, which is especially damaging when a target word depends on a distant source word.

Bahdanau-style attention, developed for RNNs in 2014, let the decoder selectively look back at every encoder hidden state at each decoding step rather than relying on one summary vector [1]. Vaswani et al. then removed recurrence altogether: the transformer's self-attention lets every position in a sequence attend directly to every other position in the same sequence, regardless of distance, in a single layer [2]. The cost shifts from path length $O(T)$ between distant tokens to $O(1)$ in graph distance, at the price of $O(T^2)$ pairwise score computation.

> [!note] Formal definition
> **Self-attention.** Given an input matrix $X \in \mathbb{R}^{T \times d_{\text{in}}}$ of $T$ token embeddings, self-attention computes a context matrix $Z \in \mathbb{R}^{T \times d_{\text{out}}}$ in which each row $z^{(i)}$ is a weighted combination of representations from all positions $j \in \{1,\dots,T\}$, with weights derived from pairwise similarity between position $i$ and every position $j$ within the same sequence.

## 2. Simplified self-attention without trainable weights

The simplest teaching version uses the input embeddings themselves as queries, keys, and values. Start with $T=6$ embedded tokens, each a 3-dimensional vector—for example the sentence `"Your journey starts with one step"` mapped to the six rows `[[0.43, 0.15, 0.89], [0.55, 0.87, 0.66], [0.57, 0.85, 0.64], [0.22, 0.58, 0.33], [0.77, 0.25, 0.10], [0.05, 0.80, 0.55]]` [1]. Focus on the second token $x^{(2)}$ as the query and compute its attention score against every token $x^{(j)}$ by dot product:

$$\omega_{2j} = x^{(2)} \cdot x^{(j)}.$$

Dot product measures alignment: larger positive values mean the two vectors point in a similar direction. On the example, scores for query $x^{(2)}$ are $[0.9544, 1.4950, 1.4754, 0.8434, 0.7070, 1.0865]$. Normalize the scores into weights that sum to one using the softmax function:

$$\alpha_{2j} = \frac{\exp(\omega_{2j})}{\sum_{k=1}^{T} \exp(\omega_{2k})}, \qquad z^{(2)} = \sum_{j=1}^{T} \alpha_{2j}\, x^{(j)}.$$

Here $\omega_{2j}$ is the raw attention score, $\alpha_{2j}$ is the normalized attention weight, and $z^{(2)} \in \mathbb{R}^{d}$ is the enriched context vector. Softmax is preferred over simple division by the sum because it handles extreme scores better and keeps weights positive with well-behaved gradients. On the example, softmax scores give $\alpha \approx [0.1385, 0.2379, 0.2333, 0.1240, 0.1082, 0.1577]$ and $z^{(2)} \approx [0.4419, 0.6515, 0.5683]$.

All positions can be computed at once with matrix multiplication. Stack row embeddings into $X \in \mathbb{R}^{T \times d}$ and compute

$$\Omega = X X^\top, \qquad A = \operatorname{softmax}_{\text{row}}(\Omega), \qquad Z = A X.$$

The naive softmax `exp(x) / exp(x).sum()` can overflow for large inputs; PyTorch's `torch.softmax` subtracts the row maximum internally for numerical stability. This simplified mechanism has no trainable parameters, so it can only weight tokens by their raw embedding similarity—it cannot learn *what kind* of relationship matters.

> [!question]- Think first: In the tiny self-attention example, which token gets the highest weight when `"journey"` is the query, and why does softmax still leave nonzero weight on every token?
> **Solution:** `x^{(2)}` itself has the largest dot product (1.4950), giving the largest softmax weight (0.2379). Softmax assigns positive probability mass to every finite score, so all tokens contribute with at least a small weight; the weights differ only in magnitude.

## 3. Trainable scaled dot-product attention

Real attention introduces three learned linear projections that map each input token into a query, key, and value role:

$$q^{(i)} = W_q x^{(i)}, \qquad k^{(i)} = W_k x^{(i)}, \qquad v^{(i)} = W_v x^{(i)},$$

with $W_q, W_k, W_v \in \mathbb{R}^{d_{\text{out}} \times d_{\text{in}}}$ (or stored transposed by `nn.Linear`). In matrix form for all tokens,

$$Q = X W_q^\top, \qquad K = X W_k^\top, \qquad V = X W_v^\top \in \mathbb{R}^{T \times d_{\text{out}}}.$$

The vocabulary of *query*, *key*, and *value* comes from information retrieval: the query describes what the current token is looking for, each key advertises what another token offers, and the value carries the content to retrieve once a key matches [1]. Attention weights are dynamic and input-specific, unlike the learned weight matrices $W_q, W_k, W_v$.

Scaled dot-product attention computes

$$\Omega = \frac{Q K^\top}{\sqrt{d_k}}, \qquad A = \operatorname{softmax}_{\text{row}}(\Omega), \qquad Z = A V,$$

where $d_k = d_{\text{out}}$ is the key dimension, $\Omega_{ij} = q^{(i)} \cdot k^{(j)} / \sqrt{d_k}$, and $A_{ij}$ is the attention weight from query position $i$ to key position $j$ [2]. Dividing by $\sqrt{d_k}$ matters when $d_k$ is large: dot products of random vectors have variance proportional to $d_k$, and large logits push softmax into saturation where its Jacobian is nearly zero, slowing or stalling gradients. Scaling keeps the logits at unit order so gradients stay informative.

```python
import torch
import torch.nn as nn

inputs = torch.tensor(
    [[0.43, 0.15, 0.89], [0.55, 0.87, 0.66], [0.57, 0.85, 0.64],
     [0.22, 0.58, 0.33], [0.77, 0.25, 0.10], [0.05, 0.80, 0.55]]
)
d_in, d_out = 3, 2

class SelfAttentionV2(nn.Module):
    def __init__(self, d_in, d_out, qkv_bias=False):
        super().__init__()
        self.W_query = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_key = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_value = nn.Linear(d_in, d_out, bias=qkv_bias)

    def forward(self, x):
        keys = self.W_key(x)
        queries = self.W_query(x)
        values = self.W_value(x)
        attn_scores = queries @ keys.T
        attn_weights = torch.softmax(attn_scores / keys.shape[-1]**0.5, dim=-1)
        return attn_weights @ values

torch.manual_seed(789)
sa = SelfAttentionV2(d_in, d_out)
context_vecs = sa(inputs)
print(context_vecs.shape)  # torch.Size([6, 2])
print(context_vecs[1])     # context vector for token 2
```

The `nn.Linear` projection is preferred over raw `nn.Parameter(torch.rand(...))` because it provides optimized initialization (Kaiming-style bounds), which keeps activations at a stable scale early in training.

| Variant | Query / key / value | Score | Output per token | Trainable |
| --- | --- | --- | --- | --- |
| Simplified self-attention | Unprojected $X$ | $x^{(i)}\cdot x^{(j)}$ | $\sum_j \operatorname{softmax}(\omega_{ij}) x^{(j)}$ | None |
| Scaled dot-product | $XW_q^\top, XW_k^\top, XW_v^\top$ | $q^{(i)}\cdot k^{(j)}/\sqrt{d_k}$ | $\sum_j A_{ij} v^{(j)}$ | $W_q, W_k, W_v$ |
| Causal single-head | Same as scaled dot-product | Masked before softmax | Left-to-right weighted $V$ | Same plus mask buffer |
| Multi-head | Fused $Q,K,V$ split per head | Per-head scaled dot-product | Concat heads, then output projection | $W_q,W_k,W_v,W_o$ |

*Table 1: The four attention variants built in Chapter 3. Each row adds one requirement: learned projections, causality, then parallel heads [1][2].*

> [!question]- Think first: Why divide attention scores by $\sqrt{d_k}$ rather than by $d_k$ or not at all?
> **Solution:** The variance of a dot product of two zero-mean random vectors of dimension $d_k$ is proportional to $d_k$, so its standard deviation scales as $\sqrt{d_k}$. Dividing by $\sqrt{d_k}$ restores unit variance and prevents softmax saturation and vanishing gradients; dividing by $d_k$ would shrink logits too much for large $d_k$.

## 4. Causal masking and attention dropout

A decoder-only language model may not look at future tokens when predicting the next token. Without a mask, the attention matrix $A$ gives position $i$ nonzero weight on positions $j > i$, which leaks the answer during training and breaks autoregressive generation.

The causal mask is an upper-triangular boolean matrix $M_{ij} = \mathbb{1}[j > i]$ applied to attention scores before softmax:

$$\tilde{\Omega}_{ij} = \begin{cases} \Omega_{ij} & j \le i \\ -\infty & j > i \end{cases}, \qquad A = \operatorname{softmax}_{\text{row}}(\tilde{\Omega}).$$

Because $e^{-\infty} = 0$, masked positions receive exactly zero weight and each row still sums to one without a second renormalization pass [1]. The book first shows a naive variant—softmax over all scores, multiply by a lower-triangular mask, then divide each row by its sum—and then notes that the $-\infty$ masking is mathematically identical to that renormalization but faster and fewer operations. Importantly, masked positions do not influence surviving weights: renormalizing after masking equals computing softmax over only the allowed prefix.

**Dropout** is applied to the post-softmax attention weights during training only, zeroing a fraction $p$ of weights and rescaling survivors by $1/(1-p)$ so the expected weight mass stays unchanged. The book uses $p=0.1$ or $0.2$ for GPT training; the 50% rate in the chapter is for illustration. Dropout is disabled at inference time.

```python
import torch
import torch.nn as nn

class CausalAttention(nn.Module):
    def __init__(self, d_in, d_out, context_length, dropout, qkv_bias=False):
        super().__init__()
        self.d_out = d_out
        self.W_query = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_key = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_value = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.dropout = nn.Dropout(dropout)
        self.register_buffer(
            "mask",
            torch.triu(torch.ones(context_length, context_length), diagonal=1),
        )

    def forward(self, x):
        b, num_tokens, d_in = x.shape
        keys = self.W_key(x)
        queries = self.W_query(x)
        values = self.W_value(x)

        attn_scores = queries @ keys.transpose(1, 2)          # (b, T, T)
        attn_scores.masked_fill_(
            self.mask.bool()[:num_tokens, :num_tokens], -torch.inf
        )
        attn_weights = torch.softmax(attn_scores / keys.shape[-1]**0.5, dim=-1)
        attn_weights = self.dropout(attn_weights)
        return attn_weights @ values                           # (b, T, d_out)

torch.manual_seed(123)
batch = torch.stack((inputs, inputs), dim=0)                   # (2, 6, 3)
ca = CausalAttention(3, 2, context_length=6, dropout=0.0)
context_vecs = ca(batch)
print(context_vecs.shape)  # torch.Size([2, 6, 2])
# Row i of attention can only depend on positions <= i
```

Using `register_buffer` for the mask is not strictly required but ensures PyTorch moves the mask to the same device as model parameters when the model is transferred to a GPU, avoiding device-mismatch errors during training [1].

> [!warning] Production / technical rigor note
> Two implementation pitfalls are common. First, causal mask buffers sized to the maximum `context_length` must be sliced to `[:num_tokens, :num_tokens]` for shorter inputs, otherwise shape mismatches occur during variable-length inference. Second, in-place `masked_fill_` on a tensor that requires grad can occasionally interfere with autograd; if you encounter an in-place version error, use the out-of-place `attn_scores.masked_fill(...)` form. Finally, dropout must be in `.train()` mode during training and `.eval()` mode during generation—forgetting `.eval()` makes decoding nondeterministic and degrades quality.

These details matter because an incorrectly normalized causal mask can silently distort training.

> [!question]- Think first: A student masks attention weights after softmax by multiplying with a lower-triangular matrix but forgets to renormalize rows. What goes wrong in the forward pass and in the loss?
> **Solution:** Rows no longer sum to one, so early tokens (which have few allowed positions) produce context vectors scaled down relative to late tokens, distorting representations and gradients. The fix is either row renormalization or, better, masking logits with $-\infty$ before softmax so rows automatically sum to one.

```mermaid
flowchart LR
    X["Input x: (b, T, d_in)"] --> P["Fused linear projection: (b, T, d_out)"]
    P --> R["view to (b, T, num_heads, head_dim)"]
    R --> T["transpose to (b, num_heads, T, head_dim)"]
    T --> H["Per-head causal attention"]
    H --> B["transpose back and contiguous view: (b, T, d_out)"]
    B --> O["Output projection: (b, T, d_out)"]
```

*Figure 2: Efficient multi-head attention with weight splits. One fused projection per role produces all heads at once; reshape and transpose expose the head and token axes for batched matrix multiplication, and the concatenated result passes through the output projection [1][2].*

## 5. Multi-head attention with weight splits

A single attention head can only form one set of weighted relationships per layer. Multi-head attention runs $h$ heads in parallel with separate projections, lets each head specialize in different relation types (syntactic, positional, semantic), and concatenates their outputs [2]. The naive implementation stacks $h$ independent `CausalAttention` modules and concatenates along the feature axis, giving output width $h \cdot d_{\text{out}}$ per head. This works but repeats the expensive input projection $h$ times sequentially.

The efficient implementation fuses the projections into one linear layer per role producing $d_{\text{out}}$ total channels, then reshapes the projected tensor into heads:

$$(b, T, d_{\text{out}}) \xrightarrow{\text{.view}} (b, T, h, d_h) \xrightarrow{\text{.transpose}(1,2)} (b, h, T, d_h),$$

where $h$ is `num_heads`, $d_h = d_{\text{out}} / h$ is `head_dim`, and $b$ is batch size. The same reshape-and-transpose applies to queries, keys, and values, enabling batched matrix multiplication `queries @ keys.transpose(2, 3)` producing scores of shape $(b, h, T, T)$. After softmax, masking, dropout, and multiplication by values, the head outputs are transposed back to $(b, T, h, d_h)$, flattened with `.contiguous().view(b, T, d_out)` to $(b, T, d_{\text{out}})$, and passed through a learned output projection `nn.Linear(d_out, d_out)`.

```python
import torch
import torch.nn as nn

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
        )

    def forward(self, x):
        b, num_tokens, d_in = x.shape
        keys = self.W_key(x).view(b, num_tokens, self.num_heads, self.head_dim).transpose(1, 2)
        queries = self.W_query(x).view(b, num_tokens, self.num_heads, self.head_dim).transpose(1, 2)
        values = self.W_value(x).view(b, num_tokens, self.num_heads, self.head_dim).transpose(1, 2)

        attn_scores = queries @ keys.transpose(2, 3)             # (b, h, T, T)
        mask_bool = self.mask.bool()[:num_tokens, :num_tokens]
        attn_scores.masked_fill_(mask_bool, -torch.inf)
        attn_weights = torch.softmax(attn_scores / keys.shape[-1]**0.5, dim=-1)
        attn_weights = self.dropout(attn_weights)

        context_vec = (attn_weights @ values).transpose(1, 2)    # (b, T, h, d_h)
        context_vec = context_vec.contiguous().view(b, num_tokens, self.d_out)
        return self.out_proj(context_vec)

torch.manual_seed(123)
batch = torch.stack((inputs, inputs), dim=0)                     # (2, 6, 3)
mha = MultiHeadAttention(3, 2, context_length=6, dropout=0.0, num_heads=2)
print(mha(batch).shape)  # torch.Size([2, 6, 2])
```

The fused approach performs one matrix multiplication per role instead of $h$, which matters because projections are among the most expensive operations in a transformer [1]. The output projection `out_proj` is not strictly required mathematically but is standard in GPT-style architectures, mixing information across heads after concatenation.

| Design | Head projections | Output width | Parallelism | Notes |
| --- | --- | --- | --- | --- |
| Stacked wrapper | $h$ separate `CausalAttention` modules | $h \times d_{\text{out,head}}$ | Sequential list comprehension | Clear but repeats projections |
| Fused `MultiHeadAttention` | One $W_q, W_k, W_v$ split by `.view` | $d_{\text{out}}$ fixed by argument | Batched matmul over $h$ | Standard in GPT; adds `out_proj` |
| Grouped-query attention (GQA) [3] | Fewer $K/V$ heads shared across query groups | $d_{\text{model}}$ | Batched, reduced KV memory | Modern inference optimization |
| FlashAttention [4][5] | Same math, tiled IO-aware kernel | Same | GPU kernel fusion | Avoids materializing $T \times T$ matrix |

*Table 2: From the book's two multi-head implementations to modern attention variants. GQA reduces key/value head count, while FlashAttention keeps exact attention math but changes memory access patterns [1][3][4].*

GPT-2 scale illustrates the dimensions: the smallest 117M model uses 12 attention heads and an embedding dimension of 768, so $d_h = 768/12 = 64$; the largest 1.5B model uses 25 heads and 1600 dimensions, so $d_h = 64$ as well [1]. Keeping `head_dim` fixed while growing the model is a recurring design pattern.

> [!question]- Think first: In `MultiHeadAttention`, what breaks if `d_out` is not divisible by `num_heads`, and why must you call `.contiguous()` before `.view` after `.transpose`?
> **Solution:** If `d_out % num_heads != 0`, `head_dim` is fractional and `.view(b, T, num_heads, head_dim)` cannot partition the feature dimension consistently, hence the assertion. `.transpose` returns a non-contiguous view with permuted strides, and `.view` requires compatible contiguous memory layout; `.contiguous()` copies into a standard layout first.

## 6. Modern evolution: GQA and FlashAttention

Two limitations of the book's teaching attention dominate large-scale practice: inference memory for cached keys and values, and the quadratic memory and bandwidth cost of the $T \times T$ attention matrix.

**Grouped-query attention (GQA)** [3] sits between multi-head attention (one key/value head per query head) and multi-query attention (a single shared key/value head). GQA partitions $h_q$ query heads into $g$ groups, each sharing one key head and one value head, so the KV cache shrinks by a factor $h_q/g$ during autoregressive decoding with minimal quality loss. Models such as LLaMA-family variants use GQA to serve long contexts efficiently. In the book's notation this corresponds to `num_kv_heads < num_heads` and replicating or indexing $K$ and $V$ across query groups before the batched matmul.

**FlashAttention** [4] (and FlashAttention-2 [5]) keeps the exact same attention equation but never materializes the full $T \times T$ matrix in slow GPU high-bandwidth memory. Instead it tiles $Q$, $K$, and $V$ into blocks, computes softmax online with running maxima and normalizers (the same numerically stable trick as safe softmax), and fuses operations in on-chip SRAM. The result is exact attention—not an approximation—with substantially lower memory traffic and linear rather than quadratic memory in sequence length, enabling much longer contexts and faster training [4][5].

> [!warning] Production / technical rigor note
> FlashAttention changes numerics only at the level of floating-point rounding and accumulation order; it is mathematically exact. However, custom kernels require compatible GPU hardware and dtypes, and attention dropout or arbitrary attention masks may need backend-specific support. For CPU teaching code, the book's explicit `MultiHeadAttention` remains the reference implementation to verify shapes, masks, and gradients against.

## Key takeaways

- Encoder-decoder RNNs compress the input into one hidden state, losing long-range dependencies; attention lets every decoder or sequence position access all relevant positions directly [1][2].
- Simplified self-attention computes attention scores as dot products $x^{(i)}\cdot x^{(j)}$, normalizes with softmax, and forms context vectors as weighted sums of inputs.
- Trainable scaled dot-product attention projects inputs with $W_q, W_k, W_v$ and divides scores by $\sqrt{d_k}$ to keep softmax out of saturation [2].
- Causal masking replaces future attention scores with $-\infty$ before softmax so that position $i$ attends only to positions $j \le i$ with no information leakage.
- Attention dropout zeroes and rescales post-softmax weights during training to reduce overfitting; it is disabled at inference.
- Multi-head attention fuses projections and reshapes to `(b, num_heads, num_tokens, head_dim)` so all heads compute in parallel, then concatenates and applies `out_proj`.
- Grouped-query attention reduces KV-cache size by sharing key/value heads across query groups [3]; FlashAttention accelerates exact attention by tiling and IO-aware kernels [4][5].

## Chapter exam

Pass bar: answer at least 6 of 7 correctly with notes and AI closed, including exact tensor shapes and the masking equivalence. Track your attempt in [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00 — Study Plan]].

### Question 1

For a batch of shape `(4, 10, 64)` passed to `MultiHeadAttention` with `d_out=64` and `num_heads=8`, give the shape of `queries` immediately after `W_query`, after `.view(...)`, and after `.transpose(1, 2)`. What is `head_dim`?

> [!success]- Show solution
> **Answer:** After `W_query`: `(4, 10, 64)`. After `.view(b, T, h, d_h)`: `(4, 10, 8, 8)`. After `.transpose(1, 2)`: `(4, 8, 10, 8)`. `head_dim = 64 / 8 = 8`.
>
> **Why:** The feature dimension is split into 8 heads of 8 features each, then the head axis is moved before the token axis so the last two axes are `(T, d_h)` for batched matrix multiplication.

### Question 2

Derive the attention weight matrix for two tokens with $d_k = 4$ where $q^{(1)}\cdot k^{(1)} = 8$, $q^{(1)}\cdot k^{(2)} = 4$, $q^{(2)}\cdot k^{(1)} = 0$, $q^{(2)}\cdot k^{(2)} = 12$, under causal masking.

> [!success]- Show solution
> **Answer:** Scale by $\sqrt{4}=2$: raw scores `[[4, 2], [0, 6]]`. Causal mask sets $(1,2)$ to $-\infty$: `[[4, -inf], [0, 6]]`. Softmax rows: row 1 = `[1, 0]`; row 2 = `[1/(1+e^6), e^6/(1+e^6)] ≈ [0.0025, 0.9975]`.
>
> **Why:** Position 1 may attend only to itself; position 2 sees both keys, and the large self-score 6 dominates its softmax distribution.

### Question 3

Explain why masking attention scores with $-\infty$ before softmax is mathematically equivalent to softmax followed by multiplying with a lower-triangular mask and row-renormalizing.

> [!success]- Show solution
> **Answer:** Setting masked logits to $-\infty$ makes their exponentials zero, so softmax becomes $\exp(\Omega_{ij})/\sum_{k \le i}\exp(\Omega_{ik})$. In the naive path, masked weights are zeroed leaving $\exp(\Omega_{ij})/\sum_{k=1}^{T}\exp(\Omega_{ik})$ for $j\le i$; dividing by the row sum removes the future terms in the denominator, yielding the identical expression.
>
> **Why:** Renormalization after zeroing numerator terms is exactly re-evaluating softmax over only the allowed subset, so no future information leaks and rows sum to one.

### Question 4

Why is the $\sqrt{d_k}$ scaling necessary, and what visible symptom would you see in training if it were removed for a model with $d_k = 768$?

> [!success]- Show solution
> **Answer:** Dot-product variance grows with $d_k$, so at $d_k=768$ unscaled logits have ~27× larger standard deviation than at $d=1$. Softmax saturates into near-one-hot rows, its gradients approach zero, and training loss stalls or converges very slowly.
>
> **Why:** Scaling restores logit variance to order one, keeping the softmax in a region with informative gradients.

### Question 5

A colleague stacks 4 `CausalAttention(d_in=64, d_out=16, ...)` heads in a wrapper and passes a `(2, 8, 64)` batch. What is the output shape? Explain one computational disadvantage versus fused `MultiHeadAttention(d_in=64, d_out=64, num_heads=4)`.

> [!success]- Show solution
> **Answer:** Output shape `(2, 8, 64)` because 4 heads × 16 output features concatenate along the last axis. The wrapper performs 4 separate input-projection matrix multiplications per role instead of one fused projection followed by reshape, so it repeats one of the costliest operations.
>
> **Why:** Mathematically both produce multi-head context vectors, but the fused class achieves the same result with one wide projection per role and batched head matmuls.

### Question 6

Describe in two sentences how grouped-query attention (GQA) changes `MultiHeadAttention` to reduce inference memory, and why FlashAttention does not change the model's mathematical output.

> [!success]- Show solution
> **Answer:** GQA keeps $h$ query heads but uses only $g < h$ key/value heads shared by groups of queries, shrinking the KV cache stored during autoregressive decoding by $h/g$. FlashAttention reorganizes the exact same softmax-of-scaled-dot-products computation into tiled blocks with online softmax, avoiding materializing the full matrix while producing the same result up to floating-point rounding.
>
> **Why:** GQA trades a small number of key/value parameters for large memory savings at inference [3]; FlashAttention is an IO-aware exact kernel, not an approximation [4][5].

### Question 7

A student forgets to call `model.eval()` before text generation and observes incoherent, nondeterministic outputs. Connect this symptom to dropout in `MultiHeadAttention` and propose the exact fix.

> [!success]- Show solution
> **Answer:** In training mode `nn.Dropout` randomly zeroes attention weights and scales survivors, so randomness is injected into every forward pass and context vectors are perturbed. Calling `model.eval()` disables dropout (and puts other layers in inference mode), restoring deterministic attention; wrap generation in `with torch.no_grad():` for efficiency.
>
> **Why:** Dropout is a training-only regularizer; leaving it active at inference corrupts the attention distribution and makes outputs depend on random draws.

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch)*. Manning Publications. ISBN 978-1-63343-716-6. https://www.manning.com/books/build-a-large-language-model-from-scratch — primary textbook; Chapter 3 derives self-attention, trainable attention, causal masking, dropout, and the `CausalAttention` and `MultiHeadAttention` listings.

[2] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need*. arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — introduces scaled dot-product attention, multi-head attention, and the transformer architecture.

[3] Joshua Ainslie, James Lee-Thorp, Michiel de Jong et al. (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — proposes grouped-query attention to reduce key/value cache cost while preserving quality.

[4] Tri Dao, Daniel Y. Fu, Stefano Ermon et al. (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — computes exact attention with tiled, IO-aware GPU kernels.

[5] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — improves FlashAttention parallelism and work partitioning for faster exact attention.

**Next chapter:** [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch|01 — Implementing a GPT model from scratch]] wraps this attention module inside a full GPT transformer block and model.
