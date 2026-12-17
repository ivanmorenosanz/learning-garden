---
tags: [ai, agents, context-engineering, tokens, mcp, memory, learning]
created: 2026-12-17
updated: 2026-12-17
source:
  - "Anthropic Engineering — Effective Context Engineering for AI Agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents"
  - "Anthropic Engineering — Building Effective Agents — https://www.anthropic.com/engineering/building-effective-agents"
  - "Model Context Protocol Specification — https://modelcontextprotocol.io/"
---

# Context Engineering and Token Economics

> Up: [[AI/AI|AI Engineering Hub]] · Track: [[AI/Agents/Agents|AI Agents]] · Prev: [[AI/Agents/Agentic SDLC|Agentic SDLC]] · Next: [[AI/Agents/Persistent Memory, Graph Indexes, and Repo-Maps|Persistent Memory, Graph Indexes, and Repo-Maps]]

**In one sentence:** Context engineering is the discipline of deciding what enters the model's context window, what stays out, and what gets retrieved on demand so every turn is cheaper, sharper, and focused on the task.

> [!important] If you remember only one thing:
> An LLM has no memory between turns; it only sees the text snapshot your runtime sends with the current request. Treat that snapshot as a finite, expensive attention budget: index before you dump, retrieve the smallest relevant slice, and keep stable prefixes cache-friendly.

---

## 1. How an LLM actually reads your session (the stateless loop and KV cache)

A language model is a stateless function: `tokens_in → tokens_out`. It does not remember your last turn, hold open files in a mental scratchpad, or keep an internal to-do list between requests. Everything it knows during a turn is already in the text payload the runtime submits to the model on that turn.

On every turn, the agent runtime rebuilds and resends the full conversation snapshot: the system prompt, every registered tool schema, static memory files such as `AGENTS.md`, all prior user messages, every assistant reply, and every tool result — including full files, `grep` hits, stack traces, and command output. The runtime may append the latest tool result and call the model again, but from the model's point of view that is a brand-new, complete request.

```mermaid
flowchart TB
    subgraph SNAP["One request payload sent to the model"]
        SP["System prompt and policy rules"] --> P["Complete prompt"]
        TS["Schemas for every registered tool"] --> P
        MEM["Static memory files: AGENTS.md, MEMORY.md"] --> P
        HIST["All previous turns and tool outputs"] --> P
        NEW["Newest user message"] --> P
    end
    P --> LLM["Model inference"]
    LLM -->|"Final text"| ANSWER["Answer to user"]
    LLM -->|"Tool request"| RUN["Runtime executes tool"]
    RUN -->|"Tool result appended"| SNAP
```

This design has a direct economic consequence: **context cost grows quadratically with session length**. Each turn adds tokens to the history, and every later turn must pay for all of them again. If a session adds roughly `k` tokens per turn and runs for `N` turns, the total input tokens spent are proportional to `k × N × (N − 1) / 2`, not `k × N`.

Walk through a concrete example. On turn 2, the agent reads one 4,000-token source file. If the session then continues for 20 more turns, that single read is resent on each of those turns: `4,000 × 20 = 80,000` input tokens. Read three files of that size early in a 22-turn session, and those three reads alone account for `240,000` input tokens — before counting tool schemas, grep output, or the agent's own commentary. A 300-file web application explored with ten full-file reads can burn hundreds of thousands of tokens in minutes while answering a question that needed 200 lines.

| What happens | Tokens added to history | Turns resent | Total input tokens |
|---|---|---|---|
| Agent reads one 4,000-token file on turn 2 | 4,000 | 20 | 80,000 |
| Agent reads three such files early in the session | 12,000 | 20 | 240,000 |
| Agent keeps a verbose 10,000-token tool log open | 10,000 | 15 | 150,000 |

Prompt caching softens the price but does not erase the problem. A KV cache lets the provider reuse attention state for an unchanged prefix, billing cached input tokens at a steep discount while avoiding some prefill work.

Cache hits depend on the prefix staying identical: append-only conversation history preserves the cached prefix, while compaction, editing an earlier message, or changing the tool list breaks the cache from the edit point onward, so the tail is re-billed at full price. Even when cached tokens cost a fraction of fresh ones, they still occupy the context window, still count toward rate limits, and can still dilute attention.

Cache-friendly ordering helps — keep the system prompt, tool schemas, and stable rules at the very start, then history, then volatile tool output at the end — but caching is an optimization, not a license to hoard context.

