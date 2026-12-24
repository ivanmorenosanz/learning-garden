---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "MemGPT: Towards LLMs as Operating Systems (Packer et al., 2023)"
  - "Cognitive Architectures for Language Agents (Sumers et al., 2023)"
  - "MemoryBank: Enhancing Large Language Models with Long-Term Memory (Zhong et al., 2023)"
  - "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al., 2020)"
  - "Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs (Malkov & Yashunin, 2016)"
  - "SQLite FTS5 Extension documentation"
  - "Aider — Repository Map with Tree-sitter documentation"
  - "Engram — Persistent Memory for AI Coding Agents documentation"
  - "Grootendorst & Alammar (2025/2026), An Illustrated Guide to AI Agents, O'Reilly Media"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 Context Engineering]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]]"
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
updated: 2026-12-24
---

# 03 — Persistent Memory and Repo Maps

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Theme: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents#Theme 2 — Persistent memory and the MCP protocol|Theme 2 — Persistent memory and the MCP protocol]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 — Context Engineering]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 — MCP]]

> [!abstract] Abstract
> Persistent memory for a coding agent is not a single database but four complementary layers: hybrid text-semantic search, a structural graph or AST map, episodic memory of prior decisions, and the small working context that receives only retrieved slices. Language-agent architectures separate working, episodic, and semantic memory and must page information into a finite window rather than replaying transcripts [1][2][3], while retrieval research shows that lexical BM25, dense embeddings, and hybrid fusion retrieve different kinds of evidence [4][5]. A local SQLite database in WAL mode with an FTS5 inverted index gives durable episodic recall in roughly 15 to 20 MB of RSS without a GPU, and an on-demand Tree-sitter repo map compresses a repository into a few thousand tokens at near-zero idle RAM. This chapter defines each layer, gives runnable SQL and Python, and works through two sessions — a stale-configuration bug fix and an architecture-note rename — to show which layer answers which question.

**In one sentence:** An agent's external brain is four complementary layers — hybrid search, a structural graph index, episodic persistent memory, and the live context window — and each layer answers a question the others cannot.

**If you remember only one thing:** Match the question to the layer — similarity search for "where is X discussed", a graph or AST map for "what depends on what", episodic memory for "what did we decide last time", and the working window for only the retrieved slices.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]] for the complete schema, maintenance rules, and decision matrix.
- [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 — Context Engineering]] for context budgets and retrieval selection.
- Basic SQL and familiarity with Markdown wikilinks or ASTs.

> [!info] New to persistent agent memory?
> Imagine a detective's office. A filing cabinet holds old case summaries (episodic memory), a wall map shows how the streets connect so you can trace which alleys lead where (structural map), an index of news clippings finds where a topic was discussed (hybrid search), and the detective's desk holds only the few papers needed for today's decision (working context). Trying to pin every clipping to the wall doesn't make the detective smarter; the office works because each tool answers a different question.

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

*Figure 1: The four-layer external memory architecture. Hybrid search, structural graphs, and episodic memory feed a small working context instead of competing to replace it [1][2][3].*

## 1. Four layers, four different questions

Do not force one index to answer every query. Layer 1 is hybrid text and semantic search, Layer 2 is a structural graph or AST map, Layer 3 is episodic persistent memory, and Layer 4 is the small working context window that receives only retrieved slices.

> [!note] Formal definition — Memory stack
> Let the external store be $E = (H, G, M)$ where $H$ is the hybrid index over text chunks, $G = (V, E_g)$ is the structural graph of symbols or notes with nodes $V$ and directed edges $E_g$, and $M$ is the episodic observation store. The working context at step $t$, $W_t$, is assembled from a bounded retrieval operator:
> $$W_t = W_{\text{fixed}} \oplus \text{Retrieve}_H(q_t) \oplus \text{Subgraph}_G(v_t) \oplus \text{Fetch}_M(id_t)$$
> where $\oplus$ denotes concatenation and the right-hand slices are selected to keep $|W_t| \le B$ for window budget $B$.

- $H$: lexical and/or vector index over text chunks.
- $G$: AST call graph or wikilink graph with typed edges.
- $M$: episodic observations with stable IDs and timestamps.
- $W_{\text{fixed}}$: system prompt and rules, kept small and stable.
- $B$: context budget in tokens.

