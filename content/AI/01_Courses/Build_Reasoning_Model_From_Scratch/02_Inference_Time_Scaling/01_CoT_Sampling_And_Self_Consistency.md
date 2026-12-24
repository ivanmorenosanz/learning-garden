---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Raschka, S. (2026). Build a Reasoning Model (From Scratch). Manning Publications. ISBN 978-1-63343-467-7, chapter 4."
  - "Snell, C., Lee, J., Xu, K., et al. (2024). Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters. arXiv:2408.03314."
  - "Wei, J., Wang, X., Schuurmans, D., et al. (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. arXiv:2201.11903."
  - "Wang, X., Wei, J., Schuurmans, D., et al. (2022). Self-Consistency Improves Chain of Thought Reasoning in Language Models. arXiv:2203.11171."
  - "Holtzman, A., Buys, J., Du, L., et al. (2019). The Curious Case of Neural Text Degeneration. arXiv:1904.09751."
  - "Brown, T. B., Mann, B., Ryder, N., et al. (2020). Language Models are Few-Shot Learners. arXiv:2005.14165."
  - "Hendrycks, D., Burns, C., Kadavath, S., et al. (2021). Measuring Mathematical Problem Solving With the MATH Dataset. arXiv:2103.03874."
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/02_Evaluating_Reasoning_With_Math_Verifiers|02 — Evaluating reasoning with math verifiers]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/02_Self_Refinement_And_Log_Probability_Scoring|02 — Self-refinement and log-probability scoring]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
tags:
  - ai
  - reasoning-models
  - inference-time-scaling
  - chain-of-thought
  - sampling
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Chain-of-thought, sampling, and self-consistency

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]] · Theme: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|Theme 2 — Inference-time scaling]] · Prev: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/02_Evaluating_Reasoning_With_Math_Verifiers|02 — Evaluating reasoning with math verifiers]] · Next: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/02_Self_Refinement_And_Log_Probability_Scoring|02 — Self-refinement and log-probability scoring]]

> [!abstract] Abstract
> Inference-time scaling improves a fixed model's reasoning accuracy by spending more computation per question rather than updating weights. This chapter implements the two foundational inference-time techniques from Raschka's Chapter 4: eliciting longer reasoning traces with chain-of-thought prompting [2], and sampling multiple diversified answers and aggregating them by self-consistency majority voting [3]. Diversity comes from temperature-scaled softmax logits $p_i = \exp(z_i/T)/\sum_j \exp(z_j/T)$, which flattens or sharpens the next-token distribution, and nucleus (top-$p$) filtering, which keeps the smallest set of tokens whose cumulative probability mass reaches $p$ [4]. On MATH-500 with Qwen3 0.6B, chain-of-thought prompting raises the base model from 15.2% to 40.6% accuracy at 84.5 minutes, and combining chain-of-thought prompting with top-$p$ self-consistency voting over 10 samples reaches 52.0% at 862.6 minutes, illustrating the central accuracy-for-compute trade-off [1][5].

**In one sentence:** Chain-of-thought prompting lengthens a single reasoning trace, while temperature and top-$p$ sampling generate diverse candidate traces that self-consistency aggregates by majority vote.

**If you remember only one thing:** Inference-time scaling trades tokens and forward passes for accuracy without touching model weights; use enough sampling diversity for voting to help, but not so much that individual chains become nonsense.

> [!info] New to test-time scaling?
> Think of a student solving a hard math problem in an exam. Asking them to "write every step" gives them scratch paper to work through the algebra, which often helps on multi-step problems. If the student is allowed to attempt the same problem five times in different ways and then choose the answer that appears most often, errors from a single unlucky attempt tend to cancel out. Both tricks cost more time and writing — that extra time is exactly what "inference-time compute scaling" means.

## 1. Inference-time scaling versus training-time scaling

There are two broad strategies to improve reasoning in an LLM [1]. Increasing training compute updates the model's weights on more data, more reinforcement steps, or larger teacher signals (Chapters 6–8). Increasing inference compute — also called test-time scaling — spends more calculation when answering a question, without changing the weights. The model can generate more tokens ("think longer"), sample several independent candidates and vote, or iteratively refine its own output. In practice the two strategies combine: strong reasoning models are trained heavily and then given a test-time compute budget at deployment [1][6].

Snell et al. study how to allocate a fixed inference-time compute budget optimally and find that scaling test-time compute can be more effective than scaling model parameters for certain difficulty levels, with the best strategy depending on prompt difficulty [6]. Their result motivates the design choices in this chapter: extra compute is only useful if it is spent on the right mechanism — more reasoning steps for easy problems where a single chain suffices, or parallel sampling plus selection for harder problems.

