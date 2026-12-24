---
type: lab
domain: AI
level: advanced
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "scripts/project_test.py"
  - "projects/README.md"
  - "projects/AUTHORING.md"
  - "projects/roadmap.json"
  - "projects/retrieval-evaluation-lab/"
  - "projects/agent-trace-debugger/"
  - "projects/tool-call-firewall/"
  - "phases/19-capstone-projects/README.md"
  - "glossary/terms.md"
  - "cheatsheets/rag.md"
  - "cheatsheets/llm-evaluation.md"
  - "cheatsheets/tool-calling.md"
  - "cheatsheets/agent-harness.md"
  - "cheatsheets/agent-failure-modes.md"
  - "cheatsheets/production-agent-runtimes.md"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]]"
  - "[[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones|Flagship Projects and Capstones]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/AI_From_Scratch_Chapter_Exams_Index|AI From Scratch Chapter Exams Index]]"
  - "[[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - reference
  - cheatsheet
  - decision-matrix
created: 2026-12-22
updated: 2026-12-24
---


# AI From Scratch Reference

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Track: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Prev: [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones|Flagship projects and capstones walkthrough]] · Triage: [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]

> [!abstract] Abstract
> This compressed working reference covers the AI Engineering from Scratch curriculum from gradient-based learning and attention [1] through retrieval, fine-tuning, serving, and agent harnesses [2][3]. It consolidates the formulas worth memorizing, including scaled dot-product attention [1], LoRA updates [4], BM25 [5], reciprocal rank fusion [6], and pass@k, alongside architecture and serving decisions grounded in serving systems such as PagedAttention [7]. The reference also documents the repository grader CLI contract and routes every production symptom to the unified triage runbook. Use it as a fast lookup after completing the themed chapters and flagship projects.

**In one sentence:** This is the compressed working reference for the whole AI Engineering from Scratch curriculum: the formulas worth memorizing, the architecture and serving choices that follow from requirements, and the exact repository CLI and grader commands, with triage routed to the unified runbook and terms routed to the canonical glossary.

**If you remember only one thing:** Pick tools from requirements and evidence, not fashion: match the mechanism to the failure you measured, verify it with the repository's local tests and fixtures, and keep the boundary between offline evidence and production claims explicit.

## Prerequisites

- This note assumes you completed Themes 1–6, especially [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]], [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]], and [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure|01 — Inference serving and production infrastructure]].
- Read [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones|01 — Flagship projects and capstones walkthrough]] first for the project and grader walkthroughs that ground the commands below.
- Use [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] as the progress tracker and [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] as the chapter map.

## 1. Core math and ML formulas

The formulas below use the exact conventions from the representative code and `cheatsheets/`. Watch the denominators and guards: most engineering bugs with metrics are denominator mistakes, not algebra mistakes.

