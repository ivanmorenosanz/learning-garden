---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 5"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Chen et al., Evaluating Large Language Models Trained on Code (2021)"
  - "Yao et al., τ-bench (2024)"
  - "Wilson, Probable Inference, the Law of Succession, and Statistical Inference (1927)"
  - "McNemar, Note on the Sampling Error of the Difference Between Correlated Proportions (1947)"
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
updated: 2026-12-22
---

# 3. Non-determinism, pass metrics, and statistics

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 2 — Grading systems and statistical rigor|Theme 2 — Grading systems and statistical rigor]] · Prev: [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|02 — LLM as judge and human calibration]] · Next: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]]

**In one sentence:** Because agents are stochastic, a single pass rate is not a measurement of reliability; you need multi-trial metrics, confidence intervals, paired comparisons, and cost-aware reporting to separate real improvement from noise.

**If you remember only one thing:** Choose `pass@k` when one success in k tries is enough and `pass^k` when every attempt must succeed, then report uncertainty and compare versions on the same tasks.

## Objective

By the end of this chapter you will be able to:

- Explain the sources of agent non-determinism and estimate per-task success probabilities.
- Compute unbiased `pass@k` and `pass^k` and choose the right one for a product promise.
- Report Wilson confidence intervals, plan sample sizes, and compare versions with McNemar or paired bootstrap.
- Track cost and latency alongside quality and compute group-wise metrics.

## Guided walkthrough

Repeated trials of the same task do not produce identical trajectories. Five sources explain the spread: sampling and decoding randomness, floating-point and hardware variance, mixture-of-experts routing, external API and tool jitter, and multi-turn trajectory branching. Non-determinism compounds: if each of 10 independent steps succeeds with probability 0.9, all 10 succeed only about 35% of the time. A single run (`k=1`) hides the difference between a reliable and a lucky agent. The canonical derivation and Python module live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]].

### pass@k versus pass^k

Both metrics assume independent, isolated trials — reset the environment between trials.

- **`pass@k`** is the probability that at least one of k attempts succeeds. With per-trial success probability p it is $1 - (1-p)^k$. The unbiased estimator from n trials with c successes is $1 - \binom{n-c}{k} / \binom{n}{k}$ (1 when n − c < k). The naive plug-in is biased downward.
- **`pass^k`** is the probability that all k trials succeed. With per-trial success p it is $p^k$. The unbiased estimator is $\binom{c}{k} / \binom{n}{k}$ (0 when c < k). The naive plug-in is biased upward.

| k | `pass@k` for p = 0.75 | `pass^k` for p = 0.75 | What the gap means |
| --- | --- | --- | --- |
| 1 | 75.00% | 75.00% | Identical with one trial |
| 2 | 93.75% | 56.25% | One retry lifts `pass@2`; consistency already drops below 60% |
| 3 | 98.44% | 42.19% | Three straight successes happen fewer than half the time |
| 5 | 99.90% | 23.73% | `pass@5` nearly certain; `pass^5` below one in four |
| 10 | ~100% | 5.63% | Divergence complete |

Optimize `pass@k` for coding assistants with test-backed retries, human-in-the-loop exploration, brainstorming, and best-of-n with a verifier. Optimize `pass^k` for unattended support, finance or operations automation, scheduled workflows, and high-trust repeatable tasks. Always report `pass@1` so readers know the per-trial rate.

> [!question]- Think first: An agent succeeds on 75% of trials for a task. What is the probability it succeeds on three consecutive trials, and what is the probability it succeeds at least once in three attempts? Which metric fits an unattended refund bot versus a coding assistant that can try three patches and keep a passing one?
> **Solution:** `pass^3` is $0.75^3 = 0.421875$, or about 42.2%; `pass@3` is $1 - 0.25^3 = 0.984375$, or about 98.4%. The unattended refund bot cares about `pass^3`, because every customer interaction must succeed without review. The coding assistant with test-backed retries cares about `pass@3` (plus `pass@1` for first-try quality), because it only needs one working patch among its attempts.

### Confidence intervals and sample size

The naive Wald interval $\hat{p} \pm z\sqrt{\hat{p}(1-\hat{p})/n}$ collapses near 0% and 100% (20 of 20 passes gives [1.000, 1.000], claiming zero uncertainty). The **Wilson score interval** stays inside [0, 1], is asymmetric near the boundaries, and has better small-sample coverage:

$$
\frac{\hat{p} + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}.
$$

For 42 of 50 tasks, $\hat{p} = 0.84$ and Wilson 95% is **[0.715, 0.917]**; Wald gives the narrower, shifted [0.738, 0.942]. For planning unpaired comparisons, $n \approx (z_{\alpha/2} + z_\beta)^2 [p_1(1-p_1) + p_2(1-p_2)] / (p_2-p_1)^2$: detecting +15 points over a 70% baseline takes about **120 tasks per arm**, while +5 points takes about **1,250** per arm. Use one task-level outcome per task, not pooled correlated trials, when computing a Wilson interval.

> [!question]- Think first: A smoke test passes 20 of 20 tasks. What is the 95% Wilson interval, and what does the naive normal approximation report? If you need to detect a +15 point lift over a 70% baseline, roughly how many tasks per arm should you plan for?
> **Solution:** The Wilson 95% interval is about [0.839, 1.000], which honestly reflects that 20 tasks leave plenty of uncertainty; the Wald interval is [1.000, 1.000] and falsely claims certainty. To detect a +15 point unpaired lift over a 70% baseline at 80% power and two-sided α = 0.05, plan for roughly 120 tasks per arm, and use paired comparisons on the same tasks to reduce that requirement further.

### Comparing versions rigorously

Run both versions on the same tasks, same trial budget, fresh environment per trial, and analyze paired differences. Two tests cover the shapes:

- **McNemar's test** for paired binary outcomes uses only discordant tasks b (A passes, B fails) and c (A fails, B passes). Continuity-corrected $\chi^2 = (|b-c| - 1)^2 / (b+c)$ on 1 df; use the exact two-sided binomial p-value for small counts. With b = 12, c = 2, χ² ≈ 5.79, p ≈ 0.016 (exact p ≈ 0.013).
- **Paired bootstrap** for multi-trial or continuous per-task scores: pair by task index, resample task indices, compute the mean difference on each resample, take the 2.5th–97.5th percentiles, and estimate a two-sided p-value from the bootstrap distribution. For 50 identical tasks (A passes 32, B passes 22, 12 A-only, 2 B-only), the paired difference is 0.20 with 95% CI [0.06, 0.34] and p ≈ 0.005.

Pairing removes shared task-difficulty variance. With equal variances and correlation ρ = 0.8, the paired standard error is √(1 − 0.8) ≈ 0.447 of the unpaired SE, so paired evaluation needs about one fifth as many tasks for the same precision. Always report effect size and interval alongside the p-value.

> [!question]- Think first: You evaluate two agents on 50 identical tasks. Version A passes 32 and version B passes 22, with 12 tasks passing only on A and 2 passing only on B. Which test uses only the discordant pairs, and what does it show?
> **Solution:** McNemar's test uses only the 14 discordant tasks: b = 12, c = 2. The continuity-corrected statistic is $(12 - 2 - 1)^2 / 14 \approx 5.79$ on 1 df, with p ≈ 0.016; the exact two-sided binomial p-value is about 0.013. At α = 0.05, reject equal performance and report the paired 20-point difference with its bootstrap interval, plus cost and latency trade-offs.

### Cost, latency, and group-wise metrics

Track efficiency alongside quality: turns per task, tool calls, tokens, time to first token, output tokens per second, p50/p95/p99 latency, tool/API error rate, and **cost per resolved task** = total spend across all trials ÷ number of successful tasks (include failed attempts and retries in the numerator). Plot quality against cost or latency and choose operating points from the Pareto frontier under explicit SLO ceilings. For example, Agent A resolving 80/100 tasks for $40 costs $0.50 per resolved task; Agent B resolving 50/100 for $20 costs $0.40 per resolved task — B is cheaper per success, but A resolves 30 more tasks.

When an agent returns k candidate outputs or ranked results, add group-wise metrics: **Success@k** (same idea as `pass@k`), **Precision@k** = relevant in top k ÷ k, **Recall@k** = relevant in top k ÷ total relevant, and **AvgSimilarity** = mean pairwise cosine similarity of output embeddings (lower means more diverse; choose the pair set that matters, such as today versus last week).

