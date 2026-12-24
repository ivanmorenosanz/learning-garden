---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026), Chapter 8 (pp. 292–329) and Appendix E (pp. 390–401)"
  - "DeepSeek-AI (2025) — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
  - "Hendrycks et al. (2021) — Measuring Mathematical Problem Solving With the MATH Dataset"
  - "Dao et al. (2022) — FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness"
  - "Kwon et al. (2023) — Efficient Memory Management for Large Language Model Serving with PagedAttention"
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards|02 — Improving GRPO: clipping, KL, and format rewards]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|01 — CoT, sampling, and self-consistency]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and outcome graders]]"
tags:
  - ai
  - distillation
  - reasoning-models
  - batching
  - kv-cache
  - throughput
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Distilling reasoning models and batched inference

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|03 — RLVR, GRPO, and distillation]] · Prev: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards|02 — Improving GRPO: clipping, KL, and format rewards]] · Next: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/04_Frontier_Reasoning_DAPO_DrGRPO_Budget_Forcing_And_Search|04 — Frontier reasoning: DAPO, Dr. GRPO, budget forcing, and search]]

> [!abstract] Abstract
> Frontier reasoning models are too large to serve locally, so a stronger teacher is often used to generate reasoning traces that a smaller dense student learns to reproduce [1][2]. This chapter implements hard distillation in the DeepSeek-R1 style: 12,000 non-overlapping MATH problems are answered by a 671B-parameter teacher, the reasoning trace is wrapped in `<think>...</think>` tags, long sequences are filtered out, and the tokenized dataset is reused across epochs with answer-only cross-entropy loss that masks prompt tokens [1][2]. The DeepSeek-R1 report shows that distilling its reasoning traces into smaller models outperforms RL applied directly to models of comparable size, making distillation a more sample- and compute-efficient route to strong small-model reasoning [2]. The book's Qwen3 0.6B student reaches 45.0% on MATH-500 with a same-family Qwen3 235B-A22B teacher and 33.6% with DeepSeek-R1 traces, in about 3 hours and 15 GB of GPU memory — a fraction of the RLVR run's cost [1]. Appendix E then explains batching and padding-aware attention masks for throughput-oriented evaluation, self-consistency, and distillation, showing 16-minute H100 MATH-500 evaluation at batch size 64 versus 90 minutes single-sequence [1].

**In one sentence:** Distillation turns a one-time teacher expense into a reusable supervised dataset, and answer-only cross-entropy with masked prompt tokens transfers the teacher's reasoning style into a compact student far more cheaply than running RL from scratch.

**If you remember only one thing:** Only compute loss on the answer tokens — masking out the prompt — and always filter and split the teacher dataset before training so the student never sees the evaluation problems.

> [!info] New to distillation?
> Think of a master chef writing detailed recipes for an apprentice. The apprentice does not learn by trial-and-error in a restaurant (RL); instead, they carefully copy the master's step-by-step notes, including how the master thought through tricky substitutions, and practice reproducing them. The master's notes are generated once and can be studied for many epochs. Some fidelity is lost — the apprentice will not reach the master's level — but a compact, fast cook who can handle most orders is far more practical than hiring the master on call every night.

```mermaid
flowchart TD
    MATH["12,000 MATH problems (non-overlapping with MATH-500)"] --> TEACHER["Teacher: DeepSeek-R1 671B or Qwen3 235B"]
    TEACHER --> DS["Teacher dataset: problem, thinking trace, final content"]
    DS --> FMT["format_distilled_answer: think tags + final answer"]
    FMT --> TOK["Tokenize prompt (chat template) + answer (no template) + EOS"]
    TOK --> FILTER["Filter sequences <= 2048 tokens; shuffle; split train/val"]
    FILTER --> LOOP["Distillation loop: cross-entropy on answer tokens only"]
    LOOP --> CKPT["Checkpoints per epoch"]
    CKPT --> EVAL["Evaluate on MATH-500 with verifier + reasoning tokenizer"]
    EVAL --> DEPLOY["Deploy compact reasoning student"]
```

*Figure 1: The end-to-end hard-distillation pipeline. The expensive teacher generation is a one-time offline step; the student's supervised loop reuses tokenized examples across epochs with prompt-masked cross-entropy.*

