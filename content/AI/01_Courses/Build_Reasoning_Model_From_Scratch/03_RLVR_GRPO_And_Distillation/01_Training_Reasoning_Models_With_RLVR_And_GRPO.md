---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026), Chapter 6 (pp. 204–249)"
  - "Ouyang et al. (2022) — Training language models to follow instructions with human feedback"
  - "Shao et al. (2024) — DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models"
  - "DeepSeek-AI (2025) — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
  - "Schulman et al. (2017) — Proximal Policy Optimization Algorithms"
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/02_Self_Refinement_And_Log_Probability_Scoring|02 — Self-refinement and log-probability scoring]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards|02 — Improving GRPO: clipping, KL, and format rewards]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and outcome graders]]"
tags:
  - ai
  - reinforcement-learning
  - rlvr
  - grpo
  - reasoning-models
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Training reasoning models with RLVR and GRPO

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|03 — RLVR, GRPO, and distillation]] · Prev: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/02_Self_Refinement_And_Log_Probability_Scoring|02 — Self-refinement and log-probability scoring]] · Next: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards|02 — Improving GRPO: clipping, KL, and format rewards]]

> [!abstract] Abstract
> Reinforcement learning (RL) turns a pretrained next-token predictor into a reasoning model by optimizing whole generated answers rather than individual token targets [1]. Whereas RL with human feedback (RLHF) trains a separate reward model on pairwise human rankings and then optimizes against it [2], reinforcement learning with verifiable rewards (RLVR) replaces the learned judge with a deterministic checker — for example a math answer verifier — that returns 1 for a correct formatted solution and 0 otherwise [1][4]. Group Relative Policy Optimization (GRPO), introduced in DeepSeekMath [3], eliminates PPO's value network by sampling a group of $G$ rollouts per prompt, normalizing each reward relative to the group's mean and standard deviation, and weighting sequence-level log-probabilities by the resulting advantage [1][3]. The book implements this from scratch on a Qwen3 0.6B base model over 12,000 non-overlapping MATH problems, reaching 47.4% MATH-500 accuracy after only 50 steps versus 15.2% for the base model [1].

**In one sentence:** RLVR replaces a learned human-preference judge with a deterministic verifier, and GRPO turns the resulting sparse correct/incorrect labels into dense-enough learning signals by comparing multiple sampled answers to the same prompt against one another.

**If you remember only one thing:** The learning signal is *relative within a group*: if every rollout for a prompt gets the same reward, the advantage is identically zero and the model learns nothing from that step.

> [!info] New to RL for LLMs?
> Think of a chef running a small delivery kitchen. Each day one customer order arrives (the prompt). The chef tries several recipe variations (the rollouts), serves the dishes (the completions), and only hears from the customer after the whole meal (the verifiable reward). Rather than absolute scores, the chef compares the dishes against each other — "which variation beat the others today?" — and nudges the cooking style toward what worked. That is GRPO: the group comparison is the advantage, and no separate "dining critic" (value network) is consulted mid-cooking.

```mermaid
flowchart TD
    P["Prompt from MATH train"] --> G["Sample G rollouts with temperature + top-p"]
    G --> V["Deterministic verifier: reward_rlvr (0 or 1)"]
    V --> A["Group-normalized advantage A_i = (r_i - mean) / (std + eps)"]
    G --> L["Sequence log-probabilities under current policy"]
    A --> LOSS["Policy gradient loss = -mean(A_i * logp_i)"]
    L --> LOSS
    LOSS --> B["Backward pass + gradient clipping"]
    B --> U["AdamW weight update"]
    U --> P
```

*Figure 1: The five-stage GRPO loop for RLVR without the KL term and without ratio clipping — the baseline implemented in Chapter 6. The KL penalty, clipped ratios, and format rewards extend this core in the following chapter.*

## 1. Inference-time scaling versus training-time scaling

Inference-time scaling spends more computation per generated answer by sampling multiple candidates, voting, or refining a draft [1]. Training-time scaling instead spends more computation up front to change the model's weights so that future answers are better. The two are complementary: an RL-trained reasoning model can still be sampled with self-consistency or refined at deployment time [1].