> [!tip] Treat context like a RAM budget
> Every file you read and leave in the transcript is a memory allocation that stays resident until the session ends or compaction removes it. Before adding a 10,000-token dump, ask whether a 400-token summary, a symbol map, or a targeted line range would answer the next decision.

---

## 2. Attention dilution: why more context makes the model worse

Context windows of 200K to 1M tokens create a tempting illusion: if the window is large, just keep filling it. In practice, adding irrelevant text degrades accuracy. Researchers and practitioners call this **context rot**, and it overlaps with the **lost-in-the-middle** effect: models recall facts near the beginning and end of a long prompt more reliably than facts buried in the middle.

Attention is a finite, learned weighting mechanism, not a database lookup. When the window is dense with relevant, cleanly structured evidence, the model can focus on the decisive lines. When the window is 90% logs, duplicate file reads, failed searches, and stale plans, the signal-to-noise ratio collapses. The model starts to miss exact function definitions, quotes a stale version of a file it read 12 turns ago, reopens files it has already seen, and wastes roughly 30% of its tool calls rediscovering facts it already had.

The failure pattern is easy to recognize in agent transcripts:

| Symptom you observe | Underlying cause | Typical symptom cost |
|---|---|---|
| Agent re-reads the same file three times | Earlier read was buried under later noise | Duplicate 5k–10k token reads |
| Agent edits around a function instead of the function | Exact definition lost in the middle of context | Wrong patch, extra review cycles |
| Agent runs `grep` for a term already in context | Low salience of old tool output | 30%+ wasted tool calls |
| Agent follows an outdated plan after a correction | Contradictory stale instructions compete for attention | Looping, incorrect assumptions |
| Answer cites a line that changed two turns ago | No version discipline in context | Confident but stale answer |

The engineering response is not a bigger window. It is **relevance shaping**: keep a compact, current picture of the task, retrieve exact slices when needed, and prune or compress material that no longer influences decisions. A 40-line read of the right function beats an 800-line full-file dump even when both fit comfortably inside the window.

> [!warning] A large context window is not a substitute for retrieval
> A 1M-token window lets you make larger mistakes. It does not guarantee that the model will attend to the one line that matters, and it makes every later turn pay for the noise you left behind.

---

## 3. Why compaction and static memory files are not enough

Most agent runtimes offer two coping mechanisms: **auto-compaction** and **static memory files**. Both help, and neither solves the problem on its own.

Auto-compaction summarizes older turns in place when the context window nears capacity. It preserves the gist — "added caching to the user service, tests still failing" — while dropping the details that often determine the next correct action: exact line numbers, intermediate tool output, the rejected hypothesis and why it failed, which file imports which module, and the precise error message. After compaction, the agent may retry a dead end it already ruled out, reopen a file it already inspected, or patch the wrong layer because the call relationship disappeared. Summaries also drift: each compaction summarizes a summary, like photocopies of a photocopy, so small errors accumulate.

A static 200-line `AGENTS.md` or `MEMORY.md` has a different failure mode: it is **always loaded** and **always stale**. It costs tokens on every turn whether or not the current task touches those rules. Engineers append lines over time — "always use Postgres", "the API base URL is ...", "do not touch legacy billing" — until old contradictions compete with newer rules. It cannot record yesterday's debugging insight, this repository's current branch state, or the fact that the user rejected approach B. And because the next session starts cold with only that static file, the agent repeats the same `glob → grep → read` exploration loops from scratch.

| Mechanism | What it preserves | What it loses | Token behavior |
|---|---|---|---|
| **Auto-compaction** | High-level progress and recent intent | Line numbers, rejected hypotheses, call relationships, exact errors | Shrinks the window once, then grows again |
| **Static memory file** | Stable project rules and preferences | Session facts, fresh discoveries, per-task nuance | Fixed tax on every turn; goes stale |
| **Live retrieval plus compact state** | Exact slices, fresh ground truth, current task state | Requires an index or search tool to maintain | Pay only for the slice you retrieve |

The missing piece is **selective, current, structured retrieval**: a compact index that tells the model where things live, a retrieval tool that returns only the relevant slice, and a small durable record of decisions that survives resets. That combination is the subject of the next chapter; here the key point is that neither a lossy summary nor a static wall of text can replace fresh, targeted retrieval.

---

