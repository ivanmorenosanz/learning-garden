---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Robertson & Zaragoza (2009) — The Probabilistic Relevance Framework: BM25 and Beyond"
  - "Cormack et al. (2009) — Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods"
  - "Anthropic (2024) — Contextual Retrieval in AI Systems"
  - "Devlin et al. (2018) — BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding"
  - "Vaswani et al. (2017) — Attention Is All You Need"
  - "Chip Huyen (2025) — AI Engineering: Building Applications with Foundation Models"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]]"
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
updated: 2026-12-24
---

# 04 — Hybrid retrieval, query rewriting, and reranking

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Theme: [[AI/01_Courses/RAG_Mastery/RAG#Theme 2 — Vector search, hybrid retrieval, and ranking|Theme 2 — Vector search, hybrid retrieval, and ranking]] · Prev: [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search|03 — Vector embeddings and similarity search]] · Next: [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security|05 — RAG evaluation and security]]

> [!abstract] Abstract
> Dense single-vector retrieval captures paraphrase meaning but loses exact identifiers, while lexical BM25 scores rare terms precisely through inverse document frequency, term-frequency saturation, and length normalization [1][6]. Production RAG therefore retrieves in parallel with dense and BM25 indexes and fuses the two ranked lists with Reciprocal Rank Fusion (RRF), a scale-free rank formula that outperforms fixed weighted score sums and several learned rank-aggregation baselines because cosine and BM25 scores are not calibrated to each other [2][6]. A cross-encoder then rescoring 50–150 merged candidates with full query–chunk attention raises precision before a 5–15-passage context is assembled [3][4][5]. This chapter derives BM25 and RRF step by step with worked numbers, applies query condensing, decomposition, step-back prompting, and HyDE, compares bi-encoders, cross-encoders, and late-interaction rerankers, and maps when single-pass RAG should give way to agentic RAG, Corrective RAG, Self-RAG, or GraphRAG [1][2][3][6].

**In one sentence:** Dense vectors miss exact identifiers and BM25 misses paraphrases, so production RAG fuses both rankings with RRF, reranks the merged candidates with a cross-encoder, and rewrites messy user queries before searching.

**If you remember only one thing:** Fuse ranked lists by rank (RRF, $k=60$), not by raw scores, then let a cross-encoder rerank a wide candidate set down to a small cited context.

> [!info] New to hybrid search and reranking?
> Imagine two librarians answering your question. One is great at concepts: show her "freezing app" and she finds "application timeout." The other is a walking index: show her `0x80070005` and she finds the exact ticket where that code appears. Hybrid search asks both, merges their shortlists by mutual endorsement rather than by incompatible point systems, and then sends a careful editor to read the top stack of shortlisted pages side by side and pick the truly relevant ones.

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

*Figure 1: The hybrid retrieval and reranking pipeline. A rewritten query hits dense and BM25 retrievers in parallel, Reciprocal Rank Fusion merges their ranked lists, and a cross-encoder reranks the merged candidates before prompt assembly [1][2][4].*

## 1. Why dense-only fails on technical text

Single-vector embeddings compress a 500-token chunk into one vector, which works for paraphrases but loses exact identifiers such as error codes, hostnames, and ticket numbers. Hybrid retrieval combines lexical precision with semantic recall, then uses a reranker to restore accuracy.

| Query type | Example | Dense alone | BM25 alone | Hybrid |
|---|---|---|---|---|
| Exact error or case ID | "What causes error `0x80070005` in `INC-3908`?" | Averages hex digits into a generic error concept | Matches exact tokens | Exact ID plus surrounding context |
| Acronym, hostname, SKU | "Which database runs on `APP-SRV-01` for Tenant A?" | Splits an unseen hostname into arbitrary subwords | High weight on the rare string | Exact server plus architectural role |
| Conceptual paraphrase | "Why does the screen freeze when opening an app?" | Matches the timeout description | Zero shared words | Semantic match preserved |

*Table 1: Failure modes of dense-only and BM25-only retrieval across three query types. Hybrid retrieval preserves both exact-token precision and semantic paraphrase recall [1][4].*

## 2. BM25 term weighting by hand

BM25 scores each query term using inverse document frequency, term frequency saturation, and document length normalization [1]:

$$\text{BM25}(D, Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

where:

- $D$ is a candidate document or chunk and $Q = (q_1, \ldots, q_n)$ is the tokenized query;
- $f(q_i, D)$ is the term frequency of $q_i$ in $D$;
- $|D|$ is the length of $D$ in tokens;
- $\text{avgdl}$ is the average document length in the corpus;
- $k_1$ controls term-frequency saturation (commonly 1.2–1.5);
- $b \in [0,1]$ controls length normalization (commonly 0.75);
- $\text{IDF}(q_i)$ is the inverse document frequency of term $q_i$, typically $\ln\left(1 + \frac{N - n(q_i) + 0.5}{n(q_i) + 0.5}\right)$ with collection size $N$ and document frequency $n(q_i)$.

The formula comes from the probabilistic relevance framework, where each term contributes a log odds ratio of relevance [1]. The Robertson–Spärck Jones IDF weight rises sharply as the number of documents containing a term $n(q_i)$ falls, which is exactly why an identifier appearing in one chunk out of a million receives an enormous multiplier while a stopword appearing in most chunks receives almost none [1]. The term-frequency fraction is bounded: as $f(q_i, D) \to \infty$ it approaches $k_1 + 1$, so the second occurrence of a term adds less than the first and the hundredth adds almost nothing. That saturation is the key difference from raw TF-IDF, where repeated keyword stuffing scales linearly. Length normalization divides the effective term frequency by the ratio $|D|/\text{avgdl}$ weighted by $b$: a long chunk must contain more occurrences to earn the same term score as a short chunk, because a single occurrence in a long document is more likely to be incidental.

The parameter extremes are instructive. Setting $b = 0$ removes length normalization entirely so long documents are not penalized; setting $b = 1$ applies full length normalization. Setting $k_1 = 0$ makes the fraction collapse to $f / (f + 0) = 1$ for any present term, turning BM25 into binary presence weighting with IDF. In production, $k_1 \in [1.2, 2.0]$ and $b = 0.75$ are robust defaults, and field-aware variants weight title tokens higher than body tokens [1][6].

### 2.1 Worked BM25 calculation

Consider a three-chunk corpus with average length $\text{avgdl} = (6 + 7 + 4)/3 = 5.667$ tokens, $k_1 = 1.2$, $b = 0.75$, and query $Q = (\text{0x80070005}, \text{proxy})$:

- $D_1$: "reset 0x80070005 access denied on proxy" (6 tokens).
- $D_2$: "restart stalled maintenance job on proxy node" (7 tokens).
- $D_3$: "monthly billing report schedule" (4 tokens).

Collection size $N = 3$; document frequency $n(\text{0x80070005}) = 1$ and $n(\text{proxy}) = 2$. The IDF weights are:

$$\text{IDF}(\text{0x80070005}) = \ln\left(1 + \frac{3 - 1 + 0.5}{1 + 0.5}\right) = \ln(2.6667) = 0.9808$$

$$\text{IDF}(\text{proxy}) = \ln\left(1 + \frac{3 - 2 + 0.5}{2 + 0.5}\right) = \ln(1.6) = 0.4700$$

For $D_1$ ($|D_1| = 6$), the length factor is $1 - 0.75 + 0.75 \times 6/5.667 = 0.25 + 0.794 = 1.044$, so the term denominator is $1 + 1.2 \times 1.044 = 2.253$ and the TF factor for one occurrence is $2.2 / 2.253 = 0.9765$. Each query term appears once, so $\text{BM25}(D_1, Q) = 0.9808 \times 0.9765 + 0.4700 \times 0.9765 = 0.9578 + 0.4589 = 1.4167$. For $D_2$ ($|D_2| = 7$), only "proxy" matches: $|D_2|/\text{avgdl} = 1.2353$, denominator $= 1 + 1.2 \times 1.1765 = 2.4118$, TF factor $= 2.2 / 2.4118 = 0.9122$, and $\text{BM25}(D_2, Q) = 0.4700 \times 0.9122 = 0.4287$. $D_3$ scores $0$.

The rare error code contributes more than twice as much as the common term, even though both appear once in $D_1$. That is the mechanism that makes BM25 indispensable for identifiers [1].

> [!question]- Think first: A long chunk mentions error code `0x80070005` once, while a short chunk mentions it once too. Which BM25 factor penalizes the long chunk, and which factor stops a chunk that repeats "the" 50 times from dominating?
> **Solution:** Length normalization through $b$ and $|D|/\text{avgdl}$ mildly penalizes the longer chunk for a single occurrence; term-frequency saturation through $k_1$ caps repeated-term gains so the 50th mention adds far less than the first, and IDF already gives common words like "the" near-zero weight.

## 3. Reciprocal Rank Fusion

Raw scores cannot be added directly: cosine similarity is bounded and clustered, while BM25 is unbounded and varies with query length. RRF discards magnitudes and uses only each chunk's rank in each retriever [2]:

$$\text{RRF}(d) = \sum_{m \in \{\text{dense}, \text{bm25}\}} \frac{w_m}{k + r_m(d)}$$

where:

- $d$ is a candidate chunk;
- $m$ indexes the retrievers (here dense and lexical BM25);
- $r_m(d)$ is the 1-based rank of $d$ in retriever $m$'s list;
- $w_m$ is an optional per-retriever weight (commonly $w_m = 1$);
- $k$ is a smoothing constant (commonly $k = 60$) that dampens the gap between top ranks so one retriever cannot dominate.

Using $k = 60$ and equal weights, consider a query like *"Tenant A image-versioning rollback wait time"*:

| Chunk | Description | Dense rank | BM25 rank | RRF calculation | Final rank |
|---|---|---|---|---|---|
| **B** | Exact Tenant A rollback runbook | #2 | #2 | $1/62 + 1/62 = 0.03226$ | **#1** |
| C | Tenant A inventory listing mentioning "Tenant A" many times | #18 | #1 | $1/78 + 1/61 = 0.02921$ | #2 |
| A | Generic image rollback guide without tenant scope | #1 | not in top 50 | $1/61 = 0.01639$ | #3 |

*Table 2: Worked Reciprocal Rank Fusion calculation with $k = 60$ and equal weights. Chunk B is endorsed near the top by both retrievers and therefore wins over single-retriever leaders [2].*

Dense alone would promote the wrong-environment guide; BM25 alone would reward keyword stuffing. RRF promotes the chunk endorsed by both retrievers.

Cormack et al. proposed RRF as a parameter-light rank aggregation method and evaluated it on TREC collections, reporting that it outperformed Condorcet Fuse and individual rank-learning methods while requiring only rank positions from each system [2]. The smoothing constant $k$ controls how aggressively top ranks are favored: at $k = 60$, rank 1 earns $1/61 = 0.01639$ and rank 10 earns $1/70 = 0.01429$, only a 13% gap, so a second retriever's moderate endorsement can outrank a single retriever's top hit. Smaller $k$ (for example $k = 10$) makes rank 1 worth $1/11 = 0.0909$ versus $1/20 = 0.05$ at rank 10, sharpening the preference for top positions. Larger $k$ flattens the curve and approaches simple vote counting. Because RRF uses only ranks, adding a third retriever (for example a learned sparse index) requires no score calibration — just another summand. Weighted RRF with $w_m > 1$ for the more trustworthy retriever is a common production refinement when labeled evaluation data justifies it.

Distribution-based score fusion (DBSF) normalizes scores per query using mean and standard deviation, which can help when one retriever has a large score lead. Start with RRF because it has no calibration to break, and benchmark DBSF once you have a labeled evaluation set. Full details are in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]].

> [!question]- Think first: A query with two rare error codes makes BM25 scores huge and cosine scores stay near 0.8. What happens if you fuse with a fixed weighted sum?
> **Solution:** The raw BM25 score dominates and dense retrieval effectively disappears. RRF removes scale dependence by using rank positions instead, so both retrievers contribute comparably regardless of score magnitude.

Keep the following production caveat in mind before tuning BM25 or comparing reranker models.

> [!warning] Technical rigor note
> Reranker model names and benchmark values in the source material are time-sensitive; verify current models and measure recall and latency on your own corpus. BM25 defaults vary by library (`k1` between 1.2 and 1.5, `b` around 0.75) and toy tutorials often use very small chunks that are not production defaults. The RRF worked example was rewritten with a generic tenant release-runbook scenario.

## 4. Cross-encoder reranking and the late-interaction alternative

Hybrid search plus RRF casts a wide net for high recall, typically 50–150 candidates. A cross-encoder reranker then performs full token-by-token cross-attention between the query and each candidate, recognizing negation, causal direction, and scope conditions. It outputs a calibrated relevance score; keep the top 5–15 chunks and drop candidates below a minimum relevance floor so noise never reaches the prompt. Anthropic's evaluation reported Top-20 retrieval failure dropping from 2.9% after contextual embeddings plus contextual BM25 to 1.9% after adding a reranker [3].

Three ranking architectures share the reranking job but differ sharply in what they precompute. A **bi-encoder** encodes query and document independently into dense vectors and scores them with a single dot product, spending $O(N)$ lightweight vector comparisons and zero cross-attention; it is fast enough for stage-one retrieval but cannot model token-level interactions [4]. A **cross-encoder** concatenates query and document into one sequence and runs full self-attention over both [5], so every query token can attend to every document token — capturing negation, scope, and exact matching — at the cost of a full transformer forward pass per pair. **Late interaction** models encode query and document independently but keep one small vector per token and combine them with MaxSim:

$$\text{Score}_{\text{late}}(q, d) = \sum_{i \in \text{tokens}(q)} \max_{j \in \text{tokens}(d)} \mathbf{q}_i^\top \mathbf{d}_j$$

where $\mathbf{q}_i$ and $\mathbf{d}_j$ are per-token embeddings of dimension $d_t$. Late interaction preserves much of the token-level precision of a cross-encoder while avoiding full cross-attention at query time, but storing per-token vectors multiplies index size by the average chunk token count relative to one vector per chunk.

For $N_{\text{cand}} = 100$ candidates and a cross-encoder cost of $2\text{ ms}$ per query–chunk pair, reranking takes $100 \times 2\text{ ms} = 200\text{ ms}$, acceptable after a 10–30 ms first stage; applying the same cross-encoder to one million chunks would require $2{,}000\text{ s}$ per query. That arithmetic — not model preference — is why cross-encoders are stage-two only [3][4].

| Architecture | Query–doc interaction | Precomputed storage per 100-token chunk | Query-time cost for 100 candidates | Best role |
|---|---|---|---|---|
| **Bi-encoder** | None; vectors compared by dot product | One vector (for example $1024 \times 4 = 4$ KB float32) | 100 vector dots, sub-millisecond | First-stage dense retrieval at scale [4] |
| **Late interaction** | Token-level MaxSim | ~100 token vectors (for example $100 \times 128 \times 4 = 51.2$ KB) | 100 MaxSim evaluations, tens of ms | Token-aware first or second stage; storage-heavy |
| **Cross-encoder** | Full cross-attention over concatenated pair | None | 100 full forward passes, ~100–500 ms on GPU | High-precision reranking of 50–150 candidates [3][5] |

*Table 3: Bi-encoder, late-interaction, and cross-encoder ranking architectures compared. Storage figures follow from token count × vector dimension × 4 bytes per float32 coordinate; compute figures are order-of-magnitude examples.*

> [!question]- Think first: Why use a cross-encoder only on a candidate set rather than the full index?
> **Solution:** It runs a full transformer pass per query–chunk pair, which is too slow for thousands or millions of chunks but precise on 50–150. Pairing fast high-recall retrieval with expensive high-precision reranking matches each model to its economics.

## 5. Query transformation before retrieval

| Pattern | When to use | How it works |
|---|---|---|
| **Conversational condensing** | Every multi-turn chat session | Rewrite the latest message with recent history into a standalone, pronoun-free query |
| **Multi-query decomposition** | Comparison or multi-part questions | Split into two to four sub-queries, retrieve in parallel, merge candidates, then rerank |
| **Step-back prompting** | Deep troubleshooting edge cases | Retrieve both the specific symptom query and a broader architectural concept query |
| **HyDE** | Zero-shot conceptual queries where question wording differs from documentation | Generate a hypothetical answer passage for dense retrieval while keeping the real query words for BM25 |

*Table 4: Four query transformation patterns, their best-fit situations, and how each changes retrieval. Conversational condensing is the highest-value default for chat interfaces [3][4].*

HyDE should not run without BM25 because the hypothetical passage may invent internal acronyms. Conversational condensing is the highest-value default for any chat interface.

### 5.1 Multi-query expansion and HyDE mechanics

Multi-query expansion trades a small generation cost for retriever recall. Given an original query $q$, an LLM produces $M$ paraphrases or sub-queries $q_1, \ldots, q_M$; each query retrieves its own ranked list, and the lists are merged with RRF. If a single retrieval returns a relevant chunk with probability $p_{\text{hit}}$ and the $M$ queries retrieve approximately independently, the probability that at least one query surfaces it rises to:

$$P_{\text{any}} = 1 - (1 - p_{\text{hit}})^{M}$$

where:

- $p_{\text{hit}}$ is the per-query probability of retrieving a relevant chunk in the top-K list;
- $M$ is the number of expanded queries;
- $P_{\text{any}}$ is the union recall across all expanded queries.

With $p_{\text{hit}} = 0.6$ and $M = 3$, $P_{\text{any}} = 1 - 0.4^3 = 0.936$, a large recall gain; yet the assumption of independence is optimistic because paraphrases fail on the same hard chunks, so benchmark on labeled queries rather than trusting the formula. The latency and cost penalty is also real: $M$ embeddings or BM25 queries plus one LLM call and a larger RRF candidate pool that the reranker must process. Use multi-query for high-value comparison questions, not as a default on every turn.

HyDE generates a hypothetical answer passage $\tilde{d}$ and embeds it as the dense query vector instead of the raw question. Because answer passages resemble indexed documentation more than short questions do, this reduces the query–document style mismatch on conceptual questions. The costs and traps are specific: one extra LLM call adds latency and token cost, the hallucinated passage can name wrong products or codes, and dense retrieval may lock onto those invented details, so always retrieve lexically with the real query words and fuse both lists with RRF [4].

```mermaid
flowchart TD
    Q["Raw query + chat history"] --> COND["Conversational condensing<br/>(multi-turn only)"]
    COND --> CMPLX{"Complex or ambiguous?"}
    CMPLX -->|"Multi-part or comparison"| DECOMP["Decompose into 2-4 sub-queries"]
    CMPLX -->|"Conceptual wording gap"| HYDE["HyDE: draft hypothetical passage<br/>keep original words for BM25"]
    CMPLX -->|"Simple lookup"| BASE["Use condensed query as-is"]
    DECOMP --> RET["Parallel dense + BM25 retrieval"]
    HYDE --> RET
    BASE --> RET
    RET --> RRF["RRF merge 50-150 candidates"]
    RRF --> CE["Cross-encoder rerank"]
    CE --> GEN["Generate with cited top 5-15"]
```

*Figure 2: Query rewriting and ranking decision architecture. Condensing is the universal first step for chat; decomposition and HyDE are selective expansions reserved for comparison and conceptual queries, after which parallel retrieval, RRF, and cross-encoder reranking run identically [2][3][4].*

> [!question]- Think first: When should conversational query condensing run?
> **Solution:** On every multi-turn session after the first turn, before embedding or searching. Follow-up messages contain pronouns and omitted context that cause poor retrieval if sent raw.

## 6. When single-pass RAG is not enough

- **Agentic RAG** exposes search and read-section tools so the model can follow cross-references like "for firewall rules, see the network page".
- **Corrective RAG (CRAG)** grades retrieved chunks as correct, ambiguous, or incorrect and rewrites or expands the query before generation when relevance is low.
- **Self-RAG** trains the model to emit reflection tokens about whether retrieval is needed and whether each segment is supported.
- **GraphRAG** extracts an entity-relationship graph and precomputes community summaries for global sensemaking questions such as "what are the top root causes across all incidents this year", where top-K chunk retrieval structurally fails.

The full architecture table and trade-offs live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]].

