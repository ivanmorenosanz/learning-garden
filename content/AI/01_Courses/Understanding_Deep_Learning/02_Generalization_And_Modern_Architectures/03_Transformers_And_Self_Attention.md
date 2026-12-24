---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapter 12"
  - "Vaswani et al. (2017) — Attention Is All You Need"
  - "Su et al. (2021) — RoFormer: Enhanced Transformer with Rotary Position Embedding"
  - "Devlin et al. (2018) — BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding"
  - "Brown et al. (2020) — Language Models are Few-Shot Learners"
  - "Dao et al. (2022) — FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness"
  - "Dosovitskiy et al. (2020) — An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale"
  - "Sennrich et al. (2015) — Neural Machine Translation of Rare Words with Subword Units"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks|02 — Convolutional and residual networks]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - transformers
  - attention
  - vit
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Transformers and self-attention

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 2 — Generalization and modern architectures|02 — Generalization and modern architectures]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks|02 — Convolutional and residual networks]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/04_Graph_Neural_Networks|04 — Graph neural networks]]

> [!abstract] Abstract
> Sequence data require parameter sharing across variable-length positions and content-dependent connections between distant tokens; dot-product self-attention satisfies both by projecting tokens into queries, keys, and values and routing values with a softmax-normalized similarity matrix [1][2]. Scaled dot-product attention with $\sqrt{D_q}$ scaling, multiple heads, positional encodings, and residual-plus-normalization blocks forms the transformer, which appears as encoder-only (BERT), decoder-only (GPT-3), and encoder–decoder (translation) models [1][3][4][5]. Because full attention costs quadratic time and memory in sequence length, sparse interaction patterns and IO-aware exact kernels such as FlashAttention extend practical context length [1][6]. The same architecture applied to image patches gives Vision Transformers and multi-scale variants, trading convolutional inductive bias for data scale [1][7].

**In one sentence:** A transformer is a stack of multi-head self-attention and per-token MLP residual blocks that computes content-addressed weighted sums over all tokens, with position injected explicitly, enabling parallel computation over variable-length sequences.

**If you remember only one thing:** Self-attention is $\mathrm{softmax}(QK^\top/\sqrt{D_q})V$: it is permutation-equivariant in the token order, nonlinear through the dot product and softmax, quadratic in sequence length, and fundamentally a routing operation over learned value vectors.

> [!info] New to attention and transformers?
> Imagine reading a sentence with a highlighter: for every word you read, you scan the other words and decide how much each one matters for interpreting the current word. In "The restaurant refused to serve me a ham sandwich because it only cooks vegetarian food," the word "it" should put most of its highlight on "restaurant." Self-attention does this automatically: each token asks a question (its query), compares it with a topic label on every token (its key), turns the match scores into percentages with softmax, and blends each token's content (its value) in those proportions. Unlike a recurrent network, all words do this at once, which makes transformers fast on parallel hardware, but the cost is that every pair of words must be compared, so a very long document needs tricks to avoid a quadratic explosion.

```mermaid
flowchart TD
    Tok["Tokens"] --> Emb["Token embeddings + positional encoding"]
    Emb --> X["X: D x N input matrix"]
    X --> QKV["Linear projections: Q, K, V"]
    QKV --> Heads["H parallel heads: softmax(K^T Q / sqrt(Dq)) V"]
    Heads --> Concat["Concatenate + output projection"]
    Concat --> Res1["Residual add + LayerNorm (post-norm shown)"]
    Res1 --> MLP["Per-token MLP + residual add + LayerNorm"]
    MLP --> Out["Contextual token embeddings"]
    Out --> Head["Task head: cls token, next-token softmax, or cross-attention"]
```

*Figure 1: The transformer block and its downstream heads. Multi-head self-attention lets tokens exchange information; the per-token MLP transforms each representation; residual connections and normalization stabilize depth.*

## 1. Processing text: tokenization and embeddings

