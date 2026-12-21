---
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - evals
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

# AI Agent Evaluation — production mastery course

> Up: [[AI/AI|AI Engineering Hub]] · Related: [[AI/Agents/Agents|AI Agents & Workflows]] · [[AI/Platform/06_Observability_And_Continual_Improvement|Platform Observability]] · [[AI/RAG/05_RAG_Evaluation_And_Security|RAG Evaluation & Security]]

**In one sentence:** This track teaches you to design, build, calibrate, and operate automated evaluations for multi-turn AI agents — starting from the Three Gulfs and error analysis, through grader design, statistical rigor, trace review, and safety red-teaming, and into production CI/CD and systematic improvement — so you can ship agent changes and model upgrades with evidence instead of guesswork.

**If you remember only one thing:** A single eval score is never the answer — diagnose which gulf you face, read the traces, isolate every trial, calibrate model judges against humans (TPR/TNR and confidence intervals), and defend production with Swiss Cheese layers.

## Start here

- [[AI/Agent_Evaluation/00_Study_Plan|00 — Study plan (16-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, tutor prompts, and progress tracker.
- [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs|01 — Hands-on agent eval labs]] — build a working eval harness, graders, judges, statistics, and reports across seven labs.

## The 60-second mental model

An **eval** gives an agent a **task**, runs a **trial** in an isolated environment, records the **transcript** and final **outcome**, and applies **graders** (code-based, model-based, human) whose scores aggregate into metrics. Every application must bridge the **Three Gulfs** — Comprehension (developer ↔ data), Specification (developer ↔ agent), and Generalization (data ↔ agent) — with the iterative **Analyze → Measure → Improve** lifecycle: read traces and label failure modes, quantify them with calibrated evaluators, then fix the gulf the evidence points to. Because agents act across many turns and outputs vary run to run, you run multiple trials and report both **`pass@k`** (at least one success in k tries) and **`pass^k`** (all k trials succeed), always with uncertainty and transcript review.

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

## Theme 1 — Foundations and error analysis

*Bridge the Three Gulfs, run error analysis to build a failure taxonomy, and align a team on annotation criteria.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different\|01 — Why agent evals are different]] | Define task, trial, grader, transcript, outcome, harness, scaffold, and suite; diagnose failures with the Three Gulfs (Comprehension, Specification, Generalization) and the Analyze → Measure → Improve lifecycle; choose absolute vs comparative evaluation. |
| [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design\|02 — Error analysis and dataset design]] | Run open and axial coding on traces, reach theoretical saturation, build synthetic query sets with dimensions → tuples → queries, and balance should-act vs should-not-act cases. |
| [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment\|03 — Collaborative evaluation and alignment]] | Choose between a benevolent dictator and collaborative annotation, run the nine-step alignment workflow, compute Cohen's κ, Fleiss's κ, Krippendorff's α, and Gwet's AC1, spot synthetic-annotator collusion and criteria drift, and track anchor traces. |

## Theme 2 — Grading systems and statistical rigor

*Choose the cheapest reliable grader, calibrate judges with human labels, and report metrics with honest uncertainty.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders\|01 — Deterministic and outcome graders]] | Write code-based assertions, fail-to-pass and pass-to-pass tests, static analysis, state checks, and tool-call verification; grade outcomes over brittle paths; use executable checks and partial credit. |
| [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration\|02 — LLM as judge and human calibration]] | Build isolated rubric judges with Pass/Fail definitions, few-shot examples, and structured JSON; split Train/Dev/Test, measure TPR/TNR, control position, verbosity, and self-preference bias, and calibrate against human labels. |
| [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics\|03 — Non-determinism, pass metrics, and statistics]] | Compute and explain `pass@k` vs `pass^k`, Wilson intervals, paired bootstrap, McNemar's test, the Rogan-Gladen correction with bootstrap CIs, and group-wise metrics (Success@k, Precision@k, Recall@k, diversity). |

## Theme 3 — Agent archetypes and benchmarks

