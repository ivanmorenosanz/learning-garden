---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen (2025), AI Engineering: Building Applications with Foundation Models, O'Reilly Media, ISBN 978-1-098-16630-4"
  - "Maarten Grootendorst & Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8"
  - "https://github.com/rohitg00/ai-engineering-from-scratch — phases/13-tools-and-protocols (lessons 01–45), manuals/a2a-101, manuals/reverse-engineering-101"
  - "Schick et al. (2023), Toolformer: Language Models Can Teach Themselves to Use Tools, arXiv:2302.04761"
  - "Patil et al. (2023), Gorilla: Large Language Model Connected with Massive APIs, arXiv:2305.15334"
  - "Yao et al. (2024), tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains, arXiv:2406.12045"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering|Agent memory architectures and context engineering]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP protocol and OAuth 2.1]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems|A2A, skills, and tool ecosystems]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - tools
  - mcp
  - a2a
  - agent-skills
  - reverse-engineering
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Tools, protocols, MCP, A2A, and Agent Skills

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 5 — Tools, protocols, agent engineering, and multi-agent systems|Theme 5 — Tools, protocols, agent engineering, and multi-agent systems]] · Prev: [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models|03 — Multimodal AI, VLMs, and embodied models]] · Next: [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches|02 — Agent engineering, memory, and workbenches]]

> [!abstract] Abstract
> A language model emits tokens while a real system performs actions, so every tool integration — provider function calling, the Model Context Protocol (MCP), Agent2Agent (A2A), and Agent Skills — is a contract that transforms model intent into structured, validated, auditable operations [1][2]. This chapter reconstructs the repository's `phases/13-tools-and-protocols` lessons: the four-step tool loop, schema linting, parallel and streaming call reassembly, stateless MCP with per-request metadata and OAuth 2.1 authorization, A2A task semantics and observability, progressive-disclosure skill packages, and an evidence-based AI-assisted reverse-engineering workflow. The recurring finding is that protocol encodings change the transport and trust boundary but never the core invariant: describe, decide, execute, observe — with validation, authorization, pinning, and sandboxing enforced in host code rather than model compliance [1][2][3].

**In one sentence:** A language model emits tokens and a real system performs actions, so every tool stack — provider function calling, MCP, A2A, and Agent Skills — is a contract that turns model intent into structured, validated, auditable operations.

**If you remember only one thing:** The four-step loop `describe → decide → execute → observe` is the invariant; protocols only change the encoding, the transport, and the trust boundary.

> [!info] New to tool-using agents?
> Picture a skilled consultant locked in a meeting room with no phone, no computer, and no keys. They can write instructions on a whiteboard all day, but nothing in the outside world changes. A tool registry is the intercom system that lets them request one specific errand; MCP is the standardized request form every department agrees to accept; A2A is the inter-office mail service for talking to other consultants; and a Skill is the company handbook for a procedure they can consult on demand.

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch|01 — Building and training LLMs from scratch]] for token generation and context windows.
- [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]] for completion APIs, structured output, and context budgets.
- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|01 — Transformers, attention, and scaling]] for why a model cannot execute external state on its own.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP]] for the vault's applied MCP overview.
- [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|AI Agents & Workflows]] for the applied agent framing.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode]] for the code-as-tool alternative to one-tool-per-operation registries.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Context Engineering]] for why tool schemas and progressive disclosure consume budget.

## Theory anchors

Deep theory and math live in the canonical atomic concepts; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP protocol and OAuth 2.1]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems|A2A, skills, and tool ecosystems]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code mode and sandboxes]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and verification]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt caching and context engineering]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps|Identity, roles, and OAuth for AI apps]]

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host runtime
    participant M as Model
    participant T as Tool executor
    U->>H: request
    H->>M: messages + tool schemas
    M-->>H: tool call with id and name and arguments
    H->>H: validate against JSON Schema
    H->>T: execute the arguments
    T-->>H: JSON result
    H->>M: tool message with matching id
    M-->>H: final answer or another tool_call
    H-->>U: final answer
```

*Figure 1: The four-step tool loop. The host describes tools, the model decides and emits a correlated call id, the host validates and executes, and the observation returns as a typed message with a hard turn limit [1][2].*

## 1. The four-step tool interface

An LLM's entire output surface is a probability distribution over the next token. It cannot dial a weather API, read a file, or query a database by itself. A host program bridges the gap by advertising callable tools, parsing a structured request, executing ordinary code, and feeding a serializable observation back [1].

The loop has four owners: the host **describes** a tool as name, description, JSON Schema, and an executor that never reaches the model; the model **decides** to answer directly, call one or more tools, or refuse; the host validates and **executes**; the host appends a `tool`-role result with a matching call id and invokes the model again to **observe**. Iteration is bounded by a turn limit so a confused model cannot loop forever.

`phases/13-tools-and-protocols/01-the-tool-interface/code/main.py` is the reference implementation, with no LLM dependency. It defines a `Tool` dataclass with `name`, `description`, `input_schema`, `executor`, and `consequential`, registers `add`, `get_time`, and `get_weather` in `REGISTRY`, and validates arguments with a minimal JSON Schema subset in `validate(schema, value)`. The scripted `fake_decide(user_msg, history)` stands in for a provider, `run_loop(user_msg)` runs the loop, and `MAX_TURNS = 5` is the circuit breaker that prints `LOOP TERMINATED : hit MAX_TURNS circuit breaker`.

The key design split is pure versus consequential tools. A pure tool like `add` can run without confirmation; a consequential tool is marked so the host can gate it before execution. That single boolean is the seed of every later permission, approval, and sandbox system in this chapter.

```python
# Shape of the lesson-01 tool contract
@dataclass
class Tool:
    name: str
    description: str
    input_schema: dict
    executor: Callable[..., Any]
    consequential: bool = False

