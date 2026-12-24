---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 4–5."
  - "Rajbhandari, S., Rasley, J., Ruwase, O., et al. (2019). ZeRO: Memory Optimizations Toward Training Trillion Parameter Models. arXiv:1910.02054."
  - "Shoeybi, M., Patwary, M., Puri, R., et al. (2019). Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism. arXiv:1909.08053."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|01 — AI superchips, OS, Kubernetes, and goodput]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA, Roofline, and distributed training]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - nccl
  - rdma
  - networking
  - storage
  - checkpointing
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Distributed networking, NCCL, RDMA, and storage I/O

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]] · Theme: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering#Theme 1 — Hardware, networking, and storage|Theme 1 — Hardware, networking, and storage]] · Prev: [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|01 — AI superchips, OS, Kubernetes, and goodput]] · Next: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns|01 — GPU architecture, CUDA, Roofline, and memory patterns]]

> [!abstract] Abstract
> Distributed training and disaggregated inference move more bytes off-device than on-device compute can afford to wait for, so communication and storage must be treated as first-class bottlenecks [1]. This chapter covers the NVIDIA Magnum IO stack: overlapping communication with computation using CUDA streams, GPUDirect RDMA for network-to-GPU transfers, and NCCL collectives including ring and tree all-reduce with NVLink SHARP and NVLS acceleration [1]. It then addresses the storage path — GPUDirect Storage (GDS), parallel filesystems such as DeepSeek's 3FS, and fast GPU checkpointing — showing how storage bandwidth bounds checkpoint frequency and therefore training goodput [1]. Each layer is analyzed with bandwidth-volume equations and runnable simulations so the engineer can predict whether interconnects or disks set the ceiling.

**In one sentence:** Distributed performance is governed by how many bytes each GPU must send and receive, how much of that traffic can be hidden behind computation, and whether the network and storage fabric delivers the required bandwidth without bouncing data through host memory.

**If you remember only one thing:** Ring all-reduce moves roughly $2(N-1)/N$ times the tensor size per GPU regardless of $N$, so shrinking the tensor, lowering its precision, or overlapping the collective with compute is the only way to make it disappear from the critical path.

## Start here: new to interconnect performance?

> [!info] New to distributed networking and storage?
> Picture ten cooks each holding one ingredient and needing the combined recipe. In a ring, each cook passes ingredients to the next until everyone has tasted everything: each cook handles the bowl twice per lap, and adding more cooks barely changes per-cook traffic. A tree is a faster gossip chain with less latency for small bowls but no better bandwidth for huge ones. GPUDirect RDMA is a delivery door straight into the kitchen instead of routing every parcel through the front office (CPU memory), and GPUDirect Storage is the same idea for the pantry.

## 1. Why communication and storage bound AI systems

Every distributed operation is a data movement problem whose minimum time is volume divided by achieved bandwidth plus latency overhead:

$$T_{\text{comm}} = \alpha + \frac{V}{\beta_{\text{net}}}, \qquad T_{\text{io}} = \alpha_{\text{io}} + \frac{V}{\beta_{\text{store}}}$$

where $\alpha$ is fixed per-message latency (kernel launch, NIC doorbell, protocol overhead), $V$ is bytes moved, and $\beta_{\text{net}}, \beta_{\text{store}}$ are achieved bandwidths. This simple affine model, sometimes called the alpha-beta model, explains nearly every observed behavior: small messages are latency-bound, large messages are bandwidth-bound, and the crossing point is $V^\star = \alpha\beta$.

For a training step, the volume of gradient all-reduce under data parallelism with $N$ GPUs and tensor size $S$ bytes is $2(N-1)/N \cdot S$ per GPU; for tensor parallelism with MoE expert parallelism, all-to-all traffic dominates; for MoE with $E$ experts and top-$k$ routing, each token's hidden state is sent to $k$ experts and returned, moving $O(k \cdot d \cdot b)$ per token across devices. On the storage side, a checkpoint of model, optimizer states, and activations for a large model can be terabytes; checkpoint time scales linearly with $V/\beta_{\text{store}}$.

