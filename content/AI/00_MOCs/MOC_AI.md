---
type: moc
domain: AI
level: fundamentals
status: consolidated
sources:
  - "Marc Peter Deisenroth, A. Aldo Faisal & Cheng Soon Ong, Mathematics for Machine Learning (Cambridge University Press, 2020)"
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026)"
  - "Sebastian Raschka, Build a Large Language Model (From Scratch) (Manning, 2024)"
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026)"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly Media, 2026)"
  - "Maarten Grootendorst & Jay Alammar, An Illustrated Guide to AI Agents (O'Reilly Media, 2025/2026)"
  - "Chris Fregly, AI Systems Performance Engineering (O'Reilly Media, 2025)"
  - "Aurélien Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., O'Reilly Media, 2022)"
  - "AI Engineering from Scratch (20-phase track)"
  - "Anthropic, Building Effective Agents; Contextual Retrieval; Demystifying Evals for AI Agents"
  - "Model Context Protocol official documentation; Cloudflare, Code Mode"
related:
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning (Deisenroth, Faisal & Ong)]]"
  - "[[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning (Aurélien Géron, Part I)]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning (Simon J.D. Prince)]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model From Scratch (Sebastian Raschka)]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model From Scratch (Sebastian Raschka)]]"
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Evals for AI Engineers / Agent Evaluation (Shankar & Husain)]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents (Grootendorst & Alammar)]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering (Chris Fregly)]]"
  - "[[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
  - "[[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and SDLC]]"
  - "[[AI/99_Meta/CHANGELOG|CHANGELOG]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - ai-engineering
  - moc
  - learning
created: 2026-12-22
updated: 2026-12-24
---

# AI Engineering — Master Map of Content (MOC)

> Up: [[index|Learning Hub]] · Change log: [[AI/99_Meta/CHANGELOG|CHANGELOG]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]]

> [!abstract] Abstract
> This map is the single entry point for the AI knowledge base: a seven-stage mastery curriculum (six core stages — with a Stage 1B Classical ML bridge course and Stage 3 split into 3A and 3B — plus a bonus systems-performance stage) backed by thirteen courses, 50 canonical atomic concepts, seven hands-on lab packs, six cheat sheets, and four closed-book practice exams. The core progression moves from the mathematics of linear algebra, probability, and optimization (Stage 1) and hands-on classical machine learning (Stage 1B), through deep learning and its theory (Stage 2), into building both a decoder-only LLM and a reasoning model from scratch (Stages 3A–3B), then to production AI engineering (Stage 4), agent evaluation (Stage 5), and agent architectures and protocols (Stage 6), finishing with a bonus hardware-and-serving performance stage (Stage 7). Every course and atomic concept is written in visual academic-paper format with verified primary references, worked numerics, runnable code, and hidden-solution chapter exams.

**In one sentence:** This map is the single entry point for the AI knowledge base, routing you through a seven-stage mastery curriculum (six core stages with a Stage 1B Classical ML bridge plus bonus systems performance), thirteen courses, 50 canonical atomic concepts, and the labs that turn theory into working systems.

**If you remember only one thing:** A raw Large Language Model (LLM) is a stateless text predictor with frozen training knowledge; reliability comes from the engineering layers wrapped around it, not from the model alone — and the layers only make sense after you understand the math, the training mechanics, and the measurements underneath them.

## Core 6-Stage Mastery Path + Bonus Stage 7

Follow the stages in order. Stages 1–6 are the core path from mathematical foundations to reliable AI agents; Stage 7 is the bonus systems-performance track for hardware, kernels, and serving at scale. Each stage is a full book-based course with its own study plan, chapter exams, and canonical atomic concepts.

