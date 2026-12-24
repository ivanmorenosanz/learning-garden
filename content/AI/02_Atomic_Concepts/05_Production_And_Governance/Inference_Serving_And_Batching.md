---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 9"
  - "Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention (arXiv:2309.06180, 2023)"
  - "Zheng et al., SGLang: Efficient Execution of Structured Language Model Programs (arXiv:2312.07104, 2023)"
  - "Leviathan et al., Fast Inference from Transformers via Speculative Decoding (arXiv:2211.17192, 2022)"
  - "DeepSeek-AI, DeepSeek-V2 (arXiv:2405.04434, 2024) and DeepSeek-V3 Technical Report (arXiv:2412.19437, 2024)"
  - "AI Engineering from Scratch, phases/10-llms-from-scratch (quantization, inference optimization, speculative decoding/EAGLE-3, multi-token prediction)"
  - "AI Engineering from Scratch, phases/17-infrastructure-and-production (vLLM/SGLang internals, EAGLE-3, serving economics, autoscaling, disaggregation, observability)"
  - "vLLM 101 and SGLang 101 manuals (request lifecycle, block pool, scheduler loop, RadixCache, disaggregation)"
related:
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]]"
tags:
  - ai
  - ai-engineering
  - inference
  - serving
  - vllm
  - sglang
  - kv-cache
  - quantization
  - batching
created: 2026-12-22
updated: 2026-12-24
---

# Inference Serving and Batching

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#05 — Production infrastructure and governance|Production Infrastructure and Governance]]

> [!abstract] Abstract
> Production inference serving turns a trained model into reliable token streams by exploiting the split between compute-bound **prefill** and memory-bandwidth-bound **decode** through paged KV memory, continuous and chunked batching, prefix caching, speculation, quantization, and cluster-level routing. **PagedAttention** turns the KV cache into non-contiguous virtual-memory blocks, eliminating 60–80% reserved-HBM waste and enabling shared prefixes [1], while **SGLang's RadixAttention** reuses shared prompt trees across requests for up to 6.4x higher throughput [2] and **speculative decoding** uses idle decode FLOPs to verify multiple drafted tokens per target pass [3]. Memory-efficient attention variants such as GQA and MLA shrink the KV cache per token [4][6], and modern engines combine continuous batching with chunked prefill and disaggregated prefill/decode pools. This note maps the roofline physics, derives the KV-cache and MBU equations, and codifies an SLO-based operational model where success is measured by SLO-compliant **goodput** rather than raw throughput.

**In one sentence:** Production inference serving turns a trained model into reliable token streams by exploiting the split between compute-bound **prefill** and memory-bandwidth-bound **decode** through paged KV memory, continuous and chunked batching, prefix caching, speculation, quantization, and cluster-level routing—while measuring success by SLO-compliant **goodput** rather than raw throughput.

**If you remember only one thing:** Optimize for **goodput**, not raw throughput: the fraction of requests that satisfy every latency SLO at once (TTFT, TPOT, E2E), measured at P99 under realistic mixed traffic, on a stack that handles prefill and decode as two different regimes.

> [!info] New to inference serving?
> Think of **arithmetic intensity** like reading a recipe versus cooking a meal. Carrying a massive cookbook from the shelf (memory access) just to chop one carrot (arithmetic) makes you bandwidth-bound: you spend all your time walking. Carrying one recipe and then dicing fifty vegetables makes chopping speed the limit: you are compute-bound. Batching is putting commuters on a bus instead of each driving a separate car: throughput jumps, but naive scheduling adds waiting time.

## 1. Intuition and formal definitions

An **inference server** hosts trained models on hardware accelerators and executes forward passes; a broader **inference service** receives, routes, batches, and preprocesses requests before they reach the server. Every LLM request does two very different jobs on the same GPU. **Prefill** reads the entire prompt in one forward pass and fills keys and values into the KV cache—a large matrix multiplication that saturates compute cores. **Decode** then emits one token per running request per step; each step re-reads all model weights, so decode is limited by memory bandwidth rather than math.

> [!note] Formal definition — arithmetic intensity and roofline
> **Arithmetic intensity** is the ratio of floating-point operations performed to bytes read from memory:
>
> $$\text{Arithmetic Intensity} = \frac{\text{FLOPs}}{\text{Bytes Accessed}}$$
>
> **Symbol legend:** FLOPs = floating-point operations executed by a kernel; Bytes Accessed = bytes moved between HBM/SRAM and compute units; units are FLOPs/byte. A **roofline chart** plots achievable FLOP/s (log scale) against arithmetic intensity (FLOPs/byte, log scale). Under the sloped left side a workload starves for data (memory-bandwidth-bound); under the flat top, math units are saturated (compute-bound). Prefill sits on the flat top (many prompt tokens multiply the same weight matrices at once); decode sits on the low left slope (the entire weight matrix is read from HBM to produce a single token).

Memory hierarchy explains the physical ceiling: weights and KV cache live in HBM, and every decode step streams them to on-chip SRAM. Systems engineers mean **memory-bandwidth-bound** (transfer speed) when they say memory-bound; ML engineers often mean **memory-capacity-bound** (out of VRAM and OOM). Splitting an oversized model across GPU and CPU memory turns a capacity problem into a bandwidth problem. Because inference can be up to **90% of lifetime ML compute costs**, hardware selection and software efficiency dominate total cost [9][10].

```mermaid
flowchart LR
    C["Client request"] --> R["Router / gateway"]
    R --> S["Scheduler (admission, chunking)"]
    S --> P["Prefill batch (compute-bound)"]
    P --> KV["KV cache blocks (paged)"]
    KV --> D["Decode steps (memory-bandwidth-bound)"]
    D --> ST["Streamed token events"]
    KV --> MET["TTFT / TPOT / ITL / goodput"]
    D --> MET
    MET --> OBS["Observability stack"]
```

*Figure 1: Request lifecycle—each request crosses the router, scheduler, prefill, paged KV blocks, and decode steps, with latency metrics emitted at every boundary.*

## 2. Deep-dive mechanics

### 2.1 Request lifecycle, roofline physics, and API tiers

The four reference numbers from the vLLM 101 manual are worth internalizing because every tuning knob moves one of them:

*Table 1: Core serving latency and throughput metrics and who feels them.*

| Number | What it measures | Who feels it |
| --- | --- | --- |
| **TTFT** (time to first token) | Queue time plus request network plus prefill | The user waiting for the answer to start |
| **TPOT** (time per output token) | Mean time between tokens after the first | The user reading a long answer |
| **ITL** (inter-token latency) | Each gap between adjacent tokens; P99 shows stalls | The user whose stream freezes and resumes |
| **Throughput** | Output tokens per second across all users | The person paying for the GPU |

A real measurement on a DGX Spark serving Qwen3-30B-A3B with vLLM 0.31.0 shows the trade-off directly: at one concurrent user, median TTFT is 257 ms, median TPOT 32.3 ms, and output 29.5 tokens/s; at 64 concurrent users the server emits 239.3 tokens/s while each user waits 965 ms to first token and 243.8 ms per token. A busy server is cheaper per token and slower per user at the same time.

**Online APIs versus batch APIs:**

*Table 2: Online interactive APIs versus asynchronous batch APIs.*

| Dimension | Online API | Batch API |
| --- | --- | --- |
| **Primary goal** | Low latency for interactive users | Low cost and high throughput |
| **Typical turnaround** | Seconds (often streamed token by token) | Minutes to hours |
| **Common workloads** | Chatbots, coding assistants, live support | Synthetic data generation, periodic summaries, document onboarding, model migration, reindexing |
| **Typical pricing** | Standard per-token rate | Often ~50% cheaper than online APIs |

Streaming lowers perceived wait time by emitting each token as soon as it is decoded, but you cannot inspect or score the full response before the user starts reading it. Unlike traditional ML batch inference (which **precomputes** predictions before requests arrive, such as nightly recommendations), a foundation model batch API still computes responses **after** requests arrive; it simply relaxes the deadline so the server can maximize batching and use cheaper capacity. Batch APIs add a flat 50% discount with a 24-hour turnaround (typically 2–6 hours in practice), and stacking batch with cached input brings an overnight workload to roughly 10% of synchronous-uncached cost.

