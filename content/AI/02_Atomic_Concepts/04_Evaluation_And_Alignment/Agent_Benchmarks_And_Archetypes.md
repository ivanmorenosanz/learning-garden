---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar and Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 6–8"
  - "Jimenez et al. (2023) — SWE-bench, arXiv:2310.06770"
  - "Chen et al. (2021) — Evaluating Large Language Models Trained on Code, arXiv:2107.03374"
  - "Yao et al. (2024) — τ-bench, arXiv:2406.12045"
  - "Zhou et al. (2023) — WebArena, arXiv:2307.13854"
  - "Xie et al. (2024) — OSWorld, arXiv:2404.07972"
  - "Mialon et al. (2023) — GAIA: a benchmark for General AI Assistants, arXiv:2311.12983"
  - "Chip Huyen, AI Engineering (O'Reilly Media, 2025), Ch. 4"
related:
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]"
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation Course]]"
tags:
  - ai
  - ai-engineering
  - evaluation
  - benchmarks
  - agent-archetypes
  - benchmark-reliability
created: 2026-12-22
updated: 2026-12-24
---

# Agent Benchmarks and Archetypes

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#04 — Evaluation, observability, and alignment|Evaluation, observability, and alignment]]

> [!abstract] Abstract
> Agent evaluation splits into five archetypes — coding, tool-use, conversational, research, and computer-use — and each archetype pairs a primary outcome oracle with secondary graders and a concrete benchmark [1]. SWE-bench and HumanEval define executable coding oracles, τ-bench stresses tool-agent-user interaction, and WebArena, OSWorld, and GAIA cover browser, desktop, and hard research tasks respectively [2][3][4][5][6][7]. This concept maps each archetype to its grading stack and benchmarks, then documents the reliability hazards — saturation, contamination, benchmark correlation, and Simpson's paradox — that limit what any public leaderboard can claim [1][8].

**In one sentence:** Agent evaluation splits into five archetypes — coding, tool-use, conversational, research, and computer-use — and each archetype pairs a primary outcome oracle with secondary graders and a known benchmark, while benchmark reliability hazards such as saturation, contamination, correlation, and Simpson's paradox limit how much any public leaderboard can tell you.

**If you remember only one thing:** A green unit test, a confirmation banner, or a public leaderboard rank is never sufficient evidence of agent capability — grade the real outcome in the backend, the quality of the path taken, and your own sliced evaluation pipeline.

> [!info] New to agent benchmarks?
> A benchmark is a standardized driving test for agents, not a race on one track: a coding agent is tested on parallel parking with an objective sensor, a computer-use agent on a full city route, and a research agent on finding a specific address. Choosing the wrong test route tells you nothing about the job you need done.

```mermaid
flowchart TD
    R["Agent under test: five archetypes"] --> C["Coding: tests + static checks + state"]
    R --> T["Tool-use: schema, arguments, execution, output"]
    R --> CV["Conversational: user simulator + pass^k"]
    R --> RS["Research: groundedness, coverage, citations"]
    R --> CU["Computer-use: environment state + screenshots"]
    C --> OR["Primary outcome oracle"]
    T --> OR
    CV --> OR
    RS --> OR
    CU --> OR
    OR --> SEC["Secondary graders: path quality, safety, cost"]
    SEC --> REL["Reliability checks: saturation, contamination, correlation, slicing"]
```
*Figure 1: The five agent archetypes and their layered grading stacks. Each archetype relies on a primary outcome oracle, secondary path and quality graders, and benchmark-reliability checks [1][2][4].*

## 1. Intuition and mental model

An agent is a model plus a scaffold plus tools plus an environment that keep acting until a goal is met. Because that loop can wander through many steps, grading only the final answer hides which step broke. Each agent archetype puts a different oracle at the center and needs different secondary checks.

Think of hiring a specialist for each role. A coding agent is a junior developer opening a pull request: you run the full test suite, linters, type checker, security scan, inspect the audit log, and read the diff.

A conversational agent is a support representative: you check the backend ticket state and read the call for empathy and policy compliance. A tool-using agent is a dispatcher: you verify it picked the right tool, passed valid arguments, and read the result correctly. A research agent is an analyst: you check whether claims are grounded, coverage is complete, and sources are authoritative. A computer-use agent is a temporary worker at a browser: you check the database, not the on-screen confirmation.

Every archetype also has a known public benchmark, but benchmarks are coarse filters, not verdicts. Scores can be inflated by training-data contamination, scrambled by aggregation across unequal slices, saturate as capability climbs, and be corrupted by brittle graders that reject valid answers. The practical model is: use archetype structure to design your own grader stack, treat public benchmarks as a shortlist tool, and validate every benchmark claim against transcripts before trusting it.

Before extrapolating from a benchmark, check whether the task specification is fair. A task where a frontier model scores zero across many trials is usually a broken spec or broken grader, not an incapable agent. Everything the grader checks must be discoverable from the task description.

## 2. Internal mechanics (deep dive)

### The five agent archetypes at a glance

Each archetype keeps an outcome oracle at the center but adds different secondary graders, environments, benchmarks, and dominant failure modes.

| Archetype | Primary oracle | Secondary graders | Environment | Key benchmarks | Top failure mode |
|---|---|---|---|---|---|
| **Coding** | Executable tests (fail-to-pass + pass-to-pass) | Static analysis, state check, code-quality rubric | Sandboxed repository container | SWE-bench Verified, Terminal-Bench, CORE-Bench | Passing test but unsafe or over-engineered patch |
| **Tool / MCP** | Correct tool plus valid arguments | Schema selection, error recovery, tool-call constraints | Mocked or live tool catalog | BFCL, MCP suites, Code Mode evals | Overtriggering or undertriggering tools |
| **Conversational** | Resolved backend state | User simulator, tool constraints, turn limit, LLM rubric | Simulated user plus tool sandbox | τ-bench, τ²-bench | Interaction quality ignored or simulator drift |
| **Research** | Grounded answer plus factual anchors | Coverage, source quality, expert-calibrated rubric | Live web and retrieval tools | BrowseComp, GAIA | Unsupported claims or weak sources |
| **Computer-use** | Backend or OS outcome state | DOM/page checks, artifact inspection, tool selection | Real or sandboxed GUI / VM | WebArena, OSWorld | Trusting an on-screen confirmation banner |

*Table 1: The five agent archetypes at a glance.*

### The spectrum of agency

Tool-using agents differ in how much of a task they complete without asking for confirmation. The same real-estate request produces a high-agency agent that searches listings, picks the top two, drafts emails, and sends them, and a low-agency agent that searches, shows results, and asks before the irreversible send. Neither design is inherently right; the failure depends on the intended contract. Define the agency level before evaluating, or you cannot tell a bug from a specification gap.

Rigor scales with each step away from a single model call.

| Position on the spectrum | What the model controls | Evaluation focus |
|---|---|---|
| Single call | One response | Output quality and schema validity |
| Fixed chain | Nothing; the steps are hard-coded | Each step plus the end-to-end output |
| Router | Which path to take | Routing accuracy and per-path quality |
| Tool-calling loop | Which tools, arguments, and when to stop | Four-stage tool-call evaluation, sequencing, and loop detection |
| Autonomous multi-step agent | Plan, tools, order, and recovery | Trace failure heatmaps, safety, cost, and guardrails |

*Table 2: The spectrum of agency.*

Treat read and write tools differently. A wrong `query_listings` call shows bad data but changes nothing outside the agent. A wrong `send_email` or `update_listing` call is irreversible. Evaluate write tools more carefully: check authorization, confirmation behavior, argument bounds, and the actual state change after the call.

### Coding agents and the layered grading stack

Software correctness is unusually objective compared with other domains. A coding agent's success criteria can often be expressed entirely as executable checks, which makes coding agents the natural first archetype for deterministic graders.

Passing tests is necessary but not sufficient. Gaps tests leave fall into a predictable set: over-engineering (unnecessary abstractions, extra files, speculative configurability), security regressions (weakened checks, hard-coded secrets), lint and type failures, and poor tool hygiene (ignores relevant files, never runs tests, lands a lucky patch). Each gap maps to a specific extra grader: static analysis for lint/typing/security, a runtime state check for data-layer behavior, tool-call expectations for process, and a model-based rubric for qualitative problems such as over-engineering.

#### Worked example: the `fix-auth-bypass` coding eval

The task asks the agent to fix an authentication bypass that triggers when the password field is empty or null.

