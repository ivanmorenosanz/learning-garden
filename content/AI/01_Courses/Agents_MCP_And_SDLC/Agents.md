---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Anthropic — Building Effective Agents"
  - "Anthropic Engineering — Effective Context Engineering for AI Agents"
  - "Grok Build News — Reinventing the SDLC around superintelligence (14 Dec 2026)"
  - "Model Context Protocol Specification 2026-07-28 and 2025-03-26 legacy lifecycle"
  - "Cloudflare — Code Mode documentation and engineering blog posts"
  - "SQLite FTS5, Aider repo-map, and Engram documentation"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 Context Engineering]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Wire Protocol]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems|A2A, Skills, and Tool Ecosystems]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|Multi-Agent Systems and Autonomy]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]]"
tags:
  - ai
  - ai-engineering
  - agents
  - mcp
  - code-mode
  - context-engineering
  - sdlc
  - course
created: 2026-12-22
updated: 2026-12-22
---

# Agents, MCP, and the Agentic SDLC

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Reference layer: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]]

**In one sentence:** This seven-chapter course walks from agent-native software delivery through context budgeting, persistent memory, the MCP wire protocol, and Code Mode, so you can design and operate tool-using agents whose cost, context, and verification stay under control.

## Course objective

By the end of this course you will be able to:

- Redesign a software workflow around agent verification, evidence artifacts, and the inverted pyramid of constraints instead of line-by-line review.
- Budget context windows and token spend across turns, tool schemas, retrieval, and compaction.
- Design a four-layer external memory stack with SQLite FTS5, AST repo-maps, and wikilink graphs.
- Trace an MCP client-server exchange at the JSON-RPC 2.0 level and configure a minimal server for testing.
- Choose between direct MCP tool calls and Code Mode, and describe the sandbox and durable approval model behind generated code.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and the Agent-Computer Interface]] for the runtime loop, workflows versus agents, and ACI design.
- Basic familiarity with JSON, HTTP, TypeScript or Python, and command-line tooling.
- No prior MCP or sandbox experience is required; chapter 4 and chapter 5 build the protocol from first principles.

## Course map

Read the chapters in order. Each chapter is a short narrative walkthrough linked to its canonical atomic concept, which holds the complete deep dive.

| # | Chapter | Focus | Canonical atom |
|---:|---|---|---|
| 1 | [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC\|Agentic SDLC]] | Reinventing the software lifecycle around coding agents, verification harnesses, formal methods, and rollout economics | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification\|Agentic SDLC and Verification]] (#22) |
| 2 | [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering\|Context Engineering]] | Stateless turn accounting, attention dilution, compaction limits, tool-schema tax, and retrieval selection | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] (#15) |
| 3 | [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps\|Persistent Memory and Repo Maps]] | The four-layer external brain, SQLite FTS5 memory, AST repo-maps, and wikilink graph queries | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] (#17) |
| 4 | [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP\|MCP]] | Host, client, server topology, transports, primitives, OAuth 2.1, and a FastMCP plus Inspector lab | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] (#18) |
| 5 | [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol\|MCP Client-Server Wire Protocol]] | Step-by-step JSON-RPC message tracing, error channels, SSE, and handshake versus stateless eras | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] (#18) |
| 6 | [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode\|Code Mode]] | Code-as-plan, token math, Dynamic Worker sandboxes, and the durable runtime with approvals and replay | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] (#20) |
| 7 | [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP\|Code Mode vs MCP]] | Layer ownership, decision tree, cost trade-offs, composition patterns, and hybrid architecture | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] (#20) · [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] (#18) |

## Canonical atoms referenced by this course

The course chapters are guided narratives; the single source of truth for deep mechanics lives in atoms #15 through #22.

| # | Atomic concept | Role in this course |
|---:|---|---|
| 15 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] | Full context budgeting, prompt caching, and token economics reference for chapter 2. |
| 16 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] | Runtime loop, workflow taxonomy, and tool interface design assumed throughout the course. |
| 17 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] | Complete memory stack, graph schemas, and index maintenance reference for chapter 3. |
| 18 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] | Full protocol, transports, authorization, and security reference for chapters 4 and 5. |
| 19 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, Skills, and Tool Ecosystems]] | Adjacent tool ecosystems: function calling, Agent-to-Agent, skills, and telemetry. |
| 20 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] | Full Code Mode mechanics, sandbox security, and runtime reference for chapters 6 and 7. |
| 21 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] | Reliability, coordination, and control limits when scaling beyond one agent. |
| 22 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification\|Agentic SDLC and Verification]] | Complete five-pillar framework, formal verification catalog, and ROI analysis for chapter 1. |

## System view

```mermaid
flowchart TB
    SDLC["01 Agentic SDLC<br/>constraints and verification"] --> LOOP["Runtime loop<br/>Atom #16"]
    LOOP --> CTX["02 Context Engineering<br/>Atoms #15"]
    CTX --> MEM["03 Persistent Memory and Repo Maps<br/>Atoms #17"]
    LOOP --> PROTO["04-05 MCP and Wire Protocol<br/>Atoms #18-19"]
    PROTO --> EXEC["06-07 Code Mode and Decision Guide<br/>Atoms #20-21"]
    MEM --> LOOP
    EXEC --> VERIFY["Verification and evidence<br/>Atom #22"]
    VERIFY --> SDLC
```

## Course entry points

- Start with [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 Agentic SDLC]] if you own or review engineering delivery.
- Jump to [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]] and [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]] if you are integrating a tool server.
- Use [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]] as a decision guide once you understand both patterns.
- Return to the master map at [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] for the other five courses, labs, and cheat sheets.

## Sources

- Anthropic — Building Effective Agents.
- Anthropic Engineering — Effective Context Engineering for AI Agents.
- Grok Build News — Reinventing the SDLC around superintelligence (14 Dec 2026).
- Model Context Protocol Specification 2026-07-28, plus the 2025-03-26 and 2025-11-25 legacy lifecycle references.
- Cloudflare — Code Mode engineering blog posts and Agents documentation.
- SQLite FTS5, Aider repo-map, and Engram documentation.
