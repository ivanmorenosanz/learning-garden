---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 19–20 and Appendix A."
  - "DeepSeek-AI, Guo, D., Yang, D., et al. (2025). DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning. arXiv:2501.12948."
  - "DeepSeek-AI, Liu, A., Feng, B., et al. (2024). DeepSeek-V3 Technical Report. arXiv:2412.19437."
  - "DeepSeek-AI, Liu, A., Feng, B., et al. (2024). DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model. arXiv:2405.04434."
  - "Kwon, W., Li, Z., Zhuang, S., et al. (2023). Efficient Memory Management for Large Language Model Serving with PagedAttention. arXiv:2309.06180."
  - "Zheng, L., Yin, L., Xie, Z., et al. (2023). SGLang: Efficient Execution of Structured Language Model Programs. arXiv:2312.07104."
  - "Zhong, Y., Liu, S., Chen, J., et al. (2024). DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving. arXiv:2401.09670."
  - "Leviathan, Y., Kalman, M., Matias, Y. (2022). Fast Inference from Transformers via Speculative Decoding. arXiv:2211.17192."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP|04 — Distributed training, 3D/5D parallelism, and FSDP]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and model routing]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - inference
  - dynamic-inference
  - moe
  - nvlink
  - production-checklist
  - ai-assisted-kernels
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Dynamic inference, MoE routing, AI kernels, and production checklist

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]] · Theme: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering#Theme 3 — Inference at scale|Theme 3 — Inference at scale]] · Prev: [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]] · Next: [[AI/00_MOCs/MOC_AI|AI Engineering Master MOC]]

> [!abstract] Abstract
> A static serving configuration cannot satisfy tight latency and throughput objectives across mixed prompt lengths, bursty traffic, thermal variation, and sparse Mixture-of-Experts routing [1]. This chapter develops the runtime-adaptive layer of inference engineering from Fregly Chapters 19–20: routing requests across pre-sharded tensor/pipeline/hybrid instance pools, chunked-prefill scheduling with adaptive chunk sizing, confidence- and memory-driven precision and KV-cache compression, congestion-aware NVLink/NVSwitch scheduling, and MoE expert rebalancing and speculative routing [1]. It then examines AI-assisted kernel generation — AlphaTensor's discovered matrix-multiplication algorithms, DeepSeek-R1 generating CUDA attention kernels inside a verify-and-profile loop, and RL-tuned Triton programmers — as a force multiplier that still requires correctness and performance verification [1]. The chapter closes with a distilled, layered diagnostic checklist synthesized from Fregly Appendix A's 175+ items.

**In one sentence:** Production inference performance is a closed feedback loop — measure per-request and per-link telemetry, adapt parallelism, chunking, precision, cache placement, and expert placement in real time, and gate every AI-assisted kernel with automated correctness and profiling.

**If you remember only one thing:** Static optimizations raise the ceiling; adaptive scheduling decides how much of that ceiling each request actually receives, and every adaptive knob needs hysteresis, telemetry, and a safe fallback to avoid oscillation and tail-latency collapse.

> [!info] New to runtime-adaptive inference?
> Think of a highway with adjustable lanes and toll gates. During morning rush, the operator opens more fast lanes toward the city (prefill workers for prompt bursts) and meters on-ramps so cars already on the road are not stuck (admission control protecting TPOT). When an accident blocks one bridge, traffic is rerouted through other interchanges (congestion-aware NVSwitch routing and expert rebalancing). A traffic-control building with live cameras (NVML/DCGM, Nsight, TTFT/TPOT histograms) watches for jams, and the operator changes rules slowly enough that signals do not flap back and forth every second.

```mermaid
flowchart TD
    R["Incoming request: prompt length, output target, SLA class"] --> ROUTE{"Adaptive router: pick pre-sharded pool"}
    ROUTE -->|"short, latency-critical"| TP["TP-only low-latency pool"]
    ROUTE -->|"long prompt, high throughput"| HYB["TP + PP hybrid pool"]
    TP --> SCHED["Continuous batching scheduler"]
    HYB --> SCHED
    SCHED --> CHUNK{"Chunked prefill / decode-maximal decision"}
    CHUNK -->|"prefill chunk due"| PF["Prefill chunk 50-100 ms target"]
    CHUNK -->|"decode prioritized"| DEC["Decode batch with CUDA Graph"]
    PF --> ADAPT["Telemetry loop: latency, KV, power, links"]
    DEC --> ADAPT
    ADAPT -->|"memory pressure"| PREC["Dynamic precision / KV compression"]
    ADAPT -->|"link hotspot"| PLACE["Congestion-aware placement / expert rebalance"]
    ADAPT -->|"confidence change"| PREC
    ADAPT -.->|"feedback with hysteresis"| ROUTE
```

*Figure 1: The runtime-adaptive inference loop. Requests are routed to pre-sharded pools, batched with chunked prefill and decode-maximal scheduling, and continuously adjusted for precision, KV compression, and placement based on per-request, per-GPU, and per-link telemetry [1].*

## 1. Adaptive parallelism and pre-sharded instance pools

No single parallelism strategy is optimal for every request shape [1]. Tensor parallelism (TP) minimizes per-token latency by splitting each layer's compute across few GPUs with fast NVLink all-reduces; pipeline parallelism (PP) and hybrid TP+PP reduce per-GPU memory for very long prompts and high-throughput batches but add pipeline bubbles; expert parallelism (EP) splits sparse MoE experts across devices [1]. Fregly Chapter 19 maps traffic patterns to recommended strategies: short, latency-sensitive chat requests favor pure TP; long-prompt, high-throughput workloads favor TP+PP hybrids or large batched prefill pools; sparse MoE traffic uses expert parallelism with topology-aware placement [1].

A production engine instantiates **pre-sharded model pools** — separate deployments of the same model sharded with different TP/PP/EP configurations — and a lightweight router dispatches each request from runtime features: input sequence length, target output length, current GPU memory utilization, queue depth, and an SLA class [1]. The router's decision function can be expressed as selecting configuration $c^*$ maximizing a score subject to memory and latency constraints:

$$c^* = \arg\max_{c \in \mathcal{C}} \; \frac{\hat{r}_c(\lambda, T_p, T_d)}{p_{99}(\text{TTFT}_c) / S_{\text{TTFT}} + p_{99}(\text{TPOT}_c) / S_{\text{TPOT}}} \quad \text{s.t.} \quad M_c \le M_{\text{GPU}}$$

