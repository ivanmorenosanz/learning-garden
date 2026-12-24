---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8 — Book blueprint Chapters 9–10 (Multimodal Understanding and Multimodal Generation)"
  - "Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, et al. (2020) — An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale"
  - "Alec Radford, Jong Wook Kim, Chris Hallacy, et al. (2021) — Learning Transferable Visual Models From Natural Language Supervision"
  - "Xiaohua Zhai, Basil Mustafa, Alexander Kolesnikov, et al. (2023) — Sigmoid Loss for Language Image Pre-Training"
  - "Haotian Liu, Chunyuan Li, Qingyang Wu, et al. (2023) — Visual Instruction Tuning"
  - "Shuyan Zhou, Frank F. Xu, Hao Zhu, et al. (2023) — WebArena: A Realistic Web Environment for Building Autonomous Agents"
  - "Tianbao Xie, Danyang Zhang, Jixuan Chen, et al. (2024) — OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments"
  - "Fengji Zhang, Linquan Wu, Huiyu Bai, et al. (2024) — HumanEval-V: Benchmarking High-Level Visual Reasoning with Complex Diagrams in Coding Tasks"
  - "Jonathan Ho, Ajay Jain, Pieter Abbeel (2020) — Denoising Diffusion Probabilistic Models"
  - "Jiaming Song, Chenlin Meng, Stefano Ermon (2020) — Denoising Diffusion Implicit Models"
  - "Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, et al. (2022) — Flow Matching for Generative Modeling"
related:
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents — course index]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents|04 — Multimodal, coding, fine-tuning, and SLM agents]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/04_The_Coding_LLM_Agent_And_Sandboxed_Execution|06 — The coding LLM agent and sandboxed execution]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent benchmarks and archetypes]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Multimodal_Vision_Audio_And_World_Models|Multimodal vision, audio, and world models]]"
tags:
  - ai
  - agents
  - multimodal
  - vision
  - vit
  - clip
  - siglip
  - llava
  - gui-agents
  - computer-use
  - diffusion
  - flow-matching
  - illustrated-guide-to-ai-agents
created: 2026-12-24
updated: 2026-12-24
---

# 05 — Multimodal understanding and generation agents

> Up: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]] · Theme: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|02 — Agent Systems and Frontier Patterns]] · Prev: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/02_Multimodal_Coding_Finetuning_And_SLM_Agents|04 — Multimodal, coding, fine-tuning, and SLM agents]] · Next: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/04_The_Coding_LLM_Agent_And_Sandboxed_Execution|06 — The coding LLM agent and sandboxed execution]]

> [!abstract] Abstract
> Book blueprint Chapters 9 and 10 widen the agent interface from text to images, screenshots, audio, video, and generated media [1]. Perception rests on the Vision Transformer, which converts an image into $N = HW/P^2$ patch tokens for a transformer encoder [2], and on contrastive or sigmoid image–text alignment in CLIP [3] and SigLIP [4], which provide grounded visual embeddings; vision-language models such as LLaVA then project visual features into the language-model token stream and train on visual instruction data [5]. Computer-use agents close the perception–action loop on browsers and desktops, where WebArena [6], OSWorld [7], and HumanEval-V [8] measure grounded GUI control and diagram reasoning through execution-based or test-based validation. On the generation side, DDPM [9], DDIM [10], and flow matching [11] provide the denoising and velocity-field objectives behind image, video, and audio tools, and an agent must wrap every generated artifact in provenance checks and a multimodal verifier.

**In one sentence:** A multimodal agent turns pixels into a bounded sequence of projected patch tokens, grounds its actions in a screen or diagram, and treats generative diffusion or flow models as verifiable tools inside a closed inspect-and-revise loop.

**If you remember only one thing:** Resolution is the hidden token tax of multimodal agents: patch count scales with image area, attention cost scales quadratically in token count, and every click, chart, or generated image must pass an independent verifier before the agent trusts it.

> [!info] New to multimodal agents?
> Imagine a worker who reads only text being handed a photograph. First the photo is cut into a regular grid of small square tiles, like a mosaic; each tile is turned into a numeric token that the worker reads next to its words. For computer use, the worker looks at a screenshot of a browser or desktop and emits a coordinate to click, then looks at the new screenshot to see whether the click worked. For generation, the worker has a sketchbook tool that starts from pure random noise and erases a little noise on each step until a picture emerges; a good agent then looks at the picture and checks it against the original request before handing it over.

```mermaid
flowchart LR
    subgraph PER["Perception: understanding (Ch 9)"]
        PIX["Image / screenshot / diagram"] --> PATCH["ViT: split into P x P patches"]
        PATCH --> VENC["Vision encoder + projector"]
        TEXT["Text prompt + history"] --> LLM["LLM backbone"]
        VENC -->|"visual tokens"| LLM
        LLM -->|"grounded description, coordinates, plan"| ACT["Action / answer"]
    end
    subgraph GEN["Generation: synthesis as a tool (Ch 10)"]
        PROMPT["Conditioned prompt + constraints"] --> DENOISE["Diffusion / flow sampler"]
        DENOISE --> ART["Image / video / audio artifact"]
        ART --> VER["Multimodal verifier: spec, text, spatial checks"]
        VER -->|"reject with diagnosis"| DENOISE
        VER -->|"accept + provenance"| OUT["Delivered artifact"]
    end
    subgraph ENV["Grounded environment loop"]
        ACT --> ENVSTATE["Browser / desktop state: WebArena, OSWorld"]
        ENVSTATE -->|"new screenshot + reward/check"| PIX
    end
```

*Figure 1: Multimodal understanding and generation in an agent. Perception encodes images into projected patch tokens for the language backbone and grounds actions against an environment state; generation is invoked as a tool whose output is inspected by a verifier before acceptance [2][5][6][7][9].*

