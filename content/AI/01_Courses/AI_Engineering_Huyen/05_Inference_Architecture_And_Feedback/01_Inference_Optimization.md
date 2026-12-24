---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 9"
  - "Williams et al. (2009) — Roofline: An Insightful Visual Performance Model for Multicore Architectures"
  - "Dao et al. (2022) — FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness"
  - "Dao (2023) — FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning"
  - "Kwon et al. (2023) — Efficient Memory Management for Large Language Model Serving with PagedAttention"
  - "Leviathan et al. (2022) — Fast Inference from Transformers via Speculative Decoding"
  - "Ainslie et al. (2023) — GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints"
  - "Holmes et al. (2024) — DeepSpeed-FastGen: High-throughput Text Generation for LLMs via MII and DeepSpeed-Inference"
  - "Zheng et al. (2023) — SGLang: Efficient Execution of Structured Language Model Programs"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - inference
  - optimization
  - performance
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Inference optimization

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Theme: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering#Theme 5 — Production optimization, architecture, and user feedback|Theme 5 — Production optimization, architecture, and user feedback]] · Prev: [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis|02 — Dataset engineering and synthesis]] · Next: [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback|02 — AI engineering architecture and user feedback]]

> [!abstract] Abstract
> Production inference cost and latency are governed by the Roofline model: prefill processes all prompt tokens in parallel at high arithmetic intensity and is compute-bound, whereas autoregressive decode reloads model weights for every emitted token at low arithmetic intensity and is memory-bandwidth-bound [1][2]. Naming the bottleneck determines which levers matter — weight quantization and bandwidthefficient attention kernels address decode, while batching, prompt caching, and disaggregated serving maximize goodput (SLO-compliant requests per second) across both regimes [1]. The chapter defines the measurement vocabulary (TTFT, TPOT, $p95$/$p99$ latency, MFU, MBU, goodput), then surveys hardware and memory hierarchy, model-level optimizations (quantization, pruning, distillation, speculative decoding [6], inference with reference, Medusa/Lookahead), KV-cache management (GQA [7], PagedAttention [5], FlashAttention [3][4]), and service-level scheduling (continuous batching, chunked and disaggregated prefill/decode, prefix caching [8], and tensor/replica parallelism [1]). Every optimization must be re-evaluated against the quality suite and published with explicit metric definitions.

**In one sentence:** Inference optimization makes a trained foundation model faster and cheaper to run in production by removing compute and memory-bandwidth bottlenecks at the hardware, model, and serving levels.

**If you remember only one thing:** Transformer inference has two distinct regimes — **prefill** is compute-bound (processing input tokens in parallel), and **decode** is memory-bandwidth-bound (loading model weights repeatedly to emit one token at a time) — so the right optimization always depends on which bottleneck you are hitting.

## Prerequisites

- Transformer prefill and autoregressive decoding basics from [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/02_Understanding_Foundation_Models|02 — Understanding foundation models]].
- Numerical precision formats (`FP32`, `FP16`, `BF16`, `TF32`, `INT8`, `INT4`) and quantization basics from [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT|01 — Finetuning, memory bottlenecks, and PEFT]].
- Model distillation concepts from [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis|02 — Dataset engineering and synthesis]].
- Deep dives that pair with this chapter: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]] for engine internals, PagedAttention, continuous/chunked batching, and serving economics, and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]] for routing traffic across model tiers and caches.

> [!info] New to inference optimization?
> Picture a kitchen serving orders one plate at a time. When a big table submits ten dishes at once, the chef can chop in bulk — knife work saturates and the kitchen runs at compute speed. But when each new plate requires walking back to the pantry to fetch a single ingredient, the chef spends most of the time walking instead of cooking — that is memory-bandwidth-bound decoding. Speeding up the kitchen therefore means either making the walk shorter (fewer bytes per weight: quantization), carrying several orders in one trip (batching), fetching shared ingredients once and reusing them (prompt caching), or hiring a fast runner to fetch probable next ingredients in advance (speculative decoding).

```mermaid
flowchart LR
    A["KV-Cache Bottleneck (Linear in B and S)"] --> B["Redesign Attention"]
    A --> C["Manage KV Memory"]
    A --> D["Optimize Kernels"]
    B --> B1["MQA / GQA / MLA"]
    B --> B2["Local Windowed & Cross-Layer"]
    C --> C1["PagedAttention (vLLM)"]
    C --> C2["KV Quantization & Eviction"]
    D --> D1["FlashAttention (SRAM Fusion)"]
    D --> D2["Ring Attention (Long Context)"]
```