The book focuses on three practical inference-time techniques [1]:

1. **Chain-of-thought prompting** extends a single response by instructing the model to explain its reasoning step by step.
2. **Self-consistency sampling** generates multiple responses with nonzero temperature and top-$p$ filtering and selects the most frequent final answer.
3. **Iterative self-refinement** asks the model to critique and improve its own answer across rounds, covered in the next chapter.

These methods dominate orchestration because they need no training infrastructure, apply to any pretrained model, and cover the two core patterns — longer chains and multiple parallel samples.

```mermaid
flowchart LR
    P["Math prompt (half of 3x-9 is x+37)"] --> C1["Method 1: append 'Explain step by step.'"]
    P --> C2["Method 2: temperature + top-p sample N times"]
    C1 --> A1["One long chain → \\boxed{83}"]
    C2 --> A2["N chains: 83, 22, 54, 83, 61"]
    A2 --> V["Self-consistency majority vote → 83"]
    P --> C3["Method 3: critique and refine (next chapter)"]
```

*Figure 1: The three inference-time scaling methods used in the course. Method 1 modifies the prompt to lengthen one chain; Method 2 samples multiple chains and aggregates them by most-frequent final answer; Method 3, covered in the next chapter, iterates critique and refinement on a single response.*

## 2. Chain-of-thought prompting

Chain-of-thought prompting appends an instruction that encourages the model to produce intermediate reasoning steps before the final answer [2]. Wei et al. showed that eliciting chains substantially improves accuracy on arithmetic, commonsense, and symbolic reasoning benchmarks for sufficiently large models, and that chains can be provided as few-shot exemplars in the style of in-context learning [7] or triggered by a short zero-shot instruction [2]. The book uses the simple zero-shot suffix `"\n\nExplain step by step."`, noting that phrasings differ in effectiveness by model and task and that the original paper's "Let's think step by step" is another common choice [1].

The worked running example is the problem: half the value of $3x-9$ is $x+37$; find $x$. Writing the equation gives:

$$\frac{3x - 9}{2} = x + 37 \;\Longrightarrow\; 3x - 9 = 2x + 74 \;\Longrightarrow\; x = 83$$

Here $x$ is the unknown; multiplying both sides by 2 clears the fraction; subtracting $2x$ and adding 9 isolates $x$. Without the suffix, the book's base model answers `\boxed{20}`, which is wrong. With `"\n\nExplain step by step."`, it writes out the algebra, presents `x = 83` in a final answer block, and earns the correct grade [1]. The gain is real but not free: the chain uses many more tokens, and each token is another full forward pass through the model.

Chain-of-thought prompting does not add knowledge to the model; it changes how the model uses existing knowledge, aligning generation with worked solutions seen during training and giving the model more token positions at which to recover from an early misstep [1][2]. Two caveats matter in practice. First, on simple problems, forcing a chain can hurt accuracy by introducing unnecessary steps and self-induced errors — the "overthinking" phenomenon. Second, trained reasoning models such as the official Qwen3 reasoning variant already produce long chains and generally do not benefit from an "Explain step by step" instruction [1].

**Bad:** Append "Explain step by step" to every request regardless of task or model, and compare the new accuracy against a baseline that used a different prompt template.

**Good:** Hold the prompt template, model, and verifier fixed, apply the chain suffix as the only change, and report accuracy together with average generated tokens and runtime.

> [!question]- Think first: Why can chain-of-thought prompting help a base model on the $x=83$ problem even though no new mathematical knowledge is added?
> **Solution:** Writing intermediate equations gives the transformer additional sequential computation steps (tokens) in which to perform the arithmetic and carry intermediate values forward; it also matches the format of worked solutions in training data. The model's knowledge is unchanged, but the conditioning context encodes intermediate results that a single direct answer would have to produce in one step.

## 3. Temperature scaling of next-token logits

Greedy decoding always picks the token with the highest logit, so sampling multiple answers from the same prompt always yields the same answer. To diversify outputs, the model's logits $z \in \mathbb{R}^{V}$ are divided by a positive temperature $T$ before the softmax [1]:

$$p_i(T) = \frac{\exp(z_i / T)}{\sum_{j=1}^{V} \exp(z_j / T)}$$

Here $V$ is the vocabulary size (151,936 for Qwen3), $z_i$ is the raw logit for token $i$, $T > 0$ is the temperature, and $p_i(T)$ is the resulting probability of sampling token $i$. Dividing by $T$ leaves the ordering of tokens unchanged but changes the gaps between logits:

- As $T \to 0^{+}$, $p_i(T)$ concentrates all mass on the argmax token, recovering greedy decoding.
- At $T = 1$, the distribution is the model's unscaled softmax.
- As $T \to \infty$, the distribution approaches the uniform distribution $1/V$ over the vocabulary.

The implementation is deliberately tiny, with a guard against non-positive temperature [1]:

```python
def scale_logits_by_temperature(logits, temperature):
    if temperature <= 0:
        raise ValueError("Temperature must be positive")
    return logits / temperature

# Example: logits [2.0, 1.0, 0.0], T = 0.5 versus T = 2.0
import torch
z = torch.tensor([2.0, 1.0, 0.0])
print(torch.softmax(z / 0.5, dim=-1))  # tensor([0.8668, 0.1173, 0.0159])
print(torch.softmax(z / 2.0, dim=-1))  # tensor([0.5065, 0.3072, 0.1863])
```

At $T=0.5$ the top token holds 86.7% of the probability mass; at $T=2.0$ it holds 50.6%, so lower-ranked tokens become far more likely to be sampled. In the book's real-model example, the token " Berlin" after "The capital of Germany is" has probability 0.0003 at $T=5.0$ and 0.3398 at $T=0.5$; drawing 1,000 samples at $T=5.0$ produces mostly unrelated nonsense tokens, while at $T=0.35$ " Berlin" is drawn 435 times out of 1,000 [1].

Sampling then draws one token from the categorical distribution $p(T)$ using `torch.multinomial`. Unlike `argmax`, multinomial sampling is stochastic: a token with probability 0.40 is four times as likely as one with probability 0.10, but both can occur. In code, the temperature-aware generation loop replaces the argmax line with a temperature branch [1]:

```python
@torch.inference_mode()
def generate_text_temp_stream_cache(model, token_ids, max_new_tokens,
                                    eos_token_id=None, temperature=0.0):
    model.eval()
    cache = KVCache(n_layers=model.cfg["n_layers"])
    model.reset_kv_cache()
    out = model(token_ids, cache=cache)[:, -1]  # shape: (batch, vocab)
    for _ in range(max_new_tokens):
        if temperature is None or temperature == 0.0:
            next_token = torch.argmax(out, dim=-1, keepdim=True)
        else:
            logits = out / temperature
            probas = torch.softmax(logits, dim=-1)
            next_token = torch.multinomial(probas.cpu(), num_samples=1)
            next_token = next_token.to(out.device)
        if eos_token_id is not None and torch.all(next_token == eos_token_id):
            break
        yield next_token
        out = model(next_token, cache=cache)[:, -1]
```

Practical guidance from the book: a temperature of 0.0 means greedy decoding; small nonzero values around 0.3–0.8 add diversity without making outputs erratic; much higher values encourage exploration but hurt reliability on tasks with a single correct answer [1].

> [!warning] Production / technical rigor note
> `torch.multinomial` must run on the same device as the probability tensor, and the book moves sampling to CPU to avoid device-specific nondeterminism and a PyTorch issue observed with large sample counts on CUDA and MPS. Changing device, temperature, or seed still changes sampled completions; report these settings with any evaluation number, because a single sample is not a reproducible benchmark result.

## 4. Nucleus (top-$p$) sampling

Temperature scaling alone can assign non-negligible probability to thousands of low-confidence tokens, producing incoherent continuations [4]. Nucleus sampling, or top-$p$ filtering, truncates the distribution to the smallest set of highest-probability tokens whose cumulative probability mass is at least $p$, then renormalizes [1][4]. Sorting probabilities in descending order as $q_1 \ge q_2 \ge \dots \ge q_V$ with cumulative sums $C_k = \sum_{i=1}^{k} q_i$, the kept set is:

$$k^\star = \min\left\{k \;:\; C_k \ge p\right\}, \qquad \tilde{p}_i = \frac{q_i\,\mathbf{1}[i \le k^\star]}{\sum_{j \le k^\star} q_j}$$

Here $q_i$ is the $i$-th sorted probability, $C_k$ is its cumulative sum, $p \in (0, 1]$ is the nucleus threshold, $k^\star$ is the number of retained tokens, and $\tilde{p}_i$ is the renormalized sampling probability (zero outside the nucleus). Equivalent to the "prefix" rule `(cumsum - sorted_probas) < top_p`, the first token is always kept, and the token that crosses the threshold is included [1].

The code below is the book's `top_p_filter`, which operates on a batch of probability vectors [1]:

```python
def top_p_filter(probas, top_p):
    if top_p is None or top_p >= 1.0:
        return probas
    sorted_probas, sorted_idx = torch.sort(probas, dim=1, descending=True)
    cumprobas = torch.cumsum(sorted_probas, dim=1)
    prefix = cumprobas - sorted_probas
    keep = prefix < top_p
    keep[:, 0] = True
    kept_sorted = torch.where(keep, sorted_probas, torch.zeros_like(sorted_probas))
    filtered = torch.zeros_like(probas).scatter(1, sorted_idx, kept_sorted)
    denom = torch.sum(filtered, dim=1, keepdim=True).clamp_min(1e-12)
    return filtered / denom
```

Worked toy example from the book: ten toy logits `[-0.7, -3.0, 0.1, -1.2, 2.0, -1.0, -0.5, -2.0, 0.3, 1.5]` at $T=1.0$ produce sorted probabilities `[0.4538, 0.2752, 0.0829, 0.0477, 0.0372, 0.0305, 0.0226, 0.0185, 0.0083, 0.0031]` with cumulative sums `[0.4538, 0.7290, 0.8119, 0.8798, 0.9170, 0.9475, 0.9701, 0.9886, 0.9969, 1.0000]`. For $p=0.8$, the naive `cumsum <= p` rule keeps 2 tokens (because 0.8119 exceeds 0.8), whereas the standard prefix rule keeps 3 tokens (the smallest set whose cumulative mass is at least 0.8). Only indices 4, 8, and 9 survive, with renormalized probabilities `[0.5589, 0.1021, 0.3390]` in original vocabulary order [1].

```mermaid
flowchart LR
    A["Next-token logits z"] --> B["Divide by temperature T"]
    B --> C["Softmax → probabilities"]
    C --> D["Sort descending + cumulative sum"]
    D --> E["Keep prefix < top-p (first token forced)"]
    E --> F["Zero out rest + renormalize"]
    F --> G["torch.multinomial → next token"]
```

*Figure 2: The combined temperature-plus-nucleus sampling path for one decoding step. Temperature controls how sharply probability mass concentrates; top-$p$ removes the long tail before sampling so low-confidence tokens cannot be drawn by accident.*

Top-$p$ filtering is inserted between the softmax and multinomial steps of the generation loop, after temperature scaling. Unlike top-$k$ sampling, which keeps a fixed number $k$ of tokens, top-$p$ keeps a variable number that adapts to how peaked the distribution is [1]. Prompt settings around $T=0.5$–$0.9$ and top-$p=0.7$–$0.9$ are reasonable starting points for self-consistency [1].

> [!question]- Think first: With sorted probabilities `[0.45, 0.28, 0.12, 0.10, 0.05]` and top-$p = 0.8$, which tokens are kept by the standard prefix rule, and what are their renormalized probabilities?
> **Solution:** Cumulative sums are `[0.45, 0.73, 0.85, 0.95, 1.00]`, and prefix sums `(cumsum - prob)` are `[0.0, 0.45, 0.73, 0.85, 0.95]`. The condition `prefix < 0.8` keeps the first three tokens (0.0, 0.45, 0.73 are below 0.8; 0.85 is not), and the first token is forced anyway. Their mass is $0.45+0.28+0.12=0.85$, so the renormalized probabilities are approximately `[0.529, 0.329, 0.141]`, zero for the rest.
>
> **Why:** The prefix rule includes the token that crosses the threshold, ensuring the retained mass is at least $p$; naive `cumsum <= p` would have stopped after two tokens, leaving only 0.73 mass.

## 5. Self-consistency voting

Self-consistency sampling combines chain-of-thought prompting with parallel sampling and majority voting [3]. The procedure has three steps [1]:

1. Sample $N$ independent answers to the same prompt with chain-of-thought prompting, temperature $T > 0$, and top-$p$ filtering.
2. Extract each response's final boxed answer with the Chapter 02 extractor.
3. Choose the most frequent extracted answer as the final prediction.

Self-consistency was introduced by Wang et al. to replace greedy decoding of a single chain with marginalization over diverse reasoning paths: different chains that arrive at the same answer provide evidence for it, while one-off wrong chains spread across different wrong answers and lose the vote [3]. The implementation uses Python's `Counter`, supports reproducible per-sample seeding, and returns the full answers, short extracted answers, counts, groups, tied winners, and a final answer that is `None` on a tie [1]:

```python
from collections import Counter

def self_consistency_vote(model, tokenizer, prompt, device,
                          num_samples=10, temperature=0.8, top_p=0.9,
                          max_new_tokens=2048, seed=None):
    full_answers, short_answers = [], []
    for i in range(num_samples):
        if seed is not None:
            torch.manual_seed(seed + i + 1)
        answer = generate_text_stream_concat_flex(
            model=model, tokenizer=tokenizer, prompt=prompt, device=device,
            max_new_tokens=max_new_tokens,
            generate_func=generate_text_top_p_stream_cache,
            temperature=temperature, top_p=top_p,
        )
        short = extract_final_candidate(answer, fallback="number_then_full")
        full_answers.append(answer)
        short_answers.append(short)
    counts = Counter(short_answers)
    groups = {s: [] for s in counts}
    for idx, s in enumerate(short_answers):
        groups[s].append(idx)
    mc = counts.most_common()
    if not mc:
        majority_winners, final_answer = [], None
    else:
        top_freq = mc[0][1]
        majority_winners = [s for s, f in mc if f == top_freq]
        final_answer = mc[0][0] if len(majority_winners) == 1 else None
    return {"full_answers": full_answers, "short_answers": short_answers,
            "counts": dict(counts), "groups": groups,
            "majority_winners": majority_winners, "final_answer": final_answer}
```

On the running $x=83$ problem with five samples and a seed, the book obtains `['83', '22', '54', '83', '61']`; 83 is the unique mode, so the final answer is 83 — the base model that failed with greedy decoding now solves the problem by voting [1]. When combined with the chain-of-thought suffix, all five samples on this easy problem agree on 83.

Two practical improvements are left as exercises in the book [1]. **Tie-breaking:** when two answers share the top frequency, the function returns `None`; a simple rule selects the answer that appears first in the sample list. **Early stopping:** because each sample is an independent call, sampling can stop as soon as more than half of the answers collected agree, saving compute on easy questions. Neither change requires modifying the core voting logic.

```mermaid
flowchart LR
    P["Prompt + 'Explain step by step.'"] --> S1["Sample 1: T=0.8, top-p=0.9 → boxed 83"]
    P --> S2["Sample 2 → boxed 22"]
    P --> S3["Sample 3 → boxed 54"]
    P --> S4["Sample 4 → boxed 83"]
    P --> S5["Sample 5 → boxed 61"]
    S1 --> E["extract_final_candidate per response"]
    S2 --> E
    S3 --> E
    S4 --> E
    S5 --> E
    E --> C["Counter: 83 has count 2"]
    C --> V["final_answer = 83"]
```

*Figure 3: Self-consistency sampling as a three-step loop: sample diversified chain-of-thought responses, extract each final boxed answer with the deterministic Chapter 02 extractor, and select the most frequent answer by majority vote.*

> [!question]- Think first: Why does self-consistency require temperature greater than zero and top-$p$ filtering, and what happens if all long answers look nearly identical?
> **Solution:** Greedy decoding or $T=0$ makes all $N$ samples identical, so majority voting is just a costly repetition of one answer and cannot cancel errors. Nonzero temperature plus top-$p$ creates the diversity the vote needs while filtering nonsense tokens. If long answers are nearly identical, slightly increase temperature or top-$p$; if long answers become incoherent, reduce temperature first.
>
> **Why:** The vote only helps when errors are uncorrelated across samples; diversity explores alternative reasoning paths while the top-$p$ filter keeps each path plausible.

## 6. Compute-accuracy trade-offs on MATH-500

The book evaluates each method on all 500 MATH-500 problems on a CUDA GPU, with temperature and top-$p$ both set to 0.9 for every sampling row [1]. Table 1 reproduces the key results.

| Method | Model | MATH-500 accuracy | Time (min) |
| --- | --- | --- | --- |
| Baseline greedy decoding | Base | 15.2% | 10.1 |
| Baseline greedy decoding | Reasoning | 48.2% | 182.1 |
| Chain-of-thought prompting | Base | 40.6% | 84.5 |
| Temperature + top-$p$ sampling only | Base | 17.8% | 30.7 |
| Top-$p$ + self-consistency ($n=3$) | Base | 29.6% | 97.6 |
| Top-$p$ + self-consistency ($n=5$) | Base | 27.8% | 116.8 |
| Top-$p$ + self-consistency ($n=10$) | Base | 31.6% | 300.4 |
| Top-$p$ + CoT | Base | 33.4% | 129.2 |
| Self-consistency ($n=3$) + top-$p$ + CoT | Base | 42.2% | 211.6 |
| Self-consistency ($n=5$) + top-$p$ + CoT | Base | 48.0% | 452.9 |
| Self-consistency ($n=10$) + top-$p$ + CoT | Base | 52.0% | 862.6 |
| Self-consistency ($n=3$) + top-$p$ + CoT | Reasoning | 55.2% | 544.4 |

