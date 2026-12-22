---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 2"
  - "AI Engineering from Scratch, Phase 7 — Transformers, Attention, and Scaling"
  - "AI Engineering from Scratch, Phase 10 — LLMs from Scratch, Lessons 05, 14–21"
  - "Vaswani et al. (2017) — Attention Is All You Need"
  - "Hoffmann et al. (2022) — Training Compute-Optimal Large Language Models (Chinchilla)"
  - "Leviathan et al. (2023) — Fast Inference from Transformers via Speculative Decoding"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|Reinforcement Learning and Post-Training]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
tags:
  - ai
  - ai-engineering
  - transformers
  - attention
  - kv-cache
  - scaling-laws
  - moe
created: 2026-12-22
updated: 2026-12-22
---

# Transformers, Attention, and KV Cache

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#01 — Foundations and core models|01 — Foundations and core models]]

**In one sentence:** A transformer is a stack of attention-and-MLP blocks that lets every token exchange information with every other token in parallel, with position injected explicitly, and the KV cache, tiled attention kernels, and speculative decoding make autoregressive inference tractable at scale.

**If you remember only one thing:** Attention is a content-addressed lookup — `softmax(QKᵀ / sqrt(d_k))V` — and the entire scaling story of modern AI comes from making that one operation cheap enough, sparse enough, well-conditioned enough, and cache-friendly enough to stack hundreds of times.

## 1. Intuition and mental model

Before 2017, sequence models used recurrent networks: read tokens one at a time, compress everything seen into a hidden state, and decode outputs one by one. That is like answering questions about a 400-page book while only holding a one-paragraph summary, and it forces token `t` to wait for token `t-1` to finish — a serial chain of length `N` that wastes a GPU capable of thousands of parallel multiply-adds. **Attention** removes the recurrence: every token issues a query, compares it against every other token's key, and reads a weighted blend of their values, all in one batched matrix multiplication.

