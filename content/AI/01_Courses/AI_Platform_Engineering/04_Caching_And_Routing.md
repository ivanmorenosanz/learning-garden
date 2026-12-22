---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "LiteLLM — Router and fallbacks documentation"
  - "Microsoft Azure API Management — AI gateway capabilities"
  - "OpenAI — Prompt caching guide"
  - "Anthropic — Prompt caching documentation"
  - "Redis — LangCache and semantic caching documentation"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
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
updated: 2026-12-22
---

# 04 — Caching and Routing

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] · Prev: [[AI/01_Courses/AI_Platform_Engineering/03_Identity_Roles_And_OAuth|03 — Identity, roles, and OAuth]] · Next: [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|05 — Guardrails and safety]]

**In one sentence:** Caching and routing turn a working prototype into an affordable service by avoiding unnecessary model calls and sending each query to the cheapest adequate model with a safe fallback.

## Chapter objective

By the end of this chapter you will be able to:

- Place the four cache layers — prompt, exact-match, semantic, and retrieval or tool — and choose TTLs and invalidation triggers.
- Construct cache keys that include authorization scope, prompt version, model, and retrieval parameters so caches cannot leak across users.
- Calibrate a semantic-cache threshold and decide which content is low-risk enough to cache.
- Design intent routing, complexity cascades, model and region fallbacks, budgets, and gateway policy.
- Measure whether caching and routing actually improve cost, latency, and quality.

## Prerequisites

- Completed [[AI/01_Courses/AI_Platform_Engineering/03_Identity_Roles_And_OAuth|Chapter 03 — Identity, roles, and OAuth]].
- Read [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]] for prefix-cache ordering and context budgets.
- Read [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]] for the full architecture, gateway configuration, and metrics.
- Optional depth: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]] for cascade economics and routing evaluation.

## Guided walkthrough

In a typical retrieval-augmented chatbot, most tokens are input tokens sent on every turn: the same system prompt, the same tool schemas, and frequently repeated questions. Caching and routing attack exactly those two costs.

### Key idea 1 — Four cache layers, four risk profiles

| Layer | What is cached | Typical TTL | Savings | Risk |
|---|---|---|---|---|
| **1. Prompt cache (KV prefix)** | Byte-identical static prefix: system prompt, tool schemas, static docs | Provider-managed, minutes to an hour | 50–90% of cached input price | None if the prefix is truly static |
| **2. Exact-match response cache** | Full answer for an identical normalized request | Hours to a day, or until version changes | 100% of model cost on hit | Stale answers if invalidation is missing |
| **3. Semantic response cache** | Answer for a semantically similar question | Hours to days, low-risk topics only | 100% of model cost on hit | Wrong answer if threshold or scope is wrong |
| **4. Retrieval or tool cache** | Embeddings, hybrid search results, read-only tool responses | Seconds to minutes | Latency and API quota | Stale live data |

Start with the prompt cache because it carries no correctness risk. Verify `usage.prompt_tokens_details.cached_tokens` is positive and target at least 60–80% of the prefix. Write tools must never be cached because side effects must always execute.

### Key idea 2 — The cache key must include authorization scope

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

> [!question]- Think first: Reindexing a documentation set happens while an exact-match cache is live. Which key field makes the old answers stop serving?
> The `index_version` inside `retrieval_params`, or an explicit namespace bump. Without it, stale answers survive the reindex until TTL expiry.

### Key idea 3 — Semantic caching with a calibrated threshold

Semantic caching embeds the question and looks for a close previous match within the same scope. Start with a cosine similarity threshold in the **0.95–0.96 range** on a normalized embedding model, then calibrate on sampled traffic. The threshold is not a magic constant: test negation pairs, number and date changes, entity swaps, and personalized queries against your own domain.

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

```mermaid
flowchart LR
    Q["User question + scope"] --> L2{"2. Exact cache<br/>sha256 key"}
    L2 -->|"hit"| OUT["Answer + citations"]
    L2 -->|"miss"| L3{"3. Semantic cache<br/>cosine 0.95-0.96"}
    L3 -->|"hit"| OUT
    L3 -->|"miss"| L1["1. Prompt cache<br/>static prefix KV"]
    L1 --> LLM["LLM generation"]
    LLM --> L4[("4. Retrieval/tool cache<br/>chunks · read-only tools")]
    LLM --> OUT
    OUT --> STORE[("Store in exact/semantic cache<br/>with TTL + scope")]
```

