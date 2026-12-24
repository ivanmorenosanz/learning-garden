---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 9–14."
  - "Dao, T., Fu, D. Y., Ermon, S., et al. (2022). FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. arXiv:2205.14135."
  - "Dao, T. (2023). FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning. arXiv:2307.08691."
  - "Rajbhandari, S., Rasley, J., Ruwase, O., et al. (2019). ZeRO: Memory Optimizations Toward Training Trillion Parameter Models. arXiv:1910.02054."
  - "Shoeybi, M., Patwary, M., Puri, R., et al. (2019). Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism. arXiv:1909.08053."
  - "DeepSeek-AI, Liu, A., Feng, B., et al. (2024). DeepSeek-V3 Technical Report. arXiv:2412.19437."
  - "Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention Is All You Need. arXiv:1706.03762."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns|01 — GPU architecture, CUDA, Roofline, and memory patterns]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA, Roofline, and distributed training]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - triton
  - torch-compile
  - flash-attention
  - zero
  - megatron
  - mixture-of-experts
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Kernel fusion, Triton, PyTorch compiler, and parallelism

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]] · Theme: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering#Theme 2 — GPU kernels and compilers|Theme 2 — GPU kernels and compilers]] · Prev: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns|01 — GPU architecture, CUDA, Roofline, and memory patterns]] · Next: [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]]

> [!abstract] Abstract
> Once a kernel is coalesced and reasonably occupied, the remaining performance gains come from raising arithmetic intensity through fusion, exploiting matrix engines and lower precision, and generating fast kernels with compilers [1]. This chapter develops kernel fusion and its IO-aware attention exemplar, FlashAttention [2], and FlashAttention-2 [3], together with Tensor Cores, BF16/FP8 mixed precision, CUTLASS, and inline PTX for low-level control [1]. It then explains the PyTorch compiler pipeline — TorchDynamo graph capture, AOTAutograd, PrimTorch IR, and TorchInductor code generation — and how graph breaks defeat it, followed by OpenAI Triton as a Python-embedded GPU language for custom kernels [1]. Finally it scales out to distributed training: data parallelism with ZeRO memory partitioning [4], Megatron-LM tensor and pipeline parallelism [5], and DeepSeek-V3 mixture-of-experts with expert parallelism [6].

**In one sentence:** Fusion and compiler codegen minimize bytes moved per FLOP inside one GPU, while ZeRO, tensor, pipeline, and expert parallelism divide parameters, activations, and compute across GPUs without unnecessary communication.

**If you remember only one thing:** FlashAttention is exact attention made fast by never materializing the $N\times N$ score matrix in HBM — fuse the score, softmax, and output accumulation into on-chip tiles — and every compiler optimization in this chapter is a version of the same "keep intermediates on chip" principle.

## Start here: new to fusion and distributed parallelism?

> [!info] New to compiler-generated and distributed kernels?
> Imagine writing a four-step recipe on a single sheet: chop, season, cook, plate. If each step happens in a different room and you must carry the whole pot to the next room and back, most of your time is spent walking (HBM traffic). Fusion means doing all steps at one counter (registers/shared memory), so you only carry raw ingredients in and plated food out. When the kitchen is too small for the whole banquet, you split work: give each cook the full recipe but different tables (data parallelism), split each recipe step across cooks who pass ingredients (tensor parallelism), or line up cooks along the counter (pipeline parallelism). A compiler like `torch.compile` or Triton is an automated kitchen planner that rewrites the steps into fewer walks.

## 1. Kernel fusion and arithmetic intensity

A GPU kernel launch has overhead, and each unfused operator reads its inputs from HBM and writes its output back to HBM. For a chain $y = f(g(h(x)))$, eager execution launches three kernels moving roughly $2 \times 4$ bytes per element per stage (read + write for FP32), totaling $\approx 24$ bytes/element for six memory operations. A fused kernel reads $x$ once and writes $y$ once: 8 bytes/element, a 3× reduction in HBM traffic and 3× lower launch overhead. On a memory-bound elementwise workload, this translates almost directly to a 3× speedup.

