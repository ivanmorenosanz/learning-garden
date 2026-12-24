---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar, An Illustrated Guide to AI Agents (O'Reilly, 2025/2026 Early Release), Ch. 4 Memory"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 6"
  - "Engram (persistent memory for AI coding agents) project documentation"
  - "SQLite FTS5 Extension documentation"
  - "Aider repository map with Tree-sitter documentation"
  - "CocoIndex incremental data transformation framework documentation"
  - "AI Engineering from Scratch — Phase 14 (Agent Engineering), lessons 07–10 and 31–42"
related:
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and the Agent-Computer Interface]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]]"
tags:
  - ai
  - ai-engineering
  - agents
  - memory
  - sqlite
  - fts5
  - graph-index
  - repo-map
created: 2026-12-22
updated: 2026-12-24
---

# Agent Memory, Persistent Graph Indexes, and Repo Maps

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#03 — Prompting, agents, and protocols|03 — Prompting, agents, and protocols]]

> [!abstract] Abstract
> An agent's external brain is a layered context system combining hybrid search, structural graph indexes, persistent episodic memory, and a small working context window, plus a workbench of state, scope, feedback, and verification that lets a capable model survive many turns and sessions [1][2]. Language-agent architectures formalize this as working, episodic, semantic, and procedural memory modules [3]; MemoryBank adds longitudinal memory updates and forgetting curves [4], and MemGPT treats the context window as operating-system main memory with archival paging [5]. For code, structural maps compress AST structure into a few thousand tokens while semantic indexers trade RAM for fuzzy recall, and a memory-constrained decision framework chooses among grep, FTS5, vectors, graphs, and AST maps based on query shape [1]. This concept preserves all storage schemas, progressive-disclosure token math, the repo-map re-export trap, the SQLite wikilink graph, and the artifact-derived workbench, enriched with Grootendorst and Alammar's memory taxonomy [2].

**In one sentence:** An agent's external brain is a layered context system — hybrid search, structural graph indexes, persistent episodic memory, and a small working context window — plus the workbench of state, scope, feedback, and verification that lets a capable model survive many turns and many sessions.

**If you remember only one thing:** Match the index to the question. Search finds *where* a concept lives, graphs answer *what depends on what*, persistent memory recalls *what you already decided*, and the workbench turns those facts into verified state that the next session can resume.

## 1. Intuition and mental model

An agent's context window is a fixed-size desk. Everything outside it is the filing room: reference libraries, a structural map of the building, and a notebook of past decisions. You do not carry the entire filing room to the desk; you fetch the smallest folder that answers the question, then return it when the task moves on.

A model's own memory spans three tiers by frequency of use. Facts needed across almost all tasks live in **internal knowledge (model weights)**, updated only by training or finetuning. The current task lives in **short-term memory (the context window)**, fast and limited. Everything durable across sessions lives in **long-term memory (external stores)** — databases, vector stores, or search indexes — cheap to grow and easy to update or delete without retraining.

Grootendorst and Alammar present the same hierarchy as the foundation of an agent's memory [2]: model knowledge is the permanent baseline, the context window is the fast but bounded working memory, and external memory is the durable record the agent queries on demand. Most agent stacks throw one search index at every problem and then wonder why it cannot answer "who calls this function?" or "what did we learn last week?" A well-designed external brain separates complementary layers, each optimized for a different question and cost profile, and every layer exists to keep irrelevant material out of the expensive working window.

> [!note] Formal definition — agent memory state
> Let memory be a tuple $M = (K_{\theta}, C_t, E)$ where $K_{\theta}$ is parametric internal knowledge, $C_t \subseteq \mathcal{V}^{*}$ is the working context at turn $t$ with $|C_t| \le W$, and $E = \{e_1, \dots, e_m\}$ is the external store of records with provenance metadata. Retrieval is a function $R(q, E, k) \to (e_{i_1}, \dots, e_{i_k})$ returning at most $k$ records whose tokens are appended to $C_t$.

Symbol legend: $M$ full memory system; $K_{\theta}$ knowledge in weights $\theta$; $C_t$ working context at turn $t$; $W$ context window capacity; $E$ external record store; $q$ query; $R$ retrieval function; $k$ retrieval budget.

> [!info] New to agent memory?
> Think of a surgeon in an operating room: the sterile tray in front of them is the context window — only the instruments needed for this step. The supply closet down the hall is external memory — indexed, searchable, and far larger. Nobody sterilizes the whole hospital and wheels it onto the tray; they call for the one instrument the step requires, use it, and send it back. Good memory design is mostly about deciding what stays on the tray.

## 2. Internal mechanics (deep dive)

### 2.1 Three memory tiers and the four-layer external context stack

Chip Huyen organizes AI memory into three tiers based on frequency of use:

| Tier | Where it lives | Update mechanism | Role |
|---|---|---|---|
| **Internal knowledge** | Model weights | Training or finetuning | Stable facts used across almost all tasks. |
| **Short-term memory** | Context window | Appended each turn; evicted, summarized, or reset on overflow | Fast working memory for the current task or conversation. |
| **Long-term memory** | External stores (databases, vector stores, search indexes, files) | Explicit writes and updates; no retraining | Persistent records accessed on demand via retrieval. |

*Table 1: The three memory tiers, where each lives, how it updates, and its role in an agent.*