Text pipelines first split strings into tokens using a subword tokenizer such as byte-pair encoding, which greedily merges the most frequent adjacent character or token pairs until a target vocabulary size is reached [1][5]. Subword units handle rare words, morphology, punctuation, and unknown names better than whole-word vocabularies, while avoiding the very long sequences of character-level models.

Each token in vocabulary $\mathcal{V}$ is mapped to a learned embedding: if the $n$-th token is a one-hot column $\mathbf{t}_n \in \mathbb{R}^{|\mathcal{V}|}$, then the input matrix is $\mathbf{X} = \boldsymbol{\Omega}_e \mathbf{T} \in \mathbb{R}^{D\times N}$, where $\boldsymbol{\Omega}_e \in \mathbb{R}^{D\times |\mathcal{V}|}$ is learned [1]. Sizes such as $D=1024$ and $|\mathcal{V}|=30{,}000$ are common.

## 2. Dot-product self-attention

A self-attention block takes $N$ inputs $\mathbf{x}_1,\dots,\mathbf{x}_N \in \mathbb{R}^D$ and returns $N$ outputs of the same dimension. Each input derives a value $\mathbf{v}_m = \boldsymbol{\beta}_v + \boldsymbol{\Omega}_v\mathbf{x}_m$, and output $n$ is a convex combination of all values [1]:

$$\mathrm{sa}_n[\mathbf{x}_1,\dots,\mathbf{x}_N] = \sum_{m=1}^{N} a[\mathbf{x}_m,\mathbf{x}_n]\,\mathbf{v}_m, \qquad a[\mathbf{x}_m,\mathbf{x}_n] = \frac{\exp(\mathbf{k}_m^\top \mathbf{q}_n)}{\sum_{m'=1}^{N}\exp(\mathbf{k}_{m'}^\top \mathbf{q}_n)}.$$

- $\mathbf{q}_n = \boldsymbol{\beta}_q + \boldsymbol{\Omega}_q \mathbf{x}_n$: query for output position $n$ (what it is looking for).
- $\mathbf{k}_m = \boldsymbol{\beta}_k + \boldsymbol{\Omega}_k \mathbf{x}_m$: key for source position $m$ (what it advertises).
- $\mathbf{v}_m = \boldsymbol{\beta}_v + \boldsymbol{\Omega}_v \mathbf{x}_m$: value for source position $m$ (what it passes along).
- $a[\mathbf{x}_m,\mathbf{x}_n] \ge 0$ and $\sum_m a[\mathbf{x}_m,\mathbf{x}_n]=1$: attention weights for output $n$.
- Queries and keys must share dimension $D_q$; values can differ in dimension. Parameters are shared across positions and independent of $N$.

In matrix form, stacking inputs as columns of $\mathbf{X}\in\mathbb{R}^{D\times N}$, we form $\mathbf{Q},\mathbf{K},\mathbf{V}\in\mathbb{R}^{D_q\times N}$ and compute $\mathrm{Sa}[\mathbf{X}] = \mathbf{V}\,\mathrm{Softmax}[\mathbf{K}^\top \mathbf{Q}]$, where the softmax normalizes each column [1]. Attention has no explicit activation function, but is nonlinear because of the dot product and softmax. Attention weights scale as $O(N^2)$ and are independent of $D$; the value projection is shared and sparse.

Because softmax is invariant to adding a constant, if dot-product magnitudes grow with $D_q$ then logits enter saturated regions where gradients vanish (one key dominates). **Scaled dot-product attention** divides logits by $\sqrt{D_q}$ [1][2]:

$$\mathrm{Sa}[\mathbf{X}] = \mathbf{V}\,\mathrm{Softmax}\!\left[\frac{\mathbf{K}^\top \mathbf{Q}}{\sqrt{D_q}}\right].$$

