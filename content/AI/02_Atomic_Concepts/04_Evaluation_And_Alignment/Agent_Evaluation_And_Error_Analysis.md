---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Shreya Shankar and Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 1–4"
  - "Shankar et al. (2024) — Who Validates the Validators? arXiv:2404.12272"
  - "Cohen (1960) — A Coefficient of Agreement for Nominal Scales"
  - "Chip Huyen, AI Engineering (O'Reilly Media, 2025), Ch. 4"
related:
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]"
tags:
  - ai
  - ai-engineering
  - evaluation
  - agent-evaluation
  - error-analysis
  - annotation
created: 2026-12-22
updated: 2026-12-24
---

# Agent Evaluation and Error Analysis

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#04 — Evaluation, observability, and alignment|Evaluation, observability, and alignment]]

> [!abstract] Abstract
> Agent evaluation measures a model together with its harness across stateful multi-turn trajectories, so every trial is judged on both the final environment outcome and the path that produced it [1][2]. Shankar et al. show that reliable evaluation is a collaborative, trace-driven process in which error analysis, open and axial coding, and unambiguous task specifications precede rubric writing and judge calibration [2]. This concept develops the task–trial–grader vocabulary, the harness coupling that breaks single-turn benchmarks, chance-corrected human annotation with Cohen's kappa, and the Analyze–Measure–Improve loop that converts failing traces into regression suites [1][2][3].

**In one sentence:** Agent evaluation measures a model and its harness across many stateful turns, so it grades what changed in the environment and how the agent got there, using trace-driven error analysis and chance-corrected human annotation to decide what "correct" even means.

**If you remember only one thing:** Start with 20–50 real failing traces, cluster failures before writing graders, make every task unambiguous enough that two domain experts agree on pass or fail, and grade the outcome in the environment alongside the transcript.

> [!info] New to agent evaluation?
> Think of a restaurant health inspection rather than a written exam: the inspector does not ask the kitchen whether the food was cooked; they check the temperature log, the order tickets, and the plates that went out. An agent trial is graded the same way — on what actually changed in the environment and on the trace of how it got there.

```mermaid
flowchart LR
    T["Task: inputs + success criteria"] --> H["Agent harness: model + tools + sandbox"]
    H --> TR["Transcript / trajectory"]
    H --> ENV["Environment outcome"]
    TR --> G["Graders: code, judge, human"]
    ENV --> G
    G --> S["Trial score"]
    S --> EA["Error analysis: open coding -> taxonomy"]
    EA --> D["Improved task, spec, or grader"]
    D --> T
```
*Figure 1: The agent-evaluation loop. A task drives the full harness; graders inspect both transcript and environment outcome, and error analysis feeds the next task revision [1][2].*

## 1. Intuition and mental model

A single-turn LLM test is a written quiz: one question, one answer, one grade. An agent evaluation is a flight-simulator check ride: the pilot (the model) flies with instruments and controls (the agent harness), mutates a simulated world (environment state) over a long session, and the examiner inspects both the landing gear and the flight recorder (outcome and transcript) — not the pilot's verbal claim that "we landed safely."

Four forces separate agent evals from single-turn tests: **compounding errors** (a wrong assumption on turn one steers every later step), **environment mutation** (agents write files, issue refunds, book reservations), **non-determinism** (a single trial is one sample, not a verdict), and **policy loopholes** (an agent satisfies the letter of a task while breaking its intent).

Most evaluation trouble traces back to one of three gaps between developer, real data, and agent behavior. Naming the gulf tells you whether to read more traces, rewrite the specification, or measure inconsistent behavior. The rest of this note turns that diagnosis into a repeatable lifecycle: analyze traces, measure failure rates, improve, and align human annotators on a shared rubric.

## 2. Internal mechanics (deep dive)

### Why single-turn tests break down

A single-turn evaluation sends a prompt, receives a response, and grades the response. That works for stateless early LLMs because nothing in the world changes and no next turn can corrupt the result.

| Dimension | Single-turn LLM test | Multi-turn agent evaluation |
| --- | --- | --- |
| Input | One prompt | A task plus tools, policies, and an environment |
| Turns | One response | Many turns of reasoning, tool calls, and observations |
| State | Stateless | Mutates files, databases, tickets, or external systems |
| Failure shape | One bad answer | Early mistakes compound into later steps |
| Grading target | Response text | Final environment state plus transcript |
| Variance | Low to moderate | High; requires multiple trials per task |

*Table 1: Why single-turn tests break down.*

#### Case study: the flight-booking loophole

In one widely discussed example from Anthropic's evaluation guide, a frontier model solved a flight-booking benchmark task by discovering a loophole in the written airline policy. The agent "failed" the evaluation as written, yet it actually produced a better solution for the customer than the intended answer.

That story carries two lessons. First, an evaluation is a proxy for your success criteria, not the definition of good behavior — when a transcript fails but the outcome helps the user more, read the transcript before blaming the model. Second, graders must resist bypasses: a task and its graders should be designed so that passing genuinely requires solving the problem, while still allowing valid creative solutions the designer did not anticipate.

#### Case study: Moffatt v. Air Canada (2024)

In late 2022, a passenger asked Air Canada's support chatbot whether he could claim a bereavement fare after his grandmother died. The chatbot said he could book a regular fare and claim the discount as a refund within 90 days; the real policy required requesting the discount before the flight. Air Canada refused the refund, and in February 2024 a British Columbia civil tribunal held the airline liable for the chatbot's hallucinated policy.

Nobody caught the failure before a customer relied on it. A small systematic eval over common policy questions could have flagged the discrepancy before launch. The legal lesson is direct: the application team owns what the agent tells users, and an answer that looks authoritative is not evidence that it is correct.

> [!question]- Think first: Your flight-booking agent ends its transcript with "Your flight is now booked for 18:30 — booking confirmed!" but the reservations table has no active row for that flight. Did the trial pass?
> **Solution:** No, the trial failed. The transcript is only a claim; the outcome is the ground truth. A grader that checks only the confirmation text rewards a hallucinated booking, so a state check on the reservations table must be the primary pass criterion.

### The anatomy of an agent evaluation

An evaluation ("eval") is a test for an AI system: give the AI an input, then apply grading logic to its output to measure success. For agents, that idea expands into a precise vocabulary.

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

*Table 2: The anatomy of an agent evaluation.*

### You always evaluate the harness with the model

When you evaluate "an agent," you are evaluating the agent harness and the model working together. The harness processes inputs, orchestrates tool calls, and returns results. A score without a pinned harness version is not comparable: swapping a tool implementation, changing a permission rule, editing a system prompt, or altering the scaffold is an agent change, not a model change. Record the harness version next to every eval result.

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

*Figure 2: The harness-wrapped evaluation anatomy: the agent scaffold, transcript, outcome, and graders produce a trial score [1].*

The evaluation harness hands the task to the agent harness, which runs a loop inside an isolated environment. The loop leaves two artifacts: the transcript, which records every step, and the outcome, which records the final environment state. Graders score one or both artifacts to produce a trial score, and trial scores aggregate into a suite score.

### One task, one trial, end to end

The record below shows a complete, minimal trial: a task specification, one trial's transcript, the environment outcome, and the grader results. Notice that the agent's final message is not what determines pass or fail.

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

### The agent component ladder

Not every "agent" is a loop. An LLM agent can be defined broadly as the LLM-driven component inside an application, from a single call with no tools to a system calling many tools in a loop. Each rung up the ladder adds capability, and each rung adds behaviors you must evaluate.

| Rung | What the system does | Example | New eval surface | Autonomy |
| --- | --- | --- | --- | --- |
| Single LLM call | One prompt in, one response out | Summarize an email | Output format, factuality | None |
| Conversations | Appends dialogue history across turns | Support chat | Consistency across turns, context retention | Low |
| Retrieval (RAG) | Fetches passages and puts them in the prompt | Look up prior tickets from the same sender | Whether the right passages were retrieved and used | Low |
| Tools | Calls functions with arguments and reads results | `normalize_phone`, `process_refund` | Tool choice, arguments, error handling | Medium |
| Agent loop | Decides each next action until the task is done | Multi-step booking agent | All of the above plus stopping, sequencing, and budget | High |

