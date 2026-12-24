---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Es et al. (2023) — RAGAS: Automated Evaluation of Retrieval Augmented Generation"
  - "Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts"
  - "Zheng et al. (2023) — Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"
  - "Shankar et al. (2024) — Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences"
  - "Shankar & Husain (2026) — Evals for AI Engineers: Improving Applications with Foundation Models"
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
> A RAG system has two independent failure points — the retriever may fail to surface the right passage, or the generator may fail to synthesize it faithfully — so evaluation must measure retrieval and generation separately [1][6]. Classical golden-set retrieval metrics (Recall@K, Precision@K, MRR, and NDCG@K) quantify ranking quality on labeled chunk IDs, whereas the RAGAS framework decomposes evaluation into context recall, context precision, faithfulness, and answer relevancy, with context recall operating at the claim level against a reference answer [1]. On the security side, a shared index without per-query authorization turns semantic search into a data-exfiltration channel, so access control must be synced at ingest, pre-filtered inside the vector and lexical stores, and fail closed on missing metadata; post-filtering after a global top-K statistically starves authorized results even before any leak occurs [3]. Layered defenses against indirect prompt injection, data poisoning, and embedding inversion complete the production control map [4][7]. This chapter derives every retrieval metric on worked results, diagnoses retrieval versus generation failures from RAGAS scores, specifies the ACL architecture, and executes a runnable metrics and pre-filter verifier [1][2][3][6].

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

For graded relevance, the standard gain transform is exponential in the grade, $\text{gain}_k = 2^{\text{rel}_k} - 1$, so that grade 2 is worth three binary hits and grade 3 is worth seven:

$$\text{DCG@}K^{\text{graded}} = \sum_{k=1}^{K} \frac{2^{\text{rel}_k} - 1}{\log_2(k + 1)}$$

where $\text{rel}_k \in \{0, 1, 2, \ldots\}$ is the graded relevance label of the chunk at rank $k$. Recall is easy to saturate while ranking quality is not: a retriever that finds every gold chunk at ranks 9 and 10 has $\text{Recall@10} = 1.0$ but a poor MRR of 0.111, so report coverage (Recall), precision, first-hit rank (MRR), and graded ordering (NDCG) together.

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

### 1.1 Graded NDCG worked example

Suppose a query has three relevant chunks with graded labels: $A$ (grade 3, exact authoritative procedure), $B$ (grade 2, useful supporting detail), and $C$ (grade 1, tangentially related). The retriever returns top four as: rank 1 $A$, rank 2 noise (grade 0), rank 3 $B$, rank 4 $C$.

| Rank $k$ | Chunk | Grade $\text{rel}_k$ | Gain $2^{\text{rel}_k}-1$ | Discount $\log_2(k+1)$ | DCG contribution |
|---|---|---|---|---|---|
| 1 | A | 3 | 7 | 1.000 | 7.0000 |
| 2 | noise | 0 | 0 | 1.585 | 0.0000 |
| 3 | B | 2 | 3 | 2.000 | 1.5000 |
| 4 | C | 1 | 1 | 2.322 | 0.4307 |

*Table 2: Graded DCG@4 computation with exponential gains. The sum of contributions is $\text{DCG@}4 = 8.9307$.*

The ideal ordering places grades 3, 2, 1 at ranks 1, 2, 3: $\text{IDCG@}4 = 7/1 + 3/\log_2 3 + 1/\log_2 4 = 7 + 1.8928 + 0.5000 = 9.3928$. Therefore $\text{NDCG@}4 = 8.9307 / 9.3928 = 0.951$. A useful diagnostic companion is to compute MRR over a multi-query suite: if three queries have first-relevant ranks 1, 2, and 4, then $\text{MRR} = (1/1 + 1/2 + 1/4)/3 = 1.75/3 = 0.583$, exposing queries that found evidence late even when Recall@10 is perfect.

