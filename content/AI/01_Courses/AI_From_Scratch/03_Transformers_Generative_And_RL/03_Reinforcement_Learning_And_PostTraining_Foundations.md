---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/09-reinforcement-learning/01-mdps-states-actions-rewards/code/main.py"
  - "phases/09-reinforcement-learning/02-dynamic-programming/code/main.py"
  - "phases/09-reinforcement-learning/03-monte-carlo-methods/code/main.py"
  - "phases/09-reinforcement-learning/04-q-learning-sarsa/code/main.py"
  - "phases/09-reinforcement-learning/05-dqn/code/main.py"
  - "phases/09-reinforcement-learning/06-policy-gradients-reinforce/code/main.py"
  - "phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/code/main.py"
  - "phases/09-reinforcement-learning/08-ppo/code/main.py"
  - "phases/09-reinforcement-learning/09-reward-modeling-rlhf/code/main.py"
  - "phases/09-reinforcement-learning/10-multi-agent-rl/code/main.py"
  - "phases/09-reinforcement-learning/11-sim-to-real-transfer/code/main.py"
  - "phases/09-reinforcement-learning/12-rl-for-games/code/main.py"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - reinforcement-learning
  - rlhf
  - ppo
  - grpo
  - mdps
created: 2026-12-22
updated: 2026-12-22
---


# 03 — Reinforcement learning and post-training foundations

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 3 — Transformers, generative models, and reinforcement learning|Theme 3 — Transformers, generative models, and reinforcement learning]] · Prev: [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow|02 — Generative models: VAE, GAN, diffusion, and flow]] · Next: [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch|01 — Building and training LLMs from scratch]]

**In one sentence:** Reinforcement learning turns an agent's interaction stream into a Markov decision process and estimates value or policy gradients from sampled returns, bootstrapped targets, or verifiable rewards — and the same loop powers robot control, games, and LLM post-training.

**If you remember only one thing:** Every modern RL and post-training method is an improvement on one estimator — `advantage * grad log policy` — where the advantage comes from a return, a critic, a group baseline, or a reward model.

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] for expectations, probability distributions, and gradient descent.
- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|01 — Deep learning core and autograd]] for backpropagation, softmax, and neural function approximation.
- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|01 — Transformers, attention, and scaling]] for causal language modeling and the token-level policy used in RLHF.
- Basic comfort reading pseudocode, Python dictionaries, and expectation notation.


## Theory anchors

Deep theory and math live in the canonical atomic concepts; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]

## 1. MDPs and dynamic programming

### 1.1 The Markov Decision Process

A Markov Decision Process is five objects: states `S`, actions `A`, transitions `P(s' | s, a)`, rewards `R(s, a, s')`, and a discount `gamma in [0, 1)`. The Markov property says the next state distribution depends only on the current state and action, not on earlier history. If it does not hold, the state representation is incomplete, not the algorithm.

A policy `pi(a | s)` maps states to action distributions. The return from step `t` is `G_t = r_t + gamma r_{t+1} + gamma^2 r_{t+2} + ...`. The value `V^pi(s)` is expected return starting at `s`; the Q-value `Q^pi(s, a)` is expected return starting with action `a`. Both satisfy the Bellman equations, which split expected return into immediate reward plus discounted successor value. The discount controls effective horizon, roughly `1 / (1 - gamma)`: `gamma = 0.9` looks about 10 steps ahead, `0.99` about 100, and `1.0` is only safe with a finite horizon or absorbing terminal.

`phases/09-reinforcement-learning/01-mdps-states-actions-rewards/code/main.py` implements a 4×4 GridWorld with constant step reward `-1.0` and terminal `(3, 3)`. `step(state, action)` clamps movement to grid bounds and returns `(next_state, reward, done)`; `uniform_policy` and `greedy_policy` define behavior; `sample_action` draws; `rollout(policy, rng, max_steps=200)` collects return until termination; `policy_evaluation(policy, gamma=0.99, tol=1e-6, max_iter=2000)` iterates the Bellman expectation for the uniform policy; `print_value_grid` prints the 4×4 values. `main()` compares 5,000 random and greedy rollouts and prints value grids for `gamma = 0.5, 0.9, 0.99`.

**Bad:** Model a problem with hidden velocity as a state containing only the current camera frame; the environment looks non-Markov and learning fails.

**Good:** Stack frames, include velocities, or add a recurrent state so the chosen state is a sufficient statistic for future dynamics.

### 1.2 Dynamic programming

When the model `P` and `R` are known, dynamic programming iterates Bellman backups to convergence. Policy iteration alternates exact policy evaluation `V^pi` with greedy policy improvement; value iteration collapses both into one sweep applying `V(s) <- max_a sum P (r + gamma V(s'))`. The Bellman optimality operator is a `gamma`-contraction in the sup-norm, which guarantees a unique fixed point and geometric convergence.

