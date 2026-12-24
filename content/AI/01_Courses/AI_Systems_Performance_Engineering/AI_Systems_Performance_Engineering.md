---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Fregly, C. (2025). AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI. O'Reilly Media, chapters 1–20 and Appendix A."
  - "Williams, S., Waterman, A., Patterson, D. (2009). Roofline: An Insightful Visual Performance Model for Multicore Architectures. Communications of the ACM 52(4), 65–76. DOI: 10.1145/1498765.1498785."
  - "Dao, T., Fu, D. Y., Ermon, S., et al. (2022). FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. arXiv:2205.14135."
  - "Dao, T. (2023). FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning. arXiv:2307.08691."
  - "Rajbhandari, S., Rasley, J., Ruwase, O., et al. (2019). ZeRO: Memory Optimizations Toward Training Trillion Parameter Models. arXiv:1910.02054."
  - "Shoeybi, M., Patwary, M., Puri, R., et al. (2019). Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism. arXiv:1909.08053."
  - "DeepSeek-AI, Liu, A., Feng, B., et al. (2024). DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model. arXiv:2405.04434."
  - "DeepSeek-AI, Liu, A., Feng, B., et al. (2024). DeepSeek-V3 Technical Report. arXiv:2412.19437."
  - "Kwon, W., Li, Z., Zhuang, S., et al. (2023). Efficient Memory Management for Large Language Model Serving with PagedAttention. arXiv:2309.06180."
  - "Zheng, L., Yin, L., Xie, Z., et al. (2023). SGLang: Efficient Execution of Structured Language Model Programs. arXiv:2312.07104."
  - "Leviathan, Y., Kalman, M., Matias, Y. (2022). Fast Inference from Transformers via Speculative Decoding. arXiv:2211.17192."
  - "Zhong, Y., Liu, S., Chen, J., et al. (2024). DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving. arXiv:2401.09670."
  - "Zhao, Y., Gu, A., Varma, R., et al. (2023). PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel. arXiv:2304.11277."
  - "Liu, H., Zaharia, M., Abbeel, P. (2023). Ring Attention with Blockwise Transformers for Near-Infinite Context. arXiv:2310.01889."
  - "DeepSeek-AI, Daya Guo, Dejian Yang, et al. (2025). DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning. arXiv:2501.12948."
related:
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|01 — AI superchips, OS, Kubernetes, and goodput]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO|02 — Distributed networking, NCCL, RDMA, and storage I/O]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns|01 — GPU architecture, CUDA, Roofline, and memory patterns]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/03_Intra_Kernel_Pipelining_Warp_Specialization_And_CUDA_Graphs|03 — Intra-kernel pipelining, warp specialization, and CUDA Graphs]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP|04 — Distributed training, 3D/5D parallelism, and FSDP]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/02_Dynamic_Inference_MoE_Routing_AI_Kernels_And_Production_Checklist|02 — Dynamic inference, MoE routing, AI kernels, and production checklist]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Distributed_Training_3D_Parallelism_And_ZeRO_FSDP|Distributed training, 3D parallelism, and ZeRO/FSDP]]"
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA, Roofline, and distributed training]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - ai-systems
  - performance-engineering
  - gpu
  - cuda
  - course
created: 2026-12-24
updated: 2026-12-24
---

# AI systems performance engineering — course index

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Study plan: [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]] · Glossary: [[AI/99_Meta/AI_Glossary|AI Glossary]]

> [!abstract] Abstract
> This course is a chapter-by-chapter mastery track through Chris Fregly's *AI Systems Performance Engineering* (O'Reilly, 2025), organized into eight chapters across three themes. It spans the full stack that determines AI workload performance: superchip hardware, interconnects and storage, operating-system and Kubernetes scheduling, CUDA kernel design and the Roofline model, compiler-driven fusion with parallelism strategies, disaggregated LLM inference with KV-cache management, intra-kernel pipelining, warp specialization and CUDA Graphs, distributed training with ZeRO/FSDP and 3D/5D parallelism, and runtime-adaptive serving with MoE routing and AI-assisted kernels. Empirical claims are anchored in the primary literature, including the Roofline model [1], FlashAttention and FlashAttention-2 [2][3], ZeRO and Megatron-LM [4][5], DeepSeek-V2 and DeepSeek-V3 [6][7], PagedAttention and SGLang [8][9], speculative decoding [10], DistServe [11], PyTorch FSDP [12], and Ring Attention [13]. Every chapter pairs formal models and legends with runnable PyTorch, CUDA, and Triton snippets, minimal-ink comparison tables, hidden-solution exams, and verified primary references.

