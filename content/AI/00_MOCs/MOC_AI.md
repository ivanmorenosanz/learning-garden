---
type: moc
domain: AI
level: fundamentals
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
  - "Anthropic, Building Effective Agents"
  - "Anthropic, Contextual Retrieval"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Model Context Protocol official documentation"
  - "Cloudflare, Code Mode"
  - "AI Engineering from Scratch (20-phase track)"
  - "Agent Evaluation Mastery Course"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch]]"
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation Mastery]]"
  - "[[AI/99_Meta/CHANGELOG|CHANGELOG]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - ai-engineering
  - moc
  - learning
created: 2026-12-22
updated: 2026-12-22
---

# AI Engineering — Master Map of Content (MOC)

> Up: [[index|Learning Hub]] · Change log: [[AI/99_Meta/CHANGELOG|CHANGELOG]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]]

**In one sentence:** This map is the single entry point for the AI Engineering knowledge base, routing you through five architectural layers, six sequential courses, 38 canonical atomic concepts, and the labs that turn theory into working systems.

**If you remember only one thing:** A raw Large Language Model (LLM) is a stateless text predictor with frozen training knowledge; reliability comes from the engineering layers wrapped around it, not from the model alone.

## The 60-second mental model

A production AI system is assembled from five layers. The model sits in the center, while orchestration, retrieval, tool execution, and platform services supply identity, knowledge, actions, and operational control.

```mermaid
flowchart TB
    U["User Request + Identity / ACLs"] --> ORCH

    subgraph Layer3["3. Orchestration Layer (Workflows and Agents)"]
        ORCH["Host Application / Agent Loop<br/>Routing · Planning · Guardrails · Memory · Evals"]
    end

    subgraph Layer5["5. Platform Layer (API, Auth, Cache/Router, Observability)"]
        PLAT["Model API · System Prompt · OAuth/RBAC<br/>Caching · Model Routing · Traces and Evals"]
    end

    subgraph Layer1["1. Foundation Model Layer"]
        LLM["LLM (Stateless Generator)<br/>System Prompt + Context Window + Structured Output"]
    end

    subgraph Layer2["2. Knowledge Layer (RAG and Embeddings)"]
        RAG["Hybrid Search Index (Dense Vectors + BM25)<br/>Chunked Docs · Contextual Headers · Cross-Encoder Reranker"]
    end

    subgraph Layer4["4. Tool and Action Layer (MCP and Code Mode)"]
        PAT{"Tool-Use Pattern"}
        DIR["Direct Tool Calls<br/>(JSON arguments)"]
        CM["Code Mode<br/>(Sandboxed script)"]
        MCP["MCP Client <-> MCP Server<br/>(JSON-RPC 2.0 over stdio / Streamable HTTP)"]
        SYS[("Live APIs, Databases, Tickets, Git")]
        PAT --> DIR & CM --> MCP --> SYS
    end

    PLAT --- ORCH
    ORCH <--> LLM
    ORCH <-->|"Unstructured docs and citations"| RAG
    ORCH <-->|"Live state and actions"| PAT
```

1. **Foundation model layer:** Tokenization, embeddings, transformer attention, the KV cache, post-training, and inference behavior live here — see [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]].
2. **Knowledge layer (RAG and embeddings):** Gives the model an open book over your documents through hybrid search, reranking, and verifiable citations — see [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]].
3. **Orchestration layer (workflows and agents):** Controls how work is sequenced, choosing between deterministic workflows and bounded agent loops with memory — see [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]].
4. **Tool and action layer (MCP and Code Mode):** Connects the runtime to live systems through a standard protocol or sandboxed generated code — see [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and Sandboxes]].
5. **Platform layer (API, auth, cache, observability):** Handles authentication, authorization, caching, routing, tracing, and evaluation — see [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]] and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]].

## Which mechanism solves which problem?

Use this decision table before reaching for a technique. Each row points to the canonical single source of truth in `02_Atomic_Concepts/`.

