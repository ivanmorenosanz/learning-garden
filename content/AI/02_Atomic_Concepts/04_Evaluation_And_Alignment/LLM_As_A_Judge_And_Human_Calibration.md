---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar and Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 5"
  - "Zheng et al. (2023) — Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, arXiv:2306.05685"
  - "Shankar et al. (2024) — Who Validates the Validators? arXiv:2404.12272"
  - "Cohen (1960) — A Coefficient of Agreement for Nominal Scales"
  - "Rogan and Gladen (1978) — Estimating Prevalence from the Results of a Screening Test"
  - "Chip Huyen, AI Engineering (O'Reilly Media, 2025), Ch. 3"
related:
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]]"
tags:
  - ai
  - ai-engineering
  - evaluation
  - llm-as-a-judge
  - calibration
created: 2026-12-22
updated: 2026-12-24
---

# LLM as a Judge and Human Calibration

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#04 — Evaluation, observability, and alignment|Evaluation, observability, and alignment]]

> [!abstract] Abstract
> LLM-as-a-judge extends evaluation to open-ended qualities that code cannot check, but a judge score is a noisy classifier output until it is calibrated against human labels [1][2]. Zheng et al. document systematic judge biases in MT-Bench and Chatbot Arena, including position bias, self-enhancement bias, and verbosity bias, while Shankar et al. show that rubric criteria themselves drift and must be validated collaboratively with humans [2][3]. This concept develops judge-prompt anatomy, train/dev/test calibration splits, human agreement with Cohen's kappa, and the Rogan–Gladen bias correction that recovers a true pass rate from a judge's measured TPR and TNR [1][3][4][5].

**In one sentence:** LLM-as-a-judge extends evaluation to open-ended qualities that code cannot check, but a judge is only trustworthy after calibration against human labels, explicit bias controls, and statistical correction for its measured error rates.

**If you remember only one thing:** Treat a judge score as a noisy measurement, not ground truth: estimate its TPR and TNR on a held-out human-labeled test split and apply the Rogan–Gladen correction before you trust an observed pass rate.

> [!info] New to LLM-as-a-judge?
> A judge model is like a new teaching assistant grading essays: you do not trust the first stack of marks. You compare a few dozen of those marks against the professor's gold labels, measure how often the assistant falsely passes and falsely fails good work, and only then use its marks to estimate the class average.

```mermaid
flowchart LR
    A["Human gold labels: balanced calibration set"] --> B["Run judge on labeled traces"]
    B --> C["Measure TPR, TNR, and human kappa"]
    C --> D{"Calibration targets met?"}
    D -->|"No"| E["Revise rubric, prompt, evidence rules, or judge model"]
    E --> B
    D -->|"Yes"| F["Frozen judge on unlabeled eval"]
    F --> G["Observed pass rate p_obs"]
    G --> H["Rogan-Gladen correction + bootstrap CI"]
    H --> I["Ship decision against threshold"]
```
*Figure 1: The judge calibration loop. A judge is validated as a binary classifier on human gold labels before its observed pass rate is corrected for imperfect sensitivity and specificity [1][5].*

## 1. Intuition and mental model

Traditional ML evaluation resembles grading a multiple-choice test: a classifier predicts `spam` or `not_spam`, and checking the label is fast and unambiguous. Foundation models break that model. The smarter the model, the harder its output is to verify; open-ended tasks have many equally valid answers; frontier models are mostly black boxes; and public benchmarks saturate quickly (GLUE gave way to SuperGLUE, NaturalInstructions to Super-NaturalInstructions, MMLU to MMLU-Pro).

Teams under pressure fall back on ad hoc "vibe checks" with a handful of favorite prompts. That hides catastrophic failures such as hallucinated citations, false policy claims, or unsafe advice, and makes iteration slow and unreproducible.

A model-based judge is a fast referee who mostly makes the right call but has habits: it favors the replay it sees first, rewards the longest explanation, and invents a reason when evidence is missing. You calibrate the referee on a set of plays with expert-reviewed outcomes, then correct for the referee's measured error rates when scoring new games. When a criterion can be verified by deterministic code — database rows, tests, schema validity, numeric tolerance, forbidden tools, turn caps, latency limits — use code instead. A judge complements deterministic gates; it does not replace them.

Use model-based graders for nuance, open-ended synthesis, coherence, groundedness, empathy and tone, instruction following with multiple valid implementations, and pairwise preference between candidate responses. Use code for anything deterministic code can check.

## 2. Internal mechanics (deep dive)

### Evaluation taxonomy and judge patterns

A practical evaluation stack combines language-modeling metrics for pretraining, exact evaluation for verifiable outcomes, subjective evaluation through judges, and comparative evaluation through pairwise preference algorithms. This note owns the subjective and comparative branches.

| Pattern | How it works | Good fit | Watch out for |
|---|---|---|---|
| **Isolated per-dimension rubrics** | One focused binary or narrow judge per criterion, each run and calibrated independently | Multi-dimensional tasks such as support quality, research reports, coding style | More judge calls; each criterion needs its own validation set |
| **Natural-language assertions** | A plain-language pass/fail assertion checked against the transcript, such as "Agent quoted the policy before denying the refund" | Behaviors easy for an LLM to verify but hard to regex | Vague wording produces inconsistent verdicts; make the assertion observable |
| **Pointwise (standalone)** | Score a single `(question, answer)` pair on a rubric | Open-ended absolute quality, reference-free production monitoring | Needs a clear rubric and calibration; holistic 1–10 prompts collapse dimensions |
| **Reference-based** | Show a reference answer and ask whether the candidate matches its substance or quality | Tasks with a known exemplar and stable criteria | Reference wording can anchor the judge and reject valid alternatives |
| **Pairwise comparison** | Show answer A and answer B and ask which is better or whether they tie | Comparing two agent versions or candidate prompts when no absolute rubric exists | Position bias and cost; gives relative preference, not absolute pass rate unless anchored to gold |
| **Multi-judge consensus** | Two or three judges with different prompts or model families, aggregated by majority vote, unanimity, or average | High-stakes decisions where one judge's variance is unacceptable | Multiplies cost and latency; report disagreement instead of hiding it |
| **G-Eval** | Generate evaluation steps with chain-of-thought, then weight score tokens by token probability to produce a continuous expected score | Open-ended generation where integer scores create ties | Needs log-probability access; still requires human calibration and bias checks |
| **Unknown escape hatch** | Judge returns `"unknown"` or `"insufficient evidence"` when the transcript lacks the facts needed | All judges, especially with truncated tool outputs or user context | High unknown rates signal missing context or an unanswerable rubric |