Fusion also raises arithmetic intensity. In the Roofline model $P \le \min(\pi_{\text{peak}}, \beta I)$, holding FLOPs fixed and reducing bytes $B$ increases $I = F/B$; memory-bound kernels move up the diagonal toward the compute roof. Practical fusion patterns [1]:

- **Elementwise fusion:** combine chains of pointwise ops (bias add, GELU, dropout, residual add, scale) into one kernel.
- **Reduction fusion:** fuse softmax, layer norm, RMSNorm into one or two passes instead of separate max, sum, divide kernels.
- **GEMM epilogue fusion:** fold bias, activation, and scaling into the matrix multiply's epilogue so the output tile is written once.
- **Producer-consumer fusion:** avoid writing intermediate activations to HBM between adjacent layers when the working set fits on chip.

Frameworks implement these automatically when possible: TorchInductor in `torch.compile` fuses pointwise and reduction chains into Triton kernels, and libraries such as FlashAttention hand-fuse attention.

> [!note] Formal definition
> **Fusion ratio** for a graph of $k$ unfused operators is the ratio of total HBM traffic before fusion to traffic after fusion:
> $$\rho_{\text{fuse}} = \frac{\sum_{j=1}^{k}\left(B_{\text{read},j}+B_{\text{write},j}\right)}{B_{\text{read,fused}}+B_{\text{write,fused}}}$$
> For a chain of $k$ pointwise ops each reading and writing $4B$ bytes per element (FP32), unfused traffic is $2k\cdot4 = 8k$ bytes/element and fused traffic is $8$ bytes/element, so $\rho_{\text{fuse}} = k$. Fusion savings grow with chain length and are capped by register/shared-memory capacity and recomputation cost.

## 2. Tensor Cores, BF16/FP8 mixed precision, and IO-aware attention

Tensor Cores are matrix-multiply-accumulate units that perform small matrix products (for example $16\times8\times16$ tiles in FP16/BF16, larger for FP8 on Hopper/Blackwell) per instruction at throughput an order of magnitude above CUDA cores [1]. To use them, the compiler must see matrix operations with compatible shapes and data placement; PyTorch dispatches large `matmul` and convolution ops to cuBLAS/cuDNN which use Tensor Cores, and `torch.backends.cuda.matmul.allow_tf32` or `torch.set_float32_matmul_precision` controls whether FP32 matmuls use reduced-precision Tensor Core paths on Ampere and later (TF32 uses 10-bit mantissa; BF16 has 8-bit exponent and 7-bit mantissa; FP16 has 5-bit exponent and 10-bit mantissa).

Lower precision reduces both bytes moved and arithmetic cost. BF16 keeps FP32's exponent range, making it the default for training without loss scaling; FP8 (E4M3/E5M2) halves storage again and doubles Tensor Core throughput on Hopper/Blackwell, at the cost of needing per-tensor scaling factors and careful numerical handling [1]. Mixed precision training typically keeps master weights and optimizer states in FP32, computes forward/backward in BF16 or FP16 with accumulation in FP32, and casts as needed.

FlashAttention is the canonical IO-aware kernel [2]. Standard attention computes $S = QK^T$, then $P = \text{softmax}(S)$, then $O = PV$; materializing $S$ and $P$ in HBM costs $O(N^2)$ memory and memory traffic for sequence length $N$. FlashAttention tiles $Q$, $K$, $V$ into blocks that fit in shared memory and computes softmax incrementally with an online normalization (running max and sum), accumulating the output tile in registers and rescaling as new blocks arrive:

$$O_i = \frac{\sum_j e^{q_i k_j^T - m_i}\, v_j}{\sum_j e^{q_i k_j^T - m_i}}$$

where $m_i = \max_j (q_i k_j^T)$ is tracked online per query row, avoiding a two-pass softmax. The result is mathematically exact attention (same output as standard attention, no approximation [2]) with $O(N)$ memory instead of $O(N^2)$ and dramatically less HBM traffic; FlashAttention-2 improves work partitioning and parallelism across SMs [3]. This IO-awareness — fusing the entire attention inner loop to keep intermediate scores and probabilities on chip — is the template for FlashMLA for decode (Theme 3) and for fused attention in inference engines.

