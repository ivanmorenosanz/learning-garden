---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 10–11"
  - "Shankar et al. (2024) — Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences"
  - "Zheng et al. (2023) — Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "DocWrangler (2024)"
  - "Nielsen, Usability Heuristics"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - human-review
  - trace-eda
  - clustering
created: 2026-12-22
updated: 2026-12-24
---

# 04 — Human review interfaces and trace data analysis

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]] · Next: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]]

> [!abstract] Abstract
> Human review turns raw production traces into confirmed failure modes and calibrated evaluators, but only when a custom, fast review interface and disciplined sampling and exploratory analysis let reviewers inspect enough of the right traces [1]. Spreadsheets force reviewers to mentally reconstruct tool calls, retrieved context, and rendered outputs, whereas a layout following the reviewer's reasoning order can cut review time from minutes to seconds [1]. This chapter synthesizes interface design from usability heuristics and EvalGen, whose user study revealed criteria drift among human annotators and motivated editable labels, live rubric building, and disagreement-based prioritization [1][2]. It then formalizes blended sampling, cluster confirmation as hypothesis testing, validation thresholds for automated feature extraction, and controlled one-variable verification of causal claims [1][3].

**In one sentence:** Human review turns raw production traces into confirmed failure modes and calibrated evaluators only when a custom, fast review interface and disciplined sampling and EDA practice let you inspect enough of the right traces.

**If you remember only one thing:** Treat every cluster, correlation, chart, and AI-generated explanation as a hypothesis until you read the underlying traces and confirm that a testable criterion holds for 70–80% of a 20-trace sample.

> [!info] New to trace review and EDA?
> Imagine you are a restaurant inspector who gets handed a thick spreadsheet of receipts instead of walking through the kitchen. You would spend your whole day decoding columns without ever seeing the burnt pan or the rushing cook. A custom review interface walks you through the kitchen in the order a cook works: order ticket at the top, pantry items pulled in the middle, plated dish at the end. Exploratory data analysis is how you decide which kitchens to visit next: start with complaints, ambiguous inspections, and a random sample, then verify each suspected problem by standing in the kitchen and checking it is really there.

```mermaid
flowchart LR
    T["Raw production traces<br/>JSONL tool logs and outputs"] --> Q1["Failure-driven queue<br/>thumbs-down, guardrail trips, retries"]
    T --> Q2["Uncertainty queue<br/>judge disagreement, borderline scores"]
    T --> Q3["Random queue<br/>unbiased population baseline"]
    Q1 --> D["Deduplicate and merge queues<br/>blended sampling"]
    Q2 --> D
    Q3 --> D
    D --> UI["Custom review interface<br/>full trace, collapsibles, shortcuts, tags"]
    UI --> EDA["Trace EDA<br/>clustering, distributions, outliers"]
    EDA --> CONF["Confirm 20 traces, testable criterion, 70-80%"]
    CONF --> TAX["Failure taxonomy + golden set"]
```

*Figure 1: From raw traces to confirmed failure modes. Blended sampling feeds a fast custom review interface, and EDA hypotheses are only promoted to taxonomy after trace-level confirmation.*

## 1. Why spreadsheets fail and what interface features work

Automated evaluators handle most monitoring, but humans must regularly review a sample of traces to catch evaluator blind spots and recalibrate criteria as understanding evolves [1]. Spreadsheets are the default yet traces do not fit rows and columns: a single real estate trace with three tool calls, six retrieved listings, and a two-paragraph email becomes one row where the email overflows a cell, tool calls are a JSON blob, and judging correctness takes three acts of mental reconstruction. A custom interface lays the trace out in the order a reviewer thinks: user query at top, collapsible tool panels with formatted arguments and returns, the email rendered like a real email, and a sidebar with persona and retrieved listings. The same review drops from five minutes to about 30 seconds.

The canonical observability and review-interface context lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]. EvalGen further showed that reviewers themselves refine what correctness means during annotation — **criteria drift** — so the interface must let them revise earlier labels and build rubrics live [1][2].

