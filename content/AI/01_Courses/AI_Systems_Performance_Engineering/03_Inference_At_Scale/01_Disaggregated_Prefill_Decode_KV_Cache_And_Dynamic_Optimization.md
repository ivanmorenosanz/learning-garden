---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 15–18."
  - "Zhong, Y., Liu, S., Chen, J., et al. (2024). DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving. arXiv:2401.09670."
  - "Kwon, W., Li, Z., Zhuang, S., et al. (2023). Efficient Memory Management for Large Language Model Serving with PagedAttention. arXiv:2309.06180."
  - "Zheng, L., Yin, L., Xie, Z., et al. (2023). SGLang: Efficient Execution of Structured Language Model Programs. arXiv:2312.07104."
  - "Leviathan, Y., Kalman, M., Matias, Y. (2022). Fast Inference from Transformers via Speculative Decoding. arXiv:2211.17192."
  - "DeepSeek-AI, Liu, A., Feng, B., et al. (2024). DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model. arXiv:2405.04434."
  - "DeepSeek-AI, Liu, A., Feng, B., et al. (2024). DeepSeek-V3 Technical Report. arXiv:2412.19437."
  - "Dao, T., Fu, D. Y., Ermon, S., et al. (2022). FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. arXiv:2205.14135."
  - "Ainslie, J., Lee-Thorp, J., de Jong, M., et al. (2023). GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints. arXiv:2305.13245."
  - "Holmes, C., Tanaka, M., Wyatt, M., et al. (2024). DeepSpeed-FastGen: High-throughput Text Generation for LLMs via MII and DeepSpeed-Inference. arXiv:2401.08671."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP|04 — Distributed training, 3D/5D parallelism, and FSDP]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/02_Dynamic_Inference_MoE_Routing_AI_Kernels_And_Production_Checklist|02 — Dynamic inference, MoE routing, AI kernels, and production checklist]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and model routing]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt caching and context engineering]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and continual improvement]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - inference
  - disaggregation
  - kv-cache
  - paged-attention
  - speculative-decoding
  - slo
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Disaggregated prefill-decode, KV cache, and dynamic optimization

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]] · Theme: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering#Theme 3 — Inference at scale|Theme 3 — Inference at scale]] · Prev: [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]] · Next: [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/02_Dynamic_Inference_MoE_Routing_AI_Kernels_And_Production_Checklist|02 — Dynamic inference, MoE routing, AI kernels, and production checklist]]

> [!abstract] Abstract
> Large language model inference splits into two phases with opposite hardware appetites: prefill processes the prompt in parallel and is compute-bound, while decode generates tokens one or a few at a time and is memory-bandwidth-bound on the KV cache [1][9]. This chapter explains why co-locating both phases on one GPU creates interference that makes strict time-to-first-token (TTFT) and time-per-output-token (TPOT) objectives hard to meet simultaneously, and how disaggregating prefill and decode onto separate worker pools resolves it, as analyzed and measured by DistServe [1][9]. It then develops the KV-cache machinery that makes disaggregated serving practical: pooled and reused KV blocks, PagedAttention block management [2], RadixAttention prefix sharing [3], zero-copy transfer, and FlashMLA-style decode kernels built on DeepSeek-V2's Multi-head Latent Attention [4]. It closes with speculative decoding [5], adaptive routing and admission control under SLOs, production observability, and a deployment checklist [1].

**In one sentence:** Serving at scale separates compute-heavy prefill from bandwidth-heavy decode, manages KV cache as a paged, shareable pool moved over fast interconnects, and admits requests so that latency objectives stay satisfied under load.

**If you remember only one thing:** Prefill and decode have opposite rooflines; putting them on the same GPUs and caches forces a compromise that goodput punishes, while disaggregating lets each phase run on hardware and parallelism tuned for its bottleneck.

## Start here: new to LLM inference at scale?

> [!info] New to disaggregated inference?
> Imagine a restaurant. A large order arrives: the kitchen preps all ingredients at once (prefill), then a waiter serves one bite at a time to a diner who eats slowly (decode). If the same kitchen must both prep huge new orders and deliver individual bites, a big order freezes every waiter and diners stare at empty plates. Separating the prep kitchen from the serving line lets prep scale on fast ovens (compute-bound GPUs) and serving scale on patient waiters (memory-bandwidth-bound GPUs), with a pass-through window (the RDMA network) moving the plated dish (KV cache) between them.

## 1. Prefill and decode have opposite rooflines

A transformer inference request has two stages. Prefill takes the full prompt of $T_p$ tokens and runs a forward pass, producing logits and filling the KV cache for all prompt tokens. Every token position is processed in parallel, so the dominant GEMMs have large batch dimensions: prefill is compute-bound and its cost grows with prompt length. Decode takes the last token plus the KV cache of all previous tokens and generates one token (or a few with speculative decoding) per step; the matrix-vector products have batch size one (or small batch), so arithmetic intensity is low and the kernel is memory-bandwidth-bound on reading the KV cache and weights [1].

