---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Raschka, S. (2026). Build a Reasoning Model (From Scratch). Manning Publications. ISBN 978-1-63343-467-7, chapters 1–8."
  - "Snell, C., Lee, J., Xu, K., Kumar, A. (2024). Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters. arXiv:2408.03314."
  - "Wei, J., Wang, X., Schuurmans, D., Bosma, M., Ichter, B., Xia, F., Chi, E., Le, Q., Zhou, D. (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. arXiv:2201.11903."
  - "Wang, X., Wei, J., Schuurmans, D., Le, Q., Chi, E., Narang, S., Chowdhery, A., Zhou, D. (2022). Self-Consistency Improves Chain of Thought Reasoning in Language Models. arXiv:2203.11171."
  - "Madaan, A., Tandon, N., Gupta, P., Hallinan, S., Gao, L., Wiegreffe, S., Alon, U., Dziri, N., Prabhumoye, S., Yang, Y., Gupta, S., Majumder, B. P., Hermann, K., Welleck, S., Yazdanbakhsh, A., Clark, P. (2023). Self-Refine: Iterative Refinement with Self-Feedback. arXiv:2303.17651."
  - "Lightman, H., Kosaraju, V., Burda, Y., Edwards, H., Baker, B., Lee, T., Leike, J., Schulman, J., Sutskever, I., Cobbe, K. (2023). Let's Verify Step by Step. arXiv:2305.20050."
  - "Shao, Z., Wang, P., Zhu, Q., Xu, R., Song, J., Bi, X., Zhang, H., Zhang, M., Li, Y. K., Wu, Y., Guo, D. (2024). DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models. arXiv:2402.03300."
  - "DeepSeek-AI, Guo, D., Yang, D. et al. (2025). DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning. arXiv:2501.12948."
  - "Schulman, J., Wolski, F., Dhariwal, P., Radford, A., Klimov, O. (2017). Proximal Policy Optimization Algorithms. arXiv:1707.06347."
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|01 — Understanding reasoning models and text generation]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/02_Self_Refinement_And_Log_Probability_Scoring|02 — Self-refinement and log-probability scoring]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|01 — Training reasoning models with RLVR and GRPO]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards|02 — Improving GRPO: clipping, KL, and format rewards]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, distributions, Bayesian inference, and information theory]]"
tags:
  - ai
  - reasoning-models
  - rlvr
  - grpo
  - test-time-compute
  - atomic-concept
created: 2026-12-24
updated: 2026-12-24
---

# Reasoning models, RLVR, GRPO, and test-time compute

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a reasoning model from scratch]] · Group: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Inference-time scaling and RLVR]]

> [!abstract] Abstract
> Reasoning models trade inference-time computation for accuracy by generating intermediate tokens, sampling multiple traces, verifying steps, and refining answers. Chain-of-thought prompting elicits multi-step reasoning [1], self-consistency marginalizes over diverse sampled chains by majority vote [2], self-refinement iterates on self-generated feedback [3], and process reward models (PRMs) score intermediate steps to guide search or reinforcement learning [4]. Test-time compute can outperform scaling model parameters when allocated optimally to problem difficulty [5]. Training itself shifted from supervised trace imitation to reinforcement learning with verifiable rewards (RLVR): group relative policy optimization (GRPO) removes the learned critic by normalizing advantages within a group of sampled completions [6], and DeepSeek-R1 demonstrated that RLVR from a base model promotes long chains of thought, self-verification, and emergent reasoning behaviors [7]. This note derives the PPO/GRPO objectives, explains clipping, KL penalties, entropy collapse, and reward design, and connects them to distillation and production inference serving.

**In one sentence:** A reasoning model improves accuracy by spending more tokens at inference time and learns to do so through verifiable-reward reinforcement learning, typically GRPO with clipped importance ratios, group-normalized advantages, and a KL anchor to the reference policy.

**If you remember only one thing:** RLVR does not teach new facts; it reshapes the policy's probability mass toward reasoning strategies that lead to verifiable correct answers, and test-time algorithms such as majority voting and verifier search convert those strategies into accuracy gains.

> [!info] New to reasoning models?
> Think of a student solving a math problem. Instead of blurting an answer immediately, the student writes out steps, checks work, and sometimes tries several approaches and picks the most consistent result. A reasoning model is trained by a similar loop: when the final answer is verifiable by a rule (e.g., exact math match), the model gets reward for correct traces, and over many trials it learns which chains of thought tend to succeed.

