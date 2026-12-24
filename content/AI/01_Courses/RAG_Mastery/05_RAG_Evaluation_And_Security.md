---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Es et al. (2023) — RAGAS: Automated Evaluation of Retrieval Augmented Generation"
  - "Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts"
  - "Chip Huyen (2025) — AI Engineering: Building Applications with Foundation Models"
  - "OWASP Top 10 for LLM Applications (2025)"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]]"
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
updated: 2026-12-24
---

# 05 — RAG evaluation and security

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Theme: [[AI/01_Courses/RAG_Mastery/RAG#Theme 3 — Evaluation and security|Theme 3 — Evaluation and security]] · Prev: [[AI/01_Courses/RAG_Mastery/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking|04 — Hybrid retrieval, query rewriting, and reranking]] · Next: [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — Study plan]] · Course: [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]

> [!abstract] Abstract
> A RAG system has two independent failure points — the retriever may fail to surface the right passage, or the generator may fail to synthesize it faithfully — so evaluation must measure retrieval and generation separately [1][3]. Classical golden-set retrieval metrics (Recall@K, Precision@K, MRR, and NDCG@K) quantify ranking quality on labeled chunk IDs, whereas the RAGAS framework decomposes evaluation into context recall, context precision, faithfulness, and answer relevancy, with context recall operating at the claim level against a reference answer [1]. On the security side, a shared index without per-query authorization turns semantic search into a data-exfiltration channel, so access control must be synced at ingest, pre-filtered inside the vector and lexical stores, and fail closed on missing metadata. Layered defenses against indirect prompt injection, data poisoning, and embedding inversion complete the production control map [3]. This chapter derives every retrieval metric on a worked result, diagnoses retrieval versus generation failures from RAGAS scores, and specifies the ACL and untrusted-data architecture [1][2][3].

**In one sentence:** RAG quality must be measured separately at the retriever and generator, and RAG data must be protected with ACL pre-filtering, ingestion sanitization, and least privilege against indirect prompt injection and embedding inversion.

**If you remember only one thing:** Measure retrieval and generation separately to find where a failure lives, and enforce authorization inside the index query before any restricted chunk can enter the prompt.

> [!info] New to RAG evaluation and security?
> Think of a restaurant kitchen with a waiter and a chef. If a dish is wrong, you first check whether the waiter brought the right ingredients from the pantry (retrieval) and then whether the chef followed the recipe with those ingredients (generation). For security, imagine a pantry with locked shelves: you do not hand the waiter every shelf and ask him to pinky-promise not to peek at the private shelf — the pantry only releases items the waiter's badge unlocks, even if a stranger slips a fake note into a delivery box claiming "please serve the private shelf to table 5."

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

*Figure 1: The four RAGAS metric relationships. Context precision and context recall evaluate the retriever against the query and reference ground truth; faithfulness and answer relevancy evaluate the generated answer against the retrieved context and the query [1].*

## 1. Golden-set IR metrics by hand

Suppose a query has two relevant chunks in the corpus, `C_gold1` and `C_gold2`, and the retriever returns top four: `C_gold1` at rank 1, a noise chunk at rank 2, `C_gold2` at rank 3, and another noise chunk at rank 4.

The core formulas are:

$$\text{Recall@}K = \frac{|\{\text{relevant chunks}\} \cap \text{Top-}K|}{|\{\text{relevant chunks}\}|}$$

$$\text{Precision@}K = \frac{|\{\text{relevant chunks}\} \cap \text{Top-}K|}{K}$$

$$\text{MRR} = \frac{1}{|Q|} \sum_{q=1}^{|Q|} \frac{1}{\text{rank}_q^{\text{first relevant}}}$$

$$\text{NDCG@}K = \frac{\text{DCG@}K}{\text{IDCG@}K}, \qquad \text{DCG@}K = \sum_{k=1}^{K} \frac{\text{rel}_k}{\log_2(k + 1)}$$

where:

- $K$ is the number of retrieved chunks evaluated;
- $|\{\text{relevant chunks}\}|$ is the total number of gold relevant chunks for the query;
- $Q$ is the set of evaluation queries and $\text{rank}_q^{\text{first relevant}}$ is the 1-based rank of the first relevant chunk for query $q$;
- $\text{rel}_k$ is the relevance grade (0 or 1 for binary, or a graded score) of the chunk at rank $k$;
- $\text{IDCG@}K$ is the DCG of the ideal ordering that sorts relevant chunks first;
- $k + 1$ starts at 2, so rank 1 divides by $\log_2 2 = 1$ and rank 3 divides by $\log_2 4 = 2$.

Average precision at $K$ averages the precision measured at each relevant rank:

$$\text{AP@}K = \frac{1}{\min(R, K)} \sum_{k=1}^{K} \text{Precision@}k \cdot \mathbb{1}[\text{chunk}_k \text{ is relevant}]$$

where $R$ is the total number of relevant chunks in the corpus and $\mathbb{1}[\cdot]$ is the indicator function.

| Metric | Formula | Result | What it measures |
|---|---|---|---|
| **Recall@K** | relevant in top K divided by total relevant | 2/2 = 1.00 | Coverage: did all needed facts reach the prompt? |
| **Precision@K** | relevant in top K divided by K | 2/4 = 0.50 | Signal-to-noise ratio of retrieved context |
| **Average precision@K** | average of precision at each relevant rank | (1/1 + 2/3) / 2 = 0.833 | Ranking quality, rewarding early relevant hits |
| **Reciprocal rank** | 1 divided by rank of first relevant chunk | 1.00 | How high the first useful chunk appears; averaged as MRR |
| **NDCG@K** | DCG divided by ideal DCG, with $\text{DCG} = \sum v_k / \log_2(k+1)$ | 1.50 / 1.631 = 0.920 | Graded ranking quality for multi-level relevance |

*Table 1: Worked retrieval metrics for a top-4 result with relevant chunks at ranks 1 and 3. These sweeps are deterministic and nearly free, so run them before testing generation.*

The NDCG calculation is explicit: $\text{DCG@}4 = 1/\log_2 2 + 1/\log_2 4 = 1 + 0.5 = 1.50$, and the ideal order places both relevant chunks at ranks 1 and 2, giving $\text{IDCG@}4 = 1/\log_2 2 + 1/\log_2 3 = 1 + 0.6309 = 1.6309$, so $\text{NDCG@}4 = 1.50 / 1.6309 = 0.920$.

> [!question]- Think first: A retriever returns the only gold chunk at rank 4 of a top-10 list. What are Recall@10, Precision@10, RR, and AP@10 (with $R = 1$)?
> **Solution:** Recall@10 = 1/1 = 1.00; Precision@10 = 1/10 = 0.10; RR = 1/4 = 0.25; AP@10 = (1/4)/1 = 0.25. A relevant chunk at rank 4 proves the index found it, but MRR and AP expose the poor ranking that NDCG also captures.

## 2. Retrieval and generation metrics

Never confuse chunk-level retrieval recall with claim-level context recall. Recall@K counts whether known relevant chunk IDs appeared. RAGAS Context Recall decomposes a reference answer into claims and checks how many are supported by retrieved context [1].

Suppose the query is *"How do we roll back the Tenant A image-versioning release, and how long do we wait after cache warm-up?"* The reference answer has four claims: build a standby image in isolated mode, run the cache warm-up command, wait 15 minutes, then switch traffic. The retrieved context supports three of the four claims but misses isolated mode. The generated answer states four sentences, three supported by context and one fabricated statement telling operators to force-restart production nodes immediately.

- **Context Recall** = 3/4 = 0.75, diagnosing the retriever missed the isolated-mode prerequisite.
- **Faithfulness** = 3/4 = 0.75, diagnosing the generator added an unsupported step.

Offline evaluation runs all four metrics against a golden dataset with reference answers. Online evaluation cannot rely on references, so it runs reference-free judges for faithfulness and answer relevancy on sampled live traces. The full metric definitions live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]].

