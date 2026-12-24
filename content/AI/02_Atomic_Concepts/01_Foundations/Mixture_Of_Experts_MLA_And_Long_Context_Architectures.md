---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Fedus, Zoph, and Shazeer (2021) — Switch Transformers"
  - "Jiang et al. (2024) — Mixtral of Experts"
  - "DeepSeek-AI (2024) — DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model"
  - "DeepSeek-AI (2024) — DeepSeek-V3 Technical Report"
  - "Su et al. (2021) — RoFormer: Enhanced Transformer with Rotary Position Embedding"
  - "Peng et al. (2023) — YaRN: Efficient Context Window Extension of Large Language Models"
  - "Liu, Zaharia, and Abbeel (2023) — Ring Attention with Blockwise Transformers"
  - "Gu and Dao (2023) — Mamba: Linear-Time Sequence Modeling with Selective State Spaces"
  - "Grattafiori et al. (2024) — The Llama 3 Herd of Models"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Distributed_Training_3D_Parallelism_And_ZeRO_FSDP|Distributed Training, 3D Parallelism, and ZeRO/FSDP]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build an LLM from Scratch course]]"
tags:
  - ai
  - llm
  - mixture-of-experts
  - mla
  - rope
  - long-context
  - mamba
created: 2026-12-24
updated: 2026-12-24
---

# Mixture of Experts, MLA, and Long-Context Architectures

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: 01 — Foundations and core models

> [!abstract] Abstract
> Modern frontier language models decouple parameter count from per-token compute through sparse Mixture-of-Experts routing, shrink the attention KV cache through Multi-Head Latent Attention, and extend context windows through rotary position scaling and sequence-parallel attention. Switch Transformers route each token to a single expert with a capacity factor [1], Mixtral routes to top-2 of 8 experts [2], and DeepSeek-V3 adds fine-grained shared-plus-routed experts with auxiliary-loss-free bias balancing and Multi-Token Prediction [3]. DeepSeek-V2 compresses keys and values into a low-rank latent vector with a decoupled rotary key [4], while RoPE [5], YaRN [6], Ring Attention [7], selective state-space models such as Mamba [8], and staged long-context training in Llama 3 [9] complete the architecture toolbox.

**In one sentence:** Sparse MoE buys parameter capacity at constant FLOPs per token, MLA compresses the KV cache with a low-rank latent plus a decoupled rotary key, and RoPE scaling, Ring Attention, and selective state spaces extend how much context a model can process and train.

**If you remember only one thing:** For long-context and MoE efficiency, the three dominant cost bottlenecks are router load imbalance, KV-cache memory per token, and quadratic attention memory; each frontier architecture attacks one of those directly.

## 1. Intuition and formal definitions

A dense Transformer activates every parameter for every token, so compute and memory scale together. Three architectural ideas break that coupling. **Sparse MoE** replaces each dense feed-forward network (FFN) with $E$ expert FFNs and a router that activates only $k \ll E$ experts per token, so parameter count grows while per-token compute stays nearly constant. **Multi-Head Latent Attention (MLA)** compresses the per-token key and value states into a shared low-rank latent vector and stores only that latent in the KV cache, slashing inference memory. **Long-context techniques** extend the effective sequence length via positional interpolation (RoPE and YaRN), sequence sharding across devices (Ring Attention), or linear-time recurrences (Mamba).

```mermaid
flowchart TB
  T["Token hidden state h_t"] --> R["Router: top-k gating over E experts"]
  R --> E1["Expert 1 FFN"]
  R --> E2["Expert 2 FFN"]
  R --> E3["Expert k FFN"]
  E1 --> C["Weighted sum with gate probabilities"]
  E2 --> C
  E3 --> C
  T --> L["MLA: compress KV to latent c_t"]
  L --> K["Decompress K,V via up-projections"]
  T --> Q["Decoupled RoPE key k_t^R"]
  K --> A["Attention over long context"]
  Q --> A
```
*Figure 1: Sparse MoE routing and MLA latent KV compression operate in parallel inside a decoder block.*

### 1.1 Sparse Mixture of Experts

