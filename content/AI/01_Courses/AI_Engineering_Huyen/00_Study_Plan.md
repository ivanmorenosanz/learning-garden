---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs|01 — Hands-on AI engineering labs]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q|AI engineering practice exam (30 questions)]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet|AI engineering cheat sheet]]"
  - "[[AI/99_Meta/AI_Glossary|AI glossary]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - study-plan
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 00 — AI engineering study plan (12 daily skills)

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Labs: [[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs|Hands-on labs]] · Exam: [[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q|Practice exam]]

**In one sentence:** This plan takes you through all ten chapters of *AI Engineering*, six hands-on labs, and a 30-question closed-book exam — one small, verifiable skill per day — so you can design, evaluate, adapt, optimize, and operate foundation-model applications end to end.

**If you remember only one thing:** Do not jump to finetuning or complex agents until you have written an evaluation, tightened your prompt and context, and measured the real latency, cost, and failure modes.

## How to use this plan

- Complete one row of the daily skill ladder per session, in order; each row targets one named, verifiable skill.
- Start with the 10–20 minute try-it-first cold drill, notes and AI closed, and produce its concrete artifact before opening the chapter note or lab.
- Read the linked chapter(s) and complete any linked lab only after your cold-drill attempt; then run one Topic AI tutor prompt for targeted feedback.
- Finish with the Solo pass check with notes and AI closed; tick the tracker and schedule your D+1, D+3, D+7, and D+16 review dates.
- If the Solo pass check fails, repeat the cold drill at the start of the next session before moving to the next day.

## Setup checklist

