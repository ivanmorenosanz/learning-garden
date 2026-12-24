---
type: lab
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapters 1–10"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering Course (Chip Huyen)]]"
  - "[[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs|AI Engineering 6 Labs]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q|AI Engineering 30-Question Exam]]"
  - "[[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - cheat-sheet
  - decision-matrix
  - troubleshooting
created: 2026-12-22
updated: 2026-12-24
---


# 02 — Cheat sheet and decision matrix

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Reference: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering#Start here|Start here]] · Prev: [[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs|01 — Hands-on AI engineering labs]] · Next: [[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q|03 — Practice exam and objective map]]

> [!abstract] Abstract
> AI engineering turns foundation models into reliable applications by diagnosing the actual bottleneck before changing models or prompts [1]. Model behavior is governed by scaling laws that relate loss to parameters, data, and compute [2], while serving cost and latency are dominated by memory traffic: paged KV-cache management raises serving throughput [3] and IO-aware attention removes quadratic memory materialization [4]. Adaptation choices span low-rank fine-tuning [5] and quantized fine-tuning [6], and evaluation pairs deterministic checks with calibrated LLM judges [7]. This cheat sheet condenses the core equations, selection matrices, architecture checklist, and production failure modes across the AI engineering stack.

**In one sentence:** A scannable desk reference covering every core formula, build-vs-buy and adaptation decision matrix, the 5-step AI architecture checklist, and 20 production failure modes from Chapters 1–10.

**If you remember only one thing:** Always diagnose the bottleneck—data, context, evaluation, memory capacity, compute, or bandwidth—before changing models or adding complexity.

## 1. Core formulas quick-reference card

