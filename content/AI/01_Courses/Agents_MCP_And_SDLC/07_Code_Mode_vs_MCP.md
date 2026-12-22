---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Cloudflare — Code Mode engineering blog posts and Agents documentation"
  - "Model Context Protocol — Introduction and architecture documentation"
  - "Model Context Protocol Specification 2026-07-28"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]]"
tags:
  - ai
  - ai-engineering
  - agents
  - mcp
  - code-mode
  - architecture
  - comparison
  - course
created: 2026-12-22
updated: 2026-12-22
---

# 07 Code Mode vs MCP

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]] · Next: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]

**In one sentence:** MCP is the connection protocol and Code Mode is the tool-use programming model layered on top, so the decision is not which one wins but which interaction mode fits each task and how the two compose in production.

## Chapter objective

By the end of this chapter you will be able to:

- Separate what MCP owns from what Code Mode owns across discovery, transport, sequencing, sandboxing, and approval.
- Choose between direct MCP and Code Mode using catalog size, step count, approval needs, and client constraints.
- Explain the three composition patterns: server-side Code Mode, client-side Code Mode, and MCP portals with Code Mode.
- Design a hybrid agent architecture that uses direct calls for sensitive single actions and Code Mode for large multi-step workflows.

## Prerequisites

- [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]] and [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]] for the protocol layer.
- [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]] for sandboxing, durable approvals, and token math.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] for canonical mechanics.

## Guided walkthrough

### The one-sentence framing

**MCP gives the agent a standardized capability graph; Code Mode gives it a programming language to traverse that graph.** Or: MCP is the USB-C port, and Code Mode is writing a script that uses the device. The layers are independent, so you can use MCP with direct calls, Code Mode over MCP, Code Mode without MCP, or MCP without Code Mode.

```mermaid
flowchart TB
    U["User"] --> A["Agent loop"]
    A <--> L["LLM"]
    A --> P{"Tool-use pattern"}
    P -->|"Direct tool calls"| D["Tool name and JSON args"]
    P -->|"Code Mode"| C["Generated program"]
    D --> M["MCP client"]
    C --> M
    M <-->|"JSON-RPC over stdio or Streamable HTTP"| S["MCP server"]
    S --> X["External API or data"]
```

### Side-by-side comparison

| Dimension | MCP | Code Mode |
|---|---|---|
| **What it is** | Open protocol connecting AI apps to tools, resources, and prompts | Pattern where the model writes code against typed tools in a sandbox |
| **Layer** | Connection, discovery, authorization, message format | Orchestration, execution, context management |
| **Model emits** | Tool name plus JSON arguments | A JavaScript or TypeScript async function |
| **Unit of work** | One tool call per step, with some parallel calls | One program containing many tool calls |
| **Discovery** | `tools/list` and similar; schemas loaded up front | Progressive `search` and `describe`, or code over a spec |
| **Context cost** | Grows with tool schema count and size | Small fixed tool surface; code and result tokens still apply |
| **Intermediate results** | Each returns to the model before the next call | Stay in the sandbox; only final value returns |
| **Control flow** | Model chooses next call after each result | Program can loop, branch, paginate, aggregate, chain |
| **Authorization** | OAuth 2.1 or local permissions; server holds credentials | Same auth; credentials injected outside sandbox |
| **Audit** | Tool calls and results logged by host or server | Execution log with code, calls, arguments, approvals, replay |
| **Client support** | Broad across chat apps, IDEs, and agent frameworks | Server-side works with any MCP client; client-side needs runtime support |
| **Best for** | Simple tasks, small tool sets, interoperability, standard auth | Large APIs, multi-step workflows, loops, data shaping, recipes |

### Who owns what

The ownership table settles most "which one wins" debates. MCP owns how the client connects, how tools are described and discovered, how authentication works, and how calls are transported. Code Mode owns what the model outputs, how multiple calls are sequenced, where intermediate data lives, sandboxing, and approvals. Both leave human consent UI to the host, with runtime hooks from Code Mode.