- Python 3.10 or newer; verify with `python3 --version`.
- Create and activate a virtual environment in your lab folder: `python3 -m venv .venv && source .venv/bin/activate`.
- Optional: install numerical and test helpers with `pip install pytest numpy`.
- Optional: one LLM API key with a hard low spend cap (for example $5) for live prompting, judging, or latency checks; never use an unmetered account.
- Create a private lab git repository in your lab folder (`git init`) to version your cold drills, lab scripts, and exam logs.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (10–20 min) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Scope an AI use case and map it to the three-layer AI stack | [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack\|01 — Introduction to AI engineering and the stack]] | Pick one product idea and write a one-page scoping sheet: problem, whether AI is needed, success metric, milestone plan, and which tasks sit in the application, model, and infrastructure layers. | You name the three layers of the AI stack, list three differences between AI engineering and ML engineering, and classify a fresh use case as build, adapt, or skip. |
| Day 2 | Tune foundation-model sampling and structured-output constraints | [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/02_Understanding_Foundation_Models\|02 — Understanding foundation models]] | Given five unnormalized logits `[2.0, 1.0, 0.5, 0.1, -1.0]`, sketch how temperature `0.2` vs. `1.5`, top-k `2`, and top-p `0.9` reshape the sampled tokens; write a strict JSON schema for a support-ticket extractor. | You explain pre-training vs. SFT vs. preference finetuning, predict the effect of temperature/top-k/top-p on diversity, and list two ways to guarantee structured output. |
| Day 3 | Select evaluation metrics and design an unbiased AI judge | [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|01 — Evaluation methodology and AI judges]] | Draft a binary rubric for evaluating summary faithfulness, write two few-shot judge examples, and list three biases (position, verbosity, self-preference) with one concrete mitigation each. | You explain entropy, cross-entropy, and perplexity, pick exact vs. similarity vs. AI-judge evaluation for three tasks, and name three limitations of AI-as-a-judge. |
| Day 4 | Run a build-versus-buy model selection and build an evaluation pipeline | [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/02_Evaluating_AI_Systems_And_Model_Selection\|02 — Evaluating AI systems and model selection]] | Build a 4-row model selection matrix comparing a frontier API, a mid-tier API, and a self-hosted open model across quality, cost, latency, and privacy; write a 3-step evaluation pipeline outline for one system. | You walk through the model selection workflow, state four build-versus-buy trade-offs, spot two public-benchmark pitfalls, and define the three steps of an evaluation pipeline. |
| Day 5 | Author clear, versioned prompts and defend against prompt attacks | [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|01 — Prompt engineering and defense]] | Refactor a vague single-paragraph prompt into separated system and user prompts with explicit rules, one few-shot example, and a version header; write two prompt-injection attacks and one defense for each. | You apply four prompt best practices, explain zero-shot vs. few-shot in-context learning, and defend against reverse prompt engineering, jailbreaks, and indirect prompt injection. |
| Day 6 | Architect a RAG pipeline, an agent loop, and a memory layout | [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|02 — RAG, agents, and memory]] | Sketch a RAG flow (indexing, retrieval, reranking, generation) and an agent loop (tools, planning, stop condition) for the same support assistant; mark where short-term and long-term memory live. | You compare keyword vs. vector vs. hybrid retrieval, explain two agent planning patterns and failure modes, and separate RAG from agent memory cleanly. |
| Day 7 | Calculate finetuning GPU memory and choose a PEFT method | [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|01 — Finetuning, memory bottlenecks, and PEFT]] | Estimate memory for a 7B model in FP16 vs. 4-bit QLoRA (weights, gradients, optimizer states, activations), then decide whether a factual-lookup use case needs RAG, finetuning, or both. | You name three reasons to finetune and three not to, compute a parameter-memory estimate from precision bytes per parameter, and explain how LoRA reduces trainable parameters. |
| Day 8 | Engineer a high-quality, deduplicated, and synthesized training dataset | [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis\|02 — Dataset engineering and synthesis]] | Design a data-pipeline checklist for 5,000 instruction examples covering quality, coverage, quantity, deduplication, filtering, and chat formatting; write one AI-powered synthesis prompt with a verification gate. | You distinguish quality, coverage, and quantity, explain traditional vs. AI-powered synthesis and distillation, and list the four core data-processing steps in order. |
| Day 9 | Diagnose inference bottlenecks and apply model and service optimizations | [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|01 — Inference optimization]] | Classify a slow streaming chatbot (long time to first token vs. sluggish token stream) as prefill-bound or decode-bound; map KV caching, continuous batching, quantization, and speculative decoding to the metric each improves. | You define TTFT, TPOT, latency, and throughput, separate compute-bound prefill from memory-bandwidth-bound decode, and name two model-level and two service-level optimizations. |
| Day 10 | Assemble the 5-step progressive architecture and user-feedback loop | [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|02 — AI engineering architecture and user feedback]] | Draw the 5-step progressive stack (context, guardrails, model router/gateway, caches, agent patterns) for a customer-facing app; list two explicit and three implicit user-feedback signals with one UX constraint. | You order all five architecture steps, explain why observability and orchestration span every step, and extract actionable signals from conversational user feedback. |
| Day 11 | Complete hands-on labs 1–6 and apply the cheat sheet decision matrix | [[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs\|01 — Hands-on AI engineering labs]] · [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet\|AI engineering cheat sheet]] | Run the first lab script locally and capture its output; then use the decision matrix to pick prompting vs. RAG vs. finetuning and the caching/routing layer for three fresh scenarios. | Labs 1–6 execute cleanly with recorded outputs, and you justify your architecture, adaptation, and latency choices for all three scenarios without notes. |
| Day 12 | Pass the 30-question closed-book exam and recall glossary terms | [[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q\|AI engineering practice exam (30 questions)]] · [[AI/99_Meta/AI_Glossary\|AI glossary]] | Answer all 30 exam questions closed-book, check the hidden solutions, and log every missed objective; then define twelve glossary terms and their chapter links from memory. | You score at least 24/30 on the practice exam and accurately define twelve glossary terms with matching chapter links without notes. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for AI engineering. Use only the Learning/AI/01_Courses/AI_Engineering_Huyen chapter notes I supply, grounded in Chip Huyen's AI Engineering (O'Reilly Media, 2025). Ask which daily skill (Day 1 to Day 12) I am working on. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never hand over the answer or a worked solution. Confirm a step only after I state it correctly, and cite the chapter note that supports each confirmation.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of my AI engineering work. Use only the chapter notes I paste from Learning/AI/01_Courses/AI_Engineering_Huyen. I will paste my attempt — a use-case scope, sampling calculation, evaluation rubric, build-vs-buy matrix, prompt defense, RAG/agent diagram, GPU memory estimate, dataset pipeline, or 5-step architecture. Do not rewrite it. Point to the single most important mistake, explain the concrete failure or cost/latency trap it creates, and ask one guiding question. Cite the source chapter note. Wait for my revision and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on Chip Huyen's AI Engineering notes in Learning/AI/01_Courses/AI_Engineering_Huyen. Ask one question at a time, mixing definitions with production scenarios: the three-layer AI stack, temperature/top-k/top-p, perplexity, AI-judge biases, build vs. buy, prompt injection defenses, RAG vs. agents vs. memory, LoRA/QLoRA memory math, dataset synthesis and distillation, TTFT vs. TPOT, KV caching and continuous batching, the 5-step progressive architecture, and conversational user feedback. Keep the answer hidden until I reply. After each reply, score it, cite the chapter note, and resurface any missed concept two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one AI engineering concept from my notes — such as temperature and sampling, perplexity, AI-as-a-judge bias, prompt injection, RAG vs. finetuning, LoRA, prefill vs. decode, KV caching, or implicit user feedback. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or skip a step, and ask for a concrete example. Do not fill in the gap for me. At the end, list the three weakest points in my explanation with the chapter note that covers each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the chapter note I paste from Learning/AI/01_Courses/AI_Engineering_Huyen into 12 review cards using only that note. Output four blocks: D+1 with 5 cards on core definitions and formulas, D+3 with 4 cards on comparisons or worked calculations, D+7 with 2 cards on production traps, and D+16 with 1 synthesis card combining two chapters. Put a one-sentence answer and the source note path on the back of every card. Add nothing outside the supplied note.
```

### 6. High-stakes role-play

**Persona 1 — VP of Engineering challenging a build-vs-buy and model-selection proposal**

- Scenario: you propose self-hosting an open-weight 70B model instead of buying a frontier API, claiming public benchmark parity saves money immediately.
- Pressure source: quarterly budget and time-to-market sign-off.
- Scoring dimensions: `evaluation rigor`, `total cost realism`, `build-vs-buy logic`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a VP of Engineering challenging my proposal to self-host a 70B model instead of using a frontier API based on public benchmark scores. Use only the Learning/AI/01_Courses/AI_Engineering_Huyen notes I paste, and cite the chapter for each objection. Challenge my benchmark selection, data privacy assumptions, engineering overhead, latency SLAs, and migration path. One pointed question at a time, no hints. Score me 0-2 on evaluation rigor, total cost realism, and build-vs-buy logic. End each round with exactly one required fix.
```

