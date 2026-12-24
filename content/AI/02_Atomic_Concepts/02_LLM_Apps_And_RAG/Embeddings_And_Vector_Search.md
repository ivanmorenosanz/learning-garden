---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 6"
  - "Devlin et al. (2018) — BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding"
  - "Malkov & Yashunin (2016) — Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs"
  - "Kusupati et al. (2022) — Matryoshka Representation Learning"
  - "Vaswani et al. (2017) — Attention Is All You Need"
  - "Robertson & Zaragoza (2009) — The Probabilistic Relevance Framework: BM25 and Beyond"
related:
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]]"
tags:
  - ai
  - ai-engineering
  - rag
  - embeddings
  - vector-search
  - hnsw
  - quantization
created: 2026-12-22
updated: 2026-12-24
---

# Embeddings and Vector Search

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#02 — LLM applications and RAG|02 — LLM applications and RAG]]

> [!abstract] Abstract
> Embedding models map variable-length text into fixed-dimensional vectors whose inner products approximate semantic relatedness, typically using Transformer encoders trained with contrastive objectives [1][5]. Vector search retrieves relevant chunks by nearest-neighbor scoring, and production stores replace linear exact search with approximate nearest-neighbor indexes such as Hierarchical Navigable Small World (HNSW) graphs that trade a small recall loss for logarithmic-scale latency [2][4]. Representation-learning techniques such as Matryoshka Representation Learning train nested prefixes so dimensions can be truncated with modest accuracy loss, while scalar or binary quantization and filterable graph traversal control RAM and enforce metadata constraints during search [3][4]. This note derives the vector geometry, compares dense bi-encoders, late interaction, sparse lexical indexes, and cross-encoders, and details HNSW tuning, quantization, pre-filtering versus post-filtering, and SQLite FTS5 as a complementary lexical layer [2][3][4][6].

**In one sentence:** Embedding models map text into vectors whose geometry encodes meaning, and vector indexes such as HNSW make finding the nearest vectors fast enough for production retrieval.

**If you remember only one thing:** Embedding vectors are only comparable within the exact same model, version, and dimension setting used to build the index; once vectors are L2-normalized, cosine similarity, dot product, and Euclidean distance produce the same ranking.

## 1. Intuition and formal definitions

Keyword search finds documents by matching the exact characters you typed, so a paraphrase with zero shared words returns nothing. Embedding search solves that vocabulary mismatch by running a neural network over each chunk and each query, producing a numeric fingerprint that points in a direction representing meaning. Texts about the same idea point in roughly the same direction even when they share no words.

> [!info] New to embeddings?
> Think of a giant map where every document chunk is a pin. Related ideas sit near each other, and a user query is another pin dropped on the map; retrieval is simply "find the nearest pins." A vector database is the map plus an index that lets you find neighbors without measuring the distance to every pin, and an embedding model switch is like replacing the entire map with a differently warped one: old coordinates are meaningless on the new map.

To reason precisely about that geometry and its index structure, the core objects need formal definitions.

> [!note] Formal definition: embedding map and similarity
> An **embedding model** is a function $f_\phi: \mathcal{V}^* \to \mathbb{R}^d$ mapping a token sequence to a $d$-dimensional real vector. A **dense bi-encoder** encodes a query $q$ and a document chunk $d$ independently, $\mathbf{q} = f_\phi(q)$ and $\mathbf{d} = f_\phi(d)$, and scores them with cosine similarity:
>
> $$\cos(\theta) = \frac{\mathbf{q} \cdot \mathbf{d}}{\|\mathbf{q}\|_2 \, \|\mathbf{d}\|_2}, \qquad \|\mathbf{v}\|_2 = \sqrt{\sum_{i=1}^{d} v_i^2}$$
>
> where $\theta$ is the angle between the two vectors, $\mathbf{q} \cdot \mathbf{d} = \sum_{i=1}^{d} q_i d_i$ is the inner product, and $\|\mathbf{v}\|_2$ is the Euclidean norm [1][4]. Vectors from different model versions or dimension settings occupy incompatible coordinate spaces.

This note sits after chunking (which decides what unit gets pinned) and before hybrid retrieval (which combines the semantic map with lexical keyword matching). Its central lesson is that geometry and index engineering — normalization, dimension, architecture, compression, and filtering — decide whether semantic search is fast and accurate or subtly broken.

## 2. Deep-dive mechanics

