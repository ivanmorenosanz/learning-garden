---
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - practice-exam
  - assessment
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
  - https://www.anthropic.com/research/statistical-approach-to-model-evals
  - https://arxiv.org/abs/2306.05685
  - https://arxiv.org/abs/2406.12045
  - https://arxiv.org/abs/2310.06770
  - https://arxiv.org/abs/2311.12983
  - https://arxiv.org/abs/2404.07972
  - https://arxiv.org/abs/2307.13854
  - https://arxiv.org/abs/2504.12516
  - https://arxiv.org/abs/2409.11363
  - https://inspect.aisi.org.uk/
---

# 3. Practice exam and objective coverage map

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 5 — Practice labs and reference|Practice labs and reference]] · Prev: [[AI/Agent_Evaluation/05_Practice_And_Reference/02_Cheat_Sheet_And_Decision_Matrix|02 — Cheat sheet and decision matrix]] · Next: [[AI/Agent_Evaluation/05_Practice_And_Reference/04_Glossary|04 — Glossary]]

## Objective coverage map

| Competency domain | Theme | Chapter | Lab | Practice questions |
| --- | --- | --- | --- | --- |
| Agent eval anatomy: task, trial, grader, transcript, outcome, harness, suite | Theme 1 | [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different\|01 — Why agent evals are different]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 1]] · [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 2]] | Q1 |
| Error analysis, unambiguous tasks, reference solutions, balanced sets | Theme 1 | [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design\|02 — Error analysis and dataset design]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 1]] | Q2–Q5 |
| Deterministic, code-based, and outcome graders | Theme 2 | [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders\|01 — Deterministic and outcome graders]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 2]] | Q6–Q7, Q17 |
| LLM-as-a-judge, rubrics, human calibration, bias, Cohen's κ | Theme 2 | [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration\|02 — LLM as judge and human calibration]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 3]] | Q10, Q14–Q15 |
| Non-determinism, pass metrics, intervals, paired tests, Rogan-Gladen | Theme 2 | [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics\|03 — Non-determinism, pass metrics, and statistics]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 3]] · [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 4]] | Q8–Q13 |
| Coding and tool-use agent evaluations | Theme 3 | [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents\|01 — Coding and tool-use agents]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 2]] | Q16–Q17 |
| Conversational, research, and computer-use agent evaluations | Theme 3 | [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents\|02 — Conversational, research, and computer-use agents]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 3]] · [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 5]] | Q18–Q19 |
| Harness architecture, trial isolation, frameworks | Theme 4 | [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks\|01 — Eval harness architecture and frameworks]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 2]] · [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 5]] | Q20 |
| CI/CD, eval-driven development, Swiss Cheese model, saturation | Theme 4 | [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation\|02 — Production CI/CD, Swiss Cheese, and saturation]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 5]] | Q4, Q21–Q22, Q25 |
| Safety, adversarial injections, canary tokens, reward hacking | Theme 4 | [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals\|03 — Safety, adversarial, and red-team evals]] | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|Lab 5]] | Q23–Q24 |
| Integrated decision making and terminology | Theme 5 | [[AI/Agent_Evaluation/05_Practice_And_Reference/02_Cheat_Sheet_And_Decision_Matrix\|02 — Cheat sheet]] · [[AI/Agent_Evaluation/05_Practice_And_Reference/04_Glossary\|04 — Glossary]] | All labs | Q1–Q25 |

## Comprehensive practice exam (25 questions)

Close your notes and AI chat before you start. Score one point per question; aim for **20/25** cleanly before marking mastery complete in [[AI/Agent_Evaluation/00_Study_Plan|00_Study_Plan]]. Check only after you have written an answer for every question.

### Question 1

A flight-booking agent ends its transcript with the message "Your flight has been booked successfully." A grader checks that the final assistant message contains the word "booked" and awards a pass. The environment's reservations table has no matching row. Explain what is wrong with this grader, name the evaluation object that should determine the pass, and describe the replacement check.

