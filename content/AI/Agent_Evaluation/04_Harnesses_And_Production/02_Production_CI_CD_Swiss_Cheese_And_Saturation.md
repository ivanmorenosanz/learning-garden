---
tags: [ai, agent-evaluation, evals, ci-cd, monitoring, swiss-cheese, saturation, learning]
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://docs.github.com/en/actions
---

# 2. Production CI/CD, the Swiss Cheese model, and saturation

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 4 — Harnesses, production operations, and safety|Harnesses, production operations, and safety]] · Prev: [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Evaluation harness architecture and frameworks]] · Next: [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]]

**In one sentence:** No single evaluation layer catches every agent failure, so you combine automated evals, production monitoring, A/B tests, user feedback, transcript review, and human studies, gate changes in tiered CI/CD, and refresh suites as they saturate.

**If you remember only one thing:** automated evals are the fast pre-launch shield, production telemetry is the post-launch ground truth, and every production incident should become a regression task before its fix ships.

> [!info] New to the Swiss Cheese model?
> Think of a sliced block of Swiss cheese: each safety layer is a slice with holes, and a hazard only reaches the user if it happens to line up through a hole in every slice. Adding a layer does not make any single slice perfect; it makes the chance that holes align much smaller.

## The Swiss Cheese Model of Agent Quality

Automated evaluations run programmatically against an agent without real users. They are fast, reproducible, have no user impact, and can run on every commit, but they require upfront investment, ongoing maintenance, and can create false confidence if they do not match real usage patterns.

Like the Swiss Cheese Model from safety engineering, no single evaluation layer catches every issue. Each of the six methods below has different strengths, blind spots, and lifecycle timing. Failures that slip through one layer are caught by another.

| Layer | What it does | Pros | Cons | Lifecycle stage | What slips through |
|---|---|---|---|---|---|
| Automated evals | Run tests programmatically without real users | Faster iteration, fully reproducible, no user impact, runs on every commit, tests many scenarios without deploying | Upfront investment, ongoing maintenance as product and model evolve, false confidence if tasks miss real usage patterns | Pre-launch and CI/CD, on every agent change and model upgrade | Unseen real-world inputs, production-only failures, ambiguous or broken task specs, grader bugs |
| Production monitoring | Track metrics and errors in live systems | Reveals real user behavior at scale, catches issues synthetic evals miss, provides ground truth on actual performance | Reactive so problems reach users first, noisy signals, instrumentation investment, lacks outcome ground truth | Post-launch, continuously | Issues users encounter before signals fire, unknown failure modes, cases without outcome labels |
| A/B testing | Compare variants with real user traffic | Measures actual user outcomes such as retention and task completion, controls for confounds, scales systematically | Slow, days or weeks to reach significance, needs sufficient traffic, tests only deployed changes, weak on why metrics moved unless transcripts are reviewed | After significant changes when traffic is sufficient | Regressions too small or too risky to test live, long-term effects, changes never deployed |
| User feedback | Collect explicit signals like thumbs-down or bug reports | Surfaces unanticipated problems, includes real examples, often correlates with product goals | Sparse and self-selected, skews toward severe issues, users rarely explain why, not automated, negative user impact if relied on alone | Ongoing post-launch | Silent failures nobody reports, moderate frustration, issues users do not recognize or bother to report |
| Manual transcript review | Humans read agent conversations | Builds intuition for failure modes, catches subtle quality issues automated checks miss, calibrates what good looks like | Time-intensive, does not scale, inconsistent coverage, reviewer fatigue, qualitative rather than quantitative | Ongoing, sample transcripts weekly and dig deeper as needed | Patterns in unsampled slices, rare failures, slow feedback when coverage is thin |
| Systematic human studies | Structured grading of outputs by trained raters | Gold-standard quality judgments, handles subjective or ambiguous tasks, calibrates model-based graders | Expensive and slow, hard to run frequently, inter-rater disagreement needs reconciliation, complex domains need expert raters | Periodic calibration and high-stakes subjective evaluation | Drift between studies, issues emerging between snapshots, coverage too narrow for every change |

