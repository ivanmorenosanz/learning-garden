---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Lost in the Middle: How Language Models Use Long Contexts (Liu et al., 2023)"
  - "MemGPT: Towards LLMs as Operating Systems (Packer et al., 2023)"
  - "Cognitive Architectures for Language Agents (Sumers et al., 2023)"
  - "Anthropic Engineering, Effective Context Engineering for AI Agents"
  - "Anthropic Engineering, Building Effective Agents"
  - "Model Context Protocol Specification 2026-07-28"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]]"
tags:
  - ai
  - ai-engineering
  - context-engineering
  - token-economics
  - prompt-caching
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 02 — Context Engineering

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Theme: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents#Theme 1 — Agent-native delivery and context engineering|Theme 1 — Agent-native delivery and context engineering]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 — Agentic SDLC]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 — Persistent Memory and Repo Maps]]

> [!abstract] Abstract
> Because a language model is stateless across API calls, every agent turn re-sends the system prompt, tool schemas, memory files, prior messages, and every earlier tool result, so a single early file read is billed repeatedly for the rest of the session and its cost grows quadratically in turn count. Increasing the payload is not a free accuracy gain: controlled long-context evaluations show that language models use information position-sensitively and degrade when relevant facts fall in the middle of the prompt [1]. Auto-compaction and static memory files partially address the overflow, but lossy summaries drop exact identifiers and rejected hypotheses while static files accumulate fixed cost and staleness, which is why operating-system-style paging and live retrieval are preferred [2][3]. This chapter derives the turn-accounting math, diagnoses context rot and the MCP tool-schema tax, and gives a decision procedure for selecting retrieval mechanisms under token, latency, and RAM constraints.

**In one sentence:** Context engineering is the discipline of deciding what enters the model's context window, what stays out, and what is retrieved on demand so every turn is cheaper, sharper, and focused on the task.

**If you remember only one thing:** Every early token is retransmitted on every later turn, so retrieve exact slices on demand and keep the always-loaded prefix small, stable, and cache-friendly.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]] for the complete formulas, caching details, and reference tables.
- [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 — Agentic SDLC]] for how verification evidence reduces the context you need to keep.
- Basic understanding of how a chat completion request carries a system prompt, messages, and tool schemas.

> [!info] New to context engineering?
> Picture a small desk where only the papers currently on top can be read. Before each decision, an assistant must copy onto the desk the instruction manual, every tool's reference sheet, the notes file, and every sheet of working so far — the desk is wiped clean between steps. Prenumerating everything is expensive and buries the one relevant page; the skill is choosing a tiny permanent reference, keeping exact papers in a filing cabinet, and placing only the pages the current decision needs on the desk.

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

*Figure 1: The stateless request snapshot rebuilt on every agent turn. The model sees only the current payload; any addition to history is re-sent and re-billed on all later turns [1][2].*

## 1. The snapshot is rebuilt every turn

A model is stateless: it sees only the full text payload sent on the current request. The runtime resends the system prompt, every registered tool schema, static memory files, all previous messages, and every tool result on each turn.

> [!note] Formal definition — Compounding context cost
> Suppose a session adds $k$ new tokens of history per turn and runs for $N$ turns without truncation. The total input tokens spent on those incremental additions is
> $$C(N, k) = \sum_{t=1}^{N-1} t \cdot k = k \cdot \frac{N(N-1)}{2}$$
> where each turn $t$ re-sends the $t$ previously added blocks.

- $k$: tokens appended per turn (a file read, tool result, or assistant message).
- $N$: total number of turns in the session.
- $t$: number of prior turns still present in the payload at turn $t+1$.
- $C(N,k)$: cumulative input tokens attributable to the appended blocks, excluding the fixed prefix.

**Worked example.** A 4,000-token file read on turn 2 followed by 20 more turns costs $4{,}000 \times 20 = 80{,}000$ input tokens. Three such reads cost 240,000 tokens. If a session adds $k = 4{,}000$ tokens per turn for $N = 21$ turns, the formula gives $4{,}000 \times \frac{21 \cdot 20}{2} = 4{,}000 \times 210 = 840{,}000$ tokens. Prompt caching discounts the billed price for an unchanged prefix, but cached tokens still occupy the window, count toward rate limits, and dilute attention.

**Bad:** Dumping an 800-line config file into context "just in case" on turn 2 and letting it ride for 20 more turns.

**Good:** Reading a 40-line slice of the specific config keys required by the current step, or sending a 300-token summary and keeping a handle to the full file.

