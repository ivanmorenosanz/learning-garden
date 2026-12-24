---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 10–11 (CUDA Graphs expanded in chapter 12)."
  - "Dao, T. (2023). FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning. arXiv:2307.08691."
  - "Williams, S., Waterman, A., Patterson, D. (2009). Roofline: An Insightful Visual Performance Model for Multicore Architectures. Communications of the ACM 52(4), 65–76."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP|04 — Distributed training, 3D/5D parallelism, and FSDP]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA, Roofline, and distributed training]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - cuda
  - warp-specialization
  - tma
  - cuda-graphs
  - persistent-kernels
  - thread-block-clusters
  - cuda-streams
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Intra-kernel pipelining, warp specialization, and CUDA Graphs

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]] · Theme: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering#Theme 2 — GPU kernels and compilers|Theme 2 — GPU kernels and compilers]] · Prev: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]] · Next: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP|04 — Distributed training, 3D/5D parallelism, and FSDP]]

> [!abstract] Abstract
> After a kernel's memory access and occupancy are tuned, remaining stalls come from failing to overlap data movement with compute, from lock-step barriers that force every warp to wait, and from host-side launch overhead across long sequences of small kernels [1]. This chapter develops intra-kernel software pipelining with the CUDA Pipeline API, producer–consumer warp specialization with TMA and Tensor Cores, cooperative groups, persistent megakernels, and thread block clusters with distributed shared memory (DSMEM) and TMA multicast [1]. It then establishes inter-kernel pipelining with CUDA streams, events, pinned memory, and the stream-ordered allocator, and closes with CUDA Graphs, which collapse an iteration of kernels and copies into one replayable launch [1]. Worked timing models and runnable PyTorch/CUDA snippets show how each mechanism trades coordination complexity for measurable overlap.

**In one sentence:** Modern GPU throughput comes from keeping every engine busy at once — pipelining loads and compute inside a kernel, specializing warps by role, sharing SRAM across clustered CTAs, and replaying whole kernel graphs with minimal host involvement.

**If you remember only one thing:** A pipeline's steady-state rate is set by its slowest stage, not by the sum of its stages; warp specialization and CUDA Graphs are two ways to remove the serialization points — block-wide barriers and host launches — that keep the slowest stage from overlapping with everything else.

> [!info] New to GPU pipelining?
> Think of a bakery with one oven and one prep table. If the same baker kneads dough, waits for it to bake, then ices it, the oven sits idle while the baker preps and the baker sits idle while the oven bakes. Double buffering lets the baker slide the next tray in while the previous one cools. Warp specialization assigns one worker to load trays, one to bake, and one to ice, communicating through a small handoff shelf. A CUDA Graph is the head baker handing the whole shift schedule to the kitchen once (one instruction) instead of shouting each tray's next step across the room dozens of times per second.

```mermaid
flowchart LR
    subgraph Host["Host CPU"]
        H["Launch stream / capture CUDA Graph"]
    end
    subgraph Intra["Inside one kernel: warp-specialized persistent CTA"]
        L["Loader warp: TMA async copy into stage buffers"]
        C["Compute warps: Tensor Core MMA"]
        S["Storer warp: epilogue writes"]
        L -->|"mbarrier arrive/wait"| C
        C -->|"stage release"| L
        C -->|"result tile"| S
    end
    subgraph Inter["Across kernels: CUDA streams and events"]
        K1["Kernel A on stream 1"]
        K2["Kernel B on stream 2"]
        E["cudaEvent record / wait"]
        K1 --> E --> K2
    end
    subgraph Cluster["Thread block cluster on one GPC"]
        B0["CTA 0 shared memory"]
        B1["CTA 1 shared memory"]
        B0 <-->|"DSMEM read/write/atomics"| B1
        T["TMA multicast: one L2 read delivers to both CTAs"]
    end
    H --> Intra
    H --> Inter
    Intra -.-> Cluster
```

*Figure 1: The four overlap layers covered in this chapter. Intra-kernel pipelines overlap load and compute inside a block; warp specialization assigns loader, compute, and storer roles; streams and events overlap independent kernels and copies; thread block clusters extend shared memory across nearby CTAs on the same GPU processing cluster (GPC) [1].*

## 1. Intra-kernel pipelining and double buffering

**Intra-kernel pipelining** overlaps memory operations and computation inside a single kernel execution by staging tiles through a circular buffer of shared-memory stages [1]. In the classic double-buffered (two-stage) design, all threads cooperate uniformly: while stage 0 is consumed by compute warps, asynchronous copies prefetch the next tile into stage 1 using `cuda::memcpy_async`, TMA, or `cp.async`. The CUDA Pipeline API (`cuda::pipeline`) encodes this as `producer_acquire`, copy-commit, `consumer_wait`, and `consumer_release` operations scoped to a thread block, avoiding ad-hoc `__syncthreads()` around every transfer [1].