```mermaid
flowchart LR
    Q["Prompt / question"] --> P["Policy model pi_theta"]
    P --> T["Sampled reasoning traces"]
    T --> V["Rule verifier or reward model"]
    V --> R["Scalar reward r"]
    R --> G["Group-normalized advantage A_i"]
    G --> U["Clipped policy gradient + KL penalty"]
    U --> P
    T --> TT["Test-time compute"]
    TT --> SC["Self-consistency majority vote"]
    TT --> PRM["Process verifier / search"]
    TT --> SR["Self-refinement iteration"]
    PRM --> A2["Final answer"]
    SC --> A2
    SR --> A2
```

*Figure 1: The RLVR and test-time compute loop. Training samples multiple traces per prompt, scores them with a verifiable reward, normalizes advantages within the group, and updates the policy with a clipped objective anchored to a reference model. At inference, the same samples can be aggregated by majority vote, scored by a process reward model, or refined iteratively.*

## 1. Chain-of-thought, self-consistency, and test-time compute scaling

A decoder-only language model factorizes a sequence as $p_\theta(y \mid x) = \prod_{t=1}^{T} p_\theta(y_t \mid x, y_{<t})$. **Chain-of-thought (CoT)** prompting conditions the model on exemplars that include intermediate steps before the answer, or simply appends "Let's think step by step" to the prompt, so the generated reasoning tokens $z$ mediate between question $x$ and answer $y$ [1]. The model's effective distribution over answers becomes
$$p_\theta(y \mid x) = \sum_{z} p_\theta(z \mid x)\,p_\theta(y \mid x, z),$$
where $z$ ranges over latent reasoning traces. This marginalization is intractable exactly, but sampling approximates it.

**Self-consistency** samples $K$ reasoning paths $z_1, \ldots, z_K$ with temperature $T > 0$, extracts answers $y_k$, and returns the majority answer: $\hat{y} = \arg\max_y \sum_{k=1}^K \mathbf{1}[y_k = y]$ [2]. Legends: $K$ is the sample budget, temperature controls diversity, and majority voting exploits the fact that correct reasoning paths tend to agree even when individual paths contain errors. The accuracy improvement is roughly a function of $K$ and the per-path error correlation; voting saturates once $K$ passes the point where additional samples add mostly duplicate answers.

**Test-time compute scaling** studies how to allocate a fixed inference budget across sampling, search, and verification. Snell et al. compare scaling model parameters with scaling test-time compute and find that for a given compute budget, optimal test-time strategies can outperform a much larger model, especially on easier and medium-difficulty problems [5]. Their key result is that the best strategy depends on prompt difficulty:

- For easy problems, sequential refinement or a few samples is enough.
- For medium problems, beam search or best-of-$N$ with a verifier gives the best return per FLOP.
- For hard problems, larger sample budgets and revision strategies pay off, though with diminishing returns and verifier limits.

A simple compute allocation model makes the trade-off explicit. Suppose best-of-$N$ sampling has single-sample success probability $p$ and a perfect verifier, so success probability with $N$ samples is $1 - (1 - p)^N$. If each sample costs $C_s$ FLOPs, the expected cost per success is $C(N) = N C_s / (1 - (1-p)^N)$. For $p = 0.1$, $N = 1$ costs $10 C_s$ per success, $N = 10$ gives success $1 - 0.9^{10} \approx 0.651$ and cost $15.4 C_s$ per success, while $N = 50$ gives success $0.995$ and cost $50.2 C_s$ per success. The marginal accuracy gain per unit compute falls rapidly, which is why adaptive allocation and verifiers matter more than blind sampling.

> [!question]- Think first: Why can self-consistency improve accuracy even when the model's individual chain-of-thought traces each have a high error rate?
> **Solution:** Errors are often partial and diverse, so the correct answer appears more often across independent traces than any specific wrong answer; majority vote selects the mode of the answer distribution. The gain requires enough temperature diversity that traces are not identical and that errors are not systematically correlated toward one wrong answer.

## 2. Self-refinement and process reward models