> [!question]- Think first: Why does editing an earlier message hurt more than appending a new tool result?
> **Solution:** Appending preserves the cached prefix, while editing, compacting, or changing the tool list breaks the cache from the edit point onward and re-bills the tail at full price. The full mechanics are in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].

## 2. More context can make the model worse

Attention is a finite weighted mechanism, not a database lookup. **Context rot** and the **lost-in-the-middle** effect describe how facts near the start and end of a long prompt are recalled more reliably than facts buried in the middle [1]. When the window fills with logs, duplicate reads, and stale plans, the agent re-reads files, edits around functions, repeats searches, and follows outdated plans. A 40-line read of the right function beats an 800-line full-file dump even when both fit.

> [!note] Formal definition — Attention dilution ratio
> If $r$ relevant tokens are mixed among $T$ total tokens, the relevant fraction is $\rho = r / T$. Because attention weights normalize over all positions in the window, adding irrelevant tokens lowers $\rho$ and spreads probability mass away from the tokens that matter, while the position-sensitive recall curve further penalizes tokens near the center of the window [1].

- $r$: tokens that actually matter to the current decision.
- $T$: total tokens in the prompt.
- $\rho$: signal density; halving $\rho$ doubles the competing context.
- Position penalty: recall is lowest for facts near the middle of the prompt.

## 3. Compaction and static memory are partial fixes

Auto-compaction keeps the gist but drops exact line numbers, rejected hypotheses, call relationships, and precise error messages; repeated summaries also drift. A static `AGENTS.md` or `MEMORY.md` is always loaded and always stale, costs a fixed tax on every turn, accumulates contradictions, and cannot record fresh session facts [2][3]. MemGPT frames this as an operating-system paging problem: the context window is main memory and durable state lives outside it, retrieved in explicit pages [2].

| Mechanism | Preserves | Loses | Token behavior |
|---|---|---|---|
| Auto-compaction | Progress and intent | Line numbers, rejected hypotheses, exact errors | Shrinks once, then grows again |
| Static memory file | Stable project rules | Session facts and fresh discoveries | Fixed tax every turn; goes stale |
| Live retrieval plus compact state | Exact slices and current state | Needs an index and search tool | Pay only for the retrieved slice |

*Table 1: Compaction, static memory, and live retrieval compared. Retrieval plus a compact structured state preserves precision without paying a fixed stale tax [2][3].*

> [!question]- Think first: After auto-compaction the agent reopens a file it already fixed and retries a rejected approach. Why did that happen, and what two mechanisms reduce it?
> **Solution:** Compaction summarized away exact line numbers, the rejected hypothesis, and file relationships. Fix it with a compact structured handoff or task state recording decisions, open items, and touched files, plus retrieval tools that return fresh exact lines on demand instead of relying on the summary.

## 4. The MCP tool-schema tax

Every registered tool arrives as a JSON Schema in the system prompt on every turn. Four always-on MCP servers with 27 tools can cost about 5,000 tokens per turn; a six-tool core profile costs about 900 to 1,200 tokens. Over 30 turns that is roughly 150,000 input tokens versus 27,000, even though the agent could discover the remaining tools on demand. Tool exposure is a billing and attention decision, not a free capability list.

| Exposure strategy | Schema tokens per turn | Best fit | Main risk |
|---|---|---|---|
| All servers always loaded | 5,000 to 12,000+ | Tiny catalogs, stable workflows | Token tax and selection confusion |
| Lean core plus discovery tool | 800 to 1,400 | General coding agents | One extra discovery turn |
| Code mode or search-and-execute | 300 to 1,200 | Large APIs, batch workflows | Sandbox setup complexity |
| Task-aware tool loading | 600 to 1,500 | Task-specific pipelines | Bad task-to-tool routing |

*Table 2: MCP tool-exposure strategies. Schema tokens compound across every turn of the session, so cutting unused schemas compresses the whole trajectory [3].*

**Worked example.** With 27 tools at 5,000 tokens per turn for 30 turns, schema input is $5{,}000 \times 30 = 150{,}000$ tokens. With a 6-tool core at 1,000 tokens per turn, it is $1{,}000 \times 30 = 30{,}000$ tokens, a saving of $120{,}000$ tokens per session before cache discounts and a smaller selection surface for the model.

> [!question]- Think first: You use 6 of 27 tools on 80% of tasks. Where should you cut first?
> **Solution:** Keep the six common verbs always loaded and expose the rest through a discovery or code-mode meta-tool. This removes both schema tokens and selection confusion, as detailed in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].

## 5. Structural maps change the first move

