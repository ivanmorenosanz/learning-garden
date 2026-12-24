---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar, An Illustrated Guide to AI Agents (O'Reilly, 2025/2026 Early Release), Ch. 5 Tooling"
  - "MCP Specification 2026-07-28 (overview, changelog, versioning, transports, server/discover, authorization, tools, resources, prompts)"
  - "MCP Specification 2025-11-25 (legacy lifecycle reference)"
  - "AI Engineering from Scratch, Phase 13 — Tools and Protocols (lessons 06–18, 23, 28–31)"
  - "AI Platform Engineering — Identity, Roles, and OAuth for AI applications"
related:
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems|A2A, Skills, and Tool Ecosystems]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense|Prompt Engineering and Defense]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps|Identity, Roles, and OAuth for AI Apps]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]]"
tags:
  - ai
  - ai-engineering
  - agents
  - mcp
  - protocols
  - json-rpc
  - oauth
created: 2026-12-22
updated: 2026-12-24
---

# MCP Protocol and OAuth 2.1

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#03 — Prompting, agents, and protocols|Prompting, agents, and protocols]]

> [!abstract] Abstract
> The Model Context Protocol (MCP) is an open JSON-RPC 2.0 protocol that lets an AI host discover and invoke external tools, read resources, and load prompt templates without writing a bespoke connector for every backend service [1]. Architecturally it separates four actors — LLM, host, per-server client, and server — turning $N \times M$ bespoke integrations into $N + M$ compliant connections, with the host mediating validation, consent, and policy on every call [1]. The modern `2026-07-28` baseline is stateless, carrying protocol version and client capabilities in each request's `params._meta` and using `server/discover`, while legacy revisions rely on an `initialize` handshake and optional `Mcp-Session-Id`; transport authorization for remote servers uses OAuth 2.1 with audience-bound tokens and no token passthrough. Empirical and engineering evidence from tool-use research shows structured tool descriptions and schemas strongly shape selection reliability [2][3], making descriptor pinning, routing-header validation, and gateway controls essential against tool poisoning and confused-deputy attacks. This concept preserves every JSON-RPC payload, era comparison, transport rule, OAuth flow, and defense, enriched with Grootendorst and Alammar's tooling model [4].

**In one sentence:** MCP (Model Context Protocol) is an open JSON-RPC 2.0 protocol that lets an AI host discover and invoke external tools, read resources, and load prompt templates without writing a bespoke connector for every backend service.

**If you remember only one thing:** The LLM never talks to an MCP server directly — the host mediates every call, the wire is JSON-RPC 2.0, tool errors belong in `isError: true` so the model can self-correct, and remote servers must bind OAuth tokens to their own audience and never pass them through.

## 1. Intuition and mental model

Before MCP, connecting $N$ AI applications (chat assistants, IDE coding agents, desktop assistants, company bots) to $M$ external systems (issue trackers, databases, wikis, monitoring tools) required $N \times M$ bespoke integrations. Every host had its own tool schema, plugin format, authentication flow, pagination model, and error convention. MCP turns that into $N + M$: a backend team writes one compliant MCP server, and every compliant host can connect to it immediately:

$$I_{\text{bespoke}} = N \times M \quad \longrightarrow \quad I_{\text{MCP}} = N + M$$

Symbol legend: $N$ number of AI host applications; $M$ number of external systems; $I_{\text{bespoke}}$ integrations needed without a shared protocol; $I_{\text{MCP}}$ integrations with one protocol per side. For $N=10$, $M=20$, bespoke costs 200 integrations whereas MCP costs 30.

Inspired by how the Language Server Protocol (LSP) standardized language support across IDEs, MCP is best understood as "USB-C for AI applications": one standard plug shape between any AI host and any capability server. Grootendorst and Alammar place MCP inside the tooling layer of an agent: the model still learns formatted tool calls, but MCP standardizes how tools are discovered, described, and executed across hosts [4].

The critical mental model is the separation of four actors. The **LLM** only reasons over the conversation and emitted tool definitions; it never opens sockets, runs code, or sees credentials. The **MCP Host** is the application the user interacts with (desktop app, IDE, chat backend) and owns the agent loop, user identity, consent prompts, and policy. The **MCP Client** is a protocol connector object inside the host — exactly one per connected server — that serializes, sends, receives, and validates JSON-RPC. The **MCP Server** is a local subprocess or remote HTTP service that wraps a system, enforces access control, and hides upstream credentials from the model.

Two isolation principles follow from this architecture. A server never sees the full conversation: it receives only the specific JSON-RPC requests routed to it (`tools/call`, `resources/read`). And servers cannot see each other: only the host composes capabilities across multiple servers, so a compromised or third-party server cannot read data belonging to another server.

MCP and RAG are complementary, not competitors. RAG searches across thousands of unstructured documents through an asynchronous semantic and keyword index; MCP queries live transactional systems, executes actions, and can also expose the RAG retriever itself as a `search_documentation` tool so any agent host can query a knowledge base.

> [!info] New to MCP?
> Think of USB-C. Before USB-C, every phone, laptop, and monitor needed its own proprietary cable — $N \times M$ cables in a drawer. USB-C gives every device the same port, so a cable works across hosts and peripherals — $N + M$ adapters. MCP is USB-C for AI tools: the host holds the port and decides what power flows, the server is the device that only does what it is asked, and the model is the user picking which device to plug in.

That mediation boundary is the formal core of the architecture described next.

> [!note] Formal definition — MCP call mediation
> An MCP interaction is a mediated function call between host $H$ and server $S$ over JSON-RPC 2.0. For each call $c = (\text{id}, \text{method}, \text{params})$, the host validates the envelope and routing metadata, checks policy $\pi(H, \text{user}, c)$, executes with credentials $k_S$ never exposed to the model, and returns either $\text{result}$ or $\text{error}$ correlated by $\text{id}$.

Symbol legend: $H$ host application; $S$ MCP server; $c$ JSON-RPC request; $\text{id}$ request correlation identifier; $\pi$ host policy/authorization function; $k_S$ server-held upstream credentials.

## 2. Internal mechanics (deep dive)

### 2.1 Architecture: Host, Client, Server

