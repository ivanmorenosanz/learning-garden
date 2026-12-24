---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Raschka, S. (2026). Build a Reasoning Model (From Scratch). Manning Publications. ISBN 978-1-63343-467-7, chapters 1–8 and appendices C, E, F."
  - "DeepSeek-AI, Guo, D., Yang, D., et al. (2025). DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning. arXiv:2501.12948."
  - "Shao, Z., Wang, P., Zhu, Q., et al. (2024). DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models. arXiv:2402.03300."
  - "Snell, C., Lee, J., Xu, K., et al. (2024). Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters. arXiv:2408.03314."
  - "Wei, J., Wang, X., Schuurmans, D., et al. (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. arXiv:2201.11903."
  - "Wang, X., Wei, J., Schuurmans, D., et al. (2022). Self-Consistency Improves Chain of Thought Reasoning in Language Models. arXiv:2203.11171."
  - "Hendrycks, D., Burns, C., Kadavath, S., et al. (2021). Measuring Mathematical Problem Solving With the MATH Dataset. arXiv:2103.03874."
  - "Lightman, H., Kosaraju, V., Burda, Y., et al. (2023). Let's Verify Step by Step. arXiv:2305.20050."
  - "Yang, A., Li, A., Yang, B., et al. (2025). Qwen3 Technical Report. arXiv:2505.09388."
  - "Holtzman, A., Buys, J., Du, L., et al. (2019). The Curious Case of Neural Text Degeneration. arXiv:1904.09751."
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and outcome graders]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - reasoning-models
  - course
  - rlvr
  - inference-time-scaling
  - distillation
created: 2026-12-24
updated: 2026-12-24
---

# Build a reasoning model from scratch — course index

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Study plan: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00 — Study plan]] · First chapter: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|01 — Understanding reasoning models and text generation]]

> [!abstract] Abstract
> This course is a chapter-by-chapter mastery track through Sebastian Raschka's *Build a Reasoning Model (From Scratch)* (Manning, 2026), organized into seven conceptual chapters across three themes. Starting from a pretrained Qwen3 0.6B base model and a pure-PyTorch implementation with KV caching and `torch.compile`, it builds the complete reasoning stack from first principles: deterministic math verification with boxed-answer extraction, LaTeX normalization, and SymPy symbolic equivalence; inference-time scaling through chain-of-thought prompting, temperature and nucleus sampling, and self-consistency voting; self-refinement and sequence log-probability scoring; and training-time improvement through reinforcement learning with verifiable rewards (GRPO), clipping/KL/format-reward stabilization, and reasoning distillation with batched inference. Every chapter pairs formal derivations and legends with runnable PyTorch code, minimal-ink comparison tables, hidden-solution exams, and verified primary references.

**In one sentence:** This index maps a seven-chapter path that turns a pretrained base LLM into a reasoning model by adding deterministic verifiers, test-time sampling and voting, and GRPO-based reinforcement learning with verifiable rewards and distillation.

**If you remember only one thing:** LLM reasoning is generated tokens spent on intermediate steps; you improve it either by spending more compute at inference time (prompting, sampling, voting, refinement) or by updating the weights with a reward signal (verifiable rewards, GRPO, distillation), and every claim must be measured by a deterministic verifier.

## Start here

1. **[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00 — Study plan]]** — the nine-day mastery ladder, Qwen3/PyTorch/SymPy setup checklist, six Topic AI tutor prompts, four role-play personas, and the D+1/D+3/D+7/D+16 review tracker.
2. **[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|01 — Understanding reasoning models and text generation]]** (Ch. 1–2 + App. C) — begin here after the setup checklist.
3. Keep [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]] open as the canonical single-source-of-truth reference for reasoning training and test-time scaling.

## The 60-second mental model

