---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6 — Appendix E concepts"
  - "Edward J. Hu et al. (2021), LoRA: Low-Rank Adaptation of Large Language Models, arXiv:2106.09685"
  - "Tim Dettmers et al. (2023), QLoRA: Efficient Finetuning of Quantized LLMs, arXiv:2305.14314"
  - "Shih-Yang Liu et al. (2024), DoRA: Weight-Decomposed Low-Rank Adaptation, arXiv:2402.09353"
  - "Hugo Touvron et al. (2023), LLaMA: Open and Efficient Foundation Language Models, arXiv:2302.13971"
related:
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/01_Instruction_Finetuning_Templates_And_Judge_Eval|01 — Instruction finetuning templates and judge evaluation]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU Architecture, CUDA, Roofline, and Distributed Training]]"
tags:
  - ai
  - llm
  - peft
  - lora
  - qlora
  - dora
  - quantization
  - build-llm-from-scratch
created: 2026-12-24
updated: 2026-12-24
---

# 02 — LoRA, QLoRA, and DoRA from scratch

> Up: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Theme 3 — PEFT and modern LLM architectures]] · Prev: [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/01_Instruction_Finetuning_Templates_And_Judge_Eval|01 — Instruction finetuning templates and judge evaluation]] · Next: [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/03_Modern_LLM_Architecture_Evolution_Llama3_Qwen3_DeepSeek|03 — Modern LLM architecture evolution]]

> [!abstract] Abstract
> Full finetuning of a modern language model updates billions of weights and requires gradients plus optimizer states for every parameter, which is why parameter-efficient finetuning (PEFT) restricts the trainable update to a tiny low-rank subspace. LoRA freezes the pretrained weight $W_0$ and learns a rank-$r$ correction $\Delta W = \frac{\alpha}{r}BA$ with $A$ randomly initialized and $B$ zero-initialized so the adapted model starts exactly at the pretrained function, then merges $W' = W_0 + \frac{\alpha}{r}BA$ to recover zero inference latency [1][5]. QLoRA pushes memory further by storing the frozen base in 4-bit NormalFloat (NF4), applying double quantization to the scaling constants, and using paged optimizers for memory spikes while keeping adapters in high precision [2]. DoRA decomposes each weight into a trainable magnitude vector and a direction updated via LoRA, improving low-rank behavior by separating magnitude from direction adaptation [3]. This chapter implements `LoRALayer`, `LinearWithLoRA`, and a DoRA variant from scratch and verifies forward equivalence, zero-init gradients, merging, and parameter budgets in runnable PyTorch.

**In one sentence:** LoRA learns a low-rank additive update beside frozen weights, QLoRA quantizes those frozen weights to 4-bit to cut memory without changing the loss, and DoRA splits the weight into trainable magnitude and LoRA-updated direction.

**If you remember only one thing:** PEFT methods change *which parameters receive gradients and how they are stored*, not the language-modeling objective—so initialization, scaling, and merge arithmetic are where correctness lives.

> [!info] New to parameter-efficient finetuning?
> Imagine a 1,000-page reference manual written by an expert. Full finetuning is rewriting every page. LoRA is keeping the manual frozen and clipping a thin stack of sticky notes onto each chapter—the notes record only the small correction needed for your task, and when the task is done you can bind those notes directly into the pages (merge) so reading the manual is no slower. QLoRA is compressing the original manual to fit in a smaller backpack while you attach the sticky notes. DoRA is separating each page's *boldness* (magnitude) from its *wording* (direction) so you can adjust how strongly each feature fires independently of how its direction points.

```mermaid
flowchart LR
    X["Input x: d_in"] --> W0["Frozen base W0<br/>d_out x d_in, no gradients"]
    X --> A["Down-projection A<br/>r x d_in, Gaussian init"]
    A --> B["Up-projection B<br/>d_out x r, zero init"]
    B --> S["Scale alpha / r"]
    W0 --> ADD["Add"]
    S --> ADD
    ADD --> H["Output h: d_out"]
    M["Optional merge: W' = W0 + (alpha/r) B A"] -.-> W0
```

*Figure 1: LoRA branch beside a frozen linear layer. Only the down-projection $A$ and up-projection $B$ train; after training the scaled product $\frac{\alpha}{r}BA$ folds into $W_0$ so inference uses one dense matrix [1].*

## 1. The low-rank adaptation hypothesis

