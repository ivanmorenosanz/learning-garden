---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen (2025), AI Engineering: Building Applications with Foundation Models, Ch. 10"
  - "Vaswani et al., Attention Is All You Need (2017), arXiv:1706.03762"
  - "Ong et al., RouteLLM: Learning to Route LLMs with Preference Data (2024), arXiv:2406.18665"
  - "Snell et al., Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters (2024), arXiv:2408.03314"
  - "Liu et al., Lost in the Middle: How Language Models Use Long Contexts (2023), arXiv:2307.03172"
  - "Malkov & Yashunin, Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs (2016), arXiv:1603.09320"
  - "LiteLLM — Router and fallbacks documentation"
  - "Microsoft Azure API Management — AI gateway capabilities"
  - "OpenAI and Anthropic — Prompt caching documentation"
  - "Redis — LangCache and semantic caching documentation"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]]"
tags:
  - ai
  - ai-engineering
  - course
  - caching
  - routing
  - cost-optimization
created: 2026-12-22
updated: 2026-12-24
---

# 04 — Caching and routing

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Theme: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering#Theme 2 — Secure, cheap, and observable operations|Theme 2 — Secure, cheap, and observable operations]] · Prev: [[AI/01_Courses/AI_Platform_Engineering/03_Identity_Roles_And_OAuth|03 — Identity, roles, and OAuth]] · Next: [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|05 — Guardrails and safety]]

> [!abstract] Abstract
> In a retrieval-augmented assistant, most billed tokens are repeated input tokens, and most latency comes from model generation, so cost and speed improve through two complementary controls: caching and routing [1]. Four cache layers operate at different risk profiles — provider KV-prefix caching that reuses the static prompt [2], exact-match response caches keyed by normalized request plus authorization scope, approximate semantic caches using vector similarity search [3], and short-lived retrieval or tool caches. Routing sends easy queries to cheaper tiers and escalates on verifier failure or low confidence; learned routers trained on preference data can approach frontier quality at a fraction of cost [4], and inference-time compute can be scaled selectively [5]. This chapter covers cache layering, scope-safe keys, semantic-threshold calibration, gateway-centered routing, and the metrics that show whether savings are real.

**In one sentence:** Caching and routing turn a working prototype into an affordable service by avoiding unnecessary model calls and sending each query to the cheapest adequate model with a safe fallback.

**If you remember only one thing:** Every cache key and cache filter must include the caller's effective authorization scope and version identifiers — a cache hit that crosses users or ignores a reindex is a data leak or a stale answer.

> [!info] New to caching and routing?
> Imagine a busy restaurant kitchen. The signboard with the fixed menu and house rules is pre-printed once and reused all day (prompt cache); if someone orders "the usual" you hand over the identical plate you already made (exact cache); if someone orders "something like the pasta" you decide whether it is close enough to an existing dish (semantic cache) — a risky judgment if they said "not the pasta"; and a host seats simple orders at the quick counter and complex ones at the chef's table (routing).

## 1. Four cache layers, four risk profiles

In a typical retrieval-augmented chatbot, most tokens are input tokens sent on every turn: the same system prompt, the same tool schemas, and frequently repeated questions. Caching and routing attack exactly those two costs.

| Layer | What is cached | Typical TTL | Savings | Risk |
| --- | --- | --- | --- | --- |
| **1. Prompt cache (KV prefix)** | Byte-identical static prefix: system prompt, tool schemas, static docs | Provider-managed, minutes to an hour | 50–90% of cached input price | None if the prefix is truly static |
| **2. Exact-match response cache** | Full answer for an identical normalized request | Hours to a day, or until version changes | 100% of model cost on hit | Stale answers if invalidation is missing |
| **3. Semantic response cache** | Answer for a semantically similar question | Hours to days, low-risk topics only | 100% of model cost on hit | Wrong answer if threshold or scope is wrong |
| **4. Retrieval or tool cache** | Embeddings, hybrid search results, read-only tool responses | Seconds to minutes | Latency and API quota | Stale live data |

