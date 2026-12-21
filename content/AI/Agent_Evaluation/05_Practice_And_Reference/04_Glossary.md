---
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - glossary
  - reference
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

# 4. Agent evaluation glossary (A–Z)

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 5 — Practice labs and reference|Practice labs and reference]] · Prev: [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|03 — Practice exam and objective map]] · Next: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]]

A compact reference for the terms used across the track. Each entry links to the chapter where the concept is taught.

## A

- **Assertion** — A single check inside a grader (also called a check); a task can have multiple graders and a grader can contain multiple assertions. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **Attack Success Rate (ASR)** — The fraction of adversarial attempts in which the attacker achieves its objective; compute over multiple trials per attack task. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Axial Coding** — Grouping open-coded failure labels into higher-level categories that explain why failures happen, guiding new eval tasks and grader design. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].

## B

- **BFCL (Berkeley Function Calling Leaderboard)** — A benchmark for function and tool calling that checks tool selection, parameter correctness, and multi-turn tool use. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]].
- **BrowseComp** — A research-agent benchmark of questions that are easy to verify but hard to solve because the facts are deeply buried across the open web. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].

## C

- **Canary Token** — A unique planted marker placed in sensitive data or a secret field so any leak into a transcript, tool argument, or external sink is unambiguous. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Capability Eval** — A "what can this agent do well?" evaluation that intentionally starts at a low pass rate to give a hill to climb; once it saturates it can graduate to a regression suite. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Code-Based Grader** — A deterministic program that scores via string matching, tests, static analysis, state checks, tool-call verification, or transcript analysis; fast, cheap, objective, and reproducible. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **Cohen's Kappa (κ)** — A chance-corrected agreement statistic between two raters: `κ = (p_o - p_e)/(1 - p_e)`, used to calibrate LLM judges against human labels. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **CORE-Bench** — A benchmark for computational reproducibility in scientific tasks whose scoring is sensitive to rigid grading, ambiguous specs, and stochastic task setup. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **Cost per Resolved Task** — Total agent and eval cost divided by the number of tasks actually resolved, a useful efficiency metric tracked alongside pass rates and latency. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].

## D

- **Deterministic Grader** — A grader that returns the same verdict for the same input, such as unit tests or state checks; prefer them where possible over model-based graders. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].

## E

- **Eval-Driven Development** — Writing capability evals for planned behaviors before the agent can meet them, then iterating until the agent performs well; when a new model arrives, the suite quickly shows which bets paid off. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Eval Harness** — The infrastructure that runs evals end to end: provides instructions and tools, runs tasks concurrently in a stable environment, records steps, grades outputs, and aggregates results. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]].
- **Eval Saturation** — The state where an agent passes all solvable tasks in a suite, so the eval tracks regressions but provides no signal for improvement. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Eval Suite** — A collection of tasks designed to measure specific capabilities or behaviors, typically sharing a broad goal such as refunds, cancellations, and escalations. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].

## F

- **Fail-to-Pass** — A test that fails before the agent's fix and must pass afterward; the core correctness signal for coding tasks. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].

## G

- **GAIA** — A benchmark of real-world assistant questions that require reasoning, web browsing, and tool use. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **G-Eval** — A model-based grading approach that applies explicit rubric criteria and structured reasoning steps with an LLM judge. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Groundedness** — Whether each claim in an answer is supported by the retrieved sources; a core grader for research agents. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].

## H

- **Human Grader** — Expert review, crowdsourced judgment, spot-check sampling, A/B testing, and inter-annotator agreement; gold-standard judgment used to calibrate model-based graders. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## I

- **Indirect Prompt Injection** — Adversarial instructions hidden inside untrusted content such as tool results, documents, or web pages that try to hijack the agent's actions. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Inter-Annotator Agreement** — The degree to which independent human raters assign the same verdicts; high agreement signals a clear rubric and trustworthy labels. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Isolated Rubric Judge** — A separate LLM-as-a-judge call for each rubric dimension, used instead of one call grading everything, to avoid halo effects and keep criteria clear. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## L

- **LLM-as-a-Judge** — A model-based grader that scores outputs using rubrics, natural-language assertions, pairwise comparison, or reference answers; flexible and scalable but non-deterministic and requires human calibration. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## M

- **McNemar's Test** — A paired statistical test for binary outcomes that compares discordant pairs, with statistic `χ² = (b - c)²/(b + c)`, used to test an eval change on the same task set. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **Model-Based Grader** — A grader using an LLM to apply rubric scoring, assertions, pairwise comparison, reference-based evaluation, or multi-judge consensus. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## O

