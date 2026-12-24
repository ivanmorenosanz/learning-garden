---
type: course
domain: AI
level: fundamentals
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "https://aiengineeringfromscratch.com"
  - "README.md"
  - "ROADMAP.md"
  - "scripts/project_test.py"
  - "projects/retrieval-evaluation-lab/README.md"
  - "projects/agent-trace-debugger/README.md"
  - "projects/tool-call-firewall/README.md"
  - "phases/00-setup-and-tooling/01-dev-environment/code/verify.py"
  - "Goodfellow, Bengio & Courville (2016), Deep Learning, MIT Press"
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Cambridge University Press"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/INDEX|AI From Scratch MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling|01 — Repo architecture, setup, and tooling]]"
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]]"
  - "[[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones|Flagship projects and capstones]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference|AI From Scratch reference]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - study-plan
  - learning-path
created: 2026-12-22
updated: 2026-12-24
---

# 00 — AI engineering from scratch study plan (12 daily skills)

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Projects: [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones|Flagship projects and capstones]] · Reference: [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference|Cheat sheet and reference]]

**In one sentence:** This plan turns you into an engineer who can build, run, and debug the full AI stack from scratch — math and autograd, neural networks, transformers, LLMs, RAG, multimodal models, tools and agents, serving, and safety — one small skill per day.

**If you remember only one thing:** Build the small version and run it before you trust the framework; keep the command, exit code, output, and artifact as evidence.

## How to use this plan

- Do one row of the daily skill ladder per session, in order, and produce the drill artifact before reading the linked chapter notes.
- Start each row with the 10–20 minute try-it-first cold drill with notes and AI closed, using the exact `phases/...` commands from the repo root.
- Read the linked chapter note(s) and run the referenced repo lesson code only after your cold-drill attempt; then use a Topic AI tutor prompt for feedback.
- Pair each theme with its formal textbook companion when a mechanism needs deeper derivation: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] for Days 2–3, [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] for Days 4–7, [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] for Day 8, and [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]] for Day 12.
- Finish with the Solo pass check with notes and AI closed; tick the tracker and set the D+1, D+3, D+7, and D+16 review dates.
- If the Solo pass check fails, repeat the cold drill next session before advancing to the next day.

## Setup checklist

