---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 5"
  - "Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (2023), arXiv:2306.05685"
  - "Shankar et al., Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences (2024), arXiv:2404.12272"
  - "Rogan & Gladen, Estimating Prevalence from the Results of a Screening Test (1978)"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - llm-as-a-judge
  - calibration
created: 2026-12-22
updated: 2026-12-24
---

# 05 — LLM as a judge and human calibration

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 2 — Grading systems and statistical rigor|Theme 2 — Grading systems and statistical rigor]] · Prev: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]] · Next: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]]

> [!abstract] Abstract
> LLM-as-a-judge extends automated evaluation to open-ended criteria that code cannot check, such as groundedness, tone, coherence, and empathy, but a judge is a noisy classifier whose errors must be measured rather than assumed away [1]. Judge design requires isolated single-criterion rubrics, binary Pass/Fail definitions, curated few-shot examples, evidence-before-verdict structured output, and disjoint train, dev, and test splits validated with true-positive and true-negative rates [1]. Systematic judge biases—position bias measured at roughly 26% on equal pairs, verbosity, self-enhancement, sycophancy, format, and leniency—distort scores unless actively tested and mitigated [2]. Even a validated judge misclassifies traces, so the observed pass rate $p_{\text{obs}}$ must be corrected to the true prevalence with the Rogan-Gladen estimator and reported with bootstrap uncertainty [3][1]. This chapter covers judge construction, split-based validation, bias controls, and bias-corrected pass-rate estimation.

**In one sentence:** LLM-as-a-judge extends evaluation to open-ended qualities that code cannot check, but a judge is only trustworthy after calibration against human labels, bias controls, and correction for its measured error rates.

**If you remember only one thing:** Treat a judge score as a noisy measurement rather than ground truth; estimate its TPR and TNR on human-labeled traces and apply the Rogan-Gladen correction before you trust an observed pass rate.

> [!info] New to LLM judges?
> Think of a strict teaching assistant who grades essays quickly but has quirks: they prefer longer answers, favor essays that open with a confident claim, and sometimes mark the first essay they read higher. You would not fire the assistant, and you would not trust the raw grades either. You would compare the assistant's grades against a small stack of essays the professor graded by hand, measure the assistant's error rates in both directions, and correct for them.

## 1. When a model-based judge earns its cost

Model-based graders earn their cost when a criterion is real but cannot be expressed deterministically: groundedness, coherence, empathy, tone, instruction following with many valid phrasings, or relative preference [1]. When code can verify the criterion—database rows, test suites, schema validity, numeric tolerance, forbidden tools, turn or latency caps—keep it code-based. A judge can support a deterministic eval without replacing it: keep tests and state checks as gates and add a rubric only for the parts requiring human judgment. Large-scale judge studies show that strong models can approximate human preferences at scale, but they exhibit reproducible positional, verbosity, and self-enhancement biases that make validation mandatory [2].

> [!question]- Think first: Your task checks both that an order was canceled in the database and that the agent explained the cancellation clearly. Which checks should be code-based, and which should use a judge?
> **Solution:** The cancellation is a code-based outcome state check against the orders table, plus a tool-argument check on the cancel call. The explanation is a model-based rubric dimension, evaluated only after the deterministic gates pass so you do not pay for an LLM judgment on trials that already failed the outcome.

## 2. Judge design patterns and the four prompt components

Avoid one holistic "rate the interaction 1–10" prompt: it blends dimensions, hides which one failed, and gives nothing stable to calibrate [1]. Use focused patterns: isolated per-dimension rubrics (the workhorse), natural-language assertions, pairwise comparison for relative decisions, reference-based checks, multi-judge consensus for high stakes, probability-weighted token scoring (as in G-Eval-style prompts), and an **`unknown`** escape hatch when the transcript lacks evidence. The full reference table and probability-weighted formula live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]].

Every calibratable judge prompt has four components:

1. A clear single task and criterion in context.
2. Binary Pass/Fail definitions with crisp boundary rules.
3. Curated few-shot examples drawn from the train split.
4. A structured output format that requires an evidence quote and reasoning **before** the verdict.

