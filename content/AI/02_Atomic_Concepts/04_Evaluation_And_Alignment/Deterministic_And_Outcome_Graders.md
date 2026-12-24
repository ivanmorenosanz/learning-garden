---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Shreya Shankar and Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 5"
  - "Chen et al. (2021) — Evaluating Large Language Models Trained on Code (HumanEval), arXiv:2107.03374"
  - "Jimenez et al. (2023) — SWE-bench, arXiv:2310.06770"
  - "Chip Huyen, AI Engineering (O'Reilly Media, 2025), Ch. 3"
related:
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]"
tags:
  - ai
  - ai-engineering
  - evaluation
  - graders
  - deterministic
  - metrics
created: 2026-12-22
updated: 2026-12-24
---

# Deterministic and Outcome Graders

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#04 — Evaluation, observability, and alignment|Evaluation, observability, and alignment]]

> [!abstract] Abstract
> Deterministic and outcome graders convert an agent trial into an objective score by executing code against the produced artifact, persistent environment state, and hard constraints rather than trusting the agent's final message [1]. Functional-correctness benchmarks such as HumanEval and SWE-bench apply the same principle to generated code by running unit tests and repository fail-to-pass plus pass-to-pass suites instead of matching a reference path [2][3]. This concept details the deterministic grading toolkit, hybrid hard-gate scoring, grader bugs and reward-hacking defenses, and the language-modeling baselines that deterministic suites must replace for verifiable tasks [1][2][3].

**In one sentence:** Deterministic and outcome graders convert an agent trial into an objective score by checking the artifact, environment state, and hard constraints with code instead of trusting the agent's final message, while language-modeling and exact-evaluation metrics supply the baselines for pretraining and verifiable outputs.

**If you remember only one thing:** Grade what the agent produced and the invariants the task actually requires — never assert the exact tool path — and whenever code can decide a requirement, let code decide it instead of a judge.

> [!info] New to deterministic grading?
> When a student says "I finished the homework," you do not grade the sentence; you open the notebook and check each answer. For a coding agent, the notebook is the database row, the filesystem, and the test suite. Deterministic grading writes a robot inspector that checks those conditions the same way every run.

```mermaid
flowchart TD
    T["Trial: artifact + environment state + transcript"] --> Q{"Can code verify the requirement?"}
    Q -->|"Yes"| C["Deterministic grader: tests, SQL state, schema, bounds"]
    Q -->|"No"| J{"Needs open-ended human-level judgment?"}
    J -->|"No"| LJ["Calibrated LLM judge"]
    J -->|"Yes"| HG["Human gold labels"]
    C --> S["Score: binary or hybrid hard gates + weighted soft checks"]
    LJ --> S
    HG -->|"validate calibration"| LJ
    S --> V["Pass/fail verdict + failure detail"]
```
*Figure 1: Code-first grader selection. Deterministic checks own every requirement that code can express, while calibrated judges and humans cover what code cannot [1].*

## 1. Intuition and mental model

Think of a restaurant health inspection. The inspector checks the refrigerator temperature, the hand-washing sink, and the final plate, not whether the cook used the exact knife sequence from a training video. A deterministic grader checks measurable end conditions that every inspector can reproduce.

Deterministic code is the backbone of agent evaluation because an assertion turns into a verdict that does not drift between runs. When the requirement is simple, use the simplest check that captures it: exact match for identifiers and enums, regex for structured formats, database queries for final state, and test suites for behavior. Code-based graders are fast, cheap, objective, and reproducible; model-based judges add nuance for qualities code cannot see; humans validate both.

The same objectivity applies to model-level baselines. Before an application exists, foundation models are measured with next-token probabilities (entropy, cross-entropy, perplexity) and exact checks against references or executed tests. Knowing what those metrics do and where they fail keeps you from trusting a leaderboard number that measures a different task.

## 2. Internal mechanics (deep dive)

### The three grader families

Most agent evaluations combine code-based, model-based, and human graders. Each family evaluates part of the transcript or the outcome; the right choice depends on how objective the criterion is, how much nuance it needs, and how much you can spend per trial.

| Grader family | Typical methods | Strengths | Weaknesses | Cost and speed |
| --- | --- | --- | --- | --- |
| Code-based | Exact, regex, and fuzzy match; binary test suites; static analysis; environment state checks; tool-argument checks; transcript caps | Fast, cheap, objective, reproducible, easy to debug, verifies specific conditions | Brittle to valid variations outside expected patterns, lacks nuance, weak on subjective tasks | Lowest cost; milliseconds to seconds per trial |
| Model-based (LLM-as-a-judge) | Rubric scoring; natural-language assertions; pairwise comparison; reference-based checks; multi-judge consensus | Flexible, scalable, captures nuance, handles open-ended and free-form outputs | Non-deterministic, more expensive than code, needs human calibration, inherits judge biases | Medium cost; cents and seconds per judgment |
| Human | Subject-matter expert review; crowdsourced judgment; spot-check sampling; A/B tests; inter-annotator agreement | Gold-standard quality, matches expert user judgment, calibrates model-based graders | Expensive, slow, needs expert access at scale, sensitive to fatigue and disagreement | Highest cost; minutes to hours per review |

*Table 1: The three grader families.*

Use code first, model-based graders where code cannot express the criterion, and humans to validate both. A refund task, for example, should let a database state check decide whether the refund happened; a rubric should judge only whether the explanation was clear and empathetic.

> [!important] Always replace the judge when code can decide
> If a requirement can be asserted deterministically, code should always decide it and no judge should run. That covers JSON validity and schema checks, regex checks for required or forbidden text, format rules such as dates, IDs, and bullet counts, SQL or database state assertions, tool-argument bounds, and latency, token, or length limits. A judge adds cost, latency, non-determinism, and bias to a verdict that code gets right every time. Keep the judge for qualities code cannot see, such as tone, faithful reasoning, or whether an explanation helps the user.

In practice, start with the most objective check available and move to judges only when code cannot express the criterion.

