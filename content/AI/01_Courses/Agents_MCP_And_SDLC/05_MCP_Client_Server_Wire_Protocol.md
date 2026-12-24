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
  - "ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., 2022)"
  - "Cognitive Architectures for Language Agents (Sumers et al., 2023)"
  - "Grootendorst & Alammar (2025/2026), An Illustrated Guide to AI Agents, O'Reilly Media"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]]"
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
updated: 2026-12-24
---

# 05 — MCP Client-Server Wire Protocol

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Theme: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents#Theme 2 — Persistent memory and the MCP protocol|Theme 2 — Persistent memory and the MCP protocol]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 — MCP]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 — Code Mode]]

> [!abstract] Abstract
> The Model Context Protocol carries every interaction as UTF-8 JSON-RPC 2.0 over `stdio` or Streamable HTTP, with three message shapes — requests with an `id`, responses matching that `id` with either `result` or `error`, and one-way notifications without an `id` [1][2]. A complete agent turn passes through four distinct actors: the LLM chooses a tool call, the host owns consent and policy, a per-server MCP client serializes the protocol message, and the server executes it, while an agent loop such as ReAct interleaves the resulting observation with further reasoning [3][4]. The `2026-07-28` baseline makes requests self-describing through `_meta` and HTTP headers and replaces the legacy `initialize` handshake with optional `server/discover`, while older `2025-03-26` and `2025-11-25` deployments still rely on `initialize`, `notifications/initialized`, and optional `Mcp-Session-Id`. This chapter traces authentication, discovery, invocation, error channels, and SSE streaming message by message, and contrasts both protocol eras.

**In one sentence:** MCP speaks UTF-8 JSON-RPC 2.0 over `stdio` or Streamable HTTP, and tracing its requests, responses, notifications, headers, and error channels step by step reveals exactly where the host, client, model, and server boundaries sit.

**If you remember only one thing:** The model never opens a socket — it only chooses a tool name and JSON arguments; the host and its per-server MCP client do the wire work, and errors split into JSON-RPC protocol failures versus `isError: true` tool results.

## Prerequisites

- [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 — MCP]] for the role overview, primitives, and practical server setup.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] for the full specification reference and authorization details.
- Familiarity with JSON, HTTP requests and headers, and basic authentication concepts.

> [!info] New to wire protocols and JSON-RPC?
> Think of a restaurant order ticket. The diner (the LLM) says what they want but never enters the kitchen; the waiter (the host and MCP client) writes a numbered ticket, checks it, carries it to the kitchen (the MCP server), and brings back a matching numbered plate. A ticket without a number is a shout across the room — a notification that expects no reply. If the kitchen is out of an ingredient, it still returns a numbered plate saying "no salmon" (a tool `isError` result) so the diner can order something else; if the ticket is illegible or the kitchen has no such station, the order is rejected at the door (a JSON-RPC protocol error).

```mermaid
flowchart LR
    U["User"] <--> H["MCP host<br/>agent loop and UI"]
    H <-->|"Model API"| LLM["LLM"]
    H <--> C1["MCP client 1"]
    H <--> C2["MCP client 2"]
    C1 <-->|"JSON-RPC over stdio"| S1["Local MCP server"]
    C2 <-->|"JSON-RPC over Streamable HTTP"| S2["Remote MCP server"]
```

*Figure 1: The four-actor model of an MCP exchange. Only the MCP client speaks to the server; the LLM sits behind the host's model API and never handles sockets, tokens, or code execution [1][2].*

## 1. Four actors and who talks to whom

The phrase "the model calls the MCP server" hides four separated pieces. The LLM reads the prompt and tool definitions and decides when to request a tool call; it never opens sockets, runs code, or sees credentials. The MCP host is the user-facing application that owns the agent loop, permissions, and UI. The MCP client is a protocol connector inside the host, exactly one per server, serializing and validating JSON-RPC. The MCP server is a local process or remote service wrapping files, databases, or APIs.

