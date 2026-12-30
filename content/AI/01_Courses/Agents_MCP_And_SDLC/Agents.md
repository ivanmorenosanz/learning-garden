---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Grootendorst & Alammar (2025/2026), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8"
  - "Yao et al. (2022), ReAct: Synergizing Reasoning and Acting in Language Models, arXiv:2210.03629"
  - "Sumers et al. (2023), Cognitive Architectures for Language Agents, arXiv:2309.02427"
  - "Packer et al. (2023), MemGPT: Towards LLMs as Operating Systems, arXiv:2310.08560"
  - "Shinn et al. (2023), Reflexion: Language Agents with Verbal Reinforcement Learning, arXiv:2303.11366"
  - "Liu et al. (2023), Lost in the Middle: How Language Models Use Long Contexts, arXiv:2307.03172"
  - "Jimenez et al. (2023), SWE-bench: Can Language Models Resolve Real-World GitHub Issues?, arXiv:2310.06770"
  - "Guo et al. (2024), Large Language Model based Multi-Agents: A Survey of Progress and Challenges, arXiv:2402.01680"
  - "Chen, Zaharia & Zou (2023/TMLR), FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance, arXiv:2305.05176"
  - "Ong et al. (2025/ICLR), RouteLLM: Learning to Route LLMs with Preference Data, arXiv:2406.18665"
  - "Hong et al. (2024/ICLR), MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework, arXiv:2308.00352"
  - "Wu et al. (2024), AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation, arXiv:2308.08155"
  - "Amdahl (1967/AFIPS), Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities"
  - "Anthropic Engineering, Building Effective Agents and Effective Context Engineering for AI Agents"
  - "Model Context Protocol Specification 2026-07-28 and 2025-03-26 legacy lifecycle"
  - "Cloudflare, Code Mode documentation and engineering blog posts"
  - "SQLite FTS5, Aider repo-map, and Engram documentation"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 Context Engineering]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Wire Protocol]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/08_Multi_Agent_Specialist_Architecture_And_Optimization|08 Multi-Agent Specialist Architecture and Optimization]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]]"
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
updated: 2026-12-30
---

# Agents, MCP, and the Agentic SDLC

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Reference layer: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]]

> [!abstract] Abstract
> Coding agents shift the scarce engineering resource from writing code to verifying it, so retrofitting autonomous agents onto a human pull-request process caps throughput at human review speed; the agent-native software lifecycle instead moves judgment into constraints, verification harnesses, and closed feedback loops, a shift quantified on real GitHub issues by SWE-bench [7]. Reliable agent behavior depends equally on what enters the finite context window: because models are stateless across turns, early tool outputs are re-billed every turn and long prompts degrade position-sensitively [5], while external memory and structured repo maps restore exact recall without stuffing the window [3][4]. Tool-using agents reach live systems through the Model Context Protocol, a JSON-RPC 2.0 contract with tools, resources, prompts, and OAuth 2.1 authorization, and increasingly through Code Mode, where the model writes a typed program that executes in a sandbox and returns only its final result [1][2]. This eight-chapter course connects that protocol and execution layer to the agent loops, verification evidence, multi-agent routing, and cost controls needed to operate tool-using agents in production.

**In one sentence:** This eight-chapter course walks from agent-native software delivery through context budgeting, persistent memory, the MCP wire protocol, Code Mode, and multi-agent specialist optimization, so you can design and operate tool-using agents whose cost, context, and verification stay under control.

**If you remember only one thing:** An agent is a model inside a constrained loop — its reliability comes from the environment, verification harness, and retrieval architecture you build around it, not from the model alone.

## Start here

- [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan (8-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, solo pass checks, AI tutor prompts, and spaced-review tracker.
- [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 — Agentic SDLC]] — if you own or review engineering delivery, begin with the five-pillar lifecycle.
- [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 — MCP]] and [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 — MCP Client-Server Wire Protocol]] — jump here if you are integrating a tool server.
- [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 — Code Mode vs MCP]] — the decision guide once you understand both patterns.
- [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]] — the visual companion course covering agent memory, tool learning, and multi-agent architectures [1].
- Return to the master map at [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] for the other courses, labs, and cheat sheets.