RL for LLMs is usually a post-training stage applied on top of a pretrained model, often after instruction fine-tuning. There are two common RL objectives: reasoning training, which rewards answer correctness on complex tasks, and preference tuning, which rewards favored response styles [1]. DeepSeek-R1 demonstrated that reasoning RL can even be applied directly to a base model with no instruction tuning or preference tuning, producing clear reasoning behavior though lower final accuracy than the full pipeline [4]. The book follows that minimalist setup to isolate the effect of RLVR itself.

## 2. RLHF and the shift to verifiable rewards

In classical RLHF, as introduced by InstructGPT, a prompt is sampled and the model produces several responses; human annotators rank them pairwise by preference; a reward model initialized from an LLM is trained to output scalar quality scores; then the policy LLM is updated using those reward scores inside an RL objective [1][2]. This is a two-stage pipeline with two large models to train and maintain.

RLVR collapses the pipeline into one loop [1]. The reward comes from a deterministic verifier that compares the final extracted answer to a reference answer. For math, the reward function requires both correctness and the `\boxed{}` format (via `fallback=None`), giving an implicit format constraint [1]. The same structure applies to code tasks if the verifier compiles or executes generated code in a secure sandbox — a substantial systems requirement the book excludes [1].

*Table 1: RLHF versus RLVR for post-training LLMs.*

| Dimension | RLHF [2] | RLVR [1][4] |
|---|---|---|
| Reward source | Learned reward model (itself an LLM) | Deterministic verifier (math answer check, code compile/test) |
| Supervision cost | Human preference collection + reward-model training | Automatic given reference solution |
| Noise | Human annotator variability, reward-model bias | Reproducible; same output always gives same label |
| Domain scope | Open-ended, any preference | Restricted to verifiable domains (math, code, logic) |
| Failure mode | Reward hacking of judge style | Reward hacking of answer format or spurious shortcuts |
| DeepSeek-R1 outcome | Not used for reasoning training | Strong reasoning from outcome rewards alone [4] |

RLVR's determinism is its decisive advantage: the same output receives the same reward every time, and rewards scale automatically to any number of sampled solutions without new human labels [1][4].

> [!question]- Think first: Could you apply RLVR to an open-ended essay-writing task? What breaks?
> **Solution:** An essay has no deterministic checker that maps a response to a correct/incorrect label, so RLVR has no reward to compute. You would need a learned reward model (back to RLHF) or a rubric-based LLM judge with its own biases and cost. RLVR is confined to tasks with a reliable programmatic verification procedure.

## 3. Why GRPO instead of PPO

PPO is the standard policy-gradient algorithm used in RLHF [5]. It requires a separate value model (critic) to estimate the expected return at each token and compute advantages via generalized advantage estimation — an extra network often comparable in size to the policy, doubling memory and much of the compute [1][3]. GRPO, proposed in DeepSeekMath [3], removes the value network entirely. It samples a group of $G$ answers for the same prompt and defines the baseline as the group's mean reward, so advantages are computed purely from relative performance among the sampled answers [1][3].

This has two consequences. First, memory drops because only the policy (and, when enabled, a frozen reference model) must be kept [1]. Second, the quality of the learning signal depends on reward spread within the group: a group of all-correct or all-incorrect answers has zero variance and therefore zero gradient.

The term "policy" here simply means the LLM being trained; a "rollout" is one complete generated answer for a prompt, and a "completion" is its resulting text [1].

## 4. Loading the model, tokenizer, and MATH training split

The book loads the Qwen3 0.6B base model and trains on 12,000 MATH problems explicitly filtered to exclude every MATH-500 test problem, preventing data leakage [1]. Each record carries `problem` (the prompt), `answer` (the verifier target), `solution` (a worked reference), and metadata such as `level` and `type` [1]. The reference `solution` is deliberately ignored during training: scoring intermediate steps against one canonical solution would overconstrain valid alternative derivations and encourage style imitation.

```python
import json, requests
from pathlib import Path

def load_math_train(local_path="math_train.json", save_copy=True):
    local_path = Path(local_path)
    url = ("https://raw.githubusercontent.com/rasbt/math_full_minus_math500/"
           "refs/heads/main/math_full_minus_math500.json")
    if local_path.exists():
        return json.loads(local_path.read_text(encoding="utf-8"))
    r = requests.get(url, timeout=30)
    r.raise_for_status()
    data = r.json()
    if save_copy:
        local_path.write_text(json.dumps(data, indent=2), encoding="utf-8")
    return data

math_train = load_math_train()
assert len(math_train) == 12000
```

## 5. Sampling rollouts

