---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Shreya Shankar and Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 10–11"
  - "Shankar et al. (2024) — Who Validates the Validators? arXiv:2404.12272"
  - "Chip Huyen, AI Engineering (O'Reilly Media, 2025), Ch. 10"
  - "Es et al. (2023) — Ragas: Automated Evaluation of Retrieval Augmented Generation, arXiv:2309.15217"
related:
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]]"
tags:
  - ai
  - ai-engineering
  - observability
  - opentelemetry
  - evaluation
  - trace-eda
  - continual-improvement
created: 2026-12-22
updated: 2026-12-24
---

# Observability, OTel, and Continual Improvement

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#04 — Evaluation, observability, and alignment|Evaluation, observability, and alignment]]

> [!abstract] Abstract
> LLM applications fail silently, so true observability instruments every model call, tool invocation, and retrieval step as structured OpenTelemetry GenAI spans and turns those traces into alerts and evaluation datasets [1]. Shankar et al. show that production trace review, custom interfaces, and validated feature extraction are necessary to discover real failure modes rather than dashboard hypotheses [1][2]. This concept covers the three pillars adapted to LLMs, the MTTD/MTTR/CFR operational metrics, sampling and privacy controls, trace exploratory data analysis, and the weekly improvement flywheel that feeds confirmed failures into the golden set [1][3][4].

**In one sentence:** LLM applications fail silently, so true observability instruments every step with OpenTelemetry GenAI spans, turns traces into alerts and evaluation datasets, and uses disciplined sampling, custom review interfaces, and trace exploratory data analysis to convert raw production data into confirmed failure modes and continual improvement.

**If you remember only one thing:** Metrics tell you that something is wrong; only a trace tells you why. Treat every cluster, correlation, chart, and AI-generated explanation as a hypothesis until you read the underlying traces and confirm a testable criterion holds for 70–80% of a 20-trace sample.

> [!info] New to LLM observability?
> A flight recorder does not fly the plane; it records every control input, sensor reading, and warning so investigators can reconstruct what happened. LLM observability is the flight recorder for agents: without spans and traces, a dropped quality metric tells you something went wrong but never why.

```mermaid
flowchart LR
    P["Production traffic"] --> OT["OTel GenAI spans: chat, tool, retrieval, agent"]
    OT --> M["Metrics + logs + trace store"]
    M --> A["Alerts and dashboards: MTTD, latency, cost, errors"]
    M --> S["Trace sampling: failure, uncertainty, random"]
    S --> UI["Custom review interface + human labels"]
    UI --> EDA["Trace EDA: clusters, outliers, validated features"]
    EDA --> C{"20-trace confirmation holds for 70-80%?"}
    C -->|"Yes"| F["Confirmed failure mode -> golden set + taxonomy"]
    C -->|"No"| UI
    F --> IMP["Weekly improvement flywheel + re-calibration"]
    A --> IMP
    IMP --> P
```
*Figure 1: The observability-to-improvement loop. Spans become traces, sampled traces become human-confirmed failure modes, and confirmed failure modes become regression tasks and judge calibration checks [1][2].*

## 1. Intuition and mental model

A traditional API returns an HTTP 500 when it fails. An LLM app fails silently: the API returns 200, the answer is fluent, and it is wrong. Observability is the step that turns "the bot said something weird yesterday" into a trace you can inspect, a metric you can alert on, and an eval case that prevents recurrence.

Think of three cognitive tools working together. **Telemetry** is the flight recorder: it captures every step of a request — auth, query rewrite, retrieval, rerank, tool calls, generation, validation — with token counts, latency, cost, and tool arguments. **Production monitoring and online judges** are the cockpit warning lights: they notice that latency, cost, error rates, or quality scores moved outside thresholds. **Human review with trace EDA** is the detective's magnifying glass and map: the review interface lets you examine one interaction without mental reconstruction, while exploratory data analysis shows where to point the glass next. Neither the map nor the dashboard tells you the culprit on its own, because a chart marks suspicious neighborhoods, not convictions.

The feedback flywheel ties them together: live traces and user feedback expose failures, failures become golden-dataset cases, offline CI gates block regressions, and every production incident becomes a regression test before its fix ships.

## 2. Internal mechanics (deep dive)

### The three pillars, adapted to LLMs

| Pillar | Classic meaning | LLM-specific content |
|---|---|---|
| **Traces** | One distributed request tree | Every step of one chat turn: auth → rewrite → retrieval → rerank → tool calls → generation → validation |
| **Metrics** | Aggregated numbers over time | Latency (TTFT, p95), tokens, cost, cache hit rate, error rate, moderation blocks, feedback |
| **Logs** | Structured event records | Audit trail (who asked what, which tool ran, approval), redacted prompts/responses, security events |

*Table 1: The three pillars, adapted to LLMs.*

The trace is the primary artifact. Metrics tell you *that* something is wrong; only a trace tells you *why*: which query was rewritten, which chunks were retrieved with which scores, which tool returned an error, which model version answered.

### Monitoring versus observability and the three DevOps metrics

**Monitoring** watches external outputs to detect when something breaks. **Observability** instruments the system so you can infer *why* it broke internally from logs, metrics, and traces without shipping new code.

Three DevOps metrics evaluate observability health:

- **MTTD (Mean Time to Detection):** how fast you notice an issue.
- **MTTR (Mean Time to Response):** how fast you resolve it once noticed.
- **CFR (Change Failure Rate):** percentage of deployments requiring a rollback or hotfix. If high, strengthen pre-deploy evals.

### Anatomy of one LLM/agent trace

A single trace stitches related log events and spans into one end-to-end timeline with step-by-step latency, cost, retrieved documents, tool calls, and the exact failure location.

```text
Trace: chat_turn  (trace_id=8f3a..., user=u123, session=s45, tenant=acme, prompt=system@2026-10-30.1)
├── span auth.validate_token              (4 ms)   roles=[Chat.Viewer]
├── span router.classify                  (35 ms)  intent=kpi  complexity=simple
├── span cache.lookup (exact)             (2 ms)   miss
├── span cache.lookup (semantic)          (12 ms)  miss (best=0.71)
├── retriever.hybrid_search               (28 ms)  dense+bm25, filter=allowed_groups
│     └── attributes: index_version=2026-10-29, top_ids=[...], rrf_scores=[...]
├── reranker.cross_encoder                (96 ms)  top_k_scores=[0.94, 0.88, ...]
├── tool.call mcp.kpi.get_monthly_summary (68 ms)  args={tenant:acme,kpi:NamedUsers,month:2026-09}
├── generation.answer                     (1,420 ms) model=gpt-4o tokens_in=1850 tokens_out=240 cost=$0.0081
├── guardrail.output_validation           (9 ms)   schema=ok citations=ok dlp=ok
└── score.user_feedback                   thumbs_up=1
```

