---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 8"
  - "Jimenez et al. (2023) — SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
  - "Xia et al. (2024) — Agentless: Demystifying LLM-based Software Engineering Agents"
  - "Chen et al. (2021) — Evaluating Large Language Models Trained on Code"
  - "Yao et al. (2022) — ReAct: Synergizing Reasoning and Acting in Language Models"
  - "Schick et al. (2023) — Toolformer: Language Models Can Teach Themselves to Use Tools"
  - "Patil et al. (2023) — Gorilla: Large Language Model Connected with Massive APIs"
  - "Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "OpenAI, Introducing SWE-bench Verified"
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
updated: 2026-12-24
---

# 01 — Evaluating coding and tool-use agents

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 3 — Agent archetypes and benchmarks|Theme 3 — Agent archetypes and benchmarks]] · Prev: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]] · Next: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]]

> [!abstract] Abstract
> Coding and tool-use agents are the cleanest entry point for agent evaluation because executable tests supply a deterministic, reproducible correctness oracle [1][2]. Yet a passing unit test is necessary rather than sufficient: an agent can weaken an assertion, delete an authentication check, introduce a static-analysis regression, or land a lucky patch without executing anything [1]. Rigorous evals therefore layer sandboxed fail-to-pass and pass-to-pass tests, static analysis, runtime state checks, tool-call process constraints, and a model-based code-quality rubric, and they grade tool calls across selection, argument generation, execution, and output handling [1][2]. This chapter develops that layered grader set, examines SWE-bench Verified, Terminal-Bench, CORE-Bench, and the Berkeley Function Calling Leaderboard, and introduces transition-failure heatmaps for localizing the first failing step in multi-step traces.

**In one sentence:** Coding and tool-use agents are the cleanest place to start agent evaluation because correctness can be checked by executing code and tests, but a rigorous eval still layers static analysis, runtime-state checks, process constraints, and a code-quality rubric on top of the test suite.

**If you remember only one thing:** A green unit test is necessary but never sufficient — grade the outcome, the quality of the change, and the safety of the path the agent took, not just whether one test passed.

> [!info] New to coding and tool-use agent evals?
> Imagine hiring a contractor to fix a leaking pipe. You would not accept a report that says "the test bucket underneath stayed empty" if the contractor also tore out the shutoff valve, overcharged you for a two-hour job, or simply turned off the water main to the whole house. You check that the leak is fixed (tests), that the plumbing still meets code (static analysis), that the water actually reaches the right rooms (runtime state), that the contractor followed a sensible sequence of steps (tool-call process), and that the work is proportionate and clean (code-quality rubric). Coding agents demand exactly this layered inspection because a single green test only proves one narrow thing.

```mermaid
flowchart TD
    P["Agent produces repository patch in isolated sandbox"] --> T["Layer 1: Sandboxed unit tests<br/>fail-to-pass + pass-to-pass"]
    T --> S["Layer 2: Static analysis<br/>ruff + mypy + bandit"]
    S --> R["Layer 3: Runtime state check<br/>security_logs event_type auth_blocked"]
    R --> Q["Layer 4: Transcript and code-quality rubric<br/>LLM judge + tool-call expectations"]
    T -->|"test fails"| F["Fail: correctness oracle not met"]
    S -->|"nonzero exit"| F
    R -->|"missing event"| F
    Q -->|"quality or process violation"| F
    T -->|"all layers pass"| OK["Pass trial"]
```

*Figure 1: The four-layer grader stack for a coding agent. Each independent layer catches a failure class that a passing unit test alone cannot detect; a trial passes only when every layer succeeds.*

## 1. Why coding agents are the cleanest archetype

Software correctness is unusually objective: run the code, execute tests, and get a binary verdict two engineers would agree on. That makes coding agents the natural first archetype for deterministic graders, and code benchmarks such as HumanEval established executable test suites as a standard evaluation protocol [1][3]. But passing tests is necessary, not sufficient — an agent can fix a narrow test by deleting the authentication check entirely, over-engineer a simple fix, introduce a static-analysis failure, or land a lucky patch without running the tests [1]. Static analysis catches lint, typing, and security issues; runtime state checks confirm the data layer; tool-call checks confirm a reasonable process; a model-based rubric catches over-engineering. The canonical archetype comparison and benchmark details live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]].

