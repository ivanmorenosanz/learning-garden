---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapter 19"
  - "Sutton & Barto (2018), Reinforcement Learning: An Introduction (2nd ed.), MIT Press"
  - "Mnih, Kavukcuoglu, Silver et al. (2013), Playing Atari with Deep Reinforcement Learning, arXiv:1312.5602"
  - "Schulman, Wolski, Dhariwal et al. (2017), Proximal Policy Optimization Algorithms, arXiv:1707.06347"
  - "Ouyang et al. (2022), Training language models to follow instructions with human feedback, arXiv:2203.02155"
  - "Rafailov, Sharma, Mitchell et al. (2023), Direct Preference Optimization, arXiv:2305.18290"
  - "DeepSeek-AI et al. (2025), DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning, arXiv:2501.12948"
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative models, RL, and theory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/04_Reinforcement_Learning_And_Deep_Learning_Theory|04 — Reinforcement learning and deep learning theory]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/07_Why_Deep_Learning_Works_Loss_Landscapes_And_AI_Ethics|07 — Why deep learning works, loss landscapes, and AI ethics]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - reinforcement-learning
  - dqn
  - policy-gradient
  - ppo
created: 2026-12-24
updated: 2026-12-24
---

# 06 — Deep reinforcement learning: DQN, policy gradients, and PPO

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative models, RL, and theory]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/05_Normalizing_Flows_And_Invertible_Architectures|05 — Normalizing flows and invertible architectures]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/07_Why_Deep_Learning_Works_Loss_Landscapes_And_AI_Ethics|07 — Why deep learning works, loss landscapes, and AI ethics]]

> [!abstract] Abstract
> Reinforcement learning couples a policy that selects actions to an environment that returns rewards and next states, formalized as a Markov decision process with discounted returns [1][2]. Value-based methods approximate state-action values and turn them into a greedy policy; Q-learning and SARSA provide tabular temporal-difference updates, and deep Q-networks (DQN) extend them to high-dimensional pixel states with experience replay and periodically frozen target networks [1][3]. Policy-based methods optimize a stochastic policy directly through the score-function estimator, with baselines and actor-critic value functions reducing gradient variance, while proximal policy optimization (PPO) constrains each update with a clipped surrogate objective [1][4]. This chapter derives the Bellman equations, REINFORCE, actor-critic advantages, and PPO, compares on-policy and off-policy learning, and examines offline distributional shift and LLM post-training connections [5][6][7].

**In one sentence:** Deep RL approximates either action values or a policy with a neural network and optimizes them through Bellman bootstrapping or policy-gradient estimates that trade bias, variance, sample efficiency, and stability.

