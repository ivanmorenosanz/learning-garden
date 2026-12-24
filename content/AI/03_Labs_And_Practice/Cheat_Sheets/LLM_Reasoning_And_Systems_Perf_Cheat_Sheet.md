---
type: lab
domain: AI
level: advanced
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6"
  - "Sebastian Raschka (2026), Build a Reasoning Model (From Scratch), Manning Publications, ISBN 978-1-63343-467-7"
  - "Maarten Grootendorst, Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8"
  - "Chris Fregly (2025), AI Systems Performance Engineering, O'Reilly Media"
  - "Sennrich, Haddow & Birch (2015), Subword Units, arXiv:1508.07909"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Su et al. (2021), RoFormer: RoPE, arXiv:2104.09864"
  - "Ainslie et al. (2023), GQA, arXiv:2305.13245"
  - "Dao (2023), FlashAttention-2, arXiv:2307.08691"
  - "Hu et al. (2021), LoRA, arXiv:2106.09685"
  - "Holtzman et al. (2019), The Curious Case of Neural Text Degeneration, arXiv:1904.09751"
  - "Wang et al. (2022), Self-Consistency, arXiv:2203.11171"
  - "Madaan et al. (2023), Self-Refine, arXiv:2303.17651"
  - "Shao et al. (2024), DeepSeekMath, arXiv:2402.03300"
  - "Schulman et al. (2017), Proximal Policy Optimization, arXiv:1707.06347"
  - "DeepSeek-AI (2025), DeepSeek-R1, arXiv:2501.12948"
  - "Sumers et al. (2023), Cognitive Architectures for Language Agents, arXiv:2309.02427"
  - "Zhong et al. (2023), MemoryBank, arXiv:2305.10250"
  - "Yao et al. (2022), ReAct, arXiv:2210.03629"
  - "Patil et al. (2023), Gorilla, arXiv:2305.15334"
  - "Schick et al. (2023), Toolformer, arXiv:2302.04761"
  - "Williams, Waterman & Patterson (2009), Roofline, CACM 52(4)"
  - "Kwon et al. (2023), PagedAttention, arXiv:2309.06180"
  - "Holmes et al. (2024), DeepSpeed-FastGen, arXiv:2401.08671"
  - "Shoeybi et al. (2019), Megatron-LM, arXiv:1909.08053"
  - "Rajbhandari et al. (2019), ZeRO, arXiv:1910.02054"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering]]"
  - "[[AI/03_Labs_And_Practice/LLMs_And_Reasoning/01_LLM_And_Reasoning_Model_6_Labs|LLMs and Reasoning 6 Labs]]"
  - "[[AI/03_Labs_And_Practice/Agents_And_Systems_Perf/01_AI_Agents_And_Systems_Perf_5_Labs|AI Agents and Systems Performance 5 Labs]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/Math_And_Deep_Learning_Cheat_Sheet|Math and Deep Learning Cheat Sheet]]"
tags:
  - ai
  - llm
  - reasoning
  - agents
  - systems-performance
  - cheat-sheet
  - formulas
created: 2026-12-24
updated: 2026-12-24
---

# 03 — LLM, reasoning, agents, and systems performance cheat sheet

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Courses: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build LLM]] · [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build Reasoning Model]] · [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|AI Agents]] · [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance]] · Labs: [[AI/03_Labs_And_Practice/LLMs_And_Reasoning/01_LLM_And_Reasoning_Model_6_Labs|LLM Labs]] · [[AI/03_Labs_And_Practice/Agents_And_Systems_Perf/01_AI_Agents_And_Systems_Perf_5_Labs|Agent/Systems Labs]]

> [!abstract] Abstract
> This desk reference consolidates the formulas and decision rules from four connected courses: *Build a Large Language Model (From Scratch)* [1], *Build a Reasoning Model (From Scratch)* [2], *An Illustrated Guide to AI Agents* [3], and *AI Systems Performance Engineering* [4]. It covers byte-pair encoding, causal attention, GPT parameter and KV-cache sizing, LoRA, decoding with temperature and top-$p$, self-consistency, self-refinement, GRPO with clipped ratios and KL control, format rewards, and reasoning distillation; then maps agent memory taxonomy (CoALA), tool learning, ReAct, and the Model Context Protocol; and finally lays out the roofline model, NCCL/RDMA communication, ZeRO/TP/PP/EP parallelism, and disaggregated prefill–decode capacity planning. Quick-selector tables link each concept to its controlling equation and dominant failure mode.

