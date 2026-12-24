---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 9"
  - "Jimenez et al. (2023) — SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
  - "Zheng et al. (2023) — Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"
  - "Ong et al. (2024) — RouteLLM: Learning to Route LLMs with Preference Data"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "GitHub Actions documentation"
  - "Voiceflow and gpt-4o alias-swap case evidence reported in the evaluation literature"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and Human-in-the-Loop]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - ci-cd
  - monitoring
  - saturating-evals
created: 2026-12-22
updated: 2026-12-24
---

# 02 — Production CI/CD, the Swiss Cheese model, and saturation

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Evaluation harness architecture and frameworks]] · Next: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]]

> [!abstract] Abstract
> No single evaluation layer catches every agent failure, so production quality depends on defense in depth: automated evals, production monitoring, A/B testing, user feedback, manual transcript review, and systematic human studies, each with distinct blind spots [1]. This chapter formalizes this six-layer Swiss Cheese model, designs three-tier CI/CD gating with purpose-built golden datasets of 20–50 growing to 100–200 examples, and separates synchronous millisecond guardrails from asynchronous evals [1]. It then treats model upgrades as code changes, defends against judge drift through snapshot pinning and periodic recalibration on fresh human labels, and validates releases with shadow deployments and canary rollouts [1][2][3]. Finally it defines saturation symptoms and how to refresh a suite as benchmark scores approach their ceiling [1][4].

**In one sentence:** No single evaluation layer catches every agent failure, so you combine automated evals, production monitoring, A/B tests, user feedback, transcript review, and human studies, gate changes in tiered CI/CD, and refresh suites as they saturate.

**If you remember only one thing:** Automated evals are the fast pre-launch shield, production telemetry is the post-launch ground truth, and every production incident should become a regression task before its fix ships.

> [!info] New to production evaluation layers?
> Think of airline safety: pilots run checklists before takeoff (automated evals), sensors monitor engines continuously in flight (production monitoring), maintenance crews review maintenance logs and passenger reports (feedback and transcript review), and occasional deep audits catch systematic drift (human studies). No single safeguard would be enough — an engine sensor cannot detect a booking mistake, and a pre-flight checklist cannot detect wear during a long flight. Holes in each safeguard only let a failure through when they happen to line up.

```mermaid
flowchart LR
    A["Automated evals<br/>pre-launch and CI/CD"] --> B["Production monitoring<br/>post-launch continuous"]
    B --> C["A/B testing<br/>significant changes"]
    C --> D["User feedback<br/>thumbs-down and reports"]
    D --> E["Manual transcript review<br/>sampled conversations"]
    E --> F["Systematic human studies<br/>periodic calibration"]
    F -->|"findings become tasks"| A
```

*Figure 1: The six-layer Swiss Cheese quality system. A failure reaches users only when holes in every relevant layer align; the bottom arrow shows findings feeding back into regression tasks.*

## 1. The Swiss Cheese model of quality layers

Automated evaluations run programmatically without real users: fast, reproducible, and runnable on every commit, but they only cover tasks you thought of [1]. The **Swiss Cheese Model** from safety engineering says each of six layers has holes, and a failure reaches users only when holes align. The canonical harness and CI/CD toolkit lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]].

*Table 1: Six quality layers, their scope, what slips through, and lifecycle stage.*

| Layer | What it does | What slips through | Lifecycle stage |
|---|---|---|---|
| Automated evals | Run tests programmatically without real users | Unseen real inputs, production-only failures, broken task specs, grader bugs | Pre-launch and CI/CD |
| Production monitoring | Track live metrics and errors | Issues users hit before signals fire; no outcome labels | Post-launch, continuous |
| A/B testing | Compare variants on real traffic | Small or risky regressions; long-term effects | After significant changes with traffic |
| User feedback | Thumbs-down and bug reports | Silent failures nobody reports | Ongoing post-launch |
| Manual transcript review | Humans read sampled conversations | Patterns in unsampled slices; rare failures | Ongoing sampling |
| Systematic human studies | Trained raters grade outputs | Drift between studies; narrow snapshots | Periodic calibration |

