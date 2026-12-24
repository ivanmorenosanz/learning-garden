---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 12–13."
  - "Rajbhandari, S., Rasley, J., Ruwase, O., et al. (2019). ZeRO: Memory Optimizations Toward Training Trillion Parameter Models. arXiv:1910.02054."
  - "Zhao, Y., Gu, A., Varma, R., et al. (2023). PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel. arXiv:2304.11277."
  - "Shoeybi, M., Patwary, M., Puri, R., et al. (2019). Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism. arXiv:1909.08053."
  - "Liu, H., Zaharia, M., Abbeel, P. (2023). Ring Attention with Blockwise Transformers for Near-Infinite Context. arXiv:2310.01889."
  - "DeepSeek-AI, Liu, A., Feng, B., et al. (2024). DeepSeek-V3 Technical Report. arXiv:2412.19437."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/03_Intra_Kernel_Pipelining_Warp_Specialization_And_CUDA_Graphs|03 — Intra-kernel pipelining, warp specialization, and CUDA Graphs]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA, Roofline, and distributed training]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - distributed-training
  - zero
  - fsdp
  - tensor-parallelism
  - pipeline-parallelism
  - context-parallelism
  - expert-parallelism
created: 2026-12-24
updated: 2026-12-24
---

# 04 — Distributed training, 3D/5D parallelism, and FSDP

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]] · Theme: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering#Theme 2 — GPU kernels and compilers|Theme 2 — GPU kernels and compilers]] · Prev: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/03_Intra_Kernel_Pipelining_Warp_Specialization_And_CUDA_Graphs|03 — Intra-kernel pipelining, warp specialization, and CUDA Graphs]] · Next: [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]]

> [!abstract] Abstract
> Training a modern language model requires partitioning parameters, gradients, optimizer states, activations, and the sequence dimension across thousands of accelerators without flooding the interconnect [1]. This chapter derives the exact memory and communication accounting for the major parallel decompositions: data parallelism with gradient all-reduce, ZeRO stages 1–3 that shard optimizer states, gradients, and parameters [2], PyTorch FSDP's fully sharded implementation with all-gather forward and reduce-scatter backward [3], Megatron-LM tensor parallelism and 1F1B pipeline parallelism [4], Ring Attention context parallelism for long sequences [5], and Mixture-of-Experts expert parallelism with DeepSeek-V3's load balancing and DualPipe overlap [6]. A runnable Python 5D-parallelism calculator combines these models to pick a configuration that fits a target GPU memory budget and quantifies its communication cost.

**In one sentence:** Distributed training is a memory–bandwidth optimization: shard every per-parameter state that does not fit, replicate only what communication latency permits, and overlap each collective with the computation whose outputs it needs.

**If you remember only one thing:** For mixed-precision Adam, every parameter costs about 16 bytes of state (2 weight + 2 gradient + 4 FP32 master + 8 Adam moments), so the decision between DDP, ZeRO-1/2/3, tensor, pipeline, context, and expert parallelism is decided first by arithmetic on per-rank bytes and second by the bandwidth of the interconnect that exchanges them.

> [!info] New to distributed training?
> Imagine a group of students preparing a giant banquet. Data parallelism gives every student the full cookbook and a different set of ingredients; they all cook the same recipe and compare notes at the end (gradient all-reduce). That works until the cookbook itself is too heavy to copy: ZeRO and FSDP tear the cookbook into pages each student keeps, and the group assembles pages temporarily when needed (all-gather) and re-collects corrections afterward (reduce-scatter). Tensor parallelism splits each recipe step across students who pass bowls back and forth every step; pipeline parallelism assigns whole chapters to different students who pass dishes down the line; context parallelism splits a very long ingredient list so each student reads a slice while sharing notes in a ring; expert parallelism assigns specialty chefs and routes each order to only the needed specialists.

```mermaid
flowchart TB
    subgraph Mesh["Logical 5D parallelism mesh (ranks mapped to GPUs and nodes)"]
        subgraph DP["Data Parallel / FSDP replica group"]
            subgraph TP["Tensor Parallel group: split each layer"]
                T0["GPU 0: shard of every weight"]
                T1["GPU 1: shard of every weight"]
            end
            subgraph PP["Pipeline stages: split layers"]
                P0["Stage 0 layers 0..L/2"]
                P1["Stage 1 layers L/2..L"]
            end
            subgraph CP["Context Parallel: split sequence tokens"]
                C0["Rank 0: tokens 0..S/2"]
                C1["Rank 1: tokens S/2..S"]
            end
            subgraph EP["Expert Parallel: route tokens to experts"]
                E0["Experts 0..63"]
                E1["Experts 64..127"]
            end
        end
    end
    DP -->|"all-reduce / reduce-scatter gradients"| DP
    TP -->|"2 all-reduce per layer forward and backward"| TP
    PP -->|"point-to-point activations 1F1B"| PP
    CP -->|"ring K/V blocks with online softmax"| CP
    EP -->|"all-to-all dispatch and combine"| EP
```

*Figure 1: The 5D parallelism space. Data parallelism (including ZeRO/FSDP sharding) splits the batch, tensor parallelism splits each layer's weights, pipeline parallelism splits layers into stages, context parallelism splits the sequence, and expert parallelism splits MoE experts; production jobs compose these dimensions so each collective stays on the fastest available interconnect [1]–[6].*

## 1. Per-parameter memory accounting and ZeRO stages

