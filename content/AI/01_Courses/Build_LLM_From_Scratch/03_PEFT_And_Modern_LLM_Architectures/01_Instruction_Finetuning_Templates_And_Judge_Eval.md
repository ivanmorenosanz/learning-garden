---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6 — Chapter 7 and Appendix A"
  - "Chunting Zhou et al. (2023), LIMA: Less Is More for Alignment, arXiv:2305.11206"
  - "Lianmin Zheng et al. (2023), Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, arXiv:2306.05685"
  - "Long Ouyang et al. (2022), Training language models to follow instructions with human feedback, arXiv:2203.02155"
  - "Marah Abdin et al. (2024), Phi-3 Technical Report: A Highly Capable Language Model Locally on Your Phone, arXiv:2404.14219"
related:
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA|03 — Classification, instruction finetuning, and LoRA]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
tags:
  - ai
  - llm
  - instruction-tuning
  - sft
  - prompt-template
  - llm-as-a-judge
  - limas
  - build-llm-from-scratch
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Instruction finetuning templates and judge evaluation

> Up: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Theme 3 — PEFT and modern LLM architectures]] · Prev: [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA|03 — Classification, instruction finetuning, and LoRA]] · Next: [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/02_LoRA_QLoRA_And_DoRA_From_Scratch|02 — LoRA, QLoRA, and DoRA from scratch]]

> [!abstract] Abstract
> Supervised instruction finetuning (SFT) turns a next-token pretraining model into an assistant by training it on prompt–response demonstrations while computing cross-entropy only on response tokens [1][4]. This chapter formalizes the data contract behind that objective: model-specific chat templates (Alpaca, Phi-3, ChatML), tokenizer-level boundary markers, dynamic per-batch padding in a custom collate function, and `-100` label masking that excludes instructions and padding from the loss [1][5]. It then examines the data-efficiency evidence of LIMA, where 1,000 carefully curated demonstrations matched or outperformed models trained on tens of thousands of noisier examples [2], and the evaluation bottleneck that follows—automated LLM-as-a-judge scoring with MT-Bench-style pairwise and single-answer grading, its position, verbosity, and self-enhancement biases, and the swap-order and human-calibration controls that make judge scores trustworthy [3]. The scope is the complete SFT data-and-evaluation pipeline; parameter-efficient adapters and frontier architectures are covered in the next two chapters.

**In one sentence:** Instruction finetuning is a masked next-token objective whose effective quality is set jointly by the chat template, the batch-level collation and loss mask, the curation quality of the demonstrations, and the calibration of the judge used to score outputs.

**If you remember only one thing:** The tokenizer template and the `-100` mask define exactly which tokens the model is trained to emit, and a judge eval is only meaningful when its agreement with human preferences and its ordering biases have been measured.

> [!info] New to instruction finetuning?
> Think of a pretrained model as an autocomplete engine that has read everything but was never taught the format of a conversation. A chat template is the envelope that labels who is speaking—system, user, or assistant—so the model can tell where an instruction ends and where its reply must begin. Loss masking is the rule that the student is graded only on the answer it writes, not on the question printed on the exam paper. And an LLM judge is a fast teaching assistant who grades thousands of exam papers in minutes; you trust the grades only after checking how often the assistant agrees with human graders and whether it favors long answers or answers written in its own style.

Figure 1 traces how one raw demonstration becomes a supervised training batch and then an evaluated prediction. Each stage has a failure mode: a wrong template misplaces the assistant boundary, a wrong mask dilutes or corrupts the gradient, static padding wastes memory, and an uncalibrated judge rewards style over correctness.

```mermaid
flowchart LR
    RAW["Raw example: instruction, input, response"] --> TPL["Chat template: Alpaca, Phi-3, or ChatML"]
    TPL --> TOK["Tokenizer + special tokens"]
    TOK --> COLL["Custom collate_fn: dynamic batch padding"]
    COLL --> MASK["Labels: -100 on prompt and pad, response IDs kept"]
    MASK --> LOSS["Masked cross-entropy: response tokens only"]
    LOSS --> SFT["SFT checkpoint"]
    SFT --> GEN["Generate responses on eval prompts"]
    GEN --> JUDGE["LLM-as-a-judge: pairwise swap or rubric score"]
    JUDGE --> CAL["Human calibration: agreement, bias audit"]
```

