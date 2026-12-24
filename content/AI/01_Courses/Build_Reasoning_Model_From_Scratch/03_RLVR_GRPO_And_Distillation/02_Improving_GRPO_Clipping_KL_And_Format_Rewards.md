---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026), Chapter 7 (pp. 250–291)"
  - "Schulman et al. (2017) — Proximal Policy Optimization Algorithms"
  - "Shao et al. (2024) — DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models"
  - "DeepSeek-AI (2025) — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|01 — Training reasoning models with RLVR and GRPO]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/03_Distilling_Reasoning_Models_And_Batched_Inference|03 — Distilling reasoning models and batched inference]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]"
tags:
  - ai
  - reinforcement-learning
  - grpo
  - ppo
  - kl-divergence
  - training-stability
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Improving GRPO: clipping, KL, and format rewards

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|03 — RLVR, GRPO, and distillation]] · Prev: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|01 — Training reasoning models with RLVR and GRPO]] · Next: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/03_Distilling_Reasoning_Models_And_Batched_Inference|03 — Distilling reasoning models and batched inference]]

> [!abstract] Abstract
> Basic GRPO improves reasoning quickly but destabilizes over long runs: loss spikes, accuracy declines, and response length drifts unpredictably [1]. This chapter diagnoses these failures with a richer telemetry suite — reward, response length, evaluation accuracy, advantage mean and standard deviation, zero-advantage groups, policy entropy, and policy ratio — and then applies three algorithmic stabilizers from the RL literature [1]. PPO-style clipped policy ratios bound how far the updated policy may move from the rollout policy in a single update [2], a KL divergence penalty keeps the current policy close to a frozen reference model [1][3], and an explicit format reward encourages structured `<think>...</think>` reasoning tags [1][4]. Crucially, the book shows that the KL term as commonly implemented with summed log-probabilities is a biased sampled surrogate that can itself cause collapse when rewards vanish, so the chapter also presents importance-weighted corrections and the modern practice of omitting KL for math RLVR [1].

**In one sentence:** GRPO improvement is equal parts instrumentation and constraint: track entropy, advantage spread, response length, and policy ratios; then bound per-step policy movement with ratio clipping while deciding — carefully — whether a KL penalty or a format reward helps or hurts.

**If you remember only one thing:** Diagnose before you tune: a collapsing run shows rising entropy with crashing reward, vanishing advantage standard deviation, or ballooning policy ratios, and each has a specific fix (clipping, reward shaping, KL adjustment, or early stopping).

> [!info] New to RL training diagnostics?
> Picture driving a car with only a speedometer that reads "current wind resistance" — technically a number, practically useless for steering. Basic GRPO logging shows loss and average reward, which are noisy and can look near-zero while the policy is silently collapsing. The advanced metrics are like adding a tachometer, engine temperature gauge, and fuel gauge: entropy tells you whether the model is exploring or collapsing to repetition, advantage standard deviation tells you whether there is still any learning signal at all, and the policy ratio tells you how violently each update is moving the weights.

```mermaid
flowchart TD
    ROLL["Sample G rollouts"] --> REW["Reward: rlvr + weight * format"]
    REW --> ADV["Advantages: group-normalize"]
    ADV --> ZERO{"All rewards equal?"}
    ZERO -->|"yes"| NOGRAD["Zero advantage / zero gradient: log zero-adv fraction"]
    ZERO -->|"no"| LOGP["Compute new logprobs and old logprobs"]
    LOGP --> RATIO["Policy ratio = exp(new - old)"]
    RATIO --> CLIP["Clip ratio to 1 +/- eps and take min"]
    CLIP --> PGLOSS["Policy gradient loss"]
    LOGP --> KL["KL penalty vs frozen reference (optional)"]
    KL --> TOTAL["Total loss = pg_loss + kl_loss"]
    PGLOSS --> TOTAL
    TOTAL --> STEP["Backward + optimizer step"]
    STEP --> TELEMETRY["Track entropy, adv_std, reward, length, policy ratio"]
```

*Figure 1: The full improved GRPO pipeline. Ratio clipping bounds one-step movement, the optional KL term bounds long-run drift, the format reward shapes output structure, and telemetry tracks every component for early failure detection.*

## 1. Reading a GRPO training run

A 502-step baseline run without clipping, KL, or format reward is summarized by four curves: loss, average reward, average response length, and periodic evaluation accuracy [1]. Three patterns stand out. Average response length initially rises with accuracy and then declines near step 400. Loss spikes grow in the second half. Evaluation accuracy peaks early (around 50 steps) and then erodes [1].

Loss in GRPO is a weak progress signal. Because advantages are centered, the loss is a signed weighted average that can cancel to zero even when rollouts differ; large magnitudes simply mean large relative advantage differences, common early in training [1]. A near-zero loss with `reward_avg` at 0.0 or 1.0 signals a vanished learning signal rather than convergence.

