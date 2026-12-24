---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media."
  - "Williams, S., Waterman, A., Patterson, D. (2009). Roofline: An Insightful Visual Performance Model for Multicore Architectures. Communications of the ACM, 52(4), 65–76."
  - "Dao, T., Fu, D. Y., Ermon, S., Rudra, A., Ré, C. (2022). FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. arXiv:2205.14135."
  - "Dao, T. (2023). FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning. arXiv:2307.08691."
  - "DeepSeek-AI, Liu, A., Feng, B. et al. (2024). DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model. arXiv:2405.04434."
  - "Rajbhandari, S., Rasley, J., Ruwase, O., He, Y. (2019). ZeRO: Memory Optimizations Toward Training Trillion Parameter Models. arXiv:1910.02054."
  - "Shoeybi, M., Patwary, M., Puri, R., LeGresley, P., Casper, J., Catanzaro, B. (2019). Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism. arXiv:1909.08053."
  - "DeepSeek-AI, Liu, A., Feng, B. et al. (2024). DeepSeek-V3 Technical Report. arXiv:2412.19437."
  - "Kwon, W., Li, Z., Zhuang, S. et al. (2023). Efficient Memory Management for Large Language Model Serving with PagedAttention. arXiv:2309.06180."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|01 — AI superchips, OS, Kubernetes, and goodput]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|02 — Coding attention mechanisms]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]]"
tags:
  - ai
  - gpu
  - cuda
  - roofline
  - distributed-training
  - flash-attention
  - atomic-concept
created: 2026-12-24
updated: 2026-12-24
---

# GPU architecture, CUDA roofline, and distributed training

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering]] · Group: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|Hardware, kernels, and distributed training]]

> [!abstract] Abstract
> Modern AI systems performance is governed by a hierarchy of memory bandwidths and the parallel execution model of GPUs. Threads are grouped into warps and thread blocks scheduled across streaming multiprocessors (SMs), and kernels are bound either by arithmetic throughput or by memory bandwidth; the roofline model makes this bound quantitative by plotting achievable FLOP/s against arithmetic intensity [1]. Kernel-level optimizations such as coalesced access, operator fusion, and IO-aware attention algorithms like FlashAttention reshape memory traffic rather than raw FLOPs [2][3], and specialized MLA kernels in DeepSeek-V2 further reduce KV-cache bandwidth [4]. At the model level, distributed training combines data parallelism, tacitly sharded optimizer states in ZeRO [5], tensor and pipeline model parallelism in Megatron-LM [6], and expert parallelism in mixtures of experts [7], coordinated by collective communication libraries such as NCCL over NVLink and InfiniBand with GPUDirect RDMA. Inference systems add batch scheduling, paged KV-cache memory management [8], and disaggregated prefill–decode serving to meet tight latency constraints. This note develops the hardware-to-algorithm performance model and the parallelization strategies used to train and serve large models.

**In one sentence:** Performance is a hierarchy of data movement and compute limits: find the bottleneck with the roofline, reduce traffic with better kernels and algorithms, and scale across devices with the right parallel decomposition and communication topology.

**If you remember only one thing:** On modern GPUs most large-model workloads are memory-bandwidth bound, not FLOP bound, so the highest-leverage optimizations reduce bytes moved per FLOP — through fusion, tiling in on-chip SRAM, quantization, and KV-cache compression.

> [!info] New to GPU performance?
> Think of a large warehouse with a small fast workbench. The compute units are workers at the workbench, high-bandwidth memory (HBM) is a distant warehouse with a narrow delivery door, and registers and shared memory are boxes on the workbench. Workers can multiply numbers extremely fast, but if they must fetch every input from the warehouse for each operation, delivery becomes the bottleneck. Kernel fusion and tiling move frequently reused data onto the workbench and reuse it many times before fetching more.

```mermaid
flowchart TB
    A["Workload: matrix multiply, attention, norm, optimizer"] --> B["Count FLOPs and bytes moved"]
    B --> C["Arithmetic intensity I = FLOPs / bytes"]
    C --> D{"I vs ridge point I* = peak FLOP/s / peak BW"}
    D -->|"I < I*"| E["Memory-bound: optimize traffic, coalescing, fusion, tiling"]
    D -->|"I >= I*"| F["Compute-bound: optimize FLOP utilization, tensor cores, occupancy"]
    E --> G["FlashAttention / FlashMLA: tile in SRAM, avoid HBM materialization"]
    F --> H["Distributed training and serving"]
    H --> I["DP / ZeRO / TP / PP / EP + collectives"]
    H --> J["Inference: paged KV cache, prefill/decode disaggregation"]
```