Rollouts are generated with temperature scaling and top-p filtering, using a KV cache for efficiency [1]. The generation function must not be decorated with `@torch.inference_mode()`, because later training needs autograd; `@torch.no_grad()` disables gradient tracking during sampling while leaving the model compatible with backward passes [1].

```python
from reasoning_from_scratch.qwen3 import KVCache

@torch.no_grad()
def sample_response(
    model, tokenizer, prompt, device,
    max_new_tokens=512, temperature=0.8, top_p=0.9,
):
    input_ids = torch.tensor(tokenizer.encode(prompt), device=device)
    cache = KVCache(n_layers=model.cfg["n_layers"])
    model.reset_kv_cache()
    logits = model(input_ids.unsqueeze(0), cache=cache)[:, -1]

    generated = []
    for _ in range(max_new_tokens):
        if temperature and temperature != 1.0:
            logits = logits / temperature
        probas = top_p_filter(torch.softmax(logits, dim=-1), top_p)
        next_token = torch.multinomial(probas.cpu(), num_samples=1).to(device)
        token_id = next_token.item()
        generated.append(token_id)
        if tokenizer.eos_token_id is not None and token_id == tokenizer.eos_token_id:
            break
        logits = model(next_token, cache=cache)[:, -1]

    full_token_ids = torch.cat([
        input_ids,
        torch.tensor(generated, device=device, dtype=input_ids.dtype),
    ])
    return full_token_ids, input_ids.numel(), tokenizer.decode(generated)
```

Including the end-of-sequence token in the rollout matters: without it, long RL runs can unlearn how to stop generating [1].

## 6. Deterministic verifiable reward

The reward is binary. An answer earns 1.0 only if the final candidate is extractable (by default from `\boxed{}` because `fallback=None`) and grades equal to the ground truth; otherwise it earns 0.0 [1].

```python
def reward_rlvr(answer_text, ground_truth):
    extracted = extract_final_candidate(answer_text, fallback=None)
    if not extracted:
        return 0.0
    return float(grade_answer(extracted, ground_truth))
```

For the four illustrative rollouts with ground truth `83`:

*Table 2: Verifiable rewards on four illustrative rollouts.*

| Rollout | Extracted | Correct? | Reward |
|---|---|---|---|
| `\boxed{83}` | 83 | yes | 1.0 |
| `The correct answer is \boxed{83}` | 83 | yes | 1.0 |
| `The final answer is 83` | none (no `\boxed{}`) | yes but unformatted | 0.0 |
| `We get \boxed{38}` | 38 | no | 0.0 |

The third row is the implicit format constraint: correct arithmetic in the wrong format still receives zero reward, which pushes the model toward emitting `\boxed{}` answers reliably.

## 7. Group-normalized advantages

The advantage converts absolute rewards into relative signals within the group [1]:

$$A_i = \frac{r_i - \mu_r}{\sigma_r + \epsilon}$$

- $r_i$: verifiable reward of the $i$-th rollout, typically 0 or 1.
- $\mu_r = \frac{1}{G}\sum_j r_j$: mean reward in the group for this prompt.
- $\sigma_r$: standard deviation of the group rewards.
- $\epsilon$ (e.g. $10^{-4}$): numerical stabilizer preventing division by zero.
- $A_i$: advantage; positive increases the rollout's likelihood, negative decreases it, near zero has little effect.

