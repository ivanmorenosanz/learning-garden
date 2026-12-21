---
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - study-plan
  - learning-path
created: 2026-12-21
updated: 2026-12-21
source:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://www.anthropic.com/research/statistical-approach-to-model-evals
  - https://arxiv.org/abs/2306.05685
  - https://arxiv.org/abs/2406.12045
  - https://arxiv.org/abs/2310.06770
  - https://arxiv.org/abs/2311.12983
  - https://arxiv.org/abs/2307.13854
  - https://arxiv.org/abs/2404.07972
  - https://arxiv.org/abs/2504.12516
  - https://arxiv.org/abs/2409.11363
  - https://inspect.aisi.org.uk/
---

# 00 — Agent evaluation study plan (16 daily skills)

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Labs: [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs|Hands-on labs]] · Exam: [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|Practice exam]]

**In one sentence:** This plan turns you into an engineer who can bridge the Three Gulfs, run error analysis, build and calibrate graders, read traces, defend production with CI/CD and Swiss Cheese layers, and systematically improve an agent — one small skill per day.

**If you remember only one thing:** Never trust an eval score until you have diagnosed the gulf, read the transcripts, isolated the trials, calibrated any model judge against humans, and reported consistency with uncertainty.

## How to use this plan

- Do one row of the daily skill ladder per session, in order; each row is one named, verifiable skill.
- Start with the 10–20 minute try-it-first cold drill, notes and AI closed, and produce its concrete artifact before reading the chapter or running the lab.
- Read the linked chapter(s) and complete the linked lab only after your cold-drill attempt; then use a Topic AI tutor prompt for feedback.
- Finish with the Solo pass check with notes and AI closed; tick the tracker and schedule the D+1, D+3, D+7, and D+16 review dates.
- If the Solo pass check fails, repeat the cold drill the next session before advancing to the next day.

## Setup checklist

- Python 3.11 or newer; verify with `python3 --version`.
- Create and activate a virtual environment in your lab folder: `python3 -m venv .venv && source .venv/bin/activate`.
- Install the test runner: `pip install pytest`.
- Optional: Docker or a local sandbox for the coding-agent, tool-use, and trace-review labs that need an isolated environment.
- Optional: one LLM API key with a hard low spend cap (for example $5) for the LLM-judge calibration lab; never use a work key or unmetered account.
- Optional: a small JSON/JSONL trace sample and a spreadsheet or review UI for the trace EDA and human-review labs.
- Create a private lab git repository in your lab folder (`git init`), and keep employer or client code out of it.

## Daily skill ladder

