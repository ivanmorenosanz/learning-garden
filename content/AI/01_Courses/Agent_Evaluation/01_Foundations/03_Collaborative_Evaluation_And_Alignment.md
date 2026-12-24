---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 4"
  - "Cohen, A Coefficient of Agreement for Nominal Scales (1960)"
  - "Shankar et al., Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences (2024), arXiv:2404.12272"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - collaborative-evaluation
  - alignment
created: 2026-12-22
updated: 2026-12-24
---

# 03 — Collaborative evaluation and alignment

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 1 — Foundations and error analysis|Theme 1 — Foundations and error analysis]] · Prev: [[AI/01_Courses/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]] · Next: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]]

> [!abstract] Abstract
> Collaborative evaluation converts a failure taxonomy into a shared rubric that multiple annotators apply consistently, using chance-corrected agreement statistics to test whether the rubric is clear before its labels become ground truth [1]. Cohen's kappa adjusts observed agreement for the agreement expected from each rater's marginal label frequencies, which prevents class imbalance from inflating reliability [2][1]. Shankar and Husain prescribe a nine-step workflow of independent annotation, per-criterion agreement measurement, and alignment sessions that refine rubric definitions rather than relitigate individual labels, iterating until each criterion reaches $\kappa \ge 0.6$ [1]. The same human-in-the-loop discipline underpins validator alignment: criteria and judges are revised from observed human disagreements instead of assumed correct at the outset [3]. This chapter covers the benevolent-dictator alternative, the nine-step loop, agreement metrics and their selection, and the facilitation and audit practices that keep gold-standard labels trustworthy.

**In one sentence:** Collaborative evaluation turns a failure taxonomy into a shared rubric that multiple annotators apply consistently, using chance-corrected agreement scores to prove the rubric is clear before its labels become ground truth.

**If you remember only one thing:** Measure agreement per criterion with Cohen's kappa, not percent agreement, and use alignment sessions to fix the rubric rather than to argue about past labels.

> [!info] New to collaborative evaluation?
> Think of a group of teachers grading essays against a shared rubric. If the rubric only says "well written," two teachers may both pass every essay—not because they agree on quality, but because neither has a reason to fail anything. Measuring agreement after subtracting what chance alone would produce, then rewriting the rubric where teachers split, is the difference between a real standard and a mirror of shared habits.

## 1. Choosing an annotation model

Evaluation criteria are subjective and individual judgment is inconsistent, so unreliable labels poison failure-mode counts, automated evaluators, and improvement decisions [1]. The lightest single source of truth is a **benevolent dictator**: one trusted principal domain expert (psychologist for a mental-health assistant, lawyer for legal documents, customer-service director for support). It works when a trusted authority exists, the criteria sit inside their expertise, and labeling volume is manageable. Switch to collaborative annotation when the domain is too complex for one person, criteria are contested, or you must demonstrate rigor.

The conceptual foundation—why evaluation criteria need explicit definitions and how collaborative evaluation connects to error analysis—lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]].

## 2. The nine-step workflow

| Annotation model | When it fits | Main strength | Main risk |
| --- | --- | --- | --- |
| Benevolent dictator | Trusted expert exists; criteria inside their expertise; manageable volume | Fast, single source of truth, low coordination cost | Single point of failure; hidden idiosyncrasies |
| Collaborative annotation | Complex domain; contested criteria; rigor must be demonstrated | Measurable reliability; broader perspective | Coordination cost; needs independent labels and alignment sessions |

*Table 1: Choosing between a benevolent dictator and collaborative multi-annotator alignment [1].*

```mermaid
flowchart LR
    A["1. Assemble annotators"] --> B["2. Draft rubrics"]
    B --> C["3. Select 20-50 traces"]
    C --> D["4. Label independently"]
    D --> E["5. Measure kappa per criterion"]
    E -->|"Below 0.6: iterate"| F["6-8. Alignment session, revise rubric, repeat"]
    F --> C
    E -->|"At least 0.6"| G["9. Freeze rubric and gold-standard labels"]
```