## 1. Vision encoders: from pixels to grounded tokens

Multimodal understanding starts with an encoder that converts raw pixels into a sequence the transformer can attend over. The two canonical families are the **Vision Transformer (ViT)**, a pure transformer over image patches [2], and dual image–text encoders such as **CLIP** [3] and **SigLIP** [4], which learn a shared embedding space where matching captions sit near their images.

### 1.1 ViT patch tokenization

ViT splits an image $\mathbf{X} \in \mathbb{R}^{H \times W \times C}$ into $N = HW/P^2$ non-overlapping $P \times P$ patches, flattens each patch, linearly projects it to width $D$, prepends a learnable class token, and adds positional embeddings [2]:

$$\mathbf{z}_0 = \left[\mathbf{x}_{\text{class}};\; \mathbf{x}_p^1 \mathbf{E};\; \mathbf{x}_p^2 \mathbf{E}; \dots; \mathbf{x}_p^N \mathbf{E}\right] + \mathbf{E}_{\text{pos}}, \qquad \mathbf{E} \in \mathbb{R}^{(P^2 C) \times D},\; \mathbf{E}_{\text{pos}} \in \mathbb{R}^{(N+1) \times D}.$$

- $\mathbf{X}$: input image with height $H$, width $W$, and $C$ color channels.
- $P$: square patch side length in pixels; $N = (H/P)(W/P)$ patches.
- $\mathbf{x}_p^i \in \mathbb{R}^{P^2 C}$: flattened pixel values of patch $i$.
- $\mathbf{E}$: shared linear projection from raw patch values to token width $D$.
- $\mathbf{x}_{\text{class}}$: learnable classification token whose final state feeds the task head.
- $\mathbf{E}_{\text{pos}}$: learned positional embedding preserving spatial order.

For the canonical $224 \times 224 \times 3$ ImageNet input with $P = 16$, the grid is $14 \times 14$, so there are $N = 196$ patches plus one class token, $197$ tokens, each patch carrying $16 \cdot 16 \cdot 3 = 768$ values. With large-scale pretraining, ViT matches or exceeds strong convolutional networks and transfers well to downstream tasks [2]. The cost consequence matters more for agents than the accuracy headline: doubling image side length quadruples token count and roughly sextuples attention work per layer because self-attention is $O(n^2)$ in sequence length.

### 1.2 CLIP and SigLIP image–text alignment

CLIP trains separate image and text encoders on image–caption pairs so that each image's embedding is closest to its caption within a batch [3]. After L2 normalization, with temperature $\tau$ and batch size $B$, the symmetric cross-entropy objective is

$$\mathcal{L}_{\text{CLIP}} = \frac{1}{2B}\sum_{i=1}^{B}\left[\log \frac{\exp(\mathbf{z}_i^{I\top}\mathbf{z}_i^T / \tau)}{\sum_{j=1}^{B}\exp(\mathbf{z}_i^{I\top}\mathbf{z}_j^T / \tau)} + \log \frac{\exp(\mathbf{z}_i^{T\top}\mathbf{z}_i^I / \tau)}{\sum_{j=1}^{B}\exp(\mathbf{z}_i^{T\top}\mathbf{z}_j^I / \tau)}\right],$$

- $B$: number of image–caption pairs per batch; each pair supplies one positive and $B-1$ in-batch negatives.
- $\mathbf{z}_i^I, \mathbf{z}_i^T$: normalized image and text embeddings for pair $i$.
- $\tau$: learned temperature controlling softmax sharpness.
- At inference, a zero-shot classifier encodes text prompts such as "a photo of a {class}" and assigns the class with the highest cosine similarity to the image [3].

**SigLIP** replaces the batch-coupled softmax with an independent sigmoid loss over every pair, using target label $y_{ij} = +1$ on the diagonal and $-1$ off-diagonal [4]:

$$\mathcal{L}_{\text{SigLIP}} = -\frac{1}{B}\sum_{i=1}^{B}\sum_{j=1}^{B}\log \sigma\!\left(y_{ij}\left(t\,\mathbf{x}_i \cdot \mathbf{y}_j + b\right)\right),$$

- $\mathbf{x}_i, \mathbf{y}_j$: normalized image and text embeddings.
- $t$: learned temperature; $b$: learned bias.
- $\sigma(\cdot)$: logistic sigmoid; the pairwise form removes the need for a global softmax normalization across the batch and enables efficient large-batch or chunked training [4].

For an agent, these encoders power image retrieval among screenshots, filtering candidate document pages, zero-shot routing of visual inputs, and consistency checks between a generated image and the text specification. They remain weak on fine-grained spatial relations and counting, so a VLM or dedicated detector is still needed for precise grounding.

*Table 1: Visual encoder families and their agent roles [2][3][4].*

| Encoder | Objective | Output for an agent | Typical agent use | Main limitation |
|---|---|---|---|---|
| ViT [2] | Supervised or self-supervised classification/features | Dense patch token sequence | Backbone inside a VLM or detector | Token count grows with image area |
| CLIP [3] | Symmetric contrastive cross-entropy | Image and text embeddings | Screenshot retrieval, zero-shot tagging, consistency scoring | Weak counting and spatial relations |
| SigLIP [4] | Pairwise sigmoid image–text loss | Image and text embeddings | Efficient large-scale embedding alignment | Still an embedding, not a spatial action policy |

