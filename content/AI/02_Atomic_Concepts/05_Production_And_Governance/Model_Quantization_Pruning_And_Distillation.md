---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Xiao et al. (2022) — SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models"
  - "Frantar et al. (2022) — GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers"
  - "Lin et al. (2023) — AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration"
  - "Dettmers et al. (2023) — QLoRA: Efficient Finetuning of Quantized LLMs"
  - "Frankle and Carbin (2018) — The Lottery Ticket Hypothesis"
  - "Hinton, Vinyals, and Dean (2015) — Distilling the Knowledge in a Neural Network"
  - "DeepSeek-AI (2025) — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
  - "Chris Fregly (2025) — AI Systems Performance Engineering"
related:
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU Architecture, CUDA, Roofline, and Distributed Training]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning Models, RLVR, GRPO, and Test-Time Compute]]"
tags:
  - ai
  - quantization
  - pruning
  - distillation
  - model-compression
  - inference
created: 2026-12-24
updated: 2026-12-24
---

# Model Quantization, Pruning, and Distillation

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: 05 — Production and governance

> [!abstract] Abstract
> Model compression reduces the memory, bandwidth, and compute cost of deployment through three complementary levers: lower-precision numeric representation (quantization), removal of parameters or structures (pruning), and transfer of knowledge from a larger teacher to a smaller student (distillation). Affine quantization maps floating-point weights and activations onto integers with scale and zero-point, but LLM activations contain extreme outlier channels that break naive per-tensor schemes; SmoothQuant migrates this difficulty from activations to weights with a per-channel scaling [1], GPTQ quantizes weights layer by layer with second-order Hessian error compensation [2], AWQ protects salient activation channels by scaling weights before 4-bit quantization [3], and QLoRA combines 4-bit NormalFloat storage with low-rank adapters [4]. Structured 2:4 sparsity and lottery-ticket pruning remove weights [5], while knowledge distillation transfers soft-label distributions [6] and verification-filtered reasoning traces transfer chain-of-thought ability from large reasoning models to smaller students [7].

**In one sentence:** Quantization trades numeric precision for memory and throughput, pruning trades parameters or structure for sparsity, and distillation trades teacher compute for student capability, and all three must be evaluated on task accuracy and real hardware speed rather than compression ratio alone.

**If you remember only one thing:** Quantization error is driven by outliers and granularity, not by average precision; a per-channel or group-wise scheme with activation-aware scaling usually beats a fancier rounding algorithm on a naive per-tensor scheme.

## 1. Intuition and formal definitions

Model compression attacks the cost of inference from three directions. **Quantization** stores the same weights or activations in fewer bits, reducing memory capacity and bandwidth; **pruning** sets weights or whole structures to zero to reduce parameter count and, when structured, FLOPs; **distillation** trains a smaller "student" model to mimic a larger "teacher", transferring accuracy and sometimes reasoning behavior that the student could otherwise not learn from hard labels alone.

```mermaid
flowchart LR
  FP["FP16 / BF16 weights and activations"] --> Q["Quantization: affine, per-group, or FP8"]
  Q --> QAT["Calibration or second-order error correction"]
  FP --> P["Pruning: magnitude, structured, or 2:4"]
  P --> PT["Sparse weights and sparse kernels"]
  FP --> T["Teacher model: logits or reasoning traces"]
  T --> D["Distillation: soft targets or SFT on verified traces"]
  D --> S["Smaller student model"]
  QAT --> DEP["Deploy: lower memory, higher throughput"]
  PT --> DEP
  S --> DEP
```
*Figure 1: Three compression levers and their deployment path.*

### 1.1 Affine and symmetric quantization

Uniform quantization maps a real value $x$ to an integer $q \in \{q_{\min}, \dots, q_{\max}\}$ and reconstructs it as $\hat{x}$:

$$
q = \operatorname{clip}\left( \operatorname{round}\left( \frac{x}{s} \right) + z,\ q_{\min},\ q_{\max} \right), \qquad \hat{x} = s\,(q - z),
$$

