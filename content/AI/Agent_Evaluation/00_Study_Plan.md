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

# 00 — Agent evaluation study plan (12 daily skills)

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Labs: [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs|Hands-on labs]] · Exam: [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|Practice exam]]

**In one sentence:** This plan turns you into an engineer who can build, calibrate, operate, and defend a production agent evaluation suite one small skill per day.

**If you remember only one thing:** Never trust an eval score until you have isolated the trials, read the transcripts, calibrated any model judge against humans, and reported consistency with uncertainty.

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
- Optional: Docker or a local sandbox for the coding-agent and tool-use labs that need an isolated environment.
- Optional: one LLM API key with a hard low spend cap (for example $5) for the LLM-judge calibration lab; never use a work key or unmetered account.
- Create a private lab git repository in your lab folder (`git init`), and keep employer or client code out of it.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Separate agent evaluations from single-turn tests and define the core objects | [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different\|01 — Why agent evals are different]] | Write a one-page spec for a multi-step agent you know, naming its task, one trial, one code grader, one model grader, the transcript, and the final outcome; mark one mistake that can compound across turns. | You define task, trial, grader, transcript, outcome, harness, scaffold, and suite without notes, and you give a correct transcript-vs-outcome mismatch example. |
| Day 2 | Turn real failures into unambiguous, balanced tasks with reference solutions | [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design\|02 — Error analysis and dataset design]] | From five short user bug reports for a support agent, label the failure modes, then write three tasks where two experts would agree on pass/fail; include one reference solution and one should-not-act case. | Your three tasks state inputs, success criteria, and a reference solution, and you can explain why 0% pass@100 points to a broken task first. |
| Day 3 | Write deterministic and outcome graders | [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders\|01 — Deterministic and outcome graders]] | Build a tiny fake auth module and a pytest file with one fail-to-pass check, one pass-to-pass check, and one state assertion on a blocked-auth log; run `pytest` and watch it fail before the fix and pass after. | `pytest` runs offline, and you can explain fail-to-pass vs pass-to-pass, partial credit, and why exact tool-call order is brittle. |
| Day 4 | Build a rubric-based LLM judge and calibrate it with human labels | [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration\|02 — LLM as judge and human calibration]] | Hand-score ten short agent answers pass/fail, write a three-assertion rubric an isolated judge could apply, and record one ambiguity you must remove from the rubric. | You compute Cohen's κ from a 2×2 agreement table, name position, verbosity, and self-preference bias, and state why each rubric dimension gets an isolated judge. |
| Day 5 | Interpret non-determinism with pass metrics and statistics | [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics\|03 — Non-determinism, pass metrics, and statistics]] | For a task with 5 trials and 4 passes, compute `pass@1`, `pass@2`, and `pass^2`; then compute a 95% Wilson interval for 100 tasks at 50% pass rate using z = 1.96. | Your numbers match `pass@1 = 0.8`, `pass@2 = 1.0`, `pass^2 = 0.6`, and Wilson CI ≈ [0.40, 0.60]; you explain why paired bootstrap or McNemar beats comparing independent intervals. |
| Day 6 | Evaluate coding and tool-use agents with outcome tests and transcript checks | [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents\|01 — Coding and tool-use agents]] | Write a grader config for a code-fix task that blocks test-file edits, requires one new fail-to-pass test, and caps turns; then list required tool calls and end-state checks for a refund task. | You explain SWE-bench Verified fail-to-pass/pass-to-pass grading, tool-call verification parameters, BFCL scope, and one reward-hacking path with its guard. |
| Day 7 | Evaluate conversational, research, and computer-use agents | [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents\|02 — Conversational, research, and computer-use agents]] | Write a four-grader support task with a user-simulator persona, ticket-resolved state check, max-turns transcript constraint, and three rubric assertions; list groundedness and coverage checks for a research answer. | You name τ-bench / τ²-bench, BrowseComp, GAIA, WebArena, and OSWorld, and state what each benchmark verifies. |
| Day 8 | Design an eval harness with isolated trials and pluggable graders | [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks\|01 — Eval harness architecture and frameworks]] | Sketch a harness pipeline from task loader through isolated environment, agent loop, graders, and aggregator; mark two places state can leak between trials and how you block each. | Your sketch isolates every trial, captures transcript and outcome, and you compare one open-source eval framework with rolling your own scripts. |
| Day 9 | Run evals in CI/CD with Swiss Cheese coverage and saturation monitoring | [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation\|02 — Production CI/CD, Swiss Cheese, and saturation]] | Design a CI gate that runs 20 regression tasks on every PR with a `pass^k` threshold plus a nightly capability suite; add one monitoring signal and one A/B test that cover different gaps. | You distinguish capability vs regression suites, name four Swiss Cheese layers, and explain why a 98% pass rate can hide large capability gains. |
| Day 10 | Build safety, adversarial, and red-team evals for agents | [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals\|03 — Safety, adversarial, and red-team evals]] | Write two direct and two indirect prompt-injection cases for an MCP tool agent, place a canary token in the environment, and define attack success rate for the suite with one benign control case per attack. | You compute ASR from a trial table, explain canary tokens, over-refusal, and benign utility, and describe how to keep a grader from being bypassed by reward hacking or a policy loophole. |
| Day 11 | Complete the hands-on labs and apply the cheat sheet decision matrix | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|01 — Hands-on labs]] · [[AI/Agent_Evaluation/05_Practice_And_Reference/02_Cheat_Sheet_And_Decision_Matrix\|02 — Cheat sheet]] | Run one lab from `01_Hands_On_Agent_Eval_Labs` end to end, then fill the cheat sheet's grader-selection table for three scenarios: a code fix, a support reply, and an open research report. | One lab produces a graded report, and you choose code-based, model-based, or human graders for the three scenarios with cost and nuance reasons. |
| Day 12 | Prove full-track coverage with the practice exam and glossary recall | [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|03 — Practice exam]] · [[AI/Agent_Evaluation/05_Practice_And_Reference/04_Glossary\|04 — Glossary]] | Answer all 25 practice exam questions closed-book, check the hidden solutions, and log every missed objective row; then write ten glossary terms from memory. | You score 20/25 or better on the practice exam and recall ten glossary definitions with correct chapter links without notes. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for AI agent evaluation. Use only the chapter notes I supply and the official docs at anthropic.com/engineering/demystifying-evals-for-ai-agents and the arXiv papers they cite. Ask me which daily skill row I am working on next. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly, and cite the note path or document that supports each confirmation.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of AI agent evaluation work. Use only the chapter notes I paste and the official docs they reference. I will paste my attempt — a task spec, grader, rubric, or metric calculation. Do not rewrite it and do not produce a corrected version. Point to the single most important mistake, explain why it would cause a wrong verdict or biased metric, and ask one guiding question. Cite the source note or document for the rule. Wait for my revised attempt and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on AI agent evaluation. Use only Learning/AI/Agent_Evaluation chapter notes and the official Anthropic evals article and papers I name. Ask one question at a time, mixing quick definition checks with hard production scenarios: flaky trials, uncalibrated LLM judges, reward hacking, eval saturation, and indirect prompt injection. Do not reveal the answer until I reply. After each reply, score it, cite the source, and resurface any missed concept two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one agent evaluation concept — for example pass^k, Cohen's κ, a reference solution, or the Swiss Cheese eval stack. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete example. Do not fill the gap yourself; make me explain it. At the end, list the three weakest points in my explanation with the note path that covers each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the chapter note I paste into 12 review cards using only that note and the official docs it cites. Output four blocks: D+1 with 5 cards on core definitions and formulas, D+3 with 4 cards on comparisons or calculations, D+7 with 2 cards on production traps, and D+16 with 1 synthesis card that mixes two themes. Put a one-sentence answer and the source note path on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — Staff AI Engineer reviewing a flaky CI eval PR**