### 2.1 How embedding models turn meaning into geometry

An **embedding model** is a neural network (typically a bidirectional Transformer encoder trained with **contrastive learning** over hundreds of millions of `(query, relevant_passage)` pairs) that maps a variable-length piece of text into a fixed-length vector of real numbers [1][4]:

$$\text{embed}(\text{"How do I reset a hung session?"}) \longrightarrow \mathbf{v} = [0.031, -0.084, 0.112, \dots, 0.019] \in \mathbb{R}^d$$

During contrastive training (InfoNCE loss), the model adjusts its weights so that a question and its true answer passage, or two paraphrases in different languages, produce vectors pointing in **nearly the same direction** (small angle $\theta \approx 0^\circ$, $\cos\theta \to 1$). Unrelated passages produce vectors that are **nearly orthogonal** ($\theta \approx 90^\circ$, $\cos\theta \approx 0$) or opposite. TF-IDF vectors from the from-scratch lesson demonstrate the same geometric idea with deterministic statistics; production systems swap in contrastively trained neural bi-encoders [4].

> [!warning] Coordinate space incompatibility across models
> Dimension #42 of one embedding model has **zero mathematical relationship** to Dimension #42 of a different model or even a different version of the same family.
>
> 1. You **must** embed user queries with the **exact same model, version, and dimension setting** used to embed your document chunks.
> 2. If you switch embedding models, you must re-embed every chunk in your index [4].

### 2.2 Vector math by hand: cosine similarity, dot product, and L2 normalization

To retrieve the chunks most relevant to a query vector $\mathbf{q} \in \mathbb{R}^d$, the vector store scores candidate chunk vectors $\mathbf{d} \in \mathbb{R}^d$ using one of three geometric metrics.

*Table 1: Vector similarity and distance metrics compared by equation, range, and geometric interpretation.*

| Metric | Equation | Range | What it measures |
|---|---|---|---|
| **Dot product (inner product)** | $\mathbf{q} \cdot \mathbf{d} = \sum_{i=1}^{d} q_i d_i$ | $(-\infty, +\infty)$, or $[-1, 1]$ if unit-normalized | Sum of element-wise products; scales with vector lengths $\|\mathbf{q}\|_2 \|\mathbf{d}\|_2 \cos\theta$ |
| **Cosine similarity** | $\cos(\theta) = \frac{\mathbf{q} \cdot \mathbf{d}}{\|\mathbf{q}\|_2 \, \|\mathbf{d}\|_2}$ | $[-1, +1]$ | Cosine of the angle $\theta$ between vectors, independent of vector length |
| **Euclidean distance ($L_2$)** | $\|\mathbf{q} - \mathbf{d}\|_2 = \sqrt{\sum_{i=1}^{d} (q_i - d_i)^2}$ | $[0, +\infty)$, smaller is closer | Straight-line distance between vector tips in $\mathbb{R}^d$ |

A fourth metric used with binarized vectors is **Hamming distance**, the count of differing bits, which pairs with binary quantization and `XOR + POPCNT` instructions.

**Worked numerical example (why L2 normalization matters).** Suppose in a tiny 3-dimensional space ($d = 3$) every vector is already **L2-normalized** so its length $\|\mathbf{v}\|_2 = \sqrt{v_1^2 + v_2^2 + v_3^2} = 1.0$:

- **Query vector $\mathbf{q}$** (*"reset hung session"*): $\mathbf{q} = [0.60, \; 0.80, \; 0.00]$ with $\|\mathbf{q}\|_2 = \sqrt{0.36 + 0.64 + 0} = 1.0$.
- **Chunk A $\mathbf{d}_A$** (*"Force-logoff procedure for unresponsive sessions"*): $\mathbf{d}_A = [0.64, \; 0.76, \; 0.114]$ with $\|\mathbf{d}_A\|_2 \approx 1.0$.
- **Chunk B $\mathbf{d}_B$** (*"Monthly dashboard refresh schedule"*): $\mathbf{d}_B = [-0.10, \; 0.20, \; 0.975]$ with $\|\mathbf{d}_B\|_2 \approx 1.0$.

Compute their dot products:

- **Chunk A:** $\mathbf{q} \cdot \mathbf{d}_A = (0.60)(0.64) + (0.80)(0.76) + (0.00)(0.114) = 0.384 + 0.608 + 0 = \mathbf{0.992}$.
- **Chunk B:** $\mathbf{q} \cdot \mathbf{d}_B = (0.60)(-0.10) + (0.80)(0.20) + (0.00)(0.975) = -0.060 + 0.160 + 0 = \mathbf{0.100}$.

