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
  - https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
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

**In one sentence:** This track teaches you to design, build, calibrate, and operate automated evaluations for multi-turn AI agents — from task and grader design through statistical rigor, safety red-teaming, and production CI/CD — so you can ship agent changes and model upgrades with evidence instead of guesswork.

**If you remember only one thing:** A single eval score is never the answer — read the transcripts, isolate every trial, calibrate model judges against humans, and measure consistency (`pass^k`) with uncertainty intervals before you trust a pass rate.

## Start here

- [[AI/Agent_Evaluation/00_Study_Plan|00 — Study plan (12-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, tutor prompts, and progress tracker.
- [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs|01 — Hands-on agent eval labs]] — build a working eval harness, graders, and reports.

## The 60-second mental model

An **eval** gives an agent a **task**, runs a **trial** in an isolated environment, records the **transcript** and final **outcome**, and applies **graders** (code-based, model-based, human) whose scores aggregate into metrics. Because agents act across many turns and outputs vary run to run, you run multiple trials and report both **`pass@k`** (at least one success in k tries) and **`pass^k`** (all k trials succeed), always with uncertainty and transcript review.

Eval work is a loop: collect real failures → write unambiguous tasks with reference solutions → build isolated harness and graders → calibrate judges → read transcripts → feed new failures back into the suite. Production adds layers: CI regression suites, capability suites that aim to saturate, monitoring, A/B tests, human review, and adversarial red teams — the Swiss Cheese model, where no single layer catches everything.

```mermaid
flowchart TD
    T["Tasks + reference solutions"] --> H["Eval harness (isolated trial environment)"]
    H --> R["Agent trial loop (pass@k / pass^k)"]
    R --> G{"Graders"}
    G -->|"Code-based: assertions, tests, state, tool calls"| O["Outcome + transcript signals"]
    G -->|"Model-based: calibrated rubric judge"| O
    G -->|"Human: spot checks, inter-annotator agreement"| O
    O --> S["Aggregate metrics + confidence intervals + error analysis"]
    S --> L["Error analysis: open and axial coding -> new tasks"]
    L --> T
    S --> Q{"Ship or iterate?"}
    Q -->|"Iterate"| L
    Q -->|"Ship"| P["CI regression evals + production monitoring + A/B + red team"]
    P -->|"Swiss Cheese coverage"| S
```

## Theme 1 — Foundations and error analysis

*Why agent evals differ from single-turn tests, how to find the real failure modes, and how to build a balanced task set from them.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different\|01 — Why agent evals are different]] | Define task, trial, grader, transcript, outcome, harness, scaffold, and suite; explain why multi-turn state changes and non-determinism break naive pass/fail testing; separate capability from regression evals. |
| [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design\|02 — Error analysis and dataset design]] | Run open and axial coding on failure transcripts; write unambiguous tasks with reference solutions; balance should-act vs should-not-act cases to control undertriggering and overtriggering. |

## Theme 2 — Grading systems and statistical rigor

*Choose the cheapest reliable grader for each signal, calibrate judges against humans, and report metrics with honest uncertainty.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders\|01 — Deterministic and outcome graders]] | Write code-based assertions, fail-to-pass and pass-to-pass tests, static analysis, state checks, and tool-call verification; grade outcomes instead of brittle paths; award partial credit. |
| [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration\|02 — LLM as judge and human calibration]] | Build isolated rubric judges with an "Unknown" escape, avoid position/verbosity/self-preference bias, and calibrate against human labels using inter-annotator agreement and Cohen's κ. |
| [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics\|03 — Non-determinism, pass metrics, and statistics]] | Compute and explain `pass@k` vs `pass^k`, Wilson score intervals, paired bootstrap, McNemar's test, and the Rogan-Gladen correction for an imperfect grader. |

## Theme 3 — Agent archetypes and benchmarks

*Apply the same grader stack to coding and tool-use agents, then to conversational, research, and computer-use agents with their own failure modes.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents\|01 — Coding and tool-use agents]] | Evaluate coding agents with outcome test suites and transcript constraints (SWE-bench Verified, Terminal-Bench, BFCL); verify required tools and parameters without punishing valid alternative paths; block test-file reward hacking. |
| [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents\|02 — Conversational, research, and computer-use agents]] | Design multi-dimensional conversational evals with user simulators (τ-bench / τ²-bench), groundedness and coverage checks for research agents (BrowseComp, GAIA, CORE-Bench), and environment-state checks for computer-use agents (WebArena, OSWorld). |

## Theme 4 — Harnesses, production operations, and safety

*Run evals reliably at scale, wire them into CI/CD and monitoring, detect saturation, and red-team agents against prompt injection and reward hacking.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks\|01 — Eval harness architecture and frameworks]] | Architect an eval harness with isolated environments, transcript capture, grader plugins, and result aggregation; compare open-source frameworks and custom scripts. |
| [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation\|02 — Production CI/CD, Swiss Cheese, and saturation]] | Set up eval-driven development and CI gates, classify capability vs regression suites, combine automated evals with monitoring, A/B tests, and human review, and detect eval saturation. |
| [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals\|03 — Safety, adversarial, and red-team evals]] | Write direct and indirect prompt-injection cases, plant canary tokens, compute attack success rate, pair attacks with benign look-alike controls to measure over-refusal, and defend graders against reward hacking and policy loopholes. |

## Theme 5 — Practice labs and reference

*Build the system by hand, then use the decision tools, practice exam, and glossary to prove and retain mastery.*

| Note | What you will be able to do |
| --- | --- |
| [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|01 — Hands-on agent eval labs]] | Build and run five labs: trace error analysis with a Pareto taxonomy, an isolated SQLite outcome-based eval harness with pytest graders, a calibrated LLM judge, `pass@k` / `pass^k` statistics with paired bootstrap, and a CI regression plus prompt-injection red-team gate. |
| [[AI/Agent_Evaluation/05_Practice_And_Reference/02_Cheat_Sheet_And_Decision_Matrix\|02 — Cheat sheet and decision matrix]] | Pick graders, metrics, trial counts, and statistical tests for a scenario using one-page decision tables and checklists. |
| [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|03 — Practice exam and objective map]] | Map every competency to its chapter and lab, then prove retention with a 25-question closed-book exam (pass bar 20/25). |
| [[AI/Agent_Evaluation/05_Practice_And_Reference/04_Glossary\|04 — Glossary]] | Look up any agent-evaluation term A–Z with a concise definition and a link to the chapter that teaches it. |

## How this track connects to the rest of Learning/AI

- [[AI/Platform/06_Observability_And_Continual_Improvement|Platform Observability]] — production monitoring, trace storage, and feedback loops are the post-launch layer of the Swiss Cheese model.
- [[AI/RAG/05_RAG_Evaluation_And_Security|RAG Evaluation & Security]] — groundedness, retrieval metrics, and injection defenses reuse the same grader and red-team patterns.
- [[AI/Agents/Agents|AI Agents & Workflows]] — the agent loop, tool calling, state, and harness concepts you are evaluating.
- [[AI/Agents/MCP|MCP]] — tool surface and protocol where indirect prompt injection and tool-call verification matter most.
- [[AI/Agents/Cloudflare Code Mode|Cloudflare Code Mode]] — code-execution tool patterns and sandbox boundary design for tool-use agents.
- [[AI/Agents/Agentic SDLC|Agentic SDLC]] — eval-driven development and CI gates as part of shipping agentic software.