> [!note] Formal definition — Layered escape probability
> Treat layer $i \in \{1,\dots,6\}$ as a filter with escape probability $h_i \in [0,1]$ on some failure class $f$, conditional on reaching it. Under the simplifying independence assumption, the probability a failure escapes all layers is
>
> $$P_{\text{escape}}(f) = \prod_{i=1}^{6} h_i(f),$$
>
> while if holes are correlated (for example automated evals and transcript review both miss the same rare slice), the bound degrades toward
>
> $$P_{\text{escape}}(f) \le \min_i h_i(f).$$
>
> - $h_i(f)$: fraction of class-$f$ failures layer $i$ misses.
> - $\prod_i h_i$: best-case multiplicative protection when layers fail independently.
> - Correlated holes: dependence across layers means adding a redundant layer buys little; each layer's blind spot must be measured separately.

The independence assumption behind the product formula is a useful upper bound, but real deployments violate it in predictable ways.

> [!warning] Technical rigor note
> The Swiss Cheese layers are **not independent** in practice: production monitoring and transcript review often sample the same centralized logs, and A/B tests share the same metrics stack as monitoring. Do not multiply hypothetical escape rates and conclude that six layers give $10^{-6}$ failure probability. Instead, audit each layer's coverage on known failure classes and deliberately route different failure types to different layers, remembering that complaint silence is not evidence of quality.

Even with correlated holes, the practical conclusion is to combine layers whose blind spots differ.

> [!question]- Think first: Your automated suite reports a 95% pass rate and no user has filed a complaint this week. Why can you not skip production monitoring and transcript review?
> **Solution:** Automated evals only cover known tasks, and complaint silence is not evidence of quality. Production monitoring reveals real usage patterns and distribution drift that synthetic tasks miss; transcript review catches subtle quality issues and grader bugs; user feedback surfaces unanticipated problems; A/B tests measure actual user outcomes. Each layer has different holes, so confidence comes from combining layers rather than trusting one high score.

## 2. Tiered CI/CD gating and golden datasets

CI tests against **known unknowns** — failure modes you have already identified — while CD monitors for **unknown unknowns** on live traffic [1]. A **golden dataset** is a hand-curated stress test, not a random sample: start with **20–50 examples**, mature to **100–200**, and add examples only when you confirm a new failure mode [1]. Keep it separate from prompts and automate a diff check against prompt content every commit; **data leakage** of golden examples into few-shot prompts is the most common way teams unknowingly invalidate CI. A CI pass rate is a smoke test: a failure means something is definitely wrong; a pass means nothing known is broken.

*Table 2: Three-tier CI/CD gating model.*

| Tier | Trigger | Runtime | Suite content | Failure action |
|---|---|---|---|---|
| Tier 1 | Every PR touching prompts, tools, harness, or model config | Under 5 minutes | Fast deterministic graders, smoke regression suite, cost/latency budgets, parity assertions | Block merge on regression, budget breach, or parity failure |
| Tier 2 | Nightly and release candidate | 30–60 minutes | Full regression with `pass^k`, capability with `pass@k`, calibrated LLM judges, partial credit | Block release on regression below baseline or judge-calibration drift |
| Tier 3 | Model upgrade or prompt-architecture change | Longer, budgeted | Head-to-head paired evaluation with Wilson CIs, paired bootstrap, cost-per-resolved-task Pareto | Choose candidate only if quality gain outweighs cost and latency trade-offs |

```mermaid
flowchart TD
    PR["Pull request: prompts, tools, harness, config"] --> T1["Tier 1: under 5 min<br/>deterministic smoke + parity + budgets"]
    T1 -->|"fail"| BLOCK["Block merge"]
    T1 -->|"pass"| NIGHT["Tier 2: nightly and release candidate<br/>pass^k + pass@k + calibrated judges"]
    NIGHT -->|"regression or judge drift"| BLOCKREL["Block release"]
    NIGHT -->|"pass"| T3["Tier 3: model upgrade or architecture change<br/>paired CIs + cost per resolved task"]
    T3 -->|"quality gain outweighs cost"| SHIP["Ship behind shadow or canary"]
    T3 -->|"no net gain"| HOLD["Hold candidate"]
```

*Figure 2: Three-tier CI/CD gate flow. Tiers trade runtime for coverage while holding cheap PR checks fast enough to run on every change.*