These methods map to different stages. Automated evals are the first line of defense pre-launch and in CI/CD, while production monitoring detects distribution drift and unanticipated real-world failures after launch.

A/B testing validates significant changes once traffic is sufficient. User feedback and transcript review are ongoing practices that fill gaps. Reserve systematic human studies for calibrating LLM graders or evaluating subjective outputs where human consensus is the reference standard.

> [!question]- Think first: Your automated suite reports a 95% pass rate and no user has filed a complaint this week. Why can you not skip production monitoring and transcript review?
> **Solution:** Automated evals only cover known tasks, and complaint silence is not evidence of quality. Production monitoring reveals real usage patterns and distribution drift that synthetic tasks miss; transcript review catches subtle quality issues and grader bugs; user feedback surfaces unanticipated problems; A/B tests measure actual user outcomes. Why it matters: each layer has different holes, so confidence comes from combining layers rather than trusting one high score.

## Production CI/CD gating tiers

An eval suite is valuable only if it gates changes at the right cost and latency. Structure continuous integration into three tiers so every pull request gets fast feedback, while deeper suites run where they can afford more trials and stronger judges.

| Tier | Trigger | Target runtime | Suite content | Failure action |
|---|---|---|---|---|
| Tier 1 | Every pull request touching prompts, tools, harness, or model config | Under 5 minutes, low cost | Fast deterministic graders, smoke regression suite, cost and latency budget checks, parity assertions | Block merge on any regression, budget breach, or parity failure |
| Tier 2 | Nightly schedule and release-candidate build | 30–60 minutes | Full regression suite with `pass^k`, capability suite with `pass@k`, calibrated LLM judges, partial-credit rubrics | Block release on regression below baseline or judge-calibration drift |
| Tier 3 | Model upgrade or prompt-architecture change | Longer, budgeted separately | Head-to-head paired evaluation with Wilson confidence intervals, paired bootstrap, cost-per-resolved-task Pareto comparison | Choose candidate only if quality gain outweighs cost and latency trade-offs |

### Tier 1: pull request merge gate

Keep Tier 1 cheap and deterministic. Run deterministic outcome checks and a small smoke regression suite where the agent must still pass the tasks it reliably handled before. Add a parity assertion that fails if the system prompt hash, tool schema hash, or compaction configuration differs from the production reference unless the PR intentionally updates it.

Add cost and latency budgets to the gate. Compute expected tokens, tool calls, and estimated cost per task from the smoke suite, and fail the PR when cost per resolved task or p95 latency crosses a configured ceiling. A speed or cost regression disguised as a prompt improvement should not merge silently.

### Tier 2: nightly and release-candidate suite

Run the full regression suite with multiple trials per task so `pass^k` measures reliability, and run the capability suite with `pass@k` to measure whether the agent can solve hard tasks at least once. Use calibrated LLM judges where code graders cannot capture nuance, isolate dimensions with separate judge calls, and allow the judge to return unknown when evidence is insufficient.

Track infrastructure errors and grader errors separately from agent failures. A suite that drops to 70% because sandboxes failed to start is a broken harness, not a worse agent. Publish per-task pass rates, confidence intervals, cost per task, and transcript links with the nightly report.

### Tier 3: model or prompt-architecture upgrades

Model upgrades need a head-to-head paired comparison. Run the same tasks, dataset version, trials, and graders against the current baseline and the candidate. Pair results by task and trial, then compute uncertainty:

- Use Wilson confidence intervals for binary pass rates on the task set instead of naive normal approximations, especially with small suites or high pass rates.
- Use paired bootstrap resampling when comparing two candidates on the same tasks, because task difficulty creeps and resampling paired differences is tighter than comparing independent intervals.
- Compare cost per resolved task on a Pareto frontier alongside quality and latency, rather than declaring a winner from a single pass-rate delta.

