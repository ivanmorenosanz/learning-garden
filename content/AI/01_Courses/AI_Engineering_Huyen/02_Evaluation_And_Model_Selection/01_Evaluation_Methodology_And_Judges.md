---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 3"
  - "Shannon (1948), A Mathematical Theory of Communication, Bell System Technical Journal 27(3), DOI: 10.1002/j.1538-7305.1948.tb01338.x"
  - "Chen et al. (2021), Evaluating Large Language Models Trained on Code, arXiv:2107.03374"
  - "Zheng et al. (2023), Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, arXiv:2306.05685"
  - "Shankar et al. (2024), Who Validates the Validators?, arXiv:2404.12272"
  - "Rogan & Gladen (1978), Estimating Prevalence from the Results of a Screening Test, American Journal of Epidemiology 107(1)"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - evaluation
  - llm-as-a-judge
  - perplexity
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Evaluation methodology and AI judges

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Theme: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering#Theme 2 — Evaluation methodology and model selection|Theme 2 — Evaluation methodology and model selection]] · Prev: [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/02_Understanding_Foundation_Models|02 — Understanding foundation models]] · Next: [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/02_Evaluating_AI_Systems_And_Model_Selection|02 — Evaluating AI systems and model selection]]

> [!abstract] Abstract
> Evaluating foundation models is fundamentally harder than grading closed-ended classifiers because outputs are open-ended, models are opaque, and public benchmarks saturate quickly [1]. This chapter organizes evaluation into four families—language-modeling metrics, exact evaluation, subjective AI-as-a-judge evaluation, and comparative ranking—and derives their mathematical relationships: cross-entropy decomposes into data entropy plus Kullback–Leibler divergence [2], bits-per-character and bits-per-byte normalize across tokenizers, and perplexity exponentiates cross-entropy into an effective branching factor. It shows how functional correctness via `pass@k` (used in HumanEval [3]) and reference-similarity metrics (exact, lexical, embedding cosine) complement each other, then examines LLM-as-a-judge systems whose identity is the tuple of model, prompt, and sampling parameters. Empirical results on MT-Bench and Chatbot Arena establish that strong judges can match or exceed human agreement [4] but exhibit self-bias, first-position bias, and verbosity bias, and that judge criteria require validation against human preferences before they can be trusted as production metrics [5][6].

**In one sentence:** Evaluating open-ended foundation models requires moving beyond ad hoc eyeballing to a deliberate mix of language modeling metrics, exact programmatic checks, rubric-driven AI judges, and comparative pairwise ranking—each with known blind spots and biases.

**If you remember only one thing:** Never trust a single evaluation score without knowing what it actually measures, what prompt or judge produced it, and whether it correlates with real user success.

> [!info] New to model evaluation?
> Think of grading a multiple-choice exam versus judging a cooking contest. Multiple-choice grading is a stencil: one answer key, instant and exact. Judging a cooking contest has no single recipe—two chefs can make excellent but different dishes, and the judge's taste, presentation, and plating order can bias the verdict. Foundation-model evaluation is the cooking contest: you need clear criteria, multiple judges, order randomization, and occasional blind tastings to keep scores meaningful.

## Prerequisites

- [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack|01 — Introduction to AI engineering and the stack]] — how foundation models fit into the AI engineering stack.
- [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/02_Understanding_Foundation_Models|02 — Understanding foundation models]] — next-token prediction, tokenization, logprobs, sampling temperature, SFT, and RLHF.
- Basic comfort reading exponents and logarithms (plain-language intuition comes before every formula below).
- Deep dives that pair with this chapter: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]] for executable, schema, and outcome-based checks, and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]] for judge calibration, TPR/TNR, and bias correction.

## 1. Why evaluating foundation models is hard

Traditional machine learning (ML) evaluation usually looks like grading a multiple-choice test. If a classifier is supposed to predict `spam` or `not_spam`, checking whether its output matches the label is fast, exact, and unambiguous. Foundation models break that comfortable assumption in four fundamental ways.

First, **the smarter the model, the harder it is to grade**. Most people can spot a mistake in a first-grader's arithmetic, whereas verifying a PhD-level proof or checking whether a fluent book summary quietly drops a critical argument takes real expertise and time. You can no longer judge an answer by how confident or polished it sounds.

Second, **open-ended tasks have no single ground truth**. Given a sentence in French or a request to summarize a contract, there are dozens of equally valid outputs. Curating an exhaustive list of every acceptable answer is impossible.

Third, **most frontier models are black boxes**. Providers rarely disclose exact training datasets, architectures, or post-training recipes, so you can evaluate a model only from its observable outputs.

Fourth, **public benchmarks saturate quickly and expand unevenly**. Once models hit near-perfect scores on a benchmark, it stops separating strong models from weak ones. GLUE (2018) saturated in roughly a year and gave way to SuperGLUE (2019); NaturalInstructions (2021) gave way to Super-NaturalInstructions (2022); MMLU (2020) gave way to MMLU-Pro (2024). Meanwhile, general-purpose models are also evaluated to *discover* new capabilities, not just measure known ones.