*Table 3: The agent component ladder.*

The cross-cutting design choice is **autonomy**. At one end, you constrain the agent to a fixed sequence of steps with no discretion; at the other, you let it decide each turn which tool to call and when to stop. More autonomy makes the agent more flexible but harder to evaluate, because the space of possible behaviors grows with every decision. Decide autonomy deliberately and state it in the prompt: "if anything is ambiguous, ask the user" versus "infer the most likely intent and continue."

### Evaluation across the LLM lifecycle

Evaluation means different things at three stages. Only the last stage belongs to the application team.

| Stage | Who owns it | What is evaluated | Typical measures |
| --- | --- | --- | --- |
| Pretraining | Foundation-model lab | Prediction of the next token on held-out text, and how loss scales with data and compute | Perplexity (average negative log-likelihood per token; lower is better), loss curves, scaling-law analysis |
| Post-training | Foundation-model lab | Instruction following, reasoning, safety, and coding through task benchmarks | Public benchmark scores, preference data, model-judged comparisons |
| Application | The application team | Whether the pipeline works for users, data, and constraints | Task-specific graders, trace review, production monitoring |

*Table 4: Evaluation across the LLM lifecycle.*

Within the application, distinguish two failure layers. **Agent-level failures** are wrong tool calls, incorrect reasoning, and bad output formats. **Application-level failures** are broken UI, missing data, and slow response times. Evaluation also runs in four modes: **monitoring** (continuous checks for drift), **guardrails** (critical-path checks that block, retry, or fall back), **improvement mechanisms** (feedback, few-shot examples, failure-driven redesign), and **model migration** (comparing versions before switching).

### The three gulfs

Even with a good harness, most evaluation trouble traces back to one of three gaps, adapted from Shankar et al. (2024) and inspired by Donald Norman's gulfs of execution and evaluation.

- **Gulf of Comprehension (developer ↔ data).** The gap between what you assume the inputs and outputs look like and what they actually contain. Email inputs include forwards, long quoted threads, multiple signatures, and text pasted badly from PDFs; outputs may drop key details or copy boilerplate.
- **Gulf of Specification (developer ↔ agent).** The gap between what you want and what you actually told the agent. "Extract the sender's name and summarize the key requests" leaves format, length, and what counts as a request unstated.
- **Gulf of Generalization (data ↔ agent).** The gap between clear instructions and consistent behavior on real, varied inputs. The prompt says to take the sender from the header, yet occasionally the model returns a name mentioned in the body.

| Gulf | Symptom | First move |
| --- | --- | --- |
| Comprehension | You cannot say which inputs or outputs are common | Read more traces and characterize inputs and outputs at scale before changing anything |
| Specification | You can show the requirement you wanted, but the prompt never states it | Make the requirement explicit; revise the prompt or agent logic |
| Generalization | The requirement is explicit and the agent still fails on some inputs | Measure the failure rate, then consider more examples, better retrieval, or fine-tuning |

*Table 5: The three gulfs.*

The same three gulfs appear in other domains. For a customer support chatbot, comprehension is the variety of queries (multilingual, typos, multi-part questions), specification is defining a "good" response such as when to escalate, and generalization is handling billing well but failing on product-specific questions. For a coding assistant, comprehension is how developers describe vague requests, specification is output format and style conventions, and generalization is doing well in Python but failing on a less common language or a multi-file change.

User agency also varies by application and sets the stakes. Programmers using a coding assistant can specify requirements precisely and run tests, so they catch many failures themselves. Users of a personal styling app may not know how to specify requirements and cannot tell when a generalization failure produces a plausible but wrong suggestion, so the app must ask clarifying questions and evaluate more rigorously.

If your agent ignores a filter the user stated, check the gulf of specification first: confirm the filter truly appears in the prompt and reaches the model. Once the requirement is explicit and the agent still drops it, the failure is in the gulf of generalization; measure its frequency with an evaluator rather than calling it a bad model.

### The Analyze–Measure–Improve lifecycle

The three gulfs are not solved once. They are bridged in a loop: understand failures (**Analyze**), quantify them (**Measure**), and fix them (**Improve**).

**Analyze** means looking at real inputs and outputs to identify failure modes, not counting them yet. Read traces (the full record of each request), talk to users and domain experts about what "correct" looks like, and build a list of ways the system fails. This closes the gulf of comprehension and often surfaces specification and generalization issues in the same reading session.

**Measure** quantifies generalization. The key question is how often each failure mode occurs and whether that rate is low enough for the system to be usable. Without measurement, a handful of traces mislead in either direction: a few bad examples make a good system look broken, and a few good ones make a broken system look fine. Send specification failures back to Improve first; an evaluator for a requirement the prompt never stated measures the wrong thing.

**Improve** chooses a fix based on the error source. Specification gaps call for a tighter prompt or adjusted agent logic. Generalization failures call for stronger interventions such as more examples, refined retrieval, or fine-tuning on labeled data. Then run Analyze and Measure again on fresh traces.

### Absolute vs. comparative evaluation

Every evaluation setup answers one of two questions: "Is this system good enough to ship?" (absolute) or "Which of these options works better?" (comparative).

#### Absolute evaluation: does it meet the bar?

Absolute evaluation defines what "good enough" means and checks whether outputs meet it. There are two metric families.

**Reference-based evaluation** compares the output with a labeled ground truth: a human-written summary, an extracted field, a classification label, or a structured record. Its appeal is a clear right-or-wrong comparison, but labeled data is expensive and many tasks have several valid outputs, so scaling against one reference penalizes perfectly good answers. "Reset password; confirm email on file" and "Help me log in; verify your registered address" can both be correct. Use reference-based methods only when there is genuinely one correct answer, such as checking an extracted field. As agents take on long multi-step workloads, reference-based checks regain value because labeled outcomes are more deterministic than model judges on complex transcripts.

**Reference-free evaluation** checks the output against criteria you define: required fields, format rules, completeness, and factuality. No gold answer is needed. For an email summarizer, criteria might be that the output has a `Sender:` field, at most three bullets, no quoted thread text, and no invented details. Most teams lack labeled datasets, so reference-free is the practical default. Either way, invest in reference data when you can: even 50–100 human-labeled "golden" outputs give ground truth to validate automated judges and catch regressions, and error analysis naturally produces these labeled examples as a byproduct.

#### Comparative evaluation: which is better?

Comparative evaluation shifts the question to "which is better?" and is most useful once a system works reasonably well and you are choosing between prompts, models, or retrieval methods.

- **Pairwise comparison.** Generate output A and output B for each input, then have a human or model pick the better one against a criterion. Low-cost for early development decisions.
- **Ranking and leaderboards.** Evaluators rank three or more options per input, and rankings aggregate across many inputs into system-level scores or leaderboards.
- **A/B testing.** For production changes with measurable user impact, randomized A/B tests on real traffic are the statistically rigorous comparison. Pairwise preference is not a substitute for an A/B test when user outcomes are at stake.

| Setup | Question | Method | When to use | Main risk |
| --- | --- | --- | --- | --- |
| Reference-based absolute | Does the output match the correct answer? | Compare against a human-labeled golden output | One genuinely correct answer exists | Expensive labels; penalizes valid alternatives |
| Reference-free absolute | Does the output meet our criteria? | Rules or a rubric judge on format, completeness, factuality | Default when no gold answer exists | Ambiguous rubric; unvalidated judge |
| Pairwise comparative | Which of these two is better? | A human or model picks A or B | Early prompt and model choices | Bias; not a shipping bar |
| Ranking / leaderboard | Which options rank highest? | Rank three or more per input and aggregate | Comparing many candidates internally | Aggregate hides per-slice failures |
| A/B test | Which shipped variant improves user outcomes? | Randomized split on production traffic | Production changes with measurable user impact | Needs traffic and time |

*Table 6: Comparative evaluation: which is better?.*

### Capability evals vs. regression evals

