---
tags: [ai, agent-evaluation, evals, human-review, trace-analysis, eda, clustering, learning]
created: 2026-12-21
updated: 2026-12-21
source:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 10–11"
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
---

# 4. Human review interfaces and trace data analysis

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/Agent_Evaluation/04_Harnesses_And_Production/03_Safety_Adversarial_And_Red_Team_Evals|03 — Safety, adversarial, and red-team evaluations]] · Next: [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]]

**In one sentence:** Human review turns raw production traces into confirmed failure modes and calibrated evaluators only when a custom, fast review interface and disciplined sampling and EDA practice let you inspect enough of the right traces.

**If you remember only one thing:** Treat every cluster, correlation, chart, and AI-generated explanation as a hypothesis until you read the underlying traces and confirm that a testable criterion holds for 70–80% of a 20-trace sample.

> [!info] New to trace review and EDA?
> Think of trace analysis as detective work with a magnifying glass and a map. The review interface is the magnifying glass that lets you examine one interaction without mental reconstruction; exploratory data analysis is the map that shows where to point the glass next. Neither tells you the culprit on its own, because the map marks suspicious neighborhoods, not convictions.

## Why custom review interfaces beat generic dashboards

Automated evaluators handle most monitoring, but humans must regularly review a sample of traces to catch evaluator blind spots and keep evaluation criteria calibrated as the team's understanding evolves. Spreadsheets are the default because logs export to CSV and spreadsheets are familiar, yet traces do not fit rows and columns.

A single real estate assistant trace illustrates the mismatch. A user asks, "Find 3-bedroom homes under $600k near downtown and email the top two to my client." The agent makes three tool calls, retrieves six listing documents, reasons about the best matches, and generates a two-paragraph email. In a spreadsheet, all of that lands in one row: the email overflows a cell, tool calls appear as one JSON blob, and retrieved listings as another. Judging correctness requires three separate acts of mental reconstruction.

A custom review interface lays the trace out in the order a reviewer thinks. The user query sits at the top, each tool call lives in a collapsible panel with clearly formatted arguments and returns, the email renders like a real email with client name, subject, and body, and a sidebar shows the client persona and retrieved listings. The same review that takes five minutes in a spreadsheet takes about 30 seconds here.

You do not need a large platform to start. Frameworks such as Streamlit or Gradio work, an LLM coding assistant can generate a first HTML dashboard served through FastAPI in minutes, and purpose-built trace review platforms such as Langfuse, Braintrust, Arize Phoenix, Helicone, and W&B Weave may already support the workflow. If you already use an observability platform, start there for a week and write down every friction point, such as a missing filter, an unreadable JSON blob, or a slow page load; those friction points dictate what to build first.

### Essential interface elements and Nielsen heuristics

A review interface must show the full trace, including input, output, intermediate reasoning, tool calls, and retrievals, while remaining manageable. Collapse less important sections by default and let reviewers expand them with a click. Collect feedback through binary Pass/Fail or thumbs-up/down controls, structured failure-mode tags drawn from your error-analysis taxonomy, and open-ended notes that surface unexpected issues and refine criteria over time.

Apply usability principles deliberately instead of treating the interface as a data dump. Nielsen's usability heuristics translate directly into review-tool design choices.

| Principle | Design implication for LLM review tools |
|---|---|
| Visibility of system status | Show which trace is under review, how many remain, and current feedback status with timely progress indicators |
| Match between system and real world | Use familiar terms from rubrics and evaluation criteria with intuitive mappings |
| User control and freedom | Support Next and Previous navigation, undo, defer, and editable notes; never lock reviewers into a mistake |
| Consistency and standards | Reuse layouts, terminology, and controls across traces and sessions |
| Error prevention | Use distinct labeling controls and require a rationale or structured failure tag when a reviewer marks a Fail |
| Recognition rather than recall | Show predefined failure modes and explanations visually to reduce cognitive load |
| Flexibility and efficiency of use | Provide shortcuts and accelerators for experienced reviewers while keeping the flow intuitive for newcomers |
| Aesthetic and minimalist design | Maximize signal over noise and make inputs and outputs visually distinct |

