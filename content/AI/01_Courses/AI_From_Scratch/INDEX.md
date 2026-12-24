---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "https://aiengineeringfromscratch.com"
  - "README.md"
  - "ROADMAP.md"
  - "scripts/project_test.py"
  - "Goodfellow, Bengio & Courville (2016), Deep Learning, MIT Press"
  - "Huyen (2025), AI Engineering: Building Applications with Foundation Models, O'Reilly"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones|01 — Flagship projects and capstones walkthrough]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference|AI From Scratch reference]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - moc
  - learning-path
created: 2026-12-22
updated: 2026-12-24
---

# AI Engineering from Scratch — master map of content

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Related: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] · [[AI/01_Courses/RAG_Mastery/RAG|RAG & Embeddings]] · [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|AI Agents & Workflows]] · [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]

> [!abstract] Abstract
> This course is a build-first map of the 20-phase `rohitg00/ai-engineering-from-scratch` curriculum, covering 542+ lessons from linear algebra and autograd through transformers, LLMs, agents, serving, and safety [1]. Every lesson makes the same move: derive the small mechanism from raw math, implement it in dependency-light code, compare it against a production library, and keep an executable artifact as evidence [1][2]. The track is organized into six conceptual chapters themes plus a labs theme: Foundations, Neural Networks and Modalities, Transformers/Generative/RL, LLMs and Multimodal, Tools/Agents/Swarms, and Production/Safety, with Phase 19 mapped to staged capstone projects graded offline. This index supplies the phase-to-chapter routing table, the 60-second architectural mental model, and the cross-links to the deep single-book courses in `Learning/AI`.

**In one sentence:** This track walks you through all 20 phases of `rohitg00/ai-engineering-from-scratch` by building model internals, retrieval pipelines, and agent runtimes from first principles, testing them, and keeping the code and evidence.

**If you remember only one thing:** Every lesson follows the same loop — attempt the small version before the production library, run the code, inspect the failure, and keep the command output or artifact as evidence.

## Start here

- [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan (12-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, AI tutor prompts, and spaced-review tracker.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling|01 — Repo architecture, setup, and tooling]] — Chapter 1; clone the repo, run the preflight, and learn the lesson layout.
- [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones|01 — Flagship projects and capstones walkthrough]] — stage-by-stage walkthrough of the Retrieval Evaluation Lab, Agent Trace Debugger, and Tool Call Firewall, plus the Phase 19 capstone map.
- [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference|AI From Scratch reference]] and [[AI/99_Meta/AI_Glossary|AI Glossary]] — the relocated cheat sheet, decision matrix, symptom triage, and glossary.

## Phase 00–19 ↔ chapter mapping

Every repository phase maps to one sequential chapter, except Phases 04 and 06 which share the vision and audio chapter, Phases 15 and 16 which share the autonomy and swarms chapter, and Phase 19 which lives in the labs folder.

| Repo phase | Chapter | Where it lives |
| --- | --- | --- |
| Phase 00: setup and tooling | 01 — Repo architecture, setup, and tooling | [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling\|01_Foundations/01]] |
| Phase 01: math foundations | 02 — Math foundations from scratch | [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|01_Foundations/02]] |
| Phase 02: ML fundamentals | 03 — Classical ML and evaluation | [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|01_Foundations/03]] |
| Phase 03: deep learning core | 01 — Deep learning core and autograd | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|02_Neural_Networks_And_Modalities/01]] |
| Phase 04: computer vision | 02 — Computer vision and audio foundations | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations\|02_Neural_Networks_And_Modalities/02]] |
| Phase 05: NLP foundations to advanced | 03 — NLP, tokenization, and pre-transformer models | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models\|02_Neural_Networks_And_Modalities/03]] |
| Phase 06: speech and audio | 02 — Computer vision and audio foundations | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations\|02_Neural_Networks_And_Modalities/02]] |
| Phase 07: transformers deep dive | 01 — Transformers, attention, and scaling | [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|03_Transformers_Generative_And_RL/01]] |
| Phase 08: generative AI | 02 — Generative models: VAE, GAN, diffusion, and flow | [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow\|03_Transformers_Generative_And_RL/02]] |
| Phase 09: reinforcement learning | 03 — Reinforcement learning and post-training foundations | [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|03_Transformers_Generative_And_RL/03]] |
| Phase 10: LLMs from scratch | 01 — Building and training LLMs from scratch | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|04_LLMs_And_Multimodal/01]] |
| Phase 11: LLM engineering | 02 — LLM engineering, RAG, and LoRA | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|04_LLMs_And_Multimodal/02]] |
| Phase 12: multimodal AI | 03 — Multimodal AI, VLMs, and embodied models | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models\|04_LLMs_And_Multimodal/03]] |
| Phase 13: tools and protocols | 01 — Tools, protocols, MCP, A2A, and skills | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|05_Tools_Agents_And_Swarms/01]] |
| Phase 14: agent engineering | 02 — Agent engineering, memory, and workbenches | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|05_Tools_Agents_And_Swarms/02]] |
| Phase 15: autonomous systems | 03 — Autonomous systems and multi-agent swarms | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|05_Tools_Agents_And_Swarms/03]] |
| Phase 16: multi-agent and swarms | 03 — Autonomous systems and multi-agent swarms | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|05_Tools_Agents_And_Swarms/03]] |
| Phase 17: infrastructure and production | 01 — Inference serving and production infrastructure | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|06_Production_And_Safety/01]] |
| Phase 18: ethics, safety, and alignment | 02 — AI safety, alignment, and governance | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|06_Production_And_Safety/02]] |
| Phase 19: capstone projects | Flagship projects and capstones walkthrough | [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|03_Labs_And_Practice/AI_From_Scratch/01]] |