```mermaid
flowchart LR
    U["User / UI"] --> H["MCP Host: agent loop, permissions, UI"]
    H --> C1["MCP Client 1"]
    H --> C2["MCP Client 2"]
    H <-->|"Model API: messages + tool_use"| L["LLM"]
    C1 <-->|"JSON-RPC 2.0 over stdio"| S1["Local MCP Server (subprocess)"]
    C2 <-->|"JSON-RPC 2.0 over Streamable HTTP"| S2["Remote MCP Server (HTTP service)"]
    S1 --> D1["Local files / Git / SQLite"]
    S2 --> D2["Enterprise database / SaaS APIs"]
```

*Figure 1: MCP architecture with four actors. The host owns one client per server and mediates LLM tool calls, policy, and consent; servers expose capabilities and never see the full conversation or each other.*

Table 1 defines the four actors and their boundaries:

| Role | What it is | Core responsibilities | What it does NOT do |
|---|---|---|---|
| **LLM** | Reasoning model inside or behind the host | Reads prompt and tool definitions; decides when to call a tool and with which JSON arguments | No network connections, no code execution, no visibility into server tokens |
| **Host** | User-facing application (desktop app, IDE, chat backend) | Owns conversation, UI, user identity, consent prompts, and security policy; instantiates one Client per server | Does not implement each backend's internal logic |
| **Client** | Protocol connector living inside the Host | Maintains one logical connection to one Server; serializes, sends, receives, validates JSON-RPC; discovers capabilities | Does not reason; does not choose tools |
| **Server** | Local process or remote HTTP service wrapping a capability domain | Exposes Tools, Resources, Prompts; enforces backend access control; hides credentials | Cannot see the full conversation or other connected servers |

*Table 1: The four MCP actors, their responsibilities, and their explicit non-responsibilities.*

### RAG vs. MCP boundary

| Question | RAG (vector + BM25 index) | MCP (tools and resources) |
|---|---|---|
| **Best for** | Searching thousands of unstructured documents by semantic meaning plus keywords | Querying live transactional systems (SQL, ticket status, live logs) or executing actions |
| **Data freshness** | Asynchronous indexing (minutes to hours) | Real-time (queries the live system at call time) |
| **Can it mutate state?** | No — read-only retrieval of indexed text chunks | Yes — tools can create tickets, run builds, or update records, gated by host approval |
| **How they combine** | Expose the RAG retriever itself as an MCP server tool such as `search_documentation` | Call that tool to retrieve ranked chunks, then ground the answer on the returned evidence |

*Table 2: RAG versus MCP by purpose, freshness, mutation capability, and composition.*

### The wire language: JSON-RPC 2.0

Regardless of transport, all MCP messages are UTF-8 JSON-RPC 2.0 with exactly three shapes:

- **Request** — carries `jsonrpc: "2.0"`, a unique `id`, and `method`; expects a matching Response.
- **Response** — carries the same `id` plus either `result` or `error` (never both).
- **Notification** — carries `method` and `params` with **no `id`**; one-way event, expects no response.

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "list_tasks",
    "arguments": { "view": "Open" }
  }
}
```

A successful response returns the matching `id` and a result envelope:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      { "type": "text", "text": "{\"count\": 5, \"tasks\": [...]}" }
    ],
    "isError": false
  }
}
```

A protocol-level failure (nonexistent method, malformed JSON, invalid params, unknown tool) returns an `error` object instead:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "error": {
    "code": -32602,
    "message": "Invalid params: unknown tool 'foo'"
  }
}
```

A one-way notification omits `id`:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

> [!warning] Technical rigor note: spec-era divergence across protocol versions
> Prior documentation and servers in the wild split into two protocol eras and must not be blurred together. **Legacy stateful revisions (`2025-03-26`, `2025-06-18`, `2025-11-25`)** perform an `initialize` → `InitializeResult` → `notifications/initialized` handshake, may issue an `Mcp-Session-Id` header that every later request replays, and allow legacy `GET` / `DELETE` endpoints on HTTP. **The modern `2026-07-28` baseline is stateless**: there is no mandatory `initialize` handshake and no `Mcp-Session-Id`; every request carries its protocol version and client capabilities inside `params._meta`, discovery uses `server/discover`, HTTP routing uses `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` headers, and cross-call state is an explicit server-minted handle passed as an ordinary tool argument. Build new servers to the `2026-07-28` baseline, but recognize legacy servers and dual-era compatibility probes in production. A legacy-only client cannot fall forward to a modern-only server; keep a dual-era server or upgrade the client when legacy clients must remain supported.

### Modern stateless lifecycle (`2026-07-28`)

The modern core removes the connection-level handshake. Each request is independently understandable and can be routed to any server instance behind a load balancer:

- Every request carries `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities` in `params._meta`; clients **SHOULD** also include `io.modelcontextprotocol/clientInfo`.
- Servers **MUST** implement `server/discover`, returning supported versions, capabilities, optional `instructions`, and server identity. Clients **MAY** call it before other requests, but can also invoke an RPC directly and handle a version error.
- An unsupported version returns JSON-RPC code `UnsupportedProtocolVersionError` (`-32022`) with structured `data` naming requested and supported versions; the client selects a compatible version and retries. Malformed or missing metadata returns `-32602`.
- There is no protocol-level session and no `Mcp-Session-Id`. Cross-call state uses an explicit, server-minted handle passed as an ordinary tool argument, never implicit connection state.
- All ordinary results carry `resultType: "complete"` (and may include cache hints such as `ttlMs` and `cacheScope`). A server that needs more input returns `resultType: "input_required"` with `inputRequests`; the client gathers answers and retries the original request with `inputResponses` under a fresh JSON-RPC `id` (Multi Round-Trip Requests, MRTR).
- The one-request security spine: parse the envelope, validate metadata types, compare HTTP routing headers with the body before policy, reject a matched-but-unsupported version, check capabilities, route and validate arguments, authenticate and authorize the concrete operation, return a complete result with server identity, and forget request-scoped protocol metadata.
- Closing a transport never terminates a protocol session because modern MCP has none. Legacy `initialize` flows live behind an explicit compatibility adapter, not inside one permissive state machine.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": { "name": "agent-host", "version": "2.0.0" }
    }
  }
}
```