| Stage | Course | Entry note | Study plan | Focus |
|---|---|---|---|---|
| **Stage 1 — Math** | Mathematics for Machine Learning (Deisenroth, Faisal & Ong) | [[AI/01_Courses/Math_For_ML/Math_For_ML\|Mathematics for Machine Learning (Deisenroth, Faisal & Ong)]] | [[AI/01_Courses/Math_For_ML/00_Study_Plan\|12-day study plan]] | Linear algebra, analytic geometry, matrix decompositions (SVD/Cholesky), vector calculus and backpropagation, probability and change of variables, continuous optimization (Lagrange/KKT/convexity), linear regression, PCA, density estimation with GMMs and EM, SVMs and kernel methods, and Bayesian linear regression with marginal likelihood. |
| **Stage 1B — Classical ML Bridge** | Hands-On Classical Machine Learning (Aurélien Géron, Part I) | [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On\|Hands-On Classical Machine Learning (Aurélien Géron, Part I)]] | [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan\|8-day study plan]] | End-to-end ML pipelines and leakage-free feature engineering, classification metrics under imbalance (PR/ROC), Platt and isotonic calibration, regularized linear and logistic models, CART trees, random forests, gradient boosting/XGBoost/LightGBM, SHAP, manifold learning (PCA/kernel PCA/t-SNE/UMAP), and clustering (K-Means/DBSCAN/GMMs). |
| **Stage 2 — Deep Learning** | Understanding Deep Learning (Simon J.D. Prince) | [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning\|Understanding Deep Learning (Simon J.D. Prince)]] | [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan\|16-day study plan]] | Shallow and deep networks, losses and MLE, SGD/momentum/Adam, backpropagation and initialization, performance and double descent, CNNs and ResNets, BatchNorm and modern normalization, transformers, GNNs, GANs and normalizing flows, VAEs/ELBO, diffusion/score matching, deep RL with DQN/policy gradients/PPO, why deep learning works, loss landscapes, and AI ethics. |
| **Stage 3A — Inside LLMs (1)** | Build a Large Language Model From Scratch (Sebastian Raschka) | [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch\|Build a Large Language Model From Scratch (Sebastian Raschka)]] | [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan\|10-day study plan]] | Byte-pair encoding and sliding-window datasets, embeddings, causal self-attention and multi-head attention, the complete GPT decoder block, pretraining and decoding, classification/instruction fine-tuning, instruction templates and judge evaluation, LoRA/QLoRA/DoRA from scratch, and modern LLM architecture evolution (Llama 3, Qwen3, DeepSeek). |
| **Stage 3B — Inside LLMs (2)** | Build a Reasoning Model From Scratch (Sebastian Raschka) | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch\|Build a Reasoning Model From Scratch (Sebastian Raschka)]] | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan\|11-day study plan]] | Reasoning models and text generation, Qwen3 architecture with KV cache and `torch.compile`, deterministic math verifiers, chain-of-thought sampling and self-consistency, self-refinement and log-probability scoring, RLVR with GRPO, clipping/KL/format rewards, reasoning distillation with batched inference, and frontier reasoning with DAPO, Dr. GRPO, budget forcing, and search. |
| **Stage 4 — AI Systems** | AI Engineering (Chip Huyen) | [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering\|AI Engineering (Chip Huyen)]] | [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan\|12-day study plan]] | Foundation models and sampling, evaluation and model selection, prompting and defense, RAG/agents/memory, fine-tuning memory math and PEFT/QLoRA, dataset engineering and synthesis, inference optimization, progressive architecture, and user feedback. |
| **Stage 5 — Evals** | Evals for AI Engineers / Agent Evaluation (Shankar & Husain) | [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation\|Evals for AI Engineers / Agent Evaluation (Shankar & Husain)]] | [[AI/01_Courses/Agent_Evaluation/00_Study_Plan\|16-day study plan]] | Three Gulfs and error analysis, dataset design, collaborative alignment, deterministic and outcome graders, LLM-as-a-judge calibration (TPR/TNR, Cohen's κ, Rogan–Gladen), `pass@k`/`pass^k`/Wilson statistics, benchmarks and archetypes, eval harnesses, CI/CD Swiss Cheese, red teaming, human-review interfaces, and optimization cascades. |
| **Stage 6 — AI Agents** | An Illustrated Guide to AI Agents (Grootendorst & Alammar) | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents\|An Illustrated Guide to AI Agents (Grootendorst & Alammar)]] | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan\|9-day study plan]] | CoALA memory architectures and context engineering, tool usage and tool learning, MCP and tool protocols, planning/reflection, evaluation touchpoints, single- and multi-agent architectures, multimodal understanding and generation agents, the coding LLM agent and sandboxed execution, training and fine-tuning agents, and small language models. |
| **Stage 7 (Bonus — Hardware & Serving)** | AI Systems Performance Engineering (Chris Fregly) | [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering\|AI Systems Performance Engineering (Chris Fregly)]] | [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan\|10-day study plan]] | AI superchips, OS/Kubernetes scheduling and goodput, distributed networking (NCCL/RDMA) and storage I/O, GPU architecture, CUDA, Roofline and memory patterns, kernel fusion/Triton/PyTorch compiler, intra-kernel pipelining and warp specialization/CUDA Graphs, 3D/5D parallelism and FSDP, disaggregated prefill–decode, KV cache, dynamic inference and MoE routing, AI kernels, and production serving checklist. |

*Table 1: The core six-stage AI mastery path with the Stage 1B Classical ML bridge plus the bonus Stage 7 systems-performance track, with entry notes and study-plan day counts.*

## The 60-second mental model