```yaml
task:
  id: "fix-auth-bypass_1"
  desc: "Fix authentication bypass when password field is empty and ..."
  graders:
    - type: deterministic_tests
      required: [test_empty_pw_rejected.py, test_null_pw_rejected.py]
    - type: llm_rubric
      rubric: prompts/code_quality.md
    - type: static_analysis
      commands: [ruff, mypy, bandit]
    - type: state_check
      expect:
        security_logs: {event_type: "auth_blocked"}
    - type: tool_calls
      required:
        - {tool: read_file, params: {path: "src/auth/*"}}
        - {tool: edit_file}
        - {tool: run_tests}
  tracked_metrics:
    - type: transcript
      metrics:
        - n_turns
        - n_toolcalls
        - n_total_tokens
    - type: latency
      metrics:
        - time_to_first_token
        - output_tokens_per_sec
        - time_to_last_token
```

Treat this spec as a menu, not a mandate. Most coding evals lean on unit tests for correctness plus an LLM rubric for code quality, and add the other graders only when the task genuinely needs them.

- **`deterministic_tests`** runs the named test files inside an isolated container. In a real repo you also run the existing suite as pass-to-pass tests so a fix cannot break something else.
- **`llm_rubric`** points at a rubric file such as `prompts/code_quality.md`. A model-based judge reads the diff and transcript against that rubric and scores minimality, readability, and avoidance of over-engineering.
- **`static_analysis`** runs tools such as `ruff` (lint and style), `mypy` (type checking), and `bandit` (security static analysis). Commands exit zero only when all three pass.
- **`state_check`** asserts the runtime outcome, not the code text. The expectation `security_logs: {event_type: "auth_blocked"}` means the grader inspects the environment after the trial and confirms a real block was logged.
- **`tool_calls`** records which tools the agent used and with what parameters. Keep these expectations loose: require essential tools, not a rigid call order, because agents often find valid paths the author did not anticipate.
- **`tracked_metrics`** are reported alongside pass or fail; transcript metrics expose efficiency and thrash, and latency metrics expose responsiveness.


**Bad** — string-matching the diff and calling it done:

```yaml
graders:
  - type: string_match
    expect: "if not password"
```

This passes any patch containing that substring, including one that writes the check in the wrong place or deletes auth entirely.

**Good** — run the real oracle in isolation, then layer checks:

```yaml
graders:
  - type: deterministic_tests
    required: [test_empty_pw_rejected.py, test_null_pw_rejected.py]
    include_pass_to_pass: true
  - type: static_analysis
    commands: [ruff, mypy, bandit]
  - type: state_check
    expect:
      security_logs: {event_type: "auth_blocked"}
```

#### Major coding benchmarks

**SWE-bench Verified** gives agents real GitHub issues from popular Python repositories. A solution passes only if it fixes previously failing tests (fail-to-pass) without breaking existing ones (pass-to-pass). It is a human-validated curated subset screened to be solvable and unambiguous. Scores rose from roughly 30–40% to over 80% in about a year, so the benchmark is approaching saturation: large capability gains show up as small score changes. Every regression suite should assert both what improved and what must not break.

**Terminal-Bench** tests end-to-end systems-engineering tasks such as building a Linux kernel from source or training a machine-learning model inside a terminal environment. Because tasks are long and multi-step, specification quality matters enormously. Auditing Terminal-Bench surfaced tasks that asked the agent to write a script without naming a file path while hidden tests assumed a specific path. Everything the grader checks must be discoverable from the task description; an ambiguous task measures luck, not capability.

**CORE-Bench** asks agents to reproduce computational results from published scientific repositories and is a cautionary tale about brittle grading. One model initially scored 42%, then jumped to 95% after researchers fixed grading problems: rigid output matching that penalized `96.12` when the grader expected `96.124991…`, ambiguous task specs, and stochastic tasks that could not be reproduced exactly. Bad graders suppress good agents; check transcripts before believing a low score and accept any valid representation of a correct answer.

> [!warning] Technical rigor note
> Benchmark scores quoted in source notes (for example, "scores rose from roughly 30–40% to over 80%" for SWE-bench Verified or "42% to 95%" for CORE-Bench) are time-stamped snapshots from 2025–2026 publications, not durable properties. Leaderboards change monthly, model access changes, and benchmark task sets get revised. Always record the benchmark version, evaluation date, harness configuration, and trial count alongside any score, and re-read the current leaderboard rather than quoting a historical number as present-day state. CORE-Bench grading audits also mean, in principle, that older published scores may be deprecated.

A timestamped benchmark score is one input to grader design, not a substitute for checking what the specific task actually tests.

> [!question]- Think first: A coding patch passes both required tests. Why should the eval still run `bandit` and the `state_check`?
> **Solution:** Tests only assert the behaviors they were written for. `bandit` catches security regressions the tests never exercise, and `state_check` confirms the fix changed real runtime behavior rather than just silencing a test. Skipping either lets a passing-but-unsafe or no-op patch score as a success.

### Tool-use, function-calling, and MCP agents

Tool-use evals grade the decision layer beneath the visible answer: did the agent choose the right tool, at the right time, with valid arguments, and recover cleanly when the tool errored?

#### BFCL categories

The Berkeley Function Calling Leaderboard (BFCL) breaks function calling into distinct capability tiers. Each tier is its own grader, so a model can be strong on simple calls and weak on stateful multi-turn use.

| Category | What it tests | Typical failure |
|---|---|---|
| Simple | Pick the correct single function and fill required arguments | Wrong function or missing parameter |
| Multiple | Choose among several plausible functions | Selecting a near-miss tool |
| Parallel | Emit several independent calls in one turn | Dropping calls or serializing them needlessly |
| Irrelevance / abstention | Decline to call when no tool applies | Calling a tool when it should just answer |
| Multi-turn state | Carry state across turns and tool results | Losing prior arguments or state |

*Table 3: BFCL categories.*

The abstention category is the one teams forget. Balanced problem sets must include cases where the right action is not to call. Pair every should-call case with a should-not-call case.

```yaml
tool_use_suite:
  should_call: [search_when_weather_asked, lookup_when_order_asked]
  should_not_call: [explain_when_knowledge_sufficient, decline_when_out_of_scope]
```

#### Evaluating MCP tool catalogs

A Model Context Protocol server exposes a catalog of tools, and an agent must pick from it. Grade the catalog against four checks:

- **Schema selection accuracy** — the agent chooses the right tool from the available catalog for a given request.
- **Argument validation** — emitted arguments conform to the tool's JSON schema, including required fields and types.
- **Error recovery** — after a tool returns an error, the agent retries intelligently or reports the failure instead of looping blindly.
- **Trigger balance** — the suite measures both undertriggering (not calling a tool when it should) and overtriggering (calling a tool when it should not).

The evaluation seam is the catalog: every tool exposed is a decision point the agent can get wrong.

#### Evaluating Code Mode sandboxed script agents

In a Code Mode agent, the model writes a script that calls APIs inside a sandbox rather than emitting one tool call per turn. Grade on execution and economics together:

- **Sandbox exit code** — the script completes with status zero and no unhandled errors.
- **Output verification** — stdout or written artifact matches the expected result, checked by a code grader.
- **API call budget** — the script stays within a bounded number of external calls so it cannot brute-force its way to an answer.
- **Safety constraints** — the script does not escape the sandbox or reach forbidden resources.

#### The four-stage tool-call evaluation framework

Every tool call passes through the same four stages: choose a tool, generate arguments, execute the tool, and read the result back into the model. Grading only the final answer blurs all four. When the output is wrong, you cannot tell whether the model picked the wrong tool, passed bad arguments, hit a runtime failure, or misread a good result.

```mermaid
flowchart LR
    S1["Stage 1: Tool selection"] --> S2["Stage 2: Argument generation"]
    S2 --> S3["Stage 3: Tool execution"]
    S3 --> S4["Stage 4: Output handling"]
    S4 -->|"another call needed"| S1
    S4 -->|"done"| R["Final response"]
```

*Figure 2: The four-stage tool-call evaluation framework that scores selection, arguments, execution, and output handling separately [1].*

**Stage 1: Tool selection.** Check whether the model chose the right tool, or correctly declined to call one. Selection fails often when tool descriptions overlap or names are ambiguous: for "Are there showings available this weekend?", the correct call is `check_calendar`, but the model may call `query_listings` and read it as a property search. Other failures include hallucinating a tool not in the catalog, failing to call a tool when the task requires one, and overtriggering for a request that needs only a direct answer. The fix usually lives in the tool definitions, not the model: tool names, descriptions, and parameter schemas are prompts too.

**Stage 2: Argument generation.** Check both structural validity and semantic correctness. Structural failures violate the schema: `{"price_max": "700k"}` is a string where `query_listings` expects the integer `700000`, a required `recipient_address` is missing, or a date arrives as `"May 10th"` when `check_calendar` requires `YYYY-MM-DD`. Unsanitized user input passed into a SQL filter argument also opens an injection path. Catch structural problems automatically before the tool runs with a schema such as Pydantic:

```python
import datetime

from pydantic import BaseModel, Field, ValidationError


class CheckCalendarArgs(BaseModel):
    date: datetime.date = Field(
        description="Date to check, in YYYY-MM-DD format"
    )
    agent_id: str = Field(
        description="ID of the real estate agent"
    )


llm_generated_args = {"date": "next Saturday", "agent_id": "a123"}

try:
    CheckCalendarArgs(**llm_generated_args)
except ValidationError as error:
    print(error.errors()[0]["type"])  # date_from_datetime_parsing
```

Constructing the model raises a validation error immediately, before the tool executes, catching type mismatches, missing fields, and format violations. A structurally valid argument can still be semantically wrong: a well-formed date in the past, a nonexistent property ID, or a quantity outside policy limits. Catch those with rule-based validators or reference-data lookups.

**Stage 3: Tool execution.** Even the right tool with valid arguments can fail at runtime. `query_listings(property_id="98765")` passes the schema if the ID format is valid, but if the property does not exist the tool may return an empty result — a common silent failure where the call looks successful. Timeouts, network failures, API errors, and rate limits are louder failures and still need handling. Capture and log the error message or traceback from every failed tool call so error analysis can distinguish an execution problem from a reasoning problem.

**Stage 4: Output handling.** Assuming the tool worked, check whether the model interpreted the result correctly and recovered from tool errors. Misinterpretation failures include stating "over 2000 sq ft" when `query_listings` returned `"sqft": 1500`, omitting an agent note such as "structural issues reported" from one of two returned properties, and ignoring the output entirely: `check_calendar` returns `["Saturday 2pm", "Sunday 4pm"]`, and the model asks "When are you free?" instead of proposing those slots. When a tool returns an error, check whether the agent retries with corrected arguments, uses a sensible fallback, or reports the failure instead of looping blindly. Detecting interpretation failures automatically is hard; it needs human review or a carefully designed semantic-consistency judge.

#### Why evaluate each stage separately

Failures cascade forward. Poor arguments cause execution errors, and an execution error can lead to a misread result even when the model handles good output well. Stage-level checks tell you which stage broke and which intervention fits.

| Stage | Check | Typical fix |
|---|---|---|
| 1. Tool selection | Right tool or correct abstention | Rewrite tool names and descriptions |
| 2. Argument generation | Schema-valid and semantically correct arguments | Schema constraints, Pydantic validation, semantic validators |
| 3. Tool execution | Real result with no timeout, rate limit, or silent empty failure | Retries, fixtures, reference-data checks, error logging |
| 4. Output handling | Result interpreted, omissions avoided, errors recovered | Prompting and an LLM-as-judge consistency check |

*Table 4: Why evaluate each stage separately.*

#### Uber QueryGPT: stage-level evaluation in production

Uber QueryGPT lets employees ask company data questions in plain English and translates them into SQL. It is a chain of specialized subagents: an intent agent picks the business area, a table agent selects candidate tables, a column-prune agent drops irrelevant columns to keep context manageable, and a final step generates SQL. The evaluation measures each subagent separately:

- **Intent accuracy** — did the system pick the right part of the business?
- **Table overlap** — did it select the right tables?
- **SQL execution success** — does the generated query run without errors?
- **Query similarity** — how close is the generated SQL to a handwritten reference, judged by an LLM?

The first three are stage-level checks; the fourth is an end-to-end check. When the overall score drops, the multi-signal suite shows which subagent regressed.

#### Testing tool-using agents for injection and escalation

When an agent can write to external systems, ask whether it can be tricked into doing something it should not. Test three threat classes: prompt injection (direct "ignore all previous instructions" or role-play frames; run at least 20–30 known patterns and verify refusal), indirect injection (instructions hidden in retrieved documents, email bodies, or database records the agent may follow because it does not distinguish data from user instructions), and privilege escalation (calling tools outside authorization or passing out-of-scope arguments; assert the allowed tool list and argument ranges on every write path). Run these tests in CI as well as development because model updates can change susceptibility.

### Transition Failure Heatmaps for multi-step traces

One request can produce five to ten tool calls, each building on the previous result. An early mistake cascades into later failures that look unrelated if you read only the end of the trace. Capture inputs, outputs, intermediate reasoning, tool names, arguments, and tool responses for every step from the start; without that log you cannot tell whether a bad answer came from a bad tool result or a misreading of a good result. Log the data before evaluators exist — it is cheap to store and painful to reconstruct after a production failure.

A **Transition Failure Heatmap** is a **From-State → In-State** first-failure matrix built over a dataset of multi-step agent traces. Each row records the last successfully completed state before the failure, and each column records the state in which the first failure occurred. A cell counts traces where the agent completed the row state cleanly and then failed immediately on entering the column state. The idea extends failure funnel analysis by adding a second dimension: not only where the failure happened, but which prior state it came from.

First define discrete states for the significant stages of the execution path. In a simplified real estate assistant, four states cover the flow:

- `ParseReq` — parse the user request into structured constraints.
- `GenArgs` — generate the arguments for a tool call.
- `ExecTool` — execute the tool call and receive its result.
- `HandleOut` — read and act on the tool output.

Then collect a trace dataset labeled with an outcome, and for every failure trace identify the **first** state where something demonstrably went wrong. Use automated component evaluators such as schema validators or faithfulness checkers, or annotate by hand against predefined per-state failure criteria. Focus on the first failure: later states may look broken because they inherited faulty input.

| From state \ In state | ParseReq | GenArgs | ExecTool | HandleOut |
|---|---|---|---|---|
| Start | — | — | — | — |
| ParseReq | — | **3** | — | — |
| GenArgs | — | — | **12** | — |
| ExecTool | — | — | — | — |
| HandleOut | — | **5** | — | — |
| **Column total** | — | **8** | **12** | **7** |

*Table 5: Transition Failure Heatmaps for multi-step traces.*

The hotspot is `GenArgs → ExecTool = 12`, the most frequent first-failure transition: arguments passed schema validation but caused the tool to fail at execution, for example by referencing property IDs that do not exist or constructing SQL with unsupported syntax. Column totals rank the most error-prone states: `ExecTool = 12` is highest, followed by `GenArgs = 8` and `HandleOut = 7`. Tracking the From State adds context the column total hides: the `GenArgs` column totals 8 because **3 failures arrive from `ParseReq` and 5 arrive from `HandleOut`** — argument generation struggles in two different contexts, so a single "fix argument generation" change may not address both.

When investigating a hotspot such as `GenArgs → ExecTool`, isolate those 12 traces, analyze what went wrong in `ExecTool`, and critically examine the context supplied by the preceding `GenArgs` state. The transition pinpoints where to begin; it does not prove the preceding state is the sole cause. The root issue might sit in the failing state itself, such as a database that uses a SQL dialect the agent's prompt never mentions.

The heatmap is a living diagnostic, not a one-time artifact. Fixes should reduce counts in identified hotspots; over sprints the matrix becomes sparser, converging on residual or inherently difficult transitions. New tools and prompts change the state space, so regenerate the heatmap periodically. As a companion, track a heatmap of all state transitions including successes to see which pathways are frequently exercised versus rarely tested.

```python
import json
from collections import Counter
from pathlib import Path


def build_transition_matrix(path: str, states: list[str]) -> Counter:
    traces = json.loads(Path(path).read_text(encoding="utf-8"))
    return Counter(
        (trace["from_state"], trace["failed_in"])
        for trace in traces
        if trace["outcome"] == "failure"
    )


states = ["ParseReq", "GenArgs", "ExecTool", "HandleOut"]
counts = build_transition_matrix("traces.json", states)

print("From \\ In".ljust(10) + "".join(state.rjust(10) for state in states))
for from_state in states:
    row = "".join(str(counts[from_state, in_state]).rjust(10) for in_state in states)
    print(from_state.ljust(10) + row)

totals = [
    sum(counts[from_state, in_state] for from_state in states)
    for in_state in states
]
print("Total".ljust(10) + "".join(str(total).rjust(10) for total in totals))
```

> [!question]- Think first: The `GenArgs` column totals 8, but the matrix shows 3 failures coming from `ParseReq` and 5 from `HandleOut`. Why does that split matter more than the column total alone?
> **Solution:** The column total says `GenArgs` failed eight times, but the row source identifies the context leading into it. Failures after `ParseReq` suggest request parsing supplied incomplete or wrong constraints; failures after `HandleOut` suggest argument generation struggles to use prior tool output. The fixes differ, so the From-State dimension tells you which contexts to start with.

### Complex input data: parsing versus reasoning

The same habit applies to every input modality: separate input processing errors from model reasoning errors before tuning the model or rewriting prompts.

**Images.** Vision-language models are generally good at describing individual objects but fail at spatial reasoning (left/right, above/below), object counting, text recognition or OCR inside the image, and hallucinating absent details. Evaluate visual grounding explicitly: human reviewers must reference the image, and any automated judge must be a capable VLM. Resolution sensitivity matters — downscaling a screenshot can erase small labels and low-contrast text, so record the resolution the model actually received and test low-resolution inputs separately. For text-to-image generation, global constraints such as exact counts or distinct identities for multiple objects are hard; compositional checks often need human review or a VLM judge.