*Figure 1: Performance-analysis workflow from workload to roofline classification to kernel and distributed-system interventions. The ridge point $I^*$ separates memory-bound from compute-bound regimes and determines which optimizations can improve throughput.*

## 1. GPU execution model and memory hierarchy

A CUDA kernel launches a grid of thread blocks; each block consists of threads grouped into warps of 32 threads (on NVIDIA GPUs) that execute in lockstep on a streaming multiprocessor (SM). An SM contains registers, shared memory, an L1/texture cache, warp schedulers, and specialized functional units including tensor cores for matrix multiply-accumulate operations. Threads within a warp should follow the same instruction path; divergent branches serialize, and irregular control flow can waste lanes.

The memory hierarchy is the dominant performance consideration:

- **Registers:** fastest, private to each thread, limited per thread and per SM; spilling to local memory is catastrophic.
- **Shared memory / L1:** small on-chip memory shared within a block ($\sim$100–200 KB per SM on recent architectures), programmable via CUDA or Triton, used for tiling and inter-thread communication.
- **L2 cache:** shared across SMs, tens of MB, absorbs cross-SM reuse and atomics.
- **HBM (global memory):** tens to hundreds of GB with bandwidth on the order of TB/s (e.g., 2–3 TB/s on H100-class parts, higher on newer HBM3e parts). Every global load and store goes through this path and is the primary bottleneck for bandwidth-bound kernels.

**Memory coalescing** means threads in a warp access contiguous addresses so the memory subsystem serves a full cache line (typically 128 bytes) in one transaction instead of many. A stride-1 access pattern by consecutive threads is fully coalesced; strided or scattered accesses waste bandwidth and can multiply transactions by the stride. In PyTorch, layout choices such as contiguous channels-last tensors for convolutions or transposed matrix storage can change achieved bandwidth by an order of magnitude.

**Occupancy** is the ratio of active warps per SM to the maximum supported. More active warps hide memory latency by switching to other warps while one waits on HBM. Occupancy is limited by register usage, shared-memory usage, and block size. Forcing maximum occupancy can hurt when it causes register spills; the right balance is enough warps to hide latency without spilling.

A concrete bandwidth calculation sets expectations. Multiplying an $M \times K$ matrix by $K \times N$ in FP16/BF16 requires about $2 M N K$ FLOPs and reading $2(MK + KN + MN)$ bytes if inputs and output are materialized. For $M = N = K = 4096$, FLOPs $\approx 1.37 \times 10^{11}$ and bytes $\approx 1.01 \times 10^8$, giving arithmetic intensity $I \approx 1370$ FLOP/byte. On a device with 400 TFLOP/s FP16 peak and 3.35 TB/s HBM bandwidth, the ridge point is $I^* = 400 \times 10^{12} / 3.35 \times 10^{12} \approx 119$ FLOP/byte, so the large GEMM is compute-bound above the ridge; a smaller $128 \times 128$ GEMM has $I \approx 43$ FLOP/byte and is memory-bound. This is why batching increases throughput: larger matrices move reuse from memory-bound toward compute-bound.

## 2. The roofline model and arithmetic intensity

The roofline model by Williams, Waterman, and Patterson [1] bounds attainable performance on a log–log plot of FLOP/s versus arithmetic intensity:
$$P_{\text{attainable}} \le \min\left(P_{\text{peak}},\; I \cdot B_{\text{peak}}\right), \qquad I = \frac{\text{FLOPs}}{\text{bytes transferred}}.$$
Legends: $P_{\text{peak}}$ is the maximum floating-point operations per second of the relevant pipeline (e.g., FP16 tensor core), $B_{\text{peak}}$ is peak memory bandwidth in bytes per second, $I$ is arithmetic intensity in FLOP per byte, and the ridge point $I^* = P_{\text{peak}} / B_{\text{peak}}$ is where the two ceilings intersect. To the left of $I^*$ performance is sloped by bandwidth; to the right it is flat at the compute ceiling.

For a fused or grouped operation, the roof is piecewise: separate compute pipes (FP32, FP16 tensor cores, integer) each have their own ceiling, and the attainable performance is the minimum over all active roofs. Adding an additional memory roof for L2 or shared memory refines the model for kernels that are not purely HBM bound.

