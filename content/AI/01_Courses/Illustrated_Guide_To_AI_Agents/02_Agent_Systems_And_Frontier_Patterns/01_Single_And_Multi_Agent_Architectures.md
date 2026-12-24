---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8 — Book blueprint Chapters 6 (The LLM Agent) and 8 (Multi-agent Collaboration); chapters marked unavailable in the Early Release"
  - "Shunyu Yao, Jeffrey Zhao, Dian Yu, et al. (2022) — ReAct: Synergizing Reasoning and Acting in Language Models"
  - "Noah Shinn, Federico Cassano, Edward Berman, et al. (2023) — Reflexion: Language Agents with Verbal Reinforcement Learning"
  - "Shunyu Yao, Dian Yu, Jeffrey Zhao, et al. (2023) — Tree of Thoughts: Deliberate Problem Solving with Large Language Models"
  - "Jason Wei, Xuezhi Wang, Dale Schuurmans, et al. (2022) — Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"
  - "Xuezhi Wang, Jason Wei, Dale Schuurmans, et al. (2022) — Self-Consistency Improves Chain of Thought Reasoning in Language Models"
  - "Aman Madaan, Niket Tandon, Prakhar Gupta, et al. (2023) — Self-Refine: Iterative Refinement with Self-Feedback"
  - "Qingyun Wu, Gagan Bansal, Jieyu Zhang, et al. (2023) — AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation"
  - "Yilun Du, Shuang Li, Antonio Torralba, et al. (2023) — Improving Factuality and Reasoning in Language Models through Multiagent Debate"
  - "Taicheng Guo, Xiuying Chen, Yaqi Wang, et al. (2024) — Large Language Model based Multi-Agents: A Survey of Progress and Challenges"
  - "Charlie Snell, Jaehoon Lee, Kelvin Xu, et al. (2024) — Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters"
related:
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents — course index]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents|04 — Multimodal, coding, fine-tuning, and SLM agents]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent loops, planning, and ACI]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|Multi-agent systems and autonomy]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and verification]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and human-in-the-loop]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent benchmarks and archetypes]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass^k and evaluation statistics]]"
tags:
  - ai
  - agents
  - workflows
  - react
  - reflexion
  - tree-of-thoughts
  - multi-agent
  - autogen
  - reliability
  - illustrated-guide-to-ai-agents
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Single- and multi-agent architectures

> Up: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]] · Theme: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|02 — Agent Systems and Frontier Patterns]] · Prev: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]] · Next: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents|04 — Multimodal, coding, fine-tuning, and SLM agents]]

> [!abstract] Abstract
> Book Chapters 4–5 gave an agent memory and tools; Book Chapter 6 turns them into a control loop that plans, acts, reflects, and stops, while Chapter 8 distributes that loop across multiple cooperating agents [1]. Because both chapters are marked unavailable in the Early Release PDF, this companion blueprint chapter synthesizes the announced topics from verified primary research. It contrasts deterministic workflows with autonomous reasoning–acting loops [1], derives ReAct interleaving [2], verbal-reflection learning in Reflexion [3], the search over thoughts in Tree of Thoughts [4], and self-refinement [7], then shows why reliability compounds multiplicatively across steps ($p^n$) and why guardrails, verification gates, and step budgets are architectural requirements rather than add-ons. It compares multi-agent topologies — orchestrator–worker, AutoGen-style group conversation [8], peer debate [9], and handoffs — using the coordination dimensions of Guo et al. [10], and closes with trajectory-level evaluation using pass^k reliability and agent benchmarks [16].

**In one sentence:** Start with the simplest deterministic workflow that satisfies the task, add an autonomous loop only when the next step is genuinely unknown, and add additional agents only when context isolation, specialization, or independent verification justifies the coordination cost.

**If you remember only one thing:** Agency is a cost. Every autonomous step multiplies failure probability $p^n$ and multiplies token spend; multi-agent systems add communication overhead and new failure modes. Choose the least autonomous, most verifiable topology that solves the task.

> [!info] New to agent architectures?
> A deterministic workflow is a factory assembly line: every station does one fixed job in a fixed order, and the output of station three always goes to station four. An autonomous agent is a troubleshooting technician who inspects the machine, decides which tool to pick up next, and changes plan when a test fails. A multi-agent system is a team of technicians with walkie-talkies: more expertise can be brought in, but they now spend time talking, can misunderstand each other, and can pass a mistake from one to the next.

```mermaid
flowchart LR
    A["Prompt chain: fixed sequence of LLM calls"] --> B["Router: classify request to one branch"]
    B --> C["Parallelization: independent calls fan out and merge"]
    C --> D["Orchestrator-worker workflow: fixed delegation + synthesis"]
    D --> E["Single autonomous agent: ReAct loop with tools"]
    E --> F["Reflective agent: Reflexion / Self-Refine / Tree of Thoughts"]
    F --> G["Multi-agent system: roles, debate, handoffs, group chat"]
    classDef low fill:#e8f4f8,stroke:#2a6f97;
    classDef high fill:#fdecea,stroke:#c0392b;
    class A,B,C,D low;
    class E,F,G high;
```

*Figure 1: The autonomy spectrum for LLM systems, ordered from deterministic workflows to single autonomous agents to multi-agent collaboration. Moving right increases flexibility but also increases latency, token cost, nondeterminism, and the number of places where a trajectory can fail [1][10].*

## 1. Workflows versus autonomous agents

An LLM application can be organized as a **workflow**, where the control flow is written by developers in code, or as an **agent**, where an LLM loop decides the next action from the current state [1]. The distinction is where control flow lives: in the workflow it is explicit in code and testable; in the agent it is induced at runtime from model outputs and must be constrained by budgets, schemas, and verification.

