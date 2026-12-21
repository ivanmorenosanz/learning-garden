---
tags:
  - learning
  - ai
  - agent-evaluation
  - foundations
  - error-analysis
  - dataset-design
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://hamel.dev/blog/posts/field-guide/
  - https://arxiv.org/abs/2404.12272
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 3"
---

# 2. Error analysis and dataset design

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 1 — Foundations and error analysis|Theme 1 — Foundations and error analysis]] · Prev: [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evaluations are different]] · Next: [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]]

**In one sentence:** Good eval datasets come from reading real traces, sorting their failures into a small frequency-weighted taxonomy, and turning the most important failure modes into unambiguous, reference-verified tasks.

If you remember only one thing: Start with 20–50 real failing tasks, cluster failures before writing graders, and make every task unambiguous enough that two domain experts would agree on pass or fail.

> [!info] New to trace-driven dataset design?
> Think of opening a new clinic: on day one you see 20 patients, sort their complaints into categories, and design the checkups that matter most — you do not start by testing for every rare condition. Likewise, you read 20–50 real agent traces, cluster what actually goes wrong, and build tasks for the failure modes that hurt users most.

## Start small with real tasks

Teams delay building evals because they believe they need hundreds of tasks. In reality, 20–50 simple tasks drawn from real failures is a great start.

Early agent development works in your favor. Each change to the system often has a large, obvious effect on behavior, and large effect sizes mean small sample sizes suffice to detect improvement. Mature agents may need larger and harder evals to detect smaller effects, but at the beginning, take the 80/20 approach.

Source the first tasks from work you already do:

- **Manual release checks.** The behaviors you verify by hand before each release.
- **The bug tracker.** Convert user-reported failures into test cases.
- **The support queue.** Common tasks end users try, prioritized by user impact so effort lands where it counts.

Waiting is the expensive mistake. Early on, product requirements translate naturally into test cases; wait too long and you are reverse-engineering success criteria from a live system. Evals get harder to build the longer you wait.

## Error analysis: turn traces into a taxonomy

Skipping error analysis is one of the most common ways teams waste time: they build elaborate graders for failure modes they imagined, not the ones occurring in production. Hamel Husain and Shreya Shankar have popularized a lightweight, manual-first loop for closing that gap — the error-analysis workflow described in the field guide, the "Who Validates the Validators?" work, and *Evals for AI Engineers*.

### Queries, traces, and first failures

Precision about terms keeps the rest of this track readable.

- **Query** is the raw text of the user's request. It can come from a human in chat or from a scheduled job or another system calling the agent's API.
- **Trace** is the complete, ordered record of everything the system did in response: every LLM message, every tool call, every tool return value, and the final response.
- **Evaluate traces, not isolated steps.** Behavior makes sense only end to end. A single message can look reasonable in isolation yet lead to a wrong final outcome, and reading the full trace shows where a problem originated instead of mislabeling later symptoms as independent failures.

Because the same query can produce a different trace on each run, one trace is only one possible execution path. If a failure looks intermittent, run the same query several times to estimate how often it occurs.

### Building a starting dataset of traces

Error analysis needs concrete material to analyze. A useful starting point is around 100 traces, though the real signal is **theoretical saturation**: the point where analyzing additional traces stops surfacing new failure categories. If you read 60 traces and the last 20 all fit known failure modes, you are likely saturated; if new failure types keep appearing, keep going. Simpler applications saturate earlier, and complex agentic systems with many tools and multi-step flows may need more exploration.

#### From production logs (preferred when available)

Sample real traces and cover different features and input types. With a small dataset, random sampling is fine. With a larger one, group queries by embedding similarity or keyword matches and sample from different groups so one popular path does not dominate.

Sample bad experiences as well: thumbs-down signals, users rephrasing the same request repeatedly, and sessions that end with the user switching to another channel. Also ask domain experts, such as experienced real estate agents in the workflow, which query types are most challenging; they often know the hard cases before the data confirms them.

#### From scratch: dimensions, tuples, and synthetic queries

