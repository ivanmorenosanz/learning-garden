---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 1–3."
  - "Williams, S., Waterman, A., Patterson, D. (2009). Roofline: An Insightful Visual Performance Model for Multicore Architectures. Communications of the ACM 52(4), 65–76. DOI: 10.1145/1498765.1498785."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO|02 — Distributed networking, NCCL, RDMA, and storage I/O]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA, Roofline, and distributed training]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - gpu
  - kubernetes
  - topology
created: 2026-12-24
updated: 2026-12-24
---

# 01 — AI superchips, OS, Kubernetes, and goodput

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]] · Theme: [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|Theme 1 — Hardware, networking, and storage]] · Prev: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO|02 — Distributed networking, NCCL, RDMA, and storage I/O]]

> [!abstract] Abstract
> Modern AI performance is set by the interaction between workload, hardware topology, and the operating system that schedules both, not by peak FLOPS alone [1]. This chapter begins with mechanical sympathy and the distinction between raw throughput and goodput — useful work that satisfies a service-level objective — then surveys the Grace-Blackwell superchip generation, NVLink and NVSwitch fabrics, power delivery and liquid cooling, and the memory hierarchy that connects them [1]. It closes at the software layer, showing how NUMA awareness, CPU pinning, Multi-Instance GPU partitioning, container runtimes, and topology-aware Kubernetes scheduling determine whether the accelerator ever receives data fast enough to stay busy [1]. The goal is a quantitative mental model that turns every later kernel and serving optimization into a measurable change in goodput.

**In one sentence:** Goodput is useful work completed per unit time, and every hardware, OS, and orchestration decision either raises the ceiling on that work or adds dead time between useful operations.

**If you remember only one thing:** The fastest kernel cannot rescue a job whose GPUs are waiting on a mis-pinned CPU thread, a cross-NUMA PCIe trip, or a scheduler that ignores the NVLink topology.

## Start here: new to superchips and goodput?

> [!info] New to AI systems performance?
> Imagine a bakery with a very fast oven. If the dough arrives from a warehouse across town one tray at a time, the oven sits cold no matter how many trays per hour it could bake. A Grace-Blackwell superchip is an oven wired directly to its prep kitchen; NVLink is a conveyor belt inside the building; NVSwitch is the loading dock that lets every oven reach every kitchen; and Kubernetes is the shift manager deciding which order goes to which oven. Goodput counts the loaves that actually leave the shop on time, not the oven's nameplate capacity.

## 1. Mechanical sympathy and the performance equation

Performance engineering starts with mechanical sympathy: the discipline of writing software that reflects how the hardware actually works. In Fregly's framing, AI systems performance is not a single optimization but a continuous loop of measurement, bottleneck identification, and targeted change across hardware, software, and algorithms [1]. The loop is necessary because each layer has its own throughput and latency characteristics, and the slowest active stage determines the end-to-end result.

A useful formal expression is the end-to-end latency of a workload decomposed into a critical path. Let $T_{\text{step}}$ be the time for one training or inference step:

$$T_{\text{step}} = T_{\text{compute}} + T_{\text{memory}} + T_{\text{communication}} - T_{\text{overlap}} + T_{\text{host}} + T_{\text{tail}}$$

where $T_{\text{compute}}$ is useful arithmetic on SMs and Tensor Cores, $T_{\text{memory}}$ is time moved or waited on HBM, L2, and on-chip storage, $T_{\text{communication}}$ is inter-GPU and inter-node traffic, $T_{\text{overlap}}$ is the portion of memory or communication hidden behind computation, $T_{\text{host}}$ is CPU launch, data-loading, and preprocessing time, and $T_{\text{tail}}$ is idle time from load imbalance or stragglers. Each term has a physical ceiling, and the engineer's job is to find which term currently bounds the critical path.