*Figure 1: End-to-end instruction finetuning and evaluation dataflow. Prompt formatting, dynamic collation, and loss masking define the training signal; generation plus calibrated judging closes the loop [1][2][3].*

## 1. From pretraining to supervised instruction finetuning

Pretraining minimizes $-\sum_t \log p_\theta(x_t \mid x_{<t})$ over unlabeled text, so the model learns the distribution of documents but not the convention that a user instruction should be followed by a helpful response [1]. Supervised instruction finetuning (SFT) keeps the same causal language-modeling head and next-token objective but restricts the training distribution to prompt–response pairs and removes prompt tokens from the loss [1][4]. The resulting objective is conditional likelihood $\log p_\theta(y \mid x)$: given a formatted prompt $x$, maximize the probability of the demonstration response $y$ [4].

This framing explains why SFT alone does not create new knowledge in the way pretraining does. The pretrained model already stores facts and linguistic patterns; SFT primarily teaches the model to condition on instructions, adopt an assistant style, follow formatting constraints, and stop at an end-of-turn token [1][2]. Ouyang et al. demonstrated that a small amount of supervised demonstration data followed by preference optimization can make a 1.3B-parameter model more preferred than a 175B base model, showing that alignment and instruction-following behavior are separable from raw scale [4].

## 2. Chat templates and special-token boundaries

A chat template is a deterministic string format that wraps roles and content into a single token stream. The model never sees "role = assistant" as a separate tensor field during standard causal training; it sees literal text and special tokens such as `### Response:` or `<|im_start|>assistant` that the tokenizer treats as atomic IDs. The template must match the one used at inference, because the model learns the conditional distribution *after* that exact prefix [1][5].

*Table 1: Common instruction-tuning chat templates and the boundary they teach the model.*

| Template | Prompt wrapper (compact form) | Assistant marker | Typical use and masking rule |
|---|---|---|---|
| Alpaca [1] | `Below is an instruction... ### Instruction:\n{instruction}\n\n### Input:\n{input}\n\n### Response:\n` | `### Response:\n` starts the response | Raschka Chapter 7; mask all tokens before the response marker and keep response + EOS |
| Phi-3 [5] | `<\|system\|>\n{system}<\|end\|>\n<\|user\|>\n{user}<\|end\|>\n<\|assistant\|>\n` | `<\|assistant\|>\n` | Role-tagged special tokens from the tokenizer; mask through the assistant marker, keep assistant text and `<\|end\|>` |
| ChatML | `<\|im_start\|>system\n{system}<\|im_end\|>\n<\|im_start\|>user\n{user}<\|im_end\|>\n<\|im_start\|>assistant\n` | `<\|im_start\|>assistant\n` | Widely used open-weight convention; mask through the final assistant header, supervise until `<\|im_end\|>` |

The Alpaca template in Raschka's Chapter 7 has three string fields—`instruction`, optional `input`, and `output`—and appends the end-of-text token after the response [1]. The Phi-3 and ChatML templates instead emit explicit role tokens such as `<|user|>` and `<|assistant|>` that are registered as special tokens in the tokenizer; this avoids ambiguity when user content contains the literal word "instruction" or "Response" [5]. In production systems, the tokenizer's `chat_template` (a Jinja string stored in the tokenizer configuration) is the single source of truth for this formatting, and training, evaluation, and serving must load the same template.

**Bad:** concatenating `"User: " + prompt + " Assistant: " + response` manually in the training script while the inference server applies the tokenizer's built-in `apply_chat_template`. The model learns one assistant boundary and is prompted with another, so outputs drift into completing the prompt or hallucinating role markers.

**Good:** call the tokenizer's template function for both training and inference, tokenize prompt and response separately to find the exact assistant-token boundary, and assert that the prompt token prefix matches the formatted inference prompt [1][5].

> [!warning] Production / technical rigor note
> A chat template can introduce *tokenization boundary drift*: tokenizing `prompt + response` as one string may merge characters across the junction differently from tokenizing `prompt` and `response` separately. Always locate the assistant boundary by tokenizing the formatted prompt prefix and checking that it is a prefix of the full tokenization; if it is not, re-tokenize the full string and locate the boundary using the stable special token ID, or add the special marker as a dedicated token so it cannot merge with neighboring text.

