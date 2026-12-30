---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Lost in the Middle: How Language Models Use Long Contexts (Liu et al., 2024, TACL)"
  - "FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance (Chen, Zaharia & Zou, 2023/TMLR, arXiv:2305.05176)"
  - "RouteLLM: Learning to Route LLMs with Preference Data (Ong et al., 2025, ICLR, arXiv:2406.18665)"
  - "MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework (Hong et al., 2024, ICLR, arXiv:2308.00352)"
  - "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation (Wu et al., 2024, arXiv:2308.08155)"
  - "Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities (Amdahl, 1967, AFIPS)"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 Context Engineering]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 Persistent Memory and Repo Maps]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 Code Mode vs MCP]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|Multi-Agent Systems and Autonomy]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]"
tags:
  - ai
  - ai-engineering
  - multi-agent
  - model-routing
  - token-economics
  - optimization
  - course
created: 2026-12-30
updated: 2026-12-30
---

# 08 — Multi-Agent Specialist Architecture and Optimization

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Theme: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents#Theme 4 — Multi-agent orchestration and economics|Theme 4 — Multi-agent orchestration and economics]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|07 — Code Mode vs MCP]]

> [!abstract] Abstract
> General-purpose monolithic coding agents suffer from three compounding failure modes as repositories and sessions grow: position-sensitive attention degradation inside bloated context windows [1], cascading hallucinations caused by unstructured free-form reasoning across unrelated domains [4], and severe inference-cost inefficiency when frontier reasoning models execute routine searches, formatting, and mechanical edits [2][3]. This chapter formalizes a lean **Orchestrator + Heterogeneous Specialist Swarm** architecture that separates planning, cost-tiered execution, bounded verification, and scoped persistent memory. Combining formal token-cost and bounded-speedup equations [6] with anonymized empirical benchmarks from a 1,396-run production telemetry trace and controlled three-workload experiments, the chapter codifies six reproducible optimization patterns — cutting recurring rule prompt tax by 64%, reducing worker payload tokens by 54% to 78%, and lowering end-to-end task latency by 32% to 53% without sacrificing accuracy — and provides a stack-agnostic six-step blueprint for replicating the architecture in any environment.

**In one sentence:** A multi-agent specialist architecture keeps a lean frontier orchestrator in charge of contracts and sign-off while routing bounded tasks to isolated, cost-tiered specialists whose context, effort, and verification gates are empirically right-sized.

**If you remember only one thing:** Most multi-agent latency and token waste comes from bloated always-on prompts, full-file bootstrap reads, and over-provisioned reasoning effort — not from spawning sub-agents.

## Prerequisites

- [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 — Context Engineering]] for stateless turn accounting, prompt caching, and attention dilution.
- [[AI/01_Courses/Agents_MCP_And_SDLC/03_Persistent_Memory_And_Repo_Maps|03 — Persistent Memory and Repo Maps]] for progressive disclosure and scoped external memory.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|Multi-Agent Systems and Autonomy]] for coordination failure modes and autonomy boundaries.

> [!info] New to specialist swarms?
> Think of an emergency room rather than a single doctor trying to be surgeon, radiologist, pharmacist, and archivist simultaneously. One triage lead keeps the patient's chart concise, delegates bounded orders to specialists using minimal standardized slips, and signs off only after lab results return. Each specialist sees only the slice of chart required for its job, which keeps decisions fast, sharp, and inexpensive.

```mermaid
flowchart TD
    REQ["User Request"] --> ORCH["Lean Orchestrator (Frontier Model)<br/>Contracts · Slicing · Auth/Secrets · Sign-off"]
    ORCH --> ROUTER{"Cost-Tiered Router<br/>Task Risk & Domain"}
    ROUTER -->|"High-taste / visual / prose"| VISUAL["Visual & Knowledge Pool<br/>[UI] · UI-[QA] · Academic [Docs]<br/>Tiered effort: low / medium / high"]
    ROUTER -->|"High-volume / code / audits"| VOL["Volume Code Pool<br/>[Explorer] · [Backend] · Code-[QA] · Repo-[Docs]<br/>Tiered gateway ladder (T1 → T2 → T3 → T4)"]
    ROUTER -->|"2+ parallel workers only"| SYN["[Synthesizer] Funnel (x1)<br/>Unifies slices & resolves conflicts"]
    VISUAL --> VERIFY["Bounded Verification Funnel<br/>Evidence-required report (<=15 lines)<br/>Adversarial live-runtime QA"]
    VOL --> VERIFY
    SYN --> VERIFY
    VERIFY --> ORCH
    REG["Single-Source Registry + Micro-Profiles<br/>bots.json · swarm caps · 429 throttle"] -.->|"micro-contract (~75 tok)"| VISUAL & VOL & SYN
    MEM[("Scoped Persistent Memory<br/>Keyed by project + role scope")] <-->|"search start / save end"| VISUAL & VOL & SYN
```

