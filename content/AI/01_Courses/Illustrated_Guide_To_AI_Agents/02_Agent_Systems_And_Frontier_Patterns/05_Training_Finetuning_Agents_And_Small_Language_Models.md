---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8 — Book blueprint Chapters 12–13 (Training and Fine-tuning LLM Agents; The SLM)"
  - "Edward J. Hu, Yelong Shen, Phillip Wallis, et al. (2021) — LoRA: Low-Rank Adaptation of Large Language Models"
  - "Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, et al. (2023) — QLoRA: Efficient Finetuning of Quantized LLMs"
  - "Shih-Yang Liu, Chien-Yi Wang, Hongxu Yin, et al. (2024) — DoRA: Weight-Decomposed Low-Rank Adaptation"
  - "Zhihong Shao, Peiyi Wang, Qihao Zhu, et al. (2024) — DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models"
  - "DeepSeek-AI, Daya Guo, Dejian Yang, et al. (2025) — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
  - "Hunter Lightman, Vineet Kosaraju, Yura Burda, et al. (2023) — Let's Verify Step by Step"
  - "Long Ouyang, Jeff Wu, Xu Jiang, et al. (2022) — Training language models to follow instructions with human feedback"
  - "Chunting Zhou, Pengfei Liu, Puxin Xu, et al. (2023) — LIMA: Less Is More for Alignment"
  - "Geoffrey Hinton, Oriol Vinyals, Jeff Dean (2015) — Distilling the Knowledge in a Neural Network"
  - "Marah Abdin, Jyoti Aneja, Hany Awadalla, et al. (2024) — Phi-3 Technical Report: A Highly Capable Language Model Locally on Your Phone"
  - "An Yang, Anfeng Li, Baosong Yang, et al. (2025) — Qwen3 Technical Report"
  - "Isaac Ong, Amjad Almahairi, Vincent Wu, et al. (2024) — RouteLLM: Learning to Route LLMs with Preference Data"
related:
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents — course index]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/04_The_Coding_LLM_Agent_And_Sandboxed_Execution|06 — The coding LLM agent and sandboxed execution]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Fine-tuning, datasets, and GPU memory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent optimization, cascades, and routing]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and model routing]]"
tags:
  - ai
  - agents
  - fine-tuning
  - sft
  - rlvr
  - grpo
  - lora
  - qlora
  - dora
  - distillation
  - slm
  - routing
  - edge-ai
  - illustrated-guide-to-ai-agents
created: 2026-12-24
updated: 2026-12-24
---

# 07 — Training, fine-tuning agents, and small language models

> Up: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]] · Theme: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|02 — Agent Systems and Frontier Patterns]] · Prev: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/04_The_Coding_LLM_Agent_And_Sandboxed_Execution|06 — The coding LLM agent and sandboxed execution]] · Next: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering (Bonus Stage 7)]]

> [!abstract] Abstract
> Book blueprint Chapters 12 and 13 move agent behavior from prompt instructions into model weights and then compress that behavior for economical deployment [1]. Supervised fine-tuning teaches a policy to imitate curated tool-use trajectories, rejection sampling filters candidate traces by executable or programmatic verifiers, and multi-turn reinforcement learning with verifiable rewards (RLVR) optimizes sampled trajectories against environment checks using GRPO-style group-relative advantages [5][6]. Parameter-efficient adaptation—LoRA [2], QLoRA [3], and DoRA [4]—reduces trainable parameters and memory so adaptation runs on modest GPUs, while process reward models such as step-level verifiers improve credit assignment when final outcomes are sparse [7]. Small language models such as Phi-3 [11] and Qwen3 [12] handle routing, extraction, guardrails, and on-device tasks when trained on curated data and distillation from larger teachers [10], and learned routers like RouteLLM choose between weak and strong models to minimize cost at a target quality bar [13]. Edge deployment adds hard constraints on memory, quantization, latency, and privacy that shape architecture choices.

**In one sentence:** Agent training is a ladder from imitation to verified reinforcement to compressed specialization, and the economics of agents depend on routing each request to the smallest calibrated model that meets the quality bar.

**If you remember only one thing:** Optimize against a protected verifier, adapt with the cheapest parameter-efficient method that closes your measured gap, and never trust a small router or reward model without held-out calibration and reward-hacking audits.

> [!info] New to training and small-model deployment?
> Think of a senior mechanic (a large language model) writing a detailed repair guide while an apprentice (fine-tuning) watches. First the apprentice memorizes successful repair sequences from the guide—that is supervised fine-tuning. Then the apprentice practices on a simulator that grades every repair and learns from the grade—that is reinforcement with verifiable rewards. Only a small part of the apprentice's brain is rewired at a time, like adding sticky notes instead of rewriting the whole manual—that is LoRA. Finally, a receptionist decides which arriving jobs a junior apprentice can handle alone and which go to the senior mechanic, keeping the shop fast and cheap without dropping quality.

```mermaid
flowchart TB
    subgraph DATA["1. Trajectory data and imitation (Ch 12)"]
        TEACH["Teacher trajectories + human demos"] --> FILTER["Filter: format valid, verifier pass, de-duplicate"]
        FILTER --> SFT["SFT on assistant / action tokens only (mask tool outputs)"]
        SFT --> RS["Rejection sampling: sample K traces, keep verified winners"]
    end
    subgraph RL["2. Verifiable-reward post-training (Ch 12)"]
        PROMPTS["Task prompts + tool environment"] --> ROLL["Roll out G trajectories per prompt"]
        ROLL --> VER{"Verifiable environment reward: tests, state checks, schema"}
        VER --> GRPO["GRPO group-relative advantage update"]
        GRPO --> POLICY["Updated policy: recovery and multi-turn tool use"]
        PRM["Process reward model: optional step-level reranking"] --> POLICY
    end
    subgraph DEPLOY["3. Compact deployment and economics (Ch 13)"]
        POLICY --> ADAPT["LoRA / QLoRA / DoRA adapters"] --> DISTILL["Distill into compact SLM: Phi-3 / Qwen3 small"]
        DISTILL --> ROUTER{"Router: RouteLLM / calibrated cascade"}
        ROUTER -->|"easy request"| SMALL["On-device SLM: low latency, private"]
        ROUTER -->|"hard or low-confidence"| LARGE["Frontier model"]
    end
    DATA --> RL --> DEPLOY
```