The lookup analogy is the right mental model. Each token plays three roles: a **query (`Q`)** describing what it is looking for (the reader's question), a **key (`K`)** describing what each token contains (the page index), and a **value (`V`)** carrying the actual information (the page content). The model compares `Q` against every `K` via a dot product, converts scores into weights with softmax, and takes a weighted sum of `V`. The weights are learned from content, not hand-coded, which is why the same block generalizes to text, images, audio, and more.

The trade is explicit. A full attention layer computes all query–key pairs at once, giving dependency depth `O(log N)` for a tree reduction instead of the RNN's `O(N)`, but it materializes an `N × N` score matrix and costs `O(N^2)` memory and compute. Position must be injected explicitly because self-attention is permutation-equivariant: shuffle the rows of `X` and the output rows shuffle identically.

```mermaid
flowchart LR
    X["X (N x d_model)"] --> QKV["Project to Q, K, V (N x d_model)"]
    QKV --> SPLIT["Split into heads (n_heads x N x d_head)"]
    SPLIT --> ATT["Per-head scaled dot-product attention"]
    ATT --> CONCAT["Concatenate heads (N x d_model)"]
    CONCAT --> OUT["Output projection Wo (N x d_model)"]
```

## 2. Internal mechanics (deep dive)

### 2.1 Why transformers replaced recurrence and seq2seq

An RNN computes `h_t = f(h_{t-1}, x_t)`, so dependency depth is `O(N)`. Three failures matter: sequential compute blocks training parallelism; vanishing gradients squeeze long-range information through many nonlinearities (for example, repeated multiplication by a recurrent weight around `0.9` decays signals geometrically); and a fixed-width sequence-to-sequence encoder compresses a whole source sentence into one vector that forgets early tokens as length grows. In a simulated copy task where the encoder decays its context vector at rate `0.85` per step, copy accuracy drops as sequence length grows.

A full attention layer computes every query–key pair at once. Both the RNN and the attention reduction perform `N` additions, but on a parallel machine wall-clock is bounded by the longest chain of dependent operations: the RNN's `N`-step chain serializes the work while attention's tree/prefix-scan graph exposes independent work. The prefix-sum example shows the gap: a serial scan has depth `O(N)` while a Hillis-Steele parallel scan has depth `O(log N)`.

**Attention over encoder states (pre-transformer seq2seq).** Attention first appeared as a bridge between encoder and decoder. The context vector is a weighted sum of encoder hidden states `h_i` with weights from a score function:

- **Luong dot attention:** `score(s_t, h_i) = dot(s_t, h_i)`, softmax over scores, weighted sum of encoder states.
- **Bahdanau additive attention:** `score(s_t, h_i) = v_a^T tanh(W_a s_t + U_a h_i)`, with learned projections and a learned scoring vector.

Each returns the context vector plus attention weights, so you can inspect which encoder positions the decoder focused on. Attention removes the fixed-vector bottleneck by letting the decoder read every encoder state at each step.

```mermaid
flowchart LR
    TOK["Source tokens"] --> ENC["Encoder hidden states h1..hn"]
    TS["Decoder state s_t"] --> SCORE["Score each h_i (dot or additive)"]
    ENC --> SCORE
    SCORE --> SM["Softmax weights alpha_i"]
    SM --> CTX["Context vector = sum alpha_i * h_i"]
    ENC --> CTX
    CTX --> DEC["Decoder step and next token"]
    TS --> DEC
```

| Architecture choice | Strength | Where it still wins |
|---|---|---|
| RNN / LSTM / GRU | Constant memory per step | Streaming, tiny edge models, low-FLOP control |
| State-space model (Mamba, RWKV) | Linear-time recurrent scan, parallel training | Very long sequences and hybrid SSM-transformer stacks |
| Transformer with dense attention | Maximum expressivity, mature kernels | Training and batched inference up to ~128K context |

**Bad:** "Transformers are faster because they have more layers." Depth is not the reason; parallel dependency depth per token and batched matmuls are.

**Good:** "A recurrent layer has serial depth `N`; attention has depth `O(log N)` and turns the sequence into one batched `Q Kᵀ` matmul, trading time for `O(N^2)` memory."

> [!question]- Think first: Why does dependency depth rather than operation count decide GPU wall-clock time for recurrence versus attention?
> **Solution:** Both the RNN and the attention reduction perform `N` additions. On a parallel machine the runtime is bounded by the longest chain of dependent operations, so the RNN's `N`-step chain serializes the work while attention's tree/scan graph exposes independent work that the hardware executes together.

### 2.2 Scaled dot-product self-attention

Each input row `x_i` is projected into query, key, and value roles. Scores are dot products between every query and every key, scaled by `sqrt(d_k)` so logit variance stays controlled as dimension grows. Softmax turns each row into a probability distribution, and the output is the row's weighted average of value vectors.

```text
Q = X Wq,  K = X Wk,  V = X Wv
Scores = Q Kᵀ / sqrt(d_k)
Weights = softmax(Scores, axis=-1)
Output = Weights V
```

Without the `1 / sqrt(d_k)` scaling, high-dimensional dot products grow large (variance scales with `d_k`), softmax saturates into a near one-hot vector, and gradients vanish. Dividing by `sqrt(d_k)` matches the standard deviation, not the variance, of the dot product. Softmax must subtract the row maximum before exponentiating: `softmax(x - c) = softmax(x)` for any constant `c`, which keeps logits like `[100, 200, 300]` numerically finite.

```python
import numpy as np

def softmax(x):
    x = x - np.max(x, axis=-1, keepdims=True)
    e = np.exp(x)
    return e / np.sum(e, axis=-1, keepdims=True)

def scaled_dot_product_attention(Q, K, V):
    dk = Q.shape[-1]
    scores = Q @ K.T / np.sqrt(dk)
    weights = softmax(scores)
    return weights @ V, weights
```

At `d_k = 128`, removing the scaling makes logits roughly 11 times larger in standard deviation, rows become nearly one-hot, and the soft distribution loses its gradient toward other tokens. A causal (decoder) mask adds `0.0` for `j <= i` and `-inf` for `j > i` to raw scores before softmax, preventing any position from attending to future tokens.

### 2.3 Multi-head attention and attention variants

One head can only express one relation pattern; real data mixes syntax, coreference, position, and copying. **Multi-head attention (MHA)** projects `Q`, `K`, `V` into `n_heads` subspaces of width `d_head = d_model / n_heads`, runs attention independently in each, concatenates the head outputs back to `d_model`, and mixes them with an output projection `W_o`. Parameters stay roughly the same while the representation becomes multi-relational.

Production `d_head` is almost always 64 or 128: too small and heads fight the `sqrt(d_head)` scaling; too large and specialization disappears. For example, Llama 2-7B has `d_model = 4,096` across 32 heads, giving `d_head = 128`.

| Variant | Query heads | Key/value heads | Main effect |
|---|---|---|---|
| MHA | `N` | `N` | Maximum expressivity, largest KV cache |
| MQA | `N` | `1` | Smallest KV cache, some quality loss |
| GQA | `N` | `G < N` | Default for Llama 3, Qwen, Mistral; cache shrinks by `N/G` |
| MLA | `N` | low-rank latent | DeepSeek compression; extra compute for much smaller cache |

**Grouped-query attention (GQA)** keeps independent query heads while sharing each key/value head across a group of query heads. Each query head in a group reads the same shared K/V subspace, cutting stored keys/values and projection parameters without collapsing query specialization. Llama 3 8B uses 32 query heads with 8 KV heads, cutting the KV cache by 4×. **Multi-head latent attention (MLA)** goes further by projecting keys and values into a low-rank latent vector (DeepSeek-V3 uses `kv_lora_rank` 512 and `q_lora_rank` 1,536), trading extra projection compute for a much smaller cache.

> [!question]- Think first: Why does GQA repeat the key/value heads rather than the query heads when shrinking the cache?
> **Solution:** Query heads remain independent so each still forms its own search pattern. Key and value heads are shared across groups, so fewer K/V projections are stored and cached while each query head retains its own subspace. That saves KV-cache memory and K/V projection parameters without collapsing query specialization.

Dense attention is `O(N^2)` in both compute and score memory. Three families change the topology:

- **Sliding-window attention (SWA):** each query attends only to `[i - W, i]`. KV cache and compute drop toward `O(N W)`. Gemma 3 interleaves 5 SWA layers with 1 global layer so local efficiency keeps global retrieval.
- **Sparse/block attention:** local window plus strided or global tokens (Longformer, BigBird, OpenAI sparse transformer). **DeepSeek Native Sparse Attention (NSA)** runs three parallel branches — compressed coarse-grained tokens (`compress_mean`), top-k selected fine-grained blocks, and a sliding window — combined by a learned gate. Its sparse pattern is differentiable, so the model can be trained with it end to end while retaining the inference speedup; at 64K tokens attention can consume 70–80% of decode latency.
- **Differential attention:** compute two attention maps `A1` and `A2` and subtract `A1 - λ A2` to cancel the attention sink that dumps unneeded softmax mass on early tokens. Differential Attention V2 doubles query heads while keeping KV heads fixed and projects the extra dimension back down, matching baseline decode latency instead of trading speed for quality.

| Method | Compute | KV memory | Key failure mode |
|---|---|---|---|
| Full causal attention | `O(N^2)` | `O(N)` per layer | Memory and latency at long context |
| Sliding window | `O(N W)` | `O(W)` per layer | Misses far-away facts without global layers |
| Local + strided sparse | `O(N sqrt(N))` | Mixed | Kernel and mask complexity |
| Differential attention | `O(2 N^2)` | `O(2 N)` | Doubles cache cost |

**Bad:** Claim SWA is strictly better than full attention. Local-only stacks lose long-range retrieval unless global layers are interleaved.

**Good:** Use a 5:1 SWA-to-global mix above roughly 32K context, and keep full attention when retrieval quality is the priority.

### 2.4 Positional encoding: sinusoidal, RoPE, and ALiBi

Self-attention is permutation-equivariant, so position must be injected explicitly. Three schemes dominate the history:

- **Absolute sinusoidal:** fixed sine/cosine functions of position added to token embeddings before the first block.
- **RoPE (rotary position embedding):** rotate queries and keys by a position-dependent angle so the dot product depends only on relative distance. Rotation is orthogonal; rotating a query by `m` and a key by `n` equals a common rotation of a query rotated by `m - n`, so pairs with the same gap — `(3,5)`, `(7,9)`, `(100,102)`, `(1024,1026)` — produce identical dot products. A larger base (`10000`, `100000`, `1000000`) rotates more slowly and extends context before phase wrap.
- **ALiBi:** add a head-specific linear distance penalty directly to attention scores (with per-head slopes), instead of modifying embeddings.

RoPE is the modern default because it encodes relative position inside the attention score with no architectural change and is what makes shared-cache inference (position tracked per sequence) tractable.

**Bad:** Apply attention directly on unordered embeddings and expect the model to infer word order from training data at small scale.

**Good:** Add RoPE to `Q` and `K` before scoring, or add sinusoidal embeddings before the first block, so order is an explicit signal.

### 2.5 The transformer block and the three model families

The 2017 block has six parts: token embedding plus position, self-attention, a position-wise feed-forward network, residual connections, layer normalization, and (for decoders) cross-attention. The modern block keeps the skeleton and swaps the parts: **RMSNorm** instead of LayerNorm, **SwiGLU** instead of a ReLU/GELU FFN, **RoPE** instead of sinusoidal encoding, **pre-norm** instead of post-norm, and often **GQA** instead of full MHA. Each decoder sublayer is wrapped as `x = add(x, sublayer(rms_norm(x)))`; the decoder block orders causal self-attention, cross-attention with `kv_source = enc_out`, then FFN.

Parameter accounting for one block is `4 d^2` for attention projections plus about `3 r d^2` for SwiGLU, where `r` is the FFN expansion ratio (GPT-2 used a 4× hidden width; modern models widen the FFN further). That arithmetic is why modern models push width into the FFN and move attention capacity into shared KV heads.

Six concrete changes turn GPT-2 into a modern open model: RMSNorm, RoPE, SwiGLU, GQA or MLA, Mixture of Experts in place of a dense MLP, and pre-norm retained. The three specializations of the same block cover the field:

| Family | Representative | Objective and mask | Strength |
|---|---|---|---|
| Encoder-only | BERT | Bidirectional, masked language modeling (15% positions; 80% `[MASK]`, 10% random, 10% unchanged; whole-word masking option) | Retrieval embeddings, classification, token labeling, cross-encoder rerankers |
| Decoder-only | GPT | Causal mask (`j <= i`), shifted next-token cross-entropy | Open-ended generation; one stack adapts to any task via prompting |
| Encoder-decoder | T5, BART | T5 span corruption with `<extra_id_N>` sentinels (15% mask rate, mean span 3.0); BART noise: token mask, token delete, text infill, sentence permute, document rotate | Translation, speech-to-text, structured extraction; beam search is standard |

In BERT training, special tokens are never prediction targets and unmasked positions use ignore index `-100` so loss is computed only where the original token is known. BERT replaces only 80% of selected tokens with `[MASK]` (with 10% random replacement and 10% unchanged) because `[MASK]` never appears at fine-tuning or inference time: training on `[MASK]` 100% of the time creates a train/inference distribution shift, while random replacement and unchanged tokens force contextual representations even when no mask marker is present. In GPT training, position `i`'s logits condition on `seq[:i+1]`, so its target is `seq[i+1]` — the defining shift-by-one signal.

### 2.6 Mixture of Experts (MoE)

A dense transformer pays for every parameter on every token. A **mixture-of-experts** layer replaces each FFN with `E` expert FFNs and a router that selects `k` experts per token. Total parameters scale with `E`; active compute scales with `k`.

The hard part is load balancing: if the router sends everything to one expert, the others never train. DeepSeek-V3's **auxiliary-loss-free** trick adds a per-expert bias to the router's selection score but leaves the gate weights computed from raw scores, decoupling load balancing from the model's prediction objective.

Examples make the memory-versus-compute split concrete:

- **Mixtral 8x7B:** stores **46.7B** total parameters across 8 experts with top-2 routing, but routes each token through only **2 active experts**, giving it the compute cost and speed of a **12.9B** dense model. At 16-bit precision all 46.7B parameters must stay resident: `46.7B × 2 bytes ≈ 93.4 GB` of weights even though only 12.9B execute per token.
- **DeepSeek-V3:** 671B total parameters, **37B active per forward pass** (an 18× sparsity ratio, active ≈ 5.5% of total). Its configuration: `hidden_size` 7168, 61 layers with the first 3 dense, `intermediate_size` 18432, `moe_intermediate_size` 2048, 128 attention heads, `kv_lora_rank` 512, `q_lora_rank` 1536, **256 experts with top-8 routing plus 1 shared expert**, vocab 129,280, max positions 163,840, and 1 multi-token prediction module.

**Training systems for MoE at scale.** DualPipe overlaps forward and backward compute with the expert all-to-all communication those chunks trigger; DualPipeV folds the bidirectional schedule into a V shape that runs on a single parameter copy. This matters at DeepSeek-V3 scale (2,048 H800 GPUs with experts spread across nodes), where cross-node all-to-all easily reaches a 1:1 compute-to-communication ratio. **Multi-Token Prediction (MTP)** predicts several future tokens through sequential depth modules sharing the embedding and output head; DeepSeek-V3 adds roughly 14B extra MTP parameters on the 671B backbone, denser training improves the backbone, and trained MTP heads can serve as speculative drafters with reported 80%+ acceptance.

The auxiliary-loss-free bias is added only to expert selection, never to the softmax gate weights: it exists to keep expert usage balanced, not to change what a token is allowed to express. Keeping selection and weighting separate lets the model route tokens evenly while preserving the raw score-based blend.

> [!warning] Technical rigor note: MoE names and footprints are snapshots
> "Mixtral 8x7B" names 8 expert modules of roughly 7B scale, not 56B parameters: the released model has 46.7B total (including attention and shared layers) and 12.9B active per token. VRAM figures (such as ~93.4 GB at 16-bit) count weights only; KV cache, activation buffers, and serving overhead add on top, and real deployments often quantize. DeepSeek-V3, Jamba, Gemma 3, and Llama 3 configurations are model-specific snapshots that illustrate design patterns rather than fixed rules.

### 2.7 Scaling laws and training compute economics

Three numbers summarize a model's scale: **parameters** (learning capacity proxy), **training tokens** (data seen proxy; 1 epoch over 1T tokens = 1T training tokens), and **FLOPs** (total training compute). Training compute is roughly:

```text
C ≈ 6 * N * D
```

for `N` non-embedding parameters and `D` training tokens. Hoffmann et al. (2022) fit `L(N, D) = A / N^alpha + B / D^beta + E` with `alpha ≈ 0.34`, `beta ≈ 0.28`, `E ≈ 1.69`, `A ≈ 406.4`, `B ≈ 410.7` and found the compute-optimal ratio near **20 tokens per parameter**. Earlier models were undertrained: GPT-3 (175B params, 300B tokens) and Gopher (280B params, 300B tokens) fell short, while Chinchilla (70B params, 1.4T tokens) outperformed much larger undertrained models.

Production models deliberately over-train past the Chinchilla ratio because inference cost scales with `N`: Llama 3 8B uses **15T tokens**, a ratio near **1,875**, so the smaller model is cheaper to serve forever. For a fixed compute budget, model size and training tokens should scale together; the over-training move trades extra pretraining FLOPs for cheaper lifetime inference.

**FLOPs vs FLOP/s (worked cost example).** **FLOPs** (plural) measures total work for a training run; **FLOP/s** (often written FLOPS) measures hardware speed. GPT-3-175B required roughly `3.14 × 10^23` FLOPs. One H100 NVL at 60 TFLOP/s peak performs `60e12 × 86,400 ≈ 5.18 × 10^18` FLOPs/day (quoted as about `5.2 × 10^18`). On **256 H100 NVL GPUs**, the aggregate peak is `256 × 5.18e18 ≈ 1.33 × 10^21` FLOPs/day, so ideal 100%-utilized training takes about 236 days. At realistic **70% utilization** and **$2 per H100-hour**, the cost is roughly:

```text
ideal_time = 3.14e23 / (256 * 60e12 * 86400) ≈ 236 days
cost = $2 * 256 GPUs * 24 h/day * 236 days / 0.7 ≈ $4.14 million
```

Memory back-of-the-envelope: a **7B-parameter** model stored in 16-bit precision (2 bytes per parameter) needs at least **14 GB** of GPU memory just for weights; actual inference memory is higher once KV cache, activations, and optimizer state (for training) are added.

> [!warning] Technical rigor note: scaling-law exponent fit discrepancy and dated cost snapshot
> The fitted exponents (`alpha ≈ 0.34`, `beta ≈ 0.28`) in the Chinchilla loss equation yield an optimum `D/N` above 20 at very large compute budgets when solved numerically, while the paper's direct frontier fits center near 20 tokens per parameter. Treat "~20 tokens/parameter" as the headline rule and verify against a numerical optimizer for a specific budget. The GPT-3 cost of `$4.14M` assumes 256 H100 NVL GPUs at 60 TFLOP/s peak, $2 per GPU-hour, and 70% utilization; it is an illustrative back-of-the-envelope, not a price quote. The `5.2 × 10^18` FLOPs/day figure is per GPU in the original example (`60e12 × 86,400`), so multiplying by 256 GPUs gives the aggregate; keep units explicit when repeating the arithmetic.

Two physical bottlenecks constrain further orders-of-magnitude scaling: **public human text** (dataset demand grows faster than new human-written web data; between 2023 and 2024, 45% of C4 became restricted via terms of service or crawl blocks, and synthetic content floods the web) and **electricity** (data centers consumed an estimated 1–2% of global electricity, with projections toward 4–20% by 2030). These projections are dated scenario estimates and should be re-verified against current sources.

Typical model geometry for reference:

| Model | Blocks | Model dim | Feedforward dim | Vocab size | Context length |
|---|---|---|---|---|---|
| Llama 2-7B | 32 | 4,096 | 11,008 | 32K | 4K |
| Llama 2-70B | 80 | 8,192 | 22,016 | 32K | 4K |
| Llama 3-70B | 80 | 8,192 | 28,672 | 128K | 128K |
| Llama 3-405B | 126 | 16,384 | 53,248 | 128K | 128K |

### 2.8 SSM and hybrid alternatives: Mamba, RWKV, Jamba

Because long-context attention is expensive, researchers built alternatives aimed at linear-time sequence scaling:

- **RWKV:** an RNN-like architecture that trains in parallel and removes the hard theoretical context limit, though practical long-context recall still requires careful evaluation.
- **State-space models (SSMs: S4, H3, Mamba):** compress history into a fixed-size state that evolves through learned linear dynamics `A`, input `B x_t`, and output `C h_t`. Inference needs only the previous state — constant memory and linear time with sequence length.
- **Hybrid Transformer–Mamba (Jamba):** interleaves transformer attention layers with Mamba and MoE layers. Jamba places 1 attention layer for every 7 Mamba layers, with MoE on every other block; the released model has 52B total / 12B active parameters. Only attention layers contribute KV cache, so at 256K context its GQA configuration brings attention KV cache down to about 4 GB, fitting alongside the weights on a single 80GB GPU. The 1:7 ratio is a quality-versus-memory tuning knob.

### 2.9 Prefill, decode, and KV-cache memory mechanics

Transformer inference splits into two phases with different bottlenecks:

- **Prefill (parallel, compute-bound):** processes all input prompt tokens in parallel and populates the KV cache.
- **Decode (sequential, memory-bandwidth-bound):** generates output tokens one at a time, reusing cached `K` and `V` vectors from earlier positions.

Without a cache, each new token recomputes keys and values for the entire prefix. With a **KV cache**, `K` and `V` for every past token are stored once per layer, and each new query attends to the cached entries. The query–key comparisons at step `t` still number `t`, so attention operations remain `O(N^2)` overall, but the expensive projections and hidden-state recomputation drop from `O(N^2)` to `O(N)`.

KV-cache memory per request is:

```text
KV_bytes = 2 (K and V) * N_tokens * n_layers * n_kv_heads * d_head * bytes_per_elem
```

For GPT-2 Small (12 layers, 12 heads, `d_head = 64`, FP32): `2 × 12 × 12 × 64 = 18,432` values per token, about 75 MB for a 1,024-token sequence — and past 10 GB per sequence for a Llama 3 405B-scale model. At 128K context on a dense 70B model with full MHA and no paging, the KV cache alone can exhaust an 80GB GPU before batch size exceeds one.

> [!warning] Technical rigor note: "quadratic KV cache" is a wording trap
> KV-cache **storage** grows linearly with context length per request (`O(N)` per layer), and attention **compute** grows quadratically (`O(N^2)`). What also grows quadratically is the *cumulative token resend cost* of a multi-turn stateless loop (`k × N × (N-1) / 2`), because every turn resends an ever-longer history. Do not describe KV-cache memory itself as quadratic; the three costs have different fixes (paging/quantization, sparse attention/GQA, and prefix caching respectively).

### 2.10 FlashAttention tiling

FlashAttention does not change the math. It tiles the attention computation so the `N × N` score matrix never has to be materialized in high-bandwidth memory (HBM); blocks of `Q`, `K`, and `V` are loaded into on-chip SRAM, and an **online softmax** keeps a running maximum `m` and running sum. When a new tile arrives, the accumulated sum and output are rescaled by `exp(old_max - new_max)` before adding the tile's exponentials. That algebraic correction reproduces the same normalized softmax result; only floating-point summation order differs.

```python
import numpy as np

def tiled_softmax_dot(q, Ks, Vs, tile=4):
    m = -np.inf
    l = 0.0
    acc = np.zeros_like(Vs[0])
    for start in range(0, len(Ks), tile):
        kb, vb = Ks[start:start + tile], Vs[start:start + tile]
        scores = kb @ q
        new_m = max(m, float(np.max(scores)))
        corr = np.exp(m - new_m) if m != -np.inf else 0.0
        exps = np.exp(scores - new_m)
        l = l * corr + float(np.sum(exps))
        acc = acc * corr + exps @ vb
        m = new_m
    return acc / l
```

Tiled outputs match standard attention to floating-point noise (for example, a `2.22e-16` maximum difference at `tile = 4`). FlashAttention's win is avoiding HBM materialization, not approximating the math; a genuine approximation would show a much larger, systematic error.

> [!question]- Think first: Why is tiled softmax with a running maximum exact rather than an approximation?
> **Solution:** Each new tile rescales the accumulated sum and output by `exp(old_max - new_max)` before adding the tile's exponentials. That algebraic correction reproduces the same final normalized sum as a single softmax over all scores; only floating-point summation order differs.

### 2.11 Speculative decoding fundamentals

Autoregressive decoding is serial, so a small **draft model** `p` proposes `N` tokens and the large **verifier** `q` scores all `N` positions in one parallel forward pass. Each draft token `x` is accepted with probability `min(1, q(x) / p(x))`. On the first rejection, the replacement token is sampled from the normalized residual distribution `(q - p)_+`; if all drafts are accepted, one bonus token is sampled from the verifier. The **Leviathan theorem** guarantees the resulting token distribution is identical to direct verifier sampling, so the speedup is not a quality trade.

```text
expected_tokens_per_verify(alpha, N) = (1 - alpha^(N+1)) / (1 - alpha)
```

With acceptance rate `alpha = 0.8` and `N = 4`, that is about **3.36 tokens per target forward pass**. The expected wall time per accepted token is approximately `(N * c + 1) / E[accepted]`, where `c` is the draft-to-verifier cost ratio; the optimal `N` depends on both `alpha` and `c`.

**Bad:** accept/reject by comparing single samples or by always taking the draft token; the output distribution drifts from the target model.

**Good:** use the `min(1, q/p)` rejection rule with residual sampling and validate distribution equivalence with a chi-square test on a large sample.

**Advanced variants:** EAGLE-1 and EAGLE-2 train the draft to predict the verifier's hidden states; **EAGLE-3** trains directly on token prediction and adds a training-time test loop that aligns training and inference behavior. **Tree drafting** builds a tree of candidate continuations and verifies it with a tree attention mask (`build_tree`, `tree_attention_mask`) instead of a single chain. DeepSeek-V3's trained **MTP** heads can be repurposed as speculative drafters with reported 80%+ acceptance. A bad draft lowers the acceptance rate and speedup, but it cannot change the output distribution — a very low `alpha` (for example 0.2) is a latency problem, not a correctness problem.

## 3. Cross-domain connections

| Related domain | Verified note | How it connects |
|---|---|---|
| Citrix / CitrixCloud | [[Citrix/CitrixCloud/03_Adaptive_Transport_EDT\|Adaptive Transport and EDT]] | Transport-layer latency optimization parallels the prefill/decode split: both target time-to-first-byte versus sustained throughput with different bottlenecks |
| DevOps / Terraform | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform\|AKS with Terraform]] | Self-hosted inference engines (vLLM, SGLang) and GPU node pools are orchestrated as Kubernetes workloads with the memory and scheduling constraints described here |
| Networking / HTTP | [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity\|HTTP Downloads, Ranges, and Integrity]] | Cached KV slices and prefix reuse resemble range requests: fetch only the missing segments instead of re-transferring the entire payload |
| Self-Hosting / Docker | [[Self-Hosting/03_Docker_Containers_and_Networking\|Docker Containers and Networking]] | Containerized inference stacks share host memory bandwidth, so decode-bound workloads compete with co-located services for the same HBM and CPU transport |

