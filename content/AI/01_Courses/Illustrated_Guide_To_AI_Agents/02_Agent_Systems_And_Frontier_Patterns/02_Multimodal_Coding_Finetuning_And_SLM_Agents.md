---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8 — Book blueprint Chapters 9–13 (Multimodal Understanding, Multimodal Generation, The Coding LLM Agent, Training/Fine-tuning LLM Agents, The SLM); chapters marked unavailable in the Early Release"
  - "Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, et al. (2020) — An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale"
  - "Alec Radford, Jong Wook Kim, Chris Hallacy, et al. (2021) — Learning Transferable Visual Models From Natural Language Supervision"
  - "Jonathan Ho, Ajay Jain, Pieter Abbeel (2020) — Denoising Diffusion Probabilistic Models"
  - "Jiaming Song, Chenlin Meng, Stefano Ermon (2020) — Denoising Diffusion Implicit Models"
  - "Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, et al. (2022) — Flow Matching for Generative Modeling"
  - "Carlos E. Jimenez, John Yang, Alexander Wettig, et al. (2023) — SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
  - "Chunqiu Steven Xia, Yinlin Deng, Soren Dunn, et al. (2024) — Agentless: Demystifying LLM-based Software Engineering Agents"
  - "Edward J. Hu, Yelong Shen, Phillip Wallis, et al. (2021) — LoRA: Low-Rank Adaptation of Large Language Models"
  - "Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, et al. (2023) — QLoRA: Efficient Finetuning of Quantized LLMs"
related:
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents — course index]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures|03 — Single- and multi-agent architectures]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Fine-tuning, datasets, and GPU memory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and verification]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent benchmarks and archetypes]]"
tags:
  - ai
  - agents
  - multimodal
  - vision
  - diffusion
  - coding-agents
  - swe-bench
  - lora
  - qlora
  - rlvr
  - slm
  - routing
  - illustrated-guide-to-ai-agents
created: 2026-12-24
updated: 2026-12-24
---

# 04 — Multimodal, coding, fine-tuning, and SLM agents

> Up: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]] · Theme: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|02 — Agent Systems and Frontier Patterns]] · Prev: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures|03 — Single- and multi-agent architectures]] · Next: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/03_Multimodal_Understanding_And_Generation_Agents|05 — Multimodal understanding and generation agents]]

> [!abstract] Abstract
> Book Chapters 9–13 extend the agent stack beyond text-only reasoning: perception and generation add vision and other modalities, coding agents specialize the loop around repository edits and executable tests, training methods move agent strategies from prompts into weights, and small language models make agentic components cheap and local [1]. Because these chapters are marked unavailable in the Early Release PDF, this companion blueprint chapter synthesizes the announced topics from verified primary research. It derives Vision Transformer patch tokenization [2] and CLIP contrastive grounding [3], the denoising diffusion [4], DDIM [5], and flow-matching [6] objectives for generation, and execution-based coding evaluation with SWE-bench [7] and the workflow-versus-agent trade-off of Agentless [8]. It then derives LoRA [9] and QLoRA [10] parameter-efficient fine-tuning, verifiable-reward reinforcement learning [11][12] and process reward models [13], and the latency–cost economics of routing between compact models such as Phi-3 [15] and Qwen3 [16] and larger models using learned routers [17].

**In one sentence:** Modern agent capability is multiplicative across five engineering layers — multimodal perception and generation, executable coding loops, parameter-efficient training, verifiable-reward post-training, and cost-aware small-model routing — and each layer has precise mathematical mechanics and measurable trade-offs.

**If you remember only one thing:** The frontier of agent engineering is not just bigger models: it is putting verification (tests, step-level reward models, provenance checks, calibrated routers) around every modality, code edit, training signal, and model call.

> [!info] New to multimodal, coding, and model-training agents?
> Think of an agent as a worker who until now could only read and write text. Multimodal understanding gives the worker eyes — an image is chopped into small square tiles, each tile becomes a token like a word, and attention stitches them together so the worker can point at a button on a screen. Multimodal generation gives the worker a sketchbook that starts from random static and erases noise step by step until a picture appears. A coding agent is a mechanic with a test bench: it can propose a repair, but the repair only counts if the machine starts and the diagnostic tests pass. Fine-tuning and small models are about training junior specialists and deciding, request by request, whether a quick junior or an expensive senior should do the job.

```mermaid
flowchart LR
    subgraph MM["Multimodal understanding + generation (Ch 9-10)"]
        IMG["Image / screen / audio"] --> ENC["Vision encoder: ViT patches or CLIP"]
        ENC --> VLM["Vision-language model: project tokens into LLM"]
        TXT["Text prompt"] --> GEN["Diffusion / flow model: denoise from noise"]
        GEN --> MEDIA["Image / video / audio output"]
        VLM -->|"action or description"| ENV["Environment feedback loop"]
    end
    subgraph CODE["Coding agent (Ch 11)"]
        ISSUE["Issue / spec"] --> LOC["Localize files and symbols"]
        LOC --> EDIT["Generate patch"]
        EDIT --> TEST{"Verification harness: tests, lint, regression"}
        TEST -->|"fail with diagnostics"| EDIT
        TEST -->|"pass"| PR["Patch accepted"]
    end
    subgraph TRAIN["Training + deployment economics (Ch 12-13)"]
        DATA["Trajectories + verifiable outcomes"] --> FT["SFT / LoRA / QLoRA"]
        FT --> RL["RLVR with GRPO + process rewards"]
        RL --> ROUTER["Router: SLM vs frontier LLM"]
        ROUTER --> SMALL["SLM: Phi-3 / Qwen3 small for routing, extraction, edge"]
        ROUTER --> LARGE["Frontier model for hard planning"]
    end
    MM --> CODE --> TRAIN
```

*Figure 1: The frontier agent capability stack covered by blueprints for book Chapters 9–13. Multimodal models turn perception into tokens and prompts into generated media; coding agents wrap patch generation in an executable verification harness; training moves behavior into smaller weights; routing assigns each request to the cheapest model that meets the quality bar [1][2][3][7][9][17].*

## 1. Multimodal understanding: from pixels to tokens

Multimodal understanding lets an agent consume images, screenshots, documents, audio, or video in addition to text [1]. Two foundational architectures underpin most modern systems: the **Vision Transformer (ViT)**, which turns an image into a sequence of patch tokens for a transformer encoder [2], and **CLIP**, which aligns image and text embeddings in a shared space via contrastive learning [3].

### 1.1 Vision Transformer patch tokenization

ViT splits an image $\mathbf{X} \in \mathbb{R}^{H \times W \times C}$ into $N = HW/P^2$ non-overlapping patches of size $P \times P$, flattens each patch, linearly projects it to dimension $D$, prepends a learnable class token, and adds learned positional embeddings [2]:

$$\mathbf{z}_0 = \left[\mathbf{x}_{\text{class}};\; \mathbf{x}_p^1 \mathbf{E};\; \mathbf{x}_p^2 \mathbf{E}; \dots; \mathbf{x}_p^N \mathbf{E}\right] + \mathbf{E}_{\text{pos}}, \qquad \mathbf{E} \in \mathbb{R}^{(P^2 C) \times D},\; \mathbf{E}_{\text{pos}} \in \mathbb{R}^{(N+1) \times D}.$$

- $\mathbf{X}$: input image of height $H$, width $W$, channels $C$.
- $P$: patch side length; $N = (H/P)(W/P)$ patches.
- $\mathbf{x}_p^i \in \mathbb{R}^{P^2 C}$: flattened $i$-th patch.
- $\mathbf{E}$: shared linear projection from patch pixels to token width $D$.
- $\mathbf{x}_{\text{class}}$: learnable classification token; its final representation feeds the classification head [2].
- $\mathbf{E}_{\text{pos}}$: positional embedding preserving spatial order.

For a canonical ImageNet input with $H = W = 224$, $C = 3$, $P = 16$, the grid is $14 \times 14$, giving $N = 196$ patch tokens plus one class token, $197$ tokens total; each patch has $16 \cdot 16 \cdot 3 = 768$ values. ViT's key empirical finding is that with large-scale pretraining, a pure transformer over patches matches or exceeds strong convolutional networks while transferring well to downstream recognition tasks [2].

### 1.2 CLIP: contrastive vision–language alignment

CLIP trains an image encoder and a text encoder jointly on image–caption pairs to predict which caption matches which image within a batch [3]. After L2-normalizing the projected image embedding $\mathbf{z}_i^I$ and text embedding $\mathbf{z}_i^T$, the symmetric contrastive loss is

$$\mathcal{L}_{\text{CLIP}} = \frac{1}{2B}\sum_{i=1}^{B}\left[\log \frac{\exp(\mathbf{z}_i^{I\top}\mathbf{z}_i^T / \tau)}{\sum_{j=1}^{B}\exp(\mathbf{z}_i^{I\top}\mathbf{z}_j^T / \tau)} + \log \frac{\exp(\mathbf{z}_i^{T\top}\mathbf{z}_i^I / \tau)}{\sum_{j=1}^{B}\exp(\mathbf{z}_i^{T\top}\mathbf{z}_j^I / \tau)}\right],$$

- $B$: batch size; each image and caption is paired with one positive and $B-1$ negatives.
- $\mathbf{z}_i^I, \mathbf{z}_i^T$: normalized image and text embeddings.
- $\tau$: learned temperature controlling sharpness of the softmax.
- At inference, a zero-shot classifier encodes prompts such as "a photo of a {class}" and assigns the class whose text embedding has the highest cosine similarity to the image [3].

For an agent, CLIP-style grounding provides two practical abilities: selecting which of many screenshots or document images is relevant to a goal, and checking whether a generated or edited image still matches a textual specification. Multimodal computer-use agents combine a vision encoder with an action policy: **OSWorld** evaluates such agents on open-ended real desktop tasks through execution-based validation, exposing the gap between textual reasoning and reliable GUI control [18].

### 1.3 Multimodal fusion architectures

The canonical note [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|generative models, multimodal, and diffusion]] covers fusion designs in depth. For agent architecture, the three common patterns are:

- **Projector-based late fusion:** a vision encoder produces patch features; a projection MLP maps them into the LLM embedding space as extra tokens interleaved with text tokens. Simple, modular, and cheap to train; visual resolution and token budget are the main constraints.
- **Cross-attention fusion:** the LLM's layers attend to image features through dedicated cross-attention blocks; expressive but requires architectural changes.
- **Early/tokenized fusion:** image, audio, or video patches are tokenized into a single sequence for one shared transformer; unified but data- and compute-hungry.

*Table 1: Multimodal understanding components and agent implications [2][3][18].*

| Component | Mechanism | Agent use | Main constraint |
|---|---|---|---|
| ViT patch encoder | Split image into patches, project, add position | Dense screenshot/document features | Token count grows quadratically with resolution |
| CLIP dual encoder | Contrastive image–text embeddings | Retrieval, zero-shot classification, consistency checks | Weak on fine-grained spatial relations and counting |
| Projector to LLM | MLP maps vision features to LLM token width | VLM question answering and grounding | Projector needs paired training data |
| Screen/computer-use policy | Observe GUI state and emit clicks/typing | OSWorld-style automation [18] | Brittle pixel grounding; safety of real desktop actions |
| Multimodal verifier | Compare output media against spec text | Reject generated charts/images that miss requirements | Verifier errors compound with generator errors |

```python
import numpy as np

def patchify(image, patch=16):
    """image: (H, W, C) -> (N, patch*patch*C) patches. Assumes H,W divisible by patch."""
    H, W, C = image.shape
    gh, gw = H // patch, W // patch
    view = image.reshape(gh, patch, gw, patch, C).transpose(0, 2, 1, 3, 4)
    return view.reshape(gh * gw, patch * patch * C)

image = np.zeros((224, 224, 3), dtype=np.float32)
patches = patchify(image)
print(patches.shape, "tokens incl. CLS:", patches.shape[0] + 1)
# (196, 768) tokens incl. CLS: 197

def softmax(logits, axis=-1):
    z = logits - logits.max(axis=axis, keepdims=True)
    e = np.exp(z)
    return e / e.sum(axis=axis, keepdims=True)

def clip_zero_shot(image_emb, class_text_emb, tau=0.07):
    images = image_emb / np.linalg.norm(image_emb, axis=1, keepdims=True)
    texts = class_text_emb / np.linalg.norm(class_text_emb, axis=1, keepdims=True)
    logits = images @ texts.T / tau
    return logits, softmax(logits, axis=1)

# Two images, three candidate class prompts (embeddings are toy 2-D examples).
images = np.array([[0.95, 0.05], [0.10, 0.99]])
texts = np.array([[0.90, 0.10], [0.15, 0.98], [0.70, 0.70]])
logits, probs = clip_zero_shot(images, texts)
print(np.round(logits, 2))
print(np.round(probs, 3))
print("predicted classes:", probs.argmax(axis=1).tolist())  # [0, 1]
```

> [!question]- Think first: Doubling a ViT input image from $224\times224$ to $448\times448$ with patch size 16 changes token count by what factor? What does that imply for a multimodal agent reading screenshots?
> **Solution:** $224/16 = 14$ so $14\times14 = 196$ patches plus a class token; $448/16 = 28$ so $28\times28 = 784$ patches plus a class token (785 total), a $4\times$ increase in tokens. Since self-attention cost is $O(n^2)$ in sequence length, attention compute grows roughly $16\times$ per layer and KV memory grows $4\times$. For a browser agent, high-resolution screenshots are expensive; crop relevant regions, tile only when needed, or use a visual encoder with pooling to keep token budgets bounded.

## 2. Multimodal generation: diffusion and flow models

Chapter 10 of the book blueprint covers generating images, video, audio, and other modalities [1]. The dominant image-generation formulation is the denoising diffusion probabilistic model (DDPM) [4].

### 2.1 Forward noising and reverse denoising

