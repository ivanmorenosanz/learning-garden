---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Anthropic Engineering — Effective Context Engineering for AI Agents"
  - "Anthropic Engineering — Building Effective Agents"
  - "Model Context Protocol Specification"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
tags:
  - ai
  - ai-engineering
  - context-engineering
  - token-economics
  - prompt-caching
  - course
created: 2026-12-22
updated: 2026-12-22
---

# 02 Context Engineering

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 Agentic SDLC]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]]

**In one sentence:** Context engineering is the discipline of deciding what enters the model's context window, what stays out, and what is retrieved on demand so every turn is cheaper, sharper, and focused on the task.

## Chapter objective

By the end of this chapter you will be able to:

- Calculate how one early file read compounds across the remaining turns of a session.
- Recognize context rot and lost-in-the-middle symptoms in an agent transcript.
- Explain why auto-compaction and static memory files are insufficient without live retrieval.
- Audit the tool-schema tax and choose a retrieval mechanism by corpus size, query shape, churn, RAM, and subagent isolation.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]] for the complete formulas, caching details, and reference tables.
- [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 Agentic SDLC]] for how verification evidence reduces the context you need to keep.
- Basic understanding of how a chat completion request carries a system prompt, messages, and tool schemas.

## Guided walkthrough

### The snapshot is rebuilt every turn

A model is stateless: it sees only the full text payload sent on the current request. The runtime resends the system prompt, every registered tool schema, static memory files, all previous messages, and every tool result on each turn. If a session adds `k` tokens per turn for `N` turns, total input spend grows proportionally to `k × N × (N − 1) / 2`, not `k × N`.

```mermaid
flowchart TB
    subgraph Payload["One request payload"]
        SP["System prompt and rules"] --> P["Complete prompt"]
        TS["Tool schemas"] --> P
        MEM["Static memory files"] --> P
        HIST["Prior turns and tool results"] --> P
        NEW["Newest user message"] --> P
    end
    P --> LLM["Model inference"]
    LLM -->|"Text"| ANS["Answer"]
    LLM -->|"Tool request"| RUN["Runtime executes tool"]
    RUN -->|"Result appended"| HIST
```

A 4,000-token file read on turn 2 followed by 20 more turns costs `4,000 × 20 = 80,000` input tokens. Three such reads cost 240,000 tokens. Prompt caching discounts the billed price for an unchanged prefix, but cached tokens still occupy the window, count toward rate limits, and dilute attention.

> [!question]- Think first: Why does editing an earlier message hurt more than appending a new tool result?
> Appending preserves the cached prefix, while editing, compacting, or changing the tool list breaks the cache from the edit point onward and re-bills the tail at full price. The full mechanics are in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].

### More context can make the model worse

Attention is a finite weighted mechanism, not a database lookup. **Context rot** and the **lost-in-the-middle** effect describe how facts near the start and end of a long prompt are recalled more reliably than facts buried in the middle. When the window fills with logs, duplicate reads, and stale plans, the agent re-reads files, edits around functions, repeats searches, and follows outdated plans. A 40-line read of the right function beats an 800-line full-file dump even when both fit.

### Compaction and static memory are partial fixes

Auto-compaction keeps the gist but drops exact line numbers, rejected hypotheses, call relationships, and precise error messages; repeated summaries also drift. A static `AGENTS.md` or `MEMORY.md` is always loaded and always stale, costs a fixed tax on every turn, accumulates contradictions, and cannot record fresh session facts.

| Mechanism | Preserves | Loses | Token behavior |
|---|---|---|---|
| Auto-compaction | Progress and intent | Line numbers, rejected hypotheses, exact errors | Shrinks once, then grows again |
| Static memory file | Stable project rules | Session facts and fresh discoveries | Fixed tax every turn; goes stale |
| Live retrieval plus compact state | Exact slices and current state | Needs an index and search tool | Pay only for the retrieved slice |

### The MCP tool-schema tax

Every registered tool arrives as a JSON Schema in the system prompt on every turn. Four always-on MCP servers with 27 tools can cost about 5,000 tokens per turn; a six-tool core profile costs about 900 to 1,200 tokens. Over 30 turns that is roughly 150,000 input tokens versus 27,000, even though the agent could discover the remaining tools on demand. Tool exposure is a billing and attention decision, not a free capability list.

| Exposure strategy | Schema tokens per turn | Best fit | Main risk |
|---|---|---|---|
| All servers always loaded | 5,000 to 12,000+ | Tiny catalogs, stable workflows | Token tax and selection confusion |
| Lean core plus discovery tool | 800 to 1,400 | General coding agents | One extra discovery turn |
| Code mode or search-and-execute | 300 to 1,200 | Large APIs, batch workflows | Sandbox setup complexity |
| Task-aware tool loading | 600 to 1,500 | Task-specific pipelines | Bad task-to-tool routing |

> [!question]- Think first: You use 6 of 27 tools on 80% of tasks. Where should you cut first?
> Keep the six common verbs always loaded and expose the rest through a discovery or code-mode meta-tool. This removes both schema tokens and selection confusion, as detailed in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].

### Structural maps change the first move

Tool selection reads the prompt, matches verbs and nouns to tool descriptions, weighs argument fit and risk, emits a call or parallel batch, reads the observation, and repeats. A bare task forces an exploration tax (`glob → grep → full read → grep`); a compact 2,000-token structural map points directly to the two files and line ranges that matter. The map works best when it is generated, compact, and current, which leads into the repo-map and memory layers of the next chapter.

### Choosing a retrieval mechanism

Evaluate five axes before adopting a heavier index: corpus size and token footprint, query shape, update churn, hardware and RAM budget, and multi-agent isolation. Start with a generated structural map, live grep, and SQLite FTS5. Add embeddings or rerankers only when evals show conceptual misses and RAM is available.