Given token representation $x \in \mathbb{R}^{d}$ and $E$ experts $\{ \text{FFN}_e \}_{e=1}^{E}$, a linear router computes logits $g(x) = W_g x$ and selects the top-$k$ experts. Switch Transformer uses $k = 1$ with softmax gate probability $p_e(x) = \text{softmax}(g(x))_e$ and output $y = \sum_{e \in \text{TopK}(g(x))} p_e(x)\, \text{FFN}_e(x)$ [1]. Two failure modes dominate training: tokens concentrate on a few experts (rich-get-richer), and uneven dispatch wastes capacity. Switch adds an auxiliary load-balancing loss:

$$
\mathcal{L}_{\text{aux}} = \alpha E \sum_{e=1}^{E} f_e P_e, \qquad f_e = \frac{1}{T}\sum_{t=1}^{T} \mathbb{1}[\arg\max g_t = e], \quad P_e = \frac{1}{T}\sum_{t=1}^{T} p_e(x_t),
$$

where $f_e$ is the fraction of tokens dispatched to expert $e$, $P_e$ is the mean router probability for expert $e$, and $\alpha$ is a small coefficient (typically $10^{-2}$). The loss is minimized when both routing and probability are uniform. A **capacity factor** $C > 1$ multiplies the average tokens per expert to define per-expert buffer size; tokens beyond capacity are dropped and pass through the residual connection unchanged, which bounds compute but loses information if routing is imbalanced.

**Mixtral 8x7B** uses top-2 routing over 8 experts per layer [2]: each token sums the outputs of two experts weighted by their renormalized softmax gates, so active parameters per token are roughly 13B from 47B total. **DeepSeek-V3** makes two important changes [3]: it splits experts into many fine-grained experts plus shared experts that are always active, and it replaces the auxiliary balancing loss with an **auxiliary-loss-free** strategy that maintains a per-expert bias $b_e$ and updates it each step by $\Delta b_e = \gamma \operatorname{sign}(\bar{c}_e)$ (plus for overloaded experts, minus for underloaded ones), where $\bar{c}_e$ is the average routing load and $\gamma$ is a small bias-learning rate. The bias affects only top-k selection, not the gate values, so it balances load without injecting gradients that distort language quality.

**Multi-Token Prediction (MTP)** in DeepSeek-V3 adds $D$ sequential prediction heads that predict tokens $t+1$ through $t+D$ at each position, sharing the embedding and output head and keeping a causal chain through hidden states [3]. The extra heads act as dense auxiliary training signals that improve sample efficiency, and at inference they can be discarded or used for speculative decoding.

### 1.2 Multi-Head Latent Attention and KV-cache math

Standard multi-head attention caches per token per layer a key and value vector for every head, totaling $2 n_h d_h$ values per token. MLA instead projects the hidden state $h_t \in \mathbb{R}^{d}$ into a low-rank KV latent [4]:

$$
c_t^{KV} = W^{DKV} h_t, \qquad k_t^{C} = W^{UK} c_t^{KV}, \qquad v_t^{C} = W^{UV} c_t^{KV},
$$

with $W^{DKV} \in \mathbb{R}^{d_c \times d}$, $c_t^{KV} \in \mathbb{R}^{d_c}$, and $d_c \ll n_h d_h$. Because RoPE must be applied to a positional key component and cannot commute with the up-projection, MLA uses a **decoupled RoPE key**:

$$
k_t^{R} = \operatorname{RoPE}(W^{KR} h_t), \qquad k_t = [k_t^{C};\, k_t^{R}], \qquad v_t = v_t^{C}.
$$

| Symbol | Meaning |
| --- | --- |
| $d$ | Model hidden dimension |
| $d_c$ | KV compression (latent) dimension, 512 in DeepSeek-V2 |
| $n_h$ | Number of attention heads |
| $d_h$ | Per-head dimension, 128 in DeepSeek-V2 |
| $d_h^{R}$ | Decoupled RoPE key dimension per head, 64 in DeepSeek-V2 |
| $W^{DKV}, W^{UK}, W^{UV}$ | Down-projection for KV and up-projections for content key and value |

