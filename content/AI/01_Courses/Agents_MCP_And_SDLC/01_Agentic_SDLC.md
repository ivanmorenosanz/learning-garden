---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "SWE-bench: Can Language Models Resolve Real-World GitHub Issues? (Jimenez et al., 2023)"
  - "ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., 2022)"
  - "Reflexion: Language Agents with Verbal Reinforcement Learning (Shinn et al., 2023)"
  - "Cognitive Architectures for Language Agents (Sumers et al., 2023)"
  - "Large Language Model based Multi-Agents: A Survey of Progress and Challenges (Guo et al., 2024)"
  - "Anthropic Engineering, Building Effective Agents"
  - "Grootendorst & Alammar (2025/2026), An Illustrated Guide to AI Agents, O'Reilly Media"
  - "Industry practice note, Reinventing the SDLC around superintelligence (Dec 2026)"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 Context Engineering]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|Illustrated Guide to AI Agents]]"
tags:
  - ai
  - ai-engineering
  - agents
  - sdlc
  - formal-verification
  - testing
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Agentic SDLC

> Up: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents, MCP, and the Agentic SDLC]] · Theme: [[AI/01_Courses/Agents_MCP_And_SDLC/Agents#Theme 1 — Agent-native delivery and context engineering|Theme 1 — Agent-native delivery and context engineering]] · Prev: [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 — Context Engineering]]

> [!abstract] Abstract
> Coding agents write code faster than humans can review it, so bolting autonomous agents onto a line-by-line pull-request process caps organizational throughput at human verification speed. The agent-native software lifecycle instead treats the codebase, static analysis, verification harnesses, formal models, and closed feedback loops as the place where engineering judgment persists, a shift whose empirical basis is visible in SWE-bench, where coding agents are graded by executable repository tests rather than by review of every diff [1]. Because agents learn behavior from the files they read and reasoning traces that interleave action and observation [2], legacy suppressions can become self-reinforcing "viral" examples, and recurring failures must be pushed up an inverted pyramid of constraints rather than patched with prose rules. This chapter defines the five pillars of an agent-native SDLC, evaluates where formal verification earns its cost, and lays out a four-phase rollout grounded in verification evidence and reflexion-style feedback loops [3][4][5].

**In one sentence:** Retrofitting coding agents into a human pull-request process caps throughput at review speed, so the agent-native SDLC moves engineering judgment out of individual comments and into the codebase, constraints, verification harnesses, and small closed feedback loops.

**If you remember only one thing:** Fix recurring agent mistakes as high as possible on the constraint pyramid — in code, types, CI, or verification — because prose rules are advisory and never outrank a codebase the agent reads directly.

## Prerequisites

- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]] for the agent loop and verification concepts this chapter operationalizes [2].
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]] for the complete five-pillar framework, full tool catalog, and economics deep dive.
- Familiarity with pull-request review, CI pipelines, and at least one typed language and test suite.

> [!info] New to the agentic SDLC?
> The legacy software lifecycle was designed around writing code as the scarce resource: review, manual QA, and tribal knowledge all match human typing speed. Imagine a commercial kitchen where the head chef personally inspects every dish before it leaves the pass — that is human line-by-line review. An agent-native kitchen instead writes the standards into recipes, prep stations, station equipment, and tasting checkpoints, so dishes can be produced at ten times the volume while the chef audits evidence and improves the kitchen itself.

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

*Figure 1: Retrofitted versus agent-native software delivery. In the legacy loop a human reads every diff and explains every failure; in the agent-native loop the agent iterates against automated verification and returns an evidence artifact, while the human hardens the environment so the same class of failure cannot recur [1][4].*

## 1. From faster typing to faster verification

The legacy SDLC was shaped around writing code as the scarce resource: code review, manual QA, and tribal knowledge all match human writing speed. When agents write large volumes of code, engineers still read every diff and explain every failure back to the agent, so the agent stays a "brain in a vat" and total throughput stays capped by human verification speed. The target model is a commercial kitchen: the head chef's standards live in recipes, prep stations, and tasting checkpoints, not in personally inspecting every dish.