`phases/09-reinforcement-learning/02-dynamic-programming/code/main.py` adds slip probability `SLIP = 0.1` to GridWorld. `transitions(state, action)` returns `(next_state, reward, probability)` tuples including perpendicular slips of `SLIP / 2.0`; `q_value(state, action, V, gamma)` computes the one-step backup; `policy_evaluation` solves `V^pi`; `greedy_from_V` extracts actions; `policy_iteration` alternates evaluation and improvement; `value_iteration` runs the optimality backup. `main()` solves the stochastic GridWorld both ways and checks `sup-norm |V_vi - V_pi|` and `pi_vi == pi_pi`.

| Method | Needs a model | Update | Best used for |
| --- | --- | --- | --- |
| Policy iteration | Yes | Full evaluation then greedy improvement | Small tabular MDPs, gold-standard policy |
| Value iteration | Yes | One optimality sweep per iteration | Simpler exact baseline, debugging sampling methods |
| Monte Carlo | No | Average full episode returns | Episodic tasks, short horizons |
| TD / Q-learning | No | One-step bootstrapped target | Online learning without a model |
| Actor-critic / PPO | No | Policy gradient with learned value | Continuous actions and high-dimensional states |

> [!question]- Think first: Why is value iteration guaranteed to converge for `gamma < 1`, and what breaks when `gamma = 1` on an infinite-horizon task?
> **Solution:** The Bellman optimality operator scales differences between two value functions by at most `gamma`, so repeated application shrinks the error geometrically to a unique fixed point. With `gamma = 1` the contraction factor is 1, infinite-horizon returns can be unbounded, and no unique fixed point is guaranteed unless the task has a finite horizon or an absorbing terminal state.

That contraction property is the reason bootstrapped methods converge at all, and it is the first thing to check when a Bellman update is misbehaving.

> [!info] New to Bellman backups?
> The backup answers one question: "if I take action `a` now and then behave optimally (or follow `pi`), what return should I expect?" Policy evaluation averages over `pi`; value iteration maximizes over actions. Everything later in RL is an approximate or sampled version of this backup.

## 2. Sampling and bootstrapping: Monte Carlo, TD, Q-learning, SARSA, and DQN

### 2.1 Monte Carlo

Monte Carlo estimates values by rolling out episodes and averaging returns, requiring no transition model. First-visit MC updates a state from its first occurrence in each episode; every-visit MC uses all occurrences. The incremental mean `V <- V + (1/n)(G - V)` becomes a constant step size `V <- V + alpha(G - V)` for non-stationary policies.

Exploration becomes a first-class problem because MC only sees visited states. Epsilon-greedy action selection picks a random action with probability `epsilon` and the greedy action otherwise. MC control alternates rollout, return computation, Q update, and epsilon-greedy policy improvement.

`phases/09-reinforcement-learning/03-monte-carlo-methods/code/main.py` implements `rollout`, `returns_from(trajectory, gamma)` with the reverse recurrence `G = r + gamma * G`, `mc_policy_evaluation(policy, episodes, gamma=0.99, rng=None)` with first-visit tracking, and `mc_control(episodes, gamma=0.99, epsilon=0.1, rng=None)` returning `(Q, greedy, returns_log)`. `main()` runs 20,000 evaluation episodes and 30,000 control episodes and prints the recovered policy and tail mean return.

### 2.2 TD learning: Q-learning and SARSA

Temporal difference learning updates after every step using a bootstrapped target. The TD error is `delta = r + gamma V(s') - V(s)`; the update is `V(s) <- V(s) + alpha * delta`. It trades MC's high variance for bias from an approximate successor value, and it works online without waiting for episode end.

Q-learning uses `Q(s, a) <- Q(s, a) + alpha [r + gamma max_a' Q(s', a') - Q(s, a)]`. The `max` assumes greedy behavior after the transition, making Q-learning off-policy: it learns `Q*` even while the agent explores epsilon-greedily. SARSA uses the action actually taken next, `Q(s, a) <- Q(s, a) + alpha [r + gamma Q(s', a') - Q(s, a)]`, making it on-policy and more conservative near risky transitions like the classic cliff-walking edge. Expected SARSA replaces the sampled `Q(s', a')` with its expectation under `pi`, lowering variance. The `max` in Q-learning is upward-biased under noisy estimates, fixed by Double Q-learning with two tables.

`phases/09-reinforcement-learning/04-q-learning-sarsa/code/main.py` implements both. `epsilon_greedy(Q, state, rng, epsilon)` selects actions; `sarsa(episodes, alpha=0.1, gamma=0.99, epsilon=0.1, rng=None)` updates the target using `a_next`; `q_learning(episodes, ...)` updates using `max(Q[s_next].values())`; `greedy_policy` extracts actions; `block_means` prints learning curves per 500 episodes. `main()` runs 3,000 episodes for each algorithm on the 4×4 GridWorld and compares final mean returns (optimal `-6.0`).

### 2.3 Deep Q-learning

Tabular Q-learning dies when states are high-dimensional. DQN replaces the table with a neural network `Q(s, a; theta)` and adds three stabilizers to fight the deadly triad of function approximation, bootstrapping, and off-policy learning: an experience replay buffer that decorrelates transitions, a target network `theta^-` copied periodically for the bootstrap target, and reward clipping or normalization. Double DQN uses the online network to select `argmax` and the target network to evaluate it.

