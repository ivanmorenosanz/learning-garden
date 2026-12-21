---
tags:
  - learning
  - ai
  - agent-evaluation
  - foundations
  - collaborative-evaluation
  - alignment
created: 2026-12-21
updated: 2026-12-21
source:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 4"
  - https://doi.org/10.1177/001316446002000104
---

# 3. Collaborative evaluation and alignment

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 1 — Foundations and error analysis|Theme 1 — Foundations and error analysis]] · Prev: [[AI/Agent_Evaluation/01_Foundations/02_Error_Analysis_And_Dataset_Design|02 — Error analysis and dataset design]] · Next: [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]]

**In one sentence:** Collaborative evaluation turns a failure taxonomy into a shared rubric that multiple annotators apply consistently, using chance-corrected agreement scores to prove the rubric is clear before its labels become ground truth.

If you remember only one thing: Measure agreement per criterion with Cohen's kappa, not percent agreement, and use alignment sessions to fix the rubric rather than to argue about past labels.

> [!info] New to collaborative evaluation?
> Think of two new restaurant inspectors working from the same checklist. If they agree on 85% of items, that sounds good until you notice nearly every restaurant passes everything, so a lot of that agreement is luck. You compute a chance-corrected score, talk through the disagreements to sharpen the checklist, and only then freeze the checklist and trust the inspection labels.

## When one expert is enough: the benevolent dictator

Error analysis produces a list of failure modes, but the team still has to agree on what counts as a failure in each one. Evaluation criteria are subjective and individual judgment is inconsistent: the same person can rate the same trace differently on different days. Unreliable labels poison everything downstream — failure-mode counts, automated evaluators, and improvement decisions. Notion, for example, runs evaluations across roughly 70 engineers and built a dedicated team to define what "good" looks like for each AI feature as a rubric, while explicitly accounting for criteria drift as team understanding deepens.

The lightest way to get a single source of truth is the **benevolent dictator**, a term borrowed from open-source governance. One principal domain expert serves as the definitive ground truth. In small-to-medium companies this is often more effective than a multi-annotator workflow, because there are no annotation conflicts to resolve.

A single expert works well when three conditions hold:

- There is a clear authority figure the team trusts, so disagreements have an owner.
- The evaluation criteria sit inside that person's expertise, and reading traces helps them uncover preferences they could not articulate upfront.
- The labeling volume is manageable for one person, which keeps the process fast and gives the expert a stake in the product.

| Domain | Typical benevolent dictator |
| --- | --- |
| Mental health assistant | Psychologist |
| AI analyzing legal documents | Lawyer |
| Customer support chatbot | Customer service director |
| Educational AI tool | Lead teacher or curriculum developer |
| Early-stage startup | CEO or founder |

If you are an independent developer, you are the domain expert by default. Be honest about your expertise and validate your assumptions regularly against real user feedback. If you rely on a leader as the domain expert, check that the judgments reflect actual user needs rather than personal preferences.

The anti-pattern is letting developers appoint themselves as the domain expert, or picking a convenient proxy such as a manager who has no relevant expertise. The model works because it designates a single trusted source of truth, not because one person's taste should always win.

| Situation | Bad | Good |
| --- | --- | --- |
| Choosing the arbiter | The engineer building the feature labels everything | Name the principal domain expert whose judgment is definitive |
| Using a single expert | Pick a convenient manager with no subject-matter expertise | Confirm the expert has the relevant experience and contact with real users |

A single expert does not suffice when the domain is too complex for one person to evaluate comprehensively, when the criteria are contested among stakeholders, or when you must demonstrate that the evaluation process is rigorous and unbiased. The deciding factor is not headcount but whether authority can meaningfully be delegated to one individual, which is generally easier in a smaller company. When one expert is not enough, switch to the collaborative workflow below.

## The nine-step collaborative annotation workflow

In practice, most teams label several criteria in one pass over a trace, checking factual correctness, tone, and completeness together. When you measure agreement and run alignment sessions, however, treat each criterion separately. A single combined agreement score hides which rubrics work and which need refinement, so measure agreement per criterion and align one criterion at a time.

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

