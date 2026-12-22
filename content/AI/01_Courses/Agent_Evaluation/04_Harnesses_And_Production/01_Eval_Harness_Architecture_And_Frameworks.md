---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Harbor framework documentation"
  - "Inspect AI documentation"
  - "Promptfoo, Braintrust, LangSmith, Langfuse, Arize Phoenix, and DeepEval documentation"
  - "OpenTelemetry GenAI semantic conventions"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - harness
  - opentelemetry
  - frameworks
created: 2026-12-22
updated: 2026-12-22
---

# 1. Evaluation harness architecture and frameworks

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]] · Next: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]]

**In one sentence:** An evaluation harness is the production-grade test rig that runs your agent in isolated, reproducible sandboxes, records complete traces, grades outcomes, and produces scores you can trust to gate releases.

**If you remember only one thing:** Evaluate the exact agent harness — same prompt, tools, compaction, and scaffolding as production — inside a freshly isolated environment for every trial, because scaffold drift and shared state silently invalidate every score.

## Objective

By the end of this chapter you will be able to:

- Run a production-parity review between the eval scaffold and the shipping harness.
- Design trial isolation that eliminates shared state and git-history leaks.
- Choose the right tool-execution fidelity for each lifecycle stage.
- Engineer concurrency, failure taxonomies, OTel transcripts, run manifests, and framework selection.

## Guided walkthrough

An **agent harness** (scaffold) turns a model into an agent: it processes inputs, orchestrates tool calls, manages context, and returns results. An **evaluation harness** is separate infrastructure that provides tasks and tools, runs trials concurrently, records every step, grades outputs, and aggregates results. When you evaluate "the agent," you evaluate the model and the agent harness together. Any difference in system prompt, tool registry and schemas, context management, model and sampling parameters, middleware, or runtime dependencies creates drift — and drift usually inflates scores. Run a parity review with the production owner, and assert parity in code (prompt hash, tool schema hashes, compaction config) rather than a wiki checklist.

The canonical harness contract and full async Python skeleton live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]].

### Trial isolation and clean environments

Because outputs vary between runs, you run multiple trials per task, and every trial must start from clean, isolated state: an ephemeral container from a pinned image digest, a database restored from a read-only snapshot, a workspace reset to the initial commit, restricted network egress, per-trial resource quotas, and unique credentials. A critical trap is the **git-history leak**: Anthropic observed an agent reading earlier trials' commits from a shared repository directory to find answers. Create a fresh repository per trial or copy only the initial working tree without `.git`, and scrub caches, dotfiles with credentials, shell history, and shared mounts. Shared state also causes **correlated failures** (leftover files, stale rows, exhausted memory, shared rate-limit buckets) that break the independence assumption behind pass rates and confidence intervals.

> [!question]- Think first: A trial passes locally but fails in CI every third run, and failures cluster on tasks that use the large fixture repository. What isolation problems should you inspect first?
> **Solution:** Inspect the harness for shared workspace directories, reused containers, inherited git history, shared database state, and per-trial resource quotas. Failures that cluster by fixture or run order usually indicate state leaking between trials or resource exhaustion. Create a fresh container and repository per trial, restore a database template, isolate caches and credentials, and classify infrastructure errors separately. Non-independent trials make pass^k and variance estimates misleading, even if every individual grader is correct.

### Tool fidelity and harness engineering

Pick tool-execution fidelity for the decision being made: **deterministic in-memory mocks** for fast PR checks; **recorded HTTP/MCP fixtures** for realistic offline integration; **containerized mock services** (PostgreSQL, MailHog, MinIO) for stateful outcome verification; and **live staging** for release-candidate exploration. Treat mocks as production code with contract tests, and record fixture versions in the manifest.

Engineering essentials:

- **Concurrency and rate limits:** bounded parallelism, exponential backoff with jitter, honor `Retry-After`; never let an unhandled 429 count as an agent failure.
- **Circuit breakers and taxonomy:** wall-clock timeout, max turns, max tokens, cost ceiling; classify each trial as `passed`/`failed`, `timeout`, `turn_limit`/`token_limit`, `agent_error`, `grader_error`, or `infra_error`. Report infrastructure and grader errors separately from agent failures.
- **Transcript logging:** store complete structured transcripts (JSONL) plus diffs, logs, and screenshots. Emit OpenTelemetry spans using GenAI conventions: `gen_ai.operation.name` (for example `invoke_agent`, `execute_tool`), `gen_ai.request.model`, `gen_ai.tool.name`, and token usage, plus task ID, trial index, and suite version on the trial span.
- **Run manifests:** git SHA and dirty state, exact model snapshot, prompt version/hash, tool schema hash, sampling parameters and seed, dataset version, grader and judge versions, sandbox image digest, framework version, and timestamp.

