---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar, An Illustrated Guide to AI Agents (O'Reilly, 2025/2026 Early Release), Ch. 5 Tooling"
  - "AI Engineering from Scratch — Phase 13 (Tools and Protocols), lessons 01–05, 19–22, 24–27, and 32–45"
  - "AI Engineering from Scratch — A2A 101 and Reverse Engineering 101 manuals"
  - "Model Context Protocol Specification"
  - "OpenTelemetry GenAI Semantic Conventions"
  - "Anthropic — Building Effective AI Agents"
related:
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and the Agent-Computer Interface]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]"
tags:
  - ai
  - ai-engineering
  - tool-use
  - function-calling
  - a2a
  - agent-skills
  - opentelemetry
  - routing
created: 2026-12-22
updated: 2026-12-24
---

# A2A, Agent Skills, and Tool Ecosystems

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#03 — Prompting, agents, and protocols|03 — Prompting, agents, and protocols]]

> [!abstract] Abstract
> A language model emits tokens while a real system performs actions, so every tool ecosystem — provider function calling, Model Context Protocol (MCP), Agent-to-Agent (A2A), and Agent Skills — is a contract that turns model intent into structured, validated, auditable operations around one invariant loop: describe, decide, execute, observe [1][2]. Tool-use research shows that models can learn to call APIs from documentation and that specification quality strongly affects selection accuracy [1][2], while code-acting agents extend tool execution toward sandboxed programs [3]. Vertically, MCP connects an agent to tools and resources; horizontally, A2A connects opaque peer agents through Agent Cards, `messageId`s, server-owned task ids, nine task states, and typed artifacts; procedurally, Agent Skills package reusable knowledge with three-level progressive disclosure but confer no authority of their own. This concept preserves the full four-step lifecycle, provider encodings, A2A protocol rules, skill packaging and five control layers, OTel GenAI observability, and AI-assisted reverse engineering evidence discipline, enriched with Grootendorst and Alammar's tooling framing [4].

**In one sentence:** A language model emits tokens while a real system performs actions, so every tool ecosystem — provider function calling, Agent-to-Agent (A2A), and Agent Skills — is a contract that turns model intent into structured, validated, auditable operations around one invariant loop: describe, decide, execute, observe.

**If you remember only one thing:** Protocols only change the encoding, transport, and trust boundary of the same four-step loop; strict schemas, stable call ids, host turn limits, and independent permission layers are what make a tool stack safe and reliable.

## 1. Intuition and mental model

An LLM's entire output surface is a probability distribution over the next token. It cannot query a database or call an API by itself. A host program bridges the gap: it advertises callable tools, parses a structured request, executes ordinary code, and feeds a serializable observation back. That four-step cycle is the invariant behind every tool technology in this note.

Three boundaries matter in practice. **Vertical tools** connect one agent to external capabilities (function calling, MCP). **Horizontal protocols** connect independent agents that cannot see inside each other (A2A).

**Packaged procedural knowledge** (Agent Skills) tells an agent how to perform a multi-step procedure using whatever tools its host grants. Think of a contractor with a tool belt: the belt holds tools (function calling), the supplier catalog is a vertical interface, a subcontractor is a horizontal peer whose internal methods stay private, and a binder of standard operating procedures is a skill — useful, but it grants no authority the contractor does not already have.

Grootendorst and Alammar ground this in the agent tooling chapter [4]: the model's tool use is "select a tool, format the call, execute externally, integrate the observation," and the quality of each step depends on the tool description and schema shown in context. MCP standardizes vertical tool discovery; A2A and Skills extend the same contract across peers and procedures.

> [!note] Formal definition — tool contract
> A tool contract is a tuple $T = (n, d, s_{\text{in}}, s_{\text{out}}, g, \text{ann})$ where $n$ is a unique name, $d$ a natural-language description, $s_{\text{in}}$ and $s_{\text{out}}$ JSON schemas for arguments and results, $g$ an executor not visible to the model, and $\text{ann}$ behavioral annotations. A call $c = (n, a)$ is valid iff $a \models s_{\text{in}}$ and the host's permission predicate $\pi(u, n)$ holds for user $u$.