| Metric / quantity | Formula | Plain meaning | Chapter |
|---|---|---|---|
| Entropy | $$H(X) = -\sum_x p(x)\log p(x)$$ | Average surprise or uncertainty in a true distribution. | [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Cross-entropy | $$H(P, Q) = -\sum_x p(x)\log q(x)$$ | Average penalty when model distribution $Q$ predicts true data $P$. | [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Perplexity | $$\text{PPL} = \exp(H(P, Q))$$ | Effective branching factor (average number of plausible next tokens). | [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Bits-per-character (BPC) | $$\text{BPC} = \frac{H_{\text{base }2}}{\text{characters}}$$ | Compression cost per character; comparable across different tokenizers. | [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Bits-per-byte (BPB) | $$\text{BPB} = \frac{H_{\text{base }2}}{\text{bytes}}$$ | Tokenizer-agnostic compression metric across UTF-8 languages. | [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Bradley-Terry win probability | $$P(A \succ B) = \frac{1}{1 + 10^{(R_B - R_A)/400}}$$ | Expected probability model A beats model B given Elo ratings $R_A, R_B$. | [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Full FT memory (FP32) | $$(4 + 4 + 8)P = 16P\text{ bytes}$$ | Weights (4B) + gradients (4B) + Adam states $m, v$ (8B), excluding activations. | [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Full FT memory (BF16 mixed) | $$(2 + 2 + 12)P = 16P\text{ bytes}$$ | BF16 weights/grads (4B) + FP32 master weights & Adam states (12B); vs. simplified 16-bit-only $8P$ estimate (no FP32 master). | [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| LoRA trainable parameters | $$r \times (d_{\text{in}} + d_{\text{out}})$$ | Low-rank adapter size per adapted matrix (rank $r \ll \min(d_{\text{in}}, d_{\text{out}})$). | [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| LoRA forward scaling | $$h = W_0 x + \frac{\alpha}{r} B A x$$ | Frozen base output plus scaled low-rank update. | [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| KV-cache bytes per token | $$2 \cdot L \cdot n_{\text{kv}} \cdot d_{\text{head}} \cdot b$$ | Keys and values (factor 2) across $L$ layers, $n_{\text{kv}}$ heads, element width $b$. | [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Arithmetic intensity | $$\text{AI} = \frac{\text{FLOPs}}{\text{Bytes moved}}$$ | Compute per byte read; compares workload against GPU roofline ridge point. | [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| End-to-end latency | $$\text{Latency} = \text{TTFT} + \text{TPOT} \times N_{\text{out}}$$ | Time to first token plus per-token decode time times output length. | [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Throughput | $$\text{TPS} = \frac{\text{Total output tokens}}{\text{Total time (s)}}$$ | Aggregate system capacity across concurrent requests. | [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Goodput | $$\text{Goodput} = \frac{\text{Requests meeting SLO}}{\text{Total time (s)}}$$ | Effective throughput counting only responses meeting latency SLOs. | [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |

*Table 1: Core formulas quick-reference card covering evaluation metrics, fine-tuning memory, LoRA scaling, KV-cache sizing, and serving latency/throughput.*

## 2. Decision matrices

### Build vs. buy (API vs. open-weights self-hosting)

| Criterion | Model API (buy) | Open-weights self-hosted (build) |
|---|---|---|
| Data privacy and residency | Data leaves your VPC (unless ZDR/private link). | Full control inside your own infrastructure. |
| Time to first launch | Minutes to hours; zero GPU ops. | Days to weeks; requires serving stack and capacity planning. |
| Cost at low/bursty volume | Cheaper (pay-per-token). | Expensive (idle GPU reservations burn cash). |
| Cost at high steady volume | Scales linearly; can become dominant cost. | Often cheaper once GPU utilization stays high. |
| Customization | Prompting, RAG, limited API finetuning. | Full weight access, LoRA, quantization, custom decoding. |
| Model lineage stability | Providers may deprecate or silently update weights. | Exact pinned weights reproducible indefinitely. |

*Table 2: Build-versus-buy criteria comparing a model API with open-weights self-hosting.*

### Prompting vs. RAG vs. finetuning

| Requirement | Best starting choice | Why |
|---|---|---|
| New product prototype or unclear requirements | Prompting | Fastest iteration loop; zero data pipeline overhead. |
| Frequently changing, private, or citable facts | RAG | Updates take seconds via index refresh; supports citations. |
| Consistent tone, schema, or domain behavior | Finetuning | Bakes behavior into weights and shrinks prompt length. |
| Reducing latency/cost of a long system prompt | Finetuning | Distills repeated few-shot instructions into a smaller model. |
| Complex multi-step reasoning over live tools | Prompting + Agents | Combines planning, tool calls, and external state verification. |

*Table 3: Prompting, RAG, fine-tuning, and agent selection by requirement.*

### Evaluation method selector

| Output type | Primary evaluation method | Key pitfall |
|---|---|---|
| Code, SQL, or deterministic math | Functional correctness (unit tests / execution) | Weak test suites pass buggy outputs. |
| Short factual QA or classification | Exact match, F1, or regex/schema checks | Paraphrases fail exact match unfairly. |
| Open-ended writing or support replies | AI-as-a-judge with rubric + human calibration | Position bias, verbosity bias, and self-enhancement bias. |
| Head-to-head model ranking | Pairwise comparison (A/B and B/A) with Elo/BT | Non-transitivity and tie-rate inflation. |
| Pre-trained / finetuned base models | Perplexity / BPB on held-out domain corpus | Low perplexity does not guarantee instruction following. |

*Table 4: Evaluation method selector by output type and its primary pitfall.*

### Optimization bottleneck selector (prefill vs. decode)

| Phase | Dominant bottleneck | Primary levers |
|---|---|---|
| Prefill (processing input prompt) | Compute-bound | FlashAttention, prefix caching, chunked prefill, FP8/INT8 tensor cores, prompt compression. |
| Decode (generating output tokens) | Memory bandwidth-bound | Continuous batching, speculative decoding, quantization (W4A16/FP8), GQA/MQA, KV-cache paging. |
| Very long context / high concurrency | Memory capacity-bound | PagedAttention, KV-cache quantization, tensor parallelism, sliding-window attention. |

*Table 5: Serving optimization bottleneck selector comparing compute-bound prefill, memory-bandwidth-bound decode, and memory-capacity-bound long context.*

### Caching strategy selector

| Cache type | Key | Best for | Main risk |
|---|---|---|---|
| Prompt (prefix) cache | Exact leading token prefix | Shared system prompts, large static documents, few-shot blocks | Low reuse if dynamic user data appears too early in the prompt. |
| Exact response cache | Normalized query string / hash | Identical FAQs, deterministic lookups, repeated API calls | Stale answers if underlying knowledge changes without invalidation. |
| Semantic cache | Embedding vector similarity | Paraphrased FAQs with high repetition | False-positive hits returning wrong answers; embedding/search overhead. |

*Table 6: Caching strategy selector comparing prompt/prefix, exact-response, and semantic caches by key, best use, and main risk.*

## 3. Progressive 5-step AI architecture checklist (Ch. 10)

Add layers only when measurements prove you need them:

1. **Enhance context** — Add RAG, query rewriting, and tool context before upgrading to a larger model.
2. **Put in guardrails** — Enforce input guardrails (PII masking, prompt-injection filters) and output guardrails (schema validation, grounding checks, retry/fallback).
3. **Add a model router and gateway** — Centralize auth, rate limits, fallbacks, logging, and route easy queries to smaller/cheaper models.
4. **Reduce latency with caches** — Layer exact caching, prompt/prefix caching, and (only if hit rates justify it) semantic caching.
5. **Add agent patterns** — Introduce multi-step planning, tool execution, and memory only after single-pass workflows hit a measured ceiling.

> [!important] Observability spans every step
> Log prompt version, model version, retrieved document IDs, token counts, TTFT/TPOT, guardrail triggers, and implicit/explicit user feedback from day one.

## 4. Symptom → root cause → fix triage table (20 failure modes)

For the unified cross-course lookup with stable `AI-TR` identifiers, see the [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]].

| Symptom | Likely root cause | Fix | Chapter |
|---|---|---|---|
| JSON parser crashes intermittently | Free-form sampling violates schema | Enable grammar-constrained decoding or retry with validation feedback. | Ch. 2 |
| Identical prompt returns flaky answers | Temperature too high or silent model update | Lower temperature, pin model version, and log exact seed/params. | Ch. 2 |
| Benchmark score looks great, users complain | Public benchmark contamination or mismatch | Build a private evaluation set mirroring real traffic and failure modes. | Ch. 4 |
| AI judge prefers longer, worse answers | Verbosity bias in judge prompt | Switch to concise rubric, pairwise A/B + B/A swaps, and calibrate on human labels. | Ch. 3 |
| AI judge ranks its own family highest | Self-enhancement bias | Use a different model family or a panel of judges for tie-breaking. | Ch. 3 |
| Model leaks internal instructions | Direct prompt injection or weak separation | Never put secrets in prompts; isolate untrusted text and use output filters. | Ch. 5 |
| Model obeys malicious text inside retrieved PDF | Indirect prompt injection | Treat retrieved content as untrusted data; gate sensitive tool calls on policy/human approval. | Ch. 5 |
| Correct answer exists in corpus but is missed | Poor chunking or vocabulary mismatch | Switch to hybrid BM25 + dense retrieval with RRF and a reranker. | Ch. 6 |
| Agent loops until token budget explodes | Missing step/tool caps or ambiguous tool errors | Add hard max-turn limits, structured error messages, and escalation fallbacks. | Ch. 6 |
| Finetuning OOMs on 7B model | Ignoring gradients and Adam states (112 GB mixed; 56 GB pure 16-bit) | Switch to LoRA or QLoRA, enable gradient checkpointing, and lower micro-batch size. | Ch. 7 |
| Finetuned model hallucinates outdated facts | Finetuning used for mutable knowledge | Move changing facts into RAG; keep finetuning for style and behavior. | Ch. 7 |
| Finetuned model forgets general reasoning | Catastrophic forgetting from narrow data | Mix general instruction data, lower learning rate, or use LoRA/model merging. | Ch. 7 |
| Eval accuracy suddenly drops in prod | Train/eval leakage inflated offline score | Run n-gram/semantic deduplication across train and eval splits before training. | Ch. 8 |
| Synthetic dataset repeats same phrasings | Model collapse / low prompt diversity | Seed generation with diverse real examples and filter near-duplicates. | Ch. 8 |
| High TTFT on long-document queries | Compute-bound prefill re-reading static context | Enable prefix caching, chunked prefill, and trim irrelevant retrieved chunks. | Ch. 9 |
| Slow streaming speed (high TPOT) | Memory-bandwidth-bound decode | Apply quantization, continuous batching, or speculative decoding. | Ch. 9 |
| Good average TPS but users time out | Head-of-line blocking hurting tail latency | Measure goodput and p95/p99 TTFT; add continuous batching and request timeouts. | Ch. 9 |
| Semantic cache serves wrong user's answer | Similarity threshold too loose or missing tenant key | Tighten cosine threshold, scope cache keys by tenant/permissions, and bypass for dynamic queries. | Ch. 10 |
| Cost spikes after launch | Routing every trivial query to frontier model | Add a model router to send simple classification/FAQs to small fast models. | Ch. 10 |
| Zero thumbs-up/down ratings to learn from | Explicit feedback has low participation | Track implicit signals: copy, accept, regenerate, heavy edit, and session abandonment. | Ch. 10 |

*Table 7: Symptom, likely root cause, and fix triage across twenty production failure modes, mapped to their book chapters.*

## References

1. **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — Primary textbook for the AI engineering stack, evaluation, RAG, fine-tuning, inference, and feedback loops.
2. **Jared Kaplan, Sam McCandlish, Tom Henighan et al. (2020).** *Scaling Laws for Neural Language Models.* arXiv:2001.08361. https://arxiv.org/abs/2001.08361 — Establishes power-law scaling of language-model loss with parameters, data, and compute.
3. **Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023).** *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — Introduces paged KV-cache management and continuous batching for high-throughput serving.
4. **Tri Dao, Daniel Y. Fu, Stefano Ermon et al. (2022).** *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — Reduces attention HBM traffic by tiling and online softmax.
5. **Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021).** *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — Introduces low-rank adapter matrices for parameter-efficient fine-tuning.
6. **Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023).** *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — Enables 4-bit quantized base weights with low-rank adapters and paged optimizers.
7. **Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023).** *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — Analyzes LLM-as-a-judge agreement, position bias, verbosity bias, and self-enhancement bias.

**Next note:** [[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q|03 — Practice exam and objective map]]