The KV cache per token per layer shrinks from $2 n_h d_h$ (for example $2 \times 128 \times 128 = 32768$ values in a large configuration) to $d_c + d_h^{R}$ (for example $512 + 64 = 576$), a reduction factor of roughly $2 n_h d_h / (d_c + d_h^{R}) \approx 57\times$ [4]. During inference the up-projections $W^{UK}$ and $W^{UV}$ can be **absorbed** into the query and output projections, so the kernel never materializes full-sized keys and values from the latent; this is a matrix-identity optimization, not an approximation.

> [!question]- Think first: Why does MLA need a separate decoupled RoPE key instead of applying RoPE directly to the compressed latent $c_t^{KV}$?
> **Solution:** RoPE rotates dimensions in pairs as a function of position and must interact multiplicatively with the query at the same position. If RoPE were applied inside the latent before up-projection, the up-projection would mix rotated and unrotated coordinates and break the relative-position inner-product property. Keeping a small separate RoPE key per head preserves exact relative positioning while the large content key and value remain low-rank and absorbable.

### 1.3 Rotary position embeddings and YaRN scaling

RoPE encodes position by rotating query and key sub-vectors in two-dimensional planes [5]. For dimension pair $(2i, 2i+1)$ at position $m$ with base frequency $\theta_i = 10000^{-2i/d_h}$, the rotation is:

$$
\begin{pmatrix} q'_{2i} \\ q'_{2i+1} \end{pmatrix} = \begin{pmatrix} \cos m\theta_i & -\sin m\theta_i \\ \sin m\theta_i & \cos m\theta_i \end{pmatrix} \begin{pmatrix} q_{2i} \\ q_{2i+1} \end{pmatrix},
$$

and because rotations compose, the dot product between query at position $m$ and key at position $n$ depends only on $m - n$. The inner product is invariant in absolute position but sensitive to frequency: high-frequency dimensions capture local order, low-frequency dimensions capture long-range order.

**YaRN** extends the context window beyond the pretrained length by combining a piecewise frequency interpolation ramp (NTK-aware by wavelength: wavelengths shorter than the original context are not scaled, while longer wavelengths are interpolated by the extension factor $s = L_{\text{new}} / L_{\text{old}}$), a temperature scaling $\sqrt{1/t}$ on attention logits with $t = 0.1 \ln(s) + 1$, and a small amount of continued fine-tuning on long sequences [6]. Llama 3 instead scaled the RoPE base frequency from $10000$ to $500000$ and trained in stages from 8K to 128K tokens [9]. Both approaches trade positional resolution against extrapolation stability; discounting far positions too aggressively causes recency bias, while interpolating too little causes attention entropy collapse beyond the training length.

### 1.4 Ring Attention and sequence-parallel context

Attention memory grows as $O(L^2)$ in sequence length $L$, so long-context training shards the sequence dimension across $P$ devices. **Ring Attention** assigns each device a contiguous query block and circulates key-value blocks around a ring [7]. Each device computes blockwise FlashAttention between its local query block and the current KV block while simultaneously sending the KV block to the next device and receiving the next block, overlapping communication with computation. With enough blocks per device, the ring becomes communication-free; total compute per device is $O(L^2 / P)$ and the maximum supported context scales linearly with device count, limited only by the per-device block compute and the causal masking load balance.

### 1.5 Mamba selective state spaces

Transformers spend $O(L^2)$ compute and an $O(L)$ KV cache. **Mamba** is a selective state-space model that makes the recurrence parameters input-dependent [8]:

$$
h_t = A_t h_{t-1} + B_t x_t, \qquad y_t = C_t h_t,
$$

where $h_t \in \mathbb{R}^{N}$ is a per-channel hidden state, $A_t = \exp(\Delta_t A)$ is a discretized diagonal state transition, and $\Delta_t, B_t, C_t$ are linear functions of the input token $x_t$. Selectivity lets the model decide per token whether to remember, update, or ignore information, a capability fixed linear time-invariant SSMs lack. Because the recurrence is associative, a hardware-aware parallel scan computes all states in $O(L)$ sequential depth and $O(L)$ total work with no materialized attention matrix and a constant-size state at inference. Mamba trades exact long-range retrieval, which attention handles by directly attending to any past token, for linear scaling in sequence length.

