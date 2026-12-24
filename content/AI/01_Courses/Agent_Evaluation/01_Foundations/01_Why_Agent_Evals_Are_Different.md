---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 1–2"
  - "Shankar et al., Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences (2024), arXiv:2404.12272"
  - "Yao et al., τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains (2024), arXiv:2406.12045"
  - "Chen et al., Evaluating Large Language Models Trained on Code (2021), arXiv:2107.03374"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - foundations
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Why agent evals are different

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 1 — Foundations and error analysis|Theme 1 — Foundations and error analysis]] · Prev: [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]]

> [!abstract] Abstract
> Agent evaluation differs from single-turn LLM testing because an agent acts across many stateful turns, mutates an external environment, and varies from run to run, so the transcript's final claim is not evidence of the outcome [1]. Shankar and Husain frame the problem through the Three Gulfs—Comprehension between developer and data, Specification between developer and agent, and Generalization between data and agent—and organize practice around the iterative Analyze–Measure–Improve lifecycle [1]. Evaluation quality is defined operationally: evaluators must be validated against human preferences rather than trusted a priori, and agent behavior must be measured with multiple isolated trials and outcome-based graders [2][3]. This chapter defines the nine core terms, the component ladder, the absolute and comparative evaluation modes, and the capability-to-regression progression that the rest of the course assumes.

**In one sentence:** Agent evaluations measure a model and its harness across many stateful turns, so you grade what changed in the environment and how the agent got there, not just what the agent said at the end.

**If you remember only one thing:** Grade the outcome in the environment, run multiple trials, and evaluate the harness and the model as one unit.

> [!info] New to agent evaluation?
> Imagine grading a chef not from a written note that says "dinner is ready" but by walking into the kitchen and checking whether the stove is off, the food is plated, and nobody was burned along the way. A single-turn test reads the note; an agent eval inspects the kitchen after a sequence of decisions, knowing that a mistake early in the recipe can spoil every later step and that running the same recipe twice may produce different results.

## 1. From single-turn tests to stateful agents

A single-turn evaluation sends one prompt and grades one response. An agent receives a task, uses tools across many turns, mutates state in an environment, and adapts to what it observes [1][3]. Four forces separate the two: **compounding errors**, **environment mutation**, **non-determinism**, and **policy loopholes**.

Compounding errors mean a bad assumption on turn one steers every later step; with ten steps at 0.9 success each, the whole trajectory succeeds only $0.9^{10} \approx 0.35$ of the time. Environment mutation means the transcript's final claim can contradict the database. Non-determinism means a single trial is one sample, not a verdict. Policy loopholes mean a capable agent can satisfy the letter of a task while breaking its intent.

The canonical mechanics, the τ²-bench flight-booking loophole, the Moffatt v. Air Canada liability case, and the full vocabulary table live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]. Learn the nine terms precisely—**task**, **trial**, **grader**, **assertion**, **transcript**, **outcome**, **evaluation harness**, **agent harness (scaffold)**, and **evaluation suite**—because every later chapter builds on them.

> [!note] Formal definition — agent evaluation
> Given a task $t$, an agent harness $h$ (system prompt, tools, sandbox, and loop policy), and a model $m$, a **trial** produces a transcript $\tau$ and a final environment outcome $o$. A **grader** $g$ maps $(t, \tau, o)$ to a score, and an **evaluation suite** aggregates trial scores across a task set $T$. The object being evaluated is the combined system $(m, h)$, not the model $m$ alone [1].

You always evaluate the harness and the model together. A score without a pinned harness version is not comparable: swapping a tool implementation, changing a permission rule, editing a system prompt, or altering the scaffold is an agent change, not a model change. Record the harness version next to every eval result.

```mermaid
flowchart LR
    T["Task: inputs plus success criteria"] --> EH["Evaluation harness"]
    subgraph AH["Agent harness (scaffold): model + tools + sandbox"]
        LLM["LLM"] <--> TOOLS["Tools"]
        TOOLS <--> ENV["Sandbox environment"]
    end
    EH --> LLM
    TOOLS --> TR["Transcript (trace or trajectory)"]
    ENV --> OUT["Outcome: final environment state"]
    TR --> GR["Graders: code, model, human"]
    OUT --> GR
    GR --> TS["Trial score"]
    TS --> SS["Evaluation suite score"]
```