## 4. Common traps and troubleshooting

| Symptom | Likely root cause | Diagnostic signal | Fix |
|---|---|---|---|
| Training stalls with saturated attention weights | Missing or wrong `1 / sqrt(d_k)` scaling | Weights nearly one-hot; gradient norms collapse | Scale logits by `1 / sqrt(d_k)`; verify numerically stable softmax shifts rows by max |
| Failure to learn word order | Positional signal absent or wrong gap | Model confusion on permutations; identical hidden states for reordered tokens | Add RoPE to Q/K or sinusoidal/ALiBi signal |
| Long-context service collapses to batch size 1 | KV cache dominates GPU memory | Per-request KV bytes exceed free HBM near target context | Switch to GQA/MLA, add paged KV cache and prefix caching, or interleave SWA and global layers |
| Throughput oscillates during decode | Static batching or no paging | GPU idle while one request waits; fragmented cache | Continuous batching plus paged attention; measure tokens/s/user and memory bandwidth |
| Speculative decoding slower than baseline | Draft acceptance rate too low or draft too expensive | Low accepted-tokens-per-verify; `alpha` near 0.2 | Tune `N`, use a better draft (distilled, EAGLE-3, MTP), or disable speculation |
| MoE model OOMs despite low active parameters | All experts must be resident; KV cache and activations exceed budget | Memory profiler shows weight footprint near total parameter count | Quantize, use expert parallelism across nodes, or choose a smaller total model |
| Tiled attention output differs in tests | Comparing exact floats across summation orders | Max difference around `1e-16` to `1e-12`, no systematic bias | Compare with tolerance; confirm tiled output matches reference to floating-point noise |
| 128K-context benchmark ignores middle facts | Attention dilution / lost-in-the-middle, not a kernel bug | Recall drops for positions in the middle of long prompts | Retrieval and chunking, context compaction, or attention-sink-aware variants |