Canonical workflow patterns include prompt chaining (sequential decomposition with optional programmatic gates), routing (classify an input and dispatch to a specialized prompt or model), parallelization (independent subtasks or voting run concurrently), and orchestrator–worker workflows where a lead call dynamically delegates a fixed set of workers and synthesizes their results. These patterns are still appropriate when the task decomposes predictably; an agent loop is justified when the number or order of steps depends on observations the developer cannot enumerate in advance [1].

> [!note] Formal definition — Workflow, agent loop, and multi-agent system
> A **workflow** computes a fixed sequential or graph-structured composition of calls $W = f_k \circ \dots \circ f_1$ with control flow determined at design time. A **single-agent loop** computes a trajectory
>
> $$s_{t+1} = E(s_t, a_t), \qquad a_t \sim \pi_\theta(\cdot \mid \mathcal{C}(s_t)), \qquad t = 0, 1, \dots, T-1,$$
>
> until a termination predicate $\text{done}(s_t)$ holds or a budget $T$ is exhausted.
>
> - $s_t$: environment plus agent state (history, memory, tool results).
> - $a_t$: action from the allowed tool/answer space, chosen by the LLM policy.
> - $E$: deterministic or stochastic environment transition with observation feedback.
> - $\mathcal{C}(s_t)$: the context assembled by the memory policy.
>
> A **multi-agent system** is a set of $N$ such loops with a communication function $m_{ij}(t)$ exchanging messages between agents $i$ and $j$ under a coordination topology and shared termination rule [1][10].

*Table 1: Workflows versus autonomous agents versus multi-agent systems [1][8][10].*

| Dimension | Deterministic workflow | Single autonomous agent | Multi-agent system |
|---|---|---|---|
| Control flow locus | Developer code / graph | Runtime model policy | Runtime policies plus inter-agent protocol |
| Predictability | High; replayable trajectories | Moderate; path varies | Low; emergent paths and messages |
| Task fit | Known decomposition, fixed pipeline | Open-ended multi-step tasks with unknown next action | Large tasks needing specialization, parallel search, or verifier roles |
| Cost & latency | Lowest, bounded | Variable; grows with steps and reasoning tokens | Highest; messages and duplicated context |
| Dominant failure | Brittle to out-of-distribution inputs | Error compounding $p^n$, loops, wrong tool choice | Miscommunication, coordination deadlock, error propagation between agents |
| Verification | Unit tests per fixed stage | Trajectory budgets, tool validation, checkpoints | Plus inter-agent acceptance checks and shared-state consistency |

> [!question]- Think first: A team wants to build an "AI analyst" that always (1) pulls a CSV, (2) computes summary statistics, (3) produces three charts, and (4) writes a markdown report. Should this be an autonomous multi-agent swarm or a workflow? Justify using the control-flow definition.
> **Solution:** It should be a deterministic workflow. The stages, their order, and their dependencies are known at design time; no runtime observation changes what comes next. Writing the pipeline in code gives lower latency, lower cost, reproducible outputs, and per-stage unit tests. Reserve agency for cases where the next step genuinely depends on intermediate observations, such as deciding which anomalies to investigate after inspecting the statistics.

## 2. Single-agent reasoning and acting patterns

### 2.1 Chain-of-thought and self-consistency

**Chain-of-thought (CoT) prompting** elicits intermediate reasoning steps as part of the model output, which substantially improves multi-step arithmetic, commonsense, and symbolic reasoning on sufficiently large models [5]. **Self-consistency** samples multiple independent CoT reasoning paths and selects the most frequent final answer by majority vote, exploiting the observation that diverse reasoning paths often converge on the correct answer [6]. Both are pure test-time computation: they spend more tokens on a single call or on parallel calls rather than changing the loop or environment.

### 2.2 ReAct: reasoning intertwined with action

**ReAct** interleaves thoughts, actions, and observations so the model can plan, call a tool, inspect the result, and revise [2]. It unifies reasoning and acting in one trajectory and reduces hallucination compared with reasoning-only or acting-only baselines on knowledge-intensive and interactive tasks [2]. The mechanics of the loop and its harness are detailed in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]] §4.2.

### 2.3 Reflexion and Self-Refine: verbal feedback loops

**Self-Refine** has a single model generate an initial output, provide itself with feedback, and revise iteratively without additional training [7]. **Reflexion** extends feedback across task attempts: an **Actor** generates a trajectory, an **Evaluator** scores it (via tests, a heuristic, or another model), and a **Self-Reflection** module converts the evaluation into a concise verbal lesson stored in an episodic memory buffer; the Actor then retries with that reflection in context [3]. Reflexion is "verbal reinforcement learning" because the policy's weights are unchanged — the experience signal is stored as text and conditions later attempts [3].

The key architectural difference from ReAct is the time scale of feedback: ReAct reacts to observations *within* one episode; Reflexion accumulates lessons *across* episodes for a repeated task. This makes Reflexion powerful for iterative coding or decision tasks where evaluation is available, but it depends on an accurate evaluator: a wrong evaluation injects a misleading reflection that persists across retries.

```mermaid
flowchart TB
    subgraph COT["Chain-of-Thought / Self-Consistency"]
        Q1["Question"] --> R1["Reasoning steps T1...Tk"] --> A1["Answer / majority vote"]
    end
    subgraph REACT["ReAct episode"]
        Q2["Task"] --> T["Thought"]
        T --> ACT["Action: tool call"]
        ACT --> OBS["Observation"]
        OBS --> T
        T --> FIN["Finish answer"]
    end
    subgraph REFLEX["Reflexion across attempts"]
        ACTOR["Actor generates trajectory"] --> EVAL["Evaluator: tests or score"]
        EVAL --> REFL["Self-reflection: verbal lesson"]
        REFL --> MEM["Episodic memory buffer"]
        MEM --> ACTOR
    end
    subgraph TOT["Tree of Thoughts"]
        ROOT["Root thought"] --> C1["Candidate thoughts"]
        ROOT --> C2["Candidate thoughts"]
        C1 --> E1["Evaluate + keep best"]
        C2 --> E1
        E1 --> DEEPER["Expand depth-first or breadth-first"]
        DEEPER --> VOTE["Final answer / vote"]
    end
```

