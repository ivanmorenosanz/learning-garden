---
type: meta
domain: AI
level: fundamentals
status: consolidated
sources:
  - "AI knowledge base migration audit (2026-12-22)"
  - "Marc Peter Deisenroth, A. Aldo Faisal & Cheng Soon Ong, Mathematics for Machine Learning (Cambridge University Press, 2020)"
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026)"
  - "Sebastian Raschka, Build a Large Language Model (From Scratch) (Manning, 2024)"
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026)"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly Media, 2026)"
  - "Maarten Grootendorst & Jay Alammar, An Illustrated Guide to AI Agents (O'Reilly Media, 2025/2026)"
  - "Chris Fregly, AI Systems Performance Engineering (O'Reilly Media, 2025)"
  - "Aurélien Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., O'Reilly Media, 2022)"
  - "Model Context Protocol official documentation"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
  - "[[AI/99_Meta/Templates/Atomic_Concept_Template|Atomic Concept Template]]"
  - "[[AI/99_Meta/Templates/Course_Chapter_Template|Course Chapter Template]]"
  - "[[AI/99_Meta/Templates/Lab_Template|Lab Template]]"
tags:
  - ai
  - ai-engineering
  - meta
  - changelog
created: 2026-12-22
updated: 2026-12-24
---

# AI Engineering Knowledge Base — CHANGELOG

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]]

**In one sentence:** This log records the knowledge-base refactoring in dated waves so every structural decision, merge, and conflict resolution can be traced and reproduced.

**If you remember only one thing:** The knowledge base now sits on one Zettelkasten structure with 50 canonical atomic concepts, thirteen courses arranged across a seven-stage mastery curriculum (with a Stage 1B Classical ML bridge), seven hands-on lab packs, and shared labs, while preserving every unique technical detail from the source notes.

## Refactoring status

| Phase | Status | Date | Summary |
|---|---|---|---|
| Phase 1 — Audit | Complete | 2026-12-22 | Full inventory of 79 existing files, overlap and conflict analysis, inbound-link map, and cross-domain target verification. |
| Wave 1 — Pilot | Complete | 2026-12-22 | Master map of content, changelog, three templates, and the 8 highest-overlap atomic concepts consolidated with merged sources and resolved conflicts. |
| Wave 2 — Remaining atoms and slim courses | Complete | 2026-12-22 | All 30 remaining canonical atomic concepts drafted and verified, bringing coverage to 38/38 single-source-of-truth atoms; six courses slimmed and linked into `01_Courses/`. |
| Wave 3 — Practice assets and reference | Complete | 2026-12-22 | All six courses slimmed into `01_Courses/`, the Spanish MCP note translated to English `05_MCP_Client_Server_Wire_Protocol.md`, labs, cheat sheets, exams, and triage relocated to `03_Labs_And_Practice/`, unified `AI_Glossary.md` created, `AI.md` entry page created, and `MOC_AI.md` finalized. |
| Wave 4 — Verification and publication | Queued | — | Update 27 external backlinks, remote-locked LiveSync batch push and legacy path removal, mirror refresh, `vault-graph` audit, and Learning Garden publish. |
| Wave 5 — Academic paper overhaul and 7-stage book mastery expansion | Complete | 2026-12-24 | New book-based stage tracks (Mathematics for Machine Learning, Understanding Deep Learning, Build a Large Language Model From Scratch, Build a Reasoning Model From Scratch, An Illustrated Guide to AI Agents, and Bonus Stage 7 AI Systems Performance Engineering), full academic-paper redo of all existing courses and 43 atomic concepts, study plans for all twelve courses, new labs/cheat sheets, and the 40-question comprehensive mastery exam. |
| Wave 6 — Iteration 2 perfection and frontier expansion | Complete | 2026-12-24 | Added Stage 1B Classical ML Hands-On (Géron Part I), expanded Stages 1–7 (+21 new deep chapters), added seven frontier atomic concepts (43 → 50), deepened runnable code in Evals, AI Engineering, and RAG Mastery, added the Classical ML & Frontier AI 6-Lab Pack, fixed 18/18 Quartz KaTeX strict-mode issues, and expanded to 156 live-verified scholarly sources. |

## Phase 1 — Audit completion (2026-12-22)

Phase 1 reviewed the knowledge base read-only and produced the migration plan that this changelog tracks. The audit findings drive every later wave.

