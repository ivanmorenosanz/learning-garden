---
tags: [ai, agent-evaluation, evals, ci-cd, monitoring, swiss-cheese, saturation, learning]
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://docs.github.com/en/actions
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 9"
---

# 2. Production CI/CD, the Swiss Cheese model, and saturation

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Evaluation harness architecture and frameworks]] · Next: [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]]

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

## Production CI and CD for LLM agents

Continuous integration and continuous deployment answer different questions. CI tests against failure modes you have already identified, while CD watches live traffic for failure modes you have not imagined yet. You need both because model providers, user behavior, and production data change without warning.

| Role | What it does | What runs | When | Example |
|---|---|---|---|---|
| **CI: unit tests for known unknowns** | Guards against regressions on already-identified failure modes | Golden dataset inputs with automated and LLM-judge evaluators, all required to pass a deploy gate | Before every prompt edit, model swap, or tool change | After a prompt edit, CI confirms the "Location Ambiguity" bug fixed last month has not returned |
| **CD: online monitoring for unknown unknowns** | Tracks live traffic behavior and surfaces new failure modes | Sampled production traces evaluated asynchronously after completion, plus alerts and dashboards | Continuously after deployment | A new neighborhood-targeting feature makes the model confuse "West Berkeley" with "Berkeley West"; monitoring catches the spike early |

Run your golden-dataset checks and LLM-judge evaluations in parallel on each proposed change, and require both to pass the deploy gate. Production monitors then feed newly discovered failures back into the golden set, closing the continuous improvement flywheel.

### Golden dataset sizing and the data leakage trap

A **golden dataset** is a hand-curated set of inputs with reference outputs, built through human review and collaborative evaluation. It is not a random sample of production traffic; it is a purpose-built stress test for behaviors you want to preserve.

A well-constructed golden dataset includes examples that cover core features, representative instances of critical past failures, challenging edge cases from error analysis, and cases that exercise different components and paths such as specific tool calls, RAG scenarios, and prompt branches.

Start with **20–50 examples** and grow to **100–200** as your suite matures. Add examples only when you confirm a new failure mode; bloated suites are expensive, slow to debug, and hide which examples protect which behaviors. Every example should represent a specific behavior to preserve.

A CI pass rate is a smoke test, not proof of production quality. A failure means something is definitely wrong, while a pass means nothing known is broken. Do not confuse the two when reporting readiness.

**Data leakage is the most common way teams unknowingly invalidate CI.** Golden examples accidentally copied into agent few-shot prompts or judge prompts make performance on those cases prove nothing. Keep the golden set in a separate file or repository, audit it regularly, and automate a check that diffs golden inputs against prompt content on every commit.

### Model-upgrade regressions and revisiting prompts

Making an agent work once is hard; keeping it working is a different problem because providers push model updates without warning. A 2023 Stanford and Berkeley study ran the same math tasks against the GPT-4 API in March and June and found prime-number identification accuracy fell from **84% to 51%** after an unannounced provider update. Teams discovered the shift only when users complained.

The Voiceflow case shows how a supposedly harmless model upgrade can break a working agent. In late 2023, a customer's intent classifier for billing versus shipping routing was moved to a newer GPT-3.5 model expecting a drop-in improvement. Accuracy on the customer's own dataset **dropped by about 10 percentage points on the exact same prompt**. The fix required rewording "descriptions and intents" to "descriptions and actions," adding one worked example at the top, and leading with a sentence that the task is important. Without a regression test against customer data, the degraded agent would have shipped.

In **October 2024**, an unannounced `gpt-4o` alias swap silently broke function calling: tool responses came back as plain text instead of structured calls. Teams pinned to an exact snapshot were unaffected, while alias users diagnosed the problem from customer complaints. Treat a model upgrade as a code change that must pass CI, and pin exact model snapshots in both the agent and any LLM-as-judge evaluators.

New models also let you simplify prompts. Old prompts accumulate prescriptive workarounds for limitations that newer models handle by default. Revisit your prompts on every upgrade:

1. Run existing prompts through CI to see what breaks and what passes.
2. For passing prompts, remove the most prescriptive instructions and rerun; keep the simpler version if quality holds or improves.
3. For failing prompts, determine whether the failure is a genuine regression or a formatting change the evaluator is sensitive to.
4. Rerun error analysis on a sample of new-model outputs, because new models introduce new failure modes too.

Removing legacy instructions can make prompts cheaper, faster, and sometimes more accurate because the model applies its own judgment. Set a **model version lifecycle policy** with a maximum version age, such as six months after a newer version exists, and upgrade through this CI-gated process. If CI metrics shift with no change on your side, suspect API behavioral drift and rerun the golden set against the pinned version to confirm.

