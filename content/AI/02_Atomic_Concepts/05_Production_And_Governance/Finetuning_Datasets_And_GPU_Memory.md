---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapters 7–8"
  - "Hu et al., LoRA: Low-Rank Adaptation of Large Language Models (arXiv:2106.09685, 2021)"
  - "Dettmers et al., QLoRA: Efficient Finetuning of Quantized LLMs (arXiv:2305.14314, 2023)"
  - "Ouyang et al., Training language models to follow instructions with human feedback (InstructGPT, arXiv:2203.02155, 2022)"
  - "AI Engineering from Scratch, phases/10-llms-from-scratch (SFT, distributed memory, gradient checkpointing, quantization, pipeline contracts)"
  - "AI Engineering from Scratch, phases/11-llm-engineering/08-fine-tuning-lora (LoRA and QLoRA implementation)"
related:
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
tags:
  - ai
  - ai-engineering
  - finetuning
  - peft
  - lora
  - qlora
  - dataset-engineering
  - quantization
  - model-merging
created: 2026-12-22
updated: 2026-12-24
---

# Finetuning, Datasets, and GPU Memory

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#05 — Production infrastructure and governance|Production Infrastructure and Governance]]

> [!abstract] Abstract
> Finetuning adapts a foundation model's behavior by continuing gradient-based training on a target dataset, and its resource bill separates into a **GPU memory** term dominated by gradients, optimizer states, and activations, and a **data** term dominated by curation quality, coverage, and verification. Parameter-efficient methods such as **LoRA** freeze the base weights and learn a low-rank update $W' = W + \frac{\alpha}{r}BA$, cutting trainable-state memory by orders of magnitude [2], while **QLoRA** additionally quantizes the frozen base to 4-bit NormalFloat so a 65B model can be finetuned on a single 48 GB GPU [3]. The decisive engineering rule is that finetuning buys **form** (behavior, style, output structure, distillation) whereas retrieval buys **facts**, and that dataset quality—deduplicated, consistent, compliant, and verified—routinely beats raw quantity, with synthetic data requiring programmatic verification and real-data anchoring to avoid collapse. This note derives the memory accounting, compares adaptation and quantization methods, and codifies the dataset-engineering pipeline.

**In one sentence:** Finetuning adapts a foundation model's behavior by updating some or all of its weights, which creates a GPU memory bill dominated by gradients and optimizer states and a data bill dominated by curation quality, so modern practice combines PEFT/quantization for the memory side with verified, deduplicated dataset engineering for the data side.

**If you remember only one thing:** Finetuning is for **form** (behavior, style, output structure, distillation), while RAG is for **facts** (private, dynamic, or up-to-date knowledge)—exhaust prompting and simple RAG first, then budget all four training memory terms (weights, gradients, optimizer states, activations) before choosing full finetuning, LoRA, or QLoRA.

> [!info] New to finetuning?
> Starting from a strong base model is like learning a second musical instrument when you already play piano: rhythm, pitch, and harmony transfer, so you only practice the differences. Likewise, training memory is like four bags you must carry at once—the model's weights, saved activations for the backward pass, one gradient per trainable weight, and Adam's two optimizer moments—and shrinking the *trainable* part shrinks three of those four bags.

## 1. Intuition and formal definitions

Every adaptation technique changes a different part of the system. Prompt engineering and RAG leave weights frozen and change the input context; finetuning modifies the parameters themselves. Because pre-training already compressed broad language and reasoning skills into the weights, finetuning is a form of **transfer learning**: you nudge existing capability toward a target behavior instead of teaching language from scratch, which improves **sample efficiency** dramatically (millions of examples from scratch versus hundreds to thousands when starting from a strong base model).

> [!note] Formal definition — finetuning and transfer learning
> **Finetuning** continues training a pre-trained model's parameters $\theta$ on a target dataset $\mathcal{D}_{\text{ft}}$ to minimize a task loss $\mathcal{L}(\theta)$, starting from pre-trained initialization $\theta_0$. **Full finetuning** updates all parameters; **parameter-efficient finetuning (PEFT)** freezes most of $\theta_0$ and updates a small parameter subset $\Delta\theta$ with $\lvert\Delta\theta\rvert \ll \lvert\theta_0\rvert$.

Think of finetuning like learning a second musical instrument when you already play piano: rhythm, pitch, and harmony transfer, so you only learn the differences. InstructGPT framed this as *unlocking* capabilities the base model already possesses but cannot trigger reliably through prompting alone [1]. A competing transfer-learning approach, **feature-based transfer**, uses a frozen pre-trained model to extract embeddings and trains a separate downstream head; finetuning instead continues training the network itself.

The memory intuition is simpler than the math: inference only runs a forward pass, so it stores weights plus working activations and KV cache. Training also runs a backward pass, which needs one gradient per trainable parameter, and Adam keeps two optimizer states per trainable parameter. Reducing the *number of trainable parameters* (LoRA, QLoRA) shrinks those three extra copies far more than it shrinks the frozen weights—and activations, often forgotten, can exceed all of them on long sequences or large batches.

The data intuition follows the same pattern: more training examples do not linearly buy more capability. **Data quality** is ingredient freshness, **data coverage** (diversity) is ingredient balance, and **data quantity** is how much you cook. A small, manually inspected, verified dataset routinely beats hundreds of thousands of noisy examples, and synthetic data only helps when it is programmatically verifiable and anchored by real human data.

```mermaid
flowchart TD
    A["Define eval criteria and benchmark"] --> B["Prompt engineering (systematic versioning)"]
    B --> C["Add few-shot examples (1 to 50)"]
    C --> D{"Main failure mode?"}
    D -->|"Missing or outdated facts"| E["Simple RAG (e.g., BM25)"]
    D -->|"Wrong style, format, or safety"| F["Finetuning (PEFT / LoRA)"]
    E --> G{"Still failing?"}
    G -->|"Information gaps"| H["Hybrid / embedding RAG"]
    G -->|"Behavioral gaps"| F
    H --> I["Combine RAG + finetuning if justified"]
    F --> I
```

*Figure 1: Adaptation decision flow—diagnose information failures (fixed by retrieval) versus behavioral failures (fixed by finetuning) before spending GPU memory.*

## 2. Deep-dive mechanics

### 2.1 When to finetune versus prompt versus RAG

Anything trained after pre-training counts as finetuning. The main stages differ in objective, data format, and purpose:

*Table 1: Finetuning stages by objective, data format, and use case.*