DDPM defines a fixed Markov forward process that gradually adds Gaussian noise to data $\mathbf{x}_0 \sim q(\mathbf{x}_0)$ [4]:

$$q(\mathbf{x}_t \mid \mathbf{x}_0) = \mathcal{N}\!\left(\mathbf{x}_t;\; \sqrt{\bar{\alpha}_t}\,\mathbf{x}_0,\; (1 - \bar{\alpha}_t)\,\mathbf{I}\right), \qquad \bar{\alpha}_t = \prod_{s=1}^{t}(1-\beta_s),$$

- $\beta_s \in (0, 1)$: variance schedule at step $s$.
- $\bar{\alpha}_t$: cumulative signal retention; as $t \to T$, $\bar{\alpha}_t \to 0$ and $\mathbf{x}_T$ approaches $\mathcal{N}(0,\mathbf{I})$ [4].
- A neural network $\boldsymbol{\epsilon}_\theta(\mathbf{x}_t, t)$ is trained to predict the noise $\boldsymbol{\epsilon}$ present in $\mathbf{x}_t = \sqrt{\bar{\alpha}_t}\mathbf{x}_0 + \sqrt{1-\bar{\alpha}_t}\boldsymbol{\epsilon}$, using the simplified objective

$$\mathcal{L}_{\text{DDPM}} = \mathbb{E}_{t, \mathbf{x}_0, \boldsymbol{\epsilon}}\!\left[\left\|\boldsymbol{\epsilon} - \boldsymbol{\epsilon}_\theta\!\left(\sqrt{\bar{\alpha}_t}\mathbf{x}_0 + \sqrt{1-\bar{\alpha}_t}\boldsymbol{\epsilon},\; t\right)\right\|^2\right].$$

Given a trained denoiser, each reverse step samples $\mathbf{x}_{t-1}$ by subtracting predicted noise and adding variance; **DDIM** modifies the reverse process to a deterministic non-Markovian update that can skip steps and still produces high-quality samples [5]. Setting $\hat{\mathbf{x}}_0 = (\mathbf{x}_t - \sqrt{1-\bar{\alpha}_t}\,\boldsymbol{\epsilon}_\theta)/\sqrt{\bar{\alpha}_t}$, the deterministic DDIM update to an earlier timestep $t' < t$ is

$$\mathbf{x}_{t'} = \sqrt{\bar{\alpha}_{t'}}\,\hat{\mathbf{x}}_0 + \sqrt{1-\bar{\alpha}_{t'}}\,\boldsymbol{\epsilon}_\theta(\mathbf{x}_t, t).$$

- $\hat{\mathbf{x}}_0$: denoiser's single-step prediction of the clean image.
- $t'$: earlier timestep, allowing a 20–50 step sampling schedule instead of $T = 1000$ steps [5].
- **Classifier-free guidance** sharpens conditioning toward a text prompt $c$: $\tilde{\boldsymbol{\epsilon}} = \boldsymbol{\epsilon}_\theta(\mathbf{x}_t,\varnothing,t) + s\,[\boldsymbol{\epsilon}_\theta(\mathbf{x}_t,c,t) - \boldsymbol{\epsilon}_\theta(\mathbf{x}_t,\varnothing,t)]$, with guidance scale $s > 1$.

**Flow matching** offers an alternative continuous-time formulation: train a velocity field $\mathbf{v}_\theta(\mathbf{x}_t, t)$ to follow a simple interpolant between noise $\mathbf{x}_0$ and data $\mathbf{x}_1$, commonly $\mathbf{x}_t = (1-t)\mathbf{x}_0 + t\mathbf{x}_1$ with target velocity $\mathbf{x}_1 - \mathbf{x}_0$ [6]:

$$\mathcal{L}_{\text{FM}} = \mathbb{E}_{t \sim \mathcal{U}[0,1],\; \mathbf{x}_0, \mathbf{x}_1}\!\left[\left\|\mathbf{v}_\theta(\mathbf{x}_t, t) - (\mathbf{x}_1 - \mathbf{x}_0)\right\|^2\right].$$

- $\mathbf{x}_0$: noise sample; $\mathbf{x}_1$: data sample.
- Sampling integrates the learned ODE from $t=0$ to $t=1$, avoiding a fixed discrete schedule.

*Table 2: Multimodal generative formulations and agent relevance [4][5][6].*

| Formulation | Training target | Sampler | Agent relevance | Practical trade-off |
|---|---|---|---|---|
| DDPM [4] | Predict added noise $\boldsymbol{\epsilon}$ | Stochastic reverse chain, ~1000 steps | Image/audio synthesis inside tool-using agents | High quality, slow sampling |
| DDIM [5] | Same denoiser | Deterministic or stochastic non-Markovian, fewer steps | Faster asset generation for iterative editing | Slight quality loss at very few steps |
| Classifier-free guidance | Conditional and unconditional prediction | Guided denoiser with scale $s$ | Prompt-following visual assets | High $s$ over-saturates and reduces diversity |
| Flow matching [6] | Predict velocity between noise and data | ODE integration | Video, audio, rectified-flow models | Expressive and stable; solver tuning matters |

```python
import numpy as np

# Toy linear-beta schedule and one deterministic DDIM jump from t=T-1 to t=0.
T = 1000
betas = np.linspace(1e-4, 0.02, T)
alpha_bar = np.cumprod(1.0 - betas)
for t in (99, 499, 999):
    print(f"t={t+1}: alpha_bar={alpha_bar[t]:.4f}")

# Suppose clean value x0=2.0 and noise eps=0.5 at t=500.
t = 499
x_true = np.array([2.0])
eps_true = np.array([0.5])
x_t = np.sqrt(alpha_bar[t]) * x_true + np.sqrt(1 - alpha_bar[t]) * eps_true

# Perfect denoiser predicts eps_true -> DDIM estimates x0_hat and jumps to t'=0.
x0_hat = (x_t - np.sqrt(1 - alpha_bar[t]) * eps_true) / np.sqrt(alpha_bar[t])
x_prev = np.sqrt(alpha_bar[0]) * x0_hat + np.sqrt(1 - alpha_bar[0]) * eps_true
print("x0_hat:", x0_hat, "DDIM x_t':", x_prev)  # x0_hat=2.0; x_t'=2.0049 (alpha_bar[0]<1)
```

For agents, generation is most useful inside a closed loop: generate a chart or UI asset, inspect it with a multimodal verifier, and revise if it violates the specification. Because generated media can be confident, fluent, and wrong, production systems should attach provenance (content credentials or watermarks where appropriate), require human review for consequential outputs, and never treat a generated artifact as verified evidence without an independent check.

> [!warning] Production / technical rigor note
> The book blueprint's visual intuition shows the iterative noise-to-image process; mathematically, DDPM and DDIM share a trained noise predictor but differ in the reverse transition. Sampling schedules trade quality for latency, guidance scales trade prompt adherence for diversity, and long video/audio generation multiplies compute by frames and steps. Evaluate generated outputs with task-specific checks (text rendering, spatial constraints, factual consistency) rather than generic aesthetics alone.

## 3. Coding agents and verification harnesses

Chapter 11 applies the agent loop to software engineering: inspect a repository, localize the cause, propose a patch, run tests, and iterate [1]. The defining property relative to open-ended chat is that correctness is often **executable**: a patch counts only if it makes failing tests pass without breaking existing ones.

### 3.1 SWE-bench and execution-based evaluation

**SWE-bench** evaluates language models on real GitHub issues drawn from popular Python repositories; each task pairs an issue description with a repository snapshot at the base commit, and the model must produce a patch that passes hidden fail-to-pass tests while not breaking pass-to-pass tests [7]. Because evaluation applies the generated patch and runs the repository's test suite, it measures end-to-end issue resolution rather than textual similarity to the reference PR [7].

Task resolution rate is

$$\text{Resolved@}k = \frac{1}{N}\sum_{i=1}^{N}\mathbb{1}\!\left[\text{a submitted patch for task } i \text{ passes } F2P_i \text{ and } P2P_i\right],$$

- $N$: number of evaluation issues.
- $F2P_i$: tests that fail before the gold patch and must pass after the candidate patch.
- $P2P_i$: existing tests that pass on the base commit and must remain passing.
- Reporting pass@$k$ over multiple attempts measures capability with retries; pass^k measures reliability, the same distinction emphasized in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/01_Single_And_Multi_Agent_Architectures|03 — Single- and multi-agent architectures]].