where $s > 0$ is the scale and $z$ is the zero-point integer. For an unsigned $b$-bit range with $q_{\min} = 0$ and $q_{\max} = 2^b - 1$, the min-max calibration chooses $s = (\max x - \min x)/(2^b - 1)$ and $z = \operatorname{round}(q_{\min} - \min x / s)$ so that the minimum maps to zero. **Symmetric** quantization fixes $z = 0$ and uses a signed range, with scale $s = \max |x| / (2^{b-1} - 1)$; it is simpler and faster because the zero-point term disappears, and the real zero is represented exactly, which matters for padding and for weights with roughly symmetric distributions.

| Symbol | Meaning |
| --- | --- |
| $x$ | Floating-point value being quantized |
| $s$ | Quantization scale (step size) |
| $z$ | Zero-point integer offset |
| $b$ | Bit width; $2^b$ representable levels |
| $q, \hat{x}$ | Stored integer code and dequantized approximation |
| $q_{\min}, q_{\max}$ | Lowest and highest representable integer codes |

Quantization error for a value inside range is bounded by half a step, $|x - \hat{x}| \le s/2$, while values outside the calibrated range suffer clipping error. With 8 bits the step size is roughly $(\max-\min)/255$; with 4 bits it is roughly $(\max-\min)/15$, so outliers have a dramatic effect on the remaining values.

### 1.2 Granularity: per-tensor, per-channel, and group-wise

A single scale can be shared by an entire tensor (**per-tensor**), by each output channel (**per-channel**), or by each small contiguous group of input channels (**per-group**). Per-tensor quantization is cheapest and maps directly to simple kernels but is severely distorted by outliers; per-channel is standard for weights because each output neuron has its own dynamic range; group-wise quantization with group size 64 or 128 confines one scale to a small vector and is the default for weight-only 4-bit methods such as GPTQ and AWQ. Activations are often quantized per-token for keys and queries and per-channel for the static activation tensor of a layer, and the granularity choice changes both accuracy and the dequantization cost inside the matrix-multiply kernel.

### 1.3 Activation outliers and SmoothQuant

LLM activations contain a small number of channels whose magnitudes are tens to hundreds of times larger than the rest, especially in LayerNorm outputs and down-projection inputs. Under per-tensor INT8 activation quantization, those channels force a huge scale and crush all other channels toward the same integer code, destroying accuracy. **SmoothQuant** observes that a linear layer $Y = XW$ can be rewritten with a per-input-channel positive diagonal scaling $\operatorname{diag}(s)$ exactly [1]:

$$
Y = (X \operatorname{diag}(s)^{-1}) \, (\operatorname{diag}(s) W),
$$

with the scaling chosen to equalize difficulty between activations and weights:

$$
s_j = \frac{\max |X_{:, j}|^{\alpha}}{\max |W_{j, :}|^{1 - \alpha}}, \qquad \alpha \approx 0.5.
$$

| Symbol | Meaning |
| --- | --- |
| $X \in \mathbb{R}^{T \times C_{\text{in}}}$ | Activation matrix over $T$ tokens and $C_{\text{in}}$ input channels |
| $W \in \mathbb{R}^{C_{\text{in}} \times C_{\text{out}}}$ | Layer weight matrix |
| $s_j$ | Per-channel smoothing scale for input channel $j$ |
| $\alpha$ | Migration strength; 0 puts all difficulty on activations, 1 on weights |
| $\operatorname{diag}(s)$ | Diagonal matrix of channel scales |

The smoothing divides outlier activations by $s_j$ and multiplies the corresponding weight rows by $s_j$; the mathematical function is unchanged, but both quantized tensors become easier to represent, enabling W8A8 (8-bit weights and activations) with minimal accuracy loss [1]. Because the scaling is fused into the preceding operation and the weight, it adds no runtime overhead.