*Table 1: MATH-500 accuracy and runtime from the book's Chapter 4 experiments [1]. "Top-p" rows use both temperature scaling and top-$p$ filtering at 0.9; runtime includes generation only and grows with output length and the number of sampled chains.*

Four conclusions follow from the table [1]. First, chain-of-thought prompting is the single largest prompt-only gain for the base model, nearly tripling accuracy from 15.2% to 40.6%, at roughly 8× the runtime. Second, temperature and top-$p$ sampling alone barely help (15.2% to 17.8%) because sampling only changes diversity, not the model's knowledge; the runtime increase comes from occasionally longer outputs. Third, self-consistency without chain-of-thought sampling is modest (up to 31.6% at $n=10$) because the short reasoning paths are less informative. Fourth, chain-of-thought plus self-consistency scales accuracy to 52.0% for the base model with $n=10$, and adding self-consistency to the official reasoning variant raises it from 48.2% to 55.2%.

The trade-off is steep: moving from $n=3$ to $n=10$ on CoT self-consistency adds 9.8 percentage points (52.0% from 42.2%) but multiplies runtime roughly fourfold to 862.6 minutes. Note also that plain sampling slightly degrades CoT (33.4% vs 40.6%), showing that filtering and voting must be tuned together rather than assuming any randomness helps. Parallel sampling across multiple GPUs reduces wall-clock time but not total compute. Self-consistency also depends on extracting a short final answer for voting, which limits it on tasks without a compact verifiable answer — the motivation for the next chapter's self-refinement method [1].

> [!warning] Production / technical rigor note
> Self-consistency accuracy is not guaranteed to increase monotonically with sample count; the book's base run peaks around $n=10$ while intermediate settings fluctuate, and with small numbers of samples the difference between 29.6% and 31.6% is within thousands-scale sampling noise on 500 problems. Choose sample count by measured accuracy per unit cost on a validation split, use early stopping for easy items, and report both accuracy and total tokens or GPU-minutes.

The table isolates the contribution of each mechanism; the contrast between sampling-only and prompting-plus-sampling is the key diagnostic.

> [!question]- Think first: Why does temperature plus top-$p$ sampling alone (17.8%) fall far short of chain-of-thought prompting (40.6%), even though both are inference-time techniques?
> **Solution:** Sampling changes which tokens are drawn from the model's existing next-token distribution but does not make the model produce intermediate reasoning steps; a wrong short answer sampled from the same distribution remains mostly wrong. Chain-of-thought prompting lengthens the computed trace, giving the model more sequential computation steps in which to derive the answer.
>
> **Why:** Diversity without informative per-sample reasoning mostly yields varied wrong answers; the voting gain in self-consistency depends on each sampled chain having a meaningful chance of being correct.

## Key takeaways

- Inference-time scaling spends extra computation at answer time without updating weights; training-time scaling updates weights, and strong reasoning models combine both [1][6].
- Chain-of-thought prompting appends a short instruction such as "Explain step by step" so the model writes intermediate steps; it boosted Qwen3 0.6B base accuracy on MATH-500 from 15.2% to 40.6% but increased runtime to 84.5 minutes [1][2].
- Chain-of-thought prompting is not universally beneficial: it can hurt simple problems through overthinking and offers little to an already-trained reasoning variant [1].
- Temperature scaling divides logits by $T$ before softmax: $T<1$ sharpens toward greedy decoding, $T>1$ flattens toward uniform, and $T=0$ is argmax [1].
- Nucleus top-$p$ sampling keeps the smallest prefix of sorted probabilities whose cumulative mass reaches $p$, forces the first token, and renormalizes; it prevents sampling low-confidence tail tokens [1][4].
- Self-consistency samples $N$ diversified chain-of-thought answers, extracts each final answer, and chooses the most frequent; it requires $T>0$ with top-$p$ and handles ties explicitly [1][3].
- On MATH-500, self-consistency ($n=10$) + top-$p$ + CoT reached 52.0% for the base model at 862.6 minutes, while using it on the reasoning variant reached 55.2% at 544.4 minutes [1].
- Self-consistency needs a short extractable final answer; tasks without numeric or boxed answers motivate self-refinement and log-probability scoring in the next chapter.

## Chapter exam