A conventional LLM predicts the next token from statistical associations; a reasoning model spends additional tokens on intermediate steps before emitting a final answer, either because a prompt elicits them or because training reinforced them. The course starts from a pretrained Qwen3 0.6B base model with grouped-query attention, RoPE, QK-Norm, and SwiGLU, served sequentially with a KV cache that reduces per-token attention work from $O(T^2)$ to $O(T)$. Because math answers are easy to check deterministically, a verifier extracts `\boxed{...}`, normalizes LaTeX, and compares expressions symbolically with SymPy. With a reliable reward signal in place, inference-time scaling increases accuracy without touching weights: chain-of-thought prompting lengthens responses, temperature and top-$p$ sampling diversify them, and self-consistency majority voting aggregates them. Training-time scaling closes the loop: GRPO samples a group of rollouts per prompt, computes group-normalized advantages from verifiable rewards, clips importance ratios, penalizes KL drift, and rewards the `\think` format; distillation then compresses traces from a stronger reasoning model into the small dense student.

```mermaid
flowchart TB
    A["Qwen3 0.6B base model (KV cache, compiled)"] --> B["Theme 1: Math verifier (\\boxed extraction, normalize, SymPy)"]
    B --> C["Theme 2: Inference-time scaling (CoT, temperature, top-p, self-consistency)"]
    B --> D["Theme 2: Self-refinement and log-probability scoring"]
    C --> E["Theme 3: RLVR with GRPO (group advantages, clipped policy loss)"]
    D --> E
    E --> F["Theme 3: GRPO stabilization (KL, format reward, telemetry)"]
    F --> G["Theme 3: Distillation and batched inference"]
    G --> H["Evaluated reasoning model on MATH-500"]
    B -->|"verifiable reward"| E
```

*Figure 1: The end-to-end reasoning-model build path. A pretrained base model is first instrumented with a deterministic math verifier; the verifier then serves both as an evaluation harness for inference-time methods (Theme 2) and as the reward function for GRPO training and distillation (Theme 3).*

> [!info] New to reasoning models?
> Think of a conventional LLM as a student who blurts out an answer on first instinct. A reasoning model is the same student given scratch paper: it writes intermediate steps, may try several attempts and vote, may check its own work against the final line, and can be coached with a strict answer key. Nothing about the underlying network changes at inference time — the improvement comes from spending more tokens on the scratch paper.

## Theme 1 — Foundations and verifiers

This theme follows Chapters 1–3 and Appendices C and F, establishing the base model, the generation loop, and the deterministic evaluation pipeline that every later method is measured against.

| # | Chapter | Book chapters | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation\|01 — Understanding reasoning models and text generation]] | 1–2, App. C | Reasoning vs pattern matching; pretraining/post-training; inference-time, RL, and distillation routes; Qwen3 GQA, RoPE, QK-Norm, SwiGLU; sequential decoding; KV cache $O(T^2)\to O(T)$; `torch.compile` | Raschka 2026; Vaswani et al. 2017; Su et al. 2021; Ainslie et al. 2023; Zhang & Sennrich 2019; Shazeer 2020; Yang et al. 2025 |
| 02 | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/02_Evaluating_Reasoning_With_Math_Verifiers\|02 — Evaluating reasoning with math verifiers]] | 3, App. F | Why exact-string matching fails; evaluation taxonomy; balanced-brace `\boxed{...}` extraction; LaTeX and whitespace normalization; SymPy symbolic equivalence; tuple-aware grading; MATH-500 pipeline; verifier edge cases | Raschka 2026; Hendrycks et al. 2021; Lightman et al. 2023; Zheng et al. 2023; Shankar et al. 2024 |

## Theme 2 — Inference-time scaling

This theme follows Chapters 4–5. It improves answer accuracy without changing a single model weight, trading compute for diversity, length, and selection.

