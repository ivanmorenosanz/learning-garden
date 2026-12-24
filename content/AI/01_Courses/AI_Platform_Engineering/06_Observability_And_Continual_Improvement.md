---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen (2025), AI Engineering: Building Applications with Foundation Models, Ch. 10"
  - "OpenTelemetry — Generative AI semantic conventions"
  - "Es et al., Ragas: Automated Evaluation of Retrieval Augmented Generation (2023), arXiv:2309.15217"
  - "Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (2023), arXiv:2306.05685"
  - "Shankar et al., Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences (2024), arXiv:2404.12272"
  - "Cohen, A Coefficient of Agreement for Nominal Scales (1960)"
  - "Rogan & Gladen, Estimating Prevalence from the Results of a Screening Test (1978)"
  - "Langfuse — Data model and OpenTelemetry integration"
  - "Anthropic — Demystifying Evals for AI Agents"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00 — Study plan]]"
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
updated: 2026-12-24
---

# 06 — Observability and continual improvement

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Theme: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering#Theme 2 — Secure, cheap, and observable operations|Theme 2 — Secure, cheap, and observable operations]] · Prev: [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|05 — Guardrails and safety]] · Next: none

> [!abstract] Abstract
> Foundation-model applications can return HTTP 200 with fluent text and still be wrong, so observability must make failures visible at the level of a single trace and of a sampled population, then feed them back into evaluation and improvement [1]. Traces follow OpenTelemetry Generative AI semantic conventions for model, token usage, operation, and request context while adding application fields such as prompt version, index version, and cache hit flags; metrics aggregate latency, spend, cache share, quality, and security signals. Offline golden-set gates block regressions before deploy, while online sampled judges score reference-free faithfulness and relevance against retrieved context [2] and user feedback [3]. Because LLM judges are imperfect, binary judges are calibrated against human labels using directional true-positive and true-negative rates with the Rogan-Gladen correction [4][5], while Cohen's kappa measures human inter-annotator agreement rather than judge accuracy [6]. This chapter covers the three observability pillars, alerts, offline and online evaluation, privacy-safe logging, and the weekly improvement flywheel.

**In one sentence:** An LLM application fails silently, so observability turns a vague complaint into an inspectable trace, an alertable metric, and an evaluation case that prevents recurrence.

**If you remember only one thing:** Metrics tell you that something is wrong, traces tell you why, and only a closed loop that turns every escaped failure into a regression test prevents the same defect from returning.

> [!info] New to LLM observability?
> A hospital monitors a patient with both a dashboard of vital-sign averages across the ward (metrics) and a detailed chart for one patient's visit (trace). The average heart rate looks fine until one patient's chart shows a missed dose at 14:02. Observability for an LLM application works the same way: aggregate dashboards detect anomalies, but a per-request trace shows which retrieved chunk, rewritten query, tool call, or prompt version produced the bad answer.

## 1. Three pillars adapted to LLM systems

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

Minimum span attributes follow the OpenTelemetry GenAI conventions plus your own fields: system, request and response model, input and output token usage, operation name, prompt version, retrieval index version, cache hit flag, pseudonymized user ID, session ID, and tenant [1].

```mermaid
flowchart TB
    REQ["Chat request"] --> AUTH["span auth.validate_token"]
    AUTH --> ROUTE["span router.classify"]
    ROUTE --> CACHE["span cache.lookup exact + semantic"]
    CACHE --> RET["span retriever.hybrid_search + rerank"]
    RET --> TOOL["span tool.call"]
    TOOL --> GEN["span generation.answer<br/>model · tokens · cost · prompt.version"]
    GEN --> VAL["span guardrail.output_validation"]
    VAL --> FB["span score.user_feedback"]
    FB --> TRACE[("Trace store (pseudonymized)")]
    TRACE --> METRICS["Metrics and alerts"]
    TRACE --> JUDGE["Sampled online judge"]
```

*Figure 1: Request trace tree feeding metrics and sampled online evaluation. Each stage emits a span with cost, version, and outcome attributes [1].*

> [!question]- Think first: The metric dashboard shows daily token spend doubled at 09:00, while latency and error rate are unchanged. Which span attribute do you inspect first in a sampled trace, and what are two likely causes?
> **Solution:** Inspect the generation span's token usage, prompt version, and retrieved-chunk count alongside cache hit flags. Likely causes are a prompt version that broke the static prefix (prompt-cache hits dropped), or retrieval returning many more chunks after a reindex; either multiplies input tokens per request while latency stays similar.