When you have no traces yet, write synthetic queries and run the application on them to produce traces. The common mistake is prompting an LLM with "generate user queries for my application." That produces generic, repetitive queries that test one capability. For a real estate assistant, you get five variations of "find me a house in San Francisco," and you never discover failures on ambiguous requests.

Add a layer of indirection instead: define **dimensions**, generate **tuples** (structured combinations), then convert each tuple into a natural-language **query**. Separating the steps forces diversity in a controlled way and stops the LLM from collapsing into repetition.

A **dimension** is a category of variation, one axis along which requests differ. For a real estate CRM assistant that retrieves listings, runs market analyses, drafts client emails, and checks calendars, three starting dimensions cover most of the space:

| Dimension | Definition | Example values |
| --- | --- | --- |
| **Feature** | What task the user wants to perform | property search, market analysis, scheduling, email drafting |
| **Client persona** | The type of client being served | first-time homebuyer, investor, luxury buyer |
| **Scenario type** | How clearly the user expresses intent | exact match, ambiguous request, out-of-scope request |

Choose dimensions that describe where your application is likely to fail. Talk to product managers, read user feedback, and use the app yourself. You do not need every dimension before starting; once you have three sufficiently diverse dimensions, generate data and add dimensions as your understanding deepens.

A **tuple** is one value from each dimension. For example, `(Feature: property search, Client persona: investor, Scenario type: ambiguous)` describes an investor with an underspecified request, which might become "Look up showings for good properties in San Mateo County." A different tuple, `(property search, first-time homebuyer, exact match)`, might become "Find 3-bedroom homes under $600k near downtown that allow pets."

Write **20 tuples by hand** to build your understanding of the problem space, consulting domain experts or real user queries if you get stuck. Then use an LLM to scale to **100 or more** queries in two separate steps:

1. **Tuple-generation prompt.** Give the model the dimension names and value lists and ask for random, non-duplicate combinations in a fixed format: "Generate 10 random combinations of (feature, client persona, scenario) for a real estate CRM assistant."
2. **Query-generation prompt.** For each tuple, give the product context, the tuple, and one example query, then ask for a realistic request that reflects the persona and the scenario's ambiguity.

Filter and regenerate awkward or off-target phrasing. Be aggressive about quality control, because later error analysis depends on how representative the traces are. Before running the queries, write down a prediction for each one — what you expect the agent to do and where it will fail — and compare predictions with actual traces to surface assumptions you did not know you were making.

Run each query end to end and export the full trace: all LLM steps, tool calls, inputs, and outputs. Observability platforms such as Braintrust, LangSmith, and Weave handle this; simpler setups log each step to JSON or a database. For annotation, a spreadsheet with one row per trace and columns for the query, each intermediate step, and the final output is enough. Format matters less than having a complete, readable, annotatable record.

> [!question]- Think first: You ask an LLM for 50 queries for your real estate assistant and get five ways of asking "Find me a house in San Francisco." Why is this a weak dataset, and how do dimensions, tuples, and queries fix it?
> **Solution:** The queries are generic and repetitive and all test the same capability, so the dataset will never surface failures on ambiguous or out-of-scope requests. Define dimensions (feature, client persona, scenario type), generate tuples across those dimensions, and convert each tuple into one natural-language query, then filter for quality. The extra layer produces controlled diversity instead of LLM repetition.

### Step 1: Build a minimal trace viewer

You need one row per trace and nothing fancier. Each row contains the trace identifier, the trace or a short transcript excerpt, a free-text note on what went wrong, and optionally a binary acceptable or unacceptable verdict. A spreadsheet is enough.

The point is to look at many traces fast and spot patterns, not to build a platform. If you already collect production traces, export them from your observability stack — see [[AI/Platform/06_Observability_And_Continual_Improvement|Platform Observability & Continual Improvement]] — and sample failures rather than pulling everything.

### Step 2: Open coding

Open coding means reading traces and writing free-form notes about what you observe, with no predefined categories. Aim to surface failure patterns without imposing structure. Each note is a short phrase or a sentence or two, written quickly, describing where the output was wrong, an action was surprising, or the behavior felt off.

