---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Raschka, S. (2026). Build a Reasoning Model (From Scratch). Manning Publications. ISBN 978-1-63343-467-7, chapters 1–8 and appendices C–G."
  - "Yang, A., Li, A., Yang, B., et al. (2025). Qwen3 Technical Report. arXiv:2505.09388."
  - "Hendrycks, D., Burns, C., Kadavath, S., et al. (2021). Measuring Mathematical Problem Solving With the MATH Dataset. arXiv:2103.03874."
  - "Snell, C., Lee, J., Xu, K., et al. (2024). Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters. arXiv:2408.03314."
  - "DeepSeek-AI, Guo, D., Yang, D., et al. (2025). DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning. arXiv:2501.12948."
  - "Yu, Q., Zhang, Z., Zhu, R., et al. (2025). DAPO: An Open-Source LLM Reinforcement Learning System at Scale. arXiv:2503.14476."
  - "Liu, Z., Chen, C., Li, W., et al. (2025). Understanding R1-Zero-Like Training: A Critical Perspective. arXiv:2503.20783."
  - "Muennighoff, N., Yang, Z., Shi, W., et al. (2025). s1: Simple test-time scaling. arXiv:2501.19393."
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|01 — Understanding reasoning models and text generation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - reasoning-models
  - course
  - study-plan
  - rlvr
created: 2026-12-24
updated: 2026-12-24
---

# 00 — Build a reasoning model from scratch study plan (11 days)

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]] · Start: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|01 — Understanding reasoning models and text generation]]

**In one sentence:** This plan turns the nine chapters of Raschka's *Build a Reasoning Model (From Scratch)* into eleven daily skills — from loading Qwen3 0.6B and dissecting its architecture, KV cache, and compilation, through deterministic math verification and inference-time scaling, to GRPO with verifiable rewards, clipping/KL stabilization, reasoning distillation, and frontier 2025 methods (DAPO, Dr. GRPO, s1 budget forcing, PRM-guided search, evaluation, and chat interfaces) — each anchored in runnable PyTorch code and a closed-book pass standard.

**If you remember only one thing:** Every day ends with a verified number from the MATH-500 pipeline or a working script that reproduces it; if the verifier grades the wrong answer as correct or the script fails, the day is not finished.

## How to use this plan

- Complete one day per session in order; attempt the try-it-first cold drill with notes and AI closed before reading the linked chapter note.
- After the cold drill, read the chapter note and run its Python/PyTorch snippets locally; record the exact output, accuracy, token count, cache bytes, or error as evidence.
- Use one Topic AI tutor prompt per day for feedback or quizzing, and finish only when you pass the Solo pass check with notes and AI closed.
- For every failed Solo pass check, repeat the cold drill at the start of the next session before moving on.
- Log the date and confidence in the tracker, then schedule the D+1, D+3, D+7, and D+16 reviews.

## Setup checklist