The boundary token is also the anchor for the loss mask, so verify it once at the tokenizer level rather than patching string indices deep in the training loop.

> [!question]- Think first: Why must a special assistant marker be registered as a single special token rather than spelled as ordinary text like `"### Response:\n"`?
> **Solution:** Registered special tokens receive fixed single IDs and are never split by byte pair encoding, so the model has a stable boundary symbol and the training script can locate the exact split index reliably. Ordinary text can tokenize into multiple subwords and can merge with surrounding whitespace or neighboring characters, making the prompt/response boundary fragile and allowing user content that contains the same text to spoof a role transition. The Alpaca template works for small teaching models because the boundary phrase is consistent, but adding it to the tokenizer as a special token is the robust production design [1][5].

## 3. Dynamic padding, custom collation, and loss masking

Each prompt–response pair has a different length. Padding every example to the dataset maximum is simple but wastes computation: in a causal transformer, attention and feed-forward cost scale with sequence length, so padding short examples to a long maximum burns memory on tokens whose outputs are masked anyway. **Dynamic padding** pads only to the longest sequence in the current mini-batch [1]. A custom `collate_fn` performs this per-batch operation and constructs the aligned label tensor at the same time.

> [!note] Formal definition — Dynamic padding and masked SFT loss
> For a batch of $B$ tokenized examples with input lengths $\ell_i$ and context limit $L_{\max}$, the padded batch width is
>
> $$T_b = \min\!\left(L_{\max},\, \max_{1 \le i \le B} \ell_i\right).$$
>
> Each example $i$ has input IDs $\mathbf{x}_i \in \mathbb{Z}^{T_b}$ padded with `pad_id`, and labels $\mathbf{y}_i \in \mathbb{Z}^{T_b}$ equal to the token IDs on response positions and `-100` on prompt and padding positions. With logits $\mathbf{z}_{i,t}\in\mathbb{R}^{V}$ and shift alignment, the loss is
>
> $$\mathcal{L}_{\text{SFT}} = -\frac{1}{\sum_{i,t} m_{i,t}} \sum_{i=1}^{B}\sum_{t=1}^{T_b} m_{i,t}\,\log \frac{\exp(z_{i,t-1,\,x_{i,t}})}{\sum_{v=1}^{V}\exp(z_{i,t-1,\,v})}, \qquad m_{i,t} = \mathbb{1}[y_{i,t}\ne -100].$$
>
> - $\ell_i$: unpadded length of example $i$; $T_b$: batch width after dynamic padding.
> - $m_{i,t}$: loss mask; the denominator counts only supervised response tokens, not prompt or padding.
> - $z_{i,t-1}$: logits at position $t-1$ predicting token $x_{i,t}$; `-100` is PyTorch's default `ignore_index` [1].

```python
import torch
from torch.nn.utils.rnn import pad_sequence

def encode_sft_example(example, tokenizer, max_len=1024):
    """Return input_ids and labels for one instruction-response example."""
    prompt = format_prompt(example)          # e.g. Alpaca or tokenizer.apply_chat_template
    response = example["output"] + tokenizer.eos_token
    prompt_ids = tokenizer.encode(prompt)
    full_ids = tokenizer.encode(prompt + response)[:max_len]

    # Robust boundary: verify the prompt prefix matches, else fall back to special-token search.
    if full_ids[:len(prompt_ids)] == prompt_ids:
        prompt_len = min(len(prompt_ids), len(full_ids))
    else:
        marker = getattr(tokenizer, "assistant_marker_id", None)
        assert marker is not None, "Template boundary drifted; add a special marker token."
        positions = [i for i, tok in enumerate(full_ids) if tok == marker]
        prompt_len = positions[-1] + 1 if positions else 0

    labels = list(full_ids)
    labels[:prompt_len] = [-100] * prompt_len
    return torch.tensor(full_ids, dtype=torch.long), torch.tensor(labels, dtype=torch.long)

def collate_sft(batch, pad_id=50256):
    """Dynamic padding to the longest sequence in this batch only."""
    inputs = pad_sequence([x for x, _ in batch], batch_first=True, padding_value=pad_id)
    labels = pad_sequence([y for _, y in batch], batch_first=True, padding_value=-100)
    attention_mask = (inputs != pad_id).long()
    return {"input_ids": inputs, "labels": labels, "attention_mask": attention_mask}

def sft_loss(logits, labels):
    # logits: [B, T, V], labels: [B, T]; shift for next-token prediction.
    return torch.nn.functional.cross_entropy(
        logits[:, :-1, :].reshape(-1, logits.size(-1)),
        labels[:, 1:].reshape(-1),
        ignore_index=-100,
    )
```

