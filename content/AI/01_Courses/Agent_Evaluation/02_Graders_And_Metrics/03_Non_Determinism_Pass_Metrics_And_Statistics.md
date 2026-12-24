---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 5"
  - "Chen et al., Evaluating Large Language Models Trained on Code (2021), arXiv:2107.03374"
  - "Yao et al., τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains (2024), arXiv:2406.12045"
  - "Wilson, Probable Inference, the Law of Succession, and Statistical Inference (1927)"
  - "McNemar, Note on the Sampling Error of the Difference Between Correlated Proportions or Percentages (1947)"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - statistics
  - metrics
created: 2026-12-22
updated: 2026-12-24
---

# 06 — Non-determinism, pass metrics, and statistics

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 2 — Grading systems and statistical rigor|Theme 2 — Grading systems and statistical rigor]] · Prev: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]] · Next: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]]

> [!abstract] Abstract
> Agent runs are stochastic, so a single pass rate confounds reliability with luck and must be replaced by multi-trial metrics with explicit uncertainty [1]. The code-generation literature defines `pass@k`, the probability that at least one of $k$ independent attempts succeeds, and computes it with an unbiased combinatorial estimator; the agent-reliability dual `pass^k` demands that all $k$ trials succeed and falls sharply as $k$ grows [2][3]. Because empirical pass rates near 0% or 100% break normal approximations, the Wilson score interval provides honest coverage at small sample sizes [4], and version comparisons on identical tasks use McNemar's test for paired binary outcomes [5] or a paired bootstrap for multi-trial scores. This chapter derives these estimators, works through numerical examples and power analysis, and connects quality metrics to cost, latency, and group-wise evaluation.

**In one sentence:** Because agents are stochastic, a single pass rate is not a measurement of reliability; you need multi-trial metrics, confidence intervals, paired comparisons, and cost-aware reporting to separate real improvement from noise.

**If you remember only one thing:** Choose `pass@k` when one success in $k$ tries is enough and `pass^k` when every attempt must succeed, then report uncertainty and compare versions on the same tasks.

> [!info] New to stochastic evaluation?
> Imagine trying to judge whether a basketball player can make a free throw. Shooting once tells you whether that shot went in, not how good the player is. If you only care whether a team can score once in three attempts, one lucky make is enough; if you need the player to make all three under pressure, a 25% miss rate compounds quickly. Measuring the right "at least one" or "all attempts" question, and stating how uncertain your estimate is, is the heart of this chapter.

## 1. Sources of non-determinism

Repeated trials of the same task do not produce identical trajectories [1]. Five sources explain the spread: sampling and decoding randomness, floating-point and hardware variance, mixture-of-experts routing, external API and tool jitter, and multi-turn trajectory branching. Non-determinism compounds: if each of 10 independent steps succeeds with probability 0.9, all 10 succeed only $0.9^{10} \approx 0.35$ of the time. A single run ($k=1$) hides the difference between a reliable and a lucky agent. The canonical derivation and Python module live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]].

> [!note] Formal definition — isolated trial
> A set of $n$ trials on one task is **isolated** when each trial starts from a fresh environment snapshot, uses an independent sampling stream, and cannot observe state written by another trial. Independence across trials is the assumption that makes the binomial and combinatorial estimators below valid [1].

## 2. `pass@k` versus `pass^k`

Both metrics assume independent, isolated trials—reset the environment between trials [1].

- **`pass@k`** is the probability that at least one of $k$ attempts succeeds [2]. With per-trial success probability $p$ it is
  $$
  \text{pass@}k = 1 - (1-p)^k.
  $$
  The unbiased estimator from $n$ trials with $c$ successes is
  $$
  \widehat{\text{pass@}}k = 1 - \frac{\binom{n-c}{k}}{\binom{n}{k}},
  $$
  which equals 1 when $n - c < k$. The naive plug-in $1 - (1 - c/n)^k$ is biased downward.
- **`pass^k`** is the probability that all $k$ trials succeed [3]. With per-trial success $p$ it is
  $$
  \text{pass}^k = p^k.
  $$
  The unbiased estimator is
  $$
  \widehat{\text{pass}^k} = \frac{\binom{c}{k}}{\binom{n}{k}},
  $$
  which equals 0 when $c < k$. The naive plug-in $(c/n)^k$ is biased upward.

