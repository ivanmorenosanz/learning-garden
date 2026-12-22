---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Cloudflare — Code Mode: the better way to use MCP (2025-09-26)"
  - "Cloudflare — Code Mode: give agents an entire API in 1,000 tokens (2026-02-20)"
  - "Cloudflare — Scaling MCP adoption: reference architecture (2026-04-14)"
  - "Cloudflare Agents documentation — Code Mode, how it works, MCP integration, server patterns"
  - "Anthropic Engineering — Code execution with MCP"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]]"
tags:
  - ai
  - ai-engineering
  - agents
  - code-mode
  - sandboxes
  - mcp
  - security
  - course
created: 2026-12-22
updated: 2026-12-22
---

# 06 Code Mode

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]]

**In one sentence:** Code Mode is a tool-use pattern where the model writes a small program against typed tools, a sandbox executes it, and only the final result returns to the model instead of one tool call and one raw result per step.

## Chapter objective

By the end of this chapter you will be able to:

- Explain both token savings in Code Mode: schema compression and keeping intermediate results inside the sandbox.
- Describe how Dynamic Worker isolates and typed bindings enforce sandbox capabilities.
- Walk through the durable runtime's pause, approve, replay, and rollback flow for generated code with side effects.
- Decide when Code Mode is a good fit and when direct tool calls are simpler or safer.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]] for the complete implementation details, security table, and reference examples.
- [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]] and [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]] for MCP tools and JSON-RPC.
- Basic JavaScript or TypeScript and familiarity with sandbox and approval concepts.

## Guided walkthrough

### The context-window math and two savings

Every tool definition consumes context tokens. The Cloudflare API is the extreme case: a raw OpenAPI spec is roughly 2,000,000 tokens, native MCP with full schemas is about 1.17 million tokens across 2,594 tools, and Code Mode exposes two core tools plus helpers for about 1,100 tokens, roughly a 99.9% reduction.

| Approach | Tools exposed | Approximate tokens | Share of a 200K window |
|---|---|---|---|
| Raw OpenAPI spec in prompt | Not applicable | About 2,000,000 | About 977% |
| Native MCP, full schemas | 2,594 | About 1,170,523 | About 585% |
| Native MCP, minimal schemas | 2,594 | About 244,047 | About 122% |
| Code Mode | 2 core tools plus helpers | About 1,100 | About 0.5% |

The second savings matters more for multi-step work: in direct tool use every intermediate result returns to the model; in Code Mode loops, pagination, filtering, and aggregation happen in the sandbox and only the final value returns. The model emits a compact executable plan rather than a sequence of JSON tool calls.

```mermaid
flowchart LR
    subgraph Direct["Direct tool use"]
        M1["Model"] --> T1["Tool A"] --> R1["Raw result"]
        R1 --> M2["Model"] --> T2["Tool B"] --> R2["Raw result"]
        R2 --> M3["Model"]
    end
    subgraph Code["Code Mode"]
        M4["Model writes one program"] --> SB["Sandbox runs A, B, loops, filters, aggregates"] --> OUT["Final result"] --> M5["Model"]
    end
```

Cloudflare also argues models have seen far more real code than synthetic tool-call formats, so writing a typed function may be more reliable than choosing among hundreds of schemas. That is a strong argument rather than a law: output quality still depends on the model, type definitions, sandbox, and task.

### Two deployment shapes

Client-side Code Mode runs generated code in the agent's own sandbox: the client fetches MCP schemas, converts them into a TypeScript API, and exposes one `codemode` tool. Server-side Code Mode runs code inside the MCP server's sandbox and requires no client changes, exposing either a single `code` tool or `search` and `execute` for large APIs.

The hosted Cloudflare API MCP server at `https://mcp.cloudflare.com/mcp` uses server-side `search` and `execute`, along with lightweight `docs` and `whoami` tools. `search` takes JavaScript code that filters the `spec` object, keeping the full OpenAPI document inside the sandbox; `execute` takes JavaScript with an authenticated `cloudflare.request()` client so code never sees the token.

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

One call lists zones, paginates DNS records, filters, and returns a compact report; only that report enters context. The hosted server also truncates each tool result at about 6,000 tokens by default, keeping JSON valid and marking cuts with `--- TRUNCATED ---`; clients can disable the cap with `?truncateToolResult=false` when they already bound results.