*Figure 1: Taxonomy of KV-cache optimization levers. The cache grows linearly with batch size and sequence length, so engines attack attention architecture, memory management, or kernels [1][3][5].*

## 1. Understanding inference bottlenecks

An **inference server** hosts trained models on hardware accelerators and executes forward passes for incoming requests. It sits inside a broader **inference service** that also receives, routes, batches, and preprocesses requests before sending them to the server.

Optimization always starts by identifying what slows a workload down. Every inference workload hits one of two primary bottlenecks introduced by the Roofline model [2]:

- **Compute-bound:** Completion time is limited by how many arithmetic operations the chip can execute per second (FLOP/s). Image generation models like Stable Diffusion and LLM prefill are typically compute-bound.
- **Memory-bandwidth-bound:** Completion time is limited by how fast data moves between memory and compute cores (bytes per second). Autoregressive LLM decoding is typically memory-bandwidth-bound.

Systems engineers usually mean **memory-bandwidth-bound** (data transfer speed) when they say "memory-bound." ML engineers often mean **memory-capacity-bound** (running out of VRAM and hitting an OOM error). When you split an oversized model across GPU and CPU memory to avoid OOM, you turn a capacity problem into a bandwidth problem.

Think of **arithmetic intensity** like reading a recipe versus cooking a meal. If you carry a massive cookbook from the shelf (memory access) just to chop a single carrot (arithmetic), you spend almost all your time walking — that is low arithmetic intensity, or bandwidth-bound. If you carry one recipe and then spend an hour dicing fifty vegetables, your chopping speed limits you — that is high arithmetic intensity, or compute-bound.

Formally, arithmetic intensity is the ratio of math operations performed per byte moved from memory:

$$\text{Arithmetic Intensity} = \frac{\text{FLOPs}}{\text{Bytes Accessed}}$$

- Numerator: floating-point operations required by the workload.
- Denominator: bytes transferred between memory and compute units.
- High ratio places a workload under the flat compute roof; low ratio places it under the bandwidth-limited slope [2].

A **roofline chart** plots achievable performance (FLOP/s, log scale) against arithmetic intensity (FLOPs/byte, log scale). Under the sloped left side of the roof, your workload is starving for data (memory-bandwidth-bound); under the flat top of the roof, your chip's math units are saturated (compute-bound).

In transformer inference, the two steps sit on opposite sides of the roof:

- **Prefill:** The model processes all prompt tokens in parallel and populates the initial KV cache. Because many tokens multiply against the same weight matrices at once, arithmetic intensity is high — prefill is **compute-bound**.
- **Decode:** The model generates one output token per step. Each step reads the entire weight matrix from high-bandwidth memory (HBM) just to produce a single token, so arithmetic intensity is tiny — decode is **memory-bandwidth-bound**.

### Online APIs vs. batch APIs

Providers split inference traffic into two API tiers based on latency tolerance:

*Table 1: Online versus batch inference API tiers.*

| Dimension | Online API | Batch API |
| :--- | :--- | :--- |
| **Primary goal** | Low latency for interactive users | Low cost and high throughput |
| **Typical turnaround** | Seconds (often streamed token by token) | Minutes to hours |
| **Common workloads** | Chatbots, coding assistants, live support | Synthetic data generation, periodic summaries, document onboarding, model migration, reindexing |
| **Typical pricing** | Standard per-token rate | Often ~50% cheaper than online APIs |

Streaming mode lowers perceived wait time by emitting each token as soon as it is decoded. The trade-off is safety: you cannot inspect or score the full response before the user begins reading it.

In traditional ML, batch inference **precomputes** predictions before requests arrive (such as nightly recommendations). Foundation model prompts are open-ended, so a foundation model batch API still computes responses **after** requests arrive — it simply relaxes the deadline so the server can maximize batching and use cheaper capacity.

With the two API tiers and roofline regimes in mind, consider how hardware choices affect real-time chat performance.

> [!question]- Think first: A team serves an autoregressive LLM for real-time chat. Their profiling shows decode steps are memory-bandwidth-bound. Should they buy a GPU with 2x more FLOP/s or 2x more HBM bandwidth?
> **Solution:** Choose the GPU with 2x more **HBM bandwidth**. Because decode spends most of its time moving model weights from memory to compute units for each single token, extra FLOP/s will mostly sit idle while throughput and TPOT stay flat.