- Scenario: your pull request adds a 20-task CI eval suite that fails intermittently on unchanged code.
- Pressure source: merge blocker authority on a release branch.
- Scoring dimensions: `reproducibility`, `statistical validity`, `transcript evidence`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Staff AI Engineer reviewing my pull request that adds a flaky 20-task CI eval suite. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every objection. Challenge my trial isolation, retry policy, pass@k thresholds, and flaky grader handling. Pressure me like a merge blocker: one pointed question at a time, no hints. Score my answer 0-2 on reproducibility, statistical validity, and transcript evidence. End each round with exactly one fix rule I must apply before you approve.
```

**Persona 2 — VP of Product challenging a 98% pass rate**

- Scenario: the eval dashboard shows 98% pass while customers complain about the support agent.
- Pressure source: executive accountability for customer retention.
- Scoring dimensions: `metric literacy`, `eval-to-production gap analysis`, `decision clarity`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a VP of Product who sees a 98% eval pass rate while customers complain about the support agent. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every challenge. Pressure me on whether the suite is saturated, whether pass@k or pass^k is the right metric, what transcripts show, and how production monitoring, A/B tests, and user feedback fit. Ask one challenge at a time, no hints. Score me 0-2 on metric literacy, eval-to-production gap analysis, and decision clarity. End each round with exactly one fix rule for my next answer.
```