> [!note] Formal definition — Criteria drift in annotation
> Suppose a reviewer's judgment on trace $x$ at time $t$ is $y_t(x) \in \{0,1\}$ driven by rubric version $r_t$. Across annotation rounds, total label disagreement decomposes as
>
> $$D_{\text{total}} = \underbrace{D_{\text{between}}\big(y(x)\mid r_T\big)}_{\text{genuine ambiguity}} + \underbrace{\mathbb{E}\big[\mathbb{1}[y_t(x) \ne y_T(x)]\big]}_{\text{criteria drift}},$$
>
> where $T$ is the final review round.
>
> - $r_t$: the rubric or definition of correct in force at round $t$.
> - $y_T$: the reviewer's final judgment after refinement.
> - $D_{\text{between}}$: irreducible ambiguity among reviewers under the final rubric.
> - The second term vanishes only if the interface allows retroactive label edits and re-review; without it, stale early labels silently corrupt the dataset.

### Interface elements, shortcuts, and case studies

A review interface must show the full trace (input, output, intermediate reasoning, tool calls, retrievals) while collapsing secondary sections by default [1]. Collect binary Pass/Fail or thumbs, structured failure tags drawn from your taxonomy, and open notes. Apply Nielsen's heuristics deliberately: visibility of status, match to real-world terms, user control (Next/Previous, undo, editable notes), consistency, error prevention (require a rationale or tag on Fail), recognition over recall (show failure modes), flexibility and efficiency (shortcuts), and minimalist design.

**Keyboard shortcuts are the single highest-leverage speed feature.** Pressing `N` for Next, `F` for Fail, and `T` for Tone Mismatch works two to three times faster than clicking menus; add a minimal set (Next, Pass, Fail, Defer) before investing in clustering, dashboards, or rich annotation [1]. Other wins: progressive disclosure (detailed tagging only after a Fail), quick-select feedback templates, a prominent Defer button so uncertain guesses do not pollute the dataset, inline metadata (segment, agent version, automated eval results), filtering, batch/bulk actions, and progress grouped by dimension.

*Table 1: Highest-ROI review interface features ranked by impact.*

| Feature | Implementation | Primary benefit | Priority |
|---|---|---|---|
| Trace-ordered layout | Query → tool calls (collapsible) → rendered output → sidebar context | Eliminates mental reconstruction | First |
| Keyboard shortcuts | Minimal set: Next, Pass, Fail, Defer | 2–3× faster review loop | First |
| Editable past labels | Re-open and correct prior judgments | Handles criteria drift | First |
| Progressive disclosure | Detailed tags only after Fail | Prevents tag clutter | High |
| Defer button | Prominent exit for uncertain traces | Keeps dataset clean | High |
| Inline metadata | Segment, version, automated score | Enables slices without leaving trace | High |
| Failure taxonomy shortcuts | Quick-select tags | Consistent labels across reviewers | Medium |
| Cluster and bulk tagging | Multi-cluster membership, batch action | Scales review as volume grows | Later |
| Live rubric builder | EvalGen-style evolving criteria | Captures criteria drift explicitly | Medium–high |

*Table 2: Nielsen usability heuristics mapped to trace review design.*

| Heuristic | Trace review application |
|---|---|
| Visibility of system status | Show progress, queue position, saved state |
| Match to real-world terms | Render emails as emails, listings as cards |
| User control and freedom | Next/Previous, undo, editable notes and past labels |
| Consistency and standards | Same layout and shortcut keys across agent types |
| Error prevention | Require rationale or failure tag before recording Fail |
| Recognition over recall | Show failure-mode list instead of asking to type from memory |
| Flexibility and efficiency | Keyboard shortcuts, quick-select templates, bulk actions |
| Minimalist design | Collapse secondary sections by default; progressive disclosure |