Minimum attributes per span combine **OpenTelemetry GenAI semantic conventions** with your own evaluation context:

- `gen_ai.system`, `gen_ai.request.model`, `gen_ai.response.model`
- `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`
- `gen_ai.operation.name` (`chat`, `embeddings`, `execute_tool`, `invoke_agent`)
- `prompt.version`, `retrieval.index_version`, `cache.hit`, `user.id` (pseudonymized), `session.id`, `tenant`
- For eval harness spans: task ID, trial index, suite version, and run ID (see [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]).

OpenTelemetry exports OTLP; self-hosted Langfuse, Arize Phoenix, LangSmith, Helicone, W&B Weave, or Grafana Tempo/Jaeger can receive it. Langfuse maps `gen_ai.*` spans into generations with tokens and cost automatically. The unified comparison of these platforms lives in the harness atom to avoid divergent tool lists.

Runtime latency metrics appear on the trace and in aggregates: **TTFT** (time to first token, request to first streamed token), **TPOT/TBT** (time per output token / between tokens), and end-to-end time to last token. For agents, also record tool-call counts and order, retrieval result counts and ranks used in the final answer, token counts, and cost per trace so a correct answer that cost ten times expected because the agent looped unnecessarily becomes visible.

### Metrics catalog

Design metrics around specific failure modes you care about rather than vanity scores. Slice by user, release, and prompt version, and correlate with business north stars such as daily active users, session duration, and subscriptions. Combine **spot checks** (sampled requests, expensive judgments) with **exhaustive checks** (every request, usually deterministic rules).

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
| **Behavior** | Containment / deflection | Resolved without human | Rising |
| | Escalation rate (cheap→frontier) | Escalations / cheap calls | 10–35% |
| | Thumbs up/down | Explicit feedback | ≥ 70% positive |
| **Reliability** | Error rate | 429/5xx/timeouts surfaced | < 0.5% |
| | Tool error rate | MCP/tool failures | < 1% |
| | Guardrail block rate | Moderation/injection blocks | Track anomalies |
| **Security** | Denied-access attempts | 401/403 per user | Alert on spikes |
| | DLP hits | Secrets/PII blocked in output | Alert immediately |

*Table 2: Metrics catalog.*

Also track conversational signals: halfway stop rate, average turns per conversation, input/output token lengths, output diversity, invalid JSON rate, refusal rate, and abnormal or adversarial query spikes.

### Logging, privacy, PII, and retention policies

| Data | Log it? | Rules |
|---|---|---|
| User question | Yes (pseudonymized user ID) | Redact PII if required; restrict access |
| Retrieved chunk IDs + scores | Yes | Essential for debugging retrieval |
| Tool calls + arguments | Yes | Redact secrets; audit writes separately |
| Model output | Yes (sampled or full) | Contains user data; encrypt at rest |
| Access tokens / API keys | **Never** | Strip before any logging |
| Full prompts | Sampled (e.g., 10–20%) | Storage cost + privacy |

*Table 3: Logging, privacy, PII, and retention policies.*

- **Sampling:** log 100% of errors and blocks, 10–20% of successful requests (or 100% during a pilot).
- **Retention:** for example, 90 days for traces and 1 year for audit events, configurable per data class.
- **Access control:** traces contain confidential content; treat the observability backend as a Tier-1 system.
- **Log everything, searchable:** model endpoint, model name, sampling settings (`temperature`, `top-p`, `top-k`), prompt template version, raw user query, final prompt, intermediate tool calls and outputs, crashes, and IDs. A 15-minute log delay slows down every incident investigation.
- Before sending traces to an external judge or third-party platform, scrub PII, secrets, and sensitive customer fields, or run the judge inside your own infrastructure under an approved data-processing path.

### Offline and online evaluation feedback flywheel

```mermaid
flowchart LR
    subgraph Offline["Offline (CI / Nightly)"]
        G["Golden dataset<br/>50–200 Q&A"] --> RUN["Run pipeline"]
        RUN --> RAGAS["RAGAS: Context Recall · Precision<br/>Faithfulness · Answer Relevancy"]
        RAGAS --> GATE{"Thresholds met?"}
        GATE -->|"no"| BLOCK["Block deploy"]
        GATE -->|"yes"| SHIP["Deploy / canary"]
    end
    subgraph Online["Online (Production)"]
        LIVE["Live traces"] --> JUDGE["LLM-as-judge sample<br/>faithfulness + relevance"]
        LIVE --> FB["Thumbs / comments"]
        JUDGE --> BUCKET["Failure buckets<br/>docs · retrieval · prompt · tool · data gap"]
        FB --> BUCKET
        BUCKET --> G
    end
```

*Figure 2: The offline and online evaluation flywheel connecting golden datasets, RAG metrics, production judge sampling, and failure buckets [1][4].*

- **Offline:** run the full golden set on every prompt, model, or chunking change; block deploys on regression.
- **Online:** score a sample of live traces with reference-free judges (faithfulness, answer relevancy), plus user feedback.
- **Capability versus regression suites:** regression must stay near 100%; capability evals are the hill you climb. Graduate saturated capability tasks into regression.
- **Promote failures into the dataset:** every thumbs-down or bad trace becomes a new golden case. Sample PII-scrubbed production traces for online LLM judging, grade dimensions with structured rubrics and isolated judge calls, and alert on judge-score drift against a human-calibrated baseline.
- **Guardrails versus evals:** synchronous guardrails sit in the critical path and must be millisecond-fast with `<1%` false positives; asynchronous evals run offline or on sampled production traffic with calibrated judges. Never put a slow LLM judge in the guardrail path (see the harness atom for the full boundary table).