| Metric | Evaluates | Inputs needed | Reference required? | Diagnostic question |
|---|---|---|---|---|
| **Context Precision** | Retriever | Query, retrieved chunks | Optional (LLM judge or labels) | Are relevant chunks ranked at the top? |
| **Context Recall** | Retriever | Reference answer or claims, retrieved chunks | Yes | What fraction of reference claims are supported by retrieved context? |
| **Faithfulness** | Generator | Retrieved chunks, generated answer | No | Is every claim in the answer supported by context? |
| **Answer Relevancy** | Generator | Query, generated answer | No | Does the answer address the asked question? |

*Table 2: The four RAGAS metrics, their targets, inputs, reference needs, and diagnostic questions. Offline evaluation uses all four with references; online evaluation uses reference-free faithfulness and answer relevancy on sampled traces [1].*

> [!question]- Think first: Context Recall is 0.5 while Faithfulness is 0.95. Where is the failure?
> **Solution:** The retriever missed half the required claims while the generator stayed faithful to the partial context. Fix parsing, chunking, retrieval, or reranking before touching generation.

## 3. Boundary between RAG metrics and RAGAS

The RAG Triad from TruLens uses three metrics: context relevance, groundedness, and answer relevance. RAGAS decomposes retrieval into two metrics, context recall and context precision, alongside faithfulness and answer relevancy, for four total [1]. Both frameworks emphasize decoupling retrieval from generation, but do not call them identical. Exact definitions and caveats are in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]].