| Finding | Count | What it means for the refactor |
|---|---:|---|
| Existing files inventoried | 79 | Every file receives a disposition (keep, merge, slim, relocate, or replace with a compatibility redirect) so no unique technical content is lost. |
| Overlap clusters identified | 28 | Concepts explained in two to five or more places are consolidated into one canonical atomic concept each. |
| Conflict and rigor groups flagged | 8 | Divergent formulas, specification eras, outdated examples, and methodology disagreements must be stated explicitly rather than silently resolved. |
| External inbound notes | 27 | Notes outside `Learning/AI/` link into the old paths and must be updated to the canonical paths without breaking backlinks. |
| Verified cross-domain targets | 34 | Existing `Learning/` notes across Nutanix, Networking, Citrix, DevOps, Monitoring, Microsoft, Self-Hosting, and Core Knowledge are confirmed public-safe link targets. |

The eight conflict and rigor groups cover MCP specification-era differences, GPU memory math conventions, LLM-as-a-judge rubric guidance, synchronous versus asynchronous judge guardrails, RAG chunking and metric drift, stale model and pricing examples, red-team attack success rate methodology and safety boundaries, and minor metadata and range drifts. Each group maps to explicit technical rigor callouts in the canonical atomic concepts.

## Wave 1 — Pilot completion (2026-12-22)

Wave 1 established the target pattern on the eight highest-overlap concepts. Each atomic concept merges the relevant source notes into a single source of truth, states conflicts in visible rigor callouts, and links to verified cross-domain notes inside `Learning/`.

### Atomic concepts consolidated in Wave 1

| # | Canonical atomic concept | Primary themes merged | Conflicts and rigor notes resolved |
|---:|---|---|---|
| 8 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle\|RAG Architecture and Lifecycle]] | RAG rationale, parametric versus non-parametric memory, pipeline stages, RAG versus fine-tuning versus long context | Normalized production chunk ranges and separated chunk-level retrieval recall from claim-level context recall. |
| 9 | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval\|Chunking and Contextual Retrieval]] | Document parsing, chunking strategies, contextual retrieval, metadata design | Labeled toy fixture parameters as non-default and normalized parent and child chunk ranges; replaced private-sounding examples with generic public-safe examples. |
| 14 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] | Instruction hierarchy, prompt templates, injection defense, red-team attacks | Reconciled violation rate versus false-refusal rate and separated prompting guidance from deterministic security boundaries. |
| 15 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] | Token economics, prefix caching, compaction, schema tax, context budgets | Corrected the quadratic growth statement to cumulative context resend cost and clarified that KV prefix caching mitigates recomputation. |
| 18 | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] | MCP architecture, JSON-RPC payloads, transports, authorization, tool security | Led with the current stateless specification baseline and labeled the legacy initialize handshake as a dated compatibility path. |
| 25 | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] | Judge design, rubric scales, human inter-annotator agreement, TPR/TNR calibration | Separated human agreement metrics from judge validation metrics and reconciled binary versus narrow anchored scales. |
| 32 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] | GPU memory math, mixed precision, LoRA and QLoRA, dataset engineering | Presented pure 16-bit and BF16 mixed-precision conventions side by side and corrected inconsistent activation and memory arithmetic. |
| 33 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] | Prefill and decode, latency metrics, continuous batching, quantization, engines | Preserved corrected arithmetic examples, marked version-pinned engine facts, and noted maintenance status of legacy servers. |

### Wave 1 structural deliverables

| Deliverable | Path | Purpose |
|---|---|---|
| Master map of content | [[AI/00_MOCs/MOC_AI\|MOC_AI]] | Single entry point covering the five-layer model, mechanism decision table, learning routes, six courses, 38 concepts, labs, and cross-domain links. |
| Live changelog | [[AI/99_Meta/CHANGELOG\|CHANGELOG]] | This document; records audit findings and each wave of work. |
| Atomic concept template | [[AI/99_Meta/Templates/Atomic_Concept_Template\|Atomic Concept Template]] | Copy-paste structure for the eleven-section atomic concept note. |
| Course chapter template | [[AI/99_Meta/Templates/Course_Chapter_Template\|Course Chapter Template]] | Copy-paste structure for slim sequential course chapters that link atomic concepts. |
| Lab template | [[AI/99_Meta/Templates/Lab_Template\|Lab Template]] | Copy-paste structure for reproducible hands-on labs with verification steps. |