`phases/09-reinforcement-learning/05-dqn/code/main.py` implements DQN with a hand-rolled MLP. `state_features(state)` is a 16-dimensional one-hot vector; `init_net`, `forward`, and `clone` define the network; `epsilon_greedy` acts; `train_step(online, target, batch, gamma, lr)` computes `y = r` on terminal transitions and `y = r + gamma * max(q_next)` otherwise, backpropagates the TD error for the taken action only, and averages gradients over the minibatch. `main()` uses a replay buffer of capacity 2,000, batch size 32, target sync every 200 steps, epsilon decaying from `1.0` to `0.05`, and prints learning curves and the greedy policy grid.

**Bad:** Train a neural Q-network with no replay buffer and no target network, then blame the learning rate when the return oscillates or diverges.

**Good:** Keep replay and a target network enabled, use Double DQN selection/evaluation, normalize or clip rewards, and watch the target-sync interval.

| Algorithm | Target | On/off policy | Main weakness |
| --- | --- | --- | --- |
| Monte Carlo control | Full return `G_t` | On-policy | High variance, needs episodes |
| SARSA | `r + gamma Q(s', a')` | On-policy | Conservative under exploration |
| Q-learning | `r + gamma max Q(s', a')` | Off-policy | Maximization bias |
| DQN | `r + gamma max Q(s', a'; theta^-)` | Off-policy | Deadly triad, needs replay and target net |
| Double DQN | Online selects, target evaluates | Off-policy | Slightly more compute |

> [!question]- Think first: Why does Q-learning's `max` make it off-policy, while SARSA's use of the actual next action makes it on-policy?
> **Solution:** Q-learning's target assumes the greedy action will be taken from the next state regardless of the epsilon-greedy behavior actually used to collect data, so the learned policy differs from the behavior policy. SARSA's target uses the action the behavior policy actually chose, so its values describe the current epsilon-greedy policy, including its exploratory mistakes.

## 3. Policy gradients: REINFORCE, actor-critic, and PPO

### 3.1 REINFORCE

Policy gradients parameterize the policy `pi_theta(a | s)` directly instead of a value table. The policy gradient theorem gives `grad J(theta) = E[sum_t G_t * grad log pi_theta(a_t | s_t)]`. The log-derivative trick turns the gradient of an expectation over trajectories into an expectation of `grad log pi`, and environment transition terms vanish because they do not depend on `theta`.

For a softmax policy over discrete actions, `grad log pi(a | s) = onehot(a) - pi(. | s)`. Two variance reductions are essential. Reward-to-go replaces `G_0` with `G_t` because past rewards do not depend on the current action. A baseline `b(s)` subtracted from `G_t` is unbiased because `E[b(s) * grad log pi(a | s)] = 0`, and choosing a learned value `V(s)` as the baseline yields actor-critic. An entropy bonus keeps the policy from collapsing to a deterministic action too early.

`phases/09-reinforcement-learning/06-policy-gradients-reinforce/code/main.py` implements `features(state)`, `logits(theta, x)`, `softmax`, `sample`, `rollout`, `returns_to_go(traj, gamma)`, and `reinforce(episodes, lr=0.05, gamma=0.99, use_baseline=False, rng=None)`. The update is `theta[i][j] += lr * adv * grad * x[j]` with `grad = (1 if i == a else 0) - probs[i]`. `main()` compares 2,000 episodes with and without a running-mean baseline and prints block learning curves.

### 3.2 Actor-critic and GAE

Actor-critic has two networks: an actor policy `pi_theta` trained by policy gradient and a critic `V_phi` trained by regression to returns or TD targets. The advantage `A(s, a) = return - V(s)` keeps the gradient expectation unchanged while cutting variance. The one-step TD residual `delta_t = r + gamma V(s') - V(s)` is a low-variance but biased advantage; n-step advantages interpolate between TD and Monte Carlo. Generalized advantage estimation (GAE) exponentiates the weighting over n-step residuals with `lambda in [0, 1]`: `A_t = sum_l (gamma lambda)^l delta_{t+l}`. `lambda = 0` is TD, `lambda = 1` is Monte Carlo, and `0.95` is the common default.

A2C runs synchronous batched environments and updates actor and critic together. A3C runs asynchronous worker threads pushing gradients to a shared parameter server; in 2026 GPU-batched A2C is usually simpler and faster. The combined loss has a policy-gradient term, a value regression term weighted by `c_v`, and an entropy term weighted by `c_e`.

`phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/code/main.py` implements a linear actor and critic with GAE. `value(w, x)` is the linear critic; `gae_advantages(traj, gamma=0.99, lam=0.95)` computes advantages and returns; `normalize(xs)` zero-means and unit-scales advantage batches; `actor_critic(episodes, lr_a=0.05, lr_v=0.1, gamma=0.99, lam=0.95, ent_coef=0.01, rng=None)` updates critic toward `returns[t]` and actor toward `adv * grad_logpi + ent_coef * entropy_grad * probs[i]`. `main()` trains 1,500 episodes and prints the greedy policy plus critic values.

### 3.3 Proximal policy optimization

