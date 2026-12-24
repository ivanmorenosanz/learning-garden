---
type: lab
domain: AI
level: advanced
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6 — Chapters 1–7"
  - "Sebastian Raschka (2026), Build a Reasoning Model (From Scratch), Manning Publications, ISBN 978-1-63343-467-7 — Chapters 1–8"
  - "Sennrich, Haddow & Birch (2015), Neural Machine Translation of Rare Words with Subword Units, arXiv:1508.07909"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Holtzman et al. (2019), The Curious Case of Neural Text Degeneration, arXiv:1904.09751"
  - "Wang et al. (2022), Self-Consistency Improves Chain of Thought Reasoning in Language Models, arXiv:2203.11171"
  - "Madaan et al. (2023), Self-Refine: Iterative Refinement with Self-Feedback, arXiv:2303.17651"
  - "Shao et al. (2024), DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models, arXiv:2402.03300"
  - "Schulman et al. (2017), Proximal Policy Optimization Algorithms, arXiv:1707.06347"
  - "Hendrycks et al. (2021), Measuring Mathematical Problem Solving With the MATH Dataset, arXiv:2103.03874"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM, Reasoning, and Systems Performance Cheat Sheet]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]]"
tags:
  - ai
  - llm
  - reasoning
  - grpo
  - pytorch
  - labs
  - hands-on
created: 2026-12-24
updated: 2026-12-24
---

# 01 — LLMs and reasoning models: 6 hands-on labs

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model]] · Companion: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model]] · Next: [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM, Reasoning, and Systems Performance Cheat Sheet]]

> [!abstract] Abstract
> This lab pack implements the end-to-end pipeline of Raschka's *Build a Large Language Model (From Scratch)* [1] and *Build a Reasoning Model (From Scratch)* [2] in six deterministic exercises. The language-model labs cover byte-pair encoding with a sliding-window dataset, causal multi-head attention and a GPT parameter/KV-cache benchmark, warmup-plus-cosine pretraining with temperature and top-$p$ decoding, and LoRA-style parameter accounting. The reasoning labs cover a SymPy boxed-answer verifier with a MATH-500 harness, self-consistency majority voting and log-probability self-refinement, and a pure-PyTorch GRPO objective with clipped ratios, KL control, format rewards, and reasoning-trace distillation. Every algorithm is paired with executable assertions that check exact mathematical identities—causal masking, probability normalization, non-negative KL, zero-mean advantages—before moving to PyTorch training loops.

**In one sentence:** These six labs reproduce tokenization, causal attention, pretraining, sampling, math verification, inference-time scaling, and GRPO/distillation from first principles with testable assertions at every step.

**If you remember only one thing:** Reasoning-model gains decompose into three measurable loops: deterministic verifiers turn free text into reward signals, inference-time scaling spends more samples or refinement steps, and GRPO converts verifier rewards into bounded policy updates.

## Lab map

```mermaid
flowchart LR
    T["BPE tokenizer + GPTDatasetV1"] --> A["Causal attention + KV cache"]
    A --> P["Pretraining + warmup/cosine + sampling"]
    P --> V["SymPy boxed verifier + MATH-500"]
    V --> S["Self-consistency + self-refinement"]
    V --> G["GRPO clipped ratios + KL + format reward"]
    S --> G
    G --> D["Reasoning trace distillation"]
```

*Figure 1: End-to-end map of the language-model and reasoning-model labs, from tokenizer and causal attention through pretraining, deterministic verification, inference-time scaling, and GRPO distillation.*

## Prerequisites and setup

Labs 1, 4, and 5 run on Python 3.10+ with no third-party packages (Lab 4 additionally requires `pip install sympy`). Labs 2, 3, and 6 provide PyTorch 2.2+ scripts (`pip install torch`) plus runnable NumPy or pure-Python reference checks for the core math. Every script raises `AssertionError` on failure and prints the verified checkpoints.

| Lab | Course source | Core skill verified | Runtime | Estimated time |
|---|---|---|---|---|
| Lab 1 | Build LLM Ch. 1–2 | Byte-pair merges, encode/decode roundtrip, and `GPTDatasetV1` windows | Python stdlib | 25 min |
| Lab 2 | Build LLM Ch. 3–4 | Causal multi-head attention, GPT parameter count, and KV-cache equivalence | NumPy + PyTorch | 35 min |
| Lab 3 | Build LLM Ch. 5; Reasoning Ch. 4 | Warmup + cosine LR schedule, temperature/top-$p$ sampling, and pretraining step | NumPy + PyTorch | 30 min |
| Lab 4 | Reasoning Ch. 3 | Deterministic SymPy `\boxed{...}` equivalence and MATH-500 grading harness | Python + SymPy | 30 min |
| Lab 5 | Reasoning Ch. 4–5 | Self-consistency voting, log-prob scoring, and self-refinement loop | Python stdlib | 25 min |
| Lab 6 | Reasoning Ch. 6–8 | GRPO advantages, clipped ratio, KL estimator, format reward, and distillation loss | NumPy + PyTorch | 35 min |

> [!tip] How to run each lab
> Copy one block into a fresh file, run it, and compare printed checkpoints with the expected values below the block. The PyTorch blocks can be skipped if no GPU or Torch installation is available; the mathematical reference checks in the same lab still run under NumPy.

## Lab 1 (Build LLM Ch. 1–2): Byte-pair encoding and sliding-window `GPTDatasetV1`

**Prerequisites:** Python 3.10+ standard library; Build LLM Chapters 1–2 and BPE reading (Sennrich et al., 2015).

Byte-pair encoding starts from raw UTF-8 bytes and repeatedly merges the most frequent adjacent symbol pair, building a vocabulary of subword tokens that balances sequence length against vocabulary size [3]. Training examples for a causal language model are then formed as overlapping input–target windows where the target is the input shifted left by one token. This lab learns a small BPE vocabulary on a toy corpus, checks the roundtrip and merge determinism, and verifies the exact shapes and offsets of `GPTDatasetV1`.