where $\mathcal{C}$ is the set of available pool configurations, $\hat{r}_c$ is predicted request throughput for arrival rate $\lambda$, prompt length $T_p$, output length $T_d$, $S_{\text{TTFT}}$ and $S_{\text{TPOT}}$ are latency SLOs, and $M_c$ is peak per-GPU memory for configuration $c$. Telemetry from GPU memory, compute utilization, and NVLink/NVSwitch traffic can also guide collapsing or expanding pipeline stages dynamically — fewer stages when long bubbles idle GPUs, more TP or PP when memory or compute bottlenecks appear [1].

DeepSeek-R1 illustrates the scale of the sharding choice: a sparse MoE model with roughly 680B total parameters that activates about 37B parameters per token across its experts [1][2]. Serving such a model at interactive latency requires sharding weights across many GPUs while keeping top-9-of-256 routing all-to-all traffic manageable; the model's reasoning-mode outputs are also much longer than typical chat, shifting traffic toward decode-heavy, KV-heavy batches [1][2].

| Inference traffic pattern | Recommended parallelism | Rationale | Main risk to control |
| --- | --- | --- | --- |
| Short prompt, short output, tight TPOT | Pure TP (within NVLink) | Minimizes per-token latency; small batch fits memory | TP all-reduce latency at high TP degree |
| Long prompt, compute-bound prefill burst | Prefill-heavy TP+PP hybrid or disaggregated prefill pool | Spreads long prompt compute and activations; high throughput | Pipeline bubbles; KV transfer to decode pool |
| High-throughput offline batch | Large batch with TP+PP; continuous batching | Maximizes tokens/s per GPU | Tail latency ignored unless SLO tracked |
| Sparse MoE model (e.g., DeepSeek-R1/V3) | Expert parallel + TP within node; data-parallel replicas | Experts fit only when split; only top-k active per token | All-to-all hotspots, load imbalance, stragglers |
| Very long context (100K+ tokens) | TP + PP + context parallel / KV offload | KV memory exceeds single GPU | Prefetch bandwidth and PCIe/NVLink contention |
| Bursty mixed traffic | Multiple pre-sharded pools + adaptive router | Each request matches its best sharding | Router overhead, pool underutilization, fragmentation |

*Table 1: Mapping inference traffic patterns to parallelism strategies and the dominant risk of each choice, synthesized from Fregly Chapter 19 and MoE serving practice [1][2][3].*

## 2. Adaptive batching and chunked-prefill scheduling

A long prefill monopolizes the GPU and stalls decode steps: a 10,000-token prefill run without chunking blocks the pipeline while queued decode requests wait [1]. **Chunked prefill** slices the prompt into smaller pieces and schedules interleaved decode batches between chunks so pipeline stages stay busy and latency-sensitive decodes make progress [1]. Fregly's rule of thumb: choose a chunk size such that one prefill chunk takes roughly 50–100 ms, which corresponds to a few thousand tokens depending on model size and hardware [1]. For a 10,000-token prompt split into five 2,000-token chunks, decode batches are interleaved between the five slices, smoothing GPU utilization and reducing head-of-line blocking [1].

The scheduler trade-off can be written as choosing chunk size $q$ to balance prefill completion latency against decode inter-token latency:

$$\text{TTFT} \approx \left\lceil \frac{T_p}{q} \right\rceil \cdot \frac{t_{\text{prefill}}(q)}{1 - \rho_{\text{decode}}}, \qquad \text{TPOT}_{\text{worst}} \approx t_{\text{decode}} + \Delta t_{\text{chunk}}(q)$$

where $T_p$ is prompt length, $t_{\text{prefill}}(q)$ is the time to run one chunk of $q$ tokens, $\rho_{\text{decode}}$ is the fraction of cycles allocated to decode work, $t_{\text{decode}}$ is the time for one decode step, and $\Delta t_{\text{chunk}}(q)$ is the prefill chunk duration that can delay a decode step. Larger $q$ makes prefill more efficient (higher arithmetic intensity, fewer scheduler transitions) but increases $\Delta t_{\text{chunk}}$ and worsens tail TPOT; smaller $q$ smooths TPOT at the cost of lower prefill throughput and more scheduling overhead [1].

Modern engines such as vLLM implement adaptive scheduling loops that choose between processing another prefill chunk or draining the decode queue based on live token queues, KV utilization, and occupancy, and support decode-maximal batching [1][4]. Fregly shows an adaptive scheduler that right-sizes the chunk to fill shared memory and occupancy: when overall GPU utilization drops below about 85% and prefill work is pending, the scheduler takes the largest pending prefill request and splits it into equal chunks, shrinking the chunk if occupancy is low and growing it if DRAM traffic is excessive [1]. Two implementation cautions matter: mixing very short and very long prompts in the same prefill batch wastes compute on padding and creates stragglers, and chunked prefill must account for positional encodings and attention masks so each chunk attends correctly to earlier chunks' KV [1].

```python
"""Discrete-event toy model of chunked prefill versus monolithic prefill (CPU-only)."""
from collections import deque

def simulate_queue(n_decode, decode_steps, prefill_tokens, chunk_size,
                   step_ms=10.0, prefill_ms_per_token=0.02):
    """Compare worst decode wait and prefill completion in a single GPU scheduler slot."""
    prefill_chunks = [min(chunk_size, prefill_tokens - s)
                      for s in range(0, prefill_tokens, chunk_size)]
    t = 0.0
    worst_decode_gap = 0.0
    last_decode_time = 0.0
    # Simple round-robin: decode batch between every chunk, one decode step per slot.
    for chunk in prefill_chunks:
        t += chunk * prefill_ms_per_token
        if decode_steps > 0:
            t += step_ms
            worst_decode_gap = max(worst_decode_gap, t - last_decode_time)
            last_decode_time = t
    return {"prefill_ms": round(t, 1), "worst_decode_gap_ms": round(worst_decode_gap, 1),
            "chunks": len(prefill_chunks)}

for chunk in (10_000, 5_000, 2_000, 1_000, 500):
    print(chunk, simulate_queue(n_decode=4, decode_steps=5, prefill_tokens=10_000,
                                chunk_size=chunk))
```

The toy model shows the core invariant: the total prefill work is roughly constant in tokens × per-token time, but a monolithic 10,000-token chunk creates a ~200 ms decode gap, while 2,000-token chunks cap the prefill-induced gap near 40 ms plus one decode step, trading slightly more scheduling transitions for much better tail TPOT [1].

