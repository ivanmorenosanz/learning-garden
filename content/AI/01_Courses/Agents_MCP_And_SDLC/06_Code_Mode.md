---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Cloudflare — Code Mode: the better way to use MCP (2025-09-26)"
  - "Cloudflare — Code Mode: give agents an entire API in 1,000 tokens (2026-02-20)"
  - "Cloudflare — Scaling MCP adoption: reference architecture (2026-04-14)"
  - "Cloudflare Agents documentation — Code Mode, Dynamic Workers, MCP integration"
  - "Anthropic Engineering — Code execution with MCP"
  - "ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., 2022)"
  - "Cognitive Architectures for Language Agents (Sumers et al., 2023)"
  - "Grootendorst & Alammar (2025/2026), An Illustrated Guide to AI Agents, O'Reilly Media"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]]"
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
updated: 2026-12-24
---

# 06 — Code Mode

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Theme: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents#Theme 3 — Code Mode and tool-use architecture|Theme 3 — Code Mode and tool-use architecture]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 — MCP Client-Server Wire Protocol]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 — Code Mode vs MCP]]

> [!abstract] Abstract
> Direct tool use turns every intermediate result into a model turn, so a catalog of thousands of APIs both exhausts the context window with JSON schemas and multiplies round trips through loops, pagination, and filtering. Code Mode instead has the model emit a small program against typed tools, executes it in a sandbox, and returns only the final value, preserving the reasoning–acting loop of tool-using agents [1][2] while keeping intermediate data out of context. Cloudflare's hosted API server reports compressing a raw OpenAPI specification of roughly 2,000,000 tokens and a 2,594-tool MCP catalog of about 1,170,523 tokens down to two core tools plus helpers at about 1,100 tokens, and runs generated code in a lightweight V8 isolate with explicit capability bindings. Because generated code can have side effects, the durable runtime adds an execution log with pause, approval, deterministic replay, and best-effort compensation rollback. This chapter derives both token savings, details the sandbox and approval mechanics, and defines when Code Mode is the right abstraction.

**In one sentence:** Code Mode is a tool-use pattern where the model writes a small program against typed tools, a sandbox executes it, and only the final result returns to the model instead of one tool call and one raw result per step.

**If you remember only one thing:** Code Mode saves context twice — by compressing thousands of tool schemas into one narrow code interface and by keeping loops and intermediate results inside the sandbox — but it does not remove authorization, approval, or trust problems.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]] for the complete implementation details, security table, and reference examples.
- [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 — MCP]] and [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 — MCP Client-Server Wire Protocol]] for MCP tools and JSON-RPC.
- Basic JavaScript or TypeScript and familiarity with sandbox and approval concepts.

> [!info] New to Code Mode?
> Imagine asking a librarian to copy facts from fifty books by passing notes through a hatch: ask for book one, receive the whole page, ask for book two, receive the whole page, then manually compare them. Direct tool use is that hatch. Code Mode gives the librarian a single written instruction — "scan these fifty books, count the chapters that mention caching, and hand back the summary table" — and the assistant inside the archive does the loop, filtering, and totals before passing back one sheet. The sheet is tiny, the hatch stays busy only once, and the books never leave the archive.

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

*Figure 1: Direct tool use versus Code Mode. In direct use every raw result returns to the model and triggers another turn; in Code Mode the model writes one program and only the final value returns from the sandbox [1][2].*

## 1. The context-window math and two savings

Every tool definition consumes context tokens. The Cloudflare API is the extreme case: a raw OpenAPI spec is roughly 2,000,000 tokens, native MCP with full schemas is about 1.17 million tokens across 2,594 tools, and Code Mode exposes two core tools plus helpers for about 1,100 tokens, roughly a 99.9% reduction.

> [!note] Formal definition — Code Mode schema compression
> Let $S_{\text{raw}}$ be the tokens to put the full API surface in context and $S_{\text{code}}$ the tokens of the fixed Code Mode tool interface plus helpers. The schema compression ratio is
> $$r_{\text{schema}} = 1 - \frac{S_{\text{code}}}{S_{\text{raw}}}, \qquad \text{window share} = \frac{S}{W}$$
> where $W$ is the context window size and $S$ is the schema token count being compared.