### Keyboard shortcuts are the highest-ROI speed feature

**Keyboard shortcuts are the single highest-leverage speed feature in a review interface.** A reviewer who presses `N` for Next, `F` for Fail, and `T` for Tone Mismatch works two to three times faster than a reviewer clicking through menus. Add shortcuts before investing in any other enhancement; even a minimal set of Next, Pass, Fail, and Defer can double throughput.

Other features improve speed and feedback quality in three categories:

- **Make individual reviews faster:** establish visual hierarchy so the final output and key entities dominate the layout, use progressive disclosure so detailed failure tagging appears only after a Fail, and hide secondary panels by default.
- **Collect higher-quality feedback:** support inline span or turn annotation, quick-select feedback templates such as "Tone too casual" or "Missing key fact," and a prominent Defer button for uncertain cases so low-confidence guesses do not pollute the dataset.
- **Help reviewers navigate the dataset:** show contextual metadata such as user segment, agent version, and automated evaluation results inline; filter on product dimensions such as channel; support batch review and bulk actions across clusters; and display progress grouped by key dimensions.

### Real estate assistant email review: three stages of evolution

The same review task evolves through three interface stages as the team learns what it needs.

**Stage 1: Spreadsheet.** Export logs with trace ID, timestamp, truncated user query, client persona, generated email, reviewer notes, and raw tool-call JSON into Google Sheets. The email is an unformatted wall of text, JSON must be copied into a separate formatter, and three reviewers' comments run together separated by semicolons. After 10 traces you realize you cannot tell whether listed properties match the budget constraint. The workflow is slow, unstructured, and error-prone.

**Stage 2: Simple custom UI.** Build a lightweight interface in Streamlit, Gradio, or with an AI coding assistant. It shows one trace at a time with user input, persona context, and generated email clearly separated, offers Good Email and Bad Email buttons, optional comments, and Next and Previous navigation. Decisions become faster and feedback becomes structured.

**Stage 3: Advanced cluster and bulk-tag interface.** Add intermediate steps such as tool calls and retrieved context, structured failure tags, inline problem highlighting, and related-trace grouping. A cluster view groups emails such as property-focused versus client-focused, and because a trace can belong to multiple clusters, cluster counts can exceed the total trace count. Bulk tagging labels every trace in a cluster with a shared failure mode, while the single-trace view combines client information, full email, predefined failure modes such as Tone Mismatch, Missing Budget, and Hallucinated Feature, free-form open notes, hotkeys, and metadata for triage.

For agentic systems, surface operational signals beyond text: number of tool calls, which tools appear and in what order, how many retrieval results returned and whether the agent used them, the rank of retrieval results in the final answer, token counts and cost per trace, and latency breakdowns by step. These signals expose problems text alone hides, such as a correct answer that cost 10 times expectations because the agent looped unnecessarily.

### Research and production case studies

**EvalGen** is a lightweight interface for human evaluation of LLM outputs, publicly available as EvalGen v2 inside ChainForge. It displays one output at a time with binary thumbs-up or thumbs-down feedback, open-ended comments, the ability to edit past labels, and a live rubric builder that extracts candidate evaluation criteria from the original prompt and lets reviewers select which apply during review. It prioritizes traces by LLM judge disagreement: when separate automated evaluators or prompt variants disagree on a verdict, the trace is surfaced for human review, a form of uncertainty sampling.

EvalGen's user study surfaced **criteria drift** among human reviewers themselves. Annotators refined what correctness and polish meant, revised prior judgments, and added unanticipated failure categories midstream. Review interfaces must therefore support evaluation as an evolving process: revise earlier labels, add new failure categories, and update rubrics. If the interface does not let reviewers revise earlier labels, criteria drift silently corrupts the dataset because the first 20 traces' labels no longer match the last 20's.