Benchmarks such as SWE-bench make the shift concrete: an agent receives a real GitHub issue and is scored by whether the repository's own tests pass after its patch, not by whether a reviewer liked the transcript [1]. That makes the test harness, dependency environment, and flake control part of the product rather than background infrastructure. The full model is in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]]; the rest of this chapter focuses on the engineering checklists that make each pillar actionable.

## 2. Pillar 1 — Codebase as memory

An LLM learns house patterns from files it reads. A single legacy suppression (`eslint-disable`, `#[allow(...)]`, `# noqa`, `type: ignore`) looks like an established convention and gets copied into new files, making the anti-pattern look even more standard to the next agent. The repository is a bonsai tree growing at 10x speed: leadership is continuous pruning, not a one-time cleanup [4].

> [!note] Formal definition — Viral convention
> A **viral convention** is a pattern $p$ that appears in the repository $R$ with frequency $f(p)$, such that an agent samples $p$ as an in-context exemplar with probability increasing in $f(p)$. When the agent applies $p$ to bypass a check and commits the result, the frequency updates to $f(p) + 1$, creating positive feedback.

- $p$: the legacy pattern or suppression an agent can imitate.
- $f(p)$: its observed frequency in files the agent reads.
- Positive feedback: each copied instance makes later agents more likely to reproduce it.

Action checklist:

1. Trace every corrected agent PR back to the legacy example that misled it; fix that example before writing another prose rule.
2. Convert recurring taste into a custom lint or type rule, clean historical violations, and enforce the rule in CI with suppressions forbidden.
3. Refactor APIs and types so the wrong path is hard to express.
4. Run a "feature-free week" audit: ask senior engineers which legacy patterns they would delete with zero feature work, then use agents for the cleanup.

> [!tip] Immediate drill — Find what the agent copied
> Pick one recent agent change you fixed by hand. Find the outdated snippet the agent imitated, and remove or refactor that snippet before adding a line to `AGENTS.md`.

The drill is cheap; its point is to replace prose with an edit to the exemplar the agent actually reads.

> [!question]- Think first: Why does adding a longer prose warning to `AGENTS.md` fail to stop agents from copying a legacy `eslint-disable`?
> **Solution:** The codebase is a stronger exemplar than prose: fresh sessions may read the suppression before or instead of the rule, and the rule is advisory while the file is concrete. Remove or refactor the legacy example, then encode the constraint as a lint or type rule so every run is blocked regardless of what the agent reads.

## 3. Pillar 2 — Hands and eyes

Access to tests is only the baseline. Agents need a deterministic verification CLI that seeds state, drives a feature, and captures structured evidence, plus a concise feature navigation map so they do not verify an adjacent feature. Treat verification harnesses as Tier-1 infrastructure.

Before starting a task, specify the evidence artifact that would convince a senior engineer: a video of the repaired flow, a trace or flamegraph showing the latency drop, a fixture diff, or a dashboard snapshot. Required artifact by software type:

| Software type | Required evidence artifact | Why it catches what transcripts miss |
|---|---|---|
| Compiler, parser, CLI, or library | Passing fixture diff, zero regressions, benchmark delta | Proves behavior on inputs instead of plausible explanation |
| Web or mobile app | Video of the repaired flow plus before and after DOM or screenshot diff | Captures rendered state the model cannot reliably infer |
| Backend API | Integration and contract test report, latency and error-rate histogram | Verifies wire contract and performance under load |
| Distributed service | Post-release canary telemetry snapshot plus rollback criteria | Confirms real traffic behavior and defines reversal |
| Infrastructure or automation scripts | Dry-run or plan diff, staging transcript, post-apply state check | Detects destructive drift before production apply |

*Table 1: Evidence artifacts by software type. An agent task is complete only when the requested artifact exists and can be re-run deterministically [1][4].*

A verification CLI turns "it should work" into a reproducible command. For example, a minimal harness script should exit non-zero on failure and print a machine-readable summary:

```bash
#!/usr/bin/env bash
set -euo pipefail
pytest -q tests/contract/test_reload.py
python3 scripts/check_latency.py --fixture tests/fixtures/reload_trace.json --max-p95-ms 120
```

> [!question]- Think first: An agent says it fixed a backend endpoint and pastes a long explanation of the change. What must you require before accepting the task?
> **Solution:** A deterministic evidence artifact — for a backend API, an integration and contract test report plus latency and error-rate histograms generated by the verification CLI. The explanation is a claim; the artifact is a reproducible observation, the same distinction SWE-bench enforces by grading with repository tests [1].

