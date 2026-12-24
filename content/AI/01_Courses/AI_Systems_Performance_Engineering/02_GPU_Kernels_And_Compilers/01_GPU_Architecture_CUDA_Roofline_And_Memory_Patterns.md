---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 6–8."
  - "Williams, S., Waterman, A., Patterson, D. (2009). Roofline: An Insightful Visual Performance Model for Multicore Architectures. Communications of the ACM 52(4), 65–76. DOI: 10.1145/1498765.1498785."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO|02 — Distributed networking, NCCL, RDMA, and storage I/O]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA, Roofline, and distributed training]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - cuda
  - gpu
  - roofline
  - memory
created: 2026-12-24
updated: 2026-12-24
---

# 01 — GPU architecture, CUDA, Roofline, and memory patterns

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]] · Theme: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering#Theme 2 — GPU kernels and compilers|Theme 2 — GPU kernels and compilers]] · Prev: [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO|02 — Distributed networking, NCCL, RDMA, and storage I/O]] · Next: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]]

> [!abstract] Abstract
> A GPU is a throughput machine whose performance is bounded by whichever of two roofs is lower: arithmetic throughput or memory bandwidth [1]. This chapter builds the execution and memory model from the ground up — streaming multiprocessors, warps, thread blocks, grids, registers, L1/shared memory, L2, and HBM3e — then applies the Roofline model of Williams, Waterman, and Patterson [2] to classify every kernel by arithmetic intensity and guide optimization [1]. It covers the concrete mechanics that determine whether a kernel approaches its roof: global-memory coalescing and sector efficiency, shared-memory tiling and bank conflicts, warp shuffle for register-level data exchange, the Tensor Memory Accelerator (TMA) for asynchronous bulk copies, and occupancy and latency hiding [1]. The chapter closes with a repeatable Nsight Compute diagnosis method that maps stall reasons to specific code changes.

**In one sentence:** A kernel runs at the minimum of the compute roof and the memory roof, and closing the gap is a matter of moving fewer bytes per FLOP, moving them coalesced into shared memory, and keeping enough warps ready to hide unavoidable latency.

**If you remember only one thing:** Compute arithmetic intensity first; if the kernel sits left of the Roofline ridge point, no amount of arithmetic tuning will help until its memory traffic is reduced.

## Start here: new to GPU kernels?

> [!info] New to CUDA and GPU architecture?
> Think of a GPU as a large warehouse with many identical packing stations (SMs). Work arrives in boxes of 32 items (warps), and each station has a small workbench (shared memory) and a few hand slots (registers) plus a conveyor to a giant central store (HBM). A team of 32 workers fetching items from the central store is fast only when they grab 32 neighboring items in one trip (coalescing); if each wanders to a different aisle, the trip count explodes. The Roofline is just a chart showing how many items each worker can pack per trip versus how fast the conveyor moves.

## 1. The SIMT execution model and the SM

NVIDIA GPUs execute in single-instruction, multiple-thread (SIMT) style. Threads are grouped into warps of 32 threads; warps are grouped into thread blocks; thread blocks are grouped into a grid. A thread block is scheduled onto one streaming multiprocessor (SM), and all warps of a block share that SM's resources.

Inside a Blackwell-class SM, four warp schedulers each issue one warp instruction per cycle, with dual-issue capable of pairing one arithmetic and one memory instruction from the same warp [1]. The SM can track up to 64 warps (2,048 threads) concurrently, holds 64K 32-bit registers (256 KB), and a combined 256 KB L1/shared memory of which up to 227 KB is usable as shared memory per block [1]. The register file and shared memory are partitioned among resident warps, so high per-thread register use or large shared-memory tiles reduce the number of resident warps.

Occupancy is the ratio of active resident warps to the hardware maximum:

$$\text{Occupancy} = \frac{\min\!\left(\left\lfloor \frac{R_{\text{SM}}}{R_{\text{thread}}\cdot 32} \right\rfloor, \left\lfloor \frac{M_{\text{SM}}}{M_{\text{block}}} \right\rfloor N_{\text{warps/block}}, \frac{W_{\max}}{1}\right)}{W_{\max}}$$