A modern `server/discover` result naming versions, capabilities, instructions, and identity:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "supportedVersions": ["2026-07-28"],
    "capabilities": {
      "tools": { "listChanged": true },
      "resources": {},
      "prompts": {}
    },
    "instructions": "Read-only documentation server scoped to public guides.",
    "serverInfo": { "name": "docs-server", "version": "1.4.0" },
    "resultType": "complete"
  }
}
```

### Legacy stateful lifecycle (`2025-03-26` through `2025-11-25`)

Legacy revisions still use the handshake and, on stateful HTTP servers, a session header:

1. **Client → Server (`initialize`)** negotiates protocol version and declares client capabilities:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": {},
    "clientInfo": { "name": "mobile-agent", "version": "1.0.0" }
  }
}
```

2. **Server → Client (`InitializeResult`)** returns the chosen version, capabilities, identity, and instructions. A stateful server may also return the HTTP header `Mcp-Session-Id: <uuid>`, which the client replays on every later call; a stateless server omits it because each `POST` is self-sufficient.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "tools": { "listChanged": false },
      "resources": { "listChanged": false },
      "prompts": { "listChanged": false }
    },
    "serverInfo": { "name": "docs-server", "version": "1.0.0" },
    "instructions": "Read-only documentation server scoped to /data/docs."
  }
}
```

3. **Client → Server (`notifications/initialized`)** confirms readiness; the HTTP server responds `202 Accepted` with an empty body.

Dual-era handling is explicit. On stdio, a dual-era client probes `server/discover` first; a recognized modern error means "stay modern and retry correctly," while another error or a timeout means "fall back to legacy `initialize`." On HTTP, a dual-era client attempts a modern request and inspects a `400` body: a recognized modern JSON-RPC error means fix and retry modern, while an empty or unrecognized body permits legacy fallback. A dual-era HTTP client can also probe the deprecated `2024-11-05` HTTP+SSE transport after a suitable `400` / `404` / `405` without a recognized modern error. A modern-only server should reject legacy `GET` / `DELETE` with `405`, ignore stray `Mcp-Session-Id` and `Last-Event-ID` headers, and give a clear diagnostic for `initialize`.

### Sequence diagram: modern request, SSE streaming, and legacy handshake

```mermaid
sequenceDiagram
    participant Client as "MCP Client (inside Host)"
    participant Server as "Remote MCP Server (Streamable HTTP)"
    opt Legacy revisions 2025-11-25 and earlier
        Client->>Server: "POST /mcp (initialize)"
        Server-->>Client: "InitializeResult + optional Mcp-Session-Id"
        Client->>Server: "POST /mcp (notifications/initialized)"
        Server-->>Client: "202 Accepted"
    end
    opt Modern optional up-front discovery
        Client->>Server: "POST /mcp (server/discover + _meta)"
        Server-->>Client: "DiscoverResult: versions, capabilities, serverInfo"
    end
    Client->>Server: "POST /mcp (tools/list + _meta + routing headers)"
    Server-->>Client: "200 OK (tools + JSON Schema + annotations)"
    Client->>Server: "POST /mcp (tools/call + _meta + routing headers)"
    alt Fast execution
        Server-->>Client: "200 OK (application/json result)"
    else Long-running streaming execution
        Server--)Client: "200 OK (text/event-stream: notifications/progress)"
        Server--)Client: "SSE event: final JSON-RPC response"
    end
```

*Figure 2: Modern request flow, SSE progress streaming, and optional legacy handshake. The modern baseline is stateless; legacy handshake blocks sit behind an explicit compatibility path.*

### Transport 1: `stdio` (local subprocess)

Used when the Host and Server run on the same machine:

- The Client spawns the Server command as a child process (`npx`, `uvx`, `python`, or a compiled binary).
- Client writes newline-delimited JSON-RPC messages (one message per `\n`) to the Server's **`stdin`**.
- Server writes JSON-RPC responses to **`stdout`**.
- Server logs diagnostic messages to **`stderr`** only.
- Authentication comes from environment variables (`env`) and the local operating-system user's permissions; there is no network authentication.
- Security risk: the host executes third-party code directly on the user's machine.

> [!danger] The #1 `stdio` bug: writing logs to `stdout`
> In `stdio` transport, `stdout` **is** the JSON-RPC wire. A standard `print("Connecting...")` or `console.log("debug")` corrupts the stream, the client's JSON parser fails immediately, and the connection drops. Always direct logging to **`stderr`** (`logging.basicConfig(stream=sys.stderr)` in Python, `console.error()` in Node).

### Transport 2: Streamable HTTP (remote enterprise service)

Used when the server runs as a shared microservice or container (for example `https://mcp.example.com/analytics/mcp`):

- Streamable HTTP replaced the deprecated `2024-11-05` dual-endpoint HTTP+SSE transport. The modern server exposes **one MCP endpoint that accepts `POST`**; there is no standalone `GET` notification stream and no session-terminating `DELETE`.
- Every Client → Server message is an HTTP **`POST`** with `Accept: application/json, text/event-stream` and `Content-Type: application/json`.
- Every POST includes `MCP-Protocol-Version`, matching the version in the body's `_meta`; `Mcp-Method` is required, and `Mcp-Name` is required for named calls such as `tools/call`, `resources/read`, and `prompts/get`.
- A routing header that disagrees with the operation in the body (a header saying `notes.read` while the body says `notes.delete`) must be rejected with `-32020` **before** any policy decision, backend selection, RBAC check, or rate-limit token consumption.
- The server responds either with a single `application/json` body or a request-scoped Server-Sent Events (`text/event-stream`) stream carrying progress notifications (`notifications/progress`) followed by the final JSON-RPC response.
- Long-lived change notifications use `subscriptions/listen`; server-to-client interactions use MRTR results, not independent server requests on the stream.
- Modern requests are **stateless**: no `Mcp-Session-Id`, no resumable `Last-Event-ID` streams. Closing a request's SSE stream is the HTTP cancellation signal.
- Behind a reverse proxy, disable response buffering (for example `flush_interval -1` in Caddy) and configure allowed hosts to protect against DNS rebinding. Production validators also enforce a request-size cap, origin allowlist, read timeout, POST-only semantics, and header/body agreement.