> [!note] Formal definition — Layered grader stack
> For a coding task $t$, a trial produces a patch $\pi$, a transcript $\tau$, and a final sandbox state $s$. A layered grader is a tuple of predicates $G = (G_{\text{test}}, G_{\text{static}}, G_{\text{state}}, G_{\text{process}}, G_{\text{quality}})$ with trial outcome
>
> $$Y(\pi,\tau,s) = \mathbb{1}\!\left[\bigwedge_{k \in G} G_k(\pi,\tau,s) = 1\right],$$
>
> where each $G_k$ returns a binary or graded verdict.
>
> - $\pi$: the repository diff or generated artifact.
> - $\tau$: the recorded sequence of messages, tool calls, and tool results.
> - $s$: a snapshot of database rows, filesystem state, or security logs after execution.
> - $G_{\text{test}}$: fail-to-pass and pass-to-pass tests; $G_{\text{static}}$: lint, type, and security checks; $G_{\text{state}}$: an observed runtime side effect; $G_{\text{process}}$: essential tool calls; $G_{\text{quality}}$: a calibrated rubric.
> - $\wedge$ is logical AND, so a failure at any layer fails the trial; some suites additionally report per-layer scores for diagnosis.

**Bad:** string-matching the diff for `if not password`, passing any patch containing that substring even if it deletes authentication.

**Good:** run the real test oracle in an isolated container, layer `ruff`/`mypy`/`bandit`, verify the `auth_blocked` security log event, and require tool calls that read, edit, and test while leaving call ordering loose [1].

> [!warning] Technical rigor note
> Test-only grading is vulnerable to **test tampering and specification gaming**: an agent may edit the test file, delete or skip a failing test, stub a trusted dependency, or special-case the test input [1]. Protect graders by restoring test files and fixtures from a read-only source, hashing protected files, rejecting diffs outside allowed paths, and running held-out tests the agent never saw. Treat a green CI signal on an unprotected test file as weak evidence, not proof.

The warning above explains why tamper-resistant tests come first; the checkpoint below asks why independent layers still matter after the tests are protected.

> [!question]- Think first: The agent's patch passes both required tests. Why should the eval still run `bandit` and the `state_check`?
> **Solution:** Tests only assert the behaviors they were written for. `bandit` catches security regressions the tests never exercise, and `state_check` confirms the fix changed real runtime behavior rather than just silencing a test. Skipping either lets a passing-but-unsafe or no-op patch score as a success.

## 2. The multi-layer coding grader in practice

The `fix-auth-bypass` eval layers five grader types: `deterministic_tests` (required harness test files inside an isolated container), `llm_rubric` (code quality and minimality), `static_analysis` (`ruff`, `mypy`, `bandit`), `state_check` (a real `auth_blocked` security-log event), and `tool_calls` (essential tools, not a rigid order), plus tracked transcript and latency metrics [1].

*Table 1: Grader layers for a coding agent and the failure class each one catches.*

| Grader layer | What it verifies | Failure class caught | Typical implementation |
|---|---|---|---|
| Sandboxed deterministic tests | Fail-to-pass and pass-to-pass behavior | Wrong fix, crash, regression | Isolated container; read-only test files |
| Static analysis | Lint, typing, security patterns | Style/type regression, unsafe API use | `ruff`, `mypy`, `bandit` |
| Runtime state check | Real side effect occurred | No-op fix, silenced test | Query logs/DB/filesystem snapshot |
| Tool-call process check | Essential steps taken, order loose | Blind editing, skipped verification | Transcript assertions on tool names |
| Code-quality rubric | Minimality, readability, no over-engineering | Bloat, scope creep, fragile patch | Calibrated LLM judge with anchors |
| Cost and latency telemetry | Tokens, steps, wall-clock time | Wasteful loops, runaway cost | Per-trial metrics in run manifest |

```python
from dataclasses import dataclass

@dataclass
class Verdict:
    layer: str
    passed: bool
    reason: str = ""

def grade_coding_trial(trial, oracle) -> list[Verdict]:
    """Layered grading: every layer must pass for a trial to pass."""
    verdicts = [
        Verdict("tests", oracle.run_tests(trial.patch, readonly=True),
                "fail-to-pass and pass-to-pass must pass"),
        Verdict("static", oracle.run_static(trial.patch),
                "ruff + mypy + bandit must exit zero"),
        Verdict("state", oracle.has_event("security_logs", "auth_blocked"),
                "real runtime effect required"),
        Verdict("process", oracle.essential_tools_used(trial.transcript,
                required={"read_file", "edit_file", "run_tests"}),
                "order may be loose; essentials required"),
    ]
    quality = oracle.llm_rubric(trial.patch, anchors={
        "minimal": 1.0, "over_engineered": 0.2, "unsafe_shortcut": 0.0})
    verdicts.append(Verdict("quality", quality >= 0.7, f"score={quality:.2f}"))
    return verdicts

def trial_passed(verdicts: list[Verdict]) -> bool:
    return all(v.passed for v in verdicts)
```

