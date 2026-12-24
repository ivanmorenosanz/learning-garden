---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar, An Illustrated Guide to AI Agents (O'Reilly, 2025/2026 Early Release), Ch. 4 Memory and Ch. 5 Tooling"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 6"
  - "Anthropic — Building Effective AI Agents"
  - "Anthropic — Building Agents with the Claude Agent SDK"
  - "Anthropic — Harness Design for Long-Running Application Development"
  - "AI Engineering from Scratch — Phase 14 (Agent Engineering), lessons 01–18 and 28"
  - "AI Engineering from Scratch — Phase 13 (Tools and Protocols), lesson 01"
related:
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|Multi-Agent Systems and Autonomy]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
tags:
  - ai
  - ai-engineering
  - agents
  - agent-loops
  - planning
  - aci
  - workflows
created: 2026-12-22
updated: 2026-12-24
---

# Agent Loops, Planning, and the Agent-Computer Interface

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#03 — Prompting, agents, and protocols|03 — Prompting, agents, and protocols]]

> [!abstract] Abstract
> An agent is an augmented language model that chooses its own control flow inside a bounded runtime loop coupling instructions, tools, state, and a deterministic harness [1][2]. The ReAct paradigm showed that interleaving reasoning traces with tool actions and observations improves task success over reasoning or acting alone [3], while reflection methods such as Reflexion show that verbal self-feedback after failed attempts can improve subsequent trajectories [4]. Reliability is governed by a multiplicative compounding law: a $p$-accurate step repeated $n$ times yields end-to-end success approaching $p^n$, so planning, explicit verification, and mistake-proofed Agent-Computer Interfaces (ACI) dominate prompt tweaks at scale [1][5]. This concept preserves the workflow-versus-agent taxonomy, planning families, tool-calling pause-and-resume cycle, ACI rules, reliability math, and runtime comparison, and integrates Grootendorst and Alammar's tooling model of the agent loop [2].

**In one sentence:** An agent is an augmented language model that chooses its own control flow inside a bounded runtime loop, and it is only as reliable as the loop's stop conditions, its planning and reflection strategy, and the design of the tools (the Agent-Computer Interface) it is handed.

**If you remember only one thing:** Prefer the simplest architecture that solves the task — deterministic code paths first, open-ended autonomous loops only when the sequence of steps cannot be predicted — and design every tool interface so a mistake is structurally hard to make.

## 1. Intuition and mental model

A language model by itself is a stateless function: `tokens_in -> tokens_out`. It cannot open a file, query a database, or run a command. To act on the world it needs four things wrapped around it by a host runtime: instructions and context, a tool executor, state and memory, and a deterministic driver loop that pauses generation, runs code, and feeds observations back. Anthropic calls that combination an **augmented LLM** equipped with retrieval, tools, and memory.

Think of a factory line versus a field technician. In a **workflow**, the factory conveyor is fixed by engineers in advance: each station does one job, a code gate checks the piece before it moves on, and if the input changes the line still follows the same route. In an **agent**, a field technician receives a goal, opens toolboxes, inspects results, decides what to try next, and checks the environment before acting again. The conveyor is faster, cheaper, and easier to audit; the technician handles work whose path cannot be written down in advance.

The most common architectural mistake in AI engineering is building the field technician when the conveyor would do. A single LLM call with good retrieval and examples is often enough. When it is not, a deterministic multi-step workflow usually beats an open-ended loop. Autonomy is a cost you pay only when the problem genuinely demands discovery.

> [!note] Formal definition — augmented LLM and agent trajectory
> Let an augmented model be $A = (M, C, T, S, \mathcal{L})$ where $M$ is the base language model, $C$ assembled context, $T$ the tool registry, $S$ mutable state, and $\mathcal{L}$ a deterministic runtime loop. At turn $t$ the model emits either a final answer or a tool call $a_t = (name_t, args_t)$, whose validated execution returns an observation $o_t$ appended to the context. A trajectory $\tau = (s_0, a_1, o_1, a_2, o_2, \dots, a_k)$ is bounded by a step budget $k \le K$ and token budget $B$.

