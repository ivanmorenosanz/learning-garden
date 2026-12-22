---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/14-agent-engineering/"
  - "manuals/agent-substrate-101/"
  - "manuals/langchain-101/"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent loops, planning, and ACI]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent memory and repo maps]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - agents
  - memory
  - agent-workbench
  - langgraph
  - observability
created: 2026-12-22
updated: 2026-12-22
---


# 02 — Agent engineering, memory, and workbenches

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 5 — Tools, protocols, agent engineering, and multi-agent systems|Theme 5 — Tools, protocols, agent engineering, and multi-agent systems]] · Prev: [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills|01 — Tools, protocols, MCP, A2A, and Agent Skills]] · Next: [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms|03 — Autonomous systems and multi-agent swarms]]

**In one sentence:** Agent engineering is the discipline of building the loop, memory, tools, evaluation, and surrounding workbench that make a model reliable over many turns rather than merely impressive in one response.

**If you remember only one thing:** A capable model still fails without an environment that constrains scope, records state, returns real feedback, verifies outcomes, and preserves what was learned across sessions.

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills|01 — Tools, protocols, MCP, A2A, and Agent Skills]] for the tool interface, MCP, A2A, and skills.
- [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]] for completion APIs, structured outputs, and context budgeting.
- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations|03 — Reinforcement learning and post-training foundations]] for reward, policy, and feedback intuition.
- [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|AI Agents & Workflows]] for the vault's applied agent overview.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Context Engineering]] for context-window and token-cost mechanics.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Persistent Memory, Graph Indexes, and Repo-Maps]] for the applied memory view.
- [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|AI Agent Evaluation]] for evaluation design and scoring.


## Theory anchors

Deep theory and math live in the canonical atomic concepts; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent loops, planning, and ACI]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent memory and repo maps]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and verification]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|Multi-agent systems and autonomy]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt caching and context engineering]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense|Prompt engineering and defense]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent evaluation and error analysis]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and outcome graders]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and continual improvement]]

## 1. The agent loop, reasoning, and planning

The canonical loop is ReAct: the model alternates a thought, an action, and an observation until it emits a final answer or hits a budget. The five ingredients are a message buffer, a tool registry, a stop condition, a turn budget, and an observation formatter. `phases/14-agent-engineering/01-the-agent-loop/code/main.py` implements all five offline: `ToolCall`, `Turn`, `ToolRegistry`, `KVStore`, `ToyLLM`, and `AgentLoop`, with `calculator` evaluating an AST under a character limit and magnitude limit. `AgentLoop.run` appends a user turn, loops over `max_turns`, records thought and action turns, dispatches the tool, and returns `"budget exhausted"` when the loop never finishes. The loop is deliberately small: swap `ToyLLM` for a real provider client and the control flow is identical.

The 2026 shift is that reasoning becomes native to the model rather than a text format the host parses. The engineering consequence does not change: the host still needs a stop condition, a turn budget, observability, and validation around every action.

Planning separates the model's reasoning from tool execution. `phases/14-agent-engineering/02-rewoo-plan-and-execute/code/main.py` implements ReWOO with `PlanStep`, `Plan`, `Failure`, a `ToolRegistry`, `dependencies(step)`, `resolve_references(value, evidence)` for `#E<n>` references, `topological(plan)`, `run_workers(plan, tools)`, `ScriptedPlanner`, `ScriptedSolver`, `ReWOORun`, `run_rewoo`, and `run_react_mock`. The planner emits a dependency graph once, workers run independent steps with evidence passed by reference, and the solver consumes the evidence. The lesson distinguishes a failed step from a blocked step: a failed step needs a retry or fallback, while a blocked step needs its upstream dependency resolved. ReWOO cuts token cost because the planner does not replay every observation into every later decision; ReAct stays better when the environment changes between steps.

Search-based deliberation buys accuracy with tokens. `phases/14-agent-engineering/04-tree-of-thoughts-lats/code/main.py` defines `Node`, `evaluate`, `expand`, `value`, `tot_bfs`, `uct`, `select`, `simulate`, `backprop`, and `mcts` over a 24-game number puzzle. Tree of Thoughts expands candidate states breadth-first and scores them; LATS adds Monte Carlo tree search with UCT selection and rollout simulation. The lesson's practical warning is cost: branching multiplies model calls, so use search only when the task has a checkable evaluator and exploration genuinely helps.

Reflection and revision form the other reasoning family. `phases/14-agent-engineering/03-reflexion-verbal-rl/code/main.py` models Reflexion with `Reflection`, `EpisodicMemory`, `Actor`, `SelfReflector`, `TrialResult`, `binary_evaluator`, and `run_reflexion`, storing verbal lessons from failed attempts and injecting them into later trials. `phases/14-agent-engineering/05-self-refine-and-critic/code/main.py` defines `Attempt`, `generate`, `feedback_self`, `verify_external`, `refine`, and `run_loop`. Self-Refine relies on the model critiquing itself; CRITIC relies on an external verifier such as tests or a search check. The lesson's stop condition is the difference between the two: self-feedback can plateau or reinforce a wrong belief, while external verification ends the loop on evidence.