## 2. Episodic memory: SQLite WAL plus FTS5

Equip an MCP server backed by a local SQLite database. WAL mode lets one writer append to a `-wal` file while readers see a consistent snapshot; FTS5 builds an inverted index with BM25 ranking and runs in roughly 15 to 20 MB of RSS without an embedding model or GPU [3].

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

> [!question]- Think first: Why does `ORDER BY bm25(observations_fts)` ascending return the best matches, and what happens if you sort descending?
> **Solution:** SQLite's `bm25()` returns a negative score whose magnitude measures how much better the row matches than an average document, so the best match is the most negative number and ascending order ranks it first. Sorting descending would surface the least relevant rows. This is a classic FTS5 trap when copying snippets from web tutorials.

## 3. Progressive disclosure and scope

Never replay full transcripts. Search compact IDs and previews first, expand the chronological timeline around a promising ID, then fetch only the one or two full records needed.

> [!note] Formal definition — Progressive-disclosure token saving
> If replaying $S$ sessions costs $S \cdot L$ tokens and progressive disclosure costs $c \cdot r + L_{\text{tl}} + f \cdot L$, the compression ratio is
> $$R = \frac{S \cdot L}{c \cdot r + L_{\text{tl}} + f \cdot L}$$
> where $c$ results are returned as previews of length $r$ tokens, one timeline costs $L_{\text{tl}}$, and $f$ full records are fetched.

- $S$: number of candidate prior sessions.
- $L$: average full-session token length.
- $c$: number of search previews; $r$: preview tokens per result.
- $L_{\text{tl}}$: timeline expansion cost; $f$: full records fetched.

**Worked example.** Replaying ten old 2,000-token sessions costs $10 \times 2{,}000 = 20{,}000$ tokens. A ten-result search at about 150 tokens each ($1{,}500$), one timeline at about 500 tokens, and two fetched records at about 250 tokens each ($500$) totals near $2{,}500$ tokens, roughly $20{,}000 / 2{,}500 = 8\times$ smaller (described in the source material as roughly 10x). The exact ratio depends on how much the previews compress and how many records survive filtering.

Use a minimal tool profile such as `--tools=core` (six tools) instead of the default 27-tool profile, and always pass a project scope so an auth query does not surface another repository's decisions. Save durable decisions, root causes, gotchas, and file maps; never save secrets, raw stack traces, or disposable output; update stale records before they contradict current code.

> [!question]- Think first: Why does the search-then-timeline-then-fetch funnel beat loading an always-current summary file?
> **Solution:** Summaries lose exact identifiers and rejected hypotheses and go stale, while progressive disclosure pays only for the relevant records and can show chronological neighbors of a decision. The full comparison is in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]].

## 4. AST repo-maps and the wrapper trap

A repo-map parses files with Tree-sitter or a language `ast` module, extracts classes, signatures, imports, calls, and line ranges, then ranks symbols by graph centrality and git churn. It compresses a repository into roughly 2,000 to 3,000 tokens with about 0 MB idle RAM because parsing happens on demand.

The common failure is a thin facade: a map lists `requireSession` only at `src/auth/index.ts` when the real implementation lives in `src/auth/session.ts`. Include edge types (`imports`, `reexports`, `calls`) and line ranges, resolve re-exports where possible, and require the agent to read the actual implementation before editing.

**Bad:** A map line `requireSession → src/auth/index.ts:12` with no edge type and no note that line 12 is `export { requireSession } from "./session"`.

**Good:** `requireSession → src/auth/session.ts:48 (reexported by src/auth/index.ts:12)` so the agent follows the resolved implementation before editing.

| Dimension | Lightweight AST repo-map | Incremental semantic code indexer |
|---|---|---|
| Output | Signatures, imports, calls, ranked map | Vector search over code and docs chunks |
| RAM | About 0 MB idle | Hundreds of MB to several GB, or remote API |
| Best repo size | Small to medium, or any repo when RAM is tight | Very large repositories changing continuously |
| Main strength | Fast exact structure in one compact block | Conceptual search across differing names |