> [!question]- Think first: A model is trained with 8K context and evaluated at 32K using naive RoPE extrapolation. Perplexity explodes. Why does YaRN help more than simply truncating the context?
> **Solution:** Without frequency adjustment, unseen relative positions land in phases the model never saw during pretraining, so attention scores become erratic. YaRN rescales the slow (long-wavelength) rotary frequencies so those dimensions stay within the phase range seen in training while leaving fast local frequencies untouched, and it adjusts attention logit temperature to compensate for the entropy shift. Truncation discards the very evidence the long-context task requires.

## 2. Internal mechanics (deep dive)

```mermaid
flowchart TB
  START["Sequence length or model size exceeds single-device memory"] --> Q1{"Is the bottleneck KV cache?"}
  Q1 -->|Yes| MLA["Compress KV into low-rank latent plus decoupled RoPE key"]
  Q1 -->|No| Q2{"Is the bottleneck quadratic attention?"}
  Q2 -->|Yes| Q3{"Need exact long-range retrieval?"}
  Q3 -->|Yes| RING["Split sequence blocks with Ring Attention"]
  Q3 -->|No| MAMBA["Use selective state-space recurrence"]
  Q2 -->|No| MOE["Sparse MoE for parameter capacity at low FLOPs"]
  MLA --> SERVE["Long-context serving with compressed cache"]
  RING --> TRAIN["Long-context training over sequence-parallel ranks"]
  MAMBA --> STREAM["Linear-time streaming inference"]
  MOE --> SCALE["Scale total parameters and expert capacity"]
```
*Figure 2: Diagnostic decision tree for choosing among KV compression, sequence parallelism, selective SSM, and sparse MoE.*

### 2.1 MLA cache and projection arithmetic

```python
import numpy as np

def mla_kv_cache_bytes(seq_len, n_layers, n_heads, head_dim,
                       latent_dim=512, rope_dim=64, bytes_per=2):
    """Compare standard MHA KV cache with MLA latent cache (FP16 by default)."""
    mha_per_tok_layer = 2 * n_heads * head_dim
    mla_per_tok_layer = latent_dim + rope_dim
    mha = seq_len * n_layers * mha_per_tok_layer * bytes_per
    mla = seq_len * n_layers * mla_per_tok_layer * bytes_per
    return mha, mla, mha / mla

mha, mla, ratio = mla_kv_cache_bytes(
    seq_len=128_000, n_layers=60, n_heads=128, head_dim=128)
print(f"MHA: {mha/1e9:.2f} GB, MLA: {mla/1e9:.2f} GB, reduction: {ratio:.1f}x")
```

The dominant term is $L \times n_{\text{layers}}$ times values per token; at 128K tokens and 60 layers the standard cache alone exceeds a hundred gigabytes in FP16, while the MLA latent cache fits in a few gigabytes. This is why MLA is paired with large batch sizes and long contexts in serving deployments. The absorption trick rewrites the attention score for content keys as $q_t^{\top} W^{UK} c_j = (W^{UK\top} q_t)^{\top} c_j$, so only the compressed latent needs to stay resident.

```python
import numpy as np

def moe_load_balance(gate_logits, top_k=2):
    """Auxiliary-loss-free bias update and auxiliary loss from Switch."""
    # gate_logits: [tokens, experts]
    exp = np.exp(gate_logits - gate_logits.max(axis=1, keepdims=True))
    probs = exp / exp.sum(axis=1, keepdims=True)
    top_idx = np.argsort(-probs, axis=1)[:, :top_k]
    tokens, experts = probs.shape
    load = np.bincount(top_idx.ravel(), minlength=experts) / tokens
    mean_p = probs.mean(axis=0)
    aux = experts * float(np.sum(load * mean_p))
    # bias update for auxiliary-loss-free balancing (DeepSeek-V3 style)
    bias_delta = np.sign(experts / 2 - load * experts)
    return probs, top_idx, aux, bias_delta

rng = np.random.default_rng(7)
logits = rng.normal(size=(1024, 16))
probs, idx, aux, delta = moe_load_balance(logits, top_k=2)
print("aux loss:", round(aux, 4), "bias deltas:", delta[:8])
```