```python
from collections import Counter

corpus = (
    "low lower lowest newer newest new low lower lowest newer newest new "
    "the quick brown fox jumps over the lazy dog "
    "the lower the newer the slower the faster"
)

def train_bpe(text, num_merges):
    ids = list(text.encode("utf-8"))
    merges = []
    vocab_extra = []
    for _ in range(num_merges):
        pairs = Counter(zip(ids, ids[1:]))
        if not pairs:
            break
        # Deterministic tie-break: highest count, then lexicographically smallest pair
        best, count = max(pairs.items(), key=lambda kv: (kv[1], -kv[0][0], -kv[0][1]))
        if count < 2:
            break
        a, b = best
        new_id = 256 + len(vocab_extra)
        vocab_extra.append((a, b))
        merges.append((a, b, new_id))
        merged, i = [], 0
        while i < len(ids):
            if i + 1 < len(ids) and ids[i] == a and ids[i + 1] == b:
                merged.append(new_id)
                i += 2
            else:
                merged.append(ids[i])
                i += 1
        ids = merged
    return merges, vocab_extra

def encode(text, merges):
    ids = list(text.encode("utf-8"))
    for a, b, new_id in merges:
        out, i = [], 0
        while i < len(ids):
            if i + 1 < len(ids) and ids[i] == a and ids[i + 1] == b:
                out.append(new_id)
                i += 2
            else:
                out.append(ids[i])
                i += 1
        ids = out
    return ids

def decode(ids, merges):
    table = {new_id: (a, b) for a, b, new_id in merges}
    def expand(token):
        if token < 256:
            return bytes([token])
        a, b = table[token]
        return expand(a) + expand(b)
    return b"".join(expand(t) for t in ids).decode("utf-8")

def build_vocab(corpus_text):
    return sorted(set(corpus_text.encode("utf-8")))

class GPTDatasetV1:
    """Sliding-window next-token dataset: input = tokens[i:i+max_len], target = tokens[i+1:i+max_len+1]."""
    def __init__(self, token_ids, max_length, stride):
        self.inputs, self.targets = [], []
        for start in range(0, len(token_ids) - max_length, stride):
            self.inputs.append(token_ids[start:start + max_length])
            self.targets.append(token_ids[start + 1:start + max_length + 1])
    def __len__(self):
        return len(self.inputs)

merges, extra = train_bpe(corpus, num_merges=20)
ids = encode(corpus, merges)
assert decode(ids, merges) == corpus
raw_len = len(corpus.encode("utf-8"))
assert len(ids) < raw_len
# Determinism: training twice yields identical merges
merges2, _ = train_bpe(corpus, num_merges=20)
assert merges == merges2

# Token vocabulary check: unknown text still round-trips through byte fallback
probe = "lower fox"
assert decode(encode(probe, merges), merges) == probe

dataset = GPTDatasetV1(ids, max_length=16, stride=8)
assert len(dataset) == len(range(0, len(ids) - 16, 8))
for i in range(len(dataset)):
    inp, tgt = dataset.inputs[i], dataset.targets[i]
    assert len(inp) == len(tgt) == 16
    assert tgt[:-1] == inp[1:]
assert dataset.inputs[0] == ids[0:16]
assert dataset.inputs[1][0] == ids[8]  # stride overlap confirmed

print("corpus bytes:", raw_len, "-> bpe tokens:", len(ids))
print("num merges learned:", len(merges))
print("first 5 merges (a, b, new_id):", merges[:5])
print("vocab size:", 256 + len(extra))
print("dataset length (max_len=16, stride=8):", len(dataset))
print("sample input ids:", dataset.inputs[0][:8])
```

Expected verification output: the encoded token count is strictly smaller than the UTF-8 byte count (`~131 -> ~70` depending on vocabulary), 20 merges are learned (the first merge typically combines the byte pair `b'e', b'r'` or `b'th'` depending on counts), both training runs return identical merge lists, every dataset item has 16 input tokens and 16 targets shifted by exactly one position, and consecutive windows overlap by 8 tokens because of the stride.

> [!question]- Think first: Why does BPE encoding apply the learned merges in training order rather than repeatedly merging the currently most frequent pair in the new text?
> **Solution:** The learned merge list defines a fixed vocabulary and tokenization order; applying the highest-priority merge first mirrors training and guarantees deterministic token IDs for the same string. Greedy re-counting at inference would invent unseen merges and produce IDs outside the vocabulary.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — special tokens and vocabulary compaction
> **Answer:** Reserve IDs below 256 for special tokens such as `<|endoftext|>` by offsetting byte IDs by `len(special_tokens)`, exclude positions crossing a document boundary from pair counts during BPE training, and assert that `decode(encode(special + text))` round-trips and that no merge ever spans the boundary.
>
> **Why:** Document boundaries must not influence merges, and reserving control IDs prevents byte sequences from colliding with special-token IDs. Compaction shrinks the vocabulary but changes token IDs, so saved checkpoints must be re-indexed alongside the new merges.

## Lab 2 (Build LLM Ch. 3–4): Causal multi-head attention, GPT parameter count, and KV-cache benchmark

**Prerequisites:** Python 3.10+ with NumPy and PyTorch 2.2+; Build LLM Chapters 3–4 and causal attention reading (Vaswani et al., 2017).

Scaled dot-product self-attention computes $\operatorname{softmax}(QK^\top/\sqrt{d_k} + M)V$ where the causal mask $M_{ij}=0$ for $j\le i$ and $-\infty$ for $j>i$ prevents any token from seeing the future [4]. Multi-head attention splits the model dimension into parallel heads, and KV caching stores past keys and values so each autoregressive decode step computes attention only for the new token instead of recomputing the full prefix. This lab first verifies the causal property and GPT parameter formula in NumPy, then runs an end-to-end PyTorch attention/GPT equivalence and latency benchmark.

```python
import numpy as np

def causal_attention(Q, K, V, d_k):
    scores = Q @ K.T / np.sqrt(d_k)
    L = Q.shape[0]
    mask = np.triu(np.ones((L, L), dtype=bool), k=1)
    scores = np.where(mask, -1e9, scores)
    scores = scores - scores.max(axis=1, keepdims=True)
    probs = np.exp(scores)
    probs = probs / probs.sum(axis=1, keepdims=True)
    return probs @ V, probs

rng = np.random.default_rng(0)
L, d = 6, 8
Q, K, V = rng.standard_normal((L, d)), rng.standard_normal((L, d)), rng.standard_normal((L, d))
out, probs = causal_attention(Q, K, V, d)
# Row 0 attends only to itself; row i has zero mass on future positions
assert np.allclose(probs[0, 1:], 0.0)
assert np.allclose(np.triu(probs, k=1), 0.0)
assert np.allclose(probs.sum(axis=1), 1.0)
# Changing a future token's value must not affect earlier outputs
V2 = V.copy(); V2[5] += 100.0
out2, _ = causal_attention(Q, K, V2, d)
assert np.allclose(out[:5], out2[:5])

# GPT parameter formula (bias-free linear layers, tied/untied output head)
def gpt_params(vocab, ctx, d_model, n_layers, n_heads, d_ff, tie_embeddings=False, bias=False):
    head_dim = d_model // n_heads
    emb = vocab * d_model + ctx * d_model
    attn = n_layers * (d_model * 3 * d_model + d_model * d_model)  # QKV + out proj
    mlp = n_layers * 2 * (d_model * d_ff)  # up and down (note: GLU adds a third matrix)
    norms = n_layers * 2 * d_model + d_model
    head = 0 if tie_embeddings else vocab * d_model
    extra_bias = (n_layers * (4 * d_model + d_ff) + d_model) if bias else 0
    return emb + attn + mlp + norms + head + extra_bias

small = gpt_params(vocab=50257, ctx=1024, d_model=768, n_layers=12, n_heads=12, d_ff=3072, tie_embeddings=True)
# GPT-2 124M style count is approximately 124M with tied embeddings (no output-head bias)
assert 115_000_000 < small < 135_000_000, small
lora_params = lambda r, d_in, d_out: r * (d_in + d_out)
assert lora_params(8, 768, 768) == 12288
print("causal mask and future-token invariance: OK")
print("attention probability row sums:", np.round(probs.sum(axis=1), 6))
print("GPT-2 124M-style parameter count:", f"{small/1e6:.1f}M")
print("LoRA params per 768x768 matrix at r=8:", lora_params(8, 768, 768))
```

