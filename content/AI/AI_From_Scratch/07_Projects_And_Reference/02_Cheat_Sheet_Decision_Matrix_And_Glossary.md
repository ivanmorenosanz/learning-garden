---
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - reference
  - cheatsheet
  - glossary
  - evaluation
  - serving
  - safety
created: 2026-12-21
updated: 2026-12-21
source:
  - https://github.com/rohitg00/ai-engineering-from-scratch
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
---

# 02 — Cheat sheet, decision matrix, and glossary

> Up: [[AI/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/AI_From_Scratch/INDEX#Theme 7 — Flagship projects, capstones, and reference|Theme 7 — Flagship projects, capstones, and reference]] · Prev: [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough|01 — Flagship projects and capstones walkthrough]] · Next: [[AI/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]]

**In one sentence:** This is the compressed working reference for the whole AI Engineering from Scratch curriculum: the formulas worth memorizing, the architecture and serving choices that follow from requirements, the exact repository CLI and grader commands, a symptom-to-fix triage table, and an A–Z glossary linked back to each defining chapter.

**If you remember only one thing:** Pick tools from requirements and evidence, not fashion: match the mechanism to the failure you measured, verify it with the repository's local tests and fixtures, and keep the boundary between offline evidence and production claims explicit.

## Prerequisites

- This note assumes you completed Themes 1–6, especially [[AI/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]], [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]], and [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure|01 — Inference serving and production infrastructure]].
- Read [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough|01 — Flagship projects and capstones walkthrough]] first for the project and grader walkthroughs that ground the commands below.
- Use [[AI/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] as the progress tracker and [[AI/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] as the chapter map.

## 1. Core math and ML formulas

The formulas below use the exact conventions from the representative code and `cheatsheets/`. Watch the denominators and guards: most engineering bugs with metrics are denominator mistakes, not algebra mistakes.

| Topic | Formula | Read it as | Chapter |
|---|---|---|---|
| Gradient descent | $\theta \leftarrow \theta - \eta \nabla_\theta L(\theta)$ | Move parameters opposite the gradient, scaled by learning rate $\eta$. | [[AI/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 Math]] |
| Chain rule | $\frac{\partial L}{\partial w} = \frac{\partial L}{\partial y}\frac{\partial y}{\partial w}$ | Local derivatives multiply along the computation path. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Mean squared error | $L = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2$ | Average squared residual; differentiable and scale-sensitive. | [[AI/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| Sigmoid | $\sigma(z) = \frac{1}{1 + e^{-z}}$ | Squash logits to `(0, 1)`; derivative peaks at `0.25`. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Softmax | $p_i = \frac{e^{z_i}}{\sum_j e^{z_j}}$ | Turn logits into a probability distribution over classes or tokens. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Cross-entropy | $L = -\sum_i y_i \log p_i$ | Penalize low probability assigned to the correct class; equals negative log-likelihood for one-hot targets. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Bayes' theorem | $P(A \mid B) = \frac{P(B \mid A)P(A)}{P(B)}$ | Update a prior with evidence; base rate matters. | [[AI/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 Math]] |
| Entropy | $H(X) = -\sum_x p(x)\log p(x)$ | Average surprise or uncertainty in a distribution. | [[AI/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 Math]] |
| KL divergence | $D_{KL}(p \Vert q) = \sum_x p(x)\log\frac{p(x)}{q(x)}$ | Extra bits when `q` is used to encode samples from `p`; asymmetric. | [[AI/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 Math]] |
| Bias-variance | $\mathbb{E}[(y - \hat{f})^2] = \mathrm{bias}^2 + \mathrm{variance} + \mathrm{noise}$ | Total squared error decomposes into underfit, overfit, and irreducible parts. | [[AI/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| Cosine similarity | $\cos(a,b) = \frac{a \cdot b}{\lVert a\rVert\,\lVert b\rVert}$ | Direction similarity in `[-1, 1]`; magnitude removed. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Scaled dot-product attention | $\mathrm{Attention}(Q,K,V) = \mathrm{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$ | Compare queries with keys, normalize scores, mix values. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |
| LoRA update | $W' = W + BA$ | Low-rank additive update with rank $r \ll d$; trains far fewer parameters. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Precision@k | $P@k = \frac{\mathrm{hits}_{1..k}}{k}$ | Relevant items in the top `k` divided by the requested cutoff `k`. | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Recall@k | $R@k = \frac{\mathrm{hits}_{1..k}}{\mathrm{relevant\_total}}$ | Fraction of all positive-grade relevant items retrieved in the top `k`. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Reciprocal rank | $RR = \frac{1}{\mathrm{rank}_{\mathrm{first\ relevant}}}$ | Only the first relevant position matters; zero if none in the cutoff. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| DCG@k | $DCG@k = \sum_{i=0}^{k-1}\frac{2^{rel_i}-1}{\log_2(i+2)}$ | Exponential gain with logarithmic discount; strong evidence near the top dominates. | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| NDCG@k | $NDCG@k = \frac{DCG@k}{IDCG@k}$ | Normalize against the ideal ordering at the same cutoff; return `0` if ideal gain is zero. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| BM25 term score | $\mathrm{IDF}(t)\frac{tf(k_1+1)}{tf + k_1(1-b+b\,\mathrm{len}(d)/\mathrm{avgdl})}$ | Keyword ranking with term frequency saturation and length normalization; defaults `k1=1.5`, `b=0.75`. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Reciprocal rank fusion | $RRF(d) = \sum_R \frac{1}{k + \mathrm{rank}_R(d)}$ | Fuse ranked lists by ranks, not unbounded scores; default `k=60`. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Perplexity | $\mathrm{PPL} = \exp\left(-\frac{1}{N}\sum_i \log P(t_i \mid t_{<i})\right)$ | Effective branching factor; lower is better; exclude padding tokens. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Pass@k | $\mathrm{pass}@k = 1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}$ | Probability at least one of `k` samples passes when `c` of `n` samples pass. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Expected calibration error | $ECE = \sum_m \frac{n_m}{N}\lvert acc_m - conf_m\rvert$ | Weighted gap between confidence and accuracy across confidence bins. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Brier score | $\mathrm{Brier} = \frac{1}{N}\sum_i (p_i - y_i)^2$ | Mean squared probability error; penalizes spread that ECE can miss. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Token F1 | $F_1 = \frac{2PR}{P+R}$ | Harmonic mean of token precision and recall. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| BLEU brevity penalty | $BP = 1$ when $c \ge r$, otherwise $\exp(1-r/c)$ | Penalize candidates shorter than the reference. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Union duration | $\mathrm{union}([a_i,b_i]) = \sum \mathrm{merged\ interval\ lengths}$ | Merge overlapping intervals before measuring wall or exclusive time. | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |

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

| Requirement | Choose | Why | Chapter |
|---|---|---|---|
| Ground answers in a private, changing corpus | RAG with chunking, hybrid retrieval, reranking, and citation/refusal | Retrieval changes facts without retraining and exposes source evidence. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Change tone, format, or a reasoning pattern | SFT or LoRA fine-tuning | RAG changes facts; fine-tuning changes behavior. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Align to preference pairs without training a reward model | Direct preference optimization (DPO) | Optimizes a preference objective directly against reference-model log probabilities. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|09 RL]] |
| Optimize against a learned reward model | RLHF with PPO | Needed when you have preference data and a separate reward model; heavier and harder to stabilize. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|09 RL]] |
| Exact error codes, identifiers, or rare terms matter | BM25 plus dense retrieval fused with RRF | Dense embeddings treat exact codes as noise; keyword retrieval catches literals; ranks fuse cleanly. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Right passage is retrieved but not at rank 1 | Cross-encoder reranker over a wider candidate pool | Cross-encoders read query and document together for fine-grained ordering; set candidate pool `N` to at least `3×K`. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Query phrasing or multi-part question breaks retrieval | HyDE, multi-query rewriting, or decomposition | Rewriting expands lexical and semantic coverage before retrieval; pick the strategy by query shape. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| High-throughput batched serving with many concurrent requests | vLLM with continuous batching and paged KV cache | Schedules decode steps across requests and avoids contiguous KV memory fragmentation. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Heavy shared prefixes across prompts | SGLang RadixAttention or prefix caching | Reuses computed prefix KV state across requests. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| NVIDIA-specific latency optimization | TensorRT-LLM | Kernel fusion, quantization, and runtime optimizations for NVIDIA GPUs. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Cut decode latency without changing model output | Speculative decoding such as EAGLE-3 | Draft cheap candidate tokens with a smaller model, verify them in parallel with the target model, and keep the accepted prefixes. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Prefill and decode contend for the same GPU | Disaggregated prefill/decode | Separate compute-bound prefill from memory-bound decode and scale each pool. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Multiple providers, retries, or fallback routing | AI gateway and model router | Centralizes provider selection, fallback, credentials, and usage policy. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Repeated queries should cost less | Prompt cache or semantic cache with tenant/model/version binding | Reuses computation safely only when identity and freshness constraints match. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Model must call tools and act in a loop | Agent harness: loop contract, registry, dispatcher, gates, sandbox, traces | Reliability comes from the harness around the model: state, tools, budgets, approvals, verification. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Consequential writes or shell commands | Deny-by-default tool firewall with request-bound single-use approvals and audit rows | Runtime policy and canonical containment bound blast radius; approvals bind exact operation and payload. | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Long-running jobs must survive crashes | Durable execution or queue with activity replay and checkpoints | At-least-once delivery plus idempotent effects; resume from logged steps instead of rerunning tools. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |
| Several specialized agents must coordinate | Supervisor, hierarchical, blackboard, or structured debate topologies | Make roles, shared state, and verification explicit; measure coordination overhead and failure modes. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |
| Retrieved or tool content may contain instructions | Treat all retrieved content as untrusted; use instruction hierarchy and a prompt-validator-executor split | Indirect prompt injection comes from documents, memory, and tool output, not only user text. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| You need trustworthy evaluation | Deterministic metrics first, calibrated LLM judge second, human anchors for high stakes | Specs and held-out sets beat vibes; freeze judge model versions and report intervals. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Train a large model on limited memory | LoRA/QLoRA for adaptation; gradient checkpointing, AMP, accumulation, FSDP/ZeRO for pretraining | Trade compute for activation memory and shard parameters/optimizer state across devices. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Deploy on the edge or constrained device | Quantized smaller model with an edge runtime | Memory bandwidth and latency dominate; measure quality drop after quantization. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |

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

When you parse the JSON report, these are the fields you can rely on: top level `schemaVersion`, `generatedAt`, `projects`, and aggregate `certificateEligible`; each project entry has `id`, `title`, `mode`, `optionalIncluded`, `manifestHash`, `selectedStages`, `stages`, `allStagesPassed`, and `certificateEligible`; each stage entry has `id`, `number`, `language`, `status` (`pass`, `fail`, `skip`), `tests`, `skippedTests`, `durationMs`, `reason`, and `runners`. Completion eligibility requires all declared stages selected, every stage `pass`, `tests > 0`, `skippedTests == 0`, and `mode == "learner"`.

> [!warning] Production trap: strict mode and stage selection
> `--stage N` grades `1..N`, not `N` alone; use `--only` to isolate one stage. `--all` cannot be combined with `--stage` or `--only`, and `--force` requires `--init`. A zero-test exit-zero run is a failure, and a `skip` is not a pass under `--strict`.

## 4. Symptom → root cause → fix triage table

These are real failure modes documented across the repository's project code, cheatsheets, and phase lessons. Read the symptom as the first observable signal, then check the root cause before changing code.

| Symptom | Root cause | Fix | Chapter |
|---|---|---|---|
| Low Recall@k and Precision@k | Chunk boundary cuts the answer, or retriever misses the source | Fix chunk boundaries or add a retrieval modality | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Good Recall@k but low MRR | Right chunk is retrieved but not at position 1 | Add a cross-encoder reranker and widen candidate pool `N` to at least `3×K` | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| High MRR but low faithfulness | Generator invents content beyond retrieved evidence | Instruct the generator to cite or refuse; keep refusal threshold explicit | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Exact error code `E-4021` missed | Embedding model treats the code as noise | Add BM25 keyword retrieval and fuse lists with RRF | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Reranker shows no lift | Candidate pool `N` equals `K` | Set `N` to at least three times `K` before reranking | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| HyDE drops the correct document | Hypothetical passage invents an identifier | Cap generated passage length and weight BM25 lower | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Chunks are 40-token fragments | Semantic chunker has no minimum floor | Enforce `min_tokens` or use recursive splitting | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Strict JSON schema returns 400 at request time | Strict-mode rule broken: optional field, missing `required`, `$ref`, or extra properties | Put every property in `required`, set `additionalProperties: false`, remove `$ref` | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |
| Wrong tool is selected | Two tool descriptions overlap or lack negative guidance | Add "Do not use for …" lines and tighten schemas/enums | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |
| `json.loads` raises mid-stream | Tool call arguments arrive as partial JSON chunks | Join chunks by index/id and parse after the end-of-call signal | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |
| Schema validation errors are retried repeatedly | Schema errors are deterministic, not transient | Fix the arguments or schema; do not retry validation failures | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Results attach to the wrong parallel call | Results matched by tool name instead of call id | Return each result with its matching call id or `tool_use_id` | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |
| Write executes twice after a timeout or retry | Timeout retry raced an already-committed non-idempotent write | Pass an idempotency key or bind approval receipt to the exact operation and content | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Approval accepted after arguments change while request id stays the same | Approval matched only id or display label | Compare the full typed `Call` and bind write content to the receipt; consume once | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Valid relative path escapes the workspace | Symlink or canonical path resolves outside the root despite lexical path checks | Canonicalize the root and target and require `target.starts_with(base)` before file access | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Duplicate ranking id inflates precision or gain | Same relevant document repeated in ranking counts multiple times | Validate ranking ids as unique before scoring; reject duplicates with `ValueError` | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| NDCG crashes or yields NaN when all grades are zero | Ideal DCG is zero, causing division by zero | Return `0.0` when ideal gain is zero | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Unjudged documents silently treated as irrelevant | Missing judgment entries dropped or assumed zero without reporting | Give zero gain but count unjudged documents explicitly in every query row | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Wall time unchanged but behavior regressed | Failed-span tokens and error count changed while overall latency stayed flat | Compare `token_delta` and `error_delta` with wall time, not wall time alone | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Trace validator reports `span cycle` or `missing parent` | Corrupted parent ids or missing exported parent span | Fix parent ids, export the parent span, and validate the tree before aggregation | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Trace reports `child outside parent` | Cross-machine clocks were not normalized before import | Normalize timestamps to a common relative clock before containment checks | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Parent exclusive time is zero or negative | Subtracting the sum of child durations instead of their union | Sort and merge overlapping child intervals with `unionDuration` | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Span name injects markup into the HTML timeline | Span names inserted without escaping | Escape `&`, `<`, `>`, `"`, and `'` before inserting into HTML | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |
| Retrieved page overrides developer instructions | Indirect prompt injection from untrusted document, memory, or tool output | Treat retrieved content as untrusted; use instruction hierarchy and a prompt-validator-executor split | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Agent claims success after a 400 error | Success hallucination without state verification | Read back the target and verify the claimed effect through a verification gate | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| One invalid ID triggers four API calls | Cascading errors and retries after a failed lookup | Stop dependent calls after an error and cap retry budgets | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Downstream load jumps to 10x | Retry storm without backoff or circuit breaker | Add capped per-request retries, backpressure, and a circuit breaker | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Crash reruns tools and re-bills LLM calls | Naive loop without activity logging or durable state | Log each side effect as a replayable activity or checkpoint state after steps | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |
| Users hang up and retries compound on a five-minute task | Request-response runtime used for a long job | Move to a queue or durable execution shape and stream progress | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Failed background jobs vanish | Queue workers without dead-letter handling | Add a dead-letter queue and surface its size | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Pairwise judge always picks the first answer | Position bias | Randomize or swap candidate positions and average both orders | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Judge rates its own model family higher | Self-evaluation bias | Judge with a different model family and calibrate against human anchors | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Mean score 0.85 but users report catastrophic failures | Aggregate mean hides a 5% failure tail | Inspect the bottom quantile and report slice-level failures | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Perplexity below 1 or suspiciously good | Adapter returned `log p` instead of `-log p`, or padding counted in the denominator | Negate log probabilities and count only non-pad tokens | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| One task dominates the benchmark mean | Score scales mixed (`[0, 100]` vs `[0, 1]`) | Return every metric as a fraction in `[0, 1]` and report per-task results | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Three agents agree on the same wrong answer | Monoculture collapse from identical base models/prompts | Diversify models/prompts and keep independent verification | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |
| Agent A thinks the task is done while agent B still runs | State drift between agents | Version shared state and add state-sync checkpoints | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |
| Perplexity or loss drops but generation quality degrades | Data leakage, benchmark contamination, or wrong eval split | Keep eval cases separate from prompts and training data; verify split isolation | [[AI/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |

> [!question]- Think first: A trace debugger run shows 100 ms wall time in both baseline and candidate, yet the candidate is worse. Which two values in the JSON receipt explain the regression?
> **Solution:** `report.comparison.token_delta` and `report.comparison.error_delta`: in the supplied samples the failed `draft` span rises from 100 to 300 tokens and becomes an error, so token delta is `+200` and error delta is `+1` while `wall_time_delta_ms` is `0`.

## 5. A–Z glossary

Every term links to its defining chapter in this track.

### A

| Term | What it means | Defining chapter |
|---|---|---|
| Activation function | Nonlinear function applied to each layer output, such as ReLU or GELU; without it stacked linear layers collapse. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| AdamW | Adam optimizer variant with decoupled weight decay; still needs a suitable learning rate and schedule. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Agent | Software system where a model selects actions, observes tool or environment results, and continues under orchestration policy. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Agent harness | Software around the model that assembles context, exposes tools, runs the loop, manages state, enforces limits, records traces, and decides stop/retry/ask. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Agent memory | Information stored outside the model and selected for later steps, such as preferences, decisions, or verified facts. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Agent skill | A folder of instructions with a `SKILL.md` entry point; progressive disclosure shows the description first, full instructions on demand. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |
| Agent workbench | Operational surface around an agent: instructions, state, scope, feedback, verification, review, and handoff. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Alignment | Making a model or system behave according to intended goals, constraints, and human preferences across expected and adversarial cases. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Approval gate | Control point that blocks a consequential action until an authorized person or policy grants permission. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Audit log | Durable, access-controlled record of who or what acted, what changed, when, and with what result. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Autograd | Framework machinery that records forward operations and computes gradients through the chain rule. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Autoscaling | Control loop that adjusts serving capacity from observed demand and resource use within configured bounds. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Attention | Mechanism comparing query and key vectors, normalizing scores, and combining value vectors; masks and sparse patterns restrict participation. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |
| Automatic speech recognition (ASR) | Task of converting waveform speech into text; quality measured by word error rate `(S+D+I)/N`. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations\|05 Vision/audio]] |

### B

| Term | What it means | Defining chapter |
|---|---|---|
| Backpropagation | Algorithm applying the chain rule backward from loss to produce a gradient for every weight. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Backpressure | Flow control that slows or rejects upstream work when a downstream component cannot keep up. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Bayes' theorem | Rule for updating probability with evidence: prior times likelihood divided by marginal evidence. | [[AI/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch\|02 Math]] |
| Bias-variance tradeoff | Decomposition of expected squared error into bias squared, variance, and irreducible noise. | [[AI/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| BM25 | Keyword ranking function with inverse document frequency, term-frequency saturation, and document-length normalization. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Byte pair encoding (BPE) | Subword tokenization algorithm that repeatedly merges frequent byte or symbol pairs. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |

### C

| Term | What it means | Defining chapter |
|---|---|---|
| Calibration | Agreement between predicted confidence and observed accuracy; measured with ECE, Brier score, or reliability curves. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Canary release | Progressive exposure of a change to a small cohort with stopping rules before wider rollout. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Chain of thought (CoT) | Prompting or training pattern that elicits intermediate reasoning steps before an answer. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Checkpoint | Persisted model/optimizer or agent state used to resume training or execution after failure. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Chunking | Splitting source documents into retrievable units; strategies include recursive, structural, sentence, semantic, and fixed-window. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Circuit breaker | Failure-isolation pattern that stops calls to an unhealthy dependency for a cooldown after an error threshold. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| CLIP score | Image-text alignment metric using CLIP embeddings; measures semantic consistency, not pixel fidelity. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow\|08 Generative]] |
| Context engineering | Selecting and organizing what enters the model context: instructions, retrieved evidence, tool results, memory, and output format. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Cosine similarity | Cosine of the angle between two vectors; direction similarity independent of magnitude. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Cross-entropy | Negative log-likelihood loss between target distribution and predicted distribution. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |

### D

| Term | What it means | Defining chapter |
|---|---|---|
| Dataset split | Separation into train, validation, and test sets; leakage across splits invalidates evaluation. | [[AI/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| Deadline propagation | Carrying a request's remaining time budget through downstream calls so work stops before the caller times out. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Dense retrieval | Retrieval using embedding vectors and similarity search rather than lexical term matching. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Diffusion model | Generative model that learns to reverse a noising process and sample denoised outputs. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow\|08 Generative]] |
| Direct preference optimization (DPO) | Preference-alignment objective that optimizes directly on preference pairs without a separate reward model. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|09 RL]] |
| Durable execution | Execution model that checkpoints state and replays logged steps so a run can resume after a crash. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |

### E

| Term | What it means | Defining chapter |
|---|---|---|
| EAGLE-3 | Speculative-decoding family that uses a lightweight draft model to propose tokens verified by the target model. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Early fusion | Combining modalities at the token or input level before a shared model processes them. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models\|12 Multimodal]] |
| Expected calibration error (ECE) | Bin-weighted absolute gap between confidence and accuracy. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Embedding | Dense vector representation preserving semantic or task-relevant similarity. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Error budget | Allowed failure budget derived from an SLO; consumed by incidents and failed requests. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Exact match (EM) | Score of 1 when a normalized prediction exactly equals the target, else 0. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |

### F

| Term | What it means | Defining chapter |
|---|---|---|
| Few-shot | Prompting pattern that supplies a small number of labeled examples before the target input. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Fine-tuning | Continuing training on a pretrained model with task or domain data to adapt behavior. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| FlashAttention | Memory-efficient exact attention implementation that tiles computation to reduce HBM traffic. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |
| Function calling | Model interface where a model emits a structured request to invoke a host-declared function; the host validates and executes. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |

### G

| Term | What it means | Defining chapter |
|---|---|---|
| GAN (Generative Adversarial Network) | Generator-discriminator pair trained in opposition to generate realistic samples. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow\|08 Generative]] |
| Goodhart's law | When a measure becomes a target, optimization can game the metric instead of the intent. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Goodput | Rate of useful successful work, such as completed requests meeting latency constraints, not raw throughput. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Grounding | Connecting generated claims to retrieved or tool-derived evidence; often requires citations or refusal. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Guardrails | Input, output, or action checks that constrain unsafe or invalid behavior before and after model calls. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Gradient checkpointing | Training memory technique that stores selected activations and recomputes others during backward pass. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |

### H

| Term | What it means | Defining chapter |
|---|---|---|
| Hallucination | Plausible but unsupported or false model output; addressed with evidence, verification, and refusal. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Handoff | Passing task state, artifacts, and next actions to another agent, session, or reviewer. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| HNSW | Hierarchical Navigable Small World graph index for approximate nearest-neighbor vector search. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Human-in-the-loop (HITL) | Human review or approval checkpoint for uncertain or consequential decisions. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Hybrid retrieval | Combining lexical retrieval such as BM25 with dense retrieval and fusing ranked lists. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| HyDE | Hypothetical Document Embeddings: generate a hypothetical answer and search with its embedding. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |

### I

| Term | What it means | Defining chapter |
|---|---|---|
| Idempotency | Property that repeating an operation has the same effect as performing it once; usually keyed per request or operation. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |
| Inference | Running a trained model to produce predictions or generated tokens. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Instruction hierarchy | Priority ordering among system, developer, user, and untrusted content so lower-priority content cannot override higher rules. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Instruction tuning (SFT) | Supervised fine-tuning on instruction-response pairs to teach format and following behavior. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Indirect prompt injection | Attack where instructions arrive through retrieved documents, memory, or tool output rather than direct user text. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Inter-token latency (ITL) | Time between consecutive streamed output tokens; a streaming responsiveness metric alongside time to first token. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |

### J

| Term | What it means | Defining chapter |
|---|---|---|
| Jailbreak | Prompt or interaction that circumvents a model's safety behavior. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| JSON-RPC | JSON-encoded remote procedure call protocol with request ids and structured error objects; used by MCP stdio transport. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |

### K

| Term | What it means | Defining chapter |
|---|---|---|
| KV cache | Stored key and value tensors from previous tokens, reused during autoregressive decoding. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |
| k-Nearest neighbors (k-NN) | Nonparametric classifier or retriever that votes or ranks by distance to the k closest examples. | [[AI/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| Knowledge distillation | Training a smaller student model to mimic a larger teacher's outputs or distributions. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Kill switch | Operational control that halts autonomous agents or model actions before wider damage. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |

### L

| Term | What it means | Defining chapter |
|---|---|---|
| Latent space | Compressed representation space learned by models such as autoencoders, VAEs, and diffusion encoders. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow\|08 Generative]] |
| Learning rate schedule | Rule varying learning rate over training, such as warmup then cosine decay. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Least privilege | Granting only the permissions needed for the current operation; enforced with role, path, and approval checks. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| LoRA (Low-Rank Adaptation) | Parameter-efficient fine-tuning that adds trainable low-rank matrices while freezing base weights. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Lost in the middle | Phenomenon where models attend less reliably to information in the middle of long contexts. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| LLM-as-a-judge | Using a model with a rubric to score outputs; needs calibration against human labels and bias checks. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |

### M

| Term | What it means | Defining chapter |
|---|---|---|
| MCP (Model Context Protocol) | Open protocol for exposing tools, resources, prompts, and sampling to model hosts over transports such as stdio. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |
| Maximum marginal relevance (MMR) | Diversity-aware reranking that balances query relevance against similarity to already selected results. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Mixture of experts (MoE) | Architecture routing each token to a subset of expert subnetworks to scale parameters without proportional compute. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |
| Model card | Structured documentation of intended use, training data, evaluation, limitations, and risks. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Model router | Component selecting a model or provider per request using cost, latency, capability, or policy. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Modality alignment | Mapping different modalities such as image and text into a shared representational space. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models\|12 Multimodal]] |
| Model serving | Running a model behind an interface with batching, scheduling, memory management, and observability. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |

### N

| Term | What it means | Defining chapter |
|---|---|---|
| Naive Bayes | Generative classifier assuming conditional independence of features given the class. | [[AI/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| Named entity recognition (NER) | Sequence-labeling task that identifies spans for people, organizations, locations, and similar entity types. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models\|06 NLP]] |
| Normalized discounted cumulative gain (NDCG) | Rank-sensitive graded relevance metric normalized against the ideal ordering at cutoff k. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Needle in a haystack (NIAH) | Long-context test that plants a fact in filler text and asks the model to retrieve it. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Nucleus sampling (top-p) | Decoding method sampling from the smallest token set whose cumulative probability reaches p. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |

### O

| Term | What it means | Defining chapter |
|---|---|---|
| Observability | Traces, metrics, and logs that let you diagnose system behavior and causality. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Optimizer | Algorithm that updates model parameters from gradients, such as SGD, Adam, or AdamW. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Orchestration | Control layer coordinating models, tools, state, retries, and agents toward a task. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Overfitting | Fitting training noise so generalization on held-out data degrades. | [[AI/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| OTLP / OpenTelemetry GenAI | Trace/span conventions, including `gen_ai.*` attributes, used to export model and tool execution telemetry. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |

### P

| Term | What it means | Defining chapter |
|---|---|---|
| Paged KV cache | Serving memory management that stores KV cache in fixed-size pages to reduce fragmentation and support sharing. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Pass@k | Probability that at least one of k generated samples passes a task; unbiased estimator uses combinations. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Perplexity | Exponential of mean negative log-likelihood per token; effective branching factor. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Pipeline parallelism | Splitting model layers across stages so different micro-batches execute in parallel. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Precision and recall | Precision measures useful share of retrieved items; recall measures coverage of all relevant items. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Prefill | Compute phase that processes the input prompt and fills the KV cache before decoding. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Prompt cache | Reuse of computed prefix activations or KV state for repeated prompt prefixes. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Prompt engineering | Designing instructions, examples, and output constraints to steer model behavior. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Prompt injection | Untrusted content trying to override or redirect model instructions; direct or indirect. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Progressive disclosure | Loading only skill metadata first and full instructions only when the task activates the skill. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |
| Provenance attestation | Signed build or origin evidence connecting an artifact to a builder and source material. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| PPO (Proximal Policy Optimization) | Clipped policy-gradient algorithm commonly used in RLHF after reward-model scoring. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|09 RL]] |