> [!warning] Technical rigor note
> One platform source note describes the deep-dive evaluation course as covering "calibrated LLM-as-a-judge (Cohen's κ and Rogan–Gladen correction)", which conflates two different statistics. Cohen's kappa and related agreement measures (Fleiss' kappa, Krippendorff's alpha) measure agreement between human annotators, not judge correctness. Validating an LLM judge against gold human labels uses directional true-positive and true-negative rates, optionally followed by the Rogan–Gladen prevalence correction (with bootstrap confidence intervals). Also note golden-set sizing varies across source notes: the RAG track suggests 50–100 Q&A, the platform track 50–200, and the agent-evaluation track 20–50 growing to 100–200. Reconcile as a staged lifecycle — start with 20–50 real high-signal cases and grow toward 100–200 as confirmed failure modes accumulate — rather than treating any single range as a fixed law.

### Dashboards and alert thresholds

| Dashboard | Panels |
|---|---|
| **Service health** | Request rate, error rate, p50/p95 latency, 429s, tool failures |
| **Cost** | Daily spend, cost per request, tokens in/out, prompt-cache share, top spenders |
| **Quality** | Faithfulness (online judge), thumbs ratio, abstention rate, citation validity |
| **Security** | Auth failures, denied tenants, DLP blocks, moderation blocks, injection detections |
| **Adoption** | Active users, questions/day, top topics, containment rate |

*Table 4: Dashboards and alert thresholds.*

Alerts route to the on-call channel or pager:

1. **Cost anomaly** — daily spend > 1.5× 7-day median.
2. **Error spike** — 5xx/429 > 2% for 10 minutes.
3. **Latency SLO breach** — p95 > 10 s for 15 minutes.
4. **Quality drop** — online faithfulness < 0.85 over 100 samples.
5. **Security** — any DLP hit or canary-token exposure (immediate).

### Three production drift sources

AI systems silently degrade when any of three things shift:

1. **System prompt changes:** someone edits a shared template or fixes a "typo" that changes behavior.
2. **User behavior changes:** users learn to phrase queries differently over time, shifting input length or intent distributions.
3. **Underlying model changes:** providers silently update model weights behind an unversioned API alias, producing documented benchmark swings between snapshots. Pin versioned snapshots and run automated regression checks.

### The weekly improvement flywheel

1. Filter traces: thumbs-down, low faithfulness, abstentions, tool errors.
2. Classify each failure:
   - **Documentation/data gap** → write or fix the source document (often the most common cause).
   - **Retrieval miss** → fix chunking/hybrid retrieval/reranker, add the question to the golden set.
   - **Prompt issue** → adjust the system prompt, bump the version, rerun evals.
   - **Tool/data gap** → add or fix an MCP tool.
   - **Policy refusal** → adjust scope rules.
3. Add the failure to the regression dataset.
4. Rerun evals and deploy through the canary.

That loop separates a demo from a system that improves every week. Production incidents and sampled traces become minimal reproducible tasks with outcome and transcript graders, added to the regression suite before the fix ships.

### Why custom review interfaces beat generic dashboards

Automated evaluators handle most monitoring, but humans must regularly review a sample of traces to catch evaluator blind spots and keep criteria calibrated as the team's understanding evolves. Spreadsheets are the default because logs export to CSV, yet traces do not fit rows and columns.

Consider a real estate assistant where a user asks, "Find 3-bedroom homes under $600k near downtown and email the top two to my client." The agent makes three tool calls, retrieves six listing documents, reasons about the best matches, and generates a two-paragraph email. In a spreadsheet, all of that lands in one row: the email overflows a cell, tool calls appear as one JSON blob, and retrieved listings as another, forcing three separate acts of mental reconstruction. A custom review interface lays the trace out in the order a reviewer thinks: the query sits at the top, each tool call lives in a collapsible panel with formatted arguments and returns, the email renders like a real email with client name, subject, and body, and a sidebar shows the client persona and retrieved listings. The same review that takes five minutes in a spreadsheet takes about 30 seconds here.

You do not need a large platform to start. Streamlit or Gradio work, an LLM coding assistant can generate a first HTML dashboard served through a lightweight API in minutes, and purpose-built trace review platforms such as Langfuse, Braintrust, Arize Phoenix, Helicone, and W&B Weave may already support the workflow. If you already use an observability platform, start there for a week and write down every friction point — a missing filter, an unreadable JSON blob, a slow page load — because those friction points dictate what to build first.

#### Essential interface elements and usability heuristics

A review interface must show the full trace — input, output, intermediate reasoning, tool calls, and retrievals — while remaining manageable. Collapse less important sections by default and let reviewers expand them with a click. Collect feedback through binary Pass/Fail or thumbs-up/down controls, structured failure-mode tags drawn from your error-analysis taxonomy, and open-ended notes that surface unexpected issues and refine criteria over time.

| Principle | Design implication for LLM review tools |
|---|---|
| Visibility of system status | Show which trace is under review, how many remain, and current feedback status with timely progress indicators |
| Match between system and real world | Use familiar terms from rubrics and evaluation criteria with intuitive mappings |
| User control and freedom | Support Next and Previous navigation, undo, defer, and editable notes; never lock reviewers into a mistake |
| Consistency and standards | Reuse layouts, terminology, and controls across traces and sessions |
| Error prevention | Use distinct labeling controls and require a rationale or structured failure tag when a reviewer marks a Fail |
| Recognition rather than recall | Show predefined failure modes and explanations visually to reduce cognitive load |
| Flexibility and efficiency of use | Provide shortcuts and accelerators for experienced reviewers while keeping the flow intuitive for newcomers |
| Aesthetic and minimalist design | Maximize signal over noise and make inputs and outputs visually distinct |

*Table 5: Essential interface elements and usability heuristics.*

**Keyboard shortcuts are the single highest-leverage speed feature in a review interface.** A reviewer who presses `N` for Next, `F` for Fail, and `T` for Tone Mismatch works two to three times faster than a reviewer clicking through menus. Add shortcuts before investing in any other enhancement; even a minimal set of Next, Pass, Fail, and Defer can double throughput.

Other features improve speed and feedback quality in three categories:

- **Make individual reviews faster:** establish visual hierarchy so final output and key entities dominate the layout, use progressive disclosure so detailed failure tagging appears only after a Fail, and hide secondary panels by default.
- **Collect higher-quality feedback:** support inline span or turn annotation, quick-select feedback templates such as "Tone too casual" or "Missing key fact", and a prominent Defer button for uncertain cases so low-confidence guesses do not pollute the dataset.
- **Help reviewers navigate the dataset:** show contextual metadata such as user segment, agent version, and automated evaluation results inline; filter on product dimensions such as channel; support batch review and bulk actions across clusters; and display progress grouped by key dimensions.

#### Three stages of review interface evolution

The same review task evolves as the team learns what it needs:

1. **Spreadsheet.** Export logs with trace ID, timestamp, truncated user query, client persona, generated email, reviewer notes, and raw tool-call JSON into a spreadsheet. The email is an unformatted wall of text, JSON must be copied into a separate formatter, and reviewers' comments run together. After 10 traces you realize you cannot tell whether listed properties match the budget constraint.
2. **Simple custom UI.** Build a lightweight one-trace-at-a-time interface with user input, persona context, and generated email clearly separated, Good/Bad buttons, optional comments, and Next/Previous navigation. Decisions become faster and feedback becomes structured.
3. **Advanced cluster and bulk-tag interface.** Add intermediate steps such as tool calls and retrieved context, structured failure tags, inline problem highlighting, and related-trace grouping. A cluster view groups emails such as property-focused versus client-focused, and because a trace can belong to multiple clusters, cluster counts can exceed the total trace count. Bulk tagging labels every trace in a cluster with a shared failure mode, while the single-trace view combines client information, full email, predefined failure modes such as Tone Mismatch, Missing Budget, and Hallucinated Feature, free-form notes, hotkeys, and metadata.

For agentic systems, surface operational signals beyond text: number of tool calls, which tools appear and in what order, how many retrieval results returned and whether the agent used them, the rank of retrieval results in the final answer, token counts and cost per trace, and latency breakdowns by step.

#### EvalGen and DocWrangler case studies

**EvalGen** is a lightweight interface for human evaluation of LLM outputs, available as EvalGen v2 inside ChainForge. It displays one output at a time with binary thumbs-up/thumbs-down feedback, open-ended comments, the ability to edit past labels, and a live rubric builder that extracts candidate evaluation criteria from the original prompt and lets reviewers select which apply. It prioritizes traces by LLM judge disagreement: when separate automated evaluators or prompt variants disagree on a verdict, the trace is surfaced for human review — a form of uncertainty sampling. EvalGen's user study surfaced **criteria drift** among human reviewers themselves: annotators refined what correctness and polish meant, revised prior judgments, and added unanticipated failure categories midstream. Review interfaces must therefore support evaluation as an evolving process — revise earlier labels, add new failure categories, update rubrics — because otherwise the first 20 traces' labels no longer match the last 20's, silently corrupting the dataset.

**DocWrangler** is a purpose-built IDE for LLM-powered document processing. You run a prompt over a batch of documents and review outputs one by one, with the original document, generated output, and producing prompt shown side by side. It encourages open coding: quick free-form notes such as "missed the date field" or "ignored second table," faster than formal labeling and still revealing recurring problems. Once enough notes accumulate, its prompt improvement feature takes the current prompt plus accumulated reviewer comments and suggests an updated prompt, presenting both versions side by side for inspection.

> [!question]- Think first: Your reviewers use a spreadsheet that shows only a truncated query and a raw JSON blob of tool calls. You can add exactly one interface improvement this week. What do you add first, and why?
> **Solution:** Add keyboard shortcuts for the minimal loop (Next, Pass, Fail, Defer) together with a layout that separates input, tool calls in collapsible panels, and rendered final output. Shortcuts are the highest-leverage speed feature and can double throughput, while removing mental reconstruction makes each trace reviewable in seconds instead of minutes. Richer tagging, clustering, and analytics come later, after reviewers can process enough traces to discover patterns. Why it matters: review quality depends on seeing enough traces, and speed is the multiplier that makes volume possible.

### Trace sampling strategies for human review

Reviewing every production trace is impossible when systems produce thousands or millions of outputs. Your sampling strategy determines whether human review produces an unbiased quality picture, useful calibration data, or only a pile of obvious failures.

| Strategy | How you select traces | Strength | Blind spot |
|---|---|---|---|
| **Random sampling** | Pick uniformly at random from live traffic | Unbiased estimate of overall quality and the only true baseline for the whole population | Misses rare failure modes and spends reviewer time confirming quality when most outputs are good |
| **Uncertainty sampling** | Pull traces where automated evaluators disagree, score borderline, or flip across repeated runs | Targets ambiguous cases that best reveal where evaluation criteria need tightening | Only as diverse as the evaluator pool is uncorrelated; similar judges disagree on the same examples and leave other failure categories unsampled |
| **Failure-driven sampling** | Pull traces flagged by error signals, thumbs-down, guardrail trips, high retries, or failed checks | Fastest route to understanding known-bad cases and the full trace arc of a failure | High precision and low recall: catches only what existing signals look for, so subtle failures slipping past every check never appear |

*Table 6: Trace sampling strategies for human review.*

Uncertainty sampling borrows from active learning but differs in one important way. Traditional active learning uses a single model's uncertainty, while here you measure **disagreement between multiple automated evaluators**: two different judges, or an LLM judge and a rule-based check. A trace is uncertain when it fails some criteria but passes others, when an LLM judge produces inconsistent results across runs at temperature above zero, or when a code-based evaluator and an LLM judge conflict. Include at least one rule-based evaluator in the pool; if every evaluator is an LLM judge with a similar prompt, they disagree on the same cases and whole failure categories remain unsampled.

Blend all three strategies instead of choosing one. A reasonable starting split is **50% failure-driven, 30% uncertainty-sampled, and 20% random**. Adjust the ratio based on the known failure rate:

- When failures are rare, below about 5%, weight more toward random and uncertainty because failure-driven sampling exhausts known failures quickly.
- When failures are common, above about 20%, weight more toward failure-driven to understand the dominant failure modes.
- Never drop the random portion. It is easy to skip, but it is the only unbiased estimate of overall quality; without it, review sessions overrepresent edge cases and paint a misleadingly pessimistic picture.

### Exploratory data analysis for traces