Expected verification output: the causal mask checks pass, attention probability rows sum to `1.0`, the GPT-style parameter count prints roughly `124M` (about `123.7M` with tied embeddings and no biases), and LoRA rank-8 parameters per `768 x 768` matrix print `12288`.

The PyTorch block implements a compact GPT with an optional incremental KV cache, asserts that cached decoding matches full forward logits, counts parameters, and benchmarks the two decode paths.

```python
import math, time
import torch
import torch.nn as nn
import torch.nn.functional as F

torch.manual_seed(0)

class MultiHeadAttention(nn.Module):
    def __init__(self, d_in, d_out, context_length, num_heads, dropout=0.0):
        super().__init__()
        assert d_out % num_heads == 0
        self.d_out, self.num_heads = d_out, num_heads
        self.head_dim = d_out // num_heads
        self.W_query = nn.Linear(d_in, d_out, bias=False)
        self.W_key = nn.Linear(d_in, d_out, bias=False)
        self.W_value = nn.Linear(d_in, d_out, bias=False)
        self.out_proj = nn.Linear(d_out, d_out, bias=False)
        self.dropout = nn.Dropout(dropout)
        self.register_buffer("mask", torch.triu(torch.ones(context_length, context_length), diagonal=1).bool())

    def forward(self, x, kv_cache=None):
        B, T, _ = x.shape
        q = self.W_query(x).view(B, T, self.num_heads, self.head_dim).transpose(1, 2)
        k = self.W_key(x).view(B, T, self.num_heads, self.head_dim).transpose(1, 2)
        v = self.W_value(x).view(B, T, self.num_heads, self.head_dim).transpose(1, 2)
        past_len = 0
        if kv_cache is not None:
            if kv_cache["k"] is not None:
                past_len = kv_cache["k"].shape[2]
                k = torch.cat([kv_cache["k"], k], dim=2)
                v = torch.cat([kv_cache["v"], v], dim=2)
            kv_cache["k"], kv_cache["v"] = k, v
        attn_scores = q @ k.transpose(-2, -1) / math.sqrt(self.head_dim)
        q_pos = torch.arange(past_len, past_len + T)[:, None]
        k_pos = torch.arange(k.shape[2])[None, :]
        causal = k_pos > q_pos
        attn_scores = attn_scores.masked_fill(causal[None, None], float("-inf"))
        attn = self.dropout(F.softmax(attn_scores, dim=-1))
        out = (attn @ v).transpose(1, 2).contiguous().view(B, T, self.d_out)
        return self.out_proj(out)

class TransformerBlock(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.att = MultiHeadAttention(cfg["emb_dim"], cfg["emb_dim"], cfg["context_length"], cfg["n_heads"])
        self.ln1 = nn.LayerNorm(cfg["emb_dim"])
        self.ln2 = nn.LayerNorm(cfg["emb_dim"])
        self.ff = nn.Sequential(
            nn.Linear(cfg["emb_dim"], 4 * cfg["emb_dim"]), nn.GELU(),
            nn.Linear(4 * cfg["emb_dim"], cfg["emb_dim"]),
        )

    def forward(self, x, kv_cache=None):
        x = x + self.att(self.ln1(x), kv_cache=kv_cache)
        x = x + self.ff(self.ln2(x))
        return x

class GPTModel(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.cfg = cfg
        self.tok_emb = nn.Embedding(cfg["vocab_size"], cfg["emb_dim"])
        self.pos_emb = nn.Embedding(cfg["context_length"], cfg["emb_dim"])
        self.drop = nn.Dropout(cfg["drop_rate"])
        self.blocks = nn.Sequential(*[TransformerBlock(cfg) for _ in range(cfg["n_layers"])])
        self.ln_f = nn.LayerNorm(cfg["emb_dim"])
        self.out_head = nn.Linear(cfg["emb_dim"], cfg["vocab_size"], bias=False)

    def forward(self, idx, kv_caches=None):
        B, T = idx.shape
        if kv_caches is None or kv_caches[0]["k"] is None:
            past = 0
        else:
            past = kv_caches[0]["k"].shape[2]
        pos = torch.arange(past, past + T, device=idx.device)
        x = self.drop(self.tok_emb(idx) + self.pos_emb(pos))
        for i, block in enumerate(self.blocks):
            cache = None if kv_caches is None else kv_caches[i]
            x = block(x, kv_cache=cache)
        return self.out_head(self.ln_f(x))

cfg = {"vocab_size": 100, "context_length": 32, "emb_dim": 64, "n_layers": 2,
       "n_heads": 4, "drop_rate": 0.0}
model = GPTModel(cfg).eval()
n_params = sum(p.numel() for p in model.parameters())
print("model parameter count:", n_params)

prefix = torch.randint(0, cfg["vocab_size"], (1, 10))
with torch.no_grad():
    full_logits = model(prefix)
    step_logits = []
    caches = [{"k": None, "v": None} for _ in range(cfg["n_layers"])]
    for t in range(prefix.shape[1]):
        tok = prefix[:, t:t + 1]
        lg = model(tok, kv_caches=caches)
        step_logits.append(lg)
    cached_prefix_logits = torch.cat(step_logits, dim=1)
    assert torch.allclose(full_logits, cached_prefix_logits, atol=1e-5)
    next_tok = torch.randint(0, cfg["vocab_size"], (1, 1))
    full_next = model(torch.cat([prefix, next_tok], dim=1))[:, -1]
    cached_next = model(next_tok, kv_caches=caches)[:, -1]
    assert torch.allclose(full_next, cached_next, atol=1e-5)

# Latency benchmark over 8 decode tokens
steps = 8
tokens = torch.randint(0, cfg["vocab_size"], (1, steps))
with torch.no_grad():
    t0 = time.perf_counter()
    seq = prefix
    for t in range(steps):
        seq = torch.cat([seq, tokens[:, t:t + 1]], dim=1)
        _ = model(seq)
    full_time = time.perf_counter() - t0
    caches = [{"k": None, "v": None} for _ in range(cfg["n_layers"])]
    for t in range(prefix.shape[1]):
        _ = model(prefix[:, t:t + 1], kv_caches=caches)
    t0 = time.perf_counter()
    for t in range(steps):
        _ = model(tokens[:, t:t + 1], kv_caches=caches)
    cache_time = time.perf_counter() - t0
print(f"full recompute {full_time*1000:.2f} ms vs cached {cache_time*1000:.2f} ms")
print("cached logits equal full logits: OK")
```