> [!question]- Think first: Why does self-attention need positional encodings, and what happens to the outputs if you permute the input tokens?
> **Solution:** Without position information, attention is permutation-equivariant: permuting the input columns permutes the outputs identically, because the attention scores depend only on content and the sum over $m$ is order-independent. Thus "the woman ate the raccoon" and "the raccoon ate the woman" would be indistinguishable apart from token order. Positional encodings add position-dependent vectors (absolute or relative) so the model can break this symmetry.

## 3. Extensions: positions, heads, and the transformer layer

**Absolute positional encodings** add a matrix $\boldsymbol{\Pi}\in\mathbb{R}^{D\times N}$ with a unique column per position to $\mathbf{X}$ (sinusoidal or learned), possibly at every layer or only to queries and keys [1]. **Relative positional encodings** parameterize functions of the offset between query and key positions and modify the attention logits or values accordingly; **rotary position embedding (RoPE)** rotates query and key vectors in 2D subspaces by an angle proportional to position, making attention scores depend on relative offset and extrapolating better to longer contexts [8].

**Multi-head self-attention** runs $H$ attention mechanisms in parallel with separate parameters, each producing a head output of dimension $D/H$, concatenates the outputs vertically, and applies an output projection $\boldsymbol{\Omega}_c$ [1][2]:

$$\mathrm{MhSa}[\mathbf{X}] = \boldsymbol{\Omega}_c\left[\mathrm{Sa}_1[\mathbf{X}]^\top, \dots, \mathrm{Sa}_H[\mathbf{X}]^\top\right]^\top.$$

Multiple heads let different subspaces attend to different relations (for example syntax versus long-range coreference) and empirically make training more robust.

The book describes a transformer layer as a multi-head self-attention block with a residual add, LayerNorm, a per-token MLP with residual add, and a second LayerNorm [1]:

$$\mathbf{X} \leftarrow \mathbf{X} + \mathrm{MhSa}[\mathbf{X}], \quad \mathbf{X} \leftarrow \mathrm{LayerNorm}[\mathbf{X}], \quad \mathbf{x}_n \leftarrow \mathbf{x}_n + \mathrm{mlp}[\mathbf{x}_n], \quad \mathbf{X} \leftarrow \mathrm{LayerNorm}[\mathbf{X}].$$

This is the **post-norm** order (normalization after residual addition). Modern large models typically use **pre-norm** (normalization inside the residual branch before attention/MLP, with a final normalization), which improves gradient flow and training stability at depth; pre-norm and post-norm are not equivalent, and pre-norm is the standard default for deep transformer stacks.

*Table 1: Position and attention variants in transformers [1][2][8].*

| Mechanism | How position/relation enters | Strength | Limitation |
|---|---|---|---|
| Learned absolute encoding | Added to token embeddings | Simple, flexible within training length | Poor extrapolation beyond seen length |
| Sinusoidal absolute encoding | Fixed unique vector per index | No extra parameters | Still absolute; length generalization limited |
| Relative encoding | Function of query–key offset | Generalizes to unseen positions better | Implementation and caching more involved |
| RoPE | Rotates Q and K by position angle | Relative behavior, widely used in LLMs | Needs care with length scaling at extreme context |
| Sliding-window / sparse attention | Restricts interaction pattern | Sub-quadratic cost | Long-range reach requires many layers or global tokens |

> [!question]- Think first: In the matrix form, why does the softmax act independently on each column of $\mathbf{K}^\top\mathbf{Q}$ and not across the whole matrix?
> **Solution:** Each output token $n$ needs its own distribution over source tokens $m$, so the normalization sum must run over $m$ (the rows of $\mathbf{K}^\top\mathbf{Q}$) for each fixed column $n$. Normalizing across the whole matrix would couple different output positions and make each output's weights depend on unrelated queries.

## 4. Encoder, decoder, and encoder–decoder models