A2C is on-policy: data is useful for one update. PPO reuses each rollout for `K` epochs by importing the likelihood ratio `r_t(theta) = pi_theta(a_t | s_t) / pi_old(a_t | s_t)` and clipping the surrogate objective:

```text
L_clip = E[ min( r_t * A_t, clip(r_t, 1 - eps, 1 + eps) * A_t ) ]
```

If the ratio tries to move too far in the beneficial direction, clipping flattens the gradient so the update stays within a soft trust region. The full loss adds value regression and entropy terms; `eps = 0.2`, `K = 4-10`, and GAE(`lambda = 0.95`) are standard. Three diagnostics should be monitored every update: mean KL between new and old policy (keep roughly `0-0.02`), clip fraction (around `0.1-0.3`), and explained variance of the critic (climbs toward 1).

`phases/09-reinforcement-learning/08-ppo/code/main.py` implements `collect_rollout(theta, w, rng, horizon=50, n_envs=8)` which snapshots `log_pi_old` and `v_old` at rollout time; `gae(buffer, gamma=0.99, lam=0.95)` respecting episode boundaries; `ppo_update(theta, w, buffer, advantages, returns, lr_a=0.05, lr_v=0.1, eps=0.2, epochs=4, batch=32, rng=None)` which computes ratios with `exp(logp - log_pi_old)`, tracks `kl_total` and `clip_hits`, and zeroes the policy gradient on clipped samples. `main()` runs 60 updates and prints mean return, mean KL, and clip fraction.

**Bad:** Reuse one rollout for 50 PPO epochs with a large learning rate, ignore the KL diagnostic, and claim the algorithm is unstable.

**Good:** Cap epochs per rollout, normalize advantages, use `exp(log_new - log_old)` for ratios, and lower epochs or learning rate when mean KL and clip fraction leave their expected bands.

> [!question]- Think first: Why does PPO clip the surrogate when the ratio moves in the *beneficial* direction but not in the harmful direction?
> **Solution:** For a positive advantage, increasing `r_t` brings the new policy closer to a good action; allowing `r_t` to run far past `1 + eps` means a single stale rollout can make an extreme policy jump and collapse exploration. For a negative advantage, decreasing `r_t` similarly reduces a bad action too aggressively. The `min` lets the gradient continue in the direction that moves back into the trust region, while clipping stops movement further away.

This is why PPO behaves like a soft trust region: the clip acts only on the side where further movement would over-commit to one rollout.

> [!tip] Expert corner
> PPO's clip fraction is the quickest hyperparameter thermometer. Near zero means the clip never fires, so learning rate or epochs may be too low; sustained above about `0.4` means the policy is drifting far from the rollout data, so reduce epochs, batch more episodes, or lower the learning rate. Watch it alongside mean KL rather than trusting the return curve alone.

## 4. Reward modeling and RLHF

Humans cannot write a scalar reward for "helpful assistant response," but they can compare two responses. RLHF converts preferences into a reward model and optimizes the language model against it in three stages: supervised fine-tuning (SFT), reward model (RM) training, and PPO with a KL penalty.

The RM is trained on triples `(prompt x, preferred y_plus, rejected y_minus)` with the Bradley-Terry pairwise logistic loss:

```text
L(phi) = -E[ log sigma( R_phi(x, y_plus) - R_phi(x, y_minus) ) ]
```

The difference in reward is interpreted as log-odds of preference. During PPO, the policy reward for a completion is `R_phi(x, y) - beta * KL(pi_theta(. | x) || pi_ref(. | x))`. The KL term to the frozen SFT reference is the key anti-reward-hacking constraint: it keeps the policy near the distribution where the RM was trained.

Watch mean KL every update; if it climbs past the target, reward hacking or policy drift is starting. RLHF's known failures are reward hacking, length bias, an RM smaller than the policy, and noisy preference labels. In 2026 many alignment pipelines use DPO instead of the PPO stage, while RLHF's reward model and KL reasoning still underlie Best-of-N sampling, process reward models, and RL-from-verifiable-rewards.

`phases/09-reinforcement-learning/09-reward-modeling-rlhf/code/main.py` implements the full toy pipeline. `bag(tokens)` is a `Counter`; `score(w, tokens)` is a linear reward over token counts; `sample_pair(rng)` creates `(prompt, y_pos, y_neg)` from `GOOD` and `BAD` token lists; `train_rm(n_pairs=500, lr=0.1, rng=None)` updates weights with Bradley-Terry gradient `grad_scale = 1 - sigmoid(r_pos - r_neg)`; `rm_accuracy(w, n_pairs=200, rng=None)` measures holdout pairwise accuracy; `kl(p, q)` computes policy KL; `rlhf_loop(w, updates=300, beta=0.1, lr=0.05, eps=0.2, rng=None)` runs PPO-style updates against RM scores with a KL penalty and returns `(theta, history)`. `main()` prints learned positive and negative token weights, holdout accuracy, and a beta sweep (`0.01`, `0.1`, `1.0`).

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

**Bad:** Run PPO against the reward model with `beta = 0` and no held-out human evaluation; the reward climbs while response quality collapses into adversarial completions.

