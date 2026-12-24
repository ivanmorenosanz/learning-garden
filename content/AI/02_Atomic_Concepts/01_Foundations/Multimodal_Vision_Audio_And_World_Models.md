---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Dosovitskiy et al. (2020) — An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale"
  - "Radford et al. (2021) — Learning Transferable Visual Models From Natural Language Supervision"
  - "Zhai et al. (2023) — Sigmoid Loss for Language Image Pre-Training"
  - "Liu et al. (2023) — Visual Instruction Tuning"
  - "Huang et al. (2018) — Music Transformer"
  - "Ho, Jain, and Abbeel (2020) — Denoising Diffusion Probabilistic Models"
  - "Lipman et al. (2022) — Flow Matching for Generative Modeling"
  - "Zhang et al. (2024) — HumanEval-V: Benchmarking High-Level Visual Reasoning with Complex Diagrams"
  - "Xie et al. (2024) — OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks"
  - "Zhou et al. (2023) — WebArena: A Realistic Web Environment for Building Autonomous Agents"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative Models, Multimodal, and Diffusion]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]"
tags:
  - ai
  - multimodal
  - vision
  - clip
  - vit
  - audio
  - world-models
created: 2026-12-24
updated: 2026-12-24
---

# Multimodal Vision, Audio, and World Models

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: 01 — Foundations and core models

> [!abstract] Abstract
> Multimodal models replace modality-specific pipelines with a shared token vocabulary: images become sequences of patches [1], audio becomes spectrogram frames, and text stays a token stream so one Transformer attends across all of them. Vision-language pretraining aligns an image encoder and a text encoder through contrastive objectives, either the softmax InfoNCE of CLIP [2] or the pairwise sigmoid loss of SigLIP [3], while visual instruction tuning adds a lightweight projector and trains the language model to follow instructions grounded in images [4]. Generative multimodal systems extend this token interface to audio and music via relative-attention Transformers [5], to video via diffusion [6] and flow matching [7], and to agentic world models that predict the next latent state for planning. Evaluation spans visual coding [8], web navigation [10], and open-ended computer-use tasks [9].

**In one sentence:** Multimodal models turn every modality into a token sequence tokenized by a modality-specific encoder, align modalities with contrastive or generative objectives, and then spend a fixed context budget on image, audio, and text tokens inside one Transformer.

**If you remember only one thing:** An image is expensive in context tokens (hundreds to thousands per image), so resolution, tiling, and token compression dominate the accuracy-versus-latency trade-off in every vision-language system.

## 1. Intuition and formal definitions

A Transformer only consumes vectors indexed by position. To process an image, audio clip, or video, the system first converts raw signals into a sequence of embeddings and then treats those embeddings exactly like text tokens. The design questions are (a) how to tokenize each modality without losing the information the task needs, (b) how to align representations across modalities so that "a dog on a skateboard" and its pixels share geometry, and (c) how to keep the resulting token budget affordable when an image costs hundreds of tokens.

```mermaid
flowchart LR
  IMG["Image H x W x C"] --> PATCH["Patchify into P x P patches"]
  PATCH --> VIT["Vision encoder: ViT / CLIP / SigLIP"]
  TXT["Text tokens"] --> TE["Text encoder"]
  VIT --> ALIGN["Contrastive alignment: InfoNCE or sigmoid"]
  TE --> ALIGN
  VIT --> PROJ["Projector / resampler"]
  PROJ --> LLM["Language model with interleaved tokens"]
  TXT --> LLM
  AUD["Audio / music spectrogram"] --> AT["Audio Transformer"]
  AT --> LLM
  LLM --> OUT["Grounded answer, code, or action"]
```
*Figure 1: A general multimodal stack: modality encoders tokenize inputs, contrastive pretraining aligns them, and a projector feeds them into a language model or action policy.*

### 1.1 Vision Transformer patch tokenization

The Vision Transformer (ViT) splits an image $x \in \mathbb{R}^{H \times W \times C}$ into $N = HW / P^2$ non-overlapping patches of size $P \times P$, flattens each patch into a vector of length $P^2 C$, and linearly projects it to hidden dimension $D$ [1]:

$$
z_0 = [x_{\text{class}};\, x_p^1 E;\, x_p^2 E;\, \dots;\, x_p^N E] + E_{\text{pos}}, \qquad E \in \mathbb{R}^{(P^2 C) \times D}.
$$