| Symbol | Meaning | Domain |
| --- | --- | --- |
| $n$ | Number of independent trials run on one task | integer $\ge k$ |
| $c$ | Number of successful trials among $n$ | $0 \le c \le n$ |
| $k$ | Number of attempts in the product scenario | integer $\ge 1$ |
| $p$ | True per-trial success probability | $[0, 1]$ |

| $k$ | `pass@k` for $p = 0.75$ | `pass^k` for $p = 0.75$ | What the gap means |
| --- | --- | --- | --- |
| 1 | 75.00% | 75.00% | Identical with one trial |
| 2 | 93.75% | 56.25% | One retry lifts `pass@2`; consistency already drops below 60% |
| 3 | 98.44% | 42.19% | Three straight successes happen fewer than half the time |
| 5 | 99.90% | 23.73% | `pass@5` nearly certain; `pass^5` below one in four |
| 10 | ~100% | 5.63% | Divergence complete |

*Table 1: `pass@k` rises while `pass^k` collapses as trial budget $k$ grows, for a per-trial success rate of $p = 0.75$ [3].*

Optimize `pass@k` for coding assistants with test-backed retries, human-in-the-loop exploration, brainstorming, and best-of-$n$ with a verifier [2]. Optimize `pass^k` for unattended support, finance or operations automation, scheduled workflows, and high-trust repeatable tasks [3]. Always report `pass@1` so readers know the per-trial rate.

> [!question]- Think first: An agent succeeds on 75% of trials for a task. What is the probability it succeeds on three consecutive trials, and what is the probability it succeeds at least once in three attempts? Which metric fits an unattended refund bot versus a coding assistant that can try three patches and keep a passing one?
> **Solution:** `pass^3` is $0.75^3 = 0.421875$, or about 42.2%; `pass@3` is $1 - 0.25^3 = 0.984375$, or about 98.4%. The unattended refund bot cares about `pass^3`, because every customer interaction must succeed without review. The coding assistant with test-backed retries cares about `pass@3` (plus `pass@1` for first-try quality), because it only needs one working patch among its attempts.

## 3. Confidence intervals and sample size

The naive Wald interval $\hat{p} \pm z\sqrt{\hat{p}(1-\hat{p})/n}$ collapses near 0% and 100% (20 of 20 passes gives $[1.000, 1.000]$, claiming zero uncertainty) [1]. The **Wilson score interval** stays inside $[0, 1]$, is asymmetric near the boundaries, and has better small-sample coverage [4]:

$$
\frac{\hat{p} + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}.
$$

| Symbol | Meaning | Value at 95% confidence |
| --- | --- | --- |
| $\hat{p}$ | Observed task-level pass proportion | $c_{\text{tasks}} / n$ |
| $n$ | Number of independent tasks (or task-level outcomes) | integer |
| $z$ | Standard normal critical value | $1.96$ for two-sided 95% |

For 42 of 50 tasks, $\hat{p} = 0.84$ and the Wilson 95% interval is **$[0.715, 0.917]$**; Wald gives the narrower, shifted $[0.738, 0.942]$ [1]. For planning unpaired comparisons,

$$
n \approx \frac{(z_{\alpha/2} + z_\beta)^2 \left[p_1(1-p_1) + p_2(1-p_2)\right]}{(p_2 - p_1)^2},
$$

where $z_{\alpha/2}$ and $z_\beta$ are the two-sided significance and one-sided power normal quantiles, $p_1$ is the baseline rate, and $p_2$ is the target rate. Detecting +15 points over a 70% baseline takes about **120 tasks per arm**, while +5 points takes about **1,250** per arm [1]. Use one task-level outcome per task, not pooled correlated trials, when computing a Wilson interval.