A parameter's training-state footprint in mixed-precision Adam is the foundation of every fit calculation [1][2]:

$$M_{\text{param}} = b_{\text{param}} + b_{\text{grad}} + b_{\text{master}} + b_{m} + b_{v}$$

where $b_{\text{param}}=2$ bytes for a BF16/FP16 weight used in forward/backward, $b_{\text{grad}}=2$ bytes for the gradient in the same dtype, $b_{\text{master}}=4$ bytes for the FP32 master weight, and $b_m=b_v=4$ bytes for the FP32 first and second Adam moments, giving $M_{\text{param}} = 16$ bytes per parameter. For a 7B-parameter model this is $7\times10^9 \times 16 = 112$ GB before activations, which already exceeds an 80 GB GPU even with batch size 1 [1].

Data parallelism (DDP) replicates all 16 bytes per parameter on every GPU. ZeRO partitions the states across $N$ data-parallel ranks in three cumulative stages [2]: ZeRO-1 shards optimizer states (master weights plus Adam moments, 12 bytes/param), ZeRO-2 also shards gradients (2 bytes/param), and ZeRO-3 also shards parameters (2 bytes/param). Per-rank parameter-state memory is therefore:

$$M_{\text{ZeRO-1}}(N) = 4 + \frac{12}{N}, \qquad M_{\text{ZeRO-2}}(N) = 2 + \frac{14}{N}, \qquad M_{\text{ZeRO-3}}(N) = \frac{16}{N} \quad \text{bytes/param}$$

where $N$ is the number of data-parallel ranks and the numerators are the bytes per parameter remaining replicated or partitioned. For 7B parameters and $N=8$: DDP needs 112 GB per GPU; ZeRO-1 needs $(4 + 1.5)\times 7 = 38.5$ GB; ZeRO-2 needs $(2 + 1.75)\times 7 = 26.25$ GB; ZeRO-3/FSDP needs $16 \times 7 / 8 = 14$ GB per GPU, excluding activations and temporary gathered buffers [1][2].

```python
"""Exact per-rank parameter, optimizer, and gradient memory accounting (CPU-only)."""

def param_state_bytes(zeros_stage: int, n_ranks: int, dtype_bytes: int = 2) -> dict:
    """Bytes per parameter for mixed-precision Adam (FP16/BF16 weights+grads, FP32 rest)."""
    weights = dtype_bytes
    grads = dtype_bytes
    master = 4.0
    adam_m = 4.0
    adam_v = 4.0
    if zeros_stage == 0:      # DDP
        return {"param": weights, "grad": grads, "opt": master + adam_m + adam_v}
    if zeros_stage == 1:      # optimizer states sharded
        return {"param": weights, "grad": grads,
                "opt": (master + adam_m + adam_v) / n_ranks}
    if zeros_stage == 2:      # optimizer + gradients sharded
        return {"param": weights, "grad": grads / n_ranks,
                "opt": (master + adam_m + adam_v) / n_ranks}
    if zeros_stage == 3:      # everything sharded (FSDP FULL_SHARD)
        return {"param": weights / n_ranks, "grad": grads / n_ranks,
                "opt": (master + adam_m + adam_v) / n_ranks}
    raise ValueError("zeros_stage must be 0..3")

for n in (1, 8, 64):
    for stage in (0, 1, 2, 3):
        b = param_state_bytes(stage, n)
        total = sum(b.values())
        print(f"N={n:>2} ZeRO-{stage}: {total:6.2f} B/param "
              f"-> 7B model {total * 7:.1f} GB/rank (no activations)")
```

## 2. Data parallelism and collective communication volume

