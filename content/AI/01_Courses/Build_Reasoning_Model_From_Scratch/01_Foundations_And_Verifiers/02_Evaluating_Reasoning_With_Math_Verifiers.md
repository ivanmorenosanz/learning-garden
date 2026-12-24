---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Raschka, S. (2026). Build a Reasoning Model (From Scratch). Manning Publications. ISBN 978-1-63343-467-7, chapter 3 and appendix F."
  - "Hendrycks, D., Burns, C., Kadavath, S., et al. (2021). Measuring Mathematical Problem Solving With the MATH Dataset. arXiv:2103.03874."
  - "Lightman, H., Kosaraju, V., Burda, Y., et al. (2023). Let's Verify Step by Step. arXiv:2305.20050."
  - "Zheng, L., Chiang, W.-L., Sheng, Y., et al. (2023). Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena. arXiv:2306.05685."
  - "Shankar, S., Zamfirescu-Pereira, J. D., Hartmann, B., et al. (2024). Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences. arXiv:2404.12272."
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|01 — Understanding reasoning models and text generation]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|02 — CoT, sampling, and self-consistency]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and outcome graders]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
tags:
  - ai
  - reasoning-models
  - evaluation
  - verifiers
  - sympy
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Evaluating reasoning with math verifiers

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]] · Theme: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|Theme 1 — Foundations and verifiers]] · Prev: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|01 — Understanding reasoning models and text generation]] · Next: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|02 — CoT, sampling, and self-consistency]]

> [!abstract] Abstract
> Evaluating reasoning models requires turning long, free-form responses into a reproducible correctness signal. Exact string matching fails immediately for mathematics: the same value appears as `\dfrac{14}{3}`, `14/3`, `(28)/(6)`, or `0.5` versus `1/2`. This chapter builds a deterministic verifier in four stages: balanced-brace extraction of the last `\boxed{...}` expression, fallback numeric extraction, LaTeX and formatting normalization, and symbolic equivalence comparison through SymPy with tuple-aware grading. The verifier is evaluated on the 500-problem MATH-500 benchmark drawn from the MATH dataset [1][2], and the chapter catalogs the edge cases — percentages, degrees, repeating decimals, tuple ordering, parser failures — that determine whether a verifier is a trustworthy measurement tool or a source of false rewards in later reinforcement learning [1][3][4].

**In one sentence:** A math verifier grades a reasoning model by extracting its final boxed answer, canonicalizing its formatting, and checking symbolic equivalence with a reference answer using SymPy.

**If you remember only one thing:** The verifier is part of the experiment: extraction, normalization, and symbolic simplification bugs directly become wrong accuracy numbers and, in RLVR, wrong rewards, so the grader itself must be tested on known cases.

> [!info] New to verifiers?
> Imagine grading thousands of math exams where students may write answers as `3/4`, `0.75`, `\frac{3}{4}`, `\dfrac{3}{4}`, or `$ \frac{3}{4} $`. A human grader sees they mean the same number. A naive computer program comparing strings would mark most of them wrong. A verifier is the automated grader that first finds the student's final answer (the boxed part), then cleans up formatting, then checks whether the mathematical value equals the answer key.

## 1. Why exact-string matching fails for mathematics

LLM responses are free-form text. Even when prompted to end with `\boxed{ANSWER}`, models vary whitespace, use `\dfrac` or `\tfrac` instead of `\frac`, wrap expressions in `\(...\)` or `\[...\]`, write unicode superscripts, or return an unnormalized fraction such as `28/6`. Two mathematically equal answers can differ as strings, and two different answers can share a prefix or a misplaced decimal. Exact `==` therefore produces false negatives on correct answers (rejecting `\frac{14}{3}` when the key is `14/3`) and offers no protection against malformed output.

There is also a subtler failure: an answer may include several numbers in its reasoning, so grabbing "the last number" in the text without knowing the boxed convention can pick a step from the derivation rather than the final result. The verifier therefore needs three distinct responsibilities: **locate** the final answer candidate, **normalize** it into a canonical textual form, and **decide** mathematical equivalence rather than textual identity [1].

**Bad:** `correct = (model_answer.strip() == ground_truth.strip())`, or a single regex that grabs the last number anywhere in the derivation.

**Good:** Extract the final boxed expression with balanced-brace parsing; fall back to the last numeric pattern only when no box exists; normalize LaTeX and formatting; parse both sides with SymPy and test whether their difference simplifies to zero.

