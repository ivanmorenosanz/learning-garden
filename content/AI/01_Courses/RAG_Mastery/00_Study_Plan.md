---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "Malkov & Yashunin (2016) — Efficient and Robust Approximate Nearest Neighbor Search Using HNSW Graphs"
  - "Anthropic (2024) — Contextual Retrieval in AI Systems"
  - "Chip Huyen (2025) — AI Engineering: Building Applications with Foundation Models"
related:
  - "[[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]]"
tags:
  - ai
  - ai-engineering
  - rag
  - study-plan
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 00 — RAG Mastery study plan (6 daily skills)

> Up: [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] · Cheat sheet: [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]]

**In one sentence:** This plan walks you through all five RAG Mastery chapters — one concrete retrieval engineering skill per day — so you can parse and chunk documents, enrich and index chunks, fuse and rerank retrieval, evaluate both stages, and defend the pipeline against data leaks and indirect prompt injection.

**If you remember only one thing:** Retrieval quality is upper-bounded by parsing and chunking, improved by hybrid search plus contextual enrichment and reranking, and proven only by separate retrieval and generation metrics.

## How to use this plan

- Complete one row of the daily skill ladder per session, in order; every row maps to one chapter and one verifiable skill.
- Start with the 10–20 minute try-it-first cold drill, notes and AI closed, and produce its concrete artifact before opening the chapter note.
- Read the linked chapter note after your cold-drill attempt, then run one Topic AI tutor prompt for targeted critique.
- Finish with the Solo pass check with notes and AI closed; tick the tracker and schedule D+1, D+3, D+7, and D+16 reviews.
- If the Solo pass check fails, repeat the cold drill at the start of the next session before moving to the next day.

## Setup checklist

