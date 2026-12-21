---
tags: [ai, agents, workflows, tool-use, memory, learning]
created: 2026-10-24
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/building-effective-agents
  - https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://www.anthropic.com/research/harness-design-long-running-apps
  - https://modelcontextprotocol.io/docs/getting-started/intro
---

# AI Agents & Agentic Workflows

> Up: [[AI/AI|AI index]] · Related tracks: [[AI/RAG/RAG|RAG & Embeddings]] · [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]

> [!summary] Core definition
> An **augmented LLM** is a language model equipped with **retrieval** ([[AI/RAG/RAG|RAG]]), **tools** (functions it can ask the runtime to execute), and **memory** (state across turns).
> - A **Workflow** orchestrates augmented LLMs and tools through **predefined code paths**.
> - An **Agent** is an augmented LLM that **dynamically directs its own control flow and tool usage in a loop** (`gather context → take action → verify ground truth → repeat`) until a task is finished.

---

## 1. Anatomy of an Agentic System

A language model by itself is a stateless function: `tokens_in → tokens_out`. It cannot open a file, query a database, or run a command. Every agentic system therefore consists of **four components around the model**:

```mermaid
flowchart LR
    U[User / Trigger] --> RT
    subgraph Host["Host Runtime (Your Application Code)"]
        RT["4. Runtime Loop<br/>Calls LLM · Parses tool requests · Enforces guardrails & max steps"]
        CTX["1. Instructions & Context<br/>System prompt · Retrieved RAG chunks · Conversation history"]
        MEM["3. State & Memory<br/>Session state · Compaction summaries · Checkpoints"]
        TLS["2. Tool Executor (e.g. MCP Client)<br/>Validates arguments · Checks permissions · Runs tool"]
    end
    RT <--> LLM["LLM<br/>(Reasoning & Next-Action Selection)"]
    CTX --> RT
    RT <--> MEM
    RT --> TLS <--> EXT[("External Environment<br/>APIs · Databases · Files · Sandboxes")]
```

1. **Instructions & Context:** System prompt, role boundaries, conversation history, and retrieved documentation ([[AI/RAG/RAG|RAG]]).
2. **Tools:** Structured capabilities the model can request (reached via [[AI/Agents/MCP|MCP]], native SDKs, or [[AI/Agents/Cloudflare Code Mode|Code Mode]]).
3. **State & Memory:** Short-term working context, compacted summaries, and persistent cross-session records.
4. **The Runtime (Harness):** The deterministic loop in your code that calls the model, pauses generation when the model emits a tool call, executes the tool against the real world, and feeds the observation back into the model's context.

---

## 2. Workflows vs. Agents: Anthropic's Taxonomy

The most common architectural mistake in AI engineering is building an open-ended autonomous agent when a deterministic workflow is faster, cheaper, and far more reliable.

> [!tip] The Golden Rule (Anthropic, *Building Effective Agents*)
> **"Find the simplest solution possible, and only increase complexity when needed."**
> 1. Start with a **single LLM call + good retrieval (RAG) + in-context examples**.
> 2. If a single call falls short, use a **deterministic multi-step workflow** where your code controls the steps.
> 3. Use an **open-ended autonomous agent loop** only when the number and sequence of steps cannot be predicted in advance from the input.

### The 5 Foundational Workflow Patterns (Code Controls the Flow)

```mermaid
flowchart LR
    subgraph P1["1. Prompt Chaining"]
        A1[Input] --> L1[LLM Step 1] --> G1{Code Gate} -->|Pass| L2[LLM Step 2] --> O1[Output]
    end
    subgraph P2["2. Routing"]
        A2[Input] --> R[LLM Router / Classifier]
        R -->|Path A| LA[Specialized Flow A]
        R -->|Path B| LB[Specialized Flow B]
    end
```

