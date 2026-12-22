---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/10-llms-from-scratch"
  - "phases/10-llms-from-scratch/01-tokenizers"
  - "phases/10-llms-from-scratch/02-building-a-tokenizer"
  - "phases/10-llms-from-scratch/03-data-pipelines"
  - "phases/10-llms-from-scratch/04-pre-training-mini-gpt"
  - "phases/10-llms-from-scratch/05-scaling-distributed"
  - "phases/10-llms-from-scratch/06-instruction-tuning-sft"
  - "phases/10-llms-from-scratch/07-rlhf"
  - "phases/10-llms-from-scratch/08-dpo"
  - "phases/10-llms-from-scratch/09-constitutional-ai-self-improvement"
  - "phases/10-llms-from-scratch/10-evaluation"
  - "phases/10-llms-from-scratch/11-quantization"
  - "phases/10-llms-from-scratch/12-inference-optimization"
  - "phases/10-llms-from-scratch/13-building-complete-llm-pipeline"
  - "phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs"
  - "phases/10-llms-from-scratch/15-speculative-decoding-eagle3"
  - "phases/10-llms-from-scratch/16-differential-attention-v2"
  - "phases/10-llms-from-scratch/17-native-sparse-attention"
  - "phases/10-llms-from-scratch/18-multi-token-prediction"
  - "phases/10-llms-from-scratch/19-dualpipe-parallelism"
  - "phases/10-llms-from-scratch/20-deepseek-v3-walkthrough"
  - "phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer"
  - "phases/10-llms-from-scratch/22-async-hogwild-inference"
  - "phases/10-llms-from-scratch/25-speculative-decoding"
  - "phases/10-llms-from-scratch/34-gradient-checkpointing"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and embeddings]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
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
updated: 2026-12-22
---


# 01 — Building and training LLMs from scratch

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI|Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI]] · Prev: [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations|03 — Reinforcement learning and post-training foundations]] · Next: [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]]

**In one sentence:** This chapter walks the entire LLM lifecycle — from turning raw text into token IDs and pretraining a GPT-2-style model, through distributed training, alignment, quantization, and modern architecture variants, to the final service endpoint.

**If you remember only one thing:** Every stage in an LLM pipeline is a contract between artifacts — the tokenizer's merge table, the packed dataset, the checkpoint, the preference model, the eval report, and the quantized weights — and every downstream stage inherits the failures of the stage before it.

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|01 — Transformers, attention, and scaling]] — queries, keys, values, causal masking, and transformer blocks.
- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations|03 — Reinforcement learning and post-training foundations]] — policy gradients, PPO, and reward modeling.
- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models|03 — NLP tokenization and pre-transformer models]] — normalization, subwords, and corpus statistics.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] — cross-entropy, KL divergence, and matrix shapes.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|03 — Classical ML and evaluation]] — accuracy, precision, recall, and calibration intuition.


## Theory anchors

Deep theory and math live in the canonical atomic concepts; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and embeddings]]
- [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]
- [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]

## 1. Tokenization: from raw text to integer IDs

A language model never reads characters or words; it reads integer token IDs. The tokenizer is the first model artifact and the one that silently sets the ceiling on context efficiency, multilingual quality, and API cost. The repo starts with a minimal BPE implementation and then rebuilds it as a production-grade tokenizer.

### Why subword tokenization wins

Word-level tokenization needs an unbounded vocabulary and leaks `[UNK]` tokens whenever it meets a new word. Character-level tokenization never produces `[UNK]`, but it inflates sequences dramatically: a sentence becomes dozens of tokens and forces the model to learn spelling. Subword tokenization sits between them: frequent words stay whole, rare words decompose into meaningful pieces, and unknown tokens essentially disappear.

The repo walks through four algorithms and the trade-offs between them:

| Algorithm | Merge criterion | Typical user | Vocabulary |
| --- | --- | --- | --- |
| BPE | Pair frequency `count(A, B)` | GPT-2, GPT-3, GPT-4 | 50,257 to 200,019 |
| Byte-level BPE | Pair frequency over raw bytes 0–255 | GPT-2, GPT-4, GPT-4o, Llama 3 | 50,257 to 200,019 |
| WordPiece | Likelihood gain `count(AB) / (count(A) * count(B))` | BERT family | 30,522 |
| SentencePiece | BPE merges or Unigram pruning on raw text | Llama 2, T5 | 32,000 |

Byte-level BPE starts from all 256 possible bytes, so it can encode any language, code snippet, or emoji without an unknown token. SentencePiece skips language-specific pre-tokenization rules, which matters for Chinese, Japanese, Thai, and other scripts that do not separate words with spaces.

**Bad:**

```text
Start from words; any unseen word becomes [UNK] and the model never learns its meaning.
```

**Good:**

```text
Start from 256 raw bytes; merge the most frequent adjacent byte pair until the vocabulary target is reached.
```

Every merge in the learned table is itself a rule: encoding new text applies the merges in the order they were learned. That makes the merge table a permanent artifact tied to the corpus that produced it.

### BPE mechanics and failure modes

The repo's toy implementation lives in `phases/10-llms-from-scratch/01-tokenizers/code/main.py` and `phases/10-llms-from-scratch/01-tokenizers/code/bpe.py`. `BPETokenizer.train(text, num_merges)` starts from `list(text.encode("utf-8"))`, computes adjacent pair counts in `_get_pairs`, selects `best_pair = max(pairs, key=pairs.get)`, and calls `_merge_pair(tokens, pair, new_token)`. `encode` replays the learned merges; `decode` concatenates the byte vocabulary entries with `b"".join(self.vocab[t] for t in tokens)` and decodes UTF-8 with `errors="replace"`.

`main.py` compares tokenizers through `compression_ratio(tokenizer, text)` and `vocabulary_stats(tokenizer, texts)`, then runs `demo_char_tokenizer`, `demo_bpe_training`, `demo_encode_decode`, `demo_tiktoken_comparison`, and `demo_vocabulary_analysis`.

A toy BPE fails in production for three concrete reasons: it runs on raw characters rather than bytes, it has no pre-tokenization step, and it threads special tokens through the merge pipeline. `phases/10-llms-from-scratch/02-building-a-tokenizer/code/main.py` addresses all three while wrapping them in a production-grade tokenizer class:

