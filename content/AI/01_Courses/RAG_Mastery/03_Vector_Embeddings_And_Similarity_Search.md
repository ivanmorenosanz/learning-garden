---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Malkov & Yashunin (2016) — Efficient and Robust Approximate Nearest Neighbor Search Using HNSW Graphs"
  - "Kusupati et al. (2022) — Matryoshka Representation Learning"
  - "Chip Huyen (2025) — AI Engineering: Building Applications with Foundation Models"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]]"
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
updated: 2026-12-24
---

# 03 — Vector embeddings and similarity search

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Theme: [[AI/01_Courses/RAG_Mastery/RAG#Theme 2 — Vector search, hybrid retrieval, and ranking|Theme 2 — Vector search, hybrid retrieval, and ranking]] · Prev: [[AI/01_Courses/RAG_Mastery/02_Document_Parsing_Chunking_And_Contextual_Retrieval|02 — Document parsing, chunking, and contextual retrieval]] · Next: [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 — Hybrid retrieval, query rewriting, and reranking]]

> [!abstract] Abstract
> Dense retrieval maps queries and chunks into a shared high-dimensional vector space where semantic relatedness becomes geometric proximity, enabling approximate nearest-neighbor search over millions of chunks in milliseconds [1][3]. Similarity scoring is governed by dot product, cosine similarity, and Euclidean distance, which induce identical rankings once vectors are L2-normalized, while Matryoshka Representation Learning trains nested prefixes so a single embedding can be truncated and re-normalized to trade a small quality loss for large memory savings [2]. Approximate search relies on Hierarchical Navigable Small World graphs whose recall–latency trade-off is controlled by `M`, `efConstruction`, and `efSearch`, and whose safety in multi-tenant systems depends on pre-filtering metadata before top-K selection rather than discarding unauthorized results afterward [1][3]. This chapter derives the similarity math with worked numbers, compares four retrieval architectures, and tunes HNSW, quantization, and ACL pre-filtering.

**In one sentence:** Embedding models map text into vectors where semantic relatedness becomes geometry, so understanding normalization, dimension reduction, indexing, and pre-filtering is essential to reliable retrieval.

**If you remember only one thing:** Normalize vectors so cosine, dot product, and L2 agree, and always pre-filter by ACL metadata inside the index so unauthorized chunks never consume top-K slots.

> [!info] New to vector embeddings?
> Imagine turning every paragraph into an arrow starting from the origin. An arrow for "reset the frozen background job" and an arrow for "relaunch a stalled maintenance task" point almost the same direction, even though they share no words, while an arrow for "monthly billing schedule" points nearly perpendicular. An embedding model learns where to point the arrows; similarity math measures the angle.

```mermaid
flowchart LR
    Q["User query"] --> E1["Embedding model"]
    D["Chunk text"] --> E2["Embedding model"]
    E1 --> VQ["Query vector"]
    E2 --> VD["Chunk vectors + ACL payload"]
    VQ --> HNSW{"Filterable HNSW<br/>pre-filter allowed_groups"}
    VD --> HNSW
    HNSW --> RES["Top-K authorized candidates"]
    RES --> RR["Cross-encoder reranker<br/>(next chapter)"]
```

*Figure 1: Dense retrieval with pre-filtering. Query and chunks pass through the same embedding model, and the approximate nearest-neighbor index filters by caller metadata before returning top-K candidates to the reranking stage [1][3].*

## 1. Coordinate spaces are model-specific

An embedding model is typically a bidirectional transformer encoder trained with contrastive learning over many pairs of queries and relevant passages. It maps variable-length text into a fixed-length vector so that a question and its true answer point in nearly the same direction, while unrelated passages become nearly orthogonal.

Dimension 42 of one embedding model has no mathematical relationship to dimension 42 of another model or dimension setting. Always embed queries with the exact same model, version, and dimension setting used for the document chunks. Switching models requires re-embedding the entire index. The full model notes live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]].

> [!question]- Think first: A team upgrades from model A to a newer model B for query embedding but keeps chunks embedded with model A to save re-indexing time. What happens to retrieval?
> **Solution:** Scores become meaningless because model A and model B learn unrelated coordinate spaces. Any embedding model, version, or dimension change requires re-embedding every chunk before serving queries with the new model.

## 2. Similarity math by hand

| Metric | Equation | Range | What it measures |
|---|---|---|---|
| **Dot product** | $\mathbf{q} \cdot \mathbf{d} = \sum_i q_i d_i$ | Unbounded, or [-1, 1] when unit-normalized | Sum of element-wise products, scaled by vector lengths and angle |
| **Cosine similarity** | $\cos\theta = \frac{\mathbf{q}\cdot\mathbf{d}}{\|\mathbf{q}\|_2 \|\mathbf{d}\|_2}$ | [-1, 1] | Angle between vectors, independent of length |
| **Euclidean distance (L2)** | $\sqrt{\sum_i (q_i - d_i)^2}$ | [0, infinity) | Straight-line distance; smaller is closer |