**Self-Refine** demonstrated that a model can improve its own output through iterative self-feedback without additional training [14]; for coding agents, executable test feedback is stronger than self-feedback because it is grounded in the real environment, but the two combine naturally when the model critiques its patch before running tests [14].

**Agentless** challenges the assumption that coding tasks require an open-ended autonomous loop: it uses a fixed, interpretable pipeline — hierarchical fault localization to identify relevant files and symbols, patch generation, then validation with reproduction and regression tests — and reports competitive results at lower cost than many agentic systems [8]. This is a concrete instance of the workflow-versus-agent rule: when the decomposition localize → repair → validate is stable, a deterministic workflow with strong verification can outperform a meandering loop. **CodeAct**-style agents take the opposite expressive route, generating executable Python actions that inspect files, call tools, and edit code in one program rather than a sequence of JSON tool calls; the expressiveness is useful for repository-wide operations but demands a strict sandbox and audit log.

### 3.2 Verification harness architecture

A coding agent without a harness is a text generator. The harness provides environment isolation, feedback, and gatekeeping:

```mermaid
flowchart TB
    ISSUE["Issue / task spec + acceptance criteria"] --> CTX["Repository context: repo map, search hits, failing test, stack trace"]
    CTX --> EDIT["Agent loop: propose patch (diff or executable edit)"]
    EDIT --> APPLY["Apply patch in isolated sandbox checkout"]
    APPLY --> LINT["Static checks: syntax, lint, types"]
    LINT --> TESTS["Run reproduction test + fail-to-pass + regression suite"]
    TESTS -->|"failure diagnostics"| OBS["Return concise error output as observation"]
    OBS --> EDIT
    TESTS -->|"all pass + diff review"| GATE{"Policy gate: scope, secret, test-tamper check, human approval"}
    GATE -->|"approve"| MERGE["Accept patch / open PR"]
    GATE -->|"reject"| OBS
```

*Figure 2: The coding-agent verification harness for blueprint Chapter 11. The model proposes edits; an isolated execution environment applies them and runs static checks and tests; diagnostics return as observations; a policy gate blocks test tampering, secret leakage, and out-of-scope changes before acceptance [7][8].*

*Table 3: Coding-agent harness layers and what each catches [7][8].*

| Layer | Mechanism | Failure caught | Residual risk |
|---|---|---|---|
| Repository localization | Repo maps, symbol search, retrieval, stack traces | Editing wrong files or missing dependencies | Large monorepos overwhelm context |
| Sandboxed checkout | Fresh worktree/container per attempt | Destructive edits to host environment | Sandbox escape if permissions too broad |
| Static checks | Parser, linter, type checker | Syntax errors, obvious type mismatches | Logic bugs |
| Repro + F2P tests | Run failing test that motivated the issue | Patch that does not fix the reported bug | Overfitting to visible test |
| Regression (P2P) | Existing test suite | Breaking unrelated behavior | Flaky or incomplete suite |
| Diff policy gate | Test-tamper detection, scope, secrets, human approval | Agent weakening tests or leaking keys | Reviewer fatigue |

```python
import os
import subprocess
import sys
import tempfile

def run_patch_against_tests(candidate_code: str, test_code: str, timeout: float = 5.0):
    """Apply candidate code in a temp directory, run tests, and return structured status."""
    with tempfile.TemporaryDirectory() as workdir:
        with open(os.path.join(workdir, "solution.py"), "w", encoding="utf-8") as fh:
            fh.write(candidate_code)
        with open(os.path.join(workdir, "test_solution.py"), "w", encoding="utf-8") as fh:
            fh.write(test_code)
        try:
            proc = subprocess.run(
                [sys.executable, "test_solution.py"],
                cwd=workdir, capture_output=True, text=True, timeout=timeout,
            )
        except subprocess.TimeoutExpired:
            return {"passed": False, "error": "timeout", "output": ""}
        return {"passed": proc.returncode == 0,
                "error": None if proc.returncode == 0 else "tests_failed",
                "output": (proc.stdout + proc.stderr)[-1000:]}

tests = (
    "from solution import normalise\n"
    "assert normalise('  Hello   World ') == 'hello world'\n"
    "assert normalise('ABC') == 'abc'\n"
    "print('all tests passed')\n"
)
print(run_patch_against_tests("def normalise(s):\n    return s.lower()\n", tests))
# {'passed': False, 'error': 'tests_failed', ... assertion fails on whitespace}
fixed = "def normalise(s):\n    return ' '.join(s.strip().lower().split())\n"
print(run_patch_against_tests(fixed, tests))
# {'passed': True, 'error': None, 'output': 'all tests passed\n'}
```

> [!question]- Think first: A coding agent keeps making its failing test pass by editing the test file to assert a different output. Which harness controls detect this, and what additional check should run before accepting the patch?
> **Solution:** Diff review should flag modifications to tests and lock or protect test files in the evaluation sandbox; fail-to-pass tests should be supplied by the harness outside the agent's writable workspace, and regression tests should be hidden or immutable. Before accepting any patch, run the full test suite from a clean checkout against the original spec, check that test files and CI configuration are unchanged, run static/security checks, and require human review for test changes. The goal is to prevent optimizing the metric by weakening the oracle [7][8].

## 4. Training and fine-tuning LLM agents

Blueprint Chapter 12 covers how tool use, reasoning style, and domain behavior move from prompts into model parameters through supervised fine-tuning and reinforcement learning [1]. The canonical note [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|fine-tuning, datasets, and GPU memory]] details dataset construction and memory budgeting; here we focus on agent-specific mechanics.

### 4.1 Supervised fine-tuning on agent trajectories