> [!question]- Think first: A service sees TTFT p99 spike whenever a few 16K-token prompts arrive, while TPOT p99 is fine for short chats. The team proposes reducing TP degree to add more replicas. Why might chunked prefill plus admission control be the better first move?
> **Solution:** TTFT spikes come from one long prompt occupying the prefill pipeline and delaying its own completion (and subsequent prefills) for hundreds of milliseconds; reducing TP degree slows every request's compute and increases KV memory per GPU, potentially hurting both TTFT and throughput without addressing the interference. Chunked prefill bounds each chunk's occupancy and interleaves decode, while admission control or a separate long-prompt pool prevents a burst of 16K prompts from queuing ahead of short requests. If long prompts remain throughput-bound after that, disaggregating prefill onto dedicated pools or adding capacity to the prefill pool addresses the root cause [1][5].
>
> **Why:** Diagnose whether the bottleneck is head-of-line blocking or raw capacity; chunking fixes interference at constant capacity, and pool scaling fixes capacity only after interference is controlled.

## 3. Dynamic precision, confidence-gated kernels, and KV-cache compression

Modern tensor cores support FP8 and FP4 (with scaling formats such as MXFP8/NVFP4 on Blackwell-generation hardware), giving large memory-bandwidth and throughput gains in exchange for numerical error [1]. Fregly Chapter 19 describes **dynamic precision switching**: run the current token's forward pass at a baseline precision (for example FP16/BF16), inspect a confidence signal such as maximum softmax probability, output entropy, or logit variance, and choose the precision for subsequent steps — falling back to higher precision when uncertainty is high and using FP8/FP4 in confident regions such as boilerplate punctuation or list continuations [1]. Two mechanisms prevent quality collapse and flapping: keep sensitive layers (early embeddings and layers that process raw user inputs) at higher precision via layer-wise policies, and use **hysteresis** with separate enter and exit thresholds so the engine does not oscillate between precisions on noisy confidence signals [1].

Memory pressure is a second trigger: when the KV cache approaches a high fraction of GPU memory (for example 90%), the engine can compress new KV entries from INT8 to INT4 or retroactively re-quantize older entries, at the cost of quantization error in attention logits [1]. Because many inference stacks do not support mutating an initialized cache object in place, a practical policy generates tokens in chunks and switches the cache configuration at chunk boundaries (for example re-initializing a smaller-bit cache for the next chunk), or falls back to an offloaded cache when memory is exhausted [1]. **KV offloading** keeps only the active layer's KV on GPU and prefetches the next layer's cache from CPU memory asynchronously while writing back the previous layer, overlapping PCIe/NVLink-C2C transfer with compute; Fregly reports a typical throughput penalty of roughly 5–10% when offload is well overlapped, versus a latency collapse when transfers are serialized [1]. **Speculative KV prefetching** (for example SpeCache-style compressed KV prefetched ahead of the first decode step) reduces TTFT by moving reduced-precision KV for likely next tokens before they are demanded [1].

Precision and compression savings follow directly from byte width:

$$M_{\text{KV}}(b_q) = M_{\text{KV}}(\text{FP16}) \cdot \frac{b_q}{2}, \qquad \text{speedup}_{\text{mem}} \le \frac{2}{b_q} \quad \text{for bandwidth-bound decode}$$

where $b_q$ is bytes per KV element (1 for INT8/FP8, 0.5 for INT4/FP4) and the decode step is memory-bandwidth-bound reading KV. Halving bytes can approach a 2× reduction in KV read time, but actual end-to-end gain is capped by weights, activations, and launch overhead, and quality must be validated per layer, per model, and per task [1].

> [!warning] Technical rigor note
> Dynamic precision and KV quantization are approximate: low-probability tokens in a confident distribution can still be the only correct answer in a math or code task if the top probability is deceptively high, and quantization error compounds across layers and long contexts [1]. Always run task-specific evaluation sets (including long-context retrieval and structured output) before enabling FP4 KV or token-level precision switching; validate that the fallback path executes on the host/device intended, use separate enter/exit thresholds to avoid precision flapping, and keep a kill switch to baseline precision. The 5–10% offload penalty is workload-dependent and assumes pinned buffers and overlap; unoverlapped offload is far worse [1].

Confidence and memory pressure are both useful triggers, but each must be paired with an explicit fallback path and per-task quality measurement.

> [!question]- Think first: A model's max softmax probability is 0.97 on a token that turns out to be wrong in a unit test. Does that invalidate confidence-gated precision switching? What must the policy add?
> **Solution:** No — the confidence signal is a heuristic, not a correctness guarantee; a sharp distribution can still place the correct continuation outside the top token, especially in code where one character changes semantics. The policy must therefore validate precision modes on task-specific evaluations, keep early and output layers at higher precision, cap low-precision usage, and provide a rollback/kill switch. Hysteresis prevents flapping, but only correctness tests and conservative thresholds protect quality; if a task shows degradation, disable low precision for that task class [1].

## 4. Congestion-aware and topology-aware multi-GPU scheduling

Large inference systems increasingly run inside a single high-bandwidth rack domain: an NVIDIA GB200/GB300 NVL72 connects 72 Blackwell GPUs through a nonblocking NVLink/NVSwitch fabric with 18 NVLink ports per GPU, about 1.8 TB/s aggregate bidirectional bandwidth per GPU, and over 130 TB/s aggregate cross-sectional bandwidth for the rack [1]. Each NVLink 5 port carries about 100 GB/s bidirectional (50 GB/s per direction) [1]. Even inside one rack, bandwidth is finite per port and per switch: many-to-one traffic into one GPU, or all GPUs sending to all GPUs simultaneously in skewed patterns, oversubscribes ingress and builds queues; crossing beyond the rack onto InfiniBand or Ethernet adds roughly 5–10 µs per hop versus under 1 µs for an NVSwitch hop [1].

**Congestion-aware scheduling** monitors per-link utilization and adapts placement, routing, and collective waves [1]. The key steps: (1) query NVML/DCGM counters such as `nvmlDeviceGetNvLinkUtilizationCounter`, `nvidia-smi nvlink --status`, and Nsight Systems timelines to identify saturated links, hotspots, and unbalanced all-to-all patterns; (2) sample counters at a reasonable interval because enabling NVLink counters adds overhead [1]; (3) map model layers or expert groups to GPUs to minimize heavy communication across slow or congested paths — a graph-placement problem; (4) schedule communication waves so only a bounded number of heavy transfers run concurrently (Fregly notes 2–4 simultaneous large expert-gather or broadcast transfers is often a sweet spot before diminishing returns) [1]; (5) use topology-aware collective algorithms and hierarchical reductions where possible [1]. Fregly warns not to assume topology: query CUDA/NCCL topology APIs, Fabric Manager, or NVSwitch mapping tools at startup rather than inferring placement from node index [1].

