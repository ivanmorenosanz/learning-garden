---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
  - "Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (2023), arXiv:2306.05685"
  - "Yao et al., τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains (2024), arXiv:2406.12045"
  - "Chen et al., Evaluating Large Language Models Trained on Code (2021), arXiv:2107.03374"
  - "Shankar et al., Who Validates the Validators? (2024), arXiv:2404.12272"
  - "Jimenez et al., SWE-bench (2023), arXiv:2310.06770"
  - "Cohen, A Coefficient of Agreement for Nominal Scales (1960)"
  - "Rogan & Gladen, Estimating Prevalence from the Results of a Screening Test (1978)"
  - "Wilson, Probable Inference, the Law of Succession, and Statistical Inference (1927)"
  - "McNemar, Note on the Sampling Error of the Difference Between Correlated Proportions (1947)"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|01 — Hands-on agent eval labs]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet|Agent Evaluation Cheat Sheet]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q|Agent Evaluation Exam (35Q)]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - evals
  - course
created: 2026-12-22
updated: 2026-12-24
---

# AI Agent Evaluation — Production Mastery Course

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Labs: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Hands-on agent eval labs]] · Reference: [[AI/99_Meta/AI_Glossary|AI Glossary]]

> [!abstract] Abstract
> This course teaches the design, calibration, and operation of automated evaluations for multi-turn AI agents, grounded in Shankar and Husain's *Evals for AI Engineers* and the validation literature [1][2]. It progresses from the Three Gulfs and error analysis through deterministic and model-based graders, human alignment, multi-trial pass metrics, and paired statistical tests to production CI/CD, trace review, red-teaming, and systematic improvement [1][2][3]. The central technical claims are that agent evaluation always grades a model-harness system across isolated stochastic trials, that model judges are noisy classifiers requiring TPR/TNR calibration and Rogan-Gladen correction, and that reliability is reported with both `pass@k` and `pass^k` plus confidence intervals [1][4]. The expected outcome is the ability to ship agent changes and model upgrades with evidence instead of guesswork.

**In one sentence:** This course teaches you to design, build, calibrate, and operate automated evaluations for multi-turn AI agents — from the Three Gulfs and error analysis through grader design, statistical rigor, trace review, and safety red-teaming, into production CI/CD and systematic improvement — so you can ship agent changes and model upgrades with evidence instead of guesswork.

**If you remember only one thing:** A single eval score is never the answer — diagnose which gulf you face, read the traces, isolate every trial, calibrate model judges against humans (TPR/TNR and confidence intervals), and defend production with Swiss Cheese layers.

## Start here

