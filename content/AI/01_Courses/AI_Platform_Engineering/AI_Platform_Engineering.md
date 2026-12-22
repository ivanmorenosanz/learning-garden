---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "OpenAI — Chat Completions, Responses, and Structured Outputs documentation"
  - "Anthropic — Messages API and Prompt Engineering documentation"
  - "Microsoft Azure OpenAI Service and API Management AI gateway documentation"
  - "Model Context Protocol — Authorization specification"
  - "OWASP Top 10 for LLM Applications (2025)"
  - "OpenTelemetry — Generative AI semantic conventions"
  - "Contextual Retrieval (Anthropic, 2024)"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/01_LLM_API_And_Model_Selection|01 — LLM API and Model Selection]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/02_System_Prompt_Architecture|02 — System Prompt Architecture]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/03_Identity_Roles_And_OAuth|03 — Identity, Roles, and OAuth]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing|04 — Caching and Routing]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|05 — Guardrails and Safety]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/06_Observability_And_Continual_Improvement|06 — Observability and Continual Improvement]]"
tags:
  - ai
  - ai-engineering
  - course
  - platform
  - llm-api
  - prompts
  - oauth
  - caching
  - routing
  - guardrails
  - observability
created: 2026-12-22
updated: 2026-12-22
---

# AI Platform Engineering — The 8-Step Chatbot Checklist

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Related course: [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]

**In one sentence:** This course covers the platform layer wrapped around a foundation model — calling the API, designing the system prompt, authenticating users and roles, caching and routing for cost and latency, guardrails, and observability.

This branch exists because other AI courses answer *how does the model get knowledge?* ([[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]) and *how does it act?* ([[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]]). This course answers a different question: *how is the application around the model built and operated?*

## The 8-step checklist

The checklist groups eight implementation steps into four outcomes: **Controlled**, **Cheap**, **Secure**, and **Reliable**.

| # | Step | Primary outcome | Where it is documented |
|---:|---|---|---|
| 1 | Call the LLM API | **Controlled** | [[AI/01_Courses/AI_Platform_Engineering/01_LLM_API_And_Model_Selection\|01 — LLM API and model selection]] |
| 2 | Design the system prompt | **Controlled** | [[AI/01_Courses/AI_Platform_Engineering/02_System_Prompt_Architecture\|02 — System prompt architecture]] |
| 3 | Ground with RAG | **Controlled** | [[AI/01_Courses/RAG_Mastery/RAG\|RAG Mastery]] |
| 4 | Expose an MCP server | **Cheap** | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] |
| 5 | Add roles and OAuth | **Secure** | [[AI/01_Courses/AI_Platform_Engineering/03_Identity_Roles_And_OAuth\|03 — Identity, roles, and OAuth]] |
| 6 | Add guardrails | **Secure** | [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety\|05 — Guardrails and safety]] |
| 7 | Cache and route | **Cheap / Reliable** | [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing\|04 — Caching and routing]] |
| 8 | Observe and improve | **Reliable** | [[AI/01_Courses/AI_Platform_Engineering/06_Observability_And_Continual_Improvement\|06 — Observability and continual improvement]] |

**How to read the outcomes:** *Controlled* means you control what the model knows and how it answers (steps 1–3). *Cheap* means you control token spend and model choice (curated tools plus caching and routing). *Secure* means identity and guardrails stop data leaks and abuse (steps 5–6). *Reliable* means fallbacks and measurement keep answers consistent and diagnosable (steps 7–8).

## The full stack in one diagram

```mermaid
flowchart TB
    U["User + SSO Token"] --> GW["API Gateway<br/>TLS · rate limit · token validation"]
    GW --> AUTH["Roles and OAuth<br/>JWT -> roles/scopes -> tenant scope"]
    AUTH --> ROUTER{"7. Router<br/>intent + complexity + budget"}
    ROUTER -->|"FAQ / simple"| FAST["Fast/cheap model"]
    ROUTER -->|"grounded / complex"| FRONTIER["Frontier model"]
    ROUTER -.->|"cache hit"| CACHE[("7. Exact + Semantic Cache<br/>scoped by user/ACL")]
    FAST & FRONTIER --> LOOP["Agent / Orchestrator Loop"]
    LOOP <-->|"3. RAG"| VDB[("Hybrid Index + ACL filter")]
    LOOP <-->|"4. MCP"| TOOLS["Live systems<br/>SQL · ticketing · logs"]
    LOOP --> GUARD["6. Guardrails<br/>input · output · action"]
    GUARD --> OUT["Answer + citations"]
    OUT --> OBS["8. Observability<br/>traces · metrics · evals · feedback"]
    OBS -.->|"improve prompt / docs / tools"| LOOP
    P["2. System Prompt + 1. Model API"] --> LOOP
```

## Learning path

| # | Chapter | Time | You will be able to |
|---:|---|---:|---|
| 1 | [[AI/01_Courses/AI_Platform_Engineering/01_LLM_API_And_Model_Selection\|01 — LLM API and model selection]] | 20 min | Read and write Chat Completions and Messages requests, control sampling and schema-constrained output, stream responses, retry 429/5xx with backoff, and choose model tiers by cost and latency |
| 2 | [[AI/01_Courses/AI_Platform_Engineering/02_System_Prompt_Architecture\|02 — System prompt architecture]] | 20 min | Structure a production system prompt, harden it against injection, version it as code, and keep it prompt-cache friendly |
| 3 | [[AI/01_Courses/AI_Platform_Engineering/03_Identity_Roles_And_OAuth\|03 — Identity, roles, and OAuth]] | 25 min | Model the three identities, implement Authorization Code + PKCE, validate JWTs, design RBAC/ABAC scopes, use on-behalf-of and client credentials, and keep tokens out of prompts |
| 4 | [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing\|04 — Caching and routing]] | 25 min | Layer prompt, exact-match, semantic, and retrieval/tool caches; design safe cache keys; route by intent and complexity with cascades and fallbacks; measure hit rate and cost per query |
| 5 | [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety\|05 — Guardrails and safety]] | 15 min | Map OWASP LLM Top 10 to concrete controls, place checks at input/retrieval/model/output/action, and decide when a human must approve |
| 6 | [[AI/01_Courses/AI_Platform_Engineering/06_Observability_And_Continual_Improvement\|06 — Observability and continual improvement]] | 20 min | Instrument traces and metrics (TTFT, tokens, cost, cache hit rate, faithfulness), run offline and online evals, and close the loop from failure to document, prompt, or tool fix |

## Canonical atoms referenced in this course

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense|Prompt Engineering and Defense]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps|Identity, Roles, and OAuth for AI Apps]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback|Progressive AI Architecture and User Feedback]]

## Related courses

- **Knowledge grounding:** [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] — parsing, chunking, contextual retrieval, embeddings, hybrid search, reranking, evaluation, and security.
- **Reasoning and tools:** [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]] — workflows versus agents, MCP, context engineering, and the agentic software lifecycle.
- **Testing and reliability:** [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] — error analysis, deterministic and LLM-as-a-judge graders, pass statistics, harnesses, CI gates, and red teaming.
