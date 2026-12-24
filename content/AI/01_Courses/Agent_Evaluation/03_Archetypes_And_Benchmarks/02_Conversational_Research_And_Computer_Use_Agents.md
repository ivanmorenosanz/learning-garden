---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 6–7"
  - "Yao et al. (2024) — τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains"
  - "Mialon et al. (2023) — GAIA: a benchmark for General AI Assistants"
  - "Zhou et al. (2023) — WebArena: A Realistic Web Environment for Building Autonomous Agents"
  - "Xie et al. (2024) — OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments"
  - "Es et al. (2023) — RAGAS: Automated Evaluation of Retrieval Augmented Generation"
  - "Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Yao et al., τ-bench (2024) and τ²-bench (2025)"
  - "Laban et al., Lost in the Middle, and Multi-Turn Underspecification (2025)"
  - "Wei et al., BrowseComp (2025)"
  - "Xia et al., Agentless (2024)"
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
updated: 2026-12-24
---

# 02 — Evaluating conversational, research, and computer-use agents

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 3 — Agent archetypes and benchmarks|Theme 3 — Agent archetypes and benchmarks]] · Prev: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]] · Next: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]]

> [!abstract] Abstract
> Once an agent converses with people, synthesizes open-ended research, or controls a graphical interface, binary unit tests stop being sufficient [1]. Conversational agents must be graded on resolved backend state together with interaction quality, and simulated users need a persona card, a hidden goal, stop conditions, and behavior rules to avoid simulator drift [1][2]. Research and RAG agents are evaluated with groundedness, coverage, and source-quality checks plus exact-match anchors, drawing on automated faithfulness metrics and retrieval benchmarks [4][5][8]. Computer-use agents require verifying backend or operating-system outcome state rather than on-screen confirmation banners, as demonstrated by WebArena and OSWorld [3][6]. This chapter develops each archetype's oracle, multi-turn failure diagnostics, synthetic RAG hardening, and multi-agent grading dimensions.

**In one sentence:** Once an agent talks to people, writes open-ended research, or clicks through a GUI, binary unit tests stop being enough — you combine outcome state checks with model-based rubrics, simulated users, and backend verification to grade what actually happened.

**If you remember only one thing:** Always verify the real outcome in the backend or filesystem, never the confirmation banner the agent saw on screen, and grade interaction quality as part of the outcome for conversational agents.

> [!info] New to conversational, research, and computer-use evals?
> Think of a customer-service call, an analyst's report, and a person using your laptop through a video call. A support agent who fixes the refund but insults the customer still failed part of the job, so the conversation experience counts. A research report whose conclusion is unsupported by its own sources looks polished but is not trustworthy. Someone who clicks "Submit" and sees a thank-you page may never have completed the purchase if the payment server rejected it. Each archetype forces the eval to look beyond a single final answer.

```mermaid
flowchart TD
    U["Archetype"] --> C["Conversational<br/>Oracle: resolved backend state + interaction quality"]
    U --> R["Research / RAG<br/>Oracle: groundedness + coverage + source quality"]
    U --> G["Computer-use<br/>Oracle: backend or OS outcome state"]
    C --> SIM["LLM user simulator:<br/>persona, hidden goal, stops, behavior rules"]
    C --> MT["Multi-turn checks: anchoring, truncation, drift,<br/>N-1 replay, brittleness score"]
    R --> SYN["Synthetic data hardening:<br/>discriminative queries, realism filter, real queries"]
    R --> SWAP["Context-swap grounding diagnostic"]
    G --> WEB["WebArena: self-hosted web tasks + backend state"]
    G --> OS["OSWorld: Ubuntu, Windows, macOS state files"]
```

*Figure 1: The three evaluation archetypes and their primary oracles and diagnostics. Notice that only the computer-use archetype can be checked purely from external state; conversational and research agents add interaction-quality and grounding components.*

## 1. Conversational agents and user simulators

Conversational agents hold state, call tools, and act mid-conversation; the quality of the interaction itself is part of the outcome. An agent that resolves a refund while being rude or confusing has still failed part of the job. The canonical archetype map and benchmark comparison live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]].

A reliable LLM user simulator has four parts: a **persona card**, a **hidden goal** the agent cannot see (so the agent must elicit it like with a real customer), **stop conditions**, and **behavior rules** for frustration, ambiguity, or repeated questions [1]. The main risk is **simulator drift**; keep persona rules explicit, log the simulator's reasoning, and remember simulators are more cooperative than real users, so they miss long-tail failures. Prefer session-level binary Pass/Fail first, drill into turn-level diagnostics only for failing sessions, then check conversational coherence and persistent memory across turns and sessions. Operationalize session success as a written rubric before annotating.