> [!warning] Production / technical rigor note
> The compact cache above stores a growing tensor per layer and allocates with `torch.cat` each step, which is pedagogically clear but memory-inefficient and fragmentation-prone; production servers pre-allocate paged KV blocks and use grouped-query attention to shrink the cache by the ratio of query heads to KV heads [6]. Latency numbers on CPU are illustrative only; the invariant assertion (`allclose` between cached and full logits) is the correctness contract.


Before reading the solution, commit to a prediction using the mechanism just covered.

> [!question]- Think first: During decode with a KV cache of length $p$ and one new token, what is the complexity of attention for that step versus recomputing the full sequence of length $L = p+1$?
> **Solution:** Cached single-token attention computes one query against $p+1$ keys/values in $O(p\,d)$ time and reads $O(p\,d)$ cached memory, whereas full recomputation costs $O(L^2 d)$ attention work plus a full forward pass over all $L$ tokens. The cache turns quadratic per-token cost into linear cost dominated by memory bandwidth.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — add grouped-query attention (GQA)
> **Answer:** Give `MultiHeadAttention` separate `n_kv_heads` with `n_kv_heads | n_heads`; project keys and values to `n_kv_heads * head_dim`, then repeat them `n_heads // n_kv_heads` times along the head axis before computing scores. Assert logits match standard MHA when `n_kv_heads == n_heads` and that KV-cache bytes shrink by the group ratio.
>
> **Why:** GQA shares key/value projections across groups of query heads, reducing KV-cache capacity and decode bandwidth with minimal quality loss [6]; the repeat-interleave operation preserves exact arithmetic when the group size is one.

## Lab 3 (Build LLM Ch. 5; Reasoning Ch. 4): Warmup-plus-cosine pretraining and temperature/top-$p$ decoding

**Prerequisites:** Python 3.10+ with NumPy and PyTorch 2.2+; Build LLM Chapter 5 and decoding reading (Holtzman et al., 2019).

Language-model pretraining uses the next-token cross-entropy loss and an optimizer schedule that warms up the learning rate linearly and decays it with a cosine curve. At generation time, temperature rescales logits before softmax and top-$p$ (nucleus) sampling truncates the distribution to the smallest set of tokens whose cumulative probability reaches $p$, avoiding the degenerate tail of high-temperature sampling [5]. This lab verifies the schedule and sampler in NumPy and then runs a small PyTorch character-level pretraining loop.

```python
import math
import numpy as np

def lr_at(step, max_lr, warmup_steps, total_steps, min_lr=0.0):
    if step < warmup_steps:
        return max_lr * (step + 1) / warmup_steps
    progress = min((step - warmup_steps) / max(1, total_steps - warmup_steps), 1.0)
    return min_lr + 0.5 * (max_lr - min_lr) * (1.0 + math.cos(math.pi * progress))

assert lr_at(0, 1e-3, 10, 100) == 1e-4
assert abs(lr_at(9, 1e-3, 10, 100) - 1e-3) < 1e-12
assert abs(lr_at(100, 1e-3, 10, 100) - 0.0) < 1e-12
# Cosine midpoint should be about half max_lr
assert abs(lr_at(55, 1e-3, 10, 100) - 0.5e-3) < 2e-5

def softmax(logits, temperature=1.0):
    z = np.asarray(logits, dtype=float) / max(temperature, 1e-12)
    z = z - z.max()
    e = np.exp(z)
    return e / e.sum()

def top_p_filter(probs, top_p):
    order = np.argsort(probs)[::-1]
    kept, cumulative = [], 0.0
    for idx in order:
        kept.append(idx)
        cumulative += probs[idx]
        if cumulative >= top_p:
            break
    mask = np.zeros_like(probs, dtype=bool)
    mask[kept] = True
    out = np.where(mask, probs, 0.0)
    return out / out.sum()

logits = np.array([2.0, 1.0, 0.5, 0.1, -1.0, -3.0])
p_greedy = softmax(logits, temperature=1e-6)
assert np.argmax(p_greedy) == 0 and p_greedy[0] > 0.99
p_high = softmax(logits, temperature=2.0)
assert np.max(p_high) < np.max(softmax(logits, 1.0))
base = softmax(logits, 1.0)
nucleus = top_p_filter(base, 0.8)
assert abs(nucleus.sum() - 1.0) < 1e-12
assert np.sum(nucleus > 0) <= np.sum(base > 0)
assert nucleus[np.argmax(base)] > 0
rng = np.random.default_rng(0)
samples = rng.choice(len(logits), size=20000, p=nucleus)
assert set(samples.tolist()).issubset(set(np.where(nucleus > 0)[0].tolist()))
print("LR at steps 0/9/55/100:", [round(lr_at(s, 1e-3, 10, 100), 6) for s in (0, 9, 55, 100)])
print("greedy argmax:", int(np.argmax(p_greedy)))
print("base probs:", np.round(base, 4))
print("top-p=0.8 support:", np.where(nucleus > 0)[0].tolist())
```

Expected verification output: the learning rate rises linearly from `0.0001` at step 0 to `0.001` at step 9, falls to roughly `0.0005` near the cosine midpoint, and reaches `0.0` at the final step; greedy temperature puts over 99% mass on token 0; top-$p = 0.8$ leaves the top two or three tokens with renormalized mass summing to 1.

The PyTorch block trains a tiny causal Transformer on a repeated string, logging decreasing cross-entropy loss using the same warmup-plus-cosine schedule.