For a pipeline with $K$ stages whose per-tile stage latencies are $t_{\text{load}}$, $t_{\text{compute}}$, and $t_{\text{store}}$, the steady-state time per tile is bounded below by the slowest stage:

$$T_{\text{tile}}^{\text{pipe}} = \max\left(t_{\text{load}}, t_{\text{compute}}, t_{\text{store}}\right), \qquad T_{\text{tile}}^{\text{serial}} = t_{\text{load}} + t_{\text{compute}} + t_{\text{store}}$$

where $t_{\text{load}}$ is the time to move one tile from HBM/L2 into a stage buffer, $t_{\text{compute}}$ is the time to execute the tile's math on that stage, and $t_{\text{store}}$ is the time to write the result out. The ideal speedup approaches the ratio $T_{\text{tile}}^{\text{serial}} / \max_i t_i$, bounded by the number of stages needed to cover the longest latency: to hide a global-memory latency $L$ when compute per tile is $t_{\text{compute}}$, the pipeline needs at least $K \ge \lceil 1 + L / t_{\text{compute}} \rceil$ in-flight stages or warps. Increasing stages consumes shared memory, which reduces the number of resident CTAs per SM; the pipeline depth must be balanced against occupancy [1].

```cuda
// Conceptual two-stage cooperative pipeline (CUDA C++, requires sm_80+).
#include <cuda/pipeline>
#include <cooperative_groups.h>
namespace cg = cooperative_groups;

__global__ void gemm_double_buffered(const float* A, const float* B, float* C,
                                     int M, int N, int K, int TILE) {
  extern __shared__ float smem[];               // two stages: 2 * TILE * TILE
  cg::thread_block block = cg::this_thread_block();
  cuda::pipeline<cuda::thread_scope_block> pipe = cuda::make_pipeline(block);
  auto stage = pipe.producer_acquire();
  cuda::memcpy_async(block, smem, A, sizeof(float) * TILE * TILE, stage);
  pipe.producer_commit(stage);

  for (int tile = 0; tile < K / TILE; ++tile) {
    // Prefetch tile + 1 before waiting on the current tile.
    if (tile + 1 < K / TILE) {
      auto next = pipe.producer_acquire();
      cuda::memcpy_async(block, smem + ((tile + 1) & 1) * TILE * TILE,
                         A + (tile + 1) * TILE, sizeof(float) * TILE * TILE, next);
      pipe.producer_commit(next);
    }
    pipe.consumer_wait();
    // Compute on smem[(tile & 1) * TILE * TILE] using Tensor Core / FMA loop.
    pipe.consumer_release();
  }
}
```

The code is conceptual rather than a complete GEMM: it isolates the producer/commit/consumer/release handshake so the circular stage indexing remains visible. The key correctness rule is that producer and consumer must order their acquire/commit/wait/release calls collectively across all participating threads, even when the actual copy is issued by a single warp [1].

> [!question]- Think first: A two-stage pipeline loads a tile in 8 µs and computes it in 5 µs. What is the steady-state time per tile, and what changes if you add a third stage but shared memory halves occupancy from four CTAs per SM to two?
> **Solution:** The slowest stage is the 8 µs load, so steady-state time per tile is 8 µs, not 13 µs; the pipeline hides the 5 µs compute completely but cannot go below the load bound. Adding a third stage does not reduce the 8 µs HBM/L2 transfer time — it only adds buffering to tolerate latency jitter — while halving occupancy reduces the number of independent warps available to hide latency when the load is not perfectly pipelined. Pipeline depth should be increased only when the latency–throughput product justifies the shared-memory cost.

## 2. Warp specialization and the producer–consumer model

Warp specialization extends double buffering by assigning distinct roles to distinct warps: **producer** or memory warps issue asynchronous TMA copies, **compute** warps consume staged tiles on Tensor Cores, and optionally **storer** warps drain epilogues to global memory [1]. This works because different engines — TMA DMA units and Tensor Cores — execute concurrently when different warps issue their instructions continuously, instead of a single warp alternating load issue and math issue through block-wide barriers. A three-role pipeline (loader, compute, storer) removes the implicit full-block wait of double buffering and lets each role run its own instruction stream [1].

Fregly reports a tiled GEMM progression on an H100-class workload: a naive tiled kernel takes 41.3 ms, a two-stage double-buffered pipeline takes 20.5 ms (about 2.01× faster), and the three-role warp-specialized kernel takes 18.4 ms (a further 10.2% over two-stage) [1]. L2 load throughput rises from 80 GB/s to 155 GB/s and then 165 GB/s, instruction count falls from 1.7 billion to 1.05 billion and then about 1.00 billion, and average SM utilization moves from about 92% to 96% [1]. In the ping-pong variant used by CUTLASS, two consumer warp groups alternate between compute and storer roles so the epilogue of one MMA overlaps with the mainloop of the next [1]. FlashAttention-2's work partitioning and warp-level scheduling similarly keep Tensor Cores and softmax units busy with lower overhead [2].