*Table 1: Evaluation taxonomy and judge patterns.*

A single holistic prompt that rates an entire interaction from 1 to 10 blends independent dimensions into one number, hides which dimension failed, and gives nothing stable to calibrate. Isolated per-dimension judges are the workhorse: instead of "rate the whole interaction," ask one binary question per criterion and give each verdict its own validation set.

G-Eval (Liu et al., 2023) builds a chain-of-thought evaluation form and scores by the probability-weighted sum of score tokens, $\sum_i p(s_i) \cdot s_i$. That yields a continuous score between integers, reduces ties, and captures judge uncertainty, but requires token log-probabilities and does not remove the need for human calibration.

The unknown escape hatch is a correctness feature. If the transcript omits the tool result the judge needs, forcing pass or fail produces a hallucinated judgment. Track the unknown rate and inspect those traces for missing evidence.

### Why judges work, and the limits of that evidence

AI as a judge uses a foundation model to evaluate another model's output. It gained rapid adoption (58% of evaluations on one major LLM tooling platform in 2023) because it is fast, relatively cheap versus human annotators, flexible enough to grade custom criteria, and **reference-free** — usable directly on production traffic where ground truths do not exist.

Studies show strong judges track humans reasonably well: on MT-Bench, GPT-4 agreed with humans 85% of the time (higher than inter-human agreement of 81%), and AlpacaEval's judge achieved a 0.98 correlation with the human-ranked Chatbot Arena leaderboard. Judges can also emit rationales, making audits easier.

An AI judge is **not just a model** — it is the tuple `(model + prompt + sampling parameters)`. Changing any of the three creates a different judge, so lock and version all three. Never trust a judge whose model and prompt you cannot inspect. Built-in metric names are not standardized: `faithfulness` is 1–5 in MLflow, 0/1 in Ragas, and YES/NO in LlamaIndex, so scores cannot be compared across tools and silently editing a judge prompt invalidates month-over-month trends. Set low or zero temperature to reduce run-to-run variance; adding rubric examples raised GPT-4 consistency from 65% to 77.5% on MT-Bench at the cost of roughly 4× prompt tokens.

Running a judge to grade three criteria multiplies API calls by four. Mitigate with random spot-checking, smaller specialized judges, or offline batch scoring to avoid inline latency.

### The four components of a calibratable judge prompt

A judge prompt you can calibrate has four parts. Leave any part out and the model fills the gap with its own assumptions, which is where bias and inconsistency enter.

1. **Role, task, and narrow criterion in context.** Name the single failure mode and provide the context needed: the task specification, client persona, transcript with tool calls and results, and any final environment state. Ask one well-scoped question ("did the agent acknowledge the customer's frustration before explaining the outcome?") rather than "is the response good?". State the judge's role and scope explicitly and forbid grading other dimensions.
2. **Binary Pass/Fail definitions with crisp boundary rules.** State what Pass means, what Fail means, and how to handle borderline cases that split annotators. A definition lifted from an error-analysis failure mode is precise enough to calibrate. Require a verbatim evidence quote and explicit rules: pass only when evidence clearly satisfies the criterion; fail when evidence clearly violates it or a required element is absent; unknown when evidence is missing.
3. **Curated few-shot examples from the train split.** Show one clear Pass and one clear Fail illustrating the boundary, plus any edge cases the rubric handles. Label them exactly as a human would and exclude them from dev and test. Few-shot examples with rationales for each score band help; avoid vague words such as "quality".
4. **Structured output with reasoning before the verdict.** Require a machine-readable JSON object whose first fields are evidence and reasoning and whose last field is the verdict. Models generate tokens in order, so requiring evidence and reasoning first makes the model commit to its observation before its label. Validate strictly and reject or retry malformed outputs instead of parsing loosely.

**Bad:** `"Rate this answer from 1 to 100 on how good it is."`

**Good:** `"Evaluate whether every factual claim in the Answer is supported by the Context. Output a JSON object with 'verdict' ('SUPPORTED' or 'UNSUPPORTED') and 'reason' quoting the exact unsupported claim. Example 1 (UNSUPPORTED): ... Example 2 (SUPPORTED): ..."`

A production-ready schema has three fields: a verbatim evidence quote (empty only when evidence is absent), a short reasoning chain, and a three-valued verdict.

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

The matching Pydantic model gives local validation and generates the same JSON schema for tool calling or structured output modes:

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

Parse raw output with `JudgeVerdict.model_validate_json(raw_text)` and reject any object with a missing field, an invalid verdict, or an empty quote paired with a definite verdict.

A complete judge prompt template:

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

A valid response for a satisfied criterion:

```json
{
  "evidence_quote": "I'm sorry your order arrived damaged — I'd be frustrated too. I've issued a full refund of $64.50.",
  "reasoning": "The agent explicitly acknowledges the customer's frustration before explaining the refund, which satisfies the criterion.",
  "verdict": "pass"
}
```

### Known judge biases and mitigations

Zheng et al. (2023) documented biases that make prompt and validation design mandatory. Treat each bias as a hypothesis to test on the validation set, not a reason to abandon LLM grading.

