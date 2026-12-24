---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Raschka, S. (2026). Build a Reasoning Model (From Scratch). Manning Publications. ISBN 978-1-63343-467-7, chapters 1–2 and appendix C."
  - "Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention Is All You Need. arXiv:1706.03762."
  - "Su, J., Lu, Y., Pan, S., et al. (2021). RoFormer: Enhanced Transformer with Rotary Position Embedding. arXiv:2104.09864."
  - "Ainslie, J., Lee-Thorp, J., de Jong, M., et al. (2023). GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints. arXiv:2305.13245."
  - "Zhang, B., Sennrich, R. (2019). Root Mean Square Layer Normalization. arXiv:1910.07467."
  - "Shazeer, N. (2020). GLU Variants Improve Transformer. arXiv:2002.05202."
  - "Yang, A., Li, A., Yang, B., et al. (2025). Qwen3 Technical Report. arXiv:2505.09388."
  - "Dao, T., Fu, D. Y., Ermon, S., et al. (2022). FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. arXiv:2205.14135."
  - "Kwon, W., Li, Z., Zhuang, S., et al. (2023). Efficient Memory Management for Large Language Model Serving with PagedAttention. arXiv:2309.06180."
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/02_Evaluating_Reasoning_With_Math_Verifiers|02 — Evaluating reasoning with math verifiers]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
tags:
  - ai
  - reasoning-models
  - qwen3
  - kv-cache
  - transformers
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Understanding reasoning models and text generation

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]] · Theme: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|Theme 1 — Foundations and verifiers]] · Prev: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/02_Evaluating_Reasoning_With_Math_Verifiers|02 — Evaluating reasoning with math verifiers]]

> [!abstract] Abstract
> Reasoning in large language models is an engineering property: the model spends intermediate tokens on a problem before it emits a final answer. This chapter separates that trained and prompted behavior from explicit rule-based deduction, and situates it inside the conventional pretraining, instruction-tuning, and preference-tuning pipeline. Three routes improve reasoning — inference-time compute scaling, reinforcement learning with reward signals, and distillation — and all three operate on a pretrained base model rather than replacing it. The chapter then builds the execution substrate for every later experiment: a pure-PyTorch Qwen3 0.6B implementation with RMSNorm, rotary position embeddings, grouped-query attention with QK-Norm, and SwiGLU, followed by an autoregressive decoding loop whose KV cache reduces per-step attention work from $O(T^2)$ to $O(T)$ and whose compiled graph raises CPU throughput from 5 to 68 tokens per second [1][7].

**In one sentence:** A reasoning model is a conventional pretrained LLM that generates intermediate tokens before its answer, and to build and measure one you first need a correct, efficient autoregressive text-generation loop.

**If you remember only one thing:** Every reasoning technique in this course runs on top of next-token prediction; the KV cache makes long reasoning traces affordable because it stores past keys and values instead of recomputing them at every step.

> [!info] New to reasoning models?
> Imagine two ways to answer a multi-step word problem. A person who has memorized thousands of similar problems may blurt out the answer that "sounds right" — that is statistical pattern matching. Another person writes the intermediate arithmetic on paper, checks each line, and only then writes the final answer — that is what this book means by a reasoning model. The neural network is identical in both cases; the difference is whether it is encouraged or trained to generate intermediate steps before the final token.

```mermaid
flowchart LR
    A["Pretrained base LLM"] --> B["Why does the model need reasoning?"]
    B --> C["Inference-time compute scaling: longer or multiple traces"]
    B --> D["Reinforcement learning: verifiable reward updates weights"]
    B --> E["Distillation: teacher traces supervise a small student"]
    C --> F["Theme 2: CoT, sampling, self-consistency, refinement"]
    D --> G["Theme 3: RLVR, GRPO, clipping, KL, format reward"]
    E --> G
    F --> H["Evaluated on MATH-500 with a deterministic verifier"]
    G --> H
```

*Figure 1: The course-level map from a pretrained base language model to an evaluated reasoning model. Reasoning can be improved without weight changes (Theme 2) or with weight updates through reinforcement learning and distillation (Theme 3), and every stage is measured by the same deterministic math verifier.*

## 1. Reasoning as intermediate token generation

In this course, *reasoning* refers to an LLM generating intermediate steps before producing its final answer. Those steps may be visible to the user or hidden inside special delimiter tags such as `think`, and the distinction between visible and hidden is a product interface decision rather than a different mechanism. The central idea is that the model uses tokens as scratch space instead of jumping straight to a conclusion. A *reasoning model* is an LLM improved, through prompting or training, to produce those intermediate tokens, which often raises accuracy on coding, logic, and multistep math tasks [1].

