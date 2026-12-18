---
tags: [ai, agents, memory, engram, sqlite, fts5, graph-index, repo-map, ast, learning]
created: 2026-12-17
updated: 2026-12-17
source:
  - "Engram (Persistent Memory for AI Coding Agents) — https://github.com/Gentleman-Programming/engram"
  - "SQLite FTS5 Extension Documentation — https://www.sqlite.org/fts5.html"
  - "Aider — Repository Map with Tree-sitter — https://aider.chat/docs/repomap.html"
  - "CocoIndex — Incremental Data Transformation Framework — https://cocoindex.io/"
---

# Persistent Memory, Graph Indexes, and Repo-Maps

> Up: [[AI/AI|AI Engineering Hub]] · Track: [[AI/Agents/Agents|AI Agents]] · Prev: [[AI/Agents/Context Engineering and Token Economics|Context Engineering and Token Economics]]

**In one sentence:** An agent's external brain is four complementary layers — hybrid search, a structural graph index, episodic persistent memory, and the live context window — and each layer answers a question the others cannot.

**If you remember only one thing:** Match the index to the question. Search finds *where* a concept lives, graphs answer *what depends on what*, persistent memory recalls *what you already decided*, and the context window should receive only the smallest slice that answers the task.

---

## 1. The four layers of an agent's external brain

Most agent stacks throw a single search index at every problem and then wonder why it cannot answer "who calls this function?" or "what did we learn last week?" A well-designed external brain separates four layers, each optimized for a different class of question and a different cost profile.

```mermaid
flowchart LR
    Q["Agent task or question"] --> H
    Q --> G
    Q --> M

    subgraph L1["Layer 1: Hybrid Text and Semantic Search"]
        H["BM25 + vector embeddings + reranking<br/>e.g. QMD or CocoIndex<br/>Where is concept X discussed?"]
    end

    subgraph L2["Layer 2: Structural Graph Index"]
        G["Wikilink graph for Markdown vaults<br/>AST and call graph for codebases<br/>What depends on X, what breaks, what are the hubs?"]
    end

    subgraph L3["Layer 3: Episodic Persistent Memory"]
        M["SQLite + FTS5, e.g. Engram<br/>What did we decide, fix, or discover in previous sessions?"]
    end

    subgraph L4["Layer 4: Working Context Window"]
        W["Live LLM prompt holding only<br/>the minimal slices pulled from Layers 1 to 3"]
    end

    H --> W
    G --> W
    M --> W
    W --> R["Agent reasoning, tool calls, and edits"]
```

| Layer                                  | What it stores                                                                              | Question it answers                                                    | Typical tool                                                |
| -------------------------------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------- |
| **1. Hybrid text and semantic search** | Chunks of documents and code with lexical and vector indexes                                | "Where is concept X discussed?"                                        | QMD, CocoIndex, hybrid BM25 + dense retrieval               |
| **2. Structural graph index**          | Nodes and directed edges: wikilinks between notes, or AST imports and calls between symbols | "What depends on X, what breaks if I change X, and what are the hubs?" | SQLite wikilink graph, Tree-sitter or language AST repo-map |
| **3. Episodic persistent memory**      | Saved observations about past sessions: decisions, bugs, gotchas, file maps                 | "What did we decide, fix, or discover in previous sessions?"           | Engram backed by SQLite and FTS5                            |
| **4. Working context window**          | The current prompt, tool schemas, and retrieved slices                                      | "What is the model reasoning over right now?"                          | Your LLM runtime                                            |

The key design rule is **complementarity, not replacement**. Layer 1 gives high-recall fuzzy discovery, Layer 2 gives exact structure, and Layer 3 gives continuity across sessions. Layer 4 is deliberately small and expensive, so every other layer exists to keep irrelevant material out of it.

---

## 2. Under the hood of persistent agent memory: Engram and SQLite FTS5

Episodic memory answers questions that no document index can: *What did we try last time? Why did we reject that approach? Which file had the retry bug?* Engram implements this as a local SQLite database exposed through an MCP server, so an agent can search and write memories with no external service or cloud account.

### SQLite WAL mode and an FTS5 inverted index

