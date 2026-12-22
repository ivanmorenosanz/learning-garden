---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Engram — Persistent Memory for AI Coding Agents documentation"
  - "SQLite FTS5 Extension documentation"
  - "Aider — Repository Map with Tree-sitter documentation"
  - "CocoIndex — Incremental Data Transformation Framework documentation"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]]"
tags:
  - ai
  - ai-engineering
  - agents
  - memory
  - sqlite
  - fts5
  - repo-map
  - graph-index
  - course
created: 2026-12-22
updated: 2026-12-22
---

# 03 Persistent Memory and Repo Maps

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 Context Engineering]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]]

**In one sentence:** An agent's external brain is four complementary layers — hybrid search, a structural graph index, episodic persistent memory, and the live context window — and each layer answers a question the others cannot.

## Chapter objective

By the end of this chapter you will be able to:

- Match a question to the right layer of an agent's external memory stack.
- Design an episodic memory store with SQLite WAL mode, FTS5, progressive disclosure, project scope, and lean tool profiles.
- Build or audit a structural map that avoids the thin-wrapper trap and choose between an AST repo-map and a semantic code indexer.
- Run wikilink graph queries for backlinks, impact analysis, orphans, and broken links, and keep indexes clean after renames.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]] for the complete schema, maintenance rules, and decision matrix.
- [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 Context Engineering]] for context budgets and retrieval selection.
- Basic SQL and familiarity with Markdown wikilinks or ASTs.

## Guided walkthrough

### Four layers, four different questions

Do not force one index to answer every query. Layer 1 is hybrid text and semantic search, Layer 2 is a structural graph or AST map, Layer 3 is episodic persistent memory, and Layer 4 is the small working context window that receives only retrieved slices.

```mermaid
flowchart LR
    Q["Agent task"] --> H["1 Hybrid search<br/>Where is concept X discussed?"]
    Q --> G["2 Structural graph<br/>What depends on what?"]
    Q --> M["3 Episodic memory<br/>What did we decide last time?"]
    H --> W["4 Working context window"]
    G --> W
    M --> W
    W --> R["Reasoning, tool calls, edits"]
```

### Episodic memory: SQLite WAL plus FTS5

Equip an MCP server backed by a local SQLite database. WAL mode lets one writer append to a `-wal` file while readers see a consistent snapshot; FTS5 builds an inverted index with BM25 ranking and runs in roughly 15 to 20 MB of RSS without an embedding model or GPU.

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

`bm25()` returns negative scores, so ascending order puts the best matches first. FTS5 is lexical: save searchable claim titles with canonical keywords and tags, and combine with vector search if pure paraphrases matter.

### Progressive disclosure and scope

Never replay full transcripts. Search compact IDs and previews first, expand the chronological timeline around a promising ID, then fetch only the one or two full records needed. Replaying ten old 2,000-token sessions costs about 20,000 tokens; a ten-result search, one timeline, and two fetched records total near 2,500 tokens, roughly 10x smaller.

Use a minimal tool profile such as `--tools=core` (six tools) instead of the default 27-tool profile, and always pass a project scope so an auth query does not surface another repository's decisions. Save durable decisions, root causes, gotchas, and file maps; never save secrets, raw stack traces, or disposable output; update stale records before they contradict current code.

> [!question]- Think first: Why does the search-then-timeline-then-fetch funnel beat loading an always-current summary file?
> Summaries lose exact identifiers and rejected hypotheses and go stale, while progressive disclosure pays only for the relevant records and can show chronological neighbors of a decision. The full comparison is in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]].

### AST repo-maps and the wrapper trap

A repo-map parses files with Tree-sitter or a language `ast` module, extracts classes, signatures, imports, calls, and line ranges, then ranks symbols by graph centrality and git churn. It compresses a repository into roughly 2,000 to 3,000 tokens with about 0 MB idle RAM because parsing happens on demand.

The common failure is a thin facade: a map lists `requireSession` only at `src/auth/index.ts` when the real implementation lives in `src/auth/session.ts`. Include edge types (`imports`, `reexports`, `calls`) and line ranges, resolve re-exports where possible, and require the agent to read the actual implementation before editing.

| Dimension | Lightweight AST repo-map | Incremental semantic code indexer |
|---|---|---|
| Output | Signatures, imports, calls, ranked map | Vector search over code and docs chunks |
| RAM | About 0 MB idle | Hundreds of MB to several GB, or remote API |
| Best repo size | Small to medium, or any repo when RAM is tight | Very large repositories changing continuously |
| Main strength | Fast exact structure in one compact block | Conceptual search across differing names |

### Wikilink graphs for impact analysis

Hybrid search cannot count reverse edges or find shortest paths. A zero-dependency SQLite graph needs four tables: `nodes`, `edges`, `tags`, and `attachments`. Strip fenced code blocks and inline code before scanning, resolve targets with shortest-path suffix matching, and keep line numbers so impact analysis stays precise.

```sql
-- Hubs by in-degree
SELECT n.path, COUNT(*) AS backlinks
FROM edges e JOIN nodes n ON n.id = e.dst_id
GROUP BY n.id ORDER BY backlinks DESC LIMIT 20;

-- Orphans
SELECT n.path FROM nodes n
WHERE NOT EXISTS (SELECT 1 FROM edges e WHERE e.dst_id = n.id);
```

After bulk renames or deletions, run periodic cleanup to remove chunks whose source path or hash is gone, then incremental embed for only changed notes. Never mix embedding model versions between index and query.

### Worked example: one bug, two sessions, 500 notes

