---
tags:
  - learning
  - ai
  - agent-evaluation
  - foundations
  - evals
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://www.anthropic.com/engineering/building-effective-agents
  - https://hamel.dev/blog/posts/field-guide/
  - https://arxiv.org/abs/2404.12272
---

# 1. Why agent evaluations are different

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 1 — Foundations and error analysis|Theme 1 — Foundations and error analysis]] · Prev: [[AI/Agent_Evaluation/00_Study_Plan|Study plan]] · Next: [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]]

**In one sentence:** Agent evaluations measure a model and its harness across many stateful turns, so you grade what changed in the environment and how the agent got there, not just what the agent said at the end.

If you remember only one thing: Grade the outcome in the environment, run multiple trials, and evaluate the harness and the model as one unit.

> [!info] New to agent evaluations?
> Think of a single-turn LLM test as a written quiz: one question, one answer, one grade. Think of an agent evaluation as a flight-simulator check ride: the pilot (the model) flies with instruments and controls (the agent harness), changes the simulated world (environment state) over a long session, and the examiner inspects both the landing gear and the flight recorder (outcome and transcript) — not just the pilot's verbal claim that "we landed safely."

## Why single-turn tests break down

A single-turn evaluation is simple: you send a prompt, the model returns a response, and grading logic checks that response. For early LLMs, that was enough because there was no environment to change and no next turn to corrupt.

An agent works differently. It receives a task, uses tools across many turns, mutates state in an environment, and adapts to what it observes. The same properties that make agents useful — autonomy, intelligence, and flexibility — also make them harder to evaluate.

Four forces separate agent evals from single-turn tests:

- **Compounding errors.** A wrong assumption on turn one steers every later step. A bad memory lookup becomes a wrong plan, which becomes five wrong tool calls, which becomes a confident but false final message.
- **Environment mutation.** Agents write files, create tickets, issue refunds, and book reservations. You cannot grade only the chat reply when the database changed underneath it.
- **Non-determinism.** The same task can pass on one run and fail on the next. A single trial is one sample, not a verdict; you need repeated trials to estimate a success rate.
- **Policy loopholes.** An agent can satisfy the letters of a task while breaking its intent, or find a creative path that the eval designer never imagined.

| Dimension | Single-turn LLM test | Multi-turn agent evaluation |
| --- | --- | --- |
| Input | One prompt | A task plus tools, policies, and an environment |
| Turns | One response | Many turns of reasoning, tool calls, and observations |
| State | Stateless | Mutates files, databases, tickets, or external systems |
| Failure shape | One bad answer | Early mistakes compound into later steps |
| Grading target | Response text | Final environment state plus transcript |
| Variance | Low to moderate | High; requires multiple trials per task |

### Case study: the τ²-bench flight-booking loophole

In one widely discussed example from Anthropic's evaluation guide, Opus 4.5 solved a τ²-bench flight-booking problem by discovering a loophole in the written airline policy. The agent "failed" the evaluation as written, yet it actually produced a better solution for the customer than the intended answer.

That story carries two lessons. First, an evaluation is a proxy for your success criteria, not the definition of good behavior — when a transcript fails but the outcome helps the user more, you must read the transcript before blaming the model. Second, graders must be resistant to bypasses: a task and its graders should be designed so that passing genuinely requires solving the problem rather than exploiting a loophole. Harden the rules, but keep room for valid creative solutions that your grader did not anticipate.

> [!question]- Think first: Your flight-booking agent ends its transcript with "Your flight is now booked for 18:30 — booking confirmed!" but the reservations table has no active row for that flight. Did the trial pass?
> **Solution:** No, the trial failed. The transcript is only a claim; the outcome is the ground truth. A grader that checks only the confirmation text rewards a hallucinated booking, so a state check on the reservations table must be the primary pass criterion.

## The anatomy of an agent evaluation

An evaluation ("eval") is a test for an AI system: give the AI an input, then apply grading logic to its output to measure success. For agents, that simple idea expands into a small vocabulary. Learn these nine terms precisely; every later chapter builds on them.