### 2.2 Position interpolation arithmetic with YaRN

For context extension factor $s = L_{\text{new}} / L_{\text{old}}$, YaRN defines a per-dimension scaling ramp based on the ratio of the dimension's wavelength to the original context. Dimensions whose wavelength is shorter than the training length keep their original frequency, dimensions whose wavelength exceeds the scaled length are divided by $s$, and the transition band is linearly blended. Attention logits are multiplied by the temperature factor $\sqrt{1/t}$ where $t = 0.1 \ln s + 1$; for $s = 4$ this is $t \approx 1.139$ and the multiplier is about $0.937$, slightly flattening the softmax so distant keys retain probability mass.

### 2.3 Comparison of sparsity and long-context mechanisms

*Table 1: Sparse MoE routing strategies.*

| Model | Routing | Experts | Balancing strategy | Auxiliary loss | Notable trick |
| --- | --- | --- | --- | --- | --- |
| Switch Transformer | Top-1 | Up to 2048 | Capacity factor + aux loss | Yes | Simple single-expert routing, token dropping |
| GShard | Top-2 | Up to 2048 | Capacity factor + aux loss | Yes | Position-wise second expert always active |
| Mixtral 8x7B | Top-2 | 8 per layer | Renormalized gate weights | No explicit aux term in release | Dense-quality with sparse active FLOPs |
| DeepSeek-V3 | Top-k (bias adjusted) | 256 routed + 1 shared | Auxiliary-loss-free bias update | Separate tiny sequence-wise balance loss | Fine-grained experts, node-limited routing, MTP |

*Table 2: Long-context architecture mechanisms compared.*

| Mechanism | Complexity in sequence length $L$ | KV cache at inference | Training parallelism | Main limitation |
| --- | --- | --- | --- | --- |
| Full dense attention | $O(L^2)$ compute and memory | Grows $O(L)$ | Data/tensor/pipeline parallel | Quadratic memory |
| MLA attention | $O(L^2)$ compute, $O(L d_c)$ memory | Low-rank latent $d_c + d_h^R$ | Same as attention | Extra projection FLOPs, RoPE decoupling required |
| Ring Attention | $O(L^2 / P)$ per device | $O(L)$ per device shard | Sequence parallel across devices | Needs block scheduling and causal load balancing |
| Mamba selective SSM | $O(L)$ compute, constant state | Constant per layer | Scan can be chunked | Weaker exact retrieval than attention |
| Sliding-window attention | $O(L W)$ | $O(W)$ | Same as attention | No direct access beyond window |

### 2.4 How long-context scaling is trained

Llama 3 trains long context in stages [9]: the base model is pretrained at 8K tokens with RoPE base $\theta = 500000$, then continued for roughly 800B tokens at 128K context with a modified data mix. Increasing RoPE base reduces the positional resolution for nearby tokens, so short-context behavior is preserved mostly through the base pretraining and long-context continued training. Serving systems combine MLA or grouped-query attention with paged KV allocation to fit long contexts into GPU memory, and retrieval quality is tested with needle-in-a-haystack tasks because benchmark scores degrade when the answer sits in the middle of a long prompt.

> [!question]- Think first: DeepSeek-V3 has 671B total parameters with about 37B activated per token. Does it use more GPU memory than a dense 37B model at inference?
> **Solution:** Yes. Even though FLOPs per token are close to a dense 37B model, all 671B expert parameters must reside in memory (or be offloaded/streamed) because different tokens route to different experts. Expert parallelism spreads those parameters across devices, and memory capacity for weights, not compute, becomes the dominant deployment constraint.

The engineering consequences of these trade-offs show up most sharply during training and serving.

> [!warning] Production / technical rigor note
> MoE capacity factors and load-balancing losses interact with micro-batching and sequence length: with short micro-batches, token counts per expert are small and variance in routing is high, so token dropping can silently discard important tokens. Auxiliary-loss-free balancing avoids gradient interference but requires careful bias learning rates because the bias can oscillate when routing changes abruptly. For MLA, absorption changes the numerics of attention (kernel match matters for long contexts), and positional scaling methods like YaRN are not drop-in free: without continued long-context training the model may become fluent but fail retrieval and induction tasks.