Because $\|\mathbf{q}\|_2 = \|\mathbf{d}\|_2 = 1.0$:

1. **Cosine similarity equals the dot product directly:** $\cos(\theta_A) = \frac{0.992}{1.0 \times 1.0} = 0.992$ ($\theta_A \approx 7.3^\circ$, a strong match), whereas $\cos(\theta_B) = 0.100$ ($\theta_B \approx 84.3^\circ$, nearly orthogonal).
2. **Squared Euclidean distance is a direct linear function of cosine similarity:** $\|\mathbf{q} - \mathbf{d}\|_2^2 = \|\mathbf{q}\|_2^2 + \|\mathbf{d}\|_2^2 - 2(\mathbf{q}\cdot\mathbf{d}) = 2\bigl(1 - \cos(\theta)\bigr)$. So for Chunk A, $\|\mathbf{q}-\mathbf{d}_A\|_2 = \sqrt{2(1 - 0.992)} = 0.126$; for Chunk B, $\|\mathbf{q}-\mathbf{d}_B\|_2 = \sqrt{2(1 - 0.100)} = 1.342$.

The unit normalization formula used to prepare vectors is $\hat{\mathbf{v}} = \mathbf{v} / \sqrt{\sum_{i=1}^{d} v_i^2}$. Once $\|\hat{\mathbf{q}}\|_2 = \|\hat{\mathbf{d}}\|_2 = 1$, **cosine similarity, dot product, and Euclidean distance produce the exact same ranking order**, and **dot product is the fastest to compute** on modern SIMD CPUs because it skips the square-root denominator on every comparison. This is the default for unit-normalized outputs from `text-embedding-3-*`, Voyage, and normalized BGE or Cohere models.

**Runnable check.** The following Python snippet reproduces the worked example and confirms the ranking equivalence.

```python
import numpy as np

q = np.array([0.60, 0.80, 0.00])
d_a = np.array([0.64, 0.76, 0.114])
d_b = np.array([-0.10, 0.20, 0.975])

for name, d in [("A", d_a), ("B", d_b)]:
    d_hat = d / np.linalg.norm(d)
    cos = float(q @ d_hat)
    l2 = float(np.linalg.norm(q - d_hat))
    print(name, round(cos, 3), round(l2, 3))
# A 0.992 0.126
# B 0.1 1.342
```

### 2.3 Matryoshka Representation Learning (MRL) and dimension truncation

Traditional embedding models spread semantic signal evenly across all $d$ dimensions: slicing the first 512 numbers out of a 1536-dim legacy vector collapses retrieval quality. Modern models are trained with **Matryoshka Representation Learning (MRL)**, applying the contrastive loss simultaneously to nested prefixes of the vector ($d \in \{256, 512, 1024, 1536, 3072\}$) [3]:

```text
Full 3072-d vector: [ d_1 .. d_256 | d_257 .. d_1024 | d_1025 .. d_3072 ]
                     └─ Coarse ───┘
                     └────────── High Precision ─────┘
                     └─────────────────────── Maximum Nuance ───────────┘
```

The from-scratch lesson implements the same idea with `truncate_embedding(vec, dimensions)`: a shorter prefix of an MRL-trained embedding remains useful, so you can trade a small accuracy loss for large memory and storage savings [3].

**Historical benchmark snapshot.** The table below tracks one model generation and is preserved as a teaching snapshot, not current purchasing guidance.

*Table 2: Historical benchmark snapshot of embedding model generation (scores rounded from vendor-reported public benchmarks; date-stamped, not current rankings).*

| Model and dimension setting | MTEB average (English) | Relative RAM per 100K vectors (`float32`) | Notes |
|---|---|---|---|
| `text-embedding-ada-002` (`1536d`) | `61.0` | ~614 MB | Legacy fixed-dimension model; weak multilingual (MIRACL `31.4`) |
| `text-embedding-3-small` (`512d` / `1536d`) | `61.6` / `62.3` | ~205 MB / ~614 MB | Cheap baseline; MIRACL multilingual `44.0` |
| `text-embedding-3-large` (`256d`) | `62.0` | **~102 MB** | Beats 1536d `ada-002` at one-sixth the vector size |
| **`text-embedding-3-large` (`1024d`)** | **`64.1`** | **~410 MB** | Sweet spot: retains 99.2% of full 3072d score at one-third the RAM and storage |
| `text-embedding-3-large` (`3072d`) | `64.6` | ~1,228 MB | Full dimensionality; MIRACL multilingual `54.9` |