*Table 1: Four cache layers with their TTLs, savings profile, and correctness risk [1][2].*

Start with the prompt cache because it carries no correctness risk. Verify `usage.prompt_tokens_details.cached_tokens` is positive and target at least 60–80% of the prefix. The mechanism is the transformer KV cache: identical prefix tokens produce identical key and value projections that the provider can reuse across requests [2]. Write tools must never be cached because side effects must always execute.

> [!question]- Think first: Why does caching a `POST /refund` tool response break both correctness and safety, while caching a `GET /fx-rate` response is acceptable with a short TTL?
> **Solution:** The refund call has a side effect that must execute once per approved request; returning a cached "success" could hide a missing refund or replay it. The FX rate read is idempotent but time-sensitive, so a short TTL bounds staleness. Cache only idempotent, read-only results whose staleness is acceptable.

## 2. The cache key must include authorization scope

The exact-match key is a hash of everything that can change the answer: normalized question, effective ACL scope, prompt version, model identifier, and retrieval parameters.

```text
key = sha256(
    normalized_question
  + "|" + acl_scope_hash
  + "|" + prompt_version
  + "|" + model_id
  + "|" + retrieval_params
)
```

If the key omits the user's authorization scope, one user can receive an answer built from documents another user was allowed to see. Always include a hash of the effective scope — never the raw token — and never share cache entries across tenants. Invalidation then becomes automatic when permissions change and explicit when documents, prompts, or models change.

```mermaid
flowchart LR
    Q["User question + scope hash"] --> L2{"2. Exact cache<br/>sha256 key"}
    L2 -->|"hit"| OUT["Answer + citations"]
    L2 -->|"miss"| L3{"3. Semantic cache<br/>cosine 0.95-0.96"}
    L3 -->|"hit"| OUT
    L3 -->|"miss"| L1["1. Prompt cache<br/>static prefix KV"]
    L1 --> LLM["LLM generation"]
    LLM --> L4[("4. Retrieval/tool cache<br/>chunks · read-only tools")]
    LLM --> OUT
    OUT --> STORE[("Store in exact/semantic cache<br/>with TTL + scope")]
```

*Figure 1: Request path through the four cache layers. Exact and semantic caches short-circuit generation; prompt and retrieval caches reduce the cost and latency of calls that still reach the model [1][2].*

> [!question]- Think first: Reindexing a documentation set happens while an exact-match cache is live. Which key field makes the old answers stop serving?
> **Solution:** The `index_version` inside `retrieval_params`, or an explicit namespace bump. Without it, stale answers survive the reindex until TTL expiry.

## 3. Semantic caching with a calibrated threshold

Semantic caching embeds the question and looks for a close previous match within the same scope. Approximate nearest-neighbor indexes such as HNSW make this lookup fast enough for online use [3]. Start with a cosine similarity threshold in the **0.95–0.96 range** on a normalized embedding model, then calibrate on sampled traffic. The threshold is not a magic constant: test negation pairs, number and date changes, entity swaps, and personalized queries against your own domain.

$$\text{hit} \iff \max_{j \in \mathcal{S}(u)} \cos\big(e(q), e(q_j)\big) \ge \tau$$

Symbol legend: $q$ is the incoming question, $e(\cdot)$ is the normalized embedding function, $\mathcal{S}(u)$ is the set of cached questions within user $u$'s ACL scope, $\tau \in [0,1]$ is the calibrated similarity threshold, and $\text{hit}$ means the top match's stored answer is returned.

```python
# Sketch: Redis with vector search plus a scope filter.
def semantic_lookup(question: str, scope_hash: str, threshold=0.95):
    emb = embed(question)
    hits = redis.ft("semcache").search(
        query_vector=emb, filter=f"@scope:{scope_hash}", k=3
    )
    if hits and hits[0].score >= threshold:
        return hits[0].answer, hits[0].citations
    return None
```