> [!note] Formal definition
> **Overlap efficiency** of communication hidden behind computation is the fraction of communication time not on the critical path:
> $$\eta_{\text{ovl}} = \frac{\max(0,\, \min(T_{\text{comm}}, T_{\text{comp}}) - \alpha_{\text{sync}})}{T_{\text{comm}}}$$
> where $\alpha_{\text{sync}}$ is residual synchronization or dependency wait that prevents perfect overlap. End-to-end step time with partial overlap is $T_{\text{comp}} + T_{\text{comm}} - \eta_{\text{ovl}} T_{\text{comm}} = T_{\text{comp}} + (1-\eta_{\text{ovl}})T_{\text{comm}}$.

The formula exposes the two levers: reduce $T_{\text{comm}}$ (fewer bytes, better collective algorithm, faster fabric) or raise $\eta_{\text{ovl}}$ (launch collectives on separate CUDA streams, split buckets, use asynchronous all-reduce). Fregly emphasizes that modern frameworks such as PyTorch DistributedDataParallel bucket gradients and issue all-reduce asynchronously so backward computation of later layers overlaps with reduction of earlier buckets [1].

## 2. GPUDirect RDMA and the NIC data path

GPUDirect RDMA allows a network adapter (InfiniBand or RoCE) to transfer data directly between remote GPU memory and local GPU memory, bypassing host RAM and CPU copies. Without it, a send path is GPU → host RAM (PCIe) → NIC → network, and a receive path is the reverse, consuming host memory bandwidth, CPU cycles, and extra PCIe traversals. With GPUDirect RDMA, the NIC performs DMA directly into GPU HBM, and the GPU and NIC are often co-located on the same PCIe switch or NUMA node so the transfer does not cross a root complex [1].

This matters most for NCCL collectives across nodes and for disaggregated prefill–decode KV-cache transfer. Its requirements are operational: the NIC must support RDMA (Mellanox/NVIDIA ConnectX-class), the driver and firmware must expose peer-to-peer DMA, IOMMU settings must permit it, and memory must be registered with the NIC. A misconfigured host silently falls back to host-bounced copies and runs at a fraction of line rate; `nvidia-smi topo -m` shows whether the NIC is at the same PCIe level as the GPU (indicated by `PIX`/`PXB` locality rather than `SYS`).

```mermaid
flowchart LR
    subgraph GPU_A["Source node"]
        HBM_A["GPU A HBM"]
        NIC_A["RDMA NIC"]
    end
    subgraph Fabric["InfiniBand / RoCE fabric"]
        SW["Switch fabric"]
    end
    subgraph GPU_B["Destination node"]
        NIC_B["RDMA NIC"]
        HBM_B["GPU B HBM"]
    end
    HBM_A -->|"PCIe / NVLink P2P DMA"| NIC_A
    NIC_A -->|"RDMA write, no host copy"| SW
    SW --> NIC_B
    NIC_B -->|"direct DMA into HBM"| HBM_B
    HostA["Host RAM"] -.->|"bounce buffer path avoided"| NIC_A
```

*Figure 1: GPUDirect RDMA removes the host-RAM bounce buffer. A misconfigured or non-local NIC falls back to the dashed path through host memory, adding PCIe hops and CPU overhead [1].*

On the GPU-to-GPU path inside a node, CUDA peer-to-peer copies over NVLink or PCIe and NVSHMEM one-sided puts/gets extend the same idea: a cluster can be programmed as one shared-memory coprocessor, with L2 atomics coordinating work queues and remote HBM accessible across the NVLink fabric [1].

## 3. NCCL collectives: ring versus tree all-reduce

NCCL is the library that implements collective communication (all-reduce, all-gather, reduce-scatter, broadcast, all-to-all) over NVLink, PCIe, and RDMA networks. Its default all-reduce is a ring algorithm in two phases.

**Phase 1 — reduce-scatter.** With $N$ GPUs and tensor $S$, each GPU divides $S$ into $N$ chunks and sends $N-1$ chunks around the ring, accumulating as it goes. Each GPU sends and receives $(N-1)/N \cdot S$ bytes.

**Phase 2 — all-gather.** The reduced chunks circulate once more; each GPU sends and receives another $(N-1)/N \cdot S$ bytes.

Total per-GPU traffic is:

$$V_{\text{ring}} = 2\frac{N-1}{N} S \xrightarrow{N\to\infty} 2S$$

Total ring time, assuming bandwidth $\beta$ per GPU for send and receive concurrently, is approximately $T_{\text{ring}} \approx \frac{2(N-1)S}{N\beta} + 2(N-1)\alpha_{\text{hop}}$. Because $(N-1)/N$ saturates near 1, adding GPUs barely increases per-GPU volume — that is the ring's defining scalability property. Its weakness is latency: data traverses $2(N-1)$ hops, so for small tensors the $\alpha$ term dominates.

Tree all-reduce organizes GPUs into a binary tree hierarchy for reduce and broadcast phases, cutting latency from $O(N)$ hops to $O(\log N)$ while retaining bandwidth suitable for medium-sized messages. NCCL selects algorithms and protocols automatically based on message size, topology, and the NCCL algorithm/protocol search; LL (low-latency) protocol is used for tiny messages over the network, and NVLS/SHARP may accelerate intra-domain reductions [1].

**NVLink SHARP (NVLS) and in-network reductions** move the addition into the switch fabric. On Hopper/Blackwell NVSwitch systems, NVLS performs multicast/sharp reductions inside the NVLink switch so that GPUs need not relay every chunk through peers, reducing both latency and SM/NIC utilization for all-reduce within a domain [1]. InfiniBand SHARP does the analogous aggregation inside the IB switch. Both are topology-specific: they apply only within supported switches and fail over to ring/tree otherwise.

```python
"""Analytic ring all-reduce time and overlap model (no GPU required)."""

def ring_allreduce_time(n_gpus, tensor_bytes, bw_gbs, alpha_us=5.0):
    """Return reduce-scatter + all-gather time in seconds."""
    per_gpu_bytes = 2 * (n_gpus - 1) / n_gpus * tensor_bytes
    bw_time = per_gpu_bytes / (bw_gbs * 1e9)
    lat_time = 2 * (n_gpus - 1) * alpha_us * 1e-6
    return bw_time + lat_time, per_gpu_bytes

S = 1024**3  # 1 GiB FP32 gradient bucket
for n in (8, 64, 512):
    t_nvlink, v = ring_allreduce_time(n, S, 450)   # ~450 GB/s per GPU NVLink
    t_ib, _ = ring_allreduce_time(n, S, 50)        # ~50 GB/s per GPU InfiniBand
    print(f"N={n:3d}  per-GPU={v/1e9:.2f} GB  NVLink={t_nvlink*1e3:.1f} ms  IB={t_ib*1e3:.1f} ms")
```

A comparison table frames the engineering choices.

| Mechanism | Best for | Latency scaling | Bandwidth per GPU | Key constraint / failure mode |
| --- | --- | --- | --- | --- |
| Ring all-reduce | Large tensors, bandwidth-bound | $O(N)$ hops | $\approx 2S$ total per GPU | Latency grows with $N$; slowest link sets pace |
| Tree all-reduce | Small to medium tensors | $O(\log N)$ | Lower effective for large $S$ | Less bandwidth-efficient at scale |
| NVLink SHARP / NVLS | Intra-NVLink-domain intensities | Switch-level, low | Multicast inside NVSwitch | Only on supported NVSwitch/NVLink versions |
| InfiniBand SHARP | Intra-IB-subnet reductions | In-network | Offloads reduction from GPUs | Requires SHARP-capable fabric configuration |
| NCCL LL protocol | Tiny control messages | Low host/NIC overhead | Low | Not bandwidth-efficient for large messages |
| GPUDirect RDMA | Cross-node collectives, KV transfer | NIC latency | Line rate into HBM | Needs RDMA NIC, IOMMU/P2P configuration |

*Table 1: Collective algorithms and transports, their scaling regimes, and the conditions under which each fails to deliver [1].*

> [!question]- Think first: Why does per-GPU ring all-reduce traffic approach $2S$ rather than $S$ or $NS$?
> **Solution:** Each GPU must contribute its own slice of every reduced element (all-reduce produces the full reduced tensor everywhere). Reduce-scatter moves $(N-1)/N\cdot S$ and all-gather moves another $(N-1)/N \cdot S$, so total is $2(N-1)/N\cdot S$. It is not $NS$ because the ring accumulates locally and only passes partial sums, never the full original tensor from every peer to every peer; it is not $S$ because every element must be visited twice — once to reduce and once to distribute the result.

