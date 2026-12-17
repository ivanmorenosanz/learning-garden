---
tags: [ai, rag, embeddings, vector-search, hybrid-search, learning]
aliases: [RAG, Retrieval-Augmented Generation]
created: 2026-10-28
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide
  - https://www.anthropic.com/research/contextual-retrieval
  - https://developers.openai.com/api/docs/guides/embeddings
  - https://qdrant.tech/documentation/search/hybrid-queries/
  - https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/
  - https://genai.owasp.org/llm-top-10/
---

# Retrieval-Augmented Generation (RAG) & Embeddings

> Up: [[AI/AI|AI index]] · Companion track: [[AI/Agents/Agents|AI Agents & MCP]]

**A complete visual learning path for grounding Large Language Models in external documentation: document parsing, chunking, Contextual Retrieval, vector embeddings, hybrid search (BM25 + dense + RRF), cross-encoder reranking, evaluation (RAGAS), and security.**

---

## The 60-Second Model

A pretrained LLM is like a brilliant engineer taking a **closed-book exam**: it reasons well, but it never saw your private company docs, its knowledge stopped at its training cutoff, and when it doesn't know a specific parameter or SLA, it guesses plausibly (**hallucination**).

**RAG turns every user query into an open-book exam** by splitting the work into two decoupled pipelines:

1. **Indexing Pipeline (Offline / Event-Driven):** Convert raw documents into clean Markdown, slice them into self-contained **chunks** (300–800 tokens), prepend **contextual headers** + metadata (title, URL, ACL groups, date), and index each chunk both as a **dense embedding vector** (for meaning) and as **BM25 lexical terms** (for exact identifiers).
2. **Retrieval & Generation Pipeline (Runtime, per query):** Authenticate the user to build an **ACL security filter**, rewrite/embed the query, fetch the top 50–150 candidate chunks via **Hybrid Search (Dense + BM25 fused with Reciprocal Rank Fusion)**, **rerank** them down to the top 5–15 passages with a **Cross-Encoder**, and pass those passages into the LLM prompt with strict instructions to answer and cite from them.

```mermaid
flowchart TB
    subgraph Offline["1. Indexing Pipeline (Offline / Incremental Sync)"]
        D["Raw Documents<br/>(Wiki, Markdown, PDF, Code)"] --> P["Parse & Clean<br/>(Preserve headings, tables, code)"]
        P --> C["Structure-Aware Chunking<br/>(300–800 tokens + parent links)"]
        C --> E["Contextual Enrichment<br/>(Metadata header + 50–100 token context)"]
        E --> V["Multi-Representation Encoding<br/>(Dense Vector + BM25 Lexical Index)"]
        V --> IDX[("Search Index<br/>Vectors + Full-Text + ACL Payload")]
    end

    subgraph Online["2. Retrieval & Generation Pipeline (Runtime per Request)"]
        Q["User Query + Identity"] --> QR["Query Transformation<br/>(Condense history · Expand · Embed + ACL Filter)"]
        QR -->|"Parallel Dense + BM25<br/>with Pre-Filter"| IDX
        IDX -->|"Top-N per retriever"| FUS["Rank Fusion<br/>(Reciprocal Rank Fusion — RRF)"]
        FUS -->|"Top 50–150 candidates"| RR["Cross-Encoder Reranker<br/>(Jointly scores Query + Chunk)"]
        RR -->|"Top 5–15 grounded chunks"| PR["Grounded Prompt Assembly<br/>(System Rules + XML Chunks + Query)"]
        PR --> LLM["LLM Generation<br/>(Answer + Verifiable Citations)"]
    end
```

---