## Wave 2 — Remaining atoms and slim courses (2026-12-22)

Wave 2 completed the remaining 30 canonical atomic concepts across all five groups and verified them against the mandatory structure, frontmatter schema, and link rules. With the 8 Wave 1 pilot concepts, the knowledge base now has 38/38 single-source-of-truth atomic concepts.

| Group | Canonical atoms | Status |
|---|---:|---|
| 01 — Foundations and core models | 7 | Complete |
| 02 — LLM applications and RAG | 6 | Complete |
| 03 — Prompting, agents, and protocols | 9 | Complete |
| 04 — Evaluation, observability, and alignment | 9 | Complete |
| 05 — Production infrastructure and governance | 7 | Complete |
| **Total** | **38** | **38/38 consolidated** |

All six sequential courses were slimmed and moved into `01_Courses/` so each chapter routes to its canonical atomic concepts and preserves only narrative sequencing, study plans, and course-specific context.

## Wave 3 — Practice assets, glossary, and entry page (2026-12-22)

Wave 3 consolidated the reference and practice layer and completed the navigation entry points.

| Deliverable | Path | Outcome |
|---|---|---|
| Slimmed courses | `01_Courses/` | All six courses live under `01_Courses/`: AI Engineering (Chip Huyen), AI Engineering from Scratch, Agent Evaluation, AI Platform Engineering, RAG Mastery, and Agents, MCP, and SDLC. |
| English MCP deep dive | [[AI/01_Courses/Agents_MCP_And_SDLC/05_MCP_Client_Server_Wire_Protocol\|05 — MCP Client-Server Wire Protocol]] | Spanish source note translated cleanly to American English with all technical payloads, error channels, headers, and sequence details preserved. |
| Labs | [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs\|Agent Evaluation — 7 Labs]] · [[AI/03_Labs_And_Practice/AI_Engineering/01_AI_Engineering_6_Labs\|AI Engineering — 6 Labs]] · [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|AI From Scratch — Flagship Projects and Capstones]] | Relocated into `03_Labs_And_Practice/`. |
| Cheat sheets | [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet\|RAG Cheat Sheet]] · [[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet\|Agent Evaluation Cheat Sheet]] · [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_Engineering_Cheat_Sheet\|AI Engineering Cheat Sheet]] · [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference\|AI From Scratch Reference]] | Relocated into `03_Labs_And_Practice/Cheat_Sheets/`. |
| Practice exams | [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q\|Agent Evaluation — 35-Question Exam]] · [[AI/03_Labs_And_Practice/Practice_Exams/AI_Engineering_Exam_30Q\|AI Engineering — 30-Question Exam]] · [[AI/03_Labs_And_Practice/Practice_Exams/AI_From_Scratch_Chapter_Exams_Index\|AI From Scratch — Chapter Exams Index]] | Relocated and indexed under `03_Labs_And_Practice/Practice_Exams/`. |
| Triage runbook | [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook\|AI Triage Runbook]] | Consolidated symptom-to-fix lookup relocated into `03_Labs_And_Practice/Troubleshooting/`. |
| Unified glossary | [[AI/99_Meta/AI_Glossary\|AI Glossary]] | Merged and deduplicated all three glossaries (105 + 99 + 151 source entries) into 298 unique A–Z terms, each linked to a canonical atomic concept. |
| Root entry page | [[AI/AI\|AI Engineering Entry]] | Compatibility entry page with aliases `AI` and `AI Engineering` that routes bookmarks and legacy links to the master MOC and all six courses, five concept groups, labs, glossary, and changelog. |
| Master MOC | [[AI/00_MOCs/MOC_AI\|MOC_AI]] | Finalized with `status: consolidated`, all 38 atomic concepts marked consolidated, exact Wave 3 filenames, and verified escaped-pipe wikilinks. |

## Wave 4 — Queued (verification and publication)

Wave 4 is queued and deliberately runs after the Wave 3 review so all writes are verified as one coordinated release.