> [!question]- Think first: Users ask "What are the main themes across all 300 incident reports?" Top-K retrieval returns ten unrelated chunks. Which architecture change addresses this?
> **Solution:** A global sensemaking question needs GraphRAG community summaries or a structured aggregation tool, not a larger top-K vector query, because the answer requires a corpus-level synthesis rather than one local passage.

## 7. Practical application

Implement RRF for a two-retriever toy query and compare the merged ranking with each retriever's order. Then add a reranker threshold.

```python
from collections import defaultdict

dense_ranks = {"B": 2, "A": 1, "C": 18}
bm25_ranks = {"B": 2, "C": 1}
k = 60

rrf = defaultdict(float)
for ranks in (dense_ranks, bm25_ranks):
    for chunk, rank in ranks.items():
        rrf[chunk] += 1.0 / (k + rank)

for chunk, score in sorted(rrf.items(), key=lambda kv: -kv[1]):
    print(f"{chunk}: {score:.5f}")

# Simulated reranker scores; drop candidates below 0.25:
rerank_scores = {"B": 0.91, "C": 0.62, "A": 0.18}
kept = [c for c, s in sorted(rerank_scores.items(), key=lambda kv: -kv[1]) if s >= 0.25]
print("kept after floor:", kept)
```

A correct result ranks chunk B first with 0.03226, chunk C second with 0.02921, and chunk A third with 0.01639, then removes chunk A below the 0.25 floor. A failing result adds raw cosine and BM25 scores together or reranks only five candidates from a single retriever. Practice defaults live in the [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]]. Cross-domain notes: [[Citrix/CitrixCloud/03_Adaptive_Transport_EDT|Adaptive Transport (EDT)]] for latency-path trade-offs, and [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Architecture, Indexing, and SPL Essentials]] for lexical search fundamentals.

