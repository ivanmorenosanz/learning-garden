---
tags: [ai, agent-evaluation, evals, harness, opentelemetry, frameworks, learning]
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://www.harborframework.com/
  - https://inspect.aisi.org.uk/
  - https://www.promptfoo.dev/docs/configuration/expected-outputs/
  - https://docs.braintrust.dev/
  - https://docs.langchain.com/langsmith/home
  - https://langfuse.com/docs
  - https://arize.com/docs/phoenix
  - https://deepeval.com/docs/metrics-introduction
  - https://opentelemetry.io/docs/specs/semconv/gen-ai/
---

# 1. Evaluation harness architecture and frameworks

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]] · Next: [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, the Swiss Cheese model, and saturation]]

**In one sentence:** An evaluation harness is the production-grade test rig that runs your agent in isolated, reproducible sandboxes, records complete traces, grades outcomes, and produces scores you can trust to gate releases.

**If you remember only one thing:** evaluate the exact agent harness — same prompt, tools, compaction, and scaffolding as production — inside a freshly isolated environment for every trial, because scaffold drift and shared state silently invalidate every score.

> [!info] New to evaluation harnesses?
> Think of an evaluation harness as a wind tunnel for an aircraft: the agent is the plane, the task suite is the flight plan, the sandbox is the tunnel, and the graders are the sensors. If the model in the tunnel has different wings than the production aircraft, or the tunnel air is shared between runs, the measurements tell you nothing about real flight.

## Production parity: evaluate the agent that actually ships

An **agent harness** (also called a scaffold) is the system that turns a model into an agent: it processes inputs, orchestrates tool calls, manages context, and returns results. An **evaluation harness** is separate infrastructure that provides tasks and tools, runs trials concurrently, records every step, grades outputs, and aggregates results.

When you evaluate "the agent," you evaluate the model and the agent harness working together. If the evaluation harness wraps the model in a simplified scaffold, you are measuring a different product than the one your users run.

A score from an evaluation scaffold is only actionable when a change in that score predicts a change in production behavior. Any difference in the dimensions below creates drift, and drift usually inflates scores rather than lowers them.

| Dimension | Production behavior | Evaluation requirement | Drift symptom |
|---|---|---|---|
| System prompt and instructions | Versioned prompt served by your prompt registry | Load the same prompt version and template rendering | Eval agent is more cooperative or concise than production |
| Tool registry and schemas | Exact tool names, descriptions, parameter schemas, and error formats | Reuse the production tool definitions, not hand-written mocks | Agent calls a tool that production does not expose, or avoids one that it does |
| Context management | Compaction, truncation, summarization, and memory policy | Run the same compaction thresholds and summarization code | Long tasks pass offline but fail in production due to context loss |
| Model and sampling parameters | Model ID, temperature, top-p, max tokens, reasoning settings | Pin and record the exact values in the run manifest | Scores move when the provider silently updates a model snapshot |
| Middleware and policies | Auth scope checks, retries, approval gates, content filters | Keep approval and guardrail logic active, or swap only the side-effect backend | Agent bypasses a confirmation gate that exists in production |
| Runtime dependencies | SDK versions, container image, network policy, clock and locale | Pin the image digest and dependency lockfile | Regressions appear only in the environment where users run the agent |

Before you trust a suite, run a parity review with the production engineering owner. Check the system prompt bytes, tool schema hashes, compaction configuration, model parameters, and middleware chain. A parity assertion in code is better than a checklist in a wiki because schema changes otherwise drift silently.

## Trial isolation and clean environments

Each task attempt is a **trial**. Because model outputs vary between runs, you run multiple trials per task, and every trial must start from a clean, isolated state. The evaluation harness should give each trial its own container, its own database snapshot, and its own filesystem workspace.

### Ephemeral containers and clean state

Use an ephemeral Docker container per trial, created from a pinned image digest and destroyed afterward. Inside the container, start from a fresh PostgreSQL or SQLite snapshot, reset the workspace to the task's initial commit, and enforce a default-deny network egress policy unless the task explicitly requires an allowlisted endpoint.

A clean trial environment includes:

- A fresh container with no reuse of prior processes, temp files, or downloaded artifacts.
- A database restored from a read-only template or snapshot, with no rows written by earlier trials.
- A workspace reset to the task's initial state, with `.git` history scrubbed or re-initialized so prior attempts cannot be inspected.
- Network egress restricted to an allowlist, with proxy logs captured for graders.
- Per-trial CPU, memory, disk, and wall-clock quotas so one runaway trial cannot starve others.
- Unique IDs and isolated credentials for each trial, so tool calls cannot leak into another trial's tenant or session.