- Python 3.10 or newer: `python3 --version` must print 3.10+.
- Create an isolated environment: `python3 -m venv .venv && source .venv/bin/activate` (or use `uv` and `uv venv`).
- Install the book's packages: `pip install "torch>=2.10.0" "tokenizers>=0.22.2" sympy reasoning-from-scratch` (or clone `https://github.com/rasbt/reasoning-from-scratch.git` and run `uv run jupyter lab`).
- Verify PyTorch and device selection: `python3 -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.xpu.is_available(), torch.backends.mps.is_available())"`.
- Verify SymPy parses a fraction and implicit multiplication: `python3 -c "from sympy.parsing import sympy_parser as spp; print(spp.parse_expr('2y/4', transformations=(*spp.standard_transformations, spp.implicit_multiplication_application)))"` must print `y/2`.
- Download the Qwen3 0.6B base tokenizer and weights (~1.4 GB) once: `from reasoning_from_scratch.qwen3 import download_qwen3_small; download_qwen3_small(kind="base", tokenizer_only=False, out_dir="qwen3")`.
- Confirm the model forward pass on CPU: instantiate `Qwen3Model(QWEN_CONFIG_06_B)`, load `qwen3/qwen3-0.6B-base.pth`, and check the logits shape is `(1, seq_len, 151936)`.
- Install a Jupyter kernel or keep a local `rm_labs/` folder for scripts; seed every experiment with `torch.manual_seed(123)` and save the MATH-500 JSON copy locally.
- Optional GPU: chapters 2–5 run on CPU in reasonable time; chapters 6–8 (GRPO training and distillation) strongly benefit from a CUDA or Apple Silicon GPU and cloud credits with a hard spending cap.
- Optional Day 11 extras: `pip install huggingface_hub safetensors` for loading larger Qwen3 checkpoints (Appendix D), `pip install chainlit` for the chat interfaces (Appendix G), and either Ollama with `gpt-oss:20b` or a hosted judge API for Appendix F's LLM-as-a-judge exercise.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (10–20 min) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Load Qwen3 0.6B, tokenize text, and explain reasoning vs pattern matching | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation\|01 — Understanding reasoning models and text generation]] (Ch. 1–2) | Write the three routes to improving reasoning (inference-time scaling, RL, distillation) and, for the Qwen3 0.6B config ($d_{\text{model}}=1024$, 28 layers, 16 query heads, 8 KV groups, $d_{\text{head}}=128$, vocab 151,936), compute the embedding, attention, and feed-forward parameter counts. Then tokenize `"Explain large language models."` by hand and check the six token IDs. | You distinguish pattern matching from logical reasoning with the penguin contradiction example, list pretraining/instruction tuning/preference tuning, state the three reasoning routes and their compute trade-offs, and compute the Qwen3 parameter budget to within 2% of 0.6B. |
| Day 2 | Implement sequential decoding with a KV cache and compile the model | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation\|01 — Understanding reasoning models and text generation]] (Ch. 2, App. C) | For $T=64$ prompt tokens and $N=256$ generated tokens, compute attention score work with and without a KV cache assuming each step is $O(L^2)$ vs $O(L)$ per query; then explain what `cache = KVCache(n_layers=28)` stores and why the final token logits are identical to no-cache decoding. | You write the greedy streaming loop with `model(token_ids, cache=cache)` on the first pass and `model(next_token, cache=cache)` thereafter, derive total work $O((T+N)^2)$ vs $O(T^2 + TN)$ per layer, explain GQA/RoPE/QK-Norm/SwiGLU, and report your measured tokens/sec before and after `torch.compile`. |
| Day 3 | Dissect Qwen3 architecture, derive KV-cache memory, and scale to larger models | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/03_Qwen3_Architecture_KV_Cache_And_Torch_Compile_Deep_Dive\|03 — Qwen3 architecture, KV cache, and torch.compile deep dive]] (Ch. 2, App. C–D) | Derive $M_{\text{KV}} = 2 B L n_{\text{layers}} n_{\text{kv\_groups}} d_{\text{head}} b$ and evaluate it for Qwen3 0.6B at $B=8$, $L=2048$, bfloat16; then for Qwen3 32B at $B=1$, $L=32{,}768$. Explain why prefill uses a $T \times T$ mask while decode slices rows of a $(K+T) \times (K+T)$ mask, and why GQA halves the 0.6B cache versus 16-head MHA. | You implement a runnable GQA-cached layer whose cached and uncached logits match within $10^{-5}$, compute 0.6B per-token cache as 112 KiB and batch-8/2048 as 1.75 GiB, list the 0.6B→32B config dimensions, explain why 32B at 32k context needs 8 GiB cache per sequence, and name three `torch.compile` traps (warm-up, dynamic shapes, Python-state guards). |
| Day 4 | Extract boxed answers, normalize LaTeX, and grade with SymPy | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/02_Evaluating_Reasoning_With_Math_Verifiers\|02 — Evaluating reasoning with math verifiers]] (Ch. 3) | Implement `get_last_boxed` with balanced braces on `"so \\boxed{\\frac{14}{3}} and \\boxed{\\dfrac{28}{6}}"`; then decide whether `grade_answer("(14/3, 2/3)", "(14/3, 4/6)")` and `grade_answer("0.3333333333", "1/3")` should be True or False and why. | You write balanced-brace extraction, explain each normalization family (`\dfrac`, `\sqrt`, `^\circ`, superscripts, mixed numbers, thousands separators), implement `sympy_parser` with exception guards and `simplify(gtruth - pred) == 0`, split tuples, and explain MATH-500's 500-problem role and the verifier edge cases that produce false positives or false negatives. |
| Day 5 | Implement chain-of-thought prompting, temperature scaling, and top-$p$ sampling | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency\|01 — CoT, sampling, and self-consistency]] (Ch. 4) | With logits $[2.0, 1.0, 0.0]$, compute the softmax probabilities at $T=0.5$ and $T=2.0$; then hand-run top-$p=0.8$ filtering on a sorted distribution $[0.45, 0.28, 0.12, 0.15]$ and list which tokens survive and their renormalized probabilities. | You write $p_i = \exp(z_i/T)/\sum_j \exp(z_j/T)$ and its $T\to 0$ greedy and $T\to\infty$ uniform limits, compute both distributions correctly, apply the cumulative-prefix top-$p$ rule `prefix < p` with the first token forced, renormalize, and explain why higher temperature with top-$p$ diversifies but does not randomize completely. |
| Day 6 | Build self-consistency voting and analyze compute-accuracy trade-offs | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency\|01 — CoT, sampling, and self-consistency]] (Ch. 4) | Given five sampled answers `[83, 22, 54, 83, 61]`, compute the majority vote, handle a tie, and design an early-stopping rule that stops once more than half of sampled answers agree. Then explain why greedy decoding 15.2% base vs CoT 40.6% costs 84.5 min vs 10.1 min on MATH-500. | You implement `Counter` majority voting with tie returns `None`, describe the three self-consistency steps (sample with $T>0$ and top-$p$, extract final candidate, pick most frequent), implement an early stop, and interpret the full trade-off table including CoT + self-consistency $n=10$ at 52.0% and 862.6 min. |
| Day 7 | Score candidates with log-probabilities and run self-refinement | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/02_Self_Refinement_And_Log_Probability_Scoring\|02 — Self-refinement and log-probability scoring]] (Ch. 5) | For a 4-token answer with token probabilities $[0.9, 0.8, 0.5, 0.4]$, compare the raw product against the sum of log-probabilities and the length-normalized mean log-probability; then explain when raw log-probability ranking is biased toward short answers. | You compute $\log 0.9 + \log 0.8 + \log 0.5 + \log 0.4 \approx -1.938$, compare product $0.144$ vs log-sum, state why log-space avoids underflow for long reasoning traces, write length normalization $\frac{1}{N}\sum_t \log p(y_t\mid y_{<t})$, and explain a critique-and-refine loop and process vs outcome reward models. |
| Day 8 | Derive group-relative advantages and implement the GRPO objective | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO\|01 — Training reasoning models with RLVR and GRPO]] (Ch. 6) | For rewards $[1, 0, 1, 1, 0]$ for a group of $G=5$ rollouts, compute the group mean, standard deviation, and each advantage $A_i = (r_i - \mu_r)/(\sigma_r + \epsilon)$. Explain why the policy gradient needs no value network and what happens when all rewards are equal. | You define RLVR versus RLHF, derive GRPO's critic-free group-normalized advantage, compute $\mu_r=0.6$ and the advantages, compute sequence log-probability ratios, write the clipped surrogate objective with `min(rho A, clip(rho, 1-eps, 1+eps) A)`, and explain why a group where every reward is identical yields zero gradient. |
| Day 9 | Diagnose GRPO collapse and add clipping, KL, and format rewards | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards\|02 — Improving GRPO: clipping, KL, and format rewards]] (Ch. 7) | Interpret a training log where reward rises for two steps, response length doubles, zero-advantage fraction reaches 0.95, and policy entropy falls toward 0.1; list the three most likely failure modes and the specific fixes. | You track reward, response length, zero-advantage fraction, and entropy, explain importance-ratio clipping $\min(\rho A, \operatorname{clip}(\rho,1-\epsilon,1+\epsilon)A)$, explain the unbiased KL estimator $\pi_\theta/\pi_{\text{ref}} - \log(\pi_\theta/\pi_{\text{ref}}) - 1$ with coefficient $\beta$, design the `think` format reward, and state two stabilization tricks. |
| Day 10 | Filter reasoning traces, distill into the student, and batch inference | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/03_Distilling_Reasoning_Models_And_Batched_Inference\|03 — Distilling reasoning models and batched inference]] (Ch. 8, App. E) | Explain why a small model can gain more from verified traces written by a stronger reasoning model than from pure verifiable-reward RL, and why prompt tokens are masked with `ignore_index=-100` during distillation training. Compute the KV-cache memory for a batch of 8 sequences of length 2048 with 28 layers, 8 KV groups, head dim 128, fp16. | You describe generating and filtering MATH reasoning traces by the verifier, tokenizing the think block plus final answer with prompt loss masking, write the distillation training and validation loop, compare distillation and RL trade-offs, and compute KV memory $2 \times B \times L \times n_{\text{layers}} \times n_{\text{kv\_groups}} \times d_{\text{head}} \times 2\ \text{bytes} = 1.75$ GiB. |
| Day 11 | Apply frontier RLVR fixes, budget forcing, search, evaluation, and chat deployment | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/04_Frontier_Reasoning_DAPO_DrGRPO_Budget_Forcing_And_Search\|04 — Frontier reasoning: DAPO, Dr. GRPO, budget forcing, and search]] (Ch. 8.9–8.10, App. F–G) | For rewards $[1,0,0,0]$ and response lengths $[4,10,2,8]$, contrast original GRPO per-response loss, DAPO token-level loss, and Dr. GRPO advantage scaling. Then trace budget forcing on a trace that emits its end-of-thinking delimiter early when budget is 6, and compute the Elo update when a 1000-rated model upsets a 1200-rated model ($K=32$). | You write the DAPO objective (clip-higher, dynamic sampling, token-level loss, overlong shaping), state the two Dr. GRPO biases and their fixes, implement runnable budget-forcing control with delimiter suppression, explain PRM vs outcome verifier and best-of-N vs beam/lookahead vs Tree of Thoughts, compute the Elo upset (+24.3 / -24.3), describe MMLU letter extraction and rubric LLM judging, and explain why single-turn Chainlit is used for distillation checkpoints while multi-turn is used for the official reasoning checkpoint. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for Build a Reasoning Model (From Scratch) (Sebastian Raschka, Manning 2026). Use only the chapter notes I paste from Learning/AI/01_Courses/Build_Reasoning_Model_From_Scratch and the verified papers they cite. Ask which day of the study plan I am working on. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly and cite the note section or equation that supports it.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of reasoning-model code and derivations. Use only the Build a Reasoning Model (From Scratch) notes I paste and the verified papers they cite. I will paste a derivation, numerical answer, or code snippet — KV cache generation, GQA/RoPE/QK-Norm implementation, cache memory calculation, boxed extraction, SymPy equivalence grading, temperature or top-p sampling, self-consistency voting, GRPO advantage, clipped policy loss, KL penalty, distillation loss, DAPO or Dr. GRPO objective, budget forcing, Elo update, or Chainlit prompt building. Do not rewrite it and do not produce a corrected version. Point to the single most important error, explain why it breaks the math or the run, and ask one guiding question. Cite the supporting note equation. Wait for my revision and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on Build a Reasoning Model (From Scratch). Use only the supplied Learning/AI/01_Courses/Build_Reasoning_Model_From_Scratch chapter notes and verified references. Ask one question at a time, mixing formal definitions, derivations, numerical calculations, and failure-mode scenarios: reasoning vs pattern matching, Qwen3 GQA/RoPE/QK-Norm/SwiGLU, RMSNorm float32 accumulation, KV cache memory and indexing, prefill vs decode masks, torch.compile modes and dynamic shapes, larger Qwen3 dense and MoE models, balanced-brace extraction, LaTeX normalization, SymPy equivalence, MATH-500 evaluation, chain-of-thought prompting, temperature scaling, nucleus top-p sampling, self-consistency voting, log-probability and length-normalized scoring, self-refinement, process vs outcome reward models, RLVR, GRPO group advantages, clipping, KL penalty, format rewards, entropy collapse, distillation with batched inference, DAPO clip-higher and dynamic sampling, Dr. GRPO bias removal, s1 budget forcing, best-of-N vs tree search, MMLU, Elo and Bradley-Terry, LLM judges, and Chainlit single vs multi-turn interfaces. Do not reveal the answer until I reply; then score, cite the note section, and resurface misses two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one reasoning-model idea — for example why a KV cache makes text generation faster, how GQA stores fewer keys and values, why exact string matching fails for fractions, how temperature and top-p change token sampling, why majority voting helps, why GRPO does not need a critic network, why a small model is distilled from a bigger model's reasoning traces, why DAPO clips upward moves differently from downward moves, or how "Wait" tokens give a model more scratch paper. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete numerical example. Do not fill gaps yourself; make me explain them. At the end, list the three weakest points in my explanation with the note section covering each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the Build a Reasoning Model (From Scratch) chapter note I paste into 12 review cards using only that note and its cited verified papers. Output four blocks: D+1 with 5 cards on core definitions and equations, D+3 with 4 cards on derivations or numerical calculations, D+7 with 2 cards on implementation traps or failure modes, and D+16 with 1 synthesis card that combines two chapters. Put a one-sentence answer and the exact note section on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — Inference Engineer reviewing a KV-cache slowdown**