```mermaid
flowchart LR
    subgraph Naive["Naive attention (unfused)"]
        A1["Q,K,V in HBM"] --> A2["Kernel 1: S = QK^T → HBM (N x N)"]
        A2 --> A3["Kernel 2: P = softmax(S) → HBM (N x N)"]
        A3 --> A4["Kernel 3: O = PV → HBM"]
    end
    subgraph Flash["FlashAttention (IO-aware, fused)"]
        B1["Q,K,V tiles in HBM"] --> B2["Load tiles to shared memory"]
        B2 --> B3["On-chip: scores, online softmax, weighted V accumulate"]
        B3 -->|"next tile"| B2
        B3 --> B4["Write O only"]
    end
```

*Figure 1: Unfused attention writes the $N\times N$ score and probability matrices to HBM in separate kernels; FlashAttention keeps tiles on chip and computes exact attention with one pass over $K,V$ and $O(N)$ memory [2][3].*

## 3. CUTLASS, inline PTX, and low-level control

CUTLASS is NVIDIA's template library for high-performance GEMM, convolution, and attention kernels; it provides C++ abstractions for tiled copy, warp-level MMA, and epilogue fusion mapped onto Tensor Cores and TMA [1]. When the highest possible fraction of peak is needed (for example in a custom attention or MoE GEMM kernel), engineers use CUTLASS or CuTe layouts together with inline PTX assembly for instructions the compiler cannot generate efficiently — `mma.sync` matrix multiply, `cp.async`/TMA copies, `ldmatrix` shared-to-register loads, and barrier operations.

Inline PTX is wrapped in `asm volatile` inside CUDA code:

```cpp
// Example: single-instruction warp vote / register read via inline PTX (illustrative)
__device__ __forceinline__ float fast_rsqrt(float x) {
    float y;
    asm volatile("rsqrt.approx.f32 %0, %1;" : "=f"(y) : "f"(x));
    return y;
}
```

The trade-off is portability and maintenance: PTX is architecture-specific and fragile across compiler and GPU generations. Use it only after profiling shows a specific bottleneck that high-level CUDA, Triton, or CUTLASS cannot address [1].

## 4. The PyTorch compiler pipeline and graph breaks

`torch.compile` is PyTorch's just-in-time compiler, and Fregly walks through its pipeline [1]:

1. **TorchDynamo** intercepts Python bytecode and records PyTorch tensor operations into an FX graph; unsupported Python operations fall back to eager execution and end the captured region.
2. **AOTAutograd** traces both forward and backward graphs ahead of time so compilation covers training, not just inference.
3. **PrimTorch IR** canonicalizes operations into a smaller set of primitive ops, simplifying backend code generation.
4. **TorchInductor** generates optimized kernels — usually Triton for GPU, C++/OpenMP for CPU — applying fusion, layout optimization, and memory planning.

A **graph break** happens whenever Dynamo encounters code it cannot trace: Python side effects such as `print`, `.item()` (forces a host-device synchronization and tensor-to-scalar conversion), `.cpu()`, `.numpy()`, unsupported C extensions, dynamic control flow depending on tensor values, or data-dependent shapes [1]. Each graph break splits the model into separate compiled regions, losing cross-region fusion and adding Python/eager overhead at each break. The profiler shows compiled versus noncompiled regions, and `torch.compiler.set_stance("fail_on_recompile")` or debug logs help catch recompilations and breaks during development [1].

```python
import torch

# Triggers graph breaks: print, data-dependent control flow, .item() sync.
@torch.compile
def broken(x):
    y = torch.relu(x)
    if y.sum().item() > 0:      # .item() forces sync and a graph break
        print("positive")       # Python side effect
        y = y * 2
    return torch.softmax(y, dim=-1)

# Clean graph: all operations are traceable tensor ops.
@torch.compile
def clean(x):
    y = torch.relu(x)
    y = y * 2
    return torch.softmax(y, dim=-1)

x = torch.randn(64, 128)
_ = clean(x)
print("compiled cleanly")
```

