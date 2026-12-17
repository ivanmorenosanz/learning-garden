---
tags: [ai, rag, hybrid-search, bm25, rrf, reranking, graphrag, learning]
created: 2026-10-28
updated: 2026-12-17
source:
  - https://qdrant.tech/documentation/search/hybrid-queries/
  - https://qdrant.tech/documentation/tutorials-basics/reranking-hybrid-search/
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-information-retrieval
  - https://www.anthropic.com/research/contextual-retrieval
---

# 04 — Hybrid Retrieval, Query Rewriting, and Reranking

> Up: [[AI/RAG/RAG|RAG & Embeddings index]] · Previous: [[AI/RAG/03_Vector_Embeddings_And_Similarity_Search|03 — Vector embeddings & similarity search]] · Next: [[AI/RAG/05_RAG_Evaluation_And_Security|05 — RAG evaluation & security]]

## 1. Why Dense Vectors Alone Fail on Technical Documentation

Dense bi-encoder embeddings compress an entire 500-token chunk into a single vector of 1024 floats. That compression works well for conceptual paraphrases, but fails on **exact lexical tokens** that carry disproportionate meaning in engineering and enterprise environments:

| Query Type | Example User Query | Dense Vector Alone | BM25 Lexical Alone | **Hybrid (Dense + BM25)** |
|---|---|---|---|---|
| **Exact Error / Hex / Case ID** | *"What causes error `0x80070005` in `INC-3908`?"* | ❌ Averages hex digits into generic "error" concept | ✅ Matches exact token `0x80070005` & `3908` | ✅ Exact ID + surrounding error context |
| **Acronym / Hostname / SKU** | *"Which SQL database runs on `APP-SRV-01` for `Tenant-A`?"* | ❌ Unseen hostname gets split into arbitrary subword tokens | ✅ High IDF weight on rare string `APP-SRV-01` | ✅ Exact server + architectural role |
| **Conceptual / Cross-Lingual Paraphrase** | *"Why does the screen freeze when opening a published app?"* | ✅ Matches *"Seamless Launch Timeout / RSOP delay"* | ❌ Zero shared words between query and runbook | ✅ Semantic match preserved |

### How BM25 Scores Exact Terms (Intuition + Equation)
**BM25 (Best Matching 25)** scores a document $D$ for a query $Q = \{q_1, \dots, q_n\}$ by summing a weight for each query term $q_i$ that appears in $D$:

$$\text{BM25}(D, Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

Three built-in mechanisms make BM25 the gold standard for lexical retrieval:
1. **Inverse Document Frequency ($\text{IDF}(q_i)$):** Common words (`"server"`, `"the"`, `"configuration"`) appear in almost every chunk and get an IDF near $0$. Rare identifiers (`"APP-SRV-01"`, `"INC-3908"`, `"0x80070005"`) appear in only 1–2 chunks across the entire corpus and get a **massive IDF multiplier**.
2. **Term Frequency Saturation ($k_1 \approx 1.2\text{–}1.5$):** Seeing a keyword 3 times is much stronger than once, but seeing it 30 times barely adds more score (asymptotes at $k_1 + 1$).
3. **Document Length Normalization ($b \approx 0.75$):** Penalizes long, rambling chunks ($|D| > \text{avgdl}$) that happen to mention a word once by chance.

---

## 2. Merging Dense and BM25: Reciprocal Rank Fusion (RRF) vs. DBSF

### Why You Cannot Just Add Raw Scores
- A **Cosine Similarity** score is bounded in $[-1, 1]$ (typically clustered tightly between $0.45$ and $0.85$).
- A **BM25** score is unbounded in $[0, \infty)$: a 2-word query might top out at $5.1$, while a 6-word query with two rare error codes might score $34.8$.
- Any fixed linear formula like $0.7 \cdot \text{Cosine} + 0.3 \cdot \text{BM25}$ will be completely dominated by BM25 on long queries and by Cosine on short queries.

### Reciprocal Rank Fusion (RRF) — Worked Numerical Example
Introduced by Cormack et al. (2009), **RRF** discards raw score magnitudes and merges lists using only each chunk's **1-based rank position** $r_m(d) \in \{1, 2, 3, \dots\}$ in each retriever $m$:

$$\text{RRF\_Score}(d) = \sum_{m \in \{\text{dense}, \text{bm25}\}} \frac{w_m}{k + r_m(d)}$$

*(Using $k = 60$ and equal weights $w_m = 1.0$; if a chunk does not appear in a retriever's top-$N$, its contribution for that retriever is $0$.)*

Suppose a user searches *"Tenant-A vDisk seal defrag wait time"*, and our two prefetches return:

| Chunk ID | Description | Dense Rank ($r_{\text{dense}}$) & Score | BM25 Rank ($r_{\text{bm25}}$) & Score | **RRF Calculation ($k=60$)** | **Final RRF Rank** |
|---|---|---|---|---|---|
| **`Chunk_B`** | **Exact Tenant-A vDisk patching runbook (correct answer)** | **Rank #2** ($\cos = 0.81$) | **Rank #2** ($\text{BM25} = 14.2$) | $\frac{1}{60+2} + \frac{1}{60+2} = 0.01613 + 0.01613 = \mathbf{0.03226}$ | **#1 (Winner!)** |
| `Chunk_A` | Generic Windows disk defrag guide (no Tenant-A) | **Rank #1** ($\cos = 0.84$) | Not in top 50 ($\text{BM25} = 0$) | $\frac{1}{60+1} + 0 = \mathbf{0.01639}$ | **#3** |
| `Chunk_C` | Tenant-A inventory list mentioning `"Tenant-A"` 15 times | Rank #18 ($\cos = 0.52$) | **Rank #1** ($\text{BM25} = 19.4$) | $\frac{1}{60+18} + \frac{1}{60+1} = 0.01282 + 0.01639 = \mathbf{0.02921}$ | **#2** |

Notice what happened:
- Dense search alone would have ranked `Chunk_A` #1 (wrong environment).
- BM25 alone would have ranked `Chunk_C` #1 (keyword stuffing on `"Tenant-A"`).
- **RRF promoted `Chunk_B` to #1** because it was the only chunk strongly endorsed by **both** semantic meaning (#2) and lexical match (#2)!

### Distribution-Based Score Fusion (DBSF)
When one retriever has a huge score lead that RRF's rank-only formula would flatten out, **DBSF** normalizes each retriever's scores per query using its mean $\mu$ and standard deviation $\sigma$:

$$s_{\text{norm}}(d) = \frac{s(d) - (\mu - 3\sigma)}{(\mu + 3\sigma) - (\mu - 3\sigma)}$$

Start with **RRF** (zero hyperparameters to break); benchmark **DBSF** or weighted RRF once you have a labeled evaluation set.

---

## 3. Stage 2: Cross-Encoder Reranking

Hybrid search + RRF casts a wide net (**high recall**, fetching the top 50–150 candidates in ~15–30 ms). However, RRF still relies on independent single-vector and bag-of-words scores.

Passing those 50–150 candidates along with the user query into a **Cross-Encoder Reranker** (`Cohere rerank-v3.5`, `Voyage rerank-2`, `Azure Semantic Ranker`, or local `BAAI/bge-reranker-v2-m3`) performs **full token-by-token cross-attention** between the query and each chunk:
1. Recognizes negation, causal direction, and exact condition matching (*"applies to Tenant-A, not Tenant-B"*).
2. Outputs a calibrated relevance score $p \in [0, 1]$.
3. Allows you to select the **Top 5–15 chunks** AND apply a **minimum relevance floor** (e.g. drop any chunk with reranker score $< 0.25$) so irrelevant noise never enters the LLM prompt.

---

## 4. Query Transformation Patterns (Before Retrieval)

Users type conversational shorthand, ambiguous follow-ups, or multi-part questions. Running a fast query-transformation step before retrieval fixes query-document mismatch:

```mermaid
flowchart TB
    U["Raw User Input"] --> T1 & T2 & T3 & T4
    T1["1. Conversational Condensing<br/>'What about for Tenant-B?'<br/>-> 'How is Power BI RLS configured for Tenant-B?'"]
    T2["2. Multi-Query Decomposition<br/>'Compare PVS vs MCS boot flow'<br/>-> SubQ1: 'PVS target boot flow'<br/>-> SubQ2: 'MCS target boot flow'"]
    T3["3. Step-Back Prompting<br/>Specific symptom -> also retrieve<br/>underlying architecture principle"]
    T4["4. HyDE (Hypothetical Doc Embedding)<br/>Draft a plausible answer paragraph<br/>and embed it for dense search"]
```

| Pattern | When to Use It | How It Works |
|---|---|---|
| **1. Conversational Query Condensing** | **Every multi-turn chat session** (`turn > 1`) | Rewrite the user's latest message + last 3 turns into a standalone, pronoun-free search query before hitting the vector/BM25 index. |
| **2. Multi-Query / Sub-Query Decomposition** | Comparison questions (*"Compare X and Y"*) or multi-part questions | Break into $2\text{–}4$ atomic sub-queries, execute hybrid retrieval for each in parallel, union the candidates, and rerank. |
| **3. Step-Back Prompting** | Troubleshooting deep edge cases | Generate both the specific symptom query AND a broader "step-back" concept query (e.g. *"How does Citrix Cloud Connector VDA registration work?"*) so the LLM gets both the error note and the architectural rules. |
| **4. HyDE (Hypothetical Document Embeddings)** | Zero-shot conceptual queries where question phrasing differs sharply from manual prose | Have a fast LLM generate a short hypothetical answer passage, and use its dense vector for the **dense** prefetch while keeping the user's real words for the **BM25** prefetch. *(Never use HyDE alone without BM25, as the hypothetical passage may guess wrong internal acronyms.)* |

---

## 5. Advanced RAG Architectures: Agentic RAG, CRAG, Self-RAG & GraphRAG

When single-pass `Retrieve → Rerank → Generate` is not enough, four advanced architectures address specific structural limits:

```mermaid
flowchart LR
    Q[Query] --> RET[Hybrid Retrieve + Rerank]
    RET --> EVAL{"Relevance Grader<br/>(CRAG / Agentic Check)"}
    EVAL -->|"High confidence"| GEN[Generate Grounded Answer]
    EVAL -->|"Low / Missing info<br/>(Iteration <= 3)"| REW["Rewrite Query / Follow Link<br/>/ Call MCP Tool"] --> RET
```

| Architecture | Problem It Solves | How It Works |
|---|---|---|
| **1. Agentic RAG** | A document chunk says *"For firewall ports, see `16_Firewall_ACL`"* — single-pass RAG doesn't follow the link. | Expose `search_docs(query, filters)` and `read_doc_section(doc_id, section)` as tools to the agent loop. The LLM inspects initial results and issues a targeted second read if a cross-reference is needed. |
| **2. Corrective RAG (CRAG)** | Retrieved chunks are low-relevance or ambiguous, risking hallucination if passed blindly to the generator. | A lightweight evaluator grades retrieved chunks as `Correct`, `Ambiguous`, or `Incorrect`. If `Incorrect`, it rewrites the query (or triggers a broader search / live tool call) before generation. |
| **3. Self-RAG** | The generator needs to critique its own support and utility sentence-by-sentence. | The model emits reflection tokens grading whether retrieval is needed, whether each generated segment is supported by the passage (`IsSup`), and whether the response is useful (`IsUse`). |
| **4. GraphRAG (Knowledge Graph + Vector RAG)** | **Global sensemaking queries** (*"What are the top recurring root causes across all 200 incidents this year?"*) where top-$K=10$ chunk retrieval structurally fails because no single chunk holds the global summary. | At ingest time, extract an **Entity-Relationship Knowledge Graph** (`Server → hosts → Service → had_incident → Case`) and pre-compute hierarchical **community summaries** (Leiden clustering). Route specific factual queries to Hybrid Vector+BM25 RAG and global/multi-hop topology queries to Graph traversal + community summaries. |

## Sources

- [Qdrant — Hybrid and Multi-Stage Queries (RRF & DBSF)](https://qdrant.tech/documentation/search/hybrid-queries/)
- [Qdrant — Hybrid Search with Reranking](https://qdrant.tech/documentation/tutorials-basics/reranking-hybrid-search/)
- [Microsoft Azure Architecture Center — RAG Information Retrieval Phase](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-information-retrieval)
- [Anthropic — Contextual Retrieval & Reranking Benchmarks](https://www.anthropic.com/research/contextual-retrieval)

Next: [[AI/RAG/05_RAG_Evaluation_And_Security|05 — RAG evaluation and security]]