Because systematic evaluation is hard, many teams fall back on word of mouth or "vibe checks" with a small pile of ad hoc prompts. That may get a prototype off the ground, but it hides catastrophic failures (hallucinated legal citations, false refund policies, unsafe advice) and makes iteration slow and unreliable.

```mermaid
flowchart TD
    A["AI Output Evaluation"] --> B["Language Modeling Metrics"]
    A --> C["Exact Evaluation"]
    A --> D["Subjective Evaluation"]
    A --> E["Comparative Evaluation"]
    B --> B1["Entropy, Cross-Entropy, BPC/BPB, Perplexity"]
    C --> C1["Functional Correctness (pass@k)"]
    C --> C2["Similarity vs. Reference (Exact, Lexical, Semantic)"]
    D --> D1["AI as a Judge (General or Specialized)"]
    E --> E1["Pairwise Preference (Elo, Bradley-Terry)"]
```

*Figure 1: Taxonomy of foundation-model evaluation methods. Language-modeling metrics score token probabilities, exact methods verify behavior or reference overlap, subjective judges score open-ended quality, and comparative methods rank models head-to-head [1].*

**Bad:** Evaluating a new model by asking three coworkers to paste five favorite prompts into a chat box and picking whichever answer "feels sharper."

**Good:** Defining repeatable checks tailored to known failure modes—combining automated exact tests where possible, rubric-anchored AI judges for open-ended quality, and human spot-checks to verify the judges.

## 2. Language modeling metrics: entropy, cross-entropy, and perplexity

Because most foundation models have an autoregressive language model at their core, their next-token prediction quality often correlates with downstream capability. Four closely related metrics capture this: **entropy**, **cross-entropy**, **bits-per-character (BPC) / bits-per-byte (BPB)**, and **perplexity (PPL)**. Knowing one lets you derive the others.

### Plain-language intuition before the math

**Entropy** measures how much surprise—or information—a language carries per token [2]. Imagine describing a position inside a square:

- Language A has **2 tokens** (`upper`, `lower`). You need **1 bit** (0 or 1) to encode each token. Its entropy is `1 bit`.
- Language B has **4 tokens** (`upper-left`, `upper-right`, `lower-left`, `lower-right`). You need **2 bits** (00, 01, 10, 11) to encode each token. Its entropy is `2 bits`.

Lower entropy means the next token is easier to predict; higher entropy means more uncertainty and more bits needed to encode each token.

**Cross-entropy** asks: how surprised is *our specific model* `Q` when reading text drawn from the true data distribution `P`? It equals the inherent unpredictability of the data `H(P)` plus how far the model's learned distribution diverges from reality, measured by Kullback–Leibler (KL) divergence:

$$H(P, Q) = H(P) + D_{\mathrm{KL}}(P \,\|\, Q)$$

Here $H(P)$ is the entropy of the true data distribution $P$ in bits, $Q$ is the model's predicted token distribution, $D_{\mathrm{KL}}(P \,\|\, Q)$ is the Kullback–Leibler divergence measuring the extra bits wasted by using $Q$ instead of $P$, and $H(P, Q)$ is the model's cross-entropy loss. Notice that cross-entropy is **not symmetric**: $H(P, Q) \neq H(Q, P)$. During pretraining, the model tries to minimize $H(P, Q)$. If the model matches the true distribution perfectly, $D_{\mathrm{KL}}(P \,\|\, Q) = 0$ and cross-entropy equals the data's true entropy $H(P)$.

### Comparing across tokenizers with BPC and BPB

If one model uses characters as tokens and another uses words or subwords, "bits per token" is apples-to-oranges. **Bits-per-character (BPC)** divides bits per token by the average characters per token:

$$\mathrm{BPC} = \frac{H_{\text{bits/token}}}{n_{\text{chars/token}}},$$

where $H_{\text{bits/token}}$ is cross-entropy in bits per token and $n_{\text{chars/token}}$ is the average number of characters represented by one token.

- Worked example: Suppose a model has a cross-entropy of **6 bits/token**, and each token averages **2 characters**. Its BPC is $6 / 2 = 3\text{ bits/character}$.

Because character encodings vary (ASCII uses 7 bits/character; UTF-8 uses 8 to 32 bits/character), **bits-per-byte (BPB)** standardizes further by measuring bits needed per original byte (8 bits):

$$\mathrm{BPB} = \frac{\mathrm{BPC}}{b_{\text{char}} / 8},$$

where $b_{\text{char}}$ is the number of bits per character in the original encoding (7 for ASCII).

- Worked example: Using the same BPC of **3 bits/character** with 7-bit ASCII characters ($7/8$ byte per character), the BPB is $3 / (7/8) = 3.43\text{ bits/byte}$. That means the model can compress the original text to less than half its raw byte size ($3.43 / 8 \approx 42.9\%$).