Exploratory data analysis (EDA) is poking at a dataset to generate hypotheses. John Tukey introduced the term in the 1970s as a counterweight to confirmatory analysis: before you fit a model or run a significance test, you need to know what deserves confirming. For traces, EDA moves you from "something is off" to a sharp, testable description of a failure mode.

#### Clustering as hypothesis generation

Clustering groups traces that share features and can operate on simple metadata or semantic similarity. Metadata clustering might group by client persona such as investor versus first-time buyer; reviewing five investor emails might reveal that four open with a long pleasantry before any properties, exposing a systematic tone problem for clients expecting concise data-driven summaries.

Semantic clustering embeds inputs or outputs and groups them by vector similarity using algorithms such as k-means. A typical pipeline reduces high-dimensional embeddings with UMAP, clusters with HDBSCAN or k-means, and uses an LLM to generate a short summary for each cluster so reviewers can triage and label groups quickly. Reviewing a cluster about affordable condos near good schools might show the agent consistently ignores HOA fees and quotes distance to the nearest school instead of actual school quality — a systematic factual gap fixable with a focused prompt change or tool addition.

Clustering query embeddings can yield only obvious groups such as scheduling, search, and email generation with nothing about failures. Clustering the final email instead might surface a small group that opens with a long apology before any listings — a tone problem missed in earlier error analysis. Finding nothing is information too: if clusters are indistinguishable or only show categories you already knew, either the embedding does not capture the variation you care about or that variation is not the dominant axis in the data.

#### The iron rule: a cluster is not a failure mode

**Treating a cluster as a failure mode is the most common EDA mistake.** Cluster boundaries are arbitrary, correlations and bar charts do not map cleanly to failure modes, and a cluster labeled "tone mismatch" might really be missing information rather than tone. EDA outputs are prompts to go read the underlying traces: form a rough hypothesis, pick a slice, read traces inside it, sharpen or drop the hypothesis, and expect to drop most first attempts.

Confirm a candidate failure mode with a lightweight protocol:

1. Read **20 traces** from the candidate cluster carefully.
2. Define a **testable criterion** from what you observe, such as "the agent misinterprets a neighborhood name as a city name."
3. Check whether the criterion holds for **70–80%** of traces in the cluster. If yes, the pattern is real and becomes a failure mode in your taxonomy. If not, the cluster is too heterogeneous: split it or re-examine the hypothesis.

#### Per-trace metrics and outlier detection

Examine per-trace metrics such as turns, latency, tool calls, input and output tokens, sentiment, user segment, and time of day, and ask how they are distributed, correlated, and broken down by metadata.

- **Plot distributions:** histograms and box plots reveal unimodal, bimodal, or long-tailed behavior. Bimodal distributions often mix two distinct user groups or two failure modes, so split the dataset and read each mode separately.
- **Cross-tabulate metadata against outcomes:** break thumbs-down rate down by client persona, agent version, time of day, session length, and tool-call count.
- **Look for correlations:** compare tool calls against latency or thumbs-down rate and dig into any relationship that looks meaningful.
- **Filter and read 20 back to back:** pick a slice such as thumbs-down, more than five turns, or a specific tool call, and read 20 traces in one sitting.
- **Hunt for outliers:** flag values below `Q1 - 1.5 × IQR` or above `Q3 + 1.5 × IQR`, where `IQR = Q3 - Q1`. The interquartile-range rule is robust to the skew trace metrics usually have, because a few slow or chatty sessions pull the mean but not the quartiles. A simpler percentile cut flags the top 1% and bottom 1%, giving a fixed number of traces to read.

#### Validating LLM feature extraction and semantic search

When using an LLM to extract metadata or features for clustering, such as the failure type or whether the agent booked a tour, validate extraction quality on a small manually labeled set before trusting it at scale. **If LLM extraction accuracy is below 90% on the validation set, clusters built on those features are unreliable.** Fall back to rule-based extraction or manual labeling for the features that matter most.

Once a failure mode is spotted, error analysis often surfaces only one or two examples. Semantic search expands to the full population so you can estimate how common the failure is and which user segments it affects: seed a search with a problematic trace and read nearest neighbors, or query with a natural-language description such as "email that starts with an apology before listing any homes" and embed that string.

**Embedding similarity is not your notion of functional similarity.** With even a small labeled set for the failure mode, check precision and recall of semantic search against those labels, adjust the similarity threshold or try a different embedding model, or ask an LLM to extract application-specific features such as "did the agent book a tour," "mention a conflicting time," or "hedge," and embed those features or a short summary instead of the raw trace.

#### AI coding assistants as an EDA scratchpad

Claude Code, Codex, and notebook-embedded agents accelerate loading traces, plotting distributions, clustering, and semantic search. Drop a JSON or JSONL file of traces, a short description of the app and field meanings, and where relevant app code into a working directory, then point an assistant at it. Ask for plots such as a histogram of turns per session with a log y-axis split by user segment, a draft classifier rubric or regex from failure examples, a summary of a cluster, or a direct search for a described pattern. Early EDA works well when you ask for many charts in one go and read only the interesting ones. For direct search, an AI agent can scan a few thousand short traces without an embedding index; once the dataset exceeds its context window, fall back to embedding search or a proper index.

The critical pitfall is asking an AI assistant **why** traces are failing. It will produce a plausible-sounding, confident explanation that may be wrong and hard to detect. Treat any causal claim as a hypothesis and verify it with a controlled change: modify one variable such as the prompt, tool, or parameter, and compare results against a golden set before and after. If the explanation is correct, the relevant failure rate should drop; if not, the explanation was wrong no matter how convincing. Ask the assistant to find, summarize, search, or plot — which aids analysis — rather than replace judgment.

Also guard against confounders. Traces with more than five tool calls may fail more often because complex queries require more tool calls and are inherently harder. Stratify by likely confounders such as query complexity, user segment, and time of day to check whether the pattern holds within each stratum.

> [!question]- Think first: A cluster is labeled "Tone Mismatch," but when you read 20 traces only 9 fit that description; the rest split into missing budget figures and wrong recipient names. What do you do next, and why not record "Tone Mismatch" as a confirmed failure mode?
> **Solution:** Do not confirm it, because the testable criterion holds for only 9 of 20 traces, well below the 70–80% threshold. The cluster is too heterogeneous: split or re-cluster it, define separate criteria for the missing-budget and wrong-recipient groups, and re-read samples until each criterion holds for 70–80% of its slice. Why it matters: treating an arbitrary cluster label as ground truth creates phantom failure modes and sends improvement effort toward the wrong fix.