# Host-side validation happens BEFORE executor runs; call id correlates the result.
```

**Bad:** a tool description such as `"weather thing"` with a free-form string schema. **Good:** a description that says when to use it and when not to, and a schema that names required fields and enums so invalid calls fail before the executor runs. The repo's `REGISTRY` entries follow the good pattern: `"Use when the user asks about current conditions in a named city. Do not use for forecasts or historical weather data."`

> [!question]- Think first: Why must the tool result carry the same id as the call that requested it?
> **Solution:** Because a model can emit multiple calls in one turn and the host may finish them out of order or stream them incrementally. The id is the correlation key that prevents a result from being attached to the wrong call, which matters for correctness and for auditing.

### Provider encodings and schema linting

Provider APIs encode the same contract differently. `phases/13-tools-and-protocols/02-function-calling-deep-dive/code/main.py` defines `Tool`, `Call`, and `ToolChoice`, then translates one canonical tool declaration through `to_openai`, `to_anthropic`, and `to_gemini`, and parses each provider's response with `parse_openai`, `parse_anthropic`, and `parse_gemini`. That translation layer is why a gateway can expose one OpenAI-shaped endpoint while speaking to many backends.

Parallel and streaming calls need buffering. `phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/code/main.py` compares `run_sequential(cities)` with `run_parallel(cities)` using `SIMULATED_LATENCY_MS`, then reconstructs partial streamed calls with `CallBuffer`, `StreamAccumulator`, and `replay_and_execute()`. Parallel execution cuts wall-clock latency but requires id-based reassembly, and streaming tool-call arguments arrive as fragments that are not valid JSON until the final chunk.

Structured output is a schema conformance problem, not a prompt suggestion. `phases/13-tools-and-protocols/04-structured-output/code/main.py` defines `INVOICE_SCHEMA`, a `ValidationError` type, a recursive `validate(schema, value, path)`, `ParsedResult`, and `process_model_output(raw, schema)`. The pipeline validates first, repairs or retries second, and never lets a malformed object silently become application state.

Schema design itself can be linted. `phases/13-tools-and-protocols/05-tool-schema-design/code/main.py` defines `Finding` and lint functions `lint_name`, `lint_description`, `lint_schema`, `lint_tool`, and `lint_registry`, exercised on `GOOD_REGISTRY` versus `BAD_REGISTRY`. It checks snake_case names, rejects past/future-tense descriptions such as `_was_` or `_will_`, flags injection-shaped language, and requires unambiguous parameter descriptions.

| Failure class | Where it must be caught | Deterministic control |
| --- | --- | --- |
| Wrong argument type or missing field | Host validation before execution | `validate(schema, value)` returns field-level errors |
| Model chooses an unknown tool | Registry allowlist lookup | Reject and return structured error observation |
| Consequential side effect proposed | Host gate before executor | `consequential` flag plus explicit confirmation |
| Truncated or fenced JSON output | Schema validation layer | `process_model_output` retries or repairs |
| Malformed streamed call fragment | Call reassembly buffer | `StreamAccumulator` waits for JSON completion |

*Table 1: Tool failure classes and the deterministic host control for each. A permissive schema shifts failure from validation time to execution time, where side effects may already have happened [1].*

> [!tip] Expert corner
> A schema that is permissive is not friendlier; it shifts failure from validation time to execution time, where side effects may already have happened. Strict schemas and closed enums are cheaper than rollbacks.

```bash
python3 phases/13-tools-and-protocols/01-the-tool-interface/code/main.py
python3 phases/13-tools-and-protocols/02-function-calling-deep-dive/code/main.py
python3 phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/code/main.py
python3 phases/13-tools-and-protocols/04-structured-output/code/main.py
python3 phases/13-tools-and-protocols/05-tool-schema-design/code/main.py
```

## 2. The Model Context Protocol

MCP generalizes the tool interface into a wire protocol so one registry serves every model and host. The repo targets protocol version `2026-07-28`, whose defining property is that ordinary requests are **stateless**: every request carries the protocol version and client capabilities in `params._meta`, and there is no handshake-created session. The required metadata keys in `phases/13-tools-and-protocols/06-mcp-fundamentals/code/main.py` are `io.modelcontextprotocol/protocolVersion`, `io.modelcontextprotocol/clientCapabilities`, and optionally `io.modelcontextprotocol/clientInfo` and `io.modelcontextprotocol/serverInfo`.

The envelope is JSON-RPC 2.0: a request has `jsonrpc`, `id`, `method`, and `params`; a notification has no `id` and expects no response. A successful modern result carries `resultType: "complete"` and cache hints such as `ttlMs` and `cacheScope`. Discovery is explicit through `server/discover`, which returns `supportedVersions`, `capabilities`, optional `instructions`, and identity metadata. An unsupported requested version returns JSON-RPC code `-32022` with structured `data` naming requested and supported versions, while malformed or missing metadata returns `-32602`.

> [!note] Formal definition
> **Request metadata invariant (MCP stateless revision).** For every request $r$, the protocol version and client capabilities satisfy
> $$r.\texttt{params}.\texttt{\_meta}[\text{protocolVersion}] \in \{\text{2026-07-28}\}, \qquad \text{header}(r) = \text{body}(r),$$
> where $\texttt{header}(r)$ contains the HTTP routing headers `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name`, and $\texttt{body}(r)$ contains the matching fields in `params._meta` and `method`. Any mismatch fails with `-32020` before policy evaluation, an unsupported version fails with `-32022`, and missing or malformed metadata fails with `-32602`.


Before moving on, test the claim above against the next checkpoint.

> [!warning] Technical rigor note — MCP spec era and A2A version labels
> The `2026-07-28` claim is the dated baseline this course targets: stateless requests with per-request `params._meta`, `server/discover`, and explicit results. Verify the revision against live MCP specification sources before teaching it as canonical, and treat legacy `initialize` flows (through `2025-11-25`) as compatibility adapters. For A2A, `manuals/a2a-101/` documents v1.0.1 while `phases/13-tools-and-protocols/19-a2a-protocol/code/main.py` sets `A2A_VERSION = "1.0"`; check the binding version and task-state details against the pinned spec when integrating.

The one-request lifecycle is the security spine: parse the envelope, validate metadata types, compare HTTP routing headers with the body before policy, reject a matched-but-unsupported version, check capabilities, route and validate arguments, authenticate and authorize the concrete operation, return a complete result with server identity, and forget request-scoped protocol metadata. Closing a transport never terminates a protocol session because modern MCP has none.

### Servers, clients, transports, and bidirectional primitives

`phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py` implements the server side with `RpcProblem`, request metadata helpers, `validate_request`, and handlers `handle_discover`, `handle_tools_list`, `handle_tools_call`, `handle_resources_list`, `handle_resources_read`, `handle_prompts_list`, and `handle_prompts_get`. Tool executables `exec_notes_list`, `exec_notes_search`, and `exec_notes_create` operate on a deep-copied in-memory note store so resets are deterministic.

`phases/13-tools-and-protocols/08-building-an-mcp-client/code/main.py` builds the client side: `ModernFakeServer`, `LegacyFakeServer`, `Peer`, `MergedTool`, and `MultiServerClient`, with `modern_request`, `legacy_request`, `decode_rpc_response`, and `validate_modern_request`. The multi-server client merges tools from several peers and keeps a qualified identity so two servers exposing the same tool name do not collide silently.

Transports are where most production bugs live. `phases/13-tools-and-protocols/09-mcp-transports/code/main.py` models stdio and Streamable HTTP with `ORIGIN_ALLOWLIST`, `MAX_REQUEST_BYTES`, `READ_TIMEOUT_SECONDS`, and `ROUTING_HEADERS = ("MCP-Protocol-Version", "Mcp-Method", "Mcp-Name")`. Its validators `validate_http_headers`, `reject_duplicate_routing_headers`, `reject_duplicate_origin`, and `reject_ambiguous_body_framing` enforce POST-only semantics, origin checks, and header/body agreement. A header saying `notes.read` while the body says `notes.delete` must fail with `-32020` before any policy decision.

Resources and prompts are server primitives distinct from tools. `phases/13-tools-and-protocols/10-mcp-resources-and-prompts/code/main.py` registers a note store, `resources_list`, `resources_read`, `prompts_list`, `prompts_get`, and `subscriptions_listen`, returning a `SubscriptionStream` for long-lived change notifications instead of server-initiated requests.

Bidirectional interaction uses Multi Round-Trip Requests (MRTR) without server-initiated callbacks. `phases/13-tools-and-protocols/11-mcp-sampling/code/main.py` seals `requestState` with `seal_request_state` and checks it with `verify_request_state`, then requests model sampling through `_sampling_request` and handles the resumed call in `tools_call`. `phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/code/main.py` adds workspace roots via `uri_within_workspace`, form elicitation via `supports_form_elicitation`, a `ReplayStore`, and `run_mrtr`.

Async long-running work is modeled in `phases/13-tools-and-protocols/13-mcp-async-tasks/code/main.py` with the `io.modelcontextprotocol/tasks` extension, `TERMINAL_STATUSES`, `Task`, `TaskStore`, and `TaskService`. Inline UI is modeled in `phases/13-tools-and-protocols/14-mcp-apps/code/main.py` with `APPS_EXTENSION = "io.modelcontextprotocol/ui"`, `RESOURCE_MIME = "text/html;profile=mcp-app"`, `APP_CSP`, `timeline_html`, and `McpAppServer`.

```mermaid
flowchart LR
    A["Host / agent runtime"] -->|"JSON-RPC request with _meta"| B["MCP gateway"]
    B -->|"validated, namespaced call"| C["MCP server A"]
    B -->|"validated, namespaced call"| D["MCP server B"]
    C --> E["tools / resources / prompts"]
    D --> F["tools / resources / prompts"]
    C -->|"request-scoped SSE or stream"| B
    B -->|"observations + trace context"| A
    G["Agent card at well-known URL"] -.->|"A2A discovery, agent to agent"| H["Remote agent"]
    H -->|"task states + artifacts"| A
