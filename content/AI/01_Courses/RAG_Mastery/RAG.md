---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Microsoft Azure Architecture Center — Design and Develop a RAG Solution"
  - "Anthropic — Contextual Retrieval"
  - "OpenAI — Embeddings guide"
  - "Qdrant — Hybrid queries documentation"
  - "RAGAS — Available metrics"
  - "OWASP Top 10 for LLM Applications (2025)"
aliases: [RAG, Retrieval-Augmented Generation]
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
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
updated: 2026-12-22
---

# Retrieval-Augmented Generation (RAG) Mastery

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Related course: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]]

**In one sentence:** RAG grounds Large Language Models in external documentation by parsing and chunking documents, enriching chunks with context, indexing them as dense vectors and lexical terms, retrieving and reranking candidates at query time, and citing the passages used.

## The 60-second model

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

## Learning path

| # | Chapter | Time | You will be able to |
|---:|---|---:|---|
| 1 | [[AI/01_Courses/RAG_Mastery/01_What_RAG_Is_And_Why_It_Exists\|01 — What RAG is and why it exists]] | 15 min | Explain parametric versus non-parametric memory, BPE tokenization, the "Lost in the Middle" curve, prompt caching, and RAG versus fine-tuning versus long context |
| 2 | [[AI/01_Courses/RAG_Mastery/02_Document_Parsing_Chunking_And_Contextual_Retrieval\|02 — Document parsing, chunking, and contextual retrieval]] | 25 min | Extract clean Markdown from PDFs, wikis, and diagrams; compare six chunking strategies including parent-child and late chunking; apply contextual retrieval |
| 3 | [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search\|03 — Vector embeddings and similarity search]] | 25 min | Compute cosine similarity, dot product, and L2 normalization; use Matryoshka dimension reduction; compare dense, sparse, and late-interaction models; tune HNSW and quantization |
| 4 | [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking\|04 — Hybrid retrieval, query rewriting, and reranking]] | 25 min | Understand BM25 math, calculate Reciprocal Rank Fusion step by step, add cross-encoder reranking, apply query rewriting and HyDE, and compare agentic RAG, CRAG, Self-RAG, and GraphRAG |
| 5 | [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security\|05 — RAG evaluation and security]] | 20 min | Calculate Recall@K, Precision@K, MRR, and NDCG; apply RAGAS metrics; defend against indirect prompt injection and enforce ACL security trimming |

```mermaid
flowchart LR
    N1["01 Foundations<br/>and context math"] --> N2["02 Parsing, chunking<br/>and contextual retrieval"]
    N2 --> N3["03 Embeddings,<br/>vectors and HNSW"]
    N3 --> N4["04 Hybrid search,<br/>RRF and reranking"]
    N4 --> N5["05 Evaluation<br/>and security"]
    N5 --> CS["Cheat sheet<br/>and triage"]
```

## Core vocabulary in 30 seconds

| Term | Meaning |
|---|---|
| **Parametric memory** | Knowledge baked into model weights during training — static, expensive to update, prone to hallucinating specifics |
| **Non-parametric memory** | External documents passed into the context window at inference time, which is what RAG provides |
| **Chunk** | A self-contained passage of a document, typically 400–700 tokens, indexed as a single retrievable unit |
| **Contextual retrieval** | Prepending a short (50–100 token) document or section summary to each chunk before embedding and BM25 indexing |
| **Embedding (dense vector)** | A unit-normalized vector in a high-dimensional space where semantic relatedness maps to cosine similarity |
| **Matryoshka embeddings (MRL)** | Embeddings trained so early dimensions hold the core signal, enabling safe truncation plus re-normalization |
| **BM25 (lexical, sparse)** | Exact token matching weighted by term rarity and length-normalized term frequency — essential for error codes, hostnames, SKUs, and acronyms |
| **Reciprocal Rank Fusion (RRF)** | Score-scale-independent formula that merges dense and BM25 rankings into one unified order |
| **Cross-encoder reranker** | A second-stage model that jointly attends to query and chunk token by token for higher-precision relevance scoring |
| **RAG Triad and RAGAS** | Frameworks that evaluate retrieval (context recall, context precision) and generation (faithfulness, answer relevancy) separately |
| **Security trimming (ACLs)** | Pre-filtering the search index by caller identity or group claims so unauthorized chunks never enter the LLM prompt |

## Canonical atoms referenced in this course

- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]]
- [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]

## Cheat sheet and practice

- [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]] — production defaults, core equations, and a symptom-to-root-cause triage table.
- [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]] — cross-system symptom lookup.
- [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet|AI Engineering Cheat Sheet]] — supporting decision matrices.