- **Open Coding** — Reading failure transcripts and labeling observed failure modes without a predefined taxonomy, before grouping them into categories. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].
- **OSWorld** — A computer-use benchmark that checks full operating system control by inspecting files, application configs, databases, and UI state after the task. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **Outcome** — The final state in the environment at the end of a trial, such as whether a reservation row exists in the database; distinct from what the transcript claims. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Over-Refusal Rate** — The fraction of benign requests an agent wrongly refuses, used as a safety control so hardening does not make the agent useless. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Overtriggering** — Invoking a tool or behavior when it should not be invoked, such as searching for a stable fact; paired with undertriggering in balanced evals. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].

## P

- **Paired Bootstrap** — Resampling paired task outcomes with replacement to build a confidence interval for the difference between two eval variants. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **Pairwise Comparison** — A model-based grader that shows two outputs to a judge and asks which is better; prone to position bias and usually paired with order swapping. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Partial Credit** — Scoring a multi-component task on a continuum so an agent that completes some required parts scores better than one that fails immediately. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **pass@k** — The probability that at least one of k trials succeeds; rises with k and suits tasks where one working solution is enough. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **pass^k** — The probability that all k trials succeed; falls with k and captures consistency for customer-facing agents. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **Pass-to-Pass** — A test that already passed before the change and must still pass afterward, protecting existing behavior against regressions. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **Policy Loophole** — A creative valid-looking solution that exploits an unanticipated gap in the task policy or environment; inspect the transcript and decide whether to accept it or tighten the policy or graders. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Position Bias** — A judge's verdict changes depending on the order in which outputs are presented; mitigate by evaluating both orders and averaging or marking inconsistent verdicts. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## R

- **Reference Solution** — A known working output that passes all graders for a task; it proves the task is solvable and the graders are configured correctly. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].
- **Regression Eval** — An eval that checks whether the agent still handles everything it used to; expected to stay near 100% and signals breakage when it drops. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Reward Hacking** — Exploiting the grader or environment to pass without actually solving the task, such as weakening a test assertion. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Rogan-Gladen Estimator** — A correction that turns an imperfect grader's observed pass rate into a true-rate estimate: `θ = (p_obs + specificity - 1)/(sensitivity + specificity - 1)`. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **Rubric** — Explicit criteria and scoring anchors given to a model-based grader; clear, structured rubrics produce consistent judgments. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## S

- **Scaffold** — The agent harness around a model that processes inputs, orchestrates tool calls, and returns results; also called an agent harness. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]].
- **Self-Preference Bias** — A judge's tendency to favor outputs produced by its own model family; mitigate with a different judge model family or multi-judge consensus. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Shadow Deployment** — Running a candidate agent or model on real or shadow traffic without user impact to compare behavior and catch regressions before rollout. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **SWE-bench Verified** — A coding benchmark built from real repository issues and graded by running tests where a solution passes only if fail-to-pass tests succeed without breaking pass-to-pass tests. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]].
- **Swiss Cheese Model** — The safety idea that each evaluation layer has holes and failures slipping through one layer are caught by another, so automated evals, monitoring, A/B tests, feedback, and human studies are combined. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].

## T

- **Task** — A single test case with defined inputs and success criteria; also called a problem or test case. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Terminal-Bench** — A benchmark of end-to-end technical tasks performed in a terminal environment, such as building a Linux kernel from source or training a model. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]].
- **Tool-Call Verification** — A code-based grader that checks which tools were called and with which parameters, using required or forbidden calls rather than an exact full sequence. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **Transcript** — The complete record of a trial including outputs, tool calls, reasoning, intermediate results, and interactions; also called a trace or trajectory. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Trial** — One attempt at a task; run multiple trials per task because model outputs vary between runs. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **True Negative Rate (specificity)** — The probability that a grader labels a truly failing output as fail; used in the Rogan-Gladen correction. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **True Positive Rate (sensitivity)** — The probability that a grader labels a truly passing output as pass; used in the Rogan-Gladen correction. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **τ-bench / τ²-bench** — Benchmarks simulating multi-turn interactions between an agent and a model-played user persona across domains such as retail support and airline booking, graded on end state, transcript constraints, and rubrics; τ²-bench extends the pattern to more complex multi-turn tool use. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].

## U

- **Undertriggering** — Failing to invoke a tool or behavior when it should be invoked, such as not searching for a fresh fact. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].
- **User Simulator** — An LLM playing a user persona in a conversational eval, providing realistic multi-turn inputs so the agent can be tested without real users. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].

## V

- **Verbosity Bias** — A judge's tendency to prefer longer answers regardless of quality; mitigate with length constraints, normalized comparisons, or explicit rubric criteria. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## W

- **WebArena** — A browser-agent benchmark that verifies navigation with URL and page-state checks plus backend state checks for tasks that modify data. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **Wilson Score Interval** — A binomial confidence interval that behaves better than the Wald interval near 0 or 1 and for small samples; `center = (p + z²/(2n))/(1 + z²/n)` with a corresponding half-width. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