**In one sentence:** This index maps an eight-chapter path that turns hardware topology, memory traffic, kernel scheduling, and serving-phase separation into quantitative tools for reducing latency and maximizing useful work per GPU-second.

**If you remember only one thing:** Performance is a ratio of useful work to the slowest bottleneck, and on modern AI systems that bottleneck is almost always data movement — between HBM and SMs, between GPUs over NVLink or RDMA, between storage and device memory, or between prefill and decode phases.

## Start here

1. **[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]]** — the ten-day mastery ladder, PyTorch/CUDA profiling setup checklist, six Topic AI tutor prompts, role-play personas, and the D+1/D+3/D+7/D+16 review tracker.
2. **[[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput|01 — AI superchips, OS, Kubernetes, and goodput]]** (Fregly Ch. 1–3) — begin here after the setup checklist.
3. Keep [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training|GPU architecture, CUDA, Roofline, and distributed training]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]] open as canonical single-source-of-truth references.

## The 60-second mental model

An AI workload is a pipeline that executes on a hierarchy of resources: a Grace Blackwell superchip joins CPU and GPU over NVLink-C2C at roughly 900 GB/s; eight GPUs share a rack-scale NVLink/NVSwitch domain at multi-terabyte-per-second aggregate bandwidth; nodes talk over InfiniBand or RoCE with GPUDirect RDMA; and storage streams directly to GPU memory through GPUDirect Storage or a parallel filesystem. Inside one GPU, streaming multiprocessors fetch operands from HBM3e at up to 8 TB/s through L2, L1/shared memory, and registers, while Tensor Cores multiply tiles in BF16, FP8, or FP4. The Roofline model bounds achievable throughput by the minimum of peak compute and arithmetic intensity times memory bandwidth, so every optimization is either fewer bytes moved per FLOP, better overlap of memory and compute, or better scheduling of the hardware that is waiting. At cluster and serving scale, the same logic recurs: goodput counts only requests that meet their SLOs, communication must overlap with computation, and prefill and decode should be separated so a compute-bound prompt sweep does not stall a memory-bound token stream.

```mermaid
flowchart TD
    A["Workload: training or inference"] --> B["Roofline: compute vs memory bound"]
    B --> C["Hardware & topology: CPU-GPU superchip, NVLink, RDMA, storage"]
    B --> D["Kernels: coalescing, occupancy, fusion, Tensor Cores"]
    C --> E["Cluster: OS, NUMA, containers, topology-aware Kubernetes"]
    D --> F["Compilers & parallelism: torch.compile, Triton, DP/TP/PP/EP"]
    E --> G["Serving: disaggregated prefill-decode, KV cache, routing"]
    F --> G
    G --> H["Measured outcome: goodput, TTFT, TPOT, cost per token"]
    H -.->|"profile and re-optimize"| B
```

*Figure 1: The three-theme optimization loop. Roofline analysis in the center classifies every bottleneck as compute-bound or memory-bound; hardware topology, kernels, compilers and parallelism, and serving architecture are the levers, and measured goodput feeds back into the next profiling pass.*

## Theme 1 — Hardware, networking, and storage

This theme follows Fregly Chapters 1–3 and establishes the physical substrate: what a GPU actually is, how CPUs and GPUs are fused into superchips, how devices are wired together, and how the operating system and container orchestrator feed them.

| # | Chapter | Fregly chapters | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/01_AI_Superchips_OS_Kubernetes_And_Goodput\|01 — AI superchips, OS, Kubernetes, and goodput]] | 1–3 | Mechanical sympathy, goodput versus raw FLOPS, Grace-Blackwell superchips, NVLink/NVSwitch topology, power and liquid cooling, NUMA, MIG, container runtime, topology-aware Kubernetes GPU scheduling | Fregly Ch. 1–3 |
| 02 | [[AI/01_Courses/AI_Systems_Performance_Engineering/01_Hardware_Networking_And_Storage/02_Distributed_Networking_NCCL_RDMA_And_Storage_IO\|02 — Distributed networking, NCCL, RDMA, and storage I/O]] | 4–5 | Overlapping communication and compute, GPUDirect RDMA, NCCL ring versus tree all-reduce, NVLS/SHARP, NIXL, GPUDirect Storage, parallel filesystems and DeepSeek 3FS, fast GPU checkpointing | Fregly Ch. 4–5 |

## Theme 2 — GPU kernels and compilers

This theme follows Fregly Chapters 6–13 and moves inside the GPU: execution model, memory hierarchy, Roofline arithmetic intensity, latency hiding, kernel fusion, compiler code generation, intra-kernel pipelining and CUDA Graphs, and the distributed parallelism strategies that let a model span many GPUs.