| Symbol | Meaning |
| --- | --- |
| $H, W, C$ | Image height, width, and channels |
| $P$ | Patch size (16 or 14 in standard ViT variants) |
| $N = HW/P^2$ | Number of patch tokens |
| $D$ | Transformer hidden dimension |
| $E$ | Shared linear patch-embedding matrix |
| $x_{\text{class}}$ | Learnable classification token prepended to the sequence |
| $E_{\text{pos}}$ | Learnable positional embeddings |

A 224x224 image with $P = 16$ yields $N = 196$ patch tokens plus one class token, so 197 tokens; with $P = 14$ it yields 256 patch tokens. Self-attention costs $O(N^2 D)$ per layer, so halving patch size quadruples attention compute. ViT's central empirical finding is that strong data pretraining (JFT-300M scale or larger) overcomes its weaker inductive bias relative to convolutional networks; with small datasets, convolutions still win because locality and translation equivariance are built in [1].

### 1.2 CLIP contrastive pretraining

CLIP trains an image encoder $f_I$ and a text encoder $f_T$ on $N$ matched image-text pairs per batch, normalizing embeddings and computing cosine logits scaled by a learned temperature $\tau$ [2]. With $I_i = f_I(\text{image}_i) / \lVert f_I(\text{image}_i) \rVert$ and $T_j = f_T(\text{text}_j) / \lVert f_T(\text{text}_j) \rVert$, the symmetric InfoNCE loss is:

$$
\mathcal{L}_{\text{CLIP}} = -\frac{1}{2N}\sum_{i=1}^{N}\left[ \log \frac{\exp(\tau\, I_i^{\top} T_i)}{\sum_{j=1}^{N}\exp(\tau\, I_i^{\top} T_j)} + \log \frac{\exp(\tau\, T_i^{\top} I_i)}{\sum_{j=1}^{N}\exp(\tau\, T_i^{\top} I_j)} \right].
$$

| Symbol | Meaning |
| --- | --- |
| $I_i, T_j$ | L2-normalized image and text embeddings |
| $\tau$ | Learnable inverse temperature (logit scale) |
| $N$ | Batch size; every other item in the batch is a negative |
| First term | Image-to-text softmax cross-entropy |
| Second term | Text-to-image softmax cross-entropy |

Zero-shot classification works by embedding class names as text prompts (for example `"a photo of a {class}"` and an ensemble of prompt templates) and choosing the class whose text embedding has the highest cosine similarity with the image embedding [2]. The batch softmax couples every example to every other example, which makes CLIP sensitive to batch size and requires all-gather or chunked contrastive implementations at scale.

### 1.3 SigLIP sigmoid pairwise loss

SigLIP removes the global softmax over the batch and replaces it with an independent pairwise sigmoid loss [3]:

$$
\mathcal{L}_{\text{sig}} = -\frac{1}{N}\sum_{i=1}^{N}\sum_{j=1}^{N} \log \sigma\left( y_{ij}\,(z_{ij} + b) \right), \qquad z_{ij} = \tau\, I_i^{\top} T_j,
$$

where $y_{ij} = +1$ when pair $(i,j)$ is matched and $y_{ij} = -1$ otherwise, $b$ is a learned bias, and $\sigma$ is the logistic sigmoid. Each pair is an independent binary classification problem, so the loss does not require a synchronized global normalization; this enables very large batches with memory-efficient chunked implementations and avoids coupling unrelated examples. SigLIP tends to outperform CLIP at similar compute, especially when the batch is large but cannot hold full pairwise matrices across devices [3].

> [!question]- Think first: Why does SigLIP need a learnable bias $b$ in its pairwise loss, while CLIP's softmax loss does not need one?
> **Solution:** In a pairwise sigmoid loss, the model must know the prior odds that a random image-text pair matches, which is $1 : (N-1)$ and depends on batch size; without a bias the loss would push all logits toward the negative side as $N$ grows. The bias $b$ shifts the decision threshold to compensate for the huge negative-to-positive ratio. CLIP's softmax normalizes over the batch automatically, so it has no explicit bias.

### 1.4 Visual instruction tuning with LLaVA