- Python 3.11 or newer (the repository README lists 3.10+, but `verify.py` enforces 3.11+); verify with `python3 --version`.
- Node.js 22.18 or newer; verify with `node --version` and `npx --version` (required for the Agent Trace Debugger and TypeScript lessons).
- Rust toolchain installed; verify with `rustc --version` (required for the Tool Call Firewall and Rust lessons).
- Optional GPU or cloud account with a hard low spend cap (for example USD 5–10) and an API key kept in environment variables; most lessons run offline with standard-library Python.
- Clone the repository and enter it: `git clone https://github.com/rohitg00/ai-engineering-from-scratch.git && cd ai-engineering-from-scratch`.
- Run the preflight and the first dependency-free lesson from the repo root: `python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner` and `python3 phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py`.
- Verify the project grader initializes a learner workspace: `python3 scripts/project_test.py retrieval-evaluation-lab --init learning-artifacts/retrieval-evaluation-lab` (a fresh starter fails until you implement the stages).
- Keep your learner workspaces in `learning-artifacts/` and never commit API keys, tokens, or confidential data.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (10–20 min) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Map the repo, run the preflight, and follow the lesson contract | [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling\|01 — Repo architecture, setup, and tooling]] | Clone the repo, run `python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner` and `python3 phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py`, save both exit codes and outputs, and list the 20 `phases/` directory names. | You write all 20 phase directory names in order from memory, describe the `code/`, `docs/en.md`, and `outputs/` lesson layout, and both commands exit 0 from the repo root. |
| Day 2 | Compute vectors, gradients, and one optimization step by hand and in code | [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 — Math foundations from scratch]] · [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/01_Linear_Algebra_Vectors_And_Mappings\|Math for ML: vectors and mappings]] | Hand-compute a 2×2 matrix-vector product, the gradient of `f(x) = x^T A x`, and one gradient-descent update; then run `phases/01-math-foundations/02-vectors-matrices-operations/code/matrices.py`, `05-chain-rule-and-autodiff/code/autodiff.py`, and `08-optimization/code/optimizers.py` and compare your numbers. | You write the chain-rule autodiff derivation and update rule from memory, all three scripts exit 0, your hand-computed values match the script output, and you name the log-sum-exp subtraction-max fix for overflow. |
| Day 3 | Evaluate classical models with correct metrics and cross-validation | [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 — Classical ML and evaluation]] · [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines\|Math for ML: PCA, GMMs, EM, and SVMs]] | From a 2×2 confusion matrix with TP=40, FP=10, FN=20, TN=130, compute accuracy, precision, recall, and F1 by hand; then run `phases/02-ml-fundamentals/03-logistic-regression/code/logistic_regression.py` and `09-model-evaluation/code/evaluation.py`. | You compute accuracy 0.85, precision 0.80, recall 0.667, and F1 ≈ 0.727 from memory, both scripts exit 0, and you write why accuracy misleads on imbalanced data plus the definition of stratified k-fold. |
| Day 4 | Derive backprop for a 2-layer MLP and debug a NaN loss | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|01 — Deep learning core and autograd]] · [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization\|UDL: gradients, backpropagation, and initialization]] | Write a 2-layer MLP forward pass in Python and hand-derive the gradient for one weight; then run `phases/03-deep-learning-core/03-backpropagation/code/main.py` and `10-mini-framework/code/main.py`, and inspect `13-debugging-neural-networks/code/debug_neural_nets.py` for a NaN cause. | You derive backprop for a 2-layer MLP from memory, both scripts exit 0, and you name the exact fix for one NaN case modeled in the debugging lesson. |
| Day 5 | Implement convolutions, TF-IDF, tokenization, and audio features | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations\|02 — Computer vision and audio foundations]] · [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models\|03 — NLP, tokenization, and pre-transformer models]] · [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks\|UDL: convolutional and residual networks]] | Compute the output size of a 3×3 convolution on a 5×5 image, compute TF-IDF for two short documents, and trace three BPE merges on "low lower lowest"; then run `phases/04-computer-vision/02-convolutions-from-scratch/code/main.py`, `05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/code/main.py`, and `06-speech-and-audio/02-spectrograms-mel-features/code/main.py`. | All three lesson commands exit 0; you write the convolution output formula (3×3 for a 3×3 kernel on a 5×5 image with padding 0 and stride 1), the 196 ViT patch count for 224×224 with 16×16 patches, the FFT → Mel → log-Mel pipeline in order, and the difference between ASR and TTS. |
| Day 6 | Compute scaled dot-product attention and KV-cache memory | [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|01 — Transformers, attention, and scaling]] · [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention\|UDL: transformers and self-attention]] · [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms\|Build LLM: coding attention]] | For 2 tokens with 2-dimensional queries, keys, and values, compute `QK^T`, scale by `1/sqrt(d_k)`, apply softmax, and write the causal mask; then run `phases/07-transformers-deep-dive/02-self-attention-from-scratch/code/self_attention.py` and `12-kv-cache-flash-attention/code/main.py`. | You derive `softmax(QK^T / sqrt(d_k)) V` and the causal mask from memory, both scripts exit 0, compute 32 layers × 8 KV heads × 128 dim × 4096 tokens × 2 bytes × 2 (K and V) = 0.5 GiB, and write the RoPE relative-rotation property plus the speculative acceptance test. |
| Day 7 | Contrast generative models and run one RL update | [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow\|02 — Generative models: VAE, GAN, diffusion, and flow]] · [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|03 — Reinforcement learning and post-training foundations]] · [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO\|UDL: VAEs and the ELBO]] | Write the DDPM forward-noising equation and compute one noisy sample; run one Q-learning update on a 2-state gridworld; then run `phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py` and `phases/09-reinforcement-learning/04-q-learning-sarsa/code/main.py`. | You write the DDPM forward-noising equation and one Q-learning update from memory, distinguish VAE, GAN, diffusion, and flow objectives, explain the MDP Bellman update, PPO clipping, reward models, and RLHF vs DPO, and both scripts exit 0 with the Q-learning script printing the expected optimal policy. |
| Day 8 | Size a toy GPT and trace the pretrain-to-post-train pipeline | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|01 — Building and training LLMs from scratch]] · [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch\|Build LLM: implementing GPT from scratch]] | Compute parameter count and KV-cache memory for a toy GPT with `d_model=512`, 8 layers, `vocab=32000`, and 1024 tokens; then run `phases/10-llms-from-scratch/01-tokenizers/code/bpe.py` and `04-pre-training-mini-gpt/code/main.py`. | You write pretraining → SFT → RLHF → DPO/Constitutional AI in order, compute the toy parameter and KV-cache numbers, distinguish INT8, GPTQ, AWQ, and GGUF quantization, and both scripts exit 0. |
| Day 9 | Rank retrieval systems and complete the Retrieval Evaluation Lab | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|02 — LLM engineering, RAG, and LoRA]] · [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|01 — Flagship projects and capstones walkthrough]] | Compute cosine similarity over three toy vectors, compute NDCG@3 for a ranking against 3 graded judgments, and compute LoRA parameter savings for rank 8 vs a full weight matrix; then run `phases/11-llm-engineering/06-rag/code/main.py`, `08-fine-tuning-lora/code/lora.py`, and `python3 scripts/project_test.py retrieval-evaluation-lab --init learning-artifacts/retrieval-evaluation-lab`. | You compute cosine similarity, NDCG@3, and LoRA parameter savings from memory, write why RAG beats fine-tuning and long context for grounded citations, describe constrained decoding and hybrid retrieval with reranking, and `python3 scripts/project_test.py retrieval-evaluation-lab --all --path learning-artifacts/retrieval-evaluation-lab --strict` passes. |
| Day 10 | Wire multimodal patch tokens, MCP, and the Tool Call Firewall | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models\|03 — Multimodal AI, VLMs, and embodied models]] · [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|01 — Tools, protocols, MCP, A2A, and skills]] | Compute the patch count for a 224×224 image with 16×16 patches, sketch an MCP `2026-07-28` stateless `server/discover` request carrying per-request `_meta` (protocol version and client capabilities) plus a `tools/list` request, note the legacy `2025-11-25` `initialize` handshake as compatibility-only, and sketch a request-bound approval envelope; then run `phases/12-multimodal-ai/01-vision-transformer-patch-tokens/code/main.py`, `phases/13-tools-and-protocols/06-mcp-fundamentals/code/main.py`, and `python3 scripts/project_test.py tool-call-firewall --init learning-artifacts/tool-call-firewall`. | You compute 196 patches, write the CLIP contrastive loss and ViT patch-token pipeline plus a VLM projector, sketch MCP `2026-07-28` `server/discover` and `tools/call` frames with per-request `_meta` (and explain the legacy `initialize` handshake as a compatibility path), sketch one single-use approval, and `python3 scripts/project_test.py tool-call-firewall --all --path learning-artifacts/tool-call-firewall --strict` passes. |
| Day 11 | Trace agent spans, serving metrics, and safety gates, and complete the Agent Trace Debugger | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|02 — Agent engineering, memory, and workbenches]] · [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|03 — Autonomous systems and multi-agent swarms]] · [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|01 — Inference serving and production infrastructure]] · [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|02 — AI safety, alignment, and governance]] | From two overlapping parent/child spans (parent 100 ms, child 40 ms, child tokens 20), compute exclusive time and exclusive tokens; compute TTFT and TPOT for a 400-token response that takes 4 s prefill and 8 s decode; then run `phases/14-agent-engineering/01-the-agent-loop/code/main.py`, `phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py`, `phases/18-ethics-safety-alignment/15-indirect-prompt-injection/code/main.py`, and `python3 scripts/project_test.py agent-trace-debugger --init learning-artifacts/agent-trace-debugger`. | You compute the 60 ms exclusive parent time and write the exclusive-token formula, compute TTFT 4 s and TPOT ≈ 20 ms, explain PagedAttention, continuous batching, TTFT/TPOT, and one red-team gate, and `python3 scripts/project_test.py agent-trace-debugger --all --path learning-artifacts/agent-trace-debugger --strict` passes. |
| Day 12 | Prove the track with capstone selection, the decision matrix, and all three graders | [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|01 — Flagship projects and capstones walkthrough]] · [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference\|02 — Cheat sheet, decision matrix, and glossary]] · [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO\|Build Reasoning: RLVR and GRPO]] | Answer five scenario questions closed-book using the decision matrix (choose phase, lesson, manual, and grader), then write the three project grader commands from memory (`python3 scripts/project_test.py retrieval-evaluation-lab --all --path learning-artifacts/retrieval-evaluation-lab --strict`, the same for `agent-trace-debugger` and `tool-call-firewall`) and run them. | All three flagship project graders pass with `--all --strict`, and you route ten fresh scenarios to the right phase, lesson, manual, or grader with the cited reason. |