### Dynamic Worker sandboxes

Both `search` and `execute` run in a Dynamic Worker: a lightweight V8 isolate created on demand. It starts in milliseconds, uses a few megabytes, creates one fresh isolate per execution with no container or prewarming, has no filesystem, environment variables, or Node.js APIs by default, and blocks external `fetch()` and `connect()` unless the host provides an outbound handler. Capabilities come only from explicit bindings such as the spec object or authenticated request client. The sandbox is isolated by construction, with allowlisted bindings rather than network filtering alone.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent host
    participant L as LLM
    participant S as Cloudflare MCP server
    participant W as Dynamic Worker isolate
    participant API as Cloudflare API

    U->>A: Audit DNS across all my zones
    A->>L: Tools search, execute, docs, whoami
    L->>A: tools/call search with code
    A->>S: MCP tools/call
    S->>W: Run code against spec.paths
    W-->>S: Matching endpoints
    S-->>A: Tool result
    A->>L: Endpoint list
    L->>A: tools/call execute with code
    A->>S: MCP tools/call
    S->>W: Run code with cloudflare.request()
    W->>S: request method and path
    S->>API: Authenticated HTTP
    API-->>S: JSON
    S-->>W: JSON
    W-->>S: Final compact value
    S-->>A: Tool result
    A->>L: Compact report
    L-->>U: Summary
```

Notice the protocol stays MCP: the client still sends `tools/call`, the server still enforces authorization, and the API receives normal HTTP requests. Code Mode changes what happens inside the tool call.

In a real Cloudflare walkthrough, protecting an origin from DDoS took four tool calls: search WAF and ruleset endpoints, inspect the phase enum, list existing rulesets, and read the current DDoS and WAF entrypoint configuration in one execution. The full spec never entered the model's context.

### Client-side runtime and durable approvals

In the Agents SDK, `codemode()` turns tool definitions into a TypeScript API, gives the model one outer tool, runs generated functions in a Dynamic Worker, routes calls back to real tools or MCP servers via RPC, and returns captured output. Only the final array returns; raw results stay in the sandbox. Callback RPC routes through the agent loop, which holds MCP connections and credentials, so generated code has no API keys and no direct internet access.

The durable `@cloudflare/codemode` runtime adds an executor, connectors, and a SQLite-backed Durable Object runtime that records executions, connector calls, approvals, and snippets. Connector methods appear as globals inside the sandbox, and helpers expose `codemode.search()`, `codemode.describe()`, `codemode.step()`, and `codemode.run()`.

The approval walkthrough for a connector method marked `requiresApproval`:

```text
first pass:   read ── execute ──> result
              write ── pause

approval

second pass:  read ── replay ───> recorded result
              write ── execute ─> result
              next call ────────> continue
