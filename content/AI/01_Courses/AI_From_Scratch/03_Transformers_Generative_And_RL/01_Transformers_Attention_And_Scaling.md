---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/07-transformers-deep-dive/01-why-transformers/docs/en.md"
  - "phases/07-transformers-deep-dive/01-why-transformers/code/main.py"
  - "phases/07-transformers-deep-dive/02-self-attention-from-scratch/docs/en.md"
  - "phases/07-transformers-deep-dive/02-self-attention-from-scratch/code/self_attention.py"
  - "phases/07-transformers-deep-dive/03-multi-head-attention/docs/en.md"
  - "phases/07-transformers-deep-dive/03-multi-head-attention/code/main.py"
  - "phases/07-transformers-deep-dive/04-positional-encoding/code/main.py"
  - "phases/07-transformers-deep-dive/05-full-transformer/code/main.py"
  - "phases/07-transformers-deep-dive/06-bert-masked-language-modeling/code/main.py"
  - "phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/code/main.py"
  - "phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/code/main.py"
  - "phases/07-transformers-deep-dive/09-vision-transformers/code/main.py"
  - "phases/07-transformers-deep-dive/10-audio-transformers-whisper/code/main.py"
  - "phases/07-transformers-deep-dive/11-mixture-of-experts/code/main.py"
  - "phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py"
  - "phases/07-transformers-deep-dive/13-scaling-laws/code/main.py"
  - "phases/07-transformers-deep-dive/14-build-a-transformer-capstone/code/main.py"
  - "phases/07-transformers-deep-dive/15-attention-variants/code/main.py"
  - "phases/07-transformers-deep-dive/16-speculative-decoding/code/main.py"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Kaplan et al. (2020), Scaling Laws for Neural Language Models, arXiv:2001.08361"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|UDL: transformers and self-attention]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|Build LLM: coding attention mechanisms]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch|Build LLM: implementing GPT from scratch]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - transformers
  - attention
  - scaling-laws
  - inference
  - moe
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Transformers, attention, and scaling

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 3 — Transformers, generative models, and reinforcement learning|Theme 3 — Transformers, generative models, and reinforcement learning]] · Prev: [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models|03 — NLP, tokenization, and pre-transformer models]] · Next: [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow|02 — Generative models: VAE, GAN, diffusion, and flow]]

> [!abstract] Abstract
> The transformer replaces sequential recurrence with a stack of attention-and-MLP blocks in which every token reads every other token through a scaled dot-product lookup, giving parallel training depth logarithmic in sequence length at quadratic score-memory cost [1]. This chapter derives scaled dot-product and multi-head attention, grouped-query and multi-head latent attention, positional encodings including rotary embeddings and ALiBi, the modern pre-norm RMSNorm/SwiGLU block, and the encoder-only, decoder-only, and encoder-decoder specializations represented by BERT, GPT, and T5/BART [2][3][4][5]. It extends the block to vision and audio, covers mixture-of-experts routing and empirical scaling laws from Kaplan et al. and Chinchilla [6][7], and analyzes inference mechanics: KV caching, IO-aware tiled attention, sliding-window and differential attention, and distribution-preserving speculative decoding [8][9]. The chapter closes with a capstone character-level GPT and a numerical attention sanity suite.

**In one sentence:** A transformer is a stack of attention-and-MLP blocks that lets every token exchange information with every other token in parallel, with position injected explicitly and the same block reused for text, images, audio, and more.

**If you remember only one thing:** Attention is a content-addressed lookup — `softmax(QKᵀ / sqrt(d_k))V` — and the entire scaling story of modern AI comes from making that one operation cheap enough, sparse enough, and well-conditioned enough to stack hundreds of times.

> [!info] New to transformers?
> Think of a meeting where everyone writes a question card (query), pins a summary card to their chest (key), and holds a folder of notes (value). Each attendee scans every chest card, decides how relevant each person is to their question, and blends the notes in proportion to relevance. A multi-head meeting runs several such conversations in parallel about syntax, coreference, and position, then combines the notes. Because everyone scans at once instead of waiting to speak in turn, the meeting is fast but the number of pairwise glances grows with the square of the room size.

```mermaid
flowchart TD
  TOK["Token embeddings + position (RoPE / sinusoidal / ALiBi)"] --> BLK["Transformer block x N"]
  BLK --> ATTN["Causal or bidirectional multi-head attention: softmax(QK^T / sqrt(d_k)) V"]
  ATTN --> FFN["Position-wise FFN (ReLU or SwiGLU)"]
  FFN --> NORM["Residual + LayerNorm or RMSNorm"]
  NORM --> HEAD["LM head or task head"]
  HEAD --> DEC["Autoregressive decode with KV cache / speculative decoding"]
```

*Figure 1: The canonical transformer dataflow implemented across Phase 07, from token embeddings and positional encoding through stacked attention-and-FeedForward blocks to the output head and cached autoregressive decoding [1][2].*

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|01 — Deep learning core and autograd]] for backpropagation, softmax, cross-entropy, and optimizers.
- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models|03 — NLP, tokenization, and pre-transformer models]] for embeddings, RNN bottlenecks, and the original attention idea.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] for dot products, matrices, softmax stability, and big-O reasoning.
- Comfort with Python lists, classes, and the idea of a matrix multiply `(n, d) @ (d, k)`.

## Theory anchors

Deep theory and math live in the canonical atomic concepts and textbook courses; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]
- [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|UDL: transformers and self-attention]]
- [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|Build LLM: coding attention mechanisms]]
- [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch|Build LLM: implementing GPT from scratch]]

## 1. Why transformers replaced recurrence

An RNN computes `h_t = f(h_{t-1}, x_t)`, so token `t` cannot begin until token `t-1` finishes. Its dependency depth is `O(N)` for a length-`N` sequence, which wastes a GPU that can run thousands of parallel multiply-adds. A full attention layer computes every query-key pair at once: depth `O(log N)` for a tree reduction, or effectively one batched matmul on hardware. The trade is memory: dense attention materializes an `N × N` score matrix and costs `O(N^2)`.