| Actor | Does | Does not |
|---|---|---|
| **LLM** | Reads prompt and tool definitions; chooses tool name and JSON arguments | Open connections, execute code, or see tokens |
| **MCP host** | Runs the agent loop, asks user consent, composes multiple servers | Implement backend-specific logic |
| **MCP client** | Serializes, sends, receives, and validates protocol messages for one server | Reason about the task |
| **MCP server** | Exposes primitives and applies access control over a wrapped system | See the full conversation or other connected servers |

*Table 1: Responsibilities of the four actors in an MCP exchange. The separation keeps transport, credentials, and reasoning in different trust domains [1][3].*

## 2. The common language: JSON-RPC 2.0

Every MCP message is UTF-8 JSON-RPC 2.0 with exactly three shapes: a request with `id`, `method`, and `params`; a response with the same `id` and either `result` or `error`; and a one-way notification with no `id` [2].

> [!note] Formal definition — JSON-RPC message algebra
> Let $M$ be the set of protocol methods and $I$ the set of request identifiers. A conversation consists of three message types:
> $$\text{Request} = (id \in I, method \in M, params),\quad \text{Response} = (id \in I, result \mid error),\quad \text{Notification} = (method \in M, params)$$
> A response correlates to a request iff $id_{\text{response}} = id_{\text{request}}$, and at most one response may be sent for each request $id$.

- $id$: client-chosen identifier, unique among in-flight requests on a connection.
- $method$: string naming the RPC, such as `tools/call` or `server/discover`.
- $result$ / $error$: mutually exclusive payloads; a response carries exactly one.
- Notification: carries no `id` and expects no response.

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

> [!question]- Think first: A client sends two concurrent requests with the same `id` on one connection and receives one response. What has gone wrong?
> **Solution:** JSON-RPC correlates responses to requests solely by `id`, so duplicate in-flight identifiers make the response ambiguous and half the requests can never be matched. In-flight request IDs must be unique per connection; a response also cannot be matched to a notification because notifications carry no ID.

## 3. Complete exchange, step by step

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

*Figure 2: An end-to-end MCP exchange across five phases: authentication, discovery, primitive listing, tool invocation, and final answer. The modern stateless cycle skips any connection-level handshake while the legacy cycle inserts `initialize` and `notifications/initialized` [1][2].*

### Phase 0 — authentication for remote servers

`stdio` has no network authentication: the process inherits the OS user and environment. Streamable HTTP typically uses either a static bearer token sent on every `POST` (missing or invalid tokens get `401 Unauthorized` with `WWW-Authenticate: Bearer`) or OAuth 2.1: the client receives a `401` pointing at `/.well-known/oauth-protected-resource` (RFC 9728), discovers the authorization server (RFC 8414 or OIDC), runs OAuth 2.1 with PKCE in the user's browser, and obtains an access token whose audience is the MCP server itself.

### Phase 1 — discovery and the two protocol eras

In the modern stateless cycle (`2026-07-28`), every request carries `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities` inside `params._meta`, along with HTTP headers `MCP-Protocol-Version`, `Mcp-Method`, and when applicable `Mcp-Name`. The client may optionally call `server/discover` first to check versions and capabilities; an unsupported version returns an error with supported versions, and the client chooses one and retries. There is no mandatory handshake and no `Mcp-Session-Id`; each request is self-sufficient for mobile, cloud, and load-balanced deployments.

In the legacy cycle (`2025-03-26` and `2025-11-25`, still common in deployed clients), the client sends `initialize` with its `protocolVersion`, `capabilities`, and `clientInfo`; the server replies with `protocolVersion`, capabilities for tools, resources, and prompts, `serverInfo`, and optional `instructions`. A stateful server may also return `Mcp-Session-Id` in an HTTP response header that the client resends on later calls. The client completes the handshake with `notifications/initialized`; an HTTP server replies `202 Accepted` with no body.

### Phase 2 — primitive discovery

The client asks `tools/list` and receives the catalog with `inputSchema` and optional annotations. Annotations such as `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint` guide host policy, but they are server-declared hints: real read-only enforcement must live on the server, for example by not exposing write tools at all.

### Phase 3 — invocation and the two error channels

