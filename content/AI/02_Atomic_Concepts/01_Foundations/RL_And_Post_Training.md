---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 1 (Sampling and Test-Time Compute) and Chapter 2 (Post-Training)"
  - "Prince, Understanding Deep Learning (2023/2026), Chapter 19"
  - "Raschka, Build a Reasoning Model (From Scratch) (2026), Chapters 6–8"
  - "AI Engineering from Scratch, Phase 9 — Reinforcement Learning and Post-Training Foundations"
  - "AI Engineering from Scratch, Phase 10, Lessons 06–09 — SFT, RLHF, DPO, Constitutional AI, and GRPO"
  - "Sutton & Barto — Reinforcement Learning: An Introduction (concepts)"
  - "Ouyang et al. (2022) — Training Language Models to Follow Instructions with Human Feedback (InstructGPT)"
  - "Rafailov et al. (2023) — Direct Preference Optimization"
  - "Shao et al. (2024) — DeepSeekMath / Group Relative Policy Optimization"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-Judge and Human Calibration]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance|AI Alignment, Safety, and Governance]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning course]]"
tags:
  - ai
  - ai-engineering
  - reinforcement-learning
  - rlhf
  - ppo
  - grpo
  - dpo
  - post-training
created: 2026-12-22
updated: 2026-12-24
---

# Reinforcement Learning and Post-Training

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#01 — Foundations and core models|01 — Foundations and core models]]

> [!abstract] Abstract
> Reinforcement learning formalizes sequential decision making as a Markov decision process and optimizes a policy through value estimation or policy gradients [1][2]. In language-model post-training, the same machinery turns next-token predictors into assistants through supervised fine-tuning, preference optimization (RLHF with PPO or direct preference optimization), and verifiable-reward reinforcement learning such as GRPO [3][4][5][6]. The central estimator is advantage-weighted log-policy gradient, where the advantage comes from a return, critic, group baseline, or reward model, and a KL anchor to a reference policy limits reward hacking [3][5]. This note derives the classical algorithms, contrasts the post-training recipes, and documents the sampling, evaluation, and distillation practices used for reasoning models.

**In one sentence:** Reinforcement learning turns an agent's interaction stream into a Markov decision process and estimates value or policy gradients from sampled returns, bootstrapped targets, or verifiable rewards — and the same policy-gradient family, extended with preference models, verifiers, and KL anchors, turns a raw next-token predictor into an aligned, reasoning-capable assistant.

**If you remember only one thing:** Every modern RL and post-training method is an improvement on one estimator — `advantage × grad log policy` — where the advantage comes from a return, a critic, a group baseline, or a reward model, and the KL anchor to a reference policy is what keeps optimization from drifting into reward hacking.

## 1. Intuition and mental model

A pre-trained base model is like an untamed library of internet text — "a web page, not a helpful assistant." Feed it `"How to make pizza"` and it may append `"for a family of six?"` because next-token continuation is all it was taught. **Post-training** shapes raw capability into a safe, instruction-following assistant. In the classic InstructGPT recipe, pre-training consumed roughly **98%** of compute and post-training roughly **2%**, yet post-training is what users actually experience.

Post-training happens in two stages. **Supervised fine-tuning (SFT)** is behavior cloning: train on high-quality `(prompt, response)` demonstration pairs so the model learns conversational format and instruction following. **Preference finetuning** teaches *which* response humans prefer — especially for safety, tone, and controversial topics where no single demonstration is authoritative. Humans cannot write a scalar reward for "helpful assistant response," but they can compare two responses, so RLHF converts pairwise preferences into a reward model and optimizes the language model against it with PPO and a KL penalty.

Reinforcement learning supplies the machinery. Think of RL as learning from experience: states, actions, rewards, and the value of future outcomes. Before RLHF, the same loop powered game playing and robot control. Every algorithm in this note is a way to answer one question: given an action's outcome, how much should the policy move toward or away from it, and how do we keep the estimate's variance low without losing the signal?

```mermaid
flowchart LR
    PT["1. Self-supervised pre-training (~98% compute)<br/>Raw next-token completion"] --> SFT["2. Supervised fine-tuning (SFT)<br/>(prompt, response) demos — behavior cloning"]
    SFT --> PREF["3. Preference finetuning<br/>RLHF / DPO / RLAIF / GRPO"]
    PREF --> OUT["Aligned assistant model<br/>Helpful, safe, conversational"]
    OUT --> SAMPLE["Sampling and test-time compute<br/>temperature, top-k, top-p, min-p, best-of-N"]
```
*Figure 1: The post-training pipeline from base completion model to aligned assistant and inference-time control.*

## 2. Internal mechanics (deep dive)

### 2.1 MDPs, returns, and dynamic programming

A **Markov Decision Process (MDP)** is five objects: states `S`, actions `A`, transitions `P(s' | s, a)`, rewards `R(s, a, s')`, and a discount `gamma in [0, 1)`. The **Markov property** says the next state distribution depends only on the current state and action, not on earlier history. If it does not hold, the state representation is incomplete, not the algorithm — model a hidden-velocity problem with stacked frames, velocities, or recurrent state so the state is a sufficient statistic.

A policy `pi(a | s)` maps states to action distributions. The return from step `t` is `G_t = r_t + gamma r_{t+1} + gamma^2 r_{t+2} + ...`. The value `V^pi(s)` is expected return starting at `s`; the Q-value `Q^pi(s, a)` is expected return starting with action `a`:

```text
V^pi(s) = sum_a pi(a | s) sum_{s'} P(s' | s, a) [R(s, a, s') + gamma V^pi(s')]
Q^pi(s, a) = sum_{s'} P(s' | s, a) [R(s, a, s') + gamma sum_{a'} pi(a' | s') Q^pi(s', a')]
```

| Symbol | Meaning |
|---|---|
| $V^\pi(s)$ | Expected discounted return from state $s$ following $\pi$ |
| $Q^\pi(s, a)$ | Expected discounted return after taking action $a$ in $s$ |
| $\gamma$ | Discount factor controlling effective horizon |
| $G_t$ | Realized return from step $t$ onward |

Both satisfy the Bellman expectation equations, splitting expected return into immediate reward plus discounted successor value. The discount controls effective horizon, roughly `1 / (1 - gamma)`: `gamma = 0.9` looks about 10 steps ahead, `0.99` about 100, and `1.0` is only safe with a finite horizon or absorbing terminal.

The GridWorld reference is a 4×4 grid with constant step reward `-1.0` and terminal `(3, 3)`. `step(state, action)` clamps movement to grid bounds and returns `(next_state, reward, done)`. Policy evaluation iterates the Bellman expectation for the uniform policy; with a larger `gamma`, future negative step rewards count more, so values near the terminal become more negative. Adding a slip probability `SLIP = 0.1` (with perpendicular slips of `SLIP / 2.0`) makes the environment stochastic.

