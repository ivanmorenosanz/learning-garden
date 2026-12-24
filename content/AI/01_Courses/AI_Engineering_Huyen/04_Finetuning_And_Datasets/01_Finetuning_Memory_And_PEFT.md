---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 7"
  - "Hu et al. (2021) — LoRA: Low-Rank Adaptation of Large Language Models"
  - "Dettmers et al. (2023) — QLoRA: Efficient Finetuning of Quantized LLMs"
  - "Ouyang et al. (2022) — Training language models to follow instructions with human feedback"
  - "Rajbhandari et al. (2019) — ZeRO: Memory Optimizations Toward Training Trillion Parameter Models"
  - "Shoeybi et al. (2019) — Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism"
  - "Kingma & Ba (2014) — Adam: A Method for Stochastic Optimization"
  - "Loshchilov & Hutter (2017) — Decoupled Weight Decay Regularization"
  - "Brown et al. (2020) — Language Models are Few-Shot Learners"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - finetuning
  - peft
  - lora
  - qlora
  - quantization
  - model-merging
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Finetuning, memory bottlenecks, and PEFT

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Theme: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering#Theme 4 — Adaptation: finetuning and dataset engineering|Theme 4 — Adaptation: finetuning and dataset engineering]] · Prev: [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory|02 — RAG, agents, and memory]] · Next: [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis|02 — Dataset engineering and synthesis]]

> [!abstract] Abstract
> Finetuning adapts a foundation model by continuing gradient-based optimization on task data, promising better format adherence, domain behavior, and distillation than prompting alone [1]. Unlike inference, each training step stores activations, one gradient per trainable parameter, and optimizer states — two more per parameter for Adam [7] — so full finetuning with Adam costs roughly $8N$ bytes in a simplified 16-bit accounting and $16N$ bytes in realistic BF16 mixed precision before activations, placing a 7B model at 56–112 GB and a 70B model at 560–1,120 GB [1]. Parameter-efficient finetuning (PEFT) sidesteps this bill: LoRA freezes the base weight $W$ and learns a low-rank update $\Delta W = \frac{\alpha}{r}BA$ that can be merged into $W$ at zero inference latency [2], while QLoRA combines 4-bit NormalFloat base weights, double quantization, and paged optimizers to finetune a 65B model on a single 48 GB GPU [3]. The chapter also covers the decision boundary against RAG ("form vs. facts"), quantization formats such as BF16 and NF4, multi-adapter serving, and model merging across task specialists.

**In one sentence:** Finetuning adapts a foundation model's behavior by updating some or all of its weights, which introduces heavy GPU memory bottlenecks that modern techniques like quantization, LoRA, QLoRA, and model merging solve.

**If you remember only one thing:** Finetuning is for **form** (behavior, style, output structure, distillation), while RAG is for **facts** (private, dynamic, or up-to-date knowledge)—and you should almost always exhaust prompting and simple RAG before paying the memory, data, and maintenance costs of finetuning.

## Prerequisites

- How foundation models are pre-trained and post-trained: [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/02_Understanding_Foundation_Models|02 — Understanding foundation models]].
- Evaluation pipelines before you adapt any model: [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/02_Evaluating_AI_Systems_And_Model_Selection|02 — Evaluating AI systems and model selection]].
- Prompt engineering, few-shot examples, and RAG fundamentals: [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense|01 — Prompt engineering and defense]] and [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory|02 — RAG, agents, and memory]].
- Deep dive that pairs with this chapter: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]] for activation checkpointing, mixed-precision accounting, LoRA sizing, and dataset pipelines.

> [!info] New to finetuning?
> Think of a foundation model as a chef trained in thousands of restaurants. Prompting is handing the chef a recipe card for tonight's dish; RAG is handing the chef a folder of the restaurant's current menu and supplier lists. Finetuning is sending the chef to a week-long specialization course so knife skills and plating become second nature. The course works wonders for style and technique, but it requires expensive training facilities (GPU memory), a carefully prepared curriculum (data), and retraining whenever the menu changes. That is why most kitchens start with recipe cards and folders, and only send chefs to specialization when behavior—not facts—is the bottleneck.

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

*Figure 1: Diagnostic decision tree for model adaptation. Information-based failures route to RAG; behavior-based failures route to finetuning, and both can be combined when evidence justifies it [1].*

## 1. Finetuning overview: transfer learning and training stages

Finetuning is adapting an existing base model to a specific task by further training the whole model or part of it. Unlike prompt engineering or RAG—which leave weights frozen and change the input context—finetuning directly modifies the model's parameters.

In plain terms, finetuning is a form of **transfer learning**. Instead of teaching a model to read language and solve your specialized task from scratch, you start with a model that already learned rich language patterns from massive pre-training data and nudge that knowledge toward your target behavior. This dramatically improves **sample efficiency**: a task like legal question answering might require millions of examples from scratch, but only a few hundred examples when finetuning a strong base model.

