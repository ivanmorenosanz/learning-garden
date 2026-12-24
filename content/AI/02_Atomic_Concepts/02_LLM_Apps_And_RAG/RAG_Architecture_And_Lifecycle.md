---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 6"
  - "Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts"
  - "Vaswani et al. (2017) — Attention Is All You Need"
  - "Robertson & Zaragoza (2009) — The Probabilistic Relevance Framework: BM25 and Beyond"
  - "Cormack et al. (2009) — Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods"
  - "Malkov & Yashunin (2016) — Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs"
  - "Es et al. (2023) — Ragas: Automated Evaluation of Retrieval Augmented Generation"
related:
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
tags:
  - ai
  - ai-engineering
  - rag
  - architecture
  - retrieval
created: 2026-12-22
updated: 2026-12-24
---

# RAG Architecture and Lifecycle

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#02 — LLM applications and RAG|LLM Applications and RAG]]

> [!abstract] Abstract
> Retrieval-Augmented Generation (RAG) conditions a pretrained language model at inference time on external passages fetched from a searchable non-parametric store [1]. A decoupled indexing pipeline parses, chunks, enriches, and encodes documents into dense vectors, lexical postings, and access-control metadata, while a runtime pipeline authenticates the caller, rewrites the query, retrieves and reranks candidates, and assembles a grounded prompt [1][3]. RAG exists because parametric memory is frozen at training time, compresses specific facts lossily, and cannot enforce per-user permissions or produce verifiable citations, whereas long-context windows still suffer attention dilution, cost, latency, and middle-of-context accuracy loss [2]. This note covers the end-to-end architecture, the six-stage lifecycle, the decision boundary between RAG, fine-tuning, and long context, and the retrieval primitives that every companion atom builds upon [1][3][8].

**In one sentence:** Retrieval-Augmented Generation (RAG) grounds a pretrained language model in external, fresh, permission-checked documents by retrieving relevant chunks at query time and passing them into the context window as verifiable evidence.

**If you remember only one thing:** RAG turns a closed-book exam into an open-book exam: an offline indexing pipeline prepares clean chunks with embeddings, lexical terms, and ACL metadata, and an online pipeline retrieves, reranks, and grounds the answer — and long context windows complement this architecture rather than replacing it.

## 1. Intuition and formal definitions

A pretrained LLM is like a brilliant engineer taking a **closed-book exam**: it reasons well, but it never saw your private documents, its knowledge stopped at the training cutoff, and when it does not know a specific parameter or SLA it guesses plausibly (**hallucination**). Every LLM application therefore relies on two fundamentally different kinds of memory [1].

> [!note] Formal definition: parametric versus non-parametric memory
> **Parametric memory** is the knowledge encoded in the model weights $\theta$, updated only by pretraining or fine-tuning and queried through a forward pass $p_\theta(y \mid x)$. **Non-parametric memory** is an explicit external corpus $\mathcal{D}$ that is indexed offline and accessed at inference time through a retriever $p_\eta(z \mid x)$ that returns passages $z \in \mathcal{D}$ [1]. RAG couples the two by marginalizing over retrieved passages:
>
> $$p_\theta(y \mid x) \approx \sum_{z \in \text{Top-}K(x)} p_\eta(z \mid x)\, p_\theta(y \mid x, z)$$
>
> where $x$ is the user query, $y$ is the generated answer, $z$ is a retrieved chunk, $p_\eta(z \mid x)$ is the retriever's relevance distribution over chunks, and $K$ is the number of passages passed into the prompt [1].

*Table 1: Parametric versus non-parametric memory in an LLM application [1][3].*

| Memory type | Where it lives | How it is updated | Strengths | Failure modes |
|---|---|---|---|---|
| **Parametric memory** | Inside the billions of floating-point weights $\theta$ of the neural network | Pretraining or fine-tuning (GPU hours or days) | Fast grammatical fluency, general world knowledge, reasoning patterns, coding syntax | Frozen at training cutoff; knows nothing about private internal documents; compresses facts lossily (confident hallucinations); cannot cite sources or enforce per-user permissions |
| **Non-parametric memory** | External searchable stores (vector indexes, full-text indexes, SQL databases) | Instant document upsert or deletion (milliseconds or seconds) | Exact verbatim quotes, up-to-the-minute freshness, clickable source citations, document-level ACL filtering | Requires a retrieval pipeline that finds the right passages within the context window budget |

> [!info] New to RAG?
> Think of a research assistant with two rooms: a well-organized archive that is re-indexed whenever a document changes, and a reading desk where the assistant fetches only the pages needed for your question instead of hauling the entire library to the desk. The archive is the non-parametric store; the assistant's trained reasoning is the parametric model.