When the model `P` and `R` are known, **dynamic programming** iterates Bellman backups to convergence. **Policy iteration** alternates exact policy evaluation `V^pi` with greedy policy improvement; **value iteration** collapses both into one sweep applying `V(s) <- max_a sum P (r + gamma V(s'))`. The Bellman optimality operator is a `gamma`-contraction in the sup-norm, guaranteeing a unique fixed point and geometric convergence. With `gamma = 1` on an infinite-horizon task, the contraction factor is 1, returns can be unbounded, and no unique fixed point is guaranteed unless there is a finite horizon or absorbing terminal.

*Table 1: Classical RL algorithm comparison.*

| Method | Needs a model | Update | Best used for |
|---|---|---|---|
| Policy iteration | Yes | Full evaluation then greedy improvement | Small tabular MDPs, gold-standard policy |
| Value iteration | Yes | One optimality sweep per iteration | Simpler exact baseline, debugging sampling methods |
| Monte Carlo | No | Average full episode returns | Episodic tasks, short horizons |
| TD / Q-learning | No | One-step bootstrapped target | Online learning without a model |
| Actor-critic / PPO | No | Policy gradient with learned value | Continuous actions and high-dimensional states |

**Bad:** model a problem with hidden velocity as a state containing only the current camera frame; the environment looks non-Markov and learning fails.

**Good:** stack frames, include velocities, or add a recurrent state so the chosen state is a sufficient statistic for future dynamics.

> [!question]- Think first: Why is value iteration guaranteed to converge for `gamma < 1`, and what breaks when `gamma = 1` on an infinite-horizon task?
> **Solution:** The Bellman optimality operator scales differences between two value functions by at most `gamma`, so repeated application shrinks the error geometrically to a unique fixed point. With `gamma = 1` the contraction factor is 1, infinite-horizon returns can be unbounded, and no unique fixed point is guaranteed unless the task has a finite horizon or an absorbing terminal state.

### 2.2 Monte Carlo, TD learning, Q-learning, SARSA, and DQN

**Monte Carlo (MC)** estimates values by rolling out episodes and averaging returns, requiring no transition model. First-visit MC updates a state from its first occurrence in each episode; every-visit MC uses all occurrences. The incremental mean `V <- V + (1/n)(G - V)` becomes a constant step size `V <- V + alpha(G - V)` for non-stationary policies. Exploration becomes a first-class problem because MC only sees visited states: **epsilon-greedy** picks a random action with probability `epsilon` and the greedy action otherwise. MC control alternates rollout, return computation, Q update, and epsilon-greedy policy improvement.

**Temporal difference (TD)** learning updates after every step using a bootstrapped target. The TD error is `delta = r + gamma V(s') - V(s)`; the update is `V(s) <- V(s) + alpha * delta`. It trades MC's high variance for bias from an approximate successor value, and it works online without waiting for episode end.

```text
Q-learning:  Q(s, a) <- Q(s, a) + alpha [r + gamma * max_a' Q(s', a') - Q(s, a)]
SARSA:       Q(s, a) <- Q(s, a) + alpha [r + gamma * Q(s', a') - Q(s, a)]
```

**Q-learning** uses the `max` over next-state actions, assuming greedy behavior after the transition; that makes it **off-policy** — it learns `Q*` even while the agent explores epsilon-greedily. **SARSA** uses the action actually taken next, `a'`, making it **on-policy** and more conservative near risky transitions such as a cliff-walking edge. **Expected SARSA** replaces the sampled `Q(s', a')` with its expectation under `pi`, lowering variance. The `max` in Q-learning is upward-biased under noisy estimates, fixed by **Double Q-learning** with two tables (or Double DQN).

**Deep Q-learning (DQN)** replaces the table with a neural network `Q(s, a; theta)` and adds three stabilizers to fight the **deadly triad** of function approximation, bootstrapping, and off-policy learning: an **experience replay buffer** that decorrelates transitions, a **target network** `theta^-` copied periodically for the bootstrap target, and reward clipping or normalization [7]. The toy DQN uses a 16-dimensional one-hot state feature, replay capacity 2,000, batch size 32, target sync every 200 steps, and epsilon decaying from `1.0` to `0.05`; `y = r` on terminal transitions and `y = r + gamma * max(q_next)` otherwise, backpropagating the TD error for the taken action only. **Double DQN** uses the online network to select the `argmax` and the target network to evaluate it.

*Table 2: Value-based RL targets and their scopes.*

| Algorithm | Target | On/off policy | Main weakness |
|---|---|---|---|
| Monte Carlo control | Full return `G_t` | On-policy | High variance, needs episodes |
| SARSA | `r + gamma Q(s', a')` | On-policy | Conservative under exploration |
| Q-learning | `r + gamma max Q(s', a')` | Off-policy | Maximization bias |
| DQN | `r + gamma max Q(s', a'; theta^-)` | Off-policy | Deadly triad, needs replay and target net |
| Double DQN | Online selects, target evaluates | Off-policy | Slightly more compute |

**Bad:** train a neural Q-network with no replay buffer and no target network, then blame the learning rate when the return oscillates or diverges.

**Good:** keep replay and a target network enabled, use Double DQN selection/evaluation, normalize or clip rewards, and watch the target-sync interval.

Q-learning's `max` makes it off-policy because its target assumes the greedy action will be taken next regardless of the epsilon-greedy behavior used to collect data. SARSA's target uses the action the behavior policy actually chose, so its values describe the current epsilon-greedy policy, including its exploratory mistakes.

### 2.3 Policy gradients: REINFORCE, actor-critic, and GAE

Policy gradients parameterize the policy `pi_theta(a | s)` directly instead of learning a value table. The **policy gradient theorem** gives:

```text
grad J(theta) = E[ sum_t G_t * grad log pi_theta(a_t | s_t) ]
```

The log-derivative trick turns the gradient of an expectation over trajectories into an expectation of `grad log pi`; environment transition terms vanish because they do not depend on `theta`. For a softmax policy over discrete actions, `grad log pi(a | s) = onehot(a) - pi(. | s)`.

Two variance reductions are essential:

- **Reward-to-go** replaces `G_0` with `G_t` because past rewards do not depend on the current action.
- **Baseline `b(s)`** subtracted from `G_t` is unbiased because `E[b(s) * grad log pi(a | s)] = 0`; choosing a learned value `V(s)` as the baseline yields actor-critic.

An entropy bonus keeps the policy from collapsing to a deterministic action too early. The toy REINFORCE compares 2,000 episodes with and without a running-mean baseline.

**Actor-critic and GAE.** Actor-critic has two networks: an actor policy `pi_theta` trained by policy gradient and a critic `V_phi` trained by regression to returns or TD targets. The advantage `A(s, a) = return - V(s)` keeps the gradient expectation unchanged while cutting variance. The one-step TD residual `delta_t = r + gamma V(s') - V(s)` is a low-variance but biased advantage; n-step advantages interpolate between TD and Monte Carlo. **Generalized advantage estimation (GAE)** exponentiates the weighting over n-step residuals with `lambda in [0, 1]`: `A_t = sum_l (gamma lambda)^l delta_{t+l}`. `lambda = 0` is TD, `lambda = 1` is Monte Carlo, and `0.95` is the common default. Advantages are often normalized (zero mean, unit scale) per batch.

