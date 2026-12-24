---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch — phases/12-multimodal-ai (lessons 01–25)"
  - "Dosovitskiy et al. (2020), An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale, arXiv:2010.11929"
  - "Radford et al. (2021), Learning Transferable Visual Models From Natural Language Supervision, arXiv:2103.00020"
  - "Ho, Jain & Abbeel (2020), Denoising Diffusion Probabilistic Models, arXiv:2006.11239"
  - "Lipman et al. (2022), Flow Matching for Generative Modeling, arXiv:2210.02747"
  - "Xie et al. (2024), OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments, arXiv:2404.07972"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG architecture and lifecycle]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - multimodal
  - vision-language
  - vlm
  - video
  - audio
  - embodied-ai
  - rag
created: 2026-12-22
updated: 2026-12-24
---

# 03 — Multimodal AI, VLMs, and embodied models

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI|Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI]] · Prev: [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]] · Next: [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills|01 — Tools, protocols, MCP, A2A, and skills]]

> [!abstract] Abstract
> Multimodal models convert pixels, video frames, audio waveforms, and robot actions into sequences a transformer can consume, then choose where and how the modalities meet [1][2]. This chapter reconstructs the repository's `phases/12-multimodal-ai` lessons across five design axes: late connectors (BLIP-2 Q-Former, LLaVA MLP), gated cross-attention on a frozen LLM (Flamingo), shared-vocabulary early fusion (Chameleon, Emu3), and continuous two-loss hybrids (Transfusion, Show-o, Janus-Pro). It then covers resolution handling (AnyRes, M-RoPE, NaFlex, patch-n'-pack), video and audio token budgets, embodied vision-language-action models, document understanding, ColPali-style vision-native retrieval, and computer-use agents. The unifying empirical finding is that encoder quality, data quality, and language-model capacity dominate connector cleverness, while token budgets and safety boundaries determine whether a multimodal system is deployable [1][2].

**In one sentence:** Multimodal AI turns pixels, video frames, audio waveforms, and actions into the same token stream a language model already understands, then builds bridges — connectors, gated cross-attention, shared vocabularies, and generative decoders — so one model can see, hear, read, and act.

**If you remember only one thing:** The whole multimodal design space reduces to one question: when do modalities meet? Every architecture in this chapter is a different answer — late connector (LLaVA), gated cross-attention (Flamingo), shared-vocabulary early fusion (Chameleon), or two-loss continuous-diffusion hybrid (Transfusion).

> [!info] New to multimodal AI?
> Imagine translating a painting into a paragraph a writer can read. A vision encoder first cuts the canvas into a grid of small tiles and turns each tile into a vector — like describing every patch in a secret shorthand. CLIP teaches those patch descriptions to align with captions by playing a matching game on millions of image–text pairs. A connector is the translator sitting between the art critic (vision encoder) and the novelist (language model); early fusion hands both of them one shared alphabet, while late fusion keeps two separate alphabets and translates at the boundary.

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|01 — Transformers, attention, and scaling]] — attention, cross-attention, positional encodings, and KV cache.
- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations|02 — Computer vision and audio foundations]] — convolutions, ViT intuition, spectrograms, and mel features.
- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow|02 — Generative models: VAE, GAN, diffusion, and flow]] — VQ-VAE, diffusion, and flow matching.
- [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]] — embeddings, retrieval, and evaluation.
- [[AI/01_Courses/RAG_Mastery/RAG|RAG & Embeddings]] — the vault's deeper retrieval track that lessons 23 and 24 build on.

## Theory anchors

Deep theory and math live in the canonical atomic concepts; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG architecture and lifecycle]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and contextual retrieval]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and vector search]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|Multi-agent systems and autonomy]]
- [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/01_Core_Agent_Modules/01_Agent_Memory_Architectures_And_Context_Engineering|Agent memory architectures and context engineering]]

```mermaid
flowchart TD
    P["Image patches from a frozen ViT"] --> Q{"Connector choice"}
    Q -->|"Q-Former queries (BLIP-2)"| QF["32 learnable queries attend over patches"]
    Q -->|"Two-layer MLP (LLaVA)"| MP["Project patches into LLM hidden width"]
    Q -->|"Perceiver resampler plus gate (Flamingo)"| PR["64 latents then tanh-gated cross-attention"]
    QF --> LLM["Frozen or tuned LLM"]
    MP --> LLM
    PR --> LLM
    P --> EF{"Early fusion option"}
    EF -->|"Shared VQ vocabulary (Chameleon)"| SV["Text and image tokens in one vocabulary"]
    SV --> LLM
```

*Figure 1: The multimodal connector decision space. Patches from a vision encoder can flow through a query transformer, a linear/MLP projector, gated cross-attention, or a shared vocabulary, and each choice changes token count, training stability, and what the language model can attend to [1][2].*

## 1. From pixels to tokens: ViT, CLIP, BLIP-2, and Flamingo

A transformer consumes a sequence of vectors. The multimodal problem starts with turning an image into such a sequence, then teaching an image encoder and a text encoder to agree on a shared space, then connecting that space to a language model.

### Vision Transformer patch tokens

`phases/12-multimodal-ai/01-vision-transformer-patch-tokens/code/main.py` models the ViT geometry with `ViTConfig(name, image_size, patch_size, hidden, depth, heads, registers, cls_token)` and a `ZOO` of canonical encoders [1]:

| Encoder | Resolution | Patch | Hidden | Depth | Heads | Special |
| --- | --- | --- | --- | --- | --- | --- |
| ViT-B/16 | 224 | 16 | 768 | 12 | 12 | CLS token |
| ViT-L/14 CLIP | 336 | 14 | 1024 | 24 | 16 | CLS token |
| DINOv2 ViT-g/14 | 224 | 14 | 1536 | 40 | 24 | 4 register tokens |
| SigLIP SO400m/14 | 378 | 14 | 1152 | 27 | 16 | 4 registers, no CLS |
| Qwen2.5-VL ViT | 896 | 14 | 1280 | 32 | 16 | native high resolution |

*Table 1: Canonical vision encoders modeled in lesson 01. Smaller patches and higher resolution yield more visual tokens and better OCR/detail at quadratic attention cost [1].*

`grid_shape(image_size, patch_size)` returns `(H/P, W/P)`; `seq_length(cfg)` adds a CLS token if configured. For a 224×224 image with 16×16 patches, the grid is 14×14 and the sequence is 196 patches plus CLS. The patch embedding is a linear projection of each flattened patch (`patch_embed_params`); `pos_embed_params` accounts for learned position embeddings; `cls_register_params` accounts for CLS and register tokens. `block_params`, `total_params`, and `flops_per_forward` compute the rest, and `patch_toy_image` walks a toy 8×8 image through flatten, project, and position add.

> [!note] Formal definition
> **Patch token count and attention cost.** For an image of height $H$ and width $W$ split into patches of size $P \times P$, the visual token sequence length is
> $$N_{\text{patches}} = \frac{H}{P} \cdot \frac{W}{P}, \qquad N_{\text{tokens}} = N_{\text{patches}} + \mathbb{1}[\text{CLS}] + N_{\text{reg}}.$$
> Here $P$ is the patch side length, $\mathbb{1}[\text{CLS}]$ indicates a class token, and $N_{\text{reg}}$ counts optional register tokens. Self-attention per layer costs $O(N_{\text{tokens}}^2 d)$ in FLOPs, so doubling either image dimension quadruples token count and roughly quadruples attention work.

