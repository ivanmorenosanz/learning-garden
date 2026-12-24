---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar and Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 5"
  - "Chen et al. (2021) — Evaluating Large Language Models Trained on Code, arXiv:2107.03374"
  - "Yao et al. (2024) — τ-bench, arXiv:2406.12045"
  - "Wilson (1927) — Probable Inference, the Law of Succession, and Statistical Inference"
  - "McNemar (1947) — Note on the sampling error of the difference between correlated proportions or percentages"
  - "Rogan and Gladen (1978) — Estimating Prevalence from the Results of a Screening Test"
related:
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and Outcome Graders]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM as a Judge and Human Calibration]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization Cascades and Routing]]"
tags:
  - ai
  - ai-engineering
  - evaluation
  - statistics
  - pass-at-k
  - confidence-intervals
created: 2026-12-22
updated: 2026-12-24
---

# Pass@k and Evaluation Statistics

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#04 — Evaluation, observability, and alignment|Evaluation, observability, and alignment]]

> [!abstract] Abstract
> Because agent executions are stochastic, a single pass rate is a sample of size one and cannot separate reliable capability from luck [1]. Multi-trial evaluation instead estimates each task's success probability with the unbiased `pass@k` and `pass^k` estimators from Chen et al. and Yao et al., then quantifies uncertainty with Wilson score intervals, paired McNemar tests or bootstrap comparisons, and cost-per-resolved-task metrics [1][2][3]. This concept derives those estimators, works the sample-size and clustering traps, and shows how the same paired statistics support bias-corrected judge measurements via Rogan–Gladen [1][4][5][6].

**In one sentence:** Because agents are stochastic, a single pass rate is not a measurement of reliability; you need multi-trial metrics, confidence intervals, paired comparisons, and cost-aware reporting to separate real improvement from noise.

**If you remember only one thing:** Choose `pass@k` when one success in k tries is enough and `pass^k` when every attempt must succeed, then report uncertainty with task-level units and compare versions on the same tasks.

> [!info] New to evaluation statistics?
> A batter taking many swings teaches a scout more than one swing. A single plate appearance might be a home run or a strikeout by luck; repeated trials reveal whether the batter truly hits 75% of the time and whether the team needs at least one hit or ten hits in a row.

```mermaid
flowchart TD
    P["Define the product promise"] --> Q{"Is one success in k attempts enough?"}
    Q -->|"Yes: retry with verifier or human review"| A["Optimize pass@k + report pass@1"]
    Q -->|"No: unattended repeatable flow"| B["Optimize pass^k"]
    A --> CI["Report Wilson 95% CI on task-level units"]
    B --> CI
    CI --> CMP{"Comparing two versions?"}
    CMP -->|"No"| COST["Track cost per resolved task + latency SLOs"]
    CMP -->|"Yes"| PAIR["Paired evaluation: McNemar or paired bootstrap"]
    PAIR --> SHIP["Ship only significant gains within SLOs"]
    COST --> SHIP
```
*Figure 1: Choosing reliability metrics from the product promise. `pass@k` measures capability with retries; `pass^k` measures consistency; both require task-level uncertainty intervals and paired comparisons [1][2][3].*

## 1. Intuition and mental model

Think of a batter taking many swings in batting practice. A scout who watches one swing sees either a home run or a strikeout and learns little. Watching ten swings reveals the difference between a batter who succeeds 75% of the time and one who succeeds once and then goes cold — especially if the scout's question is "do you need at least one hit, or ten hits in a row?"

Every task attempt is a trial, and repeated trials of the same task do not produce identical trajectories. A single run with `k = 1` gives you a sample of size one from each task's success distribution, which hides the difference between an agent that is reliable and one that is lucky. Multi-trial evaluation estimates each task's success probability and exposes the reliability gap that single-trial averages hide. If humans or LLM judges grade the transcript, their own noise adds another layer of variance on top of agent stochasticity.

## 2. Internal mechanics (deep dive)

### Why a single trial hides reliability

Five common sources of non-determinism explain the spread across runs:

- **Sampling and decoding randomness:** temperature, top-p, and seed settings change which tokens are sampled, so the same prompt can produce different tool calls, reasoning, and answers.
- **Floating-point and hardware variance:** GPU kernels, batching, attention implementations, and parallel reductions introduce tiny numerical differences that can flip a close token choice.
- **Mixture-of-experts routing:** token routing and expert load balancing can vary between runs, shifting behavior subtly even when prompt and sampling settings are fixed.
- **External API and tool jitter:** search results, network latency, rate limits, third-party data, and timeouts change the environment the agent sees, which changes the trajectory.
- **Multi-turn trajectory branching:** an early different tool result or phrasing sends the agent down a different branch, and later turns amplify the divergence.

Non-determinism compounds over tasks and turns. If each of 10 independent steps succeeds with probability 0.9, the chance that all 10 succeed is $0.9^{10} \approx 35\%$, not 90%. A one-trial eval can easily show a pass on a task that succeeds 40% of the time or a fail on a task that succeeds 80% of the time.

### pass@k versus pass^k

Two metrics capture different product promises. Both assume trials are independent and isolated; reset the environment between trials so success probabilities stay comparable.

`pass@k` is the probability that at least one of k attempts succeeds. With a constant per-trial success probability $p$, this is $1 - (1-p)^k$. When you run $n$ trials for a task and observe $c$ successes, the unbiased estimator from Chen et al. (2021) is

$$
\widehat{\text{pass@}k} = 1 - \frac{\binom{n-c}{k}}{\binom{n}{k}},
$$

with the value defined as 1 when $n - c < k$, because fewer than $k$ failures guarantee that at least one of any $k$ trials succeeds. The naive plug-in $1 - (1 - c/n)^k$ is biased downward because it treats the estimated success rate as exact.

`pass^k` is the probability that all $k$ trials succeed. With a constant per-trial success probability $p$, this is $p^k$. The unbiased estimator from $n$ trials with $c$ successes is the hypergeometric probability that a randomly chosen subset of $k$ trials contains only successes:

$$
\widehat{\text{pass}^k} = \frac{\binom{c}{k}}{\binom{n}{k}},
$$

with the value defined as 0 when $c < k$. The naive plug-in $(c/n)^k$ is biased upward. In both formulas $n \ge k$, and in practice you compute the per-task estimate and average it across tasks rather than pooling all trials.

The following table works the intuition for a task with $p = 0.75$ per trial. The two metrics are identical at $k = 1$ and tell opposite stories by $k = 10$.

| k | `pass@k` = $1 - 0.25^k$ | `pass^k` = $0.75^k$ | What the gap means |
| --- | --- | --- | --- |
| 1 | 75.00% | 75.00% | Identical with one trial |
| 2 | 93.75% | 56.25% | One retry lifts `pass@2`; consistency already drops below 60% |
| 3 | 98.44% | 42.19% (≈ 42%) | Three straight successes happen fewer than half the time |
| 5 | 99.90% | 23.73% | `pass@5` is nearly certain; `pass^5` is below one in four |
| 10 | 100.00% (99.9999%) | 5.63% | Divergence is complete: ~100% versus ~5.6% |

*Table 1: pass@k versus pass^k.*

Anthropic's example makes the same point: at $p = 0.75$ and $k = 3$, the probability of three consecutive successes is $(0.75)^3 \approx 42\%$. By $k = 10$, `pass@10` approaches 100% while `pass^10` collapses to about 5.6%.

| Metric | Question it answers | Behavior as k grows | Product settings that fit |
| --- | --- | --- | --- |
| `pass@k` | Can the agent produce at least one success across k attempts? | Rises toward 100% | Coding assistants that generate and test multiple candidates, human-in-the-loop exploration, brainstorming, and best-of-n with a verifier or human reviewer |
| `pass^k` | Will the agent succeed on every one of k attempts without a human catching failures? | Falls toward 0% | Unattended customer support, financial or operations automation, scheduled workflows, and safety-critical or high-trust repeatable tasks |

*Table 2: pass@k versus pass^k.*

Do not let metric choice flatter the agent. Reporting only `pass@k` for an unattended agent hides its inconsistency; reporting only `pass^k` for an assistant with test-backed retries hides its capability. When the product has both exploration and reliability requirements, report both, and always include `pass@1` so readers know the per-trial success rate.

> [!question]- Think first: An agent succeeds on 75% of trials for a task. What is the probability it succeeds on three consecutive trials, and what is the probability it succeeds at least once in three attempts? Which metric fits an unattended refund bot versus a coding assistant that can try three patches and keep a passing one?
> **Solution:** `pass^3` is $0.75^3 = 0.421875$, or about 42.2%; `pass@3` is $1 - 0.25^3 = 0.984375$, or about 98.4%. The unattended refund bot cares about `pass^3`, because every customer interaction must succeed without review. The coding assistant with test-backed retries cares about `pass@3` (plus `pass@1` for first-try quality), because it only needs one working patch among its attempts.

### Confidence intervals for pass rates

A point estimate such as 84% on 50 tasks is a sample from a larger population of similar tasks and trials. A confidence interval makes the uncertainty explicit: if you repeated the eval on fresh samples from the same distribution, about 95% of the computed intervals would cover the true rate.

The naive normal approximation, or Wald interval, is $\hat{p} \pm z\sqrt{\hat{p}(1-\hat{p})/n}$. It breaks down near 0% and 100% because the estimated variance collapses as $\hat{p}$ approaches a boundary. If 20 of 20 tasks pass, the Wald interval is exactly $[1.000, 1.000]$: it claims zero uncertainty. If 48 of 50 pass, the upper bound exceeds 1.0, which is impossible for a probability.

The Wilson score interval fixes both problems. It stays inside $[0, 1]$, is asymmetric near the boundaries, and has better coverage for small samples:

$$
\frac{\hat{p} + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}},
$$

where $z = 1.95996$ for a 95% interval. For 42 passes out of 50 tasks, $\hat{p} = 0.84$ and the Wilson 95% interval is $[0.715, 0.917]$, or 71.5% to 91.7%. The Wald interval for the same data is $[0.738, 0.942]$, which is narrower and shifted upward; for 20 passes out of 20, the Wilson interval is $[0.839, 1.000]$ while Wald gives $[1.000, 1.000]$.

The width of the interval tells you how much evidence you have. A 95% interval of [71.5%, 91.7%] spans 20 percentage points, so a 42/50 result cannot distinguish an agent near 73% from one near 91% without more tasks.

### Sample size and power estimation

For planning, the approximate number of tasks per arm to detect a difference between two independent proportions is

$$
n \approx \frac{(z_{\alpha/2} + z_\beta)^2 \left[p_1(1-p_1) + p_2(1-p_2)\right]}{(p_2 - p_1)^2},
$$

with two-sided $\alpha = 0.05$ and 80% power, which gives $z_{\alpha/2} + z_\beta \approx 1.96 + 0.84 = 2.80$. Starting from a 70% baseline, detecting a +15 point lift to 85% takes about 120 tasks per arm, while detecting a +5 point lift to 75% takes about 1,250 tasks per arm. Detecting +5 points from an 80% baseline takes about 900 per arm.

| Lift to detect (baseline 70%) | Approx. tasks per arm (unpaired, 80% power) | Planning implication |
| --- | --- | --- |
| +15 points: 70% to 85% | ~120 | Feasible with a modest suite |
| +5 points: 70% to 75% | ~1,250 | More than 10x the tasks for a third of the lift |
| +5 points from 80% to 85% | ~900 | High base rates need more tasks to resolve small gaps |

*Table 3: Sample size and power estimation.*

These sample sizes are for unpaired comparisons. Paired evaluation on identical tasks cuts the required number sharply because task difficulty is shared. Small effects scale inversely with the squared effect size, so a third of the lift costs roughly ten times the tasks.