Symbol legend: $T$ tool contract; $n$ tool name; $d$ description used by the model for selection; $s_{\text{in}}, s_{\text{out}}$ input and output schemas; $g$ host-side executor; $\text{ann}$ hints such as read-only/idempotent; $c$ tool call; $a$ arguments; $\pi$ host authorization policy; $u$ calling user or role.

> [!info] New to tool ecosystems?
> Imagine a skilled tradesperson who only speaks in written work orders. A **tool belt** is function calling — the tradesperson names a tool and hands over exact dimensions. The **supplier catalog** is MCP — a standard way to browse and order from any warehouse. A **subcontractor** is A2A — you send a task and receive a finished artifact, but you never see inside their workshop. A **standard operating procedure binder** is an Agent Skill — it tells them how to approach a recurring job, but it does not grant them keys to your building.

## 2. Internal mechanics (deep dive)

### 2.1 The four-step tool interface lifecycle

The loop has four owners and four steps:

1. **Describe** — the host advertises each tool as a name, description, JSON Schema for inputs, and an executor that never reaches the model.
2. **Decide** — the model chooses to answer directly, call one or more tools, or refuse.
3. **Execute** — the host validates arguments against the schema (and user permissions) and runs the function; invalid arguments fail here, before any side effect.
4. **Observe** — the host appends a `tool`-role result carrying the same call id and invokes the model again. Iteration is bounded by a turn limit so a confused model cannot loop forever.

A reference loop tracks `MAX_TURNS = 5` and prints an explicit termination notice when the circuit breaker trips. The key design split is **pure versus consequential tools**: a pure tool like a calculator runs without confirmation, while a consequential tool is flagged so the host can gate it before execution. That boolean is the seed of every later permission, approval, and sandbox system.

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host runtime
    participant M as Model
    participant T as Tool executor
    U->>H: request
    H->>M: messages plus tool schemas
    M-->>H: tool call with id, name, and arguments
    H->>H: validate against JSON Schema
    H->>T: execute validated arguments
    T-->>H: JSON result
    H->>M: tool message with matching id
    M-->>H: final answer or another tool_call
    H-->>U: final answer
```

*Figure 1: The four-step tool interface lifecycle as a sequence. The host validates and executes between the model's call and the tool observation, and every result carries the originating call id.*

The call `id` is the correlation key. A model can emit multiple calls in one turn, the host can finish them out of order or stream them incrementally, and the id prevents a result from attaching to the wrong call — for correctness and for audit trails.

> [!question]- Think first: Why must a tool result carry the same id as the call that requested it, and where should a malformed argument fail?
> **Solution:** Because parallel calls can complete out of order and streamed arguments arrive in fragments, the id correlates result to call. A malformed argument must fail at host validation before execution, returning a structured validation error as an observation so the model can correct its next turn.
>
> **Why:** Executing first shifts failure to execution time where side effects may already have happened; validation errors are cheap and recoverable.

### 2.2 Provider function calling and schema linting

Provider APIs encode the same contract differently. A translation layer maps one canonical tool declaration into OpenAI-style, Anthropic-style, and Gemini-style payloads and parses each provider's response back; that is how a gateway exposes one OpenAI-shaped endpoint while speaking to many backends.

- **Tool-choice modes:** `required` (must call at least one tool), `none` (no tools allowed), and `auto` (the model chooses).
- **Parallel calls:** running independent calls concurrently cuts wall-clock latency but requires id-based reassembly.
- **Streaming calls:** tool-call arguments arrive as fragments that are not valid JSON until the final chunk; a buffer/accumulator reconstructs partial calls before validation and execution.
- **Structured output is schema conformance, not a prompt suggestion:** validate first, repair or retry second, and never let a malformed object silently become application state.
- **Schema linting:** check snake_case names, reject past- or future-tense descriptions (for example `_was_` or `_will_`), flag injection-shaped language, and require unambiguous parameter descriptions.

A permissive schema is not friendlier; it moves failure from validation time to execution time. Strict schemas and closed enums are cheaper than rollbacks.

### 2.3 Agent-to-Agent (A2A): horizontal communication between opaque agents

Model Context Protocol is **vertical**: it connects an agent to tools and resources (covered in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]). A2A is **horizontal**: it connects independent agents that cannot see inside each other and may even be competitors.

A2A v1.0.1 is documented as three layers: a Protocol Buffer data model, **eleven RPC operations**, and **three bindings** (JSON-RPC, gRPC, and HTTP+JSON). An agent publishes an **Agent Card** at a well-known URL describing its identity, capabilities, and **skills**; a client reads the card, enumerates skills, sends a message with a freshly minted `messageId`, and receives either a direct message or a server-owned task with an id.

```mermaid
flowchart LR
    A["Host / agent runtime"] -->|"MCP: vertical tool and resource access"| M["MCP servers<br/>tools, resources, prompts"]
    A -->|"A2A: horizontal peer call"| C["Agent Card at well-known URL"]
    C --> R["Remote agent<br/>internal plan and tools stay opaque"]
    R -->|"task states plus artifacts"| A
    A -->|"OpenTelemetry trace context"| O["Span exporter<br/>gen_ai.* attributes"]