- Scenario: my compiled Qwen3 generation loop with a KV cache is slower than expected on GPU and produces different outputs after refactoring.
- Pressure source: latency SLO review for a production reasoning service.
- Scoring dimensions: `cache correctness`, `complexity reasoning`, `compile and memory diagnosis`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are an Inference Engineer reviewing my KV-cache generation loop for a small Qwen3 model. Use only the Build a Reasoning Model (From Scratch) notes I paste and the verified papers they cite, and cite the source for every objection. Challenge my first-pass full-prompt forwarding, my per-step single-token forwarding, the cache reset between requests, GQA head grouping, QK-Norm placement, RoPE offset handling, on-demand tensor concatenation versus preallocation, batch size 1 underutilization, warm-up timing for torch.compile, dynamic-shape recompilation, and output equivalence with and without cache. Ask one pointed question at a time, no hints. Score me 0-2 on cache correctness, complexity reasoning, and compile and memory diagnosis. End each round with exactly one fix rule.
```

**Persona 2 — Benchmark Maintainer auditing a math verifier**

- Scenario: I propose using my extraction plus SymPy grader as the official reward function for a reasoning-model leaderboard; a reviewer finds cases where wrong answers pass and correct answers fail.
- Pressure source: public leaderboard release audit.
- Scoring dimensions: `extraction correctness`, `normalization completeness`, `symbolic equivalence and edge cases`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Benchmark Maintainer auditing my math verifier (boxed extraction, normalize_text, sympy_parser, split_into_parts, grade_answer). Use only the Build a Reasoning Model (From Scratch) notes I paste and the verified papers they cite, and cite the source for every finding. Challenge nested-brace parsing, multiple boxed expressions, fallback when no box exists, `\dfrac` and `\sqrt` normalization, percentages and units, decimal versus fraction equality, tuple ordering, interval notation, parser exceptions and length limits, and the difference between verifier bugs and model errors. Ask one question at a time, no hints. Score me 0-2 on extraction correctness, normalization completeness, and symbolic equivalence and edge cases. End each round with exactly one required fix rule.
```