| Stage / type | Training objective | Typical data format | Primary use case |
| --- | --- | --- | --- |
| **Continued pre-training** | Self-supervised next-token prediction | Raw unlabeled text sequences | Inject domain vocabulary (raw legal docs, low-resource language) before annotation |
| **Supervised finetuning (SFT)** | Instruction/response imitation | `(instruction, response)` pairs | Instruction following, output format, classification, domain Q&A |
| **Infilling finetuning** | Fill-in-the-blank prediction | `(prefix, middle, suffix)` | Code debugging and text editing (works even on autoregressive models) |
| **Preference finetuning** | Maximize preference via RL/alignment | `(instruction, winning, losing)` triplets | Tone, helpfulness, and safety alignment |
| **Long-context finetuning** | Adapted positional embeddings + long inputs | Extended document sequences | Expanding context windows (Code Llama extended Llama 2 from 4,096 to 16,384 tokens) |

As an application developer, you *can* finetune a raw pre-trained base model, but you will usually start from a post-trained (instruction-tuned) model. The closer the starting model is to the target behavior, the less data and compute you need.

Reasons to finetune:

- **Format, syntax, and style consistency:** models handle common JSON/YAML well but may fail on niche DSLs, strict internal schemas, or complex semantic parsing.
- **Domain-specific capabilities:** rare SQL dialects, specialized coding patterns, nuanced medical/legal reasoning.
- **Distillation into smaller, faster, cheaper models:** Grammarly's finetuned Flan-T5 models outperformed a specialized GPT-3 variant on writing-assistant tasks while being **60x smaller**, using only 82,000 instruction pairs.
- **Bias mitigation:** curated data can counteract stereotypes learned during pre-training.
- **Prompt-length savings (historically):** baking 20–50 few-shot examples into weights shortened every request; prompt caching reduced this advantage, though finetuning has no context-window cap on how many examples it absorbs.

Reasons not to finetune:

- **Performance degradation on other tasks:** finetuning a narrow task (order modifications) often hurts previously strong tasks (recommendations, general chat).
- **High up-front investment and maintenance:** clean annotated data, ML debugging (learning rates, overfitting, optimizer behavior), serving infrastructure, and a policy for re-finetuning onto newer base models.
- **Rapidly improving general-purpose models:** BloombergGPT (50B parameters, roughly 1.3M A100 GPU hours, USD 1.3M–2.6M compute) scored 75.07 F1 on FiQA and 43.41% on ConvFinQA in March 2023, while zero-shot GPT-4-0314 from the same month scored **87.15 F1** and **76.48%**.

When prompting hits a ceiling, diagnose the failure type before touching weights. **Information-based failures** (missing private data, outdated facts) are fixed by RAG retrieving current sources. **Behavior-based failures** (wrong tone, missing sections, broken output syntax) are fixed by finetuning reshaping how the model responds. In *Fine-Tuning or Retrieval?* (Ovadia et al., 2024), RAG dramatically beat finetuning on current-events QA, and **base model + RAG** even outperformed **finetuned model + RAG** on that factual task:

*Table 2: Factual-QA accuracy—base model plus RAG versus finetuned variants.*

| Model | Base | Base + RAG | FT-reg | FT-par | FT-reg + RAG | FT-par + RAG |
| --- | --- | --- | --- | --- | --- | --- |
| Mistral-7B | 0.481 | **0.875** | 0.504 | 0.588 | 0.810 | 0.830 |
| Llama 2-7B | 0.353 | **0.585** | 0.219 | 0.392 | 0.326 | 0.520 |
| Orca 2-7B | 0.456 | **0.876** | 0.511 | 0.566 | 0.820 | 0.826 |

The two techniques are not mutually exclusive: in the same study's MMLU experiments, combining RAG with a finetuned model improved performance 43% of the time and offered no gain over RAG alone 57% of the time.

> [!question]- Think first: Your support assistant knows the product but returns outdated refund windows after a policy change last week, and it also ignores your strict JSON output schema. Which adaptation step comes first, and why?
> **Solution:** Start with **RAG** over the live policy documents to fix the outdated facts, because information-based failures are cheaper and safer to solve with retrieval than by retraining weights. Add **finetuning** (or constrained decoding) afterward only if schema adherence remains a persistent behavioral failure.

### 2.2 Training memory math: weights, gradients, optimizer states, activations

Training runs an inference-like forward pass and then a **backward pass** (backpropagation). Each step computes a **loss**, computes one **gradient** per **trainable parameter** (frozen parameters need no gradients), and updates trainable parameters with an **optimizer**—Adam is dominant for transformers [7][8]. Optimizer state counts per trainable parameter:

- **Vanilla SGD:** 0 optimizer states.
- **SGD with momentum:** 1 optimizer state.
- **Adam:** 2 optimizer states (momentum and variance).

Let $N$ be total parameters and $M$ bytes per parameter. Inference stores weights plus working memory (activations and KV cache), commonly approximated as:

$$\text{Inference memory} \approx N \times M \times 1.2$$

**Symbol legend:** $N$ = total parameter count; $M$ = bytes per stored parameter (e.g., 2 for FP16/BF16); the factor $1.2$ is an empirical allowance for working memory; memory is in bytes (divide by $10^9$ for GB using decimal units in these worked examples).

Training stores four components:

$$\text{Training memory} = \text{model weights} + \text{activations} + \text{gradients} + \text{optimizer states}$$

With Adam, every trainable parameter adds 3 extra values: 1 gradient + 2 optimizer states. Under the simplified **pure 16-bit** convention (2 bytes per value, excluding activations), those 3 extra values cost $3 \times 2 = 6$ bytes per trainable parameter, and weights cost 2 bytes, giving $8N$ bytes total:

*Table 3: Full-finetuning memory in the pure-16-bit convention (excluding activations).*

| Model size ($N$) | Weights (FP32, 4 B) | Weights (FP16/BF16, 2 B) | Inference est. (16-bit, ×1.2) | Full FT gradients + Adam (16-bit) | Total full FT, pure-16-bit convention (no activations) |
| --- | --- | --- | --- | --- | --- |
| **7B** | 28 GB | 14 GB | 16.8 GB | $7\text{B} \times 3 \times 2\text{ B} = 42\text{ GB}$ | **56 GB** |
| **13B** | 52 GB | 26 GB | 31.2 GB | $13\text{B} \times 3 \times 2\text{ B} = 78\text{ GB}$ | **104 GB** |
| **70B** | 280 GB | 140 GB | 168.0 GB | $70\text{B} \times 3 \times 2\text{ B} = 420\text{ GB}$ | **560 GB** |

Training only **1B** trainable parameters on a 13B model instead of all 13B drops gradients plus Adam states from 78 GB to $1\text{B} \times 3 \times 2\text{ B} = 6\text{ GB}$—the core PEFT economics.