```python
import math, torch
import torch.nn as nn
import torch.nn.functional as F

torch.manual_seed(0)
text = "the quick brown fox jumps over the lazy dog " * 20
chars = sorted(set(text))
stoi = {c: i for i, c in enumerate(chars)}
data = torch.tensor([stoi[c] for c in text], dtype=torch.long)
block = 16

def batch(data, bs, block, generator):
    starts = torch.randint(0, len(data) - block - 1, (bs,), generator=generator)
    x = torch.stack([data[s:s + block] for s in starts])
    y = torch.stack([data[s + 1:s + block + 1] for s in starts])
    return x, y

class TinyLM(nn.Module):
    def __init__(self, vocab, d=32, nhead=2, layers=1):
        super().__init__()
        self.tok = nn.Embedding(vocab, d)
        self.pos = nn.Embedding(block, d)
        enc = nn.TransformerEncoderLayer(d, nhead, 64, dropout=0.0, batch_first=True)
        self.enc = nn.TransformerEncoder(enc, layers)
        self.head = nn.Linear(d, vocab)
    def forward(self, idx):
        pos = torch.arange(idx.shape[1])
        x = self.tok(idx) + self.pos(pos)
        mask = torch.triu(torch.ones(idx.shape[1], idx.shape[1]), diagonal=1).bool()
        h = self.enc(x, mask=mask)
        return self.head(h)

def get_lr(step, max_lr, warmup, total):
    if step < warmup:
        return max_lr * (step + 1) / warmup
    prog = min((step - warmup) / max(1, total - warmup), 1.0)
    return 0.5 * max_lr * (1 + math.cos(math.pi * prog))

model = TinyLM(len(chars))
opt = torch.optim.AdamW(model.parameters(), lr=0.0)
gen = torch.Generator().manual_seed(0)
losses = []
for step in range(120):
    lr = get_lr(step, 5e-3, 10, 120)
    for group in opt.param_groups:
        group["lr"] = lr
    xb, yb = batch(data, 32, block, gen)
    logits = model(xb)
    loss = F.cross_entropy(logits.reshape(-1, len(chars)), yb.reshape(-1))
    opt.zero_grad(); loss.backward(); opt.step()
    losses.append(float(loss))
assert losses[-1] < losses[0]
print(f"char LM train loss: {losses[0]:.3f} -> {losses[-1]:.3f}")
```

> [!question]- Think first: Why does top-$p$ sampling outperform top-$k$ across different model confidence regimes?
> **Solution:** Top-$k$ always keeps a fixed number of tokens, so when the model is confident it includes implausible tail tokens, and when uncertain it may cut off valid options. Top-$p$ adapts the candidate set size to the shape of the distribution, keeping few tokens for sharp distributions and many for flat ones [5].


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — repetition penalty and top-$k$ composition
> **Answer:** Before softmax, divide the logits of tokens already present in the generated context by a penalty $\theta>1$ (or subtract a constant), then apply top-$k$ truncation followed by top-$p$ truncation. Assert that a repeated token with initially highest logit becomes less likely and that probabilities still sum to one after both filters.
>
> **Why:** Repetition penalties break degenerate loops without permanently banning tokens, and composing top-$k$ then top-$p$ bounds both absolute candidate count and cumulative probability mass.

## Lab 4 (Reasoning Ch. 3): Deterministic SymPy `\boxed{...}` math verifier and MATH-500 harness

**Prerequisites:** Python 3.10+ with SymPy (`pip install sympy`); Build Reasoning Model Chapter 3 and MATH dataset conventions.

Reasoning models emit long chain-of-thought text and close with a final answer in a `\boxed{...}` expression. A deterministic verifier extracts the last balanced boxed expression, normalizes LaTeX and numeric formats, and uses symbolic simplification to check equivalence with the reference answer [10]. This turns free-form generation into a reward signal usable by evaluation harnesses and RLVR training. This lab implements the extractor, normalizer, symbolic equivalence check, and a small MATH-500-format grading harness.

```python
import re
from fractions import Fraction
import sympy as sp

def extract_boxed(text):
    """Extract the content of the last \\boxed{...}, supporting nested braces."""
    idx = text.rfind("\\boxed{")
    if idx == -1:
        return None
    i = idx + len("\\boxed{")
    depth = 1
    out = []
    while i < len(text) and depth > 0:
        ch = text[i]
        if ch == "{":
            depth += 1
            out.append(ch)
        elif ch == "}":
            depth -= 1
            if depth > 0:
                out.append(ch)
        else:
            out.append(ch)
        i += 1
    return "".join(out).strip() if depth == 0 else None

def normalize_answer(ans):
    ans = ans.strip().strip("$").strip()
    ans = ans.replace("\\left", "").replace("\\right", "")
    ans = ans.replace("\\,", "").replace("\\!", "")
    ans = ans.replace("\\dfrac", "\\frac").replace("\\tfrac", "\\frac")
    ans = ans.replace("\\cdot", "*").replace("\\times", "*")
    ans = re.sub(r"\\text\{([^}]*)\}", r"\1", ans)
    ans = ans.replace("\\%", "*1/100").replace("%", "*1/100")
    # Convert \frac{a}{b} (including nested simple braces) to ((a)/(b))
    for _ in range(3):
        ans = re.sub(r"\\frac\{([^{}]*)\}\{([^{}]*)\}", r"((\1)/(\2))", ans)
    ans = re.sub(r"\\sqrt\{([^{}]*)\}", r"sqrt(\1)", ans)
    ans = ans.replace("^", "**")
    ans = re.sub(r"(?<=\d),(?=\d{3}\b)", "", ans)  # thousands separators
    ans = re.sub(r"(\d)([a-zA-Z])", r"\1*\2", ans)
    ans = re.sub(r"(\d)(\()", r"\1*\2", ans)
    ans = re.sub(r"(\))(\()", r"\1*\2", ans)
    return ans.strip()

def to_sympy(ans):
    expr = normalize_answer(ans)
    # Plain fraction like 3/4 and decimal strings are both parsed by sympy
    return sp.sympify(expr, evaluate=True)

def is_equivalent(pred, gold):
    if pred is None:
        return False
    if normalize_answer(pred) == normalize_answer(gold):
        return True
    try:
        a, b = to_sympy(pred), to_sympy(gold)
    except (sp.SympifyError, TypeError, ValueError, ZeroDivisionError):
        return False
    try:
        if sp.simplify(a - b) == 0:
            return True
        # Numerical fallback for expressions with floats or radicals
        da, db = complex(a.evalf()), complex(b.evalf())
        return abs(da - db) < 1e-9 * max(1.0, abs(db))
    except Exception:
        return False

assert extract_boxed("so \\boxed{\\frac{1}{2}} done") == "\\frac{1}{2}"
assert extract_boxed("nested \\boxed{\\sqrt{2}} and final \\boxed{3}") == "3"
assert extract_boxed("\\boxed{\\frac{1}{1+\\frac{1}{2}}}") == "\\frac{1}{1+\\frac{1}{2}}"
assert extract_boxed("no answer") is None
assert is_equivalent("\\frac{1}{2}", "0.5")
assert is_equivalent("2x+2", "2(x+1)")
assert is_equivalent("\\frac{3}{4}", "75\\%")
assert is_equivalent("\\sqrt{16}", "4")
assert not is_equivalent("3", "4")
assert not is_equivalent(None, "4")

# Mini MATH-500-format harness (JSONL records with problem, answer, model_output)
samples = [
    {"answer": "\\frac{1}{2}", "output": "Compute... \\boxed{\\frac{1}{2}}"},
    {"answer": "5", "output": "Try again \\boxed{4} then \\boxed{5}"},
    {"answer": "2x+2", "output": "Factor \\boxed{2x+2}"},
    {"answer": "4", "output": "Nothing boxed here"},
    {"answer": "\\sqrt{2}", "output": "\\boxed{\\sqrt{2}}"},
    {"answer": "3", "output": "\\boxed{4}"},
]
correct = 0
for rec in samples:
    pred = extract_boxed(rec["output"])
    ok = is_equivalent(pred, rec["answer"])
    correct += int(ok)
accuracy = correct / len(samples)
assert abs(accuracy - 4 / 6) < 1e-12
print("extraction nested braces: OK")
print("equivalence checks: all passed")
print(f"mini MATH-500 harness accuracy: {correct}/{len(samples)} = {accuracy:.4f}")
```

