---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen (2025), AI Engineering: Building Applications with Foundation Models"
  - "RFC 6749 — The OAuth 2.0 Authorization Framework"
  - "RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients (PKCE)"
  - "RFC 7519 — JSON Web Token (JWT)"
  - "RFC 8693 — OAuth 2.0 Token Exchange"
  - "OWASP Top 10 for LLM Applications (2025)"
  - "OpenTelemetry — Generative AI semantic conventions"
  - "Es et al., Ragas: Automated Evaluation of Retrieval Augmented Generation (2023), arXiv:2309.15217"
  - "Shankar et al., Who Validates the Validators? (2024), arXiv:2404.12272"
  - "OpenAI, Anthropic, and Azure OpenAI API documentation"
related:
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/01_LLM_API_And_Model_Selection|01 — LLM API and model selection]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/02_System_Prompt_Architecture|02 — System prompt architecture]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/03_Identity_Roles_And_OAuth|03 — Identity, roles, and OAuth]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing|04 — Caching and routing]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|05 — Guardrails and safety]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/06_Observability_And_Continual_Improvement|06 — Observability and continual improvement]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - ai-engineering
  - platform
  - study-plan
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 00 — AI Platform Engineering study plan (6 daily skills)

> Up: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]]

**In one sentence:** This plan turns you into an engineer who can wire a production LLM request, design and version a cache-friendly system prompt, enforce identity with PKCE and JWTs, layer scoped caches and routing, place deterministic guardrails with human approval, and close the observability and evaluation loop — one small skill per day.

**If you remember only one thing:** Never trust a fluent answer — meter it, scope it to an authenticated user, validate it in code, gate actions on human confirmation, and trace it into a regression test.

## How to use this plan

- Complete one row of the daily skill ladder per session in order; each row is one named, verifiable skill.
- Start each session with the 10–20 minute try-it-first cold drill, notes and AI closed, and produce its concrete artifact before reading the chapter.
- Read the linked chapter and run the practical application only after your cold-drill attempt; then use a Topic AI tutor prompt for feedback.
- Finish with the Solo pass check with notes and AI closed; tick the tracker and schedule the D+1, D+3, D+7, and D+16 review dates.
- If the Solo pass check fails, repeat the cold drill next session before moving to the next day.

## Setup checklist