Worked example: elementwise operations such as $y = \mathrm{GELU}(x)$ read $2 \cdot \text{bytes\_per\_element}$ and write the same, with a handful of FLOPs per element; arithmetic intensity is below 1 FLOP/byte, so it is strictly memory-bound and runs at bandwidth. Transcript of a residual block: separate kernels for add, LayerNorm, and GELU each read and write the full activation tensor, moving $O(\text{bytes})$ per op; fusing them into one kernel keeps intermediates in registers and shared memory, moving the tensor once in and once out. That is why kernel fusion is a first-order optimization even though it changes no FLOPs.

> [!question]- Think first: A kernel performs 4 FLOPs and moves 16 bytes per element on a device with ridge point 100 FLOP/byte. What is the maximum possible speedup from a 2× increase in FLOP throughput? What about a 2× increase in memory bandwidth?
> **Solution:** Arithmetic intensity is $4/16 = 0.25$ FLOP/byte, far below the ridge point, so the kernel is memory-bound. Improving compute throughput by 2× yields no speedup; improving memory bandwidth by 2× can nearly double performance. To become compute-bound, the kernel must increase reuse (fusion, tiling) so intensity rises toward 100 FLOP/byte.

## 3. CUDA kernels, Triton, torch.compile, and FlashAttention

Writing efficient GPU kernels requires managing the grid/block/warp hierarchy, shared-memory tiling, register pressure, bank conflicts, and asynchronous memory copies. **Triton** provides a Python-embedded language that expresses tiled block-level programs, letting the compiler handle memory coalescing, shared-memory allocation, and tensor-core lowering. A Triton matmul kernel computes tiles of the output by looping over $K$ blocks, loading $A$ and $B$ tiles into on-chip memory and accumulating in registers, which is exactly the reuse pattern the roofline rewards.

**`torch.compile`** captures a PyTorch model with TorchDynamo, lowers it through AOTAutograd and Inductor, and generates fused Triton kernels for pointwise and reduction operations. It can remove Python overhead, fuse elementwise chains, and specialize shapes, but it can also hit graph breaks on unsupported dynamic Python, recompile for many distinct shapes, or fall back to eager ops for unusual control flow. Inspect generated code and recompilation counts rather than assuming speedup.

**FlashAttention** [2] is the canonical IO-aware algorithm. Standard attention computes $O = \mathrm{softmax}(Q K^\top / \sqrt{d}) V$, materializing the $N \times N$ attention matrix in HBM, which costs $O(N^2)$ memory reads and writes and breaks for long sequences. FlashAttention tiles $Q, K, V$ into blocks that fit in SRAM, computes partial softmax online using the running-max rescaling trick, accumulates outputs without ever writing the full attention matrix to HBM, and recomputes attention during the backward pass instead of storing it. The resulting FLOP count is similar or slightly higher, but HBM traffic drops from quadratic to linear in sequence length, giving large wall-clock and memory savings. **FlashAttention-2** [3] improves work partitioning across warps and SMs, reduces non-matmul FLOPs, and achieves better GPU utilization.

The online softmax rescaling is worth stating precisely. For block $j$ with scores $s_j$, maintain running maximum $m$, running denominator $\ell$, and running output accumulator $o$. Update
$$m_{\text{new}} = \max(m, \max(s_j)), \quad \ell_{\text{new}} = e^{m - m_{\text{new}}}\,\ell + \sum_t e^{s_{j,t} - m_{\text{new}}}, \quad o_{\text{new}} = e^{m - m_{\text{new}}}\,o + \sum_t e^{s_{j,t} - m_{\text{new}}} v_{j,t}.$$
Legends: $m$ is the running row maximum, $\ell$ the running normalizer, $o$ the unnormalized output accumulation, and the final output is $o/\ell$. This recurrence is exact (up to floating-point rounding), not an approximation, and it converts attention from a memory-bound kernel that materializes $N \times N$ matrices into a tiled, SRAM-resident kernel.

**FlashMLA** (introduced with DeepSeek-V2) applies the same IO-aware tiling idea to multi-head latent attention (MLA) [4]. MLA compresses key-value representations into a low-rank latent vector, drastically shrinking the KV cache compared with standard multi-head attention; the serving kernel tiles the latent projection and attention computation for high utilization on Hopper-class GPUs. Together, algorithmic KV-cache compression and low-level tiled kernels address the two sides of the inference bandwidth problem.