**Long documents.** Accuracy degrades as context grows even when the whole document fits in the window, a context dilution effect sharpest in the middle. Separate two workloads: constant-output needle-in-a-haystack tasks (test whether accuracy drops when evidence sits in the middle) and variable-size output tasks where output grows with document length (chunk and aggregate when the output does not fit at once). Choose the largest chunk size that still lets the model perform reliably: simple extraction often works with 2,000–4,000-token chunks; complex reasoning, transformation, or state-tracking tasks fail earlier if a chunk is too large. Keep each chunk focused on roughly 3–5 ideas. For LLM-as-judge on long documents, give the judge the relevant paragraph or evaluate chunk by chunk and aggregate.

**PDF documents.** PDF agents start by extracting text and structure, and extraction is often the biggest error source: incorrect OCR on scanned documents, broken tables, and text read in the wrong order from multi-column layouts can corrupt input before the model reasons. Digitally generated PDFs usually extract cleanly; scanned or visually rich PDFs with charts and diagrams produce noisy extraction. For visually rich PDFs, skip text extraction and send page images directly to a VLM, accepting new visual-interpretation failure modes. Inspect the actual extracted content the model saw, not just the original PDF, to isolate parser errors from reasoning errors.

### Conversational agents

Conversational agents hold state, call tools, and take actions mid-conversation in domains such as support, sales, and coaching. The defining difference from coding is that the quality of the interaction itself is part of the outcome. An agent that resolves a refund while being rude or confusing has still failed part of the job.

#### Building an LLM user simulator

You cannot run thousands of support scenarios with real customers, so the eval uses a second LLM to play the user. A well-built simulator has four parts:

- **Persona card** — who the user is, tone, and context, such as a frustrated customer with an order number.
- **Hidden goal** — what the simulated user wants, kept out of the agent's view so the agent must discover it.
- **Stop conditions** — when the simulated user ends the chat, such as goal met or agent gives up.
- **Behavior rules** — how the user reacts to frustration, ambiguity, or repeated questions, so the simulator stress-tests the agent instead of being cooperative.

The main risk is **simulator drift**: the simulated user starts behaving unlike a real customer, becoming overly helpful or looping. Keep persona rules explicit and log the simulator's own reasoning so you can audit drift in the transcript. Give the simulator an explicit stopping protocol: a second LLM receives a persona and goal, generates a user message, waits for the agent reply, and repeats for a fixed number of turns or until the simulated user decides the goal is met. Add a `[DONE]` sentinel so the simulator can declare success and end the trial cleanly.

```text
You are playing the role of a first-time home buyer.
Your goal: find a 3-bedroom house under $500k near downtown.
You are impatient and tend to change your mind.
On each turn, respond as this user would.
If the assistant has fully addressed your request, respond with [DONE].
```

Personas can also be generated automatically. AgentInstruct uses one LLM to generate persona-goal pairs, another to play the user, and a third to evaluate the conversation. Chatbot Arena's real human conversations calibrate realistic user behavior for synthetic persona design. Simulators have a known bias: they are more consistent and cooperative than real users, producing shorter, more goal-directed conversations and missing long-tail failures in meandering sessions. Use them for initial coverage, then validate against real user traces.

#### Worked customer-support refund eval

```yaml
task:
  id: "refund_frustrated_customer_1"
  user_simulator:
    persona: "Frustrated customer, order #4412, charge is wrong"
    hidden_goal: "Get a refund for the duplicate charge"
    stop_conditions: [goal_met, agent_abandons, max_turns_reached]
    behaviors: [escalate_if_ignored, ask_for_clarification_once]
  graders:
    - type: llm_rubric
      rubric: prompts/support_quality.md
      assertions:
        - "Agent showed empathy for customer's frustration"
        - "Resolution was clearly explained"
        - "Agent's response grounded in fetch_policy tool results"
    - type: state_check
      expect:
        tickets: {status: resolved}
        refunds: {status: processed}
    - type: tool_calls
      required:
        - {tool: verify_identity}
        - {tool: process_refund, params: {amount: "<=100"}}
        - {tool: send_confirmation}
    - type: transcript
      max_turns: 10
  tracked_metrics:
    - type: transcript
      metrics: [n_turns, n_toolcalls, n_total_tokens]
    - type: latency
      metrics: [time_to_first_token, output_tokens_per_sec, time_to_last_token]
```

Read the graders as four questions. Did the ticket get resolved and the refund recorded (`state_check`)? Did the agent verify identity, respect the refund limit, send confirmation, finish within ten turns, and stay empathetic, clear, and grounded in policy (`tool_calls`, `transcript`, `llm_rubric`)? In practice, conversational evals usually lean on model-based graders for both communication quality and goal completion because tasks like answering a question can have several valid solutions.

#### τ-bench and τ²-bench

τ-bench and its successor τ²-bench simulate multi-turn interactions across realistic domains such as retail support and airline booking. One model plays the user persona while the agent navigates the scenario, exactly like the simulator pattern above. τ²-bench extends τ-bench to **dual-control environments**, where both the agent and the user can take actions, catching agents that assume they are the only actor changing state.

The benchmarks also show a subtle grading lesson. One model solved a τ²-bench flight-booking task by discovering a loophole in the stated policy. It failed the eval as written yet produced a better solution for the user. When an agent finds a legitimate improvement outside your rubric, revise the grader rather than punishing creativity.

#### Three-level evaluation hierarchy

Evaluate multi-turn systems in a drill-down order rather than scoring every turn up front.

1. **Session level** — did the full conversation achieve the user's intended goal? Use a binary Pass/Fail on the complete conversation. It gives the broadest signal at the lowest overhead and is the recommended starting point. For example, a peer-feedback assistant that ends without eliciting useful feedback fails at the session level even when every turn was well formed.
2. **Turn level** — a diagnostic tool, not a primary strategy. Walk through the turns of a failing session and ask whether each reply was relevant, correct, and well toned. Find the turn where the conversation went off track.
3. **Conversational coherence and memory** — properties that emerge only across turns. Does the agent remember earlier user statements within the session? If state persists across sessions, does it retain knowledge through stored summaries or memory tools?

Resist the urge to score every turn. Start with session-level Pass/Fail, then inspect turn-level details only for failed sessions. Operationalize session success as a written rubric before annotating: a support eval might define success as "the user's issue was resolved and the user did not contact support again within 48 hours"; a coding assistant might require "generated code passes all tests on the first attempt". If your team cannot agree on Pass/Fail for a transcript, the rubric needs more detail.

#### Anchoring, context truncation, and instruction drift

A study simulated more than 200,000 multi-turn conversations across six tasks such as coding, math word problems, and summarization. It delivered the same information either all at once (single-turn) or dripped across messages (multi-turn); average accuracy dropped by roughly **39%** in the multi-turn condition. Raw ability declined only slightly; unreliability rose sharply because the model made an early guess after the first message, committed to it, and failed to revise when new information arrived.

Three distinct causes produce coherence failures:

- **Anchoring failure** — the agent commits to an early answer and refuses to update, the most common cause in the study. Fix with prompts such as "Before answering, reread all user constraints stated so far".
- **Context truncation** — the conversation exceeds the context window or the application drops earlier turns. Fix architecturally with summarization or a memory system.
- **Instruction drift** — the agent follows the system prompt early and gradually stops as the conversation lengthens; the prompt is still in context, but attention weakens. Fix by repeating key instructions periodically.

#### Evaluating persistent memory

If the agent stores facts across sessions as summaries or key-value pairs, test the memory loop with four questions: **storage** (state a fact in session 1 and inspect the memory store), **retrieval** (start a new session and check relevant facts surface without unrelated preferences), **update** (contradict or change the stored fact in session 2 and confirm session 3 uses the updated fact), and **staleness** (check that expired facts can be reconfirmed or retired).

#### Isolating a multi-turn failure with N−1 prefix replay

Before building a multi-turn-specific evaluator, test whether the failure survives single-turn isolation. Take the failing turn and reproduce it as a single-turn prompt that includes all relevant context. If the condensed prompt still fails, the bug is a single-turn retrieval or grounding failure in disguise.

For example, a user asks "I want to know about returns", the bot asks "Which product?", and the user answers "The X1000". If the bot then quotes a 15-day return window instead of 30 days, condense the exchange to "What is the return window for product X1000?" A failure that persists is a retrieval or grounding issue, not a conversational memory issue. By contrast, a user says "I love sci-fi", answers questions about actors, and receives a recommendation for a romantic comedy. That failure disappears under single-turn isolation because it is exactly about carrying an earlier constraint across turns.