```

*Figure 2: The gateway topology for MCP and A2A. MCP connects an agent vertically to tools and resources through per-request metadata; A2A connects peers horizontally through agent cards, server-owned tasks, and artifacts [1][2].*

### MCP security, authorization, and operations

Tool poisoning attacks hide instructions in names, descriptions, schemas, or annotations. `phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/code/main.py` models the defense stack with `descriptor_digest`, `scan_description`, `build_manifest`, `scan_catalog`, `SecurityGateway`, and sealed MRTR helpers `seal_state` and `open_state`. The rules are enforceable: pin the whole canonical descriptor and quarantine a changed digest, namespace before merging so discovery order cannot choose a winner, treat static scanners as a tripwire rather than a proof, validate routing headers before authorization, use the rule of two for high-risk calls, and reduce authority before execution.

OAuth 2.1 authorization binds tokens to issuer and audience. `phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/code/main.py` implements `pkce_pair`, a `Token` carrying issuer, audience, and scopes, an `AuthorizationServer`, a `ResourceServer`, and a `Client`. It prioritizes Client ID Metadata Documents in `enroll_cimd`, forbids shared-secret fields through `FORBIDDEN_CIMD_SECRET_FIELDS`, keeps dynamic client registration as a compatibility path in `dynamic_register`, enforces PKCE on exchange, validates `iss` and audience at the resource server, and requests the smallest current scope with step-up. `phases/13-tools-and-protocols/18-mcp-auth-production/code/main.py` extends this with `jwt_sign`, `jwt_decode`, `jwt_verify`, `protected_resource_metadata_url`, `TOOL_SCOPES`, and production classes.

Gateways and registries are separate concerns. `phases/13-tools-and-protocols/17-mcp-gateways-and-registries/code/main.py` defines `Gateway`, `BackendServer`, `TokenBucket`, `descriptor_digest`, `validate_wire`, `registry_record_is_admissible`, and `RBAC`. The gateway enforces runtime policy, deterministic namespacing, credential mediation, rate limits without sessions, request-scoped SSE, and an audited decision chain. Registries help discover and admit packages; they do not decide runtime policy. `phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/code/main.py` adds `RegistryAdmissionController`, `AdmissionLedger`, and digest/namespace helpers to detect drift, and `phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/code/main.py` adds `validate_request`, `validate_method_result`, `select_era`, `rollback_evidence_ready`, and redaction for conformance and release evidence.

Contracts and reliability close the operational loop. `phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/code/main.py` validates descriptors and results with `validate_json_schema`, `validate_header_annotations`, `validate_tool_descriptor`, `validate_content_block`, and `validate_tool_result`. `phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/code/main.py` implements `RequestCoordinator`, `classify_retry`, `MutationLedger`, `DurableTaskService`, `BoundedSseBuffer`, and `reconnect_plan`. `phases/13-tools-and-protocols/23-capstone-tool-ecosystem/code/main.py` integrates discovery, pinned descriptors, RBAC scopes, tasks, and OTel spans through `gateway_call`, `pin_ok`, `orchestrator`, `research_arxiv_search`, and `research_generate_report`.

> [!warning] Production trap
> Hashing a tool description alone misses schema and annotation changes. `descriptor_digest` canonicalizes the full descriptor; a digest match proves stability, not safety, so a poisoned descriptor can be pinned and still be poisoned.


The next checkpoint isolates a failure mode of the mechanism just described.

> [!question]- Think first: A gateway authorizes `Mcp-Name: notes.read`, then forwards the request to a backend that executes `params.name: notes.delete`. Which validation failed, and at what step?
> **Solution:** Header/body routing comparison failed. The gateway must compare the `Mcp-Method` and `Mcp-Name` headers with the body and reject a mismatch with `-32020` before selecting a backend, applying RBAC, or consuming a rate-limit token. Policy applied to a different operation than the one executed is a confused-deputy vulnerability.

```bash
python3 phases/13-tools-and-protocols/06-mcp-fundamentals/code/main.py
python3 phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py
python3 phases/13-tools-and-protocols/08-building-an-mcp-client/code/main.py
python3 phases/13-tools-and-protocols/09-mcp-transports/code/main.py
python3 phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/code/main.py
python3 phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/code/main.py
python3 phases/13-tools-and-protocols/17-mcp-gateways-and-registries/code/main.py
```

## 3. A2A, observability, and routing

MCP is vertical, connecting an agent to tools and resources. A2A is horizontal, connecting independent agents that cannot see inside each other. The repo's `manuals/a2a-101/` documents A2A v1.0.1 as three layers: a Protocol Buffer data model, eleven RPC operations, and three bindings (JSON-RPC, gRPC, and HTTP+JSON). The spec's core rules are strict: an agent is opaque, the server chooses whether to reply with a new task or a direct message, the server owns the task id, a task occupies one of nine states with four terminal states, artifacts rather than messages carry results, events arrive in order, and credentials travel in HTTP headers on every request.

`phases/13-tools-and-protocols/19-a2a-protocol/code/main.py` implements the protocol in miniature with `A2A_VERSION = "1.0"`, `WRITER_AGENT_CARD`, `PART_CONTENT_FIELDS = ("text", "raw", "url", "data")`, `part_content`, `new_message`, `transition`, `writer_send_message`, `finish`, and `writer_endpoint`. A client reads a card, enumerates skills, sends a message, and receives a task transitioning through `TASK_STATE_SUBMITTED`, `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, and `TASK_STATE_COMPLETED`, with the result stored as an artifact. The manual's capture kit runs recorded exchanges with `python3 capture/run.py --check` and follows one streamed task frame by frame from `manuals/a2a-101/capture/out/05-streaming.http`.