## 2. Metrics and alerts that earn their keep

Group metrics into latency, cost, caching, quality, behavior, reliability, and security. For example, track p95 time to first token, end-to-end latency, daily spend, prompt-cache share, online faithfulness, citation validity, escalation rate, tool error rate, and denied access attempts. Alert on a daily cost anomaly above 1.5 times the seven-day median, an error spike above 2% for ten minutes, a latency SLO breach, a quality drop below the agreed faithfulness threshold over a sample, and any secret leak or canary exposure.

| Metric group | Example metrics | Alert rule example | Primary diagnosis path |
| --- | --- | --- | --- |
| Latency | p95 TTFT, end-to-end p95 | SLO breach for 10 min | Generation and rerank spans |
| Cost | Daily spend, tokens per request | Daily spend > 1.5× 7-day median | Token usage per span, cache share |
| Caching | Prompt-cache share, exact/semantic hit rate | Prompt-cache share < 0.6 after warm-up | Static prefix change |
| Quality | Online faithfulness, citation validity | Faithfulness below agreed threshold on sample | Low-score trace review |
| Behavior | Escalation rate, abstention rate, tool use | Sudden shift in escalation share | Router and verifier spans |
| Reliability | Error rate, timeout rate, tool failures | Error rate > 2% for 10 min | Component error spans |
| Security | Moderation blocks, denied access, canaries | Any secret leak or canary exposure | Security trace with redacted repro |

*Table 1: Observability metric groups, example alert rules, and the trace path used to diagnose each anomaly.*

## 3. Offline gates and online judges

Offline evaluation runs a golden dataset before deploy and blocks regressions. Online evaluation scores a sample of live traces with reference-free judges such as faithfulness between answer and context and answer relevance between answer and question, plus explicit user feedback [2][3].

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

*Figure 2: Closed evaluation loop. Offline golden-set metrics gate deploys; online sampled judges and user feedback produce failure buckets that add cases back to the golden set [2][3].*

When calibrating a binary LLM judge against human labels, validate it with directional true positive rate and true negative rate and apply the Rogan-Gladen correction to estimate true error rates. Let $\text{TPR} = P(\hat{Y}=1 \mid Y=1)$ and $\text{TNR} = P(\hat{Y}=0 \mid Y=0)$ be the judge's sensitivity and specificity, and let $p_{\text{obs}} = P(\hat{Y}=1)$ be the observed positive rate. Then the corrected true positive rate is

$$\hat{\theta} = \frac{p_{\text{obs}} + \text{TNR} - 1}{\text{TPR} + \text{TNR} - 1}$$

Symbol legend: $\hat{\theta}$ is the estimated true prevalence of positive (failing or passing, depending on label orientation) items, $p_{\text{obs}}$ is the judge's observed positive rate on the sample, $\text{TPR}$ and $\text{TNR}$ are measured against human labels, and the denominator becomes small when the judge is near-uninformative.

> [!note] Worked numerical example
> A binary judge is validated on human-labeled items with $\text{TPR} = 0.90$ and $\text{TNR} = 0.80$. On a production sample its observed pass rate is $p_{\text{obs}} = 0.70$. Then $\hat{\theta} = (0.70 + 0.80 - 1)/(0.90 + 0.80 - 1) = 0.50/0.70 \approx 0.714$. Treating the raw $0.70$ as truth understates the corrected $0.714$ because the judge's imperfect specificity shifts the observed rate.

Cohen's kappa measures agreement between human annotators and is not a judge-validation metric [4][6]. The full treatment lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]].

> [!question]- Think first: A judge has TPR = 0.95 and TNR = 0.60, and the observed pass rate in production is 0.85. Would you ship a gate that blocks deploys whenever the judge reports below 0.80?
> **Solution:** No. With such low specificity the judge carries substantial false-positive bias; the corrected estimate uses $\hat{\theta} = (0.85 + 0.60 - 1)/(0.95 + 0.60 - 1) = 0.45/0.55 \approx 0.818$, and because TNR is weak the threshold must be set on calibrated corrected estimates or the judge improved first. A gate on raw uncalibrated judge output can block good deploys or pass bad ones.

## 4. Logging, privacy, and retention

Logs contain user data. Redact secrets before logging, restrict access to the observability backend, encrypt at rest, and set retention by data class. Sample successful requests while logging 100% of errors and security blocks during a pilot. Never log access tokens or API keys.