> [!note] Formal definition — Session-level conversational success
> For a dialogue session with turns $t = 1, \dots, T$, let $S(\mathbf{x}_T)$ be the backend state after turn $T$ and let $R(\tau) \in [0,1]$ be a rubric score over the transcript $\tau$. A session passes when
>
> $$P = \mathbb{1}\!\left[S(\mathbf{x}_T) \in \mathcal{S}^* \;\wedge\; R(\tau) \ge \gamma \;\wedge\; T \le T_{\max}\right],$$
>
> where $\mathcal{S}^*$ is the set of acceptable resolved states and $\gamma$ is the rubric threshold.
>
> - $\mathbf{x}_T$: all tool calls and side effects executed up to the final turn.
> - $\mathcal{S}^*$: for example, a refund recorded against the correct order and no duplicate charge.
> - $\tau$: the full transcript graded for empathy, clarity, and policy grounding.
> - $T_{\max}$: a turn budget preventing infinite clarification loops.
> - $T$ is a turn limit, not a quality measure; long-but-correct sessions can pass, but runaway loops fail.

τ-bench and τ²-bench simulate multi-turn retail support and airline booking; τ²-bench adds dual-control environments where both agent and user can act, catching agents that assume they are the only actor [1][2]. When an agent found a policy loophole that failed the eval as written yet helped the user, the lesson was to revise the grader rather than punish creativity.

> [!warning] Technical rigor note
> Simulated users systematically **over-cooperate**: they answer the agent's questions promptly, rarely change goals mid-conversation, and almost never go silent or hostile. A suite that passes with a cooperative simulator can still fail on real users. Pair every simulator run with at least one adversarial user persona (impatient, contradictory, omits a key detail until asked), and inspect a sample of live conversations to calibrate how realistic the simulator's behavior distribution is.

Given that cooperative simulators can mask real-user failures, consider what the simulator must hide from the agent itself.

> [!question]- Think first: Why does a simulated user need a hidden goal the agent cannot see?
> **Solution:** If the agent can read the user's goal directly, it skips the real task of eliciting information, and the eval no longer measures conversational capability. The hidden goal forces the agent to ask, clarify, and infer like it would with a real customer.

## 2. Multi-turn degradation and brittleness

Long multi-turn conversations degrade for three distinct causes: **anchoring** (agent commits to an early answer and refuses to update; Laban et al. saw roughly a 39% average accuracy drop across multi-turn conditions, mostly from anchoring), **context truncation** (window overflow or dropped turns; fix architecturally with summarization or memory), and **instruction drift** (focus on the system prompt fades as conversation lengthens; repeat key instructions periodically) [1][8]. Fix anchoring with prompts like "Before answering, reread all user constraints stated so far." Test persistent memory across sessions for **storage, retrieval, update, and staleness**.

To test whether a failure is genuinely multi-turn, use **N−1 prefix replay**: condense the failing turn into a single-turn prompt with all relevant context; if it still fails, it is a single-turn grounding bug. Otherwise replay the N−1 prefix and sample multiple times to measure constraint retention. Stratify results by conversation length (2–4, 5–9, 10+ turns) and run **perturbation testing** on passing traces (change the goal mid-conversation, add ambiguity, contradict the agent) to compute a **median brittleness score** — the median number of naturalistic perturbations needed to break a passing trace [1].

*Table 1: Multi-turn failure causes, symptoms, and remedies.*

| Failure cause | Symptom in transcript | Diagnostic | Remedy |
|---|---|---|---|
| Anchoring | Agent repeats early answer, ignores updates | Same turn fails when constraints restated | "Reread all user constraints so far" prompt; N−1 replay |
| Context truncation | Early turns vanish, repeated questions | Token count grows, summary drops details | Summarization, memory store, rolling context |
| Instruction drift | System rules fade after many turns | Constraint retention drops with turn index | Periodically restate key instructions |
| Persistent memory fault | Wrong info stored, stale retrieval | Session-crossing tests: store, retrieve, update | Versioned memory entries with expiry rules |

*Table 2: Multi-turn diagnostics and what each one isolates.*