Make the schema `{evidence_quote, reasoning, verdict: pass|fail|unknown}` with `additionalProperties: false`, and reject a definite verdict paired with an empty evidence quote. Models generate tokens in order, so reasoning-before-verdict commits the judge to its observation before its label and makes every verdict auditable [1].

**Bad:** `Return JSON {"verdict": "pass"|"fail", "reasoning": "..."}` — verdict first, no evidence field, no unknown option.

**Good:** `Return JSON {"evidence_quote": "<verbatim quote from transcript or empty>", "reasoning": "<why the quote satisfies or violates the rubric>", "verdict": "pass"|"fail"|"unknown"}` with `additionalProperties: false`, and a validator that rejects `pass`/`fail` when `evidence_quote` is empty.

## 3. Splits, refinement, and bias controls

Design a judge like a classifier: split human-labeled traces into disjoint **Train (10–20%)** for few-shot examples, **Dev (40–45%)** for prompt edits, and **Test (40–45%)** held out until the prompt is frozen [1]. Balance dev and test with 30–50 Pass and 30–50 Fail each (100–200 labels total). Never use a prompt example in dev or test, and never let a test example guide a prompt edit.

```mermaid
flowchart LR
    H["Human-labeled traces 100-200"] --> T["Train 10-20%: few-shot examples"]
    H --> D["Dev 40-45%: prompt iteration"]
    H --> TE["Test 40-45%: held out until frozen"]
    D --> E["Compute TPR and TNR, inspect false passes and fails"]
    E -->|"Below target: revise rubric or prompt"| D
    E -->|"Targets met and prompt frozen"| TE
    TE --> F["Final TPR and TNR on untouched labels"]
    F --> RG["Rogan-Gladen correction with bootstrap interval"]
```

*Figure 1: Judge validation workflow. Few-shot examples come only from train; prompt edits consume dev feedback; test is opened only after the prompt is frozen, and its error rates feed the Rogan-Gladen correction [1].*

On each dev round, compute $\text{TPR} = p/P$ (true passes the judge calls Pass) and $\text{TNR} = f/F$ (true fails the judge calls Fail), and inspect false passes and false fails [1]. Stop when both clear your target (for example above 90%) or stabilize tolerably. If alignment stalls, escalate in order: decompose an overloaded criterion into atomic binary checks, clean the human labels and rubric, then upgrade the judge model.

Authoring and refining these caveats is itself iterative: disagreement analysis on judge verdicts should feed back into rubric wording and boundary examples, matching the human-validator alignment loop [3].

### Known judge biases

| Bias | What it looks like | Mitigation |
| --- | --- | --- |
| Position bias | Pairwise judge favors the first (or last) response regardless of quality (~26% on equal pairs) | Evaluate both A/B and B/A; keep a preference only when both orders agree; otherwise treat as tie or third judge |
| Verbosity bias | Longer answers score higher even when extra text is padding or wrong | Explicit concision rubric; length-matched calibration pairs; long-but-wrong vs short-but-correct examples |
| Self-enhancement | Judge favors outputs from its own model family or phrasing | Use a different model family for the judge; blind model identity; second-family validation |
| Sycophancy / format | Confident tone, markdown, flattery sway the verdict | State confidence and formatting are not evidence; require verbatim quotes |
| Leniency / central tendency | Judge passes nearly everything or avoids extremes | Binary verdicts, anchored calibration, separate TPR/TNR per criterion |

*Table 1: Five judge biases, their observable symptoms, and concrete mitigations [1][2].*

> [!question]- Think first: You have 160 human-labeled traces and keep editing your judge prompt after checking its verdicts on 80 of them. Which split should absorb your edits, and what are the other two splits for?
> **Solution:** The 80 traces you inspect during prompt edits are the dev split. The train split (roughly 16–32 traces) supplies few-shot examples that never appear in dev or test, and the held-out test split (roughly 64–72 traces) stays untouched until the prompt is frozen, when you measure final TPR and TNR there. Keep both dev and test balanced with 30–50 Pass and 30–50 Fail examples.

## 4. From judge accuracy to true pass rate

Kappa measures human-to-human agreement; judge validation is classification against gold labels [1]. Report **TPR** (share of truly passing traces the judge calls Pass) and **TNR** (share of truly failing traces the judge calls Fail), because error direction matters and these two rates feed the correction.