```mermaid
flowchart LR
    subgraph Rack["NVL72 rack: 72 GPUs, 18 NVLink ports each"]
        G0["GPU 0"]
        G1["GPU 1"]
        G2["GPU 2"]
        G71["GPU 71"]
        subgraph SW["NVSwitch fabric"]
            S0["Switch plane A"]
            S1["Switch plane B"]
        end
        G0 <-->|"100 GB/s bidir per port"| S0
        G1 <-->|"many-to-one hotspot"| S0
        G2 <-->|"underused path"| S1
        G71 <-->|"1 hop, under 1 us"| S1
    end
    MON["NVML / DCGM counters + Nsight timeline"] --> SCHED["Congestion-aware scheduler"]
    SCHED -->|"reroute, delay, remap layers or experts"| Rack
    SCHED -->|"wave scheduling: 2-4 heavy transfers"| Rack
    Rack -.->|"per-link utilization telemetry"| MON
```

*Figure 2: Congestion-aware scheduling in an NVLink/NVSwitch rack. NVML/DCGM counters and Nsight timelines expose per-link hotspots; the scheduler responds by remapping work, inserting small delays, and limiting concurrent heavy transfers, while measurements feed back into the controller [1].*

> [!question]- Think first: A 72-GPU rack runs an all-to-all expert exchange in lockstep and shows NVLink link utilization near 100% with latency spikes, even though aggregate rack bandwidth is far from saturated. Explain the phenomenon and one scheduling fix.
> **Solution:** NVSwitch is nonblocking under balanced load, but finite port and switch capacity means a skewed pattern (many GPUs sending to the same peer or all GPUs transmitting simultaneously in bursts) creates queues and drops effective throughput even when the cross-sectional average is low. The fix is congestion-aware scheduling: inspect per-link NVML/DCGM counters, stagger or wave-schedule heavy collectives (for example limit to 2–4 concurrent large transfers), reroute/remap layers or experts to less-loaded GPUs, and use hierarchical exchange within local groups before crossing the fabric [1].
>
> **Why:** Aggregate bandwidth is not the same as deliverable bandwidth for a given pattern; per-link and per-switch ingress limits govern tail latency.

## 5. MoE expert rebalancing, regrouping, and speculative routing

In an MoE layer, every token is routed to its top-$k$ experts and dispatched over an all-to-all collective; static expert placement creates two pathologies: **hot experts** receive disproportionate token traffic and saturate their GPU's ingress/NVLink bandwidth, and **frequently co-activated experts** placed far apart force repeated long-path traffic across the fabric [1]. Fregly Chapter 19 describes three mitigations [1]:

- **Expert rebalancing:** periodically rearrange expert-to-GPU placement using logged routing statistics so popular experts move to less communication-heavy GPUs or are duplicated to split load, while co-activated expert pairs are co-located on the same GPU, node, or NVLink group; rebalancing moves gigabytes of weights and should run in scheduled maintenance windows or between runs [1].
- **Expert regrouping:** treat experts and their token-flow edges as a weighted graph, partition it with minimal cuts across the heaviest edges, and assign groups to GPUs/NVSwitch domains so most tokens' routing stays local; this makes communication topology-aware at the model architecture level [1].
- **Speculative expert routing:** predict which experts upcoming tokens will activate, send tokens to predicted experts early, and co-shuffle tokens/expert assignments ahead of time; wrong predictions waste work but good predictions reduce cross-node bandwidth — Fregly cites reductions of up to about 30% compared with static EP+TP [1].

A placement objective makes the trade-off explicit:

$$\min_{\pi} \; \sum_{e,f} W_{ef} \, d\left(\text{GPU}(\pi(e)),\, \text{GPU}(\pi(f))\right) + \eta \max_g \sum_{e:\text{GPU}(\pi(e))=g} L_e$$

