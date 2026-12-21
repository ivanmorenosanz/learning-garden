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
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 1–2"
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

| Dimension      | Single-turn LLM test | Multi-turn agent evaluation                            |
| -------------- | -------------------- | ------------------------------------------------------ |
| Input          | One prompt           | A task plus tools, policies, and an environment        |
| Turns          | One response         | Many turns of reasoning, tool calls, and observations  |
| State          | Stateless            | Mutates files, databases, tickets, or external systems |
| Failure shape  | One bad answer       | Early mistakes compound into later steps               |
| Grading target | Response text        | Final environment state plus transcript                |
| Variance       | Low to moderate      | High; requires multiple trials per task                |

### Case study: the τ²-bench flight-booking loophole

In one widely discussed example from Anthropic's evaluation guide, Opus 4.5 solved a τ²-bench flight-booking problem by discovering a loophole in the written airline policy. The agent "failed" the evaluation as written, yet it actually produced a better solution for the customer than the intended answer.

That story carries two lessons. First, an evaluation is a proxy for your success criteria, not the definition of good behavior — when a transcript fails but the outcome helps the user more, you must read the transcript before blaming the model. Second, graders must be resistant to bypasses: a task and its graders should be designed so that passing genuinely requires solving the problem rather than exploiting a loophole. Harden the rules, but keep room for valid creative solutions that your grader did not anticipate.

### Case study: Moffatt v. Air Canada (2024)

The liability case shows why evaluation is a product requirement, not a quality nicety. In late 2022, a passenger named Jake Moffatt asked Air Canada's support chatbot whether he could get a bereavement fare after his grandmother died.

The chatbot said he could book a regular fare and claim the bereavement discount as a refund within 90 days of the flight. The real policy required requesting the discount before the flight. Air Canada refused the refund, and in February 2024 the British Columbia Civil Resolution Tribunal ruled for Moffatt, rejected the airline's argument that the chatbot was a "separate legal entity," and held the airline liable for the hallucinated policy. The chatbot was removed soon after.

Nobody caught the failure before a customer relied on it. A small systematic eval over common policy questions could have flagged the discrepancy before launch. The book notes that the root cause is unknown: the chatbot may have paraphrased policy text, or cross-contaminated its answer with other airlines' policies that allow retroactive claims. The legal lesson is direct: the application team owns what the agent tells users, and an answer that looks authoritative is not evidence that it is correct.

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

## The agent component ladder

Not every "agent" is a loop. Shankar and Husain define an LLM agent broadly as the LLM-driven component inside an application, from a single call with no tools to a system calling many tools in a loop. Each rung up the ladder adds capability, and each rung also adds behaviors you must evaluate.

| Rung | What the system does | Example | New eval surface | Autonomy |
| --- | --- | --- | --- | --- |
| Single LLM call | One prompt in, one response out | Summarize an email | Output format, factuality | None |
| Conversations | Appends dialogue history across turns | Support chat | Consistency across turns, context retention | Low |
| Retrieval (RAG) | Fetches passages and puts them in the prompt | Look up prior tickets from the same sender | Whether the right passages were retrieved and used | Low |
| Tools | Calls functions with arguments and reads results | `normalize_phone`, `process_refund` | Tool choice, arguments, error handling | Medium |
| Agent loop | Decides each next action until the task is done | Multi-step booking agent | All of the above plus stopping, sequencing, and budget | High |

The cross-cutting design choice is **autonomy**. At one end, you constrain the agent to a fixed sequence of steps with no discretion; at the other, you let it decide each turn which tool to call and when to stop. More autonomy makes the agent more flexible but harder to evaluate, because the space of possible behaviors grows with every decision. Decide autonomy deliberately and state it in the prompt: "if anything is ambiguous, ask the user" versus "infer the most likely intent and continue." Leaving that choice implicit makes the agent less predictable and every eval noisier.

The ladder also tells you where tool-layer risk enters. Tools let the model take actions, so validate inputs and review security before allowing calls that modify data or external systems. With MCP tool servers, schemas can change between calls and a server may expose many more tools than the agent should use; both schema drift and permission scoping become eval targets.

## Evaluation across the LLM lifecycle

Evaluation means different things at three stages. Only the last stage belongs to you, the application team, and it is the focus of this track.