**RAG turns every query into an open-book exam** by splitting the work into two decoupled pipelines. The **indexing pipeline** runs offline or on an event-driven sync: convert raw documents into clean Markdown, slice them into self-contained chunks, prepend contextual headers and metadata, and encode each chunk both as a dense vector (for meaning) and as lexical terms (for exact identifiers). The **retrieval and generation pipeline** runs per request: authenticate the user, build an ACL filter, transform and embed the query, fetch candidate chunks with hybrid search, rerank them with a cross-encoder, and pass the best passages into the prompt with instructions to answer and cite.

**Why retrieval and generation are decoupled.** The two pipelines have different scaling laws, failure modes, and update frequencies. Re-embedding a changed document takes seconds and does not require a training job, while changing the generator prompt only affects the online path. Decoupling also lets engineers evaluate retrieval independently of generation, which is the core discipline behind [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]].

## 2. Deep-dive mechanics

### 2.1 End-to-end reference architecture

*Figure 1: Reference RAG architecture separating the offline indexing pipeline from the runtime retrieval and generation pipeline.*

```mermaid
flowchart TB
    subgraph Offline["1. Indexing Pipeline (Offline / Incremental Sync)"]
        D["Raw Documents<br/>(Wiki, Markdown, PDF, Code)"] --> P["Parse & Clean<br/>(Preserve headings, tables, code)"]
        P --> C["Structure-Aware Chunking<br/>(400-700 tokens + parent links)"]
        C --> E["Contextual Enrichment<br/>(Metadata header + 50-100 token context)"]
        E --> V["Multi-Representation Encoding<br/>(Dense Vector + BM25 Lexical Index)"]
        V --> IDX[("Search Index<br/>Vectors + Full-Text + ACL Payload")]
    end

    subgraph Online["2. Retrieval & Generation Pipeline (Runtime per Request)"]
        Q["User Query + Identity"] --> QR["Query Transformation<br/>(Condense history, Expand, Embed + ACL Filter)"]
        QR -->|"Parallel Dense + BM25<br/>with Pre-Filter"| IDX
        IDX -->|"Top-N per retriever"| FUS["Rank Fusion<br/>(Reciprocal Rank Fusion — RRF)"]
        FUS -->|"Top 50-150 candidates"| RR["Cross-Encoder Reranker<br/>(Jointly scores Query + Chunk)"]
        RR -->|"Top 5-15 grounded chunks"| PR["Grounded Prompt Assembly<br/>(System Rules + XML Chunks + Query)"]
        PR --> LLM["LLM Generation<br/>(Answer + Verifiable Citations)"]
    end
```

*Figure 1* shows the two halves of the system: the offline path transforms raw documents into a multi-representation index, and the online path turns a query plus verified identity into a grounded, cited answer. Context construction for foundation models plays the same role as feature engineering in classical ML: giving the model the exact information it needs to answer accurately without hallucinating. **RAG** pairs a **retriever** — which handles both indexing ahead of time and querying at request time — with a **generator** that reads the retrieved chunks and writes the answer [1][3].

### 2.2 The six-stage RAG lifecycle

Every downstream failure traces back to one of six stages. This note covers the architecture and the lifecycle; the companion atoms cover each stage in depth.

*Figure 2: Six-stage RAG lifecycle with the classic failure mode at each stage.*

```mermaid
flowchart LR
    S1["1. Parse and Clean"] --> S2["2. Chunk and Enrich"]
    S2 --> S3["3. Embed and Index"]
    S3 --> S4["4. Retrieve and Rerank"]
    S4 --> S5["5. Generate and Cite"]
    S5 --> S6["6. Evaluate and Secure"]
    S6 -.->|"Regression feedback"| S1
```

*Table 2: The six-stage RAG lifecycle, what each stage produces, and its classic failure mode [3].*

| Stage | What happens here | Classic failure mode |
|---|---|---|
| **1. Parse and clean** | Convert PDF/HTML/DOCX/diagrams to clean structure-preserving Markdown | PDF parser scrambles a two-column table; diagram text is ignored |
| **2. Chunk and enrich** | Split into 400–700 token sections and prepend contextual headers | Fixed-size splitter cuts a procedure in half and loses which system it belongs to |
| **3. Embed and index** | Encode chunks into dense vectors plus BM25 lexical postings plus ACL metadata | Monolingual or short-window embedding model truncates or misses non-English queries |
| **4. Retrieve and rerank** | Query rewrite, hybrid search (dense + BM25 + RRF), cross-encoder reranker | Dense-only search misses exact error code `0x80070005` or ticket `INC-1042` |
| **5. Generate and cite** | Assemble grounded prompt and generate an answer with inline citations | System prompt allows the model to fall back to pretraining guesses instead of abstaining |
| **6. Evaluate and secure** | Measure RAGAS metrics, enforce ACL pre-filters, block indirect prompt injection | Missing ACL filter leaks restricted documents across teams |

