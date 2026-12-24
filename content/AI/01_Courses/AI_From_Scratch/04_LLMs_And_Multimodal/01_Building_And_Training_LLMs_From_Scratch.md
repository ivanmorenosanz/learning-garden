---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6"
  - "https://github.com/rohitg00/ai-engineering-from-scratch — phases/10-llms-from-scratch (lessons 01–22, 25, 34)"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Sennrich, Haddow & Birch (2015), Neural Machine Translation of Rare Words with Subword Units, arXiv:1508.07909"
  - "Hoffmann et al. (2022), Training Compute-Optimal Large Language Models, arXiv:2203.15556"
  - "Ouyang et al. (2022), Training language models to follow instructions with human feedback, arXiv:2203.02155"
  - "Rafailov et al. (2023), Direct Preference Optimization, arXiv:2305.18290"
  - "Leviathan, Kalman & Matias (2022), Fast Inference from Transformers via Speculative Decoding, arXiv:2211.17192"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and embeddings]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - llm
  - tokenization
  - pre-training
  - alignment
  - quantization
  - inference
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Building and training LLMs from scratch

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI|Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI]] · Prev: [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations|03 — Reinforcement learning and post-training foundations]] · Next: [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]]

> [!abstract] Abstract
> A production large language model is not a single algorithm but a chain of typed artifacts: a learned tokenizer merge table, a deduplicated and packed token dataset, a pretrained transformer checkpoint, preference or instruction data, an alignment checkpoint, an evaluation report, and quantized serving weights [1][2][5]. This chapter reconstructs that chain from the repository's `phases/10-llms-from-scratch` lessons, beginning with byte-level BPE tokenization [2] and a plain-NumPy GPT-2 Small, then moving through distributed memory accounting, masked SFT, RLHF and DPO [6][7], quantization, continuous batching, speculative decoding [8], and modern architecture variants such as RMSNorm, RoPE, GQA, and mixture-of-experts. Across every stage the empirical pattern is the same: downstream quality inherits the contract failures of upstream artifacts, and the evaluation gate is the only defense against silent regressions.

**In one sentence:** This chapter walks the entire LLM lifecycle — from turning raw text into token IDs and pretraining a GPT-2-style model, through distributed training, alignment, quantization, and modern architecture variants, to the final service endpoint.

**If you remember only one thing:** Every stage in an LLM pipeline is a contract between artifacts — the tokenizer's merge table, the packed dataset, the checkpoint, the preference model, the eval report, and the quantized weights — and every downstream stage inherits the failures of the stage before it.

> [!info] New to LLMs?
> Think of building an LLM as running a bakery with a strict supply chain. The tokenizer is the knife that cuts text into uniform pieces; the data pipeline is the flour-cleaning step; pretraining is baking millions of loaves; alignment is the taste panel that discards bad recipes; quantization is shrink-wrapping for shipping; and serving is the counter where customers wait. If the knife cuts badly or a bad batch slips past the panel, no amount of counter speed fixes the loaf.

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|01 — Transformers, attention, and scaling]] — queries, keys, values, causal masking, and transformer blocks.
- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations|03 — Reinforcement learning and post-training foundations]] — policy gradients, PPO, and reward modeling.
- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models|03 — NLP tokenization and pre-transformer models]] — normalization, subwords, and corpus statistics.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] — cross-entropy, KL divergence, and matrix shapes.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|03 — Classical ML and evaluation]] — accuracy, precision, recall, and calibration intuition.

## Theory anchors

Deep theory and math live in the canonical atomic concepts and the book-length build tracks; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and embeddings]]
- [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]
- [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]
- [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE|Build LLM — BPE and data]] · [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA|Build LLM — instruction finetuning and LoRA]]
- [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|Build Reasoning Model — RLVR and GRPO]]

```mermaid
flowchart LR
    A["Raw corpus"] --> B["Clean and quality filter"]
    B --> C["MinHash plus LSH dedup"]
    C --> D["Byte-level tokenizer"]
    D --> E["Pack sequences"]
    E --> F["MiniGPT pretraining loop"]
    F --> G["SFT masked loss"]
    G --> H["Preference alignment (RLHF, DPO, CAI)"]
    H --> I["Eval gate"]
    I --> J["Quantize and serve"]
```

*Figure 1: The end-to-end LLM artifact chain in phase 10. Each arrow is a typed contract between stages; a failure in an earlier artifact propagates through every later arrow unless an explicit gate catches it [1][5].*

## 1. Tokenization: from raw text to integer IDs

A language model never reads characters or words; it reads integer token IDs. The tokenizer is the first model artifact and the one that silently sets the ceiling on context efficiency, multilingual quality, and API cost. The repository starts with a minimal BPE implementation and then rebuilds it as a production-grade tokenizer.

### Why subword tokenization wins

Word-level tokenization needs an unbounded vocabulary and leaks `[UNK]` tokens whenever it meets a new word. Character-level tokenization never produces `[UNK]`, but it inflates sequences dramatically: a sentence becomes dozens of tokens and forces the model to learn spelling. Subword tokenization sits between them: frequent words stay whole, rare words decompose into meaningful pieces, and unknown tokens essentially disappear [2].

| Algorithm | Merge criterion | Typical user | Vocabulary |
| --- | --- | --- | --- |
| BPE | Pair frequency `count(A, B)` | GPT-2, GPT-3, GPT-4 | 50,257 to 200,019 |
| Byte-level BPE | Pair frequency over raw bytes 0–255 | GPT-2, GPT-4, GPT-4o, Llama 3 | 50,257 to 200,019 |
| WordPiece | Likelihood gain `count(AB) / (count(A) * count(B))` | BERT family | 30,522 |
| SentencePiece | BPE merges or Unigram pruning on raw text | Llama 2, T5 | 32,000 |

*Table 1: Four subword tokenizer families and their merge criteria. Byte-level BPE starts from all 256 bytes, so any language, code snippet, or emoji is representable without an unknown token [2].*

**Bad:**

```text
Start from words; any unseen word becomes [UNK] and the model never learns its meaning.
```

**Good:**

```text
Start from 256 raw bytes; merge the most frequent adjacent byte pair until the vocabulary target is reached.
```

Every merge in the learned table is itself a rule: encoding new text applies the merges in the order they were learned. That makes the merge table a permanent artifact tied to the corpus that produced it. The repo's toy implementation lives in `phases/10-llms-from-scratch/01-tokenizers/code/bpe.py` and `code/main.py`: `BPETokenizer.train(text, num_merges)` starts from `list(text.encode("utf-8"))`, computes adjacent pair counts in `_get_pairs`, selects `best_pair = max(pairs, key=pairs.get)`, and calls `_merge_pair(tokens, pair, new_token)`. `encode` replays the learned merges; `decode` joins byte vocabulary entries and decodes UTF-8 with `errors="replace"`. `main.py` compares tokenizers through `compression_ratio(tokenizer, text)` and `vocabulary_stats(tokenizer, texts)` and runs `demo_char_tokenizer`, `demo_bpe_training`, `demo_encode_decode`, `demo_tiktoken_comparison`, and `demo_vocabulary_analysis`.