| Stage | Who owns it | What is evaluated | Typical measures |
| --- | --- | --- | --- |
| Pretraining | Foundation-model lab | Prediction of the next token on held-out text, and how loss scales with data and compute | Perplexity (average negative log-likelihood per token; lower is better), loss curves, scaling-law analysis |
| Post-training | Foundation-model lab | Instruction following, reasoning, safety, and coding through task benchmarks | Public benchmark scores, preference data, model-judged comparisons |
| Application | You, the application team | Whether your pipeline works for your users, data, and constraints | Task-specific graders, trace review, production monitoring |

**Pretraining** builds a foundation model from massive text and code, one token at a time. Its intrinsic metrics show statistical absorption of language, not usefulness for your task. A lower perplexity does not tell you whether the model summarizes an email correctly.

**Post-training** adapts the pretrained model to be useful: fine-tuning on curated examples, preference pairs where a human picked the better response, and methods such as direct preference optimization (DPO), process reward models, and reinforcement learning with verifiable rewards (RLVR). The post-training method shapes the errors you inherit in your application, so it is worth knowing even if you never train a model.

**Application** is where you integrate a trained model into a concrete workflow such as email triage, support, or contract review. Evaluation here must be tailored to your goals and your data. Most applications are not on any public leaderboard, so the application team owns defining success, designing metrics, and implementing monitoring.

Within the application, distinguish two failure layers. **Agent-level failures** are wrong tool calls, incorrect reasoning, and bad output formats. **Application-level failures** are broken UI, missing data, and slow response times. This track focuses on agent-level evaluation, though the boundary matters when you triage a user complaint.

Evaluation also runs in four modes inside an application: **monitoring** (continuous checks for drift), **guardrails** (critical-path checks that block, retry, or fall back), **improvement mechanisms** (feedback, few-shot examples, and failure-driven redesign), and **model migration** (comparing versions before switching). Prelaunch evaluation catches failures before users see them; production monitoring catches the ones that only appear when input distributions shift.

## The three gulfs

Even with a good harness, most evaluation trouble traces back to one of three gaps, adapted from Shankar et al. (2025) and inspired by Donald Norman's gulfs of execution and evaluation. Naming the gulf tells you whether to read more data, rewrite the specification, or measure inconsistent behavior.

- **Gulf of Comprehension (developer ↔ data).** The gap between what you assume the inputs and outputs look like and what they actually contain. Email inputs include forwards, long quoted threads, multiple signatures, and text pasted badly from PDFs; outputs may drop key details or copy boilerplate such as confidentiality notices.
- **Gulf of Specification (developer ↔ agent).** The gap between what you want and what you actually told the agent. "Extract the sender's name and summarize the key requests" leaves format, length, and what counts as a request unstated, so the model guesses and guesses differ across runs.
- **Gulf of Generalization (data ↔ agent).** The gap between clear instructions and consistent behavior on real, varied inputs. The prompt says to take the sender from the header, yet occasionally the model returns a name mentioned in the body. Nothing is wrong with the data understanding or the prompt; the model failed to apply the instruction consistently.

```mermaid
flowchart TB
    DEV["Developer<br/>intent, prompt, agent logic"]
    DATA["Real data<br/>inputs and outputs"]
    AGENT["LLM agent<br/>behavior on each input"]
    DEV -->|"Gulf of Specification<br/>What you want vs. what you told the agent"| AGENT
    DEV -->|"Gulf of Comprehension<br/>What you assume vs. what the data contains"| DATA
    DATA -->|"Gulf of Generalization<br/>Clear instructions vs. inconsistent behavior"| AGENT
```

Evaluation strategy depends on which gulf is the primary source of failure. Use this diagnosis table before you build a grader.

| Gulf | Symptom | First move |
| --- | --- | --- |
| Comprehension | You cannot say which inputs or outputs are common | Read more traces and characterize inputs and outputs at scale before changing anything |
| Specification | You can show the requirement you wanted, but the prompt never states it | Make the requirement explicit; revise the prompt or agent logic |
| Generalization | The requirement is explicit and the agent still fails on some inputs | Measure the failure rate, then consider more examples, better retrieval, or fine-tuning |