The performance impact of a graph break can be larger than expected because eager fallback also breaks fusion opportunities and loses kernel-launch reduction. Prefer writing branches without `.item()` by using tensor operations (e.g., `torch.where`) or splitting code outside the compiled region deliberately with `torch._dynamo.disable` and moving Python-heavy logic out of the hot path.

> [!question]- Think first: Why does `if x.sum().item() > 0:` prevent a single compiled graph, while `torch.where(x > 0, a, b)` compiles cleanly?
> **Solution:** `.item()` converts a GPU tensor to a Python scalar, which requires waiting for the GPU to finish and returns control to Python; Dynamo cannot trace a Python branch whose condition depends on runtime tensor data without a graph break (and data-dependent control flow would need graph recompilation for new paths anyway). `torch.where` is a tensor-level conditional that records as a graph node and executes on GPU without returning to Python, staying inside the traced graph.

## 5. OpenAI Triton kernels

Triton is a Python-embedded language and compiler for GPU kernels: the programmer writes a function decorated with `@triton.jit` over blocks (`tl.program_id`, `tl.arange`, `tl.load`, `tl.store`), and the compiler handles thread mapping, coalescing hints, shared-memory staging, and vectorization for the target GPU [1]. It occupies the sweet spot between PyTorch ops (no custom fusion control) and CUDA C++ (full control, much more code): typically a few dozen lines produce a fused kernel competitive with hand-written CUDA for elementwise, reduction, and many matmul kernels, and TorchInductor uses Triton as its default GPU backend [1].

A complete vector-add kernel with masked tail handling:

```python
import torch
import triton
import triton.language as tl

@triton.jit
def add_kernel(x_ptr, y_ptr, out_ptr, n_elements, BLOCK_SIZE: tl.constexpr):
    pid = tl.program_id(axis=0)
    offsets = pid * BLOCK_SIZE + tl.arange(0, BLOCK_SIZE)
    mask = offsets < n_elements
    x = tl.load(x_ptr + offsets, mask=mask)
    y = tl.load(y_ptr + offsets, mask=mask)
    tl.store(out_ptr + offsets, x + y, mask=mask)

def add(x: torch.Tensor, y: torch.Tensor) -> torch.Tensor:
    out = torch.empty_like(x)
    n = x.numel()
    grid = (triton.cdiv(n, 1024),)
    add_kernel[grid](x, y, out, n, BLOCK_SIZE=1024)
    return out

if __name__ == "__main__":
    a = torch.randn(100_000, device="cuda")
    b = torch.randn(100_000, device="cuda")
    assert torch.allclose(add(a, b), a + b)
    print("triton add ok")
```

Key Triton tuning knobs are `BLOCK_SIZE`, `num_warps`, `num_stages` (software pipelining depth), and `tl.max_contiguous` / `tl.multiple_of` hints that help the compiler prove alignment and coalescing. Autotuning via `@triton.autotune` with multiple configurations and a key on tensor size picks the best configuration per workload, at the cost of first-run tuning time.

## 6. Data parallelism and ZeRO

Data parallelism (DP) replicates the model on every GPU and splits each batch; after backward, all-reduce averages gradients, and every GPU applies the same optimizer step. Its memory cost per GPU is the full model state: for $P$ parameters in mixed precision with Adam, roughly $2P$ (FP16 weights) $+ 2P$ (FP16 grads) $+ 4P$ (FP32 master) $+ 8P$ (Adam $m$, $v$ in FP32) $= 16P$ bytes, plus activations. A 7B model needs about 112 GB for states alone — exceeding an 80 GB GPU.

ZeRO (Zero Redundancy Optimizer) removes the redundancy by partitioning optimizer states, gradients, and parameters across the $N$ data-parallel ranks [4]:

- **ZeRO-1:** shard optimizer states (memory $2P + 2P + 12P/N$ per GPU).
- **ZeRO-2:** shard optimizer states and gradients ($2P + (2P + 12P)/N$).
- **ZeRO-3:** shard parameters, gradients, and optimizer states ($16P/N$).

