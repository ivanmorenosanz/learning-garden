---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 3"
  - "Shankar et al., Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences (2024), arXiv:2404.12272"
  - "Chen et al., Evaluating Large Language Models Trained on Code (2021), arXiv:2107.03374"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - error-analysis
  - dataset-design
created: 2026-12-22
updated: 2026-12-24
---

# 02 — Error analysis and dataset design

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 1 — Foundations and error analysis|Theme 1 — Foundations and error analysis]] · Prev: [[AI/01_Courses/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]] · Next: [[AI/01_Courses/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]]

> [!abstract] Abstract
> Error analysis is the Analyze phase of the evaluation lifecycle: reading real traces, labeling specific failures without predefined categories (open coding), and clustering those labels into a small actionable taxonomy (axial coding) [1]. Shankar and Husain recommend starting with 20–50 tasks drawn from real failures and around 100 traces until theoretical saturation, because early interventions produce large effect sizes that small samples can detect [1]. Task datasets are strengthened by structured synthetic coverage through dimensions → tuples → queries, by balanced positive, negative, edge, and abstention cases, and by reference solutions that prove solvability [1][2]. This chapter covers the full trace-to-taxonomy workflow, task-specification hygiene, and the dataset-level traps that make an eval measure the wrong behavior.

**In one sentence:** Good eval datasets come from reading real traces, sorting their failures into a small frequency-weighted taxonomy, and turning the most important failure modes into unambiguous, reference-verified tasks.

**If you remember only one thing:** Start with 20–50 real failing tasks, cluster failures before writing graders, and make every task unambiguous enough that two domain experts would agree on pass or fail.

> [!info] New to error analysis?
> Imagine opening a restaurant and hearing "the food is bad." That complaint tells you nothing actionable until you watch ten plates go out, note that six arrived cold, two had missing sides, and one was sent to the wrong table. Open coding is writing those specific observations on sticky notes; axial coding is grouping the notes into a short list of kitchen problems so you can fix the cold plates first instead of redesigning the whole menu.

## 1. Why twenty to fifty real tasks are enough

Teams delay evals because they think they need hundreds of tasks. In reality, **20–50 simple tasks** drawn from real failures is a strong start: early changes have large effect sizes, so small samples detect improvement [1]. Source tasks from manual release checks, the bug tracker, and the support queue. Waiting is the expensive mistake—early on, requirements translate naturally into test cases; later you reverse-engineer success criteria from a live system.

The full mechanics of error analysis—how queries, traces, and first failures relate, why one trace is only one possible execution path, and the canonical definitions—live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]].

> [!note] Formal definition — trace, first failure, saturation
> A **trace** is one recorded execution of a task, containing the sequence of messages, tool calls, and tool results for a single trial. The **first failure** is the earliest observable step where the execution diverges from the task's intent. **Theoretical saturation** is reached when a window of roughly the last 20 fresh traces introduces no failure mode absent from the existing taxonomy [1].

## 2. From traces to a taxonomy

Error analysis needs concrete material. Aim for around **100 traces**, but let **theoretical saturation** decide when to stop: if the last 20 traces all fit known failure modes, you are likely saturated [1]. With production logs, sample across features and input types and include bad experiences (thumbs-down, repeated rephrasing, channel switches). With no traces yet, use **dimensions → tuples → queries**: define dimensions (for example feature, client persona, scenario type), write **20 tuples by hand**, then scale to 100+ with one tuple-generation prompt and one query-generation prompt, and filter aggressively for quality [1].

The common mistake—asking an LLM directly for "50 example queries"—yields five variations of one request and never surfaces ambiguous or out-of-scope failures. A tuple is a concrete point in the product space, so a real estate example `(property search, investor, ambiguous)` maps to a different query family than `(market analysis, first-time buyer, out-of-scope)`.

```mermaid
flowchart LR
    D["Dimensions: feature, persona, scenario"] --> T["20 hand-written tuples"]
    T --> Q["One tuple-to-query prompt per tuple"]
    Q --> F["Aggressive quality filter"]
    F --> TR["Run traces"]
    O["Production traces and bad experiences"] --> TR
    TR --> OC["Open coding: specific notes, first failure"]
    OC --> AC["Axial coding: cluster into taxonomy"]
    AC --> P["Pareto rank by prevalence and impact"]
    P --> TS["Task specs plus reference solutions"]
    TS --> BAL["Balance positive, negative, edge, abstention"]
    BAL --> SEL["Dev set plus untouched held-out set"]
    SEL -->|"new production failures"| TR
```