## 3. Benchmarks and the spectrum of agency

Three benchmark families illustrate distinct evaluation lessons [1].

- **SWE-bench Verified** gives real GitHub issues from popular Python repositories; a solution passes only if fail-to-pass tests pass without breaking pass-to-pass tests [1][2]. Human-validated and approaching saturation (scores rose from ~40% to over 80% in a year), so headline numbers deserve care [1]. Agentless later showed that a simpler, non-agentic repair pipeline can rival elaborate software-engineering agents on the same benchmark, which is a reminder to measure the whole scaffold rather than assume agent complexity carries the gain [4].
- **Terminal-Bench** tests end-to-end systems-engineering tasks in a terminal. Audits found tasks that never named a file path the hidden tests assumed; every path or artifact a grader checks must be discoverable from the task description.
- **CORE-Bench** asks agents to reproduce scientific results and is a cautionary tale about brittle graders: a 42% score became 95% after fixing rigid output matching (`96.12` vs `96.124991…`), ambiguous specs, and nondeterministic tasks.

Define the agent's **agency level** before evaluating: single call, fixed chain, router, tool-calling loop, or autonomous multi-step agent. The failure depends on the intended contract — a high-agency assistant that keeps asking permission is failing, and a low-agency assistant that sends emails without confirmation is also failing. Treat read and write tools differently: a wrong `query_listings` shows bad data; a wrong `send_email` or `update_listing` is irreversible, so check authorization, confirmation behavior, argument bounds, and the actual state change. The ReAct loop of interleaved reasoning and acting is the canonical behavior these contracts describe [5].

*Table 2: Benchmark families and the evaluation lesson each contributes.*

| Benchmark | Task domain | Grading signal | Key strength | Main caution |
|---|---|---|---|---|
| SWE-bench Verified | Real GitHub Python issues | Fail-to-pass + pass-to-pass tests | Objective, human-validated oracle | Approaching saturation; scaffold-sensitive [2] |
| Terminal-Bench | Terminal systems engineering | Hidden end-to-end behavior checks | Realistic multi-step tasks | Every checked path must be discoverable |
| CORE-Bench | Scientific result reproduction | Output matching plus checks | Tests numerical reproducibility | Brittle matching and nondeterminism depress scores |
| BFCL | Function calling | Tiered call/abstention accuracy | Covers simple, parallel, multi-turn, irrelevance | Teams often skip abstention tiers |

> [!question]- Think first: A team announces 80% on SWE-bench Verified while their production backlog still shows toy-patch failures. Why should they not treat the benchmark number as proof of production readiness?
> **Solution:** SWE-bench Verified is a fixed public distribution of Python repository issues and is approaching saturation, so a headline score reflects that distribution and the scaffold used to run it. Production backlogs contain different repositories, languages, private dependencies, and write-access tools. Treat benchmark scores as one capability signal, then run a private task suite drawn from real production tickets with the exact shipping harness.

## 4. Tool-use, MCP, Code Mode, and the four stages

BFCL breaks function calling into simple, multiple, parallel, irrelevance/abstention, and multi-turn state tiers. The abstention tier is the one teams forget: if you only test should-call cases, you get an agent that calls a tool for everything. For MCP catalogs, grade schema selection accuracy, argument validation, error recovery, and trigger balance (undertriggering and overtriggering). For Code Mode, grade sandbox exit code, output verification, API call budget, and safety constraints (see [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]). Tool use itself is a learned capability that models can be trained or taught to perform [6][7].

Every tool call passes through four stages. Grading only the final answer blurs all four and makes root cause invisible.

```mermaid
flowchart LR
    S1["Stage 1: Tool selection"] --> S2["Stage 2: Argument generation"]
    S2 --> S3["Stage 3: Tool execution"]
    S3 --> S4["Stage 4: Output handling"]
    S4 -->|"another call needed"| S1
    S4 -->|"done"| R["Final response"]
```

