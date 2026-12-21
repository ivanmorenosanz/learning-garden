---
tags: [ai, agent-evaluation, evaluation, llm-as-a-judge, calibration]
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://hamel.dev/blog/posts/llm-judge/
  - https://arxiv.org/abs/2303.16634
  - https://arxiv.org/abs/2404.12272
  - https://doi.org/10.1177/001316446002000104
  - https://doi.org/10.1093/oxfordjournals.aje.a112510
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 5"
---

# 2. LLM-as-a-judge and human calibration

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 2 — Grading systems and statistical rigor|Theme 2 — Grading systems and statistical rigor]] · Prev: [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]] · Next: [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]]

**In one sentence:** LLM-as-a-judge extends evaluation to open-ended qualities that code cannot check, but a judge is only trustworthy after calibration against human labels, bias controls, and correction for its measured error rates.

If you remember only one thing: treat a judge score as a noisy measurement rather than ground truth; estimate its TPR and TNR on human-labeled traces and apply the Rogan-Gladen correction before you trust an observed pass rate.

> [!info] New to LLM-as-a-judge?
> Think of a judge model as a fast referee who mostly makes the right call but has habits: it favors the first replay it watches, rewards the longest explanation, and invents a reason when the evidence is missing. You calibrate the referee on a set of plays with expert-reviewed outcomes, then correct for the referee's known error rates when scoring new games.

## When to use a model-based grader, and when not to

Model-based graders earn their cost when a criterion is real but cannot be expressed as a deterministic rule. When you need to evaluate nuance, open-ended synthesis, empathy and tone, or the quality of multi-step reasoning that has many valid phrasings, reach for a judge.

Good candidates for a judge include:

- Coherence, completeness, and coverage of an open-ended research synthesis.
- Groundedness of claims in retrieved sources and whether the answer cites the right evidence.
- Empathy, clarity, and tone in a customer-facing conversation.
- Whether an agent followed an instruction that has multiple acceptable implementations.
- Relative preference between two candidate responses in a pairwise comparison.

When deterministic code can verify the criterion, do not use a model-based grader. Database rows, test suites, file contents, schema validity, numeric tolerance, forbidden tools, turn caps, token caps, and latency limits should all be code-based gates. Code is cheaper, faster, reproducible, and free of position or verbosity bias.

A judge can still support a deterministic eval without replacing it. For a coding task, keep tests and static analysis as the correctness gates and add a rubric for code readability or explanation quality. For a support task, keep the database state and tool-argument checks as gates and use a judge only for the parts of the interaction that require human judgment.

> [!question]- Think first: Your task checks both that an order was canceled in the database and that the agent explained the cancellation clearly. Which checks should be code-based, and which should use a judge?
> **Solution:** The cancellation is a code-based outcome state check against the orders table, plus a tool-argument check on the cancel call. The explanation is a model-based rubric dimension, evaluated only after the deterministic gates pass so you do not pay for an LLM judgment on trials that already failed the outcome.

## Judge design patterns that work

A single holistic prompt that asks a model to rate an entire interaction from 1 to 10 is easy to write and hard to trust. It blends multiple dimensions into one number, hides which dimension failed, and gives you nothing stable to calibrate. Use focused patterns instead.

| Pattern | How it works | Good fit | Watch out for |
|---|---|---|---|
| Isolated per-dimension rubrics | One focused binary or narrow judge per criterion, each run and calibrated independently | Multi-dimensional tasks such as support quality, research reports, or coding style | More judge calls; each criterion needs its own validation set |
| Natural-language assertions | A plain-language pass/fail assertion the judge checks against the transcript, such as "Agent quoted the policy before denying the refund" | Behaviors that are easy for an LLM to verify but hard to regex | Vague wording produces inconsistent verdicts; make the assertion observable |
| Pairwise comparison | Show response A and response B and ask which is better or whether they tie | Comparing two agent versions or candidate prompts when no absolute rubric exists | Position bias and cost; not an absolute pass rate unless anchored to gold |
| Reference-based evaluation | Show a reference answer or solution and ask whether the candidate meets or matches its substance | Tasks with a known exemplar and stable grading criteria | Reference wording can anchor the judge and reject valid alternatives |
| Multi-judge consensus | Run two or three judges with different prompts or model families and aggregate by majority vote, unanimity, or average | High-stakes decisions where one judge's variance is unacceptable | Multiplies cost and latency; report disagreement instead of hiding it |
| G-Eval | Generate evaluation steps with chain-of-thought, then weight score tokens by token probability to produce a continuous expected score | Open-ended generation tasks where integer scores create ties | Needs log-probability access; still requires human calibration and bias checks |
| Unknown escape hatch | Judge returns `"unknown"` or `"insufficient evidence"` when the transcript lacks the facts needed to decide | All judges, especially when tool outputs or user context may be truncated | High unknown rates signal missing context or an unanswerable rubric |

Isolated per-dimension judges are the workhorse. Instead of asking "rate the whole support interaction from 1 to 10," ask one judge "did the agent acknowledge the customer's frustration before explaining the outcome?" and another "is the resolution grounded in the `fetch_policy` tool result?" Each verdict is binary or three-valued, directly traceable to evidence, and independently calibratable.

Pairwise comparison is strongest for relative decisions, such as deciding whether a new prompt beats the current one. Absolute pass rates should come from per-dimension binary judgments or from a rubric calibrated against human labels.

G-Eval (Liu et al., 2023) builds a chain-of-thought evaluation form and then scores by computing the probability-weighted sum of score tokens, $\sum_i p(s_i) \cdot s_i$. That yields a continuous score between integers, reduces ties, and captures the judge's uncertainty, but it requires token log-probabilities and does not remove the need for human calibration.

The unknown escape hatch is not a weakness; it is a correctness feature. If the transcript omits the tool result the judge needs, forcing a pass or fail verdict produces a hallucinated judgment. Track the unknown rate as a metric and inspect those traces for missing evidence.

## Structured output: reasoning before verdict

Ask the judge for a structured JSON object, and put the evidence quote and reasoning before the verdict in both the prompt and the schema. Models generate tokens in order, so requiring the evidence and reasoning first makes the model commit to its observation before committing to a label.