## 3. Cross-domain links

Attention mechanics and KV-cache fundamentals are in [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]; it explains grouped-query attention (GQA), which MLA generalizes from a fixed head group to a low-rank latent. Tokenization, vocabulary embedding, and MTP output heads connect to [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]. Distributed training strategies that make MoE and Ring Attention practical (expert parallelism, pipeline schedules, FSDP) are covered in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Distributed_Training_3D_Parallelism_And_ZeRO_FSDP|Distributed Training, 3D Parallelism, and ZeRO/FSDP]]. Pretraining data and compute-optimal scaling choices for over-trained long-context models appear in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Synthetic_Data_Pretraining_Corpora_And_Scaling_Laws|Synthetic Data, Pretraining Corpora, and Scaling Laws]], and the course-level treatment is in [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build an LLM from Scratch course]].

## 4. Traps and troubleshooting

| Symptom | Likely cause | Diagnostic | Fix |
| --- | --- | --- | --- |
| One expert receives most tokens | Router collapse, insufficient balancing | Log per-expert token histogram per layer | Raise aux loss or bias update rate, add router jitter, reduce learning rate |
| MoE validation loss spikes after adding capacity | Token dropping at low capacity factor | Track dropped-token fraction | Raise capacity factor, use unbiased/dropless routing, increase micro-batch |
| MLA inference is slow despite cache savings | Materializing decompressed K and V | Profile kernel memory bandwidth | Absorb up-projections into query/output, use fused kernels |
| Perplexity fine at 32K but retrieval fails | Positional extrapolation or lost-in-the-middle | Needle-in-a-haystack by depth | YaRN/NTK scaling, continue training, reorder or repeat key evidence |
| Ring Attention throughput collapses | Communication not overlapped with compute | Trace send/recv waits | Equal block sizes per device, double-buffer KV blocks, balance causal chunks |
| Mamba underperforms on copy tasks | Fixed-size state cannot retain exact distant tokens | Compare retrieval/copy benchmarks | Hybrid attention layers or retrieval augmentation |

## 5. Expert judgment

Choose **sparse MoE** when you have enough tokens and cluster capacity to train many experts without router collapse and when per-token inference FLOPs, not parameter memory, are the binding constraint; for small models or low-traffic deployments, dense models are simpler and often cheaper. Use **MLA or GQA** when long contexts and large batch sizes make KV-cache bandwidth the bottleneck. Apply **RoPE scaling (YaRN/NTK)** only with a continued long-context training stage and evaluate retrieval, not just perplexity. Use **Ring Attention** when context length exceeds a single device's memory and you can balance causal work across ranks. Prefer **Mamba or hybrid SSM-attention** architectures when linear-time inference and constant memory matter for very long streams, accepting weaker exact associative recall than full attention.

## 6. Active recall

### Question 1 — KV cache budget

A model has 64 layers, 64 query heads, head dimension 128, and stores FP16 KV. Compare per-token KV cache for standard MHA versus MLA with latent dimension 512 and decoupled RoPE key dimension 64. How many times smaller is MLA?

> [!success]- Show solution
> **Answer:** Standard MHA stores $2 \times 64 \times 128 = 16384$ values per token per layer, while MLA stores $512 + 64 = 576$. The ratio is $16384 / 576 \approx 28.4\times$. Per token across 64 layers this is $2 \times 16384 \times 64 \approx 2.1$ MB for MHA versus about $0.074$ MB for MLA in FP16.

### Question 2 — Router collapse

During MoE training, layer 4 routes 100 percent of tokens to expert 6 for three consecutive steps. What mechanism most likely failed, and how does auxiliary-loss-free balancing differ from the Switch auxiliary loss?

> [!success]- Show solution
> **Answer:** The load-balancing signal failed to keep routing uniform, allowing a rich-get-richer collapse. Switch's auxiliary loss adds a differentiable term $\alpha E \sum_e f_e P_e$ that changes router probabilities through gradients, which works but can trade off against language modeling loss. Auxiliary-loss-free balancing leaves the gate values untouched and only adds a per-expert bias to the top-k selection logits, updating it by $\pm \gamma$ depending on whether the expert is over- or under-loaded, so it balances dispatch without adding a competing gradient objective.

