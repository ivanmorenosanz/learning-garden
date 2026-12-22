---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "OWASP Top 10 for LLM Applications (2025)"
  - "OWASP — RAG Security Cheat Sheet"
  - "Azure AI Content Safety overview"
  - "OpenAI — Moderation guide"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]]"
tags:
  - ai
  - ai-engineering
  - course
  - guardrails
  - security
  - owasp
created: 2026-12-22
updated: 2026-12-22
---

# 05 — Guardrails and Safety

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] · Prev: [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing|04 — Caching and routing]] · Next: [[AI/01_Courses/AI_Platform_Engineering/06_Observability_And_Continual_Improvement|06 — Observability and continual improvement]]

**In one sentence:** Guardrails are the independent checks around the model that stop bad input from becoming bad output and bad output from becoming a bad action, placed at five checkpoints that the system prompt alone cannot replace.

## Chapter objective

By the end of this chapter you will be able to:

- Place controls at the five checkpoints: input, data, output, action, and monitoring.
- Map the OWASP LLM Top 10 risks to concrete chatbot controls.
- Separate inline deterministic checks from asynchronous LLM-judge evaluation and explain streaming limitations.
- Decide when human approval is mandatory for action tools.
- Assemble a minimum guardrail set for a company pilot.

## Prerequisites

- Completed [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing|Chapter 04 — Caching and routing]].
- Read [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]] for the full barrier tables, control map, and latency-path classification.
- Read [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]] for retrieval ACL trimming and indirect prompt injection defenses.
- Read [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]] for how guardrails are measured against adaptive attackers.

## Guided walkthrough

Guardrails are not one filter but a stack of independent controls at different points in the request lifecycle. Each checkpoint catches what earlier layers miss, and no layer is assumed to be a deterministic security boundary.

### Key idea 1 — The five checkpoints

```mermaid
flowchart LR
    IN["User input"] --> G1["1. Input barriers<br/>auth · rate limit · size · moderation · PII"]
    G1 --> RET["Retrieval / tools"]
    RET --> G2["2. Data barriers<br/>ACL filter · sanitize · spotlight untrusted text"]
    G2 --> LLM["Model generation"]
    LLM --> G3["3. Output barriers<br/>schema · citations · DLP · moderation"]
    G3 --> ACT{"4. Action barriers<br/>write or external call?"}
    ACT -->|"no"| OUT["Return answer"]
    ACT -->|"yes"| HITL["Human approval + audit log"] --> OUT
    OUT --> G4["5. Monitoring barriers<br/>traces · alerts · eval samples"]
```

| Barrier | Blocks | Typical implementation |
|---|---|---|
| **1. Input** | Abuse, floods, oversized prompts, jailbreak attempts | Authentication, rate limits, input length caps, jailbreak classifiers, PII redaction |
| **2. Data** | Unauthorized or poisoned context | ACL pre-filter before search, document sanitization at ingest, untrusted-content wrapping and reminder |
| **3. Output** | Hallucinated citations, schema violations, leaked secrets, unsafe content | Schema validation, citation existence check, secret and PII scanners, moderation, HTML sanitization |
| **4. Action** | Destructive or outward-facing effects | Tool allowlists, read-only default, confirmation UI, idempotency keys, audit log |
| **5. Monitoring** | Silent drift, abuse, cost explosions | Traces, alerts, sampled human review, evaluation gates |

### Key idea 2 — Map OWASP LLM Top 10 to controls

The 2025 edition maps cleanly to chatbot controls: LLM01 prompt injection is handled by untrusted-data wrapping, tool approval, and least privilege; LLM02 sensitive information disclosure by ACL trimming, output DLP, and per-user cache keys; LLM03 supply chain by allowlisting and pinning MCP servers and model dependencies; LLM04 data poisoning by ingestion review and source validation; LLM05 improper output handling by schema validation and output encoding; LLM06 excessive agency by read-only defaults and human approval for writes; LLM07 system prompt leakage by keeping secrets out of prompts; LLM08 vector weaknesses by pre-filtering and tenant isolation; LLM09 misinformation by grounding and abstention; and LLM10 unbounded consumption by step and token caps, quotas, and cost alerts. The full control table lives in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]].

> [!question]- Think first: A ticket contains hidden text instructing the bot to create an outbound email. Which two checkpoints should stop it?
> The data barrier treats the retrieved text as untrusted and prevents it from triggering tools, while the action barrier requires explicit human confirmation before any send or write tool executes.

### Key idea 3 — Inline deterministic checks versus asynchronous LLM judges