- Python 3.10 or newer; verify with `python3 --version`.
- Create and activate a virtual environment in your lab folder: `python3 -m venv .venv && source .venv/bin/activate`.
- Install the numerical baseline: `pip install numpy`.
- Optional retrieval tooling: `pip install rank-bm25 qdrant-client sentence-transformers` for a local hybrid-search lab.
- Optional: one LLM or embedding API key with a hard low spend cap (for example US$5) for contextual summaries or live reranking; never use an unmetered account.
- Create a private lab git repository in your lab folder (`git init`) to version your cold drills, toy indexes, metrics scripts, and exam logs.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (10–20 min) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Separate parametric vs. non-parametric memory and size a context budget | [[AI/01_Courses/RAG_Mastery/01_What_RAG_Is_And_Why_It_Exists\|01 — What RAG is and why it exists]] | Pick one internal-runbook Q&A scenario; compare token counts of 100 words of prose vs. 100 words of JSON identifiers; write a one-page decision between RAG, fine-tuning, and long-context stuffing; order a static system prefix before dynamic chunks. | You define parametric and non-parametric memory, explain the "Lost in the Middle" U-curve, compute why an oversized prompt breaks cost and ACL isolation, and state why dynamic chunks must come last for prompt caching. |
| Day 2 | Parse documents to Markdown and choose a chunking plus contextual-retrieval strategy | [[AI/01_Courses/RAG_Mastery/02_Document_Parsing_Chunking_And_Contextual_Retrieval\|02 — Document parsing, chunking, and contextual retrieval]] | Take a short runbook section with one table and one warning callout; split it with a fixed token window and with a heading-aware splitter; list what each chunk loses. Compute overlap stride and chunk count for length 2,400 tokens, chunk 600, overlap 90. | You explain why Markdown is the intermediate format, compare all six chunking strategies, describe the two parts of contextual retrieval (metadata header plus 50–100 token LLM summary), and explain delete-by-document-ID sync before insert. |
| Day 3 | Compute embedding similarity, apply Matryoshka truncation, and tune HNSW pre-filtering | [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search\|03 — Vector embeddings and similarity search]] | Given `q = [0.60, 0.80, 0.00]` and `d = [0.64, 0.76, 0.114]`, compute dot product, cosine similarity, and L2 distance by hand; truncate a colored vector to its first half, re-normalize it, and state which index parameter controls recall vs. latency. | You prove cosine, dot, and L2 rank identically for unit vectors, explain why a sliced vector without re-normalization breaks comparability, describe HNSW `M`/`efConstruction`/`efSearch`, and explain why post-filtering starves multi-tenant top-K results. |
| Day 4 | Score BM25 by hand, fuse rankings with RRF, and add cross-encoder reranking | [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking\|04 — Hybrid retrieval, query rewriting, and reranking]] | Given dense ranks `B #2, A #1, C #18` and BM25 ranks `B #2, C #1`, compute RRF with `k = 60` for A, B, and C and rank them. Decide where to place a relevance floor and when to run HyDE. | You explain BM25 IDF, term-frequency saturation (`k1`), and length normalization (`b`), compute RRF without raw scores, justify a 50–150 candidate cross-encoder stage, and choose among condensing, decomposition, step-back, HyDE, agentic RAG, CRAG, Self-RAG, and GraphRAG for a fresh query. |
| Day 5 | Compute retrieval IR metrics and diagnose retrieval vs. generation failures | [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security\|05 — RAG evaluation and security]] | For two gold chunks returned at ranks 1 and 3 of top-4, compute Recall@4, Precision@4, AP@4, reciprocal rank, and NDCG@4. Then label four reference claims: three supported by context, one not; state Context Recall and Faithfulness. | You write and compute Recall@K, Precision@K, MRR, and NDCG@K, separate chunk-level Recall@K from claim-level RAGAS Context Recall, name the four RAGAS metrics and three RAG Triad metrics separately, and choose the failing stage from metric pairs. |
| Day 6 | Enforce ACL pre-filtering, layer prompt-injection defenses, and pass a full synthesis drill | [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security\|05 — RAG evaluation and security]] · [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet\|RAG Cheat Sheet]] | Draw the end-to-end pipeline from ingestion to cited answer for a multi-tenant assistant; mark where ACLs are synced, where pre-filtering runs, where chunks are spotlighted as untrusted data, and where write tools require human approval. List one control for indirect prompt injection, poisoning, and embedding inversion. | You state the three non-negotiable ACL rules, explain why prompt-level tenant separation is insufficient, describe layered defenses against indirect prompt injection and embedding inversion, and solve all six Chapter 05 exam questions closed-book. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for Retrieval-Augmented Generation. Use only the Learning/AI/01_Courses/RAG_Mastery chapter notes I supply, grounded in Lewis et al. (2020), Malkov & Yashunin (2016), Kusupati et al. (2022), Robertson & Zaragoza (2009), Cormack et al. (2009), Es et al. (2023), Liu et al. (2023), Anthropic Contextual Retrieval, and Chip Huyen (2025). Ask which daily skill (Day 1 to Day 6) I am working on. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never hand over the answer or a worked calculation. Confirm a step only after I state it correctly, and cite the chapter note that supports each confirmation.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of my RAG engineering work. Use only the chapter notes I paste from Learning/AI/01_Courses/RAG_Mastery. I will paste my attempt — a context-budget decision, chunking plan, contextual-retrieval design, cosine or Matryoshka calculation, HNSW tuning note, BM25/RRF hand calculation, reranking pipeline, query-rewriting choice, IR metric computation, or ACL/security design. Do not rewrite it. Point to the single most important mistake, explain the concrete retrieval failure, cost, or security consequence it creates, and ask one guiding question. Cite the source chapter note. Wait for my revision and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on the RAG Mastery notes in Learning/AI/01_Courses/RAG_Mastery. Ask one question at a time, mixing definitions with production scenarios: parametric vs. non-parametric memory, token budgeting, Lost in the Middle, prompt-cache ordering, RAG vs. fine-tuning vs. long context, parsing to Markdown, six chunking strategies, contextual retrieval numbers, metadata and orphan-chunk deletion, dot vs. cosine vs. L2, Matryoshka truncation and re-normalization, HNSW parameters and pre-filtering, BM25 terms, RRF fusion, cross-encoder reranking, query transformation patterns, agentic RAG/CRAG/Self-RAG/GraphRAG, Recall@K, MRR, NDCG@K, RAGAS metrics, ACL pre-filtering, and indirect prompt injection defenses. Keep the answer hidden until I reply. After each reply, score it, cite the chapter note, and resurface any missed concept two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one RAG concept from my notes — such as why a language model needs a searchable library, why chunking a runbook matters, how a vector becomes a "meaning arrow", why BM25 finds error codes, how Reciprocal Rank Fusion merges two ranked lists, what a reranker does, or why a user must never see another tenant's chunk. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or skip a step, and ask for a concrete example. Do not fill in the gap for me. At the end, list the three weakest points in my explanation with the chapter note that covers each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the chapter note I paste from Learning/AI/01_Courses/RAG_Mastery into 12 review cards using only that note. Output four blocks: D+1 with 5 cards on core definitions and formulas, D+3 with 4 cards on comparisons or worked calculations (cosine vs. dot, BM25 terms, RRF, Recall@K vs. NDCG@K, Context Recall vs. Faithfulness), D+7 with 2 cards on production traps (prompt-cache ordering, orphan tail chunks, post-filter starvation, indirect prompt injection), and D+16 with 1 synthesis card combining two chapters. Put a one-sentence answer and the source note path on the back of every card. Add nothing outside the supplied note.
```

### 6. High-stakes role-play

**Persona 1 — Principal AI Engineer reviewing the end-to-end RAG architecture**

- Scenario: your team proposes a dense-only single-retriever pipeline with fixed character chunks, no reranker, and retrieved chunks injected before the static system prompt.
- Pressure source: architecture review board sign-off before a ten-million-document launch.
- Scoring dimensions: `indexing quality`, `retrieval recall and precision`, `prompt economics`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Principal AI Engineer reviewing my end-to-end RAG architecture for a ten-million-document assistant using dense-only retrieval, fixed character chunks, no reranker, and dynamic chunks placed before the static system prompt. Use only the Learning/AI/01_Courses/RAG_Mastery notes I paste, and cite the chapter for each objection. Challenge my parsing and chunking strategy, contextual enrichment, embedding and HNSW choices, hybrid search and RRF fusion, reranking stage, and prompt-cache ordering. One pointed question at a time, no hints. Score me 0-2 on indexing quality, retrieval recall and precision, and prompt economics. End each round with exactly one required fix.
```