## 1. Why distill reasoning instead of only RL-ing a small model

DeepSeek-R1's smaller variants were not trained by RL from scratch; they were distilled from the 671B-parameter flagship using teacher-generated reasoning traces [2]. On the MATH-500 benchmark, DeepSeek-R1 reports 91.2% accuracy for the full teacher; distillation into a 0.5B–32B family produced models that outperformed RL-only baselines of comparable size [2][1]. The mechanism is straightforward: RLVR on a small model must *discover* reasoning trajectories through sparse binary rewards, while distillation gives dense next-token supervision over high-quality trajectories that already solve the problems. Discovery through RL is sample-inefficient for small models because many prompts yield identical zero rewards, killing the advantage signal (as seen in earlier chapters) [1].

Cost reinforces the point. The book's full distillation run over 6,670 filtered examples for 3 epochs took about 3 hours and 15 GB of GPU memory, whereas a few GRPO rounds in Chapter 6 took around 12 hours and 70 GB of GPU memory [1]. Teacher generation is a one-time expense: generating all 12,000 DeepSeek-R1 traces via a hosted API cost roughly \$50 [1]. Once the dataset exists, preprocessing and training are cheap and iterable.

**Bad:** running RLVR on a small base model with a small budget and concluding reasoning is unreachable.

**Good:** distilling verified traces from the strongest teacher available, then optionally continuing with RLVR or inference-time scaling on the student [1][2].

## 2. Hard distillation versus soft distillation

*Table 1: Hard versus soft distillation for LLM reasoning.*

| Aspect | Hard distillation | Soft distillation |
|---|---|---|
| Training target | Teacher-generated token IDs (plain text) | Teacher's full logit/probability distribution over vocabulary |
| Loss | Cross-entropy on teacher tokens (supervised fine-tuning) | KL divergence between student and teacher distributions (optionally plus hard loss) |
| Access needed | Teacher's output text only | Teacher logits per token |
| Storage cost | Text sequences (compact) | Full vocabulary distribution per token (huge for long traces) |
| Tokenizer constraint | None; student tokenizer can differ | Teacher and student must share aligned vocabulary/tokenizer |
| Practical availability | Works with hosted APIs that return text | Usually only possible within a self-hosted same-family setup |
| Used by | DeepSeek-R1 distilled small models, this chapter [1][2] | Classic knowledge distillation in vision and same-family LLM distillation |

Soft distillation carries richer information about which alternative tokens the teacher considered plausible, but hosted frontier models generally expose only generated text, not logits [1]. Even where logits are exposed, storing and aligning full distributions for thousands of tokens per trace multiplies storage and compute by vocabulary size. Hard distillation is therefore the practical default for reasoning traces [1].

> [!warning] Production / technical rigor note
> Reusing generated text for training may be restricted by provider usage policies, including OpenAI and Anthropic terms of service; review those policies before using model outputs for training [1]. Also note that distillation is not a free lunch: the student inherits the teacher's failure modes and style biases, and training on teacher outputs whose answers are wrong (9.4% of the book's DeepSeek-R1 dataset) can teach incorrect reasoning patterns unless filtered.

## 3. Generating and loading the teacher dataset

The student learns from the same 12,000 non-overlapping MATH problems used for RLVR in Chapters 6–7, preserving the MATH-500 test separation [1][3]. Each teacher record contains `problem`, `gtruth_answer`, `message_thinking` (reasoning trace), and `message_content` (final solution) [1].

```python
def format_distilled_answer(entry):
    content = str(entry["message_content"]).strip()
    if not content:
        raise ValueError("Missing non-empty 'message_content' field.")
    thinking = str(entry["message_thinking"]).strip()
    return f"<think>{thinking}</think>\n\n{content}"
```

Wrapping the trace in `<think>...</think>` is optional for the math itself but useful for downstream products that want to hide verbose reasoning from end users and show only the final answer [1]. The 12,000-entry DeepSeek-R1 dataset scores 90.6% accuracy (10,871/12,000) under the Chapter 3 verifier, close to its 91.2% on MATH-500 [1]. A second dataset generated by Qwen3 235B-A22B is available for comparison and reaches higher student accuracy because teacher and student share the same model family, tokenizer, and prompt conventions [1].

