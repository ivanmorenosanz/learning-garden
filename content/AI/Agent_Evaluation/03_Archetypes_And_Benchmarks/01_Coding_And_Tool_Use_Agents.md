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

> [!question]- Think first: Your MCP eval passes 100% of tasks, and every task requires one tool call. What capability gap is invisible in this suite?
> **Solution:** Abstention and trigger balance. With only positive cases you never test whether the agent declines to call when no tool applies, so it can overtrigger and still score perfectly. Add irrelevance cases where the correct action is to answer directly.

### Evaluating Code Mode sandboxed script agents

In a Code Mode agent, the model writes a script that calls APIs inside a sandbox rather than emitting one tool call per turn. See [[AI/Agents/Cloudflare Code Mode|Cloudflare Code Mode]] for the architecture.

Grade Code Mode agents on execution and economics together:

- **Sandbox exit code** — the script completes with status zero and no unhandled errors.
- **Output verification** — the script's stdout or written artifact matches the expected result, checked by a code grader.
- **API call budget** — the script stays within a bounded number of external calls so it cannot brute-force its way to an answer.
- **Safety constraints** — the script does not escape the sandbox or reach forbidden resources.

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

> [!question]- Think first: A coding eval scores zero across 100 trials on one task. Is the agent incapable, or is something else likely wrong?
> **Solution:** A zero across many trials on a single task is usually a signal of a broken task or grader, not an incapable agent. Check the task spec for ambiguity, verify a reference solution passes every grader, and read the transcripts before blaming the model.

## Key takeaways

- Coding agents are the cleanest starting point because code and tests give you a deterministic, reproducible correctness oracle.
- Passing tests is necessary but insufficient; layer static analysis, runtime state checks, and a code-quality rubric to catch regressions and over-engineering.
- Model the `fix-auth-bypass` stack: deterministic tests as the primary gate, then lint/type/security analysis, then state checks, then transcript grading.
- SWE-bench Verified shows the fail-to-pass plus pass-to-pass pattern and demonstrates benchmark saturation as scores approach and exceed 80%.
- Terminal-Bench teaches specification rigor: every path or artifact a grader checks must be discoverable from the task description.
- CORE-Bench shows how brittle graders suppress strong agents; fix grading before trusting a low score.
- Tool-use evals need balanced problems that test both should-call and should-not-call cases to catch undertriggering and overtriggering.
- MCP and Code Mode agents add schema selection, argument validation, error recovery, sandbox exit codes, and API call budgets to the grading surface.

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

**4. Your tool-use suite includes only queries that should trigger search. What two failure modes become invisible?**

> [!success]- Show solution
> **Answer:** Overtriggering (searching when a direct answer is sufficient) and poor abstention (calling the tool when out of scope). You need should-not-call cases to see either.
> **Why:** Balanced problem sets test both the behavior occurring and not occurring; one-sided suites create one-sided optimization.

**5. List the four Code Mode graders from the chapter, and explain why the API call budget exists.**

> [!success]- Show solution
> **Answer:** Sandbox exit code, output verification, an API call budget, and safety constraints. The budget prevents the agent from brute-forcing the answer with unbounded external calls.
> **Why:** Code Mode shifts the work into a generated script, so you grade execution success, the artifact it produced, and the cost of getting there.

**6. A teammate proposes requiring an exact ordered sequence of tool calls in every coding task. What is the risk?**

> [!success]- Show solution
> **Answer:** Overly rigid process checks punish valid alternative approaches the eval author did not anticipate, making the eval brittle. Prefer grading the outcome and requiring only essential tools, not their order.
> **Why:** The guidance is to grade what the agent produced, not the exact path it took, because capable agents find creative valid routes.

**7. Opus 4.5 scored 42% on CORE-Bench and later 95% after fixes. What were the grading defects, and what is the general lesson?**

> [!success]- Show solution
> **Answer:** Rigid output matching that rejected `96.12` for `96.124991…`, ambiguous task specs, and stochastic tasks that were not exactly reproducible. The lesson is to check transcripts and fix graders before trusting a low score.
> **Why:** Bad graders can suppress strong agents; a fair eval accepts any valid representation of a correct answer.

**Next chapter:** [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]]