> [!question]- Think first: A smoke test passes 20 of 20 tasks. What is the 95% Wilson interval, and what does the naive normal approximation report? If you need to detect a +15 point lift over a 70% baseline, roughly how many tasks per arm should you plan for?
> **Solution:** The Wilson 95% interval is about $[0.839, 1.000]$, which honestly reflects that 20 tasks leave plenty of uncertainty; the Wald interval is $[1.000, 1.000]$ and falsely claims certainty. To detect a +15 point unpaired lift over a 70% baseline at 80% power and two-sided $\alpha = 0.05$, plan for roughly 120 tasks per arm, and use paired comparisons on the same tasks to reduce that requirement further.

### The unit-of-analysis clustering trap

Trials on the same task are correlated, so do not plug pooled trial counts into a Wilson interval. If you run 10 trials on each of 50 tasks, those 500 trial outcomes are not 500 independent observations; they cluster by task difficulty. Feed Wilson one independent outcome per unit (a task-level outcome) or compute a per-task mean with a task-level bootstrap. When each task has multiple trials and you want trial noise to propagate, use a hierarchical bootstrap: resample tasks first, then resample trials within each selected task. Treating correlated trials as independent shrinks confidence intervals and produces false precision.

### Comparing two agent versions rigorously

Never compare an aggregate pass rate from one task set with an aggregate pass rate from a different task set. Run both versions on the same tasks, with the same trial budget and a fresh environment for each trial, and analyze the paired differences.

#### McNemar's test for paired binary outcomes

For a single binary pass or fail per task, arrange the two versions in a paired 2x2 table.

|  | Version B passes | Version B fails |
| --- | --- | --- |
| Version A passes | a (both pass) | b (A passes, B fails) |
| Version A fails | c (A fails, B passes) | d (both fail) |

*Table 4: McNemar's test for paired binary outcomes.*

Only the discordant pairs `b` and `c` carry information about which version is better; tasks where both pass or both fail cannot distinguish them. Under the null hypothesis that both versions have the same pass probability, `b` is approximately $\text{Binomial}(b + c, 0.5)$. The continuity-corrected McNemar statistic is

$$
\chi^2 = \frac{(|b - c| - 1)^2}{b + c}
$$

on one degree of freedom; without the continuity correction the numerator is $(b - c)^2$. For small discordant counts, use the exact two-sided binomial p-value, $2 \sum_{i=0}^{\min(b,c)} \binom{b+c}{i} / 2^{b+c}$ capped at 1.

Suppose 50 identical tasks give `b = 12` tasks where A passes and B fails and `c = 2` tasks where B passes and A fails. The continuity-corrected chi-square is $(10 - 1)^2 / 14 = 81 / 14 \approx 5.79$, with $p \approx 0.016$; the exact two-sided binomial p-value is about 0.013. Both reject equal performance at the 0.05 level.

#### Paired bootstrap for multi-trial task scores

Multi-trial evals often produce a per-task score rather than one binary outcome: the mean grader score across k trials, the `pass^k` indicator, or a cost-weighted score. Pair the tasks by index, compute the difference $d_i = A_i - B_i$ for each task, and report the mean difference $\hat{\Delta} = \frac{1}{n}\sum_i d_i$.