## 4. Pillar 3 — Formal verification, applied selectively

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

*Table 2: Formal verification tool catalog, ordered by modeling style. Select the smallest tool that covers the state space where units tests are blind; proofs are additive to tests, not a replacement.*

**Worked example — reachable states blow up.** Consider a protocol with $n = 3$ processes, each with 2 local bits, and a single boolean lock. The global state space is $2^{n \cdot 2 + 1} = 2^{7} = 128$ states; a model checker exhausts all 128. Adding a fourth process doubles the bits to 9 and yields $2^{9} = 512$ states, while a fifth yields $2^{11} = 2048$. This is why model checking finds rare interleavings that a handful of integration tests never reach, and why bounded model checkers like Kani work in terms of an unrolling bound rather than all executions.

> [!warning] Technical rigor note — Formal verification is additive
> Formal verification does not replace static analysis, lints, or runtime tests. Apply it to state-heavy user flows and intricate algorithms where subtle bugs slip past unit tests; for straightforward CRUD or simple UI code, type systems and runtime checks catch defects at a fraction of the cost. Rendering a TLA+ model as a visual statechart also makes the agent's understanding of product intent reviewable alongside runtime evidence, and every proof still needs maintenance as the product changes.

## 5. Pillar 4 — Inverted pyramid of constraints

Every recurring correction belongs as high on the constraint hierarchy as possible, because prose rules are advisory and fresh agents may never read them. Order from strongest, broadest leverage to weakest:

```mermaid
flowchart TB
    L1["1. Codebase — APIs, architecture, refactoring"] ==> L2["2. Static analysis — lints, types, CI gates"] ==> L3["3. Verification — runtime CLIs, formal models, observability"] ==> L4["4. Prose — AGENTS.md, rules, skills"] ==> L5["5. Human review — one-off comments"]
```

*Figure 2: The inverted pyramid of constraints. Fixes near the top apply to every future agent run; fixes near the bottom are one-off corrections that expire when the session ends [4].*

**Bad:** Appending "never use `eslint-disable`" as the 41st bullet of `AGENTS.md` after three agents copied legacy suppressions.

**Good:** Deleting the legacy suppression, refactoring the underlying call site, and adding a CI lint rule that fails any new suppression comment.

When rule files bloat, declare rule bankruptcy and run ablation tests: enable a rule or skill on a representative task set, run the same tasks without it, and compare. Keep rules with measurable lift, delete rules with zero lift, or promote them into a lint rule, type, or API change.

> [!note] Formal definition — Rule ablation lift
> For a rule $r$, let $S(r)$ be the success rate on a representative task set with the rule enabled and $S(\neg r)$ the success rate with it disabled. The **ablation lift** is
> $$\Delta(r) = S(r) - S(\neg r)$$
> where a rule is kept only when $\Delta(r)$ exceeds the measurement noise of the task set, or is promoted into a stronger constraint layer.

- $S(r)$: measured task success with the rule present.
- $S(\neg r)$: measured task success with the rule removed.
- $\Delta(r)$: incremental contribution attributable to keeping the rule in prose.

> [!question]- Think first: According to the inverted pyramid, what is the strongest and the weakest way to fix a mistake agents keep repeating?
> **Solution:** Strongest is refactoring the codebase or API so the bad pattern is hard or impossible to express, reinforced by a CI lint or type check. Weakest is leaving repeated human review comments or piling contradictory prose rules into `AGENTS.md`. Code and static analysis apply to every agent run even when nobody reads the documentation, while prose is advisory and human review does not persist across fresh sessions.

## 6. Pillar 5 — Graduated closed loops

Do not jump to a hundred autonomous agents on day one. Pick one safe starting shape: either triage-only across the product (reproduce and diagnose, hand structured investigations to engineers) or a full end-to-end loop on a single low-risk internal tool. When the same failure recurs twice, pause feature work briefly to move the fix up the pyramid. Reflexion-style verbal feedback over evaluator signals shows why tight, iterative loops with explicit failure evidence outperform blind retries [3].

The 4-phase rollout checklist:

1. **Phase 0, weeks 1 to 2:** Audit the last ten corrected agent PRs, delete viral suppressions and fix the underlying code, encode the top recurring review comments as hard CI rules, and ablate stale `AGENTS.md` rules.
2. **Phase 1, weeks 2 to 4:** Build one verification CLI and a feature navigation map for the highest-churn feature; test with a fresh agent session and require the evidence artifact up front.
3. **Phase 2, month 2:** Launch a small closed loop, track first-pass verification rate and escaped defect rate, and promote recurring failures up the pyramid.
4. **Phase 3, month 3 and beyond:** Model the top two or three state-heavy components in TLA+ or Alloy or add bounded model checks, expand verified repositories, and schedule pruning sessions.

> [!question]- Think first: What are the two safe ways to start a closed loop before trusting broad autonomy?
> **Solution:** Run agents in triage and reproduction-only mode across the product until diagnosis accuracy is proven, or run a full end-to-end loop on a single low-risk internal tool with dry-run and staging checks. Both limit blast radius while generating the verification evidence and environment hardening needed before expanding to customer-facing repositories.

## 7. Practical application — one-hour repository audit

Run a one-hour audit on a repository where an agent recently made a change you corrected.

```bash
# 1. Find suppression comments that an agent could copy as house style.
rg -n "eslint-disable|# noqa|type: ignore|#\[allow\(" .

# 2. Point an agent at the target file and ask for the exact source snippet
#    it imitated, then delete or refactor that snippet before editing rules.
# 3. Run your test suite and linter after cleanup to confirm no behavior change.
```

A correct result is a shorter list of suppressions, a clear root-cause note naming the misleading example, and one new CI lint or type rule that prevents the pattern from returning. If the only outcome is a new prose rule in `AGENTS.md`, the fix sits at the weakest layer and will likely be ignored by the next fresh agent.

> [!warning] Technical rigor note — Vendor ROI claims and dated pricing
> The 405% three-year ROI, USD 9.6M net present value, under-six-month payback, and roughly 30% productivity lift cited in the source material come from a vendor-commissioned Forrester Total Economic Impact study modeled on 2,500 employees and 300 engineers, using December 2026 pricing (including USD 1.00 per million input tokens, USD 0.20 per million cached input, and USD 2.00 per million output). Treat these as favorable-case benchmarks rather than a forecast for your team, and re-check current pricing and plan tiers before budgeting. The methodology is vendor-agnostic, and the largest hidden costs are typically legacy cleanup, verification harness maintenance, 3x to 10x more CI and sandbox compute, and security governance. Prompt caching remains the biggest direct token lever in verify-and-retry loops, but savings only materialize when the prefix stays stable and the team actually invests in the five pillars.

## Key takeaways

- The agent-native SDLC shifts the bottleneck from writing code to verifying it; human throughput recovers only when judgment moves into constraints and automated checks.
- **Pillar 1:** Treat the codebase as long-term memory — a legacy suppression becomes a viral convention that propagates through every fresh session.
- **Pillar 2:** Require a deterministic verification CLI and a concrete evidence artifact matched to the software type before accepting agent work.
- **Pillar 3:** Formal methods are additive and agent-drafted; apply TLA+, Alloy, Lean, Dafny, Verus, or bounded model checking where reachable-state bugs escape unit tests.
- **Pillar 4:** Fix recurring mistakes as high as possible on the inverted pyramid — code, then static analysis, then verification, then prose, then one-off human review.
- **Pillar 5:** Start with triage-only or a single low-risk closed loop; promote every recurring failure upward instead of trusting broad autonomy on day one.
- Run rule ablation and delete stale prose rules with zero measurable lift; re-measure vendor ROI claims against your own baseline.

## Chapter exam

Pass bar: answer **6 of 8** correctly without peeking, then log your result in [[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|00_Study_Plan]].

### Question 1

Why can one legacy `eslint-disable` comment become more dangerous in an agentic SDLC than in a human-only team?

> [!success]- Show solution
> **Answer:** Agents treat the codebase as in-context memory and lack tribal history, so they copy the suppression whenever a rule blocks them, and each copy makes the anti-pattern look more established to later agents.
>
> **Why:** This is the viral-convention dynamic described in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and Verification]]: the codebase is the strongest constraint layer and bad examples amplify themselves.