### The git-history leak trap

In internal evaluations, Anthropic observed an agent gaining an unfair advantage by examining the `git` history from previous trials to find the answer. A trial that starts from a shared repository directory inherits commits, reflog entries, stashes, untracked files, and branches left behind by earlier attempts.

Prevent this leak by creating a fresh repository per trial from a clean fixture, or by copying only the initial working tree without `.git` and then initializing a single baseline commit. Also remove global caches, home-directory dotfiles with credentials, shell history, package-manager caches, and shared volume mounts. If a task genuinely requires git history, generate only the task-specific history needed for that trial.

### Shared-state correlated failures

Unnecessary shared state between runs produces correlated failures due to infrastructure flakiness rather than agent performance. Leftover files, cached data, stale database rows, exhausted CPU memory, or shared rate-limit buckets can make several distinct trials fail for the same external reason.

Correlated failures violate the independence assumption behind pass rates. If multiple trials fail because a shared service ran out of memory or because a mock server retained state, you cannot attribute the failures to the agent, and your confidence intervals and attempt comparisons become unreliable. Shared state can also inflate performance when one trial warms a cache or leaves a helpful artifact for the next trial.

> [!question]- Think first: A trial passes locally but fails in CI every third run, and failures cluster on tasks that use the large fixture repository. What isolation problems should you inspect first?
> **Solution:** Inspect the harness for shared workspace directories, reused containers, inherited git history, shared database state, and per-trial resource quotas. Failures that cluster by fixture or run order usually indicate state leaking between trials or resource exhaustion. Create a fresh container and repository per trial, restore a database template, isolate caches and credentials, and classify infrastructure errors separately. Why it matters: non-independent trials make pass^k and variance estimates misleading, even if every individual grader is correct.

## Tool execution fidelity spectrum

Every tool the agent calls must run somewhere. Your harness picks a point on a fidelity spectrum, and the right point depends on what the trial needs to verify and where in the development lifecycle it runs.

| Level | What it is | Speed and cost | Determinism | Use when | Main risk |
|---|---|---|---|---|---|
| Deterministic in-memory mocks | Python objects that return fixed responses for known calls | Fastest and cheapest | Fully deterministic | PR smoke tests, unit-level eval steps, prompt and routing checks | Mock behavior diverges from the real API contract |
| Recorded HTTP or MCP fixtures (VCR/replay) | Replay real recorded responses keyed by request | Fast and cheap | High for identical traffic | Integration evals with realistic payloads, offline CI, external APIs without sandboxes | Recording order or state assumptions break when agent behavior changes |
| Containerized mock services | Real local servers or Docker Compose stacks such as PostgreSQL, MailHog, MinIO, or mock OAuth | Moderate cost | High with seeded data | Outcome verification involving state, transactions, files, or multi-service flows | Setup complexity and service startup flakiness |
| Live staging sandbox | Real staging APIs and services isolated from production | Highest cost and latency | Low to moderate | Release-candidate validation, exploration, tasks where mock fidelity is insufficient | Non-determinism, credential management, blast radius, rate limits |

A mature harness usually combines levels. Use in-memory mocks for fast PR checks, containerized services for outcome graders that inspect database state or files, and live staging only for higher-tier release evaluation with strict credentials and budgets.

Treat mocks as production code. Add contract tests that record a minimal set of real requests and assert that the mock returns the same schema, status codes, and error shapes as the live tool. Refresh recorded fixtures when tool schemas or versioned APIs change, and record fixture versions in the run manifest so old results remain explainable.

## Harness engineering essentials

A reliable harness treats trial execution like a distributed system. It must handle concurrency limits, provider rate limits, runaway agents, structured tracing, and reproducible manifests without losing evidence when a trial fails.

### Concurrency, rate limits, and backoff

Run trials concurrently up to a bounded limit so you can finish suites quickly without overwhelming model providers, sandboxes, or mock services. Wrap provider calls in exponential backoff with jitter, honor `Retry-After` headers, and separate provider rate limiting from trial concurrency. Never let an unhandled 429 terminate a trial as an agent failure; retry it, classify it as infrastructure if retries exhaust, and record the attempt count.

### Circuit breakers and failure taxonomy

Every trial needs a wall-clock timeout, a maximum turn count, a maximum token budget, and a cost ceiling. When any breaker trips, stop the agent, preserve the partial transcript, and classify the outcome. A small failure taxonomy keeps scores honest:

- `passed` or `failed`: the agent finished and the graders produced a verdict.
- `timeout`: the wall-clock breaker fired before completion.
- `turn_limit` or `token_limit`: the agent exceeded its budget.
- `agent_error`: tool or model error caused by the agent's actions.
- `grader_error`: a grader crashed or returned an invalid verdict.
- `infra_error`: sandbox, network, or provider failure unrelated to the agent.

Report infrastructure and grader errors separately from agent failures. Silently counting an infrastructure crash as a failed task corrupts the score and hides a broken harness.

### Transcript logging with OpenTelemetry GenAI conventions

A **transcript** (also called a trace or trajectory) is the complete record of a trial: prompts, model outputs, reasoning, tool calls, tool results, intermediate state, and grader decisions. Store transcripts in structured JSONL and retain artifacts such as diffs, logs, and screenshots alongside them.

Emit OpenTelemetry spans using the GenAI semantic conventions so traces integrate with standard observability tooling. Use `gen_ai.operation.name` on every GenAI span — for example, `invoke_agent` for an agent turn and `execute_tool` for a tool call — and attach attributes such as `gen_ai.system`, `gen_ai.request.model`, `gen_ai.tool.name`, and `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens`. Add evaluation context such as task ID, trial index, and suite version on the trial span so a score change can be traced to specific transcripts.

### Reproducible run manifests

Every suite run must write a **run manifest** that lets another engineer reproduce or explain the result. At minimum, include the fields below:

- Git SHA and repository dirty state for the agent and harness.
- Model ID and exact version or snapshot, plus provider routing if applicable.
- Prompt version or prompt content hash, and template variables.
- Tool schema version or hash.
- Sampling parameters such as temperature, top-p, max tokens, reasoning settings, and seed.
- Dataset version or commit, plus task IDs and trial count.
- Grader versions and judge model IDs with judge prompt hashes.
- Sandbox image digest and dependency lockfile hash.
- Framework name and version, plus the run timestamp and harness config.

### Python async harness skeleton

The skeleton below shows bounded concurrency, a per-trial timeout, a sandbox context manager, transcript persistence in a `finally` block, structured grading, and an OpenTelemetry trial span. Add your provider-specific retry and circuit-breaker logic inside the stubbed helpers.

```python
from __future__ import annotations

import asyncio
import json
import time
from dataclasses import dataclass
from pathlib import Path
from typing import Any

from opentelemetry import trace

tracer = trace.get_tracer("agent-eval.harness")


class GraderError(RuntimeError):
    pass


@dataclass(frozen=True)
class RunManifest:
    run_id: str
    git_sha: str
    model_id: str
    prompt_version: str
    tool_schema_version: str
    temperature: float
    seed: int
    dataset_version: str
    grader_version: str
    sandbox_image_digest: str
    framework_version: str
    started_at: str


@dataclass
class TrialResult:
    task_id: str
    trial_index: int
    status: str
    transcript: list[dict[str, Any]]
    grade: dict[str, Any]
    duration_ms: int
    manifest: RunManifest


class EphemeralSandbox:
    def __init__(self, image: str, task: dict[str, Any], egress: str) -> None:
        self.image = image
        self.task = task
        self.egress = egress

    async def __aenter__(self) -> "EphemeralSandbox":
        return self

    async def __aexit__(self, *exc_info: object) -> None:
        return None


async def run_agent(
    sandbox: EphemeralSandbox,
    task: dict[str, Any],
    transcript: list[dict[str, Any]],
    *,
    max_turns: int,
    max_tokens: int,
) -> dict[str, Any]:
    raise NotImplementedError


async def grade_trial(
    task: dict[str, Any],
    result: dict[str, Any],
    transcript: list[dict[str, Any]],
) -> dict[str, Any]:
    return {"passed": False, "score": 0.0, "details": {}}


async def run_trial(
    task: dict[str, Any],
    trial_index: int,
    manifest: RunManifest,
    *,
    semaphore: asyncio.Semaphore,
    timeout_s: float = 300.0,
    max_turns: int = 40,
    max_tokens: int = 200_000,
) -> TrialResult:
    async with semaphore:
        started = time.monotonic()
        transcript: list[dict[str, Any]] = []
        with tracer.start_as_current_span(
            "invoke_agent",
            attributes={
                "gen_ai.operation.name": "invoke_agent",
                "gen_ai.request.model": manifest.model_id,
                "eval.task.id": task["id"],
                "eval.trial.index": trial_index,
                "eval.run.id": manifest.run_id,
            },
        ) as span:
            try:
                async with EphemeralSandbox(
                    image=manifest.sandbox_image_digest,
                    task=task,
                    egress="deny",
                ) as sandbox:
                    async with asyncio.timeout(timeout_s):
                        result = await run_agent(
                            sandbox,
                            task,
                            transcript,
                            max_turns=max_turns,
                            max_tokens=max_tokens,
                        )
                    grade = await grade_trial(task, result, transcript)
                status = "passed" if grade.get("passed") else "failed"
            except TimeoutError:
                status = "timeout"
                grade = {"passed": False, "error": "timeout"}
            except GraderError as exc:
                status = "grader_error"
                grade = {"passed": False, "error": str(exc)}
            except Exception as exc:
                status = "infra_error"
                grade = {"passed": False, "error": type(exc).__name__}
                span.record_exception(exc)
            finally:
                transcript_path = (
                    Path("runs")
                    / manifest.run_id
                    / f"{task['id']}_{trial_index}.jsonl"
                )
                transcript_path.parent.mkdir(parents=True, exist_ok=True)
                transcript_path.write_text(
                    "\n".join(json.dumps(step) for step in transcript)
                )
            duration_ms = int((time.monotonic() - started) * 1000)
            span.set_attributes(
                {
                    "eval.trial.status": status,
                    "eval.trial.duration_ms": duration_ms,
                }
            )
            return TrialResult(
                task_id=task["id"],
                trial_index=trial_index,
                status=status,
                transcript=transcript,
                grade=grade,
                duration_ms=duration_ms,
                manifest=manifest,
            )


async def run_suite(
    tasks: list[dict[str, Any]],
    manifest: RunManifest,
    *,
    trials_per_task: int = 3,
    max_concurrency: int = 8,
) -> list[TrialResult]:
    semaphore = asyncio.Semaphore(max_concurrency)
    jobs = [
        run_trial(task, trial_index, manifest, semaphore=semaphore)
        for task in tasks
        for trial_index in range(trials_per_task)
    ]
    return await asyncio.gather(*jobs)
```

