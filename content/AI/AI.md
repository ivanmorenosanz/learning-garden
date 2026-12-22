---
tags: [ai, llm, rag, agents, mcp, platform, evals, learning]
created: 2026-10-24
updated: 2026-12-22
source:
  - https://www.anthropic.com/research/building-effective-agents
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
  - https://www.anthropic.com/research/contextual-retrieval
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide
  - https://modelcontextprotocol.io/docs/getting-started/intro
  - https://blog.cloudflare.com/code-mode/
  - https://grok.com/news/reinvent-the-sdlc-around-superintelligence
  - https://github.com/rohitg00/ai-engineering-from-scratch
---

# Artificial Intelligence (AI Engineering)

> Up: [[index|Learning Hub]]

**A structured learning hub for how modern LLM systems are architected: calling the model and designing prompts (Platform), grounding answers in external documentation (RAG & Embeddings), orchestrating multi-step work (Workflows & Agents), and connecting to live tools and systems (MCP & Code Mode).**

---

## The 60-Second Mental Model

A raw Large Language Model (LLM) is a **stateless text predictor** whose built-in knowledge is frozen at its training cutoff. Turning a raw LLM into a reliable, production system requires wrapping it in five engineering layers:

```mermaid
flowchart TB
    U["User Request + Identity / ACLs"] --> ORCH

    subgraph Layer3["3. Orchestration Layer (Workflows & Agents)"]
        ORCH["Host Application / Agent Loop<br/>Routing · Planning · Guardrails · Memory · Evals"]
    end

    subgraph Layer5["5. Platform Layer (API · Auth · Cache/Router · Observability)"]
        PLAT["Model API · System Prompt · OAuth/RBAC<br/>Caching · Model Routing · Traces & Evals"]
    end

    subgraph Layer1["1. Foundation Model Layer"]
        LLM["LLM (Stateless Generator)<br/>System Prompt + Context Window + Structured Output"]
    end

    subgraph Layer2["2. Knowledge Layer (RAG & Embeddings)"]
        RAG["Hybrid Search Index (Dense Vectors + BM25)<br/>Chunked Docs · Contextual Headers · Cross-Encoder Reranker"]
    end

    subgraph Layer4["4. Tool & Action Layer (MCP & Code Mode)"]
        PAT{"Tool-Use Pattern"}
        DIR["Direct Tool Calls<br/>(JSON arguments)"]
        CM["Code Mode<br/>(Sandboxed script)"]
        MCP["MCP Client <-> MCP Server<br/>(JSON-RPC 2.0 over stdio / Streamable HTTP)"]
        SYS[("Live APIs, Databases, Tickets, Git")]
        PAT --> DIR & CM --> MCP --> SYS
    end

    PLAT --- ORCH
    ORCH <--> LLM
    ORCH <-->|"Unstructured docs & citations"| RAG
    ORCH <-->|"Live state & actions"| PAT
```

0. **Platform ([[AI/Platform/Platform|AI Platform Engineering]]):** The application layer around the model — calling the API, authoring the system prompt, authenticating users and enforcing roles, caching and routing to control cost, guardrails, and observability.
1. **Knowledge Grounding ([[AI/RAG/RAG|RAG & Embeddings]]):** Gives the model an **open book** over your documents. Instead of guessing from training weights, the runtime retrieves relevant chunks via **hybrid search** (semantic vectors + exact BM25 keywords), **reranks** them, and forces the model to answer with verifiable citations.
2. **Orchestration ([[AI/Agents/Agents|Workflows & AI Agents]]):** Controls **how work is sequenced**. Simple, predictable tasks use deterministic **workflows** (chaining, routing, parallelization); open-ended tasks use bounded **agent loops** (`gather context → act → verify → repeat`) with memory management (compaction, subagents).
3. **Tool Connection Protocol ([[AI/Agents/MCP|MCP — Model Context Protocol]]):** Gives the runtime a **standardized USB-C port** to discover and invoke live external tools, read-only resources, and prompt templates over JSON-RPC 2.0.
4. **Tool Execution Pattern ([[AI/Agents/Cloudflare Code Mode|Code Mode]]):** Changes **what the model emits** when using tools — instead of calling one JSON tool at a time and reading every intermediate payload back into context, the model writes a compact program executed in an isolated sandbox.