```python
import numpy as np

def patchify(image, patch=16):
    """image: (H, W, C) -> (N, patch*patch*C) patches. H and W must divide by patch."""
    H, W, C = image.shape
    gh, gw = H // patch, W // patch
    assert H % patch == 0 and W % patch == 0
    view = image.reshape(gh, patch, gw, patch, C).transpose(0, 2, 1, 3, 4)
    return view.reshape(gh * gw, patch * patch * C)

def token_budget(height, width, channels=3, patch=16, extra_tokens=1):
    """Patch token count plus CLS/separator tokens for one image."""
    n_patches = (height // patch) * (width // patch)
    patch_dim = patch * patch * channels
    return n_patches, n_patches + extra_tokens, patch_dim

for res in (224, 448, 768):
    n, total, dim = token_budget(res, res)
    print(f"{res}x{res}: patches={n}, tokens={total}, patch_dim={dim}")
# 224x224: patches=196, tokens=197, patch_dim=768
# 448x448: patches=784, tokens=785, patch_dim=768
# 768x768: patches=2304, tokens=2305, patch_dim=768
```

> [!question]- Think first: A browser agent screenshots a $1280 \times 720$ viewport with ViT patch size 16, then tiles the screenshot into four $640 \times 360$ crops to read small UI text. Compare the visual token count of the full screenshot versus the four crops, and explain why cropping helps text reading but hurts global layout reasoning.
> **Solution:** The full $1280 \times 720$ screenshot gives $(1280/16)(720/16) = 80 \times 45 = 3{,}600$ patches, plus one class token, $3{,}601$ tokens. Four $640 \times 360$ crops give $4 \times (40 \times 22.5)$—but $360$ is not divisible by 16, so exact patching requires padding to $368$: $40 \times 23 = 920$ patches per crop, or $3{,}680$ patches total, roughly the same token count. Cropping does not reduce total tokens; it reallocates effective resolution if each crop is upscaled or encoded independently at higher effective pixel density, improving small-text legibility at the cost of losing coarse cross-region context and adding separate call overhead. A practical policy uses one downsampled global view for layout plus targeted crops for the region of interest.

## 2. Vision-language models and visual instruction tuning

A vision-language model (VLM) connects a vision encoder to a language model so that visual tokens and text tokens share one autoregressive context. **LLaVA** instantiates linear or MLP projection of CLIP visual features into the LLM embedding space and trains the model on multimodal instruction-following data generated from image–caption pairs and language-only instruction data [5]. The canonical late-fusion pattern is modular and cheap to adapt: keep a pretrained visual encoder, train a projector (and optionally the language backbone), and interleave projected visual tokens with text tokens.

### 2.1 Formal mechanics of projection and instruction tuning

Let the vision encoder produce $M$ patch features $\mathbf{f}_1, \dots, \mathbf{f}_M \in \mathbb{R}^{d_v}$ and let the projector be $g_\phi : \mathbb{R}^{d_v} \to \mathbb{R}^{d_{\text{LLM}}}$. The language model receives the sequence

$$\mathbf{H}_0 = \left[\mathbf{e}_{\text{sys}};\; g_\phi(\mathbf{f}_1); \dots; g_\phi(\mathbf{f}_M);\; \mathbf{e}_{u_1}; \dots; \mathbf{e}_{u_T}\right],$$

- $\mathbf{e}_{\text{sys}}, \mathbf{e}_{u_t}$: text token embeddings from the language model's embedding matrix.
- $g_\phi$: trainable projector, often a two-layer MLP with a GELU nonlinearity [5].
- $M$: number of visual tokens after any pooling or resampling; $T$: number of text tokens.
- The training objective is the standard next-token cross-entropy on assistant response tokens;

$$\mathcal{L}_{\text{VLM}}(\theta, \phi) = -\sum_{t=1}^{T_{\text{out}}} \log p_{\theta,\phi}\!\left(y_t \mid \mathbf{H}_0, y_{<t}\right),$$

- $\theta$: language backbone weights (frozen or partially fine-tuned in early stages, then jointly trained).
- $T_{\text{out}}$: number of supervised answer tokens; user prompt and visual tokens are masked from the loss.
- LLaVA-style visual instruction tuning improves multimodal conversational ability and grounding compared with text-only or simple caption-finetuned models [5].

### 2.2 Interleaved multimodal context budgets

An agent rarely sees one image. A multi-turn session accumulates screenshots, tool images, and text, and the context window must hold all of them. If turn $t$ carries $M_t$ visual tokens and $T_t$ text tokens, with $K$ reserved output tokens and system-prompt tokens $S$, the feasibility constraint is

$$\sum_{t=1}^{L}\left(M_t + T_t\right) + S + K \le C_{\text{ctx}}, \qquad M_t = \left\lceil \frac{H_t}{P}\right\rceil \left\lceil \frac{W_t}{P}\right\rceil,$$

- $L$: number of retained turns in the prompt.
- $C_{\text{ctx}}$: model context window in tokens.
- $M_t$: visual tokens for the image attached at turn $t$ (before any pooling or visual resampling).
- $S$: system, tool-schema, and memory-summary tokens; $K$: reserved answer/tool-call output tokens.
- Because visual tokens are usually not compressible by ordinary text trimming, an agent must explicitly evict old screenshots, downsample, or crop regions; retaining every screenshot in a long GUI session overflows the window quickly.

```mermaid
flowchart TB
    IMG["Screenshot at turn t: H x W"] --> GRID["Patch grid ceil(H/P) x ceil(W/P) = M_t visual tokens"]
    GRID --> PROJ["Projector g_phi maps d_v -> d_LLM"]
    PROJ --> SEQ["Interleaved token sequence in context window C_ctx"]
    SYS["System prompt + tool schemas: S tokens"] --> SEQ
    TXT["History + new user text: sum T_t tokens"] --> SEQ
    SEQ --> OUT["Reserved output / tool call: K tokens"]
    SEQ -->|"if total > C_ctx"| EVICT["Compress: evict old screenshots, pool patches, crop ROI, summarize text"]
    EVICT --> SEQ
```