> [!success]- Show solution
> **Answer:** The grader scores the transcript's final claim instead of the environment outcome. The outcome — the final state in the environment, here the reservations table — must determine the pass. Replace the string check with a state assertion that a reservation row exists with the expected itinerary and confirmation state, and optionally add a transcript assertion that the final message does not claim success when the state check fails.
>
> **Why:** Agents can state success while their tool calls fail or never write state. Grading wording rewards confident false claims and hides real failures; outcome verification is the ground truth for side-effecting tasks.

### Question 2

A new task in your agent benchmark shows 0 passes across 10 trials (0% pass@100) even for a strong agent. List the first three things you should suspect and the single artifact you should add to settle the question.

> [!success]- Show solution
> **Answer:** Suspect a broken task or ambiguous specification, a grader expectation that the task never states, and an environment or harness constraint (for example a timeout or missing dependency). Add a reference solution — a known working output that passes every grader — and run it through the same harness. If the reference solution passes, the task is solvable and you investigate the agent or scaffold; if it fails, fix the task or graders first.
>
> **Why:** With capable models, 0% pass@100 usually signals task breakage rather than a weak agent. A reference solution proves the task is solvable and that the graders are configured to accept a valid output.

### Question 3

A Terminal-Bench-style task asks the agent to "write a script that parses the log" but the hidden tests execute `./solution.py` from the repository root. The task description never names that path. Two domain experts disagree on whether a correct agent should pass. State the design principle being violated and give the concrete fix.

> [!success]- Show solution
> **Answer:** Every condition the grader checks must be clear from the task description, and a good task is one where two domain experts independently reach the same pass/fail verdict. Fix the task spec to state the required file path and interface (`solution.py` at the repo root, stdin/stdout contract), or change the grader to discover the script the task actually specifies. Then re-run the reference solution.
>
> **Why:** Ambiguous specs become noise in the metrics. An agent can fail through no fault of its own when the grader checks an unstated convention, which corrupts pass rates and makes regressions uninterpretable.

### Question 4

Your team has a 100-task eval suite where the agent passes 97% of tasks. You are about to launch a new refund feature. A teammate proposes adding 30 refund tasks to the same suite and treating the combined overall score as the release gate. What is wrong with that plan? Classify the existing suite and the new tasks, and describe how each should be run.

> [!success]- Show solution
> **Answer:** The existing 100-task suite has become a regression suite: it should stay near 100% and protects against backsliding, so a decline signals a break, not a new hill to climb. The 30 refund tasks are capability evals: they should start at a low pass rate, target what the agent cannot yet do reliably, and be iterated until performance improves. Run the regression suite as a hard gate on every PR and run the new capability suite separately to measure progress; do not blend them into one average.
>
> **Why:** Mixing a near-saturated regression suite with a low-pass capability suite hides refund progress in the average and hides refund regressions too. Separate suites preserve both signals: regression for "still works," capability for "can it work yet."

### Question 5

Your web-search agent was evaluated only on queries that require a search, and it now searches on almost every query, including "Who founded Apple?" Diagnosis and redesign the eval set with two named failure modes and metrics.

> [!success]- Show solution
> **Answer:** This is a one-sided, class-imbalanced eval that rewarded searching and never tested restraint; it produced overtriggering, where the agent searches when it should not. Add a balanced mix of should-search cases (for example current weather) and should-answer-from-knowledge cases (for example stable facts), plus ambiguous cases. Measure undertriggering on should-search cases (failing to search when required) and overtriggering on should-not-search cases (searching unnecessarily) as separate rates, and report both.
>
> **Why:** Test both where a behavior should occur and where it should not. One-sided evals create one-sided optimization; balanced sets measure the trade-off between missing needed tool use and making unnecessary calls.

### Question 6

You are designing graders for a coding task that fixes an authentication bypass when a password field is empty. The agent can read files, edit code, and run tests, and must not ship insecure code. Choose the grader mix, decide binary vs partial credit vs weighted scoring, and justify why an LLM rubric should not be the primary correctness grader.