| # | Chapter | Fregly chapters | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/01_GPU_Architecture_CUDA_Roofline_And_Memory_Patterns\|01 — GPU architecture, CUDA, Roofline, and memory patterns]] | 6–8 | SMs, warps, occupancy, Roofline model, arithmetic intensity, global memory coalescing, shared-memory tiling and bank conflicts, warp shuffle, TMA, Nsight Compute stall diagnosis | Williams et al. 2009 [1]; Fregly Ch. 6–8 |
| 02 | [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/02_Kernel_Fusion_Triton_PyTorch_Compiler_And_Parallelism\|02 — Kernel fusion, Triton, PyTorch compiler, and parallelism]] | 9 | Kernel fusion and arithmetic intensity, Tensor Cores and BF16/FP8 mixed precision, CUTLASS and inline PTX, FlashAttention, `torch.compile` graph breaks, OpenAI Triton kernels | Dao et al. 2022 [2]; Dao 2023 [3]; Fregly Ch. 9 |
| 03 | [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/03_Intra_Kernel_Pipelining_Warp_Specialization_And_CUDA_Graphs\|03 — Intra-kernel pipelining, warp specialization, and CUDA Graphs]] | 10–11 | CUDA Pipeline API double buffering, TMA producer–consumer warp specialization, ping-pong CUTLASS roles, cooperative groups, thread block clusters and DSMEM/TMA multicast, persistent megakernels, CUDA streams/events, stream-ordered allocation, CUDA Graphs | Fregly Ch. 10–11; Dao 2023 [3] |
| 04 | [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP\|04 — Distributed training, 3D/5D parallelism, and FSDP]] | 12–13 | Mixed-precision memory accounting, DDP all-reduce, ZeRO-1/2/3 and PyTorch FSDP wrapping/sharding, Megatron-LM tensor parallelism, 1F1B pipeline bubbles, Ring Attention context parallelism, MoE expert parallelism and DeepSeek-V3 DualPipe, 5D calculator | Rajbhandari et al. 2019 [4]; Zhao et al. 2023 [12]; Shoeybi et al. 2019 [5]; Liu et al. 2023 [13]; DeepSeek-V3 2024 [7]; Fregly Ch. 12–13 |

## Theme 3 — Inference at scale

This theme follows Fregly Chapters 15–20 and Appendix A, applying the kernel and cluster toolbox to LLM serving: separating prefill from decode, managing KV cache across pools and nodes, specializing decode kernels, tuning dynamically against latency SLOs, and adapting parallelism, precision, and MoE placement at runtime.

| # | Chapter | Fregly chapters | Core mechanism | Primary verified sources |
| --- | --- | --- | --- | --- |
| 01 | [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization\|01 — Disaggregated prefill-decode, KV cache, and dynamic optimization]] | 15–18 | Disaggregated prefill-decode, KV cache reuse/pools/zero-copy transfer, FlashMLA, PagedAttention, RadixAttention, speculative decoding, SLO admission control, production checklist | Zhong et al. 2024 [11]; Kwon et al. 2023 [8]; Zheng et al. 2023 [9]; Leviathan et al. 2022 [10]; DeepSeek-V2 2024 [6]; Fregly Ch. 15–18 |
| 02 | [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/02_Dynamic_Inference_MoE_Routing_AI_Kernels_And_Production_Checklist\|02 — Dynamic inference, MoE routing, AI kernels, and production checklist]] | 19–20, App. A | Adaptive parallelism and pre-sharded pools, chunked-prefill scheduling, confidence-gated dynamic precision and KV compression, congestion-aware NVLink/NVSwitch scheduling, MoE expert rebalancing/speculative routing, AI-assisted kernel generation, layered diagnostic checklist | DeepSeek-R1 2025 [14]; DeepSeek-V3 2024 [7]; DistServe 2024 [11]; Fregly Ch. 19–20, App. A |

## Canonical atomic concepts

Each chapter develops its own derivations and code, but the long-lived definitions live in the vault's atomic concept notes. Read the relevant atomic concept before deep-diving a chapter that leans on it.

| Atomic concept | Canonical note | Used by |
| --- | --- | --- |
| GPU architecture, CUDA, Roofline, and distributed training | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU architecture, CUDA, Roofline, and distributed training]] | Theme 1 Ch. 02; Theme 2 Ch. 01–02 |
| Distributed training, 3D parallelism, and ZeRO/FSDP | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Distributed_Training_3D_Parallelism_And_ZeRO_FSDP\|Distributed training, 3D parallelism, and ZeRO/FSDP]] | Theme 2 Ch. 04; Theme 3 Ch. 01–02 |
| Inference serving and batching | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference serving and batching]] | Theme 3 Ch. 01–02 |
| Finetuning, datasets, and GPU memory | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Finetuning, datasets, and GPU memory]] | Theme 2 Ch. 04; Theme 3 Ch. 01–02 |
| Transformers, attention, and KV cache | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, attention, and KV cache]] | Theme 2 Ch. 03; Theme 3 Ch. 01–02 |