A toy BPE fails in production for three concrete reasons: it runs on raw characters rather than bytes, it has no pre-tokenization step, and it threads special tokens through the merge pipeline. `phases/10-llms-from-scratch/02-building-a-tokenizer/code/main.py` addresses all three:

1. **Byte-level encoding** — the base vocabulary is 256 bytes, so any UTF-8 input is representable.
2. **Pre-tokenization** — `pre_tokenize(text)` splits at regex boundaries before merges, so merges never cross word or whitespace boundaries.
3. **Special tokens** — `SpecialTokenHandler` reserves IDs for `[BOS]`, `[EOS]`, `[PAD]`, and chat-template markers that never participate in merges.
4. **Full tokenizer class** — `ProductionTokenizer` chains normalization, special-token splitting, pre-tokenization, `apply_merge(byte_seq, pair, new_id)`, and ID mapping.

Chat templates are the part that bites production teams most often: a model does not see `{"role": "user", ...}` as JSON, it sees the flattened token sequence the template produces. The multilingual test in the lesson is a reminder that tokenization efficiency is not uniform across languages — the same sentence can cost several times more tokens in another script.

> [!question]- Think first: why does a byte-level BPE tokenizer need pre-tokenization at all if every byte is already in the base vocabulary?
> **Solution:** Without pre-tokenization, BPE merges can stretch across word boundaries and produce tokens like `"the cat"` that waste vocabulary on phrases and generalize poorly to new text. Pre-tokenization constrains merges to locally coherent chunks so the vocabulary learns reusable morphemes instead of arbitrary cross-word strings.


Before moving on, test the claim above against the next checkpoint.

> [!tip] Expert corner: the vocabulary size is a memory-versus-sequence trade-off
> A larger vocabulary shortens sequences and improves throughput, but it grows the embedding matrix and the output head. A smaller vocabulary makes each sequence longer, burns attention budget, and multiplies inference cost per document. The repo's lesson 01 shows this trade-off explicitly through compression ratio and vocabulary statistics.

| Lesson | Key file | Entry points to inspect |
| --- | --- | --- |
| `01-tokenizers` | `phases/10-llms-from-scratch/01-tokenizers/code/bpe.py` | `BPETokenizer`, `demo_bpe`, `demo_tiktoken` |
| `01-tokenizers` | `phases/10-llms-from-scratch/01-tokenizers/code/main.py` | `CharTokenizer`, `compression_ratio`, `vocabulary_stats` |
| `02-building-a-tokenizer` | `phases/10-llms-from-scratch/02-building-a-tokenizer/code/main.py` | `pre_tokenize`, `apply_merge`, `SpecialTokenHandler`, `ProductionTokenizer` |
| `02-building-a-tokenizer` | `phases/10-llms-from-scratch/02-building-a-tokenizer/code/main.ts` | `preTokenize`, `SpecialTokenHandler`, `ProductionTokenizer` |

*Table 2: Repository walkthrough for the tokenizer lessons. The Rust file `01-tokenizers/code/bpe.rs` is the speed reference: production tokenizers are written in Rust or C++.*

## 2. Data pipelines, pretraining, and distributed training

Once text becomes token IDs, the next contract is the training dataset and the model that consumes it. This section covers data cleaning and deduplication, sequence packing, the MiniGPT architecture and training loop, the memory math of distributed training, and gradient checkpointing.

### Data cleaning, MinHash deduplication, and sequence packing

`phases/10-llms-from-scratch/03-data-pipelines/code/main.py` builds a data pipeline from scratch. `clean_text` removes boilerplate and normalizes Unicode. `quality_filter(text, min_words=50, max_ratio_caps=0.3, max_ratio_special=0.1)` drops documents that look like navigation menus, listing spam, or symbol soup.

Deduplication uses MinHash with LSH:

1. `get_shingles(text, k=5)` turns each document into a set of 5-gram shingles.
2. `minhash_signature(shingles, num_hashes=128)` computes a fixed-size signature that approximates Jaccard similarity.
3. `lsh_buckets(signature, bands=16)` partitions the signature into bands so near-duplicates collide in the same bucket without comparing every pair.
4. `deduplicate(documents, threshold=0.8, num_hashes=128, bands=16)` verifies candidate pairs with exact similarity and keeps one copy.

Tokenization produces a flat stream of token IDs. Padding every document to the maximum length wastes compute, so `pack_sequences(token_ids, seq_length, pad_id=0)` concatenates documents into fixed-length sequences. Below roughly 90% sequence utilization, packing is wasting training compute on padding.

> [!note] Formal definition
> **Compute-optimal scaling.** For a fixed training compute budget $C$ and model parameter count $N$ trained on $D$ tokens, Kaplan-style scaling gives loss $L(N, D)$ decreasing as power laws in both $N$ and $D$ [3]. The Chinchilla result refines the allocation to approximately
> $$N^* \propto C^{0.5}, \qquad D^* \propto C^{0.5}, \qquad D^*/N^* \approx 20\text{ tokens per parameter}.$$
> Here $N$ is non-embedding parameter count, $D$ is training tokens, and $C \approx 6ND$ is the standard FLOP estimate for dense transformer training.

Chinchilla is a warning against parameter-first thinking: for a fixed compute budget, model size and training tokens should scale together; a 70B model trained on 1.4T tokens outperformed Gopher-era 280B models trained on far less data [4]. Later models such as Llama 3 deliberately overtrain beyond the compute-optimal ratio because the smaller serving model is cheaper forever.

### MiniGPT: GPT-2 Small in plain NumPy

`phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/main.py` implements the GPT-2 architecture without a framework. The classes are deliberately explicit:

- `Embedding` holds `token_embed` and `pos_embed` and adds them in `forward`.
- `LayerNorm` normalizes over the feature dimension with learnable `gamma` and `beta`.
- `MultiHeadAttention` projects `Q`, `K`, and `V`, splits into heads, applies the causal mask, and scales scores by `1 / sqrt(head_dim)`.
- `FeedForward` is the expand-contract MLP (4x hidden width in GPT-2).
- `TransformerBlock` composes pre-norm attention and feed-forward layers.
- `MiniGPT` stacks the blocks, applies the final norm, and projects to vocabulary logits.

The backward pass is hand-written through `layernorm_backward` and `ffn_backward`, with `cross_entropy_loss(logits, targets)` and `generate(model, prompt_tokens, max_new_tokens, temperature=0.8)`. `parameter_breakdown()` and `memory_estimate()` connect the architecture to the real GPT-2 Small numbers: 124,438,272 parameters across 12 layers, 12 heads, 768 embedding dimensions, a 50,257-token vocabulary, and a 1,024-token context. Weight tying between the input embedding and the output head saves roughly 38M parameters, and the 0.02 initialization scale comes from the GPT-2 paper.

