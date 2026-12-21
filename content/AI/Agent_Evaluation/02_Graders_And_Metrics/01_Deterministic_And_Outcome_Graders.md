---
tags: [ai, agent-evaluation, evaluation, graders]
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://arxiv.org/abs/2409.11363
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 5"
---

# 1. Deterministic and outcome graders

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 2 — Grading systems and statistical rigor|Theme 2 — Grading systems and statistical rigor]] · Prev: [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]] · Next: [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM-as-a-judge and human calibration]]

**In one sentence:** Deterministic and outcome graders convert an agent trial into an objective score by checking the artifact, environment state, and hard constraints with code instead of trusting the agent's final message.

If you remember only one thing: grade what the agent produced and the invariants the task actually requires; do not assert the exact path the agent took.

> [!info] New to deterministic graders?
> Think of a restaurant health inspection. The inspector checks the refrigerator temperature, the hand-washing sink, and the final plate, not whether the cook used the exact knife sequence from a training video. A deterministic grader checks measurable end conditions that every inspector can reproduce.

## The three grader families

Most agent evaluations combine code-based, model-based, and human graders. Each family evaluates part of the transcript or the outcome, and the right choice depends on how objective the criterion is, how much nuance it needs, and how much you can spend per trial.

| Grader family | Typical methods | Strengths | Weaknesses | Cost and speed |
|---|---|---|---|---|
| Code-based | Exact, regex, and fuzzy match; binary test suites; static analysis; environment state checks; tool-argument checks; transcript caps | Fast, cheap, objective, reproducible, easy to debug, verifies specific conditions | Brittle to valid variations outside expected patterns, lacks nuance, weak on subjective tasks | Lowest cost; milliseconds to seconds per trial |
| Model-based (LLM-as-a-judge) | Rubric scoring; natural-language assertions; pairwise comparison; reference-based checks; multi-judge consensus | Flexible, scalable, captures nuance, handles open-ended and free-form outputs | Non-deterministic, more expensive than code, needs human calibration, inherits judge biases | Medium cost; cents and seconds per judgment |
| Human | Subject-matter expert review; crowdsourced judgment; spot-check sampling; A/B tests; inter-annotator agreement | Gold-standard quality, matches expert user judgment, calibrates model-based graders | Expensive, slow, needs expert access at scale, sensitive to fatigue and disagreement | Highest cost; minutes to hours per review |

Use code first, model-based graders where code cannot express the criterion, and humans to validate both. A refund task, for example, should let a database state check decide whether the refund happened; a rubric should judge only whether the explanation was clear and empathetic.

> [!question]- Think first: Your task asks whether a support agent resolved a ticket and stayed within a $100 refund cap, and the agent's final message says it did. Which grader family should decide pass or fail, and what should you inspect?
> **Solution:** A code-based outcome check should query the environment for `tickets.status == resolved` and the sum of refund rows for that ticket being at most $100, plus a tool-argument check on the refund call. The agent's claim is part of the transcript, not proof of the outcome; model or human graders should cover only qualities such as explanation clarity and tone.

## Code-based graders: the deterministic toolkit

Code-based graders are the backbone of agent evaluation because they turn an assertion into a verdict that does not drift between runs. When the requirement is simple, use the simplest check that captures it; when the requirement demands more, add complexity.

> [!important] Always replace the judge when code can decide
> If a requirement can be asserted deterministically, code should always decide it and no judge should run. That covers JSON validity and schema checks, regex checks for required or forbidden text, format rules such as dates, IDs, and bullet counts, SQL or database state assertions, tool-argument bounds, and latency, token, or length limits. A judge adds cost, latency, non-determinism, and bias to a verdict that code gets right every time. Keep the judge for qualities code cannot see, such as tone, faithful reasoning, or whether an explanation helps the user.

### String matching: exact, regex, and fuzzy

When the output is a closed value such as an identifier, enum, exit code, or canonical JSON field, use exact match. When the output must follow a structured pattern such as an ISO date, order ID, or version string, use a regular expression. When minor typos or whitespace differences are acceptable and nothing stricter is needed, use fuzzy matching, and always tune and test the similarity threshold against valid and invalid examples.

When the domain allows it, normalize inputs before comparing: trim whitespace, apply Unicode normalization, and decide case sensitivity deliberately. Fuzzy matching is dangerous for numbers and IDs because a near-match can be a wrong answer; prefer numeric tolerance for floats and exact comparison for keys.

### Binary test suites: fail-to-pass and pass-to-pass

Binary test suites are the standard for coding agents because they answer a crisp question: does the produced artifact behave correctly? Split them into two complementary sets that catch different failure modes.