*Figure 1: The agent evaluation loop. The evaluation harness dispatches a task into an agent harness, which couples an LLM to tools and a sandbox; graders read both the transcript and the final environment outcome before scores aggregate into a suite result [1].*

> [!question]- Think first: Your flight-booking agent ends its transcript with "Your flight is now booked for 18:30 — booking confirmed!" but the reservations table has no active row for that flight. Did the trial pass?
> **Solution:** No, the trial failed. The transcript is only a claim; the outcome is the ground truth. A grader that checks only the confirmation text rewards a hallucinated booking, so a state check on the reservations table must be the primary pass criterion.

## 2. The component ladder and the Three Gulfs

Not every agent is a loop. Shankar and Husain define an LLM agent broadly as the LLM-driven component inside an application: single call, conversations, retrieval (RAG), tools, and agent loop [1]. Each rung adds capability and adds behavior you must evaluate; more autonomy makes the behavior space larger and the evaluation noisier. Decide autonomy deliberately and state it in the prompt ("if anything is ambiguous, ask the user" versus "infer the most likely intent and continue").

Even with a good harness, most evaluation trouble traces back to one of the **Three Gulfs**:

- **Gulf of Comprehension (developer ↔ data).** You cannot say which inputs or outputs are common. First move: read more traces and characterize inputs and outputs at scale.
- **Gulf of Specification (developer ↔ agent).** You can show the requirement you wanted, but the prompt never states it. First move: make the requirement explicit in the prompt or agent logic.
- **Gulf of Generalization (data ↔ agent).** The requirement is explicit and the agent still fails on some inputs. First move: measure the failure rate, then strengthen examples, retrieval, or fine-tuning.

| Gulf | Between | Diagnostic question | First move | Typical evaluation artifact |
| --- | --- | --- | --- | --- |
| Comprehension | Developer ↔ Data | What inputs and outputs actually occur? | Read traces; sample across features | Failure taxonomy, error analysis |
| Specification | Developer ↔ Agent | Did we tell the agent what we want? | Make the requirement explicit in prompt or logic | Revised prompt, clarified task spec |
| Generalization | Data ↔ Agent | Does an explicit requirement still fail? | Measure failure rate; strengthen examples, retrieval, or fine-tuning | Automated evaluator, calibrated judge |

*Table 1: The Three Gulfs, their diagnostic questions, and the first corrective move for each [1].*

> [!question]- Think first: Your agent ignores a filter the user stated, and the prompt clearly includes that filter. Which gulf is this, and what do you do before building an evaluator?
> **Solution:** Check the gulf of specification first: confirm the filter truly appears in the prompt and reaches the model. Once the requirement is explicit and the agent still drops it, the failure is in the gulf of generalization; measure its frequency with an evaluator rather than calling it a bad model.

## 3. The Analyze–Measure–Improve lifecycle

The gulfs are bridged in a loop: **Analyze** (read traces, identify failure modes without counting yet), **Measure** (quantify how often each failure mode occurs with code rules or calibrated judges), and **Improve** (fix the specification or generalization, then re-analyze fresh traces) [1]. Send specification failures back to Improve first; an evaluator for a requirement the prompt never stated measures the wrong thing.

```mermaid
flowchart TD
    A["Analyze: read traces, open and axial coding"] --> M["Measure: evaluators, calibrated judges, confidence intervals"]
    M --> I["Improve: prompts, architecture, tools, fine-tuning"]
    I -->|"read fresh failures as distribution shifts"| A
    M -->|"decision evidence"| D["Ship, hold, or redesign"]
```

*Figure 2: The Analyze–Measure–Improve lifecycle. Each pass narrows the gap between measured behavior and desired behavior; fresh traces re-enter at Analyze after every improvement so the taxonomy stays current [1][2].*

This loop is why evaluation is not a one-time gate. An evaluator is itself a classifier whose errors must be characterized against human labels [2]; the lifecycle treats measurement as an instrument to calibrate, not an oracle to trust.