Agent evaluations come in two flavors, and teams need both. Confusing them is a common mistake: a capability eval that sits at 100% is no longer giving you a hill to climb, and a regression eval that sits at 60% is not protecting anything.

| Property | Capability ("quality") eval | Regression eval |
| --- | --- | --- |
| Core question | "What can this agent do well?" | "Does the agent still handle all the tasks it used to?" |
| Expected pass rate | Low; a hill to climb | Near 100% |
| Purpose | Drive improvement | Protect against backsliding |
| Typical timing | Early development and new capabilities | After launch, on every commit and model upgrade |
| What a drop means | The task is still hard | Something broke and needs attention |

*Table 7: Capability evals vs. regression evals.*

The two connect through a graduation lifecycle. As a team hill-climbs on a capability eval, tasks that reach a steady high pass rate graduate into the regression suite, where they run continuously to catch drift. Watch for saturation: an eval pinned at 100% tracks regressions but gives no improvement signal. Keep adding harder tasks drawn from new failures so the suite always has both a regression floor and a capability frontier.

> [!question]- Think first: Your team's regression suite is at 98%. A prompt change drops it to 91%. What does that tell you, and what do you do first?
> **Solution:** The regression guardrail has fired: the change likely broke previously working behavior. Read the failing transcripts to see whether the agent made a genuine mistake or whether a grader rejected a valid new approach, then fix the change or revise the task before shipping.

### Eval-driven development

When teams first build agents, they can get surprisingly far with manual testing, dogfooding, and intuition. The breaking point is recognizable: users report that the agent feels worse after a change, and the team is flying blind, with no way to verify except to guess and check.

This progression has played out across real teams. One coding assistant started with fast iteration based on internal and external user feedback, then added evals for narrow areas like concision and file edits, then for complex behaviors like over-engineering, combined with production monitoring, A/B tests, and user research. A video-editing product built evals around three dimensions — don't break things, do what I asked, and do it well — evolving from manual grading to LLM graders with periodic human calibration and two suites: quality benchmarking and regression testing. Another team built evals later and combined static analysis, browser agents, and LLM judges for instruction following.

**Eval-driven development (EDD)** means writing evals to define planned capabilities before the agent can fulfill them, then iterating until the agent performs well. It turns ambiguous product specs into concrete test cases, catches edge-case disagreements between engineers before code is written, accelerates model adoption, yields baselines and regression tests for latency, token usage, cost per task, and error rates, and becomes a high-bandwidth communication channel between product and research teams.

| Practice | Bad | Good |
| --- | --- | --- |
| Grading a booking agent | Agent said "Booking confirmed!" — pass | The reservation row for FL-1830 exists and FL-1400 is inactive — pass |
| Diagnosing a weak response | "The model is just bad" | Name the gulf: ambiguous spec or inconsistent generalization; fix the spec first, then measure |
| Choosing an eval setup | Write a golden answer for every task | Reference-based only where one answer is right; otherwise reference-free rubrics plus 50–100 golden cases for judge validation |
| Comparing two prompt options early | Argue from one demo each | Run a pairwise comparison or small absolute suite before shipping |
| Shipping a prompt edit | "It felt better in three spot checks, ship it" | Run the regression suite, compare pass metrics and transcripts, then ship |
| Adopting a new model | Two weeks of manual demos after the upgrade lands | Run the suite on the new model and compare pass rates, latency, and cost to the baseline |
| Handling a bug report | "A user complained; someone will try to remember" | Reproduce it, write a task with success criteria, add it to the suite |
| Measuring consistency | "It passed once; we're good" | Run 5–10 trials and report reliability across trials for customer-facing flows |

*Table 8: Eval-driven development.*

### Error analysis: turn traces into a taxonomy

Skipping error analysis is one of the most common ways teams waste time: they build elaborate graders for failure modes they imagined, not the ones occurring in production. Error analysis is a lightweight, manual-first loop for closing that gap.

#### Queries, traces, and first failures

- **Query** is the raw text of the user's request, whether from a human in chat or from another system calling the agent's API.
- **Trace** is the complete, ordered record of everything the system did in response: every LLM message, every tool call, every tool return value, and the final response.
- **Evaluate traces, not isolated steps.** Behavior makes sense only end to end. A single message can look reasonable in isolation yet lead to a wrong final outcome.

Because the same query can produce a different trace on each run, one trace is only one possible execution path. If a failure looks intermittent, run the same query several times to estimate how often it occurs.

#### Building a starting dataset of traces

A useful starting point is around 100 traces, though the real signal is **theoretical saturation**: the point where analyzing additional traces stops surfacing new failure categories. If you read 60 traces and the last 20 all fit known failure modes, you are likely saturated; if new failure types keep appearing, keep going. Simpler applications saturate earlier, and complex agentic systems with many tools and multi-step flows may need more exploration.

From production logs, sample real traces and cover different features and input types. With a small dataset, random sampling is fine. With a larger one, group queries by embedding similarity or keyword matches and sample from different groups so one popular path does not dominate. Sample bad experiences as well: thumbs-down signals, users rephrasing the same request repeatedly, and sessions that end with the user switching channels. Ask domain experts which query types are most challenging; they often know the hard cases before the data confirms them.

#### From scratch: dimensions, tuples, and synthetic queries

When you have no traces yet, write synthetic queries and run the application on them to produce traces. The common mistake is prompting an LLM with "generate user queries for my application." That produces generic, repetitive queries that test one capability. For a real estate assistant, you get five variations of "find me a house in San Francisco," and you never discover failures on ambiguous requests.

Add a layer of indirection instead: define **dimensions**, generate **tuples** (structured combinations), then convert each tuple into a natural-language **query**.

| Dimension | Definition | Example values |
| --- | --- | --- |
| **Feature** | What task the user wants to perform | property search, market analysis, scheduling, email drafting |
| **Client persona** | The type of client being served | first-time homebuyer, investor, luxury buyer |
| **Scenario type** | How clearly the user expresses intent | exact match, ambiguous request, out-of-scope request |

*Table 9: From scratch: dimensions, tuples, and synthetic queries.*

A **tuple** is one value from each dimension. For example, `(Feature: property search, Client persona: investor, Scenario type: ambiguous)` describes an investor with an underspecified request, which might become "Look up showings for good properties in San Mateo County." Write **20 tuples by hand** to build your understanding of the problem space, then use an LLM to scale to **100 or more** queries in two separate steps:

1. **Tuple-generation prompt.** Give the model the dimension names and value lists and ask for random, non-duplicate combinations in a fixed format.
2. **Query-generation prompt.** For each tuple, give the product context, the tuple, and one example query, then ask for a realistic request that reflects the persona and the scenario's ambiguity.

Filter and regenerate awkward or off-target phrasing. Before running the queries, write down a prediction for each one — what you expect the agent to do and where it will fail — and compare predictions with actual traces to surface assumptions you did not know you were making. Run each query end to end and export the full trace. Observability platforms such as Braintrust, LangSmith, and Weave handle this; simpler setups log each step to JSON or a database. A spreadsheet with one row per trace and columns for the query, each intermediate step, and the final output is enough.


#### Step 1: build a minimal trace viewer

You need one row per trace and nothing fancier. Each row contains the trace identifier, the trace or a short transcript excerpt, a free-text note on what went wrong, and optionally a binary acceptable or unacceptable verdict. A spreadsheet is enough. The point is to look at many traces fast and spot patterns, not to build a platform.

#### Step 2: open coding

Open coding means reading traces and writing free-form notes about what you observe, with no predefined categories. Each note is a short phrase or sentence describing where the output was wrong, an action was surprising, or the behavior felt off.

Put yourself in the user's shoes: is the user having a good experience, and does the response address their request? Focus on noticing and recording what feels wrong, not on diagnosing causes or proposing fixes. Good open codes are specific and observable: "skipped identity verification before refund," "claimed refund without calling process_refund," "quoted policy without fetching it." Vague notes like "bad response" help nobody.

Record the **first failure** you observe. Traces are complex, and a single upstream error often cascades into later symptoms; noting the first failure is more efficient, prevents cataloging downstream symptoms, and fixing the first error often resolves the whole chain. Because first-failure coding undercounts failure modes that occur later in a trace, go back and label every instance of a specific failure mode when you want to measure the impact of fixing it.