### 2.3 Tokenization, context windows, and prompt caching

To size chunks, top-$K$ budgets, latency, and cost, you need to understand how LLMs actually ingest text.

**Byte-Pair Encoding (BPE) tokenization.** LLMs read **tokens** (integers from a vocabulary of roughly 100,000–200,000 subword pieces, such as `o200k_base` or `cl100k_base`):

- **English prose:** 1 token is about 0.75 words (about 4 characters). A 400-word section is roughly 530 tokens.
- **Inflected languages (Spanish, German):** use roughly 15–30% more tokens per word than English because longer words split into more subword pieces.
- **Code, JSON, tables, hex codes, and paths:** strings like `0x80070005`, `server01.example.com`, or Markdown pipe tables consume significantly more tokens per character than prose (often 1 token per 2–3 characters).
- **Implication for RAG:** always measure chunk sizes with the actual tokenizer (`tiktoken` or the embedding model's tokenizer), never with `len(text.split())` or a character count.

**Why stuffing a 200K–1M context window fails at scale.** Modern frontier models accept 128K to 1M+ tokens. Skipping RAG and pasting all documentation into every prompt still breaks for four reasons:

1. **"Lost in the Middle" and attention dilution [2]:** transformer self-attention over tens of thousands of tokens exhibits a U-shaped retrieval curve. Models recall facts at the beginning (primacy) and the end (recency) of the prompt reliably, but accuracy drops sharply when the needed fact is buried in the middle of 100,000 irrelevant tokens.
2. **Latency (time-to-first-token):** prefilling 200,000 tokens computes attention across the entire sequence, adding seconds of latency to every turn compared with roughly 3,000 tokens of focused RAG context [4].
3. **Cost:** even at roughly USD 1–3 per million input tokens, sending 250,000 tokens on every query costs about USD 0.25–0.75 per question — roughly 50× more expensive than sending 5,000 tokens of top-$K$ chunks (about USD 0.005–0.015 per question).
4. **Access control:** you cannot cache a single static 200K-token prompt across users if different users have different document permissions.

**How prompt caching (KV-cache prefix matching) fits in.** LLM APIs cache the Key-Value attention tensors of the exact prompt prefix, cutting input token cost by 50–90% and prefill latency by up to 80% when the prefix matches byte-for-byte.

```text
[Cached Prefix: System Instructions + Tool Schemas + Static Reference Glossary]  <-- 100% Cache Hit
[Dynamic Suffix: Retrieved Top-K RAG Chunks for this Query + User Question]      <-- Computed fresh
```

Always put **static content first** (system prompt, tool definitions, few-shot examples) and **dynamic per-request content last** (retrieved RAG chunks, conversation history, current user message). Injecting dynamic RAG chunks at the top of the system prompt invalidates the KV prompt cache on every turn.

**Runnable cost comparison.** The following script makes the token-budget trade-off concrete: it compares a focused top-$K$ prompt against stuffing the full corpus into every request.

```python
def monthly_cost(prompt_tokens, requests, price_per_million=2.0):
    return requests * prompt_tokens * price_per_million / 1_000_000

focused = monthly_cost(prompt_tokens=5_000, requests=100_000)
stuffed = monthly_cost(prompt_tokens=250_000, requests=100_000)
print(f"Focused: ${focused:,.2f}  Stuffed: ${stuffed:,.2f}  Ratio: {stuffed / focused:.1f}x")
# Focused: $1,000.00  Stuffed: $50,000.00  Ratio: 50.0x
```

> [!warning] Technical rigor note: long context complements RAG, it does not replace it
> As a rough heuristic, published engineering guidance has suggested that if your entire knowledge base fits under about **200,000 tokens** (roughly 500 pages) and is shared by every user, stuffing it directly into the prompt can work without RAG. For real systems, four forces keep RAG necessary:
>
> 1. **Update frequency:** corpora change continuously; re-indexing a changed file takes seconds, while long-context stuffing requires rebuilding and re-caching a large prefix.
> 2. **ACL enforcement:** per-user permissions must filter documents before they enter the prompt; long context makes per-user subsets expensive and breaks shared prefix caching.
> 3. **Cost scaling:** token cost and prefill latency scale linearly with prompt size, so focused top-$K$ retrieval is far cheaper per request than 200K-token prompts.
> 4. **Citation precision:** retrieved chunks carry `doc_id`, section, and `updated_at` metadata, so answers can link to exact passages; stuffing a whole corpus degrades attribution and accuracy in the middle [2].
>
> Even with 1M–2M token windows, enterprise datasets grow indefinitely and rarely shrink to fit a single prompt, so the decision is usually **"long context for a small static shared corpus, RAG for everything else"**, not one replacing the other [2][3].

The decision boundary depends on corpus size, update frequency, sharing scope, and permission requirements rather than context-window size alone.

> [!question]- Think first: Your team has a 1M-token context model and a 300-page internal runbook shared by everyone. A colleague proposes deleting the retrieval pipeline entirely. Which facts should you check before agreeing?
> **Solution:** Check whether the corpus fits under the ~200K-token practical threshold, whether it is truly static and shared by all users, and whether per-user ACLs or citation precision are required. If the corpus is small, static, and universally readable, long context with prompt caching can work; otherwise token cost, prefill latency, lost-in-the-middle accuracy, and per-user filtering keep RAG necessary.

### 2.4 RAG versus fine-tuning versus long context: the decision matrix

*Table 3: Decision matrix comparing RAG, fine-tuning, and long-context stuffing [1][2][3].*

| Dimension | **RAG** | **Fine-tuning (SFT / LoRA)** | **Long-context stuffing (with prompt caching)** |
|---|---|---|---|
| **What it teaches the model** | New, changing, or private facts supplied at query time | How to behave: tone, domain syntax, structured classification, compact output style | Facts within a small, static corpus (under 50–100 pages) shared by all users |
| **Knowledge freshness** | Near real-time (seconds to re-embed a changed file) | Static (requires a new training job per update; old facts linger in weights) | Immediate (swap the text in the prompt) |
| **Verifiable citations** | Yes — each chunk carries `doc_id`, `url`, `section`, `updated_at` | No — answers emerge from blended neural weights | Yes, if prompted to cite section headers |
| **Hallucination control** | High — model can be constrained to abstain when context is empty | Low for unseen facts — fine-tuning on new facts often increases confident hallucination on adjacent questions | Moderate — distractors in a huge prompt can confuse the model |
| **Per-user ACL permissions** | Native — pre-filter vector and BM25 queries by `allowed_groups` | Impossible in a single model — weights cannot enforce row or document ACLs | Inefficient — changing the document subset per user breaks prefix caching |
| **Corpus scale limit** | Millions of documents (search latency stays roughly 20–100 ms) | Not applicable (not a document store) | Hard-capped by the context window (128K–1M tokens, roughly 200–1,500 pages max) |
| **Cost profile** | Query-time embedding plus generation cost fractions of a dollar; retraining costs thousands to six figures per run | Training job cost per update | Scales with full corpus tokens on every request |

A crisp way to split the decision: **fine-tuning teaches behavior and style; retrieval supplies facts that change without retraining; long context handles a small static shared corpus.** Models do not learn new facts reliably from fine-tuning alone, and retrieval is cheaper and more current when the problem is missing or changing facts [1][3].

### 2.5 A concrete worked example: why naive approaches break

Suppose an engineer asks an internal assistant about a release-promotion runbook:

> "When promoting a release candidate to production, how long does the script wait after the pre-flight check, and why?"

- **Raw LLM (Stage 0):** invents a generic answer ("Usually 5 to 10 minutes depending on disk size...") that is completely wrong for this script.
- **Fine-tuned LLM:** even if trained on internal scripts last month, it blends several runbooks together and cannot cite the exact file or line.
- **Grounded RAG (Stage 1+):**
  1. Hybrid search matches `"release candidate"`, `"promotion"`, and `"pre-flight check"` against `ReleasePromotion.md`.
  2. It retrieves the exact chunk containing the `## Workflow` diagram and prose: `Wait 30 min (label says 90)`.
  3. The LLM answers: "The script waits 30 minutes after the pre-flight check (note that the log label erroneously says 90 minutes) — Source: `ReleasePromotion.md`."

A chunk that says "Revenue rose 12% YoY in Q3" with no header cannot be matched by BM25 or vector search until context such as "From Acme Corp 2024 Q3 Earnings Report (Section: North America):" is prepended before indexing. The lesson generalizes to any documentation corpus: retrieval quality is upper-bounded by chunk self-containment, covered in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]].