where $\pi$ maps each expert $e$ to a GPU, $W_{ef}$ is the token co-activation weight between experts $e$ and $f$, $d(\cdot,\cdot)$ is the communication cost between two GPU placements (small within a GPU, larger across NVSwitch hops, largest across racks), $L_e$ is the token load of expert $e$, and $\eta$ penalizes the maximum per-GPU load so hot experts are spread or replicated [1]. Exact optimization is hard, so production systems use graph partitioning heuristics plus online load-balancing bias (as in DeepSeek-V3's auxiliary-loss-free balancing) [3].

```python
"""Toy MoE expert placement: greedy load-balanced graph partition (CPU-only)."""
import numpy as np

# 8 experts, co-activation weights from logged routing traces, 2 GPUs (capacity-balanced).
W = np.array([
    [0, 9, 2, 0, 1, 0, 0, 0],
    [9, 0, 3, 0, 0, 1, 0, 0],
    [2, 3, 0, 7, 0, 0, 0, 0],
    [0, 0, 7, 0, 2, 0, 0, 0],
    [1, 0, 0, 2, 0, 8, 1, 0],
    [0, 1, 0, 0, 8, 0, 2, 0],
    [0, 0, 0, 0, 1, 2, 0, 7],
    [0, 0, 0, 0, 0, 0, 7, 0],
], dtype=float)
loads = np.array([50, 48, 30, 28, 45, 44, 20, 18], dtype=float)

def cut_cost(assign, W):
    cost = 0.0
    for i in range(len(W)):
        for j in range(i + 1, len(W)):
            if assign[i] != assign[j]:
                cost += W[i, j]
    return cost

def max_load(assign, loads, n_gpus=2):
    return max(loads[assign == g].sum() for g in range(n_gpus))

# Greedy: assign each expert to GPU minimizing cut increase + load imbalance penalty.
order = np.argsort(-loads)
assign = -np.ones(len(W), dtype=int)
for e in order:
    best_g, best_score = 0, float("inf")
    for g in range(2):
        trial = assign.copy(); trial[e] = g
        score = cut_cost(np.where(trial < 0, 0, trial), W) * 1.0
        score += 0.05 * (max_load(np.where(trial < 0, 0, trial), loads) ** 2)
        if score < best_score:
            best_g, best_score = g, score
    assign[e] = best_g
print("assignment:", assign.tolist(), "cut:", cut_cost(assign, W),
      "loads per GPU:", [float(loads[assign == g].sum()) for g in range(2)])
# Compare with naive contiguous split.
naive = np.array([0, 0, 0, 0, 1, 1, 1, 1])
print("naive cut:", cut_cost(naive, W),
      "naive loads:", [float(loads[naive == g].sum()) for g in range(2)])
```

## 6. AI-assisted kernel generation: AlphaTensor, DeepSeek-R1, and RL-tuned Triton

Fregly Chapter 20 frames AI-assisted optimization as a force multiplier at three levels [1]. At the algorithmic level, Google DeepMind's **AlphaTensor** (2022) formalized the search for fast matrix-multiplication algorithms as a single-player game solved with reinforcement learning; it rediscovered Strassen's 2×2 subquadratic algorithm and found improved algorithms for larger matrices, including a method tuned to NVIDIA V100 that multiplied large matrices 10–20% faster than the era's cuBLAS in experiments [1]. AlphaTensor's algorithms remained experimental at the time of the book, not integrated into mainstream cuBLAS, but the lesson is that algorithmic search can produce gains comparable to a hardware upgrade [1].

At the CUDA-kernel level, NVIDIA paired **DeepSeek-R1** with its "CUDA Ninjas" workflow: R1 was given a prompt asking for an attention kernel with relative positional encodings and a 15-minute inference-time budget, and each generated kernel was compiled, correctness-checked against a reference, and benchmarked; performance feedback was fed into the next generation prompt in a generate → verify → feedback → iterate loop [1][2]. Fregly reports that the generated attention kernels achieved 1.1×–2.1× speedups over PyTorch FlexAttention across attention patterns including causal and long-document masks, were correct on 100% of basic Level-1 KernelBench tests and 96% of complex Level-2 tests, and still needed human oversight and a robust test suite for rare edge cases [1]. At the Triton level, Predibase applied Group Relative Preference Optimization (GRPO) to fine-tune a 32B-parameter Qwen2.5-Coder model on PyTorch-to-Triton kernel tasks using a reward for compiling, producing correct results, and running faster than baseline: after roughly 5,000 training steps the model produced working kernels about 40% of the time, with some generated Triton kernels up to 3× faster than baseline [1].

The engineering contract for AI-generated kernels has four mandatory gates: (1) **correctness** against a reference implementation on randomized and adversarial shapes (including tails and boundary masks), with tolerance checks in the target dtype; (2) **numerical stability** (attention scaling factors, reduction order, FP8/FP4 scaling); (3) **performance measurement** with real profilers (Nsight Compute occupancy, memory throughput, stalls) across representative shapes, not a single benchmark; and (4) **maintainability and provenance** — keep the generation/verification script, prompts, model version, and test suite in version control so the kernel can be regenerated and audited [1].

```python
"""Pseudo-harness for validating an AI-generated kernel candidate (conceptual)."""
def verify_kernel(reference_fn, candidate_fn, shape_sets, atol=2e-2, rtol=2e-2):
    import torch
    results = []
    for shapes in shape_sets:
        x = torch.randn(*shapes, device="cuda", dtype=torch.bfloat16)
        ref = reference_fn(x).float()
        out = candidate_fn(x).float()
        ok = torch.allclose(out, ref, atol=atol, rtol=rtol)
        # Also check NaN/Inf and extreme-mask cases before timing.
        finite = torch.isfinite(out).all().item()
        results.append({"shape": shapes, "correct": bool(ok), "finite": bool(finite)})
    return results

# In practice, run verify_kernel before benchmarking; a kernel that is fast on one
# shape can be wrong on tail shapes or numerically unstable at long sequence lengths.
print("Gate order: compile -> correctness on all shape buckets -> numerics -> profile -> rollout.")
```

> [!question]- Think first: An AI-generated FlashAttention variant benchmarks 1.6× faster than the library kernel at sequence length 4096 but loses accuracy at length 8192 with odd head dimensions. What does this reveal about the generation loop, and how should the pipeline change?
> **Solution:** The generation loop optimized for the single benchmark distribution it was scored on (length 4096, regular shapes), so the reward signal overfit to that shape and missed a boundary/tail case; the 1.6× speedup is not production-valid until correctness holds across the full shape and mask space. Change the pipeline to include an expanded verification suite covering sequence lengths, head dimensions, causal/sliding masks, and tail tiles in the reward/feedback loop before performance scoring; add numerical tolerance checks in FP16/BF16 and a fallback to the reference kernel for unsupported shapes; and profile with Nsight to confirm the speedup is not from skipped work or reduced precision [1].
>
> **Why:** Automated kernel search is only as good as its verifier; correctness and numerical stability must be hard constraints, with performance as a secondary objective across representative shapes.

## 7. The AI Systems Performance Engineering diagnostic checklist (distilled)

Fregly Appendix A lists 175+ checklist items grouped into mindset, reproducibility, system architecture, multi-GPU scaling, OS and drivers, GPU resource management, I/O, data pipelines, profiling, GPU programming, kernel scheduling, mixed precision, advanced algorithms, distributed training, inference serving, multinode inference, power/thermal, and resilience [1]. The distilled version below keeps the highest-leverage diagnostic items organized by the layer where you inspect them.

| Layer | Diagnostic check | Typical fix / command or metric |
| --- | --- | --- |
| Mindset and process | Optimize the expensive first: find the top runtime contributors before micro-tuning; profile before and after every change; version-control configs and benchmark the change on representative workloads [1] | Roofline + flame graph; track goodput deltas; regression tests in CI |
| Hardware and system architecture | Match accelerator memory/bandwidth to model; map NVLink/NVSwitch domains and NUMA; check power, thermal throttling, and cooling headroom; design for goodput not peak FLOPS [1] | `nvidia-smi -q`, `nvidia-smi topo -m`, DCGM power/thermal counters, Fabric Manager |
| Operating system and drivers | Use HPC-tuned kernel, disable swap, enable transparent hugepages, set `memlock` limits, NUMA affinity, IRQ affinity for NICs/GPUs, latest driver/CUDA stack, MIG persistence where used [1] | `numactl`, `ulimit -l`, `sysctl`, `nvidia-persistenced`, container `--gpus`/capabilities |
| GPU resource management and scheduling | Topology-aware job placement; MIG for isolation, MPS for small-kernel sharing; lock clocks for reproducibility when appropriate; monitor ECC and clock/power state [1] | `nvidia-smi mig`, `nvidia-smi clocks`, `nvidia-smi -lgc`, DCGM profiling metrics |
| Storage and I/O | Pin host memory, overlap H2D/D2H with compute, use NVMe/parallel filesystems, shard large datasets into contiguous formats (WebDataset/Parquet/RecordIO), tune checkpoint frequency, use async checkpointing/GPUDirect Storage [1] | `dd`/`fio` bandwidth, Nsight Systems copy timeline, checkpoint wall time as % of step |
| Data pipelines | Prefetch with pinned buffers and `num_workers`, parallelize transforms, cache and shard data, avoid Python per-sample loops and tiny files, apply augmentations on GPU where possible [1] | DataLoader wait ratio, CPU `perf`, host-to-device timeline, input pipeline bubbles |
| Profiling and observability | Use NVTX ranges across PyTorch/Nsight; inspect per-kernel Nsight Compute stalls, achieved occupancy, sectors/request; check Nsight Systems GPU gaps; monitor memory, network, disk, and tail latency; set alerts and regression tests [1] | `nsys profile`, `ncu --set full`, `torch.profiler`, `perf`, HTA/Perfetto, DCGM + Prometheus |
| GPU programming and memory hierarchy | Coalesce and align global loads, maximize shared-memory reuse and avoid bank conflicts, minimize transfers and temporary allocations, overlap copies with computation, use cooperative groups, tune occupancy vs registers/shared memory, inspect SASS/PTX [1] | `ncu` sectors/request, shared-memory bank conflicts, achieved occupancy, stall reasons |
| Kernel scheduling and execution | Fuse small kernels, prefer CUDA Graphs for repeated launches, persistent kernels for many tiny tasks, evaluate thread block clusters/DSMEM, minimize unnecessary syncs, consider dynamic parallelism [1] | Launch gaps in Nsight Systems, CUDA Graph replay benchmark, SM-active % |
| Precision and arithmetic | Use mixed precision with BF16 on modern hardware, FP8/FP4 with scaling where validated, Tensor Cores/TMA, activation checkpointing and gradient accumulation, structured sparsity, fusing scaling into GEMM epilogues [1] | Tensor Core pipe utilization, numerical regression tests, memory savings per precision mode |
| Distributed training and networking | Overlap communication and compute, use RDMA/GPUDirect and tuned NCCL topologies, gradient accumulation on slow networks, no oversubscription, tune DDP buckets, choose ZeRO/FSDP/TP/PP/EP per bytes/param and topology [1] | NCCL all-reduce bandwidth test, Nsight Systems comm timeline, HTA distributed trace, goodput per step |
| Inference and serving | Disaggregate prefill/decode when interference dominates, use continuous batching and chunked prefill, PagedAttention/RadixAttention, KV offload/prefetch, speculative decoding where acceptance is high, admit against SLOs, warm up CUDA Graphs/caches, monitor p50/p95/p99 [1] | TTFT/TPOT percentiles, goodput, KV utilization/hit rate, queue depth, tokens/s per GPU |
| Multinode and MoE inference | Topology-aware expert placement and rebalancing, regroup co-activated experts, limit simultaneous heavy transfers, hierarchical all-to-all/reductions, hot-expert replication, monitor per-link counters [1] | NVML NVLink counters, `nvidia-smi nvlink --status`, all-to-all trace, expert load skew |
| Power, thermal, and resilience | Monitor thermals/clocks, energy-aware power management, consolidation, cooling, checkpoint and restart preemption handling, fault tolerance and automated recovery; test failover [1] | DCGM thermal/power, preemption rate, restart time, chaos test results |

*Table 2: Distilled AI Systems Performance Engineering diagnostic checklist organized by hardware, operating system, storage, kernels, distributed training, inference serving, and operations layers; items synthesize Fregly Appendix A and the preceding chapters [1].*

## 8. Bad versus good: an adaptive inference rollout

**Bad:** A serving team hard-codes one TP=8 deployment, keeps a fixed 8,000-token prefill chunk, enables FP4 KV globally to save memory, places all MoE experts contiguously by ID, and accepts every request until queues explode. Under a burst of long prompts, TTFT p99 explodes because each prefill blocks the GPU for hundreds of milliseconds; a few hot experts saturate one NVSwitch path; FP4 KV breaks long-context numeric answers; and GPU utilization looks high while goodput collapses because every request misses its SLO.

**Good:** The team profiles the traffic mix and deploys two pre-sharded pools (low-latency TP for short chats, TP+PP hybrid for long prompts) with a router keyed on prompt length and SLA class. Chunked prefill targets 50–100 ms chunks with decode-maximal interleaving, measured TTFT/TPOT histograms drive adaptive chunk sizing, and admission control bounds in-flight requests. Dynamic precision uses hysteresis and layer-aware policy with task-specific evals, KV compression triggers only near memory pressure, and pinned offload prefetches layer by layer. Expert placement is graph-partitioned from routing traces with periodic maintenance-window rebalancing, NVML counters trigger wave throttling near link hotspots, and every adaptive change is logged with a safe baseline fallback. Goodput within SLO rises despite moderate utilization rather than pegged saturation.

## Key takeaways

- Adaptive serving routes each request across pre-sharded TP, PP, hybrid, and expert-parallel pools based on prompt length, output length, memory pressure, and SLO class rather than using one static configuration [1].
- Chunked prefill splits long prompts into 50–100 ms chunks interleaved with decode batches, bounding head-of-line blocking while keeping pipeline stages busy; vLLM-style adaptive schedulers right-size chunks from occupancy and queue state [1][4].
- Dynamic precision switches between FP8/FP4 and higher precision based on confidence (max softmax probability, entropy, logit variance) with hysteresis and layer-wise safeguards; KV compression and pinned asynchronous offload trade accuracy and bandwidth for capacity [1].
- NVLink/NVSwitch rack domains are highly connected but finite: many-to-one traffic and simultaneous all-to-all patterns oversubscribe ingress, so schedulers monitor NVML/DCGM per-link counters, remap work, and bound concurrent heavy transfers [1].
- MoE serving is limited by all-to-all hotspots and routing skew; rebalance hot experts, regroup co-activated experts via graph partitioning, and consider speculative expert routing with measured hit rates [1][3].
- AI-assisted kernel workflows (AlphaTensor, DeepSeek-R1 iterative generation, RL-tuned Triton) can yield large speedups (1.1×–2.1× over FlexAttention; up to 3× for RL-tuned Triton in reported cases) but require hard correctness, numerical, shape-coverage, and profiling gates before production [1][2].
- The diagnostic checklist should be applied layer by layer with measurement evidence: profile the expensive first, fix the bottleneck at its layer, verify with profilers and SLO metrics, and keep a regression suite [1].

## Chapter exam

Pass bar: solve at least 6 of 8 with notes and AI closed. Study plan: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]].