| Problem you need to solve | Right mechanism | Wrong mechanism (common trap) |
|---|---|---|
| Make the model know internal docs, policies, and runbooks with citations | **[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle\|RAG (Hybrid Search + Reranking)]]** | Fine-tuning weights (hallucinates, cannot cite, or enforce ACLs) |
| Check live transactional data (SQL KPIs, ticket status, server health) or take an action | **[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|Tool Calling (Function Calling)]]** | Indexing live tables into a static vector store |
| Connect $N$ different AI apps to $M$ internal services without custom glue per pair | **[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|Model Context Protocol (MCP)]]** | Bespoke REST wrapper per app |
| Let an agent use an API with 500+ endpoints or loop and aggregate over 20 pages of results | **[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode over MCP]]** | Dumping 500 JSON tool schemas into the prompt |
| Change the model's output style, tone, or specialized classification format | **[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Few-shot prompting]]** → **[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-tuning]]** | RAG alone |
| Make the bot affordable and predictable under load | **[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing\|Caching + Model Routing]]** | Sending every query to the frontier model at full price |
| Prove who the user is and what they may see | **[[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps\|OAuth + RBAC + ACL filters]]** and **[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs\|RAG ACL Security]]** | Trusting the system prompt for authorization |
| Recall decisions, root causes, and prior fixes across fresh sessions | **[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Persistent Memory (SQLite FTS5 episodic memory)]]** | Re-sending stale chat history or an always-loaded memory file |
| Know which notes or files depend on an item before renaming or changing it | **[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Wikilink Graph + AST Repo-Map]]** | Blind `glob → grep → full read` sweeps across the whole vault or repo |
| Prove an agent works reliably before shipping prompt, tool, or model changes | **[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation]]** + **[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Outcome Graders]]** + **[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass^k]]** | Manual vibe checks or single-trial spot tests |
| Learn how model internals, retrieval pipelines, and agent runtimes actually work by building the small version yourself | **[[AI/01_Courses/AI_From_Scratch/INDEX\|AI Engineering from Scratch (20-phase deep-dive track)]]** | Treating framework calls as magic and guessing when a loss or tool loop breaks |
| Design, evaluate, adapt, optimize, and operate a foundation-model app end to end | **[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering\|AI Engineering Course (Chip Huyen, Ch. 1–10)]]** | Jumping to fine-tuning or multi-agent loops before evaluation, prompting, and context work |

## Recommended learning routes

Pick the profile closest to your goal, then follow the route in order. Atomic concepts are the reference layer; courses supply narrative and sequencing; labs supply execution.

| Profile | Sequence | Outcome |
|---|---|---|
| **Foundations and From-Scratch Builder** | [[AI/01_Courses/AI_From_Scratch/INDEX\|AI Engineering from Scratch]] → [[AI/01_Courses/AI_From_Scratch/00_Study_Plan\|12-day study plan]] → Foundation atoms 1–7 → [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|Flagship Projects and Capstones]] | You can implement attention, autograd, tokenization, retrieval, and agent loops from first principles with real code. |
| **Production AI Engineer** | [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering\|AI Engineering (Chip Huyen)]] → [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan\|12-day study plan]] → [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering\|AI Platform Engineering]] → [[AI/01_Courses/RAG_Mastery/RAG\|RAG Mastery]] → [[AI/01_Courses/Agents_MCP_And_SDLC/Agents\|Agents, MCP, and SDLC]] → [[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs\|Six AI Engineering Labs]] | You can design, secure, evaluate, and operate an end-to-end LLM application with cost and latency controls. |
| **Evaluation and Reliability Engineer** | [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation\|Agent Evaluation Mastery]] → [[AI/01_Courses/Agent_Evaluation/00_Study_Plan\|16-day study plan]] → Evaluation atoms 23–31 → [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Seven Agent Evaluation Labs]] → [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q\|35-Question Practice Exam]] | You can build calibrated graders, statistics, harnesses, and CI gates that prove agent reliability before release. |

## Courses (`01_Courses/`)

