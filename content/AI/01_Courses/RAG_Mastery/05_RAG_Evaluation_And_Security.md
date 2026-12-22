---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "RAGAS Documentation — Available Metrics"
  - "Microsoft Azure Architecture Center — RAG LLM Evaluation Phase"
  - "Anthropic — Demystifying Evals for AI Agents"
  - "OWASP Top 10 for LLM Applications (2025)"
  - "OWASP — RAG Security Cheat Sheet"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]]"
tags:
  - ai
  - ai-engineering
  - course
  - rag
  - evaluation
  - security
  - ragas
  - acl
created: 2026-12-22
updated: 2026-12-22
---

# 05 — RAG Evaluation and Security

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] · Prev: [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 — Hybrid retrieval, query rewriting, and reranking]] · Next: none

**In one sentence:** RAG quality must be measured separately at the retriever and generator, and RAG data must be protected with ACL pre-filtering, ingestion sanitization, and least privilege against indirect prompt injection and embedding inversion.

## Chapter objective

By the end of this chapter you will be able to:

- Compute Recall@K, Precision@K, average precision, reciprocal rank, and NDCG@K on a worked retrieval result.
- Separate retrieval metrics from generation metrics and apply context recall, context precision, faithfulness, and answer relevancy.
- Distinguish chunk-level retrieval recall from claim-level context recall and explain what each diagnoses.
- Enforce the three non-negotiable RAG access-control rules.
- Defend against indirect prompt injection, data poisoning, and embedding inversion with layered controls.

## Prerequisites

- Completed [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|Chapter 04 — Hybrid retrieval, query rewriting, and reranking]].
- Read [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]] for full metric definitions and evaluation workflows.
- Read [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]] for the ACL enforcement sequence and broader OWASP control map.
- Read [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]] for the full five-checkpoint guardrail stack.

## Guided walkthrough

A RAG pipeline has two independent failure points: the retriever may fail to fetch the right chunk, or the generator may fail to synthesize it faithfully. Evaluating both separately tells you where to invest.

### Key idea 1 — Golden-set IR metrics by hand

Suppose a query has two relevant chunks in the corpus, `C_gold1` and `C_gold2`, and the retriever returns top four: `C_gold1` at rank 1, a noise chunk at rank 2, `C_gold2` at rank 3, and another noise chunk at rank 4.

| Metric | Formula | Result | What it measures |
|---|---|---|---|
| **Recall@K** | relevant in top K divided by total relevant | 2/2 = 1.00 | Coverage: did all needed facts reach the prompt? |
| **Precision@K** | relevant in top K divided by K | 2/4 = 0.50 | Signal-to-noise ratio of retrieved context |
| **Average precision@K** | average of precision at each relevant rank | (1/1 + 2/3) / 2 = 0.833 | Ranking quality, rewarding early relevant hits |
| **Reciprocal rank** | 1 divided by rank of first relevant chunk | 1.00 | How high the first useful chunk appears; averaged as MRR |
| **NDCG@K** | DCG divided by ideal DCG, with $\text{DCG} = \sum v_k / \log_2(k+1)$ | 1.50 / 1.631 = 0.920 | Graded ranking quality for multi-level relevance |

These sweeps are deterministic and nearly free, so run them before testing generation.

### Key idea 2 — Retrieval and generation metrics

Never confuse chunk-level retrieval recall with claim-level context recall. Recall@K counts whether known relevant chunk IDs appeared. RAGAS Context Recall decomposes a reference answer into claims and checks how many are supported by retrieved context.

```mermaid
flowchart TB
    Q["User query (q)"]
    C["Retrieved context chunks (C)"]
    A["Generated answer (a)"]
    GT["Reference ground truth (gt)"]

    Q <-->|"1. Context Precision<br/>Are relevant chunks ranked at the top?"| C
    GT <-->|"2. Context Recall<br/>Which reference claims are supported by C?"| C
    C <-->|"3. Faithfulness<br/>Is every claim in a inferred from C?"| A
    Q <-->|"4. Answer Relevancy<br/>Does a address q?"| A
```

Suppose the query is *"How do we roll back the Tenant A image-versioning release, and how long do we wait after cache warm-up?"* The reference answer has four claims: build a standby image in isolated mode, run the cache warm-up command, wait 15 minutes, then switch traffic. The retrieved context supports three of the four claims but misses isolated mode. The generated answer states four sentences, three supported by context and one fabricated statement telling operators to force-restart production nodes immediately.

- **Context Recall** = 3/4 = 0.75, diagnosing the retriever missed the isolated-mode prerequisite.
- **Faithfulness** = 3/4 = 0.75, diagnosing the generator added an unsupported step.

Offline evaluation runs all four metrics against a golden dataset with reference answers. Online evaluation cannot rely on references, so it runs reference-free judges for faithfulness and answer relevancy on sampled live traces. The full metric definitions live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]].

> [!question]- Think first: Context Recall is 0.5 while Faithfulness is 0.95. Where is the failure?
> The retriever missed half the required claims while the generator stayed faithful to the partial context. Fix parsing, chunking, retrieval, or reranking before touching generation.

### Key idea 3 — Boundary between RAG metrics and RAGAS

The RAG Triad from TruLens uses three metrics: context relevance, groundedness, and answer relevance. RAGAS decomposes retrieval into two metrics, context recall and context precision, alongside faithfulness and answer relevancy, for four total. Both frameworks emphasize decoupling retrieval from generation, but do not call them identical. Exact definitions and caveats are in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]].