```yaml
# Tier 2 nightly suite excerpt (conceptual YAML)
suite: agent-regression-nightly
tasks: golden_dataset_v17.yml          # 20-50 curated, growing toward 100-200
trials_per_task: 5
metrics: [pass_at_k, pass_pow_k, cost_per_resolved_task, latency_p95]
graders:
  - deterministic_smoke: {version: 3}
  - calibrated_llm_judge: {model_snapshot: "pinned-snapshot-id", version: 12}
calibration_gate:
  revalidate_against_human_labels: true
  block_on_tpr_drop_below: 0.90
```

> [!question]- Think first: A team adds 12 evaluation cases copied directly from the prompt's few-shot examples so that CI passes. What is this failure, and what automation prevents it?
> **Solution:** This is data leakage: golden examples copied into the agent or judge prompt make performance on those cases prove nothing. Keep the golden set in a separate file or repository, audit it regularly, and automate a check that diffs golden inputs against prompt content on every commit. Few-shot examples must be curated separately and kept disjoint from CI and eval sets.

## 3. Model upgrades, guardrails, and judge drift

Model upgrades are code changes [1]. A newer model can drop 10 points on the same prompt (the Voiceflow intent-classifier case), and unannounced alias swaps (an October 2024 `gpt-4o` alias change) can silently break function calling. Pin exact model snapshots in both the agent and judge, gate upgrades through CI, prune legacy prompt workarounds when models improve, rerun error analysis on new-model outputs, and enforce a model-version lifecycle policy. Routing systems such as RouteLLM show that model selection and upgrades interact with cost and quality trade-offs, which is another reason to treat any model change as a gated experiment [4].

Guardrails run **synchronously in the critical path**; evals run **asynchronously** offline or on sampled traffic [1].

*Table 3: Guardrails versus evals across operational dimensions.*

| Dimension | Guardrails | Evals |
|---|---|---|
| Position | Synchronous, before output reaches the user | Asynchronous, offline or sampled production traffic |
| Purpose | Prevent harmful, unsafe, or malformed output immediately | Diagnose quality and inform improvements |
| Latency | Strict, milliseconds | Relaxed, seconds or minutes |
| False-positive tolerance | Low, target <1% | Tolerable when calibrated |
| Implementation | Regex, schema validation, blocklists, fast classifiers, `sqlparse`/`ast.parse` | Code evaluators plus calibrated LLM judges |
| When it fires | Reject and return fallback, retry, or simpler path | Log, alert, route to human review, update golden set |

Never put a slow LLM judge in the guardrail path. **Judge drift** is the silent degradation of judge accuracy from two forces: provider updates to the judge model and **criteria drift** as the team's definition of correct changes [1][2]. Three mandatory defenses: (1) pin exact judge model IDs, never floating aliases; (2) revalidate every few weeks on fresh human labels and recompute TPR/TNR; (3) revalidate after any model or prompt swap.

> [!note] Formal definition — Judge calibration metrics
> On a fresh manual label sample with true positives $TP$, false positives $FP$, true negatives $TN$, and false negatives $FN$:
>
> $$\mathrm{TPR} = \frac{TP}{TP + FN}, \qquad \mathrm{TNR} = \frac{TN}{TN + FP},$$
>
> where the positive class is a grader failure (or a specific failure mode).
>
> - $\mathrm{TPR}$: fraction of true failures the judge actually catches; a drop means silent false passes.
> - $\mathrm{TNR}$: fraction of true passes the judge accepts; a drop means over-flagging and wasted review.
> - Recompute both on fresh labels after any judge model, provider, or prompt change to detect drift.

With judge calibration metrics defined, apply the guardrail-versus-eval distinction to a concrete architecture decision.

> [!question]- Think first: Your team wants to add an LLM-as-judge call that blocks every support reply until it passes, and another judge that scores 1% of replies for tone quality. Which is a guardrail, which is an eval, and what will go wrong with the first design?
> **Solution:** The blocking judge is presented as a guardrail but violates guardrail requirements: it sits synchronously in the critical path, adds seconds of latency per reply, and will have a false-positive rate well above the <1% target, blocking valid outputs. Replace it with deterministic fast checks such as schema and regex validation, and move the LLM judge to asynchronous sampled evaluation on 1–5% of traffic. Guardrails must be millisecond-fast with very low false positives; evals diagnose quality after the fact.

## 4. Post-launch validation, flywheel, and saturation

