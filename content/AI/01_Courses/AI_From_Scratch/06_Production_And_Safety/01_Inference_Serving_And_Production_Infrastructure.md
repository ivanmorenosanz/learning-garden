---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Chris Fregly (2025), AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI, O'Reilly Media"
  - "Chip Huyen (2025), AI Engineering: Building Applications with Foundation Models, O'Reilly Media, ISBN 978-1-098-16630-4"
  - "https://github.com/rohitg00/ai-engineering-from-scratch — phases/17-infrastructure-and-production (lessons 01–29), manuals/vllm-101, manuals/sglang-101"
  - "Kwon et al. (2023), PagedAttention and vLLM, arXiv:2309.06180"
  - "Zheng et al. (2023), SGLang: Efficient Execution of Structured Language Model Programs, arXiv:2312.07104"
  - "Leviathan et al. (2022), Fast Inference from Transformers via Speculative Decoding, arXiv:2211.17192"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|AI superchips, OS, Kubernetes, and goodput]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and model routing]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - inference
  - serving
  - production
  - infrastructure
  - quantization
  - kubernetes
  - observability
  - finops
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Inference serving and production infrastructure

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 6 — Production infrastructure, safety, and alignment|Theme 6 — Production infrastructure, safety, and alignment]] · Prev: [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms|03 — Autonomous systems and multi-agent swarms]] · Next: [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance|02 — AI safety, alignment, and governance]]

> [!abstract] Abstract
> Production inference turns a trained model into reliable token streams through a serving engine that schedules compute-bound prefill and memory-bandwidth-bound decode against a bounded paged KV cache, surrounded by a platform that scales, routes, caches, guards, observes, and prices the service [1][2][5]. This chapter reconstructs `phases/17-infrastructure-and-production` and the vLLM and SGLang manuals: the four latency numbers (TTFT, TPOT, ITL, goodput), continuous batching and chunked prefill, RadixAttention prefix reuse, speculative decoding [4], quantization accounting, GPU autoscaling, cold-start mitigation, disaggregation, cache-aware multi-region routing, gateways, batch APIs, rollout, security, compliance, and FinOps. The central empirical conclusion is that raw throughput and mean latency mislead; only joint-SLO goodput measured at P99 on realistic mixed traffic reflects what users actually receive [1][5].

**In one sentence:** Production inference is the engineering discipline that turns a trained model into reliable token streams: a serving engine that schedules prefill and decode against a bounded KV cache, a platform that scales, routes, caches, guards, observes, and bills it, and a set of metrics that measure whether real users actually got answer tokens on time.

**If you remember only one thing:** Optimize for goodput, not raw throughput: the fraction of requests that satisfy every latency SLO at once (TTFT, TPOT, E2E), measured at P99 under realistic, mixed traffic.

> [!info] New to inference serving?
> Picture a restaurant with one enormous kitchen (GPU). Some orders are large prep jobs — chopping every ingredient for a whole banquet (prefill) — and some are tiny plating steps served one plate at a time (decode). The kitchen's chopping boards are the KV cache: a fixed number of slots, managed like virtual-memory pages so half-finished dishes don't block tables. The floor manager seats new parties the moment a table frees (continuous batching), reuses pre-chopped ingredients for repeat recipes (prefix cache), and measures success not by plates cooked per hour, but by how many diners got their full meal within the promised time (goodput).

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch|01 — Building and training LLMs from scratch]] for attention, KV cache, sampling, and why decode is memory-bound.
- [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]] for context windows, prompt structure, and multi-LoRA serving.
- [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms|03 — Autonomous systems and multi-agent swarms]] for traffic shapes (tool loops, many parallel calls) that stress production endpoints.
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching & Routing]] and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Platform Observability]] for application-layer views of the same mechanisms.
- [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform]] for the control-plane vocabulary around gateways, keys, and tenants.

## Theory anchors

Deep theory and math live in the canonical atomic concepts and book tracks; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and model routing]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and continual improvement]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback|Progressive AI architecture and user feedback]]
- [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|AI superchips, OS, Kubernetes, and goodput]]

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

*Figure 1: The request lifecycle from client to streamed tokens. Prefill and decode have different hardware bottlenecks, so scheduler policy, KV allocation, and the metrics instrumenting them determine what goodput the service can sustain [1][2].*

## 1. The request lifecycle and the four numbers

Every LLM request does two very different jobs on the same GPU. **Prefill** reads the entire prompt in one forward pass and fills keys and values into the KV cache; it is a large matrix multiplication that saturates compute. **Decode** emits one token per running request per step; each step re-reads all model weights, so it is bound by memory bandwidth rather than math. This is the single fact behind most serving behavior: a long prompt blocks decode tokens for everyone in the batch, and a bigger batch amortizes the weight read across more sequences [1][2].

> [!note] Formal definition
> **KV cache size and joint-SLO goodput.** For a sequence of length $N$, the KV cache footprint (bytes) is
> $$\text{KV}(N) = L \cdot 2 \cdot H_{\text{kv}} \cdot d_h \cdot N \cdot b,$$
> where $L$ is the number of layers, $H_{\text{kv}}$ is the number of KV heads (reduced by GQA/MQA), $d_h$ is head dimension, $N$ is sequence length, and $b$ is bytes per element. Goodput for request set $\mathcal{R}$ with SLO thresholds $(\tau_{\text{TTFT}}, \tau_{\text{TPOT}}, \tau_{\text{E2E}})$ is
> $$\text{Goodput} = \frac{1}{|\mathcal{R}|}\sum_{i \in \mathcal{R}} \mathbb{1}\!\left[\text{TTFT}_i \le \tau_{\text{TTFT}} \;\wedge\; \text{TPOT}_i \le \tau_{\text{TPOT}} \;\wedge\; \text{E2E}_i \le \tau_{\text{E2E}}\right].$$
> Here $\mathbb{1}[\cdot]$ is the indicator function, and a request counts as good only when every latency bound holds simultaneously — a fraction of requests that satisfy all three, not a mean latency.

The intuition for the KV cache follows from attention. For each layer the model stores one key and one value vector per token. A working example: Llama 3.3 70B at 8,192 tokens is roughly 1.25 GB per sequence in BF16; throughput is gated by how fast weights plus KV blocks can be read from HBM, not by Tensor-Core FLOPs.

The repository's four reference numbers, from `manuals/vllm-101/sections/1-3-understand-what-happens-to-your-request.md`, are worth internalizing because every tuning page moves one of them:

| Number | What it measures | Who feels it |
| --- | --- | --- |
| TTFT, time to first token | queue time plus request network plus prefill | the user waiting for the answer to start |
| TPOT, time per output token | mean time between tokens after the first | the user reading a long answer |
| ITL, inter-token latency | each gap between adjacent tokens; P99 shows stalls | the user whose stream freezes and resumes |
| Throughput | output tokens per second across all users | the person paying for the GPU |

*Table 1: The four serving numbers. Every performance knob moves one or more of these, and the P99 tail matters because latency distributions are right-skewed [1][2].*

The same manual measures the trade-off on a DGX Spark serving Qwen3-30B-A3B with vLLM 0.31.0: at one concurrent user median TTFT is 257 ms, median TPOT 32.3 ms, and output 29.5 tokens/s; at 64 concurrent users the server emits 239.3 tokens/s, while each user waits 965 ms to first token and 243.8 ms per token. A busy server is cheaper per token and slower per user, and both are true at once.

