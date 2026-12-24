---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Shoeybi et al. (2019) — Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism"
  - "Rajbhandari et al. (2019) — ZeRO: Memory Optimizations Toward Training Trillion Parameter Models"
  - "Zhao et al. (2023) — PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel"
  - "Liu, Zaharia, and Abbeel (2023) — Ring Attention with Blockwise Transformers"
  - "DeepSeek-AI (2024) — DeepSeek-V3 Technical Report"
  - "Chris Fregly (2025) — AI Systems Performance Engineering"
related:
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU Architecture, CUDA, Roofline, and Distributed Training]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mixture_Of_Experts_MLA_And_Long_Context_Architectures|Mixture of Experts, MLA, and Long-Context Architectures]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning Datasets and GPU Memory]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]"
tags:
  - ai
  - distributed-training
  - parallelism
  - zero
  - fsdp
  - megatron
  - pipeline-parallelism
created: 2026-12-24
updated: 2026-12-24
---

# Distributed Training: 3D Parallelism and ZeRO/FSDP

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: 05 — Production and governance

> [!abstract] Abstract
> Training frontier language models requires partitioning four resources across thousands of accelerators: parameters, gradients, optimizer states, and activations. Data parallelism replicates the model and all-reduces gradients; ZeRO and PyTorch FSDP shard optimizer states, gradients, and parameters across the data-parallel group to remove memory duplication [1][3]; Megatron-LM tensor parallelism splits matrix multiplications inside each Transformer layer across devices connected by high-bandwidth NVLink [2]; and pipeline parallelism splits layers into stages scheduled with microbatches, where the 1F1B schedule keeps bubble fraction at $(p-1)/(m+p-1)$ while reducing activation memory. Context parallelism shards sequence blocks with Ring Attention [4], expert parallelism shards MoE experts with all-to-all token dispatch [5], and DualPipe overlaps communication with computation across bidirectional pipeline chunks [5]. Together these strategies, guided by roofline and interconnect analysis [6], form the 3D (or 4D/5D) parallelism meshes used in modern pretraining.

**In one sentence:** 3D parallelism combines sharded data parallelism (ZeRO/FSDP) for memory, tensor parallelism for per-layer compute, and pipeline parallelism for layer-wise model splitting, with context and expert parallelism added for long sequences and sparse MoE models.

**If you remember only one thing:** Match each parallelism dimension to the interconnect it stresses: tensor parallel needs the fastest intra-node links, expert and context parallel need high all-to-all bandwidth, and pipeline parallel tolerates slower inter-node links but pays a scheduling bubble that micro-batching must amortize.

## 1. Intuition and formal definitions

A naive data-parallel training run replicates the entire model, gradients, and optimizer state on every GPU. For a 7B-parameter model in mixed precision this exceeds 100 GB per GPU before activations, so replication cannot scale past small models. Distributed training systems answer two separate questions: **how to split memory** (ZeRO/FSDP shard state across data-parallel ranks) and **how to split compute** (tensor parallel splits operations within a layer, pipeline parallel splits layers across stages, context parallel splits sequence positions, expert parallel splits MoE experts).

```mermaid
flowchart TB
  NODE["Cluster of GPU nodes (InfiniBand)"] --> PP["Pipeline parallel: layers split into p stages"]
  PP --> TP["Tensor parallel: each layer split across t GPUs (NVLink)"]
  TP --> DP["Data parallel / FSDP: shard params, grads, optimizer"]
  DP --> CP["Context parallel: split sequence blocks (Ring Attention)"]
  DP --> EP["Expert parallel: split MoE experts (all-to-all)"]
  CP --> STEP["Fused forward-backward microbatches"]
  EP --> STEP
```
*Figure 1: A 3D/4D/5D parallelism hierarchy mapped onto interconnect domains.*

### 1.1 Data parallelism and DDP all-reduce bandwidth

