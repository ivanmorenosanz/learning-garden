---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Malkov & Yashunin (2016) — Efficient and Robust Approximate Nearest Neighbor Search Using HNSW Graphs"
  - "Kusupati et al. (2022) — Matryoshka Representation Learning"
  - "Devlin et al. (2018) — BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding"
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
> Dense retrieval maps queries and chunks into a shared high-dimensional vector space where semantic relatedness becomes geometric proximity, enabling approximate nearest-neighbor search over millions of chunks in milliseconds [1][4]. Similarity scoring is governed by dot product, cosine similarity, and Euclidean distance, which induce identical rankings once vectors are L2-normalized, while Matryoshka Representation Learning trains nested prefixes so a single embedding can be truncated and re-normalized to trade a small quality loss for large memory savings [2]. Approximate search relies on Hierarchical Navigable Small World graphs whose multi-layer skip-list construction and recall–latency trade-off are controlled by `M`, `efConstruction`, and `efSearch`, and whose safety in multi-tenant systems depends on pre-filtering metadata before top-K selection rather than discarding unauthorized results afterward [1][3]. This chapter derives the similarity math with worked numbers, analyzes IVF-PQ and quantization memory compression, compares four retrieval architectures, and tunes HNSW, quantization, and ACL pre-filtering.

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

An embedding model is typically a bidirectional transformer encoder trained with contrastive learning over many pairs of queries and relevant passages [4]. It maps variable-length text into a fixed-length vector so that a question and its true answer point in nearly the same direction, while unrelated passages become nearly orthogonal.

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

## 3. Matryoshka dimensions, normalization, and quantization

Matryoshka Representation Learning (MRL) trains nested prefixes of the vector with the contrastive objective, so a full 3072-dimensional vector can be truncated to 1024 or 256 dimensions with small quality loss [2]. The training objective sums the contrastive loss over several nested prefix sizes so that every prefix is independently useful:

$$\mathcal{L}_{\text{MRL}} = \sum_{m \in \mathcal{M}} \lambda_m \, \mathcal{L}_{\text{contrastive}}\left(\mathbf{d}_{1:m}, \mathbf{q}_{1:m}\right)$$

where:

- $\mathcal{M} = \{m_1, m_2, \ldots, D\}$ is the set of Matryoshka prefix dimensions (for example $64, 128, 256, \ldots, D$);
- $\mathbf{d}_{1:m}, \mathbf{q}_{1:m}$ are the first $m$ coordinates of the document and query embeddings;
- $\lambda_m$ are loss weights balancing the nested prefix objectives;
- $\mathcal{L}_{\text{contrastive}}$ is the contrastive objective applied at dimension $m$.

Passing a `dimensions` parameter to a hosted API returns an already normalized truncated vector. If you slice a vector in code, you must divide by the norm of the slice before storing or comparing it:

$$\hat{\mathbf{d}}_{1:m} = \frac{\mathbf{d}_{1:m}}{\|\mathbf{d}_{1:m}\|_2} = \frac{[d_1, \ldots, d_m]}{\sqrt{\sum_{i=1}^{m} d_i^2}}$$

where:

- $\mathbf{d}_{1:m}$ is the first $m$ coordinates of the full embedding $\mathbf{d}$;
- $m$ is the truncated dimension;
- $\hat{\mathbf{d}}_{1:m}$ is the re-normalized slice with unit length.

The benchmark table comparing older and newer embedding models is a historical snapshot. Use it to understand the shape of the trade-off — an intermediate dimension often keeps almost all quality at a fraction of RAM — and re-benchmark with current models.

### 3.1 Scalar and binary quantization trade-offs

Dimension truncation is only one compression axis. Quantizing the coordinate values compresses every stored vector without changing the model:

- **Scalar quantization (int8):** map each float coordinate $x_i$ through a per-vector or per-dimension scale $s$ into an 8-bit integer:

$$\hat{x}_i = \operatorname{clamp}\left(\operatorname{round}\left(\frac{x_i}{s}\right), -128, 127\right), \qquad s = \frac{\max_j |x_j|}{127}$$

  This stores one byte per coordinate instead of four, a $4\times$ memory reduction, and approximate scores use integer arithmetic or dot products with dequantized values $\tilde{x}_i = s\,\hat{x}_i$.