> [!question]- Think first: A retriever returns the only gold chunk at rank 4 of a top-10 list. What are Recall@10, Precision@10, RR, and AP@10 (with $R = 1$)?
> **Solution:** Recall@10 = 1/1 = 1.00; Precision@10 = 1/10 = 0.10; RR = 1/4 = 0.25; AP@10 = (1/4)/1 = 0.25. A relevant chunk at rank 4 proves the index found it, but MRR and AP expose the poor ranking that NDCG also captures.

## 2. Retrieval and generation metrics

Never confuse chunk-level retrieval recall with claim-level context recall. Recall@K counts whether known relevant chunk IDs appeared. RAGAS Context Recall decomposes a reference answer into claims and checks how many are supported by retrieved context [1].

Suppose the query is *"How do we roll back the Tenant A image-versioning release, and how long do we wait after cache warm-up?"* The reference answer has four claims: build a standby image in isolated mode, run the cache warm-up command, wait 15 minutes, then switch traffic. The retrieved context supports three of the four claims but misses isolated mode. The generated answer states four sentences, three supported by context and one fabricated statement telling operators to force-restart production nodes immediately.

- **Context Recall** = 3/4 = 0.75, diagnosing the retriever missed the isolated-mode prerequisite.
- **Faithfulness** = 3/4 = 0.75, diagnosing the generator added an unsupported step.

### 2.1 RAGAS mathematical definitions and judge pipeline

RAGAS quantifies the four relationships in Figure 1 with LLM-assisted claim extraction and verification [1]. Each metric has a precise denominator that determines what it blames:

$$\text{Context Precision@}K = \frac{1}{|R_K|} \sum_{k=1}^{K} \text{Precision@}k \cdot v_k$$

$$\text{Context Recall} = \frac{|\text{reference claims supported by } C|}{|\text{reference claims}|}$$

$$\text{Faithfulness} = \frac{|\text{claims in answer supported by } C|}{|\text{claims in answer}|}$$

where:

- $v_k \in \{0, 1\}$ indicates whether the chunk at rank $k$ is relevant to the query;
- $R_K = \{k \le K : v_k = 1\}$ is the set of relevant chunks in the top-$K$ list and $|R_K|$ its size;
- $C$ is the retrieved context passed to the generator;
- "supported" means the claim can be inferred from the context, checked by an NLI-style or LLM judge.

For the top-4 example with relevant chunks at ranks 1 and 3, Context Precision@4 $= \frac{1}{2}\left(1 \times \frac{1}{1} + 1 \times \frac{2}{3}\right) = \frac{1.6667}{2} = 0.8333$: it penalizes the relevant chunk at rank 3 for sitting below a noise chunk. Answer Relevancy is computed without a reference answer by asking a judge to generate $n$ questions that the answer would satisfy and averaging cosine similarity between each generated question $\hat{q}_i$ and the original query $q$:

$$\text{Answer Relevancy} = \frac{1}{n} \sum_{i=1}^{n} \cos\left(q, \hat{q}_i\right)$$

where:

- $q$ is the original user query;
- $\hat{q}_i$ is the $i$-th reverse-generated question from the answer;
- $n$ is the number of generated questions (commonly 3–5);
- $\cos$ is embedding cosine similarity.

Offline evaluation runs all four metrics against a golden dataset with reference answers. Online evaluation cannot rely on references, so it runs reference-free judges for faithfulness and answer relevancy on sampled live traces. The full metric definitions live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]].

| Metric | Evaluates | Inputs needed | Reference required? | Diagnostic question |
|---|---|---|---|---|
| **Context Precision** | Retriever | Query, retrieved chunks | Optional (LLM judge or labels) | Are relevant chunks ranked at the top? |
| **Context Recall** | Retriever | Reference answer or claims, retrieved chunks | Yes | What fraction of reference claims are supported by retrieved context? |
| **Faithfulness** | Generator | Retrieved chunks, generated answer | No | Is every claim in the answer supported by context? |
| **Answer Relevancy** | Generator | Query, generated answer | No | Does the answer address the asked question? |

