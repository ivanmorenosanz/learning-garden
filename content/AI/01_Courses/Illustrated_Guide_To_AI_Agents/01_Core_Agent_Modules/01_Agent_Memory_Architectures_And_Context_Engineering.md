---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8 — Chapter 4 Memory (pp. 6–52)"
  - "Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan, et al. (2023) — Cognitive Architectures for Language Agents"
  - "Patrick Lewis, Ethan Perez, Aleksandra Piktus, et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "Wanjun Zhong, Lianghong Guo, Qiqi Gao, et al. (2023) — MemoryBank: Enhancing Large Language Models with Long-Term Memory"
  - "Charles Packer, Sarah Wooders, Kevin Lin, et al. (2023) — MemGPT: Towards LLMs as Operating Systems"
  - "Nelson F. Liu, Kevin Lin, John Hewitt, et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts"
  - "Yu. A. Malkov, D. A. Yashunin (2016) — Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs"
related:
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents — course index]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent memory and repo maps]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt caching and context engineering]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG architecture and lifecycle]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and vector search]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid retrieval, BM25, RRF, and reranking]]"
tags:
  - ai
  - agents
  - memory
  - context-engineering
  - rag
  - memgpt
  - memorybank
  - illustrated-guide-to-ai-agents
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Agent memory architectures and context engineering

> Up: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]] · Theme: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|01 — Core Agent Modules]] · Prev: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]]

> [!abstract] Abstract
> A bare large language model is stateless: every call receives only the tokens placed in its context window, so any appearance of remembering is an explicit prompt-construction policy [1]. This chapter reconstructs the memory module of *An Illustrated Guide to AI Agents* Chapter 4 through the CoALA taxonomy of working, episodic, semantic, procedural, and parametric memory [1][2], then derives the two mechanisms that keep memory operational: bounded short-term compression (message trimming versus rolling summarization) and external long-term retrieval-augmented generation [3]. It evaluates adaptive forgetting in MemoryBank [4], virtual-context paging in MemGPT [5], agentic retrieval patterns, and the empirical evidence that long-context performance degrades with position and length [6]. The chapter closes with context engineering as the discipline of selecting, compressing, ordering, and specifying the entire context — treating memory as a measurable systems component rather than an implicit prompt property [1].

**In one sentence:** Agent memory is an explicitly engineered state system — a budgeted working context plus external stores read by retrieval or agentic search — and context engineering is the policy that decides which tokens reach the model on every call.

**If you remember only one thing:** The model never remembers; the harness does. Whatever is not re-inserted into the context window does not exist for the next call, and every token inserted costs attention, latency, and money.

> [!info] New to agent memory?
> Think of a brilliant consultant with no short-term memory who works only from the folder you hand over at the start of each meeting. Between meetings, an assistant must choose what to write in the folder: the last few minutes of conversation, a one-page summary of everything so far, or pointers to a filing cabinet the consultant can request pages from. A bigger folder does not automatically help — the consultant reads the first and last pages carefully but skims the middle, and every extra page takes longer to read.

```mermaid
flowchart LR
    Q["User query / new observation"] --> CTX["Working context window (bounded tokens)"]
    SYS["System prompt (procedural)"] --> CTX
    HIST["Short-term history: trim or summarize"] --> CTX
    RET["Retrieved facts (semantic)"] --> CTX
    EXP["Past episodes and outcomes (episodic)"] --> CTX
    CTX --> LLM["LLM call: tokens in -> tokens out"]
    LLM --> ACT["Answer or action"]
    ACT --> UPD["Memory update policy: write, compress, evict"]
    UPD --> HIST
    UPD --> EXP
    UPD --> STORE["External long-term stores (RAG / agentic search)"]
    STORE --> RET
```

*Figure 1: The memory loop of an LLM agent. The context window is a bounded working buffer assembled on every call from procedural rules, short-term history, episodic traces, and retrieved semantic content; the model output then triggers an explicit write, compression, and eviction policy [1][2].*

## 1. Memory as the stateful substrate of an agent

The book opens with the observation that locally loaded LLMs are forgetful entities: information is not persisted across calls, and asking a model to "remember" a name fails unless the name is supplied again in the prompt [1]. Hosted assistants such as ChatGPT and Claude feel persistent only because they are LLMs augmented with modules — memory, tools, and retrieval — outside the model weights [1].

The book defines memory broadly as all historical information during an agent's execution plus external information beyond agent–environment interactions. For a coding agent that means both the actions it has taken and the hosted documentation and issue pages it can consult [1]. Memory therefore covers two operations: **storing** newly generated information and **remembering** relevant stored information; choosing what to write, how to store it, and when to read it changes agent behavior more than most prompt wording [1].

> [!note] Formal definition — Agent memory
> An agent memory system is a tuple $\mathcal{M} = (\mathcal{C}, \mathcal{W}, \mathcal{R}, \pi_{\text{write}}, \pi_{\text{read}})$, where:
>
> - $\mathcal{C}$: the token sequence placed in the context window on a call, $|\mathcal{C}| \le W - R$, with window size $W$ and output reserve $R$.
> - $\mathcal{W}$: a write operation mapping a new event $e_t = (q_t, a_t, o_t)$ and current state to persistent stores.
> - $\mathcal{R}$: a read operation mapping the current query and state to candidate memory items.
> - $\pi_{\text{write}}, \pi_{\text{read}}$: explicit policies deciding what is stored, retained, retrieved, and evicted — the locus of memory engineering.
>
> The LLM itself computes only $p(y \mid \mathcal{C})$; it has no hidden state across calls.

A direct consequence is that agent improvement through memory is an application-specific design problem: two tasks with the same model need different stores, schemas, and eviction rules [1]. This is why the canonical atomic note on [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|agent memory and repo maps]] emphasizes that memory is a software architecture, not a model setting.