```python
import torch

# Roofline classification helper for a workload on a given device budget.
def roofline_class(flops: float, bytes_moved: float, peak_flops: float, peak_bw: float):
    intensity = flops / bytes_moved
    ridge = peak_flops / peak_bw
    bound = "memory-bound" if intensity < ridge else "compute-bound"
    attainable = min(peak_flops, intensity * peak_bw)
    return {
        "arithmetic_intensity_flop_per_byte": intensity,
        "ridge_point": ridge,
        "regime": bound,
        "attainable_flops_per_sec": attainable,
    }

# Example: BF16 GEMM 4096^3 vs 128^3 on a hypothetical 400 TFLOP/s, 3.35 TB/s GPU
for dim in (4096, 128):
    flops = 2 * dim**3
    bytes_moved = 2 * (3 * dim**2)          # BF16: 2 bytes/element
    info = roofline_class(flops, bytes_moved, 400e12, 3.35e12)
    print(dim, info)

# Fused residual + LayerNorm + GELU vs unfused (conceptual traffic count).
# Unfused: 3 kernels, each reads and writes [B, T, D] in FP32.
B, T, D = 8, 2048, 4096
n_elem = B * T * D
unfused_bytes = 3 * 2 * n_elem * 4        # 6 tensor passes * 4 bytes
fused_bytes = 2 * n_elem * 4              # read once, write once
print("traffic reduction factor:", unfused_bytes / fused_bytes)

# Verify FlashAttention availability and compare memory use when installed.
try:
    import torch.nn.functional as F
    q = torch.randn(1, 4, 1024, 64, device="cuda", dtype=torch.float16)
    o = F.scaled_dot_product_attention(q, q, q, is_causal=True)
    print("SDPA output shape:", tuple(o.shape))
except Exception as exc:
    print("CUDA/SDPA check skipped:", type(exc).__name__, exc)
```

The snippet prints roofline classifications showing how dimension changes the regime, quantifies the traffic reduction of fusion, and exercises PyTorch's fused scaled dot-product attention when a CUDA device is available.

> [!warning] Production / technical rigor note
> Peak FLOP/s and peak bandwidth are marketing numbers for ideal conditions; achievable tensor-core utilization on real GEMMs is often 50–80% of peak, and real HBM bandwidth is typically 70–90% of spec. Use profiler measurements (`ncu`/Nsight Compute for kernels, Nsight Systems or PyTorch profiler for timelines) rather than paper arithmetic when making optimization decisions. Also, FlashAttention's backward pass trades memory for recomputation; if you use custom attention masks or dropout, verify that the fused kernel matches the reference implementation numerically and handles causal and padding masks correctly.

## 4. GPUs as one system: NVLink, NVSwitch, InfiniBand, and NCCL collectives

Multi-GPU training relies on high-bandwidth interconnects. Within a node, NVLink and NVSwitch provide much higher bandwidth and lower latency than PCIe; across nodes, InfiniBand or RoCE fabrics carry traffic between GPUs. **GPUDirect RDMA** lets a network adapter read and write GPU memory directly without staging through host RAM, cutting latency and host CPU overhead in cross-node collectives. Topology matters: ring collectives prefer balanced rings across NVLink domains, while tree algorithms reduce latency for small messages.

**NCCL** implements collective operations such as all-reduce, all-gather, reduce-scatter, broadcast, and all-to-all, selecting ring, tree, or NVLS algorithms based on message size and topology. For a ring all-reduce of $M$ bytes across $N$ GPUs, each GPU sends and receives $2(N-1)/N \cdot M$ bytes, split into reduce-scatter and all-gather phases, so bandwidth cost is approximately $2M$ independent of $N$ once the network is saturated:
$$T_{\text{ring all-reduce}} \approx \frac{2M (N-1)}{N B_{\text{link}}}.$$
Legends: $M$ is the message size in bytes, $N$ is the number of participating GPUs, and $B_{\text{link}}$ is per-GPU bidirectional link bandwidth. Tree all-reduce reduces latency for small messages by using a logarithmic depth at the cost of more links and lower asymptotic bandwidth efficiency.

Overlapping communication with computation is essential: backpropagation can start all-reduce of gradients layer by layer as soon as each layer's gradients are ready, hiding part of the collective behind backward compute. Bucketing gradients (for example, into 25 MB buckets) balances communication efficiency and overlap granularity.