> [!note] Formal definition
> **Goodput** is the rate of useful, specification-compliant work completed per unit time. For a serving workload with a latency objective $L \le L_{\text{SLO}}$, goodput counts only completed requests that meet $L_{\text{SLO}}$:
> $$G = \frac{1}{T}\sum_{i=1}^{N} \mathbf{1}\!\left[L_i \le L_{\text{SLO}}\right] \cdot w_i$$
> where $N$ is the number of requests arriving in window $T$, $L_i$ is request $i$'s end-to-end latency, and $w_i$ is its useful work weight (one request, or one token for token goodput). Raw throughput is the same sum without the indicator; throughput that violates the SLO is not useful capacity.

The distinction matters because throughput and latency trade off. Increasing batch size raises tokens per second but lengthens per-request latency; a system with high throughput and low goodput is over-committed. For training, goodput is the fraction of scheduled cluster time that advances model quality, excluding failures, restarts, checkpoint stalls, and data starvation.

## 2. GPU anatomy in one page: from SM to HBM

Before topology, recall what the accelerator is made of. A modern data-center GPU consists of many streaming multiprocessors (SMs), each containing registers, L1/shared-memory SRAM, warp schedulers, and execution pipelines including Tensor Cores. On Blackwell-class parts, each SM can track up to 64 warps (2,048 threads), has 64K 32-bit registers, and a combined 256 KB L1/shared memory of which up to 227 KB is usable shared memory per thread block [1]. SMs share an L2 cache and connect to high-bandwidth memory (HBM3e) that delivers up to about 8 TB/s per GPU on the flagship Blackwell parts [1].

Three implications follow directly. First, arithmetic throughput is enormous but only useful when operands are already on chip; every global load has to travel from HBM through L2 and L1. Second, Tensor Cores are matrix engines, so matrix sizes, precision (BF16, FP8, FP4), and data layout determine whether they are fed. Third, the memory hierarchy is the real subject of Chapters 6–9; this chapter only establishes where each level lives physically and which interconnect reaches it.

A second key distinction is between a GPU's peak FLOPS and its sustainable rate under a real workload. As the Roofline model formalizes [2], achievable performance is bounded by both the compute roof and the memory-bandwidth roof; this chapter's goodput view adds reliability, scheduling, and host overhead to that physical bound.

> [!question]- Think first: A sales proposal quotes a GPU's 8 TB/s HBM bandwidth as the reason a model will decode tokens fast, while the kernel achieves 1.5 TB/s. Which terms in the step-time decomposition should you inspect first, and why is raw HBM bandwidth not sufficient?
> **Solution:** Inspect $T_{\text{memory}}$ versus $T_{\text{compute}}$ and $T_{\text{overlap}}$ first. Raw HBM bandwidth is a ceiling only for fully coalesced kernels with enough concurrent warps issuing loads and no synchronization dependency chains; achieved bandwidth of 1.5 TB/s can come from low occupancy, small batch size, uncoalesced access, or serialization by sync points. Also check $T_{\text{host}}$ and $T_{\text{tail}}$ if the workload is disaggregated or load-imbalanced. The roofline bound is necessary, not a guarantee of achieved throughput.

## 3. Grace-Blackwell superchips and the CPU–GPU boundary

NVIDIA's Grace-Blackwell generation fuses CPUs and GPUs into a single package called a superchip. In the GB200 Superchip, one Grace CPU connects to two Blackwell GPUs over NVLink-C2C at up to roughly 900 GB/s, an order of magnitude faster than PCIe Gen5 x16 at about 64 GB/s per direction (and roughly double that for PCIe Gen6 on later parts) [1]. The CPU and GPU also share a coherent memory address space, which lets the GPU access CPU-attached memory without explicit copies and lets the CPU participate in orchestration with low latency.

The architectural motivation is the host bottleneck. In a conventional PCIe server, the CPU prepares batches, launches kernels, handles tokenization, and moves tensors across PCIe. When GPU compute improves faster than host memory and I/O, the host becomes the critical path. Tight CPU–GPU coupling shrinks $T_{\text{host}}$ and allows large unified memory pools that exceed GPU HBM capacity. It does not eliminate the need for NUMA-aware placement: on multi-socket systems, threads and memory should stay on the socket nearest the device they serve.