> [!question]- Think first: A smoke test passes 20 of 20 tasks. What is the 95% Wilson interval, and what does the naive normal approximation report? If you need to detect a +15 point lift over a 70% baseline, roughly how many tasks per arm should you plan for?
> **Solution:** The Wilson 95% interval is about $[0.839, 1.000]$, which honestly reflects that 20 tasks leave plenty of uncertainty; the Wald interval is $[1.000, 1.000]$ and falsely claims certainty. To detect a +15 point unpaired lift over a 70% baseline at 80% power and two-sided $\alpha = 0.05$, plan for roughly 120 tasks per arm, and use paired comparisons on the same tasks to reduce that requirement further.

## 4. Comparing versions rigorously

Run both versions on the same tasks, same trial budget, fresh environment per trial, and analyze paired differences [1]. Two tests cover the shapes:

- **McNemar's test** for paired binary outcomes uses only discordant tasks $b$ (A passes, B fails) and $c$ (A fails, B passes) [5]. Continuity-corrected $\chi^2 = (|b-c| - 1)^2 / (b+c)$ on 1 df; use the exact two-sided binomial p-value for small counts. With $b = 12$, $c = 2$, $\chi^2 \approx 5.79$, $p \approx 0.016$ (exact $p \approx 0.013$).
- **Paired bootstrap** for multi-trial or continuous per-task scores: pair by task index, resample task indices, compute the mean difference on each resample, take the 2.5th–97.5th percentiles, and estimate a two-sided p-value from the bootstrap distribution. For 50 identical tasks (A passes 32, B passes 22, 12 A-only, 2 B-only), the paired difference is 0.20 with 95% CI $[0.06, 0.34]$ and $p \approx 0.005$.

Pairing removes shared task-difficulty variance. With equal variances and correlation $\rho = 0.8$, the paired standard error is $\sqrt{1 - \rho} \approx 0.447$ of the unpaired SE, so paired evaluation needs about one fifth as many tasks for the same precision. Always report effect size and interval alongside the p-value.

| Test | Outcome type | What it uses | When to choose it |
| --- | --- | --- | --- |
| McNemar's test | Paired binary pass/fail per task | Discordant tasks $b, c$ only | Single-trial comparison of two versions |
| Paired bootstrap | Multi-trial or continuous per-task scores | Resampled task indices | `pass@k` / `pass^k` or cost-per-task comparisons |
| Unpaired power plan | Binary pass rate per arm | Effect size and baseline variance | Sizing a new benchmark before running it |

*Table 2: Paired and unpaired statistical tools matched to the comparison being made [1][5].*

> [!question]- Think first: You evaluate two agents on 50 identical tasks. Version A passes 32 and version B passes 22, with 12 tasks passing only on A and 2 passing only on B. Which test uses only the discordant pairs, and what does it show?
> **Solution:** McNemar's test uses only the 14 discordant tasks: $b = 12$, $c = 2$. The continuity-corrected statistic is $(12 - 2 - 1)^2 / 14 \approx 5.79$ on 1 df, with $p \approx 0.016$; the exact two-sided binomial p-value is about 0.013. At $\alpha = 0.05$, reject equal performance and report the paired 20-point difference with its bootstrap interval, plus cost and latency trade-offs.

Paired tests quantify whether a difference is unlikely under equivalent performance, while effect sizes and intervals express how large and uncertain that difference is.

> [!warning] Technical rigor note
> Independence is a modeling assumption, not a property of your script. If trials share a warm cache, a persistent database, or a fixed conversation prefix without reset, the binomial combinatorics behind `pass@k` and `pass^k` are no longer valid and Wilson intervals understate uncertainty. Verify isolation with a sentinel file or database row between trials before trusting any multi-trial metric [1][3].

## 5. Cost, latency, and group-wise metrics

Track efficiency alongside quality: turns per task, tool calls, tokens, time to first token, output tokens per second, p50/p95/p99 latency, tool/API error rate, and **cost per resolved task** = total spend across all trials ÷ number of successful tasks (include failed attempts and retries in the numerator) [1]. Plot quality against cost or latency and choose operating points from the Pareto frontier under explicit SLO ceilings. For example, Agent A resolving 80/100 tasks for \$40 costs \$0.50 per resolved task; Agent B resolving 50/100 for \$20 costs \$0.40 per resolved task—B is cheaper per success, but A resolves 30 more tasks.

