---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Anthropic Engineering — Effective Context Engineering for AI Agents"
  - "Anthropic Engineering — Building Effective Agents"
  - "Anthropic — Prompt Caching documentation"
  - "OpenAI — Prompt Caching guide"
  - "Model Context Protocol Specification"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapters 5 and 9"
  - "AI Engineering from Scratch — Phase 11 (LLM Engineering), lessons 05, 11, 15"
  - "Platform notes — LLM API, System Prompt Architecture, and Caching and Routing"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense|Prompt Engineering and Defense]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]"
tags:
  - ai
  - ai-engineering
  - context-engineering
  - prompt-caching
  - token-economics
  - attention
  - mcp
created: 2026-12-22
updated: 2026-12-22
---

# Prompt Caching and Context Engineering

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#03 — Prompting, agents, and protocols|03 — Prompting, agents, and protocols]]

**In one sentence:** Context engineering is the discipline of deciding what enters the model's context window, what stays out, and what gets retrieved on demand so every turn is cheaper, sharper, and focused on the task.

**If you remember only one thing:** An LLM has no memory between turns; it only sees the text snapshot your runtime sends with the current request. Treat that snapshot as a finite, expensive attention budget: index before you dump, retrieve the smallest relevant slice, and keep stable prefixes cache-friendly.

## 1. Intuition and mental model

A language model is a stateless function: `tokens_in -> tokens_out`. It does not remember your last turn, hold open files in a mental scratchpad, or keep an internal to-do list between requests. Everything it knows during a turn is already in the text payload the runtime submits on that turn.

Every turn, the agent runtime rebuilds and resends the full conversation snapshot: the system prompt, every registered tool schema, static memory files, all prior user messages, every assistant reply, and every tool result — including full files, search hits, stack traces, and command output. From the model's point of view, each turn is a brand-new, complete request.

Two consequences follow immediately. First, **cost compounds across turns** because each turn pays for all earlier tokens again. Second, **more context is not automatically better**: attention is a finite, learned weighting mechanism, so irrelevant or stale text dilutes the evidence that actually matters.

Think of the context window as a **RAM budget** in a memory-constrained system. Every file you read and leave in the transcript is a memory allocation that stays resident until the session ends or compaction removes it. Before adding a 10,000-token dump, ask whether a 400-token summary, a symbol map, or a targeted line range would answer the next decision.

## 2. Internal mechanics (deep dive)

### 2.1 The stateless loop and multiplicative token cost

```text
One request payload sent to the model
  system prompt and policy rules
        +
  schemas for every registered tool
        +
  static memory files (project rules, persistent notes)
        +
  all previous turns and tool outputs
        +
  newest user message
        |
        v
  model inference ---> final text or tool request
        ^                     |
        |                     v
        +---- tool result appended by runtime
```

This design has a direct economic consequence: **cumulative input-token cost grows quadratically with session length**. Each turn adds tokens to the history, and every later turn must pay for all of them again. If a session adds roughly `k` tokens per turn and runs for `N` turns, total input tokens spent are proportional to:

$$\sum_{t=1}^{N} k \cdot t = \frac{k \cdot N (N - 1)}{2}$$

Walk through a concrete example. On turn 2, the agent reads one 4,000-token source file. If the session continues for 20 more turns, that single read is resent on each of those turns: `4,000 × 20 = 80,000` input tokens. Read three files of that size early in a 22-turn session, and those three reads alone account for `240,000` input tokens — before counting tool schemas, search output, or the agent's own commentary. A 300-file web application explored with ten full-file reads can burn hundreds of thousands of tokens in minutes while answering a question that needed 200 lines.

| What happens | Tokens added to history | Turns resent | Total input tokens |
|---|---|---|---|
| Agent reads one 4,000-token file on turn 2 | 4,000 | 20 | 80,000 |
| Agent reads three such files early in the session | 12,000 | 20 | 240,000 |
| Agent keeps a verbose 10,000-token tool log open | 10,000 | 15 | 150,000 |

Prompt caching softens the price but does not erase the problem. Even when cached tokens cost a fraction of fresh ones, they still occupy the context window, still count toward rate limits, and can still dilute attention.