A worked example shows the memory and loss consequences. Suppose a batch has three examples with token lengths 128, 192, and 256 and the dataset maximum is 1,024. Static padding produces a tensor of shape $3 \times 1024 = 3{,}072$ positions, whereas dynamic padding produces $3 \times 256 = 768$ positions—a $4\times$ reduction in sequence work for this batch. Suppose the third example has 64 prompt tokens and 192 response tokens (including EOS). Its labels contain 64 entries of `-100` followed by 192 token IDs. After the shift, the first supervised prediction is at logit position 63 predicting token 64 (the first response token from the last prompt token), and the last is at position 254 predicting EOS at position 255. The denominator of the batch loss is $128 + 192 + 192$ minus each example's prompt length, so the reported loss is an average over response tokens only [1].

> [!question]- Think first: A batch mixes a 40-token example with a 1,000-token example. Dynamic padding still pads the short example to 1,000 tokens. What are two ways to capture most of the padding savings without changing the objective?
> **Solution:** First, sort or bucket training examples by length so batches contain similar lengths, then shuffle bucket order each epoch; this dramatically reduces average padding while preserving stochasticity. Second, use sequence packing with a block-diagonal causal mask (or reset attention between examples) to fill fixed-length blocks with multiple examples; labels across boundaries are masked so loss is unchanged. Both keep the per-token objective identical while cutting wasted padding compute [1].

## 4. LIMA and the data-quality hypothesis

LIMA (Less Is More for Alignment) finetuned a 65B-parameter LLaMA model on only 1,000 carefully curated prompt–response examples, with no reinforcement learning and no reward model [2]. The authors selected prompts to cover diverse tasks and responses that were well-formatted, useful, and stylistically consistent, then compared the resulting model against strong baselines in human preference studies. LIMA's responses were preferred to Bard's in 43% of cases, to DaVinci003's in 58%, and to Alpaca 65B (trained on 52,000 examples) in 65% of cases, while tying or losing in the rest [2]. The paper proposed the **Superficial Alignment Hypothesis**: most of a model's capability is learned during pretraining, and alignment mainly teaches the model *which* output format and style to use when responding [2].

The result does not say that data volume is irrelevant. It says that when the base model already contains the required knowledge and skills, marginal SFT data dominated by low-quality or redundant examples contributes less than a small set of high-quality, diverse demonstrations [2]. LIMA also reported that performance degraded when the dataset was increased with lower-quality examples, and that the model still struggled with robustness, factual reliability, and difficult reasoning tasks—areas that require more than style alignment [2]. Later pipelines therefore combine curated SFT data with preference optimization or verifiable-reward reinforcement learning rather than treating SFT volume as a substitute for capability [4].

*Table 2: Data-quality versus data-quantity trade-offs in supervised instruction tuning.*

| Regime | Training signal | Strength | Failure mode |
|---|---|---|---|
| Large noisy SFT set (tens of thousands of examples) | Broad coverage, imitation | Covers many task formats and edge cases | Learns inconsistent style, factual errors, and verbosity from noisy references |
| Small curated SFT set (LIMA-style, ~1,000) | High-quality style and format [2] | Efficient alignment; removes low-quality imitation targets | Limited coverage of rare tasks; cannot add knowledge the base lacks |
| Curated SFT plus preference optimization | Imitation followed by pairwise preference [4] | Learns helpfulness and harmlessness beyond imitation | Reward hacking and annotation cost; more complex training loop |
| SFT plus verifiable-reward RL | Programmatically checked answers | Improves reasoning and correctness beyond style | Needs a reliable verifier and careful reward design |