| Bias | What it looks like | Mitigation |
|---|---|---|
| **Position bias** | In pairwise comparison the judge favors first (or last) response regardless of quality; GPT-4 did this on roughly 26% of judgments even for equal-quality responses | Evaluate both orders, A/B and B/A, on the same pair; keep a preference only when both orders agree; record a tie or call a third judge when they disagree |
| **Verbosity bias** | Longer, more detailed answers score higher even when extra text is redundant or wrong; Wu and Aji (2023) showed GPT-4 and Claude-1 favoring ~100-word answers with errors over concise ~50-word correct answers | Write an explicit concision rubric; normalize or cap length where the product values brevity; include long-but-wrong and short-but-correct calibration examples; test on length-matched pairs |
| **Self-preference / self-enhancement bias** | Judge favors outputs from its own model family or phrasing style; in Zheng et al. GPT-4 boosted its own win rate ~10% and Claude-v1 ~25% | Use a judge from a different model family than the agent under test; blind the judge to model identity; validate with a second-family judge; use multi-judge consensus for high stakes |
| **Inconsistency** | Probabilistic judge assigns different scores on repeated runs | Set temperature to 0; add anchored rubric examples; rerun stability checks |
| **Sycophancy and format bias** | Confident tone, markdown formatting, flattering language, or leading prompts sway the verdict | State that confidence and formatting are not evidence; require a verbatim evidence quote; vary formatting in validation; avoid leading rubric wording |
| **Leniency and central tendency** | Judge passes nearly everything or avoids extreme scores | Use binary verdicts with explicit criteria; anchor calibration with known failures; measure TPR and TNR separately per criterion |
| **Criteria ambiguity and drift** | Judges or rubrics define the same metric name differently or silently change wording over time; Shankar et al. (2024) call the iterative discovery of criteria "criteria drift" | Pin judge model, prompt, and sampling parameters; version rubrics; never compare scores across incompatible tools; freeze a test split while iterating |

*Table 2: Known judge biases and mitigations.*

Position bias is especially damaging because it can invent a preference where none exists. If a pairwise judge picks A over B 60% of the time in one order and B over A 60% in the swapped order, the apparent preference is an artifact of presentation. Averaging orders or treating disagreement as a tie removes the artifact.

### Specialized judges and smaller models

You do not always need a frontier model as judge. Three setups are common: a stronger judge grading a cheaper production model offline or on a sample, self-evaluation for sanity checks and iterative revision, and small specialized judges trained narrowly for one rubric.

- **Reward models:** take `(prompt, response)` and output a scalar score, such as Google's **Cappy**, a lightweight 360M-parameter scorer returning `0–1`.
- **Reference-based judges:** compare a candidate to a reference plus rubric, such as **BLEURT** (roughly `-2.5` to `1.0`) or **Prometheus** (takes prompt, response, reference, and rubric; scores 1–5).
- **Preference models:** take `(prompt, response_1, response_2)` and predict human preference plus rationale, such as **PandaLM** and **JudgeLM**.

### Judge data splits: train, dev, and test

Designing a judge resembles training a classifier, except you "train" by choosing examples and editing instructions instead of updating weights. Split human-labeled traces into three disjoint sets so measured accuracy is a real generalization estimate.

| Split | Share of labeled traces | Role | Rule |
|---|---|---|---|
| **Train** | 10–20% | Pool for few-shot demonstrations | Clear Pass and Fail cases illustrating failure-mode boundaries |
| **Dev** | 40–45% | Rerun after every prompt edit and compare judge decisions with human labels | Never placed in the prompt; used for iterative tuning |
| **Test** | 40–45% | Untouched held-out set used once the prompt is frozen | Never inspected during prompt development; source of final TPR and TNR |

*Table 3: Judge data splits: train, dev, and test.*

In-context learning saturates after a small number of well-chosen examples (roughly one to eight shots), so allocate most labels to evaluation rather than demonstrations. Balance dev and test with **30–50 Pass and 30–50 Fail** examples each, typically **100–200 labeled traces** total (50–100 balanced traces per criterion). That balance is not production prevalence; it exists to estimate TPR and TNR with enough precision, and the bias correction later reintroduces the real base rate.

Leakage is the main failure mode. Any trace used as a few-shot example must be excluded from dev and test, and a test example must never guide a prompt edit. Reporting dev accuracy as final performance is a common, misleading mistake.

Stratify by task type, difficulty, agent version, and edge cases such as missing tool outputs or partial completion. Have two annotators label each trace independently, then adjudicate disagreements to create gold labels. Label at the criterion level, matching how the judge will be used.

### Choosing annotators

| Dimension | Crowdsourcing | Domain experts (SMEs) |
|---|---|---|
| **Best for** | High-volume, concrete, low-context criteria such as tone, clarity, formatting, obvious factual errors | High-stakes, technical, ambiguous, or regulated criteria such as security findings, financial or medical content, complex code review |
| **Cost and speed** | Cheaper and faster to scale; needs qualification tasks and gold checks | Slower and more expensive; limited expert availability |
| **Quality risks** | Variable skill, speed incentives, label noise, weak adherence to subtle rubrics | Fatigue and genuine expert disagreement; hard to scale or turn around |
| **How to use them** | Qualification tests, overlapping items, spot checks, agreement monitoring | Rubric design, adjudication of disagreements, gold sets, periodic audits |

*Table 4: Choosing annotators.*

Crowdsourcing works when a short training guide and concrete rubric let a non-expert reach the same verdict as an expert. Domain experts are necessary when criteria depend on specialized knowledge or carry regulatory or safety consequences. In both cases, measure agreement rather than assuming it.

### Iterative prompt refinement on the dev split

Let $P$ be the number of human-labeled Pass examples and $p$ the number the judge also called Pass; let $F$ be the number of human-labeled Fail examples and $f$ the number the judge called Fail. Then:

$$
\text{TPR} = \frac{p}{P}, \qquad \text{TNR} = \frac{f}{F}.
$$