## 2. Evaluation methods and where verifiers fit

Appendix F of the book groups common LLM evaluation methods into two families [1]. **Benchmark-based evaluation** is quantitative and compares outputs against a fixed dataset or tool: multiple-choice accuracy (for example MMLU), verifiers on free-form tasks, and public leaderboards. **Judgment-based evaluation** relies on qualitative or preference judgments: leaderboards built from pairwise human votes and LLM-as-a-judge systems [3]. Verifiers sit in the benchmark family and are especially relevant to reasoning because math and code answers admit deterministic checking through code interpreters, symbolic engines, or exact tests.

```mermaid
flowchart TB
    A["LLM evaluation methods"] --> B["Benchmark-based (quantitative)"]
    A --> C["Judgment-based (qualitative / preference)"]
    B --> B1["Multiple choice: MMLU-style accuracy"]
    B --> B2["Verifiers: math and code, deterministic tools"]
    B --> B3["Public leaderboards"]
    C --> C1["Human preference leaderboards"]
    C --> C2["LLM-as-a-judge"]
    B2 --> D["Free-form reasoning response + reference answer"]
```

*Figure 1: Taxonomy of LLM evaluation methods from Appendix F [1]. The math verifier built in this chapter belongs to the benchmark-based branch and later becomes the reward function for RLVR training.*

| Method | Family | Signal | Strength | Limitation |
| --- | --- | --- | --- | --- |
| Multiple choice | Benchmark | Option accuracy | Cheap, deterministic | Guessing; format constraints hide reasoning |
| Verifier (math/code) | Benchmark | Extracted answer vs reference | Deterministic, scales to RL reward | Only domains with checkable answers; grader bugs |
| Leaderboard | Both | Aggregated ratings or wins | Reflects broad preference | Not a training reward; population bias |
| LLM-as-a-judge | Judgment | Model rubric or pairwise score | Flexible, rubric-driven | Position bias, verbosity bias, non-reproducibility |
| Human judgment | Judgment | Expert preference | Fine-grained | Expensive, slow, subjective |

*Table 1: Comparison of evaluation families and methods. Verifiers are the only method in the table that gives a free, deterministic, per-example reward that can be called thousands of times inside a GRPO training loop, which is why the book builds them first [1][2][3].*

Verifiers have real costs. They require an external dependency such as SymPy or a code sandbox, they can only grade answers that are easy to verify, and they shift part of the evaluation burden from the model to the tool. In return, a working verifier provides token-level evaluation and a reward signal: Lightman et al. study process supervision versus outcome supervision on MATH [5], and outcome verifiers such as this one supply the reward used in later chapters [1][2].

## 3. Extracting the final answer box

The book's extraction convention is the last `\boxed{...}` in the text. Braces inside the box can nest (for example `\boxed{\frac{14}{3}}`), so a naive regex `\\boxed\{(.*)\}` fails on nested content or spans multiple boxes. Balanced-brace parsing scans from the last occurrence of `\boxed`, skips whitespace, requires an opening `{`, increments depth on `{`, decrements on `}`, and returns the substring only if depth returns to zero [1].

```python
def get_last_boxed(text):
    boxed_start_idx = text.rfind(r"\boxed")
    if boxed_start_idx == -1:
        return None

    current_idx = boxed_start_idx + len(r"\boxed")
    while current_idx < len(text) and text[current_idx].isspace():
        current_idx += 1
    if current_idx >= len(text) or text[current_idx] != "{":
        return None

    current_idx += 1
    brace_depth = 1
    content_start_idx = current_idx
    while current_idx < len(text) and brace_depth > 0:
        char = text[current_idx]
        if char == "{":
            brace_depth += 1
        elif char == "}":
            brace_depth -= 1
        current_idx += 1

    if brace_depth != 0:
        return None
    return text[content_start_idx:current_idx - 1]
```

For `"...\boxed{\dfrac{14}{3}}"`, the helper returns `\dfrac{14}{3}`. If the model never emits a box, or emits an unbalanced box, a fallback extracts the last standalone numeric expression using a regex for fractions, decimals, and scientific notation:

```python
import re
RE_NUMBER = re.compile(r"-?(?:\d+/\d+|\d+(?:\.\d+)?(?:[eE][+-]?\d+)?)")

def extract_final_candidate(text, fallback="number_then_full"):
    result = ""
    if text:
        boxed = get_last_boxed(text.strip())
        if boxed:
            result = boxed.strip().strip("$ ")
        elif fallback in ("number_then_full", "number_only"):
            m = RE_NUMBER.findall(text)
            if m:
                result = m[-1]
            elif fallback == "number_then_full":
                result = text
    return result
```

The three fallback policies are `number_then_full` (default: last number, else whole text), `number_only` (last number, else empty string), and `none` (boxed content only). The book deliberately extracts answers with deterministic code rather than asking another LLM, because extraction is a mechanical task once the output format is specified; adding an LLM introduces variability and cost [1].

> [!warning] Production / technical rigor note
> The fallback regex can silently pick a number from the derivation when the model forgot the box, turning a wrong or missing final answer into a lucky match, or pick a year or step number from prose. For strict benchmarks, track whether the verdict came from a box or a fallback; for reward signals in RL training, consider requiring a box (fallback `none`) so the model is rewarded for following the output contract.

The balanced-brace parser is the exact mechanism that prevents most multi-box and nested-brace failures; check it against the following case.

> [!question]- Think first: Why does `re.search(r"\\boxed\{(.+)\}", text)` fail on `\boxed{\frac{a}{b}}` followed later by another `\boxed{3}`?
> **Solution:** The greedy `.+` matches across both boxes, from the first opening brace to the final closing brace, returning `\frac{a}{b}} ... \boxed{3` instead of the last box's content. Balanced-brace parsing from `rfind(r"\boxed")` avoids this by starting at the last `\boxed` and stopping when the brace depth returns to zero.

## 4. Normalizing the extracted answer

Normalization rewrites surface variants into a canonical calculator-like form so that SymPy sees consistent syntax. The book's `normalize_text` applies an ordered sequence of substitutions [1]:

| Order | Transformation | Example |
| --- | --- | --- |
| 1 | Strip chat special tokens and surrounding whitespace | `<\|assistant\|> 3/4` → `3/4` |
| 2 | Strip leading choice labels and degree markers | `c. 3` → `3`; `90^\circ` → `90` |
| 3 | Unwrap `\text{...}` and math wrappers `\( \) \[ \]` | `\text{2/3}` → `2/3` |
| 4 | Remove LaTeX spacing and sizing commands; map `\cdot` to `*` | `\left(\frac{3}{4}\right)` → `(3/4)` |
| 5 | Map `\dfrac` and `\tfrac` to `\frac` | `\dfrac{14}{3}` → `14/3` after fraction rewrite |
| 6 | Convert unicode superscripts to `**` | `2²` → `2**2` |
| 7 | Convert `\sqrt{a}` to `sqrt(a)` and `\frac{a}{b}` to `(a)/(b)` | `\frac{\sqrt{8}}{2}` → `(sqrt(8))/(2)` |
| 8 | Replace `^` with `**`, absorb mixed numbers, strip thousands commas | `1,234/2` → `1234/2` |
| 9 | Remove `%`, `$`, remaining braces; lowercase and strip | `$50\%$` → `50` |

*Table 2: Normalization steps implemented by `normalize_text` in Chapter 3 [1]. Order matters: fractions must be converted after wrappers and spacing are removed, and superscripts must be converted before `^` becomes `**`.*

A condensed runnable version of the normalizer is shown below; the full listing in the book adds the unicode-superscript mapping and chat-token removal.