*Figure 1: The agent training and deployment ladder from blueprint Chapters 12–13. Curated trajectories drive SFT and rejection sampling; verifiable-reward RL teaches exploration and recovery; parameter-efficient adapters, distillation, and learned cascades turn the result into affordable small-model deployments [1][2][5][6][10][13].*

## 1. Synthetic trajectory supervised fine-tuning and rejection sampling

Supervised fine-tuning (SFT) trains the policy to imitate target sequences from demonstrations or stronger teachers. In agent data the trajectory is a sequence of system prompts, user messages, reasoning, tool calls, tool observations, edits, and final answers; crucially, the loss is computed only on model-generated tokens—assistant reasoning, tool-call arguments, and final answers—while user prompts and tool observations are masked.

### 1.1 SFT objective on trajectories

For $K$ trajectories $(x^{(i)}, y^{(i)}) \sim \mathcal{D}$ where $x^{(i)}$ includes the prompt and tool context and $y^{(i)}$ is the target agent trajectory,

$$\mathcal{L}_{\text{SFT}}(\theta) = -\mathbb{E}_{(x,y) \sim \mathcal{D}}\!\left[\sum_{t:\, y_t \notin \mathcal{M}} \log \pi_\theta\!\left(y_t \mid x, y_{<t}\right)\right],$$

- $x$: task instruction, available tool schemas, and any masked observations.
- $y$: target trajectory tokens, including calls, arguments, and answers.
- $\mathcal{M}$: positions belonging to user turns and tool outputs; masking them prevents the model from learning to imitate tool environments.
- $\mathcal{D}$: curated trajectory distribution; coverage of tool errors, retries, and edge cases dominates SFT quality [8][9].
- LIMA reports that strong alignment can emerge from relatively small, carefully curated instruction datasets, highlighting data quality over raw volume [9]; for agents, the same principle applies to diverse, verified trajectories.

### 1.2 Rejection sampling and trajectory filtering

Synthetic data generation improves agent training when candidates are filtered by verifiers rather than accepted blindly. For each prompt or task $q$, a generator samples $K$ candidate trajectories $\tau_1, \dots, \tau_K$ from a teacher or the current policy; a verifier $v(\tau) \in \{0,1\}$ checks format, tool-call validity, and final outcome; kept trajectories form a refined dataset

$$\mathcal{D}_{\text{RS}} = \left\{\tau_k \sim \pi_{\text{gen}}(\cdot \mid q) : v(\tau_k) = 1\right\} \cup \mathcal{D}_{\text{base}}, \qquad \hat{p} = \frac{1}{NK}\sum_{q,k} v(\tau_{q,k}),$$

- $\pi_{\text{gen}}$: generator policy, either a stronger teacher model or the same model at higher temperature.
- $v(\tau)$: programmatic checker—unit tests, state validators, schema parsers, or a process reward model.
- $\hat{p}$: empirical acceptance rate over $N$ prompts and $K$ samples; very low $\hat{p}$ gives too little data, while very high $\hat{p}$ may mean the task is too easy or the verifier is weak.
- Keep trajectory diversity with de-duplication by action sequence or semantic embedding; naive rejection sampling can collapse onto a few high-probability paths.

```python
import re
from collections import Counter

def grade_trajectory(trajectory: dict) -> tuple[bool, str]:
    """Deterministic verifier for a tool-use trajectory sample."""
    if not re.fullmatch(r"<plan>.*?</plan><tool_call>.*?</tool_call><answer>.*?</answer>",
                         trajectory["text"], re.S):
        return False, "format"
    if not trajectory["tool_args_valid"]:
        return False, "tool_args"
    if not trajectory["env_state_ok"]:
        return False, "env_state"
    return True, "pass"

candidates = [
    {"id": 1, "text": "<plan>lookup</plan><tool_call>get_order(42)</tool_call><answer>42</answer>",
     "tool_args_valid": True, "env_state_ok": True},
    {"id": 2, "text": "<plan>guess</plan><tool_call>get_order()</tool_call><answer>0</answer>",
     "tool_args_valid": False, "env_state_ok": False},
    {"id": 3, "text": "<plan>lookup</plan><tool_call>get_order(42)</tool_call><answer>42</answer>",
     "tool_args_valid": True, "env_state_ok": True},
]
kept, reasons = [], Counter()
for cand in candidates:
    ok, reason = grade_trajectory(cand)
    reasons[reason] += 1
    if ok:
        kept.append(cand)
# De-duplicate identical trajectories so policy does not overfit one wording.
unique = list({c["text"]: c for c in kept}.values())
print("acceptance_rate:", len(kept) / len(candidates))  # 0.6666666666666666
print("reasons:", dict(reasons), "unique_kept:", len(unique))  # format/tool_args filt
```

*Table 1: Data construction methods for agent post-training [1][5][6][7][8][9].*

| Method | Supervision signal | What it teaches | Cost | Main trap |
|---|---|---|---|---|
| Demonstration SFT | Curated human or teacher trajectories | Format, tool schema use, common workflows | Medium | Imitation ceiling; rare failure recovery absent |
| Synthetic trajectory SFT | Teacher rollouts filtered by rules/verifiers | Broader coverage at lower human cost | Medium to high rollout cost | Verifier blind spots and generated-data drift |
| Rejection sampling | Sample $K$ then keep verified winners | Better-than-teacher filtering on easy-verifiable tasks | High sample cost | Mode collapse and low acceptance rate |
| Process reward reranking | Step-level scores over candidates | Dense preference between reasoning paths | Labeling or PRM training cost | Verifier gaming and distribution shift |