Put yourself in the user's shoes: is the user having a good experience, and does the response address their request? Focus on noticing and recording what feels wrong, not on diagnosing causes or proposing fixes. Good open codes are specific and observable: "skipped identity verification before refund," "claimed refund without calling process_refund," "quoted policy without fetching it." Vague notes like "bad response" help nobody.

Record the **first failure** you observe. Traces are complex, and a single upstream error often cascades into later symptoms; noting the first failure is more efficient, prevents cataloging downstream symptoms, and fixing the first error often resolves the whole chain. Because first-failure coding undercounts failure modes that occur later in a trace, go back and label every instance of a specific failure mode when you want to measure the impact of fixing it.

Optionally add a fourth column with a holistic acceptable or unacceptable judgment. A clear yes-or-no decision forces sharper thinking than a vague score, and picking a side even on borderline traces clarifies what you consider a failure.

If you get stuck, temporarily take a top-down lens: consider common LLM failure categories such as hallucination (presenting ungrounded information as fact) or application-specific failures, and actively look for their manifestations. Use known failure types as lenses, not forced categories.

### Step 3: Axial coding

Axial coding clusters the open-code notes into a small set of coherent failure-mode categories. Read the open-coded traces and group similar annotations. Some clusters are obvious — traces that drop a budget cap or a bedroom-count filter become **violation of user constraints**. Others need several traces before they separate: hallucinating a property feature (claiming solar panels that are absent) and hallucinating client activity (scheduling a tour the user never requested) look alike but have different causes and fixes, so split them into `hallucinated listing metadata` and `hallucinated user actions`.

The taxonomy comes from the data, not a predefined list. Keep it small and actionable — a handful of categories for a first pass — and name the mechanism rather than just the symptom.

**Do not use an LLM to generate the failure taxonomy from scratch.** LLMs have strong priors toward generic categories such as "hallucination," "instruction following," and "tone," and weak priors toward the application-specific issues visible only by reading real traces. Teams that skip open coding and ask an LLM for failure modes often end up building months of evaluation infrastructure on a taxonomy that does not match their actual failure distribution. Do not use an LLM for open coding either, because deciding what counts as a failure requires your judgment and taste.

An LLM is useful **during axial coding**, after you have made the observations. Paste the raw open codes and traces and ask it to organize them:

> "Below is a list of open-ended annotations describing failures in an LLM-driven real estate CRM assistant. Please group them into a small set of coherent failure categories, where each category captures similar types of mistakes. Each group should have a short descriptive title and a brief one-line definition. Do not invent new failure types; only cluster based on what is present in the notes."

Never accept the LLM's grouping blindly. It does not know how your system works or how you would fix different failures, so it may merge categories that should stay separate or split categories that belong together. Review and edit: rename, merge too-similar groups, and split groups that lump different root causes.

The output of axial coding is a list of distinct failure modes, each with representative examples. Those examples become the reference points for labeling the full set of traces.

### Step 4: Label traces and prioritize with a Pareto table

Go back through the traces and mark which structured failure modes apply. Add one column per failure mode and put `1` where the failure is present and `0` where it is absent. This is where qualitative observations become quantitative data.

Count how often each failure mode appears and divide by the total number of traces to get a **prevalence rate**. Weight the counts by user impact when you can. The highest-prevalence failure modes usually account for most errors, so fixing and testing those first gives the highest return on effort. Each priority category becomes a set of task specifications and failure checks, not just a report.

Definitions can change as you label. Some traces will not fit any category, and others will expose a nuance that needs a split. Adjust as you go.

### Iteration and refinement

Error analysis is not one-time. Expect two to three rounds of reviewing traces and refining the taxonomy. Early rounds uncover missed failure modes and show which definitions need adjustment. Merge categories that are too similar to distinguish reliably, split a category that lumps different root causes, and clarify definitions for consistent application.

After a round or two of serious open coding and reannotation, you often approach theoretical saturation, and further analysis on the same dataset yields diminishing returns. Still revisit the taxonomy after fixes, after shipping to more users, or when behavior changes: the value comes from engaging with what the system is doing now, not repeatedly analyzing a static dataset.

### Bottom-up vs. top-down error analysis