Six sequential courses cover the same architecture from complementary angles: conceptual engineering, from-scratch implementation, agent evaluation, platform operations, retrieval depth, and protocol/SDLC integration.

|   # | Course                          | Entry note                                                                                          | Study plan                                                                       | Scope                                                                                                                                                                                                                                                         |
| --: | ------------------------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | **AI Engineering (Chip Huyen)** | [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering\|AI_Engineering]]                      | [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan\|12-day study plan]] | Chapters 1–10: foundation models, evaluation and model selection, prompting, RAG, agents, fine-tuning, datasets, inference optimization, architecture, and user feedback.                                                                                     |
|   2 | **AI Engineering from Scratch** | [[AI/01_Courses/AI_From_Scratch/INDEX\|INDEX]]                                             | [[AI/01_Courses/AI_From_Scratch/00_Study_Plan\|12-day study plan]]      | 20-phase implementation track: math, classical ML, autograd, transformers, generative models, RL, LLMs from scratch, multimodal, tools, protocols, agents, serving, safety, and capstones.                                                                    |
|   3 | **Agent Evaluation**            | [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation\|Agent_Evaluation]]                      | [[AI/01_Courses/Agent_Evaluation/00_Study_Plan\|16-day study plan]]     | End-to-end agent evaluation methodology: error analysis, dataset design, graders, LLM-as-a-judge calibration, pass metrics and statistics, archetypes, harnesses, CI/CD, red teaming, and improvement.                                                        |
|   4 | **AI Platform Engineering**     | [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering\|AI_Platform_Engineering]] | Use the sequential chapters; no separate study plan exists                       | API and model selection, system prompt architecture, identity and OAuth, caching and routing, guardrails and safety, observability, and continual improvement.                                                                                                |
|   5 | **RAG Mastery**                 | [[AI/01_Courses/RAG_Mastery/RAG\|RAG]]                                                     | Use the sequential chapters; no separate study plan exists                       | RAG rationale, parsing and chunking, contextual retrieval, vector search, hybrid retrieval and reranking, evaluation, security, and troubleshooting.                                                                                                          |
|   6 | **Agents, MCP, and SDLC**       | [[AI/01_Courses/Agents_MCP_And_SDLC/Agents\|Agents]]                                       | Use the sequential chapters; no separate study plan exists                       | Workflows and agent loops, MCP protocol and OAuth 2.1 (see [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol\|05 — MCP Client-Server Wire Protocol]]), Code Mode, context engineering, persistent memory, and the agentic SDLC. |

## 01 — Foundations and core models

The theory stack underneath every LLM system: mathematics, classical ML, deep learning, tokenization, transformer internals, generative models, and post-training.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 1 | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] | Consolidated | Which linear algebra, probability, optimization, and SVD tools explain model behavior? |
| 2 | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] | Consolidated | How do classical models, cross-validation, and bias-variance reasoning frame evaluation? |
| 3 | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] | Consolidated | How do MLPs, backpropagation, optimizers, and a minimal training framework work? |
| 4 | [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings\|Tokenization and Embeddings]] | Consolidated | How does text become tokens and vectors, and why does BPE shape cost and behavior? |
| 5 | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] | Consolidated | How do attention variants, positional encodings, FlashAttention, and the KV cache work? |
| 6 | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] | Consolidated | How do diffusion, vision, audio, and vision-language models generate across modalities? |
| 7 | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] | Consolidated | How do RL, reward modeling, RLHF, DPO, and modern post-training shape model behavior? |

## 02 — LLM applications and RAG