Symbol legend: $A$ augmented agent system; $M$ language model; $C$ context; $T$ tool registry; $S$ state; $\mathcal{L}$ runtime loop; $a_t$ action/tool call; $o_t$ observation; $\tau$ trajectory; $K$ max iterations; $B$ token budget.

> [!info] New to agents?
> Think of a restaurant kitchen. A **workflow** is an assembly-line prep station: fixed tickets, fixed order, a checker at every station. An **agent** is a chef handed a fridge, knives, and a customer's vague request — they look inside, taste, adjust, and keep checking the plate before serving. The kitchen is faster and safer whenever the menu never changes; the chef is needed only when the order itself has to be discovered while cooking.

## 2. Internal mechanics (deep dive)

### 2.1 Anatomy of an agentic system

Every agentic system consists of four components around the model:

1. **Instructions and context** — system prompt, role boundaries, conversation history, and retrieved documentation.
2. **Tools** — structured capabilities the model can request, reached through native SDKs, Model Context Protocol servers, or sandboxed code execution.
3. **State and memory** — short-term working context, compacted summaries, checkpoints, and persistent cross-session records.
4. **The runtime (harness)** — the deterministic loop in your code that calls the model, pauses when a tool call is emitted, validates and executes it, appends the observation, and loops.

```mermaid
flowchart LR
    U["User or trigger"] --> RT
    subgraph HOST["Host runtime (application code)"]
        CTX["1. Instructions and context<br/>system prompt, retrieved chunks, history"]
        TLS["2. Tool executor<br/>validate arguments, check permissions, run tool"]
        MEM["3. State and memory<br/>session state, checkpoints, summaries"]
        RT["4. Runtime loop<br/>call model, parse tool requests, guardrails, step cap"]
    end
    CTX --> RT
    RT <--> LLM["LLM<br/>reasoning and next-action selection"]
    RT <--> MEM
    RT <--> TLS
    TLS <--> EXT[("External environment<br/>APIs, databases, files, sandboxes")]
```

*Figure 1: Anatomy of an agentic system. The host runtime wraps the stateless model with instructions, a tool executor, state/memory, and a deterministic driver loop that bounds iterations and enforces guardrails.*

Grootendorst and Alammar describe the same anatomy as an agent loop whose tool-use step is a four-stage cycle — formulate a plan, select a tool, execute it through an external environment, and observe/integrate the result — with the model itself never executing code [2]. Their memory chapter adds that every observation becomes new short-term memory, which is why loop efficiency and context budget are inseparable [2].

### 2.2 Workflows versus agents and Anthropic's taxonomy

The Golden Rule from Anthropic's *Building Effective Agents* is: **"Find the simplest solution possible, and only increase complexity when needed."** In practice that means escalating in order: a single LLM call with RAG and in-context examples, then a deterministic multi-step workflow where code controls the steps, then an autonomous agent loop only when the number and order of steps cannot be predicted from the input.

**Workflows** orchestrate augmented LLMs and tools through predefined code paths. There are five foundational patterns:

| Pattern | How it works | When to use it | Example |
|---|---|---|---|
| **1. Prompt chaining** | Decompose into a fixed sequence of LLM calls (`Step 1 -> code gate -> Step 2 -> Step 3`), with deterministic checks between steps. | Tasks that split cleanly into ordered subtasks where each step is easier to verify than one giant prompt. | Extract entities from an incident report, validate JSON schema in code, then draft a postmortem in a target language. |
| **2. Routing** | Classify the input first by intent, domain, or complexity, then dispatch to a specialized prompt, toolset, or model tier. | Distinct query categories need different tools, prompts, or model sizes (fast/cheap model for easy queries, frontier model for hard ones). | Route a documentation question to a RAG pipeline and a usage-analytics question to a SQL tool pipeline. |
| **3. Parallelization (sectioning and voting)** | Sectioning splits independent subtasks across parallel calls and merges in code; voting runs the same check multiple times and takes consensus. | Latency-sensitive multi-part queries, guardrails running alongside generation, or high-stakes safety and code review. | Run an input guardrail and a hybrid RAG query in parallel, or split a comparison into two parallel sub-queries. |
| **4. Orchestrator-workers** | A central orchestrator LLM analyzes the request, dynamically breaks it into subtasks, dispatches them to workers, and synthesizes outputs. | Complex tasks where subtasks depend on the input and cannot be hardcoded, such as multi-file code changes or multi-source research. | Research an incident across four log sources: one search worker per system, combined by the orchestrator. |
| **5. Evaluator-optimizer** | A generator drafts, a second LLM or code check evaluates against explicit rubric criteria, and feedback loops until it passes. | Tasks with clear, measurable quality criteria where iterative critique demonstrably improves output. | Refactor technical documentation while checking every parameter name, citation, and diagram remains intact. |