Expected verification output: nested-brace extraction returns the full inner expression and the final boxed value in multi-box text, all equivalence assertions pass (`1/2 == 0.5`, `2x+2 == 2(x+1)`, `3/4 == 75%`, `sqrt(16) == 4`), and the mini harness prints accuracy `4/6 = 0.6667`.

> [!warning] Production / technical rigor note
> SymPy equivalence is exact for algebraic expressions but not for every notation a model can emit: subjects like matrices, intervals, piecewise definitions, and units need additional parsers, and `parse_latex` requires the `antlr4-python3-runtime` package. The harness must always grade the *last* boxed answer, cap extraction length, and run simplification under a timeout in production because pathological expressions can make symbolic simplification slow.


Before reading the solution, commit to a prediction using the mechanism just covered.

> [!question]- Think first: Why compare expressions via `simplify(a - b) == 0` instead of string equality after normalization?
> **Solution:** Mathematically equal answers can have different surface forms, such as `0.5` versus `\frac{1}{2}` or `2(x+1)` versus `2x+2`. String matching would falsely mark correct answers wrong and corrupt the reward signal. Symbolic difference simplification captures algebraic equivalence while the normalization handles formatting noise.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — add timeout-safe numeric equivalence and unit handling
> **Answer:** Wrap `sp.simplify` in a signal-based or process-based timeout, fall back to evaluating both expressions at five random rational points and checking agreement within `1e-9`, and strip common unit wrappers such as `\text{cm}` after comparing numeric magnitude. Re-run the assertions and confirm that a huge nested power expression cannot hang the harness.
>
> **Why:** Random-point numeric checking gives a fast necessary condition for algebraic identity and handles expressions SymPy cannot simplify quickly, while explicit timeout bounds keep malicious or degenerate outputs from stalling evaluation.

## Lab 5 (Reasoning Ch. 4–5): Self-consistency majority voting and log-probability self-refinement

**Prerequisites:** Python 3.10+ standard library; Build Reasoning Model Chapters 4–5 and self-consistency/self-refine papers.

Self-consistency samples multiple independent chain-of-thought paths at nonzero temperature and selects the most frequent final answer, which turns additional inference compute into accuracy [7]. Self-refinement instead generates an initial answer, scores it with a rule-based or log-probability confidence signal, and feeds critique back for iterative improvement [8]. This lab simulates a question with three candidate answers, verifies that majority voting exceeds single-sample accuracy when the correct answer is marginally more likely, and implements a weighted-vote plus self-refinement loop that never decreases the best observed score.

```python
import math
import random
from collections import Counter, defaultdict

def majority_vote(samples):
    """samples: list of (answer, sequence_logprob)"""
    counts = Counter(ans for ans, _ in samples)
    # tie-break by total log-probability of the tied answers
    totals = defaultdict(float)
    for ans, lp in samples:
        totals[ans] += lp
    return max(counts, key=lambda a: (counts[a], totals[a]))

rng = random.Random(0)
# Synthetic question: candidate answers A (correct, p=0.45), B (p=0.30), C (p=0.25)
true_answer = "A"
probs = {"A": 0.45, "B": 0.30, "C": 0.25}
answers = list(probs)
weights = [probs[a] for a in answers]
n_chains, n_trials = 9, 4000
single_correct = 0.0
majority_correct = 0
for _ in range(n_trials):
    sampled = rng.choices(answers, weights=weights, k=n_chains)
    single_correct += (sampled[0] == true_answer) / n_trials
    if Counter(sampled).most_common(1)[0][0] == true_answer:
        majority_correct += 1
majority_accuracy = majority_correct / n_trials
assert majority_accuracy > single_correct + 0.15, (single_correct, majority_accuracy)

# Log-probability weighted vote on a crafted tie
weighted_samples = [
    ("A", -0.4), ("A", -0.6), ("B", -0.1), ("B", -0.2), ("C", -2.0)
]
assert majority_vote(weighted_samples) == "B"  # counts tie A=2,B=2; logprob picks B
weighted_samples.append(("A", -0.1))
assert majority_vote(weighted_samples) == "A"

# Self-refinement loop: score candidate (answer, logprob) by rule-based + confidence
def score_response(answer, logprob, expected_steps):
    rule = 1.0 if answer == true_answer else 0.0
    confidence = math.exp(logprob)
    return 0.7 * rule + 0.3 * confidence

history = []
best = ("C", -3.0, -1.0)
for step in range(4):
    proposal = [("B", -0.5), ("A", -0.2), ("A", -0.15), ("C", -0.3)][step]
    s = score_response(proposal[0], proposal[1], expected_steps=3)
    if s > best[2]:
        best = (proposal[0], proposal[1], s)
    history.append(best[2])
assert history[-1] >= history[0]
assert best[0] == "A"
assert math.exp(-0.2) < 1.0

print(f"single-sample accuracy: {single_correct:.3f}")
print(f"self-consistency majority ({n_chains} chains): {majority_accuracy:.3f}")
print("weighted tie-break winner (first case): B")
print("self-refinement best score trajectory:", [round(h, 3) for h in history])
```

Expected verification output: single-sample accuracy is approximately `0.456` while 9-chain majority voting reaches roughly `0.61` (strictly more than `0.15` above single-sample), the crafted count tie is broken by total log-probability in favor of `B`, the final refinement selects answer `A`, and the best-score trajectory is non-decreasing.

> [!question]- Think first: When does self-consistency fail even with a perfect majority vote?
> **Solution:** When the model's incorrect reasoning paths share a systematic bias, the wrong answer can be the most consistent mode—for example, a flawed convention applied repeatedly. Majority voting amplifies whichever answer is most probable, not whichever is true, so temperature diversity and verifier-based selection are needed when errors are correlated.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — compute pass@1 versus cons@k and confidence calibration
> **Solution sketch:** Simulate `k` chains per question across many questions, record whether at least one chain is correct (`pass@k`) and whether the plurality answer is correct (`cons@k`), and bucket highest log-probability scores to measure selective accuracy. Assert that `cons@k` is not guaranteed to exceed `pass@k` (plurality can pick a wrong answer while another sample was right) and that higher-confidence buckets have higher accuracy.
>
> **Why:** `pass@k` measures coverage, while `cons@k` measures agreement-based selection; comparing them shows where additional sampling alone is insufficient and a verifier or reranker is required.