Think of it like learning a second musical instrument: if you already know piano, you transfer concepts like rhythm, pitch, and harmony rather than starting from zero. InstructGPT framed finetuning as *unlocking* capabilities the base model already possesses internally but that are hard to trigger reliably through prompting alone [4].

Finetuning is not the only transfer learning method. **Feature-based transfer** uses a pre-trained model to extract vector embeddings and feeds them into a separate downstream model (such as a classifier head). Finetuning, by contrast, continues training the neural network itself.

Because any training performed after pre-training counts as finetuning, it appears in several distinct forms:

*Table 1: Finetuning stages grouped by training objective, data format, and primary use case [1].*

| Stage / Type | Training objective | Typical data format | Primary use case |
| --- | --- | --- | --- |
| **Continued pre-training** | Self-supervised next-token prediction | Raw unlabeled text sequences | Injecting domain vocabulary (e.g., raw legal docs, a low-resource language) before expensive annotation |
| **Supervised finetuning (SFT)** | Instruction / response imitation | `(instruction, response)` pairs | Teaching instruction following, output format, classification, or domain Q&A |
| **Infilling finetuning** | Fill-in-the-blank prediction | `(prefix, middle, suffix)` | Code debugging and text editing (can be applied even to autoregressive base models) |
| **Preference finetuning** | Maximize human preference via RL/alignment | `(instruction, winning, losing)` | Aligning tone, helpfulness, and safety |
| **Long-context finetuning** | Adapted positional embeddings + long inputs | Extended document sequences | Expanding context windows (e.g., Code Llama extending Llama 2 from 4,096 to 16,384 tokens) |

As an application developer, you *can* finetune a raw pre-trained base model, but you will most often finetune a model that has already been post-trained (instruction-tuned). The closer the starting model is to your target behavior, the less data and compute you need.

## 2. When to finetune (and when not to)

Because finetuning requires data curation, ML training expertise, GPU hardware, and ongoing maintenance, it is rarely the first step in a project. Before touching weights, compare its upside against its real operational costs.

### Reasons to finetune

- **Format, syntax, and style consistency:** Models excel at common formats like JSON or YAML, but may fail on niche DSLs, strict internal schemas, or complex semantic parsing. Finetuning teaches exact adherence to form.
- **Domain-specific capabilities:** Out-of-the-box models may struggle with rare SQL dialects, specialized coding patterns, or nuanced medical/legal reasoning.
- **Distillation (smaller, faster, cheaper models):** You can finetune a small model to imitate a much larger teacher model. Grammarly's finetuned Flan-T5 models outperformed a specialized GPT-3 variant on writing-assistant tasks while being **60x smaller**, using only 82,000 instruction pairs.
- **Bias mitigation:** Carefully curated finetuning data can counteract stereotypes learned during pre-training (for example, showing diverse demographic names across leadership roles).
- **Prompt-length savings (historically):** Before prompt caching, baking 20–50 few-shot examples into weights shortened every request. Prompt caching reduces this cost advantage, though finetuning still has no context-window cap on the number of training examples it can absorb.

### Reasons not to finetune

- **Performance degradation on other tasks:** Finetuning on one narrow task (such as order modifications) often hurts performance on previously strong tasks (such as product recommendations or general chat).
- **High up-front investment and maintenance:** You need clean annotated data, ML debugging skills (learning rates, overfitting, optimizer behavior), serving infrastructure, and a clear policy for when to re-finetune onto newer, stronger base models.
- **Rapidly improving general-purpose models:** Specialized models can be overtaken quickly. BloombergGPT (50B parameters, ~1.3M A100 GPU hours, USD 1.3M–2.6M compute cost) scored 75.07 F1 on FiQA and 43.41% on ConvFinQA in March 2023—yet zero-shot GPT-4-0314, released the same month, scored **87.15 F1** and **76.48%**, respectively. When the goal is cheaper serving rather than new behavior, post-training compression — weight quantization formats (GPTQ, AWQ, SmoothQuant), structured pruning, and knowledge distillation into smaller students — is usually a better first lever than finetuning a smaller model from scratch; the full trade-off map lives in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Model_Quantization_Pruning_And_Distillation|Model Quantization, Pruning, and Distillation]].

**Bad:** Jumping straight to finetuning after a vague two-line prompt produced inconsistent JSON, without building an eval set or testing systematic few-shot prompts.

**Good:** Building an evaluation pipeline first, iterating through clear system prompts and few-shot examples, adding simple retrieval for missing facts, and finetuning only when behavioral failures remain measurable and persistent.

### Finetuning vs. RAG: form vs. facts

When prompting hits a ceiling, diagnose *why* the model is failing:

- **Information-based failures** mean the model lacks private data or has outdated facts (e.g., citing an old album count past its knowledge cutoff). **RAG** fixes these failures by retrieving current, grounded sources at inference time.
- **Behavior-based failures** mean the model has the facts but produces the wrong tone, misses required sections, or breaks a strict output syntax. **Finetuning** fixes these failures by reshaping how the model responds.

In *Fine-Tuning or Retrieval?* (Ovadia et al., 2024), RAG dramatically beat finetuning on current-events question answering—and **base model + RAG** even outperformed **finetuned model + RAG** on that factual task:

*Table 2: Accuracy on current-events QA across base, RAG, and finetuned variants (Ovadia et al. 2024, as reported in [1]). Bold marks the best result per row.*

| Model | Base | Base + RAG | FT-reg | FT-par | FT-reg + RAG | FT-par + RAG |
| --- | --- | --- | --- | --- | --- | --- |
| Mistral-7B | 0.481 | **0.875** | 0.504 | 0.588 | 0.810 | 0.830 |
| Llama 2-7B | 0.353 | **0.585** | 0.219 | 0.392 | 0.326 | 0.520 |
| Orca 2-7B | 0.456 | **0.876** | 0.511 | 0.566 | 0.820 | 0.826 |

Still, RAG and finetuning are not mutually exclusive. In the same study's MMLU experiments, combining RAG with a finetuned model improved performance 43% of the time (while offering no gain over RAG alone 57% of the time).

> [!question]- Think first: Your legal Q&A assistant cites last year's tax brackets and also refuses to output your custom XML schema. Which adaptation step do you try first, and why?
> **Solution:** Start with **RAG** (even simple keyword/BM25 search) to fix the outdated tax brackets, because information-based failures are cheaper and safer to solve with retrieval than by baking changing facts into weights. Add **finetuning** (or constrained decoding) afterward only if the model still fails to follow your custom XML schema.

## 3. Memory bottlenecks: why finetuning needs so much GPU RAM

Compared to inference, finetuning consumes dramatically more GPU memory. Most modern finetuning techniques—especially PEFT and quantized training—exist specifically to shrink that memory bill so models fit on accessible hardware. The full derivation (including activation memory, gradient checkpointing, and precision tables) is in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]].

### Backpropagation and trainable parameters

During **inference**, the model runs only a **forward pass** to compute outputs from inputs. No weights change, so no extra training state is stored.

During **training**, each step runs both a forward pass and a **backward pass** (backpropagation):

1. Compute the **loss** (how far the predicted output is from the ground truth).
2. Compute one **gradient** per **trainable parameter** (how much each weight contributed to the error). Frozen parameters do not need gradients.
3. Update each trainable parameter using an **optimizer**. For transformers, **Adam** is the dominant optimizer [7], typically decoupled from weight decay via AdamW [8].

Each optimizer keeps extra state values for every trainable parameter:

- **Vanilla SGD:** 0 optimizer states per trainable parameter.
- **SGD with momentum:** 1 optimizer state per trainable parameter.
- **Adam:** 2 optimizer states per trainable parameter (momentum and variance).

### Exact memory math (inference vs. training)

Let $N$ be the total number of parameters and $M$ be the bytes per parameter.

For **inference**, you store model weights plus activations and the KV cache (commonly approximated at ~20% overhead for typical workloads, though long contexts and large batches push it higher):

$$\text{Inference memory} \approx N \times M \times 1.2$$

- $N$: parameter count; $M$: bytes per parameter (2 for FP16/BF16, 4 for FP32).
- The $1.2$ factor approximates activation and KV-cache overhead.

For **training**, you store four components:

$$\text{Training memory} = \text{model weights} + \text{activations} + \text{gradients} + \text{optimizer states}$$

With **Adam**, every trainable parameter stores 3 extra values: 1 gradient + 2 optimizer states. That is why reducing the number of trainable parameters saves massive memory.

Let's work through concrete numbers using 2 bytes per value (16-bit precision), excluding activations for a moment to isolate weights, gradients, and optimizer states:

*Table 3: Simplified 16-bit full-finetuning memory budget (weights + gradients + Adam states, excluding activations) versus inference estimate [1].*

| Model size ($N$) | Weights (FP32, 4 B) | Weights (FP16/BF16, 2 B) | Inference est. (16-bit, $\times 1.2$) | Full FT gradients + Adam (16-bit) | Total full FT (no activations) |
| --- | --- | --- | --- | --- | --- |
| **7B** | 28 GB | 14 GB | 16.8 GB | $7\text{B} \times 3 \times 2\text{ B} = 42\text{ GB}$ | **56 GB** |
| **13B** | 52 GB | 26 GB | 31.2 GB | $13\text{B} \times 3 \times 2\text{ B} = 78\text{ GB}$ | **104 GB** |
| **70B** | 280 GB | 140 GB | 168.0 GB | $70\text{B} \times 3 \times 2\text{ B} = 420\text{ GB}$ | **560 GB** |