*Table 1: Anthropic's five foundational workflow patterns. Workflows keep control flow in deterministic code and reserve model autonomy for the substeps where it is needed.*

**Autonomous agents** invert the ownership: the model dynamically directs its own control flow and tool usage in a loop — gather context, take action, verify ground truth, repeat — until the task finishes or a budget stops it. The canonical loop is **ReAct** (*Reason + Act*), which interleaves `Thought -> Act -> Observation` so the model plans and reflects as it goes [3]. The five ingredients of any loop implementation are a message buffer, a tool registry, a stop condition, a turn budget, and an observation formatter; the 2026 shift toward reasoning native to the model changes the format of the thought, not the need for those controls.

Mandatory safety controls on any autonomous loop:

- **Environmental ground truth at every step** — check actual tool outputs, exit codes, or validation errors instead of assuming an action succeeded.
- **Hard stopping conditions** — enforce `max_iterations` (commonly 5–10 turns), `max_tokens_budget`, and per-tool timeouts so a confused agent cannot loop forever. A loop that exhausts its budget should return an explicit `"budget exhausted"` outcome, not hang.
- **Human-in-the-loop checkpoints** — pause and require explicit confirmation before irreversible, destructive, or outward-facing actions.

> [!question]- Think first: A developer has a task with a fixed three-step pipeline where an early structured-output gate must pass before later steps run. Should this be an autonomous agent or a workflow?
> **Solution:** A deterministic **prompt-chaining workflow**. The steps and the gate are known in advance, so code should own the control flow; an autonomous loop adds latency, cost, and nondeterministic failure modes without adding capability. Reach for an agent only when the sequence of steps must be discovered at runtime.

### 2.3 Planning, reflection, and search-based deliberation

Planning separates the model's reasoning from tool execution. Rather than executing everything inside one giant prompt, you can decouple three roles: a **plan generator**, a **plan validator** (heuristics such as banning unavailable tools or capping step count, or an AI judge), and an **executor**. Adding an **intent classifier** up front routes in-scope requests to the right tools and rejects irrelevant ones before burning tokens.

```mermaid
flowchart LR
    Q["User task"] --> PG["1. Plan generator"]
    PG --> PV["2. Plan validator<br/>heuristics or judge"]
    PV -->|"invalid"| PG
    PV -->|"valid"| EX["3. Tool execution<br/>function calling"]
    EX --> REF["4. Reflection and verification"]
    REF -->|"incomplete or error"| PG
    REF -->|"done"| OUT["Final response"]
```

*Figure 2: Decoupled plan–validate–execute–reflect loop. An isolated validator rejects infeasible plans before side effects, and reflection gates decide whether to replan or finish.*

The main reasoning and planning families differ in where the model spends tokens:

| Method | Mechanism | Cost profile | Best fit |
|---|---|---|---|
| **ReAct** | Interleaves thought, action, and observation on every turn; observations are replayed into later decisions [3]. | Moderate; each turn resends history. | Environments that change between steps or where an early observation should alter the plan. |
| **ReWOO / Plan-and-Execute** | Planner emits a dependency graph once (`#E<n>` evidence references); workers run independent steps in topological order; a solver consumes evidence. | Lower token cost: the planner does not replay every observation. | Fixed multi-step questions with stable tools. Distinguish a **failed step** (retry or fallback) from a **blocked step** (upstream dependency unresolved). |
| **Reflexion** | An evaluator scores outcomes and a separate self-reflection module writes verbal lessons from failed attempts into episodic memory for the next trial [4]. | Higher; multiple trials. | Tasks with a clear pass/fail signal where repeated attempts can learn from error. |
| **Tree of Thoughts (ToT)** | Expands candidate reasoning states breadth-first and scores them with an evaluator [6]. | Much higher; branching multiplies model calls. | Tasks with a checkable evaluator where exploration genuinely helps (puzzles, planning). |
| **LATS** | Adds Monte Carlo tree search (UCT selection, rollout simulation, backpropagation) on top of tree search. | Highest; search plus rollouts. | Hard search problems with a reliable value estimate. |
| **Self-Refine / CRITIC** | Self-Refine has the model critique its own draft and revise [7]; CRITIC uses an external verifier such as tests, execution, or a search check. | Moderate; several revision rounds. | Self-feedback can plateau or reinforce a wrong belief, so external verification is the stop condition that actually ends the loop on evidence. |
| **HTN and evolutionary search** | Hierarchical task networks decompose into primitive operators; evolutionary search mutates candidate programs and keeps higher scorers. | High; needs evaluator calls. | Tasks too large or open for one plan. In both, the reliable evaluator is the bottleneck, not the proposal mechanism. |

*Table 2: Planning and deliberation families, their token-cost profiles, and their best-fit conditions.*

Across all of them, **reflection** should run at explicit gates: feasibility check, plan-quality check, after each tool output, and final completion check. Real plans use four control flows: sequential, parallel, `if` branching, and `for` loops that iterate until a condition holds. For robustness against renamed or shifting APIs, generate a high-level natural-language plan first and translate each step into the exact function call with a smaller model.

### 2.4 How tool calling works: the pause-and-resume cycle

Models do not execute functions. During post-training they learn a structured syntax for requesting tool calls, and the host runtime turns that request into ordinary code execution [2][5]:

1. **Schema injection** — the host injects available tool declarations (name, description, JSON Schema for parameters) into the prompt prefix.
2. **Structured emission and stop** — the model emits a structured block (for example `tool_use` with `id`, `name`, and `input`) and finishes its turn with `stop_reason = "tool_use"`. It can emit multiple parallel calls in one turn when they are independent.
3. **Host execution** — the runtime intercepts the stop, validates JSON arguments against the schema and user permissions, and executes the function.
4. **Result appended and resume** — the host appends a `tool_result` message correlated by `tool_use_id` and calls the model again to continue reasoning.

Provider function-calling APIs typically support three tool-choice modes: `required` (must call at least one tool), `none` (no tools), and `auto` (the model chooses). Tying results back by `id` is mandatory because parallel calls may complete out of order and streaming arguments arrive as fragments that are not valid JSON until the final chunk.

### 2.5 The Agent-Computer Interface (ACI)

Just as Human-Computer Interaction determines how easily a person uses a UI, **Agent-Computer Interface** design determines how reliably an LLM uses your tools. Anthropic's engineering findings show that improving tool definitions often yields bigger reliability gains than rewriting the system prompt. Grootendorst and Alammar make the same point from the model's perspective: the tool description is the model's entire contract with the capability, so its wording, argument schema, and returned observation shape directly determine whether the next step succeeds [2].