> [!question]- Think first: Why does per-tensor INT8 quantization of activations fail badly on LLMs even though 8 bits gives 255 levels?
> **Solution:** A few outlier channels with very large magnitude dominate the shared scale. With $s = \max|x|/127$, a normal channel with magnitude 0.1 when the outlier is 100 maps to a varied set of codes near zero: $0.1 / (100/127) \approx 0.127$, so rounding collapses most normal values to the same integer and loses their variation. Per-channel scaling or SmoothQuant gives each channel an appropriate dynamic range.

### 1.4 GPTQ: second-order post-training weight quantization

GPTQ quantizes a trained model layer by layer without retraining by minimizing the layer-wise reconstruction error [2]:

$$
\arg\min_{\hat{W}} \lVert W X - \hat{W} X \rVert_2^2.
$$

Treating each row of $W$ independently, the objective is quadratic with Hessian $H = 2 X X^{\top}$ (with small damping $\lambda I$ for numerical stability). GPTQ processes the columns of a weight block in order, quantizes one column to its nearest grid point, and propagates the resulting error to the not-yet-quantized columns using the inverse Hessian:

$$
q_i = \operatorname{quant}(w_i), \qquad e_i = \frac{w_i - q_i}{[H^{-1}]_{ii}}, \qquad w_{j} \leftarrow w_{j} - e_i\, [H^{-1}]_{ij} \quad \text{for } j > i,
$$

where $w_i$ denotes the current column being quantized and $H^{-1}$ has been precomputed once per layer by Cholesky decomposition. The update compensates for the error introduced in column $i$ by slightly adjusting later columns so the layer output $WX$ is preserved as closely as possible [2]. Practical refinements include grouping columns into blocks of 128 weights sharing a scale, ordering columns by decreasing Hessian diagonal ("act-order") to quantize the most sensitive weights first, and blocked lazy updates to keep the algorithm fast on billion-parameter models. GPTQ turns 16-bit weights into 4-bit or 3-bit weights with modest perplexity degradation and requires only a small calibration set of a few hundred examples.

### 1.5 AWQ: activation-aware weight quantization

**AWQ** starts from the observation that not all weight channels matter equally: channels corresponding to large activation magnitudes are salient, and protecting a tiny fraction of them (roughly 1 percent) drastically reduces quantization error [3]. Instead of keeping some weights in higher precision (which complicates kernels), AWQ scales weights per input channel before quantization and compensates by dividing the preceding activation:

$$
W' = W \operatorname{diag}(s), \qquad X' = X \operatorname{diag}(s)^{-1}, \qquad s_j = \left( \overline{|X_j|} \right)^{\alpha},
$$

where $\overline{|X_j|}$ is the average absolute activation magnitude of input channel $j$ over a calibration set and $\alpha \in [0,1]$ is found by a small grid search that minimizes output error. AWQ quantizes weights only (W4A16, 4-bit weights with 16-bit activations), uses group size 128, and does not require backpropagation or reconstruction-based optimization, making it fast, robust to calibration domain shift, and friendly to efficient dequantization kernels [3].

### 1.6 FP8 and NF4 QLoRA

**FP8** formats keep a floating-point exponent and use 4 or 5 exponent bits with 3 or 2 mantissa bits: E4M3 (4 exponent, 3 mantissa) offers more precision and a moderate dynamic range (max about 448) and suits weights and forward activations, while E5M2 (5 exponent, 2 mantissa) offers wider range and suits gradients. Because the exponent absorbs outliers, FP8 needs far less calibration than INT8, though per-tensor scaling or block scaling (for example 128x128 blocks) is still needed to fit the dynamic range; hardware support and kernel maturity vary by accelerator generation [8].

**QLoRA** stores the frozen pretrained base model in **4-bit NormalFloat (NF4)**, a data type whose quantization levels are placed at quantiles of a standard normal distribution so that bins contain equal probability mass under the assumption that pretrained weights are approximately Gaussian [4]. Quantization levels are approximately symmetric around zero and include an exact zero. Two additional tricks make it practical: **double quantization** quantizes the per-block quantization constants themselves (for example from 32-bit to 8-bit with a block size of 256), saving about 0.37 bits per parameter, and **paged optimizers** page optimizer state to host memory during memory spikes. Low-rank adapters (LoRA) are trained on top of the quantized weights in higher precision, so the base model stays frozen and only adapter parameters receive gradients. QLoRA enables finetuning a 65B-parameter model on a single 48 GB GPU while matching 16-bit finetuning quality in the reported evaluations [4].