DDP performs one gradient all-reduce per optimizer step over a flat gradient buffer, split into buckets (PyTorch's default `bucket_cap_mb` is 25 MB) so all-reduce of early layers can overlap with backward computation of later layers [1]. For a ring all-reduce on $N$ GPUs each holding $S$ bytes of gradients, each GPU sends and receives $\frac{2(N-1)}{N} S \approx 2S$ bytes [1]. On a baseline NVLink domain with per-GPU bidirectional link bandwidth $\beta_{\text{link}}$, the exposed all-reduce time if not overlapped is:

$$T_{\text{AR}} \approx \frac{2(N-1)}{N}\cdot\frac{S}{\beta_{\text{link}}}, \qquad S = N_{\text{param}} \cdot b_{\text{grad}}$$

where $N_{\text{param}}$ is the parameter count, $b_{\text{grad}}$ is gradient bytes per parameter (2 for BF16), and $\beta_{\text{link}}$ is the effective per-GPU bandwidth used by the ring in each direction. For a 7B model with BF16 gradients $S = 14$ GB; at 400 GB/s per GPU per direction, $T_{\text{AR}} \approx 2 \times 14 / 400 \approx 70$ ms per step, which must hide under backward compute (roughly hundreds of milliseconds to seconds) or dominate step time on slow networks.

| Method | Shards parameters? | Shards gradients? | Shards optimizer? | Per-rank bytes/param (N=8) | Main collectives per step |
| --- | --- | --- | --- | --- | --- |
| DDP (ZeRO-0) | No | No | No | 16.00 | One gradient all-reduce (~2 buckets of traffic) |
| ZeRO-1 | No | No | Yes | 5.50 | Reduce-scatter gradients + all-gather fresh optimizer shards |
| ZeRO-2 | No | Yes | Yes | 3.75 | Reduce-scatter gradients (fused with backward) |
| ZeRO-3 / FSDP FULL_SHARD | Yes | Yes | Yes | 2.00 | All-gather params before layers + reduce-scatter grads after |
| FSDP HYBRID_SHARD | Within node | Within node | Within node | 2.00 × nodes | Intra-node sharded, inter-node replicated |
| Tensor parallel (Megatron-LM) | Within layer | Within layer | Replicated/DP-sharded | Depends on TP×ZeRO | Two all-reduce per layer forward + backward |
| Pipeline parallel 1F1B | By stage | By stage | By stage | Weight bytes / stages | Point-to-point activations between adjacent stages |
| Context parallel (Ring Attention) | No (seq sharded) | No | No | Same weights as DP | Ring K/V block exchange per attention layer |
| Expert parallel (MoE) | By expert | By expert | By expert | Weight bytes / EP | All-to-all token dispatch and combine |

*Table 1: Memory footprint and dominant communication of the parallel strategies. ZeRO and FSDP reduce per-rank state by sharding it; tensor, pipeline, context, and expert parallelism reduce per-rank activations or weights by splitting a different dimension [1]–[6].*

## 3. PyTorch FSDP: fully sharded data parallelism in practice

PyTorch FSDP implements ZeRO Stage-3 semantics with composable wrapping [1][3]. In `FULL_SHARD` mode, parameters are sharded across the data-parallel group; before each layer's forward pass every rank all-gathers that layer's parameters, computes, and discards the gathered copy; in backward each rank all-gathers parameters again (unless prefetched), computes local gradients, and reduce-scatters gradients so each rank holds only its shard [3]. The result is the $16/N$ bytes-per-parameter state shown in Table 1, at the cost of extra all-gather traffic per layer on both forward and backward and the memory needed for prefetched full parameters [3].

FSDP exposes sharding strategies that map directly onto ZeRO stages: `FULL_SHARD` is ZeRO-3; `SHARD_GRAD_OP` shards gradients and optimizer states but keeps full parameters (ZeRO-2); `HYBRID_SHARD` shards within each node and replicates shards across nodes to trade per-node memory for lower inter-node traffic; `NO_SHARD` behaves like DDP [1]. Practical tuning recommendations from Fregly Chapter 13: wrap each transformer block rather than each individual low-level module so one all-gather covers a sensible compute unit; enable `activation_checkpointing_policy` (recompute submodule activations instead of storing them) to cut activation memory at extra compute; offload parameters/gradients/optimizer state to CPU memory only when the PCIe/NVLink-C2C path can overlap with compute; and tune prefetch depth so the next layer's all-gather overlaps the current layer's compute without exhausting memory [1][3].

```python
"""FSDP wrapping sketch (requires a multi-GPU torchrun launch to run)."""
import functools
import torch
from torch.distributed.fsdp import FullyShardedDataParallel as FSDP
from torch.distributed.fsdp import ShardingStrategy, CPUOffload
from torch.distributed.fsdp.wrap import transformer_auto_wrap_policy

# block_cls is your transformer block class, e.g. transformers LlamaDecoderLayer.
def build_fsdp_model(model, block_cls, sharding=ShardingStrategy.FULL_SHARD,
                     offload=False):
    wrap_policy = functools.partial(
        transformer_auto_wrap_policy, transformer_layer_cls={block_cls})
    return FSDP(
        model,
        sharding_strategy=sharding,          # FULL_SHARD = ZeRO-3
        auto_wrap_policy=wrap_policy,
        cpu_offload=CPUOffload(offload_params=offload),
        device_id=torch.cuda.current_device(),
        # use_orig_params=True helps optimizer state dicts and mixed freezing.
        use_orig_params=True,
    )
```

> [!question]- Think first: A 70B-parameter model must train on 8×80 GB GPUs with Adam mixed precision. Using 16 bytes per parameter, compute per-GPU parameter-state memory under ZeRO-1, ZeRO-2, and ZeRO-3, and state which is the minimum viable stage before counting activations.
> **Solution:** Parameter-state bytes: $70 \times 16 = 1{,}120$ GB total. ZeRO-1 per GPU: $(4 + 12/8)\times 70 = 5.5 \times 70 = 385$ GB — impossible. ZeRO-2: $(2 + 14/8)\times 70 = 3.75 \times 70 = 262.5$ GB — impossible. ZeRO-3/FSDP: $16/8 \times 70 = 2 \times 70 = 140$ GB — still far above 80 GB. Therefore this arithmetic on 16 bytes/param shows 70B with Adam cannot fit even with pure ZeRO-3 on 8 GPUs before activations; the job needs more ranks (for example 16+ GPUs, or 3D parallelism with tensor/pipeline splitting and activation checkpointing) or reduced state precision/optimizers. This is exactly why the 16-byte accounting is the first check before choosing a strategy.

## 4. Megatron-LM tensor parallelism

Tensor parallelism (TP) splits individual weight matrices across GPUs so a single layer's parameters and activations fit and its GEMMs are distributed [4]. Megatron-LM's two canonical modules are **column-parallel** linear layers (weight split along the output dimension; each rank computes a slice of the output) and **row-parallel** linear layers (weight split along the input dimension; each rank produces a partial sum). In an MLP block the first linear is column-parallel and the second is row-parallel, requiring one all-reduce to sum partial outputs (the $f$ operator); multi-head attention applies the same pattern per head group and uses another all-reduce (the $g$ operator) [4]. Thus each transformer layer performs two all-reduce collectives in the forward pass and two in the backward pass, each over a tensor of size $B \times S_{\text{seq}} \times h$ elements (batch, sequence length, hidden dimension) [4].

Per-rank tensor-parallel communication volume per layer is approximately:

$$V_{\text{TP/layer}} \approx 4 \cdot \frac{2(T-1)}{T} \cdot B S h \cdot b$$

where $T$ is the tensor-parallel degree, $B$ is micro-batch size, $S$ is sequence length, $h$ is hidden size, $b$ is bytes per element, the factor 4 counts two all-reduces forward plus two backward, and $\frac{2(T-1)}{T}$ is the ring all-reduce factor per collective. Because every layer communicates over activations of size $B S h$, TP is highly bandwidth-intensive and is normally confined within a node's NVLink/NVSwitch domain [1][4]. For example, with $T=8$, $B=4$, $S=4096$, $h=8192$, $b=2$ BF16: one activation tensor is $4 \times 4096 \times 8192 \times 2 \approx 268$ MB; each all-reduce moves $\approx 2 \times 268 \times 7/8 \approx 470$ MB per rank, and four collectives per layer move $\approx 1.9$ GB per layer — which is why TP degree above 8 or crossing slow links kills throughput.

> [!question]- Think first: Why does Megatron tensor parallelism need an all-reduce both after the row-parallel linear and after the attention output projection, whereas data parallelism only needs gradient all-reduce once per step?
> **Solution:** TP splits the computation of each layer across ranks, so its forward pass produces partial results that must be summed before the next layer can consume the full activation; each of the two split modules (attention and MLP) ends in a row-parallel layer whose outputs are partial sums, requiring an all-reduce per activation pass (and a corresponding all-reduce in backward to distribute gradients). In contrast, data parallelism keeps full layer computations on each rank and only exchanges accumulated gradients once per optimizer step. TP therefore trades much higher communication frequency for reduced per-rank memory and per-layer compute.

## 5. Pipeline parallelism and 1F1B scheduling

Pipeline parallelism (PP) splits the model by layers into $p$ stages on $p$ devices and streams $m$ micro-batches through the stages [4]. Naive GPipe fills the pipeline with forwards, drains, then runs backwards, leaving pipeline bubbles proportional to fill/drain depth. The **1F1B** (one-forward-one-backward) schedule used by Megatron-LM interleaves one backward micro-batch after each steady-state forward so activations are consumed soon after they are produced, reducing peak activation memory while keeping all stages busy [4]. The bubble fraction for a simple $p$-stage pipeline with $m$ micro-batches is:

$$\text{bubble} = \frac{p-1}{m+p-1}$$

where $p$ is the number of pipeline stages and $m$ is the number of micro-batches in the pipeline (assuming equal stage times and $m \ge p$). For $p=4$ and $m=16$, the bubble fraction is $3/19 \approx 15.8\%$; increasing $m$ to 64 reduces it to $3/67 \approx 4.5\%$. Interleaved schedules (assigning multiple non-contiguous layers per stage) further shrink bubbles at the cost of extra point-to-point round trips [4]. Activation memory per stage scales roughly with the number of in-flight micro-batches; 1F1B bounds the number of live micro-batches to about $p$ rather than $m$, which is why it is the standard schedule for large models [1][4].

## 6. Context parallelism with Ring Attention

For very long sequences, attention activations and keys/values per GPU grow with $S$, so context parallelism (CP) splits the sequence dimension across $C$ ranks [1][5]. **Ring Attention** partitions queries, keys, and values into blocks across ranks; each rank computes blockwise attention of its local query block against the key/value blocks circulating around a ring, maintaining online softmax statistics (running maximum and normalizer) so it never materializes the full $S\times S$ attention matrix [5]. While one block's attention compute runs, the next key/value block is transferred to the next rank, overlapping communication with compute in the spirit of FlashAttention's IO-aware tiling [5]. Each rank stores KV for $S/C$ tokens, so per-rank context memory drops by $C$, and the communication volume per attention layer is approximately:

$$V_{\text{CP/layer}} \approx 2 \cdot \frac{C-1}{C} \cdot B \cdot S \cdot 2 H_{kv} d_h \cdot b$$

where $C$ is the context-parallel degree, $B$ is batch size, $S$ total sequence length, $H_{kv}$ the number of KV heads, $d_h$ head dimension, $b$ bytes per element, the factor $2$ for keys and values, and $\frac{C-1}{C}$ because each rank sends its block to one neighbor per step around a ring (the ring exchange moves $(C-1)/C$ of the sequence's KV volume through each rank rather than broadcasting the full KV to every rank). Ring Attention's key property is that math and communication overlap, so the effective cost approaches the maximum of attention compute and KV ring transfer rather than their sum [5].

> [!question]- Think first: A 128K-token attention layer uses Ring Attention on 8 ranks. Each rank holds 16K tokens of KV. Explain the two correctness invariants that keep online softmax exact as KV blocks stream around the ring.
> **Solution:** First, each rank must rescale its running output accumulator and normalizer whenever a new block produces a larger row maximum: $O_{\text{new}} = O_{\text{old}} \cdot e^{m_{\text{old}} - m_{\text{new}}} + P_{\text{block}} V_{\text{block}}$, and similarly rescale the denominator $l$; skipping this rescale loses the exact softmax normalization. Second, each rank must include its own local block plus every remote block exactly once as the ring rotates (tracking block indices or phase parity) and synchronize ring send/receive with barriers so no rank overwrites a buffer still being read. With both invariants, the final normalized output equals full $O(N^2)$ attention bit-for-bit up to floating-point reassociation, while memory per rank scales with $S/C$ [5].

## 7. Mixture-of-Experts expert parallelism and DeepSeek-V3 overlap

Sparse Mixture-of-Experts (MoE) layers replace each dense feed-forward network with $E$ expert networks plus a router that selects the top-$k$ experts for each token [1][6]. **Expert parallelism (EP)** places different experts on different GPUs: tokens are dispatched from their home rank to the GPUs hosting their selected experts by an all-to-all collective, expert MLP computations run locally, and outputs are combined back by a second all-to-all [1]. This reduces per-token compute to the active experts and lets total parameter count scale with $E$, but creates a load-balancing problem: popular experts become compute and communication hotspots, and routers can collapse onto a few experts without balancing regularizers [6].

DeepSeek-V3 is the reference production example: a 671B-parameter MoE with 37B active parameters per token, 256 routed experts plus 1 shared expert per MoE layer, selecting top-8 routed experts plus the shared expert per token [6]. The model introduces auxiliary-loss-free load balancing (adjusting a per-expert bias used only for routing decisions) and **DualPipe**, a bidirectional pipeline schedule that overlaps forward and backward computation across pipeline stages with the dispatch/combine all-to-all communication of MoE layers, substantially reducing pipeline bubbles and exposed all-to-all latency [6]. In a serving and training system, EP usually composes with DP/TP: keep frequently co-activated experts and their router on the same node or NVLink domain, replicate hot experts, and measure per-link all-to-all traffic rather than total cluster bandwidth [1].

## 8. Composing 3D and 5D parallelism: a runnable calculator

A real large-model job composes several dimensions: for example, tensor parallel within a node, pipeline parallel across groups of nodes, FSDP or ZeRO across the remaining data-parallel dimension, optional context parallel for long sequences, and expert parallel for MoE layers [1]. The number of GPUs is the product of degrees (ignoring replication choices precisely: total ranks $N_{\text{ranks}} = \text{DP} \times \text{TP} \times \text{PP} \times \text{CP}$; EP is often taken within the DP dimension for MoE layers). A configuration fits when per-rank parameter-state bytes plus activation bytes fit in usable HBM after reserving workspace and communication buffers. The following calculator compares candidate configurations, reports per-rank memory, communication volume per step, pipeline bubble, and a heuristic score:

```python
"""Runnable 5D-parallelism memory, communication, and bubble calculator (CPU-only)."""
from dataclasses import dataclass

@dataclass
class Model:
    n_params: float            # total parameters
    hidden: int
    layers: int
    batch: int
    seq: int
    kv_heads: int = 8
    head_dim: int = 128
    bf16_bytes: int = 2

def zeros_state_bytes(stage: int, dp_shard: int) -> float:
    b = 16.0
    if stage == 0:
        return b
    if stage == 1:
        return 4.0 + 12.0 / dp_shard
    if stage == 2:
        return 2.0 + 14.0 / dp_shard
    return b / dp_shard

def evaluate(model: Model, dp: int, tp: int, pp: int, cp: int,
             zeros_stage: int, micro_batches: int, gpu_mem_gb: float = 80.0,
             link_gbps: float = 400.0) -> dict:
    total_ranks = dp * tp * pp * cp
    dp_shard = dp  # FSDP/ZeRO shards across the DP dimension
    # 1. Parameter, gradient, optimizer state (approx; TP/PP already split params).
    per_rank_state = model.n_params * zeros_state_bytes(zeros_stage, dp_shard) / (tp * pp)
    # 2. Rough activation storage: tokens in flight * hidden * layers per stage * 2B.
    acts = (model.batch * model.seq * model.hidden * model.layers / (pp * cp)) * 2
    acts_gb = acts * 2 / (1e9)  # heuristic factor 2 for saved intermediates
    # 3. Communication: DDP/FSDP gradient traffic + TP collectives + PP p2p.
    grad_bytes = model.n_params * 2 / (tp * pp)
    dp_allreduce = (2 * (dp - 1) / max(dp, 1)) * grad_bytes
    tp_collectives = 4 * (2 * (tp - 1) / max(tp, 1)) * (
        model.batch * model.seq * model.hidden * model.bf16_bytes / cp)
    pp_p2p = 2 * model.batch * model.seq * model.hidden * model.bf16_bytes / cp
    comm_bytes = dp_allreduce + tp_collectives * model.layers + pp_p2p
    comm_ms = comm_bytes / (link_gbps * 1e9) * 1e3
    bubble = (pp - 1) / (micro_batches + pp - 1) if pp > 1 else 0.0
    mem_gb = per_rank_state / 1e9 + acts_gb
    fits = mem_gb <= gpu_mem_gb
    return {"total_gpus": total_ranks, "mem_gb_per_gpu": round(mem_gb, 1),
            "fits": fits, "comm_gb_per_step": round(comm_bytes / 1e9, 2),
            "comm_ms_at_link": round(comm_ms, 2), "pp_bubble": round(bubble, 3)}

# 7B dense model training candidate sweep.
model = Model(n_params=7e9, hidden=4096, layers=32, batch=4, seq=4096)
for cfg in [dict(dp=8, tp=1, pp=1, cp=1, zeros_stage=3, micro_batches=1),
            dict(dp=4, tp=2, pp=2, cp=1, zeros_stage=3, micro_batches=8),
            dict(dp=2, tp=4, pp=4, cp=1, zeros_stage=2, micro_batches=16),
            dict(dp=16, tp=1, pp=1, cp=1, zeros_stage=2, micro_batches=1)]:
    print(cfg, "->", evaluate(model, **cfg))

# Long-context attention memory check: KV per token with CP splitting sequence.
kv_per_token = 2 * model.layers * model.kv_heads * model.head_dim * model.bf16_bytes
for cp in (1, 4, 8):
    kv_gb = model.batch * (model.seq / cp) * kv_per_token / 1e9
    print(f"CP={cp}: KV cache {kv_gb:.2f} GB/rank for {model.seq} tokens")
```

Run the script and inspect how increasing TP divides parameter memory but multiplies per-layer activation collectives, increasing PP reduces per-stage weights but introduces a bubble that falls as micro-batches grow, and increasing CP divides long-context KV memory while adding ring traffic. The activation estimate is deliberately simple; replace it with a measured or analytically traced activation count for a production decision, and validate against a short profiling run [1][3].

> [!warning] Technical rigor note
> The 16 bytes/parameter figure assumes mixed-precision Adam with FP16/BF16 weights and gradients, FP32 master weights, and two FP32 moments. It changes with optimizers (SGD with momentum ≈ 12 bytes/param; 8-bit Adam or Adafactor can cut optimizer state), precision (FP32 training doubles weights/grads), and FSDP's temporary full-parameter buffers, which must coexist with sharded state during all-gather [1][3]. The pipeline bubble formula assumes equal stage times; embedding, loss, MoE, and attention-heavy layers unbalance stages, and interleaved schedules change the constant. Treat calculator outputs as screening estimates and confirm with memory snapshots and Nsight Systems traces [1][3].

## 9. Bad versus good: choosing a parallelism plan

**Bad:** A team tries to train a 70B dense model with DDP on 32 GPUs. Each GPU needs 1,120 GB of parameter states, so they enable CPU offload everywhere and watch GPUs idle while optimizer states stream over PCIe. They then add tensor parallelism across nodes without checking topology, so every layer's all-reduce crosses a slower inter-node fabric and step time doubles. They report "scaling inefficiency" without ever computing bytes per parameter or per-rank communication volume.

**Good:** The team first computes the 16 bytes/parameter budget and picks FSDP FULL_SHARD over 32 GPUs (35 GB per GPU of sharded state) with transformer-block wrapping and activation checkpointing to fit activations. Because each layer still fits on one GPU, TP is unnecessary; they keep DP/FSDP within nodes where NVLink is fast and use HYBRID_SHARD if crossing nodes. They profile all-gather/reduce-scatter overlap, tune prefetch and bucket sizes, and for a long-context variant add Ring Attention CP after measuring KV memory. For a 671B MoE variant, they place hot experts on the same NVLink domain, balance load, and overlap dispatch/combine with DualPipe-style scheduling as in DeepSeek-V3 [1][3][6].

## Key takeaways

- Mixed-precision Adam costs about 16 bytes per parameter (2 weight + 2 gradient + 4 master + 8 moments); a 7B model needs 112 GB of state before activations, making sharding mandatory for typical GPUs [1][2].
- ZeRO-1/2/3 shard optimizer states, then gradients, then parameters, reducing per-rank state to $4+12/N$, $2+14/N$, and $16/N$ bytes per parameter respectively [2].
- DDP all-reduce moves about $2(N-1)/N \cdot S \approx 2S$ bytes per rank; gradient bucketing overlaps all-reduce with backward computation [1].
- PyTorch FSDP implements ZeRO-3 with all-gather forward and reduce-scatter backward, supports `FULL_SHARD`, `SHARD_GRAD_OP`, `HYBRID_SHARD`, and `NO_SHARD`, and needs transformer-block wrapping, warm-up, and prefetch tuning for good overlap [1][3].
- Megatron-LM tensor parallelism splits column-parallel and row-parallel linear layers, requiring two all-reduces forward and two backward per layer; it is bandwidth-intensive and should stay inside an NVLink domain [1][4].
- 1F1B pipeline parallelism bounds live activations and has bubble fraction $(p-1)/(m+p-1)$; increasing micro-batches reduces the bubble, and interleaved schedules shrink it further [4].
- Ring Attention context parallelism splits the sequence dimension, holds KV for $S/C$ tokens per rank, and overlaps blockwise attention compute with ring KV transfer using online softmax [5].
- Expert parallelism routes tokens via all-to-all to top-$k$ experts; DeepSeek-V3's 671B/37B-active MoE uses 256 routed plus 1 shared expert, auxiliary-loss-free load balancing, and DualPipe bidirectional overlap [6].
- A 5D parallelism plan is chosen by computing per-rank memory and communication for candidate $(DP, TP, PP, CP, EP)$ factorizations and validating with traces rather than assuming one strategy fits all [1].

## Chapter exam

Pass bar: solve at least 6 of 7 with notes and AI closed. Study plan: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]].