**Bad:** ship a long-context service on a dense 70B model with full MHA and no paging; the KV cache alone consumes the GPU before batch size reaches one at 128K.

**Good:** use GQA or MLA, a paged KV cache with prefix caching, and speculative decoding or sparse attention, and measure per-step memory bandwidth rather than FLOPs.

## 5. Expert judgment (when to use and when not to)

| Option | Cost | Latency | Complexity | Best fit |
|---|---|---|---|---|
| Full dense attention | High at long context | High at long context | Low | Training and batched inference up to ~128K when retrieval quality matters most |
| GQA / MLA | Medium | Medium | Medium | Default for production decoder models; large KV-cache savings |
| Sliding-window + global hybrid | Medium | Low for local layers | Medium | Very long context with mostly local dependencies; interleave global layers |
| Native sparse attention / differential attention | Medium | Lower decode cost | High | Long-context training with differentiable sparsity; sink suppression |
| Dense transformer | Low per-token sparsity | High prefill cost | Low | General-purpose workloads where MoE routing overhead is not justified |
| MoE | High memory footprint | Lower compute per token | High | High-capacity models where active FLOPs per token must stay low |
| SSM / hybrid (Mamba, Jamba) | Low KV for SSM layers | Linear scaling | Medium to high | Extremely long sequences and memory-constrained serving; keep some attention layers for exact recall |
| Speculative decoding | Extra draft compute | Faster when acceptance is high | Medium | Latency-sensitive decode with a cheap accurate draft |

