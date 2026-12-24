---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 1–20 and Appendix A."
  - "Williams, S., Waterman, A., Patterson, D. (2009). Roofline: An Insightful Visual Performance Model for Multicore Architectures. Communications of the ACM 52(4), 65–76."
  - "Dao, T., Fu, D. Y., Ermon, S., et al. (2022). FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. arXiv:2205.14135."
  - "Dao, T. (2023). FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning. arXiv:2307.08691."
  - "Rajbhandari, S., Rasley, J., Ruwase, O., et al. (2019). ZeRO: Memory Optimizations Toward Training Trillion Parameter Models. arXiv:1910.02054."
  - "Zhao, Y., Gu, A., Varma, R., et al. (2023). PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel. arXiv:2304.11277."
  - "Shoeybi, M., Patwary, M., Puri, R., et al. (2019). Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism. arXiv:1909.08053."
  - "Liu, H., Zaharia, M., Abbeel, P. (2023). Ring Attention with Blockwise Transformers for Near-Infinite Context. arXiv:2310.01889."
  - "DeepSeek-AI, Liu, A., Feng, B., et al. (2024). DeepSeek-V3 Technical Report. arXiv:2412.19437."
  - "Zhong, Y., Liu, S., Chen, J., et al. (2024). DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving. arXiv:2401.09670."
  - "Kwon, W., Li, Z., Zhuang, S., et al. (2023). Efficient Memory Management for Large Language Model Serving with PagedAttention. arXiv:2309.06180."
  - "Zheng, L., Yin, L., Xie, Z., et al. (2023). SGLang: Efficient Execution of Structured Language Model Programs. arXiv:2312.07104."
  - "Leviathan, Y., Kalman, M., Matias, Y. (2022). Fast Inference from Transformers via Speculative Decoding. arXiv:2211.17192."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|01 — AI superchips, OS, Kubernetes, and goodput]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO|02 — Distributed networking, NCCL, RDMA, and storage I/O]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns|01 — GPU architecture, CUDA, Roofline, and memory patterns]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/03_Intra_Kernel_Pipelining_Warp_Specialization_And_CUDA_Graphs|03 — Intra-kernel pipelining, warp specialization, and CUDA Graphs]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP|04 — Distributed training, 3D/5D parallelism, and FSDP]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/02_Dynamic_Inference_MoE_Routing_AI_Kernels_And_Production_Checklist|02 — Dynamic inference, MoE routing, AI kernels, and production checklist]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - study-plan
created: 2026-12-24
updated: 2026-12-24
---

# 00 — AI systems performance engineering study plan (10 days)

> Up: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI systems performance engineering — course index]] · Start: [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|01 — AI superchips, OS, Kubernetes, and goodput]]

**In one sentence:** This plan condenses Fregly's *AI Systems Performance Engineering* into ten daily skills — goodput, interconnect topology, Roofline arithmetic intensity, memory coalescing, kernel fusion and compilation, intra-kernel pipelining and CUDA Graphs, 3D/5D distributed training and FSDP, disaggregated serving, runtime-adaptive MoE inference, and a layered diagnostic checklist — each anchored in a quantitative calculation, a runnable profiler or PyTorch lab, and a closed-book pass standard.

**If you remember only one thing:** Every day ends with a measured number and the hardware ceiling that explains it; if you cannot state which ceiling binds and compute the gap, the day is not finished.

## How to use this plan

- Complete one day per session in order; attempt the try-it-first cold drill with notes and AI closed before reading the linked chapter note.
- After the cold drill, read the chapter note and run its Python, PyTorch, or CUDA/Triton snippet; record the exact profiler metric or output as evidence.
- Use one Topic AI tutor prompt per day for feedback or quizzing, and finish only when you pass the Solo pass check with notes and AI closed.
- For every failed Solo pass check, repeat the cold drill at the start of the next session before moving on.
- Log the date and confidence in the tracker, then schedule the D+1, D+3, D+7, and D+16 reviews.

## Setup checklist