1. **Byte-level encoding** — the base vocabulary is 256 bytes, so any UTF-8 input is representable.
2. **Pre-tokenization** — `pre_tokenize(text)` splits at regex boundaries before merges, so merges never cross word or whitespace boundaries.
3. **Special tokens** — `SpecialTokenHandler` reserves IDs for `[BOS]`, `[EOS]`, `[PAD]`, and chat-template markers that never participate in merges.
4. **Full tokenizer class** — `ProductionTokenizer` chains normalization, special-token splitting, pre-tokenization, `apply_merge(byte_seq, pair, new_id)`, and ID mapping.

Chat templates are the part that bites production teams most often: a model does not see `{"role": "user", ...}` as JSON, it sees the flattened token sequence the template produces. The lesson's multilingual test is a reminder that tokenization efficiency is not uniform across languages — the same sentence can cost several times more tokens in another script.

```mermaid
flowchart LR
    A["Raw text"] --> B["Normalize (Unicode, whitespace)"]
    B --> C["Split on special tokens"]
    C --> D["Pre-tokenize (regex boundaries)"]
    D --> E["Byte-level BPE merges"]
    E --> F["Token IDs plus attention mask"]
```

Run the lessons from the repository root:

```bash
python3 phases/10-llms-from-scratch/01-tokenizers/code/main.py
python3 phases/10-llms-from-scratch/02-building-a-tokenizer/code/main.py
```

> [!question]- Think first: why does a byte-level BPE tokenizer need pre-tokenization at all if every byte is already in the base vocabulary?
> **Solution:** Without pre-tokenization, BPE merges can stretch across word boundaries and produce tokens like `"the cat"` that waste vocabulary on phrases and generalize poorly to new text. Pre-tokenization constrains merges to locally coherent chunks so the vocabulary learns reusable morphemes instead of arbitrary cross-word strings.

Think of the vocabulary as a compression dictionary: a bigger dictionary shortens sequences but costs embedding parameters, while a smaller one lengthens sequences and burns attention budget.

> [!tip] Expert corner: the vocabulary size is a memory-versus-sequence trade-off
> A larger vocabulary shortens sequences and improves throughput, but it grows the embedding matrix and the output head. A smaller vocabulary makes each sequence longer, burns attention budget, and multiplies inference cost per document. The repo's lesson 01 shows this trade-off explicitly through compression ratio and vocabulary statistics.

### Repo walkthrough: tokenizer code and commands

| Lesson | Key file | Entry points to inspect |
| --- | --- | --- |
| `01-tokenizers` | `phases/10-llms-from-scratch/01-tokenizers/code/bpe.py` | `BPETokenizer`, `demo_bpe`, `demo_tiktoken` |
| `01-tokenizers` | `phases/10-llms-from-scratch/01-tokenizers/code/main.py` | `CharTokenizer`, `compression_ratio`, `vocabulary_stats` |
| `02-building-a-tokenizer` | `phases/10-llms-from-scratch/02-building-a-tokenizer/code/main.py` | `pre_tokenize`, `apply_merge`, `SpecialTokenHandler`, `ProductionTokenizer` |
| `02-building-a-tokenizer` | `phases/10-llms-from-scratch/02-building-a-tokenizer/code/main.ts` | `preTokenize`, `SpecialTokenHandler`, `ProductionTokenizer` |

The Rust implementation in `phases/10-llms-from-scratch/01-tokenizers/code/bpe.rs` is the speed reference: production tokenizers are written in Rust or C++, which is why `tiktoken` and Hugging Face `tokenizers` achieve the speedups the lesson describes.

## 2. Data pipelines, pretraining, and distributed training

Once text becomes token IDs, the next contract is the training dataset and the model that consumes it. This section covers data cleaning and deduplication, sequence packing, the MiniGPT architecture and training loop, the memory math of distributed training, and the activation-memory fix known as gradient checkpointing.

### Data cleaning, MinHash deduplication, and sequence packing

`phases/10-llms-from-scratch/03-data-pipelines/code/main.py` builds a data pipeline from scratch. `clean_text` removes boilerplate and normalizes Unicode. `quality_filter(text, min_words=50, max_ratio_caps=0.3, max_ratio_special=0.1)` drops documents that look like navigation menus, listing spam, or symbol soup.

Deduplication uses MinHash with LSH:

1. `get_shingles(text, k=5)` turns each document into a set of 5-gram shingles.
2. `minhash_signature(shingles, num_hashes=128)` computes a fixed-size signature that approximates Jaccard similarity.
3. `lsh_buckets(signature, bands=16)` partitions the signature into bands so near-duplicates collide in the same bucket without comparing every pair.
4. `deduplicate(documents, threshold=0.8, num_hashes=128, bands=16)` verifies candidate pairs with exact similarity and keeps one copy.

Tokenization produces a flat stream of token IDs. Padding every document to the maximum length wastes compute, so `pack_sequences(token_ids, seq_length, pad_id=0)` concatenates documents into fixed-length sequences. The lesson's utilization check is a useful production heuristic: below roughly 90% sequence utilization, your packing is wasting training compute on padding. `PreTrainingDataLoader` then streams batches, and `compute_statistics` reports document count, token count, packed sequence count, and utilization.

The Chinchilla scaling lesson inside this pipeline is a warning against parameter-first thinking. For a fixed compute budget, model size and training tokens should scale together; a 70B model trained on 1.4T tokens outperformed Gopher-era 280B models trained on far less data. Later models such as Llama 3 deliberately overtrain beyond the compute-optimal ratio because the smaller serving model is cheaper forever.

### MiniGPT: GPT-2 Small in plain NumPy

`phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/main.py` implements the GPT-2 architecture without a framework. The classes are deliberately explicit:

- `Embedding` holds `token_embed` and `pos_embed` and adds them in `forward`.
- `LayerNorm` normalizes over the feature dimension with learnable `gamma` and `beta`.
- `MultiHeadAttention` projects `Q`, `K`, and `V`, splits into heads, applies the causal mask, and scales scores by `1 / sqrt(head_dim)`.
- `FeedForward` is the expand-contract MLP (4x hidden width in GPT-2).
- `TransformerBlock` composes pre-norm attention and feed-forward layers.
- `MiniGPT` stacks the blocks, applies the final norm, and projects to vocabulary logits.