**Use this when:** you are designing, sizing, or debugging any transformer training or inference system — attention variant, positional scheme, cache footprint, and scaling ratio are the primary levers.

**Choose an alternative when:** the deployment needs deterministic per-token memory and extreme context with mostly local recall (SSM/hybrid), or when attention quality on long-range retrieval is paramount (keep dense global attention in key layers).

**Anti-pattern to avoid:** treating any single knob (MoE, attention sparsity, speculative decoding, KV quantization) as a universal fix while leaving the other bottleneck unaddressed; benchmark the end-to-end effect.

## 6. Sources and evolution

- **Chip Huyen, *AI Engineering*, Chapter 2:** prefill versus decode phases, attention intuition, multi-head geometry (Llama 2-7B 4,096 dim across 32 heads), model geometry table, alternatives (RWKV, SSMs, Jamba), Mixtral 8x7B 46.7B total / 12.9B active, Chinchilla 70B/1.4T, GPT-3 FLOPs and `$4.14M` H100 cost example, FLOPs vs FLOP/s, and scaling bottlenecks.
- **AI Engineering from Scratch, Phase 7:** recurrence-versus-attention dependency depth, scaled dot-product attention, multi-head and GQA, positional encodings (sinusoidal/RoPE/ALiBi), modern block skeleton (RMSNorm, SwiGLU, pre-norm), BERT/GPT/T5/BART objectives, MoE routing and auxiliary-loss-free balancing, Chinchilla loss fit, SWA/sparse/differential attention, KV-cache mechanics, FlashAttention tiling, speculative decoding, and the trainable char-level GPT capstone.
- **AI Engineering from Scratch, Phase 10, Lessons 05 and 14–21:** distributed training parallelism, modern open-model six knobs, Llama 3 70B/405B geometry, attention variants (Differential Attention V2, Native Sparse Attention), multi-token prediction, DualPipe/DualPipeV schedules, DeepSeek-V3 configuration, and the Jamba hybrid configuration.
- **Vaswani et al. (2017), Hoffmann et al. (2022), Leviathan et al. (2023):** original transformer architecture, Chinchilla scaling laws, and lossless speculative sampling theorem.
- **Evolution:** the 2017 block moved from post-norm sinusoidal attention to pre-norm RMSNorm/SwiGLU/RoPE with GQA/MLA, then toward sparse/compressed attention, MoE backbones with MTP and overlapping pipeline schedules, and hybrid SSM stacks. Model-specific configurations and cost figures are dated snapshots; re-verify against current model cards and hardware prices.