## How this course connects to the rest of Learning/AI

- **Transformer mechanics and KV cache:** [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, attention, and KV cache]] supplies the attention equations that FlashAttention, PagedAttention, and RadixAttention optimize; [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/01_Disaggregated_Prefill_Decode_KV_Cache_And_Dynamic_Optimization|Theme 3 Ch. 01]] and [[AI/01_Courses/AI_Systems_Performance_Engineering/03_Inference_At_Scale/02_Dynamic_Inference_MoE_Routing_AI_Kernels_And_Production_Checklist|Theme 3 Ch. 02]] apply them under serving constraints.
- **Serving and batching:** [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference serving and batching]] covers vLLM/SGLang request lifecycles, continuous batching, and quantization; this course adds the hardware, kernel, and disaggregated-cluster layer underneath.
- **Memory and finetuning:** [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]] covers optimizer-state accounting and LoRA/QLoRA; [[AI/01_Courses/AI_Systems_Performance_Engineering/02_GPU_Kernels_And_Compilers/04_Distributed_Training_3D_5D_Parallelism_And_FSDP|Theme 2 Ch. 04]] connects that accounting to ZeRO, FSDP, Megatron-LM tensor/pipeline parallelism, Ring Attention, and MoE expert parallelism.
- **Caching and routing:** [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and model routing]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt caching and context engineering]] pair with RadixAttention prefix reuse and MoE routing in Theme 3.
- **Observability:** [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and continual improvement]] complements the DCGM, Prometheus, and Nsight metrics covered in Theme 3.

**Next step:** Open [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00 — Study plan]] and complete its setup checklist before starting Chapter 01.

## References

[1] **Williams, S., Waterman, A., Patterson, D. (2009).** *Roofline: An Insightful Visual Performance Model for Multicore Architectures.* Communications of the ACM 52(4), 65–76. DOI: 10.1145/1498765.1498785 — Roofline model for classifying compute-bound versus memory-bound kernels.

[2] **Dao, T., Fu, D. Y., Ermon, S., et al. (2022).** *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — IO-aware tiling and recomputation for exact attention.

[3] **Dao, T. (2023).** *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. https://arxiv.org/abs/2307.08691 — improved work partitioning and parallelism for attention kernels.

[4] **Rajbhandari, S., Rasley, J., Ruwase, O., et al. (2019).** *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — optimizer-state, gradient, and parameter sharding.

[5] **Shoeybi, M., Patwary, M., Puri, R., et al. (2019).** *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — tensor parallelism for transformer layers.

[6] **DeepSeek-AI, Liu, A., Feng, B., et al. (2024).** *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model.* arXiv:2405.04434. https://arxiv.org/abs/2405.04434 — Multi-head Latent Attention and DeepSeekMoE.

[7] **DeepSeek-AI, Liu, A., Feng, B., et al. (2024).** *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — FP8 training, DualPipe pipeline scheduling, and auxiliary-loss-free load balancing.

[8] **Kwon, W., Li, Z., Zhuang, S., et al. (2023).** *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — paged KV-cache management in vLLM.

[9] **Zheng, L., Yin, L., Xie, Z., et al. (2023).** *SGLang: Efficient Execution of Structured Language Model Programs.* arXiv:2312.07104. https://arxiv.org/abs/2312.07104 — RadixAttention prefix reuse and structured LLM programs.

[10] **Leviathan, Y., Kalman, M., Matias, Y. (2022).** *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. https://arxiv.org/abs/2211.17192 — draft-model speculative decoding.

[11] **Zhong, Y., Liu, S., Chen, J., et al. (2024).** *DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving.* arXiv:2401.09670. https://arxiv.org/abs/2401.09670 — phase-disaggregated serving under TTFT and TPOT SLOs.

[12] **Zhao, Y., Gu, A., Varma, R., et al. (2023).** *PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel.* arXiv:2304.11277. https://arxiv.org/abs/2304.11277 — fully sharded data parallel wrapping and sharding.

[13] **Liu, H., Zaharia, M., Abbeel, P. (2023).** *Ring Attention with Blockwise Transformers for Near-Infinite Context.* arXiv:2310.01889. https://arxiv.org/abs/2310.01889 — ring communication for context parallelism.

[14] **DeepSeek-AI, Daya Guo, Dejian Yang, et al. (2025).** *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — RLVR at scale with rule-based verifiable rewards.