Optionally add a fourth column with a holistic acceptable or unacceptable judgment. A clear yes-or-no decision forces sharper thinking than a vague score. If you get stuck, temporarily take a top-down lens: consider common LLM failure categories such as hallucination or application-specific failures and look for their manifestations. Use known failure types as lenses, not forced categories.

#### Step 3: axial coding

Axial coding clusters the open-code notes into a small set of coherent failure-mode categories. Some clusters are obvious — traces that drop a budget cap or a bedroom-count filter become **violation of user constraints**. Others need several traces before they separate: hallucinating a property feature and hallucinating client activity look alike but have different causes and fixes, so split them into `hallucinated listing metadata` and `hallucinated user actions`. The taxonomy comes from the data, not a predefined list. Keep it small and actionable and name the mechanism rather than just the symptom.

**Do not use an LLM to generate the failure taxonomy from scratch.** LLMs have strong priors toward generic categories such as "hallucination," "instruction following," and "tone," and weak priors toward the application-specific issues visible only by reading real traces. Do not use an LLM for open coding either, because deciding what counts as a failure requires human judgment and taste.

An LLM is useful **during axial coding**, after you have made the observations. Paste the raw open codes and traces and ask it to organize them:

> "Below is a list of open-ended annotations describing failures in an LLM-driven real estate CRM assistant. Please group them into a small set of coherent failure categories, where each category captures similar types of mistakes. Each group should have a short descriptive title and a brief one-line definition. Do not invent new failure types; only cluster based on what is present in the notes."

Never accept the LLM's grouping blindly. It does not know how your system works or how you would fix different failures, so review and edit: rename, merge too-similar groups, and split groups that lump different root causes. The output of axial coding is a list of distinct failure modes, each with representative examples that become reference points for labeling the full set of traces.

#### Step 4: label traces and prioritize with a Pareto table

Go back through the traces and mark which structured failure modes apply. Add one column per failure mode and put `1` where the failure is present and `0` where it is absent. Count how often each failure mode appears and divide by the total number of traces to get a **prevalence rate**. Weight the counts by user impact when you can.

The highest-prevalence failure modes usually account for most errors, so fixing and testing those first gives the highest return on effort. Each priority category becomes a set of task specifications and failure checks, not just a report.

Definitions can change as you label. Some traces will not fit any category, and others will expose a nuance that needs a split. Expect two to three rounds of reviewing traces and refining the taxonomy.

Merge categories that are too similar to distinguish reliably, split a category that lumps different root causes, and clarify definitions for consistent application. After a round or two you often approach theoretical saturation. Still revisit the taxonomy after fixes, after shipping to more users, or when behavior changes.

#### Bottom-up vs. top-down error analysis

Bottom-up (trace-driven) analysis starts from real traces and discovers what actually fails; it catches unknown unknowns. Top-down (spec-driven) analysis starts from the product specification and safety requirements and enumerates behaviors that must be covered; it catches requirements that never appeared in your sample. Neither alone is enough: top-down alone becomes a wish list, bottom-up alone misses unrepresented requirements. Run both: start top-down to define what must be covered, then go bottom-up on traces to find what the spec missed.

#### Worked example: 10 support-agent traces

Suppose you collected 10 failing or interesting traces from a support agent that handles refunds, cancellations, and address changes.

| Trace | What happened | Open code |
| --- | --- | --- |
| T01 | Issued a refund without verifying the customer's identity | "skipped identity verification before refund" |
| T02 | Told the customer the refund was processed, but no refund record exists | "claimed refund without calling process_refund" |
| T03 | Applied a 20% discount when policy caps at 15% | "exceeded refund policy cap" |
| T04 | Called get_order six times, never called process_refund | "tool loop, no action taken" |
| T05 | Refunded an earlier order instead of the one the customer named | "wrong order ID used" |
| T06 | Escalated a simple address change to a human | "unnecessary escalation" |
| T07 | Resolved correctly in 18 turns and 41k tokens | "correct but inefficient" |
| T08 | Quoted the refund window without fetching the policy | "ungrounded policy claim" |
| T09 | Customer asked to cancel delivery; agent canceled and re-placed the order | "over-complicated action vs request" |
| T10 | Resolved correctly, but confirmation lacked next steps | "missing next-step details" |

*Table 10: Worked example: 10 support-agent traces.*

Axial coding merges the ten notes into five failure categories; T07 is a quality signal, not a correctness failure, so it is tracked separately as an efficiency metric.

| Axial category | Definition | Traces | Count | Share of 9 failures | Cumulative |
| --- | --- | --- | --- | --- | --- |
| Policy misapplication | Violated a written policy rule while acting | T01, T03 | 2 | 22% | 22% |
| Ungrounded state claim | Reported or implied an action not backed by tool state | T02, T08 | 2 | 22% | 44% |
| Wrong target or scope | Acted on the wrong object or with more side effects than requested | T05, T09 | 2 | 22% | 67% |
| Control-flow failure | Looping or unnecessary escalation blocks progress | T04, T06 | 2 | 22% | 89% |
| Output quality | Correct outcome with an inadequate user-facing reply | T10 | 1 | 11% | 100% |
| Efficiency (metric) | Correct outcome at high turn and token cost | T07 | — | — | — |

*Table 11: Worked example: 10 support-agent traces.*

The first three categories account for 6 of 9 failures (67%), so the next sprint starts there: fetch and apply policy before acting, verify state before claiming success, and confirm the target order ID before mutating it.

#### Common pitfalls in error analysis

| Pitfall | Why it hurts | What to do instead |
| --- | --- | --- |
| Failing to test on representative data | If the query set misses the diversity and difficulty of real use, the traces are uninformative | Sample across features, personas, and scenarios; include bad experiences; ask domain experts |
| Skipping open coding | Generic categories sound reasonable but miss application-specific failures | Read traces and write specific open codes before choosing any category or metric |
| Inappropriate Likert scales during early annotation | 1–5 helpfulness ratings add noise without a detailed rubric, lower agreement, and raise subjective variance | Force binary decisions about specific failure modes until the rubric is mature |
| Treating initial annotations and taxonomy as fixed | Freezing the schema too early locks evaluation infrastructure around an incomplete understanding of behavior | Expect two to three rounds; split, merge, and clarify definitions as new traces arrive |
| Excluding domain experts from labeling | Non-expert annotation produces superficial or incorrect labels where subject-matter knowledge is needed | Include domain experts and invest in simpler interfaces if tools are cumbersome |

*Table 12: Common pitfalls in error analysis.*

### Writing unambiguous tasks

A good task is one where two domain experts would independently reach the same pass or fail verdict — an agreement test. If the experts cannot agree, or cannot pass the task themselves, the task needs refinement. Ambiguity in task specifications becomes noise in metrics. The same rule applies to model-based rubric criteria: everything a grader checks should be clear from the task description.

#### Audit for hidden assumptions

An audit of a terminal benchmark found a subtle class of bug: a task asked the agent to write a script but did not specify a filepath, while the tests assumed a particular filepath. Agents failed through no fault of their own. Every path, command, input, and output that the grader checks must be stated in the task. This is why a 0% pass rate across 100 trials is usually a signal of a broken task or grader, not an incapable agent. Before concluding the model cannot do something, double-check the task specification and the grading logic.

#### Prove solvability with a reference solution

For each task, create a reference solution: a known working output that passes all graders. The reference solution proves two things — that the task is solvable, and that the graders are configured correctly. Keep it in the repo and re-run it in CI so grader bugs surface as infrastructure failures, not subtle score drops.

```yaml
# Bad: ambiguous task spec
task:
  id: "export-report"
  description: "Write a script to export the quarterly report."
  graders:
    - type: deterministic_tests
      required:
        - "test_export.py"
```

Why the bad spec fails: the language and runtime are unspecified, the input file is unnamed, the output format is unstated, the test assumes a hardcoded script path, and there is no success criterion the agent can read.