- $S_{\text{raw}}$: schema tokens of the original catalog (for example 1,170,523 for 2,594 tools).
- $S_{\text{code}}$: schema tokens after collapsing the catalog (about 1,100).
- $r_{\text{schema}}$: fractional reduction, about 0.999 for the Cloudflare API.
- $W$: context window, for example 200,000 tokens.

| Approach | Tools exposed | Approximate tokens | Share of a 200K window |
|---|---|---|---|
| Raw OpenAPI spec in prompt | Not applicable | About 2,000,000 | About 977% |
| Native MCP, full schemas | 2,594 | About 1,170,523 | About 585% |
| Native MCP, minimal schemas | 2,594 | About 244,047 | About 122% |
| Code Mode | 2 core tools plus helpers | About 1,100 | About 0.5% |

*Table 1: Context cost of exposing the Cloudflare API through different tool interfaces. Even minimal per-tool schemas exceed a 200K window at 2,594 tools, whereas Code Mode occupies about half a percent [1].*

The second savings matters more for multi-step work: in direct tool use every intermediate result returns to the model; in Code Mode loops, pagination, filtering, and aggregation happen in the sandbox and only the final value returns. The model emits a compact executable plan rather than a sequence of JSON tool calls.

**Worked example.** With 20 zones and 50 DNS records each, a direct agent that reads every record into context sees $20 \times 50 = 1{,}000$ record objects; if each serialized record is about 120 tokens, that is roughly $120{,}000$ tokens of intermediate data. A Code Mode program paginates and filters inside the sandbox and returns 20 summary objects at about 25 tokens each, roughly $500$ tokens — a $240\times$ reduction in returned tokens.

Cloudflare also argues models have seen far more real code than synthetic tool-call formats, so writing a typed function may be more reliable than choosing among hundreds of schemas. That is a strong argument rather than a law: output quality still depends on the model, type definitions, sandbox, and task.

> [!question]- Think first: What are the two separate token savings Code Mode provides, and which one dominates a 30-zone DNS audit?
> **Solution:** Schema savings collapse thousands of tool definitions into a narrow code interface; intermediate-result savings keep loops, pagination, filtering, and aggregation inside the sandbox so only the final report returns. For a 30-zone DNS audit the intermediate-result saving dominates, because the catalog may be small but the raw record payload is large.

## 2. Two deployment shapes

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

## 3. Dynamic Worker sandboxes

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

*Figure 2: A server-side Code Mode exchange. The protocol stays MCP — the client still sends `tools/call`, the server still authenticates the request, and the API receives normal HTTP — while the isolate holds intermediate data and credentials stay outside it [1][3].*

Notice the protocol stays MCP: the client still sends `tools/call`, the server still enforces authorization, and the API receives normal HTTP requests. Code Mode changes what happens inside the tool call.

In a real Cloudflare walkthrough, protecting an origin from DDoS took four tool calls: search WAF and ruleset endpoints, inspect the phase enum, list existing rulesets, and read the current DDoS and WAF entrypoint configuration in one execution. The full spec never entered the model's context.

> [!question]- Think first: What properties make a Dynamic Worker safer than running generated code in a normal container?
> **Solution:** A fresh V8 isolate per execution with no filesystem, environment variables, or Node.js APIs by default; external `fetch()` and `connect()` blocked unless the host provides a handler; and capabilities limited to explicit bindings such as the spec object or authenticated client. Access is allowlisted by construction, and credentials stay outside the sandbox in the host or connector layer.

## 4. Client-side runtime and durable approvals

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
> **Solution:** The first pass was aborted at the side effect, so a fresh pass replays deterministic calls from recorded results and runs only the approved action onward. That keeps the program linear while preserving an execution log for audit and replay.

That replay contract imposes two discipline rules on how generated code sequences work and reads nondeterministic values.