```cuda
// Conceptual warp-specialized three-role kernel skeleton.
#include <cuda/pipeline>
#include <cooperative_groups.h>

__global__ void warp_specialized_kernel(const float* in, float* out, int tiles) {
  int warp = threadIdx.x / 32;
  // Warp 0: TMA loader. Warps 1..2: compute. Warp 3: storer.
  if (warp == 0) {
    for (int t = 0; t < tiles; ++t) {
      // tma_load_2d(smem_stage[t % STAGES], in + tile_offset(t));
      // mbarrier_arrive_expect_tx(&bar_full[t % STAGES], tile_bytes);
    }
  } else if (warp <= 2) {
    for (int t = 0; t < tiles; ++t) {
      // mbarrier_wait_parity(&bar_full[t % STAGES], phase);
      // tensor_core_mma(smem_stage[t % STAGES]); // consumer compute
      // mbarrier_arrive(&bar_empty[t % STAGES]);
    }
  } else {
    for (int t = 0; t < tiles; ++t) {
      // wait for epilogue tile, write result, release stage
    }
  }
}
```

Production warp-specialized kernels use `cuda::barrier` / `mbarrier` arrive-wait pairs instead of `__syncthreads()`, and allocate one or more dedicated producer warps per consumer group. Fregly notes that compiler pipelines such as Triton and TorchInductor apply warp specialization selectively by heuristic, and CUTLASS exposes the ping-pong TileLang/CUDA templates; specialist heuristics can break when tile shapes or register pressure change, so profile instead of assuming the compiler enables it [1].

| Property | Double-buffered cooperative pipeline | Three-role warp-specialized pipeline |
| --- | --- | --- |
| Warp roles | All warps load, compute, and store together | Loader, compute, and storer warps specialize |
| Synchronization | Block-wide pipeline collectives / barriers | Per-role mbarrier arrive/wait handoffs |
| Best workload | Uniformly tiled GEMM with stable shapes | Irregular or deep pipelines: fused attention, persistent GEMM |
| Instruction stream | Interleaved across roles in each warp | Dedicated continuous stream per role |
| Reported GEMM timing | 20.5 ms (~2.01× vs naive 41.3 ms) | 18.4 ms (10.2% faster than two-stage) |
| Main risk | Barrier stalls and redundant L2 reads | Register/shared-memory pressure; role bugs; occupancy trade-off |

*Table 1: Double buffering versus warp specialization on Fregly's tiled GEMM example; numbers are from the book's measurements and illustrate the mechanism rather than universal constants [1].*

## 3. Cooperative groups, thread block clusters, and DSMEM

**Cooperative groups** expose synchronization at arbitrary granularities: a thread, a tiled partition, a warp, a thread block, a cluster, and (in cooperative mode) the whole grid [1]. The group `sync()` and collectives replace ad-hoc shared-memory barriers, and `cooperative_groups::this_grid().sync()` provides a grid-wide barrier when the kernel is launched with `cudaLaunchCooperativeKernel()` and the grid fits concurrently on the device [1]. Cooperative launches reserve enough SMs that every block is resident at once; the grid size should be sized with `cudaOccupancyMaxActiveBlocksPerMultiprocessor` and clamped to avoid launch failure [1].

A **thread block cluster** — also called a cooperative thread array (CTA) cluster — is a hardware grouping of CTAs guaranteed to be co-scheduled on the same GPU processing cluster (GPC) [1]. Clusters add a cluster-level barrier (`cluster.sync()`) and **distributed shared memory (DSMEM)**: blocks in a cluster can directly read, write, and perform atomics on each other's shared memory through a distributed address space, with hardware-managed scratch SRAM tracking barrier state and access flags [1]. DSMEM is accessed with `cg::this_cluster()` handles and lets a producer block pass a tile to a peer block without a global-memory round trip [1]. Portable cluster dimensions are at most 8 CTAs; larger clusters up to 16 CTAs on supported Blackwell parts require the `cudaFuncAttributeNonPortableClusterSizeAllowed` attribute and must still fit in the SMs [1].

```cuda
// Conceptual cluster kernel: DSMEM exchange between two CTAs per cluster.
#include <cooperative_groups.h>
namespace cg = cooperative_groups;

__global__ __cluster_dims__(2, 1, 1) void cluster_exchange(float* out) {
  cg::cluster_group cluster = cg::this_cluster();
  extern __shared__ float smem[];
  int rank = cluster.block_rank();
  smem[threadIdx.x] = (float)(rank * blockDim.x + threadIdx.x);
  cluster.sync();                           // all CTAs in the cluster arrive
  float* peer = cluster.map_shared_rank(smem, 1 - rank);  // DSMEM pointer
  out[threadIdx.x] = peer[threadIdx.x];     // read peer CTA's shared memory
  cluster.sync();
}
```

