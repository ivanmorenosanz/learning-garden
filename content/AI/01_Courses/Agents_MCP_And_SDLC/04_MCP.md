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
  - "Toolformer: Language Models Can Teach Themselves to Use Tools (Schick et al., 2023)"
  - "Gorilla: Large Language Model Connected with Massive APIs (Patil et al., 2023)"
  - "Cognitive Architectures for Language Agents (Sumers et al., 2023)"
  - "Python MCP SDK — FastMCP and Model Context Protocol Inspector documentation"
  - "Grootendorst & Alammar (2025/2026), An Illustrated Guide to AI Agents, O'Reilly Media"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems|A2A, Skills, and Tool Ecosystems]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]]"
tags:
  - ai
  - ai-engineering
  - agents
  - mcp
  - protocol
  - oauth
  - lab
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 04 — MCP

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Theme: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents#Theme 2 — Persistent memory and the MCP protocol|Theme 2 — Persistent memory and the MCP protocol]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 — Persistent Memory and Repo Maps]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 — MCP Client-Server Wire Protocol]]

> [!abstract] Abstract
> Tool-augmented language models learn to call external APIs from supervision or demonstrations [5][6], but connecting $N$ AI applications to $M$ external systems with bespoke connectors requires $N \times M$ integrations that each reinvent discovery, schemas, authentication, and errors. The Model Context Protocol (MCP) replaces those point-to-point connectors with a JSON-RPC 2.0 host–client–server contract in which a host owns the conversation and policy while each server exposes tools, resources, and prompts and applies backend access control [1][2]. The current `2026-07-28` specification is a stateless baseline with per-request `_meta`, `server/discover`, and OAuth 2.1 authorization with audience-bound tokens, while legacy revisions use an `initialize` handshake and optional `Mcp-Session-Id`. This chapter defines MCP's topology, transports, primitives, and security boundaries, and walks through a minimal FastMCP plus Inspector lab.

**In one sentence:** MCP is an open JSON-RPC 2.0 protocol that turns bespoke AI-to-service connectors into a standard host, client, and server contract exposing tools, resources, prompts, and a clear authorization boundary.

**If you remember only one thing:** MCP standardizes connection, discovery, and authorization — keep the host in charge of consent and policy, the server in charge of backend access control, and never trust server-declared tool hints for security.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] for the complete protocol, authorization flows, and security reference.
- [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 — Persistent Memory and Repo Maps]] for how an MCP memory server exposes retrieval tools.
- Basic Python, JSON, and command-line experience.

> [!info] New to MCP?
> Think of USB-C for AI tools. Before USB-C, every device needed its own cable and every laptop needed a different port; a standard connector lets one laptop port talk to many devices and one device talk to many laptops. MCP is the connector between an AI application and external systems: the host is the laptop, the client is the port controller, and each server is a device exposing its own buttons and screens. Just as a USB hub does not give a device access to other devices, one MCP server cannot see the conversation or other connected servers.

```mermaid
flowchart LR
    H["Host application<br/>LLM loop, user consent, policy"] --> C1["MCP client 1"]
    H --> C2["MCP client 2"]
    C1 <-->|"JSON-RPC over stdio"| S1["Local MCP server"]
    C2 <-->|"JSON-RPC over Streamable HTTP"| S2["Remote MCP server"]
    S1 --> D1[("Files and local tools")]
    S2 --> D2[("APIs and databases")]
```

*Figure 1: MCP host–client–server topology. The host owns the model conversation and policy, instantiates one client per server, and composes capabilities; each server isolates its own backend credentials and data [1][2].*

## 1. Why the protocol exists: N × M becomes N + M

Connecting N AI applications to M external systems with custom connectors requires $N \times M$ integrations, each reinventing schemas, auth, discovery, pagination, and errors. MCP lets a backend team write one server and any compliant host connect, reducing the integration surface to $N + M$.