**A2C** runs synchronous batched environments and updates actor and critic together. **A3C** runs asynchronous worker threads pushing gradients to a shared parameter server; by current practice, GPU-batched A2C is usually simpler and faster than threading A3C. The combined loss has a policy-gradient term, a value regression term weighted by `c_v`, and an entropy term weighted by `c_e`.

### 2.4 PPO: clipped surrogate objective

A2C is on-policy: data is useful for one update. **Proximal Policy Optimization (PPO)** reuses each rollout for `K` epochs by importing the likelihood ratio `r_t(theta) = pi_theta(a_t | s_t) / pi_old(a_t | s_t)` (computed as `exp(log_new - log_old)`) and clipping the surrogate objective [4]:

```text
L_clip = E[ min( r_t * A_t, clip(r_t, 1 - eps, 1 + eps) * A_t ) ]
```

If the ratio tries to move too far in the beneficial direction, the clipped term flattens the gradient so the update stays within a soft trust region. The `min` lets the gradient continue in the direction that moves back into the trust region when the ratio is on the wrong side, while clipping stops movement further away. The full loss adds value regression and entropy terms; `eps = 0.2`, `K = 4–10`, and GAE(`lambda = 0.95`) are standard.

Three diagnostics should be monitored every update:

*Table 3: PPO health diagnostics.*

| Diagnostic | Expected band | Meaning when it drifts |
|---|---|---|
| Mean KL between new and old policy | roughly `0–0.02` | Rising KL means updates are too aggressive |
| Clip fraction | roughly `0.1–0.3` | Near zero: learning rate or epochs may be too low; sustained above ~`0.4`: policy drifting far from rollout data |
| Explained variance of the critic | climbs toward `1` | Low or worsening values mean the critic is not predicting returns |

**Bad:** reuse one rollout for 50 PPO epochs with a large learning rate, ignore the KL diagnostic, and claim the algorithm is unstable.

**Good:** cap epochs per rollout, normalize advantages, use `exp(log_new - log_old)` for ratios, and lower epochs or learning rate when mean KL and clip fraction leave their expected bands.

**Bad:** treat the reward curve alone as proof of healthy learning; a rising return can hide an aggressively drifting policy.

**Good:** read mean KL and clip fraction alongside return on every update.

For a positive advantage, increasing `r_t` moves the new policy toward a good action, but allowing `r_t` far past `1 + eps` lets one stale rollout cause an extreme policy jump and collapse exploration; for a negative advantage, decreasing `r_t` similarly reduces a bad action too aggressively. The `min` takes the smaller of the unclipped and clipped objectives, so once the ratio leaves `[1 - eps, 1 + eps]` on the beneficial side the objective is flat (zero gradient), while on the other side the unclipped term still supplies a gradient that pushes the ratio back toward the trust region.

### 2.5 Why base models need post-training, and SFT behavior cloning

Pre-training optimizes next-token prediction on a broad corpus. It produces capability, not conversational behavior: a base model may continue a question with another question, ignore instructions, or role-play web text. Post-training shapes behavior in two ways: **SFT** demonstrates *how* to converse, and **preference finetuning** teaches *which* response is preferred.

SFT is **behavior cloning** on high-quality `(prompt, response)` demonstrations across Q&A, summarization, extraction, and coding. Good demonstrations require reasoning and fact-checking, so about 90% of InstructGPT's labelers held at least a college degree. Creating a single long `(prompt, response)` pair can take 30 minutes and cost USD 10–25, so 13,000 InstructGPT pairs cost roughly USD 130,000 before recruiting and quality control. Lower-cost examples show the range: Alpaca showed 52,000 instruction–response pairs cost only USD 600 to generate and produced a usable assistant, and a 7B model fine-tuned on 10,000 high-quality pairs takes roughly an hour on one 80GB A100 at about 3,000 tokens per second.

The crucial implementation detail is the **loss mask**: tokenize the instruction and response pair, set the mask to zero on prompt tokens and one on response tokens, and apply cross-entropy only on response tokens. Without the mask, the model spends capacity learning to reproduce the prompt and loss becomes incomparable across examples with different prompt lengths. During SFT the model also risks **catastrophic forgetting** of general language ability; the mitigation is **data mixing** — include a small percentage (2–5%) of raw pretraining text with an all-ones loss mask in SFT batches and track `measure_forgetting` alongside instruction-following accuracy.

**Bad:** compute SFT loss over the entire concatenated sequence; the model learns to copy user prompts instead of generating answers.

**Good:** zero the loss on prompt tokens, mask special tokens correctly, mix in 2–5% raw pretraining text, and measure forgetting on held-out general text.

### 2.6 RLHF: pairwise reward model plus PPO with a KL penalty

Humans cannot write a scalar reward for a good answer, but they can compare two responses. **RLHF** works in three stages: SFT, reward model (RM) training, and PPO optimization against the RM with a KL penalty [3].

**Reward model.** Scoring a single response directly (pointwise evaluation) is noisy: one labeler gives 5/10, another 7/10, and the same labeler shifts over time. Labelers instead compare pairs `(prompt, winning_response, losing_response)`. Even with pairwise ranking, InstructGPT's inter-labeler agreement was about **73%**, and Llama 2 paid about \$3.50 per comparison versus roughly \$25 per written response. The RM learns scalar scores such that the winner scores higher using the **Bradley-Terry** pairwise logistic loss:

```text
L(phi) = -E[ log sigma( R_phi(x, y_plus) - R_phi(x, y_minus) ) ]
P(win) = sigmoid( score(A) - score(B) )
```

The difference in reward is interpreted as log-odds of preference. In the toy implementation, the RM is linear over token counts, updates with `grad_scale = 1 - sigmoid(r_pos - r_neg)`, and is evaluated by holdout pairwise accuracy.

**PPO optimization with KL leash.** During PPO, the policy reward for a completion is:

```text
reward(x, y) = R_phi(x, y) - beta * KL( pi_theta(. | x) || pi_ref(. | x) )
```

The frozen SFT reference `pi_ref` and the KL penalty are the key anti-reward-hacking constraint: the RM is only accurate near the distribution of completions it was trained on, and unconstrained optimization finds out-of-distribution strings that exploit RM blind spots. Typical InstructGPT reference values: learning rate `1.5e-5`, KL coefficient `beta = 0.02`, 256K prompt–response episodes, and 4 PPO epochs per batch. Watch mean KL every update; if it climbs past the target, reward hacking or policy drift is starting. A `beta` that is too small (`0.001`) lets reward climb while quality collapses into adversarial completions; a `beta` that is too large (`0.5`) barely moves the policy.

Known RLHF failures: reward hacking, length bias (longer responses often score higher), a reward model smaller than the policy, and noisy preference labels. Monitor KL to the reference, use an adaptive `beta`, hold back a human-evaluation set, and run explicit regression checks for length and formatting exploits.