## Lab 6 (Reasoning Ch. 6–8): Pure PyTorch GRPO objective, clipping, KL, format reward, and reasoning distillation

**Prerequisites:** Python 3.10+ with NumPy and PyTorch 2.2+; Build Reasoning Model Chapters 6–8 and PPO/DeepSeekMath reading.

Group Relative Policy Optimization samples $G$ rollouts per prompt, computes group-normalized advantages $A_i = (r_i - \mu_r)/(\sigma_r + \epsilon)$, and updates the policy using the clipped surrogate objective with an optional KL penalty to a frozen reference model [9][11]. An explicit format reward can reward reasoning tags and a final boxed answer, and reasoning distillation instead trains a student on verified teacher traces with prompt tokens masked out of the loss. This lab verifies every term in a NumPy reference implementation, then runs the equivalent PyTorch loss functions with gradient checks.

```python
import numpy as np

def group_advantages(rewards, eps=1e-4):
    r = np.asarray(rewards, dtype=float)
    std = r.std()
    return (r - r.mean()) / (std + eps)

r = np.array([0.0, 0.0, 1.0, 1.0])
adv = group_advantages(r)
assert abs(adv.mean()) < 1e-9
assert adv.std() > 0
# All-equal rewards produce zero advantages (no learning signal)
assert np.allclose(group_advantages([1, 1, 1, 1]), 0.0)

def clipped_surrogate(advantages, logp_new, logp_old, eps=0.2):
    ratio = np.exp(logp_new - logp_old)
    unclipped = advantages * ratio
    clipped = advantages * np.clip(ratio, 1 - eps, 1 + eps)
    return -np.mean(np.minimum(unclipped, clipped)), ratio

# Positive advantage, ratio moves above 1+eps: objective capped at A*(1+eps)
loss, ratio = clipped_surrogate(np.array([2.0]), np.array([np.log(2.0)]), np.array([0.0]), eps=0.2)
assert abs(ratio[0] - 2.0) < 1e-12
assert abs(loss - (-2.0 * 1.2)) < 1e-12
# Negative advantage, ratio drops below 1-eps: pessimistic cap limits penalty
loss_neg, _ = clipped_surrogate(np.array([-2.0]), np.array([np.log(0.5)]), np.array([0.0]), eps=0.2)
assert abs(loss_neg - (-(-2.0) * 0.8)) < 1e-12

def kl_k3(logp, logp_ref):
    """DeepSeekMath / GRPO unbiased-ish KL estimator r - log r - 1, r = pi/pi_ref >= 0."""
    log_ratio = logp - logp_ref
    return np.exp(log_ratio) - log_ratio - 1.0

assert np.allclose(kl_k3(np.array([-1.0, -2.0]), np.array([-1.0, -2.0])), 0.0)
assert np.all(kl_k3(np.array([-1.0]), np.array([-2.0])) >= 0)
assert np.all(kl_k3(np.array([-2.0]), np.array([-1.0])) >= 0)

def format_reward(text):
    has_think = "<think" in text and "</think>" in text and text.index("<think") < text.index("</think>")
    has_box = "\\boxed{" in text
    return float(has_think and has_box)

assert format_reward("junk <think math </think> \\boxed{3}") == 1.0
assert format_reward("\\boxed{3}") == 0.0

# Distillation: masked cross-entropy on response tokens only
def masked_ce(logits, targets, response_mask):
    # logits: [T, V], targets: [T], mask: [T] bool on response positions
    logits_masked = logits[response_mask]
    targets_masked = targets[response_mask]
    m = logits_masked.max(axis=1, keepdims=True)
    logsumexp = m[:, 0] + np.log(np.exp(logits_masked - m).sum(axis=1))
    ce = logsumexp - logits_masked[np.arange(len(targets_masked)), targets_masked]
    return float(ce.mean())

logits = np.array([[0.1, 0.2], [0.5, -0.5], [-1.0, 1.0]])
targets = np.array([0, 0, 1])
mask = np.array([False, True, True])
loss_ce = masked_ce(logits, targets, mask)
assert loss_ce > 0
print("advantages:", np.round(adv, 4))
print("clipped loss positive-adv ratio=2:", loss)
print("clipped loss negative-adv ratio=0.5:", round(float(loss_neg), 4))
print("KL identical policies:", kl_k3(np.array([-1.0]), np.array([-1.0]))[0])
print("format reward checks: OK")
print("masked distillation CE:", round(loss_ce, 4))
```

Expected verification output: advantages have mean `0` and standard deviation `1`, all-equal rewards give zero advantages, ratio `2.0` with advantage `+2.0` produces loss `-2.4` (capped at `1 + eps = 1.2`), negative advantage at ratio `0.5` produces loss `1.6`, the KL estimator is `0.0` for identical policies and non-negative otherwise, format reward returns `1.0` only when both reasoning tags and a boxed answer appear, and masked distillation cross-entropy is positive.

The PyTorch block implements the same sequence-level GRPO loss with token log-probabilities, reference-model KL, and gradient flow, then verifies a student distillation step on a toy vocab.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

torch.manual_seed(0)

def sequence_logprobs(logits, targets, mask):
    log_probs = F.log_softmax(logits, dim=-1)
    token_lp = log_probs.gather(-1, targets.unsqueeze(-1)).squeeze(-1)
    return (token_lp * mask).sum(dim=-1) / mask.sum(dim=-1).clamp(min=1)

B, T, V = 4, 6, 11
logits_old = torch.randn(B, T, V, requires_grad=False)
logits_new = logits_old.detach().clone().requires_grad_(True)
logits_ref = logits_old.detach().clone()
targets = torch.randint(0, V, (B, T))
mask = torch.ones(B, T); mask[:, :2] = 0.0  # prompt tokens excluded

rewards = torch.tensor([0.0, 0.0, 1.0, 1.0])
adv = (rewards - rewards.mean()) / (rewards.std(unbiased=False) + 1e-4)
old_lp = sequence_logprobs(logits_old, targets, mask).detach()
new_lp = sequence_logprobs(logits_new, targets, mask)
ref_lp = sequence_logprobs(logits_ref, targets, mask).detach()

ratio = torch.exp(new_lp - old_lp)
eps = 0.2
pg_loss = -torch.min(adv * ratio, adv * torch.clamp(ratio, 1 - eps, 1 + eps)).mean()
log_ratio = new_lp - ref_lp
kl_penalty = (torch.exp(log_ratio) - log_ratio - 1).mean()
loss = pg_loss + 0.01 * kl_penalty
loss.backward()
assert logits_new.grad is not None
assert torch.isfinite(loss)
# Identical policy gives zero KL exactly
kl_zero = (torch.exp(old_lp - old_lp) - (old_lp - old_lp) - 1).mean()
assert abs(float(kl_zero)) < 1e-7

