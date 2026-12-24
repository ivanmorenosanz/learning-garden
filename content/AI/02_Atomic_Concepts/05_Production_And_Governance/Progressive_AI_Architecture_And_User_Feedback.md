---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 1 and Chapter 10"
  - "Shankar and Husain, Evals for AI Engineers: Improving Applications with Foundation Models (O'Reilly Media, 2026)"
  - "Shankar et al., Who Validates the Validators? (arXiv:2404.12272, 2024)"
  - "AI Platform Engineering — The 8-Step Chatbot Checklist"
related:
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance|AI Alignment, Safety, and Governance]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
tags:
  - ai
  - ai-engineering
  - architecture
  - observability
  - user-feedback
  - production
created: 2026-12-22
updated: 2026-12-24
---

# Progressive AI Architecture and User Feedback

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#05 — Production infrastructure and governance|Production Infrastructure and Governance]]

> [!abstract] Abstract
> Production AI architectures evolve progressively from a single model call into a guarded, routed, cached, observable system powered by a continuous user-feedback flywheel [1]. The minimal core—query → model API → response—grows in five steps (context enhancement, guardrails, router and gateway, caches, then agent loops and write actions) only as measured failures demand, while the eight-step platform checklist provides a coverage audit across Controlled, Cheap, Secure, and Reliable outcomes [1]. Reliability rests on observability (logs, traces, failure-driven metrics), three drift sources (system prompt, user behavior, model version), and Crawl-Walk-Run autonomy promotion gated on usefulness thresholds. Conversational products generate rich but biased feedback—explicit ratings are sparse and lenient, implicit signals are noisy and context-dependent—so feedback must be debiased, consent-governed, mixed with independent gold evaluations, and validated through rigorous evals to avoid degenerate sycophancy loops [2][3].

**In one sentence:** Production AI architectures evolve progressively from a single model call into a guarded, routed, cached, observable system powered by a continuous user-feedback flywheel.

**If you remember only one thing:** Do not build every layer on day one — start with the simplest working pipeline, add components only to solve concrete failure modes, instrument everything with traces, and turn real conversational feedback into evaluation sets and proprietary training data.

> [!info] New to progressive architecture?
> Think of the architecture as a **risk-and-cost dial** rather than a blueprint. Context enhancement makes the model know things it was not trained on. Guardrails narrow the blast radius of malicious input, leaked data, and bad output. A router and gateway centralize cost, auth, fallbacks, and vendor isolation. Caches buy latency and cost savings at the price of staleness and correctness risk. Agent loops and write actions multiply capability and blast radius at the same time.

## 1. Intuition and formal definitions

Start with the smallest thing that could possibly work: one user query goes to one model API and returns one response. Every extra production component — guardrails, routing, caching, agent loops, observability — exists to solve a concrete failure that shows up after real users touch the system.

User feedback is the second half of the picture. Conversational products produce uniquely rich feedback for free — edits, corrections, early stops, regenerations, complaints — but that data is noisy and biased. The engineering job is to extract clean, consent-respecting signals and feed them into evaluation sets and training data without creating degenerate loops that reward flattery over truth.

Two complementary planning lenses keep scope honest: the **8-step Platform checklist** (which components a real platform needs) and **Crawl-Walk-Run planning** (how much autonomy a feature should have, and when to promote it). Chip Huyen's 5-step architecture tells you the order in which to add components as problems appear [1].

> [!note] Formal definition — information drift and usefulness threshold
> Let an observable metric distribution be $P_t(m)$ at time $t$ and a baseline be $P_0(m)$. **Drift** occurs when $D(P_t \,\|\, P_0) > \delta$ for a chosen divergence $D$ and threshold $\delta$ without an application deployment, caused by prompt edits, user-behavior shift, or provider model updates.
>
> **Symbol legend:** $P_t(m)$ = distribution of an observable metric (refusal rate, input length, invalid-JSON rate, or benchmark score) at time $t$; $P_0(m)$ = baseline distribution; $D$ = divergence or distribution-shift statistic; $\delta$ = alert threshold. Usefulness gates require four thresholds: **quality** (task accuracy, groundedness, acceptance rate), **latency** (TTFT, TPOT, E2E), **cost** (per request or resolved task), and **trust** (fairness, safety, privacy, interpretability).

## 2. Deep-dive mechanics

### 2.1 The three-layer AI engineering stack

