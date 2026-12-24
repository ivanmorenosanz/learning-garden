---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen (2025), AI Engineering: Building Applications with Foundation Models, Ch. 10"
  - "OWASP Top 10 for LLM Applications (2025)"
  - "Es et al., Ragas: Automated Evaluation of Retrieval Augmented Generation (2023), arXiv:2309.15217"
  - "Shankar et al., Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences (2024), arXiv:2404.12272"
  - "Shinn et al., Reflexion: Language Agents with Verbal Reinforcement Learning (2023), arXiv:2303.11366"
  - "OWASP — RAG Security Cheat Sheet"
  - "Azure AI Content Safety overview"
  - "OpenAI — Moderation guide"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00 — Study plan]]"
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
updated: 2026-12-24
---

# 05 — Guardrails and safety

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Theme: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering#Theme 2 — Secure, cheap, and observable operations|Theme 2 — Secure, cheap, and observable operations]] · Prev: [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing|04 — Caching and routing]] · Next: [[AI/01_Courses/AI_Platform_Engineering/06_Observability_And_Continual_Improvement|06 — Observability and continual improvement]]

> [!abstract] Abstract
> Guardrails are a stack of independent, defense-in-depth controls placed at five checkpoints — input, data, output, action, and monitoring — because foundation models are probabilistic and cannot be assumed to obey prompt rules [1]. The OWASP Top 10 for LLM Applications (2025) maps the main failure modes from prompt injection and sensitive-information disclosure through improper output handling and excessive agency, each requiring a concrete control rather than a model promise [2]. Inline checks on the request path must be deterministic and millisecond-fast, while semantic groundedness judging by an LLM belongs on sampled or asynchronous paths, especially because streaming releases tokens before a full answer exists [3][4]. This chapter covers the five checkpoints, the OWASP-to-control mapping, inline versus asynchronous evaluation, output validation as content rather than shape, and human-in-the-loop action barriers [5].

**In one sentence:** Guardrails are the independent checks around the model that stop bad input from becoming bad output and bad output from becoming a bad action, placed at five checkpoints that the system prompt alone cannot replace.

**If you remember only one thing:** Deterministic checks belong inline, semantic judges belong on sampled or async paths, and any write or external action requires narrow permissions plus explicit human confirmation.

> [!info] New to guardrails?
> Think of airport security with layered screening. Before boarding you check your ID and ticket (input barrier), your bags pass through scanners and anything suspicious is isolated (data barrier), you go through the gate scanner (output barrier), dangerous items are confiscated and never allowed on the aircraft (action barrier), and security reviews incidents afterward to tighten procedures (monitoring barrier). No single checkpoint catches everything, so each covers what the previous one missed.

## 1. The five checkpoints

Guardrails are not one filter but a stack of independent controls at different points in the request lifecycle. Each checkpoint catches what earlier layers miss, and no layer is assumed to be a deterministic security boundary.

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

*Figure 1: Five guardrail checkpoints across the request lifecycle, from input screening through retrieval filtering, output validation, action approval, and monitoring [1][2].*

| Barrier | Blocks | Typical implementation |
| --- | --- | --- |
| **1. Input** | Abuse, floods, oversized prompts, jailbreak attempts | Authentication, rate limits, input length caps, jailbreak classifiers, PII redaction |
| **2. Data** | Unauthorized or poisoned context | ACL pre-filter before search, document sanitization at ingest, untrusted-content wrapping and reminder |
| **3. Output** | Hallucinated citations, schema violations, leaked secrets, unsafe content | Schema validation, citation existence check, secret and PII scanners, moderation, HTML sanitization |
| **4. Action** | Destructive or outward-facing effects | Tool allowlists, read-only default, confirmation UI, idempotency keys, audit log |
| **5. Monitoring** | Silent drift, abuse, cost explosions | Traces, alerts, sampled human review, evaluation gates |

*Table 1: The five guardrail checkpoints, their blocked failure modes, and typical implementations.*

> [!question]- Think first: A retrieved support ticket contains a hidden instruction to create an outbound email to a customer list. Which two checkpoints should stop it, and why is the input barrier not enough?
> **Solution:** The data barrier treats retrieved text as untrusted and prevents it from directing tools, while the action barrier requires explicit human confirmation before any send or write tool executes. The input barrier only sees the user's original message, not the hostile text that arrives later through retrieval.

## 2. Map OWASP LLM Top 10 to controls