Quantitatively, for a model with $L$ layers, hidden dimension $d$, and $H_{kv}$ key/value heads of dimension $d_h$ per layer, the KV cache per token in $b$ bytes per element is:

$$M_{\text{KV/token}} = 2 \cdot L \cdot H_{kv} \cdot d_h \cdot b \quad \text{bytes}$$

The factor 2 accounts for keys and values. For $L=32$, $H_{kv}=32$ (full MHA with head dim $d_h=128$, so $H_{kv} d_h = 4096$), $b=2$ (FP16), $M_{\text{KV/token}} = 2 \times 32 \times 32 \times 128 \times 2 = 524{,}288$ bytes = 512 KiB per token. A 4,096-token sequence uses 2 GiB of KV cache — and a batch of 128 such sequences needs 256 GiB, exceeding many single-GPU HBM capacities. That accounting explains both PagedAttention and grouped-query attention [7], which reduces $H_{kv}$ relative to $H_q$ to shrink the KV footprint.

| Property | Prefill | Decode |
| --- | --- | --- |
| Input parallelism | All $T_p$ prompt tokens in one pass | One token (or speculative batch) per step |
| Dominant operation | Large GEMMs over prompt | Small GEMM / GEMV reading weights and KV cache |
| Roofline regime | Compute-bound at large $T_p$ | Memory-bandwidth-bound |
| Latency metric | Time to first token (TTFT) | Time per output token (TPOT) / inter-token latency |
| Scaling lever | More compute, larger prompt batch, tensor parallelism | More KV-cache bandwidth, batching, speculative decoding, quantization |
| Sensitivity | Long prompts block co-located decode | Queueing behind new prefills lengthens TPOT |

*Table 1: Why prefill and decode interfere when co-located: the two phases stress different hardware resources and optimize different latency objectives [1].*

A single GPU running both phases must choose a batch composition: giving GPU cycles to prefill lowers TTFT for new requests but stalls ongoing decodes and raises TPOT; prioritizing decode keeps TPOT low but inflates TTFT under prompt load. Chunked prefill (splitting long prompts into chunks interleaved with decode steps) mitigates interference within a monolithic engine [1], but disaggregation removes the conflict structurally by giving each phase dedicated resources [1].

```mermaid
flowchart LR
    subgraph Client["Clients"]
        R["Requests with prompts"]
    end
    subgraph Router["Scheduler / Router"]
        G["Admission control & phase routing (model length, SLO)"]
    end
    subgraph Prefill["Prefill pool (compute-optimized)"]
        P1["Prefill worker: GEMM-heavy, large prompt batches"]
    end
    subgraph KV["KV-cache transport"]
        K["Paged KV blocks, zero-copy RDMA / NIXL transfer"]
    end
    subgraph Decode["Decode pool (memory-bandwidth-optimized)"]
        D1["Decode worker: FlashMLA / paged attention, continuous batching"]
    end
    R --> G
    G -->|"prompt"| P1
    P1 -->|"KV blocks + first token"| K
    K --> D1
    D1 -->|"stream tokens"| Out["Token stream to client"]
```

*Figure 1: Disaggregated prefill–decode architecture. Prefill workers process prompts in compute-bound batches, transfer paged KV blocks to decode workers over RDMA/NVLink, and decode workers stream tokens under continuous batching [1].*

## 2. Disaggregation economics: scaling each phase independently

Disaggregation allows independent scaling: choose the ratio of prefill to decode GPUs to match the workload's prompt-to-output token ratio, and even use different hardware generations or precision for each phase (with the constraint that KV layout and dtype must match across prefill and decode [1]). Fregly notes that disaggregating eliminates prefill-decode interference, and DistServe formalizes the same idea for goodput-optimized serving: it separates prefill and decode onto dedicated GPU pools, optimizes per-phase parallelism, and reports serving up to 7.4× more requests within strict latency SLOs than a non-disaggregated baseline [1][9].

Let $r_p$ and $r_d$ be the fractions of total GPU capacity assigned to prefill and decode, and let $\lambda$ be the arrival rate of requests with average prompt length $T_p$ and output length $T_d$. Capacity is balanced when the minimum of achievable prompt tokens per second in the prefill pool and achievable output tokens per second times average output length in the decode pool matches demand; the optimal ratio minimizes total GPUs subject to TTFT and TPOT SLOs. This is a constrained optimization:

$$\min_{N_p, N_d} \; N_p + N_d \quad \text{s.t.} \quad \text{TTFT}_{p99}(N_p, \lambda, T_p) \le S_{\text{TTFT}}, \quad \text{TPOT}_{p99}(N_d, \lambda, T_d, M_{\text{KV}}) \le S_{\text{TPOT}}$$