**In one sentence:** A single-page formula and decision sheet spanning LLM training, reasoning-model inference and RL, agent memory/tool protocols, and GPU systems performance engineering.

**If you remember only one thing:** Each layer has one dominant bottleneck—tokenization for vocabulary/length trade-offs, memory bandwidth for decode, verifier quality for RLVR, context/reliability budgets for agents, and arithmetic intensity for GPU kernels.

## System stack overview

```mermaid
flowchart TD
    TOK["BPE Tokenizer"] --> ATT["Causal Attention + KV Cache"]
    ATT --> PRE["GPT Pretraining + Decoding"]
    PRE --> VER["Deterministic Verifier"]
    VER --> INF["Inference-Time Scaling: self-consistency / refinement"]
    VER --> GRPO["GRPO RLVR + clipping / KL / format reward"]
    GRPO --> DIST["Reasoning Distillation"]
    DIST --> AG["Agents: memory + tool use + MCP"]
    AG --> SYS["Serving Performance: roofline + KV paging + parallelism"]
```

*Figure 1: End-to-end stack map from tokenizer and causal attention through reasoning training and agents to systems-level serving performance.*

## 1. Build a Large Language Model (From Scratch)

| Topic | Formula / rule | Notes and traps |
|---|---|---|
| Byte-pair encoding (BPE) | Start from 256 byte IDs; iteratively merge the most frequent adjacent pair; encode by applying learned merges in order | Deterministic merge order defines token IDs; byte fallback ensures lossless decode [5]. |
| Sliding-window dataset | Input $x_i = \text{tokens}[i:i+L]$, target $y_i=\text{tokens}[i+1:i+L+1]$; stride $s$ controls overlap | Targets are inputs shifted left by one token; never leak the final target. |
| Token + positional embedding | $h_0 = E[x] + P[\text{pos}]$ | Shape `[batch, seq, d_model]`; context length caps positional table. |
| Scaled dot-product attention | $\operatorname{Attn}(Q,K,V)=\operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}+M\right)V$ | Causal mask $M_{ij}=-\infty$ for $j>i$; scale by $1/\sqrt{d_k}$ [6]. |
| Multi-head attention | $\text{head}_i=\operatorname{Attn}(QW_i^Q,KW_i^K,VW_i^V)$; concat heads then $W^O$ | $d_k=d_\text{model}/h$; attention cost $O(n^2 d_\text{model})$. |
| RoPE | Rotate query/key pairs by angle proportional to position before dot product | Encodes relative position; used in modern LLMs [7]. |
| GQA / MQA | $n_{\text{kv}}$ heads shared across $n_{\text{heads}}$ query groups; $1\le n_{\text{kv}}\le n_{\text{heads}}$ | Reduces KV-cache size by $n_{\text{heads}}/n_{\text{kv}}$ [8]. |
| GPT parameter count | $N \approx V d + T d + L(4d^2+2d\,d_\text{ff})+2Ld$ (+ LM head unless tied) | $V$: vocab, $T$: context, $L$: layers, $d=d_\text{model}$, $d_\text{ff}\approx4d$. |
| LoRA | $h = W_0x + \frac{\alpha}{r}BAx$, with $B\in\mathbb{R}^{d_\text{out}\times r}$, $A\in\mathbb{R}^{r\times d_\text{in}}$ | Trainable params $r(d_\text{in}+d_\text{out})$ per matrix; $W_0$ frozen [10]. |
| KV-cache size | $\text{KV bytes} = 2 \cdot L \cdot n_{\text{kv}} \cdot d_{\text{head}} \cdot S \cdot b$ per sequence | Factor 2 for K and V; $b$ bytes per element (2 BF16, 1 FP8); grows linearly with context $S$. |
| FlashAttention | IO-aware exact attention tiling in SRAM, avoiding materializing $S\times S$ matrix in HBM | Reduces memory traffic; exact same math as standard attention [9]. |