When an agent returns $k$ candidate outputs or ranked results, add group-wise metrics: **Success@k** (same idea as `pass@k`), **Precision@k** = relevant in top $k$ ÷ $k$, **Recall@k** = relevant in top $k$ ÷ total relevant, and **AvgSimilarity** = mean pairwise cosine similarity of output embeddings (lower means more diverse; choose the pair set that matters, such as today versus last week).

| Metric | Formula | Question it answers |
| --- | --- | --- |
| Success@k | $1 - (1-p)^k$ with retries/selection | Did at least one of $k$ candidates succeed? |
| Precision@k | $\frac{\lvert \text{relevant} \cap \text{top-}k\rvert}{k}$ | How clean is the top of the ranking? |
| Recall@k | $\frac{\lvert \text{relevant} \cap \text{top-}k\rvert}{\lvert \text{relevant}\rvert}$ | How much relevant material is retrieved? |
| AvgSimilarity | $\frac{2}{k(k-1)}\sum_{i<j}\cos(o_i, o_j)$ | Are the $k$ outputs diverse or redundant? |

*Table 3: Group-wise metrics when an agent returns multiple candidates or ranked items [1].*

## 6. Worked scenario: pass metrics and paired comparison

On a suite where a task has $n = 10$ trials and $c = 6$ successes, unbiased `pass@2` $= 1 - \binom{4}{2}/\binom{10}{2} = 1 - 6/45 = 0.8667$ (naive plug-in 0.84), while unbiased `pass^2` $= \binom{6}{2}/\binom{10}{2} = 15/45 = 0.3333$ (naive plug-in 0.36). Report the per-task estimate averaged across tasks, a Wilson interval on task-level outcomes, and paired testing when comparing versions. The decision tree flows from product promise → metric (`pass@k` vs `pass^k`) → Wilson CI → paired test if comparing → cost/latency SLOs.

```mermaid
flowchart TD
    P["Product promise: one success or all successes?"] --> K{"Retries with verification?"}
    K -->|"Yes"| PA["pass@k with pass@1 shown"]
    K -->|"No: unattended reliability"| PK["pass^k with pass@1 shown"]
    PA --> CI["Wilson 95% CI on task-level outcomes"]
    PK --> CI
    CI --> CMP{"Comparing two versions?"}
    CMP -->|"Yes"| T["Same tasks: McNemar or paired bootstrap"]
    CMP -->|"No"| SLO["Report quality alongside cost, latency, and SLOs"]
    T --> SLO
```

*Figure 1: Reporting decision tree from product promise to metric, uncertainty interval, paired test, and cost/latency reporting [1][3].*

## 7. Runnable implementation: pass metrics, intervals, and paired tests

A single standard-library module implements the five estimators used across this chapter: unbiased `pass@k`, unbiased `pass^k`, Wilson score interval, McNemar's exact and continuity-corrected tests, and a joint bootstrap Rogan-Gladen correction.

```mermaid
flowchart LR
    TR["Per-task trial outcomes: n, c"] --> PM["Unbiased pass@k and pass^k"]
    TR --> W["Task-level pass rate and Wilson CI"]
    AR["Paired task table A vs B"] --> M["Discordant counts b, c"]
    M --> MN["McNemar chi-square and exact binomial p"]
    JL["Human-labeled judge confusion counts"] --> RG["Rogan-Gladen point estimate"]
    UL["Unlabeled judge verdicts p_obs"] --> RG
    RG --> BS["Joint bootstrap 2.5th-97.5th percentile CI"]
    PM --> REP["Report with n, k, CI, effect size, cost"]
    W --> REP
    MN --> REP
    BS --> REP
```

*Figure 2: The statistical reporting pipeline from raw trial outcomes to pass metrics, confidence intervals, paired significance tests, and bias-corrected judge prevalence [1][2][3][4][5].*

