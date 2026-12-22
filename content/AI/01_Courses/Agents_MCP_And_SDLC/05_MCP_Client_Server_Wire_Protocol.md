---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Model Context Protocol Specification 2026-07-28"
  - "Model Context Protocol Specification 2025-03-26 and 2025-11-25 legacy lifecycle"
  - "JSON-RPC 2.0 Specification"
  - "OAuth 2.1 and RFC 9728 / RFC 8414 authorization metadata"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
tags:
  - ai
  - ai-engineering
  - agents
  - mcp
  - json-rpc
  - http
  - protocol
  - course
created: 2026-12-22
updated: 2026-12-22
---

# 05 MCP Client-Server Wire Protocol

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]]

**In one sentence:** MCP speaks UTF-8 JSON-RPC 2.0 over `stdio` or Streamable HTTP, and tracing its requests, responses, notifications, headers, and error channels step by step reveals exactly where the host, client, model, and server boundaries sit.

## Chapter objective

By the end of this chapter you will be able to:

- Identify the four real actors and state what the LLM never does directly.
- Trace a complete exchange from remote authentication through discovery, tool invocation, and final agent response.
- Distinguish the `2026-07-28` stateless request pattern from the legacy `2025-03-26` `initialize` handshake and explain dual-era fallback.
- Separate JSON-RPC protocol errors from `tools/call` domain errors and explain SSE response streaming and transport headers.

## Prerequisites

- [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]] for the role overview, primitives, and practical server setup.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] for the full specification reference and authorization details.
- Familiarity with JSON, HTTP requests and headers, and basic authentication concepts.

## Guided walkthrough

### Four actors and who talks to whom

The phrase "the model calls the MCP server" hides four separated pieces. The LLM reads the prompt and tool definitions and decides when to request a tool call; it never opens sockets, runs code, or sees credentials. The MCP host is the user-facing application that owns the agent loop, permissions, and UI. The MCP client is a protocol connector inside the host, exactly one per server, serializing and validating JSON-RPC. The MCP server is a local process or remote service wrapping files, databases, or APIs.

```mermaid
flowchart LR
    U["User"] <--> H["MCP host<br/>agent loop and UI"]
    H <-->|"Model API"| LLM["LLM"]
    H <--> C1["MCP client 1"]
    H <--> C2["MCP client 2"]
    C1 <-->|"JSON-RPC over stdio"| S1["Local MCP server"]
    C2 <-->|"JSON-RPC over Streamable HTTP"| S2["Remote MCP server"]
```

| Actor | Does | Does not |
|---|---|---|
| **LLM** | Reads prompt and tool definitions; chooses tool name and JSON arguments | Open connections, execute code, or see tokens |
| **MCP host** | Runs the agent loop, asks user consent, composes multiple servers | Implement backend-specific logic |
| **MCP client** | Serializes, sends, receives, and validates protocol messages for one server | Reason about the task |
| **MCP server** | Exposes primitives and applies access control over a wrapped system | See the full conversation or other connected servers |

### The common language: JSON-RPC 2.0

Every MCP message is UTF-8 JSON-RPC 2.0 with exactly three shapes: a request with `id`, `method`, and `params`; a response with the same `id` and either `result` or `error`; and a one-way notification with no `id`.

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "list_tasks",
    "arguments": { "view": "Not completed" }
  }
}
```

A successful response carries the same `id` and a `result`:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      { "type": "text", "text": "{\"count\": 5, \"tasks\": []}" }
    ],
    "isError": false
  }
}
```

A protocol-level failure such as an unknown method or invalid params returns an `error` object instead:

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

A notification carries no `id` and expects no response, as in `{ "jsonrpc": "2.0", "method": "notifications/initialized" }` for the legacy lifecycle or progress and catalog-change notices.

### Complete exchange, step by step

```mermaid
sequenceDiagram
    actor User as User
    participant Host as Host and MCP client
    participant LLM as LLM
    participant Srv as MCP server over HTTP

    Note over Host,Srv: Phase 0 — Authentication for remote HTTP
    Host->>Srv: POST /mcp without token
    Srv-->>Host: 401 Unauthorized and WWW-Authenticate

    Note over Host,Srv: Phase 1 — Discovery
    Host->>Srv: POST /mcp server/discover with _meta
    Srv-->>Host: Supported versions, capabilities, serverInfo

    Note over Host,Srv: Phase 2 — Primitive discovery
    Host->>Srv: POST /mcp tools/list
    Srv-->>Host: Tools, JSON Schemas, annotations

    Note over User,Srv: Phase 3 — Real user turn
    User->>Host: What high-priority tasks are open?
    Host->>LLM: Messages and tool definitions
    LLM-->>Host: stop_reason tool_use list_tasks
    Host->>Srv: POST /mcp tools/call list_tasks
    Srv-->>Host: 200 OK result.content
    Host->>LLM: Append tool_result and resume
    LLM-->>Host: Final answer
    Host-->>User: Summarized task list
```