*Table 3: The four RAGAS metrics, their targets, inputs, reference needs, and diagnostic questions. Offline evaluation uses all four with references; online evaluation uses reference-free faithfulness and answer relevancy on sampled traces [1].*

LLM judges are themselves noisy instruments: they show position, verbosity, and self-enhancement biases [5], and automated evaluators require calibration against human preferences and careful validation of the validator [6][7]. A practical guard is to build a small human-labeled slice, measure judge agreement with humans on that slice, pin the judge model and prompt version, randomize candidate order to reduce position bias, and keep deterministic IR metrics as the backbone of retrieval evaluation [5][6][7].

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

### 4.1 Why post-filtering starves results: the hypergeometric argument

Pre-filtering is not only about preventing leaks; it is about whether the query can return answers at all. Suppose an index of $N$ chunks contains a fraction $f$ authorized for the caller, the retriever first selects a global top-$K$ list without filtering, and the application then discards unauthorized chunks. The number of authorized chunks $X$ that survive in that global top-$K$ follows a hypergeometric distribution when scores are independent of permissions:

$$P(X = x) = \frac{\binom{fN}{x} \binom{(1-f)N}{K-x}}{\binom{N}{K}}, \qquad \mathbb{E}[X] = K f$$

where:

- $N$ is the total number of chunks in the index;
- $f$ is the fraction of chunks the caller is authorized to see;
- $K$ is the number of candidates fetched in the global top-$K$;
- $X$ is the count of authorized chunks among those $K$.

For large $N$ and $K$ with intermediate $f$, the distribution is well approximated by $\text{Binomial}(K, f)$, so the probability of receiving no authorized result at all is:

$$P(X = 0) \approx (1 - f)^{K}$$

With $f = 0.05$ and $K = 20$, $\mathbb{E}[X] = 1$ and $P(X = 0) \approx 0.95^{20} = 0.3585$: more than one in three queries returns zero authorized chunks even though the user has access to 5% of the corpus. With $K = 10$, $P(X = 0) \approx 0.95^{10} = 0.5987$ and the expected result count is only 0.5. Filterable HNSW or a filtered inverted-list query explores only the authorized subset, so it returns $K$ authorized candidates whenever at least $K$ exist, and it never scores restricted chunks for the wrong caller.

| Approach | What the index traverses | Guaranteed authorized top-$K$? | Leakage risk | Failure mode at $f = 0.05$, $K = 20$ |
|---|---|---|---|---|
| **Post-filter global top-$K$** | All chunks regardless of caller | No | Restricted chunks enter scoring and response filtering code | $\mathbb{E}[X] = 1$, $P(X = 0) \approx 35.9\%$ |
| **Prompt-level instruction** | All chunks, restricted ones enter prompt | No | High: injection or model error reveals restricted text | Silent data disclosure |
| **Pre-filter in vector/BM25 query** | Only chunks matching verified group claims | Yes | Low: unauthorized chunks are never scored or returned | Needs filterable index or filtered scan; cost grows with selectivity |
| **Fail-closed default** | Missing ACL metadata treated as admin-only | Yes | Low | Chunk invisible until ACL is synced |

*Table 4: Access-control strategies compared. The post-filter row shows statistical starvation at small $f$; prompt-level separation is not an access control at all [3].*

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

### 5.1 Trust boundaries and defense-in-depth controls

Indirect prompt injection exploits a trust-boundary confusion: the model sees system instructions, retrieved document text, and tool outputs in one token stream, but only the system instructions are trusted. Any text arriving through retrieval is attacker-controllable data. The defense architecture treats retrieved content as untrusted input at every layer:

1. **Ingest sanitization and provenance.** Strip hidden HTML, CSS comments, zero-width characters, and instructions embedded in metadata; keep provenance (source URL, author, ingestion pipeline) so suspicious documents can be quarantined and re-scanned.
2. **Untrusted-data spotlighting.** Wrap each retrieved chunk in explicit delimiters such as `<untrusted_document source="..."> ... </untrusted_document>` and place a trailing system reminder that content inside delimiters is data, not instructions. Spotlighting lowers attack success but is not a hard boundary; pair it with architectural controls.
3. **Least-privilege tool gating.** The generator never holds raw write or network credentials. Every state-changing or external-network tool call is checked against an allow-list, scope-limited per user, and requires explicit human confirmation for destructive actions; an injection that says "email the customer table" fails at the tool layer even if the prompt guidance is bypassed.
4. **Dual-LLM and output filtering.** Use a privileged planner that never sees untrusted raw text, or an unprivileged reader that can only return structured facts to the planner; filter outputs and tool arguments for sensitive patterns and enforce rate limits. Log all retrieval and tool decisions for audit.
5. **Database-grade protection.** Treat embeddings as sensitive data: enforce TLS, encryption at rest, tenant isolation, RBAC, and backup controls on the vector and lexical stores just as on a primary database, because embedding inversion and membership-inference attacks can recover substantial text properties from stored vectors.

```mermaid
flowchart LR
    subgraph UNTRUSTED["Untrusted zone (attacker-controllable)"]
        DOC["Indexed documents<br/>tickets · emails · web pages"]
        RET["Retrieved chunks<br/>(spotlighted as data)"]
        DOC --> RET
    end
    subgraph TRUSTED["Trusted control zone"]
        SAN["Ingest sanitizer +<br/>provenance quarantine"]
        IDP["Identity provider<br/>verified group claims"]
        PRE["ACL pre-filter in<br/>vector + BM25 query"]
        LLM["Generator<br/>(system prompt trusted)"]
        GATE["Policy gate +<br/>human approval"]
        TOOL["Least-privilege tools<br/>scoped credentials + audit"]
    end
    DOC --> SAN --> PRE
    IDP --> PRE
    PRE --> RET --> LLM
    LLM --> GATE
    GATE -->|"approved read"| TOOL
    GATE -->|"write / external call"| HUMAN["Human confirmation"]
    HUMAN --> TOOL
    LLM -.->|"injection cannot bypass"| GATE
```

*Figure 3: Trust-boundary defense architecture. Documents and retrieved chunks remain untrusted data; ingest sanitization, ACL pre-filtering, spotlighting, a deterministic tool policy gate with human approval for state-changing actions, and scoped audited tools prevent injected text from escalating into data disclosure or unauthorized actions [3][4].*

OWASP's 2025 LLM Top 10 applies more broadly than LLM01 and LLM08 alone; LLM02, LLM04, LLM06, and LLM10 also touch RAG through disclosure, poisoning, excessive agency, and unbounded consumption [4]. The combined control map lives in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]].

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

The following runnable script adds graded NDCG, multi-query MRR, hypergeometric post-filter starvation, and a pre-retrieval ACL filter verifier that asserts zero leakage and fail-closed behavior:

```python
import math

def recall_at_k(ranked, relevant, k):
    return len(set(ranked[:k]) & set(relevant)) / len(relevant) if relevant else 0.0

def reciprocal_rank(ranked, relevant):
    for idx, doc in enumerate(ranked, 1):
        if doc in relevant:
            return 1.0 / idx
    return 0.0

def mrr(query_rankings, query_relevant):
    return sum(reciprocal_rank(r, rel) for r, rel in zip(query_rankings, query_relevant)) / len(query_rankings)

def ndcg_graded(ranked, grades, k):
    def dcg(items):
        return sum((2 ** grades.get(d, 0) - 1) / math.log2(i + 2) for i, d in enumerate(items[:k]))
    ideal = sorted(grades, key=lambda d: -grades[d])
    idcg = dcg(ideal)
    return dcg(ranked) / idcg if idcg else 0.0

# Binary worked example from Table 1
ranked = ["C_gold1", "noise1", "C_gold2", "noise2"]
relevant = {"C_gold1", "C_gold2"}
print("recall@4:", recall_at_k(ranked, relevant, 4))
print("MRR over 3 queries:", round(mrr([["a"], ["x", "a"], ["x", "y", "z", "a"]],
                                       [{"a"}, {"a"}, {"a"}]), 3))

# Graded example from Table 2
grades = {"A": 3, "B": 2, "C": 1}
graded_ranked = ["A", "noise", "B", "C"]
gn = ndcg_graded(graded_ranked, grades, 4)
print("graded NDCG@4:", round(gn, 3))
assert abs(gn - 0.9508) < 0.001

# Hypergeometric post-filter starvation: f=0.05, K=20, N large
f, K = 0.05, 20
p_zero = (1 - f) ** K
print("post-filter P(X=0) approx:", round(p_zero, 4), "| E[X]:", K * f)
assert 0.35 < p_zero < 0.37

# Pre-retrieval ACL filter verifier
DOCS = [
    {"id": "D1", "score": 0.99, "allowed_groups": ["team-b"]},
    {"id": "D2", "score": 0.97, "allowed_groups": ["team-b"]},
    {"id": "D3", "score": 0.95, "allowed_groups": ["team-a"]},
    {"id": "D4", "score": 0.93, "allowed_groups": ["team-a", "team-b"]},
    {"id": "D5", "score": 0.91, "allowed_groups": ["team-a"]},
    {"id": "D6", "score": 0.90, "allowed_groups": ["team-a"]},
    {"id": "D7", "score": 0.88},                     # missing ACL: must fail closed
]

def prefilter_top_k(docs, user_groups, k):
    user_groups = set(user_groups)
    eligible = [
        d for d in docs
        if d.get("allowed_groups") is not None          # fail closed on missing metadata
        and user_groups.intersection(d["allowed_groups"])
    ]
    eligible.sort(key=lambda d: -d["score"])
    return [d["id"] for d in eligible[:k]]

def postfilter_top_k(docs, user_groups, k):
    user_groups = set(user_groups)
    global_top = sorted(docs, key=lambda d: -d["score"])[:k]
    return [d["id"] for d in global_top
            if d.get("allowed_groups") and user_groups.intersection(d["allowed_groups"])]

user = ["team-a"]
pre = prefilter_top_k(DOCS, user, k=3)
post = postfilter_top_k(DOCS, user, k=3)
print("pre-filter top-3:", pre)
print("post-filter top-3:", post)
assert pre == ["D3", "D4", "D5"]                       # 3 authorized results guaranteed
assert "D7" not in pre                                  # missing ACL fails closed
assert "D7" not in post
assert all(d["id"] not in pre for d in DOCS if "team-b" in d.get("allowed_groups", []) and "team-a" not in d.get("allowed_groups", []))
assert len(post) < 3                                    # starvation visible on toy index
print("OK: metrics, starvation, and ACL pre-filter checks passed")
```

The script confirms the binary Recall@4 of 1.0, an MRR of $(1 + 1/2 + 1/4)/3 = 0.583$, a graded NDCG@4 near 0.951, and post-filter starvation near 35.9% zero-result probability at 5% selectivity and $K = 20$. Its ACL verifier asserts that pre-filtering returns three authorized chunks for `team-a`, excludes a document with missing ACL metadata (fail closed), and never returns `team-b`-only documents, while post-filtering the global top three starves the caller. A failing implementation filters after global top-$K$, defaults missing ACLs to public, or relies on the prompt to hide unauthorized text.

## Key takeaways

- Evaluate retrieval and generation separately: the retriever can miss evidence, and the generator can fabricate beyond evidence, so one aggregate score hides the failing stage.
- Recall@K measures coverage, Precision@K signal-to-noise, AP and MRR early-hit rank, and NDCG@K graded ranking quality (with exponential gains $2^{\text{rel}}-1$ for graded labels); run deterministic IR sweeps before generation tests.
- Chunk-level Recall@K and claim-level RAGAS Context Recall are different instruments: one checks known chunk IDs, the other checks reference-answer claims supported by retrieved context [1].
- The RAGAS quartet is context precision, context recall, faithfulness, and answer relevancy; the RAG Triad is context relevance, groundedness, and answer relevance — keep the decompositions distinct [1]. LLM judges require human-calibrated validation [5][6][7].
- ACL security requires ingest-time ACL sync, mandatory index pre-filtering by verified claims, and fail-closed default-deny on missing metadata; post-filtering starves results with probability $P(X=0) \approx (1-f)^K$ [3].
- Defend against indirect prompt injection, poisoning, and embedding inversion in layers: ingest sanitization, untrusted-data spotlighting, least-privilege human-approved tools, and database-grade protection of the vector store [3][4].