For rewards `[1, 1, 0, 0]`, the mean is 0.5 and population standard deviation 0.5, giving advantages `[+0.8659, +0.8659, -0.8659, -0.8659]` (PyTorch's `std()` is unbiased by default, dividing by $G-1$, giving 0.5774 for this tensor, hence 0.5/0.5774 ≈ 0.866) [1].

> [!warning] Production / technical rigor note
> If all $G$ rewards are equal, $\sigma_r = 0$ and the centered numerator is also 0, so every advantage is exactly zero and the policy gradient loss is zero. This is not a bug: it is GRPO telling you there is no relative signal in that group. If rewards are all 1, stop or increase difficulty; if all 0, sampling more rollouts or a harder-to-answer format may be needed to create contrast. Chapter 7's advanced metrics track the zero-advantage fraction explicitly [1].

## 8. Sequence-level log-probabilities

GRPO applies one reward and one advantage to the entire rollout, so the corresponding likelihood is the *sum* of answer-token log-probabilities, not the length-normalized average used by the inference-time scorer [1]. Summed log-probabilities grow more negative with length, which implicitly prefers shorter correct answers unless longer reasoning earns a higher reward.

$$\log \pi_\theta(y \mid x) = \sum_{t=1}^{T_y} \log \pi_\theta(y_t \mid x, y_{<t})$$

- $x$: prompt tokens; $y_{1:T_y}$: generated answer tokens (prompt excluded).
- $\pi_\theta$: current policy (the LLM with parameters $\theta$).
- The sum runs from the first generated answer token to the end of the rollout.

```python
def sequence_logprob(model, token_ids, prompt_len):
    logits = model(token_ids.unsqueeze(0)).squeeze(0).float()
    logprobs = torch.log_softmax(logits, dim=-1)
    selected = logprobs[:-1].gather(
        1, token_ids[1:].unsqueeze(-1)
    ).squeeze(-1)
    return torch.sum(selected[prompt_len - 1:])
```

The returned tensor carries `grad_fn=<SumBackward0>`, meaning gradients flow from the summed log-probability back to the model weights [1]. `gather` avoids building explicit index ranges and is faster on GPUs. For the four illustrative rollouts, the sequence log-probabilities are $-7.9243$, $-20.1546$, $-16.6130$, and $-23.3677$; shorter rollouts generally score higher unless their content is very unlikely [1].

## 9. The GRPO policy gradient loss

The loss maximizes advantage-weighted log-probabilities. PyTorch optimizers minimize, so the book negates the objective and averages across the group [1]:

$$\mathcal{L}_{\text{GRPO}}(\theta) = -\frac{1}{G}\sum_{i=1}^{G} A_i \sum_{t=1}^{T_i} \log \pi_\theta(y_t^{(i)} \mid x^{(i)}, y_{<t}^{(i)})$$

- $G$: number of rollouts per prompt (the "group"). Note the book occasionally writes $N$; both denote group size.
- $A_i$: group-normalized advantage for rollout $i$, detached from the graph so gradients do not flow through reward normalization.
- $T_i$: number of generated tokens in rollout $i$.
- Inner sum: sequence log-probability of rollout $i$.
- Outer mean with negative sign: minimize by increasing likelihood of positive-advantage rollouts and decreasing likelihood of negative-advantage ones.

This simplified objective is essentially REINFORCE with group-normalized advantages; Chapter 7 adds PPO-style ratio clipping and a KL term to recover the full GRPO objective [1].

**Bad:** computing a separate advantage from an all-correct or all-incorrect group and expecting the optimizer to "reinforce correctness" anyway; the centered numerator is zero and no gradient flows.

**Good:** checking reward spread per group, skipping or resampling groups with zero variance, and logging average reward, advantage standard deviation, and response length alongside the loss [1].

```python
def compute_grpo_loss(
    model, tokenizer, example, device,
    num_rollouts=4, max_new_tokens=512,
    temperature=0.8, top_p=0.9,
):
    assert num_rollouts >= 2
    roll_logps, roll_rewards, samples = [], [], []
    prompt = render_prompt(example["problem"])

    was_training = model.training
    model.eval()
    for _ in range(num_rollouts):
        token_ids, prompt_len, text = sample_response(
            model=model, tokenizer=tokenizer, prompt=prompt, device=device,
            max_new_tokens=max_new_tokens, temperature=temperature, top_p=top_p,
        )
        reward = reward_rlvr(text, example["answer"])
        logp = sequence_logprob(model, token_ids, prompt_len)
        roll_logps.append(logp)
        roll_rewards.append(reward)
        samples.append({
            "text": text,
            "reward": reward,
            "gen_len": token_ids.numel() - prompt_len,
        })
    if was_training:
        model.train()

    rewards = torch.tensor(roll_rewards, device=device)
    advantages = (rewards - rewards.mean()) / (rewards.std() + 1e-4)
    logps = torch.stack(roll_logps)
    pg_loss = -(advantages.detach() * logps).mean()

    return {
        "loss": pg_loss.item(),
        "pg_loss": pg_loss.item(),
        "rewards": roll_rewards,
        "advantages": advantages.detach().cpu().tolist(),
        "samples": samples,
        "loss_tensor": pg_loss,
    }
```

Notice `model.eval()` during rollout sampling and restoration of `model.train()` afterward: dropout and other training-mode stochasticity are disabled while generating, then re-enabled for the optimizer step [1].

## 10. Full PyTorch training loop and checkpoint evaluation

The surrounding loop is an ordinary PyTorch loop — zero gradients, compute GRPO loss, backward, clip gradient norm to 1.0, optimizer step, log metrics, save checkpoints periodically and on `KeyboardInterrupt` [1]. Only the loss computation differs from supervised training.

```python
import time

def train_rlvr_grpo(
    model, tokenizer, math_data, device,
    steps=None, num_rollouts=4, max_new_tokens=512,
    temperature=0.8, top_p=0.9, lr=1e-5,
    checkpoint_every=50, checkpoint_dir=".",
    csv_log_path=None,
):
    if steps is None:
        steps = len(math_data)

    optimizer = torch.optim.AdamW(model.parameters(), lr=lr)
    model.train()
    current_step = 0

    for step in range(steps):
        optimizer.zero_grad()
        current_step = step + 1
        example = math_data[step % len(math_data)]

        stats = compute_grpo_loss(
            model=model, tokenizer=tokenizer, example=example, device=device,
            num_rollouts=num_rollouts, max_new_tokens=max_new_tokens,
            temperature=temperature, top_p=top_p,
        )

        stats["loss_tensor"].backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        optimizer.step()

        reward_avg = torch.tensor(stats["rewards"]).mean().item()
        avg_resp_len = sum(s["gen_len"] for s in stats["samples"]) / len(stats["samples"])
        print(
            f"[Step {current_step}/{steps}] loss={stats['loss']:.4f} "
            f"reward_avg={reward_avg:.3f} avg_resp_len={avg_resp_len:.1f}"
        )
        if checkpoint_every and current_step % checkpoint_every == 0:
            save_checkpoint(model, checkpoint_dir, current_step)

    return model

def save_checkpoint(model, checkpoint_dir, step, suffix=""):
    checkpoint_dir = Path(checkpoint_dir)
    checkpoint_dir.mkdir(parents=True, exist_ok=True)
    suffix = f"-{suffix}" if suffix else ""
    path = checkpoint_dir / f"qwen3-0.6B-rlvr-grpo-step{step:05d}{suffix}.pth"
    torch.save(model.state_dict(), path)
    return path
```

In the book's illustrative 50-step run (interrupted early at step 7), `reward_avg` fluctuates between 0.000 and 0.500 with `num_rollouts=4`, where 0.5 means two of four rollouts were correct [1]. Loss values are noisy and should not be over-interpreted: all-correct or all-wrong reward groups produce near-zero loss and no update.

Saved checkpoints are plain `state_dict` files and load with `model.load_state_dict(torch.load(path))`; they then plug directly into the Chapter 3 MATH-500 verifier evaluation script [1].

## 11. Empirical outcome and limitations of the baseline

*Table 3: MATH-500 accuracy for base, reasoning, and Chapter 6 GRPO models (Raschka 2026, Table 6.1).*

| Model | Training step | Max tokens during training | Rollouts | MATH-500 accuracy | Average eval tokens |
|---|---|---|---|---|---|
| Base Qwen3 0.6B | — | — | — | 15.2% | 78.85 |
| Reasoning Qwen3 0.6B | — | — | — | 48.2% | 1369.79 |
| GRPO (no KL, unclipped) | 50 | 256 | 4 | 43.2% | 560.22 |
| GRPO (no KL, unclipped) | 50 | 512 | 4 | 45.6% | 579.81 |
| GRPO (no KL, unclipped) | 50 | 512 | 8 | 47.4% | 586.11 |

Fifty steps already lift the base model from 15.2% to 47.4%, close to the official reasoning variant's 48.2% [1]. The GRPO answers are much shorter on average (586 versus 1,370 tokens) because training capped rollouts at 512 tokens; the model is forced to reach a boxed answer within that budget or forgo reward [1]. Increased max tokens, more rollouts per prompt, and longer training can improve accuracy, but the original unclipped GRPO objective becomes unstable over long runs and accuracy can actually decline [1]. That instability motivates the next chapter's diagnostics and stabilizers.

> [!question]- Think first: With `num_rollouts=4`, what does a logged `reward_avg` of 0.25 imply about the advantages and the gradient step?
> **Solution:** One rollout is correct (reward 1) and three are incorrect (reward 0), so the correct rollout gets a positive advantage and all three incorrect rollouts share a negative advantage: the mean-centered advantages sum to zero, and the update raises the probability of the single correct rollout while lowering the three incorrect ones. The gradient norm is nonzero and the model receives a useful relative signal.

The next question tests whether binary verifiable rewards are enough when fine-grained scalar feedback is unavailable.

> [!question]- Think first: Why does GRPO work with only a binary 0/1 reward, when standard RLHF often needs fine-grained scalar rewards?
> **Solution:** GRPO only needs sufficient spread within a group to create relative ordering. Binary rewards with mixed correctness naturally yield two advantage levels (+ and −), which suffice to push likely-correct trajectories up and incorrect ones down. Fine-grained rewards help when all rollouts are equally correct (reward saturation), but they are not required to obtain a usable gradient.

## Key takeaways

- RL turns next-token predictors into reasoning models by optimizing whole outputs; RLHF uses a learned reward model on human rankings, RLVR uses a deterministic verifier on reference answers.
- DeepSeek-R1 popularized RLVR with math and code rewards applied directly to base models, demonstrating strong reasoning without human preference data [4].
- GRPO removes PPO's value network by sampling a group of $G$ rollouts per prompt and using the group mean reward as the baseline.
- Verifiable rewards are binary and format-sensitive: a correct answer missing `\boxed{}` receives zero in the book's implementation.
- Advantages $A_i = (r_i - \mu_r)/(\sigma_r + \epsilon)$ are zero when all group rewards agree, producing no update; nonzero spread is the prerequisite for learning.
- GRPO uses summed (sequence-level) answer log-probabilities weighted by advantages, sign-flipped for PyTorch's minimizer.
- Rollout generation uses `@torch.no_grad()` with KV cache, temperature, top-p, and must allow the EOS token; training switches to `model.train()` for the update.
- A 50-step GRPO run on 12,000 non-overlapping MATH problems lifts Qwen3 0.6B from 15.2% to 47.4% on MATH-500, nearly matching the reference reasoning model with far shorter responses.

## Chapter exam

Pass bar: derive and code each stage from memory — see [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1
A prompt receives four rollouts with rewards `[1, 0, 0, 0]`. Compute the group-centered advantages using $\epsilon = 10^{-4}$ and sample standard deviation, and describe the resulting policy update.

> [!success]- Show solution
> **Answer:** Mean $= 0.25$. Sample standard deviation (unbiased, $n-1=3$) is $\sqrt{\frac{(0.75)^2 + 3(0.25)^2}{3}} = \sqrt{0.25} = 0.5$. Advantages are $0.75/0.5001 \approx +1.4997$ for the correct rollout and $-0.25/0.5001 \approx -0.4999$ for each incorrect rollout (they sum to zero). The optimizer increases the sequence log-probability of the correct rollout and decreases that of the three incorrect rollouts.
>
> **Why:** Center and scale relative to the group; a single correct answer gets a larger positive push than it would under all-correct conditions because it stands out from the group.

### Question 2
Explain the difference between `avg_logprob_answer` (Chapter 5) and `sequence_logprob` (Chapter 6). Why does GRPO use the latter?

> [!success]- Show solution
> **Answer:** `avg_logprob_answer` sums answer-token log-probabilities and divides by answer length; `sequence_logprob` returns the raw sum over answer tokens. GRPO assigns one reward/advantage to the whole sequence, so the likelihood term must represent the whole sequence; length normalization would rescale gradients so longer and shorter rollouts contribute unevenly, which is not part of the original GRPO formulation.
>
> **Why:** Length normalization is useful for comparing candidates at inference time but changes the policy objective at training time. Summed log-probabilities implicitly prefer shorter solutions unless longer reasoning earns higher reward.

### Question 3
What happens in `compute_grpo_loss` if `num_rollouts=1`? Why is the assertion `num_rollouts >= 2` necessary?

> [!success]- Show solution
> **Answer:** With one rollout the group has a single reward, so centered advantage is $(r - r)/(0+\epsilon) = 0$ and the loss is zero; no learning occurs. PyTorch's `std()` on a one-element tensor is NaN (unbiased correction divides by zero), so besides producing no signal, the code would propagate NaN. Hence at least two rollouts (and in practice 4–8) are required.
>
> **Why:** GRPO is a *group-relative* algorithm: relative comparison needs at least two samples, and variance estimation needs more than one sample for a stable denominator.

### Question 4
Why must `sample_response` be decorated with `@torch.no_grad()` rather than `@torch.inference_mode()`, and why is `model.eval()` used inside `compute_grpo_loss`?

> [!success]- Show solution
> **Answer:** `@torch.inference_mode()` puts tensors into inference mode in a way that makes later autograd operations on the same model/context incompatible; `@torch.no_grad()` simply skips gradient recording during sampling while leaving the model fully usable for the subsequent backward pass. `model.eval()` disables training-mode stochasticity (dropout) during rollout generation so sampled tokens match evaluation behavior; the code restores `model.train()` before returning the loss for the optimizer step.
>
> **Why:** Sampling and training happen in the same function on the same model; mixing inference mode or training-mode dropout between them causes either runtime errors or distribution mismatch between rollouts and policy updates.

### Question 5
A team reports that GRPO loss is "near zero after 3 steps, so training has converged." Evaluate this claim.

> [!success]- Show solution
> **Answer:** Near-zero loss can mean convergence, but it more often means every rollout in the group got the same reward (all 0 or all 1), making advantages zero. Check `reward_avg`: if it is 0.0 or 1.0, the group has no contrast and no gradient. If `reward_avg` is intermediate and `adv_std` is nonzero yet loss is near zero, then the advantage-weighted log-probabilities may simply cancel. Track average reward, advantage standard deviation, response length, and evaluation accuracy together.
>
> **Why:** GRPO loss is a signed weighted average with mean-zero advantages; its scale reflects relative advantage differences, not progress toward a target like cross-entropy. Loss is mainly a sanity check [1].

### Question 6
Design a verifier-improvement that gives 0.5 for a correct but unboxed answer while preserving the incentive for `\boxed{}`. What risk does this introduce?

> [!success]- Show solution
> **Answer:** Return 1.0 for correct and boxed, 0.5 for correct but not boxed, and 0.0 otherwise (extract with `fallback="number_only"` as a secondary path). Risk: partial credit for unformatted answers can let the model saturate reward without learning the requested format, and if a problem is mostly solved already, the binary contrast within a group can shrink (all 0.5 or 1.0), weakening or distorting the advantage signal during early training.
>
> **Why:** The book's `fallback=None` uses format as a gate: format and correctness are coupled, so a nonzero reward implies both. Partial credit decouples them and should be evaluated against the format-accuracy trade-off on a benchmark.

### Question 7
Compare the compute trade-offs of PPO (with a value model) and GRPO for LLM reasoning on a single 24 GB GPU.

> [!success]- Show solution
> **Answer:** PPO keeps a policy, a value network (often same size as the policy), and typically a reference reward model, plus reward-model training infrastructure — memory heavy and complex. GRPO keeps only the policy (plus optional frozen reference model for KL), uses group sampling to replace the value function, and needs no reward model under RLVR. The cost shifts to generating $G$ rollouts per step, which is slower wall-clock but far lighter in parameter memory, making GRPO practical on smaller hardware.
>
> **Why:** Removal of the critic trades parameter memory for sequence-generation FLOPs; on consumer or single-GPU setups with a 0.6B–7B policy, that trade is decisive and explains GRPO's popularity for RLVR [1][3].

## References

[1] Sebastian Raschka (2026). *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. — Chapter 6: RLHF versus RLVR, GRPO stages, MATH training split, complete training loop, and MATH-500 evaluation.

[2] Long Ouyang, Jeff Wu, Xu Jiang et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — InstructGPT paper introducing the RLHF pipeline: supervised fine-tuning, reward modeling from human rankings, and PPO optimization.

[3] Zhihong Shao, Peiyi Wang, Qihao Zhu et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — Introduces Group Relative Policy Optimization (GRPO), eliminating the critic network by normalizing rewards within sampled groups.

[4] DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — Demonstrates RLVR at scale using verifiable math/code rewards and direct RL on base models.

[5] John Schulman, Filip Wolski, Prafulla Dhariwal et al. (2017). *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. https://arxiv.org/abs/1707.06347 — Defines PPO's clipped surrogate objective, the basis for Chapter 7's clipped GRPO ratios.

**Next chapter:** The baseline GRPO loop works but destabilizes over long runs; the next chapter adds telemetry, clipped policy ratios, KL regularization, and format rewards — [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards|02 — Improving GRPO: clipping, KL, and format rewards]].