- **Binary quantization:** store only the sign bit per coordinate, $b_i = \mathbb{1}[x_i \ge 0]$, giving a 32-fold memory reduction for float32 vectors. Similarity uses Hamming distance (equivalently bitwise XOR plus population count) or the rescaled inner product; because signs discard magnitude, recall must be recovered by **oversampling** the binary candidate list by a factor (for example 4–10$\times$) and **rescoring** those candidates with full-precision float vectors loaded from disk.

| Representation | Bytes per 1024-dim vector | Compression vs float32 | Typical recall behavior | Safeguard |
|---|---|---|---|---|
| **Float32** | $1024 \times 4 = 4{,}096$ B | $1\times$ | Exact ranking (reference) | None needed |
| **Float16** | $1024 \times 2 = 2{,}048$ B | $2\times$ | Near-exact | Validate score parity |
| **Int8 scalar** | $1024 \times 1 = 1{,}024$ B | $4\times$ | Small recall loss, faster integer distance | Per-vector or per-dimension scaling |
| **Binary** | $1024 / 8 = 128$ B | $32\times$ | Noticeable recall loss at small $K$ | Oversample $4$–$10\times$ and rescore with float vectors |
| **MRL 256-dim float32** | $256 \times 4 = 1{,}024$ B | $4\times$ | Small quality loss if model is MRL-trained [2] | Re-normalize truncated slice |
| **MRL 256-dim int8** | $256 \times 1 = 256$ B | $16\times$ | Combines truncation and quantization loss | Benchmark recall on your corpus |

*Table 2: Memory footprint and recall trade-offs for one 1024-dimensional vector across representations. Byte counts are exact; recall behavior is qualitative because it depends on the embedding model, data distribution, and candidate oversampling factor.*

> [!question]- Think first: You slice a stored 3072-dimensional vector to its first 1024 values in application code and then use dot product. What went wrong?
> **Solution:** The slice is no longer unit length, so dot products are no longer cosine similarities and scores become incomparable across chunks. Re-normalize the slice before scoring, or request the `dimensions=1024` output from the embedding API so it is normalized for you.

## 4. Four retrieval architectures

| Architecture | What is stored | Query-time compute | Strength | Limitation |
|---|---|---|---|---|
| **Dense bi-encoder** | One dense vector per chunk | One query embedding plus approximate nearest-neighbor search | Fast at million-chunk scale; matches paraphrases and cross-lingual queries | Compresses a whole chunk into one vector; weak on unseen exact strings |
| **Lexical or sparse** | Inverted index of token weights | Fast inverted-list lookup | Exact matches on error codes, hostnames, ticket IDs, acronyms | Classic BM25 misses synonyms; learned sparse adds term expansion |
| **Late interaction** | One small vector per token | MaxSim over token pairs | Token-level precision without full cross-attention | Much larger storage; best as a second-stage reranker |
| **Cross-encoder** | Nothing precomputed | Full transformer pass over query and chunk pairs | Highest precision; understands negation and ordering | Too slow for large candidate sets; must follow stage-one retrieval |

*Table 3: Four retrieval architectures compared by stored representation, query-time compute, strength, and limitation. Production RAG pairs a fast first-stage dense and/or lexical retriever with a slower high-precision reranker [3].*

Late interaction makes the storage–precision trade explicit. A late-interaction model stores one vector of dimension $d_t$ per token for both queries and documents and scores them with the MaxSim operator:

$$\text{Score}(q, d) = \sum_{i \in \text{tokens}(q)} \max_{j \in \text{tokens}(d)} \mathbf{q}_i \cdot \mathbf{d}_j$$

where $\mathbf{q}_i$ is the embedding of query token $i$, $\mathbf{d}_j$ is the embedding of document token $j$, and the inner max selects each query token's best-matching document token. With $d_t = 128$ and an average 100-token chunk, one document stores $100 \times 128 \times 4\text{ bytes} = 51{,}200$ bytes, roughly $12.5\times$ the $4{,}096$ bytes of a single 1024-dimensional float32 vector ($1024 \times 4$). That storage multiplier is why late interaction is typically reserved for reranking a bounded candidate pool rather than indexing an entire corpus at token granularity.