**Phase 0 — authentication for remote servers.** `stdio` has no network authentication: the process inherits the OS user and environment. Streamable HTTP typically uses either a static bearer token sent on every `POST` (missing or invalid tokens get `401 Unauthorized` with `WWW-Authenticate: Bearer`) or OAuth 2.1: the client receives a `401` pointing at `/.well-known/oauth-protected-resource` (RFC 9728), discovers the authorization server (RFC 8414 or OIDC), runs OAuth 2.1 with PKCE in the user's browser, and obtains an access token whose audience is the MCP server itself.

**Phase 1 — discovery and the two protocol eras.** In the modern stateless cycle (`2026-07-28`), every request carries `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities` inside `params._meta`, along with HTTP headers `MCP-Protocol-Version`, `Mcp-Method`, and when applicable `Mcp-Name`. The client may optionally call `server/discover` first to check versions and capabilities; an unsupported version returns an error with supported versions, and the client chooses one and retries. There is no mandatory handshake and no `Mcp-Session-Id`; each request is self-sufficient for mobile, cloud, and load-balanced deployments.

In the legacy cycle (`2025-03-26` and `2025-11-25`, still common in deployed clients), the client sends `initialize` with its `protocolVersion`, `capabilities`, and `clientInfo`; the server replies with `protocolVersion`, capabilities for tools, resources, and prompts, `serverInfo`, and optional `instructions`. A stateful server may also return `Mcp-Session-Id` in an HTTP response header that the client resends on later calls. The client completes the handshake with `notifications/initialized`; an HTTP server replies `202 Accepted` with no body.

> [!warning] Technical rigor note — Stateless baseline versus legacy handshake
> Do not mix the two eras in one mental model. The current baseline is `2026-07-28`, where requests are stateless, versioned through `_meta` and HTTP headers, and optionally preceded by `server/discover`; there is no `initialize` handshake and no `Mcp-Session-Id`. The step-by-step diagrams and examples that show `initialize` and `notifications/initialized` apply to the legacy `2025-03-26` and `2025-11-25` revisions or to dual-era compatibility paths. A dual-era server may support both: a request carrying modern `_meta` is served statelessly, while an `initialize` request selects legacy semantics. On `stdio`, a dual-era client probes `server/discover` and falls back to `initialize` only on a non-modern error or timeout; on HTTP, it inspects a `400` response body before falling back. Verify the exact protocol revision your client and server negotiate in MCP Inspector before debugging application-level failures.

**Phase 2 — primitive discovery.** The client asks `tools/list` and receives the catalog with `inputSchema` and optional annotations. Annotations such as `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint` guide host policy, but they are server-declared hints: real read-only enforcement must live on the server, for example by not exposing write tools at all.

**Phase 3 — invocation and the two error channels.** When the model emits a tool call, the host validates permissions, requests user confirmation for writes, and the client sends `tools/call`. Failures split into JSON-RPC protocol errors (`error: { code, message }`) for missing tools, malformed JSON, or unhandled server faults, and tool execution errors (`result: { isError: true, content: [...] }`) for business or validation failures such as a missing note or an invalid argument value. Execution errors are returned to the LLM as ordinary observations so the model can correct its arguments and retry.

**Phase 4 — direct response or SSE streaming.** The client sends `Accept: application/json, text/event-stream` and `Content-Type: application/json`. A fast operation returns `200 OK` with a single JSON-RPC object; a long operation returns `200 OK` with `Content-Type: text/event-stream`, sending intermediate `notifications/progress` events and a final JSON-RPC response event.

### Transports in detail

| Aspect | `stdio` (local) | Streamable HTTP (remote) |
|---|---|---|
| Physical channel | OS pipes: `stdin` to server, `stdout` to client | HTTP or HTTPS `POST /mcp` |
| Framing | One JSON-RPC message per line (`\n`) | One HTTP request per call, JSON or SSE stream |
| Server logs | `stderr` only; `stdout` breaks parsing | Normal logs to file, journal, or `stderr` |
| Authentication | Environment variables and local user permissions | Bearer token or OAuth 2.1 plus TLS |
| Sessions and scaling | One subprocess per client | Stateless-friendly for mobile, cloud, and load balancers |
| Proxy details | Not applicable | Disable proxy buffering and configure allowed hosts against DNS rebinding |

Typical Streamable HTTP headers in the modern era include `Authorization: Bearer <token>`, `Content-Type: application/json`, `Accept: application/json, text/event-stream`, `MCP-Protocol-Version: 2026-07-28`, `Mcp-Method`, and `Mcp-Name` for named calls. Legacy stateful servers may also use `Mcp-Session-Id`.

> [!question]- Think first: A remote tool call takes 30 seconds and emits progress updates. Which headers and content type let the server stream?
> The client advertises `Accept: application/json, text/event-stream`; the server responds with `Content-Type: text/event-stream` and sends progress notifications followed by the final JSON-RPC response. No separate `GET` stream is needed in the modern request-scoped design.

### Server-to-client communication and primitives

Although clients initiate most traffic, servers send progress notifications inside SSE responses, catalog-change notifications such as `notifications/tools/list_changed` when the client should refresh `tools/list`, and modern resource subscriptions through `subscriptions/listen`. For user input or confirmation, the modern specification returns `resultType: "input_required"` with `inputRequests`; the client gathers answers and retries the original request with `inputResponses`.