> [!note] Formal definition — Integration surface reduction
> With $N$ hosts and $M$ capabilities, bespoke connectors require
> $$I_{\text{bespoke}} = N \cdot M$$
> point-to-point integrations, whereas a protocol with one conforming server per capability and one client stack per host requires
> $$I_{\text{MCP}} = N + M$$
> implementations. The ratio $N \cdot M / (N + M)$ grows without bound as either side scales.

- $N$: number of host applications (chat apps, IDEs, agent frameworks).
- $M$: number of backend systems or capabilities.
- $I_{\text{bespoke}}$: connectors needed without a standard protocol.
- $I_{\text{MCP}}$: client stacks plus servers needed with MCP.

**Worked example.** With $N = 5$ hosts and $M = 20$ tools, bespoke integration requires $5 \times 20 = 100$ connectors; MCP requires $5 + 20 = 25$ implementations, a $4\times$ reduction. With $N = 10$ and $M = 100$, $1{,}000$ becomes $110$, roughly $9\times$ less.

RAG and MCP are complementary: RAG retrieves indexed unstructured text, while MCP queries live systems and executes actions [4]. A host owns the LLM conversation, user identity, consent, and policy, and instantiates one client per connected server. Each server exposes tools, resources, and prompts, enforces backend access control, and hides upstream credentials. Servers receive only routed requests and cannot see other servers; the host composes capabilities across them. Full architecture details are in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]].

> [!question]- Think first: Why does MCP reduce N × M custom connectors to N + M, and what does each side implement?
> **Solution:** Each backend team writes one compliant MCP server exposing its tools, resources, and prompts, and each AI host implements one MCP client stack. Any compliant host can then connect to any compliant server; standardizing discovery, message format, authentication, and errors separates capability servers from host applications.

## 2. Transports and the modern stateless baseline

`stdio` spawns a local subprocess and speaks newline-delimited JSON-RPC over `stdin` and `stdout`; logs must go to `stderr` or they corrupt the wire. Streamable HTTP uses one `POST` endpoint with `Accept: application/json, text/event-stream` and request-scoped SSE for progress or long-running responses.

The current `2026-07-28` baseline is stateless: each request carries its protocol version and capabilities in `_meta`, servers implement `server/discover`, and there is no `initialize` handshake or `Mcp-Session-Id`. Legacy behavior such as `initialize` and session IDs belongs to older revisions and dual-era compatibility [1][2].

> [!question]- Think first: Why must a `stdio` server never log with a normal `print()`?
> **Solution:** `stdout` is the JSON-RPC message channel. A stray log line breaks the client's JSON parser and drops the connection. Route logs to `stderr`; the wire-level exchange is traced in [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]].

## 3. Primitives, annotations, and error channels

The three server primitives differ by who chooses to use them:

| Primitive | Controlled by | Main methods | Example |
|---|---|---|---|
| **Tools** | The model under host policy | `tools/list`, `tools/call` | Look up a runbook error code |
| **Resources** | The host application or user | `resources/list`, `resources/read` | Read a URI-addressed schema file |
| **Prompts** | The user | `prompts/list`, `prompts/get` | Expand a slash-command triage prompt |

*Table 1: MCP server primitives by control authority. Tools are model-invoked under host policy, resources are host- or user-selected context, and prompts are user-triggered templates [1].*

Tool annotations such as `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint` inform host approval policy, but they are untrusted hints unless the server is trusted. Tool failures have two channels: JSON-RPC protocol errors for unknown methods or invalid JSON, and `result.isError: true` with an actionable message inside normal context so the model can fix its arguments and retry. Remote servers use OAuth 2.1 with audience-bound tokens and must not pass client tokens through to upstream APIs; anything returning untrusted content can carry indirect prompt injection, so writes need human approval.

**Bad:** A remote MCP server forwards the client's bearer token to the upstream billing API on every tool call.

**Good:** The server validates the audience-bound client token, then calls the billing API with its own least-privilege credential or an on-behalf-of exchange scoped to that user.

