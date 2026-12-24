---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
  - "Jimenez et al. (2023) — SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
  - "Yao et al. (2024) — τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains"
  - "Zheng et al. (2023) — Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"
  - "Es et al. (2023) — Ragas: Automated Evaluation of Retrieval Augmented Generation"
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
updated: 2026-12-24
---

# 01 — Evaluation harness architecture and frameworks

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]] · Next: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]]

> [!abstract] Abstract
> An evaluation harness is the production-grade test rig that runs an agent inside isolated, reproducible sandboxes, records complete traces, grades outcomes, and emits scores trustworthy enough to gate releases [1]. Because evaluating "the agent" means evaluating the model together with its scaffold, any drift in system prompt, tool schemas, context management, middleware, or sampling parameters invalidates results, and shared sandbox state breaks the independence assumptions behind pass rates and confidence intervals [1][2]. This chapter formalizes harness parity, per-trial isolation, tool-execution fidelity, failure taxonomies, OpenTelemetry GenAI transcript logging, and run manifests, and surveys frameworks including Harbor, Inspect AI, Promptfoo, Braintrust, LangSmith, Langfuse, Arize Phoenix, and DeepEval [1][3][4]. It closes with a reference architecture and the engineering discipline needed to keep scoring logic reproducible.

**In one sentence:** An evaluation harness is the production-grade test rig that runs your agent in isolated, reproducible sandboxes, records complete traces, grades outcomes, and produces scores you can trust to gate releases.

**If you remember only one thing:** Evaluate the exact agent harness — same prompt, tools, compaction, and scaffolding as production — inside a freshly isolated environment for every trial, because scaffold drift and shared state silently invalidate every score.

> [!info] New to evaluation harnesses?
> Imagine testing a race car but swapping in a different engine, stripping off the brakes, and letting every driver start from where the previous driver parked. Even if the lap times look impressive, they tell you nothing about the real car on a real track. An evaluation harness is the controlled test track: identical car (agent scaffold), clean grid slot per run (ephemeral sandbox), full telemetry (structured traces), and a clearly written timing sheet (manifest) so any engineer can rerun the exact test and see what changed.

```mermaid
flowchart LR
    TR["Task Registry<br/>versioned tasks, graders, reference solutions"] --> OR["Orchestrator<br/>concurrency, retries, circuit breakers, manifests"]
    OR --> SB["Ephemeral Sandboxes 1..N<br/>agent harness + tools, clean state"]
    SB --> TS["Transcript and Artifact Store<br/>JSONL traces, diffs, logs, screenshots"]
    TS --> GW["Grader Workers<br/>deterministic checks, calibrated LLM judges"]
    TR --> GW
    GW --> RR["Run Report<br/>pass@k, pass^k, CIs, cost, failure taxonomy"]
    OR --> MF["Run Manifest<br/>git SHA, model snapshot, prompt/tool hashes, image digest"]
    MF --> RR
```

*Figure 1: Reference evaluation harness architecture. The orchestrator schedules isolated trials, the artifact store captures evidence, grader workers turn traces into verdicts, and the manifest binds every score to the exact system that produced it.*

## 1. Agent harness versus evaluation harness

An **agent harness** (scaffold) turns a model into an agent: it processes inputs, orchestrates tool calls, manages context, and returns results. An **evaluation harness** is separate infrastructure that provides tasks and tools, runs trials concurrently, records every step, grades outputs, and aggregates results [1]. When you evaluate "the agent," you evaluate the model and the agent harness together. Any difference in system prompt, tool registry and schemas, context management, model and sampling parameters, middleware, or runtime dependencies creates drift — and drift usually inflates scores. Run a parity review with the production owner, and assert parity in code (prompt hash, tool schema hashes, compaction config) rather than a wiki checklist [1].