```python
import re

LATEX_FIXES = [
    (r"\\left\s*", ""), (r"\\right\s*", ""),
    (r"\\,|\\!|\\;|\\:", ""), (r"\\cdot", "*"),
    (r"\u00B7|\u00D7", "*"), (r"\\\^\\circ", ""),
    (r"\\dfrac", r"\\frac"), (r"\\tfrac", r"\\frac"), (r"°", ""),
]
RE_SPECIAL = re.compile(r"<\|[^>]+?\|>")

def normalize_text(text):
    if not text:
        return ""
    text = RE_SPECIAL.sub("", text).strip()
    m = re.match(r"^[A-Za-z]\s*[.:]\s*(.+)$", text)
    if m:
        text = m.group(1)
    text = re.sub(r"\^\s*\{\s*\\circ\s*\}", "", text)
    text = re.sub(r"\^\s*\\circ", "", text).replace("°", "")
    m = re.match(r"^\\text\{(?P<x>.+?)\}$", text)
    if m:
        text = m.group("x")
    text = re.sub(r"\\\(|\\\)|\\\[|\\\]", "", text)
    for pat, rep in LATEX_FIXES:
        text = re.sub(pat, rep, text)
    text = text.replace("\\%", "%").replace("$", "").replace("%", "")
    text = re.sub(r"\\sqrt\s*\{([^}]*)\}", lambda m: f"sqrt({m.group(1)})", text)
    text = re.sub(r"\\sqrt\s+([^\\\s{}]+)", lambda m: f"sqrt({m.group(1)})", text)
    text = re.sub(r"\\frac\s*\{([^{}]+)\}\s*\{([^{}]+)\}",
                  lambda m: f"({m.group(1)})/({m.group(2)})", text)
    text = re.sub(r"\\frac\s+([^\s{}]+)\s+([^\s{}]+)",
                  lambda m: f"({m.group(1)})/({m.group(2)})", text)
    text = text.replace("^", "**")
    text = re.sub(r"(?<=\d)\s+(\d+/\d+)", lambda m: "+" + m.group(1), text)
    text = re.sub(r"(?<=\d),(?=\d\d\d(\D|$))", "", text)
    return text.replace("{", "").replace("}", "").strip().lower()
```

With this function, `normalize_text(extract_final_candidate(model_answer))` turns raw `\boxed{\dfrac{14}{3}}` into `(14)/(3)`, and `normalize_text(r"\text{\[\frac{14}{3}\]}")` also yields `(14)/(3)`. Note the subtle behavior on `\sqrt{\frac{1}{2}}`: the inner `\frac` still has braces when the `\sqrt` regex runs first, so it becomes `sqrt(\frac{1}{2})` and then the braces are stripped later unless the fraction rule runs on the inner content first. This is exactly the kind of ordering edge case that requires a test suite [1].

## 5. Symbolic equivalence with SymPy

Even normalized strings such as `(14)/(3)` and `(28)/(6)` are different text but equal numbers. SymPy parses both into exact symbolic expressions, and comparing `simplify(gtruth - pred) == 0` decides equality for fractions, radicals, decimals, and simple algebraic forms. The book's parser enables standard transformations plus implicit multiplication (so `2y` means `2*y`), evaluates simple constants, and guards against long garbage inputs and a list of parser exceptions observed on MATH-500 [1].

```python
from sympy.parsing import sympy_parser as spp
from sympy.core.sympify import SympifyError
from sympy.polys.polyerrors import PolynomialError
from tokenize import TokenError
from sympy import simplify

def sympy_parser(expr):
    if expr is None or len(expr) > 2000:
        return None
    try:
        return spp.parse_expr(
            expr,
            transformations=(
                *spp.standard_transformations,
                spp.implicit_multiplication_application,
            ),
            evaluate=True,
        )
    except (SympifyError, SyntaxError, TypeError, AttributeError,
            IndexError, TokenError, ValueError, PolynomialError):
        return None

def equality_check(expr_gtruth, expr_pred):
    if expr_gtruth == expr_pred:
        return True
    gtruth, pred = sympy_parser(expr_gtruth), sympy_parser(expr_pred)
    if gtruth is not None and pred is not None:
        try:
            return simplify(gtruth - pred) == 0
        except (SympifyError, TypeError):
            pass
    return False
```

Worked examples from the book: `equality_check(normalize_text("13/4."), normalize_text("(13)/(4)"))` returns `True`; `0.5` versus `1/2` returns `True`; `14/3` versus `15/3` returns `False`. If both operands parse, `simplify(gtruth - pred)` collapses `14/3 - 28/6` to `0`; if either fails to parse, the check returns `False` rather than raising.

```mermaid
flowchart LR
    A["Model response text"] --> B["get_last_boxed: balanced braces"]
    B -->|"no box"| C["Fallback regex: last number"]
    B -->|"box found"| D["normalize_text: LaTeX and whitespace"]
    C --> D
    D --> E["split_into_parts: tuples and lists"]
    E --> F["sympy_parser per part"]
    F --> G["simplify(gtruth - pred) == 0"]
    G --> H["grade_answer: True or False"]
```

*Figure 2: The complete verifier pipeline from raw response to boolean verdict. Each arrow is a place where formatting or parsing bugs can flip the grade, which is why the pipeline is tested as a unit on a labeled suite.*

