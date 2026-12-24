---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Model Context Protocol Specification 2026-07-28"
  - "Cloudflare — Code Mode engineering blog posts and Agents documentation"
  - "ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., 2022)"
  - "Cognitive Architectures for Language Agents (Sumers et al., 2023)"
  - "Grootendorst & Alammar (2025/2026), An Illustrated Guide to AI Agents, O'Reilly Media"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]]"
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
updated: 2026-12-24
---

# 07 — Code Mode vs MCP

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Theme: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents#Theme 3 — Code Mode and tool-use architecture|Theme 3 — Code Mode and tool-use architecture]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 — Code Mode]] · Next: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]

> [!abstract] Abstract
> MCP and Code Mode are frequently framed as competing approaches to agent tool use, yet they operate at different layers: MCP is a connection, discovery, authorization, and transport protocol, while Code Mode is a programming model for how the model emits and sequences tool work. Because the layers are independent, an agent can use direct MCP calls, server-side or client-side Code Mode over MCP, or Code Mode over native tools, and server-side Code Mode remains an ordinary MCP server speaking JSON-RPC and OAuth to unmodified clients [1][2]. The practical decision turns on catalog size, step count, orchestration needs, approval requirements, and client constraints: direct MCP fits small catalogs and simple or high-stakes single actions, while Code Mode fits large APIs, loops, pagination, aggregation, and reusable recipes [1]. This chapter builds the ownership table, decision tree, cost model, and hybrid architecture that production agents use to combine both patterns.

**In one sentence:** MCP is the connection protocol and Code Mode is the tool-use programming model layered on top, so the decision is not which one wins but which interaction mode fits each task and how the two compose in production.

**If you remember only one thing:** MCP owns connection, discovery, authentication, and transport; Code Mode owns what the model emits, call sequencing, intermediate data, sandboxing, and approvals — use each where its strengths dominate and keep direct calls for simple, sensitive actions.

## Prerequisites

- [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 — MCP]] and [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 — MCP Client-Server Wire Protocol]] for the protocol layer.
- [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 — Code Mode]] for sandboxing, durable approvals, and token math.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] for canonical mechanics [1][3].

> [!info] New to the MCP versus Code Mode debate?
> MCP is the USB-C port on your laptop: it defines how devices plug in, how they introduce themselves, and how they authenticate. Code Mode is writing a short script that uses the devices on that port — "copy the photos from both drives, resize them, and put them in one folder." You can use the port with direct button presses, use a script through the port, or use the script without that specific port; asking "which one wins" confuses the socket with the workflow built on top of it.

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

*Figure 1: The two layers in one architecture. MCP carries connection, discovery, and authorization for both patterns; Code Mode changes what the model emits and where intermediate execution happens [1][3].*

## 1. The one-sentence framing

**MCP gives the agent a standardized capability graph; Code Mode gives it a programming language to traverse that graph.** Or: MCP is the USB-C port, and Code Mode is writing a script that uses the device. The layers are independent, so you can use MCP with direct calls, Code Mode over MCP, Code Mode without MCP, or MCP without Code Mode.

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

*Table 1: Side-by-side comparison of MCP and Code Mode across protocol, context, execution, authorization, and audit dimensions [1][3].*

> [!question]- Think first: Which layer owns authentication, and which owns approvals for side effects?
> **Solution:** MCP owns connection, discovery, authentication, and transport. Code Mode owns what the model outputs, call sequencing, intermediate data location, sandboxing, and approvals in the durable runtime. The host owns the user consent UI in both, and the layers are orthogonal.

## 2. Who owns what

The ownership table settles most "which one wins" debates. MCP owns how the client connects, how tools are described and discovered, how authentication works, and how calls are transported. Code Mode owns what the model outputs, how multiple calls are sequenced, where intermediate data lives, sandboxing, and approvals. Both leave human consent UI to the host, with runtime hooks from Code Mode.

> [!note] Formal definition — Fixed catalog versus per-task schema cost
> For a host loading $m$ tools with an average schema size $s$ tokens, the always-loaded MCP schema cost per turn is
> $$C_{\text{MCP}} = m \cdot s$$
> while server-side Code Mode exposes $k \ll m$ meta-tools at cost $k \cdot s_{\text{meta}}$ plus the code and final-result tokens for the task. Code Mode changes the cost profile from a catalog-proportional fixed tax to a code-proportional task cost.