> [!note] Formal definition — Production parity
> Let the production agent be a tuple $A_{\text{prod}} = (\theta, p, \mathcal{T}, m, c, \mu)$ and the evaluated agent be $A_{\text{eval}}$. Parity holds when
>
> $$\Delta(A_{\text{prod}}, A_{\text{eval}}) = \mathbb{1}[p_{\text{prod}} \ne p_{\text{eval}}] + \mathbb{1}[\text{hash}(\mathcal{T}_{\text{prod}}) \ne \text{hash}(\mathcal{T}_{\text{eval}})] + \mathbb{1}[\theta_{\text{prod}} \ne \theta_{\text{eval}}] + \dots = 0,$$
>
> where each term checks one scaffold component.
>
> - $\theta$: model identifier and exact snapshot, plus sampling parameters and seed.
> - $p$: system prompt version or hash.
> - $\mathcal{T}$: tool registry and JSON schemas.
> - $m$: context-compaction and memory policy.
> - $c$: middleware, guardrails, and preprocessing.
> - $\mu$: runtime image and dependency versions.
> - $\Delta = 0$ means the eval measures the shipping system; any nonzero term means the score measures a different agent.

**Bad:** trusting a wiki checklist that says "eval uses the production prompt" while the eval scaffold silently omits compaction and one tool.

**Good:** assert prompt hash, tool schema hash, compaction configuration, model snapshot, and runtime image digest automatically in the harness before a run starts, and fail loudly on mismatch [1].

> [!warning] Technical rigor note
> Parity includes **hidden** middleware: output parsers, retry policies, safety classifiers, and token-truncation rules that wrap the model in production. If those layers live in a gateway the eval bypasses, the eval can pass while production rejects or rewrites outputs. Record a hash or version for every layer in the request path, and when a parity assertion cannot be automated yet, mark the eval score as approximate rather than shipping-gate evidence.

The canonical harness contract and full async Python skeleton live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]].

## 2. Trial isolation and clean environments

Because outputs vary between runs, you run multiple trials per task, and every trial must start from clean, isolated state: an ephemeral container from a pinned image digest, a database restored from a read-only snapshot, a workspace reset to the initial commit, restricted network egress, per-trial resource quotas, and unique credentials [1]. A critical trap is the **git-history leak**: Anthropic observed an agent reading earlier trials' commits from a shared repository directory to find answers [1]. Create a fresh repository per trial or copy only the initial working tree without `.git`, and scrub caches, dotfiles with credentials, shell history, and shared mounts. Shared state also causes **correlated failures** (leftover files, stale rows, exhausted memory, shared rate-limit buckets) that break the independence assumption behind pass rates and confidence intervals.

*Table 1: Isolation controls and the failure they prevent.*

| Control | Implementation | Failure prevented |
|---|---|---|
| Fresh sandbox | Ephemeral container from pinned image digest | Leftover files, cross-trial contamination |
| Clean data | Database restored from read-only snapshot | Stale rows, prior mutations |
| Clean workspace | Reset to initial commit; export tree without `.git` | Git-history answer leakage |
| Network boundary | Restricted egress allowlist and mock endpoints | Unintended external side effects |
| Resource quotas | Per-trial CPU, memory, token, cost caps | Noisy-neighbor and burst failures |
| Unique credentials | Per-trial scoped tokens | Privilege leakage and credential reuse |
| Cache and history scrub | Clear caches, dotfiles, shell history, shared mounts | Hidden state leaking across trials |

```python
import uuid
from contextlib import contextmanager

@contextmanager
def isolated_trial(base_image_digest: str, dsn_snapshot: str, repo_commit: str):
    """Provision a clean sandbox for exactly one trial."""
    trial_id = uuid.uuid4().hex
    container = create_container(image_digest=base_image_digest,
                                 egress_allowlist=["mock-tools.internal"],
                                 cpu_limit=2, mem_limit_gb=4)
    try:
        container.exec(f"create database trial_{trial_id} template from {dsn_snapshot}")
        # Export only the working tree; never share .git history across trials
        container.exec(f"git archive {repo_commit} | tar -x -C /workspace")
        container.exec("rm -rf /root/.cache /home/agent/.bash_history")
        yield container, trial_id
    finally:
        destroy_container(container)  # no state survives to the next trial
```

> [!question]- Think first: A trial passes locally but fails in CI every third run, and failures cluster on tasks that use the large fixture repository. What isolation problems should you inspect first?
> **Solution:** Inspect the harness for shared workspace directories, reused containers, inherited git history, shared database state, and per-trial resource quotas. Failures that cluster by fixture or run order usually indicate state leaking between trials or resource exhaustion. Create a fresh container and repository per trial, restore a database template, isolate caches and credentials, and classify infrastructure errors separately. Non-independent trials make pass^k and variance estimates misleading, even if every individual grader is correct.

