---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 6"
  - "Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "Robertson & Zaragoza (2009) — The Probabilistic Relevance Framework: BM25 and Beyond"
  - "Cormack et al. (2009) — Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods"
  - "Malkov & Yashunin (2016) — Hierarchical Navigable Small World graphs"
  - "Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts"
  - "Es et al. (2023) — Ragas: Automated Evaluation of Retrieval Augmented Generation"
  - "Yao et al. (2022) — ReAct: Synergizing Reasoning and Acting in Language Models"
  - "Shinn et al. (2023) — Reflexion: Language Agents with Verbal Reinforcement Learning"
  - "Packer et al. (2023) — MemGPT: Towards LLMs as Operating Systems"
  - "Zhong et al. (2023) — MemoryBank: Enhancing Large Language Models with Long-Term Memory"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - rag
  - agents
  - memory
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 02 — RAG, agents, and memory

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Theme: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering#Theme 3 — Context construction: prompting, RAG, and agents|Theme 3 — Context construction: prompting, RAG, and agents]] · Prev: [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense|01 — Prompt engineering and defense]] · Next: [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT|01 — Finetuning, memory bottlenecks, and PEFT]]

> [!abstract] Abstract
> Foundation models are trained once on a static corpus, yet production applications must answer queries over private, evolving, and tool-reachable data without retraining. Retrieval-augmented generation (RAG) couples a retriever — which performs offline indexing and online top-$k$ querying using lexical scoring such as BM25 or dense embeddings [1][2][3] — with a generator that conditions on the retrieved context [1]. Hybrid dense–sparse retrieval merged with Reciprocal Rank Fusion [4] and approximate nearest-neighbor indexes such as HNSW [5] make retrieval accurate at scale, while long-context studies show that simply stuffing more tokens into the prompt still suffers position-sensitive attention degradation and higher cost [6][7]. Beyond single-shot RAG, agents extend foundation models with knowledge, capability, and write-action tools, interleaving reasoning, acting, and observing in loops such as ReAct and Reflexion [8][9]. Because every multi-step trajectory compounds per-step error, and because conversation state overflows a finite context window, this chapter closes with memory tiering — model weights, short-term context, and external long-term stores [10][11].

**In one sentence:** RAG, agents, and memory systems construct the right query-specific context at runtime—turning a static foundation model into an up-to-date, tool-using system that can perceive and act on external data.

**If you remember only one thing:** Long context windows do not eliminate RAG or memory—more irrelevant tokens still raise cost, latency, and "lost in the middle" errors, and multi-step agent accuracy decays exponentially with step count.

## Prerequisites

- Instruction design, context efficiency (NIAH / lost in the middle), and indirect prompt injection defenses from [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense|01 — Prompt engineering and defense]].
- Evaluation concepts (precision, recall, AI judges) from [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges|01 — Evaluation methodology and AI judges]].
- Deep dives that pair with this chapter: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]], [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]], [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]], [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]], and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]].

> [!info] New to RAG and agents?
> Imagine an open-book exam. A foundation model with no retrieval is a brilliant student answering purely from memory: fast, but blind to last week's policy memo and prone to confident invention. RAG is the open textbook with sticky tabs — before answering, an assistant flips to the $k$ most relevant pages and hands them over. An agent is a student who may also pick up a calculator, browse the library, or file a form, checking after each action whether the goal is met. Memory, finally, is the student's notebook: what stays in working memory on the desk is constrained, so older notes must be summarized and moved to a filing cabinet that can be fetched back on demand.

```mermaid
flowchart LR
    D["External documents"] --> C["Chunking and indexing"]
    C --> IDX["Search index (BM25 / vector DB)"]
    Q["User query"] --> RET["Retriever (top-k chunks)"]
    IDX --> RET
    RET --> P["Prompt assembly (instructions + chunks + query)"]
    P --> LLM["Generator LLM"]
    LLM --> A["Grounded answer"]
```

*Figure 1: The core RAG loop. Offline indexing prepares chunks in lexical and/or vector stores; at query time the retriever fetches top-$k$ chunks that are stitched with instructions and the user query before generation [1].*

## 1. Retrieval-augmented generation (RAG) architecture

Instructions stay mostly constant across queries, but **context** changes for every user question. **Context construction** for foundation models plays the same role as feature engineering in classical ML: giving the model the exact information it needs to answer accurately without hallucinating.