In synchronous data parallelism, each of $N$ workers computes gradients on a local batch and the workers average gradients before the optimizer step. A **ring all-reduce** decomposes this into a reduce-scatter followed by an all-gather, each moving $(N-1)/N$ of the message per link, for a total per-link traffic of:

$$
V_{\text{ring}} = 2\frac{N-1}{N} M,
$$

where $M$ is the gradient buffer size in bytes and $N$ is the number of workers. The corresponding latency model for a message split into chunks across steps is:

$$
T_{\text{ring}} \approx 2(N-1)\alpha + 2\frac{N-1}{N}\frac{M}{\beta},
$$

with $\alpha$ the per-hop latency and $\beta$ the link bandwidth. A **tree all-reduce** reduces latency to about $2\log_2 N\, \alpha$ at the cost of more total volume and imbalanced links at the root. PyTorch DDP buckets gradients by parameter order and launches all-reduce buckets as backward completes, overlapping communication with backpropagation; bucket size trades launch overhead against overlap granularity.

### 1.2 ZeRO stages and optimizer-state sharding

Mixed-precision Adam training stores per parameter: FP16 weights (2 bytes), FP16 gradients (2 bytes), FP32 master weights (4 bytes), FP32 Adam first moment (4 bytes), and FP32 Adam second moment (4 bytes), totaling 16 bytes per parameter. For $\Psi$ parameters, naive replication needs $16\Psi$ bytes per GPU. ZeRO partitions these states across $N_d$ data-parallel ranks in three cumulative stages [1]:

| Stage | What is sharded | Memory per GPU (bytes) | Communication relative to DDP |
| --- | --- | --- | --- |
| Stage 1 | Optimizer states (12 bytes per param) | $4\Psi + \frac{12\Psi}{N_d}$ | Same $2\times$ all-reduce volume (gather/reduce-scatter) |
| Stage 2 | Optimizer states + gradients | $2\Psi + \frac{14\Psi}{N_d}$ | Same $2\times$ volume |
| Stage 3 | Optimizer states + gradients + parameters | $\frac{16\Psi}{N_d}$ | About $1.5\times$ (all-gather params plus reduce-scatter grads) |

The table is the single most useful back-of-the-envelope calculation in large-model training: a 70B model at 16 bytes per parameter needs about 1.12 TB of aggregate state, so with 64 GPUs Stage 1 leaves roughly $4 \times 70\text{B} + 12 \times 70\text{B}/64 \approx 293$ GB per GPU while Stage 3 needs only about 17.5 GB per GPU before activations [1]. Stage 1 and Stage 2 keep the same communication volume as DDP because they fuse the necessary reduce-scatter and all-gather with gradient reduction; Stage 3 adds parameter all-gather during forward and backward because each layer's full weights are reconstructed just before use and freed afterward.

### 1.3 PyTorch FSDP

Fully Sharded Data Parallel (FSDP) implements ZeRO Stage 3 style sharding inside PyTorch by wrapping model layers in **FSDP units** [3]. For each unit, all workers run an all-gather to reconstruct parameters for forward, compute forward, free the full parameters, all-gather again for backward, compute gradients, and reduce-scatter gradients so each worker keeps only its shard; optimizer states are sharded to match. Two practical knobs dominate performance: **wrapping policy** (which layers are individual units, because unit size determines how much communication overlaps compute) and **sharding strategy** (full shard across all ranks, or hybrid shard that shards within a node and replicates or shards across nodes). FSDP's memory savings follow the same $16\Psi / N_d$ formula as ZeRO Stage 3, and its communication cost is approximately $2$ times a DDP all-reduce of parameters per iteration (all-gather forward, all-gather backward, reduce-scatter gradients), overlapped with compute through prefetching the next unit's parameters.

> [!question]- Think first: Why does ZeRO Stage 3 cost more communication than Stage 2 even though both shard more state?
> **Solution:** Stage 2 keeps the full parameters replicated on every GPU, so forward and backward compute needs no parameter communication; only gradients are reduce-scattered and optimizer updates happen on shards. Stage 3 shards the parameters themselves, so before every layer's forward and backward the system must all-gather the parameter shards from all ranks, adding two parameter all-gathers per iteration on top of gradient reduce-scatter.