## 3. Tool fidelity and harness engineering

Pick tool-execution fidelity for the decision being made: **deterministic in-memory mocks** for fast PR checks; **recorded HTTP/MCP fixtures** for realistic offline integration; **containerized mock services** (PostgreSQL, MailHog, MinIO) for stateful outcome verification; and **live staging** for release-candidate exploration [1]. Treat mocks as production code with contract tests, and record fixture versions in the manifest.

*Table 2: Matching tool-execution fidelity to lifecycle stage.*

| Fidelity | Characteristics | Best for | Cost / trade-off |
|---|---|---|---|
| Deterministic in-memory mocks | Fixed returns, milliseconds, fully repeatable | Pull-request smoke checks and routing tests | Low realism; no stateful side effects |
| Recorded HTTP/MCP fixtures | Replay realistic payloads offline | Offline integration regression | Can go stale as APIs evolve |
| Containerized mock services | Real PostgreSQL, MailHog, MinIO instances | Stateful outcome verification, writes | Slower startup; more ops overhead |
| Live staging | Real services with scoped credentials | Release-candidate exploration | Real side effects; nondeterministic |

Engineering essentials [1]:

- **Concurrency and rate limits:** bounded parallelism, exponential backoff with jitter, honor `Retry-After`; never let an unhandled 429 count as an agent failure.
- **Circuit breakers and taxonomy:** wall-clock timeout, max turns, max tokens, cost ceiling; classify each trial as `passed`/`failed`, `timeout`, `turn_limit`/`token_limit`, `agent_error`, `grader_error`, or `infra_error`. Report infrastructure and grader errors separately from agent failures.
- **Transcript logging:** store complete structured transcripts (JSONL) plus diffs, logs, and screenshots. Emit OpenTelemetry spans using GenAI conventions: `gen_ai.operation.name` (for example `invoke_agent`, `execute_tool`), `gen_ai.request.model`, `gen_ai.tool.name`, and token usage, plus task ID, trial index, and suite version on the trial span.
- **Run manifests:** git SHA and dirty state, exact model snapshot, prompt version/hash, tool schema hash, sampling parameters and seed, dataset version, grader and judge versions, sandbox image digest, framework version, and timestamp.

```python
from enum import Enum

class TrialStatus(str, Enum):
    PASSED = "passed"
    FAILED = "failed"
    TIMEOUT = "timeout"
    TURN_LIMIT = "turn_limit"
    TOKEN_LIMIT = "token_limit"
    AGENT_ERROR = "agent_error"
    GRADER_ERROR = "grader_error"
    INFRA_ERROR = "infra_error"

def classify_trial(exc: Exception | None, timed_out: bool, turns: int,
                   max_turns: int, tokens: int, max_tokens: int) -> TrialStatus:
    if exc is not None:
        if isinstance(exc, (InfraError,)): return TrialStatus.INFRA_ERROR
        if isinstance(exc, (GraderError,)): return TrialStatus.GRADER_ERROR
        return TrialStatus.AGENT_ERROR
    if timed_out: return TrialStatus.TIMEOUT
    if turns >= max_turns: return TrialStatus.TURN_LIMIT
    if tokens >= max_tokens: return TrialStatus.TOKEN_LIMIT
    return None  # fall through to grader-based passed/failed
```

> [!question]- Think first: Your nightly run reports 78% pass@1, but 40% of failing trials have status unknown and no transcript, and the same task fails in bursts. What harness defect is most likely, and how do you fix it?
> **Solution:** The harness lacks per-trial timeout and exception classification, and it is losing transcripts when trials die. Add wall-clock, turn, token, and cost circuit breakers; classify timeout, turn_limit, token_limit, agent_error, grader_error, and infra_error; persist partial transcripts in a finally block; and isolate trial state so bursts are not correlated infrastructure failures. An unknown status is not a verdict, and mixing infrastructure failures into the pass rate turns harness instability into fake capability regression.

## 4. Framework landscape and reference architecture

Open-source and commercial frameworks differ in focus [1]. LLM-judge integrations inside these platforms must still follow judge-calibration practice [3], and RAG-specific metrics such as faithfulness can be wired in as grader workers [4].

*Table 3: Evaluation framework landscape by primary focus and operational trade-offs.*