> [!question]- Think first: Profiling shows your real-time chat service's decode steps are memory-bandwidth-bound. Should you buy a GPU with 2x more FLOP/s or 2x more HBM bandwidth?
> **Solution:** Choose 2x more **HBM bandwidth**. Decode spends its time moving model weights (and KV blocks) from HBM to compute units for each single token, so extra FLOP/s mostly sits idle while throughput and TPOT stay flat.

### 2.2 Core serving metrics: latency, throughput, goodput, MFU, and MBU

Total end-to-end latency splits into the initial wait plus streaming every generated token:

$$\text{Total Latency} = \text{TTFT} + \text{TPOT} \times N_{\text{output tokens}}$$

**Symbol legend:** TTFT = time to first token (seconds); TPOT = time per output token (seconds/token); $N_{\text{output tokens}}$ = number of generated tokens; result is end-to-end seconds for the response.

For example, with TTFT 0.4 s and TPOT 0.05 s, a 200-token response takes `0.4 + 0.05 × 200 = 10.4 s`. A TPOT of ~120 ms (6–8 tokens/s) matches fast human reading speed. TPOT is also reported as **TBT** (time between tokens) or **ITL** (inter-token latency). For agentic or chain-of-thought workflows that hide intermediate reasoning tokens, teams track **time to publish**, when the first user-visible token appears.

Latency is right-skewed, so means lie. With 10 TTFTs of 100, 102, 100, 100, 99, 104, 110, 90, 3,000, and 95 ms, the median (`p50`) is 100 ms while the mean is **390 ms**—one outlier makes the service look nearly 4x slower than typical. Always report `p50`, `p90`, `p95`, and `p99`.

**Throughput** measures completed work per unit time (output tokens per second or requests per minute); track input and output throughput separately because prefill and decode have different bottlenecks. Throughput converts to compute cost. A server costing **$2.00/hour** generating **100 output tokens/s** produces `360,000` tokens/hour:

- Cost per 1M output tokens = `($2.00 / 360,000) × 1,000,000 = $5.56`.
- For 1,000 requests averaging 200 output tokens (200,000 tokens), decode cost = **$1.11**.
- If prefill runs at 100 requests/minute (6,000 requests/hour) on $2.00/hour hardware, prefill cost for 1,000 requests = `($2.00 / 6,000) × 1,000 = $0.33`.
- Total compute cost per 1,000 requests = `$1.11 + $0.33 = $1.44`.

Batching can double or triple throughput but increases latency, so teams track **goodput**: requests per second that meet your latency SLO. A service completing 10 requests/s where only 3 satisfy `TTFT ≤ 200 ms` and `TPOT ≤ 100 ms` has goodput **3 RPS**. If 4 of 10 requests violate TTFT while all meet TPOT, goodput is **6 RPS** out of 10. Goodput counts only requests satisfying **every** SLO constraint simultaneously (TTFT, TPOT, E2E).

**GPU utilization, MFU, and MBU:** `nvidia-smi` reports **GPU utilization** as the percentage of time a GPU does *any* work—executing 1 operation per second out of a 100-operation capacity can still show 100%. Use sharper metrics:

- **MFU (Model FLOP/s Utilization):** observed throughput divided by theoretical peak throughput at advertised FLOP/s. Producing 20 tokens/s on a chip theoretically capable of 100 tokens/s is 20% MFU.
- **MBU (Model Bandwidth Utilization):** fraction of peak memory bandwidth consumed during decoding:

$$\text{MBU} = \frac{\text{Parameter Count} \times \text{Bytes per Parameter} \times \text{Tokens/s}}{\text{Theoretical Peak Bandwidth}}$$

**Symbol legend:** Parameter Count = model parameter count $N$; Bytes per Parameter = storage bytes per weight (2 for FP16/BF16); Tokens/s = decode token rate; Theoretical Peak Bandwidth = HBM peak bytes/s; ratio is dimensionless (reported as a percentage).

Worked example for a **7B-parameter model in FP16** (2 bytes/parameter) at **50 tokens/s** on an A100-80GB with **2 TB/s** (`2,000 GB/s`) peak bandwidth:

- Bandwidth used = `7 × 10^9 × 2 bytes × 50 tokens/s = 700 GB/s`.
- MBU = `700 GB/s / 2,000 GB/s = 35%`.
- At **100 tokens/s**, bandwidth would be `1,400 GB/s`, or **70% MBU**.

Compute-bound workloads (prefill, training) typically show higher MFU and lower MBU; bandwidth-bound decode shows lower MFU and higher MBU. Measure and publish with percentiles, SLO goodput, and cost per request—not 95% `nvidia-smi` utilization and average latency.

> [!warning] Technical rigor note: MBU arithmetic, TGI status, and fast-moving engine releases
> 1. Chip Huyen's Chapter 9 printed example contains an arithmetic typo (`7B × 2 × 100 = 700 GB/s` alongside a 50 tokens/s setup) [9]. The verified math is **7B × 2 bytes × 50 tokens/s = 700 GB/s = 35% MBU** and **7B × 2 bytes × 100 tokens/s = 1,400 GB/s = 70% MBU** on a 2,000 GB/s A100. Always recompute rather than copying the printed screen.
> 2. Hugging Face **Text Generation Inference (TGI)** entered maintenance mode on **December 11, 2025**. Older comparison tables still list TGI under GPTQ/AWQ engines; treat it as legacy and prefer **vLLM**, **SGLang**, or **TensorRT-LLM** for new production deployments.
> 3. Engine release facts move rapidly: vLLM block size is 16 tokens in v0.31.0 and 64 tokens in v0.34.0; pinned versions in these sources include vLLM v0.15.1 (February 2026), v0.31.0, and v0.34.0 (November 2026); SGLang 1.0.0 defaults to `UnifiedRadixCache` instead of the historical `RadixCache`; TGI's maintenance-mode status is date-stamped to December 2025. Verify current release benchmarks and constants before locking a serving architecture.
>
> Measurement-tool caveat: NVIDIA GenAI-Perf starts ITL at token 2 (excluding TTFT) while LLMPerf includes TTFT. On a 100-token answer with 500 ms TTFT and 700 ms decode, the same trace reads **7.07 ms** versus **12.00 ms**. Always publish the tool name, version, and metric definition alongside the number.

### 2.3 AI accelerators and the memory hierarchy

CPUs use a few dozen powerful cores tuned for sequential tasks and OS work; GPUs use thousands of smaller cores tuned for parallel matrix multiplication, which accounts for over 90% of floating-point operations in neural networks. Specialized accelerators include Google **TPUs**, Groq **LPUs**, AMD GPUs, Intel Gaudi, AWS Inferentia, and edge chips. Because inference can be up to **90% of lifetime ML compute costs**, many chips optimize for lower precision and fast memory access rather than maximum training capacity [10].

Three hardware specs govern selection:

1. **Compute (FLOP/s):** peaks roughly double each time precision is halved. On an NVIDIA H100 SXM (with sparsity), peak Tensor Core throughput is `989 TFLOP/s` in TF32, `1,979 TFLOP/s` in FP16/BF16, and `3,958 TFLOP/s` in FP8.
2. **Memory size and bandwidth:** the three-tier hierarchy is **CPU DRAM** (tens of GB to 1+ TB, ~25–50 GB/s), **GPU HBM** (typically 24–80+ GB, 256 GB/s to 1.5–3+ TB/s), and **GPU on-chip SRAM** (L1/L2 cache, ≤ 40 MB, > 10 TB/s).
3. **Power consumption (TDP):** an H100 running flat-out for a year draws roughly **7,000 kWh**, about 70% of an average U.S. household's annual electricity usage.

Standard Python and PyTorch cannot explicitly orchestrate HBM-to-SRAM tensor movement, which is why inference engineers write custom **kernels** in **CUDA**, **ROCm**, or **Triton** using **vectorization**, **parallelization**, **loop tiling**, and **operator fusion**. Compilers such as `torch.compile`, XLA/OpenXLA, TensorRT, Apache TVM, and MLIR lower Python model graphs into hardware-specific kernels automatically.