## 4. The hidden tool-schema tax in MCP

Every tool you register arrives as a JSON schema — name, description, parameter types, enums, examples — injected into the model's system prompt on **every single turn**. Tool schemas are part of the context snapshot, so they are resent with every request just like conversation history. A single MCP server with 20–30 tools can add 4,000–6,000 tokens to every turn; a tight six-tool core profile costs roughly 800–1,200 tokens per turn.

That gap compounds quickly. A 30-turn session with 27 always-on tools at 5,000 schema tokens per turn burns `5,000 × 30 = 150,000` input tokens purely for tool declarations, compared with 6 tools at 900 tokens per turn = `900 × 30 = 27,000` tokens. You saved roughly 123,000 tokens, and the model still had every capability it needed because it could discover or load the other tools on demand. Tool schemas also compete with your actual task for attention, and selection accuracy degrades as the number of overlapping tools grows past a few dozen.

**Bad: four bloated MCP servers enabled on every turn**

```text
github-mcp        9 tools    ~1,700 schema tokens
browser-mcp       8 tools    ~1,500 schema tokens
docs-mcp          5 tools    ~1,000 schema tokens
ticket-mcp        5 tools    ~800 schema tokens
------------------------------------------------------
Total            27 tools    ~5,000 tokens / turn
Still unused on most turns: 21 of 27 tools
30-turn session schema cost: ~150,000 input tokens
```

**Good: a six-tool core profile plus on-demand discovery**

```text
core profile      6 tools    ~900 schema tokens
discovery tools   loaded only when a task needs them
                  search_tools ~150, run_code ~200
------------------------------------------------------
Always loaded     6 tools    ~900 tokens / turn
30-turn session schema cost: ~27,000 input tokens
```

The point is not that MCP is bad — MCP is the right connection standard. The point is that **tool exposure is a billing and attention decision**. Four bloated servers stacked "just in case" can cost more tokens in a single session than the few actual API calls you needed from them.

Keep a lean core set for the common verbs (read, search, edit, run, verify), and reach for progressive discovery or code-mode wrappers when catalogs grow. See [[AI/Agents/MCP|MCP — Model Context Protocol]] for the protocol layer and [[AI/Agents/Cloudflare Code Mode|Cloudflare Code Mode]] plus [[AI/Agents/Code Mode vs MCP|Code Mode vs MCP]] for patterns that replace dozens of schemas with two meta-tools.

| Tool exposure strategy | Schema tokens per turn | Best fit | Main risk |
|---|---|---|---|
| All servers always loaded | 5,000–12,000+ | Tiny catalogs, stable workflows | Token tax and selection confusion |
| Lean core plus discovery tool | 800–1,400 | General coding agents | One extra discovery turn |
| Code mode or search-and-execute | 300–1,200 | Large APIs, batch workflows | More sandbox setup complexity |
| Task-aware tool loading | 600–1,500 | Task-specific pipelines | Misconfigured task-to-tool routing |

---

## 5. How the AI decides which tool to call (decision mechanics)

Tool selection is not a mystical planner. At each step, the model predicts the next tokens from the entire prompt. Tool names and descriptions are strong attention anchors that tell the model what actions exist, when to use each one, and what arguments are valid. You can model the decision loop in six stages:

1. **Read the goal and constraints.** The model extracts the task from the latest user message and system rules ("fix the retry bug", "do not modify tests").
2. **Match verbs and nouns against tool descriptions.** It compares task language ("find callers", "edit line 42") against tool names and descriptions. Clear names and "use this when..." sentences dramatically improve this match.
3. **Weigh candidate tools using arguments and risk.** If two tools overlap, the model favors the one whose argument schema fits the evidence it has and whose description says it is meant for this state.
4. **Emit a tool call or a parallel batch.** It selects arguments from known paths, symbols, or recent IDs in context.
5. **Read the observation and update the plan.** The result — path list, match lines, file excerpt, error message — becomes evidence for the next choice.
6. **Repeat until the task passes verification or the step budget runs out.**

Because the model only chooses from what it can see, the **quality of its first move depends on the prior context you provide**. Give it nothing but a bare task and a generic toolbox, and it must pay an exploration tax: `glob → grep → read full file → grep again`, and only then act. Give it a compact **structural map** — a 1,500–2,000-token summary of the directory layout, module responsibilities, entry points, and a symbol-to-file index — and its first move becomes surgical: open the exact 40-line range (`map → read exact 40 lines`), inspect one caller, patch, verify.