```mermaid
flowchart LR
    P["Prompt x"] --> S["SFT policy pi_SFT"]
    P --> D["Preference pairs (y_plus, y_minus)"]
    D --> R["Reward model R_phi (Bradley-Terry)"]
    S --> G["Sample completion y"]
    G --> R
    R --> W["Reward = R_phi(x, y) - beta * KL(pi_theta || pi_ref)"]
    W --> PPO["PPO update on policy pi_theta"]
    S -. "frozen reference" .-> W
    PPO --> G
```
*Figure 2: RLHF loop with reward-model scoring and a KL leash to the frozen reference policy.*

**Bad:** run PPO against the reward model with `beta = 0` and no held-out human evaluation; the reward climbs while response quality collapses.

**Good:** monitor KL to the reference, use an adaptive `beta`, hold back a human-evaluation set, and run explicit regression checks for length and formatting exploits.

> [!question]- Think first: Why is the KL penalty to the frozen SFT model necessary even when the reward model has high pairwise accuracy?
> **Solution:** The reward model is only accurate near the distribution of completions it was trained on. Without a constraint, PPO seeks out-of-distribution strings that happen to score high, exploiting RM blind spots. The KL term keeps the policy in the RM's trusted region, trading some reward for alignment with the reference behavior.

### 2.7 DPO, KTO, ORPO, SimPO, RLAIF, Constitutional AI, and GRPO

**DPO (Direct Preference Optimization).** The RLHF objective has a closed-form optimal policy; substituting it back into the Bradley-Terry objective cancels the normalizing term `Z(x)` because both responses condition on the same prompt [5]. What remains is a loss that depends only on the policy and reference model's sequence log-probabilities for the preferred and rejected responses:

```text
L_DPO = -E[ log sigma( beta * [ (log pi(y_w|x) - log pi_ref(y_w|x))
                              - (log pi(y_l|x) - log pi_ref(y_l|x)) ] ) ]
```

| Symbol | Meaning |
|---|---|
| $y_w, y_l$ | Preferred (winner) and rejected (loser) responses |
| $\pi_{\text{ref}}$ | Frozen SFT reference policy |
| $\pi$ | Policy being trained |
| $\beta$ | Temperature controlling deviation from the reference |
| $Z(x)$ | Partition function that cancels because both responses share prompt $x$ |

Implementation needs `compute_sequence_log_prob(model, prompt, response)`, `dpo_loss`, and a single training loop; no reward model, no PPO loop, and no value network. Evaluation measures pairwise preference accuracy and can inspect the implicit reward `beta * (log pi(y|x) - log pi_ref(y|x))`. DPO is simpler operationally and is used by Llama 3, but RLHF still has an edge when you want an explicit, inspectable reward model or an online learning loop. The family beyond DPO — **KTO**, **ORPO**, and **SimPO** — are variations on the same preference-optimization theme.

> [!warning] Technical rigor note: DPO removes the reward-model stage, not the preference data
> A common misreading says "DPO needs no preference data because there is no reward model." DPO still trains on `(prompt, preferred, rejected)` triples; what it removes is the separate reward-model training stage and the PPO optimization loop. Weak preference pairs produce weak DPO models just as surely as they produce a weak reward model. Also note that the closed-form derivation assumes the policy stays anchored to the reference distribution; in practice `beta` controls that trade-off and poor regularization can still overfit preferences.

**RLAIF and Constitutional AI.** **RLAIF (RL from AI Feedback)** replaces human preference rankers with a strong model. **Constitutional AI (CAI)** replaces human preference labels with a written constitution and model self-critique: stage one runs `critique(response, principle)` against a principle and then `revise(response, critique_result)` to produce revised responses for SFT; rule-based rewards (`reward_math`, `reward_format`, or verifiers) and preference models then supply the optimization signal. Self-improvement rounds apply the same feedback multiplier loop.

**GRPO (Group Relative Policy Optimization).** GRPO applies a self-play-like improvement loop to language-model reasoning and removes PPO's value network — a full second model the same size as the policy [6]. For each prompt, sample a group of `G` completions (typically 16 or 64; 8–64 is the practical range), score each with a deterministic verifier or rule-based reward, and compute the group-relative advantage:

```text
A_i = (r_i - mean(r)) / std(r)
```

Then update the policy with `lr / G * A_i * grad log pi`, applying a KL pull toward the reference policy. Group normalization centers the signal and puts different prompts and difficulty levels on a comparable scale, so advantage magnitudes do not explode for easy high-variance prompts or vanish for hard ones; for `G = 1`, both the mean and standard deviation are trivial and every advantage is zero (no gradient). GRPO's failure modes: a flawed verifier invites reward hacking, a small group makes the baseline noisy, and token-length normalization choices affect the objective.

**Post-training evaluation.** The evaluation harness couples deterministic metrics (`exact_match`, `token_f1`), an LLM-judge rubric for open-ended outputs, `ELOTracker` for pairwise rankings, and perplexity `exp(mean negative log-probability)` as a health check. The main warning is **Goodhart's law**: once a benchmark becomes a target, models are optimized against it rather than the underlying capability. The only eval that matters is your own task-specific suite with roughly 50 cases for a prototype and 200+ for production plus confidence reporting.

### 2.7.1 RLVR: reinforcement learning with verifiable rewards

**RLVR** trains reasoning models with rewards computed by deterministic checkers instead of a learned reward model [8][6]. The promise is that exact-match verification of a final answer in math, code tests, or a formatted response cannot be gamed as easily as a neural reward model, though verifier bugs and reward shortcuts remain real risks. The DeepSeek-R1 recipe illustrates the components [8]:

- **Reward composition:** an **accuracy reward** (outcome exact match against a verifier, for example checking the boxed final answer) plus a small **format reward** that rewards putting the reasoning inside thinking tags and the final answer after them. The accuracy reward is the main learning signal; the format reward shapes output structure.
- **Verifier discipline:** the verifier must strip whitespace, normalize equivalent symbolic forms, and reject missing answers. A verifier that accepts multiple formats inconsistently turns the reward into noise; a verifier that is too permissive enables reward hacking through lucky guesses.
- **Group-relative optimization:** DeepSeek-R1-Zero used GRPO over a group of sampled completions per question with rule-based rewards only, showing emergent long chain-of-thought behavior, self-verification, and reflection without SFT on reasoning traces [8].
- **GRPO objective details:** in token-level form, for completion $o_i$ with length $|o_i|$ and advantage $\hat{A}_{i,t}$, the clipped surrogate is

$$
\mathcal{J}_{\text{GRPO}}(\theta) = \mathbb{E}\left[\frac{1}{G}\sum_{i=1}^{G}\frac{1}{|o_i|}\sum_{t=1}^{|o_i|} \min\left(\rho_{i,t}\hat{A}_{i,t},\ \text{clip}(\rho_{i,t}, 1-\epsilon, 1+\epsilon)\hat{A}_{i,t}\right) - \beta\, D_{KL}\left(\pi_\theta \| \pi_{\text{ref}}\right)\right]
$$

