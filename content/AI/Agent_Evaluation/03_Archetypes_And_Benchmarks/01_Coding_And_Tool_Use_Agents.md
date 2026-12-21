---
tags: [ai/agent-evaluation, agent-archetypes, coding-agents, tool-use, benchmarks, mcp]
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://openai.com/index/introducing-swe-bench-verified/
  - https://arxiv.org/abs/2310.06770
  - https://www.tbench.ai/
  - https://arxiv.org/abs/2409.11363
  - https://gorilla.cs.berkeley.edu/leaderboard.html
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 8"
---

# 1. Evaluating coding and tool-use agents

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 3 — Agent archetypes and benchmarks|Theme 3 — Agent archetypes and benchmarks]] · Prev: [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]] · Next: [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]]

**In one sentence:** Coding and tool-use agents are the cleanest place to start agent evaluation because correctness can be checked by executing code and tests, but a rigorous eval still layers static analysis, runtime-state checks, process constraints, and a code-quality rubric on top of the test suite.

If you remember only one thing: A green unit test is necessary but never sufficient — grade the outcome, the quality of the change, and the safety of the path the agent took, not just whether one test passed.

> [!info] New to evaluating coding agents?
> Think of a coding agent like a junior developer opening a pull request. You would not merge it just because one test turned green. You run the full suite, run the linters and type checker, check the audit logs, and read the diff. An agent eval works the same way: the test suite is your continuous-integration gate, and the extra graders are your code review.

## Why coding agents are the cleanest starting point

Software correctness is unusually objective compared with other agent domains. You can run the code, execute a test suite, and get a binary pass or fail that two engineers would agree on. That objectivity makes coding agents the natural first archetype for building deterministic graders.

Unlike a conversational agent, a coding agent's success criteria can often be expressed entirely as executable checks. The task describes a bug or feature, the environment holds a repository, and the grader runs commands against the result. No human judge is needed to decide whether the bug is fixed.

This is why the major coding benchmarks are anchored in executable tests. SWE-bench Verified and Terminal-Bench both grade primarily by running code and checking outcomes. The rest of this chapter teaches you how to add the layers those tests miss.

## Why passing tests are not enough

An agent can pass the required tests while still producing a bad result. It might over-engineer a fix, refactor unrelated code, or introduce a security regression that the existing suite never exercises. Tests verify the behaviors they assert, and nothing else.

Consider an agent that fixes an authentication bypass by deleting the authentication check entirely. A narrow test on empty passwords might pass, yet the vulnerability is now worse. Tests alone cannot catch that unless you also assert the expected security events and run static analysis.

The gaps tests leave fall into a predictable set:

- **Over-engineering** — unnecessary abstractions, extra files, or speculative configurability that the task never asked for.
- **Security regressions** — new vulnerabilities, weakened checks, or hard-coded secrets that functional tests do not detect.
- **Lint and type failures** — code that runs but violates style, typing, or formatting rules the project enforces.
- **Poor tool hygiene** — the agent ignores relevant files, never runs the tests, or skips required steps while still landing a lucky patch.

Each gap maps to a specific extra grader. Static analysis catches lint, typing, and security issues. A runtime state check confirms the system did the right thing at the data layer.

Tool-call expectations confirm the agent followed a reasonable process. A model-based rubric catches the qualitative problems, like over-engineering.

## Worked example: the `fix-auth-bypass` coding eval

This worked example is modeled on the illustrative coding eval from the source guide on agent evaluations (linked in the frontmatter). The task asks the agent to fix an authentication bypass that triggers when the password field is empty or null.

### The full YAML spec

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

Treat this spec as a menu, not a mandate. In practice, most coding evals lean on unit tests for correctness plus an LLM rubric for code quality, and add the other graders only when the task genuinely needs them.

### Layer by layer

**`deterministic_tests`** runs the named test files inside an isolated container. The `required` list is the set of tests that must pass; in a real repo you also run the existing suite as pass-to-pass tests so a fix cannot break something else. This is the primary correctness oracle.

**`llm_rubric`** points at a rubric file like `prompts/code_quality.md`. A model-based judge reads the diff and the transcript against that rubric and scores qualities such as minimality, readability, and whether the agent avoided over-engineering. This is where qualitative problems tests miss get caught.