```mermaid
flowchart TB
    subgraph CURR["AI Mastery Curriculum — Core 6 Stages + Stage 1B Bridge + Bonus Stage 7"]
        direction TB
        S1["Stage 1 — Math<br/>Mathematics for Machine Learning (12 days)"] --> S1B["Stage 1B — Classical ML Bridge<br/>Hands-On Classical ML (Aurélien Géron, 8 days)"]
        S1B --> S2["Stage 2 — Deep Learning<br/>Understanding Deep Learning (16 days)"]
        S2 --> S3A["Stage 3A — Inside LLMs 1<br/>Build a Large Language Model From Scratch (10 days)"]
        S3A --> S3B["Stage 3B — Inside LLMs 2<br/>Build a Reasoning Model From Scratch (11 days)"]
        S3B --> S4["Stage 4 — AI Systems<br/>AI Engineering (Chip Huyen, 12 days)"]
        S4 --> S5["Stage 5 — Evals<br/>Evals for AI Engineers (16 days)"]
        S5 --> S6["Stage 6 — AI Agents<br/>An Illustrated Guide to AI Agents (9 days)"]
        S6 -.-> S7["Bonus Stage 7 — Hardware and Serving<br/>AI Systems Performance Engineering (10 days)"]
    end

    subgraph ARCH["Five-Layer Production AI Architecture"]
        direction TB
        ORCH["3. Orchestration Layer<br/>Workflows and Agents"]
        PLAT["5. Platform Layer<br/>API, Auth, Cache, Router, Observability"]
        LLM["1. Foundation Model Layer<br/>LLM, System Prompt, Context Window, Structured Output"]
        RAG["2. Knowledge Layer<br/>RAG and Embeddings, Hybrid Search, Reranking"]
        TOOLS["4. Tool and Action Layer<br/>MCP and Code Mode"]
        PLAT --- ORCH
        ORCH <--> LLM
        ORCH <--> RAG
        ORCH <--> TOOLS
    end

    S1 --> LLM
    S1B --> LLM
    S2 --> LLM
    S3A --> LLM
    S3B --> LLM
    S4 --> RAG
    S4 --> ORCH
    S5 --> PLAT
    S6 --> TOOLS
    S6 --> ORCH
    S7 --> PLAT
```

*Figure 1: The end-to-end AI Mastery Curriculum (Stages 1–6 with the Stage 1B Classical ML bridge plus Bonus Stage 7) on the left maps onto the five-layer production AI architecture on the right: Stages 1–3 build the foundation-model layer, Stage 4 supplies the knowledge and orchestration layers, Stage 5 supplies the platform evaluation and observability layer, Stage 6 supplies the tool-and-action layer, and Bonus Stage 7 optimizes the platform, hardware, and serving substrate.*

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

*Figure 2: The five production layers in detail — foundation model, knowledge/RAG, orchestration/agents, tools/MCP/Code Mode, and platform services.*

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
| Estimate whether a GPU kernel is compute- or memory-bound before tuning | **[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|Roofline + Arithmetic Intensity]]** | Blindly optimizing instruction mix on a memory-bound kernel |
| Train a model to solve math problems by reinforcement learning without a learned reward model | **[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute\|RLVR + GRPO with a deterministic verifier]]** | Training a preference reward model before checking whether answers are verifiable |
| Learn how model internals, retrieval pipelines, and agent runtimes actually work by building the small version yourself | **[[AI/01_Courses/AI_From_Scratch/INDEX\|AI Engineering from Scratch (20-phase deep-dive track)]]** | Treating framework calls as magic and guessing when a loss or tool loop breaks |
| Build a strong baseline on structured tabular data with calibrated probabilities and feature attributions | **[[AI/02_Atomic_Concepts/01_Foundations/Ensemble_Methods_Gradient_Boosting_And_Feature_Engineering\|Gradient-boosted trees (XGBoost/LightGBM) + SHAP + calibrated thresholds]]** | Reaching for a large neural network before checking a leakage-free pipeline and a tree baseline |
| Design, evaluate, adapt, optimize, and operate a foundation-model app end to end | **[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering\|AI Engineering Course (Chip Huyen, Ch. 1–10)]]** | Jumping to fine-tuning or multi-agent loops before evaluation, prompting, and context work |

## Recommended learning routes

Pick the profile closest to your goal, then follow the route in order. Atomic concepts are the reference layer; courses supply narrative and sequencing; labs supply execution.

