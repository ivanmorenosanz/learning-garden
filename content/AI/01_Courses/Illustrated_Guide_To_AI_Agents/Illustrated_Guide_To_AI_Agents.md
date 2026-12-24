---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8 — Chapter 4 Memory (pp. 6–52) and Chapter 5 Tool Usage, Learning, and Protocols (pp. 53–96)"
  - "Sumers et al. (2023), Cognitive Architectures for Language Agents, arXiv:2309.02427"
  - "Lewis et al. (2020), Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, arXiv:2005.11401"
  - "Zhong et al. (2023), MemoryBank, arXiv:2305.10250"
  - "Packer et al. (2023), MemGPT: Towards LLMs as Operating Systems, arXiv:2310.08560"
  - "Liu et al. (2023), Lost in the Middle, arXiv:2307.03172"
  - "Yao et al. (2022), ReAct, arXiv:2210.03629"
  - "Schick et al. (2023), Toolformer, arXiv:2302.04761"
  - "Patil et al. (2023), Gorilla, arXiv:2305.15334"
  - "Shinn et al. (2023), Reflexion, arXiv:2303.11366"
  - "Yao et al. (2023), Tree of Thoughts, arXiv:2305.10601"
  - "Wu et al. (2023), AutoGen, arXiv:2308.08155"
  - "Guo et al. (2024), Large Language Model based Multi-Agents: A Survey, arXiv:2402.01680"
  - "Dosovitskiy et al. (2020), An Image is Worth 16x16 Words, arXiv:2010.11929"
  - "Radford et al. (2021), Learning Transferable Visual Models From Natural Language Supervision, arXiv:2103.00020"
  - "Jimenez et al. (2023), SWE-bench, arXiv:2310.06770"
related:
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering|01 — Agent memory architectures and context engineering]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures|03 — Single- and multi-agent architectures]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents|04 — Multimodal, coding, fine-tuning, and SLM agents]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/03_Multimodal_Understanding_And_Generation_Agents|05 — Multimodal understanding and generation agents]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/04_The_Coding_LLM_Agent_And_Sandboxed_Execution|06 — The coding LLM agent and sandboxed execution]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/05_Training_Finetuning_Agents_And_Small_Language_Models|07 — Training, fine-tuning agents, and small language models]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Multimodal_Vision_Audio_And_World_Models|Multimodal vision, audio, and world models]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent memory and repo maps]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP protocol and OAuth 2.1]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|Multi-agent systems and autonomy]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - agents
  - llm
  - memory
  - tool-use
  - mcp
  - multi-agent
  - multimodal
  - coding-agents
  - fine-tuning
  - slm
  - course
created: 2026-12-24
updated: 2026-12-24
---

# An Illustrated Guide to AI Agents — master course map

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Study plan: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]]

> [!abstract] Abstract
> This course is a chapter-by-chapter mastery track through Maarten Grootendorst and Jay Alammar's *An Illustrated Guide to AI Agents* (O'Reilly, 2025/2026 Early Release) [1]. The Early Release PDF contains two complete chapters directly extracted here — Chapter 4 Memory and Chapter 5 Tool Usage, Learning, and Protocols — which build the stateful and acting modules of an augmented LLM [1]. Because the remaining chapters of the thirteen-chapter table of contents are marked unavailable in the Early Release, this track pairs those two primary chapters with five research-backed mastery modules (seven dedicated chapters total): Chapter 6 planning and reflection with Chapter 8 multi-agent collaboration, a Chapters 9–13 synthesis chapter, and dedicated frontier modules for Chapters 9–10 multimodal understanding and generation, Chapter 11 coding agents and sandboxed execution, and Chapters 12–13 agent training, fine-tuning, and small language models. Every chapter supplies formal definitions, LaTeX derivations with symbol legends, runnable NumPy/Python labs, minimal-ink comparison tables, hidden-solution exams, and only verified primary references.

**In one sentence:** An agent is an augmented LLM whose memory, tools, planning loops, and coordination protocols are engineered modules — and this course walks every one of those modules from its cognitive-architecture blueprint to production reliability.

**If you remember only one thing:** The LLM is a stateless next-token function; everything that makes it an agent lives outside the weights — in the context it is given, the tools it may call, the loop that decides what to do next, and the verification gates that keep errors from compounding.