### Perplexity (PPL)

**Perplexity** exponentiates entropy or cross-entropy to turn bits (or nats) into an effective branching factor—roughly, how many equally likely choices the model feels it is choosing among at each step.

$$\mathrm{PPL}(P, Q) = 2^{H(P, Q)} \quad (\text{when } H \text{ is in bits})$$

$$\mathrm{PPL}(P, Q) = e^{H(P, Q)} \quad (\text{when } H \text{ is in nats, e.g. PyTorch/TensorFlow})$$

Here $H(P, Q)$ is cross-entropy in bits (base 2) or nats (base $e$), and $\mathrm{PPL}$ is the effective number of equally likely next tokens.

- Worked example: A perfect model on the 4-token square language has cross-entropy $H = 2\text{ bits}$, so $\mathrm{PPL} = 2^2 = 4$. It faces 4 equally likely next tokens.
- Reference scale: Strong English LLMs routinely achieve perplexity around **3** or lower on standard text—meaning even out of a 10,000–100,000+ token vocabulary, their uncertainty is equivalent to guessing among roughly 3 equally likely options.

For a concrete token sequence $x_1, x_2, \dots, x_n$, you compute a model's perplexity directly from the token probabilities (or logprobs) it assigns to each next token:

$$\mathrm{PPL}(x_1, \dots, x_n) = \left( \prod_{i=1}^{n} \frac{1}{P(x_i \mid x_1, \dots, x_{i-1})} \right)^{\frac{1}{n}}$$

Here $n$ is the sequence length, $x_i$ is the token at position $i$, and $P(x_i \mid x_1, \dots, x_{i-1})$ is the model's conditional probability for the observed token given its prefix. Equivalently, in log space, $\log \mathrm{PPL} = -\frac{1}{n}\sum_{i=1}^{n} \log P(x_i \mid x_{<i})$.

| Metric | Formula | Unit | Cross-tokenizer comparable? | Best used for |
| --- | --- | --- | --- | --- |
| Entropy $H(P)$ | $-\sum_x P(x)\log P(x)$ | bits or nats | No | Intrinsic uncertainty of a text distribution |
| Cross-entropy $H(P, Q)$ | $H(P) + D_{\mathrm{KL}}(P \,\|\, Q)$ | bits or nats/token | No | Pretraining objective and loss curves |
| BPC | $H_{\text{bits/token}} / n_{\text{chars/token}}$ | bits/character | Partially (depends on encoding) | Comparing models with different tokenizers on same text |
| BPB | $\mathrm{BPC} / (b_{\text{char}}/8)$ | bits/byte | Yes | Fair comparison across tokenizers and encodings |
| Perplexity | $2^{H}$ or $e^{H}$ | effective choices | No | Intuition, contamination checks, data filtering |

*Table 1: Language-modeling metrics and their comparability. Only BPB is invariant to both tokenizer segmentation and source text encoding [1][2].*

> [!info] Why logprobs aren't always available
> Computing perplexity on your own text requires per-token probabilities (`logprobs`). Many commercial APIs hide or limit `logprobs` to reduce the risk of distillation or model extraction.

### Interpreting perplexity—and why it correlates imperfectly with downstream tasks

Perplexity is lower (better) under three predictable conditions: **more structured data** (HTML tags follow predictable syntax, unlike casual prose), **smaller vocabulary** (predicting characters is easier than predicting whole words), and **longer context length** (more preceding tokens narrow down what comes next).

In pretraining, lower perplexity generally tracks stronger capabilities—for example, across GPT-2 sizes (117M to 1,542M parameters), larger models consistently achieved lower perplexity across WikiText, PTB, and LAMBADA and higher LAMBADA accuracy. Beyond pretraining, perplexity is also useful for **data contamination detection** (suspiciously low PPL on a benchmark suggests memorization), **deduplication** (keep high-PPL novel examples), and **anomaly/gibberish detection**.

> [!warning] Production trap: perplexity after post-training and quantization
> Post-training techniques like SFT and RLHF optimize a model to *complete tasks*, not to imitate raw internet distributions. As a result, a model's perplexity often **increases** after post-training ("entropy collapse"). Quantization (reducing numerical precision) can also shift perplexity in unexpected ways. Never pick between two post-trained chat models solely by raw perplexity.

Before moving to exact evaluation methods, test your intuition on comparing perplexity across units and tokenizers.

> [!question]- Think first: Model A reports a cross-entropy of 2.0 nats on a dataset using word-level tokenization, while Model B reports a cross-entropy of 2.0 bits using subword tokenization. Can you conclude they have the same predictive quality?
> **Solution:** No—for two separate reasons. First, nats use base $e$ ($e^2 \approx 7.39$ perplexity) while bits use base $2$ ($2^2 = 4.0$ perplexity), so the units are not comparable. Second, even after converting units, different tokenizers change the number of tokens per sentence; you must convert to a tokenizer-independent metric like bits-per-byte (BPB) to compare models fairly.

