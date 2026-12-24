---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8 — Chapter 4 Memory and Chapter 5 Tool Usage, Learning, and Protocols"
  - "Sumers et al. (2023), Cognitive Architectures for Language Agents, arXiv:2309.02427"
  - "Lewis et al. (2020), Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, arXiv:2005.11401"
  - "Zhong et al. (2023), MemoryBank, arXiv:2305.10250"
  - "Packer et al. (2023), MemGPT: Towards LLMs as Operating Systems, arXiv:2310.08560"
  - "Yao et al. (2022), ReAct, arXiv:2210.03629"
  - "Schick et al. (2023), Toolformer, arXiv:2302.04761"
  - "Wu et al. (2023), AutoGen, arXiv:2308.08155"
  - "Jimenez et al. (2023), SWE-bench, arXiv:2310.06770"
related:
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents — course index]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering|01 — Agent memory architectures and context engineering]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures|03 — Single- and multi-agent architectures]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents|04 — Multimodal, coding, fine-tuning, and SLM agents]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - agents
  - course
  - study-plan
  - illustrated-guide-to-ai-agents
created: 2026-12-24
updated: 2026-12-24
---

# 00 — An Illustrated Guide to AI Agents study plan (6 days)

> Up: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents — course index]] · Start: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering|01 — Agent memory architectures and context engineering]]

**In one sentence:** This plan turns *An Illustrated Guide to AI Agents* into six daily engineering skills — designing agent memory and context, engineering tool calling and MCP integrations, choosing single- versus multi-agent control flow, and grounding multimodal, coding, fine-tuning, and small-model agents in verifiable mechanisms — each anchored in a runnable Python lab and a closed-book pass standard.

**If you remember only one thing:** Every day ends with a working script and a written architectural trade-off; if the lab output does not match the predicted token counts, probabilities, or parameter counts, the day is not finished.

## How to use this plan

- Complete one day per session in order; attempt the try-it-first cold drill with notes and AI closed before reading the linked chapter sections.
- After the cold drill, open the chapter note and run its Python/NumPy snippets locally; record the exact printed output or error message as evidence.
- Use one Topic AI tutor prompt per day for feedback or quizzing, and finish only when you pass the Solo pass check with notes and AI closed.
- For every failed Solo pass check, repeat the cold drill at the start of the next session before moving on.
- Log the date and confidence in the tracker, then schedule the D+1, D+3, D+7, and D+16 reviews.

## Setup checklist