*Table 1: The three standard similarity metrics for dense retrieval. With unit-normalized vectors, cosine similarity equals the dot product and squared L2 distance is a monotone function of cosine similarity.*

Formally, cosine similarity normalizes the dot product by both vector norms:

$$\cos(\mathbf{q}, \mathbf{d}) = \frac{\mathbf{q} \cdot \mathbf{d}}{\|\mathbf{q}\|_2 \, \|\mathbf{d}\|_2} = \frac{\sum_{i=1}^{D} q_i d_i}{\sqrt{\sum_{i=1}^{D} q_i^2}\,\sqrt{\sum_{i=1}^{D} d_i^2}}$$

where:

- $\mathbf{q}, \mathbf{d} \in \mathbb{R}^{D}$ are the query and chunk embeddings in dimension $D$;
- $q_i, d_i$ are their $i$-th coordinates;
- $\|\mathbf{q}\|_2, \|\mathbf{d}\|_2$ are their Euclidean norms;
- $\theta$ is the angle between the two vectors.

Consider three-dimensional unit-normalized vectors: query $\mathbf{q} = [0.60, 0.80, 0.00]$ for *"restart stalled maintenance job"*; chunk A $\mathbf{d}_A = [0.64, 0.76, 0.114]$ for *"procedure to relaunch a frozen background task"*; and unrelated chunk B $\mathbf{d}_B = [-0.10, 0.20, 0.975]$ for *"monthly billing report schedule"*.

- $\mathbf{q} \cdot \mathbf{d}_A = 0.384 + 0.608 + 0 = 0.992$ (about 7.3 degrees, strong match).
- $\mathbf{q} \cdot \mathbf{d}_B = -0.060 + 0.160 + 0 = 0.100$ (about 84.3 degrees, nearly orthogonal).

Because both vectors have unit length, cosine similarity equals the dot product, and squared Euclidean distance equals $2(1 - \cos\theta)$. For chunk A, distance is about 0.126; for chunk B, about 1.342:

$$\|\mathbf{q} - \mathbf{d}\|_2^2 = \|\mathbf{q}\|_2^2 + \|\mathbf{d}\|_2^2 - 2\,\mathbf{q}\cdot\mathbf{d} = 2 - 2\cos\theta \quad \text{when } \|\mathbf{q}\|_2 = \|\mathbf{d}\|_2 = 1$$

This is why unit-normalized stores can rank with the fastest dot product while producing the same order as cosine and L2.

> [!question]- Think first: Why do cosine similarity, dot product, and L2 give the same ranking for unit-normalized vectors, and which one is cheapest at scale?
> **Solution:** Unit length removes magnitude from the dot product, and squared L2 becomes $2(1-\cos\theta)$, a decreasing linear function of cosine, so all three preserve the same order. Dot product is cheapest because it avoids per-pair norm divisions; many vector stores normalize at index time and score with a single inner product.

## 3. Matryoshka dimensions and normalization

Matryoshka Representation Learning (MRL) trains nested prefixes of the vector with the contrastive objective, so a full 3072-dimensional vector can be truncated to 1024 or 256 dimensions with small quality loss [2]. Passing a `dimensions` parameter to a hosted API returns an already normalized truncated vector. If you slice a vector in code, you must divide by the norm of the slice before storing or comparing it:

$$\hat{\mathbf{d}}_{1:m} = \frac{\mathbf{d}_{1:m}}{\|\mathbf{d}_{1:m}\|_2} = \frac{[d_1, \ldots, d_m]}{\sqrt{\sum_{i=1}^{m} d_i^2}}$$

where:

- $\mathbf{d}_{1:m}$ is the first $m$ coordinates of the full embedding $\mathbf{d}$;
- $m$ is the truncated dimension;
- $\hat{\mathbf{d}}_{1:m}$ is the re-normalized slice with unit length.

The benchmark table comparing older and newer embedding models is a historical snapshot. Use it to understand the shape of the trade-off — an intermediate dimension often keeps almost all quality at a fraction of RAM — and re-benchmark with current models.

> [!question]- Think first: You slice a stored 3072-dimensional vector to its first 1024 values in application code and then use dot product. What went wrong?
> **Solution:** The slice is no longer unit length, so dot products are no longer cosine similarities and scores become incomparable across chunks. Re-normalize the slice before scoring, or request the `dimensions=1024` output from the embedding API so it is normalized for you.

## 4. Four retrieval architectures