```mermaid
sequenceDiagram
    autonumber
    participant U as User task
    participant M as Model
    participant T as Tools

    Note over U,T: Blind discovery without a structural map
    U->>M: Fix the retry bug in the client
    M->>T: glob source tree
    T-->>M: 300 file paths
    M->>T: grep retry
    T-->>M: 40 matching lines
    M->>T: read full client.ts
    T-->>M: 800 lines and about 9,000 tokens
    M->>T: grep retry again for callers
    T-->>M: 12 matches
    Note over M: Infer module boundary after six calls

    Note over U,T: Indexed discovery with a 2,000-token structural map
    U->>M: Fix the retry bug in the client
    Note over M: Map points to retry.ts and client.ts
    M->>T: read retry.ts lines 120-160
    T-->>M: 40 lines and about 450 tokens
    M->>T: read client.ts lines 80-110
    T-->>M: 30 lines and about 350 tokens
    Note over M: Patch the exact function
```

The numbers are representative of a 300-file web application. Blind discovery spends six or more tool calls and roughly 30,000–50,000 tokens before writing a line; indexed discovery spends two targeted reads and under 2,000 tokens of tool output. The map itself costs 2,000 tokens once, and it also helps the model keep stable identifiers in working memory when later tool results arrive.

| Behavior | No structural map | With a 2,000-token structural map |
|---|---|---|
| First action | `glob` or broad `grep` | Read named file and line range |
| File reads per task | 3–8 full files | 1–3 targeted ranges |
| Wasted searches | ~30% of calls | Under 10% |
| Token cost of discovery | 30k–50k | 2k map + 1k–3k reads |
| First-try patch accuracy | Lower and highly variable | Higher because exact context is present |

A structural map works best when it is **compact, current, and machine-checked**. A hand-written map drifts; a generated map that lists file paths, exported symbols, and one-sentence module summaries stays accurate and can be regenerated when the tree changes. That is the seed of the repo-map and graph-index ideas covered in the next chapter.

---

## 6. How to choose the right retrieval or memory mechanism

Engineers often argue about retrieval tools in the abstract: keyword search versus embeddings versus graph indexes. The right choice depends on five axes that you can evaluate concretely for your project.

### 1. Corpus size and token footprint

If the whole corpus is small — say a 500-note Markdown vault or a 50-file module under 60,000 tokens — a compact index or even direct injection may be enough. Once the corpus outgrows 10–20% of the window, never inject it wholesale; build an index and retrieve slices. Token footprint is not just total size: a 200,000-token repository where each query needs 200 lines is a great retrieval candidate, while a 12,000-token spec that the agent consults every turn may belong in a cached prefix.

### 2. Query shape

Match the mechanism to the question:

- **Exact keyword, identifier, or error string** → `grep`, `ripgrep`, or SQLite FTS5. Fast, deterministic, and requires no model.
- **Conceptual meaning** ("how is billing retried?") → embeddings with hybrid keyword search. Handles synonyms and paraphrase.
- **Structural dependency** ("who calls this function?", "which components import this module?") → AST index, symbol table, or call graph.
- **Cross-session history** ("what did we decide last week?") → episodic memory log plus rolling summaries, retrieved by task or entity.

### 3. Update frequency and churn

Cheap indexes that rebuild in seconds win in actively edited codebases. SQLite FTS5 updates in milliseconds per changed document; AST maps rebuild per changed file; embedding indexes can take minutes and API calls to reindex after large refactors. If the corpus changes hourly, pair cheap keyword or AST indexes with lazy embedding refresh; if it is a stable wiki updated weekly, embeddings pay off.

### 4. Hardware and RAM budget

This axis is ignored in blog benchmarks and dominates on real machines. Local embedding models plus a cross-encoder reranker can consume hundreds of megabytes to several gigabytes of RAM, and an in-memory vector index adds more. On a memory-constrained Linux host with 8 GB RAM, a 1.5 GB embedding stack competes directly with your editor, database, and build tooling. SQLite FTS5 indexes and AST-derived maps typically cost 0–20 MB and run comfortably beside normal development tools. If hardware is tight, prefer FTS5, `ripgrep`, and generated repo maps; reserve embeddings for a host with headroom or a small remote API call.

### 5. Multi-agent and subagent isolation