Latency is right-skewed, so means lie. `phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py` makes the point concrete with `RequestTrace`, whose `ttft_ms` is `queue_ms + prefill_ms`, whose `e2e_ms` adds the per-token decode sum, and whose `tpot_genaiperf()` and `tpot_llmperf()` disagree by construction. `synth_workload(n=2000)` injects a 2% `tail_spike_rate`, `percentiles(values, ps)` reads P50/P90/P99 off sorted samples, and `goodput(traces, slo_ttft, slo_tpot, slo_e2e)` counts a request as good only if all three bounds hold simultaneously.

**Bad:** report "15,000 tok/s" from a fixed-prompt loop and call the deployment healthy. **Good:** publish P50/P90/P99 for TTFT, TPOT, and E2E on a realistic prompt distribution, name the measurement tool, and gate deploys on the joint-SLO goodput fraction.

> [!warning] Technical rigor note — TPOT definition trap and dated throughput claims
> The two most-used benchmark tools disagree on TPOT for the same run. `phases/17-infrastructure-and-production/08-inference-metrics-goodput/docs/en.md` notes that NVIDIA GenAI-Perf starts ITL at token 2 (excluding TTFT) while LLMPerf includes TTFT. On a 100-token answer with 500 ms TTFT and 700 ms decode, the same trace reads 7.07 ms vs 12.00 ms. Always publish the tool name, its version, and the definition alongside the number. More generally, vendor throughput figures and per-token prices in this chapter are dated measurements, not constants; re-measure on your own hardware, engine version, and traffic mix.


Before moving on, test the claim above against the next checkpoint.

> [!question]- Think first: Why can a single 32k-token prompt make dozens of other users see a stream stall, even if total token throughput barely changes?
> **Solution:** Prefill is a single compute-heavy forward over the whole prompt, and on a colocated server the scheduler runs prefill batches that delay decode steps for every running sequence. Total tokens/s can stay flat while the tail inter-token latency (P99 ITL) spikes during that prefill. Chunked prefill, mixed-chunk scheduling, or split prefill/decode address this tail, which is why the metric to watch is P99 ITL rather than mean throughput.

```bash
python3 phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py
```

## 2. Serving engine internals: KV blocks, continuous batching, prefix reuse, speculation

A naive serving loop runs one request at a time, and static batching pads every request to the longest prompt and waits for the slowest sequence. Modern engines fix three problems at once: they allocate KV memory in pages, admit and retire sequences every decode iteration, and slice long prompts so decode tokens keep flowing [1][5].

### PagedAttention turns the KV cache into virtual memory

Instead of reserving one contiguous `max_len` buffer per request, the engine splits the KV cache into fixed-size blocks and keeps one pool [5]. A per-sequence block table maps logical token positions to physical block IDs. A completed sequence returns its blocks to a free list, and eviction picks the unused block that has gone longest without use — plain LRU over the pool.

Classic contiguous allocation wastes roughly 60–80% of reserved HBM at production request mixes, while PagedAttention keeps fragmentation under 4% [5]. PagedAttention is not a flag in vLLM; it is the only allocator the engine ships, and the knob that matters is `--gpu-memory-utilization` (fraction of HBM one instance may use), ignored when `--kv-cache-memory-bytes` is set explicitly. Block size is version-dependent: the lesson cites vLLM v0.34.0 with 64-token blocks, while `manuals/vllm-101/sections/8-3-how-the-block-pool-manages-kv-memory.md` records vLLM 0.31.0 using 16-token blocks. Read your version's constant rather than hard-coding one.

### Continuous batching and chunked prefill

Continuous batching runs the scheduler once per decode iteration instead of once per request. At each turn it removes finished sequences from the `RUNNING` list, admits new sequences from the waiting queue if free KV blocks exist, and runs one fused forward over whatever remains; the batch is never padded to a fixed size. Chunked prefill breaks a long prompt into slices (the lesson uses a 512-token default in its toy) so the scheduler can interleave decode steps between prefill pieces, trading a few milliseconds of prefill latency for a much lower P99 ITL tail.

`phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py` is the executable version of this loop. `make_workload(n=60, seed=7)` produces mixed prompts; `simulate_naive(reqs)` runs one request at a time; `simulate_static(reqs, batch=16)` pads and waits; `simulate_continuous(reqs, chunked=False | True)` implements iteration-level admission and release with `CHUNK_SIZE = 512`, `KV_BLOCK_SIZE = 16`, and `KV_BLOCKS_AVAILABLE = 1800`; `report(label, reqs, sim_end)` prints throughput, mean TTFT, and P99 ITL. The `CONTINUOUS + CHUNKED` row dominates on mixed traffic, the default vLLM ships.

The SGLang manual measured the same trade-off on real hardware. In `manuals/sglang-101/sections/2-2-the-scheduler-loop-and-schedule-policy.md`, `--enable-mixed-chunk` put decode tokens into the prefill batch; on a DGX Spark (GB10, Qwen3-30B-A3B) it lowered P99 ITL by 15–19% at 0.5 and 2 requests/s while raising median TTFT by 49–74% at 1–2 requests/s, and on an L4 that could not keep up with prompt load neither a smaller chunk nor mixed-chunk reliably smoothed the stream. Scheduling defaults are trade-offs conditioned on whether prefill keeps up, not free wins.

```mermaid
flowchart TD
    TURN["Scheduler turn (once per decode iteration)"] --> FIN["Remove finished sequences and release their KV blocks"]
    FIN --> ADMIT["Admit waiting sequences while free KV blocks exist"]
    ADMIT --> PICK{"Any request in prefill?"}
    PICK -->|"yes"| CHUNK["Schedule next prefill chunk (e.g. 512 tokens)"]
    PICK -->|"no"| DEC["Schedule one decode token per running sequence"]
    CHUNK --> FWD["Run one fused forward pass"]
    DEC --> FWD
    FWD --> TURN
```

*Figure 2: The continuous-batching scheduler loop. The engine re-evaluates admission and release every decode iteration, so batches are never padded to a fixed size [5].*

### Prefix reuse: RadixAttention and Automatic Prefix Caching

Nearly all RAG and agent traffic shares a long prefix: system prompt, tool schemas, retrieval preamble, conversation history. A prefix cache stores KV for that shared prefix once and reuses it so new requests prefill only the novel suffix. vLLM hashes each full KV block chained to its predecessor, which makes one hash name a whole prefix; since vLLM 0.11 the manual records SHA-256 as the default hash, and only full blocks are cached, so the final partial block is always recomputed. SGLang indexes cached token runs in a radix tree (RadixAttention in the paper), and at SGLang 1.0.0 the default is `UnifiedRadixCache` while the historical class name is `RadixCache` [6].

The radix-tree simulator `phases/17-infrastructure-and-production/06-sglang-radixattention/code/main.py` implements `class RadixCache` with `walk(segments)`, `insert(segments)`, and leaf-first LRU `_evict_one()`. `simulate(requests, scheduler)` compares FCFS ordering with `CACHE_AWARE` ordering scored by shared branch length times prefix tokens; `workload_rag(n=80, docs=4)` and `workload_scrambled(...)` show how gain collapses when prompt component order is inconsistent. The SGLang paper reports up to 6.4x higher throughput across benchmark tasks and prefix-cache hit rates of 50–99% [6]; the manual's L4 measurement with a 4,096-token shared prompt cut median TTFT from 14,537 ms to 486 ms (about 30x) and raised output from 23.59 to 88.13 tokens/s, and on a Mac the shared-prefix benchmark ran 48.81 s with cache on versus 129.68 s with `--disable-radix-cache`.