*Figure 1: The nine-step collaborative annotation loop. Steps 1–5 run once per labeling round; steps 6–8 repeat whenever a criterion falls below the $\kappa \ge 0.6$ bar, and step 9 freezes rubrics with a consensus-labeled gold-standard dataset [1].*

1. Assemble two or more annotators with domain expertise or stakeholder perspective.
2. Draft one rubric per criterion with a definition and Pass/Fail examples.
3. Select 20–50 representative traces, including borderline cases.
4. Label independently with no discussion.
5. Measure inter-annotator agreement per criterion.
6. Facilitate alignment sessions one criterion at a time.
7. Revise definitions, examples, and decision rules.
8. Iterate until each criterion reaches Cohen's $\kappa \ge 0.6$.
9. Freeze the final rubrics and produce a consensus-labeled gold-standard dataset.

## 3. Measuring agreement with Cohen's kappa

Percent agreement misleads under class imbalance: if 95% of traces are Pass, two annotators who label everything Pass agree 95% without reading anything [1][2]. Cohen's kappa corrects for the agreement expected from each annotator's marginal distribution over categories.

> [!note] Formal definition — Cohen's kappa
> For two annotators assigning categorical labels to the same $N$ items, let $P_o$ be observed agreement and $P_e$ the agreement expected if each annotator labeled independently according to their own marginal label frequencies. Cohen's kappa is
>
> $$\kappa = \frac{P_o - P_e}{1 - P_e}, \qquad P_e = \sum_{c} P_{1}(c)\, P_{2}(c),$$
>
> where $P_i(c)$ is the proportion of items annotator $i$ assigns to category $c$ [2].

| Symbol | Meaning | Range |
| --- | --- | --- |
| $P_o$ | Observed proportion of items where the two annotators agree | $[0, 1]$ |
| $P_1(c), P_2(c)$ | Marginal proportion of items each annotator assigns to category $c$ | $[0, 1]$ |
| $P_e$ | Chance-expected agreement under independent marginals | $[0, 1]$ |
| $\kappa$ | Chance-corrected agreement; $1$ perfect, $0$ chance, negative below chance | $[-1, 1]$ |

Worked example: 75 both-pass, 10 A-pass/B-fail, 5 A-fail/B-pass, 10 both-fail. Then $P_o = 85/100 = 0.85$, $P_e = (0.85 \times 0.80) + (0.15 \times 0.20) = 0.71$, and $\kappa = (0.85 - 0.71) / (1 - 0.71) \approx \mathbf{0.48}$ [1]. Despite 85% raw agreement, the labels are only moderate and below the 0.6 bar for validating a judge. The full canonical derivation, Landis and Koch bands, targets by use, and the Python implementation live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]].

### Choosing among agreement metrics

| Metric | Use when | Notes |
| --- | --- | --- |
| Cohen's kappa | Two annotators, same items, categorical labels | Default for first-pass binary rubrics |
| Fleiss' kappa | Three or more annotators, every annotator labels every item | Average agreement across items |
| Weighted kappa | Ordinal ratings | Penalizes larger disagreements; prefer binary scales |
| Krippendorff's alpha | Missing labels, any number of annotators, mixed scales | Stricter thresholds; $\alpha \ge 0.8$ reliable |
| Gwet's AC1 | One category dominates and kappa looks artificially low | Chance from average marginals; inspect distribution |

*Table 2: Agreement metrics matched to annotation design and data shape [1].*

Kappa is for humans, not for validating a judge. Once human labels are gold truth, judge validation is a classification problem: report **TPR** and **TNR** (and false-pass versus false-fail rates), not kappa, because error direction matters and TPR/TNR feed the Rogan-Gladen correction.

> [!question]- Think first: Reviewers report 90% raw agreement on a rubric where 95% of labeled traces are Pass. Should you trust the rubric?
> **Solution:** No. With both annotators using roughly 95% Pass and 5% Fail, chance agreement is $0.95^2 + 0.05^2 = 0.905$. An observed 0.90 gives $\kappa = (0.90 - 0.905) / (1 - 0.905) \approx -0.05$: agreement below chance. Compute kappa, inspect the label distribution and the disagreement traces, and revise the rubric before trusting the labels.

