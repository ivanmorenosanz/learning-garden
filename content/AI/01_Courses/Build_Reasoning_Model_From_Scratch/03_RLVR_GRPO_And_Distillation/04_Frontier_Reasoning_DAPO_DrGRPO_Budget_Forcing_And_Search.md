---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026), Chapter 8.9–8.10 (pp. 326–329) and Appendices F–G (pp. 402–432)"
  - "Yu, Q., Zhang, Z., Zhu, R., et al. (2025). DAPO: An Open-Source LLM Reinforcement Learning System at Scale. arXiv:2503.14476."
  - "Liu, Z., Chen, C., Li, W., et al. (2025). Understanding R1-Zero-Like Training: A Critical Perspective. arXiv:2503.20783."
  - "Muennighoff, N., Yang, Z., Shi, W., et al. (2025). s1: Simple test-time scaling. arXiv:2501.19393."
  - "Shao, Z., Wang, P., Zhu, Q., et al. (2024). DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models. arXiv:2402.03300."
  - "DeepSeek-AI, Guo, D., Yang, D., et al. (2025). DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning. arXiv:2501.12948."
  - "Schulman, J., Wolski, F., Dhariwal, P., et al. (2017). Proximal Policy Optimization Algorithms. arXiv:1707.06347."
  - "Lightman, H., Kosaraju, V., Burda, Y., et al. (2023). Let's Verify Step by Step. arXiv:2305.20050."
  - "Snell, C., Lee, J., Xu, K., et al. (2024). Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters. arXiv:2408.03314."
  - "Yao, S., Yu, D., Zhao, J., et al. (2023). Tree of Thoughts: Deliberate Problem Solving with Large Language Models. arXiv:2305.10601."
  - "Zheng, L., Chiang, W.-L., Sheng, Y., et al. (2023). Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena. arXiv:2306.05685."
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch — course index]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/03_Distilling_Reasoning_Models_And_Batched_Inference|03 — Distilling reasoning models and batched inference]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards|02 — Improving GRPO: clipping, KL, and format rewards]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-judge and human calibration]]"
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
tags:
  - ai
  - reasoning-models
  - rlvr
  - dapo
  - dr-grpo
  - budget-forcing
  - process-reward-models
  - tree-search
  - evaluation
created: 2026-12-24
updated: 2026-12-24
---

# 04 — Frontier reasoning: DAPO, Dr. GRPO, budget forcing, and search

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|03 — RLVR, GRPO, and distillation]] · Prev: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/03_Distilling_Reasoning_Models_And_Batched_Inference|03 — Distilling reasoning models and batched inference]] · Next: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen) (Stage 4)]]

> [!abstract] Abstract
> Chapter 7 built a working GRPO loop, but the 2025 reasoning literature identified objective-level biases and sample-efficiency limits in that baseline. This chapter synthesizes the four most consequential post-DeepSeek-R1 advances: DAPO's clip-higher importance ratio, dynamic sampling of non-degenerate groups, token-level policy-gradient loss, and overlong reward shaping [2]; Dr. GRPO's removal of response-length and group-standard-deviation normalization biases [3]; s1's supervised test-time scaling with "Wait" budget forcing [4]; and the compute-optimal allocation of test-time compute across best-of-N, process-reward-guided search, and tree search [7][8][9]. It closes the book's arc with Appendix F's evaluation taxonomy — multiple choice, verifiers, leaderboards, and LLM judges — and Appendix G's Chainlit single-turn and multi-turn chat interfaces, then points toward production AI engineering in Stage 4 [1].

**In one sentence:** Frontier reasoning improves GRPO by fixing its length and variance biases, adding asymmetric clipping and dynamic sampling, and spending test-time compute deliberately through budget forcing and search rather than treating sample count as the only knob.

**If you remember only one thing:** Every 2025 frontier method is a modification of the same three levers — the policy-gradient objective, the reward/verifier signal, and the inference-time compute budget — and each must be judged by a calibrated evaluation harness rather than by a single benchmark number.

> [!info] New to frontier reasoning methods?
> Think of a student practicing exam problems with a coach. Vanilla GRPO rewards right answers and penalizes wrong ones within a group, but it accidentally rewards terse answers differently from long ones, amplifies easy questions with tiny score spreads, and wastes practice on questions everyone already gets right. DAPO changes the drill rules: it lets low-probability good ideas improve faster, skips all-correct or all-wrong questions, weights every written step fairly, and gently penalizes overly long essays. Dr. GRPO removes the unfair weighting entirely. s1 instead gives the student more scratch paper at exam time, writing "Wait" when the page ends, while tree search explores multiple branches before choosing one.

```mermaid
flowchart TB
    BASE["Vanilla GRPO: group advantage, clipped ratio, KL"] --> DAPO["DAPO: clip-higher, dynamic sampling, token-level loss, overlong shaping, no KL"]
    BASE --> DR["Dr. GRPO: remove length division and std normalization"]
    BASE --> SFT["s1: 1,000 curated traces + SFT, then budget forcing at test time"]
    SFT --> BUDGET["Budget forcing: inject Wait to extend, force end-of-thinking to stop"]
    BASE --> SEARCH["Test-time search: best-of-N, beam, lookahead, Tree of Thoughts"]
    SEARCH --> PRM["Process reward models vs outcome verifiers"]
    DAPO --> EVAL["Evaluation: multiple choice, verifiers, leaderboards, LLM judges"]
    DR --> EVAL
    BUDGET --> EVAL
    PRM --> EVAL
    EVAL --> UI["Chainlit single-turn and multi-turn chat UI"]
    UI --> NEXT["Stage 4: AI Engineering (Chip Huyen)"]
```

*Figure 1: The frontier reasoning map. DAPO and Dr. GRPO revise the GRPO training objective; s1 and search revise test-time compute allocation; process reward models supply denser signals for search; and Appendix F/G evaluation and chat interfaces close the loop from trained model to usable product.*

## 1. What vanilla GRPO leaves on the table

In GRPO, a prompt is sampled into a group of $G$ rollouts with verifiable rewards $r_1, \dots, r_G$, group-normalized advantages are computed, and the clipped policy-gradient objective [12] is optimized against a reference policy with a KL penalty [1][5][6]. The book's Chapter 7 implementation already adds clipped importance ratios, a KL term, and an explicit `think` format reward [1]. Three structural problems remain in the plain objective.

First, the group-relative advantage $A_i = (r_i - \mu_r) / (\sigma_r + \epsilon)$ divides by the within-group standard deviation, so a question where all rollouts get the same reward has zero advantage and produces no gradient, while a question with tiny reward variance can be amplified disproportionately [3]. Second, many standard implementations average token losses per response ($1/|o_i|$) and then across responses, which treats a 50-token solution and a 5,000-token solution as equal weight and introduces length-dependent gradient bias [3]. Third, the policy-gradient estimator treats upward and downward probability changes symmetrically with a single clip parameter $\epsilon$, which can suppress low-probability tokens that are essential for exploration and entropy maintenance [2].