---

## Which Mechanism Solves Which Problem?

| Problem You Need to Solve | Right Mechanism | Wrong Mechanism (Common Trap) |
|---|---|---|
| Make the model know internal docs, policies, and runbooks with citations | **[[AI/RAG/RAG\|RAG (Hybrid Search + Reranking)]]** | Fine-tuning weights (hallucinates, cannot cite or enforce ACLs) |
| Check live transactional data (SQL KPIs, ticket status, server health) or take an action | **[[AI/Agents/MCP\|MCP Tools]]** (Function Calling) | Indexing live tables into a static vector store |
| Connect $N$ different AI apps to $M$ internal services without custom glue per pair | **[[AI/Agents/MCP\|Model Context Protocol (MCP)]]** | Bespoke REST wrapper per app |
| Let an agent use an API with 500+ endpoints or loop/aggregate over 20 pages of results | **[[AI/Agents/Cloudflare Code Mode\|Code Mode over MCP]]** | Dumping 500 JSON tool schemas into the prompt |
| Change the model's output style, tone, or specialized classification format | **Few-shot prompting** → **Fine-tuning** | RAG alone |
| Make the bot affordable and predictable under load | **[[AI/Platform/04_Caching_And_Routing\|Caching + Model Routing]]** | Sending every query to the frontier model at full price |
| Prove who the user is and what they may see | **[[AI/Platform/03_Identity_Roles_And_OAuth\|OAuth + RBAC + ACL filters]]** | Trusting the system prompt for authorization |
| Recall decisions, root causes, and prior fixes across fresh sessions | **[[AI/Agents/Persistent Memory, Graph Indexes, and Repo-Maps\|Persistent Memory (SQLite FTS5 episodic memory)]]** | Re-sending stale chat history or an always-loaded `MEMORY.md` |
| Know which notes/files depend on an item before renaming or changing it | **[[AI/Agents/Persistent Memory, Graph Indexes, and Repo-Maps\|Wikilink Graph + AST Repo-Map]]** | Blind `glob → grep → full read` sweeps across the whole vault or repo |
| Prove an agent works reliably before shipping prompt, tool, or model changes | **[[AI/Agent_Evaluation/Agent_Evaluation\|Agent Evaluation Suite (Outcome Graders + pass^k + CI Gates)]]** | Manual vibe checks or single-trial spot tests |
| Learn how model internals, retrieval pipelines, and agent runtimes actually work by building the small version yourself | **[[AI/AI_From_Scratch/INDEX\|AI Engineering from Scratch (20-phase deep-dive track)]]** | Treating framework calls as magic and guessing when a loss or tool loop breaks |
| Design, evaluate, adapt, optimize, and operate a foundation-model app end to end | **[[AI/AI_Engineering/AI_Engineering\|AI Engineering Course (Chip Huyen, Ch. 1–10)]]** | Jumping to finetuning or multi-agent loops before evaluation, prompting, and context work |

---

## Learning Paths in This Folder

### Track 0 — AI Platform Engineering (API, Prompts, Identity, Cost, Ops)

Start at **[[AI/Platform/Platform|AI Platform Engineering]]** — the 8-step chatbot checklist:

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[AI/Platform/01_LLM_API_And_Model_Selection\|01 — LLM API & model selection]] | 20 min | Call Chat Completions / Messages, control sampling and structured output, stream responses, retry on 429/5xx, and choose model tiers |
| 2 | [[AI/Platform/02_System_Prompt_Architecture\|02 — System prompt architecture]] | 20 min | Structure a production prompt, harden it against injection, version it, and keep it cache-friendly |
| 3 | [[AI/Platform/03_Identity_Roles_And_OAuth\|03 — Identity, roles & OAuth]] | 25 min | Implement Authorization Code + PKCE, validate JWTs, design RBAC/ABAC scopes, and use OBO/CC without token passthrough |
| 4 | [[AI/Platform/04_Caching_And_Routing\|04 — Caching & routing]] | 25 min | Layer prompt/exact/semantic/tool caches, design safe cache keys, and route by intent/complexity with fallbacks |
| 5 | [[AI/Platform/05_Guardrails_And_Safety\|05 — Guardrails & safety]] | 15 min | Map OWASP LLM Top 10 to concrete input/retrieval/output/action controls |
| 6 | [[AI/Platform/06_Observability_And_Continual_Improvement\|06 — Observability & continual improvement]] | 20 min | Instrument traces/metrics, run offline + online evals, and close the feedback loop |