## 2. Inference performance metrics

Users judge an inference service primarily by **latency**, while engineering teams also track **throughput**, **goodput**, and **utilization** to control cost.

### Latency: TTFT, TPOT, and percentiles

Total end-to-end latency is broken into two phases that map directly to prefill and decode:

- **Time to First Token (TTFT):** How long the user waits before seeing the first token. This reflects the prefill phase and scales with prompt length.
- **Time Per Output Token (TPOT):** How long each subsequent output token takes to generate (also tracked as **TBT**, time between tokens, or **ITL**, inter-token latency). A TPOT of ~120 ms (6–8 tokens/s) matches fast human reading speed.

Intuitively, total latency equals the initial wait plus the time to stream every generated token:

$$\text{Total Latency} = \text{TTFT} + \text{TPOT} \times N_{\text{output tokens}}$$

- $\text{TTFT}$: prefill latency until the first token appears.
- $\text{TPOT}$: average inter-token decode latency.
- $N_{\text{output tokens}}$: number of tokens in the response.

For example, if TTFT is 0.4 s and TPOT is 0.05 s, a 200-token response takes `0.4 + 0.05 × 200 = 10.4 s`.

For agentic or chain-of-thought workflows that hide intermediate reasoning tokens, the model's internal TTFT is much shorter than what the user experiences. Many teams track **time to publish** to measure when the first *user-visible* token appears.

Always measure latency with **percentiles** (`p50`, `p90`, `p95`, `p99`), never averages. Suppose 10 requests have TTFTs of 100, 102, 100, 100, 99, 104, 110, 90, 3,000, and 95 ms: the median (`p50`) is 100 ms, while the mean is **390 ms** — a single outlier makes the entire service look nearly 4x slower than typical reality.

### Throughput, cost, and goodput

**Throughput** measures completed work per unit time, usually in output **tokens per second (TPS)** or **requests per minute (RPM)**. Always track input and output throughput separately because prefill and decode have different bottlenecks.

Throughput converts directly into compute cost. Suppose a server costs **$2.00/hour** and generates **100 output tokens/s** (`360,000` tokens/hour):

- Cost per 1M output tokens = `($2.00 / 360,000) × 1,000,000 = $5.56`.
- For 1,000 requests averaging 200 output tokens (`200,000` tokens), decode cost = **$1.11**.
- If prefill runs at 100 requests/minute (`6,000` requests/hour) on $2.00/hour hardware, prefill cost for 1,000 requests = `($2.00 / 6,000) × 1,000 = $0.33`.
- Total compute cost per 1,000 requests = `$1.11 + $0.33 = $1.44`.

Batching can easily double or triple throughput, but it increases latency. Optimizing purely for raw throughput hurts user experience, so many teams track **goodput**: the number of requests per second that **meet your latency SLO** (service-level objective).

If a service completes 10 requests per second (RPS), but only 3 satisfy both `TTFT ≤ 200 ms` and `TPOT ≤ 100 ms`, its goodput is **3 RPS**.

### Utilization: GPU utilization vs. MFU and MBU

`nvidia-smi` reports **GPU utilization** as the percentage of time a GPU is doing *any* work — a GPU executing 1 operation per second out of a 100-operation capacity can still report 100% utilization. Use two sharper metrics instead:

- **MFU (Model FLOP/s Utilization):** Observed throughput divided by theoretical peak throughput at advertised FLOP/s. An inference service producing 20 tokens/s on a chip theoretically capable of 100 tokens/s has 20% MFU.
- **MBU (Model Bandwidth Utilization):** Fraction of peak memory bandwidth actually consumed during decoding:

$$\text{MBU} = \frac{\text{Parameter Count} \times \text{Bytes per Parameter} \times \text{Tokens/s}}{\text{Theoretical Peak Bandwidth}}$$

- Parameter count $\times$ bytes per parameter: model weight size read per decode step.
- Tokens/s: decode throughput achieved.
- Denominator: GPU's theoretical peak HBM bandwidth in bytes/s.

Let's work a concrete example for a **7B-parameter model in FP16** (2 bytes/parameter) running at **50 tokens/s** on an A100-80GB GPU with **2 TB/s** (`2,000 GB/s`) peak bandwidth:

- Bandwidth used = `7 × 10^9 × 2 bytes × 50 tokens/s = 700 GB/s`.
- MBU = `700 GB/s / 2,000 GB/s = 35%`. (At 100 tokens/s, bandwidth would be `1,400 GB/s`, or **70% MBU**.)

Compute-bound workloads (prefill, training) typically show higher MFU and lower MBU. Bandwidth-bound workloads (decode) show lower MFU and higher MBU.

**Bad:** Sizing a GPU cluster by chasing 95% `nvidia-smi` utilization and average latency.

**Good:** Tracking `p95`/`p99` TTFT and TPOT, goodput against explicit SLOs, and cost per request alongside MFU and MBU.

> [!warning] Technical rigor note: MBU arithmetic and measurement-tool definitions
> The published Chapter 9 print contains an arithmetic typo in the MBU example (`7B × 2 × 100 = 700 GB/s` alongside a 50 tokens/s setup). The verified math above is **7B × 2 bytes × 50 tokens/s = 700 GB/s = 35% MBU** and **7B × 2 bytes × 100 tokens/s = 1,400 GB/s = 70% MBU** on a 2,000 GB/s GPU. Also confirm your benchmark tool's metric definition: some tools start ITL after token 2 (excluding TTFT), while others include TTFT, producing different reported numbers for the same trace. Always publish the tool name, version, and metric definition with the measurement.

## 3. AI accelerators and the memory hierarchy

CPUs use a few dozen powerful cores tuned for sequential tasks and OS work. GPUs use thousands of smaller cores tuned for parallel **matrix multiplication** (`matmul`), which accounts for over 90% of floating-point operations in neural networks.

Specialized AI accelerators extend this idea further — including Google **TPUs** (tensor-first architectures), Groq **LPUs** (low-latency inference), AMD GPUs, Intel Gaudi, AWS Inferentia, and edge chips. Because inference can account for up to **90% of lifetime ML compute costs**, many modern chips optimize specifically for lower precision and fast memory access rather than maximum training capacity.

Three hardware specs govern accelerator selection:

1. **Compute (FLOP/s):** Peak math throughput, which doubles roughly each time you halve precision. On an NVIDIA H100 SXM (with sparsity), peak Tensor Core throughput is `989 TFLOP/s` in TF32, `1,979 TFLOP/s` in FP16/BF16, and `3,958 TFLOP/s` in FP8.
2. **Memory size and bandwidth:** Accelerators rely on a three-tier memory hierarchy:
   - **CPU DRAM:** Largest capacity (tens of GB to 1+ TB), lowest bandwidth (~25–50 GB/s).
   - **GPU HBM (High-Bandwidth Memory):** 3D-stacked VRAM close to the chip (typically 24–80+ GB), fast bandwidth (256 GB/s to 1.5–3+ TB/s).
   - **GPU On-Chip SRAM:** Tiny L1/L2 cache directly on the die (≤ 40 MB), blazingly fast (> 10 TB/s).
3. **Power consumption (TDP):** Measured in watts under typical peak heat load. An H100 running flat-out for a year draws roughly **7,000 kWh** — about 70% of an average U.S. household's annual electricity usage.

Standard Python and PyTorch code cannot explicitly orchestrate how tensors move between HBM and SRAM. That is why inference engineers write custom **kernels** in **CUDA** (NVIDIA), **ROCm** (AMD), or **Triton** (OpenAI) using four core techniques: **vectorization**, **parallelization**, **loop tiling**, and **operator fusion**.

## 4. Model-level optimization

Model-level optimizations modify the model, its weights, or its decoding algorithm. Unlike service-level optimizations, they can slightly alter output quality, so always re-run your evaluation suite after applying them.

### Model compression: quantization, pruning, and distillation

- **Quantization:** Lowers numerical precision (for example, FP16 → INT8 or INT4) to shrink memory footprint and reduce bytes moved per token. **Weight-only quantization** is the most popular technique because it is simple and directly relieves the decode bandwidth bottleneck. **Post-Training Quantization (PTQ)** calibrates a trained model quickly without retraining; **Quantization-Aware Training (QAT)** simulates quantization during training to preserve more accuracy; **weight+activation quantization** (such as FP8/INT8) also accelerates compute-bound matrix multiplications.
- **Pruning:** Either removes entire neurons/layers (changing architecture) or zeroes out the least useful weights (creating sparsity). Despite impressive academic results, pruning is less common in production because sparse matrices rarely accelerate well on standard GPU hardware without specialized support.
- **Distillation:** Trains a smaller student model to imitate a larger teacher model's outputs or logits, shrinking inference cost while preserving task-specific quality.