Pass bar: reproduce every answer below with notes and AI closed; any missed item means repeating the corresponding cold drill from the [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

A base model answers the $x=83$ problem with `\boxed{20}` under greedy decoding, then solves it correctly after "Explain step by step." Explain the mechanism of the improvement and one reason the instruction can hurt on another problem.

> [!success]- Show solution
> **Answer:** The suffix elicits intermediate equations, giving the transformer more sequential tokens to carry out the algebra and aligning with worked-solution formats in training data; the chain makes the correct answer more likely without adding knowledge. On a simple problem, the extra chain can introduce arithmetic or interpretation errors that a direct answer would avoid ("overthinking"), lowering accuracy.
>
> **Why:** Chain-of-thought changes the conditioning context and the number of computation steps, not the model's weights or knowledge; its benefit depends on problem difficulty and whether the model's chain is more reliable than its direct guess.

### Question 2

Compute the softmax probabilities for logits $[2.0, 1.0, 0.0]$ at $T=0.5$ and $T=2.0$, and explain the limiting behavior as $T\to 0^+$ and $T\to\infty$.

> [!success]- Show solution
> **Answer:** At $T=0.5$, scaled logits are $[4, 2, 0]$; exponentials $[54.598, 7.389, 1]$; sum $62.987$; probabilities $[0.8668, 0.1173, 0.0159]$. At $T=2.0$, scaled logits are $[1.0, 0.5, 0.0]$; exponentials $[2.7183, 1.6487, 1]$; sum $5.3670$; probabilities $[0.5065, 0.3072, 0.1863]$. As $T\to 0^+$, scaled logit differences explode and all mass concentrates on the maximum token (greedy). As $T\to\infty$, scaled logits approach zero and probabilities approach $[1/3, 1/3, 1/3]$.
>
> **Why:** Dividing by temperature multiplies logit gaps by $1/T$; softmax is monotonic in logit ordering, so the argmax never changes while the concentration around it does.

### Question 3

Given sorted probabilities `[0.45, 0.28, 0.12, 0.10, 0.05]` and top-$p = 0.8$, compute the kept set and renormalized distribution under the standard prefix rule. Then contrast with naive `cumsum <= p`.

> [!success]- Show solution
> **Answer:** Cumulative sums are `[0.45, 0.73, 0.85, 0.95, 1.00]`; prefix sums `cumsum - sorted_probas` are `[0.0, 0.45, 0.73, 0.85, 0.95]`. The mask `prefix < 0.8` keeps the first three tokens, and the first token is forced. Kept mass is $0.45+0.28+0.12=0.85$; renormalized probabilities are `[0.5294, 0.3294, 0.1412, 0, 0]`. Naive `cumsum <= 0.8` would keep only `[0.45, 0.28]` with mass 0.73, excluding the token that crosses the threshold.
>
> **Why:** The top-$p$ definition requires the smallest set whose cumulative probability is at least $p$; the prefix rule includes the crossing token and then restores original order before sampling.

### Question 4

Why is greedy decoding incompatible with self-consistency voting, and why does top-$p$ filtering matter for the quality of each sample?

> [!success]- Show solution
> **Answer:** Greedy decoding ($T=0$) deterministically picks the argmax token at every step, so all $N$ samples are identical and the vote adds no information while multiplying cost. Temperature $T>0$ with multinomial sampling produces diverse chains. Top-$p$ filtering removes the low-probability tail so that diversification does not devolve into unrelated nonsense tokens; each retained sample remains plausible while still differing in reasoning path.
>
> **Why:** Self-consistency depends on independent errors across samples; diversity comes from stochastic sampling, and plausibility comes from truncating the tail of the distribution before sampling.

### Question 5

Five samples for a math problem produce `[13, 15, 13, 15, 16]`. What does the book's `self_consistency_vote` return as `final_answer`, and how would you implement the exercise's tie-breaking rule without modifying the function?

> [!success]- Show solution
> **Answer:** Counts are `{13: 2, 15: 2, 16: 1}`; the top frequency is 2 with winners `[13, 15]`, so the function returns `final_answer = None`. To tie-break by first appearance, use the returned `short_answers` list and choose the first answer whose count equals the maximum count: iterate over `short_answers`, keep the first element `s` with `counts[s] == max(counts.values())`, which yields `13`.
>
> **Why:** The function intentionally exposes `counts`, `groups`, `majority_winners`, and `short_answers` so callers can apply their own deterministic tie policy without altering the core sampling routine.

### Question 6

From the MATH-500 table, compare chain-of-thought prompting alone (base model) with temperature/top-$p$ sampling alone (base model), and explain the difference in accuracy and runtime.

> [!success]- Show solution
> **Answer:** CoT prompting reaches 40.6% in 84.5 minutes; temperature plus top-$p$ alone reaches 17.8% in 30.7 minutes; the greedy baseline is 15.2% in 10.1 minutes. CoT improves accuracy by more than 25 points because it elicits intermediate reasoning steps, at the cost of longer outputs and more forward passes. Sampling alone barely moves accuracy because it only adds diversity; the extra time relative to greedy comes from some sampled chains generating longer responses, not from reasoning improvement.
>
> **Why:** The accuracy gain comes from changing the model's generated computation (longer chains), not from randomness itself; runtime scales with generated tokens and number of samples.

### Question 7

Why does combining chain-of-thought prompting with self-consistency improve over plain CoT, and why is plain top-$p$ sampling with CoT (33.4%) worse than deterministic CoT (40.6%) in the book's run?

> [!success]- Show solution
> **Answer:** Self-consistency aggregates diverse chains by majority vote, and errors in individual chains tend to disagree while correct answers recur, pushing accuracy from 40.6% to 52.0% at $n=10$. Plain top-$p$ sampling with CoT removes the vote and evaluates one randomly sampled chain per problem; if the temperature/top-$p$ setting occasionally produces a lower-quality or truncated chain, there is no aggregation step to recover the majority answer, so accuracy can fall below deterministic greedy CoT.
>
> **Why:** Voting converts diversity into an error-cancellation benefit; without aggregation, diversity is simply noise injected into a single evaluated response.

### Question 8

Design the early-stopping rule suggested by the book for self-consistency and explain how it reduces compute while preserving the majority-vote guarantee.

> [!success]- Show solution
> **Answer:** After each newly collected short answer, let $n$ be the number of samples so far, $n_{\max}$ the desired sample count, and $c_{\max}$ the highest count for any answer. If $c_{\max} > n/2$, stop early and return that answer as the unique majority. Otherwise continue until $n_{\max}$ and apply the usual vote (including tie handling). If a strict majority exists among $n < n_{\max}$ samples, adding at most $n_{\max} - n$ more samples cannot give any other answer a higher count than $c_{\max}$ when the margin is large enough, and the rule guarantees a unique majority; accuracy per compute improves on problems where answers agree quickly.
>
> **Why:** Once more than half of all collected samples agree, no remaining split can overtake that answer without those two groups combining, which the strict-majority threshold prevents at the stopping point; easy questions thus need fewer samples, while hard questions still use the full budget.

## References

[1] **Sebastian Raschka (2026).** *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. Primary textbook, Chapter 4: inference-time scaling, chain-of-thought prompting, temperature scaling, top-$p$ filtering, self-consistency voting, and MATH-500 trade-off results.

[2] **Jason Wei, Xuezhi Wang, Dale Schuurmans et al. (2022).** *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models.* arXiv:2201.11903. https://arxiv.org/abs/2201.11903 — Shows that prompting models to produce intermediate reasoning steps improves performance on arithmetic, commonsense, and symbolic reasoning tasks.

[3] **Xuezhi Wang, Jason Wei, Dale Schuurmans et al. (2022).** *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. https://arxiv.org/abs/2203.11171 — Introduces self-consistency, sampling diverse chain-of-thought paths and selecting the most frequent final answer.

[4] **Ari Holtzman, Jan Buys, Li Du et al. (2019).** *The Curious Case of Neural Text Degeneration.* arXiv:1904.09751. https://arxiv.org/abs/1904.09751 — Introduces nucleus (top-$p$) sampling and analyzes the degeneracy of likelihood-maximizing decoding.

[5] **Dan Hendrycks, Collin Burns, Saurav Kadavath et al. (2021).** *Measuring Mathematical Problem Solving With the MATH Dataset.* arXiv:2103.03874. https://arxiv.org/abs/2103.03874 — Introduces the MATH dataset of competition mathematics problems from which MATH-500 is drawn.

[6] **Charlie Snell, Jaehoon Lee, Kelvin Xu et al. (2024).** *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters.* arXiv:2408.03314. https://arxiv.org/abs/2408.03314 — Analyzes optimal allocation of inference-time compute and compares test-time scaling against parameter scaling.

[7] **Tom B. Brown, Benjamin Mann, Nick Ryder et al. (2020).** *Language Models are Few-Shot Learners.* arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — Establishes large-scale few-shot prompting and chain-of-thought exemplars as in-context learning behavior.

**Next chapter:** Continue to [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/02_Self_Refinement_And_Log_Probability_Scoring|02 — Self-refinement and log-probability scoring]] to rank candidate answers by sequence confidence and iteratively improve a response.