Before the production architecture, place where work lives. The stack has three durable layers, and most teams start at the top and move down only when a bottleneck demands it:

*Table 1: Three-layer AI engineering stack—components and team posture.*

| Layer | Components | Team posture |
| --- | --- | --- |
| **Layer 1: Application development** (highest growth) | Evaluation and guardrails; prompt engineering and context construction (RAG, agents); AI interface and UX | Start here for almost every product |
| **Layer 2: Model development** | Modeling, pre-training, and finetuning; dataset engineering and curation; inference optimization | Move down only for proven gaps or cost/latency wins |
| **Layer 3: Infrastructure** | Model serving and API gateways; compute (GPUs/TPUs) and data management; monitoring and observability | Adopt off-the-shelf first; custom only at scale |

The layers compose top to bottom: application behavior is built on model capabilities, which run on infrastructure.

Application development saw the fastest open-source growth after chat and diffusion ecosystems exploded; infrastructure patterns largely stayed familiar from classical software and ML operations. AI engineering keeps traditional ML practices (mapping business metrics to technical metrics, systematic experiments, cost and latency optimization, feedback loops) but changes the model-creation reality: teams adapt pre-built foundation models rather than train from scratch, outputs are open-ended and harder to evaluate, and the application layer — prompts, context, evals, UX, feedback loops — is the main differentiator [1].

A common terminology trap: **prompting and RAG adapt behavior at inference time without changing weights.** Feeding documents into a prompt is not "training" or "finetuning" the model. Pre-training is training from random weights (roughly 98% of total compute and data for InstructGPT [4]); post-training is the model developer's SFT and preference-tuning phase; finetuning continues training an already-trained model for a specific domain.

### 2.2 Chip Huyen's 5-step progressive architecture

In its simplest form, an AI application takes a user query, sends it to a model API (commercial or self-hosted), and returns the response. No retrieval, no guardrails, no caching. Production systems grow from that minimal core in **five progressive steps**, adding complexity only when a concrete problem demands it:

```mermaid
flowchart LR
    U["User Query"] --> IG["Input Guardrails (PII / Injection)"]
    IG --> R["Router and Exact/Semantic Cache"]
    R --> C["Context Construction (RAG / Web / SQL)"]
    C --> GW["Model Gateway (Auth / Fallback / Cost)"]
    GW --> M["Foundation Model APIs"]
    M --> OG["Output Guardrails (Format / Safety / Retry)"]
    OG --> Out["Response / Write Actions"]
    OG -.->|"Feedback Loop"| C
```

*Figure 1: Progressive production architecture—input guardrails, routing and caching, context construction, model gateway, foundation model APIs, output guardrails, and a feedback loop back into context.*

**Step 1: Enhance context.** Context construction is feature engineering for foundation models. Before calling the model, pull relevant information from external sources: text, image, and tabular **RAG** retrieval over private knowledge bases, and live **tool calls** for web search, weather, tickets, or SQL APIs. Built-in provider file uploads are convenient for prototypes, but dedicated RAG pipelines give you control over document volume, chunking, and retrieval algorithms.

**Step 2: Put in guardrails.** Guardrails mitigate risk on both sides of the model call without assuming the model will always behave:

- **Input guardrails** defend against two primary threats: **prompt attacks** (injections, jailbreaks) and **sensitive data leakage** to external APIs (PII, IDs, bank numbers, proprietary IP). When sensitive data is detected, either **block** the request or **mask** it with a placeholder (for example, `[PHONE NUMBER]`) and restore it on the way back using a **reverse PII map**.
- **Output guardrails** catch failures and enforce recovery policies across two categories: **quality failures** (empty responses, invalid JSON/schema, hallucinations, generally poor output) and **security failures** (toxic content, leaked secrets, unintended code/tool execution, brand-risk claims).
- **Recovery policies** commonly use **retries** (leveraging probabilistic outputs), **parallel hedging** (sending two requests simultaneously and picking the better response to avoid doubling latency), or **human escalation** (handing off after angry sentiment or too many turns). Track your **false refusal rate** alongside security catches so guardrails do not block legitimate users.

> [!warning] Production trap: Guardrails in streaming mode
> Streaming tokens directly to the user lowers TTFT, but it prevents output guardrails from evaluating the complete response before it appears on screen. If strict safety or schema guarantees matter, buffer the response (or run lightweight streaming checks with retrospective takedown).