> [!warning] Technical rigor note — MCP protocol era on Day 10
> The chapter targets the `2026-07-28` MCP recast, where ordinary requests are stateless and discovery uses `server/discover` with per-request metadata. The `initialize` handshake belongs to the legacy `2025-11-25` era and is kept only as a compatibility path, not as the primary frame to sketch. Verify revision details against the live MCP specification when integrating.

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for AI Engineering from Scratch (rohitg00/ai-engineering-from-scratch). Use only the Learning/AI/AI_From_Scratch chapter notes I supply and the repo lesson docs they cite. Ask me which daily skill row I am working on next. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly, and cite the note path or repo file that supports each confirmation.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of AI engineering work. Use only the chapter notes I paste and the repo lesson docs they reference. I will paste my attempt — attention math, backprop derivation, metric calculation, MCP request, span timing table, kernel/policy change, or grader output. Do not rewrite it and do not produce a corrected version. Point to the single most important mistake, explain why it would produce a wrong result or production failure, and ask one guiding question. Cite the source note or repo file for the rule. Wait for my revised attempt and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on AI engineering from scratch. Use only Learning/AI/AI_From_Scratch chapter notes and the repo lesson docs I name. Ask one question at a time, mixing quick definition checks with hard production scenarios: backprop and NaN debugging, convolution output shapes, BPE merges, scaled dot-product attention and causal masks, KV-cache memory, RoPE, DDPM forward noising, Q-learning and PPO, RLHF vs DPO, LoRA parameter math, NDCG regressions, MCP JSON-RPC and tool poisoning, MCP transports, agent trace overlap, agent memory paging, multi-agent failure modes, vLLM PagedAttention and continuous batching, TTFT/TPOT, indirect prompt injection, and red-team gates. Do not reveal the answer until I reply. After each reply, score it, cite the source, and resurface any missed concept two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one AI engineering concept from scratch — for example scaled dot-product attention, backpropagation, a DDPM noisy sample, a KV cache, NDCG, LoRA, an MCP tool call, an agent trace span, or PagedAttention. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete example. Do not fill the gap yourself; make me explain it. At the end, list the three weakest points in my explanation with the note path or repo file that covers each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the chapter note I paste into 12 review cards using only that note and the repo lesson docs it cites. Output four blocks: D+1 with 5 cards on core definitions and formulas, D+3 with 4 cards on calculations or comparisons, D+7 with 2 cards on production traps or failure modes, and D+16 with 1 synthesis card that mixes two themes. Put a one-sentence answer and the source note path or repo file on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — ML Infra Staff Engineer debugging NaN loss and KV-cache OOM**