The real estate email review evolves through three stages: (1) spreadsheet with truncated query, raw JSON, and running comments; (2) simple custom UI with separated input/persona/email, Good/Bad buttons, and navigation; (3) advanced cluster and bulk-tag UI showing tool calls and retrieved context, structured failure tags, inline highlighting, cluster grouping (a trace can belong to multiple clusters, so counts can exceed total traces), and metadata [1]. For agentic systems, surface operational signals: number and order of tool calls, retrieval results and their ranks, token counts, cost per trace, and latency breakdowns by step.

Two research tools illustrate the pattern. **EvalGen** (v2 in ChainForge) shows one output at a time with binary thumbs, comments, editable past labels, a live rubric builder, and disagreement-based prioritization (uncertainty sampling); its user study surfaced **criteria drift** among human reviewers themselves — annotators refined what correctness meant, revised prior judgments, and added failure categories midstream — so interfaces must let reviewers revise earlier labels [2]. **DocWrangler** is a document-processing IDE showing original document, generated output, and producing prompt side by side, encouraging quick free-form open-coding notes and suggesting improved prompts from accumulated comments.

> [!question]- Think first: Your reviewers use a spreadsheet that shows only a truncated query and a raw JSON blob of tool calls. You can add exactly one interface improvement this week. What do you add first, and why?
> **Solution:** Add keyboard shortcuts for the minimal loop (Next, Pass, Fail, Defer) together with a layout that separates input, tool calls in collapsible panels, and rendered final output. Shortcuts are the highest-leverage speed feature and can double throughput, while removing mental reconstruction makes each trace reviewable in seconds instead of minutes. Richer tagging, clustering, and analytics come later, after reviewers can process enough traces to discover patterns.

## 2. Sampling strategies for human review

Random sampling gives an unbiased quality estimate, uncertainty sampling focuses on ambiguous cases, and failure-driven sampling targets known-bad cases fastest [1]. Blend all three; a reasonable start is **50% failure-driven, 30% uncertainty, 20% random**. When failures are rare (below ~5%), shift toward random and uncertainty; when failures are common (above ~20%), shift toward failure-driven. **Never drop the random portion** — it is the only unbiased estimate of overall quality. Uncertainty sampling measures disagreement between evaluators, so include at least one rule-based evaluator; three similar LLM judges disagree on the same cases and leave whole categories unsampled.

*Table 3: Trace sampling strategies and their trade-offs.*

| Strategy | How it selects | Strength | Blind spot |
|---|---|---|---|
| Random sampling | Uniformly at random from live traffic | Unbiased estimate of overall quality; only true population baseline | Misses rare failures; spends time confirming good outputs |
| Uncertainty sampling | Automated evaluators disagree, score borderline, or flip across runs | Targets ambiguous cases that tighten criteria | Only as diverse as the evaluator pool is uncorrelated |
| Failure-driven sampling | Error signals, thumbs-down, guardrail trips, high retries, failed checks | Fastest route to known-bad cases and full failure arcs | High precision, low recall; catches only what signals look for |

> [!note] Formal definition — Blended sampling weights
> With failure-driven, uncertainty, and random queues of sizes $n_f, n_u, n_r$ and target blend $(w_f, w_u, w_r)$ summing to 1, allocate
>
> $$n_j = \min\!\left(\text{round}(N w_j),\; |Q_j|\right), \qquad N = \sum_{j \in \{f,u,r\}} n_j,$$
>
> and redistribute any shortfall from an exhausted queue into the remaining queues while **never letting** $n_r = 0$.
>
> - $Q_j$: candidate trace pool for strategy $j$.
> - $w_f = 0.50, w_u = 0.30, w_r = 0.20$: default starting blend.
> - When the observed failure rate $p < 0.05$, reduce $w_f$; when $p > 0.20$, raise $w_f$.
> - The random floor $n_r > 0$ preserves the only unbiased quality baseline.

The nominal weights assume every queue has enough candidates, which production traffic rarely guarantees.