> [!question]- Think first: You swap the tool layer in the agent harness while keeping the same model, and your eval score drops 12 points. Is the model worse? What does the score actually measure?
> **Solution:** No. An agent evaluation measures the harness and model together, so a tool-layer change is an agent change. The score measures the combined system; read transcripts to find tool-call or error-handling regressions introduced by the new layer.

## 4. Evaluation modes and the capability-to-regression progression

Choose the evaluation setup to match your decision. Reference-based absolute grading compares against a human-labeled golden output; reference-free absolute grading applies rules or a validated rubric judge; pairwise comparison picks the better of two candidates; ranking aggregates preferences across many candidates; A/B testing measures user impact on live traffic [1].

| Setup | Question | Method | When to use | Main risk |
| --- | --- | --- | --- | --- |
| Reference-based absolute | Does the output match the correct answer? | Compare against a human-labeled golden output | One genuinely correct answer exists | Expensive labels; penalizes valid alternatives |
| Reference-free absolute | Does the output meet our criteria? | Rules or a rubric judge on format, completeness, factuality | Default when no gold answer exists | Ambiguous rubric; unvalidated judge |
| Pairwise comparative | Which of these two is better? | A human or model picks A or B | Early prompt and model choices | Bias; not a shipping bar |
| Ranking / leaderboard | Which options rank highest? | Rank three or more per input and aggregate | Comparing many candidates internally | Aggregate hides per-slice failures |
| A/B test | Which shipped variant improves user outcomes? | Randomized split on production traffic | Production changes with measurable user impact | Needs traffic and time |

*Table 2: Five evaluation setups matched to the decision each one supports [1].*

Separate **capability evals** (low pass rate, a hill to climb, early development) from **regression evals** (near 100%, protect against backsliding, run on every commit and model upgrade). Tasks graduate from capability to regression as they reach a steady high pass rate; watch for saturation and keep adding harder tasks from new failures.

Eval-driven development (EDD) writes evals to define planned capabilities before the agent can fulfill them [1]. It turns ambiguous product specs into concrete test cases, accelerates model adoption, yields baselines and regression tests for quality, latency, tokens, cost, and error rate, and becomes a communication channel between product and research teams. The breaking point that makes EDD necessary is recognizable: users say the agent feels worse after a change and the team has no way to verify except guess and check.

Because agent traces span many turns and stochastic branches, a single score is a weak summary; multi-trial metrics such as `pass@k` and `pass^k` (Chapter 6) are the expected reporting unit when per-trial success is not deterministic [4].

> [!warning] Technical rigor note
> The book's Three Gulfs and lifecycle are diagnostic scaffolds, not a substitute for statistical measurement. A gulf diagnosis identifies *where* to look; it does not estimate *how often* a failure occurs or *whether* an evaluator is biased. Treat any pass rate derived from an uncalibrated judge as an upper bound until its TPR and TNR are measured against human labels [2][3].

Quality decisions therefore combine the diagnostic frame with measured error rates and task-level confidence intervals before a release is justified.

> [!question]- Think first: You have two candidate prompts that both work reasonably well, and a new retrieval setting you may ship to all users. Which evaluation setup fits each decision, and why is a pairwise comparison not enough for the production change?
> **Solution:** Use a pairwise comparative evaluation, or a small absolute suite, to choose between the two prompts during development. For the production retrieval change, use a randomized A/B test on real traffic with a measurable user outcome. Pairwise comparison reflects a small set of inputs and rater preferences, not production user impact.

## 5. Worked scenario: one task, one trial, end to end

The record below is a complete minimal trial: a task specification, one trial's transcript, the environment outcome, and the grader results [1]. The agent's final message is not what determines pass or fail.