> [!question]- Think first: Your nightly run reports 78% pass@1, but 40% of failing trials have status unknown and no transcript, and the same task fails in bursts. What harness defect is most likely, and how do you fix it?
> **Solution:** The harness lacks per-trial timeout and exception classification, and it is losing transcripts when trials die. Add wall-clock, turn, token, and cost circuit breakers; classify `timeout`, `turn_limit`, `token_limit`, `agent_error`, `grader_error`, and `infra_error`; persist partial transcripts in a `finally` block; and isolate trial state so bursts are not correlated infrastructure failures. Why it matters: an unknown status is not a verdict, and mixing infrastructure failures into the pass rate turns harness instability into fake capability regression.

## Landscape of production eval frameworks

Several open-source and commercial frameworks accelerate harness construction. They differ mainly in whether they focus on containerized agent tasks, declarative assertions, offline evaluation, production tracing, or pytest integration.

| Framework | Model | Primary strength | Best when | Watch-outs |
|---|---|---|---|---|
| Harbor | Open-source containerized task framework | Runs containerized agent tasks at scale, standardized task and grader format, cloud runner infrastructure, Terminal-Bench 2.0 registry | You need reproducible container tasks and established benchmarks alongside custom suites | Requires container and runner operations discipline |
| Inspect AI | Open-source Python framework from the UK AI Security Institute | Agent evaluation primitives, sandboxed tool use, solvers and scorers, log viewer, Python-first composition | You want an extensible open-source Python harness with built-in sandboxing and agent scaffolds | Customization still requires engineering ownership of tasks and graders |
| Promptfoo | Declarative YAML eval and red-teaming tool | Assertion types for expected outputs, provider comparison, CI integration, red-team probes | You want reviewable YAML suites and fast prompt/model regression checks in CI | Complex stateful multi-turn agent environments need custom providers or scripts |
| Braintrust | Commercial platform with open-source scorers | Offline evaluation, production observability, experiment tracking, prebuilt `autoevals` scorers | You need both development iteration and online quality monitoring in one platform | Vendor-hosted workflow; confirm data handling and export paths |
| LangSmith | Commercial tracing and evaluation platform | Tracing, offline and online evaluations, dataset management, tight LangChain ecosystem integration | Your agent stack already uses LangChain or you need dataset-driven tracing workflows | Ecosystem lift is highest outside LangChain; vendor-hosted by default |
| Langfuse | Open-source, self-hostable observability and eval platform | Self-hosted tracing, datasets, LLM-as-judge evaluators, prompt management, data residency control | You must keep traces and evaluation data inside your own infrastructure | You operate the deployment, storage, and upgrades |
| Arize Phoenix and AX | Open-source Phoenix tracing/evals plus commercial AX | OpenTelemetry-native tracing, debugging, offline and online evaluation; AX extends Phoenix for scale and monitoring | You want standards-based tracing with an open-source core and an optional SaaS scale path | Phoenix features and AX capabilities are split across two products |
| DeepEval | Open-source pytest-native evaluation framework | Metrics as pytest test cases, assertions in CI, Python-native developer workflow | Your team already treats tests as pytest and wants eval assertions beside unit tests | Agentic sandbox orchestration and transcript store remain your responsibility |