| Decision | Choose | Why |
|---|---|---|
| Small vocab and short sequences | Character/byte-level tokenizer | No unknown tokens; longer sequences. |
| Large multilingual corpus | BPE / SentencePiece subwords | Shorter sequences, shared subwords, fixed vocab. |
| Need long-context serving on limited VRAM | GQA or MQA + paged KV cache | Cuts KV capacity per token; enables more concurrent sequences. |
| Adapting a large model cheaply | LoRA on attention/MLP projections | Trains `<1%` parameters with near-full fine-tuning quality. |

## 2. Build a Reasoning Model (From Scratch)

| Topic | Formula / rule | Decision / trap |
|---|---|---|
| Temperature scaling | $p_i(T)=\frac{\exp(z_i/T)}{\sum_j\exp(z_j/T)}$ | $T\to0$ greedy; $T>1$ flattens distribution and increases diversity; $T<1$ sharpens. |
| Top-$p$ (nucleus) sampling | Keep smallest token set with cumulative probability $\ge p$, renormalize, sample | Adaptive candidate size; avoids tail degeneration better than fixed top-$k$ [11]. |
| Self-consistency | Sample $k$ reasoning paths at $T>0$; pick majority final answer (or log-prob-weighted majority) | Boosts accuracy when correct paths are modal; fails under correlated errors [12]. |
| Log-probability confidence | $\log P(y\mid x)=\sum_t\log p(y_t\mid y_{<t},x)$; average per token for length fairness | Raw sequence sum favors shorter outputs; normalize length when comparing. |
| Self-refinement | Generate $\to$ score/critique $\to$ regenerate; keep best-scoring candidate over iterations | Score must be reliable; refinement can drift if critic is noisy [13]. |
| Deterministic math verifier | Extract balanced `\boxed{...}`, normalize LaTeX/percent/fractions, check `simplify(pred - gold) == 0` | Grade last box; timeout symbolic simplification; unit conversions need custom parsing. |
| Group relative advantage | $A_i = \frac{r_i-\mu_r}{\sigma_r+\epsilon}$ over $G$ rollouts per prompt | All-equal rewards give zero advantage (zero learning signal); log zero-adv fraction [14][15]. |
| Policy ratio | $\rho_i(\theta)=\exp(\log\pi_\theta(y_i\mid x)-\log\pi_{\text{old}}(y_i\mid x))$ | Ratio near 1 means small policy movement; very large ratios signal instability. |
| Unclipped GRPO objective | $J(\theta)=\frac1G\sum_i A_i\log\pi_\theta(y_i\mid x)$ (sequence-level) | High variance without ratio control; length-sensitive if summing tokens. |
| Clipped GRPO/PPO loss | $\mathcal{L}_\text{clip}=-\frac1G\sum_i\min\!\big(A_i\rho_i,\;A_i\operatorname{clip}(\rho_i,1-\epsilon,1+\epsilon)\big)$ | Pessimistic bound; typical $\epsilon\in[0.1,0.2]$; positive advantage caps upside at $1+\epsilon$ [14][16]. |
| KL estimator (DeepSeekMath / k3) | $D_{\mathrm{KL}}\approx \mathbb{E}\big[r-\log r-1\big]$ with $r=\pi_\theta/\pi_\text{ref}$; also $\frac{\pi_\text{ref}}{\pi_\theta}-\log\frac{\pi_\text{ref}}{\pi_\theta}-1$ | Non-negative per sample; zero iff policies match; controls long-run drift from frozen reference [14]. |
| Total GRPO loss | $\mathcal{L}=\mathcal{L}_\text{clip}+\beta\,D_{\mathrm{KL}}(\pi_\theta\Vert\pi_\text{ref})$ (optional) | Some math-RLVR setups omit KL when reward is reliable; monitor entropy and reward. |
| Format reward | $r_\text{format}=\mathbb{1}[\text{well-formed }\texttt{<think}...\texttt{</think>}\text{ tags and boxed answer}]$; $r=r_\text{RLVR}+w\,r_\text{format}$ | Shape with small weight; constant shifts cancel under group centering. |
| Reasoning distillation | Student cross-entropy on verified teacher traces with prompt-token mask: $\mathcal{L}=-\frac1{\lvert R\rvert}\sum_{t\in R}\log p_S(y_t\mid y_{<t},x)$ | Mask prompt tokens; filter traces by verifier; consider forward KL on soft targets. |
| ` thinking` trace format | ` thinking ... reasoning steps ...  response` followed by final answer in `\boxed{...}` | Parse with explicit regex; require tags ordered and non-empty; do not expose hidden chain-of-thought blindly. |

