---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 10–11"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Shankar et al., EvalGen (2024)"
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
updated: 2026-12-22
---

# 4. Human review interfaces and trace data analysis

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]] · Next: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]]

**In one sentence:** Human review turns raw production traces into confirmed failure modes and calibrated evaluators only when a custom, fast review interface and disciplined sampling and EDA practice let you inspect enough of the right traces.

**If you remember only one thing:** Treat every cluster, correlation, chart, and AI-generated explanation as a hypothesis until you read the underlying traces and confirm that a testable criterion holds for 70–80% of a 20-trace sample.

## Objective

By the end of this chapter you will be able to:

- Design a custom trace review interface with the highest-ROI features.
- Blend failure-driven, uncertainty, and random trace sampling.
- Use clustering, distributions, and outliers as hypothesis generators.
- Validate LLM feature extraction and verify causal claims with controlled changes.

## Guided walkthrough

Automated evaluators handle most monitoring, but humans must regularly review a sample of traces to catch evaluator blind spots and recalibrate criteria as understanding evolves. Spreadsheets are the default yet traces do not fit rows and columns: a single real estate trace with three tool calls, six retrieved listings, and a two-paragraph email becomes one row where the email overflows a cell, tool calls are a JSON blob, and judging correctness takes three acts of mental reconstruction. A custom interface lays the trace out in the order a reviewer thinks: user query at top, collapsible tool panels with formatted arguments and returns, the email rendered like a real email, and a sidebar with persona and retrieved listings. The same review drops from five minutes to about 30 seconds.

The canonical observability and review-interface context lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]].

### Interface elements, shortcuts, and case studies

A review interface must show the full trace (input, output, intermediate reasoning, tool calls, retrievals) while collapsing secondary sections by default. Collect binary Pass/Fail or thumbs, structured failure tags drawn from your taxonomy, and open notes. Apply Nielsen's heuristics deliberately: visibility of status, match to real-world terms, user control (Next/Previous, undo, editable notes), consistency, error prevention (require a rationale or tag on Fail), recognition over recall (show failure modes), flexibility and efficiency (shortcuts), and minimalist design.

**Keyboard shortcuts are the single highest-leverage speed feature.** Pressing `N` for Next, `F` for Fail, and `T` for Tone Mismatch works two to three times faster than clicking menus; add a minimal set (Next, Pass, Fail, Defer) before investing in clustering, dashboards, or rich annotation. Other wins: progressive disclosure (detailed tagging only after a Fail), quick-select feedback templates, a prominent Defer button so uncertain guesses do not pollute the dataset, inline metadata (segment, agent version, automated eval results), filtering, batch/bulk actions, and progress grouped by dimension.

The real estate email review evolves through three stages: (1) spreadsheet with truncated query, raw JSON, and running comments; (2) simple custom UI with separated input/persona/email, Good/Bad buttons, and navigation; (3) advanced cluster and bulk-tag UI showing tool calls and retrieved context, structured failure tags, inline highlighting, cluster grouping (a trace can belong to multiple clusters, so counts can exceed total traces), and metadata. For agentic systems, surface operational signals: number and order of tool calls, retrieval results and their ranks, token counts, cost per trace, and latency breakdowns by step.

Two research tools illustrate the pattern. **EvalGen** (v2 in ChainForge) shows one output at a time with binary thumbs, comments, editable past labels, a live rubric builder, and disagreement-based prioritization (uncertainty sampling). Its user study surfaced **criteria drift** among human reviewers themselves — annotators refined what correctness meant, revised prior judgments, and added failure categories midstream — so interfaces must let reviewers revise earlier labels. **DocWrangler** is a document-processing IDE showing original document, generated output, and producing prompt side by side, encouraging quick free-form open-coding notes and suggesting improved prompts from accumulated comments.

> [!question]- Think first: Your reviewers use a spreadsheet that shows only a truncated query and a raw JSON blob of tool calls. You can add exactly one interface improvement this week. What do you add first, and why?
> **Solution:** Add keyboard shortcuts for the minimal loop (Next, Pass, Fail, Defer) together with a layout that separates input, tool calls in collapsible panels, and rendered final output. Shortcuts are the highest-leverage speed feature and can double throughput, while removing mental reconstruction makes each trace reviewable in seconds instead of minutes. Richer tagging, clustering, and analytics come later, after reviewers can process enough traces to discover patterns.

### Sampling strategies for human review

| Strategy | How it selects | Strength | Blind spot |
| --- | --- | --- | --- |
| Random sampling | Uniformly at random from live traffic | Unbiased estimate of overall quality; only true population baseline | Misses rare failures; spends time confirming good outputs |
| Uncertainty sampling | Automated evaluators disagree, score borderline, or flip across runs | Targets ambiguous cases that tighten criteria | Only as diverse as the evaluator pool is uncorrelated |
| Failure-driven sampling | Error signals, thumbs-down, guardrail trips, high retries, failed checks | Fastest route to known-bad cases and full failure arcs | High precision, low recall; catches only what signals look for |