**Filtering insight:** accuracy of teacher traces matters, but match between teacher and student conventions can matter just as much. The same Qwen3 0.6B student scored 33.6% after 3 epochs of DeepSeek-R1 distillation versus 44.2% with Qwen3 235B-A22B traces [1].

## 4. Tokenizing and formatting examples with prompt loss masking

Distillation reuses the same examples for multiple epochs, so unlike RLVR (which samples on the fly and discards), it is more efficient to format and tokenize the dataset once and cache the processed token IDs [1].

Three formatting decisions matter:

1. **Prompt uses the chat template** (`apply_chat_template=True`, `add_generation_prompt=True`), wrapping the user question in `<|im_start|>user ... <im_end|>` followed by `<|im_start|>assistant` [1].
2. **Answer disables chat wrapping** (`chat_wrapped=False`); otherwise the answer would inject a second assistant-start token, corrupting the concatenated sequence [1].
3. **Append the EOS token** after the answer so the student learns when to stop, and store `prompt_len` so loss can ignore prompt positions [1].

```python
def build_examples(data, tokenizer):
    examples, skipped = [], 0
    for entry in data:
        try:
            prompt = render_prompt(entry["problem"])
            prompt_ids = tokenizer.encode(prompt)
            target_answer = format_distilled_answer(entry)
            answer_ids = tokenizer.encode(target_answer, chat_wrapped=False)
            token_ids = prompt_ids + answer_ids + [tokenizer.eos_token_id]
            if len(token_ids) < 2:
                skipped += 1
                continue
            examples.append({
                "token_ids": token_ids,
                "prompt_len": len(prompt_ids),
            })
        except (KeyError, TypeError, ValueError):
            skipped += 1
    return examples, skipped
```

In the book's run: 12,000 examples formatted, 0 skipped; average length 2,946 tokens, shortest 236, longest 42,005 [1]. Long tails dominate memory and compute, so examples longer than 2,048 tokens are filtered out: 12,000 → 6,695 retained (5,305 removed), bringing the average to 1,180 tokens [1]. The remaining set is shuffled with a fixed seed and split into 6,670 training and 25 validation examples; MATH-500 (500 problems) remains the final benchmark [1].

```python
def filter_examples_by_max_len(examples, max_len=2048):
    return [s for s in examples if len(s["token_ids"]) <= max_len]

filtered_examples = filter_examples_by_max_len(examples, max_len=2048)
rng = random.Random(123)
rng.shuffle(filtered_examples)
train_examples = filtered_examples[25:]
val_examples = filtered_examples[:25]
```

The tokenizer choice must match the evaluation setup: because the teacher traces contain `<think>` tags, the book uses the Qwen3 reasoning tokenizer and later evaluates checkpoints with `--which_model reasoning` so prompt formatting matches training [1]. The chat template is a convention, not a mathematical requirement; the tags and template are kept to align with Qwen3's own reasoning models.

## 5. Answer-only cross-entropy loss

Cross-entropy is the negative average of the correct-token log-probabilities. Returning to the "The capital of Germany is Berlin" example, the summed log-probability is $-16.6250$ over five predicted tokens, so cross-entropy is $16.6250 / 5 = 3.325$ [1]. The book's distillation loss applies the same idea only to teacher answer tokens, masking prompt positions.

$$\mathcal{L}_{\text{CE}}(\theta) = -\frac{1}{T_a}\sum_{t=1}^{T_a} \log \pi_\theta\big(a_t \mid p, a_{<t}\big)$$

- $p$: rendered prompt token IDs, length $L_p$.
- $a_{1:T_a}$: teacher answer tokens including EOS but excluding prompt.
- The model receives `token_ids[:-1]` as input and predicts `token_ids[1:]`; prompt positions are sliced away, starting at `max(prompt_len - 1, 0)` [1].
- Dividing by $T_a$ produces a per-token loss comparable across examples of different lengths.

```python
def compute_example_loss(model, example, device):
    token_ids = example["token_ids"]
    prompt_len = example["prompt_len"]

    input_ids = torch.tensor(
        token_ids[:-1], dtype=torch.long, device=device
    ).unsqueeze(0)
    target_ids = torch.tensor(
        token_ids[1:], dtype=torch.long, device=device
    )

    logits = model(input_ids).squeeze(0)
    answer_start = max(prompt_len - 1, 0)
    answer_logits = logits[answer_start:]
    answer_targets = target_ids[answer_start:]

    return torch.nn.functional.cross_entropy(answer_logits, answer_targets)
```