### 2.4 KV-cache math and attention/memory optimizations

During autoregressive decoding, generating token `t+1` needs key (`K`) and value (`V`) vectors for all previous tokens `1..t`. Recomputing them every step would be quadratic, so engines cache them in GPU memory as the **KV cache** (used only during inference, never during training). Cache memory scales linearly with batch size and sequence length:

$$\text{KV Cache Bytes} = 2 \times B \times S \times L \times (\text{kv\_heads} \times \text{head\_dim}) \times M$$

**Symbol legend:** $B$ = concurrent batch size (sequences); $S$ = sequence length in tokens; $L$ = number of transformer layers; $\text{kv\_heads} \times \text{head\_dim}$ = per-token KV width per layer (equals hidden dimension $H$ for full multi-head attention); $M$ = bytes per value (2 for FP16/BF16); the leading `2` accounts for both K and V.

For **Llama 2 13B** (`L = 40`, `H = 5,120`, FP16 so `M = 2`), serving `B = 32` users at `S = 2,048` tokens requires:

`2 × 32 × 2,048 × 40 × 5,120 × 2 ≈ 53.7 GB`

That is roughly **54 GB** just for the KV cache, before counting model weights; a single sequence is about 1.68 GB. Other reference sizes: GPT-2 Small stores `2 × 12 layers × 12 heads × 64 dims = 18,432` values per token, about **75 MB** for a 1,024-token sequence in FP32; Llama 3.3 70B at 8,192 tokens is roughly **1.25 GB per sequence** in BF16; and Llama 3 405B exceeds **10 GB per sequence**. Llama 3 8B's 32 query heads with 8 KV heads (GQA) cuts its KV cache by 4x [6].

KV-cache pressure is attacked along three axes: **redesigning attention** (MQA/GQA/MLA, local windowed and cross-layer sharing), **managing KV memory** (PagedAttention, KV quantization and eviction), and **optimizing kernels** (FlashAttention SRAM fusion, Ring Attention for long context).

- **Redesigning attention (requires training/finetuning):** **Multi-Query Attention (MQA)** shares one KV head set across all query heads; **Grouped-Query Attention (GQA)** groups query heads so each group shares KV heads [6]; **Multi-head Latent Attention (MLA)** compresses KV vectors into a low-rank latent space [4]. **Local windowed attention** interleaved with global layers and **cross-layer attention** sharing KV across layers shrink cache further—Character.AI cut KV memory by over 20x combining MQA, local/global interleaving, and cross-layer sharing. Modern open models add six knobs over GPT-2: RMSNorm, RoPE, SwiGLU, GQA/MLA, MoE, and pre-norm. Variants include differential attention V2 (subtracting two softmax maps to cancel noise floor), native sparse attention (NSA: compress, top-k blocks, sliding window with a learned gate, differentiable end to end), multi-token prediction (MTP: predicting `t+2...` through depth modules sharing embeddings/head) [5], hybrid SSM-transformer stacks such as Jamba (1 attention layer per 7 Mamba layers; attention KV at 256k context about 4 GB on GQA), DeepSeek-V3's MLA/MoE config (671B total, 37B active, 18x sparsity, 128 attention heads, KV LoRA rank 512, 256 experts top-8) [5], and DualPipe/Hogwild experimental schedules.
- **KV-cache management:** **PagedAttention** (pioneered by vLLM) splits each request's KV cache into non-contiguous virtual memory blocks, eliminating fragmentation and enabling sharing across shared prefixes [1]. **KV-cache quantization** (FP8/INT4 cache) and **selective eviction** shrink footprint without retraining.
- **Fused kernels and long-context attention:** **FlashAttention** fuses attention matmul, softmax, and dropout inside fast on-chip SRAM so large intermediate attention matrices never write back to slow HBM [7]. **Ring Attention** distributes long-sequence blocks across GPUs in a ring, overlapping KV transfers with attention computation.

Long-context chatbots with high concurrency benefit from both GQA/MQA (fewer KV heads stored per token) and PagedAttention (no contiguous-allocation fragmentation plus shared prefix blocks); together they raise the concurrency that fits in HBM before the KV cache exceeds model weight memory.

### 2.5 Model-level optimizations: quantization, pruning, distillation, and speculative decoding

Model-level optimizations change the model, its weights, or its decoding algorithm and can slightly alter output quality, so re-run the evaluation suite after applying them.

- **Quantization:** lowers numerical precision (FP16 → INT8/INT4/FP8) to shrink memory footprint and reduce bytes moved per token. **Weight-only quantization** is the most popular serving technique because it directly relieves decode bandwidth; **post-training quantization (PTQ)** calibrates a trained model quickly without retraining; **quantization-aware training (QAT)** simulates quantization during training to preserve more accuracy; **weight+activation quantization** (FP8/INT8) also accelerates compute-bound matrix multiplications [5][10].
- **Pruning:** removes entire neurons/layers (changing architecture) or zeroes least-useful weights (creating sparsity). Despite academic results, pruning is less common in production because sparse matrices rarely accelerate well on standard GPU hardware without specialized support.
- **Distillation:** trains a smaller student to imitate a larger teacher's outputs or logits, shrinking serving cost while preserving task-specific quality.

Decode on a small batch leaves Tensor Cores idle while waiting on memory, so a cheap proposer guesses `K` tokens and the target model verifies them in one parallel forward pass—turning sequential decode into prefill-like work using idle FLOPs. Because one output token requires loading the entire model from HBM, a token costs 2–4x more than an input token on commercial APIs and takes roughly as long as processing ~100 input tokens. Techniques:

1. **Speculative decoding (draft + verify)** [3]: a small fast **draft model** generates `K` candidate tokens sequentially; the large **target model** verifies all `K` tokens in parallel in one forward pass and accepts the longest matching prefix of `j` tokens plus one correction token (`j + 1` tokens in one step). In DeepMind's Chinchilla-70B test, a 4B draft model ran 8x faster per token (1.8 ms vs. 14.1 ms) and cut overall latency by more than half with zero quality change. The rejection-sampling rule preserves the target distribution exactly: accept a proposed token with probability `min(1, q(x)/p(x))`; on rejection sample the replacement from the residual distribution `normalize(max(0, q - p))`; on full acceptance sample a bonus token from the target. Losslessness holds even with a bad draft—a bad draft lowers acceptance `alpha` and speedup, not correctness. Expected tokens per verification with acceptance rate `alpha` and `N` drafts is `(1 - alpha^(N+1)) / (1 - alpha)`—at `alpha = 0.8`, `N = 4`, about **3.36 tokens** per target forward pass; a simpler planning approximation is `1 + K*alpha`, with speedup `(1 + K*alpha) / (1 + epsilon)` where verify overhead `epsilon` grows with concurrency (the production model scales overhead as `verify_overhead * (1 + concurrency / 256)`). Expected wall time per accepted token is `(N * c + 1) / E[accepted]`, where `c` is the draft-to-verifier cost ratio, so optimal `N` depends on both `alpha` and `c`. In production, measure `alpha` on your own traffic and gate on it: below roughly **0.55 acceptance at high concurrency**, speculation becomes net negative because rejected drafts pay a second target pass and worsen P99 ITL even when mean ITL improves.
2. **Inference with reference:** works like speculative decoding without a separate draft model. Whenever output copies verbatim spans from the input (RAG quotes, code edits, multi-turn chats), it proposes matching spans directly from the prompt for parallel verification—up to ~2x speedup on overlap-heavy workloads.
3. **Parallel decoding (Medusa and Lookahead):** breaks strict left-to-right dependence by predicting multiple future tokens at once. **Lookahead decoding** uses iterative Jacobi verification from the same model; **Medusa** attaches lightweight extra decoding heads to a frozen backbone to predict `t+2`, `t+3`, etc., then verifies candidates with tree-based attention.
4. **EAGLE and EAGLE-3 draft heads:** EAGLE-1 and EAGLE-2 trained drafts to predict the verifier's hidden states; EAGLE-3 turns the draft into a tiny purpose-built network trained directly on token prediction with a training-time test loop aligning training and inference. Tree drafting builds a tree of candidate continuations verified with a tree attention mask. vLLM exposes proposer families through `--speculative-config` with `ngram`, `suffix`, `eagle`, `eagle3`, `*_mtp`, and `draft_model` (vLLM 0.31.0); N-gram/suffix lookup proposers are cheap and strong on copy-heavy work such as code edits.
5. **Multi-token prediction (MTP):** DeepSeek-V3 adds roughly 14B extra MTP parameters on top of a 671B model; the denser training signal improves the backbone, and trained MTP heads can serve at inference as speculative drafters with reported **80%+ acceptance** [5].