For a pretrained linear map $W_0\in\mathbb{R}^{d_{\text{out}}\times d_{\text{in}}}$, full finetuning learns an unconstrained update $\Delta W$ of the same shape. LoRA assumes the task-specific update has low intrinsic rank, so it factorizes $\Delta W = \frac{\alpha}{r}BA$ with $B\in\mathbb{R}^{d_{\text{out}}\times r}$, $A\in\mathbb{R}^{r\times d_{\text{in}}}$, and $r \ll \min(d_{\text{in}}, d_{\text{out}})$ [1]. This mirrors the observation that large pretrained models can be adapted effectively in much smaller subspaces, while being far simpler than intrinsic-dimension projection because the frozen $W_0$ is never modified during training [1].

> [!note] Formal definition — LoRA layer and parameter budget
> For frozen $W_0\in\mathbb{R}^{d_{\text{out}}\times d_{\text{in}}}$, $A\in\mathbb{R}^{r\times d_{\text{in}}}$, $B\in\mathbb{R}^{d_{\text{out}}\times r}$, and scaling $s=\alpha/r$:
>
> $$\mathbf{h} = W_0\mathbf{x} + \frac{\alpha}{r}B A\mathbf{x}, \qquad W' = W_0 + \frac{\alpha}{r}BA, \qquad N_{\text{LoRA}} = r\,(d_{\text{in}}+d_{\text{out}}).$$
>
> - $\mathbf{x}\in\mathbb{R}^{d_{\text{in}}}$: layer input; $\mathbf{h}\in\mathbb{R}^{d_{\text{out}}}$: adapted output.
> - $A$: initialized with small Gaussian values (Kaiming uniform in the reference implementation); $B$: initialized to zeros so $\Delta W = 0$ at step 0 [1].
> - $\alpha$: task scaling hyperparameter; dividing by $r$ holds the update scale roughly constant when rank changes [1].
> - $W'$: merged weight after training; merging is exact because addition is associative, and removes the LoRA branch from the inference graph [1][5].
> - Parameter ratio vs. dense: $N_{\text{LoRA}}/N_{\text{full}} = \frac{r(d_{\text{in}}+d_{\text{out}})}{d_{\text{in}}d_{\text{out}}} \approx \frac{2r}{d}$ when $d_{\text{in}}=d_{\text{out}}=d$.

## 2. Implementing `LoRALayer` and `LinearWithLoRA`

The implementation has three parts: freeze the base layer, allocate the two low-rank parameters, and add the scaled branch in the forward pass. A separate `merge()` method folds the branch into the base weight and disables the adapters; an `unmerge()` method is useful for verification and for serving multiple adapters sequentially [1][5].

```python
import math
import torch
import torch.nn as nn

class LoRALayer(nn.Module):
    """Low-rank correction: delta_h = scale * (x @ A.T) @ B.T."""
    def __init__(self, in_features, out_features, rank=8, alpha=16, dropout=0.0):
        super().__init__()
        assert rank > 0
        self.rank = rank
        self.scale = alpha / rank
        self.A = nn.Parameter(torch.empty(rank, in_features))
        self.B = nn.Parameter(torch.zeros(out_features, rank))
        nn.init.kaiming_uniform_(self.A, a=math.sqrt(5))
        self.dropout = nn.Dropout(dropout) if dropout > 0 else nn.Identity()

    def forward(self, x):
        # x: [..., in_features]; compute low-rank path in input dtype
        return self.scale * (self.dropout(x) @ self.A.T @ self.B.T)

    def delta_weight(self):
        return self.scale * (self.B @ self.A)


class LinearWithLoRA(nn.Module):
    """Frozen base linear + trainable LoRA branch, with merge/unmerge."""
    def __init__(self, base: nn.Linear, rank=8, alpha=16, dropout=0.0):
        super().__init__()
        self.base = base
        for p in self.base.parameters():
            p.requires_grad = False
        self.lora = LoRALayer(base.in_features, base.out_features, rank, alpha, dropout)
        self.merged = False

    def forward(self, x):
        out = self.base(x)
        if self.merged:
            return out
        return out + self.lora(x)

    @torch.no_grad()
    def merge(self):
        if self.merged:
            return
        self.base.weight.add_(self.lora.delta_weight())
        self.merged = True

    @torch.no_grad()
    def unmerge(self):
        if not self.merged:
            return
        self.base.weight.sub_(self.lora.delta_weight())
        self.merged = False

    def trainable_parameters(self):
        return [p for p in self.parameters() if p.requires_grad]
```

> [!warning] Production / technical rigor note
> The reference implementation applies dropout to the input of the LoRA branch and keeps the branch in higher precision when the base is quantized [2]. In mixed precision, accumulating the low-rank product in FP32 before casting to the output dtype avoids overflow in `B @ A`; in 4-bit QLoRA, `base(x)` dequantizes tiles on the fly and the LoRA branch stays in BF16. Do not add weight decay to the frozen base or accidentally include it in the optimizer parameter list—pass only `model.trainable_parameters()` to AdamW, and confirm `sum(p.numel() for p in ...)` matches the expected budget before launching a run.