A memory system supports personalization across sessions, consistency in subjective judgments, overflow handling during long tasks, and **structural integrity** — storing tables or queues cleanly instead of flattening them into prose.

Long-term external context splits further into four complementary layers:

```mermaid
flowchart LR
    Q["Agent task or question"] --> H
    Q --> G
    Q --> M
    subgraph L1["Layer 1: hybrid text and semantic search"]
        H["BM25 + vector embeddings + reranking<br/>Where is concept X discussed?"]
    end
    subgraph L2["Layer 2: structural graph index"]
        G["Wikilink graph for Markdown vaults<br/>AST and call graph for codebases<br/>What depends on X and what breaks?"]
    end
    subgraph L3["Layer 3: episodic persistent memory"]
        M["SQLite + FTS5, e.g. Engram<br/>What did we decide, fix, or discover before?"]
    end
    H --> W
    G --> W
    M --> W
    subgraph L4["Layer 4: working context window"]
        W["Live LLM prompt holding only<br/>the minimal slices pulled from Layers 1 to 3"]
    end
    W --> R["Agent reasoning, tool calls, and edits"]
```

*Figure 1: The four-layer external context stack. Hybrid search, structural graphs, and episodic memory each answer a different question class and funnel only minimal slices into the expensive working context.*

| Layer | What it stores | Question it answers | Typical tool |
|---|---|---|---|
| **1. Hybrid text and semantic search** | Chunks of documents and code with lexical and vector indexes | "Where is concept X discussed?" | Hybrid BM25 + dense retrieval + reranker |
| **2. Structural graph index** | Nodes and directed edges: wikilinks between notes, or AST imports and calls between symbols | "What depends on X, what breaks if I change X, and what are the hubs?" | SQLite wikilink graph; Tree-sitter or language AST repo-map |
| **3. Episodic persistent memory** | Saved observations: decisions, bugs, gotchas, file maps | "What did we decide, fix, or discover in previous sessions?" | Engram backed by SQLite and FTS5 |
| **4. Working context window** | Current prompt, tool schemas, retrieved slices | "What is the model reasoning over right now?" | LLM runtime |

*Table 2: The four external context layers, their stored content, question class, and typical tooling.*

The design rule is **complementarity, not replacement**. Layer 1 gives high-recall fuzzy discovery, Layer 2 gives exact structure, and Layer 3 gives continuity across sessions. Layer 4 is small and expensive, so the other layers exist to keep noise out of it.

### 2.2 Short-term memory: eviction, summarization, and overflow patterns

Reserve part of the context window for long-term retrieval. For example, if 30% of the window is reserved for retrieved long-term memories, short-term conversation history can use at most 70% before eviction triggers:

$$\text{history budget } B_H = (1 - \rho)\,W, \qquad \rho \in [0, 1)$$

Symbol legend: $W$ total context window tokens; $\rho$ fraction reserved for retrieved long-term memory; $B_H$ maximum tokens available to short-term conversation history before eviction.

- **FIFO (First In, First Out):** drop the oldest messages first. Simple, but dangerous when early messages define the core goal or constraints of the session.
- **Summarization and entity tracking:** compress older turns into a running summary while preserving key named entities and removing redundancy.
- **Reflection-based memory updates:** after each action, ask the model whether a new fact should be **inserted**, **merged** with an existing memory, or **replace** an outdated or contradicting one.

Pair summarization with explicit **contradiction handling**: decide up front whether newer facts overwrite older ones automatically (best for user preferences such as an updated address) or whether an evaluator resolves conflicts.

When a long-running session approaches capacity, three context-management moves exist:

1. **Compaction** — summarize older turns in place into a compact block and keep the same agent session running.
2. **Context reset with a handoff artifact** — wipe the window and start a fresh agent with structured state (current state, completed steps, remaining checklist). When models exhibit *"context anxiety"* (prematurely wrapping up as context fills), a clean reset with a handoff artifact can outperform in-place compaction.
3. **Subagent delegation** — spawn a child agent with an isolated context window; a subagent can consume 40,000 tokens searching or reading verbose logs and return only a 400-token distilled finding to the parent.

**Agentic search versus semantic search:** hybrid search is fast (~50–200 ms) and ideal for large corpora; agentic search (navigate folders, run `grep`, follow links iteratively) is slower and costs more tokens but is transparent, needs zero index maintenance on small file trees, and follows multi-hop references. Combining both — a fast hybrid search tool plus a targeted section-read tool — gives the best of both worlds.

### 2.3 Episodic persistent memory: SQLite WAL, FTS5, and progressive disclosure

Episodic memory answers questions no document index can: *What did we try last time? Why did we reject that approach? Which file had the retry bug?* One local implementation stores this in a single SQLite database exposed through a tool server, with no external service or cloud account.

**SQLite WAL (write-ahead log) mode** lets one writer append changes to a separate `-wal` file while multiple readers keep reading a consistent snapshot, giving concurrent reads and writes without a heavyweight server process. **FTS5 (Full-Text Search 5)** builds an inverted index from tokens to rows with built-in BM25 ranking. It needs no embedding model, GPU, or vector cache; the entire process stays around 15–20 MB of RSS, which suits memory-constrained hosts that already run a local embedding model for document search.