Blend all three; a reasonable start is **50% failure-driven, 30% uncertainty, 20% random**. When failures are rare (below ~5%), shift toward random and uncertainty; when failures are common (above ~20%), shift toward failure-driven. **Never drop the random portion** — it is the only unbiased estimate of overall quality. Uncertainty sampling measures disagreement between evaluators, so include at least one rule-based evaluator; three similar LLM judges disagree on the same cases and leave whole categories unsampled.

### Exploratory data analysis for traces

EDA generates hypotheses before confirmatory work. **Clustering** groups traces by metadata or semantic similarity (for example embed → UMAP → HDBSCAN or k-means → LLM cluster summaries). Finding nothing is information: if clusters only show categories you already knew, the variation you care about is not the dominant axis.

The **iron rule: a cluster is not a failure mode.** Cluster boundaries are arbitrary and a cluster labeled "tone mismatch" may really be missing information. Confirm a candidate failure mode by (1) reading **20 traces** from the cluster carefully, (2) defining a **testable criterion** (for example "the agent misinterprets a neighborhood name as a city name"), and (3) checking whether the criterion holds for **70–80%** of the traces. If yes, add it to the taxonomy; if not, split or re-examine.

Other EDA techniques: plot distributions and box plots (bimodal distributions often mix two user groups or failure modes); cross-tabulate metadata (persona, agent version, time of day, session length) against thumbs-down rate; filter and read 20 traces back to back; and hunt outliers with `Q1 − 1.5 × IQR` and `Q3 + 1.5 × IQR` (robust to skew) or a top/bottom 1% percentile cut.

> [!question]- Think first: A cluster is labeled "Tone Mismatch," but when you read 20 traces only 9 fit that description; the rest split into missing budget figures and wrong recipient names. What do you do next, and why not record "Tone Mismatch" as a confirmed failure mode?
> **Solution:** Do not confirm it, because the testable criterion holds for only 9 of 20 traces, well below the 70–80% threshold. The cluster is too heterogeneous: split or re-cluster it, define separate criteria for the missing-budget and wrong-recipient groups, and re-read samples until each criterion holds for 70–80% of its slice. Treating an arbitrary cluster label as ground truth creates phantom failure modes and sends improvement effort toward the wrong fix.

### Validating automation and AI-assistant claims

If you use an LLM to extract features for clustering (failure type, whether a tour was booked), validate on a manually labeled set. **If LLM extraction accuracy is below 90%, clusters built on those features are unreliable** — fall back to rule-based extraction or manual labeling. Semantic search expands a spotted failure to the full population, but **embedding similarity is not functional similarity**: traces may be near because they share topic words while the failure is narrower. Check precision and recall against a labeled set, adjust the threshold, or extract application-specific features and embed those instead.

AI coding assistants excel as EDA scratchpads: load JSONL traces, ask for many charts at once (turns histogram split by segment, thumbs-down rate by session length/version/time), then read the traces behind the interesting breakdown. Do not ask the assistant **why** traces are failing — it produces a plausible, confident, possibly wrong explanation. Ask it to find, summarize, search, or plot. Verify any causal claim with a **controlled one-variable change** (modify one prompt, tool, or parameter) and compare failure rates on a golden set before and after. Stratify for confounders such as query complexity.

> [!question]- Think first: An AI coding assistant says failures rise because the agent is "confused by long tool outputs." It writes a convincing paragraph but no controlled test. What evidence turns this into a confirmed cause?
> **Solution:** Change one variable at a time, such as summarizing or truncating tool outputs or adding a summarization step, then rerun the same held-out traces or golden set and compare the relevant failure rate before and after. A drop tied to the controlled change confirms the hypothesis; a flat rate rejects it no matter how convincing the narrative sounded. LLM explanations are plausible hypotheses, and only controlled comparisons against reliable measurements distinguish causes from stories.

## Worked scenario: blended sampling and outlier triage

A batch of production traces is sampled into three queues: failure-driven (thumbs-down, guardrail trips, retries), uncertainty (rule-based check disagrees with an LLM judge), and random. Deduplicate so no trace is selected twice, even when a queue is short. Plot latency and flag traces above `Q3 + 1.5 × IQR`; in a long-tailed distribution the two longest tool-heavy traces surface as outliers, and reading them reveals repeated loop behavior. Every candidate cluster then goes through the 20-trace, 70–80% confirmation protocol before entering the taxonomy and golden set.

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

### 1. A teammate exports production logs into Google Sheets and complains that reviewing one email trace takes five minutes. Explain the structural problem and list the four elements a custom review interface should show for this case.

> [!success]- Show solution
> **Answer:** The spreadsheet flattens a complex trace into rows and columns, forcing mental reconstruction of the query, three tool calls, six retrieved listings, and a two-paragraph email. A custom interface should show the user query, intermediate steps such as tool calls and retrieved context in collapsible panels with readable formatting, the final email rendered with client name, subject, and body, and sidebar context such as the client persona and listings. Add binary Pass/Fail with structured failure tags and open notes.
> **Why:** Layout that matches the reviewer's reasoning process eliminates reconstruction time and makes correctness judgments consistent.