## 3. Scaling, zero initialization, and merge verification

Two details make LoRA train reliably. First, initializing $B=0$ keeps the model exactly equal to the pretrained model at step 0, so training starts from the base function rather than a random perturbation [1]. This does not deadlock learning: with $A$ random and $B=0$, the gradient with respect to $B$ is
$$\frac{\partial \mathcal{L}}{\partial B} = \frac{\alpha}{r}\,g\,\mathbf{y}^\top \quad \text{where } \mathbf{y}=A\mathbf{x},$$
which is non-zero whenever the upstream gradient $g$ is non-zero, while $\partial\mathcal{L}/\partial A \propto B=0$ is zero on the first step. After the first update $B$ becomes non-zero and both factors receive gradients. Initializing *both* factors to zero would make both gradients zero and freeze the adapter permanently.

Second, $\alpha/r$ is a step-size multiplier. Fixing $\alpha$ while increasing $r$ makes each rank component smaller in aggregate scale; tying $\alpha=2r$ (a common default) holds the scale at 2 across ranks, so experiments that change rank do not need to re-tune the effective learning rate [1]. The listing below verifies forward equivalence, gradient flow at initialization, and exactness of merging with float64 precision.

```python
def verify_lora():
    torch.manual_seed(0)
    base = nn.Linear(64, 32, bias=False).double()
    layer = LinearWithLoRA(base, rank=4, alpha=8).double()

    x = torch.randn(5, 64, dtype=torch.float64)

    # 1) At initialization B=0, so adapted output equals base output exactly.
    assert torch.allclose(layer(x), base(x), atol=1e-12)

    # 2) Forward equals explicit dense formula with delta = (alpha/r) B A.
    y_branch = layer(x)
    delta = (layer.lora.scale * layer.lora.B @ layer.lora.A)
    y_explicit = x @ (base.weight + delta).T
    assert torch.allclose(y_branch, y_explicit, atol=1e-10)

    # 3) Gradient wrt B is non-zero at step 0; gradient wrt A is zero at step 0.
    loss = y_branch.pow(2).sum()
    loss.backward()
    assert layer.lora.B.grad.abs().sum() > 0
    assert torch.allclose(layer.lora.A.grad, torch.zeros_like(layer.lora.A), atol=1e-12)

    # 4) After a mock training step, merge preserves outputs exactly.
    with torch.no_grad():
        layer.lora.B.add_(torch.randn_like(layer.lora.B) * 0.05)
    layer.zero_grad()
    y_unmerged = layer(x).detach()
    before = base.weight.detach().clone()
    layer.merge()
    y_merged = layer(x).detach()
    assert torch.allclose(y_unmerged, y_merged, atol=1e-11)
    assert torch.allclose(base.weight.detach(), before + layer.lora.delta_weight(), atol=1e-11)
    layer.unmerge()
    assert torch.allclose(base.weight.detach(), before, atol=1e-11)

    trainable = sum(p.numel() for p in layer.trainable_parameters())
    total_base = base.weight.numel()
    print(f"trainable={trainable}, base={total_base}, ratio={trainable/total_base:.4%}")

verify_lora()
```

For a $768\times768$ projection at rank $r=8$, the adapter has $8\times768 + 768\times8 = 12{,}288$ parameters versus the base's $589{,}824$—a 2.08% ratio. Applying LoRA to all four attention projections and both feed-forward projections across GPT-2-small's 12 blocks gives $1{,}327{,}104$ trainable parameters, about 0.81% of the 163M-parameter model, matching the budget derived in Chapter 03 [1][5].

> [!question]- Think first: If you initialize $B=0$ and apply weight decay to both $A$ and $B$, can the adapter still escape the initial function? What happens to $A$ on the first optimizer step?
> **Solution:** Yes, the adapter still learns because the gradient with respect to $B$ is non-zero on the first step (proportional to $A\mathbf{x}$), so $B$ moves away from zero immediately after the first update. Weight decay on $A$ does set $A$ slightly toward zero on the first step, but $A$ already has non-zero random entries and the $B$ gradient uses the pre-update $A$; decay is usually disabled or small for LoRA adapters to avoid shrinking the active subspace, though it is not fatal. The real deadlock is initializing both $A=0$ and $B=0$, where both gradients vanish.

## 4. QLoRA: 4-bit NF4, double quantization, and paged optimizers