```

*Figure 2: Vertical MCP versus horizontal A2A from one host. MCP exposes tools and resources; A2A discovers an opaque peer via its Agent Card and exchanges messages, task states, and artifacts under an OpenTelemetry trace.*

Core A2A rules:

| Rule | Meaning |
|---|---|
| **Agents are opaque** | The called agent's internal reasoning, plans, tool calls, and sub-agent delegation are private. |
| **Server chooses the response shape** | The remote server decides whether to reply with a new task or a direct message. |
| **Server owns the task id** | The client only mints `messageId`; it cannot hijack or choose task ids. |
| **Nine task states, four terminal** | States include submitted, working, input-required, completed, canceled, failed, rejected, auth-required, and unknown; completed, canceled, failed, and rejected are terminal. |
| **Artifacts carry results** | Typed outputs (text, JSON, images, files) live in artifacts rather than chat messages. |
| **Ordered events** | Task events arrive in order; streaming and push notifications deliver updates. |
| **Credentials on every request** | Credentials travel in HTTP headers on every request because there is no session guarantee. |

*Table 1: Core A2A protocol rules governing opacity, ownership, task states, artifacts, ordering, and credentials.*

A2A deliberately guarantees less than people assume: **no registry, no credentials, no retention promise, and no exactly-once effect**. Client implementations should keep each binding in one module, treat everything behind a remote endpoint as private, mint a fresh `messageId` per message, read outputs from artifacts, and send credentials on every request. Server-side, task state transitions (`TASK_STATE_SUBMITTED` -> `TASK_STATE_WORKING` -> `TASK_STATE_INPUT_REQUIRED` -> `TASK_STATE_COMPLETED`) can be recorded and verified against streamed frames.

> [!warning] Technical rigor note
> The A2A 101 manual labels the specification **v1.0.1** (covering the Protocol Buffer model, eleven RPC operations, and three bindings), while the reference lesson code declares `A2A_VERSION = "1.0"`. These are not contradictory claims about different protocols: `"1.0"` is the code's protocol-version constant, and `v1.0.1` is the specification-document revision label. When interoperating, read the peer's Agent Card capabilities and version fields rather than assuming the document revision matches the wire constant, and pin the spec revision you implement.

Interoperability therefore hinges on the Agent Card and capability negotiation rather than guessing behavior from a version string alone.

> [!question]- Think first: Compare an A2A task with an MCP tool call: who owns the task id, where do results live, and what stays opaque?
> **Solution:** In A2A the server owns the task id and the client mints only the `messageId`; results live in artifacts rather than messages; the remote agent's reasoning, plans, tool calls, and sub-agents stay opaque.
>
> **Why:** A2A is designed for independent agents that may not trust each other; opacity preserves implementation freedom, server-owned ids prevent task hijacking, and typed artifacts give a stable output contract.

### 2.4 Agent Skills: progressive disclosure and packaging

An **Agent Skill** is a directory whose entry point is `SKILL.md`: YAML frontmatter plus Markdown instructions, optionally with `references/`, `scripts/`, and `assets/`. The directory, not the Markdown file alone, is the deployable unit. The portable core requires `name` and `description`; `license`, `compatibility`, `metadata`, and experimental `allowed-tools` are optional. `name` must match the parent directory and follow the naming pattern, and `description` is both documentation and routing metadata — it should state the capability and the trigger boundary.

Classify the primitive before packaging it: a prompt shapes one interaction, repository instructions describe one codebase, an MCP tool exposes a typed capability, a hook runs deterministic logic on an event, a subagent runs with separate context, and a skill supplies reusable procedural knowledge. Packing all of them into `SKILL.md` yields something that looks portable but depends on one host's undocumented behavior.

**Progressive disclosure has three levels:**

| Level | Content | Typical size and behavior |
|---|---|---|
| **1. Discovery metadata** | `name` plus a description with capability and trigger boundary | Roughly 100 tokens per entry in the catalog; always present so the model can decide relevance. |
| **2. Active `SKILL.md` body** | Task boundary, default workflow, branch conditions, direct references, tool contracts, failure behavior, verification | Recommended under 500 lines; read as a map and procedure, not an encyclopedia. |
| **3. Supporting resources** | `references/` prose and data, `scripts/` deterministic computation, `assets/` templates and fixtures | Loaded only when a branch requires them. Branch-specific references ("for a container image, read `references/container-release.md`") are testable; "read `references/` for more" is not. |

*Table 2: Three-level progressive disclosure in Agent Skills, from always-loaded metadata to branch-loaded resources.*

The expected catalog token cost scales with the number of skills, but body and resource cost scales only with the activated branches:

$$C_{\text{skill system}} = \underbrace{\sum_{i=1}^{S} c_{\text{meta}}(i)}_{\text{always loaded}} + \underbrace{\sum_{j \in A} c_{\text{body}}(j)}_{\text{activated}} + \underbrace{\sum_{r \in R(A)} c_{\text{res}}(r)}_{\text{branch-loaded}}$$

Symbol legend: $S$ installed skills; $c_{\text{meta}}(i)$ discovery metadata token cost for skill $i$ (~100 each); $A$ set of activated skills; $c_{\text{body}}(j)$ active `SKILL.md` body cost; $R(A)$ resources referenced by the chosen branches; $c_{\text{res}}(r)$ resource token cost. This is the same progressive-disclosure principle as memory paging and the context-window budget.

**Discovery is a compiler pipeline, not a directory scan.** Scopes such as workspace, user, administrator, plugin, and built-in need an explicit precedence policy, because duplicate names can otherwise resolve by discovery order. Collisions need identity beyond `name`: scope, source path, and selection status belong in the catalog entry, and shadowed candidates should appear in diagnostics. Resource paths are a trust boundary, so a reference must resolve inside the skill directory.

**Invocation is routing with an abstain option.** The lifecycle has five stages — discovery, eligibility, selection, activation, and permission — and five channels that can start it. Explicit invocation is identity-first; implicit invocation is description-first. Host extensions such as `disable-model-invocation` or `argument-hint` are adapters over the portable core, not portable core themselves.

**Skills are context, not a security boundary.** Five independent control layers apply:

1. **Capability exposure** — register only the tools the task needs.
2. **Permission policy** — inspect the executable, argument vector, interpreter flags, working directory, path-like arguments, environment, and limits; resolve symlinks and relative segments before comparison.
3. **Approval gate** — review based on consequence, especially for writes and outward-facing actions.
4. **Sandbox isolation** — filesystem confinement, network egress policy, and resource limits treated as independent permissions.
5. **Verification gate** — deterministic acceptance checks after the action.

None proves the others. A skill that requests `allowed-tools` is suggesting a host-level capability or approval preference, not gaining operating-system isolation; containment requires a sandbox or a tool that resolves paths against a declared workspace root and rejects escapes.

**Packaging and portability** turn release readiness into layered checks: package structure lint, prompt-trigger routing evaluation with positive and near-miss prompts (precision and recall), repeated-run observations for uncertainty, and real-host portability as a separate evidence row. A passing local fixture does not prove a host can install and run the package, and a skill that passes every eval still runs with whatever capabilities the host grants it.

> [!question]- Think first: A skill declares `allowed-tools: [bash, write]` and its body says "only write inside the repo." Does that prevent writing outside the workspace?
> **Solution:** No. `allowed-tools` is host-level capability or approval prompting, not a filesystem sandbox. Containment requires a sandbox or a tool that resolves paths against a declared workspace root and rejects escapes; the sentence in the body is an instruction, not enforcement.
>
> **Why:** Skills are context packages readable by the model, not a kernel boundary; only independent capability, permission, approval, and sandbox layers enforce consequences.

### 2.5 LLM routing layer

A routing layer gives one OpenAI-compatible endpoint across providers. It performs alias mapping (model names to provider deployments), priority fallback chains on 5xx errors, cost tracking against a price table, PII redaction before forwarding, and task-aware routing. Architecturally, routing, MCP gateways, and authentication gateways increasingly merge into one control plane — which makes "who authorized which model to call which tool with which data" a single audit question.

### 2.6 OpenTelemetry GenAI observability and tool spans

Observability makes the protocol chain debuggable. Traces answer "where did time and money go", metrics answer "is the system healthy at a glance", and logs answer "what exactly happened in this call". The OpenTelemetry GenAI semantic conventions give all three a shared vocabulary so different exporters and dashboards agree.

Key attributes and span rules:

- Span attributes: `gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.response.model`, token usage attributes, `gen_ai.tool.name`, `gen_ai.tool.call.id`, and agent attributes.
- Span kind: `CLIENT` across process boundaries (model calls, MCP calls), `INTERNAL` for in-loop steps.
- Content capture is **off by default** and gated by a `CAPTURE_CONTENT` / `OTEL_CAPTURE_CONTENT` setting, because prompts and completions carry PII and add cost volume.
- Trace context propagates across MCP by injecting W3C `traceparent` into HTTP headers or request `_meta`.

A trace that records only the model's final answer cannot explain a failure; record tool name, arguments, validation result, observation, exit code, latency, cost, and stop reason so the first wrong action is visible.

### 2.7 AI-assisted reverse engineering as a tool-using agent workflow

The reverse-engineering track combines binary-analysis tools with an agent loop whose unifying theme is **evidence**. Legal framing comes first: analyze programs you wrote and compiled (or have written authorization to analyze). The engineering rule: every claim about a binary carries a hash, a confidence level, an authority, and a list of what it cannot show.

The workflow progresses through concrete stages:

1. **ELF and program anatomy** — parse ELF headers, section tables, `.symtab`, and `.rela` records; optionally parse COFF/PE, dynamic linking, PLT and import entries.
2. **Disassembly and control flow** — decode x86-64 instructions, build a control-flow graph, and check it against the listing; account for calling conventions (System V, Windows x64, AAPCS64, Apple arm64), compiler idioms, stack frames, jump tables, and optimization patterns.
3. **Lifting to pseudocode and types** — render AT&T syntax, attach flags as variables, stack slots, relocation math, switch jump tables, and recover DWARF types, struct layouts, function info, and debugger plans for dynamic analysis. Bytecode and managed formats (Python bytecode, JVM class files) use the same evidence discipline.
4. **Evidence, confidence, and unknowns** — record each claim as an `Evidence` record: an id derived from a SHA-256 of semantic content, confidence in `{observed, derived, inferred}`, the backing authority, limitations, and revisioned unknowns joined by a hash chain. Observed means read from bytes or a run; derived is computed from observed records; inferred is an expectation not yet observed. Treating decompiler pseudocode as observed behavior, or an empty list as proof of absence, are the two classic overclaims.
5. **Rebuild and prove equal** — rebuild a candidate binary, run it through a harness, and compare against the original across a grid plus `oracle_disagreements` and fuzzing. A passing test suite is evidence about the suite, not proof of equivalence; byte comparison, grid agreement, fuzzing, DWARF name checks, citation checks, and provenance are separate evidence rows.
6. **AI-assisted loop with a scoring harness** — expose a bounded tool server over stdio MCP with `list_functions`, `read_strings`, `list_candidates`, and `score_candidate`, restricting object arguments to known fixture names so a client cannot read arbitrary paths. `score_candidate` checks six fields: bytes, grid, fuzz, names, citations, and provenance. Mark every string read from a binary as untrusted content; a poisoned fixture can embed a string that addresses the analyst like a prompt injection.

> [!warning] Production trap
> A model can produce a confident reconstruction that compiles, names every parameter, and cites real addresses while still inventing a helper or getting a constant wrong. Require independent ground truth before calling a reconstruction verified: byte comparison, grid agreement, fuzzing, DWARF checks, citation checks, and provenance.

Host tooling examples include a CLI agent that inspects an artifact without Java and then launches a headless JVM on a private copy for function analysis, registered for an agent as an MCP server entry. The first analysis call takes several seconds while the backend imports the binary, while later calls on the same file are milliseconds — set client deadlines above the import time.

### 2.8 Provider encodings, MCP, and skills side by side

| Concern | Provider function calling | MCP (vertical tools) | A2A (horizontal agents) | Agent Skills (procedures) |
|---|---|---|---|---|
| **What it connects** | Model to host-declared functions | Agent to tools, resources, prompts | Agent to opaque peer agent | Agent to procedural knowledge |
| **Unit of exchange** | Tool call JSON + result | JSON-RPC 2.0 request/result | Message and task/artifact | Directory with `SKILL.md` + resources |
| **Identity/ownership** | Host owns executors | Server owns tools; client owns requests | Server owns task id; client owns `messageId` | Host owns capabilities; skill owns instructions |
| **Security boundary** | Host validation and approval | OAuth 2.1, descriptor pinning, routing checks | Credentials on every request; opacity | None of its own; relies on capability, policy, approval, sandbox, verification layers |
| **Failure mode if misused** | Permissive schema causes side effects | Confused deputy via header/body mismatch | Assumed guarantees (registry, exactly-once) | Treating instructions as sandbox enforcement |

*Table 3: Provider function calling, MCP, A2A, and Agent Skills compared by connection type, unit of exchange, ownership, security boundary, and misuse failure mode.*

MCP specifics — modern stateless `2026-07-28` requests carrying version and capabilities in `params._meta`, `server/discover`, JSON-RPC 2.0 envelopes, transport header/body agreement (`-32020`), unsupported version (`-32022`), descriptor digests, OAuth 2.1 with PKCE and issuer/audience binding — belong to [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] and are summarized here only for contrast.

## 3. Cross-domain connections

| Related domain | Verified note | How it connects |
|---|---|---|
| Microsoft / Azure AD | [[DevOps/GitHub_Actions/02_Azure_OIDC_Workload_Identity_Federation\|Azure OIDC Workload Identity Federation]] | Issuer-and-audience token binding and short-lived credentials are the same trust model behind OAuth 2.1 resource-server validation and A2A credentials on every request. |
| Microsoft / Azure RBAC | [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/02_RBAC\|Azure RBAC]] | Capability exposure plus permission policy in skills mirrors role-based least privilege: a declared permission is only as narrow as the assignment and scope behind it. |
| Monitoring / Splunk | [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs\|Splunk Universal Forwarder Inputs and Outputs]] | Structured telemetry with a stable schema is the same discipline as OTel GenAI span attributes: consistent field names make traces comparable across tools. |
| Networking / HTTP | [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity\|HTTP Downloads, Ranges, and Integrity]] | Streaming, header/body consistency, and content integrity checks parallel JSON-RPC over Streamable HTTP and evidence hashing in binary analysis. |
| Self-Hosting | [[Self-Hosting/03_Docker_Containers_and_Networking\|Docker Containers and Networking]] | Isolated tool servers and sandboxes depend on container or process isolation; network egress policy is a separate permission from filesystem access. |

## 4. Common traps and troubleshooting

| Symptom | Likely root cause | Diagnostic signal | Fix |
|---|---|---|---|
| Tool result attached to the wrong call | Result lacks or mismatches the call id | Parallel or streamed calls; model reacts to unrelated observation | Echo the exact call id on every result; keep a buffer for streamed argument fragments. |
| Streamed tool arguments crash JSON parsing | Parsing fragments as complete JSON | Parse error before the final chunk | Accumulate fragments with a stream accumulator, parse only at completion, then validate. |
| Model calls tools with invalid argument shapes | Permissive schema; description says what but not when or the exact format | Validation failures early in trace | Add closed enums, required fields, snake_case names, and schema lint checks; return structured validation errors. |
| A2A client assumes task ids it chose or expects a completion guarantee | Misreading the protocol's guarantees as stronger than specified | Duplicate effects, rejected ids, missing retained results | Let the server own the task id, mint fresh `messageId`, read results from artifacts, send credentials on every request, and design for at-least-once delivery. |
| Skill works locally but is not invoked or fails on another host | Vague description lacking a trigger boundary, or host-specific extensions in core files | Skill never selected, or validation rejects unsupported fields | State capability plus trigger in `description`, keep host extensions as adapters, and test trigger routing with positive and near-miss prompts. |
| Skill writes outside the workspace despite `allowed-tools` | Treating a prompt preference as a sandbox | Files created outside declared root | Add path resolution against a workspace root, sandbox isolation, and approval gates for writes. |
| Binary reconstruction compiles but is wrong | Decompiler pseudocode treated as observed behavior; no independent oracle | Byte or grid mismatches under harness; invented helper | Score on bytes, grid, fuzz, names, citations, and provenance; keep unknowns revisioned and confidence explicit. |
| Trace cannot explain a failed run | Spans record only the final answer | Missing tool name, arguments, or stop reason | Record `gen_ai.tool.name`, `gen_ai.tool.call.id`, arguments, validation result, exit code, cost, and stop reason; gate content capture for privacy. |

*Table 4: Tool-ecosystem failure modes with diagnostic signals and fixes.*

**Bad:** Shipping a skill whose frontmatter description is "Helps with releases", storing host-specific flags in core fields, and trusting its body text to keep the agent inside the repository.

**Good:** Write "Validate a release candidate and produce a readiness report. Use when the user asks whether a version is ready to publish.", keep branch-specific references explicit, enforce containment with sandbox and path checks, and test trigger precision and recall before release.

## 5. Expert judgment (when to use and when not to)

| Option | Cost | Latency | Complexity | Best fit |
|---|---|---|---|---|
| Provider function calling | Low | Low | Low | A handful of well-defined tools inside one application. |
| MCP servers | Medium | Low to medium | Medium | Reusable tools and resources shared across models and hosts. |
| A2A | Medium to high | Medium to high | High | Crossing organizational or vendor boundaries between opaque agents. |
| Agent Skills | Low | Low (progressive disclosure) | Low | Reusable multi-step procedures with lightweight context footprint. |
| Routing layer | Medium | Adds one hop | Medium | Multi-provider fallback, cost control, PII redaction, and auditability. |
| Code Mode | Medium | Medium | Medium to high | Huge APIs or loops/aggregation where per-operation tool schemas would flood context; see [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]]. |

*Table 5: Tool ecosystem options compared by cost, latency, complexity, and best fit.*

**Use this when:** You need typed, auditable actions from a model, reusable tool servers, cross-agent interoperability, or a portable procedural package that does not bloat the context window.

**Choose an alternative when:** A single host-declared tool or plain code call suffices (skip protocols), both agents live in one process you control (use direct function calls rather than A2A), or a one-paragraph instruction answers the need (skip a skill package).

**Anti-pattern to avoid:** Hiding authority in a skill, assuming A2A gives exactly-once execution, or trusting a decompiler reconstruction without an independent verification oracle.

## 6. Key takeaways

- Every tool ecosystem reduces to describe → decide → execute → observe, with call ids correlating results and validation failing before side effects.
- Strict schemas, snake_case names, closed enums, and lint checks make tools reliable; permissive schemas push failures to execution time.
- MCP is vertical (agent to tools/resources); A2A is horizontal (agent to opaque peer agent with Agent Cards, server-owned task ids, nine states, and artifacts).
- A2A guarantees no registry, no credential handling, no retention, and no exactly-once effects; clients mint fresh `messageId`s and send credentials every request.
- Agent Skills provide three-level progressive disclosure; `allowed-tools` and prose are not isolation, and five independent control layers enforce consequences.
- OpenTelemetry GenAI spans should capture tool name, call id, arguments, validation result, exit code, cost, and stop reason, with content capture gated.
- AI-assisted reverse engineering requires hashed, confidence-tagged evidence and independent oracles (bytes, grid, fuzz, names, citations, provenance).
- Tool descriptions are part of the prompt and shape selection quality; good descriptions state capability and trigger boundary [1][2][4].

## Active recall

### Question 1

Name the four steps of the tool interface lifecycle and explain why the call `id` is mandatory.

> [!success]- Show solution
> **Answer:** Describe (host advertises schemas), decide (model answers, calls tools, or refuses), execute (host validates and runs), observe (host appends a result with matching id and re-invokes the model). The id correlates each result to its call.
>
> **Why:** Parallel calls finish out of order and streamed arguments arrive in fragments; without the id, results attach to wrong calls and auditing becomes impossible.

### Question 2

How do A2A and MCP differ in direction and guarantees, and what should an A2A client never assume?

> [!success]- Show solution
> **Answer:** MCP is vertical (agent to tools and resources); A2A is horizontal (agent to opaque peer agent). A client must never assume a registry, credential handling, retention, or exactly-once effects; it mints fresh `messageId`, lets the server own task ids, reads results from artifacts, and sends credentials every request.
>
> **Why:** A2A targets independent, possibly competing agents; opacity plus explicit task and artifact contracts preserves implementation freedom and prevents task hijacking.

### Question 3

A team puts a 200-line deployment procedure into a skill and also registers `bash` and `write` tools. What does the skill architecture provide, and what must still be enforced by the host?

> [!success]- Show solution
> **Answer:** The skill provides three-level progressive disclosure (catalog metadata, `SKILL.md` body, branch-loaded resources) and routing via its capability-plus-trigger description. The host must enforce capability exposure, permission policy, approval gates, sandbox isolation, and verification gates; `allowed-tools` is not isolation.
>
> **Why:** Skills are model-readable context, not a security boundary; each of the five control layers covers a failure the others miss.

### Question 4

In an AI-assisted binary reconstruction, what is the difference between `observed`, `derived`, and `inferred` evidence, and why does "it compiles and tests pass" not verify the reconstruction?

> [!success]- Show solution
> **Answer:** `observed` is read from bytes or a run, `derived` is computed from observed records, and `inferred` is an expectation not yet observed. Compiling and passing a test only shows conformance to that test suite; verification requires byte comparison, grid agreement, fuzzing, DWARF name checks, citation checks, and provenance.
>
> **Why:** A model can synthesize a confident reconstruction that compiles yet invents a helper or gets a constant wrong; an empty list or missing coverage is unknown, not absence.

### Question 5

A model emits two parallel `tools/call` requests, one times out and one succeeds, and streamed argument chunks for a third arrive later. What host-side mechanisms must exist before the model sees observations?

> [!success]- Show solution
> **Answer:** A stream accumulator that buffers argument fragments until the final chunk, schema validation before execution, id-keyed correlation so out-of-order results attach to the correct call, and timeouts/turn limits with structured error observations.
>
> **Why:** Reassembling results by id preserves correctness under concurrency, and validation plus timeouts keep malformed or stalled calls from becoming side effects or infinite loops.

## References

[1] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* arXiv:2302.04761. https://arxiv.org/abs/2302.04761 — Language models can learn when and how to call external tools via structured API requests.

[2] Shishir G. Patil, Tianjun Zhang, Xin Wang et al. (2023). *Gorilla: Large Language Model Connected with Massive APIs.* arXiv:2305.15334. https://arxiv.org/abs/2305.15334 — API-calling LLM grounded in documentation; quality of tool descriptions drives selection accuracy.

[3] Xingyao Wang, Yangyi Chen, Lifan Yuan et al. (2024). *Executable Code Actions Elicit Better LLM Agents (CodeAct).* arXiv:2402.01030. https://arxiv.org/abs/2402.01030 — Code-as-action interface for tool-using agents in sandboxes.

[4] Maarten Grootendorst & Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Primary book: Ch. 5 Tooling, used for the tool-description contract and agent tooling loop.

[5] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — The reason–act–observe loop underlying tool ecosystems.

[6] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Control architecture separating tool actions from memory and planning.
