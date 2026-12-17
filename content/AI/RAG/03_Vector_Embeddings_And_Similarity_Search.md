---
tags: [ai, rag, embeddings, vectors, hnsw, quantization, learning]
created: 2026-10-28
updated: 2026-12-17
source:
  - https://developers.openai.com/api/docs/guides/embeddings
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-generate-embeddings
  - https://qdrant.tech/documentation/search-patterns/choose-embedding-model/
---

# 03 — Vector Embeddings and Similarity Search

> Up: [[AI/RAG/RAG|RAG & Embeddings index]] · Previous: [[AI/RAG/02_Document_Parsing_Chunking_And_Contextual_Retrieval|02 — Document parsing & chunking]] · Next: [[AI/RAG/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 — Hybrid retrieval & reranking]]

## 1. How Embedding Models Turn Meaning into Geometry

An **embedding model** is a neural network (typically a bidirectional Transformer encoder trained with **contrastive learning** over hundreds of millions of `(query, relevant_passage)` pairs) that maps a variable-length piece of text into a fixed-length vector of real numbers:

$$\text{embed}(\text{"How do I reset a hung Citrix session?"}) \longrightarrow \mathbf{v} = [0.031, -0.084, 0.112, \dots, 0.019] \in \mathbb{R}^d$$

During contrastive training (InfoNCE loss), the model adjusts its weights so that:
- A question and its true answer passage (or two paraphrases in English and Spanish) produce vectors pointing in **nearly the same direction** (small angle $\theta \approx 0^\circ$, $\cos\theta \to 1$).
- Unrelated passages produce vectors that are **nearly orthogonal** ($\theta \approx 90^\circ$, $\cos\theta \approx 0$) or opposite.

> [!danger] Coordinate Space Incompatibility
> Dimension #42 of `text-embedding-3-large` has **zero mathematical relationship** to Dimension #42 of `BAAI/bge-m3` or `text-embedding-3-small`.
> 1. You **must** embed user queries with the **exact same model, version, and dimension setting** used to embed your document chunks.
> 2. If you switch embedding models, you must re-embed every chunk in your index.

---

## 2. Vector Math by Hand: Cosine Similarity, Dot Product & L2 Normalization

To retrieve the chunks most relevant to a query vector $\mathbf{q} \in \mathbb{R}^d$, the vector store scores candidate chunk vectors $\mathbf{d} \in \mathbb{R}^d$ using one of three geometric metrics:

| Metric | Equation | Range | What It Measures |
|---|---|---|---|
| **1. Dot Product (Inner Product)** | $$\mathbf{q} \cdot \mathbf{d} = \sum_{i=1}^{d} q_i d_i$$ | $(-\infty, +\infty)$ (or $[-1, 1]$ if unit-normalized) | Sum of element-wise products. Scales with vector lengths $\|\mathbf{q}\|_2 \|\mathbf{d}\|_2 \cos\theta$. |
| **2. Cosine Similarity** | $$\cos(\theta) = \frac{\mathbf{q} \cdot \mathbf{d}}{\|\mathbf{q}\|_2 \, \|\mathbf{d}\|_2}$$ | $[-1, +1]$ | Cosine of the angle $\theta$ between vectors, **independent of vector length**. |
| **3. Euclidean Distance ($L_2$)** | $$\|\mathbf{q} - \mathbf{d}\|_2 = \sqrt{\sum_{i=1}^{d} (q_i - d_i)^2}$$ | $[0, +\infty)$ (smaller = closer) | Straight-line distance between vector tips in $\mathbb{R}^d$. |

### Worked Numerical Example (Why L2 Normalization Is Everything)

Suppose in a tiny 3-dimensional space ($d = 3$) we have already **L2-normalized** every vector so its length $\|\mathbf{v}\|_2 = \sqrt{v_1^2 + v_2^2 + v_3^2} = 1.0$:

- **Query vector $\mathbf{q}$** (*"reset hung VDA session"*):
  $$\mathbf{q} = [0.60, \; 0.80, \; 0.00] \quad \left(\|\mathbf{q}\|_2 = \sqrt{0.36 + 0.64 + 0} = 1.0\right)$$
- **Chunk A $\mathbf{d}_A$** (*"Force-logoff procedure for unresponsive Citrix sessions"*):
  $$\mathbf{d}_A = [0.64, \; 0.76, \; 0.114] \quad \left(\|\mathbf{d}_A\|_2 \approx 1.0\right)$$
- **Chunk B $\mathbf{d}_B$** (*"Monthly SQL KPI table refresh schedule"*):
  $$\mathbf{d}_B = [-0.10, \; 0.20, \; 0.975] \quad \left(\|\mathbf{d}_B\|_2 \approx 1.0\right)$$

Now compute their **Dot Products** ($\mathbf{q} \cdot \mathbf{d}$):
- **Chunk A:** $\mathbf{q} \cdot \mathbf{d}_A = (0.60)(0.64) + (0.80)(0.76) + (0.00)(0.114) = 0.384 + 0.608 + 0 = \mathbf{0.992}$
- **Chunk B:** $\mathbf{q} \cdot \mathbf{d}_B = (0.60)(-0.10) + (0.80)(0.20) + (0.00)(0.975) = -0.060 + 0.160 + 0 = \mathbf{0.100}$

Because $\|\mathbf{q}\|_2 = \|\mathbf{d}\|_2 = 1.0$:
1. **Cosine Similarity equals the Dot Product directly:** $\cos(\theta_A) = \frac{0.992}{1.0 \times 1.0} = 0.992$ ($\theta_A \approx 7.3^\circ$, a strong match), whereas $\cos(\theta_B) = 0.100$ ($\theta_B \approx 84.3^\circ$, nearly orthogonal).
2. **Squared Euclidean Distance is a direct linear function of Cosine Similarity:**
   $$\|\mathbf{q} - \mathbf{d}\|_2^2 = \|\mathbf{q}\|_2^2 + \|\mathbf{d}\|_2^2 - 2(\mathbf{q}\cdot\mathbf{d}) = 2\bigl(1 - \cos(\theta)\bigr)$$
   So for Chunk A, $\|\mathbf{q}-\mathbf{d}_A\|_2 = \sqrt{2(1 - 0.992)} = 0.126$, and for Chunk B, $\|\mathbf{q}-\mathbf{d}_B\|_2 = \sqrt{2(1 - 0.100)} = 1.342$.

> [!tip] Practical Takeaway
> When your vectors are L2-normalized to unit length (the default for OpenAI `text-embedding-3-*`, Voyage, and normalized BGE/Cohere), **Cosine Similarity, Dot Product, and Euclidean Distance produce the exact same ranking order**, and **Dot Product is the fastest to compute** on modern SIMD CPUs because it skips the square-root denominator on every comparison.

---

## 3. Matryoshka Representation Learning (MRL)

Traditional embedding models spread semantic signal evenly across all $d$ dimensions: if you sliced the first 512 numbers out of a 1536-dim `text-embedding-ada-002` vector, retrieval quality collapsed.

Modern models (`text-embedding-3-large`, `text-embedding-3-small`, `Nomic`, `Jina v3`, `BGE-M3`) are trained with **Matryoshka Representation Learning (MRL)** — applying the contrastive loss simultaneously to nested prefixes of the vector ($d \in \{256, 512, 1024, 1536, 3072\}$):

```text
Full 3072-d vector: [ d_1 .. d_256 | d_257 .. d_1024 | d_1025 .. d_3072 ]
                     └─ Coarse ───┘
                     └────────── High Precision ─────┘
                     └─────────────────────── Maximum Nuance ───────────┘
```

### Benchmark vs. Memory Tradeoff (OpenAI MTEB & MIRACL)