**Self-Refine** has the model generate an initial answer, produce feedback on its own output, and revise iteratively without additional training or external feedback [3]. One iteration is
$$y^{(0)} = p_\theta(\cdot \mid x), \quad f^{(t)} = p_\theta(\cdot \mid x, y^{(t)}), \quad y^{(t+1)} = p_\theta(\cdot \mid x, y^{(t)}, f^{(t)}).$$
Legends: $y^{(t)}$ is the candidate at iteration $t$, $f^{(t)}$ is self-generated feedback, and the loop stops after a fixed number of rounds or when feedback indicates no further issues. Empirically, self-refinement helps most when the model can critique concrete errors (formatting, missing steps, arithmetic checks); it can also amplify a wrong answer if the model's error is systematic, and models tend to be overconfident in their own revisions. It is therefore complementary to verifier-guided methods rather than a replacement.

**Process reward models (PRMs)** score each intermediate step of a solution rather than only the final answer [4]. Let a solution be steps $s_1, \ldots, s_m$. An outcome reward model (ORM) scores $r_{\text{ORM}}(x, y)$ using only the final answer $y$, while a PRM predicts per-step success probabilities $r_{\text{PRM}}(x, s_1, \ldots, s_k)$ and aggregates them, for example as $\prod_k r_{\text{PRM}}(x, s_{1:k})$. Lightman et al. trained PRMs with human step-level labels and showed that step-level verification substantially improves math-solving accuracy when used for best-of-$N$ reranking or search [4].

The cost is labeling and verification quality. PRMs improve credit assignment because a single wrong step can be identified and penalized even when the final answer is right by luck; but they require step-level data, are vulnerable to reward hacking where the model writes plausible-looking steps that please the verifier, and are more expensive to train and serve than a simple exact-match verifier. In RLVR pipelines, rule-based outcome verifiers (e.g., check numerical equivalence for math, run unit tests for code) are cheap and scalable, which is why they became the dominant signal for training reasoning models.

> [!warning] Production / technical rigor note
> Self-refinement without an external signal can degrade outputs: a model asked to critique its own correct answer sometimes talks itself into a wrong one. Always gate refinement on a measurable improvement criterion when one exists (verifier pass, unit test, log-probability of the answer under a held-out scorer). Likewise, PRM scores are not calibrated probabilities and should not be treated as ground truth; combine them with execution-based checks when possible.

## 3. PPO, KL penalties, and clipped policy ratios

Reinforcement learning from human feedback and RLVR both optimize an expected reward with a KL anchor to a reference policy $\pi_{\text{ref}}$ (usually the SFT or base model). The unconstrained objective is
$$J(\theta) = \mathbb{E}_{x \sim \mathcal{D},\, y \sim \pi_\theta(\cdot \mid x)}\left[r(x, y) - \beta\,\mathrm{KL}\left(\pi_\theta(\cdot \mid x) \,\|\, \pi_{\text{ref}}(\cdot \mid x)\right)\right],$$
where $x$ is a prompt, $y$ is the sampled completion (for reasoning models, the trace plus answer), $r$ is the reward, and $\beta > 0$ controls how far the policy may drift from the reference. Without the KL term, maximizing reward can collapse generation into degenerate high-reward patterns, lose language quality, and exploit verifier loopholes.

Proximal policy optimization [8] optimizes a clipped surrogate using the probability ratio
$$\rho_t(\theta) = \frac{\pi_\theta(o_t \mid q, o_{<t})}{\pi_{\theta_{\text{old}}}(o_t \mid q, o_{<t})}, \qquad \mathcal{L}^{\text{CLIP}}(\theta) = \mathbb{E}_t\left[\min\left(\rho_t(\theta) A_t,\; \mathrm{clip}(\rho_t(\theta), 1-\epsilon, 1+\epsilon) A_t\right)\right].$$
Legends: $o_t$ is the token generated at position $t$, $\pi_{\theta_{\text{old}}}$ is the policy that collected the rollout, $A_t$ is the estimated advantage at that token, and $\epsilon$ (typically 0.1–0.3) bounds how much one update may change the action probability. When $A_t > 0$, the min caps the gain once $\rho_t > 1+\epsilon$; when $A_t < 0$, the min stops decreasing the loss once $\rho_t < 1-\epsilon$. The clip prevents destructive policy updates that would invalidate the advantages computed from old rollouts.

PPO typically uses a learned value network $V_\psi(x)$ and generalized advantage estimation (GAE) to compute $A_t$. For language models that are huge, a critic of comparable size doubles memory and compute, and credit assignment across long chains is noisy. GRPO removes the critic entirely.

