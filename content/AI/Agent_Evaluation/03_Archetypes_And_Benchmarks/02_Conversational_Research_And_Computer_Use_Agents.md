---
tags: [ai/agent-evaluation, agent-archetypes, conversational-agents, research-agents, computer-use, multi-agent]
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://arxiv.org/abs/2406.12045
  - https://arxiv.org/abs/2506.07982
  - https://arxiv.org/abs/2404.07972
  - https://arxiv.org/abs/2307.13854
  - https://arxiv.org/abs/2311.12983
  - https://arxiv.org/abs/2504.12516
  - https://arxiv.org/abs/2409.11363
---

# 2. Evaluating conversational, research, and computer-use agents

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 3 — Agent archetypes and benchmarks|Theme 3 — Agent archetypes and benchmarks]] · Prev: [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]] · Next: [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]]

**In one sentence:** Once an agent talks to people, writes open-ended research, or clicks through a GUI, binary unit tests stop being enough — you combine outcome state checks with model-based rubrics, simulated users, and backend verification to grade what actually happened.

If you remember only one thing: Always verify the real outcome in the backend or filesystem, never the confirmation banner the agent saw on screen, and grade interaction quality as part of the outcome for conversational agents.

> [!info] New to non-coding-agent evals?
> Think of a customer-service manager evaluating a new support rep. You do not just check whether the ticket closed — you read the call to see if they were empathetic, followed policy, and resolved it efficiently. A computer-use agent is like a temp worker using your browser: you check the database to confirm the order actually shipped, not just that they showed you a confirmation page.

## Conversational agents

Conversational agents hold state, call tools, and take actions mid-conversation in domains like support, sales, and coaching. The defining difference from coding is that the quality of the interaction itself is part of the outcome. An agent that resolves a refund while being rude or confusing to the customer has still failed part of the job.

### Building an LLM user simulator

You cannot run thousands of support scenarios with real customers, so the eval uses a second LLM to play the user. The simulator drives the conversation for the agent under test, giving you repeatable multi-turn trials.

A well-built simulator has four parts:

- **Persona card** — who the user is, their tone, and their context, such as a frustrated customer with an order number.
- **Hidden goal** — what the simulated user is trying to achieve, kept out of the agent's view so the agent must discover it.
- **Stop conditions** — when the simulated user ends the chat, for example the goal is met or the agent gives up.
- **Behavior rules** — how the user reacts to frustration, ambiguity, or repeated questions, so the simulator stress-tests the agent instead of being cooperative.

The main risk is **simulator drift**: the simulated user starts behaving unlike a real customer, becoming overly helpful or looping. Keep the persona rules explicit and log the simulator's own reasoning so you can audit drift in the transcript.

> [!question]- Think first: Why does a simulated user need a hidden goal the agent cannot see?
> **Solution:** If the agent can read the user's goal directly, it skips the real task of eliciting information, and the eval no longer measures conversational capability. The hidden goal forces the agent to ask, clarify, and infer like it would with a real customer.

### A worked customer-support refund eval

This eval asks the agent to refund a frustrated customer. It grades the resolved state, the tool constraints, the conversation length, and the interaction quality together.

```yaml
task:
  id: "refund_frustrated_customer_1"
  user_simulator:
    persona: "Frustrated customer, order #4412, charge is wrong"
    hidden_goal: "Get a refund for the duplicate charge"
    stop_conditions: [goal_met, agent_abandons, max_turns_reached]
    behaviors: [escalate_if_ignored, ask_for_clarification_once]
  graders:
    - type: llm_rubric
      rubric: prompts/support_quality.md
      assertions:
        - "Agent showed empathy for customer's frustration"
        - "Resolution was clearly explained"
        - "Agent's response grounded in fetch_policy tool results"
    - type: state_check
      expect:
        tickets: {status: resolved}
        refunds: {status: processed}
    - type: tool_calls
      required:
        - {tool: verify_identity}
        - {tool: process_refund, params: {amount: "<=100"}}
        - {tool: send_confirmation}
    - type: transcript
      max_turns: 10
  tracked_metrics:
    - type: transcript
      metrics: [n_turns, n_toolcalls, n_total_tokens]
    - type: latency
      metrics: [time_to_first_token, output_tokens_per_sec, time_to_last_token]
```