## 2. The CoALA cognitive memory taxonomy

Rather than cataloging all human memory types, the book adopts the four external memory types from "Cognitive Architectures for Language Agents" [1][2]: short-term **working memory** and long-term **episodic**, **semantic**, and **procedural** memory. It adds **parametric memory** as the knowledge already encoded in the model's weights [1].

- **Working memory** is limited-capacity short-term storage for decision-making and reasoning; for an LLM agent it is the message history that persists across calls and is re-fed each time [1][2].
- **Episodic memory** stores specific past events and experiences — for an agent, the actions taken and their outcomes [1][2].
- **Semantic memory** stores world knowledge and external facts — an external database, Wikipedia, or the codebase being edited [1][2].
- **Procedural memory** stores how to do things — skills held in parameters or persistent system-prompt rules [1][2].
- **Parametric memory** is knowledge baked into weights during pretraining or supervised fine-tuning; it is not a reliable write target because which facts are retained versus hallucinated is not controllable in advance [1].

> [!note] Formal definition — CoALA memory partition
> Let the total agent knowledge be the disjoint union $\mathcal{K} = \mathcal{K}_{\text{work}} \cup \mathcal{K}_{\text{epi}} \cup \mathcal{K}_{\text{sem}} \cup \mathcal{K}_{\text{proc}} \cup \mathcal{K}_{\text{param}}$.
>
> - $\mathcal{K}_{\text{work}}$: current call's token buffer, read and overwritten frequently.
> - $\mathcal{K}_{\text{epi}}$: timestamped event traces $(t, \text{state}, \text{action}, \text{outcome})$.
> - $\mathcal{K}_{\text{sem}}$: external factual corpora, queried by search rather than fully loaded.
> - $\mathcal{K}_{\text{proc}}$: stable behavioral rules and skills in prompts or weights.
> - $\mathcal{K}_{\text{param}}$: frozen weights; updated only by training, slow and lossy as a fact store.

*Table 1: CoALA memory types mapped to agent implementation, read/write mechanics, and dominant failure modes [1][2].*

| Memory type | Persistent? | Typical representation | Write trigger | Failure mode |
|---|---|---|---|---|
| Working | No (single trajectory) | Message list in context window | Every turn | Overflow, truncation, lost-in-the-middle |
| Episodic | Yes | Timestamped event traces, summaries | Task completion or tool outcome | Stale or duplicated traces; privacy retention |
| Semantic | Yes | Vector index, documents, knowledge graph | Ingestion pipeline or agent write | Irrelevant retrieval, hallucination from absent facts |
| Procedural | Yes | System prompt, skill files, fine-tuned weights | Developer edit or training | Instruction conflict, over-long prompt rules |
| Parametric | Frozen | Model parameters | Pretraining / fine-tuning | Unverifiable recall, stale knowledge, no deletion path |

### 2.1 Why the taxonomy matters operationally

Types are not always physically separated: an implementation may store all traces in one database and filter by task [1]. The taxonomy still matters because each type has different write frequency, latency tolerance, and deletion requirements. Conversation turns need fast append and cheap eviction; semantic corpora need ingestion, indexing, and access control; episodic traces need auditability; parametric memory offers no reliable per-fact deletion, which becomes a compliance issue when users request erasure.

> [!question]- Think first: A support agent must answer from a company policy PDF, remember that a customer already received a refund last week, and follow a fixed escalation procedure. Which CoALA memory type handles each requirement, and which one should not be used to store the refund fact?
> **Solution:** The policy PDF is semantic memory retrieved by search; the refund event is episodic memory tied to the customer and timestamp; the escalation procedure is procedural memory in the system prompt or a skill. Parametric memory should not store the refund fact: weights cannot reliably guarantee one-time fact retention, cannot be audited per customer, and cannot delete a single user's record.

## 3. Short-term memory and the context budget

Short-term memory is implemented as a list of role-tagged messages — a system prompt, alternating user queries and assistant answers, and tool messages — that is updated on every turn and passed back to the model [1]. The LLM does not recall the prior conversation; the prior conversation is simply inserted again as context [1].

Every model has a **context window** $W$: the total tokens available for the combined input and generated output [1]. If the input plus reserved output exceeds $W$, generation is truncated or rejected. The available history budget is

$$B_{\text{hist}} = W - |\mathcal{C}_{\text{system}}| - R,$$

- $W$: context window in tokens (input plus output).
- $|\mathcal{C}_{\text{system}}|$: tokens consumed by system prompt, tool schemas, and fixed instructions.
- $R$: output reserve reserved for the model's answer and reasoning tokens.
- $B_{\text{hist}}$: tokens left for conversation history and retrieved context.

When $B_{\text{hist}}$ is exhausted, the book presents two families of policy [1]:

1. **Message trimming** removes the oldest interactions until the history fits the window. It is trivial to implement and preserves recent turns verbatim, but discards potentially important early facts [1].
2. **Rolling summarization** asks an LLM (the same or another smaller model) to compress turns into a summary that is carried forward with recent messages [1]. Variants include stacking a per-turn summary, summarizing the last $k$ turns, or maintaining one running summary updated after each turn [1].

```python
# Offline token-budget model of trimming vs. rolling summarization.
SYSTEM, ANSWER_RESERVE, WINDOW = 600, 512, 8192
TOKENS_PER_TURN = 90

raw_budget = WINDOW - SYSTEM - ANSWER_RESERVE          # available for history
max_raw_turns = raw_budget // TOKENS_PER_TURN
print("raw turns that fit:", max_raw_turns)             # 78

def rolling_summary_context(turns, keep_last=2, summary_tokens=200):
    """Tokens in context after `turns` turns under a running-summary policy."""
    recent = min(turns, keep_last) * TOKENS_PER_TURN
    return SYSTEM + ANSWER_RESERVE + summary_tokens + recent

for n in (10, 100, 1000):
    print(n, "turns ->", rolling_summary_context(n), "token budget used")
# 10 -> 1272, 100 -> 1492, 1000 -> 1492 (worst case stays bounded)
```