| Profile | Sequence | Outcome |
|---|---|---|
| **Full Mastery Path (Stages 1–7)** | [[AI/01_Courses/Math_For_ML/Math_For_ML\|Stage 1 — Math]] → [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On\|Stage 1B — Classical ML]] → [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning\|Stage 2 — Deep Learning]] → [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch\|Stage 3A — Build LLM]] → [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch\|Stage 3B — Build Reasoning Model]] → [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering\|Stage 4 — AI Engineering]] → [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation\|Stage 5 — Evals]] → [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents\|Stage 6 — AI Agents]] → [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering\|Bonus Stage 7 — Systems Performance]] → [[AI/03_Labs_And_Practice/Practice_Exams/GOAT_AI_Comprehensive_Exam_40Q\|40-Question Comprehensive Exam]] | You can derive the math, build and calibrate classical ML systems, implement an LLM and reasoning model, engineer a production system, prove reliability with calibrated evals, build tool-using agents, and profile the GPU/serving stack. |
| **Foundations and From-Scratch Builder** | [[AI/01_Courses/AI_From_Scratch/INDEX\|AI Engineering from Scratch]] → [[AI/01_Courses/AI_From_Scratch/00_Study_Plan\|12-day study plan]] → Foundation atoms 1–11 → [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|Flagship Projects and Capstones]] → [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs\|Math and Deep Learning Labs]] → [[AI/03_Labs_And_Practice/LLMs_And_Reasoning/01_LLM_And_Reasoning_Model_6_Labs\|LLM and Reasoning Model Labs]] | You can implement attention, autograd, tokenization, retrieval, and agent loops from first principles with real code. |
| **Production AI Engineer** | [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering\|AI Engineering (Chip Huyen)]] → [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan\|12-day study plan]] → [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering\|AI Platform Engineering]] → [[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan\|6-day study plan]] → [[AI/01_Courses/RAG_Mastery/RAG\|RAG Mastery]] → [[AI/01_Courses/RAG_Mastery/00_Study_Plan\|6-day study plan]] → [[AI/01_Courses/Agents_MCP_And_SDLC/Agents\|Agents, MCP, and SDLC]] → [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan\|7-day study plan]] → [[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs\|Six AI Engineering Labs]] → [[AI/03_Labs_And_Practice/Agents_And_Systems_Perf/01_AI_Agents_And_Systems_Perf_5_Labs\|AI Agents and Systems Performance Labs]] | You can design, secure, evaluate, and operate an end-to-end LLM application with cost and latency controls. |
| **Evaluation and Reliability Engineer** | [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation\|Agent Evaluation Mastery]] → [[AI/01_Courses/Agent_Evaluation/00_Study_Plan\|16-day study plan]] → Evaluation atoms 27–35 → [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Seven Agent Evaluation Labs]] → [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q\|35-Question Practice Exam]] | You can build calibrated graders, statistics, harnesses, and CI gates that prove agent reliability before release. |
| **Systems and Serving Performance Engineer** | [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering\|AI Systems Performance Engineering]] → [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan\|10-day study plan]] → Production atoms 36–43 plus frontier atoms 44–50 → [[AI/03_Labs_And_Practice/Agents_And_Systems_Perf/01_AI_Agents_And_Systems_Perf_5_Labs\|AI Agents and Systems Performance Labs]] → [[AI/03_Labs_And_Practice/Classical_ML_And_Frontier/01_Classical_ML_And_Frontier_AI_6_Labs\|Classical ML and Frontier AI — 6 Labs]] | You can compute Roofline bounds, diagnose memory-bound kernels, plan parallelism, and optimize goodput under latency SLOs. |

## Courses (`01_Courses/`)