## 3. Exact evaluation: functional correctness and similarity

Unlike subjective grading, **exact evaluation** produces unambiguous, reproducible results. For open-ended tasks, exact evaluation splits into two families: **functional correctness** and **similarity measurements against reference data**. The production engineering details for both families live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]].

### Functional correctness and `pass@k`

**Functional correctness** checks whether the output actually does what the task requires. It is the gold standard whenever outcomes are programmatically verifiable—most famously in code generation (unit tests), text-to-SQL (execution accuracy against a database), game bots (score), and optimization tasks (energy or latency saved).

Benchmarks like **HumanEval** [3], **MBPP**, **Spider**, **BIRD-SQL**, and **WikiSQL** use functional correctness. Because sampling is probabilistic, coding benchmarks commonly report **`pass@k`**: generate $k$ candidate solutions per problem, and count the problem as solved if *any* of the $k$ samples passes every unit test.

- Worked example: On a 10-problem coding suite, you generate $k = 3$ solutions per problem. If at least one sample passes all unit tests on 5 of the 10 problems, your **`pass@3`** score is `5 / 10 = 50%`. In expectation, `pass@1 <= pass@3 <= pass@10` because more attempts raise the chance of hitting a valid solution.

For $n \ge k$ samples per problem with $c$ passing test cases, the unbiased estimator used in the HumanEval paper is

$$\mathrm{pass@}k = \mathbb{E}_{\text{problems}}\left[ 1 - \frac{\binom{n - c}{k}}{\binom{n}{k}} \right],$$

where $n$ is the number of generated samples per problem, $c$ is the number of those samples that pass all tests, and $k$ is the number of samples allowed at evaluation time. It estimates the probability that at least one of $k$ independent samples passes [3].

### Similarity measurements against reference data

When you cannot execute an output to check it, you compare the generated response against one or more human- or AI-written **reference responses** (ground truths). Metrics fall into three levels of sophistication:

| Method | What it measures | Strengths | Key failure mode | Examples |
| --- | --- | --- | --- | --- |
| **Exact match** | Binary match (or substring match) against reference | Instant, deterministic, zero ambiguity | Rejects valid paraphrases (`"How is it going?"` vs. `"How are you?"`); substring matching accepts `"September 12, 1929"` when checking for `"1929"` | Trivia, simple arithmetic |
| **Lexical similarity** | Surface overlap of characters, words, or n-grams (edit distance, unigrams/bigrams) | Fast, cheap, well-studied in translation | Penalizes correct wording missing from references; ignores meaning (BLEU looks similar for right and wrong HumanEval code) | Edit distance, BLEU, ROUGE, METEOR++, TER, CIDEr |
| **Semantic similarity** | Distance between vector **embeddings** of output and reference (cosine similarity) | Captures meaning (`"What's up?"` ≈ `"How are you?"`) without needing exhaustive references | Dependent on embedding model quality; misses subtle factual flips; nontrivial compute cost | BERTScore, MoverScore |

*Table 2: Reference-based similarity methods from exact match to embeddings. Each step captures more valid variation but loses some precision or adds compute cost [1].*

Let's make **lexical vs. semantic** concrete with worked numbers:

- **Word overlap (lexical):** Reference is `"My cats scare the mice"` (5 words). Response A (`"My cats eat the mice"`) shares 4/5 words (`80%`). Response B (`"Cats and mice fight all the time"`) shares 3/5 words (`60%`).
- **Edit distance (fuzzy matching):** Converting `"bad"` to `"bard"` takes 1 insertion (`1` edit). Converting `"bad"` to `"cash"` takes 3 substitutions (`3` edits). Fewer edits means higher lexical similarity.
- **Cosine similarity (semantic):** Given embedding vectors $A$ (generated) and $B$ (reference):

$$\cos(A, B) = \frac{A \cdot B}{\|A\| \, \|B\|}$$

Here $A$ is the generated-output embedding vector, $B$ is the reference embedding vector, $A \cdot B$ is their dot product, and $\|A\|$, $\|B\|$ are their Euclidean norms. A score of `1` means identical direction (meaning), `0` means orthogonal (unrelated), and `-1` means opposite. If $A = [0.11, 0.02, 0.54]$, its Euclidean ($L_2$) norm is $\|A\| = \sqrt{0.11^2 + 0.02^2 + 0.54^2} \approx 0.551$.

> [!tip] Expert corner: bad references poison reference-based evals
> In the WMT 2023 Metrics shared task, organizers discovered widespread errors in human reference translations. Low-quality references are a major reason reference-free metrics (including AI judges) have become strong contenders for correlating with human judgment.

Keep that limitation of reference matching in mind as you evaluate the following code-generation scenario.