*Figure 2: The four stages of a tool call. Error at any stage cascades forward, so stage-level grading isolates which component needs the fix.*

*Table 3: The four tool-call stages, their checks, and typical fixes.*

| Stage | Check | Typical fix |
|---|---|---|
| 1. Tool selection | Right tool or correct abstention | Rewrite tool names and descriptions |
| 2. Argument generation | Schema-valid and semantically correct arguments | Schema constraints, Pydantic validation, semantic validators |
| 3. Tool execution | Real result with no timeout, rate limit, or silent empty failure | Retries, fixtures, reference-data checks, error logging |
| 4. Output handling | Result interpreted, omissions avoided, errors recovered | Prompting and an LLM-as-judge consistency check |

Stage-level subagent metrics work in production too: Uber QueryGPT measures intent accuracy, table overlap, SQL execution success, and query similarity separately, so a drop points at the regressed subagent instead of blaming the whole pipeline [1].

> [!question]- Think first: A tool call passes schema validation and returns HTTP 200, yet the agent gives the wrong answer. What four stages do you inspect to locate the root cause?
> **Solution:** Check Stage 1 for whether the right tool was selected, Stage 2 for structurally valid and semantically correct arguments (a valid schema does not guarantee that the property ID exists or the date is sensible), Stage 3 for what the tool actually returned, including silent empty results, timeouts, and rate limits, and Stage 4 for whether the model interpreted and used the result accurately. The fix differs per stage: rewrite descriptions, tighten the schema, fix the tool or its logging, or improve output-handling prompts.

## 5. Transition failure heatmaps and complex inputs

Capture inputs, outputs, reasoning, tool names, arguments, and tool responses from the start. A **Transition Failure Heatmap** is a From-State → In-State first-failure matrix over multi-step traces: each row is the last cleanly completed state, each column is the state where the first failure occurred, and each cell counts traces that completed the row state cleanly and then failed on entering the column state [1].

> [!note] Formal definition — Transition failure heatmap
> Let a trace pass through states $q_1, q_2, \dots, q_T$. Define the first failure time $\kappa = \min\{i : \text{state } q_i \text{ fails}\}$. For states $i \ne j$, the matrix entry
>
> $$H_{ij} = \sum_{n=1}^{N} \mathbb{1}\!\left[\kappa_n = j \;\wedge\; q_{\kappa_n - 1, n} = i\right]$$
>
> counts traces whose last cleanly completed state was $i$ and whose first failure occurred on entering state $j$.
>
> - $N$: number of traces.
> - $q_i$: agent state such as request parsing, argument generation, tool execution, or output handling.
> - $H_{ij}$: the transition hotspot; column sums $\sum_i H_{ij}$ rank error-prone destination states.
> - Row sums $\sum_j H_{ij}$ measure how often a state's clean completion still leads to a downstream failure.

Using states `ParseReq`, `GenArgs`, `ExecTool`, and `HandleOut`, the worked matrix has its hotspot at `GenArgs → ExecTool = 12` (arguments that pass schema validation but fail execution, such as nonexistent property IDs). Column totals rank error-prone states (`ExecTool = 12`, `GenArgs = 8`, `HandleOut = 7`), but the From-State dimension matters: `GenArgs = 8` splits into 3 failures arriving from `ParseReq` and 5 from `HandleOut` — two different contexts with different fixes. Regenerate the heatmap as prompts and tools evolve; hotspots move and new states appear [1].

> [!warning] Technical rigor note
> The heatmap records the *first* failure in a trace, so it undercounts downstream states that also fail later. If one transition fails frequently and blocks later steps, its column saturates while downstream columns look artificially calm; read transcripts from the blocked states before concluding those stages are healthy. Also normalize when state frequencies differ: raw counts favor common paths, so compare conditional failure rates $H_{ij} / \sum_k H_{ik}$ alongside counts.

```python
from collections import Counter

STATES = ["ParseReq", "GenArgs", "ExecTool", "HandleOut"]

def transition_heatmap(traces: list[list[str]]) -> dict[tuple[str, str], int]:
    """Count first failures by (last clean state, failing state)."""
    h = Counter()
    for states in traces:
        for prev, cur in zip(states, states[1:]):
            if cur in FAILED_STATES:  # set of states where the trace broke
                h[(prev, cur)] += 1
                break
    return h

def column_totals(h): return {c: sum(v for (r, col), v in h.items() if col == c)
                              for c in STATES}
```