where $R_{\text{SM}}$ is registers per SM, $R_{\text{thread}}$ registers allocated per thread (rounded to allocation granularity), $M_{\text{SM}}$ shared memory per SM, $M_{\text{block}}$ shared memory per block, $N_{\text{warps/block}}$ warps per block, and $W_{\max}$ the maximum warps per SM (64 on Blackwell). Occupancy matters because memory latency is hundreds of cycles; with too few eligible warps, the SM stalls.

```mermaid
flowchart TB
    GRID["Grid of thread blocks"] --> SM["SM 0 .. SM k"]
    SM --> WS["4 warp schedulers"]
    WS --> W["Warps: 32 threads each (up to 64 warps/SM)"]
    W --> REG["Register file 256 KB/SM"]
    W --> SMEM["Shared memory / L1 up to 227 KB usable"]
    SMEM --> L2["L2 cache (shared, large, e.g. ~126 MB on multi-die Blackwell)"]
    L2 --> HBM["HBM3e ~8 TB/s per GPU"]
    HBM --> TMA["TMA async copy engine"]
    TMA --> SMEM
```

*Figure 1: The CUDA execution and memory hierarchy. Warps issue through four schedulers, operands live in registers or shared memory/L1, misses travel to L2 and HBM, and TMA can move bulk tiles asynchronously from global memory into shared memory [1].*

## 2. Warp efficiency and latency hiding

Warp efficiency is the fraction of lanes in a warp doing useful work on an instruction. Divergence occurs when threads of the same warp take different branches of an `if` or loop; the hardware serializes the paths, so a warp of 32 threads with two divergent branches executes twice the instructions at half efficiency. Common causes are data-dependent conditionals, misaligned edges without masking logic, and irregular indexing.

Latency hiding works through two mechanisms: thread-level parallelism (many warps per SM, i.e., occupancy) and instruction-level parallelism (independent instructions in the same thread, e.g., unrolled loops, multiple accumulators). The Little's Law relation ties them together: to keep an execution pipeline busy at latency $L$ and throughput $R$, the SM needs about $R \times L$ independent work items in flight. For memory, if each warp can have multiple outstanding loads (with enough registers and no dependencies), fewer warps are needed.

A practical balance is to target enough occupancy to hide HBM latency without chasing 100%: some kernels (e.g., dual-accumulator GEMM) run best at moderate occupancy with high ILP, while pure streaming copy kernels benefit from higher occupancy.

> [!note] Formal definition
> **Arithmetic intensity** $I$ of a kernel is the ratio of floating-point operations performed to bytes transferred from global memory (HBM):
> $$I = \frac{F}{B} \quad \text{[FLOP/byte]}$$
> where $F$ is the number of FLOPs executed and $B$ is the bytes read from plus written to HBM (some analyses count only reads, or count DRAM traffic including cache misses; state which convention is used).

## 3. The Roofline model

Williams, Waterman, and Patterson introduced the Roofline model as an insightful visual performance model for multicore architectures [2]. Plot achievable performance (FLOP/s) on the vertical axis against arithmetic intensity (FLOP/byte) on a horizontal logarithmic axis. Two hardware ceilings bound every kernel: a horizontal compute roof at peak FLOP/s $\pi_{\text{peak}}$ (for the relevant instruction mix, e.g., FP32 or Tensor Core BF16), and a diagonal memory roof given by $\beta \cdot I$ where $\beta$ is peak HBM bandwidth. The model is:

$$P(I) \le \min\left(\pi_{\text{peak}},\; \beta \cdot I\right)$$

where $P$ is achievable FLOP/s, $\pi_{\text{peak}}$ is the peak compute throughput of the selected pipeline, $\beta$ is peak memory bandwidth in bytes/s, and $I$ is arithmetic intensity in FLOP/byte. The intersection is the ridge point:

$$I^\star = \frac{\pi_{\text{peak}}}{\beta}$$

For $I < I^\star$ the kernel is memory-bound; for $I > I^\star$ it is compute-bound. On an H100-class GPU with, say, ~67 TFLOP/s FP32 (or ~990 TFLOP/s BF16 Tensor Core) and ~3.35 TB/s HBM, the FP32 ridge point is about 20 FLOP/byte and the BF16 Tensor Core ridge point is about 295 FLOP/byte [2]. That difference is why Tensor Core kernels must reuse data aggressively in shared memory or registers: the compute roof moved up 15× while bandwidth did not.

