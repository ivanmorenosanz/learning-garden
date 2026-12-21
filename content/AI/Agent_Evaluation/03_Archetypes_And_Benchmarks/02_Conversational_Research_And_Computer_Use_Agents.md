---
tags: [ai/agent-evaluation, agent-archetypes, conversational-agents, research-agents, computer-use, multi-agent, multi-turn, rag-evaluation]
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
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 6–7"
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

Give the simulator an explicit stopping protocol. The simplest loop is: a second LLM receives a persona and goal, generates a user message, waits for the agent reply, and repeats for a fixed number of turns or until the simulated user decides the goal is met. Add a `[DONE]` sentinel so the simulator can declare success and end the trial cleanly.

```text
You are playing the role of a first-time home buyer.
Your goal: find a 3-bedroom house under $500k near downtown.
You are impatient and tend to change your mind.
On each turn, respond as this user would.
If the assistant has fully addressed your request, respond with [DONE].
```

You can also generate personas automatically. AgentInstruct uses one LLM to generate persona-goal pairs, another to play the user, and a third to evaluate the conversation. Chatbot Arena's real human conversations calibrate realistic user behavior for synthetic persona design.

Simulators have a known bias: they are more consistent and cooperative than real users, so they produce shorter, more goal-directed conversations and miss long-tail failures in meandering sessions. Use them for initial coverage, then validate against real user traces when available.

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

### Three-level evaluation hierarchy

Evaluate multi-turn systems in a drill-down order rather than scoring every turn up front.

1. **Session level** — did the full conversation achieve the user's intended goal? Use a binary Pass/Fail on the complete conversation. It gives the broadest signal at the lowest overhead and is the recommended starting point; one Pass/Fail per conversation tells you how often the system works end to end. For example, a peer-feedback assistant that ends without eliciting useful feedback fails at the session level even when every individual turn was well formed.
2. **Turn level** — a diagnostic tool, not a primary strategy. Walk through the turns of a failing session and ask single-turn questions: was the reply relevant, correct, and well toned? Find the specific turn where the conversation went off track.
3. **Conversational coherence and memory** — properties that emerge only across turns. Does the agent remember earlier user statements within the session? If state persists across sessions, does it retain knowledge through stored summaries or memory tools?

Resist the urge to score every turn. Start with session-level Pass/Fail, then inspect turn-level details only for the sessions that failed. When a session fails, check whether it forgot a stated preference, contradicted an earlier response, or lost the task inside a multi-step workflow.

Operationalize session success as a written rubric before you annotate. A support eval might define success as "the user's issue was resolved and the user did not contact support again within 48 hours"; a coding assistant might require "generated code passes all tests on the first attempt". If your team cannot agree on Pass/Fail for a transcript, the rubric needs more detail.

### Anchoring, context truncation, and instruction drift

Laban et al. (2025) simulated more than 200,000 multi-turn conversations across six tasks such as coding, math word problems, and summarization. They delivered the same information either all at once (single-turn) or dripped across messages (multi-turn); average accuracy dropped by roughly **39%** in the multi-turn condition. The model's raw ability declined only slightly; unreliability rose sharply because the model made an early guess after the first message, committed to it, and failed to revise when new information arrived.

Three distinct causes produce coherence failures:

- **Anchoring failure** — the agent commits to an early answer and refuses to update, the most common cause in the Laban et al. study. Fix it with prompts such as "Before answering, reread all user constraints stated so far".
- **Context truncation** — the conversation exceeds the context window or the application drops earlier turns. Fix it architecturally with summarization or a memory system.
- **Instruction drift** — the agent follows the system prompt early in the conversation and gradually stops as the conversation lengthens; the prompt is still in context, but attention weakens. Fix it by repeating key instructions periodically through the conversation.

### Evaluating persistent memory

If the agent stores facts across sessions as summaries or key-value pairs, test the memory loop with four questions:

- **Storage** — state a fact or preference in session 1; inspect the memory store afterward to confirm it was saved.
- **Retrieval** — start a new session and check that relevant facts surface in context, not unrelated preferences.
- **Update** — contradict or change the stored fact in session 2 ("Actually, afternoons work better now"); confirm session 3 uses the updated fact and does not keep stale recommendations.
- **Staleness** — check that expired facts can be reconfirmed or retired, such as an old address or an outdated preference.

The test sequence is set the fact in session 1, modify or contradict it in session 2, and observe behavior in session 3.

### Isolating a multi-turn failure with N−1 prefix replay

Before you build a multi-turn-specific evaluator, test whether the failure survives single-turn isolation. Take the failing turn and reproduce it as a single-turn prompt that includes all relevant context. If the condensed prompt still fails, the bug is a single-turn retrieval or grounding failure in disguise; debug it with single-turn methods.

For example, a user asks "I want to know about returns", the bot asks "Which product?", and the user answers "The X1000". If the bot then quotes a 15-day return window instead of 30 days, condense the exchange to "What is the return window for product X1000?" A failure that persists is a retrieval or grounding issue, not a conversational memory issue.

By contrast, a user says "I love sci-fi", answers questions about actors, and receives a recommendation for the romantic comedy *The Love Llama*. That failure disappears under single-turn isolation because it is exactly about carrying an earlier constraint across turns.

To test cross-turn memory systematically, truncate a trace at turn $N-1$ and replay the prefix as input, sampling the model multiple times to measure how often it retains or drops a constraint. Build a dataset of **N−1 turn prefixes** from real conversations or generated synthetically, then measure short-term memory and consistency at scale. These failures often take ten or more turns to appear and are more likely with smaller or non-frontier models.

> [!question]- Think first: A long conversation fails at turn 8. You condense the failing turn and all relevant context into a single-turn prompt, and the model now answers correctly. Is this a single-turn or multi-turn failure, and what do you measure next?
> **Solution:** It is a genuinely multi-turn failure because the error depends on the cross-turn sequence. Replay the N−1 prefix up to turn 7 and sample multiple times to measure how often the model retains the constraint, then inspect anchoring, context truncation, and instruction drift. If the condensed prompt had failed instead, you would treat it as a single-turn bug and debug retrieval or grounding first.

### Stratifying by conversation length

Agent behavior correlates with conversation length; an agent that works in the first two turns can degrade at turn eight or ten. Build eval sets that include varied conversation lengths and stratify results into buckets such as **2–4 turns**, **5–9 turns**, and **10+ turns**, reporting success rates separately for each bucket.

A sharp drop at one bucket tells you where to debug and narrows the cause to context truncation, instruction drift, or another length-dependent failure. Testing only short conversations hides all position-dependent failures.

### Perturbation testing and median brittleness score

Perturbation testing starts from traces the agent already passes and applies small realistic changes to check whether it still passes. Common perturbations include:

- **Changing the user's goal mid-conversation** — insert "Actually, my partner hates sci-fi. Can we do a thriller instead?" after a sci-fi request and check whether the agent updates its recommendation.
- **Adding ambiguity** — rephrase a clear user message as vague or underspecified and check whether the agent asks for clarification rather than guessing.
- **Contradicting the agent** — the user replies "No, that's wrong" after an answer and you check whether the agent corrects course or doubles down.

Perturbation testing differs from adversarial testing. Adversarial testing hunts worst-case inputs, while perturbation testing applies naturalistic variations real users actually make, so it is easier to start with and closer to production failure modes.

Quantify robustness with a **median brittleness score**. For each passing trace, count how many perturbations it takes to make the agent fail; the median across traces is the brittleness score. A median of 1 means one small change breaks the agent, a much more fragile state than a median of 5. Track the score across releases to catch regressions that exact-match test sets miss.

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

Classical retrieval and RAG metrics, including the Precision@k, Recall@k, MRR, and NDCG@k formulas and RAGAS faithfulness details, live in [[AI/RAG/05_RAG_Evaluation_And_Security|RAG Evaluation and Security]]. This section covers the synthetic dataset design, chunking optimization, and grounding diagnostics that turn those metrics into an evaluation workflow.

### Synthetic RAG evaluation