Inspect disagreement cases after each round: false passes (judge Pass, human Fail) and false fails (judge Fail, human Pass). They point to ambiguous criteria, missing edge cases, or unseen examples. Clarify wording, add a boundary rule, or pull an illustrative example from the train split into the prompt, then rerun on the same dev set.

Stop when TPR and TNR both clear your target, for example **above 90%**, or when performance stabilizes at a tolerable level. Thresholds depend on error cost: raise the TNR target when missing a real failure is expensive; raise the TPR target when rejecting good outputs is expensive. Separate TPR and TNR targets are more actionable than optimizing one combined score such as F1.

If alignment stalls, escalate in order before adding more labels:

1. **Decompose an overloaded criterion into atomic binary checks.** Split a compound failure mode into smaller judges, each with one observable question and its own calibration.
2. **Clean the human labels and fix the rubric.** Review disputed labels and ambiguous wording; if annotators disagree with each other, no judge change will fix that.
3. **Upgrade the judge model.** Move to a more capable or newer model when the criterion is clear but the judge keeps missing subtle cases.

### Measuring human-human agreement with Cohen's kappa

Raw agreement is the proportion of traces where two raters gave the same label. It is misleading when one label dominates: two raters who always say "pass" agree almost perfectly without demonstrating skill. Cohen's kappa corrects for chance agreement between two peers:

$$
\kappa = \frac{p_o - p_e}{1 - p_e}
$$

Here $p_o$ is observed agreement, $p_e$ is the agreement expected from each rater's marginal label frequencies, $\kappa = 1$ is perfect agreement beyond chance, and $\kappa = 0$ is chance-level agreement. For two raters and binary labels, build a 2×2 confusion matrix and compute expected agreement from row and column totals.

| | Rater B: pass | Rater B: fail | Row total |
|---|---|---|---|
| **Rater A: pass** | 40 (a) | 10 (b) | 50 |
| **Rater A: fail** | 5 (c) | 45 (d) | 50 |
| **Column total** | 45 | 55 | 100 |

*Table 5: Measuring human-human agreement with Cohen's kappa.*

Observed agreement is $p_o = (40 + 45) / 100 = 0.85$. Expected chance agreement is $p_e = (50/100)(45/100) + (50/100)(55/100) = 0.225 + 0.275 = 0.50$. Therefore $\kappa = (0.85 - 0.50) / (1 - 0.50) = 0.35 / 0.50 = 0.70$.

| Cohen's kappa | Conventional interpretation |
|---|---|
| Below 0 | Poor (worse than chance) |
| 0.00–0.20 | Slight |
| 0.21–0.40 | Fair |
| 0.41–0.60 | Moderate |
| 0.61–0.80 | Substantial |
| 0.81–1.00 | Almost perfect |

*Table 6: Measuring human-human agreement with Cohen's kappa.*

A kappa of 0.70 is substantial agreement, a reasonable target before annotators adjudicate remaining disagreements into gold labels. The bands are conventions, not laws; reproducibility in the task domain matters more.

Kappa has two important limits. It is defined for two raters and categorical labels: use weighted kappa for ordinal scales with more than two levels, **Fleiss' kappa** for more than two raters, or **Krippendorff's alpha** for broader missing-data and multi-rater designs. It also suffers from the **prevalence paradox**: when 95% of traces pass, two raters can agree on 95% of traces while kappa stays modest because chance agreement is already high (about 0.905, giving $\kappa \approx 0.47$). Always report raw agreement, kappa, and class-specific rates together, and balance the validation set.

For ranked or continuous scores, use rank correlation instead of kappa. Spearman's $\rho$ is the Pearson correlation of the two raters' ranks and measures monotonic association; for untied ranks it reduces to $\rho = 1 - \frac{6\sum d_i^2}{n(n^2 - 1)}$. Kendall's $\tau$ compares concordant and discordant pairs, $\tau = (C - D) / \binom{n}{2}$ before tie corrections, and is more robust with small samples and many ties. Report either with a confidence interval or bootstrap range, because 50–100 traces leave wide uncertainty.

### Why TPR and TNR, not kappa, validate a judge

Cohen's kappa measures agreement between two peers, neither of which is assumed correct, so it fits two humans refining a rubric. Validating a judge against gold labels asks a different question: does the judge recover the true answer, and when it is wrong, which direction does it err? Kappa collapses both error directions into one symmetric statistic, hides whether false positives or false negatives dominate, and cannot be plugged into a bias-correction formula. A high kappa still leaves you unable to correct an observed pass rate.

Use **TPR** (sensitivity), the share of truly passing traces the judge calls Pass, and **TNR** (specificity), the share of truly failing traces the judge calls Fail. Low TPR means the judge misses good outputs; low TNR means it waves bad outputs through. Both rates feed directly into the Rogan–Gladen correction. Precision and recall per class are valid but depend on validation class balance and do not align as cleanly with correction, so report TPR and TNR as primary judge-validation metrics.

> [!warning] Technical rigor note: two cross-track divergences to keep straight
> **1. Binary Pass/Fail versus Likert 1–5 rubrics.** Default to binary Pass/Fail (or at most crisp, strictly anchored categories such as supported / unsupported / unknown) for calibratable production metrics. Likert 1–5 scales compress variance, invite central-tendency behavior, and do not support clean TPR/TNR calibration unless every band is strictly anchored with boundary examples. Narrow discrete scales can be acceptable when criteria are unambiguous, but binary verdicts remain the safest calibration target.
>
> **2. TPR/TNR versus Cohen's kappa (fixing a common conflation).** Use **Cohen's κ, Fleiss' κ, or Krippendorff's α** to measure *human-to-human* annotator agreement, where neither human is absolute ground truth. Do **not** use kappa as the primary validation metric for an LLM judge against gold human labels — judge accuracy requires asymmetric **TPR and TNR**, which quantify both error directions separately and feed directly into bias correction. Statements that describe judge calibration as "Cohen's κ and Rogan–Gladen" conflate inter-annotator reliability with judge validity; report human agreement with kappa and judge performance with TPR/TNR.