> [!question]- Think first: Why did OpenAI find that BLEU scores fail badly when evaluating generated code on HumanEval?
> **Solution:** BLEU measures surface n-gram overlap against a reference implementation. Two syntactically different programs can both pass every unit test (low BLEU), while a buggy program missing a single minus sign or edge case can closely resemble the reference (high BLEU). Functional correctness (`pass@k`) directly tests execution behavior.

## 4. AI as a judge: design, limitations, and specialized judges

**AI as a judge** uses a foundation model to evaluate another model's output. It gained massive adoption (58% of evaluations on LangChain's platform in 2023) because it is fast, relatively cheap compared to human annotators, flexible enough to grade any custom criterion, and **reference-free**—meaning it works directly in production where ground truths do not exist.

Studies confirm that strong judges track humans reasonably well: on **MT-Bench**, GPT-4 agreed with humans **85%** of the time (higher than inter-human agreement of **81%**), and **AlpacaEval**'s judge achieved a **0.98** correlation with the human-ranked Chatbot Arena leaderboard [4]. Judges can also output a rationale explaining their verdict, making audits much easier.

### Designing effective judge prompts and rubrics

An AI judge is **not just a model**—it is the combination of **(model + prompt + sampling parameters)**. Changing any of the three creates a different judge. You can use AI judges in three patterns:

1. **Pointwise (standalone):** Score a single `(question, answer)` pair on a rubric.
2. **Reference-based:** Compare `(question, reference_answer, generated_answer)` and decide equivalence or quality.
3. **Pairwise (comparative):** Given `(question, answer_A, answer_B)`, pick which answer is better (or tie).

Every strong judge prompt specifies three elements explicitly:

1. **Task:** What the judge is evaluating (e.g., groundedness of a summary against a source document).
2. **Criteria:** Concrete rules defining good vs. bad outputs (avoid vague words like "quality").
3. **Scoring system:** Prefer **classification** (`pass/fail`, `relevant/irrelevant/neutral`) or **narrow discrete scales** (`1–5`). LLMs handle text labels better than numbers, and wide or continuous scales (`0–1` or `1–100`) increase variance. Include concrete **few-shot examples** with rationales for each score band.

**Bad:** `"Rate this answer from 1 to 100 on how good it is."`

**Good:** `"Evaluate whether every factual claim in the Answer is supported by the Context. Output a JSON object with 'verdict' ('SUPPORTED' or 'UNSUPPORTED') and 'reason' quoting the exact unsupported claim. Example 1 (UNSUPPORTED): ... Example 2 (SUPPORTED): ..."`

> [!warning] Technical rigor note: binary verdicts vs. Likert 1–5 scales
> The chapter describes both categorical rubrics and narrow discrete `1–5` scales as acceptable. For a production metric that must be **calibrated against human labels**, default to a **binary pass/fail (or crisp three-way) verdict**: Likert `1–5` scales compress variance, invite central-tendency scoring, and make per-band TPR/TNR calibration hard unless every band is anchored with strict boundary examples. Either way, define the scale, the boundary examples, and the judge model/prompt version up front; see [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]] for TPR/TNR calibration and the Rogan–Gladen true-pass-rate correction [6]. Empirical validation against human preference labels is not optional: Shankar et al. show that unvalidated LLM judge criteria can systematically disagree with human judgments even when the judge looks well-prompted on a few examples [5].

### Core limitations and biases

Even well-prompted AI judges carry serious limitations you must design around:

- **Inconsistency:** Because LLMs are probabilistic, the same judge can assign different scores on repeated runs. Adding rubric examples helped GPT-4 consistency jump from `65%` to `77.5%` on MT-Bench—but quadrupled prompt token cost. Set `temperature: 0` to reduce variance.
- **Criteria ambiguity & drift:** Frameworks do not standardize names. Built-in `faithfulness` uses `1–5` in MLflow, `0/1` in Ragas, and `YES/NO` in LlamaIndex. You cannot compare scores across tools, and silently editing a judge prompt invalidates month-over-month trend charts. Never trust a judge whose model and prompt you cannot inspect.
- **Cost and latency:** Running GPT-4 to generate *and* grade 3 criteria multiplies API calls by `4x`. Mitigate with **spot-checking** (evaluate a random subset) or smaller specialized judges. Running a judge inline before returning responses to users also adds latency.
- **Systematic biases:**
  - **Self-bias:** Models favor their own outputs (in Zheng et al. 2023, GPT-4 boosted its own win rate by **~10%**, Claude-v1 by **~25%**) [4].
  - **First-position bias:** In pairwise comparisons, judges tend to favor whichever response appears first (the opposite of human *recency bias*). Mitigate by running every pair twice in swapped order (`A/B` and `B/A`) and requiring agreement.
  - **Verbosity bias:** Judges prefer longer answers even when shorter ones are more accurate (Wu & Aji 2023 showed both GPT-4 and Claude-1 favoring ~100-word answers with errors over concise ~50-word correct answers).