```mermaid
flowchart TB
    subgraph Superchip["GB200 Superchip"]
        CPU["Grace CPU (LPDDR5X, coherent address space)"]
        G1["Blackwell GPU 0 (HBM3e, ~8 TB/s)"]
        G2["Blackwell GPU 1 (HBM3e, ~8 TB/s)"]
        CPU ---|"NVLink-C2C ~900 GB/s"| G1
        CPU ---|"NVLink-C2C ~900 GB/s"| G2
        G1 ---|"on-package high-speed link"| G2
    end
    subgraph Rack["NVL72 rack-scale domain"]
        S["NVSwitch fabric (all-to-all NVLink)"]
        Nodes["Other superchips: GPUs 2..71"]
    end
    G1 -->|"NVLink"| S
    G2 -->|"NVLink"| S
    S --> Nodes
    CPU -->|"PCIe Gen5 ~64 GB/s per direction"| NIC["InfiniBand / RoCE NIC"]
    G1 -->|"GPUDirect RDMA"| NIC
```

*Figure 1: The bandwidth hierarchy around a Grace-Blackwell superchip. NVLink-C2C joins CPU and GPU inside the package at roughly 900 GB/s, NVLink and NVSwitch build an all-to-all domain across a rack, and PCIe plus a network NIC connect to the wider cluster at a much lower per-GPU bandwidth [1].*

The practical rule is to keep data as close to the SMs as possible for as long as possible. A tensor that lives in GPU HBM and is exchanged over NVLink is cheap; the same tensor round-tripped to host memory over PCIe and back is expensive and adds host synchronization points.

## 4. NVLink, NVSwitch, and the rack as one GPU

NVLink is the high-bandwidth direct GPU-to-GPU interconnect; NVSwitch is the chip that cross-connects NVLinks so that many GPUs share an all-to-all fabric instead of a fixed pairwise mesh. In an NVL72-class system, 72 GPUs (paired with 36 Grace CPUs) share one NVLink domain with unified addressing and up to 30 TB of combined CPU and GPU memory, giving the cluster the programming model of one large shared-memory coprocessor [1].

Two consequences matter for performance engineering. First, collective communication (all-reduce, all-gather, all-to-all) is fastest when peers are within one NVLink domain and slowest when a collective must traverse the network. Second, topology-aware placement of distributed training jobs must keep frequent peers close: tensor-parallel ranks communicate on every layer and belong in one NVLink domain; pipeline stages communicate only at stage boundaries and can span nodes; data-parallel replicas may span nodes if gradient all-reduce bandwidth is sufficient.

> [!warning] Production / technical rigor note
> NVLink domain size and type vary by product and configuration (NVL8, NVL72, or multi-rack NVLink networks), and vendor marketing often quotes aggregate bidirectional bandwidth rather than per-GPU unidirectional bandwidth. Always verify the actual topology with `nvidia-smi topo -m` and measure with a collective microbenchmark before sizing a job. Never assume that all GPUs in a Kubernetes cluster form one NVLink domain.

## 5. Power, thermal limits, and liquid cooling

At superchip densities, power and cooling are first-class performance constraints. High-power racks can only sustain peak clocks if heat is removed efficiently; air cooling limits rack density, whereas direct-to-chip liquid cooling and rack-level coolant distribution units enable much higher power per rack [1]. For the performance engineer the relevant phenomenon is throttling: when temperature or power exceeds the board's limit, clocks drop and the effective compute roof falls below the datasheet number.

Consequently, performance measurements must include clock and power telemetry. A run that shows 10% lower throughput may not have a code regression at all — it may reflect thermal throttling, power capping, or an improperly configured fan/cooling loop. Use `nvidia-smi --query-gpu=clocks.sm,power.draw,temperature.gpu --format=csv -l 1` alongside application metrics to distinguish software from facility causes.

## 6. Operating-system and runtime tuning

The OS and container runtime sit between the workload and the hardware. Three mechanisms dominate their impact on AI jobs.

