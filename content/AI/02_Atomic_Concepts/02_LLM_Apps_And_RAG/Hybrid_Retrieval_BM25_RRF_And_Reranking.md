---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Qdrant — Hybrid and Multi-Stage Queries (RRF and DBSF)"
  - "Qdrant — Hybrid Search with Reranking"
  - "Microsoft Azure Architecture Center — RAG Information Retrieval Phase"
  - "Anthropic — Contextual Retrieval and Reranking Benchmarks"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 6"
  - "AI Engineering from Scratch, Phase 11 — LLM Engineering, Lessons 06 and 07"
  - "RAG track notes 03, 04, and 06"
related:
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
tags:
  - ai
  - ai-engineering
  - rag
  - hybrid-search
  - bm25
  - rrf
  - reranking
  - graphrag
created: 2026-12-22
updated: 2026-12-22
---

# Hybrid Retrieval, BM25, RRF, and Reranking

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#02 — LLM applications and RAG|02 — LLM applications and RAG]]

**In one sentence:** Hybrid retrieval combines lexical BM25 with dense semantic search, fuses their incompatible rank orders with Reciprocal Rank Fusion, and refines the merged candidate pool with a cross-encoder reranker before generation.

**If you remember only one thing:** Dense embeddings and BM25 fail on different query types, so run both, fuse them by rank with RRF (`k = 60`) instead of adding raw scores, and rerank the top 50 RRF candidates down to the best 8–15 chunks for the prompt.

## 1. Intuition and mental model

Imagine two librarians searching the same archive. One is a literal index clerk who looks up the exact words you typed, so she finds error code `0x80070005` instantly but cannot help when you describe a symptom in different words. The second librarian reads for meaning, so she finds the runbook about launch timeouts when you ask why an app freezes, but she blurs rare codes and hostnames into vague concepts.

Hybrid retrieval hires both librarians and combines their ranked lists. Simply averaging their scores fails because the literal clerk reports scores on a totally different scale from the semantic librarian; instead you trust each list's ordering and reward documents that appear near the top of both lists. A cross-encoder reranker is then a senior reviewer who reads the query and the top candidates side by side with full attention, catching negations and exact conditions that neither fast first pass could see.

This note builds directly on the bulk vector search from [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]] and the chunk quality from [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]. When single-pass retrieval is still insufficient, advanced loops such as Agentic RAG, CRAG, Self-RAG, and GraphRAG add planning, grading, or graph structure.

## 2. Internal mechanics (deep dive)

### 2.1 Why dense vectors alone fail on technical documentation

Dense bi-encoder embeddings compress an entire 500-token chunk into a single vector of 1024 floats. Compression works for conceptual paraphrases, but fails on **exact lexical tokens** that carry disproportionate meaning in engineering environments:

| Query type | Example user query | Dense vector alone | BM25 lexical alone | Hybrid (dense + BM25) |
|---|---|---|---|---|
| Exact error, hex, or case ID | "What causes error `0x80070005` in case INC-3908?" | Fails: averages hex digits into a generic error concept | Succeeds: matches exact token `0x80070005` and `3908` | Succeeds: exact ID plus surrounding error context |
| Acronym, hostname, or SKU | "Which database runs on APP-SRV-01 for Tenant A?" | Fails: unseen hostname splits into arbitrary subword tokens | Succeeds: high IDF weight on the rare string `APP-SRV-01` | Succeeds: exact server plus architectural role |
| Conceptual or cross-lingual paraphrase | "Why does the screen freeze when opening a published app?" | Succeeds: matches "Seamless Launch Timeout" or "RSOP delay" | Fails: zero shared words between query and runbook | Succeeds: semantic match preserved |

Chip Huyen frames the same split as **term-based** retrieval (TF-IDF, inverted index, BM25) versus **embedding-based** retrieval (vectors and ANN). Term-based retrieval is cheap and fast to query and index, but fails on vocabulary mismatch; embedding-based retrieval captures natural-language meaning and can be finetuned, but can obscure exact codes like `EADDRNOTAVAIL (99)`. Lexical search also needs care with tokenization: naive splitting breaks multi-word phrases like "hot dog", so n-grams, lowercasing, and stop-word handling preserve intent.