### Question 1

A 13B-parameter dense model trains in mixed-precision Adam. Compute total parameter-state memory and per-GPU state memory for: (a) DDP on 8 GPUs, (b) ZeRO-2 on 8 GPUs, (c) ZeRO-3 on 8 GPUs. State one activation-related caveat for ZeRO-3.

> [!success]- Show solution
> **Answer:** 16 bytes/param → total $13 \times 16 = 208$ GB. (a) DDP: every GPU holds 208 GB. (b) ZeRO-2: $(2 + 14/8) \times 13 = 3.75 \times 13 = 48.75$ GB/GPU. (c) ZeRO-3: $(16/8) \times 13 = 2 \times 13 = 26$ GB/GPU. Caveat: FSDP/ZeRO-3 temporarily all-gathers full layer parameters, so peak memory is sharded state plus the largest gathered layer(s) plus activations; activation checkpointing or limiting prefetch may be needed to avoid OOM even when the steady-state sharded number fits.
>
> **Why:** ZeRO stages cumulatively partition optimizer states, gradients, and parameters; sharded steady-state bytes are not the peak because gathered buffers coexist during forward/backward.

### Question 2

A 7B model has 14 GB of BF16 gradients. A ring all-reduce runs on 8 GPUs at 200 GB/s effective per-GPU bandwidth. Compute the per-GPU volume and exposed all-reduce time. If the gradient all-reduce is fully overlapped with backward, how does the step time change?