**NUMA awareness and CPU pinning.** On a two-socket host, each CPU socket owns a subset of memory and PCIe root complexes. A GPU is attached to one socket. If the Python data-loader threads run on the other socket, every batch crosses the inter-socket link. Pinning process threads to the NUMA node that owns the GPUs, and binding GPU-visible memory to local pages, removes that tax. Tools such as `numactl --cpunodebind=<n> --membind=<n>` make placement explicit.

**MIG and GPU partitioning.** Multi-Instance GPU (MIG) partitions a single GPU into isolated instances with separate slices of SMs and memory, useful for sharing a large GPU among small inference jobs with predictable isolation. The trade-off is that a MIG slice has lower peak compute and memory bandwidth than the full device, and some collective or peer operations may be unavailable. For large training jobs, full GPUs are usually better; for multi-tenant inference, MIG improves utilization and isolation.

**Container runtime and device visibility.** GPU containers rely on the container runtime (for example containerd or CRI-O) and NVIDIA's container toolkit to inject device nodes, driver libraries, and `GPU_VISIBLE_DEVICES`-style environment configuration. Overhead comes from device enumeration, per-container library mounts, and incorrect resource requests. Requesting `nvidia.com/gpu` resources through the scheduler ensures exclusivity; setting limits without requests can cause over-subscription.

A small reproducible placement check on any Linux host is:

```bash
# Inspect NUMA topology and per-GPU locality (GPU 0 belongs to NUMA node 0)
nvidia-smi topo -m
numactl --hardware
# Pin a PyTorch training process to the GPU's NUMA node
numactl --cpunodebind=0 --membind=0 python3 train.py
# Query clocks, power, and temperature while the job runs
nvidia-smi --query-gpu=index,clocks.sm,power.draw,temperature.gpu,utilization.gpu --format=csv -l 2
```

## 7. Topology-aware Kubernetes GPU scheduling

Kubernetes is the default orchestration layer for AI clusters, and its default scheduler treats GPUs as flat integer resources: a pod requests `nvidia.com/gpu: 4`, and the scheduler assigns any four free GPUs. For large model training this naive behavior is dangerous. Four GPUs scattered across two NUMA nodes and three PCIe switches behave very differently from four GPUs behind one NVSwitch leaf. Topology-aware scheduling is the set of mechanisms that make the scheduler express placement constraints: device plugins (including dynamic resource allocation), node labels advertising GPU/NVLink topology, pod affinity and anti-affinity, taints and tolerations, and custom or scheduler-plugins scorers that read the topology.

The scheduling objective can be written as a placement score over candidate assignments. For a job with communication graph edge weights $w_{ij}$ between ranks $i$ and $j$, and a matrix $B_{p(i),p(j)}$ giving bandwidth between the assigned physical devices, the scheduler seeks:

$$\max_{\pi} \sum_{i<j} \frac{w_{ij}}{1 + \tau_{ij}}\,B_{\pi(i),\pi(j)}, \qquad \text{subject to } \text{mem}(\pi(i)) \ge m_i,\; \text{runtime constraints}$$

where $\pi(i)$ is the physical GPU assigned to rank $i$, $\tau_{ij}$ is expected transfer latency, and $m_i$ is the device memory requirement. This is a constrained quadratic assignment problem; in practice schedulers approximate it with topology tiers (same NVLink domain, same PCIe switch, same NUMA node, same node, different nodes) and score affinity by tier.

| Placement decision | Default Kubernetes behavior | Topology-aware behavior | Performance impact |
| --- | --- | --- | --- |
| GPUs per pod | Any free GPUs on a node | All GPUs from one NVLink domain or NUMA node when requested | Preserves collective bandwidth; avoids cross-root-complex hops |
| Tensor-parallel ranks | Unaware of link tier | Co-located in one NVLink domain | Directly controls per-layer all-reduce latency |
| CPU and memory | Best-effort on any socket | Pinned to the GPU's NUMA node (CPU manager, topology manager) | Removes host-side batch loaders crossing inter-socket link |
| Whole node vs partial | Partial node sharing | Exclusive full node for training; slices for small inference | Prevents noisy-neighbor interference in HBM and L2 |
| Job gang scheduling | Pods scheduled independently | All workers start together or job waits | Prevents deadlock and wasted idle GPUs from partial allocation |