The cost of ZeRO-3 is communication: parameters must be all-gathered before each layer's forward/backward and gradients reduce-scattered afterward, roughly $1.5\times$ to $2\times$ the communication volume of standard DP per step, but memory drops linearly with $N$ [4]. DeepSpeed implements these stages; PyTorch's `FullyShardedDataParallel` (FSDP) is the comparable parameter-sharding approach.

| Strategy | Shards per GPU | Communication pattern | Memory per GPU (mixed-precision Adam, $P$ params) | Best fit |
| --- | --- | --- | --- | --- |
| Data parallel (DDP) | Nothing; full replica | Gradient all-reduce once per step | $\sim 16P + \text{activations}$ | Model states fit per GPU |
| ZeRO-1 | Optimizer states | Reduce-scatter gradients, all-gather params | $\sim 4P + 12P/N$ | Optimizer memory dominates |
| ZeRO-2 | Optimizer states + gradients | Reduce-scatter gradients | $\sim 2P + 14P/N$ | Gradient memory also tight |
| ZeRO-3 / FSDP | Optimizer states + gradients + params | All-gather params forward/backward, reduce-scatter grads | $\sim 16P/N$ (plus activations) | Model states exceed GPU memory |
| Tensor parallel (Megatron) | Each layer's weight matrices | All-reduce / all-gather within each layer | Weights $2P/\text{TP}$ (approx.) | Single layer too large or latency-sensitive; needs NVLink |
| Pipeline parallel | Layers across stages | Point-to-point activations between stages | Weights $2P/\text{PP}$ | Depth can be split; micro-batches to fill bubble |
| Expert parallel (MoE) | Experts across GPUs | All-to-all token dispatch and combine | Depends on active experts; router replicas | Sparse MoE models with many experts |

*Table 1: Parallelism strategies, their memory and communication trade-offs, and where each is appropriate [4][5][6].*

> [!warning] Production / technical rigor note
> Memory formulas in Table 1 count model states only. Activations, temporary buffers, communication buckets, and fragmentation can add tens of gigabytes; ZeRO-3 with activation checkpointing is often required for long-sequence training. Also, ZeRO sharding reduces memory per GPU but not total cluster memory bandwidth pressure — all-gathers still move parameters over the interconnect.

## 7. Megatron-LM tensor and pipeline parallelism

When a single layer's weights do not fit or when serving latency requires splitting one layer across GPUs, Megatron-LM tensor parallelism partitions individual weight matrices across ranks [5]. For a transformer MLP block $Y = \text{GeLU}(X A) B$, Megatron splits $A$ column-wise across ranks, computes partial GeLU outputs locally, and reduces; it splits $B$ row-wise so the partial products are summed with an all-reduce at the end of the block. Attention heads are partitioned analogously: each rank computes a subset of heads with its own $Q, K, V$ projections and the compatible output projection slice. This design requires only two all-reduces per transformer layer (one in attention, one in MLP) and keeps weights sharded with no redundant communication of activations beyond those collectives [5].

Pipeline parallelism splits the model by layers into sequential stages assigned to different GPUs; micro-batches flow through stages to keep all GPUs busy, with a statically or dynamically scheduled pipeline that minimizes idle "bubbles" [5]. The bubble fraction for a naive schedule with $P$ stages and $M$ micro-batches is approximately $(P-1)/(M + P - 1)$; making $M$ much larger than $P$ keeps bubbles small, at the cost of activation memory. Tensor and pipeline parallelism combine into the 3D parallelism used by large-model training: DP across replicas, TP within a node's NVLink domain, PP across nodes.

## 8. Mixture-of-experts and expert parallelism

Mixture-of-experts (MoE) models replace each dense feed-forward network with a set of $E$ expert FFNs and a router that selects the top-$k$ experts per token. DeepSeek-V3 is a 671B-parameter MoE model that activates only about 37B parameters per token, using a shared expert plus routed experts and auxiliary-loss-free load balancing [6]. Because different tokens activate different experts, the model can hold far more parameters without proportionally increasing per-token FLOPs.