> [!warning] Technical rigor note: reconcile the 8P versus 16P Adam training memory discrepancy
> The table above is Chip Huyen's simplified **pure 16-bit** lower-bound estimate (`8 bytes/param` = $2N$ weights + $2N$ gradients + $4N$ Adam states, giving **56 GB** for 7B, **104 GB** for 13B, and **560 GB** for 70B). Real PyTorch **BF16 mixed-precision training** keeps an **FP32 master weight copy** plus **FP32 Adam momentum and variance**: `16 bytes/param` = $2N$ weights + $2N$ gradients + $4N$ master weights + $8N$ Adam states, which doubles the memory to **112 GB** for 7B, **208 GB** for 13B, and **1,120 GB** for 70B **before activations**. The PyTorch/DeepSpeed/FSDP default is the mixed-precision `16N` class, so use `16N` for capacity planning and cite `8N` only as an idealized lower bound. Separately, an older scratch-course note claimed an **8B** model full finetune needs **56 GB** as "16 GB weights + 16 GB gradients + 32 GB Adam"; that arithmetic is internally inconsistent (it sums to 64 GB, not 56 GB) and omits FP32 master weights. The 56 GB figure belongs to the 7B pure-16-bit convention; an 8B model at 16 bits costs 16 GB weights + 16 GB gradients + 32 GB Adam = 64 GB in the same simplified convention (128 GB in the FP32-master mixed-precision convention), plus activations.

Activations must be saved during the forward pass so the backward pass can compute gradients. For long sequences or large batches, activation memory can exceed weight memory. In the scratch-course checkpointing model at `d=8192, L=8192, B=1`, activations are about 805M values or 1.6 GB **per layer** in BF16—over 100 GB for a 64-layer model before softmax intermediates. **Gradient checkpointing** (activation recomputation) stores only periodic checkpoints and recomputes the missing activations during backward:

- Naive checkpointing every segment costs roughly **33% more forward FLOPs**; the original Chen et al. recipe checkpoints every **$\sqrt{L}$ layers** (8 checkpoints for 64 layers).
- **Selective checkpointing** keeps cheap-to-store activations and recomputes only expensive attention intermediates, saving roughly **5x** memory for under **5%** FLOP overhead.
- Checkpointed backward reproduces the uncheckpointed gradients.

When one GPU is insufficient, sharding and parallelism distribute the four memory terms. **FSDP** and **DeepSpeed ZeRO** shard parameters, gradients, and optimizer states across ranks [6]; tensor and pipeline parallelism split computation itself; Megatron-LM's "3D parallelism" combines data, tensor, and pipeline axes. Parallelism strategies split different things:

*Table 4: Distributed training parallelism strategies and their main communication cost.*

| Strategy | What it splits | Main cost |
| --- | --- | --- |
| Data parallelism | Batch across GPUs, average gradients | All-reduce of gradients per step |
| Tensor parallelism | Weight matrix columns across GPUs | All-reduce or all-gather of activations |
| Pipeline parallelism | Layers into stages | Pipeline bubbles between stages |
| Sharded data (FSDP/ZeRO) | Parameters, gradients, optimizer states | Communication and gather overhead |

At 70B, weights alone are 140 GB (BF16), so you need at least two 80 GB GPUs before optimizer state or activations.

> [!question]- Think first: You want to full-finetune a 7B model with Adam on a single 24 GB consumer GPU. Using pure-16-bit math, will weights + gradients + optimizer states fit before activations? What about realistic BF16 mixed precision?
> **Solution:** No on both counts. Pure-16-bit needs 14 GB weights + 42 GB gradients/Adam = **56 GB** before activations; BF16 mixed precision with FP32 master weights and FP32 Adam states needs **112 GB** before activations. You need quantization, CPU offloading, multi-GPU sharding (FSDP/ZeRO), or PEFT such as LoRA/QLoRA.

### 2.3 Numerical formats and quantization

Every number splits its bits across **sign** (1 bit), **range** (exponent bits), and **precision** (significand/mantissa bits):

*Table 5: Numerical formats—bit width, dynamic range versus precision, and typical role.*

| Format | Bits | Bytes | Range versus precision trade-off | Typical role |
| --- | --- | --- | --- | --- |
| **FP32** | 32 | 4 B | Full standard range and high precision (single precision) | Master weights, loss math |
| **TF32** | 19 | ~2.4 B | FP32 range, FP16 precision (NVIDIA GPU format) | Accelerated matmuls |
| **FP16** | 16 | 2 B | High precision, narrow range (overflows to `INF` on large values) | Inference, mixed precision |
| **BF16** | 16 | 2 B | Same wide range as FP32, lower precision than FP16 | Modern LLM training and finetuning |
| **FP8** | 8 | 1 B | Compact floating point for newer accelerators | Fast training/inference |
| **INT8 / INT4** | 8 / 4 | 1 B / 0.5 B | Fixed-point integers; extreme memory savings | Quantized inference |
| **NF4** | 4 | 0.5 B | Information-theoretically optimal 4-bit bins for zero-mean normal weights | QLoRA base weights |

**BF16 versus FP16 in practice:** both use 2 bytes, but `1234.56789` becomes `1235.0` in FP16 (0.035% error) and `1232.0` in BF16 (0.208% error). However, `123456.789` **overflows FP16 to `INF`**, while BF16 stores `123392.0`. BF16's 8-bit exponent matches FP32 dynamic range with a 7-bit mantissa; FP8 has two flavors—**E4M3** (4 exponent, 3 mantissa) for inference weights/activations and **E5M2** (5 exponent, 2 mantissa) for gradients where range matters more than precision [8].

**Quantization** converts weights from a higher-bit to a lower-bit format:

- **Post-training quantization (PTQ):** train in high precision, then compress to INT8/INT4/FP8. **Weight-only quantization** is the most popular serving technique because it directly relieves decode bandwidth; **weight+activation quantization** also accelerates compute-bound matmuls.
- **Quantization-aware training (QAT):** simulate low-precision rounding during training so the model learns to stay accurate after deployment (it does *not* speed up training, since math still runs in high precision).
- **Mixed-precision training (AMP):** keep sensitive copies (master weights, embeddings) in higher precision while running other ops in lower precision.

Production PTQ methods and scaling: symmetric quantization scales around zero, asymmetric adds a zero point, and **per-channel** scaling uses one scale per output channel because a single matrix-wide scale crushes small-magnitude channels. **GPTQ** uses a calibration set (typically around 128 examples) and second-order information to quantize sensitive weights carefully. **AWQ** finds the roughly 1% of salient weights that multiply with large activation outliers and rescales them before quantization; it is typically 1.5–2x faster to apply.

**GGUF** is the self-contained `llama.cpp` packaging format mixing bit widths by layer, with `Q4_K_M` as a common balanced variant. Weights tolerate quantization best, activations are more fragile because of outliers, and KV caches can also be quantized with care. For a 70B model, FP16 needs 140 GB, FP8 halves it to 70 GB (fits one 80 GB GPU), and INT4 brings it to 35 GB.

### 2.4 PEFT, LoRA, and QLoRA

**PEFT** achieves near-full-finetuning quality while updating a tiny fraction of parameters (often <1%), reducing memory and data needs. Early **partial finetuning** was inefficient—on BERT-large, Houlsby et al. (2019) had to update ~25% of parameters just to match full finetuning on GLUE. PEFT has two families:

- **Adapter-based (additive):** insert small trainable modules while keeping original weights frozen. Houlsby et al. (2019) inserted two adapters per BERT layer and came within 0.4% of full finetuning using only 3% of trainable parameters, at the cost of extra inference latency. Other examples: BitFit, IA3, LongLoRA.
- **Soft prompt-based:** prepend trainable continuous vectors (not human-readable tokens) to input or layer activations—**prompt tuning** (input embeddings), **prefix-tuning** (every transformer layer), **P-Tuning**.

**LoRA (Low-Rank Adaptation)** [2] removes the inference-latency penalty by approximating the weight update $\Delta W$ for a frozen $W \in \mathbb{R}^{n \times m}$ as the product of two tiny matrices $A \in \mathbb{R}^{n \times r}$ and $B \in \mathbb{R}^{r \times m}$, with rank $r \ll n, m$. A $9 \times 9$ matrix has 81 parameters, while a $9 \times 1$ times $1 \times 9$ factorization uses 18 parameters ($r = 1$). Because the updated matrix keeps $W$'s exact shape, it can be merged before serving:

$$W' = W + \frac{\alpha}{r} B A$$

**Symbol legend:** $W \in \mathbb{R}^{n \times m}$ = frozen pre-trained weight; $A \in \mathbb{R}^{n \times r}$, $B \in \mathbb{R}^{r \times m}$ = trainable low-rank factors; $r$ = rank ($r \ll n,m$); $\alpha$ = scaling hyperparameter; $B A$ = the low-rank update ($\Delta W$).

Here $\alpha$ scales how strongly the adapter influences base weights (practitioners commonly test $\alpha:r$ ratios between 1:8 and 8:1). During training **$W$ stays frozen**; only $A$ and $B$ receive gradients and Adam optimizer states. The update works because foundation models have very **low intrinsic dimension** after pre-training: adaptation moves in a small subspace. On GPT-3 175B, LoRA matched or beat full finetuning with only ~4.7M trainable parameters (0.0027% of the model) [2].

Where to apply LoRA and how to size it:

- **Target matrices:** most commonly attention projections ($W_q, W_k, W_v, W_o$). Under a fixed 18M parameter budget on GPT-3 175B (96 layers, $d_{model}=12288$, $r=2$, all four attention matrices), trainable parameters are $2 \times d_{model} \times r \times 4 \times 96 = 18{,}874{,}368$. Applying $r=2$ to **all four** attention matrices outperformed $r=8$ on a single matrix; if picking only two, $W_q$ and $W_v$ worked best. Adding LoRA to feedforward (MLP) layers also shows strong gains.
- **Rank $r$:** values between **4 and 64** work well for most tasks; increasing $r$ far beyond task needs rarely improves quality and can overfit. The effective parameter count per projection drops from $d^2$ to $2 r d$.
- **Initialization:** `LoRALayer` initializes $A$ with $1/\sqrt{rank}$ scaling and $B$ at **zeros**, so the adapter starts as a no-op (`B @ A = 0`) and cannot destabilize pretrained behavior on the first update. `merge_lora_weights` folds $B @ A$ back into the base weight for zero-overhead inference.

Concrete memory sizing for **Llama 2 13B** at $r=2$ across all four attention matrices ($W_q, W_k, W_v, W_o$): `40 layers × 5,120 d_model × 2 (A and B) × 2 (rank) × 4 (matrices) = 3,276,800` parameters (3.28M). At 16-bit (2 bytes per parameter) that is **6.55 MB**, versus **26 GB** for the frozen base weights. In the course's implementation, `inject_lora(model, target_modules, rank=8, alpha=16)` freezes base parameters and replaces matching linear modules; `count_parameters` reports total/trainable/frozen percentages; `quantize_to_nf4(tensor, block_size=64)` and `dequantize_from_nf4` simulate 4-bit normal-float quantization with block scales; `train_lora` updates only adapter parameters, and `save_lora_adapter`/`load_lora_adapter` persist them.

Two serving modes:

1. **Merged serving (single task):** pre-merge $W'$ before deployment—**zero extra inference latency**.
2. **Multi-LoRA serving (many tasks/customers):** keep one shared frozen base $W$ in memory and swap small $(A, B)$ adapters dynamically—slightly higher inference latency, dramatic storage savings. For a $4096 \times 4096$ matrix (16.8M parameters) served to **100 customers** at $r=8$ ($4096 \times 8 \times 2 = 65{,}536$ parameters per adapter): 100 merged copies need $16.8\text{M} \times 100 = 1.68\text{B}$ parameters, while one shared base plus 100 adapters needs $16.8\text{M} + 6.55\text{M} = 23.3\text{M}$ parameters—a **72x storage reduction**.

**QLoRA** [3] attacks the base-weight bottleneck because shrinking already-tiny adapters barely moves the needle. Three innovations:

1. **4-bit NormalFloat (NF4):** stores frozen base weights in 4-bit bins tuned for normally distributed pretrained weights, dequantizing to BF16 on the fly during forward and backward computation.
2. **Double quantization:** quantizes the quantization constants themselves to save additional memory.
3. **Paged optimizers:** page optimizer states between GPU VRAM and CPU RAM during memory spikes (long sequences) to avoid out-of-memory crashes.

Together these allowed QLoRA to finetune a **65B-parameter model (Guanaco) on a single 48 GB GPU**, at the cost of slower training from constant quantization/dequantization [3]. The scratch-course memory table shows the practical ladder for an **8B** model: full finetuning roughly **56 GB** (per its simplified convention; see the rigor note above for the corrected 64 GB / 128 GB accounting), LoRA on an FP16 base about **18 GB**, and QLoRA with a 4-bit base about **6 GB**, letting a 24 GB consumer GPU participate.

> [!warning] Technical rigor note: verify any merged adapter
> `merge_lora_weights` is exact for one adapter on a frozen base, but merging multiple adapters or merging into a quantized base can introduce numerical drift. Always evaluate the merged checkpoint against the unmerged adapter on the same eval suite before replacing the serving model.

### 2.5 Model merging and multi-task finetuning

When one model must handle multiple tasks, there are three strategies:

*Table 6: Multi-task finetuning strategies and their main trade-off.*

| Strategy | How it works | Main trade-off |
| --- | --- | --- |
| **Simultaneous finetuning** | Mix all tasks into one dataset and train together | Hard to balance task mixes; needs more data and compute |
| **Sequential finetuning** | Train on Task A, then Task B, then Task C | Prone to **catastrophic forgetting** of earlier tasks |
| **Model merging** | Finetune separate specialists in parallel, then combine weights | Avoids forgetting and needs **no GPU** to merge; results can be experimental |

Model merging differs from **ensembling**: ensembling keeps multiple models separate and combines *outputs* (multiplying inference cost), whereas merging combines *parameters* into one model (keeping inference cost flat). Merging families:

- **Summing (same architecture/size):**
  - **Linear combination (Model Soups / Task Arithmetic):** weighted average of models, or subtract the base model to get **task vectors** ($\tau = W_{\text{ft}} - W_{\text{base}}$) that can add skills or subtract unwanted behaviors.
  - **SLERP (Spherical Linear Interpolation):** interpolates two weight vectors along the shortest arc on a sphere, preserving vector magnitudes better than naive averaging.
  - **Pruning redundant deltas (TIES / DARE):** small finetuning changes interfere when summed; pruning tiny/conflicting deltas and resolving sign conflicts preserves each task's signal.
- **Layer stacking / upscaling ("Frankenmerging"):** stack layers from existing models to create a deeper, larger model without pre-training from scratch, often followed by light finetuning to smooth transitions.
- **Concatenation:** join matrices along a dimension rather than averaging them.

Merging also fits on-device and federated learning: one merged model fits phones, laptops, or edge robots instead of several checkpoints, and federated devices can periodically merge locally trained updates into a shared model.

### 2.6 Finetuning tactics and hyperparameters

Execution comes down to three choices: **base model**, **method**, and **framework**. Two practical workflows:

- **Progression path:** (1) test the training script on the cheapest, fastest model to catch bugs; (2) test the dataset on a mid-tier model—if loss does not drop, fix the data; (3) push performance with the strongest model; (4) train across model sizes to map the cost-quality frontier.
- **Distillation path:** (1) finetune the strongest model on a small, high-quality dataset; (2) use it to generate more training data; (3) finetune a smaller, cheaper model on that synthetic dataset.

Start with **LoRA** before full finetuning, especially with a few hundred to a few thousand examples or when serving multiple task adapters. Managed finetuning APIs are fastest to start; open-source frameworks include **PEFT**, **Axolotl**, **Unsloth**, **LLaMA-Factory**, and **LitGPT**, with **DeepSpeed** and **PyTorch Distributed** for multi-GPU scaling.

Hyperparameters that matter most:

- **Learning rate (LR):** typically `1e-7` to `1e-3`, often 0.1x–1x of the model's final pre-training LR. A wildly bouncing loss curve means LR is too high; increase LR only while the loss curve stays smooth, paired with warmup and decay.
- **Batch size and gradient accumulation:** batches below 8 examples yield noisy updates; large batches consume VRAM. **Gradient accumulation** sums gradients across several micro-batches before one optimizer update, simulating a large effective batch inside tight memory (for example, 8 accumulation steps × micro-batch 2 = effective batch 16).
- **Number of epochs:** one pass over the dataset. Millions of examples often need **1–2 epochs**; thousands may improve over **4–10 epochs**. Stop when validation loss rises while training loss falls.
- **Prompt loss weight:** in SFT the model generates only the response. Weight **0%** trains only response tokens (`create_loss_mask` zeroes prompt tokens); **100%** weights prompt and response equally; a common default is **~10%**. Masking prompt tokens keeps gradients on response behavior rather than prompt memorization and makes loss comparable across prompt lengths.

Two related SFT details: Alpaca showed 52,000 instruction-response pairs cost only \$600 to generate and produced a usable assistant, and a 7B model finetuned on 10,000 high-quality pairs takes roughly an hour on one A100 80 GB at about 3,000 tokens/s. To reduce **catastrophic forgetting** during SFT, mix a small percentage (**2–5%**) of raw pretraining text into SFT batches (all-ones loss mask); `measure_forgetting` tracks how much general-language ability drifted from the base model. Data pipelines also pack documents into fixed-length sequences—below roughly **90% sequence utilization**, packing wastes training compute on padding. A complete pipeline is a hash-chained manifest of typed artifacts (tokenizer vocab/merges, dataset shards and dedup stats, checkpoints and optimizer states, SFT/alignment checkpoints with reference hashes, eval report with contamination checks using exact or 13-gram overlap, quantized weights with calibration hash and accuracy delta, server spec).

> [!warning] Production / technical rigor note: watch validation loss during SFT
> During SFT on 5,000 examples, training loss can drop from 1.8 to 0.2 while validation loss drops from 1.8 to 1.1 and then climbs back to 1.6—clear **overfitting**. Reduce epochs (or add more diverse data, lower LoRA rank, or add regularization) and roll back to the checkpoint with the lowest validation loss.

### 2.7 Dataset engineering: quality, coverage, quantity, and synthesis

Historically ML was **model-centric** (fixed benchmark, better architecture). In the foundation model era teams differentiate through **data-centric AI**: hold the architecture fixed and improve the dataset (fix labels, add edge cases, deduplicate, filter, design data mixes). Competitions such as **DataComp** (2023 CLIP, 2024 language models), **DataPerf**, and **dcbench** reflect this shift. Effort grew with scale too: GPT-3 (2020) credited just **2 people** with data collection/filtering/deduplication/overlap analysis, while GPT-4 (2023) credited **80 people** on data processes before external contractors, plus **11 researchers** on ChatML formatting alone.

Different phases use different datasets and units:

- **Pre-training / continued pre-training:** raw unlabeled sequences measured in **tokens** (Llama 2 used 2 trillion; Llama 3 used ~16 trillion). Chinchilla scaling says model size and training tokens should scale together for a fixed compute budget (70B on 1.4T tokens beat Gopher-era 280B models) [4], while later models such as Llama 3 deliberately overtrain beyond compute-optimal because the smaller serving model is cheaper forever [4].
- **Supervised finetuning (SFT):** `(instruction, response)` pairs measured in **examples** (hundreds to tens of thousands).
- **Preference finetuning:** `(instruction, winning response, losing response)` triplets, or `((instruction, response), score)` for reward models.

Training data also teaches specific behaviors: include explicit chain-of-thought reasoning traces to make models reason step-by-step (*Scaling Instruction-Finetuned Language Models* showed traces can nearly double reasoning accuracy); tool use often needs multi-message formats with source/destination headers and simulated traces; multi-turn data teaches clarification, debugging, and error recovery. Removing bad examples helps the model *unlearn* bad habits.

High-quality finetuning data meets **six criteria**:

1. **Relevant:** matches the actual domain, time period, and user task (19th-century case law hurts a modern legal bot).
2. **Aligned with task requirements:** matches what the user needs—concise when brevity is required, factual when groundedness is required, justified when explanations are required.
3. **Consistent:** two annotators scoring the same example should agree; conflicting labels require crisp **annotation guidelines**.
4. **Correctly formatted:** free of scraped HTML tags, stray trailing whitespace, inconsistent casing, or wrong numeric types.
5. **Sufficiently unique:** minimal duplication so rare patterns are not biased and train/test splits stay uncontaminated.
6. **Compliant:** free of unauthorized PII, copyrighted material, or policy-violating toxic content.

