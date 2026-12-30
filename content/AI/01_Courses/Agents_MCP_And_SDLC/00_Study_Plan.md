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
  - "Model Context Protocol Specification 2026-07-28 and 2025-03-26 legacy lifecycle"
  - "Cloudflare, Code Mode documentation and engineering blog posts"
related:
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 Context Engineering]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|04 MCP]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol|05 MCP Client-Server Wire Protocol]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|06 Code Mode]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/08_Multi_Agent_Specialist_Architecture_And_Optimization|08 Multi-Agent Specialist Architecture and Optimization]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - ai-engineering
  - agents
  - mcp
  - code-mode
  - study-plan
  - course
created: 2026-12-24
updated: 2026-12-30
---

# 00 — Agents, MCP, and the Agentic SDLC study plan (8 daily skills)

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Companion: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]]

**In one sentence:** This plan turns you into an engineer who can redesign delivery around agent verification, budget context and token spend, design external memory and repo maps, trace the MCP wire protocol, and choose between direct MCP calls and Code Mode — one small, verifiable skill per day.

**If you remember only one thing:** An agent is only as reliable as the constraints, context, retrieval, and verification harness around it; never trust a tool call or a generated program until you have traced the boundary and the proof.

## How to use this plan

- Do one row of the daily skill ladder per session, in order; each row is one named, verifiable skill tied to a chapter.
- Start with the 10–20 minute try-it-first cold drill, notes and AI closed, and produce its concrete artifact before reading the chapter.
- Read the linked chapter only after your cold-drill attempt; then use one Topic AI tutor prompt for targeted feedback.
- Finish with the Solo pass check with notes and AI closed; tick the tracker and schedule the D+1, D+3, D+7, and D+16 review dates.
- If the Solo pass check fails, repeat the cold drill at the start of the next session before advancing to the next day.

## Setup checklist