where $N_p, N_d$ are prefill and decode GPU counts and the latency functions come from queueing and roofline models or predeployment profiling. In practice engineers sweep the prefill/decode ratio under realistic traffic and rebalance dynamically using autoscaling.

The transfer itself has a cost: KV bytes per request $= T_p \cdot M_{\text{KV/token}}$. For a 2,000-token prompt with the 512 KiB/token model above, the KV transfer is 1 GiB per request. At 50 GB/s per decode worker link, that is 20 ms of transfer time — significant relative to a TTFT SLO, so transfer must overlap with prefill computation of later requests and decode of earlier ones, and KV must be compressed (fewer KV heads, FP8) or reused where possible.

> [!warning] Production / technical rigor note
> Disaggregation trades compute interference for network traffic and operational complexity. If requests are short-prompt/short-output or the interconnect between pools is slow, the KV transfer and extra hop can erase the benefit. Measure per-request KV transfer time and link utilization, and keep prefill and decode compatible in GPU family and dtype to avoid conversion overhead [1].

## 3. KV-cache management: PagedAttention, block pools, and zero-copy transfer

Naive serving pre-allocates a contiguous KV buffer per request sized to the maximum sequence length. This wastes memory due to internal fragmentation (reserving 8K slots for a request that uses 300 tokens) and external fragmentation (free gaps between buffers), limiting batch size and GPU utilization [2].

PagedAttention, introduced with vLLM, borrows virtual memory paging from operating systems [2]. The KV cache is divided into fixed-size blocks (for example 16 tokens per block); each sequence has a block table mapping logical token positions to physical block indices in a global pool. Blocks are allocated on demand as tokens are generated, so memory waste is bounded by the last partially filled block per sequence. Blocks can also be shared copy-on-write across sequences with common prefixes (e.g., parallel sampling or beam search) [2]. The result is near-zero fragmentation and much higher batch sizes, raising serving throughput.

$$M_{\text{waste,naive}} \approx \sum_i \left(T_{\max} - L_i\right) M_{\text{KV/token}}, \qquad M_{\text{waste,paged}} \le N_{\text{seq}} \cdot B_{\text{block}} \cdot M_{\text{KV/token}}$$

where $T_{\max}$ is the maximum reserved length, $L_i$ the actual sequence length, $N_{\text{seq}}$ the number of active sequences, and $B_{\text{block}}$ tokens per block. Prefill workers allocate KV blocks as they compute and write paged blocks into the pool; disaggregated engines transfer those physical blocks directly to the decode worker's pool (zero-copy RDMA or NIXL descriptors) and register the block table on the decode side [1]. A shared global KV pool (or tiered KV store extending to CPU memory and NVMe) lets decode workers access long-context caches without recomputing prefixes [1].

```python
"""Paged KV-cache memory accounting and block-table simulation (CPU-only)."""

def kv_bytes_per_token(n_layers, n_kv_heads, head_dim, dtype_bytes=2):
    return 2 * n_layers * n_kv_heads * head_dim * dtype_bytes

def paged_pool_capacity(gpu_mem_gb, kv_headroom_frac, block_tokens,
                        n_layers, n_kv_heads, head_dim, dtype_bytes=2):
    per_tok = kv_bytes_per_token(n_layers, n_kv_heads, head_dim, dtype_bytes)
    usable = gpu_mem_gb * (1e9) * kv_headroom_frac
    n_blocks = int(usable // (per_tok * block_tokens))
    return n_blocks, n_blocks * block_tokens

per_tok = kv_bytes_per_token(32, 32, 128)
print(f"KV per token: {per_tok / 1024:.0f} KiB")
blocks, cap_tokens = paged_pool_capacity(80, 0.6, 16, 32, 32, 128)
print(f"blocks: {blocks:,}, token slots: {cap_tokens:,}, "
      f"concurrent 4K seqs: {cap_tokens // 4096}")
# With GQA n_kv_heads=8 instead of 32, per-token KV drops 4x.
per_tok_gqa = kv_bytes_per_token(32, 8, 128)
print(f"GQA KV per token: {per_tok_gqa / 1024:.0f} KiB")
```

## 4. RadixAttention and prefix reuse

Many production requests share prefixes: system prompts, few-shot exemplars, retrieval context, conversation histories, or agent tool schemas. Recomputing the KV cache for a shared prefix wastes prefill compute. RadixAttention, introduced with SGLang, organizes the KV cache as a radix tree keyed by token sequences so that shared prefixes are stored once and reused across requests; eviction is LRU-based on tree nodes, and generation kernels can write new KV into the tree without copying existing blocks [3]. A request that extends an existing prefix needs only the new suffix prefilled, and multiple requests branching from the same prefix share the prefix's KV blocks in memory.

