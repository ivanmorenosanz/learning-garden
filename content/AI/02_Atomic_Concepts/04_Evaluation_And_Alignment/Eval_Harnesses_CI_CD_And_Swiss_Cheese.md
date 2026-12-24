---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar and Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 9"
  - "Shankar et al. (2024) — Who Validates the Validators? arXiv:2404.12272"
  - "Chip Huyen, AI Engineering (O'Reilly Media, 2025), Ch. 4"
  - "Yao et al. (2024) — τ-bench, arXiv:2406.12045"
related:
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]]"
tags:
  - ai
  - ai-engineering
  - evaluation
  - harness
  - ci-cd
  - swiss-cheese
created: 2026-12-22
updated: 2026-12-24
---

# Eval Harnesses, CI/CD, and Swiss Cheese

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#04 — Evaluation, observability, and alignment|Evaluation, observability, and alignment]]

> [!abstract] Abstract
> An evaluation harness runs the exact production agent inside a freshly isolated, reproducible sandbox that records complete traces and grades outcomes [1]. Shankar et al. show that trustworthy evaluation depends on aligning criteria, graders, and human review so the harness measures the right behavior rather than a stale proxy [2]. This concept covers production parity, git-history and shared-state leakage traps, tool-execution fidelity, OpenTelemetry trace capture, tiered CI/CD regression gates, and the multi-layer Swiss Cheese defense that combines evals, monitoring, A/B tests, feedback, and human review [1][3].

**In one sentence:** An evaluation harness runs the production agent in isolated, reproducible sandboxes that record complete traces and grade outcomes, and it only protects quality when paired with tiered CI/CD gates, staged golden datasets, judge-drift defenses, and the multi-layer Swiss Cheese production defense.

**If you remember only one thing:** Evaluate the exact agent harness that ships — same prompt, tools, compaction, and scaffolding — inside a freshly isolated environment per trial, and treat every production incident as a regression task before its fix ships.

> [!info] New to eval harnesses?
> A wind tunnel tests the exact aircraft that will fly, in controlled air, with sensors recording every force. An eval harness does the same for an agent: it runs the shipping prompt, tools, and scaffolding in a clean environment, records every span, and grades what actually happened.

```mermaid
flowchart LR
    T["Versioned task registry"] --> O["Orchestrator: concurrency, retries, manifests"]
    O --> S1["Ephemeral sandbox 1: production agent harness"]
    O --> SN["Ephemeral sandbox N: egress policy"]
    S1 --> ST["Trace + artifact store: JSONL, diffs, logs"]
    SN --> ST
    ST --> G["Grader workers: deterministic + calibrated judges"]
    G --> R["Run report: pass metrics, CIs, cost, taxonomy"]
    R --> CI{"CI/CD gate: regression + quality thresholds?"}
    CI -->|"pass"| DEPLOY["Canary / shadow deploy"]
    CI -->|"fail"| BLOCK["Block release and open regression task"]
    DEPLOY --> MON["Production monitoring + Swiss Cheese layers"]
    MON -->|"new incident"| T
```
*Figure 1: The end-to-end eval harness and quality-defense loop. Every trial is isolated, traced, graded, and gated before release, while production incidents feed back as new regression tasks [1][3].*

## 1. Intuition and mental model

An evaluation harness is a wind tunnel for an aircraft: the agent is the plane, the task suite is the flight plan, the sandbox is the tunnel, and the graders are the sensors. If the plane in the tunnel has different wings than the production aircraft, or the tunnel air is shared between runs, the measurements tell you nothing about real flight.

An **agent harness** (or scaffold) turns a model into an agent: it processes inputs, orchestrates tool calls, manages context, and returns results. An **evaluation harness** is separate infrastructure that provides tasks and tools, runs trials concurrently, records every step, grades outputs, and aggregates results. When you evaluate "the agent," you evaluate the model and the agent harness together; a simplified eval scaffold measures a different product than users run.

No single quality layer catches every failure. Think of a sliced block of Swiss cheese: each safety layer is a slice with holes, and a hazard reaches the user only if the holes line up through every slice. Automated evals are the fast pre-launch shield, production telemetry is the post-launch ground truth, and every incident should become a regression task before its fix ships. Adding a layer does not make any slice perfect; it makes hole alignment much less likely.

## 2. Internal mechanics (deep dive)

### Production parity: evaluate the agent that actually ships

A score from an evaluation scaffold is actionable only when a change in that score predicts a change in production behavior. Any difference across the dimensions below creates drift, and drift usually inflates scores rather than lowering them.

| Dimension | Production behavior | Evaluation requirement | Drift symptom |
|---|---|---|---|
| System prompt and instructions | Versioned prompt served by your prompt registry | Load the same prompt version and template rendering | Eval agent is more cooperative or concise than production |
| Tool registry and schemas | Exact tool names, descriptions, parameter schemas, and error formats | Reuse the production tool definitions, not hand-written mocks | Agent calls a tool that production does not expose, or avoids one that it does |
| Context management | Compaction, truncation, summarization, and memory policy | Run the same compaction thresholds and summarization code | Long tasks pass offline but fail in production due to context loss |
| Model and sampling parameters | Model ID, temperature, top-p, max tokens, reasoning settings | Pin and record the exact values in the run manifest | Scores move when the provider silently updates a model snapshot |
| Middleware and policies | Auth scope checks, retries, approval gates, content filters | Keep approval and guardrail logic active, or swap only the side-effect backend | Agent bypasses a confirmation gate that exists in production |
| Runtime dependencies | SDK versions, container image, network policy, clock and locale | Pin the image digest and dependency lockfile | Regressions appear only in the environment where users run the agent |

*Table 1: Production parity: evaluate the agent that actually ships.*

Before trusting a suite, run a parity review with the production engineering owner: check system prompt bytes, tool schema hashes, compaction configuration, model parameters, and middleware chain. A parity assertion in code is better than a checklist in a wiki because schema changes otherwise drift silently.

### Trial isolation and clean environments

Each task attempt is a **trial**. Because model outputs vary between runs, run multiple trials per task, and every trial must start from a clean, isolated state: its own container, its own database snapshot, and its own filesystem workspace.

Use an ephemeral Docker container per trial, created from a pinned image digest and destroyed afterward. Inside the container, start from a fresh PostgreSQL or SQLite snapshot, reset the workspace to the task's initial commit, and enforce a default-deny network egress policy unless the task explicitly requires an allowlisted endpoint. A clean trial environment includes:

- A fresh container with no reuse of prior processes, temp files, or downloaded artifacts.
- A database restored from a read-only template or snapshot, with no rows written by earlier trials.
- A workspace reset to the task's initial state, with `.git` history scrubbed or re-initialized so prior attempts cannot be inspected.
- Network egress restricted to an allowlist, with proxy logs captured for graders.
- Per-trial CPU, memory, disk, and wall-clock quotas so one runaway trial cannot starve others.
- Unique IDs and isolated credentials for each trial, so tool calls cannot leak into another trial's tenant or session.