**RAG** pairs two components: a **retriever** that fetches relevant chunks from external memory (documents, databases, chat history, or the web) and a **generator** that reads those chunks and writes the answer. The retriever has two jobs: **indexing** (preparing and storing data ahead of time) and **querying** (fetching the top *k* relevant chunks at request time). The production lifecycle—ingestion, indexing, retrieval, generation, and evaluation loops—is mapped in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]].

> [!note] Formal definition — Retriever–generator decomposition
> Let $\mathcal{D} = \{d_1, \dots, d_N\}$ be a corpus split into chunks. An **index** $I$ maps each chunk to a searchable representation (inverted index for lexical retrieval, vector for dense retrieval). Given query $q$, a **retriever** $R(q, I) \to (d_{i_1}, \dots, d_{i_k})$ returns the top-$k$ chunks scored by relevance; a **generator** $p_\theta(y \mid q, d_{i_1}, \dots, d_{i_k})$ then conditions the answer on the assembled prompt [1].

### Why long context does not kill RAG

Even with 1M–2M token context windows, RAG remains essential for two reasons. First, enterprise and personal datasets grow indefinitely—they rarely shrink to fit inside a single prompt. Second, stuffing unnecessary text into the prompt adds token cost, increases latency, and triggers the "lost in the middle" attention drop [6]. As a rough rule of thumb, Anthropic has suggested that if your entire knowledge base fits under **200,000 tokens** (roughly 500 pages), putting it straight in the prompt can work well without RAG.

## 2. Retrieval algorithms: term-based, embedding-based, and hybrid

Every retriever ranks documents by relevance to the query. Rather than dividing algorithms into *sparse vs. dense* (which awkwardly groups sparse neural embeddings like SPLADE with keyword search), Chip Huyen divides them into **term-based** and **embedding-based** retrieval. The full BM25 scoring formula, ANN index trade-offs, and reranking pipeline are worked out in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]].

### Term-based (lexical) retrieval: TF-IDF, inverted index, and BM25

**Term-based retrieval** matches exact keywords. It uses two intuitions: a term appearing often in one document (**term frequency, TF**) signals relevance to that topic, while a term appearing in almost every document (like `"the"` or `"for"`) carries little signal (**inverse document frequency, IDF**).

In plain English, **TF-IDF** rewards documents that repeat rare, informative query words:

$$\text{IDF}(t) = \log\frac{N}{C(t)}, \qquad \text{Score}(D, Q) = \sum_{i=1}^{q} \text{IDF}(t_i) \times f(t_i, D)$$

- $N$: total number of documents in the corpus.
- $C(t)$: number of documents containing term $t$.
- $q$: number of terms in query $Q$; $t_i$: the $i$-th query term.
- $f(t_i, D)$: how often $t_i$ appears in document $D$.

**Worked example:** In a corpus of $N = 10$ documents, if a rare term appears in $C(t) = 2$ documents, its raw ratio $N/C(t)$ is $5$ (versus $10/5 = 2$ for a common term). If document $D$ mentions that rare term $3$ times, it contributes far more score than a stop word appearing everywhere.

Search engines like **Elasticsearch** (built on Lucene) execute this fast using an **inverted index**—a lookup table mapping each term to the list of `(document_id, term_frequency)` pairs containing it. **Okapi BM25** improves on naive TF-IDF by normalizing for document length so long documents do not win simply by having more words [2]. It remains a fast, formidable baseline out of the box.

Watch out for **tokenization** edge cases: naive word splitting breaks multi-word phrases like `"hot dog"` into `"hot"` and `"dog"`. Using common n-grams, lowercasing, and removing stop words helps preserve intent.

### Embedding-based (semantic) retrieval and ANN algorithms

Term-based search fails on vocabulary mismatches (searching `"transformer architecture"` may return movies or electrical gear). **Embedding-based retrieval** converts both chunks and queries into dense vectors representing meaning, stores them in a **vector database**, and finds the $k$ nearest vectors (using metrics like cosine similarity).

Exact **k-nearest neighbors (k-NN)** compares the query vector against every vector in the database—accurate, but too slow at scale. Production systems use **Approximate Nearest Neighbor (ANN)** algorithms that trade a small amount of recall for massive speedups [5]:

*Table 1: Comparison of approximate nearest-neighbor indexes for embedding retrieval.*

| Algorithm | Core idea | Main trade-off |
| --- | --- | --- |
| **LSH** (Locality-Sensitive Hashing) | Hash similar vectors into the same bucket | Fast, low-memory build; lower accuracy and slower queries |
| **HNSW** (Hierarchical Navigable Small World) | Multi-layer graph connecting similar vectors | Very fast queries and high recall; heavy RAM and build time |
| **IVF** (Inverted File Index) | K-means clusters (~100–10,000 vectors/cluster); search nearest centroids | Balanced memory and speed; sensitive to cluster count |
| **PQ** (Product Quantization) | Split vectors into lower-dimensional compressed subvectors | Dramatically smaller memory and faster distance math; slight precision loss |
| **Annoy** | Random binary trees splitting the vector space | Simple, lightweight read-only index; less accurate than HNSW |

Compare vector indexes using four **ANN-Benchmarks** metrics: **recall** (fraction of true nearest neighbors found), **QPS** (queries per second), **build time**, and **index size**. Term-based search is cheaper and faster to query and index, while embedding-based search captures natural-language meaning and can be finetuned—though embeddings can obscure exact codes like `EADDRNOTAVAIL (99)`.

### Evaluating retrievers and combining them with hybrid search

Evaluate a retriever on **context precision** (what fraction of retrieved chunks are relevant) and **context recall** (what fraction of all relevant chunks were retrieved) [7]. For ranking order, use **NDCG**, **MAP**, or **MRR**. Also evaluate embeddings independently (e.g., on **MTEB**) and end-to-end RAG answer quality (using frameworks like **BEIR** for IR benchmarks and **Ragas** for RAG-specific metrics [7]).

Because lexical and semantic search catch different things, production systems use **hybrid search**—running both in **sequence** (cheap term search fetches candidates, then semantic/reranker refines) or in **parallel** as an ensemble merged with **Reciprocal Rank Fusion (RRF)** [4].

In plain language, RRF gives higher-ranked documents a larger reciprocal score across every retriever list and adds them together. The formula uses a smoothing constant $k$ (typically $60$) so no single rank-1 result dominates too harshly [4]:

$$\text{Score}(D) = \sum_{i=1}^{n} \frac{1}{k + r_i(D)}$$

- $n$: number of ranked lists (retrievers) being fused.
- $r_i(D)$: 1-based rank of document $D$ in retriever $i$'s list (absent from a list contributes 0).
- $k$: smoothing constant (typically 60) that flattens the gap between top ranks.

**Worked example:** Suppose $k = 60$ and Document A is ranked **#1** by BM25 and **#3** by vector search, while Document B is ranked **#2** by BM25 and **#2** by vector search:

- $\text{Score}(A) = \frac{1}{60 + 1} + \frac{1}{60 + 3} = \frac{1}{61} + \frac{1}{63} \approx 0.01639 + 0.01587 \approx 0.03227$ (unrounded: `0.032266`).
- $\text{Score}(B) = \frac{1}{60 + 2} + \frac{1}{60 + 2} = \frac{2}{62} \approx 0.03226$ (unrounded: `0.032258`—nearly tied!).

By contrast, using a naive $1/r$ without $k$ would give A $1 + 0.33 = 1.33$ and B $0.5 + 0.5 = 1.0$, wildly over-weighting rank #1.

> [!warning] Technical rigor note: tie-breaking and score scales in rank fusion
> Reciprocal Rank Fusion discards raw score magnitudes by design, which is why BM25 and cosine similarities can be combined safely [4]. However, near-ties such as $0.032266$ versus $0.032258$ mean floating-point precision and exact tie-breaking rules matter in production code, and RRF still assumes both retrievers return comparable candidate sets. If one retriever omits relevant documents entirely, no fusion weight can recover them; widen each candidate list before fusing.

The rank-fusion trade-off above also explains why a single retrieval method fails on exact identifiers.

> [!question]- Think first: A developer replaces BM25 with pure dense-vector search on an error-troubleshooting knowledge base, and users suddenly complain they cannot find exact code `EADDRNOTAVAIL (99)`. What is the cleanest fix?
> **Solution:** Switch to **hybrid search** combining BM25 (which excels at exact rare codes and product IDs) with dense embeddings (which handle paraphrased descriptions), then merge both ranked lists with **RRF**.