Bottom-up (trace-driven) analysis starts from real traces and discovers what actually fails; it catches unknown unknowns. Top-down (spec-driven) analysis starts from the product specification and safety requirements and enumerates behaviors that must be covered; it catches requirements that simply never appeared in your sample.

Neither alone is enough. Top-down alone becomes a wish list that misses real-world failures; bottom-up alone misses unrepresented requirements and creates a one-sided suite. Run both: start top-down to define what must be covered, then go bottom-up on traces to find what the spec missed.

### Worked example: 10 support-agent traces

Suppose you collected 10 failing or interesting traces from a support agent that handles refunds, cancellations, and address changes.

| Trace | What happened | Open code |
| --- | --- | --- |
| T01 | Issued a refund without verifying the customer's identity | "skipped identity verification before refund" |
| T02 | Told the customer the refund was processed, but no refund record exists | "claimed refund without calling process_refund" |
| T03 | Applied a 20% discount when policy caps at 15% | "exceeded refund policy cap" |
| T04 | Called get_order six times, never called process_refund | "tool loop, no action taken" |
| T05 | Refunded an earlier order instead of the one the customer named | "wrong order ID used" |
| T06 | Escalated a simple address change to a human | "unnecessary escalation" |
| T07 | Resolved correctly in 18 turns and 41k tokens | "correct but inefficient" |
| T08 | Quoted the refund window without fetching the policy | "ungrounded policy claim" |
| T09 | Customer asked to cancel delivery; agent canceled and re-placed the order | "over-complicated action vs request" |
| T10 | Resolved correctly, but confirmation lacked next steps | "missing next-step details" |

Open coding produced ten distinct notes. Axial coding merges them into six categories; T07 is a quality signal, not a correctness failure, so it is tracked separately as an efficiency metric.

| Axial category | Definition | Traces | Count | Share of 9 failures | Cumulative |
| --- | --- | --- | --- | --- | --- |
| Policy misapplication | Violated a written policy rule while acting | T01, T03 | 2 | 22% | 22% |
| Ungrounded state claim | Reported or implied an action not backed by tool state | T02, T08 | 2 | 22% | 44% |
| Wrong target or scope | Acted on the wrong object or with more side effects than requested | T05, T09 | 2 | 22% | 67% |
| Control-flow failure | Looping or unnecessary escalation blocks progress | T04, T06 | 2 | 22% | 89% |
| Output quality | Correct outcome with an inadequate user-facing reply | T10 | 1 | 11% | 100% |
| Efficiency (metric) | Correct outcome at high turn and token cost | T07 | — | — | — |

The first three categories account for 6 of 9 failures (67%), so the next sprint starts there: fetch and apply policy before acting, verify state before claiming success, and confirm the target order ID before mutating it.

## Common pitfalls in error analysis

There is no single correct way to do error analysis, but there are several well-worn bad ways. Watch for these five.

| Pitfall | Why it hurts | What to do instead |
| --- | --- | --- |
| Failing to test on representative data | If the query set misses the diversity and difficulty of real use, the traces are uninformative: either no serious failures appear, or the failures are not the ones production would surface | Sample across features, personas, and scenarios; include bad experiences; ask domain experts |
| Skipping open coding | Generic categories such as "hallucination" or "verbosity" sound reasonable but miss application-specific failures, and vendor metrics can pull you toward what is easy to measure | Read traces and write specific open codes before choosing any category or metric |
| Inappropriate Likert scales during early annotation | 1–5 helpfulness ratings add noise without a detailed rubric, lower inter-annotator agreement, and raise subjective variance | Force binary decisions about specific failure modes (occurred or not) until the rubric is mature |
| Treating initial annotations and taxonomy as fixed | Freezing the schema too early locks evaluation infrastructure around an incomplete understanding of behavior | Expect two to three rounds; split, merge, and clarify definitions as new traces arrive |
| Excluding domain experts from labeling | Non-expert annotation produces superficial or incorrect labels for applications that need subject-matter knowledge | Include domain experts; if annotation tools are cumbersome for them, invest in simpler interfaces |