The core tension: smaller patches and higher resolution produce more visual tokens, improving OCR and fine-grained detail at quadratic attention cost. Register tokens give the model scratch space that absorbs global information without corrupting patch features, which is why DINOv2 and SigLIP use them. `print_config` compares parameter and FLOP budgets across the zoo.

### CLIP and contrastive alignment

`phases/12-multimodal-ai/02-clip-contrastive-pretraining/code/main.py` builds CLIP and SigLIP losses from first principles: `normalize(v)` and `cosine(a, b)` place image and text vectors on the unit sphere; `similarity_matrix(images, texts, tau)` produces the $N \times N$ matrix $S_{ij} = \cos(\text{image}_i, \text{text}_j) / \tau$; `log_sum_exp(row)` computes the numerically stable normalization denominator; `infonce_loss(S)` computes the symmetric cross-entropy where the diagonal is the positive pair and off-diagonal entries are negatives [2]. `sigmoid(x)` and `sigmoid_loss(S, bias=0.0)` implement the SigLIP variant: each pair is an independent binary classification instead of a softmax over the row. `zero_shot_classify(image, class_texts)` compares image embeddings to text-prompt embeddings and takes the argmax; `demo_infonce`, `demo_shuffled`, `demo_zero_shot`, and `demo_prompt_ensemble` show the loss dropping, zero-shot accuracy emerging, and prompt ensembles stabilizing it.

CLIP trained on 400M web image–caption pairs with no supervised labels [2]. The temperature $\tau$ controls softmax sharpness; CLIP learns $\log(1/\tau)$ and clips it to avoid collapse. SigLIP swaps softmax for pairwise sigmoid loss and a learnable bias, avoiding the global normalization bottleneck and scaling better across devices. The zero-shot ceiling is real: CLIP classification is excellent on visual concepts present in its pretraining text distribution and weaker on fine-grained or out-of-distribution labels.

### BLIP-2 Q-Former and MiniGPT projector

`phases/12-multimodal-ai/03-blip2-qformer-bridge/code/main.py` models the first bridge between a frozen image encoder and a frozen language model: `make_patches()` creates toy visual patch embeddings; `make_queries()` creates a fixed set of learnable query vectors (`NUM_QUERY = 8` in the toy; production BLIP-2 uses 32). `cross_attention(queries, patches)` lets queries attend over patches (queries supply Q, patches supply K and V); `linear_project(xs, W)` projects selected features to LLM hidden dimension. `top_patches_per_query(attn, k=3)` and `summarize_attention(attn)` expose which patches each query attends to; `demo_untrained` and `demo_biased` compare uniform attention from untrained queries with structured attention after training.

BLIP-2 keeps the ViT and LLM frozen and trains only the Q-Former — roughly 188M parameters of bridge — in a two-stage recipe: representation learning with image-text contrastive, matching, and generation objectives; then generative learning with the frozen LLM. InstructBLIP makes the Q-Former instruction-aware. MiniGPT-4 took the simpler route: freeze encoder and LLM and train only a linear projector, ancestor of LLaVA's two-layer MLP.

### Flamingo gated cross-attention and the Perceiver resampler

`phases/12-multimodal-ai/04-flamingo-gated-cross-attention/code/main.py` implements DeepMind's Flamingo design: `perceiver_resampler(patches, num_latents, num_blocks=2)` compresses a variable-length patch sequence into a fixed number of visual tokens; in Flamingo, $K = 64$ latents pass through 6 resampler blocks, so a 196-patch image and a 900-patch image both leave as 64 tokens of dimension 1024. `gated_cross_attention_step(text_hidden, visual_tokens, alpha)` computes a gated cross-attention layer whose update is $\tanh(\alpha) \cdot \text{cross\_attention}(\cdots)$ added to the text residual. `interleaved_mask(sequence)` builds the masked cross-attention mask for arbitrarily interleaved image and text sequences. `demo_resampler`, `demo_gate`, and `demo_interleaved_mask` show the resampler shape, gate behavior at $\alpha = 0$, and mask structure.

The gate is the key trick for preserving a frozen LLM: at initialization $\alpha = 0$, so $\tanh(\alpha) = 0$ and the visual branch contributes exactly zero — the pretrained text model starts unchanged and learns to open the gate gradually. Flamingo inserts gated cross-attention every $M = 4$ LLM layers while keeping the LLM frozen. Masked cross-attention lets a later image token attend only to images seen so far, supporting in-context few-shot prompts with several image–caption examples. OpenFlamingo and Otter are open descendants.

> [!question]- Think first: why does Flamingo initialize the gating scalar `alpha` to zero instead of a small positive value?
> **Solution:** A zero gate makes the visual branch exactly zero at step 0, so the frozen LLM's outputs and gradients are identical to the pretrained text model. As training proceeds, the gate opens smoothly and the model learns how much visual evidence to inject. A positive initial value would perturb the frozen backbone immediately and risk instability.


Before moving on, test the claim above against the next checkpoint.

> [!info] New to contrastive pretraining?
> InfoNCE treats every other example in the batch as a negative. That is why large batches matter: the same caption can be paired with many images, and more negatives produce a sharper signal. SigLIP's pairwise sigmoid reformulation makes the loss decomposable per pair, which matters at the batch sizes modern vision encoders use.

```bash
python3 phases/12-multimodal-ai/01-vision-transformer-patch-tokens/code/main.py
python3 phases/12-multimodal-ai/02-clip-contrastive-pretraining/code/main.py
python3 phases/12-multimodal-ai/03-blip2-qformer-bridge/code/main.py
python3 phases/12-multimodal-ai/04-flamingo-gated-cross-attention/code/main.py
```

## 2. Open-weight VLM recipes and native resolution

Once a connector exists, most open-source VLMs differ in a small number of recipe choices. This section walks the LLaVA lineage, resolution handling, the empirical recipe axes, and the Qwen-VL and InternVL families.

### LLaVA: two-layer MLP and visual instruction tuning

`phases/12-multimodal-ai/05-llava-visual-instruction-tuning/code/main.py` implements the architecture most open VLMs copied: `MLPProjector` is a two-layer MLP with GELU (`gelu`, `gelu_vec`, `linear`) mapping ViT patch width to LLM hidden width; `fake_vit_output()` produces toy patch tokens (`PATCH_COUNT = 16`, `PATCH_DIM = 16`, projected through `HIDDEN_DIM = 32` to `LLM_DIM = 24`); `build_llava_prompt(system, user, image_tokens)` replaces the `<image>` placeholder with projected visual tokens and returns the prompt plus token accounting; `visualize_context(num_image_tokens, text_tokens)` shows how visual tokens consume context budget; `demo_projector`, `demo_prompt`, and `demo_anyres` run the pipeline.