*Apply the grader stack to coding and tool-use agents, then to conversational, RAG, research, and computer-use agents with their own failure modes.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents\|01 — Coding and tool-use agents]] | Evaluate coding agents with outcome test suites (SWE-bench Verified, Terminal-Bench, BFCL), grade tool calls across the four stages (selection, arguments, execution, output handling), read transition-failure heatmaps, and define the spectrum of agency. |
| [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents\|02 — Conversational, research, and computer-use agents]] | Design multi-turn evals with session-level success, N−1 prefix replay, perturbation testing, and user simulators (τ-bench / τ²-bench); evaluate RAG with Recall@k, MRR, NDCG@k, faithfulness, and context swapping; cover research and computer-use agents (BrowseComp, GAIA, CORE-Bench, WebArena, OSWorld). |

## Theme 4 — Production operations, review, and improvement

*Run evals reliably at scale, wire CI/CD and Swiss Cheese layers, review traces and build human interfaces, red-team, and improve the agent systematically.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks\|01 — Eval harness architecture and frameworks]] | Architect an eval harness with isolated environments, transcript capture, grader plugins, and result aggregation; compare open-source frameworks and custom scripts. |
| [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation\|02 — Production CI/CD, Swiss Cheese, and saturation]] | Set up eval-driven development, golden datasets, and CI gates; pin model versions and fight judge drift; separate guardrails from evals; combine CI/CD with monitoring, A/B tests, and human review; detect eval saturation and prune prompts on model upgrades. |
| [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals\|03 — Safety, adversarial, and red-team evals]] | Write direct and indirect prompt-injection cases, test privilege escalation, plant canary tokens, compute attack success rate, pair attacks with benign look-alike controls to measure over-refusal, and defend graders against reward hacking and policy loopholes. |
| [[AI/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA\|04 — Human review interfaces and trace EDA]] | Build custom review interfaces with hotkeys, structured failure tags, clustering, and bulk actions (EvalGen, DocWrangler); blend failure-driven, uncertainty, and random sampling 50/30/20; run trace EDA and confirm cluster hypotheses on 20 traces before calling them failure modes. |
| [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents\|05 — Systematically improving AI agents]] | Climb the top-down accuracy ladder from prompt refinement to architecture changes, LoRA/QLoRA, DPO/KTO, and distillation; cut cost with model cascades, RouteLLM routing, prompt caching, and batch APIs while holding quality with evals. |

## Theme 5 — Practice labs and reference

*Build the system by hand with seven labs, then use the cheat sheet, practice exam, and glossary to prove and retain mastery.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|01 — Hands-on agent eval labs]] | Build and run seven labs: trace error analysis with a Pareto taxonomy, an isolated SQLite outcome eval harness with pytest graders, a calibrated LLM judge, `pass@k` / `pass^k` statistics with paired bootstrap, a CI regression plus prompt-injection red-team gate, a four-stage tool-call debugger with a transition failure heatmap, and a judge train/dev/test split with Rogan-Gladen bootstrap CIs plus a model cascade threshold sweep. |
| [[AI/Agent_Evaluation/05_Practice_And_Reference/02_Cheat_Sheet_And_Decision_Matrix\|02 — Cheat sheet and decision matrix]] | Pick graders, metrics, trial counts, statistical tests, and improvement strategies for a scenario using one-page decision tables and checklists. |
| [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|03 — Practice exam and objective map]] | Map every competency to its chapter and lab, then prove retention with a 35-question closed-book exam (pass bar 28/35). |
| [[AI/Agent_Evaluation/05_Practice_And_Reference/04_Glossary\|04 — Glossary]] | Look up 100+ agent-evaluation terms A–Z (including the O'Reilly ebook vocabulary) with a concise definition and a link to the chapter that teaches it. |

## How this track connects to the rest of Learning/AI

- [[AI/Platform/06_Observability_And_Continual_Improvement|Platform Observability]] — production monitoring, trace storage, and feedback loops are the post-launch layer of the Swiss Cheese model.
- [[AI/RAG/05_RAG_Evaluation_And_Security|RAG Evaluation & Security]] — groundedness, retrieval metrics, and injection defenses reuse the same grader and red-team patterns.
- [[AI/Agents/Agents|AI Agents & Workflows]] — the agent loop, tool calling, state, and harness concepts you are evaluating.
- [[AI/Agents/MCP|MCP]] — tool surface and protocol where indirect prompt injection and tool-call verification matter most.
- [[AI/Agents/Cloudflare Code Mode|Cloudflare Code Mode]] — code-execution tool patterns and sandbox boundary design for tool-use agents.
- [[AI/Agents/Agentic SDLC|Agentic SDLC]] — eval-driven development and CI gates as part of shipping agentic software.