```python
"""Roofline calculator: ridge point, classification, and runtime bound."""
import numpy as np

class Roofline:
    def __init__(self, peak_flops, peak_bandwidth_gbs):
        self.peak_flops = peak_flops                  # FLOP/s
        self.peak_bw = peak_bandwidth_gbs * 1e9       # bytes/s
        self.ridge = peak_flops / self.peak_bw        # FLOP/byte

    def bound(self, total_flops, total_bytes):
        intensity = total_flops / total_bytes
        compute_time = total_flops / self.peak_flops
        memory_time = total_bytes / self.peak_bw
        bound = "compute" if compute_time >= memory_time else "memory"
        return {
            "intensity": intensity,
            "attainable_tflops": min(self.peak_flops, self.peak_bw * intensity) / 1e12,
            "min_time_s": max(compute_time, memory_time),
            "bound": bound,
        }

# Example: Blackwell-class BF16 Tensor Core roof, HBM3e ~8 TB/s
rf = Roofline(peak_flops=2250e12, peak_bandwidth_gbs=8000)
print("ridge point (FLOP/byte):", round(rf.ridge, 1))
print(rf.bound(total_flops=2 * 8192**3, total_bytes=3 * 8192**2 * 2))  # GEMM
```

For an $M \times N \times K$ GEMM in FP16 with $2MNK$ FLOPs and $2(MK + KN + MN)$ bytes (assuming ideal caching of operands once), square $8192^3$ has $I \approx \frac{2\cdot8192^3}{3\cdot8192^2\cdot2} \approx 2733$ FLOP/byte, far above the ridge point: a well-implemented GEMM is compute-bound and must use Tensor Cores to approach peak. Conversely, elementwise operations like `y = softmax(x) * 2 + 1` with three passes have $I \approx O(1)$: memory-bound, so fusion (Theme 2 Ch. 02) is the only high-leverage fix.

> [!question]- Think first: A kernel measured at 12% of Tensor Core peak transfers 40 GB from HBM in 20 ms. The GPU's HBM bandwidth is 3.0 TB/s. Is it memory-bound or compute-bound? What is the maximum achievable performance if its FLOP count is $1.2 \times 10^{12}$?
> **Solution:** Measured bandwidth is $40\text{ GB}/0.02\text{ s} = 2000$ GB/s, about 67% of peak HBM. Compute time at 12% of Tensor Core peak depends on peak; take peak 1000 TFLOP/s → achieved 120 TFLOP/s, compute time $1.2\text{e}12/120\text{e}12 = 10$ ms < 20 ms memory time. Arithmetic intensity $I = 1.2\text{e}12 / 40\text{e}9 = 30$ FLOP/byte. Memory roof time is $40\text{e}9 / 3\text{e}12 = 13.3$ ms, so at best the kernel can reach 90 TFLOP/s, still memory-bound (ridge point ~333 FLOP/byte). Conclusion: optimize memory traffic, not instruction mix.

## 4. Global memory coalescing

Global memory is accessed in 32-byte sectors grouped into 128-byte cache lines. A warp's load/store is coalesced when the 32 threads access contiguous, naturally aligned addresses that map to the minimum number of sectors; otherwise the memory controller issues more transactions than necessary and wastes bandwidth [1]. On Blackwell with up to 8 TB/s HBM per GPU, uncoalesced access leaves most of this bandwidth unused [1].

For an `float` (4-byte) array of 32 lanes accessing consecutive addresses starting at a 128-byte-aligned base, the warp requests $32 \times 4 = 128$ bytes = 4 sectors = 1 cache line: ideal. If the base is offset by 4 bytes, the request spans two 128-byte lines and fetches 5 sectors (160 bytes) for 128 useful bytes, a 25% waste [1]. If each lane accesses stride 32 floats (128 bytes apart), the warp touches 32 different cache lines, fetching up to 32 sectors for 128 useful bytes — an 8× waste.