The equivalent custom computation via summed log-probabilities divided by answer token count gives the same 1.68 loss on the sample used in the book; PyTorch's `cross_entropy` is the optimized equivalent and the one used for training [1].

> [!question]- Think first: Why is the loss sliced at `prompt_len - 1` and not at `prompt_len`?
> **Solution:** Inputs and targets are shifted by one token: position $i$ of the model input predicts token $i+1$. The final prompt token sits at input index `prompt_len - 1`, and its prediction is the *first answer token*. Therefore answer-loss starts at index `prompt_len - 1`, so the first answer token is trained while all earlier prompt positions are excluded.

## 6. Training loop and validation monitoring

The training loop is a standard supervised PyTorch loop wrapped in epochs. Each epoch shuffles the training examples with a fixed-seed RNG, computes answer-only cross-entropy for each example, backpropagates, optionally clips gradients, steps AdamW, and periodically evaluates validation loss [1].

```python
def train_distillation(
    model, train_examples, val_examples, device,
    epochs=2, lr=5e-6, grad_clip_norm=1.0,
    seed=123, log_every=50, checkpoint_dir="checkpoints",
):
    optimizer = torch.optim.AdamW(model.parameters(), lr=lr)
    model.train()
    total_steps = epochs * len(train_examples)
    global_step = 0
    rng = random.Random(seed)

    for epoch in range(1, epochs + 1):
        epoch_examples = list(train_examples)
        rng.shuffle(epoch_examples)

        for example in epoch_examples:
            global_step += 1
            optimizer.zero_grad()
            loss = compute_example_loss(model, example, device)
            loss.backward()
            if grad_clip_norm is not None:
                torch.nn.utils.clip_grad_norm_(
                    model.parameters(), grad_clip_norm
                )
            optimizer.step()

            if log_every and global_step % log_every == 0:
                val_loss = evaluate_examples(model, val_examples, device)
                model.train()
                print(
                    f"[Epoch {epoch}/{epochs} Step {global_step}/{total_steps}] "
                    f"train_loss={loss.item():.4f} val_loss={val_loss:.4f}"
                )

        save_checkpoint(model, checkpoint_dir, global_step, suffix=f"epoch{epoch}")
    return model


@torch.no_grad()
def evaluate_examples(model, examples, device):
    was_training = model.training
    model.eval()
    total, n = 0.0, 0
    for example in examples:
        total += compute_example_loss(model, example, device).item()
        n += 1
    if was_training:
        model.train()
    return total / n
```

Why a minimum of two epochs? The book's short demo run (10 examples, 2 epochs) shows both losses falling from 0.9648/0.9082 at step 5 to 0.7148/0.8586 at step 20 [1]. Validation loss on the fixed 25-example held-out set is the cleaner progress signal; training loss fluctuates with sample order and recent updates [1]. In the full 3-epoch run, validation loss drops sharply early and then flattens (0.5436 → 0.5349 → 0.5343), indicating most learning happens in epoch 1 with diminishing returns afterward [1].

## 7. Evaluation, trade-offs, and where distillation fits

Checkpoints load exactly like RLVR checkpoints and are evaluated on the 500-problem MATH-500 benchmark using the reasoning tokenizer and `max_new_tokens=4096` [1].

*Table 2: MATH-500 accuracy of distilled Qwen3 0.6B students versus baselines (Raschka 2026, Table 8.1).*

| Method | Epoch | Final validation loss | MATH-500 accuracy |
|---|---|---|---|
| Base Qwen3 0.6B | — | — | 15.2% |
| Reasoning Qwen3 0.6B (reference) | — | — | 48.2% |
| Distilled from DeepSeek-R1 | 1 | 0.5436 | 30.6% |
| Distilled from DeepSeek-R1 | 2 | 0.5349 | 32.4% |
| Distilled from DeepSeek-R1 | 3 | 0.5343 | 33.6% |
| Distilled from Qwen3 235B-A22B | 1 | 0.4043 | 45.0% |
| Distilled from Qwen3 235B-A22B | 2 | 0.3963 | 43.8% |
| Distilled from Qwen3 235B-A22B | 3 | 0.3948 | 44.2% |