### 2.6 Retrieval algorithms in brief: term-based, embedding-based, and hybrid

Every retriever ranks documents by relevance to the query. Rather than dividing algorithms into *sparse vs. dense* (which awkwardly groups learned sparse embeddings like SPLADE with keyword search), Chip Huyen divides them into **term-based** and **embedding-based** retrieval [3].

**Term-based (lexical) retrieval: TF-IDF, inverted index, and BM25.** Term-based retrieval matches exact keywords using two intuitions: a term appearing often in one document (**term frequency, TF**) signals relevance, while a term appearing in almost every document carries little signal (**inverse document frequency, IDF**).

$$\text{IDF}(t) = \log\frac{N}{C(t)}, \qquad \text{Score}(D, Q) = \sum_{i=1}^{q} \text{IDF}(t_i) \times f(t_i, D)$$

Here $N$ is the total number of documents, $C(t)$ is how many contain term $t$, and $f(t_i, D)$ is how often $t_i$ appears in document $D$. In a corpus of $N = 10$ documents, a term appearing in $C(t) = 2$ documents has a raw ratio of 5, versus 2 for a term appearing in 5 documents; a document mentioning that rare term 3 times contributes far more score than a stop word appearing everywhere. Search engines execute this fast with an **inverted index** mapping each term to `(document_id, term_frequency)` pairs. **Okapi BM25** improves on naive TF-IDF by normalizing for document length so long documents do not win just by having more words; typical parameters are `k1 = 1.2–1.5` and `b = 0.75` [5]. Watch for tokenization edge cases: naive word splitting breaks multi-word phrases like "hot dog", so n-grams, lowercasing, and stop-word removal help preserve intent.