## Start here

1. **[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]]** — **start here first**; the nine-day mastery ladder, setup checklist, six Topic AI tutor prompts, four role-play personas, and the D+1/D+3/D+7/D+16 review tracker.
2. **[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering|01 — Agent memory architectures and context engineering]]** (Book Ch. 4, Early Release PDF pp. 6–52) — working, episodic, semantic, procedural, and parametric memory; short-term compression; RAG; MemoryBank; MemGPT; context engineering.
3. **[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]]** (Book Ch. 5, Early Release PDF pp. 53–96) — tool creation, schemas, selection, ReAct interleaving, Toolformer, Gorilla, ToolRL/Search-R1 reward design, and the Model Context Protocol.
4. **[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures|03 — Single- and multi-agent architectures]]** (Book Blueprint Ch. 6 & 8; companion) — deterministic workflows, ReAct/Reflexion/Tree of Thoughts loops, multi-agent topologies, reliability compounding, and agent benchmarks.
5. **[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents|04 — Multimodal, coding, fine-tuning, and SLM agents]]** (Book Blueprint Ch. 9–13; synthesis companion) — cross-cutting map of ViT/CLIP/diffusion, SWE-bench coding agents and verification harnesses, LoRA/QLoRA and RLVR, and small language models for routing and edge execution.
6. **[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/03_Multimodal_Understanding_And_Generation_Agents|05 — Multimodal understanding and generation agents]]** (Book Blueprint Ch. 9–10; dedicated mastery module) — ViT/CLIP/SigLIP encoders, LLaVA visual instruction tuning, multimodal context budgets, WebArena/OSWorld/HumanEval-V grounding, and diffusion/flow generation tools with verifier loops.
7. **[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/04_The_Coding_LLM_Agent_And_Sandboxed_Execution|06 — The coding LLM agent and sandboxed execution]]** (Book Blueprint Ch. 11; dedicated mastery module) — AST symbol maps and call graphs, CodeAct executable action loops, Agentless localize–repair–validate versus autonomous agents, SWE-bench Verified fail-to-pass grading, and container/microVM sandboxing.
8. **[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/05_Training_Finetuning_Agents_And_Small_Language_Models|07 — Training, fine-tuning agents, and small language models]]** (Book Blueprint Ch. 12–13; dedicated mastery module) — synthetic trajectory SFT and rejection sampling, multi-turn tool-use RLVR/GRPO, LoRA/QLoRA/DoRA, Phi-3/Qwen3 distillation and RouteLLM cascade economics, and edge deployment constraints.

## The 60-second mental model

The book's table of contents is a thirteen-chapter construction of an LLM agent, starting from the base model and adding one capability module at a time [1]. The base LLM (Chapters 2–3) is a stateless text-to-text function; reasoning models add internal test-time computation. Memory (Chapter 4) gives the agent state: a bounded working context fed on every call, plus external long-term stores queried with retrieval or agentic search. Tooling (Chapter 5) turns intention into action: the model emits a structured call, an external harness validates and executes it, and the observation returns to the message history. Planning and reflection (Chapter 6) close the loop so the agent decides what to do next and revises after failure. Evaluation (Chapter 7) measures trajectories, not just final strings. Multi-agent collaboration (Chapter 8) distributes context and roles across communicating agents. Multimodal understanding and generation (Chapters 9–10) widen the input and output channels beyond text. Coding agents (Chapter 11) specialize the loop around repository edits and executable tests. Fine-tuning (Chapter 12) moves tool use and reasoning strategies from prompts into weights through supervised and reinforcement learning. Finally, small language models (Chapter 13) make agentic components cheap, local, and fast enough for routing and edge execution.

