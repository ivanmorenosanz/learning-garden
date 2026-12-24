---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar, An Illustrated Guide to AI Agents (O'Reilly, 2025/2026 Early Release), Ch. 5 Tooling"
  - "Cloudflare — Code Mode: the better way to use MCP (2025-09-26)"
  - "Cloudflare — Code Mode: give agents an entire API in 1,000 tokens (2026-02-20)"
  - "Cloudflare — Scaling MCP adoption: reference architecture (2026-04-14)"
  - "Cloudflare Agents docs — Code Mode, how it works, MCP integration, MCP server patterns"
  - "Anthropic Engineering — Code execution with MCP"
  - "AI Engineering from Scratch, Phase 19 — Tool Call Firewall (Rust project)"
related:
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems|A2A, Skills, and Tool Ecosystems]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]]"
tags:
  - ai
  - ai-engineering
  - agents
  - code-mode
  - sandboxes
  - mcp
  - tool-use
  - security
created: 2026-12-22
updated: 2026-12-24
---

# Code Mode and Sandboxes

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#03 — Prompting, agents, and protocols|03 — Prompting, agents, and protocols]]

> [!abstract] Abstract
> Code Mode is a tool-use pattern where the model writes a small program against typed tools, a sandbox executes it, and only the final result returns to the model, instead of emitting one tool call per step and reading every intermediate result back into context [1][2]. The mechanism removes two independent token costs: schema tokens from loading thousands of tool definitions, and intermediate-result tokens from round-tripping every API response through the model; on the Cloudflare API, two core tools (~1,100 tokens) replace 2,594 schemas (~1.17M tokens), a ~99.9% reduction, while loops, pagination, filtering, and aggregation stay inside the sandbox [2]. Code-as-action agents are supported by evidence that executable code actions outperform JSON tool calls for complex multi-step tasks [3], and the approach echoes the broader tool-use loop in which the model selects and invokes external capabilities through formatted calls [4][5]. Security does not come from the code itself but from construction: fresh isolates with no filesystem, environment variables, or direct egress, authenticated bindings outside the sandbox, and request-bound approvals in the durable runtime. This concept preserves the full comparison matrices, token math, worker isolation model, durable replay semantics, and the Rust tool-call firewall pattern, enriched with Grootendorst and Alammar's tooling framing [6].

**In one sentence:** Code Mode is a tool-use pattern where the model writes a small program against typed tools, a sandbox executes it, and only the final result returns to the model — instead of emitting one tool call per step and reading every intermediate result back into its context.

**If you remember only one thing:** MCP is the protocol and Code Mode is the programming model layered on top; the model still decides *what* to do, but the sandbox handles *how* to sequence, filter, and aggregate, while authorization, approval, and isolation — not the code generation itself — remain the real security controls.

## 1. Intuition and mental model

Before exploring the mechanics, understand the problem in plain terms. Every tool definition you hand a model is text in its context window: a name, a description, and a JSON Schema that can easily cost hundreds of tokens. Load 2,500 tool schemas and the context is exhausted before the user has asked a single question. The same problem appears in a smaller form when a single tool sits on one connection (the "schema tax"), but large API catalogs turn it into a hard wall.

Even after the schemas fit, direct tool use forces a chatty loop: the model calls tool A, reads the raw result, calls tool B, reads another raw result, and repeats. Every arrow back into the model costs input tokens and latency, and the model must remember data it may not need while copying the relevant fragment into the next call. With three dependent calls the model is effectively acting as a scheduler and a data pipeline.

**Code Mode flips both costs.** Think of a direct tool user reading an API manual page by page over a walkie-talkie; a Code Mode user writes a short script that loops, filters, and paginates inside a workshop, then phones back only the final summary. LLMs have also seen enormous amounts of real code but only contrived, synthetic "tool call" formats, so writing a TypeScript/JavaScript function can be more reliable than choosing among hundreds of synthetic tool schemas — a strong argument, not a universal law [3].

***The layer distinction is the mental anchor:*** **MCP gives the agent a standardized capability graph; Code Mode gives it a programming language to traverse that graph.** MCP is the USB-C port; Code Mode is writing a script that uses the device. USB-C does not care whether you send one command or a thousand.

Code Mode is also not a foundation model, not a general-purpose code interpreter or notebook, not a replacement for APIs, MCP, or authorization, and not automatically cheaper for every task — a single simple call can be cheaper with direct tool use. The pattern is portable; the Cloudflare-specific parts are the Worker Loader sandbox, the `@cloudflare/codemode` SDK/runtime, and the hosted Cloudflare API server.

Grootendorst and Alammar describe tool use as the model emitting a formatted invocation and integrating its observation [6]. Code Mode changes *how many* invocations happen inside one model turn: instead of one schema per capability and one observation per call, the model writes one program against a small typed surface and receives one observation (the returned value).

> [!note] Formal definition — tool-selection versus program-orchestration cost
> For an API with $M$ operations and a task requiring $k$ dependent calls, the direct tool-use context cost over the task is approximately
> $$C_{\text{direct}} = \sum_{i=1}^{M} s_i + \sum_{j=1}^{k} \bigl(c_{\text{call}}(j) + r_j\bigr)$$
> whereas Code Mode exposes a fixed surface of $m \ll M$ tools with schema cost $S_{\text{code}}$ and returns only a final result $r_{\text{final}}$:
> $$C_{\text{code}} = S_{\text{code}} + c_{\text{prog}} + r_{\text{final}}$$
> Symbol legend: $M$ total operations or tools; $s_i$ schema tokens for operation $i$; $k$ number of dependent calls; $c_{\text{call}}(j)$ tokens for the model's $j$-th tool-call message; $r_j$ raw result tokens of call $j$; $m$ core tools exposed by Code Mode (e.g., `search`, `execute`); $S_{\text{code}}$ their schema tokens; $c_{\text{prog}}$ tokens of generated program; $r_{\text{final}}$ tokens of the returned summary.

Both cost terms in the equations above — the schema term and the per-call result term — motivate the mechanics detailed next.