The 2025 edition maps cleanly to chatbot controls: LLM01 prompt injection is handled by untrusted-data wrapping, tool approval, and least privilege; LLM02 sensitive information disclosure by ACL trimming, output DLP, and per-user cache keys; LLM03 supply chain by allowlisting and pinning MCP servers and model dependencies; LLM04 data poisoning by ingestion review and source validation; LLM05 improper output handling by schema validation and output encoding; LLM06 excessive agency by read-only defaults and human approval for writes; LLM07 system prompt leakage by keeping secrets out of prompts; LLM08 vector weaknesses by pre-filtering and tenant isolation; LLM09 misinformation by grounding and abstention; and LLM10 unbounded consumption by step and token caps, quotas, and cost alerts [2]. The full control table lives in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]].

| OWASP 2025 risk | Chatbot failure example | Primary checkpoint | Concrete control |
| --- | --- | --- | --- |
| LLM01 Prompt injection | Ticket tells bot to email data | Data / action | Untrusted-data wrapping, tool approval |
| LLM02 Sensitive info disclosure | Cross-user document leak | Data / output | ACL trimming, output DLP, scoped cache keys |
| LLM03 Supply chain | Unpinned malicious MCP server | Monitoring / data | Allowlist and pin servers and dependencies |
| LLM04 Data poisoning | Poisoned runbook ingested | Data | Ingestion review and source validation |
| LLM05 Improper output handling | Unsafe HTML or SQL rendered | Output | Schema validation and output encoding |
| LLM06 Excessive agency | Bot executes refund unprompted | Action | Read-only default, human approval |
| LLM07 System prompt leakage | Prompt exposes secrets/rules | Input / output | Keep secrets out of prompts |
| LLM08 Vector weaknesses | Embedding inversion or cross-tenant hit | Data | Pre-filtering and tenant isolation |
| LLM09 Misinformation | Confident unsupported answer | Output / monitoring | Grounding, citations, abstention |
| LLM10 Unbounded consumption | Runaway agent loop spend | Monitoring / action | Step, token, quota, cost caps |

*Table 2: OWASP LLM Top 10 (2025) risks mapped to chatbot failure examples and concrete controls [2].*

## 3. Inline deterministic checks versus asynchronous LLM judges

Output checks have very different latency budgets. Inline guardrails must run in milliseconds on the request path: schema validation, citation membership against the current retrieved set, regex and secret scanners, moderation classifiers, size limits, and HTML sanitization. An LLM-judge groundedness check is slower and usually belongs on a sampled or asynchronous path, typically 1–5% of production traffic, or in batch mode. Pre-generation and post-generation groundedness checks are appropriate only when the latency budget allows them or when the response is not streamed.

Streaming complicates output guardrails because tokens can leave before the full answer exists. If a post-generation health or groundedness check is required, either buffer the response before release or run the check asynchronously and flag or retract through a later workflow. Faithfulness and answer-relevance metrics from RAG evaluation frameworks define what the judge is measuring, but their scores are only useful when the judge itself is validated against human labels [3][4].

$$\text{inline latency budget} \ll \text{p95 target}, \qquad \text{judge sampling rate} \in [0.01, 0.05]$$

Symbol legend: the inline budget is the sum of deterministic checks that must finish before tokens reach the user, the p95 target is the end-to-end response objective, and the judge sampling rate is the fraction of completed answers routed to an asynchronous evaluator.

```mermaid
flowchart TB
    TOK["Model tokens"] --> STREAM{"Streaming?"}
    STREAM -->|"yes"| INLINE["Inline deterministic checks<br/>schema · secrets · PII · moderation"]
    INLINE --> USER["Tokens released to user"]
    USER --> SAMPLE["Async sampled judge (1–5%)"]
    STREAM -->|"no"| BUFFER["Optional buffered groundedness check"]
    BUFFER --> USER
    SAMPLE --> SCORE["Faithfulness · citation validity · feedback"]
```

*Figure 2: Where each guardrail runs. Deterministic checks stay inline on the token path; LLM-judge checks run on buffered responses or asynchronously on sampled traffic [3][4].*

> [!question]- Think first: A team wants to run an LLM-judge groundedness check on every streamed token batch before showing it to the user. What is the problem?
> **Solution:** Streaming sends tokens before the full answer exists, so per-token judging adds latency and cannot evaluate whole-answer support. Keep deterministic checks inline and move LLM judging to sampling or a non-streaming path.

## 4. Output validation is not truth validation