## Active recall

**1. Why does removing the `1 / sqrt(d_k)` scaling break training, and what do you observe at `d_k = 128`?**

> [!info]- Solution
> **Answer:** The variance of a dot product of `d_k` unit-variance terms is proportional to `d_k`, so removing the scale grows logit standard deviation roughly `sqrt(128) ≈ 11×`. Softmax then saturates to near one-hot rows, gradients toward other tokens vanish or stall, and training becomes unstable. Dividing by `sqrt(d_k)` keeps logit variance roughly constant and gradients healthy.
>
> **Why:** Softmax is shift-invariant but not scale-invariant; the temperature effectively collapses when logits grow too large.

**2. A dense 70B model with full MHA at 128K context collapses to batch size 1. Which changes reduce KV memory most, and what does each trade away?**

> [!info]- Solution
> **Answer:** Switch to GQA or MLA, which shrink stored K/V projections by sharing KV heads or compressing into a low-rank latent; and replace most layers with sliding-window attention (as in a 5:1 SWA-to-global mix), which bounds per-layer cache to `O(W)`. GQA/MLA trades some per-head expressivity or adds projection compute; SWA trades long-range recall in local layers unless global layers are interleaved.
>
> **Why:** At long context the KV cache, not the weights, dominates memory, and both techniques attack that term directly while attention compute remains quadratic unless sparsity is added.

