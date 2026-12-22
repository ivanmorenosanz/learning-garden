---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "RAGAS Documentation — Available Metrics (Context Recall, Context Precision, Faithfulness)"
  - "Microsoft Azure Architecture Center — RAG LLM End-to-End Evaluation Phase"
  - "Anthropic — Demystifying Evals for AI Agents"
  - "Shreya Shankar and Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Chapters 6–7"
  - "AI Engineering from Scratch, Phase 11 and Retrieval Evaluation Lab"
  - "RAG track notes 05 and 06; Platform observability and guardrails notes"
related:
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
tags:
  - ai
  - ai-engineering
  - rag
  - evaluation
  - ragas
  - retrieval-metrics
  - synthetic-data
created: 2026-12-22
updated: 2026-12-22
---

# RAG Evaluation and Metrics

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#02 — LLM applications and RAG|02 — LLM applications and RAG]]

**In one sentence:** RAG evaluation separates retriever quality from generator grounding, combines fast deterministic IR metrics with LLM-judged context and faithfulness scores, and validates both against a curated golden set plus real user traffic.

**If you remember only one thing:** Decouple the two failure points — evaluate retrieval deterministically with Recall@K, Precision@K, MRR, MAP, and NDCG@K before spending LLM-judge calls on generation, and never treat an aggregate average as proof that every query still works.

## 1. Intuition and mental model

A RAG pipeline has two independent failure points. **Retriever failure (bad context):** the right document chunk was never fetched into the top-$K$, or it was ranked #14 when `top_k = 5`. Even a perfect LLM must abstain or fail when facts are missing from its prompt.

**Generator failure (bad synthesis):** the right chunks were in the prompt, but the model hallucinated an unsupported claim, ignored a warning callout, or failed to answer the question. If you only score the final answer, you cannot tell which half broke.

Think of a research assistant who first pulls reference books from a library and then writes a briefing. You inspect the librarian separately — did she bring the right books and put the best ones on top? — and you inspect the writer separately — did every sentence come from the books in front of her, and did the briefing actually address the question? Only then do you trust the combined result.

Because retrieval metrics are deterministic and cost almost nothing, they run in milliseconds on every chunking, embedding, or fusion change. LLM-judged generation metrics cost tokens and carry judge variance, so they run on curated offline sets and sampled live traffic. Synthetic query generation bootstraps the golden set before real traffic exists, but it never replaces logged production questions.

## 2. Internal mechanics (deep dive)

### 2.1 Decoupling retriever evaluation from generator evaluation

Every RAG evaluation framework measures **retrieval** and **generation** separately. When you have a golden dataset where each test query $q$ maps to known relevant chunk IDs $G_q$, you can run ultra-fast, deterministic **non-LLM retrieval sweeps** (milliseconds, zero token cost) to tune chunk size, embedding models, hybrid weights, and rerank depth. The available metrics split into two families:

- **Retrieval coverage and ranking (non-LLM):** Recall@K, Precision@K, Average Precision@K (AP@K), Reciprocal Rank and MRR, MAP, and NDCG@K.
- **Generation and groundedness (LLM-judged):** faithfulness or groundedness, answer relevancy, and claim-level context recall or precision.

### 2.2 Classical information retrieval metrics: worked math

Suppose for query $q$, there are **$|G_q| = 2$ relevant chunks** in the database (`C_gold1`, `C_gold2`), and our retriever returns the following **top $K = 4$** list:

- Rank 1: `C_gold1` (relevant, $v_1 = 1$)
- Rank 2: `C_noise1` (irrelevant, $v_2 = 0$)
- Rank 3: `C_gold2` (relevant, $v_3 = 1$)
- Rank 4: `C_noise2` (irrelevant, $v_4 = 0$)