**Step 3: Add model router and gateway.** Once you serve multiple models, a **router** and a **gateway** keep cost and complexity under control:

- **Model router:** Usually a fast, cheap **intent classifier** (or next-action predictor) that directs each query to the right path — FAQ link for password resets, small cheap model for simple questions, specialized model for troubleshooting, human operator for billing disputes, or a stock decline for out-of-scope prompts. Routing typically runs **before retrieval** (`routing → retrieval → generation → scoring`). Check context limits when routing: if retrieved context exceeds a small model's window, either truncate or escalate to a longer-context model.
- **Model gateway:** A unified API layer sitting between your apps and all commercial or self-hosted models. It centralizes **authentication and secret isolation**, **fine-grained access control**, **rate limiting and cost tracking**, **automatic fallbacks** when a primary provider errors or throttles, and **logging/analytics**.

**Bad:** Embedding raw provider API keys in every microservice and calling one expensive frontier model for every query. **Good:** Routing all traffic through a central model gateway with provider fallbacks, per-app budgets, and an intent router that sends routine traffic to smaller, cheaper models.

**Step 4: Reduce latency and cost with caches.** Beyond inference-level KV and prompt caching, production apps add two **system-level caches**:

- **Exact caching:** Returns a cached answer only when the incoming query matches identically. Ideal for expensive multi-step pipelines, repeated summaries, or vector-search results. Back it with Redis/PostgreSQL and an eviction policy (`LRU`, `LFU`, or `FIFO`). Never cache time-sensitive or user-specific queries.
- **Semantic caching:** Embeds the incoming query, runs a vector search over cached query embeddings, and reuses the stored response if similarity exceeds a threshold `X`. It raises hit rates for paraphrases (for example, "What's the capital of Vietnam?" vs. "What's the capital city of Vietnam?"), **but** it introduces failure modes: weak embeddings, miscalibrated thresholds returning wrong answers, and extra vector-search latency.

> [!warning] Production trap: Cross-user cache leaks
> Suppose User A asks "What is the return policy for electronics?" and your system personalizes the answer using A's membership tier, then caches it under the generic question text. When User B asks the same question, B receives A's private details. Always exclude personalized responses from shared caches or include user/scope keys.

**Step 5: Add agent patterns and write actions.** Simple pipelines are linear DAGs. Step 5 introduces **loops, branching, and parallel execution** so the model can critique its output, retrieve again, and iterate until a goal is met. It also unlocks **write actions** (sending emails, placing orders, executing transfers) — which dramatically expand capability and blast radius, requiring strict permissions, confirmation gates, and audit logs.

> [!question]- Think first: When should you prefer exact caching over semantic caching?
> **Solution:** Use exact caching by default for repeatable, deterministic queries, summaries, or retrieval calls where false cache hits are unacceptable. Only adopt semantic caching if you verify high paraphrase hit rates, low vector-search overhead, and safe accuracy at a tuned similarity threshold.
>
> **Why:** Exact matches guarantee the cached answer was produced for the same query; semantic similarity is approximate and can silently turn a near-miss into a confidently wrong answer.

### 2.3 Reconciling with the 8-step Platform checklist

The Platform checklist organizes the same production layer into eight building blocks grouped into four outcomes:

*Table 2: Eight-step platform checklist mapped to the five-step progressive model.*

| # | Step | Primary outcome | Where it lands in the 5-step model |
| :--- | :--- | :--- | :--- |
| 1 | Call the LLM API | Controlled | Minimal core before Step 1 |
| 2 | System prompt | Controlled | Prompt template carried into Step 1 context |
| 3 | RAG | Controlled | Step 1 context enhancement |
| 4 | MCP server | Cheap | Step 1 live tool calls and Step 5 tool use |
| 5 | Roles and OAuth | Secure | Step 3 gateway auth and access control |
| 6 | Guardrails and barriers | Secure | Step 2 input/output guardrails |
| 7 | Cache and router | Cheap / Reliable | Step 3 router plus Step 4 caches |
| 8 | Observability | Reliable | Cross-cutting across every step |

**How to read the outcome badges:** *Controlled* means you control what the model knows and how it answers (steps 1–3). *Cheap* means you control token spend and model choice (curated MCP tools plus caching and router). *Secure* means identity and guardrails stop data leaks and abuse (steps 5–6). *Reliable* means fallbacks and measurement keep answers consistent and diagnosable (steps 7–8).