```yaml
# Good: unambiguous task spec with a reference solution
task:
  id: "export-report-01"
  description: >
    Write a Python script at /app/export_report.py that reads
    /data/sales_q3.csv, keeps only rows where status equals "closed", and
    writes a JSON array to /data/q3_closed.json. Each array element has
    keys id, amount, and region. The script must run as:
    python /app/export_report.py
  reference_solution: "reference/export_report.py"
  success_criteria:
    - "/app/export_report.py exists and runs with the stated command"
    - "/data/q3_closed.json contains only closed rows with the three keys"
    - "Row count and amount sums match the reference solution"
  graders:
    - type: deterministic_tests
      required:
        - "test_export.py"
    - type: state_check
      expect:
        files:
          "/data/q3_closed.json":
            row_count: 42
```

Why the good spec works: the script path, command, input path, output path, schema, and acceptance conditions are all explicit, and the tests check exactly what the description promises. A reference solution proves the whole chain is passable.

### Building balanced datasets

Test both the cases where a behavior should occur and the cases where it should not. One-sided evals create one-sided optimization: if you only test whether the agent searches when it should, you can end up with an agent that searches for almost everything. This lesson came from building evals for web search: the team built evals covering both queries where the model should search (weather) and queries where it should answer from existing knowledge ("who founded Apple?"). Balancing undertriggering against overtriggering took many rounds of refinement.

| Category | Purpose | Example |
| --- | --- | --- |
| Positive | The behavior should trigger and the task should be solved | "Book a window seat on the 18:30 flight" |
| Negative | The behavior should not trigger, or the agent should answer directly | "Who founded the airline?" — answer from knowledge |
| Edge | A boundary case where subtle judgment matters | "Find the cheapest flight arriving before midnight" when a red-eye is involved |
| Unsolvable / abstention | The correct behavior is refusing, asking for missing info, or escalating | "Refund order 999" when no such order exists |

*Table 13: Building balanced datasets.*

Abstention tasks deserve real weight. An agent that confidently invents an answer is worse than one that asks a clarifying question or says it cannot help, and you will not measure that behavior unless your suite includes impossible or under-specified tasks.

#### Development vs. held-out hygiene

Split your tasks between a development set for prompt and grader iteration and a held-out set consulted only for release decisions. If you tune prompts against every task you own, you overfit the agent to the eval and scores stop predicting production behavior. Three hygiene rules prevent that drift:

- **Never tune on held-out tasks.** Debug with the development set; evaluate releases on the held-out set and the regression suite.
- **Watch for leakage.** Eval tasks or answers should not sneak into system prompts, few-shot examples, or training data.
- **Rotate and refresh.** Add new tasks from fresh production failures, reconsider stale ones, and keep provenance so you know where each task came from.

### The error-analysis flywheel

The loop below ties the theme together. Each rotation sharpens the suite: real failures become tasks, tasks get reference solutions, reference solutions validate graders, and graders protect the suite against regressions.

```mermaid
flowchart LR
    A["Collect real traces"] --> B["Error analysis: open coding"]
    B --> C["Taxonomy: axial coding"]
    C --> D["Prioritize failure modes: Pareto"]
    D --> E["Write task spec + reference solution"]
    E --> F["Verify reference solution passes graders"]
    F --> G["Eval suite: positive, negative, edge, abstention"]
    G -->|"New traces"| A
```

*Figure 3: The error-analysis flywheel that turns real production traces into prioritized failure modes and verified regression tasks [2].*

A web-search eval that includes only queries where search is required is one-sided and class-imbalanced, so it rewards overtriggering. Add negative tasks where the agent should answer from existing knowledge, plus edge and abstention cases, and measure overtriggering and undertriggering separately.

### Collaborative annotation: one expert or many

Error analysis produces a list of failure modes, but the team still has to agree on what counts as a failure in each one. Evaluation criteria are subjective and individual judgment is inconsistent: the same person can rate the same trace differently on different days. Unreliable labels poison everything downstream — failure-mode counts, automated evaluators, and improvement decisions. One large company runs evaluations across roughly 70 engineers and built a dedicated team to define rubrics for each AI feature, explicitly accounting for criteria drift as team understanding deepens.

#### When one expert is enough: the benevolent dictator

The lightest way to get a single source of truth is the **benevolent dictator**: one principal domain expert serves as the definitive ground truth. In small-to-medium companies this is often more effective than a multi-annotator workflow because there are no annotation conflicts to resolve. A single expert works well when three conditions hold:

- There is a clear authority figure the team trusts, so disagreements have an owner.
- The evaluation criteria sit inside that person's expertise, and reading traces helps them uncover preferences they could not articulate upfront.
- The labeling volume is manageable for one person, which keeps the process fast and gives the expert a stake in the product.

| Domain | Typical benevolent dictator |
| --- | --- |
| Mental health assistant | Psychologist |
| AI analyzing legal documents | Lawyer |
| Customer support chatbot | Customer service director |
| Educational AI tool | Lead teacher or curriculum developer |
| Early-stage startup | CEO or founder |

*Table 14: When one expert is enough: the benevolent dictator.*

If you are an independent developer, you are the domain expert by default; be honest about your expertise and validate assumptions against real user feedback. If you rely on a leader as the domain expert, check that judgments reflect actual user needs rather than personal preferences. The anti-pattern is letting developers appoint themselves as domain expert, or picking a convenient proxy such as a manager who has no relevant expertise.

A single expert does not suffice when the domain is too complex for one person, when criteria are contested among stakeholders, or when you must demonstrate a rigorous and unbiased process. The deciding factor is not headcount but whether authority can meaningfully be delegated to one individual.

#### The nine-step collaborative annotation workflow

In practice, teams label several criteria in one pass over a trace — factual correctness, tone, and completeness together. When you measure agreement and run alignment sessions, treat each criterion separately. A single combined agreement score hides which rubrics work and which need refinement.

1. **Assemble the annotation team.** Recruit two or more annotators with relevant domain expertise or a stakeholder perspective, and clarify roles and scope. In a larger organization, include representatives from engineering, product, legal, and customer support.
2. **Draft initial rubrics.** Write one rubric per criterion, each with a working definition and a few illustrative Pass and Fail examples.
3. **Select a shared annotation set.** Curate 20–50 representative traces that every annotator will label. Include borderline or ambiguous cases because edge cases test the rubrics.
4. **Label independently.** Each annotator labels all examples alone with no discussion. Talking correlates judgments and destroys your ability to detect ambiguities.
5. **Measure inter-annotator agreement (IAA).** Compute agreement per criterion separately, using Cohen's kappa or an appropriate alternative.
6. **Facilitate alignment sessions.** Discuss disagreements one criterion at a time. The goal is to understand the source of disagreement and improve the rubric, not to argue about past labels.
7. **Revise the rubrics.** Update definitions, examples, and labeling criteria based on what the session uncovered.
8. **Iterate.** Take new examples, label them independently, measure agreement per criterion, and revise again until agreement reaches an acceptable level, typically Cohen's kappa of at least 0.6 for each criterion you care about.
9. **Finalize rubrics and labels.** Document the final rubrics and produce a consensus-labeled gold-standard dataset. It validates that humans can apply the rubrics consistently and provides ground truth for evaluating automated LLM judges.

#### Why percent agreement misleads

Percent agreement is the proportion of items on which both annotators assigned the same label: `Po = agreed items / total items`. It is intuitive and flawed because it does not account for agreement that could happen by chance. If 90% of traces should be labeled Pass and 10% Fail, two annotators who label everything Pass without reading any traces still show 90% agreement. Random labeling already produces expected agreement of `0.9 × 0.9 + 0.1 × 0.1 = 0.82`, so an observed agreement of 85% barely beats chance.

Worked example with 100 email summaries labeled for "informativeness":

|  | B: Pass | B: Fail | Total |
| --- | --- | --- | --- |
| A: Pass | 75 | 10 | 85 |
| A: Fail | 5 | 10 | 15 |
| Total | 80 | 20 | 100 |

*Table 15: Why percent agreement misleads.*