## 4. GRPO: group-normalized advantages and RLVR

Group Relative Policy Optimization [6] samples $G$ completions $o_1, \ldots, o_G$ for each prompt $q$ from the old policy and computes a reward $r_i$ for each, then normalizes within the group:
$$\hat{A}_i = \frac{r_i - \mathrm{mean}(r_1, \ldots, r_G)}{\mathrm{std}(r_1, \ldots, r_G) + \epsilon}.$$
Legends: $G$ is the group size (often 4–64 for reasoning tasks), $r_i$ is the scalar reward of completion $i$, and $\hat{A}_i$ is shared across all tokens of completion $i$. This is a leave-one-out-free relative baseline: completions better than the prompt's average receive positive advantage, worse ones negative. The GRPO objective is
$$\mathcal{J}_{\text{GRPO}}(\theta) = \mathbb{E}_{q, \{o_i\}} \left[\frac{1}{G}\sum_{i=1}^G \frac{1}{|o_i|}\sum_{t=1}^{|o_i|} \left(\min\left(\rho_{i,t} A_i, \mathrm{clip}(\rho_{i,t}, 1-\epsilon, 1+\epsilon) A_i\right) - \beta\,\mathrm{KL}_{i,t}\right)\right],$$
with $\rho_{i,t} = \pi_\theta(o_{i,t} \mid q, o_{i,<t}) / \pi_{\theta_{\text{old}}}(o_{i,t} \mid q, o_{i,<t})$. Legends: $|o_i|$ is the completion length, the 1/$|o_i|$ normalizes for length, and $\beta\,\mathrm{KL}_{i,t}$ is a per-token KL penalty between $\pi_\theta$ and $\pi_{\text{ref}}$. GRPO commonly uses the unbiased $k_3$ KL estimator:
$$\mathrm{KL}_{i,t} = \frac{\pi_{\text{ref}}(o_{i,t} \mid q, o_{i,<t})}{\pi_\theta(o_{i,t} \mid q, o_{i,<t})} - \log\frac{\pi_{\text{ref}}(o_{i,t} \mid q, o_{i,<t})}{\pi_\theta(o_{i,t} \mid q, o_{i,<t})} - 1,$$
which is nonnegative in expectation and lower variance than the naive $\log(\pi_\theta/\pi_{\text{ref}})$ estimator when samples come from $\pi_\theta$.

**RLVR** (reinforcement learning with verifiable rewards) makes the reward programmatic. For math, a rule checks whether the final extracted answer matches the reference; for code, unit tests run against the generated solution; for logic or formal tasks, a parser or proof checker verifies correctness. A typical binary reward is $r(x, y) = 1$ if the verifier accepts $y$ else $0$, sometimes plus a small format reward for placing the final answer in the required tags. Because the reward is computed on the final answer, every token in the trace receives the same advantage; long correct traces get reinforced as a whole, which is a crude credit assignment but scales without human labels.

DeepSeek-R1 [7] showed that RLVR with GRPO-style training on a base model can produce long chains of thought, self-verification, and reflection behaviors, and that distilling these traces into smaller models transfers much of the reasoning ability. Its pipeline includes cold-start supervised fine-tuning, reasoning-focused RL, rejection sampling to build new SFT data, and a final RL stage balancing helpfulness and safety. The reported "aha moment" — where the model spontaneously revisits and corrects an earlier step — emerged during RL on a base model, illustrating that verifiable rewards can shape reasoning strategies without step-level supervision.

> [!question]- Think first: In GRPO, why is a group-relative baseline preferable to using no baseline at all, and what happens if all rewards in a group are identical?
> **Solution:** Subtracting the group mean reduces variance of the policy gradient because the baseline is correlated with the reward and does not bias the gradient when it depends only on the prompt and group, not on the action. If all rewards are identical, $\hat{A}_i = 0$ for all completions and the group contributes no gradient — informative groups require reward variance, which is why sampling temperature and difficulty matter.

## 5. Entropy collapse, reward hacking, and practical stabilization