## 4. NIXL and the data-movement abstraction

NIXL (NVIDIA Inference Xfer Library) is a transfer library for disaggregated inference. It abstracts point-to-point and collective data movement between memory spaces and devices — GPU HBM, host RAM, storage, and remote nodes — using backends such as RDMA, NVLink, and GDS under one API [1]. Its role in a disaggregated prefill–decode system is to move KV-cache blocks from prefill workers to decode workers with minimal CPU involvement and with transfer descriptors that can be pipelined alongside computation.

The performance lesson generalizes beyond a specific library: data movement should be expressed as explicit, asynchronous, pipelined transfers with registered buffers, not as hidden synchronous memcpy calls. When evaluating a transfer path, measure the achieved bytes per second at the actual block size, including registration and completion signaling overhead, and check whether the transfer overlaps with the next decode kernel.

## 5. GPUDirect Storage and the storage data path

Training data loading, checkpoint writing, and model loading all travel from storage to GPU memory. Without GPUDirect Storage (GDS), that path is storage → host RAM → GPU HBM, consuming host memory bandwidth and CPU cycles twice. GDS uses DMA to move data directly between a storage device (NVMe SSD or a parallel filesystem client) and GPU memory, removing the host bounce buffer and freeing CPUs for other work [1]. It complements GPUDirect RDMA: GDS accelerates storage-to-GPU DMA, GPUDirect RDMA accelerates network-to-GPU DMA, and neither eliminates CPU orchestration [1].