#### The git-history leak trap

In internal evaluations, Anthropic observed an agent gaining an unfair advantage by examining the `git` history from previous trials to find the answer. A trial that starts from a shared repository directory inherits commits, reflog entries, stashes, untracked files, and branches left behind by earlier attempts. Prevent this leak by creating a fresh repository per trial from a clean fixture, or by copying only the initial working tree without `.git` and then initializing a single baseline commit. Also remove global caches, home-directory dotfiles with credentials, shell history, package-manager caches, and shared volume mounts. If a task genuinely requires git history, generate only the task-specific history needed for that trial.

#### Shared-state correlated failures

Unnecessary shared state between runs produces correlated failures due to infrastructure flakiness rather than agent performance. Leftover files, cached data, stale database rows, exhausted CPU memory, or shared rate-limit buckets can make several distinct trials fail for the same external reason. Correlated failures violate the independence assumption behind pass rates: if multiple trials fail because a shared service ran out of memory or a mock server retained state, you cannot attribute failures to the agent, and your confidence intervals and attempt comparisons become unreliable. Shared state can also inflate performance when one trial warms a cache or leaves a helpful artifact for the next trial.

### Tool execution fidelity spectrum

Every tool the agent calls must run somewhere. Your harness picks a point on a fidelity spectrum; the right point depends on what the trial needs to verify and where in the development lifecycle it runs.

| Level | What it is | Speed and cost | Determinism | Use when | Main risk |
|---|---|---|---|---|---|
| Deterministic in-memory mocks | Python objects that return fixed responses for known calls | Fastest and cheapest | Fully deterministic | PR smoke tests, unit-level eval steps, prompt and routing checks | Mock behavior diverges from the real API contract |
| Recorded HTTP or MCP fixtures (VCR/replay) | Replay real recorded responses keyed by request | Fast and cheap | High for identical traffic | Integration evals with realistic payloads, offline CI, external APIs without sandboxes | Recording order or state assumptions break when agent behavior changes |
| Containerized mock services | Real local servers or Docker Compose stacks such as PostgreSQL, MailHog, MinIO, or mock OAuth | Moderate cost | High with seeded data | Outcome verification involving state, transactions, files, or multi-service flows | Setup complexity and service startup flakiness |
| Live staging sandbox | Real staging APIs and services isolated from production | Highest cost and latency | Low to moderate | Release-candidate validation, exploration, tasks where mock fidelity is insufficient | Non-determinism, credential management, blast radius, rate limits |

*Table 2: Tool execution fidelity spectrum.*

A mature harness combines levels: in-memory mocks for fast PR checks, containerized services for outcome graders that inspect database state or files, and live staging only for higher-tier release evaluation with strict credentials and budgets. Treat mocks as production code — add contract tests that record a minimal set of real requests and assert the mock returns the same schema, status codes, and error shapes as the live tool. Refresh recorded fixtures when tool schemas or versioned APIs change, and record fixture versions in the run manifest so old results remain explainable.

### Harness engineering essentials

A reliable harness treats trial execution like a distributed system. It must handle concurrency limits, provider rate limits, runaway agents, structured tracing, and reproducible manifests without losing evidence when a trial fails.

#### Concurrency, rate limits, and backoff

Run trials concurrently up to a bounded limit so you finish suites quickly without overwhelming model providers, sandboxes, or mock services. Wrap provider calls in exponential backoff with jitter, honor `Retry-After` headers, and separate provider rate limiting from trial concurrency. Never let an unhandled 429 terminate a trial as an agent failure; retry it, classify it as infrastructure if retries exhaust, and record the attempt count.

#### Circuit breakers and failure taxonomy

Every trial needs a wall-clock timeout, a maximum turn count, a maximum token budget, and a cost ceiling. When any breaker trips, stop the agent, preserve the partial transcript, and classify the outcome. A small failure taxonomy keeps scores honest:

- `passed` or `failed`: the agent finished and the graders produced a verdict.
- `timeout`: the wall-clock breaker fired before completion.
- `turn_limit` or `token_limit`: the agent exceeded its budget.
- `agent_error`: tool or model error caused by the agent's actions.
- `grader_error`: a grader crashed or returned an invalid verdict.
- `infra_error`: sandbox, network, or provider failure unrelated to the agent.

Report infrastructure and grader errors separately from agent failures. Silently counting an infrastructure crash as a failed task corrupts the score and hides a broken harness.

#### Transcript logging with OpenTelemetry GenAI conventions

A **transcript** (also called a trace or trajectory) is the complete record of a trial: prompts, model outputs, reasoning, tool calls, tool results, intermediate state, and grader decisions. Store transcripts in structured JSONL and retain artifacts such as diffs, logs, and screenshots alongside them.

Emit OpenTelemetry spans using the GenAI semantic conventions so traces integrate with standard observability tooling. Use `gen_ai.operation.name` on every GenAI span — for example, `invoke_agent` for an agent turn and `execute_tool` for a tool call — and attach attributes such as `gen_ai.system`, `gen_ai.request.model`, `gen_ai.tool.name`, and `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens`. Add evaluation context such as task ID, trial index, and suite version on the trial span so a score change can be traced to specific transcripts. Instrumentation, trace storage, and alerting are expanded in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]].

#### Reproducible run manifests

Every suite run must write a **run manifest** that lets another engineer reproduce or explain the result. At minimum, include:

- Git SHA and repository dirty state for the agent and harness.
- Model ID and exact version or snapshot, plus provider routing if applicable.
- Prompt version or prompt content hash, and template variables.
- Tool schema version or hash.
- Sampling parameters such as temperature, top-p, max tokens, reasoning settings, and seed.
- Dataset version or commit, plus task IDs and trial count.
- Grader versions and judge model IDs with judge prompt hashes.
- Sandbox image digest and dependency lockfile hash.
- Framework name and version, plus the run timestamp and harness config.

#### Python async harness skeleton

The skeleton below shows bounded concurrency, a per-trial timeout, a sandbox context manager, transcript persistence in a `finally` block, structured grading, and an OpenTelemetry trial span. Add provider-specific retry and circuit-breaker logic inside the stubbed helpers.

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

### The unified eval and observability framework landscape

Several open-source and commercial frameworks accelerate harness construction and telemetry. They differ mainly in whether they focus on containerized agent tasks, declarative assertions, offline evaluation, production tracing, self-hosted data residency, or pytest integration. This table is the single canonical comparison; other notes link here instead of maintaining divergent tool lists.