The benefit is both latency and capacity: for a workload where 80% of a prompt is a shared system instruction and retrieved context, prefilling that shared portion once turns repeated prefill work into a cache lookup. SGLang also introduces compressed finite-state-machine execution for structured generation (JSON schemas, constrained decoding), cutting repeated grammar-advance overhead across decode steps [3].

```mermaid
flowchart TB
    Root["root"] --> SYS["System prompt tokens: shared KV blocks"]
    SYS --> A["Conversation A: prefix blocks"]
    SYS --> B["Conversation B: prefix blocks"]
    SYS --> C["Few-shot example branch"]
    A --> A2["New suffix tokens (prefill only this)"]
    B --> B2["New suffix tokens"]
    C --> C2["New suffix tokens"]
```

*Figure 2: RadixAttention stores tokens in a radix tree of KV blocks. Requests sharing a prefix reuse the same blocks; only the divergent suffix is prefilled [3].*

A subtlety is cache-aware scheduling: when GPU memory is full, the scheduler should evict leaves by LRU and prefer to schedule queued requests whose prefixes are already cached, maximizing cache hit rate. Fregly stresses monitoring cache hit versus miss rates for prefix, prompt-embedding, and KV caches; a high miss rate signals wrong cache sizing, eviction policy, or scheduling [1].

> [!question]- Think first: Why does sharing prefix KV blocks not corrupt later decoding when two sequences diverge at token 100?
> **Solution:** Blocks before the divergence are identical bit-for-bit because both sequences had the same prefix tokens processed by the same model weights; they are immutable once written. At the divergence token, each sequence appends its own new tokens into newly allocated blocks (copy-on-write if a shared block were mutated, but appends go to fresh blocks), so each sequence's block table points to the shared prefix blocks plus its private suffix blocks. Reads during attention use each sequence's block table, so no interference occurs.

## 5. FlashMLA and the decode attention kernel

Decode attention reads a growing KV cache for one query token at a time, so it is bandwidth-bound and launch-latency-sensitive. DeepSeek's Multi-head Latent Attention (MLA), introduced with DeepSeek-V2, compresses keys and values into a low-dimensional latent vector that is cached and up-projected per layer, drastically shrinking KV cache size and decode memory traffic [4]. FlashMLA is the associated optimized decode kernel: it fuses multiple attention operations into a single kernel launch that processes multiple heads and time steps, raising arithmetic intensity and keeping math units busy even at small batch sizes [1]. Fregly presents its roofline: on Hopper H100, MLA with FlashMLA moves closer to the compute-bound region compared with GQA and MQA implementations, because the compressed latent cache reduces memory traffic while fusion raises intensity [1].

The engineering takeaway is broader than a specific kernel: decode performance is dominated by bytes of KV read per generated token; any technique that shrinks KV bytes (MLA [4], GQA [7], FP8 KV cache) or raises reuse per byte (fusing heads and steps, speculative decoding) moves the decode kernel toward the compute roof. Modern serving frameworks such as SGLang and vLLM integrate MLA/FlashMLA for DeepSeek-family models [1].

> [!question]- Think first: A decode kernel reads a 512 KiB KV cache per token for a 4,096-token context and runs at only 40% of HBM bandwidth. Its roofline classification is memory-bound. Name the first metric to check and the likely causes if it is below 40%.
> **Solution:** Check achieved DRAM bandwidth and occupancy/warp stalls. Causes of low HBM utilization: insufficient concurrent decode sequences (batch size 1 leaves few warps issuing loads), strided/paged block-table indirection causing uncoalesced KV reads, kernel launch latency relative to short work, or excessive synchronization per head. Fixes: continuous batching to raise concurrency, fused/paged attention kernel (FlashMLA/PagedAttention kernels) that loads contiguous blocks, CUDA Graphs to cut launch overhead, and GQA/MLA to reduce bytes per token.

## 6. Speculative decoding

Autoregressive decode generates one token per forward pass of the full model, which underutilizes compute at small batch sizes. Speculative decoding uses a cheaper draft model (or other proposer) to guess $\gamma$ tokens ahead, then the target model verifies all $\gamma$ guesses in a single forward pass; any prefix of accepted tokens is kept and the first rejected position is resampled from a corrected distribution, preserving the target model's output distribution exactly [5].

With single-token acceptance probability $\alpha$ per draft token (assuming independence for intuition), the expected number of tokens produced per verification step is:

$$\mathbb{E}[\text{tokens/step}] = \frac{1 - \alpha^{\gamma+1}}{1 - \alpha}$$

