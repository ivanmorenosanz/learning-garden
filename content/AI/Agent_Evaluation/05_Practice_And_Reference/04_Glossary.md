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

# 4. Agent evaluation glossary (A–Z)

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 5 — Practice labs and reference|Practice labs and reference]] · Prev: [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|03 — Practice exam and objective map]] · Next: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]]

A compact reference for the 100+ terms used across the track, synthesizing Anthropic's *Demystifying Evals for AI Agents* and Shankar and Husain's *Evals for AI Engineers*. Each entry links to the chapter where the concept is taught.

## A

- **Absolute Evaluation** — The "is this system good enough to ship?" evaluation question, answered with reference-based or reference-free criteria. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Alignment Session** — A structured discussion where annotators review disagreements one criterion at a time to improve the rubric, not to argue about past labels. See [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].
- **Analyze–Measure–Improve Lifecycle** — Iterative framework: analyze traces to identify failure modes, measure them with automated evaluators, and improve based on which gulf the evidence reveals. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Anchor Traces** — A fixed set of 10–15 traces labeled at project start and periodically relabeled to detect temporal drift in annotator standards. See [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].
- **Assertion** — A single check inside a grader (also called a check); a task can have multiple graders and a grader can contain multiple assertions. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **Attack Success Rate (ASR)** — The fraction of adversarial attempts in which the attacker achieves its objective; compute over multiple trials per attack task. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Axial Coding** — Grouping open-coded failure labels into higher-level categories that explain why failures happen, guiding new eval tasks and grader design. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].

## B

- **Benevolent Dictator** — A single principal domain expert whose judgment is the definitive "ground truth" when the domain is narrow, criteria are clear, and labeling volume is manageable. See [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].
- **BFCL (Berkeley Function Calling Leaderboard)** — A benchmark for function and tool calling that checks tool selection, parameter correctness, and multi-turn tool use. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]].
- **Brittleness Score** — The median number of perturbations needed to make an agent fail on passing traces; lower is more fragile. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **BrowseComp** — A research-agent benchmark of questions that are easy to verify but hard to solve because the facts are deeply buried across the open web. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].

## C

- **Canary Token** — A unique planted marker placed in sensitive data or a secret field so any leak into a transcript, tool argument, or external sink is unambiguous. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Capability Eval** — A "what can this agent do well?" evaluation that intentionally starts at a low pass rate to give a hill to climb; once it saturates it can graduate to a regression suite. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Code-Based Grader** — A deterministic program that scores via string matching, tests, static analysis, state checks, tool-call verification, or transcript analysis; fast, cheap, objective, and reproducible. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **Cohen's Kappa (κ)** — A chance-corrected agreement statistic between two raters: `κ = (p_o - p_e)/(1 - p_e)`, used to calibrate LLM judges against human labels. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Comparative Evaluation** — The "which option is better?" evaluation question, answered with pairwise comparison or ranking and leaderboards. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Context-Swapping Diagnostic** — Replace retrieved documents with unrelated documents from another topic and ask the same query; if the answer stays the same, the model relies on parametric knowledge instead of retrieved context. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **CORE-Bench** — A benchmark for computational reproducibility in scientific tasks whose scoring is sensitive to rigid grading, ambiguous specs, and stochastic task setup. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **Cost per Resolved Task** — Total agent and eval cost divided by the number of tasks actually resolved, a useful efficiency metric tracked alongside pass rates and latency. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **Criteria Drift** — The shift over time in what the team and annotators count as "good," requiring rubric revision and review interfaces that let reviewers edit past labels. See [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].

## D