> [!warning] Technical rigor note
> Earlier summaries used the phrase **"KV-cache quadratic token growth"**, which conflates two different things. The **KV cache itself grows linearly $O(N)$ in memory** per sequence: every token stores one key and one value vector per layer. The **quadratic $O(N^2)$ cost** comes from two distinct places: (a) self-attention compute grows quadratically with sequence length because each token compares against all previous tokens during prefill, and (b) in stateless multi-turn API usage, cumulative uncached input-token billing grows quadratically as $k \cdot N(N-1)/2$ when the full history is resent every turn. Prefix caching mitigates both prefill recompute and billing for the unchanged prefix, but it does not make the model stateful and does not reduce the context window occupancy of the resent history.

### 2.2 Prefix KV-cache mechanics and cache-friendly ordering

During autoregressive generation, every new token needs the key (`K`) and value (`V`) vectors for all previous tokens. Inference servers store those tensors in GPU memory as the **KV cache** to avoid recomputing projections for the whole prefix on every decode step. Total KV-cache bytes scale as:

$$\text{KV Cache Bytes} = 2 \times B \times S \times L \times H \times M$$

where `B` is batch size, `S` is sequence length, `L` is layers, `H` is hidden/model dimension, `M` is bytes per value, and the `2` covers K and V. For a 13B-class model with `L = 40`, `H = 5,120`, FP16 (`M = 2`), serving `B = 32` users at `S = 2,048` tokens requires `2 × 32 × 2,048 × 40 × 5,120 × 2 ≈ 53.7 GB` for the cache alone, before model weights.

Commercial providers turn this server-side mechanism into **prompt caching** (also called prefix caching): the KV states of an identical prompt prefix are stored and reused across requests. Matching is strictly from the start of the prompt. One changed token — including a whitespace difference or a timestamp at line 1 — invalidates the cache from that point onward.

```mermaid
flowchart TB
    subgraph CACHED["CACHED PREFIX — byte-identical every request"]
        A["1. Static system instructions and hard rules"] --> B["2. Static tool schemas (fixed order)"]
        B --> C["3. Shared reference docs and few-shot examples"]
    end
    subgraph DYNAMIC["DYNAMIC SUFFIX — changes every request"]
        D["4. Retrieved RAG chunks or file slices"] --> E["5. Conversation history"]
        E --> F["6. Current user message"]
    end
    C --> D
    BAD["Timestamp or UUID at line 1"] -.->|"invalidates entire prefix"| CACHED
    CHECK["Verify cached_tokens / prompt_tokens at 60-80%+"] -.-> CACHED
```

Provider caching regimes differ in mechanics and economics:

| Provider model | Mechanism | Approximate economics |
|---|---|---|
| **Explicit breakpoints** (Anthropic-style) | `cache_control` markers at section boundaries; 5-minute TTL refreshed on use, optional 1-hour TTL | Cache write surcharge (commonly ~1.25× input price); cache read heavily discounted (often ~0.1× input price) |
| **Automatic prefix caching** (OpenAI/Azure-style) | Enabled automatically above roughly 1,024 prefix tokens; no code marker required | Cached input tokens billed at a discount off normal input price |
| **Explicit cached content with storage** (Gemini-style) | Named cached content with separate TTL and storage charge | Per-token storage cost per hour plus discounted reads; break-even needs enough reuse inside TTL |
| **Self-hosted** (vLLM/TGI-style) | Prefix caching in the inference server | No API charge but bounded by GPU memory |

The caching lesson models these regimes with `PRICES`, `Request(prefix_tokens, suffix_tokens, prefix_key)`, `CacheEntry(tokens, write_time, TTL)`, and `ProviderStats(writes, reads, misses, input_cost, storage_cost)`, plus `simulate_anthropic`, `simulate_openai`, `simulate_gemini`, `baseline_cost`, and `print_report`. The common pitfalls it exposes: a timestamp or request ID at the top of the prefix invalidates everything; cache markers placed after variable content never match; short TTLs on low-traffic endpoints never reach break-even; and a prefix that changes every call earns a write premium with zero hits, making total cost worse than no cache.

Benchmarks reported by Anthropic (Table 9-3 in Chip Huyen, *AI Engineering*) show the combined latency and cost effect:

| Use case | TTFT without cache | TTFT with cache | Cost reduction |
|---|---|---|---|
| **Chat with a book (100K-token prompt)** | 11.5 s | 2.4 s (−79%) | −90% |
| **Many-shot prompting (10K-token prompt)** | 1.6 s | 1.1 s (−31%) | −86% |
| **Multi-turn chat (10 turns, long system prompt)** | ~10 s | ~2.5 s (−75%) | −53% |