> [!question]- Think first: Why does speculative decoding give little or no speedup when the server's MFU is already near maximum?
> **Solution:** Speculation depends on **idle FLOPs** during memory-bandwidth-bound decode so parallel verification is nearly free. If compute units are already saturated, verifying extra draft tokens competes with real work and can increase latency; at high concurrency the verify overhead grows while the idle gap shrinks.

### 2.6 Production quantization formats, hardware, and engine selection

Quantization and engine choice are functions of hardware first, scale second, workload third—not a leaderboard read.

*Table 3: Production quantization formats by bit width, sweet spot, and serving engines.*

| Format | Bits | Sweet spot | Engines |
| --- | --- | --- | --- |
| GGUF Q4_K_M / Q5_K_M | 4–5 | CPU, edge, laptops | llama.cpp, Ollama |
| GPTQ | 4–8 | Multi-LoRA on vLLM | vLLM (legacy TGI) |
| AWQ | 4 | Datacenter GPU production | vLLM (Marlin-AWQ), SGLang (legacy TGI) |
| FP8 | 8 | Hopper/Ada/Blackwell datacenter | vLLM, TensorRT-LLM, SGLang |
| MXFP4 / NVFP4 | 4 | Blackwell multi-user | TensorRT-LLM |

Two traps dominate. First, **the calibration dataset must match the deployment domain**: calibrating AWQ/GPTQ on generic web text protects the wrong weights for code or medical traffic and loses several points on held-out eval. Second, **quantization applies to weights, not the KV cache**: a 70B model at INT4 is about **35 GB** of weights, but at 128 concurrent sequences with 2k context the KV cache adds roughly **20 GB** and activations a few more, so budget total HBM holistically. Aggressive INT4 also degrades reasoning—AWQ INT4 loses roughly **3–5 points on MATH**, which is why reasoning-heavy products often ship FP8. In production accounting code, `memory_breakdown(params_b, fmt, ...)` separates weights from KV/activation budgets; a "70B model is 4 GB" statement is wrong on both counts (that is a 7B-class size, and KV/activations are unquantized).

On NVIDIA Blackwell, TensorRT-LLM compounds NVFP4 weights/activations with FP8 KV cache, FP32 attention accumulation, day-0 FP4 weights, integrated multi-token prediction, disaggregated serving, and NVLink 5 all-to-all for MoE experts. SemiAnalysis InferenceX quoted roughly **$0.012/M tokens** on GB200 NVL72 with Dynamo against ~**$0.09/M** on H100 with vLLM (a 7x economic gap), but TRT-LLM is NVIDIA-locked, so multi-vendor fleets serve non-NVIDIA portions on vLLM/SGLang.

**Engine selection for self-hosted defaults:**

- **llama.cpp:** CPU/edge and Apple Silicon choice, widest model support, fastest CPU inference.
- **Ollama:** dev-laptop one-command install; not built for shared production concurrency.
- **TGI:** maintenance mode since December 11, 2025; prefer vLLM/SGLang for new projects.
- **vLLM:** general-purpose production default with PagedAttention [1] (version notes in the rigor callout).
- **SGLang:** prefix-heavy/agentic specialist with RadixAttention and disaggregation support [2] (documentation claims 400,000+ GPUs in production).
- **TensorRT-LLM:** NVIDIA-locked throughput leader on Blackwell.

Hardware constraints prune first: CPU/Apple Silicon → llama.cpp; AMD/ROCm → vLLM or SGLang (rules out TRT-LLM); single user → Ollama; 10–100 users → single-GPU vLLM; 100–10k+ → vLLM production stack or SGLang; prefix-heavy multi-turn/agent traffic → SGLang. Weight formats differ across the pipeline (GGUF for llama.cpp, HF safetensors for GPU engines), so conversion sits between laptop and production.

**Managed platforms and inference economics:** AWS Bedrock is a model marketplace with Application Inference Profiles for per-product FinOps attribution; Azure OpenAI is the exclusive OpenAI partnership with Provisioned Throughput Units (PTUs) buying dedicated capacity; Vertex AI is Gemini-first with Model Garden for third-party models. A latency comparison notes roughly 50 ms median TTFT with Azure PTUs versus ~75 ms on Bedrock on-demand at the 405B class; planning rule: keep a **two-provider minimum** for product-critical calls. Per-minute dedicated capacity starts to beat per-token billing above roughly **30% sustained utilization**; below that, per-token avoids paying for idle.

**Edge inference is a bandwidth story:** mobile DRAM at 50–90 GB/s versus datacenter HBM3 at 2–3 TB/s (a 30–50x gap), so a 7B Q4 model (~3.5 GB) has a theoretical decode ceiling near **14–25 tokens/s** on mobile DRAM before runtime inefficiency. Targets and formats split four ways: Apple ANE (Core ML INT4 weights + FP16 activations), Qualcomm Hexagon (QNN INT8/INT4), WebGPU/WebLLM (Q4 MLC), and NVIDIA Jetson (Q4 GGUF or TRT-LLM INT4, NVFP4/FP8 KV on AGX/Thor).

### 2.7 Serving engine internals: PagedAttention, continuous batching, prefix reuse, and disaggregation

A naive serving loop runs one request at a time, and static batching pads every request to the longest prompt and waits for the slowest sequence. Modern engines fix three problems at once: paged KV allocation, iteration-level admission/retirement, and prompt chunking.

**PagedAttention turns the KV cache into virtual memory** [1]. Instead of reserving one contiguous `max_len` buffer per request, the engine splits KV cache into fixed-size blocks with a per-sequence block table mapping logical token positions to physical block IDs. Completed sequences return blocks to a free list, and eviction picks the least-recently-used block. Classic contiguous allocation wastes roughly **60–80%** of reserved HBM at production request mixes, while PagedAttention keeps fragmentation under **4%**. This is not a flag in vLLM—it is the only allocator the engine ships; the knob that matters is `--gpu-memory-utilization` (fraction of HBM one instance may use), ignored when `--kv-cache-memory-bytes` is set explicitly. Block size is version-dependent (16 tokens in vLLM 0.31.0; 64 tokens in v0.34.0): read your version's constant.

**Batching strategies:**

1. **Static batching:** waits until exactly `N` requests arrive; fast arrivals stall waiting for the last seat.
2. **Dynamic batching:** runs when `N` requests arrive *or* a maximum timeout (for example, 100 ms) expires; caps latency but partially empty batches waste compute.
3. **Continuous batching (in-flight batching):** introduced by Orca, operates at the **iteration (token) level**. At each decode iteration the scheduler removes finished sequences from the `RUNNING` list, admits waiting sequences if free KV blocks exist, and runs one fused forward over what remains—the batch is never padded to a fixed size. A short request exits on `<eos>` immediately, so it never waits behind a 1,000-token response.

```mermaid
flowchart TD
    TURN["Scheduler turn (once per decode iteration)"] --> FIN["Remove finished sequences and release their KV blocks"]
    FIN --> ADMIT["Admit waiting sequences while free KV blocks exist"]
    ADMIT --> PICK{"Any request in prefill?"}
    PICK -->|"yes"| CHUNK["Schedule next prefill chunk (e.g., 512 tokens)"]
    PICK -->|"no"| DEC["Schedule one decode token per running sequence"]
    CHUNK --> FWD["Run one fused forward pass"]
    DEC --> FWD
    FWD --> TURN
```