QLoRA keeps the LoRA objective but stores the frozen base weights in 4-bit precision, allowing a 65B-parameter model to be finetuned on a single 48 GB GPU and a 33B model on a 24 GB GPU [2]. Three mechanisms make this work. First, **4-bit NormalFloat (NF4)** quantizes weights blockwise using quantile levels derived from a standard normal distribution: because pretrained weights are approximately zero-centered normal, equal-probability quantile bins minimize expected quantization error for that distribution [2]. Each block of weights shares an absolute-maximum scale, weights are normalized into $[-1,1]$, and each value is stored as a 4-bit index into the 16-level NF4 table; during forward, the index is dequantized to a high-precision value for the matrix multiply [2]. Second, **double quantization** quantizes the per-block scaling constants themselves: an FP32 constant per 64 weights costs 0.5 bits per parameter, but quantizing those constants to 8-bit with a block size of 256 reduces them to roughly $8/64 + 32/256 \approx 0.25$ bits per parameter, saving about 0.37 bits per parameter on average—roughly 3 GB on a 65B model [2]. Third, **paged optimizers** use unified memory to automatically page optimizer state between GPU and CPU when a long sequence or gradient checkpointing causes transient memory spikes, preventing out-of-memory failures [2].

*Table 1: Quantization components in QLoRA and what each buys [2].*

| Component | What is stored | Precision / block | Primary benefit | Cost or caveat |
|---|---|---|---|---|
| NF4 base weights | Frozen linear weights | 4-bit index per weight, block absmax scale | ~8x smaller base than FP32; ~4x smaller than BF16 | Dequantization overhead; tiny quantization error |
| Double quantization | Per-block absmax constants | 8-bit constants, block 256 | Saves ~0.37 bits/parameter (~3 GB on 65B) | Extra dequant step for scales |
| Paged optimizer | Adam moments and master states | GPU or CPU via unified memory | Absorbs transient memory spikes | Page-transfer latency on spikes |
| LoRA adapters | $A$ and $B$ factors | BF16 (higher precision) | Preserves gradient signal through quantized base | Must stay unquantized during training |

```python
import numpy as np

def nf4_levels(n_bits=4):
    """Quantile-based NormalFloat levels (symmetric, 16 values for 4-bit)."""
    q = 2 ** n_bits
    # Standard normal quantiles at midpoint probabilities, normalized to [-1, 1].
    probs = (np.arange(q) + 0.5) / q
    from math import sqrt
    # Approximate normal quantile via logistic approximation for a self-contained demo.
    # In practice use scipy.stats.norm.ppf(probs) or the reference NF4 table.
    levels = np.log(probs / (1 - probs)) * (3 ** 0.5) / 1.702
    levels = levels / np.max(np.abs(levels))
    return levels.astype(np.float32)

def nf4_quantize_block(w, block_size=64):
    """Return 4-bit indices and one absmax scale per block (simple NF4 demo)."""
    levels = nf4_levels()
    w = np.asarray(w, dtype=np.float32).reshape(-1)
    pad = (-len(w)) % block_size
    if pad:
        w = np.concatenate([w, np.zeros(pad, dtype=np.float32)])
    blocks = w.reshape(-1, block_size)
    scales = np.maximum(np.max(np.abs(blocks), axis=1), 1e-8)  # absmax per block
    normalized = blocks / scales[:, None]
    idx = np.argmin(np.abs(normalized[..., None] - levels[None, None, :]), axis=-1)
    return idx.astype(np.uint8), scales

def nf4_dequantize_block(idx, scales, block_size=64):
    levels = nf4_levels()
    blocks = levels[idx.astype(np.int64)] * scales[:, None]
    return blocks.reshape(-1)

# Round-trip sanity check: quantization error is bounded by half a level spacing.
rng = np.random.default_rng(0)
w = rng.normal(0, 0.02, size=256).astype(np.float32)
idx, scales = nf4_quantize_block(w)
w_hat = nf4_dequantize_block(idx, scales)[:len(w)]
print("max abs error:", float(np.max(np.abs(w - w_hat))))
print("bits/index:", 4, "scales per block:", len(scales))
```

Figure 2 contrasts the three memory stacks. LoRA stores the base in BF16 plus tiny adapters; QLoRA shrinks the frozen base to 4-bit NF4 and keeps adapters in BF16; DoRA adds a per-column magnitude vector to the LoRA direction update.

```mermaid
flowchart LR
    subgraph L["LoRA"]
        L0["Base W0: BF16/FP32 frozen"] --> L1["Adapters A, B: BF16 trainable"]
    end
    subgraph Q["QLoRA"]
        Q0["Base W0: 4-bit NF4 frozen"] --> Q1["Dequantize tiles on the fly"]
        Q1 --> Q2["Adapters A, B: BF16 trainable"]
        Q3["Double-quantized absmax scales"] --> Q1
    end
    subgraph D["DoRA"]
        D0["Direction V = W0 + BA: LoRA updated"] --> D1["Magnitude m: per-column trainable"]
        D1 --> D2["W' = m * V / ||V||_c"]
    end
```