Expert parallelism (EP) assigns experts to different GPUs. Each GPU runs the router (or receives routing decisions), dispatches token hidden states to the GPUs hosting the selected experts via all-to-all, computes expert FFNs locally, and returns results via a second all-to-all. The performance challenge is load imbalance: if many tokens route to a handful of "hot" experts, those GPUs become stragglers while others idle. DeepSeek-V3 addresses routing balance and uses low-precision (FP8) computation and communication for efficiency [6]. Engineering considerations for EP:

- **All-to-all bandwidth:** token dispatch/combine is the dominant collective; topology-aware placement and overlapping communication with computation matter.
- **Capacity factor and token dropping:** training frameworks limit per-expert token capacity; too small drops tokens (quality loss), too large wastes compute.
- **Load balancing loss or bias:** auxiliary router loss is common but can hurt quality; bias-based balancing adjusts expert selection without an aux loss [6].
- **Memory:** experts are large ($O(E \cdot d \cdot d_{ff})$); EP shards them, often combined with TP within an expert and DP across replicas.

> [!question]- Think first: In Megatron-LM's MLP block, why does column-parallel $A$ followed by row-parallel $B$ require only one all-reduce rather than an all-reduce after both matrices?
> **Solution:** With $A$ split column-wise, each rank computes a partial activation slice $\text{GeLU}(X A_r)$ using its own columns independently — no reduction needed because the GeLU is elementwise and each output column depends only on one column of $A$. Multiplying by row-parallel $B_r$ produces a partial sum of the full output, $Y = \sum_r \text{GeLU}(X A_r) B_r$; only this final sum requires an all-reduce. This clever pairing keeps the communication to one collective per MLP.

## 9. Bad versus good: choosing a parallelism plan

**Bad:** A team tries to train a 70B dense model on 8 GPUs by pure data parallelism. It immediately runs out of memory, so they reduce batch size to 1 and enable gradient accumulation but still OOM; they conclude the model cannot train on 8 GPUs.

**Good:** The team computes model state memory: $16 \times 70\text{B} = 1.12$ TB; even with 8 GPUs, ZeRO-3 gives only $\sim 140$ GB per GPU, still exceeding 80 GB. It combines 8-way tensor parallelism inside one NVLink node (splitting layer weights by 8, $\sim 140$ GB weights/grads/states split further with ZeRO or FSDP) and offloads optimizer states or uses pipeline parallelism across additional nodes. If hardware is fixed at 8 GPUs with 80 GB each (640 GB total), the model requires quantization or a smaller model; the arithmetic reveals the impossibility before days of trial and error.

## Key takeaways

- Kernel fusion reduces HBM traffic by keeping intermediates in registers/shared memory; a chain of $k$ pointwise ops can approach a $k\times$ traffic reduction [1].
- Lower precision (BF16, FP8) lowers bytes and raises Tensor Core throughput, but requires scaling and FP32 accumulation for stability [1].
- FlashAttention computes exact attention without materializing the $N\times N$ score matrix in HBM, reducing memory to $O(N)$; FlashAttention-2 improves parallelism and work partitioning [2][3].
- CUTLASS and inline PTX give direct control over Tensor Core and TMA instructions at the cost of portability and complexity [1].
- `torch.compile` captures graphs with TorchDynamo, traces forward and backward with AOTAutograd, and generates fused kernels with TorchInductor; graph breaks from `.item()`, Python side effects, or data-dependent control flow break fusion and add launch overhead [1].
- OpenAI Triton lets engineers write fused GPU kernels in Python with explicit block-level loads, stores, masks, and autotuning, and is TorchInductor's default GPU backend [1].
- ZeRO-1/2/3 progressively shard optimizer states, gradients, and parameters across DP ranks, reducing memory linearly with rank count at the cost of extra collectives [4].
- Megatron-LM tensor parallelism splits each layer's weights across ranks with two all-reduces per transformer layer; pipeline parallelism splits layers into stages and requires enough micro-batches to hide the pipeline bubble [5].
- MoE with expert parallelism routes tokens to top-$k$ experts via all-to-all; load balancing and all-to-all bandwidth govern scalability, as demonstrated by DeepSeek-V3's 671B/37B-active design [6].