Hierarchical planning and evolutionary search address tasks too large or too open for one plan. `phases/14-agent-engineering/11-planning-htn-and-evolutionary/code/main.py` defines `Operator`, `Method`, `ScriptedLLM`, `HTNPlanner`, `htn_demo`, and `evolutionary_demo`. An HTN decomposes a task into methods until primitive operators remain; evolutionary search mutates candidate programs and keeps those that score better on an evaluator. The same rule governs both: a reliable evaluator is the bottleneck, not the proposal mechanism.

```mermaid
flowchart TD
    A["User message"] --> B["Message buffer"]
    B --> C["Model decides: answer, tool call, or plan"]
    C -->|"final answer"| D["Stop condition met"]
    C -->|"tool call"| E["Validate arguments and dispatch"]
    E --> F["Observation formatted into history"]
    F --> G{"Turn budget left?"}
    G -->|"yes"| B
    G -->|"no"| H["Stop: budget exhausted"]
```

> [!question]- Think first: Why can ReWOO be cheaper than ReAct on a fixed multi-step question, and when does ReAct still win?
> **Solution:** ReWOO plans once and passes evidence references between workers, so observations are not re-sent to the planner on every turn. ReAct wins when the environment changes between steps or when an early observation should change the plan, because ReWOO's static plan cannot react to unexpected results without a replanning path.

## 2. Memory, context paging, and skill libraries

An agent's context window is a fixed-size working set; memory is everything outside it. The MemGPT pattern treats the model like an operating system: a small main context holds core facts and recent messages, an external archival store holds searchable records, and the agent pages data in and out through memory tools.

`phases/14-agent-engineering/07-memory-virtual-context-memgpt/code/main.py` implements this with `Message`, `MainContext`, `ArchivalRecord`, `ArchivalStore`, `MemoryTools`, and `run_scripted_agent`. `MainContext.append` evicts the oldest message past `max_messages` into `evicted`; `ArchivalStore.search` ranks by token overlap; `MemoryTools` exposes `core_memory_append`, `core_memory_replace`, `archival_memory_insert`, `archival_memory_search`, and `conversation_search`. The interrupt pattern is the important control idea: when the context is about to overflow, the runtime pauses generation and lets the agent call a memory tool before continuing.

`phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/code/main.py` extends this with structured memory blocks and offline consolidation. It defines `Block`, `BlockStore`, `ArchivalRecord`, `Archival`, `PrimaryAgent`, `SleepTimeAgent`, and `_summarize`. Sleep-time compute runs a separate consolidation pass between user turns to summarize, deduplicate, and reorganize memories, so the interactive path stays fast. The production trap is stale memory: a block that is never contradicted becomes an authority it does not deserve, so memory writes need provenance and recency rules.

Hybrid memory combines several stores. `phases/14-agent-engineering/09-hybrid-memory-mem0/code/main.py` defines `Record`, `VectorStore`, `KVKey`, `KVStore`, `Edge`, `GraphStore`, `Mem0Config`, and `Mem0`. Retrieval fuses relevance, importance, and recency with the exact scoring formula in `Mem0.search`:

```text
score = w_relevance * relevance + w_importance * importance + w_recency * recency
recency = 0.5 ** (elapsed_seconds / recency_halflife_s)
```

The default config is `w_relevance=0.6`, `w_importance=0.2`, `w_recency=0.2`, and `recency_halflife_s=86400`. The vector store supplies relevance, the KV store supplies exact user-scoped facts, and the graph store supplies relationships with temporal invalidation in `GraphStore.add_edge`. Scopes such as user, session, and agent prevent one user's memory from leaking into another's retrieval.

Skill libraries store learned behavior rather than facts. `phases/14-agent-engineering/10-skill-libraries-voyager/code/main.py` defines `Skill`, `SkillLibrary`, and the scripted skills `_mine`, `_place_table`, `_craft_iron_pick_v1`, `_craft_iron_pick_v2`, and `_gather_sticks`. The library indexes skills by embedding or token similarity, retrieves the closest skill, executes it, and refines or adds a new version when the result fails. This is the "skill" as learned program, distinct from the portable `SKILL.md` package in Chapter 1; keeping the two ideas separate prevents claiming portability for environment-specific code.

> [!important] Context engineering link
> Memory is one half of context engineering; the other half is deciding what to send on this turn. See [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Context Engineering]] for token budgets, prompt caching, and the cost of stuffing retrieval into every call.

The fusion formula above is the concrete version of that idea: retrieval quality depends as much on time and importance as on topical similarity.