The repo makes the dependency-graph gap concrete in `phases/07-transformers-deep-dive/01-why-transformers/code/main.py`. `rnn_style(xs, decay=0.9)` loops over the sequence carrying a hidden scalar; `attention_style(xs)` is an order-independent reduction. `serial_scan` and `parallel_scan` show the same prefix-sum computed at depth `O(N)` versus the Hillis-Steele `O(log N)` graph, and `depth(n)` prints the ratio. `benchmark(n, reps=3)` times both on sequences up to one million elements and `main()` prints the serial-depth table, wall-clock table, and a prefix-sum equivalence check with zero mismatches.

Three RNN failures matter for the rest of the chapter. Sequential compute blocks training parallelism; vanishing gradients squeeze long-range information through many nonlinearities; a fixed-width encoder bottleneck compresses a whole source sentence into one vector. Attention fixes all three by letting any position read any other position directly [1].

**Bad:** "Transformers are faster because they have more layers." Depth is not the reason; parallel depth per token and batched matmuls are.

**Good:** "A recurrent layer has serial depth `N`; attention has depth `O(log N)` and turns the sequence into one batched `Q Kᵀ` matmul, trading time for `O(N^2)` memory."

| Architecture choice | Strength | Where it still wins |
| --- | --- | --- |
| RNN / LSTM / GRU | Constant memory per step | Streaming, tiny edge models, low-FLOP control |
| State-space model (Mamba, RWKV) | Linear-time recurrent scan, parallel training | Very long sequences and hybrid SSM-transformer stacks |
| Transformer with dense attention | Maximum expressivity, mature kernels | Training and batched inference up to ~128K context |

*Table 1: Comparative architectural regimes across recurrence, state-space models, and dense-attention transformers, showing the trade-off between memory scaling and expressivity.*

> [!question]- Think first: Why does the repo say depth rather than operation count decides GPU wall-clock?
> **Solution:** Both the RNN and the attention reduction perform `N` additions. On a parallel machine the runtime is bounded by the longest chain of dependent operations, so the RNN's `N`-step chain serializes the work while attention's tree/scan graph exposes independent work that the hardware executes together.

That dependency-depth argument is the first trade-off to hold onto: attention buys parallel depth by paying quadratic score memory.

> [!info] New to attention? Start with the lookup analogy
> Treat every token as issuing a query, broadcasting it against all keys, and reading a weighted blend of values. The weights are learned from content, not from a hand-coded table, which is why attention generalizes across modalities.

## 2. Self-attention and multi-head attention from scratch

### 2.1 Scaled dot-product attention

Each input row `x_i` is projected into three roles: a query ("what am I looking for?"), a key ("what do I contain?"), and a value ("what do I offer?"). Scores are dot products between every query and every key, scaled by `sqrt(d_k)` so the variance of the logits stays controlled as dimension grows. Softmax turns each row of scores into a probability distribution, and the output is the row's weighted average of value vectors [1]:

$$\mathrm{Attention}(Q,K,V) = \operatorname{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right)V \tag{1}$$

- $Q \in \mathbb{R}^{N \times d_k}$ — query matrix, one row per token;
- $K \in \mathbb{R}^{N \times d_k}$ — key matrix;
- $V \in \mathbb{R}^{N \times d_v}$ — value matrix;
- $d_k$ — key/query dimension; dividing by $\sqrt{d_k}$ keeps logit variance near 1;
- $N$ — sequence length;
- $\operatorname{softmax}$ — applied row-wise before multiplying by $V$.

Without the `1 / sqrt(d_k)` scaling, high-dimensional dot products grow large, softmax saturates into a near one-hot vector, and gradients vanish. Softmax itself must subtract the row maximum before exponentiating; the demo in `self_attention.py` feeds logits `[100, 200, 300]` and still returns finite probabilities summing to one.

`phases/07-transformers-deep-dive/02-self-attention-from-scratch/code/self_attention.py` implements this with NumPy only. `softmax(x)` is the numerically stable row softmax. `scaled_dot_product_attention(Q, K, V)` computes `scores = Q @ K.T / np.sqrt(dk)`, `weights = softmax(scores)`, and `output = weights @ V`, returning both. `class SelfAttention` initializes `Wq`, `Wk`, `Wv` with Xavier-like `sqrt(2 / (d_model + d))` scaling and `forward(X)` returns `(output, weights)`. `print_attention_matrix` and `ascii_heatmap` render the `n × n` weight grid for the toy sentence `["The", "cat", "sat", "on", "the", "mat"]`.

### 2.2 Multi-head attention

One head can only express one relation pattern; real data mixes syntax, coreference, position, and copying. Multi-head attention projects `Q`, `K`, `V` to `n_heads` smaller subspaces of width `d_model / n_heads`, runs attention independently in each, concatenates the head outputs back to `d_model`, and mixes them with an output projection `W_o`. Parameters stay roughly the same while the representation becomes multi-relational.

`phases/07-transformers-deep-dive/03-multi-head-attention/code/main.py` builds this in pure standard library. `class Matrix` stores row-major floats; `matmul`, `transpose`, and `softmax_rows` are the primitives. `split_heads(X, n_heads)` slices columns into `n_heads` matrices, `combine_heads(heads)` reassembles them, and `multi_head_attention(X, Wq, Wk, Wv, Wo, n_heads)` runs `scaled_dot_product_attention` per head, concatenates, and applies `Wo`. `grouped_query_attention(X, Wq, Wk, Wv, Wo, n_heads, n_kv_heads)` repeats fewer key/value heads to match query heads, and `main()` prints the KV-cache element count for MHA versus GQA (`4 Q heads, 2 KV heads` in the demo) [3].

```mermaid
flowchart LR
    X["X (N x d_model)"] --> P["Project to Q, K, V (N x d_model)"]
    P --> S["Split into heads (n_heads x N x d_head)"]
    S --> A["Per-head scaled dot-product attention"]
    A --> C["Concatenate heads (N x d_model)"]
    C --> O["Output projection Wo (N x d_model)"]
```

*Figure 2: Multi-head attention as implemented in `03-multi-head-attention/code/main.py`: independent projections and attention per head, concatenation, and the output mixing projection [1][3].*