### 2. You have limited engineering time to improve review throughput. Why should keyboard shortcuts come before clustering, dashboards, or rich annotation, and what minimal shortcut set do you add?

> [!success]- Show solution
> **Answer:** Keyboard shortcuts are the single highest-leverage speed feature; pressing `N` for Next, `F` for Fail, and `T` for Tone Mismatch moves two to three times faster than clicking, and even a minimal set of Next, Pass, Fail, and Defer can double throughput. More traces reviewed means more chance to discover subtle failure modes and better criteria calibration. Add that minimal set before investing in any other enhancement.
> **Why:** Review quality is limited by how many traces reviewers can process; shortcuts multiply volume immediately at very low build cost.

### 3. Your team starts with a 50% failure-driven, 30% uncertainty, and 20% random review blend. Product quality improves until known failures occur in fewer than 5% of traces. How do you adjust the blend, and why must you keep the random portion?

> [!success]- Show solution
> **Answer:** Shift weight toward random and uncertainty sampling because failure-driven queues exhaust quickly once known failures are rare. Keep the random portion because it is the only unbiased estimate of overall quality; without it, sessions overrepresent edge cases and produce a misleadingly pessimistic picture. Reviewers must also see a random sample of traces that passed all automated checks, since evaluators have blind spots on cases they rated fine.
> **Why:** Failure-driven and uncertainty sampling are targeted and biased by design, so only random sampling calibrates the overall quality picture.

### 4. A team's uncertainty sampling uses three LLM judges with nearly identical prompts. They keep surfacing the same borderline cases while a whole category of failures stays unsampled. What is the cause and fix?

> [!success]- Show solution
> **Answer:** The evaluator pool is highly correlated, so uncertainty sampling is only as diverse as the evaluator pool is uncorrelated. Similar LLM judges agree and disagree on the same traces, leaving other failure categories invisible. Add at least one rule-based evaluator or a differently designed evaluator to the pool, or combine code-based and LLM-judge checks so disagreement captures broader uncertainty.
> **Why:** Disagreement only reveals uncertainty when evaluators fail in different ways; correlated judges collapse the space of surfaced traces.

### 5. EDA clustering surfaces a group labeled "Location Ambiguity." Describe the protocol you use before adding this label to the failure taxonomy, including sample size and confirmation threshold.

> [!success]- Show solution
> **Answer:** Treat the cluster as a hypothesis, read 20 traces from it carefully, and define a testable criterion such as "the agent misinterprets a neighborhood name as a city name." Check whether the criterion holds for 70–80% of the traces. If it holds, confirm it as a failure mode and add it to the taxonomy and golden set; if not, the cluster is too heterogeneous, so split it or re-examine the hypothesis.
> **Why:** Cluster boundaries are arbitrary and cluster labels are not ground truth, so confirmation by reading traces prevents phantom or merged failure modes from entering measurement.

### 6. Your traces show a long-tailed latency distribution, and you use an LLM to extract failure-type features for clustering. How do you identify latency outliers, and what accuracy bar must the LLM extraction clear before you trust its clusters?

> [!success]- Show solution
> **Answer:** For latency, compute `Q1`, `Q3`, and `IQR = Q3 - Q1`, then flag traces below `Q1 - 1.5 × IQR` or above `Q3 + 1.5 × IQR`; IQR fences are robust to skew, or you can use a top-1%/bottom-1% percentile cut for a fixed reading list. For LLM feature extraction, label a small validation set manually and check accuracy; if it is below 90%, clusters built on those features are unreliable and you should fall back to rule-based extraction or manual labeling for the most important features.
> **Why:** Outliers and automated features both direct limited human attention, so unreliable extraction or mean-based thresholds waste review time or hide real anomalies.

### 7. You find one apologetic email trace and want more like it, while an AI coding assistant offers a confident causal explanation for the failure. What are the pitfalls of semantic search and the assistant's explanation, and how do you verify both?

> [!success]- Show solution
> **Answer:** Embedding similarity is not functional similarity: traces can be close in embedding space because they share topic words while the real failure is narrower, so check precision and recall against a small labeled set, adjust the threshold or embedding model, or extract application-specific features and embed those. For the assistant's causal claim, treat it as a hypothesis rather than a conclusion; verify by changing one variable such as the prompt, tool, or parameter and comparing the relevant failure rate on a golden set before and after. Also stratify for confounders such as query complexity and keep a random sample in every analysis session.
> **Why:** Semantic neighbors and plausible narratives can both mislead analysis; labeled validation and controlled changes are the evidence that turns a guess into a confirmed cause.

## Further investigation

- Canonical observability, trace storage, and feedback loops: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]
- Related error-analysis method: [[AI/01_Courses/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]]
- Next chapter: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]]
- Practice: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Lab 1 — trace error analysis and Pareto taxonomy]]