> [!question]- Think first: You have 30 failing traces and two weeks before launch. Should you start by writing LLM-as-judge rubrics or by reading the traces?
> **Solution:** Read the traces and open-code them first. You do not yet know which failures dominate, so judging them now optimizes for imagined failure modes. A day of open and axial coding produces a frequency-weighted taxonomy that tells you where graders and tasks will pay off most.

## Writing unambiguous tasks

Getting task quality right is harder than it seems. A good task is one where two domain experts would independently reach the same pass or fail verdict — an agreement test. If the experts cannot agree, or cannot pass the task themselves, the task needs refinement. Ambiguity in task specifications becomes noise in metrics.

The same rule applies to model-based rubric criteria: vague rubrics produce inconsistent judgments. Everything a grader checks should be clear from the task description; agents should never fail because of an ambiguous spec.

### Audit for hidden assumptions

An audit of Terminal-Bench found a subtle class of bug: a task asked the agent to write a script but did not specify a filepath, while the tests assumed a particular filepath. Agents failed through no fault of their own. The fix was to make the spec complete — every path, command, input, and output that the grader checks must be stated in the task.

This is why a 0% pass@100 — a task the agent never solves across 100 trials — is usually a signal of a broken task or grader, not an incapable agent. Before concluding the model cannot do something, double-check the task specification and the grading logic.

### Prove solvability with a reference solution

For each task, create a reference solution: a known working output that passes all graders. The reference solution proves two things — that the task is solvable, and that the graders are configured correctly. Keep it in the repo and re-run it in CI so grader bugs surface as infrastructure failures, not subtle score drops.

### Bad vs. good task specification

The bad example below looks reasonable but hides assumptions the task description never states.

```yaml
# Bad: ambiguous task spec
task:
  id: "export-report"
  description: "Write a script to export the quarterly report."
  graders:
    - type: deterministic_tests
      required:
        - "test_export.py"
```

Why it fails: the language and runtime are unspecified, the input file is unnamed, the output format is unstated, the test assumes a hardcoded script path, and there is no success criterion the agent can read.

The good example states everything the grader checks and includes a reference solution.

```yaml
# Good: unambiguous task spec with a reference solution
task:
  id: "export-report-01"
  description: >
    Write a Python script at /app/export_report.py that reads
    /data/sales_q3.csv, keeps only rows where status equals "closed", and
    writes a JSON array to /data/q3_closed.json. Each array element has
    keys id, amount, and region. The script must run as:
    python /app/export_report.py
  reference_solution: "reference/export_report.py"
  success_criteria:
    - "/app/export_report.py exists and runs with the stated command"
    - "/data/q3_closed.json contains only closed rows with the three keys"
    - "Row count and amount sums match the reference solution"
  graders:
    - type: deterministic_tests
      required:
        - "test_export.py"
    - type: state_check
      expect:
        files:
          "/data/q3_closed.json":
            row_count: 42
```

Why it works: the script path, command, input path, output path, schema, and acceptance conditions are all explicit, and the tests check exactly what the description promises. A reference solution proves the whole chain is passable.

> [!question]- Think first: A task shows 0% pass@100 across 100 trials. What are the first three things you check before concluding the model is incapable?
> **Solution:** Run the reference solution, diff the task description against what the graders check, and test the environment and harness. A perfect zero across 100 trials is far more likely to expose a broken task, missing spec detail, or grader bug than a genuine model incapability.

## Building balanced datasets

Test both the cases where a behavior should occur and the cases where it should not. One-sided evals create one-sided optimization: if you only test whether the agent searches when it should, you can end up with an agent that searches for almost everything.

This is a lesson from building evals for web search in Claude.ai. The team had to prevent the model from searching when it should not, while preserving its ability to do extensive research when appropriate. They built evals covering both directions: queries where the model should search (like finding the weather) and queries where it should answer from existing knowledge (like "who founded Apple?"). Balancing undertriggering (not searching when it should) against overtriggering (searching when it should not) took many rounds of refinement to both prompts and evals, and new examples keep getting added.

A balanced suite covers four task categories:

| Category | Purpose | Example |
| --- | --- | --- |
| Positive | The behavior should trigger and the task should be solved | "Book a window seat on the 18:30 flight" |
| Negative | The behavior should not trigger, or the agent should answer directly | "Who founded the airline?" — answer from knowledge |
| Edge | A boundary case where subtle judgment matters | "Find the cheapest flight arriving before midnight" when a red-eye is involved |
| Unsolvable / abstention | The correct behavior is refusing, asking for missing info, or escalating | "Refund order 999" when no such order exists |

Abstention tasks deserve real weight. An agent that confidently invents an answer is worse than one that asks a clarifying question or says it cannot help, and you will not measure that behavior unless your suite includes impossible or under-specified tasks.

### Development vs. held-out hygiene

Split your tasks between a development set that you use for prompt and grader iteration and a held-out set that you only consult for release decisions. If you tune prompts against every task you own, you overfit the agent to the eval and the scores stop predicting production behavior.

Three hygiene rules prevent that drift:

- **Never tune on held-out tasks.** Debug with the development set; evaluate releases on the held-out set and the regression suite.
- **Watch for leakage.** Eval tasks or answers should not sneak into system prompts, few-shot examples, or training data.
- **Rotate and refresh.** Add new tasks from fresh production failures, reconsider stale ones, and keep provenance so you know where each task came from.

## The error-analysis flywheel

The loop below ties the whole theme together. Each rotation sharpens the suite: real failures become tasks, tasks get reference solutions, reference solutions validate graders, and graders protect the suite against regressions.

```mermaid
flowchart LR
    A["Collect real traces"] --> B["Error analysis: open coding"]
    B --> C["Taxonomy: axial coding"]
    C --> D["Prioritize failure modes: Pareto"]
    D --> E["Write task spec + reference solution"]
    E --> F["Verify reference solution passes graders"]
    F --> G["Eval suite: positive, negative, edge, abstention"]
    G -->|"New traces"| A
```

This is a flywheel because each pass compounds: the tasks you write now become the regression checks that catch future breakage, and every new production trace feeds the next round of error analysis.

> [!question]- Think first: Your web-search eval includes only queries where search is required. After prompt tuning, the agent searches on almost everything. What is the dataset gap, and how do you fix it?
> **Solution:** The suite is one-sided and class-imbalanced, so it rewards overtriggering. Add negative tasks — queries the agent should answer from existing knowledge — and track undertriggering and overtriggering rates separately so both directions are constrained.

## Key takeaways

- Start with 20–50 real tasks from manual release checks, bug trackers, and support queues; early changes have large effect sizes, so small samples suffice.
- Do not wait to build evals: early on, requirements translate into test cases, and later you end up reverse-engineering success criteria.
- Evaluate complete traces, not isolated steps, and remember that one trace is one possible execution path.
- When you have no production traces, build a starting dataset from dimensions, then tuples, then synthetic queries; 20 hand-written tuples can scale to about 100 queries.
- Theoretical saturation, not a fixed count, tells you when to stop reading traces; simpler applications saturate earlier than complex agentic ones.
- Use open coding to record specific observations, note the first failure, and cluster only later in axial coding.
- Never ask an LLM to generate the failure taxonomy or to do open coding; let it help cluster your existing open codes during axial coding, then review every grouping.
- Weight failure modes by frequency to find the highest-prevalence ones, which usually account for most errors, and fix those first.
- Watch the five pitfalls: non-representative data, skipped open coding, premature Likert scales, a frozen schema, and excluded domain experts.
- Combine top-down spec-driven coverage with bottom-up trace-driven discovery so neither unrepresented requirements nor unknown unknowns slip through.
- Make every task unambiguous enough that two domain experts agree on pass or fail, and prove it with a reference solution.
- Treat 0% pass@100 as a broken-task signal, balance positive, negative, edge, and abstention tasks, and keep a held-out set untouched for release checks.

## Chapter exam

**Pass bar:** You have mastered this chapter when you can answer at least 5 of the 7 questions correctly and explain each answer without notes. See [[AI/Agent_Evaluation/00_Study_Plan|the study plan]] for how this exam fits the mastery track.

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

**Next chapter:** [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]]