> [!question]- Think first: `equality_check(normalize_text("1/2"), normalize_text("0.5"))` returns `True`, but `equality_check(normalize_text("0.3333333333"), normalize_text("1/3"))` returns `False`. Is that a bug?
> **Solution:** No. SymPy parses `0.3333333333` as an exact rational $3333333333/10^{10}$, which differs from $1/3$; `simplify` of the difference is a nonzero rational, not zero. A model that writes a truncated decimal of a repeating fraction is mathematically unequal to the exact answer under exact symbolic comparison. This is a deliberate strictness choice; if the benchmark wants tolerance, it must define and test a numeric fallback separately.

## 6. Grading tuple and interval-like answers

Many MATH-500 answers are ordered pairs or lists, such as `(3, \pi/2)` or `(14/3, 2/3)`. The book first splits outer bracketed strings that contain a comma into parts, then requires the predicted and reference parts to have equal length and compares each pair with `equality_check` [1].

```python
def split_into_parts(text):
    result = [text]
    if text:
        if (len(text) >= 2 and text[0] in "([" and text[-1] in ")]"
                and "," in text[1:-1]):
            items = [p.strip() for p in text[1:-1].split(",")]
            if all(items):
                result = items
    else:
        result = []
    return result

def grade_answer(pred_text, gt_text):
    result = False
    if pred_text is not None and gt_text is not None:
        gt_parts = split_into_parts(normalize_text(gt_text))
        pred_parts = split_into_parts(normalize_text(pred_text))
        if gt_parts and pred_parts and len(gt_parts) == len(pred_parts):
            result = all(equality_check(gt, pred)
                         for gt, pred in zip(gt_parts, pred_parts))
    return result
```

The book's 16-case test suite covers fractions, `\sqrt{8}/2 = sqrt(2)`, LaTeX wrappers, equal and permuted tuples, mismatched tuple lengths, decimals, repeating-decimal truncation, mixed numbers, `\text{}`, percentages, `\cdot`, degrees, `\left(...\right)`, and unicode superscripts; all 16 pass [1]. Two representative cases are `grade_answer(r"\frac{\sqrt{8}}{2}", "sqrt(2)") → True` and `grade_answer("(2, 1)", "(1, 2)") → False`.

| Probe case | Verdict | Mechanism |
| --- | --- | --- |
| `3/4` vs `\frac{3}{4}` | True | `\frac` converted to division, then SymPy equality |
| `\frac{\sqrt{8}}{2}` vs `sqrt(2)` | True | `\sqrt` converted to `sqrt(...)`, radical simplifies |
| `(14/3, 2/3)` vs `(14/3, 4/6)` | True | Tuple split, each component compared symbolically |
| `(1, 2, 3)` vs `(1, 2)` | False | Part counts differ |
| `0.3333333333` vs `1/3` | False | Truncated decimal is not symbolically equal to exact rational |
| `2\cdot 3/4` vs `3/2` | True | `\cdot` becomes `*`, arithmetic evaluates |
| `90^\circ` vs `90` | True | Degree markers stripped |
| `50%` vs `1/2` | False | Percent sign removed without dividing by 100 |

*Table 3: Representative verifier behavior on edge cases from the book's test suite [1]. The percentage row is a genuine semantic limitation: stripping `%` makes `50%` parse as `50`, not `0.5`.*

## 7. The MATH-500 evaluation pipeline

MATH-500 is a curated set of 500 competition-style math problems sampled from the MATH dataset, spanning subjects such as algebra, geometry, number theory, and precalculus, with difficulty levels 1–5 and LaTeX answers [1][2]. The book favors it because 500 problems are large enough to be meaningful yet small enough to re-evaluate after every prompting or training change, and because it is widely used in the reasoning-model literature. The dataset provides `problem`, `answer` (ground truth), `solution` (worked solution), `subject`, `level`, and `unique_id`; only `problem` and `answer` are needed for evaluation.

The complete evaluation pipeline has eight steps [1]: load the pretrained LLM; generate an answer to each problem; extract the final answer box; normalize it; verify equivalence; grade answers; load MATH-500; and evaluate accuracy across the dataset. A prompt template requests a boxed final answer on a new line, and the evaluation loop applies the same render, generate, extract, grade sequence to each of the 500 problems:

```python
def render_prompt(prompt):
    return (
        "You are a helpful math assistant.\n"
        "Answer the question and write the final result on a new line as:\n"
        "\\boxed{ANSWER}\n\n"
        f"Question:\n{prompt}\n\nAnswer:"
    )

def evaluate_math500(model, tokenizer, device, math_data, generate_fn):
    correct, total = 0, 0
    for ex in math_data:
        prompt_fmt = render_prompt(ex["problem"])
        response = generate_fn(model, tokenizer, prompt_fmt, device)
        pred = extract_final_candidate(response)
        if grade_answer(pred, ex["answer"]):
            correct += 1
        total += 1
    return correct / total
```

Prompt wording matters more than expected for a small base model. In the book, using no prompt template raised the base model's accuracy by 50% but lowered the official reasoning variant by 40%; swapping `Question:` for the standard `Problem:` phrasing improved the base model by about 20% but hurt the reasoning variant by about 30% [1]. Those swings reflect prompt sensitivity and possible training-data overlap as much as reasoning ability, and they reinforce the rule that evaluation must hold the model, prompt template, and grader fixed when comparing methods. Baseline MATH-500 accuracy in the book is 15.2% for the base model with greedy decoding and 48.2% for the reasoning variant, at 10.1 and 182.1 minutes respectively [1].

## 8. Verifier edge cases and failure modes

A verifier is a program, and it has all the usual bugs plus domain-specific ambiguity. The book notes that `sympy_parser` catches many exception types because the model frequently produces malformed LaTeX on MATH-500 [1]. Beyond parser crashes, the main risk categories are:

- **Semantic loss in normalization:** stripping `%` turns `50%` into `50`; stripping units or currency can make dimensionally wrong answers pass; removing degree symbols makes `90^\circ` equal `90` (fine for angle answers, wrong if units are part of the question).
- **Equivalent forms SymPy cannot reduce:** complicated symbolic answers, trigonometric identities, or equations with assumed domains may not simplify to zero; conversely, `simplify` can occasionally be slow on pathological input.
- **Ordered vs unordered tuples:** tuple comparison is order-sensitive, which is right for coordinates but wrong for set-valued or interval answers; interval notation requires its own canonicalization not implemented in the book's grader.
- **Float tolerance:** exact rational parsing rejects truncated repeating decimals, while approximate scientific answers might require a tolerance rule that must be explicitly designed and tested.
- **Extraction fragility:** multiple boxes, missing boxes, unbalanced braces, and fallback grabbing a number from prose can mis-grade; requiring `\boxed{}` with fallback `none` is safer for RL rewards.
- **Goodhart pressure in RL:** once the verifier is a reward, the policy will exploit its weaknesses (for example omitting a box to trigger a lucky fallback, or formatting games). The verifier must be part of the training review, not treated as ground truth.

The broader evaluation literature motivates this caution. LLM-as-a-judge systems exhibit position bias and verbosity bias and are less reliable than deterministic checks for tasks with checkable answers [3]; when LLM-assisted evaluators replace human judgment, their agreement with human preferences must itself be validated empirically [4]. Process reward models offer a different trade-off: scoring intermediate reasoning steps can outperform outcome-only verification on MATH [2], but process labels are expensive to obtain, while the outcome verifier here is free per call. The book's choice is the outcome verifier because it is deterministic, cheap, and sufficient as both a benchmark metric and a GRPO reward.

> [!question]- Think first: Your model improves MATH-500 accuracy from 40% to 70% after you change `normalize_text` to strip the substring `"no"` and `"not"`. Why is this not a genuine improvement?
> **Solution:** The change corrupts answers containing those letters in LaTeX/words and can make wrong expressions parse as expected values or turn parsing failures into matches; it changes the grader, not the model. Whenever the verifier changes, re-run its labeled test suite and compare old and new verdicts on fixed model outputs before trusting the accuracy delta.

## Key takeaways

- Exact string matching fails for math because equivalent answers vary in LaTeX commands, wrappers, fractions, decimals, and whitespace; grading requires extraction, normalization, and symbolic comparison.
- Evaluation methods split into benchmark-based (multiple choice, verifiers, leaderboards) and judgment-based (human preference, LLM judges); verifiers uniquely provide a deterministic per-example reward for RL.
- The last `\boxed{...}` is extracted with balanced-brace parsing from the final `\boxed`; fallback modes `number_then_full`, `number_only`, and `none` control behavior when no box exists.
- Normalization canonicalizes LaTeX (`\dfrac`, `\sqrt`, `\cdot`, `^\circ`, wrappers), superscripts, mixed numbers, and thousands separators; ordering of substitutions matters.
- SymPy parses both answers with implicit multiplication and checks `simplify(gtruth - pred) == 0`; parse failures return `False` rather than crashing.
- Tuple answers are split on commas inside outer brackets, required to have equal length, and compared component-wise.
- MATH-500 is a curated 500-problem subset of MATH with problem, answer, and subject fields; the eight-step pipeline evaluates any model or prompting method under a fixed grader.
- Verifier bugs and reward hacking are first-class risks: percentages, truncated decimals, units, interval notation, bare fallbacks, and parser exceptions must be audited with a labeled test suite.