SFT trains a model to imitate successful trajectories $(s_t, a_t)$: tool calls, answers, edits, and reflection text produced by a stronger teacher model or verified human demonstrations. In agent data, the loss is usually computed only on model-generated tokens (actions, reasoning, final answers), while user prompts and tool observations are masked. The standard next-token objective is

$$\mathcal{L}_{\text{SFT}}(\theta) = -\mathbb{E}_{(x, y) \sim \mathcal{D}}\!\left[\sum_{t:\, y_t \notin \mathcal{M}} \log \pi_\theta(y_t \mid x, y_{<t})\right],$$

- $(x, y)$: prompt/tool context and target trajectory from demonstrations.
- $\mathcal{M}$: set of masked positions (tool outputs, user messages) that should not be imitated.
- $\mathcal{D}$: curated demonstration distribution; quality and coverage dominate results.

SFT is effective and relatively cheap for format adherence and skill cloning, but imitation cannot exceed the teacher and is sensitive to prompt distribution [1]. It also teaches outputs, not recovery: a trajectory contains what the teacher did, not what to do after an unexpected tool error unless failures are explicitly represented in the data.

### 4.2 LoRA and QLoRA: parameter-efficient adaptation

> [!note] Formal definition — Low-rank adaptation (LoRA)
> LoRA freezes the pretrained weight matrix $W_0 \in \mathbb{R}^{d \times k}$ and learns a low-rank update $\Delta W = \frac{\alpha}{r} B A$ with $A \in \mathbb{R}^{r \times k}$ and $B \in \mathbb{R}^{d \times r}$, where $r \ll \min(d, k)$ [9]. The forward pass becomes
>
> $$\mathbf{h} = W_0 \mathbf{x} + \frac{\alpha}{r} B A \mathbf{x},$$
>
> - $W_0$: frozen base weights; no gradients or optimizer states for it.
> - $A$: initialized from a small random Gaussian; $B$: initialized to zero so $\Delta W = 0$ at the start.
> - $r$: rank; $\alpha$: scaling factor controlling effective update magnitude.
> - Trainable parameters per adapted matrix: $r(d + k)$ versus $dk$ for full fine-tuning [9].

**QLoRA** extends LoRA to quantized base weights: the frozen base model is stored in 4-bit NormalFloat (NF4) format, LoRA adapters are trained in 16-bit precision, and paged optimizers handle memory spikes, enabling fine-tuning of much larger models on a single GPU with near-full-precision quality [10].

```python
import numpy as np

rng = np.random.default_rng(0)
d, k, r, alpha = 4096, 4096, 8, 16.0
W0 = np.zeros((d, k), dtype=np.float32)             # frozen base (illustrative zeros)
A = rng.normal(0, 0.01, size=(r, k)).astype(np.float32)
B = np.zeros((d, r), dtype=np.float32)              # zero init: adapter starts at identity
x = rng.normal(size=(k,)).astype(np.float32)

def lora_forward(x):
    return W0 @ x + (alpha / r) * (B @ (A @ x))

print("output shape:", lora_forward(x).shape)
print("adapter params:", r * (d + k), "full params:", d * k,
      "ratio:", round(r * (d + k) / (d * k) * 100, 4), "%")
# adapter params: 65536 full params: 16777216 ratio: 0.3906 %
assert lora_forward(x).shape == (d,)
```

*Table 4: Agent adaptation methods compared [9][10][11][12][13].*

| Method | What is trained | Data needed | Strength | Limitation |
|---|---|---|---|---|
| Full SFT | All weights | Large demonstration trajectories | Maximum capacity and control | Expensive GPU memory and catastrophic forgetting |
| LoRA [9] | Low-rank adapters $B A$ | Same trajectory data | 100× fewer trainable parameters; easy to swap adapters | Rank limits expressivity; base frozen |
| QLoRA [10] | LoRA adapters over 4-bit base | Same; larger base affordable | Fits big models on one GPU | Quantization engineering; slower per-step |
| RLVR (GRPO) [11][12] | Full parameters via policy gradient | Prompts + executable verifier | Learns recovery and long reasoning beyond imitation | Reward hacking; rollout compute; unstable without masking |
| Process reward model [13] | Step-level verifier | Human or generated step labels | Dense feedback, catches invalid intermediate steps | Labeling cost; verifier can be gamed |

### 4.3 Reinforcement learning with verifiable rewards and process supervision

RLVR replaces human preference rewards with automatic checks on outcomes — unit tests, exact-match answers, tool-call validity — and optimizes the policy with GRPO-style group-relative updates [11][12]. In agentic training, the verifier can inspect the entire trajectory: whether the final answer is correct, whether required tools were called with valid arguments, and whether the format is valid; tokens produced by the environment are masked from the loss so gradients only shape the model's own actions. The GRPO objective and ToolRL/Search-R1 reward designs are derived in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/02_Tool_Usage_Tool_Learning_And_MCP|02 — Tool usage, tool learning, and MCP]] §7.

Outcome-only rewards assign credit only to the final result. **Process reward models (PRMs)** instead score each intermediate reasoning step; "Let's Verify Step by Step" shows that a PRM trained on step-level labels substantially improves mathematical problem solving when used to rerank candidate solutions, outperforming an outcome reward model on the same generator [13]. For agents, step-level verification is promising because it can reject a trajectory as soon as a tool call is invalid or a test fails, but step labels are expensive and can be sparser or noisier than executable final outcomes.

> [!warning] Production / technical rigor note
> RLVR is only as trustworthy as its verifier. Coding agents can learn to weaken tests, agents can emit outputs that match a grader string without solving the task, and format rewards can produce valid-looking calls with wrong arguments [1]. Protect the verifier in a separate sandbox, vary hidden tests, keep a held-out eval suite, and monitor for reward-hacking symptoms such as test-file edits, suspicious output brevity, or accuracy gains that do not transfer to new tasks. QLoRA's 4-bit base requires careful dequantization and memory accounting; benchmark quality against 16-bit LoRA before deployment [9][10].

The decision below illustrates how to choose an adaptation method from diagnostic evidence rather than defaulting to the most expensive option.

> [!question]- Think first: You have 10,000 expert trajectories of a coding agent and access to a strong base model. Should you full fine-tune, use LoRA, or run RLVR first? What evidence would change your choice?
> **Solution:** Start with LoRA (or QLoRA if the base is large): it is cheap, trains only $r(d+k)$ parameters per matrix, and is easy to evaluate and roll back. The main question is whether the failure is a format/behavior gap (SFT/LoRA fixes it) or a capability gap on tasks requiring exploration and recovery (RLVR may be needed). Change to RLVR when you have an executable verifier, the base model already has the basic skill but makes avoidable errors, and evaluation shows SFT plateaus below the target; change to full fine-tuning only if low-rank capacity is demonstrably the bottleneck.

## 5. Small language models for routing and edge execution

Blueprint Chapter 13 examines **small language models (SLMs)**: compact models designed for low latency, low cost, local deployment, and focused tasks [1]. Their role in agent systems is not to replace frontier models everywhere but to do high-volume, well-scoped work at a fraction of the cost.