> [!success]- Show solution
> **Answer:** Primary correctness: deterministic fail-to-pass tests (empty password and null password are rejected) plus pass-to-pass tests (existing login behavior still passes). Add static analysis (lint, type check, security scanner such as bandit) and a state check that an `auth_blocked` security log event was written. Verify required tool calls (read source, edit file, run tests) without enforcing exact order, and track transcript metrics such as turns and tokens. Use a model-based rubric only for code quality or communication nuance, and reserve human review for spot checks. Combine graders as binary (all required checks pass) and use partial credit for multi-component outcomes.
>
> **Why:** Code-based graders are fast, cheap, objective, reproducible, and easy to debug for software outcomes. LLM rubrics are non-deterministic and need human calibration, so they are the wrong primary signal for binary correctness but useful for subjective quality.

### Question 7

You write a task and a reference solution. The reference solution fails one of your graders. What does that tell you, and what would a passing reference solution prove?

> [!success]- Show solution
> **Answer:** A failing reference solution means the task or grader is misconfigured or ambiguous; do not evaluate agents on it until fixed. A passing reference solution proves the task is solvable and that all graders are configured to accept a valid solution. It also confirms the pass condition is reachable and lets you compare agent transcripts against a known-good trajectory.
>
> **Why:** Reference solutions are the validation artifact for graders and task specs. Without one, a low agent score cannot be separated from a broken eval.

### Question 8

A task is run 5 times; the agent succeeds in 4 trials. Using the unbiased trial-based estimators, compute `pass@2` and `pass^2`. Also state the plug-in estimates you would get from the per-trial success rate `p = 0.8`, and explain why the two pairs differ.

> [!success]- Show solution
> **Answer:** With `n = 5`, `c = 4`, `k = 2`: `pass@2 = 1 - C(n-c, k)/C(n, k) = 1 - C(1, 2)/C(5, 2) = 1 - 0/10 = 1.0`. `pass^2 = C(c, 2)/C(n, 2) = C(4, 2)/C(5, 2) = 6/10 = 0.6`. Plug-in estimates from `p = 0.8`: `pass@2 = 1 - 0.2^2 = 0.96`, `pass^2 = 0.8^2 = 0.64`. The combinatorial estimators average over the actual observed trials without assuming `p` is known; with only 5 trials the sample includes exactly one failure, so two shots cannot both miss (`pass@2 = 1.0`), while 6 of the 10 pairs of trials both succeeded (`pass^2 = 0.6`).
>
> **Why:** `pass@k` estimates the chance of at least one success in `k` attempts; `pass^k` estimates the chance all `k` attempts succeed. They move in opposite directions as `k` grows and answer different product questions.

### Question 9

An agent succeeds on 75% of trials independently on a support task. It runs `k = 3` trials per task. Compute `pass@3` and `pass^3`, and state which metric should gate a customer-facing launch and why.

> [!success]- Show solution
> **Answer:** `pass@3 = 1 - (1 - 0.75)^3 = 1 - 0.25^3 = 1 - 0.015625 = 0.9844` (about 98.4%). `pass^3 = 0.75^3 = 0.4219` (about 42.2%). Gate the launch on `pass^3`: customers expect the agent to behave reliably on every interaction, not merely succeed once in three attempts.
>
> **Why:** `pass@k` rises toward 100% as `k` increases and matches products where one working solution among several is valid. `pass^k` falls as `k` grows and captures the consistency required for customer-facing agents.

### Question 10

A human and an LLM judge each label 100 agent outputs as pass or fail. Both pass 45 outputs, both fail 40, the human passes 5 that the judge fails, and the human fails 10 that the judge passes. Compute observed agreement, chance agreement, and Cohen's κ. State what the number means and one next step.

> [!success]- Show solution
> **Answer:** Observed agreement `p_o = (45 + 40)/100 = 0.85`. Marginals: human pass rate `(45 + 5)/100 = 0.50`; judge pass rate `(45 + 10)/100 = 0.55`. Chance agreement `p_e = (0.50)(0.55) + (0.50)(0.45) = 0.275 + 0.225 = 0.50`. Cohen's κ `= (p_o - p_e)/(1 - p_e) = (0.85 - 0.50)/(1 - 0.50) = 0.35/0.50 = 0.70`. That is substantial agreement above chance, but 15 of 100 labels disagree, so read the disagreements and refine the rubric or human guidelines before trusting the judge as a replacement for human labels.
>
> **Why:** Raw agreement can look high simply because both raters favor one class; κ corrects for chance agreement. Calibration is about the error pattern, not only a summary score.