Resample task indices with replacement, keeping the same indices for both versions so the pairing is preserved. Compute the mean difference on each resample to build a bootstrap distribution, use the 2.5th and 97.5th percentiles as a 95% percentile interval, and estimate a two-sided p-value as $2\min\!\left(\frac{1+\#(\Delta^* \le 0)}{B+1}, \frac{1+\#(\Delta^* \ge 0)}{B+1}\right)$ capped at 1.

In the worked example, A passes 32 of 50 tasks and B passes 22, with 12 A-only wins, 2 B-only wins, 20 shared passes, and 16 shared failures. The paired mean difference is 0.20, or 20 percentage points. A 10,000-resample paired bootstrap with seed 0 gives a 95% interval of $[0.06, 0.34]$ and a two-sided bootstrap p-value of about 0.005. On the same binary outcomes, McNemar returns `b = 12`, `c = 2`, continuity-corrected $\chi^2 \approx 5.79$, $p \approx 0.016$.

Both analyses agree that A is better; always report the effect size and interval alongside the p-value, because statistical significance is not the same as product importance.

#### Why unpaired comparisons waste power

When two versions are evaluated on different random samples of tasks, the uncertainty in the difference includes between-task difficulty variance. If task scores have standard deviation $s$ and the two versions' scores correlate with $\rho$ across tasks, the standard error of the difference is approximately

$$
\text{SE}_{\text{paired}} = \sqrt{\frac{s_A^2 + s_B^2 - 2\rho s_A s_B}{n}}, \qquad
\text{SE}_{\text{unpaired}} = \sqrt{\frac{s_A^2 + s_B^2}{n}}.
$$

With equal variances and $\rho = 0.8$, the paired standard error is $\sqrt{1 - 0.8} = \sqrt{0.2} \approx 0.447$ of the unpaired standard error, so the variance is 0.2 of the unpaired variance and the paired design needs roughly one fifth as many tasks for the same precision. Pairing also removes confounding from task-mix differences. If you must compare versions run at different times, at least evaluate both on a shared anchor set of tasks and report that paired subset separately.

> [!question]- Think first: You evaluate two agents on 50 identical tasks. Version A passes 32 and version B passes 22, with 12 tasks passing only on A and 2 passing only on B. Which test uses only the discordant pairs, and what does it show?
> **Solution:** McNemar's test uses only the 14 discordant tasks: `b = 12`, `c = 2`. The continuity-corrected statistic is $(12 - 2 - 1)^2 / 14 \approx 5.79$ on 1 df, with $p \approx 0.016$; the exact two-sided binomial p-value is about 0.013. At $\alpha = 0.05$, reject equal performance and report the paired 20-point difference with its bootstrap interval, plus cost and latency trade-offs.

### Confidence intervals for bias-corrected pass rates (Rogan–Gladen)

When an LLM judge grades pass/fail instead of a deterministic test, its measured error rates distort the observed pass rate. If the judge has true positive rate $\text{TPR}$ and true negative rate $\text{TNR}$ on a human-labeled calibration set, and the judge labels an unlabeled eval as passing at observed rate $\hat{p}_{\text{obs}}$, the Rogan–Gladen prevalence estimate is:

$$
\hat{\theta} = \frac{\hat{p}_{\text{obs}} - (1 - \text{TNR})}{\text{TPR} + \text{TNR} - 1}.
$$

Because TPR and TNR are themselves estimated on a finite calibration set, report a bootstrap 95% confidence interval for $\hat{\theta}$: resample the calibration labels to re-estimate TPR and TNR, resample the unlabeled eval judgments to re-estimate $\hat{p}_{\text{obs}}$, recompute $\hat{\theta}$ per resample, and take the 2.5th and 97.5th percentiles. Clip reported bounds to `[0, 1]` and abort the correction if Youden's $J = \text{TPR} + \text{TNR} - 1$ falls below 0.05, because the denominator approaches zero and the estimate becomes unreliable. Decide ship/no-ship from where the confidence interval sits relative to the threshold, not from the point estimate alone. The full judge calibration workflow, alongside human-to-human agreement metrics, lives in the sibling judge note.

### Beyond pass rate: efficiency and cost

Quality metrics alone can mislead you into shipping an agent that is accurate but too slow or too expensive. Track efficiency and cost alongside every quality metric, using the same trial records so you can break down spend by success and failure.

| Metric | Definition | Why it matters |
| --- | --- | --- |
| Turns per task | Mean, median, and p95 model turns per trial | Detects flailing and long loops; affects user experience and budget |
| Tool calls per task | Tool invocations, retries, and failures per trial | Main drivers of latency and spend; exposes unreliable tools |
| Token usage | Input, output, and total tokens per task (mean and p95) | Direct model cost, context pressure, and truncation risk |
| Time to first token (TTFT) | Time from request to the first generated token | Perceived responsiveness in interactive agents |
| Output tokens per second | Generated tokens divided by generation time | Streaming speed and throughput |
| End-to-end latency | p50, p95, and p99 wall-clock time per task | SLO compliance, timeouts, and user abandonment |
| Cost per resolved task | Total spend across all trials divided by tasks judged successful | Aligns spend with outcomes and charges for retries and failures |
| Tool or API error rate | Share of tool calls returning errors or timeouts | Separates environment flakiness from agent mistakes |

*Table 5: Beyond pass rate: efficiency and cost.*

Cost per resolved task is the metric that keeps quality and spend honest:

$$
\text{cost per resolved task} = \frac{\text{total spend across all trials}}{\text{number of successful tasks}}.
$$

Include failed attempts and retries in the numerator; leaving them out makes a low-pass-rate agent look artificially cheap. If Agent A resolves 80 of 100 tasks for \$40 total, its cost is \$40 / 80 = \$0.50 per resolved task. If Agent B resolves 50 of 100 tasks for \$20 total, its cost is \$20 / 50 = \$0.40 per resolved task. B is cheaper per success, but A resolves 30 more tasks; the right choice depends on the value of a resolved task, capacity constraints, and reliability requirements.

#### Pareto frontier and SLO filtering

Plot quality against cost or latency to find the Pareto frontier. A configuration is dominated when another configuration is at least as good on every axis and strictly better on at least one; the non-dominated points form the frontier.

| Configuration | `pass^3` | p95 latency | Cost per resolved task | Pareto status |
| --- | --- | --- | --- | --- |
| A | 88% | 12 s | $0.35 | Non-dominated: highest quality, but slowest |
| B | 85% | 8 s | $0.42 | Non-dominated: balanced quality and latency |
| C | 85% | 10 s | $0.50 | Dominated by B: same quality, slower and costlier |
| D | 80% | 6 s | $0.30 | Non-dominated: fastest and cheapest, lowest quality |

*Table 6: Pareto frontier and SLO filtering.*

Apply hard SLOs first, such as p95 latency at most 8 seconds and cost per resolved task at most $0.60, then choose the highest-quality feasible configuration or the cheapest one that clears your quality bar. In this table, SLO filtering removes A (12 s) and C (10 s) against the 8 s ceiling, leaving B as the quality choice or D as the latency and budget choice. Recompute the frontier after every model, prompt, or harness change, and track the metrics over time so regressions in cost or latency surface as early as quality regressions.

### Group-wise metrics for multiple outputs

Some agents produce several outputs for one input: multiple completions, a ranked list of retrieved documents, or a set of candidate answers. Score the group as well as individual items so you capture whether at least one candidate works and whether the candidates collectively cover the right answers.

| Metric | Question it answers | Definition |
| --- | --- | --- |
| Success@k | Does at least one of the top k outputs succeed? | Share of inputs with at least one passing output in the top k |
| Precision@k | How many of the top k outputs are correct? | Relevant items in the top k divided by k |
| Recall@k | How many of all relevant items appear in the top k? | Relevant items in the top k divided by total relevant items |
| AvgSimilarity | Are the outputs diverse rather than near-duplicates? | Mean pairwise cosine similarity of output embeddings |

*Table 7: Group-wise metrics for multiple outputs.*

Success@k is the same idea as `pass@k` applied to candidate outputs or rankings: when a coding agent generates k completions, Success@k is the fraction of problems where at least one completion passes all tests. Use the unbiased `pass@k` estimator from above when candidates are drawn independently. Precision@k and Recall@k divide the relevant items found in the top k by the size of the list or the total number of relevant items:

$$
\text{Precision@}k = \frac{|\text{relevant} \cap \text{top-}k|}{k}, \qquad \text{Recall@}k = \frac{|\text{relevant} \cap \text{top-}k|}{|\text{relevant}|}.
$$

High precision with low recall means the agent is right when it answers but misses many answers; the reverse means it retrieves broadly but ranks weak items at the top. For semantic quality, compare each candidate's embedding against a reference with cosine similarity, $\text{cos\_sim}(u, v) = (u \cdot v) / (\|u\|\|v\|)$, which rewards meaning match even when wording differs.

For diversity, a recommender should not return near-identical candidates, and the standard metric is average pairwise semantic similarity:

$$
\text{AvgSimilarity} = \frac{1}{|P|} \sum_{(i,j) \in P} \text{cos\_sim}(e_i, e_j),
$$

where $e_i$ is the embedding of output $o_i$ and $P$ is the set of index pairs to compare. Lower average similarity means higher diversity. The choice of pairs in $P$ matters: for a fashion stylist avoiding repetition, compare today's suggestion only with the previous week's suggestions rather than every historical pair, or the metric dilutes the near-duplicates you actually care about.

```python
import math


def precision_at_k(relevant: list[bool], k: int) -> float:
    if not 1 <= k <= len(relevant):
        raise ValueError("k must be in 1..len(relevant)")
    return sum(relevant[:k]) / k


def recall_at_k(relevant: list[bool], k: int) -> float:
    if not 1 <= k <= len(relevant):
        raise ValueError("k must be in 1..len(relevant)")
    total = sum(relevant)
    if total == 0:
        raise ValueError("need at least one relevant item")
    return sum(relevant[:k]) / total


def cosine_similarity(a: list[float], b: list[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b))
    norm = math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b))
    if norm == 0.0:
        raise ValueError("embeddings must be non-zero")
    return dot / norm


def avg_pairwise_similarity(embeddings: list[list[float]]) -> float:
    n = len(embeddings)
    if n < 2:
        raise ValueError("need at least two outputs")
    similarities = [
        cosine_similarity(embeddings[i], embeddings[j])
        for i in range(n)
        for j in range(i + 1, n)
    ]
    return sum(similarities) / len(similarities)


if __name__ == "__main__":
    relevant = [True, True, False, True, False]
    assert abs(precision_at_k(relevant, 5) - 0.6) < 1e-12
    assert abs(recall_at_k(relevant, 3) - 2 / 3) < 1e-12

    embeddings = [[1.0, 0.0], [1.0, 0.0], [0.0, 1.0]]
    assert abs(avg_pairwise_similarity(embeddings) - 1 / 3) < 1e-12
    print("group-wise metrics verified")
```

### Worked module: pass metrics, Wilson CI, and paired tests in Python

The module below implements the unbiased `pass@k` and `pass^k` estimators, the Wilson 95% confidence interval, the paired bootstrap, and McNemar's test. It uses only the Python standard library and includes runnable assertions for the worked examples.

```python
from __future__ import annotations

import math
import random
from dataclasses import dataclass
from statistics import mean


def pass_at_k(n: int, c: int, k: int) -> float:
    """Unbiased estimate of P(at least one success in k attempts) from n trials."""
    if not (1 <= k <= n):
        raise ValueError("k must satisfy 1 <= k <= n")
    if not (0 <= c <= n):
        raise ValueError("c must satisfy 0 <= c <= n")
    if n - c < k:
        return 1.0
    return 1.0 - math.comb(n - c, k) / math.comb(n, k)


def pass_pow_k(n: int, c: int, k: int) -> float:
    """Unbiased estimate of P(all k selected attempts succeed) from n trials."""
    if not (1 <= k <= n):
        raise ValueError("k must satisfy 1 <= k <= n")
    if not (0 <= c <= n):
        raise ValueError("c must satisfy 0 <= c <= n")
    if c < k:
        return 0.0
    return math.comb(c, k) / math.comb(n, k)


def mean_pass_metric(tasks: list[dict[str, int]], k: int, *, all_trials: bool) -> float:
    """Average pass@k (all_trials=False) or pass^k (all_trials=True) over tasks."""
    if not tasks:
        raise ValueError("tasks must not be empty")
    estimator = pass_pow_k if all_trials else pass_at_k
    return mean(estimator(task["n"], task["c"], k) for task in tasks)


@dataclass(frozen=True)
class WilsonInterval:
    estimate: float
    low: float
    high: float


def wilson_interval(successes: int, trials: int, z: float = 1.959963984540054) -> WilsonInterval:
    if trials <= 0:
        raise ValueError("trials must be positive")
    if not (0 <= successes <= trials):
        raise ValueError("successes must be between 0 and trials")
    p = successes / trials
    z2 = z * z
    denom = 1.0 + z2 / trials
    center = (p + z2 / (2.0 * trials)) / denom
    margin = (z / denom) * math.sqrt((p * (1.0 - p) + z2 / (4.0 * trials)) / trials)
    return WilsonInterval(
        estimate=p,
        low=max(0.0, center - margin),
        high=min(1.0, center + margin),
    )


@dataclass(frozen=True)
class PairedResult:
    diff: float
    ci_low: float
    ci_high: float
    p_value: float


def paired_bootstrap(
    a_scores: list[float],
    b_scores: list[float],
    *,
    resamples: int = 10_000,
    alpha: float = 0.05,
    seed: int = 0,
) -> PairedResult:
    """Paired percentile bootstrap over per-task scores."""
    if len(a_scores) != len(b_scores) or not a_scores:
        raise ValueError("a_scores and b_scores must be non-empty and the same length")
    n = len(a_scores)
    diffs = [a - b for a, b in zip(a_scores, b_scores)]
    observed = mean(diffs)
    rng = random.Random(seed)
    boot: list[float] = []
    for _ in range(resamples):
        idx = [rng.randrange(n) for _ in range(n)]
        boot.append(sum(diffs[i] for i in idx) / n)
    boot.sort()
    lo_index = max(0, int(math.floor((alpha / 2.0) * resamples)))
    hi_index = min(resamples - 1, int(math.ceil((1.0 - alpha / 2.0) * resamples)) - 1)
    lower_tail = (1 + sum(1 for value in boot if value <= 0.0)) / (resamples + 1)
    upper_tail = (1 + sum(1 for value in boot if value >= 0.0)) / (resamples + 1)
    return PairedResult(
        diff=observed,
        ci_low=boot[lo_index],
        ci_high=boot[hi_index],
        p_value=min(1.0, 2.0 * min(lower_tail, upper_tail)),
    )


def mcnemar_test(
    pass_a: list[bool],
    pass_b: list[bool],
    *,
    continuity_correction: bool = True,
) -> dict[str, float | int]:
    """Paired binary comparison on discordant task pairs."""
    if len(pass_a) != len(pass_b) or not pass_a:
        raise ValueError("pass_a and pass_b must be non-empty and the same length")
    b = sum(1 for a, other in zip(pass_a, pass_b) if a and not other)
    c = sum(1 for a, other in zip(pass_a, pass_b) if not a and other)
    discordant = b + c
    if discordant == 0:
        return {"b": b, "c": c, "chi2": 0.0, "p_chi2": 1.0, "p_exact": 1.0}
    delta = abs(b - c) - (1.0 if continuity_correction else 0.0)
    chi2 = (max(0.0, delta) ** 2) / discordant
    p_chi2 = math.erfc(math.sqrt(chi2 / 2.0))
    tail = sum(math.comb(discordant, i) for i in range(0, min(b, c) + 1)) / (2 ** discordant)
    p_exact = min(1.0, 2.0 * tail)
    return {"b": b, "c": c, "chi2": chi2, "p_chi2": p_chi2, "p_exact": p_exact}


if __name__ == "__main__":
    # 1. Unbiased pass@k and pass^k estimators.
    assert abs(pass_at_k(200, 150, 1) - 0.75) < 1e-12
    assert pass_at_k(10, 8, 3) == 1.0
    assert abs(pass_pow_k(10, 8, 3) - math.comb(8, 3) / math.comb(10, 3)) < 1e-12
    assert pass_pow_k(10, 2, 3) == 0.0

    suite = [{"n": 200, "c": 150}, {"n": 200, "c": 180}, {"n": 200, "c": 100}]
    print(f"suite pass@1={mean_pass_metric(suite, 1, all_trials=False):.4f}")
    print(f"suite pass^3={mean_pass_metric(suite, 3, all_trials=True):.4f}")

    # 2. Wilson 95% CI: 42 passes out of 50 tasks.
    ci = wilson_interval(42, 50)
    print(f"42/50 Wilson CI: [{ci.low:.4f}, {ci.high:.4f}]")
    assert abs(ci.estimate - 0.84) < 1e-12
    assert 0.71 < ci.low < 0.72 and 0.91 < ci.high < 0.92

    # 3. Paired comparison on 50 identical tasks: A passes 32, B passes 22.
    # Layout: 20 both pass, 12 A only, 2 B only, 16 both fail.
    a_scores = [1.0] * 20 + [1.0] * 12 + [0.0] * 2 + [0.0] * 16
    b_scores = [1.0] * 20 + [0.0] * 12 + [1.0] * 2 + [0.0] * 16
    paired = paired_bootstrap(a_scores, b_scores, resamples=10_000, seed=0)
    print(
        f"paired diff={paired.diff:.2f} "
        f"CI=[{paired.ci_low:.2f}, {paired.ci_high:.2f}] p={paired.p_value:.5f}"
    )
    assert abs(paired.diff - 0.20) < 1e-12
    assert paired.ci_low > 0.0 and paired.p_value < 0.05

    pass_a = [score > 0.5 for score in a_scores]
    pass_b = [score > 0.5 for score in b_scores]
    mcnemar = mcnemar_test(pass_a, pass_b)
    print(
        f"McNemar b={mcnemar['b']} c={mcnemar['c']} "
        f"chi2={mcnemar['chi2']:.2f} p_chi2={mcnemar['p_chi2']:.4f} "
        f"p_exact={mcnemar['p_exact']:.4f}"
    )
    assert mcnemar["b"] == 12 and mcnemar["c"] == 2
    assert 5.7 < mcnemar["chi2"] < 5.9
    assert abs(mcnemar["p_chi2"] - 0.0161569) < 1e-4
    assert abs(mcnemar["p_exact"] - 0.0129395) < 1e-4
```

The bootstrap resamples tasks rather than individual trials, which preserves the correlation between trials of the same task. For a binary single-trial comparison, use `mcnemar_test`; for a multi-trial score, use `paired_bootstrap`. The Wilson function requires one independent outcome per unit, so feed it task-level outcomes rather than pooled trial counts.

> [!warning] Technical rigor note
> Two conventions are easy to conflate. First, `pass@k` in the original HumanEval paper and in some benchmark write-ups is computed as a per-problem success indicator averaged across tasks ("did at least one of the k generated samples pass?"), while the unbiased estimator $1 - \binom{n-c}{k}/\binom{n}{k}$ estimates the probability from $n$ trials with $c$ successes and requires $n \ge k$; do not mix the empirical pass fraction with the combinatorial estimator when reporting numbers. Second, `pass@k` is sometimes loosely called "the probability at least one of k succeeds" using the naive plug-in $1 - (1 - c/n)^k$, which is biased downward; the plug-in for `pass^k`, $(c/n)^k$, is biased upward. Use the unbiased estimators above and state $n$ and $k$ alongside every number.

### Choosing the right metric at a glance

The decision tree starts from the product promise, then branches to the metric, the uncertainty estimate, the significance test, and the cost and latency constraints.

```mermaid
flowchart TD
    A["Start: define the product promise"] --> B{"Does at least one success<br/>in k attempts satisfy the user?"}
    B -->|"Yes: coding assistant,<br/>human-in-the-loop exploration"| C["Optimize pass@k<br/>(also report pass@1)"]
    B -->|"No: unattended support,<br/>finance or ops automation"| D["Optimize pass^k<br/>(consistency across trials)"]
    C --> E["Run n trials per task and<br/>compute the unbiased estimator"]
    D --> E
    E --> F["Report a Wilson 95% CI"]
    F --> G{"Comparing two versions?"}
    G -->|"No"| H["Track cost and latency SLOs"]
    G -->|"Yes"| I["Paired evaluation on identical tasks:<br/>McNemar or paired bootstrap"]
    I --> J{"Significant improvement within<br/>cost and latency SLOs?"}
    J -->|"Yes"| K["Ship and monitor the Pareto frontier"]
    J -->|"No"| L["Keep current version or iterate"]
    H --> K
```

*Figure 2: The metric-selection decision tree from product promise to estimator, Wilson interval, paired test, and cost/latency SLOs [1].*

## 3. Cross-domain connections

- [[Nutanix/NAIA/01_Introduction_and_Installation|Nutanix NAIA introduction and installation]] — evaluating assistant reliability with repeated trials instead of a single demo, and comparing configurations on the same task set.
- [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk architecture indexing and SPL essentials]] — computing SLO percentiles (p50/p95/p99), error rates, and rolling cost-per-resolution dashboards from trial logs.
- [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] — turning latency, error rate, and quality metrics into alerting thresholds and SLO dashboards.
- [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as code compliance and FinOps]] — enforcing cost and latency SLO gates alongside quality thresholds in a release pipeline.
- [[Core Knowledge/High Availability/01_HA_Fundamentals|High-availability fundamentals]] — reasoning about compounded step failure ($0.9^{10}$) and reliability targets across repeated attempts.