> [!warning] Technical rigor note
> Queue sizes are rarely balanced: a failure-driven queue may contain 10 traces while the uncertainty queue is empty. Redistributing the shortfall into the random queue is the safest default, because filling from another biased queue hides the imbalance. Also deduplicate across queues — a single severe failure often appears in all three — so the same trace is not reviewed and counted twice, and document the realized blend beside the report since it will differ from the nominal weights.

## 3. Exploratory data analysis for traces

EDA generates hypotheses before confirmatory work. **Clustering** groups traces by metadata or semantic similarity (for example embed → UMAP → HDBSCAN or k-means → LLM cluster summaries) [1]. Finding nothing is information: if clusters only show categories you already knew, the variation you care about is not the dominant axis.

The **iron rule: a cluster is not a failure mode.** Cluster boundaries are arbitrary and a cluster labeled "tone mismatch" may really be missing information. Confirm a candidate failure mode by (1) reading **20 traces** from the cluster carefully, (2) defining a **testable criterion** (for example "the agent misinterprets a neighborhood name as a city name"), and (3) checking whether the criterion holds for **70–80%** of the traces. If yes, add it to the taxonomy; if not, split or re-examine [1].

Other EDA techniques: plot distributions and box plots (bimodal distributions often mix two user groups or failure modes); cross-tabulate metadata (persona, agent version, time of day, session length) against thumbs-down rate; filter and read 20 traces back to back; and hunt outliers with `Q1 − 1.5 × IQR` and `Q3 + 1.5 × IQR` (robust to skew) or a top/bottom 1% percentile cut.

```mermaid
flowchart TD
    START["Candidate cluster from EDA"] --> READ["Read 20 traces carefully"]
    READ --> CRIT["Define testable criterion, e.g.<br/>agent interprets neighborhood name as city"]
    CRIT --> CHECK{"Criterion holds for<br/>70-80% of traces?"}
    CHECK -->|"yes"| ADD["Confirm failure mode:<br/>add to taxonomy + golden set"]
    CHECK -->|"no"| SPLIT["Split or re-cluster;<br/>re-examine hypothesis"]
    SPLIT --> READ
```

*Figure 2: The cluster-to-failure-mode confirmation protocol. A cluster label alone is never evidence; a trace-level testable criterion at the 70–80% threshold is.*

```python
import numpy as np

def iqr_outliers(values: list[float]) -> tuple[list[float], float, float]:
    """Robust outlier fences for skewed latency/cost distributions."""
    q1, q3 = np.percentile(values, [25, 75])
    iqr = q3 - q1
    lo, hi = q1 - 1.5 * iqr, q3 + 1.5 * iqr
    return [v for v in values if v < lo or v > hi], lo, hi

def confirm_cluster(trace_labels, criterion_fn, n=20, threshold=0.75):
    """Read n traces; confirm only if testable criterion holds >= threshold."""
    sample = trace_labels[:n]
    hits = sum(1 for t in sample if criterion_fn(t))
    rate = hits / len(sample)
    return {"confirmed": rate >= threshold, "rate": rate,
            "action": "add to taxonomy" if rate >= threshold else "split/re-cluster"}
```

> [!question]- Think first: A cluster is labeled "Tone Mismatch," but when you read 20 traces only 9 fit that description; the rest split into missing budget figures and wrong recipient names. What do you do next, and why not record "Tone Mismatch" as a confirmed failure mode?
> **Solution:** Do not confirm it, because the testable criterion holds for only 9 of 20 traces, well below the 70–80% threshold. The cluster is too heterogeneous: split or re-cluster it, define separate criteria for the missing-budget and wrong-recipient groups, and re-read samples until each criterion holds for 70–80% of its slice. Treating an arbitrary cluster label as ground truth creates phantom failure modes and sends improvement effort toward the wrong fix.

## 4. Validating automation and AI-assistant claims

If you use an LLM to extract features for clustering (failure type, whether a tour was booked), validate on a manually labeled set. **If LLM extraction accuracy is below 90%, clusters built on those features are unreliable** — fall back to rule-based extraction or manual labeling [1]. Semantic search expands a spotted failure to the full population, but **embedding similarity is not functional similarity**: traces may be near because they share topic words while the failure is narrower. Check precision and recall against a labeled set, adjust the threshold, or extract application-specific features and embed those instead.