| Model & Dimension Setting | MTEB Average (English) | Relative RAM per 100K Vectors (`float32`) | Notes |
|---|---|---|---|
| `text-embedding-ada-002` (`1536d`) | `61.0` | ~614 MB | Legacy fixed-dimension model (weak on multilingual: MIRACL `31.4`) |
| `text-embedding-3-small` (`512d` / `1536d`) | `61.6` / `62.3` | ~205 MB / ~614 MB | Cheap baseline; MIRACL multilingual `44.0` |
| `text-embedding-3-large` (`256d`) | `62.0` | **~102 MB** | Beats 1536d `ada-002` at **1/6th the vector size** |
| **`text-embedding-3-large` (`1024d`)** | **`64.1`** | **~410 MB** | **Sweet spot:** retains 99.2% of full 3072d score at **1/3rd the RAM/storage** |
| `text-embedding-3-large` (`3072d`) | `64.6` | ~1,228 MB | Full dimensionality; MIRACL multilingual `54.9` |

> [!warning] Always Re-Normalize After Truncating Dimensions
> If you pass `dimensions=1024` to the OpenAI API, the API slices the first 1024 floats and **L2-normalizes them for you**. If you slice an existing 3072d vector down to 1024d in your own code (`vec[:1024]`), its length will be $< 1.0$, so you **must** divide by its L2 norm (`vec[:1024] / np.linalg.norm(vec[:1024])`) before storing or computing dot products.

---

## 4. Dense vs. Sparse vs. Late-Interaction vs. Cross-Encoder

Modern search engineering uses four distinct neural architectures, trading off **precomputation speed** against **token-level interaction depth**:

```mermaid
flowchart LR
    subgraph Bi["1. Dense Bi-Encoder (Fast Recall)"]
        Q1[Query] --> Enc1[Encoder] --> VQ["1 Vector q (1024d)"]
        D1[Chunk] --> Enc2[Encoder] --> VD["1 Vector d (1024d)"]
        VQ & VD --> Dot["Single Dot Product<br/>q · d"]
    end

    subgraph Col["2. Late Interaction — ColBERT (Medium)"]
        Q2[Query: 8 tokens] --> CEnc1[Encoder] --> MQ["8 Token Vectors"]
        D2[Chunk: 400 tokens] --> CEnc2[Encoder] --> MD["400 Token Vectors"]
        MQ & MD --> MaxSim["MaxSim Operator:<br/>Sum of max token-pair dot products"]
    end

    subgraph CE["3. Cross-Encoder Reranker (Highest Precision)"]
        QD["[CLS] Query + Chunk [SEP]"] --> Trans["Full Cross-Attention<br/>Across Every Query & Chunk Token"] --> Score["Relevance Score ∈ [0, 1]"]
    end
```

| Architecture | What Is Stored in Index | Query-Time Compute | Strength | Limitation |
|---|---|---|---|---|
| **1. Dense Bi-Encoder** (`text-embedding-3`, `BGE-M3` dense, `Voyage-3`) | **1 dense vector per chunk** (e.g. `1024 floats` = 4 KB) | 1 query embedding + sub-millisecond HNSW dot product | Fast at million-chunk scale; matches synonyms and cross-lingual queries | Compresses an entire 500-token chunk into a single vector ("information bottleneck"); weak on exact unseen strings |
| **2. Lexical / Sparse** (`BM25`, `SPLADE++`, `BGE-M3` sparse) | Inverted index of `(token_id, weight)` pairs | Fast inverted-list lookup (~5–15 ms) | Exact match on error codes (`0x80070005`), hostnames, ticket IDs, and acronyms | BM25 misses synonyms; SPLADE adds learned term expansion |
| **3. Late Interaction (`ColBERTv2`, `jina-colbert-v2`)** | **1 small vector per token** in the chunk (e.g. $400 \times 128\text{d}$) | $\text{Score}(q,d) = \sum_{i \in q} \max_{j \in d} (\mathbf{q}_i \cdot \mathbf{d}_j)$ (`MaxSim`) | Token-level precision without running full cross-attention at query time | $10\text{–}30\times$ larger storage footprint; best used as a **second-stage reranker** inside the vector DB |
| **4. Cross-Encoder Reranker** (`Cohere rerank-v3.5`, `bge-reranker-v2-m3`) | **Nothing precomputed** (runs on raw text of top-50 candidates) | Full Transformer forward pass on 50 `(query, chunk)` pairs (~80–200 ms on GPU) | Highest relevance accuracy; sees exact word order, negation, and multi-clause relationships | Too slow to run on $> 200$ chunks; **must** be paired with Stage-1 Dense + BM25 retrieval |