1. **Assemble the annotation team.** Recruit two or more annotators with relevant domain expertise or a stakeholder perspective, and clarify roles and scope upfront. In a larger organization, include representatives from engineering, product, legal, and customer support.
2. **Draft initial rubrics.** Write one rubric per evaluation criterion, each with a working definition (for example, "Is the response factually accurate with respect to the source document?") and a few illustrative Pass and Fail examples. These often emerge from the error analysis in Chapter 2.
3. **Select a shared annotation set.** Curate 20–50 representative traces that every annotator will label. Include directly relevant examples and deliberately include borderline or ambiguous cases, because edge cases test the rubrics. Agreement on easy cases and disagreement on hard ones means the rubrics need work.
4. **Label independently.** Each annotator labels all examples alone using the draft rubrics, with no discussion allowed. Talking correlates judgments and destroys your ability to detect ambiguities.
5. **Measure inter-annotator agreement (IAA).** Compute agreement per criterion separately, using Cohen's kappa or an appropriate alternative. Low agreement signals a vague rubric or divergent interpretation; high agreement means you are ready to move forward.
6. **Facilitate alignment sessions.** Discuss disagreements one criterion at a time, because mixing factual accuracy and tone creates confusion. The goal is to understand the source of disagreement and improve the rubric, not to argue about past labels.
7. **Revise the rubrics.** Update definitions, examples, and labeling criteria based on what the session uncovered. Each iteration should make the rubric more precise.
8. **Iterate.** Take new examples, label them independently, measure agreement per criterion, and revise again. Continue until agreement reaches an acceptable level, typically Cohen's kappa of at least 0.6 for each criterion you care about.
9. **Finalize rubrics and labels.** Document the final rubrics and produce a consensus-labeled gold-standard dataset. It serves two purposes: it validates that humans can apply the rubrics consistently, and it provides ground truth for evaluating automated LLM-as-a-judge evaluators, covered in [[AI/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM-as-a-judge and human calibration]].

## Measuring inter-annotator agreement

### Why percent agreement misleads

Percent agreement is the proportion of items on which both annotators assigned the same label.

**Po = (number of items where both annotators agree) / (total number of items)**

It is intuitive and flawed because it does not account for agreement that could happen by chance. Suppose 95% of traces should be labeled Pass and 5% Fail. Two annotators who label everything Pass without reading any traces still show 95% agreement. The skew gets worse as the system improves: with a 90% Pass rate, random labeling already produces an expected agreement of 0.9 × 0.9 + 0.1 × 0.1 = 0.82, so an observed agreement of 85% barely beats chance.

Here is a worked example with a class-imbalanced but realistic distribution. Two annotators labeled 100 email summaries for "informativeness."

|  | B: Pass | B: Fail | Total |
| --- | --- | --- | --- |
| A: Pass | 75 | 10 | 85 |
| A: Fail | 5 | 10 | 15 |
| Total | 80 | 20 | 100 |

- **Step 1: Observed agreement.** Po = (75 + 10) / 100 = 0.85.
- **Step 2: Expected agreement by chance.** Pe = (0.85 × 0.80) + (0.15 × 0.20) = 0.68 + 0.03 = 0.71.
- **Step 3: Chance-corrected agreement.** κ = (0.85 − 0.71) / (1 − 0.71) = 0.14 / 0.29 ≈ 0.48.

Despite 85% raw agreement, Cohen's kappa is only about 0.48 — moderate agreement, not enough to treat the labels as reliable for validating a judge. That gap is the reason to report a chance-corrected score.

### Cohen's kappa

**Cohen's kappa (κ) = (Po − Pe) / (1 − Pe)**

Here Po is the observed percent agreement and Pe is the agreement expected if both annotators labeled randomly but with their actual label distributions. For binary labels, compute expected agreement as **Pe = (P_Pass,1 × P_Pass,2) + (P_Fail,1 × P_Fail,2)**.

- **κ = 1** means perfect agreement beyond chance.
- **κ = 0** means agreement exactly as often as chance predicts, which is meaningless.
- **κ < 0** means less agreement than chance, suggesting systematic disagreement such as opposite interpretations of the rubric.

The standard Landis and Koch (1977) bands give a common vocabulary for the value:

| κ range | Landis and Koch band |
| --- | --- |
| Below 0 | Poor (worse than chance) |
| 0.00–0.20 | Slight |
| 0.21–0.40 | Fair |
| 0.41–0.60 | Moderate |
| 0.61–0.80 | Substantial |
| 0.81–1.00 | Almost perfect |

The target depends on what you will do with the labels:

| Use of the labels | Practical target |
| --- | --- |
| Iterating on a rubric and deciding whether to split or merge failure categories | κ around 0.5 is workable |
| Validating an LLM judge against human labels | κ ≥ 0.6 |
| Labels feeding model training or regulatory reporting | κ ≥ 0.7 |

Two nuances keep the thresholds honest. First, κ ≥ 0.6 is very challenging for subjective criteria, and κ around 0.4 often already represents meaningful progress in a real annotation project. Second, IAA acts as a ceiling: if humans agree at κ = 0.7, an LLM judge cannot be expected to reliably exceed that accuracy, because the comparison labels themselves are noisy.

If kappa sits well below 0.6, do not keep labeling more traces blindly — you will produce inconsistent data. Inspect the specific disagreements instead.

Inherently harder failure modes show lower agreement. Factual errors tend to yield high agreement because a property either has three bedrooms or it does not. Tone, persona fit, and "appropriateness" often do not. In the real estate running example, a first-pass "client persona match" criterion scored only about 0.3–0.4, and the team improved it by splitting the criterion, as shown later in this chapter.

A clean, runnable implementation for two annotators with categorical labels:

```python
from collections import Counter


def cohens_kappa(rater1, rater2):
    assert len(rater1) == len(rater2), "Rating lists must have same length"
    n_items = len(rater1)
    if n_items == 0:
        return 1.0

    agreements = sum(1 for a, b in zip(rater1, rater2) if a == b)
    p_observed = agreements / n_items

    labels = set(rater1) | set(rater2)
    count1 = Counter(rater1)
    count2 = Counter(rater2)
    p_expected = sum(
        (count1.get(label, 0) / n_items) * (count2.get(label, 0) / n_items)
        for label in labels
    )

    if p_expected == 1.0:
        if p_observed == 1.0:
            return 1.0
        raise ValueError("Expected agreement is 1.0 but observed agreement is not.")

    return (p_observed - p_expected) / (1 - p_expected)


annotations_a = ["Pass", "Fail", "Pass", "Pass", "Fail", "Pass", "Fail"]
annotations_b = ["Pass", "Fail", "Fail", "Pass", "Fail", "Pass", "Pass"]
print(f"Cohen's Kappa: {cohens_kappa(annotations_a, annotations_b):.3f}")
```

> [!question]- Think first: Reviewers report 90% raw agreement on a rubric where 95% of labeled traces are Pass. Should you trust the rubric?
> **Solution:** No. With both annotators using roughly 95% Pass and 5% Fail, chance agreement is 0.95² + 0.05² = 0.905. An observed 0.90 gives κ = (0.90 − 0.905) / (1 − 0.905) ≈ −0.05: agreement below chance. Compute kappa, inspect the label distribution and the disagreement traces, and revise the rubric before trusting the labels.

### Choosing another agreement metric

Cohen's kappa assumes two annotators, the same items, and categorical labels. Other metrics cover different shapes of annotation work.

- **Fleiss' kappa** generalizes to more than two annotators who each label every item. It measures average agreement across all items adjusted for chance: **κ = (P̄o − P̄e) / (1 − P̄e)**, where P̄o is average observed agreement and P̄e is expected chance agreement from the overall label distribution. The same 0.6 interpretation applies.
- **Weighted kappa** is for ordinal ratings. Its weights specify how bad each disagreement is; with quadratic weights, a 1-versus-5 disagreement is penalized 16 times more than a 1-versus-2 disagreement. Still, prefer binary Pass/Fail over ordinal scales: a five-point scale forces you to define what separates 3 from 4, and annotators have different intuitions about the boundaries. Start binary until you have a specific reason for finer granularity.
- **Krippendorff's alpha** handles missing data, any number of annotators, and any measurement scale (binary, ordinal, interval, or ratio). It works on observed and expected disagreement: **α = 1 − (Do / De)**. Its thresholds are stricter: α ≥ 0.8 for reliable data, and 0.67–0.8 acceptable for tentative conclusions. Do not be alarmed if data that clears κ ≥ 0.6 falls short of α ≥ 0.8.
- **Gwet's AC1** is an alternative designed for skewed label distributions where kappa can look artificially low even when raw agreement is high. It computes chance agreement from the average marginal proportions rather than each rater's independent marginals; for binary labels, **Pe = 2π(1 − π)**, where π is the average proportion of Pass labels. Use it when one label dominates and kappa contradicts a high raw agreement, but still inspect the raw distribution and the disagreements.