- $m$: number of tools exposed by upstream MCP servers.
- $s$: average schema tokens per tool.
- $k$: number of meta-tools exposed in Code Mode (for example 2).
- $s_{\text{meta}}$: schema tokens per meta-tool (for example 300).

**Worked example.** An MCP portal in front of four servers exposes 52 tools at about 9,400 tokens per turn ($s \approx 181$). Enabling portal Code Mode replaces them with 2 meta-tools at about 600 tokens total, a reduction of $1 - 600 / 9{,}400 \approx 93.6\%$ (about 94%). Adding a fifth server increases the direct catalog by roughly 13 tools and about 2,300 tokens, while the Code Mode schema stays near 600 tokens because new tools live behind the portal.

## 3. Decision walkthrough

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

*Figure 2: Decision tree for choosing direct MCP versus Code Mode and selecting server-side or client-side deployment with approval requirements. Simple or sensitive single actions stay direct; large or multi-step work moves to Code Mode [1].*

Rules of thumb: fewer than about 20 tools and a one-shot task favor direct MCP; hundreds or thousands of endpoints, loops, pagination, batch operations, and aggregation favor Code Mode; server-side Code Mode minimizes client changes; client-side Code Mode fits when you own the agent and want to wrap existing servers; writes, payments, deletions, and external messages need approvals and the durable runtime when available; a single sensitive action may be easier to reason about as a direct call with confirmation.

## 4. How they compose

1. **Server-side Code Mode.** The Cloudflare API server is still an MCP server speaking JSON-RPC and OAuth, responding to `tools/list` and `tools/call`, but it exposes `search` and `execute`. Any MCP client can use it without knowing Code Mode exists.
2. **Client-side Code Mode.** The agent fetches `tools/list`, converts schemas into a TypeScript API, gives the model one `codemode` tool, and executes generated code in its own sandbox while routing RPC calls back to MCP servers.
3. **MCP server portals with Code Mode.** A portal in front of many MCP servers collapses them into `portal_codemode_search` and `portal_codemode_execute` when enabled. One published example reduced four internal servers from 52 tools and about 9,400 tokens to 2 tools and about 600 tokens, a 94% reduction, with cost roughly fixed as servers are added. MCP becomes a capability space you query instead of a catalog you load.

> [!question]- Think first: Why does server-side Code Mode work with an unmodified MCP client while client-side Code Mode does not?
> **Solution:** In server-side mode the client only sees two ordinary tools and the server does all sandboxing; in client-side mode the agent host must fetch schemas, generate the TypeScript API, run the sandbox, and route RPC calls, so the client needs SDK or runtime support.

The same size-versus-step distinction settles whether a one-shot high-stakes write belongs in generated code or in a single confirmed call.

> [!question]- Think first: When should a single sensitive write use direct MCP rather than Code Mode?
> **Solution:** When the action is one or two simple calls and a discrete confirmation prompt is easier to reason about than generated code. Large catalogs, loops, or multi-step workflows justify Code Mode, preferably with the durable runtime's approval flow; Code Mode adds code-generation and sandbox complexity that simple high-stakes actions gain nothing from.

## 5. Cost trade-offs and misconceptions

| Scenario | Direct MCP | Code Mode |
|---|---|---|
| API with 2,500+ endpoints | 2,594 tools, about 1.17M tokens | 2 core tools plus helpers, about 1.1K tokens |
| Portal with 4 MCP servers | 52 tools, about 9,400 tokens | 2 tools, about 600 tokens |
| Single weather lookup | One small schema and one call | Code generation plus sandbox overhead; direct usually wins |
| 20-page API report | 20 round trips; model sees every page | One program; model sees the final table |

*Table 2: Cost trade-offs for direct MCP versus Code Mode across catalog scale, single calls, and multi-page workflows [1][3].*

**Worked example — which wins on a 20-page report?** Direct tool use pays 20 round trips, and if each page is about 1,500 tokens the model processes roughly $20 \times 1{,}500 = 30{,}000$ tokens of intermediate content. Code Mode runs one program with 20 sequential calls inside the sandbox and returns one summary table of about 800 tokens; the schema saving may be small, but the intermediate-result saving is large.

Code Mode wins when the catalog is large or the workflow is multi-step; direct MCP wins when the task is small and the tool set simple. Common misconceptions:

- Code Mode does not replace MCP, because server-side Code Mode is an MCP server and client-side consumes MCP servers.
- MCP is not "just a tool"; it is a protocol covering resources, prompts, notifications, and authorization.
- Code Mode is not a general code interpreter but a limited typed-tool orchestrator.
- It is not always cheaper and not automatically safer just because the model writes code. Security issues around malicious servers, prompt injection, over-broad tokens, and shadow servers are governance and trust problems that sandboxing only partly reduces.

**Bad:** "MCP is insecure, so we will switch to Code Mode and be safe."

**Good:** Keep MCP for connection and auth, downscope scopes, require approvals for writes, log executions, and use Code Mode only where the catalog or workflow justifies sandboxed programs.

> [!question]- Think first: A team says "MCP is insecure, so we will switch to Code Mode." What is wrong with that reasoning?
> **Solution:** Code Mode reduces some blast radius with no direct egress, no credentials in generated code, and approvals for writes, but it does not make a malicious server trustworthy. It can still call every exposed tool with arbitrary valid arguments and return sensitive final results to the model; MCP security problems are mainly trust, scoping, injection, and governance issues that still require review, allowlists, least-privilege tokens, approvals, and logging.

Portals also change the cost curve independently of safety, which is why catalog growth belongs in the same decision review: the portal collapses upstream tools into `portal_codemode_search` and `portal_codemode_execute`, keeping schema cost roughly fixed as servers are added.

## 6. Practical application — hybrid architecture appendix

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

> [!warning] Technical rigor note — Superseded MCP spec reference
> The original comparison note cited the MCP architecture page for specification `2025-06-18`. That revision is superseded by the `2026-07-28` stateless baseline, which removes the mandatory `initialize` handshake and `Mcp-Session-Id`, adds per-request `_meta` and required HTTP headers, introduces `server/discover` and `subscriptions/listen`, and deprecates Roots, Sampling, and Logging. The layer comparison in this chapter remains valid, but protocol details, client discovery behavior, and security features should always be checked against the current specification rather than the `2025-06-18` architecture page.

## Key takeaways

- MCP and Code Mode are orthogonal layers: MCP connects, discovers, authenticates, and transports; Code Mode governs what the model emits, sequencing, sandboxing, and approvals [1][3].
- Server-side Code Mode is an ordinary MCP server that works with any unmodified MCP client; client-side Code Mode requires host runtime support.
- Direct MCP fits small catalogs and one or two simple or high-stakes calls; Code Mode fits large catalogs, loops, pagination, aggregation, and multi-step workflows.
- An MCP portal with Code Mode keeps schema cost roughly fixed as servers are added — from 52 tools and about 9,400 tokens to 2 tools and about 600 tokens in the published example [1].
- Hybrid production architecture uses direct calls for sensitive discrete actions and Code Mode programs for large read-heavy workflows behind the same MCP client and server layer.
- Code Mode does not replace MCP and does not make untrusted servers safe; governance, scoping, approvals, and logging remain required.
- Verify protocol details against the `2026-07-28` specification, not the superseded `2025-06-18` architecture page.

## Chapter exam

Pass bar: answer **6 of 8** correctly without peeking, then log your result in [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00_Study_Plan]].

### Question 1

Which layer owns authentication, and which owns approvals for side effects?

> [!success]- Show solution
> **Answer:** MCP owns connection, discovery, authentication, and transport. Code Mode owns what the model outputs, call sequencing, intermediate data location, sandboxing, and approvals in the durable runtime. The host owns the user consent UI in both.
>
> **Why:** These layers are orthogonal; Code Mode reuses MCP's authorization instead of replacing it.

### Question 2

When should a single sensitive write use direct MCP rather than Code Mode?

> [!success]- Show solution
> **Answer:** When the action is one or two simple calls and a discrete confirmation prompt is easier to reason about than generated code. Large catalogs, loops, or multi-step workflows justify Code Mode, preferably with the durable runtime's approval flow.
>
> **Why:** Code Mode adds code-generation and sandbox complexity; simple high-stakes actions gain clarity from a single explicit call and prompt.

### Question 3

How does an MCP portal with Code Mode change cost as more upstream servers are added?