```

1. The runtime records the pending action and aborts the current sandbox pass.
2. The application shows the user the method and arguments.
3. If approved, the runtime starts a new pass with the same source code and execution ID.
4. Already applied calls replay recorded results instead of running again.
5. The approved call executes and the program continues, so generated code stays linear.

Replay requires connector calls and `codemode.step()` entries to occur in the same order on every pass; a mismatch raises a replay-divergence error. Use `codemode.step()` for `Date.now()`, `Math.random()`, or other nondeterministic values affecting control flow, and issue connector calls sequentially when an execution may pause because `Promise.all()` order can vary across passes. Rollback walks applied calls in reverse and invokes each connector's `revert`, which is compensation rather than database transaction isolation: external state may have changed, and methods without `revert` stay applied.

Snippets are saved source from a successful execution that the model can search, describe, and rerun. Your application promotes them via `runtime.saveSnippet()`; the model does not promote its own code. Default retention is 50 terminal executions, running or paused executions are not pruned automatically, and each durable replay value has a 1,000,000-character serialized limit, so store large data elsewhere and pass a reference.

> [!question]- Think first: Why does the runtime start a second sandbox pass instead of simply resuming the first one after approval?
> The first pass was aborted at the side effect, so a fresh pass replays deterministic calls from recorded results and runs only the approved action onward. That keeps the program linear while preserving an execution log for audit and replay.

### Security model and fit

Code Mode changes the threat model rather than eliminating it. Generated code has no direct internet access, no filesystem, and no credentials; approvals gate destructive connector methods; OAuth scopes should be downscoped; tool output is still untrusted input; result sizes should be bounded; and snippets need review because they are application-approved. The code can still call every exposed tool with any valid arguments, and final results still go to the model, so authorization, approval, truncation, and result shaping remain the real controls.

Good fits are large APIs, multi-step dependent workflows, loops and batches, pagination and aggregation, data shaping, reusable recipes, and progressive discovery. Poor fits are one simple call, a tiny catalog that already fits, no sandbox option, strict per-call transparency, tight latency budgets, or actions where a program is the wrong abstraction. Practical rule: one or two calls means direct MCP; a workflow over a large API means Code Mode. The full comparison lives in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]] and [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]].

## Practical application

Write and validate a small generated-code workflow by hand before attaching a model.

```js
// Promise-integrated pseudocode for a code-mode tool contract
async function dnsAudit(api) {
  const zones = await api.request({ method: "GET", path: "/zones" });
  const rows = [];
  for (const zone of zones.result) {
    const records = await api.request({ method: "GET", path: `/zones/${zone.id}/dns_records` });
    const proxied = records.result.filter((r) => r.proxied).length;
    rows.push({ zone: zone.name, total: records.result.length, proxied });
  }
  return rows;
}
```

Test the function against mock responses and assert that only `rows` is returned to the caller, that loops are sequential, and that any nondeterministic value is passed through a recorded `step`. If a destructive operation is reachable, mark it for approval and verify the second pass replays earlier reads without repeating them.

## Active recall

**Question 1:** What are the two separate token savings Code Mode provides?

> [!info]- Solution
> **Answer:** Schema savings from not loading thousands of tool definitions, and intermediate-result savings from keeping loops, pagination, filtering, and aggregation inside the sandbox so only the final value returns to the model.
>
> **Why:** The second is often larger for multi-step work and is easy to overlook when focusing only on tool-catalog size.

**Question 2:** What properties make a Dynamic Worker safer than running generated code in a normal container?

> [!info]- Solution
> **Answer:** A fresh V8 isolate per execution with no filesystem, environment variables, or Node.js APIs by default; external `fetch()` and `connect()` blocked unless the host provides a handler; capabilities limited to explicit bindings such as the spec object or authenticated client.
>
> **Why:** Access is allowlisted by construction, and credentials stay outside the sandbox in the host or connector layer.

**Question 3:** Trace what happens when generated code reaches a connector method marked `requiresApproval`.

> [!info]- Solution
> **Answer:** The runtime records the pending action and aborts the current pass, the app shows the method and arguments to the user, and on approval it starts a new pass with the same source and execution ID. Earlier applied calls return recorded results, the approved call runs, and execution continues.
>
> **Why:** Aborting the first pass prevents partial side effects; replaying recorded results makes approvals compatible with linear generated code.

**Question 4:** Why must a may-pause execution avoid `Promise.all()` and route nondeterminism through `codemode.step()`?

> [!info]- Solution
> **Answer:** Replay requires connector calls and step entries in the same order on every pass. `Promise.all()` can complete in different orders across passes and trigger replay divergence, while `Date.now()` or randomness without `step()` yields different control flow.
>
> **Why:** The runtime replays the program from the start after approval, so deterministic ordering and recorded nondeterministic values are required to match previous decisions.

**Question 5:** Does Code Mode rollback behave like a database transaction?

> [!info]- Solution
> **Answer:** No. Rollback walks applied connector calls in reverse and invokes each connector's `revert` implementation as compensation. External systems may have changed, and methods without `revert` remain applied.
>
> **Why:** Connectors span independent external services without shared transactional isolation, so rollback is best-effort compensation, not atomicity.

## Further investigation

- Canonical deep dive: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]].
- Decision guide and hybrid architecture: [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]].
- Adjacent protocol context: [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]].

## Technical rigor note

> [!warning] Technical rigor note — Experimental status and dated figures
> The specific tool counts, token figures, and the hosted Cloudflare API server capabilities are snapshots from the 2025 and 2026 sources, and the durable runtime API surface may change. Cloudflare labels Code Mode experimental, with possible breaking changes, so the pattern is more stable than the APIs. Validate current tool counts, retention limits, and runtime methods against current documentation before building production dependencies.