Grounding models in external knowledge: architecture, chunking, vector search, hybrid retrieval, evaluation, and access-controlled retrieval.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 8 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle\|RAG Architecture and Lifecycle]] | Consolidated | What are the ingestion, retrieval, generation, and evaluation stages of a RAG pipeline? |
| 9 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval\|Chunking and Contextual Retrieval]] | Consolidated | How do you parse, chunk, and prepend context so retrieval returns usable evidence? |
| 10 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search\|Embeddings and Vector Search]] | Consolidated | How do similarity metrics, HNSW, IVF, PQ, and Matryoshka dimensions work in practice? |
| 11 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid Retrieval, BM25, RRF, and Reranking]] | Consolidated | When and how do you fuse lexical and dense retrieval and rerank the candidates? |
| 12 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] | Consolidated | How do you measure context quality, faithfulness, answer relevance, and retrieval ranking? |
| 13 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs\|RAG Security and ACLs]] | Consolidated | How do you defend against indirect prompt injection and enforce document-level ACLs? |

## 03 — Prompting, agents, and protocols

Designing the control plane: prompt defense, caching and context budgets, agent loops, memory, MCP, tool ecosystems, sandboxes, multi-agent systems, and the agentic SDLC.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 14 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] | Consolidated | How do instruction hierarchies, prompt templates, and injection defenses hold under attack? |
| 15 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] | Consolidated | How do prefix caching, compaction, and context budgets control token cost and attention quality? |
| 16 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] | Consolidated | When should work use deterministic workflows versus ReAct-style agent loops? |
| 17 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] | Consolidated | How do episodic memory, FTS5, AST repo-maps, and graph indexes give agents durable context? |
| 18 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] | Consolidated | How do MCP hosts, clients, servers, transports, and OAuth 2.1 authorization interact? |
| 19 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, Skills, and Tool Ecosystems]] | Consolidated | How do tool calling, agent-to-agent protocols, skills, and reverse engineering fit together? |
| 20 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] | Consolidated | Why does generated code in an isolated sandbox beat large JSON tool catalogs? |
| 21 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] | Consolidated | What reliability, consensus, permission, and failure-mode limits apply to autonomous multi-agent systems? |
| 22 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification\|Agentic SDLC and Verification]] | Consolidated | How do coding agents change the software lifecycle, verification, and rollout constraints? |

## 04 — Evaluation, observability, and alignment

Proving reliability: error analysis, graders, judge calibration, statistics, benchmarks, harnesses, CI gates, observability, red teaming, and optimization cascades.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 23 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] | Consolidated | How do you run the analyze-measure-improve lifecycle and open/axial error coding? |
| 24 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] | Consolidated | How do you grade outcomes with binary checks, fail-to-pass tests, and reward-hacking defenses? |
| 25 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] | Consolidated | How do you design, split, calibrate, and de-bias LLM judges against human labels? |
| 26 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] | Consolidated | How do pass@k, pass^k, Wilson intervals, McNemar tests, and bootstrap comparisons differ? |
| 27 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] | Consolidated | Which benchmarks fit coding, tool-use, conversational, research, and computer-use agents? |
| 28 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese\|Eval Harnesses, CI/CD, and Swiss Cheese]] | Consolidated | How do you build isolated harnesses, CI gates, and layered safety checks that do not saturate? |
| 29 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement\|Observability, OTel, and Continual Improvement]] | Consolidated | How do traces, OTel GenAI attributes, metrics, and online evals close the improvement loop? |
| 30 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals\|Red Teaming and Security Evals]] | Consolidated | How do adaptive red teams, canaries, ASR, and over-refusal rate measure real security? |
| 31 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing\|Agent Optimization, Cascades, and Routing]] | Consolidated | When do model cascades, routing, fine-tuning, and prompt pruning pay off? |

## 05 — Production infrastructure and governance

Running it safely and economically: fine-tuning and GPU memory, inference serving, caching, guardrails, identity, alignment and governance, and progressive architecture.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 32 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] | Consolidated | How do GPU memory conventions, LoRA/QLoRA, and dataset engineering determine fine-tuning feasibility? |
| 33 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] | Consolidated | How do TTFT, TPOT, continuous batching, PagedAttention, and speculative decoding optimize serving? |
| 34 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing\|Caching and Model Routing]] | Consolidated | How do exact, semantic, prompt, and tool caches combine with model routing and fallbacks? |
| 35 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL\|Guardrails, OWASP, and HITL]] | Consolidated | Which input, retrieval, output, and action barriers stop OWASP LLM Top 10 threats? |
| 36 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps\|Identity, Roles, and OAuth for AI Apps]] | Consolidated | How do Authorization Code + PKCE, JWT validation, RBAC/ABAC, and OBO protect AI apps? |
| 37 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance\|AI Alignment, Safety, and Governance]] | Consolidated | How do alignment, AI control, red teaming, regulation, and governance frameworks fit together? |
| 38 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback\|Progressive AI Architecture and User Feedback]] | Consolidated | How do you stage a production architecture and extract explicit and implicit user feedback? |