*Table 1: Complete Phase 00–19 to chapter routing map; every repository phase resolves to exactly one conceptual chapter or to the labs capstone walkthrough.*

## The 60-second mental model

The curriculum is a stack: math and autograd are the floor, and agents, serving, safety, and capstones are the roof. Each layer builds on the previous one, and skipping a layer leaves you unable to debug why something at the top is breaking.

```mermaid
flowchart TB
    M["1. Math and Autograd: vectors, gradients, probability, optimization"] --> DL["2. Deep Learning Core and Modalities: backprop, vision, NLP, speech"]
    DL --> T["3. Transformers and Generative Models: attention, RoPE, diffusion, RL"]
    T --> LLM["4. LLMs and Multimodal: tokenizers, pretraining, SFT/RLHF/DPO, RAG, LoRA, VLMs"]
    LLM --> P["5. Tools and Protocols: function calling, MCP, A2A, Agent Skills"]
    P --> A["6. Agents and Swarms: agent loop, memory, workbenches, autonomous systems"]
    A --> PROD["7. Production and Safety: vLLM/SGLang serving, observability, alignment, red teams"]
    PROD --> CAP["8. Capstones and Flagship Projects: 17 products, 9 deep-build tracks, 3 staged graders"]
```

*Figure 1: The eight-layer dependency stack of the AI Engineering from Scratch curriculum, from mathematical foundations at the bottom through modalities, transformers, LLMs, protocols, agents, and production, to the capstone projects at the top [1][2].*

## Repository architecture at a glance

The source repository is `rohitg00/ai-engineering-from-scratch` (MIT): 20 phases, 542+ lessons (README lists 542; ROADMAP tracks 523 complete), 80+ projects, 8 manuals, and 14 learning-path files across Python, TypeScript, Rust, Julia, and Go.

```text
ai-engineering-from-scratch/
├── phases/              20 phases, 542+ lessons (00-setup-and-tooling … 19-capstone-projects)
│   └── <NN>-<lesson>/   code/ · docs/en.md · outputs/ in every lesson
├── projects/            80+ project workbooks; 3 flagship staged projects with stages/, solution/, examples/, tests/
├── manuals/             8 versioned system manuals: a2a-101, agent-substrate-101, docker-sandboxes-101,
│                        langchain-101, miles-101, reverse-engineering-101, sglang-101, vllm-101
├── learning-paths/      14 files: 13 JSON route manifests + CAREER-PRACTICE.md
├── scripts/             project_test.py, audit_lessons.py, lesson_run.py, build_catalog.py,
│                        install_skills.py, scaffold_workbench.py, …
├── skills/              start-learning, learn, course-guide, learn-mcp, learn-agent-skills,
│                        learn-reverse-engineering, claude-certification, mcpa-certification,
│                        find-your-level, check-understanding
├── glossary/, cheatsheets/, certifications/, book/, i18n/, site/, docs/,
│   research/, practice/, interviews/, compare/, landscape/, outputs/, assets/, api/, lib/, web/
└── README.md · ROADMAP.md · scripts/project_test.py
```