> [!success]- Show solution
> **Answer:** The portal collapses all upstream tools into `portal_codemode_search` and `portal_codemode_execute`, so the always-loaded schema cost stays roughly fixed instead of growing with every server. In the published example, four servers dropped from 52 tools and about 9,400 tokens to 2 tools and about 600 tokens.
>
> **Why:** The catalog moves behind progressive discovery inside the portal sandbox, leaving a small fixed tool surface in the client context.

### Question 4

Why does Code Mode "not replace MCP"?

> [!success]- Show solution
> **Answer:** Server-side Code Mode is itself an MCP server speaking JSON-RPC over MCP transports and exposing ordinary tools; client-side Code Mode consumes MCP servers through an MCP client. MCP remains the connection, discovery, and authorization layer.
>
> **Why:** The two operate at different layers: protocol plumbing versus the model's execution pattern.

### Question 5

A team says "MCP is insecure, so we will switch to Code Mode." What is wrong with that reasoning?

> [!success]- Show solution
> **Answer:** Code Mode reduces some blast radius with no direct egress, no credentials in generated code, and approvals for writes, but it does not make a malicious server trustworthy. It can still call every exposed tool with arbitrary valid arguments and return sensitive final results to the model.
>
> **Why:** MCP security problems are mainly trust, scoping, injection, and governance issues; review, allowlists, least-privilege tokens, approvals, and logging are still required.

### Question 6

A portal with 52 tools at about 9,400 schema tokens enables Code Mode with 2 tools at about 600 tokens. Compute the percentage reduction and the remaining per-turn cost if a fifth server adds 13 tools at about 181 tokens each in direct mode.

> [!success]- Show solution
> **Answer:** Reduction: $1 - 600 / 9{,}400 \approx 0.936 = 93.6\%$ (about 94%). A fifth server adds $13 \times 181 \approx 2{,}353$ tokens to the direct catalog, raising it to about 11,753 tokens, while the Code Mode schema stays near 600 tokens.
>
> **Why:** Portal Code Mode moves the growing catalog behind two fixed meta-tools, decoupling the always-loaded schema from the number of upstream servers.

### Question 7

Classify a 30-zone DNS audit and a single destructive account deletion between direct MCP and Code Mode.

> [!success]- Show solution
> **Answer:** The 30-zone DNS audit fits Code Mode in a read-only sandbox: one program paginates zones and records and returns a compact report. The destructive account deletion should use a direct MCP call with explicit confirmation, or Code Mode only if the durable runtime enforces pause, approval, replay, and compensation.
>
> **Why:** Read-heavy multi-step work benefits from sandboxed loops and result shaping, while a high-stakes one-step write is clearer as one explicitly confirmed call.

### Question 8

Your server implements Code Mode with `search` and `execute`, and you are told the client will not change. Which deployment shape is this, and why does the unmodified client work?

> [!success]- Show solution
> **Answer:** It is server-side Code Mode. The client sees only ordinary MCP tools and sends normal `tools/list` and `tools/call` messages; the server runs the sandbox and handles the OpenAPI spec and credentials internally.
>
> **Why:** Keeping the orchestration inside the server preserves the MCP contract, so no client-side code generation or sandbox support is needed.

## References

[1] Cloudflare. *Code Mode: the better way to use MCP* (2025-09-26), *Code Mode: give agents an entire API in 1,000 tokens* (2026-02-20), and *Scaling MCP adoption: reference architecture* (2026-04-14). Cloudflare engineering blog. https://blog.cloudflare.com/code-mode/ — Compares Code Mode and MCP, reports token and portal figures, and describes hybrid deployments.

[2] Model Context Protocol. *Specification 2026-07-28.* https://modelcontextprotocol.io/specification — Defines the connection, discovery, authorization, and tool primitives that Code Mode composes with.

[3] Cloudflare. *Agents documentation — Code Mode, Dynamic Workers, and MCP integration.* https://developers.cloudflare.com/agents/ — Documents `codemode()`, server-side `search` and `execute`, and durable runtime behavior.

[4] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — Frames interleaved reasoning and tool acting that both direct MCP and Code Mode implement.

[5] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Separates action space, memory, and decision cycle layers used to reason about tool-use architecture.

[6] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Companion book covering tool protocols and agent system design.

**Next chapter:** Return to the course overview at [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]], or continue into the canonical deep dive [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] and the broader map at [[AI/00_MOCs/MOC_AI|AI Engineering MOC]].