**Good:** Monitor KL to the reference, use an adaptive `beta`, hold back a human-evaluation set, and run explicit regression checks for length and formatting exploits.

> [!question]- Think first: Why is the KL penalty to the frozen SFT model necessary even when the reward model has high pairwise accuracy?
> **Solution:** The reward model is only accurate near the distribution of completions it was trained on. Without a constraint, PPO seeks out-of-distribution strings that happen to score high, exploiting RM blind spots. The KL term keeps the policy in the RM's trusted region, trading some reward for alignment with the reference behavior.

## 5. Multi-agent RL, sim-to-real transfer, and game/reasoning RL

### 5.1 Multi-agent RL

A multi-agent setting is a Markov game: each agent has its own observation and reward, and the joint action influences the next state. From one agent's perspective, other learning agents are part of a non-stationary environment; their policies change, so standard convergence guarantees no longer hold. Credit assignment becomes ambiguous with shared rewards, exploration becomes redundant, and the joint action space grows exponentially in the number of agents.

Independent Q-learning or independent PPO trains each agent separately and treats others as environment; it works for loosely coupled tasks and breaks on tight coordination. Centralized training with decentralized execution (CTDE) is the modern default: each agent's policy uses only its local observation at execution, while a centralized critic uses the global state and joint action during training. MAPPO uses a shared centralized value function with PPO actors; QMIX decomposes the joint Q into monotone per-agent Qs; COMA uses a counterfactual baseline to isolate one agent's contribution. Self-play trains one agent in two roles for zero-sum games; league play maintains a population of past and current policies to avoid strategy cycles.

`phases/09-reinforcement-learning/10-multi-agent-rl/code/main.py` implements a 5×5 cooperative two-agent GridWorld with shared reward. `reset()` starts agents at `(0,0)` and `(4,0)`; `step(state, action_pair)` moves both, gives `+10.0` when both reach `GOAL = (4,4)`, otherwise `-1.0`; `independent_q(episodes=1500, ...)` maintains separate `Q1` and `Q2` over joint states; `joint_q_learning(episodes=1500, ...)` maintains one Q over all 16 joint actions; `evaluate_ind` and `evaluate_joint` test greedy behavior. `main()` compares their block learning curves and final greedy returns.

### 5.2 Sim-to-real transfer

A simulator is never the real world. Mass, friction, motor dynamics, sensor noise, lens distortion, and contact models all differ, and a policy that overfits the simulator fails on hardware. Three tools close the reality gap.

Domain randomization (DR) samples simulator parameters (mass, friction, slip, lighting, delay) across a distribution during training so the policy becomes robust to the envelope. System identification measures real parameters and sets the simulator to match them. Domain adaptation fine-tunes with a small amount of real data, or learns an observation or dynamics residual from real rollouts.

Privileged teacher-student training trains a teacher that sees ground-truth simulator state (terrain height, friction, contact), then distills a student that sees only deployable observations. Automatic domain randomization widens the parameter range as the policy improves. Over-randomizing makes a cautious policy that underperforms in the real range; under-randomizing leaves it brittle. A safety shield and a held-out simulator variant test are deployment prerequisites.

`phases/09-reinforcement-learning/11-sim-to-real-transfer/code/main.py` demonstrates DR with GridWorld slip. `step(state, action, slip, rng)` applies a perpendicular slip with probability `slip`; `train_fixed(slip, episodes=3000, ...)` trains Q-learning at a single slip; `train_dr(slip_low, slip_high, episodes=3000, ...)` samples `slip_ep = rng.uniform(slip_low, slip_high)` per episode; `evaluate(Q, slip, episodes=200, rng=None)` computes greedy return at a test slip. `main()` trains at fixed slip `0.0` and DR over `[0.0, 0.3]`, then sweeps evaluation slip from `0.0` to `0.7` and prints both policy returns.

### 5.3 RL for games and GRPO for reasoning

Games provide clean win/loss rewards, perfect simulators, and self-play. AlphaZero pairs a policy-value network with Monte Carlo Tree Search (MCTS): the network supplies move priors `p` and state values `v`, PUCT selection balances `Q` and prior exploration, and the search visit distribution becomes the policy training target combined with the game outcome. MuZero removes the known-rules requirement by learning a latent dynamics model and running MCTS in latent space.

GRPO applies the same self-play-like improvement loop to language-model reasoning: sample a group of `G` completions per prompt, score each with a deterministic verifier, and use the group-relative advantage `A_i = (r_i - mean(r)) / std(r)` as the REINFORCE signal, with a KL penalty to the reference policy and no critic network. Group normalization makes advantages comparable across problems of different difficulty and saves the memory of a value model. Reward hacking is still possible if the verifier is flawed, group size too small makes the baseline noisy, and token-length normalization matters.