## 4. Alignment sessions and rubric refinement

Prepare by sharing IAA scores per criterion, pulling disputed traces, and appointing a neutral moderator [1]. For each disagreement, run the **three-question protocol**: (1) what did each annotator think? (2) where does the rubric fail? (3) what would make future annotators agree? Timebox each disagreement to about five minutes, and make every outcome forward-looking.

Five refinement techniques: clarify wording, add examples, add decision rules, split a criterion into distinct concepts, and acknowledge irreducible ambiguity with a tiebreaker. Trace #23 shows the pattern: an investor asks about a duplex, the reply mentions rental income but also "popular with families" and a "nice backyard." Annotators split because the rubric never said whether family-oriented language serving tenant appeal qualifies. The fix is a decision rule: family features are Pass for an investor only when explicitly connected to rental demand, tenant stability, or property value.

Majority voting is prohibited for rubric refinement—it resolves one label and teaches nothing [1]. Escalate unresolved disagreements to a named authority, document the ruling, and keep an audit trail of every rubric change plus the gold-standard dataset for judge validation, fine-tuning, auditing, and iteration.

> [!question]- Think first: Two annotators disagree on Trace #23, and the lead proposes a majority vote to settle it 2–1. Is that the right move?
> **Solution:** No. Majority voting resolves one trace's label but teaches nothing about why the annotators disagreed, so the same ambiguity will recur. Run the three-question protocol, find the gap in the rubric, and add a decision rule. Keep voting only as a last resort for finalizing labels after the rubric is stable.

### Pitfalls to guard against

Senior practitioners guard against six pitfalls: skipped independent annotation, a vague first rubric, reporting percent agreement only, unmeasured temporal drift (relabel 10–15 anchor traces periodically), synthetic-annotator collusion (shared LLM pre-grading), and arguing about past labels [1].

| Pitfall | Symptom | Countermeasure |
| --- | --- | --- |
| Skipped independence | Annotators discuss before labeling | Label in isolation; discard post-discussion rounds |
| Vague first rubric | Low kappa with no clear contested clause | Draft Pass/Fail examples; refine one criterion at a time |
| Percent agreement only | High agreement under skew | Report chance-corrected $\kappa$ and label marginals |
| Temporal drift | New annotators disagree with old gold labels | Relabel 10–15 anchor traces periodically |
| Synthetic-annotator collusion | Agreement jumps after shared LLM pre-grading | Require independent human labels; audit LLM assistance |
| Arguing past labels | Debate over "should have been" verdicts | Ask what would make future annotators agree |

*Table 3: Six collaboration pitfalls, their symptoms, and countermeasures [1].*

> [!warning] Technical rigor note
> A $\kappa \ge 0.6$ bar is a practical floor, not proof of validity: kappa is sensitive to prevalence and can be depressed when one category dominates, while two annotators sharing the same wrong rubric can still agree strongly. Report the label distribution, per-criterion kappa, disagreement examples, and the annotation protocol alongside the score so a reader can distinguish rubric clarity from shared bias [1][2].

Report these diagnostics together on every annotation round before gold labels are frozen and used to calibrate a later judge.

> [!question]- Think first: Your latest round of labels agrees at $\kappa = 0.91$ after both annotators started using the same LLM to pre-grade traces. Should you trust the rubric now?
> **Solution:** No. That is synthetic-annotator collusion: high agreement reflects the shared LLM's biases rather than genuine human agreement on the rubric. Relabel some traces independently without the shared LLM, recompute kappa, and use only human disagreements for alignment.

## 5. Worked scenario: the Client Persona Match rubric