Scheduling matters because reuse only pays if the hot branch stays resident. SGLang's default `--schedule-policy` is `fcfs`; `lpm` orders by longest prefix match but switches back to FCFS when more than 128 requests wait, and is disabled when the radix cache is off. Keep `fcfs` unless you measured a cache hit-rate gain from `lpm` via `/metrics`, because cache hits are captured regardless of arrival order. The prompt-ordering discipline is the workload-side lever: put immutable content first (`system`, `tools`, `schemas`), retrieval context next, user question last; interleaving dynamic text into the prefix destroys cacheability.

### Speculative decoding and EAGLE-3

Decode on a small batch leaves Tensor Cores idle while waiting on memory, so a cheap proposer guesses $K$ tokens and the target verifies them in a single forward pass; a rejection sampler keeps guesses up to the first rejection and samples a corrected token, so the output distribution matches the target [4]. The repo tracks three proposer families: draft models, EAGLE/EAGLE-3 draft heads trained on target hidden states, and N-gram/suffix lookup proposers (cheap, strong on copy-heavy work like code edits). vLLM exposes them through `--speculative-config`; the manual records `ngram`, `suffix`, `eagle`, `eagle3`, `*_mtp`, and `draft_model` at vLLM 0.31.0.

With acceptance rate $\alpha$ and draft length $K$, expected tokens per target forward is $1 + K\alpha$, and speedup is

$$
S = \frac{1 + K\alpha}{1 + \epsilon},
$$

where $\alpha$ is per-token draft acceptance, $K$ is draft length, and $\epsilon$ is verification overhead that grows with concurrency. `phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/code/main.py` encodes this with `SpecPoint(alpha, k, verify_overhead, concurrency)`, `expected_speedup(p)` (effective overhead scales as `verify_overhead * (1 + concurrency / 256)`), `breakeven_alpha(k, verify_overhead, concurrency)`, `simulate_tail(p, n_tokens=1000)` and `plain_tail(...)`. Below roughly 0.55 acceptance at high concurrency, speculation is net negative because rejected drafts pay a second target pass and worsen P99 ITL even when mean ITL improves.

> [!question]- Think first: You double concurrency on a prefix-heavy chat service and both P99 TTFT and P99 ITL get worse, even though throughput rises. Which two engine mechanisms are most likely interacting, and which metrics settle it?
> **Solution:** Prefix reuse and speculative decoding can interact badly. Speculative decoding reserves extra KV so the radix cache evicts cached prompts (the SGLang manual cites an issue where a 97% hit rate fell to 40–53% after enabling EAGLE), and admission over a full KV budget forces preemption and re-prefill. Check `/metrics` cache hit rate, queue depth, KV pool usage, acceptance rate, and prefill/decode batch logs together; if hit rate collapsed after enabling speculation, turn speculation off or lower concurrency before tuning anything else.

```bash
python3 phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py
python3 phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/code/main.py
python3 phases/17-infrastructure-and-production/06-sglang-radixattention/code/main.py
```

## 3. Precision, hardware, and engine selection

Quantization and engine choice are not universal; they are functions of hardware, serving engine, and workload. The selection tree is hardware first, scale second, workload third, not a leaderboard read [1][7].

### Production quantization formats

The formats split by engine and hardware, as summarized in `phases/17-infrastructure-and-production/09-production-quantization/docs/en.md`:

| Format | Bits | Sweet spot | Engines |
| --- | --- | --- | --- |
| GGUF Q4_K_M / Q5_K_M | 4–5 | CPU, edge, laptops | llama.cpp, Ollama |
| GPTQ | 4–8 | multi-LoRA on vLLM | vLLM, TGI (legacy) |
| AWQ | 4 | datacenter GPU production | vLLM (Marlin-AWQ), TGI (legacy) |
| FP8 | 8 | Hopper/Ada/Blackwell datacenter | vLLM, TRT-LLM, SGLang |
| MXFP4 / NVFP4 | 4 | Blackwell multi-user | TRT-LLM |

*Table 2: Production quantization formats and engine fit. Format choice depends on hardware and engine, and weight quantization does not shrink the KV cache or activations [1][7].*

Two traps dominate. First, the calibration dataset must match the deployment domain: calibrating AWQ/GPTQ on generic web text protects the wrong weights for code or medical traffic and loses several points on held-out eval. Second, quantization applies to weights, not KV cache: a 70B model at INT4 is about 35 GB of weights, but at 128 concurrent sequences with 2k context the KV cache adds roughly 20 GB and activations a few more, so budget total HBM holistically. Aggressive INT4 also degrades reasoning: the lesson reports AWQ INT4 losing roughly 3–5 points on MATH [8], which is why reasoning-heavy products often ship FP8.

`phases/17-infrastructure-and-production/09-production-quantization/code/main.py` makes the accounting executable with `class Format`, `memory_breakdown(params_b, fmt, ...)`, `relative_throughput(fmt)`, `gpu_check(total_gb)`, and `print_scenario(params_b, concurrency, ctx)`.

On NVIDIA Blackwell, `phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/docs/en.md` explains the stack compounding NVFP4 weights and activations with FP8 KV cache, FP32 attention accumulation, and TensorRT-LLM features such as day-0 FP4 weights, integrated multi-token prediction, disaggregated serving, and NVLink 5 all-to-all for MoE experts. The lesson quotes SemiAnalysis InferenceX figures of roughly $0.012/M tokens on GB200 NVL72 with Dynamo against ~$0.09/M on H100 with vLLM, a 7x economic gap, and stresses the trade: TRT-LLM is NVIDIA-locked, so multi-vendor fleets serve the rest on vLLM/SGLang. `phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/code/main.py` models this with `class Stack`, `hbm_footprint_gb(...)`, `decode_throughput(...)`, and `cost_per_million_tokens(...)`.

### Engine selection and self-hosted defaults

The 2026 engine table from `phases/17-infrastructure-and-production/28-self-hosted-serving-selection/docs/en.md` is short and decisive:

- **llama.cpp** is the CPU/edge and Apple Silicon choice with the widest model support and fastest CPU inference.
- **Ollama** is the dev-laptop one-command install; it is not built for shared production concurrency.
- **TGI** entered maintenance mode on December 11, 2025, so new projects should prefer vLLM or SGLang.
- **vLLM** is the general-purpose production default.
- **SGLang** is the prefix-heavy/agentic specialist with `RadixAttention` and disaggregation support [6].
- **TensorRT-LLM** is the NVIDIA-locked throughput leader on Blackwell.

Hardware constraints prune the tree first: CPU-first or Apple Silicon points to llama.cpp; AMD/ROCm points to vLLM or SGLang and rules out TRT-LLM. Scale and workload finish the choice: single user to Ollama, 10–100 users to a single-GPU vLLM, 100–10k+ to the vLLM production stack or SGLang, and prefix-heavy multi-turn/agent traffic to SGLang. Weight formats differ across the pipeline (GGUF for the llama.cpp family, HF safetensors for GPU engines), so a conversion sits between laptop and production stages. `phases/17-infrastructure-and-production/28-self-hosted-serving-selection/code/main.py` encodes the decision tree as `pick_engine(hardware, scale, workload)` over `SCENARIOS`.

