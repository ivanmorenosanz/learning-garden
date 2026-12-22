---
type: meta
domain: AI
level: fundamentals
status: consolidated
sources:
  - "AI knowledge base migration audit (2026-12-22)"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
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
updated: 2026-12-22
---

# AI Engineering Knowledge Base — CHANGELOG

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]]

**In one sentence:** This log records the knowledge-base refactoring in dated waves so every structural decision, merge, and conflict resolution can be traced and reproduced.

**If you remember only one thing:** The refactor moves `Learning/AI/` from overlapping course folders into one Zettelkasten structure with 38 canonical atomic concepts, six sequential courses, and shared labs, while preserving every unique technical detail from the source notes.

## Refactoring status

| Phase | Status | Date | Summary |
|---|---|---|---|
| Phase 1 — Audit | Complete | 2026-12-22 | Full inventory of 79 existing files, overlap and conflict analysis, inbound-link map, and cross-domain target verification. |
| Wave 1 — Pilot | Complete | 2026-12-22 | Master map of content, changelog, three templates, and the 8 highest-overlap atomic concepts consolidated with merged sources and resolved conflicts. |
| Wave 2 — Remaining atoms and slim courses | Complete | 2026-12-22 | All 30 remaining canonical atomic concepts drafted and verified, bringing coverage to 38/38 single-source-of-truth atoms; six courses slimmed and linked into `01_Courses/`. |
| Wave 3 — Practice assets and reference | Complete | 2026-12-22 | All six courses slimmed into `01_Courses/`, the Spanish MCP note translated to English `05_MCP_Client_Server_Wire_Protocol.md`, labs, cheat sheets, exams, and triage relocated to `03_Labs_And_Practice/`, unified `AI_Glossary.md` created, `AI.md` entry page created, and `MOC_AI.md` finalized. |
| Wave 4 — Verification and publication | Queued | — | Update 27 external backlinks, remote-locked LiveSync batch push and legacy path removal, mirror refresh, `vault-graph` audit, and Learning Garden publish. |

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

## History

**2026-12-22:** Phase 1 audit completed with 79 files inventoried, 28 overlap clusters, 8 conflict and rigor groups, 27 external inbound notes, and 34 verified cross-domain targets. Wave 1 pilot completed with 8 consolidated atomic concepts, the master map of content, this changelog, and three templates. Wave 2 completed the remaining 30 atomic concepts and slimmed the six courses (38/38 atoms consolidated). Wave 3 completed course placement in `01_Courses/`, translated the MCP wire-protocol note to English, relocated labs, cheat sheets, exams, and triage into `03_Labs_And_Practice/`, created the 298-term unified `AI_Glossary.md`, created the `AI.md` entry page, and finalized `MOC_AI.md`. Wave 4 remains queued for external backlink updates, remote-locked LiveSync batch push and legacy path removal, mirror refresh, `vault-graph` audit, and Learning Garden publication.