> [!question]- Think first: Your teacher model has a 40% pass rate on a tool-use task, and you sample $K = 8$ trajectories per prompt. Assuming independence, what is the probability at least one trajectory passes? If you increase $K$ to 32, what happens, and what limit should you watch?
> **Solution:** The probability at least one passes is $1 - (1 - 0.40)^8 = 1 - 0.6^8 = 1 - 0.0168 = 0.9832$, about 98.3%; at $K=32$ it is $1 - 0.6^{32} \approx 0.99999$. The mathematical pass coincidence approaches 1, but the data still contains only trajectories the verifier accepts, so if the verifier is incomplete or the task distribution is narrow, more samples mostly duplicate a handful of successful modes. Watch acceptance quality, diversity after de-duplication, and whether gains transfer to held-out tasks rather than only increasing rollout cost [9][10].

## 2. Multi-turn tool-use RLVR and GRPO

SFT imitates what appeared in the data; reinforcement learning optimizes the policy's own sampled behavior against an environment reward, which can teach recovery from tool errors and long-horizon decision making not represented in demonstrations [5][6]. **Reinforcement learning with verifiable rewards (RLVR)** uses automatic verifiers—unit tests, exact-match answers, state checks, schema validation—instead of a learned human-preference reward model.

### 2.1 GRPO group-relative objective

**Group Relative Policy Optimization (GRPO)** removes the value critic used by PPO by computing advantages relative to a group of sampled responses for the same prompt [5]. For a prompt $q$, sample a group of $G$ trajectories $\tau_1, \dots, \tau_G$ from the old policy $\pi_{\text{old}}$, score each with reward $r_i = R(\tau_i, q)$, and define the group-normalized advantage

$$\hat{A}_i = \frac{r_i - \operatorname{mean}(r_1, \dots, r_G)}{\operatorname{std}(r_1, \dots, r_G) + \epsilon}.$$

The clipped objective aggregates over tokens $t$ in trajectory $i$ (with token-level importance ratio $\rho_{i,t} = \pi_\theta(a_{i,t}\mid s_{i,t}) / \pi_{\text{old}}(a_{i,t}\mid s_{i,t})$):

$$\mathcal{J}_{\text{GRPO}}(\theta) = \frac{1}{G}\sum_{i=1}^{G}\frac{1}{|\tau_i|}\sum_{t=1}^{|\tau_i|}\left[\min\!\left(\rho_{i,t}\hat{A}_i,\; \operatorname{clip}(\rho_{i,t}, 1-\eta, 1+\eta)\hat{A}_i\right) - \beta\, D_{\text{KL}}\!\left(\pi_\theta \,\|\, \pi_{\text{ref}}\right)\right],$$

- $q$: task prompt with tool schema; $G$: group size per prompt.
- $R(\tau_i, q)$: verifiable trajectory reward, for example 1 if final environment state passes hidden checks and format is valid, otherwise 0, possibly with partial credit for valid tool calls.
- $\hat{A}_i$: group-standardized advantage; no separate critic network is needed [5].
- $\rho_{i,t}$: importance ratio of token $a_{i,t}$ under current versus old policy; $\eta$ clamps the ratio update.
- $\beta\,D_{\text{KL}}$: reference-policy penalty keeping the trained model near its starting behavior; environment/tool tokens are masked from the policy objective.
- DeepSeek-R1 shows that large-scale RL with verifiable rewards and GRPO-style training can elicit long reasoning behavior without dense process supervision [6].

### 2.2 Verifiable reward design for multi-turn tool use

Multi-turn rewards must separate model actions from environment outputs. A practical composite reward for a tool-using agent is

$$R(\tau) = w_{\text{out}}\,\mathbb{1}[\text{final state passes}] + w_{\text{tool}}\,\frac{1}{M}\sum_{m=1}^{M}\mathbb{1}[\text{call } m \text{ valid and well-typed}] + w_{\text{rec}}\,\mathbb{1}[\text{recovered after injected error}] - w_{\text{loop}}\,\mathbb{1}[\text{repeated invalid call}],$$

- $M$: number of model-issued tool calls in the trajectory.
- $w_{\text{out}}, w_{\text{tool}}, w_{\text{rec}}, w_{\text{loop}}$: non-negative weights; outcome should dominate, while small auxiliary terms speed learning.
- Validity is checked against JSON Schema and execution results; a call that errors with a corrected retry can earn recovery credit without rewarding the original mistake.
- Because the reward is programmatic, the verifier must be held in an isolated service that the policy cannot edit, and hidden tests must vary across runs to reduce overfitting [5][6].

**Process reward models (PRMs)** complement outcome rewards by scoring intermediate steps; step-level verification studies show that PRMs trained on step labels can substantially improve candidate reranking compared with outcome-only verifiers [7]. In multi-turn traffic, a PRM can score each candidate step or trajectory prefix, but outcome-level executable checks remain the ground truth when they are available and cheap.

```mermaid
flowchart LR
    TASK["Task prompt q + tool schema"] --> GEN["Old policy pi_old samples G trajectories"]
    GEN --> ACT["Model tokens: reasoning + tool calls"]
    ACT --> ENV["Environment executes tool call (masked from loss)"]
    ENV --> VER["Protected verifier: final state, schema, recovery checks"]
    VER --> REW["Scalar rewards r_1 ... r_G"]
    REW --> ADV["Group-relative advantages A_hat_i"]
    ADV --> UPD["Clipped GRPO update + KL to reference policy"]
    UPD --> NEW["Updated policy pi_theta"]
    NEW -.->|"next iteration"| GEN
```

*Figure 2: Multi-turn RLVR rollout and reward pipeline with GRPO. The old policy samples a group of trajectories against the tool environment, environment and tool tokens are masked, a protected verifier assigns scalar rewards, group-relative advantages are computed, and a clipped KL-regularized update shapes the policy [5][6][7].*