- Python 3.11 or newer; verify with `python3 --version`.
- Create and activate a virtual environment in your lab folder: `python3 -m venv .venv && source .venv/bin/activate`.
- Install the MCP SDK and test helpers: `pip install "mcp[cli]" pytest`.
- Node.js 20 or newer with `npx` available for MCP Inspector (`npx @modelcontextprotocol/inspector`).
- SQLite with FTS5 enabled; verify with `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"` and confirm version 3.9 or newer.
- Optional: a JavaScript or TypeScript runtime for running Code Mode sandbox examples locally.
- Optional: one LLM API key with a hard low spend cap (for example $5) for live agent-loop or transcript experiments; never use an unmetered account.
- Create a private lab git repository in your lab folder (`git init`) to version your drills, MCP server, and SQLite memory scripts.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (10–20 min) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Audit an agent workflow with the five pillars and inverted pyramid of constraints | [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC\|01 — Agentic SDLC]] | Pick a recent code change you corrected by hand. Write the misleading snippet the agent copied, one recurring review comment, and where each fix belongs on the inverted pyramid (codebase, static analysis, verification, prose, human review). Then run `rg -n "eslint-disable\|# noqa\|type: ignore\|#\\[allow\\(" .` on a small repo and list every suppression an agent could copy. | You order the five constraint layers from strongest to weakest, define rule ablation, choose formal verification versus tests for two scenarios (billing state machine vs CRUD form), and name the evidence artifact for a backend API change. |
| Day 2 | Budget stateless-turn context and trim the MCP tool-schema tax | [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering\|02 — Context Engineering]] | A 4,000-token file read on turn 2 is resent across 20 more turns; compute its total input tokens. Then compare 27 always-on tools at 5,000 schema tokens per turn against a 6-tool core at 1,000 tokens per turn over 30 turns, and state the saving. | You derive the `k × N × (N − 1) / 2` growth intuition, explain why editing an early message breaks prompt caching, explain lost-in-the-middle, and name what live retrieval preserves that compaction drops. |
| Day 3 | Build an SQLite FTS5 episodic memory and a progressive-disclosure funnel | [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps\|03 — Persistent Memory and Repo Maps]] | Create an `observations` table plus an FTS5 virtual table, insert two observations, and run a `MATCH 'cache AND invalidat*'` query with `bm25()` ordered ascending and `snippet()` bounded to 8 tokens. Then estimate tokens for replaying ten 2,000-token transcripts versus a 10-result search, one timeline, and two fetched records. | You map four memory layers to four questions, explain why `bm25()` returns negative scores, explain progressive disclosure, name the thin-facade repo-map trap, and explain WAL mode and FTS5's lexical limitation. |
| Day 4 | Stand up a minimal FastMCP server and verify primitives in Inspector | [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP\|04 — MCP]] | Write a FastMCP server with one read-only `lookup_error_code` tool, one `runbook://index` resource, and one triage prompt; route logging to `stderr`. Start the Inspector and call the tool with a valid code and an unknown code, predicting the response shape before you run it. | You explain N × M to N + M, distinguish `stdio` and Streamable HTTP logging and auth, distinguish tools/resources/prompts by who controls them, distinguish JSON-RPC errors from `isError: true`, and explain why annotations are not security controls. |
| Day 5 | Trace a full MCP JSON-RPC exchange across both protocol eras | [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol\|05 — MCP Client-Server Wire Protocol]] | By hand, write the JSON-RPC request and successful response for `tools/call` of `list_tasks` with argument `view = "Not completed"`. Then write a protocol `error` for an unknown method and an `isError: true` result for an invalid date format. Label which HTTP headers a modern `2026-07-28` request carries and which are legacy `2025-03-26`. | You name the four actors and who opens sockets, place OAuth 2.1 discovery on `/.well-known/oauth-protected-resource` (RFC 9728), contrast `server/discover` with `initialize` and `Mcp-Session-Id`, explain SSE streaming headers, and explain why `stdio` logs must go to `stderr`. |
| Day 6 | Compute Code Mode savings and model a durable approval replay | [[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode\|06 — Code Mode]] | Compare a 2,594-tool MCP catalog at about 1.17M schema tokens against two core tools at about 1,100 tokens on a 200K window; compute both ratios. Then draw the two-pass approval trace for a read followed by a `requiresApproval` write, marking which calls replay and which execute. | You name both token savings, describe Dynamic Worker isolation (fresh V8 isolate, no filesystem/env/Node, blocked egress, explicit bindings), explain why replay requires sequential calls and `codemode.step()`, and explain why rollback is compensation, not ACID. |
| Day 7 | Choose direct MCP vs Code Mode and design a hybrid architecture | [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP\|07 — Code Mode vs MCP]] | Classify three tasks — a single record lookup, a 30-zone DNS audit, and a destructive cleanup — as direct MCP, Code Mode in a read-only sandbox, or direct MCP with explicit confirmation. For each, state where the approval gate sits, what the model sees after the call, and which audit record proves what ran. | You separate MCP ownership (connection, discovery, auth, transport) from Code Mode ownership (program output, sequencing, sandbox, approvals), explain why server-side Code Mode works with an unmodified client, and explain why Code Mode does not make MCP secure. |
| Day 8 | Design and benchmark a cost-tiered specialist multi-agent swarm | [[AI/01_Courses/Agents_MCP_And_SDLC/08_Multi_Agent_Specialist_Architecture_And_Optimization\|08 — Multi-Agent Specialist Architecture and Optimization]] | Given a 25-turn session with a 4,200-token always-on rule and three recurring workloads (code audit, Markdown draft, CSS audit), compute the token savings of trimming the rule to 1,500 tokens, sketch a `bots.json` routing ladder with pool concurrency caps (`k ≤ 6`, depth `≤ 2`), and compute Amdahl speedup $S(k)$ for $p = 0.8$ and $c(k) = 0.02(k-1)$ at $k = 1, 4, 8, 12$. | You derive both the recurring prompt-tax formula and bounded parallel speedup, name all six optimization patterns (compression, micro-contract, slice/stdout cap, tiered effort + quality floor, fast path, batched I/O + `429` throttle), and explain why routine structured prose stays above `none` reasoning. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for the Agents, MCP, and the Agentic SDLC course. Use only the chapter notes I supply and the specifications and papers they cite (the MCP Specification 2026-07-28, JSON-RPC 2.0, OAuth 2.1, RFC 9728, and the verified papers on ReAct, CoALA, MemGPT, Reflexion, Lost in the Middle, SWE-bench, and multi-agent survey). Ask me which daily skill row I am working on. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly, and cite the note path or specification section that supports each confirmation.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of agent architecture and protocol work. Use only the chapter notes I paste and the specifications and papers they reference. I will paste my attempt — an SDLC audit, token budget, SQLite FTS5 schema, MCP server, JSON-RPC trace, or Code Mode decision. Do not rewrite it and do not produce a corrected version. Point to the single most important mistake, explain why it would cause a wrong token count, broken wire message, protocol-era mismatch, authorization flaw, or unsafe replay, and ask one guiding question. Cite the source note or specification section for the rule. Wait for my revised attempt and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on the Agents, MCP, and the Agentic SDLC course. Use only the course chapter notes and the specifications and papers I name. Ask one question at a time, mixing quick definition checks with hard production scenarios: inverted pyramid and rule ablation, stateless turn token math, prompt-cache breakage, lost-in-the-middle, tool-schema tax, SQLite FTS5 BM25 sign and snippets, progressive disclosure, thin-facade repo maps, MCP host/client/server roles, OAuth 2.1 audience binding, JSON-RPC errors versus tool isError results, modern stateless MCP versus legacy initialize handshake, JSON-RPC message tracing, SSE streaming headers, Code Mode schema and intermediate-result savings, Dynamic Worker isolation, durable approval replay, replay divergence, compensation rollback, and MCP versus Code Mode ownership. Do not reveal the answer until I reply. After each reply, score it, cite the source note, and resurface any missed concept two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one topic from the Agents, MCP, and the Agentic SDLC course — for example the inverted pyramid of constraints, why context is rebuilt every turn, what a repo-map is, how MCP connects a host to a server, the difference between a protocol error and a tool error, or how Code Mode pauses for approval and replays a program. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete example. Do not fill the gap yourself; make me explain it. At the end, list the three weakest points in my explanation with the note path that covers each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the chapter note I paste into 12 review cards using only that note and the specifications and papers it cites. Output four blocks: D+1 with 5 cards on core definitions and mechanisms, D+3 with 4 cards on comparisons or calculations, D+7 with 2 cards on production traps, and D+16 with 1 synthesis card that mixes two themes (for example context engineering with Code Mode, or MCP authorization with durable approvals). Put a one-sentence answer and the source note path on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — Staff Engineer challenging a legacy-JSON-RPC MCP integration and bloated tool catalog**