`scripts/project_test.py` is the standard-library grader for the flagship staged projects. It runs `--init`, `--stage N`, `--all`, `--solution`, `--path`, and `--strict` against a learner workspace, and it never copies behavior from the reference solution.

The three flagship staged projects are tracked in [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones|Flagship projects and capstones walkthrough]]:

| Project | Language | Grader command |
| --- | --- | --- |
| `projects/retrieval-evaluation-lab` | Python 3.10+ | `python3 scripts/project_test.py retrieval-evaluation-lab --init learning-artifacts/retrieval-evaluation-lab` |
| `projects/agent-trace-debugger` | TypeScript + Python 3 grader | `python3 scripts/project_test.py agent-trace-debugger --init learning-artifacts/agent-trace-debugger` |
| `projects/tool-call-firewall` | Rust + Python 3.10+ | `python3 scripts/project_test.py tool-call-firewall --init learning-artifacts/tool-call-firewall` |

*Table 2: The three flagship staged projects, their primary implementation languages, and the grader command that initializes a learner workspace.*

## Theme 1 — Foundations: setup, math, and classical ML

*Phases 00, 01, and 02: get the environment and tools working, build the math intuition in code, and cover the classical ML that still backs production AI.*

| Note | Prerequisites | Repo phases covered | What you will be able to do |
| --- | --- | --- | --- |
| [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling\|01 — Repo architecture, setup, and tooling]] | None | Phase 00: setup and tooling | Clone the repo, run the preflight and dependency-free lesson code, explain the lesson folder contract and 20-phase order, and use `scripts/project_test.py` and `scripts/lesson_run.py`. |
| [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 — Math foundations from scratch]] | [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling\|01]] | Phase 01: math foundations | Compute vectors, matrix transforms, eigenvalues, derivatives, chain-rule autodiff, probability, optimization, information theory, PCA/SVD, and numerical stability in code. |
| [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 — Classical ML and evaluation]] | [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02]] | Phase 02: ML fundamentals | Implement regression, trees, SVMs, KNN, clustering, ensembles, and pipelines; evaluate with cross-validation, detect drift, and reason about bias, variance, and training-serving skew. |

*Table 3: Theme 1 chapter routing, prerequisites, phases covered, and learning outcomes.*

## Theme 2 — Deep learning, vision, NLP, and speech

*Phases 03, 04, 05, and 06: build neural networks without frameworks, then apply them to images, text, and audio.*

| Note | Prerequisites | Repo phases covered | What you will be able to do |
| --- | --- | --- | --- |
| [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|01 — Deep learning core and autograd]] | [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03]] | Phase 03: deep learning core | Implement the perceptron, MLP forward pass, backpropagation, activations, losses, optimizers, regularization, initialization, and LR schedules; build a mini framework and debug NaNs. |
| [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations\|02 — Computer vision and audio foundations]] | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|01]] | Phases 04 and 06: computer vision; speech and audio | Implement convolutions, CNNs, YOLO, U-Net, ViT, CLIP, and OCR basics; explain waveforms, FFT, Mel spectrograms, ASR, Whisper, TTS, and voice pipelines. |
| [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models\|03 — NLP, tokenization, and pre-transformer models]] | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|01]] | Phase 05: NLP foundations to advanced | Implement TF-IDF, Word2Vec, GloVe/FastText, NER, seq2seq, attention, BPE/WordPiece/Unigram, constrained decoding, embeddings, chunking, and retrieval foundations. |

*Table 4: Theme 2 chapter routing, prerequisites, phases covered, and learning outcomes.*

## Theme 3 — Transformers, generative models, and reinforcement learning

*Phases 07, 08, and 09: the architecture that changed everything, the generative model families, and the RL stack behind RLHF and post-training.*

| Note | Prerequisites | Repo phases covered | What you will be able to do |
| --- | --- | --- | --- |
| [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|01 — Transformers, attention, and scaling]] | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models\|03]] | Phase 07: transformers deep dive | Implement self-attention, multi-head attention, RoPE/ALiBi, full encoder-decoder, BERT/GPT/T5, MoE, KV cache, Flash Attention, scaling laws, attention variants, and speculative decoding. |
| [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow\|02 — Generative models: VAE, GAN, diffusion, and flow]] | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|01]] | Phase 08: generative AI | Implement VAEs, GANs, StyleGAN, DDPM, latent diffusion, ControlNet/LoRA conditioning, flow matching, and FID/CLIP evaluation. |
| [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|03 — Reinforcement learning and post-training foundations]] | [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02]] | Phase 09: reinforcement learning | Implement MDPs, dynamic programming, Monte Carlo, Q-learning/SARSA, DQN, REINFORCE, actor-critic, PPO, reward modeling/RLHF, and multi-agent RL. |