### GitHub Actions PR regression gate

```yaml
name: agent-eval-pr-gate

on:
  pull_request:
    paths:
      - "agent/**"
      - "prompts/**"
      - "tools/**"
      - "evals/**"

permissions:
  contents: read

jobs:
  eval-gate:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: pip install -r requirements-eval.txt
      - name: Run smoke regression suite
        env:
          MODEL_API_KEY: ${{ secrets.MODEL_API_KEY }}
        run: |
          python -m evals.run \
            --suite evals/suites/smoke_regression.yaml \
            --trials 1 \
            --max-concurrency 8 \
            --manifest-out runs/pr-${{ github.sha }}/manifest.json \
            --report-out runs/pr-${{ github.sha }}/report.json
      - name: Upload transcripts and report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: eval-evidence-pr-${{ github.sha }}
          path: runs/pr-${{ github.sha }}/
          retention-days: 30
      - name: Enforce regression and budget thresholds
        run: |
          python -m evals.gate \
            --report runs/pr-${{ github.sha }}/report.json \
            --baseline evals/baselines/main.json \
            --max-regression 0.02 \
            --min-pass-rate 0.95 \
            --max-cost-usd 5.0 \
            --max-p95-latency-s 45
```

The artifact upload runs even when the suite fails, so reviewers can inspect transcripts and grader output. The final threshold step is the blocking gate; it compares the current report with the baseline on main and enforces pass rate, regression, cost, and latency limits.

## Post-launch validation and the production-to-eval flywheel

Pre-launch evals cannot anticipate every interaction users invent. Post-launch validation narrows the blast radius of changes and feeds real failures back into the eval suite.

### Shadow deployments

In a shadow deployment, you mirror live traffic to the candidate agent while discarding or dry-running its side effects. The candidate sees the same prompts and tool results as production, may be given read-only or simulated write tools, and never affects user-visible outcomes.

Shadow deployments have zero user blast radius and are well suited for evaluating a new model, prompt, or routing policy on real traffic distribution before a canary. Compare candidate and production outputs with offline judges, inspect tool-call differences, and watch latency, token usage, and cost. If the candidate invokes a write tool, route it to a dry-run backend that records the intended action without executing it.

### Canary rollouts

A canary rollout sends a small slice of real users to the candidate and raises traffic only after guardrails hold. A typical ramp is 1% to 5% to 25% to 100%, with pre-registered automatic rollback criteria:

- Guardrail or safety alert spikes above the baseline threshold.
- Tool error rate, timeout rate, or agent-loop termination rate increases.
- Task completion or user satisfaction drops.
- Latency or cost per session exceeds the approved budget.
- Refusal or escalation rate shifts unexpectedly.

Hold each step long enough to collect statistically meaningful traffic, and roll back automatically when a trigger fires rather than waiting for a human to notice.

### Online judge sampling on production traces

Sample a small percentage of live traces, layered by feature and task type, for online LLM judging. Scrub personally identifiable information, secrets, and sensitive customer fields before sending traces to a judge, or run the judge inside your own infrastructure. Grade dimensions with structured rubrics and isolated judge calls, and alert on judge-score drift against a human-calibrated baseline.

Treat online judge scores as monitoring signals, not as definitive truth. Periodically review sampled traces manually to recalibrate the judge, and never route raw customer data to a third-party judge without an approved data-processing path.

### The production-to-eval flywheel

The highest-signal eval tasks come from production. When an incident or a sampled trace exposes a failure, convert it into a regression task before the fix ships:

1. Capture the production trace, inputs, tool outputs, and environment state, then minimize them into a reproducible task.
2. Write an unambiguous task specification and an outcome or transcript grader that fails on the current agent and passes with a reference solution.
3. Add the task to the regression suite through a pull request, verify it fails before the fix, and run it in the merge gate.
4. Fix the agent, prompt, or harness, confirm the task passes, and deploy behind shadow or canary validation.
5. Keep the task in the regression suite so the failure cannot return silently.