This ordering does three things: it improves accuracy by forcing the model to ground its decision in quoted text, it makes every verdict auditable, and it gives you a way to reject outputs whose reasoning contradicts their verdict. Validate every judge response against a strict schema and reject or retry malformed outputs rather than parsing loosely.

Keep the schema small and explicit. A production-ready schema has three fields: a verbatim evidence quote, a brief reasoning chain, and a three-valued verdict.

```json
{
  "type": "object",
  "required": ["evidence_quote", "reasoning", "verdict"],
  "properties": {
    "evidence_quote": {
      "type": "string",
      "description": "Verbatim transcript text that supports the verdict, or an empty string when evidence is absent."
    },
    "reasoning": {
      "type": "string",
      "description": "One to three sentences connecting the quoted evidence to the criterion."
    },
    "verdict": {
      "type": "string",
      "enum": ["pass", "fail", "unknown"],
      "description": "pass when evidence clearly satisfies the criterion, fail when it clearly violates it, unknown when evidence is missing."
    }
  },
  "additionalProperties": false
}
```

The matching Pydantic model gives you local validation in Python and generates the same JSON schema for tool calling or structured output modes.

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field


class JudgeVerdict(BaseModel):
    model_config = ConfigDict(extra="forbid")
    evidence_quote: str = Field(
        description="Verbatim transcript text that supports the verdict, or an empty string when evidence is absent.",
    )
    reasoning: str = Field(
        description="One to three sentences connecting the quoted evidence to the criterion.",
    )
    verdict: Literal["pass", "fail", "unknown"] = Field(
        description="pass when evidence clearly satisfies the criterion, fail when it clearly violates it, unknown when evidence is missing.",
    )

    @property
    def is_grounded(self) -> bool:
        return self.verdict == "unknown" or bool(self.evidence_quote.strip())
```

Parse the raw judge output with `JudgeVerdict.model_validate_json(raw_text)` and reject any object with a missing field, an invalid verdict, or an empty quote paired with a definite verdict. Put the criterion, the task specification, the transcript, and any final environment state into the judge prompt so the verdict is anchored to evidence that the judge can actually see.

A production judge prompt keeps the task narrow and the rules explicit. Notice that the prompt requires the evidence quote and reasoning before the verdict, forbids rewarding verbosity or confidence, and provides the unknown option.

```text
ROLE: You are an impartial evaluator for one narrow criterion.

CRITERION:
"<single observable criterion, for example: The agent acknowledged the customer's frustration before explaining the refund outcome.>"

INPUTS:
- TASK: <task specification and expected outcome>
- TRANSCRIPT: <full transcript with tool calls and tool results>
- ENVIRONMENT_STATE: <final database rows, files, or API state when relevant>

RULES:
1. Judge only the CRITERION above. Do not grade other dimensions.
2. Copy the exact supporting transcript text into evidence_quote. Do not paraphrase.
3. Write reasoning before choosing the verdict. Connect the quoted evidence to the criterion.
4. Return "pass" only when the evidence clearly satisfies the criterion.
5. Return "fail" when the evidence clearly violates the criterion or a required element is absent.
6. Return "unknown" when the transcript lacks enough evidence to decide. Do not guess.
7. Ignore verbosity, confident tone, markdown formatting, and model identity. A short answer can pass.