If the true pass rate is $\pi$, then the observed pass rate is

$$
p_{\text{obs}} = \text{TPR} \cdot \pi + (1 - \text{TNR})(1 - \pi),
$$

and solving for $\pi$ gives the **Rogan-Gladen** bias-corrected pass rate [3][1]:

$$
p_{\text{adj}} = \frac{p_{\text{obs}} - (1 - \text{TNR})}{\text{TPR} + \text{TNR} - 1}.
$$

| Symbol | Meaning | Domain |
| --- | --- | --- |
| $\pi$ | True prevalence (pass rate) in the unlabeled population | $[0, 1]$ |
| $p_{\text{obs}}$ | Observed proportion of traces the judge calls Pass | $[0, 1]$ |
| $\text{TPR}$ | True-pass rate: $P(\text{judge Pass} \mid \text{true Pass})$ | $[0, 1]$ |
| $\text{TNR}$ | True-fail rate: $P(\text{judge Fail} \mid \text{true Fail})$ | $[0, 1]$ |
| $p_{\text{adj}}$ | Bias-corrected estimate of $\pi$ | $[0, 1]$ after clipping |

The denominator is Youden's $J = \text{TPR} + \text{TNR} - 1$; it must be positive (abort if below 0.05, since the judge is near chance). Clip the estimate to $[0, 1]$ and quantify uncertainty with a bootstrap over the labeled test set (or jointly over test and unlabeled traces), reporting the 2.5th–97.5th percentile interval. Ship only when the interval's lower bound clears your threshold; a straddling interval is inconclusive.

Worked example: a balanced validation set gives $\text{TPR} = 0.90$ and $\text{TNR} = 0.80$ (85% accuracy). On a 10%-pass population, the observed pass rate is $0.90(0.10) + 0.20(0.90) = \mathbf{0.27}$. Correcting, $(0.27 - 0.20) / 0.70 = \mathbf{0.10}$ [1]. The judge's 20% false-positive rate adds 18 points on a mostly failing population, nearly tripling the apparent pass rate. The canonical full Python implementation, joint bootstrap, and pitfalls table live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]].

> [!warning] Technical rigor note
> The Rogan-Gladen formula is an algebraic inversion, not a variance-reduction trick: when Youden's $J = \text{TPR} + \text{TNR} - 1$ is small, the denominator amplifies both estimator and sampling noise, so a judge barely better than chance produces wildly unstable corrected rates. Always check that $J$ is comfortably positive, bootstrap the full correction (drawing TPR, TNR, and $p_{\text{obs}}$ jointly from the data), and clip to $[0, 1]$ only for reporting—not before computing intervals [1][3].

Run the correction on every reporting slice with the same care, and present the corrected estimate only with its interval and Youden's $J$.

> [!question]- Think first: A calibrated judge has TPR 0.90 and TNR 0.80. On production traces, the judge labels 27% as passing. What is the bias-corrected true pass rate, and why is the observed rate so far off?
> **Solution:** The corrected rate is $(0.27 - (1 - 0.80)) / (0.90 + 0.80 - 1) = 0.07 / 0.70 = 0.10$, or 10%. When most traces truly fail, the judge's 20% false-positive rate on failures contributes far more apparent passes than the 10% false-negative rate removes, inflating a 10% true pass rate into 27%.

## 5. Worked scenario: validating a judge and correcting its pass rate

Split 160 human-labeled traces into train (16–32), dev (64–72), and test (64–72), balanced by class. Compute TPR and TNR on the untouched test split; run the judge on a large unlabeled set to get `p_obs`; apply the Rogan-Gladen correction; bootstrap a 95% interval; and compare the interval to the shipping threshold. Common pitfalls: tuning the judge on test, ignoring class imbalance, trusting raw uncorrected judge scores, and skipping revalidation when the judge model, rubric, task mix, or traffic distribution changes.

## 6. Runnable implementation: splits, confusion matrix, and bias-swap check

Three small utilities make judge calibration reproducible: a class-balanced train/dev/test splitter, a TPR/TNR confusion-matrix calculator, and an order-swapped consistency check for pairwise verdicts.