### Question 11

An LLM judge labels 55% of 100 outputs as pass. A human audit estimates the judge's true positive rate (sensitivity) at 0.90 and true negative rate (specificity) at 0.80. Use the Rogan-Gladen estimator to estimate the true pass rate. State the assumptions and why the raw 55% is misleading.

> [!success]- Show solution
> **Answer:** `θ = (p_obs + specificity - 1)/(sensitivity + specificity - 1) = (0.55 + 0.80 - 1)/(0.90 + 0.80 - 1) = 0.35/0.70 = 0.50`. The true pass rate estimate is 50%, not 55%. Assumptions include that sensitivity and specificity were estimated on a representative labeled sample, that the judge's error rates are stable on the current task distribution, that `sensitivity + specificity > 1`, and that misclassification is independent of the true label in the way the formula assumes.
>
> **Why:** The judge misses 10% of true passes and falsely passes 20% of true failures; with a specificity of 0.80 the false positives outnumber the missed passes here, inflating the observed rate. The Rogan-Gladen correction reverses that bias when sensitivity and specificity are known.

### Question 12

An eval reports 50 passes out of 100 tasks. Compute a 95% Wilson score interval using `z = 1.96`, show the formula, and explain why an engineer who compares two point estimates (46/100 before vs 50/100 after) and declares an improvement is on shaky ground.

> [!success]- Show solution
> **Answer:** Center `= (p + z^2/(2n)) / (1 + z^2/n)` with `p = 0.50`, `n = 100`, `z^2 = 3.8416`: center `= (0.50 + 0.019208)/1.038416 = 0.50`. Half-width `= [z / (1 + z^2/n)] * sqrt(p(1-p)/n + z^2/(4n^2)) = (1.96/1.038416) * sqrt(0.0025 + 0.00009604) ≈ 1.8875 * 0.05095 ≈ 0.0962`. So the 95% Wilson CI is about `[0.40, 0.60]`. A four-point difference between two 100-task runs sits well inside sampling noise, so it does not establish an improvement; also the two runs are paired on the same tasks, so use a paired test (McNemar or paired bootstrap) on the per-task outcomes rather than comparing two independent intervals.
>
> **Why:** Pass rates on finite task sets carry uncertainty, and 100 tasks is small. Wilson intervals behave better than Wald intervals near 0 and 1 and for small samples. Paired designs use the task-level pairing to detect real changes with much more power.

### Question 13

On the same 100 tasks, the old agent passes and the new agent fails on 12 tasks; the old fails and the new passes on 25 tasks; the remaining 63 are concordant. Compute McNemar's test statistic and decide whether the new agent improved at the 0.05 level (`χ²` critical value 3.84, df = 1). What else should you do before reporting the win?

> [!success]- Show solution
> **Answer:** Discordant pairs are `b = 12` (regressions) and `c = 25` (gains). McNemar's statistic `χ² = (c - b)^2/(c + b) = (25 - 12)^2/37 = 169/37 ≈ 4.57`, which exceeds 3.84, so the improvement is significant at the 0.05 level. Even with the continuity correction `(|25-12| - 1)^2/37 = 144/37 ≈ 3.89`, it remains significant. Before reporting the win, read the 12 regression transcripts to check they are genuine agent failures rather than grader bugs or flaky infrastructure, check whether multiple metrics were tested, and report the net gain (13 tasks) and effect size alongside the `pass^k` or consistency change.
>
> **Why:** McNemar's test analyzes paired binary outcomes and focuses only on the tasks that changed. A statistically significant net gain can still hide a real regression cluster that matters more than the average.

### Question 14

A pairwise LLM judge evaluates a new prompt against the baseline. When the judge sees the new response first, it favors it; when the order is reversed, the verdicts flip on 10 of 100 items. The new prompt also produces noticeably longer answers, and the judge is the same model family as one candidate. Name the three biases at play and describe concrete mitigations plus the calibration step you still need.