*Figure 1: Hero graphical abstract of the Orchestrator + Heterogeneous Specialist Swarm architecture. A lean frontier orchestrator dispatches bounded micro-contracts through a domain- and cost-tiered router into isolated specialists with scoped persistent memory and converges all outputs through a bounded adversarial verification funnel before sign-off [2][3][4][5].*

## 1. Why specialist multi-agent architectures outperform monolithic workers

When a single agent executes repository exploration, architectural planning, code editing, visual styling, documentation, and test verification inside one continuous transcript, the prompt grows monotonically with every tool observation. Because transformer attention is finite and position-sensitive, relevant constraints and prior decisions placed in the middle of long transcripts are recalled less reliably than facts near the start or end — the **U-shaped "lost in the middle" degradation curve** documented by Liu et al. (2024) [1]. Running unrelated sub-tasks inside isolated child contexts resets signal density ($\rho = r / T$) back near 1.0 for every specialized step, keeping both instructions and target slices at the edges of a short window.

Context isolation alone is insufficient if agents converse in unstructured prose. Unconstrained multi-agent dialogue amplifies minor assumptions into **cascading hallucinations**, where one agent's plausible error becomes an unquestioned premise for downstream edits. Hong et al. (2024) demonstrate in *MetaGPT* that encoding human **Standardized Operating Procedures (SOPs)** — strict role boundaries, typed artifact handoffs, and publish-subscribe workspace interfaces — suppresses error compounding far more effectively than open-ended chat [4]. Similarly, Wu et al. (2024) show in *AutoGen* that workflows become reliable and reusable only when agent conversations are programmable compositions mixing LLM reasoning, deterministic tool execution, and explicit human-in-the-loop checkpoints rather than free-form improvisation [5].

In operational terms, a specialist architecture replaces one overloaded loop with four clean invariants:

- **Role isolation:** each specialist owns a single domain (for example, read-only exploration, backend logic, UI/CSS, adversarial QA, documentation, or cross-slice synthesis) and starts with an empty transcript containing only its contract.
- **Typed handoffs:** outputs follow a strict compact schema (status, changed artifacts, concrete evidence, and batched blocking questions) rather than raw logs or conversational prose.
- **Scoped persistent memory:** durable discoveries are indexed externally by both `project` and `role` scope so future sessions retrieve exact prior lessons without carrying them in every prompt.
- **Independent verification:** authors never grade their own work; a separate verification role tests live runtime behavior before the orchestrator signs off.

> [!question]- Think first: If your single-agent session finishes a 3-file bug fix in 10 turns, why might spawning an Explorer, a Coder, and a Synthesizer actually be slower and more expensive than running one bounded specialist?
> **Solution:** Every extra handoff adds serial orchestration overhead, a fresh system prefix, and duplicated summary parsing. When the target files are already known and edits do not overlap, skipping redundant exploration and synthesis hops eliminates coordination cost while still isolating the task from the orchestrator's main context.

## 2. Formal economics of model routing and effort tiering

Treating every sub-task as worthy of a frontier reasoning model wastes both financial budget and shared rate-limit quota. Chen, Zaharia, and Zou (2023/TMLR) formalize cost-aware inference in *FrugalGPT* around three mechanisms: **prompt adaptation** (shortening or specializing prompts to reduce billed input), **LLM approximation** (delegating routine queries to smaller, cheaper models), and **LLM cascades** (trying a low-cost model first and escalating to a stronger tier only when confidence or verification fails) [2]. Ong et al. (2025) extend this framing in *RouteLLM* by training preference-driven routers that estimate whether a strong model meaningfully outperforms a weak model on a given query, exposing a tunable cost-quality threshold rather than hard-coding one model globally [3].

Two compact equations capture the economics of a multi-agent workflow before tuning a single prompt.