Scale arithmetic: if a 1,000-token system prompt runs across 1 million daily API calls, prompt caching avoids recomputing and re-billing **1 billion redundant input tokens per day**. Measure `usage.prompt_tokens_details.cached_tokens` (or the provider equivalent) on every call; target 60–80% or more of the static prefix. If the number stays near zero, something in the prefix is changing.

Cache-safe rules:

- Do not inject timestamps, request IDs, user names, or retrieved text into the system block.
- Do not reorder tool schemas between requests; sort them deterministically.
- Place explicit cache markers at the end of the stable section, never after variable content.
- Remember that compaction, editing an earlier message, or changing the tool list breaks the cache from the edit point onward, so the tail is re-billed at full price.

> [!warning] Technical rigor note
> Specific caching prices, TTLs, token thresholds, and discount percentages are time-sensitive snapshots that vary by provider, model tier, and contract. Older drafts refer to fixed examples such as "50% cached-input discount", `cache_control: { type: "ephemeral" }`, or a specific 1-hour TTL. Treat these as conceptually valid shapes — write premium, discounted read, TTL, automatic versus explicit breakpoints — and verify the current provider price sheet and API shape before budgeting. The durable rule is the prefix ordering and measured cache-hit share, not any single percentage.

The ordering rule is simple to state and easy to break in a wrapper layer that injects request-scoped metadata. Consider how a single volatile field affects the entire cumulative bill.

> [!question]- Think first: A multi-turn chatbot prepends a fresh `current_timestamp` line at line 1 of its system prompt and observes almost zero cache hits despite 95% identical instructions. What is the single smallest fix?
> **Solution:** Move `current_timestamp` after the static system instructions, tool schemas, and shared documents — into the user turn or trailing dynamic block. Prefix caching only reuses tokens up to the first changed token, so moving the volatile value fixes the entire stable prefix.

### 2.3 Attention dilution, context rot, and lost-in-the-middle

Context windows of 200K to 1M tokens create a tempting illusion: if the window is large, just keep filling it. In practice, adding irrelevant text degrades accuracy. Practitioners call this **context rot**, overlapping with the **lost-in-the-middle** effect: models recall facts near the beginning and end of a long prompt more reliably than facts buried in the middle.

The classic diagnostic is **Needle-in-a-Haystack (NIAH)**: insert a random private fact — the needle — at different positions inside a long prompt — the haystack — and measure whether the model retrieves it. Across tested models, recall follows a **U-shaped curve**: strong at the beginning and end, weaker in the middle. Maximum context length expanded roughly 2,000× in five years, from 1K tokens in GPT-2 (2019) to millions of tokens in 2024-era models; for scale, a 120,000-word book is roughly 160,000 tokens and a 2M-token window holds about 2,000 Wikipedia pages. The U-shaped recall curve persists even on models that officially support the full window.

When running your own NIAH or RULER-style test, always use **private, synthetic facts**. If the needle appears in pre-training data, the model may answer from internal memory and hide a context-retrieval weakness. Position effects matter in production prompts too: put core rules in the system prompt at the start, keep key evidence near the edges, and consider repeating critical constraints or the user's question at the end.

Attention is a finite, learned weighting mechanism, not a database lookup. When the window is dense with relevant, cleanly structured evidence, the model focuses on decisive lines. When the window is 90% logs, duplicate file reads, failed searches, and stale plans, the signal-to-noise ratio collapses. The failure pattern is easy to recognize in agent transcripts:

| Symptom you observe | Underlying cause | Typical symptom cost |
|---|---|---|
| Agent re-reads the same file three times | Earlier read buried under later noise | Duplicate 5k–10k token reads |
| Agent edits around a function instead of the function | Exact definition lost in the middle of context | Wrong patch, extra review cycles |
| Agent runs `grep` for a term already in context | Low salience of old tool output | 30% or more wasted tool calls |
| Agent follows an outdated plan after a correction | Contradictory stale instructions compete for attention | Looping, incorrect assumptions |
| Answer cites a line that changed two turns ago | No version discipline in context | Confident but stale answer |