*Table 4: Trust thresholds and validation steps for automated analysis.*

| Component | Validation standard | Value / threshold | Failure fallback |
|---|---|---|---|
| LLM feature extraction | Accuracy on manually labeled set | ≥ 90% before trusting clusters | Rule-based extraction or manual labels |
| Semantic search | Precision and recall on labeled set | High precision on known failures | Adjust threshold; embed app-specific features |
| Causal claim | Controlled one-variable change | Failure rate drops on golden set | Reject hypothesis; stratify confounders |
| Cluster label | 20-trace read with testable criterion | Criterion holds 70–80% | Split or re-cluster |

AI coding assistants excel as EDA scratchpads: load JSONL traces, ask for many charts at once (turns histogram split by segment, thumbs-down rate by session length/version/time), then read the traces behind the interesting breakdown. Do not ask the assistant **why** traces are failing — it produces a plausible, confident, possibly wrong explanation. Ask it to find, summarize, search, or plot. Verify any causal claim with a **controlled one-variable change** (modify one prompt, tool, or parameter) and compare failure rates on a golden set before and after [1]. Stratify for confounders such as query complexity. LLM judges used to scale review likewise require calibration on human labels, echoing the judge-bias findings of LLM-as-a-judge studies [3].

```python
def controlled_change_test(agent_factory, golden_set, failure_metric, change_fn):
    """One-variable causal test: compare failure rate before/after a single change."""
    baseline = run_eval(agent_factory(), golden_set, failure_metric)
    changed = run_eval(change_fn(agent_factory()), golden_set, failure_metric)
    delta = changed - baseline
    return {"baseline": baseline, "changed": changed, "delta": delta,
            "confirmed": delta < 0}  # lower failure rate confirms hypothesis
```

> [!question]- Think first: An AI coding assistant says failures rise because the agent is "confused by long tool outputs." It writes a convincing paragraph but no controlled test. What evidence turns this into a confirmed cause?
> **Solution:** Change one variable at a time, such as summarizing or truncating tool outputs or adding a summarization step, then rerun the same held-out traces or golden set and compare the relevant failure rate before and after. A drop tied to the controlled change confirms the hypothesis; a flat rate rejects it no matter how convincing the narrative sounded. LLM explanations are plausible hypotheses, and only controlled comparisons against reliable measurements distinguish causes from stories.

## 5. Worked scenario: blended sampling and outlier triage

A batch of production traces is sampled into three queues: failure-driven (thumbs-down, guardrail trips, retries), uncertainty (rule-based check disagrees with an LLM judge), and random. Deduplicate so no trace is selected twice, even when a queue is short. Plot latency and flag traces above `Q3 + 1.5 × IQR`; in a long-tailed distribution the two longest tool-heavy traces surface as outliers, and reading them reveals repeated loop behavior. Every candidate cluster then goes through the 20-trace, 70–80% confirmation protocol before entering the taxonomy and golden set.

```mermaid
flowchart LR
    TR["Production traces"] --> BLEND["Blended sampling<br/>50% failure-driven / 30% uncertainty / 20% random"]
    BLEND --> DEDUP["Deduplicate queues"]
    DEDUP --> DIST["Plot distributions, box plots,<br/>IQR outlier fences"]
    DIST --> SLICE["Cross-tab metadata:<br/>persona, version, session length"]
    SLICE --> CLUST["Clustering: embed -> UMAP -> HDBSCAN"]
    CLUST --> CONFIRM["20-trace + 70-80% criterion check"]
    CONFIRM --> TAX["Taxonomy + golden set"]
```

*Figure 3: End-to-end trace EDA pipeline. Outlier reads, metadata slices, and cluster confirmation all converge on a shared taxonomy that drives the golden regression dataset.*

## Key takeaways