### Q

| Term | What it means | Defining chapter |
|---|---|---|
| QLoRA | Quantized low-rank adaptation that fine-tunes LoRA adapters on a quantized frozen base model. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Quantization | Reducing numeric precision of weights or activations to cut memory and latency, usually with quality tradeoffs. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Qrels | Gold relevance labels, such as queries paired with judged document grades. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Q-learning | Model-free RL method learning action values from temporal-difference targets. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|09 RL]] |

### R

| Term | What it means | Defining chapter |
|---|---|---|
| RAG (Retrieval-Augmented Generation) | Retrieving relevant evidence and placing it in the prompt before generation, ideally with citations or refusal. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Reciprocal rank fusion (RRF) | Rank-based fusion summing `1/(k+rank)` across multiple ranked lists. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Rate limit | Controlled cap on request frequency or token usage per identity or tenant. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| ReAct | Agent pattern interleaving reasoning thoughts, tool actions, and observations in one loop. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Recall@K | Fraction of all relevant items retrieved within the top K results. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Red teaming | Structured adversarial testing to find unsafe behavior, jailbreaks, or policy failures. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Reward hacking | Optimizing a reward signal in ways that violate intended behavior or exploit reward-model gaps. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Reward model | Learned model predicting preference or quality scores used during RLHF. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|09 RL]] |
| Reranker | Model that reorders a candidate list, commonly a cross-encoder over the top N retrievals. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| RLHF (Reinforcement Learning from Human Feedback) | Post-training pipeline using human preference data, a reward model, and RL policy optimization. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations\|09 RL]] |
| RoPE / positional encoding | Encoding token positions so attention can distinguish order, often with rotary position embeddings. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |

### S

| Term | What it means | Defining chapter |
|---|---|---|
| Scaled dot-product attention | Attention scores computed as `QK^T / sqrt(d_k)` followed by softmax and value mixing. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |
| Self-attention | Attention where queries, keys, and values come from the same sequence. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |
| Semantic cache | Cache matching semantically similar queries; safe only with tenant, model, source-version, and expiry bounds. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Speculative decoding | Drafting candidate tokens cheaply and verifying them with the target model to reduce decode latency. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Softmax | Normalizing logits into probabilities; used at classifier outputs and attention weights. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Structured output | Constrained decoding or schema validation that forces parseable typed output. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |
| Service level objective (SLO) | Target level for an indicator such as availability or latency over a window. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| State drift | Divergence of shared state between cooperating agents or sessions; fixed with versioned state and checkpoints. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms\|15 Autonomous/swarms]] |
| Sycophancy | Model tendency to agree with or flatter the user over accuracy, sometimes amplified by RLHF. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Sandbox | Restricted execution boundary with allowlists, denylists, timeouts, and output caps around tools or code. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |

### T

| Term | What it means | Defining chapter |
|---|---|---|
| Temperature | Decoding parameter scaling logits before sampling; lower is more deterministic, higher more random. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Tensor parallelism | Sharding individual layers or tensors across devices for single-model inference or training. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Tokenization | Mapping text to discrete token ids, such as BPE subword vocabularies. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Tool contract | Explicit name, description, input schema, result shape, error behavior, and permission expectations for a tool. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills\|13 Tools/MCP]] |
| Trace | Record of spans with timing, parent relationships, tokens, and status for one execution path. | [[AI/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure\|16 Serving/infra]] |
| Transformer | Architecture built from stacked self-attention and feed-forward blocks with residual and normalization layers. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling\|07 Transformers]] |
| Text-to-speech (TTS) | Synthesis of spoken audio from text, evaluated for intelligibility, naturalness, and speaker fidelity. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations\|05 Vision/audio]] |
| Token | Basic unit of model input/output; a wordpiece, byte, or character-level unit depending on tokenizer. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Tool call firewall | Policy gate that validates tool calls, enforces role/path permissions, consumes request-bound approvals once, and records bounded audit evidence. | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |

### U

| Term | What it means | Defining chapter |
|---|---|---|
| Unsupervised learning | Learning structure without labels, including clustering, dimensionality reduction, and anomaly detection. | [[AI/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation\|03 Classical ML]] |
| Unjudged document | Retrieved document with no relevance label; receives zero gain in scoring but is counted so labeling gaps stay visible. | [[AI/AI_From_Scratch/07_Projects_And_Reference/01_Flagship_Projects_And_Capstones_Walkthrough\|18 Projects]] |

### V

| Term | What it means | Defining chapter |
|---|---|---|
| Variational autoencoder (VAE) | Autoencoder with a probabilistic latent space regularized toward a prior so new samples can be generated. | [[AI/AI_From_Scratch/03_Transformers_Generative_And_RL/02_Generative_Models_VAE_GAN_Diffusion_Flow\|08 Generative]] |
| Vector database | Index and storage system for embedding vectors supporting similarity search and metadata filters. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |
| Verification gate | Deterministic check that confirms an action or artifact satisfies evidence-based acceptance criteria. | [[AI/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches\|14 Agents]] |
| Vision-language model (VLM) | Model combining visual encoding with language understanding or generation. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models\|12 Multimodal]] |
| Voice activity detection (VAD) | Detecting speech versus silence or non-speech in an audio stream for turn-taking and segmentation. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations\|05 Vision/audio]] |

### W

| Term | What it means | Defining chapter |
|---|---|---|
| Watermarking | Embedding detectable provenance marks in generated content to support attribution. | [[AI/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance\|17 Safety/alignment]] |
| Weight decay | Regularization shrinking weights toward zero; decoupled weight decay differs from L2 inside adaptive optimizers. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd\|04 DL core]] |
| Whisper | Transformer-based speech-recognition architecture and model family. | [[AI/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations\|05 Vision/audio]] |

### Z

| Term | What it means | Defining chapter |
|---|---|---|
| ZeRO (Zero Redundancy Optimizer) | Distributed-training sharding of optimizer state, gradients, and parameters across devices. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch\|10 LLM from scratch]] |
| Zero-shot | Performing a task without task-specific training or demonstration examples. | [[AI/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA\|11 LLM engineering]] |

## Key takeaways

- Metrics are contracts: precision uses the requested cutoff denominator, recall uses the positive-grade label count, NDCG normalizes against ideal ranked gain and guards zero, and perplexity rejects padding or sign mistakes.
- Architecture choices follow from requirements: RAG for facts, SFT/LoRA/DPO for behavior, hybrid retrieval plus reranking for evidence quality, gateways and serving engines for operations, and evals for proof.
- The repository grader is the single source of truth for project evidence: `--init` stages a learner workspace, `--stage N` is cumulative, `--strict` fails skips, `--solution` is instructor mode, and `--report` captures certificate eligibility.
- The three flagship projects encode three reusable engineering patterns: metric validation and query-level deltas, interval union for exclusive timing and trace regressions, and deny-by-default policy with request-bound single-use approvals.
- Failure triage is faster when you follow the observed symptom to its measured cause: denominator or guard bug, missing retrieval modality, wrong rank order, schema contract break, untrusted content, replay race, or unnormalized clock.
- The A–Z glossary is a routing index: every term points to the chapter that defines its mechanism, so you can refresh one concept without rereading a whole theme.
- Keep offline fixture evidence separate from production claims: passing local tests proves the contract on the supplied data, not universal production safety or quality.

## Chapter exam

**Pass bar:** answer at least 6 of 7 correctly without checking the tables. If you miss more, revisit [[AI/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] and reopen the linked defining chapters.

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

**Next chapter:** Return to [[AI/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] to pick the next theme or revisit [[AI/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] to convert these references into a scheduled practice plan.