### 1.7 Pruning and structured 2:4 sparsity

**Magnitude pruning** removes weights with the smallest absolute value. Unstructured pruning yields sparse tensors that save memory only if the kernel and storage format exploit sparsity; structured pruning removes entire neurons, attention heads, channels, or layers to reduce FLOPs on dense hardware. **2:4 semi-structured sparsity** constrains every contiguous group of 4 weights to contain at most 2 nonzeros, exactly 50 percent sparsity, which sparse tensor cores on modern GPUs can accelerate by skipping the zero weights in hardware. Best practice is to prune with a calibration or short finetune phase rather than one-shot magnitude pruning at high sparsity, because pruning disrupts residual stream computations; the **Lottery Ticket Hypothesis** showed that dense networks contain sparse subnetworks capable of matching the original accuracy when trained from their original initialization, motivating iterative prune-and-rewind procedures [5].

### 1.8 Knowledge distillation and reasoning-trace distillation

**Knowledge distillation** trains a student network $f_S$ to match a teacher $f_T$'s softened output distribution [6]. With logits $z_i$ and temperature $T$, the softened distribution is $p_i^T = \exp(z_i / T) / \sum_j \exp(z_j / T)$, and the loss combines hard-label cross-entropy with a KL divergence to the teacher:

$$
\mathcal{L} = (1 - \alpha)\, \operatorname{CE}(y, p_S^{T=1}) + \alpha\, T^2\, \operatorname{KL}\left( p_T^{T} \,\|\, p_S^{T} \right).
$$

| Symbol | Meaning |
| --- | --- |
| $z_i$ | Logit for class $i$ |
| $T$ | Softening temperature ($T = 1$ is standard softmax) |
| $p^T$ | Temperature-softened probability distribution |
| $\alpha$ | Weight between hard-label loss and distillation loss |
| $T^2$ | Gradient normalization factor preserving the relative scale of soft-target gradients |

Soft targets carry information about inter-class similarities ("dark knowledge") that hard labels lack: a teacher assigning small probabilities to confusable classes tells the student how the input space is structured [6]. The $T^2$ factor is needed because gradients through the softmax scale as $1/T^2$.

For large language models, **reasoning-trace distillation** extends distillation from logits to chains of thought. DeepSeek-R1 trains a large reasoning model with reinforcement learning and then distills its reasoning ability into smaller dense models by supervised finetuning on roughly 800,000 curated reasoning samples, filtered for correctness with rule-based verification and rejection sampling [7]. The students learn long chain-of-thought patterns without running RL themselves, achieving strong reasoning benchmark gains at a fraction of the teacher's serving cost. The approach works because the teacher supplies high-quality reasoning traces that the student could not easily discover on its own, but it requires a verification filter: noisy or incorrect traces teach wrong reasoning habits, and distillation can transfer stylistic quirks or overlong chains that hurt latency.

> [!question]- Think first: Why does the distillation loss multiply the KL term by $T^2$, and what happens if you forget it?
> **Solution:** The gradient of the KL divergence with respect to student logits scales approximately as $1/T^2$ when the logits change by $O(1)$, because the softmax temperature divides logit differences. Multiplying by $T^2$ restores the gradient magnitude to the same scale as the $T=1$ hard-label cross-entropy so that the mixing coefficient $\alpha$ keeps its intended meaning; without it, high-temperature distillation contributes a vanishing gradient and barely trains the student.

## 2. Internal mechanics (deep dive)