> [!warning] Technical rigor note — maintenance-mode engines and version-pinned serving facts
> TGI entered maintenance mode on December 11, 2025, yet still appears as a supported engine in the GPTQ/AWQ rows of the quantization table above; treat TGI as legacy and prefer vLLM or SGLang for new deployments. Serving details are version-pinned and drift quickly: block sizes of 16 tokens at vLLM v0.31.0 versus 64 tokens at v0.34.0, and SGLang 1.0.0 defaulting to `UnifiedRadixCache` while the historical class is `RadixCache`. Read constants from your installed version and vendor documentation rather than hard-coding them.

### Managed platforms and inference-platform economics

Managed hyperscaler platforms differ in strategy, not just catalog: AWS Bedrock is a model marketplace with Application Inference Profiles for per-product FinOps attribution; Azure OpenAI is the exclusive OpenAI partnership with Provisioned Throughput Units (PTUs) that buy dedicated capacity; Vertex AI is Gemini-first with Model Garden for third-party models. The lesson notes roughly 50 ms median TTFT with Azure PTUs vs ~75 ms on Bedrock on-demand at the 405B class, and its planning rule is a two-provider minimum for product-critical calls so no single vendor outage or price change is decisive. `phases/17-infrastructure-and-production/01-managed-llm-platforms/code/main.py` models this with `class Platform`, `simulate(tokens_in_per_day, tokens_out_per_day, sla_ttft_ms, use_ptu)`, `break_even_demo()`, and `lock_in_cost()`.

Narrower inference platforms split into custom silicon, GPU platforms, and API-first marketplaces. Pricing shapes differ (per-token vs per-minute vs per-prediction), and per-minute dedicated capacity starts to beat per-token billing above roughly 30% sustained utilization; below that you avoid paying for idle with per-token. `phases/17-infrastructure-and-production/02-inference-platform-economics/code/main.py` implements `class Vendor`, `cost_per_day(...)`, `effective_rate(...)`, `utilization_breakeven()`, and `cold_start_penalty()`.

Edge inference is a bandwidth story, not a compute story. `phases/17-infrastructure-and-production/12-edge-inference/docs/en.md` contrasts mobile DRAM at 50–90 GB/s with datacenter HBM3 at 2–3 TB/s, a 30–50x gap, and explains why a 7B Q4 model (~3.5 GB) has a theoretical decode ceiling near 14–25 tokens/s on mobile DRAM before any runtime inefficiency. Targets and formats split four ways: Apple ANE (Core ML INT4 weights + FP16 activations), Qualcomm Hexagon (QNN INT8/INT4), WebGPU/WebLLM (Q4 MLC), and NVIDIA Jetson (Q4 GGUF or TRT-LLM INT4, with NVFP4/FP8 KV on AGX/Thor). `phases/17-infrastructure-and-production/12-edge-inference/code/main.py` computes the memory-bound ceiling with `ceiling(target, model_gb)` and compares it with observed rates using `efficiency(observed, ceiling_val)`.

> [!question]- Think first: Your team quantizes a 70B model to AWQ INT4 and says "the model is 4 GB now, so it fits anywhere." What are the two accounting errors in that sentence?
> **Solution:** AWQ INT4 reduces 140 GB of BF16 weights to roughly 35 GB (not 4 GB, which is a 7B-class number), and it does not quantize the KV cache or activations. At production concurrency, KV blocks (tens of GB) and activation buffers must be added before deciding whether the model fits an 80 GB card.

## 4. Scaling out: autoscaling, disaggregation, routing, caching, and batch

### GPU autoscaling is three layers, not one

`phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/docs/en.md` separates node provisioning (Karpenter, which provisions GPU nodes in roughly 45–60 s vs 90–120 s for Cluster Autoscaler), gang scheduling and topology (KAI Scheduler, which schedules multi-GPU jobs all-or-nothing and avoids the 7-of-8 partial-allocation trap, plus rack/NVLink awareness and hierarchical queues), and application-level replica scaling. The key trap is that `DCGM_FI_DEV_GPU_UTIL` is a duty-cycle metric: 100% utilization can mean 10 requests or 100, and vLLM pre-allocates KV so memory never triggers scale-down.

Scale replicas on queue depth, KV cache utilization, P99 TTFT, or goodput instead, using NVIDIA Dynamo Planner or llm-d Workload Variant Autoscaler or a custom HPA on those signals. For GPU NodePools, Karpenter's default `WhenEmptyOrUnderutilized` consolidation can evict running GPU jobs; the safe setting for inference is `consolidationPolicy: WhenEmpty` with `consolidateAfter: 1h`. `phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/code/main.py` simulates naive duty-cycle HPA against queue-depth and KAI-gang-scheduled strategies with `class Request`, `make_workload(...)`, `simulate(strategy, reqs)`, and `report(row)`.

### Cold start is a layered budget

A fresh 70B replica can take 3–8 minutes before the first token: node provisioning, image pull, weight load into HBM, and engine init. `phases/17-infrastructure-and-production/10-cold-start-mitigation/docs/en.md` stacks five mitigations: pre-seeded node images/snapshots (Bottlerocket dual-volume on AWS, custom images elsewhere), model streaming (NVIDIA Run:ai Model Streamer, exposed in vLLM, overlapping I/O with setup), GPU memory snapshots (Modal checkpoints, restarting from HBM state), warm pools (`min_workers >= 1`, paying for one idle GPU to avoid the tail), and tiered loading (ServerlessLLM NVMe→DRAM→HBM).

A sixth pattern, live migration, moves input tokens (KB) to a warm replica and recomputes KV rather than shipping GB of KV cache. The warm-pool arithmetic is a direct SLA decision: interactive paths get warm replicas, background batch paths can scale to zero. `phases/17-infrastructure-and-production/10-cold-start-mitigation/code/main.py` models each mitigation as a `Phase`, sums a stack with `total_for_stack(stack)`, reports it with `report_stack(...)`, and computes `warm_pool_break_even(gpu_hourly, cold_seconds, sla_tolerated_drops_per_day)`.

### Disaggregated prefill/decode and KV offloading

Prefill is compute-bound and decode is memory-bandwidth-bound, so splitting them onto separate GPU pools right-sizes both. NVIDIA Dynamo orchestrates vLLM/SGLang/TRT-LLM and transfers KV over NIXL (RDMA/InfiniBand with TCP fallback); llm-d implements prefill/decode/router as Kubernetes Services with per-role HPA.

Short prompts and short outputs do not justify the transfer tax (typically 20–80 ms for a 4K-prompt KV on 70B FP8), and the 2026 SGLang manual demonstrates the operational cost: at SGLang 1.0.0 with `sgl-router` plus `--disaggregation-mode prefill` / `decode` and Mooncake (`--disaggregation-transfer-backend mooncake`, or `mooncake_tcp` without RDMA), the two-L4 split on Qwen3-8B got a steadier stream (P99 ITL 80 vs 114 ms at 64 users) but slower first token (835 vs 167 ms at 8 users) and less output than one card at high load. Do not start with disaggregation; start with one server and data-parallel copies, and split only after measuring that prefill interference hurts your inter-token latency. `phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/code/main.py` compares colocated and disaggregated latency with `ms_colocated(prompt, output)` and `ms_disaggregated(prompt, output, use_rdma=True)`.