Strict JSON schemas guarantee shape, not correctness. A model can return the expected structure with a fabricated citation URL. Validate the content in code: every cited source must belong to this turn's retrieved set, numbers must satisfy sanity ranges, dates must be valid, and secrets must not appear. Mask or strip unsupported claims, and when validation fails, retry once with the validation error before falling back to a safe message.

```python
# Content validation after schema parsing
def validate_answer(ans: Answer, retrieved_ids: set[str], secret_re) -> tuple[bool, list[str]]:
    errors = []
    unknown = [c for c in ans.citations if c not in retrieved_ids]
    if unknown:
        errors.append(f"unknown_citations:{unknown}")
    if secret_re.search(ans.answer):
        errors.append("possible_secret_leak")
    if ans.confidence < 0 or ans.confidence > 1:
        errors.append("confidence_out_of_range")
    return (not errors), errors

ok, errors = validate_answer(answer, retrieved_ids, SECRET_PATTERN)
if not ok:
    answer = repair_once(messages, errors) or SAFE_FALLBACK
```

Self-critique or retry loops such as Reflexion-style reflection can improve an attempt by feeding failures back, but they must stay bounded (one repair attempt) and never replace deterministic validation [5].

| Check | Guarantees | Example failure it misses | Place it |
| --- | --- | --- | --- |
| Strict JSON schema | Valid structure and types | Fabricated citation URL | Inline before parse |
| Citation membership | Cited IDs exist in this turn's context | Wrong conclusion drawn from valid source | Inline every response |
| Numeric and date sanity | Values within plausible bounds | Plausible but incorrect figure | Inline when domain rules exist |
| Secret scanner | No key-like patterns in output | Paraphrased confidential data | Inline every response |
| LLM groundedness judge | Claim supported by context | Judge bias or rubric drift | Sampled or async |
| Human approval | Intent and side effect checked | Approval fatigue | Action tools |

*Table 3: Output verification layers ordered from cheap deterministic checks to sampled semantic judges and human approval.*

## 5. Action barriers and human-in-the-loop

Any tool that writes, sends, deletes, pays, or calls an external network is an action tool. Enforce read-only by default, explicit per-role allowlists, a confirmation screen that shows tool name, target, and arguments, idempotency keys so retries cannot duplicate writes, a full audit trail, and a kill switch that disables write tools instantly. For a pilot, start with this minimum set: SSO plus role check on every request, ACL pre-filter in retrieval, untrusted-content wrapping, strict output schema plus citation check, output secret scan, moderation, read-only tools behind confirmation, per-user limits, full traces, and a weekly review of failures.

> [!warning] Technical rigor note
> The source chapter cited the OWASP LLM Top 10 (2025) edition; verify whether a newer GenAI edition is current before relying on exact risk identifiers. The original output-barrier table listed an LLM-judge groundedness check next to schema validation without a latency distinction; treat that as asynchronous or sampled by default, not an inline barrier. Guardrails are probabilistic and bypassable, so they complement but never replace authentication, authorization, and approval enforcement.

## 6. Practical application

Add three inline checks to an existing endpoint: schema validation with one repair retry, citation membership against retrieved chunk IDs, and a secret-pattern regex on the final text. Then route a 1% sample to an asynchronous groundedness judge.

```python
# Pseudocode:
# 1. Validate parsed JSON against the Pydantic model.
# 2. Reject any citation whose ID is not in this_turn_retrieved_ids.
# 3. Scan output for key-like patterns; log and block on match.
# 4. Emit a sampled event for asynchronous LLM-judge scoring.
```

A correct result blocks a fabricated citation, blocks an echoed API key, retries a schema failure once, and records a judge sample without adding latency to the live request. A failing result judges every response synchronously, exposes tokens before validation, or trusts the schema as a truth guarantee.

## Key takeaways

- Guardrails are layered checkpoints at input, data, output, action, and monitoring; each covers what earlier layers miss.
- Map controls explicitly to OWASP LLM Top 10 risks rather than treating a safety prompt as a control [2].
- Keep inline guards deterministic and millisecond-fast; move LLM judges to sampled or asynchronous paths and handle streaming limitations explicitly.
- Output schemas guarantee shape only; validate citations, numbers, dates, and secrets in code.
- Action tools require read-only defaults, role allowlists, confirmation with arguments shown, idempotency keys, audit logs, and a kill switch.
- Guardrails are probabilistic and bypassable; authentication, authorization, and human approval remain the enforced boundaries.
- Start a pilot with the minimum set: SSO and roles, ACL pre-filter, untrusted-data wrapping, schema plus citations, secret scan, moderation, confirmed writes, limits, traces, and weekly review.