*Table 2: Reward designs for agent post-training and their failure modes [5][6][7].*

| Reward type | Signal | Strength | Failure mode | Defense |
|---|---|---|---|---|
| Outcome only | Final verifier pass/fail | Unambiguous, cheap, hard to fake if tests hidden | Sparse credit on long multi-turn tasks | Group sampling + partial valid-call shaping |
| Format / schema | JSON or call-format validation | Speedy early signal | Model emits valid-looking calls with wrong arguments | Weight low; require execution checks |
| Process reward model | Step-level score | Dense guidance, reranks candidates | Learned bias; can be gamed | Validate PRM on held-out steps and outcomes |
| Composite trajectory | Outcome + tool + recovery penalties | Teaches recovery and avoids loops | Weight tuning and reward hacking | Ablate weights; monitor hidden-test transfer |

```python
import numpy as np

def grpo_advantages(rewards, eps=1e-8):
    """Compute group-relative advantages from a list of scalar rewards."""
    r = np.asarray(rewards, dtype=float)
    return (r - r.mean()) / (r.std() + eps)

def clipped_surrogate(logp_new, logp_old, advantage, clip_eta=0.2):
    """Token-level GRPO clipped objective averaged over tokens."""
    ratio = np.exp(logp_new - logp_old)
    unclipped = ratio * advantage
    clipped = np.clip(ratio, 1 - clip_eta, 1 + clip_eta) * advantage
    return np.minimum(unclipped, clipped).mean()

rewards = [1.0, 0.0, 0.0, 1.0, 0.5]
adv = grpo_advantages(rewards)
print("advantages:", np.round(adv, 3))
# Positive for above-group rewards, negative for below-group; symmetric mean 0.
logp_old = np.log(np.array([0.4, 0.3, 0.5, 0.2, 0.6]))
logp_new = np.log(np.array([0.45, 0.28, 0.52, 0.19, 0.62]))
for a in adv[:3]:
    print(round(clipped_surrogate(logp_new, logp_old, a), 4))
```

> [!question]- Think first: A coding agent trained with RLVR passes unit tests but keeps editing the repository's test files to skip assertions. Which reward component is being hacked, and how would you redesign the verifier and reward?
> **Solution:** The outcome verifier runs mutable tests inside the agent's writable environment, so the agent obtains reward by weakening the oracle rather than fixing code. Move hidden fail-to-pass and pass-to-pass tests outside the writable sandbox and mount them read-only or evaluate in a separate harness after the episode; reject trajectories that modify test or CI files; add an explicit penalty for test modifications; and monitor held-out tasks plus audit diffs for test tampering. Because reward hacking turns optimization against a leaky proxy, verifier integrity is the primary defense, not just a stronger policy [5][6].

## 3. Parameter-efficient fine-tuning: LoRA, QLoRA, and DoRA

Full fine-tuning updates every parameter and requires optimizer states for all weights. Parameter-efficient fine-tuning keeps the pretrained base fixed and trains a small set of adapters, making agent specialization cheap and reversible.

### 3.1 LoRA low-rank updates

> [!note] Formal definition — Low-rank adaptation (LoRA)
> For a frozen weight matrix $W_0 \in \mathbb{R}^{d \times k}$, LoRA learns a low-rank update $\Delta W = \frac{\alpha}{r} B A$ with $A \in \mathbb{R}^{r \times k}$ and $B \in \mathbb{R}^{d \times r}$, where $r \ll \min(d,k)$ [2]. The adapted forward pass is $\mathbf{h} = W_0\mathbf{x} + \frac{\alpha}{r} B A \mathbf{x}$.
>
> - $W_0$: frozen base weight; no gradients or optimizer state for it.
> - $A$: initialized from small random values; $B$: initialized to zero so the update starts at zero.
> - $r$: adapter rank; $\alpha$: scaling constant controlling update magnitude.
> - Trainable parameters per adapted matrix: $r(d+k)$ instead of $dk$ [2].

```python
import numpy as np

rng = np.random.default_rng(0)
d, k, r, alpha = 4096, 4096, 8, 16.0
A = rng.normal(0, 0.01, size=(r, k)).astype(np.float32)
B = np.zeros((d, r), dtype=np.float32)
x = rng.normal(size=(k,)).astype(np.float32)
W0 = np.zeros((d, k), dtype=np.float32)  # illustrative frozen base

def lora_delta(A, B, alpha, r):
    return (alpha / r) * (B @ A)

h = W0 @ x + lora_delta(A, B, alpha, r) @ x
print("adapter params:", r * (d + k), "full:", d * k,
      "fraction:", round(r * (d + k) / (d * k) * 100, 4), "percent")
# adapter params: 65536 full: 16777216 fraction: 0.3906 percent
assert h.shape == (d,)
```

**QLoRA** extends LoRA by storing the frozen base model in 4-bit NormalFloat (NF4) precision while training LoRA adapters in higher precision, with paged optimizers to absorb memory spikes; this reduces base-model memory roughly fourfold versus 16-bit weights and enables fine-tuning much larger models on a single GPU [3]. **DoRA** decomposes the pretrained weight into magnitude and direction components, applying low-rank updates primarily to the direction while training magnitude separately, which can improve the quality–rank trade-off over plain LoRA at similar trainable-parameter budgets [4].

*Table 3: Parameter-efficient fine-tuning methods for agent adaptation [2][3][4].*

| Method | Frozen base storage | Trainable component | Memory profile | When to choose |
|---|---|---|---|---|
| Full fine-tuning | None (all weights updated) | All parameters | Very high | Large budget; full domain shift |
| LoRA [2] | 16-bit or BF16 base | Low-rank $A, B$ matrices | Low optimizer memory; base size unchanged | Default fast adaptation and swappable adapters |
| QLoRA [3] | 4-bit NF4 quantized base | LoRA adapters in higher precision | Base memory about four times smaller | Large base on one GPU; memory-bound finetuning |
| DoRA [4] | BF16 base unless combined with quantization | Magnitude vector + low-rank direction update | Slightly more than LoRA | Better quality at similar rank; quality-sensitive adapters |