- **Deterministic Grader** — A grader that returns the same verdict for the same input, such as unit tests or state checks; prefer them where possible over model-based graders. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **Dimensions and Tuples** — Synthetic query method: define axes of variation (dimensions), generate structured combinations (tuples), then convert each tuple into a natural-language query. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].
- **Distillation** — Generate labeled outputs with a large teacher model and fine-tune a smaller student to mimic it at lower inference cost; the student inherits teacher errors and may be poorly calibrated on rare inputs. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]].
- **DocWrangler** — An IDE for LLM-powered document processing that shows the original document, generated output, and prompt side by side and turns reviewer notes into suggested prompt updates. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA|04 — Human review interfaces and trace EDA]].
- **DPO/KTO** — Preference fine-tuning methods: DPO learns from pairs of outputs where one is preferred; KTO learns from individual outputs labeled desirable or undesirable; used for style or quality issues. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]].
- **DSPy** — A framework for automated prompt optimization over a dev set using evaluation metrics as the objective; exhaust manual prompt iteration first. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]].

## E

- **Eval-Driven Development** — Writing capability evals for planned behaviors before the agent can meet them, then iterating until the agent performs well; when a new model arrives, the suite quickly shows which bets paid off. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **EvalGen** — A human review interface that surfaces traces where automated judges disagree, provides a rubric builder and binary feedback, and supports editable past labels to handle criteria drift. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA|04 — Human review interfaces and trace EDA]].
- **Eval Harness** — The infrastructure that runs evals end to end: provides instructions and tools, runs tasks concurrently in a stable environment, records steps, grades outputs, and aggregates results. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]].
- **Eval Saturation** — The state where an agent passes all solvable tasks in a suite, so the eval tracks regressions but provides no signal for improvement. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Eval Suite** — A collection of tasks designed to measure specific capabilities or behaviors, typically sharing a broad goal such as refunds, cancellations, and escalations. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].

## F

- **Fail-to-Pass** — A test that fails before the agent's fix and must pass afterward; the core correctness signal for coding tasks. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **Failure-Driven Sampling** — Human review sampling that pulls traces already flagged by automated signals such as guardrail trips or thumbs-down; high precision, low recall. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA|04 — Human review interfaces and trace EDA]].
- **First-Failure Convention** — Error-analysis practice of annotating only the most upstream failure in a trace, because one early error often cascades; annotate all instances of a mode separately when measuring a fix. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].
- **Fleiss's Kappa** — A chance-corrected agreement statistic that generalizes Cohen's κ to more than two raters, using average observed and expected agreement. See [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].
- **Four-Stage Tool Evaluation** — Evaluating tool calls separately at tool selection, argument generation, execution, and output handling. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]].
- **FrugalGPT** — Early LLM cascade work showing a stacked cheap-to-expensive model cascade can match GPT-4 quality at a fraction of the cost. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]].

## G

- **GAIA** — A benchmark of real-world assistant questions that require reasoning, web browsing, and tool use. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **G-Eval** — A model-based grading approach that applies explicit rubric criteria and structured reasoning steps with an LLM judge. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Groundedness** — Whether each claim in an answer is supported by the retrieved sources; a core grader for research agents. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **Group-Wise Metrics** — Metrics for one input with multiple candidate outputs: Success@k, Precision@k, Recall@k, semantic similarity, and average pairwise similarity for diversity. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **Guardrail** — A fast deterministic check in the critical path before output reaches the user, with a very low false-positive rate; on a trip it rejects with a safe fallback, retries, or falls back to a simpler path. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Gulf of Comprehension** — The gap between the developer and the data: you do not yet understand what real inputs and outputs look like. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Gulf of Generalization** — The gap between the data and the LLM agent: the prompt is clear but the model still applies instructions inconsistently. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Gulf of Specification** — The gap between what you intend and what the prompt or agent logic actually says. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Gwet's AC1** — An alternative chance-corrected agreement coefficient used when prevalence imbalance makes Cohen's κ behave paradoxically. See [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].

## H

- **Human Grader** — Expert review, crowdsourced judgment, spot-check sampling, A/B testing, and inter-annotator agreement; gold-standard judgment used to calibrate model-based graders. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## I