## Learning Path

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[AI/RAG/01_What_RAG_Is_And_Why_It_Exists\|01 — What RAG is and why it exists]] | 15 min | Explain parametric vs. non-parametric memory, BPE tokenization, the "Lost in the Middle" curve, Prompt Caching (KV cache), and RAG vs. Fine-Tuning vs. Long Context |
| 2 | [[AI/RAG/02_Document_Parsing_Chunking_And_Contextual_Retrieval\|02 — Document parsing, chunking & Contextual Retrieval]] | 25 min | Extract clean Markdown from PDFs/wikis/diagrams, compare 6 chunking strategies (including Parent-Child & Late Chunking), and apply Anthropic's Contextual Retrieval |
| 3 | [[AI/RAG/03_Vector_Embeddings_And_Similarity_Search\|03 — Vector embeddings and similarity search]] | 25 min | Compute Cosine Similarity, Dot Product, and L2 normalization by hand; use Matryoshka dimension reduction; compare Dense, Sparse (SPLADE), and Late-Interaction (ColBERT); tune HNSW & quantization |
| 4 | [[AI/RAG/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking\|04 — Hybrid retrieval, query rewriting & reranking]] | 25 min | Understand BM25 math, calculate Reciprocal Rank Fusion (RRF) step-by-step, add Cross-Encoder reranking, apply query rewriting/decomposition/HyDE, and compare Agentic RAG, CRAG, Self-RAG & GraphRAG |
| 5 | [[AI/RAG/05_RAG_Evaluation_And_Security\|05 — RAG evaluation and security]] | 20 min | Calculate Recall@K, Precision@K, MRR, NDCG, and the 4 RAGAS metrics; defend against Indirect Prompt Injection (OWASP LLM01) and enforce ACL Security Trimming (LLM08) |
| 6 | [[AI/RAG/06_Cheat_Sheet_And_Troubleshooting\|06 — Cheat sheet and troubleshooting]] | 5 min | Review recommended production defaults, core formulas, and a 12-symptom RAG diagnostic triage table |

```mermaid
flowchart LR
    N1["01 Foundations<br/>& Context Math"] --> N2["02 Parsing, Chunking<br/>& Contextual Retrieval"]
    N2 --> N3["03 Embeddings,<br/>Vectors & HNSW"]
    N3 --> N4["04 Hybrid Search,<br/>RRF & Reranking"]
    N4 --> N5["05 Evaluation (RAGAS)<br/>& Security (ACLs)"]
    N5 --> N6["06 Cheat Sheet &<br/>Triage Matrix"]
```

---

## Core Vocabulary in 30 Seconds

| Term | Meaning |
|---|---|
| **Parametric memory** | Knowledge baked into LLM weights during training — static, expensive to update, prone to hallucinating specifics |
| **Non-parametric memory** | External documents passed into the context window at inference time (what RAG provides) |
| **Chunk** | A self-contained passage of a document (typically 300–800 tokens) indexed as a single retrievable unit |
| **Contextual Retrieval** | Prepending a short (50–100 token) document/section situational summary to each chunk before embedding and BM25 indexing (cuts retrieval failure rate by 49–67%) |
| **Embedding (Dense Vector)** | A unit-normalized vector $\mathbf{v} \in \mathbb{R}^d$ ($d=1024\text{–}3072$) where semantic relatedness maps to cosine similarity ($\mathbf{q}\cdot\mathbf{d}$) |
| **Matryoshka Embeddings (MRL)** | Embeddings trained so early dimensions (e.g. first 256 or 1024 floats) hold the core signal, allowing safe truncation + L2 re-normalization |
| **BM25 (Lexical / Sparse)** | Exact token matching weighted by term rarity (IDF) and length-normalized term frequency — essential for error codes, hostnames, SKUs, and acronyms |
| **Reciprocal Rank Fusion (RRF)** | Score-scale-independent formula $\sum \frac{1}{k + \text{rank}_i(d)}$ that merges dense vector rankings and BM25 rankings into one unified order |
| **Cross-Encoder Reranker** | A second-stage model that jointly attends to `(query, chunk)` token-by-token to score true relevance with much higher precision than single-vector similarity |
| **RAG Triad / RAGAS** | Evaluating retrieval (**Context Recall**, **Context Precision**) and generation (**Faithfulness**, **Answer Relevancy**) separately |
| **Security Trimming (ACLs)** | Pre-filtering the search index by the caller's identity/group claims so unauthorized chunks never enter the LLM prompt |