### Track 1 — RAG & Embeddings (Grounding LLMs in Documentation)

Start at **[[AI/RAG/RAG|RAG & Embeddings Index]]**:

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[AI/RAG/01_What_RAG_Is_And_Why_It_Exists\|01 — What RAG is and why it exists]] | 15 min | Explain parametric vs. non-parametric memory, BPE tokenization, "Lost in the Middle", Prompt Caching, and RAG vs. Fine-Tuning vs. Long Context |
| 2 | [[AI/RAG/02_Document_Parsing_Chunking_And_Contextual_Retrieval\|02 — Document parsing, chunking & Contextual Retrieval]] | 25 min | Parse PDFs/wikis/tables cleanly, pick the right chunking strategy (header-aware, parent-child, late chunking), and implement Anthropic's Contextual Retrieval |
| 3 | [[AI/RAG/03_Vector_Embeddings_And_Similarity_Search\|03 — Vector embeddings and similarity search]] | 25 min | Calculate Cosine Similarity, Dot Product, and L2 normalization by hand; use Matryoshka dimensions; compare Dense vs. Sparse vs. ColBERT; tune HNSW & quantization |
| 4 | [[AI/RAG/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking\|04 — Hybrid retrieval, query rewriting & reranking]] | 25 min | Combine BM25 + Dense vectors with Reciprocal Rank Fusion (RRF), add a Cross-Encoder reranker, rewrite/decompose queries, and understand CRAG, Self-RAG & GraphRAG |
| 5 | [[AI/RAG/05_RAG_Evaluation_And_Security\|05 — RAG evaluation and security]] | 20 min | Measure Context Recall, Context Precision, Faithfulness, and MRR/NDCG; defend against Indirect Prompt Injection (OWASP LLM01) and enforce ACL Security Trimming (LLM08) |
| 6 | [[AI/RAG/06_Cheat_Sheet_And_Troubleshooting\|06 — RAG cheat sheet and troubleshooting]] | 5 min | Look up production hyperparameter defaults, key formulas, and a Symptom → Root Cause → Fix triage table |

### Track 2 — AI Agents, MCP & Code Mode (Reasoning, Tools & Live Systems)

Start at **[[AI/Agents/Agents|AI Agents Index]]**:

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[AI/Agents/Agents\|AI Agents & Workflows]] | 25 min | Distinguish deterministic workflows (chaining, routing, parallel, orchestrator-workers, evaluator-optimizer) from autonomous ReAct agents; design tool schemas (ACI) and agent memory (compaction, resets, subagents) |
| 2 | [[AI/Agents/MCP\|MCP — Model Context Protocol]] | 30 min | Trace Host/Client/Server JSON-RPC 2.0 flows, `stdio` vs. Streamable HTTP, Tools/Resources/Prompts, OAuth 2.1 security, `mcp.json` configuration, `FastMCP` server code, and MCP Inspector debugging |
| 3 | [[AI/Agents/Cloudflare Code Mode\|Cloudflare Code Mode]] | 25 min | Explain why large tool catalogs blow up context windows, how Dynamic Worker sandboxes run generated TypeScript against typed connectors, and how durable approvals/replay work |
| 4 | [[AI/Agents/Code Mode vs MCP\|Code Mode vs MCP]] | 15 min | Compare protocol vs. execution pattern side-by-side and decide when to use Direct MCP vs. Client-Side/Server-Side Code Mode |
| 5 | [[AI/Agents/Agentic SDLC\|Agentic SDLC]] | 20 min | Redesign an SDLC around coding agents: codebase as memory, verification CLIs & evidence artifacts, formal verification (TLA+/Kani/Lean), the Inverted Pyramid of Constraints, rule ablation, rollout phases, use cases, and cost/ROI math |
| 6 | [[AI/Agents/Context Engineering and Token Economics\|Context Engineering and Token Economics]] | 25 min | Explain KV-cache quadratic token growth, context rot, MCP schema tax, and choose the right retrieval mechanism |
| 7 | [[AI/Agents/Persistent Memory, Graph Indexes, and Repo-Maps\|Persistent Memory, Graph Indexes, and Repo-Maps]] | 25 min | Design a four-layer agent context stack combining hybrid search, SQLite FTS5 memory, AST repo-maps, and wikilink graphs |