The same three gulfs appear in other domains. For a customer support chatbot, comprehension is the variety of queries (multilingual, typos, multi-part questions), specification is defining a "good" response such as when to escalate, and generalization is handling billing well but failing on product-specific questions. For a coding assistant, comprehension is how developers describe vague or incomplete requests, specification is output format and style conventions, and generalization is doing well in Python but failing on a less common language or a multi-file change.

User agency also varies by application and sets the stakes. Programmers using a coding assistant can specify requirements precisely and run tests, so they can catch many specification and generalization failures themselves. Users of a personal styling app may not know how to specify requirements and cannot tell when a generalization failure produces a plausible but wrong suggestion, so the app must ask clarifying questions and evaluate more rigorously. Higher stakes in a gulf call for more rigor.

> [!question]- Think first: Your agent ignores a filter the user stated, and the prompt clearly includes that filter. Which gulf is this, and what do you do before building an evaluator?
> **Solution:** Check the gulf of specification first: confirm the filter truly appears in the prompt and reaches the model. Once the requirement is explicit and the agent still drops it, the failure is in the gulf of generalization; measure its frequency with an evaluator rather than calling it a bad model.

## The Analyze–Measure–Improve lifecycle

The three gulfs are not solved once. They are bridged in a loop: understand failures (**Analyze**), quantify them (**Measure**), and fix them (**Improve**).

```mermaid
flowchart LR
    A["Analyze: read traces, list failure modes"] --> M["Measure: quantify failure rates with evaluators"]
    M --> I["Improve: fix the specification or generalization"]
    I -->|"Read new traces"| A
```

**Analyze** means looking at real inputs and outputs to identify failure modes, not counting them yet. Read traces (the full record of each request), talk to users and domain experts about what "correct" looks like, and build a list of ways the system fails. This closes the gulf of comprehension, and it often surfaces specification and generalization issues in the same reading session. Chapter 2 covers the full method.

**Measure** quantifies generalization. The key question is how often each failure mode occurs and whether that rate is low enough for the system to be usable. Without measurement, a handful of traces mislead in either direction: a few bad examples make a good system look broken, and a few good ones make a broken system look fine.

Build evaluators (code-based rules or an LLM judge) that score traces without human review. Send specification failures back to Improve first; an evaluator for a requirement the prompt never stated measures the wrong thing.

**Improve** chooses a fix based on the error source. Specification gaps call for a tighter prompt or adjusted agent logic. Generalization failures call for stronger interventions such as more examples, refined retrieval, or fine-tuning on labeled data. Then run Analyze and Measure again on fresh traces.

## Absolute vs. comparative evaluation

Every evaluation setup answers one of two questions: "Is this system good enough to ship?" (absolute) or "Which of these options works better?" (comparative). Most teams start absolute because they need to know whether a single configuration works before comparing alternatives.

### Absolute evaluation: does it meet the bar?

Absolute evaluation defines what "good enough" means and checks whether outputs meet it. There are two metric families.

**Reference-based evaluation** compares the output with a labeled ground truth: a human-written summary, an extracted field, a classification label, or a structured record. Its appeal is a clear right-or-wrong comparison.

It has two problems. Labeled data is expensive, and many tasks have several valid outputs, so scaling against one reference penalizes perfectly good answers. "Reset password; confirm email on file" and "Help me log in; verify your registered address" can both be correct.

Use reference-based methods only when there is genuinely one correct answer, such as checking an extracted field. As agents take on long multi-step workloads, reference-based checks regain value because labeled outcomes are more deterministic than model judges on complex transcripts.

**Reference-free evaluation** checks the output against criteria you define: required fields, format rules, completeness, and factuality. No gold answer is needed.

For an email summarizer, criteria might be that the output has a `Sender:` field, at most three bullets, no quoted thread text, and no invented details. Automate the check with rules or with a model judge. Most teams lack labeled datasets, so reference-free is the practical default.

Either way, invest in reference data when you can. Even 50–100 human-labeled "golden" outputs give you ground truth to validate automated judges and catch regressions. Error analysis naturally produces these labeled examples as a byproduct.

### Comparative evaluation: which is better?

Comparative evaluation shifts the question to "which is better?" and is most useful once a system works reasonably well and you are choosing between prompts, models, or retrieval methods.