**Encoder (BERT).** An encoder maps text embeddings to contextual representations for transfer learning. BERT uses a 30,000-token vocabulary, 1024-dimensional embeddings, 24 transformer layers, 16 heads, head dimension 64, MLP width 4096, and about 340 million parameters [1][3]. Pre-training masks a small fraction of tokens and predicts them from both left and right context (masked language modeling, with an additional next-sentence prediction objective at introduction); because all tokens attend to all tokens, it is bidirectional [1][3]. Fine-tuning appends a task head: the `<cls>` token for classification, per-token heads for named entity recognition, or start/end span predictors for question answering [1].

**Decoder (GPT-3).** A decoder predicts the next token autoregressively, factoring a sequence probability as $\Pr(t_1,\dots,t_N) = \Pr(t_1)\prod_{n=2}^{N}\Pr(t_n \mid t_1,\dots,t_{n-1})$ [1]. To train on a whole token sequence in one pass without cheating, **masked self-attention** sets attention logits from future tokens to $-\infty$ before softmax, so each position attends only to itself and earlier positions [1]. The output at each position is mapped to vocabulary logits and trained with cross-entropy on the next token, making efficient use of every token. GPT-3 scales this to 96 layers, model width 12,288, 96 heads of dimension 128, 2048-token context, 300 billion training tokens, and 175 billion parameters, and exhibits few-shot learning from in-context examples without gradient updates [1][5]. Generation recycles cached key/value tensors for prior tokens; decoding strategies include greedy selection, beam search, top-$k$ sampling, and nucleus sampling [1]. Production KV-cache mechanics are covered in [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]].

**Encoder–decoder (translation).** The encoder processes the source sentence; the decoder uses masked self-attention plus **cross-attention**, where queries come from decoder embeddings and keys and values come from encoder embeddings [1][2]. This conditions each target token on previous target tokens and the entire source sentence.

```mermaid
flowchart LR
    subgraph Enc["Encoder (BERT-style)"]
        ETok["Source/input tokens"] --> EAtt["Bidirectional self-attention: all tokens attend to all"]
    end
    subgraph Dec["Decoder (GPT-style)"]
        DTok["Target/previous tokens"] --> DMask["Masked self-attention: attend to self and earlier only"]
        DMask --> Cross["Cross-attention: decoder queries read encoder keys/values"]
    end
    EAtt --> Cross
    Cross --> Next["Next-token logits"]
```

*Figure 2: Interaction patterns of the three transformer model types. Encoders are bidirectional; decoders are causal; encoder–decoders add cross-attention from decoder queries to encoder keys and values.*

## 5. Long sequences, complexity, and FlashAttention

Full self-attention compares every token with every other token, so an $N$-token sequence forms an $N\times N$ interaction matrix and costs $O(N^2)$ compute and memory; a causal decoder has roughly half the interactions but still quadratic scaling [1]. The book surveys interaction-matrix sparsification: local/convolutional windows, dilated windows, global tokens attending to all positions, and layers alternating local and global patterns [1]. Multi-scale hierarchical transformers such as SWin apply local window attention and shift windows between layers while downsampling resolution [1].

FlashAttention does not change the mathematical attention result; it is **exact attention** made memory-efficient by IO-awareness: it tiles the query, key, and value blocks, fuses softmax with the matrix multiplications, and avoids materializing the full $N\times N$ matrix in high-bandwidth memory [6]. FlashAttention-2 further improves work partitioning and parallelism to approach hardware utilization limits [9]. Practical context extension also combines FlashAttention with RoPE scaling, KV-cache compression, or grouped-query attention; see [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]].

> [!warning] Production / technical rigor note
> The book's GPT-3 parameter description (96 layers, 96 heads, 175B parameters) and its claim that the largest model used "sparse attention" should be read as historical context for 2020; modern production models typically use dense causal attention with FlashAttention kernels, RoPE, grouped-query attention, and RMSNorm pre-norm blocks. Also, the textbook's post-norm block is pedagogically clear but differs from pre-norm used in most large-scale decoders. Always inspect the actual implementation rather than assuming a generic "transformer layer."

## 6. Transformers for images