*Table 1: AST repo-map versus incremental semantic code indexer. Prefer the AST map when RAM is tight or exact structure matters; add a semantic indexer only for very large, rapidly changing repositories [5].*

## 5. Wikilink graphs for impact analysis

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

> [!question]- Think first: You ask "which files call `parseInvoice`?" and hybrid search returns plausible but incomplete files. Why does it fail and which layer should you use?
> **Solution:** Hybrid search ranks text similarity without exact edge semantics, especially across re-exports and wrappers. Use the AST repo-map call graph or `rg "parseInvoice\\("` to enumerate callers, then read each real implementation before editing.

## 6. Worked example — one bug, two sessions, 500 notes

**Session 1 — reproduce and locate a stale configuration bug.** Persistent memory fires first: search returns two compact observation IDs, a timeline adds a related gotcha, and fetching only those two records costs about 2,000 tokens. The AST repo-map places config loading near the top, shows call edges from `src/config/reload.ts` and `src/api/handler.ts`, and reveals that `requireCacheKey` is a re-exported facade in `src/config/index.ts`; the agent follows the resolved line range to the real implementation and reads it before editing. Hybrid search finds an exact error string in a runbook and test plus a differently worded design note, then reranks to the top four chunks. The working window holds only those slices, the agent patches the real implementation and runs the targeted test, and `mem_save` records the root cause, fixed line range, test location, and facade reminder in about 200 tokens.

**Session 2 — update the architecture note a week later.** The vault wikilink graph fires first: reverse-edge queries show the architecture note is linked from 14 notes, and a two-hop query adds two hub notes that reference it indirectly, producing an exact impact list before renaming. Hybrid search catches three notes discussing the old strategy without wikilinks. A graph audit catches two broken links and confirms the architecture note is a top hub, so a short summary near the top is worth keeping. The rename leaves an orphaned chunk; cleanup removes it, incremental embed re-indexes only changed notes, and the graph prunes the deleted path.

> [!warning] Technical rigor note — Tool versions and footprint figures
> Engram's six-tool `core` profile and 27-tool default profile, along with the 15 to 20 MB RSS and about 0 MB idle repo-map figures, are snapshot values from the source documentation. Validate current tool counts and measure RSS on your own host before relying on them in capacity planning, and keep FTS5 query escaping in mind: unescaped double quotes can cause syntax errors.

## 7. Practical application — minimal FTS5 memory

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

## Key takeaways

- External memory has four layers: hybrid search for "where is X discussed", a structural graph for "what depends on what", episodic memory for "what did we decide", and a bounded working window.
- SQLite in WAL mode plus FTS5 gives durable episodic memory with BM25 ranking in roughly 15 to 20 MB RSS and no embedding model [3].
- `bm25()` returns negative scores; ascending order ranks best matches first, and FTS5 is lexical so canonical keywords and optional hybrid vectors matter.
- Progressive disclosure (search previews, timeline, then fetch one or two records) cuts replay cost by roughly an order of magnitude [1].
- An AST repo-map compresses structural context to 2,000–3,000 tokens at near-zero idle RAM, but must resolve re-exports to avoid the thin-facade trap.
- Wikilink graphs answer reverse-edge, hub, orphan, broken-link, and impact questions that similarity search cannot.
- Run cleanup and incremental embedding after renames, keep one embedding model version per index, and never save secrets in memory.

## Chapter exam

Pass bar: answer **6 of 8** correctly without peeking, then log your result in [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00_Study_Plan]].

### Question 1

Your 500-note vault renames an architecture note. Which layer finds every affected note and how?

> [!success]- Show solution
> **Answer:** The wikilink graph uses reverse edges where `dst_id` matches the note plus a two-hop recursive SQLite query; hybrid search then catches unlinked semantic mentions, and a periodic audit verifies broken links are gone.
>
> **Why:** Graph edges compute exact degree and reachability, while search covers conceptual but unlinked mentions.

### Question 2

You work on a memory-constrained laptop already running a local embedding model, and your repository is 12,000 lines. Should you add an incremental semantic code indexer?