**DocWrangler** is a purpose-built IDE for LLM-powered document processing. You run a prompt over a batch of documents and review outputs one by one, with the original document, generated output, and producing prompt shown side by side to reduce inspection friction. It encourages open coding: quick free-form notes such as "missed the date field" or "ignored second table," which are faster than formal labeling and still reveal recurring problems. Once enough notes accumulate, its prompt improvement feature takes the current prompt plus accumulated reviewer comments and suggests an updated prompt, presenting both versions side by side for inspection.

> [!question]- Think first: Your reviewers use a spreadsheet that shows only a truncated query and a raw JSON blob of tool calls. You can add exactly one interface improvement this week. What do you add first, and why?
> **Solution:** Add keyboard shortcuts for the minimal loop (Next, Pass, Fail, Defer) together with a layout that separates input, tool calls in collapsible panels, and rendered final output. Shortcuts are the highest-leverage speed feature and can double throughput, while removing mental reconstruction makes each trace reviewable in seconds instead of minutes. Richer tagging, clustering, and analytics come later, after reviewers can process enough traces to discover patterns. Why it matters: review quality depends on seeing enough traces, and speed is the multiplier that makes volume possible.

## Trace sampling strategies for human review

Reviewing every production trace is impossible when systems produce thousands or millions of outputs. Your sampling strategy determines whether human review produces an unbiased quality picture, useful calibration data, or only a pile of obvious failures.

| Strategy | How you select traces | Strength | Blind spot |
|---|---|---|---|
| **Random sampling** | Pick uniformly at random from live traffic | Unbiased estimate of overall quality and the only true baseline for the whole population | Misses rare failure modes and spends reviewer time confirming quality when most outputs are good |
| **Uncertainty sampling** | Pull traces where automated evaluators disagree, score borderline, or flip across repeated runs | Targets ambiguous cases that best reveal where evaluation criteria need tightening | Only as diverse as the evaluator pool is uncorrelated; similar judges disagree on the same examples and leave other failure categories unsampled |
| **Failure-driven sampling** | Pull traces flagged by error signals, thumbs-down, guardrail trips, high retries, or failed checks | Fastest route to understanding known-bad cases and the full trace arc of a failure | High precision and low recall: catches only what existing signals look for, so subtle failures slipping past every check never appear |

Uncertainty sampling borrows from active learning but differs in one important way. Traditional active learning uses a single model's uncertainty, while here you measure **disagreement between multiple automated evaluators**: two different judges, or an LLM judge and a rule-based check. A trace is uncertain when it fails some criteria but passes others, when an LLM judge produces inconsistent results across runs at temperature above zero, or when a code-based evaluator and an LLM judge conflict. Include at least one rule-based evaluator in the pool; if every evaluator is an LLM judge with a similar prompt, they disagree on the same cases and whole failure categories remain unsampled.

Blend all three strategies instead of choosing one. A reasonable starting split is **50% failure-driven, 30% uncertainty-sampled, and 20% random**. Adjust the ratio based on the known failure rate:

- When failures are rare, below about 5%, weight more toward random and uncertainty because failure-driven sampling exhausts known failures quickly.
- When failures are common, above about 20%, weight more toward failure-driven to understand the dominant failure modes.
- Never drop the random portion. It is easy to skip, but it is the only unbiased estimate of overall quality; without it, review sessions overrepresent edge cases and paint a misleadingly pessimistic picture.

## Exploratory data analysis for traces

Exploratory data analysis, or EDA, is poking at a dataset to generate hypotheses. John Tukey introduced the term in the 1970s as a counterweight to confirmatory analysis: before you fit a model or run a significance test, you need to know what deserves confirming. For traces, EDA moves you from "something is off" to a sharp, testable description of a failure mode.