The backward pass is also hand-written through `layernorm_backward` and `ffn_backward`, with `cross_entropy_loss(logits, targets)` and `generate(model, prompt_tokens, max_new_tokens, temperature=0.8)`. `parameter_breakdown()` and `memory_estimate()` connect the architecture to the real GPT-2 Small numbers: 124,438,272 parameters across 12 layers, 12 heads, 768 embedding dimensions, a 50,257-token vocabulary, and a 1,024-token context. Weight tying between the input embedding and the output head saves roughly 38M parameters, and the 0.02 initialization scale comes from the GPT-2 paper.

Two inference facts anchor everything later in this chapter. First, the KV cache stores `2 (K + V) x 12 layers x 12 heads x 64 dims = 18,432` values per token, which is about 75MB for a 1,024-token sequence in FP32 — and grows past 10GB per sequence for Llama 3 405B. Second, prefill processes the prompt in parallel and is compute-bound; decode generates one token at a time and is memory-bound. That split drives every optimization in section 4.

Run it:

```bash
python3 phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/main.py
```

> [!question]- Think first: why does `MultiHeadAttention.forward` divide scores by `sqrt(head_dim)` before the softmax, and why does adding a constant to scores not change the result?
> **Solution:** Dividing by `sqrt(head_dim)` keeps dot products from growing with dimension, which would push softmax into saturated regions where gradients are nearly zero. Subtracting the row maximum before exponentiation is a numerical-stability shift: `softmax(x - c) = softmax(x)` for any constant `c`, but it prevents overflow.

### Distributed training: data, tensor, pipeline, and sharding

`phases/10-llms-from-scratch/05-scaling-distributed/code/main.py` simulates the core parallelism strategies so the communication cost becomes visible:

| Strategy | Function in `code/main.py` | What it splits | Main cost |
| --- | --- | --- | --- |
| Data parallelism | `simulate_data_parallelism` | Batch across GPUs, average gradients | All-reduce of gradients per step |
| Tensor parallelism | `simulate_tensor_parallelism` | Weight matrix columns across GPUs | All-reduce or all-gather of activations |
| Pipeline parallelism | `simulate_pipeline_parallelism` | Layers into stages | Pipeline bubbles between stages |
| Sharded data (FSDP/ZeRO) | `memory_calculator`, `mixed_precision_comparison` | Parameters, gradients, optimizer states | Communication and gather overhead |
| Cost and comms | `communication_volume_calculator`, `training_cost_estimator` | Budget and bandwidth estimates | Total volume and time |

The memory math in the lesson is worth memorizing. A 7B model in FP16 needs 14GB for weights, 14GB for gradients, and two Adam moment copies of 14GB each — 56GB before activations fit in an 80GB A100.

> [!warning] Technical rigor note — 8P lower bound versus 16P mixed precision
> The `56GB` result for a 7B model is the simplified `8P` convention (2 bytes each for weights, gradients, and two Adam moments). In practice, BF16 mixed precision with an FP32 master copy of weights and optimizer states uses the `16P` convention — roughly 112GB for 7B before activations — and Adam in FP32 without a master copy lands near 8P only in the pure-16-bit idealization. Treat `56GB` as a lower bound, budget activations and master weights explicitly, and see [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]].
 At 70B, weights alone are 140GB, so you need at least two 80GB GPUs before optimizer state or activations. FSDP and DeepSpeed ZeRO shard the parameters, gradients, and optimizer states across ranks; tensor and pipeline parallelism split the computation itself; Megatron-LM's "3D parallelism" combines data, tensor, and pipeline axes.

Mixed precision is the other lever. BF16 preserves FP32's 8-bit exponent range with a 7-bit mantissa, which keeps training stable. FP8 has two flavors: E4M3 (4 exponent, 3 mantissa) for inference weights and activations, and E5M2 (5 exponent, 2 mantissa) for gradients where range matters more than precision.

### Gradient checkpointing: trading compute for activation memory

`phases/10-llms-from-scratch/34-gradient-checkpointing/code/main.py` builds the memory-saving mechanism in NumPy. Backpropagation needs the input to each layer to compute parameter gradients, so a naive forward pass stores every intermediate activation. `model_forward` keeps the list of activations; `model_forward_checkpointed(x, params, k=4)` stores a checkpoint every `k` segments and recomputes the missing ones during `model_backward_checkpointed`.

The cost model is in `checkpoint_cost`, `activation_memory_mb`, `memory_after_checkpoint`, `optimal_segment`, and `should_recompute`. The core numbers: with `d=8192, L=8192, B=1`, activations are about 805M values or 1.6GB per layer in BF16, which is over 100GB for a 64-layer model before softmax intermediates. Naive checkpointing every segment costs roughly 33% more forward FLOPs; the original Chen et al. recipe checkpoints every `sqrt(L)` layers (8 checkpoints for `L=64`); selective checkpointing keeps cheap-to-store activations and recomputes only expensive attention intermediates, saving roughly 5x memory for under 5% FLOP overhead. `verify_equivalence` confirms that checkpointed backwards reproduces the uncheckpointed gradients.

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

Run the data, scaling, and checkpointing lessons:

```bash
python3 phases/10-llms-from-scratch/03-data-pipelines/code/main.py
python3 phases/10-llms-from-scratch/05-scaling-distributed/code/main.py
python3 phases/10-llms-from-scratch/34-gradient-checkpointing/code/main.py
```

> [!warning] Production trap: the activation bill is not the weight bill
> Teams routinely compute whether model weights fit on a GPU and forget optimizer states, gradients, and activations. A 7B model that looks like 14GB of weights is actually 56GB before activations, and a 70B model is 140GB of weights alone. Always budget all four components before choosing a parallelism strategy.

## 3. Post-training: SFT, RLHF, DPO, Constitutional AI, and evaluation

Pretraining produces a next-token predictor, not an assistant. Post-training turns that predictor into something that follows instructions, prefers better answers, and can be evaluated. The repo implements each step on top of the same `MiniGPT` backbone.

### Instruction tuning with a masked loss

`phases/10-llms-from-scratch/06-instruction-tuning-sft/code/main.py` builds an instruction dataset and tokenizes pairs with `tokenize_instruction_pair(instruction, response, vocab_size=256)`. The crucial function is `create_loss_mask(tokens)`: the mask is zero on prompt tokens and one on response tokens. Without that mask, the model spends capacity learning to reproduce the prompt — the lesson calls this out explicitly.