The initial rubric said only "Pass: tailored to the client's background and goals" with no guidance on mixed responses. Annotator A focused on investment-relevant information (Pass); Annotator B flagged family-oriented language as a mismatch (Fail); Annotator C read the family language as relevant tenant-appeal context (Pass). All three applied the rubric in good faith. Running the three-question protocol exposed that the rubric needed a decision rule on secondary-purpose language. The revised rubric lists concrete content per persona and allows tenant demographics only when explicitly connected to investment value.

**Bad:** replace the rubric with `"Pass if the response seems tailored"` and settle disagreements by majority vote.

**Good:** define `"investor persona match = reply mentions at least one of: cap rate, rental comps, ROI, tenant demand; family-oriented amenities count only when explicitly linked to rental demand or property value"` and verify with a fresh independent labeling round.

## 6. Runnable implementation: chance-corrected agreement statistics

A single small script computes percent agreement, Cohen's kappa for two annotators, and Fleiss' kappa for three or more annotators, so every labeling round can report the same diagnostics.

```mermaid
flowchart LR
    A["Annotator label matrix: items x raters"] --> B["Percent agreement: identical labels"]
    A --> C{"Raters == 2?"}
    C -->|"Yes"| D["2x2 confusion counts and marginals"]
    D --> E["Cohen kappa: (Po - Pe) / (1 - Pe)"]
    C -->|"No: >= 3, complete"| F["Per-item agreement Pi and category shares pj"]
    F --> G["Fleiss kappa: (Pbar - sum pj^2) / (1 - sum pj^2)"]
    E --> H["Compare to kappa >= 0.6 bar per criterion"]
    G --> H
```

*Figure 2: Agreement computation paths for two versus many annotators on complete categorical labels. Percent agreement is reported for transparency, but the chance-corrected kappa drives the rubric decision [1][2].*

```python
from collections import Counter

def percent_agreement(r1: list[str], r2: list[str]) -> float:
    return sum(a == b for a, b in zip(r1, r2)) / len(r1)

def cohen_kappa(r1: list[str], r2: list[str]) -> tuple[float, float, float]:
    n = len(r1)
    po = percent_agreement(r1, r2)
    c1, c2 = Counter(r1), Counter(r2)
    cats = set(c1) | set(c2)
    pe = sum((c1[c] / n) * (c2[c] / n) for c in cats)
    return (po - pe) / (1 - pe), po, pe

def fleiss_kappa(ratings: list[list[str]]) -> tuple[float, float]:
    # ratings: one list of labels per item, same number of raters per item
    n_items = len(ratings)
    n_raters = len(ratings[0])
    cats = sorted({label for row in ratings for label in row})
    p_i = []
    totals = Counter()
    for row in ratings:
        counts = Counter(row)
        totals.update(counts)
        p_i.append((sum(v * v for v in counts.values()) - n_raters)
                   / (n_raters * (n_raters - 1)))
    p_bar = sum(p_i) / n_items
    p_j = {c: totals[c] / (n_items * n_raters) for c in cats}
    p_e = sum(v * v for v in p_j.values())
    return (p_bar - p_e) / (1 - p_e), p_bar

# Worked example: 75 both-pass, 10 A-pass/B-fail, 5 A-fail/B-pass, 10 both-fail
a = ["P"] * 75 + ["P"] * 10 + ["F"] * 5 + ["F"] * 10
b = ["P"] * 75 + ["F"] * 10 + ["P"] * 5 + ["F"] * 10
k, po, pe = cohen_kappa(a, b)
print(f"percent={percent_agreement(a, b):.2f} Po={po:.2f} Pe={pe:.2f} cohen_kappa={k:.3f}")

# Fleiss example: 10 items, 3 raters, binary labels
ratings = [
    ["P", "P", "P"], ["P", "P", "F"], ["P", "P", "P"], ["P", "F", "P"],
    ["F", "F", "F"], ["P", "P", "P"], ["F", "F", "P"], ["P", "P", "P"],
    ["P", "F", "F"], ["F", "F", "F"],
]
fk, p_bar = fleiss_kappa(ratings)
print(f"fleiss_p_bar={p_bar:.3f} fleiss_kappa={fk:.3f}")
# percent=0.85 ... cohen_kappa=0.483
```