where $\rho_{i,t} = \pi_\theta(o_{i,t}\mid q, o_{i,<t}) / \pi_{\text{old}}(o_{i,t}\mid q, o_{i,<t})$ is the per-token likelihood ratio and the KL term is often estimated with a low-variance unbiased estimator such as $k_3$: $\frac{\pi_{\text{ref}}}{\pi_\theta} - \log\frac{\pi_{\text{ref}}}{\pi_\theta} - 1$. Dividing by response length keeps long and short completions on comparable scale, but it interacts with length bias: a per-token mean reward can incentivize shorter answers if correct, or longer answers if format rewards dominate.

| Symbol | Meaning |
|---|---|
| $G$ | Number of sampled completions per prompt |
| $\hat{A}_{i,t}$ | Group-normalized advantage for completion $i$ at token $t$ |
| $\rho_{i,t}$ | Per-token importance ratio between current and rollout policy |
| $\epsilon$ | PPO-style clipping margin (often 0.2) |
| $\beta$ | KL penalty weight to the reference policy |

> [!warning] Technical rigor note: verifiable rewards remove the reward model, not reward hacking
> Rule-based verifiers are deterministic, but they can be wrong, incomplete, or exploitable: regex extraction can accept malformed answers, unit tests can be satisfied by hard-coded outputs, and format rewards can dominate accuracy rewards if weighted incorrectly. DeepSeek-R1-Zero's directly RL-trained outputs also mixed languages and had reduced readability, which is why the full DeepSeek-R1 pipeline added a cold-start SFT stage, language-consistency rewards, and a rejection-sampling SFT/distillation phase [8]. Treat verifier code as production code with its own tests and adversarial audit.

### 2.7.2 PPO, DPO, and GRPO comparison

*Table 4: Post-training optimizer comparison.*

| Method | Reward signal | Critic or reward model | Data reuse | Main risk |
|---|---|---|---|---|
| RLHF-PPO | Learned Bradley-Terry reward model | Reward model plus value critic | Multiple PPO epochs per rollout | Reward hacking, critic misspecification, memory heavy |
| DPO | Pairwise preference pairs | None; implicit reward from reference ratio | Single offline pass | Preference overfitting, weak pairs ignored, no online exploration |
| GRPO / RLVR | Deterministic verifier or rule reward | None; group mean/std baseline | Multiple clipped epochs per group | Verifier gaming, noisy small-group baseline, length bias |
| Rejection sampling / distillation | Verifier or reward model selects accepted traces | Optional verifier | Offline SFT on filtered outputs | Filter quality caps student; costly generation |

### 2.7.3 Distillation and rejection sampling for reasoning models

A strong reasoning teacher can transfer capability to smaller models without running RL on the student [8][9]. **Rejection sampling fine-tuning:** for each prompt, sample multiple candidate completions from the trained or post-trained model (or a stronger teacher), score them with the verifier or reward model, keep the correct ones (optionally filtering for readability and format), and fine-tune a student on those accepted traces. **Distillation in DeepSeek-R1:** reasoning data generated by the R1 teacher was used to fine-tune dense Qwen and Llama models directly with supervised fine-tuning, yielding strong distilled reasoners at small sizes [8]. **On-policy distillation** alternates student sampling with teacher scoring or verifier filtering to reduce train/inference mismatch. Key pitfalls: training only on accepted traces hides failure modes, copying an overly long teacher style inflates inference cost, and a student fine-tuned on teacher traces may lack the teacher's calibration on out-of-distribution prompts.

> [!question]- Think first: Why does GRPO need `G >= 8` completions per prompt, and why does DeepSeek-R1 still need SFT data after RLVR-only training showed reasoning gains?
> **Solution:** With small $G$, the sample mean and standard deviation of rewards are noisy, so the normalized advantage poorly estimates whether a completion is better than average; zero-variance groups (all correct or all wrong) produce zero gradient. R1-Zero showed RLVR alone can induce long reasoning, but its outputs suffered from mixed-language and readability issues and failures on some tasks; adding cold-start SFT and a rejection-sampling/distillation stage produced a more usable, coherent model.
>
> **Why:** Group-relative baselines trade a learned critic for statistical estimation error, and pure outcome rewards shape behavior without directly supervising style or consistency.

### 2.8 Sampling and test-time compute

At each decoding step, a language model outputs raw unnormalized **logits** (one per token in the vocabulary). A **softmax** converts them to probabilities `p_i = exp(x_i) / sum_j exp(x_j)`. Because multiplying tiny probabilities across long sequences causes floating-point underflow, APIs and evaluators work with **logprobs** (`log p_i`), which turn products into sums.

*Table 5: Sampling controls and their effects.*

| Parameter | Mechanism | Effect |
|---|---|---|
| Greedy (`temperature = 0`) | Always pick the highest-logit token (`argmax`) | Maximally consistent, often repetitive for open-ended writing |
| Temperature `T` | Divide logits by `T` before softmax | Lower `T` sharpens toward top token; higher `T` flattens and surfaces rare tokens |
| Top-k | Keep only the `k` highest-logit tokens (for example 50–500) before softmax | Filters long-tail nonsense and can reduce compute; fixed `k` is too wide or too narrow depending on context |
| Top-p (nucleus) | Keep the smallest set of top tokens whose cumulative probability reaches `p` (typically 0.9–0.95) | Adapts candidate pool to model confidence: ~2 tokens for yes/no, many for brainstorming |
| Min-p | Drop any token whose probability falls below a minimum threshold before sampling | Prunes low-probability tokens relative to the distribution peak |
| Stopping conditions | Max token limit or stop sequences (such as `<EOS>`) | Too short truncates JSON mid-bracket; too long wastes latency and money |

**Temperature worked example.** With two logits `[1, 2]`:

- At `T = 1.0`: softmax gives probabilities `[0.27, 0.73]` (picks B 73% of the time).
- At `T = 0.5`: logits become `[2, 4]`, probabilities sharpen to `[0.12, 0.88]` (picks B 88% of the time).
- As `T → 0`: the probability of B approaches 100%.

**Test-time compute.** Instead of sampling once, generate `N` candidate outputs (often varying temperature for diversity) and select the best using either **average logprob** (dividing total logprob sum by sequence length so shorter answers are not unfairly penalized, since logprobs are negative and raw sums always favor shorter replies) or a **reward model / verifier** [11]. OpenAI found math verifiers matched roughly a **30× parameter increase**, turning a 100M model with a verifier into the equivalent of a 3B model without one. Scaling test-time compute improves quality dramatically, though cost multiplies with `N` and over-optimizing against a verifier can eventually degrade quality (one OpenAI experiment saw gains peak around 400 samples). Teams like Stitch Fix and Grab use **best-of-N**: generate `N` candidate outputs from the SFT model and let the reward model pick the highest-scoring one, gaining reward-model benefits without running PPO at all.

**Inconsistency and hallucination.** Sampling makes AI probabilistic, not deterministic. That randomness powers creativity but creates two production failures:

- **Inconsistency:** the same prompt yields different answers, or a tiny wording change causes a huge output swing. Fixing `temperature = 0`, `top_p`, and a random `seed` helps — though hardware differences, floating-point variance, batching changes, and silent provider updates can still break 100% determinism. Cache outputs whenever exact repeatability is required.
- **Hallucination:** confident outputs ungrounded in fact. Two complementary hypotheses explain it: **self-delusion / snowballing** (the model cannot distinguish user-given facts from tokens it just generated, so one wrong early token snowballs into fabricated justifications) and **mismatched internal knowledge** (during SFT, models imitate labeler answers that rely on knowledge the model lacks, effectively training the model to bluff). Asking for concise answers, explicit citations, or `"I don't know"` mitigates it. InstructGPT showed RLHF slightly *increased* hallucinations compared with SFT alone even as humans preferred the RLHF model overall.

> [!warning] Technical rigor note: determinism, verifier scaling, and post-training compute shares are snapshots
> `temperature = 0` plus a fixed seed does not guarantee byte-for-byte identical outputs forever: distributed hardware differences, floating-point non-determinism, batching changes, and silent provider updates can cause divergence. The "~2% post-training compute" figure is from the InstructGPT recipe and does not cover modern reasoning RL loops (GRPO and similar), which can spend substantially more compute on generation and verification. The "30× parameter increase" verifier result and the "~400 samples peak" observation are dated OpenAI findings; re-measure on your own task and verifier rather than treating them as universal constants.

Determinism is a deployment concern as much as a sampling-parameter concern, which is why reproducibility claims need empirical checks.

> [!question]- Think first: If you set `temperature = 0` and fix `seed = 42` on a hosted LLM API, will you always get byte-for-byte identical outputs forever?
> **Solution:** No. Even with fixed sampling parameters and a seed, distributed hardware differences, floating-point non-determinism, batching changes, and silent provider updates can still cause occasional divergence. Cache outputs whenever exact repeatability is required.

### 2.9 Multi-agent RL, sim-to-real, and RL for games and reasoning

A multi-agent setting is a **Markov game**: each agent has its own observation and reward, and the joint action influences the next state. From one agent's perspective, other learning agents are part of a non-stationary environment; their policies change, so standard convergence guarantees no longer hold. Credit assignment becomes ambiguous with shared rewards, exploration becomes redundant, and the joint action space grows exponentially in the number of agents.

- **Independent Q-learning or independent PPO** trains each agent separately and treats others as environment; it works for loosely coupled tasks and breaks on tight coordination.
- **Centralized training with decentralized execution (CTDE)** is the modern default: each agent's policy uses only its local observation at execution, while a centralized critic uses the global state and joint action during training. **MAPPO** uses a shared centralized value function with PPO actors; **QMIX** decomposes the joint Q into monotone per-agent Qs; **COMA** uses a counterfactual baseline to isolate one agent's contribution.
- **Self-play** trains one agent in two roles for zero-sum games; **league play** maintains a population of past and current policies to avoid strategy cycles.

The cooperative 5×5 two-agent GridWorld gives `+10.0` when both reach the goal and `-1.0` otherwise; independent Q-learning over joint states and joint Q-learning over all 16 joint actions show when independent learning diverges from joint coordination.

**Sim-to-real transfer.** A simulator is never the real world: mass, friction, motor dynamics, sensor noise, lens distortion, and contact models all differ, and a policy that overfits the simulator fails on hardware. Three tools close the reality gap:

- **Domain randomization (DR):** sample simulator parameters (mass, friction, slip, lighting, delay) across a distribution during training so the policy is robust across the envelope. The GridWorld demo trains at fixed slip `0.0` versus DR over `[0.0, 0.3]`, then sweeps evaluation slip from `0.0` to `0.7`; the fixed-slip policy degrades outside its training range.
- **System identification:** measure real parameters and set the simulator to match them.
- **Domain adaptation:** fine-tune with a small amount of real data, or learn an observation or dynamics residual from real rollouts.

**Privileged teacher-student training** trains a teacher that sees ground-truth simulator state (terrain height, friction, contact), then distills a student that sees only deployable observations. **Automatic domain randomization** widens the parameter range as the policy improves. Over-randomizing makes a cautious policy that underperforms in the real range; under-randomizing leaves it brittle. A safety shield and a held-out simulator variant test are deployment prerequisites.

**RL for games and GRPO for reasoning.** Games provide clean win/loss rewards, perfect simulators, and self-play. **AlphaZero** pairs a policy-value network with Monte Carlo Tree Search (MCTS): the network supplies move priors `p` and state values `v`, PUCT selection balances `Q` and prior exploration, and the search visit distribution becomes the policy training target combined with the game outcome. **MuZero** learns a latent dynamics model and runs MCTS in latent space, removing the known-rules requirement. **GRPO** applies the same self-play-like improvement loop to language-model reasoning using a group baseline and a verifier, as described in Section 2.7.

*Table 6: Setting-to-algorithm mapping.*

| Setting | Recommended approach | Key risk |
|---|---|---|
| Cooperative team with shared reward | MAPPO or QMIX (CTDE) | Credit assignment |
| Zero-sum two-player game | Self-play with MCTS (AlphaZero) | Strategy cycles, uncalibrated Elo |
| General-sum multiplayer | League play + PPO / imitation | Non-stationarity and dominance cycles |
| Robot locomotion with real hardware | Domain-randomized massively parallel sim + teacher-student | Too wide or too narrow DR range |
| LLM reasoning with verifiable answers | GRPO with rule-based verifier | Verifier gaming, length bias |
| LLM preference alignment | DPO or RLHF-PPO with KL monitor | Reward hacking, over-optimization |

**Bad:** use independent Q-learning on a tight coordination task that requires waiting, or use GRPO with a single-sample group `G = 1` where the group baseline is zero variance.

**Good:** use CTDE or a joint critic for tightly coupled agents, use `G = 8–64` for GRPO so the group baseline has signal, and test every policy against a fixed baseline opponent or held-out verifier.

## 3. Cross-domain connections

*Table 7: Cross-domain links inside Learning.*

| Related domain | Verified note | How it connects |
|---|---|---|
| DevOps / GitHub Actions | [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines\|GitHub Actions: Workflows, Runners, and Reusable Pipelines]] | Post-training pipelines need automated eval gates that block a checkpoint when regression metrics fall below thresholds, the same pattern as CI quality gates |
| DevOps / Terraform | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps\|Policy as Code, Compliance, and FinOps]] | Test-time compute and best-of-N cost scale with `N`; budget and policy-as-code controls govern when sampling and verification are affordable |
| Nutanix / NMCAA | [[Nutanix/NMCAA/03_Blueprints_and_Runbooks\|NMCAA Blueprints and Runbooks]] | Deterministic verifiers and rule-based rewards parallel runbooks: fixed, auditable procedures that decide success without a learned judge |
| Microsoft Azure / AZ-104 | [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor\|Azure Monitor]] | Tracking training reward, KL, clip fraction, and preference accuracy over time follows the same metric, dashboard, and alert discipline as infrastructure monitoring |

## 4. Common traps and troubleshooting

*Table 8: Post-training and RL troubleshooting.*

