---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 9"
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
updated: 2026-12-22
---

# 2. Production CI/CD, the Swiss Cheese model, and saturation

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]] · Next: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]]

**In one sentence:** No single evaluation layer catches every agent failure, so you combine automated evals, production monitoring, A/B tests, user feedback, transcript review, and human studies, gate changes in tiered CI/CD, and refresh suites as they saturate.

**If you remember only one thing:** Automated evals are the fast pre-launch shield, production telemetry is the post-launch ground truth, and every production incident should become a regression task before its fix ships.

## Objective

By the end of this chapter you will be able to:

- Map six quality layers and their blind spots in the Swiss Cheese model.
- Design three-tier CI/CD gating and golden datasets.
- Treat model upgrades as code changes, separate guardrails from evals, and defend against judge drift.
- Validate changes with shadow deployments and canaries, and detect and refresh saturated suites.

## Guided walkthrough

Automated evaluations run programmatically without real users: fast, reproducible, and runnable on every commit, but they only cover tasks you thought of. The **Swiss Cheese Model** from safety engineering says each of six layers has holes, and a failure reaches users only when holes align. The canonical harness and CI/CD toolkit lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]].

| Layer | What it does | What slips through | Lifecycle stage |
| --- | --- | --- | --- |
| Automated evals | Run tests programmatically without real users | Unseen real inputs, production-only failures, broken task specs, grader bugs | Pre-launch and CI/CD |
| Production monitoring | Track live metrics and errors | Issues users hit before signals fire; no outcome labels | Post-launch, continuous |
| A/B testing | Compare variants on real traffic | Small or risky regressions; long-term effects | After significant changes with traffic |
| User feedback | Thumbs-down and bug reports | Silent failures nobody reports | Ongoing post-launch |
| Manual transcript review | Humans read sampled conversations | Patterns in unsampled slices; rare failures | Ongoing sampling |
| Systematic human studies | Trained raters grade outputs | Drift between studies; narrow snapshots | Periodic calibration |

> [!question]- Think first: Your automated suite reports a 95% pass rate and no user has filed a complaint this week. Why can you not skip production monitoring and transcript review?
> **Solution:** Automated evals only cover known tasks, and complaint silence is not evidence of quality. Production monitoring reveals real usage patterns and distribution drift that synthetic tasks miss; transcript review catches subtle quality issues and grader bugs; user feedback surfaces unanticipated problems; A/B tests measure actual user outcomes. Each layer has different holes, so confidence comes from combining layers rather than trusting one high score.

### Tiered CI/CD gating and golden datasets

| Tier | Trigger | Runtime | Suite content | Failure action |
| --- | --- | --- | --- | --- |
| Tier 1 | Every PR touching prompts, tools, harness, or model config | Under 5 minutes | Fast deterministic graders, smoke regression suite, cost/latency budgets, parity assertions | Block merge on regression, budget breach, or parity failure |
| Tier 2 | Nightly and release candidate | 30–60 minutes | Full regression with `pass^k`, capability with `pass@k`, calibrated LLM judges, partial credit | Block release on regression below baseline or judge-calibration drift |
| Tier 3 | Model upgrade or prompt-architecture change | Longer, budgeted | Head-to-head paired evaluation with Wilson CIs, paired bootstrap, cost-per-resolved-task Pareto | Choose candidate only if quality gain outweighs cost and latency trade-offs |

CI tests against **known unknowns** — failure modes you have already identified — while CD monitors for **unknown unknowns** on live traffic. A **golden dataset** is a hand-curated stress test, not a random sample: start with **20–50 examples**, mature to **100–200**, and add examples only when you confirm a new failure mode. Keep it separate from prompts and automate a diff check against prompt content every commit; **data leakage** of golden examples into few-shot prompts is the most common way teams unknowingly invalidate CI. A CI pass rate is a smoke test: a failure means something is definitely wrong; a pass means nothing known is broken.

Model upgrades are code changes. A newer model can drop 10 points on the same prompt (the Voiceflow intent-classifier case), and unannounced alias swaps (an October 2024 `gpt-4o` alias change) can silently break function calling. Pin exact model snapshots in both the agent and judge, gate upgrades through CI, prune legacy prompt workarounds when models improve, rerun error analysis on new-model outputs, and enforce a model-version lifecycle policy.

### Guardrails vs evals, and judge drift