Tool selection reads the prompt, matches verbs and nouns to tool descriptions, weighs argument fit and risk, emits a call or parallel batch, reads the observation, and repeats. A bare task forces an exploration tax (`glob → grep → full read → grep`); a compact 2,000-token structural map points directly to the two files and line ranges that matter. The map works best when it is generated, compact, and current, which leads into the repo-map and memory layers of the next chapter.

```mermaid
flowchart LR
    Q["User task"] --> MAP["Compact structural map<br/>2,000 tokens, file and symbol locations"]
    MAP --> SLICE["Targeted slice reads<br/>40 to 200 lines"]
    SLICE --> ACT["Edit and verify"]
    Q -.->|"Without map: exploration tax"| TAX["glob, grep, full read, grep again"]
    TAX -.-> SLICE
```

*Figure 2: A generated structural map replaces blind exploration with a direct first move, cutting both turn count and token footprint [2][3].*

## 6. Choosing a retrieval mechanism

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

*Figure 3: A decision procedure for selecting a retrieval mechanism from corpus size, query shape, and available memory. Every path ends with a targeted read to confirm the retrieved slice [1][2].*

Measure two numbers before and after any change: hit rate on a fixed set of real tasks and tokens spent per solved task. A two-point hit-rate gain that doubles tokens per task and adds 1.2 GB of RAM is a regression. Full comparison tables and query guidance live in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].

> [!question]- Think first: Subagents start with empty context. How should a parent split work across four children without duplicating searches or resending the transcript?
> **Solution:** Inject each child with only the relevant slice of the structural map plus the task brief, give all children access to the same retrieval tools and shared episodic memory, and return only a compact summary from each child to the parent instead of the full transcript.

## 7. Practical application — measure a session's early-read cost

Estimate your own session cost with a simple token log from an agent transcript.

```bash
# Count lines and approximate tokens of a large tool output captured in a transcript.
wc -l transcript.log
python3 -c "lines=open('transcript.log').read().splitlines(); print('approx_tokens:', sum(len(l)//4 for l in lines))"
```

Then find a large early tool result and compute `tokens × remaining_turns`. A correct outcome is a concrete number showing why that output should have been summarized, filtered, or read as a slice. If the number is tiny compared with the fixed system prompt and tool schemas, you have found the next optimization target instead.

> [!warning] Technical rigor note — Representative token figures
> All token counts in this chapter (4,000-token files, 5,000 schema tokens, and structural map sizes) are representative estimates for a 300-file application and depend on the tokenizer and schema verbosity. Measure with your provider's tokenizer and your own traces before quoting savings in a budget. Prompt caching discounts vary by provider and model, and cache hits still consume context window space and rate-limit budget. Long-context degradation is well supported [1], but exact recall curves depend on model, task, and prompt layout.

## Key takeaways

- A stateless model re-reads the entire payload every turn; incremental history grows input cost as $k \cdot N(N-1)/2$, not linearly.
- Prompt caching reduces price, not window occupancy, rate-limit consumption, or attention dilution.
- Long context is position-sensitive: relevant facts in the middle of a long prompt are recalled less reliably [1].
- Auto-compaction loses exact identifiers and rejected hypotheses; static memory files pay a fixed tax and go stale, so live retrieval plus compact state is preferred [2][3].
- Tool schemas are a per-turn tax: trim always-on catalogs to a lean core and discover or generate tool access on demand.
- A compact structural map converts exploration into a direct first move at roughly 2,000 tokens.
- Choose retrieval by corpus size, query shape, churn, and RAM; add embeddings only when measured conceptual misses justify the memory.

## Chapter exam

Pass bar: answer **6 of 8** correctly without peeking, then log your result in [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00_Study_Plan]].

### Question 1

An agent reads a 5,000-token configuration file on turn 3 of a 25-turn session and never references it again. Roughly how many input tokens does that read cost across the rest of the session, and what should you have done instead?

> [!success]- Show solution
> **Answer:** It is resent on the remaining 22 turns: $5{,}000 \times 22 = 110{,}000$ input tokens, less with cache hits but still filling window space and competing for attention. Retrieve only the needed keys, a 300-token summary, or keep the file out of context until a decision depends on it.
>
> **Why:** Every turn resends the full snapshot, so early additions are billed repeatedly and dilute attention.

### Question 2

Your coding agent has 27 MCP tools enabled every session and spends five minutes exploring before editing. You use six tools on 80% of tasks. What is the highest-leverage change and expected savings over 30 turns?