## 5. Distributed training: DP, ZeRO, TP, PP, and MoE EP

Model training memory per GPU is roughly parameters + gradients + optimizer states + activations. For a model with $P$ parameters trained in mixed precision with Adam, a common rule of thumb is $16P$ bytes plus activations: 2 bytes for FP16/BF16 weights, 2 for gradients, plus FP32 master weights (4), Adam first moment (4), and second moment (4) — in some accounting 18 bytes with FP32 weights or 16 bytes with BF16 weights plus FP32 optimizer states. Optimizer states dominate.

**Data parallelism (DP)** replicates the model on every GPU, splits each mini-batch, and all-reduces gradients. It is simple and scales well while the model and optimizer states fit in one GPU's memory. **ZeRO** [5] removes redundant state replication across data-parallel ranks:

- **ZeRO Stage 1:** shard optimizer states across ranks; each rank updates only its shard and params are all-gathered for the forward/backward.
- **ZeRO Stage 2:** shard optimizer states and gradients; gradients are reduce-scattered rather than all-reduced.
- **ZeRO Stage 3:** shard parameters, gradients, and optimizer states; parameters are all-gathered layer by layer during forward and backward, trading communication for memory.

For a model with $\Psi$ parameters and $K$ data-parallel ranks, ZeRO reduces per-device memory from roughly $16\Psi$ bytes (mixed precision Adam) to $16\Psi/K$ bytes at stage 3, apart from residual buffers and activations.

**Tensor parallelism (TP)** shards individual layers across GPUs. In Megatron-LM [6], a linear layer $Y = XW$ with $W \in \mathbb{R}^{d \times 4d}$ is split column-wise into $W_1, W_2$ on two GPUs; each computes half the output columns, and the two halves can be consumed by a row-parallel second projection with one all-reduce in the forward pass and one in the backward pass. Attention heads are partitioned naturally across ranks. TP requires fast intra-node links such as NVLink because every layer triggers communication; typical deployments keep TP degree at or below 8 within a node and use pipeline parallelism across nodes.

**Pipeline parallelism (PP)** splits layers into stages assigned to different GPUs and processes micro-batches in a pipeline. While one stage computes on micro-batch $i$, another stage can compute on micro-batch $i+1$, hiding the bubble. The pipeline bubble fraction for $m$ micro-batches and $p$ pipeline stages with synchronous scheduling is approximately $(p - 1)/(m + p - 1)$; increasing micro-batches or using interleaved 1F1B schedules reduces the bubble. PP trades latency and bubble overhead for lower communication volume than TP.

**Mixture-of-Experts (MoE)** replaces each dense feed-forward network with a set of experts and a router that sends each token to a small subset (top-$k$) of experts. **Expert parallelism (EP)** places different experts on different GPUs; tokens are routed via all-to-all communication, computed by local experts, and returned via another all-to-all. DeepSeek-V3 [7] uses a large fine-grained MoE with shared experts, auxiliary-loss-free load balancing, and FP8 training across thousands of GPUs, achieving strong efficiency at scale. MoE increases total parameters while keeping activated parameters per token modest, but introduces load-balancing challenges, all-to-all communication overhead, and routing instability.

```python
# Conceptual memory accounting for mixed-precision Adam training.
def per_gpu_bytes(num_params: int, dp_ranks: int = 1, zero_stage: int = 0,
                  bytes_param: int = 2, bytes_grad: int = 2,
                  bytes_master: int = 4, bytes_adam_m: int = 4, bytes_adam_v: int = 4):
    total = 0
    # Parameters, gradients, master weights, Adam m/v
    states = {
        "param": bytes_param,
        "grad": bytes_grad,
        "fp32_master": bytes_master,
        "adam_m": bytes_adam_m,
        "adam_v": bytes_adam_v,
    }
    for name, b in states.items():
        if zero_stage == 0 or (zero_stage == 1 and name in ("adam_m", "adam_v")):
            total += num_params * b
        elif zero_stage == 2 and name in ("grad", "adam_m", "adam_v"):
            total += num_params * b / dp_ranks
        elif zero_stage == 3 and name in ("param", "grad", "adam_m", "adam_v"):
            total += num_params * b / dp_ranks + (num_params * bytes_param / dp_ranks if name == "param" else 0)
        else:
            total += num_params * b
    return total

P = 7_000_000_000  # 7B parameters
for stage in (0, 1, 2, 3):
    gb = per_gpu_bytes(P, dp_ranks=8, zero_stage=stage) / 1e9
    print(f"ZeRO stage {stage}: {gb:.2f} GB of model states per GPU (DP=8)")
```