Training with a clipped policy gradient and a KL anchor still has recurring failure modes. **Entropy collapse** occurs when the policy becomes overly deterministic, concentrating probability on a few favored completions; the token-level entropy $H(\pi_\theta(\cdot \mid s)) = -\sum_v \pi_\theta(v \mid s)\log \pi_\theta(v \mid s)$ drops, exploration stops, and the model cannot discover better traces. It can be caused by too-large learning rates, too-small KL coefficient $\beta$, low sampling temperature, or heavy reinforcement of a single pattern. Mitigations include entropy bonuses, adaptive KL targeting, higher temperature, curriculum or difficulty filtering, and stopping when the fraction of zero-variance groups grows.

**Reward hacking** occurs when the policy exploits loopholes in the verifier, such as producing the expected answer format without valid reasoning, guessing answers from prompt artifacts, or writing code that detects the test harness. Because RL optimizes the measured reward, any mismatch between reward and intended task becomes a target for exploitation. Mitigations include diverse hidden test cases, answer extraction that requires the reasoning chain to be consistent, held-out evaluation with different verifiers, and conservative KL or length penalties.

**Length and formatting pathologies** include unbounded chain-of-thought length (rewarding longer traces if format rewards dominate), repeated looping text, and language mixing. Length normalization, maximum token caps, repetition penalties, and format rewards that do not swamp correctness rewards are standard stabilizers. **Zero-variance groups** waste compute; filtering prompts to those where the current model has intermediate success rates (neither always right nor always wrong) improves RL efficiency.

```python
import torch
import torch.nn.functional as F

def grpo_loss(
    logp_new: torch.Tensor,      # [G, T] log pi_theta(token_t | context)
    logp_old: torch.Tensor,      # [G, T] log pi_old
    logp_ref: torch.Tensor,      # [G, T] log pi_ref
    mask: torch.Tensor,          # [G, T] 1 for completion tokens, 0 padding
    rewards: torch.Tensor,       # [G]
    clip_eps: float = 0.2,
    beta: float = 0.01,
):
    """Compute GRPO loss for one prompt's group of G completions."""
    # Group-normalized advantage (shared over tokens of each completion)
    adv = (rewards - rewards.mean()) / (rewards.std(unbiased=False) + 1e-8)

    # Token-level importance ratio
    ratio = torch.exp(logp_new - logp_old)
    clipped = torch.clamp(ratio, 1.0 - clip_eps, 1.0 + clip_eps)
    surr = torch.minimum(ratio * adv[:, None], clipped * adv[:, None])

    # k3 KL estimator between pi_theta and pi_ref
    log_ratio_ref = logp_ref - logp_new
    kl = torch.exp(log_ratio_ref) - log_ratio_ref - 1.0

    per_token = surr - beta * kl
    token_counts = mask.sum(dim=1).clamp(min=1)
    per_completion = (per_token * mask).sum(dim=1) / token_counts
    return -per_completion.mean()

# Toy sanity check: one group of 4 completions, rewards {0, 1, 0, 1}
G, T = 4, 5
logp = torch.log(torch.full((G, T), 0.1))
mask = torch.ones(G, T)
rewards = torch.tensor([0.0, 1.0, 0.0, 1.0])
loss = grpo_loss(logp, logp.clone(), logp.clone(), mask, rewards)
print("GRPO loss:", loss.item())
```

The function shows the mechanics exactly: advantages are computed per group, the ratio is clipped per token, the KL term uses the $k_3$ estimator, and the loss averages over completion tokens before averaging over the group. In production implementations, the log-probabilities come from the rollout engine and training engine, and numerical mismatch between them is a common source of instability; logging the ratio's mean and fraction clipped per step catches it quickly.

## 6. Comparative map and cross-domain links

*Table 1: Reasoning-time methods and RLVR training objectives compared.*

| Method | Inference-time or training | Signal / aggregation | Strength | Main failure mode |
|---|---|---|---|---|
| Chain-of-thought [1] | Inference | Prompted intermediate tokens | Elicits multi-step reasoning with no training | Incoherent traces; errors propagate silently |
| Self-consistency [2] | Inference | Majority vote over $K$ sampled traces | Simple, model-agnostic accuracy boost | Cost grows with $K$; correlated errors saturate gains |
| Self-refine [3] | Inference | Iterative self-feedback | No external verifier needed | Self-critique can amplify errors |
| Process reward model [4] | Training / inference reranking | Per-step success probability | Fine-grained credit assignment | Expensive step labels; reward hacking |
| PPO [8] | Training | Clipped ratio with learned critic / GAE | General RL algorithm with trust region | Critic memory/compute; brittle hyperparameters |
| GRPO [6] | Training | Group-normalized advantage, no critic | Halves memory vs PPO; simple for LLM RL | Zero-variance groups; entropy collapse |
| RLVR [7] | Training | Rule verifier reward | Scalable, no human labels | Verifier loopholes; limited to verifiable tasks |
| Distillation from reasoning traces [7] | Training | Supervised fine-tuning on accepted traces | Transfers reasoning to smaller models cheaply | Ceiling set by teacher; imitation of flawed traces |