```sql
SELECT rowid,
       title,
       snippet(observations_fts, 1, '[', ']', '...', 12) AS preview,
       bm25(observations_fts) AS score
FROM observations_fts
WHERE observations_fts MATCH 'cache AND invalidat*'
ORDER BY score
LIMIT 10;
```

FTS5 supports boolean operators, phrases in double quotes, and prefix matches with `*`. Note that `bm25()` returns negative scores, so ascending order puts the best matches first. The tradeoff is lexical: FTS5 finds what was actually written, not a synonym that was never used, so good titles, keywords, and tags at save time directly improve recall.

**Progressive disclosure** keeps token usage low by funneling three calls instead of full transcripts:

1. **`mem_search`** — FTS5 query returning compact observation IDs, titles, and short snippets (~150–300 tokens). Enough to judge relevance without paying for full bodies.
2. **`mem_timeline`** — expands the chronological neighborhood around a promising ID (~300–600 tokens), recovering related decisions that did not match the original keywords.
3. **`mem_get_observation`** — fetches the full text of the one or two records actually needed (~500–1,500 tokens).

Replaying ten old sessions could cost 20,000 tokens at 2,000 tokens each. A search returning ten 80-token previews costs ~900 tokens, a timeline adds ~400, and fetching two full 600-token records adds 1,200 — roughly 2,500 tokens total, about **10x fewer tokens** with mostly signal surviving.

> [!tip] Make search return the right hit on the first try
> Write memory titles as searchable claims, not vague labels. "Fix stale config cache after reload" outperforms "Config work" for FTS5 recall, and still reads well to a human scanning the timeline.

**Minimal tool profiles and project scope.** Every exposed tool schema consumes prompt tokens on every turn, and a large tool list raises the chance the model picks the wrong tool. A minimal `core` profile (6 tools) for everyday search and write operations beats a default `all` profile (27 tools) that includes administrative utilities. Pass a `project` identifier or scope parameter so search and timeline stay inside the current repository; without scoping, a query for "auth middleware" can surface decisions from an unrelated project and crowd out the relevant record.

> [!warning] Technical rigor note
> Figures such as "Engram v3.8.0", "6-tool core versus 27-tool all profile", and "15–20 MB RSS" are version- and host-specific snapshots, not fixed protocol constants. Verify them against the current release and measure your own deployment before quoting them in a design decision; the durable principles are FTS5's lexical tradeoff, progressive disclosure, minimal tool profiles, and project scoping.

**What to save: signal over noise.**

| Category | Bad: skip it | Good: save it |
|---|---|---|
| **Architectural decisions** | "We discussed caching today." | "Chose SQLite WAL over Redis for session cache; zero ops and about 20 MB RSS; revisit if writes exceed 100 per second." |
| **Bug root causes** | A 400-line raw stack trace pasted verbatim. | "Stale config came from a 500 ms watcher debounce; fix in an exact file and line; regression test in a named test file." |
| **Gotchas and constraints** | "It works now." | "FTS5 throws syntax errors on unescaped quotes; wrap phrases in double quotes or strip punctuation before `MATCH`." |
| **File and symbol maps** | Entire directory tree output. | "Auth entrypoint re-exports the real implementation from the session module; middleware calls `requireSession()`." |
| **Secrets and noise** | API keys, tokens, passwords, raw logs, transient typos. | Nothing — never persist secrets or disposable output. |

*Table 3: Signal-over-noise memory saving rules. Persistent memory is useful only if each entry is a searchable, durable claim.*

Update or replace stale memories when a decision changes. A store full of contradictions is worse than an empty one because the agent trusts it.

### 2.4 Virtual context and consolidated memory: MemGPT, sleep-time compute, Mem0, and skill libraries

**MemGPT (virtual context)** treats the model like an operating system [5]. A small **main context** holds core facts and recent messages; an **external archival store** holds searchable records; and the agent **pages** data in and out through memory tools (`core_memory_append`, `core_memory_replace`, `archival_memory_insert`, `archival_memory_search`, `conversation_search`). When the context is about to overflow, the runtime pauses generation and lets the agent call a memory tool before continuing. `MainContext.append` evicts the oldest message past `max_messages` into an evicted list, while `ArchivalStore.search` ranks by token overlap.

**Sleep-time compute** adds offline consolidation. A separate consolidation pass between user turns summarizes, deduplicates, and reorganizes structured memory **blocks**, so the interactive path stays fast. The production trap is stale memory: a block that is never contradicted becomes an authority it does not deserve, so memory writes need provenance and recency rules.

**Hybrid memory (Mem0)** combines three stores: a vector store supplying relevance, a KV store supplying exact user-scoped facts, and a graph store supplying relationships with temporal invalidation. Retrieval fuses relevance, importance, and recency:

```text
score = w_relevance * relevance + w_importance * importance + w_recency * recency
recency = 0.5 ** (elapsed_seconds / recency_halflife_s)
```

In equation form:

$$s(m) = w_r\, \text{rel}(m) + w_i\, \text{imp}(m) + w_t \cdot 2^{-\Delta t(m)/\tau}, \qquad w_r + w_i + w_t = 1$$

Symbol legend: $s(m)$ fused memory score; $\text{rel}(m)$ vector relevance; $\text{imp}(m)$ assigned importance; $\Delta t(m)$ elapsed seconds since the memory was written; $\tau$ recency half-life in seconds; $w_r, w_i, w_t$ weights for relevance, importance, and recency.