When the model emits a tool call, the host validates permissions, requests user confirmation for writes, and the client sends `tools/call`. Failures split into JSON-RPC protocol errors (`error: { code, message }`) for missing tools, malformed JSON, or unhandled server faults, and tool execution errors (`result: { isError: true, content: [...] }`) for business or validation failures such as a missing note or an invalid argument value. Execution errors are returned to the LLM as ordinary observations so the model can correct its arguments and retry.

### Phase 4 — direct response or SSE streaming

The client sends `Accept: application/json, text/event-stream` and `Content-Type: application/json`. A fast operation returns `200 OK` with a single JSON-RPC object; a long operation returns `200 OK` with `Content-Type: text/event-stream`, sending intermediate `notifications/progress` events and a final JSON-RPC response event.

> [!question]- Think first: A remote tool call takes 30 seconds and emits progress updates. Which headers and content type let the server stream?
> **Solution:** The client advertises `Accept: application/json, text/event-stream`; the server responds with `Content-Type: text/event-stream` and sends progress notifications followed by the final JSON-RPC response. No separate `GET` stream is needed in the modern request-scoped design.

## 4. Transports in detail

| Aspect | `stdio` (local) | Streamable HTTP (remote) |
|---|---|---|
| Physical channel | OS pipes: `stdin` to server, `stdout` to client | HTTP or HTTPS `POST /mcp` |
| Framing | One JSON-RPC message per line (`\n`) | One HTTP request per call, JSON or SSE stream |
| Server logs | `stderr` only; `stdout` breaks parsing | Normal logs to file, journal, or `stderr` |
| Authentication | Environment variables and local user permissions | Bearer token or OAuth 2.1 plus TLS |
| Sessions and scaling | One subprocess per client | Stateless-friendly for mobile, cloud, and load balancers |
| Proxy details | Not applicable | Disable proxy buffering and configure allowed hosts against DNS rebinding |

*Table 2: `stdio` versus Streamable HTTP transports. Both carry the same JSON-RPC message model but differ in framing, authentication, logging, and scaling properties [1][2].*

Typical Streamable HTTP headers in the modern era include `Authorization: Bearer <token>`, `Content-Type: application/json`, `Accept: application/json, text/event-stream`, `MCP-Protocol-Version: 2026-07-28`, `Mcp-Method`, and `Mcp-Name` for named calls. Legacy stateful servers may also use `Mcp-Session-Id`.

> [!warning] Technical rigor note — Stateless baseline versus legacy handshake
> Do not mix the two eras in one mental model. The current baseline is `2026-07-28`, where requests are stateless, versioned through `_meta` and HTTP headers, and optionally preceded by `server/discover`; there is no `initialize` handshake and no `Mcp-Session-Id`. The step-by-step diagrams and examples that show `initialize` and `notifications/initialized` apply to the legacy `2025-03-26` and `2025-11-25` revisions or to dual-era compatibility paths. A dual-era server may support both: a request carrying modern `_meta` is served statelessly, while an `initialize` request selects legacy semantics. On `stdio`, a dual-era client probes `server/discover` and falls back to `initialize` only on a non-modern error or timeout; on HTTP, it inspects a `400` response body before falling back. Verify the exact protocol revision your client and server negotiate in MCP Inspector before debugging application-level failures.

## 5. Server-to-client communication and primitives

Although clients initiate most traffic, servers send progress notifications inside SSE responses, catalog-change notifications such as `notifications/tools/list_changed` when the client should refresh `tools/list`, and modern resource subscriptions through `subscriptions/listen`. For user input or confirmation, the modern specification returns `resultType: "input_required"` with `inputRequests`; the client gathers answers and retries the original request with `inputResponses`.

The three primitives remain controlled by different actors: tools by the model under host policy, resources by the host application or user, and prompts by the user as slash commands.

> [!question]- Think first: How does a modern server request user confirmation or extra input in the middle of a long tool call without a client-initiated callback method?
> **Solution:** It returns `resultType: "input_required"` with `inputRequests`, the client collects the answers from the user, and the client retries the original request with `inputResponses`. The request stays client-initiated and stateless across load-balanced deployments.