| Topic | Formula | Read it as | Chapter |
|---|---|---|---|
| Gradient descent | $\theta \leftarrow \theta - \eta \nabla_\theta L(\theta)$ | Move parameters opposite the gradient, scaled by learning rate $\eta$. | [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 Math]] |
| Chain rule | $\frac{\partial L}{\partial w} = \frac{\partial L}{\partial y}\frac{\partial y}{\partial w}$ | Local derivatives multiply along the computation path. | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Mean squared error | $L = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2$ | Average squared residual; differentiable and scale-sensitive. | [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| Sigmoid | $\sigma(z) = \frac{1}{1 + e^{-z}}$ | Squash logits to `(0, 1)`; derivative peaks at `0.25`. | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Softmax | $p_i = \frac{e^{z_i}}{\sum_j e^{z_j}}$ | Turn logits into a probability distribution over classes or tokens. | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Cross-entropy | $L = -\sum_i y_i \log p_i$ | Penalize low probability assigned to the correct class; equals negative log-likelihood for one-hot targets. | [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Bayes' theorem | $P(A \mid B) = \frac{P(B \mid A)P(A)}{P(B)}$ | Update a prior with evidence; base rate matters. | [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 Math]] |
| Entropy | $H(X) = -\sum_x p(x)\log p(x)$ | Average surprise or uncertainty in a distribution. | [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 Math]] |
| KL divergence | $D_{KL}(p \Vert q) = \sum_x p(x)\log\frac{p(x)}{q(x)}$ | Extra bits when `q` is used to encode samples from `p`; asymmetric. | [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 Math]] |
| Bias-variance | $\mathbb{E}[(y - \hat{f})^2] = \mathrm{bias}^2 + \mathrm{variance} + \mathrm{noise}$ | Total squared error decomposes into underfit, overfit, and irreducible parts. | [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| Cosine similarity | $\cos(a,b) = \frac{a \cdot b}{\lVert a\rVert\,\lVert b\rVert}$ | Direction similarity in `[-1, 1]`; magnitude removed. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Scaled dot-product attention | $\mathrm{Attention}(Q,K,V) = \mathrm{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$ | Compare queries with keys, normalize scores, mix values. | [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |
| LoRA update | $W' = W + BA$ | Low-rank additive update with rank $r \ll d$; trains far fewer parameters. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Precision@k | $P@k = \frac{\mathrm{hits}_{1..k}}{k}$ | Relevant items in the top `k` divided by the requested cutoff `k`. | [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|18 Projects]] |
| Recall@k | $R@k = \frac{\mathrm{hits}_{1..k}}{\mathrm{relevant\_total}}$ | Fraction of all positive-grade relevant items retrieved in the top `k`. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Reciprocal rank | $RR = \frac{1}{\mathrm{rank}_{\mathrm{first\ relevant}}}$ | Only the first relevant position matters; zero if none in the cutoff. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| DCG@k | $DCG@k = \sum_{i=0}^{k-1}\frac{2^{rel_i}-1}{\log_2(i+2)}$ | Exponential gain with logarithmic discount; strong evidence near the top dominates. | [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|18 Projects]] |
| NDCG@k | $NDCG@k = \frac{DCG@k}{IDCG@k}$ | Normalize against the ideal ordering at the same cutoff; return `0` if ideal gain is zero. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| BM25 term score | $\mathrm{IDF}(t)\frac{tf(k_1+1)}{tf + k_1(1-b+b\,\mathrm{len}(d)/\mathrm{avgdl})}$ | Keyword ranking with term frequency saturation and length normalization; defaults `k1=1.5`, `b=0.75`. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Reciprocal rank fusion | $RRF(d) = \sum_R \frac{1}{k + \mathrm{rank}_R(d)}$ | Fuse ranked lists by ranks, not unbounded scores; default `k=60`. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Perplexity | $\mathrm{PPL} = \exp\left(-\frac{1}{N}\sum_i \log P(t_i \mid t_{<i})\right)$ | Effective branching factor; lower is better; exclude padding tokens. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Pass@k | $\mathrm{pass}@k = 1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}$ | Probability at least one of `k` samples passes when `c` of `n` samples pass. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Expected calibration error | $ECE = \sum_m \frac{n_m}{N}\lvert acc_m - conf_m\rvert$ | Weighted gap between confidence and accuracy across confidence bins. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Brier score | $\mathrm{Brier} = \frac{1}{N}\sum_i (p_i - y_i)^2$ | Mean squared probability error; penalizes spread that ECE can miss. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Token F1 | $F_1 = \frac{2PR}{P+R}$ | Harmonic mean of token precision and recall. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| BLEU brevity penalty | $BP = 1$ when $c \ge r$, otherwise $\exp(1-r/c)$ | Penalize candidates shorter than the reference. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Union duration | $\mathrm{union}([a_i,b_i]) = \sum \mathrm{merged\ interval\ lengths}$ | Merge overlapping intervals before measuring wall or exclusive time. | [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|18 Projects]] |

*Table 1: Core mathematics, deep learning, retrieval, evaluation, and timing formulas with their reading and defining chapter.*

The most common formula errors are denominator choice and missing guards. Precision uses the requested `k` even when a retriever returns fewer results; recall divides by positive-grade labels only; NDCG divides by ideal DCG and guards `ideal == 0`; perplexity rejects nonpositive log probabilities and must not count padding; `pass@k` uses the unbiased combinatorial estimator, not a naive average.

> [!question]- Think first: Why does the same `hits` count produce different precision and recall denominators?
> **Solution:** Precision asks "how much of what I showed was useful?" and divides by the display cutoff `k`. Recall asks "how much of all known relevant evidence did I retrieve?" and divides by the number of positive-grade labels. Increasing `k` can improve recall while lowering precision because the numerator rises while the precision denominator also grows.

## 2. Architecture and serving decision matrix