```mermaid
flowchart TB
    subgraph F["Foundations — book Ch 1-3 (unavailable in Early Release; prerequisite courses)"]
        L["The LLM: stateless next-token function"]
        R["Reasoning LLMs: test-time thinking"]
        L --> R
    end
    subgraph C["Theme 1 — Core agent modules (Ch 4-5 directly extracted; Ch 6-8 companion blueprint)"]
        M["Ch 4 Memory: working + long-term + context engineering"]
        T["Ch 5 Tooling: definitions, calls, learning, MCP"]
        P["Ch 6 The LLM Agent: plan, act, reflect"]
        E["Ch 7 Evaluating Agents: trajectories and benchmarks"]
        MA["Ch 8 Multi-agent collaboration: topologies and protocols"]
    end
    subgraph X["Theme 2 — Frontier patterns (Ch 9-13 companion blueprint)"]
        MU["Ch 9-10 Multimodal understanding and generation"]
        CA["Ch 11 Coding LLM agent and verification harness"]
        FT["Ch 12 Training and fine-tuning LLM agents"]
        SLM["Ch 13 The SLM: routing and edge execution"]
    end
    R --> M --> T --> P --> E --> MA
    P --> MU --> CA --> FT --> SLM
    M -.-> P
    T -.-> P
    E -.-> MA
```

*Figure 1: The thirteen-chapter architectural roadmap of An Illustrated Guide to AI Agents. Rectangular boxes under Theme 1 Ch. 4–5 come from the complete Early Release PDF chapters extracted directly; Theme 1 Ch. 6–8 and Theme 2 Ch. 9–13 are companion blueprint chapters researched from verified primary papers because those chapters are marked unavailable in the Early Release [1].*

## How this map distinguishes direct chapters from companion blueprints

The Early Release PDF (Revision 2025-10-15) prints a brief table of contents with two chapters marked available — Chapter 4 Memory and Chapter 5 Tooling — and eleven marked unavailable [1]. To keep the track honest, every chapter table row carries an evidence column:

- **Early Release PDF (direct extraction):** the chapter note follows the argument, figures, examples, and summaries of the released PDF pages, then adds verified primary papers, formal derivations, and runnable code.
- **Companion blueprint (research-backed):** the book chapter is not yet released; the note covers the topic announced in the book's table of contents using verified papers from the public AI literature and clearly marks conclusions as research evidence rather than book wording.
- **Book chapter 7 Evaluating Agents** is not a standalone note in this track; its evaluation touchpoints are covered in §5 of Chapter 03 and in the canonical [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] course.

## Theme 1 — Core agent modules (book Ch. 4–8)

This theme builds the agent's state, action interface, control loop, measurement, and coordination surfaces. Chapters 01–02 are direct extractions from the Early Release PDF; Chapter 03 is a companion blueprint for book Chapters 6 and 8.

| # | Chapter | Book roadmap | Evidence status | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering\|01 — Agent memory architectures and context engineering]] | Ch. 4 Memory | Early Release PDF pp. 6–52 (direct extraction) | CoALA five-type memory taxonomy, message trimming vs rolling summaries, RAG, MemoryBank decay, MemGPT paging, context engineering | Grootendorst & Alammar Ch. 4; Sumers et al. 2023; Lewis et al. 2020; Zhong et al. 2023; Packer et al. 2023; Liu et al. 2023 |
| 02 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP\|02 — Tool usage, tool learning, and MCP]] | Ch. 5 Tooling | Early Release PDF pp. 53–96 (direct extraction) | Tool creation, JSON Schema definitions, ReAct interleaving, Toolformer/Gorilla, RLVR tool rewards, MCP host/client/server | Grootendorst & Alammar Ch. 5; Yao et al. 2022; Schick et al. 2023; Patil et al. 2023; Shao et al. 2024 |
| 03 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures\|03 — Single- and multi-agent architectures]] | Ch. 6 The LLM Agent + Ch. 8 Multi-agent Collaboration (Ch. 7 evaluation touchpoints) | Companion blueprint (unavailable in Early Release) | Deterministic workflows vs autonomous loops, ReAct/Reflexion/Tree of Thoughts, orchestrator-worker, debate, AutoGen group chat, reliability compounding | Grootendorst & Alammar blueprint Ch. 6 & 8; Yao et al. 2022; Shinn et al. 2023; Yao et al. 2023; Wu et al. 2023; Du et al. 2023; Guo et al. 2024 |

## Theme 2 — Frontier agent patterns and the full seven-chapter mastery map (book Ch. 4–13)