**TMA multicast** complements clusters: a single L2 read can deliver the same tile into the shared memory of several CTAs in a cluster, eliminating redundant L2 traffic when multiple consumer blocks need the same operand tile [1]. On AMD/NVIDIA comparisons, the important engineering point is unchanged: clusters extend on-chip sharing beyond one CTA's 100–228 KB shared memory while leaving other GPCs free for independent kernels; full-grid cooperative launches instead lock out all SMs [1].

```mermaid
flowchart TB
    subgraph GPC["One GPU processing cluster (GPC)"]
        subgraph CL["Cluster: 4 CTAs guaranteed co-resident"]
            A["CTA 0 SMEM: tile A0"]
            B["CTA 1 SMEM: tile A1"]
            C["CTA 2 SMEM: tile B0"]
            D["CTA 3 SMEM: tile B1"]
            A <-->|"DSMEM"| B
            B <-->|"DSMEM"| C
            C <-->|"DSMEM"| D
            A <-->|"DSMEM"| D
        end
        TMA["TMA multicast: one L2 read writes all four SMEM buffers"]
        TMA --> A
        TMA --> B
        TMA --> C
        TMA --> D
        SYNC["cluster.sync(): hardware barrier across cluster CTAs"]
        SYNC -.-> CL
    end
    OTHER["Other GPCs remain free for concurrent kernels"]
    OTHER -.-> GPC
```

*Figure 2: Thread block cluster architecture. CTAs in one cluster are guaranteed co-resident on a GPC, exchange data over DSMEM without HBM traffic, and can receive a single TMA-multicast tile; unlike a full-grid cooperative launch, clusters leave other GPCs available [1].*

> [!warning] Technical rigor note
> Cluster size is constrained by physical placement: a 16-CTA cluster needs enough SM resources on one GPC and is non-portable, so it can fail to launch if other kernels occupy SMs or if the part lacks support. DSMEM bandwidth is high but not free; measure cluster residency and shared-memory footprint in Nsight Compute before assuming DSMEM beats an L2-resident exchange. The reported 20.5 ms and 18.4 ms GEMM timings are book examples on specific hardware and tile sizes, not performance guarantees for every GPU [1].

The cluster abstraction is most useful when an exchange fits comfortably within the combined shared memory of co-resident CTAs and recurs often enough to amortize barrier and placement costs.

> [!question]- Think first: Two CTAs in a cluster each hold half of a 64 KB activation tile and must produce a reduction over the full 128 KB tile. Compare using DSMEM against writing each half to global memory, a grid-wide barrier, and reading both halves.
> **Solution:** With DSMEM, each CTA writes its half to its own shared memory, calls `cluster.sync()`, and reads the peer half through `cluster.map_shared_rank` at on-chip latency; the result stays on chip and there is no HBM write/read or grid barrier. Global memory would incur two HBM writes and two reads plus a cooperative grid sync, locking all SMs and adding hundreds of cycles. DSMEM wins when the peer exchanges fit in the combined shared memory and the CTAs can be co-scheduled in one cluster; for very large tiles or cross-GPC exchange, L2 or global memory remains necessary.

## 4. Persistent kernels, megakernels, and dynamic work queues

Launching many tiny kernels wastes time on the host driver and GPU front-end. Fregly's worked example: 1,000 kernels each taking 0.02 ms to launch add 20 ms of overhead on top of 100 ms of useful work; a persistent kernel launches once and loops over a device-side work queue [1]. A **persistent kernel** launches one grid sized to fill the GPU — for a 132-SM H100-class part, one block of 256 threads per SM gives 33,792 threads — and each block repeatedly fetches the next tile index with an atomic increment on a global or L2 counter [1]. The per-SM occupancy may be low (256 of 2,048 threads, 12%) while measured SM-active percentage approaches 100% because every SM has work queued [1].

Persistent designs amortize role-coordination overhead over many iterations, making them natural partners for warp specialization and clusters [1]. They also enable **megakernels** that fuse multiple phases of an algorithm (for example GEMM plus softmax plus normalization) into one launch with on-chip state, eliminating inter-kernel round trips [1]. The trade-offs are real: atomic queue contention grows with SM count, debugging a single giant loop is harder, a divergence bug can hang the whole GPU, and a persistent kernel can monopolize SMs if co-scheduled with latency-critical work [1]. Dynamic scheduling with L2 atomics and device-side launch is explored further in Fregly Chapter 12 [1].

```cuda
// Persistent kernel with an atomic tile queue.
__device__ unsigned int g_tile_counter;

__global__ void persistent_tile_kernel(const float* in, float* out, int num_tiles) {
  __shared__ int tile_idx;
  while (true) {
    if (threadIdx.x == 0) {
      tile_idx = (int)atomicAdd(&g_tile_counter, 1u);
    }
    __syncthreads();
    if (tile_idx >= num_tiles) break;
    // Process tile_idx, possibly with warp-specialized loader/compute/storer roles.
    out[tile_idx] = in[tile_idx];
    __syncthreads();
  }
}
```