| Metric | Formula | Calculation on our example | What it measures |
|---|---|---|---|
| **Recall@K** | $\frac{\lvert\text{Relevant in Top } K\rvert}{\lvert G_q\rvert}$ | $\frac{2}{2} = \mathbf{1.00}$ (100%) | **Coverage:** did all required facts make it into the top $K$ passed to the LLM? |
| **Precision@K** | $\frac{\lvert\text{Relevant in Top } K\rvert}{K}$ | $\frac{2}{4} = \mathbf{0.50}$ (50%) | **Signal-to-noise ratio:** what fraction of the prompt context is useful? |
| **Average Precision@K (AP@K / Context Precision@K)** | $\frac{\sum_{k=1}^{K} (\text{Precision@}k \times v_k)}{\text{Relevant in Top } K}$ | $\frac{(\frac{1}{1} \times 1) + 0 + (\frac{2}{3} \times 1) + 0}{2} = \frac{1.667}{2} = \mathbf{0.833}$ | **Ranking quality:** rewards placing relevant chunks at ranks #1 and #2 rather than #3 and #4 |
| **Reciprocal Rank (RR / MRR)** | $\frac{1}{\text{rank of first relevant item}}$ | First relevant is rank 1, so $\frac{1}{1} = \mathbf{1.00}$; if first relevant were rank 3, $\text{RR} = 0.333$; averaged across queries = **MRR** | How high up the very first useful chunk appears |
| **MAP (Mean Average Precision)** | $\frac{1}{\lvert Q\rvert}\sum_{q \in Q} \text{AP}_q$ | Macro mean of AP@K over all queries | Ranking quality averaged across the query set, weighting precision at each relevant hit |
| **NDCG@K** | $\frac{\text{DCG@K}}{\text{IDCG@K}}$, where $\text{DCG@K} = \sum_{k=1}^{K} \frac{v_k}{\log_2(k+1)}$ | $\text{DCG} = \frac{1}{\log_2 2} + 0 + \frac{1}{\log_2 4} = 1 + 0.5 = 1.50$; $\text{IDCG} = 1 + \frac{1}{\log_2 3} = 1.631$, giving $\mathbf{0.920}$ | Graded ranking quality supporting multi-level relevance labels $v_k \in \{0, 1, 2, 3\}$ |

Metric choice should match the question shape: factoid questions can use MRR or hit rate@K, while multi-hop and synthesis questions need Recall@K or NDCG@K. The from-scratch Retrieval Evaluation Lab encodes several contract details worth reusing: precision uses the cutoff $k$ in the denominator even when fewer than $k$ documents are returned, recall is computed over positive judgments, NDCG uses graded DCG with a zero-ideal guard (an all-zero judgment set scores 0 rather than dividing by zero), macro averages weight each query equally regardless of how many judgments it has, and systems must cover the identical set of judged query IDs or the comparison raises an error.

> [!warning] Technical rigor note: unjudged documents are not irrelevant
> The Retrieval Evaluation Lab gives unjudged documents **zero gain** in DCG, but that is a **scoring rule, not a claim that they are irrelevant**. The implementation counts every returned document absent from the judgment map in a per-query `unjudged` field and states in `evaluation_scope` that unjudged documents receive zero gain.
>
> Dropping unjudged results or silently treating them as negative labels hides labeling gaps and makes a partially judged benchmark look cleaner than it is. If a candidate system surfaces a genuinely relevant document that the pool simply never judged, zero-gain scoring will penalize it; surface the unjudged count beside every metric and expand judgments when it is high.
>
> The lab also demonstrates **query-level regression detection**: `cli.py` merges per-query deltas sorted by `(delta_ndcg, query)` so regressions appear first, emits before and after ranked IDs, counts negative deltas as `regressions`, and turns `--fail-on-regression` into exit code 1. In the example fixtures, a candidate improves two queries but flips `restore` from `["runbook", "old"]` to `["old", "runbook"]`, dropping NDCG on that query even though other queries improved; the CLI exits 1 so an aggregate win cannot conceal a local retrieval failure.

Unjudged counts and per-query deltas are cheap safeguards against misleading averages. Keep both visible in every evaluation report before trusting a score change.

> [!question]- Think first: A candidate retriever ranks a relevant chunk at position 2 instead of position 1 but returns the same set of chunks in the top 4. Which metrics move and which stay unchanged?
> **Solution:** Set-based Recall@K and Precision@K stay the same because the top 4 still contains the same relevant chunks. Rank-aware metrics drop: Reciprocal Rank and MRR fall if the first relevant chunk moved from rank 1 to rank 2, NDCG@K drops because rank 2 receives a smaller position discount than rank 1, and AP@K also changes if a relevant hit moves below an irrelevant one.
>
> **Why:** Set-based coverage metrics ignore order, while rank-aware metrics discount lower positions; reporting only Recall@K would hide a ranking regression that pushes the best chunk away from the top of the prompt.

A single metric never tells the whole story. Pair coverage metrics such as Recall@K with rank-aware metrics such as NDCG@K or MRR, and always keep per-query deltas beside the macro average. That combination catches both missing evidence and evidence buried below the prompt cutoff.