```mermaid
flowchart TB
  GOAL{"Primary deployment bottleneck?"} -->|"Weight memory or bandwidth"| W4["Weight-only 4-bit: GPTQ or AWQ with FP16 activations"]
  GOAL -->|"Activation or compute throughput"| W8["W8A8: SmoothQuant or FP8 with block scaling"]
  GOAL -->|"Finetuning memory"| QL["QLoRA: NF4 base plus LoRA adapters"]
  GOAL -->|"Latency on sparse accelerators"| PR["2:4 semi-structured pruning plus recovery finetune"]
  GOAL -->|"Capability transfer to small model"| DIST["Distillation: soft logits or verified reasoning traces"]
  W4 --> EVAL["Measure accuracy, memory, and kernel latency"]
  W8 --> EVAL
  QL --> EVAL
  PR --> EVAL
  DIST --> EVAL
```
*Figure 2: Choosing a compression strategy by deployment bottleneck.*

### 2.1 Quantization error and granularity experiment

```python
import numpy as np

def affine_quant(x, bits=8, symmetric=False, group=None):
    """Quantize along the last axis with per-tensor, per-channel, or per-group scales."""
    x = np.asarray(x, dtype=np.float64)
    flat = x.reshape(-1, x.shape[-1])
    qmax = (1 << (bits - 1)) - 1 if symmetric else (1 << bits) - 1
    qmin = -qmax - 1 if symmetric else 0
    out = np.empty_like(flat)
    if group is None:
        groups = [flat]
        axis = None
    else:
        n = flat.shape[-1]
        groups = [flat[:, i:i + group] for i in range(0, n, group)]
        axis = -1
    if group is None:
        if symmetric:
            s = np.max(np.abs(flat)) / qmax
            z = 0.0
        else:
            s = (flat.max() - flat.min()) / qmax
            z = np.round(qmin - flat.min() / s)
        q = np.clip(np.round(flat / s) + z, qmin, qmax)
        return (s * (q - z)).reshape(x.shape)
    for start in range(0, flat.shape[-1], group):
        block = flat[:, start:start + group]
        if symmetric:
            s = np.max(np.abs(block), axis=1, keepdims=True) / qmax
            z = 0.0
        else:
            s = (block.max(axis=1, keepdims=True) - block.min(axis=1, keepdims=True)) / qmax
            z = np.round(qmin - block.min(axis=1, keepdims=True) / s)
        q = np.clip(np.round(block / s) + z, qmin, qmax)
        out[:, start:start + group] = s * (q - z)
    return out.reshape(x.shape)

rng = np.random.default_rng(0)
# simulate outlier channels like LLM activations
acts = rng.normal(size=(128, 128))
acts[:, 3] *= 50.0
for bits in (8, 4):
    err_tensor = np.abs(acts - affine_quant(acts, bits=bits, symmetric=False))
    err_group = np.abs(acts - affine_quant(acts, bits=bits, symmetric=False, group=32))
    print(f"INT{bits} per-tensor MAE={err_tensor.mean():.3f}, per-group MAE={err_group.mean():.3f}")
```

The per-tensor result is dominated by the outlier channel: its scale is roughly 50 times larger than the typical channel scale, so normal channels lose precision. Group-wise scales isolate the outlier into its own small group and restore precision for the rest, which is the same motivation behind SmoothQuant's per-channel scaling and group-wise weight quantization.

### 2.2 GPTQ error compensation on a toy layer

```python
import numpy as np

def gptq_quantize(W, X, bits=4, damp=0.01, group=8):
    """One-layer GPTQ toy: quantize columns with Hessian inverse compensation."""
    W = W.copy()
    n_in, n_out = W.shape
    H = 2.0 * (X.T @ X) / len(X) + damp * np.eye(n_in)
    H_inv = np.linalg.inv(H)
    qmax = (1 << (bits - 1)) - 1
    # symmetric per-group scales (group applied along input dim per column)
    Wq = W.copy()
    for i in range(n_in):
        # local group scale from remaining columns
        start = (i // group) * group
        end = min(start + group, n_in)
        s = max(np.max(np.abs(Wq[start:end, :])) / qmax, 1e-8)
        q = np.clip(np.round(Wq[i, :] / s), -qmax - 1, qmax) * s
        err = (Wq[i, :] - q) / H_inv[i, i]
        Wq[i, :] = q
        if i + 1 < n_in:
            Wq[i + 1:, :] -= np.outer(H_inv[i, i + 1:], err)
    return Wq

rng = np.random.default_rng(1)
W = rng.normal(size=(32, 16))
X = rng.normal(size=(256, 32))
Wq = gptq_quantize(W, X, bits=4, group=16)
base = np.abs(X @ W).mean()
err_before = np.abs(X @ (W - Wq)).mean()
print(f"weight MAE={np.abs(W - Wq).mean():.4f}, output MAE={err_before:.4f}, "
      f"output magnitude={base:.4f}")
```