Average reward is more interpretable: it is the fraction of sampled rollouts that pass the verifier. If it reaches 1.0, every rollout is correct and the group has zero variance; further training is pointless or needs harder prompts [1]. External evaluation accuracy (MATH-500, computed periodically on the same 500 problems) is the only metric that reveals whether learning generalizes beyond the training batch.

**Bad:** stopping or escalating hyperparameters based on a single loss spike.

**Good:** inspecting moving averages of reward, length, evaluation accuracy, advantage standard deviation, and entropy across the whole run before acting [1].

## 2. Advanced telemetry: advantages, entropy, and the zero-advantage fraction

### 2.1 Advantage statistics

Since $A_i = (r_i - \mu_r)/(\sigma_r + \epsilon)$, the sample mean of advantages is always zero (up to numerical error), making `adv_avg` a normalization sanity check [1]. The standard deviation (`adv_std`) is the useful signal: values near 1 indicate a well-scaled gradient; very small values indicate vanishing learning signal; very large values indicate spiky updates [1].

```python
import torch

def compute_advantage_stats(rewards_list):
    rewards = torch.tensor(rewards_list)
    advantages = (rewards - rewards.mean()) / (rewards.std() + 1e-4)
    return advantages, advantages.mean().item(), advantages.std().item()
```

If all rewards in a group are identical, every advantage is zero and `adv_std == 0`. In a training run, one should also log the **zero-advantage fraction**: the share of groups whose rewards are all 0 or all 1 (equivalently, `rewards.std() == 0` or `adv_std == 0`). Groups with zero advantage contribute no gradient yet still consume rollout generation compute, so a rising zero-advantage fraction is a direct signal to filter prompts, increase sampling temperature, or stop training [1].

### 2.2 Policy entropy

Entropy measures how spread the next-token distribution is at each generation step [1]:

$$H(\pi_\theta(\cdot \mid s)) = -\sum_{v \in V} \pi_\theta(v \mid s)\,\log \pi_\theta(v \mid s)$$

- $V$: vocabulary (151,936 tokens for Qwen3); $\pi_\theta(v \mid s)$: probability of token $v$ given context $s$.
- $H$: non-negative; 0 when one token has probability 1, $\log |V|$ when uniform.
- For a single token distribution over 7 example logits, the book's worked value is 1.37 nats.

Practical interpretation [1]: very low entropy (≈0–0.5) means near-deterministic generation and possible collapse where the model repeats the same output; moderate entropy (≈1–2) suggests healthy exploration; entropy approaching $\log|V|$ means near-random generation and unstable updates.

```python
def sequence_logprob_and_entropy(model, token_ids, prompt_len):
    logits = model(token_ids.unsqueeze(0)).squeeze(0).float()
    logprobs = torch.log_softmax(logits, dim=-1)

    targets = token_ids[1:]
    selected = logprobs[:-1].gather(1, targets.unsqueeze(-1)).squeeze(-1)
    selected_answer_logprobs = selected[prompt_len - 1:]
    logp_all_steps = torch.sum(selected_answer_logprobs)

    all_answer_logprobs = logprobs[:-1][prompt_len - 1:]
    if all_answer_logprobs.numel() == 0:
        entropy_all_steps = logp_all_steps.new_tensor(0.0)
    else:
        all_answer_probs = torch.exp(all_answer_logprobs)
        plogp = all_answer_probs * all_answer_logprobs
        step_entropy = -torch.sum(plogp, dim=-1)
        entropy_all_steps = torch.mean(step_entropy)
    return logp_all_steps, entropy_all_steps
```

In the book's tracked run, entropy stays low and flat early, then rises noticeably after roughly step 200 while advantage standard deviation remains nonzero and reward keeps increasing; this pattern suggests exploratory behavior rather than collapse [1]. The opposite pattern — entropy crashing toward zero while reward stagnates — is entropy collapse, a classic symptom of excessive update steps or overly strong likelihood maximization on a narrow set of rollouts.

> [!question]- Think first: During a GRPO run you see `adv_std -> 0` and `entropy -> 0` simultaneously. Is this a good thing? Why?
> **Solution:** Not necessarily. Zero advantage spread means rewards in most groups are identical; zero entropy means the policy puts almost all probability on one token path. Together they describe a policy that has collapsed toward deterministic outputs with no relative training signal left — often from reward saturation (all 1s) or from over-updating on one easy pattern. Inspect `reward_avg`: if it is near 1.0 the task is solved and you should stop or harden prompts; if it is near 0, the model has collapsed to a wrong deterministic answer.

### 2.3 Telemetry summary

*Table 1: GRPO diagnostic metrics, healthy ranges, and failure interpretations.*