## Worked scenario: pass metrics and paired comparison

On a suite where a task has n = 10 trials and c = 6 successes, unbiased `pass@2` = 1 − C(4,2)/C(10,2) = 0.8667 (naive plug-in 0.84), while unbiased `pass^2` = C(6,2)/C(10,2) = 0.3333 (naive plug-in 0.36). Report the per-task estimate averaged across tasks, a Wilson interval on task-level outcomes, and paired testing when comparing versions. The decision tree flows from product promise → metric (`pass@k` vs `pass^k`) → Wilson CI → paired test if comparing → cost/latency SLOs.

## Key takeaways

- Non-determinism comes from sampling, numerical and hardware variance, expert routing, external tool jitter, and branching multi-turn trajectories; a single trial hides all of it.
- `pass@k` estimates the chance of at least one success in k attempts and rises with k; `pass^k` estimates the chance all k attempts succeed and falls with k.
- Use the unbiased combinatorial estimators, not the biased naive plug-ins.
- Optimize `pass@k` for coding assistants and human-in-the-loop exploration; optimize `pass^k` for unattended support, finance, and operations automation.
- Report Wilson score confidence intervals for pass rates, especially near 0% or 100%; use task-level units, not pooled correlated trials.
- Plan sample sizes with power analysis: detecting a +5 point lift takes roughly ten times as many tasks as a +15 point lift from a 70% baseline.
- Compare versions on identical tasks using McNemar's test for binary outcomes or a paired bootstrap for multi-trial scores; pairing sharply increases power.
- Track turns, tool calls, tokens, TTFT, latency, and cost per resolved task alongside quality, and choose operating points from the Pareto frontier under explicit SLOs.
- When an agent returns k candidate outputs, add group-wise metrics: Success@k, Precision@k, Recall@k, semantic similarity, and AvgSimilarity for diversity.

## Chapter exam

**Pass bar:** Answer at least 5 of the 7 questions correctly. If you miss three or more, review the matching section above and revisit [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]].

**Question 1.** An agent succeeds on 80% of trials for a task. Compute `pass@3` and `pass^3`, and say which metric better matches a product that retries with a test-backed selector versus one that runs unattended overnight.

> [!success]- Show solution
> **Answer:** `pass@3` $= 1 - (1 - 0.80)^3 = 1 - 0.008 = 0.992$, or 99.2%. `pass^3` $= 0.80^3 = 0.512$, or 51.2%. The retrying product with a test-backed selector cares about `pass@3` because it only needs one passing attempt among three, while the unattended overnight workflow cares about `pass^3` because every run must succeed without a human catching failures.
> **Why:** The two metrics answer different product questions and diverge quickly. Reporting only one can hide either inconsistency or the value of retries.

**Question 2.** You run n = 10 trials for a task and observe c = 6 successes. Compute the unbiased `pass@2` and `pass^2` estimates, then compare each with the naive plug-in based on p = 0.6.

> [!success]- Show solution
> **Answer:** Unbiased `pass@2` $= 1 - \binom{4}{2}/\binom{10}{2} = 1 - 6/45 = 39/45 \approx 0.8667$, while the naive plug-in $1 - 0.4^2 = 0.84$. Unbiased `pass^2` $= \binom{6}{2}/\binom{10}{2} = 15/45 = 0.3333$, while the naive plug-in is $0.6^2 = 0.36$. The naive `pass@2` is biased low and the naive `pass^2` is biased high relative to the unbiased estimators.
> **Why:** Treating the empirical success rate as the true probability ignores finite-sample uncertainty. The combinatorial estimators average over subsets of k trials without replacement and are unbiased for the i.i.d. model.

**Question 3.** On a task suite, 36 of 40 tasks pass. Compute `p_hat` and the 95% Wilson interval (z = 1.96), and explain why the naive Wald interval is misleading here.