## 3. Retrieval optimization and RAG beyond text

Four practical tactics sharply boost RAG hit rates before you ever touch the generator model. Chunking sizes, overlap arcs, and contextual headers are expanded in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]].

1. **Chunking strategy:** Split documents by fixed length (characters, words, tokens), **recursive structure** (sections → paragraphs → sentences), or domain-specific splitters (ASTs for code, Q&A pairs for FAQs). Always add a small **overlap** (e.g., 20 characters on a 2,048-character chunk) so facts like `"I left my wife a note"` are not severed across chunk boundaries. Smaller chunks fit more diverse topics into the prompt, but double your index size, embedding cost, and search space—and can lose document-wide context.
2. **Reranking:** Use a fast, cheap retriever to pull a broad candidate set, then apply a stronger reranker (or **recency weighting** for emails, news, or stocks) to trim down to the top chunks that fit the prompt.
3. **Query rewriting:** Follow-up questions like `"How about Emily Doe?"` are ambiguous out of context. Use a lightweight LLM step to rewrite them into standalone queries (`"When was the last time Emily Doe bought something from us?"`) before retrieval.
4. **Contextual retrieval:** Prepend metadata (tags, extracted error codes, related FAQ questions) or a short **50–100 token LLM-generated summary** situating each chunk inside its parent document before indexing—dramatically reducing orphaned chunks.

**Bad:** Indexing a raw chunk that says `"Revenue rose 12% YoY in Q3"` with no header—neither BM25 nor vector search knows which company or year it describes.

**Good:** Prepending `"From Acme Corp 2024 Q3 Earnings Report (Section: North America): "` before generating the BM25 index entry and embedding vector.

### RAG beyond text: multimodal and tabular/SQL RAG

RAG is not limited to prose. **Multimodal RAG** retrieves images, audio, or video alongside text—either by matching metadata/captions or using shared multimodal embeddings. **Tabular/SQL RAG** lets the model answer analytical questions over structured tables by generating and executing SQL queries against the database rather than pasting giant CSVs into the prompt.

> [!question]- Think first: Why is halving your chunk size from 512 tokens to 256 tokens not a "free" accuracy win for embedding-based RAG?
> **Solution:** Halving chunk size doubles the number of chunks you must embed, store, and search—increasing cost and latency—and increases the chance that a chunk loses surrounding document context unless you also add contextual headers or overlap.

## 4. Agents: environments, tools, planning, and reflection

A RAG system is actually a simple **agent** whose tool is a retriever. More generally, an **AI agent** is anything that perceives its **environment** and acts upon it using a **tool inventory**. The LLM serves as the brain: it reads task feedback, plans actions, calls tools, and checks whether the goal is met. For the full agent loop, planning patterns, and agent-computer interface design, see [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]].

### Three categories of tools

- **Knowledge augmentation (read-only):** Text/image retrievers, SQL readers, internal search, and web browsing APIs that prevent the model from going stale.
- **Capability extension:** Tools that cover inherent LLM weaknesses—calculators (models routinely miss arithmetic like `199,999 / 292`), calendars, unit converters, code interpreters, OCR, or image generators. In the **Chameleon** study, adding 13 tools boosted GPT-4 accuracy by **+11.37%** on ScienceQA and **+17%** on TabMWP.
- **Write actions (high stakes):** Modifying databases, sending emails, or transferring money. Never give an autonomous agent unguarded write access to sensitive systems without strict permissions and human approval gates.

### Why multi-step agents need stronger models: compounding errors

Every autonomous step multiplies your failure probability. If a model has **95% accuracy per step**, over $T$ independent steps the trajectory success probability is $p^T$:

$$P(\text{all } T \text{ steps correct}) = p^T$$

- $p$: per-step success probability (here $p = 0.95$).
- $T$: number of sequential steps in the trajectory.
- Independence is an optimistic assumption: correlated errors make real trajectories fail even faster.

For $p = 0.95$:

- Over **1 step**: $0.95^1 = 95.0\%$ success.
- Over **10 steps**: $0.95^{10} \approx 59.9\%$ (~60%) success.
- Over **100 steps**: $0.95^{100} \approx 0.59\%$ (~0.6%) success.