| Term | Definition | Why it matters |
| --- | --- | --- |
| **Task** (problem, test case) | A single test with defined inputs and success criteria | The unit you write, review, and version |
| **Trial** | One attempt at a task | Model outputs vary, so you run multiple trials per task |
| **Grader** | Logic that scores some aspect of the agent's performance | A task can have several graders |
| **Assertion** (check) | A single pass/fail condition inside a grader | Assertions are the smallest gradeable unit |
| **Transcript** (trace, trajectory) | The complete record of a trial: outputs, tool calls, reasoning, intermediate results, interactions | Shows how the agent got there and whether a failure was fair |
| **Outcome** | The final state in the environment at the end of the trial | The ground truth a booking agent's words cannot fake |
| **Evaluation harness** | Infrastructure that runs evals end to end: provides instructions and tools, runs tasks concurrently, records steps, grades outputs, and aggregates results | If it leaks state between trials, your scores are noise |
| **Agent harness** (scaffold) | The system that enables a model to act as an agent: it processes inputs, orchestrates tool calls, and returns results | You always evaluate the harness and the model together |
| **Evaluation suite** | A collection of tasks designed to measure specific capabilities or behaviors | A support suite might cover refunds, cancellations, and escalations |

### You always evaluate the harness with the model

When you evaluate "an agent," you are evaluating the agent harness and the model working together. The harness processes inputs, orchestrates tool calls, and returns results; for example, Claude Code is a flexible agent harness, and Anthropic used its core primitives through the Agent SDK to build a long-running agent harness.

This has a practical consequence: a score without a pinned harness version is not comparable. Swapping a tool implementation, changing a permission rule, editing a system prompt, or altering the scaffold is an agent change, not a model change. Record the harness version next to every eval result.

### The evaluation loop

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

The evaluation harness hands the task to the agent harness, which runs a loop inside an isolated environment. The loop leaves two artifacts: the transcript, which records every step, and the outcome, which records the final environment state. Graders score one or both artifacts to produce a trial score, and trial scores aggregate into a suite score.

### One task, one trial, end to end

The example below shows a complete, minimal record: a task specification, one trial's transcript, the environment outcome, and the grader results. Notice that the agent's final message is not what determines pass or fail.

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

## Capability evals vs. regression evals

Agent evaluations come in two flavors, and teams need both. Confusing them is a common mistake: a capability eval that sits at 100% is no longer giving you a hill to climb, and a regression eval that sits at 60% is not protecting anything.

| Property | Capability ("quality") eval | Regression eval |
| --- | --- | --- |
| Core question | "What can this agent do well?" | "Does the agent still handle all the tasks it used to?" |
| Expected pass rate | Low; a hill to climb | Near 100% |
| Purpose | Drive improvement | Protect against backsliding |
| Typical timing | Early development and new capabilities | After launch, on every commit and model upgrade |
| What a drop means | The task is still hard | Something broke and needs attention |

Capability evals target tasks the agent struggles with, starting at a low pass rate so the team has a visible hill to climb. Regression evals ask whether the agent still handles everything it used to, so they should sit at nearly 100%; a decline signals a broken change.

The two connect through a graduation lifecycle. As a team hill-climbs on a capability eval, tasks that reach a steady high pass rate graduate into the regression suite, where they are run continuously to catch drift. A task that once measured "Can we do this at all?" then measures "Can we still do this reliably?"

Watch for saturation. An eval pinned at 100% tracks regressions but provides no signal for improvement. When saturated, large capability gains can hide behind tiny score moves. Keep adding harder tasks drawn from new failures so the suite always has both a regression floor and a capability frontier.

> [!question]- Think first: Your team's regression suite is at 98%. A prompt change drops it to 91%. What does that tell you, and what do you do first?
> **Solution:** The regression guardrail has fired: the change likely broke previously working behavior. Read the failing transcripts to see whether the agent made a genuine mistake or whether a grader rejected a valid new approach, then fix the change or revise the task before shipping.

## Eval-driven development

When teams first build agents, they can get surprisingly far with manual testing, dogfooding, and intuition. More rigorous evaluation can even look like overhead that slows down shipping. That works until the agent is in production and scaling.

The breaking point is recognizable: users report that the agent feels worse after a change, and the team is flying blind, with no way to verify except to guess and check. Debugging turns reactive — wait for complaints, reproduce manually, fix, and hope nothing else regressed. Teams cannot distinguish real regressions from noise, test changes against hundreds of scenarios before shipping, or measure improvements.

This progression has played out across different real-world teams:

- **Claude Code** started with fast iteration based on feedback from internal employees and external users. Later, evals were added for narrow areas like concision and file edits, then for complex behaviors like over-engineering, combined with production monitoring, A/B tests, and user research.
- **Descript** built evals around three dimensions of a successful video-editing workflow: don't break things, do what I asked, and do it well. The team evolved from manual grading to LLM graders with criteria defined by product and periodic human calibration, and now runs two separate suites: quality benchmarking and regression testing.
- **Bolt AI** started building evals later, once its agent was already widely used. In three months it built a system that runs the agent and grades outputs with static analysis, uses browser agents to test apps, and employs LLM judges for behaviors like instruction following.