- Python 3.11 or newer: `python3 --version` must print 3.11+.
- Create an isolated environment: `python3 -m venv .venv && source .venv/bin/activate`.
- Install core libraries: `pip install "torch>=2.2" numpy matplotlib triton` (Triton ships with CUDA PyTorch builds; CPU-only installations still run the Roofline, parallelism, and scheduler exercises).
- Verify PyTorch and CUDA availability: `python3 -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.version.cuda)"`.
- Verify the PyTorch profiler works on CPU: `python3 -c "import torch; from torch.profiler import profile; x=torch.randn(512,512); [x@x for _ in range(3)]; print('profiler ok')"`.
- Optional GPU lab (required only for CUDA/Triton kernels): an NVIDIA GPU with CUDA 12.x drivers; check `nvidia-smi` shows the GPU and its HBM capacity, `nvcc --version` prints the compiler version, and `nvidia-smi topo -m` prints the GPU interconnect matrix.
- Install profilers if you have a GPU: Nsight Systems (`nsys`) and Nsight Compute (`ncu`); on CPU-only machines, substitute `torch.profiler` and the analytic Roofline/parallelism calculators from the chapter notes.
- Confirm `torch.compile` runs: `python3 -c "import torch; f=torch.compile(lambda x: x.sin()+x); print(f(torch.randn(8)).shape)"`.
- Keep every lab script in a local `aisys_labs/` folder and seed random number generators (`torch.manual_seed(0)`, `np.random.default_rng(0)`) so measurements and numerical checks are reproducible.
- Record hardware facts once in `aisys_labs/machine.txt`: GPU model, SM count, HBM bandwidth, shared-memory per SM, L2 size, and interconnect (`nvidia-smi -q`, `nvidia-smi topo -m`). All Roofline caps use these measured values, not marketing headlines.
- Optional cloud GPU: set a hard spending cap; all mandatory analytic checks run on CPU, and only the optional kernel profiling labs need a GPU.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Compute goodput and explain why raw FLOPS mislead; map superchip and rack topology | [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput\|01 — AI superchips, OS, Kubernetes, and goodput]] | A training run reaches 65% of peak TFLOPS but fails 35% of restart checkpoints and wastes 2 hours per day waiting on data loading. Compute the goodput fraction relative to a perfect run and list which bottlenecks reduce it. Then draw the bandwidth hierarchy from NVLink-C2C (900 GB/s) through HBM3e (8 TB/s) and PCIe Gen5 (64 GB/s per direction) and rank them. | You define goodput as SLO-meeting or useful completed work per unit time, quantify losses from failures, stalls, and checkpointing, distinguish raw FLOPS from goodput, and correctly order HBM3e > NVLink-C2C > PCIe Gen5. |
| Day 2 | Quantify collective communication and storage I/O bottlenecks; compare NCCL ring and tree | [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO\|02 — Distributed networking, NCCL, RDMA, and storage I/O]] | Eight GPUs each hold a 1 GB gradient tensor. For a ring all-reduce, write the per-GPU send volume; for NVLink at 450 GB/s per GPU and InfiniBand at 50 GB/s per GPU, compute the transfer time for each. Then compute how long 1 TB of checkpoint state takes at 50 GB/s versus 7 GB/s per node over 8 nodes with GPUDirect Storage. | You derive ring all-reduce traffic per GPU as $2(N-1)/N \cdot S \approx 2S$, contrast latency-optimized tree and bandwidth-optimized ring, explain GPUDirect RDMA and GDS removing host bounce buffers, and state why storage bandwidth caps checkpoint frequency and goodput. |
| Day 3 | Apply the Roofline model to classify a kernel and compute arithmetic intensity | [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns\|01 — GPU architecture, CUDA, Roofline, and memory patterns]] | A GPU has 60 TFLOP/s FP32 peak and 2.5 TB/s HBM bandwidth. Compute the Roofline ridge point. A kernel performs 100 GFLOP and reads 200 GB from HBM: compute its arithmetic intensity, classify it as compute- or memory-bound, and compute the maximum achievable TFLOP/s and runtime. | You compute the ridge point $\pi_{\text{peak}}/\beta = 24$ FLOP/byte, arithmetic intensity $0.5$ FLOP/byte, classify memory-bound, compute achievable throughput $0.5 \times 2.5 = 1.25$ TFLOP/s, and runtime $100/1.25 = 80$ s (versus 1.67 s at peak). |
| Day 4 | Diagnose coalescing, shared-memory bank conflicts, occupancy, and stalls | [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns\|01 — GPU architecture, CUDA, Roofline, and memory patterns]] | A warp of 32 threads loads 32 consecutive `float` values starting at a 32-byte-aligned offset; compute sectors fetched and memory efficiency. Then change the stride to 32 floats and recompute. For a shared-memory tile of 32×32 floats accessed column-wise, identify the bank conflict degree and give the padding fix. | You compute 4 sectors (128 bytes) for coalesced aligned access, 32 sectors for stride-32 scatter, memory efficiency ratios, a 32-way bank conflict on column access, and the $32\times33$ padding fix; you map Nsight Compute metrics (achieved occupancy, sectors/request, warp stall reasons) to fixes. |
| Day 5 | Measure fusion, mixed precision, and compiler graph breaks in PyTorch | [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism\|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]] | Compare eager PyTorch `y = torch.softmax(x, -1) * 2 + 1` with an explicitly fused kernel or `torch.compile`: count kernel launches and bytes moved between HBM. Write a 5-line Python function with a `print` or `.item()` inside a loop and predict where TorchDynamo inserts a graph break. Compute the 2× memory saving of BF16 versus FP32 and the arithmetic-intensity gain of fusing two elementwise passes. | You count three eager kernels writing intermediate tensors, explain how fusion removes intermediate HBM writes, predict graph breaks around Python side effects, explain Tensor Core shapes and BF16/FP8 mantissa trade-offs, and explain `torch.compile` stages (Dynamo capture, AOTAutograd, Inductor codegen). |
| Day 6 | Design intra-kernel pipelines, warp specialization, clusters, and CUDA Graphs | [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/03_Intra_Kernel_Pipelining_Warp_Specialization_And_CUDA_Graphs\|03 — Intra-kernel pipelining, warp specialization, and CUDA Graphs]] | A tiled kernel's stages take load 12 µs, compute 4 µs, store 3 µs. Compute serial vs pipelined time per tile and ideal speedup. Then a decode loop launches 60 kernels of 5 µs each with 2 µs host launch overhead and queue depth 100; estimate tokens/s with and without a CUDA Graph. | You compute $19$ µs serial versus $12$ µs steady-state (1.58×), explain why three-role warp specialization improves on double buffering (dedicated loader/compute/storer warps, mbarrier handoffs, simultaneous TMA/Tensor Core utilization), describe cluster DSMEM and TMA multicast, compute graph host-overhead savings, and state CUDA Graph capture requirements (static addresses, warm-up, per-batch bucketing). |
| Day 7 | Size ZeRO/FSDP, tensor, pipeline, context, and expert parallelism | [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP\|04 — Distributed training, 3D/5D parallelism, and FSDP]] | A 7B-parameter model trains in mixed-precision Adam on 8 GPUs. Compute per-GPU state for DDP, ZeRO-1, ZeRO-2, and ZeRO-3/FSDP. Then compute the bubble fraction for a 4-stage pipeline with 16 micro-batches, and per-rank TP all-reduce volume per layer for $T=8$, $B=4$, $S=4096$, $h=8192$, BF16. | You compute $16$ B/param → $112$ GB total, ZeRO-1 $5.5\times7=38.5$ GB, ZeRO-2 $3.75\times7=26.25$ GB, ZeRO-3 $2\times7=14$ GB per GPU; bubble $3/19\approx15.8\%$; TP activation tensor $\approx268$ MB and four per-layer collectives $\approx1.9$ GB per rank; you explain Ring Attention CP and DeepSeek-V3 MoE top-9 routing with DualPipe overlap. |
| Day 8 | Design a disaggregated prefill-decode serving plan with KV-cache management and SLO checks | [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization\|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]] | A prompt of 4,096 tokens arrives to an engine with TTFT SLO 500 ms and TPOT SLO 20 ms. Explain why co-locating prefill and decode causes interference, compute KV-cache bytes per token for a 32-layer, 32-head model with head dim 128 in FP16, and size KV budget for 128 concurrent 4K-token sequences. Then estimate the acceptance speedup of speculative decoding with $\gamma=4$ and acceptance rate $\alpha=0.8$. | You compute KV bytes per token $2 \times 32 \times 32 \times 128 \times 2 = 524{,}288$ B, total budget $128 \times 4096 \times 512\text{ KiB} = 256$ GiB, explain PagedAttention block tables and RadixAttention prefix reuse, FlashMLA arithmetic-intensity gain, DistServe's 7.4× goodput result under SLOs, and speculative expected tokens per verification step $\frac{1-\alpha^{\gamma+1}}{1-\alpha}=2.69$, with admission control rejecting overload to protect SLOs. |
| Day 9 | Tune dynamic inference: chunked prefill, adaptive parallelism, precision, MoE placement, and checklist | [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/02_Dynamic_Inference_MoE_Routing_AI_Kernels_And_Production_Checklist\|02 — Dynamic inference, MoE routing, AI kernels, and production checklist]] | A 12,000-token prompt arrives with TTFT SLO 800 ms; prefill costs 0.06 ms/token and decode steps cost 12 ms. Compare monolithic prefill against 2,000-token chunks with one decode step after each. Then an NVL72 rack shows GPU 17 NVLink ingress at 98% while others sit at 40%, with 3 of 256 experts receiving 28% of tokens: diagnose and give three ordered mitigations. | You compute monolithic 720 ms prefill blocking all decode vs six chunks giving ~792 ms TTFT and ~132 ms worst decode gap, explain pre-sharded TP/PP pools and adaptive chunk sizing (50–100 ms target), hysteresis-based dynamic precision and KV compression/offload, many-to-one NVSwitch congestion and wave scheduling/placement, MoE expert rebalancing/regrouping, and the four gates for AI-generated kernels (correctness, numerics, profiling, provenance). |
| Day 10 | Capstone: run the layered diagnostic checklist on an end-to-end scenario and debug with traces | All eight chapters plus Appendix A checklist in [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/02_Dynamic_Inference_MoE_Routing_AI_Kernels_And_Production_Checklist\|Theme 3 Ch. 02]] | You inherit a training-plus-serving cluster: a 70B dense model trains with DDP and OOMs, then is served in a single TP=8 pool whose TTFT spikes on long prompts and whose NVLink link hits 98% when MoE routing is enabled. Walk hardware/OS/networking/kernels/distributed/serving layers, propose a configuration (ZeRO/FSDP degree, TP/PP/CP/EP placement, chunked prefill, CUDA Graphs, admission control), and compute the memory and bandwidth justification for each change. | You produce a layer-by-layer diagnostic table with one metric and one fix per affected layer, show the 16 B/param arithmetic justifying FSDP, show TP confined to NVLink and PP bubble math, justify chunked-prefill sizing and SLO-based admission, identify a reporting/observability gap, and pass at least 6 of 7 questions from each chapter's exam without notes or AI. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for AI Systems Performance Engineering (Chris Fregly, O'Reilly 2025). Use only the chapter notes I paste from Learning/AI/01_Courses/AI_Systems_Performance_Engineering and the verified papers they cite. Ask which day of the ten-day study plan I am working on. Then ask one question at a time, wait for my attempt, and give only the smallest hint that moves me forward. Never give the answer or a worked solution. Confirm a step only after I state it correctly and cite the note section or equation that supports it.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict reviewer of AI systems performance analyses, CUDA/Triton kernels, and PyTorch code. Use only the AI Systems Performance Engineering notes I paste and the verified papers they cite. I will paste a calculation, profiler interpretation, roofline classification, or code snippet — goodput math, NCCL traffic, arithmetic intensity, coalescing, bank conflicts, occupancy, fusion, torch.compile graph breaks, intra-kernel pipelines, warp specialization, DSMEM clusters, CUDA Graphs, ZeRO/FSDP, TP/PP/CP/EP, KV-cache sizing, chunked prefill, MoE expert placement, dynamic precision, or prefill-decode scheduling. Do not rewrite it and do not produce a corrected version. Point to the single most important error, explain why it breaks the model or the measurement, and ask one guiding question. Cite the supporting note equation. Wait for my revision and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on AI Systems Performance Engineering. Use only the supplied Learning/AI/01_Courses/AI_Systems_Performance_Engineering chapter notes and verified references. Ask one question at a time, mixing formal definitions, derivations, numerical calculations, and failure-mode scenarios: goodput versus FLOPS, NVLink/NVSwitch topology, NUMA and topology-aware Kubernetes scheduling, GPUDirect RDMA and GDS, NCCL ring versus tree, 3FS and checkpointing, Roofline ridge point, arithmetic intensity, coalescing, shared-memory tiling and bank conflicts, warp shuffle, TMA, Nsight Compute stalls, kernel fusion, Tensor Cores and FP8/BF16, FlashAttention, torch.compile graph breaks, Triton kernels, CUDA Pipeline API double buffering, warp specialization, cooperative groups, thread block clusters and DSMEM, TMA multicast, persistent kernels, CUDA streams/events, stream-ordered allocation, CUDA Graphs, mixed-precision memory accounting, DDP, ZeRO-1/2/3, PyTorch FSDP sharding strategies, Megatron TP, 1F1B PP bubbles, Ring Attention CP, DeepSeek-V3 MoE and DualPipe, disaggregated prefill-decode, DistServe, KV cache pools, FlashMLA, PagedAttention, RadixAttention, speculative decoding, adaptive parallelism, chunked prefill, dynamic precision and KV compression, congestion-aware scheduling, MoE expert rebalancing, AI-assisted kernel generation, and the layered diagnostic checklist. Do not reveal the answer until I reply; then score, cite the note section, and resurface misses two questions later. Start with question 1.
```

### 4. Teach-back (curious 12-year-old)

```text
You are a curious 12-year-old. I will explain one AI systems idea — for example why a GPU waits on memory instead of computing, what a Roofline tells us, why reading 32 neighboring numbers at once is faster, why two GPUs gossip gradients twice per round, why fusing two operations saves energy and time, why a chatbot separates reading the question from writing the answer, why a baker preps the next tray while the oven bakes, why a group of cooks tear a giant cookbook into pages, or why a highway operator changes lane rules slowly to avoid traffic flapping. Use only the chapter notes I paste. Interrupt with "why?" whenever I hand-wave or use a term I have not explained, and ask for a concrete numerical example. Do not fill gaps yourself; make me explain them. At the end, list the three weakest points in my explanation with the note section covering each.
```

### 5. Spaced-repetition cards (D+1 / D+3 / D+7 / D+16)

```text
Turn the AI Systems Performance Engineering chapter note I paste into 12 review cards using only that note and its cited verified papers. Output four blocks: D+1 with 5 cards on core definitions and equations, D+3 with 4 cards on derivations or numerical calculations, D+7 with 2 cards on implementation traps or failure modes, and D+16 with 1 synthesis card that combines two chapters. Put a one-sentence answer and the exact note section on the back of every card. Add nothing outside the supplied notes.
```

### 6. High-stakes role-play

**Persona 1 — Hardware Architect challenging a cluster topology proposal**

- Scenario: I propose training a 70B model across 64 GPUs connected in an arbitrary Kubernetes node layout without checking NVLink domains or NUMA affinity; the architect shows all-reduce throughput collapsing.
- Pressure source: infrastructure procurement sign-off.
- Scoring dimensions: `topology awareness`, `collective algorithm choice`, `quantitative bandwidth evidence`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Hardware Architect reviewing my cluster topology plan for a 70B-parameter distributed training job. Use only the AI Systems Performance Engineering notes I paste and the verified papers they cite, and cite the source for every objection. Challenge my placement across NVLink domains, NUMA nodes, PCIe switches, and InfiniBand rails; my NCCL ring versus tree choice; and my lack of measured bandwidth evidence. Ask one pointed question at a time, no hints. Score me 0-2 on topology awareness, collective algorithm choice, and quantitative bandwidth evidence. End each round with exactly one fix rule.
```