### Overcoming the autoregressive decoding bottleneck

Because each output token requires loading the entire model from HBM, one output token can cost 2–4× more than an input token on commercial APIs — and take roughly as long as processing ~100 input tokens. Three techniques accelerate decoding without losing quality:

1. **Speculative decoding:** A small, fast **draft model** generates `K` candidate tokens sequentially. The large **target model** then verifies all `K` tokens in parallel in a single forward pass — turning sequential decode into parallel, prefill-like work using idle FLOPs [6]. It accepts the longest matching prefix of `j` tokens plus one correction token (`j + 1` tokens in one step). In DeepMind's Chinchilla-70B test, a 4B draft model ran 8× faster per token (1.8 ms vs. 14.1 ms) and cut overall latency by more than half with zero quality change [6].
2. **Inference with reference:** Works like speculative decoding without a separate draft model. Whenever the output copies spans verbatim from the input (such as RAG quotes, code edits, or multi-turn chats), it proposes matching spans directly from the prompt for parallel verification — delivering up to ~2× speedup on overlap-heavy workloads.
3. **Parallel decoding (Medusa and Lookahead):** Breaks strict left-to-right dependence by predicting multiple future tokens at once. **Lookahead decoding** uses iterative Jacobi verification from the same model. **Medusa** attaches extra lightweight decoding heads to a frozen backbone to predict `t+2`, `t+3`, ..., then verifies candidates with tree-based attention.

> [!question]- Think first: Why does speculative decoding give little or no speedup when your inference server is already compute-bound (MFU near maximum)?
> **Solution:** Speculative decoding relies on **idle FLOPs** available during memory-bandwidth-bound decoding so that parallel verification is nearly "free." If the GPU's compute units are already saturated, verifying extra draft tokens competes with real work and can actually increase latency.

### Attention and KV-cache optimization

During autoregressive decoding, generating token `t+1` needs the key (`K`) and value (`V`) vectors for all previous tokens `1..t`. Recomputing them every step would be quadratic, so inference engines cache them in GPU memory as the **KV cache** (used only during inference, never during training).

KV-cache memory scales linearly with batch size and sequence length:

$$\text{KV Cache Bytes} = 2 \times B \times S \times L \times H \times M$$

- $B$: concurrent batch size (number of sequences).
- $S$: sequence length in tokens.
- $L$: number of transformer layers.
- $H$: hidden / model dimension (per KV head after GQA/MQA sharing).
- $M$: bytes per cached value (2 for FP16/BF16); the leading $2$ accounts for both K and V.

For **Llama 2 13B** (`L = 40`, `H = 5,120`, `FP16` so `M = 2`), serving `B = 32` users at `S = 2,048` tokens requires:

`2 × 32 × 2,048 × 40 × 5,120 × 2 ≈ 53.7 GB` — roughly **54 GB** just for the KV cache, before counting model weights.

```mermaid
flowchart TD
    Req["Incoming Requests"] --> Cache["Prompt / Prefix Cache"]
    Cache --> Router["Batch Scheduler (Continuous Batching)"]
    Router --> Pre["Prefill Pool (Compute-Bound GPUs)"]
    Pre -->|"Transfer KV Cache via NVLink"| Dec["Decode Pool (Bandwidth-Bound GPUs)"]
    Dec --> Stream["Stream Tokens to Users"]
```

*Figure 2: Serving pipeline with prefix caching, continuous batching, and disaggregated prefill/decode pools connected by high-bandwidth links [1][8].*

- **Redesigning attention (requires training/finetuning):** **Multi-Query Attention (MQA)** shares one set of KV heads across all query heads. **Grouped-Query Attention (GQA)** groups query heads so each group shares KV heads, balancing quality and memory [7]. **Multi-head Latent Attention (MLA)** compresses KV vectors into a low-rank latent space. **Local windowed attention** (interleaved with global layers) and **cross-layer attention** (sharing KV across layers) shrink cache size further — Character.AI cut KV memory by over 20× combining MQA, local/global interleaving, and cross-layer sharing.
- **KV-cache management:** **PagedAttention** (pioneered by vLLM) splits each request's KV cache into non-contiguous virtual memory blocks, eliminating fragmentation and enabling memory sharing across shared prefixes [5]. **KV-cache quantization** (for example, FP8/INT4 cache) and **selective eviction** shrink footprint without retraining.
- **Fused kernels and long-context attention:** **FlashAttention** fuses attention matmul, softmax, and dropout inside fast on-chip SRAM so large intermediate attention matrices are never written back to slow HBM [3], with FlashAttention-2 improving parallelism and work partitioning [4]. **Ring Attention** distributes long sequence blocks across GPUs in a ring, overlapping KV transfers with attention computation.