| Judge bias | Observable symptom | Concrete mitigation |
| --- | --- | --- |
| Self-bias | Model rates its own outputs higher (~10% GPT-4, ~25% Claude-v1) | Use neutral or cross-family judges; ensemble across model families |
| First-position bias | Slot A wins more often than slot B | Evaluate both orderings `(A, B)` and `(B, A)`; require agreement |
| Verbosity bias | Longer flawed answer beats shorter correct answer | Explicit rubric rule for conciseness/accuracy; few-shot counterexamples |
| Inconsistency | Same input yields different verdicts across runs | `temperature = 0`, fixed seed, multiple samples or majority vote |
| Criteria drift | Month-over-month score shifts after prompt/tool change | Version judge model, prompt, rubric, and sampling config; re-baseline on change |

*Table 3: Common LLM judge biases, symptoms, and mitigations [1][4][5].*

### What models can act as judges?

You do not always need a frontier model as your judge. Teams use three setups: a **stronger judge** grading a cheaper production model (offline or on a sample), **self-evaluation / self-critique** for sanity checks and iterative revision, or **small specialized judges** trained narrowly for one rubric.

Three families of specialized judges stand out:

- **Reward models:** Take `(prompt, response)` and output a scalar score (e.g., Google's **Cappy**, a lightweight 360M-parameter scorer returning `0–1`).
- **Reference-based judges:** Compare a candidate to a reference plus rubric (e.g., **BLEURT** returning roughly `-2.5` to `1.0`, or **Prometheus**, which takes `(prompt, response, reference, rubric)` and scores `1–5`).
- **Preference models:** Take `(prompt, response_1, response_2)` and predict human preference plus rationale (e.g., **PandaLM**, **JudgeLM**).

> [!question]- Think first: Your team evaluates Model X against Model Y using Model X as the pairwise judge, putting Model X's output always in slot A. Model X wins 78% of matches. What two biases are almost certainly inflating that number, and how would you fix the experiment?
> **Solution:** Self-bias (Model X favors its own style and likelihood distribution) and first-position bias (slot A gets an unfair boost). Fix it by using a neutral third-party judge (or an ensemble of judges from different model families) and evaluating every pair twice with swapped slot ordering (`(A, B)` and `(B, A)`), counting a win only when both orders agree.

## 5. Ranking models with comparative evaluation

Often you do not care about an absolute score—you want to know **which model is better**. **Pointwise evaluation** scores each model separately and sorts the numbers. **Comparative evaluation** puts two models head-to-head on the same prompt and asks a human or AI judge to pick a winner (or declare a tie).

Subjective comparisons are easier for humans than assigning absolute scores, especially when outputs surpass an annotator's ability to write from scratch. Comparative evaluation also avoids benchmark saturation as long as stronger models keep entering the pool. It differs from **A/B testing**: in A/B testing, a user sees only *one* model at a time; in comparative evaluation, the evaluator sees *both* outputs side by side.

> [!important] Preference voting is not for objective facts
> Only collect preference votes when voters can actually judge quality (e.g., drafting assistance or copywriting). Asking a non-expert user to pick between two conflicting medical or math answers produces noisy or dangerously wrong preference signals.

### From pairwise matches to rankings: Elo and Bradley-Terry

Every match yields a record `(Model A, Model B, Winner)`. With two models, the higher win rate wins. With $N$ models, there are $\binom{N}{2} = N(N-1)/2$ pairs (e.g., `57` models produce `1,596` pairs), making raw head-to-head tables hard to read directly.

Rating algorithms compress match history into a scalar skill score for each model so that a higher-ranked model is predicted to beat a lower-ranked model more than `50%` of the time:

- **Elo** updates scores sequentially after each match, which makes it sensitive to the **order** in which matches arrive.
- **Bradley-Terry** fits all model scores jointly from the full match matrix using maximum likelihood estimation, eliminating match-order sensitivity. **LMSYS Chatbot Arena** originally used Elo before switching to Bradley-Terry (scaling Bradley-Terry outputs to look like familiar Elo ratings). Under Bradley-Terry, the probability that model $i$ beats model $j$ is
  $$P(i \succ j) = \frac{e^{s_i}}{e^{s_i} + e^{s_j}} = \sigma(s_i - s_j),$$
  where $s_i, s_j$ are latent skill scores and $\sigma$ is the logistic sigmoid. Scores are identifiable only up to an additive constant, so implementations anchor the mean or one reference model to zero.

```mermaid
flowchart LR
    A["User Prompt"] --> B["Sample 2 Anonymous Models"]
    B --> C["Side-by-Side Responses"]
    C --> D["Human or AI Vote (A / B / Tie)"]
    D --> E["Match Log (A, B, Winner)"]
    E --> F["Bradley-Terry Rating Fit"]
    F --> G["Ranked Leaderboard"]
```

*Figure 2: Comparative evaluation pipeline. Anonymous samplings feed pairwise votes into a match log, and a global Bradley-Terry fit converts the log into order-independent ratings [1][4].*

### Key challenges of comparative evaluation

- **Scalability and transitivity:** Pairs grow quadratically with the number of models ($O(N^2)$). Algorithms rely on **transitivity** (if $A > B$ and $B > C$, assume $A > C$) to avoid comparing every pair directly—but human preferences and multi-topic model strengths are often *non-transitive*. Active matching algorithms help by sampling pairs with the highest uncertainty instead of picking randomly. Adding a new private model also requires matching it against existing models, unlike pointwise benchmarks.
- **Standardization and prompt skew:** Crowdsourced arenas capture real wild prompts—including noise. In 33,000 public Chatbot Arena prompts (2023), 180 were literally `"hello"` or `"hi"`, and one riddle appeared 44 times. Simple prompts fail to separate strong models, while casual voters may reward confident, polished wrong answers or downvote appropriate safety refusals. Filtering for hard prompts or using trained domain evaluators helps, at higher cost.
- **Comparative vs. absolute performance:** A ranking tells you *B beats A*, not whether *either* model is good enough for production. Model B beating Model A `51%` of the time could mean both are great, both are broken, or B solves `1%` more support tickets—making cost-benefit math impossible without absolute metrics alongside rankings.

## Build and experiment task

Create a small local Python evaluation script (no external paid APIs required, or use any local/mock model) that demonstrates **both** exact evaluation and bias-aware pairwise judging:

1. Build a tiny 5-item dataset where each item has a `(prompt, reference_answer, candidate_a, candidate_b)` with at least one short paraphrase and one verbose-but-wrong candidate.
2. Compute exact match, simple word-overlap lexical score, and (if you have an embedding model) cosine similarity for each candidate.
3. Run a pairwise judge **twice** per item—once as `(A, B)` and once as `(B, A)`—and flag any item where the judge flips its verdict (position bias).
4. **Verification:** Confirm your script reports (a) a paraphrase case where exact match fails (`0`) while semantic/lexical scoring is nonzero, and (b) position-swap consistency rate across all 5 items.

## Key takeaways

- Foundation model evaluation is harder than traditional ML because outputs are open-ended, models are black boxes, stronger models require deeper expertise to verify, and public benchmarks saturate rapidly.
- Language modeling metrics (entropy, cross-entropy, BPC/BPB, perplexity) measure next-token uncertainty and are great for pretraining, contamination detection, and deduplication—but **BPB** is needed to compare across tokenizers, and **perplexity rises** after SFT/RLHF so it is unreliable for ranking post-trained chat models.
- Exact evaluation includes **functional correctness** (`pass@k` via unit tests or execution—the gold standard for code and SQL) and **reference similarity** (exact match, lexical BLEU/ROUGE, semantic embedding cosine similarity like BERTScore).
- **AI as a judge** is fast, flexible, and reference-free, but a judge is the full tuple `(model, prompt, sampling parameters)`. Always inspect prompts, prefer narrow discrete or categorical rubrics with few-shot examples, validate criteria against human labels, and lock judge versions over time.
- Mitigate judge biases explicitly: **self-bias** (use neutral/cross-family judges), **first-position bias** (swap A/B order), and **verbosity bias** (explicitly reward conciseness and accuracy).
- **Comparative evaluation** (pairwise preference fitted with Bradley-Terry rather than order-sensitive Elo) resists saturation and captures subjective preference, but suffers from $O(N^2)$ scaling, potential non-transitivity, prompt distribution skew, and inability to measure absolute production readiness.

## Chapter exam

> Pass bar: Answer at least **6 of 8** correctly without opening solutions. Log your score and schedule D+1/D+3/D+7/D+16 reviews in [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00_Study_Plan]].