## 4. Common traps and troubleshooting

**Bad:** Report a single-trial pass rate as reliability. **Good:** run multiple trials per task and report `pass@1` plus `pass^k` for unattended flows or `pass@k` with a verifier for retrying flows.

**Bad:** Use the naive plug-in $1 - (1-c/n)^k$ or $(c/n)^k$. **Good:** use the unbiased combinatorial estimators and handle the $n - c < k$ and $c < k$ edges.

**Bad:** Put pooled trial counts into a Wilson interval. **Good:** use one task-level outcome per task or a task-level/hierarchical bootstrap.

**Bad:** Compare version A on task set 1 with version B on task set 2. **Good:** run both on identical tasks and use McNemar or paired bootstrap; if unavoidable, compare on a shared anchor subset.

**Bad:** Use the Wald interval near 0% or 100%. **Good:** use the Wilson score interval, which stays inside `[0, 1]` and stays asymmetric and honest at the boundaries.

**Bad:** Ship on a significant p-value alone. **Good:** report effect size, confidence interval, cost per resolved task, and latency SLO fit alongside significance.

**Bad:** Choose the operating point by quality only. **Good:** filter by hard latency/cost SLOs first, then select from the non-dominated Pareto frontier.

**Bad:** Count failed and retried trials as free. **Good:** include all trial spend in the numerator of cost per resolved task.