Subagents and worker agents start with an isolated, empty context. They cannot inherit the parent's full transcript without paying to resend it, and they do not automatically know the incidental state the parent accumulated. These stateless child workers need a compact injectable slice of the structural map plus access to shared retrieval tools, while cross-session and cross-agent learnings live in a shared episodic memory store. That keeps each child's context small, prevents duplicated discovery, and lets you parallelize work without multiplying token costs.

```mermaid
flowchart TD
    START["Start: what must the agent find?"] --> CORPUS{"Corpus fits a 20k-token budget?"}
    CORPUS -->|"Yes"| MAP["Inject compact structural map<br/>and full text only if tiny"]
    CORPUS -->|"No"| QTYPE{"What is the query shape?"}
    QTYPE -->|"Exact keyword or symbol"| FTS["SQLite FTS5 or live grep<br/>0-20 MB RAM"]
    QTYPE -->|"Conceptual meaning"| RAM{"Has 1-2 GB free RAM for model and index?"}
    QTYPE -->|"Structural dependency"| GRAPH["AST or call-graph map<br/>incremental rebuild"]
    QTYPE -->|"Cross-session history"| EPI["Episodic log plus summaries<br/>shared by parent and subagents"]
    RAM -->|"Yes"| VEC["Embeddings with hybrid search<br/>optional reranker"]
    RAM -->|"No"| FTS
    MAP --> VERIFY["Verify with a targeted read<br/>and cite exact lines"]
    FTS --> VERIFY
    VEC --> VERIFY
    GRAPH --> VERIFY
    EPI --> VERIFY
    VERIFY --> SUB{"Spawning subagents?"}
    SUB -->|"Yes"| INJECT["Inject compact map slice<br/>and shared retrieval tools"]
    SUB -->|"No"| DONE["Proceed with task"]
    INJECT --> DONE
```

### Comparison table

| Mechanism | Best query shape | Token cost per query | Typical RAM footprint | Update cost | Main weakness |
|---|---|---|---|---|---|
| **Static structural map** | Navigation, module lookup | 1k–3k once per task | Negligible to ~20 MB | Regenerate on tree change | Goes stale if not generated |
| **Live grep or ripgrep** | Exact keyword, symbol, error | 200–2,000 | ~0 MB | None | Misses paraphrase and concepts |
| **SQLite FTS5** | Keyword and phrase search | 200–1,000 | 0–20 MB | Milliseconds per document | No semantic matching unless hybrid |
| **Embeddings plus reranker** | Conceptual, fuzzy meaning | 500–4,000 | 300 MB–2 GB+ | Minutes to reindex churn | RAM cost and embedding drift |
| **AST or call-graph map** | "Who calls what" | 200–1,500 | ~10–50 MB | Per-file incremental | Language-specific parsers required |
| **Episodic memory log** | Cross-session decisions | 300–1,500 | ~0 MB | Append-only writes | Summary quality and pruning needed |
| **[[AI/Agents/MCP\|MCP]] tool schemas** | Action selection | 800–12,000 per turn | None on client | Server restart | Paid every turn, not per query |

> [!tip] Default engineering rule
> Start with the cheapest mechanism that passes your evals: a generated structural map plus live grep and FTS5 covers most coding-agent tasks on small-to-medium repositories. Add embeddings or rerankers only when measured retrieval misses show that keyword and structural search fail, and only when the host has RAM to spare.

Measure retrieval quality with two numbers before and after any change: **hit rate on a fixed set of real tasks** and **tokens spent per solved task**. If a fancier index improves hit rate by 2% while doubling tokens per task and consuming 1.5 GB of RAM, it is a regression, not an upgrade.

---

## Key takeaways

- **The model is stateless between turns.** Every turn resends the system prompt, tool schemas, memory files, history, and tool outputs, so context cost grows quadratically with session length.
- **One early file read is billed many times.** A 4,000-token file read on turn 2 followed by 20 more turns costs 80,000 input tokens; prompt caching discounts the price but not the window space or attention dilution.
- **More context can make the model worse.** Context rot and lost-in-the-middle effects bury exact definitions, cause repeated searches, and waste roughly 30% of tool calls on rediscovery.
- **Compaction loses precision; static memory goes stale.** Summaries drop line numbers, rejected hypotheses, and call relationships, while always-loaded `AGENTS.md` files tax every turn and cannot capture fresh session facts.
- **Tool schemas are a per-turn tax.** Twenty-seven always-on MCP tools cost roughly 4,000–6,000 tokens every turn versus 800–1,200 for a six-tool core profile; progressive discovery and code mode narrow that gap.
- **A compact structural map shifts the first move.** A 2,000-token map turns blind `glob → grep → full read` loops into targeted 40-line reads and raises first-try patch accuracy.
- **Choose retrieval by corpus size, query shape, churn, RAM, and subagent isolation.** Start with a generated map, live grep, and SQLite FTS5; add embeddings and rerankers only when evals justify the RAM and token cost.
- **Optimize tokens per solved task, not index sophistication.** Measure hit rate and token spend on real tasks before adopting any heavier memory layer.