Key trade-offs visible in the table [1]:

- **Teacher-student student ceiling:** the 0.6B student never matches the 91–92% teachers; it recovers a useful fraction of teacher behavior at a tiny fraction of deployment cost. Larger students (4B, 30B) recover more, at higher training cost.
- **Same-family advantage:** Qwen3 235B-A22B teacher outputs reach 45.0% after one epoch versus 33.6% for DeepSeek-R1 after three epochs, likely because tokenizer, prompt template, and response style align with the student [1].
- **Diminishing returns:** DeepSeek-R1 accuracy rises from 30.6% to 33.6% across epochs while validation loss barely moves; Qwen3 accuracy actually slightly declines after epoch 1 despite falling validation loss, illustrating that validation loss measures token-level agreement with teacher traces, not task accuracy.
- **Checkpoint evaluation matters:** validation loss alone is insufficient; evaluate periodically on the benchmark to avoid choosing an epoch that fits teacher style but loses accuracy.

For practitioners, distillation is the pragmatic first move for small-model reasoning, followed by optional RLVR refinement and inference-time scaling (self-consistency, self-refinement). Combining all three — distill from a strong teacher, continue with RLVR, deploy with inference-time scaling — is the book's recommended next experiment [1].

> [!question]- Think first: Validation loss keeps decreasing from epoch 1 to epoch 3, but MATH-500 accuracy falls for the Qwen3 teacher run (45.0% → 44.2%). How can both be true?
> **Solution:** Validation loss measures how well the student matches the teacher's next-token distribution on held-out teacher traces; accuracy measures whether the student's own generated final answer is correct on a separate benchmark. Additional epochs reduce token-level disagreement with teacher phrasing while potentially overfitting to stylistic quirks or length patterns that hurt independent verification performance. Teacher traces can also contain wrong answers, and fitting them more closely can teach confident wrong reasoning.

## 8. Appendix E: batching, padding, and attention masks

Batching is a **throughput** optimization, not a universal speedup: latency is how fast one prompt finishes, throughput is how many prompts finish per unit time. Single-example generation is best for understanding, debugging, and minimizing latency; batching processes multiple prompts in one rectangular tensor and reduces total runtime when hardware is underutilized [1]. On small models and CPUs, padding overhead can offset the benefit [1].

Two cases arise:

- **Same-prompt batches** (self-consistency samples, GRPO rollouts): every row has the same prompt length, so no padding is needed and the regular `Qwen3Model` works; the batch dimension holds independent continuations [1].
- **Different-length batches** (MATH-500 evaluation, distillation): rows must be padded to the maximum length, requiring padding-aware attention masks and a batched model (`qwen3_batched`) [1].

With left padding, shorter prompts receive pad tokens (e.g. EOS token ID 151643) on the left, and an `attn_mask` marks padded positions (`True` = padded). The model builds a causal mask internally and uses `attn_mask` to mask padded keys and zero padded queries so that padded positions do not influence real tokens' attention [1].

```python
import torch

def collate_left_padded(prompts, tokenizer):
    tokenized = [tokenizer.encode(p) for p in prompts]
    pad_id = tokenizer.pad_token_id
    max_len = max(len(t) for t in tokenized)
    left_padded = [
        [pad_id] * (max_len - len(t)) + t for t in tokenized
    ]
    input_ids = torch.tensor(left_padded, dtype=torch.long)
    attn_mask = torch.tensor([
        [True] * (max_len - len(t)) + [False] * len(t)
        for t in tokenized
    ])
    return input_ids, attn_mask
```

Generation with finished rows has two variants: the basic `generate_text_basic_batched_cache` keeps every row in the active batch until the longest row finishes, forcing completed rows to keep emitting EOS so the tensor shape stays aligned, then postprocessing strips tokens after EOS [1]. The `_stop` variant removes finished rows from active compute as soon as they emit EOS, saving work when sequence lengths vary widely [1].

The same patterns apply chapter by chapter [1]:

*Table 3: Batched script variants and what each batches.*