| Diagnostic metric | Healthy signal | Failure interpretation |
|---|---|---|
| `reward_avg` | Rises and stays below 1 | Near 1.0 = task saturated; 0.0 = no verifier success. |
| `adv_std` | Nonzero, roughly 0.5–1 | Near zero = all rollouts same reward, no gradient. |
| `zero_adv_fraction` | Low | Rising = mostly all-correct/all-wrong groups; filter prompts or add temperature. |
| `entropy_avg` | Moderate, smooth | Crashing to 0 = collapse; approaching $\log V$ = random output. |
| `policy_ratio` | Near 1.0–1.5 | Large ratios = aggressive updates; lower LR or tighten clipping. |
| `eval_acc` | Rises and plateaus | Peaks then declines = overfitting or instability; early stop or add KL. |

## 3. Illustrated Guide to AI Agents

| Topic | Formula / rule | Notes and traps |
|---|---|---|
| CoALA memory taxonomy | Working memory (current context) + long-term episodic (events), semantic (facts), procedural (skills/tools) | Separate read/write policies; context window is finite; retrieval needs ranking + recency [17]. |
| Context engineering | Pack instructions, retrieved facts, examples, tool schemas within token budget | Trim/summarize old turns; place critical constraints where model attends best. |
| MemoryBank decay | $S(t)=S_0\exp(-\lambda\Delta t)$; on recall $S\leftarrow S+\text{bonus}$ | Recency-weighted retrieval score $\\text{score}=\\cos(q,m)\\cdot S(t)$; stale facts need reinforcement or re-verification [18]. |
| Retrieval scoring | Cosine similarity $\frac{q^\top m}{\lVert q\rVert\lVert m\rVert}$; hybrid BM25 + dense + rerank | Normalize embeddings; combine lexical exact-match with semantic similarity. |
| ReAct loop | Thought $\to$ Action $\to$ Observation repeated under max-step budget $\to$ Final answer | Structured tool calls validated by schema; cap steps and cost; return errors as observations [19]. |
| Tool learning | Model learns when to call tools, which tool, and how to use observations | Toolformer-style self-supervised API calls; Gorilla-style API schema awareness [20][21]. |
| Structured tool router | Emit JSON `{tool, args}` validated against schema before execution | Reject unknown tools and extra/mistyped args; sandbox code/calculator execution. |
| MCP (Model Context Protocol) | JSON-RPC 2.0; stdio transport = newline-delimited JSON; methods `initialize`, `tools/list`, `tools/call` | Notifications (`notifications/...`) produce no response; negotiate protocol version and capabilities; validate inputs [3]. |
| Multi-agent orchestration | Orchestrator decomposes task, dispatches workers, aggregates outputs | Reliability $P=1-(1-p)^r$ under independent retries; shared budget, correlated failures, and guardrails limit gains. |
| Guardrails | PII regex/redaction, JSON schema validation, tool allowlist, length caps, output filters | Check both input and output; log rejections; avoid false positives on benign controls. |
| Agent evaluation | Outcome + process/trace metrics; pass@k and pass^k; tool-call validity | Grade environment outcomes, not just final prose; use isolated environments [3]. |

## 4. AI Systems Performance Engineering

