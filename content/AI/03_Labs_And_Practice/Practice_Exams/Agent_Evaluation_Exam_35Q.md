---
type: lab
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
  - "https://www.anthropic.com/research/demystifying-evals-for-ai-agents"
  - "https://www.anthropic.com/research/statistical-approach-to-model-evals"
  - "https://arxiv.org/abs/2306.05685"
  - "https://arxiv.org/abs/2406.12045"
  - "https://arxiv.org/abs/2310.06770"
  - "https://arxiv.org/abs/2311.12983"
  - "https://arxiv.org/abs/2307.13854"
  - "https://arxiv.org/abs/2404.07972"
  - "https://arxiv.org/abs/2504.12516"
  - "https://arxiv.org/abs/2409.11363"
  - "https://inspect.aisi.org.uk/"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation Course]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|Agent Evaluation Study Plan]]"
  - "[[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Agent Evaluation 7 Labs]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet|Agent Evaluation Cheat Sheet]]"
tags:
  - ai
  - agent-evaluation
  - practice-exam
  - assessment
created: 2026-12-22
updated: 2026-12-24
---


# 3. Practice exam and objective coverage map

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Reference: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Reference and practice|Reference and practice]] · Prev: [[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet|02 — Cheat sheet and decision matrix]] · Next: [[AI/99_Meta/AI_Glossary|04 — Glossary]]

## Objective coverage map

| Competency domain | Theme | Chapter | Lab | Practice questions |
| --- | --- | --- | --- | --- |
| Three Gulfs, Analyze–Measure–Improve lifecycle, absolute vs comparative evaluation | Theme 1 | [[AI/01_Courses/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different\|01 — Why agent evals are different]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 1]] | Q1, Q26 |
| Error analysis, open and axial coding, theoretical saturation, dimensions → tuples → synthetic queries | Theme 1 | [[AI/01_Courses/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design\|02 — Error analysis and dataset design]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 1]] | Q2–Q5, Q27 |
| Collaborative evaluation, benevolent dictator, alignment sessions, Cohen's κ, Fleiss's κ, Krippendorff's α, Gwet's AC1, criteria drift, synthetic-annotator collusion | Theme 1 | [[AI/01_Courses/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment\|03 — Collaborative evaluation and alignment]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 1]] | Q28 |
| Deterministic, code-based, executable, and outcome graders | Theme 2 | [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders\|01 — Deterministic and outcome graders]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 2]] | Q6–Q7, Q17 |
| LLM-as-a-judge prompt design, Train/Dev/Test splits, TPR/TNR, bias controls, human calibration | Theme 2 | [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration\|02 — LLM as judge and human calibration]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 3]] | Q10, Q14–Q15, Q29 |
| Non-determinism, pass@k/pass^k, Wilson CI, paired bootstrap, McNemar, Rogan-Gladen, group-wise metrics | Theme 2 | [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics\|03 — Non-determinism, pass metrics, and statistics]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 4]] | Q8–Q13, Q30 |
| Coding and tool-use agents: outcome tests, benchmarks, four-stage tool evaluation, transition failure heatmap, spectrum of agency, reward hacking | Theme 3 | [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents\|01 — Coding and tool-use agents]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 2]] · [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 5]] · [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 6]] | Q16–Q17, Q31 |
| Conversational, RAG, research, and computer-use agents: N−1 prefix replay, perturbation testing, brittleness score, context swapping | Theme 3 | [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents\|02 — Conversational, research, and computer-use agents]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 3]] · [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 5]] | Q18–Q19, Q32 |
| Harness architecture, trial isolation, frameworks | Theme 4 | [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks\|01 — Eval harness architecture and frameworks]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 2]] · [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 5]] | Q20 |
| Production CI/CD, golden datasets, guardrails vs evals, judge drift, Swiss Cheese model, saturation | Theme 4 | [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation\|02 — Production CI/CD, Swiss Cheese, and saturation]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 5]] | Q4, Q21–Q22, Q25, Q33 |
| Safety, adversarial injections, canary tokens, privilege escalation, reward hacking | Theme 4 | [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals\|03 — Safety, adversarial, and red-team evals]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 5]] | Q23–Q24 |
| Human review interfaces, sampling blends, trace EDA, cluster confirmation, EvalGen, DocWrangler | Theme 4 | [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA\|04 — Human review interfaces and trace EDA]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 1]] | Q34 |
| Systematically improving agents: accuracy ladder, LoRA/QLoRA, DPO/KTO, distillation, model cascade, RouteLLM, caching, batching | Theme 4 | [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents\|05 — Systematically improving AI agents]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Lab 7]] | Q35 |
| Integrated decision making and terminology | Theme 5 | [[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet\|02 — Cheat sheet]] · [[AI/99_Meta/AI_Glossary\|04 — Glossary]] | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Labs 1–7]] | Q1–Q35 |