*Figure 2: Continuous-batching scheduler loop—finished sequences retire and waiting sequences admit at every decode iteration while prefill chunks interleave with decode tokens.*

**Chunked prefill** breaks long prompts into slices (a 512-token default in the toy scheduler) so the scheduler can interleave decode steps between prefill pieces, trading a few milliseconds of prefill latency for a much lower P99 ITL tail. Simulators compare `simulate_naive`, `simulate_static(batch=16)`, and `simulate_continuous(chunked=False|True)` with `CHUNK_SIZE = 512`, `KV_BLOCK_SIZE = 16`, and `KV_BLOCKS_AVAILABLE = 1800`; `CONTINUOUS + CHUNKED` dominates on mixed traffic. The scratch-course numbers: continuous batching plus PagedAttention sustain roughly **15–25 tokens/s per user at 100 concurrent requests on 4xA100-80GB for Llama 3 70B**, compared with roughly **5 TPS/user** without those optimizations. Mixed-chunk scheduling measured in the SGLang manual (`--enable-mixed-chunk`, DGX Spark GB10, Qwen3-30B-A3B) lowered P99 ITL by **15–19%** at 0.5 and 2 requests/s while raising median TTFT by **49–74%** at 1–2 requests/s; on an L4 that could not keep up with prompt load, neither a smaller chunk nor mixed-chunk reliably smoothed the stream. Scheduling defaults are trade-offs conditioned on whether prefill keeps up, not free wins.

**Prefix reuse (RadixAttention and Automatic Prefix Caching).** Nearly all RAG and agent traffic shares a long prefix: system prompt, tool schemas, retrieval preamble, conversation history. A prefix cache stores the KV for that shared prefix once and reuses it so new requests prefill only the novel suffix, as formalized by SGLang's RadixAttention [2]. vLLM hashes each full KV block chained to its predecessor, so one hash names a whole prefix (SHA-256 default since vLLM 0.11 per the manual); only full blocks are cached, so the final partial block is always recomputed. SGLang indexes cached token runs in a radix tree (**RadixAttention**); at SGLang 1.0.0 the default is `UnifiedRadixCache` with historical class name `RadixCache`.

The radix-cache simulator implements `walk(segments)`, `insert(segments)`, and leaf-first LRU `_evict_one()`; `simulate(requests, scheduler)` compares FCFS ordering against `CACHE_AWARE` ordering scored by shared branch length times prefix tokens; `workload_rag` and `workload_scrambled` show gain collapsing when prompt component order is inconsistent.

SGLang paper headline figures: up to **6.4x higher throughput** across benchmark tasks and **50–99% prefix-cache hit rates**; the manual's L4 measurement with a 4,096-token shared prompt cut median TTFT from **14,537 ms to 486 ms** (about 30x) and raised output from **23.59 to 88.13 tokens/s**, and a Mac shared-prefix benchmark ran **48.81 s** with the cache on versus **129.68 s** with `--disable-radix-cache`. SGLang's default `--schedule-policy` is `fcfs`; `lpm` orders by longest prefix match but switches back to FCFS when more than 128 requests wait and is disabled when the radix cache is off—keep `fcfs` unless you measured a cache hit-rate gain from `lpm` via `/metrics`. The workload-side lever is prompt ordering: immutable content first (`system`, `tools`, `schemas`), retrieval context next, user question last.

If a 1,000-token system prompt runs across 1 million daily API calls, prompt caching saves **1 billion redundant input tokens per day**. Anthropic-reported benchmarks: chat with a book (100K-token prompt) TTFT 11.5 s → 2.4 s (−79%) with −90% cost; many-shot prompting (10K-token prompt) 1.6 s → 1.1 s (−31%) with −86% cost; multi-turn chat (10 turns, long system prompt) ~10 s → ~2.5 s (−75%) with −53% cost. Never put a dynamic timestamp or user ID at the top of the system prompt—it breaks the shared prefix on every request.

Application-level exact/semantic caching and provider prompt caching stack multiplicatively; watch the parallelization failure mode (N parallel calls all miss the first cache write and pay N write premiums) and dynamic content in prefixes (a real 7% → 74% hit-rate jump came from moving dynamic text out of the prefix). Prompt caching details live in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].

**KV offloading beyond HBM.** The vLLM production stack (router, engines, KV offload, observability, Helm/operator) shipped a Connector API in vLLM 0.9.0 with an asynchronous offload path in v0.11.0 (January 2026). Native CPU offload is engine-local; **LMCache** is a cluster-scale KV server on CPU DRAM plus disk (Ceph/S3) shared across engines. It pays when KV exceeds HBM or when many engines share prefixes, and adds roughly **3–5% overhead** when KV fits comfortably. Simulators compare preemption/re-prefill cost with `CPU_OFFLOAD_TIME_MS_PER_BLOCK` and `LMCACHE_TIME_MS_PER_BLOCK`.

**Disaggregated prefill and decode.** Running compute-bound prefill and bandwidth-bound decode on the same GPU causes **interference**: one new long prompt arriving for prefill drains compute cores and stalls TPOT for every decoding user. **Disaggregated serving** places prefill and decode on separate GPU pools connected by high-bandwidth links (NVLink/RDMA). Tune the pool ratio to traffic: long inputs with tight TTFT SLO → more prefill capacity (for example, `2:1` to `4:1` prefill-to-decode); short inputs with tight TPOT SLO → more decode capacity (`1:2` to `1:1`).

NVIDIA Dynamo orchestrates vLLM/SGLang/TRT-LLM and transfers KV over **NIXL** (RDMA/InfiniBand with TCP fallback); **llm-d** implements prefill/decode/router as Kubernetes Services with per-role HPA; **Mooncake** is a transfer backend (`--disaggregation-transfer-backend mooncake`, or `mooncake_tcp` without RDMA). The caveat is transfer tax: short prompts and short outputs do not justify typically **20–80 ms** for a 4K-prompt KV on 70B FP8.

SGLang 1.0.0 with `sgl-router`, `--disaggregation-mode prefill`/`decode`, and Mooncake on a two-L4 split of Qwen3-8B got a steadier stream (P99 ITL **80 vs 114 ms** at 64 users) but slower first token (**835 vs 167 ms** at 8 users) and less output than one card at high load. Start with one server and data-parallel copies; split only after measuring that prefill interference hurts inter-token latency. On unified GPUs, **chunked prefill** is the alternative that interleaves long prefill chunks with decode steps so one large prompt never spikes TPOT.

> [!question]- Think first: A multi-turn chatbot prepends a fresh `current_timestamp` to line 1 of its system prompt and sees almost zero prompt-cache hits despite 95% identical instructions. What is the smallest fix, and which other engine mechanism could be evicting the cached prefix?
> **Solution:** Move `current_timestamp` **after** the static instructions, tool schemas, and shared documents (into the user turn or trailing block), because prefix caching only matches from the start up to the first changed token. Also check speculative decoding and KV-budget admission: speculation reserves extra KV so the radix cache can evict cached prompts (a cited case saw hit rate fall from 97% to 40–53% after enabling EAGLE), and preemption over a full KV budget forces re-prefill—inspect `/metrics` cache hit rate, queue depth, KV pool usage, and acceptance rate together.

### 2.8 Parallelism, autoscaling, cold start, routing, and operations