| ACI design rule | Bad tool design (causes failures) | Good tool design (high reliability) |
|---|---|---|
| **1. Write docstrings like onboarding docs for a junior engineer** | `get_data(id, type, flag)` with no explanation of formats or edge cases. | State what the tool does, when to use it (and when to use another tool instead), and the exact format of every argument (`month_yyyy_mm: "2026-09"`). |
| **2. Constrain parameters with `enum` and strong types** | `variant: string` (model guesses casing variants). | `variant: { "type": "string", "enum": ["small", "medium", "large"] }` — invalid values become impossible to emit. |
| **3. Return actionable error messages, not stack traces** | `500 Internal Server Error: KeyError 'sub_scope'`. | `{"isError": true, "message": "Invalid sub_scope 'EU'. Allowed values: 'All', 'EMEA', 'Americas', 'APAC'."}` — lets the model self-correct next turn. |
| **4. Bound output size and paginate** | Returning 15,000 log lines in one result, blowing up the context window. | Cap results at e.g. 50 rows or 4,000 tokens, return total count and a pagination cursor, or add filter parameters. |
| **5. Poka-yoke (mistake-proof) the interface** | Requiring relative file paths or raw SQL where a known footgun exists. | Require absolute paths; wrap fragile SQL joins inside a parameterized domain tool. |

*Table 3: Five Agent-Computer Interface rules with failure-causing and reliable tool designs.*

A permissive schema is not friendlier; it shifts failure from validation time (cheap, recoverable, the model can fix its next call) to execution time (where side effects may already have happened). Mark **consequential** tools explicitly so the host gates them before execution — that single flag is the seed of every permission, approval, and sandbox system.

> [!question]- Think first: A tool's error message currently returns a raw Python traceback when a caller passes an unknown region code. Why is that expensive for an agent compared with a validation message listing allowed values?
> **Solution:** A traceback gives the model no actionable parameter constraint, so it often retries the same wrong shape and wastes turns and tokens. A structured validation error naming the closed set of allowed values lets the model self-correct on the next call before any side effect runs, and it keeps the loop bounded.

### 2.6 Compounding reliability across steps

Every autonomous step multiplies the probability of staying correct. If a model is 95% accurate per step:

- 1 step: $0.95^1 = 95.0\%$
- 10 steps: $0.95^{10} \approx 59.9\%$ (~60%)
- 20 steps: $0.95^{20} \approx 35.8\%$
- 100 steps: $0.95^{100} \approx 0.59\%$ (~0.6%)

Formally, for $n$ independent steps each succeeding with probability $p$:

$$P_{\text{end-to-end}}(n) = p^n, \qquad n_{\max}(p, \gamma) = \left\lfloor \frac{\ln \gamma}{\ln p} \right\rfloor$$

Symbol legend: $p$ single-step success probability; $n$ number of steps; $\gamma$ target end-to-end success probability; $n_{\max}$ the largest step count that still achieves $\gamma$. At 90% per-step reliability, a 10-step trajectory succeeds only $0.90^{10} \approx 34.9\%$ of the time without retries. Multi-step agents therefore need stronger planners, fewer redundant steps, explicit validation checkpoints, and reflection, rather than merely a better final-answer prompt.

Agent failures cluster into three classes worth tracking separately:

1. **Planning failures** — calling an invalid tool not in the inventory, calling a valid tool with invalid parameters, calling a valid tool with incorrect parameter values, goal failure (violating budget or deadline constraints), or reflection failure (claiming success when only part of the work is done).
2. **Tool failures** — API timeouts, schema errors, or silently wrong tool outputs.
3. **Efficiency failures** — too many steps, excessive tokens, or missing a task deadline.

Tool selection itself should be audited with ablation studies: drop unused tools, plot tool-call distributions, and refactor tools the model repeatedly misuses. Adding too many tool descriptions bloats the prompt and degrades selection accuracy.

### 2.7 Stateful runtimes and frameworks

Frameworks package the loop, checkpoints, handoffs, and tracing, but they do not remove the need for stop conditions, validation, and observability. Plain code remains a valid first choice: swap a scripted model for a provider client and the control flow is identical.

