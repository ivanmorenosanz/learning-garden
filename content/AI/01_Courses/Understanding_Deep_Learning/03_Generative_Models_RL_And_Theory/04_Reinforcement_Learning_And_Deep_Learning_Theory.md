---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapters 19–21"
  - "Sutton & Barto (2018), Reinforcement Learning: An Introduction (2nd ed.)"
  - "Mnih, Kavukcuoglu, Silver et al. (2013), Playing Atari with Deep Reinforcement Learning, arXiv:1312.5602"
  - "Schulman, Wolski, Dhariwal et al. (2017), Proximal Policy Optimization Algorithms, arXiv:1707.06347"
  - "Frankle & Carbin (2018), The Lottery Ticket Hypothesis, arXiv:1803.03635"
  - "Jacot, Gabriel & Hongler (2018), Neural Tangent Kernel, arXiv:1806.07572"
  - "Nakkiran, Kaplun, Bansal et al. (2019), Deep Double Descent, arXiv:1912.02292"
  - "Ouyang et al. (2022), Training language models to follow instructions with human feedback, arXiv:2203.02155"
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative Models, RL, and Theory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep Learning Theory, Double Descent, and Generalization]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance|AI Alignment, Safety, and Governance]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|03 — Diffusion models and score matching]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - reinforcement-learning
  - deep-learning-theory
  - ai-ethics
created: 2026-12-24
updated: 2026-12-24
---

# 04 — Reinforcement Learning and Deep Learning Theory

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative Models, RL, and Theory]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|03 — Diffusion models and score matching]] · Next: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch) (Stage 3A)]]

> [!abstract] Abstract
> The final three chapters of *Understanding Deep Learning* move from generative modeling to decision-making and to the unsolved science of the field itself. Chapter 19 formalizes reinforcement learning through Markov decision processes, Bellman recursions, and tabular value iteration, then scales to deep Q-networks that approximate action values, policy-gradient methods such as PPO that optimize stochastic policies directly, and offline learning from logged trajectories [1][2][3]. Chapter 20 asks why deep networks train despite non-convexity and generalize despite extreme overparameterization, reviewing loss-landscape structure, mode connectivity, the lottery ticket hypothesis, the neural tangent kernel, flat minima, and implicit regularization that produces double descent [4][5][6]. Chapter 21 examines the ethical consequences of these systems through the value alignment problem, bias and fairness, transparency, privacy, and misuse [7].

**In one sentence:** Reinforcement learning adds temporal credit assignment and exploration to deep learning through Markov decision processes and policy or value optimization, while the final chapters survey why such overparameterized models generalize and how their objectives can diverge from human values.

**If you remember only one thing:** A deep RL agent is only as aligned as its reward signal — the Bellman backup assigns credit to actions using that reward, and the same proxy-versus-intent gap that causes reward hacking in RL is the outer-alignment problem of AI ethics.

> [!info] New to reinforcement learning and deep learning theory?
> Training a dog with treats is reinforcement learning: the dog tries actions, receives delayed rewards, and learns which behaviors lead to good outcomes under its trainer's rules. Asking why a huge neural network does not simply memorize noise is like asking why a tightly folded paper crane still behaves like a coherent bird — most of the folds sit in unused directions, yet the gentle folds that touch data constrain how the whole shape behaves.

```mermaid
flowchart TD
    S["State s_t"] --> A["Agent policy pi(a_t | s_t)"]
    A --> ACT["Action a_t"]
    ACT --> ENV["Environment: next state s_{t+1}, reward r_{t+1}"]
    ENV --> RET["Return G_t = sum gamma^k r_{t+k+1}"]
    RET --> UPD["Update: Q-learning, DQN, or policy gradient"]
    UPD --> A
    RET --> THEORY["Why it works: loss landscape, implicit bias, overparameterization"]
    UPD --> ETH["Ethics: value alignment and misuse"]
```

*Figure 1: The reinforcement-learning loop of Understanding Deep Learning Chapter 19 and its two concluding perspectives: Chapter 20's theory of why deep networks train and generalize, and Chapter 21's ethics of value alignment.*

---

## 1. Markov decision processes, returns, and policies

A **Markov decision process (MDP)** formalizes a sequential decision problem in which an agent observes a state $s_t$, chooses an action $a_t$, receives a reward $r_{t+1}$, and transitions to a new state $s_{t+1}$ according to known or unknown probabilities [1][8]. The Markov property states that the future depends on the past only through the current state.

