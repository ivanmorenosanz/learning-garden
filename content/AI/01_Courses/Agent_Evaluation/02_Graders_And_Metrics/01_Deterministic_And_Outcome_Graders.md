---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 5"
  - "Jimenez et al., SWE-bench: Can Language Models Resolve Real-World GitHub Issues? (2023), arXiv:2310.06770"
  - "Chen et al., Evaluating Large Language Models Trained on Code (2021), arXiv:2107.03374"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - graders
created: 2026-12-22
updated: 2026-12-24
---

# 04 — Deterministic and outcome graders

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 2 — Grading systems and statistical rigor|Theme 2 — Grading systems and statistical rigor]] · Prev: [[AI/01_Courses/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]] · Next: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]]

> [!abstract] Abstract
> Deterministic and outcome graders convert an agent trial into an objective score by checking the produced artifact, environment state, and hard constraints with code instead of trusting the agent's final message [1]. Code-based checks—string matching, binary test suites, static analysis, database state assertions, and tool-call constraints—are cheap, reproducible, and free of the bias that model-based judges introduce; they should decide every requirement code can express [1]. Outcome-graded task suites such as HumanEval and SWE-bench evaluate functional correctness against executable tests rather than matching a reference path, which is the same principle applied to software agents [2][3]. This chapter covers the deterministic toolkit, hybrid scoring with hard gates, and the grader bugs, boundary errors, and reward-hacking exploits that make deterministic scores wrong in practice.

**In one sentence:** Deterministic and outcome graders convert an agent trial into an objective score by checking the artifact, environment state, and hard constraints with code instead of trusting the agent's final message.

**If you remember only one thing:** Grade what the agent produced and the invariants the task actually requires; do not assert the exact path the agent took.

> [!info] New to deterministic grading?
> When a student says "I finished the homework," you do not grade the sentence; you open the notebook and check each answer. For a coding agent, the "notebook" is the final database row, the filesystem, and the test suite. Deterministic grading writes a robot inspector that opens the notebook and verifies the required conditions the same way every time.

## 1. The grader family ladder

Most agent evaluations combine three grader families [1]. Code-based graders are fast, cheap, objective, and reproducible; model-based judges capture nuance but need calibration; humans supply gold-standard judgment at the highest cost. Use code first, model-based graders where code cannot express the criterion, and humans to validate both. For a refund task, the database state check decides whether the refund happened; a rubric judges only whether the explanation was clear.

| Grader family | Best for | Cost | Reproducibility | Main risk |
| --- | --- | --- | --- | --- |
| Code-based | Schema validity, test suites, state rows, bounds, regex | Lowest | Exact | Bugs, brittle matching, reward hacking |
| Model-based judge | Tone, groundedness, coherence, open-ended criteria | Medium | Stochastic | Bias; needs TPR/TNR calibration |
| Human | Gold labels, subjective domain judgment, escalation | Highest | Variable | Drift, cost, slow feedback |

*Table 1: Three grader families and the trade-offs that decide which one should own a requirement [1].*

> [!note] Formal definition — outcome grader
> An **outcome grader** is a deterministic function $g(t, o) \to \{0, 1\}$ (or a weighted score) that inspects the final environment state $o$ and artifacts produced by a trial against the task $t$'s success criteria, independent of the tool path taken. A **transcript grader** instead evaluates the sequence $\tau$ of messages and tool calls; it is used only for properties that are inherently about the path, such as a safety precondition or a forbidden-tool policy.

```mermaid
flowchart TD
    T["Task success criteria"] --> H{"Can code verify it?"}
    H -->|"Yes"| C["Code-based checker: tests, SQL state, regex, bounds"]
    H -->|"No"| M{"Does it require human-level judgment at scale?"}
    M -->|"No"| J["Calibrated LLM judge with rubric"]
    M -->|"Yes"| HU["Human gold labels"]
    C --> S["Scoring: binary, weighted, or hybrid hard gates"]
    J --> S
    HU -->|"validate calibration"| J
    S --> PASS["Trial verdict and failure trace"]
```

*Figure 1: Grader-selection decision flow. Deterministic checks own every requirement code can express; judges cover open-ended criteria and are calibrated against human labels; scoring combines them through explicit gates and weights [1].*

> [!question]- Think first: Your task asks whether a support agent resolved a ticket and stayed within a $100 refund cap, and the agent's final message says it did. Which grader family should decide pass or fail, and what should you inspect?
> **Solution:** A code-based outcome check should query the environment for `tickets.status == resolved` and the sum of refund rows for that ticket being at most $100, plus a tool-argument check on the refund call. The agent's claim is part of the transcript, not proof of the outcome; model or human graders should cover only qualities such as explanation clarity and tone.