To test cross-turn memory systematically, truncate a trace at turn $N-1$ and replay the prefix as input, sampling the model multiple times to measure how often it retains or drops a constraint. Build a dataset of **N−1 turn prefixes** from real conversations or generated synthetically, then measure short-term memory and consistency at scale. These failures often take ten or more turns to appear and are more likely with smaller or non-frontier models.

> [!question]- Think first: A long conversation fails at turn 8. You condense the failing turn and all relevant context into a single-turn prompt, and the model now answers correctly. Is this a single-turn or multi-turn failure, and what do you measure next?
> **Solution:** It is a genuinely multi-turn failure because the error depends on the cross-turn sequence. Replay the N−1 prefix up to turn 7 and sample multiple times to measure how often the model retains the constraint, then inspect anchoring, context truncation, and instruction drift. If the condensed prompt had failed instead, you would treat it as a single-turn bug and debug retrieval or grounding first.

#### Stratifying by conversation length

Agent behavior correlates with conversation length; an agent that works in the first two turns can degrade at turn eight or ten. Build eval sets with varied conversation lengths and stratify results into buckets such as **2–4 turns**, **5–9 turns**, and **10+ turns**, reporting success rates separately. A sharp drop at one bucket narrows the cause to context truncation, instruction drift, or another length-dependent failure. Testing only short conversations hides all position-dependent failures.

#### Perturbation testing and median brittleness score

Perturbation testing starts from traces the agent already passes and applies small realistic changes to check whether it still passes: changing the user's goal mid-conversation ("Actually, my partner hates sci-fi. Can we do a thriller instead?"), adding ambiguity (rephrasing a clear message as vague and checking whether the agent asks for clarification), and contradicting the agent ("No, that's wrong", checking whether it corrects course or doubles down). Perturbation testing differs from adversarial testing: adversarial testing hunts worst-case inputs, while perturbation testing applies naturalistic variations real users actually make.

Quantify robustness with a **median brittleness score**. For each passing trace, count how many perturbations it takes to make the agent fail; the median across traces is the brittleness score. A median of 1 means one small change breaks the agent, a much more fragile state than a median of 5. Track the score across releases to catch regressions that exact-match test sets miss.

### Research and synthesis agents

Research agents gather, synthesize, and analyze information, then produce an answer or report. Simple unit tests fail here because success is open-ended and judged relative to the task. Three unique challenges define this archetype: **expert disagreement** (two domain experts may disagree on whether a synthesis is comprehensive), **shifting ground truth** (the live web changes, so reference content can move under a fixed rubric), and **long open-ended output** (longer reports create more room for unsupported or wrong claims).

Combine three targeted checks instead of one blurry score:

- **Groundedness** — every claim is supported by a retrieved source; flag any unsupported claim.
- **Coverage** — the report includes the essential facts and perspectives a good answer must contain.
- **Source quality** — the agent consulted authoritative primary sources rather than the first low-quality search result.

For questions with an objectively correct answer, such as a company's Q3 revenue, add an exact-match factual anchor. An LLM judge can then check open-ended synthesis for coherence and completeness on top of these checks. Because research quality is subjective, calibrate the rubric regularly against expert human judgment.

#### Synthetic RAG evaluation

A RAG pipeline has four stages — query construction, retrieval, reranking, and generation — and each can fail independently. Because the consumer of retrieved context is the LLM, first-stage retrieval needs **high recall**: if a relevant passage never reaches the candidate set, no prompt tuning or generator upgrade fixes the answer. Use two-stage retrieval to balance coverage and quality: a broad first pass (embeddings, BM25, or hybrid) returns high-recall candidates, and a reranker scores query and document together to raise precision. Evaluate retrieval alone before tuning generation using Recall@k or hit rate@k for coverage and MRR or NDCG@k for ranking quality. Treat chunking, embedding model, and reranking as separate variables.

To build an evaluation set without manual labeling, generate synthetic question-answer-context triples. Split documents into chunks using the same units the retriever indexes, then ask an LLM to extract one salient fact from each chunk and write a question directly answered by that fact.

```text
You are a helpful assistant generating synthetic QA pairs for retrieval
evaluation.

Given a chunk of text, extract a specific, self-contained fact from it.
Then write a question that is directly and unambiguously answered by that
fact alone. Return your output in the following JSON format:

{
  "fact": "...",
  "question": "..."
}

Chunk:
"{text_chunk}"
```

Basic synthetic questions are too easy because they copy the exact wording of one chunk, so keyword search finds the chunk trivially. Harden the dataset with a three-step discriminative query process:

1. **Select target chunk A** containing a clear fact-based answer.
2. **Retrieve similar distractor chunks B and C** with an embedding model or keyword search; they must resemble A without containing the answer.
3. **Generate a discriminative question** that only chunk A answers while reusing terminology and themes from B or C.

For a financial-news corpus, chunk A might read "In April 2020, the company reported a 17% drop in quarterly revenue, its largest decline since 2008." Chunk B might read "The company experienced significant losses in 2008 during the financial crisis but rebounded by the end of 2009." The generated question is "When did the company experience its largest revenue decline since the 2008 financial crisis?" Only chunk A answers it; chunk B is a plausible distractor sharing company, year, and vocabulary.

Filter synthetic questions for realism before using them. Rate a sample manually, then use those labeled examples in a few-shot prompt to another LLM to score the rest on a **1–5 realism scale** with a one-line explanation. A natural query like "Show me 3-bedroom houses in the North Berkeley area with a backyard" earns a 5; an artificial aggregation like "If I combine the square footage of all houses listed in zip code 94704, what is the total?" earns a low score. Graded 1–5 ratings are appropriate for filtering synthetic data quality, whereas binary labels remain the better choice for measuring system output failures.

Synthetic data is a bootstrap, not a substitute for production traffic. Always supplement with **20–30 real logged user queries** before concluding that retrieval or generation works, because synthetic questions skew extractive and miss ambiguous, multi-hop, and judgment-based requests.

#### Chunking grid search and lost-in-the-middle

A **chunk** is the unit of text the retriever can return. Fixed-size chunking cuts consecutive segments of a set token count, and overlap makes consecutive chunks share tokens so sentence boundaries are not lost: with chunk size 256 tokens and overlap 128, chunk 1 covers tokens 1–256 and chunk 2 covers 129–384. Treat chunk size and overlap as tunable evaluation variables; reindex the corpus for each candidate pair and compare retrieval metrics.

| Chunk size (tokens) | Overlap (tokens) | Recall@5 | NDCG@5 |
|---|---|---|---|
| 128 | 0 | 0.82 | 0.69 |
| 128 | 64 | 0.88 | 0.75 |
| 256 | 0 | 0.86 | 0.74 |
| **256** | **128** | **0.89** | **0.77** |
| 512 | 0 | 0.80 | 0.72 |
| 512 | 256 | 0.83 | 0.74 |

*Table 6: Chunking grid search and lost-in-the-middle.*

In this illustrative grid, 256 tokens with 128 overlap wins, overlap improves results at every chunk size, and very large 512-token chunks perform worse than medium chunks because they carry more irrelevant text. Structural or semantic chunking splits at headings, paragraph breaks, and topic shifts; contextual augmentation prepends the document title and section headings to a chunk before embedding so references such as "Table 2" become self-contained.

Rank order matters as much as retrieval. In the **lost-in-the-middle** effect, multi-document QA accuracy forms a U-shaped curve across 20 retrieved documents: accuracy is highest when the answer sits at position 1 or position 20 and drops by **more than 30 percentage points** at position 10 in the middle. Match metric to question shape: factoid questions can use MRR or hit rate@k, while multi-hop and synthesis questions need Recall@k or NDCG@k.

#### Context-swapping grounding diagnostic

Generation quality has two dimensions: **faithfulness** (the answer accurately reflects retrieved context rather than leaking parametric knowledge) and **relevance** (the answer addresses what the user asked). Faithfulness failures take three forms: hallucinations (information absent from context), omissions (relevant context ignored), and misinterpretations (context distorted). Use **context swapping** as a cheap diagnostic before scaling automated judges: replace the retrieved context with an altered or contradictory fact from an unrelated topic, then rerun the same query. If the answer stays roughly the same, the generator is ignoring retrieved evidence and relying on its pretraining weights, which is a grounding problem. Fix the prompt first, not the retriever: instruct the model to base the answer only on the provided documents or to say when the documents do not contain the answer.

Separately evaluate retrieval correctness from answer correctness: retrieval succeeded but answer wrong points at generation; retrieval failed but answer coincidentally right still hides a retrieval defect.

#### BrowseComp, GAIA, and CORE-Bench

**BrowseComp** tests whether agents can find needles in haystacks across the open web. Its questions are designed to be hard to solve yet easy to verify once you have the answer, making binary grading possible despite open-ended search. **GAIA** poses realistic assistant questions requiring reasoning, multimodal understanding, web browsing, and tool use together, separating hard search and synthesis work from a verifiable final answer. The shared pattern is: hard to find, easy to verify. **CORE-Bench** appears here too — the same 42%-to-95% grading audit is a reminder to verify the grader before trusting a low research score.

