---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 8"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "OpenAI, Introducing SWE-bench Verified"
  - "Jimenez et al., SWE-bench (2023)"
  - "Terminal-Bench"
  - "Chen et al., CORE-Bench (2024)"
  - "Berkeley Function Calling Leaderboard (BFCL)"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - coding-agents
  - tool-use
  - benchmarks
created: 2026-12-22
updated: 2026-12-22
---

# 1. Evaluating coding and tool-use agents

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 3 — Agent archetypes and benchmarks|Theme 3 — Agent archetypes and benchmarks]] · Prev: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]] · Next: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]]

**In one sentence:** Coding and tool-use agents are the cleanest place to start agent evaluation because correctness can be checked by executing code and tests, but a rigorous eval still layers static analysis, runtime-state checks, process constraints, and a code-quality rubric on top of the test suite.

**If you remember only one thing:** A green unit test is necessary but never sufficient — grade the outcome, the quality of the change, and the safety of the path the agent took, not just whether one test passed.

## Objective

By the end of this chapter you will be able to:

- Layer tests, static analysis, state checks, and rubrics for coding agents.
- Explain SWE-bench Verified, Terminal-Bench, and CORE-Bench grading.
- Evaluate tool-use, MCP, and Code Mode agents across four stages.
- Read transition-failure heatmaps and isolate parser errors from reasoning errors.

## Guided walkthrough

Software correctness is unusually objective: run the code, execute tests, and get a binary verdict two engineers would agree on. That makes coding agents the natural first archetype for deterministic graders. But passing tests is necessary, not sufficient — an agent can fix a narrow test by deleting the authentication check entirely, over-engineer a simple fix, introduce a static-analysis failure, or land a lucky patch without running the tests. Static analysis catches lint, typing, and security issues; runtime state checks confirm the data layer; tool-call checks confirm a reasonable process; a model-based rubric catches over-engineering. The canonical archetype comparison and benchmark details live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]].

The `fix-auth-bypass` eval layers five grader types: `deterministic_tests` (required harness test files inside an isolated container), `llm_rubric` (code quality and minimality), `static_analysis` (`ruff`, `mypy`, `bandit`), `state_check` (a real `auth_blocked` security-log event), and `tool_calls` (essential tools, not a rigid order), plus tracked transcript and latency metrics.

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

### Benchmarks and the spectrum of agency

- **SWE-bench Verified** gives real GitHub issues from popular Python repos; a solution passes only if fail-to-pass tests pass without breaking pass-to-pass tests. Human-validated and approaching saturation (scores rose from ~40% to over 80% in a year), so headline numbers deserve care.
- **Terminal-Bench** tests end-to-end systems-engineering tasks in a terminal. Audits found tasks that never named a file path the hidden tests assumed; every path or artifact a grader checks must be discoverable from the task description.
- **CORE-Bench** asks agents to reproduce scientific results and is a cautionary tale about brittle graders: a 42% score became 95% after fixing rigid output matching (`96.12` vs `96.124991…`), ambiguous specs, and nondeterministic tasks.

Define the agent's **agency level** before evaluating: single call, fixed chain, router, tool-calling loop, or autonomous multi-step agent. The failure depends on the intended contract — a high-agency assistant that keeps asking permission is failing, and a low-agency assistant that sends emails without confirmation is also failing. Treat read and write tools differently: a wrong `query_listings` shows bad data; a wrong `send_email` or `update_listing` is irreversible, so check authorization, confirmation behavior, argument bounds, and the actual state change.

### Tool-use, MCP, Code Mode, and the four stages

BFCL breaks function calling into simple, multiple, parallel, irrelevance/abstention, and multi-turn state tiers. The abstention tier is the one teams forget: if you only test should-call cases, you get an agent that calls a tool for everything. For MCP catalogs, grade schema selection accuracy, argument validation, error recovery, and trigger balance (undertriggering and overtriggering). For Code Mode, grade sandbox exit code, output verification, API call budget, and safety constraints (see [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]).

Every tool call passes through four stages. Grading only the final answer blurs all four and makes root cause invisible:

```mermaid
flowchart LR
    S1["Stage 1: Tool selection"] --> S2["Stage 2: Argument generation"]
    S2 --> S3["Stage 3: Tool execution"]
    S3 --> S4["Stage 4: Output handling"]
    S4 -->|"another call needed"| S1
    S4 -->|"done"| R["Final response"]
```

| Stage | Check | Typical fix |
| --- | --- | --- |
| 1. Tool selection | Right tool or correct abstention | Rewrite tool names and descriptions |
| 2. Argument generation | Schema-valid and semantically correct arguments | Schema constraints, Pydantic validation, semantic validators |
| 3. Tool execution | Real result with no timeout, rate limit, or silent empty failure | Retries, fixtures, reference-data checks, error logging |
| 4. Output handling | Result interpreted, omissions avoided, errors recovered | Prompting and an LLM-as-judge consistency check |

Stage-level subagent metrics work in production too: Uber QueryGPT measures intent accuracy, table overlap, SQL execution success, and query similarity separately, so a drop points at the regressed subagent instead of blaming the whole pipeline.