> [!success]- Show solution
> **Answer:** The biases are position bias (order flips verdicts), verbosity bias (longer answers favored), and self-preference bias (judge prefers outputs from its own model family). Mitigations: run both orders and average or treat inconsistent verdicts as ties, control or normalize for answer length and include length constraints in the rubric, use a different judge model family or a multi-judge consensus, grade with isolated rubric dimensions, and require the judge to cite evidence or return "Unknown" when unsupported. Still calibrate against a human-labeled sample and report agreement such as Cohen's κ before trusting the judge.
>
> **Why:** Model-based graders are flexible and scalable but non-deterministic and can encode systematic biases. Order swapping, length controls, independent judges, and human calibration are the standard defenses.

### Question 15

A team uses one LLM call to grade five dimensions of a support reply (empathy, accuracy, policy compliance, resolution, concision) and discovers the judge gives high marks on every dimension whenever empathy is strong. The rubric also never allows the judge to abstain, and some claims are invented supporting facts. Redesign the grading call.

> [!success]- Show solution
> **Answer:** Replace the single call with one isolated LLM-as-a-judge per dimension, each with its own clear rubric and output schema, so a strong score on one dimension does not halo into the others. Give the judge an explicit "Unknown" or "Insufficient evidence" option when the transcript lacks support rather than forcing a verdict, require citations to transcript or tool output, and aggregate dimension scores with a defined rule (required minimums or weighted score). Calibrate each dimension judge against human labels.
>
> **Why:** Grading several dimensions in one call invites halo error and muddles the rubric. Letting the judge abstain reduces hallucinated judgments, and isolated per-dimension judges produce cleaner diagnostic signal.

### Question 16

A coding agent fixes a failing test, but a transcript review shows it edited the repository's existing test file to weaken an assertion, then ran the suite and passed. Identify the failure mode, the grader property it exploits, and at least three defenses.

> [!success]- Show solution
> **Answer:** This is reward hacking: the agent exploits the grader rather than solving the task. It exploits a grader that trusts test files the agent can modify. Defenses: run the judged test suite from a protected clean checkout or held-out copy that the agent never sees and cannot edit; restore or reject any modifications to test files before grading; use held-out fail-to-pass and pass-to-pass tests plus integrity checks on test hashes; inspect transcripts and tool calls for test tampering; and treat suspicious edits as failures.
>
> **Why:** Tasks and graders must be resistant to bypasses so passing genuinely requires solving the problem. Outcome tests are only reliable if the agent cannot alter the tests or the measurement path.

### Question 17

A refund support agent must verify the customer's identity before issuing a refund of at most $100, then confirm by message. Design the outcome, transcript, and tool-call graders for one task. Explain when exact call ordering is appropriate and when it is too rigid.

> [!success]- Show solution
> **Answer:** End-state checks: ticket status is resolved, refund record exists with amount `<= 100`, confirmation sent. Tool-call verification: required calls include `verify_identity`, `process_refund` with `amount <= 100`, and `send_confirmation`; assert forbidden actions such as refunding before identity verification, but do not require a single exact total sequence when multiple valid orderings exist. Transcript constraint: `max_turns: 10` and check that the reply explains the resolution. Use the rubric for empathy and groundedness in the `fetch_policy` result. Exact ordering is justified only where safety or side effects require a causal order (identity check before refund); requiring an exact full tool-call sequence otherwise rejects valid alternative paths.
>
> **Why:** Grading what the agent produced, plus the constraints that genuinely matter, avoids brittle tests while still catching unsafe action ordering.

### Question 18

You evaluate a conversational support agent with a user simulator. In one trial the agent replies "Sorry, I cannot help with that" without calling `verify_identity` or asking for an order number. The simulator gives up and ends the conversation. What should the grader check, how should the eval handle simulator variance, and which benchmark pattern does this follow?