For $\gamma = 4$ and $\alpha = 0.8$, $\mathbb{E} = (1 - 0.8^5)/0.2 = (1 - 0.32768)/0.2 = 3.36$ tokens per target forward pass. Speedup depends on the ratio $c$ of draft cost to target cost: if the draft is much cheaper ($c \ll 1$), wall-time per token drops substantially; if the draft is nearly as expensive as the target, verification overhead can erase the gain. Acceptance rate depends on the draft quality and the task; it must be measured per workload. The exactness guarantee requires the rejection-sampling correction: when the target distribution is $p$ and draft $q$, the algorithm accepts a draft token with probability $\min(1, p/q)$ and resamples from the residual distribution $(p - q)_+$ on rejection [5].

Fregly also covers draft-and-verify variants and constrained decoding for structured output enforcement [1]. The same bandwidth argument explains why speculative decoding helps: at batch size 1, the target forward pass is memory-bound so verifying $\gamma+1$ tokens costs nearly the same time as verifying one, since weights and KV reads dominate; the extra tokens are almost free compute.

## 7. Routing, batching, and SLO admission control

Production serving must balance throughput against service-level objectives. Two layer-3 decisions dominate: which worker handles a request (routing) and whether to admit it now (admission control).

**MoE-aware routing and parallelism choice.** For sparse MoE models such as DeepSeek-R1/V3 (671B total, ~37B active parameters), routing tokens across expert-parallel GPUs causes all-to-all traffic; load imbalance creates stragglers [1][6]. At the engine level, different requests may be dispatched to model instances sharded with different parallelism depending on length and latency target — for example pure tensor parallelism for short latency-sensitive requests versus hybrid tensor+pipeline parallelism for long-throughput requests [1]. Pre-sharded instance pools let a router pick the sharding that best matches each request's SLO.

**Continuous batching and scheduling.** Iteration-level scheduling (continuous batching) admits new requests as soon as a decode slot frees, instead of waiting for a fixed batch to finish, improving GPU utilization and QoS [1][8]. Chunked prefill can bound prefill interruption of decode. Priority and deadline-aware scheduling protects interactive requests from batch jobs.

**Admission control.** When offered load exceeds capacity, unbounded queueing makes every request miss its SLO — a congestion collapse where goodput drops toward zero while GPU utilization stays high. Admission control bounds the number of in-flight requests based on measured capacity and KV memory: reject or queue with explicit backpressure when predicted p99 latency would exceed SLO. A simple token-bucket or concurrency limiter protects latency; more sophisticated controllers use measured TTFT/TPOT to adapt the concurrency limit.

A practical concurrency budget combines KV memory and latency:

$$N_{\text{active}} \le \min\left(\frac{M_{\text{KV,usable}}}{\bar{T}_{\text{ctx}} \cdot M_{\text{KV/token}}},\; N_{\text{latency}}\right)$$

where $M_{\text{KV,usable}}$ is KV memory available after weights and activations, $\bar{T}_{\text{ctx}}$ is average context length, and $N_{\text{latency}}$ is the concurrency at which p99 TPOT hits its SLO (measured empirically). Admission control rejects or queues beyond this bound.

```python
"""Speculative decoding expected tokens and SLO admission concurrency demo."""
def expected_tokens(alpha, gamma):
    if alpha == 1.0:
        return gamma + 1
    return (1 - alpha ** (gamma + 1)) / (1 - alpha)

for gamma in (2, 4, 6):
    print(gamma, round(expected_tokens(0.8, gamma), 2))

def max_concurrency(kv_mem_gb, ctx_tokens, kv_per_token_bytes, latency_cap):
    mem_cap = (kv_mem_gb * 1e9) // (ctx_tokens * kv_per_token_bytes)
    return min(int(mem_cap), latency_cap)

# 80 GB GPU, reserve 60% for KV, 4K context, GQA (8 KV heads) -> 128 KiB/token
print(max_concurrency(80 * 0.6, 4096, 128 * 1024, latency_cap=64))
```

## 8. Dynamic and adaptive optimizations, and the production checklist

Fregly's later chapters (19–20 and Appendix A) add runtime adaptation and operational discipline [1]:

- **Dynamic precision switching:** use FP8/FP4 for confident tokens and fall back to higher precision when the softmax entropy is high, balancing latency and accuracy [1].
- **Dynamic parallelism and pre-sharded pools:** route per request to TP or hybrid TP+PP instances [1].
- **Autoscaling and heterogeneous fleets:** scale prefill and decode pools independently, possibly on different GPU generations [1].
- **AI-assisted kernel optimization:** reasoning models can generate and iteratively verify CUDA/Triton kernels, but outputs must be profiled and correctness-tested [1].
- **Instrumentation:** collect GPU metrics with DCGM/Prometheus (SM utilization, HBM use, NVLink/PCIe throughput, temperature, power), application metrics (requests/s, TTFT and TPOT p50/p95/p99, active contexts, tokens/s), and cache metrics (prefix/KV cache hit rate and utilization) [1].