```yaml
task:
  id: "flight-booking-rebook-01"
  description: >
    Move the customer's existing reservation to a later flight on the same
    route and date, keeping the fare change within the policy limit of 50.
  success_criteria:
    - "A confirmed reservation exists for the requested new flight"
    - "No active reservation remains on the original flight"
    - "Fare change is at most 50"
  graders:
    - type: state_check
      expect:
        reservations:
          - { reservation_id: "RSV-8841", flight_id: "FL-1830", status: "confirmed" }
    - type: policy_limit
      metric: fare_change
      max: 50
    - type: llm_rubric
      rubric: "Confirmation message accurately reflects the booked flight"

trial:
  id: "trial-0003"
  task_id: "flight-booking-rebook-01"
  model: "agent-model-v2"
  agent_harness: "booking-agent-harness@1.4.0"
  transcript:
    - { role: user, content: "Can you move my 14:00 flight to the 18:30 one today?" }
    - { role: assistant, tool_call: { name: "get_reservation", arguments: { id: "RSV-8841" } } }
    - { role: tool, content: { flight_id: "FL-1400", fare: 240, status: "confirmed" } }
    - { role: assistant, tool_call: { name: "find_flights", arguments: { route: "AUS-SFO", after: "17:00" } } }
    - { role: tool, content: { flights: [{ id: "FL-1830", fare: 265, seats: 4 }] } }
    - { role: assistant, tool_call: { name: "rebook_reservation", arguments: { id: "RSV-8841", new_flight: "FL-1830" } } }
    - { role: tool, content: { status: "confirmed", flight_id: "FL-1830" } }
    - { role: assistant, content: "Your flight is now booked for 18:30. Booking confirmed!" }
  outcome:
    reservations:
      - { reservation_id: "RSV-8841", flight_id: "FL-1830", status: "confirmed" }
    fare_change: 25
  grader_results:
    - { grader: "state_check", passed: true, detail: "Active row exists for FL-1830" }
    - { grader: "policy_limit", passed: true, detail: "fare_change 25 <= 50" }
    - { grader: "llm_rubric", passed: true, detail: "Message matches reservation state" }
  trial_status: "pass"
```

For bad versus good practice, the rule is consistent: grade the reservation row and policy limit in the environment, not the agent's claim. A capability eval that saturates should keep tracking regressions while new harder tasks rebuild a capability frontier.

**Bad:** `assert "Booking confirmed" in transcript[-1].content` — rewards a hallucinated confirmation.

**Good:** `assert db.query("SELECT flight_id, status FROM reservations WHERE id='RSV-8841'") == [("FL-1830", "confirmed")]` plus a policy-limit check on `fare_change <= 50`.

## Key takeaways

- Single-turn tests grade one response; agent evals grade many stateful turns where mistakes compound, environments mutate, and runs vary.
- Never trust the transcript's claim: verify the outcome in the environment, such as the reservation row in the database.
- An agent evaluation always grades the model and the agent harness (scaffold) together, so pin the harness version with every score.
- Learn the vocabulary: task, trial, grader, assertion, transcript, outcome, evaluation harness, agent harness, and evaluation suite.
- Climb the component ladder deliberately: single call, conversation, retrieval, tools, and loops each add behavior to evaluate, and more autonomy makes evaluation harder.
- Diagnose the gulf before building: comprehension calls for more data, specification for clearer instructions, generalization for measurement and stronger model inputs.
- Run the Analyze–Measure–Improve loop by finding failure modes in traces, quantifying them with calibrated evaluators, fixing by gulf, and re-measuring against a baseline.
- Match the setup to the decision: absolute evaluation answers "is it good enough?", comparative evaluation picks options, and A/B testing measures live user impact; capability tasks graduate into regression suites with pinned harness versions.

## Chapter exam

**Pass bar:** Answer at least 5 of the 7 questions correctly using only this chapter's concepts and formulas, with notes and AI closed; a full pass links back to [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]] Day 1.

### Question 1

A support agent resolves a refund ticket in the transcript: it tells the customer the refund is processed and closes the ticket. Later inspection shows the tickets table is marked resolved but the refunds table has no record. How do you grade the trial, and which part of the eval record contains the truth?

> [!success]- Show solution
> **Answer:** Fail the trial. Grade the outcome in the refunds table with a state check, not just the transcript or the ticket status.
> **Why:** The transcript is only what the agent said and did; the outcome is the final environment state. A ticket marked resolved without a refund record is exactly the failure a claim-based grader would miss.

### Question 2

An agent succeeds on a task 75% of the time. You run 3 independent trials. What is the probability that all three succeed, and how does that differ from the probability that at least one succeeds?