```mermaid
flowchart TD
    S["Labeled traces with human truth"] --> SPLIT["Stratified split: train 15%, dev 42.5%, test 42.5%"]
    SPLIT --> PR["Judge prompt with train-only few-shot examples"]
    PR --> CM["Confusion matrix on dev or frozen test"]
    CM --> R["TPR, TNR, false-pass and false-fail counts"]
    P["Pairwise pair A vs B"] --> J1["Judge order A/B"]
    P --> J2["Judge order B/A"]
    J1 --> SW{"Same winner?"}
    J2 --> SW
    SW -->|"Yes"| KEEP["Keep preference or verdict"]
    SW -->|"No"| TIE["Treat as tie or escalate to third judge"]
```

*Figure 2: Judge calibration utilities. Stratified splitting keeps classes balanced across train, dev, and test, confusion-matrix counts yield directional error rates, and order swapping removes position bias from pairwise verdicts [1][2].*

```python
import random
from collections import Counter

def stratified_split(labels: list[str], seed: int = 7
                     ) -> tuple[list[int], list[int], list[int]]:
    rng = random.Random(seed)
    by_class: dict[str, list[int]] = {}
    for idx, y in enumerate(labels):
        by_class.setdefault(y, []).append(idx)
    train, dev, test = [], [], []
    for y, idxs in by_class.items():
        rng.shuffle(idxs)
        n = len(idxs)
        n_train = max(1, round(0.15 * n))
        n_dev = round(0.425 * n)
        train += idxs[:n_train]
        dev += idxs[n_train:n_train + n_dev]
        test += idxs[n_train + n_dev:]
    return sorted(train), sorted(dev), sorted(test)

def confusion_rates(truth: list[str], pred: list[str]) -> dict:
    tp = sum(t == "P" and p == "P" for t, p in zip(truth, pred))
    fn = sum(t == "P" and p == "F" for t, p in zip(truth, pred))
    tn = sum(t == "F" and p == "F" for t, p in zip(truth, pred))
    fp = sum(t == "F" and p == "P" for t, p in zip(truth, pred))
    tpr = tp / (tp + fn) if (tp + fn) else 0.0
    tnr = tn / (tn + fp) if (tn + fp) else 0.0
    return {"tp": tp, "fn": fn, "tn": tn, "fp": fp,
            "TPR": round(tpr, 3), "TNR": round(tnr, 3),
            "accuracy": round((tp + tn) / len(truth), 3)}

def swap_consistent_verdict(order_ab: str, order_ba: str) -> str:
    # Each input is "A", "B", or "tie" for the displayed first/second slot.
    winner_ab = {"A": "first", "B": "second", "tie": "tie"}[order_ab]
    winner_ba = {"A": "second", "B": "first", "tie": "tie"}[order_ba]
    return winner_ab if winner_ab == winner_ba else "tie"

# Balanced validation labels: 50 human Pass, 50 human Fail
truth = ["P"] * 50 + ["F"] * 50
train, dev, test = stratified_split(truth)
print(f"sizes train={len(train)} dev={len(dev)} test={len(test)}")
# Judge on 100 traces: catches 45/50 Pass, 40/50 Fail
pred = ["P"] * 45 + ["F"] * 5 + ["P"] * 10 + ["F"] * 40
print(confusion_rates(truth, pred))
# TPR=0.9 TNR=0.8 accuracy=0.85

# Position-bias check on three pairs: consistent, flipped, consistent
pairs = [("A", "B"), ("A", "A"), ("B", "A")]
verdicts = [swap_consistent_verdict(a, b) for a, b in pairs]
print("swap-consistent verdicts:", verdicts,
      "tie_rate:", round(verdicts.count("tie") / len(verdicts), 2))
# swap-consistent verdicts: ['first', 'tie', 'second'], tie_rate: 0.33
```

The confusion matrix reports TPR = 0.90 and TNR = 0.80 on the balanced set, matching the worked Rogan-Gladen example. A high tie rate under order swapping is direct evidence of position bias: those pairs should not become preference labels until a third judge or atrium-style tie-breaking resolves them [1][2].

## Key takeaways