> [!warning] Technical rigor note: the MTEB/MIRACL table is a historical snapshot
> These scores are date-stamped from an earlier model generation and are small, rounded vendor-reported numbers. Public leaderboards (MTEB, MIRACL, BEIR) change continuously as new models ship, and benchmark contamination and task-mix changes make cross-generation comparisons unreliable. **Verify the current leaderboard and re-run your own retrieval evaluation on your corpus before model selection**; do not copy these rows as if they were current rankings.

Treat benchmark rows as historical evidence that MRL dimension truncation is worth testing, not as a lookup table. The next pitfall appears as soon as you apply that truncation manually in code [3].

> [!warning] Re-normalize after truncating dimensions in your own code
> If you pass `dimensions=1024` to an embeddings API, the API slices the first 1024 floats and **L2-normalizes them for you**. If you slice an existing 3072d vector down to 1024d in your own code (`vec[:1024]`), its length will be less than 1.0, so you **must** divide by its L2 norm (`vec[:1024] / np.linalg.norm(vec[:1024])`) before storing or computing dot products.

Dimension handling and filtering failures both look like mysterious recall drops, so test the normalization assumption explicitly.

> [!question]- Think first: You truncate a 3072-dimension embedding to 1024 dimensions in Python and store it with cosine similarity. Recall looks slightly worse than expected and raw dot-product ranking looks wrong. What did you likely miss?
> **Solution:** Slicing a vector changes its L2 norm below 1.0, so you must L2-normalize the 1024-dimension prefix before storing it. The API path normalizes automatically when you pass `dimensions=1024`, but manual slicing does not.
>
> **Why:** Dot-product and Euclidean scores depend on vector length, and cosine similarity computed over unnormalized vectors can mask the intended prefix geometry when mixing with other precomputed norms.

### 2.4 Dense, sparse, late-interaction, and cross-encoder architectures

Modern search engineering uses four distinct neural architectures, trading off **precomputation speed** against **token-level interaction depth**. Chip Huyen's *AI Engineering* splits retrieval into **term-based** (exact keywords over an inverted index) and **embedding-based** (vectors and ANN) rather than sparse versus dense, because learned sparse models like SPLADE behave like embedding retrieval despite outputting sparse vectors [4].

*Figure 1: Three neural scoring architectures compared: dense bi-encoder, late interaction, and cross-encoder reranker.*

```mermaid
flowchart LR
    subgraph Bi["1. Dense Bi-Encoder (Fast Recall)"]
        Q1["Query"] --> Enc1["Encoder"] --> VQ["1 Vector q (1024d)"]
        D1["Chunk"] --> Enc2["Encoder"] --> VD["1 Vector d (1024d)"]
        VQ & VD --> Dot["Single Dot Product q · d"]
    end

    subgraph Col["2. Late Interaction — ColBERT (Medium)"]
        Q2["Query: 8 tokens"] --> CEnc1["Encoder"] --> MQ["8 Token Vectors"]
        D2["Chunk: 400 tokens"] --> CEnc2["Encoder"] --> MD["400 Token Vectors"]
        MQ & MD --> MaxSim["MaxSim Operator: Sum of max token-pair dot products"]
    end

    subgraph CE["3. Cross-Encoder Reranker (Highest Precision)"]
        QD["[CLS] Query + Chunk [SEP]"] --> Trans["Full Cross-Attention Across Every Query & Chunk Token"] --> Score["Relevance Score in [0, 1]"]
    end
```

*Table 3: Neural and lexical retrieval architectures compared by index footprint, query-time compute, strength, and limitation.*