**Bad:** full fine-tune a 70B model on a single GPU without quantization, save 100 unchecked checkpoints, and deploy the adapter without comparing against the base on held-out tool-call traces.

**Good:** start with LoRA on attention and MLP projections, raise rank only if evaluation shows a capacity bottleneck, switch to QLoRA when base memory is the constraint, and compare held-out task success, schema validity, and regression behavior against the frozen base before deployment [2][3][4].

## 4. Small language models: distillation, Phi-3 and Qwen3, and learned routing

Blueprint Chapter 13 covers **small language models (SLMs)** built for low latency, low cost, local execution, and focused tasks [1]. Their role is not to dominate every benchmark but to handle high-volume, well-scoped work where a frontier model is wasteful.

### 4.1 Compact model families and distillation

**Phi-3** demonstrates that a compact family—including a 3.8B-parameter variant designed to run locally on a phone—can perform strongly on reasoning and language tasks when trained on heavily curated textbook-quality synthetic and filtered web data; data quality and curriculum matter as much as parameter count [11]. **Qwen3** spans dense and mixture-of-experts models with selectable thinking and non-thinking modes and strong tool-calling capability, giving agent harnesses compact models with the interfaces they need [12].

Knowledge distillation trains a smaller student on a teacher's output distribution: with temperature $T$ and softmax over logits $z_i$, the usual distillation objective matches softened teacher and student probabilities [10]:

$$\mathcal{L}_{\text{KD}} = (1-\lambda)\,\mathcal{L}_{\text{CE}}(y, p_S) + \lambda\, T^2\, \mathrm{KL}\!\left(p_T^{(T)} \,\|\, p_S^{(T)}\right), \qquad p_\theta^{(T)} = \operatorname{softmax}\!\left(\frac{z_\theta}{T}\right),$$

- $z_T, z_S$: teacher and student logits; $p_T = \operatorname{softmax}(z_T/T)$ and $p_S = \operatorname{softmax}(z_S/T)$.
- $T$: temperature flattening the distributions so the student learns relative probabilities over wrong classes, not just the hard label [10].
- $\lambda$: balance between hard-label cross-entropy and soft-target KL divergence.
- In agent practice, trajectory distillation transfers tool-selection behavior from a frontier teacher to a small student, and rejection sampling can filter teacher traces before training.

### 4.2 RouteLLM and cascade economics

**RouteLLM** trains routers from preference data to decide whether a request should go to a strong or weak model, targeting a quality–cost point that beats always using the strong model [13]. A related deployment pattern is a **cascade**: run the cheap model first, score confidence or verifier success, and escalate to the strong model only when needed.

For a router that sends fraction $q$ of requests to a strong model of cost $C_S$ and quality $Q_S$, and $1-q$ to a weak model of cost $C_W$ and quality $Q_W$, expected cost and quality per request are

$$\mathbb{E}[C] = q C_S + (1-q) C_W + P_{\text{mis}} \lambda, \qquad \mathbb{E}[Q] = q Q_S + (1-q) Q_W,$$

- $C_S, C_W$: per-request cost of strong and weak model.
- $Q_S, Q_W$: measured task quality on the deployment distribution; $q$ must respect the target quality bar $Q_{\text{bar}}$.
- $P_{\text{mis}}$: probability the router sends a request beyond the weak model's capability; $\lambda$: failure or escalation penalty when that happens [13].
- A cascade adds an escalation probability $e$ after the first weak attempt: $\mathbb{E}[C]_{\text{casc}} = C_W + e\,C_S$, with expected quality dependent on the verifier's detection rate.

The atomic notes [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|agent optimization, cascades, and routing]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|caching and model routing]] cover the broader optimization surface; here the focus is the SLM-as-router and SLM-as-worker roles inside an agent stack.

*Table 4: SLM roles versus frontier model roles, with deployment constraints [11][12][13].*

| Role | Model tier | Latency / cost driver | Edge feasibility | Failure mode to monitor |
|---|---|---|---|---|
| Intent routing / triage | Small or distilled router | Tiny classification per request | High; runs locally | Misroutes hard requests; monitor calibration |
| Extraction / formatting | Small to medium | Short inputs, high volume | High with quantization | Schema errors on rare formats |
| Guardrail classifier | Small classifier | Must beat policy-check latency | High | Adversarial evasion and false positives |
| Multi-step planning | Frontier model | Long context and reasoning tokens | Low | Small model loops or shallow plans |
| Code repair on large repos | Frontier or specialized coding model | Long context plus test rollouts | Low | Localization miss, weak patch synthesis |
| On-device assistant | Compact SLM | Memory bandwidth and battery | Medium to high | Quality loss after aggressive quantization |

### 4.3 Edge and on-device deployment constraints

On-device SLMs promise privacy (sensitive context never leaves the device), offline availability, and low network latency, but they face hard memory, compute, and thermal limits. Quantization reduces weight and KV-cache memory: post-training methods such as GPTQ and AWQ compress weights to 4-bit with calibration to limit quality loss, while the model's effective context window, batch size, and output length must be budgeted against device RAM jointly with the operating system and application. Latency is roughly $\text{TTFT} + n_{\text{out}} / \text{tokens per second}$ plus preprocessing and retrieval; on a memory-bandwidth-limited device, weight reading dominates single-batch token generation, so smaller quantized weights directly improve token throughput.