| Metric | Healthy trend | Warning pattern | Likely cause / action |
|---|---|---|---|
| `reward_avg` | Rises, stays below 1.0 | Stuck at 0.0 or 1.0 | No verifier contrast; increase rollouts/temperature, change task difficulty, or stop when 1.0 |
| `avg_response_len` | Grows early then plateaus | Keeps growing to max tokens or collapses | Length-biased KL surrogate or truncation pressure; length-normalize or cap |
| `loss` (scalar) | Fluctuates noisily | Sudden huge spikes | Relative advantage spread; sanity check only, not progress |
| `adv_avg` | Near 0 | Drifts away from 0 | Bug in normalization / implementation |
| `adv_std` | ~0.5–1.0, nonzero | → 0 | Vanishing signal (reward collapse) |
| `zero_adv_fraction` | Low to moderate | Rising sharply | Groups with all-equal rewards dominate; filter active prompts |
| `entropy_avg` | Moderate (~1–2), smooth | Crashes near 0, or rises toward log\|V\| | Too aggressive updates / collapse, or randomness after KL-driven drift |
| `policy_ratio` | Near 1.0–1.5 | Very large (e.g. >10) | Unclipped updates moving policy too far per step |
| `eval_acc` | Rises and stabilizes | Peaks then declines | Overfitting/instability; add clipping, early stopping |

## 3. Stabilizing with clipped policy ratios

The unclipped GRPO objective weights each rollout's log-probability by its advantage. If the updated policy suddenly assigns much higher or lower probability to a rollout than the behaviour policy that generated it, the learning signal becomes extreme and one step can move the weights too far [1][2]. PPO's clipped surrogate objective limits this [2].

First define the probability ratio between the current policy $\pi_\theta$ and the old behavior policy $\pi_{\text{old}}$ that sampled the rollout:

$$\rho_i(\theta) = \frac{\pi_\theta(y^{(i)} \mid x^{(i)})}{\pi_{\text{old}}(y^{(i)} \mid x^{(i)})} = \exp\!\left(\log \pi_\theta(y^{(i)} \mid x^{(i)}) - \log \pi_{\text{old}}(y^{(i)} \mid x^{(i)})\right)$$

- $\rho_i$: importance-sampling ratio; equals 1.0 if the policy has not changed.
- $\log \pi_{\text{old}}$: sequence log-probability computed under the policy that generated the rollouts, stored before the update.
- $\log \pi_\theta$: sequence log-probability recomputed under the current (updating) policy.

The clipped GRPO objective then uses $\min$ of clipped and unclipped terms [1][2]:

$$\mathcal{L}_{\text{clip}}(\theta) = -\frac{1}{G}\sum_{i=1}^{G} \min\!\Big(A_i\,\rho_i,\; A_i\,\operatorname{clip}\big(\rho_i, 1-\epsilon, 1+\epsilon\big)\Big)$$

- $A_i$: detached group-normalized advantage.
- $\epsilon$: clipping half-width; PPO/RLHF typically uses 0.1–0.2, while DeepSeek-R1 used $\epsilon = 10$ (very weak clipping) [1][4].
- For positive $A_i$, the min caps the gain at $1+\epsilon$; for negative $A_i$, it caps how much the penalty can be amplified below $1-\epsilon$; the objective is pessimistic, never letting a single ratio move contribute more than the clipped range.

```python
def clipped_grpo_loss(new_logps, old_logps, advantages, clip_eps=0.2):
    log_ratio = new_logps - old_logps
    ratio = torch.exp(log_ratio)
    clipped_ratio = torch.clamp(ratio, 1.0 - clip_eps, 1.0 + clip_eps)
    adv = advantages.detach()
    unclipped = ratio * adv
    clipped = clipped_ratio * adv
    obj = torch.minimum(unclipped, clipped)
    return -torch.mean(obj), torch.mean(ratio)
```

On the book's four-rollout example with `new_logps = [-7.9243, -20.1546, -16.6130, -23.3677]` and `old_logps = [-10.9243, -20.3546, -14.6130, -23.3677]`, the ratios are `[20.0855, 1.2214, 0.1353, 1.0000]`. With generous `clip_eps = 10.0`, only the first ratio is clipped to 11.0; the clipped loss becomes $-2.3998$ versus the unclipped $-2.5764$, and the mean policy ratio is 5.6106 [1].

In the book's training setup, the model is copied as a reference policy, eight rollouts are sampled, `old_logps` are computed under the reference model, `new_logps` under the current model, and the current model is updated; then the reference model is refreshed [1]. DeepSeek-R1 mimics this at larger scale by sampling an 8,192-response rollout pool once, holding it fixed, and stepping through 16 minibatches before refreshing the reference model [1][4]. With clipping, the 500-step run no longer shows the late accuracy drop around step 400, and response length grows smoothly [1].

> [!warning] Production / technical rigor note
> Clipping bounds the *ratio* between the current and old policy, not the distance to the initial model. A long sequence of small, clipped steps can still drift arbitrarily far from the pretrained weights. That is why clipping addresses per-step stability while KL regularization (when used) addresses long-horizon drift. Also note that the old log-probabilities must correspond to the exact policy that generated the rollouts; recomputing them after an update defeats the purpose.

Apply the clipped surrogate to a concrete ratio and a negative advantage to see which branch `min` selects.