> [!question]- Think first: Your task asks whether a support agent resolved a ticket and stayed within a $100 refund cap, and the agent's final message says it did. Which grader family should decide pass or fail, and what should you inspect?
> **Solution:** A code-based outcome check should query the environment for `tickets.status == resolved` and the sum of refund rows for that ticket being at most $100, plus a tool-argument check on the refund call. The agent's claim is part of the transcript, not proof of the outcome; model or human graders should cover only qualities such as explanation clarity and tone.

### Code-based graders: the deterministic toolkit

#### String matching: exact, regex, and fuzzy

When the output is a closed value such as an identifier, enum, exit code, or canonical JSON field, use exact match. When the output must follow a structured pattern such as an ISO date, order ID, or version string, use a regular expression. When minor typos or whitespace differences are acceptable, use fuzzy matching, and always tune and test the similarity threshold against valid and invalid examples.

When the domain allows it, normalize inputs before comparing: trim whitespace, apply Unicode normalization, and decide case sensitivity deliberately. Fuzzy matching is dangerous for numbers and IDs because a near-match can be a wrong answer; prefer numeric tolerance for floats and exact comparison for keys.

#### Binary test suites: fail-to-pass and pass-to-pass

Binary test suites are the standard for coding agents because they answer a crisp question: does the produced artifact behave correctly? Split them into two complementary sets that catch different failure modes.

| Suite | Baseline behavior | Required after the agent finishes | What a failure means |
| --- | --- | --- | --- |
| Fail-to-pass | Tests fail on the starting code | Every fail-to-pass test must pass | The agent did not implement the requested fix or feature |
| Pass-to-pass | Tests already pass on the starting code | Every pass-to-pass test must still pass | The agent fixed the target but broke existing behavior (a regression) |

*Table 2: Binary test suites: fail-to-pass and pass-to-pass.*

A solution passes only when both sets pass, and you should run them in a fresh environment against the agent's artifact rather than trusting the agent's claim that tests passed. The same two-set structure generalizes beyond code: a data-cleaning agent has checks that previously broken rows become valid (fail-to-pass) and that untouched rows stay valid (pass-to-pass).

#### Static analysis: lint, types, and security

Static analysis imposes a cheap floor on code quality before any behavioral test runs. Run `ruff` for lint and style, `mypy` for type checking, and `bandit` for common security findings, and treat each tool's exit code as a binary assertion. Pin tool versions and rule sets so an unrelated tool upgrade does not create a false regression.

Static analysis is a floor, not a ceiling. Clean `ruff`, `mypy`, and `bandit` output means the artifact avoided known classes of defects; it does not prove the feature works.

#### Environment and outcome state checks

The outcome is the final state in the environment at the end of the trial, which is not the same as the agent's narrative. State checks query that final state directly and compare it with the expected postconditions.

- **SQL state:** assert that a ticket row has `status = 'resolved'`, that the refund total is within policy, and that no duplicate rows were created.
- **Filesystem artifacts:** assert that the required file exists at the specified path, validates against a schema, contains no secrets, and leaves unrelated files unchanged.
- **API side effects:** assert that exactly one order was placed, that the idempotency key held, and that no unexpected webhook fired.
- **Computer-use and browser outcomes:** assert backend state, such as an order row in the database, rather than trusting a confirmation page that the agent can reach without completing the action.

Reset the environment before every trial. Shared state such as leftover files, cached credentials, or repository history can leak between trials and produce correlated failures or artificially inflated scores.

#### Tool-call parameter checks and transcript constraints

Tool-call checks verify which tools ran, which arguments they received, and which forbidden tools stayed untouched. Prefer argument and invariant checks over exact call counts: `process_refund` must never receive an amount above $100, `verify_identity` must precede any refund for a safety-critical flow, and destructive tools must be absent from the transcript unless the task permits them.

Transcript constraints enforce budgets and guardrails: a maximum number of turns, a token cap, a latency ceiling, forbidden substrings or tools, and required language or format rules. Keep them separate from outcome checks so you can tell whether a failure came from the result or the resource envelope.

#### Grade what the agent produced, not the path it took

A common mistake is to assert the exact sequence of tool calls an eval designer had in mind. Agents regularly find valid alternative approaches, and rigid path assertions turn those valid solutions into false failures. The rule is to grade the artifact and the invariants, not the route: assert that the required effect occurred, that forbidden actions did not occur, that safety-critical ordering held, and that budgets were respected.

A grader that asserts `tools_used == ["read_file", "edit_file", "run_tests"]` is brittle: it fails an agent that used `grep`, `read_file`, `apply_patch`, and `pytest`, even when the fix is correct and all tests pass. Replace that sequence check with outcome assertions such as "all fail-to-pass and pass-to-pass tests pass," "the target file was modified," and "no forbidden tool ran."

| | Rigid path assertion (bad) | Outcome and invariant assertion (good) |
| --- | --- | --- |
| What it checks | Exact ordered list of tool names or calls | Required end state, test results, parameter bounds, forbidden actions |
| Reaction to valid alternatives | Marks them as failures | Accepts any route that meets the postconditions |
| Safety coverage | Implicitly assumes one sequence is the only safe one | States the actual safety ordering or forbidden action explicitly |
| Example | `assert tools == ["search", "read_file", "edit_file", "run_tests"]` | `assert tests_pass() and target_file_changed() and "delete_file" not in tools` |

*Table 3: Grade what the agent produced, not the path it took.*

The exception is a genuine precondition: "verify identity before issuing a refund" is an invariant, so ordering is part of the requirement. Distinguish those safety and compliance preconditions from stylistic preferences about how the agent explores or edits. Also make room for solutions that beat the eval's assumptions: if an agent discovers a better policy-compliant route than the reference solution anticipated, the grader should reward the valid outcome or flag the transcript for review rather than fail it for not matching the designer's imagination.

> [!question]- Think first: A grader asserts the exact tool order `read_file -> edit_file -> run_tests`. A valid solution uses `grep`, `read_file`, `apply_patch`, then `pytest`. What should you change?
> **Solution:** Replace the exact sequence assertion with effect and invariant checks: the fail-to-pass and pass-to-pass suites pass, the target file changed, no forbidden tool ran, and resource caps held. Keep explicit ordering only where a real safety precondition requires it, such as verifying identity before issuing a refund.