| Diagnostic | Procedure | What it tells you |
|---|---|---|
| Single-turn condensation | Flatten failing turn + context into one prompt | Distinguishes single-turn grounding bug from multi-turn sequence failure |
| N−1 prefix replay | Replay turns up to $N-1$, resample failing turn | Measures constraint retention and consistency |
| Length stratification | Bucket sessions 2–4, 5–9, 10+ turns | Reveals length-dependent degradation hidden in short sets |
| Perturbation testing | Apply naturalistic changes to passing traces | Computes median brittleness score per release |
| Memory audit | Test store, retrieve, update, stale entries | Finds persistent-memory defects across sessions |

```python
import statistics

def n_minus_1_replay(agent, prefix_turns, failing_turn, samples=5):
    """If the failure disappears with full context in one prompt,
    it is a single-turn bug; otherwise replay the N-1 prefix."""
    one_shot = agent.single_prompt(prefix_turns + [failing_turn])
    if not one_shot.passes:
        return {"type": "single_turn_bug", "prefix_score": 0.0}
    # Genuinely multi-turn candidate: resample the failing turn after the prefix
    results = []
    for _ in range(samples):
        ctx = agent.replay(prefix_turns)
        results.append(agent.run_turn(ctx, failing_turn).passes)
    return {"type": "multi_turn", "prefix_score": sum(results) / samples}

def median_brittleness(agent, passing_traces, perturbations, max_k=10):
    """Median number of naturalistic perturbations to break a trace."""
    scores = []
    for trace in passing_traces:
        for k in range(1, max_k + 1):
            mutated = apply_perturbations(trace, perturbations, k)
            if not agent.rerun(mutated).passes:
                scores.append(k)
                break
        else:
            scores.append(max_k + 1)  # survived the budget
    return statistics.median(scores)
```

> [!question]- Think first: A long conversation fails at turn 8. You condense the failing turn and all relevant context into a single-turn prompt, and the model now answers correctly. Is this a single-turn or multi-turn failure, and what do you measure next?
> **Solution:** It is a genuinely multi-turn failure because the error depends on the cross-turn sequence. Replay the N−1 prefix up to turn 7 and sample multiple times to measure how often the model retains the constraint, then inspect anchoring, context truncation, and instruction drift. If the condensed prompt had failed instead, you would treat it as a single-turn bug and debug retrieval or grounding first.

## 3. Research, RAG, and synthesis agents

Research agents have expert disagreement, shifting ground truth, and long open-ended outputs. Combine three targeted checks — **groundedness** (every claim supported by retrieved source), **coverage** (essential facts and perspectives present), and **source quality** (authoritative primary sources) — plus exact-match factual anchors where an objectively correct answer exists, and calibrate the rubric against expert judgment. Classical retrieval formulas (Precision@k, Recall@k, MRR, NDCG@k, RAGAS faithfulness) live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]]. Retrieval-augmented generation conditions a generator on retrieved passages [5], and RAGAS formalizes automated faithfulness, answer relevance, and context relevance metrics for such systems [4].

> [!note] Formal definition — Groundedness, coverage, and source quality
> Let an answer contain claim set $C = \{c_1, \dots, c_m\}$ and let retrieved evidence be $E = \{e_1, \dots, e_n\}$. Define
>
> $$G = \frac{1}{m}\sum_{i=1}^{m} \mathbb{1}\!\left[\exists\, e_j \in E \text{ that entails } c_i\right], \qquad C_{\mathrm{cov}} = \frac{|F_{\text{required}} \cap F_{\text{found}}|}{|F_{\text{required}}|},$$
>
> and let $Q \in [0,1]$ be the average authority rating of cited sources.
>
> - $G$: groundedness, the fraction of answer claims entailed by retrieved evidence.
> - $C_{\mathrm{cov}}$: coverage of essential facts $F_{\text{required}}$ present in the answer.
> - $Q$: source-quality score, preferring primary and authoritative sources.
> - A strong report has high $G$, high $C_{\mathrm{cov}}$, high $Q$, and passes any exact-match factual anchors; a fluent unsupported answer can score high on $C_{\mathrm{cov}}$ but fails $G$.

For synthetic RAG datasets, split documents into the same chunks the retriever indexes, ask an LLM to extract a salient fact and write a question answered by it, then harden with **discriminative queries**: pick target chunk A, retrieve similar distractor chunks B and C that lack the answer, and generate a question only A answers [1]. Filter with a 1–5 realism prompt and supplement with **20–30 real logged user queries** — synthetic questions skew extractive and miss ambiguous, multi-hop, and judgment requests. Treat chunk size and overlap as tunable evaluation variables; the illustrative grid (256 tokens, 128 overlap winning with Recall@5 0.89 / NDCG@5 0.77) shows chunking alone can move metrics substantially [1]. Remember **lost-in-the-middle**: accuracy is U-shaped across 20 retrieved documents and can drop more than 30 points at the middle position [8].