The accounting function is approximate (it ignores activations, buffers, and stage-3 gather peaks) but demonstrates the order-of-magnitude reduction from ZeRO: optimizer states dominate, and sharding them across data-parallel ranks is what makes trillion-parameter training feasible.

> [!question]- Think first: Why is tensor parallelism typically confined to a single node while pipeline parallelism and data parallelism cross node boundaries?
> **Solution:** Tensor parallelism communicates after every layer through all-reduces of activation tensors, so latency and bandwidth requirements are extreme; intra-node NVLink provides high bandwidth and low latency, whereas inter-node InfiniBand is slower and has higher latency. Pipeline parallelism communicates only at stage boundaries and data parallelism communicates gradients once per step (or per bucket), so their lower communication frequency tolerates inter-node links.

## 6. Inference serving: paged KV cache and disaggregated prefill–decode

Autoregressive inference has two phases with different bottlenecks. **Prefill** processes all prompt tokens in parallel, builds the KV cache, and saturates compute or bandwidth depending on prompt length; it determines time-to-first-token (TTFT). **Decode** generates one token per sequence per step, reads the KV cache and weights, and is heavily memory-bandwidth bound; it determines inter-token latency and tokens per second. Because the two phases compete for the same GPU, serving systems face a trade-off between latency and throughput.

**PagedAttention** (vLLM) [8] manages the KV cache like virtual memory: sequences are divided into blocks of tokens stored in non-contiguous physical blocks, and a block table maps logical to physical blocks. This eliminates fragmentation and over-allocation, enables prefix sharing via copy-on-write, and improves GPU memory utilization from roughly half to near full, increasing batch size and throughput. It pairs naturally with continuous batching, which admits new requests into running batches at token boundaries rather than waiting for the slowest sequence to finish.

**Disaggregated prefill–decode serving** separates prefill workers and decode workers onto different GPUs or pools, so each phase can use hardware and batch sizes suited to its bottleneck. The KV cache is transferred from prefill to decode over NVLink or RDMA, and a scheduler balances queueing delays and transfer costs. This design reduces TTFT under heavy load and lets decode workers run large, memory-bound batches without being blocked by long prefills, at the cost of a KV-cache copy and more complex orchestration.

Other serving optimizations include **speculative decoding** (a small draft model proposes tokens, the target model verifies them in one forward pass, preserving output distribution), **FP8 or INT4 quantized weights and KV caches**, **chunked prefill** to interleave long prompts with decode steps, and **continuous batching**. The common thread is that memory bandwidth and KV-cache capacity dominate decode efficiency, so reducing bytes per token and increasing useful batch size are the primary levers.

> [!warning] Production / technical rigor note
> Throughput and latency metrics must be reported together: maximizing tokens per second by increasing batch size can violate TTFT or per-token latency SLOs. Measure p50 and p99 latency at a specified request arrival distribution, report goodput (requests completing within SLO) rather than raw throughput, and hold out long prompts and long generations since they stress different phases. Also, KV-cache memory formulas assume no prefix sharing; with prefix caching, distinct sequences may share physical blocks, so capacity estimates must account for shared and copy-on-write blocks.

## 7. Comparative map, traps, and expert judgment

*Table 1: Parallelism and kernel strategies from hardware to serving.*