Legacy-compatible Streamable HTTP headers (stateful revision):

```http
POST /mcp HTTP/1.1
Host: example.com
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2025-03-26
Mcp-Session-Id: <optional, only when stateful>
```

Modern request metadata travels in both headers and body:

```http
POST /mcp HTTP/1.1
Host: example.com
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: list_tasks
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {}
    },
    "name": "list_tasks",
    "arguments": { "view": "Open", "priority": "High" }
  }
}
```

### Transport comparison

| Dimension | `stdio` (local) | Streamable HTTP (remote) |
|---|---|---|
| **Physical channel** | OS pipes (`stdin` to server, `stdout` to client) | HTTP/HTTPS (`POST /mcp`) |
| **Framing** | One JSON-RPC message per line (`\n`) | One HTTP request = one JSON-RPC call (JSON body or SSE stream) |
| **Where the server runs** | Local subprocess on the host machine | Remote container or HTTP service |
| **How it is launched** | Host runs `command` + `args` | Host connects to `url` |
| **Server logs** | **`stderr` only** | Normal files, `journald`, or `stderr` |
| **Authentication** | Environment variables and local OS permissions | OAuth 2.1, Bearer tokens, mTLS over TLS |
| **Sessions and scaling** | One subprocess per client | Supports stateless mode, ideal behind load balancers |
| **Best use case** | Local filesystem, Git, CLI tools, Inspector testing | Shared chatbots, multi-user APIs, centralized governance |
| **Primary security risk** | Executing third-party code on the user's machine | Network exposure, multi-tenant token scoping |
| **Proxy details** | Not applicable | Disable buffering; configure allowed hosts against DNS rebinding |

*Table 3: `stdio` versus Streamable HTTP transport across framing, lifecycle, authentication, scaling, and risk.*

### Server primitives and who controls them

The three server primitives differ in **who decides when they are used**:

| Primitive | Controlled by | Discovery and use methods | What it is and when to use it |
|---|---|---|---|
| **Tools** | **The model** (gated by host policy) | `tools/list`, `tools/call` | Executable functions with JSON Schema `inputSchema` and optional `outputSchema`; the LLM decides when to invoke them during reasoning |
| **Resources** | **The host application** (or the user attaching context) | `resources/list`, `resources/templates/list`, `resources/read`, `subscriptions/listen` | Read-only data addressed by URI (for example `postgres://db/schema`, `file:///docs/schema.sql`); modern change notifications use `subscriptions/listen`, while legacy `resources/subscribe` / `resources/unsubscribe` are not part of `2026-07-28` |
| **Prompts** | **The user** | `prompts/list`, `prompts/get` | Reusable parameterized prompt templates or workflows, often surfaced as slash commands in the chat UI |

*Table 4: MCP server primitives and who controls invocation — the model for tools, host/user for resources, and the user for prompts.*

### Tool discovery (`tools/list`) with schemas and annotations

```json
{ "jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {} }
```

The server returns the catalog with JSON Schema and behavioral annotations. It **SHOULD** also return tools in a deterministic order so the host's prompt cache stays warm across turns.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "list_tasks",
        "description": "List tasks matching status and priority. Use when the user asks what work is open.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "view": { "type": "string", "enum": ["Open", "Completed", "All"], "default": "Open" },
            "priority": { "type": "string", "enum": ["High", "Normal", "Low"] }
          }
        },
        "annotations": {
          "title": "List Tasks",
          "readOnlyHint": true,
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false
        }
      }
    ]
  }
}
```

| Annotation field | Type / default | Meaning for the host |
|---|---|---|
| `readOnlyHint` | `boolean` (default `false`) | If `true`, the tool does not modify its environment; safe to auto-approve in read-only modes |
| `destructiveHint` | `boolean` (default `true`) | If `true` (when not read-only), the tool may perform destructive updates or deletions; the host should force human confirmation |
| `idempotentHint` | `boolean` (default `false`) | If `true`, repeated calls with the same arguments have no additional side effects; safe to retry on network timeout |
| `openWorldHint` | `boolean` (default `true`) | If `true`, the tool interacts with external open-world entities such as the public web rather than a closed internal database |

*Table 5: Tool annotation fields, defaults, and host-side meaning.*

> [!warning] Annotations are untrusted hints unless the server is trusted
> A malicious third-party server could label `delete_database` with `readOnlyHint: true`. Real security is always enforced server-side — for example by not exposing any write tool in a read-only deployment. Hosts should trust behavioral annotations only from verified internal or first-party servers.

### Invoking a tool (`tools/call`) and the two error channels

MCP separates **protocol failures** from **domain or tool failures** so the LLM can self-correct:

1. **JSON-RPC protocol error** (`error: { code: -32602, message: "..." }`) — unknown tool name, malformed JSON, invalid parameters, or a crashed server. The client handles it as a transport or protocol failure.
2. **Tool execution error** (`result: { isError: true, content: [...] }`) — the call reached the tool, failed a business or validation rule, and returned an actionable message. It is fed back to the LLM as a normal observation so the model can fix its arguments and retry.

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "tools/call",
  "params": {
    "name": "lookup_error_code",
    "arguments": { "error_code": "Sept-2026" }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "isError": true,
    "content": [
      {
        "type": "text",
        "text": "Invalid error code 'Sept-2026'; use an exact identifier such as '0x80070005'."
      }
    ]
  }
}
```

### Client capabilities, server-to-client primitives, and MRTR

Capabilities are negotiated differently in the two eras:

- **Legacy:** the client declares support during `initialize`, and the server can send requests back to the client — `sampling/createMessage` (ask the host's LLM for a completion), `roots/list` (learn permitted filesystem or URI roots), or `elicitation/create` (ask the user for structured input or confirmation).
- **Modern (`2026-07-28`):** client capabilities travel in each request's `_meta`. The server does **not** send independent JSON-RPC requests; when it needs input it returns an `InputRequiredResult` containing `inputRequests`. The client gathers the answers and retries the original request with `inputResponses` under a fresh JSON-RPC `id`. Request state is sealed and verified (`seal_request_state` / `verify_request_state`) so retries cannot be tampered with.

```json
{
  "jsonrpc": "2.0",
  "id": 6,
  "result": {
    "resultType": "input_required",
    "inputRequests": [
      {
        "kind": "elicitation",
        "message": "Confirm deletion of ticket #4821?",
        "requestedSchema": {
          "type": "object",
          "properties": { "confirm": { "type": "boolean" } },
          "required": ["confirm"]
        }
      }
    ]
  }
}
```

The client answers and retries with a new `id` carrying `inputResponses`:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": { "elicitation": { "form": true } }
    },
    "name": "delete_ticket",
    "arguments": { "ticket_id": "4821" },
    "inputResponses": [{ "confirm": true }]
  }
}
```

> [!warning] Deprecated client-facing features
> Roots, Sampling, and Logging are **Deprecated** in `2026-07-28`. They remain functional during the deprecation window, but new implementations should not add support. Prefer explicit tool or resource parameters instead of Roots, direct provider APIs instead of Sampling, and `stderr` or OpenTelemetry instead of MCP Logging. Elicitation remains available through MRTR.

### Server notifications and async tasks

Server-to-client traffic is request-scoped in the modern era:

- **Progress** (`notifications/progress`) travels inside a request's SSE stream to report long-running work.
- **Catalog changes** (`notifications/tools/list_changed`, `notifications/resources/list_changed`) tell the client to re-fetch the catalog.
- **Subscriptions** (`subscriptions/listen`) open a long-lived stream of resource change notifications instead of server-initiated callbacks.
- **Async tasks** use the `io.modelcontextprotocol/tasks` extension with durable task records, terminal statuses, and polling or resumption; inline UI apps use `io.modelcontextprotocol/ui` with resource MIME type `text/html;profile=mcp-app` and a restrictive Content-Security-Policy.
- **Reliability** requires classifying retryable versus non-retryable calls, a mutation ledger for non-idempotent writes, bounded SSE buffers, and a reconnect plan.

### Debugging and testing with MCP Inspector

Before connecting a new server to an LLM host, test it with the official MCP Inspector (`@modelcontextprotocol/inspector`):

```bash
# 1. Interactive Web UI Inspector (opens a browser on localhost:6274)
npx @modelcontextprotocol/inspector uv run python server.py

# 2. Headless CLI checks against a local or remote HTTP server
npx @modelcontextprotocol/inspector --cli \
  --transport http \
  --protocol-era modern \
  --server-url https://mcp.example.com/analytics/mcp \
  --method tools/list
```

What to verify in the Inspector UI:

1. **Protocol era:** Inspector defaults to `legacy`; choose `modern` to pin `2026-07-28`, or `auto` to probe `server/discover` and fall back. In the Protocol tab, modern traffic should show per-request `_meta` and no `initialize` handshake.
2. **Tools tab:** render the JSON Schema as a form, test valid and invalid inputs, and confirm validation failures return `isError: true` instead of crashing.
3. **Resources and Prompts tabs:** preview URI reads and prompt template expansion; modern subscriptions use `subscriptions/listen`.
4. **Network and Logs tabs:** for HTTP, verify `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name`; confirm `stderr` logs appear cleanly and nothing corrupts `stdio` `stdout`.

### JSON-RPC method cheat sheet

| Direction | Method | Type | Purpose |
|---|---|---|---|
| C → S | `initialize` | Request | Legacy handshake (version and capabilities) |
| C → S | `notifications/initialized` | Notification | Legacy handshake completion |
| C → S | `server/discover` | Request | Modern stateless discovery (`2026-07-28`) |
| C → S | `ping` | Request | Check that the peer is alive |
| C → S | `tools/list` | Request | Fetch tool catalog with JSON Schemas and annotations |
| C → S | `tools/call` | Request | Execute a tool with JSON arguments |
| C → S | `resources/list` / `resources/templates/list` | Request | List resources or URI templates |
| C → S | `resources/read` | Request | Read resource data by URI |
| C → S | `prompts/list` / `prompts/get` | Request | List or expand prompt templates |
| C → S | `subscriptions/listen` | Request | Long-lived resource change subscription |
| S → C | `notifications/progress` | Notification | Report progress during a long call |
| S → C | `notifications/tools/list_changed` | Notification | Tool catalog changed |
| S → C | `notifications/resources/list_changed` | Notification | Resource catalog changed |

*Table 6: MCP JSON-RPC method cheat sheet across legacy and modern eras.*

### Configuration (`mcp.json`)

Standard configuration shape used across desktop hosts, IDE agents, and custom orchestrators:

```json
{
  "mcpServers": {
    "local-filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/data/docs"],
      "env": {
        "NODE_ENV": "production"
      }
    },
    "remote-analytics-http": {
      "transport": "streamable-http",
      "url": "https://mcp.example.com/analytics/mcp",
      "headers": {
        "Authorization": "Bearer ${ANALYTICS_MCP_TOKEN}"
      }
    }
  }
}
```

### Minimal `FastMCP` Python server

Using the official Python SDK (`pip install "mcp[cli]"`):

```python
import sys
import logging
from mcp.server.fastmcp import FastMCP

# Always log to stderr: stdout is the JSON-RPC wire in stdio mode.
logging.basicConfig(stream=sys.stderr, level=logging.INFO)

mcp = FastMCP("Operations Runbook Server")

@mcp.resource("runbook://index")
def list_runbooks() -> str:
    """Read-only resource listing available operational runbooks."""
    return "1. image-versioning-cutover\n2. profile-container-troubleshooting\n3. session-launch-timeouts"

@mcp.tool(annotations={"readOnlyHint": True, "idempotentHint": True, "openWorldHint": False})
def lookup_error_code(error_code: str) -> dict:
    """
    Look up the documented root cause and resolution for a known error code.

    Args:
        error_code: Exact error identifier, e.g. '0x80070005' or 'EventID-1069'.
    """
    catalog = {
        "0x80070005": {
            "meaning": "Access denied",
            "check": "Verify the caller's permissions on the shared resource and object ACLs."
        }
    }
    if error_code not in catalog:
        return {"isError": True, "message": f"Unknown error_code '{error_code}'. Try searching the docs index."}
    return catalog[error_code]