Two inference facts anchor everything later in this chapter. First, the KV cache stores `2 (K + V) x 12 layers x 12 heads x 64 dims = 18,432` values per token, about 75 MB for a 1,024-token sequence in FP32 — and grows past 10 GB per sequence for Llama 3 405B [5]. Second, prefill processes the prompt in parallel and is compute-bound; decode generates one token at a time and is memory-bound.

> [!question]- Think first: why does `MultiHeadAttention.forward` divide scores by `sqrt(head_dim)` before the softmax, and why does adding a constant to scores not change the result?
> **Solution:** Dividing by `sqrt(head_dim)` keeps dot products from growing with dimension, which would push softmax into saturated regions where gradients are nearly zero. Subtracting the row maximum before exponentiation is a numerical-stability shift: `softmax(x - c) = softmax(x)` for any constant `c`, but it prevents overflow.

### Distributed training: data, tensor, pipeline, and sharding

`phases/10-llms-from-scratch/05-scaling-distributed/code/main.py` simulates the core parallelism strategies so communication cost becomes visible:

| Strategy | Function in `code/main.py` | What it splits | Main cost |
| --- | --- | --- | --- |
| Data parallelism | `simulate_data_parallelism` | Batch across GPUs, average gradients | All-reduce of gradients per step |
| Tensor parallelism | `simulate_tensor_parallelism` | Weight matrix columns across GPUs | All-reduce or all-gather of activations |
| Pipeline parallelism | `simulate_pipeline_parallelism` | Layers into stages | Pipeline bubbles between stages |
| Sharded data (FSDP/ZeRO) | `memory_calculator`, `mixed_precision_comparison` | Parameters, gradients, optimizer states | Communication and gather overhead |
| Cost and comms | `communication_volume_calculator`, `training_cost_estimator` | Budget and bandwidth estimates | Total volume and time |

*Table 3: Parallelism strategies modeled in lesson 05. Megatron-LM combines data, tensor, and pipeline axes into "3D parallelism" [9], while ZeRO/FSDP shard parameters, gradients, and optimizer states across ranks [10].*

The memory math is worth memorizing. A 7B model in FP16 needs 14 GB for weights, 14 GB for gradients, and two Adam moment copies of 14 GB each — 56 GB before activations.

> [!warning] Technical rigor note — 8P lower bound versus 16P mixed precision
> The `56GB` result for a 7B model is the simplified `8P` convention (2 bytes each for weights, gradients, and two Adam moments). In practice, BF16 mixed precision with an FP32 master copy of weights and optimizer states uses the `16P` convention — roughly 112 GB for 7B before activations. Treat `56GB` as a lower bound, budget activations and master weights explicitly, and see [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]].

At 70B, weights alone are 140 GB, so two 80 GB GPUs are needed before optimizer state or activations. FSDP and DeepSpeed ZeRO shard parameters, gradients, and optimizer states across ranks; tensor and pipeline parallelism split computation itself [9][10]. Mixed precision is the other lever: BF16 preserves FP32's 8-bit exponent range with a 7-bit mantissa, while FP8 has two flavors, E4M3 (4 exponent, 3 mantissa) for inference weights and activations and E5M2 (5 exponent, 2 mantissa) for gradients.

### Gradient checkpointing: trading compute for activation memory

`phases/10-llms-from-scratch/34-gradient-checkpointing/code/main.py` builds the memory-saving mechanism in NumPy. `model_forward` keeps the activation list; `model_forward_checkpointed(x, params, k=4)` stores a checkpoint every `k` segments and recomputes missing ones during `model_backward_checkpointed`. The cost helpers are `checkpoint_cost`, `activation_memory_mb`, `memory_after_checkpoint`, `optimal_segment`, and `should_recompute`.

With `d=8192, L=8192, B=1`, activations are about 805M values or 1.6 GB per layer in BF16, over 100 GB for a 64-layer model before softmax intermediates. Naive checkpointing every segment costs roughly 33% more forward FLOPs; the original $O(\sqrt{L})$ recipe checkpoints every $\sqrt{L}$ layers (8 checkpoints for $L=64$); selective checkpointing keeps cheap-to-store activations and recomputes only expensive attention intermediates, saving roughly 5x memory for under 5% FLOP overhead. `verify_equivalence` confirms that checkpointed backwards reproduces uncheckpointed gradients.

```python
# Core of phases/10-llms-from-scratch/34-gradient-checkpointing/code/main.py
def model_forward_checkpointed(x, params, k=4):
    """Store one activation every k segments; recompute the rest in backward."""
    checkpoints = [x]
    for i, layer in enumerate(params):
        x = layer(x)
        if (i + 1) % k == 0:
            checkpoints.append(x)
    return x, checkpoints
```

```bash
python3 phases/10-llms-from-scratch/03-data-pipelines/code/main.py
python3 phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/main.py
python3 phases/10-llms-from-scratch/05-scaling-distributed/code/main.py
python3 phases/10-llms-from-scratch/34-gradient-checkpointing/code/main.py
```

## 3. Post-training: SFT, RLHF, DPO, Constitutional AI, and evaluation

Pretraining produces a next-token predictor, not an assistant [6]. Post-training turns that predictor into something that follows instructions, prefers better answers, and can be evaluated. The repo implements each step on top of the same `MiniGPT` backbone.

### Instruction tuning with a masked loss

`phases/10-llms-from-scratch/06-instruction-tuning-sft/code/main.py` builds an instruction dataset and tokenizes pairs with `tokenize_instruction_pair(instruction, response, vocab_size=256)`. The crucial function is `create_loss_mask(tokens)`: the mask is zero on prompt tokens and one on response tokens. `masked_cross_entropy_loss(logits, targets, loss_mask)` applies the mask before averaging, `sft_train` runs the optimizer loop, and `generate_response` samples replies. `evaluate_instruction_following` checks whether responses match expected instructions, while `measure_forgetting` checks general-language drift.

> [!note] Formal definition
> **Masked SFT objective.** Given a prompt $x$ and response $y$, the instruction-tuning loss maximizes the response likelihood only:
> $$\mathcal{L}_{\text{SFT}}(\theta) = -\sum_{t=1}^{|y|} \log \pi_\theta(y_t \mid x, y_{<t}),$$
> where $x$ is the prompt token sequence, $y_t$ is the $t$-th response token, and prompt positions carry weight zero in the token-level cross-entropy mask.

The lesson's mitigation for forgetting is data mixing: mix a small percentage (2–5%) of raw pretraining text into SFT batches so the model keeps general capabilities. Alpaca showed that 52,000 instruction–response pairs cost only $600 to generate and still produced a usable assistant, and a 7B model fine-tuned on 10,000 high-quality pairs takes roughly an hour on one A100 80GB at about 3,000 tokens per second.

### RLHF: reward model plus PPO