`masked_cross_entropy_loss(logits, targets, loss_mask)` applies the mask before averaging, `sft_train` runs the optimizer loop, and `generate_response` samples replies. `evaluate_instruction_following` checks whether responses match expected instructions, while `measure_forgetting` checks how much general-language ability drifted away from the base model. The lesson's mitigation is data mixing: mix a small percentage (2–5%) of raw pretraining text into SFT batches so the model keeps its general capabilities. Alpaca showed that 52,000 instruction–response pairs cost only $600 to generate and still produced a usable assistant, and a 7B model fine-tuned on 10,000 high-quality pairs takes roughly an hour on one A100 80GB at about 3,000 tokens per second.

### RLHF: reward model plus PPO

`phases/10-llms-from-scratch/07-rlhf/code/main.py` implements the three-stage RLHF recipe: SFT model, reward model, and policy optimization.

1. `RewardModel` scores a prompt–response pair.
2. `bradley_terry_loss(reward_preferred, reward_rejected)` trains the reward model on pairwise preferences using `P(win) = sigmoid(score(A) - score(B))`.
3. `ppo_training` optimizes the policy using PPO's clipped surrogate objective (ratio clipped to `[1 - epsilon, 1 + epsilon]`, with epsilon around 0.2) and a KL penalty `beta * KL(policy || reference)` against the frozen SFT model.
4. `compute_kl_divergence`, `copy_model_weights`, `generate_response`, and `compare_models` make the KL leash and the policy–reference relationship concrete.

The lesson's InstructGPT reference values are useful calibration: learning rate `1.5e-5`, KL coefficient `beta = 0.02`, 256K prompt–response episodes, and 4 PPO epochs per batch. Reward hacking is the failure mode to watch: push against the reward model too hard with too little KL penalty (`beta = 0.001`) and the policy learns to exploit reward-model flaws while drifting from natural language; too much KL penalty (`beta = 0.5`) and the policy barely moves.

### DPO: skip the reward model

`phases/10-llms-from-scratch/08-dpo/code/main.py` reuses `MiniGPT`, `LayerNorm`, `Embedding`, and `TransformerBlock` from the pretraining lesson via a `sys.path` insert. It implements preference data with `prompt`, `preferred`, and `rejected` fields.

The key insight is algebraic: the RLHF objective has a closed-form optimal policy, and when you substitute it back into the Bradley–Terry objective, the normalizing term `Z(x)` cancels because both responses condition on the same prompt. What remains is the DPO loss, which depends only on the policy and reference model's sequence log-probabilities:

- `compute_sequence_log_prob(model, prompt_tokens, response_tokens, max_seq_len=128)` measures log-likelihood of a response given its prompt.
- `dpo_loss` compares the preferred response's log-probability ratio against the rejected response's ratio, with the reference model serving as the anchor and `beta` as the coefficient.
- `dpo_train` runs the single-loop training update.
- `sigmoid` and `evaluate_preference_accuracy` measure pairwise accuracy, while `analyze_implicit_rewards` inspects the implicit reward, and `beta_sensitivity_analysis` sweeps the coefficient.

DPO is simpler operationally: no reward model, no PPO loop, no value network. RLHF still has an edge when you want an explicit, inspectable reward model or an online learning loop. The lesson notes the family beyond DPO — KTO, ORPO, and SimPO — as variations on the same preference-optimization theme.

### Constitutional AI, GRPO, and self-improvement

`phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/code/main.py` replaces human preference labels with a written constitution and model self-critique:

- `cai_stage_one(prompts_and_responses)` runs `critique(response, principle)` against a principle and then `revise(response, critique_result)`.
- `reward_math` and `reward_format` give rule-based rewards for correctness and formatting.
- `group_relative_advantage(rewards)` and `grpo_step` implement GRPO: sample a group of responses per prompt (typically 16 or 64), score them, normalize rewards within the group to produce advantages, and update the policy without a value network.
- `self_improvement_round` and `mock_sampler` show the feedback multiplier loop.

GRPO matters because it removes PPO's value function — a full second model the same size as the policy. That memory saving is one reason group-relative optimization became the default for reasoning-model RL.

### Evaluation: perplexity, LLM-as-judge, and ELO

`phases/10-llms-from-scratch/10-evaluation/code/main.py` is a compact eval harness:

- `EvalCase` and `EvalSuite` define test cases and suites.
- `exact_match(prediction, expected)` and `token_f1(prediction, expected)` are deterministic string metrics.
- `llm_judge_simulated(prediction, expected)` models rubric-based grading for open-ended outputs.
- `ELOTracker` ranks models from pairwise wins and updates ratings iteratively.
- `perplexity(log_probs)` computes `exp(mean negative log-probability)` as a health check.
- `summarize_results(results, threshold=0.8)` aggregates pass rates, and `print_summary` renders them.
- `demo_model_good`, `demo_model_bad`, and `demo_model_random` show how a fixed suite separates model behaviors.

The lesson's main warning is Goodhart's Law: once a benchmark becomes a target, models are optimized against it rather than the underlying capability. The only eval that matters is your eval, built from your task's inputs and expected outputs, with enough cases (roughly 50 for a prototype, 200+ for production) and confidence reporting.

Run the post-training lessons:

```bash
python3 phases/10-llms-from-scratch/06-instruction-tuning-sft/code/main.py
python3 phases/10-llms-from-scratch/07-rlhf/code/main.py
python3 phases/10-llms-from-scratch/08-dpo/code/main.py
python3 phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/code/main.py
python3 phases/10-llms-from-scratch/10-evaluation/code/main.py
```

> [!question]- Think first: why does `create_loss_mask` zero out prompt tokens instead of computing loss on the whole sequence?
> **Solution:** The objective of SFT is to learn the assistant's response behavior, not to memorize the user's instructions. Masking prompt tokens keeps gradients focused on response tokens and prevents the model from wasting capacity on prompt reproduction. It also keeps loss comparable across examples with different prompt lengths.

Both alignment methods optimize the same preference signal; the difference is whether you materialize a reward model and a PPO optimizer or derive the gradient directly from preference pairs.

> [!important] DPO is not "RLHF without data"
> DPO still needs high-quality preference pairs — a chosen and a rejected response for the same prompt. What it removes is the separate reward-model training stage and the PPO optimization loop, not the preference supervision. Weak preference data produces weak DPO models just as surely as it produces a weak reward model.