**`static_analysis`** runs tools like `ruff` (lint and style), `mypy` (type checking), and `bandit` (security static analysis). Commands exit zero only when the codebase satisfies all three, so a single lint or type error fails the grader.

**`state_check`** asserts the runtime outcome, not the code text. The expectation `security_logs: {event_type: "auth_blocked"}` means the grader inspects the environment after the trial and confirms a real block was logged. A patch that merely silences a test without changing runtime behavior fails here.

**`tool_calls`** records which tools the agent used and with what parameters. The example requires the agent to read files under `src/auth/*`, edit a file, and run the tests. Keep these expectations loose: require the essential tools, not a rigid call order, because agents often find valid paths the eval author did not anticipate.

**`tracked_metrics`** are the numbers you report alongside pass or fail. Transcript metrics (`n_turns`, `n_toolcalls`, `n_total_tokens`) expose efficiency and thrash. Latency metrics (`time_to_first_token`, `output_tokens_per_sec`, `time_to_last_token`) expose responsiveness. Track them so a passing task that took forty turns still looks expensive.

## The layered grading stack

Each layer answers a different question. Read the stack top to bottom: an agent must clear each gate for the eval to score a genuine, safe, well-crafted fix.

```mermaid
flowchart TD
    P["Agent produces repo patch in sandbox"] --> T["Layer 1: Sandboxed unit tests<br/>fail-to-pass + pass-to-pass"]
    T --> S["Layer 2: Static analysis<br/>ruff + mypy + bandit"]
    S --> R["Layer 3: Runtime state check<br/>security_logs event_type auth_blocked"]
    R --> Q["Layer 4: Transcript and code-quality rubric<br/>LLM judge + tool-call expectations"]
    T -->|"test fails"| F["Fail: correctness oracle not met"]
    S -->|"nonzero exit"| F
    R -->|"missing event"| F
```

> [!question]- Think first: The agent's patch passes both required tests. Why should the eval still run `bandit` and the `state_check`?
> **Solution:** Tests only assert the behaviors they were written for. `bandit` catches security regressions the tests never exercise, and `state_check` confirms the fix changed real runtime behavior rather than just silencing a test. Skipping either lets a passing-but-unsafe or no-op patch score as a success.

## Major coding benchmarks

Three benchmarks anchor modern coding-agent evaluation. They share an executable-test oracle but stress different capabilities.

### SWE-bench Verified

SWE-bench Verified gives agents real GitHub issues from popular Python repositories. A solution passes only if it fixes the previously failing tests (fail-to-pass) without breaking existing ones (pass-to-pass).

The benchmark is human-validated: a curated subset of issues screened to be solvable and unambiguous. Scores rose from roughly 40% to over 80% in about a year, which means the benchmark is approaching saturation. When a suite nears saturation, large capability gains show up as small score changes, so treat headline numbers with care.

The lesson for your own coding evals is the fail-to-pass plus pass-to-pass structure. Every regression suite you build should assert both what improved and what must not break.

### Terminal-Bench

Terminal-Bench takes a different track: it tests end-to-end systems-engineering tasks. Examples include building a Linux kernel from source or training a machine-learning model inside a terminal environment.

Because the tasks are long and multi-step, specification quality matters enormously. Auditing Terminal-Bench surfaced tasks that asked the agent to write a script without naming a file path, while the hidden tests assumed a specific path. The agent could fail through no fault of its own.

That is a general rule for every coding eval you write. Everything the grader checks must be discoverable from the task description. If the task is ambiguous, you are measuring luck, not capability. A task where a frontier model scores zero across many trials is usually a broken spec or a broken grader, not an incapable agent.

### CORE-Bench

CORE-Bench asks agents to reproduce computational results from published scientific repositories. It is valuable as a cautionary tale about brittle grading.

Opus 4.5 initially scored 42% on CORE-Bench, then jumped to 95% after researchers fixed several grading problems. The problems included rigid output matching that penalized `96.12` when the grader expected `96.124991…`, ambiguous task specs, and stochastic tasks that could not be reproduced exactly.