> [!success]- Show solution
> **Answer:** No. Add a lightweight AST repo-map for structure at about 0 MB idle RAM and keep ripgrep for exact symbols; the semantic indexer becomes worthwhile for very large, continuously changing repositories with spare embedding capacity or a remote API.
>
> **Why:** Match the index to repository scale and host RAM; a second embedding pipeline adds memory pressure without proportional benefit on small repositories.

### Question 3

Why is replaying ten session transcripts worse than a search, timeline, and fetch funnel?

> [!success]- Show solution
> **Answer:** Ten full transcripts can cost around 20,000 tokens, while previews, one timeline, and one or two full records total near 2,500 tokens and focus on the relevant decisions.
>
> **Why:** Progressive disclosure pays for relevance judgments in small increments and only fetches full bodies after an ID survives filtering.

### Question 4

An FTS5 memory search misses a query because the note used different wording. What is the limitation and practical fix?

> [!success]- Show solution
> **Answer:** FTS5 is lexical BM25 only, so pure synonyms score zero. Save searchable titles with canonical keywords and tags, use prefix matching where useful, and combine memory search with vector hybrid search for conceptual recall.
>
> **Why:** FTS5 finds what was written; retrieval quality depends on indexing vocabulary and hybrid coverage.

### Question 5

An incremental embedding index returns hits from notes deleted last week. What happened and what two-step maintenance fixes it?

> [!success]- Show solution
> **Answer:** Deleted or renamed notes left orphaned chunks in the index. Run periodic cleanup to remove chunks whose source path or hash is missing, then incremental embed to index only modified notes, keeping the same embedding model version between index and query.
>
> **Why:** Renames, splits, and merges accumulate stale chunks that dilute precision and consume reranker slots.

### Question 6

A repo-map lists `requireSession` at `src/auth/index.ts` but the actual function body lives in `src/auth/session.ts`. What failure is this, and how do you fix the map generator?

> [!success]- Show solution
> **Answer:** It is the thin-facade trap caused by re-exports. Include edge types (`imports`, `reexports`, `calls`) and line ranges, resolve re-exports to the defining file when possible, and require the agent to read the implementation before editing.
>
> **Why:** A signature at a barrel file misleads the agent into editing the facade rather than the implementation.

### Question 7

In an FTS5 query, why is `ORDER BY bm25(observations_fts)` descending a bug, and what is the corrected clause?

> [!success]- Show solution
> **Answer:** `bm25()` returns negative relevance scores, so the best match is the most negative value and must be sorted ascending. The corrected clause is `ORDER BY bm25(observations_fts) ASC`.
>
> **Why:** Ranking direction follows the sign convention of the scoring function; reversing it returns the least relevant rows first.

### Question 8

You save an observation containing a customer's API key and a raw stack trace. What is wrong, and what should be stored instead?

> [!success]- Show solution
> **Answer:** Never store secrets or raw logs in episodic memory. Record a durable, sanitized summary of the root cause, the affected files or line ranges, and the verification step — no credentials and no raw stack traces.
>
> **Why:** Memory is retrieved into model context repeatedly; secrets there can leak into transcripts and are durable beyond the session.

## References

[1] Charles Packer, Sarah Wooders, Kevin Lin et al. (2023). *MemGPT: Towards LLMs as Operating Systems.* arXiv:2310.08560. https://arxiv.org/abs/2310.08560 — Treats the context window as pageable main memory over external storage, motivating search-and-fetch over full replay.

[2] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Formalizes working, episodic, and semantic memory stores in language agents.

[3] Wanjun Zhong, Lianghong Guo, Qiqi Gao et al. (2023). *MemoryBank: Enhancing Large Language Models with Long-Term Memory.* arXiv:2305.10250. https://arxiv.org/abs/2305.10250 — Long-term memory store with forgetting and reinforcement mechanisms for LLMs.

[4] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — Pairs a generator with a non-parametric retriever over external documents.

[5] Yu. A. Malkov, D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs.* arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — Describes the HNSW multi-layer graph index for approximate nearest-neighbor search.

[6] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Companion book covering agent memory architectures and tool-based retrieval.

**Next chapter:** Once the agent can recall exact memories and repository structure, move to [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 — MCP]] to expose those capabilities and live systems through a standard protocol.