*Figure 2: Interleaved multimodal context assembly. Visual tokens enter the same context window as text, so the agent must budget $S + \sum_t (M_t + T_t) + K \le C_{\text{ctx}}$ and evict or compress visual history before overflow [5].*

The atomic note [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|generative models, multimodal, and diffusion]] covers early fusion, cross-attention fusion, and tokenized fusion in depth. For agent engineering, projector-based late fusion dominates because it preserves an off-the-shelf high-quality LLM and requires training only a small connector on paired data [5].

> [!question]- Think first: A GUI agent keeps the last 8 screenshots, each $1024 \times 768$ at patch size 16, in a 32,768-token context with a 2,000-token system prompt and 512 reserved output tokens. Roughly how many text tokens remain for turn history, and what would you change first?
> **Solution:** Each screenshot has $(1024/16)(768/16) = 64 \times 48 = 3{,}072$ patches plus a class token, about $3{,}073$ visual tokens, so eight screenshots consume about $24{,}584$ tokens. Remaining budget is $32{,}768 - 2{,}000 - 512 - 24{,}584 = 5{,}672$ tokens of text. Change first: keep only the latest 2–3 screenshots at full resolution, store older steps as short structured text summaries, and downscale or crop the newest screenshot to the region of interest; this frees tens of thousands of tokens while preserving action history.

## 3. GUI and computer-use grounding: WebArena, OSWorld, and HumanEval-V

Computer-use agents observe a rendered environment—a web page or desktop screen—and emit low-level actions such as `click(x, y)`, `type(text)`, `scroll`, or `key` [6][7]. Unlike text tool calling, the observation is a pixel image and the action must be grounded to coordinates or UI elements, which introduces resolution, occlusion, and layout-shift failure modes.

### 3.1 Benchmarks and evaluation criteria

**WebArena** provides realistic self-hosted web environments spanning e-commerce, forums, maps, and content management, with functional-correctness evaluation: a task succeeds only if the final environment state satisfies programmatic checks, not if the agent's text sounds plausible [6]. **OSWorld** extends this to open-ended tasks on real desktop operating systems, where agents control mouse, keyboard, and applications and success is validated by executing evaluation scripts on the resulting environment state [7]. **HumanEval-V** evaluates coding tasks whose specifications require high-level visual reasoning over complex diagrams, testing whether a VLM can read non-trivial visual structure and translate it into working code [8].

If a benchmark has $N$ tasks and task $i$ succeeds when all $R_i$ checkers pass, the task success rate is

$$\text{Success@}1 = \frac{1}{N}\sum_{i=1}^{N}\prod_{r=1}^{R_i}\mathbb{1}\!\left[\text{checker}_{i,r}(\text{final state}) = \text{pass}\right],$$

- $N$: number of tasks in the benchmark split.
- $R_i$: number of independent state validators for task $i$; every one must pass.
- $\mathbb{1}[\cdot]$: indicator function; partial credit is usually not given in these benchmarks because a half-completed GUI state rarely matches the user's goal.
- Report reliability separately as pass@$k$ with retries versus pass^$k$ for consecutive consistency, as in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass^k and evaluation statistics]].

*Table 2: Grounded multimodal benchmarks and what they stress [6][7][8].*

| Benchmark | Environment | Observation | Success criterion | What it exposes |
|---|---|---|---|---|
| WebArena [6] | Self-hosted web sites | Screenshot + accessibility tree/text | Functional checks on final web state | Multi-step browsing, forms, cross-site navigation |
| OSWorld [7] | Real desktop VMs | Screenshot + optional UI tree | Evaluation scripts on resulting OS state | Open-ended app control, file and settings tasks |
| HumanEval-V [8] | Coding from diagrams | Diagram image + code specification | Executable unit tests on generated code | Visual reasoning over charts, flowcharts, geometry |

### 3.2 Coordinate grounding and screen-to-patch mapping

When a VLM emits coordinates, those coordinates refer to a normalized or pixel coordinate frame that must be mapped back to the environment's viewport. If the model sees an image resized from environment pixels $(W_{\text{env}}, H_{\text{env}})$ to model pixels $(W_{\text{in}}, H_{\text{in}})$, a predicted point $(x_m, y_m)$ maps to environment coordinates

$$\left(x_{\text{env}}, y_{\text{env}}\right) = \left(\frac{W_{\text{env}}}{W_{\text{in}}}\,x_m,\; \frac{H_{\text{env}}}{H_{\text{in}}}\,y_m\right).$$

- $(x_m, y_m)$: model-predicted click coordinate in input-image pixels.
- $(W_{\text{in}}, H_{\text{in}})$: dimensions of the screenshot actually passed to the VLM.
- $(W_{\text{env}}, H_{\text{env}})$: dimensions of the live browser or desktop viewport receiving the click.
- Off-by-scale errors silently click the wrong element; always verify by taking a post-action screenshot rather than assuming the action landed.

**Bad:** give the agent one downscaled $640 \times 360$ screenshot of a $1920 \times 1080$ desktop, accept raw pixel coordinates without rescaling, never re-screenshot, and trust the agent's claim that the settings dialog opened.

**Good:** record the input and environment dimensions, rescale coordinates explicitly, re-screenshot after every action, compare expected UI state against the observed screen with a verifier, and stop after bounded retries with an escalation to a human or an accessible-UI-text action path [7].

> [!warning] Production / technical rigor note
> Benchmark success on WebArena or OSWorld depends heavily on observation fidelity: whether the agent receives the raw screenshot only, an accessibility/DOM tree, or both, and whether viewport size matches training. Book-level discussions often show a single screenshot per step; real computer-use agents must handle scrolling, pop-ups, loading delays, focus changes, and invisible state. Always log input dimensions, coordinate transforms, action results, and post-action screenshots, because a wrong coordinate is indistinguishable from a wrong plan unless the environment observation is audited [6][7].