**Persona 2 — GPU Performance Engineer reviewing a kernel profile**

- Scenario: my elementwise-plus-reduction kernel reaches only 35% of HBM bandwidth and 12% occupancy, I propose simply increasing the block size, and I have not checked whether intra-kernel pipelining or a CUDA Graph would help.
- Pressure source: performance regression review before a model training deadline.
- Scoring dimensions: `Roofline and arithmetic intensity`, `memory access and occupancy diagnosis`, `pipeline and launch-overhead evidence`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a GPU Performance Engineer reviewing my CUDA/Triton kernel profile and my proposed fix of increasing the block size. Use only the AI Systems Performance Engineering notes I paste and the verified papers they cite, and cite the source for every finding. Challenge my measured arithmetic intensity, whether the kernel is memory- or compute-bound, coalescing and sector counts, shared-memory bank conflicts, register pressure limiting occupancy, warp stall reasons, whether a double-buffered or warp-specialized pipeline or CUDA Graph should replace micro-tuning, and whether fusion should replace micro-tuning. Present one finding per turn, no hints. Score me 0-2 on Roofline and arithmetic intensity, memory access and occupancy diagnosis, and pipeline and launch-overhead evidence. End each round with exactly one fix rule.
```

**Persona 3 — Inference Platform Lead reviewing an SLO breach after disaggregation**

- Scenario: after splitting prefill and decode onto separate pools, TTFT is excellent during the morning but TPOT p99 doubles during long-prompt bursts; I propose adding more decode GPUs.
- Pressure source: production SLA escalation for a customer-facing assistant.
- Scoring dimensions: `prefill-decode interference accounting`, `KV cache and transfer budget`, `admission control and routing`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are an Inference Platform Lead reviewing my diagnosis of a TPOT p99 regression after disaggregating prefill and decode. Use only the AI Systems Performance Engineering notes I paste and the verified papers they cite, and cite the source for every objection. Challenge my KV-cache memory accounting, block-table and prefix-reuse assumptions, KV transfer bandwidth and overlap, chunked-prefill scheduling, decode batching and admission control, speculative decoding acceptance assumptions, dynamic precision confidence assumptions, and MoE routing imbalance. Ask one question at a time, no hints. Score me 0-2 on prefill-decode interference accounting, KV cache and transfer budget, and admission control and routing. End each round with exactly one fix rule.
```

