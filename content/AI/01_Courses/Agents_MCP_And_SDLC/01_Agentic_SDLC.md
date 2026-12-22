---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Grok Build News — Reinventing the SDLC around superintelligence (14 Dec 2026)"
  - "Grok Pricing and Plans (Dec 2026)"
  - "Forrester Consulting / SpaceX Super Intelligence — The Total Economic Impact of Grok Build (7 Dec 2026)"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]]"
tags:
  - ai
  - ai-engineering
  - agents
  - sdlc
  - formal-verification
  - testing
  - course
created: 2026-12-22
updated: 2026-12-22
---

# 01 Agentic SDLC

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Course Index]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 Context Engineering]]

**In one sentence:** Retrofitting coding agents into a human pull-request process caps throughput at review speed, so the agent-native SDLC moves engineering judgment out of individual comments and into the codebase, constraints, verification harnesses, and small closed feedback loops.

## Chapter objective

By the end of this chapter you will be able to:

- Explain why line-by-line human review bottlenecks autonomous coding agents and what the environment-designer role changes.
- Apply the five pillars of an agent-native SDLC, including the inverted pyramid of constraints and rule ablation.
- Decide when formal verification earns its cost and separate vendor ROI claims from your own measured baseline.
- Plan a graduated four-phase rollout that starts with cleanup and one verified workflow before scaling parallelism.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]] for the agent loop and verification concepts this chapter operationalizes.
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]] for the complete five-pillar framework, full tool catalog, and economics deep dive.
- Familiarity with pull-request review, CI pipelines, and at least one typed language and test suite.

## Guided walkthrough

### From faster typing to faster verification

The legacy SDLC was shaped around writing code as the scarce resource: code review, manual QA, and tribal knowledge all match human writing speed. When agents write large volumes of code, engineers still read every diff and explain every failure back to the agent, so the agent stays a "brain in a vat" and total throughput stays capped by human verification speed. The target model is a commercial kitchen: the head chef's standards live in recipes, prep stations, and tasting checkpoints, not in personally inspecting every dish.

```mermaid
flowchart TB
    subgraph Legacy["Retrofitted human SDLC"]
        L1["Ticket or prompt"] --> L2["Agent writes code"]
        L2 --> L3["Human reads full diff"]
        L3 --> L4["Human runs app and explains failure"]
        L4 -->|"Manual loop"| L2
    end

    subgraph Agentic["Agent-native SDLC"]
        A1["Issue or spec"] --> A2["Agent reads clean codebase"]
        A2 --> A3["Agent implements change"]
        A3 --> A4["Automated runtime or formal verification"]
        A4 -->|"Fails"| A3
        A4 -->|"Passes with artifact"| A5["Evidence artifact"]
        A5 --> A6["Human reviews evidence and hardens environment"]
        A6 -->|"Updates API or CI rule"| A2
    end
```

The full model is in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]]. The rest of this chapter focuses on the engineering checklists that make each pillar actionable.

### Pillar 1 — Codebase as memory

An LLM learns house patterns from files it reads. A single legacy suppression (`eslint-disable`, `#[allow(...)]`, `# noqa`, `type: ignore`) looks like an established convention and gets copied into new files, making the anti-pattern look even more standard to the next agent. The repository is a bonsai tree growing at 10x speed: leadership is continuous pruning, not a one-time cleanup.

Action checklist:

1. Trace every corrected agent PR back to the legacy example that misled it; fix that example before writing another prose rule.
2. Convert recurring taste into a custom lint or type rule, clean historical violations, and enforce the rule in CI with suppressions forbidden.
3. Refactor APIs and types so the wrong path is hard to express.
4. Run a "feature-free week" audit: ask senior engineers which legacy patterns they would delete with zero feature work, then use agents for the cleanup.

> [!tip] Immediate drill — Find what the agent copied
> Pick one recent agent change you fixed by hand. Find the outdated snippet the agent imitated, and remove or refactor that snippet before adding a line to `AGENTS.md`.

### Pillar 2 — Hands and eyes

Access to tests is only the baseline. Agents need a deterministic verification CLI that seeds state, drives a feature, and captures structured evidence, plus a concise feature navigation map so they do not verify an adjacent feature. Treat verification harnesses as Tier-1 infrastructure.