*Table 1: Objective-level differences between original GRPO, DAPO, and Dr. GRPO.*

| Design choice | Original GRPO | DAPO | Dr. GRPO |
| --- | --- | --- | --- |
| Advantage normalization | Group mean and standard deviation | Group mean and standard deviation | Group mean only; no std division |
| Loss normalization | Per-response $1/\lvert o_i\rvert$ average, then group mean | Token-level: divide by total tokens across batch | Remove per-response length division; token-level averaging |
| Clipping | Symmetric $1 \pm \epsilon$ | Asymmetric clip-higher: $1 - \epsilon_{\text{low}}$ to $1 + \epsilon_{\text{high}}$ | Standard asymmetric safety clip; focus on normalization |
| Zero-variance groups | Produce zero gradient but consume batch slots | Dynamic sampling filters all-correct and all-wrong prompts | Retained as is; bias analysis focuses on weighting |
| KL penalty | Optional term against reference | Removed | Minimized or excluded in minimal recipe |
| Long-response handling | None | Soft overlong reward shaping | Length bias removed from gradient weighting |
| Reported evidence | DeepSeekMath/DeepSeek-R1 recipe | Qwen2.5-32B base reaches 50 on AIME 2024 in 50 steps, beating R1-Zero-Qwen-32B's 47 [2] | Identifies and removes length and std biases in R1-Zero-like training [3] |

### 1.1 Worked numerical illustration of the two biases

Suppose one prompt has four rollouts with rewards $[1, 0, 0, 0]$, giving mean $\mu_r = 0.25$ and sample standard deviation $\sigma_r \approx 0.5$. Under GRPO the advantages are approximately $[+1.5, -0.5, -0.5, -0.5]$; under Dr. GRPO they are $[+0.75, -0.25, -0.25, -0.25]$ — the same ranking and zero-sum property, but no inflation from a small standard deviation. Now consider two responses: a correct 100-token answer and a wrong 1,000-token answer. Original GRPO weights the wrong answer's token gradients by $1/1000$ and the correct answer's by $1/100$, so per token the short correct response receives 10× more weight; with token-level normalization each token receives equal weight determined by its group advantage, while Dr. GRPO removes the per-response divisor so the objective no longer depends on response length at all [2][3].

**Bad:** treating the difference between GRPO and Dr. GRPO as only a minor learning-rate change; the normalization choice changes the effective gradient weight of every token and question.

**Good:** writing down the exact loss normalization and advantage formula, logging per-prompt reward mean and std, and comparing objective variants on a fixed seed and data split [1][3].

> [!question]- Think first: A group has rewards $[1, 1, 1, 1]$. What is the gradient under original GRPO, DAPO, and Dr. GRPO? How does DAPO avoid wasting this prompt?
> **Solution:** All three compute zero advantage because every reward equals the group mean, so the policy gradient is zero (the standard-deviation denominator is also zero in GRPO and DAPO). DAPO avoids wasting the prompt with dynamic sampling: it filters out prompts whose rollouts are all correct or all wrong and continues sampling until it has a batch of prompts with non-zero reward variance, so every training token comes from a group that actually discriminates between outcomes [2].

## 2. DAPO: four fixes for scalable RLVR

DAPO (Decoupled Clip and Dynamic sAmpling Policy Optimization) is an open-source LLM reinforcement learning system built on a Qwen2.5-32B base model [2]. Its recipe combines four techniques that target different failure modes of GRPO: clip-higher for exploration and entropy, dynamic sampling for training efficiency, token-level policy-gradient loss for response-length fairness, and overlong reward shaping for length control [2].

### 2.1 Clip-higher: asymmetric clipping to protect exploration