> [!note] Formal definition — Recurring session prompt tax
> Over a session of $N_{\text{turns}}$ orchestrator turns and $M$ delegated specialist invocations, total input-side token consumption decomposes into recurring fixed overhead plus per-worker execution payloads:
> $$T_{\text{session}} = N_{\text{turns}} \cdot T_{\text{always-on}} + \sum_{j=1}^{M} \left(T_{\text{boot},j} + T_{\text{io},j} + T_{\text{reason},j}\right)$$

- $N_{\text{turns}}$: number of orchestrator turns in the session (every turn re-sends always-on rules and tool schemas).
- $T_{\text{always-on}}$: static instruction, rule, and schema tokens prepended to every turn.
- $M$: number of delegated specialist executions across the session.
- $T_{\text{boot},j}$: bootstrap tokens read by specialist $j$ (full profile/skill documents vs. a concise inline micro-contract).
- $T_{\text{io},j}$: file-read and command-output tokens ingested by specialist $j$ during tool calls.
- $T_{\text{reason},j}$: reasoning/thinking tokens consumed by specialist $j$ at its configured effort tier (`low`, `medium`, `high`, or `max`).

The equation immediately exposes a leverage asymmetry: shaving $1{,}000$ tokens from $T_{\text{always-on}}$ saves $25{,}000$ tokens in a 25-turn session *even when caching lowers billing price*, because cached tokens still consume context window capacity, rate-limit budgets, and attention bandwidth. Meanwhile, capping $T_{\text{boot},j}$ and $T_{\text{io},j}$ compresses every single worker invocation independently.

Parallelism follows an equally strict bound. Applying Amdahl's Law (1967) [6] with a coordination-and-merge penalty term $c(k)$ yields the effective speedup of running $k$ specialist workers concurrently in a wave:

> [!note] Formal definition — Bounded parallel swarm speedup
> For a task whose parallelizable fraction is $p \in [0,1]$, running $k$ concurrent specialists with coordination, quota-contention, and merge overhead $c(k)$ achieves speedup:
> $$S(k) = \frac{1}{(1-p) + \frac{p}{k} + c(k)}$$

- $p$: fraction of work that splits cleanly into disjoint, independent slices.
- $1 - p$: irreducible serial fraction (planning, contract drafting, final integration, and sign-off).
- $k$: number of concurrent specialists launched in the same wave.
- $c(k)$: growing overhead from conflict resolution, rate-limit throttling (`429`), retry storms, and parent context absorption.

Because $c(k)$ grows super-linearly once concurrent workers compete for shared files or shared API rate limits, empirical speedup peaks in a narrow band — typically $k \in [2, 6]$ total workers per wave, with stricter per-pool ceilings for scarce frontier models and nesting depth bounded to $d \le 2$. Past that knee, adding workers *reduces* throughput through merge conflicts and `429` backoff storms.

> [!question]- Think first: Suppose a task has parallelizable fraction $p = 0.80$ and coordination overhead $c(k) = 0.02 \cdot (k - 1)$. Compute $S(k)$ for $k = 1, 4, 8, 12$ and identify where adding workers stops paying off.
> **Solution:** At $k=1$, $S(1) = 1.00$. At $k=4$, $S(4) = 1 / (0.20 + 0.20 + 0.06) = 2.17$. At $k=8$, $S(8) = 1 / (0.20 + 0.10 + 0.14) = 2.27$. At $k=12$, $S(12) = 1 / (0.20 + 0.067 + 0.22) = 2.05$ — strictly *slower* than 4 workers while consuming 3× the quota. Bounded waves ($k \in [2, 6]$) sit right at the sweet spot.

## 3. Six empirically validated optimization patterns

Telemetry across **1,396 real agent runs** over 14 days revealed a counterintuitive baseline fact: spawning an isolated child worker added only **0.1–1.4 seconds** of process cold-start overhead. Nearly all wasted latency and token burn originated from four controllable prompt-and-routing habits: oversized always-on rule files, workers reading full documentation files at boot, unbounded file reads and shell stdout, and defaulting every task to `high` reasoning effort.

Controlled before-and-after experiments across three representative workloads — a multi-file **web application code audit** (read-only exploration), a **structured Markdown knowledge-base draft** (accuracy-sensitive prose and cross-linking), and a **CSS design-token audit** (visual/layout inspection) — validated six durable optimization patterns:

1. **Always-on rule compression (`−64%` recurring prompt tax):** Moving verbose playbooks, handoff examples, and historical notes out of the global always-on rule file into on-demand skill references cut the primary orchestration rule from `4,187 → 1,499` tokens (`−64.2%` per turn). Across all four active system rules combined, recurring prompt tax dropped from `6,215 → 3,527` tokens/turn (`−43.3%`, saving ~67.2k frontier tokens per 25-turn session), while compressing six specialist profiles cut static profile weight from `5,614 → 2,699` tokens (`−51.9%`).
2. **Micro-contract injection vs. file-read bootstrap (`−52%` to `−78%` worker payload):** For bounded and routine tasks, passing a ~75-token inline micro-contract (owned path, exact constraint, verification command, output cap) eliminated 1–3 wasted bootstrap file reads per child invocation.
3. **Monolith slice-first & capped-stdout guardrails:** Enforcing a `≤300`-line cap on file reads (forcing targeted `rg -n` / `sed -n` line-range slices instead of whole-file dumps) and a `≤40`-line cap on batched shell stdout prevented single noisy tool outputs from dominating $T_{\text{io},j}$ for the remainder of the worker's loop [1].
4. **Effort & model right-sizing (two-pool routing + quality floor):** Routing high-volume code/exploration tasks to a low-cost fast model pool and visual/prose tasks to a higher-taste reasoning pool at matched effort (`low` for audits, `medium` for routine drafting, `high` for complex layouts/academic synthesis) produced dramatic savings. Crucially, testing exposed a **quality floor**: zero/ultra-low reasoning (`none`/`low`) on a fast code model introduced subtle wikilink and alphabetical ordering regressions on structured prose drafts, whereas the higher-taste model at `medium` effort with a short inline cheat-sheet achieved **100% ordering and link accuracy** while cutting latency by 41.1% and tokens by 53.6%.
5. **Small-project fast path:** Skipping the dedicated synthesizer hop when ≤2 non-overlapping specialists run, and skipping the separate explorer hop when ≤2 target files are already known, removes pure coordination latency with zero quality loss.
6. **Batched I/O & quota-safe swarm ceilings:** Batching multi-item commits/syncs (running one sync/index update after a loop of ≥3 writes instead of per-item syncs), enforcing provider-pool concurrency ceilings (for example, ≤5 fast-pool workers, ≤2 scarce-quota workers with ≤1 flagship, nesting depth $d \le 2$), and applying an automatic **50% pool throttle on HTTP `429`** eliminates retry storms and merge blowups.

| Workload (Role) | Baseline (v1.0) | Optimized Winner (v2.0) | Latency Delta | Tool-Call Delta | Token Delta | Quality / Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Always-on primary rule | 4,187 tok/turn | 1,499 tok/turn | — | — | **−64.2% / turn** | Full specs moved to on-demand skill docs |
| Combined 4 always-on rules | 6,215 tok/turn | 3,527 tok/turn | — | — | **−43.3% / turn** | ~67.2k frontier tok saved / 25-turn session |
| 6 specialist profiles | 5,614 tok | 2,699 tok | — | — | **−51.9%** | Zero loss of hard guardrails |
| Web app code audit (`[Explorer]`) | 11.7 s · 12 tools · ~13,510 tok | Fast-pool `fast` + slice: 13.6 s · 8 tools · ~9,222 tok | +16.2% *(0 frontier quota)* | −33.3% | **−31.7%** | Preserves scarce frontier quota |
| Web app code audit (`[Explorer]` alt) | 11.7 s · 12 tools · ~13,510 tok | High-taste `low` + capped: 10.8 s · 4 tools · ~4,529 tok | **−7.7%** | **−66.7%** | **−66.5%** | Best single-run efficiency when quota allows |
| Structured Markdown draft (`[Docs]`) | 19.2 s · 6 tools · ~14,827 tok *(`high`)* | High-taste `medium` + cheat-sheet: 11.3 s · 2 tools · ~6,873 tok | **−41.1%** | **−66.7%** | **−53.6%** | 100% link/order accuracy; beat fast `none`/`low` |
| CSS design-token audit (`[UI]`) | 18.8 s · 16 tools · ~27,174 tok *(`high`)* | High-taste `low` + 1-shot `rg` slice: 8.8 s · 2 tools · ~5,915 tok | **−53.2%** | **−87.5%** | **−78.2%** | Found 3 real design-token defects |
| **Combined 3-task suite** | **49.7 s · 34 tools · ~55,511 tok** | **30.9–33.7 s · 8–14 tools · ~17.3k–22.0k tok** | **−32% to −38%** | **−59% to −76%** | **−60% to −69%** | Full parity or better on every task |