---

## Test yourself

1. **Scenario:** An agent reads a 5,000-token configuration file on turn 3 of a 25-turn session, then never references it again. Roughly how many input tokens does that read cost across the rest of the session, and what should you have done instead?
   - ✅ It is resent on the remaining 22 turns: `5,000 × 22 = 110,000` input tokens (less with cache hits, but it still fills window space and competes for attention). Instead, retrieve only the needed keys or a 300-token summary, or keep the file out of context until a decision depends on it.

2. **Scenario:** Your team's coding agent has 27 MCP tools enabled for every session and spends 5 minutes exploring before editing. You only use 6 tools on 80% of tasks. What is the highest-leverage change, and what token savings should you expect over a 30-turn session?
   - ✅ Move to a six-tool core profile with a discovery meta-tool for the rest. Schema cost drops from roughly 5,000 tokens per turn to about 900–1,200, saving roughly `(5,000 − 1,000) × 30 ≈ 120,000` input tokens per session while reducing tool-selection confusion.

3. **Scenario:** After auto-compaction, the agent reopens a file it already fixed and retries a rejected approach. Why did that happen, and what two mechanisms would reduce it?
   - ✅ Compaction summarized away exact line numbers, the rejected hypothesis, and file relationships. Fix it with a compact structured handoff or task state that records decisions, open items, and touched files, plus retrieval tools that return fresh exact lines on demand instead of relying on the summary.

4. **Scenario:** You have a 500-note Markdown vault on a Linux host with 8 GB RAM, and queries are mostly exact note titles plus occasional conceptual questions. Which retrieval stack fits best, and why not a large local embedding model?
   - ✅ Start with a generated note map plus SQLite FTS5 or ripgrep for title and keyword queries, adding a small embedding index only if measured conceptual misses remain. A large local embedding model plus reranker can consume 1–2 GB+ of RAM and compete with normal work on an 8 GB host; FTS5 and maps cost only megabytes.

5. **Scenario:** A parent orchestrator spawns four subagents to inspect different modules of a 300-file web application. How should context be shared to keep costs down and avoid duplicated searches?
   - ✅ Inject each child with only the relevant slice of the structural map plus the task brief, give all children access to the same retrieval tools and shared episodic memory, and return only a compact summary from each child to the parent instead of the full transcript.

6. **Scenario:** Your keyword grep and structural map achieve a 92% task hit rate, while adding an embedding reranker lifts it to 94% but doubles tokens per task and raises RAM by 1.2 GB. Should you adopt it?
   - ✅ No. A 2-point hit-rate gain that doubles token cost and consumes 1.2 GB of RAM is a poor trade unless the remaining 8% of misses are high-value failures. Keep the cheaper stack and fix the specific miss class with a targeted index or better map generation.

---

## Sources

- [Anthropic Engineering — Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Context rot, attention budget, compaction, and selective retrieval principles.
- [Anthropic Engineering — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) — Agent loops, tool design, and when simpler context patterns beat complex ones.
- [Model Context Protocol Specification](https://modelcontextprotocol.io/) — Tool schemas, discovery, and context overhead in MCP hosts.

Related: [[AI/Agents/Agents|AI Agents]] · [[AI/Agents/Agentic SDLC|Agentic SDLC]] · [[AI/Agents/MCP|MCP — Model Context Protocol]] · [[AI/RAG/RAG|RAG & Embeddings]]

**Next:** Continue to [[AI/Agents/Persistent Memory, Graph Indexes, and Repo-Maps|Persistent Memory, Graph Indexes, and Repo-Maps]] — where you will turn the structural maps and retrieval rules from this chapter into durable indexes, graph-based repo maps, and cross-session memory that survives compactions and context resets.