## Chapter exam

Pass bar: solve at least 5 of 6 with notes and AI closed. Study plan: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]].

### Question 1

An eager FP32 model computes `y = ((x * a + b) * torch.sigmoid(c)) + x` elementwise on a tensor of 100 million elements. Count kernel launches and approximate HBM bytes moved in eager mode, then after fusion. What is the speedup ceiling if the workload is purely bandwidth-bound?

> [!success]- Show solution
> **Answer:** Eager ops: multiply, add, sigmoid, multiply, add, add — roughly 5–6 kernels, each reading 1–2 tensors and writing 1: tensors of 400 MB each pass. With 6 kernels moving triples of 400 MB (read x 400 + intermediate 400 + write 400 = ~1.2 GB each), total ≈ 7–8 GB. Fused: one read of x and constants (400 MB) plus one write of y (400 MB) ≈ 0.8 GB. Ratio ≈ 8–10×, so bandwidth-bound runtime ceiling is roughly 8–10× faster (ignoring compute and launch overhead).
>
> **Why:** Elementwise chains are memory-bound; every unfused kernel round-trips a full tensor through HBM, so fusion's traffic ratio is the direct upper bound on speedup.

### Question 2

Why does FlashAttention reduce memory from $O(N^2)$ to $O(N)$ and remain mathematically exact? Explain what is stored and recomputed, and what the $N\times N$ materialization would cost at $N=16{,}384$ in FP16.

> [!success]- Show solution
> **Answer:** Standard attention materializes $S=QK^T$ and $P=\text{softmax}(S)$ of shape $N\times N$ in HBM; FlashAttention tiles $Q,K,V$ into blocks in shared memory, computes score tiles on chip, and maintains running softmax max and sum (online softmax) plus output accumulator in registers/shared memory. Because online softmax rescales the accumulator as tiles stream in, the final output equals exact softmax attention — it does not approximate. Only $Q,K,V,O$ ($O(N d)$) are stored in HBM. At $N=16{,}384$, one $N\times N$ FP16 matrix is $16{,}384^2 \times 2 \approx 537$ MB per matrix; both $S$ and $P$ plus their reads/writes across layers and heads are very large, whereas FlashAttention stores no $N^2$ matrix.
>
> **Why:** The exactness comes from associative rescaling of softmax normalization; the memory saving comes from never writing the score/probability tiles to HBM.

### Question 3

A training script using `torch.compile` runs only 1.15× faster than eager. The debug logs report several graph breaks. List three common Python constructs that cause graph breaks in a training loop and how to restructure the code to avoid each.

> [!success]- Show solution
> **Answer:** (1) Logging/metric tracking using `.item()`, `print(tensor)`, or `tensor.cpu().numpy()` mid-forward/backward — move logging outside the compiled region or accumulate metrics in tensors and sync once at step end. (2) Data-dependent Python branches like `if loss > threshold:` inside the compiled function — use `torch.where` or move the branch outside or restructure with separate compiled functions. (3) Unsupported/third-party Python callbacks or dynamic tensor shapes causing recompilation — isolate with `torch._dynamo.disable` around custom code, pass `dynamic=True` for varying shapes, and avoid Python-side mutation/list growth inside the forward. Avoid `torch.compiler.set_stance("fail_on_recompile")` in production; use it in tests.
>
> **Why:** Graph breaks split the FX graph into multiple compiled subgraphs and eager gaps, preventing cross-boundary fusion and launch reduction; removing them recovers the compiler's optimization scope.

### Question 4

A 13B-parameter model trains with BF16 mixed precision and Adam (FP32 master weights, moments). Compute per-GPU model-state memory for DDP, ZeRO-2, and ZeRO-3 on 8 GPUs using the standard 16 bytes/parameter approximation. Ignoring activations, which configurations fit on 80 GB GPUs?