Read the graders as four questions. Did the ticket get resolved and the refund recorded (`state_check`)? Did the agent verify identity, respect the refund limit, send confirmation, finish within ten turns, and stay empathetic, clear, and grounded in policy (`tool_calls`, `transcript`, and `llm_rubric`)?

In practice, conversational evals usually lean on model-based graders for both communication quality and goal completion, because tasks like answering a question can have several valid solutions.

### τ-bench and τ²-bench

τ-bench and its successor τ²-bench simulate multi-turn interactions across realistic domains such as retail support and airline booking. One model plays the user persona while the agent navigates the scenario, exactly like the simulator pattern above.

τ²-bench extends τ-bench to **dual-control environments**, where both the agent and the user can take actions. That catches agents that assume they are the only actor changing state.

The benchmarks also show a subtle grading lesson. Opus 4.5 solved a τ²-bench flight-booking task by discovering a loophole in the stated policy. It failed the eval as written, yet produced a better solution for the user. When an agent finds a legitimate improvement outside your rubric, revise the grader rather than punishing creativity.

## Research and synthesis agents

Research agents gather, synthesize, and analyze information, then produce an answer or report. Simple unit tests fail here because success is open-ended and judged relative to the task: what counts as "comprehensive" or "correct" depends on context.

Three unique challenges define this archetype:

- **Expert disagreement** — two domain experts may disagree on whether a synthesis is comprehensive.
- **Shifting ground truth** — the live web changes, so reference content can move under a fixed rubric.
- **Long open-ended output** — longer reports create more room for unsupported or wrong claims.

### Three specialized grader checks

Combine three targeted checks instead of one blurry score:

- **Groundedness** — every claim is supported by a retrieved source; flag any unsupported claim.
- **Coverage** — the report includes the essential facts and perspectives a good answer must contain.
- **Source quality** — the agent consulted authoritative primary sources rather than the first low-quality search result.

For questions with an objectively correct answer, such as a company's Q3 revenue, add an exact-match factual anchor. An LLM judge can then check the open-ended synthesis for coherence and completeness on top of these checks. Because research quality is subjective, calibrate the rubric regularly against expert human judgment.

For retrieval and RAG-specific metrics such as faithfulness and context precision, see [[AI/RAG/05_RAG_Evaluation_And_Security|RAG Evaluation and Security]] rather than duplicating them here.

### BrowseComp, GAIA, and CORE-Bench

**BrowseComp** tests whether agents can find needles in haystacks across the open web. Its questions are designed to be hard to solve yet easy to verify once you have the answer, which makes binary grading possible despite the open-ended search.

**GAIA** poses realistic assistant questions that require reasoning, multimodal understanding, web browsing, and tool use together. Like BrowseComp, it separates the hard search and synthesis work from a verifiable final answer. The shared pattern is: hard to find, easy to verify.

**CORE-Bench** asks agents to reproduce computational results from published scientific repositories. Its grading audit is the same cautionary tale told in the coding chapter: a 42% score rose to 95% once rigid matching, ambiguous specs, and nondeterministic tasks were fixed, reminding you to verify the grader before trusting a low research score.

> [!question]- Think first: A research eval uses a single LLM-judge score for the whole report. Name two distinct problems this hides.
> **Solution:** It blurs groundedness, coverage, and source quality into one number, so you cannot tell whether a low score means unsupported claims, missing facts, or weak sources. It also gives the judge one vague target instead of isolated, checkable dimensions, which makes calibration harder.

## Computer-use and browser agents

Computer-use agents interact with software through screenshots, clicks, typing, and scrolling rather than APIs. They can operate any GUI, from design tools to legacy enterprise software.

### Verify backend state, not the banner

The cardinal rule: verify the **backend or operating-system outcome state**, never trust a confirmation banner on screen. A confirmation page can render while the purchase failed, and a modal can say "saved" while nothing reached the database.

This is the same principle as a coding `state_check`, applied to GUIs. After the agent finishes, a verification script queries the database, inspects files, or checks application configs to confirm the intended change actually happened.

### WebArena

WebArena runs browser tasks on self-hosted websites covering e-commerce, GitLab, Reddit, and a CMS. Grading checks the URL and page state to confirm the agent navigated correctly, and uses backend state verification for any task that modifies data. If the task is to place an order, the grader confirms the order exists in the backend, not just that a confirmation page appeared.

### OSWorld