Nsight Compute's Memory Workload Analysis reports Global Memory Load Efficiency, DRAM sectors read, and average sectors per request; an average above 4.0 sectors per 32-thread request signals uncoalesced access [1]. Strided or AoS (array-of-structures) layouts are the usual culprits; switching to SoA (structure-of-arrays) or transposing so the contiguous dimension is indexed by `threadIdx.x` fixes them.

Example: AoS versus SoA for RGB pixels.

```cpp
// BAD: each thread reads 3 floats at stride 3; adjacent threads are 12 bytes apart (still
// within ~3 cache lines for 32 threads if AoS, but each load's 4-byte requests interleave).
struct Pixel { float r, g, b; };
__global__ void shift_bad(Pixel* p, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) { p[i].r += 0.1f; }   // stride-12B access pattern, 3x transactions per field
}
// GOOD: structure-of-arrays; thread i accesses contiguous float for each channel.
__global__ void shift_good(float* r, float* g, float* b, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) { r[i] += 0.1f; }
}
```

## 5. Shared-memory tiling and bank conflicts

Shared memory is low-latency, software-managed SRAM on the SM. Its classic use is tiling: load a tile of global data cooperatively into shared memory once, then reuse it many times across threads, turning repeated global accesses into on-chip accesses. For a matrix transpose or a GEMM tile, each block loads an $T \times T$ tile, synchronizes with `__syncthreads()`, and computes from shared memory. This raises arithmetic intensity by a factor equal to the reuse factor of the tile.

Shared memory is divided into 32 banks (typically 4 bytes wide). If two threads of the same warp access different addresses in the same bank, the accesses serialize: an $N$-way bank conflict. Accessing a $32\times 32$ `float` tile column-wise (column `tx`, row fixed across lanes) causes all 32 lanes to hit the same bank if the stride is 32 words: a 32-way conflict. Padding the shared-memory array to $32 \times 33$ shifts successive rows by one bank, eliminating the conflict because lane `i` then accesses bank `(i*33 + c) mod 32 = (i + c) mod 32`, all distinct.

```cpp
#define TILE 32
// Transpose in[rows][cols] -> out[cols][rows] using padded shared tile.
__global__ void transpose(const float* in, float* out, int rows, int cols) {
    __shared__ float tile[TILE][TILE + 1];   // +1 padding avoids bank conflicts
    int x = blockIdx.x * TILE + threadIdx.x;
    int y = blockIdx.y * TILE + threadIdx.y;
    if (x < cols && y < rows) tile[threadIdx.y][threadIdx.x] = in[y * cols + x];
    __syncthreads();
    int xo = blockIdx.y * TILE + threadIdx.x;   // transposed output coordinates
    int yo = blockIdx.x * TILE + threadIdx.y;
    if (xo < rows && yo < cols) out[yo * rows + xo] = tile[threadIdx.x][threadIdx.y];
}
```

The conflict degree for a column access of a $T\times T$ tile is $T / \gcd(T, 32)$, because addresses step by $T$ banks and the bank cycle length is $32 / \gcd(T,32)$. For $T=32$ it is 32; for $T=33$ it is 1. Broadcasting (all lanes reading the exact same address) is conflict-free.

> [!question]- Think first: A warp loads a $32\times32$ float tile row-wise into shared memory and then reads it column-wise. Which phase has bank conflicts, and how does changing the tile to $32\times33$ affect coalescing of the global loads?
> **Solution:** Row-wise reads of the padded tile are conflict-free (consecutive banks), and column-wise reads after padding hit banks $(i\cdot 33 + c)\bmod 32 = (i+c)\bmod 32$, all distinct — no conflicts. Global coalescing is unchanged because the global row index is still contiguous along `threadIdx.x`; only the shared-memory stride changes. If instead you transposed the tile layout in shared memory without padding, you would trade bank conflicts for a different stride.

## 6. Warp shuffle, reductions, and atomics

Warp shuffle instructions (`__shfl_down_sync`, `__shfl_xor_sync`, `__shfl_sync`) exchange register values between lanes of a warp without going through shared memory. A warp-wide reduction using shuffles takes five steps ($\log_2 32$): lanes exchange values at offsets 16, 8, 4, 2, 1, accumulating in registers. This is faster and uses less shared memory than a tree in shared memory, but it only works within a warp; block-wide reductions need one shared-memory exchange per warp.