## 4. Generative models as agent tools: diffusion, flow matching, and verification

Blueprint Chapter 10 covers generation of images, video, audio, and other modalities [1]. An agent should treat a generative model as an action tool with a structured contract: a prompt plus constraints in, an artifact plus metadata and provenance out, and an independent verifier between generation and delivery.

### 4.1 DDPM, DDIM, and flow-matching objectives

A denoising diffusion probabilistic model (DDPM) defines a fixed forward Markov chain adding Gaussian noise to data $\mathbf{x}_0$ [9]:

$$q(\mathbf{x}_t \mid \mathbf{x}_0) = \mathcal{N}\!\left(\mathbf{x}_t;\; \sqrt{\bar{\alpha}_t}\,\mathbf{x}_0,\; (1 - \bar{\alpha}_t)\,\mathbf{I}\right), \qquad \bar{\alpha}_t = \prod_{s=1}^{t}(1-\beta_s),$$

- $\beta_s \in (0, 1)$: noise-variance schedule at step $s$.
- $\bar{\alpha}_t$: cumulative signal retention; as $t \to T$, $\bar{\alpha}_t \to 0$ and $\mathbf{x}_T$ approaches standard Gaussian noise.
- A network $\boldsymbol{\epsilon}_\theta(\mathbf{x}_t, t)$ predicts the added noise using the simplified objective

$$\mathcal{L}_{\text{DDPM}} = \mathbb{E}_{t, \mathbf{x}_0, \boldsymbol{\epsilon}}\!\left[\left\|\boldsymbol{\epsilon} - \boldsymbol{\epsilon}_\theta\!\left(\sqrt{\bar{\alpha}_t}\mathbf{x}_0 + \sqrt{1-\bar{\alpha}_t}\boldsymbol{\epsilon},\; t\right)\right\|^2\right].$$

**DDIM** keeps the same trained noise predictor but replaces the stochastic Markov reverse step with a non-Markovian update that can skip timesteps [10]. With the single-step clean estimate $\hat{\mathbf{x}}_0 = (\mathbf{x}_t - \sqrt{1-\bar{\alpha}_t}\,\boldsymbol{\epsilon}_\theta)/\sqrt{\bar{\alpha}_t}$, the deterministic DDIM step to an earlier $t' < t$ is