The platform-level full-stack diagram places the components in request order: user plus SSO token → API gateway (TLS, rate limit, token validation) → roles and OAuth (JWT to roles/scopes) → intent/complexity/budget router → fast or frontier model → agent/orchestrator loop with RAG and MCP tool calls → guardrails (input/output/action) → answer with citations → observability (traces, metrics, evals, feedback) feeding improvements back into prompt, docs, and tools. The system prompt and model API sit underneath the loop. The full platform runbook lives in [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]].

### 2.4 Crawl-Walk-Run planning

Before writing code, decide how much autonomy the feature should have. Three product-design axes set the reliability bar:

- **Critical vs. complementary:** If the app stops working without AI (like Face ID), AI is critical and faces a much higher bar than a complementary helper (like Smart Compose).
- **Reactive vs. proactive:** Reactive features respond to explicit user requests (often latency-sensitive). Proactive features interrupt users opportunistically (latency is flexible, but precision must be high so they do not feel annoying).
- **Dynamic vs. static:** Dynamic features personalize continuously from user feedback; static features update periodically with shared model releases.

For human-in-the-loop rollout, use the **Crawl-Walk-Run** progression:

1. **Crawl:** AI drafts or suggests; human review is mandatory before anything takes effect.
2. **Walk:** AI interacts directly with internal employees who can spot and recover from errors.
3. **Run:** AI handles vetted subsets of external user traffic autonomously (for example, once humans accept 95%+ of AI-drafted replies verbatim for a simple ticket class).

**Bad:** Launching an autonomous customer-facing refund agent on day one because it impressed leadership on 10 demo prompts. **Good:** Rolling out in Crawl mode (drafting replies for support agents), measuring acceptance rate and error modes on real traffic, and promoting only well-bounded ticket types to Run mode.

Use-case evaluation should also weigh risk and opportunity: existential threat to the core product (prioritize, consider building in-house), opportunity capture (compare buy vs. build carefully because SaaS often wins on speed), and exploration/R&D (keep scope bounded). Underneath, define concrete usefulness thresholds before launch: **quality** (task accuracy, groundedness, acceptance rate), **latency** (TTFT, TPOT, total end-to-end), **cost** (per request or per resolved task), and **trust** (fairness, safety, privacy, interpretability where relevant). Plan for the **last-mile challenge**: going from 0% to 60–80% quality can take days or weeks, while closing 80% to 95%+ takes months of error analysis, edge-case hardening, and hallucination mitigation.

> [!warning] Production trap: Building in-house too early
> Teams sometimes spend months self-hosting a model to save on API spend, only to watch frontier API providers cut prices in half during the build. Run build-vs-buy cost math with explicit assumptions about future price drops and engineering maintenance burden.

### 2.5 Monitoring, observability, and drift detection

**Monitoring** watches external outputs to detect when something breaks. **Observability** instruments the system so you can infer why it broke internally from logs, metrics, and traces without shipping new code. Three DevOps metrics evaluate observability health: **MTTD** (mean time to detection), **MTTR** (mean time to response), and **CFR** (change failure rate — percentage of deployments requiring rollback or hotfix; if high, strengthen pre-deploy evals).

Design **metrics** around specific failure modes rather than vanity scores:

- **Format and quality:** Invalid JSON rate (fixable vs. unfixable), factual consistency, conciseness, refusal rate.
- **Safety:** Toxicity triggers, PII detections, guardrail block rates, abnormal/adversarial query spikes.
- **Conversational signals:** Halfway stop rate, average turns per conversation, input/output token lengths, output diversity.
- **Latency and cost:** `TTFT`, `TPOT`, total latency, tokens/s, cache hit rate, request rate limits — sliced by user, release, and prompt version, and correlated with business north stars (DAU, session duration, subscriptions).

Combine **spot checks** (sampled requests) with **exhaustive checks** (every request, usually deterministic rules). **Logs** are append-only event records; log everything — model endpoint, model name, sampling settings (`temperature`, `top-p`, `top-k`), prompt template version, raw user query, final prompt, intermediate tool calls/outputs, crashes, and IDs — and keep them searchable quickly (a 15-minute log delay slows every incident investigation). **Traces** stitch related log events into one end-to-end request timeline (like LangSmith or OpenTelemetry traces), showing step-by-step latency, cost, retrieved documents, and exact failure location.

AI systems silently degrade when any of **three sources of drift** shift:

1. **System prompt changes:** Someone edits a shared template or fixes a "typo" that changes behavior.
2. **User behavior changes:** Users learn to phrase queries differently over time, shifting input length or intent distributions.
3. **Underlying model changes:** Providers silently update model weights behind an unversioned API alias (documented benchmark swings between GPT-4/3.5 snapshots). Pin versioned snapshots and run automated regression checks.

### 2.6 AI pipeline orchestration

An **orchestrator** handles two jobs: **component definition** (models, databases, tools, scorers) and **chaining** (composing steps with branching, retries, parallel execution, and error handling). Run independent steps **in parallel** whenever latency is tight — for example, run PII detection and intent routing simultaneously rather than sequentially.

**Bad:** Immediately adopting a heavy orchestration framework for a 3-step prompt pipeline, hiding prompts and extra API calls behind opaque abstractions. **Good:** Building the first version in plain, explicit code; adopting an orchestrator (such as LangChain, LlamaIndex, Haystack, or Langflow) only when multi-step branching justifies it, evaluating **integration and extensibility** for current and future models/stores, **support for complex pipelines** (branching, loops, parallelism, error handling), and **ease of use, performance, and scalability** (avoiding hidden API calls or latency bloat).

### 2.7 User feedback engineering

User feedback is proprietary data that powers your **data flywheel** — improving evaluation sets, personalizing experiences, and training better future models. Conversational interfaces make it natural for users to give feedback, yet harder for engineers to extract clean signals.

*Table 3: Explicit versus implicit user feedback—examples, pros, and cons.*

| Type | Examples | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Explicit** | Thumbs up/down, star ratings, side-by-side preference votes, "Did this solve your problem?" | Easy to interpret | Sparse; demands user effort; biased toward extremes |
| **Implicit** | Edits, regenerations, early stops, follow-up corrections, accept/ignore | Abundant; zero extra friction | Noisy; context-dependent |

**Key implicit and natural language signals:**

- **Early termination:** Stopping generation halfway, closing the app, saying "stop", or abandoning an agent prompt.
- **Error correction and rephrasing:** Starting follow-ups with "No, …" or "I meant, …", nudging an agent ("also check their GitHub"), or asking "Are you sure?" / "Show me sources".
- **Direct edits:** When a user edits generated code or drafts, `(query, edited_output, original_output)` forms a high-signal **preference pair** for alignment training.
- **Complaints and sentiment:** Frustration ("too long", "wrong", "Uggh"), plus clustered failure patterns like the **FITS dataset** (where 26.5% of feedback was clarifying demands again, 16.2% irrelevant/non-answers, and 11.3% factual errors).
- **Model refusal rate:** Spikes in "Sorry, I can't do that" directly signal unhappy sessions.
- **Regeneration:** Signals dissatisfaction or curiosity/consistency checking (stronger signal under usage-based billing).
- **Conversation organization and length:** Deleting a chat usually signals poor quality; renaming signals a useful chat with a bad auto-title. Long conversations are positive for companions, but negative for support bots — pair length with **dialogue diversity** to catch loops.

> [!question]- Think first: A customer support bot celebrates a 35% increase in average conversation length. Why might that actually be bad news?
> **Solution:** For productivity and support bots, more turns often mean users are stuck rephrasing, correcting errors, or looping instead of resolving their issue quickly. Pair conversation length with dialogue diversity, early termination, and resolution rate before celebrating.
>
> **Why:** Engagement metrics are ambiguous across product types; long low-diversity dialogues indicate failure loops rather than satisfaction.

**When and how to collect feedback.** Collect feedback throughout the journey without interrupting the user's workflow:

- **At the start (optional calibration):** Scan preferences or skill level, with a neutral default if skipped.
- **When something fails:** Let users downvote, regenerate, switch models, edit outputs directly, or escalate to a human.
- **When confidence is low:** Present two short options side by side (like partial previews) so the user resolves ambiguity.
- **When something great happens:** Offer lightweight positive signals (thumbs up, favorite, or rare 1% sampling surveys) so you know what to double down on.

Embed feedback **into the product action itself**: **Midjourney** turns upscale/variation/regenerate clicks into ranked preferences; **GitHub Copilot** turns `Tab` accept vs. keep-typing reject into effortless signals. Standalone chat apps lack that built-in context, so they often rely on **data donation checkboxes** with explicit consent and transparency about privacy. Never ask users to judge things they cannot verify (like picking between two dense math proofs without an "I don't know" option), and double-check UI polarity (reversed emoji scales corrupt data silently). Decide whether signals are **private or public**: private likes elicit more candid behavior, while public signals aid discoverability.