| Metric | Use when | Notes |
| --- | --- | --- |
| Cohen's kappa | Two annotators, same items, categorical labels | Default for first-pass binary rubrics |
| Fleiss' kappa | Three or more annotators, every annotator labels every item, categorical labels | Average agreement across items, adjusted for chance |
| Weighted kappa | Ordinal ratings | Penalizes larger disagreements; prefer binary scales unless you need granularity |
| Krippendorff's alpha | Missing labels, any number of annotators, mixed scales | Stricter thresholds; α ≥ 0.8 is reliable |
| Gwet's AC1 | One category dominates and kappa looks artificially low | Chance agreement from average marginals; inspect the distribution too |

For most binary or categorical tasks with two raters and complete coverage, use Cohen's kappa. It is simple and widely understood. Krippendorff's alpha is the flexible alternative when you need one framework for multiple raters, ordinal scales, and missing data.

### Kappa is for humans, not for validating a judge

A common mistake is scoring an LLM judge against human labels with Cohen's kappa. Kappa measures agreement between two peers; neither is assumed correct. That fits two humans jointly developing a rubric. Once you have gold-standard human labels, asking whether an LLM judge matches them is a different question: "Does this judge get the true answer?" It is a classification problem, and the direction of error matters — a false pass (judge says Pass, human says Fail) is not the same as a false fail (judge says Fail, human says Pass).

A lenient judge misses bad outputs; a strict judge flags good outputs for unnecessary review. Diagnose those separately with precision, recall, and true and false positive rates. Do not use Cohen's kappa as judge accuracy. Chapter 2.2 covers the full judge calibration workflow.

## Facilitating alignment sessions

An alignment session is a structured discussion where annotators review their disagreements and work together to improve the rubric.

### Preparing for the session

Three steps make the session productive:

1. **Calculate and share IAA scores.** Everyone should see the overall agreement and its scope. A sample opening: "On factual accuracy we achieved a kappa of 0.74 (substantial agreement). On appropriate tone for client persona we achieved a kappa of 0.38 (fair agreement). We will focus this session on tone."
2. **Identify the specific disagreements.** Pull the traces with different labels and prepare a summary document listing each disputed trace, each annotator's label, and any notes.
3. **Appoint a neutral moderator.** Ideally this is someone who understands the product but did not label the traces, such as the project lead or a member of an adjacent team.

The real estate CRM example shows what these sessions look like in practice. An initial **Client Persona Match** rubric read:

```text
Criterion: Client Persona Match

Pass: The response is tailored to the client's background and goals.
      An investor should receive information relevant to investment
      decisions. A first-time homebuyer should receive information
      that helps them understand the buying process.

Fail: The response ignores or mismatches the client's background and goals.

Examples:
  [Pass] Investor client asks about a property. Response includes
         rental income potential and cap rate.
  [Fail] Investor client asks about a property. Response focuses
         entirely on school districts and family amenities.
```

The rubric left important questions unanswered: What if the response includes both investment metrics and family-oriented language? What counts as "tailored"? Is one relevant detail enough, or must the whole response match? How are neutral responses handled?

**Trace #23** exposed the ambiguity. An investor client asked about a duplex, and the assistant replied:

```text
Trace #23: Investor client asked about a duplex. Assistant responded:
           "This duplex is in a growing neighborhood with a strong
           rental market. The 3-bed/2-bath layout is popular with
           families, and the backyard is a nice bonus. Current tenant
           pays $2,400/month."

  - Annotator A: Pass (mentions rental income and market strength)
  - Annotator B: Fail (the "popular with families" and "backyard"
                 language is inappropriate for an investor)
  - Annotator C: Pass (the family language describes tenant appeal,
                 which is relevant to rental investment)
```

All three applied the rubric in good faith. A focused on the presence of investment-relevant information, B flagged family-oriented language as a mismatch, and C read it as relevant investment context. The rubric did not specify how to weigh competing considerations.

### The three-question live protocol

For each disagreement, work through three questions in order:

1. **What did each annotator think?** Each annotator explains their reasoning without interruption. In Trace #23, C explains that family-oriented language described tenant appeal, useful to an investor deciding whether the property stays rented; B replies that "popular with families" and "nice backyard" sound like a pitch to a homebuyer. Both readings are defensible, which proves the rubric needs work.
2. **Where does the rubric fail?** Identify the specific word, phrase, or gap that let the interpretations diverge. Here, "tailored to the client's background and goals" did not say whether language serving a secondary purpose qualifies, and it gave no guidance on mixed responses.
3. **What would make future annotators agree?** Make the answer forward-looking rather than retrospective blame. For example: "Family-oriented language is acceptable if it explicitly connects to investment value (for example, popular with families, which keeps vacancy rates low). Family-oriented language without investment framing should be marked Fail."

Timebox each disagreement to about five minutes. If the group cannot resolve it in that window, flag it for follow-up and move on.

> [!question]- Think first: Two annotators disagree on Trace #23, and the lead proposes a majority vote to settle it 2–1. Is that the right move?
> **Solution:** No. Majority voting resolves one trace's label but teaches nothing about why the annotators disagreed, so the same ambiguity will recur. Run the three-question protocol, find the gap in the rubric, and add a decision rule. Keep voting only as a last resort for finalizing labels after the rubric is stable.

### Refining the rubric

Five techniques improve rubrics without turning sessions into debates.

1. **Clarify wording.** Vague or overloaded terms cause most disagreements. Replace "tailored to the client's goals" with concrete content per persona: financial metrics, market conditions, tenant stability, and property condition for investors; affordability, financing options, and neighborhood livability for first-time buyers.
2. **Add examples.** Concrete Pass and Fail examples are often clearer than abstract definitions. Add the edge cases that surfaced in disagreements, such as an investor response that connects family tenant appeal to low turnover (Pass) versus one that mentions family appeal with no investment link (Fail).
3. **Add decision rules.** For recurring tricky situations, write an explicit rule: "If the response mentions family-oriented features (backyard, school district, kid-friendly) to an investor client, label it Pass only if the response explicitly connects those features to rental demand, tenant stability, or property value. Otherwise label it Fail."
4. **Split the criterion.** Sometimes one rubric captures multiple distinct concepts. The team split "client persona match" into two criteria — whether the response includes information relevant to the client's goals, and whether it avoids language aimed at a different audience. Annotators agreed on the first and disagreed on the second, which exposed exactly where the rubric needed work. Measure agreement separately for each criterion.
5. **Acknowledge irreducible ambiguity.** Some cases are genuinely borderline, such as "good schools nearby" to an investor, which could signal rental demand or sound like homebuyer language. Document the ambiguity and set a tiebreaker rule, such as "if the connection to investment value is implied but not explicit, label it Pass."

A revised rubric that resolves Trace #23 reads:

```text
Criterion: Client Persona Match

Pass: The response focuses on information relevant to the client's goals:
  - Investors: financial metrics (cap rate, rental income, appreciation),
    market conditions, tenant stability, and property condition.
    Descriptions of tenant demographics are acceptable only if explicitly
    connected to investment value.
  - First-time buyers: affordability, financing options, neighborhood
    livability, and process guidance.

Fail: The response includes content mismatched to the client's goals
      without connecting it to their actual needs.
```

### Prohibited moves, escalation, and the audit trail

Do not use majority voting to fix a rubric. Voting settles an individual label but teaches nothing about why the annotators disagreed. Use it only as a last resort for finalizing labels after the rubric is stable.

Do not let discussions become adversarial. The goal is to improve the rubric, not to prove an annotator right. Frame disagreements as information about where the rubric needs work.

When annotators cannot agree even after discussion, escalate to a project lead or senior domain expert who can make a binding decision. Document the ruling and add it to the rubric. Persistent disagreement often means the criterion itself is poorly defined or that annotators hold fundamentally different values; both are important findings to surface.

Write down every rubric change and the reasoning behind it, and keep the gold-standard dataset even after you train or prompt an automated evaluator. Four uses justify the storage:

- **Validating automated evaluators.** The gold dataset is the ground truth for judge accuracy.
- **Fine-tuning.** Labeled data becomes training data if you train a specialized model.
- **Auditing.** Decision records are evidence of a rigorous methodology if stakeholders question the evaluation.
- **Iteration.** Past decision documents explain why the rubric looks the way it does as the system evolves.

## Common collaboration pitfalls