*Figure 2: Memory and parameter structure of LoRA, QLoRA, and DoRA. QLoRA reduces the frozen base footprint while keeping the trainable path in high precision [2]; DoRA rewrites each column as magnitude times normalized direction [3].*

## 5. DoRA: weight-decomposed low-rank adaptation

DoRA starts from the observation that full finetuning and LoRA make different trade-offs between changing a weight's **magnitude** and changing its **direction** [3]. It decomposes each column $j$ of a weight matrix into a scalar magnitude $m_j = \|W_{:,j}\|_c$ (the column norm) and a unit direction $V_{:,j}/\|V_{:,j}\|_c$ [3]. In DoRA, the direction matrix is updated with a LoRA branch while the magnitude vector $m$ is trained directly, so the adapted weight is
$$W'_{:,j} = m_j \frac{W_{0,:,j} + \Delta W_{:,j}}{\|W_{0,:,j} + \Delta W_{:,j}\|_c}, \qquad \Delta W = \frac{\alpha}{r}BA.$$
At initialization $\Delta W = 0$ and $m_j = \|W_{0,:,j}\|_c$, so $W' = W_0$ exactly. The extra trainable magnitude vector adds only $d_{\text{out}}$ parameters per adapted matrix—negligible compared with the low-rank factors—yet the paper reports consistent gains over LoRA at low ranks across commonsense reasoning and other benchmarks [3].

- $W'_{:,j}$: adapted weight column $j$; $m_j$: trainable scalar magnitude initialized to the column norm of $W_0$.
- $\|W_{0,:,j}+\Delta W_{:,j}\|_c$: column Euclidean norm of the LoRA-updated weight; $\Delta W = \frac{\alpha}{r}BA$.
- $d_{\text{out}}$: number of output features (rows of $W$); the magnitude vector stores one scalar per column.

*Table 2: Comparison of adaptation methods on a single linear layer.*

| Method | Trainable parameters | Forward at inference | Initialization property | Main risk |
|---|---|---|---|---|
| Full finetuning | $d_{\text{in}}d_{\text{out}}$ + bias | $W'x$ | Starts from $W_0$ | Memory; catastrophic forgetting on small data |
| LoRA [1] | $r(d_{\text{in}}+d_{\text{out}})$ | $W_0x + \frac{\alpha}{r}BAx$, or merged $W'x$ | $B=0 \Rightarrow$ exact base at step 0 | Rank/alpha sensitivity; placement choices |
| QLoRA [2] | Same as LoRA | Dequantized base + LoRA, or merged | Adapters zero-init; base quantized | Quantization error; dequantization kernels |
| DoRA [3] | $r(d_{\text{in}}+d_{\text{out}}) + d_{\text{out}}$ | Normalized direction + magnitude, or merged | $m=\|W_0\|_c$, $B=0 \Rightarrow$ exact base | Column-norm computation; slightly more code |

```python
class DoRALinear(nn.Module):
    """DoRA: trainable per-column magnitude + LoRA-updated direction."""
    def __init__(self, base: nn.Linear, rank=8, alpha=16):
        super().__init__()
        self.base = base
        for p in self.base.parameters():
            p.requires_grad = False
        out_f, in_f = base.weight.shape
        self.lora = LoRALayer(in_f, out_f, rank=rank, alpha=alpha)
        # Magnitude per output column (column of W is indexed by input feature j).
        self.magnitude = nn.Parameter(base.weight.detach().norm(dim=0))

    def forward(self, x):
        V = self.base.weight + self.lora.delta_weight()          # [out, in]
        col_norm = V.norm(dim=0, keepdim=True).clamp_min(1e-12)
        W_eff = self.magnitude.unsqueeze(0) * (V / col_norm)     # [out, in]
        return torch.nn.functional.linear(x, W_eff, self.base.bias)

def verify_dora():
    torch.manual_seed(1)
    base = nn.Linear(32, 16, bias=False).double()
    layer = DoRALinear(base, rank=4, alpha=8).double()
    x = torch.randn(3, 32, dtype=torch.float64)
    # At initialization B=0 and magnitude equals column norm => exact base output.
    assert torch.allclose(layer(x), base(x), atol=1e-11)
    # Recompute effective weight explicitly and compare.
    V = base.weight + layer.lora.delta_weight()
    W_eff = layer.magnitude.unsqueeze(0) * V / V.norm(dim=0, keepdim=True)
    assert torch.allclose(layer(x), torch.nn.functional.linear(x, W_eff), atol=1e-12)
    print("DoRA verification passed; magnitude params:", layer.magnitude.numel())

verify_dora()
```