Complex input modalities follow the same isolation habit: separate parser errors from reasoning errors. Vision-language models fail at spatial reasoning, counting, OCR, and hallucinating objects; record the actual resolution received and test low-resolution inputs. Long documents suffer context dilution, sharpest in the middle (lost-in-the-middle; accuracy can drop >30 points at position 10 of 20) [8]; use constant-output needle tests and variable-size output chunking (2,000–4,000 tokens for extraction, 3–5 ideas per chunk). PDF agents often fail at extraction first — inspect the exact extracted text or page image the model saw before blaming reasoning. If OCR dropped the figure, a multi-column layout scrambled reading order, or a table was flattened incorrectly, the failure is extraction or parsing; if the extracted input clearly contains the figure and the model still omits it, the failure is reasoning or output handling.

> [!question]- Think first: The `GenArgs` column totals 8, but the matrix shows 3 failures coming from `ParseReq` and 5 from `HandleOut`. Why does that split matter more than the column total alone?
> **Solution:** The column total says `GenArgs` failed eight times, but the row source identifies the context leading into it. Failures after `ParseReq` suggest the request parsing supplied incomplete or wrong constraints, while failures after `HandleOut` suggest argument generation struggles to use prior tool output. The fixes differ, so the From-State dimension tells you which contexts to start with.

## 6. Worked scenario: the `fix-auth-bypass` coding eval

The task asks the agent to fix an authentication bypass triggered when the password field is empty or null. A bad grader string-matches the diff for `if not password`, passing any patch containing that substring even if it deletes auth. A good grader runs the real oracle in an isolated container, layers `ruff`/`mypy`/`bandit`, verifies the `auth_blocked` security log event, and requires the agent to read the auth files, edit, and run tests while leaving call ordering loose. For tool-use suites, pair every should-call case with a should-not-call case so trigger balance is measured.

```mermaid
flowchart TD
    F["Trial failed"] --> T{"Did tests fail?"}
    T -->|"yes"| TC["Inspect test output + diff<br/>check for test tampering"]
    T -->|"no"| S{"Did static analysis fail?"}
    S -->|"yes"| SA["Inspect ruff/mypy/bandit message"]
    S -->|"no"| R{"Did state check fail?"}
    R -->|"yes"| RS["Check tool logs for no-op or silenced test"]
    R -->|"no"| Q["Read transcript and rubric:<br/>over-engineering or process issue"]
```

*Figure 3: Triage order for a failing multi-layer coding eval. Checking the objective oracle first prevents spending rubric time on a patch that never satisfied correctness.*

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

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]].

### Question 1

A coding patch passes both required tests. Name two failure modes the tests alone would miss and the grader that would catch them.

> [!success]- Show solution
> **Answer:** Over-engineering or poor code quality (caught by an LLM code-quality rubric), and a security regression or lint/type violation (caught by `bandit`, `ruff`, or `mypy`). A no-op patch that only silences the test would be caught by a runtime state check.
>
> **Why:** Tests assert only the behaviors they were written for, so you need independent graders for quality, static correctness, and real runtime effect.

### Question 2

Design the essential grader set for a task that fixes a race condition in a payment service. What is your primary oracle, and what must you add?

> [!success]- Show solution
> **Answer:** Primary oracle: deterministic fail-to-pass tests that reproduce the race, plus pass-to-pass tests proving normal payments still work. Add a runtime state check that the payment was recorded exactly once, static analysis for lint and typing, and a rubric for minimality.
>
> **Why:** A race-condition fix is prone to "passing the test but duplicating charges," so the state check confirming exactly-once behavior is the layer tests may miss.

### Question 3

Why is a 0% pass rate across 100 trials on a single Terminal-Bench-style task suspicious, and what do you check first?

> [!success]- Show solution
> **Answer:** It usually indicates a broken task, ambiguous spec, or misconfigured grader rather than an incapable agent. Check that the task description specifies every path the grader inspects, verify a reference solution passes all graders, and read transcripts.
>
> **Why:** Terminal-Bench audits found tasks that assumed a hidden file path; when the spec is ambiguous, zero scores measure grading mistakes, not capability.

### Question 4

A tool call passes schema validation and runs without an error, yet the agent gives the wrong answer. Name the four tool-call stages and what you check at each stage to find the root cause.