> [!note] Formal definition
> Let a prompt be a token sequence $x_{1:m}$ and an answer be a continuation $y_{1:N}$ produced by an autoregressive distribution $p_\theta(y_t \mid x_{1:m}, y_{<t})$. **Reasoning** is the generation of a prefix $z_{1:K}$ of intermediate tokens, followed by a final answer segment, such that the model conditions on $z$ when producing the answer: $p_\theta(a \mid x) = \sum_{z}\, p_\theta(z \mid x)\, p_\theta(a \mid x, z)$. The intermediate prefix $z$ is called the *chain of thought* (CoT), and a model that reliably improves task accuracy by generating $z$ is called a *reasoning model*.

The terms in the definition are straightforward: $x_{1:m}$ is the prompt of $m$ tokens; $y_t$ is the token at step $t$; $z_{1:K}$ is the reasoning trace of $K$ tokens; $a$ is the final answer; and $\theta$ denotes the fixed model weights. For a conventional one-shot LLM, the trace is empty ($K=0$), so the distribution of the answer is direct. A reasoning model either has a trace distribution induced by a prompt ("explain step by step") or by weight updates that make long traces high-probability.

### 1.1 Pattern matching versus logical reasoning

Pretraining exposes an LLM to massive text and optimizes next-token likelihood, so its continuations encode statistical regularities rather than explicit inference rules. When a model answers "The capital of Germany is… Berlin," it is completing a learned association, not deducing from axioms. The book calls this *pattern matching*: fluent and often accurate behavior driven by correlated text rather than structured inference steps.

Logical reasoning differs in that a conclusion follows from explicit premises and rules, and contradictions among premises are tracked. Consider the prompt "All birds can fly. A penguin is a bird. Can a penguin fly?" In a closed-world (prompt-only) reading, the valid conclusion is "yes," because the premises entail it. In an open-world reading with background knowledge that penguins cannot fly, a reasoning system should detect the contradiction and either ask for clarification or weaken the premise. A pattern-matching LLM does not explicitly track the inconsistency; it predicts a continuation weighted by how often such premises and corrections appeared in training. That is why a non-reasoning model can appear to answer correctly on familiar contradictions while failing on novel or deeply nested ones [1].

Table 1 summarizes the distinction.

| Property | Pattern matching | Explicit logical reasoning | Post-trained LLM reasoning behavior |
| --- | --- | --- | --- |
| Mechanism | Learned token associations | Formal rules over premises | Learned traces of intermediate steps |
| Novel scenarios | Fragile | Works if premises are modeled | Improved when traces are elicited or trained |
| Contradiction handling | Implicit, corpus-dependent | Detects inconsistency | Partial and probabilistic |
| Output | Direct answer | Derivation plus conclusion | Chain of thought plus answer |
| Source | Pretraining corpus | Symbolic engine or proof system | Inference-time scaling or RL |

*Table 1: Pattern matching, formal rule-based deduction, and the intermediate behavior called reasoning in LLMs. The distinction is operational, not philosophical: LLM reasoning is statistical search over learned traces, not explicit theorem proving.*

**Bad:** Treat a model's chain of thought as a guarantee of correctness, so a plausible-looking derivation is trusted without checking the final answer.

**Good:** Treat the trace as extra compute and conditioning; grade only the final answer with a deterministic verifier (Chapter 02) and treat the trace as data to inspect or train on.

> [!question]- Think first: Why can a conventional LLM answer the penguin prompt correctly even though it does not check contradictions?
> **Solution:** Training data contains many "penguins cannot fly" instances, so the statistical continuation of "penguin" strongly favors "cannot fly" even when the explicit premise says the opposite. The model is reproducing a memorized correction, not deriving a contradiction; it breaks when the scenario is novel or the premises are pushed beyond training distribution.

## 2. Training-time and inference-time paradigms

The conventional LLM pipeline has two stages [1]. *Pretraining* optimizes next-token prediction on trillions of tokens from books, web pages, and articles, producing a base model that generates coherent text and implicitly absorbs tasks such as translation and code. *Post-training* has two components: instruction tuning (supervised fine-tuning, SFT) on prompt-response pairs, which teaches the model to follow requests, and preference tuning (for example RLHF), which aligns tone and choices with human preference. An instruction-tuned model is not yet a chatbot; a chat product adds a system prompt, conversation state, and orchestration around it.