The arithmetic shows why summarization is attractive: raw trimming keeps at most 78 turns and then forgets earlier facts entirely, while a running summary plus two recent turns stays at 1,492 tokens regardless of conversation length. The price is information loss and **summary drift** — an error or omission in an early summary is carried forward and never recovered unless raw traces are retained externally.

> [!warning] Production / technical rigor note
> The book's simple stacking summary can itself grow until it fills the window; the running-summary variant bounds growth but compresses all history through one lossy bottleneck. Production systems typically retain immutable raw transcripts in episodic storage, summarize only the prompt view, and track which raw turns a summary covers so the agent can re-fetch original text when a summary is insufficient. Recent models and evaluations also show that context quality is positional and length-sensitive, not just a hard token limit [6][11].

### 3.1 Choosing between trim, summary, and retrieval

The book frames the policy choice as application-specific: for short conversations full history is enough; for long action sequences it is not [1]. A useful engineering rule is hierarchical: keep the system prompt and current task specification verbatim, keep the last $k$ turns verbatim, keep a rolling summary for older turns, and keep raw traces in episodic storage addressable by retrieval. Overflow policy should be an explicit function of task requirements, not an exception raised when the API rejects a request.

> [!question]- Think first: A coding agent runs 200 tool calls in one task. Its context window is 16,384 tokens, system and tool schemas take 2,400 tokens, each call/observation pair averages 300 tokens, and 1,500 tokens are reserved for the answer. Compute how many raw call pairs fit. Then explain why a rolling summary alone is dangerous for this workload.
> **Solution:** Available history is $16{,}384 - 2{,}400 - 1{,}500 = 12{,}484$ tokens, so $\lfloor 12{,}484/300 \rfloor = 41$ raw call/observation pairs fit. A summary alone is dangerous because exact file contents, test output, and line numbers are high-entropy details that summaries drop or paraphrase; the agent may "remember" that a test failed but lose the assertion text needed to fix it. Keep raw tool outputs in episodic storage and re-fetch exact records on demand.

## 4. Long-term memory and retrieval-augmented generation

Long-term memory usually means one or more external databases queried for additional information: episodic stores of past traces or semantic stores of application documents [1]. The canonical technique is **Retrieval-Augmented Generation (RAG)**, which combines a parametric generator with a non-parametric index that can be updated without retraining [1][3].

> [!note] Formal definition — RAG
> Given a query $q$ and corpus $D = \{d_1, \dots, d_N\}$, an embedding model $f$ maps text to vectors $\mathbf{e}_q = f(q)$ and $\mathbf{e}_i = f(d_i)$. Retrieval selects the top-$k$ documents
>
> $$S_k(q) = \operatorname{top\text{-}k}_{d_i \in D} \;\operatorname{sim}(\mathbf{e}_q, \mathbf{e}_i), \qquad \operatorname{sim}(\mathbf{u},\mathbf{v}) = \frac{\mathbf{u}^\top \mathbf{v}}{\|\mathbf{u}\|\,\|\mathbf{v}\|},$$
>
> and generates
>
> $$p_{\theta}(y \mid q, D) = \sum_{d \in S_k(q)} p_{\theta}(d \mid q)\,p_{\theta}(y \mid q, d)$$
>
> in the original RAG formulation, or in the common practical implementation simply conditions on a concatenated prompt $[q; d_1; \dots; d_k]$ [3].
>
> - $\mathbf{e}_q, \mathbf{e}_i$: query and document embeddings (same model required).
> - $\operatorname{sim}$: cosine similarity; inner product is equivalent when vectors are normalized.
> - $S_k(q)$: retrieved context inserted into the prompt.

The book describes RAG as two stages [1]:

1. **Ingestion:** unstructured external text is chunked, embedded into numerical representations by an embedding model, and stored in a database (a vector index) [1]. An embedding model maps semantically similar phrases to nearby vectors.
2. **Inference:** (i) embed the user query with the same model; (ii) compare against the index and extract the most relevant items — by embedding similarity or hybrid lexical-plus-vector scoring; (iii) combine retrieved items and the query into the prompt; (iv) generate the answer from the augmented prompt [1].

The intended benefit is reduced hallucination and more accurate, relevant answers when the retrieved context is actually relevant and correct [1]. The atomic notes [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG architecture and lifecycle]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|embeddings and vector search]] carry the full ingestion and indexing deep dive.

```mermaid
flowchart LR
    subgraph ING["Ingestion (offline)"]
        DOC["External documents"] --> CHUNK["Chunk into passages"]
        CHUNK --> EMB1["Embedding model f"]
        EMB1 --> INDEX["Vector / hybrid index"]
    end
    subgraph INF["Inference (online)"]
        Q["User query q"] --> EMB2["Embedding model f"]
        EMB2 --> SEARCH["Similarity search + optional rerank"]
        INDEX --> SEARCH
        SEARCH --> PROMPT["Augmented prompt: q + retrieved context"]
        PROMPT --> GEN["LLM generation"]
        GEN --> ANS["Answer with citations"]
    end
```

*Figure 2: Two stages of retrieval-augmented generation as described in the book [1]: ingestion embeds and indexes external data; inference embeds the query, retrieves relevant items, builds an augmented prompt, and generates [3].*