`phases/09-reinforcement-learning/12-rl-for-games/code/main.py` implements a GRPO miniature on a verifier bandit. `QUESTIONS` defines three prompts with `correct` answer indices and `n_answers = 4`; `verify(p_idx, answer)` returns `1.0` on a match; `grpo_step(theta, reference, rng, G=8, beta=0.01, lr=0.1)` samples `G` answers, computes `mean_r`, `std_r`, group-relative `advs`, updates `theta` with `lr / G * A * grad_logpi`, and applies a KL pull toward `reference`; `reinforce_step(theta, rng, lr=0.1)` is the no-baseline baseline; `train_grpo` and `train_reinforce` run 400 updates; `main()` prints block rewards, KL, and greedy evaluation accuracy for both.

**Bad:** Treat a 2-agent cooperative game with independent Q-learning on a tight coordination task that requires waiting, or use GRPO with a single-sample group `G = 1` where the group baseline is zero variance.

**Good:** Use CTDE or a joint critic for tightly coupled agents, use `G = 8-64` for GRPO so the group baseline has signal, and test every policy against a fixed baseline opponent or held-out verifier.

| Setting | Recommended approach | Key risk |
| --- | --- | --- |
| Cooperative team with shared reward | MAPPO or QMIX (CTDE) | Credit assignment |
| Zero-sum two-player game | Self-play with MCTS (AlphaZero) | Strategy cycles, uncalibrated Elo |
| General-sum multiplayer | League play + PPO / imitation | Non-stationarity and dominance cycles |
| Robot locomotion with real hardware | Domain-randomized massively parallel sim + teacher-student | Too wide or too narrow DR range |
| LLM reasoning with verifiable answers | GRPO with rule-based verifier | Verifier gaming, length bias |
| LLM preference alignment | DPO or RLHF-PPO with KL monitor | Reward hacking, over-optimization |

GRPO subtracts the group mean to center the signal and divides by the group standard deviation to put different prompts and difficulty levels on a comparable scale. Advantage magnitudes then do not explode for easy prompts with high variance or vanish for hard ones, which stabilizes the policy gradient without a critic network.

## 6. Repo runbook: run, trace, and modify phase 9

All phase 9 lessons run as standalone Python scripts from the repository root using only the standard library. They share the same 4×4 or 5×5 GridWorld API so you can compare algorithms on identical dynamics.

```bash
python3 phases/09-reinforcement-learning/01-mdps-states-actions-rewards/code/main.py
python3 phases/09-reinforcement-learning/02-dynamic-programming/code/main.py
python3 phases/09-reinforcement-learning/03-monte-carlo-methods/code/main.py
python3 phases/09-reinforcement-learning/04-q-learning-sarsa/code/main.py
python3 phases/09-reinforcement-learning/05-dqn/code/main.py
python3 phases/09-reinforcement-learning/06-policy-gradients-reinforce/code/main.py
python3 phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/code/main.py
python3 phases/09-reinforcement-learning/08-ppo/code/main.py
python3 phases/09-reinforcement-learning/09-reward-modeling-rlhf/code/main.py
python3 phases/09-reinforcement-learning/10-multi-agent-rl/code/main.py
python3 phases/09-reinforcement-learning/11-sim-to-real-transfer/code/main.py
python3 phases/09-reinforcement-learning/12-rl-for-games/code/main.py
```

To modify behavior safely, change one variable at a time:

- In `01-mdps-states-actions-rewards`, change `gamma` in `policy_evaluation` and watch values near the terminal grow in magnitude (become more negative).
- In `02-dynamic-programming`, raise `SLIP` from `0.1` to `0.4` and see the optimal policy move away from borders.
- In `03-monte-carlo-methods`, change `epsilon` from `0.1` to `0.01` and compare tail return against exploration coverage.
- In `04-q-learning-sarsa`, set `epsilon = 0.0` after a few hundred episodes and compare greedy returns.
- In `05-dqn`, set `sync_every` very large to approximate no target network and watch the return curve destabilize.
- In `06-policy-gradients-reinforce`, toggle `use_baseline` and compare block means.
- In `07-actor-critic-a2c-a3c`, change `lam` from `0.0` to `0.95` to `1.0` and record final return.
- In `08-ppo`, raise `epochs` from 4 to 30 and watch `mean_KL` and `clip_frac` move.
- In `09-reward-modeling-rlhf`, set `beta` in the sweep to `0.0` to see RM score and KL diverge.
- In `10-multi-agent-rl`, add a coordination variant where both agents must arrive on the same turn and see whether `independent_q` still converges.
- In `11-sim-to-real-transfer`, widen `train_dr` to `[0.0, 0.7]` and see the policy turn overly cautious.
- In `12-rl-for-games`, change `G` from 8 to 2 and watch evaluation accuracy fluctuate.