**Bad:** treating the demo set as "the more rows the better" and scraping 100,000 unfiltered prompt–response pairs whose labels disagree on formatting, tone, and factual correctness, then evaluating only training loss.

**Good:** deduplicate and curate demonstrations for correctness, diversity, and consistent format, hold out a balanced evaluation set, and track human or calibrated-judge preference against a smaller clean baseline [2][3].

## 5. Automated evaluation with LLM-as-a-judge

Once the model produces free-form answers, exact-match accuracy is rarely sufficient. LLM-as-a-judge evaluation uses a strong language model to score candidate responses against a reference or against each other [3]. Zheng et al.'s MT-Bench introduced a standardized protocol: 80 high-quality multi-turn questions spanning eight categories (writing, roleplay, reasoning, math, coding, extraction, STEM, and humanities), each answered by two models and scored by a judge model on a 1–10 scale, plus pairwise judgments [3]. The paper reported that GPT-4 judgments agreed with human judgments about 80% of the time, close to the 81% agreement between humans themselves, while also documenting systematic biases [3].

*Table 3: Documented LLM-judge biases and practical mitigations [3].*

| Bias | Mechanism | Mitigation |
|---|---|---|
| Position bias | Judge prefers the first (or later) answer regardless of content | Evaluate both orders $(A,B)$ and $(B,A)$ and average or require consistent preference |
| Verbosity bias | Longer answers receive higher scores even when less correct | Use reference-guided or rubric-based grading; penalize unsupported content explicitly |
| Self-enhancement bias | Judge favors outputs that resemble its own style or come from its own family | Use a different judge model from the candidate, or calibrate against human labels |
| Poor reasoning/false positives | Judge accepts plausible-sounding but wrong answers | Ask for reasoning before the verdict, provide a reference answer, or decompose into narrow criteria |

A reliable judge harness combines single-answer grading with pairwise comparison and explicit calibration. The next listing shows the key aggregation mechanics: swap-order pairwise judging, parseable rubric scores, and agreement reporting against a small human-labeled set. It intentionally keeps the judge call abstract so the same harness can call an API model or a local model.

```python
import re
from dataclasses import dataclass

JUDGE_PROMPT = """You are a strict evaluator. Question:
{question}

Reference answer (if any):
{reference}

Candidate answer:
{answer}

Score the candidate from 1 to 10 on these criteria:
1. Correctness against the reference and facts
2. Completeness and relevance
3. Clarity and formatting
Do not reward length by itself.
Return exactly: SCORE: <integer>"""

def parse_score(judge_text):
    match = re.search(r"SCORE:\s*(\d+)", judge_text)
    if not match:
        raise ValueError(f"No parseable score in: {judge_text[:120]}")
    return max(1, min(10, int(match.group(1))))

def pairwise_judge(judge_fn, question, answer_a, answer_b):
    """Return +1 if A wins, -1 if B wins, 0 if tie; judge both orders to cancel position bias."""
    votes = []
    for first, second, sign in ((answer_a, answer_b, 1), (answer_b, answer_a, -1)):
        verdict = judge_fn(question, first, second)  # returns "A", "B", or "tie" for presented order
        if verdict == "tie":
            votes.append(0)
        else:
            votes.append(sign * (1 if verdict == "A" else -1))
    if votes[0] == votes[1] and votes[0] != 0:
        return votes[0]
    return 0  # disagreement or tie after swap => conservative tie

@dataclass
class Anchor:
    question: str
    reference: str
    human_score: int

def spearman(xs, ys):
    def ranks(vals):
        order = sorted(range(len(vals)), key=lambda i: vals[i])
        rank = [0.0] * len(vals)
        for pos, idx in enumerate(order):
            rank[idx] = pos + 1.0
        return rank
    rx, ry = ranks(xs), ranks(ys)
    n = len(xs)
    mx, my = sum(rx) / n, sum(ry) / n
    num = sum((a - mx) * (b - my) for a, b in zip(rx, ry))
    den = (sum((a - mx) ** 2 for a in rx) * sum((b - my) ** 2 for b in ry)) ** 0.5
    return num / den if den else 0.0

def calibrate_judge(judge_fn, anchors):
    """Compare judge single-answer scores with human scores on anchor items."""
    judge_scores = [parse_score(judge_fn(a.question, a.reference, a.reference)) for a in anchors]
    human_scores = [a.human_score for a in anchors]
    agreement = sum(int(j == h) for j, h in zip(judge_scores, human_scores)) / len(anchors)
    return {"spearman": spearman(judge_scores, human_scores), "exact_agreement": agreement}
```