LLaVA connects a pretrained ViT vision encoder to a pretrained language model through a lightweight linear projector, then fine-tunes the language model to follow visual instructions [4]. The input sequence interleaves text tokens and projected visual tokens; the causal language-modeling loss is computed only on the assistant's text response. Training proceeds in two stages: (1) **feature alignment**, where the vision encoder and language model are frozen and only the projector is trained on image-caption pairs to map visual features into the language embedding space; and (2) **visual instruction tuning**, where the projector and language model are jointly trained on multimodal instruction-following data synthesized by a strong text-only LLM from captions and bounding boxes, covering conversations, detailed descriptions, and complex reasoning [4]. LLaVA-1.5 replaces the linear projector with a two-layer MLP and uses a 336x336 ViT-L/14 input, producing 24x24 = 576 visual tokens per image. LLaVA-NeXT expands this with AnyRes tiling: a high-resolution image is split into a base tile plus grid crops, each encoded separately, yielding up to about 2880 visual tokens (four tiles plus a base) before compression. The exact token count is a deployment decision that must be matched to the LLM context window and to the number of conversation turns.

> [!question]- Think first: In LLaVA-style training, why is the language-modeling loss computed only on assistant text tokens while image tokens and user text tokens are masked?
> **Solution:** The model should learn to generate the response conditioned on the image and instruction, not to predict the image patches or the user's prompt. Masking image and user tokens prevents the next-token loss from wasting capacity reconstructing continuous visual embeddings and focuses supervision on grounded answer tokens. Predicting image tokens would also teach a copy objective unrelated to instruction following.

### 1.5 Audio and music transformers

Audio is typically converted to a log-mel spectrogram and sliced into frames that a Transformer treats as tokens. **Music Transformer** [5] models long piano performances by replacing absolute positional attention with relative positional attention, reducing the memory cost of long sequences from $O(L^2 D)$ to $O(L D)$ for the positional term and enabling coherent generation over thousands of note events. Relative attention computes logits from $\mathbf{q}_i^{\top}\mathbf{k}_j$ plus a learned relative-position term that depends on $i - j$, so local timing patterns and long-range repetition structure can be represented at different scales. The same tokenization-and-attention recipe applies to speech recognition, text-to-speech, and audio captioning, with frame rate and spectrogram hop length trading temporal resolution against sequence length.

### 1.6 World models and generative video

A **world model** learns the dynamics of an environment as a latent conditional distribution $p(z_{t+1} \mid z_t, a_t)$ over compressed states $z_t$, with observation model $p(o_t \mid z_t)$. An agent can roll out hypothetical futures in latent space to plan actions without interacting with the real environment. Modern generative video models instantiate a related idea with diffusion [6] or flow matching [7] over video latents, conditioning on text or action tokens and denoising a sequence of frame latents. Diffusion models learn a denoising network $\epsilon_\theta(x_t, t)$ that reverses a noising Markov chain [6]; flow matching learns a velocity field $v_\theta(x_t, t)$ transporting a simple prior to the data distribution along near-straight paths [7]. The practical bottleneck for world models is not the objective but long-horizon consistency: small errors in predicted dynamics compound over rollout steps, so evaluation requires trajectory-level metrics rather than per-frame visual quality.

### 1.7 Multimodal benchmarks

Benchmarks must isolate the skill of interest. **HumanEval-V** tests high-level visual reasoning by asking models to write Python code that reproduces or manipulates complex visual diagrams and plots, scored with executable unit tests [8]. **OSWorld** evaluates multimodal computer-use agents on open-ended real desktop tasks in real operating-system environments, emphasizing multi-step interaction with GUIs, file systems, and applications [9]. **WebArena** provides reproducible self-hosted web environments for autonomous web agents performing realistic tasks across sites and tools [10]. These benchmarks share a property: success depends on perception, grounding, planning, and action execution together, so a model with strong VQA scores can still fail because of weak token grounding or brittle action interfaces.

## 2. Internal mechanics (deep dive)

```mermaid
flowchart LR
  REQ["User request with images"] --> SEL["Select relevant images"]
  SEL --> RES["Choose resolution and tiling strategy"]
  RES --> ENC["Patchify and encode images to tokens"]
  ENC --> BUD["Estimate prompt token budget"]
  BUD --> CHK{"Total tokens fit context window?"}
  CHK -->|No| CMP["Compress tokens, crop regions, or retrieve fewer images"]
  CMP --> BUD
  CHK -->|Yes| LLM["Prefill interleaved image and text tokens"]
  LLM --> GEN["Generate answer, code, or action"]
```
*Figure 2: Token-budget control loop for interleaved vision-language inference.*

### 2.1 Patch tokenization and token budgets in code