**ImageGPT** applies a GPT-style decoder to quantized pixels (9-bit color, 64×64 resolution), predicting pixels autoregressively; it reached 27.4% top-1 ImageNet error when fine-tuned, worse than contemporary CNNs but impressive given the small images and learned spatial structure [1].

**Vision Transformer (ViT)** splits an image into fixed-size patches (16×16 in the original), projects each patch linearly to an embedding, adds learned 1D positional embeddings, and feeds the sequence to a BERT-style encoder with a `<cls>` token [1][7]. With supervised pre-training on 303 million labeled images from 18,000 classes, ViT reached 11.45% top-1 ImageNet error; its weakness without massive data is the lack of convolutional translation-equivariant inductive bias, while its strength is scaling and global receptive field from the first layer [1][7]. **SWin** and **DaViT** are multi-scale variants that restrict or alternate attention patterns to reduce cost while expanding receptive fields [1].

```python
import math
import torch
import torch.nn as nn

class MultiHeadSelfAttention(nn.Module):
    def __init__(self, d_model: int, n_heads: int, causal: bool = False):
        super().__init__()
        assert d_model % n_heads == 0
        self.n_heads, self.d_head = n_heads, d_model // n_heads
        self.qkv = nn.Linear(d_model, 3 * d_model, bias=False)
        self.out = nn.Linear(d_model, d_model, bias=False)
        self.causal = causal

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        B, N, D = x.shape
        q, k, v = self.qkv(x).chunk(3, dim=-1)
        q = q.view(B, N, self.n_heads, self.d_head).transpose(1, 2)  # B, H, N, Dh
        k = k.view(B, N, self.n_heads, self.d_head).transpose(1, 2)
        v = v.view(B, N, self.n_heads, self.d_head).transpose(1, 2)

        scores = (q @ k.transpose(-2, -1)) / math.sqrt(self.d_head)      # B, H, N, N
        if self.causal:
            mask = torch.triu(torch.ones(N, N, device=x.device, dtype=torch.bool), diagonal=1)
            scores = scores.masked_fill(mask, float("-inf"))
        attn = torch.softmax(scores, dim=-1)
        out = (attn @ v).transpose(1, 2).contiguous().view(B, N, D)
        return self.out(out)

x = torch.randn(2, 16, 64)
mha = MultiHeadSelfAttention(d_model=64, n_heads=4, causal=True)
print(mha(x).shape)
```

## Key takeaways

- Self-attention projects tokens into queries, keys, and values and outputs a softmax-weighted sum of values; it is permutation-equivariant and content-dependent.
- Scaling logits by $\sqrt{D_q}$ keeps softmax out of saturated regimes and preserves useful gradients; multi-head attention runs several such mechanisms in parallel.
- Sequence order must be injected explicitly through absolute, relative, or rotary positional encodings; relative/RoPE encodings are generally preferred for length generalization.
- A transformer layer couples multi-head self-attention and a per-token MLP with residual connections and normalization; pre-norm is the modern default for deep stacks.
- Encoders (BERT) use bidirectional self-attention and masked-token pre-training; decoders (GPT-3) use causal masked self-attention for next-token prediction and few-shot behavior; encoder–decoders add cross-attention.
- Full attention costs quadratic time and memory in sequence length; sparse interaction patterns reduce cost approximately, while FlashAttention computes exact attention efficiently by tiling and IO-aware fusion.
- Vision Transformers treat image patches as tokens; they match or beat CNNs when pre-trained on very large datasets but lack built-in translation equivariance.

## Chapter exam

Pass bar: answer every question below without consulting the notes; this exam aligns with the §5 solo pass standard in [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]].

### Question 1

Write the scaled dot-product self-attention formula in matrix form and state the shape of each matrix for a batch item with $N$ tokens, model dimension $D$, and $H$ heads.