`phases/10-llms-from-scratch/07-rlhf/code/main.py` implements the three-stage RLHF recipe: SFT model, reward model, and policy optimization [6].

1. `RewardModel` scores a prompt–response pair.
2. `bradley_terry_loss(reward_preferred, reward_rejected)` trains the reward model on pairwise preferences using $P(\text{win}) = \sigma(r(A) - r(B))$.
3. `ppo_training` optimizes the policy with PPO's clipped surrogate objective (ratio clipped to $[1-\epsilon, 1+\epsilon]$, $\epsilon \approx 0.2$) and a KL penalty $\beta\,\mathrm{KL}(\pi_\theta \,\|\, \pi_{\text{ref}})$ against the frozen SFT model [6][11].
4. `compute_kl_divergence`, `copy_model_weights`, `generate_response`, and `compare_models` make the KL leash and policy–reference relationship concrete.

InstructGPT reference values calibrate the recipe: learning rate `1.5e-5`, KL coefficient `beta = 0.02`, 256K prompt–response episodes, and 4 PPO epochs per batch [6]. Reward hacking is the failure mode to watch: too little KL penalty (`beta = 0.001`) lets the policy exploit reward-model flaws while drifting from natural language; too much (`beta = 0.5`) means the policy barely moves.

### DPO: skip the reward model

`phases/10-llms-from-scratch/08-dpo/code/main.py` reuses `MiniGPT`, `LayerNorm`, `Embedding`, and `TransformerBlock` from the pretraining lesson via `sys.path` insertion. The RLHF objective has a closed-form optimal policy, and substituting it into the Bradley–Terry objective cancels the partition function $Z(x)$ because both responses condition on the same prompt [7]. What remains is the DPO loss:

$$
\mathcal{L}_{\text{DPO}}(\theta) = -\log \sigma\!\left(\beta \log \frac{\pi_\theta(y_w\mid x)}{\pi_{\text{ref}}(y_w\mid x)} - \beta \log \frac{\pi_\theta(y_l\mid x)}{\pi_{\text{ref}}(y_l\mid x)}\right)
$$

Here $y_w$ and $y_l$ are the preferred and rejected responses, $\pi_{\text{ref}}$ is the frozen reference policy, and $\beta$ controls how far the policy may move from the reference. The code pieces are `compute_sequence_log_prob`, `dpo_loss`, `dpo_train`, `sigmoid`, `evaluate_preference_accuracy`, `analyze_implicit_rewards`, and `beta_sensitivity_analysis`. The family beyond DPO — KTO, ORPO, and SimPO — are variations on the same preference-optimization theme.

### Constitutional AI, GRPO, and self-improvement

`phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/code/main.py` replaces human preference labels with a written constitution and model self-critique: `cai_stage_one(prompts_and_responses)` runs `critique(response, principle)` then `revise(response, critique_result)`. `reward_math` and `reward_format` give rule-based rewards; `group_relative_advantage(rewards)` and `grpo_step` implement GRPO: sample a group of responses per prompt (typically 16 or 64), score them, normalize rewards within the group to produce advantages, and update without a value network. GRPO removes PPO's value function — a second model the size of the policy — which is one reason group-relative optimization became the default for reasoning-model RL [12]; the deeper treatment lives in [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|RLVR and GRPO]].

### Evaluation: perplexity, LLM-as-judge, and ELO

`phases/10-llms-from-scratch/10-evaluation/code/main.py` is a compact eval harness: `EvalCase` and `EvalSuite` define test cases; `exact_match` and `token_f1` are deterministic string metrics; `llm_judge_simulated` models rubric-based grading; `ELOTracker` ranks models from pairwise wins; `perplexity(log_probs)` computes $\exp(\text{mean NLL})$ as a health check; `summarize_results(results, threshold=0.8)` aggregates pass rates. The lesson's main warning is Goodhart's Law: once a benchmark becomes a target, models are optimized against it rather than the underlying capability. The only eval that matters is your eval, built from your task's inputs and expected outputs, with roughly 50 cases for a prototype and 200+ for production.

> [!question]- Think first: why does `create_loss_mask` zero out prompt tokens instead of computing loss on the whole sequence?
> **Solution:** The objective of SFT is to learn the assistant's response behavior, not to memorize the user's instructions. Masking prompt tokens keeps gradients focused on response tokens and prevents the model from wasting capacity on prompt reproduction. It also keeps loss comparable across examples with different prompt lengths.


The next checkpoint isolates a failure mode of the mechanism just described.

> [!important] DPO is not "RLHF without data"
> DPO still needs high-quality preference pairs — a chosen and a rejected response for the same prompt. What it removes is the separate reward-model training stage and the PPO optimization loop, not the preference supervision. Weak preference data produces weak DPO models just as surely as it produces a weak reward model.

```bash
python3 phases/10-llms-from-scratch/06-instruction-tuning-sft/code/main.py
python3 phases/10-llms-from-scratch/07-rlhf/code/main.py
python3 phases/10-llms-from-scratch/08-dpo/code/main.py
python3 phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/code/main.py
python3 phases/10-llms-from-scratch/10-evaluation/code/main.py
```

## 4. Inference optimization, quantization, and speculative decoding

Pretraining and alignment produce weights; serving joins compute, memory, and latency. This section explains why decode is memory-bound, how the KV cache and batching schedulers exploit that, how lower-precision formats shrink memory, and how speculative decoding turns one verification pass into several tokens.

### Quantization: bit formats and scaling strategies

`phases/10-llms-from-scratch/11-quantization/code/main.py` demonstrates both number formats and error math: `float_to_fp32_bits`, `float_to_fp16_bits`, `float_to_bf16_bits`, and `simulate_fp8_e4m3`; `quantize_symmetric(tensor, num_bits=8)` / `dequantize_symmetric`; `quantize_per_channel` / `dequantize_per_channel`; `quantize_asymmetric` / `dequantize_asymmetric`; `quantization_error`, `compare_quantization_methods`, `bit_width_sweep`, and `sensitivity_experiment`; `simulated_gptq` and `simulated_awq`; `memory_calculator` and `print_memory_table`.

A 70B model in FP16 needs 140 GB; FP8 halves that to 70 GB so it fits one 80 GB GPU; INT4 brings it to 35 GB. Per-channel scaling matters because one scale for the whole matrix crushes small-magnitude channels. GPTQ uses a calibration set (typically around 128 examples) and second-order information to quantize sensitive weights carefully; AWQ finds the roughly 1% of salient weights that multiply with large activation outliers and rescales them before quantization, typically 1.5–2x faster to apply. GGUF is the self-contained file format used by `llama.cpp`, mixing bit widths by layer, with `Q4_K_M` a common balanced variant. Weights tolerate quantization best; activations are more fragile because of outliers; KV caches can also be quantized with care. PTQ is cheap for INT8/FP8 and works for INT4 when guided by GPTQ or AWQ; QAT recovers more quality at much higher compute.

### Inference optimization: batching, paged memory, and prefix reuse