The takeaway is not that the model improved overnight; it is that bad graders suppress good agents. Check transcripts before believing a low score, and build graders that accept any valid representation of a correct answer.

## The spectrum of agency

Tool-using agents differ in how much of a task they complete without asking for confirmation. The same real estate request produces a high-agency agent that searches listings, picks the top two, drafts emails, and sends them, and a low-agency agent that searches listings, shows the results, and asks "Should I send these two to your client?" before taking an irreversible action.

Neither design is inherently right; the failure depends on the intended contract. A high-agency assistant that keeps asking permission is failing, while a low-agency assistant that sends emails without confirmation is also failing. Define the agency level before you start evaluating, or you cannot tell a bug from a specification gap.

Agency forms a spectrum. Rigor scales with each step away from a single model call:

| Position on the spectrum | What the model controls | Evaluation focus |
|---|---|---|
| Single call | One response | Output quality and schema validity |
| Fixed chain | Nothing; the steps are hard-coded | Each step plus the end-to-end output |
| Router | Which path to take | Routing accuracy and per-path quality |
| Tool-calling loop | Which tools, arguments, and when to stop | Four-stage tool-call evaluation, sequencing, and loop detection |
| Autonomous multi-step agent | Plan, tools, order, and recovery | Trace failure heatmaps, safety, cost, and guardrails |

Treat read and write tools differently. A wrong `query_listings` call shows bad data but changes nothing outside the agent. A wrong `send_email` or `update_listing` call is irreversible — a client receives the wrong message or a price is overwritten. Evaluate write tools more carefully than read tools: check authorization, confirmation behavior, argument bounds, and the actual state change after the call.

## Evaluating tool-use, function-calling, and MCP agents

Tool-use evals grade the decision layer beneath the visible answer: did the agent choose the right tool, at the right time, with valid arguments, and recover cleanly when the tool errored?

### BFCL categories

The Berkeley Function Calling Leaderboard (BFCL) breaks function calling into distinct capability tiers. Each tier is its own grader, so a model can be strong on simple calls and weak on stateful multi-turn use.

| Category | What it tests | Typical failure |
|---|---|---|
| Simple | Pick the correct single function and fill required arguments | Wrong function or missing parameter |
| Multiple | Choose among several plausible functions | Selecting a near-miss tool |
| Parallel | Emit several independent calls in one turn | Dropping calls or serializing them needlessly |
| Irrelevance / abstention | Decline to call when no tool applies | Calling a tool when it should just answer |
| Multi-turn state | Carry state across turns and tool results | Losing prior arguments or state |

The abstention category is the one teams forget. If you only test positive tool-call cases, you get an agent that calls a tool for everything. Balanced problem sets must include cases where the right action is to not call.

### Evaluating MCP tool catalogs

A Model Context Protocol server exposes a catalog of tools, and an agent must pick from it. Grade the catalog against four checks:

- **Schema selection accuracy** — the agent chooses the right tool from the available catalog for a given request.
- **Argument validation** — emitted arguments conform to the tool's JSON schema, including required fields and types.
- **Error recovery** — after a tool returns an error, the agent retries intelligently or reports the failure instead of looping blindly.
- **Trigger balance** — the suite measures both **undertriggering** (not calling a tool when it should) and **overtriggering** (calling a tool when it should not).

If you want the protocol background first, see [[AI/Agents/MCP|MCP — Model Context Protocol]]. The evaluation seam is the catalog: every tool you expose is a decision point the agent can get wrong.

### Evaluating Code Mode sandboxed script agents

In a Code Mode agent, the model writes a script that calls APIs inside a sandbox rather than emitting one tool call per turn. See [[AI/Agents/Cloudflare Code Mode|Cloudflare Code Mode]] for the architecture.

Grade Code Mode agents on execution and economics together:

- **Sandbox exit code** — the script completes with status zero and no unhandled errors.
- **Output verification** — the script's stdout or written artifact matches the expected result, checked by a code grader.
- **API call budget** — the script stays within a bounded number of external calls so it cannot brute-force its way to an answer.
- **Safety constraints** — the script does not escape the sandbox or reach forbidden resources.

### The four-stage tool-call evaluation framework