*Table 1: Anonymized controlled benchmarks comparing unoptimized v1.0 baseline defaults against v2.0 optimized routing and slicing rules across static prompt overhead and three live workloads.*

> [!warning] Technical rigor note — Fallback endpoint verification
> Gateway catalogs drift silently between documentation and runtime billing tiers. Always verify every configured fallback model ID with a live capability probe rather than assuming suffix parity (for example, one provider gateway may accept `-fast` while rejecting `-ultrafast` on a token-pass tier, whereas a secondary gateway supports both). Treat unprobed fallback chains as broken until exercised.

> [!question]- Think first: In Table 1, why did the routine Markdown draft remain on the higher-taste model at `medium` effort instead of switching to the cheapest zero-reasoning (`none`) code model?
> **Solution:** Because cost minimization is constrained by a quality floor [2][3]. In controlled testing, `none`/`low` effort on the fast code model introduced subtle cross-link and alphabetical ordering errors that forced manual rework, erasing token savings; `medium` effort with a compact inline cheat-sheet hit 100% accuracy while still cutting latency by 41.1% and tokens by 53.6%.

## 4. Replicating the architecture in any stack

Different environments require different topologies rather than blindly launching six bots for every prompt. Figure 2 maps four common project scales onto their minimal specialist configuration.

```mermaid
flowchart LR
    START["New Scenario / Task"] --> Q{"Task Scale & Domain"}
    Q -->|"Small App (<=2 known files)"| SMALL["Fast Path<br/>1 Specialist (inline micro-contract)<br/>Skip [Explorer] & [Synthesizer]<br/>Live QA check"]
    Q -->|"Large Monorepo (cross-layer)"| MONO["Full Wave (k = 3-5)<br/>Parallel [Explorer] (RO) →<br/>Disjoint [Backend] + [UI] →<br/>[Synthesizer] (x1) → Adversarial [QA]"]
    Q -->|"Knowledge Base / Docs"| KB["Serialized Writer Pipeline<br/>Parallel drafts allowed<br/>Single writer lock (x1)<br/>Batch sync/index for >=3 notes"]
    Q -->|"Research / Data Pipeline"| PIPE["Tiered Fan-Out<br/>Cheap pool scrapes/parses (<=5)<br/>High-taste pool synthesizes (x1)<br/>Automated schema + truth audit"]
```

*Figure 2: Decision tree for adapting the specialist architecture across four workload classes — small single-slice changes, large multi-layer monorepos, serialized knowledge bases, and research/data pipelines.*

Follow this six-step blueprint to reproduce the architecture in any harness, IDE, or agent framework without coupling to a specific vendor:

1. **Create a single-source-of-truth registry (`bots.json`):** Define each specialist's ID, bracket prefix (`[Explorer]`, `[Backend]`, `[UI]`, `[QA]`, `[Docs]`, `[Synthesizer]`), ordered model fallback ladder with explicit option bounds, memory scope, and concurrency limits. Generate human-readable views from this file so docs never drift.
2. **Write ultra-lean micro-profiles (`profiles/*.md`, ~300–500 tokens each):** Restrict each profile to role scope, routing/effort tiers, slice-first rules, hard guardrails, and the `≤15`-line output schema. Move long examples and templates into on-demand skills instead of always-on prompts.
3. **Wire project-and-role-scoped persistent memory:** Partition external memory (for example, SQLite FTS5 or a structured key-value store) by `(project, role_scope)`. Instruct workers to query at start and save only durable, secret-free findings at end.
4. **Enforce quota-safe swarm concurrency caps:** Set one global ceiling (typically `max 6` concurrent workers/wave, sweet spot `2–4`), per-provider pool caps matching actual rate limits, strict nesting depth `d ≤ 2` (banning grandchildren and nested flagship models), and a `429` rule that halves the affected pool for the rest of the wave without retry storms.
5. **Install an evidence-required adversarial QA gate:** Reject bare "done" claims lacking verifiable proof (command output, exit codes, diff/read-back, or live screenshots/DOM assertions). Require an independent QA pass against the live runtime — not unit tests or static mocks alone — checking states, responsive viewports, themes, edge cases, and error paths.
6. **Run a live benchmark loop after every tuning change:** Track static prompt tokens, tool-call count, wall-clock latency, and accuracy across 3–5 fixed workloads reflecting your real telemetry mix. Keep only changes that improve latency or tokens *without* breaching the accuracy floor, and re-probe fallback endpoints whenever gateways update.