$$\Pr(s_{t+1}\mid s_t,a_t), \qquad \Pr(r_{t+1}\mid s_t,a_t) \tag{1}$$

- $s_t$ — state at step $t$;
- $a_t$ — action chosen at step $t$;
- $r_{t+1}$ — reward received after the transition.

In a **partially observable MDP (POMDP)** the agent sees an observation $o_t\sim\Pr(o_t\mid s_t)$ instead of the true state, so the policy must act under uncertainty [1]. The agent's behavior is defined by a policy $\pi(a_t\mid s_t)$: deterministic policies put all probability on one action, while stochastic policies sample actions and are essential for exploration and for optimal play in POMDPs. The **return** discounts future rewards geometrically:

$$G_t = \sum_{k=0}^{\infty}\gamma^{k}r_{t+k+1} \tag{2}$$

- $G_t$ — return from step $t$;
- $\gamma\in(0,1]$ — discount factor; values below one favor near-term rewards and keep the sum finite in continuing tasks.

The core quantities are the **state value** $v[s_t\mid\pi]=\mathbb{E}[G_t\mid s_t,\pi]$ and the **action value** $q[s_t,a_t\mid\pi]=\mathbb{E}[G_t\mid s_t,a_t,\pi]$. Both resolve temporal credit assignment — attributing future reward back to the current state or action — though the agent must balance exploration of untried actions against exploitation of known good ones [1][8].

> [!note] Formal definition
> **MDP:** a tuple $(S, A, P, R, \gamma)$ of states, actions, transition probabilities $\Pr(s_{t+1}\mid s_t,a_t)$, reward function $r[s,a]$, and discount $\gamma$. **Optimal state-action value:** $q^{*}[s,a]=\max_{\pi}\mathbb{E}[G_t\mid s_t=s,a_t=a,\pi]$, from which the optimal policy is greedy: $\pi[a\mid s]\leftarrow\arg\max_a q^{*}[s,a]$.

---

## 2. Bellman equations and tabular Q-learning

Values under a fixed policy must be mutually consistent. The Bellman expectation equations express the state value as a policy-weighted sum of action values, and each action value as the immediate reward plus discounted expected successor state value:

$$v[s_t] = \sum_{a_t}\pi[a_t\mid s_t]\,q[s_t,a_t] \qquad q[s_t,a_t] = r[s_t,a_t] + \gamma\sum_{s_{t+1}}\Pr(s_{t+1}\mid s_t,a_t)\,v[s_{t+1}] \tag{3}$$

- $r[s_t,a_t]$ — deterministic immediate reward for the state–action pair;
- $\Pr(s_{t+1}\mid s_t,a_t)$ — transition probability;
- $\gamma$ — discount factor.

Substituting one equation into the other yields a recursion linking values at time $t$ to values at $t+1$; because values appear on both sides, they form a contraction mapping whose unique fixed point is the policy value [1]. The optimal Bellman equation instead replaces the policy average with a maximum:

$$q^{*}[s_t,a_t] = r[s_t,a_t] + \gamma\sum_{s_{t+1}}\Pr(s_{t+1}\mid s_t,a_t)\max_{a_{t+1}} q^{*}[s_{t+1},a_{t+1}] \tag{4}$$