### Question 1

A model achieves a cross-entropy of `3 bits/token` on a test corpus where each token averages `3 ASCII characters` (7 bits per character). Compute its **BPC**, **BPB**, and **perplexity** (in token units).

> [!success]- Show solution
> **Answer:** `BPC = 1.0 bits/character`, `BPB ≈ 1.14 bits/byte`, `PPL = 8`.
>
> **Why:** BPC divides bits/token by characters/token (`3 / 3 = 1.0`). BPB adjusts for 7-bit ASCII characters (`1.0 / (7/8) = 8/7 ≈ 1.14`). Perplexity exponentiates the bit cross-entropy (`2^3 = 8`), meaning uncertainty equivalent to choosing among 8 equally likely tokens.

### Question 2

Why can a model's perplexity on a general English corpus *increase* after RLHF/SFT while its usefulness to end users dramatically improves?

> [!success]- Show solution
> **Answer:** Post-training shifts the model's probability mass away from imitating raw internet text distributions toward task-completing responses ("entropy collapse").
>
> **Why:** Perplexity measures how closely the model predicts the reference text distribution. SFT and RLHF intentionally concentrate probability on helpful, aligned answers rather than all statistically plausible continuations, raising raw perplexity even as downstream task quality improves.

### Question 3

Your coding model generates `k = 5` candidate Python functions for each of 20 benchmark problems. At least one candidate passes all unit tests on 14 problems. What is its `pass@5` score, and how would you expect `pass@1` to compare?