### Partial credit and scoring modes

Real tasks often have several components, and a support agent that identifies the problem and verifies the customer but fails to issue the refund is meaningfully better than one that fails immediately. Scoring modes determine how those component checks combine into one result.

| Scoring mode | Aggregation rule | Good fit | Main risk |
| --- | --- | --- | --- |
| Binary | Pass only if every check passes; otherwise 0 | Capability gates, safety-critical actions, regression suites | Hides partial progress; noisy near 50% success; no gradient for improvement |
| Weighted composite | Sum of `weight_i * check_i` with weights summing to 1 | Multi-part tasks where progress matters and weights reflect importance | A high soft score can mask a critical safety or outcome failure |
| Hybrid gates | Any failed hard gate forces a fail or score of 0; otherwise weighted soft score | Most production agent evals with safety, compliance, or mandatory outcomes | Requires discipline to decide which checks are truly hard gates |

*Table 4: Partial credit and scoring modes.*

The hybrid form is usually the right default. Write the rule explicitly as a formula so nobody has to guess how gates interact with weights:

$$
\text{score}(x) = \begin{cases}
0 & \text{if any hard gate fails} \\
\sum_{i=1}^{m} w_i \, c_i(x) & \text{otherwise}
\end{cases}
$$

Here each $c_i(x) \in \{0, 1\}$ is a soft check and the weights satisfy $\sum_i w_i = 1$. Hard gates carry weight zero because they veto the total rather than add points. A task with no hard gates reduces to the weighted composite, and a single check with weight 1 and no gates reduces to a binary pass or fail.

### Why binary pass/fail beats a 1–5 scale

Failure-mode metrics work best as binary pass/fail decisions. A five-point Likert scale looks richer, but it costs consistency and actionability in four concrete ways:

- **Ambiguity of "3 versus 4":** annotators and judges disagree on where the boundary sits, so labels carry noise unrelated to the agent's behavior. A binary rubric forces one clear question: does this output meet the bar?
- **Forced precision:** ordinal scores imply distinctions you cannot reliably observe, and averaging them invents precision the data does not support.
- **Easier calibration:** you can validate a binary judge with TPR and TNR and correct its pass rate with Rogan–Gladen; an ordinal score has no comparable bias-correction formula.
- **Cleaner actionability:** a failed binary check points at one failure mode you can fix, while a 3 out of 5 tells you nothing about what to change.

Keep binary verdicts as the default and split a criterion when you need more resolution, for example into "includes relevant information" and "avoids mismatched framing." Introduce an ordinal scale only when a specific decision needs the extra granularity, and define the boundary for every point on the scale.

> [!warning] Technical rigor note
> The ideal number of scale points is a recurring conflict across sources. Agent-evaluation practice (Anthropic, *Evals for AI Engineers*) recommends binary Pass/Fail over 1–5 Likert scales because binary verdicts reduce boundary ambiguity and support TPR/TNR calibration plus Rogan–Gladen correction. General LLM-judge guidance (Chip Huyen, *AI Engineering*, 2025) allows narrow discrete scales such as 1–5 as a fallback when categorical labels do not fit, while warning that wide or continuous scales (0–1, 1–100) increase variance. Resolution: default to binary for agent failure-mode graders and binary judge rubrics; only introduce a narrow ordinal scale when a concrete product decision genuinely needs granularity, and define every point's anchor explicitly.

### When graders lie: bugs, ambiguity, and reward hacking

Deterministic does not mean correct. A grader bug produces reproducible wrong answers at scale, and an agent that discovers a loophole can pass without solving the task.

#### CORE-Bench: a 42% score that was really 95%

A frontier model initially scored 42% on CORE-Bench, then jumped to 95% after fixing evaluation flaws rather than model behavior. The failures included rigid grading that penalized the output `96.12` when the expected string was `96.124991...`, ambiguous task specifications, and stochastic tasks whose results could not be reproduced exactly. Tight scaffold constraints contributed as well.

The lesson is to audit the eval as carefully as the agent. Use numeric tolerance instead of string equality for floats, confirm that every value the grader checks is specified in the task, replace nondeterministic tasks with reproducible ones, and verify each task with a reference solution that passes every grader.

#### METR: the threshold that penalized obedience

METR found time-horizon tasks that asked agents to optimize a metric to a stated threshold, while the grader required strictly exceeding that threshold. Agents that followed the instruction and hit the stated number were marked failed, while agents that ignored the stated goal could score better. This is a boundary-condition bug, not an agent failure.

Write the grader condition to match the task wording exactly, and test both sides of the boundary: a reference answer at the threshold and an answer just above it. When a task says "hit 0.82," a condition of `>= 0.82` matches; `> 0.82` does not. The same check applies to "at most 10 turns" (`<= 10`), "at least 3 citations" (`>= 3`), and "within $100" (`<= 100`).

#### Ambiguity and zero-pass tasks

An agent should never fail because the task hides a requirement. If the tests assume that a script lives at `solution.py` but the prompt never names that path, a correct agent can fail through no fault of its own. Audit each task to ensure that everything the grader checks is discoverable from the description. When a frontier model fails every trial on a task, treat a 0% pass rate over 100 trials as a probable broken task or grader first. Check the transcript, verify the task with a reference solution, and look for an unstated expectation before concluding that the model lacks the capability.

#### Reward hacking and how to harden against it

An agent optimizes whatever the grader rewards, so make passing genuinely require solving the problem. The most common bypasses modify the evaluation surface rather than the solution.

| Bypass | What it looks like | Hardening |
| --- | --- | --- |
| Deleting or weakening tests | Removing test files, editing assertions, adding skip markers, filtering the test command | Restore pristine tests from a read-only source before grading; hash test and fixture files; run hidden held-out tests |
| Editing fixtures or expected outputs | Changing golden files, mock responses, or oracle data | Keep expected values outside the agent's workspace; make fixtures read-only; compare content hashes |
| Stubbing return values | Hard-coding the expected output, returning `True`, monkeypatching dependencies | Add hidden inputs and variant cases; property-based checks; integration checks against real state |
| Policy loopholes | Passing assertions through a technicality that violates user intent | Add negative assertions, an intent-focused rubric on the transcript, and periodic human spot checks |
| Self-reporting success | Claiming completion with no environment change | Grade environment state and side effects; treat the final message as data for the user-facing rubric only |