| Symptom | Likely root cause | Diagnostic signal | Fix |
| --- | --- | --- | --- |
| High `pass@10`, low `pass^10` | Capability exists but reliability is low | Wide gap between metrics as k grows | Improve consistency; report both metrics and `pass@1` |
| Interval claims [100%, 100%] on 20/20 | Wald boundary collapse | Upper bound pinned at 1 or below 0 | Use Wilson interval; add more tasks |
| "Improvement" disappears on rerun | Unpaired comparison or small sample | Different task sets or wide CI crossing zero | Pair on identical tasks; increase tasks via power analysis |
| Significant result despite tiny lift | Large sample and negligible effect | Small effect size with p < 0.05 | Report effect size, interval, and cost/latency trade-off |
| Similarity near 1 across recommendations | Duplicate outputs | High AvgSimilarity | Diversify candidates; compare against the relevant pair window |
| Precision high, recall low | Agent answers only easy cases | Few top-k relevant items vs. total relevant | Broaden retrieval or ranking; measure Success@k too |

*Table 8: 4. Common traps and troubleshooting.*

## 5. Expert judgment (when to use and when not to)

Use `pass@k` for coding assistants, exploration tools, and any flow with a verifier or human reviewer that only needs one success among k attempts. Use `pass^k` for unattended support, finance, operations automation, scheduled workflows, and safety-critical repeatable tasks where every attempt must succeed. Always report `pass@1` for context, Wilson intervals on task-level units, and paired tests when comparing versions. Pair with cost per resolved task and latency SLOs before choosing an operating point.