- Spreadsheets force reviewers to reconstruct tool calls, retrievals, and final output in their heads; a custom interface that renders the full trace in review order cuts minutes to seconds.
- Show the full trace with collapsible sections, binary Pass/Fail plus structured failure tags and open notes, and let reviewers revise past labels so criteria drift does not silently corrupt the dataset.
- Keyboard shortcuts are the highest-leverage review feature; add Next, Pass, Fail, and Defer before investing in clustering, analytics, or advanced tagging.
- Apply Nielsen's usability heuristics: status visibility, user control, error prevention, recognition over recall, progressive disclosure, minimalist layout.
- EvalGen demonstrates one-at-a-time review, thumbs, live rubric builder, past-label editing, disagreement routing, and criteria drift; DocWrangler demonstrates side-by-side document/output/prompt review with open coding.
- Blend trace sampling at 50% failure-driven, 30% uncertainty, 20% random; adjust toward random and uncertainty as failure rates drop, never removing the random baseline.
- Uncertainty sampling depends on an uncorrelated evaluator pool; include at least one rule-based evaluator.
- Treat clustering, charts, and correlations as hypotheses only. Confirm by reading 20 traces and checking a testable criterion holds for 70–80% of the cluster.
- Use IQR fence rules or percentile cuts for outliers; validate LLM feature extraction to at least 90% accuracy before trusting clusters; embedding similarity is not functional similarity.
- Use AI coding assistants to find, summarize, search, and plot, but verify causal explanations with controlled one-variable changes; stratify for confounders.

## Chapter exam

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]].

### Question 1

A teammate exports production logs into Google Sheets and complains that reviewing one email trace takes five minutes. Explain the structural problem and list the four elements a custom review interface should show for this case.

> [!success]- Show solution
> **Answer:** The spreadsheet flattens a complex trace into rows and columns, forcing mental reconstruction of the query, three tool calls, six retrieved listings, and a two-paragraph email. A custom interface should show the user query, intermediate steps such as tool calls and retrieved context in collapsible panels with readable formatting, the final email rendered with client name, subject, and body, and sidebar context such as the client persona and listings. Add binary Pass/Fail with structured failure tags and open notes.
>
> **Why:** Layout that matches the reviewer's reasoning process eliminates reconstruction time and makes correctness judgments consistent.

### Question 2

You have limited engineering time to improve review throughput. Why should keyboard shortcuts come before clustering, dashboards, or rich annotation, and what minimal shortcut set do you add?

> [!success]- Show solution
> **Answer:** Keyboard shortcuts are the single highest-leverage speed feature; pressing `N` for Next, `F` for Fail, and `T` for Tone Mismatch moves two to three times faster than clicking, and even a minimal set of Next, Pass, Fail, and Defer can double throughput. More traces reviewed means more chance to discover subtle failure modes and better criteria calibration. Add that minimal set before investing in any other enhancement.
>
> **Why:** Review quality is limited by how many traces reviewers can process; shortcuts multiply volume immediately at very low build cost.

### Question 3

Your team starts with a 50% failure-driven, 30% uncertainty, and 20% random review blend. Product quality improves until known failures occur in fewer than 5% of traces. How do you adjust the blend, and why must you keep the random portion?

> [!success]- Show solution
> **Answer:** Shift weight toward random and uncertainty sampling because failure-driven queues exhaust quickly once known failures are rare. Keep the random portion because it is the only unbiased estimate of overall quality; without it, sessions overrepresent edge cases and produce a misleadingly pessimistic picture. Reviewers must also see a random sample of traces that passed all automated checks, since evaluators have blind spots on cases they rated fine.
>
> **Why:** Failure-driven and uncertainty sampling are targeted and biased by design, so only random sampling calibrates the overall quality picture.

### Question 4

A team's uncertainty sampling uses three LLM judges with nearly identical prompts. They keep surfacing the same borderline cases while a whole category of failures stays unsampled. What is the cause and fix?