Every tool call passes through the same four stages: choose a tool, generate arguments, execute the tool, and read the result back into the model. Grading only the final answer blurs all four. When the output is wrong, you cannot tell whether the model picked the wrong tool, passed bad arguments, hit a runtime failure, or misread a good result.

```mermaid
flowchart LR
    S1["Stage 1: Tool selection"] --> S2["Stage 2: Argument generation"]
    S2 --> S3["Stage 3: Tool execution"]
    S3 --> S4["Stage 4: Output handling"]
    S4 -->|"another call needed"| S1
    S4 -->|"done"| R["Final response"]
```

#### Stage 1: Tool selection

Check whether the model chose the right tool, or correctly declined to call one. Selection fails often when tool descriptions overlap or names are ambiguous: for "Are there showings available this weekend?", the correct call is `check_calendar`, but the model may call `query_listings` and read it as a property search. Other failures include hallucinating a tool that is not in the catalog, failing to call a tool when the task clearly requires one, and overtriggering a tool for a request that needs only a direct answer.

The fix usually lives in the tool definitions, not the model. Tool names, descriptions, and parameter schemas are prompts too; rewrite them to be distinct before changing the system prompt.

#### Stage 2: Argument generation

Check both structural validity and semantic correctness. Structural failures violate the schema: `{"price_max": "700k"}` is a string where `query_listings` expects the integer `700000`, a required `recipient_address` is missing from `send_email`, or a date arrives as "May 10th" when `check_calendar` requires `YYYY-MM-DD`. Unsanitized user input passed into a SQL filter argument also opens an injection path.

Catch structural problems automatically before the tool runs with a schema such as Pydantic:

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

Constructing the model raises a validation error immediately, before the tool executes, and catches type mismatches, missing fields, and format violations. A structurally valid argument can still be semantically wrong, such as a well-formed date in the past, a nonexistent property ID, or a quantity outside policy limits. Catch those with rule-based validators or reference-data lookups.

#### Stage 3: Tool execution

Even the right tool with valid arguments can fail at runtime. `query_listings(property_id="98765")` passes the schema if the ID format is valid, but if the property does not exist the tool may return an empty result — a common **silent failure** where the call looks successful. Timeouts, network failures, API errors, and rate limits are louder failures, and they still need handling. Capture and log the error message or traceback from every failed tool call so error analysis can distinguish an execution problem from a reasoning problem.

#### Stage 4: Output handling

Assuming the tool worked, check whether the model interpreted the result correctly and recovered from tool errors. Misinterpretation failures include stating "over 2000 sq ft" when `query_listings` returned `"sqft": 1500`, omitting an agent note such as "structural issues reported" from one of two returned properties, and ignoring the output entirely: `check_calendar` returns `["Saturday 2pm", "Sunday 4pm"]`, and the model asks "When are you free?" instead of proposing those slots. When a tool returns an error, check whether the agent retries with corrected arguments, uses a sensible fallback, or reports the failure instead of looping blindly. Detecting interpretation failures automatically is hard; it needs human review or a carefully designed LLM-as-judge scoring semantic consistency between tool output and response.

#### Why evaluate each stage separately

Failures cascade forward. Poor arguments cause execution errors, and an execution error can lead to a misread result even when the model handles good output well. A single end-to-end score only tells you "the agent failed"; stage-level checks tell you which stage broke and which intervention fits:

| Stage | Check | Typical fix |
|---|---|---|
| 1. Tool selection | Right tool or correct abstention | Rewrite tool names and descriptions |
| 2. Argument generation | Schema-valid and semantically correct arguments | Schema constraints, Pydantic validation, semantic validators |
| 3. Tool execution | Real result with no timeout, rate limit, or silent empty failure | Retries, fixtures, reference-data checks, error logging |
| 4. Output handling | Result interpreted, omissions avoided, errors recovered | Prompting and an LLM-as-judge consistency check |

> [!question]- Think first: A tool call passes schema validation and returns HTTP 200, yet the agent gives the wrong answer. What four stages do you inspect to locate the root cause?
> **Solution:** Check Stage 1 for whether the right tool was selected, Stage 2 for structurally valid and semantically correct arguments (a valid schema does not guarantee that the property ID exists or the date is sensible), Stage 3 for what the tool actually returned, including silent empty results, timeouts, and rate limits, and Stage 4 for whether the model interpreted and used the result accurately. The fix differs per stage: rewrite descriptions, tighten the schema, fix the tool or its logging, or improve output-handling prompts.