Default configuration: `w_relevance = 0.6`, `w_importance = 0.2`, `w_recency = 0.2`, `recency_halflife_s = 86400` (one day). KV records can be added with a fixed relevance of `0.4` for user-scoped lookups. Scopes such as user, session, and agent prevent one user's memory from leaking into another's retrieval.

**Voyager skill libraries** store learned *behavior* rather than facts. Skills are executable programs indexed by embedding or token similarity; the library retrieves the closest skill, executes it, and refines or adds a new version when the result fails. This is a "skill as learned program", distinct from the portable `SKILL.md` package described in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems|A2A, Skills, and Tool Ecosystems]]; keeping the two ideas separate prevents claiming portability for environment-specific code.

> [!question]- Think first: Why does pure vector similarity often return the wrong memory for a question like "what did the user say about the project last week?"
> **Solution:** Vector similarity measures topical overlap, not recency or importance. A Mem0-style fusion score adds explicit recency and importance terms, and a KV or graph store can enforce user and temporal constraints that vector search ignores.

### 2.5 Structural code maps versus semantic code indexers

For codebases, the structural layer splits into two approaches: a **lightweight AST repo-map** that compresses structure into a few thousand tokens, and a **full semantic code indexer** that embeds code chunks for vector search.

An **AST (Abstract Syntax Tree)** is the parsed syntactic structure of source code. Tools such as Aider's repo-map use Tree-sitter or a language's built-in parser (for example Python's `ast` module) to extract structure without running the code.

The extractor pulls classes, function and method signatures, exported symbols, API route declarations, and internal import and call edges with file and line ranges. It ranks symbols by graph centrality plus `git log` churn, so the files that change most and are imported most appear near the top. The final map keeps signatures and file references, drops function bodies, and produces a **2,000–3,000-token overview** with **about 0 MB idle RAM** because parsing happens on demand and nothing stays loaded between runs.

**Why wrapper functions fool shallow maps — the re-export trap:**

```ts
// src/auth/index.ts — thin facade, no implementation logic
export { requireSession } from "./session";

// src/auth/session.ts — real implementation
export function requireSession(req: Request) {
  return verifyToken(req.headers.get("authorization"));
}
```

If the map reports `requireSession` only at `src/auth/index.ts`, the agent can edit the facade, add a duplicate helper, or miss the real call chain. Mitigate in three ways:

- Include **line ranges and edge types** (`imports`, `reexports`, `calls`) so facade chains are visible.
- Resolve re-exports to their final definition when possible, or print the chain explicitly.
- Even when the map names the file, **require the agent to read the target implementation before editing**.

A repo-map is a navigation aid, not ground truth. Treat every symbol as a lead to verify: open the real definition, check its callers, and confirm the file being edited contains logic, not a re-export.

**CocoIndex** takes the semantic path: an incremental data transformation framework written in Rust that parses and chunks code or documents, generates embeddings with local or cloud models, and continuously updates the index as files change.

| Dimension | Lightweight AST repo-map | Incremental semantic code indexer (CocoIndex) |
|---|---|---|
| **What it provides** | Signatures, imports, calls, ranked architecture map | Semantic vector search over code and documentation chunks |
| **RAM footprint** | About 0 MB idle, on-demand parsing | Rust pipeline plus embedding model: hundreds of MB to several GB locally, or remote API usage |
| **Best repo size** | Small to medium repositories, or any repo when RAM is tight | Large repositories with hundreds of thousands of lines, changing continuously |
| **Strength** | Fast, exact structural overview in one compact prompt block | Cross-language conceptual search when names and wording differ |
| **When redundant** | If a maintained IDE or LSP symbol graph exists | On small repos where a repo-map answers structure questions, or when another embedding model already runs on the host |

*Table 4: Lightweight AST repo-map versus incremental semantic code indexing across footprint, scale, and strengths.*

> [!question]- Think first: You work on a memory-constrained laptop that already runs a local embedding model for documentation search, and the repository is 12,000 lines. Should you add CocoIndex?
> **Solution:** No. Add a lightweight AST repo-map for structure at roughly 0 MB idle RAM and keep `rg` for exact symbols; a semantic code indexer becomes worthwhile when the repo grows into hundreds of thousands of lines and there is embedding capacity or a remote API budget.

### 2.6 Knowledge vault graph indexes: wikilinks, backlinks, and impact analysis

Markdown knowledge vaults link notes with wikilink syntax, forming a directed graph. Hybrid search retrieves text that looks similar; a graph index computes exact relationships.

Hybrid search cannot deterministically answer: *If I redefine this architecture note, which 14 notes link to it? Which notes are orphans? Which links point to notes that no longer exist? What is the shortest link path between two notes?* Those are graph queries and they run in milliseconds over an indexed edge table.

A zero-dependency SQLite graph needs four tables: `nodes`, `edges`, `tags`, and `attachments`.

```sql
CREATE TABLE nodes (
  id INTEGER PRIMARY KEY,
  path TEXT UNIQUE NOT NULL,
  title TEXT NOT NULL,
  mtime INTEGER NOT NULL
);

CREATE TABLE edges (
  src_id INTEGER NOT NULL REFERENCES nodes(id),
  dst_id INTEGER,            -- NULL when the link is broken or unresolved
  raw_target TEXT NOT NULL,
  line_no INTEGER NOT NULL
);

CREATE INDEX edges_src ON edges(src_id);
CREATE INDEX edges_dst ON edges(dst_id);

CREATE TABLE tags (
  node_id INTEGER NOT NULL REFERENCES nodes(id),
  tag TEXT NOT NULL
);

CREATE TABLE attachments (
  node_id INTEGER NOT NULL REFERENCES nodes(id),
  target TEXT NOT NULL
);
```

Two details keep the index accurate. First, **strip fenced code blocks and inline code spans before scanning** so example syntax inside a code sample does not create a phantom edge. Second, **resolve targets with the shortest-path rule**: a link target `Project Map` matches `Projects/Project Map.md` when that is the unique shortest suffix. Drop the alias after `|` and anchors such as `#Heading` or `#^block` when resolving the node, while optionally keeping them as edge metadata for section-level impact.

```sql
-- Hubs ranked by in-degree
SELECT n.path, COUNT(*) AS backlinks
FROM edges e
JOIN nodes n ON n.id = e.dst_id
GROUP BY n.id
ORDER BY backlinks DESC
LIMIT 20;

-- Broken links to fix
SELECT src.path, e.raw_target, e.line_no
FROM edges e
JOIN nodes src ON src.id = e.src_id
WHERE e.dst_id IS NULL;

-- Orphans with no incoming links
SELECT n.path
FROM nodes n
WHERE NOT EXISTS (SELECT 1 FROM edges e WHERE e.dst_id = n.id);

-- One-hop and two-hop neighborhood from a starting note
WITH RECURSIVE neighbors(node_id, depth) AS (
  SELECT :center_id, 0
  UNION
  SELECT e.dst_id, neighbors.depth + 1
  FROM neighbors
  JOIN edges e ON e.src_id = neighbors.node_id
  WHERE neighbors.depth < 2 AND e.dst_id IS NOT NULL
)
SELECT DISTINCT n.path, MIN(neighbors.depth) AS depth
FROM neighbors
JOIN nodes n ON n.id = neighbors.node_id
WHERE depth > 0
ORDER BY depth, n.path;
```

For a five-hundred-note vault, these queries return in milliseconds. Reverse edges power 1-hop backlink lists and 2-hop impact analysis before renaming or rewriting a note. A periodic audit catches orphans, broken links, dead ends, duplicate titles, and hub concentration before the vault rots.

**Index hygiene.** Incremental search and embedding indexes accumulate **orphaned chunks** as notes are renamed, split, merged, or deleted. A chunk whose source path no longer exists still matches queries, dilutes precision, and consumes reranker slots with stale claims; a rename can leave both an old and a new near-duplicate chunk. Run periodic **`cleanup`** to remove chunks whose source file is missing or whose stored hash or `mtime` no longer matches, then run incremental **`embed`** to process only added or modified notes. Use the same embedding model and version for indexing and querying; if you upgrade models, re-embed the entire corpus because mixing vector spaces silently degrades every similarity score. Prune stale rows from the graph index on the same schedule.

### 2.7 The tool decision matrix and a worked two-session example

| Tool | Best for | RAM cost | Token savings | Blind spot | When to skip it |
|---|---|---|---|---|---|
| **Native `rg` / `grep`** | Exact symbols, error codes, identifiers; small to medium repos with zero setup | ~0 MB idle | High for exact hits; poor when wording differs | No semantic match, graph, or cross-session recall | Skip adding an index while `rg` answers in under a second |
| **Hybrid search (BM25 + vectors)** | "Where is concept X discussed?" across mixed prose, docs, and code | Hundreds of MB local embedding model, or near zero with remote API | High: 5–15 ranked chunks instead of reading files | Cannot count backlinks, trace callers, or recall past sessions; index goes stale | Skip on tiny corpora when keyword search works; drop vectors if RAM/GPU is tight |
| **Incremental semantic code indexer (CocoIndex)** | Massive continuously changing repos, cross-language conceptual code search | High: Rust pipeline plus embedding model or cloud API | High on huge codebases | No guaranteed exact call graphs or every definition; needs cleanup | Skip on small repos or hosts already running another embedding model |
| **Lightweight AST repo-map** | Fast architecture overview, signatures, import/call edges, churn-ranked hotspots | ~0 MB idle, on-demand | Very high: ~2,500 tokens replace dozens of reads | Shallow map may point to wrappers; misses dynamic dispatch and generated code | Skip if a modern IDE/LSP graph exists, or the codebase is a single script |
| **Vault wikilink graph** | Backlinks, impact analysis, hubs, orphans, broken links, shortest paths | Low: SQLite file of a few MB | Very high: exact lists instead of grepping or embedding | Knows only explicit wikilinks; ignores semantic similarity | Skip for small note folders with almost no links |
| **Persistent memory (Engram)** | Cross-session decisions, root causes, gotchas, file maps | ~15–20 MB RSS, local SQLite and FTS5 | Very high: 10x or more with progressive disclosure | Only recalls what was saved; lexical BM25 misses pure paraphrases; rots if not updated | Skip for one-off tasks or when policy forbids persistent storage |

*Table 5: Tool decision matrix across RAM, token savings, blind spots, and skip conditions.*

**Worked example — one bug, two sessions, 500 notes.**

**Session 1 (reproduce and fix).** Persistent memory fires first: `mem_search "stale config cache reload"` returns two compact observation IDs from an earlier session; `mem_timeline` shows a related gotcha; `mem_get_observation` fetches only those two records (~2,000 tokens instead of replaying transcripts). The AST repo-map places config loading near the top by churn and shows call edges; seeing that `requireCacheKey` is a re-exported facade, the agent follows the resolved line range to the real implementation and reads it before editing. Hybrid search adds the error string from a runbook and test file, a design note with different wording, and keeps the top four chunks. The working context receives two memory records, the repo-map slice, and four chunks; the agent patches the real implementation, runs the targeted test, and confirms green. Finally `mem_save` records the root cause, fixed file and line, test location, and the facade warning (~200 tokens) for next month.

**Session 2 (update the architecture note).** The wikilink graph answers reverse-edge queries showing the note is linked from 14 notes, and a two-hop query surfaces hubs that reference it indirectly — an exact impact list before renaming. Hybrid search catches three notes discussing the old strategy without linking it. A graph audit reports two broken links and confirms the architecture note is a top hub by in-degree. After the rename, `cleanup` removes the orphaned chunk, incremental `embed` re-indexes only changed notes, and the graph prunes the deleted path so the next search has no ghost hits.

### 2.8 The coding-agent workbench: constraints, state, scope, and verification

Capable models still fail without a surrounding workbench. The seven workbench surfaces are **instructions, state, scope, feedback, verification, review, and handoff**; a prompt-only run touches files outside scope, never runs tests, declares success with no acceptance check, and leaves no state, while the same model with a workbench has each surface catch a failure.

The minimal workbench is three files:

- **`AGENTS.md`** is a router: it tells the agent to read state, board, and rules, and states the definition of done and verification command rather than duplicating the manual.
- **`agent_state.json`** is the system of record for active task, touched files, assumptions, blockers, and next action.
- **`task_board.json`** is the queue with status and acceptance criteria.

Running the loop twice shows the second turn picking up exactly where the first stopped. State must be schema-validated and written atomically (`validate`, `atomic_write`) so a crash cannot leave a truncated JSON file that breaks the next session.

```mermaid
flowchart LR
    A["AGENTS.md router"] --> B["agent_state.json"]
    A --> C["task_board.json"]
    A --> D["agent-rules.md"]
    B --> E["Run one turn"]
    C --> E
    D --> E
    E --> F["Runtime feedback<br/>stdout, stderr, exit code"]
    F --> G["Verification gate"]
    G -->|"pass"| H["Reviewer and handoff"]
    G -->|"fail"| I["Feedback record and next action"]
    I --> B
    H --> J["Session boundary"]
    J -->|"next session"| B
```

*Figure 2: The minimal agent workbench. A router file points to state, board, and rules; each turn produces feedback that must pass a deterministic gate before review and handoff.*

**Instructions as executable constraints.** Rules become machine-checkable when they are structured: startup (`state_file_fresh`), forbidden (`no_release_script_edits`), definition of done (`tests_pass`), uncertainty (`opened_question_when_unsure`), and approval (`new_dependency_approved`). Parsing them into a rule checker produces a diff-friendly JSON report that is reviewable, unlike a long prose prompt.

**Scope is a contract, not a suggestion.** A scope contract lists allowed path globs, forbidden paths, rollback expectations, and optional egress or step budgets. `scope_check` compares the run's touched files against the contract and archives the report. Merging parent and child contracts takes the **intersection of permissions and the stricter bound**, so delegation cannot widen authority.

**Feedback is captured deterministically, not reconstructed from memory.** Keep the first 5 and last 30 lines of long output (`HEAD_LINES = 5`, `TAIL_LINES = 30`), redact secrets, rotate the log, and refuse to advance the loop when the feedback record is missing. Feedback is not telemetry: telemetry serves dashboards, while feedback is the specific evidence the next turn needs to correct course.

**Verification must be deterministic and unforgeable.** A gate checks acceptance, scope, rules, and coverage (default coverage floor `0.80`); any override requires a signed record from a verification secret. One report, one path, refuse without exception: a gate that can be talked out of failing is not a gate.

**Initialization scripts** probe runtime, dependencies, test command, environment variables, state freshness, and last-known-good diff, failing loud and in one place when the environment is not ready.

**Review is a separate role from building.** The reviewer reads evidence and scores dimensions (problem fit, scope discipline, assumptions, verification, handoff); it cannot edit the diff, which prevents it from fixing what it should be judging.

**Handoffs are generated from artifacts, not written from memory.** The payload carries seven fields — task id, summary, changed files, commands run, failed attempts, open risks, and next action — plus verdict pointers and the feedback tail. Trimming keeps the last 5 records plus every non-zero exit so a failure is never trimmed away.

**The feedback ratchet.** A one-off correction becomes a system when it is routed to an owned artifact — evaluation, policy, context, runtime, or backlog — with a priority, verification evidence, an owner, an expiry, and a retirement check so the rule set can shrink as well as grow.

> [!question]- Think first: Why must a reviewer agent be unable to edit the diff, and why must a handoff be generated from artifacts rather than written by the agent from memory?
> **Solution:** A reviewer that can edit can fix the problem it is judging and loses independence; separating builder from reviewer keeps the evidence honest. A generated handoff reads state, verdict, review, and feedback artifacts so it cannot omit a failed attempt or invent a passing test.
>
> **Why:** Artifact-derived handoffs are checkable by pointers, and `trim_feedback` preserves non-zero exits even when trimming, which a prose summary can silently drop.

## 3. Cross-domain connections

| Related domain | Verified note | How it connects |
|---|---|---|
| Microsoft / AD | [[Microsoft/AD/08_LDAP_Global_Catalog_And_Scheduled_Task_Auth\|LDAP, Global Catalog, and Scheduled Task Auth]] | A Global Catalog is a partitioned, indexed directory for exact structural lookups; the wikilink graph and SQLite edge tables play the same role for a knowledge vault. |
| Monitoring / Splunk | [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials\|Splunk Architecture, Indexing, and SPL Essentials]] | Inverted indexes and lexical ranking mirror FTS5/BM25; index hygiene (pruning orphaned chunks) parallels retention and bucket maintenance. |
| Self-Hosting | [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync\|Data Durability, Backups, and CouchDB Sync]] | SQLite WAL gives a single-writer, multi-reader local store; conflict handling and sync hygiene are the same durability concerns as a replicated database. |
| Self-Hosting | [[Self-Hosting/03_Docker_Containers_and_Networking\|Docker Containers and Networking]] | Local tool servers running over stdio or containers are the deployment substrate for persistent memory stores; sandbox isolation limits blast radius. |