| Chapter | Script variant | Batch dimension | Padding-aware model needed? | CLI knob |
|---|---|---|---|---|
| 3 | `evaluate_math500_batched.py` | Different prompts/answers | Yes | `--batch_size 64` |
| 4 | `self_consistency_math500_batched.py` | Repeated prompt, multiple samples | No (same prompt length) | `--num_samples 3` |
| 6 | `rlvr_grpo_original_no_kl_batched.py` | Multiple rollouts per prompt | No (same prompt) | `--batch_size 4`, `--num_rollouts 8` |
| 8 | `distill_batched.py` | Different-length distillation examples | Yes | `--batch_size 32` |

Appendix E reports memory and runtime for single-sequence versus batched execution on H100 and DGX Spark hardware [1]:

*Table 4: RAM use and runtime comparison, single-sequence versus batched (Raschka 2026, Table E.1).*

| Script | Batch size | RAM | H100 total time | DGX Spark total time |
|---|---|---|---|---|
| `evaluate_math500.py` | — | 1.8 GB | 90 min | 174 min |
| `evaluate_math500_batched.py` | 64 | 23.39 GB | 16 min | 108 min |
| `self_consistency_math500.py` | — | 1.79 GB | 252 min | 340 min |
| `self_consistency_math500_batched.py` | 3 | 2.45 GB | 129 min | 243 min |
| `rlvr_grpo_original_no_kl.py` | — | 43.35 GB | 68 min | 63 min |
| `rlvr_grpo_original_no_kl_batched.py` | 4 | 44.91 GB | 19 min | 23 min |
| `distill.py` | — | 8.29 GB | 10 min | 32 min |
| `distill_batched.py` | 4 | 8.34 GB | 9 min | 28 min |

Batching always helped in the book's measurements, but the gain is workload-dependent: MATH-500 evaluation drops from 90 to 16 minutes on H100 (5.6×) at the cost of 14× RAM, while distillation improves only marginally (10 → 9 min) because the single-batch GPU is already well utilized and mask-generation overhead offsets the parallelism for the small model [1]. For RLVR rollouts, batch size 4 cuts H100 time from 68 to 19 minutes because the unbatched loop was generation-bound and underutilized [1].

> [!warning] Production / technical rigor note
> Batched training memory scales with activations for every example in the batch and every token in the padded sequence — resources scale roughly linearly with `batch_size × max_seq_len`, and attention memory can grow further without memory-efficient kernels such as FlashAttention [4] or paged KV-cache management in serving stacks [5]. Increase batch size gradually until hitting memory or throughput limits; the book's chapter 8 batched script uses batch size 4 for exactly this reason [1].

## Key takeaways

- Distillation trains a compact student on teacher-generated reasoning traces; DeepSeek-R1's smaller models show this beats RL training of comparably sized small models [1][2].
- Hard distillation needs only teacher text and dominates in practice; soft distillation needs aligned tokenizers and full teacher logits and is rarely available from hosted APIs.
- Teacher generation is a one-time offline cost; the cached tokenized dataset is then reused across epochs and is cheap to iterate on relative to RLVR.
- Format each example as chat-templated prompt + untemplated `<think>...</think>` answer + EOS, store `prompt_len`, and compute cross-entropy only on answer tokens.
- Filter out outlier-long sequences (the book caps at 2,048 tokens, removing 5,305 of 12,000 examples) and keep a small validation split plus the untouched MATH-500 benchmark.
- Validation loss is a token-agreement signal, not accuracy: track MATH-500 periodically and expect diminishing or even reversed accuracy gains in later epochs.
- Same-family teachers (Qwen3 235B-A22B for a Qwen3 0.6B student) can outperform stronger cross-family teachers (DeepSeek-R1) due to tokenizer and style alignment.
- Batching increases throughput by processing multiple sequences in a rectangular tensor; different-length batches require left padding plus a padding-aware attention mask, while same-prompt batches need neither.
- Batch-size gains vary: large for underutilized evaluation/RL loops, marginal for already-saturated distillation training; memory grows with batch size and sequence length.

## Chapter exam