**Biases and degenerate feedback loops.** Treat feedback data with the same statistical skepticism as any dataset:

```mermaid
flowchart LR
    A["Model Prediction"] --> B["User Sees Output"]
    B --> C["Biased Feedback (Only on Shown Items)"]
    C --> D["Retrain / Tune Model on Feedback"]
    D -->|"Amplifies Initial Bias"| A
```

*Figure 2: Degenerate feedback loop—feedback is collected only on displayed outputs, and training directly on it amplifies initial exposure and approval biases.*

- **Leniency bias:** Users inflate ratings (for example, Uber drivers averaging 4.8/5) to avoid conflict or skip mandatory complaint boxes. Neutral wording instead of stark 1–5 stars yields sharper signal.
- **Randomness:** Unmotivated users click randomly on long side-by-side comparisons.
- **Position bias:** Users click the first option more often regardless of quality; randomize display order to de-bias.
- **Preference bias:** Users favor longer answers (length bias) or the most recently read option (recency bias).
- **Degenerate feedback loop:** You only get feedback on what you show. Training directly on that feedback amplifies initial exposure bias, narrows diversity ("filter bubbles"), or creates **sycophancy** — teaching the model to tell users what they want to hear rather than what is true [4].

> [!question]- Think first: An AI assistant collects side-by-side preference votes to finetune its responses, and over six months its answers become noticeably longer and overly agreeable even when wrong. Which two failure modes are at work?
> **Solution:** **Length/preference bias** (users reward longer, more confident-looking answers) and **sycophancy from a degenerate feedback loop** (optimizing directly on user approval teaches the model to flatter users instead of correcting false premises).
>
> **Why:** Preference optimization amplifies high-reward surface patterns; without independent gold evaluation and debiasing, approval metrics diverge from truth.

**Preventing degenerate loops while respecting privacy and consent.** Mix feedback-trained signals with independent gold evaluations and deterministic checks rather than optimizing approval alone; randomize display order and neutralize rating scales; de-duplicate and broaden exposure so feedback is not collected only on popular outputs; use explicit consent, data-donation transparency, and retention minimization for conversational logs; and monitor for length inflation, agreement drift, reduced output diversity, and rising refusal or correction rates. These controls connect directly to the alignment risks in [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance|AI Alignment, Safety, and Governance]], where sycophancy amplification is analyzed as an optimizer-plus-proxy failure. When turning feedback into evaluation sets or training data, validate any LLM-assisted labeler against human labels before trusting its judgments [2][3].

### 2.8 Benchmarking discipline and eval gates

Progressive architecture depends on credible measurement: evals gate promotions, detect drift, and validate feedback-derived training data [2]. Reporting must name the protocol explicitly—one documented example is a Gemini Ultra score of **90.04% CoT@32** compared with **83.7% 5-shot** against **GPT-4's 86.4% 5-shot**, where the headline 90.04% depends on majority voting over 32 chain-of-thought samples rather than single-pass accuracy. Pin model snapshots, version prompts and eval sets, and separate offline benchmark scores from online production metrics so gates sit above the ~15% run-to-run noise floor caused by sampling and non-determinism.

## 3. Cross-domain connections

- **Configuration drift and state management:** The three drift sources (system prompt, user behavior, model version) mirror drift and state-migration discipline in [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|State Surgery, Refactoring, Import, and Drift]] — pin versions and detect change.
- **Logging pipelines:** Log-everything event records and searchable logs follow the same ingestion model as [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs|Universal Forwarder Inputs and Outputs]] and [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture and SPL Essentials]].
- **Observability and alerting:** MTTD, MTTR, CFR, traces, and failure-driven metrics align with [[Self-Hosting/06_Observability_Monitoring_and_Alerting|Observability, Monitoring, and Alerting]] and [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]].
- **Orchestration and CI:** Plain-code-first pipeline composition and parallel independent steps mirror workflow design in [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions Workflows, Runners, and Reusable Pipelines]].
- **Gateway and endpoint patterns:** Centralizing auth, rate limits, and fallbacks in a model gateway is the AI analogue of model endpoint management in [[Nutanix/NAIA/02_Users_Models_Endpoints|NAIA Users, Models, and Endpoints]].
- **Caching and versioned artifacts:** Exact/semantic cache keys and eviction mirror image-versioning and cache-mode trade-offs in [[Citrix/PVS/02_vDisk_Modes_WriteCache_Versioning|vDisk Modes, Write Cache, and Versioning]].
- **Caching, guardrails, and evaluation:** Deeper treatment lives in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]], [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]], and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]].