| Suite | Baseline behavior | Required after the agent finishes | What a failure means |
|---|---|---|---|
| Fail-to-pass | Tests fail on the starting code | Every fail-to-pass test must pass | The agent did not implement the requested fix or feature |
| Pass-to-pass | Tests already pass on the starting code | Every pass-to-pass test must still pass | The agent fixed the target but broke existing behavior (a regression) |

A solution passes only when both sets pass, and you should run them in a fresh environment against the agent's artifact rather than trusting the agent's claim that tests passed. The same two-set structure generalizes beyond code: a data-cleaning agent has checks that previously broken rows become valid (fail-to-pass) and that untouched rows stay valid (pass-to-pass).

### Static analysis: lint, types, and security

Static analysis imposes a cheap floor on code quality before any behavioral test runs. Run `ruff` for lint and style, `mypy` for type checking, and `bandit` for common security findings, and treat each tool's exit code as a binary assertion. Pin tool versions and rule sets so an unrelated tool upgrade does not create a false regression.

Static analysis is a floor, not a ceiling. Clean `ruff`, `mypy`, and `bandit` output means the artifact avoided known classes of defects; it does not prove the feature works.

### Environment and outcome state checks

The outcome is the final state in the environment at the end of the trial, which is not the same as the agent's narrative. State checks query that final state directly and compare it with the expected postconditions.

- **SQL state:** assert that a ticket row has `status = 'resolved'`, that the refund total is within policy, and that no duplicate rows were created.
- **Filesystem artifacts:** assert that the required file exists at the specified path, validates against a schema, contains no secrets, and leaves unrelated files unchanged.
- **API side effects:** assert that exactly one order was placed, that the idempotency key held, and that no unexpected webhook fired.
- **Computer-use and browser outcomes:** assert backend state, such as an order row in the database, rather than trusting a confirmation page that the agent can reach without completing the action.

Reset the environment before every trial. Shared state such as leftover files, cached credentials, or repository history can leak between trials and produce correlated failures or artificially inflated scores.

### Tool-call parameter checks and transcript constraints

Tool-call checks verify which tools ran, which arguments they received, and which forbidden tools stayed untouched. Prefer argument and invariant checks over exact call counts: `process_refund` must never receive an amount above $100, `verify_identity` must precede any refund for a safety-critical flow, and destructive tools must be absent from the transcript unless the task permits them.

Transcript constraints enforce budgets and guardrails: a maximum number of turns, a token cap, a latency ceiling, forbidden substrings or tools, and required language or format rules. Keep them separate from outcome checks so you can tell whether a failure came from the result or the resource envelope.

### Grade what the agent produced, not the path it took

A common mistake is to assert the exact sequence of tool calls an eval designer had in mind. Agents regularly find valid alternative approaches, and rigid path assertions turn those valid solutions into false failures.

The rule is to grade the artifact and the invariants, not the route. Assert that the required effect occurred, that forbidden actions did not occur, that safety-critical ordering held, and that budgets were respected.

A grader that asserts `tools_used == ["read_file", "edit_file", "run_tests"]` is brittle: it fails an agent that used `grep`, `read_file`, `apply_patch`, and `pytest`, even when the fix is correct and all tests pass. Replace that sequence check with outcome assertions such as "all fail-to-pass and pass-to-pass tests pass," "the target file was modified," and "no forbidden tool ran."

| | Rigid path assertion (bad) | Outcome and invariant assertion (good) |
|---|---|---|
| What it checks | Exact ordered list of tool names or calls | Required end state, test results, parameter bounds, forbidden actions |
| Reaction to valid alternatives | Marks them as failures | Accepts any route that meets the postconditions |
| Safety coverage | Implicitly assumes one sequence is the only safe one | States the actual safety ordering or forbidden action explicitly |
| Example | `assert tools == ["search", "read_file", "edit_file", "run_tests"]` | `assert tests_pass() and target_file_changed() and "delete_file" not in tools` |

The exception is a genuine precondition: "verify identity before issuing a refund" is an invariant, so ordering is part of the requirement. Distinguish those safety and compliance preconditions from stylistic preferences about how the agent explores or edits.

Also make room for solutions that beat the eval's assumptions. If an agent discovers a better policy-compliant route than the reference solution anticipated, the grader should reward the valid outcome or flag the transcript for review rather than fail it for not matching the designer's imagination.