- **Indirect Prompt Injection** — Adversarial instructions hidden inside untrusted content such as tool results, documents, or web pages that try to hijack the agent's actions. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Inter-Annotator Agreement** — The degree to which independent human raters assign the same verdicts; high agreement signals a clear rubric and trustworthy labels. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Isolated Rubric Judge** — A separate LLM-as-a-judge call for each rubric dimension, used instead of one call grading everything, to avoid halo effects and keep criteria clear. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## J

- **Judge Drift** — Silent degradation in a judge's alignment over time from provider model updates behind an alias or from criteria drift; defend by pinning versions, regularly revalidating TPR/TNR, and reevaluating after any model change. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].

## K

- **Krippendorff's Alpha** — Agreement coefficient `α = 1 − (Do/De)` that handles multiple raters, any measurement scale, and missing data; stricter thresholds: α ≥ 0.8 reliable, 0.67–0.8 tentative. See [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].

## L

- **LLM-as-a-Judge** — A model-based grader that scores outputs using rubrics, natural-language assertions, pairwise comparison, or reference answers; flexible and scalable but non-deterministic and requires human calibration. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **LoRA/QLoRA** — Parameter-efficient fine-tuning with low-rank adapters; QLoRA quantizes the base model to 4-bit so a 70B model can fine-tune on one GPU with 48 GB, often from 50–200 high-quality examples. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]].

## M

- **McNemar's Test** — A paired statistical test for binary outcomes that compares discordant pairs, with statistic `χ² = (b - c)²/(b + c)`, used to test an eval change on the same task set. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **Model-Based Grader** — A grader using an LLM to apply rubric scoring, assertions, pairwise comparison, reference-based evaluation, or multi-judge consensus. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Model Cascade** — Route each query to a cheap proxy first and escalate to an expensive oracle only when proxy confidence falls below a calibrated threshold, targeting an agreement rate. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]].

## N

- **N−1 Prefix Replay** — Replay a conversation's prefix up to just before the failing turn to measure whether the model retains cross-turn context, building a dataset of N−1 turn prefixes. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].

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
- **Perturbation Testing** — Applying small naturalistic changes to passing traces (change the goal, add ambiguity, contradict the agent) and checking whether the agent still passes; exposes brittleness distinct from worst-case adversarial tests. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **Policy Loophole** — A creative valid-looking solution that exploits an unanticipated gap in the task policy or environment; inspect the transcript and decide whether to accept it or tighten the policy or graders. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Position Bias** — A judge's verdict changes depending on the order in which outputs are presented; mitigate by evaluating both orders and averaging or marking inconsistent verdicts. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Prompt Pruning** — Removing prescriptive prompt instructions when a newer model handles them by default; rerun CI and keep the simpler prompt if quality holds. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].

## Q

- **Query** — The raw original input to the system, whether from a human in chat or from an automated pipeline; error analysis starts from real queries and their traces. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].

## R

- **Reference Solution** — A known working output that passes all graders for a task; it proves the task is solvable and the graders are configured correctly. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].
- **Regression Eval** — An eval that checks whether the agent still handles everything it used to; expected to stay near 100% and signals breakage when it drops. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Reward Hacking** — Exploiting the grader or environment to pass without actually solving the task, such as weakening a test assertion. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evals]].
- **Rogan-Gladen Estimator** — A correction that turns an imperfect grader's observed pass rate into a true-rate estimate: `θ = (p_obs + specificity - 1)/(sensitivity + specificity - 1)`. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **RouteLLM** — An open-source router trained on Chatbot Arena preference data that picks a model up front; reported 85% cost reduction on MT-Bench while maintaining 95% of GPT-4 quality. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]].
- **Rubric** — Explicit criteria and scoring anchors given to a model-based grader; clear, structured rubrics produce consistent judgments. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## S