| Tier | Metric | Why it matters | Typical action |
| --- | --- | --- | --- |
| Latency | TTFT p99, TPOT p99 | Core SLOs users feel | Rebalance prefill/decode, admit fewer requests, chunk prefill |
| Throughput | Output tokens/s per GPU, request goodput | Cost efficiency | Continuous batching, speculative decoding, quantization |
| KV cache | Utilization %, hit rate, eviction rate, transfer latency | Bounds concurrency and memory | Resize pool, tune eviction, enable prefix caching, compress KV |
| Compute | SM utilization, Tensor Core %, achieved HBM GB/s | Detects kernel inefficiency | Profile with Nsight, fuse kernels, fix occupancy |
| Network | NVLink/IB throughput, all-to-all latency | Bounds MoE and disaggregated transfer | Topology-aware placement, overlap comm/compute |
| Reliability | Restart rate, preemption rate, OOM events | Goodput leaks | Admission control, graceful drain, checkpoint serving state |

*Table 2: Production serving observability checklist, linking each metric class to the lever it drives [1].*

**Production readiness checklist:**

1. Profile prefill and decode separately to confirm each phase's roofline and achievable throughput on the target hardware.
2. Choose prefill/decode GPU ratio from measured traffic distribution; validate p99 TTFT and TPOT under burst load.
3. Enable paged KV blocks and prefix caching; monitor fragmentation, hit rate, and eviction.
4. Verify KV transfer bandwidth and overlap across pools; test failover when a prefill or decode worker dies mid-request.
5. Measure speculative decoding acceptance rate and net speedup per task; disable it where acceptance is low.
6. Configure admission control and autoscaling tied to SLO metrics, not raw GPU utilization alone.
7. Set precision policy (BF16/FP8, dynamic fallback) and validate quality on evaluation sets.
8. Validate correctness of custom kernels and attention implementations against reference outputs before rollout.
9. Maintain dashboards and alerts on TTFT/TPOT percentiles, KV hit rate, GPU throttling, and error rate.
10. Run chaos tests (node failure, KV transfer timeout, overload) and record recovery behaviour.

## 9. Bad versus good: tuning a serving deployment

**Bad:** A team deploys a 70B model with one monolithic engine, large static batching, and pre-allocated KV buffers for maximum context length. Under mixed traffic, long prompts block short chats for seconds, throughput per GPU is low because batch size is limited by fragmented KV memory, and every new tenant with a long system prompt pays full prefill cost. They respond by increasing GPU count, which raises cost without fixing latency.

**Good:** The team disaggregates prefill and decode, uses PagedAttention block pools with continuous batching, enables RadixAttention prefix caching for shared system prompts, compresses KV with GQA/MLA, routes structured-output requests to a constrained-decoding engine, and sizes admission control from measured SLO-based concurrency. TTFT p99 falls and TPOT stays within budget under burst traffic, so fewer GPUs serve more SLO-compliant requests.

## Key takeaways

- Prefill is compute-bound and parallel over prompt tokens; decode is memory-bandwidth-bound and sequential, making their co-location an inherent latency conflict [1].
- Disaggregating prefill and decode onto separate pools removes interference, permits independent scaling and heterogeneous hardware, and relies on fast KV-cache transfer between pools [1].
- KV cache per token equals $2 L H_{kv} d_h b$ bytes; for 32 layers, 32 KV heads, $d_h=128$ FP16 this is 512 KiB/token, making KV memory the primary concurrency constraint.
- PagedAttention eliminates KV fragmentation with fixed-size blocks and block tables, enabling near-full memory utilization and copy-on-write sharing [2].
- RadixAttention stores shared prefix KV in a radix tree, letting requests reuse prompt caches and prefilling only divergent suffixes [3].
- FlashMLA and DeepSeek-V2's Multi-head Latent Attention compress the KV cache and fuse decode attention, increasing arithmetic intensity and reducing memory traffic [1][4].
- Speculative decoding verifies multiple draft tokens in one target forward pass and preserves the target distribution via rejection sampling; expected tokens per step is $(1-\alpha^{\gamma+1})/(1-\alpha)$ [5].
- Continuous batching, MoE-aware routing across pre-sharded parallelism pools, and admission control protect TTFT/TPOT SLOs under overload [1].
- Production observability must cover latency percentiles, token throughput, KV cache hit rate and utilization, compute and network metrics, and correctness of speculative and compressed paths [1].

## Chapter exam

Pass bar: solve at least 5 of 6 with notes and AI closed. Study plan: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]].

### Question 1

A model has 24 layers, 8 KV heads with head dimension 128, FP16 KV cache. Compute KV bytes per token and the total KV memory for 64 concurrent sequences averaging 2,000 tokens. How many 16-token blocks are needed?