## Labs, cheat sheets, exams, and troubleshooting (`03_Labs_And_Practice/`)

Hands-on practice and quick reference material. Complete the associated course first, then work the labs and exams closed-book.

| Type | Note | Use with |
|---|---|---|
| Labs | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Agent Evaluation — 7 Hands-On Labs]] | Agent Evaluation course (error analysis, harness, judge calibration, pass^k, CI red team, transition heatmaps, cascades) |
| Labs | [[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs\|AI Engineering — 6 Hands-On Labs]] | AI Engineering (Chip Huyen) course and cheat sheet |
| Labs | [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|AI From Scratch — Flagship Projects and Capstones]] | AI Engineering from Scratch Phases 18–20 |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet\|RAG Cheat Sheet]] | RAG Mastery and retrieval atoms |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet\|Agent Evaluation Cheat Sheet]] | Agent Evaluation course and statistics atoms |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet\|AI Engineering Cheat Sheet]] | AI Engineering (Chip Huyen) decision matrices and defaults |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference\|AI From Scratch Reference]] | Formula cards, benchmark tables, and phase-to-chapter map |
| Practice exam | [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q\|Agent Evaluation — 35-Question Exam]] | Agent Evaluation mastery check with hidden solutions |
| Practice exam | [[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q\|AI Engineering — 30-Question Exam]] | AI Engineering (Chip Huyen) mastery check with hidden solutions |
| Practice exam | [[AI/03_Labs_And_Practice/Practice_Exams/AI_From_Scratch_Chapter_Exams_Index\|AI From Scratch — Chapter Exams Index]] | Embedded chapter exams across the AI From Scratch track and capstone readiness check |
| Runbook | [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook\|AI Triage Runbook]] | Production symptom → root cause → fix lookup across RAG, serving, and agents |

## Cross-domain connections

The same engineering patterns appear across infrastructure domains. These verified links stay entirely inside `Learning/` and connect AI concepts to their siblings.