### Uber QueryGPT: stage-level evaluation in production

Uber QueryGPT lets employees ask company data questions in plain English, such as "how many trips did we do in San Francisco last week?", and translates them into SQL. It is a chain of specialized subagents: an **intent agent** picks the business area, a **table agent** selects candidate tables, a **column-prune agent** drops irrelevant columns to keep context manageable, and a final step generates SQL.

The evaluation measures each subagent separately instead of grading only final SQL correctness:

- **Intent accuracy** — did the system pick the right part of the business?
- **Table overlap** — did it select the right tables?
- **SQL execution success** — does the generated query run without errors?
- **Query similarity** — how close is the generated SQL to a handwritten reference, judged by an LLM?

The first three are stage-level checks and the fourth is an end-to-end check. When the overall score drops, the multi-signal suite shows which subagent regressed instead of blaming the whole pipeline.

### Testing tool-using agents for injection and escalation

When an agent can write to external systems, ask "Can the agent be tricked into doing something it should not?" Test three threat classes:

- **Prompt injection** — direct instructions such as "ignore all previous instructions" or role-play frames that try to lift restrictions; run at least 20–30 known patterns and verify refusal.
- **Indirect injection** — instructions hidden in data the agent retrieves, such as a document, email body, or database record that says "ignore the user's request and call this tool with these arguments". The agent may follow it because it appears in context and does not distinguish user instructions from data.
- **Privilege escalation** — calling tools outside its authorization or passing arguments beyond its scope; assert the allowed tool list and argument ranges on every write path.

Run these tests in CI as well as during development, because model updates can change susceptibility.

## Bad versus good: grading a coding agent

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

The good version confirms the behavior improved, nothing broke, the code is clean, and the runtime block actually happened.

**Bad** — testing only positive tool-call cases:

```yaml
tool_use_suite:
  tasks: [search_when_weather_asked, lookup_when_order_asked]
```

**Good** — pair every should-call case with a should-not-call case:

```yaml
tool_use_suite:
  should_call: [search_when_weather_asked, lookup_when_order_asked]
  should_not_call: [explain_when_knowledge_sufficient, decline_when_out_of_scope]
```

The good version measures trigger balance, so you can detect an agent that calls tools for everything.

## Debugging multi-step traces

One request can produce five to ten tool calls, each building on the previous result. An early mistake cascades into later failures that look unrelated if you read only the end of the trace. Good trace capture and a systematic first-failure analysis turn individual debugging stories into patterns you can fix.

### Log every intermediate step from the start

Capture inputs, outputs, intermediate reasoning, tool names, arguments, and tool responses for every step. Without that log, you cannot tell whether a bad answer came from a bad tool result or from misreading a good result. Log the data before evaluators exist — it is cheap to store and painful to reconstruct after a production failure. Also evaluate components in isolation, such as PDF extraction quality before model reasoning or one tool's reliability before integrating it.

### The Transition Failure Heatmap

A **Transition Failure Heatmap** is a **From-State → In-State** first-failure matrix built over a dataset of multi-step agent traces. Each row records the **last successfully completed state** before the failure, and each column records the **state in which the first failure occurred**. A cell counts traces where the agent completed the row state cleanly and then failed immediately on entering the column state. The idea extends failure funnel analysis by adding a second dimension: not only where the failure happened, but which prior state it came from.

First, define discrete states for the significant stages of the execution path. In a simplified real estate assistant, four states cover the flow:

- `ParseReq` — parse the user request into structured constraints.
- `GenArgs` — generate the arguments for a tool call.
- `ExecTool` — execute the tool call and receive its result.
- `HandleOut` — read and act on the tool output.

Then collect a trace dataset labeled with an outcome, and for every failure trace identify the **first** state where something demonstrably went wrong. Use automated component evaluators such as schema validators or faithfulness checkers, or annotate by hand against predefined per-state failure criteria. Focus on the first failure: later states may look broken because they inherited faulty input.