That exponential drop explains why agents need strong planners, fewer redundant steps, and explicit validation checkpoints.

### Decoupled planning, function calling, and control flows

Instead of blindly executing steps inside one giant prompt (risking a runaway 1,000-step loop), **decouple planning from execution** across three roles: a **plan generator**, a **plan validator** (heuristics like banning unavailable tools or capping step count, or an AI judge), and an **executor**. Add an **intent classifier** up front to route in-scope requests to the right tools and reject `IRRELEVANT` queries before burning tokens.

```mermaid
flowchart LR
    Q["User task"] --> PG["1. Plan generator"]
    PG --> PV["2. Plan validator (heuristics / judge)"]
    PV -- "Invalid" --> PG
    PV -- "Valid" --> EX["3. Tool execution (function calling)"]
    EX --> REF["4. Reflection and error check"]
    REF -- "Incomplete / error" --> PG
    REF -- "Done" --> OUT["Final response"]
```

*Figure 2: Decoupled plan–validate–execute control flow. The loop returns to plan generation only when validation fails or reflection detects an incomplete/erroneous trajectory.*

When invoking tools via **function calling**, APIs typically support three modes: `required` (must call at least one tool), `none` (no tools), and `auto` (model chooses). For robustness against renamed APIs, generate high-level **natural-language plans** first and translate each step into the exact function call with a smaller model. Real plans also use four **control flows**: **sequential**, **parallel**, **if statements** (branching), and **for loops** (iterating until a condition holds).

### Reflection and error correction: ReAct and Reflexion

**Reflection** checks progress at key gates—feasibility, plan quality, after each tool output, and final completion. **ReAct** interleaves `Thought → Act → Observation` inside each step so the agent plans and reflects as it goes [8]. **Reflexion** separates an **evaluator** (scores outcomes) from a **self-reflection module** (diagnoses what went wrong so the next attempt avoids repeating the mistake) [9].

Always audit your **tool selection**: run ablation studies to drop unused tools, plot tool-call distributions, and refactor or remove tools the model repeatedly misuses. Adding too many tool descriptions bloats the prompt and hurts selection accuracy.

### Agent failure modes and evaluation

Beyond standard generation bugs, evaluate agents across three unique failure classes:

1. **Planning failures:** Calling an **invalid tool** not in the inventory, calling a **valid tool with invalid parameters**, calling a **valid tool with incorrect parameter values**, **goal failure** (violating constraints like budget or deadline), or **reflection failure** (claiming success when only 40 of 50 items were assigned).
2. **Tool failures:** External API timeouts, schema errors, or silently wrong tool outputs.
3. **Efficiency failures:** Taking too many steps, burning excessive tokens, or running too slowly to meet the task deadline.

> [!question]- Think first: An agent needs to run 10 sequential tool calls, and each call is 90% reliable. What is the overall probability that the entire 10-step trajectory succeeds without retries?
> **Solution:** $0.90^{10} \approx 34.9\%$. Even a seemingly solid 90% per-step reliability collapses to roughly one-in-three end-to-end success across 10 steps—which is why reflection, retries, and tighter plans are essential.

## 5. Memory systems and management

Agents and long conversations generate far more state than a single context window can hold. Chip Huyen organizes AI memory into three tiers based on **frequency of use**:

- **Internal knowledge (model weights):** Facts needed across almost all tasks; updated only via training or finetuning.
- **Short-term memory (context window):** Fast, limited-capacity working memory for the current task or conversation.
- **Long-term memory (external stores):** Persistent databases or vector stores accessed via retrieval; cheap to grow and easy to delete or update without retraining [10][11].

*Table 2: Three-tier AI memory hierarchy by update cost, capacity, and access latency.*

| Tier | Storage substrate | Update mechanism | Capacity | Typical latency |
| --- | --- | --- | --- | --- |
| **Internal knowledge** | Model weights | Training / finetuning | Parametric, fixed between updates | Forward-pass compute |
| **Short-term memory** | Context window (KV cache) | Append / evict / summarize each turn | Hard token limit | Fast, within prefill |
| **Long-term memory** | External DB / vector store | CRUD via retrieval pipeline | Effectively unbounded | Retrieval round-trip |