### Decision walkthrough

```mermaid
flowchart TD
    A["Need an external capability"] --> B{"Is there an MCP server?"}
    B -->|"Yes"| C{"One or two simple calls?"}
    B -->|"No"| D["Wrap API as MCP server or use native SDK tool"]
    C -->|"Yes"| E["Direct MCP tool calls"]
    C -->|"No"| F{"Large catalog or multi-step logic?"}
    F -->|"Yes"| G["Code Mode over MCP"]
    F -->|"No"| E
    G --> H{"Do you control the server?"}
    H -->|"Yes"| I["Server-side Code Mode: search and execute"]
    H -->|"No"| J["Client-side Code Mode: wrap MCP tools"]
    G --> K{"Side effects need approval?"}
    K -->|"Yes"| L["Durable runtime: pause, approve, replay, rollback"]
    K -->|"No"| M["One-shot sandbox is enough"]
```

Rules of thumb: fewer than about 20 tools and a one-shot task favor direct MCP; hundreds or thousands of endpoints, loops, pagination, batch operations, and aggregation favor Code Mode; server-side Code Mode minimizes client changes; client-side Code Mode fits when you own the agent and want to wrap existing servers; writes, payments, deletions, and external messages need approvals and the durable runtime when available; a single sensitive action may be easier to reason about as a direct call with confirmation.

### How they compose

1. **Server-side Code Mode.** The Cloudflare API server is still an MCP server speaking JSON-RPC and OAuth, responding to `tools/list` and `tools/call`, but it exposes `search` and `execute`. Any MCP client can use it without knowing Code Mode exists.
2. **Client-side Code Mode.** The agent fetches `tools/list`, converts schemas into a TypeScript API, gives the model one `codemode` tool, and executes generated code in its own sandbox while routing RPC calls back to MCP servers.
3. **MCP server portals with Code Mode.** A portal in front of many MCP servers collapses them into `portal_codemode_search` and `portal_codemode_execute` when enabled. One published example reduced four internal servers from 52 tools and about 9,400 tokens to 2 tools and about 600 tokens, a 94% reduction, with cost roughly fixed as servers are added. MCP becomes a capability space you query instead of a catalog you load.

> [!question]- Think first: Why does server-side Code Mode work with an unmodified MCP client while client-side Code Mode does not?
> In server-side mode the client only sees two ordinary tools and the server does all sandboxing; in client-side mode the agent host must fetch schemas, generate the TypeScript API, run the sandbox, and route RPC calls, so the client needs SDK or runtime support.

### Cost trade-offs and misconceptions

| Scenario | Direct MCP | Code Mode |
|---|---|---|
| API with 2,500+ endpoints | 2,594 tools, about 1.17M tokens | 2 core tools plus helpers, about 1.1K tokens |
| Portal with 4 MCP servers | 52 tools, about 9,400 tokens | 2 tools, about 600 tokens |
| Single weather lookup | One small schema and one call | Code generation plus sandbox overhead; direct usually wins |
| 20-page API report | 20 round trips; model sees every page | One program; model sees the final table |

Code Mode wins when the catalog is large or the workflow is multi-step; direct MCP wins when the task is small and the tool set simple. Common misconceptions: Code Mode does not replace MCP, because server-side Code Mode is an MCP server and client-side consumes MCP servers; MCP is not "just a tool," it is a protocol covering resources, prompts, notifications, and authorization; Code Mode is not a general code interpreter but a limited typed-tool orchestrator; it is not always cheaper and not automatically safer just because the model writes code. Security issues around malicious servers, prompt injection, over-broad tokens, and shadow servers are governance and trust problems that sandboxing only partly reduces.

## Practical application

### Hybrid architecture appendix

Most production agents will use both patterns and choose per task. A useful architecture looks like this:

```text
User
  -> Agent loop
    -> LLM
      -> direct tool call (simple or sensitive action)
      -> Code Mode program (large or multi-step workflow)
        -> MCP client
          -> MCP server or portal
            -> external APIs
```