| Framework or runtime | Core model | Strengths | Watch-outs |
|---|---|---|---|
| **Plain code (no framework)** | Explicit `while` loop with tool registry, budget, and observation formatter. | Maximum transparency, minimal dependencies, easy to test. | You build checkpoints, retries, and tracing yourself. |
| **LangGraph** | State machine graph: nodes receive state and return updates; `CompiledStateGraph` with `model` and `tools` nodes; superstep loop with channels. | Checkpointer after every node, interrupt/resume for human approval, streaming modes, middleware hooks, LangSmith tracing and evals. | Checkpoint growth over long runs; security trade-offs around deserialization, store isolation, and MCP subprocesses. |
| **AutoGen** | Actor model: each actor owns a mailbox and state; runtime schedules message deliveries [8]. | Fits concurrent, under-specified problems where agents message each other. | Coordination overhead and project-status churn. |
| **CrewAI** | Role-based crews (`Agent`, `Task`, `SequentialCrew`, `HierarchicalCrew`) plus deterministic `Flow`. | Explicit roles and flows; manager assignment in hierarchical crews. | Vague role responsibilities duplicate work or leave gaps because two agents can both believe they are the reviewer. |
| **OpenAI Agents SDK** | `Agent`, `FunctionTool`, `Handoff`, input/output guardrails, `Runner`, sessions, tracing. | Handoffs transfer control to another agent; guardrails wrap input and output edges. | Guardrail trips must be handled as first-class outcomes, not retried blindly. |
| **Claude Agent SDK** | Harness-as-a-library: built-in tools, subagents, session store, hooks, trace context. | Packages long-running agent sessions with explicit hooks around turns. | Treat hooks and session state as part of your reliability surface. |
| **Agno / Mastra** | Fast-instantiation agents with typed workflows and tool abstractions. | Quick prototypes and typed workflow definitions. | Abstractions can hide loop limits and stop conditions; verify them. |

*Table 4: Stateful agent runtimes compared by core model, strengths, and watch-outs.*

Orchestration patterns recur across all of them: supervisor-worker, swarm, hierarchical, and debate, with a classifier routing tasks. Prefer autonomous crews only when the task benefits from exploring paths; deterministic flows are easier to test, audit, and cost.

> [!warning] Technical rigor note
> Framework package versions, class names, and API surfaces cited here (for example LangGraph checkpointer and middleware hooks, or pinned LangChain-family release versions) are snapshots that change across releases; verify the current API before copying configuration. The 2026 claim that reasoning becomes native to the model rather than a text format the host parses is an architectural trend, not a guarantee that a given endpoint returns native reasoning; the control-flow invariants — stop condition, turn budget, validation, observability — remain the same either way.

## 3. Cross-domain connections

| Related domain | Verified note | How it connects |
|---|---|---|
| Nutanix / NAIA | [[Nutanix/NAIA/NAIA\|NAIA — Hub]] | Agentic AI platforms expose the same design choices: tool boundaries, human approval gates, and bounded autonomy over infrastructure actions. |
| DevOps / GitHub Actions | [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines\|Workflows, Runners, and Reusable Pipelines]] | Deterministic CI pipelines are the workflow pattern in engineering form: fixed stages, code gates, and explicit failure surfaces, which is why workflows beat open loops when the path is known. |
| Monitoring / Splunk | [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials\|Splunk Architecture, Indexing, and SPL Essentials]] | Tool output pagination and bounded result sets mirror search-head limits in log platforms; unbounded results flood context just as unbounded searches flood a dashboard. |
| Microsoft / Azure Monitor | [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor\|Azure Monitor]] | Alert rules and action groups are deterministic triggers with approval boundaries; agent loops adopt the same separation between detection, decision, and irreversible action. |

## 4. Common traps and troubleshooting