- **Pairwise comparison.** Generate output A and output B for each input, then have a human or model pick the better one against a criterion. It is a low-cost way to make early development decisions quickly.
- **Ranking and leaderboards.** Evaluators rank three or more options per input, and rankings aggregate across many inputs into system-level scores or leaderboards. Public arenas and internal leaderboards use this format.
- **A/B testing.** For production changes with measurable user impact, randomized A/B tests on real traffic are the statistically rigorous comparison. Pairwise preference is not a substitute for an A/B test when user outcomes are at stake. [[AI/Platform/06_Observability_And_Continual_Improvement|Platform Observability & Continual Improvement]] covers the production measurement layer.

| Setup | Question | Method | When to use | Main risk |
| --- | --- | --- | --- | --- |
| Reference-based absolute | Does the output match the correct answer? | Compare against a human-labeled golden output | One genuinely correct answer exists | Expensive labels; penalizes valid alternatives |
| Reference-free absolute | Does the output meet our criteria? | Rules or a rubric judge on format, completeness, factuality | Default when no gold answer exists | Ambiguous rubric; unvalidated judge |
| Pairwise comparative | Which of these two is better? | A human or model picks A or B | Early prompt and model choices | Bias; not a shipping bar |
| Ranking / leaderboard | Which options rank highest? | Rank three or more per input and aggregate | Comparing many candidates internally | Aggregate hides per-slice failures |
| A/B test | Which shipped variant improves user outcomes? | Randomized split on production traffic | Production changes with measurable user impact | Needs traffic and time |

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
| Diagnosing a weak response | "The model is just bad" | Name the gulf: ambiguous spec or inconsistent generalization; fix the spec first, then measure |
| Choosing an eval setup | Write a golden answer for every task | Reference-based only where one answer is right; otherwise reference-free rubrics plus 50–100 golden cases for judge validation |
| Comparing two prompt options early | Argue from one demo each | Run a pairwise comparison or small absolute suite before shipping |
| Shipping a prompt edit | "It felt better in three spot checks, ship it" | Run the regression suite, compare pass@k and transcripts, then ship |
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
- Climb the component ladder deliberately: single call, conversation, retrieval, tools, and loops each add behavior to evaluate, and more autonomy makes evaluation harder.
- Know which gulf you are fighting: comprehension (read more data), specification (state the requirement), or generalization (measure consistency and strengthen the model's inputs).
- Run the Analyze, Measure, Improve loop: find failure modes in traces, quantify them with evaluators, fix by gulf, then re-measure against a baseline.
- Choose absolute evaluation (reference-based or reference-free) to decide whether a system is good enough, and comparative evaluation (pairwise, ranking, A/B test) to choose between options.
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

Your email summarizer produces a format that feels inconsistent, and product says "the model is just bad." You inspect the prompt and find it never states the length, bullet style, or whether to include quoted thread text. Name the gulf, explain why an evaluator alone would not fix it, and say what you do first.

> [!success]- Show solution
> **Answer:** This is the gulf of specification: what product wants is not what the prompt told the agent. State the format, length, and exclusion rules explicitly, then re-check outputs. If the agent still violates those explicit rules, that residual is a generalization failure to measure with an evaluator.
> **Why:** The three gulfs point to different fixes. Writing an evaluator for an unstated requirement measures the wrong thing and wastes effort; specification gaps close with clearer instructions, while generalization gaps need measurement and stronger model inputs.

### Question 7

You have two candidate prompts that both work reasonably well, and a new retrieval setting you may ship to all users. Which evaluation setup fits each decision, and why is a pairwise comparison not enough for the production change?

> [!success]- Show solution
> **Answer:** Use a pairwise comparative evaluation, or a small absolute suite, to choose between the two prompts during development. For the production retrieval change, use a randomized A/B test on real traffic with a measurable user outcome. Pairwise comparison reflects a small set of inputs and rater preferences, not production user impact.
> **Why:** Absolute evaluation answers "is this good enough?", pairwise comparison is a fast early way to pick between options, and A/B testing is the statistically rigorous way to compare changes with measurable user impact. Matching the setup to the decision prevents over-claiming from a cheap preference test.

**Next chapter:** [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]]