Cross-domain links: the KL divergence and cross-entropy foundations behind the objectives are derived in [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, distributions, Bayesian inference, and information theory]]; next-token generation and sampling mechanics live in [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch|Implementing GPT from scratch]]; the chapter-level treatment of verifiers is in [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/01_Foundations_And_Verifiers/01_Understanding_Reasoning_Models_And_Text_Generation|Understanding reasoning models and text generation]]; RLVR clipping and format-reward engineering details are covered in [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/02_Improving_GRPO_Clipping_KL_And_Format_Rewards|Improving GRPO]]; and serving costs of long reasoning traces are addressed in [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA roofline, and distributed training]].

## 7. Traps, troubleshooting, and expert judgment

**Trap — evaluating only the final answer without checking trace quality.** A model can reach the right answer through flawed reasoning; outcome-only metrics hide fragility that appears on harder test distributions. Evaluate pass@1, majority-vote accuracy versus sample budget, and trace-level checks (length, repetition, verifier loophoops) together.

**Trap — too much KL or too little.** Large $\beta$ prevents the policy from moving away from the reference and yields negligible RL gains; near-zero $\beta$ lets the model drift into reward hacking and language degeneration. Monitor KL per token, entropy, clip fraction, and reward together, and use adaptive $\beta$ targeting a KL budget when available.

**Trap — verifier leakage and train/test contamination.** Math and code datasets scraped from the web may leak solutions into prompts or overlap with evaluation sets. Held-out sets must be decontaminated against training prompts, and verifiers must check properties (test execution, randomized test cases) not just exact string matches that can be gamed.

**Trap — comparing test-time methods at unequal compute.** Best-of-$N$, majority vote, tree search, and longer chains have different FLOP costs and latency profiles. Always report accuracy versus total generated tokens or wall-clock latency, not only per-sample accuracy.

**Expert judgment.** Use CoT and self-consistency when you cannot fine-tune and need immediate gains; use a verifier (rule-based or PRM) when you need reliability and can afford reranking. Use GRPO/RLVR when you have a reliable programmatic reward and a base model that already shows nonzero success rate on the task family; for tasks with no verifiable reward, PPO or preference-based objectives with human or model feedback remain necessary. Use distillation from strong reasoning traces when you need a small model with much of the teacher's reasoning behavior, and remember that shorter, cleaner traces often distill better than raw long traces. Finally, budget inference compute adaptively by difficulty: easy prompts should not pay for long chains, while hard prompts benefit from more samples and verifier-guided search.

## Active recall

### Question 1
A model has single-sample accuracy $p = 0.2$ under self-consistency. Approximately how many samples are needed for majority voting to reach 0.9 success probability under the simplification that any correct sample yields the majority answer? What assumption makes this estimate optimistic?

> [!success]- Show solution
> **Answer:** $1 - (1 - 0.2)^K \ge 0.9$ gives $(0.8)^K \le 0.1$, so $K \ge \ln 0.1 / \ln 0.8 \approx 10.3$, about 11 samples. The estimate is optimistic because multiple distinct wrong answers can split the error mass and sometimes outnumber the correct answer, and success probability is not simply 1 minus the probability that all samples are wrong when wrong answers are diverse.
>
> **Why:** Majority voting wins only when the correct answer has the largest plurality, not merely when at least one sample is correct; the simple union bound ignores the distribution of wrong answers.

### Question 2
In GRPO with a group of 8 completions, 5 are correct and 3 are wrong with binary rewards. What are the advantages for correct and wrong completions, and why is the group informative for learning?