Before starting a task, specify the evidence artifact that would convince a senior engineer: a video of the repaired flow, a trace or flamegraph showing the latency drop, a fixture diff, or a dashboard snapshot. Required artifact by software type:

- Compiler, parser, CLI, or library: passing fixture diff, zero regressions, benchmark delta.
- Web or mobile app: video of the repaired flow plus before and after DOM or screenshot diff.
- Backend API: integration and contract test report, latency and error-rate histogram.
- Distributed service: post-release canary telemetry snapshot plus rollback criteria.
- Infrastructure or automation scripts: dry-run or plan diff, staging transcript, post-apply state check.

### Pillar 3 — Formal verification, applied selectively

Formal methods were historically too slow to author; coding agents invert that cost by drafting models, running checkers, and maintaining proofs. Keep the catalog handy but apply it where unit tests miss subtle bugs.

| Tool or language | Category | What it proves | Best fit |
|---|---|---|---|
| **TLA+** | State-machine model checker | Invariants and liveness across all reachable states | Distributed protocols, billing, auth, workflow state machines |
| **Alloy** | Relational model finder | Structural and relational constraints over bounded graphs | Permissions, RBAC, data schemas, access rules |
| **P** | Async state-machine modeling | Event-driven asynchronous behavior | Message queues, cloud control planes |
| **Lean** | Interactive theorem prover | Logical correctness at every step | Core algorithms, cryptography, consensus logic |
| **Rocq (Coq) / Isabelle** | Proof assistants | Machine-checked correctness proofs | Compilers, kernels, security protocols |
| **Dafny** | Verification-aware language | Pre and post-conditions plus loop invariants | Critical business-logic modules |
| **Verus** | Deductive verifier for Rust | Functional correctness and safety invariants | Storage engines, Rust systems code |
| **Kani / CBMC** | Bounded model checkers | Panics, undefined behavior, assertion failures up to a bound | Parsing, serialization, arithmetic edge cases |

> [!warning] Technical rigor note — Formal verification is additive
> Formal verification does not replace static analysis, lints, or runtime tests. Apply it to state-heavy user flows and intricate algorithms where subtle bugs slip past unit tests; for straightforward CRUD or simple UI code, type systems and runtime checks catch defects at a fraction of the cost. Rendering a TLA+ model as a visual statechart also makes the agent's understanding of product intent reviewable alongside runtime evidence.

### Pillar 4 — Inverted pyramid of constraints

Every recurring correction belongs as high on the constraint hierarchy as possible, because prose rules are advisory and fresh agents may never read them. Order from strongest, broadest leverage to weakest:

```mermaid
flowchart TB
    L1["1. Codebase — APIs, architecture, refactoring"] ==> L2["2. Static analysis — lints, types, CI gates"] ==> L3["3. Verification — runtime CLIs, formal models, observability"] ==> L4["4. Prose — AGENTS.md, rules, skills"] ==> L5["5. Human review — one-off comments"]
```

When rule files bloat, declare rule bankruptcy and run ablation tests: enable a rule or skill on a representative task set, run the same tasks without it, and compare. Keep rules with measurable lift, delete rules with zero lift, or promote them into a lint rule, type, or API change.

### Pillar 5 — Graduated closed loops

Do not jump to a hundred autonomous agents on day one. Pick one safe starting shape: either triage-only across the product (reproduce and diagnose, hand structured investigations to engineers) or a full end-to-end loop on a single low-risk internal tool. When the same failure recurs twice, pause feature work briefly to move the fix up the pyramid.

The 4-phase rollout checklist:

1. **Phase 0, weeks 1 to 2:** Audit the last ten corrected agent PRs, delete viral suppressions and fix the underlying code, encode the top recurring review comments as hard CI rules, and ablate stale `AGENTS.md` rules.
2. **Phase 1, weeks 2 to 4:** Build one verification CLI and a feature navigation map for the highest-churn feature; test with a fresh agent session and require the evidence artifact up front.
3. **Phase 2, month 2:** Launch a small closed loop, track first-pass verification rate and escaped defect rate, and promote recurring failures up the pyramid.
4. **Phase 3, month 3 and beyond:** Model the top two or three state-heavy components in TLA+ or Alloy or add bounded model checks, expand verified repositories, and schedule pruning sessions.