A memory system supports personalization across sessions, consistency in subjective judgments, overflow handling during long tasks, and **structural integrity** (storing tables or queues cleanly instead of flattening them into prose). The architecture of file-backed and retrieval-backed memory is expanded in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]]. MemGPT frames the context window as managed operating-system "main memory" with paging to external storage [10], while MemoryBank adds Ebbinghaus-inspired forgetting and reinforcement curves for long-term user memory [11].

### Short-term memory eviction and summarization

Reserve part of the context window for retrieved long-term memories. For example, if you reserve **30%** of the context window for long-term retrieval, short-term conversation history can use at most **70%** before triggering eviction.

- **FIFO (First In, First Out):** Drop the oldest messages first. Simple, but dangerous when early messages define the core goal or constraints of the entire session.
- **Summarization and entity tracking:** Compress older turns into a running summary while preserving key named entities, removing natural-language redundancy.
- **Reflection-based memory updates:** After each action, ask the model whether the new fact should be **inserted**, **merged** with an existing memory, or **replace** an outdated/contradicting fact.

Pair summarization with explicit **contradiction handling**. Decide up front whether newer facts overwrite older ones automatically (best for user preferences like an updated address) or whether an evaluator resolves conflicts.

> [!warning] Technical rigor note: memory is a retrieval and deletion problem, not just a compression problem
> Summarizing old turns reduces tokens but is lossy: a constraint stated once early (for example, a budget ceiling or a banned API) can vanish silently after summarization unless you maintain explicit structured fields for goals and constraints. Similarly, long-term stores need deletion and provenance controls because stale or conflicting memories retrieved with high similarity will be treated as current fact; design insert/merge/replace policies before deployment.

## Build and experiment task

Build a minimal hybrid-retrieval demo in Python over 15–20 short technical notes (including at least 3 exact error codes like `EADDRNOTAVAIL`):

1. Implement a simple BM25 scorer and a cosine-similarity embedding scorer (or mock embeddings) over chunked text with and without prepended document-title headers.
2. Merge both rankings using **Reciprocal Rank Fusion (RRF)** with $k = 60$.
3. Test 5 queries (2 exact error codes, 2 paraphrased questions, 1 ambiguous follow-up rewritten into a standalone query) and compare **context precision** for BM25-only, vector-only, and RRF hybrid search.

## Key takeaways

- **RAG** constructs query-specific context at runtime via a retriever (indexing + querying) and a generator; it stays vital even with million-token context windows.
- **Term-based retrieval** (TF-IDF, inverted index, BM25) is fast, cheap, and exact for rare codes; **embedding-based retrieval** (dense vectors + ANN algorithms like HNSW, IVF, PQ, LSH) captures semantic meaning.
- **Hybrid search** merged with **Reciprocal Rank Fusion (RRF)** combines lexical precision and semantic recall reliably.
- Optimize RAG with **recursive/overlapping chunking**, **reranking**, **query rewriting**, and **contextual retrieval** headers before scaling up models.
- **Agents** extend models with **knowledge**, **capability**, and **write-action** tools; decouple **planning, validation, and execution** to avoid runaway loops and compound errors ($0.95^{10} \approx 60\%$).
- Patterns like **ReAct** and **Reflexion** interleave reasoning, action, and self-correction, trading extra tokens and latency for higher task success.
- Organize memory into **internal weights**, **short-term context**, and **long-term external stores**, replacing naive FIFO eviction with summarization or reflection when early constraints matter.

## Chapter exam

Pass bar: answer **6 of 8** correctly without peeking, then log your result in [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00_Study_Plan]].

### Question 1

Why does Chip Huyen group SPLADE with embedding-based retrieval rather than term-based retrieval?

> [!success]- Show solution
> **Answer:** Because SPLADE's operations, strengths, and weaknesses resemble dense embedding retrieval even though it outputs sparse vectors.
>
> **Why:** Dividing methods into *term-based vs. embedding-based* instead of *sparse vs. dense* avoids miscategorizing learned sparse embeddings alongside classical keyword matching.

### Question 2

What problem does **Okapi BM25** solve compared to naive TF-IDF?

> [!success]- Show solution
> **Answer:** BM25 normalizes term-frequency scores by document length.
>
> **Why:** Without length normalization, longer documents naturally contain query terms more often and dominate rankings unfairly [2].

### Question 3