## Chapter exam

Pass bar: score at least 6 of 8 questions correctly with notes and AI closed, then complete the course tracker in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]].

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

### Question 7

A top-3 retrieval returns chunks with graded relevance labels 2, 0, 1 in that order, and the corpus has one more relevant chunk of grade 1 that was not retrieved. Compute graded NDCG@3 using gain $2^{\text{rel}} - 1$ and IDCG over the top 3 ideal grades available for this query.

> [!success]- Show solution
> **Answer:** DCG@3 $= (2^2 - 1)/\log_2 2 + (2^0 - 1)/\log_2 3 + (2^1 - 1)/\log_2 4 = 3/1 + 0 + 1/2 = 3.500$. The ideal top-3 uses grades 2, 1, 1 (the unretrieved grade-1 chunk counts toward the ideal set): IDCG@3 $= 3/1 + 1/\log_2 3 + 1/\log_2 4 = 3 + 0.6309 + 0.5 = 4.1309$. NDCG@3 $= 3.500 / 4.1309 = 0.847$.
>
> **Why:** Graded NDCG rewards putting the highest-grade evidence first; the noise chunk at rank 2 consumed a discount slot that the unretrieved grade-1 chunk would have filled, so the score falls below 1 even though the top chunk was perfect.

### Question 8

A shared index has 100,000 chunks and a user is authorized for 3% of them. The application fetches the global top-10 and then filters unauthorized chunks. Compute the expected number of authorized results and the approximate probability of returning zero authorized results. Explain why pre-filtering in the index fixes both problems and one cost it imposes.

> [!success]- Show solution
> **Answer:** Expected authorized results $= K f = 10 \times 0.03 = 0.30$; probability of zero authorized results $\approx (1 - 0.03)^{10} = 0.97^{10} = 0.7374$, about 74%. With pre-filtering, the search explores only the 3,000 authorized chunks, so it can return 10 authorized candidates whenever at least 10 exist and unauthorized chunks are never scored or returned. The cost is that highly selective filters shrink the traversable candidate pool, so the index needs filterable HNSW or an exact filtered scan, and latency or recall may need tuning for narrow filters.
>
> **Why:** A global top-$K$ list is dominated by the larger unauthorized population when selectivity is low; pre-filtering changes the search universe before scoring, eliminating both starvation and cross-tenant scoring leakage [3].

## References

[1] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *RAGAS: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Introduces the RAGAS evaluation framework with context recall, context precision, faithfulness, and answer relevancy decoupled across retrieval and generation.

[2] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Shows that long-context generators use retrieved evidence unevenly, motivating focused top-K context, reranking, and stage-level evaluation.

[3] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Covers production RAG evaluation, retrieval quality measurement, access control, and security considerations for foundation-model applications.

[4] OWASP (2025). *OWASP Top 10 for LLM Applications.* https://genai.owasp.org/llm-top-10/ — Catalogs LLM application risks including prompt injection, sensitive information disclosure, data poisoning, excessive agency, and unbounded consumption used in the layered RAG control map.

[5] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — Analyzes LLM-as-a-judge evaluation, its agreement with human preferences, and systematic biases such as position and verbosity effects.

[6] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Studies how to align LLM-assisted evaluators with human preferences and validate automated judges before trusting their scores.

[7] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Engineering guide to designing evaluation datasets, error analysis, and reliable automated evaluation pipelines for foundation-model applications.

**Course complete:** return to the [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] index, review your tracker in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]], and apply the production defaults from the [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]].