The following complete, standard-library implementation computes BM25 from scratch, scores a toy dense retriever, fuses both ranked lists with weighted RRF, and applies a reranker floor. It asserts its own expected ordering:

```python
import math
import re
from collections import Counter, defaultdict

TOKEN = re.compile(r"0x[0-9a-fA-F]+|[a-z0-9_]+")
STOPWORDS = {"the", "a", "an", "on", "with", "why", "does", "is", "for", "of", "to", "when"}

def tokenize(text):
    return [t for t in TOKEN.findall(text.lower()) if t not in STOPWORDS]

class BM25:
    def __init__(self, docs, k1=1.2, b=0.75):
        self.k1, self.b = k1, b
        self.tokens = {d: tokenize(t) for d, t in docs.items()}
        self.tf = {d: Counter(toks) for d, toks in self.tokens.items()}
        self.length = {d: len(toks) for d, toks in self.tokens.items()}
        self.avgdl = sum(self.length.values()) / len(self.length)
        self.N = len(docs)
        self.df = Counter()
        for toks in self.tokens.values():
            for term in set(toks):
                self.df[term] += 1

    def idf(self, term):
        n = self.df.get(term, 0)
        return math.log(1 + (self.N - n + 0.5) / (n + 0.5))

    def score(self, doc, query_terms):
        total = 0.0
        for term in query_terms:
            f = self.tf[doc].get(term, 0)
            if f == 0:
                continue
            denom = f + self.k1 * (1 - self.b + self.b * self.length[doc] / self.avgdl)
            total += self.idf(term) * f * (self.k1 + 1) / denom
        return total

    def rank(self, query):
        terms = tokenize(query)
        scores = {d: self.score(d, terms) for d in self.tokens}
        return sorted(scores, key=lambda d: -scores[d]), scores

DOCS = {
    "B": "error 0x80070005 access denied when proxy restarts",
    "A": "runbook restart stalled maintenance job on proxy node agent",
    "C": "application timeout freezes screen while opening app",
    "D": "monthly billing report schedule",
}
QUERY = "why does app freeze with error 0x80070005"

bm25 = BM25(DOCS)
print("IDF 0x80070005:", round(bm25.idf("0x80070005"), 4), "| IDF proxy:", round(bm25.idf("proxy"), 4))
bm25_order, bm25_scores = bm25.rank(QUERY)
print("BM25 order:", bm25_order, {d: round(s, 3) for d, s in bm25_scores.items()})
assert bm25_order[0] == "B"                      # rare exact code wins lexically

# Toy unit-normalized dense vectors in 3 latent dims: [error, freeze/semantic, ops]
def unit(v):
    n = math.sqrt(sum(x * x for x in v))
    return [x / n for x in v]

DENSE_VECS = {
    "B": unit([0.80, 0.10, 0.10]),
    "A": unit([0.55, 0.65, 0.52]),
    "C": unit([0.50, 0.85, 0.00]),
    "D": unit([0.00, 0.00, 1.00]),
}
Q_VEC = unit([0.70, 0.70, 0.00])

def cosine(a, b):
    return sum(x * y for x, y in zip(a, b))

dense_scores = {d: cosine(Q_VEC, v) for d, v in DENSE_VECS.items()}
dense_order = sorted(dense_scores, key=lambda d: -dense_scores[d])
print("dense order:", dense_order, {d: round(s, 3) for d, s in dense_scores.items()})
assert dense_order[0] == "C"                     # paraphrase leader

def rrf_fuse(rankings, weights=None, k=60):
    scores = defaultdict(float)
    for name, order in rankings.items():
        w = (weights or {}).get(name, 1.0)
        for rank, doc in enumerate(order, start=1):
            scores[doc] += w / (k + rank)
    return sorted(scores.items(), key=lambda kv: -kv[1])

fused = rrf_fuse({"dense": dense_order, "bm25": bm25_order}, weights={"dense": 1.0, "bm25": 1.2})
print("RRF fused:", [(d, round(s, 5)) for d, s in fused])
fused_order = [d for d, _ in fused]
assert set(fused_order[:2]) == {"B", "C"}        # both single-retriever leaders survive
assert fused_order[-1] == "D"                    # unrelated doc stays last

# Reranker floor simulation and weighted-RRF check
rerank = {"B": 0.93, "C": 0.71, "A": 0.22, "D": 0.05}
kept = [d for d, s in sorted(rerank.items(), key=lambda kv: -kv[1]) if s >= 0.25]
assert kept == ["B", "C"]
print("kept after reranker floor:", kept)

# Union-recall formula from Section 5.1
p_hit, M = 0.6, 3
print("union recall estimate:", round(1 - (1 - p_hit) ** M, 3))
assert round(1 - (1 - p_hit) ** M, 3) == 0.936
print("OK: BM25, dense, RRF, and reranker floor checks passed")
```

