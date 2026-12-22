---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 4"
  - "Cohen, A Coefficient of Agreement for Nominal Scales (1960)"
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
updated: 2026-12-22
---

# 3. Collaborative evaluation and alignment

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 1 — Foundations and error analysis|Theme 1 — Foundations and error analysis]] · Prev: [[AI/01_Courses/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]] · Next: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]]

**In one sentence:** Collaborative evaluation turns a failure taxonomy into a shared rubric that multiple annotators apply consistently, using chance-corrected agreement scores to prove the rubric is clear before its labels become ground truth.

**If you remember only one thing:** Measure agreement per criterion with Cohen's kappa, not percent agreement, and use alignment sessions to fix the rubric rather than to argue about past labels.

## Objective

By the end of this chapter you will be able to:

- Decide between a benevolent dictator and multi-annotator alignment.
- Run the nine-step collaborative annotation workflow.
- Compute Cohen's κ and choose among Fleiss' κ, weighted κ, Krippendorff's α, and Gwet's AC1.
- Facilitate an alignment session that improves the rubric and leaves an audit trail.

## Guided walkthrough

Evaluation criteria are subjective and individual judgment is inconsistent, so unreliable labels poison failure-mode counts, automated evaluators, and improvement decisions. The lightest single source of truth is a **benevolent dictator**: one trusted principal domain expert (psychologist for a mental-health assistant, lawyer for legal documents, customer-service director for support). It works when a trusted authority exists, the criteria sit inside their expertise, and labeling volume is manageable. Switch to collaborative annotation when the domain is too complex for one person, criteria are contested, or you must demonstrate rigor.

The conceptual foundation — why evaluation criteria need explicit definitions and how collaborative evaluation connects to error analysis — lives in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]].

### The nine-step workflow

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

1. Assemble two or more annotators with domain expertise or stakeholder perspective.
2. Draft one rubric per criterion with a definition and Pass/Fail examples.
3. Select 20–50 representative traces, including borderline cases.
4. Label independently with no discussion.
5. Measure inter-annotator agreement per criterion.
6. Facilitate alignment sessions one criterion at a time.
7. Revise definitions, examples, and decision rules.
8. Iterate until each criterion reaches Cohen's κ ≥ 0.6.
9. Freeze the final rubrics and produce a consensus-labeled gold-standard dataset.

### Measuring agreement

Percent agreement misleads under class imbalance: if 95% of traces are Pass, two annotators who label everything Pass agree 95% without reading anything. Cohen's kappa corrects for chance:

**κ = (Po − Pe) / (1 − Pe)**, where for binary labels **Pe = (P_Pass,1 × P_Pass,2) + (P_Fail,1 × P_Fail,2)**.

Worked example: 75 both-pass, 10 A-pass/B-fail, 5 A-fail/B-pass, 10 both-fail. Po = 85/100 = 0.85; Pe = (0.85 × 0.80) + (0.15 × 0.20) = 0.71; κ = (0.85 − 0.71) / (1 − 0.71) ≈ **0.48**. Despite 85% raw agreement, the labels are only moderate and below the 0.6 bar for validating a judge. The full canonical derivation, Landis and Koch bands, targets by use, and the Python implementation live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]].

| Metric | Use when | Notes |
| --- | --- | --- |
| Cohen's kappa | Two annotators, same items, categorical labels | Default for first-pass binary rubrics |
| Fleiss' kappa | Three or more annotators, every annotator labels every item | Average agreement across items |
| Weighted kappa | Ordinal ratings | Penalizes larger disagreements; prefer binary scales |
| Krippendorff's alpha | Missing labels, any number of annotators, mixed scales | Stricter thresholds; α ≥ 0.8 reliable |
| Gwet's AC1 | One category dominates and kappa looks artificially low | Chance from average marginals; inspect distribution |

Kappa is for humans, not for validating a judge. Once human labels are gold truth, judge validation is a classification problem: report **TPR** and **TNR** (and false-pass versus false-fail rates), not kappa, because error direction matters and TPR/TNR feed the Rogan-Gladen correction.

> [!question]- Think first: Reviewers report 90% raw agreement on a rubric where 95% of labeled traces are Pass. Should you trust the rubric?
> **Solution:** No. With both annotators using roughly 95% Pass and 5% Fail, chance agreement is 0.95² + 0.05² = 0.905. An observed 0.90 gives κ = (0.90 − 0.905) / (1 − 0.905) ≈ −0.05: agreement below chance. Compute kappa, inspect the label distribution and the disagreement traces, and revise the rubric before trusting the labels.

### Alignment sessions

Prepare by sharing IAA scores per criterion, pulling disputed traces, and appointing a neutral moderator. For each disagreement, run the **three-question protocol**: (1) what did each annotator think? (2) where does the rubric fail? (3) what would make future annotators agree? Timebox each disagreement to about five minutes, and make every outcome forward-looking.

Five refinement techniques: clarify wording, add examples, add decision rules, split a criterion into distinct concepts, and acknowledge irreducible ambiguity with a tiebreaker. Trace #23 shows the pattern: an investor asks about a duplex, the reply mentions rental income but also "popular with families" and a "nice backyard." Annotators split because the rubric never said whether family-oriented language serving tenant appeal qualifies. The fix is a decision rule: family features are Pass for an investor only when explicitly connected to rental demand, tenant stability, or property value.

Majority voting is prohibited for rubric refinement — it resolves one label and teaches nothing. Escalate unresolved disagreements to a named authority, document the ruling, and keep an audit trail of every rubric change plus the gold-standard dataset for judge validation, fine-tuning, auditing, and iteration.