The atomic counter must be reset before each launch (for example with `cudaMemsetAsync`) and the grid must be sized so that every block can be resident if the loop uses grid-wide coordination. When no grid-wide coordination is needed, block-level persistence is enough and allows the driver to co-schedule other kernels [1].

## 5. Inter-kernel pipelining with CUDA streams, events, and stream-ordered memory

A **CUDA stream** is an ordered queue of operations — kernel launches, memory copies, allocations — that execute in issue order, while operations in different streams may overlap subject to hardware resources [1]. Streams are the mechanism for inter-kernel concurrency: one stream can run Tensor Core GEMMs while another performs H2D/D2H copies through a separate DMA copy engine, or while a communication kernel runs on a third stream [1]. The legacy default stream (stream 0) has implicit synchronization semantics: work in stream 0 waits for all other streams and vice versa, serializing everything [1]. Modern code therefore uses non-default streams and explicit synchronization:

- `cudaStreamCreateWithFlags(&s, cudaStreamNonBlocking)` for independent streams.
- `cudaEventRecord(event, stream)` and `cudaStreamWaitEvent(other, event, 0)` to express point-to-point dependencies without a global device wait [1].
- `cudaMemcpyAsync` with **pinned** (page-locked) host memory; pageable memory forces a synchronous staging copy and breaks overlap [1].
- `cudaMallocAsync` / `cudaFreeAsync` stream-ordered allocator so per-batch scratch buffers do not trigger a device-wide lock or synchronize unrelated streams [1]. In PyTorch, `torch.cuda.graph` pools rely on the caching allocator, and `PYTORCH_ALLOC_CONF=backend:cudaMallocAsync` selects the async backend.

```python
"""Inter-kernel overlap and stream-ordered allocation in PyTorch (CUDA)."""
import torch

if torch.cuda.is_available():
    torch.cuda.init()
    s_copy = torch.cuda.Stream()
    s_compute = torch.cuda.Stream()
    x = torch.randn(4096, 4096, device="cuda", dtype=torch.bfloat16)
    y = torch.empty_like(x)

    # Warm up lazy kernel initialization before timing or capture.
    torch.matmul(x, x)
    torch.cuda.synchronize()

    start = torch.cuda.Event(enable_timing=True)
    end = torch.cuda.Event(enable_timing=True)
    start.record()
    with torch.cuda.stream(s_compute):
        z = torch.matmul(x, x)
    with torch.cuda.stream(s_copy):
        y.copy_(z)  # separate copy engine can overlap with next matmul
    end.record(s_compute)
    end.synchronize()
    print("elapsed ms:", start.elapsed_time(end))
else:
    print("CUDA not available: use the analytic pipeline model in Section 1.")
```

```mermaid
sequenceDiagram
    participant CPU as Host CPU
    participant S1 as Stream 1
    participant S2 as Stream 2
    participant E as Copy engine
    CPU->>S1: enqueue GEMM batch A
    CPU->>S2: enqueue H2D copy batch B
    S1->>S1: compute GEMM A
    S2->>E: DMA copy B overlaps GEMM A
    S1-->>S2: cudaEventRecord(E_A) / StreamWaitEvent
    S2->>S2: launch GEMM B after copy + event
    CPU->>CPU: continue issuing work asynchronously
```

*Figure 3: Inter-kernel overlap with two non-default streams and an event dependency. The host issues work asynchronously; the copy engine transfers batch B while stream 1 computes batch A, and stream 2 waits only on the specific event that signals its dependency [1].*

## 6. CUDA Graphs: eliminating host launch overhead

When a workload repeats the same sequence of kernels, copies, and event operations — a training iteration or a decode step — the CPU still spends microseconds per operation in driver launch and scheduling [1]. **CUDA Graphs** capture that sequence once as a graph of nodes and dependencies, instantiate it into an executable graph, and replay it with a single `cudaGraphLaunch()` call [1]. Fregly's stream-capture API sequence is:

```cuda
cudaStream_t stream = /* non-default stream */;
cudaGraph_t graph;
cudaGraphExec_t exec;

// 1. Capture the sequence (allocations and lazy init must be done beforehand).
cudaStreamBeginCapture(stream, cudaStreamCaptureModeThreadLocal);
launch_kernel_a<<<grid, block, 0, stream>>>(...);
cudaMemcpyAsync(dst, src, bytes, cudaMemcpyDeviceToDevice, stream);
launch_kernel_b<<<grid, block, 0, stream>>>(...);
cudaStreamEndCapture(stream, &graph);

// 2. Instantiate once at startup.
cudaGraphInstantiate(&exec, graph, NULL, NULL, 0);

// 3. Replay cheaply on every iteration; update node params for new pointers if needed.
cudaGraphLaunch(exec, stream);
cudaGraphExecUpdate(exec, graph, NULL);
```