### Track 3 — AI Agent Evaluation (Graders, Statistics, Harnesses, Review & Improvement)

Start at **[[AI/Agent_Evaluation/Agent_Evaluation|AI Agent Evaluation Mastery Course]]** (or open the **[[AI/Agent_Evaluation/00_Study_Plan|16-day study plan]]**):

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 0 | [[AI/Agent_Evaluation/00_Study_Plan\|00 — Study plan (16 daily skills)]] | 10 min | Follow a 16-day skill ladder with cold drills, solo pass checks, AI tutor prompts, and a D+1/D+3/D+7/D+16 review tracker |
| 1 | [[AI/Agent_Evaluation/01_Foundations/01_Why_Agent_Evals_Are_Different\|01 — Why agent evaluations are different]] | 30 min | Diagnose the Three Gulfs, run the Analyze–Measure–Improve lifecycle, compare absolute vs. comparative setups, and separate capability vs. regression suites |
| 2 | [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design\|02 — Error analysis and dataset design]] | 30 min | Generate synthetic Dimensions/Tuples datasets, run open/axial coding with the first-failure rule, build unambiguous specs with reference solutions, and balance datasets |
| 3 | [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment\|03 — Collaborative evaluation and alignment]] | 25 min | Decide Benevolent Dictator vs. team annotation, compute Cohen's κ / Fleiss' κ / Krippendorff's α, run 5-min alignment sessions, and defeat temporal drift and synthetic-annotator collusion |
| 4 | [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders\|04 — Deterministic and outcome graders]] | 30 min | Prefer binary pass/fail over Likert scales, grade environment outcomes (not rigid paths), combine fail-to-pass/pass-to-pass tests with partial credit, and prevent reward hacking |
| 5 | [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration\|05 — LLM-as-a-judge and human calibration]] | 35 min | Enforce 10–20/40–45/40–45 Train/Dev/Test judge splits, validate with TPR/TNR over κ, control judge biases, and compute Rogan-Gladen + bootstrap confidence intervals |
| 6 | [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics\|06 — Non-determinism, pass metrics, and statistics]] | 30 min | Compute unbiased `pass@k` vs. `pass^k`, Wilson 95% CIs, McNemar/paired bootstrap tests, group-wise metrics, and cost per resolved task |
| 7 | [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents\|07 — Evaluating coding and tool-use agents]] | 35 min | Run 4-stage tool-call isolation, build Transition Failure Heatmaps, evaluate coding/MCP/Code Mode agents (SWE-bench, Terminal-Bench, CORE-Bench, BFCL, QueryGPT), and test images/PDFs/long docs |
| 8 | [[AI/Agent_Evaluation/03_Archetypes_And_Benchmarks/02_Conversational_Research_And_Computer_Use_Agents\|08 — Conversational, research, and computer-use agents]] | 35 min | Run 3-level multi-turn evals with $N-1$ prefix replay & perturbation brittleness (τ²-bench), build discriminative synthetic RAG & context-swapping checks, verify BrowseComp/WebArena/OSWorld, and grade multi-agent handoffs |
| 9 | [[AI/Agent_Evaluation/04_Harnesses_And_Production/01_Eval_Harness_Architecture_And_Frameworks\|09 — Evaluation harness architecture and frameworks]] | 30 min | Architect isolated parallel harnesses with OpenTelemetry GenAI traces and choose between Harbor, Inspect AI, Promptfoo, Braintrust, LangSmith, Langfuse, Phoenix, and DeepEval |
| 10 | [[AI/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation\|10 — Production CI/CD, Swiss Cheese, and saturation]] | 30 min | Separate CI (known unknowns) from CD (unknown unknowns), split guardrails from evals, prevent judge drift, prune prompts across model upgrades, and break eval saturation |
| 11 | [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals\|11 — Safety, adversarial, and red-team evaluations]] | 25 min | Test direct/indirect prompt injection, tool misuse, destructive-action gates, and canary exfiltration while balancing ASR against Over-Refusal Rate |
| 12 | [[AI/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA\|12 — Human review interfaces and trace EDA]] | 30 min | Build keyboard-first custom review UIs (EvalGen/DocWrangler), apply 50/30/20 trace sampling, confirm EDA clusters on 20 traces, and use AI coding assistants safely for trace analysis |
| 13 | [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents\|13 — Systematically improving AI agents]] | 30 min | Climb the Accuracy Optimization Ladder (prompting → architecture/DoorDash summarization → LoRA/DPO/DSPy) and cut costs with KV-caching, batching, model cascades (FrugalGPT), and routing (RouteLLM) |
| 14 | [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs\|14 — Hands-on agent evaluation labs (Labs 1–7)]] | 5–7 h | Run 7 local Python/pytest labs covering error analysis, SQLite harnesses, judge calibration, `pass^k`, CI red-team gates, Transition Failure Heatmaps, and Rogan-Gladen bootstrap + model cascades |
| 15 | [[AI/Agent_Evaluation/05_Practice_And_Reference/02_Cheat_Sheet_And_Decision_Matrix\|15 — Cheat sheet and decision matrix]] | 10 min | Reference all formulas, Three Gulfs/judge-split/tool-heatmap/cascade matrices, framework selectors, and a 16-symptom troubleshooting guide |
| 16 | [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|16 — Practice exam (35 Q) and objective map]] | 60 min | Test mastery across 35 closed-book production scenarios with hidden solutions and a full 13-chapter/7-lab objective coverage map |
| 17 | [[AI/Agent_Evaluation/05_Practice_And_Reference/04_Glossary\|17 — Agent evaluation glossary (A–Z)]] | 10 min | Look up 105 core agent-evaluation terms linked back to their defining chapters |