The script prints the IDF of the rare error code versus a common term, shows BM25 ranking the exact-code chunk first while the dense retriever ranks the semantically related timeout chunk first, verifies weighted RRF keeps both leaders at the top and pushes the unrelated billing chunk last, and applies a reranker score floor. A failing implementation fuses raw scores, omits IDF or length normalization, or reranks only the dense top five.

## Key takeaways

- Dense embeddings average away exact identifiers; BM25 preserves rare error codes, hostnames, SKUs, and ticket IDs through high IDF.
- BM25 combines IDF, saturating term frequency with $k_1 \approx 1.2$–$1.5$, and length normalization with $b \approx 0.75$ [1].
- RRF fuses rankings by $\sum_m w_m/(k + r_m(d))$ with $k = 60$, avoiding incompatible score scales and rewarding chunks endorsed by multiple retrievers [2].
- A cross-encoder reranks 50–150 hybrid candidates and keeps the top 5–15 above a relevance floor, adding full query–chunk interaction that fast retrievers cannot afford [3][4][5]; late interaction offers token-level precision at much larger storage cost.
- Rewrite queries before searching: condense multi-turn chat, decompose comparisons, step back for troubleshooting concepts, and pair HyDE with BM25.
- Single-pass top-K RAG is insufficient for cross-reference traversal (agentic RAG), relevance correction (CRAG), self-checked retrieval (Self-RAG), and corpus-level synthesis (GraphRAG).