**Session 1 — reproduce and locate a stale configuration bug.** Persistent memory fires first: search returns two compact observation IDs, a timeline adds a related gotcha, and fetching only those two records costs about 2,000 tokens. The AST repo-map places config loading near the top, shows call edges from `src/config/reload.ts` and `src/api/handler.ts`, and reveals that `requireCacheKey` is a re-exported facade in `src/config/index.ts`; the agent follows the resolved line range to the real implementation and reads it before editing. Hybrid search finds an exact error string in a runbook and test plus a differently worded design note, then reranks to the top four chunks. The working window holds only those slices, the agent patches the real implementation and runs the targeted test, and `mem_save` records the root cause, fixed line range, test location, and facade reminder in about 200 tokens.

**Session 2 — update the architecture note a week later.** The vault wikilink graph fires first: reverse-edge queries show the architecture note is linked from 14 notes, and a two-hop query adds two hub notes that reference it indirectly, producing an exact impact list before renaming. Hybrid search catches three notes discussing the old strategy without wikilinks. A graph audit catches two broken links and confirms the architecture note is a top hub, so a short summary near the top is worth keeping. The rename leaves an orphaned chunk; cleanup removes it, incremental embed re-indexes only changed notes, and the graph prunes the deleted path.

## Practical application

Build a minimal SQLite FTS5 memory table and test progressive disclosure locally.

```bash
python3 - <<'PY'
import sqlite3
db = sqlite3.connect("memory.db")
db.executescript("""
CREATE TABLE IF NOT EXISTS observations(id INTEGER PRIMARY KEY, title TEXT, body TEXT);
CREATE VIRTUAL TABLE IF NOT EXISTS observations_fts USING fts5(title, body, content='observations', content_rowid='id');
INSERT INTO observations(title, body) VALUES ('Fix stale config cache after reload', 'Watcher debounce was 500 ms; fix in src/config/reload.ts');
INSERT INTO observations_fts(rowid, title, body) VALUES (1, 'Fix stale config cache after reload', 'Watcher debounce was 500 ms; fix in src/config/reload.ts');
""")
rows = db.execute("SELECT id, title, snippet(observations_fts, 1, '[', ']', '...', 8), bm25(observations_fts) FROM observations_fts WHERE observations_fts MATCH 'cache AND invalidat*' ORDER BY 4").fetchall()
print(rows)
PY
```

A correct result is a ranked preview with bracketed match terms and no full body dumped into output. If a synonym query returns nothing, that is the expected lexical limitation; add canonical keywords at save time or pair with a vector index.

## Active recall

**Question 1:** Your 500-note vault renames an architecture note. Which layer finds every affected note and how?

> [!info]- Solution
> **Answer:** The wikilink graph uses reverse edges where `dst_id` matches the note plus a two-hop recursive SQLite query; hybrid search then catches unlinked semantic mentions, and a periodic audit verifies broken links are gone.
>
> **Why:** Graph edges compute exact degree and reachability, while search covers conceptual but unlinked mentions.

**Question 2:** You work on a memory-constrained laptop already running a local embedding model, and your repository is 12,000 lines. Should you add an incremental semantic code indexer?

> [!info]- Solution
> **Answer:** No. Add a lightweight AST repo-map for structure at about 0 MB idle RAM and keep ripgrep for exact symbols; the semantic indexer becomes worthwhile for very large, continuously changing repositories with spare embedding capacity or a remote API.
>
> **Why:** Match the index to repository scale and host RAM; a second embedding pipeline adds memory pressure without proportional benefit on small repositories.

**Question 3:** Why is replaying ten session transcripts worse than a search, timeline, and fetch funnel?

> [!info]- Solution
> **Answer:** Ten full transcripts can cost around 20,000 tokens, while previews, one timeline, and one or two full records total near 2,500 tokens and focus on the relevant decisions.
>
> **Why:** Progressive disclosure pays for relevance judgments in small increments and only fetches full bodies after an ID survives filtering.

**Question 4:** An FTS5 memory search misses a query because the note used different wording. What is the limitation and practical fix?

> [!info]- Solution
> **Answer:** FTS5 is lexical BM25 only, so pure synonyms score zero. Save searchable titles with canonical keywords and tags, use prefix matching where useful, and combine memory search with vector hybrid search for conceptual recall.
>
> **Why:** FTS5 finds what was written; retrieval quality depends on indexing vocabulary and hybrid coverage.

**Question 5:** An incremental embedding index returns hits from notes deleted last week. What happened and what two-step maintenance fixes it?

> [!info]- Solution
> **Answer:** Deleted or renamed notes left orphaned chunks in the index. Run periodic cleanup to remove chunks whose source path or hash is missing, then incremental embed to index only modified notes, keeping the same embedding model version between index and query.
>
> **Why:** Renames, splits, and merges accumulate stale chunks that dilute precision and consume reranker slots.

**Question 6:** You ask "which files call `parseInvoice`?" and hybrid search returns plausible but incomplete files. Why does it fail and which layer should you use?

> [!info]- Solution
> **Answer:** Hybrid search ranks text similarity without exact edge semantics, especially across re-exports and wrappers. Use the AST repo-map call graph or `rg "parseInvoice\\("` to enumerate callers, then read each real implementation before editing.
>
> **Why:** Exact dependency and caller queries are graph problems, not similarity problems.

## Further investigation

- Canonical deep dive: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]].
- Next chapter: [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]].
- Related retrieval background: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]].

## Technical rigor note

> [!warning] Technical rigor note — Tool versions and footprint figures
> Engram's six-tool `core` profile and 27-tool default profile, along with the 15 to 20 MB RSS and about 0 MB idle repo-map figures, are snapshot values from the source documentation. Validate current tool counts and measure RSS on your own host before relying on them in capacity planning, and keep FTS5 query escaping in mind: unescaped double quotes can cause syntax errors.