The DAPO clipped objective replaces the symmetric interval $[1-\epsilon, 1+\epsilon]$ with $[1-\epsilon_{\text{low}}, 1+\epsilon_{\text{high}}]$ where $\epsilon_{\text{high}} > \epsilon_{\text{low}}$ (the paper's setting uses $0.28$ for the upper bound and $0.2$ for the lower bound) [2]:

$$\mathcal{J}_{\text{DAPO}}(\theta) = \mathbb{E}\left[\frac{1}{\sum_{i=1}^{G} |o_i|} \sum_{i=1}^{G} \sum_{t=1}^{|o_i|} \min\!\left(\rho_{i,t} A_i,\ \operatorname{clip}\!\left(\rho_{i,t}, 1-\epsilon_{\text{low}}, 1+\epsilon_{\text{high}}\right) A_i\right)\right]$$

Here $o_i$ is the $i$-th rollout of length $|o_i|$, $\rho_{i,t} = \pi_\theta(o_{i,t} \mid q, o_{i,<t}) / \pi_{\theta_{\text{old}}}(o_{i,t} \mid q, o_{i,<t})$ is the token-level importance ratio, $A_i$ is the group-relative advantage, and the expectation is over prompts [2]. The upper bound controls how much the probability of a token can increase in one update; allowing a larger upper than lower bound lets low-probability tokens that happen to be useful rise faster, which fights entropy collapse [2]. The paper notes that a symmetric clip keeps the upper and lower bounds coupled and limits the entropy of the policy as training proceeds [2].

### 2.2 Dynamic sampling: remove zero-advantage prompts

Dynamic sampling oversamples candidate prompts, evaluates their $G$ rollouts, and discards any prompt whose rewards are all identical (accuracy 1 or 0). Formally the batch keeps only prompts satisfying:

$$0 < \sum_{i=1}^{G} r_i < G$$

Here $r_i \in \{0, 1\}$ is the verifiable reward of rollout $i$ and $G$ is the rollout group size [2]. The filter conditions on prompts being neither too easy nor too hard at the current policy, keeps the effective batch size constant, and removes the wasted compute and gradient noise of zero-variance groups [2]. This is conceptually related to curriculum and difficulty filtering, but implemented online inside the rollout loop rather than as a static dataset filter.

### 2.3 Token-level policy-gradient loss

Original GRPO averages each response's token losses by $1/|o_i|$ and then averages across responses, which gives short and long responses equal total weight regardless of token count. DAPO normalizes by the total number of tokens in the batch, $\sum_i |o_i|$ as shown in the objective above, so every token from every rollout contributes with equal weight [2]. The DAPO report observes that sample-level normalization leads to long-chain-of-thought responses contributing progressively less per token and hurts training, whereas token-level loss gives each token the same learning signal regardless of which sequence it belongs to [2]. This differs subtly from Dr. GRPO: DAPO keeps a well-defined batch-level token mean, while Dr. GRPO removes the per-response length divisor and the standard-deviation divisor to eliminate both length and difficulty biases [2][3].

### 2.4 Overlong reward shaping

To prevent the policy from gaming length or emitting truncated rambles, DAPO adds a soft length penalty to the reward as a response approaches the maximum generation length [2]:

$$R_{\text{overlong}}(L) = \begin{cases} 0 & L \le L_{\max} - L_{\text{cache}} \\ \dfrac{(L_{\max} - L_{\text{cache}}) - L}{L_{\text{cache}}} & L_{\max} - L_{\text{cache}} < L < L_{\max} \\ -1 & L \ge L_{\max} \end{cases}$$

Here $L$ is the response token length, $L_{\max}$ is the generation cap, and $L_{\text{cache}}$ is the soft penalty window width; the shaped reward $\tilde{r}_i = r_i + \beta_{\text{len}} R_{\text{overlong}}(|o_i|)$ is injected into the group advantage [2]. This is a soft mechanism: responses that end just before the cap lose a little reward, and only truly truncated responses receive the full penalty. Combined with dynamic sampling, the model is discouraged from padding traces to hit length caps while still rewarded for genuinely long reasoning when it solves hard problems.

### 2.5 Runnable toy comparison

The snippet below contrasts original GRPO loss, DAPO token-level loss, and Dr. GRPO weighting on one tiny group with different response lengths. The rollout rewards again are $[1, 0, 0, 0]$ with lengths $[4, 10, 2, 8]$, and all importance ratios are set to 1 for illustration.

```python
import torch

rewards = torch.tensor([1.0, 0.0, 0.0, 0.0])
lengths = torch.tensor([4, 10, 2, 8])
# Suppose every token has ratio rho = 1.0 and per-token "raw loss" = -A_i for simplicity.
mean_r = rewards.mean()
std_r = rewards.std(unbiased=True) + 1e-6   # sample std = 0.5, matching the worked example

# Original GRPO: (r - mean)/std advantage, mean over tokens per response, mean over G.
adv_grpo = (rewards - mean_r) / std_r
loss_grpo = (-adv_grpo).mean()   # each response weighted equally

# DAPO: identical advantage here (plus clip-higher in the real loop), but token-level mean.
adv_dapo = (rewards - mean_r) / std_r
loss_dapo = (-adv_dapo * lengths).sum() / lengths.sum()

# Dr. GRPO: no std division and no per-response length normalization.
adv_dr = rewards - mean_r
loss_dr = (-adv_dr * lengths).sum() / lengths.sum()   # difference is advantage scale

print("GRPO per-response mean:", loss_grpo.item())
print("DAPO token-level mean:  ", loss_dapo.item())
print("Dr. GRPO token-level:   ", loss_dr.item())
print("advantage GRPO:", adv_grpo.tolist())
print("advantage Dr.  :", adv_dr.tolist())
```

The point is mechanical: normalization decides which tokens get louder gradients. In a real implementation the importance ratio and clipping are applied per token before reducing, and the signs follow the maximization objective in the equation above.

> [!warning] Production / technical rigor note
> DAPO's paper removed the KL penalty and used a rule-based outcome reward; that works for competition math with a trustworthy verifier but is not automatically safe for open-ended coding or agentic tasks where reward hacking is easier. Clip-higher preserves entropy only when the rollout policy matches the reward distribution; if the verifier has bugs, a higher upward clipping bound can accelerate exploitation of those bugs. Dr. GRPO's removal of the standard-deviation term changes the effective learning rate across questions of different difficulty, so re-tune the optimizer and monitor gradient norms when switching objectives [1][2][3].

With those caveats in mind, consider how the clip range itself shapes exploration.

> [!question]- Think first: Why does DAPO use $\epsilon_{\text{high}} = 0.28 > \epsilon_{\text{low}} = 0.2$ rather than a symmetric $0.2/0.2$ clip? What observable training signal should improve if it works?
> **Solution:** The upper ratio bound controls how much a token's probability can increase in one update. Low-probability tokens that are needed for exploration have small ratios and are rarely pushed up if the upper bound is tight; a looser upper bound lets them grow, preserving policy entropy and avoiding collapse to a few high-probability tokens. The observable signals are slower entropy decline, higher clip fraction on the low-probability side, and better held-out accuracy at equal training steps [2].

## 3. Dr. GRPO: removing length and difficulty bias

Liu et al. (2025) analyze R1-Zero-like training with GRPO and identify two biases in the standard objective [3]. The first is a **length bias** from the per-response token-averaging term $1/|o_i|$. Because a wrong answer's negative advantage is divided by its length, the objective implicitly favors shorter wrong answers or longer correct answers in gradient magnitude, and under length-unconstrained training this can systematically inflate response length [3]. The second is a **question-level difficulty bias** from dividing the advantage by the group standard deviation $\sigma_r$: questions whose rollouts happen to have small reward variance are scaled up, and questions with high variance are scaled down, so the objective weights questions by an accidental property of their reward sample rather than by their value for learning [3].

Dr. GRPO removes both: it computes the advantage using the group mean as the baseline without dividing by the standard deviation, and it removes the per-response length normalization from the loss so the gradient is not averaged by response length [3]. In a minimal R1-Zero-like recipe this yields a simpler, more stable objective that does not require a reference model or a length penalty to behave, and the authors show that careful bias removal matters more than a complicated training recipe [3]. The practical lesson for the tiny Qwen3 0.6B loop in this course is to treat normalization as a first-class hyperparameter: change advantage scaling and length normalization deliberately, and log response length, per-group reward mean and standard deviation, and gradient norm alongside validation accuracy.

## 4. s1: supervised test-time scaling and budget forcing

While DAPO and Dr. GRPO improve training-time RL, s1 asks whether reinforcement learning is needed at all to obtain strong test-time scaling [4]. The s1 method fine-tunes an instruction model on a carefully selected set of only 1,000 questions paired with reasoning traces generated by a stronger model, then applies a test-time control mechanism called **budget forcing** to trade accuracy against thinking length [4]. The paper reports training s1-32B on 16 H100 GPUs in 26 minutes and shows that budget forcing lets the model exceed o1-preview by up to 27% on competition math benchmarks at high thinking budgets [4].

### 4.1 Budget forcing: two operations

Budget forcing treats the end-of-thinking delimiter as a controllable token rather than something the model decides autonomously [4]. There are two operations:

1. **Forcing continuation (extend the budget):** set a maximum number of thinking tokens $B$; if the model emits its end-of-thinking delimiter before reaching $B$, suppress that token and append the word `"Wait"` to the context, forcing the model to keep thinking. Repeat until the budget is reached or the model naturally finishes [4]. This is the mechanism that lets a fixed model spend more test-time compute and often improves accuracy on hard problems [4].
2. **Forcing early exit (truncate the budget):** cut the thinking trace at a chosen token budget and append the end-of-thinking delimiter followed by `"Final Answer:"`, forcing the model to produce an answer immediately [4]. This yields a controllable accuracy-latency curve and reduces unnecessary test-time compute on easier prompts [4].

*Table 2: Budget-forcing operations and their effect on the test-time compute trajectory.*

| Operation | Trigger | Mechanism | Effect on accuracy and latency |
| --- | --- | --- | --- |
| Continue at budget | End-of-thinking token emitted before budget $B$ | Suppress delimiter, append `"Wait"` | Extends reasoning; may improve hard-problem accuracy at higher token cost |
| Force early exit | Chosen token budget reached | Truncate thinking, append end-of-thinking delimiter and `"Final Answer:"` | Cuts latency and token cost; may lose accuracy on hard problems |
| No forcing | Model emits delimiter naturally | Standard generation | Model controls its own length; budget uncontrolled |

Budget forcing is a prompt-level intervention on a model that has already learned to think in delimited traces; it does not change weights. It contrasts with s1's training half, which is plain supervised fine-tuning on curated reasoning traces rather than RLVR [4]. For Qwen3 reasoning models, the same idea maps onto the `think` delimiter and generation budget in the chat template [1][2]. Budget forcing is also a clear demonstration of the book's Chapter 8.9 point about inference-time optimization: the surrounding system decides when to allocate more reasoning budget and when to stop early [1].

```python
# Runnable toy budget-forcing loop with a deterministic stub model.
VOCAB = {"wait": 1, "end_think": 2, "final": 3, "step": 4, "answer": 5}
EOS_THINK, WAIT = VOCAB["end_think"], VOCAB["wait"]

def encode(text):
    return [VOCAB[w] for w in text.split()]

def decode(ids):
    inv = {v: k for k, v in VOCAB.items()}
    return " ".join(inv[i] for i in ids)

def toy_next_token(context, step):
    """A stub LM: emits a few reasoning steps, then end-of-thinking, then answer."""
    n_steps = sum(1 for t in context if t == VOCAB["step"])
    if any(t == VOCAB["final"] for t in context):
        return VOCAB["answer"]
    if n_steps < 4:
        return VOCAB["step"]
    return EOS_THINK

def budget_forced_generate(max_think_tokens=6, extend_budget=6, force_exit_after=None):
    context, think_tokens, delimiters = [], 0, 0
    while True:
        token = toy_next_token(context, think_tokens)
        if token == EOS_THINK:
            if force_exit_after is not None and think_tokens >= force_exit_after:
                context.append(token)
                context.extend(encode("final"))
                delimiters += 1
                break
            if think_tokens < extend_budget:
                # Suppress the delimiter (do not append it) and inject "wait".
                context.extend(encode("wait"))
                think_tokens += 1
                continue
            context.append(token)
            delimiters += 1
            break
        context.append(token)
        think_tokens += 1
        if think_tokens >= max_think_tokens:
            context.extend(encode("end_think final"))
            delimiters += 1
            break
    return context, decode(context), think_tokens, delimiters

# 1) Natural: model ends after 4 steps; budget 6 injects two Wait tokens.
ctx, text, used, dels = budget_forced_generate(max_think_tokens=6, extend_budget=6)
print("extended:", used, text)
# 2) Forced early exit at the first delimiter (after 4 thinking steps).
ctx2, text2, used2, dels2 = budget_forced_generate(max_think_tokens=6,
                                                    extend_budget=6, force_exit_after=2)
print("early exit:", used2, text2)
```

In practice `toy_next_token` is replaced by the model's streaming call with a real tokenizer, and token counting must match the tokenizer's treatment of the delimiter and `"Wait"` tokens [4]. The important engineering detail is that suppressing the delimiter is a logits-level operation (masking the delimiter token id) or a context edit; simply appending `"Wait"` after a delimiter that remains in context does not force continuation.

> [!question]- Think first: A model under budget forcing with a high budget answers hard problems more accurately but the average response becomes five times longer. How should a serving system decide per prompt whether to use a high budget, a low budget, or no budget?
> **Solution:** Use a difficulty and latent-verification policy: first generate with a small budget and check a cheap verifier or self-consistency signal; escalate to a higher budget or "Wait" continuation only when the answer is wrong, inconsistent, or the problem has features associated with high difficulty; force early exit on easy prompts. Snell et al. (2024) show that the optimal test-time compute strategy depends on prompt difficulty, so a uniform budget wastes compute on easy prompts and under-serves hard ones [8].

## 5. Process reward models versus outcome verifiers

Outcome verifiers grade only the final answer, as this course's `\boxed{...}` SymPy verifier does [1]. Process reward models (PRMs) instead assign a score to each intermediate reasoning step [7]. Lightman et al. (2023) collected step-level human labels at scale (PRM800K) and showed that process supervision can outperform outcome supervision for reranking math solutions, reporting a substantial gain on a representative MATH subset (about 78% versus 72% under best-of-N reranking) [7]. The intuition is that final-answer supervision credits or punishes an entire trace, including lucky guesses and subtly wrong steps that happen to reach the right answer, while step-level supervision locates the first error.

PRMs are attractive for search because they can score partial trajectories and prune branches early. Their costs are equally concrete: step-level labels are expensive and subjective, PRM training is an extra supervised pipeline, and a PRM can be gamed by verbose or stylistically plausible steps. For verifiable domains such as competition math, a deterministic outcome verifier is exact, cheap, and uncontestable; for open-ended domains without a ground-truth checker, learned judges and PRMs fill the gap. The book's Appendix F places PRMs alongside symbolic verifiers and LLM judges as learned evaluators of intermediate reasoning, while Chapter 8.9 identifies richer process rewards as a key future direction for RLVR [1]. Evaluation-side LLM judges are covered in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-judge and human calibration]].

*Table 3: Outcome verifiers, process reward models, and LLM judges.*

| Signal | Grades what | Label cost | Strengths | Failure modes |
| --- | --- | --- | --- | --- |
| Deterministic outcome verifier | Final answer | Zero at inference; benchmark ground truth needed | Exact, cheap, reproducible, ideal RLVR reward | Only applies to checkable domains; verifier bugs; ignores reasoning quality |
| Process reward model | Each reasoning step | High: step-level human or generated annotations | Dense credit assignment, supports branch pruning and search | Label cost, subjectivity, reward hacking by plausible steps, distribution shift |
| LLM-as-a-judge | Final response with rubric and reference | Low: one judge call per item | Generalizes to open-ended tasks; can explain scores | Position, verbosity, and self-preference biases; needs calibration with humans |
| Multiple-choice benchmark | Chosen option letter | Zero at inference; dataset labels needed | Cheap, standardized knowledge check | Does not measure free-form reasoning or generation quality |

## 6. Test-time compute allocation: best-of-N, search, and Tree of Thoughts

Snell et al. (2024) study how to spend a fixed test-time compute budget and find that careful allocation can be more effective than scaling model parameters, with the optimal method depending on prompt difficulty and the available budget [8]. They compare sampling-based methods (best-of-$N$ with a verifier or PRM), beam search over reasoning steps, and lookahead search that explores candidate continuations before committing [8]. A key finding is that the optimal scaling strategy changes with difficulty: on easier prompts a smaller budget with better selection works well, while harder prompts benefit from longer reasoning and more search; a policy that adapts compute per prompt can dominate a uniform policy [8].

Best-of-$N$ sampling selects the highest-scoring response among $N$ independent samples using a reward model or verifier. Its cost grows linearly in $N$ and it explores equation-level diversity, but the selected answer can be wrong if the scorer is imperfect and all samples share the same early error. Beam search and lookahead search expand partial reasoning traces, scoring intermediate steps with a PRM to decide which branches to keep; they can correct early mistakes that independent sampling misses, at the cost of more sequential decisions and dependence on step-level scoring quality [8]. Tree of Thoughts (Yao et al. 2023) generalizes this idea by treating coherent intermediate units ("thoughts") as nodes, applying breadth-first or depth-first search with self-evaluation and backtracking; the paper's Game of 24 experiment showed dramatic gains over linear chain-of-thought prompting with a GPT-4 model (74% versus 4% solve rate) [9].

```mermaid
flowchart TD
    Q["Prompt with fixed test-time token budget"] --> DIFF{"Estimate difficulty or run cheap first pass"}
    DIFF -->|"easy, confident, verified"| LOW["Low budget: short CoT, greedy or small N, force early exit"]
    DIFF -->|"medium"| BON["Best-of-N sample with verifier or PRM reranking"]
    DIFF -->|"hard"| SEARCH["PRM-guided beam or lookahead search, or Tree of Thoughts"]
    SEARCH --> LEAF["Verify leaves with deterministic outcome verifier"]
    BON --> LEAF
    LEAF --> CHECK{"Verified correct?"}
    CHECK -->|"no and budget remains"| ESC["Escalate: Wait continuation or larger N or deeper search"]
    CHECK -->|"yes"| OUT["Return answer with trace"]
    ESC --> SEARCH
```

*Figure 2: Compute-optimal test-time allocation. A fixed budget is distributed adaptively across prompts: cheap early exits for easy cases, best-of-N for medium cases, and process-guided search for hard cases, with deterministic outcome verification at the leaves [1][7][8][9].*

**Bad:** setting $N=64$ for every prompt and choosing the highest-scoring sample with an unvalidated scorer, then calling the result "test-time scaling."

**Good:** profiling accuracy per token budget across difficulty buckets, using a calibrated verifier or PRM for selection, and escalating compute only when the verifier rejects earlier candidates [7][8].

> [!warning] Production / technical rigor note
> Best-of-$N$ with a learned scorer is vulnerable to reward-model over-optimization: with large $N$ the argmax drifts toward whatever the scorer overrates. Snell et al. note that search methods and verifier quality interact strongly, and poorly calibrated PRMs can make beam or lookahead search worse than plain sampling [8]. Prefer deterministic outcome verification when the domain permits, calibrate learned scorers against held-out human labels, and cap escalation by a hard token budget to keep worst-case latency bounded.

## 7. Appendix F: evaluating models beyond a single accuracy number

Appendix F organizes practical LLM evaluation into two broad classes: **benchmark-based** methods (multiple-choice questions and verifiers) and **judgment-based** methods (leaderboards and LLM judges) [1]. Training loss, perplexity, and reward are useful internal signals during development but do not replace a held-out benchmark or human preference evaluation.

### 7.1 Multiple-choice benchmarks

Multiple-choice evaluation presents a question and a fixed list of options and compares the model's predicted option with the dataset label. MMLU is the book's example: 57 subjects and roughly 16,000 questions spanning high-school math to biology [1]. The book's implementation formats a prompt ending in `"Answer: "`, generates up to 8 tokens, scans the generated text for the first occurrence of a letter `A` through `D` (case-insensitive), and stops as soon as one appears [1]. In the worked example from MMLU's high-school mathematics subset, the model predicts `C` while the dataset answer is `D`, marking it incorrect [1]. More sophisticated variants score each candidate letter by log-probability rather than generating free text [1].

*Table 4: The four evaluation families in Appendix F and what each measures.*

| Method | Class | Output compared | What it measures well | Main limitation |
| --- | --- | --- | --- | --- |
| Multiple choice (e.g., MMLU) | Benchmark-based | Predicted option letter or log-probability | Knowledge recall and standardized reasoning over options | Cannot measure free-form writing or open-ended reasoning; guessing and option artifacts |
| Verifier-based (e.g., `\boxed` + SymPy) | Benchmark-based | Extracted final answer | Deterministic correctness in math and code | Only works in checkable domains; grader itself can have bugs |
| Leaderboard (e.g., Arena, Elo / Bradley-Terry) | Judgment-based | Pairwise human preference votes | Holistic quality including style and helpfulness | Demographic, prompt-selection, and style biases; expensive to update |
| LLM-as-a-judge (rubric scoring) | Judgment-based | Discrete rubric score with reference answer | Scalable subjective grading of open-ended responses | Judge bias such as position, verbosity, and self-preference; needs calibration |

The book stresses that multiple-choice accuracy is a useful diagnostic for knowledge and forgetting, not a verdict on practical utility: a high score does not guarantee strong real-world use, while a low score can flag important knowledge gaps [1].

### 7.2 Verifiers

Verification-based evaluation lets the model answer freely and then extracts and checks the final answer against the ground truth, using symbolic or programmatic tools [1]. Chapter 3 of this course builds that verifier from scratch. Its advantages are determinism, zero cost per evaluation beyond extraction, and suitability as an RL reward; its limits are domain coverage (math and code with checkable answers), dependency on external tooling, and the risk that verifier bugs contaminate both evaluation and training [1].

### 7.3 Leaderboards and Elo ratings

Leaderboards rank models by pairwise preferences: users see two responses and vote for the preferred one [1]. The book implements an Elo rating update with $k$-factor $K = 32$ and initial rating $R_0 = 1000$:

$$E_w = \frac{1}{1 + 10^{(R_l - R_w)/400}}, \qquad R_w' = R_w + K(1 - E_w), \qquad R_l' = R_l - K(1 - E_w)$$

Here $R_w$ and $R_l$ are the current winner and loser ratings, $E_w$ is the expected win probability of the winner, and $K$ controls update sensitivity [1]. For equal ratings $E_w = 0.5$, so the winner gains $16$ and the loser loses $16$; an underdog win against a much higher-rated model moves almost the full $32$ points [1]. Running the book's six-vote example yields the leaderboard GPT-5 at 1043.7, Claude-3 at 1015.2, Llama-4 at 1000.7, and Llama-3 at 940.4 [1]. Because Elo updates sequentially, vote order matters slightly; the book recommends shuffling and averaging over runs to reduce order effects [1]. Arena has moved to the Bradley-Terry statistical model, which fits all ratings jointly and supports confidence intervals; the book notes that the term "Elo" remains widely used informally [1].

### 7.4 LLM-as-a-judge with a rubric

The book implements judge evaluation by prompting a separate open-weight model (gpt-oss:20b served through Ollama) with a grading rubric, a reference answer, and a candidate answer, requesting a score from 1 to 5 [1]. The rubric defines each score level, the prompt ends with `"Evaluation: "` to cue output, and the Ollama request sets a fixed seed and temperature zero for deterministic scoring [1]. Judge evaluation scales to open-ended tasks and can explain its verdict, but judges inherit biases known from the evaluation literature: position bias, verbosity bias, and self-preference [10][11]. Calibrating judge scores against human labels and using position-swapped or multi-judge consensus are standard mitigations; Appendix F's PRM sidebar links this to step-level evaluation [1].

## 8. Appendix G: streaming reasoning chat interfaces with Chainlit

Appendix G wraps the book's model and streaming generator in a local browser interface using the open-source Chainlit package [1]. Chainlit runs an ordinary Python script and calls functions decorated with `@chainlit.on_chat_start` and `@chainlit.on_message`; the app streams tokens into a message using `await out_msg.stream_token(piece)` and finalizes with `await out_msg.update()` [1]. Two variants are provided: single-turn and multi-turn [1].

```mermaid
sequenceDiagram
    participant U as User in browser
    participant C as Chainlit app
    participant T as Qwen3 tokenizer
    participant M as Qwen3 model with KV cache
    U->>C: Submit message
    C->>C: Append message to session history (multi-turn)
    C->>C: Build chat-template prompt from history
    C->>T: Encode prompt ids
    C->>C: Left-truncate to context_len - max_new_tokens
    C->>M: Prefill prompt, create KV cache
    loop Until EOS token or max_new_tokens
        M-->>C: Next token id
        C-->>U: stream_token(piece)
        C->>M: Decode one token with cache
    end
    C->>U: update finalized message
    C->>C: Store assistant reply in history (multi-turn)
```

*Figure 3: Chainlit streaming lifecycle for a reasoning model. The browser sends a message, the app serializes history into Qwen chat format, trims to leave room for generation, streams decoded tokens from the cached generator, and stores the reply for the next turn [1].*

### 8.1 Single-turn versus multi-turn behavior

In the single-turn script, each query is independent: the prompt is built only from the current `message.content`, even though earlier messages remain visible in the browser and a system message is stored in session state [1]. In the multi-turn script, the app prepends all prior turns in Qwen chat format via `build_prompt_from_history`:

```python
def build_prompt_from_history(history, add_assistant_header=True):
    parts = []
    for m in history:
        role = m["role"]
        content = m["content"]
        parts.append(f"<|im_start|>{role}\n{content}<|im_end|>\n")
    if add_assistant_header:
        parts.append("<|im_start|>assistant\n")
    return "".join(parts)

def trim_input_tensor(input_ids_tensor, context_len=40_960, max_new_tokens=2048):
    assert max_new_tokens < context_len
    keep_len = max(1, context_len - max_new_tokens)
    if input_ids_tensor.shape[1] > keep_len:
        input_ids_tensor = input_ids_tensor[:, -keep_len:]
    return input_ids_tensor

# Pure-Python check of the prompt builder and trim logic.
import torch
history = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "What is 1 + 1?"},
    {"role": "assistant", "content": "2"},
    {"role": "user", "content": "What did I just ask?"},
]
prompt = build_prompt_from_history(history)
assert "<|im_start|>user\nWhat did I just ask?<|im_end|>\n" in prompt
assert prompt.endswith("<|im_start|>assistant\n")
ids = torch.arange(50_000).unsqueeze(0)   # 50,000 > 40,960 - 2,048
trimmed = trim_input_tensor(ids, context_len=40_960, max_new_tokens=2_048)
print("kept tokens:", trimmed.shape[1], "first kept id:", trimmed[0, 0].item())
```

`trim_input_tensor` keeps the most recent `context_len - max_new_tokens` tokens, discarding the oldest tokens from the left so that generation always has room to finish [1]. The book's script uses `MAX_NEW_TOKENS = 38912` with the 40,960 context, leaving 2,048 tokens for prompt history in that configuration [1]. The single-turn script supports a custom checkpoint through the `CHECKPOINT_PATH` environment variable and uses an EOS tuple of `<|im_end|>` and `<|endoftext|>`; the multi-turn script is intended for the official Qwen3 reasoning variant, because chapter 6–8 checkpoints were trained on prompt-response supervision and were not trained to continue multi-turn conversations [1].

> [!question]- Think first: You deploy the multi-turn Chainlit script with a chapter 8 distillation checkpoint. The first answer is fine, but on the second turn the model ignores the new question and repeats a truncated trace. What is the likely root cause and the correct script choice?
> **Solution:** The distillation checkpoint was trained on single prompt-response examples formatted by the reasoning tokenizer and does not have multi-turn dialogue supervision; feeding it a long serialized conversation shifts it off-distribution. Use the single-turn Chainlit interface for custom chapter 6, 7, or 8 checkpoints and reserve the multi-turn history builder for the official Qwen3 reasoning checkpoint, which was trained for conversational continuation [1].

## 9. The book's future directions and where Stage 4 goes

Chapter 8.9 outlines four directions that extend the course [1]: continued refinement of the DeepSeek-R1 recipe combining RLVR for flagship models with distillation for smaller models; flexible inference-time optimization where the system decides when to ask for a short answer, when to allocate more reasoning budget, and when to stop (for example GPT-5's "auto" reasoning-effort mode); richer reward generation beyond final-answer correctness, including process rewards and whole-answer judging during training; and reasoning models as the engine of larger agent applications, where rewards must cover tool use, retrieval, policy compliance, and coordinated multi-step workflows, motivating multi-reward training [1]. Each of these maps directly onto the methods in this chapter: DAPO and Dr. GRPO refine the RL recipe, s1 budget forcing and search implement flexible inference-time compute, PRMs are the process-reward bridge, and multi-reward agent training is the frontier beyond single-verifier math.

Chapter 8.10 adds practical advice: combine methods rather than testing them in isolation (distill a small model, continue with RLVR, then apply self-consistency or budget forcing at deployment), use the appendices, and stay current by scanning arXiv and model technical reports as signals while reading the original papers for details [1]. The final eval, judge calibration, and production serving concerns are developed in Stage 4.

## Key takeaways

- Vanilla GRPO's group standard-deviation normalization and per-response length averaging create difficulty and length biases; Dr. GRPO removes both by using the group mean baseline and dropping length division [3].
- DAPO adds four targeted fixes: asymmetric clip-higher $[1-\epsilon_{\text{low}}, 1+\epsilon_{\text{high}}]$ to protect exploration, dynamic sampling that filters zero-variance prompts, token-level loss normalized by total batch tokens, and soft overlong reward shaping, while removing the KL penalty [2].
- DAPO's Qwen2.5-32B model reached 50 on AIME 2024 in 50 training steps, compared with 47 for DeepSeek-R1-Zero-Qwen-32B [2].
- s1 achieves competitive test-time scaling with supervised fine-tuning on 1,000 curated reasoning examples plus budget forcing: suppressing the end-of-thinking token and appending `"Wait"` extends reasoning, while forcing the delimiter and `"Final Answer:"` truncates it [4].
- Process reward models grade intermediate steps and outperform outcome-only supervision for reranking math solutions in the Lightman et al. study, but they require expensive labels and are vulnerable to plausible-looking reward hacking [7].
- Test-time compute allocation is not one-size-fits-all: Snell et al. show that optimal choice among best-of-N, beam, and lookahead search depends on prompt difficulty and verifier quality, and Tree of Thoughts turns reasoning into explicit search [8][9].
- Appendix F's evaluation taxonomy separates benchmark-based methods (multiple choice, verifiers) from judgment-based methods (Elo/Bradley-Terry leaderboards, rubric LLM judges); each has distinct biases and costs [1][10][11].
- Appendix G wraps the model in a Chainlit chat UI with streaming, EOS handling, checkpoint loading, and an optional multi-turn history builder with left truncation; single-turn is the right interface for distillation checkpoints [1].

## Chapter exam

Pass bar: reproduce the objective equations, bias arguments, budget-forcing mechanics, evaluation formulas, and prompt-format logic from memory; see [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

Write the DAPO objective and explain precisely how each of its four ingredients (clip-higher, dynamic sampling, token-level loss, overlong reward shaping) addresses a failure mode of original GRPO.

> [!success]- Show solution
> **Answer:** The objective is $\mathcal{J}_{\text{DAPO}}(\theta) = \mathbb{E}\big[\frac{1}{\sum_i |o_i|}\sum_i\sum_t \min(\rho_{i,t}A_i, \operatorname{clip}(\rho_{i,t}, 1-\epsilon_{\text{low}}, 1+\epsilon_{\text{high}})A_i)\big]$. Clip-higher with $\epsilon_{\text{high}} > \epsilon_{\text{low}}$ loosens the upward ratio bound so low-probability useful tokens can gain probability, preserving entropy and exploration. Dynamic sampling filters prompts whose group rewards are all 0 or all 1, removing zero-advantage groups and keeping the batch effective. Token-level loss divides by the total tokens across the batch instead of averaging per response, giving every token equal gradient weight independent of response length. Overlong reward shaping subtracts a soft penalty that grows linearly toward the length cap, discouraging rambling and truncation while leaving normal-length answers unchanged.
>
> **Why:** Each fix targets a distinct pathology: entropy collapse, wasted rollout compute, length-dependent weighting, and reward gaming through length [2].

### Question 2

Explain the two biases identified by Dr. GRPO. Why does dividing by $\sigma_r$ cause a question-level bias, and why does dividing by $|o_i|$ cause a length bias? What does removing both change about the objective?

> [!success]- Show solution
> **Answer:** Dividing the advantage by the group standard deviation scales each question's gradient by the inverse of its sampled reward spread: questions that happen to produce nearly identical rewards (small $\sigma_r$) receive amplified weight, while high-variance questions are downweighted, even though this weighting comes from sampling noise rather than learning value. Dividing token losses by response length $|o_i|$ makes gradient per response inversely proportional to length, so shorter and longer responses receive different total weight regardless of token content, which biases length dynamics. Removing both leaves $A_i = r_i - \mu_r$ and token-level averaging with no per-response length divisor, eliminating the dependence of gradient scale on response length and question reward variance.
>
> **Why:** The normalization choices are not score-preserving reparameterizations; they change which tokens and which prompts dominate the update [3].

### Question 3

A GRPO training log shows that 90% of sampled groups have all rollouts correct because the training set is too easy, yet validation accuracy plateaus. How would you combine DAPO's dynamic sampling with a curriculum fix, and what would you monitor?

> [!success]- Show solution
> **Answer:** For each rollout batch, discard prompts whose rewards are all identical and keep sampling until the batch is full; this changes only which prompts consume compute, not the objective. Because the dataset itself is too easy, also replace or mix in prompts at the policy's frontier (for example, sampled with pass-rate between 0.2 and 0.8), resample from the training pool, or increase rollout temperature within the allowed range so difficult prompts produce mixed outcomes. Monitor the fraction of retained prompts, mean group reward variance, zero-advantage fraction, response-length distribution, policy entropy, clip fraction, and held-out MATH-500 accuracy; if retained prompts remain trivial, the bottleneck is data difficulty rather than batch sampling.
>
> **Why:** Dynamic sampling removes wasted groups online but cannot manufacture difficulty; it pairs with data mixing or temperature exploration, and telemetry reveals whether the rollouts still carry gradient [1][2].

### Question 4

Describe s1's budget-forcing algorithm for both extending and truncating reasoning. What token sequence must be masked or edited, and what happens if you simply append `"Wait"` after the model already emitted the end-of-thinking delimiter?

> [!success]- Show solution
> **Answer:** To extend, when the model emits the end-of-thinking delimiter before budget $B$, suppress that token (mask it at the logits level or remove it from context) and append `"Wait"`, repeating until $B$ is reached or the model produces a final answer. To truncate, at the chosen budget append the end-of-thinking delimiter followed by `"Final Answer:"` so the model must exit immediately. If `"Wait"` is appended after a delimiter that remains in context, the model sees a completed thinking block followed by an extra word and can start a new reasoning segment inconsistently or emit another delimiter; the control requires suppressing or removing the delimiter so the model is genuinely forced to continue inside the thinking block [4].
>
> **Why:** Budget forcing is a control intervention on the delimiter token; leaving the delimiter in context defeats the forced continuation [4].

### Question 5

In the book's MMLU example, the model generates `C` while the answer key is `D`. Explain how `predict_choice` scores the item, why the paper's prompt ends with `"Answer: "` (with a trailing space), and why MMLU accuracy alone is weak evidence of strong reasoning.

> [!success]- Show solution
> **Answer:** `predict_choice` generates up to 8 tokens through the streaming cache generator, decodes each token, scans characters case-insensitively for the first letter in `ABCD`, and stops as soon as one appears; here it finds `C` and marks the item incorrect because the key is `D`. The trailing space after `"Answer:"` encourages the model to emit a single option letter as the next token instead of continuing a sentence. MMLU measures selection from fixed options, largely knowledge recall; it does not test free-form reasoning, long-horizon generation, or real-world utility, and can be affected by guessing and option formatting [1].
>
> **Why:** Multiple-choice scoring is cheap and standardized but narrow; reasoning claims require free-form benchmarks with verifiers or calibrated judges [1].

### Question 6

Using the Elo formula with $K=32$ and initial rating 1000, compute the rating changes when a 1200-rated model beats a 1000-rated model and when the 1000-rated model beats the 1200-rated model. Explain the order-effect problem and how the book's leaderboard mitigates it.

> [!success]- Show solution
> **Answer:** With $R_w = 1200$, $R_l = 1000$, $E_w = 1 / (1 + 10^{(1000-1200)/400}) = 1 / (1 + 10^{-0.5}) \approx 1 / 1.3162 \approx 0.76$. Winner change is $32(1 - 0.76) \approx +7.7$, loser change is $-7.7$. In the upset with $R_w = 1000$, $R_l = 1200$, $E_w = 1 / (1 + 10^{0.5}) \approx 0.24$, so the winner gains $32(0.76) \approx +24.3$ and the loser loses $24.3$. Because ratings are updated sequentially, the same vote set in a different order produces slightly different final scores, especially when upsets appear early; the book recommends shuffling vote pairs, rerunning the update, and averaging ratings.
>
> **Why:** Elo is an online sequential estimator whose step sizes depend on current ratings; shuffle-averaging reduces order sensitivity, while Bradley-Terry fits all ratings jointly for order invariance and confidence intervals [1].

### Question 7

You build an LLM-as-a-judge rubric scorer for short-answer questions and discover the judge gives higher scores to longer answers with confident phrasing. Design three concrete controls to reduce this bias and state how you would validate the judge.

> [!success]- Show solution
> **Answer:** (1) Include explicit rubric text penalizing verbosity and requiring correctness only, and strip or length-normalize formatting cues. (2) Run each item in both orders for pairwise or multi-candidate evaluations and average, and use multiple judges or self-consistency to detect unstable scores. (3) Calibrate on a held-out set with human annotations, reporting agreement (such as correlation, exact agreement, or Cohen-style agreement) and inspecting disagreements; use reference answers and deterministic seeds as in the Appendix F Ollama setup [1][10][11]. Validation should include adversarial pairs where a shorter correct answer competes with a longer wrong answer, and periodic re-checks for judge drift.
>
> **Why:** LLM judges are known to exhibit position, verbosity, and self-preference biases; rubric constraints, swapping, ensembling, and human calibration convert a noisy scorer into a measurable instrument [1][10][11].

### Question 8

Compare single-turn and multi-turn Chainlit deployment for (a) the official Qwen3 reasoning checkpoint and (b) a chapter 8 distilled checkpoint. Explain the prompt-building and truncation mechanics and the EOS-token choices, and say which combination you would ship.

> [!success]- Show solution
> **Answer:** The single-turn script builds the prompt only from the current message, streams tokens with EOS ids `<|im_end|>` and `<|endoftext|>`, and supports loading custom `.pth` checkpoints through `CHECKPOINT_PATH`. The multi-turn script keeps a session history list seeded with a system message, appends the user message, serializes the full conversation into `<|im_start|>role\ncontent<|im_end|>\n` blocks ending with an assistant header, and left-truncates to `context_len - max_new_tokens` so the new response fits the 40,960-token context. Ship the multi-turn interface for the official Qwen3 reasoning checkpoint, which was trained for dialogue continuation, and the single-turn interface for distillation checkpoints from chapters 6–8, which were trained on prompt-response pairs and degrade on multi-turn history; align the tokenizer choice with the checkpoint's training format [1].
>
> **Why:** Serving behavior follows training distribution: distillation checkpoints are single-turn supervised models, whereas the official reasoning checkpoint has chat-template training that supports multi-turn context [1].

## References

[1] **Sebastian Raschka (2026).** *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. Primary textbook: Chapter 8.9–8.10 (future directions and conclusions), Appendix F (multiple choice, verifiers, Elo leaderboards, LLM judges, process reward model sidebar), Appendix G (Chainlit single-turn and multi-turn chat interfaces).

[2] **Qiying Yu, Zheng Zhang, Ruofei Zhu et al. (2025).** *DAPO: An Open-Source LLM Reinforcement Learning System at Scale.* arXiv:2503.14476. https://arxiv.org/abs/2503.14476 — Introduces clip-higher, dynamic sampling, token-level policy-gradient loss, and overlong reward shaping, with a 32B RLVR result on AIME 2024.

[3] **Zichen Liu, Changyu Chen, Wenjun Li et al. (2025).** *Understanding R1-Zero-Like Training: A Critical Perspective.* arXiv:2503.20783. https://arxiv.org/abs/2503.20783 — Identifies length and difficulty biases in GRPO and proposes Dr. GRPO by removing response-length and standard-deviation normalization.

[4] **Niklas Muennighoff, Zitong Yang, Weijia Shi et al. (2025).** *s1: Simple test-time scaling.* arXiv:2501.19393. https://arxiv.org/abs/2501.19393 — Trains on 1,000 curated reasoning examples and introduces budget forcing with `"Wait"` token injection to control test-time compute.

[5] **Zhihong Shao, Peiyi Wang, Qihao Zhu et al. (2024).** *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — Introduces GRPO, replacing the value network with group-relative advantages for math reasoning.

[6] **DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025).** *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — Demonstrates RLVR at scale with GRPO and the R1-Zero recipe, plus distillation into smaller dense models.

[7] **Hunter Lightman, Vineet Kosaraju, Yura Burda et al. (2023).** *Let's Verify Step by Step.* arXiv:2305.20050. https://arxiv.org/abs/2305.20050 — Introduces process supervision and the PRM800K step-level label dataset, showing gains over outcome supervision for math reranking.

[8] **Charlie Snell, Jaehoon Lee, Kelvin Xu et al. (2024).** *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters.* arXiv:2408.03314. https://arxiv.org/abs/2408.03314 — Compares best-of-N, beam, and lookahead search under fixed test-time compute and finds difficulty-dependent compute allocation.

[9] **Shunyu Yao, Dian Yu, Jeffrey Zhao et al. (2023).** *Tree of Thoughts: Deliberate Problem Solving with Large Language Models.* arXiv:2305.10601. https://arxiv.org/abs/2305.10601 — Frames reasoning as tree search over intermediate thoughts with self-evaluation and backtracking.

[10] **Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023).** *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — Analyzes LLM judge agreement with humans and documents position, verbosity, and self-enhancement biases.

[11] **Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024).** *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Studies aligning LLM-assisted evaluators with human preferences and validating judges.

[12] **John Schulman, Filip Wolski, Prafulla Dhariwal et al. (2017).** *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. https://arxiv.org/abs/1707.06347 — Defines the clipped surrogate objective and KL-based trust region that GRPO and DAPO adapt.

**Next chapter:** This completes the Reasoning Model course; continue the AI curriculum with production LLM systems and application engineering in [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen) (Stage 4)]].