*Figure 2: Four single-agent inference-time patterns: linear CoT/self-consistency [5][6], ReAct interleaving with tools [2], Reflexion's actor–evaluator–reflection loop across attempts [3], and Tree of Thoughts branching search with state evaluation [4].*

### 2.4 Tree of Thoughts: deliberate search over intermediate thoughts

**Tree of Thoughts (ToT)** generalizes CoT from a left-to-right chain into a search tree whose nodes are coherent intermediate "thoughts" — partial solutions of a problem [4]. At each node a thought generator proposes candidate continuations; a state evaluator scores or votes on them; a search algorithm (breadth-first or depth-first with backtracking) expands the most promising branches and prunes the rest [4]. On tasks that require lookahead or backtracking, such as the Game of 24, ToT with a capable model substantially outperforms CoT prompting [4].

> [!note] Formal definition — Tree of Thoughts search
> A ToT search is a tuple $(\mathcal{S}, \mathcal{G}, V, \text{Search})$, where $\mathcal{S}$ is the space of partial solution states (thoughts), $\mathcal{G}(s) \subseteq \mathcal{S}$ generates candidate successor thoughts from state $s$, $V: \mathcal{S} \to \mathbb{R}$ evaluates a state's promise, and $\text{Search}$ is BFS or DFS with a beam or value threshold.
>
> $$s^* = \arg\max_{s \in \mathcal{F}} V(s), \qquad \mathcal{F} = \{s : \text{terminal}(s)\},$$
>
> - $\mathcal{S}$: partial thoughts, each generated by the LLM from a parent state.
> - $\mathcal{G}$: LLM proposal or sampling of $k$ candidate next thoughts.
> - $V$: LLM self-evaluation (e.g., sure/maybe/impossible votes) or a domain value.
> - $\text{Search}$: beam width or DFS steps bound exploration; total LLM calls scale with branching factor times depth [4].

```python
import math

def tot_beam_search(start, target, successors, heuristic, beam=2, max_depth=4):
    """Beam-search Tree of Thoughts on a small state space.
    successors(state) -> list of (next_state, action_label)
    heuristic(state, target) -> lower is more promising."""
    frontier = [(start, [str(start)])]
    expanded = 0
    for depth in range(1, max_depth + 1):
        candidates = []
        for state, path in frontier:
            for nxt, label in successors(state):
                expanded += 1
                candidates.append((nxt, path + [label]))
        if not candidates:
            break
        goal = next((p for s, p in candidates if s == target), None)
        if goal:
            return {"found": True, "depth": depth, "path": goal, "expanded": expanded}
        candidates.sort(key=lambda item: heuristic(item[0], target))
        frontier = candidates[:beam]
    return {"found": False, "expanded": expanded}

# Graph: nodes A..Z with edges weighted like puzzle moves.
graph = {
    "A": [("B", "A->B"), ("C", "A->C")],
    "B": [("D", "B->D"), ("E", "B->E")],
    "C": [("E", "C->E"), ("F", "C->F")],
    "D": [("G", "D->G")],
    "E": [("G", "E->G"), ("H", "E->H")],
    "F": [("H", "F->H")],
    "G": [("Z", "G->Z")],
    "H": [("Z", "H->Z")],
}
h = {"A": 4, "B": 3, "C": 3, "D": 2, "E": 2, "F": 3, "G": 1, "H": 1, "Z": 0}
result = tot_beam_search("A", "Z", lambda s: graph.get(s, []),
                         heuristic=lambda s, t: h[s], beam=2, max_depth=4)
print(result)
# {'found': True, 'depth': 4, 'path': ['A', 'A->B', 'B->D', 'D->G', 'G->Z'], 'expanded': 11}
```

Test-time compute scaling is the unifying economics behind these patterns: allocating more tokens to search, sampling, or revision at inference can sometimes outperform spending that compute on larger model parameters, but returns are task-dependent and non-monotonic without a good verifier [11]. The atomic note [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|agent loops, planning, and ACI]] covers loop termination and agent–computer interface design in depth.

*Table 2: Single-agent reasoning patterns compared [2][3][4][5][6][7][11].*

| Pattern | Extra test-time compute | Needs external feedback? | Best for | Main risk |
|---|---|---|---|---|
| Chain-of-thought [5] | Linear in reasoning tokens | No | Clear multi-step reasoning | Confident wrong reasoning chains |
| Self-consistency [6] | $k$ parallel samples | No | Answerable questions with discrete answers | Cost multiplies by $k$; correlated errors |
| ReAct [2] | Scales with tool steps | Yes (observations) | Knowledge lookup, interactive tasks | Tool errors and loops; context growth |
| Reflexion [3] | Multiple episodes | Yes (evaluator) | Repeatable tasks with test feedback | Bad evaluator poisons memory |
| Self-Refine [7] | Multiple revisions | Self-feedback only | Polishing outputs | Self-feedback misses factual errors |
| Tree of Thoughts [4] | Branching search | Optional evaluator | Lookahead / backtracking puzzles | High token cost; evaluator quality bound |

> [!question]- Think first: Two agents solve the same coding task. Agent A uses ReAct with a test runner in one episode; Agent B uses Reflexion with the same test runner over five attempts. Which configuration is preferable when the model's first attempt passes only 40% of tests, and what property should you verify before trusting the reflection buffer?
> **Solution:** Reflexion is preferable when attempts are cheap and a reliable evaluator produces actionable feedback, because each failed attempt yields a textual lesson about the specific bug or missing case that conditions the next attempt [3]. ReAct within one episode can also use test output, but it may loop without consolidating lessons across attempts. Before trusting the reflection buffer, verify that the evaluator is accurate (tests actually reflect the spec, no flaky tests), that reflections are concise and task-scoped, and that stale or incorrect lessons can be cleared so a bad self-critique does not persist.