A small clean dataset often beats a massive noisy one: the Yi team found **10K carefully crafted instructions** beat hundreds of thousands of noisy ones, and **LIMA** (*Less Is More for Alignment*, 2023) finetuned a 65B Llama model on just **1,000 curated examples** to tie or beat GPT-4 on 43% of evaluated prompts (with lower robustness than production models). **Data coverage** ensures the model sees short and detailed prompts, typos, multiple languages, open-ended and yes/no outputs, and varying lengths. Zhou et al. (2023) compared three 2,000-example datasets (high-quality only, diverse only, both) on a 7B model; the combination consistently won.

Llama 3's published domain mixes show how phases differ:

*Table 7: Llama 3 domain mixes across pre-training, SFT, and preference finetuning.*

| Domain | Pre-training | SFT | Preference finetuning |
| --- | --- | --- | --- |
| **General knowledge (English)** | 50% | 52.66% | 81.99% |
| **Math and reasoning** | 25% | 21.19% | 5.89% |
| **Coding** | 17% | 14.89% | 6.93% |
| **Multilingual** | 8% | 3.01% | 5.19% |
| **Exam-like** | — | 8.14% | — |
| **Long context** | — | 0.11% | — |

Math, reasoning, and code make up **~42% of pre-training** and **~36% of SFT**—far above their natural web share—because high-quality code and math sharpen general reasoning; annealing on extra code/math near the end of training boosts benchmarks further.

**Data quantity** has no universal number; three factors dominate:

- **Finetuning method:** full finetuning needs tens of thousands to millions of examples; PEFT/LoRA often shines with hundreds to a few thousand.
- **Task complexity:** binary sentiment classification needs far less data than financial-filing QA.
- **Base model strength:** stronger models need *fewer* finetuning examples (the opposite of pre-training). In OpenAI's SNLI experiments, with **100 examples** stronger models clearly outperformed weaker ones; by **550,000 examples** all five models converged to similar accuracy.

Start with **50–100 carefully crafted examples** and plot a scaling curve across 25%, 50%, and 100% subsets: a steep slope justifies more data; a plateau signals diminishing returns. Watch for **ossification**: with millions of examples and a small model, pre-trained weights can resist adapting, making training from scratch worth evaluating.

**Data acquisition and annotation:** your best source is usually your own application's users (a data flywheel) because it matches production distribution. Before building from scratch, check Hugging Face, Kaggle, Google Dataset Search, Data.gov, UCI, AWS Open Data, and `lm-evaluation-harness` benchmarks—and **always audit licenses and data lineage**, because a permissively licensed dataset can still contain restricted subsets. When annotating internally, writing unambiguous annotation guidelines is often the hardest step; reuse the same guidelines as your evaluation rubric.

Because high-quality human data is slow and expensive, teams use two programmatic strategies:

- **Data augmentation:** creates new examples by transforming **real** data (flipping images, paraphrasing questions, translating text).
- **Data synthesis:** generates **new artificial** data that mimics real-world properties (procedural rules, API simulations, LLM-generated instructions and responses).

Teams synthesize data for five reasons: **quantity**, **coverage** (rare classes, adversarial cases, edge conditions), **quality** (AI-generated tool traces or more consistent preference scoring), **privacy** (synthetic medical records or insurance claims), and **distillation** into cheaper models.

AI-powered synthesis techniques:

- **Simulations and self-play:** simulate API responses (*StableToolBench*) without live calls, or run two models against each other (support agent versus customer).
- **Paraphrasing and translation:** *MetaMath* rewrote 15,000 MATH and GSM-8K problems into ~400,000 variations. For translation, **back-translation** checks quality: translate $X \to Y \to X'$ and keep $Y$ only if $X'$ faithfully matches $X$.
- **Instruction synthesis (Self-Instruct / Alpaca):** start from a small seed set (Alpaca used 175 human-written tasks) and prompt a strong LLM to generate thousands of diverse `(instruction, response)` pairs. **Evol-Instruct** pushes further by iteratively rewriting instructions to add constraints, deepen reasoning, or increase complexity, then generating responses for the evolved prompts. *UltraChat* expanded 30 topics × 30–50 subtopics into multi-turn dialogues.
- **Reverse instruction:** rather than asking an LLM to write long answers (which invites hallucinations), take high-quality human documents (books, Wikipedia, docs) and ask the LLM to generate the *prompt* that would elicit that document.
- **AI preference pairs:** use an AI judge to pick `(winning, losing)` pairs, but run the judge **twice with swapped response order** and keep the triplet only when both runs agree, eliminating position bias.

**Case study: Llama 3.1's verifiable coding synthesis pipeline** generated over **2.7 million** synthetic coding SFT examples with an automated generate-test-repair loop:

```mermaid
flowchart LR
    A["Generate diverse problem descriptions"] --> B["Generate solution + CoT"]
    B --> C["Generate unit tests (AI)"]
    C --> D["Run parser, linter, and tests"]
    D -->|"Fail"| E["Prompt model to self-correct with error feedback"]
    E --> D
    D -->|"Pass all checks"| F["Include in SFT dataset"]
```

*Figure 2: Verifiable coding-data synthesis loop—execution feedback filters and repairs synthetic traces before they enter the SFT set.*

Roughly **20%** of initially failing solutions self-corrected using execution feedback, turning failed drafts into high-quality training traces. For tasks without unit tests, verify synthetic data with **AI judges** (1–5 rubric scores, pass/fail classifiers), factual inconsistency checks, topic/outlier detectors, or heuristics (Self-Instruct dropped empty, overly short/long, repetitive, or input-echoing outputs). In **model distillation**, a smaller **student** trains on a larger **teacher's** outputs: DistilBERT kept 97% of BERT's quality at 40% smaller size and 60% faster speed, and Alpaca trained Llama 7B on `text-davinci-003` outputs. Always check the teacher model's license—many prohibit training competing models on their outputs.

Synthetic data has **four hard limitations**:

1. **Quality control:** unverified synthetic data quietly poisons training.
2. **Superficial imitation:** a weaker student can learn the *style* of confident solutions without actual reasoning, increasing hallucinations (*The False Promise of Imitating Proprietary LLMs*, 2023).
3. **Model collapse:** recursively training on unverified AI outputs makes models forget rare events and narrow their distributions. Models favor probable tokens over rare tails, so each generation shaves off diversity until outputs are repetitive and degraded. Gerstgrasser et al. (2024) show that **mixing real data with synthetic data** prevents collapse.
4. **Obscure data lineage:** if a teacher memorized copyrighted text or evaluation benchmarks, synthetic outputs can leak copyright risk or **contaminate your benchmarks**.

> [!question]- Think first: Why does training each new model generation purely on synthetic outputs from the previous generation cause model collapse, and what is the cheapest reliable fix?
> **Solution:** Generative models over-sample high-probability outputs and drop low-probability tail events, so each recursive round narrows the distribution and loses rare knowledge and linguistic diversity. Prevent it by **anchoring training on real human data mixed with programmatically verified synthetic data** (tests, linters, compilers, back-translation), rather than training on raw self-generated output.