$$\mathbf{x}_{t'} = \sqrt{\bar{\alpha}_{t'}}\,\hat{\mathbf{x}}_0 + \sqrt{1-\bar{\alpha}_{t'}}\,\boldsymbol{\epsilon}_\theta(\mathbf{x}_t, t).$$

- $\hat{\mathbf{x}}_0$: denoiser's implied clean sample at step $t$.
- $t'$: earlier timestep in a shortened sampling schedule, often 20–50 steps instead of $T = 1000$ [10].
- **Classifier-free guidance** sharpens prompt adherence using scale $s > 1$: $\tilde{\boldsymbol{\epsilon}} = \boldsymbol{\epsilon}_\theta(\mathbf{x}_t,\varnothing,t) + s\,[\boldsymbol{\epsilon}_\theta(\mathbf{x}_t,c,t) - \boldsymbol{\epsilon}_\theta(\mathbf{x}_t,\varnothing,t)]$, where $c$ is the text condition and $\varnothing$ denotes the unconditional condition.

**Flow matching** trains a velocity field $\mathbf{v}_\theta(\mathbf{x}_t, t)$ along a simple interpolant between noise $\mathbf{x}_0$ and data $\mathbf{x}_1$, commonly $\mathbf{x}_t = (1-t)\mathbf{x}_0 + t\mathbf{x}_1$ with target velocity $\mathbf{x}_1 - \mathbf{x}_0$ [11]:

$$\mathcal{L}_{\text{FM}} = \mathbb{E}_{t \sim \mathcal{U}[0,1],\; \mathbf{x}_0, \mathbf{x}_1}\!\left[\left\|\mathbf{v}_\theta(\mathbf{x}_t, t) - (\mathbf{x}_1 - \mathbf{x}_0)\right\|^2\right].$$

- $\mathbf{x}_0$: noise sample at $t=0$; $\mathbf{x}_1$: data sample at $t=1$.
- Sampling integrates the learned ordinary differential equation from noise to data, and the continuous-time formulation avoids a fixed discrete noise schedule.

*Table 3: Generative tool formulations and agent-integration implications [9][10][11].*

| Formulation | Training target | Sampler behavior | Tool-contract parameter | Agent failure to guard against |
|---|---|---|---|---|
| DDPM [9] | Added noise $\boldsymbol{\epsilon}$ | Stochastic reverse chain, many steps | Steps, seed, guidance scale | Slow loops and non-reproducible seeds |
| DDIM [10] | Same noise predictor | Deterministic non-Markovian, skippable | Step schedule, $\eta$, seed | Quality collapse at very few steps |
| Classifier-free guidance | Conditional + unconditional noise | Guided update with scale $s$ | Guidance scale $s$ | Over-saturated prompt-following artifacts at high $s$ |
| Flow matching [11] | Velocity between noise and data | ODE integration | Solver, step count, guidance | Solver and timestep schedule mismatch |

```python
import numpy as np

# Toy linear-beta schedule plus one deterministic DDIM jump and one flow-matching step.
T = 1000
betas = np.linspace(1e-4, 0.02, T)
alpha_bar = np.cumprod(1.0 - betas)

t = 499  # zero-based index for timestep 500
x0 = np.array([2.0])
eps = np.array([0.5])
x_t = np.sqrt(alpha_bar[t]) * x0 + np.sqrt(1 - alpha_bar[t]) * eps
x0_hat = (x_t - np.sqrt(1 - alpha_bar[t]) * eps) / np.sqrt(alpha_bar[t])
x_prev = np.sqrt(alpha_bar[0]) * x0_hat + np.sqrt(1 - alpha_bar[0]) * eps
print(f"DDIM x0_hat={x0_hat[0]:.4f}, x_t'={x_prev[0]:.4f}")

# Flow matching: learn/apply straight velocity from noise x_noise to data x_data.
x_noise, x_data = np.array([0.0]), np.array([1.0])
for step in range(4):
    t_frac = step / 4
    x_t_flow = (1 - t_frac) * x_noise + t_frac * x_data
    v = x_data - x_noise  # perfect velocity for the linear interpolant
    x_noise = x_t_flow + v * (1 / 4)
print(f"Flow-matching endpoint approx={x_noise[0]:.3f}")
```

For an agent, generation belongs inside a closed loop: generate a chart, UI asset, or image; inspect it with a multimodal verifier against the textual specification; regenerate or edit if requirements fail; attach provenance metadata (content credentials or watermarks where appropriate) and require human review for consequential outputs. A generated artifact is never verified evidence on its own.

**Bad:** call an image-generation tool, deliver the first artifact without inspecting it, and assume the chart's axis labels, numbers, or UI text are correct because the image looks polished.

**Good:** pass explicit layout and text constraints to the tool, run a multimodal verifier that checks rendered text, numeric values, and spatial relations against the spec, retry with a revised prompt or inpainting on failure, and record model version, seed, guidance scale, and verifier output with the artifact [9][10][11].

```python
import numpy as np

def multimodal_router(width, height, patch, text_tokens, system_tokens,
                      output_tokens, ctx_limit, n_images=1,
                      fax_cost=0.0, local_cost=0.0):
    """Estimate visual token load and pick a route: compact local VLM vs frontier VLM."""
    grid_h, grid_w = (height + patch - 1) // patch, (width + patch - 1) // patch
    visual_tokens = grid_h * grid_w + 1  # + CLS/separator
    total = n_images * visual_tokens + text_tokens + system_tokens + output_tokens
    fits = total <= ctx_limit
    route = "local-vlm" if fits and total < 0.5 * ctx_limit else "frontier-vlm"
    return {
        "grid": (grid_h, grid_w),
        "visual_tokens_per_image": visual_tokens,
        "total_context_tokens": total,
        "fits_context": fits,
        "route": route if fits else "needs-crop-or-pool",
        "attention_terms_ratio_vs_224": ((grid_h * grid_w + 1) / 197.0) ** 2,
    }

print(multimodal_router(1024, 768, 16, text_tokens=800,
                        system_tokens=1200, output_tokens=512,
                        ctx_limit=32768))
# {'grid': (48, 64), 'visual_tokens_per_image': 3073, 'total_context_tokens': 5585,
#  'fits_context': True, 'route': 'local-vlm', 'attention_terms_ratio_vs_224': 243.33}
```

> [!question]- Think first: An agent generates a 4-panel infographic with a diffusion tool. The verifier reads the image and reports that panel 3 has the wrong label even though the prompt named all four labels. What should the agent do next, and which metadata must be stored for debugging?
> **Solution:** Do not simply regenerate the entire image and hope; use the verifier's local diagnosis to perform a targeted edit (inpainting or region-conditioned regeneration of panel 3), or regenerate with a stricter layout-constrained prompt, then re-verify all four panels. The generation loop is closed only when the verifier passes the full specification, not when a plausible image appears. Store model identifier and version, prompt and negative prompt, seed, guidance scale, step schedule and solver, resolution, any edit mask, verifier outputs, and provenance metadata so a failure can be reproduced and audited [9][10][11].

## 5. Composing the multimodal agent loop

A production multimodal agent combines three distinct contracts: a perception contract (what image is passed, at what resolution, with what coordinate transform), a reasoning contract (how visual tokens fit the context budget and how visual evidence is cited), and a generation contract (which generative tool is invoked, with what constraints and verification). Keep these contracts separate so that a change in screenshot resolution, projector pooling, or sampling steps has a localized, testable effect.

*Table 4: Multimodal agent contracts and the tests that protect them [5][6][7].*

| Contract | Key parameters | Verification test | Silent failure mode |
|---|---|---|---|
| Perception | Input resolution, patch size, transform | Post-action screenshot and coordinate round-trip check | Off-by-scale clicks, unreadable small text |
| Context budget | Visual tokens per image, eviction policy | Token accounting before each model call | Truncated history or dropped screenshots |
| Generation | Model, seed, steps, guidance, constraints | Multimodal verifier plus provenance metadata | Polished but wrong text, numbers, or layout |

## Key takeaways

- ViT splits an image into $N = HW/P^2$ patches; a $224 \times 224$ image with $P=16$ is $196$ patches plus a class token, and attention compute grows quadratically with token count [2].
- CLIP aligns image and text embeddings with symmetric contrastive loss; SigLIP replaces the batch softmax with a pairwise sigmoid loss, enabling efficient large-batch alignment [3][4].
- LLaVA-style VLMs project vision features into the LLM token stream and train on visual instruction data, making projector-based late fusion the modular default for agent perception [5].
- Visual tokens compete with text for the same context window; long GUI sessions must evict, summarize, crop, or pool screenshots rather than retaining every frame [5].
- WebArena and OSWorld evaluate computer-use agents by final environment state, not textual plausibility, and HumanEval-V stresses diagram-to-code visual reasoning [6][7][8].
- Coordinate grounding requires explicit input-to-environment rescaling and post-action screenshot verification; a wrong click looks identical to a wrong plan without observation auditing [7].
- DDPM, DDIM, and flow matching define the training objectives behind generative tools; agent loops should wrap generation in specification checks, targeted revision, provenance, and human review for consequential artifacts [9][10][11].
- Multimodal agent contracts—perception, context budget, and generation—should be separated and independently tested to prevent silent failures [5][7].

## Chapter exam

Pass bar: answer every question below from first principles; this exam aligns with the Day 7 solo pass standard in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00_Study_Plan]].