> [!question]- Think first: Why must a may-pause execution avoid `Promise.all()` and route nondeterminism through `codemode.step()`?
> **Solution:** Replay requires connector calls and step entries in the same order on every pass. `Promise.all()` can complete in different orders across passes and trigger replay divergence, while `Date.now()` or randomness without `step()` yields different control flow. The runtime replays the program from the start after approval, so deterministic ordering and recorded nondeterministic values are required.

## 5. Security model and fit

Code Mode changes the threat model rather than eliminating it. Generated code has no direct internet access, no filesystem, and no credentials; approvals gate destructive connector methods; OAuth scopes should be downscoped; tool output is still untrusted input; result sizes should be bounded; and snippets need review because they are application-approved. The code can still call every exposed tool with any valid arguments, and final results still go to the model, so authorization, approval, truncation, and result shaping remain the real controls.

**Bad:** Assuming Code Mode makes a third-party MCP server safe because generated code runs in a sandbox.

**Good:** Downscoping OAuth tokens, requiring approval for write methods, truncating tool output, and logging executions so untrusted server content cannot trigger silent side effects.

Good fits are large APIs, multi-step dependent workflows, loops and batches, pagination and aggregation, data shaping, reusable recipes, and progressive discovery. Poor fits are one simple call, a tiny catalog that already fits, no sandbox option, strict per-call transparency, tight latency budgets, or actions where a program is the wrong abstraction. Note also that rollback is best-effort compensation, not a database transaction: it walks applied calls in reverse and invokes each connector's `revert`, external state may have changed, and methods without `revert` remain applied. Practical rule: one or two calls means direct MCP; a workflow over a large API means Code Mode. The full comparison lives in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]] and [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 — Code Mode vs MCP]].

## 6. Practical application — validate a generated-code workflow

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

> [!warning] Technical rigor note — Experimental status and dated figures
> The specific tool counts, token figures, and the hosted Cloudflare API server capabilities are snapshots from the 2025 and 2026 sources, and the durable runtime API surface may change. Cloudflare labels Code Mode experimental, with possible breaking changes, so the pattern is more stable than the APIs. Validate current tool counts, retention limits, and runtime methods against current documentation before building production dependencies.

## Key takeaways

- Code Mode has two token savings: schema compression (about 1,170,523 tokens to about 1,100 on the Cloudflare API) and intermediate-result containment inside the sandbox [1].
- In direct tool use every raw result returns to the model; in Code Mode loops, pagination, filtering, and aggregation run in code and only the final value returns.
- Server-side Code Mode keeps the client unchanged and remains an ordinary MCP server; client-side Code Mode wraps existing servers through a host-side sandbox.
- Dynamic Workers are fresh V8 isolates per execution with no filesystem, env vars, or Node APIs, blocked egress unless bound, and allowlisted bindings only.
- The durable runtime records executions and handles `requiresApproval` by aborting the pass, pausing, and replaying from recorded results on approval.
- Replay requires deterministic ordering and `codemode.step()` for nondeterministic values; rollback is best-effort compensation via connector `revert`, not ACID.
- Code Mode changes the threat model but does not make untrusted servers safe; authorization, approvals, truncation, result shaping, and snippet review remain essential.

## Chapter exam

Pass bar: answer **6 of 8** correctly without peeking, then log your result in [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00_Study_Plan]].

### Question 1

What are the two separate token savings Code Mode provides?

> [!success]- Show solution
> **Answer:** Schema savings from not loading thousands of tool definitions, and intermediate-result savings from keeping loops, pagination, filtering, and aggregation inside the sandbox so only the final value returns to the model.
>
> **Why:** The second is often larger for multi-step work and is easy to overlook when focusing only on tool-catalog size.

### Question 2

What properties make a Dynamic Worker safer than running generated code in a normal container?

> [!success]- Show solution
> **Answer:** A fresh V8 isolate per execution with no filesystem, environment variables, or Node.js APIs by default; external `fetch()` and `connect()` blocked unless the host provides a handler; capabilities limited to explicit bindings such as the spec object or authenticated client.
>
> **Why:** Access is allowlisted by construction, and credentials stay outside the sandbox in the host or connector layer.