Restrict semantic caching to stable, low-risk content such as FAQs, definitions, and general explanations. Never cache personalized results, live KPIs, or time-sensitive answers. Include the scope in both the key and the filter, use short negative caching for genuine "not found in corpus" results, and never cache abstentions caused by a retrieval outage. Sanitize before caching so injected text cannot poison future answers.

| Content class | Semantic cache? | Exact cache? | Typical TTL | Reason |
| --- | --- | --- | --- | --- |
| Stable FAQ or definition | Yes | Yes | Hours to days | Low-risk, little personalization |
| Personalized or tenant-specific answer | No | Within same user scope only | Short | Leakage and staleness risk |
| Live KPI or financial figure | No | No (or seconds) | Seconds | Must reflect current data |
| Abstention from retrieval outage | No | No | None | Would suppress recovery |
| Write or action tool result | No | No | None | Side effects must execute |
| Genuine "not found in corpus" | No | Short negative TTL | Minutes | Saves cost without hiding updates |

*Table 2: Which content classes are safe to cache semantically, exactly, or not at all.*

## 4. Routing: intent, complexity, and cascade

Intent routing sends the query to the right pipeline: documentation search, analytics tool, ticketing tool, small talk, or unsafe request. Complexity routing sends simple questions to a cheap model and escalates to a frontier model when a verifier detects low confidence, a citation failure, or a tool error. A cascade only pays off when the cheap tier passes quality checks reliably; measure the escalation rate and the quality of escalated answers rather than assuming savings.

```mermaid
flowchart LR
    Q["Question"] --> C{"Complexity check<br/>length · tools · ambiguity · history"}
    C -->|"simple / FAQ"| M1["Cheap model"]
    C -->|"complex / multi-tool"| M2["Frontier model"]
    M1 --> V{"Verifier<br/>faithfulness + citation + tool success"}
    V -->|"pass"| A["Answer"]
    V -->|"fail or low confidence"| M2
    M2 --> A
    M1 -.->|"429 / 5xx"| FB["Fallback region or provider"]
    M2 -.->|"429 / 5xx"| FB
```

*Figure 2: Two-stage routing with a cheap-model cascade, verifier-triggered escalation, and provider or region fallback [4][5].*

Learned routers demonstrate that a small model trained on preference data can decide which queries need the strong model, approximating the quality of always-frontier routing at much lower expected cost [4]. For reasoning-heavy workloads, spending more test-time compute on hard queries — rather than routing every query to the largest model — is the same economic principle applied to reasoning tokens [5]. The cascade cost per query is

$$\mathbb{E}[\text{cost}] = c_{\text{cheap}} + p_{\text{esc}} \cdot c_{\text{frontier}}$$

Symbol legend: $c_{\text{cheap}}$ is the cost of the cheap-tier call including any verifier, $c_{\text{frontier}}$ is the escalated call cost, and $p_{\text{esc}}$ is the measured fraction of queries that fail the verifier or route directly to the frontier tier.

> [!note] Worked numerical example
> Suppose 10,000 queries cost $\USD USD 0.002 on the cheap tier and $\USD USD 0.02 on the frontier tier, and the measured escalation rate is 25%. Then expected cost per query $= 0.002 + 0.25 \times 0.02 = \USD USD 0.007, or $\USD USD 70 per day, versus $\USD USD 200 per day if every query used the frontier tier — a 65% saving. If escalation rises to 60%, expected cost rises to USD 0.002 + 0.6 \times 0.02 = \USD USD 0.014, cutting the saving to 30%, so escalation rate must be monitored continuously.

Add model fallback, region fallback, provider fallback, retries with jitter, per-user quotas, per-team budgets, and hard caps on steps and tokens. Keep routing policy in a gateway rather than hard-coded in application code. A gateway such as LiteLLM Proxy or Azure API Management centralizes model aliases, fallbacks, retries, cooldowns, token limits, and semantic cache policies.