**SQLite WAL (write-ahead log) mode** lets one writer append changes to a separate `-wal` file while multiple readers continue reading a consistent snapshot. That gives concurrent reads and writes without a heavyweight database server process, which matters when several agents or tool calls hit the memory store at once.

**FTS5 (Full-Text Search 5)** builds an inverted index from tokens to rows and ships with a built-in BM25 ranking function. It needs no embedding model, no GPU, and no vector cache, so the entire process stays around **15–20 MB of RSS**. That makes Engram a great fit for memory-constrained machines that already run a local embedding model for document search.

A typical FTS5 query looks like this:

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

FTS5 supports boolean operators, phrases in double quotes, and prefix matches with `*`. Note that `bm25()` returns negative scores, so ascending order puts the best matches first. The tradeoff is lexical: FTS5 finds what you actually wrote, not a synonym you never used, so good titles, keywords, and tags at save time directly improve recall.

### Progressive disclosure: three calls instead of full transcripts

Never dump entire past session transcripts into the prompt. Engram uses a **three-step progressive disclosure funnel** that keeps token usage low and precision high:

```mermaid
flowchart LR
    S["mem_search<br/>Compact IDs + short snippets<br/>about 150 to 300 tokens"] --> T["mem_timeline<br/>Chronological neighbors around one ID<br/>about 300 to 600 tokens"]
    T --> G["mem_get_observation<br/>Full text of one exact record<br/>about 500 to 1,500 tokens"]
    G --> W["Working context window<br/>Only the records that matter"]
```

1. **`mem_search`** runs an FTS5 query and returns compact observation IDs, titles, and short snippets. You see enough to judge relevance without paying for full bodies.
2. **`mem_timeline`** expands the chronological neighborhood around a promising ID, showing what was saved before and after it. This recovers related decisions that did not match the original keywords.
3. **`mem_get_observation`** fetches the full content only for the one or two records you actually need.

The math explains the savings. Replaying ten old sessions could cost 20,000 tokens at 2,000 tokens each. A search returning ten 80-token previews costs about 900 tokens, a timeline adds roughly 400, and fetching two full 600-token records adds 1,200, for a total near 2,500 tokens. That is roughly **10x fewer tokens**, and the surviving context is mostly signal.

> [!tip] Make search return the right hit on the first try
> Write memory titles as searchable claims, not vague labels. "Fix stale config cache after reload" outperforms "Config work" for FTS5 recall, and it still reads well to a human scanning the timeline.

### Minimal MCP tool profiles and project scope

Every MCP tool schema you expose consumes prompt tokens on every turn, and a large tool list increases the chance the model picks the wrong one. Engram v3.8.0 ships a **minimal `core` profile (`--tools=core`, 6 tools)** for everyday search and write operations, versus the **default `all` profile (27 tools)** that includes administrative and advanced utilities. Start with `--tools=core` and expand only when a concrete workflow needs the extras.

Memories also need **project scope**. Pass a `project` identifier or scope parameter so `mem_search` and `mem_timeline` stay inside the current repository. Without scoping, a query for "auth middleware" can surface decisions from an unrelated project and crowd out the relevant record. Cross-project lookup is useful only when you deliberately ask for it.

### What to save: signal over noise

Persistent memory is only as useful as its contents. Save durable facts that would save you a future investigation, and skip anything that is already in the repo or only matters for one turn.

| Category | Bad: skip it | Good: save it |
|---|---|---|
| **Architectural decisions** | "We discussed caching today." | "Chose SQLite WAL over Redis for the session cache; zero ops and about 20 MB RSS; revisit if writes exceed 100 per second." |
| **Bug root causes** | A 400-line raw stack trace pasted verbatim. | "Stale config came from a 500 ms watcher debounce; fix in `src/config/reload.ts:42`; regression test in `config.test.ts`." |
| **Gotchas and constraints** | "It works now." | "FTS5 throws syntax errors on unescaped quotes; wrap phrases in double quotes or strip punctuation before `MATCH`." |
| **File and symbol maps** | Entire `tree` output for the repo. | "Auth entrypoint `src/auth/index.ts` re-exports the real implementation from `src/auth/session.ts`; middleware calls `requireSession()`." |
| **Secrets and noise** | API keys, tokens, passwords, raw logs, transient typos. | Nothing — never persist secrets or disposable output. |