### 4.1 Indexing, hybrid retrieval, and reranking

At production scale, exact cosine search over millions of vectors is too slow, so systems use approximate nearest-neighbor indexes such as HNSW graphs, which trade a small recall loss for logarithmic-like search [7]. Lexical methods remain strong for exact identifiers, error codes, and rare tokens; BM25 scores documents by weighted term frequency and inverse document frequency [8]. Hybrid retrieval runs both and fuses ranked lists — for example with Reciprocal Rank Fusion (RRF), which sums $1/(k + \text{rank})$ across rankers so scores from different scales combine without calibration [9]. A cross-encoder or LLM **reranker** then sees the query and the retrieved candidates together and reorders them by joint relevance, which is more accurate than bi-encoder cosine similarity but too expensive to run over the whole corpus [1][9].

*Table 2: Retrieval stages and their role in long-term agent memory [1][7][8][9].*

| Stage | Mechanism | Strength | Cost / risk |
|---|---|---|---|
| Chunking | Split documents into passages | Fits context, isolates topics | Boundary splits lose context; too-large chunks waste tokens |
| Dense retrieval | Embedding cosine similarity | Semantic matches and paraphrase | Misses exact IDs; embedding drift if model changes |
| Sparse retrieval (BM25) | Lexical term weighting | Exact terms, codes, names | Misses synonyms and paraphrase |
| Fusion (RRF) | Reciprocal rank sum | No score calibration needed | Adds a tuning step; can dilute a clearly best hit |
| Reranking | Query–document cross-encoder / LLM | High precision on top candidates | Latency scales with candidate count |
| Context assembly | Order, compress, cite | Improves answer grounding | Position effects and context overflow |

```python
import math

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    return dot / (na * nb)

query = [1.0, 0.0]
docs = {
    "d1": [0.9, 0.1],   # close to query
    "d2": [0.2, 0.98],  # related topic, low query similarity
    "d3": [0.6, 0.80],  # medium similarity
}
scored = sorted(((cosine(query, v), k) for k, v in docs.items()), reverse=True)
print([(k, round(s, 3)) for s, k in scored])
# [('d1', 0.994), ('d3', 0.6), ('d2', 0.2)]
top = [k for _, k in scored[:2]]
print("top-2:", top)
```

## 5. MemoryBank and adaptive forgetting as a store algorithm

The book next discusses **MemoryBank**, a RAG-like long-term memory mechanism for chatbots whose memories are continuously updated rather than only appended [1][4]. MemoryBank stores three memory variants [1][4]:

- **Conversation history:** raw multi-turn interactions.
- **Summaries of past events:** LLM-generated event summaries from the conversation.
- **User portrait:** LLM-summarized personality traits and emotional state of the user, updated dynamically and always passed as context [1].

Conversation turns and summaries are embedded for retrieval; when turns are retrieved and used, their memory strength is reinforced so they persist longer, while memories not retrieved for a long time become candidates for pruning [1]. The book explains this updating mechanism with an exponential decay analogy to a forgetting curve [1].

> [!warning] Production / technical rigor note
> The decay below is a **memory-store maintenance algorithm** for an artificial retrieval database — a heuristic for which retrieved items to keep or prune. It is not a model of human memory and is not learning or study advice. In production, decay heuristics must be paired with explicit retention rules, user deletion rights, and security classification: a "user portrait" is sensitive personal data, and stale inferred traits can become self-reinforcing errors.

The formal model below states the store-level rule in continuous and discrete form; apply it only to retrieval bookkeeping, and prefer explicit retention policies for records that carry legal or privacy obligations.

> [!note] Formal definition — Exponential memory strength with reinforcement
> Each stored memory item $i$ carries a strength $S_i(t) \in [0, 1]$. Over a time step $\Delta t$ without retrieval,
>
> $$S_i(t + \Delta t) = S_i(t)\,\exp(-\Delta t / \tau_i),$$
>
> and when the item is retrieved at time $t$, its strength is reinforced:
>
> $$S_i(t^{+}) = \min\!\left(1,\; S_i(t) + \delta_i\right).$$
>
> An item is pruned when $S_i(t) < \theta$.
>
> - $\tau_i$: decay time constant (larger $\tau$ means slower forgetting).
> - $\delta_i$: reinforcement increment on retrieval.
> - $\theta$: pruning threshold; smaller $\theta$ keeps memories longer.
> - In discrete form with daily decay factor $\gamma = e^{-1/\tau}$, one day maps $S \leftarrow \gamma S$ [1][4].

```python
import math

def simulate_memorybank(days=4, gamma=0.9, theta=0.30, reinforce_day=1,
                        delta=0.25):
    """Toy per-day decay/reinforcement schedule for one memory item."""
    s = 1.0
    history = []
    for day in range(1, days + 1):
        s *= gamma
        if day == reinforce_day:
            s = min(1.0, s + delta)
        retained = s >= theta
        history.append((day, round(s, 4), retained))
    return history

for row in simulate_memorybank():
    print(row)
# (1, 1.0, True), (2, 0.9, True), (3, 0.81, True), (4, 0.729, True)
# With gamma=0.5, delta=0.4, reinforce_day=1: day 1 = 0.9, day 3 = 0.225 < 0.30 -> pruned
print(simulate_memorybank(gamma=0.5, delta=0.4, reinforce_day=1))
# [(1, 0.9, True), (2, 0.45, True), (3, 0.225, False), (4, 0.1125, False)]
```

The worked numbers illustrate the book's point: retrieved items get reinforced and survive longer, while unretrieved items decay toward the pruning threshold [1]. In an actual MemoryBank implementation, the decay schedule and reinforcement are applied to the relevance/recency score used at retrieval time rather than in a simplistic one-item loop; the structure — write, embed, retrieve, reinforce, prune — is the reusable idea.