> [!success]- Show solution
> **Answer:** Per-GPU ring volume $= \frac{2(8-1)}{8}\times 14 = 1.75 \times 14 = 24.5$ GB. At 200 GB/s, exposed time $= 24.5/200 = 0.1225$ s ≈ 122.5 ms. If fully overlapped with a backward pass longer than 122.5 ms, the all-reduce adds near-zero exposed time to the step; the step is then bounded by computation and the slowest overlapping communication, provided bucket sizing exposes early gradients early enough and the interconnect is not saturated by other collectives.
>
> **Why:** Ring all-reduce sends $2(N-1)/N$ of the tensor per GPU, which approaches $2S$; overlap hides its latency behind backward compute only when the backward duration exceeds the communication time and bucketing allows pipelining.

### Question 3

Explain why FSDP FULL_SHARD and Megatron-LM tensor parallelism are not interchangeable when a single transformer layer of a 405B model exceeds 80 GB in BF16. Which strategy must be combined with which, and at what scope?

> [!success]- Show solution
> **Answer:** FSDP shards parameters across ranks and all-gathers only one wrapped unit's full parameters at a time; if a single transformer block's full parameters exceed the largest usable GPU memory even after all other layers are sharded, the all-gather of that block still OOMs. Tensor parallelism splits each layer's weight matrices (attention heads, MLP intermediate dimension) across GPUs so a layer's per-GPU shard fits. For a 405B model whose single block is too large, you need tensor parallelism within the block (typically TP=8 inside a node over NVLink), possibly combined with pipeline parallelism across nodes, and FSDP/ZeRO across the remaining replicas; FSDP alone only shrinks steady-state storage, not the per-unit all-gather peak.
>
> **Why:** FSDP reduces state memory but not the maximum size of one wrapped layer; TP reduces per-layer width and compute, at the cost of two all-reduces per layer forward and backward.