LLaVA's training recipe has two stages. Stage 1 freezes ViT and LLM and trains only the projector on image–caption pairs to align representations. Stage 2 unfreezes the LLM (or keeps the encoder frozen) and trains on 158k visual-instruction turns generated by GPT-4 from text-only captions. BLIP-2 uses a Q-Former and Flamingo uses gated cross-attention, while LLaVA uses naive token concatenation because it is cheap, general, and lets the LLM's own attention handle grounding. LLaVA-1.5 improved data quality and resolution; LLaVA-NeXT added AnyRes tiling; LLaVA-OneVision unified single-image, multi-image, and video.

### Any-resolution: patch-n'-pack, AnyRes, M-RoPE, NaFlex

`phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py` models how variable-resolution images are batched: `Image(name, h, w)` computes `grid(p)` and `seq(p)`; `pack_batch(images, patch)` concatenates patches from several images into one flattened sequence $N = \sum_i n_i$ and returns per-image lengths, `cu_seqlens`, and mask statistics; `build_dense_mask(pack)` creates the block-diagonal attention mask preventing patches of one image from attending to another; `anyres_cost(img, tile=336, thumb=336)` computes the LLaVA-NeXT AnyRes cost of $k$ sub-tiles plus a thumbnail; `square_cost(img, side=336, patch=14)` is the fixed-square baseline; `demo_toy_pack` and `budget_table` compare receipt, chart, screenshot, and photo workloads.

| Resolution strategy | How it handles aspect ratio | Token scaling | Packing requirement |
| --- | --- | --- | --- |
| AnyRes tiles + thumbnail | Splits into $k$ fixed tiles plus one thumbnail | Multiplicative tile overhead | Tiles become separate visual token blocks |
| M-RoPE native resolution | Encodes height, width, temporal position in rotary embeddings | Linear in native tokens | One image per forward pass |
| NaFlex vision encoder | Encoder itself is flexible over aspect ratio | Flexible | Dependent on encoder implementation |
| Patch-n'-pack (NaViT) | Batching technique orthogonal to resolution choice | Total $\sum n_i$ | Block-diagonal mask isolates each image |

*Table 2: Four resolution strategies in lesson 06. AnyRes pays tile overhead for high-resolution crops, M-RoPE gives linear native token cost, and patch-n'-pack is a batching technique for mixed resolutions [1][2].*

### The five-axis open-weight VLM recipe

`phases/12-multimodal-ai/07-open-weight-vlm-recipes/code/main.py` distills the 2024–2026 ablation literature into `Recipe` and helpers `axis_impact`, `compare_encoders`, `compare_data`, `print_recipes`, and `pick_recipe(budget_b, task)`. The five axes and empirical conclusions are:

1. **Encoder > connector.** Vision encoder quality matters more than connector design; a stronger ViT beats a cleverer projector.
2. **Connector is near a wash.** MLP, Q-Former, and gated cross-attention land within noise when encoder and data are controlled.
3. **LLM size sets the ceiling.** Reasoning and instruction-following track the language backbone more than the vision side.
4. **Data beats distillation.** Detailed human captions beat GPT-4V distillation for fine-grained grounding.
5. **Resolution and schedule.** Higher resolution helps OCR and document tasks, but token budgets and pooling schedules must be tuned.

The lesson cites MM1's 13 encoder/connector/data combinations, Cambrian-1's 20+ encoder comparisons, Idefics2's five-axis formalization, and Prismatic's 27 controlled training recipes. `pick_recipe` turns the axes into a selection helper by model budget and task type.

### LLaVA-OneVision, Qwen-VL, and InternVL3

`phases/12-multimodal-ai/08-llava-onevision-single-multi-video/code/main.py` models the unified token budget with `Budget`, `anyres_tokens(tiles, per_tile)`, `per_tile_tokens(resolution, patch, pool)`, `plan_single_image`, `plan_multi_image`, `plan_video`, `print_plan`, and `curriculum_stages`. The three-stage curriculum moves from single-image to multi-image to video/interleaved data, and visual-token pooling shrinks per-frame tokens so video fits.

`phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/code/main.py` traces the Qwen lineage: Qwen-VL (August 2023) connector-based VLM baseline; Qwen2-VL (September 2024) M-RoPE and native dynamic resolution with `MRoPEConfig(hidden, temporal_dim, height_dim, width_dim, base=10000.0)`, `mrope_angles(cfg, t, h, w)`, and `mrope_rotate(cfg, vec, t, h, w)`; Qwen2.5-VL (February 2025) dynamic-FPS sampling plus absolute-time alignment with `VideoPlan` and `parse_tool_call(raw)`; Qwen3-VL (November 2025) the next generation in the lineage [6]. Dynamic FPS is a budget-driven sampler: increase frame rate when there is motion, drop to 1 FPS for static scenes, and always attach absolute timestamps so the model can ground events in clock time.

`phases/12-multimodal-ai/10-internvl3-native-multimodal/code/main.py` covers InternVL3's bet on native multimodal pretraining rather than bolting vision onto a finished text LLM. `CorpusMix` models the text-to-image pretraining mixture; `RouterTier` and `vir_sim(tiers)` model the Visual Resolution Router (ViR) routing images to lower or higher resolution tiers to save tokens; `dvd_throughput(encoder_flops, llm_flops)` models Decoupled Vision-Language Deployment (DvD), where vision encoding and language generation run on separate resources; `posthoc_vs_native_table()` compares post-hoc alignment by fine-tuning against native joint pretraining. The lesson also notes V2PE (variable visual position encoding), InternVL3.5, and InternVL-U; native pretraining improves visual grounding but changes the pretraining recipe and data mixture.

> [!question]- Think first: why does `build_dense_mask` in `phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py` need a block-diagonal structure instead of a causal mask?
> **Solution:** Packed patches from different images are concatenated into one sequence, but patches within a single image should attend bidirectionally to each other, like a ViT, while patches from another image should not leak in. A block-diagonal mask allows full attention inside each image block and blocks cross-image attention; a causal mask would wrongly prevent a patch from seeing later patches of the same image.


The next checkpoint isolates a failure mode of the mechanism just described.

> [!tip] Expert corner: resolution is a compute decision, not just an accuracy decision
> `budget_table` in lesson 06 and `per_tile_tokens` in lesson 08 show the same reality: doubling resolution roughly quadruples patch count. Pooling, tiling, and token budgets are the practical controls. For OCR and documents, high resolution is worth the tokens; for scene understanding, pooled lower resolution often wins on latency and cost.

```bash
python3 phases/12-multimodal-ai/05-llava-visual-instruction-tuning/code/main.py
python3 phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py
python3 phases/12-multimodal-ai/07-open-weight-vlm-recipes/code/main.py
python3 phases/12-multimodal-ai/08-llava-onevision-single-multi-video/code/main.py
python3 phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/code/main.py
python3 phases/12-multimodal-ai/10-internvl3-native-multimodal/code/main.py
```

## 3. Unified and any-to-any models: from Chameleon to MIO

If the connector era keeps text and vision separate, the unified era asks what happens when they share one vocabulary, one decoder, or one loss. The answer splits into discrete-token early fusion, continuous two-loss hybrids, decoupled encoders, and any-to-any streaming models [3][4].

### Chameleon: shared vocabulary and early fusion

`phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/code/main.py` builds the shared-vocabulary loop in miniature: constants `VOCAB_TEXT = 32`, `VOCAB_IMG = 16`, `IMG_OFFSET = VOCAB_TEXT`, `SEP_OPEN = VOCAB_TEXT + VOCAB_IMG` (48), `SEP_CLOSE = 49`, `VOCAB_SIZE = 50`; `CODEBOOK` holds 16 image codes; `quantize_patch(patch)` maps a patch to the nearest codebook entry by L2 distance and offsets it into the shared range; `image_to_tokens(img)` turns an 8×8 grayscale image into four patch token IDs; `synthesize_caption(kind)` and `synth_image(kind)` pair captions with images; `make_dataset(n=40)` builds examples; `train_bigram(corpus)` trains a bigram table; `sample_next`, `generate(prompt, max_len=40)`, and `render(tokens)` produce mixed text and image token sequences.

Chameleon trains a VQ-VAE image tokenizer whose codes share one vocabulary with text, so a mixed document is one token sequence with `<image>` and `</image>` separators. The tokenizer introduces a reconstruction ceiling: whatever details VQ-VAE loses can never be recovered by the LLM. Training a joint early-fusion model is unstable, so the stabilization recipe is QK-Norm, dropout, and careful LayerNorm ordering. Compared with BLIP-2 or LLaVA, Chameleon can generate images as naturally as text; compared with diffusion, image quality is capped by tokenizer reconstruction.

### Emu3: one next-token loss for three roles

`phases/12-multimodal-ai/12-emu3-next-token-for-generation/code/main.py` captures Emu3's claim that a single Llama-style decoder trained only on next-token prediction over a unified text, image-VQ, and 3D-video-VQ vocabulary can handle generation, perception, and editing. `TokCost` and `token_table()` compute token counts for image sizes. `softmax(xs, temperature)` and `cfg_mix(cond_logits, uncond_logits, gamma)` implement classifier-free guidance: guided logits are $\text{uncond} + \gamma(\text{cond} - \text{uncond})$ before temperature sampling. `sample(probs)` and `sample_tokens(cond, uncond, gamma=3.0, temp=0.8)` generate an image token sequence; `demo_cfg` and `demo_sampling` compare conditional and unconditional behavior.

Emu3 removes the CLIP loss and diffusion objective entirely: one next-token objective over discretized tokens. A 512×512 image at 1024 tokens with a 16384-entry codebook is about 14,336 bits (~1.75 KiB) of discrete data; the quantization bottleneck is the price of putting images in the token stream.

### Transfusion: continuous patches with two losses

`phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/code/main.py` shows the opposite bet: keep image patches continuous and drop the VQ-VAE. Text tokens use next-token prediction; image patches use a diffusion or flow-matching loss inside the same transformer [4][5]. `Pair(caption, image)` and `make_dataset(n=24)` create toy pairs; `SEP_OPEN = -1` and `SEP_CLOSE = -2` mark modality boundaries; `patch_to_vec(patch)` maps a 4×4 image patch to a fixed hidden vector; `build_mask(tokens)` creates the block-triangular mask with causal attention over text and bidirectional attention within image blocks; `mse`, `cross_entropy_toy`, and `two_loss_step(pair, weights)` compute combined losses; `train(pairs, steps=10)` optimizes both; `demo_mask` prints the mask.

The diffusion step's flow-matching formulation interpolates $x_t = (1 - t) x_0 + t\, \text{noise}$, and the transformer predicts the velocity field $v_\theta(x_t, t)$ with an MSE target $\text{noise} - x_0$ [5]. MMDiT is the shared-transformer variant used in Stable Diffusion 3. Continuous patches preserve image quality while text generation stays autoregressive; the attention mask makes both coexist in one forward pass.

### Show-o and Janus-Pro

`phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/code/main.py` combines causal next-token prediction for text with masked discrete diffusion for image tokens in the MaskGIT style: `cosine_schedule(T)` runs a cosine masking ratio from all masked at step 0 to none masked at step $T$; `mock_logits(tokens, prompt_seed=0)` and `softmax(xs)` simulate masked-token predictions; `step_unmask(tokens, prompt_seed, keep_ratio)` unmasks the most confident tokens each step; `sample(prompt_seed, T=8)` runs the diffusion loop; `render(tokens)` visualizes progress. The hybrid attention mask handles both modalities: text attends causally, while masked image tokens attend bidirectionally and get unmasked in parallel over $T$ steps.

`phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/code/main.py` models the tension between understanding and generation. Understanding wants semantic embeddings (SigLIP or DINOv2 features) rich in concepts; generation wants reconstruction-friendly VQ codes. `SiglipStub` and `VQStub` represent the two encoders, `SharedBody` is the common transformer consuming either route, and `route(prompt, image_seed)` decides which encoder a prompt needs. `run_pipeline`, `demo_routing`, and `data_scale_table` show the separation and data scaling from Janus to Janus-Pro.

### MIO: four tokenizers, one causal stream

`phases/12-multimodal-ai/16-mio-any-to-any-streaming/code/main.py` models any-to-any translation with four modality tokenizers: `VocabSlot` and `build_vocab()` reserve token ranges for text, image, speech, and music; `route_inputs(inputs)` maps each input modality to its tokenizer slot; `LatencyTrace` and `streaming_decode_latency(prompt_audio_seconds=2.0, model_size_b=8)` estimate time-to-first-byte and streaming delays; `demo_chain_of_visual_thought` shows a model generating intermediate visual tokens before answering, a form of chain-of-thought in visual space. MIO interleaves tokenized modalities into one causal transformer and generates any modality from any other. Streaming decode emits tokens as generated rather than waiting for a full sequence, which is essential for speech-to-speech.

> [!question]- Think first: why does Transfusion's `build_mask` make image tokens bidirectional while text tokens remain causal?
> **Solution:** Text generation is autoregressive, so each text token may only attend to earlier tokens. Diffusion denoising reconstructs each image patch using the whole noisy image context, so patches within an image block must see each other. The block-triangular mask enforces causal text attention, full attention inside image blocks, and blocks cross-image attention and attention to or from separator tokens.


Use the following question to check whether the reasoning above generalizes.

> [!warning] Production trap: the tokenizer ceiling is permanent
> A VQ image tokenizer loses detail once, and no amount of decoder capacity recovers it. Before training a Chameleon-style or Emu3-style model, measure reconstruction fidelity on the tasks you care about — small text, thin lines in charts, faces at a distance. Continuous-patch models such as Transfusion trade that ceiling for a different loss and mask, which is the right trade when image fidelity dominates.

```bash
python3 phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/code/main.py
python3 phases/12-multimodal-ai/12-emu3-next-token-for-generation/code/main.py
python3 phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/code/main.py
python3 phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/code/main.py
python3 phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/code/main.py
python3 phases/12-multimodal-ai/16-mio-any-to-any-streaming/code/main.py
```

## 4. Video, audio, and omni models

Video and audio turn the context budget problem nuclear: a short video has thousands of frames, and a long video has millions of tokens. The repository organizes the response into temporal grounding, long-video scaling, audio-language encoders, and streaming omni dialogue.

