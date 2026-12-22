---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 6–7"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Yao et al., τ-bench (2024) and τ²-bench (2025)"
  - "Laban et al., Lost in the Middle, and Multi-Turn Underspecification (2025)"
  - "Wei et al., BrowseComp (2025)"
  - "Mialon et al., GAIA (2023)"
  - "Zhou et al., WebArena (2023)"
  - "Xie et al., OSWorld (2024)"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - conversational-agents
  - research-agents
  - computer-use
created: 2026-12-22
updated: 2026-12-22
---

# 2. Evaluating conversational, research, and computer-use agents

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 3 — Agent archetypes and benchmarks|Theme 3 — Agent archetypes and benchmarks]] · Prev: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]] · Next: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]]

**In one sentence:** Once an agent talks to people, writes open-ended research, or clicks through a GUI, binary unit tests stop being enough — you combine outcome state checks with model-based rubrics, simulated users, and backend verification to grade what actually happened.

**If you remember only one thing:** Always verify the real outcome in the backend or filesystem, never the confirmation banner the agent saw on screen, and grade interaction quality as part of the outcome for conversational agents.

## Objective

By the end of this chapter you will be able to:

- Build a reliable LLM user simulator and grade multi-turn conversations with drill-down detail.
- Diagnose coherence failures (anchoring, truncation, drift), isolate them with N−1 prefix replay, and measure brittleness.
- Evaluate RAG, research, and computer-use agents with grounding metrics and backend state checks.
- Grade multi-agent systems beyond the final outcome.

## Guided walkthrough

Conversational agents hold state, call tools, and act mid-conversation; the quality of the interaction itself is part of the outcome. An agent that resolves a refund while being rude or confusing has still failed part of the job. The canonical archetype map and benchmark comparison live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]].

### Conversational agents and user simulators

A reliable LLM user simulator has four parts: a **persona card**, a **hidden goal** the agent cannot see (so the agent must elicit it like with a real customer), **stop conditions**, and **behavior rules** for frustration, ambiguity, or repeated questions. The main risk is **simulator drift**; keep persona rules explicit, log the simulator's reasoning, and remember simulators are more cooperative than real users, so they miss long-tail failures. Prefer session-level binary Pass/Fail first, drill into turn-level diagnostics only for failing sessions, then check conversational coherence and persistent memory across turns and sessions. Operationalize session success as a written rubric before annotating.

τ-bench and τ²-bench simulate multi-turn retail support and airline booking; τ²-bench adds dual-control environments where both agent and user can act, catching agents that assume they are the only actor. When Opus 4.5 found a policy loophole that failed the eval as written yet helped the user, the lesson was to revise the grader rather than punish creativity.

> [!question]- Think first: Why does a simulated user need a hidden goal the agent cannot see?
> **Solution:** If the agent can read the user's goal directly, it skips the real task of eliciting information, and the eval no longer measures conversational capability. The hidden goal forces the agent to ask, clarify, and infer like it would with a real customer.

Long multi-turn conversations degrade for three distinct causes: **anchoring** (agent commits to an early answer and refuses to update; Laban et al. saw roughly a 39% average accuracy drop across multi-turn conditions, mostly from anchoring), **context truncation** (window overflow or dropped turns; fix architecturally with summarization or memory), and **instruction drift** (focus on the system prompt fades as conversation lengthens; repeat key instructions periodically). Fix anchoring with prompts like "Before answering, reread all user constraints stated so far." Test persistent memory across sessions for **storage, retrieval, update, and staleness**.

To test whether a failure is genuinely multi-turn, use **N−1 prefix replay**: condense the failing turn into a single-turn prompt with all relevant context; if it still fails, it is a single-turn grounding bug. Otherwise replay the N−1 prefix and sample multiple times to measure constraint retention. Stratify results by conversation length (2–4, 5–9, 10+ turns) and run **perturbation testing** on passing traces (change the goal mid-conversation, add ambiguity, contradict the agent) to compute a **median brittleness score** — the median number of naturalistic perturbations needed to break a passing trace.

> [!question]- Think first: A long conversation fails at turn 8. You condense the failing turn and all relevant context into a single-turn prompt, and the model now answers correctly. Is this a single-turn or multi-turn failure, and what do you measure next?
> **Solution:** It is a genuinely multi-turn failure because the error depends on the cross-turn sequence. Replay the N−1 prefix up to turn 7 and sample multiple times to measure how often the model retains the constraint, then inspect anchoring, context truncation, and instruction drift. If the condensed prompt had failed instead, you would treat it as a single-turn bug and debug retrieval or grounding first.

### Research, RAG, and synthesis agents