## 6. JSON-RPC method cheat sheet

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

*Table 3: Common MCP JSON-RPC methods by direction and message type. Legacy lifecycle methods coexist with the modern stateless discovery method only in dual-era implementations [1][2].*

## 7. Practical application — trace one real exchange

Trace one real exchange with a local `stdio` server and the Inspector CLI.

```bash
# Start a server in one terminal, then inspect tool discovery and an error case.
npx @modelcontextprotocol/inspector --cli python mcp-lab/server.py --method tools/list
npx @modelcontextprotocol/inspector --cli python mcp-lab/server.py \
  --method tools/call --tool-name lookup_error_code --tool-arg error_code=UNKNOWN
```

Inspect the response shape. A valid call returns a `result` with structured content; an unknown code returns `isError: true` inside `result` rather than a JSON-RPC `error`. Now pause your server and restart it while capturing logs: any non-JSON line on `stdout` should be treated as a bug, while startup and diagnostic messages belong on `stderr`.

> [!question]- Think first: Why must a `stdio` server send logs only to `stderr`?
> **Solution:** Because `stdout` carries newline-delimited JSON-RPC messages. Any log line or library print to `stdout` corrupts the stream and causes the client parser to fail and drop the connection. In `stdio` transport the process pipe is the protocol wire, so diagnostic output must use the separate error channel.

Once the exchange shape is verified, the remaining ambiguity is usually which specification revision the two endpoints negotiated.

> [!warning] Technical rigor note — Protocol revision split
> The wire trace in this chapter intentionally documents both the current `2026-07-28` stateless baseline and the legacy `2025-03-26` / `2025-11-25` `initialize` handshake, because deployed clients vary. Use `server/discover`, per-request `_meta`, and request headers for new servers and clients; support `initialize` and `Mcp-Session-Id` only for legacy compatibility or dual-era operation. Newer revisions also deprecate Roots, Sampling, and Logging in favor of explicit parameters, direct provider APIs, and standard observability, so confirm the negotiated revision in MCP Inspector before relying on a method or header.

## Key takeaways