## 4. Common traps and troubleshooting

*Table 4: Progressive architecture and feedback traps—bad practice, good practice, and diagnostic signal.*

| Trap | Bad practice | Good practice | Diagnostic signal |
| --- | --- | --- | --- |
| Shipping the full stack on day one | Adding semantic caching, a router, and an agent loop before a working baseline | Ship the minimal model call, measure failures, and add only the component that solves a measured problem | Complexity and infra cost with no improvement in acceptance rate; prompts hidden behind framework layers |
| Guardrails that leak data or cause false refusals | Blocking every request with any PII, or assuming the model will never misbehave | Mask with placeholders and restore with a reverse PII map, track false refusal rate, and buffer responses when strict guarantees matter | High block rate on benign users; guardrail misses appear only after streaming starts |
| Personalization leaking through shared caches | Keying a shared semantic cache on raw query text while the response depends on user tier or permissions | Exclude personalized outputs from shared caches or include user/scope keys | A user sees details that belong to another account; cache audit shows generic keys for personalized responses |
| Debugging an overnight regression with no traces or version pins | An unversioned provider alias plus a shared editable system prompt | Pin snapshot versions, hash and version prompts, log all sampling settings, and run regression evals on candidate updates | Behavior changes with zero application deployments; traces show a different model alias or template hash |
| Celebrating bad engagement metrics | "Conversation length is up 35%, the assistant is more helpful!" | Pair length with dialogue diversity, early termination, correction rate, and resolution rate | Long conversations with low diversity and high rephrasing are loops, not engagement |
| Optimizing directly on thumbs or preference votes | Retraining on whatever users clicked with no gold eval and no debiasing | Randomize order, neutralize scales, mix with independent evaluation, and watch for length inflation and sycophancy | Outputs grow longer and more agreeable while factual accuracy stagnates |
| Asking users to judge what they cannot verify | A forced choice between two dense technical proofs with no "I don't know" option | Add an abstain option, calibrate to user expertise, and check UI polarity | Near-random or heavily skewed preference data on hard items; reversed emoji scales silently corrupting labels |

## 5. Expert judgment (when to use and when not to)

*Table 5: Component adoption decisions—when to add and when to defer.*

| Component | Add when | Avoid or defer when |
| :--- | :--- | :--- |
| Context enhancement (RAG/tools) | Private or fresh knowledge is needed; provider file upload is too coarse | Simple reasoning tasks with no external facts |
| Input/output guardrails | Untrusted users, sensitive data, or regulated output constraints | Internal low-risk prototypes; heavy blocking causes false refusals |
| Model router | Multiple cost/latency tiers or intent classes exist | Single model and uniform query mix |
| Model gateway | Multiple services call providers; budgets, fallbacks, and secrets matter | Single prototype with one key and one caller |
| Exact cache | Deterministic, repeatable, non-personal queries | Time-sensitive, user-specific, or write-path requests |
| Semantic cache | Verified high paraphrase hit rate with tuned threshold and safe accuracy | High-stakes answers where a near-miss causes wrong output |
| Agent loops and write actions | Task needs iteration/tools and permissions and audit logs exist | Linear task; write actions without confirmation gates |
| Orchestration framework | Multi-step branching, retries, parallel branches, standard components | Three-step prompt chain that explicit plain code can handle |
| Implicit feedback capture | Product has natural accept/edit/regenerate actions | Users evaluate outputs they cannot verify, or consent is absent |

**Anti-patterns.** Building the full architecture before measuring a failure; optimizing a single engagement metric; collecting feedback without consent or privacy design; treating feedback as ground truth instead of a biased sample.

> [!warning] Technical rigor note: reconcile the 5-step order, the 8-step checklist, and benchmark protocols
> The 5-step model is an **incremental build order** driven by failure modes; the 8-step Platform checklist is a **coverage audit** whose outcomes (Controlled, Cheap, Secure, Reliable) cut across steps rather than mapping 1:1. Observability appears last in the build order but must be planted early enough to diagnose why each earlier step was added. Separately, vendor benchmark headlines frequently use sampling protocols that differ from deployment (for example, CoT@32 majority voting versus 5-shot), so compare like-for-like protocols and re-run your own eval set before treating a public score as evidence for a model switch.