- [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan (16-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, tutor prompts, and progress tracker.
- [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|01 — Hands-on agent eval labs]] — build a working eval harness, graders, judges, statistics, and reports across seven labs.

## The 60-second mental model

An **eval** gives an agent a **task**, runs a **trial** in an isolated environment, records the **transcript** and final **outcome**, and applies **graders** (code-based, model-based, human) whose scores aggregate into metrics. Every application must bridge the **Three Gulfs** — Comprehension (developer ↔ data), Specification (developer ↔ agent), and Generalization (data ↔ agent) — with the iterative **Analyze → Measure → Improve** lifecycle: read traces and label failure modes, quantify them with calibrated evaluators, then fix the gulf the evidence points to. Because agents act across many turns and outputs vary run to run, you run multiple trials and report both **`pass@k`** (at least one success in k tries) and **`pass^k`** (all k trials succeed), always with uncertainty and transcript review [4][3].

Production adds a **Swiss Cheese defense**: automated CI regression gates, capability suites that aim to saturate, online monitoring, guardrails in the critical path, A/B tests, human review interfaces and trace EDA, and adversarial red teams — no single layer catches everything.

```mermaid
flowchart TD
    G1["Gulf of Comprehension: developer vs data"] --> L
    G2["Gulf of Specification: developer vs agent"] --> L
    G3["Gulf of Generalization: data vs agent"] --> L
    L["Analyze → Measure → Improve lifecycle bridges all three gulfs"] --> A["Analyze: read traces, open and axial coding"]
    A --> M["Measure: evaluators, calibrated judges, confidence intervals"]
    M --> I["Improve: prompts, architecture, tools, fine-tuning"]
    I -->|"re-analyze new behavior"| L
    M -->|"ship with evidence"| P["Swiss Cheese production defense"]
    P -->|"CI regression gates and capability suites"| S["Automated evals in CI"]
    P -->|"online monitoring and guardrails"| O["Live traffic sampling and deterministic checks"]
    P -->|"human review, A/B tests, red teams"| H["Review interfaces, trace EDA, adversarial sweeps"]
    S --> P
    O --> P
    H -->|"new failures feed golden sets and taxonomy"| A
```

*Figure 1: The course's master architecture. The Three Gulfs motivate the Analyze → Measure → Improve lifecycle; measurement feeds a Swiss Cheese production defense whose automated, online, and human-review layers route newly discovered failures back into analysis and golden datasets [1][2].*

## Theme 1 — Foundations and error analysis

*Bridge the Three Gulfs, run error analysis to build a failure taxonomy, and align a team on annotation criteria.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/01_Courses/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different\|01 — Why agent evals are different]] | Define task, trial, grader, transcript, outcome, harness, scaffold, and suite; diagnose failures with the Three Gulfs and the Analyze → Measure → Improve lifecycle; choose absolute vs comparative evaluation. |
| [[AI/01_Courses/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design\|02 — Error analysis and dataset design]] | Run open and axial coding on traces, reach theoretical saturation, build synthetic query sets with dimensions → tuples → queries, and balance should-act vs should-not-act cases. |
| [[AI/01_Courses/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment\|03 — Collaborative evaluation and alignment]] | Choose between a benevolent dictator and collaborative annotation, run the nine-step alignment workflow, compute Cohen's κ, Fleiss's κ, Krippendorff's α, and Gwet's AC1, spot synthetic-annotator collusion and criteria drift, and track anchor traces. |

## Theme 2 — Grading systems and statistical rigor

*Choose the cheapest reliable grader, calibrate judges with human labels, and report metrics with honest uncertainty.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders\|01 — Deterministic and outcome graders]] | Write code-based assertions, fail-to-pass and pass-to-pass tests, static analysis, state checks, and tool-call verification; grade outcomes over brittle paths; use executable checks and partial credit. |
| [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration\|02 — LLM as judge and human calibration]] | Build isolated rubric judges with Pass/Fail definitions, few-shot examples, and structured JSON; split Train/Dev/Test, measure TPR/TNR, control position, verbosity, and self-preference bias, and calibrate against human labels. |
| [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics\|03 — Non-determinism, pass metrics, and statistics]] | Compute and explain `pass@k` vs `pass^k`, Wilson intervals, paired bootstrap, McNemar's test, the Rogan-Gladen correction with bootstrap CIs, and group-wise metrics (Success@k, Precision@k, Recall@k, diversity). |

## Theme 3 — Agent archetypes and benchmarks

*Apply the grader stack to coding and tool-use agents, then to conversational, RAG, research, and computer-use agents with their own failure modes.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents\|01 — Coding and tool-use agents]] | Evaluate coding agents with outcome test suites (SWE-bench Verified, Terminal-Bench, BFCL), grade tool calls across the four stages (selection, arguments, execution, output handling), read transition-failure heatmaps, and define the spectrum of agency. |
| [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents\|02 — Conversational, research, and computer-use agents]] | Design multi-turn evals with session-level success, N−1 prefix replay, perturbation testing, and user simulators (τ-bench / τ²-bench); evaluate RAG with Recall@k, MRR, NDCG@k, faithfulness, and context swapping; cover research and computer-use agents (BrowseComp, GAIA, CORE-Bench, WebArena, OSWorld). |