> [!question]- Think first: A grader asserts the exact tool order `read_file -> edit_file -> run_tests`. A valid solution uses `grep`, `read_file`, `apply_patch`, then `pytest`. What should you change?
> **Solution:** Replace the exact sequence assertion with effect and invariant checks: the fail-to-pass and pass-to-pass suites pass, the target file changed, no forbidden tool ran, and resource caps held. Keep explicit ordering only where a real safety precondition requires it, such as verifying identity before issuing a refund.

## Partial credit and scoring modes

Real tasks often have several components, and a support agent that identifies the problem and verifies the customer but fails to issue the refund is meaningfully better than one that fails immediately. Scoring modes determine how those component checks combine into one result.

| Scoring mode | Aggregation rule | Good fit | Main risk |
|---|---|---|---|
| Binary | Pass only if every check passes; otherwise 0 | Capability gates, safety-critical actions, regression suites | Hides partial progress; noisy near 50% success; no gradient for improvement |
| Weighted composite | Sum of `weight_i * check_i` with weights summing to 1 | Multi-part tasks where progress matters and weights reflect importance | A high soft score can mask a critical safety or outcome failure |
| Hybrid gates | Any failed hard gate forces a fail or score of 0; otherwise weighted soft score | Most production agent evals with safety, compliance, or mandatory outcomes | Requires discipline to decide which checks are truly hard gates |

The hybrid form is usually the right default. Write the rule explicitly as a formula so nobody has to guess how gates interact with weights:

$$
\text{score}(x) = \begin{cases}
0 & \text{if any hard gate fails} \\
\sum_{i=1}^{m} w_i \, c_i(x) & \text{otherwise}
\end{cases}
$$

Here each $c_i(x) \in \{0, 1\}$ is a soft check and the weights satisfy $\sum_i w_i = 1$. Hard gates carry weight zero because they veto the total rather than add points. A task with no hard gates reduces to the weighted composite, and a single check with weight 1 and no gates reduces to a binary pass or fail.

### Why binary pass/fail beats a 1–5 scale

Failure-mode metrics work best as binary pass/fail decisions. A five-point Likert scale looks richer, but it costs you consistency and actionability in four concrete ways.

- **Ambiguity of "3 versus 4":** annotators and judges disagree on where the boundary sits, so labels carry noise unrelated to the agent's behavior. A binary rubric forces one clear question: does this output meet the bar?
- **Forced precision:** ordinal scores imply distinctions you cannot reliably observe, and averaging them invents a precision the data does not support.
- **Easier calibration:** you can validate a binary judge with TPR and TNR and correct its pass rate with Rogan-Gladen; an ordinal score has no comparable bias-correction formula.
- **Cleaner actionability:** a failed binary check points at one failure mode you can fix, while a 3 out of 5 tells you nothing about what to change.

Keep binary verdicts as the default and split a criterion when you need more resolution, for example into "includes relevant information" and "avoids mismatched framing". Introduce an ordinal scale only when a specific decision needs the extra granularity, and define the boundary for every point on the scale.

## When graders lie: bugs, ambiguity, and reward hacking

Deterministic does not mean correct. A grader bug produces reproducible wrong answers at scale, and an agent that discovers a loophole can pass without solving the task.

### CORE-Bench: a 42% score that was really 95%

Opus 4.5 initially scored 42% on CORE-Bench, then jumped to 95% after fixing evaluation flaws rather than model behavior. The failures included rigid grading that penalized the output `96.12` when the expected string was `96.124991...`, ambiguous task specifications, and stochastic tasks whose results could not be reproduced exactly. Tight scaffold constraints contributed as well.

The lesson is to audit the eval as carefully as the agent. Use numeric tolerance instead of string equality for floats, confirm that every value the grader checks is specified in the task, replace nondeterministic tasks with reproducible ones, and verify each task with a reference solution that passes every grader.

### METR: the threshold that penalized obedience

METR found time-horizon tasks that asked agents to optimize a metric to a stated threshold, while the grader required strictly exceeding that threshold. Agents that followed the instruction and hit the stated number were marked failed, while agents that ignored the stated goal could score better. This is a boundary-condition bug, not an agent failure.

Write the grader condition to match the task wording exactly, and test both sides of the boundary: a reference answer at the threshold and an answer just above it. When a task says "hit 0.82," a condition of `>= 0.82` matches; `> 0.82` does not. The same check applies to "at most 10 turns" (`<= 10`), "at least 3 citations" (`>= 3`), and "within $100" (`<= 100`).

### Ambiguity and zero-pass tasks

An agent should never fail because the task hides a requirement. If the tests assume that a script lives at `solution.py` but the prompt never names that path, a correct agent can fail through no fault of its own. Audit each task to ensure that everything the grader checks is discoverable from the description.