```python
import numpy as np

def vit_token_count(height, width, patch, channels=3, cls_token=True):
    """Number of tokens fed to a ViT encoder for a single image."""
    assert height % patch == 0 and width % patch == 0
    n = (height // patch) * (width // patch)
    return n + (1 if cls_token else 0)

def patchify(image, patch):
    """image: [H, W, C] -> patches: [N, patch*patch*C]."""
    H, W, C = image.shape
    assert H % patch == 0 and W % patch == 0
    blocks = image.reshape(H // patch, patch, W // patch, patch, C)
    # move patch rows and cols next to N first, then flatten each patch
    blocks = blocks.transpose(0, 2, 1, 3, 4).reshape(-1, patch * patch * C)
    return blocks

img = np.random.randn(336, 336, 3)
for p in (14, 16):
    print(f"patch {p}: {vit_token_count(336, 336, p)} tokens")
patches = patchify(img, 14)
print("patch matrix shape:", patches.shape)  # (576, 588)
```

The patch count is $24 \times 24 = 576$ for a 336x336 image at patch size 14, and the flatten dimension is $14 \times 14 \times 3 = 588$. Doubling resolution to 672x672 with the same patch size yields 2304 tokens, quadrupling both attention compute and LLM prefill length for the image portion.

```python
import numpy as np

def clip_infonce(image_emb, text_emb, tau=20.0):
    """Symmetric CLIP loss with normalized [N, D] embeddings."""
    I = image_emb / np.linalg.norm(image_emb, axis=1, keepdims=True)
    T = text_emb / np.linalg.norm(text_emb, axis=1, keepdims=True)
    logits = tau * I @ T.T
    n = len(I)
    labels = np.arange(n)
    # numerically stable cross-entropy over rows and columns
    def ce(logits, labels):
        m = logits.max(axis=1, keepdims=True)
        logp = logits - m - np.log(np.exp(logits - m).sum(axis=1, keepdims=True))
        return -logp[np.arange(len(labels)), labels].mean()
    return 0.5 * (ce(logits, labels) + ce(logits.T, labels))

def siglip_loss(image_emb, text_emb, tau=20.0, bias=-10.0):
    I = image_emb / np.linalg.norm(image_emb, axis=1, keepdims=True)
    T = text_emb / np.linalg.norm(text_emb, axis=1, keepdims=True)
    logits = tau * I @ T.T + bias
    y = 2 * np.eye(len(I)) - 1  # +1 on diagonal, -1 elsewhere
    return np.logaddexp(0, -y * logits).mean()

rng = np.random.default_rng(0)
img_e, txt_e = rng.normal(size=(8, 16)), rng.normal(size=(8, 16))
print("CLIP loss:", round(clip_infonce(img_e, txt_e), 4),
      "SigLIP loss:", round(siglip_loss(img_e, txt_e), 4))
```

The two losses differ in normalization: CLIP subtracts a log-sum-exp over the entire batch row, while SigLIP applies `logaddexp(0, -y*z)` elementwise. At $N = 8$, the diagonal positive pair must beat 7 negatives in CLIP; in SigLIP each of the 64 pairs is judged independently, with the bias shifting the prior toward negative.

### 2.2 Token budget arithmetic for interleaved multimodal prompts

*Table 1: Vision-language pretraining and alignment objectives.*

| Model / method | Vision encoder | Alignment objective | Text side | Token cost per image | Main strength |
| --- | --- | --- | --- | --- | --- |
| ViT | Patch Transformer | Supervised classification (or masked pretraining) | None | 197 at 224/16, 577 at 336/14 | Strong image backbone at scale |
| CLIP | ViT or ResNet | Symmetric InfoNCE softmax | CLIP text Transformer | Not applicable (embedding only) | Zero-shot classification and retrieval |
| SigLIP | ViT | Pairwise sigmoid loss with bias | Text Transformer | Not applicable (embedding only) | Memory-efficient large-batch training |
| LLaVA-1.5 | ViT-L/14 (336) | MLP projector + next-token loss | LLaMA/Vicuna decoder | 576 | Open visual instruction following |
| LLaVA-NeXT | ViT with AnyRes | Tiled projector + next-token loss | Decoder | Up to about 2880 | High-resolution detail and OCR |

*Table 2: Multimodal benchmark targets and what failure they expose.*

| Benchmark | Modality and environment | Task format | Scoring | Exposes |
| --- | --- | --- | --- | --- |
| HumanEval-V [8] | Diagrams, plots, charts | Generate Python code from visual spec | Unit tests on rendered output | Visual reasoning and code grounding |
| OSWorld [9] | Screenshots and desktop OS | Multi-step GUI computer use | Task-specific executable checks | Perception-action loops, error recovery |
| WebArena [10] | Web pages and browser tools | Realistic web tasks | Programmatic state assertions | Long-horizon web planning and tool use |
| VQA-style accuracy suites | Natural images and questions | Short answers | Exact or llm-judge match | Basic recognition, weak on agency |