> [!info] New to Code Mode?
> Imagine asking a research assistant to check exchange rates for 50 countries. A **direct tool user** phones the bank 50 times, reads each answer aloud into a shared notebook, and pays for every reading. A **Code Mode user** writes a five-line script that calls the bank 50 times inside a back office and hands you one summary table. Same bank, same authority, same rules — just far fewer phone calls and far less notebook.

## 2. Internal mechanics (deep dive)

### Why it exists: the context-window math

Cloudflare's own API is the extreme example. Every row below is taken from Cloudflare's published token comparison:

| Approach | Tools exposed | Approx. tokens | Share of a 200K context |
| --- | ---: | ---: | ---: |
| Raw OpenAPI spec in the prompt | — | ~2,000,000 | ~977% |
| Native MCP, full schemas | 2,594 | ~1,170,523 | ~585% |
| Native MCP, minimal schemas | 2,594 | ~244,047 | ~122% |
| **Code Mode** | **2 core tools (+ helpers)** | **~1,100** | **~0.5%** |

*Table 1: Published context-window token comparison on the Cloudflare API. Code Mode cuts input schema tokens by roughly 99.9%, from ~1.17M tokens to ~1,100.*

That is roughly a **99.9% reduction** in input tokens for the Cloudflare API. The exact numbers depend on the tokenizer and the schemas, but the shape of the problem is real: a large API cannot be exposed as one tool per endpoint.

There are **two separate savings**:

1. **Schema tokens** — the model no longer receives thousands of tool definitions.
2. **Intermediate-result tokens** — in direct tool use, every result must go back through the model before the next call. In Code Mode, loops, pagination, filtering, and aggregation happen inside the sandbox; only the final value returns.

The second saving is often the bigger win for multi-step work, and it is the one people forget.

### Code as the plan

Direct tool use:

```text
model → call tool A → result → model → call tool B → result → model → call tool C → final answer
```

Code Mode:

```text
model → write one program → sandbox runs A, B, C, loops/filters/aggregates → final result → model
```

The program can call several tools in order, loop over a list of zones, repositories, or records, paginate until done, branch on an earlier result, filter and reshape data, and return only the summary the user needs. The model's output becomes a **compact executable plan**, not a sequence of JSON tool calls.

```mermaid
flowchart TB
    U["User request"] --> A["Agent loop"]
    A <--> L["LLM"]
    A --> P{"Tool-use pattern"}
    P -->|"Direct tool calls"| D["Tool name + JSON arguments"]
    P -->|"Code Mode"| C["Generated program"]
    D --> M["MCP client"]
    C --> M
    M <-->|"JSON-RPC over stdio / Streamable HTTP"| S["MCP server"]
    S --> X["External API / data / service"]
    subgraph Legend["What each box owns"]
        P2["Pattern: how the model expresses work"]
        M2["Protocol: how the runtime reaches the tool"]
        S2["Server: what capabilities exist"]
    end
```

*Figure 1: Code Mode layered over MCP. The model chooses a tool-use pattern (direct call or generated program); the MCP client/server handles protocol and capability boundaries while the sandbox executes the program.*