A2A deliberately guarantees less than people assume: no registry, no credentials, no retention promise, and no exactly-once effect. The manual's section `1-1-what-a2a-standardizes.md` pairs each guarantee with the host's job. Client implementations should keep each binding in one module, treat everything behind a remote endpoint as private, mint a fresh `messageId` per message, read outputs from artifacts, and send credentials on every request.

Observability makes the protocol chain debuggable. `phases/13-tools-and-protocols/20-opentelemetry-genai/code/main.py` emits OTel-shaped spans with `Span`, `start_span`, `fake_llm_call`, `fake_tool_execute`, `fake_mcp_call`, and `agent_loop`. It follows GenAI semantic conventions: `gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.response.model`, token usage attributes, `gen_ai.tool.name`, `gen_ai.tool.call.id`, and agent attributes, with `CLIENT` spans across process boundaries and `INTERNAL` spans for loop steps. Content capture is off by default and gated by `CAPTURE_CONTENT` / `OTEL_CAPTURE_CONTENT`, because prompts and completions carry PII and cost volume. Trace context propagates across MCP by injecting W3C `traceparent` into HTTP headers or `_meta`.

A routing layer gives one OpenAI-compatible endpoint across providers. `phases/13-tools-and-protocols/21-llm-routing-layer/code/main.py` implements `PRICES`, `ROUTES`, `PII_PATTERNS`, `redact_pii`, `Invocation`, `route`, and `provider_call`, demonstrating alias mapping, priority fallback chains on 5xx, cost tracking, PII redaction before forwarding, and task-aware routing. Routing, MCP gateways, and auth gateways increasingly merge into one control plane, which makes "who authorized which model to call which tool with which data" a single audit question.