| Pattern | How It Works | When to Use It | Example |
|---|---|---|---|
| **1. Prompt Chaining** | Decompose a task into a fixed sequence of LLM calls (`Step 1 → Gate → Step 2 → Step 3`), with deterministic code checks between steps. | Tasks that cleanly split into ordered subtasks where each step is easier to verify than doing everything in one giant prompt. | 1) Extract structured entities from an incident report → 2) Validate JSON schema in code → 3) Draft customer postmortem in a target language. |
| **2. Routing** | Classify the input first (by intent, domain, or complexity) and dispatch it to a specialized prompt, toolset, or model tier. | Distinct query categories need different tools, prompts, or model sizes (handling easy queries on a fast/cheap model and hard queries on a frontier model). | Route *"How do I configure PVS?"* to the **Documentation RAG pipeline**, and *"What was September Tenant-A usage?"* to the **KPI SQL MCP pipeline**. |
| **3. Parallelization (Sectioning & Voting)** | **Sectioning:** Split independent subtasks across parallel LLM calls and merge in code.<br/>**Voting:** Run the same check multiple times and take majority/consensus. | Latency-sensitive multi-part queries, running guardrails in parallel with generation, or high-stakes safety/code review. | Run an input guardrail check and a hybrid RAG query in parallel; or decompose a comparison question into 2 parallel sub-queries. |
| **4. Orchestrator-Workers** | A central **Orchestrator LLM** analyzes the request, dynamically breaks it into subtasks, dispatches them to specialized **Worker LLMs/Subagents**, and synthesizes their outputs. | Complex tasks where the subtasks depend on the input (cannot be hardcoded), such as multi-file code changes or multi-source research. | Researching an incident across 4 different log sources: Orchestrator spawns one search worker per system and combines the findings. |
| **5. Evaluator-Optimizer** | One LLM (**Generator**) produces a draft; a second LLM or code check (**Evaluator**) scores it against explicit rubric criteria and sends feedback in a loop until it passes. | Tasks with clear, measurable quality criteria where iterative critique demonstrably improves output. | Translating or refactoring technical documentation while checking that every parameter name, citation, and Mermaid diagram remains intact. |

### Autonomous Agents (The Model Controls the Flow)

When a problem is genuinely open-ended — you cannot know in advance which tools will be needed or what the first tool call will reveal — you use an **Autonomous Agent Loop** (often called the **ReAct** pattern: *Reason + Act*):

```mermaid
flowchart LR
    U[User Task] --> G["1. Gather Context<br/>(Search / Read State)"]
    G --> A["2. Take Action<br/>(Call Tool / Run Code)"]
    A --> V["3. Verify Ground Truth<br/>(Inspect Tool Result / Errors)"]
    V -->|More steps needed<br/>& under step cap| G
    V -->|Goal met or<br/>Checkpoint reached| H[Return Answer / Ask Human]
```

**Mandatory safety controls on any autonomous loop:**
1. **Environmental ground truth at every step:** The agent must check actual tool outputs, exit codes, or validation errors rather than assuming its action succeeded.
2. **Hard stopping conditions:** Always enforce `max_iterations` (e.g. 5–10 turns), `max_tokens_budget`, and per-tool timeouts so a confused agent cannot loop forever.
3. **Human-in-the-Loop (HITL) checkpoints:** Pause the loop and require explicit user confirmation before executing irreversible, destructive, or outward-facing actions.

---

## 3. How Tool Calling Works Under the Hood & ACI Design

### The Pause-and-Resume Generation Cycle
Models do not "execute" functions. Instead, during post-training, models learn a structured syntax for requesting tool calls:

1. **Schema Injection:** The host injects available tool declarations (name, description, JSON Schema for parameters) into the system prompt prefix.
2. **Structured Emission & Stop:** When the model decides a tool is needed, it emits a structured block (e.g. `tool_use` with `id`, `name`, and `input` JSON) and finishes its turn with `stop_reason = "tool_use"`. (Models can also emit **multiple tool calls in parallel** in a single turn if the calls are independent.)
3. **Host Execution:** Your runtime intercepts the stop, validates the JSON arguments against the schema and the user's permissions, and executes the function (e.g. via an [[AI/Agents/MCP|MCP Client]]).
4. **Result Appended & Resume:** The host appends a `tool_result` message correlated by `tool_use_id` to the conversation and calls the LLM again to continue reasoning.

### Agent-Computer Interface (ACI) Engineering
Just as **Human-Computer Interaction (HCI)** determines how easily a human uses a UI, **Agent-Computer Interface (ACI)** design determines how reliably an LLM uses your tools. Anthropic's engineering findings show that **improving tool definitions often yields bigger reliability gains than changing the system prompt**:

| ACI Design Rule | Bad Tool Design (Causes Agent Failures) | Good Tool Design (High Reliability) |
|---|---|---|
| **1. Write docstrings like onboarding docs for a junior engineer** | `get_data(id, type, flag)` with no explanation of formats or edge cases. | State clearly *what* the tool does, *when* to use it (and when to use another tool instead), and the exact format of every argument (`month_yyyy_mm: "2026-09"`). |
| **2. Constrain parameters with `enum` and strong types** | `variant: string` (model guesses `"tenant-a"`, `"TenantA"`, `"Tenant_A"`). | `variant: { "type": "string", "enum": ["Tenant-A", "Tenant-B", "Tenant-C"] }` — makes invalid values impossible to emit. |
| **3. Return actionable error messages, not stack traces** | `500 Internal Server Error: KeyError 'sub_scope'` | `{"isError": true, "message": "Invalid sub_scope 'EU'. Allowed values: 'All', 'EMEA', 'Americas', 'APAC'."}` — lets the model self-correct on the next turn! |
| **4. Bound output size & paginate** | Returning 15,000 log lines in one tool result (blows up the context window). | Cap results at e.g. 50 rows / 4,000 tokens, return total count + pagination cursor, or offer filter parameters. |
| **5. Poka-yoke (mistake-proof) the interface** | Requiring relative file paths or raw SQL where a known footgun exists. | Require absolute paths; wrap fragile SQL joins inside a parameterized domain tool. |

---

## 4. Agent Memory & Context Engineering

As an agent runs across many turns or tool calls, its context window fills up. Managing what enters and leaves that window is **Context Engineering**:

```mermaid
flowchart TB
    subgraph ShortTerm["Working Context (Inside the Current Context Window)"]
        SYS[System Prompt + Tool Schemas<br/>Prompt-Cached Prefix]
        HIST[Recent Conversation Turns<br/>& Tool Results]
    end

    subgraph Overflow["When Context Fills Up (Long-Running Tasks)"]
        COMP["1. Compaction (In-Place Summary)<br/>Summarize older turns into a compact block;<br/>keep same agent session running"]
        RESET["2. Context Reset + Handoff Artifact<br/>Wipe context window completely;<br/>start fresh agent with structured state handoff"]
        SUB["3. Subagent Delegation<br/>Spawn child agent with isolated context window;<br/>only return final 300-token answer to parent"]
    end

    subgraph LongTerm["Long-Term Memory (Persisted Outside Context Window)"]
        SEM["Semantic Memory<br/>User facts, environment config, RAG docs"]
        EPI["Episodic Memory<br/>Summaries & lessons from past sessions"]
        PROC["Procedural Memory<br/>System rules, skills, saved Code Mode snippets"]
    end

    HIST --> COMP & RESET & SUB
    LongTerm <-->|Retrieved on demand| ShortTerm
```

### Key Context Engineering Patterns
1. **Subagents for Context Isolation:** When a task requires sifting through huge amounts of noisy data (e.g. searching 20 files or inspecting verbose logs), delegate that search to a **subagent**. The subagent consumes 40,000 tokens in its own isolated context window and returns only a 400-token distilled finding to the main orchestrator.
2. **Compaction vs. Context Resets:**
   - **Compaction** summarizes older messages in place when the window approaches capacity.
   - **Context Resets** clear the window completely and pass a structured **handoff artifact** (current state, completed steps, remaining checklist) to a fresh agent instance. Anthropic's research on long-running harnesses showed that when models exhibit *"context anxiety"* (prematurely wrapping up work as the context fills), a clean reset with a handoff artifact outperforms in-place compaction.
3. **Agentic Search vs. Semantic Search:**
   - **Semantic/Hybrid Search ([[AI/RAG/RAG|RAG]])** is fast (~50–200 ms) and ideal for large document corpora.
   - **Agentic Search** (letting the agent navigate folders, run `grep`/keyword filters, and follow links iteratively) is slower and costs more tokens, but is transparent, requires zero index maintenance on small file trees, and can follow multi-hop references across files. Combining both (fast hybrid search tool + targeted section-read tool) gives the best of both worlds.