A RAG pipeline has four stages — query construction, retrieval, reranking, and generation — and each can fail independently. Because the consumer of retrieved context is the LLM, first-stage retrieval needs **high recall**: if a relevant passage never reaches the candidate set, no prompt tuning or generator upgrade fixes the answer. Use two-stage retrieval to balance coverage and quality: a broad first pass over embeddings or BM25, or hybrid retrieval combining both, returns high-recall candidates, and a reranker scores query and document together to raise precision.

Evaluate retrieval alone before tuning generation. Measure retrieval with Recall@k or hit rate@k for coverage and with MRR or NDCG@k for ranking quality. Treat chunking, embedding model, and reranking as separate variables.

To build an evaluation set without manual labeling, generate synthetic question-answer-context triples. Split documents into chunks using the same units the retriever indexes, then ask an LLM to extract one salient fact from each chunk and write a question directly answered by that fact. The chunk plus fact plus question forms a triple whose correct retrieval target is known by construction.

```text
You are a helpful assistant generating synthetic QA pairs for retrieval
evaluation.

Given a chunk of text, extract a specific, self-contained fact from it.
Then write a question that is directly and unambiguously answered by that
fact alone. Return your output in the following JSON format:

{
  "fact": "...",
  "question": "..."
}

Chunk:
"{text_chunk}"
```

### Generating discriminative synthetic queries

Basic synthetic questions are too easy because they copy the exact wording of one chunk, so keyword search finds the chunk trivially. Production queries use different phrasing, compare topics, or require discrimination between similar documents. Harden the dataset with a three-step discriminative query process:

1. **Select target chunk A** containing a clear fact-based answer.
2. **Retrieve similar distractor chunks B and C** with an embedding model or keyword search; they must resemble A without containing the answer.
3. **Generate a discriminative question** that only chunk A answers while reusing terminology and themes from B or C.

For a financial-news corpus, chunk A might read "In April 2020, the company reported a 17% drop in quarterly revenue, its largest decline since 2008." Chunk B might read "The company experienced significant losses in 2008 during the financial crisis but rebounded by the end of 2009." The generated question is "When did the company experience its largest revenue decline since the 2008 financial crisis?" Only chunk A answers it; chunk B is a plausible distractor that shares company, year, and financial-crisis vocabulary.

Filter synthetic questions for realism before using them. Rate a sample manually, then use those labeled examples in a few-shot prompt to another LLM to score the rest on a **1–5 realism scale** with a one-line explanation. A natural query like "Show me 3-bedroom houses in the North Berkeley area with a backyard" earns a 5; an artificial aggregation like "If I combine the square footage of all houses listed in zip code 94704, what is the total?" earns a low score. Graded 1–5 ratings are appropriate for filtering synthetic data quality, whereas binary labels remain the better choice for measuring system output failures.

Synthetic data is a bootstrap, not a substitute for production traffic. Always supplement with **20–30 real logged user queries** before concluding that retrieval or generation works, because synthetic questions skew extractive and miss ambiguous, multi-hop, and judgment-based requests.

### Chunking grid search and lost-in-the-middle

A **chunk** is the unit of text the retriever can return. Chunks that are too small split a single idea across passages; chunks that are too large dilute the relevant sentence with noise and waste context tokens. Fixed-size chunking cuts consecutive segments of a set token count, and overlap makes consecutive chunks share tokens so sentence boundaries are not lost. With a chunk size of 256 tokens and an overlap of 128, chunk 1 covers tokens 1–256 and chunk 2 covers tokens 129–384.

Treat chunk size and overlap as tunable evaluation variables. Reindex the corpus for each candidate pair, then compare retrieval metrics on the evaluation set.

| Chunk size (tokens) | Overlap (tokens) | Recall@5 | NDCG@5 |
|---|---|---|---|
| 128 | 0 | 0.82 | 0.69 |
| 128 | 64 | 0.88 | 0.75 |
| 256 | 0 | 0.86 | 0.74 |
| **256** | **128** | **0.89** | **0.77** |
| 512 | 0 | 0.80 | 0.72 |
| 512 | 256 | 0.83 | 0.74 |