## 4. Common traps and troubleshooting

| Symptom | Likely root cause | Diagnostic signal | Fix |
|---|---|---|---|
| Incremental index returns hits from deleted notes | Orphaned chunks left by rename or delete | Search results cite paths that no longer exist | Run periodic `cleanup`, then incremental `embed`; prune stale graph rows on the same schedule. |
| Agent edits a re-export facade and the fix does nothing | Repo-map pointed to the wrapper without line-range or re-export edges | Diff touches only a facade file | Include edge types and line ranges, resolve re-exports, and require reading the real implementation before editing. |
| Persistent memory returns decisions from an unrelated project | Missing project scope on memory queries | `mem_search` results mention other repositories | Pass a project identifier on search and timeline calls; keep cross-project lookup deliberate. |
| Memory store contradicts current code | Stale memories never updated after a decision changed | Two observations with incompatible fixes for the same issue | Update or replace stale records; prefer superseding entries over silent appends. |
| Hybrid search fails "which files call this function?" | Similarity ranking has no exact edge semantics, especially across wrappers | Plausible but incomplete file list | Use the AST call graph or exact `rg` search, then read each real implementation. |
| Second agent session repeats work or invents a passing test | Handoff written from memory instead of generated from artifacts | Summary omits a failed attempt or cites no verdict | Generate handoff from state, verdict, review, and feedback files; keep non-zero exit records in the tail. |
| Verification gate is bypassed under pressure | Override has no signature or audit trail | Task marked done with no acceptance evidence | Require signed overrides and a single deterministic report path; refuse without exception. |