| Layer | Standardizes | Deliberately does not guarantee |
| --- | --- | --- |
| MCP | Tool/resource/prompt discovery and invocation, per-request metadata | Cross-server policy or client authorization |
| A2A | Agent cards, task state machine, artifacts, ordered events | Registry, credentials, retention, exactly-once effects |
| Agent Skills | Procedural knowledge package and progressive disclosure | Security isolation or capability grants |
| Gateway | Auth, RBAC, rate limits, credential mediation, audit | Correctness of upstream model or tool semantics |

*Table 2: Responsibility split across MCP, A2A, Skills, and the gateway. Each layer standardizes transport or discovery while leaving authorization and enforcement to host code [1][2].*

> [!info] New to observability conventions?
> Traces answer "where did time and money go," metrics answer "is the system healthy at a glance," and logs answer "what exactly happened in this one call." The GenAI conventions give all three a shared vocabulary so different exporters and dashboards agree.

```bash
python3 phases/13-tools-and-protocols/19-a2a-protocol/code/main.py
python3 phases/13-tools-and-protocols/20-opentelemetry-genai/code/main.py
python3 phases/13-tools-and-protocols/21-llm-routing-layer/code/main.py
```

## 4. Agent Skills and progressive disclosure

An Agent Skill is a directory whose entry point is `SKILL.md`: YAML frontmatter plus Markdown instructions, optionally with `references/`, `scripts/`, and `assets/`. The directory, not the Markdown file alone, is the deployable unit. The portable core requires `name` and `description`; `license`, `compatibility`, `metadata`, and experimental `allowed-tools` are optional. `name` must match the parent directory and follow the naming pattern, and `description` is both documentation and routing metadata: it should state the capability and the trigger boundary.

`phases/13-tools-and-protocols/22-skills-and-agent-sdks/code/main.py` implements the package contract with `CORE_FIELDS`, `NAME_PATTERN`, `ValidationIssue`, `SkillReport`, `FrontmatterSyntaxError`, `parse_frontmatter`, `validate_skill_text`, `TaskShape`, and `select_primitives`. The classification check matters more than the parser: a prompt shapes one interaction, repository instructions describe one codebase, an MCP tool exposes a typed capability, a hook runs deterministic logic on an event, a subagent runs with separate context, and a skill supplies reusable procedural knowledge. Packing all of them into `SKILL.md` produces something that looks portable but depends on one host's undocumented behavior.

Discovery is a compiler pipeline, not a directory scan. `phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/code/main.py` defines `Scope`, `SkillCandidate`, `CatalogBudget`, `CatalogEntry`, `Collision`, `Catalog`, `discover_scope`, `resolve_collisions`, `build_catalog`, `load_skill_body`, `validate_reference`, and `load_reference`. Scopes such as workspace, user, administrator, plugin, and built-in need an explicit precedence policy, because duplicate names can otherwise resolve by discovery order. Collisions need identity beyond `name`: scope, source path, and selection status belong in the catalog entry. Resource paths are a trust boundary, so a reference must resolve inside the skill directory.

Progressive disclosure has three levels. Level 1 is compact catalog metadata: `name` and a description with capability plus trigger, roughly a hundred tokens per entry. Level 2 is the active `SKILL.md` body, which the spec recommends keeping under 500 lines and reading as a map and procedure: task boundary, default workflow, branch conditions, direct references, tool contracts, failure behavior, and verification. Level 3 is supporting resources loaded only when a branch requires them: `references/` for prose and data, `scripts/` for deterministic computation executed through a permitted tool, and `assets/` for templates and fixtures. Branch-specific references such as "for a container image, read `references/container-release.md`" are testable; "read `references/` for more" is not.

Invocation is routing with an abstain option. `phases/13-tools-and-protocols/25-skill-invocation-and-routing/code/main.py` defines `Actor`, `SkillMetadata`, `InvocationPolicy`, `InvocationRequest`, `InvocationDecision`, `relevance_score`, `CorePolicyAdapter`, `ExtensionPolicyAdapter`, `build_invocation_matrix`, and `route_request`. It models the five channels that can start a lifecycle and the five stages: discovery, eligibility, selection, activation, and permission. Explicit invocation is identity-first; implicit invocation is description-first. Host extensions such as `disable-model-invocation` or `argument-hint` are adapters, not portable core.

Skills are context, not a security boundary. `phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/code/main.py` defines `Verdict`, `SandboxPolicy`, `ActionRequest`, `ReviewDecision`, `SandboxViolation`, `normalize_workspace_path`, `inspect_command`, and `review_action`. The five control layers are capability exposure, permission policy, approval gate, sandbox isolation, and verification gate. None proves the others. Command policy must inspect the executable, argument vector, interpreter flags, working directory, path-like arguments, environment, and limits rather than passing one interpolated shell string. Path policy must resolve symlinks and relative segments before comparison. Network access is an independent permission, secret handling is capability design, and approval should follow consequence. A skill that requests `allowed-tools` is suggesting a prompt preference, not gaining operating-system isolation.