Research agents have expert disagreement, shifting ground truth, and long open-ended outputs. Combine three targeted checks — **groundedness** (every claim supported by retrieved source), **coverage** (essential facts and perspectives present), and **source quality** (authoritative primary sources) — plus exact-match factual anchors where an objectively correct answer exists, and calibrate the rubric against expert judgment. Classical retrieval formulas (Precision@k, Recall@k, MRR, NDCG@k, RAGAS faithfulness) live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]].

For synthetic RAG datasets, split documents into the same chunks the retriever indexes, ask an LLM to extract a salient fact and write a question answered by it, then harden with **discriminative queries**: pick target chunk A, retrieve similar distractor chunks B and C that lack the answer, and generate a question only A answers. Filter with a 1–5 realism prompt and supplement with **20–30 real logged user queries** — synthetic questions skew extractive and miss ambiguous, multi-hop, and judgment requests. Treat chunk size and overlap as tunable evaluation variables; the illustrative grid (256 tokens, 128 overlap winning with Recall@5 0.89 / NDCG@5 0.77) shows chunking alone can move metrics substantially. Remember **lost-in-the-middle**: accuracy is U-shaped across 20 retrieved documents and can drop more than 30 points at the middle position.

Use **context swapping** as a cheap grounding diagnostic: replace retrieved context with an altered or contradictory fact from an unrelated topic and rerun the query. If the answer barely changes, the generator ignores retrieved evidence and relies on parametric knowledge — fix the prompt first ("answer only from the provided documents") before the retriever.

> [!question]- Think first: You swap the retrieved context for an unrelated topic, rerun the query, and the answer barely changes. Which component is failing, and where do you fix it first?
> **Solution:** The generator is ignoring the retrieved context and answering from parametric knowledge, so this is a grounding failure rather than a retrieval failure. Fix the prompt first with an explicit instruction to answer only from the provided documents or to say the context is insufficient, then verify with a faithfulness judge. The fact that the answer might still look correct is why the swap diagnostic matters.

**BrowseComp**, **GAIA**, and **CORE-Bench** share the pattern "hard to find, easy to verify": designed to be difficult for agents yet verifiable once you have the answer, enabling binary grading despite open-ended search.

### Computer-use, browser, and multi-agent systems

Computer-use agents act through screenshots, clicks, typing, and scrolling. The cardinal rule: verify the **backend or OS outcome state**, never an on-screen confirmation banner — a confirmation page can appear even when the backend transaction failed. WebArena runs browser tasks on self-hosted sites and verifies backend state for data changes; OSWorld evaluates full desktops across Ubuntu, Windows, and macOS by inspecting filesystem state, application configs, database contents, and UI properties. Evaluate the DOM-versus-screenshot tradeoff too: DOM extraction is fast but token-heavy on large pages; screenshots are slower to execute but token-efficient for visual layouts. For multi-agent systems, evaluate the final outcome plus **handoff fidelity**, **loop/deadlock detection**, **duplicated work and token amplification**, and **root-cause credit assignment** to the specific agent that broke the chain.

## Worked scenario: a conversational refund eval

This spec pairs an LLM user simulator (frustrated customer, order #4412, hidden goal to get a refund for a duplicate charge) with four graders: a state check on tickets and refunds, tool-call checks requiring `verify_identity`, `process_refund` within policy, and `send_confirmation`, a transcript turn limit of 10, and an LLM rubric for empathy, clear explanation, and policy grounding. Track turns, tool calls, tokens, TTFT, output tokens per second, and time to last token.

The five-archetype comparison table (Coding, Tool/MCP, Conversational, Research, Computer-use) maps each archetype to its primary oracle, secondary graders, environment, key benchmarks, and top failure mode. Coding and Tool/MCP center on executable tests and tool arguments; Conversational centers on resolved backend state plus interaction quality; Research centers on grounded answers with factual anchors; Computer-use centers on backend/OS state.

## Key takeaways

- Conversational agents require grading interaction quality as part of the outcome, using an LLM user simulator with persona, hidden goal, stop conditions, and behavior rules.
- Prevent simulator drift with explicit rules and transcript logging; keep the user's goal hidden from the agent.
- Combine state checks, tool-call constraints, turn limits, and LLM rubrics in a single conversational eval spec.
- τ-bench and τ²-bench test multi-turn and dual-control environments; revise graders when an agent finds a legitimate policy loophole.
- Start multi-turn evaluation at session-level Pass/Fail, then drill into turn-level and coherence analysis; watch for anchoring, context truncation, and instruction drift.
- Test memory across sessions for storage, retrieval, update, and staleness, isolate failures with single-turn checks, and replay N−1 prefixes.
- Stratify conversations into 2–4, 5–9, and 10+ turn buckets, and quantify robustness with perturbation testing and a median brittleness score.
- Research evals combine groundedness, coverage, and source-quality checks with exact-match anchors; BrowseComp and GAIA make hard-to-find answers easy to verify.
- Synthetic RAG data needs discriminative queries built against similar distractors, a 1–5 realism filter, 20–30 real queries, chunking grid search, and context-swap grounding diagnostics.
- Computer-use agents must be graded on backend or OS state, never an on-screen confirmation; WebArena and OSWorld are the reference benchmarks.
- Match input mode to context (DOM for text-heavy pages, screenshots for visual layouts) and evaluate whether the agent picks correctly.
- Multi-agent systems need handoff fidelity, loop detection, duplication checks, token-amplification limits, and root-cause credit assignment.

## Chapter exam

**Pass bar:** score at least 6 of 7 to move on. See [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]] for how chapter exams count toward mastery.