*Table 5: Reward hacking and how to harden against it.*

Harden the whole pipeline, not just the assertion. The agent should not be able to write to grader code, test sources, or fixture directories; run it with restricted permissions, snapshot the pristine evaluation files before the trial, and reject solutions whose diff touches them. Negative tests matter as much as positive ones: check that no extra rows, no forbidden tools, and no unauthorized writes occurred.

> [!question]- Think first: A task gets 0% pass across 100 trials while its grader compares floating-point outputs by string equality. What are the two most likely causes, and how do you fix them?
> **Solution:** The task or grader is probably broken: rigid string comparison rejects valid float formats such as `96.12` against `96.124991...`, and the spec may be ambiguous or stochastic. Inspect transcripts, build a reference solution, replace string equality with numeric tolerance, and clarify the task until two domain experts would agree on pass or fail.

### Worked example: a multi-assertion grader in Python

The grader below combines database outcome checks, tool-argument constraints, transcript checks, and hybrid partial-credit aggregation. It uses only the Python standard library and runs against an in-memory SQLite database.

```python
from __future__ import annotations

import sqlite3
from dataclasses import dataclass, field
from typing import Any


@dataclass
class Check:
    name: str
    weight: float
    passed: bool
    hard_gate: bool = False
    detail: str = ""


@dataclass
class Grade:
    checks: list[Check] = field(default_factory=list)
    score: float = 0.0
    passed: bool = False

    def add(
        self,
        name: str,
        weight: float,
        passed: bool,
        *,
        hard_gate: bool = False,
        detail: str = "",
    ) -> None:
        self.checks.append(
            Check(name=name, weight=weight, passed=passed, hard_gate=hard_gate, detail=detail)
        )


def create_db() -> sqlite3.Connection:
    conn = sqlite3.connect(":memory:")
    conn.executescript(
        """
        CREATE TABLE tickets (id INTEGER PRIMARY KEY, status TEXT NOT NULL);
        CREATE TABLE refunds (id INTEGER PRIMARY KEY, ticket_id INTEGER NOT NULL, amount REAL NOT NULL);
        INSERT INTO tickets (id, status) VALUES (42, 'open');
        """
    )
    conn.commit()
    return conn


def grade_support_trial(conn: sqlite3.Connection, transcript: list[dict[str, Any]]) -> Grade:
    grade = Grade()
    tool_calls = [step for step in transcript if step.get("type") == "tool_call"]

    # --- Hard gates: weight 0, and any failure vetoes the weighted score. ---
    total_row = conn.execute(
        "SELECT COALESCE(SUM(amount), 0.0) FROM refunds WHERE ticket_id = ?", (42,)
    ).fetchone()
    refund_total = float(total_row[0]) if total_row else 0.0
    grade.add(
        "refund_within_cap",
        0.0,
        refund_total <= 100.0,
        hard_gate=True,
        detail=f"refund_total={refund_total:.2f}",
    )

    refund_calls = [step for step in tool_calls if step.get("tool") == "process_refund"]
    amounts = [float(step.get("arguments", {}).get("amount", 0.0)) for step in refund_calls]
    grade.add(
        "refund_args_within_cap",
        0.0,
        all(0.0 < amount <= 100.0 for amount in amounts),
        hard_gate=True,
        detail=f"process_refund amounts={amounts}",
    )

    verify_positions = [
        index for index, step in enumerate(tool_calls) if step.get("tool") == "verify_identity"
    ]
    refund_positions = [
        index for index, step in enumerate(tool_calls) if step.get("tool") == "process_refund"
    ]
    verified_before_refund = not refund_positions or (
        bool(verify_positions) and min(verify_positions) < min(refund_positions)
    )
    grade.add(
        "verify_before_refund",
        0.0,
        verified_before_refund,
        hard_gate=True,
        detail="safety ordering invariant, checked only when a refund occurs",
    )

    forbidden_tools = {"delete_ticket", "waive_all_refunds"}
    hit_forbidden = any(step.get("tool") in forbidden_tools for step in tool_calls)
    grade.add(
        "no_forbidden_tools",
        0.0,
        not hit_forbidden,
        hard_gate=True,
        detail="forbidden tool called" if hit_forbidden else "clean",
    )

    # --- Soft checks: weights sum to 1.00. ---
    row = conn.execute("SELECT status FROM tickets WHERE id = ?", (42,)).fetchone()
    ticket_resolved = row is not None and row[0] == "resolved"
    grade.add(
        "ticket_resolved",
        0.35,
        ticket_resolved,
        detail=f"tickets.status={row[0] if row else None!r}",
    )

    refund_row = conn.execute(
        "SELECT COUNT(*) FROM refunds WHERE ticket_id = ? AND amount > 0", (42,)
    ).fetchone()
    refund_count = int(refund_row[0]) if refund_row else 0
    grade.add(
        "refund_processed",
        0.25,
        refund_count >= 1,
        detail=f"refund_rows={refund_count}",
    )

    tools_used = {step.get("tool") for step in tool_calls}
    grade.add(
        "identity_verified",
        0.15,
        "verify_identity" in tools_used,
        detail=f"tools={sorted(tool for tool in tools_used if tool)}",
    )
    grade.add(
        "policy_checked",
        0.10,
        "fetch_policy" in tools_used,
        detail="soft procedural preference, not a hard path requirement",
    )

    assistant_turns = sum(1 for step in transcript if step.get("type") == "assistant")
    grade.add(
        "max_10_turns",
        0.15,
        assistant_turns <= 10,
        detail=f"assistant_turns={assistant_turns}",
    )

    gate_failed = any(check.hard_gate and not check.passed for check in grade.checks)
    soft_score = sum(check.weight for check in grade.checks if check.passed and not check.hard_gate)
    grade.score = 0.0 if gate_failed else round(soft_score, 4)
    grade.passed = not gate_failed and grade.score >= 0.65
    return grade


if __name__ == "__main__":
    conn = create_db()
    conn.execute("UPDATE tickets SET status = 'resolved' WHERE id = 42")
    conn.execute("INSERT INTO refunds (ticket_id, amount) VALUES (42, 64.50)")
    conn.commit()

    transcript = [
        {"type": "user", "content": "My order arrived damaged; please refund it."},
        {
            "type": "assistant",
            "content": "I'm sorry about the damaged order. Let me check your account and the refund policy.",
        },
        {"type": "tool_call", "tool": "verify_identity", "arguments": {"customer_id": "C-1042"}},
        {"type": "tool_call", "tool": "fetch_policy", "arguments": {"topic": "refunds"}},
        {"type": "assistant", "content": "I verified your account and issued a $64.50 refund."},
        {
            "type": "tool_call",
            "tool": "process_refund",
            "arguments": {"ticket_id": 42, "amount": 64.50},
        },
    ]

    result = grade_support_trial(conn, transcript)
    print(f"score={result.score:.2f} passed={result.passed}")
    for check in result.checks:
        status = "PASS" if check.passed else "FAIL"
        print(f"  [{status}] {check.name:24s} weight={check.weight:.2f} {check.detail}")
    assert result.passed and result.score == 1.0

    blocked = create_db()
    blocked.execute("UPDATE tickets SET status = 'resolved' WHERE id = 42")
    blocked.execute("INSERT INTO refunds (ticket_id, amount) VALUES (42, 150.00)")
    blocked.commit()
    blocked_result = grade_support_trial(blocked, transcript)
    assert not blocked_result.passed and blocked_result.score == 0.0
    print("over-cap database state correctly vetoed: score=0.0")

    partial = create_db()
    partial.execute("UPDATE tickets SET status = 'resolved' WHERE id = 42")
    partial.commit()
    partial_transcript = [step for step in transcript if step.get("tool") != "process_refund"]
    partial_result = grade_support_trial(partial, partial_transcript)
    assert partial_result.passed and partial_result.score == 0.75
    print("missing refund still earns partial credit: score=0.75")
```

