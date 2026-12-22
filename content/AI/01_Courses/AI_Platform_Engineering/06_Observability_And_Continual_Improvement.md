---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "OpenTelemetry — Generative AI semantic conventions"
  - "Langfuse — Data model (traces, observations, sessions, scores)"
  - "Langfuse — OpenTelemetry integration"
  - "Anthropic — Demystifying Evals for AI Agents"
  - "RAGAS — Available metrics"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]"
tags:
  - ai
  - ai-engineering
  - course
  - observability
  - opentelemetry
  - evaluation
created: 2026-12-22
updated: 2026-12-22
---

# 06 — Observability and Continual Improvement

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] · Prev: [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|05 — Guardrails and safety]] · Next: none

**In one sentence:** An LLM application fails silently, so observability turns a vague complaint into an inspectable trace, an alertable metric, and an evaluation case that prevents recurrence.

## Chapter objective

By the end of this chapter you will be able to:

- Instrument traces, metrics, and logs for an LLM request using OpenTelemetry GenAI semantic conventions.
- Read one full trace from authentication through retrieval, generation, validation, and feedback.
- Choose alerts that catch cost, error, latency, quality, and security regressions.
- Run offline evaluation gates and online sampled judges, and explain how judge calibration works.
- Close the improvement loop from a failure bucket to a document, prompt, retrieval, or tool fix.

## Prerequisites

- Completed [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|Chapter 05 — Guardrails and safety]].
- Read [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]] for full telemetry attribute tables, metrics catalog, and dashboards.
- Read [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]] for judge design, human agreement, and TPR/TNR calibration.
- Read [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]] for evaluation harnesses and layered CI gates.

## Guided walkthrough

A chatbot can return HTTP 200, produce fluent text, and still be wrong. Observability exists to make that failure visible at the level of a single request and a population of requests, then feed it back into evaluation and improvement.

### Key idea 1 — Three pillars adapted to LLM systems

Traces capture one request tree: authentication, query rewrite, retrieval, rerank, tool calls, generation, validation, and feedback. Metrics aggregate latency, tokens, cost, cache hit rate, error rate, moderation blocks, and feedback. Logs hold audit events and redacted prompts or responses under retention policy.

The trace is the primary artifact. Metrics tell you that something is wrong; only a trace tells you why, showing which query was rewritten, which chunks were retrieved with which scores, and which tool failed.

```text
Trace: chat_turn (trace_id=8f3a..., user=u123, session=s45, prompt=system@2026-10-30.1)
├── span auth.validate_token              (4 ms)
├── span router.classify                  (35 ms)  intent=kpi complexity=simple
├── span cache.lookup (exact)             (2 ms)   miss
├── span cache.lookup (semantic)          (12 ms)  miss
├── span retriever.hybrid_search          (28 ms)  index_version=2026-10-29
├── span reranker.cross_encoder           (96 ms)  top scores
├── span tool.call get_monthly_kpi        (68 ms)  args redacted
├── span generation.answer                (1,420 ms) tokens_in=1850 tokens_out=240
├── span guardrail.output_validation      (9 ms)   schema=ok citations=ok
└── span score.user_feedback              thumbs_up=1
```

Minimum span attributes follow the OpenTelemetry GenAI conventions plus your own fields: system, request and response model, input and output token usage, operation name, prompt version, retrieval index version, cache hit flag, pseudonymized user ID, session ID, and tenant.

### Key idea 2 — Metrics and alerts that earn their keep

Group metrics into latency, cost, caching, quality, behavior, reliability, and security. For example, track p95 time to first token, end-to-end latency, daily spend, prompt-cache share, online faithfulness, citation validity, escalation rate, tool error rate, and denied access attempts. Alert on a daily cost anomaly above 1.5 times the seven-day median, an error spike above 2% for ten minutes, a latency SLO breach, a quality drop below the agreed faithfulness threshold over a sample, and any secret leak or canary exposure.

### Key idea 3 — Offline gates and online judges

Offline evaluation runs a golden dataset before deploy and blocks regressions. Online evaluation scores a sample of live traces with reference-free judges such as faithfulness between answer and context and answer relevance between answer and question, plus explicit user feedback.

```mermaid
flowchart LR
    subgraph Offline["Offline (CI / Nightly)"]
        G["Golden dataset"] --> RUN["Run pipeline"]
        RUN --> RAGAS["Context Recall · Context Precision<br/>Faithfulness · Answer Relevancy"]
        RAGAS --> GATE{"Thresholds met?"}
        GATE -->|"no"| BLOCK["Block deploy"]
        GATE -->|"yes"| SHIP["Deploy / canary"]
    end
    subgraph Online["Online (Production)"]
        LIVE["Live traces"] --> JUDGE["Sampled LLM judge"]
        LIVE --> FB["Thumbs / comments"]
        JUDGE & FB --> BUCKET["Failure buckets<br/>docs · retrieval · prompt · tool"]
        BUCKET --> G
    end
```