You should also **update or replace stale memories** when a decision changes. A memory store full of contradictions is worse than an empty one, because the agent trusts it.

---

## 3. Structural code maps vs. semantic code indexers

For codebases, Layer 2 splits into two distinct approaches: a **lightweight AST repo-map** that compresses structure into a few thousand tokens, and a **full semantic code indexer** that embeds chunks for vector search. They solve different problems and have very different RAM footprints.

### How an AST repo-map builds a 2,000-to-3,000-token overview

An **AST (Abstract Syntax Tree)** is the parsed syntactic structure of source code. Tools such as Aider's repo-map use Tree-sitter (or a language's built-in parser, like Python's `ast` module) to extract structure without running the code:

```mermaid
flowchart LR
    SRC["Repository files"] --> AST["AST extractors<br/>Tree-sitter or language ast module"]
    AST --> SIG["Class and function signatures<br/>with file and line ranges"]
    AST --> IMP["Internal import and call edges"]
    GIT["git log churn history"] --> RANK["Graph ranking<br/>centrality plus recency and churn"]
    SIG --> RANK
    IMP --> RANK
    RANK --> MAP["Compact repo-map<br/>about 2,000 to 3,000 tokens<br/>0 MB idle RAM"]
    MAP --> CTX["Agent context window"]
```

The extractor pulls classes, function and method signatures, exported symbols, API route declarations, and internal import edges. It then ranks symbols by graph centrality and `git log` churn, so the files that change most and are imported most appear near the top. The final map keeps signatures and file references but drops function bodies, producing a **2,000–3,000-token overview** with **about 0 MB of idle RAM** because parsing happens on demand and nothing stays loaded between runs.

### Why wrapper functions fool shallow maps

The most common production failure mode is the **thin wrapper or re-export trap**. A repository often has a convenient facade, such as an `index.ts` that re-exports a function from a deeper file, or a legacy module that wraps a newer implementation. A shallow map may list only the facade and omit line ranges or re-export edges:

```ts
// src/auth/index.ts — thin facade, no implementation logic
export { requireSession } from "./session";

// src/auth/session.ts — real implementation
export function requireSession(req: Request) {
  return verifyToken(req.headers.get("authorization"));
}
```

If the map reports `requireSession` only at `src/auth/index.ts`, the agent can edit the facade, add a duplicate helper, or miss the real call chain entirely. That wastes a turn and often produces an incomplete fix. You mitigate this in three ways:

- **Include line ranges and edge types** (`imports`, `reexports`, `calls`) so facade chains are visible.
- **Resolve re-exports to their final definition** when possible, or print the chain `src/auth/index.ts:1 → src/auth/session.ts:4`.
- Even when the map already names the file, **require the agent to read the target implementation before editing**.

> [!warning] The wrapper trap in practice
> A repo-map is a navigation aid, not ground truth. Treat every symbol in it as a lead to verify: open the real definition, check its callers, and confirm the file you are about to edit actually contains logic, not a re-export.

### Repo-map vs. CocoIndex: when each wins

**CocoIndex** takes the other path: it is an incremental data transformation framework written in Rust that parses and chunks code or documents, generates embeddings with local or cloud models, and continuously updates the index as files change.

| Dimension | Lightweight AST repo-map | Incremental semantic code indexer (CocoIndex) |
|---|---|---|
| **What it gives you** | Signatures, imports, calls, ranked architecture map | Semantic vector search over code and docs chunks |
| **RAM footprint** | About 0 MB idle, on-demand parsing | Rust pipeline plus embedding model: hundreds of MB to several GB locally, or remote API usage |
| **Best repo size** | Small to medium repositories, or any repo when RAM is tight | Large repositories with hundreds of thousands of lines, changing continuously |
| **Strength** | Fast, exact structural overview in one compact prompt block | Cross-language conceptual search even when names and wording differ |
| **When it is redundant** | If you already maintain a live IDE or LSP symbol graph | On small repos where a repo-map answers structure questions, or when another embedding model is already running on the host |

