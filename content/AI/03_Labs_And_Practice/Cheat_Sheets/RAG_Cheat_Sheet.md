---
type: lab
domain: AI
level: intermediate
status: consolidated
sources:
  - "https://www.anthropic.com/research/contextual-retrieval"
  - "https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide"
  - "https://qdrant.tech/documentation/search/hybrid-queries/"
  - "https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]"
  - "[[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
tags:
  - ai
  - rag
  - embeddings
  - cheat-sheet
  - retrieval
created: 2026-12-22
updated: 2026-12-22
---

# RAG Cheat Sheet

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] · Triage: [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]

**In one sentence:** A five-minute desk reference for the production baseline numbers and core equations of a grounded RAG pipeline over technical documentation.

**If you remember only one thing:** Start from proven baselines before sweeping hyperparameters, and change one retrieval stage at a time while measuring recall, precision, and faithfulness on a fixed golden set.

## 1. Recommended Production Baseline Numbers

When starting a new RAG system over technical documentation, use these proven baseline settings before sweeping hyperparameters:

| Stage | Parameter | Recommended Baseline | Notes |
|---|---|---|---|
| **Parsing** | Intermediate format | **GitHub-Flavored Markdown** | Preserve `#..####` headings, pipe tables, callouts, and fenced code blocks |
| **Chunking** | Target chunk size | **400–700 tokens** (ceiling `1,000`) | Measure with `tiktoken` / model tokenizer, never character count |
| **Chunking** | Chunk overlap | **10–15% (~50–80 tokens)** | Applied only when a single section exceeds the token ceiling |
| **Enrichment** | Prepended context | **Metadata Header + 50–100 tok Contextual Summary** | Prepend to **both** the dense embedding input and the BM25 index text |
| **Embeddings** | Model & Dimensions | `text-embedding-3-large` (`1024d`) or `BAAI/bge-m3` (`1024d`) | Ensure vectors are **L2-normalized** ($\|\mathbf{v}\|_2 = 1.0$) |
| **Vector Index** | HNSW parameters | `M = 16`, `efConstruction = 128`, `efSearch = 64` | Enable **filterable HNSW / payload indexes** on `allowed_groups`, `status`, `doc_id` |
| **Stage 1 Retrieval** | Hybrid prefetch depth | **Top 50 Dense + Top 50 BM25** | Pre-filtered by `allowed_groups`; fused via **Reciprocal Rank Fusion ($k=60$)** |
| **Stage 2 Reranking** | Cross-Encoder Reranker | **Top 50 RRF → Top 8–15 chunks** | Apply a minimum reranker score floor to drop irrelevant tail chunks |
| **Generation** | LLM Temperature | **`0.0` – `0.1`** | Keeps factual synthesis and inline citations deterministic |
| **Evaluation Gates** | RAGAS Pass Thresholds | **Recall $\ge 0.85$ · Precision $\ge 0.80$ · Faithfulness $\ge 0.95$** | Run automatically on a 50–100 question Golden Dataset before deploying changes |

---

## 2. Core Equations at a Glance

| Equation Name | Formula | Key Insight |
|---|---|---|
| **L2 Unit Normalization** | $$\hat{\mathbf{v}} = \frac{\mathbf{v}}{\sqrt{\sum_{i=1}^{d} v_i^2}}$$ | Once $\|\hat{\mathbf{q}}\|_2 = \|\hat{\mathbf{d}}\|_2 = 1$, **Cosine Similarity = Dot Product**: $\cos(\theta) = \hat{\mathbf{q}} \cdot \hat{\mathbf{d}}$ |
| **Reciprocal Rank Fusion (RRF)** | $$\text{RRF}(d) = \sum_{m \in \text{retrievers}} \frac{1}{60 + \text{rank}_m(d)}$$ | Combines Dense and BM25 rankings without needing to normalize incompatible raw score scales |
| **Context Recall (RAGAS)** | $$\frac{\text{Reference claims supported by retrieved chunks } C}{\text{Total claims in reference answer}}$$ | Measures **retriever coverage** (did the right chunks reach the prompt?) |
| **Faithfulness (RAGAS)** | $$\frac{\text{Generated answer claims supported by } C}{\text{Total claims in generated answer}}$$ | Measures **generator groundedness** (did the LLM stick strictly to the chunks?) |

## 3. Diagnostic triage

Use the unified [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]] for every RAG symptom, from exact-identifier misses and chunk truncation to stale index entries, ranking cutoffs, ACL-filtered searches, and architecture-boundary questions. Each row carries a stable `AI-TR` identifier, the root cause, a verification step, and the concrete fix.

## Related notes

- **RAG course:** [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]
- **Atomic concepts:** [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]] · [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]] · [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]] · [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]
- **Routing and safety:** [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]] · [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]