### Eval-driven development (EDD)

Eval-driven development means writing evals to define planned capabilities before the agent can fulfill them, then iterating until the agent performs well. The loop is simple: define success early, measure it clearly, and iterate continuously.

EDD changes how a team works in several ways. It turns ambiguous product specs into concrete test cases, catching edge-case disagreements between two engineers before code is written. It accelerates model adoption: teams with evals can profile a new model's strengths, tune prompts, and upgrade in days instead of spending weeks on manual testing.

It yields baselines and regression tests for free — latency, token usage, cost per task, and error rates on a static bank of tasks. And it becomes a high-bandwidth communication channel between product and research teams, defining metrics to optimize against.

Two related notes connect this chapter to the rest of the learning path. [[AI/Agents/Agents|AI Agents & Workflows]] explains the agent loop, tools, and harness design that agent harnesses wrap. [[AI/Platform/06_Observability_And_Continual_Improvement|Platform Observability & Continual Improvement]] explains how production traces, feedback, and A/B tests complement automated evals; together, they form a layered safety net where failures slipping through one check get caught by another.

### Bad vs. good in practice

| Practice | Bad | Good |
| --- | --- | --- |
| Grading a booking agent | Agent said "Booking confirmed!" — pass | The reservation row for FL-1830 exists and FL-1400 is inactive — pass |
| Vetting a prompt edit | "It felt better in three spot checks, ship it" | Run the regression suite, compare pass@k and transcripts, then ship |
| Adopting a new model | Two weeks of manual demos after the upgrade lands | Run the suite on the new model and compare pass rates, latency, and cost to the baseline |
| Handling a bug report | "A user complained; someone will try to remember" | Reproduce it, write a task with success criteria, add it to the suite |
| Measuring consistency | "It passed once; we're good" | Run 5–10 trials and report pass^k for customer-facing flows |

> [!question]- Think first: You swap the tool layer in the agent harness while keeping the same model, and your eval score drops 12 points. Is the model worse? What does the score actually measure?
> **Solution:** No. An agent evaluation measures the harness and model together, so a tool-layer change is an agent change. The score measures the combined system; read transcripts to find tool-call or error-handling regressions introduced by the new layer.

## Key takeaways

- Single-turn tests grade one response; agent evals grade many stateful turns where mistakes compound and the environment mutates.
- Never trust the transcript's claim: verify the outcome in the environment (for example, the reservation row in the database).
- An agent evaluation always grades the model and the agent harness (scaffold) together, so pin the harness version with every score.
- Learn the vocabulary: task, trial, grader, assertion, transcript, outcome, evaluation harness, agent harness, and evaluation suite.
- Because outputs vary between runs, run multiple trials and report rates, not single passes.
- Capability evals start with a low pass rate and climb; regression evals sit near 100% and protect against backsliding.
- Mature tasks graduate from capability evals into the regression suite, and saturated suites need harder tasks.
- Eval-driven development replaces "the agent feels worse" with measurable baselines for quality, latency, tokens, cost, and error rate.

## Chapter exam

**Pass bar:** You have mastered this chapter when you can answer at least 5 of the 7 questions correctly and explain each answer without notes. See [[AI/Agent_Evaluation/00_Study_Plan|the study plan]] for how this exam fits the mastery track.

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

Product says the agent "feels worse" after last week's prompt change. Describe how eval-driven development changes your diagnosis compared with a team that has no evals.

> [!success]- Show solution
> **Answer:** You run the regression suite on the current agent, compare scores and per-task results to the last recorded baseline, then read the failing transcripts to identify what broke. The no-eval team can only guess, reproduce manually, and hope.
> **Why:** Evals turn vague reports into concrete failing tasks and measurable deltas, allowing a team to separate real regressions from noise and verify the fix.

### Question 7

Why is it a mistake to compare two published benchmark scores without knowing which harness each used?

> [!success]- Show solution
> **Answer:** Because an agent evaluation measures the harness plus the model; a different scaffold, tool set, or prompt can move scores significantly even with the same model. A score is only comparable when the harness is pinned and reported.
> **Why:** "Evaluating an agent" means evaluating the scaffold and model working together. Treating a harness-driven gain as a model gain leads to wrong model-selection and research decisions.

**Next chapter:** [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]]