**Shadow deployments** mirror live traffic to the candidate while discarding or dry-running side effects — zero user blast radius. **Canary rollouts** send 1% → 5% → 25% → 100% with pre-registered automatic rollback triggers (guardrail spikes, tool error or loop rates, task completion drops, latency/cost over budget, refusal shifts) [1]. Sample a small percentage of live traces for online LLM judging, scrubbing PII first, and treat online judge scores as monitoring signals rather than truth. The **production-to-eval flywheel** turns every incident into a regression task before the fix ships: capture and minimize the trace, write an unambiguous spec and grader that fails now and passes with a fix, add it through a PR, fix, then deploy behind shadow or canary.

```mermaid
flowchart LR
    INC["Production incident or surprising trace"] --> CAP["Capture and minimize trace"]
    CAP --> SPEC["Write unambiguous spec + grader<br/>fails now, passes after fix"]
    SPEC --> PR["Add regression task via PR"]
    PR --> FIX["Fix agent or guardrail"]
    FIX --> DEP["Deploy behind shadow or canary"]
    DEP --> MON["Monitor online signals"]
    MON -->|"new surprising trace"| INC
```

*Figure 3: The production-to-eval flywheel. Each incident strengthens the deterministic regression suite so the same failure cannot return undetected.*

```python
def should_promote_canary(metrics, thresholds) -> bool:
    """Automatic canary promotion/rollback gate at each traffic step."""
    rollback_triggers = [
        metrics.guardrail_spike_rate > thresholds.guardrail_spike_rate,
        metrics.tool_error_rate > thresholds.tool_error_rate,
        metrics.loop_rate > thresholds.loop_rate,
        metrics.task_completion < thresholds.task_completion_floor,
        metrics.latency_p95_ms > thresholds.latency_p95_ms,
        metrics.cost_per_task > thresholds.cost_per_task,
        abs(metrics.refusal_rate - thresholds.refusal_baseline) > thresholds.refusal_delta,
    ]
    return not any(rollback_triggers)
```

**Saturation** looks like capability pass rates above ~95%, every task passing all trials, little separation between meaningfully different candidates, and large production gains hiding behind tiny score deltas [1]. SWE-bench Verified's climb past 80% and the Qodo case (one-shot coding evals hid gains on longer tasks until a multi-step agentic eval was built) show why eval design must evolve [1][2]. Refresh by graduating solved tasks into the regression suite, adding harder multi-step and long-horizon tasks from production, auditing transcripts, and verifying graders resist bypasses. An infrastructure team owning the harness plus open task contribution from product, support, and domain experts keeps suites healthy.

*Table 4: Saturation signals and refresh actions.*

| Saturation symptom | What it means | Refresh action |
|---|---|---|
| Capability pass rate > ~95% | Suite no longer discriminates | Move solved tasks to regression suite |
| Every task passes all trials | Low variance hides rank order | Add harder tasks where failures exist |
| Similar scores for different candidates | Low headroom or coarse metric | Head-to-head paired eval, cost-per-resolved-task Pareto |
| Tiny score delta, large production gain | Suite misses long-horizon capability | Add multi-step tasks from production traces |
| Low score surprises in production | Grader loopholes or hidden drifts | Audit transcripts, verify grader bypass resistance |

> [!question]- Think first: You want to validate a new refund-policy prompt on live traffic without risking unauthorized refunds. Which post-launch method fits, and what tool configuration makes it safe?
> **Solution:** Use a shadow deployment first with side-effect-free dry-run versions of write tools that record intended actions without executing them. Compare candidate outputs, tool calls, guardrail metrics, latency, and cost against production using offline judges; only after shadow results clear guardrails should you canary with approval gates. Shadow gives real traffic distribution with zero user blast radius, while canary exposes real side effects and needs stricter rollback and approval controls.

## 5. Worked scenario: detecting saturation and judge drift

A capability suite sits at 97% for three releases while a new model improves production task completion by 10% and moves the suite score only from 97% to 97.5%. Diagnose saturation: move solved tasks to regression, add harder multi-step tasks, read transcripts, and compare candidates head to head with paired analysis and cost per resolved task [1]. Separately, an online monitoring judge using a floating alias and never revalidated is drifting silently — pin the snapshot, revalidate on fresh labels, and rerun validation after any model or prompt swap [1][2].

*Table 5: Worked numeric view of a saturated suite decision.*