### Question 4

A pipeline has $p=6$ stages and $m=24$ micro-batches. Compute the bubble fraction. To reduce it below 5%, what minimum number of micro-batches is needed at the same $p$?

> [!success]- Show solution
> **Answer:** Bubble fraction $= (p-1)/(m+p-1) = 5/29 \approx 17.2\%$. To get $(6-1)/(m+5) < 0.05$: $5 < 0.05(m+5) \Rightarrow 100 < m+5 \Rightarrow m > 95$, so at least $m=96$ micro-batches. Note that increasing $m$ requires smaller micro-batch size or more tokens in flight and may raise communication overhead; interleaved pipeline schedules can lower the bubble at smaller $m$.
>
> **Why:** The bubble is the fill/drain fraction of pipeline slots; it falls as $1/m$ until dominated by per-microbatch overheads, so the fix is either more micro-batches or interleaved stage assignment.

### Question 5

For a 4-layer attention model with hidden dimension 4096 split by tensor parallelism $T=8$, micro-batch $B=8$, sequence length $S=2048$, BF16, compute the per-rank TP all-reduce volume for one transformer layer (forward + backward) and the total for the model. Compare it with DDP gradient all-reduce for a 1B-parameter model on 8 ranks.

> [!success]- Show solution
> **Answer:** One activation tensor $= B S h b = 8 \times 2048 \times 4096 \times 2 = 134{,}217{,}728$ bytes ≈ 128 MiB. Per all-reduce per rank $= \frac{2(8-1)}{8}\times 128 = 224$ MiB. Four all-reduces per layer (two forward, two backward) $= 4 \times 224 = 896$ MiB ≈ 0.94 GB per layer; for 4 layers ≈ 3.58 GB per rank per step. DDP on 1B parameters with BF16 gradients $S = 2$ GB; per rank per step $= 1.75 \times 2 = 3.5$ GB. So TP across 4 layers moves a similar total to one DDP all-reduce, but TP's traffic is spread across every layer and every forward/backward step (latency-sensitive, synchronous inside layers), while DDP's one all-reduce is once per step and can be bucketed and overlapped with backward.
>
> **Why:** TP communication scales with tokens × hidden × layers and happens synchronously inside the layer critical path, whereas DP communication scales with parameter count and can overlap with the backward pass.