Now compare what happens if you train only **1B** trainable parameters on the 13B model instead of all 13B: gradients + Adam states drop from $78\text{ GB}$ down to $1\text{B} \times 3 \times 2\text{ B} = 6\text{ GB}$!

> [!warning] Technical rigor note: 8N pure-16-bit estimate vs. 16N mixed-precision training
> The table above uses Chip Huyen's simplified **pure 16-bit** formula (`8N` bytes: $2N$ weights + $2N$ gradients + $4N$ Adam states), giving **56 GB** for 7B, **104 GB** for 13B, and **560 GB** for 70B. Real PyTorch **BF16 mixed-precision training** keeps an **FP32 master weight copy** plus **FP32 Adam momentum and variance**, which is `16N` bytes ($2N$ weights + $2N$ gradients + $4N$ master + $8N$ Adam states) and doubles the memory to **112 GB** for 7B, **208 GB** for 13B, and **1,120 GB** for 70B **before activations**. Use `16N` for real capacity planning and treat `8N` as an idealized lower bound. Distributed memory optimizations such as ZeRO shard these states across devices [5], and tensor/pipeline parallelism partitions weights themselves [6].

Even after accounting for weights, gradients, and optimizer states, one major memory term is still missing from both estimates.

**Activations** must be saved during the forward pass to compute gradients in the backward pass. For long sequences or large batch sizes, activation memory can exceed the model's weight memory. **Gradient checkpointing** (activation recomputation) avoids storing most activations by recomputing them during the backward pass—trading extra compute time for much lower VRAM usage.

### Numerical representations and quantization

Every number in a neural network takes a fixed number of bits, split between **sign** (1 bit), **range** (exponent bits, controlling how large/small a number can be), and **precision** (significand/mantissa bits, controlling decimal detail).

*Table 4: Numerical formats used in LLM training, finetuning, and inference.*

| Format | Bits | Bytes | Range vs. precision trade-off | Typical role |
| --- | --- | --- | --- | --- |
| **FP32** | 32 | 4 B | Full standard range and high precision (single precision) | Master weights / loss math |
| **TF32** | 19 | ~2.4 B | FP32 range, FP16 precision (NVIDIA GPU format) | Accelerated matmuls |
| **FP16** | 16 | 2 B | High precision, narrow range (overflows to `INF` on large values) | Inference, mixed precision |
| **BF16** | 16 | 2 B | Same wide range as FP32, lower precision than FP16 | Modern LLM training & finetuning |
| **FP8** | 8 | 1 B | Very compact floating point for newer accelerators | Fast training / inference |
| **INT8 / INT4** | 8 / 4 | 1 B / 0.5 B | Fixed-point integers; extreme memory savings | Quantized inference |
| **NF4** | 4 | 0.5 B | Information-theoretically optimal 4-bit bins for zero-mean normal weights | QLoRA base weights |

**BF16 vs. FP16 in practice:** Both use 2 bytes, but converting `1234.56789` gives `1235.0` in FP16 (0.035% error) and `1232.0` in BF16 (0.208% error). However, converting `123456.789` **overflows FP16 to `INF`**, while BF16 cleanly stores `123392.0`. That wide dynamic range is why BF16 dominates LLM training.

**Quantization** converts weights from a higher-bit format to a lower-bit format:

- **Post-training quantization (PTQ):** Train in high precision, then compress to INT8/INT4 for cheaper inference.
- **Quantization-aware training (QAT):** Simulate low-precision rounding during training so the model learns to stay accurate after deployment (does *not* speed up training, since math still runs in high precision).
- **Mixed-precision training (AMP):** Keep sensitive copies (like master weights or embeddings) in higher precision (FP32/BF16) while running less-sensitive ops (activations, gradients) in lower precision to cut memory and speed up compute without diverging.

> [!question]- Think first: You want to full-finetune a 7B model with Adam in 16-bit precision on a single 24 GB consumer GPU. Will it fit?
> **Solution:** No. Loading the 7B weights takes $7\text{B} \times 2\text{ B} = 14\text{ GB}$, and full-finetuning gradients plus Adam states take another $7\text{B} \times 3 \times 2\text{ B} = 42\text{ GB}$, totaling **56 GB** before even counting activations. You need quantization, CPU offloading, multi-GPU sharding, or PEFT (like LoRA/QLoRA).

## 4. Parameter-efficient finetuning (PEFT), LoRA, and QLoRA

Full finetuning updates every parameter in the model. Even **partial finetuning** (freezing earlier layers and updating only the top layers) is relatively inefficient—on BERT-large, Houlsby et al. (2019) had to update ~25% of parameters just to match full finetuning on GLUE.

**PEFT** achieves performance close to full finetuning while updating only a tiny fraction of parameters (often <1%). It reduces both memory requirements and data requirements, making finetuning accessible on modest GPUs.

PEFT methods fall into two main families:

- **Adapter-based (additive) methods:** Insert small trainable modules into the model weights while keeping the original weights frozen. Houlsby et al. (2019) inserted two adapters per BERT layer and reached within 0.4% of full finetuning using only 3% of the trainable parameters—at the cost of extra inference latency from those added layers. Other examples include BitFit, IA3, and LongLoRA.
- **Soft prompt-based methods:** Prepend trainable continuous vectors (not human-readable tokens) to the input or layer activations. Examples include **prompt tuning** (at the embedded input), **prefix-tuning** (at every transformer layer), and **P-Tuning**.

### LoRA: zero-latency low-rank adaptation

**LoRA (Low-Rank Adaptation)** solves the inference-latency penalty of early adapters [2]. Instead of adding new sequential layers, LoRA approximates the weight update $\Delta W$ for a frozen matrix $W \in \mathbb{R}^{n \times m}$ as the product of two tiny matrices: $A \in \mathbb{R}^{n \times r}$ and $B \in \mathbb{R}^{r \times m}$, where the **rank** $r$ is much smaller than $n$ or $m$.

Think of it like compressing a large grid into two thin strips: a $9 \times 9$ matrix has 81 parameters, whereas a $9 \times 1$ strip multiplied by a $1 \times 9$ strip uses only **18 parameters** ($r = 1$). Because the updated matrix has the exact same shape as $W$, you can merge it right back before serving:

$$W' = W + \frac{\alpha}{r} B A$$

- $W \in \mathbb{R}^{n \times m}$: frozen pre-trained weight matrix.
- $A \in \mathbb{R}^{n \times r}$, $B \in \mathbb{R}^{r \times m}$: trainable low-rank factors; $r \ll \min(n, m)$.
- $\alpha$: scaling hyperparameter controlling adapter strength; the effective scale is $\alpha / r$ [2].
- $W'$: merged weight with identical shape to $W$, so serving latency is unchanged.

Here $\alpha$ is a scaling hyperparameter that controls how strongly the adapter influences the base weights (practitioners commonly test $\alpha : r$ ratios between 1:8 and 8:1). During training, **$W$ stays frozen** and only $A$ and $B$ receive gradients and Adam optimizer states.

Why does such a tiny update work so well? Foundation models have a very **low intrinsic dimension** after pre-training: pre-training compresses task knowledge so that adapting it to a downstream task requires moving in only a small subspace of the full weight space. On GPT-3 175B [9], LoRA matched or beat full finetuning using only ~4.7M trainable parameters (0.0027% of the model) [2].

### Where to apply LoRA and choosing rank $r$

- **Target matrices:** In transformers, LoRA is most commonly applied to attention projections ($W_q, W_k, W_v, W_o$). Under a fixed 18M parameter budget on GPT-3 175B, Hu et al. (2021) found that applying $r = 2$ to **all four** attention matrices outperformed $r = 8$ on a single matrix (and if picking only two, $W_q$ and $W_v$ worked best) [2]. Empirical work also shows strong gains from adding LoRA to feedforward (MLP) layers.
- **Rank $r$:** Values between **4 and 64** work well for most tasks. Increasing $r$ far beyond what the task needs rarely improves quality and can increase overfitting.

### Serving multiple LoRA adapters

LoRA offers two serving modes:

1. **Merged serving (single task):** Pre-merge $W' = W + \frac{\alpha}{r} BA$ before deployment. **Zero extra inference latency.**
2. **Multi-LoRA serving (many tasks/customers):** Keep one shared frozen base matrix $W$ in memory and swap small $(A, B)$ adapters dynamically. Slightly higher latency during inference, but dramatic storage savings.

For a concrete $4096 \times 4096$ matrix ($16.8\text{M}$ params) served to **100 customers** with rank $r = 8$ ($4096 \times 8 \times 2 = 65{,}536$ params per adapter):

- **Option 1 (100 merged copies):** $16.8\text{M} \times 100 = \mathbf{1.68\text{B}}$ parameters.
- **Option 2 (1 shared base + 100 adapters):** $16.8\text{M} + (65{,}536 \times 100) = \mathbf{23.3\text{M}}$ parameters—a **72x storage reduction**.

```mermaid
flowchart LR
    X["Input x"] --> W["Frozen Base Weight W (shared)"]
    X --> A1["Adapter 1 (A, B) - Customer A"]
    X --> A2["Adapter 2 (A, B) - Customer B"]
    W --> SUM["Sum Outputs"]
    A1 -.->|"Active request"| SUM
    A2 -.->|"Swapped on demand"| SUM
    SUM --> Y["Output y"]
```

*Figure 2: Multi-LoRA serving. One shared frozen base matrix $W$ stays resident in GPU memory while small per-customer $(A, B)$ adapters are loaded and combined on demand [1][2].*

### QLoRA: 4-bit base weights + paged optimizers