The engineering response is not a bigger window. It is **relevance shaping**: keep a compact, current picture of the task, retrieve exact slices when needed, and prune or compress material that no longer influences decisions. A 40-line read of the right function beats an 800-line full-file dump even when both fit comfortably inside the window. A 1M-token window lets you make larger mistakes; it does not guarantee the model attends to the one line that matters, and every later turn pays for the noise you left behind.

In code, the lesson implements this as `reorder_lost_in_middle(items, scores)`, which sorts retrieved items by relevance and interleaves the highest-scoring items toward the edges of the assembled context, plus `ContextBudget(max_tokens=128000, generation_reserve=4000)` with `allocate(component, content, max_tokens)`, `remaining`, `utilization`, and `report`. Reserve 2,000–4,000 tokens for the model's answer so generation does not run out of room mid-output.

### 2.4 Compaction, static memory, and retrieval: why none is enough alone

Most agent runtimes offer two coping mechanisms: **auto-compaction** and **static memory files**. Both help, and neither solves the problem on its own.

Auto-compaction summarizes older turns in place when the context window nears capacity. It preserves the gist — "added caching to the user service, tests still failing" — while dropping details that often determine the next correct action: exact line numbers, intermediate tool output, the rejected hypothesis and why it failed, which file imports which module, and the precise error message. After compaction, the agent may retry a dead end it already ruled out, reopen a file it already inspected, or patch the wrong layer because the call relationship disappeared. Summaries also drift: each compaction summarizes a summary, like photocopies of a photocopy, so small errors accumulate.

A static 200-line project-rules or memory file has a different failure mode: it is **always loaded** and **always stale**. It costs tokens on every turn whether or not the current task touches those rules. Engineers append lines over time — "always use Postgres", "the API base URL is live", "do not touch billing" — until old contradictions compete with newer rules. It cannot record yesterday's debugging insight, current branch state, or the fact that the user rejected approach B. Because the next session starts cold with only that static file, the agent repeats the same exploration loops from scratch.

| Mechanism | What it preserves | What it loses | Token behavior |
|---|---|---|---|
| **Auto-compaction** | High-level progress and recent intent | Line numbers, rejected hypotheses, call relationships, exact errors | Shrinks the window once, then grows again |
| **Static memory file** | Stable project rules and preferences | Session facts, fresh discoveries, per-task nuance | Fixed tax on every turn; goes stale |
| **Live retrieval plus compact state** | Exact slices, fresh ground truth, current task state | Requires an index or search tool to maintain | Pay only for the slice you retrieve |

The missing piece is **selective, current, structured retrieval**: a compact index that tells the model where things live, a retrieval tool that returns only the relevant slice, and a small durable record of decisions that survives resets. A compact structured handoff or task state recording decisions, open items, and touched files fixes compaction's precision loss; retrieval tools returning fresh exact lines fix stale summaries.

### 2.5 The hidden tool-schema tax in MCP

Every tool you register arrives as a JSON schema — name, description, parameter types, enums, examples — injected into the model's system prompt on **every single turn**. Tool schemas are part of the context snapshot and are resent with every request just like conversation history. A single MCP server with 20–30 tools can add 4,000–6,000 tokens per turn; a tight six-tool core profile costs roughly 800–1,200 tokens per turn.

That gap compounds quickly. A 30-turn session with 27 always-on tools at 5,000 schema tokens per turn burns `5,000 × 30 = 150,000` input tokens purely for tool declarations, compared with 6 tools at 900 tokens per turn = `900 × 30 = 27,000` tokens. You save roughly 123,000 tokens, and the model still has capabilities because it can discover or load other tools on demand. Tool schemas also compete with the actual task for attention, and selection accuracy degrades as the number of overlapping tools grows past a few dozen.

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

The point is not that MCP is bad — MCP is the right connection standard. The point is that **tool exposure is a billing and attention decision**. Keep a lean core set for the common verbs (read, search, edit, run, verify), and reach for progressive discovery or code-mode wrappers when catalogs grow. The lesson's `classify_intent(query)` and `select_tools(query, token_budget=2000)` demonstrate dynamic tool selection: sending 50 tool definitions when a query needs 3 wastes thousands of tokens.