### Clustering as hypothesis generation

Clustering groups traces that share features and can operate on simple metadata or semantic similarity. Metadata clustering might group by client persona such as investor versus first-time buyer; reviewing five investor emails might reveal that four open with "Dear [name], I hope this message finds you well" and spend two paragraphs on pleasantries before any properties. Without clustering, those five traces are scattered invisibly among thousands, but with clustering they expose a systematic tone problem for clients expecting concise data-driven summaries.

Semantic clustering embeds inputs or outputs and groups them by vector similarity using algorithms such as k-means. In practice, a typical pipeline reduces high-dimensional embeddings with UMAP, clusters with HDBSCAN or k-means, and uses an LLM to generate a short summary for each cluster so reviewers can triage and label groups quickly. Reviewing a cluster about affordable condos near good schools might show the agent consistently ignores HOA fees and quotes distance to the nearest school instead of actual school quality, a systematic factual gap fixable with a focused prompt change or tool addition.

Clustering query embeddings can yield only obvious groups such as scheduling, search, and email generation with nothing about failures. Clustering the final email instead might surface a small group that opens with a long apology before any listings, a tone problem missed in earlier error analysis. Finding nothing is information too: if clusters are indistinguishable or only show categories you already knew, either the embedding does not capture the variation you care about or that variation is not the dominant axis in the data.

### The iron rule: a cluster is not a failure mode

**Treating a cluster as a failure mode is the most common EDA mistake.** Cluster boundaries are arbitrary, correlations and bar charts do not map cleanly to failure modes, and a cluster labeled "tone mismatch" might really be missing information rather than tone. EDA outputs are prompts to go read the underlying traces: form a rough hypothesis, pick a slice, read traces inside it, and sharpen or drop the hypothesis. Expect to drop most first attempts.

Confirm a candidate failure mode with a lightweight protocol:

1. Read **20 traces** from the candidate cluster carefully.
2. Define a **testable criterion** from what you observe, such as "the agent misinterprets a neighborhood name as a city name."
3. Check whether the criterion holds for **70–80%** of traces in the cluster. If yes, the pattern is real and becomes a failure mode in your taxonomy. If not, the cluster is too heterogeneous, so split it or re-examine the hypothesis.

### Per-trace metrics and outlier detection

Clustering is not the only EDA technique. Examine per-trace metrics such as turns, latency, tool calls, input and output tokens, sentiment, user segment, and time of day, and ask how they are distributed, correlated, and broken down by metadata.

- **Plot distributions:** histograms and box plots reveal unimodal, bimodal, or long-tailed behavior. Bimodal distributions often mix two distinct user groups or two failure modes, so split the dataset and read each mode separately.
- **Cross-tabulate metadata against outcomes:** break thumbs-down rate down by client persona, agent version, time of day, session length, and tool-call count. If long sessions fail more often, that becomes the next hypothesis.
- **Look for correlations:** compare tool calls against latency or thumbs-down rate, and dig into any relationship that looks meaningful.
- **Filter and read 20 back to back:** pick a slice such as thumbs-down, more than five turns, or a specific tool call, and read 20 traces in one sitting; concentrated reading catches patterns missed one at a time.
- **Hunt for outliers:** flag values below `Q1 - 1.5 × IQR` or above `Q3 + 1.5 × IQR`, where `IQR = Q3 - Q1`. The interquartile range rule is robust to the skew that trace metrics usually have, because a few slow or chatty sessions pull the mean but not the quartiles. A simpler percentile cut flags the top 1% and bottom 1%, giving a fixed number of traces to read.

### Validating LLM feature extraction and semantic search

When you use an LLM to extract metadata or features for clustering, such as the failure type or whether the agent booked a tour, validate extraction quality on a small manually labeled set before trusting it at scale. **If LLM extraction accuracy is below 90% on the validation set, clusters built on those features are unreliable.** Fall back to rule-based extraction or manual labeling for the features that matter most.