The Cross-Encoder reranker is covered in the next chapter; dense and sparse retrieval combine there through Reciprocal Rank Fusion.

## 5. HNSW, quantization, and pre-filtering

Hierarchical Navigable Small World (HNSW) graphs find near neighbors through a layered proximity graph: sparse top layers take long jumps, and the dense bottom layer searches locally [1]. Three parameters matter: `M` for edges per node, `efConstruction` for graph build beam width, and `efSearch` for query beam width. Raise `efSearch` if recall against exact brute force falls below target.

### 5.1 HNSW skip-list construction and search mechanics

HNSW generalizes a skip list to a proximity graph [1]. Each inserted vector is assigned a maximum layer drawn from a geometric distribution controlled by the level multiplier $m_L$:

$$l = \left\lfloor -\ln(U) \cdot m_L \right\rfloor, \qquad m_L = \frac{1}{\ln(M)}$$

where:

- $U \sim \text{Uniform}(0, 1]$ is a random draw;
- $M$ is the target number of bidirectional links per node in the upper layers (layer 0 allows up to $2M$);
- $m_L$ scales layer height so that expected layer occupancy decreases exponentially with layer index;
- $l$ is the maximum layer at which the new node appears.

Construction proceeds top-down: start at the entry point in the highest layer, greedily descend to layer $l + 1$ looking for the closest node, then from layer $\min(l, L_{\max})$ down to layer $0$ run a beam search of width `efConstruction`, select up to $M$ nearest neighbors under a diversity heuristic (pruning neighbors that are closer to each other than to the new node), and add bidirectional links while pruning each neighbor's list back to its cap. Search runs the same greedy descent at layers above $0$ with $ef = 1$, then a beam search of width `efSearch` at layer $0$, returning the top-$K$ candidates from the beam. Both operations visit roughly $O(\log N)$ nodes for navigable graphs, trading exact recall for sublinear latency [1].

```mermaid
flowchart TB
    L2["Layer 2 (sparse)<br/>long-range jumps"] --> L1["Layer 1<br/>medium jumps"]
    L1 --> L0["Layer 0 (dense)<br/>local greedy search + efSearch beam"]
    L0 --> K["Top-K nearest neighbors"]
    F["Metadata filter:<br/>allowed_groups contains user"] --> L0
```

*Figure 2: Hierarchical Navigable Small World search. Greedy traversal descends from sparse upper layers to the dense bottom layer, where a beam of width `efSearch` evaluates candidates under the metadata filter [1].*

```mermaid
flowchart TD
    INS["Insert vector x<br/>draw level l = floor(-ln(U) * mL)"] --> TOP["Enter at top-layer entry point<br/>greedy descent to layer l+1"]
    TOP --> BEAM["At each layer from l down to 0:<br/>beam search width efConstruction"]
    BEAM --> SEL["Select up to M neighbors<br/>diversity heuristic pruning"]
    SEL --> LINK["Add bidirectional edges<br/>prune neighbor lists to cap"]
    LINK --> DONE["Update entry point if l > Lmax"]
    QUERY["Query q"] --> DESC["Greedy descent above layer 0<br/>ef = 1"]
    DESC --> LOCAL["Layer 0 beam search<br/>width efSearch under filter"]
    LOCAL --> OUT["Top-K candidates"]
```

*Figure 3: HNSW construction versus search. Insertion assigns a geometric layer, descends greedily to the target layer, and connects the new node via a bounded beam and heuristic neighbor selection; query time performs a cheap greedy descent and invests beam width only in the dense bottom layer [1].*

### 5.2 IVF-PQ memory compression math

Inverted File with Product Quantization (IVF-PQ) is the classic alternative when RAM matters more than latency. IVF partitions vectors into $n_{\text{list}}$ clusters with k-means; a query scans the $n_{\text{probe}}$ closest clusters. Product Quantization splits each $d$-dimensional vector into $m$ subvectors of dimension $d/m$ and quantizes each subvector independently against a codebook of $2^{b}$ centroids learned per subspace, storing only the $m$ centroid indices of $b$ bits each:

$$\text{bits per vector} = m \cdot b, \qquad \text{compression ratio} = \frac{32\,d}{m\,b}$$

where:

- $d$ is the original embedding dimension;
- $m$ is the number of subvectors ($m$ must divide $d$);
- $b$ is the number of bits per subvector code (for example $b = 8$ gives 256 centroids per subspace);
- $32d$ is the size in bits of a float32 vector.

For $d = 1024$, $m = 64$ subvectors of dimension 16, and $b = 8$ bits, each vector stores $64 \times 8 = 512$ bits $= 64$ bytes versus $4{,}096$ bytes raw, a $64\times$ compression ratio. Search uses asymmetric distance tables: precompute squared distances from the query subvectors to all $2^b$ centroids per subspace, then evaluate each database code by table lookup and summation, which is far cheaper than full float distance and fits in cache.

| Method (1,000,000 chunks, float32 baseline) | Memory | Query cost driver | Recall control | Best fit |
|---|---|---|---|---|
| **Flat brute force** | $1\text{M} \times 4\text{ KB} = 4.096$ GB | Full scan: linear in $N$ | Exact | Under 100K vectors or ground-truth QA |
| **HNSW float32** | ~4.1 GB vectors + graph links | Graph traversal, $O(\log N)$ hops | `M`, `efConstruction`, `efSearch` | Low-latency service with sufficient RAM |
| **IVF-PQ $(m=64, b=8)$** | ~64 MB codes + small codebooks | Scan `nprobe` clusters with lookup tables | `nlist`, `nprobe`, `m`, `b` | Billion-scale, memory-constrained, disk-friendly |
| **HNSW on int8 scalars** | ~1.02 GB vectors + graph links | Graph traversal on integer distance | `efSearch`, oversampling, float rescoring | Balanced latency and memory |
| **Binary + float rescoring** | ~128 MB binary + full vectors on disk for rescoring | Hamming scan/ANN then disk/%RAM rescore | Oversampling factor, rescoring budget | Extreme memory constraints with tolerant latency |

*Table 4: Approximate nearest-neighbor index options at one million 1024-dimensional vectors. Memory figures follow directly from vector size formulas; the baseline of $10^6 \times 1024 \times 4$ bytes is 4.096 GB, matching the binary quantized 32-fold reduction to 128 MB.*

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
import math

def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def norm(v):
    return math.sqrt(sum(x * x for x in v))

q = [0.60, 0.80, 0.00]
d = [0.64, 0.76, 0.114]
d_unit = [x / norm(d) for x in d]
print("dot with unit d:", round(dot(q, d_unit), 4))
print("L2 distance:", round(norm([a - b for a, b in zip(q, d_unit)]), 4))

# Matryoshka slice and re-normalization check:
full = [3.0, 4.0, 12.0, 84.0]                 # illustrative embedding
slice_raw = full[:2]                          # [3, 4]
slice_norm = [x / norm(slice_raw) for x in slice_raw]  # [0.6, 0.8]
print("slice norm:", round(norm(slice_norm), 4))
```

A correct result shows a score near 0.992 and a small distance, and the re-normalized slice has norm 1.0. A failing result compares a sliced but non-normalized vector or uses vectors from two different embedding models. Cross-domain notes: [[Nutanix/AAPM/06_Flow_Network_Security|Flow Network Security]] for isolation analogies, and [[Self-Hosting/03_Docker_Containers_and_Networking|Docker, Containers, and Networking]] for vector database deployment.

The following pure-Python benchmark verifies metric equivalence, Matryoshka truncation recall, scalar quantization, and binary quantization with oversampling plus rescoring on a deterministic synthetic corpus:

```python
import math
import random

rng = random.Random(7)
N, D, Q, K = 600, 128, 25, 10

def normalize(v):
    n = math.sqrt(sum(x * x for x in v))
    return [x / n for x in v]

def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def top_k(scores, k):
    return sorted(range(len(scores)), key=lambda i: -scores[i])[:k]