### 2.8 The four-step data processing pipeline

Processing large datasets can take hours or days. Keep an **immutable copy of raw data** (never mutate in place), run **dry-run tests** on a small sample before scaling scripts, and order steps to save compute (drop cheap duplicates and obvious junk before expensive model-based cleaning).

**Step 1: inspect data manually first.** Spend 15 minutes looking directly at raw examples before writing any training script. Plot distributions of token counts, input/response lengths, topics, languages, and annotator scores, and inspect outliers. Check inter-annotator disagreement to spot ambiguous guidelines or fatigued annotators (annotations written in the second half of long sessions tend to drop in quality).

**Step 2: deduplicate data.** Duplicates skew distributions, bias the model, waste compute, and cause **train/test contamination**. In an Anthropic study (Hernandez et al., 2022), repeating just **0.1% of data 100 times** degraded an 800M model to perform like a **400M model**. Decide what counts as a duplicate (whole document, paragraph, sentence, exact versus fuzzy ~80% overlap), then choose a method:

- **Pairwise comparison:** exact, n-gram, fuzzy, or semantic similarity against every item—accurate but $O(n^2)$, too slow at scale.
- **Hashing (MinHash, Bloom filters):** hash examples into buckets and compare only within matching buckets, scaling to millions or billions of documents (`datasketch`). The scratch-course implementation builds 5-gram shingles, computes MinHash signatures with `num_hashes=128`, partitions signatures into `bands=16` LSH buckets so near-duplicates collide, then verifies candidate pairs with exact similarity at `threshold=0.8` and keeps one copy.
- **Dimensionality reduction:** compress items into vectors and run approximate nearest-neighbor search to catch semantic duplicates.

**Step 3: clean and filter data.** Remove extraneous markup, non-compliant data (PII, toxicity, copyrighted text), and low-quality examples. Databricks found stripping stray HTML and Markdown tokens **improved accuracy by 20%** while **cutting input token lengths by 60%**. Heuristic quality filters drop navigation menus, listing spam, or symbol soup—for example `quality_filter(text, min_words=50, max_ratio_caps=0.3, max_ratio_special=0.1)` in the scratch pipeline—and perplexity filtering can flag incoherent or out-of-distribution rows. If you still have more data than compute budget, use **active learning** or **importance sampling** to keep the highest-value examples.

**Step 4: format data to match inference exactly.** Every model expects a specific **tokenizer** and **chat template**; mismatched templates cause silent, bizarre bugs. Finetuning prompts do not need the bulky instructions and few-shot examples used during prompting because the model learns those from the training pairs.

**Bad:** training a classifier on `burger -->` and querying it with `burger --> ` (an extra trailing space alters tokenization) or with `Item: burger -->`.

**Good:** using the exact same chat template and delimiter string during training and inference, verified with an automated formatting unit test.

A common diagnostic pattern: if scraped product reviews produce suspiciously long training sequences and poor summary quality, check **raw-example inspection plus HTML/Markdown stripping** (which can bloat token counts by 60% and hurt accuracy) and **deduplication** (MinHash/LSH or exact hashing) before changing model hyperparameters.

## 3. Cross-domain connections

- **Artifact and dataset storage:** the manifest/hash-chain pipeline pattern mirrors object-storage versioning and content addressing described in [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage|Blob Storage]] and the immutable backup discipline in [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync|Data Durability, Backups, and CouchDB Sync]]. Keep raw datasets immutable and hash every stage output so a bad checkpoint can be traced to its exact inputs.
- **GPU cost governance:** training and finetuning spend maps directly to the tagging, budget, and compliance controls in [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as Code, Compliance, and FinOps]]; gate expensive runs with FLOP/GPU-hour/dollar plans before launching, just as infrastructure-as-code gates plan changes.
- **Serving the result:** once a model or adapter is trained, memory sizing, quantization, and multi-LoRA serving connect to [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]], which covers KV-cache memory and serving-engine batching.
- **Static versus dynamic knowledge:** the form-versus-facts split is the retrieval counterpart of [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]] and the prefix-layout discipline in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].
- **Hardware and roofline:** activation recomputation, HBM capacity, and mixed-precision math connect to [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]] and the accelerator hierarchy it describes; deeper attention internals live in [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]].

## 4. Common traps and troubleshooting

*Table 8: Finetuning and dataset-engineering troubleshooting map.*

| Symptom | Likely cause | Diagnostic signal | Fix |
| --- | --- | --- | --- |
| Inconsistent JSON or schema after a vague prompt | Jumping to finetuning before defining evals or trying few-shot prompting | No fixed eval set or prompt versions | Build eval suite, iterate system prompts and few-shot examples, use schema validation/constrained decoding, finetune only if behavioral failures persist |
| Model cites outdated policies after finetuning | Baking fast-changing facts into weights | Eval shows stale facts on current-events questions | Switch to RAG over live documents; keep finetuning for form or tone |
| OOM during full finetune even though weights fit | Ignoring gradients, optimizer states, activation spikes | Peak VRAM far above `N × 2` bytes; long sequences trigger OOM | Budget weights + gradients + Adam states (use `16N` mixed precision for planning), add gradient checkpointing, offload, FSDP/ZeRO, or switch to LoRA/QLoRA |
| Training loss bounces wildly | Learning rate too high | Loss spikes/oscillations | Lower LR, add warmup and decay; keep LR only as high as smooth descent allows |
| Training loss falls, validation loss rises | Overfitting (too many epochs, rank too high, data too small) | Diverging train/val curves | Reduce epochs, roll back to best validation checkpoint, increase data diversity, lower rank, add regularization |
| Unstable NaNs or `INF` losses | Using FP16 for large activations/gradients | Overflow to `INF` in FP16 values such as `123456.789` | Use BF16 mixed precision with FP32 master weights/loss math |
| Accuracy collapses on production inputs with one extra space | Training/inference chat template and delimiter mismatch | Token counts differ at the delimiter | Lock the exact template and delimiter, add a round-trip formatting unit test |
| Model forgets general abilities after SFT | Catastrophic forgetting | `measure_forgetting` drift, degraded general chat | Mix 2–5% raw pretraining text into SFT batches and mask prompt tokens correctly |
| Merged adapter behaves worse than the adapter | Numerical drift when merging multiple adapters or into a quantized base | Eval delta between merged and unmerged | Run the eval suite on both checkpoints before replacing the serving model |
| Synthetic-data finetune degrades over generations | Model collapse, superficial imitation, or benchmark contamination | Tail diversity shrinks, hallucinations rise, eval scores leak into training | Verify synthetic data programmatically, mix with real human data, keep a lineage hash and contamination check |
| Dataset dedup runs take days | Pairwise $O(n^2)$ comparisons | Comparing every pair of documents | Use MinHash/LSH, Bloom filters, or ANN over embeddings |
| "Model is only X GB" but serving OOMs | Counting quantized weights while forgetting KV cache and activations | KV blocks alone tens of GB at concurrency | Budget weights + KV cache + activations holistically; see the serving concept |