*Table 1: Why topology-aware Kubernetes scheduling matters. The default scheduler optimizes bin-packing; an AI workload needs bandwidth-aware placement [1].*

A production cluster signals topology to the scheduler with node labels such as `nvidia.com/gpu.product`, custom labels for NVLink domain IDs, and the GPU operator's device plugin. Pod specifications then use node affinity or a scheduling policy; the exact field names evolve with Kubernetes and GPU-operator releases and should be verified against the installed versions.

> [!question]- Think first: Why does co-locating tensor-parallel ranks inside one NVLink domain matter more than co-locating data-parallel ranks?
> **Solution:** Tensor parallelism splits each layer's matrix across ranks, so every forward and backward layer performs an all-reduce or all-gather whose latency lies on the critical path; moving that collective off NVLink onto InfiniBand multiplies its latency and stalls every layer. Data parallelism synchronizes gradients once per optimizer step, amortized over many layers, so a slower network link hurts less.

## 8. Worked example: from raw FLOPS to goodput

Consider a cluster of 32 GPUs, each rated at 1,000 TFLOP/s in the target precision, training a model for a 24-hour window. The ideal compute capacity is $32 \times 1000 = 32{,}000$ TFLOP/s, or $32{,}000 \times 86{,}400 = 2.765 \times 10^{9}$ TFLOP per day, i.e. $2.765 \times 10^{21}$ FLOP. Suppose measurement shows:

- average sustained kernel utilization is 55% of peak;
- 4% of GPU-hours are lost to node failures and job restarts;
- checkpoint stalls block training for 30 minutes every 2 hours;
- data loading leaves the GPUs idle 8% of the remaining time.

Then usable compute fraction is $f = 0.55 \times (1 - 0.04) \times (1 - 0.25/2.0) \times (1 - 0.08) \approx 0.55 \times 0.96 \times 0.875 \times 0.92 \approx 0.425$. Goodput is $0.425 \times 32{,}000 \approx 13{,}600$ TFLOP/s, less than half of the nameplate. Notice which interventions pay most: raising utilization from 55% to 70% adds ~27% goodput; halving checkpoint stall from 12.5% to 6.25% adds ~7%; eliminating data stalls adds ~9%. Profiling tells you which multiplier is largest before you spend engineering time.

```python
"""Compute goodput decomposition for a distributed training window."""

def goodput_tflops(peak_per_gpu, n_gpus, utilization, fail_frac,
                   ckpt_stall_frac, dataload_idle_frac):
    sustainable = peak_per_gpu * n_gpus * utilization
    availability = 1.0 - fail_frac
    ckpt_eff = 1.0 - ckpt_stall_frac
    data_eff = 1.0 - dataload_idle_frac
    return sustainable * availability * ckpt_eff * data_eff

g = goodput_tflops(1000, 32, 0.55, 0.04, 0.30/2.0, 0.08)
print(f"{g:,.0f} TFLOP/s effective goodput")   # ~13,600 TFLOP/s
```

The same accounting works for inference. Replace TFLOP/s with requests per second and the multiplier with the fraction of requests meeting the latency SLO. A serving system that processes 10,000 tokens per second but violates time-per-output-token SLO on 30% of requests has an effective token goodput of 7,000.

## 9. Bad versus good: two common system-level mistakes

**Bad:** A team rents four GPUs on one node, builds a tensor-parallel model with the default Kubernetes scheduler, and treats the resulting 2.3× slowdown versus a single-GPU benchmark as "communication overhead inherent to tensor parallelism." **Good:** The team checks `nvidia-smi topo -m` and the scheduler placement, discovers two ranks landed on a different PCIe root complex across a NUMA boundary, and configures node affinity plus CPU manager static policy so all four ranks sit in one NVLink/NUMA domain; the same rank count recovers most of the gap.