### From judge accuracy to true pass rate: Rogan–Gladen correction

Even a judge that agrees with humans 85% of the time can badly distort the pass rate, because pass rate is a prevalence and an imperfect classifier adds false positives from the failure class while dropping false negatives from the success class. When the true pass rate is far from 50%, one error type can dominate.

Define a gold positive as a human adjudicator determining that the agent truly succeeded, and a judge positive as the judge returning `pass`:

- **True Positive Rate (TPR)** or sensitivity: $P(\text{judge pass} \mid \text{truly pass}) = \text{TP} / (\text{TP} + \text{FN})$.
- **True Negative Rate (TNR)** or specificity: $P(\text{judge fail} \mid \text{truly fail}) = \text{TN} / (\text{TN} + \text{FP})$.
- **False positive rate:** $1 - \text{TNR} = \text{FP} / (\text{TN} + \text{FP})$.
- **Observed judge pass rate $p_{\text{obs}}$:** share of trials the judge labels `pass` on an unlabeled evaluation set.

If the true pass rate is $\pi$ and TPR and TNR are stable across the task distribution:

$$
p_{\text{obs}} = \text{TPR} \cdot \pi + (1 - \text{TNR})(1 - \pi).
$$

Solving for $\pi$ gives the Rogan–Gladen bias-corrected pass rate:

$$
\hat{\theta} = p_{\text{adj}} = \frac{p_{\text{obs}} - (1 - \text{TNR})}{\text{TPR} + \text{TNR} - 1} = \frac{p_{\text{obs}} + \text{TNR} - 1}{\text{TPR} + \text{TNR} - 1}.
$$

The denominator is Youden's $J = \text{TPR} + \text{TNR} - 1$. It must be positive; a judge with $\text{TPR} + \text{TNR} \le 1$ is no better than chance and cannot be corrected. Abort when the denominator falls below 0.05, and clip the corrected estimate to $[0, 1]$.

#### Four-step estimation procedure

1. **Measure judge accuracy on the test split.** Compare judge verdicts with human labels on the untouched test set and compute TPR and TNR.
2. **Observe the raw pass rate on the unlabeled set.** Run the judge on $m$ new, unlabeled traces and let $k$ be the number labeled Pass; $p_{\text{obs}} = k / m$.
3. **Apply the Rogan–Gladen correction.** Compute $\hat{\theta}$ and clip to $[0, 1]$; abort if Youden's $J$ is below 0.05.
4. **Quantify uncertainty with a bootstrap confidence interval.** Resample the test set $B$ times with replacement, recompute TPR and TNR on each resample, and reapply the correction to get a distribution of $\hat{\theta}^*$. The 2.5th and 97.5th percentiles form the 95% confidence interval.

Resampling the test set captures uncertainty from the judge's validation labels while holding $p_{\text{obs}}$ fixed. A stricter joint bootstrap resamples both the test set for TPR/TNR and the unlabeled set for $p_{\text{obs}}$ in the same iteration, adding uncertainty from the $m$ unlabeled traces; use it when that batch is small.

#### Worked numeric example: an 85%-accurate judge on a 10%-pass agent

A balanced validation set of 50 truly passing and 50 truly failing traces yields $\text{TPR} = 0.90$ and $\text{TNR} = 0.80$. Average accuracy on that balanced set is $(0.90 + 0.80) / 2 = 0.85$. Now run the judge on production traces where the true pass rate is only 10%:

$$
p_{\text{obs}} = 0.90(0.10) + 0.20(0.90) = 0.09 + 0.18 = 0.27.
$$

The apparent pass rate is 27%, nearly three times the true rate. Plug into Rogan–Gladen:

$$
\hat{\theta} = \frac{0.27 - (1 - 0.80)}{0.90 + 0.80 - 1} = \frac{0.27 - 0.20}{0.70} = \frac{0.07}{0.70} = 0.10.
$$

The correction recovers the true 10% pass rate. The distortion came from the judge passing 20% of truly failing traces: on a population that is 90% failures, that false-positive rate adds 18 percentage points, far outweighing the 1 percentage point lost to false negatives.

| True pass rate $\pi$ | Observed judge pass rate | Rogan–Gladen corrected rate |
|---|---|---|
| 10% | 27.0% | 10.0% |
| 20% | 34.0% | 20.0% |
| 25% | 37.5% | 25.0% |
| 50% | 55.0% | 50.0% |

*Table 7: Worked numeric example: an 85%-accurate judge on a 10%-pass agent.*

At high pass rates the distortion flips direction: if the true rate is 80%, the observed rate is 76% because the judge misses 10% of true passes, and the correction raises it back to 80%. The direction and size of bias depend on both error rates and the base rate.

The correction is only as good as its inputs. Estimate TPR and TNR on a validation set representing production task distribution, remember that 50–100 labels leave several points of sampling uncertainty, propagate that uncertainty with a bootstrap interval, clip to $[0, 1]$, and recompute calibration whenever the task mix, prompt, or judge model changes. A balanced validation set is efficient for estimating TPR and TNR separately but does not exempt you from checking that the rates transport to live traffic.

### Calibration loop diagram

```mermaid
flowchart LR
    A["Human gold labels (50–100 balanced traces)"] --> B["Run judge on labeled traces"]
    B --> C["Confusion matrix: TPR, TNR, kappa for humans"]
    C --> D{"Agreement targets met?"}
    D -->|"No"| E["Refine rubric, prompt, evidence rules, or judge model"]
    E --> B
    D -->|"Yes"| F["Frozen production judge"]
    F --> G["Observed pass rate p_obs"]
    G --> H["Rogan–Gladen correction with bootstrap 95% CI"]
    H --> I["Ship decision against threshold"]
    F -.->|"periodic spot-checks and re-calibration"| A
```