### 1.4 Megatron-LM tensor parallelism

Tensor parallelism splits individual matrix multiplications across GPUs within a node [2]. For an MLP block $Y = \operatorname{GeLU}(X W_1) W_2$, Megatron splits $W_1$ **column-wise** across $t$ GPUs so each GPU computes a slice of the hidden activations, and splits $W_2$ **row-wise** so each GPU produces a partial sum of the output; a single all-reduce sums the partial outputs. In multi-head attention, the query, key, and value projections are column-parallel (heads partitioned across GPUs) and the output projection is row-parallel, again needing one all-reduce after the output projection. A Transformer layer therefore requires only two all-reduces (one after attention, one after MLP) in the forward pass and two corresponding all-reduces with identical volume in the backward pass. Because every layer communicates, tensor parallelism is latency-bound and is normally confined to the $t = 8$ GPUs inside one node connected by NVLink; **sequence parallelism** reduces activation memory by splitting the layer-norm and dropout regions along the sequence dimension.

| Parallel option | Splits | Communication per layer | Best interconnect | Typical degree |
| --- | --- | --- | --- | --- |
| Tensor parallel (Megatron) | Weight matrices and heads | 2 all-reduces forward, 2 backward | NVLink within node | 2 to 8 |
| Sequence parallel | Layer-norm/dropout activations | All-gather/reduce-scatter along sequence | NVLink within node | Usually equals TP |
| Pipeline parallel | Layers into $p$ stages | Point-to-point activations between stages | InfiniBand or NVLink | 4 to 32 |
| Data parallel / FSDP | Batch and state shards | All-reduce or all-gather/reduce-scatter | InfiniBand across nodes | 64 to thousands |
| Context parallel | Sequence blocks | Ring KV exchange per attention layer | InfiniBand or NVLink | 2 to 64 |

### 1.5 Pipeline parallelism and the bubble

Pipeline parallelism assigns contiguous layer blocks ("stages") to $p$ devices and feeds $m$ microbatches through the pipeline. In the GPipe schedule, all $m$ forward microbatches run before any backward pass, and the fraction of time devices sit idle (the **pipeline bubble**) is:

$$
\text{bubble fraction} = \frac{p - 1}{m + p - 1},
$$

so choosing $m \gg p$ makes bubble overhead small at the cost of storing activations for all in-flight microbatches. The **1F1B** (one-forward-one-backward) schedule interleaves forward and backward passes per warmup phase, achieving the same bubble fraction while keeping the number of in-flight microbatches bounded by about $p$, which drastically reduces activation memory. **Interleaved 1F1B** gives each device $v$ non-contiguous chunks of layers ("virtual stages") and reduces the bubble to approximately $(p-1)/(m v + p - 1)$, at the price of more point-to-point communication and tighter memory constraints. In all schedules, activation checkpointing trades recomputation for memory and is usually required once microbatches and sequence lengths are large.

> [!question]- Think first: With $p = 8$ stages, how many microbatches are needed to keep the pipeline bubble below 10 percent, and how does interleaving $v = 2$ virtual stages change that?
> **Solution:** Solve $(p-1)/(m+p-1) < 0.1$: $7 < 0.1(m+7)$ gives $m > 63$, so at least 64 microbatches. With $v = 2$ interleaved virtual stages, the bubble becomes $7/(2m+7) < 0.1$, requiring $m > 31.5$, about 32 microbatches, at the cost of more communication and scheduling complexity.

### 1.6 Context parallelism with Ring Attention

For long-context training, activations and attention intermediates grow with sequence length. **Context parallelism** splits the sequence dimension across $P$ ranks; each rank holds a contiguous query block and streams key-value blocks around a ring [4]. Each rank computes blockwise FlashAttention on its query block against the current KV block, sends the KV block to the next rank, and receives the next one, overlapping peer-to-peer communication with attention math. Per-rank attention compute becomes $O(L^2 / P)$, and because only one KV block is resident at a time, memory drops by roughly $P$. Causal attention requires special scheduling (for example zig-zag or symmetric pairing of query blocks) to balance work, since early tokens attend to few keys and late tokens attend to nearly all of them.