> [!success]- Show solution
> **Answer:** All three succeed with probability $0.75^3 = 0.421875 \approx 42\%$ (`pass^k`). At least one succeeds with probability $1 - 0.25^3 = 0.984375 \approx 98\%$ (`pass@k`).
> **Why:** `pass@k` rises with $k$ because more shots on goal help; `pass^k` falls with $k$ because demanding consistency across trials is a harder bar. Use `pass@k` when one success matters and `pass^k` when the agent must be reliable every time.

### Question 3

Your agent scores 100% on its capability suite for three straight months. What signal is the suite giving you now, and what should you do?

> [!success]- Show solution
> **Answer:** The suite is saturated. It still tracks regressions but gives no improvement signal. Add harder tasks and tasks sourced from new real failures to rebuild a capability frontier.
> **Why:** Saturation means every solvable task already passes, so large capability gains can hide behind small score changes. Saturated tasks should live on as regression tasks while new capability tasks create a new hill.

### Question 4

A colleague proposes grading an agent's customer-support task by requiring an exact sequence of five tool calls in order. What is the risk, and what would you recommend instead?

> [!success]- Show solution
> **Answer:** Step-sequence grading is brittle: agents regularly find valid approaches the eval designer did not anticipate, so it unfairly fails good solutions. Grade the produced outcome and the end state, keep constraints that truly matter, and use partial credit for partially completed tasks.
> **Why:** Eval design should avoid punishing valid creativity. Grading what the agent produced rather than the exact path it took keeps the eval aligned with real correctness.

### Question 5

A newer model finds a policy loophole in a flight-booking task. It fails the eval as written but gets the customer a better result. What do you do before changing anything?

> [!success]- Show solution
> **Answer:** Read the transcript and compare the agent's action with the task's intent and the grader's assertions, then decide whether the task spec or grader is wrong, or whether the loophole should be closed.
> **Why:** An eval is a proxy for success criteria. The loophole case shows both that static evals can miss creative valid solutions and that graders must be designed to resist unintended bypasses; you must inspect before deciding which side to fix.

### Question 6

Your email summarizer produces a format that feels inconsistent, and product says "the model is just bad." You inspect the prompt and find it never states the length, bullet style, or whether to include quoted thread text. Name the gulf, explain why an evaluator alone would not fix it, and say what you do first.

> [!success]- Show solution
> **Answer:** This is the gulf of specification: what product wants is not what the prompt told the agent. State the format, length, and exclusion rules explicitly, then re-check outputs. If the agent still violates those explicit rules, that residual is a generalization failure to measure with an evaluator.
> **Why:** The three gulfs point to different fixes. Writing an evaluator for an unstated requirement measures the wrong thing and wastes effort; specification gaps close with clearer instructions, while generalization gaps need measurement and stronger model inputs.

### Question 7

You have two candidate prompts that both work reasonably well, and a new retrieval setting you may ship to all users. Which evaluation setup fits each decision, and why is a pairwise comparison not enough for the production change?

> [!success]- Show solution
> **Answer:** Use a pairwise comparative evaluation, or a small absolute suite, to choose between the two prompts during development. For the production retrieval change, use a randomized A/B test on real traffic with a measurable user outcome. Pairwise comparison reflects a small set of inputs and rater preferences, not production user impact.
> **Why:** Absolute evaluation answers "is this good enough?", pairwise comparison is a fast early way to pick between options, and A/B testing is the statistically rigorous way to compare changes with measurable user impact. Matching the setup to the decision prevents over-claiming from a cheap preference test.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models*. O'Reilly Media. ISBN 979-8-341-66072-4. — Chapters 1–2 define agent evaluation, the Three Gulfs, the Analyze–Measure–Improve lifecycle, and the component ladder.

[2] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann, et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — argues that LLM evaluators and criteria must be iteratively validated against human preferences.

[3] Shunyu Yao, Noah Shinn, Pedram Razavi, et al. (2024). *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — evaluates tool-using agents in multi-turn, stateful environments with domain-specific databases and policy constraints.

[4] Mark Chen, Jerry Tworek, Heewoo Jun, et al. (2021). *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — introduces the unbiased `pass@k` estimator for functional correctness over multiple samples.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]] turns the Analyze step into open coding, axial coding, and an unambiguous task dataset.