**If you remember only one thing:** Every deep RL algorithm is a solution to one equation — either the Bellman optimality backup $Q(s,a)\leftarrow r+\gamma\max_{a'}Q(s',a')$ or the policy-gradient identity $\nabla_\theta J=\mathbb{E}[\nabla_\theta\log\pi_\theta(a\mid s)\,A(s,a)]$ — and every engineering trick exists to make that estimate stable with function approximation.

> [!info] New to deep reinforcement learning?
> Learning to ride a bicycle without a textbook: you try a wobble (action), the ground either tilts or levels (next state), and balance is noticed over seconds rather than instantly (delayed reward). You learn two things simultaneously — which states feel dangerous (a value function) and how to move your body to stay upright (a policy). Reinforcement learning is the mathematics of that loop, and deep RL swaps the mental model for a neural network so the same loop can learn from raw pixels or language tokens.

```mermaid
flowchart TD
    S["State s_t"] --> P["Policy: value-based Q(s,a) or stochastic pi(a|s)"]
    P --> A["Action a_t"]
    A --> E["Environment: reward r_{t+1}, next state s_{t+1}"]
    E --> B["Bootstrapping / TD target: r + gamma V(s')"]
    E --> G["Return / advantage estimate"]
    B --> V["Value learning: DQN with replay + target net"]
    G --> PG["Policy gradient: REINFORCE, actor-critic, PPO"]
    V --> P
    PG --> P
```

*Figure 1: The reinforcement-learning loop and the two main learning signals. Value-based methods bootstrap targets from successor values; policy-gradient methods weight log-action probabilities by observed or estimated advantages.*

## 1. Markov decision processes, returns, and policies

A **Markov decision process (MDP)** is the tuple $(S,A,P,R,\gamma)$: states, actions, transition probabilities $P(s'\mid s,a)$, rewards $R(r\mid s,a)$ or expected reward $r(s,a)$, and discount factor $\gamma\in(0,1]$ [1][2]. A trajectory is a sequence $s_1,a_1,r_2,s_2,a_2,r_3,\ldots$; the Markov property says the next state and reward depend on history only through the current state and action [1]. In a **partially observable MDP (POMDP)** the agent sees an observation $o_t\sim O(o_t\mid s_t)$ rather than $s_t$, so a policy may require memory or a stochastic action distribution to hedge ambiguity [1].

The **return** from time $t$ discounts future rewards geometrically:

$$G_t = \sum_{k=0}^{\infty}\gamma^{k}r_{t+k+1} \tag{1}$$

- $r_{t+k+1}$ — reward received $k+1$ steps after $t$;
- $\gamma$ — discount factor; $\gamma<1$ keeps the sum finite in continuing tasks and expresses preference for earlier rewards;
- the recursive form is $G_t = r_{t+1} + \gamma G_{t+1}$, which is the seed for every Bellman equation.

A policy $\pi(a\mid s)$ maps a state to a distribution over actions; a deterministic policy puts probability one on one action [1]. The **state value** and **action value** under a policy are:

$$v_\pi(s) = \mathbb{E}_\pi[G_t\mid s_t=s], \qquad q_\pi(s,a) = \mathbb{E}_\pi[G_t\mid s_t=s,a_t=a] \tag{2}$$

- $v_\pi(s)$ — expected return starting in $s$ and following $\pi$ thereafter;
- $q_\pi(s,a)$ — expected return starting in $s$, taking $a$ once, then following $\pi$;
- the optimal action value is $q^*(s,a)=\max_\pi q_\pi(s,a)$ and an optimal deterministic policy is greedy, $\pi^*(s)=\arg\max_a q^*(s,a)$ [1][2].

A POMDP abandons the guarantee that a deterministic, stationary, Markov policy is optimal; stochastic or history-dependent policies can be necessary when two states look identical but require opposite actions [1]. RL faces four structural difficulties: sparse rewards, temporal credit assignment, stochastic environments, and the exploration-exploitation trade-off [1].

> [!note] Formal definition — MDP and optimal value
> An **MDP** $(S,A,P,R,\gamma)$ generates trajectories via $s_{t+1}\sim P(\cdot\mid s_t,a_t)$ and $r_{t+1}\sim R(\cdot\mid s_t,a_t)$. The optimal action-value function $q^*(s,a)$ is the unique fixed point of the Bellman optimality operator $\mathcal{T}^*Q(s,a)=r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)\max_{a'}Q(s',a')$ for $\gamma<1$, and $\mathcal{T}^*$ is a $\gamma$-contraction in the sup norm [2].

## 2. Bellman equations, dynamic programming, and tabular TD

The Bellman expectation equations express consistency between state and action values under a fixed policy [1]:

$$v_\pi(s) = \sum_a \pi(a\mid s)\,q_\pi(s,a), \qquad q_\pi(s,a) = r(s,a) + \gamma\sum_{s'}P(s'\mid s,a)\,v_\pi(s') \tag{3}$$

- $r(s,a)$ — expected immediate reward; the book assumes deterministic rewards for brevity;
- the summed successor value weights $v_\pi(s')$ by transition probabilities;
- substituting one equation into the other gives the one-step backup used in policy evaluation.

Replacing the policy-weighted sum with a maximum yields the Bellman optimality equations [1][2]:

$$v_*(s) = \max_a\left[r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)v_*(s')\right], \qquad q_*(s,a) = r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)\max_{a'}q_*(s',a') \tag{4}$$

- $v_*(s)$ — optimal expected return from state $s$;
- the max appears inside the expectation over successor states in the action-value form;
- because the optimality operator is a contraction, iterating it from any bounded initial value converges to the unique fixed point [2].

With known transitions, **dynamic programming** alternates policy evaluation (sweeping Equation 3) and greedy policy improvement $\pi(s)\leftarrow\arg\max_a[r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)v(s')]$ [1]. Policy iteration fully evaluates the policy between improvements; value iteration uses a single sweep before improving; asynchronous methods update states in arbitrary order [1]. Without a model, **Monte Carlo** methods sample episodes and average observed returns, while **temporal-difference (TD)** methods update estimates online from one transition [1].

| Method | Target used for update | On-policy or off-policy | Needs environment model | Bias / variance profile |
| --- | --- | --- | --- | --- |
| Dynamic programming | Exact expectation over all $s'$ | Policy evaluation or optimality | Yes | Zero sampling variance; exact fixed point |
| Monte Carlo | Full observed return $G_t$ | On-policy (off-policy with importance sampling) | No | Unbiased, high variance, episodic |
| SARSA | $r+\gamma Q(s',a')$ with actual next action | On-policy | Only one-step transition | Moderate bias, lower variance |
| Q-learning | $r+\gamma\max_{a'}Q(s',a')$ | Off-policy | Only one-step transition | Maximization bias possible, lower variance |
| DQN | $r+\gamma\max_{a'}Q(s',a';\phi^-)$ | Off-policy | Replay buffer transitions | Function-approximation bias, stabilized by replay and target nets |

*Table 1: Value-based RL methods compared by target, policy-data relationship, model requirement, and statistical trade-off.*

### 2.1 Worked numerical update: SARSA versus Q-learning

Suppose from state $s$ with action $a$ the agent observes reward $r=0.5$, next state $s'$, and then actually chooses action $a'$ with $Q(s',a')=0.6$, while the maximum at $s'$ is $\max_{a'}Q(s',a')=1.0$. With $Q(s,a)=0.4$, $\alpha=0.1$, and $\gamma=0.9$:

- **SARSA target:** $r+\gamma Q(s',a')=0.5+0.9(0.6)=1.04$; TD error $1.04-0.4=0.64$; $Q(s,a)\leftarrow 0.4+0.1(0.64)=0.464$.
- **Q-learning target:** $r+\gamma\max_{a'}Q(s',a')=0.5+0.9(1.0)=1.40$; TD error $1.40-0.4=1.00$; $Q(s,a)\leftarrow 0.4+0.1(1.00)=0.50$.

SARSA evaluates the behavior policy that actually takes $a'$, including its exploratory mistakes; Q-learning evaluates the greedy optimal policy regardless of which action the behavior policy explores with [1][2]. In a cliff-walking grid, SARSA learns a longer but safer path because stepping near the cliff during exploration is penalized in its target, whereas Q-learning learns the shortest path assuming greedy actions [2].

> [!question]- Think first: Why is Q-learning guaranteed to converge in the tabular case with sufficient exploration, but the same update with a neural network is not?
> **Solution:** In tabular form each state-action pair has an independent entry updated by a contraction plus unbiased noise, so standard stochastic approximation theory applies. With function approximation, one gradient step changes the parameters and hence changes the targets and values of many other state-action pairs at once; the composed operator (Bellman backup followed by projection onto the function family) may no longer be a contraction, and the "deadly triad" of bootstrapping, off-policy data, and nonlinear function approximation can diverge [1][2].

## 3. Fitted Q-learning, DQN, and the deadly triad

**Fitted Q-learning** replaces the table with a parameterized function $q(s,a,\phi)$ and minimizes a one-step squared consistency loss [1]:

$$L(\phi) = \left(r(s_t,a_t) + \gamma\max_{a'} q(s_{t+1},a',\phi) - q(s_t,a_t,\phi)\right)^2 \tag{5}$$

- first term — bootstrapped target computed with the *same* parameters $\phi$;
- second term — current prediction;
- the loss is a regression toward a moving target, and unlike tabular Q-learning convergence is not guaranteed because updates change both prediction and target [1].

**Deep Q-Networks (DQN)** [1][3] make fitted Q-learning work from high-dimensional Atari pixels with three crucial modifications. First, the network takes only the state (a stack of the last four grayscale $84\times84$ frames to infer velocity) and outputs one value per action, rather than taking state-action pairs separately. Second, **experience replay** stores transitions $(s_t,a_t,r_{t+1},s_{t+1})$ in a large circular buffer and samples random minibatches, reusing data many times and breaking the temporal correlation between consecutive frames. Third, a **target network** with periodically frozen parameters $\phi^-$ supplies the bootstrap target [1][3]:

$$\phi \leftarrow \phi + \alpha\left(r(s_t,a_t) + \gamma\max_a q(s_{t+1},a;\phi^-) - q(s_t,a_t;\phi)\right)\frac{\partial q(s_t,a_t;\phi)}{\partial \phi} \tag{6}$$

- $\phi$ — online network parameters updated every step;
- $\phi^-$ — target network parameters copied from $\phi$ every few thousand steps, held fixed in between;
- the frozen target reduces the moving-target oscillation that destabilizes fitted Q-learning [1][3];
- an $\epsilon$-greedy behavior policy selects random actions with probability $\epsilon$ annealed over training to ensure exploration [1][3].

DQN also clips rewards to $\{-1,0,+1\}$, which lets one learning rate and one architecture handle games with wildly different score scales [1]. On 49 Atari games, a single architecture trained separately per game matched a professional game tester on many games after roughly 38 days of simulated experience, while sparse-reward multi-screen games such as Montezuma's Revenge remained hard [1].

**Maximization bias and Double DQN.** The $\max_a$ in the target uses the same noisy value estimates that it is updating, so noise makes the maximum systematically overestimate action values; two actions with equal true average reward but different variance will be biased toward the high-variance one [1]. **Double Q-learning** decouples action selection from action evaluation using two estimators $q_1,q_2$: $q_1$'s target uses $q_1$ to choose $a^*=\arg\max_a q_1(s',a)$ and $q_2$ to evaluate it, and vice versa [1]. In deep form, Double DQN selects with the online network $\phi$ and evaluates with the target network $\phi^-$:

$$y = r(s_t,a_t) + \gamma\,q\Big(s_{t+1},\,\arg\max_a q(s_{t+1},a;\phi);\,\phi^-\Big) \tag{7}$$

- selection network $\phi$ — picks the greedy next action;
- evaluation network $\phi^-$ — provides its value;
- this decoupling reduces the upward bias of Equation 6 at negligible extra cost [1].

> [!warning] Technical rigor note
> The book's DQN description uses the 2013 arXiv version [3] and does not name the "deadly triad" or Double DQN in the main text body beyond a subsection; the 2015 Nature DQN paper added the target network and the details of training. Also, replay buffers assume the behavior policy is close enough to the target policy: off-policy Q-learning with replay can diverge on some environments even with target networks, and its stability with neural networks is an empirical success more than a theorem.

## 4. Policy-gradient methods and REINFORCE

Value methods first estimate action values and then act greedily. **Policy-gradient** methods parameterize a stochastic policy $\pi_\theta(a\mid s)$ directly and optimize expected return by gradient ascent on $\theta$ [1]. A stochastic policy is useful for three reasons: it explores by construction, it makes the objective differentiable with respect to discrete action probabilities, and it remains necessary when the state is partially observed [1]. The trajectory probability factorizes as:

$$p(\tau\mid\theta) = p(s_1)\prod_{t=1}^{T}\pi_\theta(a_t\mid s_t)\,P(s_{t+1}\mid s_t,a_t) \tag{8}$$

- $\tau=(s_1,a_1,s_2,a_2,\ldots,s_T,a_T,s_{T+1})$ — trajectory;
- only the policy terms depend on $\theta$;
- the environment transition factors cancel when differentiating through the log-likelihood ratio identity.

Using the identity $\nabla_\theta \log f = (\nabla_\theta f)/f$, the policy gradient is [1]:

$$\nabla_\theta J(\theta) = \mathbb{E}_{\tau\sim\pi_\theta}\left[\sum_{t=1}^{T}\nabla_\theta\log\pi_\theta(a_t\mid s_t)\,r(\tau)\right] \approx \frac{1}{I}\sum_{i=1}^{I}\sum_{t=1}^{T}\nabla_\theta\log\pi_\theta(a_t^i\mid s_t^i)\,r(\tau^i) \tag{9}$$

- $J(\theta)=\mathbb{E}_{\tau}[r(\tau)]$ — expected total reward;
- $\nabla_\theta\log\pi_\theta(a_t\mid s_t)$ — score function, direction that increases the probability of the taken action;
- $r(\tau)$ — total (optionally discounted) reward of the trajectory, acting as the weight;
- the Monte Carlo estimator is unbiased but high variance because the whole trajectory reward multiplies every step's score.

Causality improves the estimator: rewards collected before time $t$ cannot be caused by action $a_t$, so their contribution has zero expectation under the policy; replacing the total return with the reward-to-go $G_t$ from time $t$ yields a lower-variance unbiased estimator [1][2]:

$$\nabla_\theta J(\theta) \approx \frac{1}{I}\sum_{i=1}^{I}\sum_{t=1}^{T}\nabla_\theta\log\pi_\theta(a_t^i\mid s_t^i)\left(G_t^i - b(s_t^i)\right) \tag{10}$$

- $G_t$ — discounted return from step $t$ onward, computed per episode;
- $b(s_t)$ — baseline that depends only on the state (or is constant), so it does not bias the gradient because $\mathbb{E}_{a\sim\pi_\theta}[\nabla_\theta\log\pi_\theta(a\mid s)]=0$;
- subtracting a baseline reduces variance when the baseline tracks reward variation unrelated to the action; the optimal scalar baseline is a variance-weighted average of returns and is often approximated by the batch mean [1].

**REINFORCE** [1][2] is the Monte Carlo policy-gradient algorithm that generates complete episodes with the current policy, computes discounted reward-to-go for every step, optionally subtracts a baseline, and updates $\theta\leftarrow\theta+\alpha\sum_t\nabla_\theta\log\pi_\theta(a_t\mid s_t)(G_t-b)$. **State-dependent baselines** use $b(s_t)\approx v(s_t)$ learned by a second network; the difference $G_t-v(s_t)$ is the **advantage** $A(s_t,a_t)$, which measures whether the action did better than expected from that state [1].

> [!question]- Think first: Adding a baseline $b(s_t)$ leaves the expected gradient unchanged. Prove the zero-mean identity that makes this true and explain why a state-dependent baseline reduces variance more than a constant baseline.
> **Solution:** For any state $s$, $\sum_a \pi_\theta(a\mid s)\nabla_\theta\log\pi_\theta(a\mid s)=\sum_a \nabla_\theta\pi_\theta(a\mid s)=\nabla_\theta\sum_a\pi_\theta(a\mid s)=\nabla_\theta 1=0$. A state baseline subtracts variance from states that happen to have high value regardless of action, such as a state adjacent to a reward, while preserving the action-dependent signal; a constant baseline cannot remove that state-to-state variation.

## 5. Actor-critic methods and advantage estimation

Monte Carlo REINFORCE must wait for an episode to finish before updating. **Actor-critic** methods replace the return-to-go with a bootstrapped one-step estimate using a learned value function $v_\phi(s)$ [1]:

$$\hat A_t = r_{t+1} + \gamma v_\phi(s_{t+1}) - v_\phi(s_t), \qquad \theta \leftarrow \theta + \alpha\,\hat A_t\,\nabla_\theta\log\pi_\theta(a_t\mid s_t) \tag{11}$$

- actor $\pi_\theta$ — policy network producing action probabilities;
- critic $v_\phi$ — value network trained by least squares toward the bootstrapped target $r_{t+1}+\gamma v_\phi(s_{t+1})$;
- $\hat A_t$ — temporal-difference advantage, unbiased up to the critic's approximation error and available after every step;
- the critic loss is $L(\phi)=\sum_t(r_{t+1}+\gamma v_\phi(s_{t+1})-v_\phi(s_t))^2$, with the target treated as a constant for the update [1].

In practice, actor and critic often share a trunk with separate policy and value heads, and updates are applied to batches of collected experience rather than per step [1]. **Generalized Advantage Estimation (GAE)** interpolates between one-step TD (low variance, higher bias) and Monte Carlo returns (unbiased, high variance) using a trace parameter $\lambda\in[0,1]$:

$$\hat A_t^{\mathrm{GAE}(\gamma,\lambda)} = \sum_{l=0}^{\infty}(\gamma\lambda)^l\,\delta_{t+l}, \qquad \delta_t = r_{t+1} + \gamma v_\phi(s_{t+1}) - v_\phi(s_t) \tag{12}$$

- $\delta_t$ — one-step TD residual;
- $\lambda=0$ reduces to one-step advantage in Equation 11;
- $\lambda=1$ reduces to the Monte Carlo advantage $G_t-v_\phi(s_t)$;
- intermediate values such as $\lambda=0.95$ are standard in PPO implementations, though not discussed in the UDL chapter.

## 6. Proximal Policy Optimization (PPO)

A single policy-gradient step can move $\theta$ too far, making the new policy collect trajectories that are far worse and destabilizing subsequent updates. Trust-region methods bound how much the policy may change per update; **PPO** approximates that constraint with a clipped surrogate objective that is simple to optimize with first-order SGD [4]. Let $\pi_{\theta_{\mathrm{old}}}$ be the behavior policy that collected the batch, and define the probability ratio:

$$\rho_t(\theta) = \frac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{\mathrm{old}}}(a_t\mid s_t)} \tag{13}$$

- numerator — probability of action $a_t$ under the current policy;
- denominator — probability under the policy that generated the data; at $\theta=\theta_{\mathrm{old}}$ the ratio is exactly one;
- the unconstrained policy-gradient surrogate is $\mathbb{E}_t[\rho_t(\theta)\hat A_t]$; when $\hat A_t>0$, the objective pushes $\rho_t$ above one to make the action more likely, and when $\hat A_t<0$ it pushes $\rho_t$ below one.

The PPO clipped objective caps how much each update can move the ratio [4]:

$$L^{\mathrm{CLIP}}(\theta) = \mathbb{E}_t\left[\min\Big(\rho_t(\theta)\hat A_t,\;\operatorname{clip}\big(\rho_t(\theta),1-\epsilon,1+\epsilon\big)\hat A_t\Big)\right] \tag{14}$$

- $\epsilon$ — clipping range, commonly 0.1 or 0.2;
- the minimum takes the conservative branch: if an advantage is positive, the objective stops growing once $\rho_t>1+\epsilon$; if negative, it stops changing once $\rho_t<1-\epsilon$;
- the gradient with respect to $\theta$ is zero in the clipped region, so the new policy is discouraged from straying outside the trust region in the direction that would over-exploit the batch [4];
- in practice PPO runs several epochs of minibatch SGD on the same rollout batch using this clipped objective, then discards the batch and collects fresh trajectories.

PPO's full objective combines the clipped policy term with a value-function loss and an entropy bonus, $L^{\mathrm{PPO}}(\theta)=\mathbb{E}_t[L^{\mathrm{CLIP}}_t(\theta) - c_1 L^{\mathrm{VF}}_t(\theta) + c_2 \mathcal{H}[\pi_\theta(\cdot\mid s_t)]]$, where $c_1,c_2$ weight the critic error and exploration bonus [4]. In language-model post-training, the "environment" is the token-by-token generation process, the reward comes from a learned reward model or a verifiable checker, and PPO (or GRPO variants) optimizes the token log-probability ratio with a KL penalty to a reference policy to keep the model from drifting toward reward-hacking text [5][6]. Direct preference optimization (DPO) later removed the explicit reward model and RL loop by optimizing a closed-form preference objective on pairs of responses [7].

| Algorithm | What is learned | Data used | Update signal | Main failure mode |
| --- | --- | --- | --- | --- |
| Q-learning / SARSA | Tabular $Q(s,a)$ | Single transitions | TD error with max (Q) or actual next action (SARSA) | Maximization bias; slow in large spaces |
| DQN [3] | Neural $Q(s,a;\phi)$ | Replay buffer | One-step TD target with frozen $\phi^-$ | Off-policy instability; replay correlation if unshuffled |
| REINFORCE [1] | Stochastic $\pi_\theta(a\mid s)$ | Complete episodes | Return-to-go times score function | Very high variance; episodic only |
| Actor-critic [1] | Actor $\pi_\theta$ + critic $v_\phi$ | Transitions or short rollouts | TD advantage times score function | Critic bias; tuning between actor and critic |
| PPO [4] | Stochastic actor + critic | Rollout batch, multiple epochs | Clipped ratio times GAE advantage | Clip range and KL tuning; sample hungry |
| DPO [7] | Policy directly from preference pairs | Offline preference dataset | Log-ratio loss against reference policy | Reward over-optimization and preference noise |

*Table 2: Deep RL algorithms compared by learned object, data regime, update signal, and characteristic failure mode.*

> [!question]- Think first: In PPO, why does the clipped objective ignore an advantage once the ratio leaves $[1-\epsilon,1+\epsilon]$, and what happens if you remove the clip and run many SGD epochs on the same batch?
> **Solution:** Once $\rho_t$ is far from one, the sample action's advantage estimate was computed under the old policy and is no longer trustworthy; clipping flattens the surrogate in that direction so the gradient becomes zero and the update cannot over-exploit stale data. Without clipping, many epochs would drive the ratio to extreme values and the policy could collapse to one action, losing exploration and destabilizing training.

## 7. Offline reinforcement learning and distributional shift

**Offline RL** (batch RL) learns a policy from a fixed logged dataset of trajectories $s_1,a_1,r_2,s_2,\ldots$ without interacting with the environment, which is necessary for autonomous driving, finance, healthcare, and other settings where exploration is dangerous or expensive [1]. It differs from **imitation learning**, which has no rewards and aims to replicate a demonstrated behavior rather than improve on it [1]. The central difficulty is **distributional shift**: the learned policy may propose actions not present in the logged data, and the value function's estimate for those actions is unconstrained extrapolation. Bootstrapping with Q-learning amplifies such errors over the horizon, the "deadly triad" in its most direct form [1][2].

A direct approach treats offline RL as supervised sequence modeling. The **decision transformer** replaces the reward at each step with the **returns-to-go** $R_{t:T}=\sum_{t'=t}^{T}r_{t'}$, embeds states, actions, and returns-to-go into a transformer decoder with causal attention, and predicts the next action conditioned on the desired future return [1]. At training time the returns-to-go are observed; at inference the desired total return is provided at the first step and decremented by received rewards, steering generation toward high-return trajectories without value bootstrapping [1]. This formulation trades the instabilities of TD learning for the standard supervised objective of sequence modeling, though it inherits limitations when desired returns lie outside the training distribution.

A second family adds conservative penalties or behavior constraints to Q-learning so that out-of-distribution actions are not overvalued, and a third uses a pessimistic uncertainty penalty on values. For LLMs, offline preference data is the norm: RLHF fits a reward model to comparisons and then runs PPO online against the reward model, while DPO folds the reward model into a classification loss over chosen and rejected answers [5][7].

> [!warning] Technical rigor note
> PPO is not in UDL Chapter 19 in the form presented here; the book derives REINFORCE and actor-critic and mentions that modern policy updates are batched. PPO's clipped objective and GAE are added from verified papers and standard implementations [4]. Similarly, the UDL chapter writes actor-critic updates using a single-step TD target and does not discuss entropy bonuses, advantage normalization, gradient clipping, or KL penalties, all of which are needed in practice, especially when training LLMs where a reference KL term prevents reward hacking.

## 8. Runnable Python: tabular Q-learning, REINFORCE, and PPO clip

The following standalone NumPy script solves a deterministic two-state corridor MDP with tabular Q-learning, trains a softmax policy on a one-step bandit-like MDP with REINFORCE, and prints the PPO clipped objective and its gradient for a single action.

```python
import numpy as np
rng = np.random.default_rng(0)

# ---------- 1) Tabular Q-learning on a 3-state corridor: 0 -> 1 -> 2 (goal, +1) ----------
n_states, n_actions = 3, 2       # action 0 = left, 1 = right
gamma, alpha = 0.9, 0.2
Q = np.zeros((n_states, n_actions))
for episode in range(200):
    s = 0
    for t in range(20):
        a = rng.integers(n_actions) if rng.random() < 0.2 else int(np.argmax(Q[s]))
        if s == 2:
            break
        s_next = min(2, max(0, s + (1 if a == 1 else -1)))
        r = 1.0 if s_next == 2 else 0.0
        target = r + gamma * np.max(Q[s_next]) * (0.0 if s_next == 2 else 1.0)
        Q[s, a] += alpha * (target - Q[s, a])
        s = s_next
print("Q-values after training:\n", np.round(Q, 3))
print("greedy policy:", np.argmax(Q, axis=1).tolist())

# ---------- 2) REINFORCE on a 1-state, 3-action bandit MDP ----------
probs = np.array([0.2, 0.3, 0.5])
true_rewards = np.array([0.0, 1.0, 0.5])
theta = np.log(probs)                       # logits
for step in range(2000):
    pi = np.exp(theta - theta.max()); pi /= pi.sum()
    a = rng.choice(3, p=pi)
    G = true_rewards[a] + rng.normal(0, 0.3)   # noisy episode return
    baseline = true_rewards.mean()
    grad = np.eye(3)[a] - pi                   # grad log pi(a)
    theta += 0.05 * grad * (G - baseline)
pi = np.exp(theta - theta.max()); pi /= pi.sum()
print("REINFORCE policy:", np.round(pi, 3))

# ---------- 3) PPO clipped surrogate and gradient for one sample ----------
def ppo_clip_grad(prob_old, prob_new, adv, eps=0.2):
    ratio = prob_new / prob_old
    unclipped = ratio * adv
    clipped = np.clip(ratio, 1 - eps, 1 + eps) * adv
    active = min(unclipped, clipped)                    # gradient-active branch
    # if clipped branch is smaller, gradient is zero
    grad = (adv / prob_old) if unclipped <= clipped else 0.0
    return ratio, unclipped, clipped, active, grad

for adv in (+1.0, -1.0):
    r, u, c, act, g = ppo_clip_grad(1.0, 1.35, adv)
    print(f"adv={adv:+.1f} ratio={r:.2f} unclipped={u:+.3f} clipped={c:+.3f} active={act:+.3f} grad={g:+.3f}")
```

The Q-values converge to the corridor's optimal ordering ($Q(1,\text{right})>Q(0,\text{right})$); the REINFORCE policy shifts probability toward the best action while the baseline keeps the gradient centered; and the PPO printout shows that for a positive advantage the ratio 1.35 is clipped to 1.20 with zero gradient beyond the clip, while for a negative advantage clipping does not trigger.

**Bad:**

```python
# Fitted Q-learning without target network or replay: chasing a moving target on correlated frames
for s, a, r, s_next in consecutive_frames:
    target = r + gamma * q_net(s_next).max()      # target uses same phi being updated
    loss = (q_net(s)[a] - target) ** 2
    loss.backward(); opt.step()
```

**Good:**

```python
# DQN step: frozen target network, shuffled replay minibatch, Double-DQN action selection
states, actions, rewards, next_states, dones = replay.sample(batch_size)

q_sa = online(states).gather(1, actions.unsqueeze(1)).squeeze(1)
with torch.no_grad():
    next_actions = online(next_states).argmax(dim=1, keepdim=True)       # select with online phi
    next_q = target(next_states).gather(1, next_actions).squeeze(1)      # evaluate with phi^-
    td_target = rewards + gamma * next_q * (1.0 - dones)
loss = nn.functional.smooth_l1_loss(q_sa, td_target)
opt.zero_grad(); loss.backward()
nn.utils.clip_grad_norm_(online.parameters(), 10.0)
opt.step()
```

**Good:** the target network and replay break the moving-target feedback loop, Double-DQN selection removes maximization bias, and gradient norm clipping prevents occasional large TD errors from destroying the network.

```mermaid
flowchart LR
    BEH["Old policy pi_old collects rollout batch"] --> ADV["Compute GAE advantages with critic"]
    ADV --> RATIO["New policy pi_theta: compute ratio rho = pi/pi_old"]
    RATIO --> CLIP["Clip rho to [1-eps, 1+eps]"]
    CLIP --> MIN["Take min with unclipped surrogate"]
    MIN --> SGD["Epochs of minibatch SGD on same batch"]
    SGD --> BEH2["Discard batch, collect fresh rollout"]
```

*Figure 2: The PPO data flow. Each rollout batch is reused for several epochs of clipped policy optimization, then discarded so the ratio always measures change relative to a fresh behavior policy.*

## Key takeaways

- An MDP defines states, actions, transitions, rewards, and a discount; optimal policies satisfy the Bellman optimality equations whose operator is a $\gamma$-contraction [1][2].
- Tabular Q-learning uses the greedy max in its target and is off-policy, while SARSA uses the actually taken next action and is on-policy [1][2].
- Fitted Q-learning with neural networks is not guaranteed to converge because updating parameters changes both predictions and bootstrap targets [1].
- DQN stabilizes fitted Q-learning with experience replay, periodically frozen target networks, reward clipping, and frame stacking; Double DQN removes maximization bias by decoupling action selection from evaluation [1][3].
- REINFORCE derives from the score-function identity; subtracting a state-dependent baseline or using a learned critic reduces variance without adding bias [1][2].
- Actor-critic methods replace Monte Carlo returns with TD advantages; GAE interpolates between TD and Monte Carlo advantage estimates with $\lambda$ [1][4].
- PPO clips the probability ratio around one so updates cannot over-exploit a rollout batch, and it combines the clipped policy loss with a value loss and entropy bonus [4].
- Offline RL is limited by distributional shift; decision transformers reframe it as return-conditioned sequence modeling, and PPO plus KL penalties is the backbone of LLM post-training [1][5][6][7].

## Chapter exam

Pass bar: reproduce the derivations, the worked numeric updates, and the PPO gradient printout with notes and AI closed, then complete the [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]] Day 15 solo pass check.

### Question 1

A two-state MDP has states $A,B$ and one action. Under the policy, $A\to B$ with probability one and reward $1$; $B\to B$ with probability $0.5$ and reward $2$, and $B\to A$ with probability $0.5$ and reward $0$. With $\gamma=0.5$, write and solve the Bellman expectation equations for $v(A)$ and $v(B)$.

> [!success]- Show solution
> **Answer:** The equations are $v(A)=1+0.5\,v(B)$ and $v(B)=2+0.5(0.5\,v(B)+0.5\,v(A))$. Substituting $v(A)$ gives $v(B)=2+0.25v(B)+0.25(1+0.5v(B))=2.25+0.375v(B)$, so $v(B)=2.25/0.625=3.6$ and $v(A)=1+1.8=2.8$.
>
> **Why:** Each state's value is immediate reward plus discounted expected successor value; solving the linear system or iterating the contraction gives the unique fixed point.

### Question 2

For a trajectory $(s_0,a_0,r_1=1),(s_1,a_1,r_2=2),(s_2,a_2,r_3=4)$ with $\gamma=1$, compute the return-to-go $G_t$ for each step, and explain why using $G_0=7$ as the weight for every step increases variance relative to using $G_t$.

> [!success]- Show solution
> **Answer:** $G_0=1+2+4=7$, $G_1=2+4=6$, $G_2=4$. Using $G_0=7$ for all steps adds a constant $1+2$ to the weights of actions $a_1$ and $a_2$; because $\mathbb{E}[\nabla\log\pi(a_t\mid s_t)]=0$ for each action, those extra terms have zero mean but nonzero variance. Reward-to-go subtracts exactly those irrelevant earlier rewards, preserving the mean and lowering variance.
>
> **Why:** Causality allows dropping rewards earned before the action without changing the expected gradient.

### Question 3

Show that subtracting a baseline $b(s_t)$ from the return-to-go does not bias the policy gradient, and give one baseline that is better than the batch mean and explain why.

> [!success]- Show solution
> **Answer:** For a fixed state $s_t$, $\mathbb{E}_{a_t\sim\pi_\theta}[\nabla_\theta\log\pi_\theta(a_t\mid s_t)\,b(s_t)] = b(s_t)\sum_{a}\nabla_\theta\pi_\theta(a\mid s_t)=b(s_t)\nabla_\theta 1=0$, so the added term has zero expectation. A state-dependent learned baseline $v_\phi(s_t)$ is better than the batch mean because it removes state-to-state reward variation that is independent of the chosen action, while the batch mean only removes the global average.
>
> **Why:** The score function has zero expectation under the policy for any state-dependent multiplier, so any such baseline preserves unbiasedness while targeting variance from different sources.

### Question 4

Explain why the DQN target $r+\gamma\max_{a'}q(s',a';\phi)$ is biased upward and write the Double DQN target that reduces this bias. Does Double DQN also remove the need for a target network?

> [!success]- Show solution
> **Answer:** The max over noisy estimates selects whichever action's estimation error is positive, so $\mathbb{E}[\max_{a'}\hat q(s',a')]\ge \max_{a'}\mathbb{E}[\hat q(s',a')]$, creating systematic overestimation. Double DQN selects $a^*=\arg\max_a q(s',a;\phi)$ with the online network and evaluates $r+\gamma q(s',a^*;\phi^-)$ with the target network. It does not remove the need for a target network; it keeps the frozen target to stabilize bootstrapping and only decouples selection from evaluation.
>
> **Why:** Decoupling selection and evaluation avoids using the same noise for both steps, but off-policy bootstrapping with function approximation still needs a slowly changing target.

### Question 5

A PPO implementation computes advantages of magnitude 100 while the clip parameter is 0.2, and the policy ratio after one epoch reaches 50. Diagnose what is wrong and propose two fixes consistent with PPO's derivation.

> [!success]- Show solution
> **Answer:** The policy is changing far too much per update, or the per-token log-probability ratio is being exponentiated over many tokens so that even small per-token changes compound to 50, and large advantages multiply the surrogate gradient. Fixes include normalizing advantages per batch, separating clipping for token-level ratios with smaller learning rate or more gradient steps with early stopping when approximate KL exceeds a target, and enforcing a KL penalty to the reference policy as done in RLHF.
>
> **Why:** PPO's clip only works when the ratio is evaluated for the same action distribution and when updates stay near the trust region; unbounded advantages or unnormalized multi-token ratios defeat the conservative objective.

### Question 6

Derive the PPO clipped objective's gradient with respect to $\theta$ for a single sample with probability ratio $\rho$. Under what conditions on $\rho$ and advantage $\hat A$ is the gradient exactly zero?

> [!success]- Show solution
> **Answer:** The unclipped term is $\rho\hat A$ with gradient $\hat A\,\partial\rho/\partial\theta = \hat A\,\rho\,\nabla_\theta\log\pi_\theta(a\mid s)$. The clipped term is $\operatorname{clip}(\rho,1-\epsilon,1+\epsilon)\hat A$, whose gradient has the same form inside the interval and zero outside. Taking the minimum: if $\hat A>0$, the min is the clipped term once $\rho>1+\epsilon$ (gradient zero); if $\hat A<0$, the min is the clipped term once $\rho<1-\epsilon$ (gradient zero).
>
> **Why:** The min chooses the more conservative (lower) value; when the trial policy moves too far in the direction the advantage rewards, the clipped branch caps the objective and stops the gradient.

### Question 7

An offline RL team trains Q-learning on a logged dataset of highway driving and observes that the learned policy executes lane changes into oncoming traffic during evaluation, even though every logged transition is safe. Identify the cause and name two remedy families.

> [!success]- Show solution
> **Answer:** This is distributional shift: the policy proposes out-of-distribution actions whose Q-values were never constrained by data, so bootstrapping overestimates their value and the greedy policy selects them. Remedies include behavior-constrained or conservative Q-learning that penalizes out-of-distribution actions, and sequence-modeling approaches such as decision transformers conditioned on return-to-go, plus imitating or regularizing toward the logging policy.
>
> **Why:** Offline RL must handle error accumulation for actions absent from the dataset; standard off-policy Q-learning assumes exploration coverage that a fixed dataset cannot provide.

### Question 8

You want to post-train a language model to solve a math task with verifiable final answers. Explain how the MDP mapping works for token generation and why a KL penalty or PPO clipping is needed even when the reward is deterministic.

> [!success]- Show solution
> **Answer:** The state is the prompt plus tokens generated so far, the action is the next token (a vocabulary-sized action space), the transition deterministically appends the token, the episode ends at the end-of-sequence token, and the reward is the verifier's score at the end. The policy is the conditional token distribution. Even with deterministic rewards, PPO updates can push token probabilities far from the pretrained model, causing gibberish, repetition, or reward hacking; PPO clipping bounds per-rollout policy change and a KL penalty to the reference model keeps generations fluent and preserves pretraining knowledge.
>
> **Why:** In LLM RL, the reward model or verifier scores only the final sequence while credit is assigned across many tokens; controlling policy drift is essential because the pretrained distribution provides the model's linguistic prior.

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning*, Chapter 19 "Reinforcement learning". MIT Press. ISBN 978-0-262-04864-4. Primary book chapter deriving MDPs, Bellman equations, Q-learning, DQN, REINFORCE, actor-critic, and offline RL.

[2] Sutton, R. S., & Barto, A. G. (2018). *Reinforcement Learning: An Introduction* (2nd ed.). MIT Press. — Standard reference for MDPs, dynamic programming, TD learning, SARSA, Q-learning, and policy gradients.

[3] Mnih, V., Kavukcuoglu, K., Silver, D., et al. (2013). *Playing Atari with Deep Reinforcement Learning.* arXiv:1312.5602. https://arxiv.org/abs/1312.5602 — Introduces deep Q-networks with experience replay and target networks for Atari from pixels.

[4] Schulman, J., Wolski, F., Dhariwal, P., Radford, A., & Klimov, O. (2017). *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. https://arxiv.org/abs/1707.06347 — Introduces the PPO clipped surrogate objective and trust-region-style updates.

[5] Ouyang, L., Wu, J., Jiang, X., et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — Describes RLHF with reward modeling and PPO for instruction-following language models.

[6] DeepSeek-AI, Guo, D., Yang, D., et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — Demonstrates large-scale verifiable-reward RL for reasoning in language models.

[7] Rafailov, R., Sharma, A., Mitchell, E., et al. (2023). *Direct Preference Optimization: Your Language Model is Secretly a Reward Model.* arXiv:2305.18290. https://arxiv.org/abs/2305.18290 — Derives a closed-form offline preference objective that replaces explicit reward modeling and PPO.

**Next chapter:** Continue to [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/07_Why_Deep_Learning_Works_Loss_Landscapes_And_AI_Ethics|07 — Why deep learning works, loss landscapes, and AI ethics]] to examine why these overparameterized networks train and generalize, and how their objectives can diverge from human values.