Read the output against the rubric bar: the worked example yields observed agreement 0.85, chance-expected agreement 0.71, and kappa 0.483, which fails the 0.6 bar and triggers another alignment session. For Fleiss' kappa, report the per-criterion value alongside the label marginals, because a high proportion of one category still depresses kappa even when raw agreement looks reassuring [1][2].

## Key takeaways

- A single benevolent dictator works when there is a trusted authority with relevant expertise and manageable labeling volume; use multi-annotator alignment when the domain is complex, criteria are contested, or rigor must be demonstrated.
- Label multiple criteria in one pass if you like, but measure agreement and run alignment sessions one criterion at a time.
- The nine-step loop is assemble, draft rubrics, select 20–50 traces, label independently, measure kappa per criterion, run alignment sessions, revise, iterate until $\kappa \ge 0.6$, and freeze the gold-standard set [1].
- Percent agreement misleads under class imbalance; 85% raw agreement can collapse to $\kappa \approx 0.48$, so always report a chance-corrected score [1][2].
- Match the agreement metric to the design: Cohen's kappa for two raters with complete categorical labels, Fleiss for more raters, weighted kappa for ordinal scales, Krippendorff's alpha for missing or mixed-scale data, and Gwet's AC1 as a prevalence diagnostic.
- Kappa measures human-to-human agreement, not judge correctness; validate an LLM judge with TPR, TNR, and directional error analysis.
- Alignment sessions fix the rubric through the three-question protocol, a five-minute timebox, and concrete refinement techniques such as adding decision rules or splitting a criterion; majority voting is prohibited for rubric refinement.
- Guard against all six pitfalls: no independent annotation, vague first rubrics, percent agreement only, temporal drift, synthetic-annotator collusion, and arguing about past labels.

## Chapter exam

**Pass bar:** Answer at least 5 of the 7 questions correctly using only this chapter's concepts and formulas, with notes and AI closed; a full pass links back to [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]] Day 3.

### Question 1

Two annotators label 100 traces. Annotator A labels 60 Pass and 40 Fail; annotator B labels 70 Pass and 30 Fail. They agree on 55 both-Pass and 25 both-Fail cases. Compute observed agreement, expected agreement, and Cohen's kappa, and interpret the result.

> [!success]- Show solution
> **Answer:** $P_o = (55 + 25) / 100 = 0.80$. $P_e = (0.60 \times 0.70) + (0.40 \times 0.30) = 0.42 + 0.12 = 0.54$. $\kappa = (0.80 - 0.54) / (1 - 0.54) = 0.26 / 0.46 \approx 0.565$, which is moderate agreement by Landis and Koch and below the 0.6 threshold for validating a judge.
> **Why:** Chance correction matters. The raw 80% looks strong, but accounting for the annotators' actual label distributions shows the rubric needs another alignment pass before its labels can serve as ground truth.

### Question 2

A team reports 95% agreement on a rubric and wants to celebrate. What should you ask before trusting that number, and how does a skewed label distribution change the interpretation?

> [!success]- Show solution
> **Answer:** Ask for the label distribution and a chance-corrected score such as Cohen's kappa. If 95% of traces are Pass and both annotators label nearly everything Pass, expected chance agreement is already about 0.90, so high raw agreement can still produce low or even negative kappa.
> **Why:** Percent agreement does not subtract agreement that happens by chance. Class imbalance inflating raw agreement is exactly why the workflow measures kappa per criterion instead of stopping at raw percentages.

### Question 3

Why must annotators label independently before any discussion, and what does high agreement after a group discussion actually measure?

> [!success]- Show solution
> **Answer:** Discussion correlates judgments, so annotators converge on shared interpretations instead of applying the rubric as written. Agreement measured after discussion reflects groupthink or one vocal annotator's interpretation, not the rubric's clarity, and a new annotator given only the rubric might read it differently.
> **Why:** Independent labeling makes IAA a test of the rubric. If high agreement comes from discussion, the alignment session has contaminated the very signal it was supposed to diagnose.