*Table 6: Memory, index, and workbench failure modes with diagnostic signals and fixes.*

**Bad:** Replaying ten full past session transcripts into the prompt and trusting a prose summary handoff written from the agent's memory.

**Good:** Use the three-step progressive disclosure funnel (`mem_search` -> `mem_timeline` -> `mem_get_observation`), scope memory per project, keep the graph index in sync, and generate a structured handoff from artifacts with verdict pointers.

## 5. Expert judgment (when to use and when not to)

| Option | Cost | Latency | Complexity | Best fit |
|---|---|---|---|---|
| `rg` / `grep` only | Very low | Very low | Very low | Exact symbols and small repositories; always the first baseline. |
| AST repo-map | Low (0 MB idle) | Low | Medium | Architecture overview and call-graph orientation on small to medium repos. |
| Semantic code indexer | High RAM or API cost | Medium | High | Huge, continuously changing, multi-language repositories. |
| Vault wikilink graph | Low | Milliseconds | Medium | Backlinks, impact analysis, orphans, and broken-link audits in Markdown vaults. |
| Persistent episodic memory | Low (~15–20 MB RSS) | Low | Low to medium | Multi-session work where decisions, root causes, and gotchas must survive. |
| Full workbench (state, scope, gates, handoff) | Medium | Medium | Medium to high | Autonomous coding or operations tasks that must be auditable and resumable. |