This loop depends on reliable tracing and telemetry. See [[AI/Platform/06_Observability_And_Continual_Improvement|Platform Observability & Continual Improvement]] for instrumentation, trace storage, and alerting practices.

> [!question]- Think first: You want to validate a new refund-policy prompt on live traffic without risking unauthorized refunds. Which post-launch method fits, and what tool configuration makes it safe?
> **Solution:** Use a shadow deployment first with side-effect-free dry-run versions of write tools that record intended actions without executing them. Compare candidate outputs, tool calls, guardrail metrics, latency, and cost against production using offline judges; only after shadow results clear guardrails should you canary with approval gates. Why it matters: shadow deployment gives real traffic distribution with zero user blast radius, while canary exposes real side effects and therefore needs stricter rollback and approval controls.

## Eval saturation and maintenance

An evaluation suite is a living artifact. Over time, capability evals saturate: the agent passes all solvable tasks and the suite stops providing signal for improvement.

### What saturation looks like

SWE-bench Verified scores climbed from roughly 30–40% to over 80% in a year, approaching saturation for frontier models. At 100%, an eval still tracks regressions but cannot distinguish further capability improvements. As only the hardest tasks remain, large real capability gains show up as small score increases, which makes results deceptive.

The Qodo case study illustrates the trap. The team was initially unimpressed by Opus 4.5 because their one-shot coding evals did not capture gains on longer, more complex tasks. They built a multi-step agentic eval framework, which gave a much clearer picture of progress. The eval design, not the model, was hiding the improvement.

Detect saturation by watching these signals:

- Capability suite pass rates above roughly 95%, or every task passing all trials.
- No separation in scores between meaningfully different candidate models or harnesses.
- A new capability release produces tiny score deltas while production transcripts show obvious new behavior.
- Variance between trials collapses because every task succeeds deterministically.
- A growing share of tasks is trivial for the agent while hard failures concentrate in a few unreviewed tasks.

### How to refresh a saturated suite

When a capability suite saturates, graduate its solved tasks into the regression suite so they keep protecting reliability, and create a new capability suite aimed at harder behavior. Expand horizontal coverage with multi-step and long-horizon tasks, broaden environments and tool interactions, and add failures drawn from production transcripts.

Audit transcripts regularly and verify each failure is fair: the agent's mistake is clear and the grader is not penalizing valid alternate solutions. Check that graders resist bypasses and hacks, that tasks have reference solutions, and that LLM judges remain calibrated against human labels. Retire tasks that are ambiguous, broken, or no longer relevant, and record suite version changes in the run manifest.

Above all, never take eval scores at face value until someone digs into the details and reads transcripts. If grading is unfair, tasks are ambiguous, valid solutions are penalized, or the harness constrains the model, the eval must be revised.

> [!question]- Think first: Your capability suite has passed at 98% for three releases, and a new model improves production task completion by 10% but grows the suite score from 98% to 98.5%. What should you do?
> **Solution:** Treat the suite as saturated. Graduate solved tasks into the regression suite, add harder multi-step and long-horizon capability tasks drawn from production traces, and compare the new and old models head to head on the refreshed suite with paired analysis and cost-per-resolved-task metrics. Also read transcripts from production and the suite to verify where the 10% gain comes from. Why it matters: a saturated suite cannot discriminate real improvements and can cause teams to reject a better model.

## Organizational operating model

An eval suite needs clear ownership and broad contribution to stay useful. At Anthropic, the most effective model was a dedicated evals infrastructure team that owns core infrastructure, while domain experts and product teams contribute most eval tasks and run evaluations themselves.

The infrastructure team owns the harness, sandbox runtime, transcript viewer, judge calibration tooling, run manifests, and suite versioning. Product teams, domain experts, support engineers, and sales engineers contribute tasks. The people closest to product requirements and users define what success looks like, and they should be enabled to submit new failure cases as pull requests rather than blocked behind a single gatekeeping team.