**Embedding-based (semantic) retrieval and ANN algorithms.** Term-based search fails on vocabulary mismatches. Embedding-based retrieval converts chunks and queries into dense vectors and finds the $k$ nearest vectors using metrics like cosine similarity [3]. Exact k-NN compares the query vector against every vector — accurate but too slow at scale — so production systems use **Approximate Nearest Neighbor (ANN)** algorithms such as Hierarchical Navigable Small World graphs [6].

*Table 4: Approximate nearest-neighbor index trade-offs [3][6].*

| Algorithm | Core idea | Main trade-off |
|---|---|---|
| **LSH** (Locality-Sensitive Hashing) | Hash similar vectors into the same bucket | Fast, low-memory build; lower accuracy and slower queries |
| **HNSW** (Hierarchical Navigable Small World) | Multi-layer graph connecting similar vectors | Very fast queries and high recall; heavy RAM and build time |
| **IVF** (Inverted File Index) | K-means clusters (about 100–10,000 vectors per cluster); search nearest centroids | Balanced memory and speed; sensitive to cluster count |
| **PQ** (Product Quantization) | Split vectors into lower-dimensional compressed subvectors | Dramatically smaller memory and faster distance math; slight precision loss |
| **Annoy** | Random binary trees splitting the vector space | Simple, lightweight read-only index; less accurate than HNSW |

Compare indexes using four ANN-Benchmarks metrics: **recall** (fraction of true nearest neighbors found), **QPS** (queries per second), **build time**, and **index size**. Term-based search is cheaper and faster to query and index, while embedding-based search captures natural-language meaning and can be fine-tuned, though embeddings can obscure exact codes like `EADDRNOTAVAIL (99)`. Production embeddings move from TF-IDF to neural bi-encoders trained contrastively; bi-encoders embed query and document separately, while cross-encoders score query-document pairs jointly and belong in a reranking stage [3].

**Hybrid search and Reciprocal Rank Fusion (RRF).** Lexical and semantic search catch different things, so production systems run both in sequence or in parallel as an ensemble merged with RRF [3][7]:

$$\text{Score}(D) = \sum_{i=1}^{n} \frac{1}{k + r_i(D)}$$

The constant $k$ (typically 60) prevents any single rank-1 result from dominating; $r_i(D)$ is the 1-based rank of document $D$ in retriever $i$ and $n$ is the number of retrievers [7]. If Document A is ranked #1 by BM25 and #3 by vector search while Document B is ranked #2 by both, with $k = 60$:

- $\text{Score}(A) = \frac{1}{61} + \frac{1}{63} \approx 0.01639 + 0.01587 \approx 0.03227$.
- $\text{Score}(B) = \frac{1}{62} + \frac{1}{62} \approx 0.03226$ — nearly tied.

A naive $1/r$ without $k$ would give A $1.33$ and B $1.0$, wildly over-weighting rank #1. RRF only uses rank order, which is comparable across systems, so no score-calibration step is needed [7]. Evaluate retrievers separately with **context precision** (fraction of retrieved chunks that are relevant), **context recall** (fraction of all relevant chunks retrieved), and ranking metrics **NDCG**, **MAP**, or **MRR**; evaluate embeddings independently on benchmarks such as MTEB and end-to-end answer quality with RAGAS [8].

> [!question]- Think first: A developer replaces BM25 with pure dense-vector search on an error-troubleshooting knowledge base, and users suddenly cannot find exact code `EADDRNOTAVAIL (99)`. What is the cleanest fix?
> **Solution:** Switch to hybrid search combining BM25 (which excels at exact rare codes and product IDs) with dense embeddings (which handle paraphrased descriptions), then merge both ranked lists with RRF and optionally pass the pool through a cross-encoder reranker.
>
> **Why:** A single dense vector averages rare token strings into semantic context, while BM25 assigns a high IDF weight to rare codes; rank fusion preserves both signals without normalizing incompatible scores.