- **Scaffold** — The agent harness around a model that processes inputs, orchestrates tool calls, and returns results; also called an agent harness. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]].
- **Self-Preference Bias** — A judge's tendency to favor outputs produced by its own model family; mitigate with a different judge model family or multi-judge consensus. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].
- **Shadow Deployment** — Running a candidate agent or model on real or shadow traffic without user impact to compare behavior and catch regressions before rollout. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Spectrum of Agency** — How much discretion, confirmation, and caution the agent is designed to use per step; define the intended level before evaluating. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]].
- **SWE-bench Verified** — A coding benchmark built from real repository issues and graded by running tests where a solution passes only if fail-to-pass tests succeed without breaking pass-to-pass tests. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]].
- **Swiss Cheese Model** — The safety idea that each evaluation layer has holes and failures slipping through one layer are caught by another, so automated evals, monitoring, A/B tests, feedback, and human studies are combined. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]].
- **Synthetic-Annotator Collusion** — Multiple annotators share the same LLM to pre-label and report high agreement, measuring LLM self-consistency rather than genuine human agreement. See [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].

## T

- **Task** — A single test case with defined inputs and success criteria; also called a problem or test case. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **τ-bench / τ²-bench** — Benchmarks simulating multi-turn interactions between an agent and a model-played user persona across domains such as retail support and airline booking, graded on end state, transcript constraints, and rubrics; τ²-bench extends the pattern to more complex multi-turn tool use. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **Temporal Drift** — Annotator standards drifting over time (more lenient or stricter); detect with anchor traces and recalibrate. See [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].
- **Terminal-Bench** — A benchmark of end-to-end technical tasks performed in a terminal environment, such as building a Linux kernel from source or training a model. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]].
- **Theoretical Saturation** — The point in error analysis where additional traces stop surfacing new failure categories. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].
- **Three Gulfs** — The three gaps every LLM application must bridge: Comprehension (developer ↔ data), Specification (developer ↔ agent), and Generalization (data ↔ agent). See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Tool-Call Verification** — A code-based grader that checks which tools were called and with which parameters, using required or forbidden calls rather than an exact full sequence. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]].
- **Transcript** — The complete record of a trial including outputs, tool calls, reasoning, intermediate results, and interactions; also called a trace or trajectory. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **Transition Failure Heatmap** — A matrix with last completed From State as rows and first-failing In State as columns, counting failures per transition; hotspots such as `GenArgs → ExecTool` point to where to investigate. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]].
- **Trial** — One attempt at a task; run multiple trials per task because model outputs vary between runs. See [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different|01 — Why agent evals are different]].
- **True Negative Rate (specificity)** — The probability that a grader labels a truly failing output as fail; used in the Rogan-Gladen correction. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
- **True Positive Rate (sensitivity)** — The probability that a grader labels a truly passing output as pass; used in the Rogan-Gladen correction. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].

## U

- **Uncertainty Sampling** — Reviewing traces where automated evaluators disagree, a judge's label flips across runs, or criteria are mixed; include a rule-based evaluator so judges are not correlated. See [[AI/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA|04 — Human review interfaces and trace EDA]].
- **Undertriggering** — Failing to invoke a tool or behavior when it should be invoked, such as not searching for a fresh fact. See [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]].
- **User Simulator** — An LLM playing a user persona in a conversational eval, providing realistic multi-turn inputs so the agent can be tested without real users. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].

## V

- **Verbosity Bias** — A judge's tendency to prefer longer answers regardless of quality; mitigate with length constraints, normalized comparisons, or explicit rubric criteria. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]].

## W

- **WebArena** — A browser-agent benchmark that verifies navigation with URL and page-state checks plus backend state checks for tasks that modify data. See [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]].
- **Wilson Score Interval** — A binomial confidence interval that behaves better than the Wald interval near 0 or 1 and for small samples; `center = (p + z²/(2n))/(1 + z²/n)` with a corresponding half-width. See [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]].