`phases/10-llms-from-scratch/12-inference-optimization/code/main.py` makes serving mechanics visible: `KVCache` preallocates `k_cache` and `v_cache` arrays per layer with `memory_bytes` and `used_bytes`; `scaled_dot_product_attention` and `MultiHeadAttention` consume the cache; `Request` models prompt length, output length, and arrival timing; `simulate_static_batching` and `simulate_continuous_batching` compare fixed batches with iteration-level admission; `TrieNode` and `PrefixCache` share common prefixes across requests; `DraftModel`, `TargetModel`, `speculative_decode`, `kv_cache_memory`, and `memory_budget` connect KV sizing to speculation.

Static batching leaves GPUs idle whenever a user waits for the next token, while continuous batching and PagedAttention keep the GPU busy and can sustain roughly 15–25 tokens per second per user at 100 concurrent requests on 4xA100-80GB for Llama 3 70B — compared with roughly 5 TPS/user without those optimizations [13][14]. PagedAttention stores KV cache in fixed-size pages so sequences do not need contiguous memory and fragmentation disappears [13]. Prefix caching is valuable for fixed system prompts and few-shot prefixes.

### Word-level speculation: the rejection rule and EAGLE-3

`phases/10-llms-from-scratch/15-speculative-decoding-eagle3/code/main.py` and `phases/10-llms-from-scratch/25-speculative-decoding/code/main.py` present two views of the same idea [8]. The smaller draft model $p$ proposes $N$ tokens; the target model $q$ scores all $N$ positions in one parallel forward pass. A proposed token is accepted with probability $\min(1, q(x)/p(x))$; on rejection the replacement is sampled from the residual distribution $\operatorname{normalize}(\max(0, q - p))$; on full acceptance a bonus token is sampled from the target. `residual(p, q)`, `spec_step`, `KVBuffer` with `extend` and `truncate_to`, `distribution_check`, `chi_square`, `measure_alpha`, `expected_tokens_per_verify`, and `wall_time_per_token` implement and validate the math.

> [!note] Formal definition
> **Expected acceptance in speculative decoding.** With per-token acceptance probability $\alpha$ and $N$ drafted tokens, the expected number of tokens produced per target verification pass is
> $$\mathbb{E}[\text{tokens}] = \frac{1 - \alpha^{N+1}}{1 - \alpha}.$$
> Here $\alpha \in [0,1]$ is the acceptance rate of the draft under the rejection rule, $N$ is the draft length, and the extra $+1$ in the exponent counts the bonus token when the whole draft survives. With $\alpha = 0.8$ and $N = 4$, the expectation is about 3.36 tokens per target forward pass.

Expected wall time per accepted token is approximately $(Nc + 1)/\mathbb{E}[\text{accepted}]$, where $c$ is the draft-to-verifier cost ratio; optimal $N$ depends on both $\alpha$ and $c$. EAGLE-3 changes the draft from a smaller copy of the verifier into a tiny purpose-built network; EAGLE-1 and EAGLE-2 trained the draft to predict verifier hidden states, while EAGLE-3 trains directly on token prediction and adds a training-time test loop that aligns training and inference behavior. `build_tree`, `tree_attention_mask`, and `validate_tree_mask` in lesson 25 show the tree-drafting alternative: draft a tree of candidate continuations and verify it with a tree attention mask.

> [!question]- Think first: why is a single rejection-sampling rule enough to preserve the target model's output distribution exactly, even when the draft model is bad?
> **Solution:** For any token, the acceptance probability `min(1, q/p)` cancels the draft's bias. The probability mass that is rejected is exactly the excess mass of `p` over `q`; sampling the replacement from the residual `(q - p)_+` restores the target's distribution. A bad draft lowers the acceptance rate and speedup, but it cannot change the distribution, which is why speculative decoding is called lossless.

```bash
python3 phases/10-llms-from-scratch/11-quantization/code/main.py
python3 phases/10-llms-from-scratch/12-inference-optimization/code/main.py
python3 phases/10-llms-from-scratch/15-speculative-decoding-eagle3/code/main.py
python3 phases/10-llms-from-scratch/25-speculative-decoding/code/main.py
```

The serving-side systems view of these same mechanisms lives in [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering]].

## 5. Modern open architectures: the six knobs and the 2026 variants

`phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/code/main.py` reads open-model configs and derives parameter counts and KV cache sizes through `Breakdown`, `attention_scheme`, `head_dim`, `attention_params_per_layer`, `layer_types`, `cached_tokens_per_layer`, `mlp_params`, `mlp_params_per_layer`, `layer_norm_params_per_layer`, `analyze`, `print_breakdown`, and `fmt_bytes`. The point is that frontier open models are GPT-2 plus five or six concrete changes [1]:

1. **RMSNorm** instead of LayerNorm — renormalizes $\hat{x} = x / \sqrt{\|\mathbf{x}\|_2^2/d}$ without mean subtraction [15].
2. **RoPE** instead of learned absolute position embeddings — rotates query/key pairs by position-dependent angles [16].
3. **SwiGLU** instead of GELU MLP — gated linear units with a SiLU gate improve quality at equal parameters [17].
4. **Grouped-query attention (GQA) or multi-head latent attention (MLA)** instead of full MHA — Llama 3 8B's 32 query heads with 8 KV heads cuts the KV cache by 4x [18].
5. **Mixture-of-Experts (MoE)** instead of a dense MLP — routes each token to top-$k$ experts out of many [19][20].
6. **Pre-norm** stays the same.

`phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/code/test_main.py` tests parameter counts, KV cache math, layer-type validation, and formatting.

### Attention and capacity variants

- **Differential Attention V2** (`phases/10-llms-from-scratch/16-differential-attention-v2/code/main.py`): `diff_attention` splits `Q` and `K` into two halves, computes two softmax attention maps, and subtracts one from the other with a learned `lambda`, cancelling the small noise floor standard attention spreads over non-matching tokens. `build_signal_plus_noise`, `snr`, `standard_attention`, `attention_params_baseline`, `attention_params_diff_v1`, `attention_params_diff_v2`, and `compute_param_diff` quantify signal-to-noise and parameter cost. V2 doubles query heads while keeping KV heads fixed and projects the extra dimension back down.
- **Native Sparse Attention (NSA)** (`phases/10-llms-from-scratch/17-native-sparse-attention/code/main.py`): three parallel branches — compressed coarse-grained tokens (`compress_mean`), top-k selected fine-grained blocks (`top_k_blocks`, `fine_grained_keys`), and a sliding window (`sliding_window`) — are combined by a learned gate (`gate`, `NSAConfig`, `nsa_step`). `count_full_attention` and `count_nsa` compare attention budgets. At 64k tokens attention can take 70–80% of decode latency; NSA's sparse pattern is differentiable, so the model trains with it end to end.
- **Multi-Token Prediction (MTP)** (`phases/10-llms-from-scratch/18-multi-token-prediction/code/main.py`): `MTPModule`, `mtp_forward`, `mtp_loss`, `shared_head_logits`, and `count_parameters` predict several future tokens through sequential depth modules sharing the embedding table and output head. DeepSeek-V3 adds roughly 14B extra MTP parameters on top of a 671B model; the dense training signal improves the backbone, and trained MTP heads can act as speculative drafters at inference [20].