### 1.7 Expert parallelism, all-to-all, and DualPipe

In sparse Mixture-of-Experts models, **expert parallelism** places different experts on different ranks [5]. Each rank holds all tokens assigned to its local batch, routes them with the local router, then performs an **all-to-all dispatch** that sends each token's hidden state to the ranks hosting its selected experts; after expert FFN computation, a second **all-to-all combine** returns results weighted by gate probabilities. The dispatch/combine communication volume scales with tokens times hidden dimension times top-$k$, and load imbalance directly creates stragglers, so capacity factors and load-balancing losses matter for training throughput as well as model quality. DeepSeek-V3 combines expert parallelism with **DualPipe**, a bidirectional pipeline schedule in which each device hosts chunks from both the start and end of the model and processes forward and backward chunks in opposite directions simultaneously [5]. This keeps more computation in flight on every device, overlaps forward and backward communication with compute, and reduces the pipeline bubble without increasing peak activation memory; the model also uses node-limited routing so each token is sent to at most a bounded number of nodes, keeping all-to-all traffic within node groups with better bandwidth.

### 1.8 Systems performance view: compute, communication, and overlap

Fregly's systems treatment emphasizes that distributed training throughput is set by the slowest of compute time, memory bandwidth time, and communication time at every scale [6]. At the GPU level, operators are roofline-limited (compute-bound or memory-bandwidth-bound); at the node level, NVLink and NVSwitch provide high bandwidth and low latency for tensor parallel and pipeline stages; at the cluster level, InfiniBand or Ethernet provides bandwidth for data-parallel all-reduce and expert/context all-to-all. A practical 3D configuration chooses the mesh order so the most communication-intensive dimensions sit on the fastest links: tensor parallel inside a node, pipeline parallel across nearby nodes, data parallel across the rest of the cluster, and context or expert parallel groups placed where their all-to-all traffic has sufficient bandwidth.

## 2. Internal mechanics (deep dive)

```mermaid
flowchart TB
  FIT{"Does model state fit on one GPU?"} -->|Yes| ONE["Single GPU or plain DDP"]
  FIT -->|No| LAYER{"Does one layer fit on one GPU?"}
  LAYER -->|No| TP["Tensor parallel inside NVLink node"]
  LAYER -->|Yes| MEM{"Enough memory with FSDP plus TP?"}
  MEM -->|Yes| FSDP["FSDP or ZeRO-3 across data-parallel ranks"]
  MEM -->|No| PP["Pipeline parallel layers into stages"]
  PP --> FSDP
  TP --> FSDP
  FSDP --> SEQ{"Sequence longer than 32K tokens?"}
  SEQ -->|Yes| CP["Add context parallel Ring Attention"]
  SEQ -->|No| DONE["Launch training step"]
  CP --> DONE
```
*Figure 2: Decision flow for assembling a 3D/4D parallelism configuration.*

### 2.1 Training memory and parallelism budget calculator

```python
def zero_memory_gb(params_b, gpus, stage, bytes_per_param=16.0):
    """Per-GPU model-state memory in GB for a given ZeRO stage."""
    # mixed precision Adam: weights 2, grads 2, fp32 master 4, Adam m/v 8 = 16 B
    p = params_b * 1e9
    if stage == 1:
        per_param = 4.0 + 12.0 / gpus
    elif stage == 2:
        per_param = 2.0 + 14.0 / gpus
    elif stage == 3:
        per_param = 16.0 / gpus
    else:
        per_param = 16.0
    return p * per_param / 1e9

def pipeline_bubble(p_stages, micro_batches, virtual=1):
    return (p_stages - 1) / (micro_batches * virtual + p_stages - 1)

for stage in (0, 1, 2, 3):
    print(f"70B ZeRO stage {stage}, 64 GPUs: "
          f"{zero_memory_gb(70, 64, stage):.1f} GB model state per GPU")
for m in (8, 16, 32, 64):
    print(f"p=8, m={m}: standard bubble={pipeline_bubble(8, m):.3f}, "
          f"interleaved v=2 bubble={pipeline_bubble(8, m, 2):.3f}")
```