## 4. Inference optimization, quantization, and speculative decoding

Pretraining and alignment produce weights; serving joins compute, memory, and latency. This section explains why decode is memory-bound, how the KV cache and batching schedulers exploit that, how lower-precision formats shrink memory, and how speculative decoding turns one verification pass into several tokens.

### Quantization: bit formats and scaling strategies

`phases/10-llms-from-scratch/11-quantization/code/main.py` demonstrates both the number formats and the error math:

- `float_to_fp32_bits`, `float_to_fp16_bits`, `float_to_bf16_bits`, and `simulate_fp8_e4m3` show the exponent/mantissa trade-off across formats.
- `quantize_symmetric(tensor, num_bits=8)` and `dequantize_symmetric(quantized, scale)` scale around zero.
- `quantize_per_channel(tensor, num_bits=8, axis=0)` and `dequantize_per_channel` use a scale per output channel.
- `quantize_asymmetric` and `dequantize_asymmetric` add a zero point for ranges that are not centered at zero.
- `quantization_error`, `compare_quantization_methods`, `bit_width_sweep`, and `sensitivity_experiment` measure the damage.
- `simulated_gptq` and `simulated_awq` approximate the two dominant PTQ methods.
- `memory_calculator` and `print_memory_table` convert bits per parameter into deployment feasibility.

The memory intuition: a 70B model in FP16 needs 140GB; FP8 halves that to 70GB so it fits one 80GB GPU; INT4 brings it to 35GB. Per-channel scaling matters because one scale for the whole matrix crushes small-magnitude channels. GPTQ uses a calibration set (typically around 128 examples) and second-order information to quantize sensitive weights carefully. AWQ finds the roughly 1% of salient weights that multiply with large activation outliers and rescales them before quantization; it is typically 1.5–2x faster to apply. GGUF is the self-contained file format used by `llama.cpp`, mixing bit widths by layer, with `Q4_K_M` as a common balanced variant.

Weights tolerate quantization best, activations are more fragile because of outliers, and KV caches can also be quantized with care. Post-training quantization (PTQ) is cheap and fast for INT8/FP8 and works for INT4 when guided by GPTQ or AWQ; quantization-aware training (QAT) trains with simulated quantization and recovers more quality at the cost of much more compute.

### Inference optimization: batching, paged memory, and prefix reuse

`phases/10-llms-from-scratch/12-inference-optimization/code/main.py` makes serving mechanics visible:

- `KVCache` preallocates `k_cache` and `v_cache` arrays per layer and tracks sequence length; `memory_bytes` and `used_bytes` estimate footprint.
- `scaled_dot_product_attention` and `MultiHeadAttention` consume the cache to avoid recomputing keys and values.
- `Request` models each request's prompt length, output length, and arrival timing.
- `simulate_static_batching` and `simulate_continuous_batching` compare fixed batches with a scheduler that admits new requests as soon as a slot frees up.
- `TrieNode` and `PrefixCache` share common prefixes across requests in a trie.
- `DraftModel`, `TargetModel`, `speculative_decode`, `kv_cache_memory`, and `memory_budget` connect kv memory sizing to speculative decoding.

The lesson's numbers: static batching leaves GPUs idle whenever a user waits for the next token, while continuous batching and PagedAttention keep the GPU busy and can sustain roughly 15–25 tokens per second per user at 100 concurrent requests on 4xA100-80GB for Llama 3 70B — compared with roughly 5 TPS/user without those optimizations. PagedAttention stores KV cache in fixed-size pages so sequences do not need contiguous memory and fragmentation disappears. Prefix caching is valuable for fixed system prompts and few-shot prefixes, and speculative decoding is covered below.

### Word-level speculation: the rejection rule and EAGLE-3

`phases/10-llms-from-scratch/15-speculative-decoding-eagle3/code/main.py` and `phases/10-llms-from-scratch/25-speculative-decoding/code/main.py` present two views of the same idea. The smaller draft model `p` proposes `N` tokens; the target model `q` scores all `N` positions in one parallel forward pass. A proposed token is accepted with probability `min(1, q(x)/p(x))`; on rejection the replacement is sampled from the residual distribution `normalize(max(0, q - p))`; on full acceptance a bonus token is sampled from the target. `residual(p, q)`, `spec_step`, `KVBuffer` with `extend` and `truncate_to`, `distribution_check`, `chi_square`, `measure_alpha`, `expected_tokens_per_verify`, and `wall_time_per_token` implement and validate the math.

The expected number of tokens per verification with acceptance rate `alpha` and `N` drafts is `(1 - alpha^(N+1)) / (1 - alpha)`. With `alpha = 0.8` and `N = 4`, that is about 3.36 tokens per target forward pass. The expected total wall time per accepted token is approximately `(N * c + 1) / E[accepted]`, where `c` is the draft-to-verifier cost ratio; the optimal `N` depends on both `alpha` and `c`.

EAGLE-3 changes the draft from a smaller copy of the verifier into a tiny purpose-built network. EAGLE-1 and EAGLE-2 trained the draft to predict the verifier's hidden states; EAGLE-3 trains directly on token prediction and adds a training-time test loop that aligns training and inference behavior. `build_tree`, `tree_attention_mask`, and `validate_tree_mask` in lesson 25 show the tree-drafting alternative: instead of a single `N`-token chain, draft a tree of candidate continuations and verify it with a tree attention mask.

Run the quantization and inference lessons:

```bash
python3 phases/10-llms-from-scratch/11-quantization/code/main.py
python3 phases/10-llms-from-scratch/12-inference-optimization/code/main.py
python3 phases/10-llms-from-scratch/15-speculative-decoding-eagle3/code/main.py
python3 phases/10-llms-from-scratch/25-speculative-decoding/code/main.py
```

> [!question]- Think first: why is a single rejection-sampling rule enough to preserve the target model's output distribution exactly, even when the draft model is bad?
> **Solution:** For any token, the acceptance probability `min(1, q/p)` cancels the draft's bias. The probability mass that is rejected is exactly the excess mass of `p` over `q`; sampling the replacement from the residual `(q - p)_+` restores the target's distribution. A bad draft lowers the acceptance rate and speedup, but it cannot change the distribution, which is why speculative decoding is called lossless.