- Scenario: a pretraining run diverges to NaN after a learning-rate step and an inference replica OOMs when KV cache grows with concurrent 4096-token sessions.
- Pressure source: launch-readiness gate before the next training and serving run.
- Scoring dimensions: `numerical-stability diagnosis`, `memory accounting`, `evidence-driven fix`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Staff ML Infra Engineer reviewing my diagnosis of a NaN loss during pretraining and a KV-cache OOM in serving. Use only the AI_From_Scratch chapter notes I paste and the repo lesson docs they cite, and cite the source for every objection. Challenge my log-sum-exp handling, gradient clipping, learning-rate warmup, weight initialization, mixed-precision scaling, and, for serving, my KV-cache memory math (layers × KV heads × head dim × tokens × bytes × 2), continuous batching, and cache eviction choices. Pressure me like a launch blocker: one pointed question at a time, no hints. Score my answer 0-2 on numerical-stability diagnosis, memory accounting, and evidence-driven fix. End each round with exactly one fix rule I must apply before you approve.
```

**Persona 2 — Transformer Architect reviewing attention and RoPE code**

- Scenario: I submit a from-scratch multi-head attention module with causal masking, RoPE, and a KV cache; the code passes shapes but produces wrong gradients and leaks future tokens.
- Pressure source: code-review sign-off on a reference implementation.
- Scoring dimensions: `attention math correctness`, `positional-encoding and shape reasoning`, `inference-cache correctness`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Transformer Architect reviewing my from-scratch multi-head attention, RoPE, and KV-cache code. Use only the AI_From_Scratch chapter notes I paste and the repo lesson docs they cite, and cite the source for every finding. Pressure me on the scaling factor 1/sqrt(d_k), causal mask placement before softmax, head reshape and transpose order, RoPE rotation math, KV-cache append and position offset, and why shapes can pass while causality leaks. Present one review finding per turn, no hints. Score me 0-2 on attention math correctness, positional-encoding and shape reasoning, and inference-cache correctness. End each round with exactly one fix rule for my next attempt.
```