> [!tip] Expert corner — Small-project discipline
> The single most common failure when adopting multi-agent orchestration is over-orchestrating small tasks. If a change touches 1–2 lines, stays inline, or needs only a single known file edit, bypass exploration waves and synthesizers entirely. Reserve parallel fan-out for work that is genuinely independent and large enough to amortize $c(k)$.

> [!question]- Think first: If your primary fast-model pool suddenly returns HTTP `429` mid-wave with 4 workers running, what exact two actions prevent a cascade failure?
> **Solution:** First, halve the active concurrency limit for that affected provider pool (down to a minimum of 1) for the remainder of the wave — zero retry storms. Second, route new or blocked tasks down the verified fallback ladder for the rest of the session instead of polling the exhausted tier or dumping bulk work inline onto the orchestrator.

## Key takeaways

- Monolithic agents degrade as transcripts grow because of position-sensitive attention ("lost in the middle") [1] and cross-domain error compounding; role isolation plus SOP-style typed handoffs mitigate both [4][5].
- Recurring `always_on` rule tokens multiply linearly across every orchestrator turn ($N_{\text{turns}} \cdot T_{\text{always-on}}$), making prompt compression the highest-leverage global optimization.
- Empirically, worker process cold-start is negligible (`0.1–1.4 s`); real savings come from micro-contracts, `≤300`-line slice reads, `≤40`-line stdout caps, and tiered effort matching (`−32% to −53%` latency, `−54% to −78%` tokens).
- Amdahl's Law with coordination overhead $c(k)$ predicts a speedup peak around `2–6` concurrent workers per wave [6]; larger fan-outs lose speed to merge conflicts and `429` throttling.
- Always pair cost-tier routing [2][3] with a measured quality floor: zero-reasoning settings can introduce subtle formatting and link regressions that cost more to repair than `medium` effort costs to run.
- Replicate the design on any stack with a single `bots.json` registry, lean micro-profiles, scoped memory, pool concurrency caps, adversarial live-runtime QA, and periodic live benchmarks.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **3/4** cleanly before ticking this skill in [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00_Study_Plan]].

### Question 1

Your team runs a 25-turn coding session where the global always-on rules file grew to 4,500 tokens (including full prompt examples and changelog history). A junior engineer proposes upgrading worker startup scripts to shave 0.5 seconds off spawn time instead of trimming the rules file. Using the session token equation and empirical telemetry findings, diagnose why that proposal misses the bottleneck and quantify the rule-compression gain if you trim the rule to 1,500 tokens.

> [!success]- Show solution
> **Answer:** Trimming the rules file saves $(4{,}500 - 1{,}500) \times 25 = 75{,}000$ input tokens per session (plus lower attention dilution and faster prefill on every turn), whereas spawn cold-start is already only ~0.1–1.4 s total per child.
>
> **Why:** In $T_{\text{session}} = N_{\text{turns}} \cdot T_{\text{always-on}} + \sum (T_{\text{boot},j} + T_{\text{io},j} + T_{\text{reason},j})$, recurring always-on rules are multiplied by every orchestrator turn; optimizing cold-start attacks a negligible constant while leaving the linear tax untouched.

### Question 2

You need to update a 12-chapter Markdown knowledge base that uses a single-writer sync lock, and you also want to audit a 4-file API bug fix in parallel. Design the exact swarm wave configuration: which tasks run concurrently, which are serialized, which hops you skip, and how you protect scarce frontier quota.