- An MCP exchange has four actors: LLM, host, per-server client, and server; only the MCP client opens connections, and the LLM never sees tokens or executes tools [1][3].
- JSON-RPC 2.0 has three message shapes: request, response correlated by `id`, and one-way notification without `id` [2].
- Remote authentication either sends a static bearer token or runs OAuth 2.1 with `401` discovery at `/.well-known/oauth-protected-resource` (RFC 9728) and audience-bound tokens.
- The `2026-07-28` baseline is stateless: per-request `_meta`, `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, optional `server/discover`, and no `Mcp-Session-Id`.
- Legacy `2025-03-26` / `2025-11-25` clients use `initialize`, `notifications/initialized`, and optional `Mcp-Session-Id`; dual-era hosts must detect the era per request.
- Protocol errors (`error` object) and tool execution errors (`result.isError: true`) are separate channels; only the latter should be fed back to the model for argument correction.
- Streamable HTTP negotiates JSON or request-scoped SSE through `Accept: application/json, text/event-stream`; progress notifications precede the final response event.
- `stdio` framing is one JSON-RPC message per line, so all logs must go to `stderr`.

## Chapter exam

Pass bar: answer **6 of 8** correctly without peeking, then log your result in [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00_Study_Plan]].

### Question 1

Which four actors exist in MCP and which one actually opens the connection to the server?

> [!success]- Show solution
> **Answer:** The LLM, MCP host, MCP client, and MCP server. The MCP client, living inside the host, speaks JSON-RPC to the server; the LLM never opens connections or executes tools itself.
>
> **Why:** Keeping the model out of transport and credential handling preserves isolation and lets the host enforce identity, consent, and policy.

### Question 2

A request carries `io.modelcontextprotocol/clientCapabilities` in `_meta` and no `initialize` was sent. Which protocol era is this, and how does the client learn server capabilities?

> [!success]- Show solution
> **Answer:** This is the `2026-07-28` stateless era. The client may call `server/discover` for supported versions, capabilities, and server identity, or invoke an RPC directly and handle a version error. The legacy `2025-03-26` era instead uses `initialize`, `notifications/initialized`, and optionally `Mcp-Session-Id`.
>
> **Why:** Modern MCP removes connection-level handshake state so each request is independently routable and self-describing.

### Question 3

How should a tool report "invalid date format, use YYYY-MM" so the model can recover?

> [!success]- Show solution
> **Answer:** Return a normal result with `isError: true` and a text content message describing the invalid value and expected format. Do not return a JSON-RPC protocol error unless the tool name or JSON itself is invalid.
>
> **Why:** Domain errors returned as observations let the model fix arguments on the next turn, while protocol errors are handled outside model reasoning.

### Question 4

What does the client send in Streamable HTTP to support both quick JSON responses and long SSE progress streams, and what headers identify the request in the modern era?

> [!success]- Show solution
> **Answer:** `Accept: application/json, text/event-stream` and `Content-Type: application/json`. Modern requests also send `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` for named calls, matching `_meta` in the body.
>
> **Why:** Negotiating the response type lets the server choose direct JSON or request-scoped SSE, while headers let HTTP proxies and servers route and validate without parsing everything.

### Question 5

Why must a `stdio` server send logs only to `stderr`?

> [!success]- Show solution
> **Answer:** Because `stdout` carries newline-delimited JSON-RPC messages. Any log line or library print to `stdout` corrupts the stream and causes the client parser to fail and drop the connection.
>
> **Why:** In `stdio` transport the process pipe is the protocol wire, so diagnostic output must use the separate error channel.

### Question 6

A remote MCP server is called without a token and returns `401 Unauthorized`. Which two discovery documents does the host fetch next, and what must the resulting token's audience be?

> [!success]- Show solution
> **Answer:** The host follows `WWW-Authenticate` to RFC 9728 protected-resource metadata at `/.well-known/oauth-protected-resource`, then discovers the authorization server via RFC 8414 (or OIDC) metadata. The token's audience must be the MCP server itself.
>
> **Why:** Audience binding prevents a token minted for one resource from being replayed at another, and metadata discovery makes OAuth onboarding standard rather than bespoke.

### Question 7

A request notification `{ "jsonrpc": "2.0", "method": "notifications/tools/list_changed" }` arrives with no `id`. Should the client reply with a JSON-RPC response?

> [!success]- Show solution
> **Answer:** No. It is a notification with no `id` and expects no response; the client should simply refresh its tool catalog with a new `tools/list` request when appropriate.
>
> **Why:** JSON-RPC notifications are one-way by definition, and replying without a matching request ID violates the message algebra.

### Question 8

Write the JSON-RPC request and a successful response for `tools/call` of `list_tasks` with argument `view = "Not completed"` using `id` 3.

> [!success]- Show solution
> **Answer:** Request: `{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"list_tasks","arguments":{"view":"Not completed"}}}`. Response: `{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"{\"count\": 5, \"tasks\": []}"}],"isError":false}}`.
>
> **Why:** Both messages share `id` 3, the request names the method and parameters, and the result wraps tool content with an explicit `isError` flag.

## References

[1] Model Context Protocol. *Specification 2026-07-28* (with legacy `2025-03-26` and `2025-11-25` lifecycle references). https://modelcontextprotocol.io/specification — Defines the stateless request baseline, transports, headers, and primitives.

[2] JSON-RPC 2.0 Working Group. *JSON-RPC 2.0 Specification.* https://www.jsonrpc.org/specification — Defines request, response, notification, and error object formats on the MCP wire.

[3] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — Interleaves model reasoning with tool actions and observations, the loop that consumes MCP tool results.

[4] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Models the agent's action space and memory that protocol adapters connect to.

[5] IETF OAuth Working Group. *OAuth 2.1* (draft), plus RFC 9728 and RFC 8414. https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/ — Authorization framework and metadata discovery used by remote MCP servers.

[6] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Companion book covering tool protocols and MCP message flow.

**Next chapter:** The wire trace shows how one tool call executes; move to [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 — Code Mode]] to see what happens when the model writes one program that orchestrates many MCP calls in a sandbox.