| Symptom | Likely root cause | Diagnostic signal | Fix |
|---|---|---|---|
| Agent loops without progress | No turn budget or token cap, or a tool error it keeps retrying. | Repeated identical tool calls in the trace; high step count; `stop_reason` always `tool_use`. | Add `max_iterations`, token budget, per-tool timeouts, and return structured validation errors the model can act on. |
| Model calls a tool that does not exist or invents arguments | Vague descriptions, permissive schemas, or too many registered tools. | Invalid-name or schema validation failures early in the trace. | Tighten docstrings, add enums and required fields, run schema linting, and prune unused tools by ablation. |
| Agent claims success while the work is incomplete | No reflection gate and no external verification; trust in model self-report. | Final answer says done, but tests or acceptance checks fail. | Add deterministic verification gates and treat self-reported success as unverified until evidence passes. |
| Works in a 3-step test, fails in a 15-step run | Compounding reliability: per-step accuracy below ~98% collapses over long trajectories. | End-to-end success rate drops sharply as step count grows. | Reduce steps, add reflection with external checks, or move to a deterministic workflow with gates. |
| Wrong tool arguments produce silent side effects | Schema validation skipped, or consequential tools execute before confirmation. | Executor log shows malformed parameters or irreversible actions without approval. | Validate before execution, mark consequential tools, and require explicit approval for writes. |
| Agent edits a re-export wrapper instead of the real implementation | Navigation artifact treated as ground truth without reading the target file. | Diff touches only a facade file; no behavior change. | Require the agent to read and confirm the implementation file before editing; see [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]]. |

**Bad:** Wrapping an open-ended agent loop around a task whose steps are known in advance, with no turn cap and a 30-tool registry described in one sentence each.

**Good:** Start with a single call plus retrieval; encode known steps as a prompt-chaining workflow with code gates; use a bounded agent loop only for unpredictable exploration, with a closed enum schema per tool, actionable errors, a turn limit, and a human approval gate on writes.

## 5. Expert judgment (when to use and when not to)

| Option | Cost | Latency | Complexity | Best fit |
|---|---|---|---|---|
| Single LLM call + RAG | Low | Low | Low | Most question-answering tasks with good retrieval and examples. |
| Deterministic workflow (chaining, routing, parallel, orchestrator, evaluator) | Medium | Low to medium | Medium | Known step sequences, classification dispatch, latency-sensitive fan-out, and quality loops with clear rubrics. |
| Bounded autonomous agent loop | High | High | Medium to high | Open-ended tasks where the next step depends on unpredictable tool observations. |
| Search-based planning (ToT, LATS) | Very high | Very high | High | Hard puzzles or planning with a reliable evaluator; rarely justified in routine production. |
| Stateful graph runtime (checkpointed) | Medium to high | Medium | High | Long-running tasks that need pause/resume, human approval, and durable state across restarts. |

**Use this when:** The task genuinely requires dynamic tool selection, observations change the plan between steps, or a runtime must survive pauses and restarts with auditable state.

**Choose an alternative when:** A single call or a fixed workflow already passes evaluation, or when steps are deterministic and code gates give cheaper, more testable reliability.

**Anti-pattern to avoid:** Starting with a multi-agent autonomous swarm and hoping prompting fixes reliability, while ignoring tool schema design, stop conditions, and deterministic verification.

## 6. Key takeaways

- Escalate in order: single call with retrieval, deterministic workflow, bounded autonomous loop, search-based planning.
- An autonomous loop needs a message buffer, tool registry, stop condition, turn budget, and observation formatter; budget exhaustion must be an explicit outcome.
- Reliability compounds as $p^n$: reduce steps, add verification gates, and never trust self-reported completion without evidence.
- ReAct replays observations each turn; plan-and-execute variants cut replay cost but need a replanning path for failed versus blocked steps.
- Tool calling is pause-and-resume: schema injection, structured emission, host validation/execution, and id-correlated result append.
- The ACI matters more than prompt wording: clear docstrings, closed enums, actionable errors, bounded outputs, and poka-yoke paths prevent mistakes structurally.
- Reflection only helps when a reliable external stop condition (tests, execution, validator) ends the loop [4][5].
- Frameworks package checkpoints and tracing, but stop conditions, validation, and observability remain your responsibility.

## Active recall

### Question 1

Why does Anthropic recommend starting with a single LLM call or a deterministic workflow instead of an autonomous agent, and what condition justifies an agent loop?

> [!success]- Show solution
> **Answer:** Deterministic paths are faster, cheaper, and more testable; use an agent loop only when the number and sequence of steps cannot be predicted in advance and must be discovered from tool observations.
>
> **Why:** Autonomy multiplies failure probability across steps and adds latency and cost, so it is only justified when dynamic control flow finds a path that fixed code cannot.