Once a failure mode is spotted, error analysis often surfaces only one or two examples. Semantic search expands to the full population so you can estimate how common the failure is and which user segments it affects. You can seed a search with a problematic trace and read nearest neighbors, or query with a natural-language description such as "email that starts with an apology before listing any homes" and embed that string.

**Embedding similarity is not your notion of functional similarity.** With even a small labeled set for the failure mode, check precision and recall of semantic search against those labels, then adjust the similarity threshold or try a different embedding model. Traces can be near in embedding space because they share topic words such as "tour scheduling" while the real failure is narrower, such as the agent double-booking a showing. A workaround is to ask an LLM to extract application-specific features such as "did the agent book a tour," "mention a conflicting time," or "hedge," and embed those features or a short summary instead of the raw trace; the features get closer to your intended notion of similarity.

### Using AI coding assistants as an EDA scratchpad

Claude Code, Codex, and notebook-embedded agents accelerate loading traces, plotting distributions, clustering, and semantic search. Drop a JSON or JSONL file of traces, a short description of the app and field meanings, and, where relevant, app code into a working directory, then point an assistant at it. Ask for plots such as a histogram of turns per session with a log y-axis split by user segment, a draft classifier rubric or regex from failure examples, a summary of a cluster, or a direct search for a described pattern.

Early EDA works well when you ask for many charts in one go and read only the interesting ones. Request thumbs-down rate broken down by session length, user segment, agent version, time of day, and tool-call count all at once, then read the traces behind the one breakdown that looks off. For direct search, an AI agent can scan a few thousand short traces without an embedding index; once the dataset exceeds its context window, fall back to embedding search or a proper index.

The critical pitfall is asking an AI assistant **why** traces are failing. It will produce a plausible-sounding, confident explanation that may be wrong and hard to detect. Treat any causal claim as a hypothesis and verify it with a controlled change: modify one variable such as the prompt, tool, or parameter, and compare results against a golden set before and after. If the explanation is correct, the relevant failure rate should drop; if not, the explanation was wrong no matter how convincing. The rule is to ask the assistant to find, summarize, search, or plot, which aids your analysis, not replace your judgment.

Also guard against confounders. Traces with more than five tool calls may fail more often because complex queries require more tool calls and are inherently harder. Stratify by likely confounders such as query complexity, user segment, and time of day to check whether the pattern holds within each stratum.

> [!question]- Think first: A cluster is labeled "Tone Mismatch," but when you read 20 traces only 9 fit that description; the rest split into missing budget figures and wrong recipient names. What do you do next, and why not record "Tone Mismatch" as a confirmed failure mode?
> **Solution:** Do not confirm it, because the testable criterion holds for only 9 of 20 traces, well below the 70–80% threshold. The cluster is too heterogeneous: split or re-cluster it, define separate criteria for the missing-budget and wrong-recipient groups, and re-read samples until each criterion holds for 70–80% of its slice. Why it matters: treating an arbitrary cluster label as ground truth creates phantom failure modes and sends improvement effort toward the wrong fix.

The next checkpoint tests whether a confident AI explanation counts as evidence.

> [!question]- Think first: An AI coding assistant says failures rise because the agent is "confused by long tool outputs." It writes a convincing paragraph but no controlled test. What evidence turns this into a confirmed cause?
> **Solution:** Change one variable at a time, such as summarizing or truncating tool outputs or adding a summarization step, then rerun the same held-out traces or golden set and compare the relevant failure rate before and after. A drop tied to the controlled change confirms the hypothesis; a flat rate rejects it no matter how convincing the narrative sounded. Why it matters: LLM explanations are plausible hypotheses, and only controlled comparisons against reliable measurements distinguish causes from stories.

### Trace sampling, review, and EDA workflow