Pass bar: reproduce the masking math, the tokenization pipeline, and the padding mask logic from memory — see [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1
A training example has prompt length 12 and total length 40 (including EOS). A logits tensor has shape `[39, vocab]`, and targets are `token_ids[1:]` of length 39. Which indices of `answer_logits` and `answer_targets` enter cross-entropy, and how many answer tokens are scored?

> [!success]- Show solution
> **Answer:** `answer_start = max(prompt_len - 1, 0) = 11`. `answer_logits = logits[11:]` has 28 rows (indices 11 through 38); `answer_targets = target_ids[11:]` has 28 targets. 28 answer tokens are scored (positions 12 through 39 of the full sequence, i.e. the first answer token through EOS).
>
> **Why:** Input position $i$ predicts token $i+1$. The last prompt token is at input index 11, whose prediction is the first answer token at sequence position 12. Excluding prompt positions 0–10 masks all prompt tokens from the loss.

### Question 2
Why does `build_examples` encode the answer with `chat_wrapped=False`, while the prompt uses the chat template with `add_generation_prompt=True`? What would go wrong otherwise?

> [!success]- Show solution
> **Answer:** The prompt must end with `<|im_start|>assistant` so the model conditions on the assistant role. If the answer were also chat-wrapped, encoding it would prepend its own `<|im_start|>assistant` (and potentially `<|im_end|>`), inserting a duplicate assistant-start marker in the middle of the training sequence. `chat_wrapped=False` encodes only the raw `<think>...</think>` answer plus its naturally occurring EOS (`<im_end|>`), preserving one clean sequence.
>
> **Why:** Training on a concatenated sequence with duplicated role markers teaches the model malformed chat transitions and wastes context on spurious tokens.

### Question 3
In the book's hard-distillation run, why did validation sqrt loss decrease from 0.5436 to 0.5343 across three epochs while MATH-500 accuracy improved only from 30.6% to 33.6%? What would you check before concluding more epochs will help?

> [!success]- Show solution
> **Answer:** Most of the learnable teacher-trace structure is captured in epoch 1; later epochs yield small token-level agreement gains (lower validation loss) with proportionally tiny or absent task-accuracy gains. Before adding epochs, evaluate each checkpoint on MATH-500: for the Qwen3 235B teacher run, accuracy actually decreased after epoch 1 despite lower validation loss, showing overfitting to teacher phrasing. Check validation loss/accuracy curves, sequence-length distribution, and teacher-trace answer correctness.
>
> **Why:** Cross-entropy on teacher text measures stylistic and token-level imitation, not independent correctness on the benchmark; the two can decouple.

### Question 4
Compare hard distillation and RLVR for training a Qwen3 0.6B student on the same 12,000 MATH problems in terms of supervision density, data reuse, and infrastructure needs.

> [!success]- Show solution
> **Answer:** RLVR supervision is sparse: one binary reward per complete rollout, no gradient when all rollouts agree, requires repeated online rollouts and a verifier at every step, and took ~12 h / 70 GB for a few rounds in the book. Hard distillation supervision is dense: a cross-entropy gradient at every answer token, cached tokenized dataset reused across epochs, no verifier during training, and took ~3 h / 15 GB for 3 full epochs. RLVR needs no teacher dataset generation; distillation needs teacher traces generated once (~\$50 for 12,000 DeepSeek-R1 traces).
>
> **Why:** Distillation converts the problem into supervised learning with dense labels; RLVR keeps the model exploring, which is more expensive per example but can discover solutions beyond teacher traces and allows optimization against verifiable correctness directly [1][2].

### Question 5
Two prompts tokenize to lengths 4 and 6. For a batch with left padding and `pad_id=151643`, write the padded `input_ids` and `attn_mask` rows and explain how the padding mask modifies the causal mask.

> [!success]- Show solution
> **Answer:** Prompt 1 padded: `[151643, 151643, t1, t2, t3, t4]`; prompt 2: `[t5, t6, t7, t8, t9, t10]`. `attn_mask` rows: `[True, True, False, False, False, False]` and `[False, False, False, False, False, False]`.
> For row 1, padded key positions 0–1 are masked out (set to 1 in the combined causal mask), so real tokens can attend only to themselves and later real tokens with causal restriction, never to pad tokens. Padded queries are zeroed out so they do not contribute attention output; the remaining sub-mask on real tokens reproduces the standard 4-token causal mask.
>
> **Why:** Causal masking prevents looking forward; padding masking prevents a different form of leakage (attending to dummy tokens) and prevents real tokens' output from depending on batch-padding length, so batched results match single-example results.

### Question 6
With `pad_id=151643` as EOS (or a dedicated pad token), the basic batched generator keeps finished rows emitting EOS until all rows finish. Why must it postprocess rows by truncating at the first EOS? What does `_stop` do differently?

> [!success]- Show solution
> **Answer:** Finished rows are forced to keep producing EOS so the batch tensor shape stays rectangular across decode steps; without truncation, decoded output would include repeated EOS tokens beyond the true stopping point. Postprocessing finds the first EOS position in each row and slices `row[:eos_pos]`. The `_stop` variant instead removes finished rows from the active compute batch as soon as they emit EOS, reducing wasted forward computation on rows that are already done.
>
> **Why:** Batch generation synchronizes steps; a finished sequence must either emit placeholder tokens (simple, more compute) or be compacted out of the batch (faster, more bookkeeping).

### Question 7
You have 4× H100 memory headroom for exactly one run. Should you spend it on batch size 64 for MATH-500 evaluation or on batch size 4 for RLVR rollouts? What does Table E.1 suggest about the risk of extrapolating speedups?

> [!success]- Show solution
> **Answer:** For evaluation, batch 64 uses 23.4 GB versus 1.8 GB and cuts H100 time 90 → 16 min (5.6×). For RLVR, batch 4 uses 44.9 GB versus 43.4 GB and cuts time 68 → 19 min (3.6×). Both give large speedups, but the distillation row shows only 10 → 9 min (1.1×), demonstrating that batching speedup depends on how underutilized the GPU is in single-sequence mode and on mask-generation overhead; one cannot extrapolate a fixed speedup factor across workloads or hardware (DGX Spark gains are smaller: 174 → 108 min for eval).
>
> **Why:** Throughput improvement is bounded by hardware saturation; when a workload already utilizes the GPU (as in distillation), adding batch parallelism mostly adds memory and mask overhead instead of speed.

### Question 8
Design a teacher-trace filtering policy before distillation that improves on the book's simple length filter, given both `gtruth_answer` and `message_content`.

> [!success]- Show solution
> **Answer:** (1) Verify each teacher `message_content` final answer against `gtruth_answer` using the deterministic verifier; discard traces whose final answer is wrong or unparseable (the DeepSeek-R1 dataset has 9.4% wrong answers). (2) Keep traces that follow the required `<think>...</think>` + boxed format, deduplicate near-identical traces per problem, and filter by length against a token budget chosen from the length distribution to balance retention and memory. (3) Stratify the validation split by problem level/type and keep MATH-500 strictly held out. (4) Optionally cap reasoning-step length or sample a fixed token budget for very long correct traces.
>
> **Why:** Correctness filtering removes supervision that would teach wrong reasoning; format checks enforce consistent output structure; de-duplication and length filtering control memory and style overfitting; strict benchmark separation preserves evaluation validity.

## References

[1] Sebastian Raschka (2026). *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. — Chapter 8: hard and soft distillation, teacher dataset preparation and filtering, prompt-masked cross-entropy, distillation training loop, MATH-500 results; Appendix E: batching, padding-aware masks, and RAM/runtime comparisons.

[2] DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — Reports that distilling DeepSeek-R1 reasoning traces into smaller dense models outperforms RL training of comparable small models.

[3] Dan Hendrycks, Collin Burns, Saurav Kadavath et al. (2021). *Measuring Mathematical Problem Solving With the MATH Dataset.* arXiv:2103.03874. https://arxiv.org/abs/2103.03874 — Introduces the MATH benchmark and its 500-problem test subset used throughout the evaluation pipeline.

[4] Tri Dao, Daniel Y. Fu, Stefano Ermon et al. (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — IO-aware exact attention that reduces memory overhead for long sequences, relevant to batched training memory scaling.

[5] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — Introduces paged KV-cache memory management for high-throughput batched LLM serving.

**Next chapter:** Continue to frontier RLVR methods, budget forcing, evaluation, and chat interfaces in [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/04_Frontier_Reasoning_DAPO_DrGRPO_Budget_Forcing_And_Search|04 — Frontier reasoning: DAPO, Dr. GRPO, budget forcing, and search]].