## The 60-second mental model

An LLM agent is a stateless model placed inside a loop that can observe, reason, act with tools, and receive feedback [1][2]. The loop determines reliability: the surrounding software lifecycle decides what counts as verified work [7], the context budget decides what the model can attend to each turn [5], the external memory stack supplies exact slices on demand [3][4], MCP standardizes how the agent reaches live tools and data, and Code Mode turns multi-step tool orchestration into one sandboxed program when the catalog or workflow is large.

```mermaid
flowchart TB
    SDLC["01 Agentic SDLC<br/>constraints and verification"] --> LOOP["Runtime loop<br/>ReAct and CoALA"]
    LOOP --> CTX["02 Context Engineering<br/>tokens and attention"]
    CTX --> MEM["03 Persistent Memory and Repo Maps<br/>FTS5, AST map, graph"]
    LOOP --> PROTO["04-05 MCP and Wire Protocol<br/>JSON-RPC and OAuth 2.1"]
    PROTO --> EXEC["06-07 Code Mode and Decision Guide<br/>sandboxed tool programs"]
    EXEC --> MULTI["08 Specialist Multi-Agent Swarm<br/>routing, caps, and benchmarks"]
    MEM --> LOOP
    MULTI --> VERIFY["Verification and evidence"]
    VERIFY --> SDLC
```

*Figure 1: The architecture of the Agentic SDLC course. Delivery constraints (Ch. 1) shape the agent loop, which is fed by context budgeting (Ch. 2) and external memory (Ch. 3), connected to live tools through MCP (Ch. 4–5), scaled with Code Mode (Ch. 6–7), and orchestrated across cost-tiered specialists (Ch. 8) before verification evidence closes the loop back to the lifecycle [2][3][7].*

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
- No prior MCP or sandbox experience is required; chapters 4 and 5 build the protocol from first principles.

## Theme 1 — Agent-native delivery and context engineering

*How verification and context budgeting govern whether an agent loop produces trustworthy work at sustainable cost.*

| # | Chapter | Focus | Canonical atom |
|---:|---|---|---|
| 1 | [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC\|01 Agentic SDLC]] | Reinventing the software lifecycle around coding agents, verification harnesses, formal methods, and rollout economics | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification\|Agentic SDLC and Verification]] |
| 2 | [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering\|02 Context Engineering]] | Stateless turn accounting, attention dilution, compaction limits, tool-schema tax, and retrieval selection | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] |

*Table 1: Chapters in Theme 1 — agent-native delivery and context engineering.*

## Theme 2 — Persistent memory and the MCP protocol

*How agents recall exact facts across sessions and connect to live systems through a standardized protocol.*

| # | Chapter | Focus | Canonical atom |
|---:|---|---|---|
| 3 | [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps\|03 Persistent Memory and Repo Maps]] | The four-layer external brain, SQLite FTS5 memory, AST repo-maps, and wikilink graph queries | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] |
| 4 | [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP\|04 MCP]] | Host, client, server topology, transports, primitives, OAuth 2.1, and a FastMCP plus Inspector lab | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] |
| 5 | [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol\|05 MCP Client-Server Wire Protocol]] | Step-by-step JSON-RPC message tracing, error channels, SSE, and handshake versus stateless eras | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] |

*Table 2: Chapters in Theme 2 — persistent memory and the MCP protocol.*

## Theme 3 — Code Mode and tool-use architecture

*When to replace many direct tool calls with one sandboxed program, and how MCP and Code Mode compose.*

| # | Chapter | Focus | Canonical atom |
|---:|---|---|---|
| 6 | [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode\|06 Code Mode]] | Code-as-plan, token math, Dynamic Worker sandboxes, and the durable runtime with approvals and replay | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] |
| 7 | [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP\|07 Code Mode vs MCP]] | Layer ownership, decision tree, cost trade-offs, composition patterns, and hybrid architecture | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] · [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] |