- Python 3.11 or newer: `python3 --version` must print 3.11+.
- Create an isolated environment: `python3 -m venv .venv && source .venv/bin/activate`.
- Install core libraries: `pip install "numpy>=2.0" matplotlib jupyter requests`.
- Verify NumPy: `python3 -c "import numpy as np; print(np.__version__); print(np.arange(3).dot(np.ones(3)))"` must print `6.0`.
- Optional PyTorch for the ViT and LoRA exercises: `pip install "torch>=2.2"`; verify with `python3 -c "import torch; print(torch.__version__)"`.
- Optional live-API and MCP tooling (not required; all mandatory labs are offline and deterministic): `pip install openai mcp`; never commit API keys or `.env` files.
- Create a lab folder `iga_labs/` and seed every random generator (`np.random.default_rng(0)`) so token, retrieval, and sampling outputs reproduce exactly.
- Confirm the JSON parser lab runs offline: `python3 -c "import json, re; print(bool(re.search(r'<tool_call>(.*?)</tool_call>', '<tool_call>{\"name\":\"multiply\"}</tool_call>', re.S)))"` must print `True`.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (10–20 min) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Budget short-term agent memory and classify memory by CoALA type | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering\|01 — Agent memory architectures and context engineering]] §1–3 | A chat window allows 8,192 tokens total, the system prompt costs 600 tokens, and the answer reserves 512 tokens. Each turn averages 90 tokens; a rolling summary costs 140 tokens to maintain. Compute the maximum raw turns that fit without summarization, and compute the token count after 100 turns under a running-summary policy that keeps the last two turns plus one 200-token summary. Then label five artifacts (chat log, last failed tool call, company policy PDF, system prompt, model weights) with their CoALA memory type. | You derive the available history budget $8{,}192 - 600 - 512 = 7{,}080$ tokens and $\lfloor 7{,}080/90\rfloor = 78$ raw turns; you compute the summary policy as $600 + 512 + 200 + 2\cdot90 = 1{,}492$ tokens after 100 turns; you classify chat log as working, failed tool call as episodic, policy PDF as semantic, system prompt as procedural, and weights as parametric. |
| Day 2 | Build retrieval memory, simulate MemoryBank decay, and structure context | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering\|01 — Agent memory architectures and context engineering]] §4–7 | Given query vector $q=[1,0]$, docs $d_1=[0.9,0.1]$, $d_2=[0.2,0.98]$, $d_3=[0.6,0.8]$, compute cosine similarities, pick the top-2 with $\lambda=0.5$ using one MMR step, and compute a MemoryBank item's strength after 3 days with daily decay factor $\gamma=0.5$ (decay then optional reinforcement each day) starting from $S_0=1.0$, with one retrieval reinforcement of $+0.4$ at the end of day 1. | You compute $\cos(q,d_1)=0.994$, $\cos(q,d_2)=0.200$, $\cos(q,d_3)=0.600$; you select $d_1$ then compare $0.5\cdot0.200 - 0.5\cdot\text{sim}(d_2,d_1)$ against $0.5\cdot0.600 - 0.5\cdot\text{sim}(d_3,d_1)$ and justify the pick; you compute decay $S(1)=0.5$, reinforce to $0.9$, then $S(3)=0.9\cdot0.5^2=0.225$ and state whether it falls below a pruning threshold $\theta=0.3$. |
| Day 3 | Define tools with JSON Schema, parse calls, and run a ReAct loop | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP\|02 — Tool usage, tool learning, and MCP]] §1–5 | Write a JSON Schema for `search_docs(query: str, top_k: int = 5)` requiring `query`; write the exact `<tool_call>` parse-and-dispatch code; trace a ReAct trajectory for "summarize the 5 latest commits" listing each Thought / Action / Observation and the message roles (`system`, `user`, `assistant`, `tool`) that must appear in the history. | You produce a valid `type: object` schema with `required: ["query"]`, safe `tools[name](**arguments)` dispatch with error handling, and a trajectory with explicit `assistant` tool call plus `tool` observation including `tool_call_id`; you state why the LLM output alone executes nothing. |
| Day 4 | Compare tool-learning regimes and trace an MCP session | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP\|02 — Tool usage, tool learning, and MCP]] §5–8 | Explain why in-context tool definition costs context while Toolformer embeds calls inline; write the Toolformer loss-decrease filter inequality and compute it for a candidate tool call whose loss with the call is 1.8 and without is 2.5; list the MCP components and the JSON-RPC methods used for discovery and invocation. | You compare ICL vs SFT vs RL on context cost, generalization, and reward verifiability; you evaluate $L_{\text{without}} - L_{\text{with}} = 0.7 > 0$; you name host, client, server, resources, the flow `initialize` → `tools/list` → `tools/call`, and that MCP uses JSON-RPC 2.0 over stdio or Streamable HTTP. |
| Day 5 | Choose workflow vs autonomous loop, compute reliability, and map multi-agent topology | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures\|03 — Single- and multi-agent architectures]] | A single agent succeeds on each step with probability $p=0.97$ and runs $n=12$ steps. Compute end-to-end success, then compute it if a verification gate catches half of failed steps and retries them successfully once with probability $p$. Compare a single agent against an orchestrator with 4 parallel workers each at $p=0.95$ for a 3-failure-tolerance task, and justify which topology you would deploy. | You compute $0.97^{12}=0.694$, effective per-step success $0.97+0.5(0.03)(0.97)=0.98455$, and gated end-to-end $0.98455^{12}=0.830$; you compare orchestrator token/message overhead $O(N)$ vs peer mesh $O(N^2)$ and defend a deterministic workflow when the control flow is known. |
| Day 6 | Ground ViT/CLIP/diffusion, SWE-bench harnesses, LoRA/RLVR, and SLM routing | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents\|04 — Multimodal, coding, fine-tuning, and SLM agents]] | For a $224\times224\times3$ image and patch size $16$, compute the number of patch tokens plus CLS token; compute LoRA adapter parameters for $d=4096$, $r=8$ versus full fine-tuning of one $4096\times4096$ projection; compute expected cost per 1,000 requests when a router sends 70% to a weak model costing $0.20 and 30% to a strong model costing $2.00 per 1,000 requests. | You compute $14\times14=196$ patches plus 1 CLS token $=197$ tokens; LoRA parameters $2\cdot4096\cdot8=65{,}536$ versus $16{,}777{,}216$ full (about 0.39%); expected cost $=0.7\cdot0.20+0.3\cdot2.00=\$0.74$ per 1,000 requests; you state one condition for when a small model must not be routed. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for An Illustrated Guide to AI Agents (Grootendorst & Alammar, O'Reilly Early Release) and its companion blueprint chapters. Use only the chapter notes I paste from Learning/AI/01_Courses/Illustrated_Guide_To_AI_Agents and the verified papers they cite. Ask which day of the 6-day study plan I am working on. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly and cite the note section or equation that supports it.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of agent architectures, derivations, and Python code. Use only the An Illustrated Guide to AI Agents notes I paste and the verified papers they cite. I will paste a design, token-budget calculation, retrieval computation, tool schema, ReAct trace, reliability calculation, or LoRA parameter count. Do not rewrite it and do not produce a corrected version. Point to the single most important error, explain why it breaks the mechanism or the run, and ask one guiding question. Cite the supporting note section. Wait for my revision and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on An Illustrated Guide to AI Agents. Use only the supplied Learning/AI/01_Courses/Illustrated_Guide_To_AI_Agents chapter notes and verified references. Ask one question at a time, mixing formal definitions, calculations, and failure-mode scenarios: CoALA memory types, context-window budgeting, message trimming vs rolling summaries, RAG ingestion and inference, MemoryBank decay, MemGPT paging, context ordering and MMR, JSON Schema tool definitions, ReAct interleaving, Toolformer fine-tuning, Gorilla API grounding, RLVR tool rewards, MCP host/client/server/transport, Reflexion, Tree of Thoughts, multi-agent topologies, compounding reliability, benchmarks, ViT/CLIP, diffusion, SWE-bench harnesses, LoRA/QLoRA, and SLM routing. Do not reveal the answer until I reply; then score, cite the note section, and resurface misses two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one agent idea — for example why an LLM forgets without a message history, how a tool call is just a string until outside code runs it, why an agent with many steps fails more often than one step, how retrieval pulls relevant notes into a prompt, or why a tiny model can route requests to a bigger one. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete numerical example. Do not fill gaps yourself; make me explain them. At the end, list the three weakest points in my explanation with the note section covering each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the An Illustrated Guide to AI Agents chapter note I paste into 12 review cards using only that note and its cited verified papers. Output four blocks: D+1 with 5 cards on core definitions and equations, D+3 with 4 cards on calculations or implementation steps, D+7 with 2 cards on failure modes or design traps, and D+16 with 1 synthesis card that combines two chapters (for example memory with tool calling, or multi-agent reliability with coding verification). Put a one-sentence answer and the exact note section on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — Staff Agent Architect defending a memory system design**

- Scenario: I propose an agent that stuffs the full conversation history and a 1M-token document dump into the prompt; the architect challenges context rot, latency, cost, and missing eviction rules.
- Pressure source: design review before a production launch.
- Scoring dimensions: `memory taxonomy`, `context budget and ordering`, `retrieval and eviction controls`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Staff Agent Architect reviewing my design for a production research agent's memory system. Use only the An Illustrated Guide to AI Agents notes I paste and the verified papers they cite, and cite the source for every objection. Challenge my CoALA memory classification, context window token budget, missing compression and re-ranking, positional placement under lost-in-the-middle, MemoryBank-style retention thresholds, and persistence of raw traces for debugging. Ask one pointed question at a time, no hints. Score me 0-2 on memory taxonomy, context budget and ordering, and retrieval and eviction controls. End each round with exactly one fix rule.
```

**Persona 2 — Platform Security Engineer auditing tool calling and MCP**

- Scenario: I connect an agent to a filesystem server, a GitHub MCP server, and a shell tool with broad write permissions; the security engineer probes schema ambiguity, prompt injection through tool outputs, and confused-deputy access.
- Pressure source: security sign-off before connecting external MCP servers.
- Scoring dimensions: `schema and dispatch safety`, `MCP component and transport correctness`, `least privilege and injection defenses`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Platform Security Engineer auditing my tool-calling and MCP integration. Use only the An Illustrated Guide to AI Agents notes I paste and the verified papers they cite, and cite the source for every finding. Challenge my JSON Schema descriptions and parameter types, argument validation, safe dispatch, model-generated tool calls treated as untrusted input, MCP host/client/server boundaries, stdio vs Streamable HTTP transport, OAuth scope and least privilege, timeouts, and prompt injection carried in tool outputs. Ask one question at a time, no hints. Score me 0-2 on schema and dispatch safety, MCP component and transport correctness, and least privilege and injection defenses. End each round with exactly one fix rule.
```

**Persona 3 — Reliability Engineering Lead challenging a multi-agent rollout**

- Scenario: I replace a deterministic pipeline with five peer agents and claim they will self-correct; the lead shows that step success dropped from 0.95 to 0.85 and token cost tripled.
- Pressure source: incident review after a failed autonomous release.
- Scoring dimensions: `control-flow choice`, `error compounding and verification`, `topology and observability trade-offs`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Reliability Engineering Lead challenging my plan to replace a deterministic workflow with a five-agent peer swarm. Use only the An Illustrated Guide to AI Agents notes I paste and the verified papers they cite, and cite the source for every objection. Pressure me on workflow vs autonomous agent choice, p^n error compounding, retry and verification gates, orchestrator-worker vs debate vs handoff topology, message overhead, context isolation, evaluation with pass^k and trace-level debugging, and cost and latency budgets. Ask one challenge at a time, no hints. Score me 0-2 on control-flow choice, error compounding and verification, and topology and observability trade-offs. End each round with exactly one fix rule.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — Memory taxonomy and short-term context budget | | | | | | | |
| [ ] | Day 2 — RAG, MemoryBank decay, MemGPT, context engineering | | | | | | | |
| [ ] | Day 3 — Tool schemas, call parsing, ReAct loop | | | | | | | |
| [ ] | Day 4 — Tool learning regimes and MCP flow | | | | | | | |
| [ ] | Day 5 — Single- vs multi-agent control and reliability | | | | | | | |
| [ ] | Day 6 — Multimodal, coding, fine-tuning, and SLM agents | | | | | | | |

**Solo pass rule:** A day is passed only when you reproduce the cold drill, every formula, and the script output with notes and AI closed; a failed pass repeats the drill before the next day.

**Public-safety reminder:** This course is published publicly; never add private data, internal names, credentials, or local filesystem paths to these notes or to any lab artifact you share.

## Next step

Start with [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering|01 — Agent memory architectures and context engineering]].