| Tool exposure strategy | Schema tokens per turn | Best fit | Main risk |
|---|---|---|---|
| All servers always loaded | 5,000–12,000+ | Tiny catalogs, stable workflows | Token tax and selection confusion |
| Lean core plus discovery tool | 800–1,400 | General coding agents | One extra discovery turn |
| Code mode or search-and-execute | 300–1,200 | Large APIs, batch workflows | More sandbox setup complexity |
| Task-aware tool loading | 600–1,500 | Task-specific pipelines | Misconfigured task-to-tool routing |

### 2.6 Context assembly: budget, tool choice, and structural maps

`ContextEngine` composes budget allocation, lost-in-the-middle reordering, history compression (`ConversationManager`), and tool selection into one assembly pipeline. Practical defaults from the lesson: a coding assistant may spend 8,000 tokens on tool definitions and 6,000 on history before any retrieved document, so explicit `generation_reserve` and per-component allocation matter more than a bigger window.

**How the model decides which tool to call.** Tool selection is not a mystical planner. At each step the model predicts next tokens from the entire prompt; tool names and descriptions are strong attention anchors. The decision loop has six stages:

1. **Read the goal and constraints** from the latest user message and system rules.
2. **Match verbs and nouns against tool descriptions** ("find callers", "edit line 42").
3. **Weigh candidate tools using arguments and risk**; when tools overlap, prefer the one whose schema fits the evidence.
4. **Emit a tool call or parallel batch** using known paths, symbols, or recent IDs from context.
5. **Read the observation and update the plan** with evidence (path list, match lines, file excerpt, error message).
6. **Repeat until verification passes or the step budget runs out.**

Because the model only chooses from what it can see, the quality of its first move depends on prior context. Give it a bare task and a generic toolbox, and it pays an exploration tax: `glob -> grep -> read full file -> grep again`, then act. Give it a compact **structural map** — a 1,500–2,000-token summary of directory layout, module responsibilities, entry points, and a symbol-to-file index — and its first move becomes surgical: open the exact 40-line range (`map -> read exact 40 lines`), inspect one caller, patch, verify.

| Behavior | No structural map | With a 2,000-token structural map |
|---|---|---|
| First action | `glob` or broad `grep` | Read named file and line range |
| File reads per task | 3–8 full files | 1–3 targeted ranges |
| Wasted searches | ~30% of calls | Under 10% |
| Token cost of discovery | 30k–50k | 2k map + 1k–3k reads |
| First-try patch accuracy | Lower and highly variable | Higher because exact context is present |

The numbers are representative of a 300-file web application. Blind discovery spends six or more tool calls and roughly 30,000–50,000 tokens before writing a line; indexed discovery spends two targeted reads and under 2,000 tokens of tool output. A structural map works best when **compact, current, and machine-checked**: a generated map listing file paths, exported symbols, and one-sentence module summaries stays accurate and can be regenerated when the tree changes. A hand-written map drifts.

### 2.7 Choosing a retrieval or memory mechanism

Engineers often argue keyword search versus embeddings versus graph indexes in the abstract. The right choice depends on five concrete axes:

1. **Corpus size and token footprint.** If the whole corpus is small — a 500-note Markdown vault or a 50-file module under 60,000 tokens — a compact index or direct injection may be enough. Once the corpus outgrows 10–20% of the window, never inject it wholesale. A 200,000-token repository where each query needs 200 lines is a great retrieval candidate; a 12,000-token spec consulted every turn may belong in a cached prefix.
2. **Query shape.** Exact keyword, identifier, or error string -> `grep`, `ripgrep`, or SQLite FTS5. Conceptual meaning ("how is billing retried?") -> embeddings with hybrid keyword search. Structural dependency ("who calls this function?") -> AST index, symbol table, or call graph. Cross-session history ("what did we decide last week?") -> episodic memory log plus rolling summaries retrieved by task or entity.
3. **Update frequency and churn.** SQLite FTS5 updates in milliseconds per changed document; AST maps rebuild per changed file; embedding indexes can take minutes and API calls to reindex after large refactors. If the corpus changes hourly, pair cheap keyword or AST indexes with lazy embedding refresh; if it is a stable wiki updated weekly, embeddings pay off.
4. **Hardware and RAM budget.** Local embedding models plus cross-encoder rerankers consume hundreds of megabytes to several gigabytes of RAM; an in-memory vector index adds more. On an 8 GB Linux host, a 1.5 GB embedding stack competes with editors, databases, and build tooling, while SQLite FTS5 indexes and AST maps cost 0–20 MB.
5. **Multi-agent and subagent isolation.** Subagents start with an isolated, empty context. They cannot inherit the parent transcript without paying to resend it, and they do not know incidental parent state. Give each child a compact slice of the structural map plus the task brief and shared retrieval tools, return only a compact summary to the parent, and store cross-session learnings in a shared episodic memory store.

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