### Question 1

For a $512 \times 512 \times 3$ RGB image with ViT patch size $P=16$, compute the grid size, the number of patch tokens including the class token, and the flattened dimension of each patch. If the image is resized to $1024 \times 1024$, how do token count, per-layer attention work, and KV memory change?

> [!success]- Show solution
> **Answer:** Grid $= 512/16 = 32$, so $32 \times 32 = 1{,}024$ patches plus one class token $= 1{,}025$ tokens. Each flattened patch has $16 \cdot 16 \cdot 3 = 768$ values. Resizing to $1024 \times 1024$ gives $64 \times 64 = 4{,}096$ patches plus one class token $= 4{,}097$ tokens, about $4\times$ more tokens. Attention work per layer scales about $16\times$ (quadratic in sequence length), while KV cache memory scales about $4\times$ (linear in token count).
>
> **Why:** Patch count scales with image area, so high-resolution screenshots are expensive for both compute and KV memory and motivate cropping, pooling, or tiling [2].

### Question 2

Explain how CLIP and SigLIP differ in their training objective and why an agent might prefer one over the other for retrieval versus fine-grained grounding.

> [!success]- Show solution
> **Answer:** CLIP uses a symmetric softmax cross-entropy over the batch, so each image competes with all captions in the batch and the loss couples all pairs through normalization [3]. SigLIP computes an independent pairwise sigmoid loss over every image–text pair with diagonal positive and off-diagonal negative labels, removing the global softmax and allowing memory-efficient chunked computation at large batch sizes [4]. Both produce aligned embeddings useful for retrieval, zero-shot tagging, and consistency scoring; neither alone solves fine-grained spatial grounding or counting, for which an agent needs a VLM or detector with coordinate-aware output.
>
> **Why:** The loss form changes computational scaling and batch coupling, not the fact that embeddings encode global semantics more than precise pixel locations [3][4].

### Question 3

A VLM receives 6 screenshots per request, each $800 \times 600$ at patch size 16, plus a 1,500-token system prompt, 4,000 tokens of text history, and 600 reserved output tokens. The context window is 32,768 tokens. Does it fit? If not, propose two concrete mitigations and compute the resulting token count for one of them.

> [!success]- Show solution
> **Answer:** Each screenshot has $(800/16)(600/16) = 50 \times 37.5$—$600$ is not divisible by 16, so padded to $608$ gives $50 \times 38 = 1{,}900$ patches plus one class token, $1{,}901$ visual tokens. Six screenshots cost $11{,}406$ tokens; total $= 11{,}406 + 1{,}500 + 4{,}000 + 600 = 17{,}506$ tokens, which fits under $32{,}768$ (window could fit up to about 16 screenshots). If screenshots were $1024 \times 768$ at $3{,}073$ tokens each, six would cost $18{,}438$ and total $24{,}538$, still fitting but leaving little room. Mitigations when tight: keep only the latest two full screenshots and summarize older ones as text; pool patches $2 \times 2$ to reduce visual tokens by $4\times$; crop to the active region of interest. Keeping two full screenshots costs $2 \times 1{,}901 = 3{,}802$, so total becomes $3{,}802 + 1{,}500 + 4{,}000 + 600 = 9{,}902$ tokens.
>
> **Why:** Visual tokens share the context budget with text and cannot be trimmed by text-only pruning; explicit eviction and downsampling restore feasibility [5].

### Question 4

A browser agent operates a $1440 \times 900$ viewport but receives a downscaled $720 \times 450$ screenshot. The VLM predicts a click at $(360, 225)$ in the input image. Where does the click land in environment pixels? What verification step should follow, and why is the round-trip check important?

> [!success]- Show solution
> **Answer:** Scale factors are $1440/720 = 2$ horizontally and $900/450 = 2$ vertically, so environment coordinates are $(720, 450)$. After clicking, take a fresh screenshot and verify that the intended element or state change actually occurred. The round-trip check matters because a coordinate-transform bug, stale layout, delayed rendering, or pop-up produces a plausible screenshot where the agent's narrative says the action succeeded; without post-action visual verification the failure is silent [6][7].
>
> **Why:** Grounding is a geometric contract between model input resolution and live environment resolution; verifying only the text plan cannot catch a mis-scaled click [7].

### Question 5

Describe the difference between DDPM, DDIM, and flow-matching sampling. With $\bar{\alpha}_{t} = 0.36$ and $\bar{\alpha}_{t'} = 0.04$, clean estimate $\hat{\mathbf{x}}_0 = 4$, predicted noise $\boldsymbol{\epsilon}_\theta = 0.3$, compute the deterministic DDIM step $\mathbf{x}_{t'}$.