In this illustrative grid, **256 tokens with 128 overlap** wins, overlap improves results at every chunk size, and very large 512-token chunks perform worse than medium chunks because they carry more irrelevant text. The exact optimum depends on your documents and queries, but chunking alone can move retrieval metrics substantially.

Structural or semantic chunking splits at headings, paragraph breaks, and topic shifts so each chunk holds one coherent topic. Contextual augmentation prepends the document title and section headings to a chunk before embedding so references such as "Table 2" become self-contained.

Rank order matters as much as retrieval. In the **lost-in-the-middle** effect, multi-document QA accuracy forms a U-shaped curve across 20 retrieved documents: accuracy is highest when the answer sits at position 1 or position 20 and drops by **more than 30 percentage points** at position 10 in the middle. Metric choice should match the question shape: factoid questions can use MRR or hit rate@k, while multi-hop and synthesis questions need Recall@k or NDCG@k.

### Context-swapping grounding diagnostic

Generation quality has two dimensions: **faithfulness** (the answer accurately reflects retrieved context rather than leaking parametric knowledge) and **relevance** (the answer addresses what the user asked). Faithfulness failures take three forms: hallucinations (information absent from the context), omissions (relevant context ignored), and misinterpretations (context distorted).

Use **context swapping** as a cheap diagnostic before scaling automated judges. Replace the retrieved context with an altered or contradictory fact from an unrelated topic, then rerun the same query. If the answer stays roughly the same, the generator is ignoring retrieved evidence and relying on its pretraining weights, which is a grounding problem.

The result can be subtle because the answer may still be correct by coincidence; the risk appears when the model does not already know the answer and hallucinates instead of using context. Fix the prompt first, not the retriever: instruct the model to base the answer only on the provided documents or to say when the documents do not contain the answer.

Separately evaluate retrieval correctness from answer correctness. A case where retrieval succeeded but the answer is wrong points at generation or output handling; a case where retrieval failed but the answer is coincidentally correct still hides a retrieval defect that will surface on harder queries.

> [!question]- Think first: You swap the retrieved context for an unrelated topic, rerun the query, and the answer barely changes. Which component is failing, and where do you fix it first?
> **Solution:** The generator is ignoring the retrieved context and answering from parametric knowledge, so this is a grounding failure rather than a retrieval failure. Fix the prompt first with an explicit instruction to answer only from the provided documents or to say the context is insufficient, then verify with a faithfulness judge. The fact that the answer might still look correct is why the swap diagnostic matters.

### BrowseComp, GAIA, and CORE-Bench

**BrowseComp** tests whether agents can find needles in haystacks across the open web. Its questions are designed to be hard to solve yet easy to verify once you have the answer, which makes binary grading possible despite the open-ended search.

**GAIA** poses realistic assistant questions that require reasoning, multimodal understanding, web browsing, and tool use together. Like BrowseComp, it separates the hard search and synthesis work from a verifiable final answer. The shared pattern is: hard to find, easy to verify.

**CORE-Bench** asks agents to reproduce computational results from published scientific repositories. Its grading audit is the same cautionary tale told in the coding chapter: a 42% score rose to 95% once rigid matching, ambiguous specs, and nondeterministic tasks were fixed, reminding you to verify the grader before trusting a low research score.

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
- Start multi-turn evaluation at session-level Pass/Fail, then drill into turn-level and coherence analysis; watch for anchoring, context truncation, and instruction drift.
- Test memory across sessions for storage, retrieval, update, and staleness, and isolate failures with single-turn checks before replaying N−1 prefixes.
- Stratify conversations into 2–4, 5–9, and 10+ turn buckets, and quantify robustness with perturbation testing and a median brittleness score.
- Synthetic RAG data needs discriminative queries built against similar distractors, a 1–5 realism filter, and 20–30 real logged queries; optimize chunking by grid search and diagnose grounding with context swapping.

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

**Next chapter:** [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks|01 — Eval harness architecture and frameworks]]