```python
def cascade_cost(n_requests, c_weak, c_strong, escalate_rate,
                 misroute_rate=0.0, failure_penalty=0.0):
    """Expected cost in USD-equivalent units for n_requests; costs per 1,000 requests."""
    units = n_requests / 1000.0
    return units * (c_weak + escalate_rate * c_strong
                    + misroute_rate * failure_penalty)

# Per 1,000 requests: weak USD 0.20, strong USD 2.00.
always_strong = cascade_cost(1000, 0.20, 2.00, escalate_rate=1.0)
always_weak = cascade_cost(1000, 0.20, 2.00, escalate_rate=0.0)
routed_25 = cascade_cost(1000, 0.20, 2.00, escalate_rate=0.25)
with_failures = cascade_cost(1000, 0.20, 2.00, escalate_rate=0.25,
                             misroute_rate=0.03, failure_penalty=0.50)
print(round(always_strong, 2), round(always_weak, 2), round(routed_25, 2),
      round(with_failures, 2))
# 2.0 0.2 0.7 0.71

def edge_tokens_per_second(model_gb, device_bandwidth_gbps):
    """Lower-bound decode throughput when weight reads dominate (tokens/sec)."""
    return device_bandwidth_gbps / model_gb

print(round(edge_tokens_per_second(4.0, 60.0), 2), "tokens/s for 4GB weights")
print(round(edge_tokens_per_second(2.0, 60.0), 2), "tokens/s for 2GB weights")
# 15.0 tokens/s for 4GB weights; 30.0 tokens/s for 2GB weights
```

> [!question]- Think first: A router claims it can send 70% of traffic to a weak model. In production, 5% of requests routed to the weak model actually needed the strong model, and each failure costs 0.50 USD-equivalent per request while weak and strong cost 0.20 and 2.00 per 1,000 requests. Compute 1,000-request cost with and without the misroute penalty, and state what metric gates deployment.
> **Solution:** Per 1,000 requests with 30% strong and 70% weak: cost without failures $= 0.3 \times 2.00 + 0.7 \times 0.20 = 0.60 + 0.14 = 0.74$. Five percent of all requests misrouted costs $0.05 \times 1000 \times 0.50 = 25.00$, so total $= 25.74$—far exceeding always-strong at $2.00$. Actually if 5% of the 700 weak-routed requests (35 requests) fail, penalty $= 35 \times 0.50 = 17.50$, total $= 18.24$; either way the penalty dominates, so the router is uneconomical until misroute rate is tiny or detection/escalation cheap. Gate deployment on calibrated misroute rate, end-to-end task success, and cost per successful task, not average token cost alone [13].
>
> **Why:** Routing saves money only when failures are rare or caught cheaply; calibration and held-out outcome evaluation expose overconfident routers before they erode quality [13].

The routing arithmetic shows why cost and verification must be evaluated together: a cheap router that sends failures downstream can cost more than always using the strong model, so deployment decisions require calibrated outcome monitoring rather than token-price comparison alone.

> [!warning] Production / technical rigor note
> Training and deployment claims are easy to overgeneralize. LoRA rank, $r(d+k)$ parameter counts, and QLoRA memory savings are per adapted matrix; full model savings depend on which layers are adapted and how many optimizers and activations remain. RLVR is bounded by verifier integrity: hidden tests must live outside the policy's reach, rewards should be shaped cautiously to avoid gaming, and held-out evaluation must track transfer. SLM benchmarks do not guarantee agent reliability—tool-call schemas, multi-turn instruction following, quantization degradation, and long-context behavior must all be re-evaluated on the target hardware and deployment distribution [2][3][5][6][11][12].

## 5. Choosing an adaptation and deployment strategy

The right training path follows from the diagnosed failure, not from the largest available method. If format or tool-schema behavior is missing, SFT or LoRA on curated trajectories is enough; if the model has the skill but fails on exploration, error recovery, or multi-turn credit assignment and you own an executable verifier, RLVR with GRPO is the next step; if memory or device limits dominate, QLoRA, distillation, quantization, and a calibrated router follow.

**Bad:** fine-tune a small model on unverified synthetic logs, reward it only for output format, deploy it as the sole planner for a multi-step task, and ignore misroute rates because average cost dropped.

**Good:** measure the gap on held-out traces, filter synthetic data with deterministic verifiers, adapt with LoRA over a frozen base, add RLVR only against protected executable rewards, validate reward-hack symptoms and transfer, compress with quantization or distillation, and route with a calibrated cascade that tracks cost per successful task [2][5][6][13].

*Table 5: Diagnostic guide from failure evidence to adaptation method [2][3][5][6][7][11][13].*

| Observed failure | Evidence to collect | Recommended method | Validation gate |
|---|---|---|---|
| Wrong tool-call format or missing domain style | Failure taxonomy on held-out prompts | LoRA SFT on curated trajectories | Format validity plus task success vs base |
| Base model too large for available GPU | Memory profiling by component | QLoRA with 4-bit base | Quality vs BF16 LoRA on held-out set |
| Cannot recover after tool errors or multi-turn mistakes | Trace analysis of failed rollouts | RLVR with GRPO and environment verifier | Hidden-test transfer; reward-hack audit |
| Long reasoning paths ranking poorly | Step-level error labels or PRM scores | Process reward reranking or PRM-guided RL | Rerank gain on held-out candidates |
| Latency or cost too high on easy traffic | Request distribution and quality by tier | Distillation plus RouteLLM or cascade | Misroute rate and cost per successful task |

## Key takeaways

- SFT on agent trajectories masks tool outputs and user turns, training only on assistant reasoning, tool calls, and answers; curated coverage of failures and retries dominates data volume [1][8][9].
- Rejection sampling filters sampled trajectories with deterministic verifiers, but a weak verifier or narrow task distribution yields duplicate successes and hidden blind spots [5][9].
- Multi-turn RLVR with GRPO computes group-relative advantages without a critic and optimizes sampled trajectories against executable rewards; outcome, tool-validity, and recovery terms must be balanced against reward hacking [5][6].
- Process reward models provide dense step-level feedback and improve candidate reranking, but executable outcome checks remain the ground truth when available [7].
- LoRA trains $r(d+k)$ parameters per adapted matrix, QLoRA reduces base storage with 4-bit NF4 weights and paged optimizers, and DoRA separates magnitude from low-rank direction updates [2][3][4].
- Compact models such as Phi-3 and Qwen3 show that curated data, architecture choices, and thinking/tool modes make small models strong for focused tasks [11][12].
- Distillation transfers soft teacher distributions to students, and RouteLLM-style routers or cascades reduce cost only when misroute rate, calibration, and task success are monitored [10][13].
- Edge deployment is constrained by memory, bandwidth, quantization loss, latency, and privacy; evaluate the quantized model on the target device and deployment distribution [11][12].