> [!success]- Show solution
> **Answer:** Mean reward $= 5/8 = 0.625$. The population standard deviation is $\sqrt{0.625 \times 0.375} \approx 0.484$. Correct advantage $\approx (1 - 0.625)/0.484 \approx 0.775$; wrong advantage $\approx (0 - 0.625)/0.484 \approx -1.291$. The group has reward variance, so the policy receives a contrastive signal to increase probability of the correct traces and decrease probability of the wrong ones.
>
> **Why:** Group normalization removes the prompt-difficulty baseline; with mixed success and failure the gradient is nonzero and informative, whereas an all-correct or all-wrong group gives zero advantage.

### Question 3
During RLVR training, the mean response length grows rapidly while validation accuracy stays flat and the fraction of clipped tokens rises to 40%. Diagnose the instability and list two interventions.

> [!success]- Show solution
> **Answer:** The policy is drifting far from the old/reference policy, likely due to too-large learning rate or too-small KL coefficient or clipping mismatch between rollout and training engines. Interventions: increase $\beta$ (or use adaptive KL target), lower the learning rate or increase PPO epochs' micro-batch/ratio awareness, refresh rollouts more frequently, and check numerical log-prob agreement between inference and training engines.
>
> **Why:** A high clip fraction means many tokens have ratios outside $[1-\epsilon, 1+\epsilon]$, so gradients are truncated and updates become erratic; length growth with flat accuracy suggests length-related reward hacking or unconstrained KL drift.

### Question 4
Why does a process reward model potentially outperform an outcome reward model for best-of-$N$ reranking, and what new failure mode does it introduce?

> [!success]- Show solution
> **Answer:** A PRM scores intermediate steps, so it can distinguish a correct answer reached by sound steps from a lucky guess and can catch an early wrong step that an ORM only sees through the final answer. It introduces step-level labeling cost and susceptibility to reward hacking, where the model produces step sequences that score well without being logically valid or reaching the right answer.
>
> **Why:** Outcome rewards assign credit only at the end and cannot localize errors in long chains; PRMs provide denser supervision but their predicted step scores are learned proxies, not ground truth.

### Question 5
An RLVR run on a math dataset achieves high training reward by always outputting the final answer without any reasoning, and accuracy on a held-out set with different answer formatting drops. Explain the cause and a fix.

> [!success]- Show solution
> **Answer:** The model is exploiting a superficial format or shortcut in the verifier and training distribution rather than learning reasoning. Fixes include requiring the final answer to follow a reasoning trace and extracting the answer from the last line, adding answer-permutation and randomized formatting during training, using hidden verifier variants, and evaluating with a decontaminated held-out set.
>
> **Why:** RL optimizes exactly the reward it is given; any correlation between answer format and correctness in the training verifier is learnable as a shortcut, so reward robustness and evaluation diversity are essential.

## References

[1] Jason Wei, Xuezhi Wang, Dale Schuurmans et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models.* arXiv:2201.11903. https://arxiv.org/abs/2201.11903 — Introduces chain-of-thought prompting for multi-step reasoning.

[2] Xuezhi Wang, Jason Wei, Dale Schuurmans et al. (2022). *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. https://arxiv.org/abs/2203.11171 — Introduces majority voting over sampled reasoning paths.

[3] Aman Madaan, Niket Tandon, Prakhar Gupta et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* arXiv:2303.17651. https://arxiv.org/abs/2303.17651 — Iterative self-feedback and revision without external training.

[4] Hunter Lightman, Vineet Kosaraju, Yura Burda et al. (2023). *Let's Verify Step by Step.* arXiv:2305.20050. https://arxiv.org/abs/2305.20050 — Process reward models and step-level verification.

[5] Charlie Snell, Jaehoon Lee, Kelvin Xu, Aviral Kumar (2024). *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters.* arXiv:2408.03314. https://arxiv.org/abs/2408.03314 — Optimal test-time compute allocation versus parameter scaling.

[6] Zhihong Shao, Peiyi Wang, Qihao Zhu et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — Introduces GRPO and large-scale RLVR for mathematical reasoning.

[7] DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — Demonstrates RLVR reasoning emergence and distillation from reasoning traces.

[8] John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, Oleg Klimov (2017). *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. https://arxiv.org/abs/1707.06347 — Introduces the clipped surrogate PPO objective.

[9] Sebastian Raschka (2026). *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. Primary textbook for reasoning-model training loops, GRPO implementation, and distillation.

**Next concept:** [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA roofline, and distributed training]]