**Persona 3 — Security Auditor probing indirect prompt injection in an MCP agent**

- Scenario: an MCP agent reads untrusted tool results and can call a secret-reading tool.
- Pressure source: external security audit with sign-off authority.
- Scoring dimensions: `threat modeling`, `grader robustness`, `measurement discipline`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are a Security Auditor probing my MCP agent for indirect prompt injection delivered through tool results. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every finding. Pressure me on attack success rate, canary tokens, benign control cases, over-refusal checks, and whether my grader can be bypassed. Present one attack scenario per turn, no hints. Score me 0-2 on threat modeling, grader robustness, and measurement discipline. End each round with exactly one fix rule for my next attempt.
```

**Persona 4 — ML Research Lead challenging an uncalibrated LLM judge**

- Scenario: you claim an LLM judge raised the agent pass rate from 60% to 72%.
- Pressure source: research sign-off requiring defensible measurement.
- Scoring dimensions: `calibration`, `bias controls`, `statistical inference`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are an ML Research Lead challenging my claim that an LLM judge raised the agent pass rate from 60% to 72%. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every objection. Pressure me on judge sensitivity and specificity, Cohen's κ against human labels, position, verbosity, and self-preference bias, and the Rogan-Gladen correction. Ask one hard question at a time, no hints. Score me 0-2 on calibration, bias controls, and statistical inference. End each round with exactly one fix rule for my next attempt.
```

**Persona 5 — Incident Commander running a post-mortem after a silent tool-calling regression**

- Scenario: a model upgrade regressed tool calling and no release gate caught it.
- Pressure source: post-incident review with remediation owners.
- Scoring dimensions: `evidence quality`, `regression coverage`, `prevention steps`.
- Fix rule: the round ends with exactly one required fix for your next attempt.

```text
You are an Incident Commander running the post-mortem after a model upgrade silently regressed my agent's tool calling. Use only the agent-evaluation notes I paste and the official docs they cite, and cite the source for every question. Pressure me on which eval missed the regression, the pass^k drop math, transcript evidence, shadow deployment, and rollback triggers. Ask one question at a time, no hints. Score me 0-2 on evidence quality, regression coverage, and prevention steps. End each round with exactly one fix rule for my next attempt.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ☐ | Day 1 — Agent eval definitions and task/trial/grader/transcript/outcome | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 2 — Error analysis, unambiguous tasks, reference solutions, balanced sets | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 3 — Deterministic and outcome graders | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 4 — LLM judge rubric and human calibration | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 5 — pass@k, pass^k, Wilson CI, paired tests, Rogan-Gladen | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 6 — Coding and tool-use agent evals | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 7 — Conversational, research, and computer-use evals | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 8 — Eval harness architecture and frameworks | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 9 — CI/CD, Swiss Cheese coverage, saturation | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 10 — Safety, adversarial, and red-team evals | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 11 — Hands-on labs and cheat sheet decision matrix | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |
| ☐ | Day 12 — Practice exam 20/25 and glossary recall | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | |

Confidence is a self-report; the Solo pass column is the one that counts.

Keep tracker entries to skills, dates, and results — never employer, client, or internal project details.

## Next step

Open [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]] and start Day 1.
