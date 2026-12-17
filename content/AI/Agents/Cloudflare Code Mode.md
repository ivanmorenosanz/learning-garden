---
tags: [cloudflare, code-mode, mcp, ai, agents, learning]
created: 2026-10-24
updated: 2026-10-24
source:
  - https://blog.cloudflare.com/code-mode/
  - https://blog.cloudflare.com/code-mode-mcp/
  - https://blog.cloudflare.com/enterprise-mcp/
  - https://developers.cloudflare.com/agents/tools/codemode/
  - https://developers.cloudflare.com/agents/tools/codemode/how-it-works/
  - https://developers.cloudflare.com/agents/tools/codemode/mcp/
  - https://developers.cloudflare.com/agents/model-context-protocol/codemode/
  - https://github.com/cloudflare/mcp
---

# Cloudflare Code Mode

> Up: [[AI/Agents/Agents|AI Agents]]

> [!summary] In one sentence
> **Code Mode is a tool-use pattern where the model writes a small program against typed tools, a sandbox executes it, and only the final result returns to the model** — instead of the model making one tool call at a time and reading every intermediate result back into its context.

Cloudflare did not invent the general idea of "let the model write code to call tools," but it popularized the name **Code Mode** and built a concrete implementation: an SDK, a durable runtime, and a hosted MCP server for the entire Cloudflare API. Anthropic explored the same pattern as [**Code Execution with MCP**](https://www.anthropic.com/engineering/code-execution-with-mcp); Goose and other agents have similar features.

The most important thing to understand:

> **Code Mode is not a replacement for MCP. It is a different way of *using* MCP.**
> MCP is the connection standard. Code Mode is the programming model layered on top.

## What exactly is "Cloudflare Code Mode"?

The name refers to three related things, which is why it can be confusing:

| Thing | What it is |
| --- | --- |
| **The pattern** | The model writes code that calls tools, instead of emitting one tool call per step. The code is the plan. |
| **The SDK / runtime** | `@cloudflare/codemode`, part of the Cloudflare Agents SDK. It provides a sandboxed executor, connectors, and a durable runtime with approvals and replay. |
| **The hosted server** | `https://mcp.cloudflare.com/mcp` — an MCP server for the entire Cloudflare API that uses server-side Code Mode, exposing `search` and `execute` instead of ~2,500 individual tools. |

It is **not**:

- a new foundation model;
- a general-purpose code interpreter or notebook;
- a replacement for APIs, MCP, or authorization;
- automatically cheaper for every task (a single simple call can be cheaper with direct tool use).

The pattern is portable. The Cloudflare-specific parts are the Worker Loader sandbox, the `@cloudflare/codemode` SDK/runtime, and the hosted Cloudflare API server.

## Why it exists: the context-window math

Every tool definition you give a model is text in its context. A tool with a name, description, and JSON Schema can easily cost hundreds of tokens. Load 2,500 of them and the context is gone before the user has asked anything.

Cloudflare's own API is the extreme example:

| Approach                       |                Tools exposed | Approx. tokens | Share of a 200K context |
| ------------------------------ | ---------------------------: | -------------: | ----------------------: |
| Raw OpenAPI spec in the prompt |                            — |     ~2,000,000 |                   ~977% |
| Native MCP, full schemas       |                        2,594 |     ~1,170,523 |                   ~585% |
| Native MCP, minimal schemas    |                        2,594 |       ~244,047 |                   ~122% |
| **Code Mode**                  | **2 core tools (+ helpers)** |     **~1,100** |               **~0.5%** |

That is roughly a **99.9% reduction** in input tokens for the Cloudflare API. The exact numbers depend on the tokenizer and the schemas, but the shape of the problem is real: a large API cannot be exposed as one tool per endpoint.

There are **two separate savings**:

1. **Schema tokens** — the model no longer receives thousands of tool definitions.
2. **Intermediate-result tokens** — in direct tool use, every result must go back through the model before the next call. In Code Mode, loops, pagination, filtering, and aggregation happen inside the sandbox; only the final value returns.

The second one is often the bigger win for multi-step work, and it is the one people forget.

## The core idea: code as the plan

### Direct tool use

```text
model → call tool A → result → model → call tool B → result → model → call tool C → final answer
```

Every arrow back into the model costs tokens and latency. The model has to read data it may not need, remember it, and copy the relevant part into the next call. With three dependent calls, the model is doing the work of a scheduler and a data pipeline.

### Code Mode

```text
model → write one program → sandbox runs A, B, C, loops/filters/aggregates → final result → model
```

The model still decides *what* to do, but the sandbox handles *how* to sequence it. The program can:

- call several tools in order;
- loop over a list of zones, repositories, or records;
- paginate until done;
- branch on an earlier result;
- filter and reshape data;
- return only the summary the user needs.

The model's output is a **compact executable plan**, not a sequence of JSON tool calls.

### Why models might be better at this

Cloudflare's argument is simple: LLMs have seen enormous amounts of real code, but only a contrived, synthetic set of "tool call" formats. Tool calling uses special tokens that do not appear in natural text. Code is native training data. So asking a model to write a TypeScript/JavaScript function can be more reliable than asking it to choose among hundreds of synthetic tool schemas.

That is a strong argument, not a universal law. Code Mode quality still depends on the model, the type definitions, the sandbox, and the task. A bad model writing code can fail just as confidently as a bad model choosing tools.

## Two deployment shapes

Code Mode can run on either side of the MCP connection.

| | **Client-side Code Mode** | **Server-side Code Mode** |
| --- | --- | --- |
| Where generated code runs | In the agent's sandbox (e.g., a Dynamic Worker) | In the MCP server's sandbox |
| Who needs sandbox access | The agent host | Only the server |
| What the MCP client sees | One `codemode` tool (or a `code` tool) | `search` + `execute` (plus optional helpers) |
| Client changes required | Yes — use the SDK or equivalent | No — any MCP client works |
| Discovery | SDK converts MCP schemas to TypeScript; can search/describe | Server keeps the OpenAPI spec; model searches it with code |
| Best for | Your own agent, wrapping existing MCP servers | A public or shared MCP server, large APIs, zero client changes |
| Examples | Cloudflare Agents SDK, Goose, Anthropic programmatic tool calling | Cloudflare API MCP server, MCP server portals |

The rest of this note covers both, then the durable runtime that sits underneath.

Cloudflare documents two **server-side patterns**:

- **Single code tool** — wrap an existing MCP server and expose one `code` tool. Its description contains generated TypeScript definitions for every upstream tool. Good when the catalog is manageable.
- **Search and execute** — expose `search` and `execute`. Keep a large OpenAPI spec in the sandbox and let the model discover operations progressively. Good for huge APIs.

The hosted Cloudflare API server uses the second pattern.

## Server-side Code Mode: the Cloudflare API MCP server

The hosted server is the clearest example because the API is huge and the numbers are public.

**Endpoint:** `https://mcp.cloudflare.com/mcp`

**Auth:** OAuth 2.1 (recommended) or a Cloudflare API token as a bearer token for CI/CD. OAuth scopes are downscoped to the permissions the user approves. The server uses Cloudflare's Workers OAuth Provider.

**Tool surface:** two core tools, `search` and `execute`; the current server also exposes `docs` (search Cloudflare documentation) and `whoami` (identify the connected account). The exact count is a few lightweight tools, not thousands.

### `search` — discover the API without loading it

`search` takes **JavaScript code**, not a text query. The code runs against a `spec` object: the full Cloudflare OpenAPI document with `$refs` pre-resolved. The spec stays in the sandbox. Only the return value enters the model's context.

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

The model gets a short list of endpoints. It can also drill into a schema before calling it:

```js
async () => {
  const op = spec.paths["/zones/{zone_id}/rulesets"]?.get;
  const schema = op?.responses?.["200"]?.content?.["application/json"]?.schema;
  return schema; // inspect the shape, enums, required fields
}
```

This is **progressive discovery**: the model pulls only the definitions it needs, on demand, instead of receiving the entire API up front.

> [!note] `search` means two different things in Cloudflare's docs
> - In the **hosted API server**, `search({ code })` is code that filters the OpenAPI spec.
> - In the **durable SDK runtime**, `codemode.search("query")` is a ranked search over connector methods and saved snippets.
>
> Both are progressive discovery, but the interface is different.

### `execute` — act on the API

`execute` also takes JavaScript, but the sandbox gets a `cloudflare.request()` client. The client is already authenticated; the code never sees the token.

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

This single tool call can list zones, paginate DNS records, filter them, and return a compact report. In direct tool use, that would be many round trips through the model — and the model would see every raw record.

### What runs the code

Both `search` and `execute` run in a **Dynamic Worker** (the Dynamic Worker Loader API): a lightweight V8 isolate created on demand.

- Starts in **milliseconds**, uses a few megabytes of memory.
- One fresh isolate per execution; no container, no prewarming, no reuse.
- **No filesystem**, no environment variables, no Node.js APIs by default.
- **External `fetch()` and `connect()` are blocked** unless the host explicitly provides an outbound handler.
- The only capabilities are the bindings the host gives it: the spec object, the `cloudflare.request()` client, etc.

This is a different security model from "run a container and hope the prompt is good." The sandbox is isolated *by construction*; access is allowlisted through bindings rather than blocked through network filtering.

### The flow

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

Notice what stays the same: the client still speaks **MCP** (`tools/call`), the server still enforces **authorization**, and the API still receives normal HTTP requests. Code Mode changes the *inside* of the tool call, not the protocol around it.

### A real walkthrough: "protect my origin from DDoS"

Cloudflare's blog uses this example, and it shows why the pattern is more than a token trick:

1. **Search for the right endpoints.** The model writes code over `spec.paths` to find WAF and ruleset endpoints for a zone. It narrows 2,500+ endpoints to about ten.
2. **Inspect the schema.** It reads the `phase` enum from the ruleset response schema and learns it needs `ddos_l7` and `http_request_firewall_managed`.
3. **Check what exists.** It calls `execute` to list the zone's rulesets and sees the managed DDoS and WAF rulesets are already there.
4. **Read the current configuration.** It chains a GET for the DDoS entrypoint and a GET for the WAF entrypoint in one execution.

The whole operation took **four tool calls**, and the full OpenAPI spec never entered the model's context. In a native MCP design, the model would have had to choose from thousands of endpoint tools and read every intermediate response.

### Result truncation

The hosted server caps each tool result at about **6,000 tokens** by default to prevent one broad query from flooding the context. Oversized JSON stays valid JSON: lists keep their first items, long strings are clipped, and cuts are marked `--- TRUNCATED ---`.

If your client already bounds results (for example, by writing them to a file), you can disable the cap with `?truncateToolResult=false`. Do that carefully; a broad query can return megabytes.

The same `execute` path also handles Cloudflare's **GraphQL Analytics API**: the model writes a GraphQL query and posts it through `cloudflare.request()`, then filters or aggregates the result inside the sandbox.

## Client-side Code Mode: the Agents SDK

In client-side Code Mode, the agent keeps its own sandbox and wraps its tools — including MCP tools — in a generated TypeScript API.

### The basic shape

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

Only the final array comes back. The raw issue list stays in the sandbox.

### The security property

The sandbox has **no direct internet access**. Its only path to the outside world is the TypeScript API, which is backed by RPC to the agent loop. The agent loop holds the MCP connection and the credentials.

That gives two useful properties:

- **No API keys in generated code.** The model cannot write code that leaks a token it never had.
- **A well-defined capability boundary.** The model can call the tools you exposed, and nothing else. Network-level filtering is replaced by explicit bindings.

### `console.log` and results

In the original SDK design, the sandbox returned results by capturing `console.log()` output. When the script finishes, the logs are passed back to the agent. Newer integrations can also return the function's value directly. Either way, the principle is the same: **the model reads a summary, not the whole execution trace.**

## The durable runtime (2026)

The current `@cloudflare/codemode` package goes beyond a one-shot sandbox. It adds a **durable runtime** around the executor and connectors.

### The pieces

| Piece | Responsibility |
| --- | --- |
| **Executor** | Runs one block of generated code in an isolate. Stores no state. `DynamicWorkerExecutor` creates a fresh Worker per pass. |
| **Connectors** | Bridge host-side services into the sandbox. A connector named `github` becomes a `github` global; an MCP connector wraps MCP tools; an OpenAPI connector wraps an API; custom connectors are possible. |
| **Runtime** | Records executions, connector calls, approvals, and snippets in SQLite-backed Durable Object storage. Controls replay, rollback, and reuse. |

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

### Approvals: pause before the side effect

This is the feature that makes Code Mode usable for writes, not just reads.

When generated code reaches a connector method marked `requiresApproval`:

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

The generated code stays linear. It does not need to implement pause/resume logic. The runtime handles that around it.

### Replay and rollback

- **Replay** requires connector calls and `codemode.step()` entries to happen in the same order on every pass. A mismatch is a **replay-divergence** error.
- Use `codemode.step()` for `Date.now()`, `Math.random()`, or other nondeterministic values that affect control flow.
- Issue connector calls **sequentially** when an execution might pause. `Promise.all()` can arrive in different orders across passes.
- **Rollback** walks applied connector calls in reverse and invokes each connector's `revert` implementation. It is **compensation**, not database transaction isolation: the external system may have changed, and methods without `revert` stay applied.

### Snippets and retention

- A **snippet** is saved source from a successful execution. The model can find it with `search()`, inspect it with `describe()`, and run it with `run()`. Snippets turn one-off generated programs into reusable recipes.
- The model does **not** promote its own code. Your application reviews an execution and calls `runtime.saveSnippet()`.
- Execution state lives in a Durable Object facet with its own SQLite storage, so it survives request completion and hibernation.
- Default retention is 50 terminal executions; running/paused executions are not pruned automatically.
- Each durable replay value has a **1,000,000-character** serialized limit. Store large data elsewhere and pass a reference.

This is the difference between "a sandbox that runs code" and "a durable execution engine for tool-using agents." The runtime is what gives you audit, approvals, and recovery.

## Security model

Code Mode changes the threat model. It does not eliminate it.

| Threat | Control |
| --- | --- |
| Generated code tries to reach the internet | Isolate has no direct `fetch`/`connect`; outbound access is disabled or routed through an explicit handler. |
| Generated code tries to read secrets | No filesystem, no env vars, no credentials in the sandbox. Connectors are already-authenticated interfaces. |
| Generated code calls a destructive tool | Mark the method `requiresApproval`; the runtime pauses and asks the user. |
| OAuth token has too much scope | Downscope at authorization; request only the permissions the task needs. |
| Prompt injection in a tool result steers the code | Treat tool output as untrusted; keep high-impact actions behind approval; log and review executions; bound result sizes. |
| A broad query floods the context | Cap tool results (the hosted server uses ~6,000 tokens by default); filter/aggregate inside the sandbox. |
| A saved snippet becomes a supply-chain risk | Review before saving; snippets are application-approved, not model-approved; re-check connector availability. |

The important nuance: **Code Mode reduces the blast radius of a bad model output, but it does not make the model trustworthy.** The generated program can still call every tool you exposed, in any order, with any arguments those tools accept. Authorization and approval are still the real controls.

Also remember that **results still go to the model**. Code Mode keeps intermediate data in the sandbox, but the final value you return can contain sensitive data. Truncation, DLP, and result shaping matter.

## When to use Code Mode — and when not to

### Good fit

- **Large APIs** with hundreds or thousands of operations (Cloudflare, Kubernetes, a big internal platform).
- **Multi-step workflows** where each step depends on the previous result.
- **Loops and batches** — "for every zone/repo/customer, do X and summarize."
- **Pagination and aggregation** — fetch all pages, compute a total, return one row.
- **Data shaping** — the model needs a small answer from a large response.
- **Reusable recipes** — save a working program as a snippet.
- **Progressive discovery** — the model should learn the API as it goes, not receive the whole catalog.

### Poor fit

- **One simple call** with a small, fixed tool set. Direct tool use is simpler and may be cheaper.
- **A tiny tool catalog** where the schemas already fit comfortably in context.
- **No sandbox available** on the client and no server-side Code Mode option.
- **Maximum per-call transparency** — some teams prefer every action to be a discrete, individually approved tool call.
- **Strict latency budgets** — code generation plus sandbox startup is fast, but not free.
- **Tasks where code is the wrong abstraction** — a single "send this message" action does not need a program.

### A practical rule

> If the task is **one or two calls**, use direct MCP.
> If the task is **a workflow over a large API**, use Code Mode.

## Everyday examples

These are the kinds of requests where Code Mode feels natural:

- **DNS audit** — "List every zone, find A/AAAA records pointing at decommissioned IPs, and return a table grouped by zone." One `execute` loops over zones and records; the model sees only the table.
- **Worker inventory** — "Find Workers without a custom domain and list their routes." The code lists scripts, checks routes, and returns only the gaps.
- **Incident response** — "Check the DDoS and WAF rulesets for `example.com`, raise sensitivity if they are still on default, and show me what changed." Reads and writes in one auditable execution, with approval before the write.
- **Analytics report** — "Pull 30 days of HTTP analytics, aggregate by country, and return the top 10." The GraphQL query and aggregation run in the sandbox; only the top 10 rows return.
- **Cross-service chore** — "Find the Jira ticket, read the linked Google Drive doc, append the summary to the ticket." With an MCP server portal in Code Mode, this can be two MCP calls: one `search` for the tool names, one `execute` for the whole chain.
- **Repository maintenance** — "For every repo in the org, find open Dependabot PRs older than 30 days and open a tracking issue." A loop over repos, with approvals for issue creation.

The common thread: the user wants an **outcome**, not a transcript of every API call.

## Current status and timeline

| Date | Milestone |
| --- | --- |
| **2025-09-26** | Cloudflare publishes "Code Mode: the better way to use MCP" — client-side SDK, TypeScript API generation, Dynamic Worker sandbox. |
| **2026-02-20** | Cloudflare launches the server-side Code Mode MCP server for the entire Cloudflare API: two tools, ~1,000 tokens, 99.9% reduction. |
| **2026-04-14** | Code Mode comes to MCP server portals: many upstream servers collapse into `portal_codemode_search` and `portal_codemode_execute`; 52 tools/~9,400 tokens become 2 tools/~600 tokens (94% reduction). |
| **2026-10-12** | Docs describe the durable runtime: connectors, approvals, replay, rollback, snippets, SQLite-backed execution history. |

> [!warning] Experimental
> Cloudflare's docs still label Code Mode as **experimental**, with possible breaking changes. The pattern is stable; the APIs are not. Check the current docs before building production dependencies.

## Sources

- [Code Mode: the better way to use MCP](https://blog.cloudflare.com/code-mode/) — original client-side design, TypeScript conversion, Dynamic Worker sandbox.
- [Code Mode: give agents an entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp/) — server-side Cloudflare API MCP server, `search`/`execute`, token math.
- [Scaling MCP adoption: reference architecture](https://blog.cloudflare.com/enterprise-mcp/) — MCP server portals, Code Mode at the portal, 94% reduction example.
- [Cloudflare Agents docs — Code Mode](https://developers.cloudflare.com/agents/tools/codemode/) — integration surfaces and when to use Code Mode.
- [How Code Mode works](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/) — executor, connectors, durable runtime, approvals, replay, rollback.
- [Use MCP tools with Code Mode](https://developers.cloudflare.com/agents/tools/codemode/mcp/) — `McpConnector`, generated methods, approvals.
- [Code Mode MCP server patterns](https://developers.cloudflare.com/agents/model-context-protocol/codemode/) — single-code-tool vs search-and-execute.
- [Anthropic — Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) — an independent exploration of the same pattern.
- [cloudflare/mcp on GitHub](https://github.com/cloudflare/mcp) — the hosted server, tool surface, token comparison, configuration.

Related: [[AI/Agents/MCP|MCP — Model Context Protocol]] · [[AI/Agents/Code Mode vs MCP|Code Mode vs MCP]] · [[AI/Agents/Agents|AI Agents]]