| Queued work | Expected outcome |
|---|---|
| Update 27 external inbound notes | Every note outside `Learning/AI/` points to canonical paths with no broken backlinks. |
| LiveSync remote-locked batch push and legacy path removal | Old course-folder paths and superseded notes are removed only inside a remote-locked LiveSync batch so no device races the migration. |
| Mirror refresh | The read-only mirror reflects the consolidated vault immediately after the batch. |
| `vault-graph` audit | Broken links, orphans, and unintended inbound links are checked and cleared across the vault. |
| Learning Garden publish | Public-safe `Learning/` content is verified and published after the mirror refresh. |

## Wave 5 — Academic Paper Overhaul & 7-Stage Book Mastery Expansion (2026-12-24)

Wave 5 rebuilt the AI knowledge base around primary textbooks, verified academic literature, and a single seven-stage mastery curriculum. It introduces the new book-based stage courses, redoes every existing course chapter and all 43 atomic concepts in the visual academic-paper format (abstract, hero Mermaid figures, formal definitions with symbol legends, worked numerics, runnable code, comparative tables, hidden-solution checkpoints and chapter exams, and verified primary references), and completes study plans for every course.

### New book-based stage courses

| Stage | Course | Path | Study plan | Scope |
|---|---|---|---|---|
| **1 — Math** | Mathematics for Machine Learning (Deisenroth, Faisal & Ong) | [[AI/01_Courses/Math_For_ML/Math_For_ML\|Math_For_ML]] | [[AI/01_Courses/Math_For_ML/00_Study_Plan\|10-day study plan]] | Linear algebra, analytic geometry, matrix decompositions, vector calculus and backpropagation, probability and change of variables, continuous optimization, linear regression, PCA, GMMs/EM, and SVMs. |
| **2 — Deep Learning** | Understanding Deep Learning (Simon J.D. Prince) | [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning\|Understanding_Deep_Learning]] | [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan\|12-day study plan]] | Supervised learning, losses/MLE, SGD/momentum/Adam, backpropagation and initialization, performance and double descent, CNNs/ResNets, normalization, transformers, GNNs, GANs/flows, VAEs, diffusion and score matching, RL, and theory. |
| **3A — Inside LLMs (1)** | Build a Large Language Model From Scratch (Sebastian Raschka) | [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch\|Build_LLM_From_Scratch]] | [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan\|7-day study plan]] | BPE tokenization, sliding-window datasets, embeddings, causal and multi-head attention, full GPT implementation, pretraining, decoding, classification/instruction fine-tuning, and LoRA. |
| **3B — Inside LLMs (2)** | Build a Reasoning Model From Scratch (Sebastian Raschka) | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch\|Build_Reasoning_Model_From_Scratch]] | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan\|9-day study plan]] | Reasoning models and text generation, deterministic math verifiers, CoT sampling and self-consistency, self-refinement and log-prob scoring, RLVR/GRPO, clipping/KL/format rewards, and reasoning distillation. |
| **6 — AI Agents** | An Illustrated Guide to AI Agents (Grootendorst & Alammar) | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents\|Illustrated_Guide_To_AI_Agents]] | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan\|6-day study plan]] | CoALA memory architectures and context engineering, tool usage and tool learning, MCP and protocols, planning and reflection, evaluation touchpoints, single-/multi-agent architectures, multimodal and coding agents, fine-tuning, and SLMs. |
| **7 (Bonus) — Hardware & Serving** | AI Systems Performance Engineering (Chris Fregly) | [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering\|AI_Systems_Performance_Engineering]] | [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan\|7-day study plan]] | Superchips, OS/Kubernetes and goodput, NCCL/RDMA and storage I/O, GPU architecture/CUDA/Roofline, kernel fusion/Triton/compiler and parallelism, disaggregated prefill–decode, KV cache, and dynamic serving optimization. |

*Table 1: New book-based courses added in Wave 5 and their study plans.*

### Existing courses upgraded and companion study plans added