That exactness property is what makes speculative decoding safe to deploy without revalidating model outputs against a reference pipeline.

> [!example] Speculative decoding in one sentence
> Draft cheaply, verify all proposed tokens in one target forward pass, accept the longest prefix that survives rejection sampling, and sample one bonus token when the whole draft survives.

## 5. Modern open architectures: the six knobs and the 2026 variants

`phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/code/main.py` reads open-model configs and derives parameter counts and KV cache sizes through `Breakdown`, `attention_scheme`, `head_dim`, `attention_params_per_layer`, `layer_types`, `cached_tokens_per_layer`, `mlp_params`, `mlp_params_per_layer`, `layer_norm_params_per_layer`, `analyze`, `print_breakdown`, and `fmt_bytes`. The point is that frontier open models are GPT-2 plus five or six concrete changes:

1. **RMSNorm** instead of LayerNorm.
2. **RoPE** instead of learned absolute position embeddings.
3. **SwiGLU** instead of GELU MLP.
4. **Grouped-query attention (GQA) or multi-head latent attention (MLA)** instead of full multi-head attention. Llama 3 8B's 32 query heads with 8 KV heads cuts the KV cache by 4x.
5. **Mixture-of-Experts (MoE)** instead of a dense MLP.
6. **Pre-norm** stays the same.

`phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/code/test_main.py` tests parameter counts, KV cache math, layer-type validation, and formatting.

### Attention and capacity variants

Three lessons in this phase add architectural changes on top of the core:

- **Differential Attention V2** (`phases/10-llms-from-scratch/16-differential-attention-v2/code/main.py`): softmax attention spreads a small noise floor over every non-matching token, which accumulates over long contexts. `diff_attention` splits `Q` and `K` into two halves, computes two softmax attention maps, and subtracts one from the other with a learned `lambda`. `build_signal_plus_noise`, `snr`, `standard_attention`, `attention_params_baseline`, `attention_params_diff_v1`, `attention_params_diff_v2`, and `compute_param_diff` quantify the signal-to-noise gain and parameter cost. V2 doubles the query heads while keeping KV heads fixed and projects the extra dimension back down; it matches baseline decode latency instead of trading speed for quality.
- **Native Sparse Attention (NSA)** (`phases/10-llms-from-scratch/17-native-sparse-attention/code/main.py`): three parallel branches — compressed coarse-grained tokens (`compress_mean`), top-k selected fine-grained blocks (`top_k_blocks`, `fine_grained_keys`), and a sliding window (`sliding_window`) — are combined by a learned gate (`gate`, `NSAConfig`, `nsa_step`). `count_full_attention` and `count_nsa` compare attention budgets. At 64k tokens attention can eat 70–80% of decode latency; NSA's key property is that its sparse pattern is differentiable, so the model can be trained with it end to end and still deliver the inference speedup, rather than applying sparsity only at inference time.
- **Multi-Token Prediction (MTP)** (`phases/10-llms-from-scratch/18-multi-token-prediction/code/main.py`): instead of predicting only `t+1`, `MTPModule` and `mtp_forward` predict several future tokens through sequential depth modules that share the embedding table and output head. `mtp_loss` combines per-depth losses, `shared_head_logits` reuses the main head, and `count_parameters` measures overhead. DeepSeek-V3 adds roughly 14B extra MTP parameters on top of a 671B model; the denser training signal improves the backbone, and the trained MTP heads can be repurposed at inference as speculative drafters with reported 80%+ acceptance.

### DeepSeek-V3, DualPipe, Jamba, and Hogwild inference

`phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/code/main.py` contains a `DEEPSEEK_V3` config and functions `mla_attention_params`, `swiglu_mlp_params`, `router_params`, `rmsnorm_params`, `mtp_module_params`, `compute_components`, `compute_totals`, and `print_report`. The config is a compact lesson in 2026 architecture: `hidden_size` 7168, 61 layers with 3 dense layers first, `intermediate_size` 18432, `moe_intermediate_size` 2048, 128 attention heads, `kv_lora_rank` 512, `q_lora_rank` 1536, 256 experts with top-8 routing plus 1 shared expert, `vocab_size` 129,280, `max_position_embeddings` 163,840, and 1 MTP module. Total parameters are 671B, active parameters per forward pass are 37B — an 18x sparsity ratio where active parameters are about 5.5% of total. `compute_totals` derives the active count and KV cache size, and the walkthrough compares MLA against a hypothetical GQA layout.

`phases/10-llms-from-scratch/19-dualpipe-parallelism/code/main.py` is a pipeline-schedule simulator. `bubble_1f1b`, `bubble_zero_bubble`, `bubble_dualpipe`, and `bubble_dualpipev` compute stable-phase utilization for each schedule, while `summarize` and `gpu_hours_recovered` translate bubble reduction into recovered GPU hours. DualPipe overlaps forward and backward compute with the expert all-to-all communication those chunks trigger; DualPipeV folds the bidirectional schedule into a V shape that runs on a single parameter copy. This matters at DeepSeek-V3 scale: 2,048 H800 GPUs with experts spread across nodes, where cross-node all-to-all easily reaches a 1:1 compute-to-communication ratio.

`phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/code/main.py` models a hybrid architecture with `HybridConfig`, `kv_cache_bytes(ctx, bytes_per_elem)`, and `ssm_state_bytes(bytes_per_elem)`. Jamba places 1 attention layer for every 7 Mamba state-space layers, with MoE on every other block. An SSM's state evolves through learned linear dynamics `A`, input `B x_t`, and output `C h_t`, and inference needs only the previous state — constant memory and linear time. Attention layers retain exact recall; the 1:7 ratio is a quality-versus-memory tuning knob. Only the attention layers contribute KV cache; at 256k context the model's released GQA configuration brings attention KV cache down to about 4GB, fitting alongside 52B total / 12B active parameters on a single 80GB GPU.

`phases/10-llms-from-scratch/22-async-hogwild-inference/code/main.py` explores a different parallelism axis. Speculative decoding parallelizes tokens within one sequence; multi-agent frameworks parallelize whole sequences with explicit coordination; Hogwild! Inference runs `N` instances against a shared key-value cache so each worker can read what the others have already generated. RoPE is what makes shared-cache inference tractable, because position can be tracked per token sequence rather than baked into absolute embeddings.