| Pitfall | What goes wrong | Fix |
| --- | --- | --- |
| Skipping independent annotation | If annotators discuss traces or the rubric before labeling on their own, judgments converge through discussion and IAA measures groupthink, not rubric clarity; a new annotator given only the rubric may read it completely differently | Enforce independent labeling first; this does not apply to the benevolent-dictator model |
| Starting with a vague rubric | A vague or incomplete first draft produces low first-round agreement and frustrated annotators | Invest in the initial draft with clear definitions and concrete examples; vague wording invites multiple interpretations |
| Relying on percent agreement alone | Skewed labels make agreement look high when chance alone explains most of it | Always compute Cohen's kappa or the appropriate chance-corrected alternative |
| Ignoring temporal drift | Standards shift with new context, fatigue, or more examples; annotators become more lenient or strict over time | Periodically relabel a small anchor set of 10–15 traces labeled at project start and compare |
| Synthetic-annotator collusion | Two annotators use the same LLM to pre-grade traces and show extremely high agreement because they share the model's biases, not because the rubric is clear | Require independent human labels; disclose and audit any LLM assistance |
| Focusing on past labels instead of future consistency | Sessions devolve into arguments about whether a trace "should have been" Pass or Fail | Ask what rubric change would have made the annotators agree on that case |

Temporal drift is not inherently bad; the problem is not knowing it exists. Relabeling 10–15 anchor traces tells you whether to recalibrate or tighten the rubric.

### Bad vs. good in practice

| Practice | Bad | Good |
| --- | --- | --- |
| Opening annotation | Annotators talk through a few traces before labeling | Annotators label independently, then measure kappa per criterion |
| Reporting agreement | "We agreed 90% of the time" | "Kappa is 0.48 despite 85% raw agreement; the rubric needs work" |
| Handling a 2–1 split | Majority vote and move on | Run the three-question protocol and revise the rubric |
| Maintaining consistency | Assume standards never shift | Relabel 10–15 anchor traces periodically and compare |
| Using LLM graders | Both annotators paste traces into the same LLM | Independent human labels; disclose and audit any LLM assistance |
| Session outcome | Argue about whether Trace #23 should have passed | Ask what rubric change would make future annotators agree |

> [!question]- Think first: Your latest round of labels agrees at κ = 0.91 after both annotators started using the same LLM to pre-grade traces. Should you trust the rubric now?
> **Solution:** No. That is synthetic-annotator collusion: high agreement reflects the shared LLM's biases rather than genuine human agreement on the rubric. Re-label some traces independently without the shared LLM, recompute kappa, and use only human disagreements for alignment.

## Key takeaways

- A single benevolent dictator works when there is a trusted authority with relevant expertise and manageable labeling volume; use multi-annotator alignment when the domain is complex, criteria are contested, or rigor must be demonstrated.
- Label multiple criteria in one pass if you like, but measure agreement and run alignment sessions one criterion at a time.
- The nine-step loop is assemble, draft rubrics, select 20–50 traces, label independently, measure kappa per criterion, run alignment sessions, revise, iterate until κ ≥ 0.6, and freeze the gold-standard set.
- Percent agreement misleads under class imbalance; 85% raw agreement can collapse to κ ≈ 0.48. Always report a chance-corrected score.
- Cohen's kappa fits two annotators with complete categorical labels; use Fleiss' kappa for more raters, weighted kappa for ordinal scales, Krippendorff's alpha for missing or mixed-scale data, and Gwet's AC1 when extreme prevalence distorts kappa.
- Kappa measures human-to-human agreement, not judge correctness; validate an LLM judge with TPR, TNR, and directional error analysis.
- Alignment sessions fix the rubric through the three-question protocol, a five-minute timebox, and concrete refinement techniques such as adding decision rules or splitting a criterion.
- Majority voting is prohibited for rubric refinement, unresolved disagreements escalate to a named authority, and every rubric decision stays in an audit trail.
- Guard against all six pitfalls: no independent annotation, vague first rubrics, percent agreement only, temporal drift, synthetic-annotator collusion, and arguing about past labels.

## Chapter exam

**Pass bar:** You have mastered this chapter when you can answer at least 5 of the 7 questions correctly and explain each answer without notes. See [[AI/Agent_Evaluation/00_Study_Plan|the study plan]] for how this exam fits the mastery track.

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

**Next chapter:** [[AI/Agent_Evaluation/02_Graders_And_Metrics/01_Deterministic_And_Outcome_Graders|01 — Deterministic and outcome graders]]