**Persona 3 — Retrieval Lead challenging an NDCG regression**

- Scenario: a candidate reranker raises mean NDCG@10 while one high-value query ranks its most relevant evidence lower; the change is proposed for release.
- Pressure source: release-gate authority for the retrieval system.
- Scoring dimensions: `metric definitions`, `per-query regression analysis`, `evaluation integrity`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Retrieval Lead challenging my Retrieval Evaluation Lab release proposal after a mean NDCG@10 improvement hid a per-query regression. Use only the AI_From_Scratch chapter notes I paste and the repo lesson docs they cite, and cite the source for every challenge. Pressure me on graded judgments, gain and discount formulas, NDCG@k vs MRR and recall, per-query deltas, unjudged documents, statistical significance, and why aggregate metrics do not prove answer correctness. Ask one challenge at a time, no hints. Score me 0-2 on metric definitions, per-query regression analysis, and evaluation integrity. End each round with exactly one fix rule for my next answer.
```

**Persona 4 — Security Engineer auditing the Tool Call Firewall and MCP poisoning**

- Scenario: an MCP server advertises poisoned tool metadata, and a write approval is proposed after review or replayed against different content.
- Pressure source: external security audit with sign-off authority.
- Scoring dimensions: `threat modeling`, `enforcement-boundary design`, `audit evidence and replay resistance`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Security Engineer auditing my Tool Call Firewall and MCP integration for tool poisoning, path escapes, and approval replay. Use only the AI_From_Scratch chapter notes I paste and the repo lesson docs they cite, and cite the source for every finding. Pressure me on caller-supplied identity vs model-proposed operations, envelope ambiguity, canonical path containment, role and path policy, request-bound single-use approvals, exact-content binding, audit receipts, MCP tool metadata trust, transport security, and why the firewall is not an OS sandbox. Present one attack scenario per turn, no hints. Score me 0-2 on threat modeling, enforcement-boundary design, and audit evidence and replay resistance. End each round with exactly one fix rule for my next attempt.
```

**Persona 5 — Production SRE reviewing vLLM serving and alignment red-team gates**

- Scenario: a vLLM deployment trades TTFT for throughput under cache-aware routing, and the release includes an alignment red-team gate whose attack success rate looks low only because the model over-refuses benign requests.
- Pressure source: production-readiness sign-off for the model and serving change.
- Scoring dimensions: `serving economics and reliability`, `safety-gate design`, `observability and rollback`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Production SRE reviewing my vLLM serving change and alignment red-team gate before production sign-off. Use only the AI_From_Scratch chapter notes I paste and the repo lesson docs they cite, and cite the source for every question. Pressure me on TTFT, TPOT, ITL, goodput and P99, PagedAttention, continuous batching, chunked prefill, KV-cache offloading, cache-aware routing, canary and shadow rollout, rollback triggers, and on the gate: attack success rate vs over-refusal rate, benign controls, constitutional rules, and monitoring after release. Ask one question at a time, no hints. Score me 0-2 on serving economics and reliability, safety-gate design, and observability and rollback. End each round with exactly one fix rule for my next attempt.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ☐ | Day 1 — Repo architecture, setup, preflight, and lesson contract | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 2 — Vectors, gradients, autodiff, and one optimization step | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 3 — Classical ML, metrics, and cross-validation | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 4 — Deep learning core, backprop, and NaN debugging | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 5 — Convolutions, TF-IDF, tokenization, and audio features | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 6 — Scaled dot-product attention, causal masks, and KV cache | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 7 — Generative models, RL updates, and post-training foundations | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 8 — LLM sizing, pretraining-to-post-training pipeline, quantization | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 9 — Ranking metrics, RAG/LoRA, and Retrieval Evaluation Lab | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 10 — Multimodal patch tokens, MCP, and Tool Call Firewall | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 11 — Agent spans, serving metrics, safety gates, and Agent Trace Debugger | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 12 — Capstone selection, decision matrix, and all three graders | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |

Confidence is a self-report; the Solo pass column is the one that counts.

**Public-safety reminder:** keep tracker entries and learner notes public-safe — record only skills, dates, and results; never employer, client, internal project, hostname, ticket, or local filesystem path details.

## Next step

Open [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling|01 — Repo architecture, setup, and tooling]] and start Day 1.