### DeepSeek-V3, DualPipe, Jamba, and Hogwild inference

`phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/code/main.py` contains a `DEEPSEEK_V3` config and functions `mla_attention_params`, `swiglu_mlp_params`, `router_params`, `rmsnorm_params`, `mtp_module_params`, `compute_components`, `compute_totals`, and `print_report`: `hidden_size` 7168, 61 layers with 3 dense layers first, `intermediate_size` 18432, `moe_intermediate_size` 2048, 128 attention heads, `kv_lora_rank` 512, `q_lora_rank` 1536, 256 experts with top-8 routing plus 1 shared expert, `vocab_size` 129,280, `max_position_embeddings` 163,840, and 1 MTP module. Total parameters are 671B, active parameters per forward pass are 37B — about 5.5% active, an 18x sparsity ratio [20].

`phases/10-llms-from-scratch/19-dualpipe-parallelism/code/main.py` is a pipeline-schedule simulator: `bubble_1f1b`, `bubble_zero_bubble`, `bubble_dualpipe`, `bubble_dualpipev`, `summarize`, and `gpu_hours_recovered`. DualPipe overlaps forward and backward compute with the expert all-to-all communication those chunks trigger; DualPipeV folds the bidirectional schedule into a V shape running on a single parameter copy. At DeepSeek-V3 scale (2,048 H800 GPUs) cross-node all-to-all can reach a 1:1 compute-to-communication ratio.

`phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/code/main.py` models a hybrid architecture with `HybridConfig`, `kv_cache_bytes(ctx, bytes_per_elem)`, and `ssm_state_bytes(bytes_per_elem)`. Jamba places 1 attention layer for every 7 Mamba state-space layers, with MoE on every other block; an SSM's state evolves through learned linear dynamics $A$, input $B x_t$, and output $C h_t$, so inference needs only the previous state — constant memory and linear time. Only attention layers contribute KV cache; at 256k context the released GQA configuration brings attention KV cache down to about 4 GB alongside 52B total / 12B active parameters.

`phases/10-llms-from-scratch/22-async-hogwild-inference/code/main.py` explores another parallelism axis: `SharedCache`, `Worker`, `decide_next_category`, `run_hogwild`, and `expected_speedup(T_serial, p, c, N, steps_per_worker)` model multiple instances reading a shared KV cache. RoPE makes shared-cache inference tractable because position is tracked per token sequence rather than baked into absolute embeddings. The lesson is honest that this is experimental: speedups are modest for short work and more interesting (2.5–3x on long reasoning problems of tens of thousands of tokens) when coordination overhead amortizes [16].

> [!warning] Production trap: benchmark the end-to-end effect, not the isolated knob
> Each architecture and systems change (GQA, MLA, checkpointing, speculative drafting, quantized KV cache) shifts a different bottleneck. A model with perfect attention sparsity can still be slow if the KV cache is unquantized, the batch scheduler is static, or the draft acceptance rate collapses on your domain.

## 6. Pipeline orchestration, parallelism choices, and hands-on verification

The capstone lesson of phase 10 is `phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/main.py`. It turns the previous lessons into one manifest-driven run with four components:

| Component | Code | Responsibility |
| --- | --- | --- |
| Manifest | `Manifest`, `StageRecord`, `manifest_to_json`, `plan` | Declares stages, dependencies, gates, budgets, and records results |
| Orchestrator | `run`, `simulate_stage` | Executes stages, hashes inputs and outputs, skips completed stages |
| Artifact store | `ArtifactStore` | Stores typed artifacts by content hash (in-memory stub for S3 or an object store) |
| Eval gate | `gate` | Blocks shipping when benchmark metrics fall below thresholds or regressions appear |

*Table 4: The four components of the capstone pipeline. The flow is a hash chain: each stage has a deterministic input and output, and `plan` computes expected FLOPs ($6ND$ for dense pretraining), GPU hours, and dollar cost before the run starts.*

The pipeline's twelve stages and artifact types form a mental checklist:

| Stage range | Stage name | Artifact type |
| --- | --- | --- |
| 01–02 | Tokenizer | `vocab.json`, `merges.txt`, config, hash |
| 03 | Dataset | Shards, row count, token count, dedup stats |
| 04–05 | Pretraining | Checkpoint, config, optimizer state, step count |
| 06 | SFT | SFT checkpoint plus recipe and data mix |
| 07 | Reward model | RM checkpoint plus preference data hash |
| 08–09 | Policy / alignment | Policy checkpoint, reference hash, beta, KL budget consumed |
| 10 | Eval report | Benchmark scores, regression diffs, eval data hash |
| 11 | Quantized model | Quantized weights, calibration data, accuracy delta vs FP16 |
| 12 | Server spec | Endpoint, model hash, server config, observability hooks |

*Table 5: The twelve capstone stages and their artifact contracts. Artifact typing prevents feeding a stage-08 checkpoint into a stage-06 slot; hash verification catches corruption early; contamination checks compare eval dataset hashes and training shards for exact or 13-gram overlap.*

```mermaid
flowchart TD
    M["Manifest: stages, gates, budgets"] --> P["plan: FLOPs, GPU-hours, cost"]
    P --> R["run: execute stage and hash inputs"]
    R --> S["ArtifactStore: type and hash"]
    S --> G{"Eval gate: metrics and regressions"}
    G -->|"pass"| N["Next stage input"]
    G -->|"fail"| X["Partial manifest and nonzero exit"]
```

*Figure 2: The hash-chained orchestration loop of the capstone pipeline. A failing gate writes a partial manifest naming the stage and exits nonzero, so a reviewer can replay deterministic stages and diagnose the broken contract [1].*

Run the pipeline, open-model, and modern-architecture lessons:

```bash
python3 phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/main.py
python3 phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/code/main.py
python3 phases/10-llms-from-scratch/16-differential-attention-v2/code/main.py
python3 phases/10-llms-from-scratch/17-native-sparse-attention/code/main.py
python3 phases/10-llms-from-scratch/18-multi-token-prediction/code/main.py
python3 phases/10-llms-from-scratch/19-dualpipe-parallelism/code/main.py
python3 phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/code/main.py
python3 phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/code/main.py
python3 phases/10-llms-from-scratch/22-async-hogwild-inference/code/main.py
```

> [!info] New to post-training? Read this section as a contract, not a menu
> SFT, RLHF, DPO, and Constitutional AI are not interchangeable recipes; each produces a different artifact with different provenance. The manifest records which alignment path was used, what data hash it consumed, and which reference model anchored it, exactly the information a reviewer needs to trust a release.