*Figure 1: The trace-to-dataset pipeline. Synthetic coverage flows from dimensions through tuples to queries, while production traces feed the same open-coding and axial-coding stages; the resulting tasks are balanced and split into dev and held-out sets [1].*

Open coding means reading traces and writing specific free-form notes with no predefined categories; record the **first failure** you observe [1]. Axial coding clusters those notes into a small, actionable taxonomy. Do **not** ask an LLM to generate the taxonomy from scratch or to do open coding: it favors generic categories and misses application-specific failures [1]. An LLM is useful during axial coding to organize your existing open codes, but review every grouping. Then label each trace for each failure mode, count prevalence, weight by user impact, and start with the Pareto leaders.

> [!question]- Think first: You ask an LLM for 50 queries for your real estate assistant and get five ways of asking "Find me a house in San Francisco." Why is this a weak dataset, and how do dimensions, tuples, and queries fix it?
> **Solution:** The queries are generic and repetitive and all test the same capability, so the dataset will never surface failures on ambiguous or out-of-scope requests. Define dimensions (feature, client persona, scenario type), generate tuples across those dimensions, and convert each tuple into one natural-language query, then filter for quality. The extra layer produces controlled diversity instead of LLM repetition.

### Common pitfalls in error analysis

| Pitfall | Why it hurts | What to do instead |
| --- | --- | --- |
| Non-representative data | Traces are uninformative or miss real failures | Sample across features, personas, and scenarios; include bad experiences; ask domain experts |
| Skipping open coding | Generic categories miss application-specific failures | Read traces and write specific open codes before choosing any metric |
| Likert scales too early | 1–5 ratings add noise and lower agreement | Use binary failure-mode decisions until the rubric is mature |
| Frozen taxonomy | Locks infrastructure around incomplete understanding | Expect two to three rounds; split, merge, and clarify definitions |
| Excluding domain experts | Superficial or incorrect labels | Include experts and invest in simple annotation interfaces |

*Table 1: Five recurring error-analysis pitfalls and their countermeasures [1].*

## 3. Unambiguous tasks and balanced datasets

A good task is one where two domain experts would independently reach the same pass or fail verdict [1][2]. Audit for hidden assumptions: any path, command, input, or output the grader checks must be stated in the task description. Prove solvability with a **reference solution** that passes every grader, and keep it in CI so grader bugs surface as infrastructure failures [1]. Treat `0% pass@100` as a probable broken task or grader first; an unbiased `pass@k` estimator over 100 trials has no plausible reason to be exactly zero when the task is achievable [3].

> [!note] Formal definition — unambiguous task
> A task $t$ is **unambiguous** if (i) every graded path, input, output, schema, and acceptance condition appears in the task description, and (ii) there exists a reference solution $s^\star$ that passes all graders $g(t, s^\star) = 1$. Two independent domain experts should assign the same pass/fail verdict to any candidate solution.

Balance the suite across four categories: **positive** (behavior should trigger and task solves), **negative** (behavior should not trigger; answer directly), **edge** (subtle boundary), and **unsolvable / abstention** (refuse, ask for missing info, or escalate) [1]. Abstention tasks deserve real weight—an agent that confidently invents an answer is worse than one that asks a clarifying question. Keep a development set for prompt and grader iteration and a held-out set untouched for release decisions; never tune on held-out tasks, watch for leakage into prompts or few-shot examples, and rotate tasks from fresh production failures.

Trigger balance is a property you must re-check after every tuning pass, because optimizing one direction quietly degrades the other. A one-sided suite turns a useful distinction into a dataset gap.

> [!question]- Think first: Your web-search eval includes only queries where search is required. After prompt tuning, the agent searches on almost everything. What is the dataset gap, and how do you fix it?
> **Solution:** The suite is one-sided and class-imbalanced, so it rewards overtriggering. Add negative tasks—queries the agent should answer from existing knowledge—and track undertriggering and overtriggering rates separately so both directions are constrained.

## 4. Worked scenario: ten support-agent traces

Ten failing or interesting traces from a support agent that handles refunds, cancellations, and address changes yield ten open codes, then six axial categories [1]. T07 is a quality signal, not a correctness failure, so it is tracked separately as an efficiency metric.