| Framework | Model | Primary strength | Best when | Watch-outs |
|---|---|---|---|---|
| **Harbor** | Open-source containerized task framework | Runs containerized agent tasks at scale, standardized task and grader format, cloud runner infrastructure, Terminal-Bench 2.0 registry | You need reproducible container tasks and established benchmarks alongside custom suites | Requires container and runner operations discipline |
| **Inspect AI** | Open-source Python framework from the UK AI Security Institute | Agent evaluation primitives, sandboxed tool use, solvers and scorers, log viewer, Python-first composition | You want an extensible open-source Python harness with built-in sandboxing and agent scaffolds | Customization still requires engineering ownership of tasks and graders |
| **Promptfoo** | Declarative YAML eval and red-teaming tool | Assertion types for expected outputs, provider comparison, CI integration, red-team probes | You want reviewable YAML suites and fast prompt/model regression checks in CI | Complex stateful multi-turn agent environments need custom providers or scripts |
| **Braintrust** | Commercial platform with open-source scorers | Offline evaluation, production observability, experiment tracking, prebuilt `autoevals` scorers | You need both development iteration and online quality monitoring in one platform | Vendor-hosted workflow; confirm data handling and export paths |
| **LangSmith** | Commercial tracing and evaluation platform | Tracing, offline and online evaluations, dataset management, tight LangChain ecosystem integration | Your agent stack already uses LangChain or you need dataset-driven tracing workflows | Ecosystem lift is highest outside LangChain; vendor-hosted by default |
| **Langfuse** | Open-source, self-hostable observability and eval platform | Self-hosted tracing, datasets, LLM-as-judge evaluators, prompt management, data residency control | You must keep traces and evaluation data inside your own infrastructure | You operate the deployment, storage, and upgrades |
| **Arize Phoenix and AX** | Open-source Phoenix tracing/evals plus commercial AX | OpenTelemetry-native tracing, debugging, offline and online evaluation; AX extends Phoenix for scale and monitoring | You want standards-based tracing with an open-source core and an optional SaaS scale path | Phoenix features and AX capabilities are split across two products |
| **DeepEval** | Open-source pytest-native evaluation framework | Metrics as pytest test cases, assertions in CI, Python-native developer workflow | Your team already treats tests as pytest and wants eval assertions beside unit tests | Agentic sandbox orchestration and transcript store remain your responsibility |
| **Helicone** | Open-source / hosted LLM observability proxy | Request logging, cost and latency analytics, cache support, lightweight production monitoring | You need fast production telemetry in front of LLM APIs with minimal code changes | Proxy deployment may not capture rich multi-agent span semantics without extra instrumentation |
| **W&B Weave** | Commercial/experimental tracing and evaluation toolkit | Decorator-based tracing, evaluation helpers, dataset and experiment tracking tied to Weights & Biases | Your team already uses W&B for experiment tracking and wants lightweight eval tracing | Hosted dependency; verify data-handling and self-hosting options |
| **Tempo and Jaeger** | Open-source distributed tracing backends (OTLP-compatible) | Scalable trace storage, span search, service-graph and latency analysis for OpenTelemetry data | You already run an OpenTelemetry/Grafana stack and want vendor-neutral trace storage for `gen_ai.*` spans | They store traces only; evaluation logic, datasets, and graders remain separate |

*Table 3: The unified eval and observability framework landscape.*

Use this quick selection guide before comparing features line by line:

- Containerized benchmark-grade tasks at scale: start with **Harbor**.
- Open-source Python agent eval framework with sandboxing and inspection tooling: **Inspect AI**.
- Declarative YAML assertions and red-team suites in CI: **Promptfoo**.
- Offline evaluation plus production observability and experiment tracking: evaluate **Braintrust**.
- Inside the LangChain ecosystem or want tracing plus dataset management: evaluate **LangSmith**.
- Data residency requires self-hosting: evaluate **Langfuse** (or open-source Langfuse/Phoenix deployments).
- OpenTelemetry-native tracing and evals: **Arize Phoenix**.
- Pytest-native metrics beside existing Python tests: **DeepEval**.
- Lightweight LLM API request/cost logging: **Helicone**; experiment-coupled tracing: **W&B Weave**; vendor-neutral span storage for OTLP traces: **Tempo/Jaeger**.

Anthropic's practical advice from its agent eval guide is to pick a framework quickly and invest 90% of engineering energy into high-signal tasks and graders. Frameworks are accelerators and standardizers, only as good as the tasks you run through them. Many teams combine multiple tools, use simple scripts for a first harness, or mix a tracing platform with a Python test runner.

> [!warning] Technical rigor note
> Source notes list different framework sets depending on their focus: the harness chapter lists Harbor, Inspect AI, Promptfoo, Braintrust, LangSmith, Langfuse, Arize Phoenix, and DeepEval; the observability chapter lists Langfuse, Arize Phoenix, LangSmith, Grafana Tempo, and Jaeger; the trace-review chapter mentions Langfuse, Braintrust, Arize Phoenix, Helicone, and W&B Weave. None of these lists is exhaustive, and hosting models, feature splits (for example Phoenix open-core versus commercial AX), and product capabilities change between releases. Validate licensing, data-residency, export path, and self-hosting support against current documentation before adopting a platform; this table reconciles the lists without claiming either source was complete.

#### Reference harness architecture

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

*Figure 2: Reference harness architecture: task registry, orchestrator, ephemeral sandboxes, trace store, grader workers, and run report [1].*

The orchestrator owns scheduling, manifests, and failure handling; sandboxes own execution; the transcript store owns evidence; grader workers never talk to live tools directly; and the run report aggregates results without hiding infrastructure errors.

### Production CI/CD gating tiers

An eval suite is valuable only if it gates changes at the right cost and latency. Structure continuous integration into three tiers so every pull request gets fast feedback while deeper suites run where they can afford more trials and stronger judges.

| Tier | Trigger | Target runtime | Suite content | Failure action |
|---|---|---|---|---|
| **Tier 1** | Every pull request touching prompts, tools, harness, or model config | Under 5 minutes, low cost | Fast deterministic graders, smoke regression suite, cost and latency budget checks, parity assertions | Block merge on any regression, budget breach, or parity failure |
| **Tier 2** | Nightly schedule and release-candidate build | 30–60 minutes | Full regression suite with `pass^k`, capability suite with `pass@k`, calibrated LLM judges, partial-credit rubrics | Block release on regression below baseline or judge-calibration drift |
| **Tier 3** | Model upgrade or prompt-architecture change | Longer, budgeted separately | Head-to-head paired evaluation with Wilson confidence intervals, paired bootstrap, cost-per-resolved-task Pareto comparison | Choose candidate only if quality gain outweighs cost and latency trade-offs |

*Table 4: Production CI/CD gating tiers.*

**Tier 1: pull request merge gate.** Keep it cheap and deterministic. Run deterministic outcome checks and a small smoke regression suite where the agent must still pass the tasks it reliably handled before. Add a parity assertion that fails if the system prompt hash, tool schema hash, or compaction configuration differs from the production reference unless the PR intentionally updates it. Add cost and latency budgets to the gate: compute expected tokens, tool calls, and estimated cost per task from the smoke suite, and fail the PR when cost per resolved task or p95 latency crosses a configured ceiling.