| Course | Upgrade outcome | Study plan |
|---|---|---|
| **AI Engineering** (Chip Huyen) | All ten chapters rewritten in academic-paper format with formal derivations, runnable numerics, figures, tables, hidden-solution checkpoints/exams, and verified references. | [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan\|12-day study plan]] |
| **Agent Evaluation / Evals for AI Engineers** (Shankar & Husain) | All themes and chapters upgraded to academic-paper format, anchored in the verification and statistics literature. | [[AI/01_Courses/Agent_Evaluation/00_Study_Plan\|16-day study plan]] |
| **AI Engineering from Scratch** | Index, study plan, and all theme chapters upgraded to the academic-paper standard and cross-linked to the new deep book courses. | [[AI/01_Courses/AI_From_Scratch/00_Study_Plan\|12-day study plan]] |
| **AI Platform Engineering** | Full course upgraded with academic-paper chapters; new study plan added. | [[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan\|6-day study plan]] |
| **RAG Mastery** | Full course upgraded with academic-paper chapters; new study plan added. | [[AI/01_Courses/RAG_Mastery/00_Study_Plan\|6-day study plan]] |
| **Agents, MCP, and SDLC** | Full course upgraded with academic-paper chapters; new study plan added. | [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan\|7-day study plan]] |

### Atomic concept layer — 43 canonical concepts

All 38 existing atomic concepts were redone in full academic-paper format (preserving every unique formula, worked example, rigor note, and cross-domain link while enriching them with the new textbooks), and five brand-new canonical concepts were added.

| # | New atomic concept | Group | Core scope |
|---:|---|---|---|
| 1 | [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory\|Probability, distributions, Bayesian inference, and information theory]] | 01 Foundations | Probability spaces, Bayes' rule, multivariate Gaussians, conjugacy, exponential family, change of variables, MLE/MAP, GMMs/EM, entropy, cross-entropy, and KL divergence. |
| 2 | [[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs\|CNNs, ResNets, normalization, and GNNs]] | 01 Foundations | Translation equivariance and receptive fields, residual gradient highways, BatchNorm vs LayerNorm vs RMSNorm, message-passing GCN/GAT, and over-smoothing. |
| 3 | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization\|Deep learning theory, double descent, and generalization]] | 01 Foundations | Bias–variance breakdown, interpolation threshold, double descent, neural tangent kernel, overparameterization, and generalization theory. |
| 4 | [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute\|Reasoning models, RLVR, GRPO, and test-time compute]] | 01 Foundations | Chain-of-thought, self-consistency, deterministic verifiers, GRPO, clipping/KL/format rewards, distillation, and inference-time scaling. |
| 5 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU architecture, CUDA roofline, and distributed training]] | 05 Production | SIMT/SM execution, coalescing, shared-memory tiling, Roofline and ridge point, kernel fusion, DP/TP/PP/ZeRO, and communication overlap. |

*Table 2: The five new canonical atomic concepts added in Wave 5 (bringing coverage to 43/43).*

| Group | Canonical atoms | Status |
|---|---:|---|
| 01 — Foundations and core models | 11 | Complete |
| 02 — LLM applications and RAG | 6 | Complete |
| 03 — Prompting, agents, and protocols | 9 | Complete |
| 04 — Evaluation, observability, and alignment | 9 | Complete |
| 05 — Production infrastructure and governance | 8 | Complete |
| **Total** | **43** | **43/43 consolidated** |

### New labs, cheat sheets, and comprehensive exam

| Asset | Path | Scope |
|---|---|---|
| Lab pack | [[AI/03_Labs_And_Practice/Math_And_Deep_Learning/01_Math_And_Deep_Learning_6_Labs\|Math and Deep Learning — 6 Labs]] | Gram-Schmidt/SVD compression, PCA/GMM/EM from scratch, reverse-mode autograd, initialization/normalization ablations, double-descent experiment, and DDPM/VAE trainers. |
| Lab pack | [[AI/03_Labs_And_Practice/LLMs_And_Reasoning/01_LLM_And_Reasoning_Model_6_Labs\|LLMs and Reasoning Models — 6 Labs]] | BPE/GPT datasets, causal attention and GPT/KV-cache benchmark, pretraining/sampling, SymPy math verifier, self-consistency/refinement, and pure PyTorch GRPO. |
| Lab pack | [[AI/03_Labs_And_Practice/Agents_And_Systems_Perf/01_AI_Agents_And_Systems_Perf_5_Labs\|AI Agents and Systems Performance — 5 Labs]] | Agent memory, multi-agent patterns, Roofline calculator, kernel fusion benchmark, and disaggregated prefill–decode simulation. |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/Math_And_Deep_Learning_Cheat_Sheet\|Math and Deep Learning Cheat Sheet]] | Formula cards and decision tables for Stages 1–2. |
| Cheat sheet | [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet\|LLM, Reasoning, and Systems Performance Cheat Sheet]] | Formula cards and decision tables for Stages 3A–3B and 7. |
| Practice exam | [[AI/03_Labs_And_Practice/Practice_Exams/GOAT_AI_Comprehensive_Exam_40Q\|Comprehensive AI Mastery — 40-Question Exam]] | 40 closed-book questions across all seven stages (5 per block), hidden solutions, pass bar 32/40, stage-level recovery map, and verified references. |

