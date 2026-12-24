---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), ISBN 978-1-098-16630-4 — Chapters 1–10"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Brown et al. (2020), Language Models are Few-Shot Learners, arXiv:2005.14165"
  - "Ouyang et al. (2022), Training language models to follow instructions with human feedback, arXiv:2203.02155"
  - "Zheng et al. (2023), Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, arXiv:2306.05685"
  - "Shankar et al. (2024), Who Validates the Validators?, arXiv:2404.12272"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00 — AI engineering study plan]]"
  - "[[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs|01 — Hands-on AI engineering labs]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet|AI engineering cheat sheet]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q|AI engineering practice exam (30 questions)]]"
  - "[[AI/99_Meta/AI_Glossary|AI glossary]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - llm
  - course
created: 2026-12-22
updated: 2026-12-24
---

# AI Engineering — Building Applications with Foundation Models

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]

> [!abstract] Abstract
> Foundation models exposed through model-as-a-service APIs lowered the cost of producing a plausible AI demo to a single HTTP call, yet converting that demo into a reliable production application remains an open systems problem [1]. The discipline of AI engineering addresses it by composing three durable layers—application development, model development, and infrastructure—and by adapting a frozen foundation model through instructions, context, and weights in ascending order of cost and irreversibility [1]. Empirical studies of instruction-following models [3][4], transformer attention [2], and LLM-as-a-judge evaluation [5][6] show that measured behavior depends strongly on prompting, sampling, and evaluation design rather than on raw parameter count alone. This course synthesizes Chip Huyen's ten-chapter treatment into a complete engineering workflow: understanding foundation models, evaluating and selecting them, constructing prompts and retrieval context, adapting weights when necessary, optimizing inference, and closing the loop with progressive architecture and user feedback.

**In one sentence:** This course teaches the end-to-end engineering discipline of adapting foundation models into reliable, fast, cost-effective production applications — from model internals, sampling, and evaluation through prompting, RAG, agents, finetuning, dataset engineering, inference optimization, progressive system architecture, and user feedback loops.

**If you remember only one thing:** Start simple, measure everything against concrete criteria before optimizing, improve instructions and context before modifying model weights, and design every production layer to turn real user behavior into continuous system gains.

## Start here

- [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00 — Study plan (12-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, solo pass checks, AI tutor prompts, and spaced-review tracker.
- [[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs|01 — Hands-on AI engineering labs]] — build and test the core mechanics across six self-contained local labs.
- [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet|AI engineering cheat sheet]] — one-page formulas, decision matrices, and checklists for on-the-job lookups.
- [[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q|AI engineering practice exam (30 questions)]] — closed-book objective map across all ten chapters.
- [[AI/99_Meta/AI_Glossary|AI glossary]] — A–Z definitions of core AI engineering terms.

## The 60-second mental model

Modern AI engineering adapts general-purpose foundation models rather than training task-specific models from scratch. Every application moves along a practical arc: understand how the model was built and samples tokens, establish rigorous evaluation and build-versus-buy model selection, optimize **instructions** (prompting and defense), **context** (RAG, agents, and memory), and **weights** (finetuning and dataset engineering) only in that order, then optimize inference latency/throughput and ship a **5-step progressive architecture** closed by an implicit and explicit user-feedback loop.

```mermaid
flowchart TD
    F["Foundation Models and Sampling (Ch. 1–2)<br/>AI stack, pre/post-training, decoding, structured outputs"] --> E["Evaluation and Model Selection (Ch. 3–4)<br/>Perplexity, exact evals, AI judges, build vs. buy, benchmarks"]
    E --> C["Context Construction (Ch. 5–6)<br/>Prompt engineering & defense, RAG, agents, memory"]
    C -->|"if prompting and RAG plateau"| A["Adaptation: Weights and Data (Ch. 7–8)<br/>LoRA/QLoRA memory math, dataset curation, synthesis, distillation"]
    C -->|"when quality meets bar"| P["Inference Optimization (Ch. 9)<br/>Prefill vs. decode, TTFT/TPOT, KV cache, quantization, batching"]
    A --> P
    P --> S["5-Step Progressive Architecture (Ch. 10)<br/>Context -> Guardrails -> Router/Gateway -> Caches -> Agents"]
    S --> U["User Feedback Loop (Ch. 10)<br/>Explicit & implicit signals, conversational extraction, observability"]
    U -->|"new failures & training examples"| E
```

*Figure 1: The end-to-end adaptation loop of AI Engineering (Chapters 1–10). Each stage is cheaper and more reversible than moving down the stack, so engineering effort flows from instructions to context to weights, then into serving and feedback [1].*

## Theme 1 — Foundations and foundation models

*Understand the AI engineering stack, how foundation models are built and aligned, and why sampling controls make outputs probabilistic yet programmable.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack\|01 — Introduction to AI engineering and the stack]] | Ch. 1 | Trace the shift from LLMs to foundation models and AI engineering; evaluate use cases, expectations, and milestones; contrast the three-layer AI stack with ML and full-stack engineering. |
| [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/02_Understanding_Foundation_Models\|02 — Understanding foundation models]] | Ch. 2 | Explain training data recipes, architectures, scaling, SFT, and preference finetuning; tune temperature, top-k, top-p, and test-time compute; enforce structured outputs and reason about probabilistic behavior. |