| # | Chapter | Book chapters | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency\|01 — CoT, sampling, and self-consistency]] | 4 | Test-time compute scaling; chain-of-thought prompting; logit temperature scaling $p_i = \operatorname{softmax}(z_i/T)$; nucleus top-$p$ filtering; self-consistency majority voting; compute-accuracy trade-offs | Raschka 2026; Snell et al. 2024; Wei et al. 2022; Holtzman et al. 2019; Wang et al. 2022; Brown et al. 2020 |
| 02 | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/02_Self_Refinement_And_Log_Probability_Scoring\|02 — Self-refinement and log-probability scoring]] | 5 | Heuristic and rule-based scoring; token probabilities vs log-probabilities; length-normalized sequence confidence; best-of-$N$ reranking; iterative critique-and-refinement; process vs outcome reward models | Raschka 2026; Madaan et al. 2023; Lightman et al. 2023 |

## Theme 3 — RLVR, GRPO, and distillation

This theme follows Chapters 6–8 and Appendix E. It updates the model weights using verifiable rewards, stabilizes the policy-gradient objective, and distills stronger reasoning traces into the small dense student.

| # | Chapter | Book chapters | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO\|01 — Training reasoning models with RLVR and GRPO]] | 6 | RLHF to RLVR paradigm shift; why GRPO removes the critic; $G$ rollouts per prompt; deterministic verifiable rewards; group-normalized advantage; sequence log-probabilities; full PyTorch GRPO loop | Raschka 2026; Ouyang et al. 2022; Shao et al. 2024; DeepSeek-AI 2025 |
| 02 | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards\|02 — Improving GRPO: clipping, KL, and format rewards]] | 7 | Diagnostic telemetry: reward, length, zero-advantage fraction, entropy collapse; clipped importance ratios; KL penalty against reference policy; explicit `\think...\think` format reward; stabilization tricks | Raschka 2026; Schulman et al. 2017; Shao et al. 2024; DeepSeek-AI 2025 |
| 03 | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/03_Distilling_Reasoning_Models_And_Batched_Inference\|03 — Distilling reasoning models and batched inference]] | 8, App. E | Generating and filtering verified reasoning traces; tokenizing `\think` and answer targets with prompt loss masking; distillation training loop; evaluation trade-offs; batched KV-cache throughput execution | Raschka 2026; DeepSeek-AI 2025; Kwon et al. 2023 |

## Canonical atomic concepts

Each chapter develops its own derivations and code, but the long-lived definitions live in the vault's atomic concept notes. Read the relevant atomic concept before deep-diving a chapter that leans on it.

| Atomic concept | Canonical note | Used by |
| --- | --- | --- |
| Reasoning models, RLVR, GRPO, and test-time compute | [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute\|Reasoning models, RLVR, GRPO, and test-time compute]] | Theme 2 Ch. 01–02; Theme 3 Ch. 01–03 |
| Reinforcement learning and post-training | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and post-training]] | Theme 3 Ch. 01–03 |
| Transformers, attention, and KV cache | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, attention, and KV cache]] | Theme 1 Ch. 01; Theme 3 Ch. 03 |
| Deterministic and outcome graders | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and outcome graders]] | Theme 1 Ch. 02; Theme 3 Ch. 01 |

## How this course connects to the rest of Learning/AI

- **Prerequisite LLM construction:** [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] and [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|Understanding Deep Learning — Transformers and self-attention]] supply attention, normalization, and pretraining mechanics reused in Theme 1 Ch. 01.
- **Inference and serving:** [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]] and [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]] cover KV caching, batching, paged attention, and latency-cost trade-offs that Theme 3 Ch. 03 extends.
- **Evaluation and verification:** [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and outcome graders]], [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-judge and human calibration]], and [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] connect the math verifier in Theme 1 Ch. 02 to general grading systems.
- **Post-training and alignment:** [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]] covers RLHF, PPO, and DPO; Theme 3 Ch. 01–02 specialize that machinery into critic-free GRPO with deterministic verifiable rewards.
- **Theory and synthesis:** [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]] is the single-page synthesis of the whole course.

**Next step:** Open [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00 — Study plan]] and complete its setup checklist before starting Chapter 01.