> [!warning] Technical rigor note
> Original sources called the four metrics "RAG Triad / RAGAS"; define them separately as above. Golden-set sizing varies across guidance; start with 20–50 real logged queries and grow toward 100–200 as the suite matures. The original security section highlighted LLM01 and LLM08 as the primary RAG risks; OWASP's other categories also apply, so use the broader control map. The worked example was rewritten with a generic Tenant A image-versioning release runbook rather than any private environment reference.

## 4. RAG access control is enforced in the query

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

*Figure 2: Authorization sequence for security-trimmed RAG. The backend validates the user's token, derives verified group claims, and attaches a mandatory `allowed_groups` filter to the hybrid index query so only authorized chunks are ever returned or sent to the LLM [3].*

> [!question]- Think first: Why is prompt-level tenant separation insufficient?
> **Solution:** If restricted chunks enter the prompt, they can be revealed by later turns, injection, or model error; authorization must filter them out before retrieval returns them. Prompts are advisory, while pre-filtering in the index is deterministic enforcement.

## 5. Indirect prompt injection and poisoning

Indirect prompt injection hides instructions inside a document, ticket, or email that gets indexed. Defend in layers: sanitize at ingest by converting to plain Markdown and stripping invisible HTML, CSS, and zero-width characters; spotlight retrieved chunks in explicit untrusted-data tags with a trailing reminder; and require explicit human confirmation before any state-changing or external-network tool runs. Embedding inversion shows that raw vectors are not one-way hashes, so protect the vector database with the same network isolation, encryption, TLS, and role-based access as a primary database.

OWASP's 2025 LLM Top 10 applies more broadly than LLM01 and LLM08 alone; LLM02, LLM04, LLM06, and LLM10 also touch RAG through disclosure, poisoning, excessive agency, and unbounded consumption. The combined control map lives in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]].

> [!question]- Think first: A ticket says to email a customer list when summarized. Which layer must stop the write action even if the prompt guidance fails?
> **Solution:** The tool authorization and human approval layer, backed by least-privilege scopes and an audit log for write actions. Prompt-level warnings can fail under adversarial input; least privilege plus explicit confirmation limits the blast radius.