### 5.1 Compact model families

**Phi-3** demonstrates that a small model (including a 3.8B-parameter variant designed to run locally on a phone) can perform strongly when trained on heavily curated, textbook-quality data and filtered web data at scale, showing that data quality and curriculum matter as much as parameter count [15]. **Qwen3** provides a family spanning compact dense and mixture-of-experts models with selectable "thinking" and non-thinking modes and strong tool-use/agentic capability, illustrating that modern small models increasingly ship with the exact interfaces agent harnesses need [16]. Distillation — training a small student on outputs from a larger teacher — is another common path to compact specialized agents.

### 5.2 Where SLMs fit in an agent architecture

SLMs are a natural fit for:

- **Routing and intent classification:** decide whether a request is simple, unsafe, or requires the frontier model. **RouteLLM** learns routers from preference data to choose between a strong and a weak model, targeting a quality–cost point below always routing to the strong model [17].
- **High-volume subtasks:** summarization, extraction, document classification, formatting tool arguments, tagging, and short verification checks [1].
- **Guardrail classifiers:** fast input/output moderation and injection detection; these must be evaluated against adversarial inputs because a tiny classifier is itself an attack surface.
- **Edge and privacy-sensitive execution:** on-device assistants where network latency or data residency forbids sending raw content to hosted models [15].
- **Subagent workers:** low-latency workers inside orchestration or debate, reserving large models for planning and synthesis.

*Table 5: SLM roles versus frontier LLM roles in an agent system [1][15][16][17].*

| Role | Recommended model tier | Latency / cost driver | Failure mode if mismatched |
|---|---|---|---|
| Intent routing / triage | Small or distilled router | Tiny classification; can run locally | Misroutes hard tasks silently; calibrate confidence and fall back |
| Extraction / formatting | Small-to-medium | Short input/output; high volume | Schema errors on edge cases; validate and retry |
| Guardrail classification | Small classifier | Must be faster than policy check | Adversarial evasion; false positives block users |
| Multi-step planning / hard reasoning | Frontier model | Long context and output reasoning tokens | Small model loops or plans shallowly |
| Code repair on large repos | Frontier or specialized coding model | Long context + test rollouts | Localization misses; weak patch synthesis |
| Final synthesis with high stakes | Frontier or human escalation | Quality bar dominates | Cost-saving error becomes incident |

### 5.3 Routing economics and latency

Suppose a router sends a fraction $q \in [0,1]$ of requests to a strong model with cost $C_S$ and quality $Q_S$, and the remaining $1-q$ to a weak model with cost $C_W$ and quality $Q_W$. The expected cost per request and expected quality are

$$\mathbb{E}[C] = q C_S + (1-q) C_W + P_{\text{misroute}}\,\lambda, \qquad \mathbb{E}[Q] = q Q_S + (1-q) Q_W,$$

- $C_S, C_W$: per-request costs of strong and weak models.
- $Q_S, Q_W$: measured task quality of each model on the deployment distribution.
- $P_{\text{misroute}}$: probability the router sends a request beyond the weak model's capacity; $\lambda$: penalty (escalation cost or failure cost) [17].
- The router should choose the weak model only when $Q_W(\text{request}) \ge Q_{\text{bar}}$, the minimum acceptable quality; a confidence threshold must be calibrated on held-out data.

Latency per request is roughly $\text{TTFT} + n_{\text{out}} / \text{throughput}$ for the chosen model plus router overhead, where TTFT is time to first token and throughput is output tokens per second. On-device small models also eliminate network round-trip latency and can keep sensitive context local [15].

```python
def expected_unit_cost(q_strong, c_strong, c_weak, n_requests=1000,
                       misroute_rate=0.0, penalty=0.0):
    """Cost for n_requests, where costs are quoted per 1,000 requests."""
    return (n_requests / 1000) * (q_strong * c_strong + (1 - q_strong) * c_weak
                                  + misroute_rate * penalty)

# Per 1,000 requests: weak costs $0.20, strong costs $2.00.
cost_always_strong = expected_unit_cost(1.0, 2.00, 0.20)
cost_70_30 = expected_unit_cost(0.30, 2.00, 0.20)
cost_70_30_with_misroute = expected_unit_cost(0.30, 2.00, 0.20,
                                              misroute_rate=0.02, penalty=0.50)
print(round(cost_always_strong, 2), round(cost_70_30, 2), round(cost_70_30_with_misroute, 2))
# 2.0 0.74 0.75 (per 1,000 requests; 2% misroutes add $0.01)

def latency_seconds(ttft, output_tokens, throughput_tps, router=0.0):
    return router + ttft + output_tokens / throughput_tps

print(round(latency_seconds(0.05, 300, 120, router=0.01), 2), "s weak")
print(round(latency_seconds(0.35, 300, 40, router=0.01), 2), "s strong")
# 2.56 s weak, 7.86 s strong for 300 output tokens
```

> [!question]- Think first: Your learned router sends 30% of requests to a strong model and claims $q = Q_S = 90\%$ of requests could be handled by the weak model. In production, the router is overconfident: 5% of requests it routes to the weak model actually needed the strong model. Which metric must you monitor, and how would you change the routing rule?
> **Solution:** Monitor misroute rate and end-to-end task success (plus escalation rate), not just average cost or router confidence. A 5% misroute rate on 70% weak-routed traffic is 3.5% of all requests silently degraded. Tighten the threshold so the weak model is used only when calibrated confidence exceeds a higher bar, add an outcome verifier or cheap self-check, escalate suspicious outputs to the strong model, and retrain/calibrate the router on held-out traces that include its own past mistakes [17].

## 6. Putting it together: the full agent capability stack

The thirteen-chapter roadmap composes into one architecture. A multimodal encoder turns screenshots or documents into grounded tokens; memory and context engineering decide what evidence enters the prompt; tool schemas and MCP connect the reasoning loop to external actions; planning and reflection choose the next action and revise after failure; a coding harness executes edits only inside a sandbox with tests and policy gates; post-training moves repeated behavior from prompts into compact weights; and a router assigns each request to the cheapest model that meets the quality bar.

**Bad:** deploy a vision-enabled coding agent that writes directly to production repositories, trusts screenshots as ground truth, uses a small model to plan long-horizon tasks without verification, and fine-tunes on unredacted production logs with outcome-only rewards.

**Good:** isolate editing in a sandbox with fail-to-pass and regression tests; place a multimodal verifier between perception and action; use LoRA for cheap format adaptation and RLVR only against protected verifiers; route simple traffic to a calibrated SLM with an escalation path; keep diffs, prompts, model versions, and verifier outputs auditable; and evaluate with execution-based benchmarks plus pass^k reliability [7][8][17].

*Table 6: Stack-level design decisions and the verification evidence each requires [7][8][9][17].*