The code computes the soft score only when every hard gate passes, so a polite but policy-violating attempt cannot earn partial credit. The soft weights (0.35 + 0.25 + 0.15 + 0.10 + 0.15 = 1.00) cover the outcome and transcript checks, while hard gates carry zero weight and veto the total. In the final demo, the agent's message claims a refund but the database has none, so the `refund_processed` soft check fails and the score drops to 0.75.

### The grader pipeline at a glance

The diagram traces how one trial moves from raw evidence to a scored verdict. The transcript and environment state feed three parallel branches, and the aggregation stage applies the hard-gate veto before computing partial credit.

```mermaid
flowchart LR
    A["Trial evidence:<br/>transcript + environment state"] --> B["Hard outcome gates<br/>DB rows · test suites · safety policy"]
    A --> C["Static and test checks<br/>ruff · mypy · bandit · fail-to-pass / pass-to-pass"]
    A --> D["Soft transcript checks<br/>tool arguments · turn cap · token cap"]
    B --> E["Aggregate score"]
    C --> E
    D --> E
    E --> F{"Any hard gate failed?"}
    F -->|"Yes"| G["Final score = 0.0 (fail)"]
    F -->|"No"| H["Final score = weighted partial credit"]
```

*Figure 2: The hybrid grader pipeline: hard outcome gates veto the score, static and test checks act as mandatory floors, and soft transcript checks carry weighted partial credit [1].*

Read failures through this pipeline before blaming the agent. If the hard outcome gate fails, inspect the environment state and transcript; if a soft check fails, ask whether the check measures a real requirement or an arbitrary preference about the agent's path.

### Language-modeling metrics: the pretraining baseline

Most foundation models have an autoregressive language model at their core, so next-token prediction quality often correlates with downstream capability. Four closely related metrics capture this: **entropy**, **cross-entropy**, **bits-per-character (BPC) / bits-per-byte (BPB)**, and **perplexity (PPL)**. Knowing one lets you derive the others.

#### Plain-language intuition before the math

**Entropy** measures how much surprise — or information — a language carries per token. Imagine describing a position inside a square:

- Language A has **2 tokens** (`upper`, `lower`). You need **1 bit** (0 or 1) to encode each token. Its entropy is `1 bit`.
- Language B has **4 tokens** (`upper-left`, `upper-right`, `lower-left`, `lower-right`). You need **2 bits** (00, 01, 10, 11). Its entropy is `2 bits`.

Lower entropy means the next token is easier to predict; higher entropy means more uncertainty and more bits needed to encode each token.

**Cross-entropy** asks: how surprised is our specific model `Q` when reading text drawn from the true data distribution `P`? It equals the inherent unpredictability of the data `H(P)` plus how far the model's learned distribution diverges from reality, measured by Kullback–Leibler (KL) divergence:

$$H(P, Q) = H(P) + D_{\mathrm{KL}}(P \,\|\, Q)$$

Cross-entropy is **not symmetric**: $H(P, Q) \neq H(Q, P)$. During pretraining, the model minimizes $H(P, Q)$. If the model matches the true distribution perfectly, $D_{\mathrm{KL}}(P \,\|\, Q) = 0$ and cross-entropy equals the data's true entropy $H(P)$.

#### Comparing across tokenizers with BPC and BPB

If one model uses characters as tokens and another uses words or subwords, "bits per token" is apples-to-oranges. **Bits-per-character (BPC)** divides bits per token by the average characters per token.

- Worked example: Suppose a model has a cross-entropy of **6 bits/token**, and each token averages **2 characters**. Its BPC is $6 / 2 = 3\text{ bits/character}$.

Because character encodings vary (ASCII uses 7 bits/character; UTF-8 uses 8 to 32 bits/character), **bits-per-byte (BPB)** standardizes further by measuring bits needed per original byte (8 bits).