The next checkpoint turns the same skepticism toward causal claims made by an AI assistant.

> [!question]- Think first: An AI coding assistant says failures rise because the agent is "confused by long tool outputs." It writes a convincing paragraph but no controlled test. What evidence turns this into a confirmed cause?
> **Solution:** Change one variable at a time, such as summarizing or truncating tool outputs or adding a summarization step, then rerun the same held-out traces or golden set and compare the relevant failure rate before and after. A drop tied to the controlled change confirms the hypothesis; a flat rate rejects it no matter how convincing the narrative sounded. Why it matters: LLM explanations are plausible hypotheses, and only controlled comparisons against reliable measurements distinguish causes from stories.

#### Trace sampling, review, and EDA workflow

```mermaid
flowchart LR
    T["Production traces<br/>logs · spans · sessions"] --> S["Sampling blend<br/>50% failure-driven · 30% uncertainty · 20% random"]
    S --> U["Custom review UI<br/>hotkeys · progressive disclosure · inline notes"]
    U --> L["Human labels and failure tags"]
    L --> E["Trace EDA<br/>embeddings · UMAP · k-means · HDBSCAN · distributions · outliers"]
    E --> H["Candidate cluster or outlier slice"]
    H --> R["Read 20 traces<br/>define a testable criterion"]
    R -->|"criterion holds for 70–80%"| C["Confirmed failure mode<br/>add to taxonomy and golden set"]
    R -->|"criterion fails"| E
    C -->|"next review batch and judge calibration"| S
```

*Figure 3: The trace sampling, custom review interface, and trace-EDA workflow with the 20-trace confirmation protocol [1].*

The workflow is deliberately a loop. Confirmed failure modes feed the golden dataset and judge calibration, and calibration changes which traces uncertainty sampling surfaces next.

#### Python: blended trace sampling and IQR outlier detection

The runnable snippet below builds a deterministic 50/30/20 review batch and flags latency outliers with the interquartile-range rule. It uses only the standard library.

```python
from __future__ import annotations

import random
from dataclasses import dataclass
from statistics import mean
from typing import Sequence


@dataclass(frozen=True)
class Trace:
    trace_id: str
    latency_ms: float
    turns: int
    tool_calls: int
    automated_failed: bool = False
    judge_disagreement: bool = False
    borderline_score: bool = False
    thumbs_down: bool = False
    error: bool = False


def is_failure_driven(trace: Trace) -> bool:
    return trace.automated_failed or trace.thumbs_down or trace.error


def is_uncertain(trace: Trace) -> bool:
    return trace.judge_disagreement or trace.borderline_score


def select_review_batch(
    traces: Sequence[Trace],
    batch_size: int,
    *,
    failure_share: float = 0.50,
    uncertainty_share: float = 0.30,
    seed: int = 7,
) -> list[Trace]:
    if not 0 < batch_size <= len(traces):
        raise ValueError("batch_size must be between 1 and len(traces)")
    if failure_share + uncertainty_share > 1.0:
        raise ValueError("shares must sum to at most 1.0")

    rng = random.Random(seed)
    failure_queue = [t for t in traces if is_failure_driven(t)]
    uncertain_queue = [t for t in traces if not is_failure_driven(t) and is_uncertain(t)]
    rng.shuffle(failure_queue)
    rng.shuffle(uncertain_queue)

    n_failure = round(batch_size * failure_share)
    n_uncertain = round(batch_size * uncertainty_share)
    n_random = batch_size - n_failure - n_uncertain

    selected: list[Trace] = []
    seen: set[str] = set()

    def take(queue: list[Trace], limit: int) -> None:
        for trace in queue:
            if len(selected) >= batch_size or limit <= 0:
                return
            if trace.trace_id in seen:
                continue
            selected.append(trace)
            seen.add(trace.trace_id)
            limit -= 1

    take(failure_queue, n_failure)
    take(uncertain_queue, n_uncertain)

    remaining = [t for t in traces if t.trace_id not in seen]
    rng.shuffle(remaining)
    shortfall = batch_size - len(selected)
    random_slots = max(n_random, shortfall)
    take(remaining, random_slots)
    return selected


def quantile(ordered: Sequence[float], p: float) -> float:
    if not ordered:
        raise ValueError("cannot compute a quantile of an empty sequence")
    if len(ordered) == 1:
        return ordered[0]
    position = (len(ordered) - 1) * p
    lower = int(position)
    upper = min(lower + 1, len(ordered) - 1)
    fraction = position - lower
    return ordered[lower] + (ordered[upper] - ordered[lower]) * fraction


def iqr_outliers(values: Sequence[float], factor: float = 1.5) -> dict[str, object]:
    ordered = sorted(values)
    q1 = quantile(ordered, 0.25)
    q3 = quantile(ordered, 0.75)
    iqr = q3 - q1
    lower = q1 - factor * iqr
    upper = q3 + factor * iqr
    indices = [i for i, value in enumerate(values) if value < lower or value > upper]
    return {
        "q1": q1,
        "q3": q3,
        "iqr": iqr,
        "lower_fence": lower,
        "upper_fence": upper,
        "outlier_indices": indices,
    }


def main() -> None:
    traces = [
        Trace("tr-001", 4200, 2, 3),
        Trace("tr-002", 5100, 2, 4, thumbs_down=True),
        Trace("tr-003", 4800, 3, 5, judge_disagreement=True),
        Trace("tr-004", 3900, 1, 2),
        Trace("tr-005", 64000, 12, 18, automated_failed=True, error=True),
        Trace("tr-006", 5500, 2, 4, borderline_score=True),
        Trace("tr-007", 4600, 2, 3),
        Trace("tr-008", 72000, 14, 22, judge_disagreement=True),
        Trace("tr-009", 4300, 1, 2),
        Trace("tr-010", 5000, 2, 5, thumbs_down=True),
    ]

    batch = select_review_batch(traces, batch_size=5)
    print("review batch:", [trace.trace_id for trace in batch])

    latencies = [trace.latency_ms for trace in traces]
    outlier_info = iqr_outliers(latencies)
    print("latency mean ms:", round(mean(latencies), 1))
    print("IQR bounds:", round(outlier_info["lower_fence"], 1), round(outlier_info["upper_fence"], 1))
    print(
        "outlier trace IDs:",
        [traces[i].trace_id for i in outlier_info["outlier_indices"]],
    )


if __name__ == "__main__":
    main()
```