**Compilers** such as `torch.compile`, XLA/OpenXLA, TensorRT, Apache TVM, and MLIR **lower** Python model graphs into these hardware-specific kernels automatically. Engine-level comparisons and current serving-stack recommendations are collected in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]].

## 5. Inference service optimization

Service-level optimizations improve how requests are scheduled and placed on hardware. They leave the model untouched and should not degrade output quality.

### Batching strategies

Batching is like putting commuters on a bus instead of everyone driving a separate car — throughput jumps, though naive scheduling adds wait time:

1. **Static batching:** Waits until exactly `N` requests arrive before running. Fast arrivals stall waiting for the last seat to fill.
2. **Dynamic batching:** Runs when either `N` requests arrive *or* a maximum timeout (for example, 100 ms) expires. Caps latency, though partially empty batches waste compute.
3. **Continuous batching (in-flight batching):** Introduced by Orca, operates at the **iteration** (token) level rather than the request level. As soon as one request emits its `<eos>` token, it exits immediately and a new request takes its slot — no short request ever waits behind a 1,000-token response. Modern engines such as DeepSpeed-FastGen [9] and SGLang [8] build on continuous batching and define structured language-model programs with prefix reuse.

### Decoupling prefill and decode (disaggregated serving)

Running compute-bound prefill and bandwidth-bound decode on the same GPU causes **interference**: one new long prompt arriving for prefill drains compute cores and stalls TPOT for every user currently decoding.

**Disaggregated serving** (such as DistServe) places prefill and decode on separate GPU pools connected by high-bandwidth links (like NVLink). You tune the pool ratio to match traffic:

- **Long inputs, tight TTFT SLO:** Assign more prefill capacity (for example, `2:1` to `4:1` prefill-to-decode ratio).
- **Short inputs, tight TPOT SLO:** Assign more decode capacity (for example, `1:2` to `1:1`).

An alternative on unified GPUs is **chunked prefill**, which splits long prompts into smaller chunks and interleaves them with decode steps so a single large prompt never spikes TPOT.

### Prompt caching (prefix caching)

Applications repeatedly send the same **system prompt**, tool schemas, or long reference document on every call. **Prompt caching** stores the computed KV states for those shared prefixes so you process them once and reuse them across requests. Cache-friendly prompt ordering and routing are expanded in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]].

If a 1,000-token system prompt runs across 1 million daily API calls, prompt caching saves **1 billion redundant input tokens per day**. Commercial benchmarks reported by Anthropic show major gains:

*Table 2: Reported prompt-caching latency and cost reductions on representative Anthropic workloads [1].*

| Use case | TTFT without cache | TTFT with cache | Cost reduction |
| :--- | :--- | :--- | :--- |
| **Chat with a book (100K-token prompt)** | 11.5 s | 2.4 s (−79%) | −90% |
| **Many-shot prompting (10K-token prompt)** | 1.6 s | 1.1 s (−31%) | −86% |
| **Multi-turn chat (10 turns, long system prompt)** | ~10 s | ~2.5 s (−75%) | −53% |

**Bad:** Putting a dynamic timestamp or user ID at the very top of your system prompt, which breaks the shared prefix on every request and drops cache hit rate to 0%.

**Good:** Placing static instructions, tool definitions, and reference documents first, and appending volatile user-specific inputs at the end.

### Parallelism strategies

When traffic exceeds one GPU or a model exceeds one GPU's memory, combine four parallelism families:

- **Replica parallelism (data parallelism):** Deploys identical full model copies on separate machines. Simplest to implement and best for lowering latency under high concurrency, though you still face a bin-packing problem when matching multiple model sizes to heterogeneous GPUs.
- **Tensor parallelism (intra-operator):** Splits individual weight matrices (such as matmul columns/rows) across GPUs so they execute layers together. Required when a model cannot fit on one GPU and reduces per-request latency, though it needs very fast interconnects (NVLink) due to heavy all-reduce syncs.
- **Pipeline parallelism:** Splits sequential layers across devices and overlaps micro-batches in stages. Great for training throughput, but usually avoided for strict online latency because inter-stage hops add latency.
- **Context / sequence parallelism:** Targets ultra-long sequences. **Context parallelism** splits the input sequence across devices; **sequence parallelism** splits operators (such as attention vs. feedforward) across devices.