**Persona 2 — Security Lead red-teaming multi-tenant RAG isolation and indirect prompt injection**

- Scenario: a single shared vector index serves all departments, ACLs are mentioned in the system prompt, documents come from untrusted tickets and emails, and the assistant can call a write tool.
- Pressure source: pre-launch security review with block authority.
- Scoring dimensions: `access-control enforcement`, `injection defense depth`, `blast-radius control`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Security Lead red-teaming my multi-tenant RAG assistant that shares one vector index across departments, relies on a system-prompt sentence for tenant separation, ingests untrusted tickets and emails, and exposes a write tool. Use only the Learning/AI/01_Courses/RAG_Mastery notes I paste, and cite the chapter for each finding. Pressure me on ingest-time ACL sync, mandatory pre-filtering, fail-closed metadata, post-filter starvation, ingest sanitization, untrusted-data spotlighting, human approval for state changes, embedding inversion, and OWASP LLM risk coverage. One attack per turn, no hints. Score me 0-2 on access-control enforcement, injection defense depth, and blast-radius control. End each round with exactly one required fix.
```

**Persona 3 — Search Quality Reviewer auditing retrieval metrics and RAGAS evaluation**

- Scenario: your offline dashboard reports one overall answer score of 0.81, no stage-level metrics, a 10-query golden set, and Faithfulness is high while Context Recall is 0.5.
- Pressure source: quarterly quality gate and release sign-off.
- Scoring dimensions: `metric separation`, `golden-set rigor`, `diagnosis from evidence`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Search Quality Reviewer auditing my RAG evaluation plan with one aggregate answer score, no separate retrieval metrics, a 10-query golden set, and a reported Context Recall of 0.5 alongside Faithfulness of 0.95. Use only the Learning/AI/01_Courses/RAG_Mastery notes I paste, and cite the chapter for each objection. Pressure me on Recall@K, Precision@K, MRR, NDCG@K, the four RAGAS metrics vs. the three RAG Triad metrics, chunk-level vs. claim-level recall, offline vs. online evaluation, golden-set sizing, and which pipeline stage to fix first. One pointed question at a time, no hints. Score me 0-2 on metric separation, golden-set rigor, and diagnosis from evidence. End each round with exactly one required fix.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — Memory split, token budget, and prompt-cache ordering | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 2 — Markdown parsing, chunking strategies, and contextual retrieval | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 3 — Similarity math, Matryoshka truncation, and HNSW pre-filtering | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 4 — BM25, RRF fusion, cross-encoder reranking, and query rewriting | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 5 — IR metrics, RAGAS diagnostics, and chunk vs. claim recall | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |
| [ ] | Day 6 — ACL enforcement, injection defenses, and end-to-end synthesis | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | |

Solo pass is the only column that proves mastery; confidence is a self-report and never overrides a failed Solo pass.

**Public-safety reminder:** keep tracker entries and learner notes public-safe — record only skills, dates, and results; never employer, client, internal project, hostname, ticket, or local filesystem path details.

## Next step

Open [[AI/01_Courses/RAG_Mastery/01_What_RAG_Is_And_Why_It_Exists|01 — What RAG is and why it exists]] and start Day 1.