Reasoning methods are applied on top of this already-trained model through three broad routes [1]:

1. **Inference-time compute scaling** improves reasoning at generation time without changing weights. Chain-of-thought prompting, sampling, and self-consistency fall here; the cost is more tokens and, in parallel sampling, more forward passes.
2. **Reinforcement learning (RL)** updates weights using reward signals. For reasoning, rewards are often deterministic and verifiable, such as exact math correctness or passing code tests, rather than subjective human rankings.
3. **Distillation** supervises a smaller student on high-quality reasoning traces produced by a larger teacher, transferring reasoning patterns through token-level data.

Distillation here differs slightly from classical knowledge distillation in deep learning: LLM reasoning distillation typically fine-tunes on teacher-generated text, not on teacher logits, although both transmit a teacher's behavior.

| Route | Changes weights? | Signal or objective | Example technique | Main cost | Book chapters |
| --- | --- | --- | --- | --- | --- |
| Inference-time scaling | No | Prompt design, sampling, voting, scoring | CoT, top-$p$, self-consistency, self-refinement | Latency and token spend | 4–5 |
| Reinforcement learning | Yes | Task-level or verifiable reward | RLVR with GRPO | Rollout generation and training compute | 6–7 |
| Distillation | Yes | Teacher reasoning traces (SFT) | Verified trace fine-tuning | Teacher generation and student training | 8 |

*Table 2: The three routes for improving reasoning on top of a pretrained model. The routes are complementary: the course builds the verifier first because it serves as both evaluation and RL reward.*

The book's road map is therefore four stages: load a pretrained base model (Chapter 01), build an evaluation pipeline (Chapter 02), apply inference-time techniques (Theme 2), and apply training-time techniques (Theme 3), returning to evaluation after every change [1].

## 3. The Qwen3 0.6B base model

The course uses Qwen3 0.6B as a small, downloadable, open-weight base model that has an official reasoning variant for reference comparisons [1][7]. The pure-PyTorch implementation in the book's companion package is weight-compatible with the official checkpoint and exposes the architecture directly. Its configuration has vocabulary size 151,936, embedding dimension $d_{\text{model}}=1024$, 28 transformer blocks, 16 query heads, 8 key-value groups, head dimension $d_{\text{head}}=128$, and a feed-forward hidden dimension of 3072. The printed module summary from the book shows an embedding, 28 blocks each containing grouped-query attention and a gated feed-forward network, and a final linear output head [1].

```mermaid
flowchart TB
    A["Token IDs (B, T)"] --> B["Token embedding: 151936 × 1024"]
    B --> C["Transformer block 1 of 28"]
    C --> D["… repeated 28 times …"]
    D --> E["Final RMSNorm"]
    E --> F["Linear head: 1024 → 151936"]
    F --> G["Next-token logits"]
    C --- C1["RMSNorm 1 → GQA with RoPE and QK-Norm → residual"]
    C --- C2["RMSNorm 2 → SwiGLU feed-forward → residual"]
```

*Figure 2: The Qwen3 0.6B block stack. Each of the 28 pre-normalized blocks combines grouped-query attention with rotary position embeddings and QK-Norm, followed by a SwiGLU gated feed-forward network; the final RMSNorm and linear head project back to vocabulary logits.*

### 3.1 RMSNorm

Instead of the LayerNorm used in GPT-2, Qwen3 uses RMSNorm [5]. RMSNorm rescales each token representation by its root mean square without subtracting the mean, which is cheaper and removes the shift parameters. For an input vector $x \in \mathbb{R}^{d}$ with learnable scale $\gamma \in \mathbb{R}^{d}$ and numerical constant $\epsilon$:

$$\operatorname{RMSNorm}(x) = \frac{x}{\sqrt{\frac{1}{d}\sum_{i=1}^{d} x_i^2 + \epsilon}} \odot \gamma$$

Here $x_i$ is the $i$-th feature of the token vector, $d$ is the hidden dimension, $\epsilon$ is the stability term ($10^{-6}$ in Qwen3), and $\gamma$ is an element-wise learnable gain; the operation acts on each token independently.

```python
import torch
import torch.nn as nn

class RMSNorm(nn.Module):
    def __init__(self, emb_dim, eps=1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(emb_dim))

    def forward(self, x):
        # x: (batch, tokens, emb_dim)
        rms = torch.sqrt(x.pow(2).mean(dim=-1, keepdim=True) + self.eps)
        return (x / rms) * self.weight
```