A 128K-token context window with 576 tokens per image holds roughly 200 images at full LLaVA-1.5 resolution before any text, but attention prefill cost scales quadratically in total tokens and KV-cache memory scales linearly. Interleaved documents with many images therefore require token compression (resamplers, pooling, or tiled token merging) or retrieval that selects only the relevant images.

> [!question]- Think first: A document question-answering system inserts 40 screenshots at 576 tokens each into a 32K-context model. What breaks first, and what are two architectural fixes?
> **Solution:** The image tokens alone consume about 23,040 tokens, leaving minimal room for text and pushing prefill attention cost and KV memory sharply upward; the model may also lose information in the middle of the long sequence. Fixes are to compress visual tokens per image (projector pooling or resampler) and to retrieve or route only the screenshots relevant to the question instead of including all 40.

## 3. Cross-domain links

Patch tokenization is the visual analogue of subword tokenization in [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]], and the attention and KV-cache mechanics that make image tokens expensive are derived in [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]. Generative image and video models share their objectives with [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative Models, Multimodal, and Diffusion]], which develops diffusion and flow matching in detail. Multimodal agent evaluation connects to [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]] and to [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]], because screenshot grounding and action interfaces determine agent reliability. For serving and latency constraints of long multimodal prompts, see [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]].

## 4. Traps and troubleshooting

| Symptom | Likely cause | Diagnostic | Fix |
| --- | --- | --- | --- |
| Poor OCR on small text | Image downsampled below legibility before patchify | Inspect rendered resolution and patch coverage | Increase resolution, use AnyRes tiling, or crop regions |
| Zero-shot CLIP predicts wrong class | Prompt wording mismatch with pretraining distribution | Compare class prompt templates | Use prompt ensembles, calibrate bias/threshold |
| Contrastive loss stalls at high batch | Temperature collapsed or negatives too easy | Log logit scale and positive-negative margin | Learn $\tau$ with clamping, add hard negatives, use SigLIP loss |
| Model ignores image content | Language prior dominates training data | Ablate image tokens (input only text) | Balance instruction data, add caption-only and contrastive tasks |
| Video world model drifts | Compounding rollout error | Measure error versus horizon | Teacher forcing during training, uncertainty-aware rollouts, shorter plans |
| Music model loses long structure | Absolute positional attention limited | Compare long-sequence loss | Relative attention or local-global attention, larger context training |

## 5. Expert judgment

Use **CLIP/SigLIP embeddings** when you need cheap image-text search, zero-shot tagging, or a frozen vision backbone for retrieval; prefer SigLIP when training at large batch with limited memory. Use **end-to-end vision-language instruction tuning (LLaVA-style)** when tasks require open-ended grounding, dialogue, or reasoning over images and you can afford hundreds of visual tokens per image. Use **pixel-level or screenshot agents** only with explicit action interfaces, sandboxing, and trajectory-level evaluation, because benchmark scores like OSWorld and WebArena expose execution reliability rather than captioning ability. Use **diffusion or flow-matching video world models** for simulation and content generation when visual realism matters, but not as drop-in planners unless long-horizon consistency is measured; for control and planning, compact latent dynamics models with explicit uncertainty are often more sample-efficient and interpretable.

## 6. Active recall

### Question 1 — Patch count and cost

A 448x448 RGB image is fed to a ViT with patch size 16 and no class token. How many tokens does it produce, and what happens to self-attention FLOPs if patch size is reduced to 8?

> [!success]- Show solution
> **Answer:** At patch 16, $N = (448/16)^2 = 28^2 = 784$ tokens. At patch 8, $N = (448/8)^2 = 56^2 = 3136$ tokens, four times as many, so quadratic self-attention FLOPs scale by $4^2 = 16$ per layer while embedding dimension per token drops from $16^2 \times 3 = 768$ to $8^2 \times 3 = 192$.

### Question 2 — CLIP versus SigLIP loss

Explain why SigLIP's pairwise objective scales better to very large batches and why its bias term depends on batch size.

