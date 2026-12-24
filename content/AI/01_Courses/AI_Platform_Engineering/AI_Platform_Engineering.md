---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen (2025), AI Engineering: Building Applications with Foundation Models, Ch. 1–2, 5, 10"
  - "Kaplan et al., Scaling Laws for Neural Language Models (2020), arXiv:2001.08361"
  - "Brown et al., Language Models are Few-Shot Learners (2020), arXiv:2005.14165"
  - "Snell et al., Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters (2024), arXiv:2408.03314"
  - "Vaswani et al., Attention Is All You Need (2017), arXiv:1706.03762"
  - "Liu et al., Lost in the Middle: How Language Models Use Long Contexts (2023), arXiv:2307.03172"
  - "Ong et al., RouteLLM: Learning to Route LLMs with Preference Data (2024), arXiv:2406.18665"
  - "Es et al., Ragas: Automated Evaluation of Retrieval Augmented Generation (2023), arXiv:2309.15217"
  - "Shankar et al., Who Validates the Validators? (2024), arXiv:2404.12272"
  - "Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (2023), arXiv:2306.05685"
  - "RFC 6749, RFC 7636 PKCE, RFC 7519 JWT, RFC 8693 OAuth 2.0 Token Exchange"
  - "OWASP Top 10 for LLM Applications (2025)"
  - "OpenTelemetry — Generative AI semantic conventions"
  - "OpenAI — Chat Completions, Responses, and Structured Outputs documentation"
  - "Anthropic — Messages API, Prompt Engineering, and Prompt Caching documentation"
  - "Microsoft Azure OpenAI Service and API Management AI gateway documentation"
  - "Model Context Protocol — Authorization specification"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00 — Study plan]]"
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
updated: 2026-12-24
---

# AI Platform Engineering — The 8-Step Chatbot Checklist

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Related course: [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]

> [!abstract] Abstract
> An LLM application is more than a model prompt: it is a platform layer of API calls, prompt contracts, identity and OAuth flows, caches and routers, guardrails, and observability that turn a foundation model into a controlled, affordable, secure, and reliable service [1]. This course organizes that layer as an eight-step chatbot checklist grouped into four outcomes — Controlled, Cheap, Secure, and Reliable — and documents each step with concrete wire examples, formulas, and failure modes. It draws on foundation-model engineering practice [1], scaling and routing research [2][3][4], retrieval and judge calibration work [5][6][7], and the OAuth, OWASP, and OpenTelemetry standards that govern production deployments. The course is designed for engineers who already understand basic prompting and want the architecture around the model.

**In one sentence:** This course covers the platform layer wrapped around a foundation model — calling the API, designing the system prompt, authenticating users and roles, caching and routing for cost and latency, guardrails, and observability.

**If you remember only one thing:** A production LLM application is an engineered system whose security, cost, and reliability come from deterministic controls around the model — authorization, scope-aware caching, inline validation, confirmation gates, and traced evaluation — not from prompt wording alone.

## Start here

Begin with the study ladder: [[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00 — Study plan]] sets up the environment, six daily skills with cold drills and solo pass checks, AI tutor prompts, role-play personas, and a D+1/D+3/D+7/D+16 review tracker.

