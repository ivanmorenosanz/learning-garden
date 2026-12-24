---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6 — Chapters 1–7 and Appendices A/E"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Sennrich, Haddow & Birch (2015), Neural Machine Translation of Rare Words with Subword Units, arXiv:1508.07909"
  - "Zhou et al. (2023), LIMA: Less Is More for Alignment, arXiv:2305.11206"
  - "Zheng et al. (2023), Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, arXiv:2306.05685"
  - "Hu et al. (2021), LoRA: Low-Rank Adaptation of Large Language Models, arXiv:2106.09685"
  - "Dettmers et al. (2023), QLoRA: Efficient Finetuning of Quantized LLMs, arXiv:2305.14314"
  - "Liu et al. (2024), DoRA: Weight-Decomposed Low-Rank Adaptation, arXiv:2402.09353"
  - "Su et al. (2021), RoFormer: Enhanced Transformer with Rotary Position Embedding, arXiv:2104.09864"
  - "Ainslie et al. (2023), GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints, arXiv:2305.13245"
  - "DeepSeek-AI et al. (2024), DeepSeek-V3 Technical Report, arXiv:2412.19437"
  - "Grattafiori et al. (2024), The Llama 3 Herd of Models, arXiv:2407.21783"
related:
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mixture_Of_Experts_MLA_And_Long_Context_Architectures|Mixture of Experts, MLA, and Long-Context Architectures]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
tags:
  - ai
  - llm
  - transformers
  - pytorch
  - lora
  - moe
  - study-plan
created: 2026-12-24
updated: 2026-12-24
---

# Build a Large Language Model (From Scratch) — study plan

> Up: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]

**In one sentence:** A ten-day, code-first ladder that takes you from token IDs to a pretrained, instruction-finetuned GPT model, from-scratch LoRA/QLoRA/DoRA adapters, and the modern architecture evolution behind Llama 3, Qwen3, and DeepSeek-V3.

**If you remember only one thing:** Every stage of this course is the same next-token prediction loop viewed from a different angle—tokenize, embed, attend causally, stack blocks, predict logits, adapt with a new head or low-rank branch, and replace each teaching sublayer with its frontier counterpart.

## How to use this plan

- Each day maps to one chapter or half-chapter; finish the reading, type every listing from memory, and pass the solo check before advancing.
- Build every module in a single Python package (`gpt_from_scratch/`) as you go—do not copy-paste finished files.
- When a tensor shape surprises you, print `.shape` before and after each `.view`/`.transpose`/RoPE reshape and record the shape in your own notes.
- Run the cold drill before opening the chapter; the failure points tell you exactly what to read for.
- Keep a scratch log of errors, tensor shapes, parameter counts, KV-cache byte calculations, and audit results; revise it at each spaced-review checkpoint.

## Setup checklist