Thirteen courses cover the same architecture from complementary angles: nine book-grounded mastery courses spanning seven stages (including the Stage 1B Classical ML bridge with Géron's *Hands-On Machine Learning*, Part I, and Stages 3A and 3B for LLMs and reasoning models from scratch), plus four companion engineering tracks (from-scratch implementation, platform operations, retrieval depth, and protocol/SDLC integration). Every course has a `00_Study_Plan.md`.

### Core mastery stages (Stages 1–7)

| Stage | Course | Entry note | Study plan | Scope |
|---|---|---|---|---|
| **1** | **Mathematics for Machine Learning** (Deisenroth, Faisal & Ong) | [[AI/01_Courses/Math_For_ML/Math_For_ML\|Math_For_ML]] | [[AI/01_Courses/Math_For_ML/00_Study_Plan\|12-day study plan]] | Linear algebra and analytic geometry, matrix decompositions (eigen, SVD, Cholesky), vector calculus and backpropagation, probability and change of variables, continuous optimization, linear regression, PCA, density estimation with GMMs/EM, SVMs/kernels, and Bayesian linear regression with marginal likelihood. |
| **1B** | **Hands-On Classical Machine Learning** (Aurélien Géron, Part I) | [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On\|Classical_ML_Hands_On]] | [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan\|8-day study plan]] | Leakage-free pipelines and feature engineering, classification metrics and calibration, regularized linear/logistic models, CART trees, random forests, gradient boosting/XGBoost/LightGBM, SHAP, manifold learning (PCA/kernel PCA/t-SNE/UMAP), and clustering (K-Means/DBSCAN/GMMs). |
| **2** | **Understanding Deep Learning** (Simon J.D. Prince) | [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning\|Understanding_Deep_Learning]] | [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan\|16-day study plan]] | Shallow/deep networks, losses and MLE, SGD/momentum/Adam, backpropagation and initialization, performance and double descent, CNNs/ResNets, BatchNorm/modern normalization, transformers, GNNs, GANs/flows, VAEs, diffusion/score matching, deep RL (DQN/policy gradients/PPO), why deep learning works, loss landscapes, and AI ethics. |
| **3A** | **Build a Large Language Model From Scratch** (Sebastian Raschka) | [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch\|Build_LLM_From_Scratch]] | [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan\|10-day study plan]] | BPE tokenization, sliding-window datasets, embeddings, causal/multi-head attention, full GPT implementation, pretraining, decoding, classification/instruction fine-tuning, instruction templates and judge evaluation, LoRA/QLoRA/DoRA from scratch, and modern LLM architecture evolution (Llama 3, Qwen3, DeepSeek). |
| **3B** | **Build a Reasoning Model From Scratch** (Sebastian Raschka) | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch\|Build_Reasoning_Model_From_Scratch]] | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan\|11-day study plan]] | Reasoning models and text generation, Qwen3 architecture with KV cache and `torch.compile`, deterministic SymPy verifiers, CoT sampling and self-consistency, self-refinement and log-prob scoring, RLVR/GRPO, clipping/KL/format rewards, reasoning distillation, and frontier reasoning with DAPO, Dr. GRPO, budget forcing, and search. |
| **4** | **AI Engineering** (Chip Huyen) | [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering\|AI_Engineering]] | [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan\|12-day study plan]] | Chapters 1–10: foundation models, evaluation and model selection, prompting, RAG, agents, fine-tuning, datasets, inference optimization, architecture, and user feedback. |
| **5** | **Evals for AI Engineers / Agent Evaluation** (Shankar & Husain) | [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation\|Agent_Evaluation]] | [[AI/01_Courses/Agent_Evaluation/00_Study_Plan\|16-day study plan]] | End-to-end agent evaluation methodology: error analysis, dataset design, graders, LLM-as-a-judge calibration, pass metrics and statistics, archetypes, harnesses, CI/CD, red teaming, and improvement. |
| **6** | **An Illustrated Guide to AI Agents** (Grootendorst & Alammar) | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents\|Illustrated_Guide_To_AI_Agents]] | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan\|9-day study plan]] | CoALA memory architectures and context engineering, tool usage/learning and MCP, planning and reflection, evaluation touchpoints, single-/multi-agent architectures, multimodal understanding and generation agents, coding agents and sandboxes, training/fine-tuning agents, and SLMs. |
| **7 (Bonus)** | **AI Systems Performance Engineering** (Chris Fregly) | [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering\|AI_Systems_Performance_Engineering]] | [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan\|10-day study plan]] | AI superchips, OS/Kubernetes and goodput, NCCL/RDMA and storage I/O, GPU architecture/CUDA/Roofline, kernel fusion/Triton/compiler, intra-kernel pipelining/warp specialization/CUDA Graphs, 3D/5D parallelism and FSDP, disaggregated prefill–decode, KV cache, dynamic inference and MoE routing, and production checklist. |

*Table 2: The nine book-based mastery courses across seven stages (with Stage 1B Classical ML bridge) with entry notes, study plans, and scope.*

### Companion tracks (all with study plans)

| Course | Entry note | Study plan | Scope |
|---|---|---|---|
| **AI Engineering from Scratch** | [[AI/01_Courses/AI_From_Scratch/INDEX\|INDEX]] | [[AI/01_Courses/AI_From_Scratch/00_Study_Plan\|12-day study plan]] | 20-phase implementation track: math, classical ML, autograd, transformers, generative models, RL, LLMs from scratch, multimodal, tools, protocols, agents, serving, safety, and capstones. |
| **AI Platform Engineering** | [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering\|AI_Platform_Engineering]] | [[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan\|6-day study plan]] | API and model selection, system prompt architecture, identity and OAuth, caching and routing, guardrails and safety, observability, and continual improvement. |
| **RAG Mastery** | [[AI/01_Courses/RAG_Mastery/RAG\|RAG]] | [[AI/01_Courses/RAG_Mastery/00_Study_Plan\|6-day study plan]] | RAG rationale, parsing and chunking, contextual retrieval, vector search, hybrid retrieval and reranking, evaluation, security, and troubleshooting. |
| **Agents, MCP, and SDLC** | [[AI/01_Courses/Agents_MCP_And_SDLC/Agents\|Agents]] | [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan\|7-day study plan]] | Workflows and agent loops, MCP protocol and OAuth 2.1 (see [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol\|05 — MCP Client-Server Wire Protocol]]), Code Mode, context engineering, persistent memory, and the agentic SDLC. |