| Symptom | Likely root cause | Diagnostic signal | Fix |
|---|---|---|---|
| SFT model ignores instructions or copies prompts | Loss not masked on prompt tokens | High loss on prompt regions; outputs echo input | Set loss mask 0 on prompt tokens, 1 on response; mask special tokens |
| Instruction following improves but general coherence drops | Catastrophic forgetting from narrow SFT data | `measure_forgetting` climbs on held-out general text | Mix 2–5% raw pretraining text with all-ones loss mask into SFT batches |
| Reward climbs while human quality collapses | Reward hacking with weak KL penalty or flawed RM | Mean KL climbing; length or formatting exploits | Increase adaptive `beta`, early stop, add human eval set, regression checks for length bias |
| PPO return unstable or KL explodes | Too many epochs per rollout, high learning rate, unnormalized advantages | Mean KL above ~0.02, clip fraction >0.4 | Cap epochs, normalize advantages, compute ratios via `exp(log_new - log_old)` |
| GRPO produces no learning signal | Group size too small (`G = 1`) or verifier constant | Zero variance in group rewards; advantages all zero | Use `G = 8–64`, fix verifier bugs, check length normalization |
| RLVR reward high but reasoning shallow | Verifier accepts malformed answers or format reward dominates | Correct outputs without valid reasoning; format-reward saturation | Harden answer extraction, audit verifier edge cases, rebalance accuracy vs format weights |
| Reasoning outputs mix languages or are unreadable | RLVR-only shaping without consistency or cold-start data | Language-mixing rate rises during RL | Add cold-start SFT, language-consistency reward, rejection-sampling SFT stage |
| Distilled student overfits teacher style | Training only on long accepted traces | Student mimics length without accuracy gain | Filter/truncate traces, mix student-generated attempts, evaluate accuracy and length separately |
| DPO model overfits or forgets reference behavior | Weak preference data or poorly tuned `beta` | Preference accuracy high but held-out quality drops | Curate preference pairs, sweep `beta`, keep reference anchor and held-out evals |
| Sampling gives different answers on every call | Non-zero temperature, no seed, provider-side variance | Output diversity across identical requests | Set `temperature = 0`, fix `top_p` and seed, cache outputs when determinism matters |
| Fixed-slip/narrow-sim policy fails on real hardware | Simulator reality gap and under-randomized training | Evaluation slip sweep shows steep return drop outside training range | Widen domain randomization, system identification, teacher-student distillation, safety shield |
| Value iteration diverges or values unbounded | `gamma = 1` with infinite horizon or missing terminal state | Values grow without bound across backups | Use `gamma < 1` or add finite horizon/absorbing terminal; verify contraction |
| Q-network oscillates or diverges | Deadly triad: no replay buffer or target network | TD error spikes; return oscillates | Add replay buffer, target network, Double DQN selection, reward normalization |

**Bad:** optimize a proxy reward (reward model or flawed verifier) without a KL anchor, held-out human evaluation, or regression checks.

**Good:** constrain the policy near the reference, inspect KL and clip diagnostics every update, and keep a held-out evaluation suite plus human spot checks for every post-training stage.

## 5. Expert judgment (when to use and when not to)

*Table 9: Method selection for post-training.*

| Method | Cost | Latency of pipeline | Complexity | Best fit |
|---|---|---|---|---|
| SFT (behavior cloning) | Low to medium | Days to hours for small models | Low | Teaching format, instruction following, domain behavior from demonstrations |
| RLHF (RM + PPO) | High | Days to weeks | High | Explicit inspectable reward model, online optimization, complex preference criteria |
| DPO / KTO / ORPO / SimPO | Medium | Days | Medium | Preference alignment without a reward model or PPO loop; strong preference pairs available |
| RLAIF / Constitutional AI | Medium | Days | Medium | Scaling preference labels with model critique and a written constitution |
| RLVR + GRPO | Medium to high generation cost | Days to weeks | Medium | Reasoning tasks with deterministic verifiable rewards; removes the critic network |
| Rejection-sampling distillation | Medium (generation heavy) | Days | Low to medium | Transferring reasoning behavior from a strong teacher to a smaller student |
| Best-of-N with verifier/RM | Medium (scales with N) | Inference-time | Low | Quality boost without retraining; latency and cost budget allow multiple samples |
| Greedy / low-temperature sampling | Very low | Inference-time | Low | Deterministic extraction, classification, and consistency-critical tasks |

**Use this when:** turning a base model into a usable assistant, aligning to preferences, or improving reasoning with verifiable rewards — and when choosing between value-based RL (tabular/games/control) and policy optimization (continuous actions, language models).

**Choose an alternative when:** you only need format or knowledge behavior (prefer SFT, retrieval, or prompting over RL), or when a single deterministic verifier makes best-of-N or GRPO sufficient without a learned reward model.

**Anti-pattern to avoid:** treating post-training methods as interchangeable recipes — SFT, RLHF, DPO, GRPO, and constitutional AI produce different artifacts with different provenance and data requirements; a manifest should record which alignment path produced each release.

## 6. Sources and evolution

- **Chip Huyen, *AI Engineering*, Chapters 1–2:** base model to assistant framing, InstructGPT 98%/2% compute split, SFT behavior-cloning costs and labeler statistics (90% college degree, 30 minutes and USD 10–25 per pair, 13,000 pairs ≈ USD 130k), pairwise preference rationale and 73% agreement, Llama 2 comparison pricing, Bradley-Terry loss, DPO/RLAIF, best-of-N (Stitch Fix, Grab), sampling parameters and the `[1, 2]` temperature worked example, logprobs and average logprob, test-time compute and 30× verifier result, inconsistency and hallucination hypotheses, and necessity of post-training.
- **Prince, *Understanding Deep Learning* (2023/2026), Chapter 19:** RL as MDPs, temporal-difference learning, Q-learning, and policy-gradient foundations [1][2].
- **Raschka, *Build a Reasoning Model (From Scratch)* (2026), Chapters 6–8:** RLVR with rule-based accuracy and format rewards, GRPO token-level clipped objective and KL estimators, rejection sampling, and distillation of reasoning traces [9][6][8].
- **AI Engineering from Scratch, Phase 9:** MDPs and GridWorld, policy/value iteration and contraction, Monte Carlo evaluation and control, TD/Q-learning/SARSA/Expected SARSA/Double Q, DQN replay and target networks, REINFORCE, baselines, actor-critic and GAE, A2C/A3C, PPO clipped surrogate and diagnostics, reward modeling and RLHF loop, multi-agent RL (CTDE/MAPPO/QMIX/COMA, self-play/league), sim-to-real (DR, system ID, teacher-student), AlphaZero/MuZero, and GRPO group-relative advantage.
- **AI Engineering from Scratch, Phase 10, Lessons 06–09:** SFT masked loss and data mixing to reduce forgetting, Alpaca and 7B fine-tuning benchmarks, RLHF InstructGPT hyperparameters (`beta = 0.02`, `lr = 1.5e-5`, 256K episodes, 4 PPO epochs), DPO derivation and training loop, KTO/ORPO/SimPO family, Constitutional AI critique-revise loop, GRPO without a value network, and the evaluation harness with Goodhart's law warning.
- **Ouyang et al. (2022), Rafailov et al. (2023), Shao et al. (2024), DeepSeek-AI (2025):** InstructGPT RLHF recipe, DPO closed-form preference objective, GRPO group-relative policy optimization, and DeepSeek-R1 RLVR cold-start/rejection-sampling/distillation recipe [3][5][6][8].
- **Evolution:** post-training moved from SFT plus RLHF-PPO toward SFT plus DPO/RLAIF for preference alignment, and toward verifier-driven RL (GRPO/RLVR) plus distilled reasoners for reasoning models, removing the critic or reward model where possible. Hyperparameter values, pricing, compute-share figures, and verifier-scaling observations are recipe- and era-specific snapshots; re-verify before reusing them in new pipelines.