### Verification and publication

| Step | Outcome |
|---|---|
| Live arXiv verification (2026-12-24) | Every academic citation was verified live against the arXiv API and DOI/venue records, producing the 86+ paper registry used across all notes; no fabricated citations remain. |
| Public-safety and format audit | Automated checks confirmed no private/internal references, no outside-`Learning/` wikilinks or embeds, no unescaped pipes in table wikilinks, valid frontmatter, and the required academic-paper + mastery structure on every note. |
| LiveSync and Learning Garden publication | Staging content was promoted through the LiveSync CLI into CouchDB, the read-only mirror was refreshed, and the `Learning/` tree was published to GitHub Pages after the privacy gate passed. |

## Wave 6 — Iteration 2 Perfection & Frontier Expansion (2026-12-24)

Wave 6 completed the second academic and engineering pass over the entire AI knowledge base. It adds the Stage 1B **Hands-On Classical Machine Learning (Aurélien Géron, Part I)** bridge course, expands every stage with deeper chapters and runnable code, adds seven frontier atomic concepts bringing canonical coverage to 50/50, ships a seventh hands-on lab pack, and clears every Quartz KaTeX strict-mode warning.

### Stage 1B — Hands-On Classical Machine Learning (Géron)

| Course | Path | Study plan | Chapters | Scope |
|---|---|---|---|---|
| **Stage 1B — Classical ML Bridge** | [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On\|Classical_ML_Hands_On]] | [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan\|8-day study plan]] | 6 chapters | Leakage-free pipelines and feature engineering; classification metrics (PR/ROC), thresholds, OvR/OvO, Brier score, Platt scaling and isotonic calibration; linear, Ridge/Lasso/ElasticNet and logistic models with learning curves; CART, bagging/OOB, Random Forests, AdaBoost, GBDT, XGBoost, LightGBM, and SHAP; PCA/kernel PCA, LLE, t-SNE, and UMAP; K-Means, DBSCAN, hierarchical clustering, and GMM anomaly detection. |

*Table 1: The new Stage 1B bridge course, its study plan, chapter count, and scope.*

### Full expansion of Stages 1–7

Stages 1–7 were expanded with 21 new deep chapters (plus the 6-chapter Classical ML bridge) so every course now has a study plan matched to its final chapter count.

| Stage | Course | Final chapters | Study plan | New chapter coverage added in Wave 6 |
|---|---|---:|---|---|
| **1 — Math** | Mathematics for Machine Learning (Deisenroth, Faisal & Ong) | 11 | [[AI/01_Courses/Math_For_ML/00_Study_Plan\|12-day study plan]] | Density estimation with GMMs and EM; support vector machines and kernel methods; Bayesian linear regression and marginal likelihood. |
| **1B — Classical ML** | Hands-On Classical Machine Learning (Aurélien Géron, Part I) | 6 | [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan\|8-day study plan]] | Leakage-free pipelines; PR/ROC and calibration; regularized linear/logistic models; trees/forests/boosting/XGBoost/LightGBM/SHAP; PCA/t-SNE/UMAP; K-Means/DBSCAN/GMM anomalies. |
| **2 — Deep Learning** | Understanding Deep Learning (Simon J.D. Prince) | 16 | [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan\|16-day study plan]] | Residual networks, BatchNorm and modern normalization; normalizing flows and invertible architectures; deep RL (DQN, policy gradients, PPO); why deep learning works, loss landscapes, and AI ethics. |
| **3A — Inside LLMs (1)** | Build a Large Language Model From Scratch (Sebastian Raschka) | 8 | [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan\|10-day study plan]] | Instruction finetuning templates and judge evaluation; LoRA/QLoRA/DoRA from scratch; modern LLM architecture evolution (Llama 3, Qwen3, DeepSeek). |
| **3B — Inside LLMs (2)** | Build a Reasoning Model From Scratch (Sebastian Raschka) | 9 | [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan\|11-day study plan]] | Qwen3 architecture, KV cache, and `torch.compile` deep dive; frontier reasoning with DAPO, Dr. GRPO, budget forcing, and search. |
| **4 — AI Systems** | AI Engineering (Chip Huyen) | 10 | [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan\|12-day study plan]] | Deepened runnable code, worked numerics, production checklists, and verification steps across all ten chapters. |
| **5 — Evals** | Evals for AI Engineers / Agent Evaluation (Shankar & Husain) | 13 | [[AI/01_Courses/Agent_Evaluation/00_Study_Plan\|16-day study plan]] | Deepened runnable code and deterministic verification snippets for error analysis, judge calibration, statistics, harnesses, and improvement loops. |
| **6 — AI Agents** | An Illustrated Guide to AI Agents (Grootendorst & Alammar) | 7 | [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan\|9-day study plan]] | Multimodal understanding and generation agents; the coding LLM agent and sandboxed execution; training, fine-tuning agents, and small language models. |
| **7 — Systems Performance** | AI Systems Performance Engineering (Chris Fregly) | 8 | [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan\|10-day study plan]] | Intra-kernel pipelining, warp specialization, and CUDA Graphs; distributed training, 3D/5D parallelism, and FSDP; dynamic inference, MoE routing, AI kernels, and production checklist. |