## Practical application

Run a one-hour audit on a repository where an agent recently made a change you corrected.

```bash
# 1. Find suppression comments that an agent could copy as house style.
rg -n "eslint-disable|# noqa|type: ignore|#\[allow\(" .

# 2. Point an agent at the target file and ask for the exact source snippet
#    it imitated, then delete or refactor that snippet before editing rules.
# 3. Run your test suite and linter after cleanup to confirm no behavior change.
```

A correct result is a shorter list of suppressions, a clear root-cause note naming the misleading example, and one new CI lint or type rule that prevents the pattern from returning. If the only outcome is a new prose rule in `AGENTS.md`, the fix sits at the weakest layer and will likely be ignored by the next fresh agent.

## Active recall

**Question 1:** Why can one legacy `eslint-disable` comment become more dangerous in an agentic SDLC than in a human-only team?

> [!info]- Solution
> **Answer:** Agents treat the codebase as in-context memory and lack tribal history, so they copy the suppression whenever a rule blocks them, and each copy makes the anti-pattern look more established to later agents.
>
> **Why:** This is the bonsai-tree dynamic described in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]]: the codebase is the strongest constraint layer and bad examples amplify themselves.

**Question 2:** According to the inverted pyramid, what is the strongest and the weakest way to fix a mistake agents keep repeating?

> [!info]- Solution
> **Answer:** Strongest is refactoring the codebase or API so the bad pattern is hard or impossible to express, reinforced by a CI lint or type check. Weakest is leaving repeated human review comments or piling contradictory prose rules into `AGENTS.md`.
>
> **Why:** Code and static analysis apply to every agent run even when nobody reads the documentation, while prose is advisory and human review does not persist across fresh sessions.

**Question 3:** What is rule ablation and when should a team delete an instruction?

> [!info]- Solution
> **Answer:** Run a representative task set with a rule enabled and disabled and compare outcomes. If removing the rule causes no measurable difference, delete it or promote it into a lint, type, or API constraint.
>
> **Why:** Stale rules consume context tokens and contradict newer instructions; only measured lift justifies keeping them in the prose layer.

**Question 4:** When is formal verification worth adding, and when is it overkill?

> [!info]- Solution
> **Answer:** Worth it for state-heavy flows such as distributed notifications, billing or auth state machines, and intricate core algorithms. Overkill for simple CRUD and product UI where types, lints, and runtime tests already catch defects cheaply.
>
> **Why:** Agents lower authoring cost, but proofs still need maintenance; formal methods are additive and should be layered where ordinary example tests miss reachable-state failures.

**Question 5:** What are the two safe ways to start a closed loop before trusting broad autonomy?

> [!info]- Solution
> **Answer:** Run agents in triage and reproduction-only mode across the product until diagnosis accuracy is proven, or run a full end-to-end loop on a single low-risk internal tool with dry-run and staging checks.
>
> **Why:** Both limit blast radius while generating the verification evidence and environment hardening needed before expanding to customer-facing repositories.

## Further investigation

- Canonical deep dive: [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]].
- Related reliability patterns: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]].
- Same verification and CI gating pattern in infrastructure: [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions Workflows, Runners, and Reusable Pipelines]].

## Technical rigor note

> [!warning] Technical rigor note — Vendor ROI claims and dated pricing
> The 405% three-year ROI, $9.6M net present value, under-six-month payback, and roughly 30% productivity lift cited in the source material come from a vendor-commissioned Forrester Total Economic Impact study modeled on 2,500 employees and 300 engineers, using December 2026 Grok Build pricing (including $1.00 per million input tokens, $0.20 per million cached input, and $2.00 per million output). Treat these as favorable-case benchmarks rather than a forecast for your team, and re-check current pricing and plan tiers before budgeting. The methodology is vendor-agnostic, and the largest hidden costs are typically legacy cleanup, verification harness maintenance, 3x to 10x more CI and sandbox compute, and security governance. Prompt caching remains the biggest direct token lever in verify-and-retry loops, but savings only materialize when the prefix stays stable and the team actually invests in the five pillars.