This theme widens perception, generation, code execution, training, and deployment economics. The consolidated table below lists all seven dedicated chapters: Chapters 01–02 come from the Early Release PDF (book Ch. 4–5) and Chapters 03–07 are full paper-backed mastery modules covering book Chapters 6 and 8–13, which are marked unavailable in the Early Release [1]. Chapter 04 is the cross-cutting synthesis; Chapters 05, 06, and 07 are dedicated deep-dive modules for multimodal agents, coding agents, and training/SLM deployment.

| # | Chapter | Book roadmap | Evidence status | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering\|01 — Agent memory architectures and context engineering]] | Ch. 4 Memory | Early Release PDF pp. 6–52 (direct extraction) | CoALA memory taxonomy, working context budgeting, compression, RAG, MemoryBank decay, MemGPT paging, context engineering | Grootendorst & Alammar Ch. 4; Sumers et al. 2023; Lewis et al. 2020; Zhong et al. 2023; Packer et al. 2023; Liu et al. 2023 |
| 02 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP\|02 — Tool usage, tool learning, and MCP]] | Ch. 5 Tooling | Early Release PDF pp. 53–96 (direct extraction) | Tool creation, JSON Schema definitions, ReAct interleaving, Toolformer/Gorilla, RLVR tool rewards, MCP host/client/server | Grootendorst & Alammar Ch. 5; Yao et al. 2022; Schick et al. 2023; Patil et al. 2023; Shao et al. 2024 |
| 03 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures\|03 — Single- and multi-agent architectures]] | Ch. 6 The LLM Agent + Ch. 8 Multi-agent Collaboration (Ch. 7 evaluation touchpoints) | Paper-backed mastery module (book Ch. 6–8 unavailable in Early Release) | Deterministic workflows vs autonomous loops, ReAct/Reflexion/Tree of Thoughts, orchestrator-worker, debate, AutoGen group chat, reliability compounding | Grootendorst & Alammar blueprint Ch. 6 & 8; Yao et al. 2022; Shinn et al. 2023; Yao et al. 2023; Wu et al. 2023; Du et al. 2023; Guo et al. 2024 |
| 04 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents\|04 — Multimodal, coding, fine-tuning, and SLM agents]] | Ch. 9–13 synthesis | Paper-backed synthesis module (book Ch. 9–13 unavailable in Early Release) | Cross-cutting map of ViT/CLIP/diffusion, SWE-bench verification harnesses, LoRA/QLoRA, RLVR, and SLM routing economics | Dosovitskiy et al. 2020; Radford et al. 2021; Jimenez et al. 2023; Xia et al. 2024; Hu et al. 2021; Dettmers et al. 2023; Shao et al. 2024; Ong et al. 2024 |
| 05 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/03_Multimodal_Understanding_And_Generation_Agents\|05 — Multimodal understanding and generation agents]] | Ch. 9 Multimodal Understanding + Ch. 10 Multimodal Generation | Paper-backed mastery module (book Ch. 9–10 unavailable in Early Release) | ViT patch tokens, CLIP/SigLIP alignment, LLaVA projection and visual instruction tuning, multimodal context budgets, WebArena/OSWorld/HumanEval-V grounding, DDPM/DDIM/flow generation with verifier loops | Dosovitskiy et al. 2020; Radford et al. 2021; Zhai et al. 2023; Liu et al. 2023; Zhou et al. 2023; Xie et al. 2024; Zhang et al. 2024; Ho et al. 2020; Song et al. 2020; Lipman et al. 2022 |
| 06 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/04_The_Coding_LLM_Agent_And_Sandboxed_Execution\|06 — The coding LLM agent and sandboxed execution]] | Ch. 11 The Coding LLM Agent | Paper-backed mastery module (book Ch. 11 unavailable in Early Release) | AST symbol maps and call graphs, CodeAct executable Python action loops, Agentless localize–repair–validate vs autonomous agents, SWE-bench Verified fail-to-pass grading, container/microVM sandboxing and command guardrails | Jimenez et al. 2023; Xia et al. 2024; Wang et al. 2024; Yao et al. 2022; Shinn et al. 2023; Madaan et al. 2023 |
| 07 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/05_Training_Finetuning_Agents_And_Small_Language_Models\|07 — Training, fine-tuning agents, and small language models]] | Ch. 12 Training and Fine-tuning LLM Agents + Ch. 13 The SLM | Paper-backed mastery module (book Ch. 12–13 unavailable in Early Release) | Synthetic trajectory SFT and rejection sampling, multi-turn tool-use RLVR/GRPO, LoRA/QLoRA/DoRA, Phi-3/Qwen3 distillation, RouteLLM cascades, edge deployment constraints | Hu et al. 2021; Dettmers et al. 2023; Liu et al. 2024; Shao et al. 2024; DeepSeek-AI et al. 2025; Lightman et al. 2023; Abdin et al. 2024; Yang et al. 2025; Ong et al. 2024 |