*Table 5: Theme 3 chapter routing, prerequisites, phases covered, and learning outcomes.*

## Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI

*Phases 10, 11, and 12: pretrain and align an LLM, ship RAG and LoRA in production, and extend the stack to vision, audio, and embodied models.*

| Note | Prerequisites | Repo phases covered | What you will be able to do |
| --- | --- | --- | --- |
| [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|01 — Building and training LLMs from scratch]] | [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|01]] · [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|03]] | Phase 10: LLMs from scratch | Build BPE tokenizers, pretraining pipelines, a 124M mini GPT, FSDP/DeepSpeed scaling, SFT, RLHF, DPO, CAI, quantization, inference optimization, and modern architecture walkthroughs. |
| [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|02 — LLM engineering, RAG, and LoRA]] | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|01]] | Phase 11: LLM engineering | Write prompt patterns, structured outputs, embeddings, context engineering, RAG and advanced RAG, LoRA/QLoRA, function calling, evals, caching, guardrails, MCP integration, and agent state machines. |
| [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models\|03 — Multimodal AI, VLMs, and embodied models]] | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|02]] | Phase 12: multimodal AI | Explain ViT patch tokens, CLIP, BLIP-2, Flamingo, LLaVA, Qwen-VL, video-language models, audio-language and omni models, embodied VLAs, document RAG, and computer-use agents. |

*Table 6: Theme 4 chapter routing, prerequisites, phases covered, and learning outcomes.*

## Theme 5 — Tools, protocols, agent engineering, and multi-agent systems

*Phases 13, 14, 15, and 16: turn the model into a system that calls tools, remembers state, runs workbenches, and coordinates multiple agents.*

| Note | Prerequisites | Repo phases covered | What you will be able to do |
| --- | --- | --- | --- |
| [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|01 — Tools, protocols, MCP, A2A, and skills]] | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|02]] | Phase 13: tools and protocols | Design tool schemas, implement MCP servers/clients and stateless transports, secure MCP with OAuth and tool-poisoning defenses, implement A2A, Agent Skills, OpenTelemetry GenAI, and LLM routing. |
| [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|02 — Agent engineering, memory, and workbenches]] | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|01]] | Phase 14: agent engineering | Implement ReAct loops, ReWOO, Reflexion, ToT/LATS, memory paging and hybrid memory, workflow patterns, durable graph orchestration, failure modes, prompt-injection defense, and an agent workbench. |
| [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|03 — Autonomous systems and multi-agent swarms]] | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|02]] | Phases 15 and 16: autonomous systems; multi-agent and swarms | Explain long-horizon agents, self-improvement loops, cost governors, kill switches, propose-then-commit HITL, supervisor/swarm/hierarchical patterns, A2A, consensus, debate, and MAST failures. |

*Table 7: Theme 5 chapter routing, prerequisites, phases covered, and learning outcomes.*

## Theme 6 — Production infrastructure, safety, and alignment

*Phases 17 and 18: serve models with measurable latency and cost, then make safety, security, and alignment part of the release process.*

| Note | Prerequisites | Repo phases covered | What you will be able to do |
| --- | --- | --- | --- |
| [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|01 — Inference serving and production infrastructure]] | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|01]] | Phase 17: infrastructure and production | Explain managed platforms, GPU autoscaling, vLLM PagedAttention and continuous batching, RadixAttention, TTFT/TPOT/goodput, quantization, caching, routing, gateways, canary rollout, load testing, FinOps, and SRE for AI. |
| [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|02 — AI safety, alignment, and governance]] | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|01]] | Phase 18: ethics, safety, and alignment | Explain reward hacking, sycophancy, Constitutional AI, mesa-optimization, sleeper agents, AI control, red-teaming, indirect injection, frontier safety frameworks, fairness, differential privacy, watermarking, compliance, and dual-use risk. |

*Table 8: Theme 6 chapter routing, prerequisites, phases covered, and learning outcomes.*

## Theme 7 — Flagship projects, capstones, and reference