### 2.2 Term-based retrieval foundations: TF-IDF, inverted index, and Okapi BM25

Term-based retrieval matches exact keywords using two intuitions: a term appearing often in one document (**term frequency, TF**) signals relevance to that topic, while a term appearing in almost every document (like "the" or "for") carries little signal (**inverse document frequency, IDF**). In plain English, **TF-IDF** rewards documents that repeat rare, informative query words:

$$\text{IDF}(t) = \log\frac{N}{C(t)}, \qquad \text{Score}(D, Q) = \sum_{i=1}^{q} \text{IDF}(t_i) \times f(t_i, D)$$

Here $N$ is the total number of documents, $C(t)$ is how many contain term $t$, and $f(t_i, D)$ is how often $t_i$ appears in document $D$. **Worked example:** in a corpus of $N = 10$ documents, a rare term appearing in $C(t) = 2$ documents has raw ratio $N/C(t) = 5$, versus $10/5 = 2$ for a common term. If document $D$ mentions that rare term 3 times, it contributes far more score than a stop word appearing everywhere.

Search engines like Elasticsearch (built on Lucene) execute this with an **inverted index**, a lookup table mapping each term to the list of `(document_id, term_frequency)` pairs containing it. **Okapi BM25 (Best Matching 25)** improves on naive TF-IDF by normalizing term-frequency scores for document length so long documents do not win simply by having more words. It remains a fast, formidable baseline out of the box.

BM25 scores a document $D$ for a query $Q = \{q_1, \dots, q_n\}$ by summing a weight for each query term $q_i$ that appears in $D$:

$$\text{BM25}(D, Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

Three built-in mechanisms make BM25 the gold standard for lexical retrieval:

1. **Inverse document frequency ($\text{IDF}(q_i)$):** common words ("server", "the", "configuration") appear in almost every chunk and get an IDF near 0. Rare identifiers ("APP-SRV-01", "INC-3908", "0x80070005") appear in only one or two chunks across the corpus and get a **massive IDF multiplier**.
2. **Term frequency saturation ($k_1 \approx 1.2\text{–}1.5$):** seeing a keyword 3 times is much stronger than once, but seeing it 30 times barely adds more score because the term asymptotes at $k_1 + 1$.
3. **Document length normalization ($b \approx 0.75$):** penalizes long, rambling chunks ($|D| > \text{avgdl}$) that mention a word once by chance.

> [!warning] Technical rigor note: BM25 `k1=1.2` (toy code) versus `k1=1.5` (cheat sheet), and rerank pool sizing drift
> The from-scratch lesson fixture instantiates `BM25(k1=1.2, b=0.75)` as a demonstration default; the production cheat-sheet baseline and the original RAG track note use $k_1 \approx 1.5$, $b \approx 0.75$. Both sit in the commonly cited $k_1 \in [1.2, 2.0]$ range, and the right value is corpus-dependent: `k1=1.2` is a fine starting fixture, `k1=1.5` a common production start, and neither should be treated as a universal constant. Tune $k_1$ and $b$ on a labeled query set.
>
> Rerank pool guidance also drifted across sources: the lesson calls `retrieval_pool=15` and mentions a rule of thumb of $N \ge 3 \times K$ candidates for $K$ final chunks, while the production baseline is **Top 50 dense + Top 50 BM25 → RRF ($k=60$) → Top 50 reranked → Top 8–15 chunks** for the prompt. `3×K` is a minimum sizing heuristic for small experiments; a 50-candidate pool is the safer default for cross-encoder reranking on real documentation, balanced against the 80–200 ms GPU cost per batch.

### 2.3 Merging dense and BM25: reciprocal rank fusion versus DBSF

**Why you cannot just add raw scores.** A cosine similarity score is bounded in $[-1, 1]$ and typically clustered tightly between 0.45 and 0.85. A BM25 score is unbounded in $[0, \infty)$: a 2-word query might top out at 5.1, while a 6-word query with two rare error codes might score 34.8. Any fixed linear formula such as $0.7 \cdot \text{Cosine} + 0.3 \cdot \text{BM25}$ will be dominated by BM25 on long queries and by cosine on short queries.

**Reciprocal Rank Fusion (RRF).** Introduced by Cormack et al. (2009), RRF discards raw score magnitudes and merges lists using only each chunk's **1-based rank position** $r_m(d) \in \{1, 2, 3, \dots\}$ in each retriever $m$:

$$\text{RRF\_Score}(d) = \sum_{m \in \{\text{dense}, \text{bm25}\}} \frac{w_m}{k + r_m(d)}$$

Using $k = 60$ and equal weights $w_m = 1.0$; if a chunk does not appear in a retriever's top-$N$, its contribution for that retriever is 0. The smoothing constant $k$ stops a single rank-1 result from dominating too harshly: naive $1/r$ would give a document ranked #1 and #3 a score of $1 + 0.33 = 1.33$ versus $0.5 + 0.5 = 1.0$ for #2 and #2, whereas with $k = 60$ those two documents are almost tied at `0.032266` and `0.032258`.

**Worked example (two retrievers, $k = 60$).** Suppose a user searches for "Tenant A image-versioning runbook wait time", and the two prefetches return:

| Chunk ID | Description | Dense rank ($r_{\text{dense}}$) and score | BM25 rank ($r_{\text{bm25}}$) and score | RRF calculation ($k=60$) | Final RRF rank |
|---|---|---|---|---|---|
| **`Chunk_B`** | **Exact Tenant A image-versioning runbook (correct answer)** | **Rank #2** ($\cos = 0.81$) | **Rank #2** ($\text{BM25} = 14.2$) | $\frac{1}{60+2} + \frac{1}{60+2} = 0.01613 + 0.01613 = \mathbf{0.03226}$ | **#1 (winner)** |
| `Chunk_A` | Generic disk optimization guide (no Tenant A) | **Rank #1** ($\cos = 0.84$) | Not in top 50 ($\text{BM25} = 0$) | $\frac{1}{60+1} + 0 = \mathbf{0.01639}$ | **#3** |
| `Chunk_C` | Tenant A inventory list mentioning "Tenant A" 15 times | Rank #18 ($\cos = 0.52$) | **Rank #1** ($\text{BM25} = 19.4$) | $\frac{1}{60+18} + \frac{1}{60+1} = 0.01282 + 0.01639 = \mathbf{0.02921}$ | **#2** |

Dense search alone would have ranked `Chunk_A` #1 (wrong environment). BM25 alone would have ranked `Chunk_C` #1 (keyword stuffing on "Tenant A"). **RRF promoted `Chunk_B` to #1** because it was the only chunk strongly endorsed by both semantic meaning (#2) and lexical match (#2).

A second compact worked case from *AI Engineering* uses the same $k = 60$: Document A ranked #1 by BM25 and #3 by vector search scores $\frac{1}{61} + \frac{1}{63} \approx 0.01639 + 0.01587 \approx 0.03227$ (`0.032266` unrounded), while Document B ranked #2 by both scores $\frac{2}{62} \approx 0.03226$ (`0.032258` unrounded), nearly tied.

**Distribution-Based Score Fusion (DBSF).** When one retriever has a huge score lead that RRF's rank-only formula would flatten out, DBSF normalizes each retriever's scores per query using its mean $\mu$ and standard deviation $\sigma$:

$$s_{\text{norm}}(d) = \frac{s(d) - (\mu - 3\sigma)}{(\mu + 3\sigma) - (\mu - 3\sigma)}$$

RRF is the safe production start because it has zero scale hyperparameters to break. Benchmark DBSF or weighted RRF once you have a labeled evaluation set.

### 2.4 Stage 2: cross-encoder reranking

Hybrid search plus RRF casts a wide net: high recall, fetching the top 50–150 candidates in roughly 15–30 ms. However, RRF still relies on independent single-vector and bag-of-words scores. Passing those 50–150 candidates along with the user query into a **cross-encoder reranker** (`Cohere rerank-v3.5`, `Voyage rerank-2`, Azure Semantic Ranker, or local `BAAI/bge-reranker-v2-m3`) performs full token-by-token cross-attention between the query and each chunk. It:

1. Recognizes negation, causal direction, and exact condition matching ("applies to Tenant A, not Tenant B").
2. Outputs a calibrated relevance score $p \in [0, 1]$.
3. Lets you select the **top 5–15 chunks** and apply a **minimum relevance floor** (for example drop any chunk with reranker score below 0.25) so irrelevant noise never enters the LLM prompt.

The division of labor is **bi-encoder for recall, cross-encoder for precision**. A fast, cheap retriever pulls a broad candidate set, then a stronger reranker trims it, optionally with recency weighting for emails, news, or stock data. Cross-encoders are too slow to score a whole corpus, so they belong strictly in stage 2. If the right chunk was retrieved at rank #18 in RRF but did not make a Top-5 prompt cutoff, adding a reranker over the top 50–100 candidates and passing top 8–15 fixes the cutoff loss.

### 2.5 Query transformation patterns before retrieval

Users type conversational shorthand, ambiguous follow-ups, or multi-part questions. Running a fast query-transformation step before retrieval fixes query-document mismatch:

```mermaid
flowchart TB
    U["Raw user input"] --> T1 & T2 & T3 & T4
    T1["1. Conversational condensing: 'What about for Tenant B?' -> 'How is row-level security configured for Tenant B?'"]
    T2["2. Multi-query decomposition: 'Compare deployment model X vs model Y' -> SubQ1 + SubQ2"]
    T3["3. Step-back prompting: specific symptom -> also retrieve underlying architecture principle"]
    T4["4. HyDE: draft a plausible answer paragraph and embed it for dense search"]
```

| Pattern | When to use it | How it works |
|---|---|---|
| **1. Conversational query condensing** | Every multi-turn chat session (`turn > 1`) | Rewrite the user's latest message plus the last three turns into a standalone, pronoun-free search query before hitting the vector and BM25 indexes |
| **2. Multi-query / sub-query decomposition** | Comparison questions ("Compare X and Y") or multi-part questions | Break into 2–4 atomic sub-queries, execute hybrid retrieval for each in parallel, union the candidates, and rerank |
| **3. Step-back prompting** | Troubleshooting deep edge cases | Generate both the specific symptom query and a broader step-back concept query (for example "How does connector registration work?") so the LLM gets both the error note and the architectural rules |
| **4. HyDE (Hypothetical Document Embeddings)** | Zero-shot conceptual queries where question phrasing differs sharply from manual prose | Have a fast LLM generate a short hypothetical answer passage, and use its dense vector for the **dense** prefetch while keeping the user's real words for the **BM25** prefetch |

Never use HyDE alone without BM25, because the hypothetical passage may guess wrong internal acronyms or invent identifiers. Also keep raw user queries for lexical matching: a hypothetical answer still helps dense retrieval match document-like phrasing, while the original tokens preserve exact codes.

### 2.6 Advanced RAG architectures: Agentic RAG, CRAG, Self-RAG, and GraphRAG

When single-pass Retrieve → Rerank → Generate is not enough, four advanced architectures address specific structural limits:

```mermaid
flowchart LR
    Q["Query"] --> RET["Hybrid Retrieve + Rerank"]
    RET --> EVAL{"Relevance grader (CRAG / Agentic check)"}
    EVAL -->|"High confidence"| GEN["Generate grounded answer"]
    EVAL -->|"Low or missing info (iteration <= 3)"| REW["Rewrite query / Follow link / Call MCP tool"] --> RET
```

| Architecture | Problem it solves | How it works |
|---|---|---|
| **1. Agentic RAG** | A chunk says "For firewall ports, see the firewall ACL note"; single-pass RAG does not follow the link | Expose `search_docs(query, filters)` and `read_doc_section(doc_id, section)` as tools to the agent loop; the LLM inspects initial results and issues a targeted second read when a cross-reference is needed |
| **2. Corrective RAG (CRAG)** | Retrieved chunks are low-relevance or ambiguous, risking hallucination if passed blindly to the generator | A lightweight evaluator grades retrieved chunks as `Correct`, `Ambiguous`, or `Incorrect`; if `Incorrect`, it rewrites the query or triggers a broader search or live tool call before generation |
| **3. Self-RAG** | The generator needs to critique its own support and utility sentence by sentence | The model emits reflection tokens grading whether retrieval is needed, whether each generated segment is supported by the passage (`IsSup`), and whether the response is useful (`IsUse`) |
| **4. GraphRAG (knowledge graph plus vector RAG)** | Global sensemaking queries ("What are the top recurring root causes across all 200 incidents this year?") where top-$K=10$ chunk retrieval structurally fails because no single chunk holds the global summary | At ingest time, extract an entity-relationship knowledge graph (`Server -> hosts -> Service -> had_incident -> Case`) and precompute hierarchical community summaries with Leiden clustering; route specific factual queries to hybrid vector plus BM25 RAG and global or multi-hop topology queries to graph traversal plus community summaries |

For live counts or transactional questions ("How many users are active right now?"), neither vector top-K nor GraphRAG is the right boundary: use structured SQL or API tools through an agent/tool protocol instead.

> [!question]- Think first: A developer replaces BM25 with pure dense-vector search on an error-troubleshooting knowledge base, and users report they cannot find exact code `EADDRNOTAVAIL (99)`. What is the cleanest fix?
> **Solution:** Switch to hybrid search combining BM25 (exact rare codes and identifiers) with dense embeddings (paraphrased descriptions), then merge both ranked lists with RRF and optionally rerank the merged pool.
>
> **Why:** A single dense vector averages rare token strings into semantic context, while BM25 gives the rare code a high IDF weight; RRF preserves both signals without normalizing incompatible scores.

Exact identifier failures are the most visible symptom of dense-only retrieval. Fusion design raises the next question: why rank-based combination works when raw scores cannot be compared.

> [!question]- Think first: Why does RRF use $1/(k + r)$ with $k = 60$ instead of directly summing raw BM25 and cosine scores?
> **Solution:** Raw scores from different retrievers live on incompatible scales and distributions, so weighted addition requires arbitrary per-query normalization. RRF uses only 1-based rank positions, which are comparable across systems, and $k = 60$ damps the influence of a single #1 rank so one retriever cannot dominate absolutely.
>
> **Why:** Rank fusion is a calibration-free way to combine fundamentally different retrieval signals, which is why it works out of the box before you have a labeled set for weighted or DBSF tuning.

Fusion fixes how candidates are merged, but it cannot fix a candidate that was retrieved well and then cut off. The final checkpoint exercises the stage-2 rerank decision.

> [!question]- Think first: A support bot retrieves the correct troubleshooting chunk at rank #18 of the RRF list but the prompt only includes the top 5, so the answer fails. Which stage should change and what baseline do you apply?
> **Solution:** Add or expand the stage-2 cross-encoder reranker over the top 50–100 RRF candidates, then pass the top 8–15 chunks (optionally with a minimum relevance floor) to the generator.
>
> **Why:** Rank #18 means recall succeeded but final ranking and cutoff failed; reranking uses full query-chunk attention to promote the right chunk, and a wider prompt pool prevents premature truncation.

## 3. Cross-domain connections

- **Lexical search engines:** [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture, Indexing, and SPL Essentials]] shows how a production search engine indexes terms and evaluates lexical queries; BM25 and FTS5 apply the same inverted-index mechanics to RAG corpora.
- **Self-hosted reranker deployment:** [[Self-Hosting/03_Docker_Containers_and_Networking|Docker Containers and Networking]] covers running a local cross-encoder reranker or vector database container with resource limits, network isolation, and persistent volumes.
- **Infrastructure for search services:** [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform|Azure Kubernetes Service (AKS) with Terraform]] maps to deploying hybrid retrieval services and GPU reranker pods with autoscaling and managed identity.
- **Index snapshots and versioning:** [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage|Azure Blob Storage]] covers versioned object storage for BM25 indexes, fused candidate snapshots, and retrieval evaluation artifacts.