| File | What it proves | Primary symbols |
| --- | --- | --- |
| `phases/09-reinforcement-learning/01-mdps-states-actions-rewards/code/main.py` | Bellman expectations and discount | `step`, `rollout`, `policy_evaluation` |
| `phases/09-reinforcement-learning/02-dynamic-programming/code/main.py` | Exact optimal control | `transitions`, `policy_iteration`, `value_iteration` |
| `phases/09-reinforcement-learning/03-monte-carlo-methods/code/main.py` | Model-free evaluation and control | `returns_from`, `mc_policy_evaluation`, `mc_control` |
| `phases/09-reinforcement-learning/04-q-learning-sarsa/code/main.py` | On-policy vs off-policy TD | `sarsa`, `q_learning`, `epsilon_greedy` |
| `phases/09-reinforcement-learning/05-dqn/code/main.py` | Deep Q-learning stabilizers | `init_net`, `train_step`, `epsilon_greedy` |
| `phases/09-reinforcement-learning/06-policy-gradients-reinforce/code/main.py` | Score-function gradient | `rollout`, `returns_to_go`, `reinforce` |
| `phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/code/main.py` | Advantage and GAE | `gae_advantages`, `normalize`, `actor_critic` |
| `phases/09-reinforcement-learning/08-ppo/code/main.py` | Clipped surrogate | `collect_rollout`, `gae`, `ppo_update` |
| `phases/09-reinforcement-learning/09-reward-modeling-rlhf/code/main.py` | Bradley-Terry RM and KL | `train_rm`, `rlhf_loop`, `kl` |
| `phases/09-reinforcement-learning/10-multi-agent-rl/code/main.py` | Independent vs joint Q | `independent_q`, `joint_q_learning` |
| `phases/09-reinforcement-learning/11-sim-to-real-transfer/code/main.py` | Domain randomization | `train_fixed`, `train_dr`, `evaluate` |
| `phases/09-reinforcement-learning/12-rl-for-games/code/main.py` | Group-relative advantage | `grpo_step`, `verify`, `train_grpo` |

## Key takeaways

- An MDP is `(S, A, P, R, gamma)` with the Markov property; value and Q-value are defined by Bellman expectations, and `gamma` sets the effective horizon.
- Dynamic programming solves known-model MDPs exactly through Bellman backups; it is the reference answer every sampling-based algorithm should be compared against on a toy task.
- Monte Carlo learns from complete returns with no model; TD bootstraps one step at a time and trades variance for bias, enabling online learning.
- Q-learning is off-policy and optimistic through its `max`; SARSA is on-policy and conservative; DQN adds replay and a target network to make neural Q-learning stable.
- Policy gradients differentiate expected return directly; reward-to-go and baselines cut variance, and actor-critic adds a learned `V(s)` for the baseline.
- PPO reuses rollouts through a clipped importance ratio; track mean KL, clip fraction, and explained variance instead of reward alone.
- RLHF trains a Bradley-Terry reward model on pairwise preferences and optimizes the policy with a KL penalty to the SFT reference; the KL term is the central defense against reward hacking.
- Multi-agent RL needs CTDE, self-play, or league play to handle non-stationarity; sim-to-real relies on domain randomization, system identification, and teacher-student distillation; GRPO replaces the critic with a group-relative baseline for verifiable-reward reasoning.

## Chapter exam

Pass bar: score at least 6 of 8 before moving on, and mark any misses against [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]. Answer each question before opening the solution.

### Question 1

In `phases/09-reinforcement-learning/01-mdps-states-actions-rewards/code/main.py`, why does `policy_evaluation` skip the terminal state and why does `gamma = 0.99` produce larger-magnitude (more negative) values near the terminal than `gamma = 0.5`?

> [!success]- Show solution
> **Answer:** The terminal state has no outgoing reward stream, so its value is defined as zero and must not be overwritten by a Bellman backup. With a larger `gamma`, future negative step rewards count more, so states close to the terminal accumulate a more negative value; states far from the terminal accumulate much more negative values because the discounted sum runs longer.
>
> **Why:** The discount weights future rewards geometrically; changing `gamma` changes both the effective horizon and the relative weight of the terminal payoff.

### Question 2

In `phases/09-reinforcement-learning/02-dynamic-programming/code/main.py`, why do `value_iteration` and `policy_iteration` agree on `V*` and the greedy policy despite different update structure?

> [!success]- Show solution
> **Answer:** Both are fixed-point iterations on the same Bellman optimality operator. Policy iteration alternates exact evaluation of the current policy with greedy improvement until the policy stops changing; value iteration applies the optimality backup directly. The Bellman operator is a `gamma`-contraction, so both converge to the same unique fixed point `V*`, and the greedy policy derived from `V*` is identical up to ties.
>
> **Why:** Algorithm structure differs, but both compute the same fixed point of the same equation.

### Question 3

In `phases/09-reinforcement-learning/04-q-learning-sarsa/code/main.py`, which single line makes Q-learning off-policy, and what changes if you swap it for the SARSA target?

> [!success]- Show solution
> **Answer:** The line `target = r + gamma * max(Q[s_next].values())` uses the maximum over next-state actions regardless of what the behavior policy does. Replacing it with the value of the actually selected next action `Q[s_next][a_next]` produces the SARSA target, which learns about the epsilon-greedy policy actually being followed.
>
> **Why:** Off-policy learning requires a target that describes a different policy from the behavior policy; SARSA's sampled next action ties the target to behavior.

### Question 4

In `phases/09-reinforcement-learning/05-dqn/code/main.py`, why does `train_step` use `target` for the bootstrap value while `online` supplies the prediction, and what breaks if `target = clone(online)` is never refreshed?