> [!success]- Show solution
> **Answer:** `pass@5 = 70%` (`14 / 20`). `pass@1` is expected to be less than or equal to `70%`.
>
> **Why:** `pass@k` counts a problem as solved if *any* of the $k$ generated samples passes all unit tests. Generating fewer samples (`k = 1` instead of `5`) strictly lowers or matches the expected probability of finding a passing solution.

### Question 4

Give one concrete case where **exact match (substring variant)** accepts a factually wrong answer, and one case where **lexical similarity (BLEU/ROUGE)** penalizes a factually right answer.

> [!success]- Show solution
> **Answer:** Substring exact match accepts `"September 12, 1929"` for the birth date of Anne Frank (actually June 12, 1929) because `"1929"` appears inside it. Lexical similarity penalizes `"How is it going?"` against a reference list containing only `"How are you?"` because there is minimal n-gram overlap.
>
> **Why:** Substring checks ignore surrounding contradicting context, while lexical metrics measure surface token overlap rather than semantic equivalence.

### Question 5

You track a RAG application's monthly quality score using a tool's built-in `faithfulness` judge. Last month it scored `4.1` (MLflow) and this month another team switched the eval step to Ragas and reported `0.85`. What went wrong?

> [!success]- Show solution
> **Answer:** Criteria ambiguity and unversioned judge drift—the two tools define and scale `faithfulness` differently (`1–5` in MLflow vs. `0/1` in Ragas) with different underlying prompts.
>
> **Why:** AI judge scores are only meaningful relative to a fixed `(model, prompt, sampling parameters)` configuration. Switching tools or prompts without re-baselining makes trend lines completely incomparable.

### Question 6

A pairwise AI judge consistently prefers longer, slightly inaccurate answers over shorter, exact answers. What bias is this, and list two prompt-level or design-level mitigations?

> [!success]- Show solution
> **Answer:** Verbosity bias. Mitigate by explicitly instructing the rubric to penalize unsupported fluff and reward conciseness, adding few-shot examples where a shorter accurate answer beats a longer flawed one (or upgrading to a stronger/calibrated judge model).
>
> **Why:** Both GPT-4 and Claude-1 exhibited verbosity bias in Wu & Aji (2023), though stronger models tend to exhibit less of it when rubrics and examples are explicit.

### Question 7

Why did LMSYS Chatbot Arena migrate from Elo to Bradley-Terry for computing leaderboard rankings?

> [!success]- Show solution
> **Answer:** Elo is sensitive to the order in which match comparisons arrive, whereas Bradley-Terry estimates scores jointly across the entire match history.
>
> **Why:** Sequential Elo updates can shift rankings based purely on prompt/match ordering. Fitting Bradley-Terry over all recorded pairwise outcomes yields order-independent scores that better predict future head-to-head match outcomes.

### Question 8

Give two reasons why a preference-based voting interface in a production app can actively *harm* model quality if used indiscriminately.

> [!success]- Show solution
> **Answer:** Non-expert users cannot judge factual correctness (rewarding confident falsehoods), and noisy/malicious clicks (or random selection to dismiss the prompt) pollute preference signals used for alignment.
>
> **Why:** Comparative preference voting works only when voters are knowledgeable enough to evaluate the answer—such as when AI accelerates a task the user already knows how to verify.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models*. O'Reilly Media. ISBN 978-1-098-16630-4. https://www.oreilly.com/library/view/ai-engineering/9781098166298/ — primary textbook; Chapter 3 defines the evaluation taxonomy, entropy/perplexity metrics, exact evaluation, AI-as-a-judge design, and comparative rankings.

[2] Claude E. Shannon (1948). *A Mathematical Theory of Communication*. Bell System Technical Journal, 27(3), 379–423. DOI: 10.1002/j.1538-7305.1948.tb01338.x — defines entropy, uncertainty, and channel capacity, the basis of cross-entropy and perplexity metrics.

[3] Mark Chen, Jerry Tworek, Heewoo Jun et al. (2021). *Evaluating Large Language Models Trained on Code*. arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — introduces HumanEval, functional correctness unit tests, and the `pass@k` estimator.

[4] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — measures LLM-judge agreement with humans and documents self-bias, position bias, and verbosity bias.

[5] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences*. arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — demonstrates iterative validation and alignment of LLM judge criteria against human labels.

[6] Walter J. Rogan, Beth Gladen (1978). *Estimating Prevalence from the Results of a Screening Test*. American Journal of Epidemiology, 107(1), 71–76 — provides the Rogan–Gladen correction for true prevalence/true-pass rate given imperfect sensitivity and specificity.

**Next chapter:** [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/02_Evaluating_AI_Systems_And_Model_Selection|02 — Evaluating AI systems and model selection]] — turning these raw evaluation methods into concrete criteria, model selection decisions, and a reliable production evaluation pipeline.