```cpp
__device__ __forceinline__ float warp_reduce_sum(float val) {
    for (int offset = 16; offset > 0; offset >>= 1)
        val += __shfl_down_sync(0xffffffffu, val, offset);
    return val;
}
```

For cross-block accumulation, global atomics on `float` are serviced in L2 and serialize under contention. `atomicAdd` on a single accumulator from thousands of blocks becomes a hotspot; better to reduce per block into a partial-sum array and run a second small kernel, or to use warp/block aggregation before a single atomic per block [1].

## 7. TMA, asynchronous copies, and pipelining

The Tensor Memory Accelerator (TMA) is a dedicated asynchronous engine, introduced with Hopper and present on Blackwell, that copies multidimensional tiles between global memory and shared memory with a single thread issuing the descriptor. It frees threads from address calculation, supports swizzled layouts and multicast to multiple CTAs, and allows the copy to be overlapped with computation through barriers [1]. TMA is the hardware foundation for double-buffered pipelines and warp-specialized loaders, which are developed further with intra-kernel pipelining and thread-block clusters in Chapter 10 [1].

The programming pattern is: allocate two shared-memory buffers, issue TMA load for tile $k+1$ while computing tile $k$, wait on an mbarrier, swap buffers. This hides global-load latency behind Tensor Core math without consuming warp issue slots for loads.

## 8. Diagnosing stalls with Nsight Systems and Nsight Compute

Nsight Systems gives a timeline view of CPU, GPU kernels, memory copies, and gaps; use it to find whether the bottleneck is outside the kernel (data loading, launch gaps, host synchronization) or inside it. Nsight Compute gives per-kernel hardware counters: achieved occupancy, issue slots, memory throughput, L2 hit rate, sectors per request, and warp stall reasons [1].

A repeatable diagnosis loop:

1. Run Nsight Systems; confirm the kernel occupies the expected fraction of GPU time and that there is no idle gap from host or cross-stream waits.
2. Run Nsight Compute Roofline Analysis; determine whether the kernel is memory-bound or compute-bound and how far it is from its roof.
3. If memory-bound: check Global Memory Load Efficiency and sectors per request for coalescing; check DRAM traffic versus minimum algorithmic bytes for cache thrashing or redundant loads; check shared-memory bank conflicts and `l1tex__data_bank_conflicts` metrics.
4. If compute-bound: check Tensor Core pipe utilization, warp issue efficiency, instruction mix, register spills (`local memory` traffic), and stall reasons such as `long_scoreboard` (waiting on global memory), `short_scoreboard` (waiting on shared memory), `wait` (fixed-latency dependency), `math_pipe_throttle` (the target pipe is saturated), and `not_selected` (too many eligible warps competing — fine).
5. Fix the dominant stall reason and re-profile; change one variable at a time.

Typical stall-to-fix mapping:

| Stall reason / metric | Likely cause | Primary fix |
| --- | --- | --- |
| `long_scoreboard` high, low DRAM throughput | Uncoalesced loads or insufficient memory-level parallelism | Coalesce/vectorize loads, tile into shared memory, raise occupancy or ILP |
| `short_scoreboard` high | Shared-memory bank conflicts or dependency chains | Pad shared arrays, restructure access, use shuffle |
| `wait` high | Fixed-latency instruction dependencies | Unroll loops, multiple accumulators, increase occupancy |
| `math_pipe_throttle` | Target pipe saturated (e.g., FP32, SFU) | Reduce redundant math, use faster precision or different instruction |
| Low occupancy, high register use | Register spills or large per-thread state | Limit registers (`__launch_bounds__`), shrink tiles, move data to shared memory |
| High sectors per request (>4) | Strided/AoS access | SoA layout, transpose, align base pointers to 128 B |
| High shared-memory traffic | Recomputing instead of caching or vice versa | Re-tune tile size to balance L1/shared split |

*Table 1: Mapping Nsight Compute observations to concrete kernel changes [1].*

> [!warning] Production / technical rigor note
> Peak FLOP numbers in datasheets often refer to dense Tensor Core operations with sparsity or specific precision disabled/enabled. Mixed workloads may never reach the headline roof. Always compute the Roofline with the peak for the instruction mix your kernel actually executes (FP32 CUDA cores versus BF16 Tensor Cores) and the measured achievable HBM bandwidth, not the marketing maximum.