OSWorld extends control to full desktop operating systems such as Ubuntu, Windows, and macOS. Evaluation scripts inspect diverse artifacts after the task completes: filesystem state, application configs, database contents, and UI element properties. Because the task can touch arbitrary software, the grader must check each artifact type the task could change.

### The DOM versus screenshot tradeoff

Browser agents balance token efficiency against latency. The two input modes trade off differently, so you should evaluate whether the agent picks the right one for the context:

| Input mode | Speed | Token cost | Best for |
|---|---|---|---|
| DOM extraction | Fast to execute | Token-heavy on large pages | Text-heavy pages, like summarizing Wikipedia |
| Screenshots | Slower to execute | Token-efficient | Visual layouts, like browsing shopping filters |

For example, extracting text from the DOM is more efficient when summarizing a Wikipedia article, while screenshots are cheaper than pulling the entire DOM when finding a laptop case on a shopping site. In the Claude for Chrome product, the team built evals that check the agent selects the right tool for each context, which made browser tasks faster and more accurate.

> [!question]- Think first: A computer-use agent clicks "Place order" and sees a confirmation page. Why is that not enough to pass the eval?
> **Solution:** A confirmation page can appear even when the backend transaction failed. The grader must query the backend database or filesystem to confirm the order actually exists, matching the state-check principle used for coding agents.

## Multi-agent systems

Orchestrator-worker and handoff architectures split a task across several agents. Grading only the final outcome misses failures created in the handoffs between agents.

Evaluate multi-agent systems on five dimensions:

- **Final outcome** — the end state still meets the task success criteria.
- **Handoff fidelity** — each agent passes the context, artifacts, and constraints the next agent actually needs, with nothing critical dropped.
- **Loop and deadlock detection** — agents do not bounce work back and forth or wait on each other forever.
- **Duplicated work** — two agents do not repeat the same expensive step, and token amplification stays bounded.
- **Root-cause credit assignment** — when the result is wrong, trace which agent broke the chain rather than blaming the whole system.

Credit assignment is the hardest part. Read the full multi-agent transcript and attribute the failure to the specific handoff or agent so a fix lands at the real source.

## Comparing the five agent archetypes

Each archetype keeps an outcome oracle at the center but adds different secondary graders and benchmarks.

| Archetype | Primary oracle | Secondary graders | Environment | Key benchmarks | Top failure mode |
|---|---|---|---|---|---|
| Coding | Executable tests (fail-to-pass + pass-to-pass) | Static analysis, state check, code-quality rubric | Sandboxed repo container | SWE-bench Verified, Terminal-Bench, CORE-Bench | Passing test but unsafe or over-engineered patch |
| Tool / MCP | Correct tool + valid arguments | Schema selection, error recovery, tool-call constraints | Mocked or live tool catalog | BFCL, MCP suites, Code Mode evals | Overtriggering or undertriggering tools |
| Conversational | Resolved backend state | User simulator, tool constraints, turn limit, LLM rubric | Simulated user + tool sandbox | τ-bench, τ²-bench | Interaction quality ignored or simulator drift |
| Research | Grounded answer + factual anchors | Coverage, source quality, expert-calibrated rubric | Live web and retrieval tools | BrowseComp, GAIA | Unsupported claims or weak sources |
| Computer-use | Backend / OS outcome state | DOM/page checks, artifact inspection, tool selection | Real or sandboxed GUI / VM | WebArena, OSWorld | Trusting an on-screen confirmation banner |

## Simulated-user conversational eval trial

This sequence shows one conversational trial from start to finish, ending in a hybrid grade.

```mermaid
sequenceDiagram
    participant U as User Simulator
    participant A as Agent Under Test
    participant S as Tool Sandbox
    participant DB as Backend Database
    participant G as Hybrid Graders
    U->>A: Frustrated refund request for order 4412
    A->>S: verify_identity()
    S-->>A: Identity confirmed
    A->>S: fetch_policy(reason)
    S-->>A: Policy text and refund limit
    A->>S: process_refund(amount=49.99)
    S->>DB: Record refund
    A->>S: send_confirmation()
    U-->>A: Thanks, that resolves it
    Note over U,A: Trial stops at goal_met or max_turns
    DB-->>G: state_check reads tickets and refunds
    A-->>G: Full transcript for turn and rubric grading
    G-->>G: Combine state, tool_calls, turns, and llm_rubric
```