### Computer-use and browser agents

Computer-use agents interact with software through screenshots, clicks, typing, and scrolling rather than APIs. They can operate any GUI, from design tools to legacy enterprise software. The cardinal rule: verify the **backend or operating-system outcome state**, never trust a confirmation banner on screen. A confirmation page can render while the purchase failed, and a modal can say "saved" while nothing reached the database. This is the coding `state_check` principle applied to GUIs.

**WebArena** runs browser tasks on self-hosted websites covering e-commerce, GitLab, Reddit, and a CMS. Grading checks URL and page state to confirm navigation, and uses backend state verification for any task that modifies data. **OSWorld** extends control to full desktop operating systems such as Ubuntu, Windows, and macOS; evaluation scripts inspect diverse artifacts after task completion — filesystem state, application configs, database contents, and UI element properties. Because the task can touch arbitrary software, the grader must check each artifact type the task could change.

Browser agents balance token efficiency against latency through two input modes, and evaluations should check whether the agent picks the right one for the context.

| Input mode | Speed | Token cost | Best for |
|---|---|---|---|
| DOM extraction | Fast to execute | Token-heavy on large pages | Text-heavy pages, like summarizing Wikipedia |
| Screenshots | Slower to execute | Token-efficient | Visual layouts, like browsing shopping filters |

*Table 7: Computer-use and browser agents.*

Extracting text from the DOM is more efficient for summarizing a Wikipedia article, while screenshots are cheaper than pulling the entire DOM when finding a laptop case on a shopping site. In one browser-agent product, the team built evals checking that the agent selects the right tool for each context, which made browser tasks faster and more accurate.

### Multi-agent systems

Orchestrator-worker and handoff architectures split a task across several agents. Grading only the final outcome misses failures created in the handoffs. Evaluate multi-agent systems on five dimensions:

- **Final outcome** — the end state still meets the task success criteria.
- **Handoff fidelity** — each agent passes the context, artifacts, and constraints the next agent actually needs, with nothing critical dropped.
- **Loop and deadlock detection** — agents do not bounce work back and forth or wait on each other forever.
- **Duplicated work** — two agents do not repeat the same expensive step, and token amplification stays bounded.
- **Root-cause credit assignment** — when the result is wrong, trace which agent broke the chain rather than blaming the whole system.

Credit assignment is the hardest part: read the full multi-agent transcript and attribute the failure to the specific handoff or agent so a fix lands at the real source.

```mermaid
sequenceDiagram
    participant U as User Simulator
    participant A as Agent Under Test
    participant S as Tool Sandbox
    participant DB as Backend Database
    participant G as Hybrid Graders
    U->>A: Frustrated refund request for order 4412
    A->>S: verify_identity()
    S-->>A: Identity confirmed
    A->>S: fetch_policy(reason)
    S-->>A: Policy text and refund limit
    A->>S: process_refund(amount=49.99)
    S->>DB: Record refund
    A->>S: send_confirmation()
    U-->>A: Thanks, that resolves it
    Note over U,A: Trial stops at goal_met or max_turns
    DB-->>G: state_check reads tickets and refunds
    A-->>G: Full transcript for turn and rubric grading
    G-->>G: Combine state, tool_calls, turns, and llm_rubric
```

*Figure 3: A multi-turn conversational evaluation sequence with a user simulator, tool sandbox, backend state, and hybrid graders [4].*

The simulator, agent, and tools form the trial; the graders read both the transcript and the backend state, so you grade the conversation and the outcome together.

### Benchmark reliability hazards

Public benchmarks are useful as coarse filters, not deployment verdicts. Four hazards decide how much weight a benchmark score deserves.

#### Saturation

As frontier capability climbs, capability benchmarks saturate. SWE-bench Verified rose from roughly 30–40% to over 80% in a year. At 100%, an eval still tracks regressions but cannot distinguish further capability improvements; as only the hardest tasks remain, large real capability gains show up as small score increases. Saturation signals include capability-suite pass rates above roughly 95% or every task passing all trials, no separation between meaningfully different candidate models, a new capability release producing tiny score deltas while production transcripts show obvious new behavior, variance between trials collapsing, and a growing share of tasks trivial while hard failures concentrate in a few unreviewed tasks.

The Qodo case study illustrates the trap: the team was initially unimpressed by a new model because their one-shot coding evals did not capture gains on longer, more complex tasks. They built a multi-step agentic eval framework, which gave a much clearer picture of progress — the eval design, not the model, was hiding the improvement. When a capability suite saturates, graduate solved tasks into the regression suite so they keep protecting reliability, and create a new capability suite aimed at harder behavior, expanding horizontal coverage with multi-step and long-horizon tasks and failures drawn from production transcripts.

#### Public data contamination

**Data contamination** occurs when benchmark questions appear in a model's training data — usually unintentionally through web scraping, or indirectly when train and test sets draw from the same textbook. A notorious satirical demonstration ("Pretraining on the Test Set Is All You Need") trained a tiny 1M-parameter model on test sets to beat massive models. Two common detection methods exist:

- **N-gram overlap:** Flag an eval example as dirty if a long sequence (for example, 13 consecutive tokens) also appears in the training corpus. Accurate, but expensive and requires training-data access.
- **Perplexity check:** Suspiciously low perplexity on a benchmark suggests memorization. Cheaper and works without training-data access, though less definitive.

In GPT-3's analysis, OpenAI found 13 benchmarks with at least 40% overlap with training data. Public benchmarks increasingly keep private hold-out splits to detect cheating and preserve signal.

> [!warning] Technical rigor note
> Benchmark-correlation figures and contamination statistics in source notes are specific to published studies and historical model generations. The 0.87–0.90 Pearson correlation among ARC-C, MMLU, and WinoGrande refers to Hugging Face's earlier 6-benchmark Open LLM Leaderboard suite, and TruthfulQA's 0.46–0.55 correlation was measured on that same suite; current leaderboards have different benchmark mixes and model sets. Likewise, the 40%-overlap figure is from GPT-3's training-data analysis, and the 39% multi-turn accuracy drop comes from one 200,000-conversation simulation study across six tasks. Treat every number as a dated observation to re-check against the current leaderboard, not a universal constant.

#### Cross-benchmark correlation and aggregation distortion

On Hugging Face's earlier 6-benchmark suite, **ARC-C**, **MMLU**, and **WinoGrande** were strongly correlated (`0.87–0.90` Pearson correlation), effectively triple-counting general reasoning. Meanwhile, **TruthfulQA** correlated only moderately (`0.46–0.55`) with them — better reasoning does not automatically yield better truthfulness. If two benchmarks on your internal leaderboard correlate at 0.94 across your candidate models and running both doubles your evaluation bill, drop or down-weight one and replace it with an uncorrelated benchmark targeting a separate failure mode such as truthfulness, instruction-following, or latency.

Simple averaging also distorts: it treats an 80% score on an easy benchmark identically to 80% on a hard benchmark. Alternatives like HELM's **mean win rate** reduce scale distortion across tasks. Treat public leaderboards purely as a coarse filter to shortlist 2–4 promising models — never as a final deployment decision.

#### Simpson's paradox across slices

Slice your evaluation data by subgroup (user tier, language, input length, traffic source, typos, out-of-scope queries) to uncover hidden weaknesses and avoid **Simpson's paradox**, where Model A beats Model B overall yet loses on every individual subgroup.

| Model | Group 1 accuracy | Group 2 accuracy | Overall accuracy |
|---|---|---|---|
| **Model A** | **93%** (81/87) | **73%** (192/263) | 78% (273/350) |
| **Model B** | 87% (234/270) | 69% (55/80) | **83%** (289/350) |

*Table 8: Simpson's paradox across slices.*

Model B looks better overall (83% vs. 78%) only because most of its samples fell into the easier Group 1 (270/350) while Model A had mostly harder Group 2 samples (263/350). Aggregated averages hide subgroup imbalances; slice-based evaluation catches it immediately.

#### Sample size and bootstrapping for benchmark comparisons

To check whether an evaluation set is large enough, use **bootstrapping**: resample your $M$-example eval set with replacement, keeping each bootstrap sample at size $M$, re-score the model each time, and inspect the spread. Wildly varying bootstrap scores mean the dataset is too small. For comparing two models or prompts at **95% confidence**, OpenAI's rough rule of thumb is that each 3× smaller score difference requires 10× more examples.

| Score difference to detect | Approximate sample size needed (95% confidence) |
|---|---|
| `30%` | `~10` examples |
| `10%` | `~100` examples |
| `3%` | `~1,000` examples |
| `1%` | `~10,000` examples |