## 9. Bad versus good: a simple reduction kernel

**Bad:** Each block atomically adds its partial sum to a single global scalar on every element, threads loop with stride 1 per thread causing warp divergence at the tail, and the array is of a struct with padding. The kernel is latency-bound on atomics and memory throughput is below 20% of peak.

**Good:** Each thread loads multiple contiguous elements (vectorized `float4` loads), accumulates in registers, reduces within warp via shuffle, reduces across warps in shared memory, and issues one atomic per block. The kernel reaches >85% of HBM bandwidth, and profiling shows DRAM throughput near peak with low stall on atomics.

## Key takeaways

- The SIMT model executes warps of 32 threads on SMs with up to 64 resident warps, 256 KB registers, and up to 227 KB usable shared memory per block on Blackwell-class hardware [1].
- Occupancy is set by the minimum of register, shared-memory, and warp-slot limits; it is a latency-hiding tool, not an end in itself.
- The Roofline model bounds performance by $\min(\pi_{\text{peak}}, \beta I)$ with ridge point $I^\star = \pi_{\text{peak}}/\beta$ [2].
- Tensor Core precision raises the compute roof dramatically, increasing the ridge point and demanding stronger data reuse to remain compute-bound.
- Coalesced global access touches the minimum 32-byte sectors; misaligned accesses waste bandwidth and strided access wastes up to 8× [1].
- Shared-memory tiling raises arithmetic intensity; padding avoids bank conflicts such as the 32-way conflict on column-wise access to a $32\times32$ tile.
- Warp shuffle performs register-level reductions in $\log_2 32 = 5$ steps; atomics should be aggregated per block to avoid L2 contention.
- TMA asynchronously bulk-copies multidimensional tiles to shared memory, enabling pipelining without consuming warp issue slots [1].
- Nsight Systems finds where time goes; Nsight Compute stall reasons and Roofline data tell you why the kernel is slow and which line to change [1].

## Chapter exam

Pass bar: solve at least 5 of 6 with notes and AI closed. Study plan: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]].

### Question 1

A GPU has peak BF16 Tensor Core throughput of 1,000 TFLOP/s and HBM bandwidth of 3.2 TB/s. Compute the ridge point. Classify a kernel with arithmetic intensity 80 FLOP/byte; then compute its maximum attainable TFLOP/s and its minimum runtime if it performs $5 \times 10^{12}$ FLOPs.

> [!success]- Show solution
> **Answer:** $I^\star = 1000\times10^{12} / 3.2\times10^{12} = 312.5$ FLOP/byte. At $I=80 < 312.5$, the kernel is memory-bound. Attainable $= \beta I = 3.2\times10^{12} \times 80 = 256$ TFLOP/s. Minimum runtime $= 5\times10^{12} / 256\times10^{12} = 19.5$ ms (versus compute-only $5$ ms).
>
> **Why:** Below the ridge point the diagonal roof binds; attainable throughput is bandwidth times intensity, not peak compute.

### Question 2

A warp loads 32 `float` values from an array whose base address is offset by 16 bytes from a 128-byte boundary. Assuming the offsets within the warp are consecutive, how many 32-byte sectors are fetched, and what is the memory efficiency relative to the 128 bytes requested? Compare with a 128-byte-aligned base.

> [!success]- Show solution
> **Answer:** Consecutive 128 bytes starting 16 bytes into a 128-byte line span bytes [16, 144) — it touches the 4 sectors of the first line plus the first sector of the next line: 5 sectors = 160 bytes. Efficiency $= 128/160 = 80\%$. If aligned, it touches exactly 4 sectors = 128 bytes, 100% efficiency. Offset by 4 bytes would still touch 5 sectors; some offsets up to 8 sectors depending on start.
>
> **Why:** Coalescing works at 32-byte sector granularity; misalignment adds at least one extra sector per warp request and burns bandwidth on unused bytes.

### Question 3

A kernel transposes a matrix using a $32\times32$ shared-memory tile of `float` without padding. Explain how the column-wise read produces a bank conflict, compute the conflict degree, and give two fixes with their trade-offs.