### Guardrails vs evals: two different architectural layers

Evaluators mostly run asynchronously after the fact. **Guardrails** run synchronously during execution, in the critical path before the output reaches the user. That architectural difference dictates their implementation, latency budget, and failure modes.

| Dimension | Guardrails | Evals |
|---|---|---|
| Execution position | Synchronous, in the critical path before output reaches the user | Asynchronous, offline or on sampled production traffic after the request completes |
| Purpose | Prevent harmful, unsafe, or malformed output immediately | Diagnose quality, track known failure modes, and inform improvements |
| Latency budget | Strict, typically milliseconds | Relaxed; seconds or minutes are acceptable |
| False-positive tolerance | Low, with a target of `<1%` on valid outputs; frequent false trips look like broken functionality | Tolerable when calibrated, because results feed analysis rather than block users |
| Implementation | Deterministic fast checks and lightweight classifiers: regex, JSON schema validation, blocklists, length checks, parsers such as `sqlparse` or `ast.parse` | Code-based evaluators plus calibrated LLM-as-judge calls |
| When a check fires | Reject output and return a safe fallback, retry the LLM call, or fall back to a simpler model or logic path | Log, alert, route to a human review queue, and update the golden dataset |

Guardrails must be fast and have a very low false-positive rate, which **rules out slow LLM-as-judge calls for most guardrails** because two or three seconds per output adds latency users feel. Guardrails cover two layers: inter-step checks on tool arguments and intermediate context, and output checks on the final response. Set nonnegotiable thresholds for safety and correctness first, then tune quality preferences such as tone or conciseness. Test new guardrails against a sample of passing production traces and keep the false-positive rate below 1% before deploying.

> [!question]- Think first: Your team wants to add an LLM-as-judge call that blocks every support reply until it passes, and another judge that scores 1% of replies for tone quality. Which is a guardrail, which is an eval, and what will go wrong with the first design?
> **Solution:** The blocking judge is presented as a guardrail but violates guardrail requirements: it sits synchronously in the critical path, adds seconds of latency per reply, and will have a false-positive rate well above the `<1%` target, blocking valid outputs. Replace it with deterministic fast checks such as schema and regex validation, and move the LLM judge to asynchronous sampled evaluation on 1–5% of traffic. Why it matters: guardrails protect users in real time and must be millisecond-fast with very low false positives; evals diagnose quality after the fact and can afford slower judges.

### Judge drift and its three mandatory defenses

An LLM judge is validated against human labels when you build it, producing true-positive and true-negative rates. Those numbers do not stay constant. **Judge drift** is the silent degradation of judge accuracy over time, driven by two forces: provider updates to the judge's underlying model, and **criteria drift** as your team's understanding of "correct" changes with more production data.

Using an alias such as `gpt-4o` instead of a pinned snapshot lets judge scores change overnight with no change on your side. Even pinned versions can shift through undocumented backend configuration changes. Without revalidation, judge accuracy degrades unnoticed and your monitoring quietly stops measuring what you think it measures.

Apply three mandatory defenses:

1. **Pin exact judge model IDs in CI and production.** Use snapshots such as `claude-3-opus-20240229` or `gpt-4o-2024-05-13`, never floating aliases such as `gpt-4o` or `claude-3-opus-latest`.
2. **Revalidate every few weeks on fresh human labels.** Sample recent production traces, collect human labels, and recompute judge true-positive and true-negative rates. If either drops below threshold, revise the judge prompt or few-shot examples and validate the new version before redeploying.
3. **Revalidate after any model or prompt swap.** Changing the judge's LLM or its rubric means rerunning the full validation process, not simply redeploying.

For judge construction, calibration, and TPR/TNR estimation, see [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|LLM-as-judge and human calibration]].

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
- CI is unit tests for known unknowns and guards identified failure modes before deployment; CD is online monitoring for unknown unknowns and samples live traffic to surface unanticipated failures.
- Golden datasets start at 20–50 examples and mature to 100–200; they are purpose-built regression tests, not random samples, and data leakage into agent or judge prompts is the most common way teams unknowingly invalidate CI.
- Gate changes in tiers: cheap deterministic PR checks and budgets under five minutes, nightly and release-candidate suites with `pass^k` and `pass@k`, and paired model-upgrade evaluation with confidence intervals and cost Pareto analysis.
- Treat model upgrades as code changes that pass CI: pin exact model snapshots for both agents and judges, prune legacy prompt workarounds when models improve, rerun error analysis on new-model outputs, and enforce a model version lifecycle policy.
- Guardrails are synchronous, millisecond-fast checks in the critical path with a false-positive rate below 1%; evals are asynchronous, offline or sampled monitoring for quality diagnosis. Never put a slow LLM judge in the guardrail path.
- Judge drift comes from silent provider updates and criteria drift; defend against it by pinning exact judge model IDs, revalidating every few weeks on fresh human labels, and revalidating after any model or prompt swap.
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