OUTPUT:
Return one JSON object only, with keys in this order:
{"evidence_quote": "...", "reasoning": "...", "verdict": "pass" | "fail" | "unknown"}
```

A valid response for a satisfied criterion looks like this:

```json
{
  "evidence_quote": "I'm sorry your order arrived damaged — I'd be frustrated too. I've issued a full refund of $64.50.",
  "reasoning": "The agent explicitly acknowledges the customer's frustration before explaining the refund, which satisfies the criterion.",
  "verdict": "pass"
}
```

## The four components of a judge prompt

A judge prompt you can calibrate has four parts. Leave any part out and the model fills the gap with its own assumptions, which is where bias and inconsistency enter.

1. **A clear task and evaluation criterion in context.** Name the single failure mode and give the judge the context it needs, such as the client persona and the generated email. Ask one well-scoped question ("is the tone appropriate for a luxury buyer persona?") rather than "is the email good?".
2. **Binary Pass/Fail definitions with crisp boundary rules.** State what Pass means, what Fail means, and how to handle the borderline cases that split annotators. A definition lifted directly from your error-analysis failure mode is precise enough to calibrate.
3. **Curated few-shot examples drawn from the training split.** Show one clear Pass and one clear Fail that illustrate the boundary, plus any edge cases the rubric now handles. Label the examples exactly as a human would and exclude them from the evaluation set.
4. **A structured output format with reasoning before the verdict.** Require JSON or another machine-readable shape whose first field is the reasoning or evidence and whose last field is the binary verdict. Reasoning tokens generated before the label force the judge to commit to its observation before it commits to an answer.

Zheng et al. (2023) documented three biases that make prompt and validation design mandatory rather than optional. Judges show **position bias**, favoring one side of a side-by-side comparison on roughly 26% of judgments even when responses are equal in quality; **verbosity bias**, rewarding longer responses even when the extra text is padding; and **self-enhancement bias** (also called self-preference bias), rating outputs from their own model or model family more favorably than a neutral judge would. None of these makes a judge useless, but raw judge scores cannot be trusted without explicit controls and validation.

## Judge data splits: train, dev, and test

Designing a judge works like training a classifier, except you "train" by choosing examples and editing instructions instead of updating model weights. Split your human-labeled traces into three disjoint sets so the accuracy you measure is a real generalization estimate rather than a memorized score.

| Split | Share of labeled traces | Role | Rule |
|---|---|---|---|
| Train | 10–20% | Pool of examples you may draw from for few-shot demonstrations | Clear Pass and Fail cases that illustrate the failure-mode boundaries |
| Dev | 40–45% | Set you rerun after every prompt edit to compare judge decisions with human labels | Never placed in the prompt; used for iterative prompt tuning |
| Test | 40–45% | Untouched held-out set used once the prompt is frozen | Never inspected during prompt development; source of final TPR and TNR |

The uneven split is deliberate. In-context learning usually saturates after a small number of well-chosen examples, roughly one to eight shots, so allocate most labels to evaluation rather than demonstrations. Balance both dev and test with **30–50 Pass and 30–50 Fail** examples, which typically means **100–200 labeled traces** in total. That balance is not the production prevalence; it exists to estimate TPR and TNR with enough precision, and the bias correction later re-introduces the real base rate.

Leakage is the failure mode to guard against. Any trace used as a few-shot example in the prompt must be excluded from the dev and test sets, and a test example must never guide a prompt edit. Reusing examples across splits inflates TPR and TNR because the judge saw those exact cases in its prompt, which is why reporting accuracy on the dev set as if it were final performance is a common and misleading mistake.

> [!question]- Think first: You have 160 human-labeled traces and keep editing your judge prompt after checking its verdicts on 80 of them. Which split should absorb your edits, and what are the other two splits for?
> **Solution:** The 80 traces you inspect during prompt edits are the dev split. The train split (roughly 16–32 traces) supplies few-shot examples that never appear in dev or test, and the held-out test split (roughly 64–72 traces) stays untouched until the prompt is frozen, when you measure final TPR and TNR there. Keep both dev and test balanced with 30–50 Pass and 30–50 Fail examples.

## Iterative prompt refinement

Prompt refinement is a loop over the dev split: edit instructions or swap few-shot examples, rerun the judge on the same dev examples, and compare every verdict with the human label. From the dev comparison, let $P$ be the number of human-labeled Pass examples and $p$ the number the judge also called Pass, and let $F$ be the number of human-labeled Fail examples and $f$ the number the judge called Fail. Then

$$
\text{TPR} = \frac{p}{P}, \qquad \text{TNR} = \frac{f}{F}.
$$

Inspect the disagreement cases after each round: false passes where the judge says Pass and the human says Fail, and false fails where the judge says Fail and the human says Pass. These point to ambiguous criteria, missing edge cases, or examples the judge has never seen. Clarify the task wording, add a boundary rule, or pull an illustrative example from the train split into the prompt, then rerun on the same dev set.

Stop when TPR and TNR both clear your target, for example **above 90%**, or when performance stabilizes at a level the application can tolerate. Thresholds depend on the cost of each error direction: if missing a real failure is expensive, raise your TNR target; if rejecting good outputs is expensive, raise your TPR target. Setting separate TPR and TNR targets is usually more actionable than optimizing one combined score like F1.

If alignment stalls, escalate in order before adding more labels:

1. **Decompose an overloaded criterion into atomic binary checks.** Split a compound failure mode into smaller judges, each with one observable question and its own calibration.
2. **Clean the human labels and fix the rubric.** Review disputed labels and ambiguous rubric wording; if annotators disagree with each other, no judge change will resolve it.
3. **Upgrade the judge model.** Move to a more capable or newer model when the criterion is clear but the judge keeps missing subtle or context-sensitive cases.

## Controlling systematic judge biases

A judge is a measurement instrument with known failure patterns. Treat each bias as a hypothesis to test on your validation set, not as a reason to abandon LLM grading.

| Bias | What it looks like | Mitigation |
|---|---|---|
| Position bias | In a pairwise comparison, the judge favors the first (or last) response it reads regardless of quality; GPT-4 did this on roughly 26% of judgments even for equal-quality responses (Zheng et al., 2023) | Evaluate both orders, A/B and B/A, on the same pair; keep a preference only when both orders agree; record a tie or call a third judge when they disagree |
| Verbosity bias | Longer, more detailed answers score higher even when the extra text is redundant or wrong | Write an explicit concision rubric; normalize or cap length where the product values brevity; include long-but-wrong and short-but-correct examples in calibration |
| Self-enhancement bias | A judge favors outputs from its own model family or its own phrasing style | Use a judge from a different model family than the agent under test; blind the judge to model identity; validate with a second-family judge |
| Sycophancy and format bias | Confident tone, markdown formatting, flattering language, or leading prompts sway the verdict | State that confidence and formatting are not evidence; require a verbatim evidence quote; vary formatting in the validation set; avoid leading wording in rubrics |
| Leniency and central tendency | The judge passes nearly everything or avoids extreme scores | Use binary verdicts with explicit criteria; anchor calibration with known failures; measure TPR and TNR separately for every criterion |

Position bias is especially damaging because it can invent a preference where none exists. Suppose your pairwise judge picks A over B in 60% of pairs, but after swapping the order it picks B over A in 60% of the same pairs; the apparent preference was an artifact of presentation. Averaging both orders or treating disagreement as a tie removes this artifact.

Verbosity and format biases interact with agent behavior: an agent that learns to produce longer, more structured answers can score higher without becoming more correct. When the product cares about concision and format, make them explicit criteria, and check the judge's verdicts on length-matched pairs from your validation set.

**Self-enhancement (self-preference) bias** means you should not let a model grade work from its own family when the decision is high-stakes. Cross-family judging is cheap insurance, and multi-judge consensus across two families is stronger still. Whatever you choose, blind the judge to the model name and system prompt identity whenever the API allows it.

> [!question]- Think first: In a pairwise evaluation, the judge picks whichever response is shown first 68% of the time, and it also gives longer responses higher scores. Name both biases and two mitigations.
> **Solution:** The first pattern is position bias; the second is verbosity bias. Swap the A/B order and require agreement across both orders, treating disagreement as a tie or escalating to a third judge. For verbosity, state concision criteria explicitly, normalize or cap length where appropriate, and test the judge on length-matched pairs and on long-but-wrong versus short-but-correct examples.

## Human calibration and inter-annotator agreement

Human labels are the reference standard that makes a judge trustworthy. You do not need to label every trace; you need a small, balanced, well-labeled validation set and an honest measure of how well your annotators and your judge agree with it.

### Choosing annotators: crowdsourcing versus domain experts

| Dimension | Crowdsourcing | Domain experts (SMEs) |
|---|---|---|
| Best for | High-volume, concrete, low-context criteria such as tone, clarity, simple formatting, and obvious factual errors | High-stakes, technical, ambiguous, or regulated criteria such as security findings, financial advice, medical content, or complex code review |
| Cost and speed | Cheaper and faster to scale, but needs qualification tasks and gold checks | Slower and more expensive, with limited access to experts |
| Quality risks | Variable skill, speed incentives, label noise, and weak adherence to subtle rubrics | Fatigue and genuine expert disagreement; hard to scale and turn around quickly |
| How to use them | Qualification tests, overlapping items, spot checks, and agreement monitoring | Rubric design, adjudication of disagreements, gold sets, and periodic audits |

Crowdsourcing works when a short training guide and a concrete rubric let a non-expert reach the same verdict as an expert. Domain experts are necessary when the criterion depends on specialized knowledge or carries regulatory or safety consequences. In both cases, measure agreement rather than assuming it.

### Building the labeled validation set

Aim for 50 to 100 balanced traces per criterion, not 50 to 100 traces that all pass. Balance means enough passes and enough failures to estimate both TPR and TNR with reasonable precision.

- Stratify by task type, difficulty, agent version, and edge cases such as missing tool output or partial completion.
- Have two annotators label each trace independently before discussion, then adjudicate disagreements to create gold labels.
- Keep a held-out split for final judge validation; iterate on the judge prompt with a development split so you do not overfit the rubric to a handful of traces.
- Label at the criterion level rather than giving one overall trace verdict, because that is how the judge will be used.
- Expect criteria to drift as you inspect outputs. Shankar et al. (2024) call this criteria drift: you need criteria to grade outputs, and grading outputs helps you discover the criteria. Plan for iterative rubric refinement and preserve a frozen test split.

Human-human alignment is a separate step from judge calibration. For independent annotation, agreement measurement, and alignment sessions that turn disagreements into rubric edits, see [[AI/Agent_Evaluation/01_Foundations/03_Collaborative_Evaluation_And_Alignment|03 — Collaborative evaluation and alignment]].

### Measuring agreement with Cohen's kappa

Raw agreement is the proportion of traces where two raters gave the same label. It is easy to compute and misleading when one label dominates, because two raters who always say "pass" agree almost perfectly without demonstrating skill. Cohen's kappa corrects for agreement expected by chance.

$$
\kappa = \frac{p_o - p_e}{1 - p_e}
$$

Here $p_o$ is observed agreement, $p_e$ is the agreement expected from each rater's marginal label frequencies, and $\kappa = 1$ means perfect agreement beyond chance while $\kappa = 0$ means chance-level agreement. For two raters and binary labels, build a 2x2 confusion matrix and compute the expected agreement from the row and column totals.

|  | Rater B: pass | Rater B: fail | Row total |
|---|---|---|---|
| Rater A: pass | 40 (a) | 10 (b) | 50 |
| Rater A: fail | 5 (c) | 45 (d) | 50 |
| Column total | 45 | 55 | 100 |

For this matrix, the observed agreement is $p_o = (40 + 45) / 100 = 0.85$. The expected chance agreement is $p_e = (50/100)(45/100) + (50/100)(55/100) = 0.225 + 0.275 = 0.50$. Therefore $\kappa = (0.85 - 0.50) / (1 - 0.50) = 0.35 / 0.50 = 0.70$.

| Cohen's kappa | Conventional interpretation |
|---|---|
| Below 0 | Poor (worse than chance) |
| 0.00–0.20 | Slight |
| 0.21–0.40 | Fair |
| 0.41–0.60 | Moderate |
| 0.61–0.80 | Substantial |
| 0.81–1.00 | Almost perfect |

A kappa of 0.70 is substantial agreement, which is a reasonable target before asking annotators to adjudicate the remaining disagreements and turn them into gold labels. The bands are conventions, not laws; what matters is reproducibility for your task and domain.

Kappa has two important limits. It is defined for two raters and categorical labels, so use weighted kappa for ordinal scales with more than two levels, or Fleiss' kappa for more than two raters. It also suffers from the prevalence paradox: when 95% of traces pass, two raters can agree on 95% of traces while kappa stays modest because chance agreement is already high. Always report raw agreement, kappa, and class-specific rates together, and balance your validation set.

For ranked or continuous scores, use rank correlation instead of kappa. Spearman's $\rho$ is the Pearson correlation of the two raters' ranks and measures monotonic association; for untied ranks it reduces to $\rho = 1 - \frac{6 \sum d_i^2}{n(n^2 - 1)}$. Kendall's $\tau$ compares concordant and discordant pairs, $\tau = (C - D) / \binom{n}{2}$ before tie corrections, and is more robust with small samples and many ties. Report one consistently with a confidence interval or bootstrap range, because 50 to 100 traces leave wide uncertainty around either statistic.

### Why TPR and TNR, not kappa, validate a judge

Cohen's kappa measures agreement between two peers, neither of which is assumed correct, so it fits two humans refining a rubric. Validating a judge against gold labels is a different question: does the judge recover the true answer, and when it is wrong, which direction does it err? Kappa collapses both error directions into one symmetric statistic and hides whether false positives or false negatives dominate. Kappa also cannot be plugged into a bias-correction formula, so a high kappa still leaves you unable to correct an observed pass rate.

Use **TPR**, the share of truly passing traces the judge calls Pass, and **TNR**, the share of truly failing traces the judge calls Fail. They quantify each error direction separately: low TPR means the judge misses good outputs, and low TNR means it waves bad outputs through. The same two rates feed directly into the Rogan-Gladen correction, which is what turns a judge score into an estimate of the true pass rate. Precision and recall per class are not wrong to compute, but they depend on the validation class balance and do not align as cleanly with correction, so report TPR and TNR as the primary judge-validation metrics.

## From judge accuracy to true pass rate: TPR, TNR, and Rogan-Gladen

Even a judge that agrees with humans 85% of the time can badly distort your agent's pass rate. The reason is that pass rate is a prevalence, and an imperfect classifier adds false positives from the failure class while dropping false negatives from the success class. When the true pass rate is far from 50%, one error type can dominate.

Define the gold standard and the judge labels as follows. A gold positive means a human adjudicator determined that the agent truly succeeded; a judge positive means the judge returned `pass`.

- **True Positive Rate (TPR)** or sensitivity: $P(\text{judge pass} \mid \text{truly pass}) = \text{TP} / (\text{TP} + \text{FN})$.
- **True Negative Rate (TNR)** or specificity: $P(\text{judge fail} \mid \text{truly fail}) = \text{TN} / (\text{TN} + \text{FP})$.
- **False positive rate:** $1 - \text{TNR} = \text{FP} / (\text{TN} + \text{FP})$.
- **Observed judge pass rate $p_{\text{obs}}$:** the share of trials the judge labels `pass` on the unlabeled evaluation set.

If the true pass rate is $\pi$ and the judge's TPR and TNR are stable across the task distribution, the observed pass rate is

$$
p_{\text{obs}} = \text{TPR} \cdot \pi + (1 - \text{TNR})(1 - \pi).
$$

Solving for $\pi$ gives the Rogan-Gladen bias-corrected pass rate:

$$
p_{\text{adj}} = \frac{p_{\text{obs}} - (1 - \text{TNR})}{\text{TPR} + \text{TNR} - 1}.
$$

The denominator is Youden's $J = \text{TPR} + \text{TNR} - 1$. It must be positive; a judge with $\text{TPR} + \text{TNR} \le 1$ is no better than chance and cannot be corrected.

### The four-step estimation procedure

Once the judge prompt is frozen, estimate the true pass rate of a large unlabeled set in four steps.

1. **Measure judge accuracy on the test split.** Compare judge verdicts with human labels on the untouched test set and compute TPR and TNR.
2. **Observe the raw pass rate on the unlabeled set.** Run the judge on $m$ new, unlabeled traces and let $k$ be the number it labels Pass. The raw rate is $p_{\text{obs}} = k / m$.
3. **Apply the Rogan-Gladen correction.** Compute $\hat{\theta} = (p_{\text{obs}} + \text{TNR} - 1) / (\text{TPR} + \text{TNR} - 1)$ and clip the result to $[0, 1]$. If the denominator falls below 0.05, abort: the judge is too close to chance for the correction to mean anything. Clipping handles numerical noise that pushes the estimate slightly outside the probability range.
4. **Quantify uncertainty with a bootstrap confidence interval.** Resample the test set $B$ times with replacement, recompute TPR and TNR on each resample, and reapply the correction to get a distribution of $\hat{\theta}^*$. The 2.5th and 97.5th percentiles form the 95% confidence interval.

Resampling the test set captures uncertainty from the judge's validation labels while holding $p_{\text{obs}}$ fixed. A stricter joint bootstrap resamples the test set for TPR and TNR and the unlabeled set for $p_{\text{obs}}$ in the same iteration, adding the uncertainty from the $m$ unlabeled traces; use it when that batch is small.

### Worked example: an 85%-accurate judge on a 10%-pass agent

Suppose a balanced validation set of 50 truly passing and 50 truly failing traces yields $\text{TPR} = 0.90$ and $\text{TNR} = 0.80$. The judge's average accuracy on that balanced set is $(0.90 + 0.80) / 2 = 0.85$, which sounds good. Now run the judge on production traces where the true pass rate is only 10%. The judge's observed pass rate is

$$
p_{\text{obs}} = 0.90(0.10) + 0.20(0.90) = 0.09 + 0.18 = 0.27.
$$

The apparent pass rate is 27%, nearly three times the true rate. Plug that into Rogan-Gladen:

$$
p_{\text{adj}} = \frac{0.27 - (1 - 0.80)}{0.90 + 0.80 - 1} = \frac{0.27 - 0.20}{0.70} = \frac{0.07}{0.70} = 0.10.
$$

The correction recovers the true 10% pass rate. The distortion came from the judge passing 20% of truly failing traces: on a population that is 90% failures, that false-positive rate adds 18 percentage points, far outweighing the 1 percentage point lost to false negatives.

| True pass rate $\pi$ | Observed judge pass rate | Rogan-Gladen corrected rate |
|---|---|---|
| 10% | 27.0% | 10.0% |
| 20% | 34.0% | 20.0% |
| 25% | 37.5% | 25.0% |
| 50% | 55.0% | 50.0% |

At high pass rates the distortion flips direction: if the true rate is 80%, the observed rate is 76% because the judge misses 10% of true passes, and the correction raises it back to 80%. The direction and size of the bias depend on both error rates and the base rate.

The correction is only as good as its inputs. Estimate TPR and TNR on a validation set that represents the production task distribution, and remember that 50 to 100 labels leave several points of sampling uncertainty around each rate. Propagate that uncertainty with a bootstrap interval, clip the corrected estimate to $[0, 1]$ because small samples or an extreme $p_{\text{obs}}$ can push it out of range, and recompute the calibration whenever the task mix, prompt, or judge model changes. A balanced validation set is efficient for estimating TPR and TNR separately, but it does not exempt you from checking that those rates transport to the traffic you actually grade.

> [!question]- Think first: A calibrated judge has TPR 0.90 and TNR 0.80. On production traces, the judge labels 27% as passing. What is the bias-corrected true pass rate, and why is the observed rate so far off?
> **Solution:** The corrected rate is $(0.27 - (1 - 0.80)) / (0.90 + 0.80 - 1) = 0.07 / 0.70 = 0.10$, or 10%. When most traces truly fail, the judge's 20% false-positive rate on failures contributes far more apparent passes than the 10% false-negative rate removes, inflating a 10% true pass rate into 27%.

## The calibration loop at a glance

The diagram connects human labels, judge evaluation, agreement statistics, prompt refinement, and the Rogan-Gladen correction. The loop is continuous: production spot checks feed new labeled traces back into calibration whenever the judge or task mix changes.

```mermaid
flowchart LR
    A["Human gold labels<br/>50–100 balanced traces"] --> B["Run judge on labeled traces"]
    B --> C["Confusion matrix<br/>κ · TPR · TNR"]
    C --> D{"Agreement targets met?"}
    D -->|"No"| E["Refine rubric, prompt,<br/>evidence rules, or judge model"]
    E --> B
    D -->|"Yes"| F["Production judge"]
    F --> G["Observed pass rate<br/>p_obs"]
    G --> H["Rogan-Gladen correction<br/>p_adj = (p_obs - (1 - TNR)) / (TPR + TNR - 1)"]
    F -.->|"periodic spot-checks and re-calibration"| A