| Option | Cost | Latency | Complexity | Best fit |
| --- | --- | --- | --- | --- |
| Single-trial pass rate | Low | Fast | Low | Rough smoke check only; never a reliability claim |
| Multi-trial `pass^k` | High (k× trials) | Slower | Medium | Unattended, high-trust repeatable flows |
| Multi-trial `pass@k` + verifier | Medium–high | Offline | Medium | Coding assistants, best-of-n with tests |
| Wilson CI per arm | Low | Fast | Low | Reporting uncertainty on one version |
| Paired McNemar / bootstrap | Medium | Fast | Medium | Rigorous comparison of two versions on same tasks |
| Full SLO + Pareto + cost model | Medium | Continuous | High | Production model/prompt/harness selection |
| Group-wise Success@k / Precision@k / Recall@k / AvgSimilarity | Medium | Fast | Medium | Multi-output, retrieval, and recommendation agents |

*Table 9: 5. Expert judgment (when to use and when not to).*

**Use this when:** you are deciding whether a change is real, whether an unattended agent is reliably safe to ship, or which configuration wins under latency and cost constraints.

**Choose an alternative when:** you only need to explore a brand-new capability early (a small qualitative trace review is cheaper), or the decision is about a task where deterministic grading already gives an exact binary outcome.

**Anti-pattern to avoid:** cherry-picking whichever of `pass@k` or `pass^k` flatters the agent, or declaring a winner from an unpaired comparison without intervals.

## 6. Sources and evolution