In PyTorch, `torch.cuda.graph` captures allocations into a private memory pool and requires static input and output addresses: allocate fixed tensors before capture, copy new data into them before replay, and warm up the operation first so lazy cuBLAS/cuDNN initialization is not captured [1]. It is essential that all captured tensors stay at the same memory addresses on every replay [1]. The book reports a three-kernel iteration where stream gaps of roughly 3 µs per iteration vanish under graph replay, making iterations 25% faster in that microbenchmark (approximately 24 ms to 18 ms across 100 iterations depending on baseline overhead) [1].

```python
"""CUDA Graph capture and replay in PyTorch with static buffers."""
import torch

if torch.cuda.is_available():
    device = "cuda"
    static_x = torch.randn(1024, 1024, device=device, dtype=torch.bfloat16)
    static_y = torch.empty_like(static_x)

    # Warm up on a side stream so allocations and kernel handles are initialized.
    warmup_stream = torch.cuda.Stream()
    warmup_stream.wait_stream(torch.cuda.current_stream())
    with torch.cuda.stream(warmup_stream):
        for _ in range(3):
            static_y.copy_(torch.sin(static_x) + static_x)
    torch.cuda.current_stream().wait_stream(warmup_stream)

    graph = torch.cuda.CUDAGraph()
    with torch.cuda.graph(graph):
        static_y.copy_(torch.sin(static_x) + static_x)

    # Update static inputs in place, then replay the captured graph.
    static_x.copy_(torch.randn_like(static_x))
    graph.replay()
    torch.cuda.synchronize()
    assert torch.allclose(static_y, torch.sin(static_x) + static_x)
else:
    # Analytic timing model: launch-bound small kernels benefit most from graphs.
    kernel_us, launches_per_iter, host_launch_us = 8.0, 40, 3.0
    baseline = launches_per_iter * (kernel_us + host_launch_us)
    graphed = launches_per_iter * kernel_us + host_launch_us
    print(f"baseline {baseline:.0f} us/iter, graphed upper-bound {graphed:.0f} us/iter")
```

Graphs do not make an individual kernel or copy faster; they remove host-side launch overhead and let the driver pre-schedule known dependencies [1]. Dynamic inference engines such as vLLM and TensorRT-LLM capture one graph per batch-size bucket and pad or bucket incoming requests to a captured shape, falling back to eager execution for uncaptured shapes [1]. Shape changes require recapture or `cudaGraphExecUpdate`; dynamic control flow is supported through conditional nodes in newer CUDA versions but complicates correctness [1].

> [!question]- Think first: An inference decode loop launches 60 small kernels per token, each executing in 5 µs on the GPU, and host launch overhead is 2 µs per kernel. The GPU queue can buffer 100 launches. Estimate tokens/s in steady state with and without a CUDA Graph, and state one reason the real gain may be smaller.
> **Solution:** Without graphs, each token's GPU work is 60 × 5 µs = 300 µs, but the host needs 60 × 2 µs = 120 µs to feed it, which is faster than the GPU, so the queue stays ahead and steady-state throughput is bounded by GPU work: about 3,333 tokens/s (0.3 ms/token). If kernels were shorter (1 µs), host issue time 120 µs would exceed GPU work 60 µs, and throughput would collapse to 1/0.12 ms ≈ 8,333 tokens/s vs 16,667 tokens/s — graphs reduce the 120 µs host issue to one ~2 µs launch. Real gain may be smaller because kernels inside the graph can still be serialized by data dependencies, some libraries require recapture per shape, and the CPU launch cost may be hidden if the GPU is already the bottleneck due to queue depth.

## 7. Bad versus good: overlapping a transformer step

**Bad:** A team keeps every operation on the default stream, allocates a fresh scratch buffer for each mini-batch with synchronous `cudaMalloc`, and launches one kernel at a time from Python. Nsight Systems shows gaps between kernels, H2D copies serialize with compute, and the profile is full of host "launch" rows. They try to speed up the GEMM by tuning tile size, but the kernel is already fast; 30% of the timeline is host gaps and idle copy engines.