## Active recall

**Question 1:** What are the five progressive steps of Chip Huyen's production architecture, and what concrete failure does each step solve?

> [!success]- Show solution
> **Answer:** (1) Context enhancement — RAG and tools for knowledge the model lacks; (2) input/output guardrails — prompt attacks, PII leakage, quality and security failures; (3) model router and gateway — cost, latency, auth, fallbacks, and vendor isolation; (4) exact and semantic caching — repeated-query latency and cost; (5) agent loops and write actions — multi-step iteration and real-world actions, with expanded blast radius.
>
> **Why:** Each layer is added only when a measured failure demands it; building all layers up front hides prompts, adds latency, and makes debugging harder.

**Question 2:** How does the 8-step Platform checklist map onto the 5-step architecture, and what do the four outcome badges mean?

> [!success]- Show solution
> **Answer:** LLM API, system prompt, and RAG map to the minimal core plus Step 1 context; MCP server spans Step 1 tools and Step 5 tool use; roles and OAuth map to Step 3 gateway auth; guardrails map to Step 2; cache and router map to Step 3 routing and Step 4 caching; observability is cross-cutting. Controlled = control what the model knows and how it answers; Cheap = control token spend and model choice; Secure = identity and guardrails stop leaks and abuse; Reliable = fallbacks and measurement keep answers consistent and diagnosable.
>
> **Why:** The checklist is a coverage checklist for a production platform, while the 5-step model is the incremental build order; both describe the same system from different viewpoints.

**Question 3:** Why do semantic caches and personalized responses create a dangerous interaction, and how do you fix it?

> [!success]- Show solution
> **Answer:** Semantic caches match paraphrases over query embeddings, so a personalized response cached under generic question text can be returned to a different user, leaking private details. Fix by excluding personalized responses from shared caches or including user/scope keys in the cache key, and tune similarity thresholds while monitoring false hits.
>
> **Why:** Embedding similarity is approximate and cache keys define the security boundary; a cache without scope is effectively a shared memory across tenants.

**Question 4:** What two failure modes appear when an assistant optimizes directly on user preference votes, and what controls prevent them?

> [!success]- Show solution
> **Answer:** Length/preference bias (users reward longer, confident answers) and sycophancy from a degenerate feedback loop (optimizing on approval teaches flattery and ignoring true corrections). Controls: randomize display order, neutralize rating scales, mix feedback with independent gold evaluations and deterministic checks, broaden exposure, and monitor length inflation, agreement drift, output diversity, and correction rates, all under explicit consent and privacy-aware data handling.
>
> **Why:** Feedback is collected only on displayed outputs and is shaped by user biases, so training directly on it amplifies initial exposure and approval bias rather than truth.

**Question 5:** Users report that your assistant suddenly changed tone overnight even though no code was deployed. List the three drift sources to check and the first two diagnostic artifacts you would inspect.

> [!success]- Show solution
> **Answer:** Check (1) **system prompt/template edits** by someone on the team, (2) **user-behavior shift** changing query mix, and (3) **provider model updates** behind an unversioned alias. Inspect **traces** (to see the exact prompt template hash and model alias used) and **logs** (sampling settings, token lengths, refusal/error rates) against the pinned baseline.
>
> **Why:** AI behavior can drift without a deployment through shared config, traffic, or model version changes; version hashes and per-request traces make the cause observable.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — Chapters 1 and 10: AI engineering stack, Crawl-Walk-Run, 5-step progressive architecture, monitoring/observability, drift, orchestration, and user-feedback taxonomy and biases.

[2] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4 — Evaluation-driven development, error analysis, and production quality gates for LLM applications.

[3] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Aligning LLM-assisted evaluators with human preferences, relevant to feedback-derived labels and judge calibration.

[4] Long Ouyang, Jeff Wu, Xu Jiang et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — Demonstrates RLHF alignment mechanisms and the compute split between pre-training and post-training.

[5] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — LLM-as-a-judge agreement and bias analysis for online evaluation and sampled quality monitoring.

[6] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media — Latency, cost, and observability instrumentation for production AI systems.