> [!success]- Show solution
> **Answer:** Total state $= 16 \times 13\text{B} = 208$ GB. DDP: 208 GB per GPU — does not fit 80 GB. ZeRO-2: per formula $2P$ (FP16 weights) + $(2P + 12P)/8$ = $26 + 14\times13/8 = 26 + 22.75 = 48.75$ GB — fits (before activations/temporaries). ZeRO-3: $16P/8 = 208/8 = 26$ GB — fits comfortably with room for activations. Note ZeRO-2's accounting: gradients and optimizer states (14P) sharded, weights replicated.
>
> **Why:** The 16 B/param budget splits into 2 B weights, 2 B grads, 4 B master, 8 B Adam moments; sharding progressively more of these states changes memory linearly with rank count.

### Question 5

An MoE model with 64 experts and top-2 routing runs on 8 GPUs with expert parallelism. In a batch, 70% of tokens route to experts on GPU 0 and GPU 1. Explain the performance failure mode and three mitigations, noting one risk of each.

> [!success]- Show solution
> **Answer:** Tokens dispatch via all-to-all to expert GPUs; imbalanced routing concentrates work on GPUs 0–1 while GPUs 2–7 idle in the expert FFN phase, and all-to-all waits for the slowest receiving expert — creating stragglers and poor goodput. Mitigations: (1) auxiliary load-balancing loss or router bias adjustment (risk: can degrade model quality or need tuning); (2) capacity factor with token dropping (risk: dropped tokens lose gradient/quality); (3) expert replication or dynamic placement of hot experts across GPUs, with redundancy (risk: more memory, extra routing complexity); (4) finer-grained experts / more EP ranks (risk: increased all-to-all communication). Also overlap dispatch/combine with compute.
>
> **Why:** Expert routing is data-dependent, so load balance is a serving and training systems property; gating-only fixes usually trade model quality for throughput.

### Question 6

Write a minimal Triton kernel to compute `out = x * 2 + 1` for a 1D tensor of arbitrary length, including tail masking. State which block config knobs you would autotune and one reason `torch.compile` might not fuse a surrounding operation into this kernel.

> [!success]- Show solution
> **Answer:** Kernel with `@triton.jit`, `pid = tl.program_id(0)`, `offsets = pid * BLOCK + tl.arange(0, BLOCK)`, `mask = offsets < n`, `x = tl.load(x_ptr + offsets, mask=mask)`, `tl.store(out_ptr + offsets, x * 2 + 1, mask=mask)`; grid `(triton.cdiv(n, BLOCK),)`. Autotune `BLOCK_SIZE` (e.g., 256/512/1024), `num_warps` (4/8), and `num_stages` for pipelining. `torch.compile` would not fuse across a surrounding Python-side op if a graph break occurs (e.g., `.item()`, custom extension, or interaction with an eager tensor mutation outside the graph), or if the surrounding op is a separate compiled region; also a manually launched Triton kernel is opaque to Inductor unless expressed as a custom op it can inline.
>
> **Why:** Triton expresses block-level parallelism and mask handling explicitly; Inductor can only fuse operations it captures inside its FX graph.

## References

[1] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Chapters 9–14 (arithmetic intensity, pipelining, CUDA Graphs, PyTorch profiling, `torch.compile`, Triton, XLA) — primary source for this chapter.

[2] Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — IO-aware exact attention that avoids materializing the $N\times N$ score matrix.

[3] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — improved work partitioning and parallelism for attention kernels.

[4] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase, Yuxiong He (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — optimizer, gradient, and parameter partitioning across data-parallel ranks.

[5] Mohammad Shoeybi, Mostofa Patwary, Raul Puri, Patrick LeGresley, Jared Casper, Bryan Catanzaro (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — tensor and pipeline model parallelism for transformer training.

[6] DeepSeek-AI, Aixin Liu, Bei Feng, et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — 671B-parameter MoE with 37B active parameters, expert parallelism, load balancing, and FP8 computation.

**Next chapter:** Continue to [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]].