Use the following question to check whether the reasoning above generalizes.

> [!question]- Think first: a pipeline run passes the eval gate but the shipped model produces garbled chat formatting. Which artifact contract is the first place to look, and why not the alignment stage?
> **Solution:** Check the tokenizer's chat template and the SFT tokenization contract first. A model sees flat token sequences produced by the chat template, so a template mismatch between training and serving changes the input distribution even when weights and eval scores are fine. Alignment cannot repair a corrupted input encoding.

## Key takeaways

- Tokenization is an architectural choice: byte-level BPE with pre-tokenization and special-token handling is the production baseline, and the learned merge table is a permanent model artifact [2].
- Data quality gates — cleaning, MinHash/LSH deduplication, and sequence packing — directly determine how much useful signal each training FLOP buys; compute-optimal scaling relates model size and tokens as $D^*/N^* \approx 20$ [3][4].
- GPT-2 Small in NumPy makes every operation visible: embeddings, causal attention, pre-norm blocks, cross-entropy, and a KV cache whose per-token memory explains why serving is memory-bound during decode.
- Distributed training is a memory-budget calculation across weights, gradients, optimizer states, and activations; data, tensor, pipeline, and sharded-data parallelism solve different parts of that budget [9][10].
- SFT masks prompt tokens; RLHF trains a reward model with Bradley–Terry and optimizes PPO with a KL leash [6][11]; DPO eliminates the reward model and PPO loop algebraically [7]; Constitutional AI and GRPO remove the value network and scale self-critique [12].
- Quantization trades bits per parameter for deployment feasibility, with per-channel scaling and calibration methods (GPTQ, AWQ) protecting quality; inference speed comes from KV caching, continuous batching, paged memory, prefix reuse, and speculative decoding [8][13].
- Modern open models are GPT-2 plus six knobs (RMSNorm, RoPE, SwiGLU, GQA/MLA, MoE, pre-norm) [15][16][17][18][19], and variants such as differential attention, native sparse attention, multi-token prediction, DualPipe, Jamba hybrids, and Hogwild inference target specific bottlenecks [20].
- A production LLM pipeline is a manifest-driven, hash-verified chain of typed artifacts with an eval gate and budget plan; almost every costly failure is a broken contract between stages.

## Chapter exam