| Variant | Query heads | Key/value heads | Main effect |
| --- | --- | --- | --- |
| MHA | `N` | `N` | Maximum expressivity, largest KV cache |
| MQA | `N` | `1` | Smallest KV cache, some quality loss |
| GQA | `N` | `G < N` | Default for Llama 3, Qwen, Mistral; cache shrinks by `N/G` |
| MLA | `N` | low-rank latent | DeepSeek compression; extra compute for much smaller cache |

*Table 2: Comparative summary of attention head-sharing variants (MHA, MQA, GQA, MLA), their query and key/value head counts, and the resulting cache-versus-quality trade-off [3].*

`d_head` in production almost always lands at 64 or 128. Too small and heads fight the `sqrt(d_head)` scaling; too large and specialization disappears.

**Bad:** "More heads always helps." Beyond a point, `d_head` becomes too small and each head lacks the width to represent a useful subspace.

**Good:** Keep `d_head` near 64–128, fix `d_model`, and choose `n_heads = d_model / d_head`; change KV head count separately through GQA.

GQA keeps one query head per output subspace while sharing each key/value head across a group of query heads. That cuts stored keys and values without collapsing query specialization, which is why the cache shrinks without losing most of MHA's capacity.

## 3. Positional encoding, the block skeleton, and the three model families

### 3.1 Positional encoding

Self-attention is permutation-equivariant: shuffle the rows of `X` and the output rows shuffle identically. Position must be injected explicitly. Three schemes dominate the history: absolute sinusoidal added to embeddings, RoPE rotating queries and keys by a position-dependent angle so the dot product depends only on relative distance, and ALiBi adding a head-specific linear distance penalty directly to attention scores.

`phases/07-transformers-deep-dive/04-positional-encoding/code/main.py` defines `sinusoidal_pe(n, d, base=10000.0)`, `apply_rope(x, pos, base=10000.0)`, `alibi_slopes(n_heads)`, and `alibi_bias(n_heads, seq_len, causal=True)`. Its `demo_rope_relative()` rotates a random query and key at positions `(3,5)`, `(7,9)`, `(100,102)`, and `(1024,1026)` and shows identical dot products for the same gap. `demo_rope_base_scaling()` compares bases `10000`, `100000`, and `1000000` at position 4096; a larger base rotates more slowly and extends context before phase wrap [2]. RoPE is the modern default because it encodes relative position inside the attention score with no architectural change.

### 3.2 The full transformer block

The 2017 block has six parts: token embedding plus position, self-attention, a position-wise feed-forward network, residual connections, layer normalization, and (for decoders) cross-attention. The modern block keeps the skeleton and swaps the parts: RMSNorm instead of LayerNorm [4], SwiGLU instead of ReLU FFN [5], RoPE instead of sinusoidal, pre-norm instead of post-norm, and often GQA instead of full MHA.

`phases/07-transformers-deep-dive/05-full-transformer/code/main.py` implements the whole skeleton in pure standard library: `layer_norm`, `rms_norm`, `silu`, `ffn_swiglu(X, W1, W2, W3)`, `ffn_relu`, `scaled_dot_product_attention(..., causal=False)`, `multi_head_attention(..., causal=False, kv_source=None)`, `class BlockParams`, `encoder_block(x, p)`, and `decoder_block(x, enc_out, p)`. `main()` stacks two encoder and two decoder blocks, prints source/encoder/target/decoder shapes, and confirms a pre-norm RMSNorm-SwiGLU forward pass runs with random weights. `decoder_block` shows the three decoder sublayers in order: causal self-attention, cross-attention with `kv_source=enc_out`, then FFN, each wrapped with `x = add(x, sublayer(rms_norm(x)))`.

Parameter accounting for one block is `4 d^2` for attention plus about `3 r d^2` for SwiGLU, where `r` is the FFN expansion ratio. That arithmetic is why modern models push width to the FFN and move attention capacity into shared KV heads.

**Bad:** Apply attention directly on unordered embeddings and expect the model to infer word order from training data at small scale.

**Good:** Add RoPE to `Q` and `K` before scoring, or add sinusoidal embeddings before the first block, so order is an explicit signal.

### 3.3 Encoder-only, decoder-only, encoder-decoder

Three specializations of the same block cover the field.

- **BERT (`06-bert-masked-language-modeling`):** bidirectional encoder, masked language modeling [6]. `create_mlm_batch(tokens, vocab_size, mask_prob=0.15, rng=None)` implements the 80/10/10 rule: 80% of selected positions become `[MASK]`, 10% become a random token, 10% stay unchanged. `whole_word_mlm(tokens, word_spans, ...)` masks all subwords in a span together. `distribution_check(...)` verifies the empirical percentages over 100,000 tokens. Encoder-only models still power retrieval embeddings, classification, token labeling, and cross-encoder rerankers.
- **GPT (`07-gpt-causal-language-modeling`):** decoder-only causal LM [7]. `causal_mask(n)` returns `0.0` for `j <= i` and `-inf` for `j > i`; `attention_scores_with_mask` adds it to raw scores and `apply_softmax_row` handles `-inf`. `cross_entropy_shifted(logits_per_pos, target_ids)` computes next-token loss against `target_{i+1}`. `sample_greedy`, `sample_temperature`, `sample_top_k`, `sample_top_p`, and `sample_min_p` implement the decoding strategies.
- **T5 and BART (`08-t5-bart-encoder-decoder`):** encoder-decoder. `corrupt_spans(tokens, mask_rate=0.15, mean_span=3.0, rng=None)` produces T5-style span corruption with `<extra_id_N>` sentinels in both source and target; `round_trip(source, target)` reconstructs the original as a correctness check. BART's five noise functions are `token_mask`, `token_delete`, `text_infill`, `sentence_permute`, and `document_rotate`.

Encoder-decoder fits tasks with clear input/output separation (translation, speech-to-text, structured extraction) and beam search is standard there. Decoder-only won open-ended generation because one stack scales and adapts to any task through prompting.