**Bad:** When training throughput drops 12% in the afternoon, the team rewrites kernels. **Good:** The team plots SM clocks, power draw, and temperature; the GPU is power-throttled because a co-tenant job shares the rack power budget, and the fix is scheduling and cooling capacity, not code.

> [!warning] Production / technical rigor note
> Goodput accounting must not count retried or speculative work as free. A checkpoint that succeeds after two failed attempts still consumed network and storage bandwidth; a speculative decode token that is rejected still consumed GPU cycles. Count the resources consumed by wasted work in the denominator when comparing designs.

## Key takeaways

- Goodput measures useful, SLO-compliant work per unit time; raw FLOPS or tokens per second overstate capacity when failures, stalls, and missed deadlines are ignored.
- A Grace-Blackwell superchip joins CPU and GPU over NVLink-C2C at roughly 900 GB/s with a coherent address space, an order of magnitude faster than PCIe Gen5 per direction [1].
- NVLink and NVSwitch form rack-scale all-to-all domains (up to 72 GPUs in an NVL72 system) where collectives stay on the fastest fabric [1].
- Power and thermal limits cap sustained clocks; always read clock, power, and temperature telemetry before blaming code for a regression.
- NUMA awareness, CPU pinning, MIG partitioning, and correct container resource requests control host-side and cross-socket overhead.
- Topology-aware Kubernetes scheduling places communication-heavy ranks in one NVLink/NUMA domain, while default bin-packing ignores bandwidth entirely.
- Decompose measured goodput multiplicatively (utilization × availability × checkpoint efficiency × data efficiency) to prioritize the largest loss term first.
- Tensor-parallel ranks belong in the tightest interconnect domain because their collectives are on every layer's critical path; data-parallel ranks can span nodes.

## Chapter exam

Pass bar: reproduce every derivation and calculation below with notes and AI closed, and score at least 5 of 6 before moving on. Study plan: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]].

### Question 1

Define goodput and compute it for an inference service that completes 8,400 requests in 60 seconds, of which 1,260 exceed the p99 latency SLO. Express the result as request goodput and as a fraction of raw throughput.

> [!success]- Show solution
> **Answer:** Raw throughput is $8400/60 = 140$ requests/s; SLO-compliant requests are $8400 - 1260 = 7140$, so goodput is $7140/60 = 119$ requests/s, or $119/140 = 0.85$ (85%) of raw throughput.
>
> **Why:** Throughput counts every completion, including late ones; goodput applies the SLO indicator. The 15% gap is the capacity the service spends on work that does not satisfy users.

### Question 2

A host has two NUMA sockets. GPUs 0–3 attach to socket 0 and GPUs 4–7 to socket 1. A pod requests four GPUs but the scheduler places it on GPUs 2, 3, 4, 5, and the Python data-loader runs unpinned. Explain two distinct bandwidth penalties and the configuration changes that remove them.

> [!success]- Show solution
> **Answer:** First, the job straddles two NVLink/PCIe root complexes, so collective communication between ranks on GPUs 2–3 and ranks on GPUs 4–5 crosses the inter-socket link instead of staying in a local NVLink domain. Second, the unpinned loader threads may execute on the socket opposite the memory and GPU they feed, so every host-to-device transfer traverses the inter-socket path. Fix both with topology-aware scheduling (affinity to GPUs within one NVLink/NUMA domain) and CPU manager static policy or `numactl` pinning to the local socket.
>
> **Why:** Memory and I/O locality is physical; Linux will happily schedule threads on remote cores and allocate remote pages unless the scheduler or process policy forbids it.

### Question 3

Rank these transfers from highest to lowest bandwidth per GPU and give approximate figures from the book: HBM3e access, NVLink-C2C, PCIe Gen5 x16 per direction, InfiniBand per GPU. Then state one workload consequence.