Because LoRA adapter weights are already tiny (e.g., ~6.55 MB in 16-bit for Llama 2 13B at $r=2$ across all four attention matrices $W_q, W_k, W_v, W_o$, or 3.28M parameters, compared to **26 GB** for the base weights), shrinking the adapters further barely moves the needle. **QLoRA** (Dettmers et al., 2023) attacks the real bottleneck—the base weights—with three innovations [3]:

1. **4-bit NormalFloat (NF4):** Stores frozen base weights in 4-bit bins tuned for normally distributed pre-trained weights, then dequantizes them to BF16 on the fly during forward/backward computation.
2. **Double quantization:** Quantizes the quantization constants themselves to save additional memory.
3. **Paged optimizers:** Automatically pages optimizer states between GPU VRAM and CPU RAM during memory spikes (such as long sequences) to avoid out-of-memory crashes.

Together, these allowed QLoRA to finetune a **65B-parameter model (Guanaco) on a single 48 GB GPU**, at the cost of slower training time due to constant quantization/dequantization [3].

> [!warning] Technical rigor note: QLoRA memory savings are not free latency
> NF4 dequantization runs on every forward and backward pass, so QLoRA cuts VRAM dramatically while increasing wall-clock step time [3]. Report both peak memory and tokens/second when comparing QLoRA to BF16 LoRA; a configuration that fits on one GPU is useful only if the resulting training budget still permits adequate epochs and evaluation.

## 5. Model merging and multi-task finetuning

When you need one model to handle multiple tasks, you have three main strategies:

*Table 5: Three strategies for multi-task adaptation and their primary trade-offs.*

| Strategy | How it works | Main trade-off |
| --- | --- | --- |
| **Simultaneous finetuning** | Mix all tasks into one dataset and train together | Hard to balance task mixes; needs more data and compute |
| **Sequential finetuning** | Train on Task A, then Task B, then Task C | Prone to **catastrophic forgetting** of earlier tasks |
| **Model merging** | Finetune separate specialists in parallel, then combine weights | Avoids forgetting and needs **no GPU** to merge; results can be experimental |

Model merging differs from **ensembling**: ensembling keeps multiple models separate and combines their *outputs* (multiplying inference cost), whereas model merging combines *parameters* into a single model (keeping inference cost flat).

Three core merging families cover most techniques:

- **Summing (same architecture/size):**
  - **Linear combination (Model Soups / Task Arithmetic):** Take a weighted average of models, or subtract the base model to get **task vectors** ($\tau = W_{\text{ft}} - W_{\text{base}}$) that you can add to combine skills or subtract to remove unwanted behaviors.
  - **SLERP (Spherical Linear Interpolation):** Interpolates two weight vectors along the shortest arc on a sphere, preserving vector magnitudes better than naive averaging.
  - **Pruning redundant deltas (e.g., TIES / DARE):** Small weight changes from finetuning often interfere with each other when summed; pruning tiny/conflicting deltas and resolving sign conflicts preserves each task's signal.
- **Layer stacking / upscaling ("Frankenmerging"):** Stacks layers from existing models to create a deeper, larger model without pre-training from scratch (often followed by light finetuning to smooth transitions).
- **Concatenation:** Joins matrices along a dimension rather than averaging them.

Model merging shines when memory is tight on phones, laptops, or edge robots—letting you ship one merged model instead of several separate checkpoints—and in federated learning, where devices train locally on private data and periodically merge updates back into a shared model.

## 6. Finetuning tactics and key hyperparameters

Once you choose to finetune, the execution comes down to three choices: **base model**, **method**, and **framework**.

### Choosing a base model and development path

OpenAI's finetuning guide outlines two practical workflows:

- **Progression path:** (1) Test your training script on the cheapest, fastest model to catch bugs. (2) Test your dataset on a mid-tier model—if loss does not drop, fix the data. (3) Push performance with your strongest model. (4) Train across model sizes to map the cost-quality frontier.
- **Distillation path:** (1) Finetune the strongest model you can afford on a small, high-quality dataset. (2) Use it to generate more training data. (3) Finetune a smaller, cheaper model on that synthetic dataset.

Start with **LoRA** before attempting full finetuning—especially if your dataset has only a few hundred to a few thousand examples or you need to serve multiple task adapters. For tooling, managed **finetuning APIs** are fastest to start with, while open-source frameworks like **PEFT**, **Axolotl**, **Unsloth**, **LLaMA-Factory**, and **LitGPT** give full control (and **DeepSpeed** / **PyTorch Distributed** handle multi-GPU scaling).

### Hyperparameters that matter most