### Key idea 4 — Routing: intent, complexity, and cascade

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

Add model fallback, region fallback, provider fallback, retries with jitter, per-user quotas, per-team budgets, and hard caps on steps and tokens. Keep routing policy in a gateway rather than hard-coded in application code. A gateway such as LiteLLM Proxy or Azure API Management centralizes model aliases, fallbacks, retries, cooldowns, token limits, and semantic cache policies.

### Key idea 5 — Measure the system, not the cache hit rate

Track prompt-cache hit share, exact and semantic hit rates, semantic-cache precision on sampled hits, escalation rate, cost per resolved question, p95 latency, and user-visible error rate. Semantic-cache precision should be sampled weekly and kept very high. Cost per resolved question should decline month over month; if it does not, the cache is hiding a regression elsewhere.

> [!question]- Think first: Semantic-cache hit rate jumps to 40% after lowering the threshold to 0.80, and users report wrong product-limit answers. What went wrong?
> The threshold is far too low for confident semantic matching, and the cache likely includes personalized or high-risk queries. Restore the 0.95–0.96 starting range, restrict semantic caching to low-risk content, and include the ACL scope in the key and filter.

## Practical application

Instrument one pipeline with the four cache layers in observation mode only. Log the normalized key, scope hash, prompt version, and hit or miss outcome without serving cached answers yet.

```text
echo "sample key" | sha256sum
```

A correct result shows a stable prompt-cache share above 60% after warm-up, a description of every cache key containing the scope hash, and a sampled precision report for semantic candidates. A failing result shows cache hits crossing scopes, changing prompt versions without invalidation, or live data cached for hours.

## Active recall

**Question 1:** Which fields must appear in an exact-match cache key, and why?

> [!info]- Solution
> **Answer:** Normalized question, ACL scope hash, prompt version, model identifier, and retrieval parameters including index version.
>
> **Why:** Each field can change the correct answer; omitting scope leaks data, and omitting versions serves stale answers after a change.

**Question 2:** Why is prompt caching always the first optimization?

> [!info]- Solution
> **Answer:** It saves on the static prefix without any correctness risk, provided the prefix is byte-identical.
>
> **Why:** Every call otherwise pays full input price for system prompt, tool schemas, and static references that rarely change.

**Question 3:** What does a low semantic-cache threshold break in practice?

> [!info]- Solution
> **Answer:** Questions with flipped negation, different dates or numbers, or different entities match the wrong cached answer.
>
> **Why:** Cosine similarity is approximate, so threshold calibration plus low-risk content selection and scope-aware keys are required.

**Question 4:** Why keep routing policy in a gateway instead of application code?

> [!info]- Solution
> **Answer:** Model names, fallbacks, retries, and budgets become configuration changes with centralized observability and consistent behavior across services.
>
> **Why:** Hard-coded model names make safe migrations and incident response impossible without redeploying every application.

## Further investigation

- Canonical mechanics: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]].
- Context economics: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].
- Cascade evaluation: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]].
- Cross-domain notes: [[Citrix/PVS/02_vDisk_Modes_WriteCache_Versioning|vDisk Modes, Write Cache, and Versioning]] for cache persistence trade-offs, and [[Nutanix/NAIA/02_Users_Models_Endpoints|Users, Models, and Endpoints]] for endpoint routing.

## Technical rigor note

> [!warning] Technical rigor note
> The source notes disagreed on the semantic-cache threshold: one diagram and code sketch used `0.96` while the rule text said 0.95. Treat **0.95–0.96 as a starting range** for cosine similarity on a normalized embedding model, then calibrate on domain-specific false-positive pairs before enabling the cache. Gateway examples in the original notes also used dated model names and API versions such as `azure/gpt-4o`, `azure/gpt-4o-mini`, and `api_version: "2024-10-21"`. Verify current model identifiers, deployment names, API versions, and cache discounts against vendor documentation before production use.