### 2.3 The RAG Triad versus RAGAS: frameworks and metrics defined separately

When evaluating end-to-end RAG including the generated answer, two related frameworks are often conflated. They share ideas but differ in count and decomposition:

| Framework | Metric count | Metrics | Core idea |
|---|---|---|---|
| **TruLens RAG Triad** | **3** | Context relevance, groundedness, answer relevance | Three pairwise checks around the `(query, context, answer)` triangle |
| **RAGAS decomposition** | **4** | Context precision, context recall, faithfulness, answer relevancy | Splits retrieval quality into precision and recall, and generation into faithfulness and answer relevancy |

The four-metric RAGAS decomposition is shown below with the reference ground truth included for offline evaluation:

```mermaid
flowchart TB
    Q["User query (q)"]
    C["Retrieved context chunks (C)"]
    A["Generated answer (a)"]
    GT["Reference ground truth (gt), offline golden dataset"]

    Q <-->|"1. Context precision: are relevant chunks ranked at the top of C?"| C
    GT <-->|"2. Context recall: can every claim in gt be attributed to C?"| C
    C <-->|"3. Faithfulness (groundedness): is every claim in a supported by C?"| A
    Q <-->|"4. Answer relevancy: does the answer directly and completely address q?"| A
```

> [!warning] Technical rigor note: TruLens RAG Triad (3 metrics) is not RAGAS (4 metrics)
> The original RAG track note calls the four-metric diagram "RAG Triad / RAGAS." Correction: **TruLens's RAG Triad** has **three** metrics — **Context Relevance**, **Groundedness**, and **Answer Relevance** — while **RAGAS** decomposes retrieval into **Context Precision** and **Context Recall** plus **Faithfulness** and **Answer Relevancy** for **four** metrics. Keep the names distinct when writing eval gates or dashboards: Context Precision and Context Recall are retrieval-side RAGAS metrics that require a reference or golden context set, while faithfulness and answer relevancy can run reference-free on live traffic.

**Worked example of RAGAS Context Recall versus Faithfulness.** Suppose:

- **User query ($q$):** "How do we update the Tenant A base image, and how long do we wait after defragmentation?"
- **Reference ground truth ($gt$):** "Boot the staging VM in maintenance mode, install updates, run disk optimization on the C drive, wait 30 minutes, then shut down and promote to test." This contains **4 atomic claims**.
- **Retrieved context ($C$):** contains the disk optimization command, the 30-minute wait, and shutting down and promoting to test, but missed the chunk mentioning maintenance mode, supporting **3 of the 4 reference claims**.
- **Generated answer ($a$):** "To update the Tenant A base image: 1) run disk optimization, 2) wait 30 minutes, 3) shut down and promote to test, 4) reboot all production session hosts immediately at 10:00 AM." It contains **4 statements**, where statement #4 was **hallucinated** and is not in $C$.

Here is how RAGAS scores this run:

1. **Context Recall (retriever completeness):** $\frac{\text{claims in } gt \text{ supported by } C}{\text{total claims in } gt} = \frac{3}{4} = \mathbf{0.75}$. This diagnoses that the retriever missed the maintenance-mode prerequisite chunk.
2. **Faithfulness / Groundedness (generator hallucination check):** $\frac{\text{statements in } a \text{ supported by } C}{\text{total statements in } a} = \frac{3}{4} = \mathbf{0.75}$. This catches that statement #4, rebooting at 10:00 AM, was fabricated outside the retrieved context.

> [!warning] Technical rigor note: chunk-level Retrieval Recall@K is not claim-level RAGAS Context Recall
> Section 2.2 computes **Recall@K** over judged **chunk IDs**: did the relevant chunks appear in the retriever's top-$K$? Section 2.3 computes **RAGAS Context Recall** over **atomic claims** in a reference answer: can each claim be attributed to the retrieved text? They answer different questions and can diverge sharply. A retriever can score Recall@K = 1.0 on chunk IDs while RAGAS Context Recall stays below 1.0 because a retrieved chunk omits one prerequisite claim, or because chunks are long and the claim lives in an unretrieved neighbor. Label and display them separately rather than using both under the name "recall."

### 2.4 Building the evaluation set: synthetic RAG data, discriminative queries, and realism filtering