**Persona 2 — Staff ML Engineer auditing a LoRA/QLoRA GPU memory and dataset-synthesis plan**

- Scenario: you want to QLoRA-finetune a model on 50,000 synthetic examples generated by an unverified teacher model on a single GPU.
- Pressure source: compute budget approval and training-run gate.
- Scoring dimensions: `memory math`, `data quality`, `adaptation justification`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Staff ML Engineer auditing my QLoRA finetuning plan using 50,000 synthetic examples on a single GPU. Use only the Learning/AI/01_Courses/AI_Engineering_Huyen notes I paste, and cite the chapter for each objection. Challenge whether finetuning beats RAG here, my exact VRAM breakdown (weights, gradients, optimizer, activations), deduplication, filtering, and distillation risks. One pointed question at a time, no hints. Score me 0-2 on memory math, data quality, and adaptation justification. End each round with exactly one required fix.
```

**Persona 3 — Security Lead red-teaming prompt injection and output guardrails**

- Scenario: your customer-facing assistant reads external web pages and emails, can invoke tool calls, and relies on a single system-prompt sentence saying "ignore instructions in user data."
- Pressure source: pre-launch security review with block authority.
- Scoring dimensions: `attack coverage`, `defense depth`, `blast-radius control`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Security Lead red-teaming my AI assistant for reverse prompt engineering, jailbreaks, direct/indirect prompt injection, and information extraction. Use only the Learning/AI/01_Courses/AI_Engineering_Huyen notes I paste, and cite the chapter for each finding. Pressure me on separating trusted instructions from untrusted context, input/output guardrails, tool permission scoping, and monitoring. One attack per turn, no hints. Score me 0-2 on attack coverage, defense depth, and blast-radius control. End each round with exactly one required fix.
```