> [!success]- Show solution
> **Answer:** HBM3e (~8 TB/s per flagship Blackwell GPU) > NVLink-C2C (~900 GB/s) > PCIe Gen5 x16 (~64 GB/s per direction; Gen6 ~128 GB/s) > InfiniBand per GPU (typically tens of GB/s per GPU, e.g., 400 Gb/s ≈ 50 GB/s). Consequence: keep operands resident in HBM/on-chip caches and keep communication-heavy peers inside the NVLink domain; host or network round-trips cost one to two orders of magnitude more bandwidth.
>
> **Why:** The hierarchy spans roughly two orders of magnitude, so placement errors dominate micro-optimizations.

### Question 4

A training job runs on 64 GPUs at 900 TFLOP/s peak each. Measured time over 24 hours splits as: useful kernel execution at 50% of peak, data-loader idle 10% of wall time, checkpoint stalls 1 hour total, and a node failure causes a 2-hour restart with 1 hour recomputation from the last checkpoint. Compute the overall goodput fraction relative to nameplate peak. Show the multiplicative factors.

> [!success]- Show solution
> **Answer:** Wall time is $24$ h. Sequential time losses: node failure plus recomputation $= 3$ h and checkpoint stall $= 1$ h, leaving a $20$ h productive window. Within that window the data-loader idle factor is $0.90$, leaving $20 \times 0.90 = 18$ h with data available; useful kernels run at $0.50$ of peak, giving $9$ h of nameplate-equivalent compute. The goodput fraction is $9/24 = 0.375$ of peak, i.e., $64 \times 900 \times 0.375 = 21{,}600$ TFLOP/s.
>
> **Why:** Sequential time losses subtract in the time domain, while utilization factors multiply over the remaining productive window; converting everything to hours of nameplate-equivalent work avoids double-counting.

### Question 5

A scheduler must place an 8-way tensor-parallel job on a cluster with two 8-GPU NVLink nodes and one 4-GPU PCIe node. A default bin-packing scheduler chooses 4 GPUs on each NVLink node plus none on the PCIe node. Explain why this is suboptimal despite using only fast nodes, and state the optimal placement and expected effect on per-layer all-reduce.

> [!success]- Show solution
> **Answer:** The split placement puts four TP ranks on each node and forces cross-node all-reduce on every layer, traversing inter-node network links. Placing all 8 ranks in one 8-GPU NVLink node keeps every layer's all-reduce inside the NVLink domain, reducing per-layer collective latency. The 4-GPU PCIe node stays free for smaller jobs or data-parallel replicas.
>
> **Why:** TP communication is per-layer and latency-critical; the cost function is dominated by the worst link tier among communicating peers, not by average node speed.

### Question 6

MIG partitions a 132-SM GPU into seven 16-SM instances. A serving team claims "each slice keeps one-seventh of the throughput, so MIG is simply lower performance." Critique the claim and state when MIG is the right production choice versus full-GPU serving.

> [!success]- Show solution
> **Answer:** Each MIG slice gets a fixed fraction of SMs and memory, so a single job on one slice indeed has lower peak compute and memory bandwidth than the full GPU. The benefit is deterministic isolation and predictable latency when running several small models or tenants concurrently: without MIG, co-tenant kernels contend for SMs, L2, and HBM and cause noisy-neighbor latency spikes. MIG is right for multi-tenant small-model or low-concurrency inference; full GPUs are right for large-model training or high-throughput serving that can use all SMs and HBM bandwidth.
>
> **Why:** Partitioning trades peak per-tenant capacity for isolation and utilization; the decision depends on whether the workload benefits more from scale or from predictable sharing.

## References

[1] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Chapters 1–3 (goodput, hardware overview, OS/Docker/Kubernetes tuning) — primary source for all system-level claims in this chapter.

[2] Samuel Williams, Andrew Waterman, David Patterson (2009). *Roofline: An Insightful Visual Performance Model for Multicore Architectures.* Communications of the ACM, 52(4), 65–76. DOI: 10.1145/1498765.1498785. https://doi.org/10.1145/1498765.1498785 — introduces the compute and memory-bandwidth roofline that bounds sustainable throughput.

**Next chapter:** Continue to [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO|02 — Distributed networking, NCCL, RDMA, and storage I/O]].