### 3.2 SwiGLU feed-forward network

Qwen3 replaces the two-layer GELU feed-forward network with the SwiGLU gated linear unit variant [6]. Three bias-free linear projections produce a gate branch and a value branch, multiply element-wise after the SiLU activation, and project back:

$$\operatorname{FFN}(x) = W_3\big(\operatorname{SiLU}(W_1 x) \odot W_2 x\big), \qquad \operatorname{SiLU}(u) = u\,\sigma(u)$$

The symbols are $W_1, W_2 \in \mathbb{R}^{3072 \times 1024}$ and $W_3 \in \mathbb{R}^{1024 \times 3072}$ in Qwen3 0.6B, $\sigma$ is the logistic sigmoid, and $\odot$ is element-wise multiplication. Although three linear layers look larger than GPT-2's two, the two input projections split the width, and the Qwen3 feed-forward block holds $3 \times 1024 \times 3072 = 9{,}437{,}184$ parameters versus $12{,}582{,}912$ for an equivalent two-layer block at doubled width [1].

```python
class FeedForward(nn.Module):
    def __init__(self, emb_dim=1024, hidden_dim=3072):
        super().__init__()
        self.fc1 = nn.Linear(emb_dim, hidden_dim, bias=False)
        self.fc2 = nn.Linear(emb_dim, hidden_dim, bias=False)
        self.fc3 = nn.Linear(hidden_dim, emb_dim, bias=False)

    def forward(self, x):
        return self.fc3(torch.nn.functional.silu(self.fc1(x)) * self.fc2(x))
```

### 3.3 Rotary position embeddings (RoPE)

Rotary position embeddings encode absolute token position by rotating pairs of query and key dimensions by an angle proportional to position [3]. The book uses the split-halves layout: for head dimension $d_h=128$, inverse frequencies are $\theta_k = 10000^{-2k/d_h}$ for $k=0,\dots,d_h/2-1$, position $m$ produces angles $m\theta_k$, and the rotation applied to half-vectors $(x_1, x_2)$ is:

$$\operatorname{RoPE}(x, m) = \begin{pmatrix} x_1 \cos(m\theta) - x_2 \sin(m\theta) \\ x_1 \sin(m\theta) + x_2 \cos(m\theta) \end{pmatrix}$$

Here $m$ is the token position, $\theta$ is the vector of inverse frequencies, $x_1$ is the first half of the head vector, $x_2$ is the second half, and $\cos/\sin$ are applied element-wise. Because rotation depends only on position, the dot product between a query at position $m$ and a key at position $n$ depends on $m-n$, giving relative-position sensitivity without adding parameters [1][3].

```python
def precompute_rope(context_length, head_dim, dtype=torch.float32):
    inv_freq = 1.0 / (10000 ** (
        torch.arange(0, head_dim, 2, dtype=dtype)[: head_dim // 2] / head_dim
    ))
    positions = torch.arange(context_length, dtype=dtype)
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
```

### 3.4 Grouped-query attention and QK-Norm

Grouped-query attention (GQA) generalizes multi-head attention by sharing each key and value head across a group of query heads [4]. Qwen3 0.6B has 16 query heads and 8 KV groups, so `group_size = 2`; each key/value pair serves two query heads. This reduces key/value projections and, more importantly, halves the KV-cache memory relative to standard multi-head attention while preserving modeling quality in ablation studies [1][4]. Qwen3 also applies RMSNorm separately to each query and key head before the attention dot product (QK-Norm), which stabilizes attention logits:

$$\operatorname{Attn}(Q, K, V) = \operatorname{softmax}\!\left(\frac{\operatorname{RoPE}(Q)\,\operatorname{RoPE}(K)^T}{\sqrt{d_h}} + M\right) V$$

Here $Q \in \mathbb{R}^{T \times d_h}$ per query head, $K, V$ are repeated from the shared KV group, $d_h=128$ is the head dimension, $M$ is the causal mask with $0$ on and below the diagonal and $-\infty$ above it, and the softmax is taken row-wise. During cached decoding, $K$ and $V$ are concatenated with the cache along the sequence axis and `offset` is the current cache length so RoPE assigns the correct position to the new token.