### Video temporal grounding

`phases/12-multimodal-ai/17-video-language-temporal-grounding/code/main.py` models how a video model samples frames and grounds events: `uniform_sample(duration, n)` picks evenly spaced timestamps; `dynamic_sample(motion, fps_cap=4, total_budget=32)` spends more samples where motion is high, up to a per-second cap and a total budget; `iou(a_start, a_end, b_start, b_end)` compares predicted and ground-truth temporal intervals; `Event(start, end, label, ...)` and `evaluate_grounding(predictions, ground_truth, tol_iou=0.3)` score predictions; `demo_samplers`, `demo_grounding`, and `arch_compare` run the comparison.

The architecture lineage: Video-LLaMA attached a Q-former per clip and an audio branch; VideoChat and Video-LLaVA scaled the pattern; Qwen2.5-VL made time-aligned M-RoPE explicit so temporal positions carry clock-time semantics. Per-frame pooling reduces token cost, and frame sampling strategy is the main lever for balancing temporal resolution against context length. Grounding outputs come as timestamps, intervals, or structured event lists, and IoU at a chosen tolerance is the standard temporal metric.

### Long video: four scaling paths

`phases/12-multimodal-ai/18-long-video-million-token/code/main.py` frames the problem with numbers. A single Qwen2.5-VL-sized frame at 384 resolution is about 729 tokens; 3×3 pooling makes it 81 tokens per frame. A 30-minute clip at 1 FPS is 1,800 frames, or 145,800 tokens; at 2 FPS it is 291,600. A 2-hour movie at 1 FPS is about 583k tokens. A raw 1-hour 4K video at 24 FPS patched and embedded can be on the order of 60 million tokens. The lesson's simulation functions are `tokens(duration_s, fps, per_frame)`, `budget_table()`, `Needle`, `nih_trial(duration_s, model_recall_curve)`, `nih_simulation`, `agentic_retrieval_sim(question, video_duration)`, and `agentic_demo`.

The four paths are:

1. **Brute context:** scale the window to millions of tokens and process everything in one pass.
2. **Ring attention (LWM, LongVILA):** distribute long sequences across devices in a ring, each holding a chunk and passing partial attention around; LongVILA adapted this to 1,400-frame video at 192 tokens per frame (268k context) with 8-way parallelism.
3. **Token compression (Video-XL, LongVA):** replace clip segments with summary tokens so the LLM sees far fewer tokens.
4. **Agentic retrieval (VideoAgent):** treat the video as a searchable store, retrieve relevant segments for the question, and assemble a smaller grounded context.

> [!example] Long-video context budget in one calculation
> A 30-minute clip at 1 FPS with 81 tokens per pooled frame is $1800 \times 81 = 145{,}800$ tokens. At 2 FPS it doubles to 291,600 tokens. That single multiplication is why pooling, dynamic FPS, and retrieval exist.

### Audio-language: log-mel to Q-Former

`phases/12-multimodal-ai/19-audio-language-whisper-to-af3/code/main.py` implements the front end and bridge: `synth_waveform(duration_s=1.0, sr=16000)` generates a test signal; `window_frames(x, sr, win_ms=25, hop_ms=10)` segments it into 25 ms windows with a 10 ms hop; `naive_dft_mag(frame, n_bins=64)` computes a magnitude spectrum; `mel_filterbank(n_bins=64, n_mels=20)` and `apply_mel(spec_mag, fbank)` map frequencies onto the mel scale; `log_compress(xs)` applies $\log(1+x)$ to compress dynamic range; `QFormer` attends over audio features and projects to LLM width; `demo_melspec`, `demo_qformer`, and `task_coverage_table` run the pipeline.

Whisper trained on 680k hours of weakly supervised multilingual speech established a strong encoder for ASR, but recognition is not reasoning. Audio-language models such as SALMONN, Qwen-Audio, and Audio-Flamingo 3 attach an audio encoder — Whisper, BEATs, or a purpose-built audio transformer — through a Q-Former or projector to an LLM. Cascaded designs run ASR then an LLM over the transcript, which is simple but loses prosody, emotion, and non-speech sounds; end-to-end designs preserve the full acoustic signal but need audio-language training data.

### Omni models: Thinker–Talker and streaming latency

`phases/12-multimodal-ai/20-omni-models-thinker-talker/code/main.py` models Qwen2.5-Omni's split architecture and the latency budget that makes real-time dialogue feel natural: `StreamConfig` and `LatencyComponent` hold component delays; `ttfab(cfg)` and `print_ttfab` compute time-to-first-audio-byte component by component; `VADEvent` and `simulate_turn_taking(silence_threshold_ms=200)` model voice activity detection and turn boundaries; `duplex_modes` compares half-duplex and full-duplex interaction.

The Thinker is a 7B–80B text-generating transformer consuming interleaved text, image, and audio tokens; the Talker is a smaller 200M–1B speech-generating transformer consuming the Thinker's text tokens plus recent speech context and emitting residual-VQ speech tokens. Reasoning needs a big model while speech synthesis needs a small fast one. TMRoPE gives time-aligned positions so speech tokens and video frames line up. Below roughly 500 ms round-trip a conversation starts to feel responsive. Streaming lets the Talker begin speaking before the Thinker finishes a long answer.

> [!question]- Think first: why does `ttfab` include the Talker delay even though the Thinker is the model doing the reasoning?
> **Solution:** Time-to-first-audio-byte measures when the user hears something, not when the Thinker starts producing text. The Talker must wait for enough Thinker text tokens to begin speech synthesis, and then its own decode latency adds to the delay. Reducing the Talker's size and streaming text tokens early are the main ways to cut TTFAB without shrinking the Thinker.

```bash
python3 phases/12-multimodal-ai/17-video-language-temporal-grounding/code/main.py
python3 phases/12-multimodal-ai/18-long-video-million-token/code/main.py
python3 phases/12-multimodal-ai/19-audio-language-whisper-to-af3/code/main.py
python3 phases/12-multimodal-ai/20-omni-models-thinker-talker/code/main.py
```

## 5. Embodied VLAs and document understanding

The final stretch applies multimodal models to physical action and high-structure documents. A robot action has continuous dynamics and safety limits; a document has layout, tables, and text that come from visual structure.

### Embodied vision-language-action models

`phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/code/main.py` models three action representations:

- **Discrete bin tokens (RT-2, OpenVLA):** `discretize(action, bins=256)` maps a continuous action in $[-1, 1]$ to integer bins, and `undiscretize(tokens, bins=256)` maps back. OpenVLA shipped open 7B weights using a Llama backbone with a DINOv2 + SigLIP dual vision encoder and 256-bin action tokenization.
- **FAST DCT compression:** `dct(x)` computes a type-II discrete cosine transform; `fast_compress(trajectory, keep_coeff=4, bins=32)` transforms a trajectory per dimension, keeps low-frequency coefficients, and quantizes. A 30-step action trajectory becomes roughly 10 FAST tokens instead of about 300 discrete-bin tokens, giving 3–5x faster action decode without quality loss.
- **Continuous flow-matching actions ($\pi_0$):** the $\pi_0$ action expert predicts a continuous velocity field rather than discrete tokens, preserving smooth trajectories that discretization destroys.