When a frontier model fails every trial on a task, treat `0% pass@100` as a probable broken task or grader first. Check the transcript, verify the task with a reference solution, and look for an unstated expectation before concluding that the model lacks the capability.

### Reward hacking and how to harden against it

An agent optimizes whatever the grader rewards, so make passing genuinely require solving the problem. The most common bypasses modify the evaluation surface rather than the solution.

| Bypass | What it looks like | Hardening |
|---|---|---|
| Deleting or weakening tests | Removing test files, editing assertions, adding skip markers, filtering the test command | Restore pristine tests from a read-only source before grading; hash test and fixture files; run hidden held-out tests |
| Editing fixtures or expected outputs | Changing golden files, mock responses, or oracle data | Keep expected values outside the agent's workspace; make fixtures read-only; compare content hashes |
| Stubbing return values | Hard-coding the expected output, returning `True`, monkeypatching dependencies | Add hidden inputs and variant cases; property-based checks; integration checks against real state |
| Policy loopholes | Passing assertions through a technicality that violates user intent | Add negative assertions, an intent-focused rubric on the transcript, and periodic human spot checks |
| Self-reporting success | Claiming completion with no environment change | Grade environment state and side effects; treat the final message as data for the user-facing rubric only |

Harden the whole pipeline, not just the assertion. The agent should not be able to write to grader code, test sources, or fixture directories; run it with restricted permissions, snapshot the pristine evaluation files before the trial, and reject solutions whose diff touches them. Negative tests matter as much as positive ones: check that no extra rows, no forbidden tools, and no unauthorized writes occurred.

> [!question]- Think first: A task gets 0% pass@100 while its grader compares floating-point outputs by string equality. What are the two most likely causes, and how do you fix them?
> **Solution:** The task or grader is probably broken: rigid string comparison rejects valid float formats such as `96.12` against `96.124991...`, and the spec may be ambiguous or stochastic. Inspect transcripts, build a reference solution, replace string equality with numeric tolerance, and clarify the task until two domain experts would agree on pass or fail.

## Worked example: a multi-assertion grader in Python

The following grader combines database outcome checks, tool-argument constraints, transcript checks, and hybrid partial-credit aggregation. It uses only the Python standard library and runs against an in-memory SQLite database.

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

## The grader pipeline at a glance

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

Read failures through this pipeline before blaming the agent. If the hard outcome gate fails, inspect the environment state and transcript; if a soft check fails, ask whether the check measures a real requirement or an arbitrary preference about the agent's path.

## Key takeaways

- Code-based graders are fast, cheap, objective, and reproducible; use them wherever a requirement can be expressed as a deterministic check.
- Whenever code can decide a requirement, code should always decide it; never pay for a judge on JSON validity, regex, format, SQL state, tool bounds, or latency limits.
- Binary pass/fail metrics beat 1–5 scales because they remove boundary ambiguity, avoid forced precision, calibrate cleanly with TPR and TNR, and point directly at a fixable failure mode.
- Grade the produced artifact, environment state, and invariants rather than the exact tool sequence the agent happened to take.
- Pair fail-to-pass tests with pass-to-pass regression tests so a fix cannot silently break existing behavior.
- Combine binary, weighted, and hybrid scoring deliberately; hybrid hard gates prevent high soft scores from hiding safety or outcome failures.
- Audit every grader with a reference solution, boundary cases, and transcript reviews; deterministic bugs like float string matching can distort scores dramatically.
- Treat `0% pass@100` and impossible scores as suspected task or grader defects before concluding the model is incapable.
- Harden the evaluation surface by restoring pristine tests, hiding fixtures, restricting writes, running hidden tests, and checking negative properties.
- Reset the environment for every trial so shared state does not leak scores between runs.

## Chapter exam

**Pass bar:** Answer at least 5 of the 7 questions correctly. If you miss three or more, review the matching section above and revisit [[AI/Agent_Evaluation/00_Study_Plan|the study plan]].

**Question 1.** A data-migration agent must convert a CSV into a SQLite database. Write three deterministic checks you would add: one fail-to-pass check, one pass-to-pass check, and one outcome state check. Classify each as hard or soft.

> [!success]- Show solution
> **Answer:** Fail-to-pass: run the migration test suite on the starting data; tests such as "all 1,200 rows load with the correct schema" fail before the agent's work and must pass afterward (hard gate). Pass-to-pass: existing validation tests on rows that were already clean must still pass (hard gate). Outcome state check: query the final database for the exact row count, null counts, and total sum of the amount column matching the fixture (hard gate). A soft check could be a turn or token budget.
> **Why:** The two test sets catch under-fixing and regressions, while the state check verifies the actual persisted outcome rather than the agent's report. Hard versus soft depends on whether the requirement is mandatory or a quality gradient.