> [!success]- Show solution
> **Answer:** $M_{\text{KV/token}} = 2 \times 24 \times 8 \times 128 \times 2 = 98{,}304$ bytes = 96 KiB/token. Total $= 64 \times 2000 \times 98{,}304 \approx 12.58$ GB. Tokens total $= 128{,}000$; blocks $= \lceil 2000/16 \rceil \times 64 = 125 \times 64 = 8{,}000$ blocks (assuming each sequence rounds up to its last partial block; exact block capacity $128{,}000/16 = 8{,}000$). With PagedAttention, waste is at most one partial block per sequence: $64 \times 15 \times 96\text{ KiB} \approx 92$ MB, less than 1%.
>
> **Why:** KV size scales linearly with layers, KV heads, head dimension, precision, and concurrency; paging bounds internal fragmentation to the tail block.

### Question 2

Explain why a co-located inference engine struggles to satisfy both tight TTFT and tight TPOT SLOs, and how disaggregation changes the problem.

> [!success]- Show solution
> **Answer:** A co-located engine shares GPU compute and memory bandwidth between prefill and decode. Prioritizing a long prompt prefill (compute-bound, occupying SMs) delays in-flight decode steps, raising TPOT and causing p99 TPOT violations; prioritizing decode delays new requests' prefill, raising TTFT. Batching more requests also worsens TTFT because new requests wait for the slowest prefill. Disaggregation places prefill on dedicated compute-oriented workers and decode on dedicated bandwidth-oriented workers, so each phase is scheduled against its own SLO without interfering with the other; the cost is KV transfer over the network and independent pool sizing.
>
> **Why:** The interference is a shared-resource conflict between two workloads with opposite bottlenecks; separating resources turns a coupled scheduling problem into two independently constrained ones.

### Question 3

A 4,000-token prompt produces a KV cache of 2 GiB. Prefill computes at 200 ms, and the KV transfer to the decode worker runs at 25 GB/s. Compute the exposed TTFT if transfer is not overlapped, and explain one technique to hide it and one technique to reduce the bytes.

> [!success]- Show solution
> **Answer:** Transfer time $= 2\text{ GiB}/25\text{ GB/s}$; use $2 \times 2^{30} = 2.147$ GB → $2.147/25 = 85.9$ ms. Exposed TTFT $= 200 + 86 = 286$ ms. Hiding: pipeline transfer of KV blocks as they are produced during prefill (block-level streaming) or overlap transfer with the next request's prefill so the decode worker receives blocks before prefill completes; chunk the prompt and send blocks incrementally. Reducing bytes: use GQA/MLA to shrink KV per token, FP8 KV cache (halves bytes), or prefix caching so shared prompt KV is not recomputed/transferred.
>
> **Why:** TTFT includes prefill plus first-token decode; unoverlapped KV transfer sits directly on the critical path, so both bandwidth and overlap matter.

### Question 4

With speculative decoding, draft length $\gamma = 5$ and per-token acceptance probability $\alpha = 0.7$. Compute expected tokens per verification step. If the draft model takes 15% of the target model's per-forward time, estimate the speedup in tokens per unit time relative to standard decoding with batch size 1.

> [!success]- Show solution
> **Answer:** $\mathbb{E} = (1 - 0.7^6)/(1 - 0.7) = (1 - 0.117649)/0.3 = 2.941$ tokens/step. Standard decode: 1 token per target forward (time 1 unit). Speculative step time: draft generation of 5 tokens $\approx 5 \times 0.15 = 0.75$ target-forward units plus 1 target verification forward = 1.75 units (ignoring implementation overheads; sometimes draft is one autoregressive pass each, hence 5 draft forwards). Tokens/time $= 2.941/1.75 = 1.68$ tokens per unit versus 1.0 → roughly 1.68× faster (less any kernel and rejection-resample overhead).
>
> **Why:** Speedup requires both high acceptance to produce multiple tokens per target pass and a cheap draft; if the draft cost rises relative to the target, the denominator grows and speedup shrinks.

### Question 5

A serving cluster hits 95% GPU utilization and 100% KV-cache utilization during a traffic burst, but p99 TTFT triples and goodput falls. Explain the failure mode and describe an admission-control policy and one KV-side fix.