*Table 1: Chapters in Theme 1 — foundation model formation and the AI engineering stack.*

## Theme 2 — Evaluation methodology and model selection

*Measure model behavior rigorously with information-theoretic metrics, exact checks, AI judges, and comparative rankings, then choose and pipeline models with evidence.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|01 — Evaluation methodology and AI judges]] | Ch. 3 | Compute and interpret entropy, cross-entropy, BPC/BPB, and perplexity; choose functional correctness vs. similarity vs. embedding checks; design, calibrate, and de-bias AI judges and comparative rankings. |
| [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/02_Evaluating_AI_Systems_And_Model_Selection\|02 — Evaluating AI systems and model selection]] | Ch. 4 | Score domain-specific, generation, instruction-following, cost, and latency criteria; execute a build-versus-buy model selection workflow; navigate public benchmarks and build a three-step evaluation pipeline. |

*Table 2: Chapters in Theme 2 — evaluation metrics, judges, system criteria, and model selection.*

## Theme 3 — Context construction: prompting, RAG, and agents

*Get the most out of a frozen model by writing clear, versioned, attack-resistant prompts and assembling external knowledge, tools, planning loops, and memory.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|01 — Prompt engineering and defense]] | Ch. 5 | Apply zero-shot/few-shot in-context learning, system vs. user prompt separation, task decomposition, and prompt versioning; defend against reverse prompt engineering, jailbreaks, prompt injection, and information extraction. |
| [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|02 — RAG, agents, and memory]] | Ch. 6 | Design RAG retrieval algorithms and optimizations (including multimodal RAG); architect agents with tools, planning, and failure-mode evaluation; layer short-term and long-term memory cleanly. |

*Table 3: Chapters in Theme 3 — prompt engineering, retrieval-augmented generation, agents, and memory.*

## Theme 4 — Adaptation: finetuning and dataset engineering

*Adapt model weights only when prompting and RAG cannot reach your bar, calculate exact GPU memory budgets, and engineer high-signal training datasets.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|01 — Finetuning, memory bottlenecks, and PEFT]] | Ch. 7 | Decide when to finetune versus use RAG; calculate parameter, gradient, optimizer, and activation memory; apply numerical precision, quantization, LoRA/QLoRA, model merging, and multi-task finetuning tactics. |
| [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis\|02 — Dataset engineering and synthesis]] | Ch. 8 | Curate datasets for quality, coverage, and quantity; use traditional and AI-powered data synthesis plus model distillation; inspect, deduplicate, clean, filter, and format training data reliably. |

*Table 4: Chapters in Theme 4 — finetuning memory math, PEFT, dataset curation, and synthesis.*

## Theme 5 — Production optimization, architecture, and user feedback