The remaining Qwen3 details follow the standard transformer layout [2]: pre-norm residual blocks, $x \leftarrow x + \operatorname{GQA}(\operatorname{RMSNorm}_1(x))$ and $x \leftarrow x + \operatorname{FFN}(\operatorname{RMSNorm}_2(x))$, with a final RMSNorm and an untied linear head projecting $1024 \to 151{,}936$ logits. FlashAttention [8] and paged KV-cache managers such as PagedAttention [9] optimize these same operations for GPUs; they change memory layout and kernel fusion rather than the mathematics.

> [!warning] Production / technical rigor note
> The book's GQA code grows the KV cache on demand with `torch.cat`, choosing simplicity and low memory footprint over peak GPU speed. Production serving systems preallocate or page fixed-size KV blocks to avoid repeated concatenation and memory fragmentation [9], and they batch many sequences so GPU compute units are saturated; single-sequence benchmarks understate GPU gains substantially [1].

The architectural choices above explain why Qwen3 0.6B can run on a laptop while still matching the modern transformer recipe; the next question connects GQA directly to cache memory.

> [!question]- Think first: Why does GQA with 16 query heads and 8 KV groups reduce KV-cache size, and by what factor compared with standard 16-head multi-head attention?
> **Solution:** Standard MHA stores one key and one value head per query head (16 of each). GQA stores only 8 KV groups and repeats each group across 2 query heads, so the KV cache holds half as many key and value entries and uses half the memory, with the same number of queries and attention score rows.

## 4. Sequential decoding and the KV cache

A decoder-only LLM generates one token per forward pass. In the naive streaming loop, each step passes the entire prompt plus all previously generated tokens through the network, selects the next token, appends it, and repeats. Because causal attention lets position $t$ attend only to positions $\le t$, the keys and values for all earlier positions are identical at every subsequent step. The KV cache stores those tensors so that after the first full-prompt pass, each new token runs through the model alone and attends over the cached keys and values [1].

### 4.1 Complexity and a worked count

Without a cache, step $s$ processes a sequence of length $T+s$, so attention score computation costs $O((T+s)^2)$ and the total for $N$ generated tokens is:

$$\sum_{s=0}^{N-1} O\big((T+s)^2\big) = O\big(T^2 N + T N^2 + N^3\big)$$

With a cache, the first pass costs $O(T^2)$ and each later step has one query attending to $L = T+s$ cached keys, costing $O(L)$ per layer; the total is:

$$O(T^2) + \sum_{s=0}^{N-1} O(T+s) = O\big(T^2 + T N + N^2\big)$$

Here $T$ is prompt length, $N$ is generated tokens, and the hidden-size and head-count factors are suppressed because they multiply both bounds equally. For $T=64$ and $N=256$ per layer, the naive total is roughly $\sum_{L=64}^{319} L^2 \approx 9.8 \times 10^6$ score units, whereas the cached total is $64^2 + \sum_{L=64}^{319} L \approx 45{,}000$ — about 200× less attention-score work. This is why the book describes decoding as $O(n^2)$ work becoming roughly $O(n)$ in the number of generated tokens [1].

```python
from reasoning_from_scratch.qwen3 import KVCache

@torch.inference_mode()
def generate_text_stream_cache(model, token_ids, max_new_tokens, eos_token_id=None):
    model.eval()
    cache = KVCache(n_layers=model.cfg["n_layers"])
    model.reset_kv_cache()

    out = model(token_ids, cache=cache)[:, -1]          # prefill: whole prompt
    for _ in range(max_new_tokens):
        next_token = torch.argmax(out, dim=-1, keepdim=True)  # greedy decoding
        if eos_token_id is not None and torch.all(next_token == eos_token_id):
            break
        yield next_token
        out = model(next_token, cache=cache)[:, -1]     # decode: one token only
```

The equivalence check is simple and mandatory: cached and uncached greedy decoding must produce the same sequence for the same prompt and seed. If they diverge, the bug is almost always an incorrect RoPE offset, a cache not reset between requests, or passing the full sequence after the first step instead of only the new token.

```mermaid
flowchart LR
    P["Prompt token IDs (T)"] --> M1["LLM forward pass with empty cache"]
    M1 --> K1["Store K, V for prompt in cache"]
    M1 --> L1["Logits → token 1"]
    L1 --> M2["LLM forward pass on 1 token + cache"]
    K1 --> M2
    M2 --> K2["Append K, V for token 1"]
    M2 --> L2["Logits → token 2"]
    K2 --> M3["Next step: 1 token + full cache"]
    L2 --> M3
```