| Mechanism | Best query shape | Token cost per query | Typical RAM footprint | Update cost | Main weakness |
|---|---|---|---|---|---|
| **Static structural map** | Navigation, module lookup | 1k–3k once per task | Negligible to ~20 MB | Regenerate on tree change | Goes stale if not generated |
| **Live grep or ripgrep** | Exact keyword, symbol, error | 200–2,000 | ~0 MB | None | Misses paraphrase and concepts |
| **SQLite FTS5** | Keyword and phrase search | 200–1,000 | 0–20 MB | Milliseconds per document | No semantic matching unless hybrid |
| **Embeddings plus reranker** | Conceptual, fuzzy meaning | 500–4,000 | 300 MB–2 GB+ | Minutes to reindex churn | RAM cost and embedding drift |
| **AST or call-graph map** | "Who calls what" | 200–1,500 | ~10–50 MB | Per-file incremental | Language-specific parsers required |
| **Episodic memory log** | Cross-session decisions | 300–1,500 | ~0 MB | Append-only writes | Summary quality and pruning needed |
| **MCP tool schemas** | Action selection | 800–12,000 per turn | None on client | Server restart | Paid every turn, not per query |

Default engineering rule: start with the cheapest mechanism that passes your evals — a generated structural map plus live grep and FTS5 covers most coding-agent tasks on small-to-medium repositories. Add embeddings or rerankers only when measured retrieval misses show keyword and structural search fail, and only when the host has RAM to spare. Measure two numbers before and after any change: **hit rate on a fixed set of real tasks** and **tokens spent per solved task**. If a fancier index lifts hit rate by 2% while doubling tokens per task and consuming 1.5 GB of RAM, it is a regression unless the remaining misses are high-value failures.

> [!question]- Think first: After auto-compaction, an agent reopens a file it already fixed and retries a rejected approach. Why did that happen, and what two mechanisms reduce it?
> **Solution:** Compaction summarized away exact line numbers, the rejected hypothesis, and file relationships. Fix it with a compact structured handoff or task state recording decisions, open items, and touched files, plus retrieval tools that return fresh exact lines on demand instead of relying on the summary.
>
> **Why:** Lossy summaries drift across repeated compactions and drop the details that determine the next correct action; live retrieval restores ground truth without permanently inflating the context.

Compaction and parallel work raise the same design question from different angles: what is the smallest state each worker truly needs? Subagent isolation makes that question unavoidable.

> [!question]- Think first: A parent orchestrator spawns four subagents to inspect different modules of a 300-file web application. How should context be shared to keep costs down and avoid duplicated searches?
> **Solution:** Inject each child with only the relevant slice of the structural map plus the task brief, give all children access to the same retrieval tools and shared episodic memory, and return only a compact summary from each child to the parent instead of the full transcript.
>
> **Why:** Children start with empty contexts; compact injected slices plus shared read tools keep each child lean while avoiding four duplicate discovery loops.

## 3. Cross-domain connections

- **Attention and KV-cache internals:** prefix caching is the service-level use of the KV-cache mechanics explained in [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]].
- **Caching and routing economics:** prompt caching combines with exact, semantic, and tool caches and with model routing in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]].
- **Indexing and search architecture:** the retrieval comparison maps onto log indexing and query-shape trade-offs from [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture, Indexing, and SPL Essentials]].
- **Capacity and headroom planning:** the RAM-budget decision flow mirrors capacity planning in [[Core Knowledge/High Availability/01_HA_Fundamentals|High Availability Fundamentals]].
- **State synchronization and compaction risks:** summary drift and resync behavior resemble durability and sync trade-offs in [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync|Data Durability, Backups, and CouchDB Sync]].

## 4. Common traps and troubleshooting