## Comprehensive practice exam (35 questions)

Close your notes and AI chat before you start. Score one point per question; aim for **28/35** cleanly before marking mastery complete in [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00_Study_Plan]]. Check only after you have written an answer for every question.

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

A refund support agent must verify the customer's identity before issuing a refund of at most \$100, then confirm by message. Design the outcome, transcript, and tool-call graders for one task. Explain when exact call ordering is appropriate and when it is too rigid.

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

### Question 26

A real-estate email assistant has three separate complaints: (a) it summarizes an entire quoted email thread instead of the new message and mistakes a signature for the main request; (b) the prompt never says whether the key requests belong in a bulleted list or paragraph, or whether the sender display name or email address is required; (c) even after the prompt is clarified, it occasionally extracts a public figure mentioned in the body instead of the sender from the email header. Diagnose the gulf for each complaint, state the next action in the Analyze → Measure → Improve lifecycle for each, and explain why you fix (b) before building an evaluator for it.

> [!success]- Show solution
> **Answer:** (a) Gulf of Comprehension — you do not yet understand the real input distribution (forwards, quoted threads, multilingual signatures). Next action: Analyze — read more representative traces before changing anything, and characterize inputs at scale. (b) Gulf of Specification — your intent is not explicit in the prompt; the model guesses. Next action: Improve the specification first by making format and sender-name requirements explicit. Do not build an evaluator before fixing it: measuring "generalization" against an undefined task is invalid, and the failure may disappear with a one-line prompt edit, making the evaluator wasted effort. (c) Gulf of Generalization — the requirement is clear but the LLM applies it inconsistently. Next action: Measure — quantify the failure rate with a rule-based or LLM-judge evaluator, then Improve with more examples, better retrieval, or metadata-based extraction, and re-measure. The Analyze → Measure → Improve cycle is iterative, not one-time.
>
> **Why:** The Three Gulfs point to different fixes: look at data for comprehension, clarify instructions for specification, and quantify plus strengthen the model setup for generalization. Classifying failures with a shared vocabulary stops vague "the model is not working" debates and avoids building evaluators for specification bugs.

### Question 27

You have no production logs for a brand-new real-estate CRM agent and need roughly 100 diverse traces for error analysis. (a) Describe the three-step synthetic query method and why asking an LLM in one shot to "generate 50 user queries for a real estate assistant" fails. (b) You have open-coded 30 traces. How do you decide you have reached theoretical saturation, what do you record for each trace under the first-failure convention, and what is the one thing you must never delegate to an LLM in error analysis? (c) Name the two axial-coding mistakes that require human review.