### Track 4 — AI Engineering from Scratch (Full 20-Phase Deep-Dive & Code Walkthrough)

Start at **[[AI/AI_From_Scratch/INDEX|AI Engineering from Scratch — master map of content]]** (or open the **[[AI/AI_From_Scratch/00_Study_Plan|12-day study plan]]**):

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 0 | [[AI/AI_From_Scratch/INDEX\|INDEX — Master map of content]] | 10 min | Navigate the 20-phase repo, seven themes, three suggested routes, and three flagship staged projects |
| 0.1 | [[AI/AI_From_Scratch/00_Study_Plan\|00 — Study plan (12 daily skills)]] | 10 min | Follow a 12-day skill ladder covering all seven themes and three flagship projects, with cold drills, solo pass checks, AI tutor prompts, and a D+1/D+3/D+7/D+16 tracker |
| 1 | [[AI/AI_From_Scratch/INDEX#Theme 1 — Foundations: setup, math, and classical ML\|Theme 1 — Foundations: setup, math, and classical ML]] | 3–5 h | Clone the repo, run the preflight, build math and autograd intuition, and evaluate classical ML models with cross-validation |
| 2 | [[AI/AI_From_Scratch/INDEX#Theme 2 — Deep learning, vision, NLP, and speech\|Theme 2 — Deep learning, vision, NLP, and speech]] | 6–10 h | Build backprop and a mini framework, then apply convolutions, CNNs, ViT, NLP tokenization, and audio pipelines |
| 3 | [[AI/AI_From_Scratch/INDEX#Theme 3 — Transformers, generative models, and reinforcement learning\|Theme 3 — Transformers, generative models, and reinforcement learning]] | 6–10 h | Implement attention, positional encoding, KV cache, generative models, and the RL stack behind RLHF and post-training |
| 4 | [[AI/AI_From_Scratch/INDEX#Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI\|Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI]] | 8–12 h | Build a mini GPT, apply SFT/RLHF/DPO and quantization, ship RAG and LoRA, and explain multimodal models and VLMs |
| 5 | [[AI/AI_From_Scratch/INDEX#Theme 5 — Tools, protocols, agent engineering, and multi-agent systems\|Theme 5 — Tools, protocols, agent engineering, and multi-agent systems]] | 10–14 h | Build MCP servers/clients and A2A flows, ship agent memory and workbenches, and reason about autonomous and multi-agent systems |
| 6 | [[AI/AI_From_Scratch/INDEX#Theme 6 — Production infrastructure, safety, and alignment\|Theme 6 — Production infrastructure, safety, and alignment]] | 6–10 h | Explain vLLM/SGLang serving, latency and cost metrics, canary rollout, red-teaming, alignment, and governance gates |
| 7 | [[AI/AI_From_Scratch/INDEX#Theme 7 — Flagship projects, capstones, and reference\|Theme 7 — Flagship projects, capstones, and reference]] | 8–12 h | Complete the Retrieval Evaluation Lab, Agent Trace Debugger, and Tool Call Firewall stage by stage with `scripts/project_test.py`, and select among capstones and reference tables |

### Track 5 — AI Engineering: Building Applications with Foundation Models (Chip Huyen Course)

Start at **[[AI/AI_Engineering/AI_Engineering|AI Engineering — master course index]]** (or open the **[[AI/AI_Engineering/00_Study_Plan|12-day study plan]]**):

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 0 | [[AI/AI_Engineering/AI_Engineering\|AI Engineering — Master course index]] | 10 min | Navigate Chapters 1–10, six themes, six hands-on labs, cheat sheet, practice exam, and glossary |
| 0.1 | [[AI/AI_Engineering/00_Study_Plan\|00 — Study plan (12 daily skills)]] | 10 min | Follow a 12-day skill ladder with cold drills, solo pass checks, AI tutor prompts, 5 role-play personas, and a D+1/D+3/D+7/D+16 tracker |
| 1 | [[AI/AI_Engineering/AI_Engineering#Theme 1 — Foundations and foundation models\|Theme 1 — Foundations and foundation models]] | 1.5–2 h | Map the three-layer AI stack, scope use cases, explain pre/post-training, tune sampling, and enforce structured outputs (Ch. 1–2) |
| 2 | [[AI/AI_Engineering/AI_Engineering#Theme 2 — Evaluation methodology and model selection\|Theme 2 — Evaluation methodology and model selection]] | 1.5–2 h | Interpret perplexity and exact/similarity metrics, de-bias AI judges, run build-vs-buy selection, and build a 3-step eval pipeline (Ch. 3–4) |
| 3 | [[AI/AI_Engineering/AI_Engineering#Theme 3 — Context construction: prompting, RAG, and agents\|Theme 3 — Context construction: prompting, RAG, and agents]] | 1.5–2 h | Version and defend prompts against injection, design hybrid/multimodal RAG, and architect agents with tools, planning, and memory (Ch. 5–6) |
| 4 | [[AI/AI_Engineering/AI_Engineering#Theme 4 — Adaptation: finetuning and dataset engineering\|Theme 4 — Adaptation: finetuning and dataset engineering]] | 2–3 h | Calculate GPU memory budgets, apply LoRA/QLoRA and model merging, and curate, synthesize, deduplicate, and distill training data (Ch. 7–8) |
| 5 | [[AI/AI_Engineering/AI_Engineering#Theme 5 — Production optimization, architecture, and user feedback\|Theme 5 — Production optimization, architecture, and user feedback]] | 2–3 h | Diagnose prefill vs. decode bottlenecks (TTFT/TPOT), optimize serving, build the 5-step progressive stack, and extract user feedback (Ch. 9–10) |
| 6 | [[AI/AI_Engineering/AI_Engineering#Theme 6 — Practice labs and reference\|Theme 6 — Practice labs and reference]] | 4–6 h | Run six local labs, apply the one-page decision matrix, pass the 30-question closed-book exam, and review the A–Z glossary |