| Day    | Daily skill                                                                            | Read / lab                                                                                                                                               | -------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------ |                                                                                                                                                        | Try-it-first cold drill (10–20 min)                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Solo pass check (notes & AI closed)                                                                                                                                                                                        Low to moderate<errorChunk>Connection error.<br>more message: Failed to fetch</errorChunk>                               |
| ------ | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Day 1  | Diagnose failures with the Three Gulfs and the Analyze–Measure–Improve lifecycle       | [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different\|01 — Why agent evals are different]]                                                                                                                                                   | Take a support agent you know and write three failing scenarios; label each as Gulf of Comprehension, Specification, or Generalization, and write the next action for each (read more traces, clarify the prompt, or measure the failure rate).                                         | You define the Three Gulfs and the three lifecycle stages without notes, and correctly classify three fresh failure examples with one next action each.                                                 |
| Day 2  | Run error analysis from dimensions and tuples to a failure taxonomy                    | [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design\|02 — Error analysis and dataset design]]                                                                                                                                           | Define three dimensions (feature, client persona, scenario type), write three tuples, convert them into realistic queries, and draft one open code plus one axial category for a sample trace.                                                                                          | You define open coding, axial coding, theoretical saturation, and the first-failure convention, and you produce a dimensions → tuples → queries chain with three tuples.                                |
| Day 3  | Align annotators and measure agreement with chance-corrected statistics                | [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment\|03 — Collaborative evaluation and alignment]]                                                                                                                                 | Two annotators label 100 items and agree on 85; both pass 80. Build the 2×2 table (75 both-pass, 10 A-pass/B-fail, 5 A-fail/B-pass, 10 both-fail), compute Po, Pe, and Cohen's κ, and state whether the labels clear a κ ≥ 0.6 bar.                                                     | You compute Po = 0.85, Pe = 0.71, and κ ≈ 0.48, explain why 85% agreement misleads, and name one alignment-session fix plus the synthetic-annotator collusion warning.                                  |
| Day 4  | Write deterministic and outcome graders that resist brittle paths                      | [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders\|01 — Deterministic and outcome graders]]                                                                                                                                   | Build a tiny fake auth module and a pytest file with one fail-to-pass check, one pass-to-pass check, and one state assertion on a blocked-auth log; run `pytest` and watch it fail before the fix and pass after.                                                                       | `pytest` runs offline, and you distinguish outcome vs transcript grading, fail-to-pass vs pass-to-pass, reference-based vs reference-free, and explain why exact tool-call order is brittle.            |
| Day 5  | Build an LLM judge prompt and validate it on disjoint Train/Dev/Test splits            | [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration\|02 — LLM as judge and human calibration]]                                                                                                                                 | Take one failure mode, write a Pass/Fail rubric with two few-shot examples and a JSON schema, then split 20 labeled traces into Train/Dev/Test; given 50 human Pass and 50 human Fail examples, the judge calls 45/50 Passes correctly and 40/50 Fails correctly — compute TPR and TNR. | You name the four judge prompt components, compute TPR = 0.90 and TNR = 0.80, explain why Train/Dev/Test stay disjoint, and explain why κ is the wrong primary metric for judge validation.             |
| Day 6  | Report pass metrics, intervals, and imperfect-judge corrections honestly               | [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics\|03 — Non-determinism, pass metrics, and statistics]]                                                                                                             | For a task with 5 trials and 4 passes, compute `pass@2` and `pass^2`; then apply Rogan-Gladen with p_obs = 0.70, TPR = 0.90, TNR = 0.80, and state whether θ̂ meets a 0.75 shipping bar.                                                                                                | Your numbers match `pass@2 = 1.0`, `pass^2 = 0.6`, and θ̂ ≈ 0.714, and you state that 0.714 misses the 0.75 bar; you explain the 2.5th–97.5th bootstrap percentiles and why a wide CI blocks shipping.  |
| Day 7  | Evaluate coding and tool-use agents beyond the final answer                            | [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents\|01 — Coding and tool-use agents]]                                                                                                                                           | Write a grader config for a code-fix task that blocks test-file edits, requires one new fail-to-pass test, and caps turns; then sketch the four-stage tool evaluation for a refund task and label one transition failure in a heatmap.                                                  | You explain SWE-bench Verified and Terminal-Bench grading, the four tool-evaluation stages, the `GenArgs→ExecTool` heatmap hotspot, and one reward-hacking guard.                                       |
| Day 8  | Evaluate multi-turn conversations, RAG, and research or computer-use agents            | [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents\|02 — Conversational, research, and computer-use agents]]                                                                                               | Take a 4-turn conversation that fails at turn 4, build the N−1 prefix for replay, and write one naturalistic perturbation plus a brittleness-score definition; list one retrieval metric for a factoid query and one for a multi-hop query.                                             | You define session vs turn level, anchoring vs context truncation vs instruction drift, N−1 prefix replay, brittleness score, context swapping, and name τ-bench, BrowseComp, WebArena, and OSWorld.    |
| Day 9  | Design an eval harness with isolated trials and pluggable graders                      | [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks\|01 — Eval harness architecture and frameworks]]                                                                                                                | Sketch a harness pipeline from task loader through isolated environment, agent loop, graders, and aggregator; mark two places state can leak between trials and how you block each.                                                                                                     | Your sketch isolates every trial, captures transcript and outcome, and you compare one open-source eval framework with rolling your own scripts.                                                        |
| Day 10 | Gate deployments with CI/CD, golden sets, guardrails, and judge-drift checks           | [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation\|02 — Production CI/CD, Swiss Cheese, and saturation]]                                                                                                      | Write a golden-dataset plan: 20–50 examples, a pinned judge model version, one LLM-judge check, one code check, and one guardrail with a false-positive target; list the three judge-drift defenses.                                                                                    | You explain golden set vs capability suite, CI smoke-test semantics, guardrails vs async evals, judge drift's two drivers, and the three defenses (pin versions, revalidate, rerun after model change). |
| Day 11 | Red-team tool-using agents for injection, escalation, and reward hacking               | [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals\|03 — Safety, adversarial, and red-team evals]]                                                                                                                    | Write two direct and two indirect prompt-injection cases for an MCP tool agent, place a canary token in the environment, and compute attack success rate from a trial table while adding one benign control case per attack.                                                            | You compute ASR from a trial table, explain canary tokens, over-refusal, privilege escalation, and one grader-hardening step against reward hacking or a policy loophole.                               |
| Day 12 | Build human review interfaces, sample traces, and separate clusters from failure modes | [[AI/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA\|04 — Human review interfaces and trace EDA]]                                                                                                                      | Choose the review-queue blend for a 1% failure rate and a 25% failure rate using 50% failure-driven / 30% uncertainty / 20% random as the baseline; then take one cluster label and write the 20-trace confirmation criterion at 70%–80%.                                               | You justify the 50/30/20 blend, why random sampling cannot be dropped, why cluster ≠ failure mode, the 20-trace and 70%–80% confirmation rule, and EvalGen criteria drift.                              |
| Day 13 | Climb the accuracy and cost ladder with model cascades and routing                     | [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents\|05 — Systematically improving AI agents]]                                                                                                                            | Order the accuracy improvement ladder from prompt refinement to fine-tuning, then compute cascade cost for 10,000 traces/day when a $0.002 proxy handles 75% of queries and a $0.02 oracle handles the rest (including the proxy call on escalated queries).                            | You order the accuracy ladder, explain cascade offline threshold calibration and the safe default, and compute $0.007 per trace, $70/day, and 65% savings versus the $200/day oracle baseline.          |
| Day 14 | Complete hands-on labs 1–4                                                             | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|01 — Hands-on agent eval labs (Labs 1–4)]]                                                                                                                                       | Start Lab 1: run error analysis on the sample traces and produce a failure taxonomy with prevalence counts; then outline the Lab 2 isolated-harness test plan and one pytest grader.                                                                                                    | Labs 1–4 run end to end and each produces its report: a labeled taxonomy, a graded isolated harness, a calibrated judge with TPR/TNR, and `pass@k` / `pass^k` with a paired bootstrap interval.         |
| Day 15 | Complete hands-on labs 5–7 and apply the cheat sheet decision matrix                   | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|01 — Hands-on agent eval labs (Labs 5–7)]] · [[AI/Agent_Evaluation/05_Practice_And_Reference/02_Cheat_Sheet_And_Decision_Matrix\|02 — Cheat sheet and decision matrix]] | Start Lab 5: run the CI regression gate and prompt-injection check on the sample suite; then fill the cheat sheet's grader and metric table for three scenarios: a code fix, a support reply, and an open research report.                                                              | Labs 5–7 run end to end, and you choose graders, metrics, trial counts, and one improvement strategy for those three scenarios with reasons.                                                            |
| Day 16 | Prove full-track coverage with the 35-question exam and glossary recall                | [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|03 — Practice exam and objective map]] · [[AI/Agent_Evaluation/05_Practice_And_Reference/04_Glossary\|04 — Glossary]]                                            | Answer all 35 practice exam questions closed-book, check the hidden solutions, and log every missed objective row; then write twelve glossary terms and their chapter links from memory.                                                                                                | You score 28/35 or better on the practice exam and recall twelve glossary definitions with correct chapter links without notes.                                                                         |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for AI agent evaluation. Use only the chapter notes I supply and the official docs they cite (Anthropic's Demystifying Evals for AI Agents, the Inspect docs, and Evals for AI Engineers by Shankar and Husain). Ask me which daily skill row I am working on next. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly, and cite the note path or document that supports each confirmation.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of AI agent evaluation work. Use only the chapter notes I paste and the official docs they reference. I will paste my attempt — a task spec, three-gulf diagnosis, grader, rubric, alignment plan, or metric calculation. Do not rewrite it and do not produce a corrected version. Point to the single most important mistake, explain why it would cause a wrong verdict, biased metric, or wasted evaluator, and ask one guiding question. Cite the source note or document for the rule. Wait for my revised attempt and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on AI agent evaluation. Use only Learning/AI/Agent_Evaluation chapter notes and the official Anthropic evals article and papers I name. Ask one question at a time, mixing quick definition checks with hard production scenarios: Three Gulfs diagnosis, dimensions and tuples, alignment sessions and Cohen's kappa, synthetic-annotator collusion, TPR and TNR on judge splits, Rogan-Gladen correction, transition failure heatmaps, N-1 prefix replay, guardrails versus evals, judge drift, trace sampling blends, model cascades, reward hacking, eval saturation, and indirect prompt injection. Do not reveal the answer until I reply. After each reply, score it, cite the source, and resurface any missed concept two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one agent evaluation concept — for example the Three Gulfs, the Analyze-Measure-Improve lifecycle, Cohen's kappa, the Rogan-Gladen correction, a transition failure heatmap, pass^k, or a model cascade. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete example. Do not fill the gap yourself; make me explain it. At the end, list the three weakest points in my explanation with the note path that covers each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the chapter note I paste into 12 review cards using only that note and the official docs it cites. Output four blocks: D+1 with 5 cards on core definitions and formulas, D+3 with 4 cards on comparisons or calculations, D+7 with 2 cards on production traps, and D+16 with 1 synthesis card that mixes two themes. Put a one-sentence answer and the source note path on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — Staff AI Engineer challenging a model cascade threshold and flaky CI eval PR**

- Scenario: you propose routing 75% of 10,000 daily judge calls to a cheaper proxy at a 95% agreement target to cut cost, and your PR adds a 20-task CI suite that fails intermittently on unchanged code.
- Pressure source: merge blocker authority on a release branch.
- Scoring dimensions: `cascade calibration`, `statistical validity`, `transcript evidence`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Staff AI Engineer reviewing my proposal to route judge calls through a cheaper model at a 95% agreement target, plus my pull request that adds a flaky 20-task CI eval suite. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every objection. Challenge my offline threshold calibration, confidence score reliability, the safe default when calibration fails, trial isolation, retry policy, pass@k thresholds, and flaky grader handling. Pressure me like a merge blocker: one pointed question at a time, no hints. Score my answer 0-2 on cascade calibration, statistical validity, and transcript evidence. End each round with exactly one fix rule I must apply before you approve.
```

**Persona 2 — VP of Product challenging a 98% pass rate**

- Scenario: the eval dashboard shows 98% pass while customers complain about the support agent.
- Pressure source: executive accountability for customer retention.
- Scoring dimensions: `metric literacy`, `gulf diagnosis`, `decision clarity`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a VP of Product who sees a 98% eval pass rate while customers complain about the support agent. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every challenge. Pressure me on whether the suite is saturated, whether pass@k or pass^k is the right metric, whether the failure is a gulf of comprehension, specification, or generalization, what transcripts show, and how production monitoring, A/B tests, and user feedback fit. Ask one challenge at a time, no hints. Score me 0-2 on metric literacy, gulf diagnosis, and decision clarity. End each round with exactly one fix rule for my next answer.
```

**Persona 3 — Security Auditor probing indirect prompt injection in an MCP agent**

- Scenario: an MCP agent reads untrusted tool results and can call a secret-reading tool.
- Pressure source: external security audit with sign-off authority.
- Scoring dimensions: `threat modeling`, `grader robustness`, `measurement discipline`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Security Auditor probing my MCP agent for indirect prompt injection delivered through tool results. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every finding. Pressure me on attack success rate, canary tokens, benign control cases, over-refusal checks, privilege escalation, guardrail versus async eval placement, and whether my grader can be bypassed. Present one attack scenario per turn, no hints. Score me 0-2 on threat modeling, grader robustness, and measurement discipline. End each round with exactly one fix rule for my next attempt.
```

**Persona 4 — Alignment-session facilitator challenging synthetic-annotator collusion**

- Scenario: two annotators report 92% raw agreement and Cohen's κ = 0.78 on a new criterion, but both pre-labeled with the same LLM; a separate tone criterion sits at κ = 0.48, and the annotators argue about whether past labels "should have been" Pass.
- Pressure source: gold-standard dataset sign-off before you validate the next LLM judge.
- Scoring dimensions: `annotation independence`, `agreement statistics`, `rubric refinement`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are the alignment-session facilitator reviewing my annotation process. Two annotators report high agreement because both used the same LLM to pre-label, one criterion is at Cohen's kappa 0.48, and the session is turning into an argument about past labels. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every objection. Challenge independent annotation discipline, why synthetic-annotator collusion inflates kappa, how I run the session one criterion at a time, why raw percentage agreement misleads, and whether the rubric or the annotators need work. Ask one hard question at a time, no hints. Score me 0-2 on annotation independence, agreement statistics, and rubric refinement. End each round with exactly one fix rule for my next attempt.
```

**Persona 5 — Incident Commander running a post-mortem after a silent tool-calling regression**

- Scenario: a model upgrade regressed tool calling after an unversioned alias swap, and judge drift hid the drop; no release gate caught it.
- Pressure source: post-incident review with remediation owners.
- Scoring dimensions: `evidence quality`, `regression coverage`, `prevention steps`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are an Incident Commander running the post-mortem after a model upgrade silently regressed my agent's tool calling while judge drift masked the change. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every question. Pressure me on which eval missed the regression, golden-dataset gaps, pinned model versions in the agent and judge, the pass^k drop math, transcript evidence, shadow deployment, and rollback triggers. Ask one question at a time, no hints. Score me 0-2 on evidence quality, regression coverage, and prevention steps. End each round with exactly one fix rule for my next attempt.
```

## Progress and spaced-review tracker

| [ ] | Daily skill                                                      | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | ---------------------------------------------------------------- | ---------- | --------- | --- | --- | --- | ---- | -------------- |
| ☐   | Day 1 — Three Gulfs and Analyze–Measure–Improve lifecycle        | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 2 — Error analysis, dimensions and tuples, failure taxonomy  | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 3 — Collaborative alignment and chance-corrected agreement   | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 4 — Deterministic and outcome graders                        | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 5 — LLM judge prompt, Train/Dev/Test split, TPR/TNR          | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 6 — pass@k, pass^k, Wilson CI, paired tests, Rogan-Gladen    | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 7 — Coding and tool-use agent evals                          | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 8 — Multi-turn, RAG, research, and computer-use evals        | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 9 — Eval harness architecture and frameworks                 | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 10 — CI/CD, golden sets, guardrails, judge drift, saturation | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 11 — Safety, adversarial, and red-team evals                 | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 12 — Human review interfaces, sampling, trace EDA            | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 13 — Accuracy ladder, model cascade, RouteLLM, cost controls | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 14 — Hands-on labs 1–4                                       | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 15 — Hands-on labs 5–7 and cheat sheet decision matrix       | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |
| ☐   | Day 16 — Practice exam 28/35 and glossary recall                 | ☐          | ☐         | ☐   | ☐   | ☐   | ☐    |                |

Confidence is a self-report; the Solo pass column is the one that counts.

Keep tracker entries to skills, dates, and results — never employer, client, or internal project details.

## Next step

Open [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]] and start Day 1.