> [!success]- Show solution
> **Answer:** The evaluator pool is highly correlated, so uncertainty sampling is only as diverse as the evaluator pool is uncorrelated. Similar LLM judges agree and disagree on the same traces, leaving other failure categories invisible. Add at least one rule-based evaluator or a differently designed evaluator to the pool, or combine code-based and LLM-judge checks so disagreement captures broader uncertainty.
>
> **Why:** Disagreement only reveals uncertainty when evaluators fail in different ways; correlated judges collapse the space of surfaced traces.

### Question 5

EDA clustering surfaces a group labeled "Location Ambiguity." Describe the protocol you use before adding this label to the failure taxonomy, including sample size and confirmation threshold.

> [!success]- Show solution
> **Answer:** Treat the cluster as a hypothesis, read 20 traces from it carefully, and define a testable criterion such as "the agent misinterprets a neighborhood name as a city name." Check whether the criterion holds for 70–80% of the traces. If it holds, confirm it as a failure mode and add it to the taxonomy and golden set; if not, the cluster is too heterogeneous, so split it or re-examine the hypothesis.
>
> **Why:** Cluster boundaries are arbitrary and cluster labels are not ground truth, so confirmation by reading traces prevents phantom or merged failure modes from entering measurement.

### Question 6

Your traces show a long-tailed latency distribution, and you use an LLM to extract failure-type features for clustering. How do you identify latency outliers, and what accuracy bar must the LLM extraction clear before you trust its clusters?

> [!success]- Show solution
> **Answer:** For latency, compute `Q1`, `Q3`, and `IQR = Q3 - Q1`, then flag traces below `Q1 - 1.5 × IQR` or above `Q3 + 1.5 × IQR`; IQR fences are robust to skew, or you can use a top-1%/bottom-1% percentile cut for a fixed reading list. For LLM feature extraction, label a small validation set manually and check accuracy; if it is below 90%, clusters built on those features are unreliable and you should fall back to rule-based extraction or manual labeling for the most important features.
>
> **Why:** Outliers and automated features both direct limited human attention, so unreliable extraction or mean-based thresholds waste review time or hide real anomalies.

### Question 7

You find one apologetic email trace and want more like it, while an AI coding assistant offers a confident causal explanation for the failure. What are the pitfalls of semantic search and the assistant's explanation, and how do you verify both?

> [!success]- Show solution
> **Answer:** Embedding similarity is not functional similarity: traces can be close in embedding space because they share topic words while the real failure is narrower, so check precision and recall against a small labeled set, adjust the threshold or embedding model, or extract application-specific features and embed those. For the assistant's causal claim, treat it as a hypothesis rather than a conclusion; verify by changing one variable such as the prompt, tool, or parameter and comparing the relevant failure rate on a golden set before and after. Also stratify for confounders such as query complexity and keep a random sample in every analysis session.
>
> **Why:** Semantic neighbors and plausible narratives can both mislead analysis; labeled validation and controlled changes are the evidence that turns a guess into a confirmed cause.

### Question 8

Reviewers refine their definition of "correct" midway through annotation, and early labels disagree with later ones. Which interface feature prevents silent dataset corruption, and how do you incorporate the refined criteria into an automated judge?

> [!success]- Show solution
> **Answer:** Allow reviewers to edit earlier labels and record notes; EvalGen's live rubric builder captures the refined criteria and routes disagreements for prioritization. Export the final rubric version and calibrate any automated judge against fresh human labels before trusting it in production.
>
> **Why:** Criteria drift means early labels reflect an older rubric; editable past labels and explicit rubric versions keep the dataset consistent, while human-label calibration keeps the automated judge aligned with the reviewer's evolved definition.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. Chapters 10–11 — custom review interfaces, Nielsen heuristics, shortcut-driven throughput, blended sampling, trace EDA, cluster confirmation, automated feature validation, and controlled causal tests.

[2] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — EvalGen: human-aligned LLM evaluation with live rubric building, editable labels, disagreement prioritization, and criteria drift.

[3] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — documents LLM-judge agreement and biases that require calibration against human labels.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]]