KV cache does not have to stay on the GPU. `phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/docs/en.md` describes the vLLM production-stack (router, engines, KV offload, observability, Helm/operator) and the Connector API shipped in vLLM 0.9.0 with an asynchronous offload path in vLLM 0.11.0. Native CPU offload is engine-local; LMCache is a cluster-scale KV server on CPU DRAM plus disk (Ceph/S3) shared across engines. It pays when KV exceeds HBM or when many engines share prefixes, and adds roughly 3–5% overhead when KV fits comfortably. `phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/code/main.py` simulates preemption/re-prefill cost under `simulate(config, reqs)` with `CPU_OFFLOAD_TIME_MS_PER_BLOCK` and `LMCACHE_TIME_MS_PER_BLOCK`.

### Multi-region routing is a cache-locality problem

Round-robin load balancing destroys cached inference: a request that misses its prefix pays full prefill roughly 10x more expensive in TTFT (about 800 ms vs 80 ms on a 2K prompt). The production pattern is a cache-aware router (vLLM Router, llm-d router) that consumes KV-cache allocation/eviction events and routes on prefix-hash match, falling back to least-queue-depth.

Cross-region adds network latency as an explicit term: inter-region RTT is roughly 65 ms US-East↔US-West, 75 ms US↔EU, and 220 ms US↔APAC, so GORGO-style routing minimizes prefill time plus network latency jointly, and data-residency partitions must be enforced before optimizing for cache hits. A memorable DR warning: 32% of LLM DR failures happen because teams backed up weights but forgot tokenizer files, quantization configs, or engine serving configs. `phases/17-infrastructure-and-production/11-multi-region-kv-locality/code/main.py` simulates round-robin, regional cache-aware, and global cache-aware routing with `class Replica`, `make_replicas()`, `make_workload(...)`, `simulate(strategy, reqs)`, and `report(row)`.

### Gateways, model routing, caching, and batch APIs