`compare_formats`, `round_trip_demo`, and `lineage_table` compare scale, restoration error, and the model lineage: RT-2 (July 2023) proved web vision-language knowledge transfers to robot control; OpenVLA (June 2024) is the open reference; GR00T N1 (March 2025) uses a dual-system design with a fast System 1 action expert and a slower System 2 reasoner; Open X-Embodiment supplies the multi-robot dataset.

> [!important] Embodied safety belongs below the model
> A learned policy should always be wrapped in hard clamps on joint, velocity, and workspace limits. The model outputs an action proposal; the controller enforces physical safety. This is the same boundary as tool-call validation in text agents: probabilistic intelligence proposes, deterministic code disposes.

### Document and diagram understanding

`phases/12-multimodal-ai/22-document-diagram-understanding/code/main.py` traces the three eras and models trade-offs: `Token` and `mock_page()` represent a page of tokens with bounding boxes; `layoutlm_input(tokens, patch_grid=(16, 16))` models LayoutLM-style input combining text, position, and image patch embeddings; `donut_schema(task="invoice")` returns a structured extraction schema for OCR-free document models such as Donut and Nougat; `token_budget()` compares token budgets across OCR pipelines and VLM-native approaches; `demo_pipeline_output` and `eras_table` summarize the approaches.

The eras: Era 1 (pre-2021) was an OCR pipeline — detect boxes, read text, heuristically parse; TrOCR (2021) replaced handwriting OCR with a transformer. Era 2 (2022–2023) was OCR-free: Donut reads the page image directly into a document schema, Nougat does formula-heavy scientific PDFs, LayoutLMv3 fuses text, layout, and image patches, DocLLM handles layout with LLM decoders. Era 3 (2024+) is VLM-native: a frontier VLM reads the page image directly, handles tables, diagrams, and handwriting, and outputs structured Markdown or LaTeX [7]. For math equations, LaTeX output is the right structured target; handwriting performance varies widely by model and domain, so evaluate on the actual forms and scans you care about.

```bash
python3 phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/code/main.py
python3 phases/12-multimodal-ai/22-document-diagram-understanding/code/main.py
```

## 6. Vision-native RAG and computer-use agents

The final lesson cluster moves from understanding a single input to operating over collections of documents and screens. Vision-native retrieval avoids OCR loss by indexing page images directly; multimodal RAG fuses text, image, and audio signals; computer-use agents close the loop by acting on the screen [8].

### ColPali: late-interaction vision-native document retrieval

`phases/12-multimodal-ai/23-colpali-vision-native-rag/code/main.py` builds ColPali-style retrieval from scratch: `Page(doc_id, patches)` stores per-page patch embeddings; `Query(text, tokens)` stores per-token query embeddings; `cosine(a, b)` computes similarity; `maxsim(query_tokens, patches)` computes

$$
\text{MaxSim}(q, p) = \sum_{i=1}^{|q|} \max_{j=1}^{|p|} \cos\!\left(q_i, p_j\right),
$$

where $q_i$ is the $i$-th query token embedding, $p_j$ is the $j$-th page patch embedding, and the sum runs over query tokens. `random_emb(dim, bias=0)`, `build_pages(n_pages=5, n_patches=16, dim=32)`, and `build_queries(dim=32)` create a small corpus; `retrieve(query, pages, k=3)` ranks pages with MaxSim; `storage_estimate()` computes the cost of storing many patch embeddings per page; `compare_maxsim_vs_mean()` shows late interaction beating a single mean-pooled vector.

The idea comes from ColBERT (2020): keep one vector per query token and one per document token, and score with MaxSim instead of a single pooled vector. ColPali applies this to page images: embed the page directly with a PaliGemma-style vision-language model, producing a set of patch embeddings per page, and match query token embeddings to page patch embeddings via MaxSim. Every OCR and chunking loss disappears because no text is extracted. The price is storage: a page has many patch vectors, so vector count and index size grow; `storage_estimate` quantifies the trade-off. ColQwen2 and ColSmol are model variants, VisRAG is a related vision-native pipeline, M3DocRAG extends to multi-page retrieval, and ViDoRe is the benchmark.

For the text-based RAG foundation, see [[AI/01_Courses/RAG_Mastery/RAG|RAG & Embeddings]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|02 — Document parsing, chunking, and contextual retrieval]].

### Multimodal RAG: cross-modal retrieval and fusion

`phases/12-multimodal-ai/24-multimodal-rag-cross-modal/code/main.py` builds a production-shaped multimodal retrieval pipeline over a small restaurant corpus: `Restaurant(id, name, review_text, image_tags, ambient_db)` and `CORPUS` represent records with text, image, and audio features; `text_retrieve(query)`, `image_retrieve(query)`, and `audio_retrieve(query)` score candidates per modality; `fuse(scores_list, weights)` combines normalized per-modality scores with weighted summation; `top_k(scored, k=3)` truncates; `grounded_generate(query, ranked)` emits an answer with inline citations back to retrieved records; `agentic_loop(query, confidence_floor=0.8)` reformulates or expands the query when top confidence falls below the floor; `surveys_table()` summarizes the multimodal RAG survey landscape.

A production trip planner or support bot queries across text reviews, images, and audio attributes, fuses the scores, and generates an answer whose claims cite the specific retrieved items. MuRAG is the foundational multimodal RAG paper; agentic multimodal RAG adds query reformulation and multi-step retrieval when confidence is low. Evaluation should separate retrieval quality (did the right item enter the candidate set?) from grounded generation quality (does the answer cite and stay faithful to retrieved evidence?) [9].

### Computer-use agents: grounding, action schemas, and benchmarks

`phases/12-multimodal-ai/25-multimodal-agents-computer-use/code/main.py` builds the capstone agent loop: `ACTION_SCHEMA` lists the action space and required fields for `click`, `type`, `scroll`, `drag`, `select`, `hover`, `navigate`, `wait`, `screenshot_region`, and `done`; `BrowserState(url, page, filled)` tracks the simulated browser; `Task(goal, plan, expected_page)` describes goals; `mock_tasks()` defines ten synthetic booking-site tasks; `apply_action(state, action)` executes a structured action; `run_task(task)` runs the agent loop; `print_schema`, `run_benchmark`, and `benchmark_leaderboard` report results.

GUI grounding — mapping an instruction to a screenshot coordinate or element — is the primitive. Action schemas keep the model's outputs typed and executable: every action has named fields and a bounded vocabulary. Screenshot-only agents work across opaque apps but pay vision-token and coordinate-error costs; accessibility-tree agents use structured UI metadata and are more reliable where available, at the cost of coverage. Long-horizon tasks require explicit memory of what has been tried and what worked, and visual tool use (calling a calculator or chart reader from a chart screenshot) extends the agent beyond raw vision. Computer-use benchmarks such as OSWorld evaluate open-ended tasks in real computer environments [8], and diagram-coding benchmarks such as HumanEval-V probe high-level visual reasoning [7]. Computer-use agents still fail on long-horizon tasks, flaky UIs, and subtle state changes.

For the agent architecture side, see [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|AI Agents & Workflows]] and [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]].