The requirements mirror RDMA: a compatible local or networked filesystem (for example a supported parallel filesystem client or NVMe namespace), an NVIDIA driver with GDS support, and correct device registration. For training pipelines, the PyTorch data loader with GDS-capable I/O (e.g., through a framework's asynchronous direct-storage path) can stream samples straight to device memory; naive paths leave the GPU waiting on a CPU-bound copy loop.

> [!warning] Production / technical rigor note
> Direct storage removes the copy, not the bandwidth limit. If the underlying NVMe array or network filesystem can deliver only 10 GB/s aggregate, moving the bottleneck out of host RAM does not increase throughput. Measure per-node storage read bandwidth, per-job read concurrency, and I/O latency tail (p99) before assuming GDS solves data starvation.

## 6. Parallel filesystems and DeepSeek 3FS

Large AI clusters need a storage layer that serves thousands of GPUs concurrently with high aggregate read and write bandwidth. Parallel distributed filesystems spread data and metadata across many storage servers so aggregate bandwidth scales with node count. Fregly highlights DeepSeek's 3FS (Fire-Flyer File System) as an example of a filesystem codesigned specifically for AI workloads [1]. According to the book's description, 3FS consists of four key components — cluster manager, metadata service, storage service, and client — is Linux-compatible for existing applications, and leverages RDMA reads for direct GPU-accessible data transfers [1].

The engineering pattern is what matters: decouple metadata from data, shard both across many servers, use RDMA for zero-copy data paths, and design for the access patterns of AI jobs — large sequential reads for checkpoints and dataset streaming, high-concurrency random reads for sharded training samples, and atomic or consistent writes for distributed checkpointing. When selecting or operating a parallel filesystem, evaluate:

- **Aggregate read/write throughput** across the job's concurrency, not single-client speed;
- **Metadata operation rate** under many parallel opens and stat calls (dataset shard startup is often metadata-bound);
- **Tail latency** under mixed read/write load, which sets data-loader stragglers;
- **Client memory and CPU overhead** per node;
- **Failure and recovery behavior** when a storage node restarts mid-checkpoint.

> [!question]- Think first: A dataset streaming job has 512 workers each opening 10,000 small files at step start. Storage aggregate bandwidth is 40 GB/s and average file size is 64 KB. Which resource is likely the initial bottleneck, and what measurement would confirm it?
> **Solution:** Total bytes are $512 \times 10{,}000 \times 64\text{ KB} \approx 328$ GB, which at 40 GB/s takes about 8.2 s of pure bandwidth; but the metadata rate is $512 \times 10{,}000 = 5.12$ million `open`/`stat` operations. If metadata service sustains e.g. 100k ops/s, metadata alone takes 51 s — the initial bottleneck. Confirm by measuring metadata operations per second and time-to-first-batch separately from steady-state read throughput.

## 7. Fast GPU checkpointing and its cost to goodput

Checkpointing saves model weights, optimizer state, scheduling state, and optionally RNG state so a failed job can resume. For a large model trained with Adam in mixed precision, the checkpoint volume is substantial: for $P$ parameters, FP16 weights $2P$ bytes, FP16 gradients approximately $2P$, FP32 master weights $4P$, Adam first and second moments $4P + 4P$, plus sharded or replicated layout. For a 70B-parameter model, this totals roughly $2P + 2P + 4P + 8P = 16P \approx 1.12$ TB, plus any tensor-parallel or ZeRO sharding reducing per-rank storage [2][3].

Checkpoint time at achieved write bandwidth $\beta_{\text{store}}$ is $T_{\text{ckpt}} = V / \beta_{\text{store}}$. At 50 GB/s aggregate, 1.12 TB takes about 22.4 s in the ideal case; at 5 GB/s it takes 224 s. If checkpoints happen every $H$ hours and take $T_{\text{ckpt}}$ seconds, the goodput efficiency penalty is $E_{\text{ckpt}} = 1 - \frac{T_{\text{ckpt}}}{3600H}$ (assuming synchronous stalls), and recovery also incurs lost work since the last checkpoint.

Techniques to reduce checkpoint cost [1]:

- **Asynchronous checkpointing:** snapshot state to host RAM or a staging buffer on a copy engine while training continues, then write asynchronously to storage; this hides part of $T_{\text{ckpt}}$ but contends for PCIe/HBM bandwidth.
- **Sharded distributed checkpoints:** each rank writes only its shard, parallelizing I/O across nodes and avoiding a single-node gather bottleneck.
- **Incremental or differential checkpoints:** write only dirty parameters when applicable.
- **Hardware-assisted state snapshotting:** NVIDIA's `cuda-checkpoint` facility can capture and restore GPU state for process-level checkpoint and restart, useful for longer-running jobs or preemption [1].
- **Tiered checkpoint targets:** local NVMe for fast recent checkpoints, object or parallel storage for durable archives.

```python
"""Checkpoint overhead and optimal checkpoint interval intuition."""

def ckpt_penalty(total_bytes, bw_gbs, interval_seconds, mean_fail_seconds=None):
    t = total_bytes / (bw_gbs * 1e9)
    synchronous_frac = t / interval_seconds
    # If failures are Poisson with mean time between failures, expected
    # recomputed work per failure is roughly interval_seconds / 2.
    extra = ""
    if mean_fail_seconds:
        recompute_frac = (interval_seconds / 2) / mean_fail_seconds
        extra = f", expected lost-work overhead ~{recompute_frac*100:.1f}%"
    return t, synchronous_frac, extra

t, frac, extra = ckpt_penalty(1.12e12, 50, 3600)
print(f"checkpoint {t:.1f}s, {frac*100:.2f}% of hourly run{extra}")
```

Notice the trade-off: shorter checkpoint intervals reduce expected lost work under failures but increase synchronous overhead and storage write amplification. The optimal interval balances failure rate against checkpoint cost; this is a classic mean-time-between-failures trade-off, and in practice checkpoint asynchronously whenever storage bandwidth allows.

## 8. Bad versus good: diagnosing a slow multi-node step

**Bad:** A 64-node training job achieves only 30% of single-node throughput. The team blames NCCL and switches from ring to tree, which changes little because the gradient buckets are huge (bandwidth-bound), and ignores that `nvidia-smi topo -m` shows the NICs are on a different NUMA socket from the GPUs (`SYS` locality).

**Good:** The team runs a bandwidth sweep with NCCL tests at the actual message size, discovers GPUDirect RDMA is not active (host-bounce path), fixes NIC–GPU locality and IOMMU configuration, and measures restored line-rate bandwidth. It also overlaps all-reduce with backward computation via gradient bucketing and separate streams, cutting exposed communication from 40% to 12% of step time. Then it profiles data-loading to confirm storage is not the next bottleneck.

## Key takeaways

- Every network or storage operation follows an alpha-beta cost model: latency dominates small transfers, bandwidth dominates large ones.
- GPUDirect RDMA removes the host-RAM bounce buffer for network-to-GPU transfers and requires NIC–GPU locality plus correct RDMA configuration to activate.
- Ring all-reduce moves $2(N-1)/N \cdot S \approx 2S$ bytes per GPU, scaling bandwidth-wise with GPU count but adding $O(N)$ hops of latency.
- Tree all-reduce reduces latency to $O(\log N)$ for small/medium messages; NVLink SHARP and InfiniBand SHARP offload reductions into the switch fabric within supported domains.
- Communication should be overlapped with computation using async collectives and gradient bucketing; residual synchronization reduces overlap efficiency.
- GPUDirect Storage DMA-transfers data between storage and GPU memory without host bounce buffers, but remains bounded by the underlying storage bandwidth and tail latency.
- Parallel filesystems such as DeepSeek 3FS decouple metadata and storage services across nodes and use RDMA to serve AI checkpoint and dataset traffic at scale [1].
- Checkpoint time equals checkpoint bytes divided by achieved storage bandwidth; asynchronous, sharded, and incremental checkpoints protect goodput under failure and preemption.

## Chapter exam

Pass bar: solve at least 5 of 6 with notes and AI closed. Study plan: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]].