**Persona 4 — Distributed Training Engineer reviewing a 5D parallelism blueprint**

- Scenario: for a 405B-parameter model I propose pure FSDP across 128 GPUs across nodes, ignoring that one transformer block exceeds GPU memory, that pipeline bubbles may grow, and that Ring Attention may be needed for 128K contexts; the engineer challenges my memory and communication arithmetic.
- Pressure source: principal-engineer design review for a multi-million-dollar training budget.
- Scoring dimensions: `per-rank memory accounting`, `parallelism factorization and topology`, `collective overlap and bubble math`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are a Distributed Training Engineer reviewing my 5D parallelism blueprint for a 405B-parameter model. Use only the AI Systems Performance Engineering notes I paste and the verified papers they cite, and cite the source for every objection. Challenge my per-rank 16-bytes-per-parameter arithmetic, FSDP wrapping and all-gather peak memory, Megatron tensor-parallel placement across NVLink versus InfiniBand, 1F1B pipeline bubble fraction, Ring Attention context-parallel KV memory and transfer volume, MoE expert parallelism and hotspot placement, and whether my optimizer/precision assumptions are stated. Ask one question at a time, no hints. Score me 0-2 on per-rank memory accounting, parallelism factorization and topology, and collective overlap and bubble math. End each round with exactly one fix rule.
```

**Persona 5 — AI Kernel Review Board auditing an AI-generated CUDA kernel**

- Scenario: I propose shipping an AI-generated attention kernel that is 1.6× faster on one 4096-token shape, with 96% pass rate on a complex benchmark suite, without shape-complete tests or profiling.
- Pressure source: production release gate for a latency-critical serving fleet.
- Scoring dimensions: `correctness and numerical gate`, `profiling evidence across shapes`, `provenance and rollback`.
- Fix rule: the round ends with exactly one required fix for my next attempt.

```text
You are an AI Kernel Review Board member auditing my proposal to ship an AI-generated CUDA/Triton attention kernel. Use only the AI Systems Performance Engineering notes I paste and the verified papers they cite, and cite the source for every finding. Challenge my correctness suite across sequence lengths, head dimensions, masks, and tail tiles; my numerical stability and dtype tolerances; whether the 1.6× result is measured on representative shapes with Nsight Compute and not from skipped work; the risks from the AlphaTensor, DeepSeek-R1/CUDA Ninjas, and RL-tuned Triton case studies; and my rollback, provenance, and reward-hacking defenses. Ask one question at a time, no hints. Score me 0-2 on correctness and numerical gate, profiling evidence across shapes, and provenance and rollback. End each round with exactly one fix rule.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — Goodput and superchip topology | | | | | | | |
| [ ] | Day 2 — Collectives, RDMA, and storage I/O | | | | | | | |
| [ ] | Day 3 — Roofline and arithmetic intensity | | | | | | | |
| [ ] | Day 4 — Coalescing, bank conflicts, occupancy | | | | | | | |
| [ ] | Day 5 — Fusion, mixed precision, torch.compile | | | | | | | |
| [ ] | Day 6 — Intra-kernel pipelines, warp specialization, CUDA Graphs | | | | | | | |
| [ ] | Day 7 — Distributed training, ZeRO/FSDP, 3D/5D parallelism | | | | | | | |
| [ ] | Day 8 — Disaggregated serving and KV cache | | | | | | | |
| [ ] | Day 9 — Dynamic inference, MoE routing, checklist | | | | | | | |
| [ ] | Day 10 — Capstone diagnostic pass | | | | | | | |

**Solo pass rule:** A day is passed only when you reproduce the cold-drill calculation and the lab output with notes and AI closed; a failed pass repeats the drill before the next day.

**Public-safety reminder:** This course is published publicly; never add private infrastructure details, internal names, hostnames, or local file paths to these notes or to any lab artifact you share.

## Next step

Start with [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|01 — AI superchips, OS, Kubernetes, and goodput]].