An AI gateway sits between apps and providers and centralizes provider routing, fallback, retries, rate limits, secret references, observability, and guardrails. The lesson maps 2025–2026 tools to scale: LiteLLM (MIT, 100+ providers, breaks around ~2000 RPS in Kong's benchmark), Portkey (control-plane/guardrails, 20–40 ms overhead, Apache 2.0 since March 2026), Kong AI Gateway (scale benchmark leader, ~5 ms overhead class), and Bifrost/Cloudflare/Vercel for narrower cases. `phases/17-infrastructure-and-production/19-ai-gateways/code/main.py` simulates a three-provider fallback chain with `class Provider`, `PROVIDERS`, `GATEWAY_OVERHEAD`, `call_provider(p, rng)`, and `simulate_fallback(gateway, n, seed)`; a 3% primary error rate becomes ~99.94% with two-provider fallback and ~99.997% with three, at the cost of extra latency on fallback.

Model routing is the cost-reduction primitive: classify, embed, length-check, or cheap-first-cascade requests so easy traffic hits a cheap model and complex traffic hits the frontier model [9]. The lesson reports 20–60% cost reduction at iso-quality in case studies, and warns that the real risk is silent cheap-model drift; gate routes with online quality metrics (user feedback, LLM-judge on a sample, escalation rate, refusals). `phases/17-infrastructure-and-production/16-model-routing/code/main.py` models pre-route, cascade, and ensemble patterns with `class Query`, `cost_of(route, q)`, `quality(route, q)`, and `simulate(pattern, reqs)`.

Application-level caching and batch APIs stack multiplicatively. Prompt caching at the provider (Anthropic explicit `cache_control` with 5-minute or 1-hour TTL write premiums; OpenAI automatic caching for prompts ≥1024 tokens) reuses KV for repeated prefixes; semantic caching at the app layer skips the LLM on embedding-similarity hits. The two failure modes are parallelization (N parallel calls all miss the first cache write and pay N write premiums) and dynamic content inside the prefix (a real 7% → 74% hit-rate jump from moving dynamic text out of the prefix). `phases/17-infrastructure-and-production/14-prompt-semantic-caching/code/main.py` models `class Request`, `class Config`, `make_workload(...)`, and `simulate(reqs, cfg)`. Batch APIs add a flat 50% discount with a 24-hour turnaround, typically 2–6 hours in practice; stacking batch with cached input brings an overnight workload to roughly 10% of synchronous-uncached cost. `phases/17-infrastructure-and-production/15-batch-apis/code/main.py` compares the four lanes with `cost_sync`, `cost_sync_cache`, `cost_batch`, and `cost_batch_cache`; if 24-hour latency is acceptable, batch it.

> [!question]- Think first: A dashboard shows one prefill server and one decode server with plenty of free KV blocks, yet almost every request returns empty text while the benchmark prints high output tokens/s. What two numbers in the benchmark output reveal the failure, and why can a router split cause this?
> **Solution:** Check `Total generated tokens (retokenized)` against `Total generated tokens`, and mean TTFT. In the SGLang manual's 0.5.22 capture, the gateway counted requests as successful even when the Mooncake TCP transfer queue filled and the session failed, so output said 751.85 tok/s while retokenized tokens were 0 and mean TTFT was 0.00 ms. Disaggregation adds transfer failures and timeouts; always verify retokenized output before trusting a disaggregated benchmark.

## 5. Operating in production: observability, rollout, security, compliance, and FinOps

### Observability and sampling

The observability stack splits into development platforms that bundle evals, prompt management, and session replays (LangSmith, Langfuse, Comet Opik) and gateway/telemetry tools that instrument calls (Helicone, SigNoz, OpenLLMetry, Phoenix). The emerging glue is OpenTelemetry GenAI semantic conventions (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`), emitted from every LLM call and routed to both a gateway and an eval platform.

Instrument at the HTTP/SDK layer rather than inside one agent framework so traces stay portable; above a million requests a day, sample by rules (100% errors, 100% high-cost, a small success fraction) and keep aggregates always. `phases/17-infrastructure-and-production/13-llm-observability/docs/en.md` maps the six tools to licensing, pricing, and use cases, and `phases/17-infrastructure-and-production/13-llm-observability/code/main.py` simulates retention strategies with `class Strategy`, `STRATEGIES`, `simulate_day(strategy, traces_per_day)`, and `report(row)`.

### Rollout: shadow, canary, A/B, and load testing

LLM deployments lack unit tests and have noisy signals, so the rollout sequence is shadow mode (duplicate production requests to the candidate and log differences with zero user impact), canary ramp (1% → 10% → 25% → 50% → 75% → 100%) with five gates, and optional A/B testing once stability is confirmed. The five canary gates are latency percentiles, cost per request, error/refusal rate, output-length distribution, and user feedback.

Non-determinism from floating-point non-associativity, batch-size variance, and sampling produces up to 15% run-to-run accuracy variance on identical inputs, so gates must sit above the noise floor, and rollback must be a policy/flag flip plus a pinned model digest (seconds, not hours). `phases/17-infrastructure-and-production/20-shadow-canary-progressive/code/main.py` simulates stages `STAGES = [0.01, 0.10, 0.25, 0.50, 0.75, 1.00]` and gates with `class Regression`, `measure_stage(...)`, `check_gates(metrics)`, and `rollout(name, reg)`.

A/B testing answers "do users care" after evals answer "can the model do the job." Testable axes are prompt wording, model selection, and generation parameters; variance-reduction CUPED, always-valid sequential testing, multiple-comparison corrections (Bonferroni/Benjamini-Hochberg), and sample-ratio-mismatch checks are the standard toolkit. Non-determinism lowers effective sample size, so multiply required sample size by roughly 1.3–1.5x. `phases/17-infrastructure-and-production/21-ab-testing-llm-features/code/main.py` implements `z_statistic(...)`, `fixed_sample_size(p_baseline, lift, alpha, power)`, and `simulate(p_a, p_b, ...)`.

Load testing needs LLM-aware tools because generic testers lie in two ways: the GIL trap (Python tokenization under the GIL inflates reported inter-token latency) and the prompt-uniformity trap (one repeated prompt hits the prefix cache at ~100% and looks far better than real traffic). Use LLMPerf (mean/stddev prompt distribution), GenAI-Perf (NVIDIA reference), LLM-Locust, guidellm, or k6 (streaming-aware, Kubernetes operator) for CI gates, and run four patterns: steady-state, ramp, spike, and soak. `phases/17-infrastructure-and-production/22-load-testing-llm-apis/code/main.py` contrasts `make_uniform_workload(n=500)` with `make_realistic_workload(n=500, seed=7)` through `simulate(reqs, concurrency)`.

### SRE and chaos engineering for LLM systems

AI SRE uses grounded agents (supervisor plus log, metric, and runbook specialists) to do first-pass incident triage before a human opens a dashboard; safe auto-remediation is narrow (restart pod, revert specific deploy, scale within pre-approved bounds) and broad changes stay human-approved. An adversarial evaluation pattern runs two models independently over the same incident and treats agreement as confidence and disagreement as escalation. `phases/17-infrastructure-and-production/23-sre-for-ai/code/main.py` simulates the supervisor with `class AgentHypothesis`, `log_agent(incident)`, `metric_agent(incident)`, `runbook_agent(incident)`, and `supervisor(hypotheses)`.

Chaos engineering inherits five prerequisites (SLI/SLO, observability, automated rollback, runbooks, on-call), four planes (control, target, safety, observability), and mandatory guardrails such as burn-rate abort (>2x expected daily error-budget burn) and suppression windows with trace-ID correlation. LLM-specific experiments include memory/KV-cache preemption storms, network failure between gateway and provider, 100% provider 429s to test fallback, malformed prompts that stall tokenization, and KV eviction storms. `phases/17-infrastructure-and-production/24-chaos-engineering-llm/code/main.py` models guardrail gating with `class Experiment`, `EXPERIMENTS`, and `run_experiment(e)`.

### Security, secrets, audit, and compliance

Security for LLM services covers three vectors and leaves an evidence trail. Centralize credentials in a vault (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, GCP Secret Manager) and let the AI gateway pull secrets at request time via IAM/OIDC roles instead of baking keys into configs; rotate keys within 90 days and scan every commit with TruffleHog/GitGuardian/Gitleaks.

Scrub PII/PHI before the prompt leaves your infrastructure with consistent tokenization so the same value maps to the same placeholder and the model still reasons about relationships, and whitelist egress to only provider and dependency endpoints. Keep an immutable audit log per call with timestamp, user/tenant, prompt and response hashes (not raw prompt), model/version, token counts, cost, and guardrail trips; retention follows the regulation (SOC 2 one year, HIPAA six years). `phases/17-infrastructure-and-production/25-security-secrets-audit/code/main.py` implements `class Scrubber` (`_token_for`, `scrub`), `class AuditEntry`, `hash_short`, and `audit_log_call(entry)`.

Compliance is cross-framework control mapping, not a separate system: one access-control policy can satisfy ISO 27001 A.5.15–5.18, GDPR Art. 32, and HIPAA §164.312(a). The lesson covers SOC 2 Type II (controls operated over 6–12 months), HIPAA BAA, GDPR real-time redaction, PCI-DSS, the EU AI Act timeline (in force August 2024; high-risk obligations August 2026; fines up to €15M/3% for high-risk obligations and €35M/7% for prohibited practices), the Colorado AI Act (effective June 30, 2026), and ISO 42001. `phases/17-infrastructure-and-production/26-compliance-frameworks/code/main.py` is a mapping table in code with `CONTROL_MAP` and `PROFILE_MAP`.

### FinOps, unit economics, and multi-tenant attribution

Traditional tag-and-aggregate FinOps breaks on per-token spend because an API call is a transaction, not a tagged asset. Instrument three dimensions at call time: per-user (`user_id`), per-task (`task_id` + `route`), and per-tenant (`tenant_id`), and break cost into four token layers (prompt, tool, memory, response) so optimization is not blind. The multi-tenant enforcement ladder is rate limit per tenant (429 with `Retry-After`), daily spend cap (1.5–3x contracted ceiling), and a kill switch when spend z-score exceeds 4 relative to baseline. Report cost per resolved query or generated artifact instead of $/M tokens, and stack the levers (cache + batch + route + gateway) where possible. `phases/17-infrastructure-and-production/27-finops-llms/code/main.py` simulates tenants with `class TenantPolicy`, `class TenantState`, `TENANTS`, and `simulate_day(day, verbose)`.

### Demo interfaces and the demo-to-product line

Even a public demo needs a contract: bounded input (type, size, characters), a model call with a latency/cost budget, and output including errors. Validate in order of cost before touching the model, return JSON errors with stable `code`, `message`, `hint`, and `request_id`, stream output over Server-Sent Events, and protect the link with per-client token buckets, a daily usage cap, and optionally an access token.

`phases/17-infrastructure-and-production/29-model-demo-interfaces/code/main.py` is a complete standard-library implementation: `class DemoError`, `error_body(err, request_id)`, `check_body_size(...)`, `parse_json_body(...)`, `validate_text(...)`, `class TokenBucket` with `take(now, cost)`, `class RateLimiter`, `class UsageCap`, `sse_event(...)`, `parse_sse(...)`, `stream_events(...)`, `classify`, `generate`, `predict`, `run_selftest`, and `serve`. Promotion signals (weekly outside users, an uptime target, login/history requests, a real budget line, regulated data) mark when the demo must move to the production stack.

> [!warning] Production trap — dashboard signals that mislead
> A high raw throughput counter can hide both the prompt-uniformity trap (a repeated prompt hit the prefix cache at ~100%) and disaggregation transfer failures where requests are counted successful with zero generated tokens. Gate on retokenized output, non-zero latency samples, cache hit rate, and joint-SLO goodput rather than a single throughput or GPU-utilization graph.

## 6. Repo runbook: run and modify the production labs

Every lesson is runnable with the standard library from the repository root. The following commands reproduce the core serving, metrics, scheduling, caching, and demo behaviors:

```bash
# Serving scheduler: naive vs static vs continuous vs continuous+chunked
python3 phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py

# Speculative decoding: speedup, break-even alpha, P99 tail
python3 phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/code/main.py

# Radix cache and cache-aware vs FCFS scheduling
python3 phases/17-infrastructure-and-production/06-sglang-radixattention/code/main.py

# Goodput under three SLO profiles + GenAI-Perf vs LLMPerf TPOT
python3 phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py

# Quantization memory accounting
python3 phases/17-infrastructure-and-production/09-production-quantization/code/main.py

# Cost stack: sync vs cached vs batch vs batch+cache
python3 phases/17-infrastructure-and-production/15-batch-apis/code/main.py

# Gateway fallback under provider errors
python3 phases/17-infrastructure-and-production/19-ai-gateways/code/main.py

# Demo interface: self-test, then browser server on port 8000
python3 phases/17-infrastructure-and-production/29-model-demo-interfaces/code/main.py
python3 phases/17-infrastructure-and-production/29-model-demo-interfaces/code/main.py --serve
python3 -m unittest discover -s phases/17-infrastructure-and-production/29-model-demo-interfaces/code/tests -v
```

To make behavior change with a clear, measurable signal, edit the constants and inputs in these files:

- Change `CHUNK_SIZE` and `KV_BLOCKS_AVAILABLE` in `phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py` and watch `simulate_continuous` move P99 ITL.
- Vary `SpecPoint.alpha`, `k`, and `verify_overhead` in `phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/code/main.py` and watch `breakeven_alpha` and `simulate_tail`.
- Change `KV_BUDGET_BLOCKS` in `phases/17-infrastructure-and-production/06-sglang-radixattention/code/main.py` and compare `CACHE_AWARE` vs FCFS hit rate.
- Tighten the SLO tuples in `main()` of `phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py` and watch goodput collapse.
- Edit `BUCKET_CAPACITY` and `REFILL_PER_SECOND` in `phases/17-infrastructure-and-production/29-model-demo-interfaces/code/main.py` and re-run the self-test to see the 429 burst behavior.

| File | What it demonstrates | Primary symbols |
| --- | --- | --- |
| `phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py` | Scheduler modes and chunked prefill | `Request`, `simulate_naive`, `simulate_static`, `simulate_continuous` |
| `phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/code/main.py` | Acceptance rate, break-even, tail | `SpecPoint`, `expected_speedup`, `breakeven_alpha`, `simulate_tail` |
| `phases/17-infrastructure-and-production/06-sglang-radixattention/code/main.py` | Radix cache and schedule policy | `RadixCache`, `walk`, `insert`, `_evict_one`, `simulate` |
| `phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py` | TTFT/TPOT/E2E and goodput | `RequestTrace`, `goodput`, `tpot_genaiperf`, `tpot_llmperf` |
| `phases/17-infrastructure-and-production/09-production-quantization/code/main.py` | Weight vs KV memory accounting | `Format`, `memory_breakdown`, `relative_throughput` |
| `phases/17-infrastructure-and-production/15-batch-apis/code/main.py` | Batch and cache stacking | `cost_sync`, `cost_sync_cache`, `cost_batch`, `cost_batch_cache` |
| `phases/17-infrastructure-and-production/19-ai-gateways/code/main.py` | Provider fallback chain | `Provider`, `call_provider`, `simulate_fallback` |
| `phases/17-infrastructure-and-production/29-model-demo-interfaces/code/main.py` | Demo contract, SSE, rate limits | `TokenBucket`, `RateLimiter`, `UsageCap`, `stream_events`, `run_selftest` |

*Table 3: The runnable production labs and their primary symbols. Hardware-level analysis of the same bottleneck lives in [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|AI superchips, OS, Kubernetes, and goodput]].*

## Key takeaways

- Prefill is compute-bound and decode is memory-bandwidth-bound; every serving decision (batching, chunking, prefix caching, speculation, quantization) trades one against queue and tail latency [1][2].
- PagedAttention makes the KV cache a block pool with block tables; fragmentation falls from 60–80% to under 4%, and the KV cache is often tens of GB at production concurrency [5].
- Continuous batching and chunked prefill keep the GPU busy without stalling decode tails; mixed scheduling and chunk size are hardware- and load-dependent trades, as the SGLang manual measurements show.
- Prefix caching (vLLM hash-chained block hashes, SGLang RadixAttention/RadixCache) only pays when prompt component ordering is consistent; the cache-aware scheduler decides whether the hot branch stays resident [6].
- Speculative decoding speedup is $(1 + K\alpha)/(1 + \epsilon)$; measure acceptance rate $\alpha$ on your own traffic first and gate on it because low $\alpha$ worsens P99 ITL [4].
- Quantization choice depends on hardware and engine: GGUF for CPU/edge, AWQ for datacenter GPU, GPTQ for multi-LoRA, FP8 for quality-sensitive workloads, NVFP4 on Blackwell; calibration data must match the domain and KV cache stays separate.
- Prefer goodput under joint TTFT/TPOT/E2E SLOs at P99, measured with LLM-aware tools on realistic prompt distributions; raw throughput and mean latency are misleading [1][2].
- Scaling and operations are layered: Karpenter provisioning, KAI gang scheduling, queue/KV-based replica autoscaling, disaggregation, KV offloading, cache-aware routing, caching, and batching, plus OpenTelemetry observability, shadow→canary→rollout gates, vault-backed secrets with audit logs, compliance mapping, and per-tenant FinOps [7][9].

## Chapter exam

**Pass bar:** score at least 6 of 8 before moving on, and mark any misses against [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]. Answer each question before opening the solution.

### Question 1 — TPOT definitions

In `phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py`, `tpot_llmperf()` and `tpot_genaiperf()` produce different numbers for the same trace. Why, and which is correct?

> [!success]- Show solution
> **Answer:** `tpot_llmperf()` divides `e2e_ms` by `output_tokens`, so it includes TTFT in the per-token average; `tpot_genaiperf()` divides the sum of `decode_ms_per_token` by `output_tokens - 1`, starting at token 2. Neither is wrong; they measure different definitions. The lesson warns that NVIDIA GenAI-Perf excludes TTFT from ITL while LLMPerf includes it, so every published TPOT must name the tool and its definition.
>
> **Why:** Comparing benchmark numbers computed by different tools produces a false regression or improvement; the metric definition is part of the result.

### Question 2 — GPU autoscaling signal

A production vLLM server pins `DCGM_FI_DEV_GPU_UTIL` at 100% but HPA never scales replicas. What is the root cause and what signals should replace the HPA metric?

> [!success]- Show solution
> **Answer:** `DCGM_FI_DEV_GPU_UTIL` is a duty-cycle metric, so 100% means the GPU was busy at sampling time, not that the request queue is large; vLLM also pre-allocates KV memory, so memory never triggers scale-down. Replace it with queue depth (waiting requests), KV-cache block utilization, per-replica P99 TTFT, or goodput, as used by NVIDIA Dynamo Planner and llm-d Workload Variant Autoscaler or a custom HPA.
>
> **Why:** Scaling on the wrong signal cannot react to load; LLM capacity is determined by queueing and KV budget, not duty cycle.

### Question 3 — Mixed-chunk scheduling trade-off

Why does SGLang's `--enable-mixed-chunk` sometimes improve P99 ITL while increasing median TTFT, and when would you leave it off?

> [!success]- Show solution
> **Answer:** Mixed-chunk scheduling puts decode tokens into prefill batches so decode steps do not wait behind a prefill turn, smoothing inter-token gaps. But each new prompt still waits while the prefill batch runs, so first-token latency rises. The SGLang manual measured P99 ITL down 15–19% and median TTFT up 49–74% on GB10 at 1–2 requests/s, and on an L4 that could not keep up prefill it did not reliably help; leave it off when TTFT matters more or when prefill is already the bottleneck.
>
> **Why:** Scheduling flags are trades between TTFT and ITL conditioned on whether prefill keeps up with the workload.

### Question 4 — Speculation at high concurrency

Using `expected_speedup` in `phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/code/main.py`, what happens to speculative decoding as concurrency rises, and why?

> [!success]- Show solution
> **Answer:** `expected_speedup` uses `effective_overhead = verify_overhead * (1 + concurrency / 256)`, so verify cost grows with batch size while the memory-bandwidth idle gap that speculation exploited shrinks; meanwhile acceptance rate on domain traffic can be lower than the training-dataset rate. At high concurrency and low alpha, `breakeven_alpha(k, verify_overhead, concurrency)` climbs and speculation becomes net negative; disable it or train a domain-specific EAGLE-3 head when `alpha` falls below roughly 0.55.
>
> **Why:** Speculation buys idle compute during memory-bound low-batch decode; large batches already amortize weight reads and a rejected draft forces an extra target pass, hurting tail latency [4].

### Question 5 — Engine selection on a mixed fleet

You are choosing an engine for a 12x H100 + 8x MI300X fleet that serves a RAG product with an 8K-token shared prefix. Which engines are viable and why is TensorRT-LLM off the table?

> [!success]- Show solution
> **Answer:** vLLM (with prefix caching and the production stack) and SGLang (RadixAttention + cache-aware scheduling/lpm when measured) are viable on both NVIDIA and AMD/ROCm. TensorRT-LLM is NVIDIA-locked (CUDA/Blackwell-specialized, no AMD support), so it cannot serve the MI300X portion unless you split the tiers by hardware. For prefix-heavy traffic, test SGLang with `--schedule-policy lpm` and measure cache hit rates against vLLM on your own prompts.
>
> **Why:** Engine selection is a function of hardware, scale, and workload; the lesson rules out TRT-LLM for AMD and points prefix-heavy traffic toward SGLang/vLLM with prefix caching [6][7].

### Question 6 — Cache-aware routing across regions

Why does the lesson say "round-robin load balancing is actively harmful for cached LLM inference," and what must the router consider across regions?

> [!success]- Show solution
> **Answer:** A cache hit on the replica holding the prompt prefix costs about 80 ms TTFT for a 2K prompt, while a miss pays full prefill around 800 ms; round-robin sends cache hits to the wrong replica. A cache-aware router consumes KV allocation/eviction events and routes on prefix-hash match, falling back to queue depth. Across regions it must also include inter-region RTT (about 75 ms US–EU, 220 ms US–APAC) in the optimization and enforce data-residency partitions before optimizing for hit rate.
>
> **Why:** LLM inference is stateful through the KV cache, so routing blind destroys the locality that makes capacity scale; network latency and residency can erase the prefill savings.

### Question 7 — Goodput versus reported throughput

A high-throughput batch endpoint reports 751 tok/s but a goodput dashboard says 0% good requests. What are the most likely two measurement failures, and how do you confirm them?

> [!success]- Show solution
> **Answer:** First, the throughput may come from uniform prompts hitting the prefix cache nearly 100% (the prompt-uniformity trap), inflating apparent throughput relative to real traffic. Second, the endpoint may be counting failed or empty responses as successful (as in the disaggregation incident where retokenized tokens were 0 and mean TTFT was 0.00 ms). Confirm by inspecting the actual prompt distribution, checking retokenized output versus generated tokens, and validating that E2E/TPOT samples are non-zero before trusting the counters.
>
> **Why:** No stream of empty successes can satisfy a joint TTFT/TPOT/E2E SLO; goodput computed from real traces exposes both fake throughput and disaggregation failures [5].

### Question 8 — Cost levers for a nightly job

You want to reduce a 50,000-document nightly extraction job's cost without changing the model or accuracy target. Outline the levers in order and the expected stacked effect.

> [!success]- Show solution
> **Answer:** Triage the job to the batch lane (50% discount, 24h turnaround, typically 2–6h P50); enable provider prompt caching on the shared system prompt (roughly 10x cheaper cached input); if the same prompt structure repeats and quality permits, route any simple subset to a cheaper model only after adding an online quality gate [9]; verify by comparing `cost_sync`, `cost_sync_cache`, `cost_batch`, and `cost_batch_cache` in `phases/17-infrastructure-and-production/15-batch-apis/code/main.py`. Batch plus cache typically lands around 10% of synchronous-uncached cost.
>
> **Why:** Batch and caching act on different parts of the bill (rate and input read price) and stack; routing helps only when verified quality is preserved online.

## Build and experiment task

Goal: turn the toy scheduler and goodput simulator into a small experiment that shows how one serving knob moves latency and SLO compliance on the same workload.

1. Run `python3 phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py` and record the `CONTINUOUS + CHUNKED` row's throughput, mean TTFT, and P99 ITL. Explain how it differs from `NAIVE` and `STATIC`.
2. Copy `phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py` to a scratch file and make two variants: one with `CHUNK_SIZE = 1024` and one with `KV_BLOCKS_AVAILABLE = 900`. Run each; record the change in P99 ITL and throughput. Explain which experiment causes queuing and which changes prefill granularity.
3. Run `python3 phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py`. Note the three SLO profiles and the goodput percentages. Then modify the `slos` list to add a profile `TTFT<600 TPOT<20 E2E<2500` and identify the percentage where the system transitions from "DEGRADED" to "SHIPPABLE".
4. Run `python3 phases/17-infrastructure-and-production/06-sglang-radixattention/code/main.py` and compare `FCFS` with `CACHE_AWARE` on the shared-prefix workload; then re-run on the scrambled workload and report why the gain collapses.
5. Run the demo self-test and unit tests:

   ```bash
   python3 phases/17-infrastructure-and-production/29-model-demo-interfaces/code/main.py
   python3 -m unittest discover -s phases/17-infrastructure-and-production/29-model-demo-interfaces/code/tests -v
   ```

6. With the server running via `--serve`, reproduce the burst check from the lesson: send seven requests quickly to `/api/predict`, confirm five return 200 and the later ones return 429 with a `Retry-After` header, then send an empty `text` and verify the JSON error includes `code`, `message`, `hint`, and `request_id`.

Verification criteria: you report before/after throughput, mean TTFT, and P99 ITL for both simulator variants; you report goodput percentages for at least four SLO profiles and one sentence explaining why goodput falls when the SLO tightens; you can state the hit-rate difference between FCFS and `CACHE_AWARE` and why the scrambled workload removes it; and the demo self-test reports all checks passed while the request burst shows the expected 200/429 pattern and structured error body.

## References

[1] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. — Primary book on AI serving performance, hardware bottlenecks, and production optimization.
[2] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Production inference, caching, routing, and evaluation architecture.
[3] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — IO-aware exact attention underlying fast prefill.
[4] Yaniv Leviathan, Matan Kalman, Yossi Matias (2022). *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. https://arxiv.org/abs/2211.17192 — Lossless speculative decoding and acceptance analysis.
[5] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — Paged KV-cache memory management and continuous batching.
[6] Lianmin Zheng, Liangsheng Yin, Zhiqiang Xie et al. (2023). *SGLang: Efficient Execution of Structured Language Model Programs.* arXiv:2312.07104. https://arxiv.org/abs/2312.07104 — RadixAttention prefix caching and structured LLM execution.
[7] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — Block-wise quantization and memory-efficient LLM workloads.
[8] Dan Hendrycks, Collin Burns, Saurav Kadavath et al. (2021). *Measuring Mathematical Problem Solving With the MATH Dataset.* arXiv:2103.03874. https://arxiv.org/abs/2103.03874 — MATH benchmark used to measure reasoning degradation under aggressive quantization.
[9] Isaac Ong, Amjad Almahairi, Vincent Wu et al. (2024). *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — Learned model routing for cost-quality trade-offs.
[10] Joshua Ainslie, James Lee-Thorp, Michiel de Jong et al. (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — Grouped-query attention reducing KV-cache memory.

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance|02 — AI safety, alignment, and governance]]