> [!success]- Show solution
> **Answer:** CLIP computes a softmax across all rows and columns, so the loss couples every pair in the batch and typically requires gathering all embeddings for a global normalization; SigLIP evaluates each of the $N^2$ pairs as an independent binary logistic problem, allowing chunked computation and local accumulation without global normalization. The negative-to-positive ratio is $N-1$ to 1, so the optimal threshold shifts as the batch grows; the learnable bias $b$ absorbs that log-odds prior.

### Question 3 — LLaVA training stages

Why does LLaVA freeze the vision encoder and LLM in stage 1 and only train the projector, before joint instruction tuning in stage 2?

> [!success]- Show solution
> **Answer:** The projector maps ViT features into the LLM's embedding space, and at initialization the two representation spaces are unrelated. Training only the projector on caption pairs is cheap and avoids disturbing pretrained visual or language representations that could be damaged by noisy gradients early in training. Once the projector is aligned, joint instruction tuning can adapt both the LLM and projector to follow grounded instructions using far less data than training either component from scratch.

### Question 4 — Token budget decision

A customer wants a document AI that reads 20 scanned pages per query, each page containing text and one chart, on a 32K context model. Recommend an architecture and justify the token budget.

> [!success]- Show solution
> **Answer:** Use a vision-language model with OCR text extraction for the text-heavy portions and selective image crops for charts, not full-page images at high resolution. Twenty full-page LLaVA-NeXT images at about 2880 tokens each exceed 57K tokens before text, while compressed page thumbnails lose small chart labels; extracting text with OCR and passing only chart regions at 576 tokens each keeps the prompt near 12K to 16K tokens with legible visual detail.

### Question 5 — World model failure

Why does a latent world model that achieves low one-step prediction loss still fail as a planner, and what training or evaluation change helps?

> [!success]- Show solution
> **Answer:** One-step loss averages over next-state predictions under states visited in the training distribution, while planning rolls out many steps and feeds the model its own imperfect predictions, causing distribution shift and compounding error. Fixes include multi-step rollout losses with scheduled sampling, training on states drawn from the model's own rollouts plus corrections, and evaluating task success or trajectory divergence over the horizon the planner actually uses rather than single-step MSE.

## References

[1] Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov et al. (2020). *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.* arXiv:2010.11929. https://arxiv.org/abs/2010.11929 — Patch-based image tokenization and Vision Transformer scaling behavior.

[2] Alec Radford, Jong Wook Kim, Chris Hallacy et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020. https://arxiv.org/abs/2103.00020 — CLIP symmetric InfoNCE pretraining and zero-shot classification via prompt ensembles.

[3] Xiaohua Zhai, Basil Mustafa, Alexander Kolesnikov et al. (2023). *Sigmoid Loss for Language Image Pre-Training.* arXiv:2303.15343. https://arxiv.org/abs/2303.15343 — SigLIP pairwise sigmoid loss with learned bias for large-batch efficiency.

[4] Haotian Liu, Chunyuan Li, Qingyang Wu et al. (2023). *Visual Instruction Tuning.* arXiv:2304.08485. https://arxiv.org/abs/2304.08485 — LLaVA projector alignment, GPT-4-generated multimodal instruction data, and instruction tuning.

[5] Cheng-Zhi Anna Huang, Ashish Vaswani, Jakob Uszkoreit et al. (2018). *Music Transformer.* arXiv:1809.04281. https://arxiv.org/abs/1809.04281 — Relative attention for coherent long-sequence music generation.

[6] Jonathan Ho, Ajay Jain, and Pieter Abbeel (2020). *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. https://arxiv.org/abs/2006.11239 — Denoising diffusion objective and sampling.

[7] Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu et al. (2022). *Flow Matching for Generative Modeling.* arXiv:2210.02747. https://arxiv.org/abs/2210.02747 — Conditional flow matching for continuous generative modeling.

[8] Fengji Zhang, Linquan Wu, Huiyu Bai et al. (2024). *HumanEval-V: Benchmarking High-Level Visual Reasoning with Complex Diagrams in Coding Tasks.* arXiv:2410.12381. https://arxiv.org/abs/2410.12381 — Executable code generation benchmark grounded in complex visual diagrams.

[9] Tianbao Xie, Danyang Zhang, Jixuan Chen et al. (2024). *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments.* arXiv:2404.07972. https://arxiv.org/abs/2404.07972 — Real-environment computer-use agent benchmark.

[10] Shuyan Zhou, Frank F. Xu, Hao Zhu et al. (2023). *WebArena: A Realistic Web Environment for Building Autonomous Agents.* arXiv:2307.13854. https://arxiv.org/abs/2307.13854 — Reproducible realistic web environments for autonomous agents.