**3. Explain the speculative decoding acceptance rule and why the output still matches the target model exactly.**

> [!info]- Solution
> **Answer:** The draft `p` proposes `N` tokens; the verifier `q` scores them in one parallel pass; token `x` is accepted with probability `min(1, q(x)/p(x))`, and on rejection the replacement is drawn from normalized `(q - p)_+`; if all are accepted, one bonus token is sampled from `q`. The rejection cancels the draft's bias and the residual restores the verifier's excess mass, so the marginal token distribution is identical to sampling from `q`. Expected tokens per verify is `(1 - alpha^(N+1)) / (1 - alpha)`.
>
> **Why:** The acceptance probability and residual subtraction are an exact importance-sampling identity, so a weak draft only hurts speed, never correctness.

**4. Why did Llama 3 8B train on about 15T tokens (~1,875 tokens per parameter) instead of the Chinchilla-optimal ~20?**

> [!info]- Solution
> **Answer:** Inference cost scales with parameter count `N`, so for a given quality target an over-trained smaller model is cheaper to serve than a compute-optimal larger model. Once the smaller model reaches acceptable loss with more tokens, lifetime serving savings outweigh the extra pretraining FLOPs; current large models use far more than the Chinchilla ratio for the same reason.
>
> **Why:** Chinchilla minimizes training compute for a fixed model-data budget, not total lifetime (training plus inference) cost, and `C ≈ 6ND` makes training token count the controllable lever for a fixed serving footprint.