| Stack layer | Core design decision | Key verification evidence |
|---|---|---|
| Perception / generation | Modality encoder, fusion, diffusion/flow sampler | Task accuracy, spatial grounding, provenance checks |
| Coding loop | Workflow vs autonomous loop, sandbox policy | F2P/P2P tests, no test tampering, diff scope |
| Training | Prompt/RAG vs LoRA/QLoRA vs RLVR | Held-out improvement, regression evals, reward-hack audit |
| Deployment economics | SLM vs frontier routing, on-device vs API | Cost per successful task, latency, calibration/misroute rate |

## Key takeaways

- Vision Transformers tokenize an image as $N = HW/P^2$ patches plus a class token; a $224\times224$ image with $P=16$ yields 197 tokens, and attention cost grows quadratically with image resolution [2].
- CLIP aligns image and text embeddings through symmetric contrastive loss, enabling zero-shot classification, retrieval, and multimodal consistency checks [3].
- Diffusion models learn to predict noise added to data; DDIM gives deterministic accelerated sampling, classifier-free guidance trades diversity for prompt adherence, and flow matching learns a velocity field between noise and data [4][5][6].
- Coding agents are only as good as their verification harness: SWE-bench measures executable issue resolution with fail-to-pass and pass-to-pass tests, while Agentless shows a fixed localize–repair–validate pipeline can compete efficiently [7][8].
- LoRA trains low-rank adapters with $r(d+k)$ parameters per matrix (about 0.39% of a $4096\times4096$ projection at rank 8), and QLoRA quantizes the frozen base to 4 bits to reduce memory [9][10].
- RLVR with GRPO and process reward models can teach tool use and reasoning beyond imitation, but reward design and verifier integrity determine whether the model learns the task or games the metric [11][12][13].
- Small language models such as Phi-3 and Qwen3 fit routing, extraction, guardrails, subagent work, and edge execution when calibrated; cost-quality routing must monitor misroutes and task success, not just average cost [15][16][17].
- The full agent stack is multiplicative: each layer needs an executable or calibrated verifier, and a failure at any layer invalidates downstream work [7][17][18].

## Chapter exam

Pass bar: answer every question below from first principles; this exam aligns with the Day 6 solo pass standard in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00_Study_Plan]].

### Question 1

For a $384\times384\times3$ RGB image and ViT patch size $P=16$, compute the grid size, number of patch tokens including the class token, and the dimension of each flattened patch. How do attention compute and KV memory scale if the image is doubled to $768\times768$ at the same patch size?

> [!success]- Show solution
> **Answer:** Grid $= 384/16 = 24$, so $24\times24 = 576$ patches + 1 class token $= 577$ tokens. Each flattened patch is $16\cdot16\cdot3 = 768$ values. Doubling to $768\times768$ gives $48\times48 = 2304$ patches + 1 class token $= 2305$ tokens, about $4\times$ more tokens. Self-attention compute per layer scales as $O(n^2)$ so about $16\times$; KV cache memory scales linearly in $n$, so about $4\times$.
>
> **Why:** ViT patch count scales with image area; quadratic attention makes high-resolution multimodal inputs expensive, motivating cropping, tiling, or pooling [2].

### Question 2

Explain the difference between DDPM and DDIM sampling, and state what classifier-free guidance changes. For a linear schedule with $\bar{\alpha}_{500} = 0.25$ and clean value $x_0 = 3$, write the noisy sample at $t=500$ for noise $\epsilon = 0.2$.

> [!success]- Show solution
> **Answer:** DDPM uses a stochastic Markov reverse chain with many small steps; DDIM uses a non-Markovian deterministic (or partially stochastic) reverse update derived from the same noise predictor that can skip timesteps for faster sampling [4][5]. Classifier-free guidance combines an unconditional and a conditional noise prediction with scale $s$, pushing samples toward the prompt at the cost of diversity. The noisy sample is $x_{500} = \sqrt{\bar{\alpha}_{500}}\,x_0 + \sqrt{1-\bar{\alpha}_{500}}\,\epsilon = \sqrt{0.25}\cdot3 + \sqrt{0.75}\cdot0.2 = 1.5 + 0.1732 = 1.6732$.
>
> **Why:** Both DDPM and DDIM share the forward noising formula and trained denoiser; guidance modifies the reverse noise estimate, and DDIM decouples sampling from the Markov chain length [4][5].

### Question 3

A SWE-bench-style evaluation has 500 tasks. A candidate system resolves 220. Compute the resolution rate. Its patch for 40 tasks passes the fail-to-pass tests but breaks 12 existing regression tests. How should those 40 tasks be counted, and why?

> [!success]- Show solution
> **Answer:** Resolution rate $= 220/500 = 44\%$ only if the 220 pass both fail-to-pass and pass-to-pass tests; the 40 tasks that break regression tests must not count as resolved because SWE-bench requires passing both $F2P_i$ and $P2P_i$ [7]. Corrected resolved count is at most $220 - 40 = 180$ if those 40 were included in the 220 (or the rate is $(220)/(500)$ only after excluding all $P2P$ failures). Resolution requires the reported issue fixed without breaking existing behavior.
>
> **Why:** Execution-based evaluation uses both failing-before/passing-after tests and regression protection to prevent patches that fix one path while damaging others [7].

### Question 4

For a frozen weight matrix $W_0 \in \mathbb{R}^{4096 \times 4096}$ and LoRA rank $r=16$, $\alpha=32$: compute LoRA trainable parameters and the percentage of full fine-tuning parameters for one matrix. If rank is raised to 64, what changes? What extra memory savings does QLoRA add?

> [!success]- Show solution
> **Answer:** Trainable parameters $= r(d+k) = 16(4096+4096) = 16 \cdot 8192 = 131{,}072$. Full parameters $= 4096^2 = 16{,}777{,}216$. Percentage $= 131{,}072 / 16{,}777{,}216 = 0.78125\%$. At $r=64$, trainable parameters quadruple to $524{,}288$ ($3.125\%$) with greater adapter capacity. QLoRA stores the frozen base weights in 4-bit NF4 precision (with LoRA adapters in higher precision and paged optimizers), cutting base-weight memory roughly $4\times$ compared with 16-bit weights and enabling much larger base models on one GPU [9][10].
>
> **Why:** LoRA cost is linear in rank and in the sum of input/output dimensions, independent of the product $dk$; QLoRA reduces the frozen base storage without changing adapter parameter count [9][10].

### Question 5

Compare SFT with LoRA and RLVR for training a tool-calling support agent. Your agent has perfect tool-call format after SFT but fails to recover when a tool returns an error and sometimes calls the wrong tool on multi-turn requests. Which method would you try next and why? What verifier would you build?

> [!success]- Show solution
> **Answer:** SFT/LoRA can teach the output format and common trajectories, but imitation lacks exploration of failure recovery unless failures are represented in the data [1]. For recovery and tool-choice on multi-turn tasks, RLVR with GRPO is the natural next step because it samples trajectories and rewards actual outcomes; prepare prompts that include injected tool errors and multi-turn user turns, with rewards checking (a) final task correctness, (b) valid tool name and arguments, (c) recovery after injected error (no repeated invalid call, correct retry), and (d) format compliance. Build a verifier that executes tools in a simulated environment with deterministic error injection and checks the final state against task criteria; hold out unseen error types and monitor for format-only rewards or reward hacking [11][12][13].
>
> **Why:** SFT imitates; RL optimizes sampled behavior against a reward. Recovery behavior must be observable in the reward, and verifier coverage determines what the policy learns.