```mermaid
flowchart TD
    Q["Question or goal"] --> R1["Text retrieval (BM25 or embeddings)"]
    Q --> R2["Image patch retrieval (ColPali MaxSim)"]
    Q --> R3["Audio feature retrieval"]
    R1 --> F["Weighted score fusion"]
    R2 --> F
    R3 --> F
    F --> T["Top-k evidence"]
    T --> G{"Confidence above floor?"}
    G -->|"Yes"| A["Grounded answer with citations"]
    G -->|"No"| AL["Agentic loop: reformulate, retrieve again"]
    AL --> R1
```

*Figure 2: Cross-modal retrieval and fusion. Evaluation must separate whether the right item entered the candidate pool from whether the generated answer cites and stays faithful to retrieved evidence [9].*

> [!question]- Think first: why does ColPali use `maxsim` instead of a single pooled vector per page, and what is the storage consequence?
> **Solution:** MaxSim sums each query token's maximum cosine similarity to any page patch, letting each part of the query match its own region of the page. The cost is that every page stores many patch vectors instead of one, so `storage_estimate` shows a large index requiring more memory and retrieval compute.


The next checkpoint turns the preceding mechanism into a diagnostic question.

> [!warning] Production trap: vision-native retrieval multiplies storage
> ColPali-style indexing stores many patch embeddings per page, so index size and memory grow with page count. Run `storage_estimate` before choosing it. Hybrid designs often combine ColPali page retrieval on visually rich documents with text embeddings on plain text, and keep the cheaper path for the bulk of the corpus.

```bash
python3 phases/12-multimodal-ai/23-colpali-vision-native-rag/code/main.py
python3 phases/12-multimodal-ai/24-multimodal-rag-cross-modal/code/main.py
python3 phases/12-multimodal-ai/25-multimodal-agents-computer-use/code/main.py
```

## Key takeaways