**Parallelism strategies** (combine when traffic exceeds one GPU or a model exceeds one GPU's memory):

- **Replica parallelism (data parallelism):** identical full model copies on separate machines. Simplest, best for lowering latency under high concurrency, but faces bin-packing when matching model sizes to heterogeneous GPUs.
- **Tensor parallelism (intra-operator):** splits weight matrices (matmul columns/rows) across GPUs so layers execute together. Required when a model cannot fit on one GPU and reduces per-request latency, but needs very fast interconnects (NVLink) due to heavy all-reduce syncs.
- **Pipeline parallelism:** splits sequential layers across devices and overlaps micro-batches in stages. Great for training throughput, usually avoided for strict online latency because inter-stage hops add latency.
- **Context / sequence parallelism:** targets ultra-long sequences. Context parallelism splits the input sequence across devices; sequence parallelism splits operators (such as attention versus feedforward) across devices.

**GPU autoscaling is three layers, not one.** Node provisioning: **Karpenter** provisions GPU nodes in roughly **45–60 s** versus **90–120 s** for Cluster Autoscaler. Gang scheduling and topology: **KAI Scheduler** schedules multi-GPU jobs all-or-nothing, avoiding the 7-of-8 partial-allocation trap, with rack/NVLink awareness and hierarchical queues. Application replicas: **`DCGM_FI_DEV_GPU_UTIL` is a duty-cycle metric**—100% utilization can mean 10 or 100 requests, and vLLM pre-allocates KV so memory never triggers scale-down. Scale replicas on queue depth, KV-cache utilization, P99 TTFT, or goodput using NVIDIA Dynamo Planner, llm-d Workload Variant Autoscaler, or custom HPA on those signals. For GPU NodePools, Karpenter's default `WhenEmptyOrUnderutilized` consolidation can evict running GPU jobs; the safe inference setting is `consolidationPolicy: WhenEmpty` with `consolidateAfter: 1h`.

**Cold start is a layered budget.** A fresh 70B replica can take **3–8 minutes** before the first token: node provisioning, image pull, weight load into HBM, and engine init. Five mitigations stack:

1. **Pre-seeded node images/snapshots** (Bottlerocket dual-volume on AWS, custom images elsewhere).
2. **Model streaming** (NVIDIA Run:ai Model Streamer, exposed in vLLM), overlapping I/O with setup.
3. **GPU memory snapshots** (Modal checkpoints, restarting from HBM state).
4. **Warm pools** (`min_workers >= 1`, paying for one idle GPU to avoid the tail), justified by `warm_pool_break_even(gpu_hourly, cold_seconds, sla_tolerated_drops_per_day)`.
5. **Tiered loading** (ServerlessLLM NVMe → DRAM → HBM).

A sixth pattern, **live migration**, moves input tokens (KB) to a warm replica and recomputes KV rather than shipping GB of KV cache. Interactive paths get warm replicas; background batch paths can scale to zero.

**Multi-region routing is a cache-locality problem.** Round-robin load balancing destroys cached inference: a prefix miss pays full prefill roughly 10x more TTFT (about **800 ms vs 80 ms** on a 2K prompt). Use a cache-aware router (vLLM Router, llm-d router) that consumes KV-cache allocation/eviction events and routes on prefix-hash match, falling back to least-queue-depth. Cross-region adds network RTT: roughly **65 ms US-East↔US-West**, **75 ms US↔EU**, and **220 ms US↔APAC**, so routing minimizes prefill time plus network latency jointly, while data-residency partitions are enforced before optimizing cache hits. Disaster-recovery warning: **32% of LLM DR failures** happen because teams backed up weights but forgot tokenizer files, quantization configs, or engine serving configs.

**AI gateways and model routing.** A gateway sits between apps and providers and centralizes provider routing, fallback, retries, rate limits, secret references, observability, and guardrails. 2026 tool map: **LiteLLM** (MIT, 100+ providers, breaks around ~2,000 RPS in Kong's benchmark), **Portkey** (control-plane/guardrails, 20–40 ms overhead, Apache 2.0 since March 2026), **Kong AI Gateway** (scale benchmark leader, ~5 ms overhead class), plus Bifrost/Cloudflare/Vercel for narrower cases. A 3% primary error rate becomes ~99.94% with two-provider fallback and ~99.997% with three, at the cost of fallback latency. Model routing (classify, embed, length-check, or cheap-first cascade) reports **20–60% cost reduction** at iso-quality; the real risk is silent cheap-model drift, so gate routes with online quality metrics (feedback, sampled LLM judge, escalation rate, refusals).

**Observability, rollout, and load testing.** The observability stack splits into development platforms bundling evals, prompt management, and session replays (LangSmith, Langfuse, Comet Opik) and gateway/telemetry tools (Helicone, SigNoz, OpenLLMetry, Phoenix). The emerging glue is **OpenTelemetry GenAI semantic conventions** (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`), emitted from every LLM call and routed to both gateway and eval platform. Instrument at the HTTP/SDK layer so traces stay portable; above a million requests a day, sample by rules (100% errors, 100% high-cost, a small success fraction) while keeping aggregates.

Deployments use **shadow mode** (duplicate production requests to a candidate, log differences, zero user impact), **canary ramp** (1% → 10% → 25% → 50% → 75% → 100%) gated on five metrics—latency percentiles, cost per request, error/refusal rate, output-length distribution, and user feedback—then optional A/B testing. Floating-point non-associativity, batch-size variance, and sampling produce up to **15% run-to-run accuracy variance** on identical inputs, so gates must sit above the noise floor and rollback must be a flag flip plus pinned model digest (seconds, not hours). Load testing needs LLM-aware tools because generic testers lie: the **GIL trap** (Python tokenization under the GIL inflates reported ITL) and the **prompt-uniformity trap** (one repeated prompt hits the prefix cache ~100% and looks far better than real traffic). Use LLMPerf, GenAI-Perf, LLM-Locust, guidellm, or streaming-aware k6; run steady-state, ramp, spike, and soak patterns.

**SRE, chaos, security, and FinOps.** AI SRE uses grounded agents (supervisor plus log, metric, and runbook specialists) for first-pass triage with narrow auto-remediation (restart pod, revert deploy, scale within bounds); an adversarial pattern runs two models over the same incident and escalates on disagreement. Chaos engineering requires five prerequisites (SLI/SLO, observability, automated rollback, runbooks, on-call), four planes (control, target, safety, observability), burn-rate aborts (>2x expected error-budget burn), and LLM-specific experiments such as KV-cache preemption storms, provider 429 fallback tests, malformed prompts that stall tokenization, and KV eviction storms. Security centralizes credentials in a vault pulled via IAM/OIDC, rotates keys within 90 days, scans commits with TruffleHog/GitGuardian/Gitleaks, scrubs PII/PHI with consistent tokenization before leaving infrastructure, whitelists egress, and keeps an immutable audit log per call (timestamp, user/tenant, prompt/response hashes not raw prompts, model/version, token counts, cost, guardrail trips).

Compliance maps controls across SOC 2, HIPAA, GDPR, PCI-DSS, the EU AI Act timeline (in force August 2024; high-risk obligations August 2026), the Colorado AI Act (effective June 30, 2026), and ISO 42001. FinOps instruments per-user (`user_id`), per-task (`task_id` + route), and per-tenant (`tenant_id`) dimensions and breaks cost into four token layers (prompt, tool, memory, response), with a per-tenant enforcement ladder: rate limit (429 with `Retry-After`), daily spend cap (1.5–3x contracted ceiling), and a kill switch when spend z-score exceeds 4 against baseline; report cost per resolved query or artifact rather than $/M tokens. Even a public demo needs a contract: bounded input, latency/cost budget, JSON errors with stable `code`, `message`, `hint`, `request_id`, SSE streaming, token buckets, daily usage cap, and promotion signals (weekly outside users, uptime target, login/history requests, budget line, regulated data).

Disaggregated benchmarks need a verification habit: compare `Total generated tokens (retokenized)` against `Total generated tokens` and inspect mean TTFT. In a cited SGLang 0.5.22 capture, the gateway counted requests as successful even when the Mooncake TCP transfer queue filled and sessions failed—output claimed 751.85 tok/s while retokenized tokens were 0 and mean TTFT was 0.00 ms. Always verify retokenized output and non-zero latency samples before trusting a disaggregated benchmark.

### 2.9 Performance engineering across the stack

Serving performance is a hardware-software co-design problem: arithmetic intensity determines whether a kernel is memory- or compute-bound, precision determines peak FLOP/s, and scheduling determines whether prefill bubbles idle the decode stream [10]. Practical levers stack in this order: (1) remove redundant bytes with weight/KV quantization and prefix reuse; (2) raise concurrency with continuous batching and PagedAttention until memory or latency binds; (3) convert idle FLOPs into verified tokens with speculation; (4) split prefill/decode when interference dominates; and (5) scale out with cache-aware routing and autoscaling tied to goodput [8][9][10]. DeepSpeed-FastGen's dynamic SplitFuse work demonstrates the same principle—mixing prompt and generation tokens inside one scheduling loop to keep the GPU busy without padding waste [8].

## 3. Comparative summary table

*Table 4: Optimizations and their target bottleneck, trade-off, and primary evidence.*

| Mechanism | Targets | Primary benefit | Main trade-off | Reference |
| --- | --- | --- | --- | --- |
| PagedAttention | KV fragmentation, sharing | 60–80% reserved waste → <4% fragmentation | Version-dependent block size | [1] |
| RadixAttention / prefix cache | Repeated prefill | 6.4x throughput, 50–99% hit rate | Fails when prompts are scrambled | [2] |
| Continuous + chunked batching | GPU idle time, ITL tails | 15–25 vs 5 TPS/user | Chunking raises median TTFT | [9] |
| Speculative decoding | Idle decode FLOPs | 2–3x decode speedup at high acceptance | Breaks down under high concurrency / low alpha | [3] |
| GQA / MLA | KV cache per token | 4x+ KV reduction | Requires training / architecture choice | [4][6] |
| FlashAttention | HBM traffic in attention | Exact attention without materializing matrices | Kernel/architecture support | [7] |
| Disaggregated prefill/decode | Prefill-decode interference | Steadier P99 ITL at scale | 20–80 ms KV transfer tax for short work | [9] |
| Quantization (FP8/AWQ/INT4) | Weight bandwidth & memory | 2–4x weight footprint reduction | Accuracy loss; domain calibration needed | [5][10] |

## 4. Cross-domain connections

- **Containerized serving and engine deployment:** vLLM, SGLang, and TensorRT-LLM ship as container images with GPU runtime requirements; container networking, volumes, and image layers map to [[Self-Hosting/03_Docker_Containers_and_Networking|Docker Containers and Networking]].
- **Kubernetes GPU autoscaling:** Karpenter node provisioning, KAI gang scheduling, HPAs on queue depth/KV utilization, and canary rollouts connect directly to [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform|Azure Kubernetes Service (AKS) with Terraform]] and the GitOps/CI-CD practices in [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows|CI/CD, GitOps, and Team Workflows]].
- **Observability and metrics pipelines:** TTFT/TPOT/ITL percentiles, goodput, OTel GenAI spans, and log/metric routing mirror [[Self-Hosting/06_Observability_Monitoring_and_Alerting|Observability, Monitoring, and Alerting]], [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture, Indexing, and SPL Essentials]], and [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]].
- **FinOps and governance:** per-tenant attribution, spend caps, batch-versus-online pricing tiers, and compliance mapping align with [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as Code, Compliance, and FinOps]] and the redundancy/failover design in [[Core Knowledge/High Availability/01_HA_Fundamentals|HA Fundamentals]].
- **Related AI atoms:** quantization memory math lives in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]; attention/KV structure in [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]; application-layer routing/caching in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]; and observability conventions in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]].

## 5. Common traps and troubleshooting

*Table 5: Serving troubleshooting—symptoms, causes, diagnostics, and fixes.*

| Symptom | Likely cause | Diagnostic signal | Fix |
| --- | --- | --- | --- |
| Dashboard shows 95–100% `nvidia-smi` utilization and claims the deployment is healthy | Duty-cycle metric says nothing about queue depth or SLO compliance | Goodput low, P99 TTFT/ITL high | Track P99 TTFT/TPOT/ITL, joint-SLO goodput, MFU/MBU, and cost per request; scale on queue depth or KV utilization |
| Mean latency looks fine, tail users complain of freezes | Outliers hidden by averages; prefill blocking decode | P50 healthy but P99 ITL spikes on long prompt arrivals | Use chunked prefill (`--enable-mixed-chunk`), disaggregate prefill/decode, or cap prompt chunk size; watch P99 ITL |
| High throughput in benchmark, low in production | Prompt-uniformity trap (one repeated prompt hits prefix cache ~100%) or GIL trap in test tooling | Retokenized output and real prompt distribution differ; ITL inflated by Python tokenizer | Use LLM-aware load tools (LLMPerf, GenAI-Perf, guidellm), realistic prompt distributions, and verify retokenized tokens |
| Prompt cache hit rate near 0% | Dynamic timestamp/ID at prefix start, marker after variable content, or scrambled prompt component order | `/metrics` cache hit rate low even with shared instructions | Put immutable system/tools/schemas first, retrieval next, user query last; place cache markers on the stable boundary |
| P99 TTFT and ITL worsen after enabling speculative decoding | Extra KV reservation evicts cached prefixes; low acceptance at high concurrency | Radix/prefix hit rate drops (for example 97% → 40–53%), acceptance `alpha` low | Measure `alpha` on domain traffic; disable speculation below ~0.55 acceptance or train a domain-specific draft; lower concurrency |
| OOM despite "quantized model is tiny" | Counting only INT4 weights, ignoring KV cache and activations | KV blocks tens of GB at 128 concurrent 2k-context sequences; `--gpu-memory-utilization` near 1.0 | Budget weights + KV + activations holistically; lower concurrency, quantize KV cache, or use KV offload (LMCache) |
| Quantized model loses several points on domain eval | Calibration dataset does not match deployment domain; aggressive INT4 on reasoning tasks | Held-out domain score drop 3–5 points on MATH-like tasks | Recalibrate AWQ/GPTQ on in-domain samples, or ship FP8 for reasoning-heavy workloads |
| Disaggregated serving slower and emptier than single card | Transfer tax dominates for short prompts/outputs; TCP fallback queue fills; gateway hides failures | Mean TTFT 0.00 ms, retokenized tokens 0, 835 vs 167 ms TTFT | Start with one server + data-parallel replicas; split only after measuring prefill interference; verify retokenized output and transfer backend health |
| HPA never scales replicas despite 100% GPU util | Scaling on `DCGM_FI_DEV_GPU_UTIL`; vLLM pre-allocates KV so memory never drops | Queue depth and P99 TTFT rising while HPA idle | Scale on queue depth, KV utilization, P99 TTFT, or goodput; use Karpenter `WhenEmpty` consolidation for GPU pools |
| Scale-down kills running GPU jobs | Karpenter default `WhenEmptyOrUnderutilized` consolidation | Eviction during inference deployment | Set `consolidationPolicy: WhenEmpty` and `consolidateAfter: 1h`; use gang scheduling (KAI) for multi-GPU jobs |
| Cold start takes 3–8 minutes and violates SLA | Node provisioning, image pull, weight load, engine init all sequential | First token delayed after scale-up | Pre-seeded images, model streaming, GPU memory snapshots, warm pools (`min_workers >= 1`), tiered loading; migrate tokens and recompute KV |
| Round-robin LB breaks TTFT | Cache misses on replicas not holding the prefix | P50 TTFT jumps from ~80 ms to ~800 ms on 2K prompts | Cache-aware router on prefix-hash match with least-queue fallback; include cross-region RTT and data-residency |
| Same trace yields different TPOT across tools | GenAI-Perf excludes TTFT (starts token 2) while LLMPerf includes it | 7.07 ms vs 12.00 ms on the same 100-token trace | Publish tool name, version, and metric definition with every number |
| DR restore fails despite model weights backup | Tokenizer files, quantization configs, or serving configs missing | Restore brings weights but engine cannot load | Treat tokenizer/quant/configs as part of the artifact contract; 32% of DR failures stem from this gap |

**Bad:** reporting only mean latency and `nvidia-smi` utilization, then scaling replicas on GPU duty cycle. **Good:** reporting P50/P95/P99 TTFT, TPOT, and ITL alongside joint-SLO goodput, and scaling on queue depth, KV-cache utilization, or P99 TTFT.

## 6. Expert judgment (when to use and when not to)

*Table 6: Serving design decisions—defaults, upgrades, and anti-patterns.*

| Decision | Default | Upgrade when | Avoid when |
| --- | --- | --- | --- |
| Serving engine | **vLLM** for general production; **SGLang** for prefix-heavy/agentic; **llama.cpp** for CPU/Apple/edge; **Ollama** for local dev | TensorRT-LLM on Blackwell for maximum NVIDIA throughput; vLLM production stack + LMCache for cluster KV offload | TGI (maintenance mode) for new builds; Ollama for shared production concurrency; TRT-LLM on AMD |
| Quantization | **FP8** for quality-sensitive datacenter; **AWQ INT4** for GPU cost efficiency; **GGUF Q4_K_M** for CPU/edge; **GPTQ** for multi-LoRA | NVFP4/MXFP4 on Blackwell with TRT-LLM; FP8 KV cache for long context | INT4 on reasoning-heavy workloads without domain eval; calibrating on generic web text for specialized traffic |
| Batching | **Continuous batching + chunked prefill** as the baseline | Mixed-chunk/mixed-schedule after measuring P99 ITL vs TTFT trade-off | Static/dynamic request-level batching for variable-length LLM outputs |
| Prefill/decode architecture | Single server + data-parallel replicas | Disaggregated pools (Dynamo/NIXL, llm-d, Mooncake) when prefill interference hurts P99 ITL and prompts are long | Short prompts/short outputs where 20–80 ms transfer tax dominates; before measuring the bottleneck |
| Speculative decoding | Off by default; enable with n-gram/suffix or EAGLE-3 after measuring `alpha` | Draft/model-based speculation when `alpha` > ~0.55 at target concurrency and compute has idle FLOPs | High concurrency, compute-saturated servers, or low domain acceptance |
| Prefix caching | Always structure prompts stable-first and enable prefix caching | Cache-aware routing + RadixAttention/LMCache for multi-replica prefix-heavy fleets | Scrambled prompts or volatile content placed early |
| API lane | Online streaming for interactive users | Batch API + cached input for acceptable 24h-latency workloads (~10% of sync-uncached cost) | Real-time UI features that need immediate tokens |
| Cluster scaling | Karpenter + KAI + HPA on queue/KV/P99/goodput signals | Warm pools and memory snapshots for tight interactive SLAs | Scaling on GPU duty-cycle utilization or memory alone |

Expert practice starts by naming the bottleneck: prefill or decode, compute or bandwidth, queueing or KV memory, and then picking the single knob that moves it. Keep one server and data-parallel copies until measurement proves a split is needed; gate speculation and quantization on your own eval and acceptance-rate data; and treat every serving metric as a distribution with a named measurement tool and definition.

## Active recall

**Question 1:** A 7B-parameter FP16 model decodes at 40 tokens/s on a GPU with 2,000 GB/s peak memory bandwidth. What is its MBU, and what does the result imply about switching to INT4 weights?

> [!success]- Show solution
> **Answer:** `MBU = (7 × 10^9 × 2 bytes × 40 tokens/s) / 2,000 GB/s = 560 GB/s / 2,000 GB/s = 28%`. Moving to INT4 (0.5 bytes/parameter) cuts bytes moved by 4x for the same weights, leaving room for much higher token rates before hitting the bandwidth ceiling.
>
> **Why:** Decode is memory-bandwidth-bound, so MBU measures how much of peak HBM bandwidth the weight stream consumes; reducing bytes per parameter directly raises the achievable token rate.

**Question 2:** Why is prefill compute-bound while decode is memory-bandwidth-bound, and how does that change your optimization choice for each?

> [!success]- Show solution
> **Answer:** Prefill multiplies weight matrices against many prompt tokens in parallel, giving high arithmetic intensity and saturating compute cores; decode reads the entire weight matrix (plus KV blocks) from HBM just to emit one token per request, giving low arithmetic intensity and waiting on memory. Extra FLOP/s helps prefill; more HBM bandwidth, weight quantization, batching, prefix caching, and speculation help decode.
>
> **Why:** Matching the optimization to the active roofline regime avoids spending on hardware that sits idle during the bottleneck phase.

**Question 3:** Compute KV-cache memory for Llama 2 13B (`L = 40`, `H = 5,120`, FP16 `M = 2`) serving 32 users at 2,048 tokens. What does this imply for high-concurrency serving?

> [!success]- Show solution
> **Answer:** `2 × 32 × 2,048 × 40 × 5,120 × 2 ≈ 53.7 GB` (about **54 GB**) just for KV cache, before model weights, or roughly 1.68 GB per sequence.
>
> **Why:** KV cache grows linearly with batch size and sequence length; at production concurrency it can rival or exceed weight memory, so engines need PagedAttention, GQA/MQA/MLA, KV quantization, prefix sharing, or KV offload to raise concurrency.

**Question 4:** A service completes 10 requests/s, but 4 violate the `TTFT ≤ 250 ms` SLO while all 10 meet `TPOT ≤ 80 ms`. What is its goodput? Why add chunked prefill or disaggregated serving if total throughput is unchanged?

> [!success]- Show solution
> **Answer:** Goodput is **6 RPS** (`10 − 4`), because only requests satisfying every SLO constraint count. Chunked prefill or disaggregated serving targets the tail: long prefill turns stall decode steps and spike P99 ITL, so smoothing or separating prefill reduces SLO violations even when aggregate token throughput is flat.
>
> **Why:** Throughput hides latency violations caused by aggressive batching and prefill interference; goodput with percentiles reflects whether real users actually received compliant answers.

**Question 5:** Your SGLang instance serves a 4,096-token shared system prompt at 64 concurrent users, and a colleague proposes round-robin routing across 4 replicas to "balance load." What happens to TTFT and why?

> [!success]- Show solution
> **Answer:** Round-robin sends 3 of 4 requests to replicas that lack the cached prefix, forcing full prefill and roughly 10x worse TTFT (about 800 ms vs 80 ms on a 2K prompt). Use a **cache-aware router** keyed on prefix hash with least-queue fallback, and keep immutable prompt components first so all replicas see the same stable prefix.
>
> **Why:** Prefix caching is per-replica memory; load balancing that ignores KV-cache locality destroys the hit rate, and prefill time dominates TTFT on long shared prompts.

## References

[1] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — Introduces PagedAttention and vLLM, turning the KV cache into paged virtual memory and raising serving throughput.

[2] Lianmin Zheng, Liangsheng Yin, Zhiqiang Xie et al. (2023). *SGLang: Efficient Execution of Structured Language Model Programs.* arXiv:2312.07104. https://arxiv.org/abs/2312.07104 — Introduces RadixAttention prefix-tree KV reuse and a structured frontend for multi-step LLM programs.

[3] Yaniv Leviathan, Matan Kalman, Yossi Matias (2022). *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. https://arxiv.org/abs/2211.17192 — Draft-then-verify decoding that preserves the target distribution while cutting latency.

[4] DeepSeek-AI, Aixin Liu, Bei Feng et al. (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model.* arXiv:2405.04434. https://arxiv.org/abs/2405.04434 — Introduces Multi-head Latent Attention (MLA) for compressed KV representations in an efficient MoE model.

[5] DeepSeek-AI, Aixin Liu, Bei Feng et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — FP8 training/inference, MLA/MoE at 671B scale, and multi-token prediction heads.

[6] Joshua Ainslie, James Lee-Thorp, Michiel de Jong et al. (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — Grouped-Query Attention reduces KV heads and cache size while retaining quality.

[7] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — IO-aware exact attention kernel that avoids materializing large attention matrices in HBM.

[8] Connor Holmes, Masahiro Tanaka, Michael Wyatt et al. (2024). *DeepSpeed-FastGen: High-throughput Text Generation for LLMs via MII and DeepSpeed-Inference.* arXiv:2401.08671. https://arxiv.org/abs/2401.08671 — Dynamic SplitFuse scheduling that mixes prompt and generation tokens to improve throughput.

[9] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — Chapter 9: prefill/decode roofline, latency and goodput metrics, KV-cache math, attention variants, batching, quantization, and speculative decoding.

[10] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media — Accelerator memory hierarchy, roofline performance engineering, precision formats, and production serving optimization.