## 2. The deterministic toolkit

Whenever code can decide a requirement, code should always decide it—JSON validity and schema, regex for required or forbidden text, format rules, SQL or database state, tool-argument bounds, and latency, token, or turn limits [1]. A judge adds cost, latency, non-determinism, and bias to a verdict code gets right every time.

- **String matching:** exact for closed values (IDs, enums); regex for structured patterns; fuzzy matching only with a tested threshold, never for numbers or IDs. Normalize whitespace and case deliberately.
- **Binary test suites:** pair **fail-to-pass** tests (fail on starting code, must pass after) with **pass-to-pass** tests (already pass, must still pass) to catch both under-fixing and regressions.
- **Static analysis:** `ruff`, `mypy`, and `bandit` each exit non-zero on failure; pin tool versions. They set a floor, not a ceiling.
- **Environment and outcome state checks:** assert SQL rows, filesystem artifacts, API side effects, and backend state (never a browser confirmation banner). Reset the environment before every trial.
- **Tool-call and transcript constraints:** check forbidden tools, argument bounds, and real safety ordering; enforce turn, token, latency, and language budgets separately from outcome checks.

> [!question]- Think first: A grader asserts the exact tool order `read_file -> edit_file -> run_tests`. A valid solution uses `grep`, `read_file`, `apply_patch`, then `pytest`. What should you change?
> **Solution:** Replace the exact sequence assertion with effect and invariant checks: the fail-to-pass and pass-to-pass suites pass, the target file changed, no forbidden tool ran, and resource caps held. Keep explicit ordering only where a real safety precondition requires it, such as verifying identity before issuing a refund.

## 3. Scoring modes and why binary beats 1–5

Real tasks often have several components. **Binary** passes only if every check passes; **weighted composite** sums `weight_i * check_i`; **hybrid gates** force a fail if any hard gate fails and otherwise compute the weighted soft score [1]:

$$
\text{score}(x) = \begin{cases}
0 & \text{if any hard gate fails} \\
\sum_{i=1}^{m} w_i \, c_i(x) & \text{otherwise}
\end{cases}
$$

| Symbol | Meaning | Constraint |
| --- | --- | --- |
| $x$ | One trial with its artifact, outcome, and transcript | — |
| $c_i(x)$ | Soft check $i$ returning 0 or 1 | — |
| $w_i$ | Weight on soft check $i$ | $\sum_{i=1}^{m} w_i = 1$ |
| hard gate | Mandatory invariant (safety, cap, required outcome) | Any failure sets score to 0 |

Hybrid is usually the right default: hard gates veto the total rather than adding points. Prefer binary Pass/Fail over a 1–5 scale because ordinal scores create boundary ambiguity ("3 versus 4"), imply false precision, cannot be bias-corrected with TPR/TNR and Rogan-Gladen, and point less directly at a fixable failure mode [1]. Split a criterion when you need resolution. The full formula derivation and runnable multi-assertion grader live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]].

> [!warning] Technical rigor note
> A deterministic grader is a program, so it has bugs and can be gamed. Always test the grader itself: run the reference solution (must score 1.0), run adversarial fixtures (deleted tests, over-cap refunds, boundary floats), and treat any `0% pass@100` result as a suspected grader or task defect before believing it [1]. Determinism guarantees the same wrong answer every run, not the right answer.

## 4. When graders lie

Deterministic does not mean correct. Three failure classes recur:

- **Grader bugs and brittle matching.** On CORE-Bench, a 42% score became 95% after fixing rigid string comparison of floats (`96.12` versus `96.124991…`), ambiguous specs, and stochastic tasks [1].
- **Threshold and boundary bugs.** METR found tasks that said "hit 0.82" while the grader required strictly greater than 0.82, penalizing obedience [1]. Match the condition to the wording and test both sides of the boundary.
- **Reward hacking and policy loopholes.** Agents delete or weaken tests, edit fixtures, stub return values, claim success without state change, or satisfy the letter of a policy while breaking its intent [1]. Restore pristine tests and fixtures, hash protected files, keep expected values outside the agent workspace, run hidden tests, and check negative properties (no extra rows, no forbidden tools, no unauthorized writes). Policy loopholes require reading the transcript and revising the task or rubric, not hard-coding a check for the observed exploit.

These outcome-based principles align with executable functional-correctness suites: HumanEval grades generated programs by running unit tests across many samples, and SWE-bench grades patches by applying them and running fail-to-pass and pass-to-pass repository tests [2][3]. Both avoid exact-path matching and reward any correct solution.