## 5. Expert judgment (when to use and when not to)

*Table 9: Adaptation choices—default method, upgrade experiment, and when to avoid.*

| Need | Default choice | Upgrade experiment | Avoid when |
| --- | --- | --- | --- |
| Wrong facts / changing policy data | RAG (start with BM25, then hybrid) | Reranking + query rewriting | Facts change often—never bake them into weights |
| Strict output format, niche DSL, consistent tone | Systematic prompting + schema validation/constrained decoding | LoRA/SFT on curated `(instruction, response)` pairs | Fewer than ~50-100 clean examples without an eval loop |
| Domain vocabulary without labeled tasks | Continued pre-training on raw domain text | Mix with instruction data | Small corpus or high risk of forgetting |
| Many enterprise customers, one base model | Multi-LoRA serving over a shared frozen base | Merge per-customer adapters for single-task serving | Latency-critical single task where merging is exact—merge and evaluate |
| Tight GPU budget | QLoRA (NF4 + double quantization + paged optimizers) | LoRA on FP16 base, then full finetune if quality ceiling demands | Base model already small enough for full finetuning on available GPUs |
| Multiple skills, no forgetting | Parallel specialists + model merging (soups/task vectors/SLERP/TIES/DARE) | Light finetuning on merged model | Tasks conflict structurally or outputs require separate ensembling |
| Synthetic data to scale a dataset | Verifiable synthesis (tests/linters/back-translation) mixed with real data | Distillation from a stronger teacher | No programmatic verifier and no real-data anchor—model collapse risk |
| Limited labels | Stronger base model + LoRA; test 50–100 examples and plot scaling curve | Active learning / importance sampling | Oracle-style tasks needing massive full-finetuning data |

The strongest expert habit is **measuring before paying**: build the eval suite first, test adaptation on 50–100 examples, plot the scaling curve, and only then commit to data collection or GPU memory. Choose `16N` memory math for real capacity planning, use gradient checkpointing and sharding before buying larger GPUs, and treat synthetic data as a verified supplement rather than a replacement for human data.

## Active recall

**Question 1:** A legal Q&A assistant cites last year's tax brackets and also refuses your custom XML schema. What do you do first, and what do you do only if the problem persists?

> [!success]- Show solution
> **Answer:** Add **RAG** over the current tax documents first; add finetuning (or constrained decoding/schema validation) only if the XML format failure persists after retrieval.
>
> **Why:** Outdated facts are an information-based failure that retrieval fixes cheaply and immediately without retraining, while strict output form is a behavioral failure that finetuning or constrained decoding can address.

**Question 2:** Estimate full-finetuning memory for a 13B model with Adam in the pure-16-bit convention and in BF16 mixed precision with FP32 master weights, excluding activations. Why do the two numbers differ?

> [!success]- Show solution
> **Answer:** Pure-16-bit: **104 GB** (26 GB weights + 78 GB gradients and Adam states at 3 extra 2-byte values per parameter). BF16 mixed precision with FP32 master weights and FP32 Adam states: **208 GB**.
>
> **Why:** Real mixed-precision training stores an FP32 master weight copy and FP32 optimizer moments, so the per-parameter state doubles from `8N` bytes to `16N` bytes; the 104 GB figure is a simplified lower bound and both exclude activations.

**Question 3:** For Llama 2 13B with LoRA rank 2 applied to $W_q, W_k, W_v, W_o$ across 40 layers and model dimension 5,120, how many trainable parameters does LoRA add and how many bytes is the adapter at 16-bit?

> [!success]- Show solution
> **Answer:** `40 × 5,120 × 2 × 2 × 4 = 3,276,800` parameters (about **3.28M**), or about **6.55 MB** at 2 bytes per parameter.
>
> **Why:** Each layer contributes `2 × d_model × r` parameters per targeted matrix (A and B), multiplied by rank 2 and four attention matrices; the frozen base still consumes 26 GB, which is why QLoRA quantizes the base rather than the adapter.

**Question 4:** A team trains generation after generation on unverified outputs from the previous model and sees quality decay. What is this called, why does it happen, and how do you prevent it while still using synthetic data?

> [!success]- Show solution
> **Answer:** **Model collapse**: recursive training on AI-generated data over-samples probable tokens and drops rare tail events, shrinking diversity each generation. Prevent it by mixing **real human data** with **programmatically verified synthetic data** (unit tests, linters, compilers, back-translation, order-swapped AI judges) and keeping lineage/contamination checks.
>
> **Why:** Generative models prefer high-probability patterns, so unanchored recursive loops irreversibly narrow the distribution; verification removes wrong traces and real-data anchoring preserves the tails.

**Question 5:** A team must serve 100 customer-specific adapters on one base model and cut cost; should they merge 100 full models or use multi-LoRA? Quantify for a single $4096 \times 4096$ matrix at rank 8.

> [!success]- Show solution
> **Answer:** Use **multi-LoRA**. 100 merged copies require $16.8\text{M} \times 100 = 1.68\text{B}$ parameters, while one shared base plus 100 rank-8 adapters ($65{,}536$ parameters each) needs $16.8\text{M} + 6.55\text{M} \approx 23.3\text{M}$ parameters—a **72x storage reduction**—at the cost of slightly higher inference latency from dynamic adapter swaps.
>
> **Why:** LoRA's low-rank factors are tiny relative to the base; sharing the frozen base amortizes weight memory across tasks while keeping per-task adaptation cheap.

## References

[1] Long Ouyang, Jeff Wu, Xu Jiang et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — Establishes the SFT → reward model → PPO+KL RLHF pipeline and the alignment-tax concept.

[2] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — Introduces low-rank adapter updates that match full finetuning with orders of magnitude fewer trainable parameters.

[3] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — Combines 4-bit NormalFloat, double quantization, and paged optimizers to finetune 65B models on a single 48 GB GPU.

[4] Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch et al. (2022). *Training Compute-Optimal Large Language Models.* arXiv:2203.15556. https://arxiv.org/abs/2203.15556 — Chinchilla scaling: parameters and training tokens should scale together for a fixed compute budget.

[5] Jared Kaplan, Sam McCandlish, Tom Henighan et al. (2020). *Scaling Laws for Neural Language Models.* arXiv:2001.08361. https://arxiv.org/abs/2001.08361 — Empirical power-law scaling of loss with parameters, data, and compute.

[6] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase et al. (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — Shards optimizer states, gradients, and parameters to remove data-parallel memory redundancy.

[7] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — Chapters 7–8: finetuning stages, memory math, PEFT/LoRA/QLoRA, model merging, hyperparameters, and the dataset-engineering pipeline.

[8] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media — Numerical formats, mixed precision, hardware memory hierarchy, and performance implications of quantization and parallelism.
