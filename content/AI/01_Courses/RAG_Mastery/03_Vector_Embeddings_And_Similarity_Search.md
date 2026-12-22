---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "OpenAI — Vector Embeddings Guide"
  - "Microsoft Azure Architecture Center — RAG Generate Embeddings Phase"
  - "Qdrant — How to Choose an Embedding Model"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
tags:
  - ai
  - ai-engineering
  - course
  - rag
  - embeddings
  - vector-search
  - hnsw
created: 2026-12-22
updated: 2026-12-22
---

# 03 — Vector Embeddings and Similarity Search

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] · Prev: [[AI/01_Courses/RAG_Mastery/02_Document_Parsing_Chunking_And_Contextual_Retrieval|02 — Document parsing, chunking, and contextual retrieval]] · Next: [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 — Hybrid retrieval, query rewriting, and reranking]]

**In one sentence:** Embedding models map text into vectors where semantic relatedness becomes geometry, so understanding normalization, dimension reduction, indexing, and pre-filtering is essential to reliable retrieval.

## Chapter objective

By the end of this chapter you will be able to:

- Explain how contrastive training shapes embedding geometry and why models cannot be mixed.
- Compute dot product, cosine similarity, and Euclidean distance, and explain why L2 normalization unifies ranking.
- Use Matryoshka dimension truncation safely and re-normalize when slicing in code.
- Compare dense, sparse, late-interaction, and cross-encoder architectures by storage and query cost.
- Tune HNSW, quantization, and pre-filtering for latency, recall, and memory.

## Prerequisites

- Completed [[AI/01_Courses/RAG_Mastery/02_Document_Parsing_Chunking_And_Contextual_Retrieval|Chapter 02 — Document parsing, chunking, and contextual retrieval]].
- Read [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]] for the full worked math, benchmark tables, and index parameter reference.
- Review [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]] for how embeddings relate to tokenization.

## Guided walkthrough

An embedding model is typically a bidirectional transformer encoder trained with contrastive learning over many pairs of queries and relevant passages. It maps variable-length text into a fixed-length vector so that a question and its true answer point in nearly the same direction, while unrelated passages become nearly orthogonal.

### Key idea 1 — Coordinate spaces are model-specific

Dimension 42 of one embedding model has no mathematical relationship to dimension 42 of another model or dimension setting. Always embed queries with the exact same model, version, and dimension setting used for the document chunks. Switching models requires re-embedding the entire index. The full model notes live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]].

### Key idea 2 — Similarity math by hand

| Metric | Equation | Range | What it measures |
|---|---|---|---|
| **Dot product** | $\mathbf{q} \cdot \mathbf{d} = \sum_i q_i d_i$ | Unbounded, or [-1, 1] when unit-normalized | Sum of element-wise products, scaled by vector lengths and angle |
| **Cosine similarity** | $\cos\theta = \frac{\mathbf{q}\cdot\mathbf{d}}{\|\mathbf{q}\|_2 \|\mathbf{d}\|_2}$ | [-1, 1] | Angle between vectors, independent of length |
| **Euclidean distance (L2)** | $\sqrt{\sum_i (q_i - d_i)^2}$ | [0, infinity) | Straight-line distance; smaller is closer |

Consider three-dimensional unit-normalized vectors: query $\mathbf{q} = [0.60, 0.80, 0.00]$ for *"restart stalled maintenance job"*; chunk A $\mathbf{d}_A = [0.64, 0.76, 0.114]$ for *"procedure to relaunch a frozen background task"*; and unrelated chunk B $\mathbf{d}_B = [-0.10, 0.20, 0.975]$ for *"monthly billing report schedule"*.

- $\mathbf{q} \cdot \mathbf{d}_A = 0.384 + 0.608 + 0 = 0.992$ (about 7.3 degrees, strong match).
- $\mathbf{q} \cdot \mathbf{d}_B = -0.060 + 0.160 + 0 = 0.100$ (about 84.3 degrees, nearly orthogonal).

Because both vectors have unit length, cosine similarity equals the dot product, and squared Euclidean distance equals $2(1 - \cos\theta)$. For chunk A, distance is about 0.126; for chunk B, about 1.342. This is why unit-normalized stores can rank with the fastest dot product while producing the same order as cosine and L2.

### Key idea 3 — Matryoshka dimensions and normalization

Matryoshka Representation Learning trains nested prefixes of the vector with the contrastive objective, so a full 3072-dimensional vector can be truncated to 1024 or 256 dimensions with small quality loss. Passing a `dimensions` parameter to a hosted API returns an already normalized truncated vector. If you slice a vector in code, you must divide by the norm of the slice before storing or comparing it.

The benchmark table comparing older and newer embedding models is a historical snapshot. Use it to understand the shape of the trade-off — an intermediate dimension often keeps almost all quality at a fraction of RAM — and re-benchmark with current models.

> [!question]- Think first: You slice a stored 3072-dimensional vector to its first 1024 values in application code and then use dot product. What went wrong?
> The slice is no longer unit length, so dot products are no longer cosine similarities and scores become incomparable across chunks. Re-normalize the slice before scoring.

### Key idea 4 — Four retrieval architectures