## 3. Reliability compounding and guardrails

If each step of a trajectory succeeds independently with probability $p$, an $n$-step task succeeds end to end with

$$P_{\text{success}}(n) = p^{n}, \qquad P_{\text{success with recovery}} = \left[p + g(1-p)\,p_{\text{retry}}\right]^{n},$$

- $p$: per-step success probability, including silent and detected failures.
- $n$: number of dependent steps in the trajectory.
- $g \in [0,1]$: fraction of failed steps intercepted by a verification gate capable of detecting the failure.
- $p_{\text{retry}}$: probability the retried step succeeds (often higher with error feedback in context).
- The formula assumes independence for intuition; real trajectories have correlated failures, so treat it as a design bound, not a forecast.

The numbers are unforgiving. At $p = 0.95$, five dependent steps give $0.95^5 = 0.774$, ten steps give $0.599$, and twenty steps give only $0.358$. At $p = 0.99$, ten steps give $0.904$ and twenty steps give $0.818$. Improving per-step reliability by a few points, or adding a gate that intercepts half of failures, changes outcomes more than adding another agent to the system.

```python
def end_to_end(p, n, gate_detect=0.0, p_retry=None):
    """Success of n dependent steps, optionally with one verification-gated retry."""
    if p_retry is None:
        p_retry = p
    effective = p + gate_detect * (1 - p) * p_retry
    return p ** n, effective ** n

for p in (0.99, 0.97, 0.95):
    base, gated = end_to_end(p, n=12, gate_detect=0.5)
    print(f"p={p}: base={base:.3f}, half-detected-gate={gated:.3f}")
# p=0.99: base=0.886, half-detected-gate=0.941
# p=0.97: base=0.694, half-detected-gate=0.830
# p=0.95: base=0.540, half-detected-gate=0.727
```

> [!warning] Production / technical rigor note
> The independence assumption behind $p^n$ is optimistic. Real failures cluster — a tool outage, a prompt regression, or a context overflow affects many steps at once — and correlated errors make end-to-end success diverge from the product formula. The formula is a design bound for motivating per-step verification and budgets, not a forecast. Silent failures that the verification gate cannot detect are especially dangerous because they consume the retry budget without improving outcomes.

**Guardrails** are the mechanisms that make $g$ high and bound the blast radius of the $(1-g)$ failures that slip through. They operate at three layers: input controls (authentication, rate limits, prompt-injection filtering, request scoping), execution controls (schema validation, least-privilege tool permissions, sandboxing, dry runs, human approval for irreversible actions, step/token/wall-clock budgets, circuit breakers), and output controls (verification tests, citations, policy filters, structured error reporting). The canonical atomic note [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|guardrails, OWASP, and human-in-the-loop]] carries the full control catalog.

**Bad:** a 25-step autonomous loop with no step budget, retrying failures blindly, letting the model write and execute shell commands with production credentials, and judging success by reading the final answer.

**Good:** the shortest workflow that works, explicit step/token budgets, typed tool validation, verification gates after each state change, idempotency for side effects, human approval for destructive actions, and trace-level evaluation that separates detection failures from recovery failures.

> [!question]- Think first: A team adds a second reviewer agent after every step of a 12-step pipeline. Per-step success is $p=0.95$, and independent review detects 80% of errors and fixes all detected errors. Compute the new effective per-step success and overall success. What assumption could make this look better on paper than in production?
> **Solution:** Effective per-step success is $0.95 + 0.8(0.05)(1.0) = 0.99$ (assuming a detected error is fixed with certainty), so overall success is $0.99^{12} \approx 0.886$ versus $0.95^{12} \approx 0.540$. On paper this assumes the reviewer catches errors independently and never introduces new ones. In production, reviewer errors correlate with the actor's errors (same base model or shared blind spots), the reviewer may rubber-stamp plausible mistakes, review adds latency and cost, and "fixed" outputs can create new failures. Measure actual detection rate and false positives on held-out traces.

## 4. Multi-agent collaboration topologies

Multi-agent systems exist for three legitimate reasons: **context isolation** (each agent handles a smaller, focused context), **specialization** (distinct prompts, tools, or models for distinct roles), and **parallel or independent exploration** (multiple proposals or verification perspectives) [1][10]. They also introduce a new cost layer: coordination messages, duplicated context, termination and deadlock management, and error propagation between agents.

Guo et al. survey LLM-based multi-agent systems along three dimensions — the agents (profiles, memory, planning, action), how agents communicate (architecture, message content, protocol), and what capabilities the system achieves (e.g., parallel task solving, verification, emergent behavior) — and highlight challenges including coordination cost, evaluation difficulty, and disagreement resolution [10].

```mermaid
flowchart TB
    subgraph OW["Orchestrator-worker / supervisor"]
        ORC["Orchestrator: plan, delegate, synthesize"] --> W1["Worker 1: isolated context"]
        ORC --> W2["Worker 2: isolated context"]
        ORC --> W3["Worker 3: isolated context"]
        W1 --> ORC
        W2 --> ORC
        W3 --> ORC
    end
    subgraph DB["Peer debate"]
        P1["Agent A: proposal"] <--> P2["Agent B: critique"]
        P2 <--> P3["Agent C: critique"]
        P1 <--> P3
        P3 --> JUDGE["Judge / consensus aggregation"]
    end
    subgraph GC["AutoGen-style group chat"]
        GM["Group chat manager selects next speaker"] --> A1["Planner agent"]
        GM --> A2["Coder agent"]
        GM --> A3["Executor agent: runs tests"]
        A1 --> GM
        A2 --> GM
        A3 --> GM
    end
    subgraph HO["Handoffs (state machine)"]
        T["Triage agent"] -->|"transfer_to_support"| S["Support agent"]
        T -->|"transfer_to_billing"| B["Billing agent"]
        S -->|"done"| END["Reply / close"]
        B -->|"done"| END
    end
```