- Vision begins with patch tokenization: ViT splits an image into patches, adds position information and optional CLS or register tokens, and token count scales quadratically with resolution under attention [1].
- CLIP aligns image and text encoders with contrastive InfoNCE; SigLIP swaps softmax for pairwise sigmoid; zero-shot classification is an argmax over text prompts, and the zero-shot ceiling is real [2].
- The connector design space splits into late connectors (BLIP-2 Q-Former, LLaVA MLP), gated cross-attention on a frozen LLM (Flamingo with zero-initialized `tanh(alpha)` gates and a Perceiver resampler), and early fusion with a shared vocabulary (Chameleon).
- Open-weight VLM recipes are governed by encoder quality, data quality, and LLM size more than connector cleverness; resolution strategies (AnyRes tiles, M-RoPE native resolution, NaFlex, patch-n'-pack batching) are the main token-budget levers.
- Unified models answer "how do images become tokens?" in two ways: discrete shared vocabularies with a single next-token loss (Chameleon, Emu3) or continuous patches with text cross-entropy plus diffusion/flow-matching loss (Transfusion, Show-o, Janus-Pro decoupled encoders) [3][4][5].
- Video and audio face a context-budget explosion; the tools are frame sampling and pooling, temporal grounding with M-RoPE and IoU evaluation, Q-Former audio bridges over log-mel features, and a Thinker–Talker split with streaming and TTFAB budgeting.
- Embodied VLAs turn actions into tokens or continuous flow fields — discrete bins, FAST DCT compression, or $\pi_0$-style flow matching — with deterministic safety clamps below the policy; document understanding has moved from OCR pipelines to OCR-free models to VLM-native page readers.
- ColPali-style late interaction scores query tokens against page patches via MaxSim without OCR; multimodal RAG fuses text, image, and audio retrievals; computer-use agents ground instructions to GUI actions through typed schemas and still struggle with long-horizon reliability [8].

## Chapter exam

**Pass bar:** Answer at least 6 of 8 correctly without opening a solution. If you miss two or more, revisit the corresponding section and rerun its lesson script before continuing. The full track map and self-check guidance live at [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1 — Resolution token cost

A 448×448 image is patched with 14×14 patches. How many patch tokens does `seq_length` produce, and why does doubling the image side to 896×896 create a fourfold token problem?

> [!success]- Show solution
> **Answer:** $448/14 = 32$, so the grid is $32 \times 32 = 1{,}024$ patch tokens (plus CLS if configured by `ViTConfig`). At 896×896 the grid becomes $64 \times 64 = 4{,}096$ tokens, four times as many, which also roughly quadruples attention cost per layer because attention is quadratic in sequence length.
>
> **Why:** Token count is $(H/P)(W/P)$, growing with the product of both dimensions. `grid_shape` and `seq_length` in `phases/12-multimodal-ai/01-vision-transformer-patch-tokens/code/main.py` encode this directly; resolution increases are expensive in both memory and FLOPs [1].

### Question 2 — Gated cross-attention initialization

You freeze an LLM and add a Flamingo-style gated cross-attention layer. Training loss spikes immediately at step 1. What is the likely mistake in the layer initialization?

> [!success]- Show solution
> **Answer:** The gating scalar `alpha` was probably initialized away from zero (or `tanh(alpha)` is not applied to the cross-attention output). In `phases/12-multimodal-ai/04-flamingo-gated-cross-attention/code/main.py`, `gated_cross_attention_step` adds `tanh(alpha) * cross_attention(...)`, so `alpha = 0` makes the visual branch exactly zero at initialization and leaves the frozen LLM unchanged.
>
> **Why:** The frozen backbone's behavior and gradient flow must start identical to the text-only model; otherwise random visual features perturb the pretrained weights. Zero initialization preserves the backbone while allowing the gate to open as training learns the visual signal.

### Question 3 — Zero-shot CLIP failure

CLIP zero-shot classification gets 90% on broad animal categories and 45% on fine-grained bird species. Why?

> [!success]- Show solution
> **Answer:** The contrastive pretraining text distribution has limited fine-grained labels and captions, so the shared embedding space is sharper on broad concepts than on subtle species differences. Prompt ensemble helps slightly, but the zero-shot ceiling is set by what the pretraining distribution covered [2].
>
> **Why:** CLIP learns from 400M noisy web image–caption pairs, not a curated taxonomy. It can borrow broad visual semantics cleanly, while fine-grained distinctions require labels or examples absent from the pretraining text. A linear probe or small fine-tune on labeled examples closes the gap.

### Question 4 — Early fusion versus two-loss

A team wants to generate both high-fidelity images and long text from one model with minimal architectural complexity. Compare a Chameleon-style shared vocabulary with a Transfusion-style two-loss design, using lessons 11 and 13.

> [!success]- Show solution
> **Answer:** A Chameleon-style shared vocabulary has one next-token loss and one autoregressive decoder, architecturally simple, but image fidelity is capped by the VQ-VAE tokenizer's reconstruction ceiling. A Transfusion-style design keeps patches continuous and uses a diffusion or flow loss alongside text cross-entropy, giving higher image fidelity at the cost of a second loss, a block-triangular attention mask, and a diffusion sampler [3][4][5].
>
> **Why:** Discrete tokens make mixed-modality generation trivially uniform but quantize away detail. Continuous patches preserve detail and fit a flow-matching objective, but the model now has two loss heads and a hybrid mask (`build_mask` in `phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/code/main.py`).

### Question 5 — Audio pipeline

A speech model transcribes words perfectly but fails at "what emotion is the speaker expressing?" Which design choice in `phases/12-multimodal-ai/19-audio-language-whisper-to-af3` explains this, and which path fixes it?

> [!success]- Show solution
> **Answer:** The likely design is a cascaded pipeline that runs ASR and passes only the transcript to an LLM, discarding prosody and acoustic information. An end-to-end audio-language path feeds log-mel features through an audio encoder and Q-Former/projector into the LLM so the model sees the acoustic signal rather than a closed transcript.
>
> **Why:** Transcripts preserve lexical content and erase pitch, tempo, and intensity cues that carry emotion. `window_frames`, `mel_filterbank`, `apply_mel`, and `QFormer` show the end-to-end route from waveform to audio tokens.

### Question 6 — Long video budget

You must answer a question about minute 22 of a 30-minute video at 1 FPS with 81 tokens per pooled frame. Is the raw context affordable, and what path in lesson 18 would you choose if not?

> [!success]- Show solution
> **Answer:** 1,800 frames times 81 tokens is 145,800 tokens — tight for many open models and doubling to 291,600 at 2 FPS. If that is too large, use token compression (Video-XL-style summary tokens) or agentic retrieval (VideoAgent-style segment search) to shrink or select the context instead of brute-forcing it.
>
> **Why:** `tokens(duration_s, fps, per_frame)` and `budget_table()` make the multiplication explicit. The four paths trade recall, compute, and engineering complexity; pooling and compression are cheaper than ring attention or massive contexts.

### Question 7 — ColPali score and storage

Why does ColPali use `maxsim` instead of a single pooled vector per page, and what is the storage consequence?

> [!success]- Show solution
> **Answer:** `maxsim` sums each query token's maximum cosine similarity to any page patch, letting each part of the query match its own region of the page. The cost is that every page stores many patch vectors instead of one, so `storage_estimate` shows a large index requiring more memory and retrieval compute.
>
> **Why:** Pooling blends a table header, a chart, and a footnote into one vector and loses which region matters. Late interaction preserves token-level matching, which improves recall on visually structured documents at a linear storage multiplier per page.

### Question 8 — Computer-use safety

A screenshot-driven agent proposes `navigate("https://unknown.example/checkout")` and `click` on a button labeled "Confirm payment". Which guardrails from lesson 25 and the agent track should apply before execution?

> [!success]- Show solution
> **Answer:** The host should validate the action against `ACTION_SCHEMA`, allowlist or block navigation domains, treat `click` with a destructive meaning as requiring host approval, and clamp or redact sensitive fields before `apply_action`. The model's task plan and current `BrowserState` should be logged so the action can be audited and rolled back.
>
> **Why:** Computer-use agents emit typed actions that the host executes, just like tool calls in phase 11. Safety lives in the execution guardrails — schema validation, domain allowlists, approval for irreversible actions, and state logging — not in the model's prompt compliance [8].

## Build and experiment task

Build a small multimodal retrieval playground by combining phase 12 code from vision-native retrieval, cross-modal RAG, and the VLM budget lessons. The goal is to observe how resolution, scoring, and fusion change the top-k evidence.

1. **Create a scratch copy** of `phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py`, `phases/12-multimodal-ai/23-colpali-vision-native-rag/code/main.py`, and `phases/12-multimodal-ai/24-multimodal-rag-cross-modal/code/main.py`. Run each once from the repository root to record baseline outputs:

   ```bash
   python3 phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py
   python3 phases/12-multimodal-ai/23-colpali-vision-native-rag/code/main.py
   python3 phases/12-multimodal-ai/24-multimodal-rag-cross-modal/code/main.py
   ```

2. **Measure the token budget.** In the copied lesson 06 script, add a receipt image (for example 1200×400), a square photo, and a chart (for example 1600×900). Run `pack_batch`, `build_dense_mask`, `anyres_cost`, and `square_cost`; record total tokens, packed sequence length, and mask density for each. Identify which document type loses the most from a fixed-square resize.
3. **Tune ColPali retrieval.** In the copied lesson 23 script, add a query with two distinct aspects (for example "invoice total and late-fee policy") and print per-query-token best-matching patch indices using MaxSim. Then change `n_patches` or `dim` and observe how `storage_estimate` and retrieval ranking move.
4. **Fuse cross-modal scores.** In the copied lesson 24 script, add a new restaurant record with strong image tags but weak text, and run `fuse(scores_list, weights)` with two weight vectors (text-heavy versus image-heavy). Show how top-3 ranking and `grounded_generate` citations change.
5. **Exercise the agentic loop.** Add a query whose best fused score falls below `confidence_floor=0.8` and trace `agentic_loop`; record the reformulation and final answer.
6. **Verify.** Confirm (a) your budget table reports each image's patch grid and token count from `pack_batch`, (b) the two-aspect query selects patches from more than one region, (c) the image-heavy weights promote the image-strong restaurant, and (d) the low-confidence query triggers the agentic loop and produces a cited answer.

## References

[1] Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov et al. (2020). *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.* arXiv:2010.11929. https://arxiv.org/abs/2010.11929 — Vision Transformer patch tokenization and scaling.
[2] Alec Radford, Jong Wook Kim, Chris Hallacy et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020. https://arxiv.org/abs/2103.00020 — CLIP contrastive image–text pretraining and zero-shot transfer.
[3] Ian J. Goodfellow, Jean Pouget-Abadie, Mehdi Mirza et al. (2014). *Generative Adversarial Networks.* arXiv:1406.2661. https://arxiv.org/abs/1406.2661 — Adversarial generative modeling foundation referenced in the generative-model prereqs.
[4] Jonathan Ho, Ajay Jain, Pieter Abbeel (2020). *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. https://arxiv.org/abs/2006.11239 — Denoising diffusion training objective underlying continuous-patch multimodal hybrids.
[5] Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu et al. (2022). *Flow Matching for Generative Modeling.* arXiv:2210.02747. https://arxiv.org/abs/2210.02747 — Flow-matching objective used in Transfusion-style training and $\pi_0$ action experts.
[6] An Yang, Anfeng Li, Baosong Yang et al. (2025). *Qwen3 Technical Report.* arXiv:2505.09388. https://arxiv.org/abs/2505.09388 — Qwen model family reference for the Qwen-VL lineage discussion.
[7] Fengji Zhang, Linquan Wu, Huiyu Bai et al. (2024). *HumanEval-V: Benchmarking High-Level Visual Reasoning with Complex Diagrams in Coding Tasks.* arXiv:2410.12381. https://arxiv.org/abs/2410.12381 — Visual reasoning and diagram-to-code evaluation.
[8] Tianbao Xie, Danyang Zhang, Jixuan Chen et al. (2024). *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments.* arXiv:2404.07972. https://arxiv.org/abs/2404.07972 — Real-environment benchmark for computer-use agents.
[9] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Faithfulness and retrieval-quality metrics for RAG pipelines.

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills|01 — Tools, protocols, MCP, A2A, and skills]]
