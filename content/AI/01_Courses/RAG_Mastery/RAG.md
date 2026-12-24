---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts"
  - "Malkov & Yashunin (2016) — Efficient and Robust Approximate Nearest Neighbor Search Using HNSW Graphs"
  - "Robertson & Zaragoza (2009) — The Probabilistic Relevance Framework: BM25 and Beyond"
  - "Cormack et al. (2009) — Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods"
  - "Es et al. (2023) — RAGAS: Automated Evaluation of Retrieval Augmented Generation"
  - "Anthropic (2024) — Contextual Retrieval in AI Systems"
  - "Chip Huyen (2025) — AI Engineering: Building Applications with Foundation Models"
aliases: [RAG, Retrieval-Augmented Generation]
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
tags:
  - ai
  - ai-engineering
  - course
  - rag
  - embeddings
  - vector-search
  - hybrid-search
created: 2026-12-22
updated: 2026-12-24
---

# Retrieval-Augmented Generation (RAG) Mastery

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Related course: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]]

> [!abstract] Abstract
> Retrieval-Augmented Generation (RAG) conditions a frozen language model on external, non-parametric evidence retrieved at inference time, combining a differentiable generator with a searchable document index [Lewis et al., 2020]. Its necessity is structural rather than cosmetic: long-context studies show that models attend unevenly across large prompts, with accuracy lowest when relevant evidence sits in the middle of the context [Liu et al., 2023], while prompt caching, latency, cost, and per-user access control all favor selecting a small, authorized set of passages over stuffing the corpus. Production RAG splits into an indexing pipeline — parse to Markdown, structure-aware chunking, contextual enrichment, dense and lexical indexing — and a query-time pipeline — query rewriting, hybrid search fused by reciprocal rank fusion, cross-encoder reranking, and grounded citation [Anthropic, 2024; Huyen, 2025]. This course develops all five layers with their governing equations, failure modes, evaluation metrics, and security controls.

**In one sentence:** RAG grounds Large Language Models in external documentation by parsing and chunking documents, enriching chunks with context, indexing them as dense vectors and lexical terms, retrieving and reranking candidates at query time, and citing the passages used.

**If you remember only one thing:** Retrieval quality is bounded by parsing and chunking, rescued by contextual enrichment plus hybrid search and reranking, and verified only by measuring retrieval and generation separately.

## Start here

- [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan (6-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, solo pass checks, AI tutor prompts, and spaced-review tracker.
- [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]] — production defaults, core equations, and a symptom-to-root-cause triage table.
- [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]] — cross-system symptom lookup.
- [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet|AI Engineering Cheat Sheet]] — supporting decision matrices.

## The 60-second mental model

A pretrained LLM is like a brilliant engineer taking a closed-book exam: it reasons well, but it never saw your private documents, its knowledge stopped at the training cutoff, and when it does not know a specific parameter or SLA it guesses plausibly (hallucination).

**RAG turns every query into an open-book exam** by splitting the work into two decoupled pipelines:

1. **Indexing pipeline (offline or incremental sync):** Convert raw documents into clean Markdown, slice them into self-contained chunks (400–700 tokens), prepend contextual headers and metadata such as title, URL, ACL groups, and date, then index each chunk both as a dense embedding vector for meaning and as BM25 lexical terms for exact identifiers.
2. **Retrieval and generation pipeline (runtime per query):** Authenticate the user to build an ACL filter, rewrite and embed the query, fetch 50–150 candidate chunks with hybrid search fused by Reciprocal Rank Fusion, rerank them down to 5–15 passages with a cross-encoder, and pass those passages to the LLM with instructions to answer and cite.

```mermaid
flowchart TB
    subgraph Offline["1. Indexing Pipeline (Offline / Incremental Sync)"]
        D["Raw Documents<br/>(Wiki, Markdown, PDF, Code)"] --> P["Parse and clean<br/>(Preserve headings, tables, code)"]
        P --> C["Structure-aware chunking<br/>(400-700 tokens + parent links)"]
        C --> E["Contextual enrichment<br/>(Metadata header + 50-100 token context)"]
        E --> V["Multi-representation encoding<br/>(Dense vector + BM25 lexical index)"]
        V --> IDX[("Search index<br/>Vectors + full-text + ACL payload")]
    end

    subgraph Online["2. Retrieval and Generation Pipeline (Runtime per Request)"]
        Q["User query + identity"] --> QR["Query transformation<br/>(Condense history · Expand · Embed + ACL filter)"]
        QR -->|"Parallel dense + BM25<br/>with pre-filter"| IDX
        IDX -->|"Top-N per retriever"| FUS["Rank fusion<br/>(Reciprocal Rank Fusion)"]
        FUS -->|"Top 50-150 candidates"| RR["Cross-encoder reranker<br/>(Jointly scores query + chunk)"]
        RR -->|"Top 5-15 grounded chunks"| PR["Grounded prompt assembly<br/>(System rules + XML chunks + query)"]
        PR --> LLM["LLM generation<br/>(Answer + verifiable citations)"]
    end
```

*Figure 1: The two-pipeline RAG architecture. The offline indexing pipeline produces ACL-tagged dense and lexical representations; the online pipeline filters by caller identity, fuses candidates by rank, reranks with a cross-encoder, and generates a cited answer [Lewis et al., 2020; Anthropic, 2024].*