> [!question]- Think first: For a rollout with negative advantage ($A_i = -0.87$) and a new policy that assigns it probability 20× higher than the old policy did, which branch does `min` select and what does that mean intuitively?
> **Solution:** $\rho = 20$ is outside $[1-\epsilon, 1+\epsilon]$, so the clipped branch is $A_i (1+\epsilon)$ (less negative than the unclipped $-0.87 \times 20$). The min selects the *more negative* unclipped term? Check: `unclipped = -0.87 * 20 = -17.4`, `clipped = -0.87 * 1.2 = -1.04`. `torch.minimum` picks $-17.4$ (the unclipped term), meaning for negative advantages the objective does not cap the penalty when the bad rollout became *more* likely — it preserves the strong negative gradient that pushes it back down. For negative advantages, clipping caps the gain when the bad rollout becomes much *less* likely; the pessimistic min forbids over-optimistic savings.

## 4. KL regularization against a reference model

A KL penalty keeps the trainable policy close to a frozen reference model, usually the original model at the start of training [1][3]. The full GRPO objective appends

$$\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{pg}} + \beta\, D_{\text{KL}}\big(\pi_\theta(\cdot \mid x) \,\|\, \pi_{\text{ref}}(\cdot \mid x)\big)$$

- $\pi_{\text{ref}}$: frozen reference policy; parameters require no gradient [1].
- $\beta$ (`kl_coeff`): penalty strength, typically small, e.g. 0.001–0.05 [1].
- $D_{\text{KL}}$: non-negative divergence, zero only when the two token distributions coincide.

The **book's simplified sampled surrogate** for sequence-level log-probabilities is

$$\hat{L}_{\text{KL}}^{\text{book}} = \beta \cdot \frac{1}{G}\sum_i \big(\log \pi_\theta(y^{(i)} \mid x) - \log \pi_{\text{ref}}(y^{(i)} \mid x)\big)$$

This uses summed log-probabilities over sampled tokens and is *not* an exact KL estimate because rollouts are sampled from an older behavior policy, not from the current policy [1]. It is also length-sensitive: the magnitude grows with sequence length, which biases training toward longer responses [1].

The **unbiased Schulman $k_3$ estimator** [2] is the standard token-level correction: with $\Delta_t = \log \pi_{\text{ref}}(y_t \mid s_t) - \log \pi_\theta(y_t \mid s_t)$,

$$\widehat{D}_{\text{KL}}^{(k_3)} = \mathbb{E}_{y_t \sim \pi_\theta}\!\left[e^{\Delta_t} - \Delta_t - 1\right]$$

- $y_t$ are tokens sampled from the policy being regularized; for off-policy rollouts a further importance weight $\exp(\log \pi_\theta - \log \pi_{\text{old}})$ is required [1].
- $e^{\Delta_t} - \Delta_t - 1 \ge 0$ for all $\Delta_t$, is zero at $\Delta_t = 0$, and has the same expectation as the KL divergence with lower variance than the naive $-\log(\pi_{\text{ref}}/\pi_\theta)$ estimator.

The book's observed collapse with the surrogate is instructive [1]. With `kl_coeff = 0.02` and summed log-probs, after roughly 50 good steps the loss explodes, average reward falls to 0, evaluation accuracy drops to 0%, and generated text degrades into random tokens. Two causes interact: (1) the summed surrogate is length-sensitive and biased, pushing response length up until hitting the token limit, and (2) once rewards collapse to zero around step 200, advantages vanish, so the KL term becomes the only gradient — and minimizing `new_logps - ref_logps` on fixed sampled tokens mainly drives down current probabilities on those tokens, spreading the distribution and raising entropy rather than pulling it back [1].

*Table 2: KL penalty options and their trade-offs.*

| Variant | Formula | Strengths | Weaknesses |
|---|---|---|---|
| Book surrogate (sequence sum) | $\beta\,\text{mean}(\log\pi_\theta - \log\pi_{\text{ref}})$ | Simple; one extra forward pass under frozen ref | Biased off-policy surrogate; length-sensitive; can cause collapse when rewards vanish [1] |
| Length-normalized surrogate | Divide by $T_i$ per sequence | Limits length bias | Still a biased off-policy surrogate |
| Importance-weighted surrogate | $\beta\,\text{mean}\!\left(\frac{\pi_\theta}{\pi_{\text{old}}}(\log\pi_\theta - \log\pi_{\text{ref}})\right)$ | Corrects old-policy rollout mismatch | Can be high variance without ratio clipping |
| Schulman $k_3$ token estimator | $\mathbb{E}[e^{\Delta} - \Delta - 1]$ | Unbiased, non-negative, lower variance | Needs token-level alignment and policy-sampled tokens |
| Omit KL | $\beta = 0$ | Simplest; saves reference-model memory; often better for math [1][4] | Less long-run drift control; can still drift with clipping alone |

Recent systems — Dr. GRPO, Olmo 3, and DeepSeek-V3.2 — report better stability or accuracy by reducing or omitting the KL term for math RLVR [1]. If training keeps the KL term, the book recommends reducing $\beta$ to about 0.001, length-normalizing the sequence log-probabilities, or applying importance-sampled reweighting [1]. Adding a small format reward is another way to prevent advantages from collapsing completely to zero.

