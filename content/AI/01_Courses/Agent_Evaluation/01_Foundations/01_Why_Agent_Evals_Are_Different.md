---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 1–2"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Anthropic, Building Effective Agents"
  - "Hamel Husain, Your AI Product Needs Evals"
  - "Shankar et al., Who Validates the Validators? (2024)"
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
updated: 2026-12-22
---

# 1. Why agent evaluations are different

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 1 — Foundations and error analysis|Theme 1 — Foundations and error analysis]] · Prev: [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]]

**In one sentence:** Agent evaluations measure a model and its harness across many stateful turns, so you grade what changed in the environment and how the agent got there, not just what the agent said at the end.

**If you remember only one thing:** Grade the outcome in the environment, run multiple trials, and evaluate the harness and the model as one unit.

## Objective

By the end of this chapter you will be able to:

- Explain why single-turn tests break down for agents.
- Define the nine vocabulary terms of an agent eval and diagram the evaluation loop.
- Diagnose failures with the Three Gulfs and the Analyze–Measure–Improve lifecycle.
- Choose absolute vs comparative evaluation and capability vs regression evals.

## Guided walkthrough

A single-turn evaluation sends one prompt and grades one response. An agent receives a task, uses tools across many turns, mutates state in an environment, and adapts to what it observes. Four forces separate the two: **compounding errors**, **environment mutation**, **non-determinism**, and **policy loopholes**. A bad assumption on turn one steers every later step; the transcript's final claim can contradict the database; a single trial is one sample, not a verdict; and a capable agent can satisfy the letter of a task while breaking its intent.

The canonical mechanics, the τ²-bench flight-booking loophole, the Moffatt v. Air Canada liability case, and the full vocabulary table live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]. Learn the nine terms precisely — **task**, **trial**, **grader**, **assertion**, **transcript**, **outcome**, **evaluation harness**, **agent harness (scaffold)**, and **evaluation suite** — because every later chapter builds on them.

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

> [!question]- Think first: Your flight-booking agent ends its transcript with "Your flight is now booked for 18:30 — booking confirmed!" but the reservations table has no active row for that flight. Did the trial pass?
> **Solution:** No, the trial failed. The transcript is only a claim; the outcome is the ground truth. A grader that checks only the confirmation text rewards a hallucinated booking, so a state check on the reservations table must be the primary pass criterion.

### The component ladder and the Three Gulfs

Not every agent is a loop. Shankar and Husain define an LLM agent broadly as the LLM-driven component inside an application: single call, conversations, retrieval (RAG), tools, and agent loop. Each rung adds capability and adds behavior you must evaluate; more autonomy makes the behavior space larger and the evaluation noisier. Decide autonomy deliberately and state it in the prompt ("if anything is ambiguous, ask the user" versus "infer the most likely intent and continue").

Even with a good harness, most evaluation trouble traces back to one of the **Three Gulfs**:

- **Gulf of Comprehension (developer ↔ data).** You cannot say which inputs or outputs are common. First move: read more traces and characterize inputs and outputs at scale.
- **Gulf of Specification (developer ↔ agent).** You can show the requirement you wanted, but the prompt never states it. First move: make the requirement explicit in the prompt or agent logic.
- **Gulf of Generalization (data ↔ agent).** The requirement is explicit and the agent still fails on some inputs. First move: measure the failure rate, then strengthen examples, retrieval, or fine-tuning.

> [!question]- Think first: Your agent ignores a filter the user stated, and the prompt clearly includes that filter. Which gulf is this, and what do you do before building an evaluator?
> **Solution:** Check the gulf of specification first: confirm the filter truly appears in the prompt and reaches the model. Once the requirement is explicit and the agent still drops it, the failure is in the gulf of generalization; measure its frequency with an evaluator rather than calling it a bad model.

### The Analyze–Measure–Improve lifecycle and evaluation modes

The gulfs are bridged in a loop: **Analyze** (read traces, identify failure modes without counting yet), **Measure** (quantify how often each failure mode occurs with code rules or calibrated judges), and **Improve** (fix the specification or generalization, then re-analyze fresh traces). Send specification failures back to Improve first; an evaluator for a requirement the prompt never stated measures the wrong thing.

Choose the evaluation setup to match your decision:

| Setup | Question | Method | When to use | Main risk |
| --- | --- | --- | --- | --- |
| Reference-based absolute | Does the output match the correct answer? | Compare against a human-labeled golden output | One genuinely correct answer exists | Expensive labels; penalizes valid alternatives |
| Reference-free absolute | Does the output meet our criteria? | Rules or a rubric judge on format, completeness, factuality | Default when no gold answer exists | Ambiguous rubric; unvalidated judge |
| Pairwise comparative | Which of these two is better? | A human or model picks A or B | Early prompt and model choices | Bias; not a shipping bar |
| Ranking / leaderboard | Which options rank highest? | Rank three or more per input and aggregate | Comparing many candidates internally | Aggregate hides per-slice failures |
| A/B test | Which shipped variant improves user outcomes? | Randomized split on production traffic | Production changes with measurable user impact | Needs traffic and time |