> [!question]- Think first: Why does pure vector similarity often return the wrong memory for a question like "what did the user say about the project last week?"
> **Solution:** Vector similarity measures topical overlap, not recency or importance. A Mem0-style fusion score adds an explicit recency term and an importance term, and the KV or graph store can enforce user and temporal constraints that vector search ignores.

## 3. Workflow patterns, stateful graphs, and agent runtimes

Anthropic's guidance favors the simplest pattern that works: workflows are deterministic code with model calls inside, and agents are loops where the model chooses control flow. `phases/14-agent-engineering/12-anthropic-workflow-patterns/code/main.py` implements all five workflow patterns in small functions: `prompt_chain`, `route`, `parallel_vote`, `orchestrator_workers`, and `evaluator_optimizer`, driven by a `ScriptedLLM`. The augmented LLM — a model with retrieval, tools, memory, and examples — is the building block underneath each pattern. Use workflows when the path is known; use an agent when the path must be discovered.

Stateful graph orchestration turns the agent into an explicit state machine. `phases/14-agent-engineering/13-langgraph-stateful-graphs/code/main.py` defines `Edge`, `StateGraph`, `InMemoryCheckpointer`, `PausedAtNode`, and `Runner`, with nodes `_classify`, `_refund`, `_bug`, `_sales`, `_human_gate`, and `_send`. Nodes receive state and return an update dict; the runner merges updates, writes a checkpoint after every node, and raises `PausedAtNode` when a node sets `_pause_reason`. Resume restarts from the last checkpoint with an override, which is how human-in-the-loop approval survives a process restart.

Actor-style runtimes decouple agents with asynchronous messages. `phases/14-agent-engineering/14-autogen-actor-model/code/main.py` defines `Message`, `Actor`, `Runtime`, `ReviewerAgent`, and `ChecklistAgent`. Each actor owns a mailbox and state, and the runtime schedules deliveries; the pattern fits concurrent under-specified problems but the lesson notes the project status and the coordination overhead.

Role-based crews make roles explicit. `phases/14-agent-engineering/15-crewai-role-based-crews/code/main.py` defines `Agent`, `Task`, `SequentialCrew`, `HierarchicalCrew`, `Flow`, `Memory`, and the scripted roles `_researcher`, `_writer`, `_editor`, and `_manager`. Sequential crews run tasks in order, hierarchical crews add a manager that assigns work, and flows encode deterministic branching when role autonomy is unnecessary. The lesson's warning is concrete: roles with vague responsibilities duplicate work or leave gaps, because two agents can both believe they are the reviewer.

SDK harnesses package handoffs, guardrails, sessions, and tracing. `phases/14-agent-engineering/16-openai-agents-sdk/code/main.py` defines `FunctionTool`, `Handoff`, `Agent`, `InputGuardrail`, `OutputGuardrail`, `Span`, `Runner`, and `GuardrailTripped`, with policies `_triage_policy`, `_billing_policy`, `_support_policy`, `_pii_check`, and `_length_check`. Handoffs are tool calls that transfer control to another agent, and guardrails run around the input and output edges.

`phases/14-agent-engineering/17-claude-agent-sdk/code/main.py` models the harness-as-a-library design with `Tool`, `ToolRegistry`, `Hooks`, `Turn`, `SessionStore`, `AgentRun`, and `Harness`, including built-in tools, subagents, a session store, hooks, and trace context. `phases/14-agent-engineering/18-agno-and-mastra-runtimes/code/main.py` contrasts fast-instantiation and typed-workflow runtimes through `AgnoAgent`, `AgnoSession`, `agno_request_handler`, `MastraTool`, `MastraAgent`, and `MastraWorkflow`.

Orchestration patterns recur across all of them. `phases/14-agent-engineering/28-orchestration-patterns/code/main.py` implements `supervisor_worker`, `swarm`, `hierarchical`, and `debate`, with `classify` routing tasks. The lesson's rule is to prefer autonomous crews only when the task benefits from exploring paths; deterministic flows are easier to test, audit, and cost.

```bash
python3 phases/14-agent-engineering/01-the-agent-loop/code/main.py
python3 phases/14-agent-engineering/12-anthropic-workflow-patterns/code/main.py
python3 phases/14-agent-engineering/13-langgraph-stateful-graphs/code/main.py
```

The `manuals/langchain-101/` manual covers the production Python stack behind these ideas. It pins `langchain` 1.5.0, `langchain-core` 1.8.0, `langgraph` 1.2.22, `deepagents` 0.7.38, and `langsmith` 0.14.17, and explains that `create_agent` returns a `CompiledStateGraph` with `model` and `tools` nodes; LangGraph is the runtime; LangSmith records traces and evaluations; Deep Agents adds planning, subagents, file tools, and context management on top.