| Topic | Formula / rule | Notes and traps |
|---|---|---|
| Roofline bound | $P_\text{attainable}\le\min\big(P_\text{peak},\; I\cdot \text{BW}\big)$ where arithmetic intensity $I=\text{FLOPs}/\text{Bytes}$ | Compute-bound if $I > \text{ridge}$; memory-bound if $I < \text{ridge}$ [22]. |
| Ridge point | $\text{ridge} = P_\text{peak}/\text{BW}$ FLOP/byte | H100 BF16 dense ~989 TFLOP/s / 3.35 TB/s $\approx 295$; A100 ~312/2.0 = 156. |
| Roofline time | $t=\max\big(\text{FLOPs}/P_\text{peak},\;\text{Bytes}/\text{BW}\big)$ | Ignore as lower bound only; add launch overhead, occupancy, and cache effects. |
| Prefill vs decode | Prefill: many tokens in parallel $\Rightarrow$ high $I$, compute-bound; Decode: 1 token per sequence streams weights $\Rightarrow$ low $I$, memory-bound | Batching raises decode intensity until crossing ridge; also raises KV memory and latency. |
| KV-cache capacity | $\text{KV}_\text{bytes}=2 L n_{\text{kv}} d_\text{head} S b$; paged block size $B_p$ gives internal waste $\le B_p-1$ slots per sequence | PagedAttention removes external fragmentation via block tables; copy-on-write shares prefix blocks [23]. |
| Continuous batching | Scheduler admits/preempts sequences per decode step instead of static batch | Improves GPU utilization and goodput; needs preemption/eviction policy [24]. |
| NCCL collective bandwidth | Ring all-reduce time $\approx \frac{2(N-1)}{N}\frac{M}{\text{BW}}$ (large-message limit) | Overlap with backward pass; NVLink far faster than cross-node RDMA/InfiniBand. |
| RDMA / GPUDirect | Zero-copy NIC-to-GPU transfers; GPUDirect RDMA avoids host bounce | Tune MTU, congestion control, topology affinity; small messages are latency-bound. |
| Data parallelism (DP) | Replicate model; all-reduce gradients across $N$ GPUs | Communication $O(M)$ per step; ZeRO shards optimizer/grad/params to cut memory [25]. |
| ZeRO stages | Stage 1: optimizer states sharded; Stage 2: + gradients; Stage 3: + parameters ($\sim P/N$ per GPU) | More sharding increases all-gather/reduce-scatter communication. |
| Tensor parallelism (TP) | Split individual weight matrices across GPUs (column/row parallel) | Requires all-reduce per layer; best within a node over NVLink; divides KV heads too [26]. |
| Pipeline parallelism (PP) | Split layers into stages across GPUs; micro-batches fill pipeline | Bubble fraction $\approx (p-1)/(m+p-1)$ for $p$ stages and $m$ micro-batches. |
| Expert parallelism (EP) | Route MoE tokens to experts on different GPUs; all-to-all communication | Load imbalance causes stragglers; combine with TP/DP per expert group. |
| Speculative decoding | Draft model proposes $\gamma$ tokens; target verifies in one pass; accept prefix by probability ratio | Exact distribution preserved with rejection sampling; speedup when draft acceptance high [27]. |
| Disaggregated prefill–decode | Separate prefill pool (TTFT/compute) from decode pool (TPOT/KV capacity) | Needs KV transfer over fast interconnect; balance pool sizes to request mix and SLOs. |
| SLO metrics | $\text{TTFT}$ + $\text{TPOT}\times N_\text{out}$ = latency; goodput = requests meeting SLO per second | Optimize goodput, not raw tokens/s; monitor queue time, preemption rate, KV utilization. |

| Bottleneck symptom | Likely cause | First lever |
|---|---|---|
| Low GPU SM utilization, high memory bandwidth | Memory-bound decode or unfused elementwise kernels | Increase batch/concurrency, quantize weights, fuse kernels, use GQA/FlashAttention. |
| Low SM utilization, low bandwidth | Launch-latency-bound or tiny GEMMs | CUDA graphs, kernel fusion, persistent kernels, larger tiles. |
| High communication wait in multi-GPU | Poor overlap or slow interconnect | Gradient bucketing, overlap comm/compute, NVLink-aware TP, reduce cross-node collectives. |
| OOM at long context | KV-cache capacity | Paged KV cache, GQA/MQA, FP8 KV, KV quantization/eviction, shorter max context. |
| High TTFT with low decode latency | Prefill congestion | Disaggregate prefill, chunked prefill, prefix caching, more prefill replicas. |
| Decode latency spikes under load | Batch too large or KV preemption | Continuous batching scheduler tuning, admission control, disaggregated decode scaling. |