*Phase 19 plus `projects/`, `manuals/`, and `scripts/`: build the staged projects, walk the capstone portfolio, and keep a decision reference beside your workspace.*

| Note | Prerequisites | Repo phases covered | What you will be able to do |
| --- | --- | --- | --- |
| [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|01 — Flagship projects and capstones walkthrough]] | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|02]] · [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|01]] | Phase 19: capstone projects; `projects/`; `manuals/` | Implement the Retrieval Evaluation Lab, Agent Trace Debugger, and Tool Call Firewall stage by stage with `scripts/project_test.py`, and choose among 17 capstone products and 9 deep-build tracks. |
| [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference\|AI From Scratch reference]] | [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|01]] | Repo `cheatsheets/`, `glossary/`, `learning-paths/`, `scripts/` | Pick the right phase, lesson, manual, and grader for a scenario, look up core formulas and commands, triage symptoms, and recall the track's terminology and project commands. |
| [[AI/99_Meta/AI_Glossary\|AI Glossary]] | — | Repo `glossary/terms.md` | Look up shared AI terminology and acronyms across the Learning/AI domain. |

*Table 9: Theme 7 labs and reference routing, prerequisites, repository surfaces covered, and learning outcomes.*

## Suggested learning routes

The repository publishes three start points; each route still follows the same build-first lesson loop.

| Route | Start at | Best for |
| --- | --- | --- |
| **Model foundations** | [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling\|01 — Repo architecture, setup, and tooling]] | New learners and engineers who want math, classical ML, deep learning, transformers, and LLM internals from scratch. |
| **LLM systems** | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|02 — LLM engineering, RAG, and LoRA]] | Developers who already know Python and want prompt engineering, RAG, fine-tuning, evals, caching, and production LLM apps. |
| **Agents and delivery** | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|02 — Agent engineering, memory, and workbenches]] | Senior engineers who want the agent loop, tools, MCP servers, workbenches, swarms, serving, safety, and capstones. |

*Table 10: The repository's three suggested start points and the audience each targets.*

## How this track connects to the rest of Learning/AI

- [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] — the formal textbook companion to Theme 1: linear algebra, analytic geometry, eigen/SVD decompositions, vector calculus, probability, convex optimization, PCA/GMM/EM, and SVMs, derived in full.
- [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] — the theory companion to Themes 2 and 3: backpropagation, initialization, generalization, convolutions, transformers, VAEs, GANs, diffusion, reinforcement learning, and deep-learning theory.
- [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] — the code companion to Theme 4: BPE tokenization, causal attention, a full GPT from scratch, pretraining, decoding, and instruction finetuning with LoRA.
- [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]] — the post-training companion to Theme 3 and Theme 4: verifiers, chain-of-thought sampling, self-consistency, GRPO/RLVR, distillation, and batched reasoning inference.
- [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] — the API, prompt, identity, caching, guardrail, and observability layer around the model; this track goes underneath it to explain what the model and runtime are doing.
- [[AI/01_Courses/RAG_Mastery/RAG|RAG & Embeddings]] — deep-dive on chunking, hybrid retrieval, reranking, and RAG evaluation; Phase 11 and the Retrieval Evaluation Lab build the code from scratch.
- [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|AI Agents & Workflows]] — workflow patterns, agent loops, tool schemas, and memory; Phases 14 and 15 implement them from scratch.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP — Model Context Protocol]] — JSON-RPC, transports, and security; Phase 13 builds the server, client, and security lab.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code Mode and sandboxes]] — sandboxed script execution as a tool pattern; pair it with Phase 13 tool-contract and sandbox lessons.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC]] — coding-agent workbenches, verification gates, and delivery; Phase 14 workbench lessons provide the implementation detail.
- [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] — graders, statistics, CI gates, and red teams; this track's Phase 14 eval-driven lessons and flagship project graders supply the harness code.

## References

[1] Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning.* MIT Press. — Foundational reference for the mathematical, neural-network, generative, and reinforcement-learning layers that the curriculum implements from scratch.

[2] Huyen, C. (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media, ISBN 978-1-098-16630-4. — Engineering framing for evaluation, RAG, finetuning, inference optimization, and production deployment that Themes 4–6 implement.

[3] Repository `rohitg00/ai-engineering-from-scratch` (MIT). https://github.com/rohitg00/ai-engineering-from-scratch — Primary curriculum source for the 20 phases, lesson contract, validation scripts, and staged projects.