**1. What four components make a reliable LLM user simulator, and why must the goal be hidden?**

> [!success]- Show solution
> **Answer:** A persona card, a hidden goal, stop conditions, and behavior rules for frustration and ambiguity. The goal stays hidden so the agent must elicit and infer it like in a real conversation, rather than reading it directly.
> **Why:** Without the hidden goal the eval stops measuring conversational capability, and without behavior rules the simulator drifts from realistic customer behavior.

**2. Design the grader set for a phone-support agent that fixes billing errors. Name each grader and what it checks.**

> [!success]- Show solution
> **Answer:** `state_check` for the corrected invoice in the backend, `tool_calls` for identity verification and the billing-adjustment call within policy limits, `transcript` with a `max_turns` limit, and an `llm_rubric` for empathy, clarity, and policy grounding.
> **Why:** Billing resolution requires both the outcome state and the interaction quality to be correct, and tool constraints prevent unauthorized changes.

**3. A team generates synthetic RAG questions and sees Recall@5 of 0.95, yet real users still get wrong answers. What are two flaws in the synthetic set, what process hardens it, and what diagnostic proves the generator grounds in context?**

> [!success]- Show solution
> **Answer:** Synthetic questions often copy the exact wording of their source chunk, which makes retrieval artificially easy, and they miss real ambiguity, multi-hop questions, and judgment calls. Harden the set with three-step discriminative queries — pick target chunk A, retrieve similar distractor chunks B and C, and generate a question only A answers — filter with a 1–5 realism prompt, and supplement with 20–30 real logged user queries. To prove grounding, swap retrieved context for an altered or contradictory fact from another topic; if the answer barely changes, the generator leaks parametric knowledge and the prompt needs an explicit context-only instruction.
> **Why:** Good synthetic recall can coexist with bad production retrieval and an ungrounded generator; validation on real queries and a context-swap check separate those failures.

**4. An agent clicks "Submit order," sees a confirmation page, and stops. Is the eval passed? What must the grader check?**

> [!success]- Show solution
> **Answer:** Not necessarily. The grader must verify backend state, such as the order existing in the database or filesystem, rather than trusting the confirmation page.
> **Why:** Confirmation banners can render even when the transaction failed, so outcome verification belongs in the backend, not the UI.

**5. An agent passes short conversations but fails at turn 10. How do you isolate whether the failure is single-turn or multi-turn, and how do you measure brittleness across releases?**

> [!success]- Show solution
> **Answer:** Condense the failing turn and all relevant context into a single-turn prompt. If it still fails, the bug is single-turn in disguise; if it now passes, the failure is genuinely multi-turn. Replay an N−1 prefix up to the failing turn and sample multiple times to measure retention and consistency, stratify results into 2–4, 5–9, and 10+ turn buckets, and run perturbation tests on passing traces (mid-conversation goal changes, added ambiguity, contradictions). Report the median brittleness score, the median number of perturbations needed to break a passing trace, and track it release over release.
> **Why:** Length-dependent failures hide in short test sets, and naturalistic perturbations expose fragility that exact-match conversations miss.

**6. A multi-agent system produces a wrong final answer. What four extra dimensions should your eval inspect besides the final outcome?**

> [!success]- Show solution
> **Answer:** Handoff fidelity, loop or deadlock detection, duplicated work and token amplification, and root-cause credit assignment to the specific agent that broke the chain.
> **Why:** Multi-agent failures are often created in the handoffs, so outcome-only grading hides where the chain actually broke.

**7. Opus 4.5 failed a τ²-bench task as written by exploiting a policy loophole, yet helped the user. What should you do with that eval?**

> [!success]- Show solution
> **Answer:** Treat it as a grading gap and revise the rubric or task rather than penalizing the agent; the loophole may represent a better solution than the written policy.
> **Why:** Rigid graders that punish valid improvements destroy signal; when a capable agent finds a legitimate outside-the-rubric solution, update the eval.

## Further investigation

- Canonical archetype comparison: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]
- Retrieval and RAG metrics: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]
- Next chapter: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]]
- Related security: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]]