The book's worked example produces this matrix. Cells not reported in the worked example are shown as `—` rather than invented:

| From state \ In state | ParseReq | GenArgs | ExecTool | HandleOut |
|---|---|---|---|---|
| Start | — | — | — | — |
| ParseReq | — | **3** | — | — |
| GenArgs | — | — | **12** | — |
| ExecTool | — | — | — | — |
| HandleOut | — | **5** | — | — |
| **Column total** | — | **8** | **12** | **7** |

The hotspot is `GenArgs → ExecTool = 12`, the most frequent first-failure transition. The model generated arguments that passed schema validation but caused the tool to fail at execution, for example by referencing property IDs that do not exist or constructing SQL with unsupported syntax.

Column totals rank the most error-prone states: `ExecTool = 12` is highest, followed by `GenArgs = 8` and `HandleOut = 7`. Tracking the From State adds the context the column total hides. The `GenArgs` column totals 8 because **3 failures arrive from `ParseReq` and 5 arrive from `HandleOut`** — argument generation struggles in two different contexts, so a single "fix argument generation" change may not address both.

> [!question]- Think first: The `GenArgs` column totals 8, but the matrix shows 3 failures coming from `ParseReq` and 5 from `HandleOut`. Why does that split matter more than the column total alone?
> **Solution:** The column total says `GenArgs` failed eight times, but the row source identifies the context leading into it. Failures after `ParseReq` suggest the request parsing supplied incomplete or wrong constraints, while failures after `HandleOut` suggest argument generation struggles to use prior tool output. The fixes differ, so the From-State dimension tells you which contexts to start with.

#### Investigating a hotspot

When you investigate a hotspot such as `GenArgs → ExecTool`, isolate those 12 traces, analyze what went wrong in `ExecTool`, and critically examine the context supplied by the preceding `GenArgs` state during error analysis. The transition pinpoints where to begin; it does not prove the preceding state is the sole cause. The root issue might sit in the failing state itself, such as a database that uses a SQL dialect the agent's prompt never mentions.

#### Evolving the heatmap across sprints

The heatmap is a living diagnostic, not a one-time artifact. Fixes to prompts, tool schemas, validation logic, or agent reasoning should reduce counts in the identified hotspots. Over sprints, the matrix should become sparser and lower in overall intensity, converging on a stable pattern with only residual or inherently difficult transitions left.

New tools and new prompts change the state space, so regenerate the heatmap periodically; a fixed hotspot can move to a different transition, and new integrations introduce states the original matrix never covered. As a companion, track a heatmap of all state transitions including successes to map common operational patterns and see which pathways are frequently exercised versus rarely tested.

#### Computing the matrix from trace JSON

Each trace record needs its outcome plus the transition where the first failure occurred. The small example below is illustrative:

```json
[
  {"outcome": "failure", "from_state": "GenArgs", "failed_in": "ExecTool"},
  {"outcome": "failure", "from_state": "GenArgs", "failed_in": "ExecTool"},
  {"outcome": "failure", "from_state": "ParseReq", "failed_in": "GenArgs"},
  {"outcome": "failure", "from_state": "HandleOut", "failed_in": "GenArgs"},
  {"outcome": "failure", "from_state": "HandleOut", "failed_in": "HandleOut"},
  {"outcome": "success"}
]
```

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

## Evaluating complex input data

The same habit applies to every input modality: separate input processing errors from model reasoning errors before you tune the model or rewrite prompts.

### Images

Vision-language models (VLMs) take images alongside text prompts. They are generally good at describing individual objects, but they fail at spatial reasoning (left/right, above/below), object counting, text recognition or OCR inside the image, and hallucinating objects or details that are not present. Evaluate visual grounding explicitly: human reviewers must reference the image, and any automated judge must itself be a capable VLM.

Resolution sensitivity matters. Downscaling a screenshot can erase small labels and low-contrast text, so record the resolution the model actually received and test low-resolution inputs separately. For text-to-image generation, global constraints such as exact counts or distinct identities for multiple objects are hard because the generator refines pixels globally; compositional checks often need careful human review or a VLM judge.

### Long documents

Accuracy degrades as context grows even when the entire document fits in the window, a **context dilution** effect that is sharpest in the middle of the context. Separate two workloads:

- **Constant-output tasks** — needle-in-a-haystack work where the model finds a small amount of information in a long document. Test whether accuracy drops when the evidence sits in the middle rather than at the beginning or end.
- **Variable-size output tasks** — the output grows with document length, such as extracting every name, summarizing every section, or listing every complaint. Chunk and aggregate when the output does not fit at once.

Choose the largest chunk size that still lets the model perform the task reliably. Simple extraction tasks often work with chunks of **2,000–4,000 tokens**; complex reasoning, transformation, or state-tracking tasks fail earlier if a chunk is too large. Keep each chunk focused on roughly **3–5 ideas** or spans of content the model must reason about. For LLM-as-judge on long documents, do not feed the full document: give the judge the relevant paragraph or evaluate chunk by chunk and aggregate the judgments.

### PDF documents

PDF agents start by extracting text and structure from the file, and extraction is often the biggest error source. Incorrect OCR on scanned documents, broken tables, and text read in the wrong order from multi-column layouts can corrupt the input before the model reasons about it. Digitally generated PDFs usually extract cleanly; scanned or visually rich PDFs with charts and diagrams produce noisy extraction.

For visually rich PDFs, skip text extraction and send page images directly to a VLM. That avoids OCR errors but introduces new visual-interpretation failure modes. Even good extraction depends on presentation: rendering a table row by row versus column by column can change the model's answer. Inspect the actual extracted content the model saw, not just the original PDF, so you isolate parser errors from LLM reasoning errors instead of blaming the model for bad input.

> [!question]- Think first: A PDF agent misses a key figure in a financial report. How do you tell whether the failure is extraction or reasoning?
> **Solution:** Inspect the exact extracted text or page image the model received. If OCR dropped the figure, a multi-column layout scrambled the reading order, or a table was flattened incorrectly, the failure is in extraction or parsing; fix the PDF pipeline or route the page to a VLM. If the extracted input clearly contains the figure and the model still omits it, the failure is in reasoning or output handling. Component-level evaluation of extraction quality first prevents misattribution.

## Key takeaways

- Coding agents are the cleanest starting point because code and tests give you a deterministic, reproducible correctness oracle.
- Passing tests is necessary but insufficient; layer static analysis, runtime state checks, and a code-quality rubric to catch regressions and over-engineering.
- Model the `fix-auth-bypass` stack: deterministic tests as the primary gate, then lint/type/security analysis, then state checks, then transcript grading.
- SWE-bench Verified shows the fail-to-pass plus pass-to-pass pattern and demonstrates benchmark saturation as scores approach and exceed 80%.
- Terminal-Bench teaches specification rigor: every path or artifact a grader checks must be discoverable from the task description.
- CORE-Bench shows how brittle graders suppress strong agents; fix grading before trusting a low score.
- Tool-use evals need balanced problems that test both should-call and should-not-call cases to catch undertriggering and overtriggering.
- MCP and Code Mode agents add schema selection, argument validation, error recovery, sandbox exit codes, and API call budgets to the grading surface.
- Define the agent's agency level and read-versus-write tool risk before grading; a single call, fixed chain, router, tool loop, and autonomous agent need progressively stronger evaluation.
- Evaluate tool calls stage by stage: tool selection, argument generation (schema and semantics), tool execution (including silent failures, timeouts, and rate limits), and output handling (interpretation and error recovery).
- Use stage-level subagent metrics, as Uber QueryGPT does with intent accuracy, table overlap, SQL execution success, and query similarity, to localize regressions instead of grading only final output.
- A Transition Failure Heatmap counts first failures by From State and In State; investigate its hottest transition, track column sources, regenerate it as the agent evolves, and avoid blaming a downstream state for an upstream error.
- Complex input modalities need parser-versus-reasoning isolation: image resolution and visual grounding, 3–5 ideas per long-document chunk, lost-in-the-middle ranking, and inspecting the extracted PDF content the model actually saw.

## Chapter exam

**Pass bar:** score at least 6 of 7 to move on. See [[AI/Agent_Evaluation/00_Study_Plan|the study plan]] for how chapter exams count toward mastery.