### 2.7 Retrieval optimization tactics and RAG beyond text

Four practical tactics sharply boost hit rates before touching the generator model:

1. **Chunking strategy:** split by fixed length, recursive structure (sections, paragraphs, sentences), or domain-specific splitters (ASTs for code, Q&A pairs for FAQs). Add a small overlap so facts are not severed across chunk boundaries; smaller chunks fit more diverse topics but double index size, embedding cost, and search space while risking document-wide context loss [3].
2. **Reranking:** use a fast, cheap retriever to pull a broad candidate set, then apply a stronger reranker (or recency weighting for time-sensitive sources) to trim to the top chunks that fit the prompt.
3. **Query rewriting:** follow-ups like "How about tenant B?" are ambiguous out of context; use a lightweight LLM step to rewrite them into standalone queries before retrieval, plus techniques such as HyDE (embed a drafted answer to find answer-like documents) and multi-query or step-back expansion.
4. **Contextual retrieval:** prepend metadata (tags, extracted error codes, related FAQ questions) or a short 50–100 token LLM-generated summary situating each chunk inside its parent document before indexing.

RAG is not limited to prose. **Multimodal RAG** retrieves images, audio, or video alongside text, either by matching metadata and captions or by using shared multimodal embeddings. **Vision-native document RAG** (for example late-interaction page-image models) embeds page images directly, avoiding lossy text OCR for complex layouts. **Tabular and SQL RAG** lets the model answer analytical questions over structured tables by generating and executing SQL queries against the database rather than pasting giant CSVs into the prompt.

### 2.8 Advanced RAG landscape

Naive top-$k$ vector retrieval fails on ambiguous queries, global corpus questions, and multi-hop reasoning. The established advanced patterns each address a different failure mode.

*Table 5: Advanced RAG variants and the failure modes they target.*

| Variant | Core idea | Best suited for |
|---|---|---|
| **Hybrid + rerank RAG** | BM25 plus dense retrieval fused with RRF, then a cross-encoder reranker | General production baseline; exact identifiers plus semantic recall |
| **CRAG (Corrective RAG)** | A lightweight evaluator grades retrieved documents and triggers fallback actions (query rewrite, web search, or discard) when quality is low | Noisy corpora where retrieval sometimes returns irrelevant evidence |
| **Self-RAG** | The model generates reflection tokens to decide when to retrieve, then critiques whether retrieved passages are relevant and whether its answer is supported | Queries that need selective or adaptive retrieval |
| **GraphRAG** | Build a knowledge graph plus community summaries from the corpus; answer global questions by summarizing graph communities | Corpus-wide aggregation questions ("main themes across 300 reports") that vector top-$K$ cannot answer |
| **Agentic RAG** | An agent plans searches, calls retrieval tools iteratively, checks evidence, and decides whether to search again | Multi-hop research, evolving questions, and mixed tool use |

A RAG system is in fact a simple **agent** whose tool is a retriever. When questions require live counts or structured aggregations, retrieval should hand off to **MCP tools** (SQL or APIs) rather than vector top-$K$; use GraphRAG for corpus-wide summaries.

> [!question]- Think first: Why is halving chunk size from 512 tokens to 256 tokens not a "free" accuracy win for embedding-based RAG?
> **Solution:** Halving chunk size doubles the number of chunks you must embed, store, and search, increasing cost and latency, and increases the chance that a chunk loses surrounding document context unless contextual headers or overlap are added. Smaller chunks improve precision but trade off context completeness and index size.
>
> **Why:** Retrieval quality is a system trade-off among precision, context completeness, index size, and ingest cost, not a monotonic function of chunk size.

### 2.9 Production reference baseline and equations

*Table 6: Recommended starting settings before sweeping hyperparameters.*

| Stage | Parameter | Recommended baseline | Notes |
|---|---|---|---|
| **Parsing** | Intermediate format | GitHub-Flavored Markdown | Preserve headings, pipe tables, callouts, and fenced code blocks |
| **Chunking** | Target chunk size | 400–700 tokens (ceiling 1,000) | Measure with the model tokenizer, never character count |
| **Chunking** | Chunk overlap | 10–15% (about 50–80 tokens) | Applied only when a single section exceeds the ceiling |
| **Enrichment** | Prepended context | Metadata header plus 50–100 token contextual summary | Prepend to both the dense embedding input and BM25 index text |
| **Embeddings** | Model and dimensions | 1024-dimension embedding models | Ensure vectors are L2-normalized ($\|\mathbf{v}\|_2 = 1.0$) |
| **Vector index** | HNSW parameters | `M = 16`, `efConstruction = 128`, `efSearch = 64` | Enable filterable HNSW payload indexes on `allowed_groups`, `status`, `doc_id` |
| **Stage 1 retrieval** | Hybrid prefetch depth | Top 50 dense plus top 50 BM25 | Pre-filtered by `allowed_groups`; fused via RRF with $k = 60$ |
| **Stage 2 reranking** | Cross-encoder reranker | Top 50 RRF to top 8–15 chunks | Apply a minimum reranker score floor to drop irrelevant tail chunks |
| **Generation** | LLM temperature | `0.0`–`0.1` | Keeps factual synthesis and inline citations deterministic |
| **Evaluation gates** | RAGAS thresholds | Recall ≥ 0.85, Precision ≥ 0.80, Faithfulness ≥ 0.95 | Run on a golden dataset before deploying changes |