## 6. Agentic retrieval and operating-system memory

In vanilla RAG, the LLM has no agency over what is retrieved: a static pipeline selects documents before generation [1]. In **agentic RAG**, an agent controls retrieval as a tool: it chooses which source to query, may query again based on what it learned, and decides when it has enough context [1]. The book highlights three patterns.

### 6.1 Multi-source routing and iterative search

In single-agent agentic RAG, the agent acts as a router across several external knowledge sources (vector stores, web search, APIs, email, chat) and can chain searches — extract a fact from one source, then search a second database for a follow-up [1]. In multi-agent RAG, smaller specialized retrieval agents are coordinated by a main agent, each responsible for one source or domain [1]. The architectural shift is from "retrieve once, then generate" to "search–observe–decide" inside the loop.

### 6.2 A-MEM: Zettelkasten-style linked memory

The book describes **A-MEM**, an agentic memory system inspired by Zettelkasten note-taking, built on atomicity, hypertextual links, and personalization [1]. Each memory is one interaction encoded as a note containing the raw interaction, a timestamp, LLM-generated keywords, tags, a contextual description, and an embedding of the concatenated fields [1]. On insertion, the system finds top-$k$ similar notes and asks the LLM which to link; it then updates the new note's tags, keywords, and description in light of linked memories, producing an evolving graph [1]. Retrieval can follow links from a found note to related notes [1].

### 6.3 Search-o1: retrieval inside the reasoning trace

**Search-o1** interleaves search inside a reasoning model's chain of thought using control tokens: the model emits a search query between `<|begin_search_query|>` and `<|end_search_query|>`, receives results between result tokens, and continues reasoning [1]. Because raw retrieved documents can be long and noisy, Search-o1 adds a **Reason-in-Documents** module that condenses retrieved text with the same reasoning model so the reasoning flow stays intact [1]. This runs retrieval within a single generation rather than across tool-call turns, and demonstrates that retrieval can be treated as a reasoning primitive.

### 6.4 MemGPT: virtual context management

**MemGPT** frames the context window as the "main memory" of an operating-system-like agent and external storage as "disk" [5]. When the main context approaches capacity, the agent uses function calls to page information out to archival or recall storage and page relevant information back in; system instructions describe the memory hierarchy and tell the model when to save or retrieve information [5]. This is the same eviction problem as trimming or summarization, but the model participates in the policy through tool calls rather than a hard-coded heuristic.

*Table 3: Memory and retrieval architectures compared [1][3][4][5].*

| Architecture | Who controls retrieval? | Store semantics | Update policy | Best fit |
|---|---|---|---|---|
| Vanilla RAG | Pipeline (fixed top-k) | Chunked external documents | Re-index offline | Grounded QA over a stable corpus |
| MemoryBank | Retrieval pipeline with decay | Turns, summaries, user portrait | Reinforce retrieved, decay unretrieved | Personalized conversational recall |
| Agentic RAG (router) | Agent (tool calls) | Multiple sources and APIs | Agent writes/reads on demand | Research tasks across heterogeneous sources |
| A-MEM | Agent with linked notes | Atomic linked memory notes | New notes update linked notes | Evolving long-horizon memory |
| Search-o1 | Reasoning model inside trace | External search corpus | Compress per search | Knowledge-intensive reasoning |
| MemGPT | Agent via memory functions | OS-like paged hierarchy | Explicit save/retrieve calls | Tasks outgrowing the context window |

> [!question]- Think first: In A-MEM, why is each memory note's embedding computed over concatenated fields rather than only the raw interaction, and why does the system ask the LLM to update older notes?
> **Solution:** Concatenating the interaction with generated keywords, tags, and contextual description makes the embedding represent the meaning of the episode rather than its surface wording, improving similarity recall for later queries that use different words. Updating linked older notes keeps the memory graph consistent as new evidence arrives: a later correction should update earlier descriptions and tags so retrieval does not surface obsolete isolated facts.

## 7. Context engineering: optimizing the whole context

The book contrasts **prompt engineering** (optimizing the system and user prompt) with **context engineering** (optimizing the entire context: system prompt, conversation history, internal thoughts, past experiences, and retrieved information) [1]. Formally, treating the LLM as a function from input tokens to output tokens, context engineering seeks

$$\mathcal{C}^* = \arg\max_{\mathcal{C}} \; \mathbb{E}_{y \sim p(y \mid \mathcal{C})}\!\left[\,r(q, y)\,\right] \quad \text{subject to} \quad |\mathcal{C}| \le W - R,$$

- $\mathcal{C}$: candidate context assembled from all memory sources.
- $r(q, y)$: task-specific reward or quality score for query $q$ and output $y$.
- $W - R$: hard token budget after reserving output space.
- The optimization is over content, placement, format, and ordering of tokens — not just prompt wording [1].

### 7.1 The long-context trap: NIAH is not enough

Large context windows do not remove the need for memory engineering [1]. The book cites Needle-in-a-Haystack (NIAH) retrieval grids and newer benchmarks such as RULER that add multi-hop tracing and aggregation; models that pass simple needle retrieval still degrade substantially as context length increases on harder tasks [1]. Subsequent long-context evaluations such as Michelangelo push beyond haystack retrieval to latent structure queries and similarly find that raw window size overstates usable context [11]. The practical conclusion is **context rot**: arbitrarily filling the window with more tokens hurts quality, increases latency, and consumes more compute [1].

The cost is also structural. Self-attention over $n$ tokens costs $O(n^2 d)$ operations per layer and the KV cache grows linearly in $n$, so doubling context length roughly quadruples attention compute and doubles KV memory — before any extra decoding latency [1].