### Question 2

A 12-step agent has 95% accuracy per step. Estimate its end-to-end success rate and name two architectural levers that improve it.

> [!success]- Show solution
> **Answer:** $0.95^{12} \approx 54\%$. Improve it by reducing step count or adding deterministic verification gates, and by adding reflection with external checks plus tighter tool schemas.
>
> **Why:** Per-step error compounds exponentially; fewer, more reliable, and independently verified steps raise end-to-end success more than a better final-answer prompt.

### Question 3

ReWOO plans once and passes evidence references, while ReAct replays observations each turn. When does ReAct win, and how do you distinguish a failed step from a blocked step in a ReWOO plan?

> [!success]- Show solution
> **Answer:** ReAct wins when the environment changes between steps or an early observation should alter the plan. A failed step ran and errored (retry or fallback); a blocked step never ran because its dependency is unresolved (fix the dependency first).
>
> **Why:** ReWOO saves tokens by not resending observations to the planner, but its static plan needs a replanning path to react; confusing blocked with failed causes pointless retries or hides the real defect.

### Question 4

A tool returns a 15,000-line log dump and the agent gets worse. Which ACI rules were violated, and what should the tool return instead?

> [!success]- Show solution
> **Answer:** The output-size bounding and pagination rule, and likely the poka-yoke rule. Return a capped slice (e.g., 50 rows or 4,000 tokens), the total count, a pagination cursor, and filter parameters or actionable error messages.
>
> **Why:** Unbounded output consumes the context window and dilutes attention, so the model spends turns scanning noise instead of acting on the signal it needs.

### Question 5

A naive agent loop has `stop_reason = "tool_use"` every turn, no token cap, and a tool returning `500 KeyError 'sub_scope'`. Which two ACI and runtime controls do you add first?

> [!success]- Show solution
> **Answer:** Add a structured validation error listing the closed allowed values (so the model can self-correct before side effects) and enforce `max_iterations` plus a token budget with an explicit `"budget exhausted"` result. Also add per-tool timeouts and validate arguments before execution.
>
> **Why:** Actionable errors fix recoverable mistakes at validation time, while hard budgets guarantee the loop terminates even when the model cannot correct itself.

### Question 6

A tool calls an external API and the model invokes it twice on timeout. What interface marking prevents the duplicate side effect?

> [!success]- Show solution
> **Answer:** Mark the tool as **consequential** (or non-idempotent) and gate it behind host approval or idempotency keys; return structured timeout errors and let the runtime retry only idempotent operations.
>
> **Why:** Consequential flags are the seed of permission, approval, and sandbox controls; retrying non-idempotent tools multiplies side effects while retrying idempotent ones is safe.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Chapter 6 source for tool categories, compounding-error math, plan-validator-executor, and agent failure classes.

[2] Maarten Grootendorst & Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Primary book: Ch. 4 Memory and Ch. 5 Tooling, used for the agent-loop tool-use cycle and tool-description contract.

[3] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — Interleaves reasoning traces with tool actions and observations.

[4] Noah Shinn, Federico Cassano, Edward Berman et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* arXiv:2303.11366. https://arxiv.org/abs/2303.11366 — Verbal self-reflection stored in episodic memory improves subsequent trials.

[5] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Evaluation and validators must be validated rather than trusted a priori.

[6] Shunyu Yao, Dian Yu, Jeffrey Zhao et al. (2023). *Tree of Thoughts: Deliberate Problem Solving with Large Language Models.* arXiv:2305.10601. https://arxiv.org/abs/2305.10601 — Deliberate search over reasoning states with an evaluator.

[7] Aman Madaan, Niket Tandon, Prakhar Gupta et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* arXiv:2303.17651. https://arxiv.org/abs/2303.17651 — Iterative self-critique and revision loop.

[8] Qingyun Wu, Gagan Bansal, Jieyu Zhang et al. (2023). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation.* arXiv:2308.08155. https://arxiv.org/abs/2308.08155 — Actor-style multi-agent conversation framework.