Figure 2 shows the calibration loop that turns a judge from a plausible scorer into a measurement instrument. The judge model, prompt rubric, and aggregation rule are frozen as an evaluation version, then audited on human-labeled anchors and bias probes before they are used to compare training runs.

```mermaid
flowchart TB
    A["Freeze judge version: model, rubric prompt, aggregation"] --> B["Score human-labeled anchor set"]
    B --> C["Compute agreement and rank correlation with humans"]
    C --> D{"Agreement acceptable?"}
    D -- "No" --> E["Revise rubric, add reference answers, change judge model"]
    E --> B
    D -- "Yes" --> F["Run bias probes: swap order, length perturbation, self-family check"]
    F --> G["Score candidate SFT checkpoints and report confidence intervals"]
```

*Figure 2: Calibration and bias-audit loop for an LLM-as-a-judge evaluation harness [3]. The judge is versioned and validated before it is used to rank models.*

> [!warning] Production / technical rigor note
> Judge scores are not ground truth and are sensitive to prompt wording, decoding temperature, score range, and the judge model version [3]. Report the judge model and prompt version alongside results, evaluate both answer orders for pairwise comparisons, include a deterministic task metric (exact match, unit tests, schema validity) wherever possible, and keep a small human-labeled anchor set to detect judge drift when providers update models. A judge that has never been calibrated against human labels can rank a more verbose model above a more correct one with high confidence [3].

## 6. Putting the pipeline together

A minimal SFT run has five checkpoints: (1) format and tokenize every example with the shared chat template and verify the assistant boundary; (2) construct `-100` labels on prompt and padding positions; (3) collate dynamically per batch and mask padding in attention if using a padding-aware attention implementation; (4) train with AdamW and a cosine schedule while monitoring validation loss on response tokens only; and (5) evaluate generations with both programmatic checks and a calibrated judge [1][2][3]. Because the loss ignores prompt tokens, validation loss should be computed with the same mask—otherwise the metric mixes prompt language-modeling quality with response quality and hides regressions.

> [!question]- Think first: Your SFT loss drops steadily, but a calibrated judge says the new checkpoint is worse than the base model on open-ended helpfulness. List two likely causes visible in the data pipeline before blaming the optimizer.
> **Solution:** First, the template or assistant boundary may be wrong—for example, the model is being trained to predict prompt tokens or to generate a different role marker than inference uses—so likelihood improves on the wrong distribution. Second, the curated data may be narrow, repetitive, or stylistically biased (for instance, all responses are terse or verbose), which lowers response-token loss while degrading broad helpfulness; this is the LIMA data-quality effect in reverse [2]. Check boundary assertions, sample generations per category, and compare against a held-out judge anchor set before tuning hyperparameters [3].

## Key takeaways

- SFT keeps next-token cross-entropy but maximizes the conditional likelihood of demonstration responses given formatted instructions [1][4].
- Chat templates are part of the model contract: Alpaca uses textual markers, while Phi-3 and ChatML use dedicated special tokens; training and inference must share the exact template [1][5].
- Dynamic padding collates each batch to its own longest sequence, cutting wasted attention and feed-forward work relative to static dataset-wide padding [1].
- The `-100` mask excludes prompt and padding positions from both the gradient and the loss denominator; the first supervised prediction is the transition from the last prompt token to the first response token [1].
- LIMA shows that 1,000 curated demonstrations can align a strong base model and that adding lower-quality examples can hurt, because SFT teaches format and style more than new capability [2].
- LLM-as-a-judge grading is scalable but biased by position, verbosity, and self-enhancement; swap-order pairwise evaluation, reference-guided rubrics, and human-anchor calibration are required for trustworthy comparisons [3].
- Validation metrics must use the same response-only mask as training, and judge-based eval should be paired with deterministic task metrics wherever possible [3].

## Chapter exam