> [!question]- Think first: Why does BERT replace only 80% of selected tokens with `[MASK]` instead of 100%?
> **Solution:** `[MASK]` never appears at fine-tuning or inference time. Training on `[MASK]` 100% of the time creates a train/inference distribution shift; random replacement and leaving tokens unchanged forces the model to build contextual representations even when no mask marker is present.

## 4. The same block across modalities: ViT and Whisper

### 4.1 Vision transformer

An image becomes a sequence by cutting it into fixed-size patches, flattening each patch's pixels, and linearly projecting each to `d_model`. Prepend a learnable `[CLS]` token, add positional embeddings, and feed the result to a vanilla encoder [8].

`phases/07-transformers-deep-dive/09-vision-transformers/code/main.py` implements `make_image(H, W, C=3, seed=0)`, `patchify(image, patch_size)`, `linear_project(patches, d_model, rng=None)`, `pos_2d(H, W, d_model)`, `cls_and_pos(tokens, grid_h, grid_w, rng=None)`, and `param_count_vit(d_model, n_layers, n_heads, ffn_expansion, num_patches, num_classes)`. Its `main()` uses a 24×24 image with 6×6 patches, yielding a 4×4 grid and a sequence of `16 + 1` tokens, then prints approximate parameter counts for ViT-Tiny through ViT-Huge. The vision-specific code is only the patchify front end and `[CLS]` pooling; the encoder is BERT's verbatim.

### 4.2 Whisper

Whisper treats audio as a spectrogram image. Audio is resampled to 16 kHz and clipped or padded to 30 seconds; a log-mel spectrogram with 80 mel bins and 10 ms hop yields about 3,000 frames. A two-layer convolutional stem halves the frame count to 1,500, a transformer encoder processes those timesteps, and a causal decoder emits text tokens. Task control is a short special-token prefix such as the start-of-transcript token followed by the language token (for example `en`), a `transcribe` or `translate` task token, and a timestamp option, or the corresponding French translation prompt.

`phases/07-transformers-deep-dive/10-audio-transformers-whisper/code/main.py` reproduces the production-touched parts without FFT dependencies: `SAMPLE_RATE = 16000`, `FRAME_SIZE = 400`, `HOP = 160`, `TARGET_FRAMES = 3000`, `sine_wave`, `frame_signal(x, frame_size=FRAME_SIZE, hop=HOP)`, `frame_energy(frame)`, `pad_or_clip(frames, target)`, and `whisper_prompt(lang="en", task="transcribe", timestamps=True)`. `main()` compares 1-second and 5-second framing, pads to 3,000 frames, prints frame log-energies, shows three task prompts, and prints the Whisper size table including the 32-layer encoder / 4-layer decoder `large-v3-turbo` geometry.

**Bad:** Build a separate feature pipeline for vision, audio, and text and assume each needs a different architecture.

**Good:** Tokenize the modality into a sequence (patches, frames, subwords), keep the transformer block unchanged, and specialize only the encoder front end and positional scheme.

Smaller patches produce more tokens at finer spatial detail, so attention can model fine structure, but dense attention costs `O(N^2)` in token count. Halving patch size roughly quadruples the number of patches and therefore the attention matrix size.

## 5. Scaling: mixture of experts, scaling laws, and attention variants

### 5.1 Mixture of experts

A dense transformer pays for every parameter on every token. A mixture-of-experts layer replaces each FFN with `E` expert FFNs and a router that selects `k` experts per token. Total parameters scale with `E`, active compute scales with `k`. The hard part is load balancing: if the router sends everything to one expert, the others never train. DeepSeek-V3's auxiliary-loss-free trick adds a per-expert bias to the router's selection score but leaves the gate weights computed from raw scores, decoupling load balancing from the model's prediction objective [16].

`phases/07-transformers-deep-dive/11-mixture-of-experts/code/main.py` implements `make_expert`, `apply_expert`, `route(hidden, W_router, top_k, bias)`, `moe_layer_forward`, `update_bias(bias, usage_counts, target, gamma)`, `run_epoch`, `entropy(counts)`, and `dense_active_params`. `main()` runs 1,000 tokens through 8 experts with top-2 routing for 10 bias-update iterations, printing expert usage and entropy climbing toward `ln(8)`, then compares toy and DeepSeek-V3-shaped total versus active parameters.

### 5.2 Scaling laws

Training compute is roughly `C = 6 N D` for `N` non-embedding parameters and `D` training tokens. Kaplan et al. established power-law loss scaling in model size and data [10]; Hoffmann et al. [11] fit:

$$L(N, D) = \frac{A}{N^{\alpha}} + \frac{B}{D^{\beta}} + E \tag{2}$$

- $L$ — cross-entropy loss on held-out text;
- $N$ — number of non-embedding parameters;
- $D$ — number of training tokens;
- $\alpha \approx 0.34$, $\beta \approx 0.28$ — fitted exponent scaling for parameters and data;
- $A \approx 406.4$, $B \approx 410.7$, $E \approx 1.69$ — fitted constants and irreducible loss.

The Chinchilla fit found the compute-optimal ratio near 20 tokens per parameter. Later production models deliberately over-train past that ratio because inference cost scales with `N`: Llama 3 8B uses 15T tokens, a ratio near 1,875, so it is cheaper to serve.

`phases/07-transformers-deep-dive/13-scaling-laws/code/main.py` defines `chinchilla_loss(N, D, ...)`, `compute_optimal(C_flops, n_grid=200)` which grid-searches `N` subject to `6 N D = C`, `pretty(n)`, and prints a frontier table for budgets `1e18` to `1e25`, an over-training comparison (`N/10`, `D×10`), and predicted losses for GPT-3 175B, Chinchilla 70B, Llama 3 8B/70B, DeepSeek-V3 active parameters, and Qwen 2.5 72B. The code is careful about the discrepancy: its fitted exponents give optimum `D/N` above 20 at large budgets, while the paper's direct fits center near 20.

### 5.3 Attention variants

Dense attention is `O(N^2)` in both compute and score memory. Three families change the topology:

- **Sliding-window attention (SWA):** each query attends only to `[i - W, i]`. KV cache and compute drop toward `O(N W)`. Gemma 3 interleaves 5 SWA layers with 1 global layer so local efficiency keeps global retrieval.
- **Sparse/block attention:** local window plus strided or global tokens (Longformer, BigBird, OpenAI sparse transformer, DeepSeek native sparse attention).
- **Differential attention:** compute two attention maps `A1` and `A2` and subtract `A1 - lambda A2` to cancel the attention sink that dumps unneeded softmax mass on early tokens.

`phases/07-transformers-deep-dive/15-attention-variants/code/main.py` provides `causal_mask(n)`, `swa_mask(n, window)`, `strided_mask(n, window, stride)`, `count_nonmasked`, `render(M, label)`, `attention_row`, `diff_attention_row`, and `kv_cache_bytes`. `main()` prints 8-token masks for full causal, sliding window `W=4`, and local `W=2` plus stride 3; it demonstrates sink weights in single attention and sink subtraction with `lambda=0.5`; and it prints 128K-context KV-cache sizes for Llama-3-70B-like geometry under full attention, SWA windows 4096 and 1024, a Gemma-3 5:1 mix, and differential attention.

**Bad:** Claim SWA is strictly better than full attention. Local-only stacks lose long-range retrieval unless global layers are interleaved.

**Good:** Use a 5:1 SWA-to-global mix above roughly 32K context, and keep full attention when retrieval quality is the priority.

| Method | Compute | KV memory | Key failure mode |
| --- | --- | --- | --- |
| Full causal attention | `O(N^2)` | `O(N)` per layer | Memory and latency at long context |
| Sliding window | `O(N W)` | `O(W)` per layer | Misses far-away facts without global layers |
| Local + strided sparse | `O(N sqrt(N))` | Mixed | Kernel and mask complexity |
| Differential attention | `O(2 N^2)` | `O(2 N)` | Doubles cache cost |

*Table 3: Comparative complexity and failure modes of attention topology variants implemented in `15-attention-variants`.*

> [!question]- Think first: Why does the auxiliary-loss-free router add its bias only to expert selection and not to the softmax gate weights?
> **Solution:** The bias exists to keep expert usage balanced, not to change what a token is allowed to express. If the bias also entered the gate weights, balancing would distort the mixture's output; keeping selection and weighting separate lets the model route tokens evenly while preserving the raw score-based blend.

## 6. Inference: KV cache, Flash Attention, speculative decoding, and the capstone

### 6.1 KV cache and Flash Attention

Autoregressive decoding is serial and memory-bound. Without a cache, each new token recomputes keys and values for the entire prefix. With a KV cache, `K` and `V` for every past token are stored once per layer and each new query attends to the cached entries. The query-key comparisons at step `t` still number `t`, so attention ops are `O(N^2)` overall, but the expensive projections and hidden-state recomputation drop from `O(N^2)` to `O(N)`. The cache size in bytes is:

$$\mathrm{KV\text{-}bytes} = 2 \times L \times H_{kv} \times d_{\text{head}} \times N \times b \tag{3}$$

- $2$ — one cache for keys and one for values;
- $L$ — number of transformer layers;
- $H_{kv}$ — number of key/value heads (not query heads under GQA/MQA);
- $d_{\text{head}}$ — head dimension;
- $N$ — number of cached tokens;
- $b$ — bytes per element (2 for fp16/bf16, 1 for fp8/int8).

Flash Attention does not change the math [12]. It tiles the attention computation so the `N × N` score matrix never has to be materialized in HBM; blocks of `Q`, `K`, and `V` are loaded into SRAM and an online softmax keeps a running maximum and sum. The output matches standard attention up to floating-point reassociation; later work improves parallelism and work partitioning further [13].

`phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py` implements `attention_full(q, Ks, Vs)`, `tiled_softmax_dot(q, Ks, Vs, tile=4)`, `class KVCache`, `decode_naive`, `decode_cached`, and `kv_cache_bytes(N, n_layers, n_heads_kv, d_head, dtype=2)`. `main()` shows naive and cached decoders agree on outputs, tests `tile=1,2,4,8,32` for bit-level agreement with standard softmax, and prints fp16 KV-cache sizes at contexts 2K, 32K, and 128K for Llama-3.2-3B through Llama-3.1-405B and a DeepSeek-V3 MLA estimate.

### 6.2 Speculative decoding

A small draft model proposes `N` tokens; the large verifier scores all `N` in one forward pass [14]. Each draft token is accepted with probability `min(1, q(d)/p(d))` where `q` is verifier probability and `p` is draft probability. On the first rejection, sample the replacement from the residual distribution `(q - p)_+` normalized; if all drafts are accepted, sample one bonus token from the verifier. The Leviathan et al. theorem guarantees the resulting token distribution is identical to direct verifier sampling, so the speedup is not a quality trade.

`phases/07-transformers-deep-dive/16-speculative-decoding/code/main.py` implements `sample`, `residual(q, p)`, `kl(q, p)`, `spec_step_one_token(q, p, rng)`, `spec_step_n(q, p, N, rng)`, `run_distribution_check`, `chi_square`, `acceptance_rate`, `perturb`, and `expected_tokens_per_verify(alpha, N)`. `main()` validates distribution equivalence on 50,000 samples with a chi-square check, sweeps acceptance rate against `KL(q || p)`, and prints the expected tokens per verifier call for `alpha` from 0.3 to 0.95.

### 6.3 The capstone

`phases/07-transformers-deep-dive/14-build-a-transformer-capstone/code/main.py` assembles everything into a trainable char-level GPT. `param_count(vocab_size, d_model, n_layers, n_heads, ffn_expansion=2.67, block_size=128)` estimates sizes; `try_train()` imports PyTorch and defines `RMSNorm`, `CausalSelfAttention` (fused `qkv` linear plus `torch.tril` mask), `SwiGLUFFN`, `Block`, and `GPT` with tied `lm_head.weight = self.tok_emb.weight` and a `generate` method. It uses `TINY_SHAKESPEARE` as the default corpus if `tinyshakespeare.txt` is absent, trains with AdamW, gradient clipping, and prints sampled text. If PyTorch is missing, it degrades to the parameter preview.