- Python 3.11 or newer; verify with `python3 --version`.
- Create and activate a virtual environment in your lab folder: `python3 -m venv .venv && source .venv/bin/activate`.
- Install the lab dependencies: `pip install openai anthropic pydantic fastapi httpx pyjwt pytest` and, for the cache lab, `pip install redis` (optional local Redis container).
- Optional but recommended: a local Redis instance with vector search for the semantic-cache drill, or an in-memory fake cache if unavailable.
- One LLM API key with a hard low spend cap (for example $5) or a local OpenAI-compatible stub server; never use a work key or an unmetered account, and set `MAX_TOKENS` limits in every script.
- A local `.env` file excluded from git with placeholder variables `LLM_API_KEY`, `LLM_BASE_URL`, and `MODEL_ID`; never commit real credentials.
- Create a private lab git repository in your lab folder (`git init`), keep synthetic prompts, fake JWT payloads, and toy documents only, and do not paste employer data or credentials into any tool.
- A way to view traces locally (for example an OpenTelemetry console exporter or a local tracing UI) for the Day 6 drill.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (10–20 min) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Send a metered LLM request, compute cost, constrain output, and retry transient errors | [[AI/01_Courses/AI_Platform_Engineering/01_LLM_API_And_Model_Selection\|01 — LLM API and model selection]] | Write a request JSON with system and user roles, strict JSON schema output, and a tool declaration; then compute the cost of 2,000 uncached input, 8,000 cached input, and 400 output tokens at $3 / $0.30 / $15 per million, and sketch the retry policy for HTTP 400, 429, and 503. | Your cost equals $0.0144, you classify 400 as no-retry and 429/503 as bounded retry with jitter and `Retry-After`, and you explain why `temperature=0` is not bit-determinism. |
| Day 2 | Write an eight-section versioned system prompt with a byte-identical cached prefix and injection defenses | [[AI/01_Courses/AI_Platform_Engineering/02_System_Prompt_Architecture\|02 — System prompt architecture]] | Draft a system prompt for a document assistant covering identity, scope, grounding, citations, format, safety, tool policy, and uncertainty; split it into STATIC_PREFIX and DYNAMIC_SUFFIX; then wrap a hostile retrieved ticket in `<retrieved_doc trust="untrusted_data">` with a trailing reminder. | Your prompt has all eight sections, the static prefix contains no timestamp or user name, the dynamic suffix holds retrieved text and question, and you name three controls that still enforce security outside the prompt. |
| Day 3 | Validate a JWT, choose an OAuth flow, and enforce RBAC plus ABAC scope | [[AI/01_Courses/AI_Platform_Engineering/03_Identity_Roles_And_OAuth\|03 — Identity, roles, and OAuth]] | Construct a fake JWT payload with `iss`, `aud`, `exp`, `tid`, `roles`, and `typ`; list the validation checks in order and reject one token with the wrong audience and one ID token used as an access token; then write the exact PKCE `code_challenge` formula for a chosen verifier string and decide OBO versus client credentials for a row-level-secured HR API. | You reject wrong-audience and ID-token cases with 401, list every claim check (signature via JWKS, `iss`, `aud`, `exp`/`nbf`, roles/scopes, tenant, token type), write `code_challenge = BASE64URL(SHA256(ASCII(code_verifier)))`, and choose OBO for per-user downstream permissions. |
| Day 4 | Design scope-safe cache keys and a verifier-gated cascade with measured escalation cost | [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing\|04 — Caching and routing]] | Define the exact-match cache key fields; then compute the expected cost per query for 10,000 daily queries where the cheap tier costs $0.002, frontier costs $0.02, and the escalation rate is 40%, and compare with always-frontier. Also state why a write tool response must never be cached. | Your key includes normalized question, ACL scope hash, prompt version, model ID, and retrieval parameters with index version; expected cost is $0.010 per query ($100/day) versus $200/day always-frontier; you restrict semantic caching to low-risk content around a 0.95–0.96 threshold and never cache writes. |
| Day 5 | Place five guardrail checkpoints, distinguish inline checks from async judges, and gate an action tool | [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety\|05 — Guardrails and safety]] | Add schema validation, citation membership, and a secret regex to a fake answer object; mark each as inline or async; then design the confirmation and audit controls for a `create_ticket` tool and map one hidden-instruction ticket attack to OWASP LLM01 and LLM06 controls. | You place the three deterministic checks inline, move LLM groundedness judging to a 1–5% async sample, require human confirmation with arguments shown plus idempotency key and kill switch for `create_ticket`, and cite the data and action barriers for the ticket attack. |
| Day 6 | Emit a trace, set actionable alerts, and calibrate a binary judge with the Rogan-Gladen correction | [[AI/01_Courses/AI_Platform_Engineering/06_Observability_And_Continual_Improvement\|06 — Observability and continual improvement]] | Build a fake seven-span chat trace with OTel attributes (prompt version, index version, tokens, cache hit), then compute the Rogan-Gladen corrected rate for `p_obs=0.70`, `TPR=0.90`, `TNR=0.80`, and state why Cohen's kappa is not the judge-validation metric. Run one end-to-end capstone: mock auth, prompt, cache key, guardrail check, trace, and alert rule. | The trace includes prompt.version, retrieval.index_version, tokens, cache flag, and pseudonymized IDs; the correction gives $\hat{\theta} \approx 0.714$; you define one alert (daily cost > 1.5× seven-day median) and explain that kappa measures human agreement while TPR/TNR validates a judge; the capstone produces a trace and one golden-set regression case from a simulated failure. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for AI platform engineering. Use only the chapter notes I supply and the official documentation they cite (OpenAI, Anthropic, and Azure OpenAI API docs, RFC 6749/7636/7519/8693, OWASP LLM Top 10 2025, OpenTelemetry GenAI semantic conventions, and Chip Huyen's AI Engineering). Ask me which daily skill row I am working on next. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly, and cite the note path or document that supports each confirmation.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of AI platform engineering work. Use only the chapter notes I paste and the official docs they reference. I will paste my attempt — a request JSON, system prompt, JWT validation plan, cache key, routing table, guardrail design, or trace schema. Do not rewrite it and do not produce a corrected version. Point to the single most important mistake, explain why it would cause a cost error, data leak, stale answer, unsafe action, or undiagnosable failure, and ask one guiding question. Cite the source note or document for the rule. Wait for my revised attempt and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on AI platform engineering. Use only Learning/AI/01_Courses/AI_Platform_Engineering chapter notes and the official docs and papers I name. Ask one question at a time, mixing quick definition checks with hard production scenarios: token cost formulas, cached_tokens accounting, temperature zero myths, structured output versus truth validation, retry classes and jitter, eight-section prompt anatomy, KV-cache static prefix, prompt injection and system-prompt leakage, PKCE verifier and challenge, JWT claim validation, OBO versus client credentials, RBAC/ABAC and MCP scopes, four cache layers and scope-safe keys, semantic threshold calibration, cascade cost and escalation rate, five guardrail checkpoints, OWASP LLM Top 10 controls, inline versus async judging and streaming limits, action confirmation and idempotency, OpenTelemetry GenAI span attributes, alerts, and Rogan-Gladen judge calibration. Do not reveal the answer until I reply. After each reply, score it, cite the source, and resurface any missed concept two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one AI platform engineering concept — for example a chat completion request, the token cost formula, the instruction hierarchy, PKCE, JWT audience validation, a scope-safe cache key, a model cascade, a guardrail checkpoint, or the Rogan-Gladen correction. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete example. Do not fill the gap yourself; make me explain it. At the end, list the three weakest points in my explanation with the note path that covers each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the chapter note I paste into 12 review cards using only that note and the official docs it cites. Output four blocks: D+1 with 5 cards on core definitions and formulas, D+3 with 4 cards on comparisons or calculations, D+7 with 2 cards on production traps, and D+16 with 1 synthesis card that mixes two themes. Put a one-sentence answer and the source note path on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — Security auditor challenging a shared service-account chatbot**