### Question 4

In Trace #23, annotators split on whether "popular with families" is appropriate for an investor client. The team wants to settle it with a majority vote. Explain what they should do instead and name one rubric refinement that addresses the ambiguity.

> [!success]- Show solution
> **Answer:** Do not use majority voting to fix the rubric. Run the three-question protocol: hear each annotator's reasoning, identify where the rubric fails (it never says whether family-oriented language can describe tenant appeal), and make the rule forward-looking. Refinements include adding a decision rule that family-oriented features are Pass for an investor only when explicitly connected to rental demand, tenant stability, or property value; adding Pass and Fail examples; or splitting persona match into "includes relevant information" and "avoids mismatched framing."
> **Why:** Voting resolves one label but teaches nothing about why the annotators disagreed, so the ambiguity recurs. Alignment sessions should improve the rubric, not relitigate past labels.

### Question 5

Match each annotation setup to the right agreement metric: (a) four annotators who each label all 60 traces on a binary criterion, (b) two annotators rating a 5-point satisfaction scale, (c) five annotators where each trace is labeled by only two or three of them, and (d) two annotators on a binary criterion where 97% of traces are Pass and kappa looks unreasonably low.

> [!success]- Show solution
> **Answer:** (a) Fleiss' kappa, (b) weighted kappa (though prefer a binary scale until granularity is justified), (c) Krippendorff's alpha, (d) Gwet's AC1 as a diagnostic alongside the raw distribution.
> **Why:** Cohen's kappa assumes two annotators, complete coverage, and categorical labels. Fleiss handles more raters, weighted kappa handles ordinal distance, Krippendorff handles missing data and mixed scales, and AC1 corrects the prevalence effect that can depress kappa under heavy skew.

### Question 6

Your LLM judge agrees with the gold human labels at $\kappa = 0.72$. Can you report "judge accuracy $\kappa = 0.72$"? What should you report instead, and why?

> [!success]- Show solution
> **Answer:** No. Kappa measures agreement between peers and does not establish that either is correct. Once human labels are gold truth, measuring whether the judge matches them is classification: report TPR and TNR (and false pass versus false fail rates) to capture the direction of error.
> **Why:** A judge can agree with a gold standard in one direction or fail in the other, and lenient versus strict errors have different costs. Kappa hides that direction and is the wrong tool for judge validation.

### Question 7

A team's kappa jumps to 0.91 after both annotators begin using the same LLM to pre-grade traces. Months later, new annotators given only the rubric disagree with the original gold labels. Name the two collaboration pitfalls at work and how to detect each.

> [!success]- Show solution
> **Answer:** The two pitfalls are synthetic-annotator collusion and ignoring temporal drift. Shared LLM pre-grading inflates agreement because both annotators inherit the same model biases rather than applying the rubric independently. The later disagreement from new annotators shows standards shifted over time. Detect collusion by requiring independent human labels and auditing any LLM assistance, and detect drift by periodically relabeling a 10–15 trace anchor set and comparing results.
> **Why:** Collusion makes kappa measure the shared model's self-consistency instead of rubric clarity, while unmeasured drift lets the gold standard silently diverge from how the rubric is applied later. Both need a deliberate process check, not just a one-time agreement score.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models*. O'Reilly Media. ISBN 979-8-341-66072-4. — Chapter 4 covers the benevolent-dictator model, the nine-step collaborative annotation workflow, alignment sessions, and reliability pitfalls.

[2] Jacob Cohen (1960). *A Coefficient of Agreement for Nominal Scales.* Educational and Psychological Measurement, 20(1), 37–46. DOI: 10.1177/001316446002000104 — introduces chance-corrected kappa for agreement between two raters on nominal categories.

[3] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann, et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — argues that human disagreement should drive iterative refinement of evaluation criteria and judges.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]] shows how to encode each agreed criterion as objective code-based checks first.