When calibrating a binary LLM judge against human labels, validate it with directional true positive rate and true negative rate and apply the Rogan-Gladen correction to estimate true error rates. Cohen's kappa measures agreement between human annotators and is not a judge-validation metric. The full treatment lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]].

### Key idea 4 — Logging, privacy, and retention

Logs contain user data. Redact secrets before logging, restrict access to the observability backend, encrypt at rest, and set retention by data class. Sample successful requests while logging 100% of errors and security blocks during a pilot. Never log access tokens or API keys.

### Key idea 5 — The weekly improvement flywheel

Every week, thirty minutes: filter traces for thumbs-down, low faithfulness, abstentions, and tool errors; classify each failure as a documentation gap, retrieval miss, prompt issue, tool or data gap, or policy refusal; add the failure to the regression dataset; re-run evaluations; and deploy through a canary. Most quality failures in internal assistants trace back to missing or outdated source documents, which is why the first fix is usually the smallest one that improves the corpus.

> [!question]- Think first: Online faithfulness drops below 0.85 over 100 samples, while error rate and latency are flat. What should you inspect first?
> Inspect a sample of low-faithfulness traces to see whether retrieval changed, documents were updated, a prompt version shipped, or a judge rubric drifted. The metrics point to quality; the traces identify the failing stage.

## Practical application

Instrument one request end to end with OTel spans and print the trace tree. Then define one golden-set gate in CI and one weekly failure-review query.

```text
Checklist:
1. Create spans for auth, router, cache lookup, retrieval, rerank, generation, validation.
2. Attach prompt.version, retrieval.index_version, token usage, cache.hit.
3. Add CI job that runs the golden set and fails under thresholds.
4. Add weekly query for negative feedback and low-faithfulness traces.
```

A correct result reproduces a single request timeline, shows token and cost attributes on the generation span, and links a failure trace to a new regression test. A failing result logs full prompts without redaction, has no prompt version on traces, or treats an LLM judge score as automatically trusted.

## Active recall

**Question 1:** Why is a trace the primary observability artifact for an LLM app?

> [!info]- Solution
> **Answer:** Metrics only reveal that a metric moved; the trace shows the exact rewrite, retrieved chunks, tool result, and model version responsible.
>
> **Why:** LLM failures span multiple stages with high variance, so stage-level attributes are required for diagnosis.

**Question 2:** How does one calibrate a binary LLM judge, and why is Cohen's kappa the wrong tool for that?

> [!info]- Solution
> **Answer:** Measure directional true positive rate and true negative rate against human labels, then apply the Rogan-Gladen correction; kappa measures agreement between human annotators, not judge accuracy.
>
> **Why:** A judge's errors are asymmetric, so TPR and TNR capture its bias and correction estimates true error rates.

**Question 3:** Why must the failure flywheel feed the regression dataset?

> [!info]- Solution
> **Answer:** Promoting every escaped failure into a golden case ensures the same defect is caught automatically on future prompt, model, or data changes.
>
> **Why:** Without regression coverage, fixes drift and the same class of failure re-enters production after the next change.

**Question 4:** Which request data must never be logged?

> [!info]- Solution
> **Answer:** Access tokens, API keys, and other credentials; prompts and responses should be redacted, sampled, and access-controlled.
>
> **Why:** The observability backend becomes a high-value store of user and system data and must be treated as a tier-one system.

## Further investigation

- Canonical mechanics: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]].
- Evidence and calibration: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]] and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]].
- Labs and runbooks: [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]] and [[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet|Agent Evaluation Cheat Sheet]].
- Cross-domain notes: [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Architecture, Indexing, and SPL Essentials]], [[Self-Hosting/06_Observability_Monitoring_and_Alerting|Observability, Monitoring, and Alerting]], and [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/02_Log_Analytics_And_KQL|Log Analytics and KQL]].

## Technical rigor note

> [!warning] Technical rigor note
> Golden-set sizing guidance varies across sources: start with 20–50 real logged queries, then grow toward 100–200 as the suite matures. The original chapter's tip described the evaluation course as covering "Cohen's κ and Rogan-Gladen correction"; kappa belongs to human inter-annotator agreement, while judge validation uses TPR/TNR with the Rogan-Gladen correction. Observability tool names and OpenTelemetry GenAI attribute names may still evolve; verify the current semantic conventions before pinning dashboards or alerts.