> [!success]- Show solution
> **Answer:** For one head: $\mathbf{Q},\mathbf{K}\in\mathbb{R}^{D_q\times N}$, $\mathbf{V}\in\mathbb{R}^{D_v\times N}$, $\mathrm{Sa}=\mathbf{V}\,\mathrm{softmax}(\mathbf{K}^\top\mathbf{Q}/\sqrt{D_q})\in\mathbb{R}^{D_v\times N}$. With multi-head attention, each head typically has $D_q=D_v=D/H$; the concatenated output is $D\times N$ and the output projection maps back to $D\times N$.
>
> **Why:** The softmax normalizes each column over the $N$ source keys; $\mathbf{K}^\top\mathbf{Q}$ has shape $N\times N$ (scores per query column). Scaling by $\sqrt{D_q}$ controls logit variance.

### Question 2

Why must a decoder use masked self-attention during training rather than ordinary self-attention? What would go wrong without the mask?

> [!success]- Show solution
> **Answer:** The decoder is trained to predict the next token at every position in parallel. Ordinary self-attention lets position $n$ see tokens after $n$, so the model could copy the answer directly instead of learning to predict from left context; the training loss would be artificially low and generation would fail. Masking sets future logits to $-\infty$, forcing each position to attend only to itself and earlier tokens.
>
> **Why:** Autoregressive factorization requires conditional distributions $\Pr(t_n\mid t_{<n})$; the mask enforces the causal information constraint during the single parallel forward pass.

### Question 3

Explain why self-attention without positional encodings cannot distinguish "The dog chased the cat" from "The cat chased the dog," and describe one relative encoding approach.

> [!success]- Show solution
> **Answer:** Without position signals, self-attention is permutation-equivariant: permuting input tokens produces the same permutation of output vectors, and the set of token-to-token interactions depends only on content. Relative encodings add or multiply attention logits by a learned function of the offset $m-n$ between key position $m$ and query position $n$, so order affects scores while remaining translation-consistent. RoPE rotates queries and keys by position-dependent angles so their dot product depends on relative offset.
>
> **Why:** Permutation equivariance is exact for unpositioned attention. Relative encodings break permutation symmetry in an order-sensitive but shift-friendly way.

### Question 4

A colleague replaces scaled attention with unscaled $\mathbf{K}^\top\mathbf{Q}$ and reports training divergence at large head dimension. Explain the mechanism numerically.

> [!success]- Show solution
> **Answer:** If query and key entries have variance roughly one, their dot product over $D_q$ dimensions has variance around $D_q$ and standard deviation $\sqrt{D_q}$. For $D_q=64$, logits have standard deviation 8, so softmax tends to saturate (one weight near 1, others near 0), giving tiny gradients through softmax and unstable training. Dividing by $\sqrt{D_q}$ restores unit-scale logits. The variance of a sum of $D_q$ independent products each of variance one is $D_q$ (with zero-mean keys/queries), confirming the scaling.
>
> **Why:** Softmax saturation kills gradients and makes attention brittle; scaling preserves variance across head dimensions.

### Question 5

Compare BERT and GPT-3 in pre-training objective, attention pattern, and typical adaptation to a downstream classification task.

> [!success]- Show solution
> **Answer:** BERT is an encoder trained with masked language modeling (predict randomly masked tokens using left and right context) and bidirectional attention; adaptation is fine-tuning with a small task head using the `<cls>` or token embeddings. GPT-3 is a decoder trained with autoregressive next-token prediction and causal masked self-attention; adaptation is typically in-context few-shot prompting without weight updates, though fine-tuning is possible. BERT makes efficient use of bidirectional context but only predicts on masked tokens; GPT uses every token in the loss but only sees left context.
>
> **Why:** Encoder bidirectional attention supports representation learning; causal masking is required for a valid autoregressive generative model. The objective shapes both data efficiency and how the model is used downstream.

### Question 6

Derive the attention complexity and explain how FlashAttention achieves faster attention without approximating it.