## Canonical atomic concepts

Long-lived definitions live in the vault's atomic concept notes. Read the linked note before deep-diving a chapter that depends on it; never duplicate them inside this course.

| Atomic concept | Canonical note | Used by |
| --- | --- | --- |
| Agent memory and repository maps | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent memory and repo maps]] | Ch. 01, Ch. 04 |
| Context engineering and prompt caching | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt caching and context engineering]] | Ch. 01, Ch. 03 |
| RAG architecture and lifecycle | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle\|RAG architecture and lifecycle]] | Ch. 01 |
| Embeddings and vector search | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search\|Embeddings and vector search]] | Ch. 01 |
| Hybrid retrieval, BM25, RRF, reranking | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid retrieval, BM25, RRF, and reranking]] | Ch. 01 |
| Agent loops, planning, and ACI | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent loops, planning, and ACI]] | Ch. 02, Ch. 03 |
| MCP protocol and OAuth 2.1 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP protocol and OAuth 2.1]] | Ch. 02 |
| A2A, skills, and tool ecosystems | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, skills, and tool ecosystems]] | Ch. 02, Ch. 03 |
| Multi-agent systems and autonomy | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-agent systems and autonomy]] | Ch. 03 |
| Agentic SDLC and verification | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification\|Agentic SDLC and verification]] | Ch. 03, Ch. 04 |
| Guardrails, OWASP, and human-in-the-loop | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL\|Guardrails, OWASP, and human-in-the-loop]] | Ch. 03, Ch. 04 |
| Generative models, multimodal, and diffusion | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative models, multimodal, and diffusion]] | Ch. 04, Ch. 05 |
| Multimodal vision, audio, and world models | [[AI/02_Atomic_Concepts/01_Foundations/Multimodal_Vision_Audio_And_World_Models\|Multimodal vision, audio, and world models]] | Ch. 05, Ch. 07 |
| Transformers, attention, and KV cache | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, attention, and KV cache]] | Ch. 04 |
| RL and post-training | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and post-training]] | Ch. 04 |
| Fine-tuning, datasets, and GPU memory | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-tuning, datasets, and GPU memory]] | Ch. 04 |
| Agent benchmarks and archetypes | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent benchmarks and archetypes]] | Ch. 03, Ch. 04 |
| Pass^k and evaluation statistics | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|Pass^k and evaluation statistics]] | Ch. 03 |

## How this course connects to the rest of Learning/AI

- **Prerequisites (book Ch. 1–3):** the transformer and token mechanics come from [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] and [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]; reasoning-model test-time computation is developed in [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/02_Self_Refinement_And_Log_Probability_Scoring|Self-refinement and log-probability scoring]] and the [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]] atomic concept.
- **Retrieval and memory depth:** Chapter 01 pairs with the [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] course and the atomic notes on [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG architecture]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|hybrid retrieval]].
- **Protocols and engineering practice:** Chapter 02 pairs with the [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the SDLC]] course, especially [[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|MCP]] and the canonical [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP protocol and OAuth 2.1]] note.
- **Evaluation and production reliability:** Chapters 03–04 connect to [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]], [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering with Chip Huyen]], and the atomic notes on [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|guardrails and HITL]] and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|agent benchmarks]].
- **Runtime performance (bonus stage):** once the agent design is correct, move to [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering (Bonus Stage 7)]] for hardware, serving, and latency optimization.

**Next step:** Open [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]] and complete its setup checklist before starting Chapter 01.

## References

[1] **Maarten Grootendorst, Jay Alammar (2025/2026 Early Release).** *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8 — Chapters 4–5 of the Early Release PDF (Revision 2025-10-15) and the annotated thirteen-chapter table of contents blueprint.