Use **context swapping** as a cheap grounding diagnostic: replace retrieved context with an altered or contradictory fact from an unrelated topic and rerun the query. If the answer barely changes, the generator ignores retrieved evidence and relies on parametric knowledge — fix the prompt first ("answer only from the provided documents") before the retriever.

```mermaid
flowchart LR
    D["Source document"] --> C1["Chunk to retriever granularity"]
    C1 --> F["Extract salient fact"]
    F --> Q["Draft question answered by fact"]
    Q --> DIS["Discriminative hardening:<br/>target chunk A vs distractor chunks B, C"]
    DIS --> REAL["Filter with 1-5 realism prompt<br/>+ add 20-30 real user queries"]
    REAL --> GRID["Chunk-size/overlap grid search<br/>e.g., 256 tokens, 128 overlap"]
    GRID --> EVAL["Eval set: Recall@5, NDCG@5, faithfulness"]
```

*Figure 2: Synthetic RAG evaluation-set construction pipeline. Discriminative distractors prevent lexical overlap from trivially solving retrieval, and real logged queries restore the ambiguity and multi-hop structure that synthetic questions miss.*

> [!question]- Think first: You swap the retrieved context for an unrelated topic, rerun the query, and the answer barely changes. Which component is failing, and where do you fix it first?
> **Solution:** The generator is ignoring the retrieved context and answering from parametric knowledge, so this is a grounding failure rather than a retrieval failure. Fix the prompt first with an explicit instruction to answer only from the provided documents or to say the context is insufficient, then verify with a faithfulness judge. The fact that the answer might still look correct is why the swap diagnostic matters.

**BrowseComp**, **GAIA**, and **CORE-Bench** share the pattern "hard to find, easy to verify": designed to be difficult for agents yet verifiable once you have the answer, enabling binary grading despite open-ended search [1][7].

> [!warning] Technical rigor note
> Report retrieval metrics and generation metrics separately: a high Recall@5 of 0.95 can coexist with low answer faithfulness if the generator ignores passages, and a high faithfulness score can coexist with poor coverage if the answer only cites one safe fact. Also treat chunking-grid winners cautiously — a chunk setting tuned on synthetic questions can overfit to extractive queries; re-verify the winner on the 20–30 real queries before locking it.

## 4. Computer-use, browser, and multi-agent systems

Computer-use agents act through screenshots, clicks, typing, and scrolling. The cardinal rule: verify the **backend or OS outcome state**, never an on-screen confirmation banner — a confirmation page can appear even when the backend transaction failed. WebArena runs browser tasks on self-hosted sites and verifies backend state for data changes [3]; OSWorld evaluates full desktops across Ubuntu, Windows, and macOS by inspecting filesystem state, application configs, database contents, and UI properties [6]. Evaluate the DOM-versus-screenshot tradeoff too: DOM extraction is fast but token-heavy on large pages; screenshots are slower to execute but token-efficient for visual layouts. For multi-agent systems, evaluate the final outcome plus **handoff fidelity**, **loop/deadlock detection**, **duplicated work and token amplification**, and **root-cause credit assignment** to the specific agent that broke the chain [1].

*Table 3: The five agent archetypes and their primary oracles.*

| Archetype | Primary oracle | Secondary graders | Environment | Key benchmarks | Top failure mode |
|---|---|---|---|---|---|
| Coding | Sandboxed tests | Static analysis, state, rubric | Isolated repo container | SWE-bench Verified, Terminal-Bench, CORE-Bench | Passing test with unsafe or over-engineered patch |
| Tool / MCP | Tool-call correctness | Schema validation, abstention balance | Mock or sandboxed tools | BFCL, MCP catalogs, Code Mode | Wrong tool, wrong arguments, over-calling |
| Conversational | Resolved backend state | Interaction rubric, turn limit | Simulated user + mock backend | τ-bench, τ²-bench | Rude/confusing handling despite correct backend |
| Research | Grounded answer + anchors | Coverage, source quality | Retrieval corpus | GAIA, BrowseComp-style tasks, RAG eval sets | Unsupported claims, missing perspectives |
| Computer-use | Backend / OS state | Action trajectory, UI properties | Browser or full desktop VM | WebArena, OSWorld | Trusting on-screen confirmation over real state |