> [!question]- Think first: What is the practical difference between a JSON-RPC error and a tool result with `isError: true`?
> **Solution:** A JSON-RPC error means the protocol or transport call failed (unknown method, malformed JSON, crash) and is handled as a technical failure. `isError: true` means the tool executed and returned an actionable domain error that should be shown to the model so it can self-correct and retry. Keeping validation failures in normal context preserves the agent's ability to fix arguments, while protocol errors stay outside the model's reasoning loop.

These two channels fail in different layers, so the host must route them differently before it trusts any result. Similarly, annotations are hints declared by the server, so a malicious server could label a destructive tool as `readOnlyHint: true`; hosts should trust them only from verified first-party servers and enforce actual restrictions on the server side.

## 4. Configuring a host

```json
{
  "mcpServers": {
    "local-filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "./docs"],
      "env": { "NODE_ENV": "production" }
    },
    "remote-analytics-http": {
      "transport": "streamable-http",
      "url": "https://mcp.example.com/analytics/mcp",
      "headers": { "Authorization": "Bearer ${ANALYTICS_MCP_TOKEN}" }
    }
  }
}
```

Keep local servers pinned to reviewed versions and only trust behavioral annotations from first-party or verified servers. For remote deployments, check OAuth 2.1 resource metadata and scope down to the permissions the task needs.

## 5. Practical application — FastMCP and Inspector lab

### Step 1 — Install and create the server

Build and test a minimal MCP server in your working folder.

```bash
pip install "mcp[cli]"
mkdir -p mcp-lab
```

Create `mcp-lab/server.py`:

```python
import sys
import logging
from mcp.server.fastmcp import FastMCP

logging.basicConfig(stream=sys.stderr, level=logging.INFO)
mcp = FastMCP("Operations Runbook Server")

@mcp.resource("runbook://index")
def list_runbooks() -> str:
    """List available operational runbooks."""
    return "1. backup-restore\n2. queue-drain\n3. service-timeout"

@mcp.tool(annotations={"readOnlyHint": True, "idempotentHint": True, "openWorldHint": False})
def lookup_error_code(error_code: str) -> dict:
    """Look up the documented cause and resolution for an error code.

    Args:
        error_code: Exact identifier such as 'ERR-403' or 'EVENT-1069'.
    """
    catalog = {
        "ERR-403": {
            "meaning": "Access denied",
            "check": "Verify the service identity has read permission on the target resource."
        }
    }
    if error_code not in catalog:
        return {"isError": True, "message": f"Unknown error_code '{error_code}'. Try the runbook resource."}
    return catalog[error_code]

@mcp.prompt()
def triage_incident_prompt(service_name: str, error_code: str) -> str:
    """Reusable slash-command prompt for incident triage."""
    return (
        f"Triage the incident on service '{service_name}' with error '{error_code}'. "
        f"First call lookup_error_code('{error_code}'), then summarize verification steps."
    )

if __name__ == "__main__":
    mcp.run()  # stdio by default; pass transport="streamable-http" for HTTP
```

### Step 2 — Inspect the server

Run it in the Inspector UI or headless CLI:

```bash
# Interactive web UI on localhost:6274
npx @modelcontextprotocol/inspector python mcp-lab/server.py

# Headless check against a remote HTTP server
npx @modelcontextprotocol/inspector --cli \
  --transport http \
  --protocol-era modern \
  --server-url https://mcp.example.com/analytics/mcp \
  --method tools/list
```

Verify these observations in the Inspector:

1. **Protocol tab:** modern traffic shows per-request `_meta`, headers such as `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name`, and no `initialize` handshake.
2. **Tools tab:** valid input returns the catalog record; an unknown code returns `isError: true` instead of crashing.
3. **Resources and Prompts tabs:** the index resource reads cleanly and the prompt template expands with arguments.
4. **Logs:** diagnostic lines appear only on `stderr`; no stray output appears on `stdout`.