A RAG pipeline has four stages — query construction, retrieval, reranking, and generation — and each can fail independently. Because the consumer of retrieved context is the LLM, first-stage retrieval needs **high recall**: if a relevant passage never reaches the candidate set, no prompt tuning or generator upgrade fixes the answer. Use two-stage retrieval to balance coverage and quality: a broad first pass over embeddings, BM25, or hybrid retrieval returns high-recall candidates, and a reranker scores query and document together to raise precision. Evaluate retrieval alone before tuning generation, treat chunking, embedding model, and reranking as separate variables, and measure coverage with Recall@K or hit rate@K plus ranking quality with MRR or NDCG@K.

To build an evaluation set without manual labeling, generate synthetic question-answer-context triples. Split documents into chunks using the same units the retriever indexes, then ask an LLM to extract one salient fact from each chunk and write a question directly answered by that fact. The chunk plus fact plus question forms a triple whose correct retrieval target is known by construction:

```text
You are a helpful assistant generating synthetic QA pairs for retrieval
evaluation.

Given a chunk of text, extract a specific, self-contained fact from it.
Then write a question that is directly and unambiguously answered by that
fact alone. Return your output in the following JSON format:

{
  "fact": "...",
  "question": "..."
}

Chunk:
"{text_chunk}"
```

**Generating discriminative synthetic queries.** Basic synthetic questions are too easy because they copy the exact wording of one chunk, so keyword search finds the chunk trivially. Production queries use different phrasing, compare topics, or require discriminating between similar documents. Harden the dataset with a three-step discriminative query process:

1. **Select target chunk A** containing a clear fact-based answer.
2. **Retrieve similar distractor chunks B and C** with an embedding model or keyword search; they must resemble A without containing the answer.
3. **Generate a discriminative question** that only chunk A answers while reusing terminology and themes from B or C.

For a financial-news corpus, chunk A might read "In April 2020, the company reported a 17% drop in quarterly revenue, its largest decline since 2008." Chunk B might read "The company experienced significant losses in 2008 during the financial crisis but rebounded by the end of 2009." The generated question is "When did the company experience its largest revenue decline since the 2008 financial crisis?" Only chunk A answers it; chunk B is a plausible distractor sharing company, year, and financial-crisis vocabulary.

Filter synthetic questions for realism before using them. Rate a sample manually, then use those labeled examples in a few-shot prompt to another LLM to score the rest on a **1–5 realism scale** with a one-line explanation. A natural query like "Show me 3-bedroom houses in the North Berkeley area with a backyard" earns a 5; an artificial aggregation like "If I combine the square footage of all houses listed in zip code 94704, what is the total?" earns a low score. Graded 1–5 ratings work for filtering synthetic data quality, whereas binary labels remain the better choice for measuring system output failures.

Synthetic data is a bootstrap, not a substitute for production traffic. Always supplement with **20–30 real logged user queries** before concluding that retrieval or generation works, because synthetic questions skew extractive and miss ambiguous, multi-hop, and judgment-based requests.

> [!question]- Think first: You replace retrieved context with a contradictory fact from an unrelated topic, rerun the query, and the answer barely changes. Which component is failing, and where do you fix it first?
> **Solution:** The generator is ignoring the retrieved context and answering from parametric knowledge, so this is a grounding failure rather than a retrieval failure. Fix the prompt first with an explicit instruction to answer only from the provided documents or to say the context is insufficient, then verify with a faithfulness judge; the answer may still look correct by coincidence, which is why the swap diagnostic matters.
>
> **Why:** Faithfulness failures include hallucinations, omissions, and misinterpretations, and a model that does not use the provided evidence cannot be trusted on questions outside its pretraining knowledge.

Separately evaluate retrieval correctness from answer correctness. A case where retrieval succeeded but the answer is wrong points at generation or output handling, while a case where retrieval failed but the answer is coincidentally correct still hides a retrieval defect that will surface on harder queries.

### 2.5 Chunking grid search, lost-in-the-middle, and context swapping

Treat chunk size and overlap as tunable evaluation variables. Reindex the corpus for each candidate pair, then compare retrieval metrics on the evaluation set:

| Chunk size (tokens) | Overlap (tokens) | Recall@5 | NDCG@5 |
|---|---|---|---|
| 128 | 0 | 0.82 | 0.69 |
| 128 | 64 | 0.88 | 0.75 |
| 256 | 0 | 0.86 | 0.74 |
| **256** | **128** | **0.89** | **0.77** |
| 512 | 0 | 0.80 | 0.72 |
| 512 | 256 | 0.83 | 0.74 |