Guardrails run **synchronously in the critical path**; evals run **asynchronously** offline or on sampled traffic.

| Dimension | Guardrails | Evals |
| --- | --- | --- |
| Position | Synchronous, before output reaches the user | Asynchronous, offline or sampled production traffic |
| Purpose | Prevent harmful, unsafe, or malformed output immediately | Diagnose quality and inform improvements |
| Latency | Strict, milliseconds | Relaxed, seconds or minutes |
| False-positive tolerance | Low, target <1% | Tolerable when calibrated |
| Implementation | Regex, schema validation, blocklists, fast classifiers, `sqlparse`/`ast.parse` | Code evaluators plus calibrated LLM judges |
| When it fires | Reject and return fallback, retry, or simpler path | Log, alert, route to human review, update golden set |

Never put a slow LLM judge in the guardrail path. **Judge drift** is the silent degradation of judge accuracy from two forces: provider updates to the judge model and **criteria drift** as the team's definition of correct changes. Three mandatory defenses: (1) pin exact judge model IDs, never floating aliases; (2) revalidate every few weeks on fresh human labels and recompute TPR/TNR; (3) revalidate after any model or prompt swap.

> [!question]- Think first: Your team wants to add an LLM-as-judge call that blocks every support reply until it passes, and another judge that scores 1% of replies for tone quality. Which is a guardrail, which is an eval, and what will go wrong with the first design?
> **Solution:** The blocking judge is presented as a guardrail but violates guardrail requirements: it sits synchronously in the critical path, adds seconds of latency per reply, and will have a false-positive rate well above the <1% target, blocking valid outputs. Replace it with deterministic fast checks such as schema and regex validation, and move the LLM judge to asynchronous sampled evaluation on 1–5% of traffic. Guardrails must be millisecond-fast with very low false positives; evals diagnose quality after the fact.

### Post-launch validation, flywheel, and saturation

**Shadow deployments** mirror live traffic to the candidate while discarding or dry-running side effects — zero user blast radius. **Canary rollouts** send 1% → 5% → 25% → 100% with pre-registered automatic rollback triggers (guardrail spikes, tool error or loop rates, task completion drops, latency/cost over budget, refusal shifts). Sample a small percentage of live traces for online LLM judging, scrubbing PII first, and treat online judge scores as monitoring signals rather than truth. The **production-to-eval flywheel** turns every incident into a regression task before the fix ships: capture and minimize the trace, write an unambiguous spec and grader that fails now and passes with a fix, add it through a PR, fix, then deploy behind shadow or canary.

**Saturation** looks like capability pass rates above ~95%, every task passing all trials, little separation between meaningfully different candidates, and large production gains hiding behind tiny score deltas. SWE-bench Verified's climb past 80% and the Qodo case (one-shot coding evals hid gains on longer tasks until a multi-step agentic eval was built) show why eval design must evolve. Refresh by graduating solved tasks into the regression suite, adding harder multi-step and long-horizon tasks from production, auditing transcripts, and verifying graders resist bypasses. An infrastructure team owning the harness plus open task contribution from product, support, and domain experts keeps suites healthy.

> [!question]- Think first: You want to validate a new refund-policy prompt on live traffic without risking unauthorized refunds. Which post-launch method fits, and what tool configuration makes it safe?
> **Solution:** Use a shadow deployment first with side-effect-free dry-run versions of write tools that record intended actions without executing them. Compare candidate outputs, tool calls, guardrail metrics, latency, and cost against production using offline judges; only after shadow results clear guardrails should you canary with approval gates. Shadow gives real traffic distribution with zero user blast radius, while canary exposes real side effects and needs stricter rollback and approval controls.

## Worked scenario: detecting saturation and judge drift

A capability suite sits at 97% for three releases while a new model improves production task completion by 10% and moves the suite score only from 97% to 97.5%. Diagnose saturation: move solved tasks to regression, add harder multi-step tasks, read transcripts, and compare candidates head to head with paired analysis and cost per resolved task. Separately, an online monitoring judge using a floating alias and never revalidated is drifting silently — pin the snapshot, revalidate on fresh labels, and rerun validation after any model or prompt swap.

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

## Further investigation

- Canonical harness, CI/CD, and guardrail mechanics: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]
- Guardrail and OWASP patterns: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and Human-in-the-Loop]]
- Observability and production feedback: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]
- Next chapter: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]]
- Practice: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Lab 5 — CI regression gate]]