## Chapter exam

Pass bar: reproduce every answer below with notes and AI closed; any missed item means repeating the corresponding cold drill from the [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

Why is `model_answer.strip() == ground_truth.strip()` inadequate for evaluating math reasoning, and what three responsibilities must a verifier separate?

> [!success]- Show solution
> **Answer:** Exact string equality rejects mathematically identical answers written in different notation (`\dfrac{14}{3}` vs `14/3`, `\frac{3}{4}` vs `0.75`) and accepts only accidental textual matches. A verifier must separate (1) locating the final answer candidate (balanced-brace extraction with fallback), (2) normalizing its formatting into canonical syntax, and (3) deciding mathematical equivalence symbolically.
>
> **Why:** Free-form LLM outputs vary in whitespace, LaTeX command aliases, wrappers, and unsimplified forms; string comparison conflates representation with value and cannot scale to automated reward.

### Question 2

Trace `get_last_boxed` on the string `"First \\boxed{2}, then \\boxed{\\frac{14}{3}}"`. What does it return, and which line ensures nested braces are handled?

> [!success]- Show solution
> **Answer:** It finds the last occurrence of `\boxed` (before `\frac{14}{3}`), skips whitespace, enters at `{`, then increments `brace_depth` at the `{` of `\frac`, decrements it at the matching `}`, and decrements to zero at the outer `}`, returning `\frac{14}{3}`. The loop that updates `brace_depth` on every `{` and `}` while scanning until depth reaches zero is what handles nesting; checking `brace_depth != 0` rejects unbalanced input.
>
> **Why:** Starting at `rfind(r"\boxed")` picks the final box, and depth accounting prevents the inner fraction braces from terminating the extraction early.

### Question 3

Normalize the following four answers mentally and state whether they all become the same string: `\dfrac{14}{3}`, `\text{\[\frac{14}{3}\]}`, `(14)/(3)`, and `\left(\frac{14}{3}\right)`.

> [!success]- Show solution
> **Answer:** `\dfrac{14}{3}` → `\frac{14}{3}` → `(14)/(3)`. `\text{\[\frac{14}{3}\]}` → unwrap `\text` and strip `\[ \]` → `\frac{14}{3}` → `(14)/(3)`. `(14)/(3)` stays `(14)/(3)`. `\left(\frac{14}{3}\right)` → remove `\left`/`\right` → `(\frac{14}{3})` → `((14)/(3))`. The first three match; the fourth has an extra pair of parentheses from the enclosing `\left(\right)` and only equals the others after SymPy parsing and simplification, not as a normalized string.
>
> **Why:** Normalization removes LaTeX sizing commands but preserves structural parentheses, so semantically equivalent strings may still differ textually and require symbolic comparison.

### Question 4

Implement, on paper, the logic of `sympy_parser` and `equality_check` for `pred = "(28)/(6)"` and `gtruth = "14/3"`. What happens at each step?

> [!success]- Show solution
> **Answer:** `equality_check` first tests string equality (`False`). `sympy_parser` parses `"14/3"` to the rational `14/3` and `"(28)/(6)"` to the rational `14/3` using standard transformations plus implicit multiplication with `evaluate=True`. Both are non-`None`. `simplify(gtruth - pred)` computes `simplify(14/3 - 14/3) = 0`, so the function returns `True`. The parser's broad exception list ensures malformed input returns `None` instead of crashing.
>
> **Why:** Symbolic simplification recognizes algebraic equality beyond textual identity, which is the core advantage of SymPy over string normalization.

### Question 5

Why does `grade_answer("(14/3, 2/3)", "(14/3, 4/6)")` return `True` while `grade_answer("(1, 2, 3)", "(1, 2)")` returns `False`?

> [!success]- Show solution
> **Answer:** For the first pair, `split_into_parts` splits both normalized strings into two components (`["14/3", "2/3"]` and `["14/3", "4/6"]`), lengths match, and `equality_check` returns `True` for each pair because `2/3` and `4/6` simplify equal. For the second pair, the part counts are 3 and 2, so the length check fails and the result remains `False` without comparing components.
>
> **Why:** Tuple grading requires equal arity and component-wise equivalence; a missing or extra component is not a formatting difference but a different answer structure.

### Question 6

Identify three specific verifier edge cases that can produce wrong grades even when normalization and SymPy work correctly, and propose one test for each.

> [!success]- Show solution
> **Answer:** (1) Percentages: stripping `%` makes `50%` parse as `50`, so `grade_answer("50%", "1/2")` is `False` and `grade_answer("50%", "50")` would be `True`; test both. (2) Truncated decimals versus exact fractions: `0.3333333333` parses as an exact rational unequal to `1/3`; test whether the intended policy is exact or tolerance-based. (3) Units/degrees and fallback extraction: `90^\circ` equals `90`, and a missing box with `number_then_full` can match a number from the derivation; test a response with no box and a wrong final number plus a stray matching step. Other valid answers: tuple ordering for set-valued answers, interval notation, unbalanced braces, parser crashes.
>
> **Why:** These are semantic and extraction failures rather than parser bugs; only an explicit test suite with expected verdicts reveals whether the grader's behavior matches the intended math semantics.

### Question 7

Describe the eight steps of the MATH-500 evaluation pipeline in order and explain why MATH-500 rather than the full MATH dataset is used throughout the book.

> [!success]- Show solution
> **Answer:** (1) Load the pretrained LLM, (2) ask the model to generate an answer for a problem, (3) extract the final answer box, (4) normalize the extracted answer, (5) verify mathematical equivalence, (6) grade answers, (7) load the MATH-500 dataset, and (8) evaluate the model across all 500 problems. MATH-500 is small enough to re-run after every prompting or training change yet large enough to be meaningful, it is widely used in reasoning-model literature for comparison, and it is kept as a held-out evaluation set distinct from the training subset derived from the original MATH dataset [1][2].
>
> **Why:** The pipeline isolates one evaluation contract (prompt template, extraction, normalization, grading, dataset) so accuracy differences between methods are attributable to the method, not the harness.

### Question 8

Your RL training run shows reward climbing to 0.95 while held-out MATH-500 accuracy stays flat. List three hypotheses involving the verifier or prompt contract and one diagnostic for each.

> [!success]- Show solution
> **Answer:** (1) Reward hacking via a missing-box fallback: the policy learns to omit boxes so the regex picks a lucky number from prose; diagnose by measuring the fraction of correct rewards coming from the fallback and re-running with fallback `none`. (2) Train/test overlap or prompt-format leakage: the training subset or prompt template matches examples the model has memorized; diagnose with held-out paraphrases and template swaps. (3) Grader changes or permissive normalization: a recent normalization edit accepts malformed answers; diagnose by re-running the labeled verifier test suite and diffing old versus new verdicts on saved outputs. (Also: training reward uses a different extraction path than held-out evaluation.)
>
> **Why:** A verifier is a reward function, and optimization finds its loopholes; agreement between training reward and held-out verifier-graded accuracy is the evidence that genuine reasoning improved.

## References

[1] **Sebastian Raschka (2026).** *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. Primary textbook, Chapter 3 and Appendix F: math verifier implementation, 16-case grader test suite, MATH-500 evaluation pipeline, and evaluation-method taxonomy.

[2] **Dan Hendrycks, Collin Burns, Saurav Kadavath et al. (2021).** *Measuring Mathematical Problem Solving With the MATH Dataset.* arXiv:2103.03874. https://arxiv.org/abs/2103.03874 — Introduces the MATH dataset of competition problems with LaTeX solutions and answers, from which MATH-500 is drawn.

[3] **Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023).** *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — Analyzes LLM-as-a-judge evaluation, including position bias, verbosity bias, and agreement with human preferences.

[4] **Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024).** *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Studies how LLM-assisted evaluators must be validated against human preferences.

[5] **Hunter Lightman, Vineet Kosaraju, Yura Burda et al. (2023).** *Let's Verify Step by Step.* arXiv:2305.20050. https://arxiv.org/abs/2305.20050 — Compares process supervision against outcome supervision for mathematical reasoning verification.

**Next chapter:** Continue to [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|02 — CoT, sampling, and self-consistency]] to use the verifier while scaling inference-time compute.