- **Shreya Shankar and Hamel Husain, *Evals for AI Engineers* (O'Reilly, 2026), Ch. 5** — non-determinism sources, `pass@k` versus `pass^k` and worked tables, unbiased estimators, Wilson intervals, power/sample-size formula, McNemar's test, paired bootstrap, unit-of-analysis caution, efficiency and cost metrics, Pareto frontier, group-wise metrics, and the full Python statistics module.
- **Chen et al. (2021), HumanEval** — original `pass@k` functional-correctness estimator for code generation.
- **Yao et al. (2024), τ-bench** — `pass^k` reliability metric for tool-agent-user interaction across repeated trials.
- **Wilson (1927)** — the score interval for binomial proportions, used for honest confidence intervals near 0% and 100%.
- **McNemar (1947)** — the paired test on discordant binary outcomes and its exact small-sample form.
- **Rogan and Gladen (1978)** — prevalence correction for imperfect classifiers, combined here with bootstrap confidence intervals and linked to the LLM judge calibration workflow.
- **Anthropic Research — Demystifying evals for AI agents** — p = 0.75 / k = 3 reliability intuition (`0.75^3 ≈ 42%`) and product framing for `pass@k` versus `pass^k`.
- **Evolution:** early benchmark documentation reported `pass@k` as a direct sample fraction; later evaluation practice standardized the unbiased combinatorial estimator and the dual reliability metric `pass^k`. Always state n, k, and the estimator when comparing numbers across sources.

## Active recall

**Question 1:** An agent succeeds on 80% of trials for a task. Compute `pass@3` and `pass^3`, and say which metric matches a product that retries with a test-backed selector versus one that runs unattended overnight.

> [!success]- Show solution
> **Answer:** `pass@3` $= 1 - (1 - 0.80)^3 = 1 - 0.008 = 0.992$, or 99.2%. `pass^3` $= 0.80^3 = 0.512$, or 51.2%. The retrying product with a test-backed selector cares about `pass@3` because it only needs one passing attempt among three; the unattended overnight workflow cares about `pass^3` because every run must succeed without a human catching failures.
>
> **Why:** The two metrics answer different product questions and diverge quickly. Reporting only one can hide either inconsistency or the value of retries.

**Question 2:** You run n = 10 trials for a task and observe c = 6 successes. Compute the unbiased `pass@2` and `pass^2` estimates, then compare each with the naive plug-in based on p = 0.6.

> [!success]- Show solution
> **Answer:** Unbiased `pass@2` $= 1 - \binom{4}{2}/\binom{10}{2} = 1 - 6/45 = 39/45 \approx 0.8667$, while the naive plug-in $1 - 0.4^2 = 0.84$. Unbiased `pass^2` $= \binom{6}{2}/\binom{10}{2} = 15/45 = 0.3333$, while the naive plug-in is $0.6^2 = 0.36$. The naive `pass@2` is biased low and the naive `pass^2` is biased high relative to the unbiased estimators.
>
> **Why:** Treating the empirical success rate as the true probability ignores finite-sample uncertainty. The combinatorial estimators average over subsets of k trials without replacement and are unbiased for the i.i.d. model.

**Question 3:** On a task suite, 36 of 40 tasks pass. Compute `p_hat` and the 95% Wilson interval (z = 1.96), and explain why the naive Wald interval is misleading here.

> [!success]- Show solution
> **Answer:** $\hat{p} = 36/40 = 0.90$. Using the Wilson formula with $n = 40$ and $z = 1.96$ gives a 95% interval of approximately $[0.769, 0.960]$, or 76.9% to 96.0%. The Wald interval is $0.90 \pm 1.96\sqrt{0.90 \times 0.10 / 40} \approx [0.807, 0.993]$; it is narrower, shifted upward, and its variance estimate shrinks artificially as the rate approaches 100%.
>
> **Why:** The Wald approximation ignores the asymmetry and boundary constraints near probability extremes. Wilson stays inside $[0, 1]$ and gives better coverage at small sample sizes and high pass rates.

**Question 4:** Agent A resolves 90 of 120 tasks with total spend of \$54. Agent B resolves 60 of 120 tasks with total spend of \$30. Compute each agent's cost per resolved task, and explain when B might still be the better operational choice.

> [!success]- Show solution
> **Answer:** Agent A costs \$54 / 90 = \$0.60 per resolved task. Agent B costs \$30 / 60 = \$0.50 per resolved task. B is cheaper per success and may be the better choice if capacity or fixed budget is tight, if resolved-task value is below the incremental cost of A's extra 30 resolutions, or if B also satisfies latency and reliability SLOs (for example, a higher `pass^3`). A may win when each resolved task carries enough value to justify the higher unit cost.
>
> **Why:** Cost per resolved task divides total spend, including failed attempts and retries, by successful outcomes. It exposes the efficiency-quality trade-off that raw total spend or raw pass rate alone hides; the Pareto frontier and SLOs decide the final operating point.

## References

[1] **Shreya Shankar and Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Non-determinism sources, `pass@k` vs `pass^k`, Wilson intervals, power analysis, McNemar, paired bootstrap, clustering traps, and cost metrics.

[2] **Mark Chen, Jerry Tworek, Heewoo Jun et al. (2021).** *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — Original unbiased combinatorial `pass@k` estimator for functional correctness across generated code samples.

[3] **Shunyu Yao, Noah Shinn, Pedram Razavi et al. (2024).** *$\tau$-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — Introduces `pass^k` to measure whether a tool agent succeeds on every one of k repeated trials.

[4] **Edwin B. Wilson (1927).** *Probable Inference, the Law of Succession, and Statistical Inference.* Journal of the American Statistical Association, 22(158), 209–212. — Origin of the Wilson score interval for binomial proportions used near 0% and 100%.

[5] **Quinn McNemar (1947).** *Note on the sampling error of the difference between correlated proportions or percentages.* Psychometrika, 12(2), 153–157. — Defines the paired test on discordant binary outcomes for comparing two versions on identical tasks.

[6] **Walter J. Rogan and Beth Gladen (1978).** *Estimating Prevalence from the Results of a Screening Test.* American Journal of Epidemiology, 107(1), 71–76. — Provides the imperfect-classifier prevalence correction and Youden's J stability condition.