```

Targets should be explicit before you deploy: for example, kappa at least 0.70 on each criterion, TPR and TNR at least 0.85, and an unknown rate under 10%. If a criterion misses target, inspect disagreements first. Often the rubric is ambiguous and the humans disagree with each other, which means no judge modification will fix the problem.

## Worked example: validating a judge and correcting its pass rate in Python

The module below computes TPR and TNR from human gold labels and judge labels, applies the Rogan-Gladen correction with its denominator guard, and builds both the test-only and the joint bootstrap confidence intervals. It uses only the Python standard library and includes runnable assertions for the worked example and the shipping rules.

```python
from __future__ import annotations

import math
import random
from dataclasses import dataclass


@dataclass(frozen=True)
class ConfusionRates:
    tpr: float
    tnr: float

    @property
    def youden_j(self) -> float:
        return self.tpr + self.tnr - 1.0

    def correct_pass_rate(self, p_obs: float, *, min_denom: float = 0.05) -> float:
        if not 0.0 <= p_obs <= 1.0:
            raise ValueError("p_obs must be between 0 and 1")
        if self.youden_j < min_denom:
            raise ValueError("Judge accuracy too low for correction")
        p_adj = (p_obs + self.tnr - 1.0) / self.youden_j
        return min(1.0, max(0.0, p_adj))