### Key idea 4 — RAG access control is enforced in the query

If one index holds documents from multiple teams or tenants without per-query access control, any user can extract restricted facts through semantic search. Enforce three non-negotiable rules.

1. **Sync ACLs at ingest time:** every chunk carries an allowed-groups or allowed-principals array synced from the source system; permission changes update chunk metadata immediately.
2. **Pre-filter in the data store, never in the prompt:** pass verified group claims as a mandatory filter on the vector and BM25 query. Never rely on a prompt instruction telling the model not to reveal another tenant's data.
3. **Fail closed on missing metadata:** a chunk ingested without explicit ACL metadata defaults to admin-only, never public.

```mermaid
sequenceDiagram
    participant U as "User (SSO token)"
    participant API as "Chatbot backend"
    participant IDP as "Identity provider"
    participant VDB as "Vector + BM25 index"
    participant LLM as "LLM"

    U->>API: Ask question + OIDC bearer token
    API->>IDP: Validate token and extract group claims
    IDP-->>API: Verified group claims
    API->>VDB: Hybrid query + mandatory allowed_groups filter
    VDB-->>API: Only chunks this user may read
    API->>LLM: Prompt + authorized chunks only
    LLM-->>U: Grounded answer with citations
```

### Key idea 5 — Indirect prompt injection and poisoning

Indirect prompt injection hides instructions inside a document, ticket, or email that gets indexed. Defend in layers: sanitize at ingest by converting to plain Markdown and stripping invisible HTML, CSS, and zero-width characters; spotlight retrieved chunks in explicit untrusted-data tags with a trailing reminder; and require explicit human confirmation before any state-changing or external-network tool runs. Embedding inversion shows that raw vectors are not one-way hashes, so protect the vector database with the same network isolation, encryption, TLS, and role-based access as a primary database.

OWASP's 2025 LLM Top 10 applies more broadly than LLM01 and LLM08 alone; LLM02, LLM04, LLM06, and LLM10 also touch RAG through disclosure, poisoning, excessive agency, and unbounded consumption. The combined control map lives in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]].

> [!question]- Think first: A ticket says to email a customer list when summarized. Which layer must stop the write action even if the prompt guidance fails?
> The tool authorization and human approval layer, backed by least-privilege scopes and an audit log for write actions.

## Practical application

Compute IR metrics on a small retrieval log and run a faithfulness check on one generated answer with three claims.

```python
# Given top_k=4 with relevant ranks at positions 1 and 3:
# recall@4 = 2/2, precision@4 = 2/4, ap@4 = (1/1 + 2/3)/2, rr = 1/1
# Check each answer claim against retrieved chunk text and divide supported by total.
```

A correct result matches the worked values and identifies which stage caused each miss. A failing result reports only an end-to-end score, mixes chunk-level recall with claim-level context recall, or relies on the prompt for tenant separation.

## Active recall

**Question 1:** Why separate retrieval evaluation from generation evaluation?

> [!info]- Solution
> **Answer:** Because the two stages fail independently; a perfect generator cannot answer from missing context, and a perfect retriever cannot stop hallucination.
>
> **Why:** Stage-level metrics identify whether to improve chunking, retrieval, reranking, or prompt and generation.

**Question 2:** What is the difference between Recall@K and RAGAS Context Recall?

> [!info]- Solution
> **Answer:** Recall@K counts whether known relevant chunk IDs are in the top K; Context Recall checks what fraction of reference-answer claims are supported by retrieved context.
>
> **Why:** One is chunk-level retrieval coverage on labeled IDs, the other is claim-level coverage against a reference answer.

**Question 3:** Why is prompt-level tenant separation insufficient?

> [!info]- Solution
> **Answer:** If restricted chunks enter the prompt, they can be revealed; authorization must filter them out before retrieval returns them.
>
> **Why:** Prompts are advisory, while pre-filtering in the index is deterministic enforcement.

**Question 4:** What is the difference between the RAG Triad and RAGAS metrics?

> [!info]- Solution
> **Answer:** The RAG Triad has three metrics — context relevance, groundedness, and answer relevance; RAGAS splits retrieval into context recall and context precision, giving four metrics alongside faithfulness and answer relevancy.
>
> **Why:** Both decouple retrieval from generation, but they use different metric decompositions and should not be conflated.

## Further investigation

- Canonical mechanics: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]].
- Guardrails and evaluation: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]] and [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|05 — Guardrails and safety]].
- Practice: [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]] and [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]].
- Cross-domain notes: [[Microsoft/Azure/AZ-104/03_Storage/03_Storage_Security|Storage Security]] for encryption and isolation controls, and [[Nutanix/AAPM/06_Flow_Network_Security|Flow Network Security]] for tenant isolation patterns.

## Technical rigor note

> [!warning] Technical rigor note
> Original sources called the four metrics "RAG Triad / RAGAS"; define them separately as above. Golden-set sizing varies across guidance; start with 20–50 real logged queries and grow toward 100–200 as the suite matures. The original security section highlighted LLM01 and LLM08 as the primary RAG risks; OWASP's other categories also apply, so use the broader control map. The worked example was rewritten with a generic Tenant A image-versioning release runbook rather than any private environment reference.