# Distillation: student logits imitate teacher hard token targets on response tokens only
student = nn.Linear(8, V)
teacher_tokens = torch.randint(0, V, (B, T))
student_logits = student(torch.randn(B, T, 8))
distill_loss = F.cross_entropy(student_logits.view(-1, V), teacher_tokens.view(-1), reduction="none")
distill_loss = (distill_loss.view(B, T) * mask).sum() / mask.sum()
assert distill_loss.item() > 0
print("GRPO pg_loss:", round(float(pg_loss), 4), "kl:", round(float(kl_penalty), 4))
print("distillation masked loss:", round(float(distill_loss), 4))
print("GRPO gradients finite: OK")
```

> [!warning] Production / technical rigor note
> The sequence-level GRPO formulation here assigns one scalar advantage to the entire completion and averages token log-probabilities; naive implementations omit prompt-token masking or divide by differing response lengths, which biases gradients toward short or long completions. Also verify the KL estimator convention: the $r - \log r - 1$ form with $r = \pi_\theta/\pi_\text{ref}$ is non-negative in expectation and commonly used in DeepSeekMath-style GRPO [11], whereas token-summed log-ratio penalties can be biased and length-sensitive as discussed in the source chapters.


Before reading the solution, commit to a prediction using the mechanism just covered.

> [!question]- Think first: Why does replacing all-zero group rewards with a small random tie-breaker not fix zero advantages?
> **Solution:** Group normalization subtracts the group mean, so any rewards that are identical across the group still yield exactly zero numerator and zero advantage regardless of their common value. A tie-breaker changes only the common value unless samples actually differ; the real fix is increasing rollout diversity/temperature, changing prompt difficulty, or filtering zero-variance groups.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — add the explicit format reward and length telemetry
> **Answer:** Compute `r_total = rlvr_reward + 0.1 * format_reward(text)` per rollout, log mean response length, mean advantage standard deviation, entropy, and zero-advantage fraction per step, and assert that format reward shifts advantage only toward well-formatted correct rollouts. Run a short synthetic batch and verify that the zero-advantage fraction matches the proportion of groups where every reward is equal.
>
> **Why:** Format shaping and telemetry make training failures, and reward hacking, visible; centering via group normalization ensures a constant reward shift cancels, so format bonuses influence the update only when they differentiate rollouts within the same group.

## Key takeaways

- BPE learns deterministic merges from UTF-8 bytes and guarantees exact decode roundtrips through byte fallback; `GPTDatasetV1` builds overlapping next-token windows shifted by one position.
- Causal attention masks future positions, making earlier outputs invariant to later tokens; KV caching preserves exact logits while reducing per-step decode attention from quadratic to linear in context length.
- Warmup-plus-cosine schedules stabilize early training and decay smoothly; temperature reshapes logits and top-$p$ truncates cumulative probability adaptively.
- A deterministic SymPy verifier extracts balanced `\boxed{...}` answers, normalizes LaTeX, and checks symbolic equivalence to turn math generation into a reliable reward.
- Self-consistency boosts accuracy when correct reasoning is the modal path, but fails under correlated errors; log-probability weighting and self-refinement use confidence signals without requiring a separate oracle.
- GRPO centers group rewards into advantages, pessimistically clips policy ratios, optionally bounds drift with a non-negative KL estimator to a reference model, and can shape reasoning format or distill verified traces with prompt-masked cross-entropy.

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch).* Manning Publications, ISBN 978-1-63343-716-6. Primary textbook for Labs 1–3: BPE, attention, GPT, pretraining, and decoding.

[2] Sebastian Raschka (2026). *Build a Reasoning Model (From Scratch).* Manning Publications, ISBN 978-1-63343-467-7. Primary textbook for Labs 1–6 reasoning workflows: verifiers, inference-time scaling, GRPO, and distillation.

[3] Rico Sennrich, Barry Haddow, Alexandra Birch (2015). *Neural Machine Translation of Rare Words with Subword Units.* arXiv:1508.07909. Introduces byte-pair encoding for subword tokenization implemented in Lab 1. https://arxiv.org/abs/1508.07909

[4] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, Illia Polosukhin (2017). *Attention Is All You Need.* arXiv:1706.03762. Introduces scaled dot-product multi-head attention and causal decoder masking verified in Lab 2. https://arxiv.org/abs/1706.03762

[5] Ari Holtzman, Jan Buys, Li Du, Maxwell Forbes, Yejin Choi (2019). *The Curious Case of Neural Text Degeneration.* arXiv:1904.09751. Introduces nucleus (top-$p$) sampling implemented in Lab 3. https://arxiv.org/abs/1904.09751

[6] Joshua Ainslie, James Lee-Thorp, Michiel de Jong, Yury Zemlyanskiy, Federico Lebrón, Sumit Sanghai (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. Introduces grouped-query attention referenced in the Lab 2 challenge and rigor note. https://arxiv.org/abs/2305.13245

[7] Xuezhi Wang, Jason Wei, Dale Schuurmans, Quoc Le, Ed Chi, Sharan Narang, Aakanksha Chowdhery, Denny Zhou (2022). *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. Introduces majority-voting over sampled reasoning paths verified in Lab 5. https://arxiv.org/abs/2203.11171

[8] Aman Madaan, Niket Tandon, Prakhar Gupta, Skyler Hallinan, Luyu Gao, Sarah Wiegreffe, Uri Alon, Nouha Dziri, Shrimai Prabhumoye, Yiming Yang, Shashank Gupta, Bodhisattwa Prasad Majumder, Katherine Hermann, Sean Welleck, Amir Yazdanbakhsh, Peter Clark (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* arXiv:2303.17651. Introduces iterative self-feedback refinement modeled in Lab 5. https://arxiv.org/abs/2303.17651

[9] John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, Oleg Klimov (2017). *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. Introduces the clipped policy-ratio surrogate objective verified in Lab 6. https://arxiv.org/abs/1707.06347

[10] Dan Hendrycks, Collin Burns, Saurav Kadavath, Akul Arora, Steven Basart, Eric Tang, Dawn Song, Jacob Steinhardt (2021). *Measuring Mathematical Problem Solving With the MATH Dataset.* arXiv:2103.03874. Source benchmark and answer-format conventions referenced by the MATH-500-style grading harness in Lab 4. https://arxiv.org/abs/2103.03874

[11] Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, Xiao Bi, Haowei Zhang, Mingchuan Zhang, Y. K. Li, Y. Wu, Daya Guo (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. Introduces GRPO and the $r - \log r - 1$ KL estimator implemented in Lab 6. https://arxiv.org/abs/2402.03300

[12] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, Weizhu Chen (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. Introduces low-rank adapters referenced in the Lab 2 parameter-accounting check. https://arxiv.org/abs/2106.09685

**Next chapter:** Continue to the companion [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM, Reasoning, and Systems Performance Cheat Sheet]] for condensed formulas on tokenization, attention/KV-cache sizing, decoding, verifiers, GRPO, agents, and performance engineering.