In this illustrative grid, 256 tokens with 128 overlap wins, overlap improves results at every chunk size, and very large 512-token chunks perform worse than medium chunks because they carry more irrelevant text. The exact optimum depends on your documents and queries; this grid is an example of the method, not a universal recommendation. Use the production baseline in the chunking note and calibrate it on your own labeled set.

Rank order matters as much as retrieval. In the **lost-in-the-middle** effect, multi-document QA accuracy forms a U-shaped curve across 20 retrieved documents: accuracy is highest when the answer sits at position 1 or position 20 and drops by **more than 30 percentage points** at position 10 in the middle. This is why prompt assembly interleaves or reorders the highest-scoring chunks toward the context edges.

**Context-swapping grounding diagnostic.** Generation quality has two dimensions: **faithfulness** (the answer accurately reflects retrieved context rather than leaking parametric knowledge) and **relevance** (the answer addresses what the user asked). Faithfulness failures take three forms: hallucinations (information absent from the context), omissions (relevant context ignored), and misinterpretations (context distorted). Use **context swapping** as a cheap diagnostic before scaling automated judges. Replace the retrieved context with an altered or contradictory fact from an unrelated topic, then rerun the same query. If the answer stays roughly the same, the generator is ignoring retrieved evidence and relying on its pretraining weights, which is a grounding problem. Fix the prompt first — instruct the model to base the answer only on the provided documents or say when the documents do not contain the answer.

The result can be subtle because the answer may still be correct by coincidence; the risk appears when the model does not already know the answer and hallucinates instead of using context. Separately evaluate retrieval correctness from answer correctness. Retrieval succeeded but the answer is wrong points at generation or output handling; retrieval failed but the answer is coincidentally correct still hides a retrieval defect that will surface on harder queries.

### 2.6 Offline versus online evaluation and staged golden-set sizing

> [!tip] Offline versus online evaluation
> - **Offline (before deployment and in CI):** run all four RAGAS metrics (`Context Recall`, `Context Precision`, `Faithfulness`, `Answer Relevancy`) against your curated golden dataset, which has `reference` answers, plus deterministic IR metrics over judged chunk IDs.
> - **Online (live production traffic):** you do not have a human reference answer for live questions, so run **reference-free judges** — `Faithfulness` comparing answer against context and `Answer Relevancy` comparing answer against query — on a sample of live traces, alongside retrieval-independent signals such as refusal rate, citation validity, latency, and user feedback.

**Staged golden-set sizing.**

| Stage | Size | Purpose |
|---|---|---|
| Smoke set | **20–50** queries, including 20–30 real logged user queries | Fast local iteration and PR checks; catches obvious retrieval and prompt regressions in seconds |
| Growth set | **50–100** queries | Pre-release gate with meaningful coverage across question types and document sections |
| Full regression set | **100–200** queries | Mature CI suite where small metric deltas become distinguishable from noise; expand further when confidence intervals are too wide |

> [!warning] Technical rigor note: golden-set sizing guidance varies by source
> The original RAG notes cite a 50–100 question golden dataset, the platform notes cite 50–200, and the agent-evaluation notes recommend starting with 20–50 examples and growing to 100–200. These are not contradictory when staged: begin with a **20–50 query smoke set** (including 20–30 real logged queries), grow to **50–100** for release gating, and build a **100–200** full regression suite as the system matures. With small samples, always report confidence intervals rather than trusting a bare average; a 25-case average moving from 0.80 to 0.84 is likely noise.
>
> Production pass thresholds commonly used in RAG gates are **Retrieval Recall ≥ 0.85, Context Precision ≥ 0.80, and Faithfulness ≥ 0.95**, run automatically before deploying changes. Treat these as starting guards to calibrate per domain, not universal constants: a high-stakes support bot may demand higher faithfulness, while an exploratory search tool may tolerate lower recall.

## 3. Cross-domain connections

- **CI/CD regression gates:** [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions Workflows, Runners, and Reusable Pipelines]] models the pipeline that runs retrieval and RAGAS sweeps on every prompt, chunking, or model change and fails the build on regression.
- **Monitoring live quality:** [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] and [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/02_Log_Analytics_And_KQL|Log Analytics and KQL]] cover the telemetry and query layer used to sample live traces, track refusal and citation rates, and alert on quality or cost drift.
- **Search and log analytics parallels:** [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture, Indexing, and SPL Essentials]] shows how query-time search metrics and sampled event review work in an observability platform, paralleling offline evaluation over indexed logs.
- **Policy as code for eval thresholds:** [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as Code, Compliance, and FinOps]] provides a model for codifying RAGAS and retrieval thresholds as enforceable gates rather than manual review opinions.