## 5. Cross-course decision selectors

| Goal | Best first choice | Avoid |
|---|---|---|
| Improve math accuracy with no training | Self-consistency + deterministic verifier + refinement | Relying on self-reported confidence alone |
| Train a model to reason with verifiable rewards | GRPO with clipped ratios, group-normalized advantages, optional KL, format reward | Unclipped REINFORCE on sequence log-prob without baseline |
| Cheap long-context serving | GQA + PagedAttention + continuous batching | Static MHA KV cache per request |
| High-throughput multi-GPU training | DP/ZeRO or TP intra-node + PP/EP inter-node | Naive data parallel without gradient overlap or sharding |
| Agent over live tools | Schema-validated JSON tool calls + bounded ReAct + MCP server | Free-text tool invocations and unbounded loops |
| Long-running conversational agent | Working-memory summarization + decay-weighted long-term memory | Letting transcript grow without token budget |

> [!question]- Think first: Why can a sequence-level GRPO update with identical rewards in every group produce zero gradient?
> **Solution:** Group-normalized advantages subtract the group mean, so identical rewards collapse every $A_i$ to zero; the positive and negative log-probability terms cancel exactly. The policy then receives no directional signal even though loss may be nonzero under uncentered formulations.

Next, derive the decode batch-size threshold from the roofline definition.

> [!success]- Show solution: Challenge — derive the arithmetic intensity threshold where decode batch size becomes compute-bound
> **Answer:** For a square weight matrix $W\in\mathbb{R}^{d\times d}$ in BF16, a batch of $B$ tokens performs $2Bd^2$ FLOPs and moves roughly $2(d^2 + 2Bd)$ bytes when weights dominate; set $\frac{2Bd^2}{2(d^2+2Bd)} = \frac{P_\text{peak}}{\text{BW}}$ and solve for $B$: $B \approx \frac{I_\text{ridge}}{1 - 2 I_\text{ridge}/d}$ for large $d$, approximately $B \approx I_\text{ridge}/2$ when $d\gg I_\text{ridge}$. For $I_\text{ridge}\approx295$ FLOP/byte and $d=4096$, $B\approx 345$ as verified in the Lab 4 sweep.
>
> **Why:** Each streamed weight byte is reused across $B$ token rows, so arithmetic intensity grows nearly linearly with batch size until the multiply becomes compute-bound at the roofline ridge point.

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch).* Manning Publications, ISBN 978-1-63343-716-6. Primary source for BPE, attention, GPT, pretraining, and decoding.

[2] Sebastian Raschka (2026). *Build a Reasoning Model (From Scratch).* Manning Publications, ISBN 978-1-63343-467-7. Primary source for verifiers, inference-time scaling, GRPO, and distillation.

[3] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media, ISBN 979-8-341-66269-8. Primary source for memory, tool learning, and MCP.

[4] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Primary source for roofline, networking, KV-cache, parallelism, and disaggregated serving.

[5] Rico Sennrich, Barry Haddow, Alexandra Birch (2015). *Neural Machine Translation of Rare Words with Subword Units.* arXiv:1508.07909. Introduces byte-pair encoding. https://arxiv.org/abs/1508.07909

[6] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, Illia Polosukhin (2017). *Attention Is All You Need.* arXiv:1706.03762. Introduces scaled dot-product multi-head attention. https://arxiv.org/abs/1706.03762