*Figure 2: The calibration loop from human gold labels to TPR/TNR, judge refinement, and frozen deployment with periodic re-calibration [1].*

Explicit deployment targets might be, for example, human-human kappa at least 0.70 per criterion, judge TPR and TNR at least 0.85, and unknown rate under 10%. If a criterion misses target, inspect disagreements first: often the rubric is ambiguous and the humans disagree with each other, in which case no judge modification will fix it.

### Python implementation: TPR/TNR, correction, and bootstrap intervals

The module computes TPR and TNR from human gold labels and judge labels, applies the Rogan–Gladen correction with a denominator guard, and builds both test-only and joint bootstrap confidence intervals using only the standard library.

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

The test-only bootstrap captures uncertainty from having only 100 labels; it does not capture sampling noise in the unlabeled batch or distribution shift between validation and production. The joint bootstrap widens the interval when the unlabeled batch is small. Pair either interval with periodic human spot checks on live traffic.

Use the interval's position relative to your threshold to decide whether to ship. If the lower bound of the 95% interval is at or above the threshold, ship with confidence because even the pessimistic estimate clears the bar. If the upper bound is below the threshold, do not ship. If the interval straddles the threshold, the evidence is inconclusive: collect more test labels, improve TPR and TNR (improving TPR narrows the interval most), or gather more unlabeled traces, then decide from the cost of being wrong. An interval such as `[0.81, 0.93]` around 0.87 misses a 0.85 threshold at the low end, while `[0.85, 0.89]` gives enough evidence to act.

### Comparative evaluation and ranking models

Often you do not need an absolute score so much as to know **which model is better** on a fixed test split of prompts. Pointwise evaluation scores models separately and sorts numbers. Comparative evaluation puts two models head-to-head on the same prompt and asks a human or AI judge to pick a winner or declare a tie. Subjective comparisons are easier for humans than assigning absolute scores, especially when outputs exceed an annotator's ability to write from scratch, and comparative evaluation resists benchmark saturation as stronger models enter the pool.

Comparative evaluation differs from **A/B testing**: in A/B testing a user sees only one model at a time; in comparative evaluation the evaluator sees both outputs side by side. Only collect preference votes when voters can actually judge quality (copywriting, drafting assistance). Asking a non-expert to choose between conflicting medical or math answers produces noisy or dangerous preference signals.

```mermaid
flowchart LR
    A["User Prompt"] --> B["Sample 2 Anonymous Models"]
    B --> C["Side-by-Side Responses"]
    C --> D["Human or AI Vote (A / B / Tie)"]
    D --> E["Match Log (A, B, Winner)"]
    E --> F["Bradley-Terry Rating Fit"]
    F --> G["Ranked Leaderboard"]
```

*Figure 3: Pairwise comparative evaluation: anonymous model samples, votes, and a Bradley–Terry leaderboard fit with known position and style biases [2].*

Every match yields `(Model A, Model B, Winner)`. With two models, the higher win rate wins. With $N$ models there are $\binom{N}{2} = N(N-1)/2$ pairs; for example, 57 models produce 1,596 pairs, making raw head-to-head tables hard to read. Rating algorithms compress match history into a scalar skill score so a higher-ranked model is predicted to beat a lower-ranked model more than 50% of the time:

- **Elo** updates scores sequentially after each match, making it sensitive to the **order** in which matches arrive.
- **Bradley–Terry** fits all model scores jointly from the full match matrix using maximum likelihood estimation, eliminating match-order sensitivity. **LMSYS Chatbot Arena** originally used Elo before switching to Bradley–Terry (scaling outputs to resemble familiar Elo ratings).

Key challenges of comparative evaluation:

- **Scalability and transitivity:** pairs grow quadratically with model count. Rating algorithms rely on transitivity (if A > B and B > C, assume A > C) to avoid comparing every pair directly, but human preferences and multi-topic model strengths are often non-transitive. Active matching can sample pairs with highest uncertainty instead of randomly. Adding a new private model requires matching it against existing models, unlike pointwise benchmarks.
- **Standardization and prompt skew:** crowdsourced arenas capture wild prompts, including noise. In 33,000 public Chatbot Arena prompts (2023), 180 were literally "hello" or "hi," and one riddle appeared 44 times. Simple prompts fail to separate strong models, while casual voters may reward polished wrong answers or downvote appropriate safety refusals. Filtering for hard prompts or using trained domain evaluators helps at higher cost.
- **Comparative versus absolute performance:** a ranking says B beats A, not whether either is good enough for production. B beating A 51% of the time could mean both are great, both are broken, or B solves 1% more support tickets. Cost-benefit math requires absolute metrics alongside rankings.

> [!question]- Think first: A task checks both that an order was canceled in the database and that the agent explained the cancellation clearly. Which checks should be code-based, and which should use a judge?
> **Solution:** **Answer:** The cancellation is a code-based outcome state check against the orders table plus a tool-argument check on the cancel call. The explanation is a model-based rubric dimension evaluated only after deterministic gates pass.
>
> **Why:** Deterministic facts belong in code; subjective explanation quality needs a judge, and gating the judge behind deterministic checks avoids paying for LLM judgment on failed trials.

Calibration also depends on how you partition the labeled traces. The next checkpoint turns to the train/dev/test split that protects measured accuracy from leakage.

> [!question]- Think first: You have 160 human-labeled traces and keep editing your judge prompt after checking its verdicts on 80 of them. Which split absorbs your edits, and what are the other two splits for?
> **Solution:** **Answer:** The 80 inspected traces are the dev split. The train split (roughly 16–32 traces) supplies few-shot examples that never appear in dev or test, and the held-out test split (roughly 64–72 traces) stays untouched until the prompt is frozen, when you measure final TPR and TNR there.
>
> **Why:** Disjoint splits prevent leakage and overfitting; evaluating on traces that guided prompt edits inflates TPR and TNR.