> [!success]- Show solution
> **Answer:** Move to a six-tool core profile plus a discovery meta-tool. Schema cost drops from roughly 5,000 tokens per turn to about 900 to 1,200, saving roughly $(5{,}000 - 1{,}000) \times 30 = 120{,}000$ input tokens per session and reducing tool-selection confusion.
>
> **Why:** Tool schemas are injected on every turn, so trimming unused schemas compresses every request in the session.

### Question 3

After auto-compaction, the agent reopens a file it already fixed and retries a rejected approach. Why did that happen, and what two mechanisms reduce it?

> [!success]- Show solution
> **Answer:** Compaction summarized away exact line numbers, the rejected hypothesis, and file relationships. Fix it with a compact structured handoff or task state recording decisions, open items, and touched files, plus retrieval tools that return fresh exact lines on demand instead of relying on the summary.
>
> **Why:** Lossy summaries and drifting repeated compactions cannot carry precision; targeted retrieval plus durable state can.

### Question 4

You have a 500-note Markdown vault on an 8 GB Linux host, and queries are mostly exact titles plus occasional conceptual questions. Which retrieval stack fits best, and why not a large local embedding model?

> [!success]- Show solution
> **Answer:** Start with a generated note map plus SQLite FTS5 or ripgrep for titles and keywords, adding a small embedding index only if measured conceptual misses remain. A large local embedding model plus reranker can consume 1 to 2 GB or more and compete with normal work on an 8 GB host; FTS5 and maps cost only megabytes.
>
> **Why:** Retrieval choice depends on query shape and RAM budget as well as corpus size.

### Question 5

A parent orchestrator spawns four subagents to inspect different modules of a 300-file application. How should context be shared to keep costs down and avoid duplicated searches?

> [!success]- Show solution
> **Answer:** Inject each child with only the relevant slice of the structural map plus the task brief, give all children access to the same retrieval tools and shared episodic memory, and return only a compact summary from each child to the parent instead of the full transcript.
>
> **Why:** Subagents start with empty context; a compact injectable slice plus shared retrieval avoids paying to resend the parent transcript and prevents duplicate discovery.

### Question 6

Keyword grep and a structural map achieve a 92% task hit rate. Adding an embedding reranker lifts it to 94% but doubles tokens per task and adds 1.2 GB of RAM. Should you adopt it?

> [!success]- Show solution
> **Answer:** No, unless the remaining 8% of misses are high-value failures. A two-point gain that doubles token cost and consumes 1.2 GB of RAM is a poor trade; keep the cheaper stack and fix the specific miss class with a targeted index or better map generation.
>
> **Why:** Optimize tokens per solved task and measured hit rate rather than index sophistication for its own sake.

### Question 7

A session adds $k = 2{,}000$ tokens per turn for $N = 11$ turns, and the fixed prefix is 6,000 tokens per turn. Compute the incremental history cost and the total input bill for the session.

> [!success]- Show solution
> **Answer:** Incremental history cost is $2{,}000 \times \frac{11 \cdot 10}{2} = 2{,}000 \times 55 = 110{,}000$ tokens. The fixed prefix is sent on all 11 turns: $6{,}000 \times 11 = 66{,}000$ tokens. Total is $176{,}000$ input tokens before cache discounts.
>
> **Why:** The fixed prefix scales linearly in $N$ while appended history scales quadratically; both are billed on every request.

### Question 8

Why does editing a message near the start of a long conversation erase more prompt-cache savings than appending a new tool result?

> [!success]- Show solution
> **Answer:** Prefix caching reuses the unchanged prefix; an edit at an early position invalidates the cache from that point to the end of the prompt, forcing the entire tail to be re-billed at full price. Appending keeps all earlier cached tokens valid.
>
> **Why:** Cache validity is tied to exact prefix match, so mutations near the start have the largest invalidated suffix.

## References

[1] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Shows that language models use long contexts position-sensitively and degrade when relevant information sits in the middle.

[2] Charles Packer, Sarah Wooders, Kevin Lin et al. (2023). *MemGPT: Towards LLMs as Operating Systems.* arXiv:2310.08560. https://arxiv.org/abs/2310.08560 — Frames context management as an operating-system paging problem over a finite main-memory window and external storage.

[3] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Separates working memory from episodic and semantic stores and formalizes retrieval into the working context.

[4] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Companion book covering agent memory architectures and context engineering.

**Next chapter:** Context budgeting explains why the agent cannot hold all knowledge at once; move to [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 — Persistent Memory and Repo Maps]] to build the external memory stack it retrieves from.