### Core vocabulary in 30 seconds

| Term | Meaning |
|---|---|
| **Parametric memory** | Knowledge baked into model weights during training — static, expensive to update, prone to hallucinating specifics |
| **Non-parametric memory** | External documents passed into the context window at inference time, which is what RAG provides |
| **Chunk** | A self-contained passage of a document, typically 400–700 tokens, indexed as a single retrievable unit |
| **Contextual retrieval** | Prepending a short (50–100 token) document or section summary to each chunk before embedding and BM25 indexing |
| **Embedding (dense vector)** | A unit-normalized vector in a high-dimensional space where semantic relatedness maps to cosine similarity |
| **Matryoshka embeddings (MRL)** | Embeddings trained so early dimensions hold the core signal, enabling safe truncation plus re-normalization [Kusupati et al., 2022] |
| **BM25 (lexical, sparse)** | Exact token matching weighted by term rarity and length-normalized term frequency — essential for error codes, hostnames, SKUs, and acronyms [Robertson & Zaragoza, 2009] |
| **Reciprocal Rank Fusion (RRF)** | Score-scale-independent formula that merges dense and BM25 rankings into one unified order [Cormack et al., 2009] |
| **Cross-encoder reranker** | A second-stage model that jointly attends to query and chunk token by token for higher-precision relevance scoring |
| **RAG Triad and RAGAS** | Frameworks that evaluate retrieval (context recall, context precision) and generation (faithfulness, answer relevancy) separately [Es et al., 2023] |
| **Security trimming (ACLs)** | Pre-filtering the search index by caller identity or group claims so unauthorized chunks never enter the LLM prompt |

## Theme 1 — Foundations and retrieval pipeline

*Turn closed-book generation into grounded open-book generation, then build an index whose chunks remain self-contained and current.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/01_Courses/RAG_Mastery/01_What_RAG_Is_And_Why_It_Exists\|01 — What RAG is and why it exists]] | Explain parametric versus non-parametric memory, BPE tokenization, the "Lost in the Middle" curve, prompt caching, and RAG versus fine-tuning versus long context |
| [[AI/01_Courses/RAG_Mastery/02_Document_Parsing_Chunking_And_Contextual_Retrieval\|02 — Document parsing, chunking, and contextual retrieval]] | Extract clean Markdown from PDFs, wikis, and diagrams; compare six chunking strategies including parent-child and late chunking; apply contextual retrieval [Anthropic, 2024] |

*Table 1: Chapters in Theme 1 — why RAG exists and how the indexing pipeline produces self-contained, contextualized chunks.*

## Theme 2 — Vector search, hybrid retrieval, and ranking

*Map text into geometry, combine semantic recall with lexical precision, fuse ranks without calibration, and rerank for accuracy.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search\|03 — Vector embeddings and similarity search]] | Compute cosine similarity, dot product, and L2 normalization; use Matryoshka dimension reduction; compare dense, sparse, and late-interaction models; tune HNSW and quantization [Malkov & Yashunin, 2016; Kusupati et al., 2022] |
| [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking\|04 — Hybrid retrieval, query rewriting, and reranking]] | Understand BM25 math, calculate Reciprocal Rank Fusion step by step, add cross-encoder reranking, apply query rewriting and HyDE, and compare agentic RAG, CRAG, Self-RAG, and GraphRAG [Robertson & Zaragoza, 2009; Cormack et al., 2009] |

*Table 2: Chapters in Theme 2 — similarity geometry, approximate nearest-neighbor search, lexical scoring, rank fusion, and reranking.*

## Theme 3 — Evaluation and security

*Measure the retriever and generator separately, and enforce authorization before any restricted chunk reaches the model.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security\|05 — RAG evaluation and security]] | Calculate Recall@K, Precision@K, MRR, and NDCG@K; apply RAGAS metrics [Es et al., 2023]; defend against indirect prompt injection and enforce ACL security trimming |

*Table 3: Chapters in Theme 3 — stage-level retrieval and generation metrics, RAGAS diagnostics, and layered RAG security controls.*

```mermaid
flowchart LR
    N1["01 Foundations<br/>and context math"] --> N2["02 Parsing, chunking<br/>and contextual retrieval"]
    N2 --> N3["03 Embeddings,<br/>vectors and HNSW"]
    N3 --> N4["04 Hybrid search,<br/>RRF and reranking"]
    N4 --> N5["05 Evaluation<br/>and security"]
    N5 --> CS["Cheat sheet<br/>and triage"]
```

*Figure 2: The RAG Mastery learning path from Chapter 01 through Chapter 05 into the production cheat sheet and triage runbook.*

## Canonical atomic concepts

- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]]
- [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]

## How this course connects to the rest of Learning/AI

RAG Mastery is the retrieval-context specialization inside the larger AI engineering program. The course index lives at [[AI/00_MOCs/MOC_AI|AI Engineering MOC]], the broader platform lifecycle at [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]], and the agentic consumer of retrieval tools at [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]]. For a parallel treatment of prompting, context construction, and evaluation methodology, see [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering]] by Chip Huyen [Huyen, 2025]. Day-to-day practice is summarized in the [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]] and diagnosed through the [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]].