> [!question]- Think first: Your nightly run reports 78% pass@1, but 40% of failing trials have status unknown and no transcript, and the same task fails in bursts. What harness defect is most likely, and how do you fix it?
> **Solution:** The harness lacks per-trial timeout and exception classification, and it is losing transcripts when trials die. Add wall-clock, turn, token, and cost circuit breakers; classify timeout, turn_limit, token_limit, agent_error, grader_error, and infra_error; persist partial transcripts in a finally block; and isolate trial state so bursts are not correlated infrastructure failures. An unknown status is not a verdict, and mixing infrastructure failures into the pass rate turns harness instability into fake capability regression.

### Framework landscape and reference architecture

Open-source and commercial frameworks differ in focus:

| Framework | Model | Primary strength | Best when | Watch-outs |
| --- | --- | --- | --- | --- |
| Harbor | Open-source containerized task framework | Containerized agent tasks at scale; standardized task and grader format | Reproducible container tasks and benchmarks | Requires container/runner operations |
| Inspect AI | Open-source Python framework | Agent eval primitives, sandboxed tool use, solvers/scorers, log viewer | Extensible Python harness with sandboxing | You own tasks and graders |
| Promptfoo | Declarative YAML eval and red teaming | Assertion types, provider comparison, CI integration, red-team probes | Reviewable YAML suites and fast regression checks | Complex stateful environments need custom providers |
| Braintrust | Commercial platform with open-source scorers | Offline eval, production observability, experiment tracking | Need both development and online monitoring | Vendor-hosted; confirm data handling |
| LangSmith | Commercial tracing and eval platform | Tracing, datasets, online/offline eval, LangChain integration | Already in the LangChain ecosystem | Ecosystem lift outside LangChain |
| Langfuse | Open-source, self-hostable platform | Self-hosted tracing, datasets, LLM judges, data residency | Traces and eval data must stay in your infrastructure | You operate deployment and upgrades |
| Arize Phoenix and AX | Open-source tracing/evals plus commercial AX | OpenTelemetry-native tracing and evaluation | Standards-based tracing with open-source core | Split across two products |
| DeepEval | Open-source pytest-native framework | Metrics as pytest test cases | Team treats eval assertions as pytest tests | Sandbox orchestration remains yours |

Anthropic's practical advice: pick a framework quickly and invest 90% of engineering energy into high-signal tasks and graders.

```mermaid
flowchart LR
    TR["Task Registry<br/>versioned tasks · graders · reference solutions"]
    OR["Orchestrator<br/>concurrency · retries · circuit breakers · manifests"]
    SB["Ephemeral Sandboxes 1..N<br/>agent harness + tools · clean state"]
    TS["Transcript and Artifact Store<br/>JSONL traces · diffs · logs · screenshots"]
    GW["Grader Workers<br/>deterministic checks · calibrated LLM judges"]
    RR["Run Report<br/>pass@k · pass^k · CIs · cost · failure taxonomy"]
    TR --> OR
    OR --> SB
    SB --> TS
    TS --> GW
    TR --> GW
    GW --> RR
```

> [!question]- Think first: Your team has spent two weeks comparing eval frameworks and has not run a single task. What should you change?
> **Solution:** Pick the framework that best fits the current stack and workflow, build a small suite of 20–50 real tasks, and invest the next iteration in task quality and grader calibration. Framework features do not create signal; unambiguous tasks, reliable graders, and transcript review do. Switching frameworks later is cheaper than delaying evaluation while agents ship.

## Worked scenario: reproducing a regression from last month's nightly run

The manifest must let another engineer rerun the exact agent, tasks, environment, and scoring logic, and audit which variable changed. Essential fields: git SHA and dirty state, model ID and snapshot, prompt version/hash, tool schema hash, sampling params and seed, dataset version, grader and judge versions, sandbox image digest, framework version, and timestamp. A trial that hits the turn limit should be recorded as `turn_limit` with its partial transcript, not as a generic agent failure.

## Key takeaways

- Evaluate the model and the production agent harness together; prompt, tool schema, compaction, middleware, and model-parameter drift invalidates eval scores.
- Give every trial an ephemeral container, a clean database snapshot, a reset workspace, scrubbed git history, and restricted egress.
- Shared state creates correlated failures and can artificially inflate results; hunt for leftover files, caches, stale rows, and resource exhaustion.
- Choose tool fidelity by lifecycle stage: mocks for PR checks, recorded fixtures for offline integration, containerized services for stateful outcomes, live staging for release exploration.
- Build concurrency limits, rate-limit backoff, timeout and token circuit breakers, and an explicit failure taxonomy so infrastructure errors never masquerade as agent failures.
- Emit OpenTelemetry GenAI spans with `gen_ai.operation.name` and persist full structured transcripts and run manifests for every run.
- Treat frameworks as accelerators: Harbor, Inspect AI, Promptfoo, Braintrust, LangSmith, Langfuse, Arize Phoenix, and DeepEval cover different workflows, but tasks and graders determine signal quality.
- Assess framework fit quickly, then spend most engineering effort on high-signal tasks, calibrated graders, and transcript review.