```python
import random
from math import comb, sqrt

def pass_at_k(n: int, c: int, k: int) -> float:
    if k > n:
        return 0.0
    return 1.0 - comb(n - c, k) / comb(n, k) if n - c >= k else 1.0

def pass_pow_k(n: int, c: int, k: int) -> float:
    return comb(c, k) / comb(n, k) if c >= k else 0.0

def wilson_ci(k: int, n: int, z: float = 1.96) -> tuple[float, float]:
    p = k / n
    denom = 1 + z**2 / n
    centre = (p + z**2 / (2 * n)) / denom
    half = z * sqrt(p * (1 - p) / n + z**2 / (4 * n**2)) / denom
    return max(0.0, centre - half), min(1.0, centre + half)

def mcnemar(b: int, c: int) -> dict:
    # b = A passes, B fails; c = A fails, B passes
    n = b + c
    stat = (abs(b - c) - 1) ** 2 / n if n else 0.0
    # exact two-sided binomial p-value under p=0.5
    k = min(b, c)
    p_exact = min(1.0, 2 * sum(comb(n, i) for i in range(k + 1)) / 2**n) if n else 1.0
    return {"chi2_cc": round(stat, 3), "p_exact": round(p_exact, 4)}

def rogan_gladen(p_obs: float, tpr: float, tnr: float) -> float:
    j = tpr + tnr - 1
    if j < 0.05:
        raise ValueError("Youden J below 0.05: judge near chance")
    return min(1.0, max(0.0, (p_obs - (1 - tnr)) / j))

def bootstrap_rg(tp: int, fn: int, tn: int, fp: int,
                 unlabeled_pass: int, unlabeled_n: int,
                 draws: int = 2000, seed: int = 7) -> tuple[float, float]:
    rng = random.Random(seed)
    pos_total, neg_total = tp + fn, tn + fp
    out = []
    for _ in range(draws):
        tpr_b = sum(rng.random() < (tp / pos_total) for _ in range(pos_total)) / pos_total
        tnr_b = sum(rng.random() < (tn / neg_total) for _ in range(neg_total)) / neg_total
        p_obs_b = sum(rng.random() < (unlabeled_pass / unlabeled_n)
                      for _ in range(unlabeled_n)) / unlabeled_n
        try:
            out.append(rogan_gladen(p_obs_b, tpr_b, tnr_b))
        except ValueError:
            continue
    out.sort()
    return out[int(0.025 * len(out))], out[int(0.975 * len(out))]

print("pass@2=%.4f pass^2=%.4f" % (pass_at_k(10, 6, 2), pass_pow_k(10, 6, 2)))
print("wilson(42/50)=%s" % (tuple(round(x, 3) for x in wilson_ci(42, 50)),))
print("mcnemar(b=12,c=2)=%s" % mcnemar(12, 2,))
print("rg_point=%.3f" % rogan_gladen(0.27, 0.90, 0.80))
print("rg_bootstrap_ci=%s" % (tuple(round(x, 3) for x in bootstrap_rg(
    45, 5, 40, 10, unlabeled_pass=270, unlabeled_n=1000
)),))
# pass@2=0.8667 pass^2=0.3333; wilson(42/50)=(0.715, 0.917)
# mcnemar(b=12,c=2)={'chi2_cc': 5.786, 'p_exact': 0.0129}
# rg_point=0.100; rg_bootstrap_ci ~ (0.00, 0.22) with clipping
```

The outputs match the worked examples: unbiased `pass@2` = 0.8667 and `pass^2` = 0.3333 for ten trials with six successes, Wilson 95% interval [0.715, 0.917] for 42 of 50 tasks, McNemar continuity-corrected chi-square 5.786 with exact p = 0.0129 for 12 versus 2 discordant tasks, and a Rogan-Gladen point estimate of 0.100 from observed 0.27 with TPR 0.90 and TNR 0.80. The bootstrap draws TPR, TNR, and the unlabeled observed rate jointly from their source data so the interval reflects uncertainty in every input, not only in the unlabeled sample [1][2][3][4][5].

## Key takeaways