*Table 3: Four companion engineering tracks, each with its own study plan (13/13 courses have `00_Study_Plan.md`).*

## Canonical atomic concepts — 50 single sources of truth

All 50 canonical atomic concepts live under `02_Atomic_Concepts/` in five groups. Each is the single source of truth for its topic and links to the courses, labs, and cross-domain notes that use it.

### Group 01 — Foundations and core models (15 atoms)

The theory stack underneath every LLM system: mathematics, probability and information theory, classical ML and ensembles, deep learning and its theory, CNN/ResNet/normalization/GNN architectures, tokenization, transformer internals, generative models, multimodal/world models, RL/post-training, reasoning models, MoE/MLA/long-context architectures, and mechanistic interpretability.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 1 | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] | Consolidated | Which linear algebra, SVD, optimization, and Lagrange/KKT tools explain model behavior? |
| 2 | [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory\|Probability, distributions, Bayesian inference, and information theory]] | Consolidated | How do probability spaces, Bayes' rule, Gaussians, change of variables, EM, and entropy/KL underpin learning? |
| 3 | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] | Consolidated | How do classical models, cross-validation, and bias-variance reasoning frame evaluation? |
| 4 | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] | Consolidated | How do MLPs, backpropagation, optimizers, and a minimal training framework work? |
| 5 | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization\|Deep learning theory, double descent, and generalization]] | Consolidated | Why does test error fall again beyond the interpolation threshold, and how do NTK and overparameterization explain it? |
| 6 | [[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs\|CNNs, ResNets, normalization, and GNNs]] | Consolidated | How do convolution, residual highways, BatchNorm/LayerNorm/RMSNorm, and message-passing GNNs shape deep architectures? |
| 7 | [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings\|Tokenization and Embeddings]] | Consolidated | How does text become tokens and vectors, and why does BPE shape cost and behavior? |
| 8 | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] | Consolidated | How do attention variants, positional encodings, FlashAttention, and the KV cache work? |
| 9 | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] | Consolidated | How do diffusion, VAEs, GANs, flows, vision, audio, and vision-language models generate across modalities? |
| 10 | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] | Consolidated | How do RL, reward modeling, RLHF, DPO, and modern post-training shape model behavior? |
| 11 | [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute\|Reasoning models, RLVR, GRPO, and test-time compute]] | Consolidated | How do verifiable rewards, GRPO, distillation, and inference-time scaling produce reasoning models? |
| 44 | [[AI/02_Atomic_Concepts/01_Foundations/Ensemble_Methods_Gradient_Boosting_And_Feature_Engineering\|Ensemble Methods, Gradient Boosting, and Feature Engineering]] | Consolidated | How do bagging, gradient boosting, XGBoost/LightGBM, SHAP, and leakage-free feature pipelines work? |
| 45 | [[AI/02_Atomic_Concepts/01_Foundations/Mixture_Of_Experts_MLA_And_Long_Context_Architectures\|Mixture of Experts, MLA, and Long-Context Architectures]] | Consolidated | How do sparse MoE, MLA, and long-context methods scale capacity, shrink KV cache, and extend context? |
| 46 | [[AI/02_Atomic_Concepts/01_Foundations/Multimodal_Vision_Audio_And_World_Models\|Multimodal Vision, Audio, and World Models]] | Consolidated | How do vision encoders, audio models, VLMs, and world models unify modalities and embodied prediction? |
| 47 | [[AI/02_Atomic_Concepts/01_Foundations/Mechanistic_Interpretability_And_Representation_Engineering\|Mechanistic Interpretability and Representation Engineering]] | Consolidated | How do residual streams, induction heads, superposition, SAEs, and activation patching explain model internals? |

### Group 02 — LLM applications and RAG (6 atoms)

Grounding models in external knowledge: architecture, chunking, vector search, hybrid retrieval, evaluation, and access-controlled retrieval.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 12 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle\|RAG Architecture and Lifecycle]] | Consolidated | What are the ingestion, retrieval, generation, and evaluation stages of a RAG pipeline? |
| 13 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval\|Chunking and Contextual Retrieval]] | Consolidated | How do you parse, chunk, and prepend context so retrieval returns usable evidence? |
| 14 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search\|Embeddings and Vector Search]] | Consolidated | How do similarity metrics, HNSW, IVF, PQ, and Matryoshka dimensions work in practice? |
| 15 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid Retrieval, BM25, RRF, and Reranking]] | Consolidated | When and how do you fuse lexical and dense retrieval and rerank the candidates? |
| 16 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] | Consolidated | How do you measure context quality, faithfulness, answer relevance, and retrieval ranking? |
| 17 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs\|RAG Security and ACLs]] | Consolidated | How do you defend against indirect prompt injection and enforce document-level ACLs? |