| Architecture | What is stored in the index | Query-time compute | Strength | Limitation |
|---|---|---|---|---|
| **Dense bi-encoder** (`text-embedding-3`, `BGE-M3` dense, `Voyage-3`) | **1 dense vector per chunk** (for example `1024 floats` = 4 KB) | One query embedding plus sub-millisecond HNSW dot product | Fast at million-chunk scale; matches synonyms and cross-lingual queries | Compresses a 500-token chunk into a single vector ("information bottleneck"); weak on exact unseen strings |
| **Lexical / sparse** (`BM25`, `SPLADE++`, `BGE-M3` sparse) | Inverted index of `(token_id, weight)` pairs | Fast inverted-list lookup (~5–15 ms) | Exact match on error codes (`0x80070005`), hostnames, ticket IDs, and acronyms | BM25 misses synonyms; SPLADE adds learned term expansion [6] |
| **Late interaction** (`ColBERTv2`, `jina-colbert-v2`) | **1 small vector per token** in the chunk (for example $400 \times 128\text{d}$) | $\text{Score}(q,d) = \sum_{i \in q} \max_{j \in d} (\mathbf{q}_i \cdot \mathbf{d}_j)$ (`MaxSim`) | Token-level precision without full cross-attention at query time | 10–30× larger storage footprint; best used as a second-stage reranker inside the vector database |
| **Cross-encoder reranker** (`Cohere rerank-v3.5`, `bge-reranker-v2-m3`) | **Nothing precomputed**; runs on raw text of top candidates | Full Transformer forward pass on 50 `(query, chunk)` pairs (~80–200 ms on GPU) | Highest relevance accuracy; sees exact word order, negation, and multi-clause relationships | Too slow for more than ~200 chunks; must pair with stage-1 dense plus BM25 retrieval [5] |

### 2.5 ANN index algorithms inside the vector database

Exact **k-nearest neighbors (k-NN)** compares the query vector against every vector in the database: accurate, but too slow at scale. Production systems use **Approximate Nearest Neighbor (ANN)** algorithms that trade a small amount of recall for massive speedups, typically reducing search from $O(n)$ scanning to roughly $O(\log n)$ graph traversal.

*Table 4: Approximate nearest-neighbor algorithms and their trade-offs [2][4].*

| Algorithm | Core idea | Main trade-off |
|---|---|---|
| **LSH** (Locality-Sensitive Hashing) | Hash similar vectors into the same bucket | Fast, low-memory build; lower accuracy and slower queries |
| **HNSW** (Hierarchical Navigable Small World) | Multi-layer graph connecting similar vectors | Very fast queries and high recall; heavy RAM and build time |
| **IVF** (Inverted File Index) | K-means clusters (~100–10,000 vectors per cluster); search nearest centroids | Balanced memory and speed; sensitive to cluster count |
| **PQ** (Product Quantization) | Split vectors into lower-dimensional compressed subvectors | Dramatically smaller memory and faster distance math; slight precision loss |
| **Annoy** | Random binary trees splitting the vector space | Simple, lightweight read-only index; less accurate than HNSW |

Compare vector indexes using four **ANN-Benchmarks** metrics: **recall** (fraction of true nearest neighbors found), **QPS** (queries per second), **build time**, and **index size**.

**HNSW in detail.** HNSW builds a multi-layer proximity graph, like a highway system [2]:

- **Top layer (layers 2–3):** a few long-range "expressway" nodes spanning the vector space. Search starts here and takes giant leaps toward the query vector $\mathbf{q}$.
- **Middle layer (layer 1):** intermediate regional connections.
- **Bottom layer (layer 0):** contains every chunk vector connected to its closest neighbors; greedy local search finds the exact neighborhood of $\mathbf{q}$.

*Figure 2: Hierarchical graph structure of HNSW with sparse long-range upper layers and a dense base layer.*

```mermaid
flowchart TB
    L2["Layer 2 (sparse long-range expressway)"] --> L1["Layer 1 (regional shortcuts)"]
    L1 --> L0["Layer 0 (all vectors, local neighborhood links)"]
    Q["Query vector q"] --> L2
    L0 --> K["Top-K nearest candidates"]
```

Three HNSW tuning parameters dominate operations:

1. **`M` (default `16`–`32`):** max bidirectional edges per node. Higher `M` improves recall on high-dimensional vectors at the cost of more RAM.
2. **`efConstruction` (default `100`–`200`):** search beam width while building the graph at ingest time. Higher means better graph quality and slower indexing.
3. **`efSearch` or `ef` (default `64`–`128`):** search beam width at query time. Increase `efSearch` if Recall@K against exact brute-force search drops below 98% [2].