*Figure 3: Cached autoregressive decoding. The first prefill pass processes the whole prompt and populates the cache; every subsequent decode step feeds only the newest token and appends its keys and values, so attention reads history from the cache instead of recomputing it.*

### 4.2 Graph compilation and measured speed

`torch.compile` traces the model's tensor operations into a graph and fuses groups of operations into more efficient kernels, reducing Python dispatch overhead inside the token loop. On PyTorch 2.8 and newer, setting `torch._dynamo.config.allow_unspec_int_on_nn_module = True` avoids repeated recompilations when module state such as cache counters changes; the first call is a warm-up because compilation happens then [1].

| Configuration | Hardware | Tokens/sec | GPU memory |
| --- | --- | --- | --- |
| Regular | Mac Mini M4 CPU | 5 | — |
| Regular compiled | Mac Mini M4 CPU | 6 | — |
| KV cache | Mac Mini M4 CPU | 28 | — |
| KV cache compiled | Mac Mini M4 CPU | 68 | — |
| Regular | NVIDIA H100 GPU | 51 | 1.55 GB |
| Regular compiled | NVIDIA H100 GPU | 164 | 1.81 GB |
| KV cache compiled | NVIDIA H100 GPU | 141 | 1.81 GB |

*Table 3: Text-generation throughput measured in the book for Qwen3 0.6B across decoding configurations [1]. On CPU the combination of KV cache and compilation gives a 13.6× speed-up; on this small model and single-sequence batch, GPU gains are limited by non-preallocated cache concatenation and low occupancy.*

The practical lesson is that the KV cache is the dominant algorithmic speed-up for long reasoning traces, and compilation is a multiplicative constant-factor gain. The book's CPU numbers show why the book can run Chapters 2–5 on a laptop and why later chapters that sample many long chains still benefit from a GPU.

> [!question]- Think first: In cached decoding, why must the model receive only the new token after the prefill pass, and what would happen if you passed the full sequence again with a non-empty cache?
> **Solution:** The cache already holds keys and values for all previous tokens; passing the full sequence again would append duplicate K/V entries and shift the RoPE positions, producing duplicated context and wrong outputs. Each step must pass exactly the uncached token so that RoPE offset equals cache length.

## 5. Why build reasoning models from scratch?

Reasoning models are more expensive than non-reasoning models for two reasons [1]. First, their outputs are longer: each generated token requires a full forward pass, so a reasoning trace that doubles answer length roughly doubles generation compute. Second, many reasoning workflows invoke the model several times per query, for example to sample candidates, call tools, or run a verifier, multiplying token processing. Knowing when a reasoning model is unnecessary — for summarization, translation, or simple recall — is as important as knowing how to build one.

Building the components from scratch makes these trade-offs concrete. You implement the verifier that decides whether extra tokens actually helped, the sampling loop that controls diversity, and the GRPO update that changes weights based on verifiable reward. Each of those pieces is measured on the same base model and the same evaluation set, so an apparent gain cannot hide behind a different model checkpoint [1].

**Bad:** Always enable maximum reasoning effort and long traces for every request, including trivial lookups, and report latency as an infrastructure problem.

**Good:** Route tasks by difficulty, measure verifier-graded accuracy per token budget, and reserve multi-sample reasoning for tasks where the verifier shows accuracy gains that justify the extra forward passes.

## Key takeaways

- Reasoning in LLMs means generating intermediate tokens before a final answer; it is statistical and trained or prompted, not formal logical deduction.
- Conventional LLMs have a pretraining stage and a post-training stage (instruction tuning plus preference tuning); reasoning methods apply on top of that base model.
- The three reasoning routes are inference-time compute scaling (no weight updates), reinforcement learning with reward signals, and distillation from stronger traces.
- Qwen3 0.6B uses RMSNorm, SwiGLU, RoPE, grouped-query attention with 8 KV groups for 16 query heads, and QK-Norm across 28 pre-norm blocks.
- Naive autoregressive decoding recomputes attention over the growing sequence, totaling $O((T+N)^2)$ per layer; a KV cache stores past keys and values and reduces later steps to one query over $L$ cached positions.
- Cached and uncached greedy decoding must produce identical tokens; RoPE offsets and cache resets are the common failure points.
- `torch.compile` fuses model operations and, combined with a KV cache, raises CPU generation from 5 to 68 tokens/sec in the book's benchmark.
- Longer reasoning traces and multi-sample workflows cost proportionally more forward passes; always measure accuracy against verifier-checked answers and token budget.