*Figure 3: Four multi-agent topologies. Orchestrator–worker centralizes planning and context isolation; peer debate exchanges critiques; AutoGen-style group chat uses a manager or speaker-selection policy; handoffs implement explicit routing between specialized agents with named transfer actions [1][8][9].*

### 4.1 Orchestrator–worker and hierarchical supervision

In an orchestrator–worker topology, a lead agent owns the task plan, delegates bounded subtasks to workers with isolated contexts, and synthesizes their reports. This matches the context-engineering argument in Chapter 4: a summarization subagent receives only the documents it must summarize, keeping its context small and testable while the orchestrator keeps the plan and final answer [1]. Hierarchical supervision stacks this pattern: a top supervisor delegates to mid-level leads that each manage workers. It scales context management but adds latency per level and requires careful task specification and result validation.

### 4.2 AutoGen-style group conversation

**AutoGen** frames multi-agent applications as conversation among configurable agents, including LLM-backed assistant agents and tool/code-execution agents, coordinated by a group chat manager that decides which agent speaks next [8]. Conversation is the coordination substrate: agents exchange messages, run code via execution agents, and check outcomes in a loop until a termination condition is satisfied [8]. AutoGen's practical value is that it lowers the cost of wiring role-specific agents and executable feedback together; its risk is that unbounded conversation can cycle, accumulate cost, or let a dominant agent override others without a clear stopping criterion [8].

### 4.3 Peer debate

**Multi-agent debate** has multiple model instances propose answers, then iteratively read and critique one another's responses across rounds; a final answer is aggregated or extracted [9]. The original study reports improvements in factuality and reasoning across tasks as agents converge through debate, even though all agents may use the same base model instance [9]. Debate is best understood as test-time compute plus diversity of reasoning paths with cross-critique; its benefits depend on agent diversity (different prompts, temperatures, or evidence), a clear stopping rule, and a judge that is not fooled by confident but wrong arguments.

### 4.4 Handoffs and shared-state (blackboard) systems

**Handoffs** implement explicit transfer of control from one agent to another, often as a state machine with named transfer actions (`transfer_to_billing`) and a current active agent carried in shared state. Handoffs suit customer-service or triage workflows where each request belongs to a known specialist; they keep context transfer intentional and auditable, at the cost of rigid routing and risk of ping-ponging between agents if transfer conditions are ambiguous. **Blackboard** or shared-artifact systems let agents read and write a shared workspace (for example files, a plan document, or a task board); coordination happens through artifacts rather than chat messages. This is natural for coding agents sharing a repository, but requires write conflict resolution and access control.

*Table 3: Multi-agent topologies compared [1][8][9][10].*

| Topology | Coordination mechanism | Message complexity | Strength | Typical failure |
|---|---|---|---|---|
| Orchestrator–worker | Delegation + synthesis | $2N$ per round ($O(N)$) | Context isolation, clear ownership | Orchestrator bottleneck; vague task specs |
| Hierarchical supervisor | Nested delegation | $O(N)$ plus levels | Scales large decompositions | Latency and loss of detail across levels |
| Peer debate | Broadcast critiques | $O(N^2)$ per round | Error correction through diverse challenges | Groupthink, sycophancy, token blowup |
| AutoGen group chat | Manager-selected speaker turns | Up to $O(N T)$ over $T$ turns | Flexible role mixing plus code execution | Cycling, no termination, dominant speaker |
| Handoffs | Explicit routing actions | $O(1)$ per transfer | Auditability, small contexts | Routing errors, transfer ping-pong |
| Blackboard / shared artifacts | Read/write shared workspace | Depends on artifact access | Durable shared state, parallel work | Write conflicts, stale state |

The message-count difference is structural. With $N$ workers and an orchestrator, one round costs $N$ task assignments plus $N$ reports: $O(N)$ messages. A peer mesh where each of $N$ agents sends a critique to every other agent each round costs $N(N-1)$ messages per round, $O(N^2)$; for $N=6$ that is 30 directed messages per round versus 12 for the orchestrator hub, and every message carries tokens that must be generated, transmitted, and attended to. This is why debate is usually limited to small $N$ and few rounds.

### 4.5 Inter-agent context, memory, and protocols

Multi-agent systems multiply the context-engineering problem: not only must each agent's context be bounded, but inter-agent messages become shared context and can leak private data, duplicate work, or confuse instructions [1]. Practical rules follow from this: pass typed artifacts rather than raw conversation dumps, keep a single owner for each shared file or state variable, version plans and requirements as shared documents, and require agents to return structured results with evidence. Protocol standardization matters here: MCP connects agents to tools and data sources, while agent-to-agent protocols (such as A2A) standardize how agents discover and delegate to one another. The canonical atomic notes [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|multi-agent systems and autonomy]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems|A2A, skills, and tool ecosystems]] cover these protocols in depth.

> [!question]- Think first: A six-agent peer debate costs 30 directed messages per round and three rounds per task. Your orchestrator–worker design uses one coordinator with five workers and one synthesis round. The debate improves accuracy by 2 points on your eval while tripling cost. Which design would you ship and what experiment would change your mind?
> **Solution:** Ship the orchestrator–worker design unless the 2-point gain is on the critical safety or accuracy threshold for the task; tripled cost and latency must be justified by a material success improvement, not a marginal average. The experiment that could change the decision: measure accuracy and cost per successful task on the actual deployment distribution, including cases where the single coordinator fails, and test a cheaper diversity mechanism (e.g., a single verifier/critic agent) that might capture most of the debate gain at $O(N)$ cost.