*Cut inference latency and serving cost, assemble the 5-step progressive production stack, and turn live user interactions into a durable improvement flywheel.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|01 — Inference optimization]] | Ch. 9 | Separate prefill from decode bottlenecks; measure TTFT, TPOT, latency, and throughput across AI accelerators; apply model-level (quantization, pruning, speculative decoding) and service-level (KV cache, batching) optimizations. |
| [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|02 — AI engineering architecture and user feedback]] | Ch. 10 | Build the 5-step progressive architecture (context, guardrails, router/gateway, caches, agent patterns); instrument monitoring, observability, and orchestration; design explicit and implicit conversational user-feedback loops. |

*Table 5: Chapters in Theme 5 — inference optimization, progressive architecture, and user feedback.*

## Canonical atomic concepts

Each chapter links to the canonical single-source-of-truth notes in `Learning/AI/02_Atomic_Concepts/`. Read the atom when you need the full derivation; read the course chapter when you need the engineering workflow and worked examples.

| Theme | Canonical atomic concepts |
| --- | --- |
| Foundations | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]], [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]], [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings\|Tokenization and Embeddings]], [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| Evaluation and alignment | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]], [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM as a Judge and Human Calibration]], [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]], [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing\|Agent Optimization, Cascades, and Routing]], [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese\|Eval Harnesses, CI/CD, and Swiss Cheese]], [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement\|Observability, OTel, and Continual Improvement]] |
| Prompting, RAG, and agents | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]], [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]], [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle\|RAG Architecture and Lifecycle]], [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval\|Chunking and Contextual Retrieval]], [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid Retrieval, BM25, RRF, and Reranking]], [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]], [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] |
| Finetuning and production | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Finetuning, Datasets, and GPU Memory]], [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]], [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing\|Caching and Model Routing]], [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL\|Guardrails, OWASP, and HITL]], [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback\|Progressive AI Architecture and User Feedback]] |

*Table 6: Canonical atomic concepts paired with the course themes.*

## How this course connects to the rest of Learning/AI

Each chapter pairs the book's narrative with a canonical single source of truth in `02_Atomic_Concepts/` and with the other AI courses.

- **Curriculum stage alignment:** This course is **Stage 4 (Part 1)** of the AI mastery curriculum. It builds on **Stage 3B** — context construction, retrieval, and agent protocols ([[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]], [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]]) — and feeds **Stage 5** — production platform, reliability, and evaluation at scale ([[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]], [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]).
- Foundations and models: [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]], [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]], [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]], and [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]].
- Evaluation and alignment: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]], [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]], [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]], [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]], and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]].
- Prompting, RAG, and agents: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense|Prompt Engineering and Defense]], [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]], [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]], [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]], [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]], [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]], and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]].
- Finetuning and production: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]], [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]], [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]], [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]], [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback|Progressive AI Architecture and User Feedback]], and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]].
- Sibling courses: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] (API, routing, guardrails, observability), [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] (parsing, chunking, embeddings, hybrid retrieval, security), [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the SDLC]] (agent loops, tool calling, MCP, Code Mode, memory), [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] (multi-turn grading, error analysis, CI/CD gates), and [[AI/01_Courses/AI_From_Scratch/INDEX|AI from Scratch]] (math, backprop, transformers, and RL implementations).

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models*. O'Reilly Media. ISBN 978-1-098-16630-4. https://www.oreilly.com/library/view/ai-engineering/9781098166298/ — primary course textbook; Chapters 1–10 define the AI engineering stack, evaluation, prompting, RAG, agents, finetuning, dataset engineering, inference optimization, architecture, and user feedback.

[2] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need*. arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — introduces the transformer architecture that underlies every foundation model discussed in the course.

[3] Tom B. Brown, Benjamin Mann, Nick Ryder et al. (2020). *Language Models are Few-Shot Learners*. arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — documents GPT-3, in-context zero-/few-shot learning, and the scaling behavior that motivated model-as-a-service APIs.

[4] Long Ouyang, Jeff Wu, Xu Jiang et al. (2022). *Training language models to follow instructions with human feedback*. arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — defines the InstructGPT SFT + RLHF post-training pipeline referenced in Chapters 1–2.

[5] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — establishes LLM-as-a-judge agreement rates, position/verbosity/self biases, and pairwise arena ranking used in Chapter 3.

[6] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences*. arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — shows that LLM judge criteria must be empirically validated against human labels before being trusted.