- Use model-based graders for nuance, open-ended synthesis, tone, empathy, and reasoning quality; use code for anything deterministic code can verify.
- Write each judge prompt with a clear single criterion, binary Pass/Fail boundary rules, curated few-shot examples from the train split, and structured output stating evidence and reasoning before the verdict.
- Split human labels into disjoint train (10–20%), dev (40–45%), and test (40–45%) sets, balance dev and test with 30–50 Pass and 30–50 Fail each, and never reuse a prompt example in an evaluation split.
- Prefer isolated per-dimension binary rubrics, pairwise comparison for relative decisions, and multi-judge consensus for high stakes; give the judge an unknown escape hatch with an evidence quote.
- Test and mitigate position, verbosity, self-enhancement, sycophancy, format, and leniency biases; cross-family judges and A/B order swapping are cheap insurance [2].
- When alignment stalls, decompose the criterion into atomic binary checks, clean the human labels and rubric, or upgrade the judge model before adding labels.
- Validate a judge with TPR and TNR rather than Cohen's kappa: the two rates quantify both error directions and feed bias correction.
- Apply the Rogan-Gladen correction $p_{\text{adj}} = (p_{\text{obs}} - (1 - \text{TNR})) / (\text{TPR} + \text{TNR} - 1)$ before trusting an observed pass rate, bootstrap a 95% interval, and ship only when its lower bound clears the threshold [3].
- Recalibrate whenever the judge model, rubric, task mix, or traffic distribution changes.

## Chapter exam

**Pass bar:** Answer at least 5 of the 7 questions correctly using only this chapter's concepts and formulas, with notes and AI closed; a full pass links back to [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]] Day 5.

### Question 1

For each criterion, say whether you would use a code-based grader, a model-based judge, or a human gold standard: (a) the ticket row is marked resolved, (b) the agent's explanation is clear and polite, (c) the answer is grounded in the retrieved policy text, and (d) you need to calibrate the judge for criterion (b).

> [!success]- Show solution
> **Answer:** (a) Code-based database state check. (b) Model-based judge, calibrated against human labels. (c) Model-based groundedness judge with quoted evidence from the policy tool result, plus code checks for required citations if the format is fixed. (d) Human gold labels on a balanced validation set, used to measure agreement, TPR, and TNR for (b).
> **Why:** Deterministic facts should be checked by code; subjective qualities need a judge; the judge itself needs human calibration to be trustworthy.

### Question 2

A team replaces ten isolated binary judges with one prompt that asks for an overall 1–10 quality score. Name two problems this creates and one way G-Eval changes scoring.

> [!success]- Show solution
> **Answer:** A holistic score blends independent dimensions, so you cannot tell whether a 6 means poor empathy or unsupported claims, and it creates a hidden halo effect that makes calibration against humans difficult. Isolated per-dimension judges produce auditable binary verdicts that can each be validated and corrected. G-Eval instead generates chain-of-thought evaluation steps and computes a probability-weighted expected score over score tokens, giving a continuous score and reducing ties.
> **Why:** Aggregating dimensions inside one model output makes error diagnosis and calibration impossible; reducing each judge to one observable criterion keeps verdicts attributable and measurable.

### Question 3

A judge prompt asks for `{"verdict": "pass" | "fail", "reasoning": "..."}` with verdict first and no unknown option. Explain two ways this harms accuracy and rewrite the schema requirements.

> [!success]- Show solution
> **Answer:** Putting the verdict before reasoning encourages the model to choose a label first and rationalize it afterward, so the reasoning does not ground the verdict; lacking an unknown option forces a guess when the transcript has no evidence. Rewrite the schema so `evidence_quote` and `reasoning` come before `verdict`, allow `unknown`, and require a verbatim quote or an explicit empty quote with `unknown`.
> **Why:** Reasoning tokens generated before the label improve evidence grounding and auditability, and an escape hatch prevents hallucinated verdicts when context is missing.

### Question 4

You have 160 human-labeled traces for a tone judge and want a defensible TPR and TNR. Describe the train, dev, and test split shares, the role of each split, the minimum class counts you need in dev and test, and the leakage rule that protects the final numbers.