```mermaid
flowchart TD
    P["Prompt tokens"] --> T["Tokenizer / embeddings"]
    T --> D["Decoder blocks (RMSNorm, causal MHA, SwiGLU)"]
    D --> L["LM head logits"]
    L --> S["Sample next token (greedy, top-p, min-p)"]
    S --> K["Append token and update KV cache"]
    K --> D
    D -. "prefill only once" .-> C["KV cache per layer (K, V)"]
    C --> D
```

*Figure 3: Autoregressive decoding with a KV cache and the modern pre-norm RMSNorm/SwiGLU decoder block assembled in the Phase 07 capstone [2][9].*

The three inference diagnostics to track are KV-cache bytes per request, memory bandwidth utilization (or time per output token), and decode-step agreement against an uncached reference. For accelerated decoding paths, also report acceptance rate `alpha` for speculative decoding and maximum absolute numerical difference across tile sizes for Flash-style tiled attention.

**Bad:** Ship a long-context service on a dense 70B model with full MHA and no paging; the KV cache alone consumes the GPU before batch size reaches one at 128K.

**Good:** Use GQA or MLA, a paged KV cache with prefix caching, and 4–8 step sampling or speculative decoding, and measure per-step memory bandwidth rather than FLOPs.

> [!warning] Technical rigor note — scaling-law fit journeys and tiling precision
> The Chinchilla exponent fit in `13-scaling-laws` is a rounded textbook rendering: its rounded coefficients predict optimal token-per-parameter ratios well above the paper's direct estimate at large budgets, and real training runs also face finite data, context-length changes, and architecture shifts not captured by $L(N,D)$ [11]. Treat the frontier as a planning baseline, not a guarantee. Similarly, tiled softmax differs from a reference implementation only by floating-point reassociation; a larger discrepancy signals a mask or rescaling bug, not improved throughput.

The numerical check for that reassociation is the tiled-softmax experiment below.

> [!question]- Think first: Why is tiled softmax with a running maximum exact rather than an approximation?
> **Solution:** Each new tile rescales the accumulated sum and output by `exp(old_max - new_max)` before adding the tile's exponentials. That algebraic correction reproduces the same final normalized sum as a single softmax over all scores; only floating-point summation order differs.

## 7. Repo runbook: run, trace, and modify phase 7

Every lesson is a standalone script run from the repository root. Lessons 01, 03–08, 10–13, and 15–16 are pure standard library; Lesson 02 and Lesson 09 need `numpy`, and Lesson 14 needs `torch`.

```bash
# Dependency graph: RNN serial depth vs attention depth
python3 phases/07-transformers-deep-dive/01-why-transformers/code/main.py

# Attention weights and ASCII heatmap
python3 phases/07-transformers-deep-dive/02-self-attention-from-scratch/code/self_attention.py

# Multi-head split/combine and GQA cache math
python3 phases/07-transformers-deep-dive/03-multi-head-attention/code/main.py

# Sinusoidal, RoPE relative property, ALiBi bias
python3 phases/07-transformers-deep-dive/04-positional-encoding/code/main.py

# Full pre-norm RMSNorm/SwiGLU encoder-decoder forward pass
python3 phases/07-transformers-deep-dive/05-full-transformer/code/main.py

# BERT 80/10/10 mask distribution and whole-word masking
python3 phases/07-transformers-deep-dive/06-bert-masked-language-modeling/code/main.py

# GPT causal mask, shifted loss, and sampling strategies
python3 phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/code/main.py

# T5 span corruption round trip and BART noise
python3 phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/code/main.py

# ViT patchify and parameter counts
python3 phases/07-transformers-deep-dive/09-vision-transformers/code/main.py

# Whisper framing, padding, and task tokens
python3 phases/07-transformers-deep-dive/10-audio-transformers-whisper/code/main.py

# MoE routing and load-balancing bias
python3 phases/07-transformers-deep-dive/11-mixture-of-experts/code/main.py

# Naive vs cached decoding, tiled softmax, KV cache table
python3 phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py

# Chinchilla loss, compute-optimal frontier, over-training cost
python3 phases/07-transformers-deep-dive/13-scaling-laws/code/main.py

# Attention variant masks and 128K cache comparison
python3 phases/07-transformers-deep-dive/15-attention-variants/code/main.py

# Speculative sampling distribution check and acceptance sweep
python3 phases/07-transformers-deep-dive/16-speculative-decoding/code/main.py

# Capstone (needs torch for training; otherwise parameter preview)
python3 phases/07-transformers-deep-dive/14-build-a-transformer-capstone/code/main.py
```

To modify behavior safely, change one variable at a time:

- In `01-why-transformers`, increase `n` in `depth(n)` and watch the serial-depth ratio grow.
- In `02-self-attention-from-scratch`, remove the `1 / np.sqrt(dk)` factor in `scaled_dot_product_attention` and rerun with `dk=64` to see softmax saturation.
- In `03-multi-head-attention`, change `n_kv` from 2 to 4 and watch the printed GQA cache shrink ratio move from 2x to 1x.
- In `04-positional-encoding`, lower `base` from 10000 to 100 in `demo_rope_relative` and check whether the same-gap dot products still match.
- In `12-kv-cache-flash-attention`, set `tile=1` in `tiled_softmax_dot` and confirm the max absolute difference stays at floating-point noise.