## 4. Common traps and troubleshooting

| Symptom | Root cause | Diagnostic signal | Fix |
|---|---|---|---|
| Team tunes prompts while retrieval is broken | Final answer accuracy hides missing context | Low Recall@K and low Context Recall but high Faithfulness | Fix retrieval first with deterministic IR sweeps before prompt work |
| Aggregate NDCG improves while one query regresses badly | Only macro averages reviewed | Per-query deltas show negative `delta_ndcg` on a subset | Sort deltas ascending by `delta_ndcg`, inspect per-query before and after rankings, and fail CI on negative deltas |
| Benchmark looks great until new traffic arrives | Partially judged judgments treated unjudged docs as negative | High `unjudged` count in evaluation report | Expand judgments, report unjudged count, and add real logged queries |
| Synthetic Recall@5 is 0.95 but real users get wrong answers | Synthetic questions copy source wording and lack ambiguity | Real-query sample much lower than synthetic set | Use discriminative query generation, realism filtering, and supplement with 20–30 real logged queries |
| Faithfulness low while Context Recall high | Generator ignored context or hallucinated an extra claim | Generated statements not attributable to retrieved chunks | Enforce strict grounding and abstention prompt; run context swapping |
| Answer stays the same after swapping context for unrelated text | Generator relies on parametric memory, not retrieved evidence | Context-swap diagnostic shows unchanged answer | Fix system prompt with explicit context-only instruction and document-insufficiency abstention |
| Context Recall below Context Precision | Retriever finds precise chunks but misses prerequisite claims | Missing facts in reference ground truth | Widen retrieval, improve chunking or contextual retrieval, then measure claim-level attribution again |
| RAGAS-like scores vary between runs | LLM judge unpinned or criteria ambiguous | Different judge model or version across runs | Pin judge model and version, use observable criteria, report confidence intervals, and add human calibration |

**Bad versus good evaluation practice:**

- **Bad:** Taking 50 synthetic questions whose answers copy chunk text verbatim, checking only a single "answer quality 1–5" LLM score, and shipping when the average improves from 0.80 to 0.84.
- **Good:** Separate retrieval and generation suites; discriminative synthetic queries plus real logged questions; deterministic Recall@K, NDCG@K, MRR, MAP with unjudged counts; RAGAS faithfulness and relevancy on a pinned judge; per-query regression gating in CI.

## 5. Expert judgment (when to use and when not to)

| Evaluation layer | Cost and latency | Use when | Avoid when |
|---|---|---|---|
| Deterministic IR metrics (Recall@K, Precision@K, MRR, MAP, NDCG@K) | Milliseconds, zero tokens | Every chunking, embedding, fusion, or reranker change | No judged relevance labels exist yet |
| Claim-level RAGAS Context Recall and Precision | LLM judge calls, reference answers required | Offline release gates with golden answers | Live traffic without a reference answer |
| Reference-free Faithfulness and Answer Relevancy | LLM judge calls on sampled traces | Online monitoring and offline generation checks | Judge model is unpinned or uncalibrated |
| Synthetic discriminative queries | One-time LLM generation plus distractor retrieval | Cold-start before real traffic exists | Used as the only dataset forever |
| Context-swapping diagnostic | Cheap manual or scripted rerun | Suspecting parametric leakage or ignored context | Vector or prompt changes already validated by faithfulness judge |
| Human review of sampled failures | Expensive, slower | Calibrating judges and discovering new failure modes | Every release over large sets |

Build retrieval evaluation first because it is cheap, deterministic, and isolates the majority of RAG failures. Add LLM-judged generation metrics once retrieval meets recall gates. Keep the golden set staged: a small fast smoke set for daily work, a medium set for release gating, and a full regression set for high-confidence decisions. Never accept an aggregate improvement without checking per-query deltas and unjudged document counts, and always pair synthetic data with real user questions before declaring the pipeline production-ready.

## 6. Sources and evolution

