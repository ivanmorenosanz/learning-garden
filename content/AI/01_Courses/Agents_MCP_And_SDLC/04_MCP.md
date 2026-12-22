---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Model Context Protocol — Introduction documentation"
  - "Model Context Protocol Specification 2026-07-28"
  - "Model Context Protocol Inspector — Protocol eras documentation"
  - "Python MCP SDK — FastMCP"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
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
updated: 2026-12-22
---

# 04 MCP

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]]

**In one sentence:** MCP is an open JSON-RPC 2.0 protocol that turns bespoke AI-to-service connectors into a standard host, client, and server contract exposing tools, resources, prompts, and a clear authorization boundary.

## Chapter objective

By the end of this chapter you will be able to:

- Explain MCP's host, client, and server roles and why servers cannot see the conversation or each other.
- Choose between `stdio` and Streamable HTTP and identify the authorization and security controls for each.
- Distinguish tools, resources, and prompts by who controls their use, and interpret tool annotations and error channels.
- Build a minimal FastMCP server and verify its tools, resources, prompts, and protocol traffic with MCP Inspector before connecting a model.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] for the complete protocol, authorization flows, and security reference.
- [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]] for how an MCP memory server exposes retrieval tools.
- Basic Python, JSON, and command-line experience.

## Guided walkthrough

### Why the protocol exists: N × M becomes N + M

Connecting N AI applications to M external systems with custom connectors requires N × M integrations, each reinventing schemas, auth, discovery, pagination, and errors. MCP lets a backend team write one server and any compliant host connect, reducing the integration surface to N + M. RAG and MCP are complementary: RAG retrieves indexed unstructured text, while MCP queries live systems and executes actions.

```mermaid
flowchart LR
    H["Host application"] --> C1["MCP client 1"]
    H --> C2["MCP client 2"]
    C1 <-->|"JSON-RPC over stdio"| S1["Local MCP server"]
    C2 <-->|"JSON-RPC over Streamable HTTP"| S2["Remote MCP server"]
    S1 --> D1[("Files and local tools")]
    S2 --> D2[("APIs and databases")]
```

A host owns the LLM conversation, user identity, consent, and policy, and instantiates one client per connected server. Each server exposes tools, resources, and prompts, enforces backend access control, and hides upstream credentials. Servers receive only routed requests and cannot see other servers; the host composes capabilities across them. Full architecture details are in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]].

### Transports and the modern stateless baseline

`stdio` spawns a local subprocess and speaks newline-delimited JSON-RPC over `stdin` and `stdout`; logs must go to `stderr` or they corrupt the wire. Streamable HTTP uses one `POST` endpoint with `Accept: application/json, text/event-stream` and request-scoped SSE for progress or long-running responses.

The current `2026-07-28` baseline is stateless: each request carries its protocol version and capabilities in `_meta`, servers implement `server/discover`, and there is no `initialize` handshake or `Mcp-Session-Id`. Legacy behavior such as `initialize` and session IDs belongs to older revisions and dual-era compatibility.

> [!question]- Think first: Why must a `stdio` server never log with a normal `print()`?
> `stdout` is the JSON-RPC message channel. A stray log line breaks the client's JSON parser and drops the connection. Route logs to `stderr`; the wire-level exchange is traced in [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]].

### Primitives, annotations, and error channels

The three server primitives differ by who chooses to use them:

| Primitive | Controlled by | Main methods | Example |
|---|---|---|---|
| **Tools** | The model under host policy | `tools/list`, `tools/call` | Look up a runbook error code |
| **Resources** | The host application or user | `resources/list`, `resources/read` | Read a URI-addressed schema file |
| **Prompts** | The user | `prompts/list`, `prompts/get` | Expand a slash-command triage prompt |

Tool annotations such as `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint` inform host approval policy, but they are untrusted hints unless the server is trusted. Tool failures have two channels: JSON-RPC protocol errors for unknown methods or invalid JSON, and `result.isError: true` with an actionable message inside normal context so the model can fix its arguments and retry. Remote servers use OAuth 2.1 with audience-bound tokens and must not pass client tokens through to upstream APIs; anything returning untrusted content can carry indirect prompt injection, so writes need human approval.

### Configuring a host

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

## Practical application

### FastMCP and Inspector lab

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

## Active recall

**Question 1:** Why does MCP reduce N × M custom connectors to N + M, and what does each side implement?

> [!info]- Solution
> **Answer:** Each backend team writes one compliant MCP server exposing its tools, resources, and prompts, and each AI host implements one MCP client stack. Any compliant host can then connect to any compliant server.
>
> **Why:** Standardizing discovery, message format, authentication, and errors separates capability servers from host applications.

**Question 2:** What is the practical difference between a JSON-RPC error and a tool result with `isError: true`?

> [!info]- Solution
> **Answer:** A JSON-RPC error means the protocol or transport call failed (unknown method, malformed JSON, crash) and is handled as a technical failure. `isError: true` means the tool executed and returned an actionable domain error that should be shown to the model so it can self-correct and retry.
>
> **Why:** Keeping validation failures in normal context preserves the agent's ability to fix arguments, while protocol errors stay outside the model's reasoning loop.

**Question 3:** Why must a remote MCP server not forward the client's access token to an upstream API?

> [!info]- Solution
> **Answer:** The token audience is bound to the MCP server. Forwarding it lets a malicious or buggy client exploit upstream access and creates a confused-deputy vulnerability. The server validates the client token and uses its own least-privilege credentials or an on-behalf-of exchange upstream.
>
> **Why:** Audience binding and separate upstream credentials keep authorization boundaries intact per layer.

**Question 4:** Why are tool annotations insufficient for security decisions?

> [!info]- Solution
> **Answer:** Annotations are hints declared by the server; a malicious server could label a destructive tool as `readOnlyHint: true`. Hosts should trust them only from verified first-party servers and enforce actual restrictions on the server side.
>
> **Why:** The server controls its own metadata, so real safety comes from server-side enforcement, reviewed allowlists, and host approval gates.

**Question 5:** What should you verify in MCP Inspector before connecting a new server to an LLM?

> [!info]- Solution
> **Answer:** Check the protocol era and absence or presence of handshake as expected, exercise valid and invalid tool inputs to confirm `isError` behavior, read resources and expand prompts, and inspect headers and logs to confirm `stderr` logging and clean `stdout` JSON-RPC.
>
> **Why:** Testing the server directly isolates protocol, schema, and logging defects before the model adds reasoning noise.

## Further investigation

- Canonical deep dive: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]].
- Wire-level trace of every request: [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]].
- Tool ecosystem breadth: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems|A2A, Skills, and Tool Ecosystems]] and [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]].

## Technical rigor note

> [!warning] Technical rigor note — Specification eras and deprecated features
> The modern stateless baseline is MCP specification `2026-07-28`: no mandatory `initialize` handshake, no `Mcp-Session-Id`, per-request `_meta`, and `server/discover`. Older clients and servers may still implement the `2025-03-26` or `2025-11-25` lifecycle, and dual-era compatibility is common in the field. Also note that Roots, Sampling, and Logging are deprecated in `2026-07-28`; prefer explicit tool or resource parameters, direct provider APIs, and `stderr` or OpenTelemetry respectively, and check the current specification before building a server or host integration.
