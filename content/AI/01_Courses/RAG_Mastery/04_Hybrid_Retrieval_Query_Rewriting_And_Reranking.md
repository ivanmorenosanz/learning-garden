---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Qdrant — Hybrid and Multi-Stage Queries"
  - "Qdrant — Hybrid Search with Reranking"
  - "Microsoft Azure Architecture Center — RAG Information Retrieval Phase"
  - "Anthropic — Contextual Retrieval and Reranking Benchmarks"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]"
tags:
  - ai
  - ai-engineering
  - course
  - rag
  - hybrid-search
  - bm25
  - rrf
  - reranking
created: 2026-12-22
updated: 2026-12-22
---

# 04 — Hybrid Retrieval, Query Rewriting, and Reranking

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] · Prev: [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search|03 — Vector embeddings and similarity search]] · Next: [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security|05 — RAG evaluation and security]]

**In one sentence:** Dense vectors miss exact identifiers and BM25 misses paraphrases, so production RAG fuses both rankings with RRF, reranks the merged candidates with a cross-encoder, and rewrites messy user queries before searching.

## Chapter objective

By the end of this chapter you will be able to:

- Explain and apply BM25 term weighting, saturation, and length normalization.
- Compute Reciprocal Rank Fusion by hand and compare it with distribution-based score fusion.
- Add a cross-encoder reranking stage with candidate limits and a relevance floor.
- Apply conversational condensing, query decomposition, step-back prompting, and HyDE.
- Decide when single-pass RAG is insufficient and choose among agentic RAG, CRAG, Self-RAG, and GraphRAG.

## Prerequisites

- Completed [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search|Chapter 03 — Vector embeddings and similarity search]].
- Read [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]] for the complete formulas, worked examples, and architecture comparison.
- Optional: review [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]] for the architecture table behind dense, sparse, and cross-encoder stages.

## Guided walkthrough

Single-vector embeddings compress a 500-token chunk into one vector, which works for paraphrases but loses exact identifiers such as error codes, hostnames, and ticket numbers. Hybrid retrieval combines lexical precision with semantic recall, then uses a reranker to restore accuracy.

### Key idea 1 — Why dense-only fails on technical text

| Query type | Example | Dense alone | BM25 alone | Hybrid |
|---|---|---|---|---|
| Exact error or case ID | "What causes error `0x80070005` in `INC-3908`?" | Averages hex digits into a generic error concept | Matches exact tokens | Exact ID plus surrounding context |
| Acronym, hostname, SKU | "Which database runs on `APP-SRV-01` for Tenant A?" | Splits an unseen hostname into arbitrary subwords | High weight on the rare string | Exact server plus architectural role |
| Conceptual paraphrase | "Why does the screen freeze when opening an app?" | Matches the timeout description | Zero shared words | Semantic match preserved |

BM25 scores each query term using inverse document frequency, term frequency saturation, and document length normalization:

$$\text{BM25}(D, Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot (1 - b + b \cdot \frac{|D|}{\text{avgdl}})}$$

Rare identifiers receive a large IDF multiplier, repeated terms saturate around $k_1 + 1$ with $k_1$ around 1.2–1.5, and length normalization with $b$ around 0.75 penalizes long chunks that mention a term once by chance.

### Key idea 2 — Reciprocal Rank Fusion

Raw scores cannot be added directly: cosine similarity is bounded and clustered, while BM25 is unbounded and varies with query length. RRF discards magnitudes and uses only each chunk's rank in each retriever:

$$\text{RRF}(d) = \sum_{m \in \{\text{dense}, \text{bm25}\}} \frac{w_m}{k + r_m(d)}$$

Using $k = 60$ and equal weights, consider a query like *"Tenant A image-versioning rollback wait time"*:

| Chunk | Description | Dense rank | BM25 rank | RRF calculation | Final rank |
|---|---|---|---|---|---|
| **B** | Exact Tenant A rollback runbook | #2 | #2 | $1/62 + 1/62 = 0.03226$ | **#1** |
| C | Tenant A inventory listing mentioning "Tenant A" many times | #18 | #1 | $1/78 + 1/61 = 0.02921$ | #2 |
| A | Generic image rollback guide without tenant scope | #1 | not in top 50 | $1/61 = 0.01639$ | #3 |

Dense alone would promote the wrong-environment guide; BM25 alone would reward keyword stuffing. RRF promotes the chunk endorsed by both retrievers.

Distribution-based score fusion normalizes scores per query using mean and standard deviation, which can help when one retriever has a large score lead. Start with RRF because it has no calibration to break, and benchmark DBSF once you have a labeled evaluation set. Full details are in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]].

> [!question]- Think first: A query with two rare error codes makes BM25 scores huge and cosine scores stay near 0.8. What happens if you fuse with a fixed weighted sum?
> The raw BM25 score dominates and dense retrieval effectively disappears. RRF removes scale dependence by using rank positions instead.

### Key idea 3 — Cross-encoder reranking

