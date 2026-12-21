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
---

# 2. Error analysis and dataset design

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 1 — Foundations and error analysis|Theme 1 — Foundations and error analysis]] · Prev: [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evaluations are different]] · Next: [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]]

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

Skipping error analysis is one of the most common ways teams waste time: they build elaborate graders for failure modes they imagined, not the ones occurring in production. Hamel Husain and Shreya Shankar have popularized a lightweight, manual-first loop for closing that gap — the error-analysis workflow described in the field guide and the "Who Validates the Validators?" work.

### Step 1: Build a minimal trace viewer

You need one row per trace and nothing fancier. Each row contains the task ID, expected outcome, actual outcome, a short transcript excerpt, and a free-text note on what went wrong. A spreadsheet is enough.

The point is to look at many traces fast and spot patterns, not to build a platform. If you already collect production traces, export them from your observability stack — see [[AI/Platform/06_Observability_And_Continual_Improvement|Platform Observability & Continual Improvement]] — and sample failures rather than pulling everything.

### Step 2: Open coding

On the first pass, read each trace and write a free-text note describing what went wrong. Do not invent categories yet and do not force a shared vocabulary; describe the failure in your own words.

Good open codes are specific and observable: "skipped identity verification before refund," "claimed refund without calling process_refund," "quoted policy without fetching it." Vague notes like "bad response" help nobody.

### Step 3: Axial coding

On the second pass, group the open codes into a small taxonomy of failure modes. Each category needs a crisp definition and one example trace. Merge synonyms; split categories when the underlying mechanism is different, even if the visible symptom looks similar.

Keep the taxonomy small and actionable — roughly four to seven categories for a first pass. Categories should name the mechanism (policy misapplication, ungrounded state claim) rather than just the symptom.

### Step 4: Prioritize with a frequency-weighted Pareto table

Count how often each failure mode appears, weighted by user impact. The top three failure modes typically account for the majority of errors — often over 60% — so fixing and testing those first gives the highest return on effort.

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

The first three categories account for 6 of 9 failures (67%), so the next sprint starts there: fetch and apply policy before acting, verify state before claiming success, and confirm the target order ID before mutating it. Each category becomes a set of task specifications and failure checks, not just a report.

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
- Skipping error analysis is the top way teams build evals that miss real failures.
- Use a minimal trace viewer with one row per trace, open-code failures in free text, then axial-code them into a small, crisp taxonomy.
- Weight failure modes by frequency to find the top three, which often account for more than 60% of errors, and fix those first.
- Combine top-down spec-driven coverage with bottom-up trace-driven discovery so neither unrepresented requirements nor unknown unknowns slip through.
- Make every task unambiguous enough that two domain experts agree on pass or fail, and prove it with a reference solution.
- Treat 0% pass@100 as a broken-task signal, balance positive, negative, edge, and abstention tasks, and keep a held-out set untouched for release checks.

## Chapter exam

**Pass bar:** You have mastered this chapter when you can answer at least 5 of the 7 questions correctly and explain each answer without notes. See [[AI/Agent_Evaluation/00_Study_Plan|the study plan]] for how this exam fits the mastery track.

### Question 1

Why is a 20–50 task suite often enough at the start of agent development, and why does waiting for hundreds of tasks make things harder?

> [!success]- Show solution
> **Answer:** Early agent changes have large effect sizes, so small samples detect them; the 80/20 approach gets you signal now. Waiting makes evals harder because early requirements translate naturally into test cases, while later you must reverse-engineer success criteria from a live system.
> **Why:** The goal of an early suite is a clear hill to climb, not statistical completeness. Starting small and adding tasks from real failures compounds quality faster than a delayed perfect suite.

### Question 2

Explain the difference between open coding and axial coding in error analysis.

> [!success]- Show solution
> **Answer:** Open coding is the first pass: read traces and write free-text notes describing each failure in specific, observable terms. Axial coding is the second pass: cluster those notes into a small taxonomy of crisp failure-mode categories, merging synonyms and splitting different mechanisms.
> **Why:** Open coding preserves the ground truth of what happened without premature categories; axial coding turns those notes into a shared, countable taxonomy that supports prioritization and task writing.

### Question 3

You analyze 9 failures and find: policy misapplication 2, ungrounded state claim 2, wrong target or scope 2, control-flow failure 3. Where do you focus first, and what do you build?

> [!success]- Show solution
> **Answer:** Control-flow failure first (3 of 9, 33%), then choose among the tied 2-count categories; together the top categories cover most failures. Build task specs and checks for those modes (for example, loop detection and progress checks) before adding coverage for rarer modes.
> **Why:** Frequency-weighted prioritization concentrates effort on the failure modes with the highest return. You still cover the tail with lighter checks, but the dominant modes get reference solutions and dedicated tasks first.

### Question 4

A Terminal-Bench audit found agents failing because a task did not state the script filepath that the tests expected. What class of bug is this, and how do a spec audit and reference solution prevent it?

> [!success]- Show solution
> **Answer:** It is an ambiguity bug where graders check something the task description never states. A spec audit diffs every grader check against the description, and the reference solution proves a correctly followed spec passes.
> **Why:** Agents should never fail through no fault of their own. Every path, command, input, and output the grader checks must appear in the task, and the reference solution validates the task and grader together.

### Question 5

An engineer says a new model is incapable because it scores 0% pass@100 on a task. What do you check before agreeing?

> [!success]- Show solution
> **Answer:** Check the reference solution, audit the task spec against grader expectations, and inspect the environment and harness for constraints. A perfect zero over 100 trials most often signals a broken task or grader.
> **Why:** Frontier models may fail occasionally, but never succeeding in 100 attempts is an unusually strong signal of an unfair or broken task. Double-checking tasks and graders avoids drawing false conclusions about model capability.

### Question 6

You build a search-behavior eval using only queries that require web search. After prompt tuning, the agent searches on every query. What went wrong, and how do you fix the dataset?

> [!success]- Show solution
> **Answer:** The dataset is class-imbalanced, so the suite rewards overtriggering. Add negative tasks where the agent should answer from existing knowledge, and measure overtriggering and undertriggering separately.
> **Why:** One-sided evals create one-sided optimization. Testing both where a behavior should and should not trigger constrains the agent in both directions, as the web-search evaluation experience shows.

### Question 7

A prompt engineer achieves 100% on the development suite by adding rules targeted at specific task IDs, but the held-out score stays flat. What happened, and which hygiene rules prevent it?

> [!success]- Show solution
> **Answer:** The prompt overfit to the development tasks. Prevent it by keeping a held-out set untouched for release checks, checking for leakage of eval tasks into prompts or examples, and rotating tasks with fresh production failures to keep provenance clear.
> **Why:** A dev set you tune against stops predicting production behavior. Development/holdout separation and rotation keep scores honest and keep the suite reusable across releases.

**Next chapter:** [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]]