Delete any stale runs or experimental tokens afterward. If the Inspector cannot connect, check that your only `stdout` output is JSON-RPC and that the server command completes dependency installation.

> [!question]- Think first: What should you verify in MCP Inspector before connecting a new server to an LLM?
> **Solution:** Check the protocol era and absence or presence of handshake as expected, exercise valid and invalid tool inputs to confirm `isError` behavior, read resources and expand prompts, and inspect headers and logs to confirm `stderr` logging and clean `stdout` JSON-RPC. Testing the server directly isolates protocol, schema, and logging defects before the model adds reasoning noise.

Because specification revisions change headers, lifecycle calls, and deprecated primitives, keep the era table beside the lab when debugging a connection.

> [!warning] Technical rigor note — Specification eras and deprecated features
> The modern stateless baseline is MCP specification `2026-07-28`: no mandatory `initialize` handshake, no `Mcp-Session-Id`, per-request `_meta`, and `server/discover`. Older clients and servers may still implement the `2025-03-26` or `2025-11-25` lifecycle, and dual-era compatibility is common in the field. Also note that Roots, Sampling, and Logging are deprecated in `2026-07-28`; prefer explicit tool or resource parameters, direct provider APIs, and `stderr` or OpenTelemetry respectively, and check the current specification before building a server or host integration.

## Key takeaways

- MCP reduces $N \times M$ bespoke connectors to $N + M$ conforming implementations and complements RAG by exposing live systems and actions [1][4].
- A host owns the LLM loop, identity, consent, and policy; one client per server speaks JSON-RPC; servers isolate their own backend access and cannot see other servers.
- `stdio` uses newline-delimited JSON-RPC on stdin/stdout with logs strictly on stderr; Streamable HTTP uses `POST` with JSON or request-scoped SSE.
- The modern `2026-07-28` baseline is stateless (`_meta`, `server/discover`, no session ID); legacy revisions use `initialize` and `notifications/initialized`.
- Tools are model-invoked under host policy, resources are host/user-selected, and prompts are user-invoked templates.
- Annotations are untrusted server hints; real security lives in server-side enforcement, OAuth 2.1 audience-bound tokens, and host approval gates.
- Domain failures return `result.isError: true` so the model can correct its arguments; protocol failures return JSON-RPC `error` objects.
- Always exercise a new server in MCP Inspector before exposing it to a model.

## Chapter exam

Pass bar: answer **6 of 8** correctly without peeking, then log your result in [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00_Study_Plan]].

### Question 1

A company has 8 AI hosts and 30 internal systems. How many bespoke connectors would MCP replace, and what is the new implementation count?

> [!success]- Show solution
> **Answer:** Bespoke connectors: $8 \times 30 = 240$. With MCP: $8 + 30 = 38$ implementations. The reduction is about $6.3\times$.
>
> **Why:** Each host implements one client stack and each system implements one server, converting a product into a sum.

### Question 2

A JSON-RPC call to `tools/call` with a syntactically valid tool name returns an `error` object with code `-32602`, while a call with an invalid date string returns `result.isError: true`. Which one should the agent loop feed back to the model for self-correction?

> [!success]- Show solution
> **Answer:** The `result.isError: true` response is a domain validation failure that should be returned to the model as an observation so it can fix the date format and retry. The `-32602` protocol error indicates invalid params or an unknown tool at the protocol layer and is handled as a technical failure.
>
> **Why:** MCP separates protocol failures from tool execution failures so recoverable business errors stay inside the model's reasoning loop.

### Question 3

Why must a remote MCP server not forward the client's access token to an upstream API?

> [!success]- Show solution
> **Answer:** The token audience is bound to the MCP server. Forwarding it lets a malicious or buggy client exploit upstream access and creates a confused-deputy vulnerability. The server validates the client token and uses its own least-privilege credentials or an on-behalf-of exchange upstream.
>
> **Why:** Audience binding and separate upstream credentials keep authorization boundaries intact per layer.