## 5. Measure the system, not the cache hit rate

Track prompt-cache hit share, exact and semantic hit rates, semantic-cache precision on sampled hits, escalation rate, cost per resolved question, p95 latency, and user-visible error rate. Semantic-cache precision should be sampled weekly and kept very high. Cost per resolved question should decline month over month; if it does not, the cache is hiding a regression elsewhere.

| Metric | Definition | Target direction | Failure it detects |
| --- | --- | --- | --- |
| Prompt-cache hit share | Cached input tokens / total input tokens | High (60–80%+) | Dynamic value inside static prefix |
| Exact-cache hit rate | Exact hits / eligible requests | High on repeat traffic | Low reuse or missing cache scope |
| Semantic-cache precision | Correct cached answers / sampled semantic hits | Very high | Threshold too low or unsafe content cached |
| Escalation rate | Escalated queries / cheap-tier queries | Stable and measured | Cheap tier quality drift |
| Cost per resolved question | Total spend / successful resolutions | Declining | Cache hiding a quality or tool regression |
| p95 TTFT and latency | 95th percentile response times | Within SLO | Upstream saturation or cache miss storm |

*Table 3: Operational metrics that prove caching and routing improve the system rather than only moving counters.*

> [!question]- Think first: Semantic-cache hit rate jumps to 40% after lowering the threshold to 0.80, and users report wrong product-limit answers. What went wrong?
> **Solution:** The threshold is far too low for confident semantic matching, and the cache likely includes personalized or high-risk queries. Restore the 0.95–0.96 starting range, restrict semantic caching to low-risk content, and include the ACL scope in the key and filter.

Threshold values and gateway identifiers require local calibration before adoption, as noted below.

> [!warning] Technical rigor note
> The source notes disagreed on the semantic-cache threshold: one diagram and code sketch used `0.96` while the rule text said 0.95. Treat **0.95–0.96 as a starting range** for cosine similarity on a normalized embedding model, then calibrate on domain-specific false-positive pairs before enabling the cache. Gateway examples in the original notes also used dated model names and API versions such as `azure/gpt-4o`, `azure/gpt-4o-mini`, and `api_version: "2024-10-21"`. Verify current model identifiers, deployment names, API versions, and cache discounts against vendor documentation before production use.

## 6. Practical application

Instrument one pipeline with the four cache layers in observation mode only. Log the normalized key, scope hash, prompt version, and hit or miss outcome without serving cached answers yet.

```text
echo "sample key" | sha256sum
```

A correct result shows a stable prompt-cache share above 60% after warm-up, a description of every cache key containing the scope hash, and a sampled precision report for semantic candidates. A failing result shows cache hits crossing scopes, changing prompt versions without invalidation, or live data cached for hours.

## Key takeaways

- Order optimizations by risk: start with the KV prompt cache, then exact cache, then semantic cache, and cache only idempotent read-only retrieval or tool results.
- Every cache key and cache filter must include the effective ACL scope hash, prompt version, model identifier, retrieval parameters, and index version.
- Calibrate semantic-cache thresholds around 0.95–0.96 on your own domain, restrict it to stable low-risk content, and sample precision weekly.
- Route by intent and complexity, escalate through a verifier, and measure escalation rate and quality rather than assuming cascade savings.
- Distribute routing, fallbacks, retries, quotas, and budgets through a gateway so policy is configuration, not application code.
- Evaluate caching and routing by cost per resolved question alongside latency, error rate, and quality — not by hit rate alone.

## Chapter exam

Pass bar: answer all questions without notes or AI, and score at least 6/8 before continuing to Chapter 05. Practice the drills in [[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00_Study_Plan]].

### Question 1
Which fields must appear in an exact-match cache key, and why?