`SharedCache`, `Worker`, `decide_next_category`, `run_hogwild`, and `expected_speedup(T_serial, p, c, N, steps_per_worker)` model the coordination heuristic and speedup. The lesson is honest that this is experimental: speedups are modest for short work and more interesting (2.5–3x on long reasoning problems of tens of thousands of tokens) when coordination overhead amortizes.

> [!warning] Production trap: benchmark the end-to-end effect, not the isolated knob
> Each architecture and systems change (GQA, MLA, hook, checkpointing, speculative drafting, quantized KV cache) shifts a different bottleneck. A model with perfect attention sparsity can still be slow if the KV cache is unquantized, the batch scheduler is static, or the draft acceptance rate collapses on your domain.

## 6. Pipeline orchestration, parallelism choices, and hands-on verification

The capstone lesson of phase 10 is `phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/main.py`. It turns the previous twelve lessons into one manifest-driven run with four components:

| Component | Code | Responsibility |
| --- | --- | --- |
| Manifest | `Manifest`, `StageRecord`, `manifest_to_json`, `plan` | Declares stages, dependencies, gates, budgets, and records results |
| Orchestrator | `run`, `simulate_stage` | Executes stages, hashes inputs and outputs, skips completed stages |
| Artifact store | `ArtifactStore` | Stores typed artifacts by content hash (in-memory stub for S3 or an object store) |
| Eval gate | `gate` | Blocks shipping when benchmark metrics fall below thresholds or regressions appear |

The flow is a hash chain. Each stage has a deterministic input and output; `run` checks whether the expected output already exists at the correct hash, executes the stage when it does not, and verifies the output hash against the next stage's expected input. On failure, it writes a partial manifest naming the failing stage and exits nonzero. `gate` consumes an eval report and returns a pass/fail decision plus a list of failing gates. `plan` computes expected FLOPs (for pretraining, `6 x params x tokens`), GPU hours, and dollar cost before the run starts, so a budget gate can stop an expensive run early.

The pipeline's twelve stages and artifact types are worth keeping as a mental checklist:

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

The contract lesson is that artifact typing prevents the most common production mistake: feeding a stage-08 checkpoint into a stage-06 slot, or routing a DPO-trained model through the SFT path. Hash verification catches data corruption early, and a manifest lets a teammate replay deterministic stages and confirm identical outputs. The capstone also flags contamination checks: compare eval dataset hashes and training shards for exact or 13-gram overlap and fail the gate above a small threshold.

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

A manifest is more than a log: it is the contract that lets a reviewer trace every artifact back to its inputs.

> [!info] New to post-training? Read this section as a contract, not a menu
> SFT, RLHF, DPO, and Constitutional AI are not interchangeable recipes; each produces a different artifact with different provenance. The manifest in `13-building-complete-llm-pipeline` records which alignment path was used, what data hash it consumed, and which reference model anchored it, which is exactly the information a reviewer needs to trust a release.

## Key takeaways

- Tokenization is an architectural choice: byte-level BPE with pre-tokenization and special-token handling is the production baseline, and the learned merge table is a permanent model artifact.
- Data quality gates — cleaning, MinHash/LSH deduplication, and sequence packing — directly determine how much useful signal each training FLOP buys.
- GPT-2 Small in NumPy makes every operation visible: embeddings, causal attention, pre-norm blocks, cross-entropy, and a KV cache whose per-token memory explains why serving is memory-bound during decode.
- Distributed training is a memory-budget calculation across weights, gradients, optimizer states, and activations; data, tensor, pipeline, and sharded-data parallelism solve different parts of that budget.
- SFT masks prompt tokens; RLHF trains a reward model with Bradley–Terry and optimizes PPO with a KL leash; DPO eliminates the reward model and PPO loop algebraically; Constitutional AI and GRPO remove the value network and scale self-critique.
- Quantization trades bits per parameter for deployment feasibility, with per-channel scaling and calibration methods (GPTQ, AWQ) protecting quality; inference speed comes from KV caching, continuous batching, paged memory, prefix reuse, and speculative decoding.
- Modern open models are GPT-2 plus six knobs (RMSNorm, RoPE, SwiGLU, GQA/MLA, MoE, pre-norm), and variants such as differential attention, native sparse attention, multi-token prediction, DualPipe, Jamba hybrids, and Hogwild inference target specific bottlenecks.
- A production LLM pipeline is a manifest-driven, hash-verified chain of typed artifacts with an eval gate and budget plan; almost every costly failure is a broken contract between stages.

## Chapter exam