> [!success]- Show solution
> **Answer:** DDPM uses a stochastic Markov reverse chain with many small denoising steps [9]. DDIM uses the same trained noise predictor but a non-Markovian deterministic (or partially stochastic) update that can skip timesteps for fast sampling [10]. Flow matching learns a continuous-time velocity field along an interpolant between noise and data and samples by ODE integration [11]. For DDIM: $\mathbf{x}_{t'} = \sqrt{\bar{\alpha}_{t'}}\,\hat{\mathbf{x}}_0 + \sqrt{1-\bar{\alpha}_{t'}}\,\boldsymbol{\epsilon}_\theta = \sqrt{0.04}\cdot 4 + \sqrt{1-0.04}\cdot 0.3 = 0.2 \cdot 4 + \sqrt{0.96}\cdot 0.3 \approx 0.8 + 0.2939 = 1.0939$.
>
> **Why:** All three share the idea of transporting noise to data, but the sampler structure determines step count, determinism, and the guidance interface exposed to an agent tool contract [9][10][11].

### Question 6

A coding assistant is asked to convert a photographed flowchart (given as an image) into Python. Which benchmark category does this resemble, and what pipeline and verification steps should the agent use? Name two failure modes specific to diagram-to-code tasks.

> [!success]- Show solution
> **Answer:** This resembles HumanEval-V, which evaluates high-level visual reasoning over complex diagrams in coding tasks [8]. Pipeline: transcribe the diagram structure into an explicit intermediate representation (nodes, edges, conditions, labels), verify the transcription against the image (including a second pass or zoomed crops), generate code from the structured representation, then execute unit tests derived from the diagram's specification inside a sandbox. Failure modes include misreading a condition direction or arrow, misrecognizing labels or operators, missing an edge, and code that passes tests but violates an unrendered constraint; guard with diagram-to-structure verification, executable tests, and human review of ambiguous symbols.
>
> **Why:** Vision encoders plus a language model can produce fluent code from a misread diagram; an explicit intermediate representation and execution-based checks catch transcription errors [5][8].

### Question 7

Design a multimodal agent that turns a user's screenshot of a broken dashboard into a fixed UI component. List the model components, context-budget controls, generation tools if any, and verification gates. How would you prevent an off-by-scale coordinate or a hallucinated chart label from reaching production?

> [!success]- Show solution
> **Answer:** Components: VLM with ViT/CLIP-style encoder and projector for screenshot understanding; text LLM for planning and code edits; optional diffusion/image tool only for mockups, not source of truth; a verifier VLM or deterministic renderer for post-fix comparison. Context controls: crop to the broken widget, cap visual tokens per turn, summarize earlier screenshots as text, reserve output tokens. Verification gates: screenshot-to-issue consistency check, coordinate round-trip test if the agent interacts with a UI, sandboxed code execution with tests, rendered-diff check comparing the fixed component against expected state, and human approval before merge. Prevent off-by-scale errors with explicit input/environment dimension metadata and post-action screenshots; prevent hallucinated labels by extracting text from the DOM or deterministic source rather than trusting generated imagery, and by running a verifier that checks rendered text against the spec [5][6][7][9].
>
> **Why:** The safest multimodal agent separates grounded perception, executable verification, and optional generative assistance; each artifact has an independent check before it affects production [5][7].

## References

[1] Maarten Grootendorst and Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents: Visual Intuition for Reasoning, Multimodal, and Diffusion LLMs.* O'Reilly Media. ISBN 979-8-341-66269-8. Book blueprint Chapters 9–10 (Multimodal Understanding and Multimodal Generation); marked unavailable in the Early Release, so this chapter is a research-backed companion blueprint.

[2] Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, et al. (2020). *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.* arXiv:2010.11929. https://arxiv.org/abs/2010.11929 — introduces the Vision Transformer with patch tokens and large-scale pretraining.

[3] Alec Radford, Jong Wook Kim, Chris Hallacy, et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020. https://arxiv.org/abs/2103.00020 — introduces CLIP contrastive image–text pretraining and zero-shot transfer.

[4] Xiaohua Zhai, Basil Mustafa, Alexander Kolesnikov, et al. (2023). *Sigmoid Loss for Language Image Pre-Training.* arXiv:2303.15343. https://arxiv.org/abs/2303.15343 — introduces SigLIP pairwise sigmoid image–text loss without global softmax normalization.

[5] Haotian Liu, Chunyuan Li, Qingyang Wu, et al. (2023). *Visual Instruction Tuning.* arXiv:2304.08485. https://arxiv.org/abs/2304.08485 — introduces LLaVA, projector-based vision-language fusion, and visual instruction tuning.

[6] Shuyan Zhou, Frank F. Xu, Hao Zhu, et al. (2023). *WebArena: A Realistic Web Environment for Building Autonomous Agents.* arXiv:2307.13854. https://arxiv.org/abs/2307.13854 — realistic web environments with functional-correctness evaluation for autonomous agents.

[7] Tianbao Xie, Danyang Zhang, Jixuan Chen, et al. (2024). *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments.* arXiv:2404.07972. https://arxiv.org/abs/2404.07972 — real desktop environment benchmark with execution-based validation for computer-use agents.

[8] Fengji Zhang, Linquan Wu, Huiyu Bai, et al. (2024). *HumanEval-V: Benchmarking High-Level Visual Reasoning with Complex Diagrams in Coding Tasks.* arXiv:2410.12381. https://arxiv.org/abs/2410.12381 — coding benchmark requiring visual reasoning over complex diagrams.

[9] Jonathan Ho, Ajay Jain, and Pieter Abbeel (2020). *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. https://arxiv.org/abs/2006.11239 — introduces DDPM forward noising and noise-prediction training objective.

[10] Jiaming Song, Chenlin Meng, and Stefano Ermon (2020). *Denoising Diffusion Implicit Models.* arXiv:2010.02502. https://arxiv.org/abs/2010.02502 — introduces deterministic non-Markovian DDIM sampling with fewer steps.

[11] Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, et al. (2022). *Flow Matching for Generative Modeling.* arXiv:2210.02747. https://arxiv.org/abs/2210.02747 — trains continuous normalizing flows with simulation-free flow-matching objectives.

**Next chapter:** [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/04_The_Coding_LLM_Agent_And_Sandboxed_Execution|06 — The coding LLM agent and sandboxed execution]].