### Group 03 — Prompting, agents, and protocols (9 atoms)

Designing the control plane: prompt defense, caching and context budgets, agent loops, memory, MCP, tool ecosystems, sandboxes, multi-agent systems, and the agentic SDLC.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 18 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] | Consolidated | How do instruction hierarchies, prompt templates, and injection defenses hold under attack? |
| 19 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] | Consolidated | How do prefix caching, compaction, and context budgets control token cost and attention quality? |
| 20 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] | Consolidated | When should work use deterministic workflows versus ReAct-style agent loops? |
| 21 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] | Consolidated | How do episodic memory, FTS5, AST repo-maps, and graph indexes give agents durable context? |
| 22 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] | Consolidated | How do MCP hosts, clients, servers, transports, and OAuth 2.1 authorization interact? |
| 23 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, Skills, and Tool Ecosystems]] | Consolidated | How do tool calling, agent-to-agent protocols, skills, and reverse engineering fit together? |
| 24 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] | Consolidated | Why does generated code in an isolated sandbox beat large JSON tool catalogs? |
| 25 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] | Consolidated | What reliability, consensus, permission, and failure-mode limits apply to autonomous multi-agent systems? |
| 26 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification\|Agentic SDLC and Verification]] | Consolidated | How do coding agents change the software lifecycle, verification, and rollout constraints? |

### Group 04 — Evaluation, observability, and alignment (9 atoms)

Proving reliability: error analysis, graders, judge calibration, statistics, benchmarks, harnesses, CI gates, observability, red teaming, and optimization cascades.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 27 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] | Consolidated | How do you run the analyze-measure-improve lifecycle and open/axial error coding? |
| 28 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] | Consolidated | How do you grade outcomes with binary checks, fail-to-pass tests, and reward-hacking defenses? |
| 29 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] | Consolidated | How do you design, split, calibrate, and de-bias LLM judges against human labels? |
| 30 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] | Consolidated | How do pass@k, pass^k, Wilson intervals, McNemar tests, and bootstrap comparisons differ? |
| 31 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] | Consolidated | Which benchmarks fit coding, tool-use, conversational, research, and computer-use agents? |
| 32 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese\|Eval Harnesses, CI/CD, and Swiss Cheese]] | Consolidated | How do you build isolated harnesses, CI gates, and layered safety checks that do not saturate? |
| 33 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement\|Observability, OTel, and Continual Improvement]] | Consolidated | How do traces, OTel GenAI attributes, metrics, and online evals close the improvement loop? |
| 34 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals\|Red Teaming and Security Evals]] | Consolidated | How do adaptive red teams, canaries, ASR, and over-refusal rate measure real security? |
| 35 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing\|Agent Optimization, Cascades, and Routing]] | Consolidated | When do model cascades, routing, fine-tuning, and prompt pruning pay off? |

### Group 05 — Production infrastructure and governance (11 atoms)

Running it safely and economically: fine-tuning and GPU memory, inference serving, caching, guardrails, identity, alignment and governance, progressive architecture, GPU/CUDA/Roofline performance, distributed 3D parallelism and FSDP/ZeRO, quantization/pruning/distillation, and synthetic data, pretraining corpora, and scaling laws.

| # | Atomic concept | Status | Core question |
|---:|---|---|---|
| 36 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] | Consolidated | How do GPU memory conventions, LoRA/QLoRA, and dataset engineering determine fine-tuning feasibility? |
| 37 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] | Consolidated | How do TTFT, TPOT, continuous batching, PagedAttention, and speculative decoding optimize serving? |
| 38 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing\|Caching and Model Routing]] | Consolidated | How do exact, semantic, prompt, and tool caches combine with model routing and fallbacks? |
| 39 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL\|Guardrails, OWASP, and HITL]] | Consolidated | Which input, retrieval, output, and action barriers stop OWASP LLM Top 10 threats? |
| 40 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps\|Identity, Roles, and OAuth for AI Apps]] | Consolidated | How do Authorization Code + PKCE, JWT validation, RBAC/ABAC, and OBO protect AI apps? |
| 41 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance\|AI Alignment, Safety, and Governance]] | Consolidated | How do alignment, AI control, red teaming, regulation, and governance frameworks fit together? |
| 42 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback\|Progressive AI Architecture and User Feedback]] | Consolidated | How do you stage a production architecture and extract explicit and implicit user feedback? |
| 43 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU architecture, CUDA roofline, and distributed training]] | Consolidated | How do GPU architecture, the Roofline model, coalescing/tiling, and DP/TP/PP/ZeRO determine AI workload performance? |
| 48 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Distributed_Training_3D_Parallelism_And_ZeRO_FSDP\|Distributed Training, 3D Parallelism, and ZeRO/FSDP]] | Consolidated | How do DP/TP/PP/CP/EP, ZeRO stages, FSDP, DualPipe, and communication overlap scale training? |
| 49 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Model_Quantization_Pruning_And_Distillation\|Model Quantization, Pruning, and Distillation]] | Consolidated | How do GPTQ/AWQ/SmoothQuant/NF4, pruning, and distillation compress models with minimal quality loss? |
| 50 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Synthetic_Data_Pretraining_Corpora_And_Scaling_Laws\|Synthetic Data, Pretraining Corpora, and Scaling Laws]] | Consolidated | How do FineWeb-style corpora, deduplication, synthetic data, and scaling laws govern pretraining? |