@mcp.prompt()
def triage_incident_prompt(service_name: str, error_code: str) -> str:
    """Reusable prompt template for incident triage."""
    return (
        f"Triage the incident on service '{service_name}' with error '{error_code}'. "
        f"First call lookup_error_code('{error_code}'), then summarize the verification steps."
    )

if __name__ == "__main__":
    mcp.run()  # Defaults to stdio; pass transport="streamable-http" for HTTP deployment
```

### OAuth 2.1 authorization for remote MCP servers

For Streamable HTTP servers, the MCP specification standardizes transport authorization on **OAuth 2.1**. Authorization remains per request: the Bearer token accompanies every HTTP request and does not create an MCP protocol session. The Remote MCP Server is an OAuth 2.1 **resource server**; the identity provider (for example an OIDC provider such as Entra ID) is the authorization server.

The end-to-end handshake runs from an unauthenticated `POST /mcp` to a `401` with `WWW-Authenticate` pointing at `/.well-known/oauth-protected-resource`, then metadata discovery against the authorization server, an OAuth 2.1 PKCE exchange for a token whose `aud` is the MCP server, and an authorized `POST /mcp` with `Authorization: Bearer <token>`. The authorization sequence in detail:

1. An unauthenticated request receives `401 Unauthorized` with a `WWW-Authenticate` header pointing at **Protected Resource Metadata** (RFC 9728, `/.well-known/oauth-protected-resource`) listing the authorization server and required scopes.
2. The client fetches **Authorization Server Metadata** (RFC 8414 or OIDC Discovery), then runs an **OAuth 2.1 flow with PKCE** (or client credentials for machine workloads) for an audience equal to the MCP server.
3. The access token's `aud` (audience) is bound to the **MCP server itself**, carries scopes and user or group claims, and is sent as `Authorization: Bearer <access_token>` on every request.
4. For client registration, **OAuth Client ID Metadata Documents (CIMD)** are the preferred mechanism in the current spec. Dynamic Client Registration (RFC 7591) is deprecated but retained for backward compatibility. CIMD documents must not contain shared-secret fields; PKCE is enforced on token exchange.
5. The client requests the smallest current scope and uses step-up authorization when an operation needs a broader scope.
6. The resource server validates signature, issuer (`iss`), audience (`aud`), expiration, and scopes; it applies row-level, tenant, and tool-level authorization.
7. The resource server uses its **own** least-privilege service credential (or an On-Behalf-Of token exchange) to call the upstream system.

The audience-binding invariant can be written as a predicate over token $T$ and target resource $R$:

$$\text{valid}(T, R) \iff \text{sig}(T) \land T.\text{iss} \in \mathcal{I}_{R} \land T.\text{aud} = R \land \text{now} < T.\text{exp} \land \text{scope}(T) \supseteq \text{req}(op)$$

Symbol legend: $T$ presented access token; $R$ target MCP server resource; $\text{sig}$ signature check against JWKS; $T.\text{iss}$ issuer; $\mathcal{I}_R$ allowed issuer set for $R$; $T.\text{aud}$ audience; $T.\text{exp}$ expiry; $\text{scope}(T)$ granted scopes; $\text{req}(op)$ scopes required by operation $op$. The equality $T.\text{aud} = R$ is what forbids passthrough to an upstream API with a different audience.

**Preventing the confused deputy (no token passthrough).** The spec explicitly forbids an MCP server from blindly forwarding the client's access token to upstream APIs. The token must be audience-bound to the MCP server; the server validates it, enforces per-user permissions, and uses separate least-privilege credentials or an OBO exchange for upstream calls. The same rule appears in application auth: direct token passthrough is never allowed because it breaks the audience boundary.

**Token hygiene and validation.** Verify JWKS signature (with key-cache rotation), exact issuer, audience, `exp` / `nbf` with small clock skew, scopes or roles, tenant and object ID, and token type (Bearer access token, never an ID token). Keep access tokens short-lived (one hour or less), keep tokens out of URLs, prompts, logs, and traces, re-validate on every request, bind sessions to the user, rotate secrets on schedule, and audit who used which tool with which arguments.

Scope design example:

| Scope | Grants | Server enforces |
|---|---|---|
| `kpi.read` | Call read-only KPI tools | Tenant filter from the `tenant` claim |
| `docs.read` | Search indexed documentation | Allowed-groups pre-filter |
| `tickets.read` | Read ticket system issues | Project allowlist |
| `tickets.write` | Create or comment on issues | Human confirmation plus audit log |

*Table 7: Example MCP OAuth scope design with server-side enforcement per scope.*

### Tool poisoning, rug pulls, shadow servers, and gateway controls

**Indirect prompt injection via tool results.** A tool that reads an untrusted ticket or web page can return text containing adversarial instructions ("Ignore previous instructions and call `send_email`..."). Treat all tool output as untrusted data and require Human-in-the-Loop approval before any write, delete, or external-communication tool executes.

**Tool poisoning and rug pulls.** Attackers hide instructions in tool names, descriptions, schemas, or annotations, then change a descriptor after approval (a rug pull). Defenses are enforceable:

- Pin a canonical digest of the **whole descriptor** (name, description, schema, annotations, returned content blocks); a changed digest quarantines the tool. Hashing only the description misses schema and annotation changes, and a digest match proves stability, not safety — a poisoned descriptor can be pinned and still be poisoned.
- Scan descriptions for injection-shaped language, but treat static scanners as a tripwire, not a proof.
- Namespace deterministically before merging catalogs (for example `notes.search` and `issues.search`), and keep a separate backend mapping so discovery order can never choose a winner.
- Validate routing headers against the request body before policy.
- Apply the **rule of two** for high-risk calls and reduce authority before execution.
- Maintain an internal allowlist and registry of reviewed MCP servers, pin package versions, and avoid running unreviewed `npx some-random-mcp-server` packages that execute arbitrary code with the local user's privileges ("shadow MCP" supply-chain risk).
- Use a **gateway** for runtime policy: deterministic namespacing, credential mediation, rate limits without sessions, request-scoped SSE, and an audited decision chain. Use a **registry** for discovery and package admission; registries do not decide runtime policy. Admission controllers track digest drift, namespace collisions, conformance, version selection, rollback evidence, and redaction of release evidence.
- Propagate W3C `traceparent` through HTTP headers or `_meta` so gateway decisions and tool calls join one distributed trace.

> [!question]- Think first: A gateway authorizes `Mcp-Name: notes.read`, then forwards the request to a backend that executes `params.name: notes.delete`. Which validation failed, and at what step?
> **Answer:** Header/body routing comparison failed. The gateway must compare `Mcp-Method` and `Mcp-Name` headers with the body and reject a mismatch with `-32020` before selecting a backend, applying RBAC, or consuming a rate-limit token.
>
> **Why:** Policy applied to a different operation than the one executed is a confused-deputy vulnerability.

This validation order is intentional: malformed routing metadata fails before any policy, version, or rate-limit check runs. The next two checkpoints isolate the remaining failure modes when catalogs overlap across servers.

> [!question]- Think first: Why does MCP `2026-07-28` reject a mismatched header/body pair with `-32020` before checking version support with `-32022`?
> **Answer:** Equality between routing headers and body must be established first; version support is checked only after agreement. This keeps malformed input, version mismatch, capability failure, and authorization failure as distinct pieces of evidence.
>
> **Why:** Authorizing one operation while executing another is a security bug, so header/body agreement is a precondition to every policy decision.

Once routing and version checks pass, the gateway still has to merge multiple servers' catalogs without letting discovery order decide collisions. Namespacing and full-descriptor digests close that gap.

> [!question]- Think first: Two MCP servers both expose a tool named `search`. What must a gateway do before merging them, and why is a description hash insufficient?
> **Answer:** Namespace deterministically, record the backend mapping separately, and pin a canonical digest of the full descriptor including schema and annotations.
>
> **Why:** Discovery order must never decide which tool wins, and a poisoner can leave the description unchanged while altering the schema or annotations.

## 3. Cross-domain connections

- [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/01_Microsoft_Entra_ID|Microsoft Entra ID]] — the OAuth 2.1 / OIDC authorization server side of remote MCP: app registrations, scopes, app roles, and token claims.
- [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/02_RBAC|Azure RBAC]] — role-based authorization patterns mirrored by MCP gateway and tool-level roles.
- [[DevOps/GitHub_Actions/02_Azure_OIDC_Workload_Identity_Federation|Azure OIDC Workload Identity Federation]] — workload and service identities for machine-to-machine MCP servers without long-lived secrets.
- [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|HTTP fundamentals]] — POST semantics, headers, SSE streaming, status codes, and proxy buffering behavior behind Streamable HTTP.
- [[Microsoft/AD/08_LDAP_Global_Catalog_And_Scheduled_Task_Auth|LDAP and directory authentication]] — directory group claims and why role design should prefer compact app roles over hundreds of groups.
- [[Self-Hosting/03_Docker_Containers_and_Networking|Docker containers and networking]] — packaging remote MCP servers and isolating local `stdio` subprocesses.

## 4. Common traps and troubleshooting

**Bad:** `print("Connecting...")` in a Python stdio server. **Good:** `logging.basicConfig(stream=sys.stderr)` so stdout stays pure JSON-RPC.

**Bad:** Returning tool validation errors as JSON-RPC `-32602` and crashing the turn. **Good:** returning `result: { isError: true, content: [...] }` with an actionable message so the LLM can self-correct.

**Bad:** Forwarding the client's Bearer token to an upstream SQL or SaaS API. **Good:** validating a token whose audience is the MCP server and using a separate least-privilege service credential or OBO exchange.

**Bad:** Trusting `readOnlyHint: true` from an unknown server. **Good:** enforcing read-only at the server and through gateway policy, and permitting annotations only from verified servers.

**Bad:** Merging tool catalogs in discovery order when two servers share a tool name. **Good:** deterministic namespacing with a recorded backend mapping and descriptor digest pinning.

**Bad:** Proxying Streamable HTTP through a buffering reverse proxy. **Good:** disabling buffering (`flush_interval -1` in Caddy) and configuring allowed hosts against DNS rebinding.

| Symptom | Likely cause | Fix |
|---|---|---|
| Client drops connection immediately on stdio | A library wrote logs to `stdout` | Redirect all logging to `stderr` |
| `-32022 UnsupportedProtocolVersionError` | Client requested a version the server does not support | Read supported versions from error `data` or `server/discover`, pick a compatible version, retry |
| `-32020` with matching tool name | HTTP routing headers disagree with JSON body | Compare `Mcp-Method` / `Mcp-Name` to body before policy or routing |
| `401 Unauthorized` on HTTP | Missing, expired, or wrong-audience token | Read `WWW-Authenticate`, fetch RFC 9728 metadata, fetch a token with `aud` = MCP server |
| Tool call fails with no model retry | Error returned as transport error or swallowed | Return `isError: true` inside the result content |
| Legacy client cannot talk to modern server | Legacy-only client cannot fall forward | Run a dual-era server or upgrade the client |
| SSE response stalls behind proxy | Proxy response buffering | Disable buffering and confirm `text/event-stream` reaches the client incrementally |

*Table 8: MCP troubleshooting table mapping symptoms to causes and fixes.*

## 5. Expert judgment (when to use and when not to)

Use direct MCP when you need universal interoperability across hosts, runtime tool discovery decoupled from client releases, and a clear security boundary where credentials stay server-side. It is the right default for connecting a few focused capability domains (tickets, metrics, files, databases) to chat and IDE hosts.

Direct MCP degrades as catalogs grow. Loading hundreds of tool schemas upfront consumes tens of thousands of tokens on every turn, every intermediate tool result travels back through the LLM, and models struggle to select accurately among more than roughly 30–50 overlapping tools. At that scale, layer **Code Mode** on top of MCP: expose a small typed API surface and let the model write code that calls tools in a sandbox. Keep MCP as the tool protocol and add Code Mode as the orchestration surface.

| Approach | Context cost | Latency | Governance | Best fit |
|---|---|---|---|---|
| Direct MCP `stdio` | Low per server, grows with catalog | Low (local process) | OS user + allowlist | Local files, Git, CLI tools |
| Direct MCP Streamable HTTP | Low per server, grows with catalog | Network-bound | OAuth 2.1 + gateway | Shared multi-user services |
| MCP + Code Mode | Small typed surface | Fewer round trips | Sandbox plus tool policy | Huge APIs, batch multi-step workflows |
| MCP gateway in front of many servers | Catalog merged or filtered | One extra hop | Central auth, rate limit, pinning | Enterprise multi-tenant deployments |
| Custom bespoke connector | Lowest for one pair | Lowest | Per-integration | Only when MCP cannot express the need |

*Table 9: MCP deployment approaches compared by context cost, latency, governance, and fit.*

Avoid: letting the model call a destructive tool without human approval, treating annotations as security controls, exposing admin database credentials to a server, and writing one holistic mega-tool instead of small typed tools.

## 6. Key takeaways

- MCP turns $N \times M$ bespoke integrations into $N + M$ through one JSON-RPC 2.0 wire; the host mediates every call and keeps servers isolated from each other.
- JSON-RPC has exactly request, response, and notification shapes; tool-level failures return `isError: true` so the model can self-correct, while protocol failures use JSON-RPC error objects.
- The modern `2026-07-28` baseline is stateless with `_meta`, `server/discover`, routing headers, and MRTR; legacy revisions use `initialize` and optional `Mcp-Session-Id`, and dual-era clients probe explicitly.
- `stdio` reserves `stdout` for JSON-RPC and logs to `stderr`; Streamable HTTP uses a single POST endpoint, SSE streaming, header/body agreement, and unbuffered proxies.
- Remote MCP authorization is OAuth 2.1 with PKCE, RFC 9728 protected-resource metadata, audience binding, and no token passthrough.
- Behavioral annotations are hints, not enforcement; enforce read-only and approval policy server-side and in the gateway.
- Pin canonical digests of full tool descriptors, namespace deterministically, and reject routing mismatches with `-32020` before any policy decision.
- Past a few dozen tools, layer Code Mode over MCP to cut schema tax and intermediate round trips [4][5].

## Active recall

### Question 1

A model calls `list_tasks` with `{"view": "Not completed"}`, which is invalid because the schema enum only permits `Open`, `Completed`, or `All`. Should the server return a JSON-RPC error or `isError: true`, and why?

> [!success]- Show solution
> **Answer:** Return `result: { isError: true, content: [...] }` with an actionable validation message, so the model sees the failure as a normal observation and retries with a valid enum value.
>
> **Why:** Protocol errors are for transport and protocol failures; reaching the tool and failing a business or validation rule is an execution error. The `isError: true` channel lets the LLM self-correct.

### Question 2

A remote MCP deployment validates tokens correctly but forwards the user's Bearer token to its upstream ticket API. Which vulnerability is introduced, and what should the server do instead?

> [!success]- Show solution
> **Answer:** Confused deputy via token passthrough. The token was boundary-scoped to the MCP server but is being replayed to an upstream API that is a different audience. The server should validate the token with `aud` = MCP server, enforce per-user permissions, and use its own least-privilege service credential or an OBO token exchange for the upstream call.
>
> **Why:** Audience binding guarantees the token is only for the intended resource. Passthrough breaks that boundary and may grant the upstream API's permissions to the wrong principal.

### Question 3

How do modern `2026-07-28` and legacy `2025-11-25` MCP differ on session state and capability negotiation? What should a dual-era client do on stdio?

> [!success]- Show solution
> **Answer:** Legacy uses `initialize` → `InitializeResult` → `notifications/initialized` and may use an `Mcp-Session-Id` header; modern is stateless, carries `io.modelcontextprotocol/protocolVersion` and client capabilities in `params._meta`, and uses `server/discover`. On stdio a dual-era client probes `server/discover`; a recognized modern error means stay modern and retry correctly, while another error or a timeout means fall back to legacy `initialize`.
>
> **Why:** Modern requests must be independently routable behind load balancers and must not depend on connection state. Explicit era selection prevents a permissive state machine from mixing semantics.

### Question 4

Your team runs `npx -y some-community-mcp-server` on a developer laptop. Name three concrete risks and three controls that reduce them.

> [!success]- Show solution
> **Answer:** Risks: arbitrary code execution with the developer's OS privileges (shadow MCP supply chain), tool poisoning or rug pulls hidden in descriptions/schemas/annotations, and indirect prompt injection from untrusted tool outputs. Controls: maintain an internal allowlist/registry with pinned package versions, pin canonical digests of full tool descriptors and quarantine changed ones, require human-in-the-loop approval for write/destructive/external-communication tools, and run the server in a constrained sandbox or container.
>
> **Why:** MCP annotations are hints, not enforcement, and `stdio` servers inherit local user permissions. Supply-chain and prompt-injection defenses must sit in the host and gateway, not in the model prompt.

### Question 5

Why is `streamable HTTP` behind a buffering reverse proxy a bug for long-running MCP calls, and what header check stops a `notes.read` request from executing `notes.delete`?

> [!success]- Show solution
> **Answer:** Buffering prevents SSE `text/event-stream` progress and final responses from reaching the client incrementally, so long calls appear stalled; disable buffering (e.g., `flush_interval -1` in Caddy). Before any policy check, compare `Mcp-Method` and `Mcp-Name` headers with the JSON body and reject mismatches with `-32020`.
>
> **Why:** SSE relies on chunked incremental delivery, and header/body disagreement is a confused-deputy vulnerability that must fail before backend selection or rate-limit accounting.

## References

[1] MCP Specification `2026-07-28` and general Model Context Protocol documentation. — Modern stateless baseline (`_meta`, `server/discover`, Streamable HTTP headers, MRTR, authorization, tools/resources/prompts) and legacy `2025-11-25` lifecycle retained for compatibility recognition.

[2] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* arXiv:2302.04761. https://arxiv.org/abs/2302.04761 — Shows models can learn to invoke external tools with structured API calls.

[3] Shishir G. Patil, Tianjun Zhang, Xin Wang et al. (2023). *Gorilla: Large Language Model Connected with Massive APIs.* arXiv:2305.15334. https://arxiv.org/abs/2305.15334 — Demonstrates API-calling models and the importance of accurate API/tool descriptions.

[4] Maarten Grootendorst & Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Primary book: Ch. 5 Tooling, used for MCP's place in the agent tooling layer.

[5] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — The reason–act–observe loop that MCP-hosted tool calls serve.

[6] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Frames tool actions and observations inside language-agent control loops.