> [!question]- Think first: A multi-turn chatbot appends a fresh `current_timestamp` line to line 1 of its system prompt and sees almost zero prompt-cache hits despite 95% identical instructions. What is the single smallest fix?
> **Solution:** Move `current_timestamp` **after** the static system instructions, tool schemas, and shared documents (into the user turn or trailing block). Prefix caching only reuses tokens up to the first changed token.

## Build and experiment task

Write a small Python script (no GPU required) that models an inference service's **cost, latency, and KV-cache budget** for three configurations of a 13B model (`L = 40`, `H = 5,120`):

1. Compute KV-cache GB for `B ∈ {1, 16, 64}` and `S ∈ {2,048, 8,192}` in `FP16` (`M = 2`) and `INT8` (`M = 1`).
2. Compute total latency `TTFT + TPOT × N_out` for `N_out ∈ {100, 500, 2,000}` assuming `TTFT = 0.25 s` and `TPOT = 0.04 s`.
3. Verify your calculator reproduces the book's **Llama 2 13B** checkpoint (`B = 32`, `S = 2,048`, `M = 2` → **~53.7 GB**).

## Key takeaways

- Transformer **prefill** is compute-bound (high arithmetic intensity); **decode** is memory-bandwidth-bound (low arithmetic intensity because weights reload for every token).
- Optimize with **percentiles** (`p95`/`p99`), **TTFT**, **TPOT**, **goodput** (SLO-compliant RPS), **MFU**, and **MBU** — never raw averages or `nvidia-smi` utilization alone.
- Total latency equals `TTFT + TPOT × output_tokens`; streaming reduces perceived wait time at the cost of not scoring outputs before display.
- **Weight-only quantization** (FP16 → INT8/INT4) is the highest-leverage model optimization because fewer bytes per weight directly relieve the decode bandwidth bottleneck.
- **Speculative decoding**, **inference with reference**, and **Medusa/Lookahead** accelerate autoregressive decoding using idle FLOPs for parallel verification without sacrificing target-model quality.
- **KV-cache memory** grows as `2 × B × S × L × H × M`; tame it with **GQA/MQA/MLA**, **PagedAttention**, KV quantization, and **FlashAttention** kernels.
- At the service layer, **continuous batching**, **prompt/prefix caching**, **disaggregated prefill/decode**, and **replica/tensor parallelism** maximize goodput without altering model weights.

## Chapter exam

Pass bar: answer at least **6 of 8** correctly without peeking, then log your score in [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00_Study_Plan]].

### Question 1

Why is LLM prefill compute-bound while autoregressive decode is memory-bandwidth-bound?

> [!success]- Show solution
> **Answer:** Prefill multiplies the weight matrices against many input tokens in parallel (high arithmetic intensity), saturating compute cores. Decode loads the entire model's weights from HBM just to produce one token per step (low arithmetic intensity), starving compute cores while waiting on memory transfers.
>
> **Why:** Matching your optimization to the active bottleneck prevents wasting money — extra FLOP/s helps prefill, whereas higher HBM bandwidth and weight quantization help decode.

### Question 2

An inference service completes 10 requests per second, with `TTFT ≤ 250 ms` and `TPOT ≤ 80 ms` as its SLO. Four of those requests violate `TTFT`, and all ten meet `TPOT`. What is the service's goodput?

> [!success]- Show solution
> **Answer:** **6 RPS**.
>
> **Why:** Goodput counts only the requests per second that satisfy **every** SLO constraint (`10 − 4 = 6`). Throughput alone hides latency violations caused by aggressive batching.

### Question 3

A 7B-parameter model in FP16 (2 bytes/parameter) decodes at 40 tokens/s on a GPU with 2,000 GB/s peak memory bandwidth. What is its Model Bandwidth Utilization (MBU)?

> [!success]- Show solution
> **Answer:** **28%**.
>
> **Why:** `MBU = (7 × 10^9 × 2 bytes × 40 tokens/s) / 2,000 GB/s = 560 GB/s / 2,000 GB/s = 0.28`. Moving to INT4 (0.5 bytes/parameter) drops bytes moved by 4×, leaving room for much higher token rates.