> [!success]- Show solution
> **Answer:** Stage 1, tool selection: did the agent pick the right tool or correctly abstain? Stage 2, argument generation: are the arguments structurally valid through schema or Pydantic validation and semantically correct, with real property IDs, sensible dates, and no injection? Stage 3, tool execution: did the tool return a real result, or a silent empty result, timeout, or rate limit? Stage 4, output handling: did the model interpret the result accurately, avoid omissions, and recover from tool errors?
>
> **Why:** A final-answer-only eval cannot distinguish a wrong tool from bad arguments, an empty execution result, or a misread result, and each failing stage needs a different fix: rewrite descriptions, tighten the schema, fix the tool or its logging, or improve the output-handling prompt.

### Question 5

List the four Code Mode graders from the chapter, and explain why the API call budget exists.

> [!success]- Show solution
> **Answer:** Sandbox exit code, output verification, an API call budget, and safety constraints. The budget prevents the agent from brute-forcing the answer with unbounded external calls.
>
> **Why:** Code Mode shifts the work into a generated script, so you grade execution success, the artifact it produced, and the cost of getting there.

### Question 6

A Transition Failure Heatmap reports `GenArgs → ExecTool = 12`, and the `GenArgs` column totals 8, fed by 3 failures from `ParseReq` and 5 from `HandleOut`. How do you read the matrix, and what do you investigate first?

> [!success]- Show solution
> **Answer:** Rows are the From State (the last cleanly completed state) and columns are the In State (where the first failure occurred). `GenArgs → ExecTool = 12` is the hotspot: arguments passed schema validation but failed when the tool executed. The `GenArgs` column total of 8 hides two different entry contexts, 3 from `ParseReq` and 5 from `HandleOut`, so start by isolating those traces, inspecting the tool error and the preceding context, and avoid assuming the preceding state is the sole cause.
>
> **Why:** Column totals rank the most error-prone state, but tracking the From State adds the context that produced the failure and tells you where to begin. Regenerate the heatmap after fixes because hotspots move and new tools add states.

### Question 7

An agent scored 42% on CORE-Bench and later 95% after fixes. What were the grading defects, and what is the general lesson?

> [!success]- Show solution
> **Answer:** Rigid output matching that rejected `96.12` for `96.124991…`, ambiguous task specs, and stochastic tasks that were not exactly reproducible. The lesson is to check transcripts and fix graders before trusting a low score.
>
> **Why:** Bad graders can suppress strong agents; a fair eval accepts any valid representation of a correct answer.

### Question 8

You are building a tool-use regression suite for an agent with 12 tools, including a rare export tool. Why must you include should-not-call cases, and how do you verify a Code Mode agent did not brute-force the answer?

> [!success]- Show solution
> **Answer:** Include should-not-call and abstention cases to measure trigger balance; testing only should-call cases trains and rewards an agent that invokes tools unnecessarily. For Code Mode, record the API call count per trial against a hard budget, verify sandbox exit code and output, and enforce safety constraints so the agent cannot brute-force external lookups.
>
> **Why:** Tool-use quality is a two-sided decision (act when needed, abstain when not), and unbounded calls can turn a generated script into an expensive brute-force loop.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. Chapter 8 — coding and tool-use agents, multi-layer grading, BFCL, four tool-call stages, transition failure heatmaps.

[2] Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — introduces the real-repository issue benchmark with fail-to-pass and pass-to-pass test verification.

[3] Mark Chen, Jerry Tworek, Heewoo Jun et al. (2021). *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — HumanEval and executable functional correctness evaluation for code-generating models.

[4] Chunqiu Steven Xia, Yinlin Deng, Soren Dunn et al. (2024). *Agentless: Demystifying LLM-based Software Engineering Agents.* arXiv:2407.01489. https://arxiv.org/abs/2407.01489 — shows a simple non-agentic repair pipeline competing with complex software agents on repository benchmarks.

[5] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — combines reasoning traces with tool actions in an interleaved agent loop.

[6] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* arXiv:2302.04761. https://arxiv.org/abs/2302.04761 — shows language models learning when and how to call external tools.

[7] Shishir G. Patil, Tianjun Zhang, Xin Wang et al. (2023). *Gorilla: Large Language Model Connected with Massive APIs.* arXiv:2305.15334. https://arxiv.org/abs/2305.15334 — API-aware tool calling with retrieval and hallucination checks.

[8] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — documents U-shaped positional accuracy in long contexts.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents|02 — Conversational, research, and computer-use agents]]