The example flags the two long, tool-heavy traces as latency outliers and builds a mixed batch in which no trace is selected twice, even when the failure and uncertainty queues are short.

### Production feedback and degenerate loops

Conversational interfaces make explicit feedback (thumbs up/down, star ratings, preference votes) and implicit feedback (edits, regenerations, early stops, follow-up corrections) easy to collect, but treat feedback data with statistical skepticism. Watch for **leniency bias** (users inflate ratings), **randomness** on long comparisons, **position bias** (first option favored regardless of quality), **preference bias** (longer or more recent answers), and **degenerate feedback loops** where training on feedback for displayed outputs amplifies exposure bias, narrows diversity, and creates sycophancy. Embed feedback in the product action itself, randomize display order, use neutral wording, and double-check UI polarity. Direct user edits produce valuable preference pairs `(query, edited_output, original_output)` for evaluation and alignment.

## 3. Cross-domain connections

- [[Self-Hosting/06_Observability_Monitoring_and_Alerting|Self-hosting observability, monitoring, and alerting]] — the concrete metrics, logs, trace storage, dashboards, and alert routing stack on which an LLM observability deployment sits.
- [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk architecture and SPL essentials]] — indexing, searching, and aggregating structured trace and audit events, and building alerting searches.
- [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs|Splunk Universal Forwarder inputs and outputs]] — shipping logs and telemetry from application hosts without opening inbound firewall ports.
- [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] — metric alerts, action groups, and SLO threshold discipline for service health and cost anomalies.
- [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/02_Log_Analytics_And_KQL|Log Analytics and KQL]] — querying structured logs and traces for outlier investigation and failure-rate breakdowns.
- [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|Terraform state surgery and drift]] — drift detection and pinned state parallel prompt-version hashing and model-snapshot pinning.
- [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as code compliance and FinOps]] — enforcing retention, privacy, budget, and quality thresholds as auditable policy.
- [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions workflows and reusable pipelines]] — running offline eval gates and artifact-backed trace evidence in CI.
- [[Nutanix/AAPM/07_VM_Performance|Nutanix VM performance]] — trace-based bottleneck isolation and latency percentile analysis across multi-step pipelines.
- [[Core Knowledge/High Availability/01_HA_Fundamentals|High-availability fundamentals]] — MTTD/MTTR, change failure rate, and failure-domain reasoning for Tier-1 observability backends.

## 4. Common traps and troubleshooting

**Bad:** logging full prompts and raw API keys to save money on redaction. **Good:** never log tokens or keys, sample full prompts at 10–20%, pseudonymize user IDs, and encrypt traces at rest.

**Bad:** treating a cluster label as a confirmed failure mode. **Good:** read 20 traces, define a testable criterion, and confirm it holds for 70–80% of the slice.

**Bad:** asking an AI assistant "why are traces failing?" and acting on the narrative. **Good:** ask it to find, summarize, search, or plot; verify any causal claim with a one-variable controlled change against a golden set.

**Bad:** uncertainty sampling with three near-identical LLM judges. **Good:** include a rule-based evaluator or differently designed judges so disagreement captures broader uncertainty.

**Bad:** dropping random sampling because "we already know what fails." **Good:** keep at least 20% random traces; it is the only unbiased estimate of overall quality.

**Bad:** trusting LLM-extracted features for clustering without validation. **Good:** manually label a sample first; if extraction accuracy is below 90%, fall back to rule-based extraction or manual labels.

**Bad:** assuming embedding similarity equals functional similarity. **Good:** check precision/recall against labeled examples, tune thresholds, or embed application-specific extracted features.

| Symptom | Likely cause | Fix |
|---|---|---|
| Quality score drops overnight with no deploy | Model alias drift, prompt edit, or judge drift | Compare prompt hashes, model snapshot, index version, judge version; open traces |
| Review sessions feel hopelessly pessimistic | Random baseline dropped; edge cases overrepresented | Reinstate 20% random sampling and rebalance blend |
| Failure rate spikes with tool-call count | Confounded by query complexity | Stratify by query complexity, user segment, and time of day |
| Online faithfulness noisy at low sample | Too few samples or uncalibrated judge | Require 100-sample window for alert; recalibrate judge on human labels |
| Clusters show only obvious topic groups | Embedding captures topic, not failures | Cluster outputs or application-specific extracted features instead |
| All traces look fine but cost exploded | Agent loop or retry thrash hidden in aggregates | Inspect per-trace tool-call counts, turns, and token counts; alert on cost per trace |
| Log search takes 15 minutes during incidents | Delayed or unindexed log pipeline | Fix ingestion latency; index trace and prompt fields for fast query |
| On-call ignores quality alerts | Thresholds noisy or non-actionable | Alert on SLO breaches and sustained windows; route security/DLP hits immediately |

*Table 7: 4. Common traps and troubleshooting.*

## 5. Expert judgment (when to use and when not to)

Start observability before you need it: trace anatomy and `gen_ai.*` spans are cheap to emit and painful to reconstruct later. Use a self-hosted or existing observability platform for the first week of review, then build only the custom review interface friction points you actually observe. Prioritize keyboard shortcuts, progressive disclosure, and past-label editing over dashboards and clustering.

Use offline golden-set gates for every prompt, model, or retrieval change, and online sampled judges plus user feedback for unknown failure modes. Never put a slow judge in the synchronous guardrail path. For human review, blend failure-driven, uncertainty, and random sampling, and adjust the ratio as the failure rate moves while keeping the random baseline intact. For trace EDA, use clustering, metrics, and outlier fences only to generate hypotheses, then confirm with trace reading and controlled changes.