```mermaid
flowchart LR
    T["Production traces<br/>logs · spans · sessions"] --> S["Sampling blend<br/>50% failure-driven · 30% uncertainty · 20% random"]
    S --> U["Custom review UI<br/>hotkeys · progressive disclosure · inline notes"]
    U --> L["Human labels and failure tags"]
    L --> E["Trace EDA<br/>embeddings · UMAP · k-means · HDBSCAN · distributions · outliers"]
    E --> H["Candidate cluster or outlier slice"]
    H --> R["Read 20 traces<br/>define a testable criterion"]
    R -->|"criterion holds for 70–80%"| C["Confirmed failure mode<br/>add to taxonomy and golden set"]
    R -->|"criterion fails"| E
    C -->|"next review batch and judge calibration"| S
```

The workflow is deliberately a loop. Confirmed failure modes feed the golden dataset and judge calibration, and calibration changes which traces uncertainty sampling surfaces next.

### Python: blended trace sampling and IQR outlier detection

The runnable snippet below builds a deterministic 50/30/20 review batch and flags latency outliers with the interquartile-range rule. It uses only the standard library so you can run it directly with `python3`.

```python
from __future__ import annotations

import random
from dataclasses import dataclass
from statistics import mean
from typing import Sequence


@dataclass(frozen=True)
class Trace:
    trace_id: str
    latency_ms: float
    turns: int
    tool_calls: int
    automated_failed: bool = False
    judge_disagreement: bool = False
    borderline_score: bool = False
    thumbs_down: bool = False
    error: bool = False


def is_failure_driven(trace: Trace) -> bool:
    return trace.automated_failed or trace.thumbs_down or trace.error


def is_uncertain(trace: Trace) -> bool:
    return trace.judge_disagreement or trace.borderline_score


def select_review_batch(
    traces: Sequence[Trace],
    batch_size: int,
    *,
    failure_share: float = 0.50,
    uncertainty_share: float = 0.30,
    seed: int = 7,
) -> list[Trace]:
    if not 0 < batch_size <= len(traces):
        raise ValueError("batch_size must be between 1 and len(traces)")
    if failure_share + uncertainty_share > 1.0:
        raise ValueError("shares must sum to at most 1.0")

    rng = random.Random(seed)
    failure_queue = [t for t in traces if is_failure_driven(t)]
    uncertain_queue = [t for t in traces if not is_failure_driven(t) and is_uncertain(t)]
    rng.shuffle(failure_queue)
    rng.shuffle(uncertain_queue)

    n_failure = round(batch_size * failure_share)
    n_uncertain = round(batch_size * uncertainty_share)
    n_random = batch_size - n_failure - n_uncertain

    selected: list[Trace] = []
    seen: set[str] = set()

    def take(queue: list[Trace], limit: int) -> None:
        for trace in queue:
            if len(selected) >= batch_size or limit <= 0:
                return
            if trace.trace_id in seen:
                continue
            selected.append(trace)
            seen.add(trace.trace_id)
            limit -= 1

    take(failure_queue, n_failure)
    take(uncertain_queue, n_uncertain)

    remaining = [t for t in traces if t.trace_id not in seen]
    rng.shuffle(remaining)
    shortfall = batch_size - len(selected)
    random_slots = max(n_random, shortfall)
    take(remaining, random_slots)
    return selected


def quantile(ordered: Sequence[float], p: float) -> float:
    if not ordered:
        raise ValueError("cannot compute a quantile of an empty sequence")
    if len(ordered) == 1:
        return ordered[0]
    position = (len(ordered) - 1) * p
    lower = int(position)
    upper = min(lower + 1, len(ordered) - 1)
    fraction = position - lower
    return ordered[lower] + (ordered[upper] - ordered[lower]) * fraction


def iqr_outliers(values: Sequence[float], factor: float = 1.5) -> dict[str, object]:
    ordered = sorted(values)
    q1 = quantile(ordered, 0.25)
    q3 = quantile(ordered, 0.75)
    iqr = q3 - q1
    lower = q1 - factor * iqr
    upper = q3 + factor * iqr
    indices = [i for i, value in enumerate(values) if value < lower or value > upper]
    return {
        "q1": q1,
        "q3": q3,
        "iqr": iqr,
        "lower_fence": lower,
        "upper_fence": upper,
        "outlier_indices": indices,
    }


def main() -> None:
    traces = [
        Trace("tr-001", 4200, 2, 3),
        Trace("tr-002", 5100, 2, 4, thumbs_down=True),
        Trace("tr-003", 4800, 3, 5, judge_disagreement=True),
        Trace("tr-004", 3900, 1, 2),
        Trace("tr-005", 64000, 12, 18, automated_failed=True, error=True),
        Trace("tr-006", 5500, 2, 4, borderline_score=True),
        Trace("tr-007", 4600, 2, 3),
        Trace("tr-008", 72000, 14, 22, judge_disagreement=True),
        Trace("tr-009", 4300, 1, 2),
        Trace("tr-010", 5000, 2, 5, thumbs_down=True),
    ]

    batch = select_review_batch(traces, batch_size=5)
    print("review batch:", [trace.trace_id for trace in batch])

    latencies = [trace.latency_ms for trace in traces]
    outlier_info = iqr_outliers(latencies)
    print("latency mean ms:", round(mean(latencies), 1))
    print("IQR bounds:", round(outlier_info["lower_fence"], 1), round(outlier_info["upper_fence"], 1))
    print(
        "outlier trace IDs:",
        [traces[i].trace_id for i in outlier_info["outlier_indices"]],
    )


if __name__ == "__main__":
    main()
```