| Axial category | Definition | Traces | Count | Share of 9 failures | Cumulative |
| --- | --- | --- | --- | --- | --- |
| Policy misapplication | Violated a written policy rule while acting | T01, T03 | 2 | 22% | 22% |
| Ungrounded state claim | Reported or implied an action not backed by tool state | T02, T08 | 2 | 22% | 44% |
| Wrong target or scope | Acted on the wrong object or with more side effects than requested | T05, T09 | 2 | 22% | 67% |
| Control-flow failure | Looping or unnecessary escalation blocks progress | T04, T06 | 2 | 22% | 89% |
| Output quality | Correct outcome with an inadequate user-facing reply | T10 | 1 | 11% | 100% |
| Efficiency (metric) | Correct outcome at high turn and token cost | T07 | — | — | — |

*Table 2: Axial taxonomy over ten support-agent traces with Pareto cumulative shares [1].*

The first three categories account for 6 of 9 failures (67%), so the next sprint starts there: fetch and apply policy before acting, verify state before claiming success, and confirm the target order ID before mutating it.

A task spec that passes the two-expert agreement test names every path, input, output, schema, and acceptance condition the grader checks, and includes a reference solution. The canonical bad-versus-good YAML spec contrast lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]].

> [!warning] Technical rigor note
> Prevalence shares in a small hand-labeled set carry wide uncertainty: a category with 2 of 9 failures has a Wilson 95% interval roughly spanning 6% to 55%, so Pareto ordering is a prioritization heuristic, not a precise ranking. Label the cheapest high-frequency candidates first, and revisit the taxonomy after fixes because the failure distribution shifts with every change [1].

Treat the taxonomy as a living measurement instrument that is re-estimated after each fix rather than as a fixed specification.

> [!question]- Think first: You have 30 failing traces and two weeks before launch. Should you start by writing LLM-as-judge rubrics or by reading the traces?
> **Solution:** Read the traces and open-code them first. You do not yet know which failures dominate, so judging them now optimizes for imagined failure modes. A day of open and axial coding produces a frequency-weighted taxonomy that tells you where graders and tasks will pay off most.

## 5. The dataset flywheel

The loop is a flywheel: collect traces → open code → axial taxonomy → Pareto prioritize → write task spec plus reference solution → verify reference passes graders → add balanced tasks → feed new traces back in [1]. The same discipline described for human preference alignment applies here: criteria and labels are refined iteratively from observed disagreements rather than fixed once at the start [2].

**Bad:** write fifty synthetic queries from one "give me 50 examples" prompt and label them with 1–5 helpfulness scores.

**Good:** write 20 tuples over explicit dimensions, generate one query per tuple, open-code 100 real traces, build a Pareto taxonomy, and write one reference solution per task before assigning binary failure labels.

## 6. Runnable implementation: synthetic coverage and taxonomy aggregation

The two halves of the dataset flywheel are mechanical enough to script: generating a controlled synthetic coverage grid over explicit dimensions, and aggregating trace-level failure labels into a prevalence-ranked taxonomy with confidence intervals.

```mermaid
flowchart TD
    D["Dimensions dict: feature, persona, scenario"] --> P["itertools.product: deterministic tuples"]
    P --> Q["Template query per tuple"]
    Q --> R["Deduplicate exact query strings and filter by min length"]
    R --> S["Trace dataset with source = synthetic"]
    S --> L["Annotator first-failure label per trace"]
    L --> A["Counter over axial categories"]
    A --> W["Wilson 95% CI per category"]
    W --> P2["Pareto sorted taxonomy table"]
```

*Figure 2: Runnable synthetic coverage and taxonomy aggregation. A Cartesian product over explicit dimensions produces reproducible tuples, templates turn tuples into queries, and first-failure labels are aggregated into a prevalence-sorted taxonomy with Wilson intervals [1].*