**Tier 2: nightly and release-candidate suite.** Run the full regression suite with multiple trials per task so `pass^k` measures reliability, and the capability suite with `pass@k` to measure whether the agent can solve hard tasks at least once. Use calibrated LLM judges where code graders cannot capture nuance, isolate dimensions with separate judge calls, and allow the judge to return unknown when evidence is insufficient. Track infrastructure errors and grader errors separately from agent failures; a suite that drops to 70% because sandboxes failed to start is a broken harness, not a worse agent. Publish per-task pass rates, confidence intervals, cost per task, and transcript links with the nightly report.

**Tier 3: model or prompt-architecture upgrades.** Run the same tasks, dataset version, trials, and graders against the current baseline and the candidate. Pair results by task and trial, then compute uncertainty: use Wilson confidence intervals for binary pass rates on the task set instead of naive normal approximations, especially with small suites or high pass rates; use paired bootstrap resampling when comparing two candidates on the same tasks because resampling paired differences is tighter than comparing independent intervals; compare cost per resolved task on a Pareto frontier alongside quality and latency rather than declaring a winner from a single pass-rate delta.

#### GitHub Actions PR regression gate

```yaml
name: agent-eval-pr-gate

on:
  pull_request:
    paths:
      - "agent/**"
      - "prompts/**"
      - "tools/**"
      - "evals/**"

permissions:
  contents: read

jobs:
  eval-gate:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: pip install -r requirements-eval.txt
      - name: Run smoke regression suite
        env:
          MODEL_API_KEY: ${{ secrets.MODEL_API_KEY }}
        run: |
          python -m evals.run \
            --suite evals/suites/smoke_regression.yaml \
            --trials 1 \
            --max-concurrency 8 \
            --manifest-out runs/pr-${{ github.sha }}/manifest.json \
            --report-out runs/pr-${{ github.sha }}/report.json
      - name: Upload transcripts and report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: eval-evidence-pr-${{ github.sha }}
          path: runs/pr-${{ github.sha }}/
          retention-days: 30
      - name: Enforce regression and budget thresholds
        run: |
          python -m evals.gate \
            --report runs/pr-${{ github.sha }}/report.json \
            --baseline evals/baselines/main.json \
            --max-regression 0.02 \
            --min-pass-rate 0.95 \
            --max-cost-usd 5.0 \
            --max-p95-latency-s 45
```

The artifact upload runs even when the suite fails, so reviewers can inspect transcripts and grader output. The final threshold step is the blocking gate; it compares the current report with the baseline on main and enforces pass rate, regression, cost, and latency limits.

### Production CI and CD for LLM agents

Continuous integration and continuous deployment answer different questions. CI tests against failure modes you have already identified; CD watches live traffic for failure modes you have not imagined yet. You need both because model providers, user behavior, and production data change without warning.

| Role | What it does | What runs | When | Example |
|---|---|---|---|---|
| **CI: unit tests for known unknowns** | Guards against regressions on already-identified failure modes | Golden dataset inputs with automated and LLM-judge evaluators, all required to pass a deploy gate | Before every prompt edit, model swap, or tool change | After a prompt edit, CI confirms the "Location Ambiguity" bug fixed last month has not returned |
| **CD: online monitoring for unknown unknowns** | Tracks live traffic behavior and surfaces new failure modes | Sampled production traces evaluated asynchronously after completion, plus alerts and dashboards | Continuously after deployment | A new neighborhood-targeting feature makes the model confuse "West Berkeley" with "Berkeley West"; monitoring catches the spike early |

*Table 5: Production CI and CD for LLM agents.*

Run golden-dataset checks and LLM-judge evaluations in parallel on each proposed change and require both to pass the deploy gate. Production monitors then feed newly discovered failures back into the golden set, closing the continuous improvement flywheel.

#### Golden dataset sizing and the data leakage trap

A **golden dataset** is a hand-curated set of inputs with reference outputs, built through human review and collaborative evaluation. It is not a random sample of production traffic; it is a purpose-built stress test for behaviors you want to preserve. Include examples covering core features, representative instances of critical past failures, challenging edge cases from error analysis, and cases exercising different components and paths such as specific tool calls, RAG scenarios, and prompt branches.

Start with **20–50 examples** and grow to **100–200** as your suite matures. Add examples only when you confirm a new failure mode; bloated suites are expensive, slow to debug, and hide which examples protect which behaviors. Every example should represent a specific behavior to preserve. A CI pass rate is a smoke test, not proof of production quality: a failure means something is definitely wrong, while a pass means nothing known is broken.

**Data leakage is the most common way teams unknowingly invalidate CI.** Golden examples accidentally copied into agent few-shot prompts or judge prompts make performance on those cases prove nothing. Keep the golden set in a separate file or repository, audit it regularly, and automate a check that diffs golden inputs against prompt content on every commit. Few-shot examples must be curated separately and kept disjoint from CI and eval sets.

> [!warning] Technical rigor note
> Golden-set size guidance differs across source notes: the RAG evaluation track suggests 50–100 Q&A, the platform observability track suggests 50–200 Q&A, and the agent-evaluation track recommends starting at 20–50 examples and growing to 100–200. These are compatible if read as a staged lifecycle: start small (20–50 real, high-signal cases), grow toward 100–200 as confirmed failure modes accumulate, and treat any specific number as a heuristic rather than a hard requirement. Dataset size should follow the effect size you need to detect (see sample-size scaling in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]).

### Model-upgrade regressions and revisiting prompts

Making an agent work once is hard; keeping it working is different because providers push model updates without warning. A 2023 Stanford and Berkeley study ran the same math tasks against the GPT-4 API in March and June and found prime-number identification accuracy fell from **84% to 51%** after an unannounced provider update. Teams discovered the shift only when users complained.

The Voiceflow case shows how a supposedly harmless model upgrade can break a working agent. In late 2023, a customer's intent classifier for billing-versus-shipping routing moved to a newer GPT-3.5 model expecting a drop-in improvement. Accuracy on the customer's own dataset dropped by about 10 percentage points on the exact same prompt. The fix required rewording "descriptions and intents" to "descriptions and actions", adding one worked example at the top, and leading with a sentence that the task is important. Without a regression test against customer data, the degraded agent would have shipped.

In **October 2024**, an unannounced `gpt-4o` alias swap silently broke function calling: tool responses came back as plain text instead of structured calls. Teams pinned to an exact snapshot were unaffected, while alias users diagnosed the problem from customer complaints. Treat a model upgrade as a code change that must pass CI, and pin exact model snapshots in both the agent and any LLM-as-judge evaluators.

New models also let you simplify prompts. Old prompts accumulate prescriptive workarounds for limitations newer models handle by default. Revisit prompts on every upgrade:

1. Run existing prompts through CI to see what breaks and what passes.
2. For passing prompts, remove the most prescriptive instructions and rerun; keep the simpler version if quality holds or improves.
3. For failing prompts, determine whether the failure is a genuine regression or a formatting change the evaluator is sensitive to.
4. Rerun error analysis on a sample of new-model outputs, because new models introduce new failure modes too.

Removing legacy instructions can make prompts cheaper, faster, and sometimes more accurate because the model applies its own judgment. Set a **model version lifecycle policy** with a maximum version age, such as six months after a newer version exists, and upgrade through this CI-gated process. If CI metrics shift with no change on your side, suspect API behavioral drift and rerun the golden set against the pinned version to confirm.

> [!warning] Technical rigor note
> The `gpt-4o` and GPT-3.5 model aliases and the 2023–2024 incidents above are historical examples, not current production recommendations. Model names, snapshots, and provider alias policies change; the durable rule is to pin exact snapshot IDs for agents and judges and to gate upgrades through CI. Verify which snapshot identifiers your provider currently exposes before writing them into a run manifest.

### Guardrails versus evals: two architectural layers

Evaluators mostly run asynchronously after the fact. **Guardrails** run synchronously during execution, in the critical path before the output reaches the user. That architectural difference dictates their implementation, latency budget, and failure modes.

| Dimension | Guardrails | Evals |
|---|---|---|
| Execution position | Synchronous, in the critical path before output reaches the user | Asynchronous, offline or on sampled production traffic after the request completes |
| Purpose | Prevent harmful, unsafe, or malformed output immediately | Diagnose quality, track known failure modes, and inform improvements |
| Latency budget | Strict, typically milliseconds | Relaxed; seconds or minutes are acceptable |
| False-positive tolerance | Low, with a target of `<1%` on valid outputs; frequent false trips look like broken functionality | Tolerable when calibrated, because results feed analysis rather than block users |
| Implementation | Deterministic fast checks and lightweight classifiers: regex, JSON schema validation, blocklists, length checks, parsers such as `sqlparse` or `ast.parse` | Code-based evaluators plus calibrated LLM-as-judge calls |
| When a check fires | Reject output and return a safe fallback, retry the LLM call, or fall back to a simpler model or logic path | Log, alert, route to a human review queue, and update the golden dataset |

*Table 6: Guardrails versus evals: two architectural layers.*

Guardrails must be fast and have a very low false-positive rate, which rules out slow LLM-as-judge calls for most guardrails because two or three seconds per output adds latency users feel. Guardrails cover two layers: inter-step checks on tool arguments and intermediate context, and output checks on the final response. Set nonnegotiable thresholds for safety and correctness first, then tune quality preferences such as tone or conciseness. Test new guardrails against a sample of passing production traces and keep the false-positive rate below 1% before deploying.

> [!warning] Technical rigor note
> Some source notes present an LLM-judge groundedness check as an inline default output barrier. That conflicts with the synchronous guardrail design constraints above: a multi-second judge in the critical path breaks the millisecond latency budget, produces false positives far above 1%, and does not work with token streaming because the full output is not available before tokens leave. Classify checks by latency path instead: inline deterministic checks (schema, regex, PII, blocklists, lightweight classifiers) stay in the guardrail path; LLM-as-judge groundedness and tone checks run asynchronously on 1–5% sampled traffic, or in batch/non-streaming paths only when the latency budget explicitly allows.

That latency split is the deciding test when a proposed check sits on the critical path.

> [!question]- Think first: Your team wants to add an LLM-as-judge call that blocks every support reply until it passes, and another judge that scores 1% of replies for tone quality. Which is a guardrail, which is an eval, and what will go wrong with the first design?
> **Solution:** The blocking judge is presented as a guardrail but violates guardrail requirements: it sits synchronously in the critical path, adds seconds of latency per reply, and will have a false-positive rate well above the `<1%` target, blocking valid outputs. Replace it with deterministic fast checks such as schema and regex validation, and move the LLM judge to asynchronous sampled evaluation on 1–5% of traffic. Why it matters: guardrails protect users in real time and must be millisecond-fast with very low false positives; evals diagnose quality after the fact and can afford slower judges.

### Judge drift and its three mandatory defenses

An LLM judge is validated against human labels when you build it, producing true-positive and true-negative rates. Those numbers do not stay constant. **Judge drift** is the silent degradation of judge accuracy over time, driven by two forces: provider updates to the judge's underlying model, and **criteria drift** as your team's understanding of "correct" changes with more production data.

Using an alias such as `gpt-4o` instead of a pinned snapshot lets judge scores change overnight with no change on your side. Even pinned versions can shift through undocumented backend configuration changes. Without revalidation, judge accuracy degrades unnoticed and monitoring quietly stops measuring what you think it measures.

Apply three mandatory defenses:

1. **Pin exact judge model IDs in CI and production.** Use snapshots such as `claude-3-opus-20240229` or `gpt-4o-2024-05-13`, never floating aliases such as `gpt-4o` or `claude-3-opus-latest`.
2. **Revalidate every few weeks on fresh human labels.** Sample recent production traces, collect human labels, and recompute judge true-positive and true-negative rates. If either drops below threshold, revise the judge prompt or few-shot examples and validate the new version before redeploying.
3. **Revalidate after any model or prompt swap.** Changing the judge's LLM or its rubric means rerunning the full validation process, not simply redeploying.

For judge construction, calibration, and TPR/TNR estimation, see [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]].

### Swiss Cheese Model of agent quality

Automated evaluations run programmatically against an agent without real users. They are fast, reproducible, have no user impact, and can run on every commit, but they require upfront investment, ongoing maintenance, and can create false confidence if they do not match real usage patterns. No single layer catches every issue; each of the six methods has different strengths, blind spots, and lifecycle timing.

| Layer | What it does | Pros | Cons | Lifecycle stage | What slips through |
|---|---|---|---|---|---|
| **Automated evals** | Run tests programmatically without real users | Faster iteration, fully reproducible, no user impact, runs on every commit, tests many scenarios without deploying | Upfront investment, ongoing maintenance as product and model evolve, false confidence if tasks miss real usage patterns | Pre-launch and CI/CD, on every agent change and model upgrade | Unseen real-world inputs, production-only failures, ambiguous or broken task specs, grader bugs |
| **Production monitoring** | Track metrics and errors in live systems | Reveals real user behavior at scale, catches issues synthetic evals miss, provides ground truth on actual performance | Reactive so problems reach users first, noisy signals, instrumentation investment, lacks outcome ground truth | Post-launch, continuously | Issues users encounter before signals fire, unknown failure modes, cases without outcome labels |
| **A/B testing** | Compare variants with real user traffic | Measures actual user outcomes such as retention and task completion, controls for confounds, scales systematically | Slow, days or weeks to reach significance, needs sufficient traffic, tests only deployed changes, weak on why metrics moved unless transcripts are reviewed | After significant changes when traffic is sufficient | Regressions too small or too risky to test live, long-term effects, changes never deployed |
| **User feedback** | Collect explicit signals like thumbs-down or bug reports | Surfaces unanticipated problems, includes real examples, often correlates with product goals | Sparse and self-selected, skews toward severe issues, users rarely explain why, not automated, negative user impact if relied on alone | Ongoing post-launch | Silent failures nobody reports, moderate frustration, issues users do not recognize or bother to report |
| **Manual transcript review** | Humans read agent conversations | Builds intuition for failure modes, catches subtle quality issues automated checks miss, calibrates what good looks like | Time-intensive, does not scale, inconsistent coverage, reviewer fatigue, qualitative rather than quantitative | Ongoing, sample transcripts weekly and dig deeper as needed | Patterns in unsampled slices, rare failures, slow feedback when coverage is thin |
| **Systematic human studies** | Structured grading of outputs by trained raters | Gold-standard quality judgments, handles subjective or ambiguous tasks, calibrates model-based graders | Expensive and slow, hard to run frequently, inter-rater disagreement needs reconciliation, complex domains need expert raters | Periodic calibration and high-stakes subjective evaluation | Drift between studies, issues emerging between snapshots, coverage too narrow for every change |