The three primitives remain controlled by different actors: tools by the model under host policy, resources by the host application or user, and prompts by the user as slash commands.

### JSON-RPC method cheat sheet

| Direction | Method | Type | Purpose |
|---|---|---|---|
| Client to server | `initialize` | Request | Legacy handshake with version and capabilities |
| Client to server | `notifications/initialized` | Notification | Confirms legacy handshake complete |
| Client to server | `server/discover` | Request | Stateless capability and version discovery in `2026-07-28` |
| Client to server | `ping` | Request | Check liveness |
| Client to server | `tools/list` | Request | Get tool catalog and JSON Schemas |
| Client to server | `tools/call` | Request | Execute a tool with JSON arguments |
| Client to server | `resources/list` or `resources/read` | Request | List or read URI-addressed data |
| Client to server | `prompts/list` or `prompts/get` | Request | List or expand prompt templates |
| Server to client | `notifications/progress` | Notification | Report progress during a long SSE call |
| Server to client | `notifications/tools/list_changed` | Notification | Tell the client to refresh the tool catalog |

## Practical application

Trace one real exchange with a local `stdio` server and the Inspector CLI.

```bash
# Start a server in one terminal, then inspect tool discovery and an error case.
npx @modelcontextprotocol/inspector --cli python mcp-lab/server.py --method tools/list
npx @modelcontextprotocol/inspector --cli python mcp-lab/server.py \
  --method tools/call --tool-name lookup_error_code --tool-arg error_code=UNKNOWN
```

Inspect the response shape. A valid call returns a `result` with structured content; an unknown code returns `isError: true` inside `result` rather than a JSON-RPC `error`. Now pause your server and restart it while capturing logs: any non-JSON line on `stdout` should be treated as a bug, while startup and diagnostic messages belong on `stderr`.

## Active recall

**Question 1:** Which four actors exist in MCP and which one actually opens the connection to the server?

> [!info]- Solution
> **Answer:** The LLM, MCP host, MCP client, and MCP server. The MCP client, living inside the host, speaks JSON-RPC to the server; the LLM never opens connections or executes tools itself.
>
> **Why:** Keeping the model out of transport and credential handling preserves isolation and lets the host enforce identity, consent, and policy.

**Question 2:** A request carries `io.modelcontextprotocol/clientCapabilities` in `_meta` and no `initialize` was sent. Which protocol era is this, and how does the client learn server capabilities?

> [!info]- Solution
> **Answer:** This is the `2026-07-28` stateless era. The client may call `server/discover` for supported versions, capabilities, and server identity, or invoke an RPC directly and handle a version error. The legacy `2025-03-26` era instead uses `initialize`, `notifications/initialized`, and optionally `Mcp-Session-Id`.
>
> **Why:** Modern MCP removes connection-level handshake state so each request is independently routable and self-describing.

**Question 3:** How should a tool report "invalid date format, use YYYY-MM" so the model can recover?

> [!info]- Solution
> **Answer:** Return a normal result with `isError: true` and a text content message describing the invalid value and expected format. Do not return a JSON-RPC protocol error unless the tool name or JSON itself is invalid.
>
> **Why:** Domain errors returned as observations let the model fix arguments on the next turn, while protocol errors are handled outside model reasoning.

**Question 4:** What does the client send in Streamable HTTP to support both quick JSON responses and long SSE progress streams, and what headers identify the request in the modern era?

> [!info]- Solution
> **Answer:** `Accept: application/json, text/event-stream` and `Content-Type: application/json`. Modern requests also send `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` for named calls, matching `_meta` in the body.
>
> **Why:** Negotiating the response type lets the server choose direct JSON or request-scoped SSE, while headers let HTTP proxies and servers route and validate without parsing everything.

**Question 5:** Why must a `stdio` server send logs only to `stderr`?

> [!info]- Solution
> **Answer:** Because `stdout` carries newline-delimited JSON-RPC messages. Any log line or library print to `stdout` corrupts the stream and causes the client parser to fail and drop the connection.
>
> **Why:** In `stdio` transport the process pipe is the protocol wire, so diagnostic output must use the separate error channel.

## Further investigation

- Canonical deep dive: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]].
- Previous chapter: [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]]; next chapter: [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]].
- HTTP transport fundamentals: [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|HTTP Downloads, Ranges, and Integrity]].

## Technical rigor note

> [!warning] Technical rigor note — Protocol revision split
> The wire trace in this chapter intentionally documents both the current `2026-07-28` stateless baseline and the legacy `2025-03-26` / `2025-11-25` `initialize` handshake, because deployed clients vary. Use `server/discover`, per-request `_meta`, and request headers for new servers and clients; support `initialize` and `Mcp-Session-Id` only for legacy compatibility or dual-era operation. Newer revisions also deprecate Roots, Sampling, and Logging in favor of explicit parameters, direct provider APIs, and standard observability, so confirm the negotiated revision in MCP Inspector before relying on a method or header.