Sections 2-1 through 2-6 trace the superstep loop, channels, checkpoint write path, interrupt/resume, stream modes, and checkpoint growth. Sections 4-5 and 4-6 cover middleware hooks and built-in middleware; sections 5-2 and 6-4 cover checkpointers and human-in-the-loop resume; sections 7-3 and 7-4 cover MCP and Deep Agents; and section 8-4 covers security trade-offs such as deserialization, store isolation, approvals, and MCP subprocesses. Its offline captures rebuild with `python3 capture/run.py`.

## 4. Evaluation, observability, failure modes, and defense

Benchmarks measure different things and all have gaps. `phases/14-agent-engineering/19-benchmarks-swebench-gaia/code/main.py` models SWE-bench and GAIA with `Task`, `TaskResult`, `run_task`, `gaia_level`, `swe_demo`, and `gaia_demo`; `phases/14-agent-engineering/20-benchmarks-webarena-osworld/code/main.py` models web and operating-system tasks with `ShoppingApp`, `Task`, and the scripted agents `_agent_task_1`, `_agent_task_2`, and `_agent_task_3`. The lessons warn about contamination, benchmark saturation, and the gap between a benchmark and the user's real distribution. A benchmark score is evidence about a suite, not a guarantee about production.

Computer-use agents add a safety problem. `phases/14-agent-engineering/21-computer-use-agents/code/main.py` defines `Element`, `Screen`, `Action`, `SafetyVerdict`, `SafetyClassifier`, and `run_agent`. The shared contract is that screen content is untrusted input: a webpage can contain instructions addressed to the model, so consequential actions need an independent safety check and confirmation. Voice agents replace screen state with a streaming pipeline. `phases/14-agent-engineering/22-voice-agents-pipecat-livekit/code/main.py` links `Frame`, `Processor`, `VAD`, `STT`, `LLM`, `TTS`, and `Transport` with `link`, emphasizing turn-taking, latency budgets, and barge-in.

Observability turns a trace into evidence. `phases/14-agent-engineering/23-otel-genai-conventions/code/main.py` defines `Span`, `ExternalContentStore`, `Tracer`, `_scripted_llm`, and `_search_tool`, following the GenAI span categories and content-capture limits introduced in Chapter 1. `phases/14-agent-engineering/24-agent-observability-platforms/code/main.py` defines `SpanEvent`, `Annotation`, `evaluate_trace`, `SessionSummary`, and `summarize`, showing how platforms compare against the same incident only if they record the same fields: tool name, arguments, latency, cost, result, and outcome.

Failure modes are design inputs. `phases/14-agent-engineering/26-failure-modes-agentic/code/main.py` defines `TraceStep`, `Trace`, and the detectors `detect_hallucinated_action`, `detect_scope_creep`, `detect_cascading_errors`, `detect_context_loss`, `detect_tool_misuse`, and `detect_success_hallucination`, collected in `DETECTORS` and used by `tag(trace)`. The lesson's method is to review the first wrong action, convert the finding into a rule, keep a separate sample for measuring risk, and stop cascades before they multiply.

`phases/14-agent-engineering/30-eval-driven-agent-development/code/main.py` turns those findings into tests with `EvalCase`, `CaseResult`, `evaluator_optimizer`, `ci_gate`, `check_receipt`, `simulate_mail`, and `run_suite`. Its `ci_gate` compares matched cases, requires all required cases to pass, and allows only a bounded regression drop; the point is that a production report should become a regression test, not a one-time fix.

Prompt injection defense is structurally layered. `phases/14-agent-engineering/27-prompt-injection-defense/code/main.py` implements the PVE pattern — Prompt, Validator, Executor — with `Content` carrying a source tag, `INJECTION_MARKERS`, `looks_like_directive`, `ToolCall`, `Validator`, `Executor`, `MemoryWrite`, and `memory_write_guard`. The validator checks the tool allowlist, scans string arguments, rejects directive-shaped retrieved content that is not from the user, and guards memory writes. The lesson also names where defenses fail: a clever encoding, a legitimate-looking phrase, or a tool result that the model trusts. The validator is one layer; capability limits, approvals, and sandboxes must make disallowed consequences impossible even when the validator misses.

Production runtimes close the reliability gap. `phases/14-agent-engineering/29-production-runtimes/code/main.py` models `request_response`, `streaming`, `Job`, `QueueRuntime`, and `EventBus`. Durable execution, queues, event buses, and scheduled jobs turn an agent from a request-time script into a service with retries, backoff, and observability. The lesson's rule is that observability is load-bearing: a background job that fails silently is worse than a synchronous call that returns an error.

> [!warning] Production trap
> A trace that records only the model's final answer cannot explain a failure. Record the tool call arguments, validation result, observation, exit code, cost, and stop reason; otherwise the first wrong action is invisible and every review starts from zero.

## 5. The agent workbench: constraints, state, scope, and verification