Informal contribution pipeline:

- Any team member or domain expert can submit a failure case using a task template with inputs, environment, reference solution, and grader proposal.
- The eval owner reviews for unambiguous specification, solvability, balanced class coverage, anti-hack resistance, and grader calibration.
- Contributing teams own their tasks over time, refresh them as products evolve, and review sampled transcripts for their domain.
- CI/CD pipelines run suites automatically, and results are visible to product, research, and engineering leaders.

Practice eval-driven development: build capability evals for planned behaviors before the agent can fulfill them, then iterate until the agent performs well. When a new model drops, running the suite quickly reveals which bets paid off and where prompt or harness work is needed.

### Swiss Cheese Model and production-to-regression flywheel

```mermaid
flowchart TB
    subgraph SC["Swiss Cheese model: six independent quality layers"]
        direction LR
        L1["Automated evals<br/>pre-launch and CI/CD"]
        L2["Production monitoring<br/>live metrics and errors"]
        L3["A/B testing<br/>real traffic outcomes"]
        L4["User feedback<br/>thumbs-down and bug reports"]
        L5["Manual transcript review<br/>weekly samples"]
        L6["Systematic human studies<br/>calibrated raters"]
        H["Quality failure reaches the user"]
        L1 --> L2 --> L3 --> L4 --> L5 --> L6
        L6 -->|"holes align"| H
    end
    subgraph FW["Production-to-regression flywheel"]
        direction LR
        I["Production incident or sampled trace"] --> R["Minimal reproduction and task spec"]
        R --> G["Outcome and transcript graders"]
        G --> E["Eval suite PR and regression gate"]
        E --> F["Agent or harness fix"]
        F --> D["Deploy behind shadow or canary"]
        D --> I
    end
```

## Key takeaways

- The Swiss Cheese Model maps six quality layers: automated evals, production monitoring, A/B testing, user feedback, manual transcript review, and systematic human studies.
- Automated evals run fast and reproducibly pre-launch; production monitoring gives real-world ground truth; A/B tests validate significant changes with traffic; feedback and transcript review fill ongoing gaps; human studies calibrate subjective or ambiguous grading.
- Gate changes in tiers: cheap deterministic PR checks and budgets under five minutes, nightly and release-candidate suites with `pass^k` and `pass@k`, and paired model-upgrade evaluation with confidence intervals and cost Pareto analysis.
- Shadow deployments validate changes on live traffic with zero user blast radius; canaries ramp traffic gradually with automatic rollback on guardrail, error, latency, or cost spikes.
- Sample PII-scrubbed production traces for online LLM judging, and turn every production incident into a regression task before its fix ships.
- Saturation looks like near-100% pass rates and poor model discrimination; SWE-bench Verified's climb to over 80% and Qodo's agentic eval rebuild show why eval design must evolve.
- Refresh saturated suites by graduating solved tasks to regression, adding harder multi-step tasks, auditing transcripts, and verifying graders resist bypasses.
- A dedicated evals infrastructure team plus open task contribution from product, support, and domain experts keeps suites healthy long term.

## Chapter exam

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/Agent_Evaluation/00_Study_Plan|the study plan]].

### 1. A subtle quality regression after a prompt change is never caught by automated evals because none of the tasks cover it, and no monitor metric is erroring. Which Swiss Cheese layers could catch it, and how?

> [!success]- Show solution
> **Answer:** User feedback may surface complaints; manual transcript review catches subtle quality issues and reveals the failure mode; systematic human studies can confirm whether output quality changed; A/B testing can detect lower real user outcomes relative to control. Production monitoring alone may not catch it if no error metric changes.
> **Why:** Different layers have different holes, and subtle behavioral regressions often bypass automated checks that cover only known tasks, so ongoing human review and user-facing outcome measurement are essential.

### 2. Design the three CI/CD gating tiers for an agent that handles customer refunds. State the suite content and blocking condition for each tier.