| Candidate | Old suite pass@1 | New suite pass@1 | Cost per resolved task | Decision |
|---|---|---|---|---|
| Baseline model | 97.0% | 84.0% | $0.110 | Reference |
| Candidate A | 97.5% | 91.0% | $0.120 | Investigate cost; gain may be real |
| Candidate B | 97.4% | 86.5% | $0.085 | Prefer if quality lift holds |

The old suite could not separate the models (0.4–0.5 point spread), whereas a refreshed suite with harder multi-step tasks reveals 7-point separation and a clear cost/quality trade-off to decide with Tier 3 paired statistics.

## Key takeaways

- The Swiss Cheese Model maps six quality layers: automated evals, production monitoring, A/B testing, user feedback, manual transcript review, and systematic human studies.
- Automated evals run fast pre-launch; production monitoring gives real-world ground truth; A/B tests validate significant changes with traffic; feedback and transcript review fill gaps; human studies calibrate subjective grading.
- CI is unit tests for known unknowns; CD is online monitoring for unknown unknowns.
- Golden datasets start at 20–50 examples and mature to 100–200; they are purpose-built regression tests, and leakage into prompts is the most common way teams invalidate CI.
- Gate changes in tiers: cheap deterministic PR checks and budgets under five minutes, nightly and release-candidate suites with `pass^k` and `pass@k`, and paired model-upgrade evaluation with confidence intervals and Pareto analysis.
- Treat model upgrades as code changes that pass CI: pin exact snapshots for agents and judges, prune legacy workarounds, rerun error analysis, and enforce a version lifecycle policy.
- Guardrails are synchronous, millisecond-fast checks with false-positive rate below 1%; evals are asynchronous quality diagnosis. Never put a slow LLM judge in the guardrail path.
- Judge drift comes from silent provider updates and criteria drift; defend by pinning judge IDs, revalidating every few weeks on fresh labels, and revalidating after any model or prompt swap.
- Shadow deployments validate on live traffic with zero blast radius; canaries ramp traffic with automatic rollback on guardrail, error, latency, or cost spikes.
- Sample PII-scrubbed traces for online judging, and turn every production incident into a regression task before its fix ships.
- Saturation looks like near-100% pass rates and poor model discrimination; refresh by graduating solved tasks to regression, adding harder tasks, and auditing transcripts.

## Chapter exam

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]].

### Question 1

A subtle quality regression after a prompt change is never caught by automated evals because none of the tasks cover it, and no monitor metric is erroring. Which Swiss Cheese layers could catch it, and how?

> [!success]- Show solution
> **Answer:** User feedback may surface complaints; manual transcript review catches subtle quality issues and reveals the failure mode; systematic human studies can confirm whether output quality changed; A/B testing can detect lower real user outcomes relative to control. Production monitoring alone may not catch it if no error metric changes.
>
> **Why:** Different layers have different holes, and subtle behavioral regressions often bypass automated checks that cover only known tasks, so ongoing human review and user-facing outcome measurement are essential.

### Question 2

A new neighborhood-targeting feature introduces a failure mode nobody anticipated during development. Explain the CI and CD roles for this case, and state the recommended golden dataset size from first suite to maturity.

> [!success]- Show solution
> **Answer:** CI covers known unknowns: it runs the golden dataset and evaluators before deployment to confirm previously fixed failure modes such as location ambiguity have not returned. CD covers unknown unknowns: online monitoring evaluates sampled production traces asynchronously and alerts when a new failure pattern such as confusing "West Berkeley" with "Berkeley West" appears. Golden datasets start at 20–50 hand-curated examples and mature to 100–200, adding examples only for confirmed failure modes.
>
> **Why:** CI catches what you already know is risky, CD catches what you have not yet imagined, and a purpose-built golden set keeps regression coverage sharp without bloating CI runtime.

### Question 3

A team adds 12 evaluation cases copied directly from the prompt's few-shot examples so that CI passes. What is this failure, and what automation prevents it?

> [!success]- Show solution
> **Answer:** This is data leakage: golden examples copied into the agent or judge prompt make performance on those cases prove nothing. Keep the golden set in a separate file or repository, audit it regularly, and automate a check that diffs golden inputs against prompt content on every commit. Few-shot examples must be curated separately and kept disjoint from CI and eval sets.
>
> **Why:** Data leakage is the most common way teams unknowingly invalidate CI, because the evaluation stops measuring generalization and starts measuring prompt memorization.