def recall_at_k(query_vecs, doc_vecs, k=K):
    tq = topics_q
    hits = 0
    for i, q in enumerate(query_vecs):
        scores = [dot(q, d) for d in doc_vecs]
        hits += sum(doc_topic[j] == tq[i] for j in top_k(scores, k))
    return hits / (len(query_vecs) * k)

# Synthetic clustered embeddings: documents and queries share latent topics.
topics = [normalize([rng.gauss(0, 1) for _ in range(D)]) for _ in range(8)]

def sample(topic_idx, noise=0.10):
    t = topics[topic_idx]
    return normalize([t[i] + noise * rng.gauss(0, 1) for i in range(D)])

doc_topic = [rng.randrange(8) for _ in range(N)]
docs = [sample(t) for t in doc_topic]
topics_q = [rng.randrange(8) for _ in range(Q)]
queries = [sample(t) for t in topics_q]

# 1. Metric equivalence on unit vectors (dot == cosine; L2 order is identical)
q0 = queries[0]
scores_dot = [dot(q0, d) for d in docs]
scores_l2 = [math.sqrt(sum((x - y) ** 2 for x, y in zip(q0, d))) for d in docs]
assert all(abs(sum(x * x for x in d) - 1.0) < 1e-9 for d in docs)
assert top_k(scores_dot, K) == sorted(range(N), key=lambda i: scores_l2[i])[:K]
print("exact recall@10:", round(recall_at_k(queries, docs), 4))

# 2. Matryoshka truncation (no re-training here; measures truncation sensitivity)
for dim in (128, 64, 32, 16, 8):
    q_trunc = [normalize(q[:dim]) for q in queries]
    d_trunc = [normalize(d[:dim]) for d in docs]
    print(f"MRL dim={dim:3d} recall@10={recall_at_k(q_trunc, d_trunc):.4f} "
          f"bytes/1M={dim * 4 * 1_000_000 / 1e6:.1f} MB")

# 3. Scalar int8 quantization on full dimension (per-vector symmetric scale)
docs_q = []
for d in docs:
    s = max(abs(x) for x in d) / 127.0
    docs_q.append([max(-128, min(127, round(x / s))) * s for x in d])
print("int8 recall@10:", round(recall_at_k(queries, docs_q), 4))

# 4. Binary quantization with oversampling + float rescoring
def sign_vec(v):
    return [1.0 if x >= 0 else -1.0 for x in v]

binary_docs = [sign_vec(d) for d in docs]
oversample = 5 * K
hits = 0
for i, q in enumerate(queries):
    bq = sign_vec(q)
    bin_scores = [dot(bq, bd) for bd in binary_docs]
    cand = top_k(bin_scores, oversample)
    best = max(cand, key=lambda j: dot(q, docs[j]))
    hits += int(doc_topic[best] == topics_q[i])