### Question 1

A 16-GPU data-parallel job has a 2 GB gradient tensor (FP16). Compute per-GPU ring all-reduce volume and times over NVLink at 400 GB/s and InfiniBand at 45 GB/s per GPU, ignoring latency. If backward computation takes 120 ms and 70% of communication overlaps, what fraction of step time is exposed communication?

> [!success]- Show solution
> **Answer:** Volume $= 2 \times 15/16 \times 2 = 3.75$ GB per GPU. NVLink time $= 3.75/400 = 9.4$ ms; InfiniBand time $= 3.75/45 = 83.3$ ms. Exposed communication is $(1-0.7)\times T_{\text{comm}}$: over IB, $0.3 \times 83.3 = 25$ ms, so step time $\approx 120 + 25 = 145$ ms and exposed fraction $= 25/145 \approx 17.2\%$. Over NVLink, exposed $= 2.8$ ms, step $\approx 122.8$ ms, exposed $2.3\%$.
>
> **Why:** Per-GPU traffic is independent of $N$ (near $2S$); the fabric's per-GPU bandwidth and the overlap efficiency decide the exposed cost.

### Question 2

Explain why increasing GPU count from 64 to 256 with ring all-reduce barely changes per-GPU bandwidth volume but can drastically worsen step time unless hidden.

> [!success]- Show solution
> **Answer:** Volume per GPU is $2(N-1)/N\cdot S$, which saturates toward $2S$; so bandwidth volume is almost flat. But ring has $2(N-1)$ sequential hops, and every hop adds latency and waits on the slowest link in the ring. At 256 GPUs the communication diameter grows from 126 to 510 hops, and any single slow node or link drags the ring. Overlap, tree/NVLS alternatives for smaller messages, and topology-aware placement mitigate this.
>
> **Why:** Ring's bandwidth scalability and its latency / straggler sensitivity are two separate properties; large $N$ magnifies latency and tail effects.

### Question 3

A node's GPUDirect RDMA is mistakenly disabled, so traffic bounces through host RAM. Describe the extra data path and two profiling signals you would check to detect this.

> [!success]- Show solution
> **Answer:** Path becomes GPU HBM → PCIe → host RAM (copy) → NIC → network; on receive, NIC → host RAM → PCIe → GPU HBM. Detection: (1) `nvidia-smi topo -m` shows NIC–GPU locality as `SYS`/cross-socket instead of `PIX`/`PXB`, and (2) host CPU utilization and `memcpy` host memory bandwidth spike during collectives while measured NCCL bandwidth is well below NIC line rate; NCCL topology logs (`NCCL_DEBUG=INFO`) also show whether the RDMA transport with GPU Direct is selected.
>
> **Why:** Bypassing the host is a DMA configuration property; when it fails, the symptom is extra host memory traffic and lower effective bandwidth, not necessarily an error message.