Recommended baseline:

1. Use MCP to connect to a governed set of servers with standard auth and discovery.
2. Layer server-side or client-side Code Mode where context or multi-step composition demands it.
3. Require approvals for side effects, backed by an execution log.
4. Keep direct tool calls for simple, high-stakes actions where discrete confirmation is clearer.

Exercise: take three real agent tasks — a single record lookup, a 30-zone DNS audit, and a destructive cleanup — and assign each to direct MCP, Code Mode with a read-only sandbox, or direct MCP with explicit confirmation. Explain where the approval gate sits, what the model sees after the call, and which audit record proves what ran. A correct plan keeps the destructive action outside generated code unless the runtime enforces pause, approval, replay, and compensation.

## Active recall

**Question 1:** Which layer owns authentication, and which owns approvals for side effects?

> [!info]- Solution
> **Answer:** MCP owns connection, discovery, authentication, and transport. Code Mode owns what the model outputs, call sequencing, intermediate data location, sandboxing, and approvals in the durable runtime. The host owns the user consent UI in both.
>
> **Why:** These layers are orthogonal; Code Mode reuses MCP's authorization instead of replacing it.

**Question 2:** When should a single sensitive write use direct MCP rather than Code Mode?

> [!info]- Solution
> **Answer:** When the action is one or two simple calls and a discrete confirmation prompt is easier to reason about than generated code. Large catalogs, loops, or multi-step workflows justify Code Mode, preferably with the durable runtime's approval flow.
>
> **Why:** Code Mode adds code-generation and sandbox complexity; simple high-stakes actions gain clarity from a single explicit call and prompt.

**Question 3:** How does an MCP portal with Code Mode change cost as more upstream servers are added?

> [!info]- Solution
> **Answer:** The portal collapses all upstream tools into `portal_codemode_search` and `portal_codemode_execute`, so the always-loaded schema cost stays roughly fixed instead of growing with every server. In the published example, four servers dropped from 52 tools and about 9,400 tokens to 2 tools and about 600 tokens.
>
> **Why:** The catalog moves behind progressive discovery inside the portal sandbox, leaving a small fixed tool surface in the client context.

**Question 4:** Why does Code Mode "not replace MCP"?

> [!info]- Solution
> **Answer:** Server-side Code Mode is itself an MCP server speaking JSON-RPC over MCP transports and exposing ordinary tools; client-side Code Mode consumes MCP servers through an MCP client. MCP remains the connection, discovery, and authorization layer.
>
> **Why:** The two operate at different layers: protocol plumbing versus the model's execution pattern.

**Question 5:** A team says "MCP is insecure, so we will switch to Code Mode." What is wrong with that reasoning?

> [!info]- Solution
> **Answer:** Code Mode reduces some blast radius with no direct egress, no credentials in generated code, and approvals for writes, but it does not make a malicious server trustworthy. It can still call every exposed tool with arbitrary valid arguments and return sensitive final results to the model.
>
> **Why:** MCP security problems are mainly trust, scoping, injection, and governance issues; review, allowlists, least-privilege tokens, approvals, and logging are still required.

## Further investigation

- Canonical MCP deep dive: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]].
- Canonical Code Mode deep dive: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]].
- Return to the course overview: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] or the master map [[AI/00_MOCs/MOC_AI|AI Engineering MOC]].

## Technical rigor note

> [!warning] Technical rigor note — Superseded MCP spec reference
> The original comparison note cited the MCP architecture page for specification `2025-06-18`. That revision is superseded by the `2026-07-28` stateless baseline, which removes the mandatory `initialize` handshake and `Mcp-Session-Id`, adds per-request `_meta` and required HTTP headers, introduces `server/discover` and `subscriptions/listen`, and deprecates Roots, Sampling, and Logging. The layer comparison in this chapter remains valid, but protocol details, client discovery behavior, and security features should always be checked against the current specification rather than the `2025-06-18` architecture page.