## 4. Common traps and troubleshooting

| Symptom | Root cause | Diagnostic signal | Fix |
|---|---|---|---|
| Exact error code, hostname, or ticket ID returns nothing | Dense-only retrieval averages rare tokens | Lexical BM25 finds the chunk; dense ranks it low | Add BM25 or FTS5 hybrid search and fuse with RRF |
| Long queries are dominated by one retriever | Raw BM25 and cosine scores were linearly combined | Scores shift wildly with query length | Replace weighted sum with RRF (`k = 60`) or normalized DBSF |
| Correct chunk appears around rank 15–20 but prompt omits it | No reranker or `top_k` cutoff too small | Trace shows relevant chunk below prompt cutoff | Add cross-encoder reranker over top 50–100 candidates and pass top 8–15 |
| Follow-up question ("What about for Tenant B?") retrieves random chunks | Raw follow-up sent to vector search without conversation context | Follow-up query has pronouns and missing entity | Add conversational query condensing before retrieval |
| User asks in a different language and misses English docs | Monolingual embedding model used | Cross-lingual queries score low in dense index | Use a strong multilingual embedding model and multilingual reranker |
| Bot blends contradictory old and new docs | Both retrieved with equal weight; LLM not told which is newer | Two docs with different dates in prompt | Filter `status == "active"`, boost recency on `updated_at`, show updated date in each doc header |
| HyDE returns wrong internal acronyms or invented names | Hypothetical passage guessed identifiers and BM25 was skipped | Generated hypothesis contains plausible but nonexistent terms | Keep real user words for BM25 prefetch and use HyDE only for dense prefetch, or disable for identifier-heavy queries |
| Bot tries to answer corpus-wide aggregates or live counts from top-K chunks | Architecture boundary misuse | Question asks "across all 300 reports" or "current count" | Route live counts to SQL/API tools and global summaries to GraphRAG |