### Question 4

For a 70B-parameter model with Adam trained in mixed precision, compute approximate total optimizer+weight+gradient checkpoint bytes unsharded, then per-rank if ZeRO-3 shards all states across 64 GPUs. At 8 GB/s per-node write bandwidth (one shard per node, 8 GPUs per node) how long does a checkpoint take?

> [!success]- Show solution
> **Answer:** Per parameter: FP16 weight 2 B, FP16 grad 2 B, FP32 master weight 4 B, and Adam $m$ and $v$ in FP32 8 B total, summing to 16 B/param → $16 \times 70 \times 10^9 = 1.12$ TB total. Sharded across 64 GPUs: $1.12\text{ TB}/64 = 17.5$ GB per GPU. Each of 64 nodes holds 8 GPUs, so each node writes $8 \times 17.5 = 140$ GB. At 8 GB/s per node, all nodes writing in parallel takes $140/8 = 17.5$ s, set by the slowest node's local link, not by the aggregate cluster bandwidth.
>
> **Why:** Sharding distributes bytes across nodes, so wall time is set by the slowest node's shard volume divided by its local storage bandwidth, rather than total bytes divided by total bandwidth unless the storage layer stripes every shard across all nodes.

### Question 5

A team runs all-reduce on 2 MiB buffers over InfiniBand and sees latency-bound performance. Contrast ring vs tree vs LL-protocol behavior and recommend an approach.

> [!success]- Show solution
> **Answer:** At 2 MiB, alpha-beta crossing depends on $\alpha\beta$: with $\alpha \sim$ few microseconds and $\beta \sim 50$ GB/s, $V^\star \sim$ hundreds of KB to a few MB, so 2 MiB sits near the latency/bandwidth knee. Ring sends 2 MiB through $2(N-1)$ hops, exposing large latency. Tree reduces hop count to $O(\log N)$ and protocols like NCCL LL minimize per-message overhead for small transfers. Recommendation: let NCCL's algorithm search choose, or force tree/LL for small buffers while keeping ring for large gradients, and bucket gradients so collectives are large enough to amortize latency.
>
> **Why:** The right algorithm is a function of message size relative to $V^\star$ and topology; one algorithm does not dominate across sizes.

### Question 6

Design the storage and checkpointing strategy for a 512-GPU training job with mean time between node failures of 48 hours, 1.2 TB checkpoint state, and storage that offers 20 GB/s per node through GDS. Give checkpoint cadence, expected overhead, and one failure mode to monitor.

> [!success]- Show solution
> **Answer:** Per-node sharded checkpoint volume $= 1.2\text{ TB}/64 \text{ nodes} \approx 18.75$ GB; with GDS at 20 GB/s, synchronous write takes $\approx 0.94$ s, but it contends with training I/O so use asynchronous checkpointing to a staging buffer. Checkpoint every 30–60 minutes: at 60 min intervals, synchronous overhead is $<0.1\%$; expected lost work on a failure is roughly half the interval, ~30 min, over a 48 h MTBF, about $1\%$ goodput loss. Monitor tail metadata latency and GDS write completion latency for stragglers and partial-write failures; also verify the checkpoint is readable by test-restoring periodically.
>
> **Why:** Fast storage makes frequent asynchronous checkpoints cheap; the remaining goodput risk comes from failure recovery time and from unverified or corrupt checkpoints, not from raw checkpoint seconds.

## References

[1] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Chapters 4–5 (distributed networking communication, GPU-based storage I/O, GPUDirect RDMA, NCCL, NIXL, GDS, 3FS, `cuda-checkpoint`) — primary source for this chapter.

[2] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase, Yuxiong He (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — optimizer-state, gradient, and parameter partitioning that determines checkpoint shard volumes.

[3] Mohammad Shoeybi, Mostofa Patwary, Raul Puri, Patrick LeGresley, Jared Casper, Bryan Catanzaro (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — tensor-parallel model sharding and its communication patterns.

**Next chapter:** Continue to [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns|01 — GPU architecture, CUDA, Roofline, and memory patterns]].