The layers are independent: MCP with direct tool calls (the common case today), Code Mode over MCP (Cloudflare's hosted server, Agents SDK), Code Mode without MCP (wrap OpenAPI or native SDK tools directly), and MCP without Code Mode (classic `tools/list` + `tools/call`).

### Two deployment shapes

Code Mode can run on either side of the MCP connection:

| | **Client-side Code Mode** | **Server-side Code Mode** |
| --- | --- | --- |
| Where generated code runs | In the agent's sandbox (e.g., a Dynamic Worker) | In the MCP server's sandbox |
| Who needs sandbox access | The agent host | Only the server |
| What the MCP client sees | One `codemode` tool (or a `code` tool) | `search` + `execute` (plus optional helpers) |
| Client changes required | Yes — use the SDK or equivalent | No — any MCP client works |
| Discovery | SDK converts MCP schemas to TypeScript; can search/describe | Server keeps the OpenAPI spec; model searches it with code |
| Best for | Your own agent, wrapping existing MCP servers | A public or shared MCP server, large APIs, zero client changes |
| Examples | Cloudflare Agents SDK, Goose, Anthropic programmatic tool calling | Cloudflare API MCP server, MCP server portals |

*Table 2: Client-side versus server-side Code Mode across sandbox location, visible tool surface, client requirements, discovery, and fit.*

Cloudflare documents two **server-side patterns**:

- **Single code tool** — wrap an existing MCP server and expose one `code` tool whose description contains generated TypeScript definitions for every upstream tool. Good when the catalog is manageable.
- **Search and execute** — expose `search` and `execute`, keep a large OpenAPI spec in the sandbox, and let the model discover operations progressively. Good for huge APIs; used by the hosted Cloudflare API server.

### Server-side Code Mode: the Cloudflare API MCP server

- **Endpoint:** `https://mcp.cloudflare.com/mcp`
- **Auth:** OAuth 2.1 (recommended) or a Cloudflare API token as a bearer token for CI/CD. OAuth scopes are downscoped to the permissions the user approves; the server uses Cloudflare's Workers OAuth Provider.
- **Tool surface:** two core tools, `search` and `execute`; the current server also exposes `docs` (search Cloudflare documentation) and `whoami` (identify the connected account). A few lightweight tools, not thousands.

**`search` — discover the API without loading it.** `search` takes **JavaScript code**, not a text query. The code runs against a `spec` object: the full Cloudflare OpenAPI document with `$refs` pre-resolved. The spec stays in the sandbox; only the return value enters the model's context.

```js
async () => {
  const out = [];

  for (const [path, methods] of Object.entries(spec.paths)) {
    if (!path.includes("/dns_records")) continue;

    for (const [method, op] of Object.entries(methods)) {
      out.push({
        method: method.toUpperCase(),
        path,
        summary: op.summary
      });
    }
  }

  return out;
}
```

The model can also drill into a schema before calling it:

```js
async () => {
  const op = spec.paths["/zones/{zone_id}/rulesets"]?.get;
  const schema = op?.responses?.["200"]?.content?.["application/json"]?.schema;
  return schema; // inspect the shape, enums, required fields
}
```

This is **progressive discovery**: the model pulls only the definitions it needs, on demand, instead of receiving the entire API up front. Note that `search` means two different things in Cloudflare's docs: in the hosted API server, `search({ code })` is code that filters the OpenAPI spec; in the durable SDK runtime, `codemode.search("query")` is a ranked search over connector methods and saved snippets. Both are progressive discovery, but the interface differs.

**`execute` — act on the API.** `execute` also takes JavaScript, but the sandbox gets a `cloudflare.request()` client that is already authenticated; the code never sees the token.

```js
async () => {
  const zones = await cloudflare.request({ method: "GET", path: "/zones" });
  const report = [];

  for (const zone of zones.result) {
    const records = await cloudflare.request({
      method: "GET",
      path: `/zones/${zone.id}/dns_records`
    });

    report.push({
      zone: zone.name,
      total: records.result.length,
      proxied: records.result.filter((r) => r.proxied).length
    });
  }

  return report;
}
```

This single tool call can list zones, paginate DNS records, filter them, and return a compact report. In direct tool use that would be many round trips through the model — and the model would see every raw record.

**What runs the code.** Both `search` and `execute` run in a **Dynamic Worker** (the Dynamic Worker Loader API): a lightweight V8 isolate created on demand.

- Starts in **milliseconds**, uses a few megabytes of memory.
- One fresh isolate per execution; no container, no prewarming, no reuse.
- **No filesystem**, no environment variables, no Node.js APIs by default.
- **External `fetch()` and `connect()` are blocked** unless the host explicitly provides an outbound handler.
- The only capabilities are the bindings the host gives it: the spec object, the `cloudflare.request()` client, etc.

This is a different security model from "run a container and hope the prompt is good." The sandbox is isolated *by construction*; access is allowlisted through bindings rather than blocked through network filtering.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent host
    participant L as LLM
    participant S as Cloudflare MCP server
    participant W as Dynamic Worker isolate
    participant API as Cloudflare API

    U->>A: "Audit DNS across all my zones"
    A->>L: tools: search, execute, docs, whoami
    L->>A: tools/call search { code }
    A->>S: MCP tools/call
    S->>W: run code against spec.paths
    W-->>S: matching endpoints
    S-->>A: tool result
    A->>L: endpoint list
    L->>A: tools/call execute { code }
    A->>S: MCP tools/call
    S->>W: run code with cloudflare.request()
    W->>S: request(method, path)
    S->>API: authenticated HTTP
    API-->>S: JSON
    S-->>W: JSON
    W-->>S: final value
    S-->>A: tool result
    A->>L: compact report
    L-->>U: summary
```

*Figure 2: Server-side Code Mode sequence for a DNS audit. Generated code executes in a fresh isolate against either the sandboxed OpenAPI spec (`search`) or an authenticated request binding (`execute`); only the compact final value returns to the model.*

What stays the same: the client still speaks **MCP** (`tools/call`), the server still enforces **authorization**, and the API still receives normal HTTP requests. Code Mode changes the *inside* of the tool call, not the protocol around it.

**Real walkthrough — "protect my origin from DDoS":** (1) `search` over `spec.paths` narrows 2,500+ endpoints to about ten WAF and ruleset endpoints for a zone; (2) the model inspects the `phase` enum in the ruleset response schema and learns it needs `ddos_l7` and `http_request_firewall_managed`; (3) `execute` lists existing rulesets and shows the managed DDoS and WAF rulesets are already there; (4) it chains a GET for the DDoS entrypoint and a GET for the WAF entrypoint in one execution. The whole operation took **four tool calls**, and the full OpenAPI spec never entered the model's context.

**Result truncation.** The hosted server caps each tool result at about **6,000 tokens** by default to prevent one broad query from flooding the context. Oversized JSON stays valid JSON: lists keep their first items, long strings are clipped, and cuts are marked `--- TRUNCATED ---`. Clients that already bound results can disable the cap with `?truncateToolResult=false`, carefully — a broad query can return megabytes. The same `execute` path also handles Cloudflare's **GraphQL Analytics API**: the model writes a GraphQL query, posts it through `cloudflare.request()`, and filters or aggregates inside the sandbox.

### Client-side Code Mode: the Agents SDK

In client-side Code Mode, the agent keeps its own sandbox and wraps its tools — including MCP tools — in a generated TypeScript API:

```ts
import { codemode } from "agents/codemode/ai";

const { system, tools } = codemode({
  system: "You are a careful infrastructure assistant.",
  tools: {
    // ordinary AI SDK tools and/or MCP tools
  }
});
```

The `codemode()` helper:

1. Fetches the connected MCP server's schema (or takes your tool definitions).
2. Converts each tool into a TypeScript declaration with doc comments derived from the schema.
3. Gives the model **one** outer tool, `codemode`, whose input is a JavaScript async arrow function.
4. Executes that function in a Dynamic Worker.
5. Routes calls back through the agent loop to the real tools/MCP servers via RPC.
6. Returns the captured output to the model.

In the original design, the entire generated TypeScript API was loaded into context. The durable runtime adds `codemode.search()` and `codemode.describe()` so the model can pull type information on demand instead. Both approaches are far smaller than exposing every MCP tool schema, but progressive discovery scales better as the catalog grows.

The generated API looks like a normal SDK:

```ts
interface SearchIssuesInput {
  /** The search query */
  query: string;
}

declare const codemode: {
  /**
   * Search issues in the connected tracker.
   */
  search_issues: (input: SearchIssuesInput) => Promise<unknown>;

  /**
   * Create a new issue.
   */
  create_issue: (input: {
    title: string;
    body?: string;
  }) => Promise<unknown>;
};
```

The model writes:

```js
async () => {
  const issues = await codemode.search_issues({ query: "checkout timeout" });
  const urgent = issues.filter((i) => i.priority === "P0");

  return urgent.map((i) => ({ id: i.id, title: i.title }));
}
```

Only the final array comes back; the raw issue list stays in the sandbox.

**The security property.** The sandbox has **no direct internet access**. Its only path to the outside world is the TypeScript API, backed by RPC to the agent loop, which holds the MCP connection and credentials. That gives two useful properties: **no API keys in generated code** (the model cannot leak a token it never had), and **a well-defined capability boundary** (the model can call the tools you exposed, and nothing else; network-level filtering is replaced by explicit bindings).

**`console.log` and results.** In the original SDK design, the sandbox returned results by capturing `console.log()` output; when the script finishes, logs are passed back to the agent. Newer integrations can also return the function's value directly. Either way, the model reads a summary, not the whole execution trace.

### The durable runtime (2026)

The current `@cloudflare/codemode` package goes beyond a one-shot sandbox by adding a **durable runtime** around the executor and connectors:

| Piece | Responsibility |
| --- | --- |
| **Executor** | Runs one block of generated code in an isolate. Stores no state. `DynamicWorkerExecutor` creates a fresh Worker per pass. |
| **Connectors** | Bridge host-side services into the sandbox. A connector named `github` becomes a `github` global; an MCP connector wraps MCP tools; an OpenAPI connector wraps an API; custom connectors are possible. |
| **Runtime** | Records executions, connector calls, approvals, and snippets in SQLite-backed Durable Object storage. Controls replay, rollback, and reuse. |

*Table 3: Components of the Code Mode durable runtime — executor, connectors, and SQLite-backed runtime.*

A typical setup:

```ts
import { createCodemodeRuntime, DynamicWorkerExecutor } from "@cloudflare/codemode";

const runtime = createCodemodeRuntime({
  ctx: this.ctx,
  executor: new DynamicWorkerExecutor({ loader: this.env.LOADER }),
  connectors: [github, repoApi]
});

const tools = { codemode: runtime.tool() };
```

Inside the sandbox, the model gets:

```ts
declare const codemode: {
  search(query: string): Promise<SearchOutput>;
  describe(target: string): Promise<DescribeOutput>;
  step<T>(name: string, fn: () => T | Promise<T>): Promise<T>;
  run(name: string, input?: unknown): Promise<unknown>;
};
```

- `codemode.search()` finds connector methods and saved snippets.
- `codemode.describe()` returns focused TypeScript docs for one target.
- `codemode.step()` records nondeterministic work for replay.
- `codemode.run()` invokes a saved snippet.

Each connector's methods are available as globals, e.g. `github.list_pull_requests({ ... })`.

**Approvals: pause before the side effect.** This makes Code Mode usable for writes, not just reads. When generated code reaches a connector method marked `requiresApproval`:

1. The runtime records the pending action.
2. It **aborts** the current sandbox pass.
3. The application shows the user the method and arguments.
4. If approved, the runtime starts a **new pass with the same source code and execution ID**.
5. Calls already applied return their recorded results instead of running again.
6. The approved call executes, and the program continues.

```text
first pass:   read ── execute ──> result
              write ── pause

approval

second pass:  read ── replay ───> recorded result
              write ── execute ─> result
              next call ────────> continue
```

The generated code stays linear; it does not need to implement pause/resume logic. The runtime handles that around it.

**Replay and rollback.** Replay requires connector calls and `codemode.step()` entries to happen in the same order on every pass; a mismatch is a **replay-divergence** error. Use `codemode.step()` for `Date.now()`, `Math.random()`, or other nondeterministic values that affect control flow. Issue connector calls **sequentially** when an execution might pause — `Promise.all()` can arrive in different orders across passes. **Rollback** walks applied connector calls in reverse and invokes each connector's `revert` implementation. It is **compensation**, not database transaction isolation: the external system may have changed, and methods without `revert` stay applied.

**Snippets and retention.** A **snippet** is saved source from a successful execution; the model can find it with `search()`, inspect it with `describe()`, and run it with `run()`. Snippets turn one-off generated programs into reusable recipes. The model does **not** promote its own code: your application reviews an execution and calls `runtime.saveSnippet()`. Execution state lives in a Durable Object facet with its own SQLite storage, so it survives request completion and hibernation. Default retention is **50 terminal executions**; running/paused executions are not pruned automatically. Each durable replay value has a **1,000,000-character** serialized limit — store large data elsewhere and pass a reference.

This is the difference between "a sandbox that runs code" and "a durable execution engine for tool-using agents." The runtime is what gives you audit, approvals, and recovery.

> [!warning] Technical rigor note: fast-moving experimental SDK limits and MCP spec-era alignment
> Cloudflare's docs still label Code Mode as **experimental**, with possible breaking changes: the pattern is stable but the APIs are not. Dated milestones to re-verify before relying on them: **2025-09-26** client-side SDK with TypeScript API generation and Dynamic Worker sandbox; **2026-02-20** server-side Cloudflare API MCP server (two tools, ~1,000 tokens, 99.9% reduction); **2026-04-14** Code Mode in MCP server portals (52 tools/~9,400 tokens become 2 tools/~600 tokens, 94% reduction); **2026-10-12** docs describing the durable runtime (connectors, approvals, replay, rollback, snippets, SQLite execution history). Concrete limits such as the ~6,000-token hosted result truncation, the 50 terminal-execution retention default, and the 1,000,000-character replay-value cap are implementation-specific and may change. Separately, the source comparison note cites MCP architecture `2025-06-18`; modern MCP documentation uses the `2026-07-28` stateless baseline (see [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]). Code Mode's layering claim does not depend on the MCP revision, but do not present legacy handshake details as current.

### Code Mode vs. MCP: the full comparison matrix

MCP is an open protocol for connecting AI apps to tools, resources, and prompts; Code Mode is a pattern where the model writes code against typed tools and a sandbox executes it.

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

*Table 4: Full MCP-versus-Code-Mode comparison across layer, emitted artifact, discovery, context cost, control flow, security, audit, maturity, and best fit.*

### What each layer owns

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

*Table 5: Responsibility split between MCP and Code Mode. They operate at different layers and compose rather than compete.*

This table is the cleanest way to avoid the "which one wins?" framing. They are not in the same competition.

### How they compose

1. **Server-side Code Mode — an MCP server that exposes code tools.** The Cloudflare API server is still an MCP server: it speaks JSON-RPC, uses OAuth, and responds to `tools/list` and `tools/call`, exposing `search` (code against the OpenAPI spec) and `execute` (code against the authenticated API). Any MCP client can use it without knowing what Code Mode is — the client sees two tools, the server does the sandboxing. This is the "zero client changes" deployment, attractive for public or shared servers.

2. **Client-side Code Mode — an MCP client that wraps tools in code.** The agent fetches the MCP server's `tools/list`, converts schemas into a TypeScript API, and gives the model one `codemode` tool. The MCP protocol is unchanged; the client just uses it differently.

3. **MCP server portals with Code Mode.** An enterprise may have many MCP servers; a **portal** sits in front of them. With Code Mode enabled (for example, `?codemode=search_and_execute`), the portal collapses them into `portal_codemode_search` (discover tools across all upstream servers) and `portal_codemode_execute` (call them through a `codemode` proxy). Cloudflare's published example: four internal MCP servers, **52 tools**, ~**9,400 tokens** of definitions; with Code Mode: **2 tools**, ~**600 tokens**, a **94% reduction** — and the cost stays roughly fixed as more servers are added. This turns MCP from "a catalog you load" into "a capability space you query."

### Cost examples and decision guide

| Scenario | Direct MCP | Code Mode |
| --- | --- | --- |
| Cloudflare API (2,500+ endpoints) | 2,594 tools, ~1.17M tokens | 2 core tools (+ helpers), ~1.1K tokens (~99.9% less) |
| Portal with 4 MCP servers | 52 tools, ~9,400 tokens | 2 tools, ~600 tokens (~94% less) |
| Weather lookup (1 tool, 1 call) | 1 small schema, one call | Code generation + sandbox overhead; direct likely wins |
| 20-page API report | 20 round trips; model sees every page | One program; model sees the final table |

*Table 6: Cost examples comparing direct MCP and Code Mode. Code Mode wins as catalog size or task length grows; direct MCP wins for tiny tasks.*

The lesson is not "Code Mode is always cheaper": Code Mode wins when the catalog is large or the workflow is multi-step; direct MCP wins when the task is small and the tool set is simple.

Decision walkthrough: start from "need an external capability." If an MCP server exists, check whether the task is one or two simple calls — if yes, use direct MCP tool calls; if no and the catalog is large or the logic is multi-step, use Code Mode over MCP (otherwise direct MCP). If no MCP server exists, wrap the API as an MCP server or use a native SDK tool. Once on Code Mode over MCP, if you control the server use server-side Code Mode (`search` + `execute`), otherwise use client-side Code Mode to wrap the MCP tools. If any side effect needs approval, use the durable runtime (pause, approve, replay, rollback); if there are no side effects, a one-shot sandbox is enough.

Rules of thumb:

- **Fewer than ~20 tools, one-shot task** → direct MCP. The overhead of code generation is not worth it.
- **Hundreds or thousands of endpoints** → Code Mode. You cannot load the catalog.
- **Loops, pagination, batch operations, aggregation** → Code Mode. Keep the data in the sandbox.
- **Maximum interoperability, minimum client changes** → MCP with server-side Code Mode.
- **You own the agent and want to wrap existing servers** → client-side Code Mode.
- **Writes, payments, deletions, external messages** → require approval; use the durable runtime if you can.
- **A single sensitive action** → direct MCP with a confirmation prompt may be easier to reason about than generated code.

### Tool Call Firewall: an enforcement pattern you can build yourself

A concrete, language-level companion to sandboxing is the **tool call firewall** pattern: an approval receipt that proves exactly which operation was authorized and executed. The caller application supplies identity; the model supplies only a proposed operation; a compact typed envelope carries a stable request id, role, tool, and relative argument without ambiguous delimiters or control characters.

A worked Rust design (standard library only) illustrates the required layers:

- **Envelope validation.** `call(line, max_bytes)` rejects input over `max_bytes` (`Error::Limit`), rejects any `c.is_control()` character (`Error::Invalid("control character")`), splits on `|`, and requires exactly four nonempty fields `id|role|tool|argument`. That narrow pipe grammar is a local exercise artifact, not a general wire protocol.
- **RBAC and path allowlist (deny by default).** `decide(call)` recognizes only `reader` and `editor`; anything else is `Deny`. The path check is lexical: an argument starting with `.`, containing `\`, or containing any path component that is not `Component::Normal` is denied — rejecting absolute paths, parent components (`..`), backslashes, and hidden top-level paths. The permission matrix is `(_, "read") => Allow`, `("editor", "write") => ApprovalRequired`, everything else `Deny`.
- **Single-use, request-bound approval receipts.** `Approval { request: Call, used: bool }` stores the full typed `Call`, not just an id or tool name, so an approval cannot be reused for a different role, tool, or argument; a mismatched or already-used approval is `Error::Conflict` and leaves `used` unchanged. For writes, `ExecutionApproval` also binds the exact write `content`, so changing the payload fails with `Conflict` before any write occurs.
- **Enforcement at dispatch time.** `decide` answers a policy question about a proposed operation; `dispatch` answers an enforcement question about the actual filesystem. It canonicalizes the workspace root, joins and canonicalizes the target, requires `target.starts_with(&base)` and `target.is_file()` (rejecting symlink escapes even when the relative name has no `..`), caps write content at 16,384 bytes and read size at 16,385 bytes (returning `Limit` above 16,384), and marks the receipt used on success.
- **Bounded audit receipts.** `audit(log, call, decision, max_entries)` enforces a capacity limit before appending, rejects duplicate call ids (`Conflict`) by scanning for the `"{id}\t"` prefix, and appends `id\trole\ttool\t{decision:?}`. The argument is intentionally omitted so secret file names or contents do not leak into audit logs; denied calls are still logged with `Deny`.

The integration boundary matters: this firewall is a file-tool enforcement example and a deny-by-default library gate, not a persistent cross-process authority or OS sandbox; its single-use approvals live in memory within one invocation, and applications must place the gate before every real tool execution.

### Security model and threat table

Code Mode changes the threat model; it does not eliminate it.

| Threat | Control |
| --- | --- |
| Generated code tries to reach the internet | Isolate has no direct `fetch`/`connect`; outbound access is disabled or routed through an explicit handler. |
| Generated code tries to read secrets | No filesystem, no env vars, no credentials in the sandbox. Connectors are already-authenticated interfaces. |
| Generated code calls a destructive tool | Mark the method `requiresApproval`; the runtime pauses and asks the user. |
| OAuth token has too much scope | Downscope at authorization; request only the permissions the task needs. |
| Prompt injection in a tool result steers the code | Treat tool output as untrusted; keep high-impact actions behind approval; log and review executions; bound result sizes. |
| A broad query floods the context | Cap tool results (the hosted server uses ~6,000 tokens by default); filter/aggregate inside the sandbox. |
| A saved snippet becomes a supply-chain risk | Review before saving; snippets are application-approved, not model-approved; re-check connector availability. |

*Table 7: Code Mode threat model and controls.*

The important nuance: **Code Mode reduces the blast radius of a bad model output, but it does not make the model trustworthy.** The generated program can still call every tool you exposed, in any order, with any arguments those tools accept. Authorization and approval are still the real controls. Also remember that **results still go to the model**: Code Mode keeps intermediate data in the sandbox, but the final value you return can contain sensitive data, so truncation, DLP, and result shaping matter.

### Good fit, poor fit, and everyday examples

**Good fit:** large APIs with hundreds or thousands of operations; multi-step workflows where each step depends on the previous result; loops and batches ("for every zone/repo/customer, do X and summarize"); pagination and aggregation; data shaping; reusable recipes; progressive discovery.

**Poor fit:** one simple call with a small fixed tool set; a tiny tool catalog that already fits in context; no sandbox available on the client and no server-side option; maximum per-call transparency where every action must be a discrete, individually approved tool call; strict latency budgets (code generation plus sandbox startup is fast, but not free); tasks where code is the wrong abstraction.

Practical rule: **if the task is one or two calls, use direct MCP; if the task is a workflow over a large API, use Code Mode.**

Everyday examples: **DNS audit** (list every zone, find A/AAAA records pointing at decommissioned IPs, return a table grouped by zone); **Worker inventory** (find Workers without a custom domain, return only the gaps); **incident response** (check DDoS and WAF rulesets for `example.com`, raise sensitivity, show what changed — reads and writes in one auditable execution with approval before the write); **analytics report** (pull 30 days of HTTP analytics, aggregate by country, return top 10); **cross-service chore** (find a ticket, read a linked doc, append the summary — two MCP calls via a portal in Code Mode); **repository maintenance** (for every repo in the org, find open dependency-update PRs older than 30 days and open a tracking issue, with approvals for issue creation). The common thread: the user wants an **outcome**, not a transcript of every API call.

### Common misconceptions

- **"Code Mode replaces MCP"** — No. Server-side Code Mode *is* an MCP server; client-side Code Mode *consumes* MCP servers. MCP remains the connection, discovery, and authorization layer.
- **"MCP is just a tool"** — MCP is a protocol; a tool is one primitive an MCP server can expose. MCP also covers resources, prompts, notifications, sampling, roots, and authorization.
- **"Code Mode is just a code interpreter"** — A code interpreter runs arbitrary code for the user; Code Mode runs model-generated orchestration code against a deliberately limited set of typed tools, usually with no direct network access.
- **"Code Mode is always more efficient"** — For a single weather lookup, direct tool use is likely cheaper and simpler. Code Mode's advantage grows with catalog size and dependent steps, and it adds code-generation tokens, sandbox startup, and debugging complexity.
- **"Code Mode is less secure because the model writes code"** — It can be *more* constrained than direct tool use (no filesystem, no env vars, no direct internet, credentials outside the sandbox, explicit approvals), but it is not automatically safe. The model can still call every exposed tool with any valid arguments.
- **"MCP is insecure, so Code Mode fixes it"** — MCP's security issues are mostly about trust (malicious servers, prompt injection in tool results, over-broad tokens, shadow MCP). Code Mode reduces some blast radius but does not make a malicious tool trustworthy.

The hybrid that will be common: **MCP** to connect to a governed set of servers with standard auth and discovery; **Code Mode** on the server or client to keep context small and compose calls; **approvals** for side effects backed by an execution log; **direct tool calls** for simple, high-stakes actions where a discrete confirmation is clearer.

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

The agent can choose the pattern per task: not "Code Mode everywhere," but **the right interaction mode for the job**.

> [!question]- Think first: Why does Code Mode claim roughly 99.9% input-token reduction for the Cloudflare API, and why is intermediate-result savings often the bigger win for multi-step work?
> **Solution:** The model receives two core tools (~1,100 tokens) instead of ~2,594 tool schemas (~1.17M tokens), removing almost all schema tokens. For multi-step work, loops, pagination, filtering, and aggregation run inside the sandbox, so raw intermediate payloads never round-trip through the model; only the final summary returns, which is what people forget when they compare only schema counts.
> **Why:** Context is consumed both by tool definitions and by every tool result read back into the conversation. Code Mode cuts both terms, and the result-term saving grows with workflow length while the schema-term saving is roughly fixed by catalog size.

Schema savings are only half of the Code Mode argument; the next checkpoint applies the same reasoning to discovering operations inside a huge API.

> [!question]- Think first: An agent needs to "audit DNS across all zones." A native MCP server would expose one tool per endpoint; why is that impractical even with minimal schemas, and what does `search` change?
> **Solution:** Minimal schemas still cost ~244,047 tokens for 2,594 tools (~122% of a 200K context), so the catalog cannot fit. The hosted server's `search` takes JavaScript code executed against the OpenAPI `spec` inside the sandbox and returns only the matching endpoint list or schema, turning upfront catalog loading into progressive discovery of a handful of endpoints.
> **Why:** A large API cannot be represented as one tool per endpoint within a finite context window; moving discovery into code keeps the spec outside the model's context until a specific operation is needed.

Discovery keeps the catalog out of context, and the durable runtime handles the remaining risk when generated code reaches a side effect and must pause for approval.

> [!question]- Think first: In the durable runtime, why must generated code use `codemode.step()` for `Date.now()` and issue connector calls sequentially when an execution might pause?
> **Solution:** On approval, the runtime re-runs the same source code and replays completed connector calls by order. Nondeterministic values must be recorded via `step()` so control flow matches across passes, and `Promise.all()` can complete in different orders across passes, causing a replay-divergence error. Sequential calls guarantee the same recorded order on replay.
> **Why:** Replay is deterministic-log matching keyed by call order and recorded results; concurrent or unrecorded nondeterminism breaks the invariant that already-applied actions are recognized and not executed twice.

## 3. Cross-domain connections

- **Policy as code and CI gates** — The firewall's deny-by-default matrix and bounded audit rows are the same shape as infrastructure policy checks: see [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as Code, Compliance, and FinOps]].
- **Identity and RBAC** — Role checks and downscoped OAuth scopes echo cloud identity boundaries: see [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/02_RBAC|Azure RBAC]] and [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/01_Microsoft_Entra_ID|Microsoft Entra ID]].
- **Isolation versus containers** — Dynamic Workers and microVM/Docker sandboxes sit on the isolation spectrum described in [[Self-Hosting/03_Docker_Containers_and_Networking|Docker Containers and Networking]]: shared-kernel isolates are fast but coarser than a dedicated VM boundary.
- **Audit logging** — Bounded, argument-free audit rows are designed for centralized ingestion: see [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs|Universal Forwarder Inputs and Outputs]] and [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture and SPL Essentials]].
- **Reusable pipelines** — Snippets are application-reviewed, versioned automation artifacts, similar to reusable workflow definitions in [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions Workflows, Runners, and Reusable Pipelines]].

## 4. Common traps and troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Tool definitions consume the whole window before the task starts | One-tool-per-endpoint catalog, schemas loaded eagerly | Use Code Mode with `search`/`describe` or a server-side `search` + `execute` server; consider a portal |
| Model reads megabytes of raw JSON across 20 round trips | Direct tool calls for pagination/aggregation | Move loops, pagination, and filtering into one sandbox program; return only the final summary |
| Tool result is silently cut off mid-object | Hosted server ~6,000-token truncation (`--- TRUNCATED ---`) | Filter/aggregate in code; if the client bounds results itself, consider `?truncateToolResult=false` carefully |
| Replay fails with a divergence error after approval | `Date.now()`, `Math.random()`, or `Promise.all()` changed call order | Wrap nondeterminism in `codemode.step()`; issue connector calls sequentially |
| Approved write runs twice or applies the wrong payload | Approval bound only to an id or tool name, or replay re-executes completed calls | Bind approvals to the full typed request and exact content; enforce single-use receipts; mark main methods `requiresApproval` |
| Sandboxed write escapes the workspace directory | Lexical path check only; symlink resolves outside root | Canonicalize base and target, require `starts_with(base)` and `is_file()` at dispatch time |
| Secret appears in audit logs | Logging full tool arguments | Log id, role, tool, and decision only; omit arguments/content |
| Prompt injection in tool output triggers a destructive call | Treating retrieved content as trusted instruction | Keep high-impact actions behind approval, log and review executions, bound result sizes, treat tool output as untrusted |
| OAuth token grants more than the task needs | Broad authorization scope | Downscope at authorization; request only task permissions; keep credentials outside the sandbox |

*Table 8: Code Mode operational failure modes and fixes.*

Bad versus good:

- **Bad:** "Let the model call a shell with an API key in an env var and hope the prompt is safe." **Good:** "Give it a fresh isolate with no filesystem, no env vars, no direct egress, and explicit authenticated bindings plus approvals for writes."
- **Bad:** "Load every tool schema up front because the model might need it." **Good:** "Expose `search`/`execute` or `describe` so the model discovers only the operations it needs."
- **Bad:** "Rollback means the operation never happened." **Good:** "Rollback is compensation in reverse; methods without `revert` stay applied and external systems may have changed."

## 5. Expert judgment (when to use and when not to)

| Dimension | Direct MCP tool calls | Code Mode (one-shot sandbox) | Code Mode + durable runtime |
| --- | --- | --- | --- |
| **Catalog size** | Small (fewer than ~20 tools) | Large APIs / portals | Large APIs / portals |
| **Workflow shape** | One or two calls | Multi-step loops, pagination, aggregation | Multi-step with writes and pausing |
| **Context cost** | Scales with schemas + every result | Fixed small surface + final result | Fixed small surface + final result + search metadata |
| **Latency** | Lowest per call | Code generation + sandbox startup | Adds approval round trips and replay |
| **Security posture** | Discrete per-call approvals | Isolated code, no egress, bindings only | Isolated code + receipts, replay, rollback, audit |
| **Complexity** | Low | Medium | High (SQLite-backed runtime, replay semantics) |
| **Best for** | Simple tasks, small tool sets, interoperability | Read-only or single-shot workflows over large APIs | Side-effecting workflows needing approvals and recovery |

*Table 9: Direct MCP versus one-shot Code Mode versus durable Code Mode across catalog size, workflow, cost, latency, security, complexity, and fit.*

Anti-patterns to avoid: forcing Code Mode for a single "send this message" action; disabling result truncation without bounding the query; saving model-generated snippets without application review; treating rollback as transactional isolation; relying on a sandbox alone for authorization instead of scoping tokens and gating writes.

## 6. Key takeaways

- Code Mode cuts two costs: tool-schema tokens (thousands of schemas → a small typed surface) and intermediate-result tokens (raw data stays in the sandbox).
- On the Cloudflare API, two tools (~1,100 tokens) replace 2,594 schemas (~1.17M tokens), ~99.9% less; portals show ~94% reductions.
- MCP and Code Mode are different layers: protocol/connection/authorization versus orchestration/execution/context management; they compose in either direction.
- Server-side Code Mode works with any MCP client; client-side Code Mode wraps existing MCP tools in a generated TypeScript API.
- Isolation is by construction: fresh V8 isolates with no filesystem, no env vars, no direct egress, and allowlisted authenticated bindings.
- The durable runtime adds approvals (`requiresApproval`), deterministic replay (`codemode.step()`), compensation rollback, snippets, and bounded execution retention.
- Approvals must bind the full typed request and payload, be single-use, and validate at dispatch time by canonicalizing paths to stop symlink escapes.
- Code Mode reduces blast radius but does not make the model trustworthy; token scoping, approvals, result shaping, and audit remain essential [1][2][3].

## Active recall

### Question 1

Why is Code Mode described as a different way of *using* MCP rather than a replacement for it?

> [!success]- Show solution
> **Answer:** Server-side Code Mode *is* an MCP server exposing `search` and `execute`; client-side Code Mode *consumes* MCP servers and wraps their tools. MCP remains the connection, discovery, transport, and authorization layer; Code Mode changes what the model emits and where intermediate data lives.
>
> **Why:** The two operate at different layers — protocol versus tool-use pattern — so they compose in either direction and can also be used independently (Code Mode over native SDKs, MCP with direct tool calls).

### Question 2

In client-side Code Mode, why can the model not leak the MCP server's API key, and what capability boundary replaces network filtering?

> [!success]- Show solution
> **Answer:** The Dynamic Worker has no filesystem, no environment variables, and no direct `fetch`/`connect` internet access. Its only path out is the generated TypeScript API, which is backed by RPC to the agent loop where credentials live. The boundary is the explicit set of bindings you expose.
>
> **Why:** Isolation is by construction rather than by prompt or network filtering; the generated code cannot use a token it never had, and it can call only the exposed tools and nothing else.

### Question 3

What happens during the durable runtime's approval flow, and why does the second pass return recorded results for already-applied calls?

> [!success]- Show solution
> **Answer:** The runtime records the pending action, aborts the sandbox pass, shows the method and arguments to the user, and after approval starts a new pass with the same source code and execution ID. Completed connector calls are matched to their recorded results instead of executing again; the approved call executes and the program continues.
>
> **Why:** Replay relies on deterministic ordering of connector calls and `codemode.step()` entries. Returning recorded results prevents duplicate side effects while keeping the generated code linear without manual pause/resume logic.

### Question 4

A user's firewall allows `reader` to read `notes.md`. An attacker replaces `notes.md` with a symlink to `/etc/passwd`. Which layer stops the read and which layer misses it?

> [!success]- Show solution
> **Answer:** The lexical `decide` layer misses it because `notes.md` is a normal relative path with no `..` or backslash. The `dispatch` layer stops it by canonicalizing the workspace root and the joined target, then requiring `target.starts_with(&base)` and `target.is_file()`.
>
> **Why:** `decide` answers a policy question about the proposed operation's text; `dispatch` answers the enforcement question against the actual filesystem, where symlinks can resolve outside the allowlisted root.

### Question 5

When should you choose direct MCP over Code Mode, and when does the durable runtime become necessary?

> [!success]- Show solution
> **Answer:** Choose direct MCP for simple tasks with a small tool set (roughly fewer than 20 tools, one or two calls), maximum per-call transparency, or a single sensitive action where a discrete confirmation is clearer. The durable runtime matters when there are side effects requiring approval, plus replay, rollback, and audit across pauses.
>
> **Why:** Code Mode adds code-generation tokens, sandbox startup, and runtime complexity; its advantage grows with catalog size and dependent steps, while writes, payments, deletions, or external messages need request-bound approvals and recovery that a one-shot sandbox does not provide.

### Question 6

A tool returns a 1 MB JSON array and the model's context bloats. Name the two token terms in the direct-versus-Code-Mode cost equations and which one Code Mode addresses by keeping data in the sandbox.

> [!success]- Show solution
> **Answer:** Schema tokens ($\sum_{i=1}^M s_i$) and per-call result tokens ($\sum_{j=1}^k (c_{\text{call}}(j) + r_j)$). Code Mode reduces the schema term to $S_{\text{code}}$ and keeps intermediate results $r_j$ inside the sandbox, returning only $r_{\text{final}}$; the result-term saving grows with the number of dependent calls $k$.
>
> **Why:** Every raw intermediate result in direct tool use is resent to the model, whereas Code Mode runs loops, filters, and aggregation inside the sandbox and returns a compact summary.

## References

[1] Cloudflare blog — *Code Mode: the better way to use MCP* (2025-09-26) and *Code Mode: give agents an entire API in 1,000 tokens* (2026-02-20); Cloudflare Agents docs — Code Mode, how it works, MCP integration, MCP server patterns. — Pattern origin, token math, Dynamic Worker isolation, and durable runtime.

[2] Cloudflare blog — *Scaling MCP adoption: reference architecture* (2026-04-14). — MCP server portals and Code Mode reduction figures (52 tools/~9,400 tokens to 2 tools/~600 tokens).

[3] Xingyao Wang, Yangyi Chen, Lifan Yuan et al. (2024). *Executable Code Actions Elicit Better LLM Agents (CodeAct).* arXiv:2402.01030. https://arxiv.org/abs/2402.01030 — Shows executable code actions and a sandboxed interpreter outperform JSON tool calls for complex multi-step tasks.

[4] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* arXiv:2302.04761. https://arxiv.org/abs/2302.04761 — Language models can learn structured external tool calls.

[5] Shishir G. Patil, Tianjun Zhang, Xin Wang et al. (2023). *Gorilla: Large Language Model Connected with Massive APIs.* arXiv:2305.15334. https://arxiv.org/abs/2305.15334 — Large API catalogs and documentation-grounded tool calling.

[6] Maarten Grootendorst & Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Primary book: Ch. 5 Tooling, used for the tool-use loop and invocation framing.