### Question 1

A service receives 40% short requests (200 prompt tokens, 400 output tokens) and 60% long requests (8,000 prompt tokens, 500 output tokens). Explain why a single TP=8 pool is suboptimal and outline a two-pool routing policy with the metric that decides when to expand each pool.

> [!success]- Show solution
> **Answer:** Short requests are latency-bound and benefit from low-latency TP with small batches; long requests are prefill-compute-heavy and cause head-of-line blocking with short requests if co-scheduled, and a single TP=8 pool either forces long prompts to compete with short decodes or wastes memory/communication bandwidth. Deploy a low-latency TP pool for short requests and a TP+PP (or disaggregated prefill) pool for long prompts, routing by prompt length and SLA class. Monitor p99 TTFT/TPOT and queue wait per pool; expand the pool whose SLO utilization (for example predicted p99 latency / SLO, or request queue depth times service time) approaches the limit, and prewarm CUDA Graphs/caches for expected batch buckets.
>
> **Why:** Traffic classes stress different bottlenecks — short decodes need low per-token latency and batching, long prompts need prefill compute and memory capacity — so separating them prevents interference; telemetry per pool reveals which resource to scale.

### Question 2

A 12,000-token prompt arrives with TTFT SLO 800 ms on a GPU where prefill runs 0.06 ms/token and decode steps take 12 ms with 4 active sequences sharing the GPU. Compare TTFT and worst decode gap for monolithic prefill versus chunk size 2,000 tokens assuming each chunk is followed by one decode step.