## 5. Evaluation of single- and multi-agent systems

Agent evaluation differs from single-response evaluation because the unit of analysis is a **trajectory**: tool calls, observations, intermediate states, cost, and termination matter as much as the final text [1]. Three complementary families of evidence are needed.

### 5.1 Benchmarks for different archetypes

*Table 4: Agent benchmarks and what they measure [12][13][14][15][16][17].*

| Benchmark | Environment / task archetype | Scoring | Key property measured |
|---|---|---|---|
| SWE-bench [12] | Real GitHub issues over repository snapshots | Run fail-to-pass tests on submitted patch | End-to-end coding resolution, not just patch similarity |
| WebArena [13] | Self-hosted realistic websites | Programmatic task success checks | Autonomous web navigation and action planning |
| OSWorld [14] | Real desktop OS with GUI and shell | Execution-based validation scripts | Multimodal computer use in open-ended environments |
| GAIA [15] | Real-world assistant questions requiring tools and reasoning | Exact-match short answers | General assistant capability across modalities and tools |
| τ-bench [16] | Dynamic tool–agent–user domains with policies | Database state checks plus policy compliance | Reliable tool–user interaction and rule following |
| MT-Bench / LLM-as-a-judge [17] | Open-ended multi-turn prompts | Judge model scoring against human preferences | Conversational quality where programmatic checks are hard |

LLM-as-a-judge benchmarks such as MT-Bench make open-ended evaluation scalable, but they agree imperfectly with human preferences and exhibit position, verbosity, and self-enhancement biases; they should be calibrated against human labels and paired with deterministic checks wherever an executable verifier exists [17].

### 5.2 Reliability: pass@k versus pass^k

Many agent evals report average success over trials, which hides inconsistency. Two curves answer different questions:

$$\text{pass@}k = \mathbb{P}(\text{at least one of } k \text{ trials succeeds}) = 1 - (1 - q)^k, \qquad \text{pass}^k = \mathbb{P}(\text{all } k \text{ trials succeed}) = q^k,$$

- $q$: single-trial success probability for a task, assuming independent trials.
- $\text{pass@}k$: capability with retries; increases with $k$ toward 1.
- $\text{pass}^k$: reliability without retries; decreases with $k$ toward 0.
- For heterogeneous tasks, average per-task estimates across the evaluation set, as in τ-bench's reliability metric [16].

```python
def pass_at_k(q, k):
    return 1 - (1 - q) ** k

def pass_pow_k(q, k):
    return q ** k

for q in (0.9, 0.8, 0.6):
    print(f"q={q}: pass@3={pass_at_k(q,3):.3f}, pass^3={pass_pow_k(q,3):.3f}")
# q=0.9: pass@3=0.999, pass^3=0.729
# q=0.8: pass@3=0.992, pass^3=0.512
# q=0.6: pass@3=0.936, pass^3=0.216
```

A task with $q=0.8$ looks strong under pass@3 (0.992 with retries) but only passes all three attempts 51.2% of the time. Production agents that must behave consistently need pass^k reporting plus trace-level error analysis; the atomic note [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass^k and evaluation statistics]] derives the estimators and confidence intervals.

For example, an agent that passes 85% of single runs still falls short of a 95% first-attempt requirement; a single verification-gated retry with 90% detection raises effective success to $0.85 + 0.9(0.15)(0.85) = 0.96475$, but only if the gate detects failures and retries add no side effects. Measure detection rate and pass^k on held-out tasks rather than assuming a perfect gate.

### 5.3 Trajectory-level diagnostics

Useful metrics beyond final success include step count, tokens per successful task, tool-error rate, recovery rate after error, loop/repeat rate, guardrail trigger rate, human-escalation rate, and cost distribution. Traces should record the exact context, tool calls, model versions, and observations for replay, because agent failures are often caused by a single earlier wrong observation or a context omission that the final answer hides. The [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] course develops error analysis, dataset design, grader calibration, and production CI in depth.

## 6. Choosing a topology and shipping it

*Table 5: Design decision guide from task structure to topology [1][10].*

| Task property | Preferred starting design | Why |
|---|---|---|
| Fixed, known sequence of stages | Prompt chain or graph workflow | Deterministic, testable, cheapest |
| Distinct input classes with different handlers | Router plus specialized workflows | Clear branching with bounded per-branch logic |
| Independent subtasks with a stable fan-out | Parallelization / orchestrator–worker workflow | Latency reduction without autonomous surprises |
| Next step depends on tool observations | Single ReAct loop with budgets and validation | Necessary adaptivity with one context to debug |
| Repeated attempts with executable feedback | Reflexion-style loop | Lessons across attempts improve success when evaluator is trustworthy |
| Large search space needing lookahead | Tree of Thoughts with bounded beam | Backtracking improves difficult reasoning at higher token cost |
| Whole-context overload or many independent domains | Orchestrator with isolated specialist agents | Context isolation and specialization justify coordination |
| Need independent error checking on high-stakes answer | One verifier/critic agent or short debate | Diversity of critique can catch errors, at $O(N^2)$ cost |
| Requests naturally route to specialists | Handoffs state machine | Explicit auditable transfer, small contexts |

A pragmatic build order is: (1) specify the task and success criteria with an automatic verifier or rubric; (2) implement the simplest deterministic workflow; (3) measure per-step failure modes on real traces; (4) introduce a single autonomous loop only for the steps that require runtime decisions; (5) add a verifier or a second agent only where measured errors justify the coordination cost; and (6) enforce budgets, permissions, approvals, and observability before any production traffic [1][10].

**Bad:** "We'll use five agents so they check each other" with no task spec, no verifiers, no termination rule, and no per-step metrics.

**Good:** "This workflow has three deterministic stages and one ReAct step; the ReAct step has a 6-step budget, schema-validated tools, a post-edit test gate, and human approval before merge; evaluation reports pass^3 and cost per successful task."