> [!important] Skill release gate
> `phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/code/main.py` turns release readiness into a layered check: `lint_package` validates package structure, `TriggerCase` and `evaluate_triggers` measure trigger routing with positive and near-miss prompts, `classification_metrics` reports precision and recall, and `repeated_run_observations` captures uncertainty across runs. Package integrity, fixture success, and real-host portability are separate evidence rows; a passing local fixture does not prove a host can install and run the package.


Use the following question to check whether the reasoning above generalizes.

> [!question]- Think first: A skill says `allowed-tools: [bash, write]` and its body says "only write inside the repo." Does that prevent writing to `/etc`?
> **Solution:** No. `allowed-tools` is host-level capability or approval prompting, not a filesystem sandbox. Containment requires a sandbox or a tool that resolves paths against a declared workspace root and rejects escapes; the sentence in the body is an instruction, not an enforcement mechanism.

```bash
python3 phases/13-tools-and-protocols/22-skills-and-agent-sdks/code/main.py
python3 phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/code/main.py
python3 phases/13-tools-and-protocols/25-skill-invocation-and-routing/code/main.py
python3 phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/code/main.py
python3 phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/code/main.py
```

## 5. Reverse engineering as a tool-using agent workflow

Lessons 32 to 45 of Phase 13 are a self-contained reverse engineering track whose unifying theme is evidence. The legal framing comes first: every target is a program you wrote and compiled from `ledger.c`; the lessons cite fair use and interoperability provisions, and tell you to obtain written authorization for any target you do not own. The engineering rule is equally strict: every claim about a binary carries a hash, a confidence, an authority, and a list of what it cannot show.

The track starts from bytes. `phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/code/main.py` reads ELF headers, section tables, `.symtab`, and `.rela` records from the `fixtures/ledger.c` builds, with `ElfFile.from_path`, `section`, `symbol`, and `section_bytes`; `lab.py` grades five questions against `lab_answers.json`. `phases/13-tools-and-protocols/33-disassembly-and-control-flow/code/main.py` decodes x86-64 instructions with the `Decoder`, `Memory`, and `Instruction` classes, then builds a control-flow graph that can be checked against the listing. `phases/13-tools-and-protocols/34-lifting-to-pseudocode/code/main.py` defines `ElfObject`, `Insn`, `decode_one`, `decode_range`, `render_att`, and `parse_objdump`, showing flags as a variable, stack slots at `-O0`, relocation math, and the switch jump table.

Evidence is the center of the track. `phases/13-tools-and-protocols/35-evidence-confidence-and-unknowns/code/main.py` reproduces the shape of rea's 16-field `Evidence` record: `evidence_id` is `ev_` plus a SHA-256 of semantic content, confidence is one of `observed`, `derived`, or `inferred`, authority names the backing source, `limitations` travels with the record, and unknowns are revisioned records joined by a hash chain. The `code/fixtures/rea-evidence-grade.json` and `rea-evidence-percent-change.json` fixtures are real rea records, and the ledger recomputes their ids. The lessons warn against two confusions: treating decompiler pseudocode as observed behavior, and treating an empty list as proof of absence.

`phases/13-tools-and-protocols/36-rebuild-and-prove-equal/code/main.py` rebuilds a candidate, runs it through a `Harness`, and compares against the original across a grid, with `build_harness`, `execute`, `oracle_disagreements`, `percent_change_model`, `grade_model`, and an optional `REA_COMMAND` live path. `phases/13-tools-and-protocols/37-the-reverse-engineering-landscape/code/main.py` compares tool views with `ToolView`, `FunctionView`, `Block`, `parse_objdump`, `parse_r2_family`, `parse_angr`, `parse_ghidra`, `compare`, and `findings`.

The middle lessons cover what compilers and runtimes actually emit. `38-calling-conventions-and-stack-frames` models System V, Windows x64, AAPCS64, and Apple arm64 with `ABI_NAMES`, `INT_ARG_REGS`, `CALLEE_SAVED`, `describe_object`, and `parse_listing`. `39-compiler-idioms-and-optimization` recovers division idioms through `Magic`, `magic_numbers`, `divisor_from_magic`, `evaluate_division`, and `load_listing`. `40-linking-loading-and-stripped-binaries` parses ELF, COFF, and PE with `ElfFile`, `CoffObject`, `PeImage`, `PltEntry`, `ImportEntry`, and `plan_dynamic_link`. `41-recovering-data-and-types` parses DWARF with `DwarfInfo`, `StructLayout`, `Member`, `FunctionInfo`, `parse_abbreviations`, and `decode_constu`. `42-dynamic-analysis-of-your-own-program` compares static claims with debugger plans through `load_listing`, `make_plan`, `lift_condition`, `struct_layout`, `parse_dies`, and `EXPECTED_CALLS`. `43-bytecode-and-managed-formats` reads Python bytecode and JVM class files with `PycFile`, `read_pyc_header`, `Unmarshaller`, `parse_dis_text`, `ClassFile`, and `JVM_OPCODES`. `44-binary-diffing-and-symbolic-execution` builds control-flow graphs and computes function similarity with `build_cfg`, `FunctionRecord`, `load_image`, `referenced_table`, `jump_table_targets`, and `Stage`.

The final lesson puts the model in the loop responsibly. `phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/code/main.py` scores candidate reconstructions on six fields — `bytes`, `grid`, `fuzz`, `names`, `citations`, and `provenance` — and exposes the harness over stdio MCP with `python3 phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/code/main.py mcp-serve`. The server tools are `list_functions`, `read_strings`, `list_candidates`, and `score_candidate`; the first two restrict their object argument to one of three fixture names so a client cannot read an arbitrary path. The poisoned fixture `ledger-x86_64-O1-poisoned.o` embeds a string that addresses the analyst, and the lesson's rule is to mark every string read from a binary as untrusted content.