> [!question]- Think first: Two annotators disagree on Trace #23, and the lead proposes a majority vote to settle it 2–1. Is that the right move?
> **Solution:** No. Majority voting resolves one trace's label but teaches nothing about why the annotators disagreed, so the same ambiguity will recur. Run the three-question protocol, find the gap in the rubric, and add a decision rule. Keep voting only as a last resort for finalizing labels after the rubric is stable.

Senior practitioners also guard against six pitfalls: skipped independent annotation, a vague first rubric, reporting percent agreement only, unmeasured temporal drift (relabel 10–15 anchor traces periodically), synthetic-annotator collusion (shared LLM pre-grading), and arguing about past labels.

> [!question]- Think first: Your latest round of labels agrees at κ = 0.91 after both annotators started using the same LLM to pre-grade traces. Should you trust the rubric now?
> **Solution:** No. That is synthetic-annotator collusion: high agreement reflects the shared LLM's biases rather than genuine human agreement on the rubric. Re-label some traces independently without the shared LLM, recompute kappa, and use only human disagreements for alignment.

## Worked scenario: the Client Persona Match rubric

The initial rubric said only "Pass: tailored to the client's background and goals" with no guidance on mixed responses. Annotator A focused on investment-relevant information (Pass); Annotator B flagged family-oriented language as a mismatch (Fail); Annotator C read the family language as relevant tenant-appeal context (Pass). All three applied the rubric in good faith. Running the three-question protocol exposed that the rubric needed a decision rule on secondary-purpose language. The revised rubric lists concrete content per persona and allows tenant demographics only when explicitly connected to investment value.

## Key takeaways

- A single benevolent dictator works when there is a trusted authority with relevant expertise and manageable labeling volume; use multi-annotator alignment when the domain is complex, criteria are contested, or rigor must be demonstrated.
- Label multiple criteria in one pass if you like, but measure agreement and run alignment sessions one criterion at a time.
- The nine-step loop is assemble, draft rubrics, select 20–50 traces, label independently, measure kappa per criterion, run alignment sessions, revise, iterate until κ ≥ 0.6, and freeze the gold-standard set.
- Percent agreement misleads under class imbalance; 85% raw agreement can collapse to κ ≈ 0.48. Always report a chance-corrected score.
- Cohen's kappa fits two annotators with complete categorical labels; Fleiss for more raters, weighted kappa for ordinal scales, Krippendorff's alpha for missing or mixed-scale data, and Gwet's AC1 when extreme prevalence distorts kappa.
- Kappa measures human-to-human agreement, not judge correctness; validate an LLM judge with TPR, TNR, and directional error analysis.
- Alignment sessions fix the rubric through the three-question protocol, a five-minute timebox, and concrete refinement techniques such as adding decision rules or splitting a criterion.
- Majority voting is prohibited for rubric refinement, unresolved disagreements escalate to a named authority, and every rubric decision stays in an audit trail.
- Guard against all six pitfalls: no independent annotation, vague first rubrics, percent agreement only, temporal drift, synthetic-annotator collusion, and arguing about past labels.

## Chapter exam

**Pass bar:** You have mastered this chapter when you can answer at least 5 of the 7 questions correctly and explain each answer without notes. See [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]] for how this exam fits the mastery track.

### Question 1

Two annotators label 100 traces. Annotator A labels 60 Pass and 40 Fail; annotator B labels 70 Pass and 30 Fail. They agree on 55 both-Pass and 25 both-Fail cases. Compute observed agreement, expected agreement, and Cohen's kappa, and interpret the result.

> [!success]- Show solution
> **Answer:** Po = (55 + 25) / 100 = 0.80. Pe = (0.60 × 0.70) + (0.40 × 0.30) = 0.42 + 0.12 = 0.54. κ = (0.80 − 0.54) / (1 − 0.54) = 0.26 / 0.46 ≈ 0.565, which is moderate agreement by Landis and Koch and below the 0.6 threshold for validating a judge.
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

Your LLM judge agrees with the gold human labels at κ = 0.72. Can you report "judge accuracy κ = 0.72"? What should you report instead, and why?

> [!success]- Show solution
> **Answer:** No. Kappa measures agreement between peers and does not establish that either is correct. Once human labels are gold truth, measuring whether the judge matches them is classification: report TPR and TNR (and false pass versus false fail rates) to capture the direction of error.
> **Why:** A judge can agree with a gold standard in one direction or fail in the other, and lenient versus strict errors have different costs. Kappa hides that direction and is the wrong tool for judge validation.

### Question 7

A team's kappa jumps to 0.91 after both annotators begin using the same LLM to pre-grade traces. Months later, new annotators given only the rubric disagree with the original gold labels. Name the two collaboration pitfalls at work and how to detect each.

> [!success]- Show solution
> **Answer:** The two pitfalls are synthetic-annotator collusion and ignoring temporal drift. Shared LLM pre-grading inflates agreement because both annotators inherit the same model biases rather than applying the rubric independently. The later disagreement from new annotators shows standards shifted over time. Detect collusion by requiring independent human labels and auditing any LLM assistance, and detect drift by periodically relabeling a 10–15 trace anchor set and comparing results.
> **Why:** Collusion makes kappa measure the shared model's self-consistency instead of rubric clarity, while unmeasured drift lets the gold standard silently diverge from how the rubric is applied later. Both need a deliberate process check, not just a one-time agreement score.

## Further investigation

- Canonical evaluation theory: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]
- Canonical kappa, TPR/TNR, and judge calibration: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]
- Next chapter: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]]
- Hands-on judge split lab: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Agent eval labs]]
