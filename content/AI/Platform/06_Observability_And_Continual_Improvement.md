---
tags: [ai, observability, opentelemetry, langfuse, evaluation, metrics, learning]
created: 2026-10-30
updated: 2026-12-21
source:
  - https://opentelemetry.io/docs/specs/semconv/gen-ai/
  - https://langfuse.com/docs/observability/data-model
  - https://langfuse.com/integrations/native/opentelemetry
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/
---

# 06 — Observability & Continual Improvement ("Observabilidad")

> Up: [[AI/Platform/Platform|AI Platform index]] · Previous: [[AI/Platform/05_Guardrails_And_Safety|05 — Guardrails & safety]]

An LLM app fails **silently**: the API returns 200, the answer is fluent, and it is wrong. Observability is the step that turns "the bot said something weird yesterday" into a trace you can inspect, a metric you can alert on, and an eval case that prevents recurrence.

---

## 1. The Three Pillars, Adapted to LLMs

| Pillar | Classic meaning | LLM-specific content |
|---|---|---|
| **Traces** | One distributed request tree | Every step of one chat turn: auth → rewrite → retrieval → rerank → tool calls → generation → validation |
| **Metrics** | Aggregated numbers over time | Latency (TTFT, p95), tokens, cost, cache hit rate, error rate, moderation blocks, feedback |
| **Logs** | Structured event records | Audit trail (who asked what, which tool ran, approval), redacted prompts/responses, security events |

> [!tip] The trace is the primary artifact
> Metrics tell you *that* something is wrong. Only a trace tells you *why*: which query was rewritten, which chunks were retrieved with which scores, which tool returned an error, which model version answered.

---

## 2. Anatomy of One Trace

```text
Trace: chat_turn  (trace_id=8f3a…, user=u123, session=s45, tenant=Tenant-A, prompt=system@2026-10-30.1)
├── span auth.validate_token              (4 ms)   roles=[Chat.Viewer]
├── span router.classify                  (35 ms)  intent=kpi  complexity=simple
├── span cache.lookup (exact)             (2 ms)   miss
├── span cache.lookup (semantic)          (12 ms)  miss (best=0.71)
├── retriever.hybrid_search               (28 ms)  dense+bm25, filter=allowed_groups
│     └── attributes: index_version=2026-10-29, top_ids=[…], rrf_scores=[…]
├── reranker.cross_encoder                (96 ms)  top_k_scores=[0.94, 0.88, …]
├── tool.call mcp.kpi.get_monthly_kpi_summary (68 ms) args={tenant:Tenant-A,kpi:NamedUsers,month:2026-09}
├── generation.answer                     (1,420 ms) model=gpt-4o tokens_in=1850 tokens_out=240 cost=$0.0081
├── guardrail.output_validation           (9 ms)   schema=ok citations=ok dlp=ok
└── score.user_feedback                   thumbs_up=1
```

Minimum attributes per span (OpenTelemetry **GenAI semantic conventions** + your own):
- `gen_ai.system`, `gen_ai.request.model`, `gen_ai.response.model`
- `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`
- `gen_ai.operation.name` (`chat`, `embeddings`, `execute_tool`)
- `prompt.version`, `retrieval.index_version`, `cache.hit`, `user.id` (pseudonymized), `session.id`, `tenant`

OpenTelemetry exports OTLP; **Langfuse** (self-hosted), Arize Phoenix, LangSmith, or Grafana Tempo/Jaeger can receive it. Langfuse maps `gen_ai.*` spans into generations with tokens/cost automatically.

---

## 3. Metrics Catalogue

| Category | Metric | Definition | Target / alert |
|---|---|---|---|
| **Latency** | TTFT p50/p95 | Request → first streamed token | p95 < 2 s |
| | End-to-end p95 | Request → final token | < 6 s (RAG), < 8 s (multi-tool) |
| **Cost** | Cost per request | Tokens × price + tools | Trend down after caching |
| | Daily/monthly spend | Sum | Alert at 80% of budget |
| | Tokens in/out | `usage` fields | — |
| **Caching** | Prompt-cache hit share | `cached_tokens / prompt_tokens` | ≥ 60–80% |
| | Exact/semantic hit rate | hits / requests | 10–40% / 5–25% |
| **Quality** | Faithfulness (groundedness) | Claims supported by context | ≥ 0.95 |
| | Context Recall / Precision | Retrieval quality | ≥ 0.85 / ≥ 0.80 |
| | Abstention rate | "not found" share | Track; spikes = docs/index issue |
| | Citation validity | Citations that exist in retrieved set | 100% |
| **Behaviour** | Containment / deflection | Resolved without human | Rising |
| | Escalation rate (cheap→frontier) | Escalations / cheap calls | 10–35% |
| | Thumbs up/down | Explicit feedback | ≥ 70% positive |
| **Reliability** | Error rate | 429/5xx/timeouts surfaced | < 0.5% |
| | Tool error rate | MCP/tool failures | < 1% |
| | Guardrail block rate | Moderation/injection blocks | Track anomalies |
| **Security** | Denied-access attempts | 401/403 per user | Alert on spikes |
| | DLP hits | Secrets/PII blocked in output | Alert immediately |