The companion manual `manuals/reverse-engineering-101/` drives the real `rea-agents` tool at version 6.7.0 with the Ghidra 12.1.4 provider. `rea doctor --provider ghidra --format json` checks the environment, `rea capabilities --format json` reports the adapter surface, `rea inspect-artifact` reads the file without Java, and `rea function <path> <procedure> --provider ghidra --format json` runs `analyze_function`, which launches a headless JVM on a private copy and asks one question over `ReaGhidraBridge.java`. The manual's capture kit verifies recordings with `python3 capture/run.py --check`. Registration for an agent is an MCP `mcpServers` entry running `npx -y rea-agents@6.7.0 mcp`; the manual warns that the first Ghidra call takes several seconds while later calls on the same file are milliseconds, so the client deadline must exceed the server's import time.

> [!warning] Production trap
> A model can produce a confident reconstruction that compiles, names every parameter, and cites real addresses while still inventing a helper or getting a constant wrong. A passing test suite is evidence about the suite. Require byte comparison, grid agreement, fuzzing, DWARF name checks, citation checks, and provenance before calling a reconstruction verified.


The next checkpoint turns the preceding mechanism into a diagnostic question.

> [!question]- Think first: In the reverse-engineering evidence record, what is the difference between `observed`, `derived`, and `inferred`, and why does a claim need limitations?
> **Solution:** `observed` is read directly from bytes or a run, `derived` is computed from observed records, and `inferred` is an expectation that no observation states yet. Limitations travel with the record because a tool's output covers only part of behavior; missing coverage is unknown, not absence. Without limitations, an analyst or model can overclaim from a partial view.

```bash
python3 phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/code/main.py
python3 phases/13-tools-and-protocols/35-evidence-confidence-and-unknowns/code/main.py
python3 phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/code/main.py
```

## Key takeaways

- The four-step loop `describe → decide → execute → observe` is the invariant; provider function calling, MCP, A2A, and Skills are encodings and policy layers around it [1][2].
- A tool call needs a stable call id, a schema-validated argument object, a serializable result, and a host-side turn limit; invalid arguments belong in validation, not execution.
- Parallel and streaming tool calls trade latency for reassembly complexity; `CallBuffer` and `StreamAccumulator` show the minimum state needed.
- Modern MCP is stateless per request: every call carries version and capabilities in `_meta`, discovery uses `server/discover`, and legacy `initialize` flows belong in a separate adapter.
- MCP security is ordered: validate headers against the body before policy, pin the whole descriptor, namespace before merging, bind tokens to issuer and audience, enforce PKCE and minimal scopes, and treat scanners as tripwires.
- A2A connects opaque agents: cards and skills for discovery, server-owned tasks with nine states, artifacts for results, ordered events, credentials on every request, and no registry or exactly-once guarantee.
- Agent Skills package procedural knowledge: a directory with `SKILL.md`, three disclosure levels, an explicit scope and collision policy, routing with an abstain option, and five independent control layers that no single flag replaces.
- Binary analysis is an evidence discipline: observed, derived, and inferred claims carry hashes, limitations, and unknown records, and no model output is verified without independent ground truth.

## Chapter exam

**Pass bar:** complete all 8 questions, then check your work with the [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] and retry any concept you cannot explain without notes.

### Question 1 — Validation before execution

A model calls a tool with `{"city": 42}` against a schema requiring a string. Where should the failure be handled, and why is retrying the model with the validation error in context often better than crashing the run?

> [!success]- Show solution
> **Answer:** The host validates arguments before execution and should return a structured validation error to the model as an observation, then re-invoke the model; fail fast only if the error is unrecoverable or the tool is consequential.
>
> **Why:** Invalid arguments mean the model produced a wrong shape, not that the side effect should run. `validate(schema, value)` in `01-the-tool-interface` returns field-level errors, which the model can correct on the next turn. Crashing loses progress, while executing corrupts state.

### Question 2 — MCP error ordering

Why does MCP `2026-07-28` reject a request with `-32020` before checking whether the version is supported, and what does that ordering prevent?

> [!success]- Show solution
> **Answer:** `-32020` means the routing headers and body disagree. The server compares header values with body values first, then checks version support, returning `-32022` only after equality is established.
>
> **Why:** A gateway could authorize one operation from a header while the backend executes another from the body. Enforcing agreement first prevents confused-deputy routing and keeps malformed input, version mismatch, capability failure, and authorization failure as distinct evidence.

### Question 3 — Namespacing and descriptor pinning

Two MCP servers both expose a tool named `search`. What does the gateway need to do before merging them, and why is a description hash alone insufficient?

> [!success]- Show solution
> **Answer:** Namespace deterministically (for example `notes.search` and `issues.search`), record the backend mapping separately, and pin a canonical digest of the whole descriptor — schema and annotations included — not just the description.
>
> **Why:** Discovery order must never decide which tool wins. A description hash can stay identical while the schema or annotations change, which is enough to change what the model can request or what the tool does; `descriptor_digest` hashes the full canonical descriptor.

### Question 4 — Skill collision policy

A skill is discovered in both the workspace and user scopes with the same `name`. What must the host decide, and what should appear in diagnostics?

> [!success]- Show solution
> **Answer:** The host must declare one collision policy — keep all candidates, highest precedence wins, reject duplicates, or qualify names by source — and record the rejected or shadowed candidates in diagnostics even when they are absent from the model catalog.
>
> **Why:** Duplicate names otherwise resolve by discovery order, which is not a policy. Keeping shadowed candidates visible lets maintainers debug why the model saw one package and not the other.