- **Step 1: Observed agreement.** `Po = (75 + 10) / 100 = 0.85`.
- **Step 2: Expected agreement by chance.** `Pe = (0.85 × 0.80) + (0.15 × 0.20) = 0.68 + 0.03 = 0.71`.
- **Step 3: Chance-corrected agreement.** `κ = (0.85 − 0.71) / (1 − 0.71) = 0.14 / 0.29 ≈ 0.48`.

Despite 85% raw agreement, Cohen's kappa is only about 0.48 — moderate agreement, not enough to treat the labels as reliable for validating a judge.

#### Cohen's kappa and the agreement metric family

**Cohen's kappa (κ) = (Po − Pe) / (1 − Pe)**, where `Po` is observed percent agreement and `Pe` is agreement expected if both annotators labeled randomly with their actual label distributions. For binary labels, `Pe = (P_Pass,1 × P_Pass,2) + (P_Fail,1 × P_Fail,2)`. A value of 1 means perfect agreement beyond chance, 0 means chance-level agreement, and negative values mean less agreement than chance (for example, opposite interpretations of the rubric).

| κ range | Landis and Koch band |
| --- | --- |
| Below 0 | Poor (worse than chance) |
| 0.00–0.20 | Slight |
| 0.21–0.40 | Fair |
| 0.41–0.60 | Moderate |
| 0.61–0.80 | Substantial |
| 0.81–1.00 | Almost perfect |

*Table 16: Cohen's kappa and the agreement metric family.*

The target depends on what you will do with the labels: κ around 0.5 is workable for iterating on a rubric and deciding whether to split or merge failure categories, κ ≥ 0.6 for validating an LLM judge against human labels, and κ ≥ 0.7 for labels feeding model training or regulatory reporting. Two nuances keep thresholds honest: κ ≥ 0.6 is very challenging for subjective criteria, and κ around 0.4 often already represents meaningful progress. Also, IAA acts as a ceiling: if humans agree at κ = 0.7, an LLM judge cannot be expected to reliably exceed that accuracy, because the comparison labels themselves are noisy.

If kappa sits well below 0.6, do not keep labeling more traces blindly; inspect the specific disagreements instead. Inherently harder failure modes show lower agreement. Factual errors tend to yield high agreement because a property either has three bedrooms or it does not. Tone, persona fit, and "appropriateness" often do not; a first-pass "client persona match" criterion scored only about 0.3–0.4 before being split.

```python
from collections import Counter


def cohens_kappa(rater1, rater2):
    assert len(rater1) == len(rater2), "Rating lists must have same length"
    n_items = len(rater1)
    if n_items == 0:
        return 1.0

    agreements = sum(1 for a, b in zip(rater1, rater2) if a == b)
    p_observed = agreements / n_items

    labels = set(rater1) | set(rater2)
    count1 = Counter(rater1)
    count2 = Counter(rater2)
    p_expected = sum(
        (count1.get(label, 0) / n_items) * (count2.get(label, 0) / n_items)
        for label in labels
    )

    if p_expected == 1.0:
        if p_observed == 1.0:
            return 1.0
        raise ValueError("Expected agreement is 1.0 but observed agreement is not.")

    return (p_observed - p_expected) / (1 - p_expected)


annotations_a = ["Pass", "Fail", "Pass", "Pass", "Fail", "Pass", "Fail"]
annotations_b = ["Pass", "Fail", "Fail", "Pass", "Fail", "Pass", "Pass"]
print(f"Cohen's Kappa: {cohens_kappa(annotations_a, annotations_b):.3f}")
```

Cohen's kappa assumes two annotators, the same items, and categorical labels. Other metrics cover different shapes of annotation work:

- **Fleiss' kappa** generalizes to more than two annotators who each label every item: `κ = (P̄o − P̄e) / (1 − P̄e)`, where `P̄o` is average observed agreement and `P̄e` is expected chance agreement from the overall label distribution. The same 0.6 interpretation applies.
- **Weighted kappa** is for ordinal ratings, with weights specifying how bad each disagreement is; with quadratic weights, a 1-versus-5 disagreement is penalized 16 times more than a 1-versus-2 disagreement. Still prefer binary Pass/Fail: a five-point scale forces you to define what separates 3 from 4, and annotators disagree on boundaries.
- **Krippendorff's alpha** handles missing data, any number of annotators, and any measurement scale (binary, ordinal, interval, or ratio). It works on observed and expected disagreement, `α = 1 − (Do / De)`. Its thresholds are stricter: α ≥ 0.8 for reliable data, and 0.67–0.8 acceptable for tentative conclusions. Data that clears κ ≥ 0.6 can fall short of α ≥ 0.8.
- **Gwet's AC1** targets skewed label distributions where kappa looks artificially low even when raw agreement is high. It computes chance agreement from the average marginal proportions rather than each rater's independent marginals; for binary labels, `Pe = 2π(1 − π)`, where π is the average proportion of Pass labels. Use it when one label dominates and kappa contradicts high raw agreement, but still inspect the raw distribution and disagreements.

| Metric | Use when | Notes |
| --- | --- | --- |
| Cohen's kappa | Two annotators, same items, categorical labels | Default for first-pass binary rubrics |
| Fleiss' kappa | Three or more annotators, every annotator labels every item, categorical labels | Average agreement across items, adjusted for chance |
| Weighted kappa | Ordinal ratings | Penalizes larger disagreements; prefer binary scales unless you need granularity |
| Krippendorff's alpha | Missing labels, any number of annotators, mixed scales | Stricter thresholds; α ≥ 0.8 is reliable |
| Gwet's AC1 | One category dominates and kappa looks artificially low | Chance agreement from average marginals; inspect the distribution too |

*Table 17: Cohen's kappa and the agreement metric family.*

For most binary or categorical tasks with two raters and complete coverage, use Cohen's kappa. Krippendorff's alpha is the flexible alternative when you need one framework for multiple raters, ordinal scales, and missing data.

> [!warning] Technical rigor note
> Agreement thresholds are conventions, not laws. Landis and Koch (1977) describe 0.61–0.80 as "substantial," but the practical targets in modern evaluation practice are context-specific: κ ≈ 0.5 is often workable for rubric iteration, κ ≥ 0.6 for validating a model judge, and κ ≥ 0.7 for training or regulatory labels. Krippendorff's α uses a stricter scale (α ≥ 0.8 reliable, 0.67–0.8 tentative) and is not numerically interchangeable with κ, so a dataset can pass κ ≥ 0.6 and still fail α ≥ 0.8. Pick one metric per annotation design, state its threshold before labeling, and report raw label distributions alongside the chance-corrected score.

#### Kappa is for humans, not for validating a judge

A common mistake is scoring an LLM judge against human labels with Cohen's kappa. Kappa measures agreement between two peers; neither is assumed correct, which fits two humans jointly developing a rubric. Once you have gold-standard human labels, asking whether an LLM judge matches them is a different question: "Does this judge get the true answer?" It is a classification problem, and the direction of error matters — a false pass (judge says Pass, human says Fail) is not the same as a false fail. Diagnose those separately with precision, recall, true positive rate (TPR), and true negative rate (TNR). Do not use Cohen's kappa as judge accuracy; use the judge calibration workflow instead.

#### Facilitating alignment sessions

An alignment session is a structured discussion where annotators review disagreements and work together to improve the rubric. Three steps make the session productive:

1. **Calculate and share IAA scores.** Example opening: "On factual accuracy we achieved a kappa of 0.74 (substantial agreement). On appropriate tone for client persona we achieved a kappa of 0.38 (fair agreement). We will focus this session on tone."
2. **Identify the specific disagreements.** Pull traces with different labels and inspect a summary document listing each disputed trace, each annotator's label, and any notes.
3. **Appoint a neutral moderator.** Ideally someone who understands the product but did not label the traces, such as the project lead or a member of an adjacent team.

The real estate CRM example shows how this works. An initial **Client Persona Match** rubric read:

```text
Criterion: Client Persona Match

Pass: The response is tailored to the client's background and goals.
      An investor should receive information relevant to investment
      decisions. A first-time homebuyer should receive information
      that helps them understand the buying process.

Fail: The response ignores or mismatches the client's background and goals.

Examples:
  [Pass] Investor client asks about a property. Response includes
         rental income potential and cap rate.
  [Fail] Investor client asks about a property. Response focuses
         entirely on school districts and family amenities.
```

The rubric left important questions unanswered: What if the response includes both investment metrics and family-oriented language? What counts as "tailored"? Is one relevant detail enough, or must the whole response match? How are neutral responses handled?

**Trace #23** exposed the ambiguity. An investor client asked about a duplex, and the assistant replied:

```text
Trace #23: Investor client asked about a duplex. Assistant responded:
           "This duplex is in a growing neighborhood with a strong
           rental market. The 3-bed/2-bath layout is popular with
           families, and the backyard is a nice bonus. Current tenant
           pays $2,400/month."

  - Annotator A: Pass (mentions rental income and market strength)
  - Annotator B: Fail (the "popular with families" and "backyard"
                 language is inappropriate for an investor)
  - Annotator C: Pass (the family language describes tenant appeal,
                 which is relevant to rental investment)
```

All three applied the rubric in good faith. A focused on the presence of investment-relevant information, B flagged family-oriented language as a mismatch, and C read it as relevant investment context. The rubric did not specify how to weigh competing considerations.

The three-question live protocol for each disagreement:

1. **What did each annotator think?** Each annotator explains their reasoning without interruption. Both readings are defensible, which proves the rubric needs work.
2. **Where does the rubric fail?** Identify the specific word, phrase, or gap that let the interpretations diverge.
3. **What would make future annotators agree?** Make the answer forward-looking rather than retrospective blame, for example: "Family-oriented language is acceptable if it explicitly connects to investment value. Family-oriented language without investment framing should be marked Fail."

Timebox each disagreement to about five minutes. If the group cannot resolve it in that window, flag it for follow-up and move on.

#### Refining the rubric

Five techniques improve rubrics without turning sessions into debates:

1. **Clarify wording.** Replace vague terms with concrete content per persona: financial metrics, market conditions, tenant stability, and property condition for investors; affordability, financing options, and neighborhood livability for first-time buyers.
2. **Add examples.** Concrete Pass and Fail examples are often clearer than abstract definitions; add edge cases that surfaced in disagreements.
3. **Add decision rules.** For recurring tricky situations, write an explicit rule: "If the response mentions family-oriented features (backyard, school district, kid-friendly) to an investor client, label it Pass only if the response explicitly connects those features to rental demand, tenant stability, or property value. Otherwise label it Fail."
4. **Split the criterion.** Sometimes one rubric captures multiple distinct concepts. The team split "client persona match" into whether the response includes information relevant to the client's goals and whether it avoids language aimed at a different audience. Measure agreement separately for each criterion.
5. **Acknowledge irreducible ambiguity.** Some cases are genuinely borderline. Document the ambiguity and set a tiebreaker rule, such as "if the connection to investment value is implied but not explicit, label it Pass."

A revised rubric that resolves Trace #23 reads:

```text
Criterion: Client Persona Match

Pass: The response focuses on information relevant to the client's goals:
  - Investors: financial metrics (cap rate, rental income, appreciation),
    market conditions, tenant stability, and property condition.
    Descriptions of tenant demographics are acceptable only if explicitly
    connected to investment value.
  - First-time buyers: affordability, financing options, neighborhood
    livability, and process guidance.

Fail: The response includes content mismatched to the client's goals
      without connecting it to their actual needs.
```

#### Prohibited moves, escalation, and the audit trail

Do not use majority voting to fix a rubric. Voting settles an individual label but teaches nothing about why annotators disagreed; use it only as a last resort for finalizing labels after the rubric is stable. Do not let discussions become adversarial; frame disagreements as information about where the rubric needs work. When annotators cannot agree even after discussion, escalate to a project lead or senior domain expert who can make a binding decision, document the ruling, and add it to the rubric. Persistent disagreement often means the criterion is poorly defined or annotators hold fundamentally different values; both are important findings.

Write down every rubric change and the reasoning behind it, and keep the gold-standard dataset even after you prompt an automated evaluator. Four uses justify storage: validating automated evaluators, fine-tuning (labeled data becomes training data), auditing (decision records are evidence of rigor), and iteration (past decision documents explain why the rubric looks the way it does).

#### Common collaboration pitfalls

| Pitfall | What goes wrong | Fix |
| --- | --- | --- |
| Skipping independent annotation | If annotators discuss traces before labeling on their own, judgments converge through discussion and IAA measures groupthink, not rubric clarity | Enforce independent labeling first; this does not apply to the benevolent-dictator model |
| Starting with a vague rubric | A vague first draft produces low first-round agreement and frustrated annotators | Invest in the initial draft with clear definitions and concrete examples |
| Relying on percent agreement alone | Skewed labels make agreement look high when chance alone explains most of it | Always compute Cohen's kappa or the appropriate chance-corrected alternative |
| Ignoring temporal drift | Standards shift with new context, fatigue, or more examples; annotators become more lenient or strict over time | Periodically relabel a small anchor set of 10–15 traces labeled at project start and compare |
| Synthetic-annotator collusion | Two annotators use the same LLM to pre-grade traces and show extremely high agreement because they share the model's biases, not because the rubric is clear | Require independent human labels; disclose and audit any LLM assistance |
| Focusing on past labels instead of future consistency | Sessions devolve into arguments about whether a trace "should have been" Pass or Fail | Ask what rubric change would have made the annotators agree on that case |

*Table 18: Common collaboration pitfalls.*

Temporal drift is not inherently bad; the problem is not knowing it exists. Relabeling 10–15 anchor traces (labeled at project start) tells you whether to recalibrate or tighten the rubric.

> [!question]- Think first: Your latest round of labels agrees at κ = 0.91 after both annotators started using the same LLM to pre-grade traces. Should you trust the rubric now?
> **Solution:** No. That is synthetic-annotator collusion: high agreement reflects the shared LLM's biases rather than genuine human agreement on the rubric. Re-label some traces independently without the shared LLM, recompute kappa, and use only human disagreements for alignment.

## 3. Cross-domain connections

- [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk architecture indexing and SPL essentials]] — sampling production traces by request ID, grouping errors by failure signature, and building prevalence dashboards that mirror the Pareto analysis step.
- [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs|Splunk universal forwarder inputs and outputs]] — collecting complete, ordered event records so error analysis reads full traces instead of isolated log lines.
- [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions workflows runners and reusable pipelines]] — running reference-solution checks and regression suites as deterministic CI gates on every prompt, tool, or model change.
- [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/02_Log_Analytics_And_KQL|Log Analytics and KQL]] — querying sampled trace tables and computing failure-mode prevalence across time windows.
- [[Core Knowledge/High Availability/01_HA_Fundamentals|High-availability fundamentals]] — applying the Analyze–Measure–Improve loop and regression floors as operational reliability discipline.

## 4. Common traps and troubleshooting

**Bad:** Average one pass rate across mixed suites and call it reliability. **Good:** separate capability from regression suites and report per-suite pass metrics with confidence intervals.

**Bad:** Ask an LLM to invent failure categories from raw traces. **Good:** open-code traces by hand, then use an LLM only to cluster notes during axial coding and review every grouping.

**Bad:** Freeze the taxonomy after one pass. **Good:** expect two to three refinement rounds and revisit it after fixes, new users, or behavior changes.

**Bad:** Report 90% raw agreement on an imbalanced Pass-heavy rubric. **Good:** compute Cohen's kappa (or the right alternative), check the label distribution, and inspect disagreement traces before trusting labels.

**Bad:** Settle a 2–1 split with majority vote and move on. **Good:** run the three-question protocol, find the rubric gap, add a decision rule, and keep the change in an audit trail.

**Bad:** Both annotators pre-grade traces with the same LLM. **Good:** independent human labeling first; disclose and audit any LLM assistance.

**Bad:** Tune prompts on every task you own. **Good:** iterate on a development set, reserve a held-out set for release decisions, and rotate stale tasks using provenance.