This branch exists because other AI courses answer *how does the model get knowledge?* ([[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]) and *how does it act?* ([[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]]). This course answers a different question: *how is the application around the model built and operated?*

The eight implementation steps group into four outcomes: **Controlled**, **Cheap**, **Secure**, and **Reliable**.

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

*Table 1: The eight-step chatbot checklist mapped to four outcomes and their chapters.*

**How to read the outcomes:** *Controlled* means you control what the model knows and how it answers (steps 1–3). *Cheap* means you control token spend and model choice (curated tools plus caching and routing). *Secure* means identity and guardrails stop data leaks and abuse (steps 5–6). *Reliable* means fallbacks and measurement keep answers consistent and diagnosable (steps 7–8).

## The 60-second mental model

Every request enters through authentication and authorization, passes a router that chooses a cheap or frontier pipeline, consults exact and semantic caches scoped by the caller's permissions, retrieves grounded context and calls tools with the user's identity, generates through the model API with a versioned static system prompt, passes deterministic output and action guardrails, and emits a trace that feeds evaluation and the improvement loop. Cost and quality are managed by moving each control to the layer that can enforce it deterministically, while keeping the prompt static prefix byte-identical for caching [1][8].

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

*Figure 1: The full AI platform stack, from gateway and OAuth through routing, caching, RAG, MCP tools, guardrails, and observability feedback into the orchestrator [1].*

## Theme 1 — Controlled request and prompt layer

Control what the model sees and how it answers: the request protocol, token accounting, structured output, streaming, retries, prompt structure, cache-friendly layout, injection hardening, and versioned rollout.

| # | Chapter | Time | You will be able to |
|---:|---|---:|---|
| 1 | [[AI/01_Courses/AI_Platform_Engineering/01_LLM_API_And_Model_Selection\|01 — LLM API and model selection]] | 20 min | Read and write Chat Completions and Messages requests, control sampling and schema-constrained output, stream responses, retry 429/5xx with backoff, and choose model tiers by cost and latency |
| 2 | [[AI/01_Courses/AI_Platform_Engineering/02_System_Prompt_Architecture\|02 — System prompt architecture]] | 20 min | Structure a production system prompt, harden it against injection, version it as code, and keep it prompt-cache friendly |

*Table 2: Theme 1 chapters covering the controlled request and prompt layer [1][2].*

## Theme 2 — Secure, cheap, and observable operations

Protect data and actions, reduce cost without sacrificing quality, and make failures visible and fixable: identity and OAuth, four-layer caching, gateway routing and fallbacks, five guardrail checkpoints, and OpenTelemetry-based observability with a closed evaluation loop.

| # | Chapter | Time | You will be able to |
|---:|---|---:|---|
| 3 | [[AI/01_Courses/AI_Platform_Engineering/03_Identity_Roles_And_OAuth\|03 — Identity, roles, and OAuth]] | 25 min | Model the three identities, implement Authorization Code + PKCE, validate JWTs, design RBAC/ABAC scopes, use on-behalf-of and client credentials, and keep tokens out of prompts |
| 4 | [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing\|04 — Caching and routing]] | 25 min | Layer prompt, exact-match, semantic, and retrieval/tool caches; design safe cache keys; route by intent and complexity with cascades and fallbacks; measure hit rate and cost per query |
| 5 | [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety\|05 — Guardrails and safety]] | 15 min | Map OWASP LLM Top 10 to concrete controls, place checks at input/retrieval/model/output/action, and decide when a human must approve |
| 6 | [[AI/01_Courses/AI_Platform_Engineering/06_Observability_And_Continual_Improvement\|06 — Observability and continual improvement]] | 20 min | Instrument traces and metrics (TTFT, tokens, cost, cache hit rate, faithfulness), run offline and online evals, and close the loop from failure to document, prompt, or tool fix |

*Table 3: Theme 2 chapters covering identity, cost, guardrails, and observability [3][4][5][6][7].*

## Canonical atomic concepts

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

## How this course connects to the rest of Learning/AI

- **Knowledge grounding:** [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] — parsing, chunking, contextual retrieval, embeddings, hybrid search, reranking, evaluation, and security.
- **Reasoning and tools:** [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]] — workflows versus agents, MCP, context engineering, and the agentic software lifecycle.
- **Testing and reliability:** [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] — error analysis, deterministic and LLM-as-a-judge graders, pass statistics, harnesses, CI gates, and red teaming.
- **Foundation models and engineering context:** [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Huyen)]] — the broader application stack, evaluation methodology, RAG, finetuning, and inference optimization that this platform layer plugs into.
- **Cheat sheet and glossary:** [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet|AI Engineering Cheat Sheet]] and [[AI/99_Meta/AI_Glossary|AI Glossary]].

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Primary book treatment of the AI application stack, model selection, prompting, RAG, and production architecture.

[2] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Defines transformer attention and KV caching that underpin prompt caching.

[3] Jared Kaplan, Sam McCandlish, Tom Henighan et al. (2020). *Scaling Laws for Neural Language Models.* arXiv:2001.08361. https://arxiv.org/abs/2001.08361 — Establishes scaling laws behind model-tier cost and capability trade-offs.

[4] Isaac Ong, Amjad Almahairi, Vincent Wu et al. (2024). *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — Trains cost-aware routers from preference data for model routing.

[5] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Defines reference-free RAG evaluation metrics used in online and offline gates.

[6] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Establishes validating LLM judges against human labels.

[7] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — Characterizes LLM judge biases and agreement with human preferences.

[8] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Documents positional bias in long contexts relevant to prompt layout and retrieval design.