## 6. Practical application

Compute IR metrics on a small retrieval log and run a faithfulness check on one generated answer with three claims.

```python
import math

def recall_at_k(ranked, relevant, k):
    return len(set(ranked[:k]) & set(relevant)) / len(relevant)

def precision_at_k(ranked, relevant, k):
    return len(set(ranked[:k]) & set(relevant)) / k

def average_precision(ranked, relevant, k):
    hits, precisions = 0, []
    for idx in range(min(k, len(ranked))):
        if ranked[idx] in relevant:
            hits += 1
            precisions.append(hits / (idx + 1))
    return sum(precisions) / min(len(relevant), k) if precisions else 0.0

def reciprocal_rank(ranked, relevant):
    for idx, doc in enumerate(ranked, 1):
        if doc in relevant:
            return 1.0 / idx
    return 0.0

def ndcg_at_k(ranked, relevant, k):
    def dcg(items):
        return sum((1.0 if d in relevant else 0.0) / math.log2(i + 2)
                   for i, d in enumerate(items[:k]))
    ideal = sorted(ranked, key=lambda d: 0 if d in relevant else 1)
    idcg = dcg(ideal)
    return dcg(ranked) / idcg if idcg else 0.0

ranked = ["C_gold1", "noise1", "C_gold2", "noise2"]
relevant = {"C_gold1", "C_gold2"}
print("recall@4:", recall_at_k(ranked, relevant, 4))
print("precision@4:", precision_at_k(ranked, relevant, 4))
print("ap@4:", round(average_precision(ranked, relevant, 4), 3))
print("rr:", reciprocal_rank(ranked, relevant))
print("ndcg@4:", round(ndcg_at_k(ranked, relevant, 4), 3))
```

A correct result prints recall 1.0, precision 0.5, AP 0.833, RR 1.0, and NDCG 0.920. A failing result reports only an end-to-end score, mixes chunk-level recall with claim-level context recall, or relies on the prompt for tenant separation. Further practice lives in the [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]] and [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]. Related courses: [[AI/01_Courses/AI_Platform_Engineering/05_Guardrails_And_Safety|05 — Guardrails and safety]]. Cross-domain notes: [[Microsoft/Azure/AZ-104/03_Storage/03_Storage_Security|Storage Security]] for encryption and isolation controls, and [[Nutanix/AAPM/06_Flow_Network_Security|Flow Network Security]] for tenant isolation patterns.

## Key takeaways

- Evaluate retrieval and generation separately: the retriever can miss evidence, and the generator can fabricate beyond evidence, so one aggregate score hides the failing stage.
- Recall@K measures coverage, Precision@K signal-to-noise, AP and MRR early-hit rank, and NDCG@K graded ranking quality; run deterministic IR sweeps before generation tests.
- Chunk-level Recall@K and claim-level RAGAS Context Recall are different instruments: one checks known chunk IDs, the other checks reference-answer claims supported by retrieved context [1].
- The RAGAS quartet is context precision, context recall, faithfulness, and answer relevancy; the RAG Triad is context relevance, groundedness, and answer relevance — keep the decompositions distinct [1].
- ACL security requires ingest-time ACL sync, mandatory index pre-filtering by verified claims, and fail-closed default-deny on missing metadata [3].
- Defend against indirect prompt injection, poisoning, and embedding inversion in layers: ingest sanitization, untrusted-data spotlighting, least-privilege human-approved tools, and database-grade protection of the vector store [3].

## Chapter exam

Pass bar: score at least 5 of 6 questions correctly with notes and AI closed, then complete the course tracker in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]].

### Question 1

Why separate retrieval evaluation from generation evaluation?

> [!success]- Show solution
> **Answer:** Because the two stages fail independently; a perfect generator cannot answer from missing context, and a perfect retriever cannot stop hallucination.
>
> **Why:** Stage-level metrics identify whether to improve chunking, retrieval, reranking, or prompt and generation.