The second half of Phase 14 asks why capable models still fail and answers with the surrounding workbench rather than a better prompt. `phases/14-agent-engineering/31-agent-workbench-why-models-fail/code/main.py` defines `WORKBENCH_SURFACES = ["instructions", "state", "scope", "feedback", "verification", "review", "handoff"]`, plus `RepoTask`, `RunResult`, `stub_agent`, and `failure_report`. The prompt-only run touches files outside scope, never runs tests, declares success without acceptance, and leaves no state; the workbench run is identical except that each surface catches a failure.

The minimal workbench is three files. `phases/14-agent-engineering/32-minimal-agent-workbench/code/main.py` writes `AGENTS.md`, `agent_state.json`, and `task_board.json` through `write_initial`, then runs `run_one_turn` and persists with `save_state` and `save_board` using `AgentState` and `Task` dataclasses.

`AGENTS.md` is a router: it tells the agent to read state, board, and rules, and states the definition of done and verification command rather than duplicating the whole manual. `agent_state.json` is the system of record for active task, touched files, assumptions, blockers, and next action. `task_board.json` is the queue with status and acceptance. Running the lesson twice shows the second turn picking up exactly where the first stopped.

```mermaid
flowchart LR
    A["AGENTS.md router"] --> B["agent_state.json"]
    A --> C["task_board.json"]
    A --> D["agent-rules.md"]
    B --> E["Run one turn"]
    C --> E
    D --> E
    E --> F["Runtime feedback: stdout, stderr, exit code"]
    F --> G["Verification gate"]
    G -->|"pass"| H["Reviewer and handoff"]
    G -->|"fail"| I["Feedback record and next action"]
    I --> B
    H --> J["Session boundary"]
    J -->|"next session"| B
```

Instructions become executable constraints when they are machine-checkable. `phases/14-agent-engineering/33-instructions-as-executable-constraints/code/agent-rules.md` holds five rule categories: startup (`state_file_fresh`), forbidden (`no_release_script_edits`), definition of done (`tests_pass`), uncertainty (`opened_question_when_unsure`), and approval (`new_dependency_approved`). `33-instructions-as-executable-constraints/code/main.py` parses them with `Rule`, `TurnTrace`, `parse_rules`, `RuleChecker`, and `score`, and writes a JSON report. The rules are diff-friendly and reviewable, unlike a long prose prompt.

State must be schema-validated and written atomically. `phases/14-agent-engineering/34-repo-memory-and-state/code/main.py` defines `SchemaError`, `validate`, `atomic_write`, and `StateManager`, so a crash cannot leave a truncated JSON file that breaks the next session. `phases/14-agent-engineering/35-initialization-scripts/code/main.py` probes the environment with `Probe`, `probe_runtime`, `probe_dependencies`, `probe_test_command`, `probe_env`, `probe_state_freshness`, `probe_lkg_diff`, `write_lock`, `run_probes`, and `main`, failing loud and in one place when the environment is not ready.

Scope is a contract, not a suggestion. `phases/14-agent-engineering/36-scope-contracts/code/main.py` defines `ScopeContract`, `RunSummary`, `Finding`, `ScopeReport`, `matches_any`, `merge_contracts`, `scope_check`, and `archive`. A scope contract lists allowed path globs, forbidden paths, rollback expectations, and optional egress or step budgets; `scope_check` compares the run summary's touched files against the contract and archives the report. Merging parent and child contracts takes the intersection of permissions and the stricter bound, so delegation cannot widen authority.

Feedback must be captured deterministically, not reconstructed from memory. `phases/14-agent-engineering/37-runtime-feedback-loops/code/main.py` defines `FeedbackRecord`, `REDACTION_PATTERNS`, `redact`, `deterministic_tail`, `maybe_rotate`, `run_with_feedback`, `loop_can_advance`, `load_all`, and `retry_chain`. It keeps the first `HEAD_LINES = 5` and last `TAIL_LINES = 30` of long output, redacts secrets, rotates the log, and refuses to advance the loop when the feedback record is missing. Feedback is not telemetry: telemetry is for dashboards, while feedback is the specific evidence the next turn needs to correct course.

Verification must be deterministic and unforgeable. `phases/14-agent-engineering/38-verification-gates/code/main.py` defines `Finding`, `Artifacts`, `VerdictReport`, `_acceptance_findings`, `_scope_findings`, `_rule_findings`, `_coverage_findings`, `verify`, `_sign`, `record_override`, and `verify_signature`. It checks acceptance, scope, rules, and coverage with a default `COVERAGE_FLOOR_DEFAULT = 0.80`, and any override requires a signed record from `VERIFY_OVERRIDE_SECRET`. The lesson's rule is one report, one path, refuse without exception: a gate that can be talked out of failing is not a gate.

> [!important] Verification link
> Verification gates are the mechanism; [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|AI Agent Evaluation]] is the broader discipline of choosing what to measure, how to compare runs, and how to turn failures into regression cases. The workbench gate is the runtime edge of that discipline.