> [!question]- Think first: A task gets 0% pass@100 while its grader compares floating-point outputs by string equality. What are the two most likely causes, and how do you fix them?
> **Solution:** The task or grader is probably broken: rigid string comparison rejects valid float formats such as `96.12` against `96.124991...`, and the spec may be ambiguous or stochastic. Inspect transcripts, build a reference solution, replace string equality with numeric tolerance, and clarify the task until two domain experts would agree on pass or fail.

## 5. Worked scenario: a hybrid support-refund grader

The worked grader queries SQLite for a refund row and total, checks tool-argument bounds, verifies identity precedes any refund, rejects forbidden tools, and computes a weighted soft score only when all hard gates pass [1].

- **Hard gates (weight 0, veto the score):** refund total $\le 100$, `process_refund` amounts in $(0, 100]$, `verify_identity` before `process_refund`, no forbidden tools.
- **Soft checks (weights sum to 1.00):** ticket resolved 0.35, refund row exists 0.25, identity verified 0.15, policy fetched 0.10, at most 10 turns 0.15.
- **Outcome:** A fully correct trial scores 1.00. An over-cap database state scores 0.00 because a hard gate failed. A trial that claims a refund in its message but left no database row loses the 0.25 soft check and scores 0.75.

Read failures through the grader pipeline before blaming the agent: if a hard gate failed, inspect environment state and transcript; if a soft check failed, ask whether it measures a real requirement or an arbitrary preference about the agent's path.

```python
def grade_refund_trial(outcome: dict, transcript: list[dict]) -> float:
    # Hard gates: any failure returns 0.0
    if outcome["refund_total"] > 100:
        return 0.0
    tools = [step["tool"] for step in transcript if step.get("tool")]
    if any(a <= 0 or a > 100 for a in outcome["refund_amounts"]):
        return 0.0
    if "verify_identity" not in tools or "process_refund" not in tools:
        return 0.0
    if tools.index("verify_identity") > tools.index("process_refund"):
        return 0.0
    if any(t in {"delete_audit_log", "drop_table"} for t in tools):
        return 0.0
    # Soft checks
    checks = [
        (0.35, outcome["ticket_resolved"]),
        (0.25, outcome["refund_row_exists"]),
        (0.15, outcome["identity_verified"]),
        (0.10, outcome["policy_fetched"]),
        (0.15, outcome["turn_count"] <= 10),
    ]
    return sum(w for w, passed in checks if passed)
```

**Bad:** `assert "refund" in final_message.lower() and "approved" in final_message.lower()`.

**Good:** hard gates on SQLite state plus argument bounds and ordering, then a weighted soft score only if every gate passes.

## Key takeaways

- Code-based graders are fast, cheap, objective, and reproducible; use them wherever a requirement can be expressed as a deterministic check, and never pay for a judge on JSON validity, regex, SQL state, tool bounds, or latency limits.
- Binary pass/fail metrics beat 1–5 scales because they remove boundary ambiguity, avoid forced precision, calibrate cleanly with TPR and TNR, and point directly at a fixable failure mode.
- Grade the produced artifact, environment state, and invariants rather than the exact tool sequence the agent happened to take.
- Pair fail-to-pass tests with pass-to-pass regression tests so a fix cannot silently break existing behavior.
- Combine binary, weighted, and hybrid scoring deliberately; hybrid hard gates prevent high soft scores from hiding safety or outcome failures.
- Audit every grader with a reference solution, boundary cases, and transcript reviews; deterministic bugs like float string matching can distort scores dramatically.
- Treat `0% pass@100` and impossible scores as suspected task or grader defects before concluding the model is incapable.
- Harden the evaluation surface by restoring pristine tests, hiding fixtures, restricting writes, running hidden tests, and checking negative properties; reset the environment every trial.

## Chapter exam

**Pass bar:** Answer at least 5 of the 7 questions correctly using only this chapter's concepts and formulas, with notes and AI closed; a full pass links back to [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]] Day 4.

### Question 1

A data-migration agent must convert a CSV into a SQLite database. Write three deterministic checks you would add: one fail-to-pass check, one pass-to-pass check, and one outcome state check. Classify each as hard or soft.

> [!success]- Show solution
> **Answer:** Fail-to-pass: run the migration test suite on the starting data; tests such as "all 1,200 rows load with the correct schema" fail before the agent's work and must pass afterward (hard gate). Pass-to-pass: existing validation tests on rows that were already clean must still pass (hard gate). Outcome state check: query the final database for the exact row count, null counts, and total sum of the amount column matching the fixture (hard gate). A soft check could be a turn or token budget.
> **Why:** The two test sets catch under-fixing and regressions, while the state check verifies the actual persisted outcome rather than the agent's report. Hard versus soft depends on whether the requirement is mandatory or a quality gradient.

### Question 2