## 5. Format reward with explicit reasoning tags

Many reasoning models (DeepSeek-R1, Qwen3) delimit intermediate reasoning with `<think>...</think>` tokens [1][4]. The Qwen3 base tokenizer does not treat `<think>` as a single token (`encode("<think>")` yields `[13708, 766, 29]`), but the base model has unused embedding slots: adding special tokens `<tool_response>`, `</tool_response>`, `<think>`, `</think>` maps `<think>` to token 151667 and `</think>` to 151668 [1]. The reasoning variant's tokenizer already includes them.

The format reward returns 1.0 if the generated answer (excluding prompt tokens) contains `<think>` and `</think>` in that order, and 0.0 otherwise [1]:

```python
def reward_format(
    token_ids, prompt_len,
    start_think_id=151667, end_think_id=151668,
):
    try:
        gen = token_ids[prompt_len:].tolist()
        return float(gen.index(start_think_id) < gen.index(end_think_id))
    except ValueError:
        return 0.0
```

The total reward becomes `rlvr_reward + format_reward_weight * format_reward`, and the prompt template is updated to instruct the model to put reasoning inside `<think>...</think>` and the final value in `\boxed{}` [1].

**Bad:** training a base model that has never seen `<think>` tokens with a format-reward prompt that asks for them; the model cannot earn the format reward and the signal is noise.

**Good:** either instruction-tune pretrain data that contains the tags first, or use the reasoning variant already familiar with the tags as the book does [1].

In the book's 500-step format-reward run with `format_reward_weight = 1.0`, format average rises while total reward stays roughly flat and accuracy eventually drops sharply as response length shrinks [1]. The model is collecting too much reward merely for emitting the tags, at the expense of answer correctness. Mitigations: lower `format_reward_weight` to 0.1, or make the format reward conditional on the answer being correct: `reward = rlvr_reward + (format_reward_weight * format_reward if rlvr_reward > 0 else 0.0)` [1]. Also note a logging artifact: with `--inner_epochs 1` and `--kl_coeff 0.0`, the policy ratio starts at 1 and mean-zero advantages make the logged scalar loss identically 0, which says nothing about learning; rely on `reward_avg`, `format_reward_avg`, `adv_std`, and `entropy_avg` [1].

> [!question]- Think first: The format reward is 1.0 for any well-tagged answer, even if wrong, and the correctness reward is 1.0 only for correct formatted answers. In a four-rollout group with rewards `[2, 2, 2, 0]` (two correct+tagged, one wrong+tagged? — spacing them as `[2, 2, 1, 0]` if one is wrong but tagged), how does the group behave?
> **Solution:** For `[2, 2, 1, 0]` (two correct+tagged, one wrong+tagged, one wrong+untagged), the mean is 1.25 and standard deviation is 0.829; advantages are `[0.90, 0.90, -0.30, -1.51]`. The wrong-but-tagged rollout still gets a mild negative advantage (it is above average relative to the untagged wrong one), so the model learns to prefer tags even among wrong answers. Conditioning the format reward on correctness removes this gradient, making the wrong-but-tagged answer equal to the wrong-untagged one.

## 6. Additional GRPO modifications and practical stabilization tricks

The GRPO ecosystem has produced many refinements beyond the original algorithm [1][3][4]. The book surveys several families:

*Table 3: Selected post-R1 GRPO modifications summarized by Raschka (2026).*

| Modification | Proposed by | Mechanism | Addresses |
|---|---|---|---|
| Filter zero-gradient examples | DAPO | Drop prompts whose rollouts all share the same reward | Wasted compute on zero-advantage groups |
| Active sampling | DAPO | Oversample prompts with mixed correct/incorrect rollouts | Weak learning signal |
| Token-level loss | DAPO | Average over tokens instead of sequences | Length bias in advantage weighting |
| Omit KL for math | DAPO, Dr. GRPO | Set $\beta = 0$ | KL-induced instability and memory cost |
| Larger clipping range | DAPO | Relax $\epsilon$ for stronger updates | Slow learning under tight clipping |
| Truncate importance ratios | verl | Cap huge $\rho$ values | Off-policy sample domination |
| Remove std normalization | Dr. GRPO | Center by group mean only | Over- or under-scaling from group variance |
| Domain-specific KL | DeepSeek-V3.2 | Different $\beta$ per data type (zero for math) | Mismatched regularizer strength |
| Importance-weighted KL | DeepSeek-V3.2 | Weight KL by $\pi_\theta/\pi_{\text{old}}$ | Biased old-policy KL estimate |
| Mask improbable off-policy sequences | DeepSeek-V3.2 | Drop rollouts too unlikely under current policy | High-variance corrections |
| Preserve sampling masks | DeepSeek-V3.2 | Compute probabilities over the sampled top-p/top-k set | Off-policy probability mismatch |
| Per-reward normalization | GDPO | Normalize each reward component before summing | Multi-reward scale imbalance |
| Sequence-level IS + clipping | GSPO | Importance ratio at full-sequence level | Token-level variance |
| Clip IS weights (CISPO) | CISPO | Limit IS weights directly | Unstable off-policy corrections |