Review is a separate role from building. `phases/14-agent-engineering/39-reviewer-agent/code/main.py` defines `ReviewerInputs`, `DimensionScore`, `ReviewReport`, the scorers `score_problem_fit`, `score_scope_discipline`, `score_assumptions`, `score_verification`, and `score_handoff`, the list `SCORERS`, and `review`. The reviewer reads the evidence and scores dimensions; it cannot edit the diff, which prevents it from fixing what it should be judging. The rubric is explicit so a score is comparable across sessions.

Handoffs are generated from artifacts, not written from memory. `phases/14-agent-engineering/40-multi-session-handoff/code/main.py` defines `WorkbenchSnapshot`, `HandoffPayload`, `trim_feedback`, `derive_risks`, and `generate_handoff`. The payload carries the seven fields: task id, summary, changed files, commands run, failed attempts, open risks, and next action, plus verdict pointers and the feedback tail. `trim_feedback` keeps the last `TAIL_K = 5` records plus every non-zero exit, so a failure is never trimmed away.

`phases/14-agent-engineering/41-workbench-for-real-repos/code/main.py` runs the same small task under `run_prompt_only` and `run_workbench` with `TaskOutcome`, `ALLOWED`, and `FORBIDDEN` sets, writing a report; the difference is the workbench, not the model. `phases/14-agent-engineering/42-agent-workbench-capstone/code/main.py` packages the workbench into a reusable pack at `PACK_VERSION = "1.0.0"` with `AGENTS_MD`, `AGENT_RULES_MD`, `RELIABILITY_POLICY_MD`, `HANDOFF_PROTOCOL_MD`, `REVIEWER_RUBRIC_MD`, `STATE_SCHEMA`, `BOARD_SCHEMA`, `SCOPE_SCHEMA`, `INSTALL_SH`, `INIT_AGENT_PY`, and `RUN_WITH_FEEDBACK_PY`. The installer is idempotent and the pack version is explicit, because an unversioned workbench change is invisible to every repo that installed it.

## 6. Product judgment, manuals, and the feedback ratchet

Lessons 43 to 54 apply the same discipline before and around the code. `phases/14-agent-engineering/43-frame-the-task-before-code/code/main.py` defines `RepositoryFact`, `TaskFrame`, `validate`, and `render`, forcing the task to name repository evidence, constraints, assumptions, and acceptance before implementation. `phases/14-agent-engineering/44-plan-from-evidence/code/main.py` defines `WorkItem`, `validate`, `execution_waves`, and `plan_document`; dependencies produce execution waves rather than a fictional single timeline. `phases/14-agent-engineering/45-delegate-with-isolation/code/main.py` defines `WorkUnit`, `paths_overlap`, `conflicts`, `waves`, and `delegation_plan`, so parallel work units are checked for path conflicts before they are dispatched.

Feedback becomes a system when corrections are routed and owned. `phases/14-agent-engineering/46-turn-feedback-into-system/code/main.py` defines `Correction`, `Control`, `choose_target`, `normalize_cause`, `promote`, and `ratchet`, turning a one-off correction into an instruction, policy, test, or runtime control. `phases/14-agent-engineering/47-outcomes-before-output/code/main.py` defines `OutcomeFrame`, `validate`, and `decision`, asking what decision the output should change before choosing its format. `phases/14-agent-engineering/48-discover-the-real-workflow/code/main.py` defines `Evidence`, `WorkflowStep`, and `audit`, separating the documented workflow from the one people actually perform.

Risk and slicing follow. `phases/14-agent-engineering/49-map-assumptions-and-risk/code/main.py` defines `Assumption`, `risk_score`, `prioritize`, and `next_experiment`, resolving the riskiest assumption first. `phases/14-agent-engineering/50-choose-the-smallest-testable-slice/code/main.py` defines `Slice`, `score`, `choose`, and `decision`, picking the smallest slice that can change the decision against required proof.

`phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/code/main.py` defines `Decision`, `Specification`, `VALID_MODES = {"locked", "bounded", "delegated"}`, `validate`, and `compile_contract`; locked decisions are fixed, bounded decisions allow judgment within limits, and delegated decisions are left to the agent with an explicit boundary. `phases/14-agent-engineering/52-design-success-metrics/code/main.py` defines `Metric`, `MeasurementPlan`, `validate`, `evaluate`, and `report`. `phases/14-agent-engineering/53-prototype-pilot-or-production/code/main.py` defines `BuildDecision`, `choose_stage`, `required_controls`, and `plan`, matching the stage to the required controls rather than shipping a prototype straight to production.

The final lesson builds the loop that keeps the system improving. `phases/14-agent-engineering/54-build-the-feedback-ratchet/code/main.py` defines `Signal`, `RatchetAction`, `destination`, `promote`, and `backlog`. Each signal carries severity, frequency, owner, and an expiry; `promote` routes it to an evaluation, policy, context, runtime, or backlog artifact, assigns a priority, records verification evidence, and sets a retirement check. The ratchet has an owner and a removal date so the rule set does not grow forever.