## Labs, cheat sheets, exams, and troubleshooting (`03_Labs_And_Practice/`)

Hands-on practice and quick reference material. Complete the associated course first, then work the labs and exams closed-book.

| Type | Note | Use with |
|---|---|---|
| Labs | [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs\|Math and Deep Learning — 6 Hands-On Labs]] | Stages 1–2 (Gram-Schmidt/SVD compression, PCA/GMM/EM, reverse-mode autograd and gradient check, He/Glorot init and norm ablation, double-descent experiment, DDPM/VAE trainer) |
| Labs | [[AI/03_Labs_And_Practice/LLMs_And_Reasoning/01_LLM_And_Reasoning_Model_6_Labs\|LLMs and Reasoning Models — 6 Hands-On Labs]] | Stages 3A–3B (BPE and sliding windows, causal multi-head attention and GPT benchmark, pretraining sampler, SymPy math verifier, self-consistency and log-prob refinement, pure PyTorch GRPO) |
| Labs | [[AI/03_Labs_And_Practice/Classical_ML_And_Frontier/01_Classical_ML_And_Frontier_AI_6_Labs\|Classical ML & Frontier AI — 6 Hands-On Labs]] | Stage 1B and frontier atoms 44–50 (leakage-free pipeline and boosting, calibration/PR-AUC, interpretability patching, quantization, distributed-training memory sizing, and scaling-law/synthetic-data analysis) |
| Labs | [[AI/03_Labs_And_Practice/Agents_And_Systems_Perf/01_AI_Agents_And_Systems_Perf_5_Labs\|AI Agents and Systems Performance — 5 Hands-On Labs]] | Stages 6–7 (agent memory iteration, multi-agent patterns, Roofline calculator, kernel fusion benchmark, disaggregated prefill–decode simulation) |
| Labs | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Agent Evaluation — 7 Hands-On Labs]] | Agent Evaluation course (error analysis, harness, judge calibration, pass^k, CI red team, transition heatmaps, cascades) |
| Labs | [[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs\|AI Engineering — 6 Hands-On Labs]] | AI Engineering (Chip Huyen) course and cheat sheet |
| Labs | [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|AI From Scratch — Flagship Projects and Capstones]] | AI Engineering from Scratch Phases 18–20 |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/Math_And_Deep_Learning_Cheat_Sheet\|Math and Deep Learning Cheat Sheet]] | Stages 1–2 formulas, SVD/PCA/EM, backprop, initialization/normalization, diffusion, double descent |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet\|LLM, Reasoning, and Systems Performance Cheat Sheet]] | Stages 3A–3B and 7 (BPE, attention, GRPO/RLVR, distillation, Roofline, KV cache, parallelism) |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet\|RAG Cheat Sheet]] | RAG Mastery and retrieval atoms |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet\|Agent Evaluation Cheat Sheet]] | Agent Evaluation course and statistics atoms |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet\|AI Engineering Cheat Sheet]] | AI Engineering (Chip Huyen) decision matrices and defaults |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference\|AI From Scratch Reference]] | Formula cards, benchmark tables, and phase-to-chapter map |
| Practice exam | [[AI/03_Labs_And_Practice/Practice_Exams/GOAT_AI_Comprehensive_Exam_40Q\|Comprehensive AI Mastery — 40-Question Exam]] | All seven stages; pass bar 32/40 with hidden solutions and stage-level repair map |
| Practice exam | [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q\|Agent Evaluation — 35-Question Exam]] | Agent Evaluation mastery check with hidden solutions |
| Practice exam | [[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q\|AI Engineering — 30-Question Exam]] | AI Engineering (Chip Huyen) mastery check with hidden solutions |
| Practice exam | [[AI/03_Labs_And_Practice/Practice_Exams/AI_From_Scratch_Chapter_Exams_Index\|AI From Scratch — Chapter Exams Index]] | Embedded chapter exams across the AI From Scratch track and capstone readiness check |
| Runbook | [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook\|AI Triage Runbook]] | Production symptom → root cause → fix lookup across RAG, serving, and agents |

*Table 4: Every hands-on lab pack, cheat sheet, practice exam, and runbook in the AI knowledge base.*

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