For 70B parameters and 64 GPUs, model state drops from about 1,120 GB per GPU without sharding to about 17.5 GB at Stage 3, before activations, context/KV buffers, and communication buffers are added. Pipeline bubble numbers show why 8 microbatches across 8 stages waste about 47 percent of time while 64 microbatches reduce waste to about 10 percent.

### 2.2 Ring all-reduce bandwidth and latency

```python
def ring_allreduce_time(message_mb, workers, bandwidth_gbps, latency_us):
    """Approximate ring all-reduce time in milliseconds."""
    bytes_total = message_mb * 1024 * 1024
    alpha = latency_us * 1e-6
    beta = bandwidth_gbps * 1e9 / 8.0  # bytes per second
    # ring has 2*(N-1) steps in the standard reduce-scatter + all-gather
    t = 2 * (workers - 1) * alpha + 2 * (workers - 1) / workers * bytes_total / beta
    return t * 1e3

for n in (8, 64, 512):
    t = ring_allreduce_time(message_mb=140.0, workers=n,
                            bandwidth_gbps=200.0, latency_us=2.0)
    print(f"N={n}: ring all-reduce of 140 MB takes {t:.2f} ms")
```

The bandwidth term saturates at $2M / \beta$ regardless of $N$, so scaling workers reduces per-worker compute but not the time to exchange a fixed gradient buffer; latency grows linearly in $N$ in the ring model, while tree algorithms reduce the latency exponent to $\log N$ for small messages.

### 2.3 Choosing a 3D mesh

| Dimension | Memory saved | Comm volume per step | Tolerates | Main failure mode |
| --- | --- | --- | --- | --- |
| FSDP / ZeRO-3 | Parameter + grad + optimizer state divided by $N_d$ | About $3\times$ DDP parameter volume | Slower inter-node links with overlap | Many small FSDP units cause launch overhead; too-large units blow memory |
| Tensor parallel | Activations and weights divided by $t$ | 4 all-reduces per layer | Only high-bandwidth intra-node | Cross-node TP stalls on interconnect latency |
| Pipeline parallel | Layers divided by $p$ | Point-to-point activations per microbatch | Inter-node links | Bubble grows if microbatches are few |
| Context parallel | Sequence activations and attention memory divided by $c$ | Ring KV exchange per attention layer | High bandwidth or NVLink | Causal load imbalance and small blocks |
| Expert parallel | Expert parameters divided by $e$ | All-to-all dispatch and combine | High bandwidth all-to-all fabric | Router imbalance and stragglers |

*Table 1: Parallelism dimensions and their resource/communication trade-offs.*

*Table 2: ZeRO stages and FSDP behavior at a glance.*

| Setting | Per-GPU state for $\Psi$ params | Parameter all-gather in fwd/bwd | Gradient reduction | Optimizer shard |
| --- | --- | --- | --- | --- |
| DDP | $16\Psi$ | No | All-reduce (bucket overlapped) | Replicated |
| ZeRO-1 | $4\Psi + 12\Psi/N_d$ | No | Reduce-scatter | Sharded |
| ZeRO-2 | $2\Psi + 14\Psi/N_d$ | No | Reduce-scatter | Sharded |
| ZeRO-3 / FSDP | $16\Psi/N_d$ | Yes, per unit | Reduce-scatter | Sharded |
| Hybrid FSDP | State sharded per node, replicated across nodes | Yes within node | Reduce-scatter within node, all-reduce across | Sharded per node |