**Persona 3 — RL Training Lead reviewing an entropy collapse and objective bias**

- Scenario: my GRPO run raises reward from 0.2 to 0.6 in ten steps, then response length triples, all rollouts receive identical rewards, entropy collapses, and validation accuracy stops improving; I propose increasing the learning rate, sampling more rollouts, or switching to DAPO without changing data.
- Pressure source: training run review before spending a GPU-week budget.
- Scoring dimensions: `telemetry diagnosis`, `objective mechanics (clipping, KL, DAPO, Dr. GRPO)`, `stabilization plan`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are an RL Training Lead reviewing my GRPO training diagnosis for a small reasoning model. Use only the Build a Reasoning Model (From Scratch) notes I paste and the verified papers they cite, and cite the source for every challenge. Pressure me on reward variance across the group, zero-advantage fraction, policy entropy collapse, response length drift, importance-sampling ratio clipping and clip-higher bounds, KL coefficient and reference-policy drift, the think format reward, rollout temperature, gradient accumulation, DAPO dynamic sampling and token-level loss, Dr. GRPO length and std bias removal, and s1 budget forcing at evaluation time. Ask one challenge at a time, no hints. Score me 0-2 on telemetry diagnosis, objective mechanics (clipping, KL, DAPO, Dr. GRPO), and stabilization plan. End each round with exactly one required fix rule.
```

**Persona 4 — Model Distillation Architect reviewing a trace dataset**

- Scenario: I distill a 30B reasoning model's MATH solutions into Qwen3 0.6B, but my student learns to copy wrong final answers and its accuracy drops on long problems; I propose keeping every generated trace unfiltered.
- Pressure source: student model release sign-off.
- Scoring dimensions: `trace filtering and correctness`, `tokenization and loss masking`, `distillation evaluation and batching`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Model Distillation Architect reviewing my reasoning-trace distillation pipeline for a small dense student model. Use only the Build a Reasoning Model (From Scratch) notes I paste and the verified papers they cite, and cite the source for every objection. Challenge my verifier-based filtering of teacher traces, deduplication, length truncation, think-tag and final-answer tokenization, prompt-token loss masking with ignore_index=-100, overfitting to the MATH training subset, evaluation on held-out MATH-500, and batched KV-cache memory and throughput. Ask one question at a time, no hints. Score me 0-2 on trace filtering and correctness, tokenization and loss masking, and distillation evaluation and batching. End each round with exactly one required fix rule.
```