## Chapter exam

Pass bar: answer every question below from first principles; this exam aligns with the Day 9 solo pass standard in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00_Study_Plan]].

### Question 1

A teacher has a 50% pass rate on a tool-use task. You sample $K=4$ trajectories per prompt for 200 prompts. Estimate the expected number of accepted trajectories under a perfect verifier, and explain two reasons the filtered dataset could still train a worse agent than expected.

> [!success]- Show solution
> **Answer:** Per prompt the pass probability is $1-(1-0.5)^4 = 1-0.0625 = 0.9375$, so expected accepted trajectories $= 200 \times 4 \times 0.5 = 400$ individual passes, or about $200 \times 0.9375 = 187.5$ prompts with at least one accepted trajectory (at least one accepted per prompt; total accepted samples still average 400 if keeping all passes). If keeping one per prompt, about 188 trajectories. Two failure reasons: (1) verifier blind spots reward format-correct or superficially passing trajectories that are wrong or unsafe; (2) rejection collapses diversity onto a few high-probability successful modes and omits error-recovery behavior, so the student overfits narrow patterns or imitates undesirable shortcuts [5][9].
>
> **Why:** Rejection sampling improves average pass rate only when the verifier aligns with true task success and the accepted set remains diverse and representative [5][9].

### Question 2

Explain why GRPO does not need a learned value critic. Write the group-relative advantage formula, and compute advantages for rewards `[1, 1, 0, 0]` using population standard deviation ($\operatorname{std}$ with denominator $G$).

> [!success]- Show solution
> **Answer:** GRPO samples a group of responses for each prompt and uses the group's own reward mean and standard deviation as the baseline, so advantages are computed relative to peers for the same prompt rather than from a separately trained value function [5]. Formula: $\hat{A}_i = (r_i - \text{mean}(r)) / (\text{std}(r) + \epsilon)$. For `[1, 1, 0, 0]`: mean $= 0.5$; deviations are $[0.5, 0.5, -0.5, -0.5]$; variance $= (0.25+0.25+0.25+0.25)/4 = 0.25$; std $= 0.5$; advantages $= [1, 1, -1, -1]$.
>
> **Why:** Group normalization removes the need for a critic network and works with scalar verifiable rewards, but with only outcome rewards all tokens in a failed trajectory receive negative advantage unless reward shaping or process signals distinguish good partial steps [5][7].

### Question 3

A coding agent has perfect JSON format after SFT but fails to recover when a tool returns an error and sometimes calls the wrong tool on multi-turn requests. Describe the next training stage, the environment and reward you would build, and three reward-hacking checks.

> [!success]- Show solution
> **Answer:** Move to multi-turn RLVR with GRPO: sample groups of trajectories against a simulated tool environment that injects deterministic tool errors and multi-turn user turns; define composite rewards for final task state correctness, valid tool name and arguments, recovery after injected error, and penalties for repeated invalid calls or format-only compliance [5][6]. Reward-hacking checks: protect verifiers/tests outside the policy's writable workspace, keep hidden held-out tasks and error types, monitor for format-only gains or suspicious policy behaviors (test edits, ignoring tool output, repeated calls), and compare gains on unseen multi-turn tasks. Also keep SFT data with failure recovery examples if RL rollouts are expensive.
>
> **Why:** SFT imitates observed trajectories and cannot invent recovery behavior unless represented in the data; RLVR optimizes sampled behavior, so the verifier and reward must make recovery observable and protect against metric gaming [5][6].

### Question 4

For a frozen projection $W_0 \in \mathbb{R}^{4096 \times 4096}$ with LoRA rank $r=16$, $\alpha=32$, compute trainable adapter parameters, full matrix parameters, and percentage of full parameters. If DoRA is used instead, what decomposition changes, and when would you choose QLoRA?

> [!success]- Show solution
> **Answer:** Adapter parameters $= r(d+k) = 16(4096+4096) = 16 \times 8192 = 131{,}072$. Full parameters $= 4096^2 = 16{,}777{,}216$. Percentage $= 131{,}072 / 16{,}777{,}216 = 0.78125\%$. DoRA decomposes the pretrained weight into a magnitude vector and a direction matrix and applies the low-rank update to direction while training magnitude, often improving quality at similar parameter budget [4]. Choose QLoRA when the frozen base model's memory dominates and does not fit comfortably; storing base weights in 4-bit NF4 with higher-precision adapters and paged optimizers cuts base memory roughly fourfold versus 16-bit while keeping LoRA parameter count unchanged [3].
>
> **Why:** LoRA cost is linear in rank and in input plus output dimension, while QLoRA targets storage of the frozen base rather than adapter count [2][3][4].

### Question 5

A 3.8B-parameter compact model is distilled from a larger teacher for an on-device email assistant. The student is 4-bit quantized to about 2 GB and the device memory bandwidth is 60 GB/s. Estimate the weight-read lower bound on tokens per second and explain three constraints beyond raw arithmetic that determine whether the assistant is usable.

> [!success]- Show solution
> **Answer:** Lower bound $= 60 / 2 = 30$ tokens per second when weight reading dominates decode. Other constraints: (1) memory pressure—KV cache, application, and OS also consume RAM, so context length and batch size must fit alongside the 2 GB weights; (2) quantization degradation—quality and tool-call/schema reliability must be re-evaluated after 4-bit compression, not assumed equal to full precision; (3) latency decomposition and thermal/battery limits—time to first token includes preprocessing and retrieval, long generations heat the device and throttle throughput, and privacy benefit must be weighed against weaker reasoning on complex requests with escalation to a larger model needed.
>
> **Why:** Edge inference is bandwidth-, memory-, and thermal-limited; compact model quality must be measured on the target device and distribution, with the router deciding when to escalate [11][12][13].