```bash
python3 phases/14-agent-engineering/32-minimal-agent-workbench/code/main.py
python3 phases/14-agent-engineering/38-verification-gates/code/main.py
python3 phases/14-agent-engineering/54-build-the-feedback-ratchet/code/main.py
```

The `manuals/agent-substrate-101/` manual supplies the deployment substrate beneath a workbench. It defines an **actor** as one stateful workload with memory, files, and a root filesystem; a **worker** as a pod that runs actors; a **WorkerPool** as the Kubernetes object with fixed replicas; a **snapshot** as the saved state of a suspended actor; and an **atespace** as the named group for actors, templates, and policies.

Substrate separates the session from the pod: a suspended actor is a snapshot and a database row, and a request resumes it onto a worker with room. The manual's measured lesson is that the suspend call is yours — Substrate has no idle timer, so `SuspendActor` must be sent by the harness, and `kubectl ate` or the `Control` gRPC service on `ate-api-server` drives the lifecycle. Requests reach an actor through `atenet-router` with `ate-target-actor`, and egress is default-deny until an `EgressPolicy` names a host. The manual's replay demo runs without a cluster through `python3 capture/demos/turn-gateway/gateway.py --replay ...`.

> [!tip] Expert corner
> The workbench lessons form a cycle, not a checklist: frame the task, plan from evidence, isolate delegation, capture feedback, verify, review, hand off, then turn the correction into a durable control. If any surface is missing, the failure reappears in the next session.

The cycle only works when each surface stays independent: the builder cannot grade its own work, and the handoff is assembled from artifacts rather than recalled.

> [!question]- Think first: Why must a reviewer agent be unable to edit the diff, and why must a handoff be generated rather than written by the agent?
> **Solution:** A reviewer that can edit can fix the problem it is judging and loses independence; separating builder from reviewer keeps the evidence honest. A generated handoff reads state, verdict, review, and feedback artifacts, so it cannot omit a failed attempt or invent a passing test that the artifacts do not show.

## Key takeaways

- The five ingredients of an agent loop are a message buffer, a tool registry, a stop condition, a turn budget, and an observation formatter; native reasoning changes the format, not the need for these controls.
- ReWOO lowers token cost by planning once and passing evidence references, while ReAct remains better when observations change the plan; search methods such as ToT and LATS only pay off with a reliable evaluator.
- Memory is paging plus consolidation: a fixed main context, an external archival store, memory tools, sleep-time summarization, and a hybrid fusion score that includes relevance, importance, and recency.
- Workflows are deterministic code with model calls; agents are model-chosen control flow; stateful graphs and actor runtimes add checkpoints, pause/resume, and asynchronous messaging.
- Evaluation must compare matched cases and turn production failures into required regression cases; a benchmark score is evidence about a suite, not about the user's distribution.
- Prompt injection defense is layered: PVE validation, tool allowlists, memory write guards, approvals, capability limits, and sandboxes — each covers a failure the others miss.
- The workbench surfaces are instructions, state, scope, feedback, verification, review, and handoff; `AGENTS.md` routes, `agent_state.json` and `task_board.json` are the source of truth, and gates must be deterministic and unforgeable.
- Corrections become systems only when they are routed to an owned artifact with verification evidence and a retirement date.

## Chapter exam

**Pass bar:** complete all 8 questions, then check your work with the [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|Study Plan]] and re-run the relevant lesson program for any answer you cannot justify from the code.

**1. In `AgentLoop`, what happens when the model never emits a finish turn, and why is this behavior part of the design rather than an error case?**

> [!success]- Show solution
> **Answer:** The loop runs at most `max_turns` iterations, appends a final turn with content `"budget exhausted"`, and returns it. The budget is a first-class stop condition.
> **Why:** A loop that can run forever can spend unbounded tokens and take unbounded actions. The budget converts a model failure into a bounded, observable outcome; the lesson's demo uses `max_turns=10` so the stop condition is visible.

**2. A ReWOO plan has a step that depends on an upstream step that failed. Why is distinguishing a failed step from a blocked step operationally important?**

> [!success]- Show solution
> **Answer:** A failed step ran and returned an error or wrong result, so it can be retried or replaced; a blocked step never ran because its dependency is unresolved, so retrying it wastes work until the dependency is fixed.
> **Why:** `run_workers` returns a `Failure` per failed step and `topological` orders dependencies. Treating a blocked step as a failure triggers pointless retries, while treating a failure as blocked hides the real defect and never retries it.

**3. How does Mem0's `Mem0.search` combine vector, KV, and graph evidence, and what failure does the recency term prevent?**