**Persona 5 — Frontier Evaluation and Model-Release Reviewer**

- Scenario: I plan to ship a reasoning-model variant based on one MATH-500 accuracy jump, an Elo leaderboard screenshot, and an LLM judge rubric I wrote myself; I also want to serve the distilled checkpoint with the multi-turn chat interface.
- Pressure source: pre-release model card and safety sign-off.
- Scoring dimensions: `evaluation calibration and bias`, `test-time compute allocation`, `deployment interface and tokenizer alignment`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Frontier Evaluation and Model-Release Reviewer. Use only the Build a Reasoning Model (From Scratch) notes I paste and the verified papers they cite, and cite the source for every objection. Pressure me on MMLU's limits as a knowledge-recall benchmark, deterministic verifier edge cases, Elo order effects and Bradley-Terry replacement, LLM-judge position/verbosity/self-preference bias and human calibration, process reward model vs outcome verifier for search and RLVR, best-of-N vs beam/lookahead vs Tree of Thoughts under a fixed token budget, s1 budget-forcing escalation policy, and why a chapter 8 distilled checkpoint should use the single-turn Chainlit interface with the reasoning tokenizer. Ask one question at a time, no hints. Score me 0-2 on evaluation calibration and bias, test-time compute allocation, and deployment interface and tokenizer alignment. End each round with exactly one required fix rule.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — Reasoning vs pattern matching, Qwen3 loading and tokenization | | | | | | | |
| [ ] | Day 2 — Sequential decoding, KV cache, and torch.compile | | | | | | | |
| [ ] | Day 3 — Qwen3 architecture, KV-cache math, larger models, compile traps | | | | | | | |
| [ ] | Day 4 — Boxed extraction, normalization, and SymPy verifier | | | | | | | |
| [ ] | Day 5 — CoT prompting, temperature scaling, and top-p sampling | | | | | | | |
| [ ] | Day 6 — Self-consistency voting and compute-accuracy trade-offs | | | | | | | |
| [ ] | Day 7 — Log-probability scoring, best-of-N, and self-refinement | | | | | | | |
| [ ] | Day 8 — RLVR and GRPO group-relative objective | | | | | | | |
| [ ] | Day 9 — GRPO clipping, KL penalty, format rewards, and telemetry | | | | | | | |
| [ ] | Day 10 — Reasoning distillation and batched inference | | | | | | | |
| [ ] | Day 11 — DAPO, Dr. GRPO, budget forcing, search, evaluation, and chat UI | | | | | | | |

Solo pass means you reproduce the day's derivation, code, and numerical check with notes and AI closed.

All notes in this course are public-safe: no private environments, internal hostnames, tickets, or non-public references appear anywhere in `Learning/AI`.

## Next step

Open [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|01 — Understanding reasoning models and text generation]] and begin Day 1.
