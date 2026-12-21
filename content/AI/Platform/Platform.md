---
tags: [ai, platform, llm-api, prompts, oauth, caching, routing, observability, learning]
created: 2026-10-30
updated: 2026-12-21
source:
  - https://platform.openai.com/docs/api-reference/chat
  - https://docs.anthropic.com/en/api/messages
  - https://learn.microsoft.com/en-us/azure/ai-services/openai/
  - https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization
  - https://genai.owasp.org/llm-top-10/
---

# AI Platform Engineering — The 8-Step Chatbot Checklist

> Up: [[AI/AI|AI index]]

This branch covers the **platform layer** of an LLM application: calling the model API, designing the system prompt, authenticating users and enforcing roles, caching and routing to control cost/latency, guardrails, and observability.

It exists because the vault's other AI branches answer *"how does the model get knowledge?"* ([[AI/RAG/RAG|RAG]]) and *"how does it act?"* ([[AI/Agents/Agents|Agents]] / [[AI/Agents/MCP|MCP]]), but not *"how is the application around it built and operated?"*

---

## The Checklist This Branch Answers

The infographic checklist (*"todo en verde"*) lists eight steps and groups them into four outcomes:

| # | Step (original) | English | Primary outcome badge | Where it is documented |
|---|---|---|---|---|
| 1 | ChatGPT vía API | Call the LLM API | **Controlado** | [[AI/Platform/01_LLM_API_And_Model_Selection\|01 — LLM API & model selection]] |
| 2 | Prompt de sistema | System prompt | **Controlado** | [[AI/Platform/02_System_Prompt_Architecture\|02 — System prompt architecture]] |
| 3 | RAG | Retrieval-Augmented Generation | **Controlado** | [[AI/RAG/RAG\|RAG track 01–06]] |
| 4 | Servidor MCP | MCP server | **Barato** | [[AI/Agents/MCP\|MCP]] |
| 5 | Roles + OAuth | Roles & OAuth | **Seguro** | [[AI/Platform/03_Identity_Roles_And_OAuth\|03 — Identity, roles & OAuth]] |
| 6 | Barreras | Guardrails / barriers | **Seguro** | [[AI/Platform/05_Guardrails_And_Safety\|05 — Guardrails & safety]] (+ [[AI/RAG/05_RAG_Evaluation_And_Security\|RAG 05]]) |
| 7 | Caché + enrutador | Cache + router | **Barato / Fiable** | [[AI/Platform/04_Caching_And_Routing\|04 — Caching & routing]] |
| 8 | Observabilidad | Observability | **Fiable** | [[AI/Platform/06_Observability_And_Continual_Improvement\|06 — Observability & continual improvement]] |

**How to read the badges:** *Controlado* = you control what the model knows and how it answers (steps 1–3). *Barato* = you control token spend and model choice (curated MCP tools + caching/router). *Seguro* = identity and guardrails stop data leaks and abuse (steps 5–6). *Fiable* = fallbacks and measurement keep answers consistent and diagnosable (steps 7–8).

---

## The Full Stack in One Diagram

```mermaid
flowchart TB
    U[User + SSO Token] --> GW[API Gateway<br/>TLS · rate limit · token validation]
    GW --> AUTH[Roles & OAuth<br/>JWT -> roles/scopes -> variant scope]
    AUTH --> ROUTER{8. Router<br/>intent + complexity + budget}
    ROUTER -->|FAQ / simple| FAST[Fast/cheap model]
    ROUTER -->|grounded / complex| FRONTIER[Frontier model]
    ROUTER -.->|cache hit| CACHE[(7. Exact + Semantic Cache<br/>scoped by user/ACL)]
    FAST & FRONTIER --> LOOP[Agent / Orchestrator Loop]
    LOOP <-->|3. RAG| VDB[(Hybrid Index + ACL filter)]
    LOOP <-->|4. MCP| TOOLS[Live systems<br/>SQL · Jira · Splunk]
    LOOP --> GUARD[6. Guardrails<br/>input · output · action]
    GUARD --> OUT[Answer + citations]
    OUT --> OBS[8. Observability<br/>traces · metrics · evals · feedback]
    OBS -.->|improve prompt / docs / tools| LOOP
    P[2. System Prompt + 1. Model API] --> LOOP
```

---

## Learning Path in This Branch

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[AI/Platform/01_LLM_API_And_Model_Selection\|01 — LLM API & model selection]] | 20 min | Read and write Chat Completions / Messages requests, control temperature and output format, stream responses, handle 429/5xx with retries, and choose model tiers by cost and latency |
| 2 | [[AI/Platform/02_System_Prompt_Architecture\|02 — System prompt architecture]] | 20 min | Structure a production system prompt (role, scope, grounding contract, output format, abstention), harden it against injection, version it as code, and keep it prompt-cache friendly |
| 3 | [[AI/Platform/03_Identity_Roles_And_OAuth\|03 — Identity, roles & OAuth]] | 25 min | Model the three identities (user, app, workload), implement Authorization Code + PKCE, validate JWTs, design RBAC/ABAC scopes, use client credentials and on-behalf-of, and keep tokens out of prompts |
| 4 | [[AI/Platform/04_Caching_And_Routing\|04 — Caching & routing]] | 25 min | Layer prompt caching, exact-match cache, semantic cache, and retrieval/tool cache; design safe cache keys; route by intent/complexity with cascades and fallbacks; measure hit rate and cost per query |
| 5 | [[AI/Platform/05_Guardrails_And_Safety\|05 — Guardrails & safety]] | 15 min | Map OWASP LLM Top 10 to concrete controls, place checks at input/retrieval/model/output/action, and decide when a human must approve |
| 6 | [[AI/Platform/06_Observability_And_Continual_Improvement\|06 — Observability & continual improvement]] | 20 min | Instrument traces and metrics (TTFT, tokens, cost, cache hit rate, faithfulness), run offline + online evals, and close the loop from failure to document/prompt/tool fix |

## Related Branches

- **Knowledge grounding:** [[AI/RAG/RAG|RAG & Embeddings]] — chunking, Contextual Retrieval, embeddings math, hybrid search, RRF, reranking, RAGAS, OWASP.
- **Reasoning & tools:** [[AI/Agents/Agents|AI Agents]] — workflows vs. agents, tool design (ACI), memory, MCP, Code Mode.
- **Testing & reliability:** [[AI/Agent_Evaluation/Agent_Evaluation|AI Agent Evaluation]] — error analysis, deterministic and LLM-as-a-judge graders, `pass@k`/`pass^k` statistics, isolated harnesses, CI/CD gates, and red-teaming.