| Domain | Verified note | AI concept connected |
|---|---|---|
| **Nutanix / NAIA** | [[Nutanix/NAIA/NAIA\|NAIA — Hub]] | Enterprise AI platform overview and cross-domain entry |
| **Nutanix / NAIA** | [[Nutanix/NAIA/01_Introduction_and_Installation\|01 — Introduction and Installation]] | Self-hosted model serving and infrastructure substrate |
| **Nutanix / NAIA** | [[Nutanix/NAIA/02_Users_Models_Endpoints\|02 — Users, Models, and Endpoints]] | Model routing, gateway, API keys, and tenant identity |
| **Nutanix / NMCAA** | [[Nutanix/NMCAA/NMCAA\|NMCAA — Hub]] | Automation, runbooks, and self-service catalogs |
| **Nutanix / AAPM** | [[Nutanix/AAPM/06_Flow_Network_Security\|06 — Flow Network Security]] | Microsegmentation and zero-trust as an analog for tenant-scoped retrieval and cache ACLs |
| **Nutanix / AAPM** | [[Nutanix/AAPM/07_VM_Performance\|07 — VM Performance]] | Workload contention and evaluation latency/cost methodology |
| **Nutanix / ECA** | [[Nutanix/ECA/07_Security\|07 — Security]] | Defense in depth and layered controls matching AI guardrail layers |
| **Networking / HTTP** | [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity\|01 — HTTP Downloads, Ranges, and Integrity]] | Range requests, checksums, and payload integrity for data pipelines and cached chunks |
| **Citrix / PVS** | [[Citrix/PVS/02_vDisk_Modes_WriteCache_Versioning\|02 — vDisk Modes, Write Cache, and Versioning]] | Cache persistence, write-back versus write-through trade-offs, and versioned artifacts |
| **Citrix / CitrixCloud** | [[Citrix/CitrixCloud/03_Adaptive_Transport_EDT\|03 — Adaptive Transport (EDT)]] | Transport latency and QoS trade-offs parallel to TTFT and TPOT |
| **DevOps / GitHub Actions** | [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines\|01 — Workflows, Runners, and Reusable Pipelines]] | Evaluation CI gates and regression suites as workflow jobs |
| **DevOps / GitHub Actions** | [[DevOps/GitHub_Actions/02_Azure_OIDC_Workload_Identity_Federation\|02 — Azure OIDC Workload Identity Federation]] | Secretless workload identity and OAuth token exchange |
| **DevOps / Terraform** | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform\|AKS with Terraform]] | Kubernetes substrate for self-hosted inference engines |
| **DevOps / Terraform** | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps\|03 — Policy as Code, Compliance, and FinOps]] | Policy-as-code for token and API spend governance |
| **DevOps / Terraform** | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows\|04 — CI/CD, GitOps, and Team Workflows]] | Versioned rollout discipline for prompts, models, and evaluation suites |
| **DevOps / Terraform** | [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift\|04 — State Surgery, Refactoring, Import, and Drift]] | Prompt, model, and data drift detection analogies |
| **Monitoring / Splunk** | [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs\|01 — Universal Forwarder, Inputs, and Outputs]] | Telemetry ingestion pipeline compared with OpenTelemetry collection |
| **Monitoring / Splunk** | [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials\|02 — Architecture, Indexing, and SPL Essentials]] | Log and trace indexing compared with evaluation log mining |
| **Microsoft / Azure AZ-104** | [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/01_Microsoft_Entra_ID\|01 — Microsoft Entra ID]] | Identity provider primitives behind OAuth and on-behalf-of flows |
| **Microsoft / Azure AZ-104** | [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/02_RBAC\|02 — RBAC]] | Role-based access mapped to tenant and row-level retrieval filtering |
| **Microsoft / Azure AZ-104** | [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage\|02 — Blob Storage]] | Corpus and dataset storage for RAG indexes and training data |
| **Microsoft / Azure AZ-104** | [[Microsoft/Azure/AZ-104/03_Storage/03_Storage_Security\|03 — Storage Security]] | Encryption and access controls for datasets, indexes, and traces |
| **Microsoft / Azure AZ-104** | [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor\|01 — Azure Monitor]] | Metrics, dashboards, and alerts for AI services |
| **Microsoft / Azure AZ-104** | [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/02_Log_Analytics_And_KQL\|02 — Log Analytics and KQL]] | Query-based trace and evaluation analysis |
| **Microsoft / AD** | [[Microsoft/AD/08_LDAP_Global_Catalog_And_Scheduled_Task_Auth\|08 — LDAP, Global Catalog, and Scheduled Task Auth]] | Enterprise directory lookup as a concrete tool-call and identity example |
| **Self-Hosting** | [[Self-Hosting/03_Docker_Containers_and_Networking\|03 — Docker, Containers, and Networking]] | Container and network substrate for local inference stacks |
| **Self-Hosting** | [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync\|05 — Data Durability, Backups, and CouchDB Sync]] | Durability and synchronization discipline for datasets and vector indexes |
| **Self-Hosting** | [[Self-Hosting/06_Observability_Monitoring_and_Alerting\|06 — Observability, Monitoring, and Alerting]] | Implementation-level metrics, logs, and alerting for AI services |
| **Core Knowledge** | [[Core Knowledge/High Availability/01_HA_Fundamentals\|01 — High Availability Fundamentals]] | Routing fallbacks, failover, and availability framing for model redundancy |