### Question 6

A 32K-context model uses context parallelism $C=4$ with GQA having 8 KV heads of dimension 128, 32 layers, BF16, batch 2. Compute KV memory per rank for 32K tokens and the ring KV transfer volume per attention layer per rank. Explain how Ring Attention hides the transfer.

> [!success]- Show solution
> **Answer:** KV per token $= 2 L H_{kv} d_h b = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ bytes = 128 KiB. Per rank with $C=4$, sequence slice $= 32{,}768/4 = 8{,}192$ tokens: memory $= 2 \times 8192 \times 131{,}072 = 2.147$ GB per rank. Ring transfer per layer per rank (frame as block size $B \cdot S/C \cdot 2H_{kv} d_h b$ moved to neighbor): total KV across ranks for the layer is $2 \times 32768 \times (2 \times 8 \times 128 \times 2) = 2 \times 32768 \times 4096 \text{ bytes} = 268.4$ MB; each rank sends $2/4$? Using the formula $\frac{C-1}{C} \times$ total? Simpler: per rank KV block is 2.147 GB / 32 layers = 67.1 MB per layer; over $C-1=3$ ring steps each rank sends its 67.1 MB block to the next rank, totaling $3 \times 67.1 = 201.3$ MB per layer per rank (or receives the same). Ring Attention overlaps sending the next K/V block with computing attention on the current block using blockwise online softmax, so exposed time approaches max(attention compute, ring transfer) rather than their sum, and avoids ever holding the full sequence's KV on one rank.
>
> **Why:** CP divides KV storage by $C$ and streams blocks around a ring with compute–communication overlap; online softmax accumulates exact attention across blocks without materializing the $S\times S$ matrix.