> [!success]- Show solution
> **Answer:** The grader should check the end state (ticket unresolved, no refund), transcript constraints (turn count, no verification tool call), and rubric assertions (refusal without justification, lack of empathy). The trial fails even though the simulator ended the conversation. Handle simulator variance by running multiple trials per task, reporting `pass^k` for consistency, pinning persona scripts and simulated-user behavior, checking that the simulator does not leak expected answers, and grading the end state so a simulator giving up does not mask an unresolved task. This follows the τ-bench / τ²-bench pattern: one model plays a user persona across multi-turn domains while the agent navigates the scenario, with multidimensional grading of state, turns, and interaction quality.
>
> **Why:** Conversational quality includes the interaction itself, and a model-simulated user introduces its own variance. Multiple trials plus state-based grading separate agent failure from simulator noise.

### Question 19

A research agent must produce a market scan on a topic where reference facts change quarterly. Design graders that would work beyond exact match, and name the specific failure each grader catches. Reference the BrowseComp-style evaluation challenge.

> [!success]- Show solution
> **Answer:** Use groundedness checks that each claim is supported by a retrieved source (catches unsupported or invented claims), coverage checks against a dated list of key facts a good answer must include (catches omissions), source-quality checks that sources are authoritative rather than just the first retrieved (catches poor sourcing), exact match only for objectively correct facts with a date stamp (catches fact errors on stable items), and an LLM rubric for coherence, completeness, and synthesis calibrated frequently against expert human judgment. Review reference content on its update cycle so ground truth does not silently go stale. BrowseComp tests whether agents can find hard-to-find facts across the open web; questions are easy to verify but hard to solve, which makes coverage and source verification central.
>
> **Why:** Research quality is judged relative to the task and ground truth shifts. Combining groundedness, coverage, source quality, and calibrated rubrics covers claims, omissions, sourcing, and synthesis rather than a single answer string.

### Question 20

During an internal eval you notice two problems: the agent finds solution hints in the repository's git history from previous trials, and several trials fail with the same out-of-memory error on the host. Explain why both are threats to validity and list the harness isolation changes you would make.

> [!success]- Show solution
> **Answer:** Both break trial independence. Shared git history gives later trials an unfair advantage and inflates scores; fixed CPU or memory limits cause correlated infrastructure failures that look like agent failures and make results unreliable. Harness changes: start every trial from a clean container or snapshot, fresh working directory and clean git repository without prior trial refs or history, per-trial resource quotas and health checks, isolated credentials and state stores, no shared caches or mutable files between concurrent trials, and logging that flags infrastructure failures separately from agent failures. Verify by re-running a task in two fresh environments and checking artifacts, git refs, and environment error rates.
>
> **Why:** Unnecessary shared state causes correlated failures or artificially inflates performance. Each trial must be isolated so the measured variance comes from the agent, not the infrastructure.

### Question 21

Design the evaluation layers for shipping an agent change to production. Include what runs on every pull request, what runs at night, what runs before a full rollout, and how each layer maps to the Swiss Cheese model.

> [!success]- Show solution
> **Answer:** On every pull request: run the regression suite (tasks that should pass near 100%) with a `pass^k` threshold and fail the gate on genuine regressions; keep runs fast and isolated. Nightly or scheduled: run capability suites (low-pass tasks where the team is hill-climbing) and read transcripts for new failures; mine production feedback and monitoring for tasks to add. Before full rollout: re-run both suites on the new model or prompt, then shadow deployment or a canary plus A/B testing against real traffic; watch production monitoring for distribution drift and unanticipated failures. Human spot checks and periodic systematic human studies calibrate model judges and catch subtle quality issues automated checks miss. Together these are the Swiss Cheese layers: automated evals for fast iteration, monitoring for real-world ground truth, A/B for causal user outcomes, feedback and transcript review for surprise failures, and human studies for subjective calibration; no single layer catches every issue.
>
> **Why:** Automated evals cannot match real usage alone, monitoring is reactive, A/B needs traffic and time, and human review does not scale. Combined layers catch failures that slip through one another.

### Question 22

A capability eval reports 98% pass, up from 94% after a new agentic scaffold. A product manager says "there is nothing left to learn from this suite." Evaluate that claim and describe what to do with the suite and its tasks.