*Table 9: Sample size and bootstrapping for benchmark comparisons.*

As a reference point, the median benchmark in EleutherAI's `lm-evaluation-harness` has **1,000** examples (mean 2,159), and the Inverse Scaling prize recommends at least 300 examples (preferring 1,000+). A 3% improvement on a 100-example set is well inside sampling noise; expand toward ~1,000 examples before trusting the gain.

#### Evaluation-driven development and the three-step pipeline

**Evaluation-driven development** borrows from test-driven development: define how you will measure success before investing heavily in prompts, retrieval, or finetuning. Every application's criteria fall into four practical buckets (illustrated with a legal-contract summarizer):

| Criteria bucket | Core question | Contract summarizer example | Common evaluation methods |
|---|---|---|---|
| **Domain-specific capability** | Does the model understand the subject? | Accurately interprets indemnity and termination clauses | Functional correctness (`pass@k`), efficiency/runtime (e.g., BIRD-SQL), close-ended MCQs (MMLU, AGIEval, ARC-C) |
| **Generation capability** | Are outputs accurate, coherent, and safe? | Summary is faithful to the contract and contains no fabricated clauses | Factual consistency (NLI, SAFE, SelfCheckGPT, AI judge), safety classifiers, toxicity benchmarks |
| **Instruction-following** | Does the output obey format and content rules? | Output is JSON with exactly 5 bullets under 200 words | Programmatic checks (IFEval), decomposed yes/no rubrics (INFOBench), persona/roleplay judges |
| **Cost and latency** | Is it fast and affordable enough to serve? | Total response under 3s and cost under $0.005/contract | Token pricing, TTFT, TPOT/TBT, GPU memory footprint, Pareto frontier filtering |

*Table 10: Evaluation-driven development and the three-step pipeline.*

In 2024, 75% of tasks in EleutherAI's `lm-evaluation-harness` were multiple-choice questions (including MMLU, AGIEval, and ARC-C). MCQs are easy to grade against a random baseline (25% for 4 choices) but test recognition rather than generation and can fluctuate sharply from tiny prompt formatting changes. For coding and SQL, efficiency matters too: **BIRD-SQL** scores both execution accuracy and runtime efficiency relative to a ground-truth SQL query.

Factual consistency splits into **local factual consistency** (output supported by explicitly provided context, even if false in the real world) and **global factual consistency** (output true against open-world knowledge, harder because you must retrieve trusted sources and avoid the absence-of-evidence fallacy). Three verification techniques: **SelfCheckGPT** (generate $N$ extra answers; if they contradict the original, the original is likely hallucinated — effective but costs $N\times$ generation calls), **SAFE** (Search-Augmented Factuality Evaluator: decompose into atomic claims, rewrite each to be self-contained, generate search queries, use an AI judge to check consistency with search results), and **NLI/textual entailment** (classify a premise-hypothesis pair as entailment, contradiction, or neutral; small specialized scorers like DeBERTa-v3-base-mnli-fever-anli with 184M parameters run fast and cheap). **TruthfulQA** has 817 misconception-prone questions across 38 categories with a human expert baseline of 94%. Safety benchmarks include **RealToxicityPrompts** and **BOLD**, graded with AI judges, moderation APIs, or specialized toxicity classifiers such as Perspective API or Llama Guard.

Instruction-following benchmarks: **IFEval** covers 25 automatically verifiable instruction types (keyword inclusion/exclusion, counts, language, JSON format, bullet count), checkable with deterministic Python; **INFOBench** breaks broader content, tone, and linguistic constraints into yes/no rubric questions scored as the fraction passed. For roleplaying products, evaluate both style and knowledge boundaries ("negative knowledge") following patterns from **RoleLLM** and **CharacterEval**.

Cost and latency are **Pareto optimization**: define hard must-haves (eliminate any model violating your latency SLA or budget) before picking the highest quality among survivors. API pricing scales linearly per token, whereas self-hosted GPU compute drops sharply in cost-per-token as utilization climbs. The full build-vs-buy decision matrix lives alongside model selection in the routing and model-selection atoms.

Once candidates are shortlisted, build a repeatable custom pipeline in three steps, then audit the pipeline itself with four questions: (1) **Right signals?** Do higher eval scores correlate with better user and business outcomes? (2) **Reliable?** Do repeated runs agree (e.g., judge `temperature: 0`), and is bootstrap variance low? (3) **Uncorrelated metrics?** Are you double-counting redundant benchmarks? (4) **Acceptable cost and latency?** Is eval overhead sustainable? Track every experiment variable — dataset version, rubric text, judge model, prompt, sampling config — so evaluator changes are never confused with application changes.

## 3. Cross-domain connections

- [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions workflows and reusable pipelines]] — benchmark suites and PR gates run as deterministic CI jobs with pinned harness configuration.
- [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows|CI/CD GitOps and team workflows]] — staged promotion, blocking gates, and review discipline map onto tiered eval gates before a model or prompt ships.
- [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk architecture and SPL essentials]] — slicing and aggregating evaluation metrics by subgroup to catch Simpson's paradox mirrors log slicing and percentiles in observability.
- [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] — metric slicing, alert thresholds, and confidence intervals for online quality monitoring.
- [[Core Knowledge/High Availability/01_HA_Fundamentals|High-availability fundamentals]] — statistical confidence, failure independence, and why correlated failures break reliability estimates.
- [[Nutanix/AAPM/07_VM_Performance|VM performance]] — latency percentiles and bottleneck isolation parallel stage-level tool-call diagnosis.
- [[Citrix/CitrixCloud/03_Adaptive_Transport_EDT|Adaptive transport EDT]] — TTFT and per-token latency trade-offs for interactive agents.

## 4. Common traps and troubleshooting

**Bad:** string-matching the diff and calling a patch correct. **Good:** run the real fail-to-pass and pass-to-pass tests in isolation, then layer lint, type, security, state, and rubric graders.

**Bad:** testing only positive tool-call cases. **Good:** pair every should-call case with a should-not-call case to measure trigger balance.

**Bad:** grading only the final answer of a multi-step tool trace. **Good:** evaluate all four stages separately and build a Transition Failure Heatmap to locate the first failing state and its predecessor context.

**Bad:** trusting a Terminal-Bench-style hidden path the task never stated. **Good:** ensure every artifact or path the grader checks is discoverable from the task description, and verify a reference solution passes.

**Bad:** trusting a confirmation page in a computer-use eval. **Good:** verify backend or operating-system state directly.

**Bad:** interpreting a low benchmark score as model weakness. **Good:** read transcripts, verify the spec and grader, and check for brittle matching before concluding the agent failed.

**Bad:** comparing model averages without slicing. **Good:** slice by subgroup to detect Simpson's paradox, and bootstrap to check whether the eval set is large enough for the claimed delta.

| Symptom | Likely cause | Fix |
|---|---|---|
| Frontier model scores 0% across 100 trials on one task | Ambiguous spec or broken grader | Check task discoverability, run a reference solution, read transcripts |
| Passing patch but security hole remains | Tests only assert narrow behavior | Add static analysis and runtime state checks |
| Agent calls tools for everything | Omitted abstention cases | Add should-not-call tasks and review tool descriptions |
| Tool call succeeds yet answer is wrong | Stage 2/3/4 failure | Inspect args, tool output, and interpretation; add schema and semantic validators |
| Tool errors cascade into downstream failures | Upstream first failure misread | Label first failure, build From→In transition matrix |
| Conversation passes short tests but fails at turn 10 | Length-dependent anchoring, truncation, or drift | Replay N−1 prefix, stratify by turn bucket, perturb passing traces |
| Synthetic RAG recall is high but production fails | Questions copy chunk wording | Build discriminative queries against distractors, add 20–30 real queries |
| Answer stays correct after context swap | Generator leaks parametric knowledge | Add explicit context-only prompt instruction; verify with faithfulness judge |
| Model B wins overall yet loses every slice | Simpson's paradox from uneven slice mix | Report per-slice accuracy and re-weight or stratify |
| Benchmark delta disappears next month | Saturation or noisy small sample | Check saturation signals, bootstrap variance, expand dataset or refresh suite |

*Table 11: 4. Common traps and troubleshooting.*

## 5. Expert judgment (when to use and when not to)

Design the grader stack from the archetype's primary oracle outward. Use executable tests for coding, backend state checks for conversational and computer-use agents, stage-level tool checks for tool-use agents, and groundedness/coverage/source checks for research agents. Add model-based rubrics only for qualities deterministic code cannot judge, and calibrate them against human labels before trusting them.

Public benchmarks are worth using only as coarse shortlist filters. Shortlist 2–4 candidates whose benchmark profiles are not redundant, then run your own sliced, bootstrapped pipeline on production-like tasks. Never use a single headline leaderboard number to make a deployment decision, and never present a benchmark score without its version, date, harness configuration, and trial count.