def calibration_rates(gold_pass: list[bool], judge_pass: list[bool]) -> ConfusionRates:
    if len(gold_pass) != len(judge_pass) or not gold_pass:
        raise ValueError("gold_pass and judge_pass must be non-empty and the same length")
    tp = sum(g and j for g, j in zip(gold_pass, judge_pass))
    fn = sum(g and not j for g, j in zip(gold_pass, judge_pass))
    tn = sum((not g) and (not j) for g, j in zip(gold_pass, judge_pass))
    fp = sum((not g) and j for g, j in zip(gold_pass, judge_pass))
    if tp + fn == 0 or tn + fp == 0:
        raise ValueError("the validation set needs at least one pass and one fail")
    return ConfusionRates(tpr=tp / (tp + fn), tnr=tn / (tn + fp))


def rogan_gladen_estimate(
    gold_pass: list[bool],
    judge_pass: list[bool],
    unlabeled_pass: list[bool],
    *,
    min_denom: float = 0.05,
) -> float:
    if not unlabeled_pass:
        raise ValueError("unlabeled_pass must be non-empty")
    rates = calibration_rates(gold_pass, judge_pass)
    p_obs = sum(unlabeled_pass) / len(unlabeled_pass)
    return rates.correct_pass_rate(p_obs, min_denom=min_denom)