## Chapter exam

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]].

### 1. Your eval scaffold uses a shorter system prompt and a simplified tool schema, and it reports 85% pass@1 while production users report frequent tool-argument errors. What is the most likely root cause, and what should you verify first?

> [!success]- Show solution
> **Answer:** Production parity drift. The evaluation scaffold differs from the production harness, so the score measures a different system. Verify the exact system prompt version, tool registry and schema hashes, compaction policy, model parameters, middleware, and runtime image; then rerun the suite through the production agent harness with only the external side effects swapped for mocks.
> **Why:** Evaluating a simplified scaffold hides failures caused by real tool schemas and prompt constraints, which makes offline scores poor predictors of production behavior.

### 2. A coding eval reuses one workspace directory across all trials. An agent starts solving tasks by reading commits from previous trials. Identify the leak and list three harness changes that eliminate it.

> [!success]- Show solution
> **Answer:** The leak is inherited git history, reflogs, untracked files, and stashes from earlier trials. Eliminate it by giving each trial an ephemeral container, exporting only the initial working tree with a fresh single-commit repository or no prior history, and destroying the workspace after each trial; also clear caches, shell history, credentials, and shared mounts.
> **Why:** Shared state both inflates performance through answer leakage and creates correlated failures that break the independence assumptions behind pass rates.

### 3. Choose a tool execution approach for each case: (a) a fast PR gate checking prompt routing; (b) a nightly integration test that verifies a refund row was written to PostgreSQL; (c) a release-candidate evaluation against a live staging API.

> [!success]- Show solution
> **Answer:** (a) Deterministic in-memory mocks. (b) Containerized mock services with a seeded PostgreSQL instance and state-check graders. (c) Live staging sandbox with pinned credentials, egress allowlists, budgets, and explicit cost and latency tracking.
> **Why:** Match fidelity to the decision being made and the lifecycle stage; higher fidelity costs more and is less deterministic, so reserve it for decisions that need it.

### 4. A trial hits the maximum turn limit. The harness catches the exception as a generic failure and records it as an agent failure. Why is this classification harmful, and what should it record?

> [!success]- Show solution
> **Answer:** It conflates a budget breaker with a wrong answer and hides that the agent looped or the task budget was too small. The harness should record status `turn_limit` (or `token_limit` for token exhaustion), preserve the partial transcript and tool-call trace, and report budget-breaker rates separately from task failures.
> **Why:** Accurate failure taxonomy distinguishes capability regressions from harness limits and makes transcript diagnosis possible.

### 5. You need to reproduce a regression from last month's nightly run. Which run manifest fields are essential, and what should each field let you check?

> [!success]- Show solution
> **Answer:** Essential fields include git SHA and dirty state, model ID and exact snapshot, prompt version or hash, tool schema version or hash, sampling parameters and seed, dataset version, grader and judge versions, sandbox image digest, framework version, and timestamp. Together they let you rerun the same agent, tasks, environment, and scoring logic, and audit which variable changed between runs.
> **Why:** Without a manifest, a score change cannot be attributed to the agent, model, dataset, or grader, so regression analysis becomes guesswork.

### 6. Your organization requires evaluation traces and LLM-judge data to stay in your own infrastructure, and your Python team wants eval assertions to run inside pytest. Which framework pair is the best starting point, and why?

> [!success]- Show solution
> **Answer:** Langfuse for self-hosted tracing and evaluation, paired with DeepEval for pytest-native metrics; Inspect AI is also a strong option if you need an open-source Python agent sandbox harness.
> **Why:** Langfuse satisfies data residency through self-hosting, while DeepEval integrates metrics into the existing pytest CI workflow; the choice follows hard constraints before feature comparison.

### 7. A reviewer asks why transcripts are stored alongside grader scores and why GenAI spans use `gen_ai.operation.name`. Explain both.

> [!success]- Show solution
> **Answer:** Transcripts are the evidence needed to tell whether a failure is a genuine agent mistake, a grader bug, an ambiguous task, or an infrastructure error, and they let teams audit suite quality over time. `gen_ai.operation.name` classifies spans such as `invoke_agent` and `execute_tool` under OpenTelemetry GenAI semantic conventions, so agent turns and tool calls connect to standard tracing backends and can be filtered, compared, and correlated with scores.
> **Why:** Scores alone cannot distinguish a broken eval from a broken agent, and semantic-convention spans make traces portable across observability tools.

## Further investigation

- Canonical harness contract and full async skeleton: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]
- Observability conventions: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]
- Next chapter: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]]
- Practice: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Lab 5 — CI regression gate]]