- Non-determinism comes from sampling, numerical and hardware variance, expert routing, external tool jitter, and branching multi-turn trajectories; a single trial hides all of it.
- `pass@k` estimates the chance of at least one success in $k$ attempts and rises with $k$; `pass^k` estimates the chance all $k$ attempts succeed and falls with $k$.
- Use the unbiased combinatorial estimators $1 - \binom{n-c}{k}/\binom{n}{k}$ and $\binom{c}{k}/\binom{n}{k}$, not the biased naive plug-ins [2].
- Optimize `pass@k` for coding assistants and human-in-the-loop exploration; optimize `pass^k` for unattended support, finance, and operations automation; always report `pass@1` [3].
- Report Wilson score confidence intervals for pass rates, especially near 0% or 100%, using task-level units rather than pooled correlated trials [4].
- Plan sample sizes with power analysis: detecting a +5 point lift takes roughly ten times as many tasks as a +15 point lift from a 70% baseline.
- Compare versions on identical tasks using McNemar's test for binary outcomes or a paired bootstrap for multi-trial scores; pairing sharply increases power [5].
- Track turns, tool calls, tokens, TTFT, latency, and cost per resolved task alongside quality, and add Success@k, Precision@k, Recall@k, and AvgSimilarity when an agent returns multiple candidates.

## Chapter exam

**Pass bar:** Answer at least 5 of the 7 questions correctly using only this chapter's concepts and formulas, with notes and AI closed; a full pass links back to [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]] Day 6.

### Question 1

An agent succeeds on 80% of trials for a task. Compute `pass@3` and `pass^3`, and say which metric better matches a product that retries with a test-backed selector versus one that runs unattended overnight.

> [!success]- Show solution
> **Answer:** `pass@3` $= 1 - (1 - 0.80)^3 = 1 - 0.008 = 0.992$, or 99.2%. `pass^3` $= 0.80^3 = 0.512$, or 51.2%. The retrying product with a test-backed selector cares about `pass@3` because it only needs one passing attempt among three, while the unattended overnight workflow cares about `pass^3` because every run must succeed without a human catching failures.
> **Why:** The two metrics answer different product questions and diverge quickly. Reporting only one can hide either inconsistency or the value of retries.

### Question 2

You run $n = 10$ trials for a task and observe $c = 6$ successes. Compute the unbiased `pass@2` and `pass^2` estimates, then compare each with the naive plug-in based on $p = 0.6$.

> [!success]- Show solution
> **Answer:** Unbiased `pass@2` $= 1 - \binom{4}{2}/\binom{10}{2} = 1 - 6/45 = 39/45 \approx 0.8667$, while the naive plug-in $1 - 0.4^2 = 0.84$. Unbiased `pass^2` $= \binom{6}{2}/\binom{10}{2} = 15/45 = 0.3333$, while the naive plug-in is $0.6^2 = 0.36$. The naive `pass@2` is biased low and the naive `pass^2` is biased high relative to the unbiased estimators.
> **Why:** Treating the empirical success rate as the true probability ignores finite-sample uncertainty. The combinatorial estimators average over subsets of $k$ trials without replacement and are unbiased for the i.i.d. model.

### Question 3

On a task suite, 36 of 40 tasks pass. Compute $\hat{p}$ and the 95% Wilson interval ($z = 1.96$), and explain why the naive Wald interval is misleading here.

> [!success]- Show solution
> **Answer:** $\hat{p} = 36/40 = 0.90$. Using the Wilson formula with $n = 40$ and $z = 1.96$ gives a 95% interval of approximately $[0.769, 0.960]$, or 76.9% to 96.0%. The Wald interval is $0.90 \pm 1.96\sqrt{0.90 \times 0.10 / 40} \approx [0.807, 0.993]$; it is narrower, shifted upward, and its variance estimate shrinks artificially as the rate approaches 100%.
> **Why:** The Wald approximation ignores the asymmetry and boundary constraints near probability extremes. Wilson stays inside $[0, 1]$ and gives better coverage at small sample sizes and high pass rates [4].

### Question 4

You want to detect a +15 percentage point lift over a 70% baseline. Roughly how many tasks per arm do you need with an unpaired test at 80% power and two-sided $\alpha = 0.05$? How does that change for a +5 point lift, and why?