*Table 7: Swiss Cheese Model of agent quality.*

These methods map to different stages. Automated evals are the first line of defense pre-launch and in CI/CD, while production monitoring detects distribution drift and unanticipated real-world failures after launch. A/B testing validates significant changes once traffic is sufficient. User feedback and transcript review are ongoing practices that fill gaps. Reserve systematic human studies for calibrating LLM graders or evaluating subjective outputs where human consensus is the reference standard.

### Post-launch validation and the production-to-eval flywheel

Pre-launch evals cannot anticipate every interaction users invent. Post-launch validation narrows the blast radius of changes and feeds real failures back into the eval suite.

**Shadow deployments.** Mirror live traffic to the candidate agent while discarding or dry-running its side effects. The candidate sees the same prompts and tool results as production, may be given read-only or simulated write tools, and never affects user-visible outcomes. Shadow deployments have zero user blast radius and are well suited for evaluating a new model, prompt, or routing policy on real traffic distribution before a canary. Compare candidate and production outputs with offline judges, inspect tool-call differences, and watch latency, token usage, and cost. If the candidate invokes a write tool, route it to a dry-run backend that records the intended action without executing it.

**Canary rollouts.** Send a small slice of real users to the candidate and raise traffic only after guardrails hold. A typical ramp is 1% to 5% to 25% to 100%, with pre-registered automatic rollback criteria:

- Guardrail or safety alert spikes above the baseline threshold.
- Tool error rate, timeout rate, or agent-loop termination rate increases.
- Task completion or user satisfaction drops.
- Latency or cost per session exceeds the approved budget.
- Refusal or escalation rate shifts unexpectedly.

Hold each step long enough to collect statistically meaningful traffic, and roll back automatically when a trigger fires rather than waiting for a human to notice.

**Online judge sampling on production traces.** Sample a small percentage of live traces, layered by feature and task type, for online LLM judging. Scrub personally identifiable information, secrets, and sensitive customer fields before sending traces to a judge, or run the judge inside your own infrastructure. Grade dimensions with structured rubrics and isolated judge calls, and alert on judge-score drift against a human-calibrated baseline. Treat online judge scores as monitoring signals, not definitive truth. Periodically review sampled traces manually to recalibrate the judge, and never route raw customer data to a third-party judge without an approved data-processing path.

**The production-to-eval flywheel.** The highest-signal eval tasks come from production. When an incident or sampled trace exposes a failure, convert it into a regression task before the fix ships:

1. Capture the production trace, inputs, tool outputs, and environment state, then minimize them into a reproducible task.
2. Write an unambiguous task specification and an outcome or transcript grader that fails on the current agent and passes with a reference solution.
3. Add the task to the regression suite through a pull request, verify it fails before the fix, and run it in the merge gate.
4. Fix the agent, prompt, or harness, confirm the task passes, and deploy behind shadow or canary validation.
5. Keep the task in the regression suite so the failure cannot return silently.

> [!question]- Think first: You want to validate a new refund-policy prompt on live traffic without risking unauthorized refunds. Which post-launch method fits, and what tool configuration makes it safe?
> **Solution:** Use a shadow deployment first with side-effect-free dry-run versions of write tools that record intended actions without executing them. Compare candidate outputs, tool calls, guardrail metrics, latency, and cost against production using offline judges; only after shadow results clear guardrails should you canary with approval gates. Why it matters: shadow deployment gives real traffic distribution with zero user blast radius, while canary exposes real side effects and therefore needs stricter rollback and approval controls.

### Eval saturation and maintenance

An evaluation suite is a living artifact. Over time, capability evals saturate: the agent passes all solvable tasks and the suite stops providing signal for improvement. As only the hardest tasks remain, large real capability gains show up as small score increases, which makes results deceptive.

Detect saturation by watching these signals:

- Capability suite pass rates above roughly 95%, or every task passing all trials.
- No separation in scores between meaningfully different candidate models or harnesses.
- A new capability release produces tiny score deltas while production transcripts show obvious new behavior.
- Variance between trials collapses because every task succeeds deterministically.
- A growing share of tasks is trivial for the agent while hard failures concentrate in a few unreviewed tasks.

When a capability suite saturates, graduate its solved tasks into the regression suite so they keep protecting reliability, and create a new capability suite aimed at harder behavior. Expand horizontal coverage with multi-step and long-horizon tasks, broaden environments and tool interactions, and add failures drawn from production transcripts. Audit transcripts regularly and verify each failure is fair: the agent's mistake is clear and the grader is not penalizing valid alternate solutions.

Check that graders resist bypasses and hacks, tasks have reference solutions, and LLM judges remain calibrated against human labels. Retire tasks that are ambiguous, broken, or no longer relevant, and record suite version changes in the run manifest. Above all, never take eval scores at face value until someone digs into the details and reads transcripts.

> [!question]- Think first: Your capability suite has passed at 98% for three releases, and a new model improves production task completion by 10% but grows the suite score from 98% to 98.5%. What should you do?
> **Solution:** Treat the suite as saturated. Graduate solved tasks into the regression suite, add harder multi-step and long-horizon capability tasks drawn from production traces, and compare the new and old models head to head on the refreshed suite with paired analysis and cost-per-resolved-task metrics. Also read transcripts from production and the suite to verify where the 10% gain comes from. Why it matters: a saturated suite cannot discriminate real improvements and can cause teams to reject a better model.

### Organizational operating model

An eval suite needs clear ownership and broad contribution to stay useful. In Anthropic's experience, the most effective model was a dedicated evals infrastructure team that owns core infrastructure, while domain experts and product teams contribute most eval tasks and run evaluations themselves.

The infrastructure team owns the harness, sandbox runtime, transcript viewer, judge calibration tooling, run manifests, and suite versioning. Product teams, domain experts, support engineers, and sales engineers contribute tasks. The people closest to product requirements and users define what success looks like and should be enabled to submit new failure cases as pull requests rather than blocked behind a single gatekeeping team.

