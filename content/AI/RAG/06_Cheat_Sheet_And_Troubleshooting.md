---
tags: [ai, rag, embeddings, cheat-sheet, troubleshooting, learning]
created: 2026-10-28
updated: 2026-12-17
source:
  - https://www.anthropic.com/research/contextual-retrieval
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide
  - https://qdrant.tech/documentation/search/hybrid-queries/
  - https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/
---

# 06 — RAG Cheat Sheet and Troubleshooting

> Up: [[AI/RAG/RAG|RAG & Embeddings index]] · Previous: [[AI/RAG/05_RAG_Evaluation_And_Security|05 — RAG evaluation & security]] · Companion track: [[AI/Agents/Agents|AI Agents & MCP]]

A 5-minute reference for recommended production defaults, core equations, and a **Symptom → Root Cause → Fix** diagnostic map.

---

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

---

## 3. Diagnostic Triage Map: Symptom → Root Cause → Fix

When your chatbot gives a wrong, incomplete, or slow answer, inspect the request trace and match the symptom below:

| # | Observed Symptom | Where It Failed | Most Likely Root Cause | Concrete Fix |
|---|---|---|---|---|
| **1** | Bot misses queries containing exact error codes (`0x80070005`), hostnames (`APP-SRV-01`), or ticket IDs (`INC-3908`) | **Stage 1: Retriever** | Using dense vector search alone (single vector averages out rare strings) | Enable **Hybrid Search (Dense + BM25)** fused with **RRF** ([[AI/RAG/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking\|Note 04]]) |
| **2** | Right chunk exists in DB, but wasn't retrieved because the chunk only says *"it"* or *"run the command"* without naming the system | **Stage 0: Chunking / Enrichment** | Context loss in isolated chunk | Prepend deterministic `[Title \| Section \| Scope]` header + **Contextual Retrieval** 50–100 token summary before embedding & BM25 ([[AI/RAG/02_Document_Parsing_Chunking_And_Contextual_Retrieval\|Note 02]]) |
| **3** | Bot retrieves the start of a troubleshooting guide (Steps 1–3) but cuts off Steps 4–7 | **Stage 0: Chunking** | Chunk size too small or split mid-procedure | Switch to **Structure-Aware Header Splitting** or **Parent-Child (Small-to-Big)** retrieval returning the full parent section |
| **4** | Answers derived from Markdown/PDF tables have scrambled columns or wrong port numbers | **Stage 0: Parsing / Chunking** | PDF parser read across columns, or chunker sliced a table without repeating headers | Parse with **Docling / Azure Document Intelligence**; keep tables atomic or repeat `\| Col1 \| Col2 \|` header on every table sub-chunk |
| **5** | User asks a follow-up (*"What about for Tenant-B?"*) and retrieval returns random chunks | **Query Processing** | Raw follow-up passed directly to vector search without conversation context | Add **Conversational Query Condensing** before retrieval to rewrite follow-ups into standalone queries |
| **6** | User asks in Spanish (`"¿Cómo funciona...?"`) and bot misses English documentation | **Embedding Model** | Monolingual English embedding model used | Use a strong multilingual embedding model (`text-embedding-3-large` or `BAAI/bge-m3`) + multilingual reranker |
| **7** | Right chunk was retrieved at Rank #18 in RRF, so it didn't make the Top-5 prompt cutoff | **Stage 2: Ranking** | No reranker, or `top_k` too small | Add a **Cross-Encoder Reranker** over the Top 50–100 RRF candidates and pass Top 8–15 to the LLM |
| **8** | Filtered query (`allowed_groups = ["grp-tenant-a"]`) returns 0 or 1 result even though 20 matching docs exist | **Vector Index** | Vector DB is doing naive **post-filtering** after global HNSW search | Enable **Pre-Filtering / Filterable HNSW** (payload index on `allowed_groups`) ([[AI/RAG/03_Vector_Embeddings_And_Similarity_Search\|Note 03]]) |
| **9** | Bot quotes an outdated procedure from a deleted or shortened section of a wiki page | **Index Sync** | Upsert updated chunks #0..#5 but left old tail chunks #6..#9 in the DB | Always **`DELETE WHERE doc_id = X`** before inserting new chunks on document update |
| **10** | Retrieved chunks are empty/irrelevant, yet the bot still invents a confident answer | **Generator / Prompt** | System prompt lacks an explicit abstention contract, or temperature is too high | Enforce strict abstention rule in `<system_instructions>`, set `temperature = 0.0`, and drop chunks below reranker score floor |
| **11** | Bot blends an old 2023 doc and a new 2026 doc into a contradictory answer | **Enrichment / Ranking** | Both docs retrieved with equal weight; LLM not told which is newer | Filter `status == "active"`, apply recency score boosting on `updated_at`, and display `Updated: YYYY-MM-DD` inside every `<doc>` header |
| **12** | Bot fails on *"What are the main themes across all 300 incident reports?"* or *"What is the live count of users right now?"* | **Architecture Boundary** | Using vector top-$K$ for a global corpus aggregation or live transactional query | Use **[[AI/Agents/MCP\|MCP Tools]]** (SQL/API) for live counts and structured aggregations, or **GraphRAG** for corpus-wide community summaries |

---

## Related Notes

- **RAG Learning Path:** [[AI/RAG/RAG|RAG Index]] · [[AI/RAG/01_What_RAG_Is_And_Why_It_Exists|01 Foundations]] · [[AI/RAG/02_Document_Parsing_Chunking_And_Contextual_Retrieval|02 Chunking]] · [[AI/RAG/03_Vector_Embeddings_And_Similarity_Search|03 Embeddings]] · [[AI/RAG/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 Hybrid & Reranking]] · [[AI/RAG/05_RAG_Evaluation_And_Security|05 Evals & Security]]
- **Agents & MCP Path:** [[AI/Agents/Agents|AI Agents & Workflows]] · [[AI/Agents/MCP|MCP — Model Context Protocol]] · [[AI/Agents/Code Mode vs MCP|Code Mode vs MCP]]