| Situation | Recommended approach | Avoid |
|---|---|---|
| Early pilot | Log 100% of traces, review manually, small golden set | Building heavy dashboards before seeing patterns |
| Mature production | 50/30/20 blended review, 10–20% trace sampling, online judges, 100% error logs | Reviewing only failure-flagged traces |
| Cost anomaly | Per-trace tokens, tool calls, retries, cache hit share | Blocking guardrail judges that add token spend |
| Quality regression | Open traces, check drift sources and judge calibration | Assuming the model got worse before checking prompt/index/judge |
| Unclear failure pattern | Metadata + semantic clustering, IQR outliers, semantic search | Treating clusters as taxonomy without reading 20 traces |
| Automated feature extraction | Validate LLM features to ≥90% accuracy on labels | Embedding or clustering raw untrusted features |
| Review tool build | Shortcuts + trace-order layout + editable labels | Spreadsheet export or static dashboards |

*Table 8: 5. Expert judgment (when to use and when not to).*

Anti-patterns: dashboards without traces; alerts without actionable thresholds; observability data without access control or retention policy; treating online judge scores as definitive truth; using LLM explanations as root-cause evidence; ignoring human criteria drift by freezing labels forever.

## 6. Sources and evolution

- **OpenTelemetry — Generative AI semantic conventions** — `gen_ai.*` attributes, operation names (`chat`, `embeddings`, `execute_tool`, `invoke_agent`), token usage fields, and OTLP export model.
- **Langfuse documentation — data model and OpenTelemetry integration** — mapping `gen_ai.*` spans into generations with tokens and cost, traces/observations/sessions/scores, and self-hosted data residency.
- **Anthropic Research — Demystifying evals for AI agents** — trace capture, production-to-regression flywheel, online judge sampling, shadow and canary validation, and Swiss Cheese production layers.
- **Shreya Shankar and Hamel Husain, *Evals for AI Engineers* (O'Reilly, 2026), Ch. 10–11** — custom review interface design, Nielsen heuristics, keyboard shortcuts, EvalGen and DocWrangler case studies, 50/30/20 trace sampling, trace EDA clustering, the 20-trace/70–80% confirmation protocol, IQR outlier detection, LLM feature validation, semantic search pitfalls, and the blended-sampling/IQR Python snippet.
- **Chip Huyen, *AI Engineering* (O'Reilly, 2025), Chapter 10** — monitoring versus observability, MTTD/MTTR/CFR, metrics/logs/traces, the three production drift sources, conversational feedback signals, biases, and degenerate feedback loops.
- **RAGAS documentation — available metrics** — Context Recall, Context Precision, Faithfulness, and Answer Relevancy thresholds in the offline gate.
- **AI Platform Observability track** — three pillars, trace anatomy, metrics catalog, logging/privacy/retention rules, dashboards, alert thresholds, and the weekly improvement flywheel.
- **Companion atoms** — harness architecture, manifests, and CI/CD tiers in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]; judge calibration and TPR/TNR in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]; guardrail latency paths in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]].

## Active recall

**Question 1:** A production incident affects 3% of requests, and your on-call engineer has not noticed for 40 minutes. Which observability metric measures this delay, and what are the other two DevOps observability metrics?

> [!success]- Show solution
> **Answer:** The delay is MTTD (Mean Time to Detection). The other two are MTTR (Mean Time to Response / resolution) and CFR (Change Failure Rate, the share of deployments requiring rollback or hotfix).
>
> **Why:** MTTD measures alerting and instrumentation speed, MTTR measures diagnosis and resolution speed once noticed, and CFR measures how often changes break production and should push teams toward stronger pre-deploy evals.

**Question 2:** You are sampling traces for human review and known failures occur in fewer than 5% of traffic. How do you adjust the starting 50% failure-driven / 30% uncertainty / 20% random blend, and why must you keep the random portion?

> [!success]- Show solution
> **Answer:** Shift weight toward random and uncertainty sampling because failure-driven queues exhaust quickly once known failures are rare. Keep the random portion because it is the only unbiased estimate of overall quality; without it, sessions overrepresent edge cases and produce a misleadingly pessimistic picture. Reviewers must also see a random sample of traces that passed all automated checks.
>
> **Why:** Failure-driven and uncertainty sampling are targeted and biased by design, so only random sampling calibrates the overall quality picture.

**Question 3:** EDA clustering surfaces a group labeled "Location Ambiguity." Describe the protocol you use before adding this label to the failure taxonomy, including sample size and confirmation threshold.

> [!success]- Show solution
> **Answer:** Treat the cluster as a hypothesis, read 20 traces from it carefully, and define a testable criterion such as "the agent misinterprets a neighborhood name as a city name." Check whether the criterion holds for 70–80% of the traces. If it holds, confirm it as a failure mode and add it to the taxonomy and golden set; if not, the cluster is too heterogeneous, so split it or re-examine the hypothesis.
>
> **Why:** Cluster boundaries are arbitrary and cluster labels are not ground truth, so confirmation by reading traces prevents phantom or merged failure modes from entering measurement.

**Question 4:** Your traces show a long-tailed latency distribution, and you use an LLM to extract failure-type features for clustering. How do you identify latency outliers, and what accuracy bar must the LLM extraction clear before you trust its clusters?

> [!success]- Show solution
> **Answer:** For latency, compute `Q1`, `Q3`, and `IQR = Q3 - Q1`, then flag traces below `Q1 - 1.5 × IQR` or above `Q3 + 1.5 × IQR`; IQR fences are robust to skew, or you can use a top-1%/bottom-1% percentile cut for a fixed reading list. For LLM feature extraction, label a small validation set manually and check accuracy; if it is below 90%, clusters built on those features are unreliable and you should fall back to rule-based extraction or manual labeling for the most important features.
>
> **Why:** Outliers and automated features both direct limited human attention, so unreliable extraction or mean-based thresholds waste review time or hide real anomalies.

## References

[1] **Shreya Shankar and Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Monitoring vs observability, OTel GenAI conventions, custom review interfaces, 50/30/20 trace sampling, trace EDA clustering, and the 20-trace/70–80% confirmation protocol.

[2] **Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024).** *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Introduces EvalGen and DocWrangler practices for validating LLM-assisted criteria and features on real traces.

[3] **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Monitoring vs observability, MTTD/MTTR/CFR, the three pillars adapted to LLMs, drift sources, and degenerate feedback loops.

[4] **Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023).** *RAGAS: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Reference-free RAG metrics for context recall, context precision, faithfulness, and answer relevancy in offline gates.