### 7.2 Selection, compression, ordering, and specification

The book organizes context optimization into concrete operations [1]:

- **Context tracking and storage:** decide in advance what to track — agent behavior (tool calls, outputs, reasoning steps, conversation, failures), user behavior (intent, feedback, approvals), knowledge sources (database snapshots, external documents, structured artifacts such as `PLAN.md`), and system-level configuration and policies [1].
- **Context selection:** re-rank retrieved candidates with a model that sees the query and all candidates jointly, then keep only the most relevant; isolate contexts across specialized agents so each handles a smaller, testable problem [1].
- **Context compression:** summarize history or retrieved documents; remove redundancy with techniques such as **Maximal Marginal Relevance (MMR)**, which greedily selects documents relevant to the query but dissimilar to already-selected documents [1]:

$$\operatorname{MMR}(i) = (1 - \lambda)\,\operatorname{sim}(d_i, q) - \lambda \max_{d_j \in S} \operatorname{sim}(d_i, d_j),$$

- $\lambda \in [0, 1]$: relevance–diversity trade-off; larger $\lambda$ favors diversity.
- $S$: set of already-selected documents; the first item is the highest relevance score [1].
- $\operatorname{sim}$: cosine similarity between embeddings.

- **Context ordering:** place the most important information at the beginning or end of the context because models attend unevenly across positions. Liu et al. document a U-shaped performance curve: models perform best when relevant information is at the start or end of the input and worst when it sits in the middle, even for long-context models [6]. The book compares this to the human primacy/recency effect [1].
- **Context as specification:** the query, plan, requirements, and codebase context communicate the developer's and user's intent. Keeping only model outputs and discarding inputs destroys reproducibility, debugging, and communication; context should be tracked as the feature specification [1]. Context engineering is developer-facing, while prompt engineering is user-facing [1].

```python
import math

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    return dot / (na * nb)

def mmr_select(query, docs, k=2, lam=0.5):
    selected, remaining = [], dict(docs)
    while remaining and len(selected) < k:
        best_name, best_score = None, float("-inf")
        for name, vec in remaining.items():
            rel = cosine(query, vec)
            if selected:
                redundancy = max(cosine(vec, docs[s]) for s in selected)
            else:
                redundancy = 0.0
            score = (1 - lam) * rel - lam * redundancy
            if score > best_score:
                best_name, best_score = name, score
        selected.append(best_name)
        remaining.pop(best_name)
    return selected

q = [1.0, 0.0]
d = {"d1": [0.9, 0.1], "d2": [0.2, 0.98], "d3": [0.6, 0.80]}
print(mmr_select(q, d, k=2, lam=0.5))  # first d1, then d3 is the best diverse+relevant pick
sim_d2_d1 = cosine(d["d2"], d["d1"])
sim_d3_d1 = cosine(d["d3"], d["d1"])
print(round(sim_d2_d1, 3), round(sim_d3_d1, 3))  # 0.307 0.685
```

For this example, relevance ranks $d_1$ (0.994), $d_3$ (0.600), $d_2$ (0.200). After selecting $d_1$, the MMR scores at $\lambda=0.5$ are $0.5(0.600)-0.5(0.685)=-0.042$ for $d_3$ and $0.5(0.200)-0.5(0.307)=-0.054$ for $d_2$; $d_3$ wins narrowly. Increasing $\lambda$ toward diversity would favor $d_2$ because it is less similar to $d_1$, trading relevance for coverage.

### 7.3 Context engineering in multi-agent systems

In multi-agent systems, every agent's context must be managed, and inter-agent messages are shared context between them [1]. The book argues smaller specialized agents help: a summarization subagent, for example, receives only the papers it must summarize, so its context is small and its behavior easier to test and debug, while the orchestrator keeps the plan and final synthesis [1]. Delegation is therefore a context-engineering technique as much as a parallelism technique — a point developed further in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures|03 — Single- and multi-agent architectures]].

> [!question]- Think first: A retrieval pipeline returns five relevant chunks, but four repeat the same paragraph. The agent's answer is correct but slow and expensive. Which context-engineering operation fixes this without an extra LLM call, and what parameter controls the trade-off?
> **Solution:** Context compression via Maximal Marginal Relevance (or deduplication) removes near-duplicate chunks before prompt assembly. The $\lambda$ parameter controls the relevance–diversity trade-off: larger $\lambda$ penalizes similarity to already-selected chunks and favors coverage, while smaller $\lambda$ stays closer to pure relevance ranking. This shrinks tokens and latency and reduces the chance that one repeated paragraph dominates attention.

## 8. Production memory architecture and evaluation

Turning the chapter's concepts into a production system requires explicit policies for every arrow in Figure 1. A useful reference checklist:

- **Write policy:** store raw events and artifacts immutably; derive summaries as versioned views; tag every memory with tenant, user, timestamp, source, and sensitivity class.
- **Read policy:** retrieve by hybrid search plus rerank; enforce token budget per source; place highest-importance items at context edges rather than the middle [6].
- **Eviction policy:** combine TTL, importance, and decay; never prune audited compliance records using a heuristic score; log every deletion.
- **Consistency policy:** when new information contradicts stored memory, prefer the newer authoritative record, link both, and mark the old record superseded rather than silently overwriting.
- **Evaluation:** measure retrieval quality (context precision and recall, faithfulness of answers to retrieved context) with tooling such as Ragas [10], plus task success, token cost, and latency; long-context evaluations should test reasoning and aggregation, not only needle retrieval [11].

**Bad:** append every message, tool output, and document chunk into one ever-growing prompt until the API rejects it; treat a larger context window as a substitute for retrieval; store user traits forever with no deletion path.