Without compensation, quantizing columns independently accumulates output error; the Hessian-inverse update adjusts remaining columns in proportion to their correlation with the current column's residual so the layer's activation output stays close to the original. The substrate uses $H^{-1}$ to measure how much changing one weight affects the output given the calibration inputs $X$.

### 2.3 Compression methods compared

*Table 1: Quantization methods and their design choices.*

| Method | Bits (W / A) | Granularity | Calibration | Core mechanism | Typical deployment |
| --- | --- | --- | --- | --- | --- |
| Min-max affine PTQ | 8 / 8 or 4 / 4 | Per-tensor or per-channel | Small set | Scale and zero-point fit to ranges | Simple INT8 baselines |
| SmoothQuant [1] | 8 / 8 | Per-channel scale, per-tensor or per-token quant | Small set | Migrate activation outliers to weights | W8A8 high-throughput serving |
| GPTQ [2] | 4 / 16 or 3 / 16 | Group-wise (128) + act-order | Few hundred examples | Hessian-based second-order error compensation | W4A16 GPU serving and local inference |
| AWQ [3] | 4 / 16 | Group-wise (128), per-channel scaling | Small set | Activation-aware scaling of salient channels | W4A16 with efficient kernels |
| QLoRA NF4 [4] | 4 / 16 (base frozen) | Block-wise NF4 + double quantization | None (weight-only) | Quantile levels plus LoRA adapters | Finetuning large models on small GPUs |
| FP8 formats | 8 / 8 | Per-tensor or block scaling | Scaling calibration | Floating exponent absorbs outliers | Supported accelerators for training and inference |

*Table 2: Pruning and distillation methods compared.*

| Method | What changes | Compression effect | Training cost | Main risk |
| --- | --- | --- | --- | --- |
| Magnitude unstructured pruning | Individual weights zeroed | Sparse memory only with sparse kernels | Low | Accuracy collapses at high sparsity without recovery |
| Structured pruning | Heads, neurons, channels, layers removed | Real FLOP and memory savings | Moderate recovery finetune | Coarse removals hurt capacity sharply |
| 2:4 semi-structured sparsity | Two of every four weights zeroed | 50 percent sparsity with tensor-core speedup | Short finetune | Accuracy loss on sensitive layers |
| Lottery ticket / iterative pruning | Sparse subnetwork with rewound init | High sparsity with retraining | High iterative cost | Mostly small-scale evidence, scaling unclear |
| Logit distillation [6] | Student trained on teacher soft targets | Smaller student architecture | Teacher inference plus student training | Capacity gap and temperature tuning |
| Reasoning-trace distillation [7] | Student SFT on verified teacher traces | Smaller model with reasoning behavior | Teacher generation plus filtering | Incorrect traces, style mimicry, long outputs |

> [!question]- Think first: Why does GPTQ need a calibration dataset while AWQ also uses one, and why does NF4 weight-only quantization not need calibration data?
> **Solution:** GPTQ relies on layer input activations $X$ to build the Hessian $H = 2XX^\top$ that measures output sensitivity, and AWQ uses activation magnitudes to find salient channels, so both need calibration inputs representative of inference. NF4 is a fixed data-free mapping based on the prior that weights are approximately Gaussian; it does not optimize for a specific layer's activation distribution, which is why it requires no calibration set, and it is paired with LoRA finetuning to recover quality.