*Table 2: Final chapter and study-plan counts across Stages 1–7 plus Stage 1B, with the new chapter coverage added in Wave 6.*

### Frontier atomic concepts — 43 → 50 canonical concepts

Seven new canonical atomic concepts were added to cover frontier architectures, systems, and data practice, bringing total coverage to 50/50 single-source-of-truth atoms.

| # | New atomic concept | Group | Core scope |
|---:|---|---|---|
| 44 | [[AI/02_Atomic_Concepts/01_Foundations/Ensemble_Methods_Gradient_Boosting_And_Feature_Engineering\|Ensemble Methods, Gradient Boosting, and Feature Engineering]] | 01 Foundations | Bagging, CART/random forests, gradient boosting, XGBoost second-order objective, LightGBM, SHAP, UMAP, and leakage-free preprocessing pipelines. |
| 45 | [[AI/02_Atomic_Concepts/01_Foundations/Mixture_Of_Experts_MLA_And_Long_Context_Architectures\|Mixture of Experts, MLA, and Long-Context Architectures]] | 01 Foundations | Sparse MoE routing and load balancing, multi-head latent attention, multi-token prediction, RoPE scaling/YaRN, Ring Attention, and Mamba selective state spaces. |
| 46 | [[AI/02_Atomic_Concepts/01_Foundations/Multimodal_Vision_Audio_And_World_Models\|Multimodal Vision, Audio, and World Models]] | 01 Foundations | Vision transformers, CLIP/SigLIP grounding, audio/speech encoders, vision-language models, and world models for embodied prediction. |
| 47 | [[AI/02_Atomic_Concepts/01_Foundations/Mechanistic_Interpretability_And_Representation_Engineering\|Mechanistic Interpretability and Representation Engineering]] | 01 Foundations | Residual stream, induction heads, superposition, polysemanticity, sparse autoencoders, logit lens, activation patching, and steering. |
| 48 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Distributed_Training_3D_Parallelism_And_ZeRO_FSDP\|Distributed Training, 3D Parallelism, and ZeRO/FSDP]] | 05 Production | Data/tensor/pipeline/context/expert parallelism, ZeRO stages 1–3, FSDP, DualPipe, warp specialization, CUDA Graphs, and communication overlap. |
| 49 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Model_Quantization_Pruning_And_Distillation\|Model Quantization, Pruning, and Distillation]] | 05 Production | INT4/8 grids, GPTQ, AWQ, SmoothQuant, NF4/QLoRA, DoRA, pruning, structured sparsity, and knowledge distillation. |
| 50 | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Synthetic_Data_Pretraining_Corpora_And_Scaling_Laws\|Synthetic Data, Pretraining Corpora, and Scaling Laws]] | 05 Production | FineWeb-style curation, MinHash/LSH deduplication, data mixtures, synthetic-data filtering and model collapse, and compute-optimal scaling laws. |

*Table 3: The seven frontier atomic concepts added in Wave 6, bringing canonical coverage from 43 to 50.*