**Pass bar:** Answer at least 6 of 8 correctly without opening a solution. If you miss two or more, revisit the corresponding section and rerun its lesson script before continuing. The full track map and self-check guidance live at [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1 — Vocabulary failure

Your multilingual corpus shows that the same paragraph costs 4x more tokens in one language than another. Which tokenizer design choices from `phases/10-llms-from-scratch/01-tokenizers` and `phases/10-llms-from-scratch/02-building-a-tokenizer` should you inspect first, and why?

> [!success]- Show solution
> **Answer:** Inspect whether the tokenizer is byte-level BPE with language-agnostic pre-tokenization, whether SentencePiece-style raw-stream segmentation is used, and whether the merge table was trained on a balanced multilingual corpus.
>
> **Why:** Word-level and space-dependent pre-tokenization break on languages that do not separate words with spaces, and a merge table trained mostly on English spends fewer merges on non-English character sequences. Byte-level BPE can always represent the text, but compression quality still depends on merge allocation.

### Question 2 — Masking and forgetting

After SFT, instruction following improves but general text coherence drops sharply. Which two functions in `phases/10-llms-from-scratch/06-instruction-tuning-sft/code/main.py` would you inspect, and what change would you test?

> [!success]- Show solution
> **Answer:** Inspect `create_loss_mask` and `measure_forgetting`, then test mixing 2–5% raw pretraining text into the SFT batches as the lesson describes.
>
> **Why:** A correct response-only mask prevents the model from learning to reproduce prompts; adding a small amount of raw pretraining text during SFT reminds the model of general-language behavior and reduces catastrophic forgetting.

### Question 3 — DPO versus RLHF

A teammate says "DPO removes the need for preference data because there is no reward model." What is wrong with that claim, and when would RLHF still be preferable?

> [!success]- Show solution
> **Answer:** DPO still trains on prompt, preferred response, and rejected response triples via `compute_sequence_log_prob` and `dpo_loss`; it removes the separate reward-model training stage and PPO loop, not preference supervision. RLHF remains preferable when you want an explicit inspectable reward model or an online policy-optimization loop.
>
> **Why:** The DPO objective is derived by reparameterizing an implicit reward relative to a reference model, so its gradient depends entirely on preference pairs. An explicit reward model can score new responses independently and can be audited separately.

### Question 4 — Memory budget

You want to train a 7B model in FP16 on one 80GB GPU with Adam and full backpropagation. Using the numbers from `phases/10-llms-from-scratch/05-scaling-distributed`, what is already consumed before activations, and what are the two main remedies?

> [!success]- Show solution
> **Answer:** Weights take 14 GB, gradients 14 GB, and Adam's two moments 28 GB, for 56 GB total before activations. The remedies are sharding model states with FSDP or DeepSpeed ZeRO [10], and reducing activation memory with gradient checkpointing or offload.
>
> **Why:** A 7B FP16 model is not 14 GB during training; optimizer state and gradients dominate. Sharding state across GPUs frees memory, and recomputing or offloading activations makes the remaining 24 GB budget viable.

### Question 5 — Speculative decoding distribution

A draft model with very low acceptance rate (`alpha = 0.2`) is plugged into the Leviathan rejection scheme [8]. Does the final output distribution match the target model, and what happens to throughput?

> [!success]- Show solution
> **Answer:** The distribution still matches the target exactly, but throughput drops because most draft tokens are rejected and every verification pass produces little accepted output.
>
> **Why:** The `min(1, q/p)` acceptance rate combined with residual sampling `(q - p)_+` is mathematically lossless for any draft distribution. Speedup depends on `alpha` and the draft-to-verifier cost ratio, so a weak draft is a latency problem, not a correctness problem.

### Question 6 — Quantization choices

A 70B model must fit on a single 80GB GPU with minimal quality loss. Using `phases/10-llms-from-scratch/11-quantization`, compare FP8, INT4 GPTQ, and INT4 AWQ, and state which format families are involved.

> [!success]- Show solution
> **Answer:** FP8 halves FP16's 140 GB to 70 GB and fits on one 80 GB GPU with minimal loss; INT4 drops it to 35 GB but naive PTQ loses quality, so GPTQ (Hessian-guided, calibration-based) or AWQ (salient-weight scaling) is used. GGUF is a packaging format for mixed-precision files rather than a quantization algorithm.
>
> **Why:** Weights quantize well but activation outliers make simple scaling lossy. Per-channel scaling and calibration-guided INT4 methods preserve quality at 4 bits, while GGUF packages mixed bit widths for CPU and Apple Silicon inference.

### Question 7 — Pipeline contract

A run produces a new SFT checkpoint but the eval gate reports a regression. Which pipeline components in `phases/10-llms-from-scratch/13-building-complete-llm-pipeline` should have caught this before deployment, and why does a partial manifest matter?

> [!success]- Show solution
> **Answer:** The `gate` component evaluates benchmark scores and regression diffs from the eval report and blocks shipping; the partial manifest records the exact failing stage, its input and output hashes, and allows the run to be replayed. The artifact store verifies hashes so a wrong checkpoint or stale dataset cannot silently enter the next stage.
>
> **Why:** The manifest is the audit trail for a training run. Hash-chained artifacts plus an explicit eval gate turn a silent regression into a named, reproducible failure that can be rolled back or diagnosed.

### Question 8 — Architecture trade-offs

Compare a 671B total / 37B active MoE model with a dense 70B model for a fixed serving budget. What architectural choices explain the difference, and what hidden cost remains?

> [!success]- Show solution
> **Answer:** MoE activates only top-k experts per token [19][20], so compute per token is much lower than the 671B parameter count suggests; MLA and GQA also reduce attention memory [18]. The hidden cost is that all experts must still be stored in memory, and load balancing plus cross-device expert communication add systems complexity.
>
> **Why:** Sparse expert routing buys compute efficiency, not a smaller footprint. Serving must hold the full expert set, and training or inference at scale must pay for routing, expert-parallel all-to-all, and memory bandwidth.

## Build and experiment task

Build a miniature end-to-end pipeline experiment from the phase 10 code, then verify that your changes propagate through the artifact chain instead of testing a single isolated script.

1. **Copy the workspace.** Create a scratch folder and copy `phases/10-llms-from-scratch/01-tokenizers/code`, `phases/10-llms-from-scratch/02-building-a-tokenizer/code`, `phases/10-llms-from-scratch/04-pre-training-mini-gpt/code`, and `phases/10-llms-from-scratch/06-instruction-tuning-sft/code`. Keep relative paths intact so the SFT lesson's `sys.path` import finds `MiniGPT` and `TransformerBlock`.
2. **Run the baseline.** From the repository root run the three scripts and record the BPE merge count, the MiniGPT parameter count and loss trajectory, and the SFT masked-loss result:

   ```bash
   python3 phases/10-llms-from-scratch/01-tokenizers/code/main.py
   python3 phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/main.py
   python3 phases/10-llms-from-scratch/06-instruction-tuning-sft/code/main.py
   ```

3. **Modify the tokenizer.** In `02-building-a-tokenizer/code/main.py`, add a chat-template helper to `ProductionTokenizer` accepting a list of `{"role": ..., "content": ...}` messages and emitting a flat token sequence with `SpecialTokenHandler` markers. Verify that encoding then decoding a two-turn conversation preserves message text and roles.
4. **Modify the training contract.** In the copied `06-instruction-tuning-sft/code/main.py`, extend `sft_train`'s dataset loop so 2–5% of raw-text examples are tokenized with an all-ones loss mask (data mixing). Compare `measure_forgetting` and `evaluate_instruction_following` before and after.
5. **Add an eval gate.** Wrap the SFT result and MiniGPT generation output in a small hash chain: hash dataset and checkpoint, store the eval result in a JSON manifest, and exit nonzero when instruction-following accuracy falls below your threshold.
6. **Verify.** Confirm (a) the modified round-trip conversation decodes correctly, (b) mixed training changes the forgetting metric in the expected direction, (c) the manifest records input and output hashes, and (d) the script exits nonzero when the threshold is raised above the observed score.

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch).* Manning Publications. ISBN 978-1-63343-716-6. — Primary end-to-end book on implementing and training a GPT-style LLM from scratch.
[2] Rico Sennrich, Barry Haddow, Alexandra Birch (2015). *Neural Machine Translation of Rare Words with Subword Units.* arXiv:1508.07909. https://arxiv.org/abs/1508.07909 — Introduces byte pair encoding (BPE) as a subword segmentation method.
[3] Jared Kaplan, Sam McCandlish, Tom Henighan et al. (2020). *Scaling Laws for Neural Language Models.* arXiv:2001.08361. https://arxiv.org/abs/2001.08361 — Power-law scaling of language-model loss with parameters, data, and compute.
[4] Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch et al. (2022). *Training Compute-Optimal Large Language Models.* arXiv:2203.15556. https://arxiv.org/abs/2203.15556 — Chinchilla scaling: parameters and tokens should scale together.
[5] Tom B. Brown, Benjamin Mann, Nick Ryder et al. (2020). *Language Models are Few-Shot Learners.* arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — GPT-3 and in-context few-shot learning at scale.
[6] Long Ouyang, Jeff Wu, Xu Jiang et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — InstructGPT's SFT → reward model → PPO-with-KL alignment pipeline.
[7] Rafael Rafailov, Archit Sharma, Eric Mitchell et al. (2023). *Direct Preference Optimization: Your Language Model is Secretly a Reward Model.* arXiv:2305.18290. https://arxiv.org/abs/2305.18290 — Derives the closed-form preference loss without an explicit reward model.
[8] Yaniv Leviathan, Matan Kalman, Yossi Matias (2022). *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. https://arxiv.org/abs/2211.17192 — Lossless speculative decoding with rejection sampling.
[9] Mohammad Shoeybi, Mostofa Patwary, Raul Puri et al. (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — Tensor and pipeline model parallelism for large transformers.
[10] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase et al. (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — Sharding optimizer states, gradients, and parameters across data-parallel ranks.
[11] John Schulman, Filip Wolski, Prafulla Dhariwal et al. (2017). *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. https://arxiv.org/abs/1707.06347 — The clipped-surrogate PPO objective used in RLHF.
[12] Zhihong Shao, Peiyi Wang, Qihao Zhu et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — Introduces GRPO and large-scale math-pretraining analysis.
[13] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — Paged KV-cache memory management and continuous batching.
[14] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — IO-aware exact attention optimized for GPU parallelism.
[15] Biao Zhang, Rico Sennrich (2019). *Root Mean Square Layer Normalization.* arXiv:1910.07467. https://arxiv.org/abs/1910.07467 — RMSNorm removes mean-centering while retaining normalization benefits.
[16] Jianlin Su, Yu Lu, Shengfeng Pan et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — Rotary position embeddings for relative position information.
[17] Noam Shazeer (2020). *GLU Variants Improve Transformer.* arXiv:2002.05202. https://arxiv.org/abs/2002.05202 — Gated linear units including SwiGLU for transformer MLPs.
[18] Joshua Ainslie, James Lee-Thorp, Michiel de Jong et al. (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — Grouped-query attention reduces KV heads with modest quality loss.
[19] DeepSeek-AI, Aixin Liu, Bei Feng et al. (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model.* arXiv:2405.04434. https://arxiv.org/abs/2405.04434 — Multi-head latent attention and sparse MoE design.
[20] DeepSeek-AI, Aixin Liu, Bei Feng et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — 671B-total / 37B-active MoE with MLA and multi-token prediction.

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]]