## 3. Cross-domain links

Quantization kernels and hardware numeric formats are grounded in [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU Architecture, CUDA, Roofline, and Distributed Training]]; whether a 4-bit weight kernel is actually faster depends on memory-bandwidth roofline and dequantization overhead. Serving memory accounting, batching, and KV-cache budgeting are in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]. Finetuning methods that combine with quantization (LoRA, checkpoints, optimizer memory) are in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning Datasets and GPU Memory]], and the backpropagation details behind quantization-aware training are in [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]. Reasoning-trace distillation connects directly to [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning Models, RLVR, GRPO, and Test-Time Compute]].

## 4. Traps and troubleshooting

| Symptom | Likely cause | Diagnostic | Fix |
| --- | --- | --- | --- |
| INT8 W8A8 accuracy collapses | Activation outlier channels under per-tensor scale | Inspect per-channel activation max/min | SmoothQuant per-channel scaling, per-token activation quant |
| 4-bit weight model generates garbage | Group size too large or sensitive layers quantized | Evaluate perplexity layer-wise and per group size | Smaller group size (64 or 128), keep first/last layers in higher precision |
| Compression gives no latency speedup | Kernel dequantizes to FP16 and is bandwidth-bound | Profile kernel time and memory traffic | Use fused dequant+GEMM kernels and check batch size regime |
| Distilled student loses reasoning accuracy | Teacher traces contain errors or are too noisy | Sample and verify a portion of traces | Rule-based verification, rejection sampling, filter by difficulty |
| Pruned model accuracy drops sharply | One-shot pruning at high sparsity | Sweep sparsity versus accuracy | Iterative pruning with recovery finetune, protect sensitive layers |
| QLoRA OOMs despite 4-bit base | Long sequence activations or paged optimizer spikes | Log peak allocated vs reserved memory | Gradient checkpointing, smaller micro-batch, paged optimizer |

## 5. Expert judgment

Quantize **weights only to 4 bits (W4A16)** with GPTQ or AWQ when memory capacity is the bottleneck and batch sizes are small (single-user or moderate-throughput serving), because 16-bit activations preserve accuracy and the gains come from reduced weight traffic. Use **W8A8 with SmoothQuant or FP8** when throughput and compute utilization matter at large batch sizes, since activations become the dominant memory traffic and integer/FP8 tensor cores can accelerate the GEMM. Use **QLoRA** when finetuning a large model on limited GPU memory and adapter quality is acceptable; do not expect a 4-bit base to be lossless for full-parameter training. Use **2:4 sparsity** only when hardware supports sparse tensor cores and accuracy after recovery is acceptable; unstructured pruning rarely speeds up dense inference. Use **logit distillation** for compact task models and **verified reasoning-trace distillation** when transferring chain-of-thought ability from a strong reasoning teacher. Always benchmark end-to-end latency, memory, and task accuracy on the target hardware and workload rather than trusting nominal bit-width savings.

## 6. Active recall

### Question 1 — Quantization ranges

A weight tensor ranges from -3.0 to 1.0 with 4-bit symmetric quantization. What is the scale, and why might symmetric quantization waste range here?

> [!success]- Show solution
> **Answer:** For signed 4-bit symmetric quantization $q_{\max} = 2^{3} - 1 = 7$, so $s = \max|x| / 7 = 3.0 / 7 \approx 0.429$. The signed grid spans roughly -3.0 to 3.0, but the positive data only reaches 1.0, so positive values use less than a third of the available levels; asymmetric quantization would shift the zero-point and use all 16 levels across the actual [-3, 1] range.

### Question 2 — SmoothQuant scaling

Derive the SmoothQuant identity for $Y = XW$ and explain why the scale $s_j$ depends on both activation and weight magnitudes.