*Table 7: Core RAG equations summarized.*

| Equation | Formula | Key insight |
|---|---|---|
| **L2 unit normalization** | $\hat{\mathbf{v}} = \frac{\mathbf{v}}{\sqrt{\sum_{i=1}^{d} v_i^2}}$ | Once query and document vectors are unit length, cosine similarity equals the dot product |
| **Reciprocal Rank Fusion** | $\text{RRF}(d) = \sum_{m} \frac{1}{60 + \text{rank}_m(d)}$ | Merges dense and BM25 rankings without normalizing incompatible score scales |
| **Context Recall (RAGAS)** | Supported reference claims divided by total reference claims | Measures retriever coverage: did the right chunks reach the prompt? |
| **Faithfulness (RAGAS)** | Supported generated claims divided by total generated claims | Measures generator groundedness: did the model stick strictly to the chunks? |

## 3. Cross-domain connections

- **Identity and RBAC:** retrieval security trimming maps directly onto role-based filtering in [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/02_RBAC|RBAC]]. An ACL pre-filter on `allowed_groups` is the search-index equivalent of scoping authorized actions to a role assignment; weights alone cannot enforce it.
- **Log analytics and structured search:** [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/02_Log_Analytics_And_KQL|Log Analytics and KQL]] shows the same split between exact structured queries (for live counts and aggregations) and free-text search, mirroring when RAG should hand off to SQL or API tools.
- **Transport latency and TTFT:** [[Citrix/CitrixCloud/03_Adaptive_Transport_EDT|Adaptive Transport and EDT]] illustrates how network transport behavior shapes perceived latency, an operational parallel to how prefill size and prompt caching dominate time-to-first-token in RAG.

## 4. Common traps and troubleshooting

*Table 8: RAG troubleshooting matrix linking symptoms to stages and fixes.*

| Symptom | Likely root cause | Fix |
|---|---|---|
| Bot misses exact error codes, hostnames, or ticket IDs | Dense-only retrieval averages out rare strings | Enable hybrid search (dense + BM25) fused with RRF |
| Right chunk exists but was not retrieved; chunk says "it" or "run the command" | Context loss in isolated chunks | Prepend deterministic metadata headers plus contextual retrieval summaries before embedding and BM25 |
| Bot retrieves Steps 1–3 of a procedure but cuts off Steps 4–7 | Chunk too small or split mid-procedure | Use structure-aware header splitting or parent-child retrieval returning the full parent |
| Table answers have scrambled columns or wrong port numbers | Parser read across columns or chunker sliced without repeating headers | Use layout-aware parsers; keep tables atomic or repeat header rows on every sub-chunk |
| Follow-up question returns random chunks | Raw follow-up passed directly to retrieval | Add conversational query condensing before retrieval |
| Non-English query misses English documentation | Monolingual embedding model | Use a multilingual embedding model and multilingual reranker |
| Correct chunk landed at RRF rank 18 but missed the top-5 prompt cutoff | No reranker or `top_k` too small | Add a cross-encoder reranker over top 50–100 candidates and pass top 8–15 |
| Filtered query returns 0–1 results despite 20 matching docs | Naive post-filtering after global HNSW search | Enable pre-filtering via filterable HNSW payload indexes on ACL fields |
| Bot quotes a deleted or shortened wiki section | Sync upserted new chunks but left old tail chunks | Delete by `doc_id` before inserting new chunks |
| Irrelevant chunks retrieved, yet bot invents a confident answer | System prompt lacks abstention contract or temperature too high | Enforce strict abstention, set temperature near 0, and drop chunks below reranker floor |
| Bot blends an old 2023 doc with a new 2026 doc | Both retrieved with equal weight and no recency signal | Filter `status == "active"`, boost recency on `updated_at`, show `Updated:` in each chunk header |
| Bot fails on "main themes across 300 reports" or live user counts | Using vector top-$K$ for global aggregation or live transactional queries | Use SQL/API tools (MCP) for live counts, or GraphRAG for corpus-wide summaries |

**Bad vs. good grounding instruction:**