### Question 4

A customer intent classifier loses about 10 percentage points on the exact same prompt after a model upgrade, and a later floating `gpt-4o` alias swap breaks function calling. What caused each, and what model-version lifecycle policy prevents recurrence?

> [!success]- Show solution
> **Answer:** The intent classifier is the Voiceflow case: the newer GPT-3.5 model behaved differently on the same prompt, fixed by rewording "descriptions and intents" to "descriptions and actions," adding one worked example, and leading with an importance sentence, all caught by a customer-data regression test. The alias swap silently changed function-call behavior because floating aliases can update without notice. Prevent recurrence by pinning exact model snapshots for agents and judges, treating every model upgrade as a code change gated by CI, pruning legacy prompt workarounds when models improve, rerunning error analysis on new-model outputs, and enforcing a maximum model version age.
>
> **Why:** Provider updates change behavior without warning; pinned snapshots and CI-gated upgrades convert an invisible production risk into a testable release decision.

### Question 5

You need both a safeguard that blocks PII in real time and a monitor that tracks tone quality across production traffic. Which is a guardrail, which is an eval, and what latency and false-positive requirements apply?

> [!success]- Show solution
> **Answer:** PII blocking is a guardrail: it runs synchronously in the critical path before the user sees output, must execute in milliseconds, and must keep a false-positive rate below 1% so valid outputs are not blocked. Use deterministic fast checks such as regex or schema validation, with fallback, retry, or simpler-path responses when it fires. Tone tracking is an eval: it runs asynchronously on sampled production traffic, can afford slower calibrated LLM judges, and feeds alerts and diagnosis.
>
> **Why:** Guardrails protect users in real time and cannot absorb the latency or false-positive behavior of slow LLM judges, while evals diagnose quality after the response without blocking users.

### Question 6

Your online monitoring judge uses a floating `gpt-4o` alias and has not been revalidated since launch. Explain judge drift and the three mandatory defenses.

> [!success]- Show solution
> **Answer:** Judge drift is the silent degradation of judge accuracy over time, caused by provider updates to the judge model and by criteria drift as the team's definition of "correct" changes. Defend by pinning exact judge model IDs in CI and production, revalidating every few weeks on fresh human labels by recomputing true-positive and true-negative rates and updating the judge when either drops below threshold, and revalidating after any model or prompt swap.
>
> **Why:** A drifted judge quietly stops measuring what you think it measures, so revalidation on fresh human labels is the only way to keep monitoring scores trustworthy.

### Question 7

A capability suite passes at 97% across all trials and shows nearly identical scores for two new model candidates. What is your diagnosis and refresh plan?

> [!success]- Show solution
> **Answer:** The suite is saturated and lacks discriminating power. Move solved tasks into the regression suite, add harder multi-step and long-horizon capability tasks sourced from production traces, read transcripts to find failures the suite misses, and rerun candidates head to head with paired analysis and cost-per-resolved-task Pareto comparison.
>
> **Why:** Like Qodo's experience with one-shot coding evals missing long-horizon gains, a saturated or overly narrow suite can make real capability improvements look negligible.

### Question 8

You plan a canary rollout of a new agent version that can issue refunds. List four pre-registered automatic rollback triggers and explain why the canary must have approval gates that a shadow deployment does not need.

> [!success]- Show solution
> **Answer:** Rollback triggers include guardrail spikes, tool error or loop rates above threshold, task completion dropping below baseline, latency or cost exceeding budget, and refusal-rate shifts. A shadow deployment discards or dry-runs side effects, so it has zero user blast radius; a canary serves real users and executes real writes such as refunds, so it needs approval gates and pre-registered automatic rollback to bound real harm.
>
> **Why:** Shadow tests the candidate on real traffic safely, while a canary trades some real exposure for real outcome measurement and therefore must constrain irreversible actions.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. Chapter 9 — Swiss Cheese quality layers, tiered CI/CD gating, golden datasets, guardrails versus evals, judge drift, shadow and canary releases, saturation.

[2] Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — benchmark saturation and test-based regression evaluation for coding agents.

[3] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — documents LLM-judge biases and the need for calibration and drift monitoring.

[4] Isaac Ong, Amjad Almahairi, Vincent Wu et al. (2024). *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — shows strong model routing trained on preference data with substantial cost reduction, motivating gated model-selection changes.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]]