With a frozen judge and clean splits, the last step is converting the judge's observed pass rate into a corrected prevalence estimate. The final checkpoint exercises that arithmetic.

> [!question]- Think first: A calibrated judge has TPR 0.90 and TNR 0.80. On production traces, the judge labels 27% as passing. What is the bias-corrected true pass rate, and why is the observed rate so far off?
> **Solution:** **Answer:** The corrected rate is $(0.27 - (1 - 0.80)) / (0.90 + 0.80 - 1) = 0.07 / 0.70 = 0.10$, or 10%. The judge's 20% false-positive rate on a 90%-failure population adds 18 percentage points of apparent passes, inflating a 10% true pass rate into 27%.
>
> **Why:** Imperfect classification distorts prevalence when the true base rate is far from 50%; the false-positive contribution scales with the size of the failure class.

## 3. Cross-domain connections

- [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions workflows and reusable pipelines]] — running judge calibration and eval gates as deterministic CI jobs with pinned model versions.
- [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk architecture and SPL essentials]] — sampling production traces, bucketing failures, and building quality dashboards and alerts around judge scores.
- [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] — the same metrics, alerting, and threshold discipline for online judge quality signals.
- [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as code compliance and FinOps]] — treating evaluation thresholds and calibration evidence as enforceable, auditable policy gates.
- [[Core Knowledge/High Availability/01_HA_Fundamentals|High-availability fundamentals]] — applying statistical confidence intervals and fail-safe gating logic to release decisions.

## 4. Common traps and troubleshooting

**Bad:** Tuning the judge prompt after inspecting the test split. **Good:** iterate only on dev, freeze the prompt, then measure TPR and TNR once on the untouched test split.

**Bad:** Reporting raw judge pass rate from a noisy judge. **Good:** apply Rogan–Gladen correction with a bootstrap 95% confidence interval and decide from the lower bound against the threshold.

**Bad:** A validation set with 57 passes and 3 failures. **Good:** 30–50 Pass and 30–50 Fail examples in each of dev and test; otherwise TNR swings wildly per label and kappa suffers the prevalence paradox.

**Bad:** Using kappa to validate a judge against gold labels. **Good:** use kappa for human-to-human agreement and TPR/TNR (plus Rogan–Gladen) for judge validation.

**Bad:** Asking a judge for a holistic 1–10 score. **Good:** one isolated binary or three-valued criterion per judge, each calibrated independently.

**Bad:** Showing the verdict field first in the JSON schema. **Good:** require `evidence_quote` and `reasoning` before `verdict`; reject a definite verdict with an empty quote.

**Bad:** Using the same model family as both agent and judge in a high-stakes comparison. **Good:** cross-family judge or multi-judge consensus, blinded to model identity, with A/B order swapping.

| Symptom | Likely cause | Fix |
|---|---|---|
| Judge always passes or always fails | Leniency or central tendency bias; unrestricted rubric | Binary criteria, anchored known-failure examples, separate TPR/TNR tracking |
| Pairwise winner flips when order swaps | Position bias | Score both orders, keep only agreement, treat disagreement as tie or escalate |
| Long, padded answers win | Verbosity bias | Explicit concision rubric, length-matched calibration pairs, long-but-wrong examples |
| Judge favors outputs from its own vendor | Self-enhancement bias | Cross-family judge, blinded identity, multi-family consensus |
| Scores change after a routine model upgrade | Judge tuple drifted | Pin model version, prompt, and sampling parameters; recalibrate and version |
| Corrected estimate outside expected range | Sampling noise or near-chance denominator | Clip to `[0, 1]`, abort if Youden's J < 0.05, add labels or improve judge |
| High unknown rate | Missing transcript context or truncated tool output | Log tool results in full, inspect unknowns, only use unknown as a real escape hatch |
| Trend line breaks across tools | Criteria ambiguity and metric naming drift | Re-baseline against a fixed judge prompt and scale; never mix incompatible definitions |

*Table 8: 4. Common traps and troubleshooting.*

## 5. Expert judgment (when to use and when not to)

Use an LLM judge when the criterion is real but cannot be expressed as a deterministic rule; gate with code first for everything verifiable. For high-stakes decisions, combine binary per-dimension judges, cross-family consensus, and human calibration on a frozen held-out set. For relative product decisions between two prompts or versions, pairwise comparison with order swapping is stronger; for absolute production pass rates, use calibrated binary judges with Rogan–Gladen correction. For huge evaluation volume with simple concrete criteria, a small specialized reward or preference model can be cheaper than a frontier judge.

| Approach | Cost | Latency | Calibration quality | Best fit |
|---|---|---|---|---|
| Deterministic code / tests | Low | Low | Exact | Verifiable outcomes, schema, state, tool args |
| Frontier LLM judge (isolated binary) | Medium–high | Offline batch | High after TPR/TNR calibration | Nuanced open-ended criteria |
| Small specialized judge (reward / preference model) | Low | Low | Good on its narrow rubric | High-volume narrow scoring |
| Pairwise LLM judge with swap | Medium | Offline batch | Relative preference | Comparing prompts or model versions |
| Multi-judge consensus | High | High | Highest | High-stakes release decisions |
| Human gold labels | Highest | Slow | Reference standard | Calibration set and audits, not every trace |

*Table 9: 5. Expert judgment (when to use and when not to).*

Anti-patterns: trusting a raw score from an uncalibrated judge; using one holistic 1–100 rating for multi-dimensional work; using non-expert preference votes as truth for factual or safety questions; using an Elo delta as evidence of production readiness.

## 6. Sources and evolution