| File | What it proves | Primary symbols |
| --- | --- | --- |
| `phases/07-transformers-deep-dive/01-why-transformers/code/main.py` | Serial depth gap | `rnn_style`, `attention_style`, `parallel_scan`, `depth` |
| `phases/07-transformers-deep-dive/02-self-attention-from-scratch/code/self_attention.py` | Scaled dot-product attention | `softmax`, `scaled_dot_product_attention`, `SelfAttention`, `MultiHeadSelfAttention` |
| `phases/07-transformers-deep-dive/03-multi-head-attention/code/main.py` | Head split, GQA | `split_heads`, `combine_heads`, `multi_head_attention`, `grouped_query_attention` |
| `phases/07-transformers-deep-dive/04-positional-encoding/code/main.py` | Relative rotation property | `sinusoidal_pe`, `apply_rope`, `alibi_bias` |
| `phases/07-transformers-deep-dive/05-full-transformer/code/main.py` | Modern block skeleton | `rms_norm`, `ffn_swiglu`, `encoder_block`, `decoder_block` |
| `phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/code/main.py` | Causal mask and sampling | `causal_mask`, `cross_entropy_shifted`, `sample_top_p`, `sample_min_p` |
| `phases/07-transformers-deep-dive/11-mixture-of-experts/code/main.py` | Sparse routing | `route`, `moe_layer_forward`, `update_bias` |
| `phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py` | Caching and tiled softmax | `KVCache`, `decode_cached`, `tiled_softmax_dot`, `kv_cache_bytes` |
| `phases/07-transformers-deep-dive/16-speculative-decoding/code/main.py` | Distribution-preserving speedup | `spec_step_one_token`, `residual`, `expected_tokens_per_verify` |

*Table 4: Phase 07 lesson files, the mechanism each proves, and the primary symbols implementing it.*

## Build and experiment task

Goal: build a small attention sanity suite on top of the repo's NumPy attention code and prove causality, scaling, and KV-cache equivalence numerically.

1. Read `phases/07-transformers-deep-dive/02-self-attention-from-scratch/code/self_attention.py` and `phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/code/main.py`, then copy `softmax`, `scaled_dot_product_attention`, `SelfAttention`, and `causal_mask` into a scratch script you control.
2. Add an optional `mask` argument to a copy of `scaled_dot_product_attention` that adds the mask to `scores` before `softmax`, and verify the causal matrix is lower-triangular with each row summing to one.
3. Run the same 6-token input through `SelfAttention` at `dk = 8` and `dk = 64`. Compare the maximum row weight and the row entropy for both; record how scaling changes the distribution.
4. Read `phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py`, copy `attention_full` and `tiled_softmax_dot`, and confirm the maximum absolute difference between them stays below `1e-12` for tile sizes 1, 2, 4, and 8 on a random 16-token sequence.
5. Finally, change the `1 / np.sqrt(dk)` factor in your scratch `scaled_dot_product_attention` to `1.0`, rerun step 3 at `dk = 64`, and explain in one sentence which failure mode appeared.

**Verification criteria:** the causal mask test passes for every row, the tiled and full attention outputs match within `1e-12` at every tile size, the `dk` scaling table shows lower entropy as dimension grows without scaling, and your written sentence identifies softmax saturation rather than an architecture bug.

## Key takeaways

- Attention replaces `O(N)` serial recurrence with a batched content-addressed lookup `softmax(QKᵀ / sqrt(d_k))V`; the `1 / sqrt(d_k)` scaling keeps softmax gradients alive.
- Multi-head attention splits the model into subspaces of width `d_head ≈ 64–128`; GQA and MLA shrink the KV cache by sharing or compressing key/value projections.
- Attention is order-blind, so position must be injected; RoPE rotates `Q` and `K` so dot products depend only on relative distance and a larger `base` extends context.
- The same block specializes into bidirectional encoders (BERT), causal decoders (GPT), and encoder-decoders (T5, BART), and adapts to images (ViT) and audio (Whisper) through modality-specific tokenization only.
- MoE decouples total parameters from active FLOPs, but requires load balancing; DeepSeek-V3's bias trick balances selection without distorting gate weights.
- Scaling laws connect loss to `(N, D)` through `L = A/N^alpha + B/D^beta + E`; production models over-train to trade pretraining FLOPs for cheaper inference.
- Inference is memory-bound: KV caching removes redundant prefix computation, tiled softmax avoids materializing the `N × N` matrix, and speculative decoding preserves the verifier distribution while cutting forward passes.
- Long context is a topology and memory problem, not a single trick: SWA plus global layers, differential attention, GQA/MLA, paging, and prefix caching compose.

## Chapter exam

Pass bar: score at least 6 of 8 before moving on, and mark any misses against [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]. Answer each question before opening the solution.

### Question 1

In `phases/07-transformers-deep-dive/02-self-attention-from-scratch/code/self_attention.py`, why does `scaled_dot_product_attention` divide by `np.sqrt(dk)` instead of `dk`?

> [!success]- Show solution
> **Answer:** Dividing by `sqrt(d_k)` keeps the variance of the scaled dot products roughly constant as `d_k` grows, because the variance of a sum of `d_k` products of unit-variance terms is proportional to `d_k`. `softmax` then receives logits at a useful scale instead of saturating to a near one-hot row with tiny gradients.
>
> **Why:** Attention gradient health depends on the softmax temperature; the square root matches the standard deviation, not the variance, of the dot product.

### Question 2

You remove the `1 / np.sqrt(dk)` factor and set `dk = 128`. What do you observe in the attention weights and why?

> [!success]- Show solution
> **Answer:** The logits become roughly 11 times larger in standard deviation, rows of `weights` become nearly one-hot, losing most of the soft gradient toward other tokens, and training becomes unstable or stalls.
>
> **Why:** Softmax is shift-invariant but not scale-invariant; temperature too low collapses the distribution and its derivative.

### Question 3

In `phases/07-transformers-deep-dive/03-multi-head-attention/code/main.py`, why does `grouped_query_attention` repeat `Kh_small[i // repeat]` and `Vh_small[i // repeat]` rather than repeating `Q`?

> [!success]- Show solution
> **Answer:** Query heads remain independent so each still forms its own search pattern. Key and value heads are shared across groups, so fewer K/V projections are stored and cached; each query head in a group reads the same shared K/V subspace.
>
> **Why:** GQA saves KV-cache memory and key/value projection parameters without collapsing query specialization, which is why it is the modern default.

### Question 4

Why does `create_mlm_batch` in `phases/07-transformers-deep-dive/06-bert-masked-language-modeling/code/main.py` skip positions whose token is in `SPECIAL_IDS` and set labels to `-100` elsewhere?