| Framework | Model | Primary strength | Best when | Watch-outs |
|---|---|---|---|---|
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
    TR["Task Registry"] --> OR["Orchestrator"]
    OR --> SB["Ephemeral Sandboxes"]
    SB --> TS["Transcript and Artifact Store"]
    TS --> GW["Grader Workers"]
    TR --> GW
    GW --> RR["Run Report"]
    OR --> MF["Run Manifest"]
    MF --> RR
```

*Figure 2: Minimal harness loop for a first working suite. Start with task registry, orchestrator, isolated sandboxes, artifact store, graders, and a manifest-bound report before layering dashboards or experiments.*

> [!question]- Think first: Your team has spent two weeks comparing eval frameworks and has not run a single task. What should you change?
> **Solution:** Pick the framework that best fits the current stack and workflow, build a small suite of 20–50 real tasks, and invest the next iteration in task quality and grader calibration. Framework features do not create signal; unambiguous tasks, reliable graders, and transcript review do. Switching frameworks later is cheaper than delaying evaluation while agents ship.

## 5. Worked scenario: reproducing a regression from last month's nightly run

The manifest must let another engineer rerun the exact agent, tasks, environment, and scoring logic, and audit which variable changed [1]. Essential fields: git SHA and dirty state, model ID and snapshot, prompt version/hash, tool schema hash, sampling params and seed, dataset version, grader and judge versions, sandbox image digest, framework version, and timestamp. A trial that hits the turn limit should be recorded as `turn_limit` with its partial transcript, not as a generic agent failure.

```python
import hashlib, json, datetime

def build_manifest(scaffold, dataset, graders, image_digest):
    return {
        "git_sha": git_sha() + ("-dirty" if git_dirty() else ""),
        "model_snapshot": scaffold.model.snapshot_id,
        "prompt_hash": hashlib.sha256(scaffold.system_prompt.encode()).hexdigest(),
        "tool_schema_hash": hashlib.sha256(
            json.dumps(scaffold.tool_schemas, sort_keys=True).encode()).hexdigest(),
        "sampling": {"temperature": scaffold.temperature,
                     "top_p": scaffold.top_p, "seed": scaffold.seed},
        "dataset_version": dataset.version,
        "grader_versions": {g.name: g.version for g in graders},
        "sandbox_image_digest": image_digest,
        "framework_version": FRAMEWORK_VERSION,
        "timestamp": datetime.datetime.now(datetime.UTC).isoformat(),
    }