> [!success]- Show solution
> **Answer:** (a) Define variation dimensions (for example feature: property search, market analysis, scheduling, email drafting; client persona: first-time buyer, investor, luxury buyer; scenario type: exact match, ambiguous, out-of-scope) → generate structured tuples, one value per dimension → convert each tuple into a natural-language query. Write about 20 tuples by hand to understand the space, scale with an LLM to 100+ diverse queries, then filter/regenerate weak phrasing. The one-shot prompt collapses into repetitive phrasings of the same capability (for example four variants of "find a house in San Francisco"), so you never discover failures on ambiguous or edge cases. (b) Theoretical saturation is the point where additional traces stop surfacing new failure categories — for example the last 20 traces all fit known failure modes; simpler apps saturate earlier, complex multi-tool agents need more. Record a trace identifier, the trace or summary, and a short lowercase open-code note on the first failure — the most upstream point something went wrong — plus optionally a binary acceptable/unacceptable column. Fixing the first failure often resolves the downstream cascade. Never let an LLM generate the full failure taxonomy from scratch or do open coding: its generic priors produce categories like hallucination, instruction following, and tone that miss your application-specific failures; the LLM may assist only with axial coding of observations you already made, and you review and edit its clusters. (c) Axial coding mistakes: merging categories that have different root causes (for example hallucinated listing metadata versus hallucinated user actions), or splitting categories that annotators cannot reliably distinguish. Review and rename, merge, or split LLM-proposed groups before you build evaluators on the taxonomy.
>
> **Why:** Controlled diversity comes from dimensions → tuples → queries; saturation tells you when to stop analyzing; the taxonomy is the most important Analyze output, and generic or unreviewed categories cause months of evaluation infrastructure to measure the wrong things.

### Question 28

Two annotators label 100 email summaries for the "informativeness" criterion. They agree on 85 items. The 2×2 table is: 75 both Pass, 10 A Pass / B Fail, 5 A Fail / B Pass, 10 both Fail. (a) Compute observed percent agreement Po, expected chance agreement Pe, and Cohen's κ. Interpret κ against the κ ≥ 0.6 threshold. (b) A third team reports κ = 0.91 on a new criterion because both annotators used the same LLM to pre-grade every trace. Name the phenomenon and explain why high κ is misleading here. (c) Name the annotation-drift safeguard that uses a fixed small set of traces relabeled later.

> [!success]- Show solution
> **Answer:** (a) Po = (75 + 10)/100 = 0.85. Marginals: annotator A passes 85/100 = 0.85; annotator B passes 80/100 = 0.80. Pe = (0.85 × 0.80) + (0.15 × 0.20) = 0.68 + 0.03 = 0.71. κ = (0.85 − 0.71)/(1 − 0.71) = 0.14/0.29 ≈ 0.48 (moderate, below 0.6). The labels are not reliable enough to validate an LLM judge yet; inspect the specific disagreements and run an alignment session on that one criterion — clarify wording, add Pass/Fail examples and decision rules, or split the criterion into two criteria. Do not use majority voting to fix the rubric; use it only to finalize labels after the rubric is stable. (b) Synthetic-annotator collusion: both annotators share the same LLM's biases and errors, so their judgments converge because of the shared model, not because the rubric is clear. High κ reflects LLM self-consistency rather than genuine human agreement; label independently without an LLM pre-grader. (c) Anchor traces: a fixed anchor set of 10–15 traces labeled at the start of the project is periodically relabeled to detect temporal drift — annotators becoming more lenient or strict over time — so you can recalibrate.
>
> **Why:** Raw agreement ignores chance; with skewed labels, 85% can hide a κ near 0.5. Independent annotation is what makes agreement meaningful, and anchor traces catch temporal drift before it silently corrupts labels and judge calibration.

### Question 29

You have 200 human-labeled traces for a "persona tone match" failure mode and plan to validate an LLM-as-judge. (a) Give the Train/Dev/Test split proportions, what each split is used for, the class-balance guidance, and the data-leakage rule. (b) A colleague says "the judge agrees with human labels at κ = 0.70, so validate it with Cohen's κ." Explain why κ is the wrong primary metric for judge validation and what to report instead. (c) On the test set there are 50 human Pass examples (the judge correctly calls Pass on 45) and 50 human Fail examples (the judge correctly calls Fail on 40). Compute TPR and TNR.