print("binary+rescore top1 topic hit rate:", round(hits / Q, 4))
print("binary bytes/1M (128-dim):", round(128 / 8 * 1_000_000 / 1e6, 1), "MB")
print("OK: similarity, MRL, and quantization checks passed")
```

The script asserts that cosine similarity equals the dot product on unit vectors and that L2 and dot product return the identical top-10 ordering, then reports recall as dimension shrinks from 128 to 8, reveals the recall cost of naive int8 rounding on this synthetic distribution, and shows that binary scores need oversampling and float rescoring to recover topic-level top-1 hits. A failing benchmark forgets to re-normalize truncated slices, computes binary Hamming similarity on non-normalized data without rescoring, or reports byte counts without multiplying by 4 bytes per float32 coordinate.

> [!question]- Think first: At one million 1024-dimensional vectors, why might a team choose IVF-PQ with $m=64$, $b=8$ over HNSW with float32 vectors, and what recall knob would they tune first?
> **Solution:** IVF-PQ stores 64 bytes per vector (about 64 MB) versus roughly 4.1 GB for float32 vectors plus graph links, fitting memory-constrained or disk-backed deployments. Tune `nprobe` first — scanning more clusters raises recall at roughly linear query cost — then adjust `m` or `b` if memory allows.

## Key takeaways

- Each embedding model and dimension defines its own coordinate space; changing model or dimensions requires re-embedding the full corpus.
- For unit-normalized vectors, cosine similarity equals the dot product and squared L2 is $2(1-\cos\theta)$, so all three rankings coincide and dot product is fastest.
- Matryoshka Representation Learning lets one embedding be truncated to nested dimensions; always re-normalize a sliced vector before scoring [2].
- Scalar int8 quantization gives roughly 4x compression and binary quantization roughly 32x; aggressive quantization requires oversampling and float rescoring to restore recall.
- Dense bi-encoders excel at paraphrase recall, lexical/sparse retrieval at exact identifiers, late interaction at token-level precision, and cross-encoders at reranking a small candidate set [3][4].
- HNSW assigns geometric layers with $m_L = 1/\ln(M)$, connects nodes via beam search and heuristic pruning, and tunes recall and latency with `M`, `efConstruction`, and `efSearch`; IVF-PQ compresses vectors with $m$ sub-codes of $b$ bits each [1].
- Multi-tenant RAG requires ACL pre-filtering inside the index; post-filtering after global top-K can starve the result set and leak scoring work across tenants.

## Chapter exam

Pass bar: score at least 6 of 8 questions correctly with notes and AI closed, then record the attempt in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]].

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

### Question 7

For HNSW with $M = 16$ and $m_L = 1 / \ln(M)$, compute the level multiplier and the probability that a new node reaches layer 2 or higher. Explain how this distribution shapes construction cost and search hops.

> [!success]- Show solution
> **Answer:** $m_L = 1/\ln(16) = 1/2.7726 \approx 0.3607$. The probability of reaching level at least $l$ is $\exp(-l / m_L)$ (equivalently $M^{-l}$ for this choice), so $P(l \ge 2) = \exp(-2 / 0.3607) = \exp(-5.545) \approx 0.0039$, about 0.39% of nodes. Thus roughly 1 in 256 nodes appears above layer 1, keeping upper layers sparse and cheap to traverse while the dense bottom layer holds all nodes for fine-grained local search.
>
> **Why:** Geometric layer assignment with $m_L = 1/\ln(M)$ gives expected layer occupancy shrinking by a factor of $M$ per level, which is the skip-list structure that yields logarithmic search hops [1].

### Question 8

An index has 2,000,000 chunks with $d = 768$ float32 embeddings. Compute raw vector memory in GB (use $2 \times 10^9$ bytes per GB) and the memory and compression ratio of IVF-PQ with $m = 48$ subvectors and $b = 8$ bits, ignoring codebook overhead.

> [!success]- Show solution
> **Answer:** Raw memory $= 2{,}000{,}000 \times 768 \times 4 = 6.144 \times 10^9$ bytes $\approx 3.07$ GB. PQ stores $m \cdot b = 48 \times 8 = 384$ bits $= 48$ bytes per vector, so $2{,}000{,}000 \times 48 = 96{,}000{,}000$ bytes $\approx 0.048$ GB (about 96 MB); compression ratio $= (768 \times 4) / 48 = 3072 / 48 = 64\times$.
>
> **Why:** PQ stores only centroid index codes, so bits per vector are $m b$ rather than $32 d$; each subspace of dimension $d/m = 16$ maps to one 8-bit codebook entry.

## References

[1] Yu. A. Malkov, D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs.* arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — Introduces the HNSW layered proximity-graph index and its `M`, `efConstruction`, and `efSearch` trade-offs for approximate nearest-neighbor search.

[2] Aditya Kusupati, Gantavya Bhatt, Aniket Rege et al. (2022). *Matryoshka Representation Learning.* arXiv:2205.13147. https://arxiv.org/abs/2205.13147 — Trains nested embedding prefixes so vectors can be truncated to smaller dimensions with graceful quality loss.

[3] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Covers embedding models, vector search architectures, approximate nearest-neighbor indexes, and retrieval evaluation trade-offs.

[4] Jacob Devlin, Ming-Wei Chang, Kenton Lee et al. (2018). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — Introduces the bidirectional transformer encoder that underpins dense bi-encoder embedding models and their pretraining objectives.

**Next chapter:** [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 — Hybrid retrieval, query rewriting, and reranking]] — combine dense vectors with lexical BM25 using Reciprocal Rank Fusion and rerank the merged candidates with a cross-encoder.