| Architecture | What is stored | Query-time compute | Strength | Limitation |
|---|---|---|---|---|
| **Dense bi-encoder** | One dense vector per chunk | One query embedding plus approximate nearest-neighbor search | Fast at million-chunk scale; matches paraphrases and cross-lingual queries | Compresses a whole chunk into one vector; weak on unseen exact strings |
| **Lexical or sparse** | Inverted index of token weights | Fast inverted-list lookup | Exact matches on error codes, hostnames, ticket IDs, acronyms | Classic BM25 misses synonyms; learned sparse adds term expansion |
| **Late interaction** | One small vector per token | MaxSim over token pairs | Token-level precision without full cross-attention | Much larger storage; best as a second-stage reranker |
| **Cross-encoder** | Nothing precomputed | Full transformer pass over query and chunk pairs | Highest precision; understands negation and ordering | Too slow for large candidate sets; must follow stage-one retrieval |

*Table 2: Four retrieval architectures compared by stored representation, query-time compute, strength, and limitation. Production RAG pairs a fast first-stage dense and/or lexical retriever with a slower high-precision reranker [3].*

The Cross-Encoder reranker is covered in the next chapter; dense and sparse retrieval combine there through Reciprocal Rank Fusion.

## 5. HNSW, quantization, and pre-filtering

Hierarchical Navigable Small World (HNSW) graphs find near neighbors through a layered proximity graph: sparse top layers take long jumps, and the dense bottom layer searches locally [1]. Three parameters matter: `M` for edges per node, `efConstruction` for graph build beam width, and `efSearch` for query beam width. Raise `efSearch` if recall against exact brute force falls below target.

```mermaid
flowchart TB
    L2["Layer 2 (sparse)<br/>long-range jumps"] --> L1["Layer 1<br/>medium jumps"]
    L1 --> L0["Layer 0 (dense)<br/>local greedy search + efSearch beam"]
    L0 --> K["Top-K nearest neighbors"]
    F["Metadata filter:<br/>allowed_groups contains user"] --> L0
```

*Figure 2: Hierarchical Navigable Small World search. Greedy traversal descends from sparse upper layers to the dense bottom layer, where a beam of width `efSearch` evaluates candidates under the metadata filter [1].*

Quantization reduces memory: scalar quantization to int8 cuts RAM about 4x with small recall loss, and binary quantization cuts about 32x for very fast approximate comparisons, usually paired with oversampling and rescoring using full-precision vectors from disk.

Pre-filtering is required for multi-tenant safety. If a user's allowed groups cover 5% of the index, post-filtering after a global search may return one result or none because unauthorized chunks consumed the top-K slots. Filterable HNSW evaluates metadata predicates during traversal or falls back to an exact filtered scan, guaranteeing the top-K authorized chunks.

> [!warning] Technical rigor note
> The embedding benchmark table in the original chapter compares specific 2024–2025 model generations and should be treated as a historical snapshot rather than current guidance. Verify model quality, dimension options, multilingual performance, and pricing against live benchmarks and provider documentation before selecting a model. The worked vector example was rewritten to use a generic maintenance-job scenario.

Use the following checkpoint to test whether a filtered-query regression comes from post-filtering or from a parameter change.

> [!question]- Think first: A filtered query returns only 1 of 20 matching documents after a recent multi-tenant rollout. What is the likely cause?
> **Solution:** Post-filtering after an unfiltered global search discarded unauthorized chunks from the top-K. Enable filterable HNSW or pre-filtering on the ACL payload field so the search explores only authorized candidates.

## 6. Practical application

Compute cosine similarity and L2 distance by hand for two toy unit vectors, then normalize a sliced vector in Python and verify that dot product matches cosine similarity.

```python
import numpy as np

q = np.array([0.60, 0.80, 0.00])
d = np.array([0.64, 0.76, 0.114])
d_unit = d / np.linalg.norm(d)
print("dot with unit d:", q @ d_unit)
print("L2 distance:", np.linalg.norm(q - d_unit))

# Matryoshka slice and re-normalization check:
full = np.array([3.0, 4.0, 12.0, 84.0])       # illustrative embedding
slice_raw = full[:2]                          # [3, 4]
slice_norm = slice_raw / np.linalg.norm(slice_raw)  # [0.6, 0.8]
print("slice norm:", np.linalg.norm(slice_norm))
```

A correct result shows a score near 0.992 and a small distance, and the re-normalized slice has norm 1.0. A failing result compares a sliced but non-normalized vector or uses vectors from two different embedding models. Cross-domain notes: [[Nutanix/AAPM/06_Flow_Network_Security|Flow Network Security]] for isolation analogies, and [[Self-Hosting/03_Docker_Containers_and_Networking|Docker, Containers, and Networking]] for vector database deployment.

## Key takeaways