**Use this when:** Work spans multiple sessions, multiple repositories, or a knowledge base large enough that the model cannot hold it in context, or when autonomous work requires durable, verifiable state.

**Choose an alternative when:** The task is one-off (skip persistent memory), the repo is a single script or under a few thousand lines (skip repo-map and semantic index), or a note folder has almost no links (skip the graph).

**Anti-pattern to avoid:** Adding a vector database, a graph database, and a memory service on day one; start with exact search and the smallest index that answers the actual question class, then grow only where a question goes unanswered.

## 6. Key takeaways

- Memory has three tiers — parametric weights, short-term working context, and external long-term stores — and only the last two are editable at runtime.
- External context layers are complementary: hybrid search for discovery, graph/AST for exact structure, episodic memory for prior decisions, and the context window for minimal slices.
- Reserve window capacity for retrieval (e.g., 70/30 split) and choose eviction, summarization, compaction with handoff, or subagent delegation deliberately.
- SQLite WAL + FTS5 gives a low-RAM lexical episodic store; progressive disclosure cuts replay cost by roughly 10x.
- MemGPT-style virtual context pages memory through tools, and hybrid memory fuses relevance, importance, and recency with explicit scopes [5].
- AST repo-maps are compact navigation aids, not ground truth: include re-export edges and always read the real implementation before editing.
- Wikilink graph SQLite tables answer exact backlink, orphan, broken-link, and 2-hop impact questions that similarity search cannot.
- The workbench turns memory into verified state: structured rules, scope contracts, deterministic feedback, signed gates, independent review, and artifact-generated handoffs [1].