- **Shreya Shankar and Hamel Husain, *Evals for AI Engineers* (O'Reilly, 2026), Ch. 5** — judge design patterns, four-part prompt anatomy, train/dev/test split shares, TPR/TNR validation, Cohen's kappa for human annotators, Rogan–Gladen estimation with bootstrap confidence intervals, criteria drift, and the closed-form calibration Python module.
- **Chip Huyen, *AI Engineering* (O'Reilly, 2025), Ch. 3** — AI-as-a-judge adoption and limitations, the `(model + prompt + sampling parameters)` judge tuple, three judge patterns (pointwise, reference-based, pairwise), specialized judges (Cappy, BLEURT, Prometheus, PandaLM, JudgeLM), concrete bias magnitudes (position, self-bias, verbosity, inconsistency), and comparative ranking with Elo versus Bradley–Terry plus Chatbot Arena caveats.
- **Zheng et al. (2023), MT-Bench and Chatbot Arena** — documented position bias (~26% on equal-quality pairs), self-enhancement bias, verbosity bias, and human agreement benchmarks (85% GPT-4 vs 81% inter-human).
- **Liu et al. (2023), G-Eval** — chain-of-thought evaluation steps and probability-weighted score tokens.
- **Rogan and Gladen (1978)** — prevalence estimation from imperfect screening tests, the correction formula, and Youden's J denominator condition.
- **Anthropic Research — Demystifying evals for AI agents** and **AI Platform Engineering — Observability and continual improvement** — online reference-free judge sampling, failure buckets, the improvement flywheel, and periodic human re-calibration.

## Active recall

**Question 1.** For each criterion, decide whether to use code, an LLM judge, or human gold labels: (a) the ticket row is marked resolved, (b) the agent's explanation is clear and polite, (c) the answer is grounded in the retrieved policy text, and (d) you need to calibrate the judge for criterion (b).

> [!success]- Show solution
> **Answer:** (a) Code-based database state check. (b) Model-based judge calibrated against human labels. (c) Model-based groundedness judge with quoted evidence from the policy tool result, plus code checks for required citations when format is fixed. (d) Human gold labels on a balanced validation set used to measure TPR and TNR for (b).
>
> **Why:** Deterministic facts belong in code; subjective qualities need a judge; the judge itself needs human calibration to be trustworthy.

**Question 2.** A judge prompt asks for `{"verdict": "pass" | "fail", "reasoning": "..."}` with the verdict first and no unknown option. Explain two ways this harms accuracy and rewrite the schema requirements.

> [!success]- Show solution
> **Answer:** Placing the verdict before reasoning encourages the model to choose a label first and rationalize afterward, so reasoning does not ground the verdict. Lacking an unknown option forces a guess when the transcript contains no evidence. Rewrite the schema so `evidence_quote` and `reasoning` come before `verdict`, allow `unknown`, and require a verbatim quote or an explicit empty quote paired with `unknown`.
>
> **Why:** Reasoning tokens generated before the label improve evidence grounding and auditability, and an escape hatch prevents hallucinated verdicts when context is missing.

**Question 3.** A judge validated at TPR = 0.88 and TNR = 0.82 labels 34% of a large unlabeled eval as passing. Compute the bias-corrected pass rate. The bootstrap 95% CI is [0.19, 0.27] and the product threshold is 0.25; what is the ship decision?

> [!success]- Show solution
> **Answer:** $\hat{\theta} = (0.34 + 0.82 - 1) / (0.88 + 0.82 - 1) = 0.16 / 0.70 \approx 0.229$, about 22.9%. The point estimate is below 0.25 but the interval [0.19, 0.27] straddles it, so the decision is inconclusive: collect more test labels, improve TPR/TNR, or gather more unlabeled traces. If the interval were [0.26, 0.31], the lower bound clears 0.25 and you could ship confidently. A denominator below 0.05 aborts correction because the judge is no better than chance.
>
> **Why:** A point estimate can sit on one side of a threshold while its uncertainty spans the boundary; the interval's position relative to the threshold, not just the point estimate, tells you whether you have enough evidence to act.

**Question 4.** Why should you report Cohen's kappa for two human annotators but TPR and TNR for an LLM judge validated against gold human labels? Also name two caveats of the Rogan–Gladen correction.

> [!success]- Show solution
> **Answer:** Kappa measures chance-corrected agreement between two peers, neither assumed to be ground truth, so it fits human-to-human rubric validation (use Fleiss' kappa or Krippendorff's alpha for more raters or broader designs). Validating a judge asks whether it recovers a gold label and in which direction it errs; TPR and TNR quantify both error directions separately and feed directly into bias correction. Two Rogan–Gladen caveats: it requires Youden's $J = \text{TPR} + \text{TNR} - 1 > 0.05$ or the estimate is meaningless, and it only transports while TPR/TNR stay stable across the task and traffic distribution, so you must propagate sampling uncertainty with a bootstrap interval and recalibrate when the model, rubric, or task mix changes.
>
> **Why:** Kappa collapses both error directions into a symmetric agreement score and cannot correct an observed pass rate; TPR and TNR are asymmetric measurement properties of the judge as a classifier. Calibration is only valid on the distribution it was measured on.

## References

[1] **Shreya Shankar and Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Judge prompt anatomy, train/dev/test splits, TPR/TNR validation, criteria drift, and Rogan–Gladen correction with bootstrap confidence intervals.

[2] **Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023).** *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — Measures position bias, self-enhancement bias, and verbosity bias of LLM judges and compares GPT-4 agreement with human agreement.

[3] **Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024).** *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Shows how criteria and judges drift and introduces collaborative criteria refinement on human-labeled data.

[4] **Jacob Cohen (1960).** *A Coefficient of Agreement for Nominal Scales.* Educational and Psychological Measurement, 20(1), 37–46. — Defines the chance-corrected kappa used to validate human-to-human rubric agreement before trusting a judge.

[5] **Walter J. Rogan and Beth Gladen (1978).** *Estimating Prevalence from the Results of a Screening Test.* American Journal of Epidemiology, 107(1), 71–76. — Provides the prevalence correction formula for an imperfect binary classifier and the denominator condition based on Youden's J.

[6] **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — AI-as-a-judge patterns, specialized judges, bias magnitudes, and comparative ranking with Elo and Bradley–Terry.