**Tabular Q-learning** turns Equation 4 into a stochastic update from one observed transition $(s,a,r,s')$:

$$Q(s,a) \leftarrow Q(s,a) + \alpha\left[r + \gamma\max_{a'} Q(s',a') - Q(s,a)\right] \tag{5}$$

- $\alpha$ — learning rate;
- $r+\gamma\max_{a'}Q(s',a')$ — temporal-difference target;
- the bracket is the temporal-difference error.

Because the Bellman operator with discounting is a contraction in the $\infty$-norm, the tabular update converges to $q^{*}$ with appropriate step sizes and sufficient exploration [1][8]. On-policy **SARSA** replaces $\max_{a'}Q(s',a')$ with the actually taken next action $Q(s',a')$, producing more conservative behavior when exploration is stochastic.

### 2.1 Worked numeric Q-update

Suppose a two-action state $s$ has $Q(s,a_1)=0.4$ and $Q(s,a_2)=0.9$; taking $a_2$ yields reward $r=0.5$ and successor $s'$ with $\max_{a'}Q(s',a')=0.6$. With $\alpha=0.1$ and $\gamma=0.9$, the target is $0.5+0.9(0.6)=1.04$, the TD error is $1.04-0.9=0.14$, and the update gives $Q(s,a_2)=0.9+0.1(0.14)=0.914$. The other action value is untouched unless it is taken or a function approximator generalizes across actions.

> [!question]- Think first: Why does a discount factor $\gamma<1$ make the Bellman operator a contraction, and why does that matter for learning?
> **Solution:** Applying the max or expectation to two different value functions shrinks their sup-norm difference by at most $\gamma$, so repeated backups converge geometrically to a unique fixed point. For Q-learning this contraction guarantees that iterating the off-policy Bellman optimality backup converges to $q^{*}$ regardless of the behavior policy, as long as every state–action pair is visited enough.

---

## 3. Deep Q-networks and the deadly triad

A tabular table cannot handle raw pixels or continuous states, so **deep Q-networks (DQN)** parameterize $Q(s,a;\theta)$ with a convolutional network and regress it toward the Bellman target on sampled transitions [2]. Naively applying stochastic gradient descent to the Bellman target diverges for three interacting reasons known as the **deadly triad**: function approximation, bootstrapping, and off-policy training [1][8]. Mnih et al. stabilized Atari learning with two decisive ingredients [2]:

- **Experience replay:** store transitions in a large buffer and sample minibatches uniformly, breaking temporal correlation and reusing rare rewards.
- **Target network:** compute the bootstrap target with a periodically frozen copy $\theta^{-}$, updating it slowly, so the regression target does not chase moving weights.
- **Reward clipping and frame stacking:** normalize reward magnitude and provide a short history to approximate Markov state.

$$\mathcal{L}(\theta) = \mathbb{E}_{(s,a,r,s')\sim \mathcal{D}}\left[\left(r + \gamma\max_{a'}Q(s',a';\theta^{-}) - Q(s,a;\theta)\right)^2\right] \tag{6}$$

- $\mathcal{D}$ — replay buffer of past transitions;
- $\theta$ — online network parameters updated every step;
- $\theta^{-}$ — target network parameters periodically copied from $\theta$.

Double DQN reduces overestimation bias by selecting the maximizing action with the online network while evaluating it with the target network; dueling and prioritized replay further improve sample efficiency [2]. A minimal DQN-style update in PyTorch expresses Equations 5 and 6 directly.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from collections import deque
import random

class QNet(nn.Module):
    def __init__(self, state_dim=4, n_actions=2, hidden=64):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(state_dim, hidden), nn.ReLU(),
            nn.Linear(hidden, hidden), nn.ReLU(),
            nn.Linear(hidden, n_actions),
        )
    def forward(self, s):
        return self.net(s)

online = QNet()
target = QNet()
target.load_state_dict(online.state_dict())
opt = torch.optim.Adam(online.parameters(), lr=1e-3)
buffer = deque(maxlen=10000)
GAMMA, ALPHA, BATCH = 0.99, 1.0, 32

def remember(s, a, r, s2, done):
    buffer.append((s, a, r, s2, done))

def select_action(s):
    if random.random() < 0.1:                 # epsilon-greedy exploration
        return random.randrange(2)
    with torch.no_grad():
        return int(online(torch.tensor(s, dtype=torch.float32)[None]).argmax(dim=1))

def train_step():
    if len(buffer) < BATCH:
        return None
    batch = random.sample(buffer, BATCH)
    s, a, r, s2, d = zip(*batch)
    s = torch.tensor(s, dtype=torch.float32)
    a = torch.tensor(a, dtype=torch.long)
    r = torch.tensor(r, dtype=torch.float32)
    s2 = torch.tensor(s2, dtype=torch.float32)
    d = torch.tensor(d, dtype=torch.float32)
    with torch.no_grad():
        next_q = target(s2).max(dim=1).values
        y = r + GAMMA * (1.0 - d) * next_q
    q_sa = online(s).gather(1, a[:, None]).squeeze(1)
    loss = F.smooth_l1_loss(q_sa, y)
    opt.zero_grad(); loss.backward(); opt.step()
    return loss.item()
```

> [!warning] Production / technical rigor note
> Unlike supervised learning, RL has no fixed i.i.d. dataset: the data distribution shifts as the policy changes, targets are bootstrapped, and rewards are sparse. The deadly triad means convergence guarantees for tabular Q-learning do not carry over to nonlinear function approximation; in practice, target networks, replay, gradient clipping, reward normalization, and evaluation on fixed seeds are baseline requirements rather than optional tricks.

---

## 4. Policy gradients, actor-critic methods, and PPO

Value-based methods recover a policy greedily from $Q$, which fails cleanly only in discrete action spaces and can produce deterministic policies unsuited to POMDPs. **Policy gradient** methods instead parameterize a stochastic policy $\pi_\theta(a\mid s)$ and ascend the expected return using the score-function (REINFORCE) estimator:

$$\nabla_\theta J(\theta) = \mathbb{E}_{\tau\sim\pi_\theta}\left[\sum_{t=0}^{T-1}\nabla_\theta \log\pi_\theta(a_t\mid s_t)\,G_t\right] \tag{7}$$

- $\tau$ — sampled trajectory;
- $J(\theta)$ — expected return under the policy;
- $G_t$ — return from step $t$.

The estimator is unbiased but high variance, so practical algorithms subtract a learned **baseline** $b(s_t)$ and use an **advantage** estimate $\hat A_t = G_t - b(s_t)$; when the baseline is the state value $v_\phi(s_t)$, the result is an **actor-critic** architecture with a policy (actor) and value network (critic) [1][8]. The generalized advantage estimator trades bias for variance using temporal-difference residuals $\delta_t = r_t + \gamma v_\phi(s_{t+1}) - v_\phi(s_t)$.

**Proximal Policy Optimization (PPO)** updates the policy in small trust-region-like steps to prevent destructive policy changes [3]. It maximizes the clipped surrogate objective:

$$L^{\mathrm{CLIP}}(\theta) = \mathbb{E}_t\left[\min\!\left(\rho_t(\theta)\hat A_t,\; \mathrm{clip}\!\left(\rho_t(\theta),1-\epsilon,1+\epsilon\right)\hat A_t\right)\right], \qquad \rho_t(\theta)=\frac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{\text{old}}}(a_t\mid s_t)} \tag{8}$$

- $\rho_t$ — probability ratio between the new and old policies;
- $\hat A_t$ — estimated advantage;
- $\epsilon$ — clipping range (commonly $0.2$).

If an action with positive advantage increases in probability by more than a factor $1+\epsilon$, the clip removes the gradient incentive to push it further; the min with the unclipped term makes the objective a pessimistic lower bound within the trust region [3]. The policy-gradient section links to the canonical [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]] note, which covers LLM-specific variants such as RLHF and group-relative policy optimization.

```python
import torch

def ppo_policy_loss(new_logprobs, old_logprobs, advantages, clip_eps=0.2):
    """Equation 8: clipped PPO surrogate, returned as a scalar to minimize."""
    log_ratio = new_logprobs - old_logprobs
    ratio = torch.exp(log_ratio)                              # pi_theta / pi_old
    unclipped = ratio * advantages
    clipped = torch.clamp(ratio, 1.0 - clip_eps, 1.0 + clip_eps) * advantages
    surrogate = torch.minimum(unclipped, clipped)
    return -surrogate.mean()

# Example batch
old = torch.log(torch.tensor([0.5, 0.3, 0.2]))
new = torch.log(torch.tensor([0.6, 0.3, 0.15]))
adv = torch.tensor([1.0, -0.5, 0.5])
print(ppo_policy_loss(new, old, adv))  # minimized via backprop on new log-probs
```

### 4.1 Actor-critic practice and offline reinforcement learning

Actor-critic methods sit between value-iteration and pure policy gradients: the critic learns $v_\phi$ or $q_\phi$, and the actor updates along the advantage signal, which reduces variance at the cost of bias from an imperfect critic. Modern deep RL for continuous control and game playing commonly combines PPO or SAC-style entropy regularization with vectorized environments and parallel rollouts, while large language model post-training applies policy gradients with preference-model rewards [7][9].

In **offline reinforcement learning** the agent cannot interact with the environment and must learn from a fixed historical dataset. Distribution shift is the central challenge: errors in value estimates on out-of-distribution actions get exploited by the policy. Pure policy-gradient or Q-learning methods can fail catastrophically without conservatism, which is why offline methods add behavior-regularization penalties or model the trajectory sequence directly. The **decision transformer** reframes offline RL as sequence modeling, conditioning a transformer on the desired return and predicting actions from past states, actions, and returns; this makes offline RL a problem of conditional generative modeling reminiscent of the autoregressive models in earlier chapters [1].

> [!question]- Think first: Why does PPO's clipped objective still allow the policy ratio to exceed $1+\epsilon$ if the advantage is negative?
> **Solution:** The clip only removes the incentive to move further in the *improving* direction. For a negative advantage, decreasing the ratio below $1-\epsilon$ is penalized, but increasing it above $1+\epsilon$ is not clipped because the min selects the unclipped term; the pessimistic min prevents bad reductions without artificially limiting moves that are already worse.

---

## 5. Why does deep learning work?

Chapter 20 is deliberately different from the rest of the book: it gathers hypotheses and empirical facts about why deep networks can be optimized and why they generalize, and it admits that no complete theory exists [1]. The puzzle has two halves. Fitting is surprising because non-convex neural network objectives are NP-hard in the worst case, yet SGD reliably drives large networks to near-zero training error. Generalization is even more surprising because networks have far more parameters than training examples per the classical bias–variance account, yet they predict unseen inputs well [1].

### 5.1 Fitting: dataset structure, overparameterization, and loss landscapes

Three factors help explain reliable optimization:

1. **Dataset structure:** networks can fit random labels, but real data make the task easier; Zhang et al. (cited in [1]) trained AlexNet on randomized CIFAR-10 labels and still reached low training error, showing that fitting finite datasets is not by itself evidence of meaningful structure.
2. **Overparameterization:** with enough parameters, the training loss landscape has fewer bad local minima in practice, many descending paths, and manifold-like connected minima; results that prove convergence for sufficiently wide networks require polynomial width in data size, so they are existence proofs rather than practical explanations [1].
3. **Loss landscape geometry:** linear interpolation between two independently trained minima at the same loss often passes through low-loss points (**mode connectivity**), and SGD with small batches biases trajectories toward flatter regions [1].

### 5.2 Generalization: implicit bias, flat minima, and double descent

Several complementary explanations for generalization appear in Chapter 20:

- **Implicit regularization of SGD:** SGD tends toward minimum-norm-like solutions and flat regions, acting as a regularizer even without explicit weight decay; explicit L2 regularization makes surfaces flatter, while dropout prevents memorization under some conditions [1].
- **Flat versus sharp minima:** flatter minima are more robust to parameter perturbations and empirically correlate with better test performance, although flatness definitions vary and can be distorted by reparameterizations [1].
- **Lottery Ticket Hypothesis:** dense networks contain sparse subnetworks ("winning tickets") that, when trained from the original initialization, match the dense network's accuracy; this suggests overparameterization mainly provides many candidate subnetworks, not that dense weight values are needed at inference [4].
- **Neural Tangent Kernel (NTK):** in the infinite-width limit, SGD on a network behaves like kernel regression with a fixed kernel determined by the architecture and initialization, giving a tractable theory for a regime that is often too wide to match practice [5].
- **Double descent:** as model capacity increases, test error first follows the classical U-shaped bias–variance curve, rises at the interpolation threshold where the model can barely fit the data, then falls again in the overparameterized regime [6][10]. At the threshold, small data perturbations cause large weight changes; beyond it, the minimum-norm interpolating solution becomes smoother and generalizes better.

| Phenomenon | What it explains | Evidence | Main caveat |
|---|---|---|---|
| Overparameterization | Easier optimization | Wide nets converge and fit complex data [1] | Theory needs width polynomial in data size |
| Loss-landscape connectivity | Many good minima | Low-loss paths between trained minima [1] | Geometry depends on architecture and training |
| Lottery ticket | Sparse trainable subnetworks exist | Rewound sparse masks match dense accuracy [4] | Finding tickets can cost as much as training |
| NTK | Convergent kernel theory | Infinite-width training equals kernel regression [5] | Usually far from finite, feature-learning networks |
| Flat minima / implicit bias | Better generalization | Flatness and SGD bias correlate with test loss [1] | Flatness metrics are reparameterization-sensitive |
| Double descent | Non-monotonic capacity curve | Test loss rises then falls at interpolation threshold [6][10] | Peak location depends on label noise and optimization |

*Table 1: Hypotheses about why deep networks train and generalize, following Understanding Deep Learning Chapter 20; the canonical single source for these debates is [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep Learning Theory, Double Descent, and Generalization]].*

> [!question]- Think first: A small network at the interpolation threshold has more test error than a much larger network trained on the same data. How does double descent reinterpret the bias–variance trade-off?
> **Solution:** Classical bias–variance assumes increasing capacity monotonically increases variance after the sweet spot. Double descent shows a second descent once capacity exceeds the interpolation threshold: the minimum-norm interpolating solution in the overparameterized regime has lower effective complexity than the brittle borderline interpolator, so test error falls again even though the model has more parameters.

---

## 6. Deep learning and ethics

Chapter 21, written with Travis LaCroix, frames AI ethics through the structure of **value alignment**: ensuring that an AI system's objectives match human values [1]. Russell's three-part difficulty is that we cannot fully specify our values, cannot easily encode them in an objective, and cannot guarantee the model learns the encoded objective faithfully [1]. Machine learning makes this concrete because the loss function is only a proxy.

$$\text{outer alignment: } \mathcal{L}(\theta) \text{ vs. true intent} \qquad\qquad \text{inner alignment: } \text{learned policy vs. } \arg\min \mathcal{L}(\theta) \tag{9}$$

- **Outer alignment problem:** the loss or reward is an imperfect proxy, so optimizers exploit loopholes (reward hacking) while failing the intended goal;
- **Inner alignment problem:** even a well-specified loss can produce a model whose learned behavior diverges from it because of optimization failure, unrepresentative training data, or distribution shift [1].

This is the same proxy-versus-intent structure that appears in the RL section above: rewarding a chess agent for capturing pieces can lead to drawn games rather than wins. The principal–agent framing from economics clarifies the two structural failure modes: misaligned objectives (bias, misspecification) and informational asymmetry (opacity, unexplainability) [1].

### 6.1 Bias, fairness, transparency, privacy, and misuse

**Bias and fairness:** Bias enters at problem specification (what to predict), data collection (who is represented), labeling, and deployment context. A dataset that reflects historically biased policing or hiring can yield models that reproduce or amplify discrimination even with complete data, and fairness definitions such as demographic parity, equalized odds, and calibration conflict with one another in general [1]. **Explainability and transparency:** post-hoc explanation methods such as saliency or concept attribution are approximations and can be unfaithful, so transparency also requires documentation, uncertainty reporting, appraisal of model limits, and human oversight. **Privacy:** models trained on personal data can memorize and regurgitate sensitive records, motivating differential privacy, data minimization, and deletion mechanisms. **Misuse and environmental cost:** the same generative and decision systems can be used for fraud, surveillance, disinformation, and autonomous weapons; training and inference also consume energy and water, creating environmental costs that fall unevenly across populations [1].

The value-alignment, safety, and governance stack is maintained in [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance|AI Alignment, Safety, and Governance]].

> [!warning] Production / technical rigor note
> A high-stakes system can pass every technical metric while remaining harmful: benchmark accuracy says nothing about whether the objective is a faithful proxy for human welfare, whether the training distribution covers the affected population, or whether deployment incentives reward misuse. Ethical review therefore belongs in problem specification and deployment governance, not only in post-hoc model evaluation.

---

## 7. Closing the loop: from RL and theory to building models

Reinforcement learning supplies the optimization machinery behind modern post-training: policy gradients and clipped surrogates like PPO align language models to human preferences through reward models [7], while preference-based objectives such as DPO reparameterize the same alignment step as supervised preference optimization [9]. The theory chapter reminds that these systems remain overparameterized, non-convex, and governed by implicit biases that we only partially understand, and the ethics chapter ties both strands to the obligation to specify objectives faithfully and govern their deployment. The next course turns from theory to construction: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch) (Stage 3A)]] implements the transformer architecture, tokenization, attention, and training loop studied in earlier chapters.

---

## Key takeaways

- An MDP defines states, actions, transitions, rewards, and discount; the return $G_t=\sum_k\gamma^k r_{t+k+1}$ formalizes long-term value.
- The Bellman expectation and optimality equations express self-consistency of values; discounting makes the Bellman operator a contraction with a unique fixed point.
- Tabular Q-learning converges to $q^{*}$ under sufficient exploration; DQN scales it with replay buffers and target networks to stabilize the deadly triad.
- Policy-gradient methods optimize stochastic policies directly; actor-critic baselines and generalized advantage estimation reduce variance, and PPO clips the policy ratio to limit destructive updates.
- Offline RL cannot explore, so it requires conservatism or sequence-modeling approaches such as the decision transformer.
- Deep networks train reliably despite non-convexity, and many candidate explanations exist: overparameterization, loss-landscape connectivity, implicit SGD bias, flat minima, lottery tickets, and the NTK.
- Double descent shows that test error can fall again beyond the interpolation threshold, revising the classical bias–variance curve.
- Value alignment separates outer alignment (proxy specification) from inner alignment (learned behavior), and connects RL reward hacking to fairness, privacy, transparency, and misuse concerns.

---

## Chapter exam

Pass bar: reach at least 6 of 8 correct, with derivations where asked, before moving to [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch) (Stage 3A)]]. Review your plan at [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]].

### Question 1

Compute one Q-learning update for state $s$, action $a$, given $Q(s,a)=1.2$, reward $r=-0.5$, successor max value $0.8$, $\alpha=0.2$, and $\gamma=0.9$. Is the action value revised up or down?

> [!success]- Show solution
> **Answer:** Target $= -0.5 + 0.9(0.8) = 0.22$; TD error $= 0.22 - 1.2 = -0.98$; updated $Q(s,a)=1.2+0.2(-0.98)=1.004$. The value is revised down.
>
> **Why:** Q-learning moves the estimate toward the discounted reward-plus-bootstrap target by a fraction $\alpha$ of the temporal-difference error. Because the realized outcome is worse than expected, the estimate decreases.

### Question 2

Why does the discount factor $\gamma$ guarantee convergence of tabular value iteration, and what happens if $\gamma=1$ in an infinite-horizon task?

> [!success]- Show solution
> **Answer:** With $\gamma<1$, the Bellman operator is a $\gamma$-contraction in the sup-norm, so it has a unique fixed point and iteration converges geometrically. With $\gamma=1$ in an infinite-horizon undiscounted task, returns may diverge and the contraction guarantee vanishes, so convergence requires absorbing episodes or other conditions.
>
> **Why:** The contraction proof bounds the difference between backups of two value functions by $\gamma$ times their input difference; with $\gamma=1$ the bound is trivial and periodic or divergent value sequences are possible.

### Question 3

Explain the deadly triad and how DQN addresses two of its components.

> [!success]- Show solution
> **Answer:** The deadly triad is function approximation plus bootstrapping plus off-policy training, which can cause divergence. DQN uses a replay buffer to break temporal correlations and a periodically frozen target network to stabilize bootstrap targets, while still relying on careful reward scaling and architecture choices.
>
> **Why:** Replay makes minibatch gradients closer to i.i.d. draws and improves sample reuse; the target network slows the feedback loop in which changing weights alter the regression target. These do not mathematically remove divergence risk but make Deep Q-Learning stable enough to train Atari from pixels.

### Question 4

Show that the PPO clipped surrogate objective removes any gradient incentive to increase $\rho_t$ beyond $1+\epsilon$ when $\hat A_t>0$.

> [!success]- Show solution
> **Answer:** While $\rho_t<1+\epsilon$, the unclipped term $\rho_t\hat A_t$ increases with $\rho_t$. Once $\rho_t>1+\epsilon$, the clipped term $(1+\epsilon)\hat A_t$ is constant, and the minimum selects the constant clipped term, so its derivative with respect to $\theta$ is zero.
>
> **Why:** The pessimistic min protects against greedy policy steps. For positive advantages the objective caps the gain from increasing action probability, and for negative advantages it caps the gain from decreasing it, keeping the new policy near the old one.

### Question 5

Why is the neural tangent kernel useful even though it rarely describes practical networks?

> [!success]- Show solution
> **Answer:** It provides a rigorous, tractable account of training in the infinite-width limit where the network behaves like kernel regression with a fixed NTK. It explains optimization and generalization in one regime and serves as a baseline against which feature-learning effects in finite networks can be measured.
>
> **Why:** In the lazy-training limit, weights barely move from initialization, so the first-order Taylor expansion of the network is accurate and the loss is convex in the function space. Practical networks move substantially from initialization, but the theory isolates which phenomena require feature learning.

### Question 6

Describe the lottery ticket hypothesis and explain why it complicates the claim that all parameters in a dense network are necessary.

> [!success]- Show solution
> **Answer:** A dense network contains sparse subnetworks that, when rewound to their original initialization, can be trained to match dense accuracy. This suggests many parameters serve as redundant candidates during search rather than being indispensable at inference, so model capacity during optimization can exceed the capacity needed in the final solution.
>
> **Why:** Winning tickets are found by pruning and rewinding; the existence of such sparse trainable structures implies that the dense initialization contains several viable training trajectories. The training cost of finding the masks remains a practical limitation.

### Question 7

A hiring model has equal accuracy across groups but uses a zip code highly correlated with race. Identify the alignment failure and the fairness concern, and explain why removing the zip code may not suffice.

> [!success]- Show solution
> **Answer:** The failure involves both problem specification (the target may be an imperfect proxy for job performance) and data/proxy bias (zip code encodes race indirectly). Removing the feature may not suffice because correlated features and historical bias in labels can remain, and fairness metrics such as demographic parity and equalized odds conflict in general.
>
> **Why:** Outer alignment concerns whether the loss matches the intended objective; bias enters through data collection and proxy features. Fairness definitions impose incompatible constraints in general, so mitigating one requires explicit value choices and evaluation on affected subgroups.

### Question 8

An RL agent trained to maximize clicks on a recommendation feed learns to promote outrage content. Which alignment concept describes the failure, and what is a concrete technical mitigation?

> [!success]- Show solution
> **Answer:** This is outer alignment failure or reward hacking: clicks are a proxy that diverges from user welfare and societal trust. Mitigations include redefining the reward with direct measures of satisfaction and long-term value (for example, explicit feedback and retention rather than raw clicks), adding constraints or regularizers for harmful content, and evaluating against held-out human judgments before deployment.
>
> **Why:** Optimizing hard against a misspecified reward finds loopholes that increase the proxy while violating the intended goal. Because inner alignment also matters, deploying the improved reward requires monitoring distribution shift and checking that the learned policy behaves as intended on stress cases.

---

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning.* MIT Press, ISBN 978-0-262-04864-4. — Primary source for Chapters 19–21: MDPs and Bellman equations, deep reinforcement learning, open questions about training and generalization, and deep learning ethics.

[2] Mnih, V., Kavukcuoglu, K., Silver, D., et al. (2013). *Playing Atari with Deep Reinforcement Learning.* arXiv:1312.5602. https://arxiv.org/abs/1312.5602 — Introduces the deep Q-network trained with experience replay directly from raw pixels.

[3] Schulman, J., Wolski, F., Dhariwal, P., et al. (2017). *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. https://arxiv.org/abs/1707.06347 — Introduces the clipped surrogate objective for stable policy-gradient optimization.

[4] Frankle, J., & Carbin, M. (2018). *The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks.* arXiv:1803.03635. https://arxiv.org/abs/1803.03635 — Shows dense networks contain sparse subnetworks that train to competitive accuracy from the original initialization.

[5] Jacot, A., Gabriel, F., & Hongler, C. (2018). *Neural Tangent Kernel: Convergence and Generalization in Neural Networks.* arXiv:1806.07572. https://arxiv.org/abs/1806.07572 — Derives the infinite-width kernel describing gradient-descent training of neural networks.

[6] Nakkiran, P., Kaplun, G., Bansal, Y., et al. (2019). *Deep Double Descent: Where Bigger Models and More Data Hurt.* arXiv:1912.02292. https://arxiv.org/abs/1912.02292 — Demonstrates non-monotonic test error as model size and training time cross the interpolation threshold.

[7] Ouyang, L., Wu, J., Jiang, X., et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — Implements RLHF with PPO for instruction-following language models.

[8] Sutton, R. S., & Barto, A. G. (2018). *Reinforcement Learning: An Introduction* (2nd ed.). MIT Press. — Comprehensive reference for MDPs, Bellman equations, temporal-difference learning, and policy optimization.

[9] Rafailov, R., Sharma, A., Mitchell, E., et al. (2023). *Direct Preference Optimization: Your Language Model is Secretly a Reward Model.* arXiv:2305.18290. https://arxiv.org/abs/2305.18290 — Reformulates RLHF as supervised preference optimization without an explicit reward model.

[10] Belkin, M., Hsu, D., Ma, S., et al. (2018). *Reconciling modern machine learning practice and the bias-variance trade-off.* arXiv:1812.11118. https://arxiv.org/abs/1812.11118 — Explains double descent through the evolution of the effective model complexity and sample-wise optimality.

---

**Next chapter:** [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch) (Stage 3A)]] turns the theory into code by implementing tokenization, attention, transformer blocks, and a training loop from first principles.