### Question 3 — MLA absorption

Explain the algebraic identity that allows MLA to avoid materializing decompressed keys at inference, and state one condition for it to hold exactly.

> [!success]- Show solution
> **Answer:** The attention score for content keys is $q_t^\top (W^{UK} c_j) = (W^{UK\top} q_t)^\top c_j$, so the up-projection can be folded into the query side and the kernel only loads the latent $c_j$. This holds exactly when no nonlinearity or positional rotation sits between $c_j$ and the key, which is why the RoPE key is kept separate from the content key.

### Question 4 — Ring Attention causal balance

Why does causal masking make Ring Attention load balancing nontrivial, and what practical scheduling trick fixes it?

> [!success]- Show solution
> **Answer:** In causal attention, early query blocks attend to few KV blocks while late query blocks attend to almost all earlier blocks, so a naive contiguous split leaves some devices idle near the start of the sequence. Pairing blocks symmetrically from the start and end of the sequence (zig-zag or double-chunk scheduling) gives every device roughly equal causal work per ring step.

### Question 5 — YaRN versus RoPE base increase

Compare increasing RoPE base from 10000 to 500000 (Llama 3) with YaRN interpolation for extending an 8K model to 128K, and state which requires long-context continued training.

> [!success]- Show solution
> **Answer:** Increasing the base frequency compresses all wavelengths, lowering positional resolution and letting the model represent longer distances; it changes the frequency spectrum at pretraining time and is typically used from the start of pretraining or with substantial continued training. YaRN keeps pretrained fast frequencies for local order and interpolates only long wavelengths with a temperature adjustment, and it explicitly relies on a short continued pretraining stage on long sequences to adapt attention to the new range. Both need long-context training and retrieval evaluation; neither guarantees length generalization on its own.

## References

[1] William Fedus, Barret Zoph, and Noam Shazeer (2021). *Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity.* arXiv:2101.03961. https://arxiv.org/abs/2101.03961 — Top-1 routing, capacity factor, auxiliary load-balancing loss, and trillion-parameter sparse scaling.

[2] Albert Q. Jiang, Alexandre Sablayrolles, Antoine Roux et al. (2024). *Mixtral of Experts.* arXiv:2401.04088. https://arxiv.org/abs/2401.04088 — Top-2-of-8 sparse MoE decoder with 47B total and about 13B active parameters.

[3] DeepSeek-AI (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — Fine-grained shared-plus-routed MoE, auxiliary-loss-free load balancing, Multi-Token Prediction, DualPipe, and FP8 training.

[4] DeepSeek-AI (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model.* arXiv:2405.04434. https://arxiv.org/abs/2405.04434 — Multi-Head Latent Attention with low-rank KV compression and decoupled RoPE key.

[5] Jianlin Su, Yu Lu, Shengfeng Pan et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — Rotary position embeddings with relative-position inner-product property.

[6] Bowen Peng, Jeffrey Quesnelle, Honglu Fan et al. (2023). *YaRN: Efficient Context Window Extension of Large Language Models.* arXiv:2309.00071. https://arxiv.org/abs/2309.00071 — Piecewise frequency interpolation and logit temperature scaling for context extension.

[7] Hao Liu, Matei Zaharia, and Pieter Abbeel (2023). *Ring Attention with Blockwise Transformers for Near-Infinite Context.* arXiv:2310.01889. https://arxiv.org/abs/2310.01889 — Sequence-parallel blockwise attention over a ring with communication-computation overlap.

[8] Albert Gu and Tri Dao (2023). *Mamba: Linear-Time Sequence Modeling with Selective State Spaces.* arXiv:2312.00752. https://arxiv.org/abs/2312.00752 — Selective state-space recurrence with input-dependent transitions and hardware-aware parallel scan.

[9] Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri et al. (2024). *The Llama 3 Herd of Models.* arXiv:2407.21783. https://arxiv.org/abs/2407.21783 — RoPE base scaling to 500000 and staged 8K-to-128K long-context training.