## Active recall

### Question 1

Your 500-note vault renames an architecture note and you need every affected note. Which layer finds them, and how?

> [!success]- Show solution
> **Answer:** The vault wikilink graph answers with reverse edges (`edges` where `dst_id` matches the note) plus a two-hop recursive SQL query; hybrid search then catches unlinked semantic mentions, and the periodic audit verifies no broken links remain.
>
> **Why:** Deterministic edge traversal is exact where similarity ranking cannot enumerate reverse dependencies or compute shortest paths.

### Question 2

Why is replaying ten old session transcripts worse than using the three-step progressive disclosure funnel, and what is FTS5's main recall limitation?

> [!success]- Show solution
> **Answer:** Ten full transcripts may cost ~20,000 tokens, while search previews, a narrow timeline, and one or two full observations total ~2,500 tokens. FTS5 is lexical BM25 only, so pure synonyms score zero.
>
> **Why:** Progressive disclosure keeps only the relevant slices in the expensive window; saving searchable titles and canonical keywords improves lexical recall, and hybrid vector search covers paraphrases.

### Question 3

An incremental embedding index returns hits from notes deleted last week. What happened, and what two-step maintenance fixes it?

> [!success]- Show solution
> **Answer:** Deleted or renamed notes left orphaned chunks in the vector index. Run periodic `cleanup` to delete missing or hash-changed chunks, then incremental `embed` to re-index only modified notes with the same embedding model version.
>
> **Why:** Stale chunks dilute precision and consume reranker slots; mixing embedding model versions silently distorts similarity scores.

### Question 4

In an agent workbench, why is `agent_state.json` the system of record while `AGENTS.md` is only a router, and why must a handoff be generated?

> [!success]- Show solution
> **Answer:** Mutable facts (active task, touched files, assumptions, blockers, next action) live in schema-validated state, while `AGENTS.md` stays a small pointer to state, board, and rules. Handoffs are generated from state, verdict, review, and feedback artifacts with verdict pointers.
>
> **Why:** From memory, instructions drift and prose handoffs drop failed attempts or overstate success; artifact-derived records stay checkable across sessions so delegation cannot widen scope and the next agent resumes from evidence.

### Question 5

A user asks "what did we decide about the caching layer last month?" A pure vector search returns a 2023 note about caching. Explain the scoring fix with the fusion formula and default weights.

> [!success]- Show solution
> **Answer:** Use $s(m) = w_r\text{rel}(m) + w_i\text{imp}(m) + w_t 2^{-\Delta t(m)/\tau}$ with defaults $w_r=0.6, w_i=0.2, w_t=0.2, \tau=86400$ s. A stale note accumulates a tiny recency term $2^{-\Delta t/\tau}$, while a recent decision retains a meaningful recency contribution; user/session scopes and a KV or graph store enforce exact constraints.
>
> **Why:** Pure vector similarity measures topical overlap only; recency/importance fusion and explicit scoping prevent a stale topical match from crowding out the relevant decision.

### Question 6

A repo-map shows `requireSession` defined in `src/auth/index.ts`, and an agent patches that file with no behavioral effect. What is the trap and three mitigations from the note?

> [!success]- Show solution
> **Answer:** The re-export (facade) trap: `src/auth/index.ts` only re-exports `requireSession` from `./session`. Mitigate by emitting line ranges and edge types (`imports`, `reexports`, `calls`), resolving re-exports to final definitions, and requiring the agent to read the target implementation before editing.
>
> **Why:** A shallow structural map is a navigation aid, not ground truth; wrapper chains hide where logic lives, so the agent can edit a facade and miss the real call chain.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Chapter 6 source for memory tiers, reservation/eviction strategies, and agent context management.

[2] Maarten Grootendorst & Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Primary book: Ch. 4 Memory, used for the agent memory hierarchy.

[3] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Explicit working, episodic, semantic, and procedural memory modules for language agents.

[4] Wanjun Zhong, Lianghong Guo, Qiqi Gao et al. (2023). *MemoryBank: Enhancing Large Language Models with Long-Term Memory.* arXiv:2305.10250. https://arxiv.org/abs/2305.10250 — Long-term memory with forgetting/update curves and user behavior adaptation.

[5] Charles Packer, Sarah Wooders, Kevin Lin et al. (2023). *MemGPT: Towards LLMs as Operating Systems.* arXiv:2310.08560. https://arxiv.org/abs/2310.08560 — Virtual-context paging between main context and archival memory.

[6] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — Combines parametric and non-parametric memory via retrieval.

[7] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Long-context position sensitivity motivating selective retrieval over dumping.