> [!success]- Show solution
> **Answer:** Vector hits supply a relevance score; the fused score is `w_relevance * relevance + w_importance * importance + w_recency * recency`, where recency is `0.5 ** (elapsed / halflife)`. KV records are added with a fixed relevance of `0.4` for user-scoped lookups, and the graph supplies related edges with invalidation.
> **Why:** Pure similarity can retrieve an old but topically similar memory over a recent decision. The recency term and importance term break that tie, while user scoping prevents cross-user leakage and the graph preserves relationships.

**4. Why can `InMemoryCheckpointer` in the LangGraph toy resume after a human approval, and what would break if checkpoints were only written at the end of a run?**

> [!success]- Show solution
> **Answer:** `Runner` saves `(step_name, deep-copied state)` after every node, so `PausedAtNode` can be resumed from the last saved step with an override. If checkpoints were written only at the end, a pause or crash would lose all prior node state and force a restart.
> **Why:** The graph is state plus transitions; durability requires persisting the transition boundary, not just the final result. The same reasoning appears in the production scaling and durable execution lessons.

**5. A prompt-injection validator scans string arguments and retrieved content, but an attack still succeeds. Name three additional layers that could have prevented the consequence.**

> [!success]- Show solution
> **Answer:** Any three of: tool allowlist and capability exposure (do not register dangerous tools), human approval for consequential actions, memory-write guard, sandbox or filesystem confinement, network egress policy, output/verification gate, and an independent safety classifier on the action.
> **Why:** `Validator` rejects known markers but cannot catch every encoding or legitimate-looking phrase. The PVE lesson itself says defenses fail; the structural controls must make the disallowed effect impossible or approval-gated even when validation misses.

**6. In the workbench, why is `agent_state.json` the system of record while `AGENTS.md` is only a router?**

> [!success]- Show solution
> **Answer:** `AGENTS.md` points the agent to the state, board, and rules; the mutable facts — active task, touched files, assumptions, blockers, next action — live in `agent_state.json`, and the queue lives in `task_board.json`.
> **Why:** If the instructions file accumulates status, it drifts and becomes stale. Keeping the router small and the state machine-readable lets a second session resume from saved state, and lets `run_one_turn` update the record deterministically.

**7. Why does `HandoffPayload` include the failed attempts and a `verdict_pointer` instead of only a summary paragraph?**

> [!success]- Show solution
> **Answer:** The next session needs to know what was tried and failed, which files changed, what risks remain, and where the verification and review artifacts live. The pointers make the claims checkable.
> **Why:** Generated handoffs read state, verdict, review, and feedback artifacts; `trim_feedback` keeps non-zero exit records even when trimming. A prose summary can omit the failure or overstate success, which makes the next agent repeat work or trust an unverified claim.

**8. Why does the feedback ratchet give each `Signal` an `expires_after_days` and a `retirement_check`?**

> [!success]- Show solution
> **Answer:** The rule set is supposed to shrink as well as grow. The retirement check names when a control can be removed or revised if the failure has not recurred within the expiry window.
> **Why:** Without retirement, every incident adds a permanent rule, and the instruction or policy pile becomes a source of bloat and conflicts. The ratchet pairs promotion with a review date and owner so the system stays auditable.

## Build and experiment task

Extend the minimal agent workbench and prove that state persists across turns and that a verification gate blocks a false success claim.

1. Run the baseline twice and record the before/after state and board transitions:

   ```bash
   python3 phases/14-agent-engineering/32-minimal-agent-workbench/code/main.py
   python3 phases/14-agent-engineering/32-minimal-agent-workbench/code/main.py
   ```

2. In a temporary copy of `phases/14-agent-engineering/32-minimal-agent-workbench/code/main.py`, add a field `verification_runs` to `AgentState` and a function `verify(state, board, exit_code)` that refuses to mark a task `"done"` unless the acceptance command's exit code is `0`. Change `run_one_turn` to call it after the test file is touched.
3. Run the lesson with exit code `1` and verify the task stays `"in_progress"`, the blocker is recorded, and `next_action` names the failed verification. Then run with exit code `0` and verify the task transitions to `"done"` and `touched_files` resets.
4. Next, apply the scope and feedback ideas: run `python3 phases/14-agent-engineering/36-scope-contracts/code/main.py` and `python3 phases/14-agent-engineering/37-runtime-feedback-loops/code/main.py`. Identify which fields in `ScopeReport` and `FeedbackRecord` correspond to your new state fields.
5. Verify with these criteria: the second run resumes from the saved state rather than restarting, a failed verification never marks the task done, a forbidden file write appears in the scope report, and long feedback is trimmed to head and tail with non-zero exits preserved.
6. Optional extension: copy `phases/14-agent-engineering/40-multi-session-handoff/code/main.py`, feed your workspace snapshot into `generate_handoff`, and confirm the generated `handoff.json` contains changed files, failed attempts, open risks, and a `next_action`.

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms|03 — Autonomous systems and multi-agent swarms]]