**Good:** The team runs copies and compute on separate non-default streams with pinned buffers and event dependencies, switches scratch allocation to a stream-ordered allocator (or PyTorch's caching allocator), demonstrates a double-buffered or warp-specialized GEMM for the attention mainloop where the profile shows L2/Tensor Core phases out of phase, captures the static decode step in a CUDA Graph per batch-size bucket, and keeps a persistent kernel for long chains of tiny elementwise ops. They measure with Nsight Systems that stream gaps shrink and the copy engine and Tensor Cores overlap, then verify correctness against the eager reference on shapes inside and outside captured buckets.

## Key takeaways

- Intra-kernel pipelines overlap load, compute, and store inside one kernel; steady-state throughput is set by the slowest stage, and pipeline depth trades shared memory for latency tolerance [1].
- Warp specialization assigns loader, compute, and storer roles to separate warps so different hardware engines issue continuously without full-block barriers; Fregly's GEMM example improves from 41.3 ms naive to 20.5 ms double-buffered and 18.4 ms warp-specialized [1].
- Cooperative groups provide granular synchronization; thread block clusters co-schedule CTAs on a GPC and add DSMEM, cluster barriers, and TMA multicast while leaving other GPCs free; portable cluster size is at most 8 CTAs [1].
- Persistent kernels loop over an atomic work queue to amortize launch overhead; 1,000 small launches at 0.02 ms each waste 20 ms, and a 132-SM persistent grid can keep every SM active even with low per-SM occupancy [1].
- CUDA streams and events express inter-kernel concurrency; avoid legacy stream 0, use pinned host memory for async copies, and use the stream-ordered allocator to avoid cross-stream stalls [1].
- CUDA Graphs capture a repeated kernel/copy sequence once and replay it with one launch, eliminating per-iteration host gaps and requiring static tensor addresses and warm-up before capture [1].
- Choose the cheapest mechanism that removes the measured serialization: streams for independent work, graphs for repeated fixed sequences, warp specialization for intra-kernel engine overlap, and clusters for cross-CTA on-chip sharing [1].

## Chapter exam

Pass bar: solve at least 6 of 7 with notes and AI closed. Study plan: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]].

### Question 1

A kernel has three pipeline stages taking 12 µs (load), 4 µs (compute), and 3 µs (store). What is the steady-state time per tile and the ideal speedup over serial execution? How many in-flight stages are needed to hide a 5 µs extra L2 latency if compute is 4 µs?

> [!success]- Show solution
> **Answer:** Serial time is $12 + 4 + 3 = 19$ µs. Steady-state pipelined time is $\max(12, 4, 3) = 12$ µs, so the ideal speedup is $19/12 \approx 1.58\times$, capped by the load stage. To hide the extra 5 µs latency relative to 4 µs of compute, the pipeline needs enough stages to cover the total transfer latency: $K \ge \lceil 1 + 5/4 \rceil = 3$ stages (in addition to the buffering needed for the 12 µs load itself; practically, keep at least two stages in flight beyond the one being consumed).
>
> **Why:** Overlap only hides stages shorter than the bottleneck; adding stages cannot beat the 12 µs load unless the load itself is split across more TMA engines or faster memory.

### Question 2

Explain why three-role warp specialization improves on a two-stage double-buffered GEMM even though both overlap loads with compute. Name one profiling signature that confirms the improvement.

> [!success]- Show solution
> **Answer:** In double buffering every warp participates in load and compute phases, so all warps pause at shared pipeline collectives/barriers and the epilogue of a tile serializes with the next mainloop. In a three-role design, a dedicated loader warp issues TMA continuously while compute warps run MMA and storer warps drain epilogues, using fine-grained mbarrier handoffs instead of block-wide barriers. Profiling should show L2/TMA throughput and Tensor Core utilization moving in phase (both simultaneously high rather than alternating), higher average SM utilization (~96% vs ~92%), fewer instructions (about 1.0B vs 1.05B), and higher L2 load throughput (165 vs 155 GB/s) [1].
>
> **Why:** Specialization removes block-wide stalls and lets independent hardware engines overlap; the signature is simultaneous rather than alternating engine utilization.

### Question 3

A 2-CTA cluster shares a 32 KB tile: CTA 0 produces it, CTA 1 consumes it, and both must synchronize. Describe the DSMEM sequence and state two conditions under which this design fails to launch or underperforms.

> [!success]- Show solution
> **Answer:** CTA 0 writes the tile into its shared memory, calls `cluster.sync()`, and CTA 1 obtains a pointer with `cluster.map_shared_rank(smem, 0)` and reads the tile from DSMEM; a second `cluster.sync()` ensures CTA 0 does not overwrite before the read completes. Failure modes: (1) cluster dimensions exceed the portable max of 8 CTAs or hardware residency on one GPC (or SMs are occupied by another kernel so the cluster cannot be co-scheduled), causing launch failure; (2) the tile plus barriers exceed shared memory/scratch limits, or cross-GPC communication is needed, making DSMEM impossible and forcing L2/global memory. Underperformance also occurs if the exchange is tiny relative to cluster barrier overhead.
>
> **Why:** Clusters guarantee co-residency and on-chip reach only within a GPC; larger scopes require global memory or L2 and lose the latency advantage.

### Question 4

A training job launches 500 small kernels per step, each 0.03 ms of GPU work and 0.015 ms of host launch overhead. The GPU queue buffers 64 launches. Compute the steady-state step time on GPU and host, and estimate the benefit of a CUDA Graph that replaces all launches with one 0.005 ms graph launch plus the same GPU work.