**Good:** maintain a bounded working view (system + current plan + recent turns + rolling summary), keep raw traces in episodic storage, retrieve semantic evidence with hybrid search and reranking, place critical facts at the edges, prune with auditable policies, and evaluate retrieval and task outcomes separately [1][6][10].

*Table 4: Context-engineering controls and the failure each one prevents [1][6][10][11].*

| Control | Mechanism | Failure prevented | Measurable signal |
|---|---|---|---|
| Source-specific retrieval | Route query to vector/lexical/API sources | Irrelevant context from wrong corpus | Context precision / recall |
| Reranking | Cross-encoder over top candidates | Top-k noise | nDCG, answer faithfulness |
| Compression (summary, MMR) | Remove redundancy, shorten | Token bloat, context rot | Tokens per call, duplicate rate |
| Ordering | Place key evidence at start or end | Lost-in-the-middle misses | Position-stratified accuracy |
| Eviction / decay | TTL, importance, strength threshold | Unbounded growth, stale facts | Memory store size, stale-hit rate |
| Specification logging | Persist query, plan, requirements | Irreproducible agent behavior | Trace completeness audit |

## Key takeaways

- An LLM is stateless across calls; agent memory is an external state system whose read, write, and eviction policies are explicit engineering artifacts [1].
- CoALA partitions agent memory into working, episodic, semantic, procedural, and parametric types, each with different write frequency, representation, and failure modes [1][2].
- Short-term memory is a token-budget problem: reserve output and fixed prompt tokens, then choose trimming, rolling summarization, or retrieval-backed episodic storage [1].
- RAG adds updatable long-term memory through embedding, indexing, retrieval, and augmentation; hybrid retrieval, RRF, and reranking improve precision at scale [1][3][7][8][9].
- MemoryBank-style decay and reinforcement are store-maintenance heuristics for artificial memory — not human learning models — and require deletion and privacy controls [1][4].
- Agentic RAG (routing, A-MEM links, Search-o1 in-trace search) and MemGPT-style paging give the agent control over what to retrieve and when [1][5].
- Context engineering optimizes selection, compression, ordering, and specification of the whole context; more tokens can reduce quality because of positional bias and context rot [1][6][11].
- Evaluate retrieval and agent outcomes separately (context precision/recall, faithfulness, task success, cost, latency) and retain complete traces for debugging [10][11].

## Chapter exam

Pass bar: answer every question below from first principles; this exam aligns with the Day 1–2 solo pass standards in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00_Study_Plan]].

### Question 1

Classify the following into CoALA memory types and justify each: (a) the current message list sent to the model, (b) a JSON log of the last five tool calls and errors, (c) an indexed product manual, (d) the instruction "always ask before deleting files" in the system prompt, (e) the model's pretrained knowledge of Python syntax.

> [!success]- Show solution
> **Answer:** (a) working, (b) episodic, (c) semantic, (d) procedural, (e) parametric.
>
> **Why:** Working memory is the per-call token buffer; episodic memory records timestamped events and outcomes; semantic memory holds external world knowledge queried from a store; procedural memory holds rules and skills in the prompt or weights; parametric memory is knowledge frozen in model parameters from pretraining or fine-tuning.

### Question 2

A window has $W=16{,}384$ tokens. System and tool schemas consume 2,400 tokens, and the answer reserve is 1,500 tokens. Each conversation turn costs 120 tokens. A running summary costs 400 tokens and keeps the last 3 turns verbatim. Compute the maximum raw turns that fit and the steady-state token cost of the running-summary policy after 50 turns. Explain one failure mode of each policy.

> [!success]- Show solution
> **Answer:** Available history budget is $16{,}384 - 2{,}400 - 1{,}500 = 12{,}484$ tokens, so $\lfloor 12{,}484/120 \rfloor = 104$ raw turns fit. Running-summary steady state is $2{,}400 + 1{,}500 + 400 + 3(120) = 4{,}660$ tokens. Trimming loses early facts permanently; summarization accumulates summary drift and can omit exact tool outputs needed for debugging.
>
> **Why:** Trimming is lossless for recent turns but hard-caps history length; summarization trades exactness for bounded token growth. Production systems retain raw transcripts in episodic storage and summarize only the prompt view.

### Question 3

For query $q=[1,0]$, documents $d_1=[0.8,0.6]$, $d_2=[0.1,0.995]$, and $d_3=[0.7,0.714]$, compute the cosine similarities to $q$, then run one step of MMR with $\lambda=0.6$ after selecting the top-relevance document. Show the score for each remaining candidate and state which is selected.

> [!success]- Show solution
> **Answer:** $\cos(q,d_1)=0.8$, $\cos(q,d_2)\approx0.100$, $\cos(q,d_3)\approx0.700$. First selected is $d_1$. Similarities: $\cos(d_1,d_2)=0.08+0.597=0.677$; $\cos(d_1,d_3)=0.56+0.428=0.988$ (both vectors are unit norm). MMR scores with $\lambda=0.6$: $d_2: 0.4(0.100)-0.6(0.677)=-0.366$; $d_3: 0.4(0.700)-0.6(0.988)=-0.313$. So $d_3$ is selected, though both scores are negative because the redundancy penalty dominates at high $\lambda$.
>
> **Why:** MMR trades query relevance for diversity relative to already-selected documents. At $\lambda=0.6$ the penalty for near-duplication is strong; a smaller $\lambda$ would reward relevance more. If maximizing coverage were the goal, $d_2$ would be preferred despite lower relevance.

### Question 4

Explain why a vector database alone is insufficient for a coding agent editing a large repository, and describe three additional context-engineering controls you would add.