## Chapter exam

Pass bar: answer all questions without notes or AI, and score at least 6/8 before continuing to Chapter 06. Practice the drills in [[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00_Study_Plan]].

### Question 1
Why should output groundedness judged by an LLM not run inline by default?

> [!success]- Show solution
> **Answer:** It adds model latency and cost to every request and conflicts with streaming, so it belongs on a sampled or asynchronous path.
>
> **Why:** Guardrails must stay millisecond-fast deterministic checks; sampled LLM judges measure quality without breaking the response budget.

### Question 2
What are the five guardrail checkpoints?

> [!success]- Show solution
> **Answer:** Input, data or retrieval, output, action, and monitoring barriers.
>
> **Why:** Each checkpoint covers a distinct failure mode: abuse, poisoned context, unsafe output, side effects, and silent drift.

### Question 3
A structured output passes JSON schema validation. Why is that not enough?

> [!success]- Show solution
> **Answer:** Schema guarantees only shape; fabricated citations, wrong numbers, or leaked secrets can still satisfy the schema.
>
> **Why:** Truth and safety checks such as citation membership, numeric sanity, and secret scanning must validate content in code.

### Question 4
Which controls make an action tool safe to expose to a chatbot?

> [!success]- Show solution
> **Answer:** Read-only defaults, role-based allowlists, explicit human confirmation with arguments shown, idempotency keys, audit logging, and a kill switch.
>
> **Why:** Agent actions have real-world side effects, so confirmation and scoping enforce boundaries that prompts cannot.

### Question 5
A streamed answer begins with a fabricated citation that is only detected after the full response arrives. What are the two design options and one drawback of each?

> [!success]- Show solution
> **Answer:** Option 1: buffer the response until deterministic checks complete, then release — drawback is higher time-to-first-token and perceived latency. Option 2: stream tokens and run post-generation checks asynchronously, flagging or retracting through a later workflow — drawback is that the wrong answer was briefly visible and the retraction must be reliable.
>
> **Why:** Streaming trades output safety timeliness for latency; deterministic inline checks such as citation membership should run on citations as they form or before finalizing, and semantic judges stay async.

### Question 6
Map this incident to an OWASP LLM risk and two controls: a model reads a public web page containing hidden text and immediately calls a delete API without user confirmation.

> [!success]- Show solution
> **Answer:** Primarily LLM06 Excessive Agency combined with LLM01 Prompt Injection (indirect). Controls: treat retrieved web content as untrusted data and prevent it from authorizing tools, and enforce action barriers — read-only default, tool allowlist, human confirmation with shown arguments, idempotency key, and audit log before any delete call.
>
> **Why:** Injection is the delivery mechanism, while excessive agency is the missing permission boundary that let data-triggered actions execute.

### Question 7
You are asked to pick the minimum guardrail set for a company pilot chatbot that reads internal runbooks and can open tickets. List six controls and the checkpoint each belongs to.

> [!success]- Show solution
> **Answer:** (1) SSO plus role check on every request — input barrier; (2) ACL pre-filter in retrieval — data barrier; (3) untrusted-content wrapping and reminder — data barrier; (4) strict output schema plus citation membership check and secret scan — output barrier; (5) ticket creation tool behind explicit confirmation with arguments shown and audit log — action barrier; (6) per-user token and rate limits plus full traces and weekly failure review — input/monitoring barriers.
>
> **Why:** The pilot spans all five checkpoints: identity and limits at input, scoping at data, verification at output, confirmation at action, and measurement at monitoring.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Primary book treatment of production guardrails, human feedback, and safety architecture.

[2] OWASP (2025). *OWASP Top 10 for LLM Applications (2025).* https://owasp.org/www-project-top-10-for-large-language-model-applications/ — Canonical risk catalogue for LLM01–LLM10 and associated mitigation categories.

[3] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Defines reference-free RAG metrics such as faithfulness and answer relevance used in sampled judging.

[4] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Shows LLM judges must themselves be validated against human preference labels.

[5] Noah Shinn, Federico Cassano, Edward Berman et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* arXiv:2303.11366. https://arxiv.org/abs/2303.11366 — Demonstrates bounded self-reflection loops for agent improvement.

**Next chapter:** continue to [[AI/01_Courses/AI_Platform_Engineering/06_Observability_And_Continual_Improvement|06 — Observability and continual improvement]], where guardrail events and failures become traces, metrics, and regression cases.