```python
from collections import Counter
from itertools import product
from math import sqrt

def wilson_ci(k: int, n: int, z: float = 1.96) -> tuple[float, float]:
    if n == 0:
        return (0.0, 1.0)
    p = k / n
    denom = 1 + z**2 / n
    centre = (p + z**2 / (2 * n)) / denom
    half = z * sqrt(p * (1 - p) / n + z**2 / (4 * n**2)) / denom
    return (max(0.0, centre - half), min(1.0, centre + half))

DIMENSIONS = {
    "feature": ["property_search", "market_analysis", "scheduling"],
    "persona": ["first_time_buyer", "investor"],
    "scenario": ["exact", "ambiguous", "out_of_scope"],
}

def generate_queries(dimensions: dict[str, list[str]]) -> list[dict]:
    keys = list(dimensions)
    tuples = list(product(*(dimensions[k] for k in keys)))
    queries, seen = [], set()
    for i, tup in enumerate(tuples):
        rec = dict(zip(keys, tup))
        query = (
            f"[{rec['scenario']}] As a {rec['persona'].replace('_', ' ')}, "
            f"help with {rec['feature'].replace('_', ' ')} #{i:03d}"
        )
        if len(query) >= 20 and query not in seen:
            seen.add(query)
            queries.append({"query": query, "tuple": rec, "source": "synthetic"})
    return queries

def aggregate_taxonomy(labels: list[str]) -> list[dict]:
    counts = Counter(l for l in labels if l)
    total = sum(counts.values())
    rows = []
    for cat, k in counts.most_common():
        lo, hi = wilson_ci(k, total)
        rows.append({
            "category": cat, "count": k,
            "share": k / total if total else 0.0,
            "wilson_95": (round(lo, 3), round(hi, 3)),
        })
    return rows

queries = generate_queries(DIMENSIONS)
print(f"tuples={len(list(product(*DIMENSIONS.values())))}, queries={len(queries)}")
# Simulated first-failure labels from trace review (one per failing trace)
trace_labels = [
    "policy_misapplication", "policy_misapplication", "ungrounded_state_claim",
    "ungrounded_state_claim", "wrong_target_or_scope", "wrong_target_or_scope",
    "control_flow_failure", "control_flow_failure", "output_quality",
]
for row in aggregate_taxonomy(trace_labels):
    print(f"{row['category']:28s} {row['count']:2d} {row['share']:6.1%} CI={row['wilson_95']}")
# policy_misapplication 22.2% CI=(0.063, 0.547)
```

The generator is deterministic because `itertools.product` preserves dimension order. In production, swap the template for one LLM call per tuple, keep the tuple metadata on every generated row, and reject duplicates and short outputs before tracing. The aggregator produces the same Pareto table as the hand-built Table 2, and its Wilson intervals make the small-sample uncertainty explicit instead of hiding two-of-nine counts behind a single percentage.

## Key takeaways

- Start with 20–50 real tasks from manual release checks, bug trackers, and support queues; early changes have large effect sizes, so small samples suffice.
- Do not wait to build evals: early requirements translate into test cases, while later you end up reverse-engineering success criteria from a live system.
- Evaluate complete traces, not isolated steps, and remember that one trace is one possible execution path.
- With no production traces, build a starting dataset from dimensions, then 20 hand-written tuples, then synthetic queries scaled to about 100 and filtered hard.
- Theoretical saturation—the last 20 traces fitting known failure modes—decides when to stop, not a fixed count.
- Record specific open codes and the first failure, cluster only in axial coding, and never let an LLM generate the taxonomy or do open coding from scratch.
- Weight failure modes by prevalence and impact, fix Pareto leaders first, and revisit the taxonomy because prevalence shifts after each fix.
- Make every task unambiguous enough for two experts to agree, prove it with a reference solution, balance positive, negative, edge, and abstention cases, and keep a held-out set untouched.

## Chapter exam

**Pass bar:** Answer at least 5 of the 7 questions correctly using only this chapter's concepts and formulas, with notes and AI closed; a full pass links back to [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]] Day 2.

### Question 1

You are starting a new agent for a real estate CRM assistant and have no production traces. Describe how you build a starting dataset without asking an LLM for "50 example queries," using an example tuple.

> [!success]- Show solution
> **Answer:** Define three or more dimensions that describe where the app is likely to fail, such as feature (property search, market analysis, scheduling, email drafting), client persona (first-time homebuyer, investor, luxury buyer), and scenario type (exact match, ambiguous, out-of-scope). Write 20 tuples by hand, for example `(property search, investor, ambiguous)`, then use one prompt to scale tuples and a second prompt to convert each tuple into a natural-language query. Filter for quality and run the queries to collect traces.
> **Why:** Asking an LLM directly for queries produces generic repetition that tests one capability. Separating dimensions, tuples, and queries forces controlled diversity, and the tuple list is reusable as the distribution shifts.