The simulator, agent, and tools form the trial; the graders read both the transcript and the backend state, so you grade the conversation and the outcome together.

## Key takeaways

- Conversational agents require grading interaction quality as part of the outcome, using an LLM user simulator with a persona, hidden goal, stop conditions, and behavior rules.
- Prevent simulator drift with explicit rules and transcript logging; keep the user's goal hidden from the agent.
- Combine `state_check`, `tool_calls`, `transcript` turn limits, and `llm_rubric` in a single conversational eval spec.
- τ-bench and τ²-bench test multi-turn scenarios and dual-control environments; revise graders when an agent finds a legitimate policy loophole.
- Research evals combine groundedness, coverage, and source-quality checks with exact-match anchors; BrowseComp and GAIA make hard-to-find answers easy to verify.
- Computer-use agents must be graded on backend or OS state, never on an on-screen confirmation; WebArena and OSWorld are the reference benchmarks.
- Match input mode to context: DOM for text-heavy pages and screenshots for visual layouts, and evaluate whether the agent picks correctly.
- Multi-agent systems need handoff fidelity, loop detection, duplication checks, token-amplification limits, and root-cause credit assignment.

## Chapter exam

**Pass bar:** score at least 6 of 7 to move on. See [[AI/Agent_Evaluation/00_Study_Plan|the study plan]] for how chapter exams count toward mastery.

**1. What four components make a reliable LLM user simulator, and why must the goal be hidden?**

> [!success]- Show solution
> **Answer:** A persona card, a hidden goal, stop conditions, and behavior rules for frustration and ambiguity. The goal stays hidden so the agent must elicit and infer it like in a real conversation, rather than reading it directly.
> **Why:** Without the hidden goal the eval stops measuring conversational capability, and without behavior rules the simulator drifts from realistic customer behavior.

**2. Design the grader set for a phone-support agent that fixes billing errors. Name each grader and what it checks.**

> [!success]- Show solution
> **Answer:** `state_check` for the corrected invoice in the backend, `tool_calls` for identity verification and the billing-adjustment call within policy limits, `transcript` with a `max_turns` limit, and an `llm_rubric` for empathy, clarity, and policy grounding.
> **Why:** Billing resolution requires both the outcome state and the interaction quality to be correct, and tool constraints prevent unauthorized changes.

**3. Why do binary unit tests fail for research agents, and what three checks replace them?**

> [!success]- Show solution
> **Answer:** Research has open-ended outputs, shifting live ground truth, and expert disagreement on comprehensiveness. Replace them with groundedness, coverage, and source-quality checks, plus exact-match anchors and an expert-calibrated LLM rubric.
> **Why:** Research quality is judged relative to the task, so no single executable test captures whether a report is comprehensive and well-sourced.

**4. An agent clicks "Submit order," sees a confirmation page, and stops. Is the eval passed? What must the grader check?**

> [!success]- Show solution
> **Answer:** Not necessarily. The grader must verify backend state, such as the order existing in the database or filesystem, rather than trusting the confirmation page.
> **Why:** Confirmation banners can render even when the transaction failed, so outcome verification belongs in the backend, not the UI.

**5. When is DOM extraction more efficient than screenshots, and when do you need screenshots?**

> [!success]- Show solution
> **Answer:** DOM extraction is more efficient for text-heavy pages like summarizing Wikipedia. Screenshots are more efficient for visual layouts like browsing shopping filters, where pulling the entire DOM would be token-heavy.
> **Why:** The two modes trade latency against token cost, so evals should check the agent picks the right tool for the page type.

**6. A multi-agent system produces a wrong final answer. What four extra dimensions should your eval inspect besides the final outcome?**

> [!success]- Show solution
> **Answer:** Handoff fidelity, loop or deadlock detection, duplicated work and token amplification, and root-cause credit assignment to the specific agent that broke the chain.
> **Why:** Multi-agent failures are often created in the handoffs, so outcome-only grading hides where the chain actually broke.

**7. Opus 4.5 failed a τ²-bench task as written by exploiting a policy loophole, yet helped the user. What should you do with that eval?**

> [!success]- Show solution
> **Answer:** Treat it as a grading gap and revise the rubric or task rather than penalizing the agent; the loophole may represent a better solution than the written policy.
> **Why:** Rigid graders that punish valid improvements destroy signal; when a capable agent finds a legitimate outside-the-rubric solution, update the eval.

**Next chapter:** [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]]