> [!success]- Show solution
> **Answer:** $\hat{p} = 36/40 = 0.90$. Using the Wilson formula with $n = 40$ and $z = 1.96$ gives a 95% interval of approximately $[0.769, 0.960]$, or 76.9% to 96.0%. The Wald interval is $0.90 \pm 1.96\sqrt{0.90 \times 0.10 / 40} \approx [0.807, 0.993]$; it is narrower, shifted upward, and its variance estimate shrinks artificially as the rate approaches 100%.
> **Why:** The Wald approximation ignores the asymmetry and boundary constraints near probability extremes. Wilson stays inside $[0, 1]$ and gives better coverage at small sample sizes and high pass rates.

**Question 4.** You want to detect a +15 percentage point lift over a 70% baseline. Roughly how many tasks per arm do you need with an unpaired test at 80% power and two-sided $\alpha = 0.05$? How does that change for a +5 point lift, and why?

> [!success]- Show solution
> **Answer:** Using $n \approx (1.96 + 0.84)^2 [p_1(1-p_1) + p_2(1-p_2)] / (p_2 - p_1)^2$: for 70% to 85%, about 118 tasks per arm (roughly 120); for 70% to 75%, about 1,248 tasks per arm (roughly 1,250). The +5 point lift needs more than ten times as many tasks because the required sample size scales inversely with the squared effect size; reducing the lift to a third cuts the squared lift in the denominator to about a ninth, and the slightly larger variance term brings the total to a bit over ten times.
> **Why:** Small improvements are hard to distinguish from sampling noise. Paired evaluation on identical tasks reduces the requirement by removing shared task-difficulty variance.

**Question 5.** Two versions are evaluated on 60 identical tasks. Version A passes 15 tasks that B fails, and B passes 4 tasks that A fails. Run McNemar's test and report what it shows.

> [!success]- Show solution
> **Answer:** The discordant pairs are `b = 15` and `c = 4`, totaling 19. The continuity-corrected statistic is $(|15 - 4| - 1)^2 / 19 = 100/19 \approx 5.26$ on 1 df, with $p \approx 0.022$; the exact two-sided binomial p-value is about 0.019. At $\alpha = 0.05$, reject equal performance in favor of A. The concordant tasks are ignored because they provide no evidence about which version is better.
> **Why:** McNemar's test conditions on the discordant pairs, where the two versions disagree. Its exact form is safer for small counts, and reporting the paired difference and its interval matters alongside the p-value.

**Question 6.** Two versions have equal score variance across tasks, and their per-task scores correlate at $\rho = 0.8$ because both face the same task difficulty. By what factor does pairing reduce the standard error of the difference, and roughly how many tasks does it save?

> [!success]- Show solution
> **Answer:** With equal variances, the paired variance is $2s^2(1 - \rho)$ compared with $2s^2$ unpaired, so the paired standard error is $\sqrt{1 - 0.8} = \sqrt{0.2} \approx 0.447$, or about 44.7% of the unpaired standard error. Variance is about 0.2 of the unpaired variance, so the paired design needs roughly one fifth as many tasks for the same precision.
> **Why:** Shared task difficulty produces large between-task variance that cancels in paired differences. Evaluating both versions on identical tasks is both more powerful and less vulnerable to task-mix confounding.

**Question 7.** Agent A resolves 90 of 120 tasks with total spend of $54. Agent B resolves 60 of 120 tasks with total spend of $30. Compute each agent's cost per resolved task, and explain when B might still be the better operational choice.

> [!success]- Show solution
> **Answer:** Agent A costs $54 / 90 = $0.60 per resolved task. Agent B costs $30 / 60 = $0.50 per resolved task. B is cheaper per success and may be the better choice if capacity or fixed budget is tight, if resolved-task value is below the incremental cost of A's extra 30 resolutions, or if B also satisfies latency and reliability SLOs (for example, a higher `pass^3`). A may win when each resolved task carries enough value to justify the higher unit cost.
> **Why:** Cost per resolved task divides total spend, including failed attempts and retries, by successful outcomes. It exposes the efficiency-quality trade-off that a raw total spend or raw pass rate alone hides; the Pareto frontier and SLOs decide the final operating point.

## Further investigation

- Canonical formulas and full Python module: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]
- Next chapter: [[AI/01_Courses/Agent_Evaluation/03_Archetypes_And_Benchmarks/01_Coding_And_Tool_Use_Agents|01 — Coding and tool-use agents]]
- Practice: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Lab 4 — pass@k / pass^k with paired bootstrap]]
- Complexity connection: [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]