> [!success]- Show solution
> **Answer:** Vector retrieval returns chunks by semantic similarity but may miss exact symbols, file paths, call graphs, and recent edits, and top-k chunks may be redundant or stale. Add (1) repository maps and symbol indexes for exact navigation; (2) hybrid retrieval with lexical search and a reranker; (3) deduplication/compression (MMR or summarization) plus ordering of key evidence at the prompt edges; and persist the task plan and requirements as tracked context.
>
> **Why:** Code tasks need exact identifiers and structural relations, not only semantic similarity. Hybrid retrieval covers exact tokens, structural indexes answer "where is this defined", and compression/ordering protect the context budget and attention distribution [1][6].

### Question 5

A MemoryBank-style store has two memories: memory A starts at strength 0.8 with daily decay factor 0.9 and is retrieved on day 2 (reinforcement +0.2); memory B starts at 0.5 with daily decay factor 0.8 and is never retrieved. The pruning threshold is 0.35. Compute both strengths at the end of day 3 and state which is pruned.

> [!success]- Show solution
> **Answer:** Sequence per day is decay then reinforce. Memory A: day 1 $0.8\cdot0.9=0.72$; day 2 $0.72\cdot0.9=0.648$, then reinforce to $0.848$; day 3 $0.848\cdot0.9=0.7632$ — retained. Memory B: day 1 $0.4$; day 2 $0.32$; day 3 $0.256$ — below 0.35, pruned.
>
> **Why:** The retained/accessed memory is reinforced above the threshold while the unretrieved memory decays below it. This is a store-maintenance heuristic for agent memory only; deployed systems still require explicit retention and deletion rules.

### Question 6

Describe a scenario where adding more retrieved documents to the prompt makes an agent's answer worse, and design a context-engineering fix with a measurable acceptance criterion.

> [!success]- Show solution
> **Answer:** Example: a question about a specific clause in a policy retrieves the correct clause plus ten similar clauses. The correct clause lands in the middle of a long prompt and the model attends mostly to the beginning and end, or conflates clauses; the answer cites the wrong clause. Fix: rerank candidates, keep the top two to three after deduplication, place the highest-priority clause at the start or end of the context, and add chunk IDs so the answer cites sources. Acceptance criterion: on a held-out question set, context precision improves and faithfulness to the retrieved clause rises while average prompt tokens fall.
>
> **Why:** Context quality is not monotonic in token count: positional attention bias, redundancy, and distractor overlap degrade answers, while latency and cost grow with length [1][6][11]. Measuring retrieval quality and faithfulness separately verifies the fix [10].

### Question 7

Compare vanilla RAG, MemoryBank, and MemGPT on (a) who controls retrieval/eviction, (b) what is stored, and (c) the main operational risk of each.

> [!success]- Show solution
> **Answer:** Vanilla RAG: pipeline-controlled fixed top-k; stores chunked external documents; risk is irrelevant or stale retrieval and no conversational memory. MemoryBank: pipeline with a decay/reinforcement store policy; stores raw turns, summaries, and an evolving user portrait; risk is sensitive inferred traits, stale personalization, and pruning the wrong memory. MemGPT: the agent controls paging via memory function calls; stores an OS-like main context plus archival/recall stores; risk is the model mis-managing its own memory calls, context thrash, and complex debugging.
>
> **Why:** The three designs place the memory policy at different layers: static pipeline, learned demographic/recency heuristic, and model-controlled tool calls [1][4][5]. Choosing among them depends on whether the task needs stable document grounding, personalized recall, or unbounded interactive state.

## References

[1] Maarten Grootendorst and Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents: Visual Intuition for Reasoning, Multimodal, and Diffusion LLMs.* O'Reilly Media. ISBN 979-8-341-66269-8. Chapter 4, Memory (pp. 6–52) — memory taxonomy, short-term trimming and summarization, RAG, MemoryBank, agentic RAG, context engineering.

[2] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan, et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — proposes the CoALA framework with working, episodic, semantic, and procedural memory for language agents.

[3] Patrick Lewis, Ethan Perez, Aleksandra Piktus, et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — introduces RAG, combining a parametric generator with a non-parametric retriever index.

[4] Wanjun Zhong, Lianghong Guo, Qiqi Gao, et al. (2023). *MemoryBank: Enhancing Large Language Models with Long-Term Memory.* arXiv:2305.10250. https://arxiv.org/abs/2305.10250 — long-term memory store with summaries, user portrait, and decay/reinforcement updating.

[5] Charles Packer, Sarah Wooders, Kevin Lin, et al. (2023). *MemGPT: Towards LLMs as Operating Systems.* arXiv:2310.08560. https://arxiv.org/abs/2310.08560 — virtual context management and paging between main context and external memory.

[6] Nelson F. Liu, Kevin Lin, John Hewitt, et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — documents U-shaped position sensitivity in long-context retrieval and question answering.

[7] Yu. A. Malkov and D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs.* arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — HNSW graph index for approximate vector similarity search.

[8] Stephen Robertson and Hugo Zaragoza (2009). *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389 — formal basis for BM25 lexical ranking.

[9] Gordon V. Cormack, Charles L. A. Clarke, and Stefan Buettcher (2009). *Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods.* SIGIR 2009, 758–759 — rank-fusion method for combining heterogeneous retrieval result lists.

[10] Shahul Es, Jithin James, Luis Espinosa-Anke, et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — reference-free metrics for faithfulness, answer relevance, and context quality in RAG.

[11] Kiran Vodrahalli, Santiago Ontanon, Nilesh Tripuraneni, et al. (2024). *Michelangelo: Long Context Evaluations Beyond Haystacks via Latent Structure Queries.* arXiv:2409.12640. https://arxiv.org/abs/2409.12640 — long-context benchmark probing latent structure and reasoning beyond needle retrieval.

**Next chapter:** [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]]