**Bad:** using a single global norm or applying DoRA's magnitude vector across rows instead of columns, or forgetting to detach the magnitude initialization from the base weight; this breaks the exact identity at step 0 and silently changes the pretrained function before training starts.

**Good:** compute magnitude as the column norm (dimension indexed by input features), clamp the norm for numerical stability, initialize from `base.weight.detach().norm(dim=0)`, and verify `allclose(layer(x), base(x))` before training [3].

> [!question]- Think first: Why does DoRA need to recompute the column norm $\|W_0 + \Delta W\|_c$ on every forward pass, and what would go wrong if you instead normalized only the fixed base $W_0$?
> **Solution:** The direction being learned is the direction of the *adapted* matrix $W_0 + \Delta W$, so the normalization must use the current combined matrix; otherwise the LoRA update can change the effective column norm, coupling direction and magnitude again and defeating the decomposition. Normalizing only $W_0$ would make $W' = m (W_0 + \Delta W)/\|W_0\|_c$, so $\Delta W$ scales the column length arbitrarily rather than only rotating direction, and training becomes sensitive to the raw norm of the low-rank update [3].

## 6. Choosing and deploying PEFT

The choice among LoRA, QLoRA, and DoRA is driven by the memory bottleneck and the serving pattern. If the model fits in training memory in BF16, plain LoRA is simplest and fastest; if the frozen base alone exceeds GPU memory, QLoRA trades a small quantization error and kernel overhead for a large reduction in base memory [2]. DoRA is attractive at very low rank where pure additive LoRA underfits direction changes, at the cost of computing column norms each forward pass [3]. For serving many tasks, keep one frozen base and swap small adapter files per request; for serving one task with minimum latency, merge the adapter into the base weights in floating point [1][5].

> [!warning] Production / technical rigor note
> Merging a LoRA adapter into a quantized base must be done in high precision: dequantize the base to BF16/FP32, add $\frac{\alpha}{r}BA$, then re-quantize if required—adding directly into NF4 accumulates rounding error and can degrade quality [2]. When serving multiple adapters, remember that `state_dict` keys must match the injected module names and ranks exactly, and that a merged layer's forward path no longer applies LoRA dropout, so evaluate merged and unmerged outputs on the same batch before deploying.

Serving strategy therefore follows directly from the adapter structure: one shared base for many tasks, or one merged copy for a single hot task.

> [!question]- Think first: A 70B model must be adapted on four 80 GB GPUs. Compare LoRA on BF16 base against QLoRA on 4-bit base in terms of what still consumes memory after adapters are added, and name the remaining lever if activations still cause OOM.
> **Solution:** LoRA still stores the 70B base in BF16 (~140 GB) plus optimizer states only for tiny adapters, which fits across four 80 GB GPUs only with sharding and careful activation management; QLoRA stores the base at ~4 bits (~35 GB plus scales), leaving ample room for adapters and activations, though dequantization kernels and merge precision matter [2]. If activations still spike, use gradient checkpointing (recompute activations during backward), smaller micro-batches with gradient accumulation, sequence truncation or packing, and paged optimizer states to absorb transient peaks [2].

## Key takeaways

- LoRA freezes $W_0$ and trains $A\in\mathbb{R}^{r\times d_{\text{in}}}$ and $B\in\mathbb{R}^{d_{\text{out}}\times r}$ with forward $\mathbf{h}=W_0\mathbf{x}+\frac{\alpha}{r}BA\mathbf{x}$ and $r(d_{\text{in}}+d_{\text{out}})$ trainable parameters [1].
- Zero-initializing $B$ guarantees the adapted model starts exactly at the pretrained function while keeping the $B$ gradient non-zero on step one; zero-initializing both factors would deadlock training [1].
- Tying $\alpha$ to $r$ keeps the update scale constant across ranks; the merged weight $W'=W_0+\frac{\alpha}{r}BA$ gives zero inference overhead and must be verified numerically [1][5].
- QLoRA stores frozen base weights in 4-bit NF4 with blockwise absmax scales, double-quantizes the scales to save about 0.37 bits per parameter, and uses paged optimizers to absorb memory spikes while keeping adapters in BF16 [2].
- DoRA decomposes each column into a trainable magnitude and a LoRA-updated unit direction, $W'_{:,j}=m_j (W_{0,:,j}+\Delta W_{:,j})/\|W_{0,:,j}+\Delta W_{:,j}\|_c$, improving low-rank adaptation at negligible parameter cost [3].
- Merge adapters in floating point rather than in 4-bit precision, pass only trainable adapter parameters to the optimizer, and use gradient checkpointing and accumulation when activations remain the memory bottleneck [2].

## Chapter exam