**Bad versus good hybrid pipeline:**

- **Bad:** Dense-only search, `top_k=5`, no fusion, and a raw follow-up question passed straight to the index.
- **Good:** Query condensing, top 50 dense plus top 50 BM25 prefetches fused with RRF (`k=60`), cross-encoder reranking down to top 8–15 with a relevance floor, and an explicit abstention contract in the prompt.

## 5. Expert judgment (when to use and when not to)

| Technique | Cost and latency | Best fit | Anti-pattern |
|---|---|---|---|
| BM25 / FTS5 only | Lowest; ~5–15 ms lexical lookup | Exact code, hostname, and identifier search; tiny local corpora | Paraphrase-heavy questions with no shared vocabulary |
| Dense bi-encoder only | Low query cost; embedding cost at ingest | Conceptual, cross-lingual, paraphrase search | Technical docs with error codes or SKUs |
| Hybrid + RRF | Moderate; two prefetches plus fusion | Production RAG default for mixed technical documentation | Using raw score addition without normalization |
| Cross-encoder reranker | 80–200 ms on GPU for 50 pairs | Precision-critical answers on a 50–150 candidate pool | Reranking the whole corpus or ranking thousands of chunks per query |
| Query rewriting / HyDE | One extra small LLM call per query | Multi-turn chat, ambiguous comparisons, zero-shot conceptual queries | Skipping BM25 when HyDE may hallucinate identifiers |
| Agentic / CRAG | Multiple retrieval iterations and grader calls | Cross-referenced docs and low-confidence retrievals | Simple factual lookups where single-pass RAG already passes evals |
| GraphRAG | High ingest cost for entity extraction and community summaries | Global sensemaking and multi-hop relationship questions | Live transactional counts or small corpora with few relationships |