## Key takeaways

- Control flow is the core design choice: workflows encode it in code; agents induce it at runtime from model outputs; multi-agent systems coordinate several induced loops [1].
- CoT and self-consistency spend test-time tokens on reasoning; ReAct grounds reasoning in tool observations; Reflexion stores verbal lessons across attempts; Tree of Thoughts searches over evaluated partial solutions [2][3][4][5][6][11].
- Reliability compounds multiplicatively: $p^n$ falls quickly with trajectory length, and verification gates that detect failed steps can substantially raise effective per-step success [1].
- Guardrails — input controls, execution controls, budgets, approvals, and output verification — are architectural requirements for bounded blast radius [1].
- Multi-agent systems are justified by context isolation, specialization, or independent verification; they add coordination cost, message overhead, and new failure modes [1][8][10].
- Topologies differ mechanically: orchestrator–worker is $O(N)$ messages per round, peer debate is $O(N^2)$, handoffs route control explicitly, and group chat relies on speaker selection and termination rules [8][9][10].
- Evaluate trajectories, not just final answers; report pass^k reliability alongside pass@k capability, and calibrate LLM judges against humans [16][17].
- Start with the least autonomous, most verifiable topology that works, and add agency or agents only when measured failure modes demand it [1].

## Chapter exam

Pass bar: answer every question below from first principles; this exam aligns with the Day 5 solo pass standard in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00_Study_Plan]].

### Question 1

Classify each system as a workflow, a single autonomous agent, or a multi-agent system, and justify: (a) classify support tickets into five categories and route each to a templated response; (b) an agent that searches the web, reads documentation, and decides when it has enough evidence to answer; (c) a planner, coder, and test-runner that exchange messages until tests pass; (d) extract fields from invoices and validate totals.

> [!success]- Show solution
> **Answer:** (a) Router workflow — the categories and branches are known at design time. (b) Single autonomous agent — the number and order of searches depends on runtime observations. (c) Multi-agent system — three role-specialized agents coordinate via messages and a shared termination condition. (d) Deterministic workflow (or a single structured extraction call plus validation) — fixed sequence with programmatic checks.
>
> **Why:** Workflows place control flow in code, agents induce it at runtime, and multi-agent systems coordinate multiple such loops [1][10].

### Question 2

A single agent solves a task with independent per-step success $p=0.96$ across $n=10$ dependent steps. Compute baseline end-to-end success. Then compute success if a verification gate detects 60% of failed steps and retries each detected failure once with success probability 0.96. Show your formula.

> [!success]- Show solution
> **Answer:** Baseline $= 0.96^{10} \approx 0.665$. Effective per-step success $= 0.96 + 0.6(0.04)(0.96) = 0.96 + 0.02304 = 0.98304$. Gated end-to-end $= 0.98304^{10} \approx 0.843$.
>
> **Why:** The gate only helps on detected failures, so the gain is $g(1-p)p_{\text{retry}}$. The result assumes retries are independent and detected failures can be corrected without side effects; in practice measure detection and recovery empirically.

### Question 3

Explain the architectural difference between ReAct and Reflexion, and describe a situation where Reflexion would fail despite an accurate evaluator.

> [!success]- Show solution
> **Answer:** ReAct interleaves thought, action, and observation inside a single episode using immediate environment feedback [2]. Reflexion runs multiple episodes: an actor attempts the task, an evaluator scores the trajectory, a self-reflection model writes a verbal lesson into an episodic memory buffer, and the next attempt conditions on that lesson [3]. Reflexion can still fail if the task requires skills the model lacks even with a correct diagnosis, if the lesson is too generic or overfit to one failed case, if the buffer grows and crowds the context, or if the reflection encodes the wrong remedy for a correctly identified symptom.
>
> **Why:** Reflexion changes the context, not the model weights; the quality and transferability of the verbal lesson is the bottleneck [3].

### Question 4

Give one task where Tree of Thoughts is likely to beat chain-of-thought and one where the extra search is wasted, and state the complexity of the search in terms of branching factor $b$ and depth $d$.

> [!success]- Show solution
> **Answer:** ToT excels at problems requiring lookahead and backtracking, such as the Game of 24 or constrained puzzle solving, where partial states can be evaluated and dead ends pruned [4]. It is wasted on single-step fact lookup or simple extraction where there is no meaningful intermediate state space. With branching factor $b$ and depth $d$, full tree search visits $O(b^d)$ nodes; beam search with width $k$ costs $O(k b d)$ LLM calls.
>
> **Why:** ToT spends test-time compute on evaluating and exploring partial thoughts; its value depends on whether the problem has a searchable intermediate structure and a useful state evaluator [4][11].

### Question 5

Compare orchestrator–worker versus peer debate for $N=5$ agents over $T=2$ rounds in terms of message counts and failure characteristics. Then explain when handoffs are preferable to both.

> [!success]- Show solution
> **Answer:** Orchestrator–worker: per round, 5 assignments + 5 reports = 10 messages, $O(N)$; over 2 rounds 20. Failure risks: orchestrator bottleneck, vague task specs, context loss during delegation. Peer debate: each agent critiques the other 4, so $5 \cdot 4 = 20$ directed messages per round; over 2 rounds 40, $O(N^2)$. Failure risks: sycophancy/groupthink, cost blowup, judge misaggregation, dominant agent. Handoffs are preferable when each request cleanly belongs to one specialist and the main requirement is auditable, low-context routing — then only one transfer message is needed and no parallel coordination.
>
> **Why:** Coordination topology determines message complexity and the kind of error the system can produce; choose the least connected topology that still achieves the required capability [1][10].

### Question 6

A task succeeds with per-trial probability $q = 0.75$ independently. Compute pass@3 and pass^3. Explain which metric matches a product requirement that "a user's first attempt must succeed," and how to reduce the gap between them.