### Question 4

Which MCP primitive is user-controlled, and which is model-controlled under host policy?

> [!success]- Show solution
> **Answer:** Prompts are user-controlled as slash-command templates; tools are model-controlled under host policy; resources are selected by the host application or user.
>
> **Why:** The three primitives split control authority so a host can govern model-initiated actions while giving users explicit, reusable workflows.

### Question 5

A new colleague adds `print("server started")` to a stdio FastMCP server and the host disconnects immediately after startup. Explain the failure and the fix.

> [!success]- Show solution
> **Answer:** `stdout` is the JSON-RPC wire, so the plain text line breaks the client's JSON parser. Log via `logging.basicConfig(stream=sys.stderr, ...)` or write only to `stderr`.
>
> **Why:** In stdio transport the process pipe is the protocol channel; diagnostic output must use the separate error stream.

### Question 6

Why are `readOnlyHint` and `destructiveHint` annotations insufficient for host approval policy?

> [!success]- Show solution
> **Answer:** They are server-declared hints, so a malicious or buggy server can mislabel a destructive tool as read-only. Hosts should trust them only from verified servers and rely on server-side enforcement, allowlists, and approval gates.
>
> **Why:** Metadata controlled by the callee cannot be the security control; the boundary must be enforced where the action happens.

### Question 7

You connect a legacy client that sends `initialize` and expects `Mcp-Session-Id` to a modern stateless server. What behavior do you expect, and how should a dual-era server handle it?

> [!success]- Show solution
> **Answer:** The modern `2026-07-28` server serves requests carrying per-request `_meta` statelessly with no session ID. A dual-era server detects the legacy `initialize` request and selects legacy semantics for that client, while modern requests stay stateless.
>
> **Why:** The protocol era is selected per request so old and new clients can coexist without mixing session assumptions.

### Question 8

What four observations should you confirm in MCP Inspector before connecting a server to an LLM?

> [!success]- Show solution
> **Answer:** (1) Protocol era and expected presence or absence of handshake and headers; (2) valid and invalid tool inputs, confirming `isError: true` behavior; (3) resource reads and prompt expansion; (4) clean JSON-RPC on `stdout` with diagnostics only on `stderr`.
>
> **Why:** Direct protocol testing isolates schema, era, and transport defects before model reasoning noise obscures them.

## References

[1] Model Context Protocol. *Specification 2026-07-28* (with legacy `2025-03-26` and `2025-11-25` lifecycle references). https://modelcontextprotocol.io/specification — Defines the host/client/server architecture, transports, primitives, and the stateless request baseline.

[2] JSON-RPC 2.0 Working Group. *JSON-RPC 2.0 Specification.* https://www.jsonrpc.org/specification — Defines request, response, and notification message shapes used on the MCP wire.

[3] IETF OAuth Working Group. *OAuth 2.1* (draft), plus RFC 9728 (OAuth 2.0 Protected Resource Metadata) and RFC 8414 (Authorization Server Metadata). https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/ — Authorization framework and metadata discovery for remote MCP servers.

[4] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — Pairs a generator with a non-parametric retriever; complements live MCP queries.

[5] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* arXiv:2302.04761. https://arxiv.org/abs/2302.04761 — Shows language models learning to call external tools through self-supervised API demonstrations.

[6] Shishir G. Patil, Tianjun Zhang, Xin Wang et al. (2023). *Gorilla: Large Language Model Connected with Massive APIs.* arXiv:2305.15334. https://arxiv.org/abs/2305.15334 — Studies API-calling language models and retrieval over large API catalogs.

[7] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Frames the agent's action space and working memory that MCP tools extend.

[8] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Companion book covering tool learning, MCP, and agent protocols.

**Next chapter:** With the roles and primitives established, trace the actual messages in [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 — MCP Client-Server Wire Protocol]].