Start with hybrid search fused by RRF because it is zero-tuning and resolves the largest class of failures. Add a cross-encoder reranker when evaluation shows relevant chunks are being retrieved but buried below the prompt cutoff. Add query rewriting for multi-turn chat from day one, and add Agentic, CRAG, Self-RAG, or GraphRAG only when traces show a specific structural failure — missing cross-references, failed relevance grading, unsupported claims, or global summarization — that the simpler pipeline cannot address.

## 6. Sources and evolution

- **Qdrant — Hybrid and Multi-Stage Queries and Hybrid Search with Reranking:** RRF and DBSF equations, server-side prefetch plus fusion patterns, stage-2 reranker integration, and score normalization rationale.
- **Microsoft Azure Architecture Center — RAG Information Retrieval Phase:** production retrieval stages, hybrid search, and reranking guidance.
- **Anthropic — Contextual Retrieval and Reranking Benchmarks:** contextual BM25 and embeddings combined with reranking, and the case for hybrid search plus a reranker.
- **Chip Huyen, *AI Engineering* (O'Reilly, 2025), Chapter 6:** term-based versus embedding-based framing, TF-IDF worked example, inverted index, Okapi BM25 length normalization, hybrid sequence versus parallel ensemble, and RRF worked example.
- **AI Engineering from Scratch, Phase 11 (Lessons 06 and 07):** toy BM25 (`k1=1.2, b=0.75`), `reciprocal_rank_fusion(k=60)`, `hybrid_search` with `retrieval_pool=15`, `hyde_search`, parent-child chunks, and independent retrieval recall versus faithfulness evaluation — engine defaults labeled as toy fixtures in this note.
- **RAG track notes 03, 04, and 06:** dense versus sparse versus late-interaction versus cross-encoder comparison, worked RRF table, DBSF formula, query transformation Mermaid and table, Agentic RAG, CRAG, Self-RAG, GraphRAG, cheat-sheet production baselines, and 12-symptom triage rows folded into common traps.
- **Rigor reconciliation in this note:** BM25 `k1` toy value 1.2 versus production start 1.5, rerank pool `3×K` heuristic versus production Top 50 to Top 8–15, and generic public-safe examples replacing internal environment narrations.

## Active recall

**1. Write the BM25 formula from memory and explain what each of its three mechanisms prevents.**

> [!info]- Solution
> **Answer:** $\text{BM25}(D, Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot (1 - b + b \cdot |D|/\text{avgdl})}$. IDF down-weights common words and boosts rare identifiers; the saturation term with $k_1$ stops repeated terms from scoring linearly forever; the length-normalization term with $b$ penalizes long chunks that mention a term once by chance.
>
> **Why:** Naive TF-IDF would let long documents dominate and ignore how rare a query term is, which breaks exact identifier retrieval and inflates noisy long chunks.

**2. Compute the RRF score with $k = 60$ for a document ranked #1 by BM25 and #4 by vector search, and explain why RRF is used instead of score addition.**

> [!info]- Solution
> **Answer:** $\frac{1}{60+1} + \frac{1}{60+4} = \frac{1}{61} + \frac{1}{64} \approx 0.01639 + 0.01563 = 0.03202$. RRF is used because BM25 scores are unbounded and query-length dependent while cosine scores are bounded and tightly clustered, so raw-score addition requires unstable normalization; rank positions are directly comparable across retrievers.
>
> **Why:** The constant $k$ smooths the steepness of $1/r$ so a single #1 rank does not overwhelmingly dominate a document that is consistently strong in both retrievers.

**3. Why can a cross-encoder not replace the first-stage retriever, and how do you size the rerank pool?**

> [!info]- Solution
> **Answer:** A cross-encoder stores nothing precomputed and must run full cross-attention on every `(query, chunk)` pair, costing roughly 80–200 ms per 50 pairs on GPU, so scoring a whole corpus is infeasible. It belongs on a pool of about 50–150 first-stage candidates, typically Top 50 RRF candidates reranked down to Top 8–15 chunks for the prompt.
>
> **Why:** Bi-encoders provide fast high-recall recall using precomputed vectors; cross-encoders provide high-precision ranking using token-level interaction, and only the combination is both fast and accurate.

**4. A multi-turn user asks "What about for Tenant B?" and retrieval returns irrelevant chunks. Which transformation fixes this, and why must declinable exact-identifier queries still use BM25 even when HyDE is enabled?**

> [!info]- Solution
> **Answer:** Add conversational query condensing that rewrites the latest message plus recent turns into a standalone, pronoun-free query before retrieval. Even with HyDE, keep the real user query for the BM25 prefetch because a hypothetical answer can hallucinate or miss internal acronyms and identifiers, while the original tokens preserve exact lexical matches.
>
> **Why:** Follow-up turns omit the entity needed for retrieval, and HyDE only improves dense matching when the generated passage resembles the target document; dropping lexical search discards exact identifier precision.