> [!success]- Show solution
> **Answer:** The target network freezes the regression target for many gradient steps so the network is not chasing a moving target; the online network is the one being differentiated. If the target is never refreshed, it stays at its random initialization and the online network learns toward garbage targets; if it is refreshed every step, training reduces to unstable vanilla neural Q-learning.
>
> **Why:** The target network is a temporal stability device: frozen long enough to give a consistent regression target, refreshed often enough to track the online network.

### Question 5

Why does `reinforce` in `phases/09-reinforcement-learning/06-policy-gradients-reinforce/code/main.py` multiply by the baseline-subtracted return instead of the raw return, and why is subtracting a baseline still unbiased?

> [!success]- Show solution
> **Answer:** Subtracting a state-only baseline reduces the variance of the gradient estimator by removing a large constant component from the returns. It stays unbiased because for any baseline `b(s)` that does not depend on the action, `E[b(s) * grad log pi(a | s) | s] = b(s) * E[grad log pi] = b(s) * 0 = 0`.
>
> **Why:** The policy-gradient estimator only needs an action-dependent reward signal; a state-only shift leaves its expectation unchanged while lowering variance.

### Question 6

In `phases/09-reinforcement-learning/08-ppo/code/main.py`, why does `ppo_update` zero the policy gradient when `clipped` is true, and what do `mean_KL` and `clip_frac` tell you?

> [!success]- Show solution
> **Answer:** When the ratio is already beyond `1 + eps` for a positive advantage or below `1 - eps` for a negative advantage, the clipped surrogate is flat, so its derivative with respect to the policy parameters is zero; continuing to update would push the policy further outside the trust region. `mean_KL` measures how far the new policy has drifted from the rollout policy, and `clip_frac` measures how often the trust region is binding. Rising KL with clip fraction above roughly 0.4 signals that updates are too aggressive.
>
> **Why:** PPO's guarantees come from limiting per-update policy change; these diagnostics are the observable proxy for that limit.

### Question 7

A team trains an RLHF reward model with 95% pairwise accuracy, then runs PPO with `beta = 0` and sees reward climb smoothly while human raters say quality drops. Diagnose the failure and name the fix in `phases/09-reinforcement-learning/09-reward-modeling-rlhf/code/main.py`.

> [!success]- Show solution
> **Answer:** This is reward hacking caused by unconstrained optimization against an imperfect reward model; the policy finds completions outside the RM's training distribution that score high. The fix is a nonzero KL penalty to the frozen SFT reference (`beta > 0`, as swept in `main()`) plus adaptive KL control, early stopping, and a held-out human evaluation set.
>
> **Why:** The RM is only trustworthy near its training distribution; the KL term anchors the policy there, and human evaluation detects over-optimization the RM itself cannot.

### Question 8

In `phases/09-reinforcement-learning/12-rl-for-games/code/main.py`, why does `grpo_step` estimate a baseline from a group of `G = 8` samples instead of training a critic, and what goes wrong when `G = 1`?

> [!success]- Show solution
> **Answer:** For a prompt, GRPO samples a group of answers, scores them with a verifier, and uses the group mean as the baseline and the group standard deviation for normalization. This gives a per-prompt relative advantage without training a value network, saving memory and handling sparse end-of-trajectory rewards. With `G = 1`, the group mean equals the single reward so every advantage is zero, and the standard deviation is zero, so the policy receives no gradient.
>
> **Why:** The group is the baseline source; GRPO's variance reduction and critic-free design depend on having multiple comparable samples per prompt.

## Build and experiment task

Goal: build a small algorithm comparison harness on the repo's GridWorld and prove the on-policy versus off-policy and baseline-versus-no-baseline effects with numbers.

1. Read `phases/09-reinforcement-learning/04-q-learning-sarsa/code/main.py`, `phases/09-reinforcement-learning/08-ppo/code/main.py`, and `phases/09-reinforcement-learning/12-rl-for-games/code/main.py`. Copy the GridWorld helpers and the algorithm loops you want to compare into a scratch script you control.
2. Run Q-learning and SARSA on the repo's 4×4 GridWorld for 3,000 episodes with identical seeds and print mean return over the final 500 episodes for each.
3. Modify `step` in your scratch copy to add a cliff row (for example, row 3 columns 1–2 give `-100` and reset to start). Retrain both algorithms and compare the greedy paths. Record which policy stays farther from the cliff.
4. Run the PPO trainer from `08-ppo` while recording `mean_KL` and `clip_frac` for `epochs = 4` and `epochs = 30`. Print both diagnostics and the final mean return for each setting.
5. Run the GRPO bandit from `12-rl-for-games` with `G = 8` and with `G = 2` for 400 updates. Compare greedy evaluation accuracy and the variance of the rewards over the final 50 updates.

**Verification criteria:** Q-learning and SARSA both reach near-optimal return on the plain grid, the cliff variant shows SARSA choosing a safer greedy path than Q-learning, PPO with `epochs = 30` shows visibly larger `mean_KL` or higher `clip_frac` than `epochs = 4`, and GRPO with `G = 8` reaches higher and more stable evaluation accuracy than `G = 2`.

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch|01 — Building and training LLMs from scratch]]