> [!success]- Show solution
> **Answer:** Using $n \approx (1.96 + 0.84)^2 [p_1(1-p_1) + p_2(1-p_2)] / (p_2 - p_1)^2$: for 70% to 85%, about 118 tasks per arm (roughly 120); for 70% to 75%, about 1,248 tasks per arm (roughly 1,250). The +5 point lift needs more than ten times as many tasks because the required sample size scales inversely with the squared effect size; reducing the lift to a third cuts the squared lift in the denominator to about a ninth, and the slightly larger variance term brings the total to a bit over ten times.
> **Why:** Small improvements are hard to distinguish from sampling noise. Paired evaluation on identical tasks reduces the requirement by removing shared task-difficulty variance.

### Question 5

Two versions are evaluated on 60 identical tasks. Version A passes 15 tasks that B fails, and B passes 4 tasks that A fails. Run McNemar's test and report what it shows.

> [!success]- Show solution
> **Answer:** The discordant pairs are $b = 15$ and $c = 4$, totaling 19. The continuity-corrected statistic is $(|15 - 4| - 1)^2 / 19 = 100/19 \approx 5.26$ on 1 df, with $p \approx 0.022$; the exact two-sided binomial p-value is about 0.019. At $\alpha = 0.05$, reject equal performance in favor of A. The concordant tasks are ignored because they provide no evidence about which version is better.
> **Why:** McNemar's test conditions on the discordant pairs, where the two versions disagree [5]. Its exact form is safer for small counts, and reporting the paired difference and its interval matters alongside the p-value.

### Question 6

Two versions have equal score variance across tasks, and their per-task scores correlate at $\rho = 0.8$ because both face the same task difficulty. By what factor does pairing reduce the standard error of the difference, and roughly how many tasks does it save?

> [!success]- Show solution
> **Answer:** With equal variances, the paired variance is $2s^2(1 - \rho)$ compared with $2s^2$ unpaired, so the paired standard error is $\sqrt{1 - 0.8} = \sqrt{0.2} \approx 0.447$, or about 44.7% of the unpaired standard error. Variance is about 0.2 of the unpaired variance, so the paired design needs roughly one fifth as many tasks for the same precision.
> **Why:** Shared task difficulty produces large between-task variance that cancels in paired differences. Evaluating both versions on identical tasks is both more powerful and less vulnerable to task-mix confounding.

### Question 7

Agent A resolves 90 of 120 tasks with total spend of $54. Agent B resolves 60 of 120 tasks with total spend of $30. Compute each agent's cost per resolved task, and explain when B might still be the better operational choice.

> [!success]- Show solution
> **Answer:** Agent A costs \$54 / 90 = \$0.60 per resolved task. Agent B costs \$30 / 60 = \$0.50 per resolved task. B is cheaper per success and may be the better choice if capacity or fixed budget is tight, if resolved-task value is below the incremental cost of A's extra 30 resolutions, or if B also satisfies latency and reliability SLOs (for example, a higher `pass^3`). A may win when each resolved task carries enough value to justify the higher unit cost.
> **Why:** Cost per resolved task divides total spend, including failed attempts and retries, by successful outcomes. It exposes the efficiency-quality trade-off that a raw total spend or raw pass rate alone hides; the Pareto frontier and SLOs decide the final operating point.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models*. O'Reilly Media. ISBN 979-8-341-66072-4. — Chapter 5 covers multi-trial evaluation, pass metrics, confidence intervals, paired comparisons, and cost-aware reporting.

[2] Mark Chen, Jerry Tworek, Heewoo Jun, et al. (2021). *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — defines the unbiased `pass@k` estimator for functional correctness over $n$ samples per problem.

[3] Shunyu Yao, Noah Shinn, Pedram Razavi, et al. (2024). *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — introduces `pass^k` for measuring consistency of tool-agent-user interactions across repeated trials.

[4] Edwin B. Wilson (1927). *Probable Inference, the Law of Succession, and Statistical Inference.* Journal of the American Statistical Association, 22(158), 209–212. DOI: 10.1080/01621459.1927.10502953 — introduces the score-based confidence interval for a binomial proportion.

[5] Quinn McNemar (1947). *Note on the Sampling Error of the Difference Between Correlated Proportions or Percentages.* Psychometrika, 12(2), 153–157. DOI: 10.1007/BF02295996 — defines the paired test for correlated proportions using discordant pairs.

**Next chapter:** [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]] applies these graders and metrics to software-engineering and tool-calling agents.