> [!success]- Show solution
> **Answer:** Monolithic prefill time $= 12{,}000 \times 0.06 = 720$ ms; plus one decode step 12 ms → TTFT ≈ 732 ms (close to the 800 ms SLO but decode is blocked for 720 ms, causing a huge decode gap and TPOT spike). With 2,000-token chunks: six chunks, each $2{,}000 \times 0.06 = 120$ ms, each followed by a 12 ms decode step: total prefill + interleaved decodes $= 6 \times (120 + 12) = 792$ ms → TTFT ≈ 792 ms (borderline against 800 ms SLO; if chunk target is 50–100 ms, choose 1,000-token chunks at 60 ms). Worst decode gap drops from ~720 ms to ~132 ms (chunk + decode step), so tail TPOT is dramatically better for a modest TTFT increase; the team should reduce chunk size to ~1,000 tokens to put prefill chunks in the 50–100 ms target and leave SLO headroom.
>
> **Why:** Chunking redistributes prefill latency into interleaved slices: total prefill work is nearly unchanged, but decode tail latency is bounded by one chunk plus one decode step instead of the full prompt.

### Question 3

A decode engine's KV cache is 90% full at 4-bit quantization; changing to FP8 halves capacity usage but degrades accuracy on a long-context benchmark. Describe a safe dynamic policy and the measurement plan before enabling it.

> [!success]- Show solution
> **Answer:** Do not switch precision globally without evidence. Use a baseline FP16/BF16 cache, define memory-pressure and confidence triggers, and switch at chunk boundaries (re-initializing the cache configuration per chunk) with hysteresis; keep rollback to FP8/FP16 if evaluation shows degradation. Before rollout, evaluate on task-specific sets including long-context retrieval, math/code, and structured output comparing FP16 vs FP8 vs INT4/FP4 at the target context lengths and concurrency; measure accuracy delta, TTFT/TPOT, memory headroom, and failure rate. If memory pressure is the trigger, first try prefix caching reuse, evicting idle sessions, offloading inactive KV to pinned CPU memory with prefetch, or admission control before degrading active KV numerics; reserve low precision for confident, low-risk tokens/layers and disable on tasks that fail the benchmark.
>
> **Why:** Quantization error compounds over long contexts and layers; dynamic policies need behavioral triggers, chunk-level fallback points, hysteresis, and task-level accuracy gates, not just memory math.

### Question 4

An NVL72 MoE inference job shows GPU 17's NVLink ingress at 98% while other GPUs are at 35–50%, and top-8 routing traces show 3 of 256 experts receive 28% of tokens. Diagnose the bottleneck and propose three ordered mitigations.

> [!success]- Show solution
> **Answer:** The bottleneck is a many-to-one hotspot: hot experts placed on GPU 17 attract all-to-all token traffic from many peers, oversubscribing its NVLink ingress (each port is finite; NVSwitch is nonblocking only under balanced loads). Ordered mitigations: (1) immediately reduce concurrent heavy transfers and insert wave scheduling/delays, and route requests so the hot experts' traffic spreads; (2) rebalance expert placement during a maintenance window — duplicate/migrate the three hot experts to underutilized GPUs and co-locate frequent peers on the same NVSwitch domain; (3) enable or improve load balancing (auxiliary-loss-free bias or capacity factor tuning in the router) and graph-partition expert placement from routing traces; in the longer term consider speculative expert routing or hierarchical all-to-all to cut cross-node traffic. Monitor NVML per-link utilization, all-to-all latency, expert token skew, and dropped tokens after each change.
>
> **Why:** A single hot expert converts balanced all-to-all into many-to-one congestion; mitigation must combine transient traffic shaping (waves), placement/duplication, and routing load balance rather than adding GPUs blindly.

### Question 5

Evaluate the claim: "An AI-generated attention kernel is 1.6× faster than the library kernel on a single 4096-token shape, so we can replace the library kernel in production." List the four gates you require and one specific failure the claim may hide.

> [!success]- Show solution
> **Answer:** The claim is insufficient evidence. Required gates: (1) correctness across randomized and adversarial shapes (sequence lengths, head dimensions, causal/sliding masks, batch sizes, tail tiles) against a reference with tight dtype-appropriate tolerances; (2) numerical stability (no NaN/Inf, scaling factors, reduction order, FP8 scaling); (3) profiling across representative shapes/batch sizes with Nsight Compute (occupancy, memory throughput, stalls) to confirm real speedup rather than skipped work; (4) maintainability/provenance and fallback: versioned prompt/model/test suite and fallback to library kernel for unsupported shapes. The 1.6× result may hide overfitting to one shape, an incorrect mask or relative-position encoding path, reduced numerical accuracy, or missing tail handling that fails on odd head dimensions/long sequences; the DeepSeek-R1 example achieved 96% rather than 100% on complex KernelBench cases, showing residual risk.
>
> **Why:** Automated generation optimizes the verifier's measured objective; production rollout requires shape-complete correctness, numerical rigor, profiling evidence, and safe fallback.