Informal contribution pipeline:

- Any team member or domain expert can submit a failure case using a task template with inputs, environment, reference solution, and grader proposal.
- The eval owner reviews for unambiguous specification, solvability, balanced class coverage, anti-hack resistance, and grader calibration.
- Contributing teams own their tasks over time, refresh them as products evolve, and review sampled transcripts for their domain.
- CI/CD pipelines run suites automatically, and results are visible to product, research, and engineering leaders.

Practice **eval-driven development**: build capability evals for planned behaviors before the agent can fulfill them, then iterate until the agent performs well. When a new model drops, running the suite quickly reveals which bets paid off and where prompt or harness work is needed.

```mermaid
flowchart TB
    subgraph SC["Swiss Cheese model: six independent quality layers"]
        direction LR
        L1["Automated evals<br/>pre-launch and CI/CD"]
        L2["Production monitoring<br/>live metrics and errors"]
        L3["A/B testing<br/>real traffic outcomes"]
        L4["User feedback<br/>thumbs-down and bug reports"]
        L5["Manual transcript review<br/>weekly samples"]
        L6["Systematic human studies<br/>calibrated raters"]
        H["Quality failure reaches the user"]
        L1 --> L2 --> L3 --> L4 --> L5 --> L6
        L6 -->|"holes align"| H
    end
    subgraph FW["Production-to-regression flywheel"]
        direction LR
        I["Production incident or sampled trace"] --> R["Minimal reproduction and task spec"]
        R --> G["Outcome and transcript graders"]
        G --> E["Eval suite PR and regression gate"]
        E --> F["Agent or harness fix"]
        F --> D["Deploy behind shadow or canary"]
        D --> I
    end
```

*Figure 3: The Swiss Cheese production defense with six independent quality layers, where a defect must slip through every layer's holes to reach the user [1].*

## 3. Cross-domain connections

- [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions workflows and reusable pipelines]] — the PR regression gate, artifact uploads, and threshold enforcement map directly onto workflow jobs and reusable pipelines.
- [[DevOps/GitHub_Actions/02_Azure_OIDC_Workload_Identity_Federation|Azure OIDC workload identity federation]] — using short-lived federated credentials instead of long-lived model API keys in CI eval jobs.
- [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows|CI/CD GitOps and team workflows]] — staged promotion gates, baseline comparisons, and rollback discipline parallel the three eval gating tiers.
- [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|Terraform state surgery and drift]] — pinned state, drift detection, and reproducible manifests mirror run manifests and model-snapshot pinning.
- [[Self-Hosting/03_Docker_Containers_and_Networking|Docker containers and networking]] — ephemeral per-trial containers, pinned image digests, and default-deny egress are container networking fundamentals.
- [[Self-Hosting/06_Observability_Monitoring_and_Alerting|Self-hosting observability, monitoring, and alerting]] — trace storage, dashboards, and alert thresholds for online judge scores and shadow/canary rollouts.
- [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs|Splunk Universal Forwarder inputs and outputs]] — shipping structured eval and production telemetry into a central indexing pipeline with access controls.
- [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] — metric alerts and action groups for the same guardrail, latency, cost, and quality thresholds.
- [[Core Knowledge/High Availability/01_HA_Fundamentals|High-availability fundamentals]] — correlated failures, independence assumptions, and blast-radius reasoning behind trial isolation and staged rollouts.

## 4. Common traps and troubleshooting

**Bad:** using a shorter system prompt or simplified tool schema in the eval scaffold. **Good:** run the production agent harness with only side-effect backends swapped for mocks, and assert prompt/tool schema hashes in CI.

**Bad:** reusing one workspace directory across trials. **Good:** ephemeral container, clean git history, fresh database snapshot, isolated credentials, and restricted egress per trial.

**Bad:** catching a turn-limit exception as a generic failure. **Good:** record `turn_limit` or `token_limit`, preserve the partial transcript, and report budget-breaker rates separately.

**Bad:** counting sandbox startup crashes as agent failures. **Good:** classify `infra_error` and `grader_error` separately from task failures.

**Bad:** putting a slow LLM judge in the synchronous guardrail path. **Good:** millisecond deterministic checks inline; async sampled LLM judges on 1–5% of traffic.

**Bad:** copying golden examples into few-shot prompts. **Good:** keep golden sets disjoint from prompts and add a per-commit leakage diff check.

**Bad:** using floating model aliases in agents or judges. **Good:** pin exact snapshot IDs, revalidate judges on fresh human labels, and gate upgrades through CI.

**Bad:** continuing to optimize a capability suite that sits at 98% pass. **Good:** graduate solved tasks into regression and build harder capability tasks from production traces.

| Symptom | Likely cause | Fix |
|---|---|---|
| Local pass rate high, production tool-argument errors common | Production parity drift | Compare prompt bytes, tool schema hash, compaction config, model params, middleware; rerun via production harness |
| Failures cluster by task fixture or run order | Shared state or resource exhaustion | Fresh container/DB/git per trial, per-trial quotas, isolate caches and credentials |
| Pass rate drops overnight with no code change | Provider model alias update or judge drift | Pin snapshots; rerun golden set against pinned baseline; revalidate judge TPR/TNR |
| Many failing trials have unknown status, no transcript | Missing timeout/exception handling and `finally` persistence | Add circuit breakers, failure taxonomy, and always-persist partial transcripts |
| CI green but a known production bug returns | Golden set leakage or missing failure-mode example | Audit golden examples against prompts; add the incident as a regression task before fixing |
| Coverage suite passes but model quality looks unchanged | Saturated suite | Graduate solved tasks to regression; add harder multi-step tasks |
| Valid outputs frequently blocked | Over-aggressive synchronous guardrail | Move judge to async sampling; keep inline checks deterministic with `<1%` false-positive target |

*Table 8: 4. Common traps and troubleshooting.*

## 5. Expert judgment (when to use and when not to)

Start with a simple script or one framework that fits the stack, build a 20–50 task suite, and spend engineering effort on task clarity, grader calibration, and transcript review rather than framework comparison. Choose tool-execution fidelity by lifecycle stage: mocks for fast PR checks, recorded fixtures for realistic offline integration, containerized services for stateful outcomes, and live staging only for release-candidate exploration with strict budgets. Treat model upgrades as code changes; pin snapshots, prune legacy prompt workarounds, and keep a version lifecycle policy.