> [!success]- Show solution
> **Answer:** Split the 160 traces roughly 10–20% train (16–32 traces), 40–45% dev (64–72), and 40–45% test (64–72). The train split is the pool for few-shot examples, dev is the set you rerun after every prompt edit, and test stays untouched until the prompt is frozen, when you compute final TPR and TNR. Both dev and test need 30–50 Pass and 30–50 Fail examples; across a typical project you want 100–200 labeled traces. Any trace used as a prompt example must stay out of dev and test, and test examples must never guide a prompt edit.
> **Why:** Judge design overfits examples the same way model training does. Disjoint splits with balanced classes give an unbiased alignment estimate and enough failures to estimate TNR precisely.

### Question 5

A judge validated at $\text{TPR} = 0.88$ and $\text{TNR} = 0.82$ labels 34% of a large unlabeled eval as passing, so the bias-corrected pass rate is about 22.9%. The bootstrap 95% confidence interval is $[0.19, 0.27]$, and your product threshold is 0.25. What is the ship decision, and what changes if the interval is $[0.26, 0.31]$ instead?

> [!success]- Show solution
> **Answer:** The point estimate 0.229 is below the 0.25 threshold and the interval $[0.19, 0.27]$ straddles it, so the evidence is inconclusive: collect more test labels, improve the judge's TPR and TNR, or gather more unlabeled traces before acting. With $[0.26, 0.31]$, the lower bound clears 0.25, so you can ship with confidence because even the pessimistic estimate meets the bar. An upper bound below 0.25 would support not shipping, and a denominator $\text{TPR} + \text{TNR} - 1$ below 0.05 aborts the correction because the judge is no better than chance.
> **Why:** A point estimate can sit on one side of a threshold while its uncertainty spans the decision boundary. The interval's position relative to the threshold, not just $\hat{\theta}$, tells you whether you have enough evidence to act.

### Question 6

A pairwise judge picks response A 62% of the time when A is shown first and 38% of the time when A is shown second, and it rates longer answers higher even when the extra text is wrong. Identify both biases and describe the mitigation for each.

> [!success]- Show solution
> **Answer:** The order-dependent swing is position bias; the length preference is verbosity bias. Mitigate position bias by evaluating both A/B and B/A orders, keeping a preference only when both orders agree, and treating disagreement as a tie or escalating to a third judge. Mitigate verbosity bias with an explicit concision rubric, length-matched calibration pairs, and tests that contrast long-but-wrong with short-but-correct answers.
> **Why:** Both are systematic judge biases that can reverse a product decision. Measuring order sensitivity and length sensitivity on the validation set tells you whether the judge is measuring quality or presentation.

### Question 7

A validation set has 57 passing traces and 3 failing traces, and the two annotators agree on 95% of traces. Why are kappa and TNR estimates unreliable here, and what should you change?

> [!success]- Show solution
> **Answer:** With 95% pass base rate, chance agreement is already about $0.95^2 + 0.05^2 = 0.905$, so kappa is only about $(0.95 - 0.905) / (1 - 0.905) \approx 0.47$ despite 95% raw agreement (the prevalence paradox). With only 3 failing traces, TNR has no meaningful precision: each label swings it by about 33 percentage points. Rebuild the validation set with balanced pass and fail traces (for example, 50 of each), stratified by task type and difficulty, and report raw agreement, kappa, TPR, and TNR together.
> **Why:** Kappa and TNR are unstable when one class is rare. Balancing the validation set reduces chance agreement and gives enough failures to estimate the false-positive rate that drives Rogan-Gladen distortion.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models*. O'Reilly Media. ISBN 979-8-341-66072-4. — Chapter 5 covers judge prompt design, train/dev/test splits, TPR and TNR, bias controls, and the Rogan-Gladen correction.

[2] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — analyzes agreement with human judges and documents position, verbosity, and self-enhancement biases in LLM judges.

[3] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann, et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — demonstrates that judge criteria and prompts must be iteratively refined from human disagreements.

[4] Walter J. Rogan, Beth Gladen (1978). *Estimating Prevalence from the Results of a Screening Test.* American Journal of Epidemiology, 107(1), 71–76. DOI: 10.1093/oxfordjournals.aje.a112510 — derives the bias-corrected prevalence estimator for a fallible binary test with known sensitivity and specificity.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/03_Non_Determinism_Pass_Metrics_And_Statistics|03 — Non-determinism, pass metrics, and statistics]] adds multi-trial pass metrics, confidence intervals, and paired significance tests.