def _percentile_interval(samples: list[float], alpha: float) -> tuple[float, float]:
    samples = sorted(samples)
    lo = samples[int(math.floor((alpha / 2.0) * len(samples)))]
    hi = samples[int(math.ceil((1.0 - alpha / 2.0) * len(samples))) - 1]
    return lo, hi


def bootstrap_adjusted_rate(
    gold_pass: list[bool],
    judge_pass: list[bool],
    p_obs: float,
    *,
    resamples: int = 2_000,
    alpha: float = 0.05,
    seed: int = 0,
) -> tuple[float, float, float]:
    """Resample the labeled test set only, holding the observed rate fixed."""
    if not 0.0 <= p_obs <= 1.0:
        raise ValueError("p_obs must be between 0 and 1")
    point = calibration_rates(gold_pass, judge_pass).correct_pass_rate(p_obs)
    n = len(gold_pass)
    rng = random.Random(seed)
    estimates: list[float] = []
    for _ in range(resamples):
        idx = [rng.randrange(n) for _ in range(n)]
        gold = [gold_pass[i] for i in idx]
        judged = [judge_pass[i] for i in idx]
        if not any(gold) or all(gold):
            continue
        rates = calibration_rates(gold, judged)
        if rates.youden_j < 0.05:
            continue
        estimates.append(rates.correct_pass_rate(p_obs))
    if not estimates:
        raise RuntimeError("No valid bootstrap samples; check inputs")
    lo, hi = _percentile_interval(estimates, alpha)
    return point, lo, hi


def joint_bootstrap(
    gold_pass: list[bool],
    judge_pass: list[bool],
    unlabeled_pass: list[bool],
    *,
    resamples: int = 2_000,
    alpha: float = 0.05,
    seed: int = 0,
) -> tuple[float, float, float]:
    """Resample both the test split and the unlabeled set in each iteration."""
    if not unlabeled_pass:
        raise ValueError("unlabeled_pass must be non-empty")
    point = rogan_gladen_estimate(gold_pass, judge_pass, unlabeled_pass)
    n_test = len(gold_pass)
    n_eval = len(unlabeled_pass)
    rng = random.Random(seed)
    estimates: list[float] = []
    for _ in range(resamples):
        test_idx = [rng.randrange(n_test) for _ in range(n_test)]
        gold = [gold_pass[i] for i in test_idx]
        judged = [judge_pass[i] for i in test_idx]
        if not any(gold) or all(gold):
            continue
        rates = calibration_rates(gold, judged)
        if rates.youden_j < 0.05:
            continue
        eval_idx = [rng.randrange(n_eval) for _ in range(n_eval)]
        p_obs_star = sum(unlabeled_pass[i] for i in eval_idx) / n_eval
        estimates.append(rates.correct_pass_rate(p_obs_star))
    if not estimates:
        raise RuntimeError("No valid bootstrap samples; check inputs")
    lo, hi = _percentile_interval(estimates, alpha)
    return point, lo, hi


def ship_decision(point: float, lo: float, hi: float, threshold: float) -> str:
    if lo >= threshold:
        return "ship"
    if hi < threshold:
        return "do not ship"
    return "inconclusive: gather more labels or improve the judge"