> [!success]- Show solution
> **Answer:** Special tokens such as `[MASK]`, `[CLS]`, and `[SEP]` should never be prediction targets, and `-100` is the standard ignore index for cross-entropy so the loss is computed only at masked positions where the original token is known.
>
> **Why:** Masking a special token would teach nonsense targets, and ignoring unmasked positions prevents the trivial copy task of predicting tokens that are still visible.

### Question 5

In `phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/code/main.py`, why is the cross-entropy target at position `i` the token `seq[i + 1]` rather than `seq[i]`?

> [!success]- Show solution
> **Answer:** A causal language model predicts the next token given the prefix. Position `i`'s logits condition on `seq[:i+1]`, so its target is `seq[i + 1]`; the loss function shifts the target sequence by one and drops the final position that has no next token.
>
> **Why:** Self-prediction would let the model cheat through the input embedding; shift-by-one is the defining training signal of causal LMs.

### Question 6

Why does `apply_rope` produce matching dot products for `(pos_q, pos_k)` pairs with the same gap in `phases/07-transformers-deep-dive/04-positional-encoding/code/main.py`?

> [!success]- Show solution
> **Answer:** Rotation is an orthogonal transform, and rotating both vectors by the same angle leaves their dot product unchanged. Rotating the query by `m` and key by `n` is equivalent to a common rotation by `n` applied to a query rotated by `m - n`, so the inner product depends only on the relative gap `m - n`.
>
> **Why:** That property gives relative position without storing a relative-position table and is why RoPE is the default in modern decoder models.

### Question 7

A report shows `tile=4` in `tiled_softmax_dot` differs from standard attention by `2.22e-16`. Does that mean Flash Attention is an approximation?

> [!success]- Show solution
> **Answer:** No. The difference is floating-point reassociation from summing tiles separately and rescaling by `exp(m_old - m_new)`. Mathematically the running-max algorithm computes the same normalized softmax result, so it is exact up to floating-point rounding.
>
> **Why:** Flash Attention's win is avoiding HBM materialization, not approximating the math; a genuine approximation would show a much larger, systematic error.

### Question 8

A team deploys a dense 70B model with full MHA at 128K context and sees batch size collapse to 1. Which two repo-grounded changes from phase 7 reduce KV memory the most, and what does each trade away?

> [!success]- Show solution
> **Answer:** First, switch attention to GQA or MLA: `03-multi-head-attention/code/main.py` shows GQA shrinking cache elements by `n_heads / n_kv_heads`, and `12-kv-cache-flash-attention/code/main.py` models the resulting cache table. Second, replace most layers with sliding-window attention as in `15-attention-variants/code/main.py`, which shrinks per-layer cache from `O(N)` to `O(W)` at the cost of local-only retrieval unless global layers are interleaved. GQA trades a small amount of per-head expressivity; SWA trades long-range recall in local layers.
>
> **Why:** At 128K the KV cache, not weights, dominates memory; sharing or compressing K/V and bounding the window attack that term directly.

## References

[1] Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Introduces the transformer, scaled dot-product and multi-head attention, and sinusoidal positional encoding.

[2] Su, J., Lu, Y., Pan, S., et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — Introduces rotary positional embeddings and their relative-distance dot-product property implemented in `04-positional-encoding`.

[3] Ainslie, J., Lee-Thorp, J., de Jong, M., et al. (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — Introduces grouped-query attention and its KV-cache reduction modeled in `03-multi-head-attention`.

[4] Zhang, B., & Sennrich, R. (2019). *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — Introduces RMSNorm used in the modern pre-norm block.

[5] Shazeer, N. (2020). *GLU Variants Improve Transformer.* arXiv:2002.05202. https://arxiv.org/abs/2002.05202 — Introduces SwiGLU and related gated feed-forward variants in `ffn_swiglu`.

[6] Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2018). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — Introduces bidirectional masked language modeling and the encoder-only specialization.

[7] Brown, T. B., Mann, B., Ryder, N., et al. (2020). *Language Models are Few-Shot Learners.* arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — Scaling study of decoder-only causal language models and few-shot prompting.

[8] Dosovitskiy, A., Beyer, L., Kolesnikov, A., et al. (2020). *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.* arXiv:2010.11929. https://arxiv.org/abs/2010.11929 — Introduces the Vision Transformer patch-token front end implemented in `09-vision-transformers`.

[9] DeepSeek-AI, Liu, A., Feng, B., et al. (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model.* arXiv:2405.04434. https://arxiv.org/abs/2405.04434 — Introduces multi-head latent attention and the called-out MoE architecture families.

[10] Kaplan, J., McCandlish, S., Henighan, T., et al. (2020). *Scaling Laws for Neural Language Models.* arXiv:2001.08361. https://arxiv.org/abs/2001.08361 — Establishes power-law scaling of language-model loss with parameters, data, and compute.

[11] Hoffmann, J., Borgeaud, S., Mensch, A., et al. (2022). *Training Compute-Optimal Large Language Models.* arXiv:2203.15556. https://arxiv.org/abs/2203.15556 — Chinchilla scaling fit and the compute-optimal token-per-parameter frontier implemented in `13-scaling-laws`.

[12] Dao, T., Fu, D. Y., Ermon, S., et al. (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — IO-aware tiled exact attention that avoids materializing the quadratic score matrix.

[13] Dao, T. (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — Improves FlashAttention parallelism and work partitioning for modern accelerators.

[14] Leviathan, Y., Kalman, M., & Matias, Y. (2022). *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. https://arxiv.org/abs/2211.17192 — Introduces speculative sampling with exact distribution preservation implemented in `16-speculative-decoding`.

[15] Holtzman, A., Buys, J., Du, L., et al. (2019). *The Curious Case of Neural Text Degeneration.* arXiv:1904.09751. https://arxiv.org/abs/1904.09751 — Identifies greedy and beam decoding degeneration and motivates nucleus (top-p) sampling.

[16] DeepSeek-AI, Liu, A., Feng, B., et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — Documents the auxiliary-loss-free load-balancing router bias implemented in `11-mixture-of-experts`.

---

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow|02 — Generative models: VAE, GAN, diffusion, and flow]] builds on these attention and latent representations to cover the generative-model families.