> [!success]- Show solution
> **Answer:** (a) Training 10%–20% (20–40 traces) holds the pool for few-shot examples; Dev 40%–45% (80–90) is used to iterate on the prompt after each edit and must never appear in the prompt; Test 40%–45% (80–90) is held out and used only once after the prompt is frozen to compute final alignment. In-context learning typically saturates after a small number of examples, so allocate more data to evaluation. Both Dev and Test should contain roughly 30–50 Pass and 30–50 Fail examples; this deliberate class balance may not match production prevalence, which Rogan-Gladen later corrects. Leakage rule: any trace used in the prompt (especially Dev or Test examples) is contaminated — exclude it from the evaluation set and never reuse splits across sets. (b) Cohen's κ measures agreement between two peers neither assumed correct; validating a judge against gold-standard human labels is a classification problem that must show the direction of error: false positives (judge Pass, human Fail) versus false negatives (judge Fail, human Pass). Report TPR (true positive rate = p/P), TNR (true negative rate = f/F), the confusion matrix, and inspect false-pass and false-fail disagreements. Those numbers then drive the Rogan-Gladen correction; optionally mention κ only as a secondary agreement summary, not as the validation criterion. (c) TPR = 45/50 = 0.90; TNR = 40/50 = 0.80.
>
> **Why:** Disjoint splits prevent overfitting and inflated metrics; TPR and TNR capture the two ways an imperfect judge can misestimate the true pass rate and feed the bias correction, whereas κ hides the error direction and treats the judge as a peer rather than a classifier.

### Question 30

A judge is validated on a held-out test set with TPR = 0.90 (45/50 Passes correctly called Pass) and TNR = 0.80 (40/50 Fails correctly called Fail). You run it on `m = 1,000` unlabeled production traces and it labels `k = 700` Pass. (a) Walk through the four-step procedure that turns these numbers into an estimated true pass rate θ̂ with a bootstrap 95% confidence interval. (b) The bootstrap CI comes out to `[0.65, 0.78]`. Decide whether to ship against a 0.70 success threshold, explaining the role of CI width and the cost of being wrong. (c) What guard should the estimator use when TPR + TNR − 1 is near zero?