- Scenario: your MCP host loads 27 tools at 5,000 schema tokens per turn, mixes `2026-07-28` stateless requests with a legacy `initialize` client, and logs to `stdout`.
- Pressure source: architecture review sign-off before a production launch.
- Scoring dimensions: `protocol era`, `token budget`, `transport hygiene`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Staff Engineer reviewing my MCP host integration. The host loads 27 tools every turn, a new server speaks the 2026-07-28 stateless baseline while one legacy client still sends initialize, and one stdio server logs to stdout. Use only the course notes I paste and the specifications they cite, and cite the source for every objection. Challenge my schema token math, protocol-era negotiation and dual-era handling, JSON-RPC message shapes, SSE headers, error channels, OAuth 2.1 audience binding, and stderr logging. Pressure me like a launch blocker: one pointed question at a time, no hints. Score my answer 0-2 on protocol era, token budget, and transport hygiene. End each round with exactly one fix rule I must apply before you approve.
```

**Persona 2 — Security Auditor probing MCP tool exposure and Code Mode side effects**

- Scenario: an agent can call write tools through a generated Code Mode program; tool annotations claim read-only, tokens are broad, and approvals are not wired.
- Pressure source: external security audit with sign-off authority.
- Scoring dimensions: `authorization boundary`, `sandbox capability`, `approval and replay safety`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Security Auditor probing my agent's MCP and Code Mode deployment for authorization and side-effect risks. Tool annotations claim read-only, OAuth tokens are broad, generated code can reach write methods, and the approval flow is optional. Use only the course notes I paste and the specifications they cite, and cite the source for every finding. Pressure me on why annotations are untrusted hints, why audience-bound tokens must not be forwarded upstream, indirect prompt injection through tool results, Dynamic Worker capabilities and blocked egress, requiresApproval replay divergence, compensation versus transaction rollback, and truncation of tool results. Present one attack scenario per turn, no hints. Score me 0-2 on authorization boundary, sandbox capability, and approval and replay safety. End each round with exactly one fix rule for my next attempt.
```

**Persona 3 — Engineering Director challenging vendor ROI and rollout speed**

- Scenario: you are asked to approve a four-phase agentic SDLC rollout, a 405% three-year ROI claim from a vendor study, and a risky jump to broad autonomous coding.
- Pressure source: budget approval and delivery accountability.
- Scoring dimensions: `evidence rigor`, `constraint placement`, `rollout sequencing`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are an Engineering Director reviewing my plan to roll out coding agents across the engineering organization. My proposal cites a vendor-commissioned 405% three-year ROI study, starts with a hundred autonomous agents in month one, and fixes recurring review comments with a longer AGENTS.md. Use only the course notes I paste and the sources they cite, and cite the source for every challenge. Pressure me on which ROI numbers are favorable-case benchmarks, hidden costs such as legacy cleanup, CI/sandbox compute, and verification maintenance, the inverted pyramid of constraints, rule ablation, formal verification scope, evidence artifacts, and why the four-phase rollout starts with a cleanup phase and one verified closed loop. Ask one challenge at a time, no hints. Score me 0-2 on evidence rigor, constraint placement, and rollout sequencing. End each round with exactly one fix rule for my next answer.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ☐ | Day 1 — Agentic SDLC, five pillars, inverted pyramid, rollout phases | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 2 — Context accounting, attention dilution, compaction, schema tax | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 3 — Four memory layers, SQLite FTS5, progressive disclosure, repo maps | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 4 — MCP topology, transports, primitives, OAuth, FastMCP lab | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 5 — JSON-RPC wire trace, protocol eras, SSE, error channels | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 6 — Code Mode token math, sandboxes, durable approvals and replay | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 7 — MCP vs Code Mode ownership, decision tree, hybrid architecture | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 8 — Specialist routing, prompt tax, Amdahl speedup, 6 optimization patterns | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |

The Solo pass column is the one that counts; Confidence is a self-report only.

**Public-safety reminder:** keep tracker entries and learner notes public-safe — record only skills, dates, and results; never employer, client, internal project, hostname, ticket, or local filesystem path details.

## Next step

Open [[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|01 — Agentic SDLC]] and start Day 1.