> [!success]- Show solution
> **Answer:** $\text{pass@}3 = 1 - (0.25)^3 = 1 - 0.015625 = 0.984375$. $\text{pass}^3 = 0.75^3 = 0.421875$. A requirement that the user's first attempt succeeds is closest to single-trial $q = 0.75$ (a pass^1), far below 0.98; pass@k hides the retries the user would experience as failures. Reduce the gap by improving per-trial reliability through verification and targeted fixes, not by relying on repeated sampling; report pass^k and per-task reliability.
>
> **Why:** pass@k measures capability with retries; pass^k measures consistency without retries. Users experience first-attempt success, so reliability metrics and step-level error analysis are the relevant evidence [16].

### Question 7

Design an evaluation plan for a multi-agent coding system that edits a repository and runs tests. Name three metrics, two benchmarks or benchmark families you would use, and one guardrail against silently unsafe edits.

> [!success]- Show solution
> **Answer:** Metrics: (1) task resolution rate (fail-to-pass tests) and pass^3 consistency; (2) cost and latency per successful task (tokens, wall-clock, agent messages); (3) tool-error, test-regression, and human-escalation rates. Benchmarks: SWE-bench-style fail-to-pass repository tasks [12] and a held-out internal suite; optionally an execution-based benchmark such as τ-bench for tool-policy compliance [16]. Guardrail: run edits in a sandbox branch with no production credentials, require test passages plus human approval before merge, and block/diff-review changes to tests or CI configuration so the agent cannot make tests pass by weakening them.
>
> **Why:** Agent evaluation must measure end-to-end execution, reliability across repeated trials, and cost, while verification harnesses and permission boundaries prevent test gaming and unsafe actions [12][16][17].

## References

[1] Maarten Grootendorst and Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents: Visual Intuition for Reasoning, Multimodal, and Diffusion LLMs.* O'Reilly Media. ISBN 979-8-341-66269-8. Book blueprint Chapters 6 (The LLM Agent) and 8 (Multi-agent Collaboration); both marked unavailable in the Early Release, so this chapter is a research-backed companion blueprint.

[2] Shunyu Yao, Jeffrey Zhao, Dian Yu, et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — interleaves reasoning traces with actions and environment observations.

[3] Noah Shinn, Federico Cassano, Edward Berman, et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* arXiv:2303.11366. https://arxiv.org/abs/2303.11366 — actor–evaluator–self-reflection loop storing verbal lessons in episodic memory.

[4] Shunyu Yao, Dian Yu, Jeffrey Zhao, et al. (2023). *Tree of Thoughts: Deliberate Problem Solving with Large Language Models.* arXiv:2305.10601. https://arxiv.org/abs/2305.10601 — searches over intermediate thoughts with state evaluation and backtracking.

[5] Jason Wei, Xuezhi Wang, Dale Schuurmans, et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models.* arXiv:2201.11903. https://arxiv.org/abs/2201.11903 — eliciting intermediate reasoning steps improves multi-step reasoning.

[6] Xuezhi Wang, Jason Wei, Dale Schuurmans, et al. (2022). *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. https://arxiv.org/abs/2203.11171 — samples diverse reasoning paths and takes a majority vote.

[7] Aman Madaan, Niket Tandon, Prakhar Gupta, et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* arXiv:2303.17651. https://arxiv.org/abs/2303.17651 — iterative self-feedback and revision without additional training.

[8] Qingyun Wu, Gagan Bansal, Jieyu Zhang, et al. (2023). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation.* arXiv:2308.08155. https://arxiv.org/abs/2308.08155 — conversational multi-agent framework with configurable LLM and execution agents.

[9] Yilun Du, Shuang Li, Antonio Torralba, et al. (2023). *Improving Factuality and Reasoning in Language Models through Multiagent Debate.* arXiv:2305.14325. https://arxiv.org/abs/2305.14325 — multiple agents debate answers over rounds to improve factuality and reasoning.

[10] Taicheng Guo, Xiuying Chen, Yaqi Wang, et al. (2024). *Large Language Model based Multi-Agents: A Survey of Progress and Challenges.* arXiv:2402.01680. https://arxiv.org/abs/2402.01680 — surveys multi-agent systems across agents, communication, and capabilities, and their challenges.

[11] Charlie Snell, Jaehoon Lee, Kelvin Xu, et al. (2024). *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters.* arXiv:2408.03314. https://arxiv.org/abs/2408.03314 — analyzes when test-time search and sampling outperform parameter scaling.

[12] Carlos E. Jimenez, John Yang, Alexander Wettig, et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — execution-based benchmark of real repository issues with fail-to-pass tests.

[13] Shuyan Zhou, Frank F. Xu, Hao Zhu, et al. (2023). *WebArena: A Realistic Web Environment for Building Autonomous Agents.* arXiv:2307.13854. https://arxiv.org/abs/2307.13854 — realistic self-hosted web environments for evaluating autonomous agents.

[14] Tianbao Xie, Danyang Zhang, Jixuan Chen, et al. (2024). *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments.* arXiv:2404.07972. https://arxiv.org/abs/2404.07972 — real desktop environment benchmark for multimodal computer-use agents.

[15] Grégoire Mialon, Clémentine Fourrier, Craig Swift, et al. (2023). *GAIA: a benchmark for General AI Assistants.* arXiv:2311.12983. https://arxiv.org/abs/2311.12983 — real-world assistant tasks requiring reasoning, tools, and multimodal understanding.

[16] Shunyu Yao, Noah Shinn, Pedram Razavi, et al. (2024). *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — dynamic tool–agent–user benchmark reporting policy compliance and pass^k reliability.

[17] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — evaluates LLM judges and their agreement and biases relative to human preferences.

**Next chapter:** [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents|04 — Multimodal, coding, fine-tuning, and SLM agents]]