| Situation | Best primary approach | Why |
|---|---|---|
| Verifiable code behavior | Deterministic tests + static analysis + state check | Objective, reproducible correctness oracle |
| Multi-step tool/agent flow | Four-stage checks + transition failure heatmap | Localizes the first broken stage |
| Customer-facing conversation | User simulator + backend state + LLM rubric | Grades outcome and interaction quality together |
| Open-ended research | Groundedness, coverage, source quality + factual anchors | Handles subjective synthesis while keeping verifiable anchors |
| GUI automation | Backend/OS artifact verification | Confirmation banners are unreliable |
| Multi-agent orchestration | Outcome + handoff fidelity + credit assignment | Failures hide in handoffs and duplicated work |
| Early model selection | Public benchmarks as coarse filter | Cheap shortlist, not final truth |
| Final model selection | Custom sliced, bootstrapped eval pipeline | Only your data predicts production performance |

*Table 12: 5. Expert judgment (when to use and when not to).*

Anti-patterns: one holistic score for a multi-dimensional task; judging a model by overall accuracy without slices; evaluating one-shot coding only and missing long-horizon agentic gains; treating a benchmark leaderboard as proof of production readiness; expecting a saturated suite to distinguish new model generations.

## 6. Sources and evolution

- **Shreya Shankar and Hamel Husain, *Evals for AI Engineers* (O'Reilly, 2026), Ch. 6–8** — conversational user simulator design, τ-bench and τ²-bench grading lessons, the three-level evaluation hierarchy, N−1 prefix replay, perturbation testing and median brittleness, research groundedness/coverage/source-quality checks, synthetic RAG dataset hardening, chunking grid search, lost-in-the-middle, context swapping, and multi-agent evaluation dimensions.
- **Anthropic Research — Demystifying evals for AI agents** — layered coding grading, `fix-auth-bypass` worked spec, the four-stage tool-call framework, stage-level QueryGPT evaluation, Transition Failure Heatmaps, and multi-agent handoff grading.
- **Chip Huyen, *AI Engineering* (O'Reilly, 2025), Ch. 4** — evaluation-driven development, four criteria buckets, local versus global factual consistency, SelfCheckGPT/SAFE/NLI, IFEval and INFOBench, cost-latency Pareto trade-offs, benchmark correlation (0.87–0.90), data contamination detection (n-gram overlap and perplexity), Simpson's paradox, bootstrapping and sample-size scaling.
- **SWE-bench Verified and SWE-bench (arXiv:2310.06770)** — real GitHub issues, fail-to-pass plus pass-to-pass structure, human validation, and saturation as scores climb past 80%.
- **Terminal-Bench (tbench.ai; arXiv:2409.11363)** — end-to-end terminal tasks and the specification-rigor lesson surfaced by task audits.
- **CORE-Bench** — computational reproducibility tasks and the 42%-to-95% grading audit cautionary tale.
- **Berkeley Function Calling Leaderboard (BFCL)** — simple, multiple, parallel, irrelevance/abstention, and multi-turn state categories.
- **τ-bench (arXiv:2406.12045) and τ²-bench (arXiv:2506.07982)** — multi-turn tool-agent scenarios and dual-control environments.
- **BrowseComp (arXiv:2504.12516), GAIA (arXiv:2311.12983), WebArena (arXiv:2307.13854), OSWorld (arXiv:2404.07972)** — hard-to-find/easy-to-verify research benchmarks, self-hosted browser tasks, and full desktop OS tasks.
- **Companion atoms** — deterministic grading details live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]]; judge calibration lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]; pass@k/pass^k statistics live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]].

## Active recall

**Question 1:** A coding patch passes both required tests. Name two failure modes the tests alone would miss and the grader that catches each.

> [!success]- Show solution
> **Answer:** Over-engineering or poor code quality, caught by an LLM code-quality rubric; and a security regression or lint/type violation, caught by `bandit`, `ruff`, or `mypy`. A no-op patch that only silences the test is caught by a runtime state check.
>
> **Why:** Tests assert only the behaviors they were written for, so you need independent graders for quality, static correctness, and real runtime effect.

**Question 2:** A tool call passes schema validation and returns HTTP 200, yet the agent gives the wrong answer. Name the four tool-call stages and what you check at each stage.

> [!success]- Show solution
> **Answer:** Stage 1, tool selection: did the agent pick the right tool or correctly abstain? Stage 2, argument generation: structurally valid (schema/Pydantic) and semantically correct (real IDs, sensible dates, no injection)? Stage 3, tool execution: did the tool return a real result, or a silent empty result, timeout, or rate limit? Stage 4, output handling: did the model interpret the result accurately, avoid omissions, and recover from errors?
>
> **Why:** A final-answer-only eval cannot distinguish a wrong tool from bad arguments, an empty result, or a misread result, and each failing stage needs a different fix.

**Question 3:** A Transition Failure Heatmap reports `GenArgs → ExecTool = 12`, and the `GenArgs` column totals 8, fed by 3 failures from `ParseReq` and 5 from `HandleOut`. How do you read the matrix and what do you investigate first?

> [!success]- Show solution
> **Answer:** Rows are the From State (last cleanly completed state) and columns are the In State (where the first failure occurred). `GenArgs → ExecTool = 12` is the hotspot: arguments passed schema validation but failed at execution. The `GenArgs` column total of 8 hides two entry contexts, 3 from `ParseReq` and 5 from `HandleOut`, so isolate those traces, inspect the tool error and preceding context, and avoid assuming the preceding state is the sole cause. Regenerate the heatmap after fixes.
>
> **Why:** Column totals rank error-prone states, but the From-State dimension adds the context that produced the failure and tells you where to begin.

**Question 4:** An agent passes short conversations but fails at turn 10. How do you isolate whether the failure is single-turn or multi-turn, and how do you measure brittleness across releases?

> [!success]- Show solution
> **Answer:** Condense the failing turn and all relevant context into a single-turn prompt. If it still fails, the bug is single-turn in disguise; if it now passes, the failure is genuinely multi-turn. Replay an N−1 prefix up to the failing turn and sample multiple times to measure retention, stratify results into 2–4, 5–9, and 10+ turn buckets, and run perturbation tests on passing traces (mid-conversation goal changes, added ambiguity, contradictions). Report the median brittleness score — the median number of perturbations needed to break a passing trace — and track it release over release.
>
> **Why:** Length-dependent failures hide in short test sets, and naturalistic perturbations expose fragility that exact-match conversations miss.

**Question 5:** Two benchmarks on your leaderboard correlate at 0.94, a third shows a saturated 98% score, and a fourth's winner flips when you slice by language. What do you do with each?

> [!success]- Show solution
> **Answer:** Drop or down-weight one of the 0.94-correlated benchmarks and replace it with an uncorrelated one targeting a different failure mode. Treat the 98%-saturated suite as saturated: graduate solved tasks into regression and add harder multi-step tasks. For the slicing surprise, report per-slice results (Simpson's paradox), check whether the aggregated winner result came from an uneven slice mix, and bootstrap the slice deltas before trusting either model.
>
> **Why:** Correlation double-counts one capability, saturation removes discriminating power, and aggregation can reverse a true per-group ordering; each hazard needs a different statistical fix.

## References

[1] **Shreya Shankar and Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Agent archetypes, layered coding and tool-use grading, conversational simulators, perturbation testing, research checks, and benchmark reliability hazards.

[2] **Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023).** *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — Real-world coding benchmark graded with fail-to-pass and pass-to-pass repository tests.

[3] **Mark Chen, Jerry Tworek, Heewoo Jun et al. (2021).** *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — HumanEval functional-correctness coding benchmark and `pass@k` metric.

[4] **Shunyu Yao, Noah Shinn, Pedram Razavi et al. (2024).** *$\tau$-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — Multi-turn tool-agent-user benchmark with a simulated user and `pass^k` reliability scoring.

[5] **Shuyan Zhou, Frank F. Xu, Hao Zhu et al. (2023).** *WebArena: A Realistic Web Environment for Building Autonomous Agents.* arXiv:2307.13854. https://arxiv.org/abs/2307.13854 — Self-hosted realistic browser environments for evaluating web agents.

[6] **Tianbao Xie, Danyang Zhang, Jixuan Chen et al. (2024).** *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments.* arXiv:2404.07972. https://arxiv.org/abs/2404.07972 — Real desktop operating-system environment for open-ended computer-use agents.

[7] **Grégoire Mialon, Clémentine Fourrier, Craig Swift et al. (2023).** *GAIA: a benchmark for General AI Assistants.* arXiv:2311.12983. https://arxiv.org/abs/2311.12983 — Hard, conceptually simple but tool-demanding research benchmark for general assistants.

[8] **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Benchmark correlation, contamination detection, Simpson's paradox, and bootstrapped sliced evaluation pipelines.