Pass bar: answer every question from memory, including hand calculations for mask indices and dynamic-padding shapes; this exam aligns with the solo pass standard in [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

A formatted example has 6 prompt tokens `[11, 12, 13, 14, 15, 16]` and 4 response tokens `[21, 22, 23, 2]` where `2` is EOS. Write the input IDs, the label vector, and the exact shifted target sequence used by `cross_entropy(logits[:, :-1], labels[:, 1:])`. How many tokens contribute to the loss?

> [!success]- Show solution
> **Answer:** Input IDs: `[11, 12, 13, 14, 15, 16, 21, 22, 23, 2]` (length 10). Labels aligned to inputs: `[-100, -100, -100, -100, -100, -100, 21, 22, 23, 2]`. Shifted targets `labels[:, 1:]`: `[-100, -100, -100, -100, -100, 21, 22, 23, 2]`, matched against logits at positions 0–8. Four tokens contribute: logit at position 5 (last prompt token 16) predicts 21; position 6 predicts 22; position 7 predicts 23; position 8 predicts EOS 2.
>
> **Why:** Causal next-token prediction aligns logit at position $t$ with label at $t+1$; masking the first 6 labels leaves exactly the response-generation transitions, including entry into the response and termination at EOS [1].

### Question 2

A dataset has 10,000 examples with lengths uniformly distributed between 64 and 1,024 tokens; the average length is 512 tokens. Compare the total token slots processed per epoch with static padding to 1,024 versus dynamic padding with batches of 8, assuming random batching. Roughly how much sequence compute is saved?

> [!success]- Show solution
> **Answer:** Static padding processes $10{,}000 \times 1{,}024 = 10.24$ million token slots. With random batches of 8, the expected maximum of 8 uniform draws on $[64,1024]$ is $64 + (1024-64)\cdot \frac{8}{9} \approx 917$ tokens, so dynamic padding processes about $10{,}000 \times 917 \approx 9.17$ million slots—only about 10% savings. If examples are first length-sorted into buckets of similar lengths, each batch's maximum is close to its examples' lengths, so the average drops toward 512 tokens and total slots approach $5.12$ million, a roughly 50% savings versus static padding.
>
> **Why:** Dynamic padding saves the gap between the batch maximum and the global maximum; random batching of 8 already has a high maximum, while length bucketing makes each batch maximum close to the mean, which is where most of the savings come from [1].

### Question 3

Explain why initializing labels as a copy of `input_ids` and then overwriting only `labels[:prompt_len] = -100` is safer than constructing labels solely from the response token IDs concatenated after a separate prompt tensor.

> [!success]- Show solution
> **Answer:** Building labels from a single tokenized full sequence guarantees that `input_ids` and `labels` have the same length and identical token content on supervised positions, so the shift `logits[:, :-1]` versus `labels[:, 1:]` stays aligned. It also handles the boundary token correctly: the first supervised label is the first response token right after the prompt, so the model learns the transition from prompt to response. Constructing labels separately risks off-by-one misalignment, missing the boundary transition, and tokenization mismatch if the tokenizer merges characters across the prompt/response junction.
>
> **Why:** Labels are a masked view of the same token stream, not an independent sequence; deriving them from the full tokenization preserves alignment and makes the mask index arithmetic auditable [1].

### Question 4

A team trains on 50,000 noisy instruction pairs and observes that validation response loss improves, but LIMA-style curated 1,000-example training yields better human preference on a 200-prompt evaluation. Give the mechanism behind this gap and one experiment to confirm it.

> [!success]- Show solution
> **Answer:** Response-token cross-entropy rewards matching the empirical distribution of reference answers, including their inconsistencies, verbosity, and occasional errors; a large noisy dataset can therefore lower loss by teaching averaged or idiosyncratic style while producing less helpful answers. LIMA argues that a strong pretrained base needs only a small, high-quality demonstration set to learn the desired response format and style, so curated data can win on preference despite fewer examples [2]. Confirmation experiment: randomly subsample the 50k set to 1,000 examples, have the same curation filter applied to a second 1,000, train identical checkpoints with the same seed/schedule, and evaluate all three plus the base model with a swap-order, human-calibrated judge on the same 200 prompts.
>
> **Why:** Loss measures likelihood of the training references, not human preference; disentangling quantity from quality requires holding model, compute, and evaluation fixed while varying curation at equal example count [2][3].

### Question 5

A pairwise judge always returns "A" when answer A is longer by more than 30%, and your harness evaluates each pair only once in the order `(candidate, baseline)`. Describe two statistical consequences and the minimal change to the harness that removes them.

> [!success]- Show solution
> **Answer:** First, the candidate will receive an inflated win rate whenever its answers are longer than the baseline's, independent of correctness—verbosity bias. Second, because the candidate always occupies the "A" slot, any residual position bias also favors it; both biases are confounded with the treatment effect and produce a biased estimate with no way to separate them. Minimal fix: evaluate both orders `(candidate, baseline)` and `(baseline, candidate)`, reverse the sign for the second order, and score the pair as a win only if both orders agree (otherwise tie/uncertain). Additionally cap or control for length in the rubric and compare against a length-matched baseline [3].
>
> **Why:** Swap-order evaluation converts position bias into disagreement, which the conservative aggregation discards as ties, and length controls or reference-guided grading prevent verbosity from masquerading as quality [3].

### Question 6

You are building the collate function for a tokenizer whose padding token equals the EOS token ID `50256`, as in GPT-2. What label value must pad positions receive, and what extra mask is needed so the model does not attend to padding on the right? Explain why using `50256` as the label for padding would be a bug.

> [!success]- Show solution
> **Answer:** Padding positions must receive label `-100` so they are excluded from the loss. If padding used the EOS label `50256`, the model would be trained to predict EOS after the sequence already ended, learning to emit multiple EOS tokens and corrupting stopping behavior. Because the padding token ID is also the real EOS ID, an attention mask (`input_ids != pad_id`) is needed to distinguish real EOS tokens from padding; it must be constructed before padding or with a dedicated pad token so genuine EOS positions are not masked. A padding-aware causal attention masks padded keys from all queries.
>
> **Why:** Reusing EOS as PAD conflates two semantics—stop generating versus no token present; the label mask handles the loss but attention masking must be built from stored lengths or a distinct pad ID [1].

### Question 7

Design a two-metric evaluation for a 1,000-example coding-assistant SFT run that a calibrated LLM judge cannot replace, and explain how the judge should be combined with the deterministic metric.

> [!success]- Show solution
> **Answer:** Run generated code against hidden unit tests and record pass@1 (fraction of problems where the generated solution passes all tests) plus schema/compilation validity (fraction that parses and executes). These deterministic metrics measure correctness without stylistic bias and cannot be gamed by verbosity. Use the calibrated judge only for qualities tests cannot measure—readability, explanation quality, and adherence to the requested interface—while requiring test pass@1 as a gate so a fluent but incorrect answer is never counted as a win; report both metrics with confidence intervals and the judge's human-anchor agreement.
>
> **Why:** Deterministic verifiers anchor correctness, while LLM judges capture open-ended quality; pairing them prevents judge biases (verbosity, plausible-sounding errors) from dominating the model-selection decision [3].

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch)*. Manning Publications, ISBN 978-1-63343-716-6. Chapter 7 and Appendix A — instruction finetuning with Alpaca-style formatting, prompt-token loss masking, dynamic padding and custom collation.

[2] Chunting Zhou, Pengfei Liu, Puxin Xu et al. (2023). *LIMA: Less Is More for Alignment.* arXiv:2305.11206. https://arxiv.org/abs/2305.11206 — shows that 1,000 curated instruction–response examples align a 65B model competitively and proposes the superficial alignment hypothesis.

[3] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — introduces MT-Bench, measures judge–human agreement, and documents position, verbosity, and self-enhancement biases.

[4] Long Ouyang, Jeff Wu, Xu Jiang et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — InstructGPT's supervised instruction finetuning followed by reward modeling and PPO alignment.

[5] Marah Abdin, Jyoti Aneja, Hany Awadalla et al. (2024). *Phi-3 Technical Report: A Highly Capable Language Model Locally on Your Phone.* arXiv:2404.14219. https://arxiv.org/abs/2404.14219 — documents Phi-3's role-tagged chat template and special tokens used in instruction tuning and serving.

**Next chapter:** Continue to [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/02_LoRA_QLoRA_And_DoRA_From_Scratch|02 — LoRA, QLoRA, and DoRA from scratch]].