Pass bar: answer every question from memory, including parameter counts, gradient-flow reasoning, and merge arithmetic; this exam aligns with the solo pass standard in [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

A frozen linear layer has shape $4096\times4096$. Compute the number of LoRA parameters for $r=8$, $r=32$, and $r=128$, and the fraction of the full matrix in each case. If $\alpha=16$ for $r=8$, $\alpha=64$ for $r=32$, and $\alpha=256$ for $r=128$, what is the update scale in each case?

> [!success]- Show solution
> **Answer:** Full matrix has $4096^2 = 16{,}777{,}216$ parameters. LoRA count is $r(4096+4096)=8192r$: for $r=8$, $65{,}536$ ($0.391\%$); for $r=32$, $262{,}144$ ($1.5625\%$); for $r=128$, $1{,}048{,}576$ ($6.25\%$). With $\alpha=2r$ in all three cases, the scale $\alpha/r = 2$ is identical across ranks.
>
> **Why:** The ratio is $2r/d$; tying $\alpha=2r$ decouples the update magnitude from rank so rank sweeps compare capacity rather than effective step size [1].

### Question 2

Write the gradient of the scalar loss with respect to $A$ and $B$ for $\mathbf{h}=W_0\mathbf{x}+\frac{\alpha}{r}BA\mathbf{x}$, and explain why $B=0$ with random $A$ produces non-zero learning while $A=0$ and $B=0$ does not.

> [!success]- Show solution
> **Answer:** Let $\mathbf{y}=A\mathbf{x}$ and upstream gradient $\mathbf{g}=\partial\mathcal{L}/\partial\mathbf{h}$. Then $\partial\mathcal{L}/\partial B = \frac{\alpha}{r}\mathbf{g}\mathbf{y}^\top$ and $\partial\mathcal{L}/\partial A = \frac{\alpha}{r}B^\top\mathbf{g}\mathbf{x}^\top$. With $B=0$ and random $A$, $\mathbf{y}\ne 0$, so the $B$ gradient is generically non-zero and $B$ updates on the first step; the $A$ gradient is zero at step 0 but becomes non-zero once $B\ne 0$. If both $A=0$ and $B=0$, every term contains the other factor, so both gradients stay zero forever—a dead saddle point; random initialization of one factor is what breaks the symmetry.
>
> **Why:** The product $BA$ is bilinear, so each factor's gradient is proportional to the other factor; freezing one factor at non-zero values keeps the product trainable, while zeroing both kills all signal [1].

### Question 3

You train LoRA with $r=8$, $\alpha=16$, then merge it into the base and evaluate. Merged and unmerged logits differ by $10^{-3}$ in float32. Is this acceptable, and what should you check if the difference grows to $10^{-1}$?

> [!success]- Show solution
> **Answer:** A $10^{-3}$ difference in float32 is normal floating-point accumulation-order noise (the merged path computes one matrix multiply while the unmerged path adds two products) and is acceptable. A $10^{-1}$ gap indicates a real bug: check whether the merge used the correct scaling $\alpha/r$, whether the base weights were already merged once (double merge), whether dropout was active in the unmerged branch during evaluation (forgetting `model.eval()`), whether bias or dtype casting dropped precision, and whether the adapter was trained with a different base weight (e.g., mismatched state_dict loading). Also verify that `A` and `B` were not updated after merge and that no optimizer step occurred between evaluation and merge.
>
> **Why:** Exact algebraic equivalence holds in real arithmetic; only rounding order differs. Large deviations mean the implementation or evaluation mode broke the identity, not numerical noise [1].

### Question 4

Explain how NF4 quantization levels are chosen and why 4-bit NF4 preserves normal-distributed weights better than naive 4-bit uniform quantization. How many bits per parameter does an FP32 absmax scale cost with block size 64, and what does double quantization reduce that to?

> [!success]- Show solution
> **Answer:** NF4 divides the standard normal distribution into 16 equal-probability quantile bins and stores their normalized quantile values as the reconstruction levels, so dense central regions near zero get finer spacing and rare tails get coarser spacing—matching where Gaussian weights actually concentrate. Uniform 4-bit quantization spaces levels equally over $[-1,1]$, wasting resolution in the sparse tails and overloading the dense center; for Gaussian weights NF4 minimizes expected quantization error. An FP32 scale per 64 weights costs $32/64 = 0.5$ bits per parameter. Double quantization stores the scale at 8-bit with a block size of 256 for the scales, costing about $8/64 + 32/256 = 0.125 + 0.125 = 0.25$ bits per parameter, saving roughly 0.25–0.37 bits per parameter depending on the exact accounting in the paper (about 3 GB on a 65B model) [2].
>
> **Why:** Quantization error depends on level placement; quantile placement is optimal for a known distribution, and scaling constants are overhead that can themselves be quantized because they are few and smooth [2].

### Question 5

For DoRA, show algebraically that initializing $m_j = \|W_{0,:,j}\|_c$ and $B=0$ reproduces the base layer exactly. Then explain what changes if you train only the magnitude vector and freeze the direction (no LoRA).

> [!success]- Show solution
> **Answer:** With $B=0$, $\Delta W=0$, so $V=W_0$. Then $W'_{:,j} = m_j W_{0,:,j}/\|W_{0,:,j}\|_c = \|W_{0,:,j}\|_c \cdot W_{0,:,j}/\|W_{0,:,j}\|_c = W_{0,:,j}$, and with unchanged bias the output is exactly $W_0x+b$. If only magnitudes train, each column can only be rescaled along its original direction: $W'_{:,j}=\lambda_j W_{0,:,j}$; this is a diagonal reweighting of input features (per-column scaling) and cannot rotate features or compose new input directions, which is far less expressive than LoRA and explains why DoRA keeps the direction adapter [3].
>
> **Why:** Magnitude-only adaptation is a diagonal scaling in weight space; direction updates are what let the model change feature composition for a new task [3].

### Question 6

A team plans to serve 20 task-specific adapters for one 8B base model on a single GPU. Should they merge adapters into 20 full copies of the model? What is the better deployment design, and how does that interact with a quantized base?

> [!success]- Show solution
> **Answer:** No—20 full copies of an 8B BF16 model would require roughly $20\times16$ GB = 320 GB just for weights. Instead keep one shared frozen base in GPU memory and hot-swap the small adapter weights per request (or batch requests by adapter); each LoRA adapter is only a few megabytes to tens of megabytes. If the shared base is quantized to 4-bit, keep it quantized and apply LoRA branches in BF16 at inference, or for one high-traffic task pre-merge that task's adapter into a high-precision copy; do not merge all 20 into the quantized base simultaneously. Batched multi-adapter kernels or adapter-specific grouping avoid reloading weights per call.
>
> **Why:** Parameter-efficient training translates directly to parameter-efficient multi-task serving: one large frozen base plus many tiny delta files avoids duplicating the base, while merge is only worthwhile for a single hot adapter where latency matters most [1][2].

### Question 7

You fine-tune with QLoRA on a single GPU and hit an out-of-memory error only on batches containing a 4,096-token example, while 1,024-token batches train fine. List three changes in order of least to most invasive that preserve the objective as closely as possible.

> [!success]- Show solution
> **Answer:** (1) Enable gradient checkpointing (recompute activations during backward, trading compute for memory) and keep paged optimizer states enabled so transient spikes can spill to CPU. (2) Use gradient accumulation with a smaller micro-batch (e.g., micro-batch 1 and accumulate to the same effective batch size) or length-bucketed batching so long examples are paired with short ones rather than four long ones together; consider truncating to the task's true maximum length if 4,096 tokens exceed the longest useful example. (3) If still OOM, shorten the maximum sequence length or split long examples into overlapping chunks with appropriate masking, and as a last resort reduce rank or apply LoRA to fewer layers—though rank reduction changes capacity, so exhaust activation-memory fixes first.
>
> **Why:** Long sequences make attention memory grow quadratically and activations dominate; activation checkpointing and smaller micro-batches cut peak memory without changing the model or loss, whereas sequence truncation changes the data distribution and must be justified by task lengths [2].

## References

[1] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — freezes pretrained weights and injects trainable low-rank decomposition matrices with zero-initialized up-projection and mergeable inference weights.

[2] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — 4-bit NormalFloat quantization, double quantization of scaling constants, and paged optimizers for memory-efficient LoRA finetuning.

[3] Shih-Yang Liu, Chien-Yi Wang, Hongxu Yin et al. (2024). *DoRA: Weight-Decomposed Low-Rank Adaptation.* arXiv:2402.09353. https://arxiv.org/abs/2402.09353 — decomposes weights into trainable magnitude and LoRA-updated direction, improving low-rank adaptation performance.

[4] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch).* Manning Publications, ISBN 978-1-63343-716-6. Appendix E concepts and Chapter 7 — LoRA adapter implementation and parameter-efficient finetuning context.

[5] Hugo Touvron, Thibaut Lavril, Gautier Izacard et al. (2023). *LLaMA: Open and Efficient Foundation Language Models.* arXiv:2302.13971. https://arxiv.org/abs/2302.13971 — open-weight LLM family widely adapted with LoRA and QLoRA, illustrating adapter deployment across tasks.

**Next chapter:** Continue to [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/03_Modern_LLM_Architecture_Evolution_Llama3_Qwen3_DeepSeek|03 — Modern LLM architecture evolution: Llama 3, Qwen3, and DeepSeek]].