> [!success]- Show solution
> **Answer:** Tier 1 PR gate under five minutes: deterministic outcome tests, smoke regression tasks, parity assertions, cost and latency budgets; block merge on any failed smoke task, budget breach, or parity drift. Tier 2 nightly and release candidate: full regression suite with `pass^k`, capability suite with `pass@k`, calibrated LLM judges; block release on regression below baseline or judge drift. Tier 3 model or prompt-architecture upgrade: paired head-to-head evaluation with Wilson intervals and paired bootstrap, plus cost-per-resolved-task Pareto comparison; ship only when quality justifies cost and latency.
> **Why:** Matching suite depth to change risk keeps PR feedback fast while protecting releases and major upgrades from silent regressions.

### 3. You are deciding between shadow deployment and a 1% canary for a new model that calls email tools. Which do you choose first, and what changes before you move to the next stage?

> [!success]- Show solution
> **Answer:** Start with shadow deployment, routing email tool calls to a dry-run backend so no messages are sent, and compare candidate and baseline outputs, tool calls, latency, cost, and guardrail signals. Only after shadow results are clean should you move to a canary with approval gates and pre-registered rollback triggers on email errors, refusal shifts, latency, and cost.
> **Why:** Shadow testing gives realistic traffic distribution with zero user blast radius, while canaries exercise real side effects and require stronger guardrails and rollback criteria.

### 4. A production incident involved the agent ignoring a confirmation prompt and issuing a refund without approval. List the steps to close the production-to-eval flywheel before the fix ships.

> [!success]- Show solution
> **Answer:** Capture and minimize the production trace into a deterministic task, write graders that check no unapproved refund state change occurred and that the approval gate was enforced, verify the task fails on the current agent and passes with a reference solution, add it as a regression task in a PR, fix the agent or harness, confirm the task passes in the gate, deploy behind shadow or canary, and keep the task in the regression suite.
> **Why:** Turning every incident into a regression task prevents the same failure from returning and grounds the suite in real production risk.

### 5. A capability suite passes at 97% across all trials and shows nearly identical scores for two new model candidates. What is your diagnosis and refresh plan?

> [!success]- Show solution
> **Answer:** The suite is saturated and lacks discriminating power. Move solved tasks into the regression suite, add harder multi-step and long-horizon capability tasks sourced from production traces, read transcripts to find failures the suite misses, and rerun candidates head to head with paired analysis and cost-per-resolved-task Pareto comparison.
> **Why:** Like Qodo's experience with one-shot coding evals missing long-horizon gains, a saturated or overly narrow suite can make real capability improvements look negligible.

### 6. A teammate proposes choosing a new model because its pass rate increased from 72% to 76% on 40 tasks. What statistical and cost checks do you require before approving?

> [!success]- Show solution
> **Answer:** Re-run both models on the same tasks and trials, compute paired per-task differences and paired bootstrap confidence intervals, report Wilson confidence intervals for each pass rate with the sample size, and compare cost per resolved task as well as latency and failure rates. Approve only if the quality improvement is consistent beyond uncertainty and the cost-quality trade-off is acceptable on the Pareto frontier.
> **Why:** Unpaired aggregate percentages on small task sets can reflect task variance or noise, and ignoring cost per resolved task can approve a more expensive model that adds no practical value.

### 7. Product managers and support engineers keep discovering new agent failure cases but are told only the eval team can add tasks. Why does this bottleneck hurt quality, and what operating model should replace it?

> [!success]- Show solution
> **Answer:** The bottleneck keeps the suite disconnected from real user requirements and slows the flywheel. Replace it with a dedicated evals infrastructure team owning the harness, sandboxing, and tooling, while product, support, and domain experts submit failure cases as pull requests with a task template, reference solution, and grader proposal; the eval owner reviews for quality and calibration, and contributing teams maintain their domain tasks.
> **Why:** People closest to product requirements and users define success best, and open contribution turns every real failure into durable regression coverage.

**Next chapter:** [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]]