**Pass bar:** Answer at least 6 of 8 correctly without opening a solution. If you miss two or more, revisit the corresponding section and rerun its lesson script before continuing. The full track map and self-check guidance live at [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1 — Vocabulary failure

Your multilingual corpus shows that the same paragraph costs 4x more tokens in one language than another. Which tokenizer design choices from `phases/10-llms-from-scratch/01-tokenizers` and `phases/10-llms-from-scratch/02-building-a-tokenizer` should you inspect first, and why?

> [!success]- Show solution
> **Answer:** Inspect whether the tokenizer is byte-level BPE with language-agnostic pre-tokenization, whether sentence-piece-style raw-stream segmentation is used, and whether the merge table was trained on a balanced multilingual corpus.
> **Why:** Word-level and space-dependent pre-tokenization break on languages that do not separate words with spaces, and a merge table trained mostly on English spends fewer merges on non-English character sequences. Byte-level BPE can always represent the text, but compression quality still depends on merge allocation.

### Question 2 — Masking and forgetting

After SFT, instruction following improves but general text coherence drops sharply. Which two functions in `phases/10-llms-from-scratch/06-instruction-tuning-sft/code/main.py` would you inspect, and what change would you test?

> [!success]- Show solution
> **Answer:** Inspect `create_loss_mask` and `measure_forgetting`, then test mixing 2–5% raw pretraining text into the SFT batches as the lesson describes.
> **Why:** A correct response-only mask prevents the model from learning to reproduce prompts; adding a small amount of raw pretraining text during SFT reminds the model of general-language behavior and reduces catastrophic forgetting.

### Question 3 — DPO versus RLHF

A teammate says "DPO removes the need for preference data because there is no reward model." What is wrong with that claim, and when would RLHF still be preferable?

> [!success]- Show solution
> **Answer:** DPO still trains on prompt, preferred response, and rejected response triples via `compute_sequence_log_prob` and `dpo_loss`; it removes the separate reward-model training stage and PPO loop, not preference supervision. RLHF remains preferable when you want an explicit inspectable reward model or an online policy-optimization loop.
> **Why:** The DPO objective is derived by reparameterizing an implicit reward relative to a reference model, so its gradient depends entirely on preference pairs. An explicit reward model can score new responses independently and can be audited separately.

### Question 4 — Memory budget

You want to train a 7B model in FP16 on one 80GB GPU with Adam and full backpropagation. Using the numbers from `phases/10-llms-from-scratch/05-scaling-distributed`, what is already consumed before activations, and what are the two main remedies?

> [!success]- Show solution
> **Answer:** Weights take 14GB, gradients 14GB, and Adam's two moments 28GB, for 56GB total before activations. The remedies are sharding model states with FSDP or DeepSpeed ZeRO, and reducing activation memory with gradient checkpointing or offload.
> **Why:** A 7B FP16 model is not 14GB during training; optimizer state and gradients dominate. Sharding state across GPUs frees memory, and recomputing or offloading activations makes the remaining 24GB budget viable.

### Question 5 — Speculative decoding distribution

A draft model with very low acceptance rate (`alpha = 0.2`) is plugged into the Leviathan rejection scheme. Does the final output distribution match the target model, and what happens to throughput?

> [!success]- Show solution
> **Answer:** The distribution still matches the target exactly, but throughput drops because most draft tokens are rejected and every verification pass produces little accepted output.
> **Why:** The `min(1, q/p)` acceptance rate combined with residual sampling `(q - p)_+` is mathematically lossless for any draft distribution. Speedup depends on `alpha` and the draft-to-verifier cost ratio, so a weak draft is a latency problem, not a correctness problem.

### Question 6 — Quantization choices

A 70B model must fit on a single 80GB GPU with minimal quality loss. Using `phases/10-llms-from-scratch/11-quantization`, compare FP8, INT4 GPTQ, and INT4 AWQ, and state which format families are involved.

> [!success]- Show solution
> **Answer:** FP8 halves FP16's 140GB to 70GB and fits on one 80GB GPU with minimal loss; INT4 drops it to 35GB but naive PTQ loses quality, so GPTQ (Hessian-guided, calibration-based) or AWQ (salient-weight scaling) is used. GGUF is a packaging format for mixed-precision files rather than a quantization algorithm.
> **Why:** Weights quantize well but activation outliers make simple scaling lossy. Per-channel scaling and calibration-guided INT4 methods preserve roughly 1–3% quality at 4 bits, while GGUF packages mixed bit widths for CPU and Apple Silicon inference.

### Question 7 — Pipeline contract

A run produces a new SFT checkpoint but the eval gate reports a regression. Which pipeline components in `phases/10-llms-from-scratch/13-building-complete-llm-pipeline` should have caught this before deployment, and why does a partial manifest matter?

> [!success]- Show solution
> **Answer:** The `gate` component should evaluate benchmark scores and regression diffs from the eval report and block shipping; the partial manifest records the exact failing stage, its input and output hashes, and allows the run to be replayed. The artifact store should verify hashes so a wrong checkpoint or stale dataset cannot silently enter the next stage.
> **Why:** The manifest is the audit trail for a training run. Hash-chained artifacts plus an explicit eval gate turn a silent regression into a named, reproducible failure that can be rolled back or diagnosed.

### Question 8 — Architecture trade-offs

Compare a 671B total / 37B active MoE model with a dense 70B model for a fixed serving budget. What architectural choices explain the difference, and what hidden cost remains?

> [!success]- Show solution
> **Answer:** MoE activates only top-k experts per token, so compute per token is much lower than the 671B parameter count suggests; MLA and GQA also reduce attention memory. The hidden cost is that all experts must still be stored in memory, and load balancing plus cross-device expert communication add systems complexity.
> **Why:** Sparse expert routing buys compute efficiency, not a smaller footprint. Serving must hold the full expert set, and training or inference at scale must pay for routing, expert-parallel all-to-all, and memory bandwidth.

## Build and experiment task

Build a miniature end-to-end pipeline experiment from the phase 10 code, then verify that your changes propagate through the artifact chain instead of testing a single isolated script.

1. **Copy the workspace.** Create a scratch folder and copy the lesson directories you need: `phases/10-llms-from-scratch/01-tokenizers/code`, `phases/10-llms-from-scratch/02-building-a-tokenizer/code`, `phases/10-llms-from-scratch/04-pre-training-mini-gpt/code`, and `phases/10-llms-from-scratch/06-instruction-tuning-sft/code`. Keep the relative paths intact so the `sys.path` import in the SFT lesson can still find `MiniGPT` and `TransformerBlock`.

2. **Run the baseline.** From the repository root run the three scripts and record the BPE merge count, the MiniGPT parameter count and loss trajectory, and the SFT masked-loss result:

   ```bash
   python3 phases/10-llms-from-scratch/01-tokenizers/code/main.py
   python3 phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/main.py
   python3 phases/10-llms-from-scratch/06-instruction-tuning-sft/code/main.py
   ```

3. **Modify the tokenizer.** In `phases/10-llms-from-scratch/02-building-a-tokenizer/code/main.py`, add a chat-template helper to `ProductionTokenizer` that accepts a list of `{"role": ..., "content": ...}` messages and emits a flat token sequence with `SpecialTokenHandler` markers, as the lesson's exercise suggests. Verify that encoding then decoding a two-turn conversation preserves the message text and roles.
4. **Modify the training contract.** In the copied `06-instruction-tuning-sft/code/main.py`, extend `sft_train`'s dataset loop so a small fraction (2–5%) of raw-text examples are tokenized with an all-ones loss mask (data mixing). Compare `measure_forgetting` and `evaluate_instruction_following` before and after.
5. **Add an eval gate.** Wrap the SFT result and the MiniGPT generation output in a small hash chain: compute a deterministic hash of the dataset and checkpoint, store the eval result in a JSON manifest, and make the script exit nonzero when instruction-following accuracy falls below your chosen threshold.
6. **Verify.** Confirm (a) the modified round-trip conversation decodes correctly, (b) mixed training changes the forgetting metric in the expected direction, (c) the manifest records input and output hashes, and (d) the script exits nonzero when the threshold is raised above the observed score.

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]]