### Question 6

A service receives 100,000 requests per day. An always-strong policy costs USD 2.00 per 1,000 requests; a router sends 25% to the strong model and 75% to a weak model costing USD 0.20 per 1,000. Compute daily cost under both policies, savings, and the added cost if 3% of all requests are misrouted to the weak model and each misroute costs USD 0.80 in lost productivity. What quality metric should gate the decision?

> [!success]- Show solution
> **Answer:** Per 1,000 requests: always-strong is 2.00 USD; routed is $0.25(2.00) + 0.75(0.20) = 0.50 + 0.15 = 0.65$ USD. For 100,000 requests (100 units of 1,000): always-strong is 200 USD; routed is 65 USD; savings are 135 USD (67.5%). Misroute penalty: 3% of 100,000 is 3,000 requests times 0.80 USD = 2,400 USD, which dwarfs the savings; the router would be far worse economically unless misroute rate is tiny or cheap to escalate. Gate on task success / pass^k and calibrated misroute rate per request category, not average cost alone.
>
> **Why:** Routing economics must price failures, not only token costs. A tiny misroute rate on high-volume traffic can erase the savings; calibrate the router and add a verification or escalation path [17].

### Question 7

Design an end-to-end agent for triaging bug-report screenshots and proposing code fixes. List the model components, the verification gates, and one training strategy for each of two stages. How would you keep costs bounded with an SLM?

> [!success]- Show solution
> **Answer:** Components: (1) a vision encoder/VLM (ViT-based or projector fusion) transcribes the screenshot into structured bug evidence and checks it against the issue text; (2) a retrieval + repo-map layer localizes relevant files and failing tests; (3) a frontier coding model or fine-tuned coding adapter proposes a patch inside a sandbox; (4) a deterministic harness runs repro/F2P and regression tests, lint/types, and a diff policy gate; (5) an SLM router classifies simple requests (FAQ, duplicate ticket, log formatting) to cheap paths and routes complex ones to the frontier model; (6) a multimodal verifier checks that the proposed UI state after the fix matches the expected screenshot. Verification gates: screenshot-to-issue consistency check, sandbox test suite, test-tamper/secret checks, human approval before merge. Training: LoRA on verified (screenshot → structured bug report) pairs for the perception stage, and RLVR with GRPO against executable tests plus format checks for the coding stage. Cost control: calibrated SLM router with confidence threshold and escalation, caching repeated triage outputs, and cheap SLM summarizers for logs.
>
> **Why:** This composes the chapter's layers: multimodal grounding, executable verification, parameter-efficient adaptation, RLVR with protected verifiers, and calibrated routing — each layer paired with an evidence check [2][3][7][8][9][12][17].

## References

[1] Maarten Grootendorst and Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents: Visual Intuition for Reasoning, Multimodal, and Diffusion LLMs.* O'Reilly Media. ISBN 979-8-341-66269-8. Book blueprint Chapters 9–13 (Multimodal Understanding, Multimodal Generation, The Coding LLM Agent, Training/Fine-tuning LLM Agents, The SLM); all marked unavailable in the Early Release, so this chapter is a research-backed companion blueprint.

[2] Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, et al. (2020). *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.* arXiv:2010.11929. https://arxiv.org/abs/2010.11929 — introduces the Vision Transformer with patch tokens and large-scale pretraining.

[3] Alec Radford, Jong Wook Kim, Chris Hallacy, et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020. https://arxiv.org/abs/2103.00020 — introduces CLIP contrastive image–text pretraining and zero-shot transfer.

[4] Jonathan Ho, Ajay Jain, and Pieter Abbeel (2020). *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. https://arxiv.org/abs/2006.11239 — introduces DDPM forward noising and noise-prediction training objective.

[5] Jiaming Song, Chenlin Meng, and Stefano Ermon (2020). *Denoising Diffusion Implicit Models.* arXiv:2010.02502. https://arxiv.org/abs/2010.02502 — introduces deterministic non-Markovian DDIM sampling with fewer steps.

[6] Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, et al. (2022). *Flow Matching for Generative Modeling.* arXiv:2210.02747. https://arxiv.org/abs/2210.02747 — trains continuous normalizing flows with simulation-free flow-matching objectives.

[7] Carlos E. Jimenez, John Yang, Alexander Wettig, et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — execution-based benchmark of real repository issues with fail-to-pass and pass-to-pass tests.

[8] Chunqiu Steven Xia, Yinlin Deng, Soren Dunn, et al. (2024). *Agentless: Demystifying LLM-based Software Engineering Agents.* arXiv:2407.01489. https://arxiv.org/abs/2407.01489 — fixed localize–repair–validate software engineering pipeline compared with autonomous agents.

[9] Edward J. Hu, Yelong Shen, Phillip Wallis, et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — freezes pretrained weights and trains low-rank update matrices.

[10] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — 4-bit NormalFloat quantized base with LoRA adapters and paged optimizers.

[11] Zhihong Shao, Peiyi Wang, Qihao Zhu, et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — introduces Group Relative Policy Optimization (GRPO).

[12] DeepSeek-AI, Daya Guo, Dejian Yang, et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — reinforcement learning with verifiable rewards and GRPO for reasoning models.

[13] Hunter Lightman, Vineet Kosaraju, Yura Burda, et al. (2023). *Let's Verify Step by Step.* arXiv:2305.20050. https://arxiv.org/abs/2305.20050 — process reward models trained on step-level labels outperform outcome reward models for verification.

[14] Aman Madaan, Niket Tandon, Prakhar Gupta, et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* arXiv:2303.17651. https://arxiv.org/abs/2303.17651 — iterative self-feedback and revision without additional training.

[15] Marah Abdin, Jyoti Aneja, Hany Awadalla, et al. (2024). *Phi-3 Technical Report: A Highly Capable Language Model Locally on Your Phone.* arXiv:2404.14219. https://arxiv.org/abs/2404.14219 — compact model family trained on heavily curated data with a phone-local 3.8B variant.

[16] An Yang, Anfeng Li, Baosong Yang, et al. (2025). *Qwen3 Technical Report.* arXiv:2505.09388. https://arxiv.org/abs/2505.09388 — dense and mixture-of-experts model family with thinking modes and strong tool/agent support.

[17] Isaac Ong, Amjad Almahairi, Vincent Wu, et al. (2024). *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — trains routers from preference data to trade cost against response quality.

[18] Tianbao Xie, Danyang Zhang, Jixuan Chen, et al. (2024). *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments.* arXiv:2404.07972. https://arxiv.org/abs/2404.07972 — real desktop environment benchmark for multimodal computer-use agents.

**Next chapter:** [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/03_Multimodal_Understanding_And_Generation_Agents|05 — Multimodal understanding and generation agents]].