- Scenario: your company chatbot reads HR documents and creates tickets; the backend uses one shared application token for every user's retrieval and tool calls.
- Pressure source: external security audit with sign-off authority before production launch.
- Scoring dimensions: `identity separation`, `token validation`, `authorization enforcement`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Security Auditor reviewing my company chatbot that reads HR documents and creates tickets using one shared application token for retrieval and tool calls. Use only the platform-engineering notes I paste and the standards they cite (RFC 6749, RFC 7636, RFC 7519, RFC 8693, OWASP LLM Top 10 2025, and MCP authorization), and cite the source for every finding. Pressure me on the three identities, per-user ACL enforcement, JWT signature/issuer/audience/tenant/type checks, PKCE for the public client, OBO versus client credentials, token passthrough, and least-privilege MCP scopes. Ask one pointed question at a time, no hints. Score my answer 0-2 on identity separation, token validation, and authorization enforcement. End each round with exactly one fix rule I must apply before you approve.
```

**Persona 2 — Engineering manager challenging cost and latency spikes**

- Scenario: the chatbot budget doubled after a prompt release and a reindex, p95 time to first token rose from 0.9 s to 2.3 s, and someone proposes lowering the semantic-cache threshold to 0.80 to recover savings.
- Pressure source: quarterly budget review and on-call escalation.
- Scoring dimensions: `cost model`, `cache safety`, `routing evidence`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are an Engineering Manager running a quarterly budget review while on-call reports rising latency and spend on my LLM chatbot. Use only the platform-engineering notes I paste and the official docs and papers they cite (Chip Huyen AI Engineering, Vaswani et al., RouteLLM, OpenTelemetry GenAI semantic conventions), and cite the source for every challenge. Pressure me on the token cost formula, prompt-cache hit share and static prefix discipline, exact and semantic cache keys with ACL scope and index version, why lowering the threshold to 0.80 risks wrong answers, cascade escalation rate math, gateway fallbacks and budgets, and which trace span attributes I would inspect. Ask one challenge at a time, no hints. Score me 0-2 on cost model, cache safety, and routing evidence. End each round with exactly one fix rule for my next answer.
```

**Persona 3 — Product director challenging a fluent wrong answer that took an action**

- Scenario: a user asked a policy question, the assistant gave a confident answer with a fabricated citation, and an indirect instruction in a retrieved ticket triggered a ticket-creation tool without confirmation.
- Pressure source: executive incident review with customer and regulatory visibility.
- Scoring dimensions: `guardrail placement`, `output validation`, `observability and remediation`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Product Director chairing an incident review after my chatbot returned a fabricated citation and let a hidden instruction in a retrieved ticket trigger a ticket-creation action without confirmation. Use only the platform-engineering notes I paste and the standards they cite (OWASP LLM Top 10 2025, Ragas, Who Validates the Validators?, OpenTelemetry GenAI semantic conventions), and cite the source for every objection. Pressure me on the five guardrail checkpoints, why schema validation is not truth validation, inline deterministic checks versus async LLM judging and streaming limits, OWASP LLM01/LLM05/LLM06 controls, read-only defaults, human confirmation with arguments shown, idempotency and kill switch, trace attributes and alerts, and how the failure becomes a golden-set regression case with calibrated judge metrics. Ask one pointed question at a time, no hints. Score me 0-2 on guardrail placement, output validation, and observability and remediation. End each round with exactly one fix rule before I accept the remediation plan.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — Metered LLM request, cost, structured output, retries | [ ] | [ ] | | | | | |
| [ ] | Day 2 — Eight-section versioned system prompt and injection defenses | [ ] | [ ] | | | | | |
| [ ] | Day 3 — JWT validation, PKCE, RBAC/ABAC, OBO vs service identity | [ ] | [ ] | | | | | |
| [ ] | Day 4 — Scope-safe caches, semantic threshold, cascade routing cost | [ ] | [ ] | | | | | |
| [ ] | Day 5 — Five guardrail checkpoints, inline vs async, action approval | [ ] | [ ] | | | | | |
| [ ] | Day 6 — OTel trace, alerts, Rogan-Gladen judge calibration, capstone | [ ] | [ ] | | | | | |

Solo pass rule: mark a day complete only when its Solo pass check succeeds with notes and AI closed; otherwise repeat that day's cold drill before advancing.

Public-safety rule: use only synthetic prompts, fake JWT payloads, toy documents, and placeholder credentials in labs — never real employer data, internal hostnames, or production tokens in prompts, traces, caches, or notes.

## Next step

Start with [[AI/01_Courses/AI_Platform_Engineering/01_LLM_API_And_Model_Selection|01 — LLM API and model selection]], Chapter 1 of the course.