| Technique | What is sharded / reduced | Communication pattern | Best for | Main trade-off / failure mode |
|---|---|---|---|---|
| Kernel fusion / Triton | — (eliminates HBM round trips) | None | Elementwise chains, norms, activations | Compiler bugs, register spilling, recompilation |
| FlashAttention [2][3] | Tiles attention in SRAM | None (single GPU) | Long-context attention training/inference | Recomputation in backward; custom masks need care |
| FlashMLA [4] | Low-rank latent KV cache + tiled attention | None | Memory-efficient MLA inference | Tied to MLA architecture and kernel support |
| Data parallelism | Batch across GPUs | All-reduce gradients | Models fitting per GPU | Replicates optimizer states; gradient sync cost |
| ZeRO [5] | Optimizer/grad/param states across DP ranks | Reduce-scatter/all-gather | Large models on many GPUs | Extra communication, gather buffers, tuning stage |
| Tensor parallelism [6] | Layer matrices and attention heads | All-reduce per layer | Single node, very large layers | High communication volume; needs NVLink |
| Pipeline parallelism [6] | Layers across stages | Point-to-point stage transfers | Multi-node depth scaling | Pipeline bubble; schedule complexity |
| Expert parallelism [7] | MoE experts across GPUs | All-to-all token routing | Sparse MoE models | Load imbalance; routing instability; comm volume |
| PagedAttention [8] | KV-cache blocks | Block table indirection | High-throughput LLM serving | Kernel complexity; fragmentation across block sizes |
| Disaggregated prefill–decode | Phases on separate GPU pools | KV-cache transfer prefill → decode | Latency-sensitive serving at scale | KV transfer cost; scheduling complexity |
| Speculative decoding | Draft proposal + target verification | None extra (single node) | Low-latency single-stream decode | Acceptance rate depends on draft quality |

**Trap — optimizing FLOPs when the kernel is memory-bound.** Rewriting an elementwise or reduction-heavy kernel to "do fewer FLOPs" helps little if the bottleneck is HBM traffic. Use the roofline first and measure achieved bandwidth versus peak.

**Trap — ignoring numerical mismatch in distributed training.** Communication in BF16/FP16 can lose precision in reductions; gradient accumulation dtype, all-reduce precision, and loss scaling for FP16 matter. Keep master weights in FP32 and validate loss curves against single-GPU baselines before scaling.

**Trap — over-sharding communication.** ZeRO-3 and high TP degrees increase collective traffic; if the cluster is communication-bound, adding GPUs can slow training. Track communication versus compute time with profilers and choose sharding that matches the interconnect topology.

**Cross-domain links:** hardware, networking, storage, and goodput are surveyed in [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|AI superchips, OS, Kubernetes, and goodput]]; attention math and KV-cache mechanics are derived in [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|Coding attention mechanisms]] and [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch|Implementing GPT from scratch]]; the compute costs of reasoning inference are analyzed in [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]; and the scaling behavior of larger models and batches is discussed in [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]].

**Expert judgment.** Start every optimization with a profiler and the roofline: identify whether the kernel is memory-bound or compute-bound, then apply the corresponding lever. Use fusion and tiled kernels as the default for memory-bound pointwise and attention workloads; use quantization and KV-cache compression to reduce bytes per token in serving. For training, prefer data parallelism with ZeRO stages 1–3 when model states exceed GPU memory and interconnect is good; add tensor parallelism only within high-bandwidth NVLink domains, pipeline parallelism for multi-node depth scaling, and expert parallelism for MoE models with balanced routing. For inference, use paged KV-cache serving with continuous batching, evaluate speculative decoding when latency matters and a good draft model exists, and disaggregate prefill and decode when TTFT and decode throughput must be optimized independently.

## Active recall

### Question 1
A memory-bound kernel has arithmetic intensity 2 FLOP/byte on a GPU with peak 300 TFLOP/s and 3 TB/s bandwidth. What is the attainable performance, and what happens if you halve the bytes moved while keeping FLOPs constant?

> [!success]- Show solution
> **Answer:** Ridge point is $300\text{T}/3\text{T} = 100$ FLOP/byte. Attainable $= I \cdot B = 2 \times 3\text{ TB/s} = 6$ TFLOP/s (2% of peak). Halving bytes doubles intensity to 4 FLOP/byte, so attainable becomes 12 TFLOP/s, a 2× speedup.
>
> **Why:** In the memory-bound regime, performance scales linearly with bandwidth and inversely with bytes transferred; reducing traffic is the only lever until intensity approaches the ridge point.

### Question 2
Explain why FlashAttention is exact yet faster than standard attention, and why the backward pass recomputes attention scores.

> [!success]- Show solution
> **Answer:** Standard attention writes the $N \times N$ attention matrix to HBM and reads it back for softmax and the value product, making it memory-bandwidth bound and $O(N^2)$ in memory traffic. FlashAttention tiles $Q, K, V$ into SRAM and computes the softmax online with running-max rescaling, producing exact results while keeping the $N \times N$ matrix off HBM. Backward recomputes the attention blocks from $Q, K, V$ and the saved output/statistics rather than storing the full matrix, trading extra FLOPs for much lower memory traffic and footprint.
>
> **Why:** The algorithm changes the IO complexity, not the mathematics; on GPUs the HBM traffic dominates wall-clock time for long sequences.