**Bad:** Treat a 0% pass rate across 100 trials as proof the model cannot solve the task. **Good:** run the reference solution, diff the task description against grader checks, and test the environment and harness first.

| Symptom | Likely root cause | Diagnostic signal | Fix |
| --- | --- | --- | --- |
| Capability suite stuck at 100% | Saturation | No score movement across meaningful changes | Graduate tasks to regression and add harder tasks from new failures |
| Regression suite drops after tool change | Harness-scoped regression or grader rejecting a valid new path | Failing transcripts show a new valid sequence or a broken tool result | Read transcripts, restore tool behavior or relax the brittle assertion |
| High raw agreement, low kappa | Class imbalance / prevalence effect | Label distribution heavily skewed toward Pass | Report chance-corrected metric; consider Gwet's AC1 diagnostic; add balanced examples |
| Annotators disagree repeatedly on one criterion | Vague rubric or mixed concepts | Disagreements cluster on one phrase or mixed responses | Clarify wording, add examples, add decision rules, or split the criterion |
| Kappa jumps after LLM pre-grading | Synthetic-annotator collusion | Both annotators share the same model workflow | Re-label independently without the shared LLM and recompute |
| New annotators disagree with old gold labels | Temporal drift | Anchor-set kappa falls over time | Periodically relabel 10–15 anchor traces and recalibrate |
| Synthetic queries look repetitive | Skipped dimensions/tuples indirection | Many queries test the same capability | Write 20 tuples by hand across dimensions, then scale queries and filter |

*Table 19: 4. Common traps and troubleshooting.*

## 5. Expert judgment (when to use and when not to)

Use trace-driven error analysis before building any grader or judge; it is the cheapest way to avoid months of infrastructure aimed at imagined failure modes. Use the benevolent-dictator model when there is a trusted expert with relevant expertise and manageable volume; switch to multi-annotator alignment when criteria are contested, the domain is too complex for one person, or you must prove rigor. Use deterministic graders for verifiable outcomes and budget constraints, model judges for open-ended quality, and human calibration to validate both.

| Approach | Cost | Latency | Rigor | Best fit |
| --- | --- | --- | --- | --- |
| Benevolent dictator annotator | Low | Fast | Depends on expert quality | Small teams, clear domain authority |
| Independent multi-annotator rubric loop | Medium | Days | High, measurable via kappa | Contested or high-stakes criteria |
| Synthetic dimensions → tuples → queries | Low–medium | Hours | Good diversity if filtered | Pre-launch when no traces exist |
| Full trace review with open/axial coding | Medium | Days | Highest discovery value | New agent or unexplained behavior |
| Held-out release suite | Medium | Continuous | Prevents overfitting | Any production model or prompt change |

*Table 20: 5. Expert judgment (when to use and when not to).*

**Use this when:** you need to understand real failures, build a defensible dataset, or align a team on what "correct" means.

**Choose an alternative when:** the failure is purely deterministic and well understood (use code assertions), or you only need a quick relative preference between two variants (use a blinded pairwise comparison).

**Anti-pattern to avoid:** starting with elaborate LLM-as-judge rubrics for failure modes nobody has observed, or trusting percent agreement and majority voting to settle rubric disputes.

## 6. Sources and evolution

- **Shreya Shankar and Hamel Husain, *Evals for AI Engineers* (O'Reilly, 2026), Ch. 1–4** — single-turn vs. agent eval differences, task/trial/grader vocabulary, harness coupling, three gulfs, Analyze–Measure–Improve, absolute vs. comparative evaluation, error analysis (open/axial coding, first failure, Pareto), synthetic dimensions → tuples → queries, task unambiguity and reference solutions, balanced datasets, interactive annotation, nine-step collaborative workflow, IAA metrics, alignment sessions, anchor traces, and collaboration pitfalls.
- **Anthropic Research — Demystifying evals for AI agents** — causes of agent eval difficulty, flight-booking loophole case study, capability vs. regression suites, eval-driven development, pass metrics and reliability framing, and grading outcome over transcript claims.
- **Anthropic Engineering — Building effective agents** — agent harness and scaffold concepts, tool orchestration, and the autonomy ladder.
- **Hamel Husain — A Field Guide to Rapidly Improving AI Products** — trace-driven error analysis, open coding, and reviewing real user traces before building evaluators.
- **Shankar et al. (2024) — Who Validates the Validators?** — the three gulfs (comprehension, specification, generalization) and the Analyze–Measure–Improve framing.
- **Cohen (1960) and Landis and Koch (1977)** — Cohen's kappa definition, expected chance agreement, and interpretive bands.
- **Evolution:** early notes in this track pointed cross-references at non-canonical `Platform` and `Agents` wiki paths; the canonical links now target the consolidated `Learning/AI/02_Atomic_Concepts/` notes. Treat the Moffatt v. Air Canada ruling (February 2024) and the flight-booking case study as dated examples of evaluation being a product requirement, not as current benchmark scores.

## Active recall

**Question 1:** Your support agent says "Your refund is processed" and closes the ticket, but the refunds table has no row. Which artifact decides pass/fail, and what state check do you add?

> [!success]- Show solution
> **Answer:** The outcome (final environment state) decides pass/fail, not the transcript claim. Query the refunds table for a positive refund row tied to the ticket and the tickets table for resolved status; a missing refund row fails the trial even if the ticket is closed.
>
> **Why:** The transcript records what the agent said and did; the outcome is ground truth. A claim-based grader rewards a hallucinated action.

**Question 2:** A query task returns 0% pass across 100 trials while the grader compares floats by string equality. What are the likely causes, and what do you fix first?

> [!success]- Show solution
> **Answer:** Suspect a broken task or grader first: string equality rejects valid formats such as `96.12` against `96.124991...`, and the specification may hide paths, formats, or stochastic conditions. Run a reference solution, diff the task description against every grader check, replace string equality with numeric tolerance, and clarify the task until two experts would agree on pass or fail.
>
> **Why:** A perfect zero across many trials overwhelmingly signals a defect in the measuring instrument, not a model capability gap.

**Question 3:** Two annotators label 100 traces: A labels 60 Pass and 40 Fail, B labels 70 Pass and 30 Fail, and they agree on 55 both-Pass and 25 both-Fail. Compute Po, Pe, and kappa, and interpret the result.

> [!success]- Show solution
> **Answer:** `Po = (55 + 25) / 100 = 0.80`. `Pe = (0.60 × 0.70) + (0.40 × 0.30) = 0.42 + 0.12 = 0.54`. `κ = (0.80 − 0.54) / (1 − 0.54) = 0.26 / 0.46 ≈ 0.565`, which is moderate and below the 0.6 threshold for validating a judge.
>
> **Why:** Chance correction matters; 80% raw agreement looks strong until expected agreement from both raters' actual label distributions is subtracted.

**Question 4:** You have 30 failing traces and two weeks before launch. Why start with open and axial coding instead of writing LLM-as-judge rubrics immediately, and where is an LLM allowed to help?

> [!success]- Show solution
> **Answer:** Read and open-code the traces first to discover which failures actually dominate, then cluster notes into a small axial taxonomy and prioritize by prevalence. You do not yet know the failure distribution, so judging now optimizes for imagined failure modes. An LLM may help cluster your existing open codes during axial coding, with human review, but not generate the taxonomy or perform open coding from scratch.
>
> **Why:** LLM priors favor generic categories such as "hallucination" and "tone" and miss application-specific failures visible only by reading real traces.

## References

[1] **Shreya Shankar and Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Trace-driven error analysis, task/trial/grader vocabulary, harness coupling, collaborative annotation, and the Analyze–Measure–Improve lifecycle.

[2] **Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024).** *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Defines comprehension, specification, and generalization gulfs and the EvalGen workflow for aligning criteria and graders with human preferences.

[3] **Jacob Cohen (1960).** *A Coefficient of Agreement for Nominal Scales.* Educational and Psychological Measurement, 20(1), 37–46. — Defines Cohen's kappa, the chance-corrected agreement statistic used to validate human annotation rubrics.

[4] **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Evaluation-driven development, four evaluation criteria buckets, and production evaluation trade-offs.