> [!success]- Show solution
> **Answer:** GPU work per step $= 500 \times 0.03 = 15$ ms. Host issue time $= 500 \times 0.015 = 7.5$ ms. Because host issue (7.5 ms) is less than GPU work (15 ms), the queue stays full and steady-state step time is GPU-bound at 15 ms (the host waits for queue space eventually but does not starve the GPU). With a graph, host issue drops to 0.005 ms; if the GPU was truly GPU-bound, wall time remains about 15 ms, so graphs add little — the gain appears only when host issue exceeds GPU work, when kernel dependencies create bubbles the driver can eliminate, or when CPU time is needed for other work.
>
> **Why:** Launch overhead matters only when it becomes the bottleneck; this example is GPU work bound, which is why you measure host utilization before claiming a graph speedup.

### Question 5

A decode engine uses torch.cuda.CUDAGraph with static buffers. During rollout, a new request arrives with batch size 7 while only batches of 1, 4, and 8 were captured. Explain what goes wrong and give two safe strategies.

> [!success]- Show solution
> **Answer:** A captured graph bakes in tensor addresses and shapes; batch size 7 does not match any captured graph, so replaying a batch-8 graph would compute on padded/garbage rows unless the engine pads inputs and masks outputs, and replaying a batch-4 graph is invalid. Safe strategies: (1) pad batch 7 to the captured bucket 8 (copy inputs into the static batch-8 buffers, replay, slice the first 7 outputs) and accept some wasted compute; (2) fall back to eager execution for uncaptured sizes, or capture a graph per bucket lazily and cache it; optionally use `cudaGraphExecUpdate` when only node parameters change while shapes stay fixed. Avoid allocating new tensors inside capture or changing buffer addresses between replays [1].
>
> **Why:** CUDA Graph replay requires stable addresses and captured shapes; bucketing or eager fallback preserves correctness at the cost of padding or launch overhead.

### Question 6

Two streams perform 1 GB H2D copies into GPU memory while a third stream runs a GEMM. The host buffer was allocated with `torch.empty(..., device='cpu')` (pageable). Explain why copies may fail to overlap and the fix.

> [!success]- Show solution
> **Answer:** Pageable host memory cannot be accessed directly by the DMA copy engine, so the driver must stage it through a pinned buffer using a synchronous copy, and the `cudaMemcpyAsync` path may block the host or serialize with the default stream. Using pinned host memory (`pin_memory=True` in PyTorch or `cudaHostAlloc`) allows true asynchronous DMA transfers that overlap with GEMMs on other streams and can use multiple copy engines. Also ensure non-default streams and explicit events are used instead of stream 0, which would serialize all work [1].
>
> **Why:** True async H2D requires page-locked memory; otherwise the runtime inserts a synchronous staging step that breaks the overlap.

### Question 7

Design a persistent warp-specialized kernel for a fused attention-plus-output-projection workload on an H100. State the work decomposition, role assignment, synchronization primitives, and one metric per role that proves overlap.

> [!success]- Show solution
> **Answer:** Launch a grid sized to resident CTAs (one or more blocks per SM) with a device atomic tile queue over query blocks; each CTA loops: loader warp fetches K/V tiles via TMA into a multi-stage shared-memory ring, compute warps run FlashAttention-style tiled online softmax and Tensor Core MMA, and storer/epilogue warps write output projected tiles. Synchronization uses `mbarrier`/`cuda::pipeline` stage barriers between loader and compute and per-stage release back to loader, plus `cluster.sync()` if K/V is multicast across a cluster; the persistent loop avoids inter-kernel launches and lets the attention and projection phases share on-chip tiles. Metrics: loader role shows TMA/L2 bytes-in per cycle matching DRAM peak; compute role shows Tensor Core pipe utilization near peak; storer shows non-stalling store sectors and HBM write bandwidth; jointly, SM active cycles stay high and Tensor Core and memory throughput are simultaneously high rather than alternating [1][2].
>
> **Why:** The design combines the chapter's three levers — persistence removes launch gaps, warp specialization overlaps TMA and Tensor Cores, and tiled online attention avoids materializing the score matrix; measured concurrency across role-specific metrics validates that no role starves the others.

## References

[1] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Chapters 10–11 (intra-kernel pipelining, warp specialization, cooperative groups, persistent kernels, thread block clusters, DSMEM, TMA multicast, CUDA streams, events, stream-ordered memory, CUDA Graphs), with CUDA Graph details expanded in chapter 12 — primary source for this chapter.

[2] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — IO-aware attention with improved work partitioning and warp-level scheduling that reduces non-matmul overhead.

**Next chapter:** Continue to [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP|04 — Distributed training, 3D/5D parallelism, and FSDP]] for how these kernels are composed across many GPUs.