> [!question]- Think first: A cluster uses 8 GPUs per node with NVLink and InfiniBand across nodes. The model fits in 512 GPUs with ZeRO-3 but tensor parallelism across 16 GPUs is slow. What mesh do you choose?
> **Solution:** Keep tensor parallelism within the 8-GPU NVLink domain (TP = 8 or lower) and use pipeline parallelism across nodes as needed, then fill the rest of the cluster with FSDP data parallelism. This matches the all-reduce-intensive tensor-parallel traffic to NVLink and the more tolerant FSDP/pipeline traffic to InfiniBand.

Practical deployments must account for overheads that the memory arithmetic omits.

> [!warning] Production / technical rigor note
> Memory formulas above count only model states and ignore activations, temporary workspaces, communication buffers, and fragmentation. Optimizer state can use lower-precision moments or 8-bit optimizers, and activation checkpointing trades compute for memory. Communication overlap is never perfect: profiling traces show launch gaps, stragglers, and collectives waiting on the slowest rank. Always reserve headroom (often 10 to 20 percent) and validate throughput with a real training step, not just a memory estimate.

## 3. Cross-domain links

GPU architecture, roofline analysis, and single-node CUDA performance live in [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU Architecture, CUDA, Roofline, and Distributed Training]]. MoE routing, MLA attention, and DualPipe model architecture context appear in [[AI/02_Atomic_Concepts/01_Foundations/Mixture_Of_Experts_MLA_And_Long_Context_Architectures|Mixture of Experts, MLA, and Long-Context Architectures]]. Parameter-efficient finetuning and per-GPU memory accounting for training smaller models are in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning Datasets and GPU Memory]]. Serving-side batching and KV-cache management are in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]], and training data/scaling decisions in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Synthetic_Data_Pretraining_Corpora_And_Scaling_Laws|Synthetic Data, Pretraining Corpora, and Scaling Laws]].

## 4. Traps and troubleshooting

| Symptom | Likely cause | Diagnostic | Fix |
| --- | --- | --- | --- |
| Training hangs at step 0 with FSDP | Sharded state mismatch or uneven inputs | Check world size divisibility and wrap policy | Pad batch or use `join` context for uneven inputs |
| GPU memory spikes after changing batch size | Activation memory not sharded by FSDP | Profile activation and workspace memory | Activation checkpointing, smaller microbatch, context parallel |
| Tensor parallel slows down across nodes | All-reduces cross InfiniBand | Trace collective durations | Reduce TP degree to node size, increase pipeline or FSDP instead |
| Pipeline utilization below 70 percent | Too few microbatches or large stage imbalance | Compute bubble fraction and per-stage time | Increase microbatches, balance layers per stage, interleaved 1F1B |
| MoE training throughput collapses | Token routing imbalance across expert ranks | Log per-rank token counts and all-to-all wait | Auxiliary bias balancing, capacity tuning, node-limited routing |
| Throughput drops with more GPUs | Communication dominates at larger $N$ | Compare compute versus all-reduce time per step | Overlap buckets, raise local batch, higher bandwidth interconnect, reduce cross-node collectives |

## 5. Expert judgment

Use **FSDP/ZeRO-3** as the default for training or finetuning models that fit within the aggregate memory of the cluster but not on one device, especially across nodes. Add **tensor parallelism** only when a single layer's activations or weights do not fit on one GPU or when you need to reduce per-layer latency, and keep TP inside one NVLink domain. Add **pipeline parallelism** when the model is so deep that even sharded data parallelism leaves too little memory for activations, and budget enough microbatches for pipeline utilization. Use **context parallelism** for long-context training beyond roughly 32K to 64K tokens once attention activations dominate memory. Use **expert parallelism** only for sparse MoE models with high-bandwidth all-to-all fabrics, because dense models gain nothing from it. Measure wall-clock step time, memory headroom, communication overlap, and straggler variance before scaling out further; more parallelism dimensions usually increase complexity faster than they increase throughput.

## 6. Active recall

### Question 1 — ZeRO memory calculation