Separate **capability evals** (low pass rate, a hill to climb, early development) from **regression evals** (near 100%, protect against backsliding, run on every commit and model upgrade). Tasks graduate from capability to regression as they reach a steady high pass rate; watch for saturation and keep adding harder tasks from new failures.

### Eval-driven development

Eval-driven development (EDD) writes evals to define planned capabilities before the agent can fulfill them. It turns ambiguous product specs into concrete test cases, accelerates model adoption, yields baselines and regression tests for quality, latency, tokens, cost, and error rate, and becomes a communication channel between product and research teams. The breaking point that makes EDD necessary is recognizable: users say the agent feels worse after a change and the team has no way to verify except guess and check.

> [!question]- Think first: You swap the tool layer in the agent harness while keeping the same model, and your eval score drops 12 points. Is the model worse? What does the score actually measure?
> **Solution:** No. An agent evaluation measures the harness and model together, so a tool-layer change is an agent change. The score measures the combined system; read transcripts to find tool-call or error-handling regressions introduced by the new layer.

## Worked scenario: one task, one trial, end to end

The record below is a complete minimal trial: a task specification, one trial's transcript, the environment outcome, and the grader results. The agent's final message is not what determines pass or fail.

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

For bad vs. good practice, the rule is consistent: grade the reservation row and policy limit in the environment, not the agent's claim. A capability eval that saturates should keep tracking regressions while new harder tasks rebuild a capability frontier.

## Key takeaways

- Single-turn tests grade one response; agent evals grade many stateful turns where mistakes compound and the environment mutates.
- Never trust the transcript's claim: verify the outcome in the environment (for example, the reservation row in the database).
- An agent evaluation always grades the model and the agent harness (scaffold) together, so pin the harness version with every score.
- Learn the vocabulary: task, trial, grader, assertion, transcript, outcome, evaluation harness, agent harness, and evaluation suite.
- Climb the component ladder deliberately: single call, conversation, retrieval, tools, and loops each add behavior to evaluate, and more autonomy makes evaluation harder.
- Know which gulf you are fighting: comprehension (read more data), specification (state the requirement), or generalization (measure consistency and strengthen the model's inputs).
- Run the Analyze, Measure, Improve loop: find failure modes in traces, quantify them with evaluators, fix by gulf, then re-measure against a baseline.
- Choose absolute evaluation (reference-based or reference-free) to decide whether a system is good enough, and comparative evaluation (pairwise, ranking, A/B test) to choose between options.
- Because outputs vary between runs, run multiple trials and report rates, not single passes.
- Capability evals start with a low pass rate and climb; regression evals sit near 100% and protect against backsliding.
- Mature tasks graduate from capability evals into the regression suite, and saturated suites need harder tasks.
- Eval-driven development replaces "the agent feels worse" with measurable baselines for quality, latency, tokens, cost, and error rate.

## Chapter exam

**Pass bar:** You have mastered this chapter when you can answer at least 5 of the 7 questions correctly and explain each answer without notes. See [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]] for how this exam fits the mastery track.

### Question 1

A support agent resolves a refund ticket in the transcript: it tells the customer the refund is processed and closes the ticket. Later inspection shows the tickets table is marked resolved but the refunds table has no record. How do you grade the trial, and which part of the eval record contains the truth?

> [!success]- Show solution
> **Answer:** Fail the trial. Grade the outcome in the refunds table (a state check), not just the transcript or the ticket status.
> **Why:** The transcript is only what the agent said and did; the outcome is the final environment state. A ticket marked resolved without a refund record is exactly the failure a claim-based grader would miss.

### Question 2

An agent succeeds on a task 75% of the time. You run 3 trials. What is the probability that all three succeed, and how does that differ from the probability that at least one succeeds?

> [!success]- Show solution
> **Answer:** All three succeed with probability 0.75³ ≈ 42% (pass^k). At least one succeeds with probability 1 − 0.25³ ≈ 98% (pass@k).
> **Why:** pass@k rises with k because more shots on goal help; pass^k falls with k because demanding consistency across trials is a harder bar. Use pass@k for tools where one success matters and pass^k for agents that must be reliable every time.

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

## Further investigation

- Canonical theory and definitions of evaluation: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]
- Next chapter: [[AI/01_Courses/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]]
- Related systems: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]] and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]
- Hands-on practice: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Agent eval labs]] · [[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet|Cheat sheet]]