| Trap | Consequence | Fix |
|---|---|---|
| **Timestamp or UUID at line 1 of the system prompt** | Every request has a different prefix; cache hit rate drops to 0% and write premiums may exceed baseline cost | Move volatile values after the static prefix into the user turn or metadata |
| **Retrieved chunks injected at the top of the system prompt** | Invalidates the KV cache every turn; pay full price for the whole prefix | Keep system prompt, tool schemas, and static docs first; append retrieved chunks after them |
| **Reordering tool schemas nondeterministically** | Quiet cache misses even when content is identical | Sort tools deterministically; keep a stable core profile |
| **Assuming a large window replaces retrieval** | Context rot, lost-in-the-middle recall failures, repeated searches, stale answers | Retrieve exact slices; reserve generation tokens; reorder around edges |
| **Treating compaction as lossless** | Agent retries rejected approaches, reopens fixed files, patches wrong layers | Keep compact structured task state and fresh retrieval tools |
| **Always-loaded giant memory files** | Fixed per-turn token tax and stale contradictions | Keep memory short and current; move bulk reference material to retrieval |
| **27 always-on MCP tools** | ~150k schema tokens over 30 turns plus selection confusion | Lean six-tool core plus discovery or code mode |
| **Blind full-file reads** | 30k–50k tokens of discovery and low first-try accuracy | Provide a generated 2,000-token structural map and targeted line ranges |
| **Choosing embeddings by benchmark alone** | RAM pressure and token regressions with tiny accuracy gains | Measure hit rate and tokens per solved task; add embeddings only on proven misses |

Diagnostic signals and fixes:

- **Cache hit share near zero on an unchanged system prompt:** diff the rendered prefix between two requests; check for implicit timestamps, unsorted JSON keys, request IDs, or user-specific memory.
- **Agent repeatedly searches for facts already in context:** look for buried tool outputs in the middle of a long transcript; compress history, promote key facts to task state, or reorder evidence to the edges.
- **Answers degrade after the session grows past ~50k tokens:** check for stale file versions, contradictory plans, and context rot; start a fresh session with a compact handoff or split work across isolated subagents.
- **Tool calls pick overlapping or wrong tools:** count tool schemas and review descriptions; overloaded catalogs confuse selection and tax every turn.

## 5. Expert judgment (when to use and when not to)

| Situation | Preferred approach | Alternative | Why |
|---|---|---|---|
| High-volume endpoint with static system prompt and tools | **Prefix prompt caching plus stable ordering** | No cache | Large read discounts and lower TTFT with near-zero correctness risk |
| Low-traffic endpoint with changing prefix every call | No prompt cache; optimize prompt size | Cache write on every call | Write premium never amortizes; cache can cost more than baseline |
| Long coding session with growing tool logs | Targeted retrieval plus compact task state | Auto-compaction alone | Compaction loses precision; retrieval restores exact lines |
| Small stable specification used every turn | Put in cached prefix | Retrieve every turn | Stable reference belongs in cache-friendly prefix |
| 500-note vault on an 8 GB host | Generated map plus FTS5/grep | Local embedding stack plus reranker | Low RAM, fast updates, deterministic hits for title/keyword queries |
| Conceptual search where keyword misses dominate | Hybrid embeddings plus reranker, measured on real tasks | Heavier vector-only stack | Add semantic recall only after measuring misses and RAM headroom |
| Four parallel module investigations | Isolated subagents with map slices and shared retrieval | One long parent session | Parallelism without multiplying full transcripts |

Trade-offs to weigh:

- **Cache hit rate vs. prompt structure discipline:** caching rewards rigid stable-first layouts, which pushes dynamic personalization, timestamps, and retrieved chunks toward the end. That is usually good for security and attention too.
- **Compression vs. fidelity:** compaction saves window space but drops exact errors, line numbers, and rejected hypotheses; keep a compact durable state file for the things that must survive.
- **Index richness vs. operational cost:** embeddings and rerankers raise recall but add RAM, rebuild time, and reindex churn. Optimize tokens per solved task, not index sophistication.
- **Dynamic tool loading vs. latency:** discovery adds an extra turn but removes thousands of per-turn schema tokens; keep the most common verbs always loaded and discover the long tail.
- **Anti-patterns:** "bigger window means no retrieval", "caching means I can hoard context", "summaries replace state", and "always enable every MCP server just in case".

## 6. Sources and evolution