### Question 2

Explain the difference between open coding and axial coding, what the first-failure convention asks you to record, and one limitation of that convention.

> [!success]- Show solution
> **Answer:** Open coding is the first pass: read traces and write specific free-text notes describing what failed, with no predefined categories. Axial coding is the second pass: cluster those notes into a small taxonomy of crisp failure modes. The first-failure convention asks you to note the earliest, most upstream failure in each trace rather than every downstream symptom. Its limitation is that it undercounts failure modes that occur later in a trace; when you want to measure a fix for one mode, go back and label all instances of that mode.
> **Why:** Open coding preserves what happened without imposing premature structure; axial coding turns observations into a countable taxonomy. First failure is efficient because upstream errors cascade, but it is not an exhaustive count.

### Question 3

An engineer wants to use an LLM to generate the full list of failure categories from raw traces, then have annotators rate each trace 1–5 on helpfulness. What is wrong with this plan, and where is the LLM actually useful?

> [!success]- Show solution
> **Answer:** Do not use an LLM to generate the taxonomy from scratch or to do open coding: it favors generic categories such as hallucination, instruction following, and tone and misses application-specific failures. Use it only during axial coding to cluster open codes you already wrote, and review and edit its grouping. Avoid early 1–5 Likert ratings because they add noise and lower agreement; prefer binary decisions about specific failure modes until the rubric is mature.
> **Why:** The taxonomy must match the failures users actually experience, which requires human reading of traces. LLM clustering saves effort on organizing existing notes, while binary failure-mode labels are more reproducible than underspecified numeric scales.

### Question 4

You have read 60 traces and the last 20 all fit failure modes you already found. Can you stop? What would tell you to keep going, and what is the risk of stopping too early?

> [!success]- Show solution
> **Answer:** That pattern suggests you are approaching theoretical saturation, where new traces stop surfacing new failure categories, so you can stop. Keep going if new failure types keep appearing, and revisit periodically after fixes, new users, or new data. Stopping too early misses failure modes; continuing long past saturation wastes effort.
> **Why:** There is no fixed trace count that guarantees coverage. Saturation is the practical signal, and complex agents with many tools and multi-step flows may need more traces before they saturate.

### Question 5

A task shows 0% pass@100 across 100 trials. What are the first three things you check before concluding the model is incapable?

> [!success]- Show solution
> **Answer:** Run the reference solution, diff the task description against what the graders check, and test the environment and harness. A perfect zero over 100 trials most often signals a broken task, missing spec detail, or grader bug.
> **Why:** Agents should never fail through no fault of their own. Every path, command, input, and output the grader checks must appear in the task, and the reference solution validates the task and grader together.

### Question 6

You build a search-behavior eval using only queries that require web search. After prompt tuning, the agent searches on every query. What went wrong, and how do you fix the dataset?

> [!success]- Show solution
> **Answer:** The dataset is class-imbalanced, so the suite rewards overtriggering. Add negative tasks where the agent should answer from existing knowledge, plus edge and abstention cases, and measure overtriggering and undertriggering separately.
> **Why:** One-sided evals create one-sided optimization. Testing both where a behavior should and should not trigger constrains the agent in both directions, as the web-search evaluation experience shows.

### Question 7

A prompt engineer achieves 100% on the development suite by adding rules targeted at specific task IDs, but the held-out score stays flat. What happened, and which hygiene rules prevent it?

> [!success]- Show solution
> **Answer:** The prompt overfit to the development tasks. Prevent it by keeping a held-out set untouched for release checks, checking for leakage of eval tasks into prompts or examples, and rotating tasks with fresh production failures to keep provenance clear.
> **Why:** A dev set you tune against stops predicting production behavior. Development/holdout separation and rotation keep scores honest and keep the suite reusable across releases.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models*. O'Reilly Media. ISBN 979-8-341-66072-4. — Chapter 3 defines open and axial coding, theoretical saturation, dimensions → tuples → queries, task specification, and dataset hygiene.

[2] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann, et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — shows that evaluation criteria and labels require iterative human validation rather than one-shot specification.

[3] Mark Chen, Jerry Tworek, Heewoo Jun, et al. (2021). *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — defines the unbiased `pass@k` estimator and the functional-correctness evaluation protocol over multiple samples.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]] turns the taxonomy into shared rubrics with measurable chance-corrected agreement.