- Each embedding model and dimension defines its own coordinate space; changing model or dimensions requires re-embedding the full corpus.
- For unit-normalized vectors, cosine similarity equals the dot product and squared L2 is $2(1-\cos\theta)$, so all three rankings coincide and dot product is fastest.
- Matryoshka Representation Learning lets one embedding be truncated to nested dimensions; always re-normalize a sliced vector before scoring [2].
- Dense bi-encoders excel at paraphrase recall, lexical/sparse retrieval at exact identifiers, late interaction at token-level precision, and cross-encoders at reranking a small candidate set [3].
- HNSW recall and latency are tuned by `M`, `efConstruction`, and `efSearch`; quantization trades memory for recall with oversampling and rescoring [1].
- Multi-tenant RAG requires ACL pre-filtering inside the index; post-filtering after global top-K can starve the result set and leak scoring work across tenants.

## Chapter exam

Pass bar: score at least 5 of 6 questions correctly with notes and AI closed, then record the attempt in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]].

### Question 1

Explain mathematically why squared Euclidean distance, dot product, and cosine similarity produce identical rankings when both vectors are unit-normalized.

> [!success]- Show solution
> **Answer:** With $\|\mathbf{q}\|_2 = \|\mathbf{d}\|_2 = 1$, $\mathbf{q}\cdot\mathbf{d} = \cos\theta$ and $\|\mathbf{q}-\mathbf{d}\|_2^2 = 2 - 2\cos\theta$, so ascending L2 distance and descending dot product are both monotone transforms of cosine similarity.
>
> **Why:** Unit length removes vector magnitude, leaving only angle; any strictly decreasing function of the same score induces the same ordering.

### Question 2

What happens if you query with a different embedding model than the one used to index chunks?

> [!success]- Show solution
> **Answer:** The vectors live in unrelated coordinate spaces, so similarity scores become meaningless.
>
> **Why:** Each model learns its own geometry; any model or dimension change requires re-embedding the whole corpus.

### Question 3

You slice a stored 3072-dimensional vector to its first 768 values and immediately compute dot products against unit-normalized query vectors. What is wrong, and how do you fix it?

> [!success]- Show solution
> **Answer:** The slice is generally not unit length, so its dot product is scaled by the slice norm and mixes angle with magnitude. Divide the slice by its own L2 norm before storing or scoring.
>
> **Why:** Only unit-length vectors guarantee dot product equals cosine similarity; Matryoshka training makes the prefix semantically useful but does not keep every slice normalized.

### Question 4

Why is post-filtering dangerous in a multi-tenant index?

> [!success]- Show solution
> **Answer:** Unauthorized chunks can fill the top-K slots and be discarded afterward, leaving too few or zero authorized results.
>
> **Why:** Pre-filtering guarantees the full authorized top-K, and it also prevents restricted data from ever being scored for the wrong user.

### Question 5

What are the storage and precision trade-offs of a cross-encoder compared with a dense bi-encoder?

> [!success]- Show solution
> **Answer:** A cross-encoder stores nothing precomputed but costs a full transformer forward pass per query–chunk pair at query time; a bi-encoder stores one vector per chunk and answers in milliseconds via ANN search.
>
> **Why:** Cross-attention gives higher precision, so it is used to rerank a small candidate set retrieved by the fast stage.

### Question 6

A 1,000,000-chunk index uses 1024-dimensional float32 vectors. Estimate raw vector RAM, then estimate RAM after 4x int8 scalar quantization and after 32x binary quantization. Which configuration would you choose for a latency-critical, memory-constrained service, and what safeguard would you add?

> [!success]- Show solution
> **Answer:** Raw vector RAM is $10^6 \times 1024 \times 4\text{ bytes} = 4.096\text{ GB}$; int8 quantization reduces this roughly 4x to about 1.02 GB; binary quantization reduces it roughly 32x to about 128 MB. Binary quantization needs oversampling and rescoring with higher-precision vectors because approximate comparisons lose recall.
>
> **Why:** RAM scales as chunks × dimensions × bytes-per-coordinate, and aggressive quantization trades vector precision for memory and speed, so oversampling plus full-precision rescoring recovers ranking quality.

## References

[1] Yu. A. Malkov, D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs.* arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — Introduces the HNSW layered proximity-graph index and its `M`, `efConstruction`, and `efSearch` trade-offs for approximate nearest-neighbor search.

[2] Aditya Kusupati, Gantavya Bhatt, Aniket Rege et al. (2022). *Matryoshka Representation Learning.* arXiv:2205.13147. https://arxiv.org/abs/2205.13147 — Trains nested embedding prefixes so vectors can be truncated to smaller dimensions with graceful quality loss.

[3] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Covers embedding models, vector search architectures, approximate nearest-neighbor indexes, and retrieval evaluation trade-offs.

**Next chapter:** [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 — Hybrid retrieval, query rewriting, and reranking]] — combine dense vectors with lexical BM25 using Reciprocal Rank Fusion and rerank the merged candidates with a cross-encoder.