> [!success]- Show solution
> **Answer:** Column access reads elements at addresses `row*32 + col`; as row varies across lanes, the bank index `(row*32 + col) mod 32 = col`, so all 32 lanes hit the same bank → 32-way conflict. Fix 1: pad to $32\times33$, giving bank index `(row*33 + col) mod 32 = (row + col) mod 32`, distinct for all 32 lanes; cost is slight extra shared memory and address arithmetic. Fix 2: swizzle the tile indexing (e.g., XOR row with column bits), conflict-free with no extra memory but more complex indexing. Reading rows then writing columns with the padded layout also keeps global stores coalesced.
>
> **Why:** Bank conflicts serialize shared-memory access; padding changes the stride from a multiple of 32 to coprime with 32.

### Question 4

A GEMM kernel reaches 60% of peak FP32 FLOPs at 18% occupancy, with Nsight Compute showing high `wait` stalls and no DRAM bottleneck. Suggest two changes and explain why each should help.

> [!success]- Show solution
> **Answer:** High `wait` stalls indicate fixed-latency arithmetic dependency chains; low occupancy means not enough warps to hide them. Changes: (1) increase instruction-level parallelism by unrolling the inner loop and using multiple independent accumulators so the scheduler has independent FMAs to issue; (2) slightly reduce per-thread register use or block size to raise occupancy (more warps per SM), or use shared-memory tiling with double buffering so memory loads overlap math. Either adds independent in-flight work per cycle.
>
> **Why:** Latency hiding needs enough independent work in flight; ILP and TLP are substitutes at the margins, and `wait` stalls respond to both.

### Question 5

Why is an elementwise chain `y = softmax(x, dim=-1) * 2 + 1` in eager PyTorch memory-bound, and what is its approximate arithmetic intensity versus a matrix multiply? What transformation fixes it?

> [!success]- Show solution
> **Answer:** Each elementwise op reads and writes the full tensor to/from HBM; the FLOPs per element are a handful (softmax includes exp, max, sum ~ O(10) FLOPs; scale/add ~2 FLOPs) while bytes moved are at least several 4-byte reads and writes per pass across multiple kernels. Arithmetic intensity is $O(1)$ FLOP/byte, far below a GEMM's $O(\text{tile reuse}) \sim 10^2$–$10^3$ FLOP/byte. Fix: fuse the operations into a single kernel (custom CUDA/Triton or `torch.compile`/TorchInductor) so intermediate tensors stay in registers/shared memory and HBM traffic drops from multiple passes to one read and one write.
>
> **Why:** Elementwise ops have no data reuse; only fusion eliminates intermediate DRAM round-trips.

### Question 6

You observe 200 GB/s effective DRAM throughput on a kernel that should stream 800 GB/s on an HBM3e GPU, with `long_scoreboard` stalls and average sectors per request = 8. Diagnose the likely bug and the fix, and mention one additional check if the fix does not help.

> [!success]- Show solution
> **Answer:** Sectors per request of 8 (versus the ideal 4 for 128-byte coalesced 32-bit loads) shows uncoalesced/strided global access. Likely the thread indexing has `threadIdx.x` multiplied by a stride larger than one, or data is AoS with per-thread stride 8 words, or the array is misaligned so each warp spans multiple cache lines. Fix: transpose/SoA the data so adjacent threads read adjacent elements, align base pointer to 128 bytes, and vectorize loads (`float4`). If still slow, check occupancy and memory-level parallelism (too few warps to issue enough outstanding loads), and check L2 hit rate and whether the kernel actually transfers redundant bytes.
>
> **Why:** `long_scoreboard` alone only says "waiting on global memory"; sectors-per-request distinguishes inefficient transactions from insufficient parallelism.

## References

[1] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Chapters 6–8 (GPU architecture and occupancy, memory access patterns, warp efficiency and ILP) — primary source for this chapter.

[2] Samuel Williams, Andrew Waterman, David Patterson (2009). *Roofline: An Insightful Visual Performance Model for Multicore Architectures.* Communications of the ACM, 52(4), 65–76. DOI: 10.1145/1498765.1498785. https://doi.org/10.1145/1498765.1498785 — defines the Roofline model, arithmetic intensity, and ridge point used throughout this chapter.

**Next chapter:** Continue to [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]].