- **Learning rate (LR):** Step size for weight updates (typically `1e-7` to `1e-3`, often 0.1x–1x of the model's final pre-training LR). **Bad:** Ignoring a wildly bouncing loss curve (LR is too high). **Good:** Increasing LR only as high as the loss curve stays smooth, paired with a warmup and decay schedule.
- **Batch size & gradient accumulation:** Very small batches (<8 examples) yield noisy, unstable updates, while larger batches eat GPU VRAM. Use **gradient accumulation** to sum gradients across several small micro-batches before performing one weight update—simulating a large batch inside tight memory.
- **Number of epochs:** One pass over the dataset. Large datasets (millions of examples) often need just **1–2 epochs**; smaller datasets (thousands) may improve over **4–10 epochs**. Stop when validation loss starts rising while training loss keeps falling (overfitting).
- **Prompt loss weight:** In SFT, the user supplies the prompt and the model only generates the response. Setting prompt loss weight to **0%** trains only on response tokens; **100%** weights prompt and response equally. A common default is **~10%**, keeping focus on generating great responses.

> [!question]- Think first: During SFT on 5,000 examples, your training loss drops from 1.8 to 0.2, while your validation loss drops from 1.8 to 1.1 and then climbs back to 1.6. What is happening, and what should you change?
> **Solution:** The model is **overfitting** to the training examples. Reduce the number of epochs (or add more diverse training data / lower the LoRA rank / apply regularization) and roll back to the checkpoint with the lowest validation loss.

## Build and experiment task

Run a local memory-budget and LoRA parameter sizing script (no GPU required) in Python:

1. Write a short script `finetune_budget.py` that accepts `params_b`, `precision_bytes`, `optimizer` (`sgd`, `momentum`, `adam`), `lora_rank`, `num_layers`, `d_model`, and `targets` (e.g., `["q", "v"]` or `["q", "k", "v", "o"]`).
2. Compute and print:
   - Inference memory (`N * M * 1.2`) in GB.
   - Full finetuning memory (weights + gradients + optimizer states, noting activations separately).
   - LoRA trainable parameter count: `2 * d_model * lora_rank * len(targets) * num_layers`, and its gradient + Adam state memory in MB.
3. Verify your script reproduces the book's GPT-3 175B example (`num_layers=96`, `d_model=12288`, `r=2`, `targets=["q","k","v","o"]` → **18,874,368** trainable params) and the 7B/13B/70B simplified full-finetuning table above.

## Key takeaways

- Finetuning modifies model weights to unlock behaviors, enforce strict formats, mitigate biases, or distill large models into smaller, cheaper ones.
- Follow **finetuning for form, RAG for facts**: solve missing or outdated knowledge with retrieval first, and reserve finetuning for persistent behavioral failures.
- Full finetuning with Adam requires memory for weights + activations + **3 extra values per trainable parameter** (1 gradient + 2 optimizer states)—putting a 7B model at **56 GB** in the simplified 16-bit convention (112 GB in real BF16 mixed precision) before activations.
- **BF16** matches FP32's dynamic range (avoiding FP16 `INF` overflows), while **NF4** compresses frozen weights to 4 bits for QLoRA.
- **LoRA** freezes base weights $W$ and trains low-rank matrices $A$ and $B$ ($W' = W + \frac{\alpha}{r}BA$), enabling zero-latency merged serving or 70x+ storage savings in multi-LoRA serving.
- **Model merging** (linear soups, task vectors, SLERP, pruning redundant deltas) combines parallel task specialists into one checkpoint without catastrophic forgetting or GPU compute.
- Watch your loss curves: bouncing loss signals an LR that is too high; diverging training vs. validation loss signals overfitting (too many epochs).

## Chapter exam

Pass bar: answer at least **6 of 8** correctly without peeking, then log your score and missed questions in [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00_Study_Plan]].

### Question 1

Your customer-support bot answers product-policy questions accurately in tone and format, but frequently gives outdated refund windows after a policy change last week. Should you finetune the model or add RAG?

> [!success]- Show solution
> **Answer:** Add **RAG** (start with simple BM25/keyword retrieval) pointing to the live policy docs.
>
> **Why:** Outdated facts are an **information-based failure**. Finetuning is for form and behavior, not constantly changing facts; baking policies into weights requires costly retraining after every update and risks degrading unrelated skills.

### Question 2

Estimate the **inference memory** (using the $1.2\times$ rule) and the **full finetuning memory with Adam** (excluding activations) for a **13B-parameter** model stored in BF16 (2 bytes per parameter).

> [!success]- Show solution
> **Answer:** Inference: **31.2 GB**. Full finetuning with Adam (no activations): **104 GB** under the book's simplified 16-bit convention (or **208 GB** with FP32 master weights and FP32 Adam states).
>
> **Why:** Weights alone are $13\text{B} \times 2\text{ B} = 26\text{ GB}$. Inference adds ~20% overhead ($26 \times 1.2 = 31.2\text{ GB}$). Under the simplified 16-bit Adam assumption, full finetuning adds 3 extra 2-byte values per trainable parameter ($13\text{B} \times 3 \times 2\text{ B} = 78\text{ GB}$), totaling $26 + 78 = 104\text{ GB}$.

### Question 3

Why is **BF16** generally preferred over **FP16** during LLM finetuning, even though both use exactly 16 bits (2 bytes)?

> [!success]- Show solution
> **Answer:** BF16 allocates more bits to **range** (exponent), matching FP32's dynamic range and preventing large gradients or activations from overflowing to `INF`.
>
> **Why:** FP16 has higher decimal precision but a narrow range; values like `123456.789` overflow to `INF` in FP16, causing unstable training or NaN losses, whereas BF16 represents them safely.

### Question 4

What happens to inference latency when you serve a **single** finetuned LoRA model compared to Houlsby-style serial adapters?

> [!success]- Show solution
> **Answer:** A single LoRA adapter adds **zero extra inference latency**.
>
> **Why:** Because $\Delta W = \frac{\alpha}{r}BA$ has the exact same matrix dimensions as $W$, you can merge it directly into $W' = W + \Delta W$ before deployment. Serial adapters add new layers to the forward pass, slowing inference [2].

### Question 5

You are serving **100 different enterprise customers**, each with a custom rank-$8$ LoRA adapter on a shared frozen base matrix $W$ ($4096 \times 4096$). Why might you keep $(A, B)$ separate from $W$ at serving time?

> [!success]- Show solution
> **Answer:** To save massive storage and memory (23.3M parameters vs. 1.68B parameters for that layer) and switch between customer adapters rapidly.
>
> **Why:** Keeping one shared base matrix $W$ (16.8M) plus 100 tiny adapters ($100 \times 65{,}536 = 6.55\text{M}$) avoids duplicating $W$ 100 times, making multi-tenant serving feasible on limited GPU VRAM.

### Question 6

What are the three main memory-saving components of **QLoRA** that allowed finetuning a 65B model on a single 48 GB GPU?

> [!success]- Show solution
> **Answer:** **4-bit NormalFloat (NF4)** quantization, **double quantization**, and **paged optimizers**.
>
> **Why:** Since LoRA adapter weights are already tiny, QLoRA compresses the huge frozen base weights into 4-bit bins tuned for normal distributions, quantizes the quantization constants themselves, and pages optimizer spikes between GPU and CPU memory [3].

### Question 7

You finetune Model A on coding and Model B on medical QA sequentially on the same weights, and the resulting model forgets how to code. What is this called, and how does **model merging** solve it?

> [!success]- Show solution
> **Answer:** **Catastrophic forgetting**. Model merging finetunes specialists **in parallel** from the same base model and combines their weights afterward (e.g., via linear averaging, task vectors, or SLERP).
>
> **Why:** Because each specialist trains independently without overwriting the other's updates, merging preserves capabilities from both tasks without requiring sequential training or extra inference calls.

### Question 8

Your GPU can only fit a micro-batch size of 2 during finetuning, causing unstable loss spikes. Which technique simulates a larger effective batch size (say, 16) without increasing peak VRAM?

> [!success]- Show solution
> **Answer:** **Gradient accumulation** (with 8 accumulation steps).
>
> **Why:** Instead of updating weights after every batch of 2, the optimizer accumulates gradients across 8 consecutive micro-batches and performs one stable update equivalent to a batch size of 16.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Chapter 7: finetuning stages, when to finetune, memory accounting, quantization, PEFT/LoRA/QLoRA, model merging, and finetuning hyperparameters.

[2] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — Introduces low-rank adapter matrices that are merged into frozen weights for zero added inference latency.

[3] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — Combines 4-bit NF4 base weights, double quantization, and paged optimizers to finetune a 65B model on one 48 GB GPU.

[4] Long Ouyang, Jeff Wu, Xu Jiang et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — InstructGPT: supervised instruction finetuning plus preference-based RLHF for aligning language models.

[5] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase et al. (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — Shards optimizer states, gradients, and parameters across devices to reduce training memory.

[6] Mohammad Shoeybi, Mostofa Patwary, Raul Puri et al. (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — Introduces efficient intra-layer tensor model parallelism for large transformer training.

[7] Diederik P. Kingma, Jimmy Ba (2014). *Adam: A Method for Stochastic Optimization.* arXiv:1412.6980. https://arxiv.org/abs/1412.6980 — Defines the Adam optimizer and its first- and second-moment state buffers.

[8] Ilya Loshchilov, Frank Hutter (2017). *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — Shows why weight decay should be decoupled from adaptive gradient updates (AdamW).

[9] Tom B. Brown, Benjamin Mann, Nick Ryder et al. (2020). *Language Models are Few-Shot Learners.* arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — GPT-3: establishes the 175B-parameter model referenced in the LoRA experiments.

**Next chapter:** Once you know *how* to finetune efficiently, the real bottleneck shifts to **what** you train on. Continue to [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis|02 — Dataset engineering and synthesis]].