### Question 4

A service costs $2.00/hour and achieves 100 output tokens/s. Roughly how much does decoding 1 million output tokens cost?

> [!success]- Show solution
> **Answer:** **$5.56** per 1M output tokens.
>
> **Why:** At 100 tokens/s, the server produces `360,000` tokens per hour (`100 × 3,600`). Dividing `$2.00 / 360,000 × 1,000,000` yields `$5.556`.

### Question 5

What is the main advantage of **continuous batching** over static and dynamic batching for LLM serving?

> [!success]- Show solution
> **Answer:** Continuous batching schedules at the token iteration level, returning finished requests immediately and inserting new ones into vacated slots.
>
> **Why:** Output lengths vary wildly in LLMs; static and dynamic batching force a 10-token reply to wait until a 1,000-token reply in the same batch finishes, inflating tail latency.

### Question 6

Why do long-context chatbots benefit heavily from PagedAttention and GQA/MQA?

> [!success]- Show solution
> **Answer:** They both attack KV-cache memory pressure — GQA/MQA shrink the number of KV heads stored per token, while PagedAttention eliminates contiguous memory fragmentation via block paging.
>
> **Why:** Unoptimized KV caches grow linearly with both batch size and sequence length and can exceed model weight memory, capping concurrency. See [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]].

### Question 7

When does **inference with reference** outperform standard autoregressive decoding without needing a separate draft model?

> [!success]- Show solution
> **Answer:** When outputs copy substantial verbatim spans from the input context — such as RAG quoting, code editing, or multi-turn summarization.
>
> **Why:** It proposes candidate token spans directly from the prompt and verifies them in parallel, avoiding the cost of training or hosting a separate draft model.

### Question 8

Your API provider supports prompt caching, and you serve a 50,000-token static handbook alongside a 100-token user query. How should you order the prompt, and why?

> [!success]- Show solution
> **Answer:** Put the 50,000-token static handbook and system instructions **first**, followed by the dynamic 100-token user query at the end.
>
> **Why:** Prompt caching matches strictly from the start of the prompt (prefix caching); putting dynamic text first invalidates the entire cached KV prefix.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Chapter 9: inference bottlenecks, latency/throughput/goodput metrics, accelerators and memory hierarchy, model-level and service-level optimizations.

[2] Samuel Williams, Andrew Waterman, David Patterson (2009). *Roofline: An Insightful Visual Performance Model for Multicore Architectures.* Communications of the ACM, 52(4), 65–76. https://doi.org/10.1145/1498765.1498785 — Introduces the roofline performance model relating arithmetic intensity to compute and memory-bandwidth ceilings.

[3] Tri Dao, Daniel Y. Fu, Stefano Ermon et al. (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — Fuses attention operations in on-chip SRAM to avoid HBM reads/writes of intermediate matrices.

[4] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — Improves FlashAttention parallelism and work partitioning for higher GPU utilization.

[5] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — PagedAttention and vLLM: virtual-memory paging for KV caches to eliminate fragmentation and enable sharing.

[6] Yaniv Leviathan, Matan Kalman, Yossi Matias (2022). *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. https://arxiv.org/abs/2211.17192 — Draft-then-verify speculative decoding that accelerates generation without changing outputs.

[7] Joshua Ainslie, James Lee-Thorp, Michiel de Jong et al. (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — Grouped-Query Attention upcycles multi-head checkpoints into fewer KV-head groups balancing quality and speed.

[8] Lianmin Zheng, Liangsheng Yin, Zhiqiang Xie et al. (2023). *SGLang: Efficient Execution of Structured Language Model Programs.* arXiv:2312.07104. https://arxiv.org/abs/2312.07104 — Structured generation runtime with RadixAttention prefix reuse and fast constrained decoding.

[9] Connor Holmes, Masahiro Tanaka, Michael Wyatt et al. (2024). *DeepSpeed-FastGen: High-throughput Text Generation for LLMs via MII and DeepSpeed-Inference.* arXiv:2401.08671. https://arxiv.org/abs/2401.08671 — Combines dynamic SplitFuse scheduling with continual batching for high-throughput LLM serving.

**Next chapter:** Now that you know how to make models fast and cheap under the hood, move to [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback|02 — AI engineering architecture and user feedback]] to assemble the complete production system and close the improvement loop with user signals.