### 2. A new neighborhood-targeting feature introduces a failure mode nobody anticipated during development. Explain the CI and CD roles for this case, and state the recommended golden dataset size from first suite to maturity.

> [!success]- Show solution
> **Answer:** CI covers known unknowns: it runs the golden dataset and evaluators before deployment to confirm previously fixed failure modes such as location ambiguity have not returned. CD covers unknown unknowns: online monitoring evaluates sampled production traces asynchronously and alerts when a new failure pattern such as confusing "West Berkeley" with "Berkeley West" appears. Golden datasets start at 20–50 hand-curated examples and mature to 100–200, adding examples only for confirmed failure modes.
> **Why:** CI catches what you already know is risky, CD catches what you have not yet imagined, and a purpose-built golden set keeps regression coverage sharp without bloating CI runtime.

### 3. A team adds 12 evaluation cases copied directly from the prompt's few-shot examples so that CI passes. What is this failure, and what automation prevents it?

> [!success]- Show solution
> **Answer:** This is data leakage: golden examples copied into the agent or judge prompt make performance on those cases prove nothing. Keep the golden set in a separate file or repository, audit it regularly, and automate a check that diffs golden inputs against prompt content on every commit. Few-shot examples must be curated separately and kept disjoint from CI and eval sets.
> **Why:** Data leakage is the most common way teams unknowingly invalidate CI, because the evaluation stops measuring generalization and starts measuring prompt memorization.

### 4. A customer intent classifier loses about 10 percentage points on the exact same prompt after a model upgrade, and a later floating `gpt-4o` alias swap breaks function calling. What caused each, and what model-version lifecycle policy prevents recurrence?

> [!success]- Show solution
> **Answer:** The intent classifier is the Voiceflow case: the newer GPT-3.5 model behaved differently on the same prompt, fixed by rewording "descriptions and intents" to "descriptions and actions," adding one worked example, and leading with an importance sentence, all caught by a customer-data regression test. The alias swap silently changed function-call behavior because floating aliases can update without notice. Prevent recurrence by pinning exact model snapshots for agents and judges, treating every model upgrade as a code change gated by CI, pruning legacy prompt workarounds when models improve, rerunning error analysis on new-model outputs, and enforcing a maximum model version age.
> **Why:** Provider updates change behavior without warning; pinned snapshots and CI-gated upgrades convert an invisible production risk into a testable release decision.

### 5. You need both a safeguard that blocks PII in real time and a monitor that tracks tone quality across production traffic. Which is a guardrail, which is an eval, and what latency and false-positive requirements apply?

> [!success]- Show solution
> **Answer:** PII blocking is a guardrail: it runs synchronously in the critical path before the user sees output, must execute in milliseconds, and must keep a false-positive rate below 1% so valid outputs are not blocked. Use deterministic fast checks such as regex or schema validation, with fallback, retry, or simpler-path responses when it fires. Tone tracking is an eval: it runs asynchronously on sampled production traffic, can afford slower calibrated LLM judges, and feeds alerts and diagnosis.
> **Why:** Guardrails protect users in real time and cannot absorb the latency or false-positive behavior of slow LLM judges, while evals diagnose quality after the response without blocking users.

### 6. Your online monitoring judge uses a floating `gpt-4o` alias and has not been revalidated since launch. Explain judge drift and the three mandatory defenses.

> [!success]- Show solution
> **Answer:** Judge drift is the silent degradation of judge accuracy over time, caused by provider updates to the judge model and by criteria drift as the team's definition of "correct" changes. Defend by pinning exact judge model IDs in CI and production, revalidating every few weeks on fresh human labels by recomputing true-positive and true-negative rates and updating the judge when either drops below threshold, and revalidating after any model or prompt swap.
> **Why:** A drifted judge quietly stops measuring what you think it measures, so revalidation on fresh human labels is the only way to keep monitoring scores trustworthy.

### 7. A capability suite passes at 97% across all trials and shows nearly identical scores for two new model candidates. What is your diagnosis and refresh plan?

> [!success]- Show solution
> **Answer:** The suite is saturated and lacks discriminating power. Move solved tasks into the regression suite, add harder multi-step and long-horizon capability tasks sourced from production traces, read transcripts to find failures the suite misses, and rerun candidates head to head with paired analysis and cost-per-resolved-task Pareto comparison.
> **Why:** Like Qodo's experience with one-shot coding evals missing long-horizon gains, a saturated or overly narrow suite can make real capability improvements look negligible.

**Next chapter:** [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]]