| Group | Canonical atoms | Status |
|---|---:|---|
| 01 — Foundations and core models | 15 | Complete |
| 02 — LLM applications and RAG | 6 | Complete |
| 03 — Prompting, agents, and protocols | 9 | Complete |
| 04 — Evaluation, observability, and alignment | 9 | Complete |
| 05 — Production infrastructure and governance | 11 | Complete |
| **Total** | **50** | **50/50 consolidated** |

### Deepened runnable code, new lab pack, KaTeX and sources

| Asset or check | Outcome |
|---|---|
| Deepened runnable code | Evals, AI Engineering, and RAG Mastery chapters gained deeper copy-paste-ready Python snippets with deterministic expected outputs and verification assertions. |
| Lab pack | [[AI/03_Labs_And_Practice/Classical_ML_And_Frontier/01_Classical_ML_And_Frontier_AI_6_Labs\|Classical ML & Frontier AI — 6 Hands-On Labs]] adds six NumPy labs covering leakage/PR-vs-ROC/GBDT+SHAP, sparse MoE routing and load balancing, INT4/AWQ/SmoothQuant quantization, 5D parallelism memory and communication, superposition and SAE recovery, and GRPO vs. Dr. GRPO vs. DAPO. |
| Glossary | [[AI/99_Meta/AI_Glossary\|AI Glossary]] expanded from 351 to 400 deduplicated A–Z terms (49 new entries for atoms #44–#50), with zero duplicates and all 351 existing terms preserved verbatim. |
| KaTeX strict mode | 18/18 Quartz KaTeX strict-mode issues fixed across the knowledge base; zero KaTeX warnings remain. |
| Verified sources | Primary and secondary citation registry expanded to 156 live-verified scholarly sources (arXiv API, DOIs, and library records), with Géron's *Hands-On Machine Learning* added as the Stage 1B textbook. |
| Public-safety and link audit | All new notes, diagrams, tables, and glossary entries verified 100% public-safe with escaped pipes, exact resolving wikilinks, and 13/13 courses carrying `00_Study_Plan.md`. |

## History

**2026-12-22:** Phase 1 audit completed with 79 files inventoried, 28 overlap clusters, 8 conflict and rigor groups, 27 external inbound notes, and 34 verified cross-domain targets. Wave 1 pilot completed with 8 consolidated atomic concepts, the master map of content, this changelog, and three templates. Wave 2 completed the remaining 30 atomic concepts and slimmed the six courses (38/38 atoms consolidated). Wave 3 completed course placement in `01_Courses/`, translated the MCP wire-protocol note to English, relocated labs, cheat sheets, exams, and triage into `03_Labs_And_Practice/`, created the 298-term unified `AI_Glossary.md`, created the `AI.md` entry page, and finalized `MOC_AI.md`. Wave 4 remains queued for external backlink updates, remote-locked LiveSync batch push and legacy path removal, mirror refresh, `vault-graph` audit, and Learning Garden publication.

**2026-12-24:** Wave 5 completed the academic paper overhaul and 7-stage book mastery expansion: added Mathematics for Machine Learning, Understanding Deep Learning, Build a Large Language Model From Scratch, Build a Reasoning Model From Scratch, An Illustrated Guide to AI Agents, and Bonus Stage 7 AI Systems Performance Engineering; redid all existing courses and all 43 atomic concepts (adding 5 new atoms) in the visual academic-paper format with verified live-arXiv references; added study plans for AI Platform Engineering, RAG Mastery, and Agents/MCP/SDLC; added 3 lab packs, 2 cheat sheets, and the 40-question comprehensive mastery exam; and prepared the LiveSync and Learning Garden publication.

**2026-12-24:** Wave 6 completed Iteration 2 perfection and frontier expansion: added Stage 1B Hands-On Classical Machine Learning (Géron Part I, 6 chapters and 8-day study plan), expanded Stages 1–7 (+21 new deep chapters; final counts Math 11, UDL 16, Build LLM 8, Build Reasoning 9, Illustrated 7, Systems Performance 8), added seven frontier atomic concepts (43 → 50), deepened runnable code in Evals, AI Engineering, and RAG Mastery, added the Classical ML & Frontier AI 6-Lab Pack (7 lab packs total), expanded the glossary to 400 terms, fixed 18/18 Quartz KaTeX strict-mode issues, and verified 156 scholarly sources.