```

*Table 4: Run manifest fields and what each one lets an engineer audit.*

| Field group | Example fields | Audit question answered |
|---|---|---|
| Code state | git SHA, dirty state | Did code change between runs? |
| Model state | exact model snapshot, sampling seed | Did the model or sampling drift? |
| Prompt and tools | prompt hash, tool schema hash | Did instructions or tools change? |
| Evaluation assets | dataset version, grader/judge versions | Did the test change? |
| Environment | sandbox image digest, framework version | Did infrastructure change? |
| Provenance | timestamp, task ID, trial index | When and which trial produced this score? |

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

### Question 1

Your eval scaffold uses a shorter system prompt and a simplified tool schema, and it reports 85% pass@1 while production users report frequent tool-argument errors. What is the most likely root cause, and what should you verify first?

> [!success]- Show solution
> **Answer:** Production parity drift. The evaluation scaffold differs from the production harness, so the score measures a different system. Verify the exact system prompt version, tool registry and schema hashes, compaction policy, model parameters, middleware, and runtime image; then rerun the suite through the production agent harness with only the external side effects swapped for mocks.
>
> **Why:** Evaluating a simplified scaffold hides failures caused by real tool schemas and prompt constraints, which makes offline scores poor predictors of production behavior.

### Question 2

A coding eval reuses one workspace directory across all trials. An agent starts solving tasks by reading commits from previous trials. Identify the leak and list three harness changes that eliminate it.

> [!success]- Show solution
> **Answer:** The leak is inherited git history, reflogs, untracked files, and stashes from earlier trials. Eliminate it by giving each trial an ephemeral container, exporting only the initial working tree with a fresh single-commit repository or no prior history, and destroying the workspace after each trial; also clear caches, shell history, credentials, and shared mounts.
>
> **Why:** Shared state both inflates performance through answer leakage and creates correlated failures that break the independence assumptions behind pass rates.

### Question 3

Choose a tool execution approach for each case: (a) a fast PR gate checking prompt routing; (b) a nightly integration test that verifies a refund row was written to PostgreSQL; (c) a release-candidate evaluation against a live staging API.

> [!success]- Show solution
> **Answer:** (a) Deterministic in-memory mocks. (b) Containerized mock services with a seeded PostgreSQL instance and state-check graders. (c) Live staging sandbox with pinned credentials, egress allowlists, budgets, and explicit cost and latency tracking.
>
> **Why:** Match fidelity to the decision being made and the lifecycle stage; higher fidelity costs more and is less deterministic, so reserve it for decisions that need it.

### Question 4

A trial hits the maximum turn limit. The harness catches the exception as a generic failure and records it as an agent failure. Why is this classification harmful, and what should it record?

> [!success]- Show solution
> **Answer:** It conflates a budget breaker with a wrong answer and hides that the agent looped or the task budget was too small. The harness should record status `turn_limit` (or `token_limit` for token exhaustion), preserve the partial transcript and tool-call trace, and report budget-breaker rates separately from task failures.
>
> **Why:** Accurate failure taxonomy distinguishes capability regressions from harness limits and makes transcript diagnosis possible.

### Question 5

You need to reproduce a regression from last month's nightly run. Which run manifest fields are essential, and what should each field let you check?

> [!success]- Show solution
> **Answer:** Essential fields include git SHA and dirty state, model ID and exact snapshot, prompt version or hash, tool schema version or hash, sampling parameters and seed, dataset version, grader and judge versions, sandbox image digest, framework version, and timestamp. Together they let you rerun the same agent, tasks, environment, and scoring logic, and audit which variable changed between runs.
>
> **Why:** Without a manifest, a score change cannot be attributed to the agent, model, dataset, or grader, so regression analysis becomes guesswork.

### Question 6

Your organization requires evaluation traces and LLM-judge data to stay in your own infrastructure, and your Python team wants eval assertions to run inside pytest. Which framework pair is the best starting point, and why?

> [!success]- Show solution
> **Answer:** Langfuse for self-hosted tracing and evaluation, paired with DeepEval for pytest-native metrics; Inspect AI is also a strong option if you need an open-source Python agent sandbox harness.
>
> **Why:** Langfuse satisfies data residency through self-hosting, while DeepEval integrates metrics into the existing pytest CI workflow; the choice follows hard constraints before feature comparison.

### Question 7

A reviewer asks why transcripts are stored alongside grader scores and why GenAI spans use `gen_ai.operation.name`. Explain both.

> [!success]- Show solution
> **Answer:** Transcripts are the evidence needed to tell whether a failure is a genuine agent mistake, a grader bug, an ambiguous task, or an infrastructure error, and they let teams audit suite quality over time. `gen_ai.operation.name` classifies spans such as `invoke_agent` and `execute_tool` under OpenTelemetry GenAI semantic conventions, so agent turns and tool calls connect to standard tracing backends and can be filtered, compared, and correlated with scores.
>
> **Why:** Scores alone cannot distinguish a broken eval from a broken agent, and semantic-convention spans make traces portable across observability tools.

### Question 8

A nightly run reports that pass@1 fell from 80% to 74%, but 18 of the 26 new failures have status `infra_error`. What should the report show, and why must infrastructure errors be excluded from the capability pass rate?

> [!success]- Show solution
> **Answer:** The report should show both the raw pass rate and the valid-trial pass rate excluding `infra_error` and `grader_error`, plus a breakdown by status. Infrastructure errors mean the trial never measured the agent, so including them misattributes harness instability to capability regression. Investigate the infra failures separately (quota exhaustion, network, container startup) before declaring a model regression.
>
> **Why:** A pass-rate denominator contaminated by non-agent failures turns operational problems into misleading capability trends.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. Harness architecture, production parity, trial isolation, tool fidelity, failure taxonomy, OpenTelemetry GenAI spans, run manifests, and framework landscape.

[2] Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — illustrates reproducible test-harness evaluation for repository-level agent tasks.

[3] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — analyzes LLM judge agreement, biases, and calibration requirements for grader workers.

[4] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — automated faithfulness and relevance metrics that can be wired into harness grader worker pools.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, the Swiss Cheese model, and saturation]]