*Table 4: Multi-agent grading dimensions beyond final outcome.*

| Dimension | What to measure | Why it matters |
|---|---|---|
| Handoff fidelity | Information preserved across agent boundary | Dropped constraints cause downstream failure |
| Loop / deadlock detection | Repeated turns or agents waiting on each other | Burn tokens with no progress |
| Duplicated work & token amplification | Repeated sub-tasks, total tokens vs single-agent baseline | Masks cost regressions behind correct final answer |
| Root-cause credit assignment | Which agent introduced the first error | Outcome-only grade cannot localize the fix |

> [!question]- Think first: Two multi-agent runs produce the same wrong final answer. One took 4× the tokens and repeated a search three times. Why should the eval fail both on different grounds?
> **Solution:** Both fail the outcome check, but the second also fails the efficiency and duplication checks: repeated work and token amplification indicate coordination failure even when the final answer is unchanged. Add duplicate-task detection and a token-amplification ceiling so the eval distinguishes a reasoning error from an expensive coordination failure, and credit the first broken handoff for the fix.

## 5. Worked scenario: a conversational refund eval

This spec pairs an LLM user simulator (frustrated customer, order #4412, hidden goal to get a refund for a duplicate charge) with four graders: a state check on tickets and refunds, tool-call checks requiring `verify_identity`, `process_refund` within policy, and `send_confirmation`, a transcript turn limit of 10, and an LLM rubric for empathy, clear explanation, and policy grounding. Track turns, tool calls, tokens, TTFT, output tokens per second, and time to last token [1].

The five-archetype comparison table (Coding, Tool/MCP, Conversational, Research, Computer-use) maps each archetype to its primary oracle, secondary graders, environment, key benchmarks, and top failure mode. Coding and Tool/MCP center on executable tests and tool arguments; Conversational centers on resolved backend state plus interaction quality; Research centers on grounded answers with factual anchors; Computer-use centers on backend/OS state.

```mermaid
flowchart TD
    SIM["User simulator<br/>frustrated, order #4412, hidden refund goal"] --> AG["Support agent"]
    AG -->|"tool calls"| TC["tool_calls grader:<br/>verify_identity, process_refund, send_confirmation"]
    AG -->|"turns"| TL["transcript grader:<br/>max_turns = 10"]
    AG -->|"final state"| SC["state_check:<br/>tickets + refunds backend"]
    AG -->|"text"| RUB["llm_rubric:<br/>empathy, clarity, policy grounding"]
    TC --> P["Pass only if all graders pass"]
    TL --> P
    SC --> P
    RUB --> P
```

*Figure 3: Grader composition for a conversational refund evaluation. Backend state, tool constraints, turn limits, and rubric quality are combined conjunctively so a refund that resolves the case rudely or breaks policy still fails.*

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

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]].

### Question 1

What four components make a reliable LLM user simulator, and why must the goal be hidden?

> [!success]- Show solution
> **Answer:** A persona card, a hidden goal, stop conditions, and behavior rules for frustration and ambiguity. The goal stays hidden so the agent must elicit and infer it like in a real conversation, rather than reading it directly.
>
> **Why:** Without the hidden goal the eval stops measuring conversational capability, and without behavior rules the simulator drifts from realistic customer behavior.

### Question 2

Design the grader set for a phone-support agent that fixes billing errors. Name each grader and what it checks.

> [!success]- Show solution
> **Answer:** `state_check` for the corrected invoice in the backend, `tool_calls` for identity verification and the billing-adjustment call within policy limits, `transcript` with a `max_turns` limit, and an `llm_rubric` for empathy, clarity, and policy grounding.
>
> **Why:** Billing resolution requires both the outcome state and the interaction quality to be correct, and tool constraints prevent unauthorized changes.

### Question 3

A team generates synthetic RAG questions and sees Recall@5 of 0.95, yet real users still get wrong answers. What are two flaws in the synthetic set, what process hardens it, and what diagnostic proves the generator grounds in context?

> [!success]- Show solution
> **Answer:** Synthetic questions often copy the exact wording of their source chunk, which makes retrieval artificially easy, and they miss real ambiguity, multi-hop questions, and judgment calls. Harden the set with three-step discriminative queries — pick target chunk A, retrieve similar distractor chunks B and C, and generate a question only A answers — filter with a 1–5 realism prompt, and supplement with 20–30 real logged user queries. To prove grounding, swap retrieved context for an altered or contradictory fact from another topic; if the answer barely changes, the generator leaks parametric knowledge and the prompt needs an explicit context-only instruction.
>
> **Why:** Good synthetic recall can coexist with bad production retrieval and an ungrounded generator; validation on real queries and a context-swap check separate those failures.