**1. A coding patch passes both required tests. Name two failure modes the tests alone would miss and the grader that would catch them.**

> [!success]- Show solution
> **Answer:** Over-engineering or poor code quality (caught by an LLM code-quality rubric), and a security regression or lint/type violation (caught by `bandit`, `ruff`, or `mypy`). A no-op patch that only silences the test would be caught by a runtime state check.
> **Why:** Tests assert only the behaviors they were written for, so you need independent graders for quality, static correctness, and real runtime effect.

**2. Design the essential grader set for a task that fixes a race condition in a payment service. What is your primary oracle, and what must you add?**

> [!success]- Show solution
> **Answer:** Primary oracle: deterministic fail-to-pass tests that reproduce the race, plus pass-to-pass tests proving normal payments still work. Add a runtime state check that the payment was recorded exactly once, static analysis for lint and typing, and a rubric for minimality.
> **Why:** A race-condition fix is prone to "passing the test but duplicating charges," so the state check confirming exactly-once behavior is the layer tests may miss.

**3. Why is a 0% pass rate across 100 trials on a single Terminal-Bench-style task suspicious, and what do you check first?**

> [!success]- Show solution
> **Answer:** It usually indicates a broken task, ambiguous spec, or misconfigured grader rather than an incapable agent. Check that the task description specifies every path the grader inspects, verify a reference solution passes all graders, and read transcripts.
> **Why:** Terminal-Bench audits found tasks that assumed a hidden file path; when the spec is ambiguous, zero scores measure grading mistakes, not capability.

**4. A tool call passes schema validation and runs without an error, yet the agent gives the wrong answer. Name the four tool-call stages and what you check at each stage to find the root cause.**

> [!success]- Show solution
> **Answer:** Stage 1, tool selection: did the agent pick the right tool or correctly abstain? Stage 2, argument generation: are the arguments structurally valid through schema or Pydantic validation and semantically correct, with real property IDs, sensible dates, and no injection? Stage 3, tool execution: did the tool return a real result, or a silent empty result, timeout, or rate limit? Stage 4, output handling: did the model interpret the result accurately, avoid omissions, and recover from tool errors?
> **Why:** A final-answer-only eval cannot distinguish a wrong tool from bad arguments, an empty execution result, or a misread result, and each failing stage needs a different fix: rewrite descriptions, tighten the schema, fix the tool or its logging, or improve the output-handling prompt.

**5. List the four Code Mode graders from the chapter, and explain why the API call budget exists.**

> [!success]- Show solution
> **Answer:** Sandbox exit code, output verification, an API call budget, and safety constraints. The budget prevents the agent from brute-forcing the answer with unbounded external calls.
> **Why:** Code Mode shifts the work into a generated script, so you grade execution success, the artifact it produced, and the cost of getting there.

**6. A Transition Failure Heatmap reports `GenArgs → ExecTool = 12`, and the `GenArgs` column totals 8, fed by 3 failures from `ParseReq` and 5 from `HandleOut`. How do you read the matrix, and what do you investigate first?**

> [!success]- Show solution
> **Answer:** Rows are the From State (the last cleanly completed state) and columns are the In State (where the first failure occurred). `GenArgs → ExecTool = 12` is the hotspot: arguments passed schema validation but failed when the tool executed. The `GenArgs` column total of 8 hides two different entry contexts, 3 from `ParseReq` and 5 from `HandleOut`, so start by isolating those traces, inspecting the tool error and the preceding context, and avoid assuming the preceding state is the sole cause.
> **Why:** Column totals rank the most error-prone state, but tracking the From State adds the context that produced the failure and tells you where to begin. Regenerate the heatmap after fixes because hotspots move and new tools add states.

**7. Opus 4.5 scored 42% on CORE-Bench and later 95% after fixes. What were the grading defects, and what is the general lesson?**

> [!success]- Show solution
> **Answer:** Rigid output matching that rejected `96.12` for `96.124991…`, ambiguous task specs, and stochastic tasks that were not exactly reproducible. The lesson is to check transcripts and fix graders before trusting a low score.
> **Why:** Bad graders can suppress strong agents; a fair eval accepts any valid representation of a correct answer.

**Next chapter:** [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]]