The example flags the two long, tool-heavy traces as latency outliers and builds a mixed batch in which no trace is selected twice, even when the failure and uncertainty queues are short.

## Key takeaways

- Spreadsheets force reviewers to reconstruct tool calls, retrievals, and final output in their heads; a custom interface that renders the full trace in review order cuts minutes to seconds.
- Show the full trace with collapsible sections, binary Pass/Fail plus structured failure tags and open notes, and let reviewers revise past labels so criteria drift does not silently corrupt the dataset.
- Keyboard shortcuts are the highest-leverage review feature and can double throughput; add Next, Pass, Fail, and Defer before investing in clustering, analytics, or advanced tagging.
- Apply Nielsen's usability heuristics directly: status visibility, user control, error prevention, recognition over recall, progressive disclosure, and minimalist layout.
- EvalGen demonstrates one-at-a-time review, thumbs-up/down, a live rubric builder, past-label editing, disagreement routing, and the reality of criteria drift among human reviewers; DocWrangler demonstrates side-by-side document, output, and prompt review with open coding and prompt improvement.
- Blend trace sampling: start at 50% failure-driven, 30% uncertainty-sampled, and 20% random; adjust toward random and uncertainty as failure rates drop, but never remove the random baseline.
- Uncertainty sampling depends on an uncorrelated evaluator pool; include at least one rule-based evaluator alongside LLM judges.
- Treat clustering, charts, and correlations as hypothesis generators only. Confirm a failure mode by reading 20 traces and checking a testable criterion holds for 70–80% of the cluster.
- Use IQR fence rules or percentile cuts to find outliers, validate LLM feature extraction to at least 90% accuracy on manual labels before trusting clusters built on it, and remember that embedding similarity is not functional similarity.
- Use AI coding assistants to find, summarize, search, and plot, but verify any causal explanation with a controlled one-variable change against a golden set; stratify for confounders and keep a random sample in every analysis session.

## Chapter exam

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/Agent_Evaluation/00_Study_Plan|the study plan]].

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

**Next chapter:** [[AI/Agent_Evaluation/04_Harnesses_And_Production/05_Systematically_Improving_AI_Agents|05 — Systematically improving AI agents]]