A 13B-parameter model trains in mixed precision with Adam (16 bytes per parameter). With 32 GPUs, compare model-state memory per GPU for DDP, ZeRO Stage 1, and ZeRO Stage 3.

> [!success]- Show solution
> **Answer:** DDP needs $16 \times 13\text{B} = 208$ GB per GPU. Stage 1 needs $4\Psi + 12\Psi/N_d = 52 + 156/32 \approx 56.9$ GB. Stage 3 needs $16\Psi/N_d = 208/32 = 6.5$ GB, before activations and communication buffers.

### Question 2 — Ring all-reduce volume

Why does ring all-reduce transfer $2(N-1)/N$ bytes per link rather than $N$ times the message per link, and how does this change as $N$ grows?

> [!success]- Show solution
> **Answer:** In reduce-scatter each node sends and receives $(N-1)/N$ of the message over $N-1$ ring steps, totaling $(N-1)/N$ per link; all-gather repeats that, giving $2(N-1)/N$. The per-link volume approaches $2M$ as $N$ grows, independent of $N$, which is why bandwidth cost saturates while latency grows linearly with $N$ in a simple ring.

### Question 3 — Pipeline bubble

A 16-stage pipeline uses 32 microbatches. What is the bubble fraction, and how many microbatches would reduce it below 5 percent without interleaving?

> [!success]- Show solution
> **Answer:** Bubble $= 15/(32+15) = 15/47 \approx 0.319$, about 32 percent idle. For under 5 percent: $15/(m+15) < 0.05$ implies $m+15 > 300$, so $m > 285$, at least 286 microbatches. Interleaving virtual stages would cut the required count, at the cost of more communication.

### Question 4 — Tensor parallel degree

Your team proposes tensor parallelism degree 32 across four 8-GPU nodes to speed up a 70B model. Explain why this may be slower than TP = 8 with pipeline stages across nodes.

> [!success]- Show solution
> **Answer:** Tensor parallelism performs multiple all-reduces inside every Transformer layer, so its latency is dominated by interconnect latency and bandwidth. NVLink inside a node is far faster than InfiniBand across nodes, and degree 32 forces per-layer all-reduces across the slow fabric. TP = 8 keeps those collectives on NVLink while pipeline parallelism only exchanges activations at stage boundaries, matching traffic to the interconnect hierarchy.

### Question 5 — Expert parallelism all-to-all

Why does an imbalanced MoE router hurt distributed training throughput more under expert parallelism than under dense data parallelism?

> [!success]- Show solution
> **Answer:** Under expert parallelism, each token is dispatched to the rank hosting its selected expert via all-to-all; if one expert receives far more tokens, its rank becomes a straggler and every other rank waits at the combine barrier. Dense data parallelism splits work evenly by batch, so imbalance does not create per-rank compute skew unless input lengths vary. Load-balancing biases and capacity factors exist largely to prevent this expert-rank straggler effect.

## References

[1] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase et al. (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — Three-stage partitioning of optimizer states, gradients, and parameters with communication volume analysis.

[2] Mohammad Shoeybi, Mostofa Patwary, Raul Puri et al. (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — Column/row tensor-parallel linear layers and intra-layer model parallelism for Transformers.

[3] Yanli Zhao, Andrew Gu, Rohan Varma et al. (2023). *PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel.* arXiv:2304.11277. https://arxiv.org/abs/2304.11277 — FSDP design, wrapping policies, communication/computation overlap, and production scaling experience.

[4] Hao Liu, Matei Zaharia, and Pieter Abbeel (2023). *Ring Attention with Blockwise Transformers for Near-Infinite Context.* arXiv:2310.01889. https://arxiv.org/abs/2310.01889 — Sequence-parallel blockwise attention with ring communication overlap.

[5] DeepSeek-AI (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — Expert parallelism with node-limited routing, DualPipe bidirectional pipeline scheduling, and large-scale MoE training.

[6] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media — Roofline analysis, GPU/kernel performance, communication overlap, and distributed training systems engineering.