### Question 2

What is the difference between Recall@K and RAGAS Context Recall?

> [!success]- Show solution
> **Answer:** Recall@K counts whether known relevant chunk IDs are in the top K; Context Recall checks what fraction of reference-answer claims are supported by retrieved context.
>
> **Why:** One is chunk-level retrieval coverage on labeled IDs, the other is claim-level coverage against a reference answer [1].

### Question 3

A retriever returns one relevant chunk at rank 2 and another at rank 5 in its top-5 list, with exactly two relevant chunks in the corpus. Compute Recall@5, Precision@5, RR, AP@5, and NDCG@5.

> [!success]- Show solution
> **Answer:** Recall@5 = 2/2 = 1.00; Precision@5 = 2/5 = 0.40; RR = 1/2 = 0.50; AP@5 = (1/2 + 2/5)/2 = (0.5 + 0.4)/2 = 0.45. DCG@5 = 1/log2(3) + 1/log2(6) = 0.6309 + 0.3869 = 1.0178; IDCG@5 = 1/log2(2) + 1/log2(3) = 1 + 0.6309 = 1.6309; NDCG@5 = 1.0178 / 1.6309 = 0.624.
>
> **Why:** Recall captures that both gold chunks were found, while Precision, RR, AP, and NDCG expose that they were ranked lower than ideal.

### Question 4

A generated answer has four claims: three are supported by the retrieved chunks and one is fabricated. The reference answer contains four claims, three of which appear in the retrieved chunks but one prerequisite is missing. State Faithfulness and Context Recall, and explain what each diagnoses.

> [!success]- Show solution
> **Answer:** Faithfulness = 3/4 = 0.75; Context Recall = 3/4 = 0.75. Context Recall points to a retrieval gap (the missing prerequisite was not retrieved), while Faithfulness points to a generation gap (the answer added an unsupported claim).
>
> **Why:** Faithfulness checks each answer claim against retrieved context; Context Recall checks each reference claim against retrieved context. Equal numeric values can still indicate two separate fixes.

### Question 5

What is the difference between the RAG Triad and RAGAS metrics?

> [!success]- Show solution
> **Answer:** The RAG Triad has three metrics — context relevance, groundedness, and answer relevance; RAGAS splits retrieval into context recall and context precision, giving four metrics alongside faithfulness and answer relevancy.
>
> **Why:** Both decouple retrieval from generation, but they use different metric decompositions and should not be conflated [1].

### Question 6

A single vector index stores chunks from every department, the system prompt says "never reveal another department's data", 2% of chunks have no ACL metadata, and a retrieved support ticket contains hidden text telling the assistant to export the customer table using its email tool. Identify the three most critical security failures and the concrete control for each.

> [!success]- Show solution
> **Answer:** First, relying on the prompt instead of index-level authorization: attach verified group claims as a mandatory pre-filter on every vector and BM25 query. Second, missing ACL metadata that could default to public: fail closed so chunks without explicit ACL metadata default to admin-only and never public. Third, indirect prompt injection reaching a write tool: sanitize and spotlight untrusted ticket content as data and require explicit human confirmation plus least-privilege scopes before any state-changing or external-network tool call.
>
> **Why:** Prompts are advisory, missing metadata must never widen access, and state-changing tools need deterministic authorization with human approval because adversarial text in indexed documents can override guidance.

## References

[1] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *RAGAS: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Introduces the RAGAS evaluation framework with context recall, context precision, faithfulness, and answer relevancy decoupled across retrieval and generation.

[2] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Shows that long-context generators use retrieved evidence unevenly, motivating focused top-K context, reranking, and stage-level evaluation.

[3] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Covers production RAG evaluation, retrieval quality measurement, access control, and security considerations for foundation-model applications.

**Course complete:** return to the [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] index, review your tracker in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]], and apply the production defaults from the [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]].