### Question 3
A 70B-parameter model in mixed precision with Adam is trained with 64 GPUs. Estimate per-GPU model-state memory at ZeRO stage 0, stage 1, and stage 3 (ignore activations), assuming 16 bytes per parameter of model states.

> [!success]- Show solution
> **Answer:** Total model states $\approx 70 \times 10^9 \times 16 = 1.12$ TB. Stage 0: 1.12 TB per GPU (impossible). Stage 1 shards optimizer states (12 of 16 bytes per parameter, assuming 4 bytes weights + 4 gradients + 4 master + 8 Adam): per GPU $4 + 4 + 12/64 = 8.1875$ bytes/param $\approx 573$ GB, still too large because weights and gradients are replicated. Stage 3 shards parameters, gradients, and optimizer states, roughly $16/64 = 0.25$ bytes/param $\approx 17.5$ GB per GPU, plus buffers.
>
> **Why:** ZeRO stages progressively shard more state; only stage 3 divides all of weights, gradients, and optimizer states across data-parallel ranks, which is required for a 70B model on 64 GPUs without model parallelism.

### Question 4
Why does tensor parallelism require an all-reduce in both the forward and backward passes of a Megatron-LM MLP block, and why is it usually limited to intra-node degrees?

> [!success]- Show solution
> **Answer:** The MLP is split as column-parallel first projection followed by row-parallel second projection: each rank computes partial columns, and the row-parallel stage needs the full input, so a forward all-reduce sums partial outputs (or gathers activations depending on the exact split). Backward mirrors this with a corresponding collective for gradient contributions. Because these collectives occur several times per layer, they require the high bandwidth and low latency of NVLink within a node; inter-node links would make TP communication-bound.
>
> **Why:** Tensor parallelism partitions computation at fine granularity, so communication frequency is proportional to layer count, unlike pipeline parallelism's stage-boundary communication or DP's once-per-step gradient sync.

### Question 5
A serving system has TTFT SLO 500 ms and inter-token latency SLO 50 ms. Under heavy load, long prompts cause decode latency spikes for short chat requests. Which serving optimizations address this, and what is the cost?

> [!success]- Show solution
> **Answer:** Separate or schedule prefill and decode so long prefills do not block decode steps: chunked prefill interleaves prefill chunks with decode, and disaggregated prefill–decode runs them on separate worker pools with KV-cache transfer. PagedAttention with continuous batching improves KV memory utilization and throughput. Costs include KV-cache transfer overhead and scheduling complexity for disaggregation, and potential TTFT increase from chunking.
>
> **Why:** Prefill is compute-heavy and decode is memory-bound; co-locating them on one GPU couples their latency profiles, while disaggregation lets each phase be provisioned and batched to its own bottleneck.

## References

[1] Samuel Williams, Andrew Waterman, David Patterson (2009). *Roofline: An Insightful Visual Performance Model for Multicore Architectures.* Communications of the ACM, 52(4), 65–76. https://doi.org/10.1145/1498765.1498785 — Introduces the roofline model relating attainable performance to arithmetic intensity and memory bandwidth.

[2] Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — Introduces IO-aware tiled exact attention with online softmax.

[3] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — Improves FlashAttention parallelism and work partitioning for higher GPU utilization.

[4] DeepSeek-AI, Aixin Liu, Bei Feng et al. (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model.* arXiv:2405.04434. https://arxiv.org/abs/2405.04434 — Introduces multi-head latent attention (MLA) and efficient KV-cache compression with FlashMLA.

[5] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase, Yuxiong He (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — Introduces staged sharding of optimizer states, gradients, and parameters for data-parallel training.

[6] Mohammad Shoeybi, Mostofa Patwary, Raul Puri, Patrick LeGresley, Jared Casper, Bryan Catanzaro (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — Introduces tensor and pipeline model parallelism for Transformer training.

[7] DeepSeek-AI, Aixin Liu, Bei Feng et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — Large-scale MoE training with expert parallelism, FP8 training, and load balancing.

[8] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — Introduces paged KV-cache management for high-throughput LLM serving.

[9] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Primary textbook for GPU architecture, CUDA/Triton kernel optimization, roofline analysis, collectives, and distributed AI systems.

**Next concept:** [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability, distributions, Bayesian inference, and information theory]]