- Python 3.10+ virtual environment with `pip install torch tiktoken matplotlib numpy tqdm`.
- Verify CUDA/MPS if available (`torch.cuda.is_available()`); the book's listings run on CPU but pretraining is faster on a GPU.
- Download the public-domain short story `the-verdict.txt` (Edith Wharton) used in Chapters 2–5 into a `data/` folder, or point the sample code at any UTF-8 text of ~20k characters.
- Confirm `tiktoken.get_encoding("gpt2")` returns a tokenizer with `n_vocab == 50257` and token `50256` decodes to the end-of-text marker.
- For the instruction finetuning chapter, prepare a small JSONL file of instruction–response pairs (even 10 hand-written examples suffice) and confirm `tokenizer.encode` and `pad_sequence` work; `torch.nn.functional.cross_entropy(..., ignore_index=-100)` must be available.
- For the PEFT chapter, no extra libraries are required: implement `LoRALayer`, `LinearWithLoRA`, and `DoRALinear` in pure PyTorch and run the self-check assertions from the chapter.
- Optional: create `requirements.txt` and pin versions; record `torch.__version__` and `tiktoken` version in your log.
- For Chapter 5 weight loading, check outbound access to the Hugging Face GPT-2 checkpoint mirror or download the model weights ahead of time.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| 1 | Frame the LLM pipeline and tokenize raw text | [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE\|Ch. 1–2 §2.1–2.4]] | From memory, explain the difference between pretraining and instruction finetuning, then write a regex that splits `"Hello, world--is this a test?"` into 8 tokens including punctuation | Sketch the 3-stage LLM lifecycle; implement `SimpleTokenizerV1` and its inverse vocabulary without looking up the listing |
| 2 | Encode with BPE and build sliding-window batches | [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE\|Ch. 2 §2.5–2.8]] | Before reading, predict why `tokenizer.encode("Hello")` fails in `SimpleTokenizerV1` but not in `tiktoken` | Implement `GPTDatasetV1` and `create_dataloader_v1` and print one batch where `y` is `x` shifted by one |
| 3 | Embed tokens and add position information | [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE\|Ch. 2 §2.7–2.8]] | Given `vocab=6, d=3`, compute by hand how `nn.Embedding` maps ID 3 to a weight row and which shape `(8,4,256)` emerges | Explain one-hot × matrix equivalence, code token + positional embedding addition, and contrast absolute embeddings with RoPE |
| 4 | Code simplified then trainable self-attention | [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms\|Ch. 3 §3.1–3.4]] | Before reading, write the weighted-sum formula for $z^{(2)}$ and compute softmax of `[0.95, 1.50, 1.48]` rounded to 2 decimals | Implement `SelfAttention_v2` and verify `context_vecs.shape == (6, d_out)` with 2-D output on the 6-token example |
| 5 | Add causal mask, dropout, and multi-head weight splits | [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms\|Ch. 3 §3.5–3.6]] | Explain why masking with $-\infty$ before softmax avoids a second renormalization step and why rows must sum to 1 | Implement `CausalAttention` supporting batches `(b, T, d_in)` and `MultiHeadAttention` with shapes `(b, heads, T, head_dim)`; confirm row sums and causality |
| 6 | Assemble GPT blocks and pretrain on unlabeled text | [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch\|Ch. 4]] · [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/02_Pretraining_Decoding_And_Weight_Loading\|Ch. 5 §5.1–5.4]] | Before reading, list the four sublayers inside one transformer block and where residual and layer-norm connections sit | Build `LayerNorm`, `GELU`, `FeedForward`, `TransformerBlock`, `GPTModel`; count parameters for GPT-2 124M config within a few percent; run one cross-entropy step |
| 7 | Decode, load weights, classify, and read preference alignment | [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/02_Pretraining_Decoding_And_Weight_Loading\|Ch. 5 §5.5]] · [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA\|Ch. 6–7 overview]] | Before reading, derive how temperature changes softmax logits and why top-k prevents sampling from the long tail; state why the classification head needs the last non-pad token | Implement greedy and temperature/top-k decoding; load GPT-2 weights; add a classification head with padding masks; explain DDP average-gradient semantics and write the DPO loss from memory |
| 8 | Master instruction templates, dynamic padding, and judge evaluation | [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/01_Instruction_Finetuning_Templates_And_Judge_Eval\|Ch. 6]] | Given 6 prompt tokens and 4 response tokens, write the labels and count which shifted positions receive loss before reading | Implement `encode_sft_example`, `collate_sft`, and `sft_loss`; verify labels `-100` on prompt/pad; build a swap-order pairwise judge aggregator and explain MT-Bench's three biases |
| 9 | Implement LoRA, QLoRA, and DoRA from scratch | [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/02_LoRA_QLoRA_And_DoRA_From_Scratch\|Ch. 7]] | Before reading, compute trainable parameters for $4096\times4096$ at $r=8$ and derive why $B=0$ makes the $A$ gradient zero at step 0 | Implement `LoRALayer`, `LinearWithLoRA.merge/unmerge`, and `DoRALinear`; run the identity/merge assertions; explain NF4 quantile levels, double-quantization bit accounting, and DoRA identity at initialization |
| 10 | Bridge GPT-2 to Llama 3, Qwen3, DeepSeek-V3, Mamba, and Ring Attention | [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/03_Modern_LLM_Architecture_Evolution_Llama3_Qwen3_DeepSeek\|Ch. 8]] | Before reading, list five GPT-2 components and predict their modern replacements; compute MHA vs GQA KV-cache bytes for 60 layers, 48 heads, $d_h=128$ | Implement RoPE, RMSNorm, SwiGLU, and a top-2 MoE; derive the MLA latent cache size; explain Mamba's selection mechanism and Ring Attention's overlap, and compare Llama 3, Qwen3, and DeepSeek-V3 from configs |

## Topic AI tutor prompts

**1. Socratic tutor**