> [!question]- Think first: A tool call passes schema validation and returns HTTP 200, yet the agent gives the wrong answer. What four stages do you inspect to locate the root cause?
> **Solution:** Check Stage 1 for whether the right tool was selected, Stage 2 for structurally valid and semantically correct arguments (a valid schema does not guarantee that the property ID exists or the date is sensible), Stage 3 for what the tool actually returned, including silent empty results, timeouts, and rate limits, and Stage 4 for whether the model interpreted and used the result accurately. The fix differs per stage: rewrite descriptions, tighten the schema, fix the tool or its logging, or improve output-handling prompts.

### Transition failure heatmaps and complex inputs

Capture inputs, outputs, reasoning, tool names, arguments, and tool responses from the start. A **Transition Failure Heatmap** is a From-State → In-State first-failure matrix over multi-step traces: each row is the last cleanly completed state, each column is the state where the first failure occurred, and each cell counts traces that completed the row state cleanly and then failed on entering the column state.

Using states `ParseReq`, `GenArgs`, `ExecTool`, and `HandleOut`, the worked matrix has its hotspot at `GenArgs → ExecTool = 12` (arguments that pass schema validation but fail execution, such as nonexistent property IDs). Column totals rank error-prone states (`ExecTool = 12`, `GenArgs = 8`, `HandleOut = 7`), but the From-State dimension matters: `GenArgs = 8` splits into 3 failures arriving from `ParseReq` and 5 from `HandleOut` — two different contexts with different fixes. Regenerate the heatmap as prompts and tools evolve; hotspots move and new states appear.

> [!question]- Think first: The `GenArgs` column totals 8, but the matrix shows 3 failures coming from `ParseReq` and 5 from `HandleOut`. Why does that split matter more than the column total alone?
> **Solution:** The column total says `GenArgs` failed eight times, but the row source identifies the context leading into it. Failures after `ParseReq` suggest the request parsing supplied incomplete or wrong constraints, while failures after `HandleOut` suggest argument generation struggles to use prior tool output. The fixes differ, so the From-State dimension tells you which contexts to start with.

Complex input modalities follow the same isolation habit: separate parser errors from reasoning errors. Vision-language models fail at spatial reasoning, counting, OCR, and hallucinating objects; record the actual resolution received and test low-resolution inputs. Long documents suffer context dilution, sharpest in the middle (lost-in-the-middle; accuracy can drop >30 points at position 10 of 20); use constant-output needle tests and variable-size output chunking (2,000–4,000 tokens for extraction, 3–5 ideas per chunk). PDF agents often fail at extraction first — inspect the exact extracted text or page image the model saw before blaming reasoning. If OCR dropped the figure, a multi-column layout scrambled reading order, or a table was flattened incorrectly, the failure is extraction or parsing; if the extracted input clearly contains the figure and the model still omits it, the failure is reasoning or output handling.

## Worked scenario: the `fix-auth-bypass` coding eval

The task asks the agent to fix an authentication bypass triggered when the password field is empty or null. A bad grader string-matches the diff for `if not password`, passing any patch containing that substring even if it deletes auth. A good grader runs the real oracle in an isolated container, layers `ruff`/`mypy`/`bandit`, verifies the `auth_blocked` security log event, and requires the agent to read the auth files, edit, and run tests while leaving call ordering loose. For tool-use suites, pair every should-call case with a should-not-call case so trigger balance is measured.

## Key takeaways

- Coding agents are the cleanest starting point because code and tests give you a deterministic, reproducible correctness oracle.
- Passing tests is necessary but insufficient; layer static analysis, runtime state checks, and a code-quality rubric to catch regressions and over-engineering.
- SWE-bench Verified shows the fail-to-pass plus pass-to-pass pattern and benchmark saturation as scores approach and exceed 80%.
- Terminal-Bench teaches specification rigor: every path or artifact a grader checks must be discoverable from the task description.
- CORE-Bench shows how brittle graders suppress strong agents; fix grading before trusting a low score.
- Tool-use evals need balanced should-call and should-not-call cases to catch undertriggering and overtriggering.
- MCP and Code Mode agents add schema selection, argument validation, error recovery, sandbox exit codes, and API call budgets to the grading surface.
- Define the agent's agency level and read-versus-write tool risk before grading.
- Evaluate tool calls stage by stage: selection, argument generation, execution, and output handling.
- Use stage-level subagent metrics to localize regressions instead of grading only final output.
- A Transition Failure Heatmap counts first failures by From State and In State; track column sources, investigate the hottest transition, and regenerate as the agent evolves.
- Complex input modalities need parser-versus-reasoning isolation: image resolution and visual grounding, 3–5 ideas per long-document chunk, lost-in-the-middle, and inspecting extracted PDF content.

## Chapter exam

**Pass bar:** score at least 6 of 7 to move on. See [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]] for how chapter exams count toward mastery.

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

## Further investigation

- Canonical archetype comparison, benchmark details, and tool-eval framework: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]
- Next chapter: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]]
- Practice: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Lab 6 — four-stage tool-call debugger and heatmap]]
- Related protocols: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] · [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]]