> [!success]- Show solution
> **Answer:** Computing all $N\times N$ query–key scores costs $O(N^2 D)$ time and $O(N^2)$ memory for the attention matrix; projecting Q, K, V costs $O(N D^2)$ per layer. FlashAttention still evaluates exactly the same softmax attention, but tiles the computation over blocks, keeps intermediate blocks in fast on-chip SRAM, rescales running softmax statistics online, and never writes the full $N\times N$ score matrix to slow high-bandwidth memory. This changes memory IO complexity and wall-clock speed, not the mathematical result; memory drops to $O(N)$ in sequence length.
>
> **Why:** Standard attention is memory-bandwidth bound because it materializes and rereads large score matrices. IO-aware tiling plus online softmax removes those memory bottlenecks while preserving exact outputs.

### Question 7

How does a Vision Transformer turn an image into a sequence, and why does it often need more pre-training data than a CNN of comparable size?

> [!success]- Show solution
> **Answer:** ViT splits an $H\times W\times C$ image into non-overlapping $P\times P$ patches, flattens each patch, applies a learned linear projection to $D$ dimensions, adds learned positional embeddings, prepends a `<cls>` token, and passes the resulting sequence through a transformer encoder. Unlike a CNN, self-attention has no built-in locality or translation-equivariance prior, so it must learn spatial structure and patch interactions from data; with very large supervised or self-supervised pre-training it can match or beat CNNs, but on small datasets CNNs enjoy a strong inductive-bias advantage.
>
> **Why:** Convolution hard-codes weight sharing and local connectivity; ViT must learn those invariances, trading sample efficiency for expressiveness and scalability.

### Question 8

An encoder–decoder translation model produces fluent but source-unfaithful output. Where would you inspect attention, and what is the role of cross-attention versus masked self-attention?

> [!success]- Show solution
> **Answer:** Inspect cross-attention weights from each decoder layer to encoder tokens: they should concentrate on the relevant source span for the token being generated. Masked self-attention handles target-side fluency and causal context among previously generated target tokens; cross-attention is the only path by which source information enters the decoder. If cross-attention is diffuse or fixed on uninformative tokens, source conditioning is weak; check encoder representations, attention head collapse, and whether cross-attention was accidentally masked or omitted.
>
> **Why:** In an encoder–decoder transformer, decoder queries read encoder keys and values; masked self-attention alone cannot ground the target in the source sentence.

## References

[1] Simon J. D. Prince (2023/2026). *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4. Chapter 12 — self-attention, transformer layers, BERT, GPT-3, long sequences, and vision transformers.

[2] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — introduces the transformer, scaled dot-product attention, multi-head attention, and positional encodings.

[3] Jacob Devlin, Ming-Wei Chang, Kenton Lee, and Kristina Toutanova (2018). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — bidirectional encoder pre-training with masked language modeling and fine-tuning.

[4] Tom B. Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared Kaplan, Prafulla Dhariwal, et al. (2020). *Language Models are Few-Shot Learners.* arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — GPT-3 scaling, autoregressive decoding, and in-context few-shot learning.

[5] Rico Sennrich, Barry Haddow, and Alexandra Birch (2015). *Neural Machine Translation of Rare Words with Subword Units.* arXiv:1508.07909. https://arxiv.org/abs/1508.07909 — byte-pair encoding subword tokenization for neural models.

[6] Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, and Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — IO-aware tiled exact attention reducing memory to linear in sequence length.

[7] Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, Dirk Weissenborn, Xiaohua Zhai, Thomas Unterthiner, et al. (2020). *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.* arXiv:2010.11929. https://arxiv.org/abs/2010.11929 — Vision Transformer patch embeddings and large-scale pre-training.

[8] Jianlin Su, Yu Lu, Shengfeng Pan, Ahmed Murtadha, Bo Wen, and Yunfeng Liu (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — rotary position embeddings for relative position in attention.

[9] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — improves parallelism and work partitioning of exact attention kernels.

**Next chapter:** [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/04_Graph_Neural_Networks|04 — Graph neural networks]]