| Decision | Choose | Avoid when |
|---|---|---|
| CI gate cost/latency | Tier 1 under 5 min, deterministic + smoke suite + budgets | Running full multi-trial judge suites on every PR |
| Release candidate | Tier 2 nightly with `pass^k` and `pass@k` | Promoting straight from PR smoke to 100% traffic |
| Model upgrade | Tier 3 paired comparison, Wilson CIs, paired bootstrap, cost Pareto | Declaring a winner from one pass-rate delta |
| Tool fidelity | In-memory mocks for PR; containerized services for state checks; staging for release | Hand-written mocks that diverge from API contracts |
| Online validation | Shadow first, then canary ramp with automatic rollback | Canary without rollback criteria or shadow when write side effects exist |
| Guardrail vs eval | Synchronous deterministic checks inline; async judges sampled | LLM judge blocking every user reply |
| Framework choice | One framework or a tracing platform + test runner | Spending weeks comparing tools before running a task |

*Table 9: 5. Expert judgment (when to use and when not to).*

Anti-patterns: optimizing framework features instead of task quality; storing scores without transcripts or manifests; treating a green CI run as proof of production quality; assuming a model upgrade is a drop-in improvement; relying on user complaints or a single automated score as the only quality layer.

## 6. Sources and evolution

- **Shreya Shankar and Hamel Husain, *Evals for AI Engineers* (O'Reilly, 2026), Ch. 9** — production CI/CD role split (CI known unknowns versus CD unknown unknowns), golden dataset sizing and leakage, model-upgrade regressions, prompt pruning on upgrades, guardrails versus evals, judge drift defenses, saturation, and the organizational operating model.
- **Anthropic Research — Demystifying evals for AI agents** — production parity dimensions, ephemeral trial isolation, git-history leak trap, shared-state correlated failures, tool-execution fidelity spectrum, harness engineering (concurrency, circuit breakers, failure taxonomy, OTel GenAI spans, run manifests), reference harness architecture, GitHub Actions gate, shadow/canary validation, and framework selection advice.
- **Chip Huyen, *AI Engineering* (O'Reilly, 2025), Chapter 4** — evaluation-driven development, production failure-drift and judge-drift motivations, and tiered evaluation thresholds.
- **Framework documentation** — Harbor (containerized tasks, Terminal-Bench 2.0 registry), Inspect AI (UK AI Security Institute), Promptfoo (declarative assertions and red-team probes), Braintrust (`autoevals` scorers), LangSmith (LangChain tracing and datasets), Langfuse (self-hosted tracing, datasets, judges), Arize Phoenix/AX (OpenTelemetry-native), DeepEval (pytest-native metrics), Helicone (LLM API observability proxy), W&B Weave (decorator tracing and evals), and Grafana Tempo/Jaeger (OTLP trace backends) contributed rows to the unified comparison table.
- **GitHub Actions documentation** — workflow triggers, path filters, `if: always()` artifact uploads, secret handling, and job timeouts in the PR regression gate.
- **Companion atoms** — benchmark archetypes and saturation background in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]; telemetry and review workflows in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]].

## Active recall

**Question 1:** Your eval scaffold uses a shorter system prompt and a simplified tool schema and reports 85% pass@1 while production users report frequent tool-argument errors. What is the likely root cause, and what do you verify first?

> [!success]- Show solution
> **Answer:** Production parity drift: the evaluation scaffold differs from the production harness, so the score measures a different system. Verify the exact system prompt version, tool registry and schema hashes, compaction policy, model parameters, middleware, and runtime image; then rerun the suite through the production agent harness with only external side effects swapped for mocks.
>
> **Why:** Evaluating a simplified scaffold hides failures caused by real tool schemas and prompt constraints, which makes offline scores poor predictors of production behavior.

**Question 2:** A coding eval reuses one workspace directory across all trials, and an agent starts reading commits from previous trials. Identify the leak and list three harness changes that eliminate it.

> [!success]- Show solution
> **Answer:** The leak is inherited git history, reflogs, untracked files, and stashes from earlier trials. Eliminate it by giving each trial an ephemeral container, exporting only the initial working tree with a fresh single-commit repository (or no prior history), and destroying the workspace after each trial; also clear caches, shell history, credentials, and shared mounts.
>
> **Why:** Shared state both inflates performance through answer leakage and creates correlated failures that break the independence assumptions behind pass rates and `pass^k`.

**Question 3:** Choose a tool execution approach for each case: (a) a fast PR gate checking prompt routing; (b) a nightly integration test verifying a refund row was written to PostgreSQL; (c) a release-candidate evaluation against a live staging API.

> [!success]- Show solution
> **Answer:** (a) Deterministic in-memory mocks. (b) Containerized mock services with a seeded PostgreSQL instance and state-check graders. (c) Live staging sandbox with pinned credentials, egress allowlists, budgets, and explicit cost and latency tracking.
>
> **Why:** Match fidelity to the decision being made and the lifecycle stage; higher fidelity costs more and is less deterministic, so reserve it for decisions that need it.

**Question 4:** A customer intent classifier loses about 10 percentage points on the exact same prompt after a model upgrade, and a floating model alias later breaks function calling. What caused each, and what lifecycle policy prevents recurrence?

> [!success]- Show solution
> **Answer:** The classifier is a model-behavior change on the same prompt, fixed by rewriting prompt wording, adding one worked example, and leading with an importance sentence — caught only when tested against customer data. The alias swap silently changed function-call behavior because floating aliases can update without notice. Prevent recurrence by pinning exact model snapshots for agents and judges, treating every model upgrade as a CI-gated code change, pruning legacy prompt workarounds when models improve, rerunning error analysis on new-model outputs, and enforcing a maximum model version age.
>
> **Why:** Provider updates change behavior without warning; pinned snapshots and CI-gated upgrades convert an invisible production risk into a testable release decision.

**Question 5:** You need both a safeguard that blocks PII in real time and a monitor that tracks tone quality across production traffic. Which is a guardrail, which is an eval, and what latency and false-positive requirements apply?

> [!success]- Show solution
> **Answer:** PII blocking is a guardrail: it runs synchronously in the critical path before the user sees output, must execute in milliseconds, and must keep a false-positive rate below 1% so valid outputs are not blocked. Use deterministic fast checks such as regex or schema validation, with fallback, retry, or simpler-path responses when it fires. Tone tracking is an eval: it runs asynchronously on sampled production traffic, can afford slower calibrated LLM judges, and feeds alerts and diagnosis.
>
> **Why:** Guardrails protect users in real time and cannot absorb the latency or false-positive behavior of slow LLM judges, while evals diagnose quality after the response without blocking users.

## References

[1] **Shreya Shankar and Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Production parity, trial isolation, harness engineering, OTel GenAI conventions, CI/CD gating tiers, golden-dataset leakage, guardrails vs evals, and the Swiss Cheese model.

[2] **Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024).** *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Aligns evaluation criteria and graders with human judgment before automating them in an evaluation pipeline.

[3] **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Evaluation-driven development, production failure drift, judge drift, and tiered evaluation thresholds.

[4] **Shunyu Yao, Noah Shinn, Pedram Razavi et al. (2024).** *$\tau$-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — Demonstrates repeated-trial reliability (`pass^k`) and isolated tool environments needed for trustworthy harnesses.