> [!success]- Show solution
> **Answer:** (a) Step 1 — measure judge accuracy on the held-out test set: TPR and TNR. Step 2 — observe the raw success rate on the unlabeled traces: `p_obs = k/m = 700/1000 = 0.70`. Step 3 — correct with Rogan-Gladen: `θ̂ = (p_obs + TNR − 1)/(TPR + TNR − 1) = (0.70 + 0.80 − 1)/(0.90 + 0.80 − 1) = 0.50/0.70 ≈ 0.714`, clipped to `[0, 1]`. Step 4 — bootstrap uncertainty: resample the test set with replacement B times, recompute TPR* and TNR* on each resample, plug them into the same correction while holding `p_obs` fixed (the book's procedure; a joint bootstrap can additionally resample the unlabeled traces for `p_obs*`), collect the θ̂* values, and take the 2.5th and 97.5th percentiles as the 95% CI; here the CI is `[0.65, 0.78]`. (b) The point estimate 0.714 clears the 0.70 threshold, but the lower bound 0.65 does not. Since you cannot be confident the true rate meets the bar, decide by the cost of being wrong: for serious user harm, do not ship yet — improve the judge (raise TPR/TNR), label more test data to narrow the interval, or run more production traces; for a low-stakes feature where 0.65 is acceptable, ship and monitor. The interval width, not just the point estimate, determines whether you have enough evidence to act. (c) If `TPR + TNR − 1 < 0.05` (the judge is near chance), the correction blows up and is unreliable — raise an error and do not use the estimate; the code skips bootstrap iterations whose denominator falls below 0.05.
>
> **Why:** An imperfect judge biases the raw rate: false passes and missed passes pull it in opposite directions, and Rogan-Gladen removes that bias. Judge error mainly widens the confidence interval rather than shifting the corrected estimate; improving TPR narrows the interval most, and a wide interval across a shipping threshold is a stop sign.

### Question 31

A transition failure heatmap over an agent's failing traces uses four states: `ParseReq`, `GenArgs`, `ExecTool`, `HandleOut`. The column totals are `ExecTool = 12`, `GenArgs = 8`, `HandleOut = 7`; the `GenArgs` column splits into 3 failures arriving from `ParseReq` and 5 from `HandleOut`; the cell `GenArgs → ExecTool` is 12. (a) Define what rows and columns mean and interpret the `GenArgs → ExecTool = 12` cell. (b) Name the four stages of tool-call evaluation and give one concrete fix for each. (c) Explain why looking only at the `ExecTool` column total can mislead and whether the hotspot proves the previous state is the sole cause.

> [!success]- Show solution
> **Answer:** (a) Rows are the last successfully completed From State; columns are the In State where the first failure occurred; each cell counts traces whose first failure happened in the column state immediately after successful completion of the row state. `GenArgs → ExecTool = 12` is the most frequent transition to failure: the LLM generated arguments that passed schema validation but made the tool fail at execution (for example nonexistent property ID, unsupported SQL syntax). Isolate those 12 traces and review the `GenArgs` context alongside the `ExecTool` error payloads. (b) Stage 1 Tool Selection — wrong tool, hallucinated tool, or missing tool; fix by rewriting tool names/descriptions to be distinct and explicit. Stage 2 Argument Generation — schema/type violations or semantically wrong values; fix with JSON schema/Pydantic validation before execution and clearer parameter descriptions and examples. Stage 3 Tool Execution — runtime errors, timeouts, or silent empty results; fix by logging error payloads/tracebacks, validating data and runtime expectations, and handling empty results explicitly. Stage 4 Output Handling — misreading data, omitting critical details, or failing to integrate the result into the conversation; fix with semantic consistency checks (LLM judge or human review) and grounding/format requirements. (c) Column totals say `ExecTool` is the most frequent failing state overall, but that ranking can hide context: the same state may fail frequently after LLM-generated arguments yet succeed reliably after simpler direct inputs. Tracking the From State reveals the transition and context. The hotspot tells you where to begin investigating; it does not prove the previous state is solely at fault — the root cause could be in `GenArgs` or in `ExecTool` itself (for example the database uses a SQL dialect the agent's prompt never mentions).
>
> **Why:** Errors cascade in multi-step traces, so evaluating only the final output cannot distinguish wrong tool selection, bad arguments, execution errors, and output misinterpretation. Separating stages points to the right intervention, and the From→In transition view shows the context behind a hotspot.

### Question 32

A support agent fails only at turn 8 of a conversation: it forgets an earlier user constraint and contradicts itself. (a) Describe how to isolate whether this is a single-turn failure in disguise. (b) Define N−1 prefix replay and how you build that dataset. (c) Name the three causes of coherence failure and their distinct fixes. (d) Define perturbation testing and the brittleness score; compute the score for passing traces that each take `[1, 2, 5, 6, 9]` perturbations to fail.

> [!success]- Show solution
> **Answer:** (a) Take the failing turn and condense all relevant context into a single-turn prompt. If the agent still fails, it is a single-turn retrieval or grounding problem — debug it with single-turn methods. If it passes, the failure is genuinely about maintaining cross-turn context. (b) N−1 prefix replay truncates the conversation just before the failing turn and sends the N−1 prefix repeatedly across samples to measure how often the model retains versus drops the earlier constraint. Build a dataset of N−1 turn prefixes, extracted from real conversations or synthesized, to test short-term memory and consistency at scale; stratify conversations by length buckets such as 2–4, 5–9, and 10+ turns because failures often appear only as context accumulates. (c) Anchoring — the model commits to an early answer and refuses to revise; fix with prompts such as "before answering, reread all user constraints stated so far." Context truncation — the window overflowed or the app dropped earlier turns; fix architecturally with summarization or a memory system. Instruction drift — the model follows the system prompt early and gradually stops; fix by repeating key instructions periodically. (d) Perturbation testing starts from a passing trace, makes small naturalistic changes, and checks whether the agent still passes. Perturbations include changing the user's goal mid-conversation, adding ambiguity, and contradicting the agent. The brittleness score is the median number of perturbations needed to induce failure across passing traces; for `[1, 2, 5, 6, 9]` the median is 5. A median of 1 is fragile; compare scores across releases. These are realistic variations, distinct from worst-case adversarial optimization.
>
> **Why:** Many apparent multi-turn failures are single-turn problems in disguise, and real conversational failures often come from anchoring, truncation, or drift. N−1 replay and perturbation testing expose brittleness and memory limits without waiting for production failures.

### Question 33

A team plans to replace asynchronous LLM-as-judge sampling on 1%–5% of traffic with a synchronous LLM judge guardrail that runs before every output reaches the user, and it uses the unversioned alias `gpt-4o` as the CI judge. (a) Explain why the synchronous guardrail plan is risky and give the guardrail requirements plus three deterministic checks that work. (b) Name the two drivers of judge drift and the three practices that defend against it. (c) Name the three predefined responses when a guardrail fires.

> [!success]- Show solution
> **Answer:** (a) Guardrails run in the critical path before the user sees output, so they must be fast (milliseconds) with a very low false-positive rate (keep it below 1% on passing production traces). A 2–3 second LLM judge call adds latency users feel and an LLM judge firing on valid outputs looks like broken functionality — false positives are worse than no guardrail. Use cheap deterministic checks: regex filters (PII such as SSN or credit-card patterns), JSON schema validation of tool arguments, blocklist/allowlist string matches, length/format sanity checks, and lightweight parsers such as `sqlparse` or `ast.parse`. Set nonnegotiable safety/correctness thresholds before tuning quality preferences. Evals remain asynchronous on a sampled share (1%–5%) with corrected success rates and CI bounds. (b) Judge drift drivers: (1) provider updates to the judge model's underlying weights when using an unversioned alias; (2) criteria drift as the team's understanding of "correct" shifts with more production data, so labels reflect an older understanding. Defenses: pin exact model versions in both the agent and judge for CI and production (never aliases); revalidate regularly (every few weeks sample recent traces, get fresh human labels, recompute TPR/TNR and realign if either drops); reevaluate the judge after any model change. (c) Reject the output and return a safe fallback message; retry the LLM call; fall back to a simpler model or logic path. For example, regex catches SSN-like strings and rejects, or a SQL parser rejects invalid SQL, retries once, and asks the user to rephrase if the retry fails.
>
> **Why:** Critical-path latency and false-positive budgets rule out most LLM judges as guardrails; unversioned aliases can shift the agent and the evaluator overnight, and criteria drift degrades validation silently unless you revalidate with fresh human labels.

### Question 34

Your team reviews traces in a spreadsheet and only looks at thumbs-down or guardrail-flagged traces. (a) Design a human review queue using the recommended 50/30/20 blend, explain why each component matters, and say how you adjust when failures are rare (under 5%) versus common (over 20%). (b) A clustering run produces an "apologetic tone" cluster and a teammate declares it a failure mode. Describe the 20-trace confirmation protocol and the acceptance band, plus the validation floor for LLM-extracted clustering features. (c) Reviewers notice they judge the last 20 traces differently than the first 20. Name the phenomenon and why the review interface must allow editing past labels (EvalGen).

> [!success]- Show solution
> **Answer:** (a) Start with a 50% failure-driven / 30% uncertainty-sampled / 20% random blend. Failure-driven sampling pulls guardrail trips and thumbs-downs: high precision, low recall, fastest to find known failures, but it never surfaces subtle failures that slip past every signal. Uncertainty sampling targets traces where evaluators disagree, a judge's label flips across runs at temperature > 0, or some criteria pass while others fail; include at least one rule-based evaluator so the judge pool is not correlated and does not leave whole failure categories unsampled. Random sampling is the only unbiased estimate of overall quality and catches evaluator blind spots; never drop it. If failures are rare (<5%), weight more toward random and uncertainty because the failure queue exhausts quickly; if failures are common (>20%), weight more toward failure-driven. (b) A cluster is a hypothesis, not a failure mode. Read 20 traces from the candidate cluster carefully, define a testable criterion from the observations (for example "the agent misinterprets a neighborhood name as a city name"), and check whether that criterion holds for 70%–80% of the cluster. If it does, promote the pattern to a taxonomy failure mode; if not, the cluster is too heterogeneous — split and re-examine. If an LLM extracts features for clustering, validate extraction on a manually labeled set first; below 90% accuracy the clusters are unreliable, so fall back to rule-based extraction or manual labeling for the important features. (c) Criteria drift: reviewers refine what "correct" and "polish" mean as they see more data, revise prior judgments, and add unanticipated failure categories. If the interface cannot edit past labels or add categories midstream, the first 20 traces' labels silently disagree with the last 20 and corrupt the dataset; EvalGen-style interfaces support editable past labels, a rubric builder, binary feedback, open comments, and surfacing judge-disagreement traces by uncertainty sampling.
>
> **Why:** Failure-driven review alone overfits to known signals; random sampling anchors the overall quality picture, and uncertainty sampling finds borderline cases. Clusters only generate hypotheses until confirmed on real traces, and review interfaces must treat evaluation as an evolving process so criteria drift does not quietly spoil labels.

### Question 35

A support agent passes 72% of tasks and its LLM-judge evaluation costs \$0.02 per trace at 10,000 traces/day (\$200/day). A lead says "fine-tune the model first" and "put a faster model in front to save money." (a) Explain the top-down accuracy improvement ladder and when to use each rung. (b) Design a model cascade to reduce judge spend: define oracle and proxy, target agreement, the offline threshold calibration steps, and what happens if the confidence signal is uncalibrated. (c) Compute the daily cost when a \$0.002 proxy answers 75% of queries with confidence at or above the threshold and the rest escalate to the \$0.02 oracle (the escalated queries pay for both calls); compare to the \$200/day baseline. (d) Contrast cascading with routing and state RouteLLM's reported trade-off.

> [!success]- Show solution
> **Answer:** (a) Work top-down and exhaust cheaper rungs: prompt refinement is lowest effort (clarify specification errors, add a few targeted few-shot examples, personas, step-by-step only for non-reasoning models — reasoning models should tune their thinking budget instead); then architectural changes (task decomposition, RAG chunking/retrieval tuning/reranking, tool or ACI description redesign, self-consistency, a verification second LLM call, and guardrails) for medium effort; then automated prompt optimization such as DSPy with 50+ labeled examples once manual iteration plateaus; then parameter-efficient fine-tuning — LoRA/QLoRA with 50–200 high-quality examples on one GPU (QLoRA 4-bit can fine-tune a 70B model in 48 GB); then full or preference tuning such as DPO/KTO with 500+ examples or pairs for style, tone, or format issues; finally distillation and cascades for high-volume cost reduction with an oracle. Heavier techniques are harder to debug and maintain, so exhaust cheaper options first. (b) Oracle = the expensive best system (does not need to be perfect); proxy = the cheap model. Set a target agreement rate `r` (for example 0.95) between proxy and oracle. Offline calibration: run the proxy on all N held-out examples and record answer plus confidence; run the oracle on the same N and record answers; mark whether proxy and oracle answers match; sort examples by proxy confidence, highest first; walk down the sorted list tracking the match rate among the first i examples; set threshold `t` to the confidence score at the last position where the match rate is at least `r`. At runtime send each query to the proxy first; if confidence ≥ `t`, return the proxy answer; otherwise escalate to the oracle. If confidence does not separate correct from incorrect, no threshold meets the target, and the safe default is to route everything to the oracle — no savings, but nothing breaks. Logprobs work for classification (normalize `exp(logprob)`); verbalized confidence is much less reliable for open-ended outputs. When most queries (for example 70%–80%) are handled by the proxy alone, average latency also drops despite the escalated queries paying both calls. (c) Cost per trace = `0.75 × $0.002 + 0.25 × ($0.02 + $0.002) = $0.0015 + $0.0055 = $0.007`. Daily cost = `$0.007 × 10,000 = $70/day`, versus `$200/day` for running the oracle on everything — a `$130/day` saving, or 65%. (d) Routing puts a classifier up front that chooses which model handles each query; the cheap model is not tried first, so there is no cascade latency penalty, but misrouted queries get no second chance and the classifier must be reliable. Cascading is safer for ambiguous middle cases; some teams combine a router for obvious cases with a cascade for the rest. RouteLLM, an open-source router trained on Chatbot Arena preference data, achieved 85% cost reduction on MT-Bench while maintaining 95% of GPT-4 quality.
>
> **Why:** The effort ladder avoids costly, hard-to-maintain jumps; a cascade needs a validated confidence threshold, and its safe default protects quality at the cost of savings. Cascading checks every cheap answer for confidence, while routing commits up front, so each trades latency, reliability, and failure recoverability differently.