Hybrid search plus RRF casts a wide net for high recall, typically 50–150 candidates. A cross-encoder reranker then performs full token-by-token cross-attention between the query and each candidate, recognizing negation, causal direction, and scope conditions. It outputs a calibrated relevance score; keep the top 5–15 chunks and drop candidates below a minimum relevance floor so noise never reaches the prompt.

```mermaid
flowchart LR
    Q["User query"] --> QR["Query rewriting<br/>condense · decompose · HyDE"]
    QR --> D["Dense top-N"]
    QR --> B["BM25 top-N"]
    D --> RRF["RRF merge<br/>top 50-150"]
    B --> RRF
    RRF --> CE["Cross-encoder reranker"]
    CE --> TOP["Top 5-15 above score floor"]
    TOP --> LLM["Grounded prompt + answer"]
```

### Key idea 4 — Query transformation before retrieval

| Pattern | When to use | How it works |
|---|---|---|
| **Conversational condensing** | Every multi-turn chat session | Rewrite the latest message with recent history into a standalone, pronoun-free query |
| **Multi-query decomposition** | Comparison or multi-part questions | Split into two to four sub-queries, retrieve in parallel, merge candidates, then rerank |
| **Step-back prompting** | Deep troubleshooting edge cases | Retrieve both the specific symptom query and a broader architectural concept query |
| **HyDE** | Zero-shot conceptual queries where question wording differs from documentation | Generate a hypothetical answer passage for dense retrieval while keeping the real query words for BM25 |

HyDE should not run without BM25 because the hypothetical passage may invent internal acronyms. Conversational condensing is the highest-value default for any chat interface.

### Key idea 5 — When single-pass RAG is not enough

- **Agentic RAG** exposes search and read-section tools so the model can follow cross-references like "for firewall rules, see the network page".
- **Corrective RAG (CRAG)** grades retrieved chunks as correct, ambiguous, or incorrect and rewrites or expands the query before generation when relevance is low.
- **Self-RAG** trains the model to emit reflection tokens about whether retrieval is needed and whether each segment is supported.
- **GraphRAG** extracts an entity-relationship graph and precomputes community summaries for global sensemaking questions such as "what are the top root causes across all incidents this year", where top-K chunk retrieval structurally fails.

The full architecture table and trade-offs live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]].

> [!question]- Think first: Users ask "What are the main themes across all 300 incident reports?" Top-K retrieval returns ten unrelated chunks. Which architecture change addresses this?
> A global sensemaking question needs GraphRAG community summaries or a structured aggregation tool, not a larger top-K vector query.

## Practical application

Implement RRF for a two-retriever toy query and compare the merged ranking with each retriever's order. Then add a reranker threshold.

```python
# Pseudocode:
# dense_ranks = {"B": 2, "A": 1, "C": 18}
# bm25_ranks  = {"B": 2, "C": 1}
# rrf = {c: sum(1/(60 + r) for r in ranks if r) for c, ranks in ...}
# sort and print; then drop candidates below 0.25 reranker score.
```

A correct result ranks the chunk present near the top of both lists first, and after reranking removes off-topic tail chunks. A failing result adds raw cosine and BM25 scores together or reranks only five candidates from a single retriever.

## Active recall

**Question 1:** Why can raw cosine and BM25 scores not be added linearly?

> [!info]- Solution
> **Answer:** Their scales are incomparable: cosine is bounded and tightly clustered while BM25 is unbounded and depends on query terms and lengths.
>
> **Why:** Any fixed weight mix will be dominated by BM25 on long rare-term queries and by cosine on short queries.

**Question 2:** What does RRF measure instead of raw scores?

> [!info]- Solution
> **Answer:** Each document's 1-based rank position in each retriever, combined as the sum of inverse rank offsets.
>
> **Why:** Rank-based fusion is scale-independent and rewards chunks endorsed by multiple retrievers.

**Question 3:** Why use a cross-encoder only on a candidate set rather than the full index?

> [!info]- Solution
> **Answer:** It runs a full transformer pass per query-chunk pair, which is too slow for thousands of chunks but precise on 50–150.
>
> **Why:** Pairing fast high-recall retrieval with expensive high-precision reranking matches each model to its economics.

**Question 4:** When should conversational query condensing run?

> [!info]- Solution
> **Answer:** On every multi-turn session after the first turn, before embedding or searching.
>
> **Why:** Follow-up messages contain pronouns and omitted context that cause poor retrieval if sent raw.

## Further investigation

- Canonical mechanics: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]].
- Practice defaults: [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]].
- Retrieval evaluation: [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security|05 — RAG evaluation and security]].
- Cross-domain notes: [[Citrix/CitrixCloud/03_Adaptive_Transport_EDT|Adaptive Transport (EDT)]] for latency-path trade-offs, and [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Architecture, Indexing, and SPL Essentials]] for lexical search fundamentals.

## Technical rigor note

> [!warning] Technical rigor note
> Reranker model names and benchmark values in the source material are time-sensitive; verify current models and measure recall and latency on your own corpus. BM25 defaults vary by library (`k1` between 1.2 and 1.5, `b` around 0.75) and toy tutorials often use very small chunks that are not production defaults. The RRF worked example was rewritten with a generic tenant release-runbook scenario.