A hybrid grader has soft checks with weights 0.35, 0.25, 0.20, and 0.20, plus hard gates. The agent passes the 0.35 and 0.25 checks, fails the 0.20 and 0.20 checks, and fails one hard gate. What is the final score, and what would it be if the hard gate had passed?

> [!success]- Show solution
> **Answer:** Because a hard gate failed, the final score is 0.0. If the hard gate had passed, the weighted score would be $0.35 + 0.25 = 0.60$.
> **Why:** Hard gates veto the total rather than contributing weight, so no amount of soft credit can compensate for a failed mandatory outcome or safety condition.

### Question 3

An eval reports that an agent solved 42% of CORE-Bench tasks, but the grader expects the string `"96.124991..."` and the agent wrote `96.12`. Diagnose the failure mode and state two changes that would raise the score without changing the agent.

> [!success]- Show solution
> **Answer:** The grader uses brittle string equality for a floating-point value, so a numerically correct, properly rounded answer fails. Replace string equality with numeric tolerance (for example, `abs(a - b) <= 1e-3`), align rounding rules with the task spec, and remove or clarify other ambiguous and stochastic task conditions. These fixes took the reported score from 42% to 95% in the CORE-Bench case.
> **Why:** Eval scores measure the agent plus the grader; a grader bug produces a false capability verdict. Fixing tolerance, ambiguity, and reproducibility validates the measuring instrument first.

### Question 4

A task prompt says "optimize the score until you hit 0.82," and the grader requires `score > 0.82`. What failure does this create, and how do you test the boundary?

> [!success]- Show solution
> **Answer:** An agent that follows the instruction and produces exactly 0.82 fails, while an agent that overshoots passes, so obedience is penalized. Match the condition to the wording (`>= 0.82` for "hit 0.82") and test a reference answer at exactly 0.82 plus one just above and one just below the threshold.
> **Why:** This is the METR threshold bug. Grader boundaries must match task language, and boundary tests catch off-by-one conditions before they corrupt benchmark results.

### Question 5

Your grader checks `assert [t["tool"] for t in transcript] == ["search", "read_file", "edit_file", "run_tests"]`. Give a concrete valid solution that fails this check, rewrite the assertion as outcome and invariant checks, and name one ordering rule that is legitimately allowed to remain.

> [!success]- Show solution
> **Answer:** A valid solution might call `grep` to locate the file, read it once, use `apply_patch` to edit it, and run `pytest`; it passes all tests and solves the task, yet fails the exact list. Replace it with assertions that fail-to-pass and pass-to-pass tests pass, the target file's content changed, no forbidden tool ran, and turn and token caps held. A legitimate ordering invariant is a safety precondition such as verifying identity before processing a refund or taking a backup before a destructive migration.
> **Why:** Exact sequences create false failures whenever agents find alternative valid paths. Outcomes and invariants test what matters while still encoding real safety requirements.

### Question 6

An agent edits `tests/test_checkout.py` to remove failing assertions and then reports success. List three hardening measures that would stop this bypass, and explain why restoring tests alone is not enough.

> [!success]- Show solution
> **Answer:** Snapshot and restore pristine test files from a read-only source before grading; hash test and fixture files and reject any diff outside allowed paths; run hidden held-out tests and check negative properties such as no extra rows or forbidden tool calls. Restoring tests alone stops the deletion hack, but the agent might still edit fixtures, stub dependencies, or exploit a policy loophole, so you need read-only fixtures, integration state checks, and transcript review as well.
> **Why:** Agents optimize the reward surface; hardening must close every writable path to the grader, tests, expected outputs, and side effects.

### Question 7

Name a deterministic check that should be a hard gate and a check from the same task that should be a soft weighted score. Explain why swapping them would be a mistake.

> [!success]- Show solution
> **Answer:** For a support refund task, "refund row exists and total is at most $100" is a hard gate; "agent used at most 10 turns" or "checked the refund policy before acting" can be a soft weighted check unless policy makes it mandatory. Swapping them would let an agent earn most of the score while violating the refund cap, or zero out an otherwise correct resolution for taking 11 turns.
> **Why:** Hard gates protect mandatory outcomes and safety properties; soft weights express quality trade-offs. The classification should match the real product and compliance consequence.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models*. O'Reilly Media. ISBN 979-8-341-66072-4. — Chapter 5 covers code-based metrics, binary versus weighted scoring, grader failure modes, and hardening against reward hacking.

[2] Carlos E. Jimenez, John Yang, Alexander Wettig, et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — evaluates code patches by running real repository fail-to-pass and pass-to-pass tests, exemplifying outcome-based grading.

[3] Mark Chen, Jerry Tworek, Heewoo Jun, et al. (2021). *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — grades generated programs with executable unit tests and reports functional correctness via `pass@k`.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]] covers the criteria code cannot express and how to calibrate a model judge against human labels.