```text
You are my Socratic tutor for Raschka's Build a Large Language Model (From Scratch), including PEFT and modern architecture extensions. Topic: <tokenization / attention / GPT block / pretraining / SFT templates / LoRA / RoPE / GQA / MLA / MoE / Mamba>. Ask me one mechanism question at a time, starting from tensor shapes, equations, and memory arithmetic, and wait for my answer. If I am wrong, give a counterexample with concrete numbers rather than the solution. Do not reveal code until I derive the shape and formula myself.
```

**2. Attempt critique**

```text
Here is my PyTorch implementation and my explanation of <module name, e.g. collate_sft, LoRALayer, LinearWithLoRA, RMSNorm, SwiGLU, or a MoE layer>. Review it strictly for: (1) tensor shape correctness across batch, head, and expert dimensions, (2) causal and padding/loss masking correctness, (3) numerical stability (softmax scaling, RMSNorm epsilon, FP32 accumulation, clamp on norms), (4) gradient flow and trainable parameters (zero-init, frozen base, optimizer parameter list), (5) initialization identity and merge/unmerge equivalence where applicable, and (6) mismatch with the book's design or modern practice. Quote the exact failing line and give the corrected fragment only after listing every issue.
```

**3. Active quizzer**

```text
Quiz me on <chapter: attention, GPT pretraining, SFT templates and judge evaluation, LoRA/QLoRA/DoRA, or modern LLM architecture evolution>. Ask one question at a time mixing: shape arithmetic, KV-cache byte calculations, loss-mask indexing, RoPE/MLA/MoE equations, why an architectural or PEFT choice exists, and spotting a bug in a short PyTorch snippet. Do not give the answer until I respond; then grade my answer and explain the trap.
```

**4. Teach-back to a curious 12-year-old**

```text
I will explain <concept, e.g. causal self-attention, byte pair encoding, prompt-loss masking, LoRA's zero-initialized B matrix, or Mixture-of-Experts routing> to you as if you are a curious 12-year-old. After my explanation, ask two follow-up "why" questions that expose hand-waving and point out one place where my analogy breaks down mathematically.
```

**5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)**

```text
Generate 8 spaced-repetition cards for <chapter> of Build a Large Language Model (From Scratch). For each card give: a front question targeting a mechanism, formula, tensor shape, or debugging trap, a one-line rigorous back answer, and a tag (D+1, D+3, D+7, or D+16) assigning review priority. Avoid trivia; focus on why-choices, bit accounting, and failure modes.
```

**6. High-stakes role-play with 4 personas**

```text
Run a 20-minute technical review role-play. Choose one persona at a time and stay in character:
(a) Staff ML Engineer reviewing my hand-written GPT-2 124M implementation for production release, probing attention shapes, parameter counts, causal leakage, and decoding behavior;
(b) Applied Scientist challenging my tokenization, SFT template, dynamic padding, loss-mask, and judge-calibration choices (data quality, leakage, bias);
(c) ML Infrastructure Lead quizzing me on memory, batch sizes, AdamW state, GQA/MLA KV-cache estimates, and LoRA/QLoRA/DoRA deployment with merged and multi-adapter serving;
(d) Frontier Architecture Researcher grilling me on RoPE/YaRN scaling, QK-Norm, sparse MoE routing and balancing, Mamba's recall trade-off, and when Ring Attention is worth the multi-device complexity.
Start with persona (a), interrupt with one follow-up per answer, and end with a scorecard of what I must fix.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — LLM pipeline and word tokenization | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 2 — BPE and sliding-window datasets | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 3 — Token and positional embeddings | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 4 — Simplified and trainable self-attention | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 5 — Causal mask, dropout, multi-head attention | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 6 — GPT blocks and pretraining | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 7 — Decoding, weight loading, classification, and alignment | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 8 — SFT templates, dynamic padding, and judge evaluation | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 9 — LoRA, QLoRA, and DoRA from scratch | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 10 — Modern architecture evolution and long context | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |

**Solo pass rule:** mark a day passed only when you can implement the module and explain its shapes, formulas, masking, parameter counts, and failure modes with notes and AI closed.

**Public-safety reminder:** keep all learner notes public-safe—no private names, internal hosts, tickets, or local paths—and link only to notes inside `Learning/`.

## Next step

Begin with [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE|01 — Understanding LLMs and text data with BPE]].