Between **HNSW** and **LSH**, which generally gives faster, more accurate queries at the cost of higher memory and build time?

> [!success]- Show solution
> **Answer:** HNSW (Hierarchical Navigable Small World).
>
> **Why:** HNSW builds a detailed multi-layer similarity graph that enables fast, high-recall traversal, whereas LSH is faster and lighter to build but less accurate at query time [5].

### Question 4

Compute the **RRF** score (with $k = 60$) for a document ranked **#1** by BM25 and **#4** by vector search.

> [!success]- Show solution
> **Answer:** $\frac{1}{61} + \frac{1}{64} \approx 0.01639 + 0.01563 = 0.03202$.
>
> **Why:** RRF sums $\frac{1}{k + r_i(D)}$ across retrievers, smoothly combining heterogeneous ranking scales without letting a single #1 rank dominate [4].

### Question 5

Why do multi-turn RAG chatbots need **query rewriting** before hitting the retriever?

> [!success]- Show solution
> **Answer:** Follow-up turns (like `"How about Emily Doe?"`) omit crucial context and pronouns needed for standalone retrieval.
>
> **Why:** Rewriting the query into a self-contained question ensures the retriever searches for the user's true intent.

### Question 6

A 20-step autonomous agent has 95% accuracy per step. Approximately what is its end-to-end success rate?

> [!success]- Show solution
> **Answer:** $0.95^{20} \approx 35.8\%$.
>
> **Why:** Multi-step agent errors compound exponentially, making planning validation, reflection, and step reduction critical.

### Question 7

Name the three subcategories of **tool-use planning failures**.

> [!success]- Show solution
> **Answer:** 1. Calling an **invalid tool** not in the inventory, 2. calling a **valid tool with invalid parameters**, and 3. calling a **valid tool with incorrect parameter values**.
>
> **Why:** Distinguishing these three tells you whether to fix the tool descriptions, schema validation, or upstream reasoning/parameter extraction.

### Question 8

Why can naive **FIFO** eviction break a long-running coding or planning agent?

> [!success]- Show solution
> **Answer:** FIFO drops the oldest messages first, which often contain the original task goal, constraints, and rules.
>
> **Why:** Summarization, entity tracking, or reflection-based memory updates preserve critical constraints while still freeing context space.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Chapter 6: RAG architecture, retrieval algorithms, agents, planning and reflection, and memory systems.

[2] Stephen Robertson, Hugo Zaragoza (2009). *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389. — Formalizes BM25 and the probabilistic relevance framework for lexical retrieval.

[3] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — Introduces RAG combining a parametric sequence-to-sequence generator with a non-parametric dense retriever.

[4] Gordon V. Cormack, Charles L. A. Clarke, Stefan Buettcher (2009). *Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods.* SIGIR 2009, 758–759. — Proposes RRF for combining ranked lists from heterogeneous retrievers.

[5] Yu. A. Malkov, D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs.* arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — Describes the HNSW multi-layer graph index for approximate nearest-neighbor search.

[6] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Shows language models use long contexts position-sensitively and degrade when relevant information sits in the middle.

[7] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Introduces RAG-specific automated metrics including context precision and context recall.

[8] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — Interleaves language-model reasoning traces with tool actions and observations.

[9] Noah Shinn, Federico Cassano, Edward Berman et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* arXiv:2303.11366. https://arxiv.org/abs/2303.11366 — Adds verbal self-reflection over evaluator feedback across agent trials.

[10] Charles Packer, Sarah Wooders, Kevin Lin et al. (2023). *MemGPT: Towards LLMs as Operating Systems.* arXiv:2310.08560. https://arxiv.org/abs/2310.08560 — Frames LLM context management as an operating-system paging problem over main and external memory.

[11] Wanjun Zhong, Lianghong Guo, Qiqi Gao et al. (2023). *MemoryBank: Enhancing Large Language Models with Long-Term Memory.* arXiv:2305.10250. https://arxiv.org/abs/2305.10250 — Proposes a long-term memory store with forgetting and reinforcement mechanisms for LLMs.

**Next chapter:** Now that you have covered prompting, RAG, agents, and memory—all techniques that leave model weights frozen—move to [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT|01 — Finetuning, memory bottlenecks, and PEFT]] to learn when and how to adapt the weights directly.