### Question 7

Design a training plan for a 671B-parameter MoE model (37B active, 256 routed + 1 shared experts, top-9) on a cluster of 512 GPUs with 8 GPUs per node connected by NVLink and nodes connected by InfiniBand. Specify TP/PP/EP/DP/FSDP placement, the dominant collectives, and two telemetry signals you would monitor.

> [!success]- Show solution
> **Answer:** Keep TP modest (for example TP=8 or 4) inside each NVLink node so per-layer activation all-reduces stay on fast links; place pipeline stages across nodes (PP) to reduce per-GPU parameter memory while keeping point-to-point activation traffic modest; use expert parallelism EP across groups of GPUs so all 256 routed experts' weights are sharded, co-locating frequently co-activated experts and the router within NVLink domains, with hot-expert replication if routing is skewed; use DP/FSDP for the remaining dense parameters (attention projections, shared expert, embeddings) and to shard optimizer state. Dominant collectives: MoE all-to-all dispatch/combine for top-9 routing (over IB across nodes), TP all-reduce inside nodes, FSDP all-gather/reduce-scatter for dense parameters, and PP point-to-point activations. Monitor: (1) per-link NVLink/IB utilization and all-to-all latency/imbalance, especially any expert hotspot or straggler rank; (2) per-rank training throughput / step time and memory (peak all-gather plus activations), plus load-balance metrics such as per-expert token counts and dropped tokens. Overlap MoE dispatch/combine with computation using DualPipe-style scheduling and auxiliary-loss-free bias balancing as in DeepSeek-V3 [6]; validate with Nsight Systems/HTA traces.
>
> **Why:** 5D parallelism assigns each communication pattern to the fastest interconnect scope: TP to NVLink, PP point-to-point across nodes, EP all-to-all optimized by expert placement and load balancing, and FSDP/DP across replicas; monitoring link hot spots and expert skew exposes the failure modes that aggregate utilization hides [1][6].

## References

[1] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Chapters 12–13 (dynamic scheduling and CUDA Graphs, PyTorch profiling, DDP, FSDP wrapping and sharding strategies, tensor/pipeline parallelism, and scaling) — primary source for this chapter.

[2] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase, Yuxiong He (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — staged partitioning of optimizer states, gradients, and parameters across data-parallel ranks.

[3] Yanli Zhao, Andrew Gu, Rohan Varma, Liang Luo, Chien-Chin Huang, Min Xu, Less Wright, Hamid Shojanazeri, Myle Ott, Sam Shleifer, Alban Desmaison, Can Balioglu, Pritam Damania, Bernard Chau, Yuchen Hao, Ajit Mathews, Gregory Chanan, Peng Wu, Shen Li (2023). *PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel.* arXiv:2304.11277. https://arxiv.org/abs/2304.11277 — production design and evaluation of FSDP, including all-gather/reduce-scatter overlap and sharding strategies.

[4] Mohammad Shoeybi, Mostofa Patwary, Raul Puri, Patrick LeGresley, Jared Casper, Bryan Catanzaro (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — tensor-parallel attention/MLP with two all-reduces per layer and pipeline-parallel 1F1B scheduling.

[5] Hao Liu, Matei Zaharia, Pieter Abbeel (2023). *Ring Attention with Blockwise Transformers for Near-Infinite Context.* arXiv:2310.01889. https://arxiv.org/abs/2310.01889 — sequence-parallel blockwise attention with ring communication and online softmax over near-infinite contexts.

[6] DeepSeek-AI, Aixin Liu, Bei Feng, et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — 671B-parameter MoE with 37B active parameters, auxiliary-loss-free load balancing, and DualPipe pipeline/communication overlap.

**Next chapter:** Continue to [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]] to see how these scaling principles apply to serving.