## Chapter exam

Pass bar: reproduce every answer below with notes and AI closed; any missed item means repeating the corresponding cold drill from the [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

Explain the difference between pattern matching and logical reasoning using the penguin prompt, and state which interpretation (closed-world or open-world) leads to which conclusion.

> [!success]- Show solution
> **Answer:** Pattern matching predicts the most likely continuation from learned text associations, so the model answers from corpus frequency rather than tracking premises. In closed-world (prompt-only) logic, "All birds can fly" and "A penguin is a bird" entail "A penguin can fly." In open-world logic with background knowledge, that conclusion contradicts "penguins cannot fly," and a reasoning system should flag the inconsistency or weaken the premise.
>
> **Why:** A conventional LLM does not represent premises and rules explicitly; it can appear correct on familiar contradictions because the correcting text appears frequently in training, but it fails on novel or deeply nested cases.

### Question 2

List the conventional LLM training stages and the three reasoning-improvement routes. For each route, state whether it updates weights and one example technique.

> [!success]- Show solution
> **Answer:** Conventional stages are pretraining (next-token prediction on large text), instruction tuning (SFT), and preference tuning (for example RLHF). Reasoning routes are: (1) inference-time compute scaling — no weight updates, e.g. chain-of-thought prompting or self-consistency; (2) reinforcement learning — updates weights, e.g. RLVR with GRPO using verifiable rewards; (3) distillation — updates weights, e.g. SFT on verified reasoning traces from a larger teacher.
>
> **Why:** Reasoning methods are applied on top of an already-trained conventional model; keeping the base model fixed isolates what inference-time scaling buys, while weight-updating methods require a reward signal or teacher data.

### Question 3

For Qwen3 0.6B with vocabulary 151,936, $d_{\text{model}}=1024$, 28 layers, 16 query heads, 8 KV groups, and head dimension 128, compute the approximate parameter counts for (a) the token embedding, (b) one feed-forward block with hidden dimension 3072, and (c) one attention block's four projection matrices.

> [!success]- Show solution
> **Answer:** (a) $151{,}936 \times 1024 \approx 155.6$ million. (b) Three bias-free linear layers: $3 \times 1024 \times 3072 = 9{,}437{,}184$ parameters. (c) $W_q$: $1024 \times 2048 = 2{,}097{,}152$; $W_k$: $1024 \times 1024 = 1{,}048{,}576$; $W_v$: $1024 \times 1024 = 1{,}048{,}576$; output projection $2048 \times 1024 = 2{,}097{,}152$; total $6{,}291{,}456$ parameters.
>
> **Why:** Query projection has 16 heads × 128 = 2048 outputs, while key and value projections have 8 groups × 128 = 1024 outputs because of GQA; the feed-forward has three matrices, not two.

### Question 4

Why does the KV cache change per-step attention work from $O(L^2)$ to $O(L)$, and what is stored in the cache for each layer?

> [!success]- Show solution
> **Answer:** The cache stores the key and value tensors for every token already processed in each transformer block. On a decode step, the model computes queries, keys, and values for only the single new token, appends its key and value to the cache, and the new query attends over $L$ cached positions. Attention score computation is one query against $L$ keys, costing $O(L)$ rather than computing all $L$ queries against all $L$ keys at $O(L^2)$.
>
> **Why:** Causal attention makes the keys and values of earlier positions independent of later tokens, so they are exactly reusable; without the cache, the previous tokens' K/V projections and attention scores are recomputed redundantly at every step.

### Question 5

Give two reasons cached decoding can disagree with uncached greedy decoding, and state the exact invariant that must hold for the two loops to be equivalent.

> [!success]- Show solution
> **Answer:** (1) Using the wrong RoPE position offset when appending a new token, so rotary encodings do not correspond to the true sequence position; (2) failing to reset or reinitialize the KV cache between requests, so stale tokens from a previous prompt leak into attention. The invariant is that at each decode step the model receives exactly the one uncached token and its cache contains the exact K/V tensors for all preceding tokens at their correct positions, producing identical logits to a full-sequence forward pass.
>
> **Why:** The cache is an optimization that must preserve the mathematical function; any position shift, duplicate entry, or stale state changes attention scores and therefore argmax tokens.

### Question 6

A colleague benchmarks a single-sequence batch on an H100 and sees that a compiled model without a KV cache reaches 164 tokens/sec while the KV-cache compiled model reaches 141 tokens/sec. Does this mean KV caching is useless on GPU? Explain the measurement conditions and what changes for long traces or batched serving.

> [!success]- Show solution
> **Answer:** No. On a small 0.6B model with batch size 1, the book's cache grows on demand through `torch.cat`, which is slower on GPU than preallocated tensors, and one sequence underutilizes GPU compute units; also compilation overhead and memory layout favor the regular path at short generation lengths. For long outputs the recomputation cost of the uncached path grows quadratically while the cached path grows linearly in per-step attention, and for batched or larger-model serving the cache plus paged preallocation is essential for throughput.
>
> **Why:** Asymptotic advantage does not automatically dominate at tiny scale, short sequences, and batch size 1; the measurement regime and memory-layout implementation determine whether the $O(L^2)\to O(L)$ win shows up.

### Question 7

Your compiled generation function produces different text on the second call than on the first, even though the prompt and seed are unchanged. Identify three likely causes in the Qwen3 cached-decoding implementation.

> [!success]- Show solution
> **Answer:** (1) The cache object is reused across calls instead of recreated with `KVCache(n_layers=...)` and reset via `model.reset_kv_cache()`, so the second call attends to stale keys and values; (2) the RoPE offset is derived incorrectly from the full sequence length instead of the cache length; (3) the first compiled call includes compilation and warm-up, and the model's cache counter state is not stored per cache instance, causing a dynamic-state mismatch. Also confirm that the model is in `eval()` mode and that the decode step passes only `next_token` rather than the full prefix.
>
> **Why:** Cached decoding correctness depends on state isolation and exact position alignment; the first call looks correct because the cache starts empty, while the second call exposes leftover state.

### Question 8

Why is a deterministic verifier a prerequisite for both evaluation and RL training in this book, and what would go wrong if reasoning were judged only by human inspection of long chains of thought?

> [!success]- Show solution
> **Answer:** Evaluation must compare methods that differ only in prompting or training, so it needs a cheap, reproducible, deterministic correctness signal; the same signal becomes the verifiable reward for RLVR in Chapter 6. Human inspection of long traces is slow, subjective, and does not scale to hundreds of samples per prompt; it can also reward plausible-looking but incorrect reasoning or be fooled by verbosity. A deterministic verifier grades the final answer at scale and gives a consistent scalar reward, though it must itself be audited for extraction and equivalence bugs.
>
> **Why:** The verifier closes the measurement loop and supplies the objective that makes GRPO training possible; without a trustworthy automatic grader, neither accuracy comparisons nor reward updates are reproducible.

## References

[1] **Sebastian Raschka (2026).** *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. Primary textbook, Chapters 1–2 and Appendix C: reasoning definitions, three improvement routes, Qwen3 0.6B architecture and source code, KV cache listing, `torch.compile` benchmarks.

[2] **Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017).** *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Introduces the transformer, scaled dot-product attention, multi-head attention, and residual plus normalization blocks.