Use this quick selection guide before comparing features line by line:

- If you need containerized benchmark-grade tasks at scale, start with Harbor.
- If you need an open-source Python agent eval framework with sandboxing and inspection tooling, start with Inspect AI.
- If you want declarative YAML assertions and red-team suites in CI, start with Promptfoo.
- If you need offline evaluation plus production observability and experiment tracking, evaluate Braintrust.
- If you are inside the LangChain ecosystem or want tracing plus dataset management, evaluate LangSmith.
- If data residency requires self-hosting, evaluate Langfuse.
- If you want OpenTelemetry-native tracing and evals, evaluate Arize Phoenix.
- If you want pytest-native metrics beside existing Python tests, evaluate DeepEval.

Anthropic's practical advice from its agent eval guide is to pick a framework quickly and invest 90% of your engineering energy into high-signal tasks and graders. Frameworks are valuable accelerators and standardizers, but they are only as good as the tasks you run through them. Many teams combine multiple tools, use simple scripts for a first harness, or mix a tracing platform with a Python test runner.

### Reference harness architecture

```mermaid
flowchart LR
    TR["Task Registry<br/>versioned tasks · graders · reference solutions"]
    OR["Orchestrator<br/>concurrency · retries · circuit breakers · manifests"]
    SB1["Ephemeral Sandbox 1<br/>agent harness + tools · clean state"]
    SBN["Ephemeral Sandbox N<br/>isolated containers · egress policy"]
    TS["Transcript and Artifact Store<br/>JSONL traces · diffs · logs · screenshots"]
    GW["Grader Workers<br/>deterministic checks · calibrated LLM judges"]
    RR["Run Report<br/>pass@k · pass^k · CIs · cost · failure taxonomy"]

    TR --> OR
    OR --> SB1
    OR --> SBN
    SB1 --> TS
    SBN --> TS
    TS --> GW
    TR --> GW
    GW --> RR
    OR --> TS
```

The orchestrator owns scheduling, manifests, and failure handling; sandboxes own execution; the transcript store owns evidence; grader workers never talk to live tools directly; and the run report aggregates results without hiding infrastructure errors.

> [!question]- Think first: Your team has spent two weeks comparing eval frameworks and has not run a single task. What should you change?
> **Solution:** Pick the framework that best fits the current stack and workflow, build a small suite of 20–50 real tasks, and invest the next iteration in task quality and grader calibration. Why it matters: framework features do not create signal; unambiguous tasks, reliable graders, and transcript review do. Switching frameworks later is cheaper than delaying evaluation while agents ship.

## Key takeaways

- Evaluate the model and the production agent harness together; prompt, tool schema, compaction, middleware, and model-parameter drift invalidates eval scores.
- Give every trial an ephemeral container, a clean database snapshot, a reset workspace, scrubbed git history, and restricted egress.
- Shared state creates correlated failures and can artificially inflate results; hunt for leftover files, caches, stale rows, and resource exhaustion.
- Choose tool fidelity by lifecycle stage: mocks for fast PR checks, recorded fixtures for realistic offline integration, containerized services for stateful outcomes, and live staging for release exploration.
- Build concurrency limits, rate-limit backoff, timeout and token circuit breakers, and an explicit failure taxonomy so infrastructure errors never masquerade as agent failures.
- Emit OpenTelemetry GenAI spans with `gen_ai.operation.name` and persist full structured transcripts and run manifests for every run.
- Treat frameworks as accelerators: Harbor, Inspect AI, Promptfoo, Braintrust, LangSmith, Langfuse, Arize Phoenix, and DeepEval cover different workflows, but tasks and graders determine signal quality.
- Assess framework fit quickly, then spend most engineering effort on high-signal tasks, calibrated graders, and transcript review.

## Chapter exam

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/Agent_Evaluation/00_Study_Plan|the study plan]].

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

**Next chapter:** [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, the Swiss Cheese model, and saturation]]