For the book's simplified pipeline, the highest-leverage practical changes are: enable ratio clipping (fixes the late-run accuracy collapse in the 500-step experiment), track entropy and advantage statistics alongside reward, stop when `reward_avg` saturates at 1.0, and either omit KL for math or length-normalize/reweight it [1]. Gradient clipping (`clip_grad_norm_` at 1.0), AdamW with a conservative learning rate (`1e-5`), and periodic evaluation on a fixed benchmark are the baseline hygiene carried from Chapter 6.

## 7. Putting the improved objective together

The complete improved loss function for one prompt group is assembled as follows (length-normalized variant of the book's surrogate shown; swap in the $k_3$ estimator if policy-sampled tokens are available):

```python
import copy

def compute_improved_grpo_loss(
    model, ref_model, tokenizer, example, device,
    num_rollouts=4, max_new_tokens=512,
    temperature=0.8, top_p=0.9,
    clip_eps=0.2, kl_coeff=0.001,
    format_reward_weight=0.1,
):
    roll_logps, roll_old_logps, roll_ref_logps = [], [], []
    roll_rewards, roll_entropies, samples = [], [], []
    prompt = render_prompt(example["problem"])

    was_training = model.training
    model.eval()

    # Sample under a snapshot (old policy)
    with torch.no_grad():
        for _ in range(num_rollouts):
            token_ids, prompt_len, text = sample_response(
                model=model, tokenizer=tokenizer, prompt=prompt, device=device,
                max_new_tokens=max_new_tokens, temperature=temperature, top_p=top_p,
            )
            logp, entropy = sequence_logprob_and_entropy(
                model, token_ids, prompt_len
            )
            if ref_model is not None:
                ref_logp = sequence_logprob(ref_model, token_ids, prompt_len)
            else:
                ref_logp = logp

            rlvr = reward_rlvr(text, example["answer"])
            fmt = reward_format(token_ids, prompt_len)
            reward = rlvr + (format_reward_weight * fmt if rlvr > 0 else 0.0)

            roll_logps.append(logp.detach())
            roll_ref_logps.append(ref_logp.detach())
            roll_rewards.append(reward)
            roll_entropies.append(entropy.detach())
            samples.append({"text": text, "reward": reward})

    if was_training:
        model.train()

    rewards = torch.tensor(roll_rewards, device=device)
    advantages = (rewards - rewards.mean()) / (rewards.std() + 1e-4)
    old_logps = torch.stack(roll_logps).detach()

    # Recompute log-probabilities under the current trainable policy
    new_logps = torch.stack([
        sequence_logprob(model, torch.tensor(tokenizer.encode(prompt + " " + s["text"]),
                                             device=device),
                         len(tokenizer.encode(prompt)))
        for s in samples
    ])

    ratio = torch.exp(new_logps - old_logps)
    clipped_ratio = torch.clamp(ratio, 1.0 - clip_eps, 1.0 + clip_eps)
    pg_obj = torch.minimum(ratio * advantages.detach(),
                           clipped_ratio * advantages.detach())
    pg_loss = -torch.mean(pg_obj)

    if ref_model is not None and kl_coeff:
        num_tokens = torch.tensor(
            [max(1, tokenizer.encode(prompt + " " + s["text"]).__len__()
                  - len(tokenizer.encode(prompt))) for s in samples],
            device=device, dtype=new_logps.dtype,
        )
        kl_loss = kl_coeff * torch.mean((new_logps - torch.stack(roll_ref_logps)) / num_tokens)
    else:
        kl_loss = torch.tensor(0.0, device=device)

    return {
        "loss_tensor": pg_loss + kl_loss,
        "pg_loss": pg_loss.item(),
        "kl_loss": kl_loss.item(),
        "rewards": roll_rewards,
        "adv_std": advantages.std().item(),
        "zero_adv_fraction": float((rewards.std() == 0).item()),
        "entropy_avg": torch.stack(roll_entropies).mean().item(),
        "policy_ratio": ratio.mean().item(),
    }
```

In practice, the old log-probabilities and new log-probabilities should be computed on identical tokenized rollouts (the sketch re-tokenizes the prompt plus text only to keep the sample self-contained; production code should store the original `token_ids` and `prompt_len`, as in Chapter 6's `compute_grpo_loss`) [1].

## Key takeaways

- GRPO loss is a noisy sanity check; the interpretable progress signals are moving-average reward, response length, advantage spread, and periodic evaluation accuracy.
- `adv_avg` is zero by construction (normalization check); `adv_std` near 1 indicates a healthy gradient, near 0 indicates a vanished signal.
- Zero-advantage groups (all rewards equal) consume rollout compute but produce no update; track their fraction and filter such prompts.
- Entropy near 0 signals deterministic collapse; entropy approaching $\log|V|$ signals random instability; moderate entropy with rising reward is healthy exploration.
- Clipped policy ratios from PPO, $\min(A\rho, A\operatorname{clip}(\rho,1-\epsilon,1+\epsilon))$, limit one-step movement; DeepSeek-R1's $\epsilon = 10$ is very weak clipping compared with common PPO values of 0.1–0.2.
- The KL term $\beta D_{\text{KL}}(\pi_\theta \| \pi_{\text{ref}})$ constrains long-run drift; the book's summed-log-prob surrogate is biased and length-sensitive and can cause collapse after reward zeroing, whereas the Schulman $k_3$ estimator and importance-weighted variants are principled fixes.
- Many recent systems omit KL for math RLVR and rely on ratio clipping plus telemetry.
- Explicit format rewards shape `<think>` tag usage, but unconditional format rewards can crowd out correctness; weight them low or condition them on correctness, and train tags only on models familiar with them.

## Chapter exam

Pass bar: compute each diagnostic and loss term by hand, and write the improved objective from memory — see [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1
A four-rollout group has rewards `[1, 1, 0, 0]` and format rewards `[1, 1, 1, 0]` with `format_reward_weight=0.5` (unconditional). Compute the total rewards, advantages (unbiased std), zero-advantage fraction, and explain whether training signal exists.

> [!success]- Show solution
> **Answer:** Total rewards are `[1.5, 1.5, 0.5, 0.0]`. Mean $= 0.875$, sample std $= \sqrt{\frac{(0.625)^2+(0.625)^2+(0.375)^2+(0.875)^2}{3}} = \sqrt{\frac{1.5625}{3}} \approx 0.7217$. Advantages are approximately `[+0.866, +0.866, -0.520, -1.212]`. The zero-advantage fraction is 0 because rewards are not all equal; a learning signal exists.
>
> **Why:** Even the wrong-but-tagged rollout (0.5) contributes a negative advantage; the group has contrast. If the format reward were conditioned on correctness, the total rewards would be `[1.5, 1.5, 0, 0]` and the wrong-tagged rollout would tie the wrong-untagged one.

### Question 2
Given new log-probs `[-8.0, -21.0, -15.0]`, old log-probs `[-9.0, -20.0, -15.0]`, advantages `[+1.0, -1.0, +0.5]`, and `clip_eps=0.2`, compute the ratios, clipped ratios, per-sample objective terms, and final clipped loss.

> [!success]- Show solution
> **Answer:** Ratios: `exp(1)=2.718`, `exp(-1)=0.368`, `exp(0)=1.0`. Clipped ratios: `[1.2, 0.8, 1.0]`.
> Terms: sample 1: min(`2.718×1`, `1.2×1`) = 1.2; sample 2: min(`0.368×(-1)`, `0.8×(-1)`) = min(-0.368, -0.8) = -0.8; sample 3: min(`1.0×0.5`, `1.0×0.5`) = 0.5.
> Objective mean $= (1.2 - 0.8 + 0.5)/3 = 0.3$; clipped loss $= -0.3$.
>
> **Why:** For positive advantage the min caps an over-increase at the 1+ε boundary. For negative advantage and a ratio below 1−ε, the min selects the clipped branch (ratio fixed at 0.8, a constant), which zeroes the gradient incentive to keep pushing a bad rollout's probability lower once it has already dropped beyond the allowed range. The min is the pessimistic surrogate bound that prevents both directions of over-optimization.

### Question 3
Why does the book's KL surrogate `kl_coeff * mean(logps - ref_logps)` grow with response length, and how does that distort training?

> [!success]- Show solution
> **Answer:** `logps` and `ref_logps` are sums of per-token log-probabilities over the answer; adding more tokens adds terms to the difference, so the magnitude (positive or negative) scales roughly with $T$. If the current policy is drifting away from the reference, longer sequences accumulate a larger penalty, and the optimizer can either be pushed toward longer outputs (if extra tokens reduce the difference) or forced into truncation (if it increases it), creating an unstable length bias unrelated to correctness.
>
> **Why:** KL divergence is a per-position expected quantity; summing over a sampled sequence without normalization estimates a length-scaled quantity, not a fixed divergence. Length-normalizing by token count or applying token-level $k_3$ with policy samples fixes the scale.

### Question 4
A training run shows `reward_avg` climbing from 0.1 to 0.75 while `avg_response_len` climbs from 100 to 1,024 (the token cap) and evaluation accuracy stalls. What is happening and what two changes would you test first?

> [!success]- Show solution
> **Answer:** The model is likely exploiting length: with summed sequence log-probabilities and/or a length-heavy KL term, longer responses accumulate more gradient or can reach answers within the cap, while accuracy no longer improves. First enable (or strengthen) ratio clipping and evaluate a length-normalized KL or omitted KL; second lower the token cap or add length-aware advantage normalization / token-level loss (DAPO-style) and track whether accuracy recovers.
>
> **Why:** The book's baseline run showed response length increasing then falling with accuracy, and the KL run showed length growing to the cap during collapse. Length is a confounder in sequence-level objectives; clipping controls policy step size while length normalization removes the explicit length incentive.

### Question 5
Explain the difference between the reference policy used for the KL term and the reference policy used for the clipped ratio in the book's implementation, including how often each is refreshed.

> [!success]- Show solution
> **Answer:** The clipping reference (old behavior policy) is a recent snapshot whose log-probabilities are computed when the rollouts are sampled, and it is effectively refreshed frequently (in the book's script, at each outer batch; in DeepSeek-R1, after each large pool of minibatches; in the KL explanation, the reference is refreshed roughly every 400 steps). The KL reference model is the original model at the start of training, kept frozen (or replaced only rarely). They serve different purposes: clipping bounds one-step movement relative to the sampling policy, while KL bounds long-horizon drift from the initial weights.
>
> **Why:** Mixing them causes subtle bugs: computing `old_logps` with the frozen KL reference instead of the actual rollout policy produces wrong importance ratios, and using the rollout snapshot as the KL reference removes the anchor to the pretrained model.

### Question 6
The book reports that after adding a KL term with `kl_coeff=0.02`, accuracy collapsed to 0% around step 200. Walk through the causal chain.

> [!success]- Show solution
> **Answer:** The summed-log-prob surrogate is length-sensitive and biases responses longer until they hit the token cap. Around step 200 generated responses exceed the cap or become malformed, so the verifier returns 0 for all rollouts. With all rewards zero, advantages are zero and the policy gradient term vanishes. The KL term alone remains; minimizing `new_logps - ref_logps` on fixed old-policy sampled tokens pushes down the model's probability of those sampled tokens, flattening and randomizing the next-token distribution (rising entropy). Generated text becomes random, accuracy stays 0%, and the loss diverges.
>
> **Why:** The surrogate is not a true KL expectation under the current policy; when the reinforcement signal disappears, the remaining surrogate gradient is free to optimize a degenerate objective, turning a regularizer into a destabilizer.

### Question 7
Design a robust telemetry dashboard for a 500-step GRPO run with 30-second logging granularity. List the metrics, derived signals, and three automated alerts you would trigger.

> [!success]- Show solution
> **Answer:** Log per step: `reward_avg`, `avg_response_len`, `loss`, `pg_loss`, `kl_loss`, `adv_mean`, `adv_std`, `zero_adv_fraction`, `entropy_avg`, `policy_ratio`, and periodic `eval_acc` every 50 steps. Derived: moving averages over the last 25% of window, response-length slope, ratio mean and 95th percentile, entropy trend. Alerts: (1) `zero_adv_fraction > 0.5` over 20 steps (no learning signal); (2) `entropy_avg` drops below 0.3 or doubles over a 50-step window (collapse or randomness); (3) `eval_acc` falls by more than 5 points from its running max while `avg_response_len` hits the cap (instability/truncation failure). Also stop when `reward_avg` consistently exceeds 0.95.
>
> **Why:** Each alert maps to a known failure mode in the chapter: zero-advantage saturation, entropy collapse/explosion, and length-driven benchmark regression. The dashboard combines relative signals (adv_std, ratio) with absolute anchors (eval_acc) because GRPO loss alone is uninformative.

### Question 8
Why is `reward_format` computed on generated tokens (`token_ids[prompt_len:]`) rather than the full sequence, and why must `<think>` be a single token ID (151667) for the reward function to work?

> [!success]- Show solution
> **Answer:** The prompt template itself contains the instructions and possibly the literal tags, so scanning the full sequence would find tag tokens in the prompt and return 1.0 even when the model never emits them. Restricting to `token_ids[prompt_len:]` checks only the answer. The reward function searches for integer token IDs `151667` and `151668` using `.index()`; if `<think>` were split into subword tokens `[13708, 766, 29]`, the single-ID search would never find it and the format reward would always be 0.0 (catching `ValueError`).
>
> **Why:** Token-level format checks depend on the tokenizer's treatment of special tokens; adding them as reserved special tokens or using the reasoning tokenizer guarantees a single stable ID per tag, keeping reward computation fast and exact.

## References

[1] Sebastian Raschka (2026). *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. — Chapter 7: GRPO training diagnostics, advantage and entropy tracking, clipped policy ratios, KL loss term, format rewards, and post-R1 GRPO modifications.

[2] John Schulman, Filip Wolski, Prafulla Dhariwal et al. (2017). *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. https://arxiv.org/abs/1707.06347 — Introduces the clipped surrogate objective and KL-penalized formulations that GRPO adapts to sequence-level rewards.

[3] Zhihong Shao, Peiyi Wang, Qihao Zhu et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — Original GRPO formulation including the KL divergence term against the reference policy.

[4] DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — Large-scale GRPO with weak clipping ($\epsilon = 10$), reference refresh cadence, and `<think>` token conventions.

**Next chapter:** With a stable RL objective in hand, the final stage asks how to obtain strong reasoning cheaply in small models — distillation from a frontier teacher plus batched execution for throughput: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/03_Distilling_Reasoning_Models_And_Batched_Inference|03 — Distilling reasoning models and batched inference]].