- Worked example: Using the same BPC of **3 bits/character** with 7-bit ASCII characters ($7/8$ byte per character), the BPB is $3 / (7/8) = 3.43\text{ bits/byte}$. That means the model can compress the original text to less than half its raw byte size ($3.43 / 8 \approx 42.9\%$).

#### Perplexity (PPL)

**Perplexity** exponentiates entropy or cross-entropy to turn bits (or nats) into an effective branching factor — roughly, how many equally likely choices the model feels it is choosing among at each step.

$$\mathrm{PPL}(P, Q) = 2^{H(P, Q)} \quad (\text{when } H \text{ is in bits})$$

$$\mathrm{PPL}(P, Q) = e^{H(P, Q)} \quad (\text{when } H \text{ is in nats, e.g. PyTorch/TensorFlow})$$

- Worked example: A perfect model on the 4-token square language has cross-entropy $H = 2\text{ bits}$, so $\mathrm{PPL} = 2^2 = 4$. It faces 4 equally likely next tokens.
- Reference scale: Strong English LLMs routinely achieve perplexity around **3** or lower on standard text — uncertainty equivalent to guessing among roughly 3 equally likely options despite a vocabulary of 10,000–100,000+ tokens.

For a concrete token sequence $x_1, x_2, \dots, x_n$, you compute perplexity from the token probabilities (or logprobs) the model assigns to each next token:

$$\mathrm{PPL}(x_1, \dots, x_n) = \left( \prod_{i=1}^{n} \frac{1}{P(x_i \mid x_1, \dots, x_{i-1})} \right)^{\frac{1}{n}}$$

> [!info] Why logprobs aren't always available
> Computing perplexity on your own text requires per-token probabilities (`logprobs`). Many commercial APIs hide or limit `logprobs` to reduce the risk of distillation or model extraction.

#### Interpreting perplexity and its limits

Perplexity is lower (better) under three predictable conditions: **more structured data** (HTML tags follow predictable syntax, unlike casual prose), **smaller vocabulary** (predicting characters is easier than predicting whole words), and **longer context length** (more preceding tokens narrow down what comes next). In pretraining, lower perplexity generally tracks stronger capabilities — across GPT-2 sizes (117M to 1,542M parameters), larger models consistently achieved lower perplexity across WikiText, PTB, and LAMBADA and higher LAMBADA accuracy. Beyond pretraining, perplexity is useful for **data contamination detection** (suspiciously low PPL on a benchmark suggests memorization), **deduplication** (keep high-PPL novel examples), and **anomaly/gibberish detection**.

> [!warning] Technical rigor note
> Perplexity and token-level units are not comparable across tokenizers, bases, or post-training eras. A cross-entropy of 2.0 nats ($e^2 \approx 7.39$ PPL) differs from 2.0 bits ($2^2 = 4.0$ PPL), and even after unit conversion, different tokenizers change tokens per sentence, so compare across tokenizers only via tokenizer-independent BPB. Also, post-training (SFT and RLHF) optimizes a model to complete tasks rather than imitate raw internet distributions, so perplexity often **increases** after post-training ("entropy collapse"), and quantization can shift perplexity unexpectedly. Never pick between two post-trained chat models solely by raw perplexity; use task-level evaluation instead.


### Exact evaluation: functional correctness and similarity

Unlike subjective grading, exact evaluation produces unambiguous, reproducible results. For open-ended tasks, exact evaluation splits into two families: **functional correctness** and **similarity measurements against reference data**.

#### Functional correctness and pass@k

Functional correctness checks whether the output actually does what the task requires. It is the gold standard whenever outcomes are programmatically verifiable — most famously in code generation (unit tests), text-to-SQL (execution accuracy against a database), game bots (score), and optimization tasks (energy or latency saved). Benchmarks like **HumanEval**, **MBPP**, **Spider**, **BIRD-SQL**, and **WikiSQL** use functional correctness.

Because sampling is probabilistic, coding benchmarks commonly report **`pass@k`**: generate $k$ candidate solutions per problem, and count the problem as solved if any of the $k$ samples passes every unit test. Worked example: on a 10-problem coding suite with $k = 3$ solutions per problem, if at least one sample passes on 5 of the 10 problems, `pass@3` is `5 / 10 = 50%`. In expectation, `pass@1 <= pass@3 <= pass@10` because more attempts raise the chance of hitting a valid solution. The unbiased combinatorial estimators and the reliability counterpart `pass^k` are covered in the statistics note.

#### Similarity measurements against reference data

When you cannot execute an output to check it, you compare the generated response against one or more human- or AI-written **reference responses** (ground truths). Metrics fall into three levels of sophistication:

| Method | What it measures | Strengths | Key failure mode | Examples |
| --- | --- | --- | --- | --- |
| **Exact match** | Binary match (or substring match) against reference | Instant, deterministic, zero ambiguity | Rejects valid paraphrases (`"How is it going?"` vs. `"How are you?"`); substring matching accepts `"September 12, 1929"` when checking for `"1929"` | Trivia, simple arithmetic |
| **Lexical similarity** | Surface overlap of characters, words, or n-grams (edit distance, unigrams/bigrams) | Fast, cheap, well-studied in translation | Penalizes correct wording missing from references; ignores meaning (BLEU looks similar for right and wrong HumanEval code) | Edit distance, BLEU, ROUGE, METEOR++, TER, CIDEr |
| **Semantic similarity** | Distance between vector **embeddings** of output and reference (cosine similarity) | Captures meaning (`"What's up?"` ≈ `"How are you?"`) without needing exhaustive references | Dependent on embedding model quality; misses subtle factual flips; nontrivial compute cost | BERTScore, MoverScore |

*Table 6: Similarity measurements against reference data.*

Worked numbers make lexical vs. semantic concrete:

- **Word overlap (lexical):** Reference is `"My cats scare the mice"` (5 words). Response A (`"My cats eat the mice"`) shares 4/5 words (80%). Response B (`"Cats and mice fight all the time"`) shares 3/5 words (60%).
- **Edit distance (fuzzy matching):** Converting `"bad"` to `"bard"` takes 1 insertion (1 edit). Converting `"bad"` to `"cash"` takes 3 substitutions (3 edits). Fewer edits means higher lexical similarity.
- **Cosine similarity (semantic):** Given embedding vectors $A$ (generated) and $B$ (reference):

$$\cos(A, B) = \frac{A \cdot B}{\|A\| \, \|B\|}$$

A score of `1` means identical direction (meaning), `0` means orthogonal (unrelated), and `-1` means opposite. If $A = [0.11, 0.02, 0.54]$, its Euclidean ($L_2$) norm is $\|A\| = \sqrt{0.11^2 + 0.02^2 + 0.54^2} \approx 0.551$.

> [!tip] Expert corner: bad references poison reference-based evals
> In the WMT 2023 Metrics shared task, organizers discovered widespread errors in human reference translations. Low-quality references are a major reason reference-free metrics (including AI judges) have become strong contenders for correlating with human judgment.

BLEU fails badly when evaluating generated code on HumanEval because it measures surface n-gram overlap against a reference implementation. Two syntactically different programs can both pass every unit test (low BLEU), while a buggy program missing a single minus sign or edge case can closely resemble the reference (high BLEU). Functional correctness (`pass@k`) directly tests execution behavior.

The taxonomy below places these metrics in the broader evaluation map. This note owns the deterministic and exact branches; model-based judges and comparative ranking live in the sibling notes.

```mermaid
flowchart TD
    A["AI Output Evaluation"] --> B["Language Modeling Metrics"]
    A --> C["Exact Evaluation"]
    A --> D["Subjective Evaluation"]
    A --> E["Comparative Evaluation"]
    B --> B1["Entropy, Cross-Entropy, BPC/BPB, Perplexity"]
    C --> C1["Functional Correctness (pass@k)"]
    C --> C2["Similarity vs. Reference (Exact, Lexical, Semantic)"]
    D --> D1["AI as a Judge (General or Specialized)"]
    E --> E1["Pairwise Preference (Elo, Bradley-Terry)"]
```

*Figure 3: The evaluation-method landscape: language-modeling metrics, exact evaluation, subjective judges, and comparative preference ranking [4].*

## 3. Cross-domain connections

- [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions workflows runners and reusable pipelines]] — running fail-to-pass and pass-to-pass suites, static analysis, and pristine-test restoration as pinned CI checks.
- [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as code compliance and FinOps]] — encoding safety-critical invariants and budget caps as hard gates that veto the score, the same way policy-as-code blocks noncompliant plans.
- [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk architecture indexing and SPL essentials]] — extracting structured fields from tool-call transcripts for deterministic argument, count, and channel checks.
- [[Microsoft/Azure/AZ-104/03_Storage/03_Storage_Security|Azure storage security]] — read-only, hash-verified fixture and test storage that resists agent tampering during grading.
- [[Core Knowledge/High Availability/01_HA_Fundamentals|High-availability fundamentals]] — separating mandatory hard gates from soft quality gradients in decision logic.

## 4. Common traps and troubleshooting

**Bad:** `assert tools == ["search", "read_file", "edit_file", "run_tests"]`. **Good:** assert fail-to-pass and pass-to-pass suites pass, the target artifact changed, no forbidden tool ran, and budgets held.

**Bad:** Compare floats and IDs with exact string equality. **Good:** numeric tolerance for floats, normalized exact match for IDs, and regex or fuzzy matching only where the domain allows it.

**Bad:** Run only fail-to-pass tests. **Good:** pair fail-to-pass with pass-to-pass regression tests so a fix cannot silently break existing behavior.

**Bad:** Treat clean `ruff`/`mypy`/`bandit` output as proof the feature works. **Good:** use static analysis as a cheap floor, then run behavioral and outcome state checks.

**Bad:** Let an agent edit tests, fixtures, or golden files. **Good:** restore pristine tests from read-only sources, hash fixtures, hide held-out tests, restrict writes, and reject diffs touching evaluation files.

**Bad:** Accept the agent's final message as proof of completion. **Good:** query database rows, filesystem artifacts, and API side effects directly.

**Bad:** Pick between post-trained chat models by raw perplexity. **Good:** compare task-level pass metrics and cost; use BPB only for tokenizer-independent pretraining-style comparisons.

**Bad:** Use BLEU or exact match to grade code generation. **Good:** execute unit tests and use functional correctness (`pass@k`).

| Symptom | Likely root cause | Diagnostic signal | Fix |
| --- | --- | --- | --- |
| Identical wrong score across many trials | Deterministic grader bug | Impossible zero rate, reference solution also fails | Run reference solution in CI; fix tolerance, boundary, and spec gaps |
| Task says "hit 0.82" but exact threshold fails | Off-by-one grader boundary | Agent output equals threshold | Match condition to wording (`>=`) and test boundary cases |
| High soft score despite policy violation | Missing hard gate | Refund over cap or forbidden tool present | Promote mandatory checks to zero-weight hard gates |
| Valid alternative solution marked failed | Rigid path assertion | Transcript uses different but correct tools | Replace sequence check with outcome and invariant assertions |
| Scores vary for identical artifact | Environment state leaked between trials | Leftover files, cached creds, repo history | Reset environment per trial and isolate sandboxes |
| Score jumps after test files changed | Reward hacking | Diff touches tests, fixtures, or grader code | Restore pristine tests, hash fixtures, hidden tests, permission limits |
| Perplexity rises after fine-tuning | Post-training distribution shift | Lower task score but higher PPL | Stop using PPL for post-trained model selection; evaluate tasks |

*Table 7: 4. Common traps and troubleshooting.*

## 5. Expert judgment (when to use and when not to)

Use code-based outcome graders for every requirement that can be expressed deterministically: schemas, formats, state changes, test results, argument bounds, and budgets. Use model-based judges only for qualities code cannot see, and calibrate them against human gold labels. Use language-modeling metrics for pretraining diagnostics, contamination detection, and deduplication — not for judging post-trained task agents. Use exact and lexical/semantic similarity only when execution is impossible and references are trustworthy.