---

## 5. Inside the Vector Database: HNSW, Quantization & Pre-Filtering

### 5.1 HNSW (Hierarchical Navigable Small World) Graph Index
How does a vector database find the top 50 closest vectors out of $1{,}000{,}000$ without computing $1{,}000{,}000$ dot products?
**HNSW** builds a multi-layer proximity graph, like a highway system:
- **Top Layer (Layer 2–3):** Contains only a few long-range "expressway" nodes spanning the vector space. Search starts here and takes giant leaps toward the query vector $\mathbf{q}$.
- **Middle Layer (Layer 1):** Intermediate regional connections.
- **Bottom Layer (Layer 0):** Contains every chunk vector connected to its closest neighbors. Greedy local search finds the exact neighborhood of $\mathbf{q}$.

**Three HNSW tuning parameters you will encounter:**
1. **`M` (default `16`–`32`):** Max bidirectional edges per node. Higher `M` improves recall on high-dimensional vectors at the cost of more RAM.
2. **`efConstruction` (default `100`–`200`):** Search beam width used *while building* the graph at ingest time. Higher = better graph quality, slower indexing.
3. **`efSearch` / `ef` (default `64`–`128`):** Search beam width used *at query time*. Increase `efSearch` if Recall@K against exact brute-force search is below 98%.

### 5.2 Vector Quantization (Cutting RAM by 4× to 32×)
When an index grows large, keeping full 32-bit floats (`float32` = 4 bytes per dimension) in RAM becomes the primary infrastructure cost:
- **Scalar Quantization (`SQ8` / `int8`):** Maps each `float32` value into a 1-byte signed integer `[-127, 127]` (**4× RAM reduction**, < 1% recall loss).
- **Binary Quantization (`BQ` / `1-bit`):** Collapses each float to a single bit (`1` if $v_i > 0$, `0` otherwise) and compares vectors with CPU `XOR + POPCNT` instructions (**32× RAM reduction**, ultra-fast).
- **Oversampling + Rescoring:** Fetch the top $4 \times K$ candidates using the compressed `int8` or `1-bit` vectors in RAM, then rescore just those $4 \times K$ candidates using the full `float32` vectors stored on SSD.

### 5.3 Why Pre-Filtering (Filterable HNSW) Beats Post-Filtering
Suppose a user belongs to `allowed_groups = ["grp-tenant-a"]`, which covers **5% of the documents** in a multi-tenant index:
- **Naive Post-Filtering (Broken):** Runs global HNSW vector search first (returning 10 chunks, 9 of which belong to `grp-tenant-b`), then discards the 9 unauthorized chunks — leaving the user with **only 1 result (or 0 results!)**.
- **Pre-Filtering / Filterable HNSW (Qdrant, Azure AI Search, pgvector 0.8+):** Evaluates the metadata predicate *during* graph traversal (or falls back to an exact filtered scan when the filter selectivity is very small), guaranteeing that you always get the full **Top-$K$ authorized chunks**.

## Sources

- [OpenAI — Vector Embeddings Guide](https://developers.openai.com/api/docs/guides/embeddings)
- [Microsoft Azure Architecture Center — RAG Generate Embeddings Phase](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-generate-embeddings)
- [Qdrant — How to Choose an Embedding Model](https://qdrant.tech/documentation/search-patterns/choose-embedding-model/)

Next: [[AI/RAG/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 — Hybrid retrieval, query rewriting, and reranking]]