[7] Jianlin Su, Yu Lu, Shengfeng Pan, Ahmed Murtadha, Bo Wen, Yunfeng Liu (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864. Introduces RoPE. https://arxiv.org/abs/2104.09864

[8] Joshua Ainslie, James Lee-Thorp, Michiel de Jong, Yury Zemlyanskiy, Federico Lebrón, Sumit Sanghai (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* arXiv:2305.13245. Introduces grouped-query attention. https://arxiv.org/abs/2305.13245

[9] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. IO-aware exact attention kernel. https://arxiv.org/abs/2307.08691

[10] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, Weizhu Chen (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. Introduces low-rank adapters. https://arxiv.org/abs/2106.09685

[11] Ari Holtzman, Jan Buys, Li Du, Maxwell Forbes, Yejin Choi (2019). *The Curious Case of Neural Text Degeneration.* arXiv:1904.09751. Introduces top-$p$ nucleus sampling. https://arxiv.org/abs/1904.09751

[12] Xuezhi Wang, Jason Wei, Dale Schuurmans, Quoc Le, Ed Chi, Sharan Narang, Aakanksha Chowdhery, Denny Zhou (2022). *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. Introduces self-consistency voting. https://arxiv.org/abs/2203.11171

[13] Aman Madaan, Niket Tandon, Prakhar Gupta, et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* arXiv:2303.17651. Introduces iterative self-refinement. https://arxiv.org/abs/2303.17651

[14] Zhihong Shao, Peiyi Wang, Qihao Zhu, et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. Introduces GRPO and the k3 KL estimator. https://arxiv.org/abs/2402.03300

[15] DeepSeek-AI, Daya Guo, Dejian Yang, et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. Large-scale RLVR reasoning training. https://arxiv.org/abs/2501.12948

[16] John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, Oleg Klimov (2017). *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. Introduces clipped policy-ratio objectives. https://arxiv.org/abs/1707.06347

[17] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan, Thomas L. Griffiths (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. Introduces the CoALA memory and action framework. https://arxiv.org/abs/2309.02427

[18] Wanjun Zhong, Lianghong Guo, Qiqi Gao, He Ye, Yanlin Wang (2023). *MemoryBank: Enhancing Large Language Models with Long-Term Memory.* arXiv:2305.10250. Introduces decay-based long-term memory. https://arxiv.org/abs/2305.10250

[19] Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. Introduces the ReAct loop. https://arxiv.org/abs/2210.03629

[20] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì, et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* arXiv:2302.04761. Self-supervised tool learning. https://arxiv.org/abs/2302.04761

[21] Shishir G. Patil, Tianjun Zhang, Xin Wang, Joseph E. Gonzalez (2023). *Gorilla: Large Language Model Connected with Massive APIs.* arXiv:2305.15334. Schema-aware API/tool use. https://arxiv.org/abs/2305.15334

[22] Samuel Williams, Andrew Waterman, David Patterson (2009). *Roofline: An Insightful Visual Performance Model for Multicore Architectures.* Communications of the ACM, 52(4), 65–76. DOI: 10.1145/1498765.1498785. Introduces the roofline model. https://doi.org/10.1145/1498765.1498785

[23] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. Introduces paged KV-cache management. https://arxiv.org/abs/2309.06180

[24] Connor Holmes, Masahiro Tanaka, Michael Wyatt, et al. (2024). *DeepSpeed-FastGen: High-throughput Text Generation for LLMs via MII and DeepSpeed-Inference.* arXiv:2401.08671. Continuous batching and disaggregated serving. https://arxiv.org/abs/2401.08671

[25] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase, Yuxiong He (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. Introduces ZeRO stage-based sharding. https://arxiv.org/abs/1910.02054

[26] Mohammad Shoeybi, Mostofa Patwary, Raul Puri, Patrick LeGresley, Jared Casper, Bryan Catanzaro (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. Introduces tensor and pipeline model parallelism for transformers. https://arxiv.org/abs/1909.08053

[27] Yaniv Leviathan, Matan Kalman, Yossi Matias (2022). *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. Introduces speculative decoding. https://arxiv.org/abs/2211.17192

**Next chapter:** Continue to the [[AI/03_Labs_And_Practice/Cheat_Sheets/Math_And_Deep_Learning_Cheat_Sheet|Math and Deep Learning Cheat Sheet]] for the mathematical foundations behind attention, optimization, and generative objectives.