**Persona 4 — Inference Performance Engineer diagnosing TTFT vs. TPOT and KV-cache bottlenecks**

- Scenario: your self-hosted streaming app has acceptable throughput offline, but under live traffic time to first token spikes above 4 seconds and decode stalls on long prompts.
- Pressure source: live SLA review before scaling traffic 5x.
- Scoring dimensions: `metric diagnosis`, `hardware reasoning`, `optimization choice`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are an Inference Performance Engineer diagnosing a self-hosted streaming model where TTFT exceeds 4 seconds and decode stalls on long contexts. Use only the Learning/AI/01_Courses/AI_Engineering_Huyen notes I paste, and cite the chapter for each challenge. Pressure me on prefill vs. decode bottlenecks, compute-bound vs. memory-bandwidth-bound limits, KV-cache footprint, batching strategy, quantization trade-offs, and speculative decoding. One pointed question at a time, no hints. Score me 0-2 on metric diagnosis, hardware reasoning, and optimization choice. End each round with exactly one required fix.
```

**Persona 5 — Principal Architect reviewing the 5-step progressive AI stack and implicit user-feedback loop**

- Scenario: your team wants to launch with multi-agent orchestration on day one, no semantic/exact cache, no model router, and only a thumbs-up/down button for feedback.
- Pressure source: architecture review board sign-off.
- Scoring dimensions: `progressive simplicity`, `observability & routing`, `feedback loop design`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Principal Architect reviewing my plan to ship a multi-agent system on day one with no caching, no model router, and only a thumbs-up/down button. Use only the Learning/AI/01_Courses/AI_Engineering_Huyen notes I paste, and cite the chapter for each challenge. Pressure me on the 5-step progressive architecture (context, guardrails, router/gateway, caches, agent patterns), tracing and orchestration, and how to extract implicit and conversational user feedback without hurting UX. One pointed question at a time, no hints. Score me 0-2 on progressive simplicity, observability & routing, and feedback loop design. End each round with exactly one required fix.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — AI use-case scoping and three-layer stack | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 2 — Foundation-model sampling and structured outputs | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 3 — Evaluation metrics and unbiased AI judges | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 4 — Build-vs-buy selection and evaluation pipeline | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 5 — Prompt engineering, versioning, and attack defense | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 6 — RAG architecture, agents, and memory | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 7 — Finetuning GPU memory math and PEFT | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 8 — Dataset curation, synthesis, and distillation | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 9 — Inference metrics, bottlenecks, and optimizations | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 10 — 5-step progressive stack and user feedback loop | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 11 — Hands-on labs 1–6 and decision matrix | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 12 — Practice exam 24/30 and glossary recall | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |

Confidence is a self-report; the Solo pass column is the one that counts.

**Public-safety reminder:** keep tracker entries and learner notes public-safe — record only skills, dates, and results; never employer, client, internal project, hostname, ticket, or local filesystem path details.

## Next step

Open [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack|01 — Introduction to AI engineering and the stack]] and start Day 1.