> [!success]- Show solution
> **Answer:** Insert $\operatorname{diag}(s)^{-1}\operatorname{diag}(s)$ between $X$ and $W$: $Y = (X \operatorname{diag}(s)^{-1})(\operatorname{diag}(s) W)$. Scaling column $j$ of $X$ down by $s_j$ reduces that channel's outlier magnitude in the activation, while multiplying row $j$ of $W$ by $s_j$ keeps the product unchanged. Choosing $s_j = \max|X_j|^\alpha / \max|W_j|^{1-\alpha}$ balances the dynamic ranges of the two quantized matrices so neither dominates quantization error; $\alpha$ interpolates how much difficulty is moved to weights.

### Question 3 — GPTQ Hessian

Explain why GPTQ's Hessian $H = 2XX^\top + \lambda I$ accounts for input correlations and what role the damping term $\lambda I$ plays.

> [!success]- Show solution
> **Answer:** The layer output error $\lVert (W - \hat{W}) X \rVert^2$ depends on how input features co-vary, so the Hessian $2XX^\top$ weights weight error by input correlation rather than treating all weights equally; an error in a weight whose input direction is redundant is less harmful than one in a high-variance direction. Damping $\lambda I$ makes $H$ positive definite and numerically invertible when some input directions have near-zero variance or when the calibration set has fewer samples than input dimensions, avoiding unstable error-compensation updates.

### Question 4 — AWQ salience

AWQ protects about 1 percent of weight channels by scaling rather than keeping them in FP16. What is the trade-off of scaling versus mixed precision?

> [!success]- Show solution
> **Answer:** Scaling weights per input channel keeps the entire weight tensor uniformly 4-bit, so the inference kernel remains simple and fast with no per-channel exception handling. Mixed-precision protection (keeping salient channels in FP16) preserves accuracy more directly but creates irregular memory layouts and slower kernels. AWQ accepts slightly less accuracy than mixed precision for a much more hardware-friendly implementation.

### Question 5 — Distillation temperature

A student is distilled with $T = 5$ and $\alpha = 0.7$ but the KL term was coded without $T^2$. What effect does this have on optimization, and how do you verify it?

> [!success]- Show solution
> **Answer:** Without the $T^2$ factor the KL gradient is attenuated by roughly $1/T^2 = 1/25$, so the soft-target term contributes about 25 times less than intended relative to the hard-label cross-entropy. The student mainly fits hard labels and loses the benefit of dark knowledge. Verify by monitoring the two loss components and their gradient norms, and confirm that adding $T^2$ changes the relative contribution to the intended $\alpha : (1-\alpha)$ balance.

## References

[1] Guangxuan Xiao, Ji Lin, Mickael Seznec et al. (2022). *SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models.* arXiv:2211.10438. https://arxiv.org/abs/2211.10438 — Exact per-channel smoothing transformation that migrates activation outlier difficulty to weights for W8A8 quantization.

[2] Elias Frantar, Saleh Ashkboos, Torsten Hoefler et al. (2022). *GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers.* arXiv:2210.17323. https://arxiv.org/abs/2210.17323 — Layer-wise Hessian-based second-order post-training weight quantization with column error compensation.

[3] Ji Lin, Jiaming Tang, Haotian Tang et al. (2023). *AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration.* arXiv:2306.00978. https://arxiv.org/abs/2306.00978 — Activation-aware per-channel scaling to protect salient weight channels for W4A16 quantization.

[4] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — 4-bit NormalFloat, double quantization, paged optimizers, and LoRA finetuning of quantized base models.

[5] Jonathan Frankle and Michael Carbin (2018). *The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks.* arXiv:1803.03635. https://arxiv.org/abs/1803.03635 — Iterative magnitude pruning with weight rewinding to identify sparse trainable subnetworks.

[6] Geoffrey Hinton, Oriol Vinyals, and Jeff Dean (2015). *Distilling the Knowledge in a Neural Network.* arXiv:1503.02531. https://arxiv.org/abs/1503.02531 — Soft-target knowledge distillation with temperature-scaled KL loss.

[7] DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — RL-trained reasoning teacher and distillation of verified reasoning traces into smaller dense models.

[8] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media — Hardware numeric formats, kernel performance, roofline analysis, and production-efficient model serving.