- **Bad:** "Answer the user's question using the documents below." The model may blend pretraining guesses and unverified claims.
- **Good:** "Answer only from `<doc>` blocks. Cite the source title and section for every claim. If the documents do not contain the answer, say you cannot find it in the provided sources." Pair the instruction with a score floor and low temperature.

## 5. Expert judgment (when to use and when not to)

Use **RAG** when facts change, live in private documents, need citations, or need per-user access control. Use **fine-tuning** when the gap is behavior (tone, schema, classification, concise style) rather than facts. Use **long context** for a small, static, universally readable corpus that fits comfortably under the ~200K-token heuristic and benefits from shared prefix caching [2][3]. In practice, production systems combine them: retrieval for facts, a small adapter or strong prompt for style, and prompt caching for static instructions.

Avoid RAG as a substitute for structured queries: if the question asks for "the live count of active users" or "average ticket resolution time", a SQL or API tool is the correct interface, not vector similarity. Avoid dense-only retrieval on technical corpora rich in identifiers; hybrid plus reranking is the baseline. Avoid parent-child, GraphRAG, or agentic retrieval until simpler hybrid retrieval has been measured — each adds ingestion cost, latency, and operational surface area. Evaluate retrieval and generation separately so you fix the failing stage instead of tweaking prompts blindly [8].

## Active recall

**1. Why does a 1M-token context window not eliminate the need for RAG?**

> [!success]- Show solution
> **Answer:** Because context cost, latency, and attention dilution scale with prompt size, and because per-user ACLs and citations require selecting specific documents at query time.
>
> **Why:** Long context is practical only for small, static, shared corpora; enterprise knowledge grows indefinitely, changes frequently, and is permission-scoped per user. RAG supplies focused evidence with metadata while long context complements it for small static references [2][3].

**2. Explain parametric versus non-parametric memory in one sentence each and give one failure mode of each.**

> [!success]- Show solution
> **Answer:** Parametric memory is knowledge baked into model weights during training (failure: frozen at cutoff, lossy, hallucinates specifics); non-parametric memory is external documents retrieved at inference time (failure: needs a retrieval pipeline to find the right passages within budget).
>
> **Why:** RAG bridges them by fetching external passages into the context window, giving freshness, citations, and ACL filtering that weights cannot provide [1].

**3. A query for exact error code `EADDRNOTAVAIL (99)` returns irrelevant results while paraphrased questions work well. Which stage failed and what is the minimal fix?**

> [!success]- Show solution
> **Answer:** Stage 4 retrieval failed because dense embeddings smooth away rare exact tokens. Add BM25 lexical retrieval in parallel with dense search, fuse both lists with RRF (`k = 60`), and optionally rerank the fused pool.
>
> **Why:** Lexical retrieval rewards rare exact terms, dense retrieval captures meaning, and rank-based fusion combines both signals without normalizing incompatible raw scores [5][7].

**4. Why must static instructions and tool schemas come before retrieved RAG chunks in the prompt, and what breaks if you reverse the order?**

> [!success]- Show solution
> **Answer:** Prompt caching keys on an exact byte-for-byte prefix. If dynamic retrieved chunks appear first, the prefix changes on every request, causing cache misses.
>
> **Why:** Putting static content first and dynamic content last preserves the cached KV prefix (roughly 50–90% input cost savings and up to 80% prefill latency reduction) while still grounding the answer on fresh chunks.

**5. A runbook answer needs both a policy table row and a procedure warning from the same section, but only one chunk reaches the prompt. Which architectural mechanisms reduce this risk?**

> [!success]- Show solution
> **Answer:** Structure-aware chunking that keeps small tables and callout warnings together, overlap where splitting is unavoidable, contextual headers so separated chunks remain self-contained, or parent-child retrieval that returns the full parent section after matching a child.
>
> **Why:** Fixed-size splitting severs logically coupled evidence; enriching the chunk representation and widening the returned unit repairs retrieval recall and generation completeness simultaneously [3].

## References

[1] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — Introduces RAG and the parametric vs. non-parametric memory framing.

[2] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Demonstrates the U-shaped accuracy curve over long contexts.

[3] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — Chapter 6 frames context construction, term-based vs. embedding-based retrieval, ANN indexes, hybrid search, and production RAG baselines.

[4] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Defines the self-attention mechanism whose prefill cost scales with prompt length.

[5] Stephen Robertson, Hugo Zaragoza (2009). *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389 — Formalizes BM25 term weighting and length normalization.

[6] Yu. A. Malkov, D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs.* arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — Introduces the HNSW graph index used for fast vector retrieval.

[7] Gordon V. Cormack, Charles L. A. Clarke, Stefan Buettcher (2009). *Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods.* SIGIR 2009, 758–759 — Introduces RRF rank-based fusion with the $k=60$ smoothing constant.

[8] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Defines reference-free and reference-based RAG evaluation metrics.