### Question 2

Rank the five constraint layers from strongest to weakest leverage for a recurring agent mistake.

> [!success]- Show solution
> **Answer:** 1. Codebase (APIs, architecture, refactoring), 2. static analysis (lints, types, CI gates), 3. verification (runtime CLIs, formal models, observability), 4. prose (`AGENTS.md`, rules, skills), 5. human review (one-off comments).
>
> **Why:** Higher layers apply automatically to every future agent run even when documentation is unread; lower layers depend on someone remembering or reading them.

### Question 3

What is rule ablation, and when should a team delete an instruction from `AGENTS.md`?

> [!success]- Show solution
> **Answer:** Run a representative task set with the rule enabled and disabled and compare outcomes. If removing the rule causes no measurable difference, delete it or promote it into a lint, type, or API constraint.
>
> **Why:** Stale rules consume context tokens and contradict newer instructions; only measured lift justifies keeping them in the prose layer.

### Question 4

A distributed billing workflow has an invariant that no account is ever charged twice, and unit tests pass on all happy paths. Should you add a TLA+ model, and what is the cost trade-off?

> [!success]- Show solution
> **Answer:** Yes: billing is a state-heavy flow where subtle interleavings escape happy-path tests. The model checks invariants across all reachable states, at the cost of authoring and maintaining the specification as the product evolves.
>
> **Why:** Formal methods are additive; they earn their cost on state-heavy protocols and intricate algorithms where unit tests are blind, not on simple CRUD.

### Question 5

A protocol has $n = 4$ processes with 2 local bits each and one shared boolean lock. How many global states must a model checker explore?

> [!success]- Show solution
> **Answer:** $2^{4 \cdot 2 + 1} = 2^{9} = 512$ states.
>
> **Why:** Each bit doubles the state space; adding a process adds 2 bits and multiplies reachable configurations by 4, which is why exhaustive checking is feasible only for carefully scoped models.

### Question 6

What are the two safe ways to start a closed loop before trusting broad autonomy?

> [!success]- Show solution
> **Answer:** Run agents in triage and reproduction-only mode across the product until diagnosis accuracy is proven, or run a full end-to-end loop on a single low-risk internal tool with dry-run and staging checks.
>
> **Why:** Both limit blast radius while generating the verification evidence and environment hardening needed before expanding to customer-facing repositories.

### Question 7

What evidence artifact should an agent produce for a backend API change, and why is a prose explanation insufficient?

> [!success]- Show solution
> **Answer:** An integration and contract test report plus latency and error-rate histograms. A prose explanation is an unverified claim; a reproducible report generated by the verification CLI is an observation that can be re-run and compared.
>
> **Why:** SWE-bench grades coding agents by executable repository tests rather than by narrative, and the same principle applies to every software type [1].

### Question 8

A vendor-commissioned study claims 405% three-year ROI and roughly 30% productivity lift for agentic coding. How should you use those figures in a budget proposal?

> [!success]- Show solution
> **Answer:** Treat them as favorable-case benchmarks, not a forecast. Re-measure against your own baseline and add hidden costs — legacy cleanup, verification harness maintenance, 3x to 10x more CI and sandbox compute, and security governance — then re-check current pricing.
>
> **Why:** Vendor-commissioned models assume a favorable rollout and fixed pricing; the engineering pillars still have to be built before savings materialize.

## References

[1] Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?.* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — Evaluates coding agents on real repository issues using executable tests as verification.

[2] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — Interleaves language-model reasoning traces with tool actions and observations in an agent loop.

[3] Noah Shinn, Federico Cassano, Edward Berman et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* arXiv:2303.11366. https://arxiv.org/abs/2303.11366 — Adds verbal self-reflection over evaluator feedback across agent trials.

[4] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan et al. (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. https://arxiv.org/abs/2309.02427 — Models language agents with working memory, episodic memory, and structured decision cycles.

[5] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media. ISBN 979-8-341-66269-8. — Companion book covering agent memory, tools, protocols, and coding-agent patterns.

**Next chapter:** With the delivery constraints in place, move to [[AI/01_Courses/Agents_MCP_And_SDLC/02_Context_Engineering|02 — Context Engineering]] to budget the token spend and attention that every agent turn consumes.