Start from the requirement and the measured bottleneck. The flowchart is a quick routing aid for common product and infrastructure choices; the table gives the reasons and links to the defining chapters.

```mermaid
flowchart TD
    Need["What must change?"] --> Facts{"Answers need private or fresh sources?"}
    Facts -->|Yes| RAG["RAG: chunk, hybrid retrieve, rerank, cite or refuse"]
    Facts -->|No| Behavior{"Tone, style, or reasoning pattern must change?"}
    Behavior -->|Yes| Tune["SFT / LoRA or DPO"]
    Behavior -->|No| Action{"Must the system take tool actions?"}
    Action -->|Yes| Agent["Agent harness: loop, registry, dispatcher, gates, sandbox, traces"]
    Action -->|No| Prompt["Prompt + structured output + evaluation"]
    Prompt --> Serve["Choose serving runtime by throughput, latency, and memory"]
    Tune --> Serve
    RAG --> Serve
    Agent --> Serve
```

*Figure 1: Architecture and serving decision flowchart routing requirements to RAG, fine-tuning, agents, prompting, and a serving runtime.*

| Requirement | Choose | Why | Chapter |
|---|---|---|---|
| Ground answers in a private, changing corpus | RAG with chunking, hybrid retrieval, reranking, and citation/refusal | Retrieval changes facts without retraining and exposes source evidence. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Change tone, format, or a reasoning pattern | SFT or LoRA fine-tuning | RAG changes facts; fine-tuning changes behavior. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Align to preference pairs without training a reward model | Direct preference optimization (DPO) | Optimizes a preference objective directly against reference-model log probabilities. | [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|09 RL]] |
| Optimize against a learned reward model | RLHF with PPO | Needed when you have preference data and a separate reward model; heavier and harder to stabilize. | [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|09 RL]] |
| Exact error codes, identifiers, or rare terms matter | BM25 plus dense retrieval fused with RRF | Dense embeddings treat exact codes as noise; keyword retrieval catches literals; ranks fuse cleanly. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Right passage is retrieved but not at rank 1 | Cross-encoder reranker over a wider candidate pool | Cross-encoders read query and document together for fine-grained ordering; set candidate pool `N` to at least `3×K`. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Query phrasing or multi-part question breaks retrieval | HyDE, multi-query rewriting, or decomposition | Rewriting expands lexical and semantic coverage before retrieval; pick the strategy by query shape. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| High-throughput batched serving with many concurrent requests | vLLM with continuous batching and paged KV cache | Schedules decode steps across requests and avoids contiguous KV memory fragmentation. | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Heavy shared prefixes across prompts | SGLang RadixAttention or prefix caching | Reuses computed prefix KV state across requests. | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| NVIDIA-specific latency optimization | TensorRT-LLM | Kernel fusion, quantization, and runtime optimizations for NVIDIA GPUs. | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Cut decode latency without changing model output | Speculative decoding such as EAGLE-3 | Draft cheap candidate tokens with a smaller model, verify them in parallel with the target model, and keep the accepted prefixes. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Prefill and decode contend for the same GPU | Disaggregated prefill/decode | Separate compute-bound prefill from memory-bound decode and scale each pool. | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Multiple providers, retries, or fallback routing | AI gateway and model router | Centralizes provider selection, fallback, credentials, and usage policy. | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Repeated queries should cost less | Prompt cache or semantic cache with tenant/model/version binding | Reuses computation safely only when identity and freshness constraints match. | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Model must call tools and act in a loop | Agent harness: loop contract, registry, dispatcher, gates, sandbox, traces | Reliability comes from the harness around the model: state, tools, budgets, approvals, verification. | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Consequential writes or shell commands | Deny-by-default tool firewall with request-bound single-use approvals and audit rows | Runtime policy and canonical containment bound blast radius; approvals bind exact operation and payload. | [[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones\|18 Projects]] |
| Long-running jobs must survive crashes | Durable execution or queue with activity replay and checkpoints | At-least-once delivery plus idempotent effects; resume from logged steps instead of rerunning tools. | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |
| Several specialized agents must coordinate | Supervisor, hierarchical, blackboard, or structured debate topologies | Make roles, shared state, and verification explicit; measure coordination overhead and failure modes. | [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |
| Retrieved or tool content may contain instructions | Treat all retrieved content as untrusted; use instruction hierarchy and a prompt-validator-executor split | Indirect prompt injection comes from documents, memory, and tool output, not only user text. | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| You need trustworthy evaluation | Deterministic metrics first, calibrated LLM judge second, human anchors for high stakes | Specs and held-out sets beat vibes; freeze judge model versions and report intervals. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Train a large model on limited memory | LoRA/QLoRA for adaptation; gradient checkpointing, AMP, accumulation, FSDP/ZeRO for pretraining | Trade compute for activation memory and shard parameters/optimizer state across devices. | [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Deploy on the edge or constrained device | Quantized smaller model with an edge runtime | Memory bandwidth and latency dominate; measure quality drop after quantization. | [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |

*Table 2: Architecture and serving decision matrix mapping requirements to mechanisms, rationale, and defining chapters.*

> [!tip] Expert corner
> Choose the cheapest mechanism that fixes the measured failure. Do not reach for fine-tuning when a chunker or reranker fixes retrieval recall, and do not add an LLM judge when a deterministic exact-match or unit test can decide the task. RAG for facts, fine-tuning for behavior, retrieval rewriting for query mismatch, reranking for ordering, and eval for proof.

The decision matrix below turns that principle into concrete choices, and the exam question checks whether you can apply it to an ordering problem.

> [!question]- Think first: A team has high Recall@k and low MRR, and their generation is faithful. What should they add or tune first?
> **Solution:** The right passage is being retrieved but ranked below the top position, so add a cross-encoder reranker and set the candidate pool `N` to at least `3×K`. Low MRR with good recall and faithfulness points to ordering, not coverage or generation; fine-tuning or query rewriting would not directly fix rank ordering.

## 3. Repository CLI and grader command cheatsheet

The project grader is `scripts/project_test.py`. It uses Python standard-library test runners, offline fixtures, and no model credentials for core stages. The repository toolchain baseline in `projects/README.md` is Python 3.12+, Node 22.18+ for TypeScript, `rustc` with edition 2021, and Go 1.23+ (some individual project READMEs state older minimums such as Python 3.10+). Install only the toolchains required by the project's language badges.

| Command | What it does |
|---|---|
| `python3 scripts/project_test.py <project-id> --list` | Print the title, level, hours, and stage table for one project. |
| `python3 scripts/project_test.py <project-id> --init <dir>` | Copy all stage starter files into a learner workspace without overwriting existing files. |
| `python3 scripts/project_test.py <project-id> --init <dir> --force` | Same as above, but overwrite existing files in the workspace. |
| `python3 scripts/project_test.py <project-id> --stage 1 --path <dir>` | Grade stages 1 through 1 cumulatively against the learner workspace. |
| `python3 scripts/project_test.py <project-id> --stage 3 --path <dir>` | Grade stages 1 through 3 cumulatively. |
| `python3 scripts/project_test.py <project-id> --stage 2 --only --path <dir>` | Grade only stage 2; useful for fast debugging; not valid with `--all`. |
| `python3 scripts/project_test.py <project-id> --all --path <dir> --strict` | Grade every stage with strict failure on skips and missing runtimes. |
| `python3 scripts/project_test.py <project-id> --all --path <dir> --strict --report completion.json` | Write the JSON completion evidence report with certificate eligibility. |
| `python3 scripts/project_test.py <project-id> --all --solution --strict` | Grade the reference solution; mode is `solution`, never certificate-eligible. |
| `python3 scripts/project_test.py --all --solution --strict --report project-results.json` | Grade every ready project reference solution and write an aggregate report. |
| `python3 scripts/project_test.py <project-id> --optional --strict --path <dir>` | Include optional framework comparison runners; missing dependencies fail in strict mode. |
| `python3 scripts/project_test.py <project-id> --stage 1 --path <dir> --verbose` | Show raw runner output to diagnose failures. |
| `node site/build-projects.js --strict` | Build the static project site and bundle lessons and recordings; strict mode validates figures. |
| `node --test site/test_projects_data.js site/test_project_certificates.js` | Run the project data and certificate site tests. |

*Table 3: Repository project-grader and site command cheatsheet for `scripts/project_test.py` and static site builds.*

The flagship project demos and input-driving commands are also part of the reference contract:

| Command | What it does |
|---|---|
| `python3 learning-artifacts/retrieval-evaluation-lab/cli.py projects/retrieval-evaluation-lab/examples/baseline.json projects/retrieval-evaluation-lab/examples/candidate.json projects/retrieval-evaluation-lab/examples/judgments.json --out retrieval-diff.json` | Compare baseline and candidate rankings on the published Orchard judgments and write query-level deltas. |
| `python3 projects/retrieval-evaluation-lab/solution/cli.py <baseline> <candidate> <judgments> --fail-on-regression` | Exit code 1 when any query has a negative NDCG delta. |
| `node learning-artifacts/agent-trace-debugger/cli.ts --input samples/trace.jsonl --baseline samples/before.jsonl --output trace.html --json trace.json` | Analyze JSONL spans, compare against a baseline, and write the HTML timeline plus JSON receipt. |
| `node learning-artifacts/agent-trace-debugger/cli.ts --format otlp --input samples/otlp.json --output otlp-trace.html --json otlp-trace.json` | Normalize the bounded OTLP JSON subset with BigInt nanoseconds and run the same analysis. |
| `rustc --edition=2021 learning-artifacts/tool-call-firewall/cli.rs -o learning-artifacts/tool-call-firewall/firewall` | Compile the Rust firewall CLI without Cargo. |
| `learning-artifacts/tool-call-firewall/firewall <root> <trusted-role> <request-id> read\|write <relative-path> [content-file] [--approve]` | Evaluate one call; writes require the `editor` role with `--approve`, and the CLI replays to prove single-use denial. |
| `python3 phases/19-capstone-projects/01-terminal-native-coding-agent/code/main.py` | Run the Phase 19 starter capstone demo. |
| `python3 learning-artifacts/tool-call-firewall/demo.py` or `python3 projects/tool-call-firewall/solution/demo.py` | Run the reference demo that compiles the CLI and exercises read, denied write, and approved write with replay denial. |

*Table 4: Flagship project demo and CLI commands for the retrieval-evaluation lab, agent-trace debugger, and tool-call firewall.*

When you parse the JSON report, these are the fields you can rely on: top level `schemaVersion`, `generatedAt`, `projects`, and aggregate `certificateEligible`; each project entry has `id`, `title`, `mode`, `optionalIncluded`, `manifestHash`, `selectedStages`, `stages`, `allStagesPassed`, and `certificateEligible`; each stage entry has `id`, `number`, `language`, `status` (`pass`, `fail`, `skip`), `tests`, `skippedTests`, `durationMs`, `reason`, and `runners`. Completion eligibility requires all declared stages selected, every stage `pass`, `tests > 0`, `skippedTests == 0`, and `mode == "learner"`.

> [!warning] Production trap: strict mode and stage selection
> `--stage N` grades `1..N`, not `N` alone; use `--only` to isolate one stage. `--all` cannot be combined with `--stage` or `--only`, and `--force` requires `--init`. A zero-test exit-zero run is a failure, and a `skip` is not a pass under `--strict`.

## 4. Symptom → root cause → fix triage

The 38 symptom rows that originally lived in this reference are consolidated, deduplicated, and assigned stable `AI-TR` identifiers in the unified [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]. Use the runbook for the full Symptom → Root Cause → Verification → Fix → Canonical Atom lookup across retrieval, tools, traces, approvals, serving, evaluation, and multi-agent failures.

> [!question]- Think first: A trace debugger run shows 100 ms wall time in both baseline and candidate, yet the candidate is worse. Which two values in the JSON receipt explain the regression?
> **Solution:** `report.comparison.token_delta` and `report.comparison.error_delta`: in the supplied samples the failed `draft` span rises from 100 to 300 tokens and becomes an error, so token delta is `+200` and error delta is `+1` while `wall_time_delta_ms` is `0`.

## 5. Glossary

The term-by-term A–Z glossary that originally lived here is merged with the course glossaries into the canonical [[AI/99_Meta/AI_Glossary|AI Glossary]]. Every entry is defined once with source attribution and linked from its defining course chapter or atomic concept.

## Key takeaways

- Metrics are contracts: precision uses the requested cutoff denominator, recall uses the positive-grade label count, NDCG normalizes against ideal ranked gain and guards zero, and perplexity rejects padding or sign mistakes.
- Architecture choices follow from requirements: RAG for facts, SFT/LoRA/DPO for behavior, hybrid retrieval plus reranking for evidence quality, gateways and serving engines for operations, and evals for proof.
- The repository grader is the single source of truth for project evidence: `--init` stages a learner workspace, `--stage N` is cumulative, `--strict` fails skips, `--solution` is instructor mode, and `--report` captures certificate eligibility.
- The three flagship projects encode three reusable engineering patterns: metric validation and query-level deltas, interval union for exclusive timing and trace regressions, and deny-by-default policy with request-bound single-use approvals.
- Failure triage is faster when you follow the observed symptom to its measured cause: denominator or guard bug, missing retrieval modality, wrong rank order, schema contract break, untrusted content, replay race, or unnormalized clock.
- The [[AI/99_Meta/AI_Glossary|AI Glossary]] is a routing index: every term points to the chapter or atomic concept that defines its mechanism, so you can refresh one concept without rereading a whole theme.
- Keep offline fixture evidence separate from production claims: passing local tests proves the contract on the supplied data, not universal production safety or quality.

## Chapter exam

**Pass bar:** answer at least 6 of 7 correctly without checking the tables. If you miss more, revisit [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] and reopen the linked defining chapters.

1. A retriever returns `["restore", "cafe"]` at cutoff `k = 3`, and the judgments are `{"restore": 3, "release": 1, "cafe": 0}`. Compute Precision@3 and Recall@3.

> [!success]- Show solution
> **Answer:** Precision@3 is `1/3` and Recall@3 is `1/2`. Only `restore` is a positive-grade hit; precision divides by `k = 3` even though two results were returned, and recall divides by the two positive-grade labels (`restore` and `release`).
> **Why:** The denominators measure different things: display usefulness and total relevant coverage. Zero-grade `cafe` is not relevant even though it has a judgment.

2. For the same judgments, what is `rr` if `ranking = ["cafe", "release", "restore"]` at `k = 3`, and why is `rr` unchanged if `ranking = []` at `k = 3`?

> [!success]- Show solution
> **Answer:** `rr = 1/2` because `release` is the first positive-grade hit at zero-based index 1, so `1/(1+1)`. An empty ranking returns `0.0` because the `next(..., 0.0)` fallback finds no relevant result.
> **Why:** Reciprocal rank depends only on the first relevant position; `cafe` has grade 0 and does not count.

3. A team sees high Recall@k, low MRR, and faithful generation. Which two changes from the decision matrix are most appropriate, and which one is not?

> [!success]- Show solution
> **Answer:** Add a cross-encoder reranker and widen the candidate pool `N` to at least `3×K`. Do not start with fine-tuning or generation-side prompting, because coverage and faithfulness are already good and the problem is ranking order.
> **Why:** Low MRR with good recall points to the right passage appearing below rank 1; reranking reorders candidates without changing coverage.

4. A crash leaves an agent run ready to rerun tool calls and LLM calls from the start. Which table row identifies the root cause and fix?

> [!success]- Show solution
> **Answer:** The symptom "crash reruns tools and re-bills LLM calls" points to a naive loop without activity logging or durable state. Fix it by logging each side effect as a replayable activity or checkpointing state after steps.
> **Why:** Durable execution replays logged results instead of re-executing committed effects, and idempotency keys plus single-use receipts protect side effects.

5. Which grader command produces strict learner completion evidence for all stages of a project, and which command grades the instructor reference instead?

> [!success]- Show solution
> **Answer:** `python3 scripts/project_test.py <project-id> --all --path <workspace> --strict --report completion.json` produces learner evidence. `python3 scripts/project_test.py <project-id> --all --solution --strict` grades the reference solution in `solution` mode, never certificate-eligible.
> **Why:** The report only marks `certificateEligible` when every stage is selected, passes with nonzero tests and zero skips, and `mode` is `learner`; `manifestHash` ties the evidence to the exact project manifest.

6. A tool-call approval was granted for request id `r1` with argument `notes.md`, then a retry arrives with request id `r1` but argument `secrets.md`. What should the firewall return, and what check prevents the write?

> [!success]- Show solution
> **Answer:** Return `Error::Conflict` and do not set `used` or write anything. The approval stores and compares the complete typed `Call` (id, role, tool, argument), and writes also compare exact content; `used` already true is another replay conflict.
> **Why:** Request ids are labels, not authorization proof. Binding the full request and payload prevents argument swapping and replay.

7. A JSONL trace contains `{"id": "root", "name": "run", "start": 0, "end": 100, "status": "ok", "tokens": 0}` and two children with ids `a` (`10..60`) and `b` (`40..90`). What are the root's exclusive time and the trace wall time?

> [!success]- Show solution
> **Answer:** The root's exclusive time is `20 ms`, and wall time is `100 ms`. Child union is `80 ms` (`(60-10) + (90-40) - overlap 20`), so `100 - 80 = 20`; wall time is the union of root intervals.
> **Why:** Parallel children overlap, so subtracting their summed durations would overcount waiting time; interval union merges overlaps before arithmetic.

## Build and experiment task

**Goal:** Reproduce the repository's strict reference verification across the three flagship projects, then deliberately trigger one triage-table failure and confirm the tooling exposes it.

1. From the repository root, grade each reference solution with strict mode and a JSON report:

```bash
python3 scripts/project_test.py retrieval-evaluation-lab --all --solution --strict --report ref-retrieval.json
python3 scripts/project_test.py agent-trace-debugger --all --solution --strict --report ref-trace.json
python3 scripts/project_test.py tool-call-firewall --all --solution --strict --report ref-firewall.json
```

2. Inspect each report JSON. Verify that every project entry has `"mode": "solution"`, every stage has `"status": "pass"`, `tests > 0`, `skippedTests == 0`, `stages` count equals `selectedStages` count, `allStagesPassed` is `true`, and `certificateEligible` is `false` because the mode is not `learner`.

3. Trigger a trace-tree failure from the triage table. Create `bad-trace.jsonl` in a temporary folder with a root span and a child whose `parent` is `"missing"`:

```bash
printf '%s\n' '{"id":"root","name":"run","start":0,"end":100,"status":"ok","tokens":0}' '{"id":"child","parent":"missing","name":"call","start":10,"end":20,"status":"ok","tokens":5}' > bad-trace.jsonl
node projects/agent-trace-debugger/solution/cli.ts --input bad-trace.jsonl --output bad.html
```

4. Observe that the CLI fails with `missing parent` instead of rendering a misleading timeline. Then correct the child's `parent` to `"root"`, rerun the CLI, and verify that `--json bad.json` writes a report whose `wallTime` is `100` and `rows` has two entries.

5. Trigger a retrieval regression from the same table. Copy `projects/retrieval-evaluation-lab/examples/candidate.json` to `candidate-restore-regressed.json` (it already reorders `restore` to `["old", "runbook"]`), and run:

```bash
python3 projects/retrieval-evaluation-lab/solution/cli.py projects/retrieval-evaluation-lab/examples/baseline.json candidate-restore-regressed.json projects/retrieval-evaluation-lab/examples/judgments.json --out regressed.json --fail-on-regression
echo $?
```

**Verification criteria:** all three reference reports show strict passing stages in solution mode and non-eligible certificates; the malformed trace exits nonzero with `missing parent`; the repaired trace renders and reports accurate timings; and the copied candidate exits `1` with `regressions: 1` and `deltas[0].query == "restore"` and a negative `delta_ndcg`.

## References

1. **Sebastian Raschka (2024).** *Build a Large Language Model (From Scratch).* Manning Publications. ISBN 978-1-63343-716-6 — Primary book source for tokenization, attention, GPT implementation, and fine-tuning foundations.
2. **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — Primary reference for evaluation, RAG, fine-tuning memory, inference serving, and production feedback loops.
3. **Shreya Shankar, Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4 — Primary reference for evaluation metrics, judges, and systematic improvement.
4. **Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021).** *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — Introduces low-rank adapter matrices for parameter-efficient fine-tuning.
5. **Stephen Robertson, Hugo Zaragoza (2009).** *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389. — Derives BM25 term scoring with term-frequency saturation and length normalization.
6. **Gordon V. Cormack, Charles L. A. Clarke, Stefan Buettcher (2009).** *Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods.* SIGIR 2009, 758–759. — Introduces reciprocal rank fusion for combining dense and lexical ranked lists.
7. **Woosuk Kwon, Zhuohan Li, Siyuan Zhuang et al. (2023).** *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. https://arxiv.org/abs/2309.06180 — Introduces paged KV-cache management and continuous batching.
8. **Tri Dao, Daniel Y. Fu, Stefano Ermon et al. (2022).** *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — Reduces attention memory traffic by tiling and online softmax.

**Next chapter:** Return to [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] to pick the next theme or revisit [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] to convert these references into a scheduled practice plan.