> [!question]- Think first: Production monitoring shows ANN Recall@10 against exact brute-force search dropped from 99% to 91%, but every chunk and query embedding is unchanged. Which HNSW parameter should you change first, and what is the trade-off?
> **Solution:** Raise `efSearch` first because it widens the query-time beam without rebuilding the graph; measure the latency increase. If recall remains low, raise `M` or `efConstruction` and rebuild the index at higher RAM and ingest cost.
>
> **Why:** `efSearch` controls the exploration breadth during search, while `M` and `efConstruction` determine graph connectivity and build quality; `efSearch` is the cheapest knob to test first [2].

### 2.6 Vector quantization and pre-filtering versus post-filtering

**Quantization** cuts RAM when full 32-bit floats (`float32` = 4 bytes per dimension) become the primary infrastructure cost:

- **Scalar quantization (`SQ8` / `int8`):** maps each `float32` value into a 1-byte signed integer `[-127, 127]`, giving **4× RAM reduction** with under 1% recall loss.
- **Binary quantization (`BQ` / `1-bit`):** collapses each float to a single bit (`1` if $v_i > 0$, `0` otherwise) and compares vectors with CPU `XOR + POPCNT` instructions, giving **32× RAM reduction** and ultra-fast scoring.
- **Oversampling plus rescoring:** fetch the top $4 \times K$ candidates using the compressed `int8` or `1-bit` vectors in RAM, then rescore just those $4 \times K$ candidates using full `float32` vectors stored on SSD.

**Pre-filtering beats post-filtering.** Suppose a user belongs to `allowed_groups = ["grp-docs-viewers"]`, which covers **5% of the documents** in a multi-tenant index:

- **Naive post-filtering (broken):** run global HNSW vector search first, returning 10 chunks of which 9 belong to `grp-restricted`, then discard the 9 unauthorized chunks, leaving the user with **only 1 result or 0 results** even though many matching authorized documents exist.
- **Pre-filtering / filterable HNSW (Qdrant, Azure AI Search, pgvector 0.8+):** evaluates the metadata predicate *during* graph traversal, or falls back to an exact filtered scan when filter selectivity is very small, guaranteeing the full **Top-K authorized chunks**. This is also a security boundary, covered in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]].

> [!question]- Think first: Why does an ACL-filtered query for a small tenant return zero results on a shared index even though 20 authorized documents match, and why is this both an accuracy and a security problem?
> **Solution:** The index is post-filtering after a global HNSW search, so the top-K slots are filled by unauthorized chunks from other tenants and then discarded. The fix is filterable HNSW or a pre-filter metadata predicate applied during traversal.
>
> **Why:** Post-filtering cannot guarantee Top-K authorized recall, and relying on the model or prompt to discard retrieved chunks turns an authorization boundary into a probabilistic prompt instruction.

### 2.7 SQLite FTS5 as a complementary lexical retrieval layer

Vector search is not the only lightweight index. **SQLite FTS5 (Full-Text Search 5)** builds an inverted index from tokens to rows and ships with a built-in BM25 ranking function [6]. It needs no embedding model, no GPU, and no vector cache, so a complete process can stay around **15–20 MB of RSS**.

SQLite **WAL (write-ahead log) mode** lets one writer append changes to a separate `-wal` file while multiple readers keep a consistent snapshot, giving concurrent reads and writes without a database server process. A typical FTS5 query looks like this:

```sql
SELECT observation_id, title, snippet(observations_fts, 2, '...', '...', 12) AS excerpt,
       bm25(observations_fts) AS score
FROM observations_fts
WHERE observations_fts MATCH 'cache AND invalidat*'
ORDER BY score ASC
LIMIT 10;
```

FTS5 supports boolean operators, phrases in double quotes, and prefix matches with `*`. Note that **`bm25()` returns negative scores**, so ascending order puts the best matches first. The trade-off is purely lexical: FTS5 finds what you actually wrote, not a synonym you never used, so searchable titles, keywords, and tags at save time directly improve recall, and wrap phrases in double quotes or strip punctuation to avoid `MATCH` syntax errors. In a full retrieval stack, pair FTS5 or BM25 with dense vectors through hybrid search rather than choosing one.

## 3. Cross-domain connections

- **Indexing and inverted search:** [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture, Indexing, and SPL Essentials]] shows how raw events are tokenized and indexed separately from query-time search, mirroring the inverted-index layer that FTS5 and BM25 provide beside dense vectors.
- **Storage tiers for vectors and snapshots:** [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage|Azure Blob Storage]] covers object storage tiers, immutability, and versioning that matter when persisting raw embeddings, re-index snapshots, and quantized vector segments.
- **Index build automation:** [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions Workflows, Runners, and Reusable Pipelines]] maps to scheduled re-embedding jobs and evaluation gates that must run whenever the embedding model or dimension setting changes.
- **Deploying a vector service:** [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform|Azure Kubernetes Service (AKS) with Terraform]] covers infrastructure lifecycle for self-hosted vector databases and GPU reranker pods with persistent storage and scaling.