> **Deep dives:** [[AI/Agents/Context Engineering and Token Economics|Context Engineering and Token Economics]] (quadratic KV-cache token growth, context rot, MCP schema tax, retrieval-mechanism selection) · [[AI/Agents/Persistent Memory, Graph Indexes, and Repo-Maps|Persistent Memory, Graph Indexes, and Repo-Maps]] (hybrid search + SQLite FTS5 episodic memory + AST repo-maps + wikilink graphs).

---

## 5. Two Layers of Tool Use: Connection Protocol vs. Execution Pattern

When designing how an agent reaches and uses tools, separate two orthogonal layers:

| Layer | Question It Answers | Main Options |
|---|---|---|
| **Connection Protocol** | *How does the runtime discover, authenticate, and talk to the tool server?* | **[[AI/Agents/MCP\|MCP (Model Context Protocol)]]**; native SDK; OpenAPI; CLI |
| **Tool-Use Pattern** | *What does the LLM emit to invoke tools?* | **Direct Tool Calls** (one JSON call per step); **[[AI/Agents/Cloudflare Code Mode\|Code Mode]]** (a sandboxed program that calls multiple tools) |

```mermaid
flowchart TB
    U[User] --> A[Agent loop]
    A <--> L[LLM]
    A --> P{Tool-use pattern}
    P -->|Direct calls: < 20 tools, 1-2 steps| T[Tool name + JSON arguments]
    P -->|Code Mode: large API or loops/aggregation| C[Generated program in sandbox]
    T --> M[MCP client]
    C --> M
    M <-->|JSON-RPC 2.0| S[MCP server]
    S --> X[API / Database / Service]
```

## Notes in This Folder

- **[[AI/Agents/MCP|MCP — Model Context Protocol]]** — The protocol in detail: Host/Client/Server architecture, JSON-RPC 2.0, `stdio` vs. Streamable HTTP, lifecycle, Tools/Resources/Prompts, OAuth 2.1 security, practical configuration (`mcp.json`), building a server, and MCP Inspector.
- **[[AI/Agents/MCP - Comunicacion Cliente-Servidor en Detalle|MCP en detalle: arquitectura y comunicaciones Cliente–Servidor]]** — Guía detallada en español sobre el flujo de mensajes JSON-RPC 2.0, autenticación, handshake vs. stateless, `tools/list`, `tools/call`, SSE y transportes (`stdio` vs. Streamable HTTP).
- **[[AI/Agents/Cloudflare Code Mode|Cloudflare Code Mode]]** — What Code Mode is, context-window math (99.9% schema token reduction on huge APIs), Dynamic Worker sandboxes, client-side vs. server-side deployment, and the durable runtime (approvals, replay, rollback, snippets).
- **[[AI/Agents/Code Mode vs MCP|Code Mode vs MCP]]** — Side-by-side comparison, what each layer owns, how they compose (including enterprise MCP portals), and a decision tree for choosing the right pattern.
- **[[AI/Agents/Agentic SDLC|Agentic SDLC — Reinventing the SDLC Around Agents]]** — Redesigning the software development lifecycle around autonomous coding agents: codebase as memory, runtime verification harnesses ("hands and eyes"), formal verification (TLA+, Alloy, Kani, Lean), the Inverted Pyramid of Constraints & rule ablation, graduated closed loops, implementation roadmap, use cases, and cost/ROI economics.
- **[[AI/Agents/Context Engineering and Token Economics|Context Engineering and Token Economics]]** — The finite attention budget: quadratic token growth across turns, prompt caching, context rot / lost-in-the-middle, the MCP tool-schema tax, and how to choose between retrieval mechanisms (hybrid search, graphs, code mode, memory).
- **[[AI/Agents/Persistent Memory, Graph Indexes, and Repo-Maps|Persistent Memory, Graph Indexes, and Repo-Maps]]** — Designing the four-layer agent context stack: hybrid search, SQLite FTS5 episodic memory, AST repo-maps and the wrapper trap, and wikilink graph indexes.

## Sources

- [Anthropic — Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents)
- [Anthropic — Building Agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)
- [Anthropic — Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [Anthropic — Harness Design for Long-Running Application Development](https://www.anthropic.com/research/harness-design-long-running-apps)
- [Model Context Protocol — Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)

Related: [[AI/AI|AI index]] · [[AI/RAG/RAG|RAG & Embeddings]] · [[AI/Agent_Evaluation/Agent_Evaluation|AI Agent Evaluation Mastery Course]]