---

## 4. Logging, Privacy & Retention

| Data | Log it? | Rules |
|---|---|---|
| User question | Yes (pseudonymized user ID) | Redact PII if required; restrict access |
| Retrieved chunk IDs + scores | Yes | Essential for debugging retrieval |
| Tool calls + arguments | Yes | Redact secrets; audit writes separately |
| Model output | Yes (sampled or full) | Contains user data; encrypt at rest |
| Access tokens / API keys | **Never** | Strip before any logging |
| Full prompts | Sampled (e.g. 10–20%) | Storage cost + privacy |

- **Sampling:** log 100% of errors/blocks, 10–20% of successful requests (or 100% in the pilot).
- **Retention:** e.g. 90 days for traces, 1 year for audit events, configurable per data class.
- **Access control:** traces contain confidential content — treat the observability backend as a Tier-1 system.

---

## 5. Evals: Offline Gates + Online Judges

```mermaid
flowchart LR
    subgraph Offline["Offline (CI / Nightly)"]
        G[Golden dataset<br/>50–200 Q&A] --> RUN[Run pipeline]
        RUN --> RAGAS[RAGAS: Context Recall · Precision<br/>Faithfulness · Answer Relevancy]
        RAGAS --> GATE{Thresholds met?}
        GATE -->|no| BLOCK[Block deploy]
        GATE -->|yes| SHIP[Deploy / canary]
    end
    subgraph Online["Online (Production)"]
        LIVE[Live traces] --> JUDGE[LLM-as-judge sample<br/>faithfulness + relevance]
        LIVE --> FB[Thumbs / comments]
        JUDGE & FB --> BUCKET[Failure buckets<br/>docs · retrieval · prompt · tool · data gap]
        BUCKET --> G
    end
```

- **Offline:** run the full golden set on every prompt/model/chunking change; block deploys on regression (see [[AI/RAG/05_RAG_Evaluation_And_Security|RAG 05]]).
- **Online:** score a sample of live traces with reference-free judges (faithfulness, answer relevancy), plus user feedback.
- **Capability vs. regression suites** (Anthropic): regression must stay ~100%; capability evals are the hill you climb.
- **Promote failures into the dataset:** every thumbs-down or bad trace becomes a new golden case.

> [!tip] Deep dive: full AI Agent Evaluation mastery course
> For a complete production track on evaluating multi-turn, tool-using agents — error analysis, deterministic and outcome graders, calibrated LLM-as-a-judge (Cohen's κ and Rogan-Gladen correction), `pass@k` vs. `pass^k`, isolated harnesses, CI/CD Swiss Cheese gates, and red-teaming — see **[[AI/Agent_Evaluation/Agent_Evaluation|AI Agent Evaluation Mastery Course]]**.

---

## 6. Dashboards & Alerts That Earn Their Keep

| Dashboard | Panels |
|---|---|
| **Service health** | Request rate, error rate, p50/p95 latency, 429s, tool failures |
| **Cost** | Daily spend, cost per request, tokens in/out, prompt-cache share, top spenders |
| **Quality** | Faithfulness (online judge), thumbs ratio, abstention rate, citation validity |
| **Security** | Auth failures, denied tenants, DLP blocks, moderation blocks, injection detections |
| **Adoption** | Active users, questions/day, top topics, containment rate |

Alerts (route to Teams/Telegram/PagerDuty):
1. **Cost anomaly** — daily spend > 1.5× 7-day median.
2. **Error spike** — 5xx/429 > 2% for 10 min.
3. **Latency SLO breach** — p95 > 10 s for 15 min.
4. **Quality drop** — online faithfulness < 0.85 over 100 samples.
5. **Security** — any DLP hit or canary-token exposure (immediate).

---

## 7. The Improvement Flywheel (Weekly, 30 Minutes)

1. Filter traces: thumbs-down, low faithfulness, abstentions, tool errors.
2. Classify each failure:
   - **Doc gap** → write/fix the source document (most common!)
   - **Retrieval miss** → fix chunking/hybrid/reranker, add the question to the golden set
   - **Prompt issue** → adjust system prompt, bump version, re-run evals
   - **Tool/data gap** → add or fix an MCP tool
   - **Policy refusal** → adjust scope rules
3. Add the failure to the regression dataset.
4. Re-run evals and deploy through the canary.

That loop is what separates a demo from a system that improves every week.

## Sources

- [OpenTelemetry — Generative AI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Langfuse — Data model (traces, observations, sessions, scores)](https://langfuse.com/docs/observability/data-model)
- [Langfuse — OpenTelemetry integration](https://langfuse.com/integrations/native/opentelemetry)
- [Anthropic — Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [RAGAS — Metrics](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/)