- **RAGAS Documentation — Available Metrics:** definitions of Context Recall, Context Precision, Faithfulness, and Answer Relevancy, and claim-level attribution mechanics.
- **Microsoft Azure Architecture Center — RAG LLM End-to-End Evaluation Phase:** decoupling retrieval from generation, evaluation phases, and production evaluation workflow.
- **Anthropic — Demystifying Evals for AI Agents:** synthetic evaluation design, grading principles, and documented caution that evals must match real failure modes.
- **Shreya Shankar and Hamel Husain, *Evals for AI Engineers* (O'Reilly, 2026), Chapters 6–7:** synthetic dataset design, realism filtering, and production eval practices.
- **AI Engineering from Scratch, Phase 11 and Retrieval Evaluation Lab:** discriminative synthetic queries, context-swapping grounding diagnostic, chunking grid search, lost-in-the-middle effect, and the Retrieval Evaluation Lab contract — precision cutoff denominator, graded NDCG with zero-ideal guard, macro averages, per-query deltas, unjudged counts as zero gain, and `--fail-on-regression` exit code 1.
- **RAG track notes 05 and 06:** worked IR metrics table, RAGAS Context Recall versus Faithfulness worked example, offline versus online evaluation, pass thresholds, and diagnostic triage rows.
- **Platform observability and guardrails notes:** golden-set guidance of 50–200 questions, threshold calibration, and the broad OWASP and production-control context cross-linked from security.
- **Rigor corrections in this note:** separated TruLens RAG Triad (3 metrics) from RAGAS (4 metrics), distinguished chunk-level Retrieval Recall@K from claim-level RAGAS Context Recall, and reconciled golden-set sizing as staged 20–50 to 50–100 to 100–200 growth.

## Active recall

**1. A RAG pipeline returns a confident wrong answer. How do you tell whether retrieval or generation failed, and which metric family do you run first?**

> [!info]- Solution
> **Answer:** Check retrieval first with deterministic metrics: if the relevant chunks were absent from Top-K (low Recall@K or low claim-level Context Recall), retrieval failed and no prompt change can fix missing facts. If relevant chunks were present but the answer contains unsupported claims (low Faithfulness) or misses the question (low Answer Relevancy), generation failed. Run the fast non-LLM retrieval sweep first, then LLM-judged generation metrics.
>
> **Why:** The two failure points are independent; scoring only the end answer conflates them and wastes token budget tuning the wrong stage.

**2. What does NDCG@K add over Recall@K, and what does an unjudged document's zero gain actually mean?**

> [!info]- Solution
> **Answer:** NDCG@K rewards placing highly relevant chunks at the top of the ranking using graded relevance labels and logarithmic position discounts, whereas Recall@K only asks whether relevant chunks appeared anywhere in Top-K. Zero gain for an unjudged document is a scoring rule, not proof that the document is irrelevant; the eval must report the unjudged count and expand judgments when gaps are large.
>
> **Why:** A ranking metric without position discounts cannot distinguish a relevant chunk at rank 1 from rank 4, and silently treating unjudged documents as negative labels hides labeling gaps.

**3. Explain the difference between TruLens's RAG Triad and RAGAS's four metrics, and between chunk-level Recall@K and claim-level Context Recall.**

> [!info]- Solution
> **Answer:** TruLens's RAG Triad has three metrics: Context Relevance, Groundedness, and Answer Relevance. RAGAS has four: Context Precision, Context Recall, Faithfulness, and Answer Relevancy, splitting retrieval into precision plus recall. Chunk-level Recall@K is the fraction of judged relevant chunk IDs found in Top-K; RAGAS Context Recall is the fraction of reference-answer claims supported by the retrieved text. They measure different units and can diverge.
>
> **Why:** Conflating the frameworks or metric units produces misleading dashboards and wrong diagnoses of whether retrieval failed or generation failed.

**4. A team builds a 30-question synthetic golden set, sees Recall@5 of 0.95, and plans to stop there. What is missing?**

> [!info]- Solution
> **Answer:** Synthetic questions likely mimic source wording and miss ambiguity, multi-hop, and judgment questions, so build discriminative queries against similar distractor chunks, filter them on a 1–5 realism scale, and supplement with 20–30 real logged user queries. Grow the set over time from a 20–50 query smoke set to 50–100 for release gating and 100–200 for full regression, and report confidence intervals and per-query deltas instead of only a single average.
>
> **Why:** Good synthetic recall can coexist with bad production retrieval; validation on real user questions and staged growth keeps evaluation aligned with real failure modes.