> [!success]- Show solution
> **Answer:** Run the API bug fix as a **single bounded specialist** on the fast-model pool (skipping `[Explorer]` because the 4 target files are known or limited, and skipping `[Synthesizer]` because there is only 1 worker), optionally followed by an independent adversarial QA pass. For the 12-chapter knowledge base, you may draft disjoint chapters in parallel (capped at `2` workers), then **serialize all sync writes (`×1`)** inside a single batch loop that triggers **one** sync and **one** search-index update at the end (since `≥3` notes).
>
> **Why:** Respecting the single-writer lock avoids revision conflicts, batching eliminates 11 redundant syncs, and applying the small-project fast path avoids wasted coordination overhead and frontier quota burn.

### Question 3

A cost-cutting proposal routes routine structured documentation updates (with strict alphabetical glossaries and cross-reference links) to the cheapest code model with reasoning disabled (`none`). Explain what failure mode controlled benchmarks reveal about this choice and propose the superior configuration.

> [!success]- Show solution
> **Answer:** Switching structured prose/cross-link tasks to a fast code model at `none`/`low` reasoning introduces subtle link and alphabetical ordering drift, breaking the accuracy floor and creating manual repair work. Keeping the higher-taste model at `medium` effort paired with a concise inline formatting cheat-sheet preserves 100% link and ordering accuracy while still cutting latency (~41%) and tokens (~54%) compared with `high` effort.
>
> **Why:** Effective routing (FrugalGPT / RouteLLM) minimizes cost *subject to* a task-specific quality constraint, not unconditionally.

### Question 4

During a repository audit, an orchestrator spawns 10 parallel read-only workers across one fast-model gateway without nesting caps; 3 workers spawn 2 helpers each, triggering cascading HTTP `429` rate limits and duplicate file scans. Identify the three violated swarm-governance invariants and specify the exact corrected policy.

> [!success]- Show solution
> **Answer:** It violated (1) the **global wave cap** (`max 6` total concurrent workers, sweet spot `2–4`, pool cap `≤5`), (2) the **nesting depth / sub-swarm budget rule** (depth `≤2` only with explicit budget — no unbudgeted spawning or grandchildren), and (3) the **`429` auto-throttle rule** (halve affected pool concurrency to a minimum of 1 for the rest of the wave; zero retry storms).
>
> **Why:** In Amdahl's model with contention overhead $c(k)$, unthrottled fan-out pushes $c(k)$ into super-linear blowup, reducing net throughput below a small disciplined wave while exhausting shared provider quotas.

## References

[1] Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, Percy Liang (2024). *Lost in the Middle: How Language Models Use Long Contexts.* Transactions of the Association for Computational Linguistics (TACL), 12. arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Documents the U-shaped position-sensitive recall degradation in long context windows.

[2] Lingjiao Chen, Matei Zaharia, James Zou (2023/TMLR). *FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance.* Transactions on Machine Learning Research (TMLR). arXiv:2305.05176. https://arxiv.org/abs/2305.05176 — Formalizes prompt adaptation, LLM approximation, and LLM cascades for cost-optimal inference.

[3] Isaac Ong, Amjad Almahairi, Vincent Wu, Wei-Lin Chiang, Tianhao Wu, Joseph E. Gonzalez, M. Waleed Kadous, Ion Stoica (2025). *RouteLLM: Learning to Route LLMs with Preference Data.* ICLR 2025. arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — Trains preference-based routers trading off frontier quality and low-cost model routing.

[4] Sirui Hong, Mingchen Zhuge, Jürgen Schmidhuber et al. (2024). *MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework.* ICLR 2024 (Oral). arXiv:2308.00352. https://arxiv.org/abs/2308.00352 — Shows that SOP-encoded role specialization and structured interfaces curb cascading hallucinations in multi-agent teams.

[5] Qingyun Wu, Gagan Bansal, Jieyu Zhang, Yiran Wu, Beibin Li, Erkang Zhu, Li Jiang, Xiaoyun Zhang, Shaokun Zhang, Jiale Liu, Ahmed Awadallah, Ryen W. White, Doug Burger, Chi Wang (2024). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation.* arXiv:2308.08155. https://arxiv.org/abs/2308.08155 — Introduces programmable multi-agent conversation topologies blending LLMs, tools, and human feedback.

[6] Gene M. Amdahl (1967). *Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities.* Proceedings of the April 18–20, 1967, Spring Joint Computer Conference (AFIPS '67), pp. 483–485. https://doi.org/10.1145/1465482.1465560 — Establishes the serial-fraction bound governing parallel speedup.

**Next chapter:** Return to [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] to review the full eight-chapter track or practice the applied drills in [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]].