## Theme 4 — Production operations, review, and improvement

*Run evals reliably at scale, wire CI/CD and Swiss Cheese layers, review traces and build human interfaces, red-team, and improve the agent systematically.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks\|01 — Eval harness architecture and frameworks]] | Architect an eval harness with isolated environments, transcript capture, grader plugins, and result aggregation; compare open-source frameworks and custom scripts. |
| [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation\|02 — Production CI/CD, Swiss Cheese, and saturation]] | Set up eval-driven development, golden datasets, and CI gates; pin model versions and fight judge drift; separate guardrails from evals; combine CI/CD with monitoring, A/B tests, and human review; detect eval saturation and prune prompts on model upgrades. |
| [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals\|03 — Safety, adversarial, and red-team evals]] | Write direct and indirect prompt-injection cases, test privilege escalation, plant canary tokens, compute attack success rate, pair attacks with benign look-alike controls to measure over-refusal, and defend graders against reward hacking and policy loopholes. |
| [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA\|04 — Human review interfaces and trace EDA]] | Build custom review interfaces with hotkeys, structured failure tags, clustering, and bulk actions (EvalGen, DocWrangler); blend failure-driven, uncertainty, and random sampling 50/30/20; run trace EDA and confirm cluster hypotheses on 20 traces before calling them failure modes. |
| [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents\|05 — Systematically improving AI agents]] | Climb the top-down accuracy ladder from prompt refinement to architecture changes, LoRA/QLoRA, DPO/KTO, and distillation; cut cost with model cascades, RouteLLM routing, prompt caching, and batch APIs while holding quality with evals. |

## Reference and practice

| Resource | What it gives you |
| --- | --- |
| [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Hands-on agent eval labs]] | Seven labs: trace error analysis, an isolated SQLite outcome eval harness, a calibrated LLM judge, `pass@k` / `pass^k` statistics, a CI regression plus prompt-injection gate, a four-stage tool-call debugger, and a judge split with Rogan-Gladen bootstrap CIs plus a cascade sweep. |
| [[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet\|Agent Evaluation Cheat Sheet]] | One-page decision tables for graders, metrics, trial counts, statistical tests, and improvement strategies. |
| [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q\|Agent Evaluation Exam (35Q)]] | Competency-to-chapter map and a 35-question closed-book exam (pass bar 28/35). |
| [[AI/99_Meta/AI_Glossary\|AI Glossary]] | A–Z definitions of agent-evaluation terms with links to the chapter that teaches each one. |

## Canonical atomic concepts

Every chapter links the following single-source-of-truth notes in `02_Atomic_Concepts/` for deep mechanics, formulas, and worked code:

- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and Human-in-the-Loop]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]

## How this course connects to the rest of Learning/AI

- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]] — production monitoring, trace storage, and feedback loops are the post-launch layer of the Swiss Cheese model.
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]] — groundedness, retrieval metrics, and injection defenses reuse the same grader and red-team patterns.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]] — the agent loop, tool calling, state, and harness concepts you are evaluating.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] — tool surface and protocol where indirect prompt injection and tool-call verification matter most.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]] — code-execution tool patterns and sandbox boundary design for tool-use agents.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]] — eval-driven development and CI gates as part of shipping agentic software.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models*. O'Reilly Media. ISBN 979-8-341-66072-4. — Primary textbook for the Three Gulfs, error analysis, graders, judge calibration, and production evaluation.

[2] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann, et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — establishes iterative human validation of LLM evaluators and criteria.

[3] Shunyu Yao, Noah Shinn, Pedram Razavi, et al. (2024). *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — defines multi-turn tool-agent evaluation with `pass^k` reliability.

[4] Mark Chen, Jerry Tworek, Heewoo Jun, et al. (2021). *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — introduces the unbiased `pass@k` estimator for code generation.
