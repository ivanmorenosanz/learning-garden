---
tags: [mcp, code-mode, cloudflare, ai, agents, comparison, learning]
created: 2026-10-24
updated: 2026-10-24
source:
  - https://blog.cloudflare.com/code-mode/
  - https://blog.cloudflare.com/code-mode-mcp/
  - https://blog.cloudflare.com/enterprise-mcp/
  - https://developers.cloudflare.com/agents/tools/codemode/
  - https://developers.cloudflare.com/agents/model-context-protocol/codemode/
  - https://modelcontextprotocol.io/docs/getting-started/intro
  - https://modelcontextprotocol.io/specification/2025-06-18/architecture
---

# Code Mode vs MCP

> Up: [[AI/Agents/Agents|AI Agents]]

> [!summary] The short answer
> **MCP is a protocol. Code Mode is a tool-use pattern.**
> They operate at different layers, solve different problems, and usually work best together. MCP standardizes *how* an agent reaches tools; Code Mode changes *what the model emits* to use them.

## The one-sentence framing

> **MCP gives the agent a standardized capability graph. Code Mode gives it a programming language to traverse that graph.**

A second framing that helps:

> **MCP is the USB-C port. Code Mode is writing a script that uses the device.**
> USB-C does not care whether you send one command or a thousand. Code Mode is about the thousand.

## The stack: where each one lives

```mermaid
flowchart TB
    U[User] --> A[Agent loop]
    A <--> L[LLM]

    A --> P{Tool-use pattern}
    P -->|Direct tool calls| D[Tool name + JSON arguments]
    P -->|Code Mode| C[Generated program]

    D --> M[MCP client]
    C --> M

    M <-->|JSON-RPC over stdio / Streamable HTTP| S[MCP server]
    S --> X[External API / data / service]

    subgraph Legend[What each box owns]
        P2[Pattern: how the model expresses work]
        M2[Protocol: how the runtime reaches the tool]
        S2[Server: what capabilities exist]
    end
```

The layers are independent:

- You can use **MCP with direct tool calls** (the common case today).
- You can use **Code Mode over MCP** (Cloudflare's hosted server, Agents SDK).
- You can use **Code Mode without MCP** (wrap OpenAPI or native SDK tools directly).
- You can use **MCP without Code Mode** (classic `tools/list` + `tools/call`).

## Side-by-side comparison

| Dimension | **MCP** | **Code Mode** |
| --- | --- | --- |
| **What it is** | An open protocol for connecting AI apps to tools, resources, and prompts. | A pattern where the model writes code against typed tools; a sandbox executes it. |
| **Layer** | Connection, discovery, authorization, message format. | Orchestration, execution, context management. |
| **What the model emits** | A tool name + JSON arguments. | A JavaScript/TypeScript async function (or a code string). |
| **Unit of work** | One tool call per step (some hosts allow several parallel calls). | One program that can contain many tool calls. |
| **Discovery** | `tools/list`, `resources/list`, `prompts/list`; schemas are usually loaded up front and can change at runtime. | Progressive: `search`/`describe`, or code over an OpenAPI spec; load only what is needed. |
| **Context cost** | Proportional to the number and size of tool schemas. Large APIs can consume the whole window. | Small fixed tool surface (e.g., ~1,100 tokens for the Cloudflare API). Code and result tokens still apply. |
| **Intermediate results** | Each result returns to the model before the next call. | Stay inside the sandbox; only the final value returns. |
| **Control flow** | The model decides the next call after seeing each result. | The program can loop, branch, paginate, aggregate, and chain calls. |
| **Execution location** | The MCP server (local subprocess or remote service). | A sandbox isolate on the client or the server, depending on the deployment. |
| **Authorization** | OAuth 2.1 for remote servers, local process permissions for stdio; server holds upstream credentials. | Same authorization; credentials are injected outside the sandbox, so generated code never sees them. |
| **Security boundary** | Server trust, token audience, human consent, input validation. | Sandbox isolation, no direct egress, bindings-only access, approvals for writes. |
| **Audit** | Tool calls and results can be logged by host/server. | Execution log with code, connector calls, arguments, results, approvals, replay. |
| **Client support** | Broad: Claude, ChatGPT, VS Code, Cursor, many agent frameworks. | Server-side works with any MCP client; client-side needs SDK/runtime support. |
| **Maturity** | Widely adopted standard with a versioned spec. | Newer; Cloudflare's implementation is experimental. |
| **Best for** | Simple tasks, small tool sets, interoperability, standard auth. | Large APIs, multi-step workflows, loops/batches, data shaping, reusable recipes. |
| **Main weakness** | Context bloat; chatty multi-step work; tool-selection errors. | Code-generation errors; sandbox/runtime complexity; less mature; harder to reason about for simple tasks. |
| **Relationship** | The plumbing. | A programming model on top of the plumbing. |

## What each layer owns

| Concern | MCP owns it? | Code Mode owns it? |
| --- | --- | --- |
| How the client connects to the server | ✅ | ❌ |
| How tools are described and discovered | ✅ | Partly — Code Mode changes *when* and *how much* is discovered |
| How authentication works | ✅ | ❌ (it reuses the same auth) |
| How a tool call is transported | ✅ | ❌ |
| What the model outputs | ❌ | ✅ |
| How multiple calls are sequenced | ❌ | ✅ |
| Where intermediate data lives | ❌ | ✅ |
| Sandboxing generated code | ❌ | ✅ |
| Approvals for side effects | ❌ | ✅ (durable runtime) |
| Human consent UI | Host's job | Host's job, with runtime hooks |

This table is the cleanest way to avoid the "which one wins?" framing. They are not in the same competition.

## How they compose

### 1. Server-side Code Mode: an MCP server that exposes code tools

The Cloudflare API server is still an MCP server. It speaks JSON-RPC, uses OAuth, and responds to `tools/list` and `tools/call`. It simply exposes:

- `search` — code against the OpenAPI spec;
- `execute` — code against the authenticated API.

Any MCP client can use it without knowing what Code Mode is. The client sees two tools; the server does the sandboxing.

```mermaid
sequenceDiagram
    participant C as Any MCP client
    participant S as Cloudflare MCP server
    participant W as Worker isolate
    participant API as Cloudflare API
    C->>S: tools/call search { code }
    S->>W: run code against spec
    W-->>S: matching endpoints
    S-->>C: result
    C->>S: tools/call execute { code }
    S->>W: run code with cloudflare.request()
    W->>S: request
    S->>API: authenticated call
    API-->>S: data
    S-->>W: data
    W-->>S: final value
    S-->>C: result
```

This is the "zero client changes" deployment. It is why server-side Code Mode is attractive for public or shared servers.

### 2. Client-side Code Mode: an MCP client that wraps tools in code

The agent fetches the MCP server's `tools/list`, converts the schemas into a TypeScript API, and gives the model one `codemode` tool. The MCP protocol is unchanged; the client just uses it differently.

```mermaid
sequenceDiagram
    participant L as LLM
    participant A as Agent host
    participant W as Worker isolate
    participant S as MCP server
    L->>A: call codemode { code }
    A->>W: execute generated code
    W->>A: RPC: github.list_issues()
    A->>S: MCP tools/call list_issues
    S-->>A: result
    A-->>W: result
    W-->>A: final value + logs
    A->>L: tool result
```

This is the "your agent, your sandbox" deployment. It is useful when you already have an agent runtime and want to reduce context without changing every MCP server.

### 3. MCP server portals with Code Mode

An enterprise may have many MCP servers. A **portal** sits in front of them and normally exposes every upstream tool. With Code Mode enabled (for example, `?codemode=search_and_execute`), the portal collapses them into two tools:

- `portal_codemode_search` — discover tools across all upstream servers;
- `portal_codemode_execute` — call them through a `codemode` proxy.

Cloudflare's published example: four internal MCP servers, **52 tools**, ~**9,400 tokens** of definitions. With Code Mode: **2 tools**, ~**600 tokens**, a **94% reduction** — and the cost stays roughly fixed as more servers are added.

This is the pattern that makes Code Mode strategically interesting beyond one API: it turns MCP from "a catalog you load" into "a capability space you query."

## Cost examples

| Scenario | Direct MCP | Code Mode |
| --- | --- | --- |
| Cloudflare API (2,500+ endpoints) | 2,594 tools, ~1.17M tokens | 2 core tools (+ helpers), ~1.1K tokens (~99.9% less) |
| Portal with 4 MCP servers | 52 tools, ~9,400 tokens | 2 tools, ~600 tokens (~94% less) |
| Weather lookup (1 tool, 1 call) | 1 small schema, one call | Code generation + sandbox overhead; direct likely wins |
| 20-page API report | 20 round trips; model sees every page | One program; model sees the final table |

The lesson is not "Code Mode is always cheaper." It is:

> **Code Mode wins when the catalog is large or the workflow is multi-step. Direct MCP wins when the task is small and the tool set is simple.**

## Decision guide

```mermaid
flowchart TD
    A[Need an external capability] --> B{Is there an MCP server for it?}
    B -->|Yes| C{Is the task one or two simple calls?}
    B -->|No| D[Wrap the API as an MCP server, or use a native SDK tool]

    C -->|Yes| E[Direct MCP tool calls]
    C -->|No| F{Large catalog or multi-step logic?}

    F -->|Yes| G[Code Mode over MCP]
    F -->|No| E

    G --> H{Do you control the server?}
    H -->|Yes| I[Server-side Code Mode: search + execute]
    H -->|No| J[Client-side Code Mode: wrap the MCP tools]

    G --> K{Are there side effects that need approval?}
    K -->|Yes| L[Use the durable runtime: pause, approve, replay, rollback]
    K -->|No| M[One-shot sandbox is enough]
```

### Rules of thumb

- **Fewer than ~20 tools, one-shot task** → direct MCP. The overhead of code generation is not worth it.
- **Hundreds or thousands of endpoints** → Code Mode. You cannot load the catalog.
- **Loops, pagination, batch operations, aggregation** → Code Mode. Keep the data in the sandbox.
- **Maximum interoperability, minimum client changes** → MCP with server-side Code Mode.
- **You own the agent and want to wrap existing servers** → client-side Code Mode.
- **Writes, payments, deletions, external messages** → require approval; use the durable runtime if you can.
- **A single sensitive action** → direct MCP with a confirmation prompt may be easier to reason about than generated code.

## Common misconceptions

### "Code Mode replaces MCP"

No. Server-side Code Mode *is* an MCP server. Client-side Code Mode *consumes* MCP servers. MCP remains the connection, discovery, and authorization layer. Code Mode changes the shape of the work, not the transport.

### "MCP is just a tool"

MCP is a protocol. A tool is one primitive that an MCP server can expose. MCP also covers resources, prompts, notifications, sampling, roots, and authorization.

### "Code Mode is just a code interpreter"

A code interpreter runs arbitrary code for the user. Code Mode runs **model-generated orchestration code** against a deliberately limited set of typed tools, usually in a sandbox with no direct network access. The point is tool composition, not general computation.

### "Code Mode is always more efficient"

For a single weather lookup, direct tool use is probably cheaper and simpler. Code Mode's advantage grows with catalog size and the number of dependent steps. It also adds code-generation tokens, sandbox startup, and debugging complexity.

### "Code Mode is less secure because the model writes code"

It can be *more* constrained than direct tool use: no filesystem, no env vars, no direct internet, credentials outside the sandbox, and explicit approvals for writes. But it is not automatically safe. The model can still call every exposed tool with any valid arguments. Authorization, scoping, and approval are still the real controls.

### "MCP is insecure, so Code Mode fixes it"

MCP's security issues are mostly about **trust**: malicious servers, prompt injection in tool results, over-broad tokens, and shadow MCP. Code Mode reduces some blast radius (no direct egress, no keys in code) but does not make a malicious tool trustworthy. Governance, review, scoping, and logging still matter.

## The hybrid that will be common

Most production agents will not choose one or the other. They will use:

1. **MCP** to connect to a governed set of servers, with standard auth and discovery.
2. **Code Mode** on the server or client to keep the model's context small and let it compose calls.
3. **Approvals** for side effects, backed by an execution log.
4. **Direct tool calls** for simple, high-stakes actions where a discrete confirmation is clearer.

A useful architecture:

```text
User
  → Agent loop
    → LLM
      → direct tool call (simple / sensitive)
      → Code Mode program (large / multi-step)
        → MCP client
          → MCP server / portal
            → external APIs
```

The agent can choose the pattern per task. That is probably the long-term shape: not "Code Mode everywhere," but **the right interaction mode for the job**.

## Sources

- [Cloudflare — Code Mode: the better way to use MCP](https://blog.cloudflare.com/code-mode/)
- [Cloudflare — Code Mode: give agents an entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp/)
- [Cloudflare — Scaling MCP adoption](https://blog.cloudflare.com/enterprise-mcp/)
- [Cloudflare — Code Mode docs](https://developers.cloudflare.com/agents/tools/codemode/)
- [Cloudflare — Code Mode MCP server patterns](https://developers.cloudflare.com/agents/model-context-protocol/codemode/)
- [MCP — Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [MCP — Architecture](https://modelcontextprotocol.io/specification/2025-06-18/architecture)

Related: [[AI/Agents/MCP|MCP — Model Context Protocol]] · [[AI/Agents/Cloudflare Code Mode|Cloudflare Code Mode]] · [[AI/Agents/Agents|AI Agents]]