| Architecture | What is stored | Query-time compute | Strength | Limitation |
|---|---|---|---|---|
| **Dense bi-encoder** | One dense vector per chunk | One query embedding plus approximate nearest-neighbor search | Fast at million-chunk scale; matches paraphrases and cross-lingual queries | Compresses a whole chunk into one vector; weak on unseen exact strings |
| **Lexical or sparse** | Inverted index of token weights | Fast inverted-list lookup | Exact matches on error codes, hostnames, ticket IDs, acronyms | Classic BM25 misses synonyms; learned sparse adds term expansion |
| **Late interaction** | One small vector per token | MaxSim over token pairs | Token-level precision without full cross-attention | Much larger storage; best as a second-stage reranker |
| **Cross-encoder** | Nothing precomputed | Full transformer pass over query and chunk pairs | Highest precision; understands negation and ordering | Too slow for large candidate sets; must follow stage-one retrieval |

The Cross-Encoder reranker is covered in the next chapter; dense and sparse retrieval combine there through Reciprocal Rank Fusion.

### Key idea 5 — HNSW, quantization, and pre-filtering

Hierarchical Navigable Small World graphs find near neighbors through a layered proximity graph: sparse top layers take long jumps, and the dense bottom layer searches locally. Three parameters matter: `M` for edges per node, `efConstruction` for graph build beam width, and `efSearch` for query beam width. Raise `efSearch` if recall against exact brute force falls below target.

Quantization reduces memory: scalar quantization to int8 cuts RAM about 4x with small recall loss, and binary quantization cuts about 32x for very fast approximate comparisons, usually paired with oversampling and rescoring using full-precision vectors from disk.

Pre-filtering is required for multi-tenant safety. If a user's allowed groups cover 5% of the index, post-filtering after a global search may return one result or none because unauthorized chunks consumed the top-K slots. Filterable HNSW evaluates metadata predicates during traversal or falls back to an exact filtered scan, guaranteeing the top-K authorized chunks.

```mermaid
flowchart LR
    Q["Query"] --> E1["Embedding model"] --> VQ["Query vector"]
    D["Chunk"] --> E2["Embedding model"] --> VD["Chunk vectors + ACL payload"]
    VQ --> HNSW{"Filterable HNSW<br/>pre-filter allowed_groups"}
    VD --> HNSW
    HNSW --> RES["Top-K authorized candidates"]
    RES --> RR["Cross-encoder reranker<br/>(next chapter)"]
```

> [!question]- Think first: A filtered query returns only 1 of 20 matching documents after a recent multi-tenant rollout. What is the likely cause?
> Post-filtering after an unfiltered global search discarded unauthorized chunks from the top-K. Enable filterable HNSW or pre-filtering on the ACL payload field.

## Practical application

Compute cosine similarity and L2 distance by hand for two toy unit vectors, then normalize a sliced vector in Python and verify that dot product matches cosine similarity.

```python
import numpy as np
q = np.array([0.60, 0.80, 0.00])
d = np.array([0.64, 0.76, 0.114])
d_unit = d / np.linalg.norm(d)
print(q @ d_unit, np.linalg.norm(q - d_unit))
```

A correct result shows a score near 0.992 and a small distance, and the re-normalized slice has norm 1.0. A failing result compares a sliced but non-normalized vector or uses vectors from two different embedding models.

## Active recall

**Question 1:** Why do cosine similarity, dot product, and L2 give the same ranking for unit-normalized vectors?

> [!info]- Solution
> **Answer:** Because unit length removes magnitude from the dot product and makes squared L2 a monotone function of cosine similarity.
>
> **Why:** With norms equal to one, $\cos\theta = q \cdot d$ and $\|q-d\|^2 = 2(1-\cos\theta)$, so all three orders coincide.

**Question 2:** What happens if you query with a different embedding model than the one used to index chunks?

> [!info]- Solution
> **Answer:** The vectors live in unrelated coordinate spaces, so similarity scores become meaningless.
>
> **Why:** Each model learns its own geometry; any model or dimension change requires re-embedding the whole corpus.

**Question 3:** Why is post-filtering dangerous in a multi-tenant index?

> [!info]- Solution
> **Answer:** Unauthorized chunks can fill the top-K slots and be discarded afterward, leaving too few or zero authorized results.
>
> **Why:** Pre-filtering guarantees the full authorized top-K, and it also prevents restricted data from ever being scored for the wrong user.

**Question 4:** What are the storage and precision trade-offs of a cross-encoder compared with a dense bi-encoder?

> [!info]- Solution
> **Answer:** A cross-encoder stores nothing but costs a full forward pass per query-chunk pair; a bi-encoder stores one vector per chunk and answers in milliseconds.
>
> **Why:** Cross-attention gives higher precision, so it is used to rerank a small candidate set retrieved by the fast stage.

## Further investigation

- Canonical mechanics: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]].
- Next chapter: [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 — Hybrid retrieval, query rewriting, and reranking]].
- Foundations: [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]].
- Cross-domain notes: [[Nutanix/AAPM/06_Flow_Network_Security|Flow Network Security]] for isolation analogies, and [[Self-Hosting/03_Docker_Containers_and_Networking|Docker, Containers, and Networking]] for vector database deployment.

## Technical rigor note

> [!warning] Technical rigor note
> The embedding benchmark table in the original chapter compares specific 2024–2025 model generations and should be treated as a historical snapshot rather than current guidance. Verify model quality, dimension options, multilingual performance, and pricing against live benchmarks and provider documentation before selecting a model. The worked vector example was rewritten to use a generic maintenance-job scenario.
