---
tags:
  - ai
  - ai-engineering
  - foundation-models
  - llm
  - learning-path
created: 2026-12-22
updated: 2026-12-22
source:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
---

# AI Engineering — Building Applications with Foundation Models

> Up: [[AI/AI|AI Engineering Hub]] · Related: [[AI/Platform/Platform|Platform]] · [[AI/RAG/RAG|RAG]] · [[AI/Agents/Agents|Agents]] · [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · [[AI/AI_From_Scratch/INDEX|AI from Scratch]]

**In one sentence:** This course teaches you the end-to-end engineering discipline of adapting foundation models into reliable, fast, cost-effective production applications — from model internals, sampling, and evaluation through prompting, RAG, agents, finetuning, dataset engineering, inference optimization, progressive system architecture, and user feedback loops.

**If you remember only one thing:** Start simple, measure everything against concrete criteria before optimizing, improve instructions and context before modifying model weights, and design every production layer to turn real user behavior into continuous system gains.

## Start here

- [[AI/AI_Engineering/00_Study_Plan|00 — Study plan (12-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, solo pass checks, AI tutor prompts, and spaced-review tracker.
- [[AI/AI_Engineering/06_Practice_And_Reference/01_Hands_On_AI_Engineering_Labs|01 — Hands-on AI engineering labs]] — build and test the core mechanics across six self-contained local labs.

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

## Theme 1 — Foundations and foundation models

*Understand the AI engineering stack, how foundation models are built and aligned, and why sampling controls make outputs probabilistic yet programmable.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/AI_Engineering/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack\|01 — Introduction to AI engineering and the stack]] | Ch. 1 | Trace the shift from LLMs to foundation models and AI engineering; evaluate use cases, expectations, and milestones; contrast the three-layer AI stack with ML and full-stack engineering. |
| [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|02 — Understanding foundation models]] | Ch. 2 | Explain training data recipes, architectures, scaling, SFT, and preference finetuning; tune temperature, top-k, top-p, and test-time compute; enforce structured outputs and reason about probabilistic behavior. |

## Theme 2 — Evaluation methodology and model selection

*Measure model behavior rigorously with information-theoretic metrics, exact checks, AI judges, and comparative rankings, then choose and pipeline models with evidence.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|01 — Evaluation methodology and AI judges]] | Ch. 3 | Compute and interpret entropy, cross-entropy, BPC/BPB, and perplexity; choose functional correctness vs. similarity vs. embedding checks; design, calibrate, and de-bias AI judges and comparative rankings. |
| [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/02_Evaluating_AI_Systems_And_Model_Selection\|02 — Evaluating AI systems and model selection]] | Ch. 4 | Score domain-specific, generation, instruction-following, cost, and latency criteria; execute a build-versus-buy model selection workflow; navigate public benchmarks and build a three-step evaluation pipeline. |

## Theme 3 — Context construction: prompting, RAG, and agents

*Get the most out of a frozen model by writing clear, versioned, attack-resistant prompts and assembling external knowledge, tools, planning loops, and memory.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|01 — Prompt engineering and defense]] | Ch. 5 | Apply zero-shot/few-shot in-context learning, system vs. user prompt separation, task decomposition, and prompt versioning; defend against reverse prompt engineering, jailbreaks, prompt injection, and information extraction. |
| [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|02 — RAG, agents, and memory]] | Ch. 6 | Design RAG retrieval algorithms and optimizations (including multimodal RAG); architect agents with tools, planning, and failure-mode evaluation; layer short-term and long-term memory cleanly. |

## Theme 4 — Adaptation: finetuning and dataset engineering

*Adapt model weights only when prompting and RAG cannot reach your bar, calculate exact GPU memory budgets, and engineer high-signal training datasets.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|01 — Finetuning, memory bottlenecks, and PEFT]] | Ch. 7 | Decide when to finetune versus use RAG; calculate parameter, gradient, optimizer, and activation memory; apply numerical precision, quantization, LoRA/QLoRA, model merging, and multi-task finetuning tactics. |
| [[AI/AI_Engineering/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis\|02 — Dataset engineering and synthesis]] | Ch. 8 | Curate datasets for quality, coverage, and quantity; use traditional and AI-powered data synthesis plus model distillation; inspect, deduplicate, clean, filter, and format training data reliably. |

## Theme 5 — Production optimization, architecture, and user feedback

*Cut inference latency and serving cost, assemble the 5-step progressive production stack, and turn live user interactions into a durable improvement flywheel.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|01 — Inference optimization]] | Ch. 9 | Separate prefill from decode bottlenecks; measure TTFT, TPOT, latency, and throughput across AI accelerators; apply model-level (quantization, pruning, speculative decoding) and service-level (KV cache, batching) optimizations. |
| [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|02 — AI engineering architecture and user feedback]] | Ch. 10 | Build the 5-step progressive architecture (context, guardrails, router/gateway, caches, agent patterns); instrument monitoring, observability, and orchestration; design explicit and implicit conversational user-feedback loops. |

## Theme 6 — Practice labs and reference

*Apply every chapter through six local Python labs, use one-page decision tables on the job, and prove closed-book mastery across the full book.*

| Note | Book Ch. | What you will be able to do |
| --- | --- | --- |
| [[AI/AI_Engineering/06_Practice_And_Reference/01_Hands_On_AI_Engineering_Labs\|01 — Hands-on AI engineering labs]] | Ch. 1–10 | Build and verify six local labs spanning sampling, evaluation, prompt defense, RAG/agents, finetuning memory math, and inference/architecture routing. |
| [[AI/AI_Engineering/06_Practice_And_Reference/02_Cheat_Sheet_And_Decision_Matrix\|02 — Cheat sheet and decision matrix]] | Ch. 1–10 | Look up key formulas, RAG vs. finetuning vs. prompting trade-offs, memory math, latency metrics, and the 5-step architecture checklist. |
| [[AI/AI_Engineering/06_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|03 — Practice exam and objective map]] | Ch. 1–10 | Map every competency to its chapter and lab, then pass a 30-question closed-book exam covering all ten chapters. |
| [[AI/AI_Engineering/06_Practice_And_Reference/04_Glossary\|04 — AI engineering glossary]] | Ch. 1–10 | Look up core AI engineering terms A–Z with concise definitions and links back to the defining chapter. |

## How this course connects to the rest of Learning/AI

- [[AI/Platform/Platform|Platform]] — operationalizes the API, system prompt, identity/OAuth, caching/routing, guardrails, and observability layers covered in Chapters 5, 9, and 10.
- [[AI/RAG/RAG|RAG]] — goes deeper into parsing, chunking, embeddings, hybrid retrieval, reranking, and RAG security introduced in Chapter 6.
- [[AI/Agents/Agents|Agents]] — expands Chapter 6's agent loop, tool calling, MCP, Code Mode, context economics, and persistent memory patterns.
- [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] — deepens Chapters 3 and 4 with multi-turn agent grading, error analysis, statistical tests, and CI/CD regression gates.
- [[AI/AI_From_Scratch/INDEX|AI from Scratch]] — covers the lower-level math, backprop, transformer, and RL implementations that sit underneath the foundation models adapted in this course.