### Question 6

Using AlphaTensor, DeepSeek-R1/CUDA Ninjas, and Predibase RL results from the chapter, explain the difference between algorithmic search, inference-time generation with verification, and learned kernel generation with RL rewards. Give one risk unique to each.

> [!success]- Show solution
> **Answer:** AlphaTensor uses RL to search over algebraic matrix-multiplication algorithms, discovering Strassen-like decompositions and a V100-specific algorithm 10–20% faster than cuBLAS in experiments; unique risk: experimental algorithms may lack general numerical stability, hardware-library integration, and broad-shape validation (not in mainstream cuBLAS at book time). DeepSeek-R1/CUDA Ninjas uses inference-time reasoning to generate CUDA kernel code inside a generate → compile/verify → benchmark → feedback loop, achieving 1.1×–2.1× over FlexAttention with 100% Level-1 and 96% Level-2 correctness; unique risk: residual wrong cases in complex tasks and dependence on the verifier/test-suite quality plus human oversight. Predibase GRPO fine-tunes a 32B model on Triton tasks with reward for compile + correctness + speed, reaching ~40% working kernels after ~5,000 steps and up to 3× speedup; unique risk: reward hacking or low success rates, overfitting to benchmark tasks, and maintenance/provenance challenges.
>
> **Why:** The three approaches act at different layers — mathematical search, inference-time code reasoning, and parameter-level RL — so their validation risks differ; all require automated verification and profiling before deployment [1].

### Question 7

A team applying the diagnostic checklist reports 95% SM utilization, 90% GPU memory, stable TPOT, and rising TTFT during peak hours. Walk through the checklist layers to identify likely root causes and give one check and one fix at each of serving, distributed/MoE, and observability layers.

> [!success]- Show solution
> **Answer:** High utilization with stable TPOT and rising TTFT indicates the prefill path or routing/queuing is the bottleneck, not raw compute efficiency. Serving layer: check chunked-prefill chunk size, queue wait and admission concurrency, and whether long prompts share a pool with short chats or prefill is not chunked; fix by shrinking prefill chunks toward 50–100 ms, enabling decode-maximal interleaving, adding a prefill pool or admission control, and using CUDA Graphs for decode. Distributed/MoE layer: check per-link NVLink/NVSwitch utilization, all-to-all latency, and expert load skew; fix by limiting simultaneous heavy transfers, rebalancing/duplicating hot experts, and placing co-activated experts locally. Observability layer: add NVTX markers around prefill chunk, routing, and KV transfer, track p95/p99 TTFT/TPOT separately per pool and request class, and alert on queue depth and link saturation; use Nsight Systems/DCGM to correlate timeline gaps with telemetry rather than optimizing blindly on average utilization.
>
> **Why:** Average utilization hides which resource is saturated; walking layer by layer matches the observed symptom (TTFT rising, TPOT stable) to prefill queuing, network hotspots, and missing per-class observability [1].

### Question 8

Design a rollback-safe policy for enabling token-level dynamic precision switching (FP16 baseline, FP8/FP4 fast path) in a customer-facing code assistant. Include triggers, hysteresis, safety rails, and the metrics you would gate rollout on.

> [!success]- Show solution
> **Answer:** Triggers: compute a confidence signal after a baseline forward pass — maximum softmax probability, output entropy, and/or logit variance — and choose FP8/FP4 for subsequent tokens only when confidence exceeds a high threshold; trigger fallback when entropy rises or resource pressure changes. Hysteresis: use separate enter and exit thresholds (for example enter low precision when max probability > 0.95 for N consecutive steps, exit when < 0.85) to prevent flapping. Safety rails: keep early layers, embedding/output projections, and any structured code-structure tokens at higher precision, cap the fraction of steps allowed in FP4, keep a kill switch to pure FP16, validate on a task-specific evaluation suite (unit tests, code execution pass@1, long-context edit tasks), and log precision mode transitions with request metadata. Rollout gate metrics: code correctness/execution pass rate and benchmark score delta (must stay within tolerance), TTFT/TPOT and tokens/s improvement, precision-mode transition rate, NaN/Inf rate, and memory/power headroom; canary a small traffic fraction with automatic rollback if quality or latency regresses.
>
> **Why:** Dynamic precision is approximate and confidence signals can be miscalibrated; per-token switching needs hysteresis, layer-level safeguards, task-specific evaluation, and telemetry so a latency win never comes at the cost of silent correctness loss [1].

## References

[1] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Chapters 19–20 (dynamic and adaptive inference optimizations, congestion-aware NVLink/NVSwitch scheduling, MoE expert rebalancing, AI-assisted kernel generation) and Appendix A (175+ item performance checklist) — primary source for this chapter.

[2] DeepSeek-AI, Daya Guo, Dejian Yang, et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — reinforcement-learning-trained reasoning model used in the CUDA kernel generation case study and as a sparse MoE serving example.

[3] DeepSeek-AI, Aixin Liu, Bei Feng, et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — 671B-parameter MoE with 37B active parameters, auxiliary-loss-free load balancing, and communication-overlapped DualPipe scheduling.

[4] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, Ying Sheng, Lianmin Zheng, Cody Hao Yu, Joseph E. Gonzalez, Hao Zhang, Ion Stoica (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — vLLM's paged KV-cache management and continuous/chunked-prefill scheduling foundations.

[5] Yinmin Zhong, Shengyu Liu, Junda Chen, et al. (2024). *DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving.* arXiv:2401.09670. https://arxiv.org/abs/2401.09670 — disaggregated prefill/decode serving optimized for goodput under TTFT and TPOT SLOs.

[6] Lianmin Zheng, Liangsheng Yin, Zhiqiang Xie, et al. (2023). *SGLang: Efficient Execution of Structured Language Model Programs.* arXiv:2312.07104. https://arxiv.org/abs/2312.07104 — RadixAttention prefix reuse and structured-generation execution for serving engines.

[7] Yaniv Leviathan, Matan Kalman, Yossi Matias (2022). *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. https://arxiv.org/abs/2211.17192 — draft-and-verify speculative decoding referenced in the serving checklist.

**Next chapter:** Return to the [[AI/00_MOCs/MOC_AI|AI Engineering Master MOC]] to continue across the AI curriculum.