### Question 4

An agent clicks "Submit order," sees a confirmation page, and stops. Is the eval passed? What must the grader check?

> [!success]- Show solution
> **Answer:** Not necessarily. The grader must verify backend state, such as the order existing in the database or filesystem, rather than trusting the confirmation page.
>
> **Why:** Confirmation banners can render even when the transaction failed, so outcome verification belongs in the backend, not the UI.

### Question 5

An agent passes short conversations but fails at turn 10. How do you isolate whether the failure is single-turn or multi-turn, and how do you measure brittleness across releases?

> [!success]- Show solution
> **Answer:** Condense the failing turn and all relevant context into a single-turn prompt. If it still fails, the bug is single-turn in disguise; if it now passes, the failure is genuinely multi-turn. Replay an N−1 prefix up to the failing turn and sample multiple times to measure retention and consistency, stratify results into 2–4, 5–9, and 10+ turn buckets, and run perturbation tests on passing traces (mid-conversation goal changes, added ambiguity, contradictions). Report the median brittleness score, the median number of perturbations needed to break a passing trace, and track it release over release.
>
> **Why:** Length-dependent failures hide in short test sets, and naturalistic perturbations expose fragility that exact-match conversations miss.

### Question 6

A multi-agent system produces a wrong final answer. What four extra dimensions should your eval inspect besides the final outcome?

> [!success]- Show solution
> **Answer:** Handoff fidelity, loop or deadlock detection, duplicated work and token amplification, and root-cause credit assignment to the specific agent that broke the chain.
>
> **Why:** Multi-agent failures are often created in the handoffs, so outcome-only grading hides where the chain actually broke.

### Question 7

An agent failed a τ²-bench task as written by exploiting a policy loophole, yet helped the user. What should you do with that eval?

> [!success]- Show solution
> **Answer:** Treat it as a grading gap and revise the rubric or task rather than penalizing the agent; the loophole may represent a better solution than the written policy.
>
> **Why:** Rigid graders that punish valid improvements destroy signal; when a capable agent finds a legitimate outside-the-rubric solution, update the eval.

### Question 8

A research agent produces a fluent report with no citations to two conflicting primary sources. Which checks in your research rubric will catch this, and how do you avoid penalizing legitimate disagreement?

> [!success]- Show solution
> **Answer:** Groundedness catches unsupported claims, coverage catches the missing second perspective, and source quality flags reliance on weak secondary sources. Legitimate expert disagreement should be handled by requiring the answer to present both positions with evidence rather than forcing a single ground truth; add exact-match anchors only where an objectively correct fact exists.
>
> **Why:** Open-ended research quality is multi-dimensional; a single accuracy score either ignores missing perspectives or wrongly punishes well-supported disagreement.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. Chapters 6–7 — conversational, research, and computer-use agent evaluation, user simulators, multi-turn diagnostics, synthetic RAG set construction.

[2] Shunyu Yao, Noah Shinn, Pedram Razavi et al. (2024). *$\tau$-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — multi-turn tool-agent-user benchmark with simulated users and policy-grounded grading.

[3] Shuyan Zhou, Frank F. Xu, Hao Zhu et al. (2023). *WebArena: A Realistic Web Environment for Building Autonomous Agents.* arXiv:2307.13854. https://arxiv.org/abs/2307.13854 — self-hosted realistic web environment whose tasks are verified through backend state.

[4] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — reference-free faithfulness, answer-relevance, and context-relevance metrics for RAG.

[5] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — introduces retrieval-augmented generation with a parametric generator and non-parametric retriever.

[6] Tianbao Xie, Danyang Zhang, Jixuan Chen et al. (2024). *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments.* arXiv:2404.07972. https://arxiv.org/abs/2404.07972 — evaluates desktop agents on real operating systems by inspecting filesystem, config, and database state.

[7] Grégoire Mialon, Clémentine Fourrier, Craig Swift et al. (2023). *GAIA: a benchmark for General AI Assistants.* arXiv:2311.12983. https://arxiv.org/abs/2311.12983 — real-world assistant questions that are hard to solve yet easy to verify.

[8] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — shows U-shaped accuracy across long contexts and multi-document positions.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Evaluation harness architecture and frameworks]]