### Question 3

Trace what happens when generated code reaches a connector method marked `requiresApproval`.

> [!success]- Show solution
> **Answer:** The runtime records the pending action and aborts the current pass, the app shows the method and arguments to the user, and on approval it starts a new pass with the same source and execution ID. Earlier applied calls return recorded results, the approved call runs, and execution continues.
>
> **Why:** Aborting the first pass prevents partial side effects; replaying recorded results makes approvals compatible with linear generated code.

### Question 4

Why must a may-pause execution avoid `Promise.all()` and route nondeterminism through `codemode.step()`?

> [!success]- Show solution
> **Answer:** Replay requires connector calls and step entries in the same order on every pass. `Promise.all()` can complete in different orders across passes and trigger replay divergence, while `Date.now()` or randomness without `step()` yields different control flow.
>
> **Why:** The runtime replays the program from the start after approval, so deterministic ordering and recorded nondeterministic values are required to match previous decisions.

### Question 5

Does Code Mode rollback behave like a database transaction?

> [!success]- Show solution
> **Answer:** No. Rollback walks applied connector calls in reverse and invokes each connector's `revert` implementation as compensation. External systems may have changed, and methods without `revert` remain applied.
>
> **Why:** Connectors span independent external services without shared transactional isolation, so rollback is best-effort compensation, not atomicity.

### Question 6

A 200K-token window receives native MCP schemas for 2,594 tools at 1,170,523 tokens. Compute the window share and the reduction when Code Mode replaces them with about 1,100 tokens.

> [!success]- Show solution
> **Answer:** Native share: $1{,}170{,}523 / 200{,}000 \approx 5.85 = 585\%$. Code Mode share: $1{,}100 / 200{,}000 = 0.0055 = 0.55\%$. Schema reduction is $1 - 1{,}100 / 1{,}170{,}523 \approx 99.9\%$.
>
> **Why:** The native catalog cannot even fit in one window, while Code Mode's fixed interface leaves almost the entire window for task content.

### Question 7

A tool result from a Code Mode execution is huge and gets cut at about 6,000 tokens with `--- TRUNCATED ---`. Why does the server keep the JSON valid, and how can a client remove the cap?

> [!success]- Show solution
> **Answer:** Keeping JSON valid means the generated code or host can still parse the result instead of failing on malformed output; the truncation marker tells the consumer data was cut. Clients that already bound their own results can disable the cap with `?truncateToolResult=false`.
>
> **Why:** Truncation protects the context window but must not break the structured contract of the tool result.

### Question 8

A team wants to run one simple weather lookup through Code Mode because sandboxing sounds safer. What do you advise?

> [!success]- Show solution
> **Answer:** Use a direct MCP tool call for a single simple lookup; Code Mode adds code-generation and sandbox overhead without a token or multi-step benefit, and it does not remove trust or authorization concerns.
>
> **Why:** Code Mode wins on large catalogs or multi-step workflows; for one or two calls direct tool use is simpler and easier to audit.

## References

[1] Cloudflare. *Code Mode: the better way to use MCP* (2025-09-26) and *Code Mode: give agents an entire API in 1,000 tokens* (2026-02-20). Cloudflare engineering blog. https://blog.cloudflare.com/code-mode/ — Introduces Code Mode over MCP and reports the Cloudflare API token figures and sandbox design.

[2] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — Frames tool use as interleaved reasoning and acting, the loop Code Mode compresses into one program.

[3] Cloudflare. *Agents documentation — Code Mode, Dynamic Workers, and MCP integration.* https://developers.cloudflare.com/agents/ — Documents the Agents SDK `codemode()` helper, Dynamic Worker isolation, and durable runtime APIs.

[4] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Formalizes action spaces and the decision cycle that tool orchestration implements.

[5] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Companion book covering tool usage, protocols, and agent architectures.

**Next chapter:** Code Mode and MCP are different layers, not rivals; move to [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 — Code Mode vs MCP]] for the ownership table, decision tree, and hybrid architecture.