## 4. Common traps and troubleshooting

*Table 5: Embedding and vector search troubleshooting matrix.*

| Symptom | Root cause | Diagnostic signal | Fix |
|---|---|---|---|
| Retrieval quality collapses immediately after swapping embedding models | Query and chunks are embedded in different coordinate spaces | Query vector similarity scores cluster near random; stored dimension or model tag differs | Re-embed every chunk with the new model and version; store model and dimension metadata on each index |
| Dot-product and cosine rankings disagree | Vectors are not L2-normalized or dimensions were truncated manually without re-normalizing | Vector norms drift from 1.0 | Normalize at write and query time, or enforce cosine/dot consistency |
| Manual dimension truncation degrades recall | Prefix sliced in code retains norm below 1.0 | Compare normalized versus raw storage scores | Divide prefix by its L2 norm before storing |
| Filtered query returns 0 or 1 result although tens of matches exist | Naive post-filtering after global HNSW search | Log candidate count before and after metadata filter | Enable filterable HNSW or payload index on ACL fields |
| Exact error codes, hostnames, or IDs never surface | Dense bi-encoder averages rare tokens into a single vector | Lexical retriever finds the code but dense ranks it low | Add BM25 or FTS5 hybrid search and fuse rankings |
| RAM or cost grows faster than expected with index size | Full `float32` vectors in RAM at high dimension | Index memory footprint per vector matches `dimensions × 4` bytes | Use MRL dimension truncation, SQ8 or binary quantization with oversampling and rescoring |
| ANN query recall falls below production bar | HNSW search beam too narrow or graph underbuilt | Compare ANN Top-K to brute-force exact Top-K | Raise `efSearch` first, then `M` or `efConstruction` and rebuild |
| FTS5 query throws a syntax error | Unescaped quotes or punctuation in `MATCH` | Error message on `MATCH` clause | Wrap phrases in double quotes or strip punctuation before querying |

**Bad versus good index design:**

- **Bad:** Embedding raw 1,000-token chunks with an outdated model at 3,072 dimensions, keeping all vectors in RAM as `float32`, and filtering tenant access after global vector search.
- **Good:** Chunk 400–700 tokens with contextual headers, embed with a documented model and MRL dimension such as 1024d, L2-normalize, store quantized `int8` or `1-bit` vectors with full-precision rescoring, and apply a filterable HNSW metadata predicate for access groups.

## 5. Expert judgment (when to use and when not to)

*Table 6: Retrieval architecture selection guidance by workload and constraints.*

| Context | Recommendation | Why |
|---|---|---|
| Technical docs with exact codes, hostnames, and IDs | Always pair dense vectors with lexical retrieval (BM25 or FTS5) | Dense single-vector compression loses rare exact strings; lexical search preserves them [4][6] |
| Small local corpus on a constrained machine | Start with SQLite FTS5 and add a small local embedding model only when paraphrases dominate | FTS5 costs about 15–20 MB RSS and no GPU; vectors add hundreds of MB for local models |
| Million-chunk production index | HNSW with `M=16`, `efConstruction=128`, `efSearch=64`, quantized storage, and payload indexes on filters | Fast queries and high recall at manageable RAM, with pre-filtering that preserves Top-K [2] |
| High-dimensional vectors with tight RAM budget | MRL truncation to 1024d plus SQ8, oversampled rerank with full vectors | Large memory savings with small accuracy loss; rescoring recovers precision [3] |
| Strict lexical-only queries over a stable schema | BM25 inverted index may outperform dense search and is cheap to tune | Exact terms and acronyms dominate; skip embedding cost and staleness |
| Multi-tenant or ACL-filtered index | Filterable HNSW or tenant isolation with pre-filter metadata | Post-filtering fails on both recall and security boundaries |

Avoid choosing an embedding model solely from a stale leaderboard row or tutorial default; run a retrieval evaluation on your own labeled queries, measure recall at the exact dimension and architecture you will serve, and keep an index manifest with model, version, dimension, normalization, and quantization settings. Also avoid late-interaction or cross-encoder rerankers as a first-stage index over the whole corpus: their token-level storage and compute costs only make sense after a broad candidate sweep.