- **Anthropic Engineering — Effective Context Engineering for AI Agents and Building Effective Agents** — finite attention budget, context rot, compaction trade-offs, selective retrieval, tool design, subagent isolation.
- **Anthropic — Prompt Caching documentation** — explicit breakpoints, TTLs, write/read pricing model, benchmark figures (Chat with a book, many-shot prompting, multi-turn chat), and prefix-exact matching rules.
- **OpenAI — Prompt Caching guide** — automatic prefix caching above a token threshold and cached-token usage accounting.
- **Model Context Protocol Specification** — per-turn tool-schema exposure, deterministic tool ordering, progressive discovery.
- **Chip Huyen, AI Engineering, Chapters 5 and 9** — Table 9-3 prompt-caching benchmarks, prefill/decode economics, KV-cache sizing formula, context-window vs. recall effects, lost-in-the-middle and NIAH reasoning, prefix caching in inference serving.
- **AI Engineering from Scratch, Phase 11 (lessons 05, 11, 15)** — `ContextBudget` with `generation_reserve`, `reorder_lost_in_the_middle`, `ConversationManager`, `select_tools`, `ContextEngine`, provider cache simulators (`simulate_anthropic`, `simulate_openai`, `simulate_gemini`), TTL/storage economics, cache-marker pitfalls.
- **Platform notes (LLM API, System Prompt Architecture, Caching and Routing)** — message prefix ordering, cache-layer economics, `cached_tokens` verification, exact/semantic/tool cache layers and ACL-scoped keys.
- **Context Engineering and Token Economics (Agents track)** — stateless loop, quadratic resend formula `k×N×(N-1)/2`, worked token table, attention-dilution failure table, MCP schema tax Bad/Good examples, structural-map discovery comparison, five retrieval axes, decision flowchart, subagent isolation.
- **Evolution notes:** this concept reconciles the imprecise phrase "KV-cache quadratic token growth" by separating linear KV-cache memory from quadratic attention compute and quadratic cumulative token billing across stateless turns. Pricing examples, TTLs, and provider-specific thresholds are flagged as time-sensitive snapshots.

## Active recall

### Question 1

A session runs for `N` turns, adding `k` tokens of history per turn and resending the full transcript every turn. What is the cumulative input-token formula, and what is the single biggest misconception behind the phrase "KV-cache quadratic token growth"?

> [!info]- Solution
> **Answer:** Cumulative input tokens scale as `k × N × (N − 1) / 2`. The KV cache itself grows linearly `O(N)` in memory per sequence; quadratic cost comes from self-attention compute over sequence length and from cumulative uncached input-token billing when stateless calls resend the full history every turn.
>
> **Why:** Prefix caching reduces recompute and billing for an unchanged prefix but does not remove the historical tokens from the window or make the model stateful.

### Question 2

An agent reads a 5,000-token configuration file on turn 3 of a 25-turn session and never references it again. Roughly how many input tokens does that read cost across the rest of the session, and what should you have done instead?

> [!info]- Solution
> **Answer:** It is resent on the remaining 22 turns: `5,000 × 22 = 110,000` input tokens (less with cache hits, but it still fills window space and competes for attention). Retrieve only the needed keys or a 300-token summary, or keep the file out of context until a decision depends on it.
>
> **Why:** Early reads are billed repeatedly across later turns, and irrelevant retained text contributes to context rot and attention dilution.

### Question 3

Your coding agent has 27 MCP tools enabled every session and often spends minutes exploring before editing, while only 6 tools are used on 80% of tasks. What is the highest-leverage change and the expected token saving over a 30-turn session?

> [!info]- Solution
> **Answer:** Move to a six-tool core profile with a discovery meta-tool for the rest. Schema cost drops from roughly 5,000 tokens per turn to about 900–1,200, saving roughly `(5,000 − 1,000) × 30 ≈ 120,000` input tokens per session while reducing tool-selection confusion.
>
> **Why:** Tool schemas are resent on every turn and act as attention anchors; fewer, clearer tools cut both per-turn billing and overlap-induced selection errors.

### Question 4

A team marks a 4,000-token system prompt with an explicit cache marker but prepends a current timestamp to every request. What happens to cost, and how do you fix it?

> [!info]- Solution
> **Answer:** Every request has a different prefix, so the provider records a miss and charges a cache write on every call; total cost can rise above the uncached baseline because of the write premium. Move the timestamp after the cached prefix or out of the prompt into user metadata, and place the marker at the end of the stable section.
>
> **Why:** Provider caches key on exact prefix bytes; any changing token before the marker invalidates the entire cached range, and low reuse never pays back the write surcharge.