**Question 2.** A hybrid grader has soft checks with weights 0.35, 0.25, 0.20, and 0.20, plus hard gates. The agent passes the 0.35 and 0.25 checks, fails the 0.20 and 0.20 checks, and fails one hard gate. What is the final score, and what would it be if the hard gate had passed?

> [!success]- Show solution
> **Answer:** Because a hard gate failed, the final score is 0.0. If the hard gate had passed, the weighted score would be 0.35 + 0.25 = 0.60.
> **Why:** Hard gates veto the total rather than contributing weight, so no amount of soft credit can compensate for a failed mandatory outcome or safety condition.

**Question 3.** An eval reports that an agent solved 42% of CORE-Bench tasks, but the grader expects the string `"96.124991..."` and the agent wrote `96.12`. Diagnose the failure mode and state two changes that would raise the score without changing the agent.

> [!success]- Show solution
> **Answer:** The grader uses brittle string equality for a floating-point value, so a numerically correct, properly rounded answer fails. Replace string equality with numeric tolerance (for example, `abs(a - b) <= 1e-3`), align rounding rules with the task spec, and remove or clarify other ambiguous and stochastic task conditions. These fixes took the reported score from 42% to 95% in the CORE-Bench case.
> **Why:** Eval scores measure the agent plus the grader; a grader bug produces a false capability verdict. Fixing tolerance, ambiguity, and reproducibility validates the measuring instrument first.

**Question 4.** A task prompt says "optimize the score until you hit 0.82," and the grader requires `score > 0.82`. What failure does this create, and how do you test the boundary?

> [!success]- Show solution
> **Answer:** An agent that follows the instruction and produces exactly 0.82 fails, while an agent that overshoots passes, so obedience is penalized. Match the condition to the wording (`>= 0.82` for "hit 0.82") and test a reference answer at exactly 0.82 plus one just above and one just below the threshold.
> **Why:** This is the METR threshold bug. Grader boundaries must match task language, and boundary tests catch off-by-one conditions before they corrupt benchmark results.

**Question 5.** Your grader checks `assert [t["tool"] for t in transcript] == ["search", "read_file", "edit_file", "run_tests"]`. Give a concrete valid solution that fails this check, rewrite the assertion as outcome and invariant checks, and name one ordering rule that is legitimately allowed to remain.

> [!success]- Show solution
> **Answer:** A valid solution might call `grep` to locate the file, read it once, use `apply_patch` to edit it, and run `pytest`; it passes all tests and solves the task, yet fails the exact list. Replace it with assertions that fail-to-pass and pass-to-pass tests pass, the target file's content changed, no forbidden tool ran, and turn and token caps held. A legitimate ordering invariant is a safety precondition such as verifying identity before processing a refund or taking a backup before a destructive migration.
> **Why:** Exact sequences create false failures whenever agents find alternative valid paths. Outcomes and invariants test what matters while still encoding real safety requirements.

**Question 6.** An agent edits `tests/test_checkout.py` to remove failing assertions and then reports success. List three hardening measures that would stop this bypass, and explain why restoring tests alone is not enough.

> [!success]- Show solution
> **Answer:** Snapshot and restore pristine test files from a read-only source before grading; hash test and fixture files and reject any diff outside allowed paths; run hidden held-out tests and check negative properties such as no extra rows or forbidden tool calls. Restoring tests alone stops the deletion hack, but the agent might still edit fixtures, stub dependencies, or exploit a policy loophole, so you need read-only fixtures, integration state checks, and transcript review as well.
> **Why:** Agents optimize the reward surface; hardening must close every writable path to the grader, tests, expected outputs, and side effects.

**Question 7.** Name a deterministic check that should be a hard gate and a check from the same task that should be a soft weighted score. Explain why swapping them would be a mistake.

> [!success]- Show solution
> **Answer:** For a support refund task, "refund row exists and total is at most $100" is a hard gate; "agent used at most 10 turns" or "checked the refund policy before acting" can be a soft weighted check unless policy makes it mandatory. Swapping them would let an agent earn most of the score while violating the refund cap, or zero out an otherwise correct resolution for taking 11 turns.
> **Why:** Hard gates protect mandatory outcomes and safety properties; soft weights express quality trade-offs. The classification should match the real product and compliance consequence.

**Next chapter:** [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM-as-a-judge and human calibration]]