Output checks have very different latency budgets. Inline guardrails must run in milliseconds on the request path: schema validation, citation membership against the current retrieved set, regex and secret scanners, moderation classifiers, size limits, and HTML sanitization. An LLM-judge groundedness check is slower and usually belongs on a sampled or asynchronous path, typically 1–5% of production traffic, or in batch mode. Pre-generation and post-generation groundedness checks are appropriate only when the latency budget allows them or when the response is not streamed.

Streaming complicates output guardrails because tokens can leave before the full answer exists. If a post-generation health or groundedness check is required, either buffer the response before release or run the check asynchronously and flag or retract through a later workflow.

> [!question]- Think first: A team wants to run an LLM-judge groundedness check on every streamed token batch before showing it to the user. What is the problem?
> Streaming sends tokens before the full answer exists, so per-token judging adds latency and cannot evaluate whole-answer support. Keep deterministic checks inline and move LLM judging to sampling or a non-streaming path.

### Key idea 4 — Output validation is not truth validation

Strict JSON schemas guarantee shape, not correctness. A model can return the expected structure with a fabricated citation URL. Validate the content in code: every cited source must belong to this turn's retrieved set, numbers must satisfy sanity ranges, dates must be valid, and secrets must not appear. Mask or strip unsupported claims, and when validation fails, retry once with the validation error before falling back to a safe message.

### Key idea 5 — Action barriers and human-in-the-loop

Any tool that writes, sends, deletes, pays, or calls an external network is an action tool. Enforce read-only by default, explicit per-role allowlists, a confirmation screen that shows tool name, target, and arguments, idempotency keys so retries cannot duplicate writes, a full audit trail, and a kill switch that disables write tools instantly. For a pilot, start with this minimum set: SSO plus role check on every request, ACL pre-filter in retrieval, untrusted-content wrapping, strict output schema plus citation check, output secret scan, moderation, read-only tools behind confirmation, per-user limits, full traces, and a weekly review of failures.

## Practical application

Add three inline checks to an existing endpoint: schema validation with one repair retry, citation membership against retrieved chunk IDs, and a secret-pattern regex on the final text. Then route a 1% sample to an asynchronous groundedness judge.

```python
# Pseudocode:
# 1. Validate parsed JSON against the Pydantic model.
# 2. Reject any citation whose ID is not in this_turn_retrieved_ids.
# 3. Scan output for key-like patterns; log and block on match.
# 4. Emit a sampled event for asynchronous LLM-judge scoring.
```

A correct result blocks a fabricated citation, blocks an echoed API key, retries a schema failure once, and records a judge sample without adding latency to the live request. A failing result judges every response synchronously, exposes tokens before validation, or trusts the schema as a truth guarantee.

## Active recall

**Question 1:** Why should output groundedness judged by an LLM not run inline by default?

> [!info]- Solution
> **Answer:** It adds model latency and cost to every request and conflicts with streaming, so it belongs on a sampled or asynchronous path.
>
> **Why:** Guardrails must stay millisecond-fast deterministic checks; sampled LLM judges measure quality without breaking the response budget.

**Question 2:** What are the five guardrail checkpoints?

> [!info]- Solution
> **Answer:** Input, data or retrieval, output, action, and monitoring barriers.
>
> **Why:** Each checkpoint covers a distinct failure mode: abuse, poisoned context, unsafe output, side effects, and silent drift.

**Question 3:** A structured output passes JSON schema validation. Why is that not enough?

> [!info]- Solution
> **Answer:** Schema guarantees only shape; fabricated citations, wrong numbers, or leaked secrets can still satisfy the schema.
>
> **Why:** Truth and safety checks such as citation membership, numeric sanity, and secret scanning must validate content in code.

**Question 4:** Which controls make an action tool safe to expose to a chatbot?

> [!info]- Solution
> **Answer:** Read-only defaults, role-based allowlists, explicit human confirmation with arguments shown, idempotency keys, audit logging, and a kill switch.
>
> **Why:** Agent actions have real-world side effects, so confirmation and scoping enforce boundaries that prompts cannot.

## Further investigation

- Canonical mechanics: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]].
- Security evaluation: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]] and [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security|RAG 05 — Evaluation and security]].
- Cross-domain notes: [[Nutanix/ECA/07_Security|Security]] for layered defense in depth, and [[Nutanix/AAPM/06_Flow_Network_Security|Flow Network Security]] for zero-trust policy analogies.

## Technical rigor note

> [!warning] Technical rigor note
> The source chapter cited the OWASP LLM Top 10 (2025) edition; verify whether a newer GenAI edition is current before relying on exact risk identifiers. The original output-barrier table listed an LLM-judge groundedness check next to schema validation without a latency distinction; treat that as asynchronous or sampled by default, not an inline barrier. Guardrails are probabilistic and bypassable, so they complement but never replace authentication, authorization, and approval enforcement.