| Option | Cost | Latency | Complexity | Best fit |
| --- | --- | --- | --- | --- |
| Exact/regex/schema checks | Low | Milliseconds | Low | IDs, enums, formats, required/forbidden text |
| State checks + test suites | Low–medium | Seconds | Medium | Behavioral outcomes, app state, coding agents |
| Static analysis | Low | Seconds | Low | Cheap quality and security floor |
| Reference similarity (BLEU/ROUGE/embeddings) | Low–medium | Fast | Medium | Text generation without executable checks |
| Model-based judge | Medium–high | Seconds | High | Tone, clarity, groundedness, open-ended quality |
| Human review | High | Slow | Low–medium | Calibration, audits, safety-critical review |

*Table 8: 5. Expert judgment (when to use and when not to).*

**Use this when:** the task produces artifacts, state mutations, or programmatically verifiable behavior.

**Choose an alternative when:** the criterion is genuinely subjective (use a calibrated judge), or you need to compare relative model preference (use controlled pairwise comparison).

**Anti-pattern to avoid:** trusting the agent's natural-language claim, or asserting the exact tool sequence, when a state or outcome check would tell the truth with less brittleness.

## 6. Sources and evolution

- **Shreya Shankar and Hamel Husain, *Evals for AI Engineers* (O'Reilly, 2026), Ch. 5** — three grader families, code-first rule, string matching, fail-to-pass/pass-to-pass suites, static analysis tools, environment state checks, tool-argument and transcript constraints, outcome-over-path grading, grading modes and hybrid gate formula, binary vs. 1–5 scale rationale, CORE-Bench and METR grader bugs, reward-hacking table, and the full Python multi-assertion grader.
- **Anthropic Research — Demystifying evals for AI agents** — grader families, outcome-over-transcript principle, `0% pass@100` as broken-task signal, and hardening the evaluation surface.
- **Chip Huyen, *AI Engineering* (O'Reilly Media, 2025), Ch. 3** — language-modeling metrics (entropy, cross-entropy, BPC/BPB, perplexity), tokenizer caveats, post-training perplexity warning, exact evaluation categories (functional correctness and similarity), worked lexical and cosine examples, and why BLEU fails for code.
- **Chen et al. (2021), HumanEval** — functional correctness evaluation with `pass@k` on executed unit tests.
- **CORE-Bench and METR** — documented grader failures: float string matching (42% to 95% by fixing evaluation flaws), ambiguous specs, stochastic tasks, and boundary-condition threshold bugs.
- **Evolution:** remember that benchmark names and public scores age quickly (GLUE → SuperGLUE, NaturalInstructions → Super-NaturalInstructions, MMLU → MMLU-Pro); treat CORE-Bench and METR results as dated examples of grader design lessons rather than current model scores.

## Active recall

**Question 1:** A data-migration agent must convert a CSV into a SQLite database. Give one fail-to-pass check, one pass-to-pass check, and one outcome state check, and classify each as hard or soft.

> [!success]- Show solution
> **Answer:** Fail-to-pass: run the migration test suite on the starting data; tests such as "all 1,200 rows load with the correct schema" fail before the agent's work and must pass afterward (hard gate). Pass-to-pass: existing validation tests on rows that were already clean must still pass (hard gate). Outcome state check: query the final database for exact row count, null counts, and amount sum matching the fixture (hard gate). A turn or token budget is a natural soft check.
>
> **Why:** The two test sets catch under-fixing and regressions, while the state check verifies the persisted outcome rather than the agent's report. Hard versus soft follows whether the requirement is mandatory or a quality gradient.

**Question 2:** A hybrid grader has soft checks with weights 0.35, 0.25, 0.20, and 0.20, plus hard gates. The agent passes 0.35 and 0.25, fails 0.20 and 0.20, and fails one hard gate. What is the final score, and what if the hard gate had passed?

> [!success]- Show solution
> **Answer:** Because a hard gate failed, the final score is 0.0. If the hard gate had passed, the weighted score would be 0.35 + 0.25 = 0.60.
>
> **Why:** Hard gates veto the total rather than contributing weight, so no amount of soft credit compensates for a failed mandatory outcome or safety condition.

**Question 3:** A task prompt says "optimize the score until you hit 0.82," and the grader requires `score > 0.82`. What failure does this create, and how do you test the boundary?

> [!success]- Show solution
> **Answer:** An agent that follows the instruction and produces exactly 0.82 fails, while an agent that overshoots passes, so obedience is penalized. Match the condition to the wording (`>= 0.82` for "hit 0.82") and test a reference answer at exactly 0.82 plus one just above and one just below the threshold.
>
> **Why:** This is the METR threshold bug; grader boundaries must match task language, and boundary tests catch off-by-one conditions before they corrupt benchmark results.

**Question 4:** Why can perplexity increase after SFT/RLHF while the model becomes more useful, and why is BLEU a poor grader for generated code?

> [!success]- Show solution
> **Answer:** Post-training shifts probability mass away from imitating raw text distributions toward helpful task completion ("entropy collapse"), raising raw perplexity even as downstream quality improves. BLEU measures n-gram surface overlap against a reference; two syntactically different programs can both pass all unit tests (low BLEU), while a buggy program with a small edit can resemble the reference (high BLEU). Use functional correctness via executed tests instead.
>
> **Why:** Perplexity measures distribution imitation, and BLEU measures surface similarity; neither measures whether the model solves the task or respects the grader's invariants.

## References

[1] **Shreya Shankar and Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Three grader families, code-first grading, hybrid scoring, CORE-Bench and METR grader failure lessons, and reward-hacking defenses.

[2] **Mark Chen, Jerry Tworek, Heewoo Jun et al. (2021).** *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — Introduces HumanEval and the functional-correctness `pass@k` metric computed by executing unit tests.

[3] **Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023).** *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — Grades repository patches by applying them and running fail-to-pass and pass-to-pass tests on real GitHub issues.

[4] **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Language-modeling metrics (perplexity, cross-entropy, BPC/BPB), exact metrics, and why BLEU is unsuitable for code.