## Chapter exam

Pass bar: score at least 6 of 8 questions correctly with notes and AI closed, then log your results in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]].

### Question 1

Why can raw cosine and BM25 scores not be added linearly?

> [!success]- Show solution
> **Answer:** Their scales are incomparable: cosine is bounded and tightly clustered while BM25 is unbounded and depends on query terms and document lengths.
>
> **Why:** Any fixed weight mix will be dominated by BM25 on long rare-term queries and by cosine on short queries; rank-based fusion avoids this calibration problem.

### Question 2

What does RRF measure instead of raw scores?

> [!success]- Show solution
> **Answer:** Each document's 1-based rank position in each retriever, combined as the sum of inverse rank offsets $\sum_m w_m/(k + r_m(d))$.
>
> **Why:** Rank-based fusion is scale-independent and rewards chunks endorsed by multiple retrievers.

### Question 3

Using $k = 60$ and equal weights, three chunks have dense ranks `X: 1`, `Y: 4`, `Z: 10` and BM25 ranks `X: 9`, `Y: 1`, `Z` absent from top 50. Compute the RRF scores and final order.

> [!success]- Show solution
> **Answer:** $X = 1/61 + 1/69 = 0.01639 + 0.01449 = 0.03088$; $Y = 1/64 + 1/61 = 0.01563 + 0.01639 = 0.03202$; $Z = 1/70 = 0.01429$. Final order: Y (#1), X (#2), Z (#3).
>
> **Why:** Y appears at the very top of BM25 and near the top of dense, while X's weak BM25 rank slightly outweighs its dense lead, and Z is penalized for appearing in only one retriever.

### Question 4

In BM25, what do $k_1$ and $b$ control, and what happens if $b = 0$?

> [!success]- Show solution
> **Answer:** $k_1$ controls term-frequency saturation, limiting the reward for repeating a term; $b$ controls length normalization. Setting $b = 0$ disables length normalization, so long chunks that mention a term once by chance are no longer penalized relative to short chunks.
>
> **Why:** The denominator term $k_1(1 - b + b\,|D|/\text{avgdl})$ becomes constant $k_1$ when $b = 0$, removing the $|D|/\text{avgdl}$ factor.

### Question 5

A team's chat assistant sends raw follow-up messages like "what about the second one?" directly to dense retrieval, and their reranker evaluates only five candidates from dense-only search. Name the two highest-value fixes and why each helps.

> [!success]- Show solution
> **Answer:** Add conversational query condensing to rewrite the follow-up into a standalone query using recent history, and widen the candidate pool through hybrid dense + BM25 retrieval fused with RRF before cross-encoder reranking 50–150 candidates.
>
> **Why:** Raw follow-ups contain unresolved pronouns that retrieve poorly, and reranking only five candidates from a single retriever cannot recover a relevant chunk that dense search missed or ranked below the cut-off.

### Question 6

For the query "contrast the root causes across 300 incident reports", explain why raising top-K from 10 to 100 is the wrong fix and name a better architecture.

> [!success]- Show solution
> **Answer:** The question asks for corpus-level themes across all reports, not one locally relevant passage, so top-K retrieval returns many overlapping local chunks and loses global structure. Use GraphRAG to extract an entity-relationship graph and precompute community summaries, or a structured aggregation tool over incident metadata.
>
> **Why:** Top-K vector search optimizes local similarity to the query, whereas global sensemaking requires summarized structure built across the whole corpus.

### Question 7

Compute BM25 with $k_1 = 1.2$, $b = 0.75$, $N = 10$, $\text{avgdl} = 100$ for a query term with $n(q) = 1$ appearing once in a 200-token document. Then compute the same term's contribution in a 50-token document with the same single occurrence. Which document scores higher and why?

> [!success]- Show solution
> **Answer:** $\text{IDF} = \ln(1 + (10 - 1 + 0.5)/(1 + 0.5)) = \ln(1 + 9.5/1.5) = \ln(7.333) = 1.9924$. For the 200-token doc: length factor $= 0.25 + 0.75 \times 2.0 = 1.75$; denominator $= 1 + 1.2 \times 1.75 = 3.1$; TF factor $= 2.2/3.1 = 0.7097$; score $= 1.9924 \times 0.7097 = 1.4140$. For the 50-token doc: length factor $= 0.25 + 0.75 \times 0.5 = 0.625$; denominator $= 1 + 1.2 \times 0.625 = 1.75$; TF factor $= 2.2/1.75 = 1.2571$; score $= 1.9924 \times 1.2571 = 2.5046$. The shorter document scores higher because length normalization penalizes the longer document for a single incidental occurrence.
>
> **Why:** $b = 0.75$ scales the denominator by $|D|/\text{avgdl}$, so a document twice the average length receives a noticeably smaller term weight than one half the average length [1].

### Question 8

A cross-encoder costs 3 ms per query–chunk pair, and a late-interaction reranker stores 128-dimensional float32 vectors for 100 tokens per chunk. A team must rerank 80 candidates over a 5,000,000-chunk corpus. Compute cross-encoder reranking time for 80 candidates, the storage of late-interaction vectors for the full corpus versus single-vector 1024-dimensional float32 embeddings, and recommend an architecture.

> [!success]- Show solution
> **Answer:** Cross-encoder reranking time $= 80 \times 3\text{ ms} = 240\text{ ms}$ for 80 candidates, but applying it to all 5M chunks would take $5 \times 10^6 \times 3\text{ ms} = 15{,}000\text{ s}$ (over 4 hours) per query. Late-interaction storage per chunk $= 100 \times 128 \times 4 = 51{,}200$ bytes = 51.2 KB, so 5M chunks need about 256 GB; single 1024-dim float32 vectors need 4,096 bytes per chunk, about 20.5 GB, so late interaction is about $12.5\times$ larger. Use bi-encoder or hybrid retrieval as stage one to produce 50–150 candidates, then cross-encoder rerank those candidates; reserve late interaction for a smaller candidate or corpus subset if token-level precision is critical.
>
> **Why:** Cross-encoders have zero precomputed storage but linear query-time cost in candidates, while late interaction trades much higher storage for cheaper token-level matching; hybrid first-stage retrieval plus cross-encoder reranking balances economics and precision [2][3][4][5].

## References

[1] Stephen Robertson, Hugo Zaragoza (2009). *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389. — Defines the probabilistic relevance framework and BM25's IDF, term-frequency saturation, and length-normalization components.

[2] Gordon V. Cormack, Charles L. A. Clarke, Stefan Buettcher (2009). *Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods.* SIGIR 2009, 758–759. — Introduces Reciprocal Rank Fusion and demonstrates its effectiveness for merging ranked result lists without score calibration.

[3] Anthropic (2024). *Contextual Retrieval in AI Systems.* Anthropic Engineering. https://www.anthropic.com/news/contextual-retrieval — Evaluates contextual embeddings plus contextual BM25 and reranking, reporting Top-20 retrieval failure-rate reductions and practical hybrid-query guidance.

[4] Jacob Devlin, Ming-Wei Chang, Kenton Lee et al. (2018). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — Introduces the bidirectional transformer encoder used by bi-encoder retrievers and cross-encoder rerankers.

[5] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Introduces the Transformer and scaled dot-product self-attention that enable full query–document cross-attention in cross-encoder rerankers.

[6] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Covers term-based vs. embedding retrieval, hybrid search, query rewriting, and reranking in production RAG systems.

**Next chapter:** [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security|05 — RAG evaluation and security]] — measure the retriever and generator separately with IR metrics and RAGAS, then enforce ACL pre-filtering and layered defenses against indirect prompt injection.