[3] **Jianlin Su, Yu Lu, Shengfeng Pan et al. (2021).** *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — Defines rotary position embeddings that rotate query/key pairs by position-dependent angles.

[4] **Joshua Ainslie, James Lee-Thorp, Michiel de Jong et al. (2023).** *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — Defines grouped-query attention and shows it matches multi-head quality with fewer KV heads.

[5] **Biao Zhang, Rico Sennrich (2019).** *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — Introduces RMSNorm, the cheaper normalization used in Qwen3.

[6] **Noam Shazeer (2020).** *GLU Variants Improve Transformer.* arXiv:2002.05202. https://arxiv.org/abs/2002.05202 — Introduces the gated linear unit variants including SwiGLU used in Qwen3's feed-forward block.

[7] **An Yang, Anfeng Li, Baosong Yang et al. (2025).** *Qwen3 Technical Report.* arXiv:2505.09388. https://arxiv.org/abs/2505.09388 — Documents the Qwen3 family architecture, grouped-query attention, QK-Norm, RoPE, and SwiGLU configuration.

[8] **Tri Dao, Daniel Y. Fu, Stefano Ermon et al. (2022).** *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — IO-aware exact attention that speeds up and reduces memory of long-sequence attention.

[9] **Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023).** *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — Paged KV-cache memory management for production LLM serving.

**Next chapter:** Continue to [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/02_Evaluating_Reasoning_With_Math_Verifiers|02 — Evaluating reasoning with math verifiers]] to build the extraction, normalization, and SymPy grading pipeline that turns model responses into measurable accuracy.