```mermaid
flowchart TD
    START["What must the agent find?"] --> CORPUS{"Corpus fits a 20k-token budget?"}
    CORPUS -->|"Yes"| MAP["Inject compact structural map"]
    CORPUS -->|"No"| QTYPE{"Query shape?"}
    QTYPE -->|"Exact keyword or symbol"| FTS["SQLite FTS5 or live grep"]
    QTYPE -->|"Conceptual meaning"| RAM{"1 to 2 GB RAM free?"}
    QTYPE -->|"Structural dependency"| GRAPH["AST or call-graph map"]
    QTYPE -->|"Cross-session history"| EPI["Episodic log plus summaries"]
    RAM -->|"Yes"| VEC["Embeddings with hybrid search"]
    RAM -->|"No"| FTS
    MAP --> VERIFY["Verify with targeted read"]
    FTS --> VERIFY
    VEC --> VERIFY
    GRAPH --> VERIFY
    EPI --> VERIFY
```

Measure two numbers before and after any change: hit rate on a fixed set of real tasks and tokens spent per solved task. A two-point hit-rate gain that doubles tokens per task and adds 1.2 GB of RAM is a regression. Full comparison tables and query guidance live in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].

## Practical application

Estimate your own session cost with a simple token log from an agent transcript.

```bash
# Count lines and approximate tokens of a large tool output captured in a transcript.
wc -l transcript.log
python3 -c "lines=open('transcript.log').read().splitlines(); print('approx_tokens:', sum(len(l)//4 for l in lines))"
```

Then find a large early tool result and compute `tokens × remaining_turns`. A correct outcome is a concrete number showing why that output should have been summarized, filtered, or read as a slice. If the number is tiny compared with the fixed system prompt and tool schemas, you have found the next optimization target instead.

## Active recall

**Question 1:** An agent reads a 5,000-token configuration file on turn 3 of a 25-turn session and never references it again. Roughly how many input tokens does that read cost across the rest of the session, and what should you have done instead?

> [!info]- Solution
> **Answer:** It is resent on the remaining 22 turns: `5,000 × 22 = 110,000` input tokens, less with cache hits but still filling window space and competing for attention. Retrieve only the needed keys, a 300-token summary, or keep the file out of context until a decision depends on it.
>
> **Why:** Every turn resends the full snapshot, so early additions are billed repeatedly and dilute attention.

**Question 2:** Your coding agent has 27 MCP tools enabled every session and spends five minutes exploring before editing. You use six tools on 80% of tasks. What is the highest-leverage change and expected savings over 30 turns?

> [!info]- Solution
> **Answer:** Move to a six-tool core profile plus a discovery meta-tool. Schema cost drops from roughly 5,000 tokens per turn to about 900 to 1,200, saving roughly `(5,000 − 1,000) × 30 ≈ 120,000` input tokens per session and reducing tool-selection confusion.
>
> **Why:** Tool schemas are injected on every turn, so trimming unused schemas compresses every request in the session.

**Question 3:** After auto-compaction, the agent reopens a file it already fixed and retries a rejected approach. Why did that happen, and what two mechanisms reduce it?

> [!info]- Solution
> **Answer:** Compaction summarized away exact line numbers, the rejected hypothesis, and file relationships. Fix it with a compact structured handoff or task state recording decisions, open items, and touched files, plus retrieval tools that return fresh exact lines on demand instead of relying on the summary.
>
> **Why:** Lossy summaries and drifting repeated compactions cannot carry precision; targeted retrieval plus durable state can.

**Question 4:** You have a 500-note Markdown vault on an 8 GB Linux host, and queries are mostly exact titles plus occasional conceptual questions. Which retrieval stack fits best, and why not a large local embedding model?

> [!info]- Solution
> **Answer:** Start with a generated note map plus SQLite FTS5 or ripgrep for titles and keywords, adding a small embedding index only if measured conceptual misses remain. A large local embedding model plus reranker can consume 1 to 2 GB or more and compete with normal work on an 8 GB host; FTS5 and maps cost only megabytes.
>
> **Why:** Retrieval choice depends on query shape and RAM budget as well as corpus size.

**Question 5:** A parent orchestrator spawns four subagents to inspect different modules of a 300-file application. How should context be shared to keep costs down and avoid duplicated searches?

> [!info]- Solution
> **Answer:** Inject each child with only the relevant slice of the structural map plus the task brief, give all children access to the same retrieval tools and shared episodic memory, and return only a compact summary from each child to the parent instead of the full transcript.
>
> **Why:** Subagents start with empty context; a compact injectable slice plus shared retrieval avoids paying to resend the parent transcript and prevents duplicate discovery.

**Question 6:** Keyword grep and a structural map achieve a 92% task hit rate. Adding an embedding reranker lifts it to 94% but doubles tokens per task and adds 1.2 GB of RAM. Should you adopt it?

> [!info]- Solution
> **Answer:** No, unless the remaining 8% of misses are high-value failures. A two-point gain that doubles token cost and consumes 1.2 GB of RAM is a poor trade; keep the cheaper stack and fix the specific miss class with a targeted index or better map generation.
>
> **Why:** Optimize tokens per solved task and measured hit rate rather than index sophistication for its own sake.

## Further investigation

- Canonical deep dive: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].
- Next chapter: [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]].
- Related production note: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]].

## Technical rigor note

> [!warning] Technical rigor note — Representative token figures
> All token counts in this chapter (4,000-token files, 5,000 schema tokens, and structural map sizes) are representative estimates for a 300-file application and depend on the tokenizer and schema verbosity. Measure with your provider's tokenizer and your own traces before quoting savings in a budget. Prompt caching discounts vary by provider and model, and cache hits still consume context window space and rate-limit budget.