*Table 3: Chapters in Theme 3 — Code Mode and tool-use architecture.*

## Theme 4 — Multi-agent orchestration and economics

*How to scale beyond one agent using cost-tiered specialist routing, context hygiene, bounded parallelism, and empirical benchmarks.*

| # | Chapter | Focus | Canonical atom |
|---:|---|---|---|
| 8 | [[AI/01_Courses/Agents_MCP_And_SDLC/08_Multi_Agent_Specialist_Architecture_And_Optimization\|08 Multi-Agent Specialist Architecture and Optimization]] | Lean orchestrator, heterogeneous specialist pools, routing math, bounded Amdahl speedup, 6 empirical optimization patterns, and stack-agnostic blueprint | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] · [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] |

*Table 4: Chapters in Theme 4 — multi-agent orchestration and economics.*

## Canonical atoms referenced by this course

The course chapters are guided narratives; the single source of truth for deep mechanics lives in the canonical atomic concepts.

| Atomic concept | Role in this course |
|---|---|
| [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] | Full context budgeting, prompt caching, and token economics reference for chapter 2. |
| [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] | Runtime loop, workflow taxonomy, and tool interface design assumed throughout the course. |
| [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] | Complete memory stack, graph schemas, and index maintenance reference for chapter 3. |
| [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] | Full protocol, transports, authorization, and security reference for chapters 4 and 5. |
| [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, Skills, and Tool Ecosystems]] | Adjacent tool ecosystems: function calling, Agent-to-Agent, skills, and telemetry. |
| [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] | Full Code Mode mechanics, sandbox security, and runtime reference for chapters 6 and 7. |
| [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] | Reliability, coordination, and control limits when scaling beyond one agent [8]. |
| [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification\|Agentic SDLC and Verification]] | Complete five-pillar framework, formal verification catalog, and ROI analysis for chapter 1. |

*Table 5: Canonical atomic concepts and their role in the course.*

## How this course connects to the rest of Learning/AI

- **Agent foundations:** [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]] builds the visual intuition for agent modules, memory, tool learning, and protocols before this course goes operational [1].
- **Prompting and retrieval:** [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]] underpins the lexical-plus-semantic search layer in chapter 3.
- **Evaluation:** [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]] extends the verification harnesses of chapter 1 into production release gates.
- **Production governance:** [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]] covers the human-approval and threat-modeling layer around MCP and Code Mode side effects.

## References

[1] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Visual treatment of agent memory, tool usage, protocols, and multi-agent architectures; the companion course for this track.

[2] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Frames language agents as decision-making modules with working memory, episodic memory, and action spaces.

[3] Charles Packer, Sarah Wooders, Kevin Lin et al. (2023). *MemGPT: Towards LLMs as Operating Systems.* arXiv:2310.08560. https://arxiv.org/abs/2310.08560 — Treats the finite context window as main memory paged against external storage.

[4] Wanjun Zhong, Lianghong Guo, Qiqi Gao et al. (2023). *MemoryBank: Enhancing Large Language Models with Long-Term Memory.* arXiv:2305.10250. https://arxiv.org/abs/2305.10250 — Long-term memory store with forgetting and reinforcement for LLM agents.

[5] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Shows position-sensitive recall degradation in long prompts.

[6] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — Interleaves reasoning traces and tool actions in the agent loop.

[7] Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?.* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — Evaluates coding agents on real repository issues with executable tests as verification.

[8] Taicheng Guo, Xiuying Chen, Yaqi Wang et al. (2024). *Large Language Model based Multi-Agents: A Survey of Progress and Challenges.* arXiv:2402.01680. https://arxiv.org/abs/2402.01680 — Surveys multi-agent coordination, roles, and failure modes.

**Next chapter:** Start with [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]] for the 8-day ladder, then open [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 — Agentic SDLC]].