> [!success]- Show solution
> **Answer:** Normalized question, ACL scope hash, prompt version, model identifier, and retrieval parameters including index version.
>
> **Why:** Each field can change the correct answer; omitting scope leaks data, and omitting versions serves stale answers after a change.

### Question 2
Why is prompt caching always the first optimization?

> [!success]- Show solution
> **Answer:** It saves on the static prefix without any correctness risk, provided the prefix is byte-identical.
>
> **Why:** Every call otherwise pays full input price for system prompt, tool schemas, and static references that rarely change.

### Question 3
What does a low semantic-cache threshold break in practice?

> [!success]- Show solution
> **Answer:** Questions with flipped negation, different dates or numbers, or different entities match the wrong cached answer.
>
> **Why:** Cosine similarity is approximate, so threshold calibration plus low-risk content selection and scope-aware keys are required.

### Question 4
Why keep routing policy in a gateway instead of application code?

> [!success]- Show solution
> **Answer:** Model names, fallbacks, retries, and budgets become configuration changes with centralized observability and consistent behavior across services.
>
> **Why:** Hard-coded model names make safe migrations and incident response impossible without redeploying every application.

### Question 5
Compute the expected cascade cost per query and daily cost for 10,000 queries when cheap tier costs $\$0.002$, frontier costs $\$0.02$, and escalation rate is 40%. Compare with always-frontier.

> [!success]- Show solution
> **Answer:** Expected cost $= 0.002 + 0.40 \times 0.02 = \$0.010$ per query, or $\$100$ per day. Always-frontier is $10{,}000 \times 0.02 = \$200$ per day, so the cascade saves 50%.
>
> **Why:** Cheap-tier cost is paid on every query while frontier cost is paid only on the escalated fraction; the escalation rate is the dominant sensitivity term.

### Question 6
A product manager proposes caching the response of a `GET /orders/{id}` tool for 24 hours to cut latency. What must be checked before agreeing?

> [!success]- Show solution
> **Answer:** Whether the tool result is user-scoped and time-sensitive; the cache key or filter must include the user's ACL/tenant scope and order state, and the TTL must match how quickly orders change. For most order systems a 24-hour TTL is too stale; a short TTL or event-based invalidation on order updates is safer, and it must never be cached across users.
>
> **Why:** Read-only does not mean non-sensitive or immutable; caching authority must follow scope and freshness requirements.

### Question 7
Monthly cost per resolved question rises even though the exact-cache hit rate rose from 20% to 45%. Give two plausible explanations and the trace metric you check for each.

> [!success]- Show solution
> **Answer:** (1) The cache returns stale or wrong answers that cause re-asks and user abandonment, so resolved-question denominator drops — check semantic/exact answer quality samples and thumbs-down rate on cache hits. (2) Cache misses on the remaining traffic now escalate more often or retrieve more chunks — check escalation rate and token usage per miss. Also check that cache hits are not bypassing citation validation or triggering retries.
>
> **Why:** Hit rate counts served entries but not correctness; cost per resolved question is tied to successful outcomes, so a hit can be cheap and still harm the ratio.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Primary book treatment of caching, routing, and production cost architecture for foundation-model applications.

[2] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Defines the KV cache that provider prefix caching reuses when token prefixes match.

[3] Yu. A. Malkov, D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs.* arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — Introduces HNSW approximate nearest-neighbor indexing used for fast vector similarity lookup.

[4] Isaac Ong, Amjad Almahairi, Vincent Wu et al. (2024). *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — Trains cost-aware routers from preference data to send queries to strong or weak models.

[5] Charlie Snell, Jaehoon Lee, Kelvin Xu et al. (2024). *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters.* arXiv:2408.03314. https://arxiv.org/abs/2408.03314 — Shows selective test-time compute scaling can substitute for larger model parameters on hard queries.

[6] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Documents long-context positional bias that motivates compact, ordered context and caching discipline.

**Next chapter:** continue to [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|05 — Guardrails and safety]], where cached and generated outputs pass through deterministic safety checkpoints.