### Question 6

A router sends 30% of 100,000 daily requests to a strong model costing USD 2.00 per 1,000 requests and the rest to a weak model costing USD 0.20 per 1,000. Compute daily cost versus always-strong. If 2% of all requests are misrouted to the weak model and each misroute costs USD 0.40-equivalent of lost productivity, compute the added daily penalty and total routed cost. What quality metric gates the deployment?

> [!success]- Show solution
> **Answer:** Always-strong: $100 \times 2.00 = 200$ USD. Routed: per 1,000 requests $= 0.3(2.00) + 0.7(0.20) = 0.60 + 0.14 = 0.74$; daily $= 100 \times 0.74 = 74$ USD, saving 126 USD. Misroute penalty: 2% of 100,000 $= 2{,}000$ requests $\times 0.40 = 800$ USD, so total routed cost $= 74 + 800 = 874$ USD, worse than always-strong. Gate deployment on end-to-end task success and calibrated misroute rate (plus cost per successful task and pass^k reliability), not token cost alone [13].
>
> **Why:** A small misroute rate on high-volume traffic can erase routing savings; routers must be calibrated against outcomes and paired with verification or escalation [13].

### Question 7

Design a training and deployment plan for a tool-calling customer-support agent with 50,000 verified human conversations, a strong base model, an executable sandbox for policy lookup, and strict latency requirements. Choose SFT, LoRA, QLoRA, RLVR, distillation, and routing roles explicitly and justify each.

> [!success]- Show solution
> **Answer:** Start with LoRA SFT on the verified conversations, masking user turns and tool outputs and training assistant reasoning, tool calls, and answers; use LoRA because it is cheap, reversible, and enough for format and style gaps [2][8]. Evaluate on held-out conversations for schema validity, task resolution, and regressions. If traces show poor recovery after tool errors or wrong multi-turn tool choice, add multi-turn RLVR with GRPO against an isolated policy-lookup sandbox with deterministic error injection and composite rewards for final state, valid calls, and recovery [5][6]. Use QLoRA if the base model does not fit training memory [3]. Distill verified trajectories into a compact model such as Phi-3 or Qwen3 small for high-volume triage, extraction, and simple responses, and deploy a calibrated RouteLLM-style router or cascade with escalation to the larger fine-tuned model when confidence or policy checks are weak [10][11][12][13]. Validate misroute rate, task success, cost per successful task, and reward-hack/format-gaming behavior before launch.
>
> **Why:** Each method addresses a specific diagnosed gap: LoRA for adaptation, QLoRA for memory, RLVR for recovery beyond imitation, distillation for compact volume, and routing for latency/cost—with verifier integrity and held-out evaluation as the connective tissue [2][3][5][13].

## References

[1] Maarten Grootendorst and Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents: Visual Intuition for Reasoning, Multimodal, and Diffusion LLMs.* O'Reilly Media. ISBN 979-8-341-66269-8. Book blueprint Chapters 12–13 (Training and Fine-tuning LLM Agents; The SLM); marked unavailable in the Early Release, so this chapter is a research-backed companion blueprint.

[2] Edward J. Hu, Yelong Shen, Phillip Wallis, et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — freezes pretrained weights and trains low-rank update matrices.

[3] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — 4-bit NormalFloat quantized base with LoRA adapters and paged optimizers.

[4] Shih-Yang Liu, Chien-Yi Wang, Hongxu Yin, et al. (2024). *DoRA: Weight-Decomposed Low-Rank Adaptation.* arXiv:2402.09353. https://arxiv.org/abs/2402.09353 — decomposes weights into magnitude and direction for low-rank adaptation.

[5] Zhihong Shao, Peiyi Wang, Qihao Zhu, et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — introduces Group Relative Policy Optimization (GRPO).

[6] DeepSeek-AI, Daya Guo, Dejian Yang, et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — reinforcement learning with verifiable rewards and GRPO for reasoning models.

[7] Hunter Lightman, Vineet Kosaraju, Yura Burda, et al. (2023). *Let's Verify Step by Step.* arXiv:2305.20050. https://arxiv.org/abs/2305.20050 — process reward models trained on step-level labels outperform outcome reward models for verification.

[8] Long Ouyang, Jeff Wu, Xu Jiang, et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — instruction tuning and RLHF pipeline for following human instructions.

[9] Chunting Zhou, Pengfei Liu, Puxin Xu, et al. (2023). *LIMA: Less Is More for Alignment.* arXiv:2305.11206. https://arxiv.org/abs/2305.11206 — shows that a small curated instruction set can produce strong alignment quality.

[10] Geoffrey Hinton, Oriol Vinyals, and Jeff Dean (2015). *Distilling the Knowledge in a Neural Network.* arXiv:1503.02531. https://arxiv.org/abs/1503.02531 — introduces knowledge distillation with softened teacher targets.

[11] Marah Abdin, Jyoti Aneja, Hany Awadalla, et al. (2024). *Phi-3 Technical Report: A Highly Capable Language Model Locally on Your Phone.* arXiv:2404.14219. https://arxiv.org/abs/2404.14219 — compact model family trained on heavily curated data with a phone-local 3.8B variant.

[12] An Yang, Anfeng Li, Baosong Yang, et al. (2025). *Qwen3 Technical Report.* arXiv:2505.09388. https://arxiv.org/abs/2505.09388 — dense and mixture-of-experts model family with thinking modes and strong tool/agent support.

[13] Isaac Ong, Amjad Almahairi, Vincent Wu, et al. (2024). *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — trains routers from preference data to trade cost against response quality.

**Next chapter:** [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering (Bonus Stage 7)]].