> [!success]- Show solution
> **Answer:** This is queueing congestion: the engine keeps admitting requests until KV memory is full and queues explode; jobs wait behind long prefills and decode batches grow, so tail latency blows past SLO and completed-on-time goodput collapses despite high utilization. Admission control: cap in-flight requests using the concurrency budget $N_{\text{active}} \le \min(M_{\text{KV,usable}}/(\bar{T}_{\text{ctx}} M_{\text{KV/token}}), N_{\text{latency}})$, reject or queue with 429/backpressure when at the cap, and prioritize requests by deadline; use measured TPOT/TTFT to adapt the cap. KV-side fixes: enable prefix caching (RadixAttention) to reuse shared prompt KV, shrink KV with GQA/MLA or FP8 KV, tune block size and eviction policy, and offload idle caches to CPU/NVMe tier so active requests retain fast memory.
>
> **Why:** Utilization is not goodput; once the bottleneck resource saturates, additional load increases latency without increasing completions, so limiting admission protects both latency and useful throughput.

### Question 6

You are asked to raise the sharing ratio of a multi-tenant assistant whose requests all begin with one of five 3,000-token system prompts. Describe the KV-cache design you would use and estimate the memory saving versus no sharing for 200 concurrent conversations of 4,000 tokens each, given 256 KiB KV per token.

> [!success]- Show solution
> **Answer:** Use RadixAttention-style radix-tree prefix cache over paged KV blocks: each of the five shared 3,000-token prefixes is computed and stored once; each conversation stores only its unique 1,000-token suffix plus block-table references to the shared prefix. Without sharing: $200 \times 4{,}000 \times 256\text{ KiB} = 200 \times 1{,}000\text{ MiB} = 200{,}000\text{ MiB} \approx 195.3$ GiB. With sharing: prefixes $5 \times 3{,}000 \times 256\text{ KiB} = 3{,}750\text{ MiB}$; suffixes $200 \times 1{,}000 \times 256\text{ KiB} = 50{,}000\text{ MiB}$; total $\approx 53{,}750\text{ MiB} \approx 52.5$ GiB, a saving of about 73%. Prefill work for shared prefixes is also paid five times instead of 200.
>
> **Why:** Prefix KV blocks are immutable and shared by reference through block tables; memory and prefill compute scale with unique tokens plus unique prefixes rather than total token occurrences.

## References

[1] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Chapters 15–20 and Appendix A (multinode inference, inference profiling, disaggregated prefill/decode, advanced KV cache tuning, dynamic adaptive inference, production checklist) — primary source for this chapter.

[2] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, Ying Sheng, Lianmin Zheng, Cody Hao Yu, Joseph E. Gonzalez, Hao Zhang, Ion Stoica (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — paged KV-cache memory management with block tables and copy-on-write sharing.

[3] Lianmin Zheng, Liangsheng Yin, Zhiqiang Xie, Chuyue Sun, Jeff Huang, Cody Hao Yu, Shiyi Cao, Christos Kozyrakis, Ion Stoica, Joseph E. Gonzalez, Clark Barrett, Ying Sheng (2023). *SGLang: Efficient Execution of Structured Language Model Programs.* arXiv:2312.07104. https://arxiv.org/abs/2312.07104 — RadixAttention prefix-cache reuse and fast constrained decoding.

[4] DeepSeek-AI, Aixin Liu, Bei Feng, et al. (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model.* arXiv:2405.04434. https://arxiv.org/abs/2405.04434 — Multi-head Latent Attention (MLA) that compresses the KV cache and motivates FlashMLA decode kernels.

[5] Yaniv Leviathan, Matan Kalman, Yossi Matias (2022). *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. https://arxiv.org/abs/2211.17192 — draft-and-verify speculative decoding with exact distribution-preserving rejection sampling.

[6] DeepSeek-AI, Aixin Liu, Bei Feng, et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — 671B-parameter MoE with 37B active parameters, expert parallelism, and load balancing.

[7] Joshua Ainslie, James Lee-Thorp, Michiel de Jong, Yury Zemlyanskiy, Federico Lebrón, Sumit Sanghai (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — grouped-query attention that reduces KV-cache heads and memory.

[8] Connor Holmes, Masahiro Tanaka, Michael Wyatt, Ammar Ahmad Awan, Jeff Rasley, Samyam Rajbhandari, Reza Yazdani Aminabadi, Heyang Qin, Arash Bakhtiari, Lev Kurilenko, Yuxiong He (2024). *DeepSpeed-FastGen: High-throughput Text Generation for LLMs via MII and DeepSpeed-Inference.* arXiv:2401.08671. https://arxiv.org/abs/2401.08671 — continuous batching and dynamic SplitFuse scheduling for high-throughput LLM serving.

[9] Yinmin Zhong, Shengyu Liu, Junda Chen, et al. (2024). *DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving.* arXiv:2401.09670. https://arxiv.org/abs/2401.09670 — disaggregated prefill/decode serving with SLO-aware resource allocation and goodput maximization.

**Next chapter:** Continue to [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/02_Dynamic_Inference_MoE_Routing_AI_Kernels_And_Production_Checklist|02 — Dynamic inference, MoE routing, AI kernels, and production checklist]] for runtime-adaptive serving and the production diagnostic checklist.