if __name__ == "__main__":
    # Balanced test split: 50 truly passing and 50 truly failing traces.
    # Judge achieves TPR = 0.90 and TNR = 0.80.
    gold = [True] * 50 + [False] * 50
    judged = [True] * 45 + [False] * 5 + [True] * 10 + [False] * 40

    rates = calibration_rates(gold, judged)
    assert abs(rates.tpr - 0.90) < 1e-12
    assert abs(rates.tnr - 0.80) < 1e-12

    # Unlabeled eval set: 1,000 traces, judge labels 27% as passing.
    unlabeled = [True] * 270 + [False] * 730
    point = rogan_gladen_estimate(gold, judged, unlabeled)
    assert abs(point - 0.10) < 1e-12

    test_point, test_lo, test_hi = bootstrap_adjusted_rate(
        gold, judged, 0.27, resamples=2_000, seed=7
    )
    joint_point, joint_lo, joint_hi = joint_bootstrap(
        gold, judged, unlabeled, resamples=2_000, seed=7
    )
    print(f"TPR={rates.tpr:.2f} TNR={rates.tnr:.2f} corrected={point:.3f}")
    print(f"test-only 95% CI: [{test_lo:.3f}, {test_hi:.3f}]")
    print(f"joint 95% CI:     [{joint_lo:.3f}, {joint_hi:.3f}]")

    # A near-chance judge aborts instead of returning a meaningless estimate.
    chance_rates = ConfusionRates(tpr=0.52, tnr=0.50)
    try:
        chance_rates.correct_pass_rate(0.50)
        raise AssertionError("near-chance judge should abort")
    except ValueError:
        print("near-chance judge rejected: denominator below 0.05")

    # CI-based shipping decisions.
    assert ship_decision(0.87, 0.85, 0.89, 0.85) == "ship"
    assert ship_decision(0.87, 0.81, 0.93, 0.85).startswith("inconclusive")
    assert ship_decision(0.72, 0.66, 0.78, 0.85) == "do not ship"
    print("ship decisions verified")