| Data class | Log policy | Retention | Access control |
| --- | --- | --- | --- |
| Access tokens, API keys, secrets | Never log | N/A | Blocked by scrubber |
| Raw prompts and responses | Redacted or hashed; sampled | Short, policy-bounded | Restricted analyst role |
| Tool arguments and results | Redacted before span export | Short | Incidents and audit only |
| Trace metadata and metrics | Pseudonymized user/session IDs | Longer aggregate window | Platform team |
| Security blocks and errors | 100% during pilot | Per incident policy | Security reviewers |

*Table 2: Privacy-safe logging policy by data class for LLM observability pipelines.*

## 5. The weekly improvement flywheel

Every week, thirty minutes: filter traces for thumbs-down, low faithfulness, abstentions, and tool errors; classify each failure as a documentation gap, retrieval miss, prompt issue, tool or data gap, or policy refusal; add the failure to the regression dataset; re-run evaluations; and deploy through a canary. Most quality failures in internal assistants trace back to missing or outdated source documents, which is why the first fix is usually the smallest one that improves the corpus.

> [!question]- Think first: Online faithfulness drops below 0.85 over 100 samples, while error rate and latency are flat. What should you inspect first?
> **Solution:** Inspect a sample of low-faithfulness traces to see whether retrieval changed, documents were updated, a prompt version shipped, or a judge rubric drifted. The metrics point to quality; the traces identify the failing stage.

Before fixing dashboard thresholds or judge metrics, check the metric-definition caveats below.

> [!warning] Technical rigor note
> Golden-set sizing guidance varies across sources: start with 20–50 real logged queries, then grow toward 100–200 as the suite matures. The original chapter's tip described the evaluation course as covering "Cohen's κ and Rogan-Gladen correction"; kappa belongs to human inter-annotator agreement, while judge validation uses TPR/TNR with the Rogan-Gladen correction. Observability tool names and OpenTelemetry GenAI attribute names may still evolve; verify the current semantic conventions before pinning dashboards or alerts.

## 6. Practical application

Instrument one request end to end with OTel spans and print the trace tree. Then define one golden-set gate in CI and one weekly failure-review query.

```text
Checklist:
1. Create spans for auth, router, cache lookup, retrieval, rerank, generation, validation.
2. Attach prompt.version, retrieval.index_version, token usage, cache.hit.
3. Add CI job that runs the golden set and fails under thresholds.
4. Add weekly query for negative feedback and low-faithfulness traces.
```

A correct result reproduces a single request timeline, shows token and cost attributes on the generation span, and links a failure trace to a new regression test. A failing result logs full prompts without redaction, has no prompt version on traces, or treats an LLM judge score as automatically trusted.

## Key takeaways

- Traces are the primary artifact for LLM diagnosis; metrics detect anomalies and point you to the trace to inspect.
- Follow OpenTelemetry GenAI conventions for model, token, and operation attributes, and add prompt version, index version, cache hit, and tenant fields.
- Alert on actionable anomalies: daily cost above 1.5× the seven-day median, error spikes, SLO breaches, quality drops, and secret leaks.
- Offline golden-set gates block regressions; online sampled judges and user feedback turn live failures into new regression cases [2][3].
- Calibrate binary LLM judges with TPR/TNR and the Rogan-Gladen correction; kappa is for human agreement, not judge accuracy [4][5][6].
- Log 100% of errors and security blocks during a pilot, sample normal traffic, redact secrets, and bound retention by data class.
- Run a weekly failure flywheel that fixes the smallest cause — usually a document gap — and adds every escaped failure to the regression set.

## Chapter exam

Pass bar: answer all questions without notes or AI, and score at least 6/8 to complete the course. Practice the drills in [[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00_Study_Plan]].

### Question 1
Why is a trace the primary observability artifact for an LLM app?

> [!success]- Show solution
> **Answer:** Metrics only reveal that a metric moved; the trace shows the exact rewrite, retrieved chunks, tool result, and model version responsible.
>
> **Why:** LLM failures span multiple stages with high variance, so stage-level attributes are required for diagnosis.

### Question 2
How does one calibrate a binary LLM judge, and why is Cohen's kappa the wrong tool for that?

> [!success]- Show solution
> **Answer:** Measure directional true positive rate and true negative rate against human labels, then apply the Rogan-Gladen correction; kappa measures agreement between human annotators, not judge accuracy.
>
> **Why:** A judge's errors are asymmetric, so TPR and TNR capture its bias and correction estimates true error rates.