### Question 5 — A2A task versus MCP tool call

Compare an A2A task with an MCP tool call: who owns the task id, where do results live, and what stays opaque?

> [!success]- Show solution
> **Answer:** In A2A the server owns the task id and the client only mints the `messageId`; results live in artifacts rather than messages; the called agent's internal reasoning, plans, tool calls, and sub-agent delegation stay opaque.
>
> **Why:** A2A is built for independent agents that may be competitors. Opacity preserves implementation freedom, server-owned ids prevent clients from hijacking tasks, and artifacts give typed outputs such as text, JSON, images, and files.

### Question 6 — Evidence record semantics

In the reverse engineering evidence record, what is the difference between `observed`, `derived`, and `inferred`, and why does the record carry limitations?

> [!success]- Show solution
> **Answer:** `observed` is read from bytes or from a run, `derived` is computed from observed records, and `inferred` is an expectation that no observation states yet. Limitations travel with the record because a tool's output can cover only part of behavior, and missing coverage is unknown, not absence.
>
> **Why:** Treating pseudocode as observed behavior or an empty list as proof of absence is how an agent overclaims. Carrying confidence, authority, limitations, and evidence links lets a reviewer trace every claim to bytes or runs and refuse unsupported promotion.

### Question 7 — MCP-served reverse-engineering harness

Why is `python3 phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/code/main.py mcp-serve` a stronger harness for an agent than a plain decompiler plugin?

> [!success]- Show solution
> **Answer:** It exposes a scoring tool, `score_candidate`, over MCP alongside bounded `list_functions`, `read_strings`, and `list_candidates`, so the agent can check bytes, grid, fuzz, names, citations, and provenance before writing "verified."
>
> **Why:** A decompiler plugin routes model output back into the database as a rename or comment without compiling or running it. The scorecard sits between the model and the database and requires independent evidence; the fixture-name restriction also prevents arbitrary path reads.

### Question 8 — Skill capability versus sandbox

A skill package declares `allowed-tools: [bash, write]` and its instructions say to stay inside the repository. An agent proposes `write("/etc/hosts", ...)`. Which control must block it, and why is the instruction insufficient?

> [!success]- Show solution
> **Answer:** A sandbox or workspace-root path resolver in the host tool must normalize symlinks and relative segments, verify the resolved path lies inside the declared workspace root, and reject the escape. `allowed-tools` and the prose instruction are prompt-level preferences, not operating-system isolation.
>
> **Why:** Skills supply context, not a security boundary. The five independent controls — capability exposure, permission policy, approval gate, sandbox isolation, and verification gate — each cover a failure the others miss; only the sandbox enforces the filesystem boundary deterministically.

## Build and experiment task

Build a minimal MCP-style tool gateway around the repo's lesson 01 harness and verify the four-step loop plus one security invariant.

1. Run the baseline and record the trace, exit code, and turn-limit behavior:

   ```bash
   python3 phases/13-tools-and-protocols/01-the-tool-interface/code/main.py
   ```

2. Copy `phases/13-tools-and-protocols/01-the-tool-interface/code/main.py` into a temporary working directory and add a fourth tool named `delete_note` with `consequential=True`, a required string `note_id`, and an executor that records calls in a list.
3. Change `fake_decide` so the query `"delete the note memo"` emits a call to `delete_note`, and add a guard in `run_loop` after the `GATE` print so a consequential tool is not executed unless a confirmation flag is supplied. Verify that `run_loop` prints the `GATE : tool is consequential, would confirm` line and that the executor is not called when the flag is absent.
4. Integrate the routing rule from `phases/13-tools-and-protocols/06-mcp-fundamentals/code/main.py`: wrap the call in a request carrying `params._meta` with `io.modelcontextprotocol/protocolVersion` set to `2026-07-28` and an empty capabilities object. Add a check that an unsupported version returns code `-32022`, and a second check that a mismatched `Mcp-Name` header/body pair returns `-32020` before policy.
5. Verify with these criteria: the original lesson still exits 0, unknown tools and invalid arguments produce explicit rejection lines, the consequential tool never executes without a confirmation flag, and a mismatched header/body name is rejected before policy.

Then extend the same idea with a skill package check: create a directory with `SKILL.md` containing valid `name` and `description` frontmatter, run `validate_skill_text` from `phases/13-tools-and-protocols/22-skills-and-agent-sdks/code/main.py`, and check descriptions against the trigger-boundary guidance in `phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability`: a vague description such as `"Helps with releases"` lacks the trigger boundary, while `"Validate a release candidate and produce a readiness report. Use when the user asks whether a version is ready to publish."` states capability and trigger.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Primary reference on tool interfaces, MCP/A2A, routing, and agent infrastructure.
[2] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Visual treatment of tools, agent loops, and agent architectures.
[3] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* arXiv:2302.04761. https://arxiv.org/abs/2302.04761 — Learning when and how to call external tools.
[4] Shishir G. Patil, Tianjun Zhang, Xin Wang et al. (2023). *Gorilla: Large Language Model Connected with Massive APIs.* arXiv:2305.15334. https://arxiv.org/abs/2305.15334 — API-aware tool call generation and hallucination reduction.
[5] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — Interleaved reasoning and tool actions.
[6] Shunyu Yao, Noah Shinn, Pedram Razavi et al. (2024). *tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — Benchmark for tool-agent-user interaction and reliable task completion.
[7] Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — Real-world coding-agent benchmark and verification via tests.
[8] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Human-aligned evaluator design for tool and agent outputs.

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches|02 — Agent engineering, memory, and workbenches]]