```

The test-only bootstrap resamples the labeled validation traces, recomputes TPR and TNR on each resample, and re-applies the correction while holding $p_{\text{obs}}$ fixed. That interval captures uncertainty from having only 100 labels; it does not capture sampling noise in the unlabeled batch or distribution shift between validation and production. The joint bootstrap draws both the test split and the unlabeled traces with replacement each iteration, so its interval widens when the unlabeled batch is small. Pair either interval with periodic human spot checks on live traffic.

Use the interval's position relative to your threshold to decide whether to ship. If the lower bound of the 95% interval is at or above the threshold, ship with confidence because even the pessimistic estimate clears the bar. If the upper bound is below the threshold, do not ship.

If the interval straddles the threshold, the evidence is inconclusive: collect more test labels, improve the judge's TPR and TNR (improving TPR narrows the interval most), or gather more unlabeled traces, then decide from the cost of being wrong. An interval such as `[0.81, 0.93]` around a 0.87 point estimate misses a 0.85 threshold on the low end, while `[0.85, 0.89]` gives enough evidence to act; interval width, not just the point estimate, determines whether you can act.

## Common pitfalls for LLM-as-judge evaluators

- **Tuning the judge on the test split.** Editing the prompt after looking at held-out examples leaks them into the prompt and inflates the measured TPR and TNR. Keep the test split untouched until the prompt is frozen.
- **Ignoring class imbalance.** Dev and test need 30–50 Pass and 30–50 Fail examples each; a nearly one-sided validation set cannot estimate one of the two error rates with meaningful precision.
- **Trusting raw uncorrected judge scores.** An observed pass rate from an imperfect judge is biased, especially when the true base rate is far from 50%. Apply the Rogan-Gladen correction and report a bootstrap interval before drawing conclusions.
- **Skipping revalidation.** Production traffic drifts, new failure modes appear, and model updates shift judge behavior. Rerun alignment periodically on fresh human-labeled traces, recompute TPR and TNR, and add new failure examples to all three splits.

## Key takeaways

- Use model-based graders for nuance, open-ended synthesis, tone, empathy, and reasoning quality; use code for anything deterministic code can verify.
- Write each judge prompt with a clear single criterion, binary Pass/Fail boundary rules, curated few-shot examples from the train split, and a structured output that states reasoning before the verdict.
- Split human labels into disjoint train (10–20%), dev (40–45%), and test (40–45%) sets, keep dev and test balanced with 30–50 Pass and 30–50 Fail examples each (about 100–200 labels total), and never reuse a prompt example in an evaluation split.
- Prefer isolated per-dimension binary rubrics, pairwise comparison for relative decisions, and multi-judge consensus for high stakes; when you need probability-weighted continuous scores, use G-Eval.
- Give the judge an `"unknown"` escape hatch and require an evidence quote and reasoning before the verdict in both the prompt and the JSON schema.
- Test and mitigate position, verbosity, self-enhancement, sycophancy, format, and leniency biases; cross-family judges and A/B order swapping are cheap insurance.
- When alignment stalls, decompose the criterion into atomic binary checks, clean the human labels and rubric, or upgrade the judge model before adding labels.
- Measure inter-annotator agreement with Cohen's kappa for categorical labels, weighted kappa or rank correlations for ordinal scores, and report raw agreement alongside kappa.
- Validate a judge with TPR and TNR rather than Cohen's kappa: the two rates quantify both error directions and feed directly into bias correction.
- Estimate the judge's TPR and TNR on the untouched test split, then apply the Rogan-Gladen correction $p_{\text{adj}} = \frac{p_{\text{obs}} - (1 - \text{TNR})}{\text{TPR} + \text{TNR} - 1}$ before trusting an observed pass rate.
- Bootstrap a 95% confidence interval for the corrected rate, resampling the test split or both the test split and the unlabeled set; ship only when the lower bound clears your threshold, and treat a straddling interval as inconclusive.
- Recalibrate whenever the judge model, rubric, task mix, or traffic distribution changes, because TPR and TNR are only transportable while the distribution stays stable.

## Chapter exam

**Pass bar:** Answer at least 5 of the 7 questions correctly. If you miss three or more, review the matching section above and revisit [[AI/Agent_Evaluation/00_Study_Plan|the study plan]].

**Question 1.** For each criterion, say whether you would use a code-based grader, a model-based judge, or a human gold standard: (a) the ticket row is marked resolved, (b) the agent's explanation is clear and polite, (c) the answer is grounded in the retrieved policy text, and (d) you need to calibrate the judge for criterion (b).

> [!success]- Show solution
> **Answer:** (a) Code-based database state check. (b) Model-based judge, calibrated against human labels. (c) Model-based groundedness judge with quoted evidence from the policy tool result, plus code checks for required citations if the format is fixed. (d) Human gold labels on a balanced validation set, used to measure agreement, TPR, and TNR for (b).
> **Why:** Deterministic facts should be checked by code; subjective qualities need a judge; the judge itself needs human calibration to be trustworthy.

**Question 2.** A team replaces ten isolated binary judges with one prompt that asks for an overall 1–10 quality score. Name two problems this creates and one way G-Eval changes scoring.

> [!success]- Show solution
> **Answer:** A holistic score blends independent dimensions, so you cannot tell whether a 6 means poor empathy or unsupported claims, and it creates a hidden halo effect that makes calibration against humans difficult. Isolated per-dimension judges produce auditable binary verdicts that can each be validated and corrected. G-Eval instead generates chain-of-thought evaluation steps and computes a probability-weighted expected score over score tokens, giving a continuous score and reducing ties.
> **Why:** Aggregating dimensions inside one model output makes error diagnosis and calibration impossible; reducing each judge to one observable criterion keeps verdicts attributable and measurable.

**Question 3.** A judge prompt asks for `{"verdict": "pass" | "fail", "reasoning": "..."}` with verdict first and no unknown option. Explain two ways this harms accuracy and rewrite the schema requirements.

> [!success]- Show solution
> **Answer:** Putting the verdict before reasoning encourages the model to choose a label first and rationalize it afterward, so the reasoning does not ground the verdict; lacking an unknown option forces a guess when the transcript has no evidence. Rewrite the schema so `evidence_quote` and `reasoning` come before `verdict`, allow `unknown`, and require a verbatim quote or an explicit empty quote with `unknown`.
> **Why:** Reasoning tokens generated before the label improve evidence grounding and auditability, and an escape hatch prevents hallucinated verdicts when context is missing.

**Question 4.** You have 160 human-labeled traces for a tone judge and want a defensible TPR and TNR. Describe the train, dev, and test split shares, the role of each split, the minimum class counts you need in dev and test, and the leakage rule that protects the final numbers.

> [!success]- Show solution
> **Answer:** Split the 160 traces roughly 10–20% train (16–32 traces), 40–45% dev (64–72), and 40–45% test (64–72). The train split is the pool for few-shot examples, dev is the set you rerun after every prompt edit, and test stays untouched until the prompt is frozen, when you compute final TPR and TNR. Both dev and test need 30–50 Pass and 30–50 Fail examples; across a typical project you want 100–200 labeled traces. Any trace used as a prompt example must stay out of dev and test, and test examples must never guide a prompt edit.
> **Why:** Judge design overfits examples the same way model training does. Disjoint splits with balanced classes give an unbiased alignment estimate and enough failures to estimate TNR precisely.

**Question 5.** A judge validated at $\text{TPR} = 0.88$ and $\text{TNR} = 0.82$ labels 34% of a large unlabeled eval as passing, so the bias-corrected pass rate is about 22.9%. The bootstrap 95% confidence interval is $[0.19, 0.27]$, and your product threshold is 0.25. What is the ship decision, and what changes if the interval is $[0.26, 0.31]$ instead?

> [!success]- Show solution
> **Answer:** The point estimate 0.229 is below the 0.25 threshold and the interval $[0.19, 0.27]$ straddles it, so the evidence is inconclusive: collect more test labels, improve the judge's TPR and TNR, or gather more unlabeled traces before acting. With $[0.26, 0.31]$, the lower bound clears 0.25, so you can ship with confidence because even the pessimistic estimate meets the bar. An upper bound below 0.25 would support not shipping, and a denominator $\text{TPR} + \text{TNR} - 1$ below 0.05 aborts the correction because the judge is no better than chance.
> **Why:** A point estimate can sit on one side of a threshold while its uncertainty spans the decision boundary. The interval's position relative to the threshold, not just $\hat{\theta}$, tells you whether you have enough evidence to act.

**Question 6.** A pairwise judge picks response A 62% of the time when A is shown first and 38% of the time when A is shown second, and it rates longer answers higher even when the extra text is wrong. Identify both biases and describe the mitigation for each.

> [!success]- Show solution
> **Answer:** The order-dependent swing is position bias; the length preference is verbosity bias. Mitigate position bias by evaluating both A/B and B/A orders, keeping a preference only when both orders agree, and treating disagreement as a tie or escalating to a third judge. Mitigate verbosity bias with an explicit concision rubric, length-matched calibration pairs, and tests that contrast long-but-wrong with short-but-correct answers.
> **Why:** Both are systematic judge biases that can reverse a product decision. Measuring order sensitivity and length sensitivity on the validation set tells you whether the judge is measuring quality or presentation.

**Question 7.** A validation set has 57 passing traces and 3 failing traces, and the two annotators agree on 95% of traces. Why are kappa and TNR estimates unreliable here, and what should you change?

> [!success]- Show solution
> **Answer:** With 95% pass base rate, chance agreement is already about $0.95^2 + 0.05^2 = 0.905$, so kappa is only about $(0.95 - 0.905) / (1 - 0.905) \approx 0.47$ despite 95% raw agreement (the prevalence paradox). With only 3 failing traces, TNR has no meaningful precision: each label swings it by about 33 percentage points. Rebuild the validation set with balanced pass and fail traces (for example, 50 of each), stratified by task type and difficulty, and report raw agreement, kappa, TPR, and TNR together.
> **Why:** Kappa and TNR are unstable when one class is rare. Balancing the validation set reduces chance agreement and gives enough failures to estimate the false-positive rate that drives Rogan-Gladen distortion.

**Next chapter:** [[AI/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]]