## Active recall

**1. After L2 normalization, why can a vector store compute only dot products instead of cosine similarity, and what changes if vectors are not normalized?**

> [!success]- Show solution
> **Answer:** When both query and chunk vectors have L2 norm 1.0, cosine similarity $\frac{\mathbf{q}\cdot\mathbf{d}}{\|\mathbf{q}\|\|\mathbf{d}\|}$ simplifies to $\mathbf{q}\cdot\mathbf{d}$, and Euclidean distance ranking is a monotonic function of the same score. Without normalization, dot product scales with vector length and can rank long or high-norm vectors incorrectly unless cosine or explicit normalization is used.
>
> **Why:** Skipping the square-root denominator makes dot product faster on SIMD hardware, which is why normalized embeddings store and search with inner product by default.

**2. How does Matryoshka Representation Learning let you cut storage, and what must you do after manually slicing a vector?**

> [!success]- Show solution
> **Answer:** MRL trains contrastive loss on nested prefixes so the first 256 or 1024 dimensions remain independently useful [3]. If you slice an existing vector in your own code, re-normalize the prefix by its L2 norm before storing or scoring; API dimension parameters perform that normalization for you.
>
> **Why:** Truncation shortens the vector and shrinks its norm, breaking unit-length assumptions for dot-product and Euclidean ranking.

**3. Compare a dense bi-encoder, a ColBERT late-interaction index, and a cross-encoder reranker on what they store and where they belong in the pipeline.**

> [!success]- Show solution
> **Answer:** A dense bi-encoder stores one vector per chunk and serves as a fast first-stage recall engine. ColBERT stores one small vector per token and uses MaxSim for token-level scoring, usually as a second-stage reranker inside the vector database because storage is 10–30× larger. A cross-encoder stores nothing precomputed, runs full cross-attention on query-chunk pairs, and belongs only on the top 50–150 candidates for highest precision [5].
>
> **Why:** Precomputation cost and token-level interaction depth trade off directly: more interaction means better relevance but too much query-time compute for whole-corpus search.

**4. Why does post-filtering break tenant-isolated retrieval on a shared HNSW index, and what are the two remedies?**

> [!success]- Show solution
> **Answer:** Global HNSW search returns Top-K chunks first, and if 95% of the index belongs to other tenants, nearly all slots are unauthorized and discarded, leaving too few or zero authorized results. Use filterable HNSW that applies the metadata predicate during traversal, or fall back to an exact filtered scan when selectivity is very low; physically separate indexes per tenant are also valid.
>
> **Why:** The filter must influence which candidates are explored, not merely discard candidates after the search has already spent its K slots.

**5. When would a small local retrieval system reasonably choose SQLite FTS5 over a dense vector index, and what limitation must it accept?**

> [!success]- Show solution
> **Answer:** Choose FTS5 when the corpus is small, resources are constrained (about 15–20 MB RSS, no GPU), and queries depend on exact terms, identifiers, or boolean/prefix syntax. It accepts the limitation that lexical search finds only terms actually written, not unseen synonyms or paraphrases, so hybrid search with dense vectors is needed when vocabulary mismatch dominates [6].
>
> **Why:** FTS5 provides a lightweight inverted index with BM25 ranking but lacks semantic generalization.

## References

[1] Jacob Devlin, Ming-Wei Chang, Kenton Lee et al. (2018). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — Defines bidirectional Transformer encoders that underpin dense bi-encoder and cross-encoder architectures.

[2] Yu. A. Malkov, D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs.* arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — Introduces HNSW, its multi-layer graph structure, and tuning parameters for approximate vector search.

[3] Aditya Kusupati, Gantavya Bhatt, Aniket Rege et al. (2022). *Matryoshka Representation Learning.* arXiv:2205.13147. https://arxiv.org/abs/2205.13147 — Introduces nested-prefix training that enables dimension truncation with graceful accuracy trade-offs.

[4] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — Chapter 6 frames term-based vs. embedding-based retrieval, ANN index trade-offs, and embedding model selection.

[5] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Defines the Transformer self-attention architecture used by bi-encoders and cross-encoder rerankers.

[6] Stephen Robertson, Hugo Zaragoza (2009). *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389 — Formalizes BM25 lexical scoring implemented by SQLite FTS5 and lexical indexes.