### Question 3
Why must the failure flywheel feed the regression dataset?

> [!success]- Show solution
> **Answer:** Promoting every escaped failure into a golden case ensures the same defect is caught automatically on future prompt, model, or data changes.
>
> **Why:** Without regression coverage, fixes drift and the same class of failure re-enters production after the next change.

### Question 4
Which request data must never be logged?

> [!success]- Show solution
> **Answer:** Access tokens, API keys, and other credentials; prompts and responses should be redacted, sampled, and access-controlled.
>
> **Why:** The observability backend becomes a high-value store of user and system data and must be treated as a tier-one system.

### Question 5
Compute the Rogan-Gladen corrected true rate when a judge has TPR = 0.90, TNR = 0.75, and observed positive rate 0.60. Is the judge informative enough to use?

> [!success]- Show solution
> **Answer:** $\hat{\theta} = (0.60 + 0.75 - 1)/(0.90 + 0.75 - 1) = 0.35/0.65 \approx 0.538$. It is usable only with caution: TPR and TNR are moderate, so the denominator is 0.65 and sampling variance is amplified; validate on a larger human-labeled set and consider improving the rubric or model before relying on it for gating.
>
> **Why:** The correction inflates noise when sensitivity plus specificity minus one is small, which is why judge validation needs enough labeled examples and explicit TPR/TNR reporting.

### Question 6
Latency and error rate are flat, but p95 time to first token rose from 0.9 s to 2.3 s after a deployment. List three trace or metric checks to isolate the cause.

> [!success]- Show solution
> **Answer:** (1) Compare prompt-cache share before and after deploy — a broken static prefix forces full-prefix prefill; (2) inspect the router span for a shift to the frontier tier or reasoning model; (3) compare retrieval/rerank span durations and chunk counts for a larger context or slower index. Also check whether output token caps changed.
>
> **Why:** TTFT is driven by prefill length, cache hits, and model tier; per-span timing and version attributes separate these causes.

### Question 7
A weekly review finds 14 thumbs-down traces: 8 cite an outdated onboarding runbook, 3 hit a retrieval miss on a new product, and 3 are wrong tool arguments. Prioritize fixes and what each becomes in the regression set.

> [!success]- Show solution
> **Answer:** First fix the 8 outdated-runbook failures by updating the source document and reindexing; add 3–5 representative questions as golden cases expecting updated guidance. Next fix the 3 retrieval misses by adding the new product documentation and checking chunking/embedding; add their queries as retrieval golden cases. Last fix the 3 tool-argument failures with schema/validation or prompt/tool changes; add those scenarios to the regression suite with expected tool arguments.
>
> **Why:** Documentation gaps are usually the largest and cheapest failure bucket; each bucket adds a targeted regression case so future prompt, model, index, or tool changes are caught automatically.

### Question 8
Design the minimum span attributes for a generation span that an on-call engineer needs to debug cost and version regressions.

> [!success]- Show solution
> **Answer:** Include `gen_ai.system`, request and response model identifiers, input and output token counts (split cached tokens if available), operation name, prompt version, retrieval index version, cache hit flag, cost estimate, latency, finish reason, pseudonymized tenant and user/session IDs, and status/error code; never include raw tokens or secrets.
>
> **Why:** Cost regressions require token counts, cache flag, model, and prompt/index versions to correlate spend with changes; pseudonymous identifiers preserve privacy while enabling per-tenant triage.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Primary book treatment of AI engineering architecture, production feedback, and monitoring.

[2] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Defines reference-free RAG metrics such as context recall, context precision, faithfulness, and answer relevancy.

[3] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — Characterizes LLM-as-a-judge agreement and biases that require calibration against human labels.

[4] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Establishes aligning and validating LLM judges against human preference labels.

[5] Walter J. Rogan, Beth Gladen (1978). *Estimating Prevalence from the Results of a Screening Test.* American Journal of Epidemiology, 107(1), 71–76. — Provides the imperfect-test correction used to estimate true error rates from a calibrated binary judge.

[6] Jacob Cohen (1960). *A Coefficient of Agreement for Nominal Scales.* Educational and Psychological Measurement, 20(1), 37–46. — Defines Cohen's kappa for inter-annotator agreement rather than judge validation.

**Next chapter:** you have completed the six platform chapters; return to [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] or start the study ladder in [[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00_Study_Plan]].