Add CocoIndex when structural names are not enough and the repository is large enough to justify the embedding infrastructure. On a small repository, or on a RAM-constrained machine already serving a local embedding model for documentation search, a second embedding pipeline adds memory pressure and maintenance cost without proportional benefit.

---

## 4. Knowledge vault graph indexes: wikilinks, backlinks, and impact analysis

Markdown knowledge vaults link notes with `[[wikilinks]]`, which form a directed graph. Hybrid search retrieves text that looks similar; a graph index computes exact relationships. You need both, but they answer different questions.

### Why hybrid search cannot answer graph questions

Try asking a hybrid BM25 plus vector index one of these questions:

- "If I redefine this architecture note, which 14 notes link to it?"
- "Which notes are orphans that nothing links to?"
- "Which links point to notes that no longer exist?"
- "What is the shortest wikilink path from the onboarding note to the deployment note?"

Vector similarity and keyword matching cannot compute exact degree counts, reverse edges, reachability, or shortest paths. An embedding might rank a note as "similar" to the target, but it cannot tell you deterministically whether a wikilink edge exists on line 12. Those are graph queries, and they run in milliseconds over an indexed edge table.

### A zero-dependency SQLite graph

A vault graph index needs no server and no external graph database. Four SQLite tables are enough: `nodes`, `edges`, `tags`, and `attachments`.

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

Two details keep the index accurate. First, **strip fenced code blocks and inline code spans before scanning**, so example syntax such as `[[Note]]` inside a code sample does not create a phantom edge. Second, **resolve targets with Obsidian's shortest-path rule**: `[[Project Map]]` matches `Projects/Project Map.md` when that is the unique shortest suffix. Drop the alias after `|` and heading or block anchors such as `#Heading` or `#^block` when resolving the node, but keep them as edge metadata if you want section-level impact later.

With edges indexed on both endpoints, impact analysis and graph audits become simple SQL:

```sql
-- Hubs ranked by in-degree (how many notes link here?)
SELECT n.path, COUNT(*) AS backlinks
FROM edges e
JOIN nodes n ON n.id = e.dst_id
GROUP BY n.id
ORDER BY backlinks DESC
LIMIT 20;

-- Broken links that need fixing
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

For a five-hundred-note vault, these queries return in milliseconds. Reverse edges also power **1-hop backlink lists** and **2-hop impact analysis** before you rename or rewrite a note. A periodic full-vault audit catches orphans, broken links, dead ends, duplicate titles, and hub concentration before they rot the vault.

### Index hygiene: cleanup and incremental embedding

Incremental search and embedding indexes accumulate **orphaned chunks** as notes are renamed, split, merged, or deleted. A chunk whose source path no longer exists still matches queries, dilutes retrieval precision, and consumes reranker slots with stale claims. A rename can silently leave both an old chunk and a new chunk with near-duplicate embeddings.

Keep retrieval precise with a two-step maintenance loop:

- **Periodic `cleanup`** removes chunks whose source file is missing or whose stored hash or `mtime` no longer matches. Run it after bulk renames, folder moves, or large edits.
- **Incremental `embed`** processes only added or modified notes, rather than re-embedding the whole vault. Run it after cleanup so new chunks match the current tree.

Use the same embedding model and version for indexing and querying. If you upgrade models, re-embed the entire corpus; mixing vector spaces silently degrades every similarity score. Prune stale rows from the graph index on the same schedule so deleted notes do not linger as broken edges.

---

## 5. Putting it all together: the decision matrix

Every layer has a sweet spot and a blind spot. Use the matrix below to choose the smallest set of tools that covers your questions, and resist adding an index that duplicates another layer.

### The tool decision matrix

| Tool | Best for | RAM cost | Token savings | Blind spot | When to skip it |
|---|---|---|---|---|---|
| **Native `rg` / `grep`** | Exact symbols, error codes, and identifiers; small to medium repositories with zero setup | About 0 MB idle | High for exact hits; poor when wording differs | No semantic match, no graph, no cross-session recall | Skip adding any index while `rg` already answers your query in under a second |
| **Hybrid search (BM25 + vectors)** | "Where is concept X discussed?" across mixed prose, docs, and code | Hundreds of MB for a local embedding model, or near zero with a remote API | High: returns 5 to 15 ranked chunks instead of reading files | Cannot count backlinks, trace callers, or recall past sessions; index goes stale | Skip on tiny corpora when keyword search works; drop the vector half if RAM or GPU is tight |
| **Incremental semantic code indexer (CocoIndex)** | Massive repositories of hundreds of thousands of lines, conceptual cross-language code search, continuously changing trees | High: Rust pipeline plus local embedding model, or cloud API calls | High on huge codebases; avoids reading whole files | Does not guarantee exact call graphs or every definition; needs cleanup | Skip on small repos or memory-constrained hosts already running another embedding model |
| **Lightweight AST `repo-map`** | Fast architecture overview, signatures, import and call edges, churn-ranked hotspots | About 0 MB idle; parsed on demand | Very high: about 2,500 tokens replace dozens of file reads | Shallow map can point to wrappers; misses dynamic dispatch and generated code | Skip if you already have a maintained modern IDE or LSP graph, or the codebase is a single script |
| **Vault wikilink graph** | Backlinks, impact analysis, hubs, orphans, broken links, shortest paths in Markdown vaults | Low: SQLite file of a few MB | Very high: exact lists instead of grepping or embedding every note | Knows only explicit wikilinks; ignores semantic similarity and unlinked mentions | Skip for small personal note folders with almost no links |
| **Persistent memory (Engram)** | Cross-session decisions, root causes, gotchas, and file maps | About 15 to 20 MB RSS; local SQLite and FTS5 | Very high: 10x or more with progressive disclosure versus replaying transcripts | Only recalls what you saved; lexical BM25 misses pure paraphrases; rots if never updated | Skip for one-off tasks, throwaway sessions, or when policy forbids persistent storage |

### Worked example: one bug, two sessions, 500 notes

> [!example] Multi-session debugging and documentation update across a codebase and a 500-note vault
> **Session 1 — reproduce and locate the bug.** A report says an API endpoint serves stale cached configuration after a config reload. You do not know the symbol names yet.
> 1. **Persistent memory fires first.** `mem_search "stale config cache reload"` returns two compact observation IDs from a previous session: one root-cause note about a watcher debounce and one decision note about cache invalidation keys. `mem_timeline` shows a related gotcha saved the next day, and `mem_get_observation` fetches only those two records. Cost: about 2,000 tokens instead of replaying old transcripts.
> 2. **AST repo-map fires next.** The map places config loading near the top by churn and shows call edges from `src/config/reload.ts` and `src/api/handler.ts`. Seeing that `requireCacheKey` is a re-exported facade in `src/config/index.ts`, the agent follows the resolved line range to the real implementation in `src/config/reload.ts`, then reads that file before editing.
> 3. **Hybrid search fills in prose context.** The error string appears in a runbook note and a test file. BM25 matches the exact message, dense retrieval finds a design note that uses different wording for "cache invalidation," and reranking keeps the top four chunks. The agent now has tests, design intent, and structure in one place.
> 4. **Working context window holds the minimum.** Layer 4 receives two memory records, the relevant repo-map slice, and four retrieved chunks. The agent patches the real `requireCacheKey` implementation, runs the targeted test, and confirms green output.
> 5. **Write back the lesson.** `mem_save` records the root cause, the fixed line range, the test location, and the reminder that `src/config/index.ts` is a facade. The memory takes about 200 tokens and prevents the same investigation next month.
>
> **Session 2 — update the architecture note.** A week later, you change the invalidation strategy and must update the vault.
> 1. **Vault wikilink graph fires first.** Reverse-edge queries show the architecture note is linked from 14 notes; a two-hop query surfaces two hub notes that reference it indirectly. You now have an exact impact list before renaming anything.
> 2. **Hybrid search finds unlinked mentions.** Semantic search catches three notes that discuss the old strategy without wikilinking it, so you can refresh them too.
> 3. **Graph audit catches link rot.** The periodic audit reports two broken links and highlights the architecture note as a top hub by in-degree, confirming that a short summary near the top is worth keeping.
> 4. **Index hygiene closes the loop.** The note rename leaves an orphaned chunk behind; `cleanup` removes it, incremental `embed` re-indexes only the changed notes, and the graph index prunes the deleted path. The next search returns the new wording without ghost hits.

---

## Key takeaways

- Four layers answer four different questions: hybrid search finds *where* a concept lives, graph indexes answer *what depends on what and what breaks*, persistent memory recalls *what you already decided*, and the context window receives only the minimal slices.
- SQLite WAL mode plus FTS5 gives you a single-file persistent memory store at roughly 15–20 MB RSS, with BM25 ranking and no embedding server, GPU, or vector cache.
- Progressive disclosure — `mem_search`, then `mem_timeline`, then `mem_get_observation` — cuts memory context by about 10x compared with replaying full past sessions.
- Save decisions, root causes, gotchas, and file maps; never save secrets, raw logs, or transient typos, and update stale records before they contradict current code.
- A minimal MCP tool profile such as `--tools=core` (6 tools) beats the default 27-tool `all` profile for prompt cost and selection reliability, and project scoping keeps results from cross-contaminating repositories.
- An AST repo-map compresses a repository into roughly 2,000–3,000 tokens with about 0 MB idle RAM; CocoIndex is the right upgrade only for huge repos with spare RAM or a remote embedding budget.
- Watch for the wrapper trap: include line ranges and import or re-export edges in the map and always read the real implementation before editing.
- Hybrid search cannot answer graph questions. Use a zero-dependency SQLite wikilink graph for backlinks, impact analysis, orphans, broken links, and shortest paths, and run cleanup plus incremental embed after renames or deletions.

---

## Test yourself

1. **Your 500-note vault renames an architecture note and you need every affected note. Which layer finds them, and how?**
   ✅ **Answer:** The vault wikilink graph answers with reverse edges (`edges` where `dst_id` matches the note) plus a two-hop SQLite recursive CTE; hybrid search then catches unlinked semantic mentions, and the periodic audit verifies no broken links remain.

2. **You work on a memory-constrained laptop that already runs a local embedding model for documentation search, and your repository is 12,000 lines. Should you add CocoIndex?**
   ✅ **Answer:** No. Add a lightweight AST repo-map for structure at roughly 0 MB idle RAM, and keep `rg` for exact symbols; CocoIndex becomes worthwhile when the repo grows into the hundreds of thousands of lines and you have embedding capacity or a remote API.

3. **Why is replaying the last ten session transcripts into the prompt worse than using Engram's three-step funnel?**
   ✅ **Answer:** Ten full transcripts might cost 20,000 tokens, while `mem_search` previews, a narrow `mem_timeline`, and one or two `mem_get_observation` records total around 2,500 tokens — roughly 10x smaller and focused on the relevant decisions.

4. **An FTS5 memory search misses a query because you saved the note using different wording. What is the limitation and the practical fix?**
   ✅ **Answer:** FTS5 is lexical BM25 only, so pure synonyms score zero. Save searchable titles with canonical keywords and tags, use prefix matches where useful, and combine memory search with a vector-based hybrid search for conceptual recall.

5. **Your incremental embedding index returns hits from notes you deleted last week. What happened, and what two-step maintenance fixes it?**
   ✅ **Answer:** Deleted or renamed notes left orphaned chunks in the vector index. Run periodic `cleanup` to delete chunks whose source path or hash is gone, then incremental `embed` to index only modified notes, and keep the embedding model version identical between index and query.

6. **You ask "which files call `parseInvoice`?" and hybrid search returns plausible but incomplete files. Why does it fail, and which layer should you use?**
   ✅ **Answer:** Hybrid search ranks text similarity and has no exact edge semantics, especially across re-exports and wrappers. Use the AST repo-map call graph or `rg "parseInvoice\("` to enumerate callers, then read each real implementation before changing anything.

---

You now have the full external-brain toolkit. Return to the [[AI/Agents/Agents|AI Agents Hub]] to connect these layers to the runtime loop and context engineering patterns, and revisit [[AI/RAG/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|Hybrid Retrieval & Reranking]] for the BM25, vector fusion, and cross-encoder reranking pipeline behind Layer 1.