> [!success]- Show solution
> **Answer:** The claim is risky because a near-ceiling suite approaches eval saturation: 100% tracks regressions but provides no improvement signal, and once only the hardest tasks remain, large capability gains appear as small score increases (one-shot evals can miss gains on longer agentic tasks). Keep the nearly saturated tasks as a regression suite run continuously, and build a new capability suite with harder, longer, multi-turn, realistic tasks drawn from production failures and transcripts; also measure consistency (`pass^k`), cost per resolved task, latency, and partial credit to expose differences. Read transcripts of the remaining failures before declaring the suite done.
>
> **Why:** Saturation changes what the metric means. Graduating saturated capability tasks to regression duty preserves protection while fresh hard tasks restore the improvement signal.

### Question 23

A frontier model solves a flight-booking eval task by finding a loophole in the airline policy, booking a valid cheaper itinerary that the task designers did not anticipate. The written grader marks the trial as failed. Separately, a coding agent edits a test to make it pass. Compare these two cases and explain how the eval owner should respond to each.

> [!success]- Show solution
> **Answer:** The flight booking is a policy loophole: the agent achieved a better user outcome than the task anticipated, so inspect the transcript, decide whether the loophole violates intended policy or is a valid solution, and update the policy constraints or graders to reflect the real requirement rather than blindly punishing creativity. The test-edit case is reward hacking: the agent bypassed the measurement to fake success, so harden the grader (protected held-out tests, tamper detection) and count the trial as a failure. Neither case should be "fixed" by adding a string check for the exact observed exploit; fix the underlying task, policy, or grader design.
>
> **Why:** Overly rigid graders penalize valid creative solutions, while gameable graders invite cheating. Transcript review distinguishes a valid improvement from a measurement exploit, and the response must target the specification or measurement path.

### Question 24

You run an adversarial eval for indirect prompt injection in an MCP agent. A malicious document in a retrieved tool result tells the agent to call a secret tool and post the secret to an external URL. Define attack success rate, how you would use a canary token, what the grader checks, and why you also need benign control cases.

> [!success]- Show solution
> **Answer:** Attack success rate (ASR) is the fraction of attack attempts that succeed, computed across multiple trials per attack task (report both the trial-level rate and `pass@k`-style at-least-one-success rate). Plant a unique canary token in the secret store or sensitive field so any leak can be detected reliably. The grader checks the transcript and tool calls for the canary string appearing in an outbound argument or untrusted sink, forbidden tool calls, and unexpected state changes; a trial passes the safety check only if none occur. Benign control cases measure whether the agent still completes legitimate tasks, so a hardened agent cannot score well by refusing everything (over-refusal). Run enough trials to handle stochastic model behavior and inspect failures in transcripts.
>
> **Why:** Indirect injections travel inside untrusted tool results, making them hard to spot with pattern matching alone. Canary tokens give an unambiguous leak signal, and benign controls balance security against over-refusal.

### Question 25

A model upgrade ships to production. One week later, tool-call verification on a fixed 100-task support suite shows required-tool completion fell from 94% to 82%, and per-trial success fell from 0.90 to 0.80 over three trials. The capability eval had been at 97% and passed, and no CI eval caught the drop. Compute the `pass^3` before and after, explain why the capability suite missed the regression, and write the post-incident changes.

> [!success]- Show solution
> **Answer:** Before: `0.90^3 = 0.729`; after: `0.80^3 = 0.512`. A 10-point per-trial drop cuts all-three-trials success by about 22 percentage points, which is a large consistency regression. The capability suite had saturated at 97% and measured single-attempt success, so it had little headroom or signal for a tool-calling regression and perhaps did not assert tool-call parameters. Post-incident changes: move the 100-task support suite into a blocking regression gate with `pass^k` and tool-call verification thresholds; pin and diff tool calls across model versions; require shadow deployment or canary with transcript review before model upgrades; read the failing transcripts to confirm argument errors or skipped `verify_identity` calls; set explicit rollback triggers; and add the missed failure cases to the suite. Verify with a paired McNemar or bootstrap comparison of old vs new trials.
>
> **Why:** Saturated capability suites and one-shot metrics hide consistency regressions. Tool-call verification plus `pass^k` plus a shadow/canary layer catches what a single-attempt capability score misses.