## Active recall

### Question 1

A team trains an RLHF reward model with 95% pairwise accuracy, then runs PPO with `beta = 0` and sees reward climb smoothly while human raters say quality drops. Diagnose the failure and name the fixes.

> [!success]- Show solution
> **Answer:** This is reward hacking caused by unconstrained optimization against an imperfect reward model; the policy finds out-of-distribution completions that score high under the RM. Fix with a nonzero KL penalty to the frozen SFT reference (`beta > 0`, adaptive KL control), early stopping, held-out human evaluation, and regression checks for length and formatting exploits.
>
> **Why:** The RM is only trustworthy near its training distribution; the KL term anchors the policy there, and human evaluation catches over-optimization the RM itself cannot.

### Question 2

Explain the difference between Q-learning and SARSA targets, and why SARSA tends to avoid the cliff in cliff-walking.

> [!success]- Show solution
> **Answer:** Q-learning uses `r + gamma * max_a' Q(s', a')`, assuming the greedy best action next regardless of the behavior policy, so it is off-policy and learns the optimal path even while exploring. SARSA uses `r + gamma * Q(s', a')` for the action actually taken by the epsilon-greedy policy, so it is on-policy and its values reflect the cost of exploratory slips near the cliff; its greedy extraction therefore stays farther from the edge.
>
> **Why:** The target defines which policy is being evaluated — an optimistic greedy assumption versus the actual exploratory behavior — which changes risk-sensitive values near harmful transitions.

### Question 3

What diagnostic signals tell you a PPO update is too aggressive, and what adjustments restore stability?

> [!success]- Show solution
> **Answer:** Watch mean KL between new and old policies (expected roughly 0–0.02), clip fraction (roughly 0.1–0.3; sustained above ~0.4 is too aggressive), and critic explained variance (should climb toward 1). Restore stability by reducing epochs per rollout, lowering the learning rate, using larger batches or more environments, normalizing advantages, and computing probability ratios with `exp(log_new - log_old)`.
>
> **Why:** PPO's soft trust region only holds if each update stays close to the rollout distribution; KL and clip fraction are the direct observable proxies of that distance.

### Question 4

Why does DPO still need preference data, and when would you choose RLHF-PPO over DPO or GRPO instead?

> [!success]- Show solution
> **Answer:** DPO is derived by reparameterizing an implicit reward relative to a reference model, so its gradient depends entirely on `(prompt, preferred, rejected)` preference pairs; it removes the separate reward model and PPO loop, not the preference supervision. Choose RLHF-PPO when you need an explicit, independently inspectable reward model that can score arbitrary new outputs or an online optimization loop; choose GRPO when a deterministic verifier can score groups of reasoning outputs and you want to drop the critic network.
>
> **Why:** Each method trades off the supervision source (pairwise preferences, model judgments, or verifiable rewards), the availability of an inspectable scalar reward, and operational complexity.

### Question 5

A GRPO run on math problems produces zero gradient after 200 steps even though `G = 16` and the policy loss is normal. What two data-level causes should you check first?

> [!success]- Show solution
> **Answer:** Check reward variance within each group: if every sampled completion gets the same reward (all correct on easy prompts or all wrong on too-hard prompts), then `r_i - mean(r) = 0` and advantages vanish. Also check verifier correctness and whether answer extraction fails for all responses, which makes the reward constant zero. Mix prompt difficulty so groups contain both correct and incorrect samples, or filter zero-variance groups.
>
> **Why:** Group-relative advantages are computed from within-group comparisons; without reward spread inside a group there is no learning signal regardless of the optimizer.

### Question 6

How does rejection-sampling distillation differ from on-policy RLVR, and what failure can it hide?

> [!success]- Show solution
> **Answer:** Rejection-sampling distillation samples many candidate traces from a teacher or current model, keeps only verifier-accepted ones, and fine-tunes a student by supervised learning on them; RLVR instead optimizes the model directly on its own samples using policy gradients with reward advantage. Distillation is simpler and cheaper per update but only sees accepted trajectories and cannot correct the student's own characteristic errors on prompts where no teacher sample succeeded; it can also copy teacher verbosity or stylistic artifacts.
>
> **Why:** Supervised imitation on filtered outputs transfers behavior without exploration, while RLVR shapes the sampling distribution on the student's own outputs including failures.

## References

1. **Richard S. Sutton, Andrew G. Barto (2018).** *Reinforcement Learning: An Introduction* (2nd ed.). MIT Press — MDPs, dynamic programming, TD learning, and policy-gradient foundations [1].
2. **Simon J. D. Prince (2023/2026).** *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4 — Chapter 19 reinforcement learning foundations [2].
3. **Long Ouyang, Jeff Wu, Xu Jiang et al. (2022).** *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — InstructGPT RLHF recipe and KL-controlled PPO [3].
4. **John Schulman, Filip Wolski, Prafulla Dhariwal et al. (2017).** *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. https://arxiv.org/abs/1707.06347 — clipped surrogate objective [4].
5. **Rafael Rafailov, Archit Sharma, Eric Mitchell et al. (2023).** *Direct Preference Optimization: Your Language Model is Secretly a Reward Model.* arXiv:2305.18290. https://arxiv.org/abs/2305.18290 — closed-form preference objective without a reward model [5].
6. **Zhihong Shao, Peiyi Wang, Qihao Zhu et al. (2024).** *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — Group Relative Policy Optimization [6].
7. **Volodymyr Mnih, Koray Kavukcuoglu, David Silver et al. (2013).** *Playing Atari with Deep Reinforcement Learning.* arXiv:1312.5602. https://arxiv.org/abs/1312.5602 — deep Q-learning with experience replay [7].
8. **DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025).** *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — RLVR with rule-based rewards, R1-Zero, cold-start SFT, and distillation [8].
9. **Sebastian Raschka (2026).** *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7 — RLVR, GRPO objective details, rejection sampling, and distillation [9].
10. **Hunter Lightman, Vineet Kosaraju, Yura Burda et al. (2023).** *Let's Verify Step by Step.* arXiv:2305.20050. https://arxiv.org/abs/2305.20050 — verifier-guided reasoning and process supervision context [10].
11. **Charlie Snell, Jaehoon Lee, Kelvin Xu et al. (2024).** *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters.* arXiv:2408.03314. https://arxiv.org/abs/2408.03314 — test-time compute scaling versus parameter scaling [11].
12. **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — post-training, sampling, and test-time compute framing [12].
