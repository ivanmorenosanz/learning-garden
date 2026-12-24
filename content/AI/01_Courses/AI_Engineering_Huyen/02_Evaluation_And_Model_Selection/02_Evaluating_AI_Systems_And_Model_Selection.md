---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 4"
  - "Jimenez et al. (2023), SWE-bench: Can Language Models Resolve Real-World GitHub Issues?, arXiv:2310.06770"
  - "Es et al. (2023), Ragas: Automated Evaluation of Retrieval Augmented Generation, arXiv:2309.15217"
  - "Shankar et al. (2024), Who Validates the Validators?, arXiv:2404.12272"
  - "Zheng et al. (2023), Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, arXiv:2306.05685"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - model-selection
  - evaluation-pipeline
  - benchmarks
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 02 — Evaluating AI systems and model selection

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Theme: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering#Theme 2 — Evaluation methodology and model selection|Theme 2 — Evaluation methodology and model selection]] · Prev: [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges|01 — Evaluation methodology and AI judges]] · Next: [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense|01 — Prompt engineering and defense]]

> [!abstract] Abstract
> Selecting a foundation model and trusting its evaluation requires turning application requirements into measurable criteria before writing prompts or retrieval code [1]. This chapter defines four evaluation buckets—domain-specific capability, generation quality, instruction-following, and cost/latency—and maps each to concrete methods including MCQ benchmarks, functional correctness, factuality verifiers such as SelfCheckGPT, SAFE, and NLI entailment, and programmatic instruction checks like IFEval. It then compares commercial model APIs against self-hosted open-weight models across seven axes (privacy, data lineage, performance, functionality, cost, control, and edge deployment) and exposes the pitfalls of public benchmark suites: inter-benchmark correlation, aggregation distortion, and training-set contamination. Finally, it prescribes a three-step custom evaluation pipeline—component and end-to-end evaluation, a versioned rubric, and sliced plus bootstrapped statistical analysis—grounded in benchmark design such as SWE-bench [2] and RAG evaluation frameworks such as Ragas [3], with validation of evaluators against human labels [4][5].

**In one sentence:** Selecting the right foundation model and building a trustworthy evaluation pipeline requires defining clear application criteria first, navigating contaminated public benchmarks with skepticism, weighing API vs. self-hosting trade-offs across seven axes, and validating the pipeline itself with slicing and bootstrapping.

**If you remember only one thing:** Public benchmarks only filter out obviously bad models—you need your own sliced, bootstrapped evaluation pipeline to pick the *best* model for your actual application.

> [!info] New to evaluating AI systems?
> Imagine hiring a translator for a hospital. A language test score tells you whether the candidate speaks the language at all—it is a coarse filter. It does not tell you whether they handle medical terminology, follow a required report format, finish before a patient conference starts, or fit the hospital's budget. Building an AI evaluation pipeline is the same: first state the job requirements, then screen candidates cheaply, then test the shortlist on your own realistic cases.

## Prerequisites

- [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges|01 — Evaluation methodology and AI judges]] — perplexity, `pass@k`, lexical/semantic similarity, AI as a judge, and comparative evaluation.
- Agent-specific evaluation patterns (trajectories, tool-call grading, sandboxes) are expanded in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes|Agent Benchmarks and Archetypes]].
- Deep dives that pair with this chapter: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]] for model selection, routing, and cost-quality cascades, and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]] for turning the pipeline into automated regression gates.

```mermaid
flowchart TB
    R["Define application requirements<br/>domain, generation, instruction, cost/latency"] --> H["Filter hard constraints<br/>privacy, edge, latency SLA, budget"]
    H --> M["Choose hosting mode<br/>API vs. hosted open-weight vs. self-hosted"]
    M --> B["Screen smoke candidates with public benchmarks<br/>check correlation and contamination"]
    B --> S["Shortlist 2–4 models"]
    S --> P["Run custom evaluation pipeline<br/>slice data, bootstrap confidence, audit rubric"]
    P --> D["Select model and monitor regressions<br/>version dataset, rubric, judge, prompt, config"]
    D -->|"new model or provider update"| P
```

*Figure 1: The evaluation-driven model selection loop. Requirements and hard constraints come first, public benchmarks serve only as a coarse filter, and the custom sliced evaluation pipeline remains the decision gate and regression monitor [1].*

## 1. Evaluation-driven development and core criteria

Which is worse: an AI application that has never been deployed, or one running in production where nobody knows whether it works? Almost every experienced team says the latter—it costs money to maintain, creates silent risk, and is painful to retire.

**Evaluation-driven development** borrows from test-driven development (TDD): define **how** you will measure success *before* investing heavily in prompts, retrieval, or finetuning. Every application's criteria fall into four practical buckets (illustrated here with a legal-contract summarizer):

| Criteria bucket | Core question | Contract summarizer example | Common evaluation methods |
| --- | --- | --- | --- |
| **Domain-specific capability** | Does the model understand the subject? | Accurately interprets indemnity and termination clauses | Functional correctness (`pass@k`), efficiency/runtime (e.g., BIRD-SQL), close-ended MCQs (MMLU, AGIEval, ARC-C) |
| **Generation capability** | Are outputs accurate, coherent, and safe? | Summary is faithful to the contract and contains no fabricated clauses | Factual consistency (NLI, SAFE, SelfCheckGPT, AI judge), safety classifiers, toxicity benchmarks |
| **Instruction-following** | Does the output obey format and content rules? | Output is JSON with exactly 5 bullets under 200 words | Programmatic checks (IFEval), decomposed yes/no rubrics (INFOBench), persona/roleplay judges |
| **Cost and latency** | Is it fast and affordable enough to serve? | Total response under 3s and cost under \$0.005/contract | Token pricing, TTFT, TPOT/TBT, GPU memory footprint, Pareto frontier filtering |

*Table 1: Four evaluation criteria buckets with concrete examples and standard measurement methods [1].*

### Domain-specific capability

Non-coding domain skills are commonly tested with **multiple-choice questions (MCQs)**—in 2024, **75%** of tasks in EleutherAI's `lm-evaluation-harness` were MCQs (including MMLU, AGIEval, and ARC-C). MCQs are easy to grade against a random baseline (e.g., `25%` for 4 choices), but they test *recognition* rather than *generation* and can fluctuate sharply from tiny prompt formatting changes (like adding an extra space or the phrase `"Choices:"`).

For coding and SQL, functional correctness matters most, but **efficiency** and **readability** matter too. **BIRD-SQL** scores both execution accuracy and runtime efficiency relative to a ground-truth SQL query. Realistic repository-level coding benchmarks such as SWE-bench evaluate whether a model can resolve actual GitHub issues through executable tests [2].

### Generation capability: factual consistency and safety

Early natural language generation (NLG) focused heavily on *fluency* and *coherence*. Modern foundation models largely solve basic fluency, shifting attention to **factual consistency** (preventing hallucinations) and **safety**.

Factual consistency splits into two settings:

- **Local factual consistency:** Is the output supported by the *explicitly provided context* (e.g., a retrieved RAG chunk or source contract)? If the context says "the sky is purple" and the model outputs "the sky is purple," it is *locally* consistent—even if false in the real world.
- **Global factual consistency:** Is the output true against *open world knowledge* (e.g., general chatbots, market research)? Global consistency is much harder because you must first retrieve trusted sources and avoid the *absence of evidence fallacy*.

Three major verification techniques address factual consistency:

1. **Self-verification (SelfCheckGPT):** Generate $N$ extra answers to the same prompt; if they contradict the original answer, the original is likely hallucinated. Effective, but expensive ($N\times$ extra generation calls).
2. **Knowledge-augmented verification (SAFE):** Google DeepMind's Search-Augmented Factuality Evaluator runs four steps: (a) decompose the response into atomic claims, (b) rewrite each claim to be self-contained (resolve pronouns like `"it"`), (c) generate search queries for each claim, and (d) use an AI judge to check consistency with search results.
3. **Textual entailment / Natural Language Inference (NLI):** Classify a `(premise, hypothesis)` pair as **entailment** (supported), **contradiction** (inconsistent), or **neutral** (cannot tell). Small specialized scorers like `DeBERTa-v3-base-mnli-fever-anli` (184M parameters) run fast and cheaply without calling a frontier LLM.

Benchmarks like **TruthfulQA** (817 misconception-prone questions across 38 categories, human expert baseline `94%`) test resistance to common falsehoods.

**Safety** covers inappropriate language, harmful tutorials, hate speech, violence, stereotypes, and political/religious bias. You can run general-purpose AI judges, moderation APIs, or fast, cheap specialized toxicity classifiers (such as Perspective API or Llama Guard) and test against benchmarks like **RealToxicityPrompts** and **BOLD**.

Models hallucinate most heavily on **niche knowledge** (topics rarely seen during training) and **false-premise queries** asking about things that do not exist (e.g., *"What did Person X say about Event Y?"* when X never commented on Y). Always over-represent these two query patterns in your test suite.

### Instruction-following and roleplaying

A model can understand a domain yet still break your pipeline by ignoring formatting rules (e.g., replying `"HAPPY"` when asked to output only `POSITIVE`, `NEGATIVE`, or `NEUTRAL`). Two benchmarks illustrate how to evaluate instruction-following:

- **IFEval (Google):** Covers **25 automatically verifiable** instruction types (keyword inclusion/exclusion, word/paragraph/sentence counts, language, JSON format, bullet count). Easy to check with deterministic Python scripts.
- **INFOBench:** Expands beyond format into content, tone, and linguistic constraints by breaking each instruction into **yes/no rubric questions** (scored as fraction passed across all criteria, graded by humans or AI judges).

If your product involves **roleplaying** (NPCs, writing personas, companions), evaluate both **style** (catchphrases, tone) and **knowledge boundaries** ("negative knowledge"—ensuring a character does not reveal facts or spoilers they should not know), following patterns from **RoleLLM** and **CharacterEval**.

### Cost and latency as Pareto trade-offs

Balancing quality, latency, and cost is **Pareto optimization**: define **hard must-haves** (eliminate any model violating your latency SLA or budget) before picking the highest quality among the survivors.

Track distinct latency metrics—**Time to First Token (TTFT)**, **time per/between tokens**, and **total query time**—and remember that **API pricing scales linearly per token**, whereas **self-hosted GPU compute drops sharply in cost-per-token as utilization climbs** (an idle cluster costs almost the same serving 1M tokens/day as 1B tokens/day).

> [!question]- Think first: A RAG customer-support bot receives a retrieved policy chunk stating refunds take 14 business days (an outdated test policy), and the model replies "Refunds take 14 business days." Is this output locally factually consistent, globally factually consistent, or both?
> **Solution:** It is **locally factually consistent** with the provided context (entailment), even if **globally outdated**. For RAG systems, evaluating local consistency separately from retrieval quality lets you diagnose whether an error came from the generator (hallucination) or the retriever (stale document).

## 2. Model selection: build vs. buy and open vs. proprietary

Before comparing specific models, narrow your candidate pool by deciding **whether to use a commercial API or self-host an open-weight model** (or use a third-party API hosting an open-weight model). The routing and cascade decision tree that follows from this matrix is expanded in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]].

First, clarify terminology and licensing: most "open-source" models are actually **open-weight**—their weights are downloadable, but their training data is private. Always inspect the license for three questions:

1. Does it allow **commercial use**?
2. Are there **scale or usage caps** (e.g., Llama Community License's 700M MAU threshold)?
3. Does it allow using outputs for **synthetic data / model distillation** (training another model)?

### The seven-axis API vs. self-hosting decision matrix

| Axis | Model APIs (proprietary or hosted open) | Self-hosted open-weight models |
| --- | --- | --- |
| **Data privacy** | Data leaves your network; policy changes and accidental leaks are a risk (unless private cloud/VPC deployment) | Data stays inside your infrastructure |
| **Data lineage & IP** | Vendors may offer legal indemnification/certifications, though training data is usually opaque | Limited vendor legal protection; you carry copyright risk unless using fully open-data models |
| **Performance** | Frontier closed models typically lead the bleeding edge | Gap is shrinking, often "good enough," though lags slightly behind top proprietary models |
| **Functionality** | Out-of-the-box scaling, tool calling, structured outputs, guardrails—but often **no `logprobs`** | Full access to `logprobs`, activations, custom finetuning, and quantization—but you build the scaffolding |
| **Cost** | Usage-based API bills; low upfront engineering effort | Fixed GPU + **engineering/ops cost** to optimize, scale, and maintain SLAs |
| **Control & transparency** | Subject to rate limits, unannounced model updates, over-censoring refusals, and vendor shutdown risk | Freeze exact model versions forever; customize safety filters and avoid vendor lock-in |
| **On-device / edge** | Requires internet connectivity | Can run locally on-device or offline |

*Table 2: Seven-axis comparison of model APIs versus self-hosted open-weight models [1].*

**Bad:** Self-hosting a 70B model on day one because "API tokens feel expensive," before measuring whether your traffic volume even justifies a dedicated GPU cluster and serving engineer.

**Good:** Prototyping fast behind an OpenAI-compatible API abstraction layer to validate product value and collect evaluation data, then re-evaluating self-hosting once volume, privacy mandates, or custom finetuning requirements justify the engineering cost.

```mermaid
flowchart TD
    A["Define App Requirements"] --> B["Filter Hard Constraints (Privacy, Edge, Latency SLA, Budget)"]
    B --> C["Choose Hosting Mode (API vs. Hosted Open vs. Self-Hosted)"]
    C --> D["Screen via Public Benchmarks (Check Contamination & Correlation)"]
    D --> E["Shortlist 2-4 Candidate Models"]
    E --> F["Run Custom Evaluation Pipeline (Sliced & Bootstrapped)"]
    F --> G["Select Model & Track Regressions"]
```

*Figure 2: Model selection workflow from requirements to a shortlist and custom evaluation. Public benchmarks are a screening filter, not the final decision [1].*

## 3. Navigating public benchmarks and data contamination

With thousands of public benchmarks available (Google's BIG-bench alone bundles 214), **evaluation harnesses** like EleutherAI's `lm-evaluation-harness` (400+ benchmarks) and OpenAI `evals` help run standardized tests—though full runs are expensive (evaluating 30 models on HELM cost roughly **USD 80,000–100,000**). For production-grade harness architecture, CI gates, and layered checks, see [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]].

### Public leaderboards and benchmark correlation

Public leaderboards (Hugging Face Open LLM Leaderboard, Stanford HELM Lite) aggregate a subset of benchmarks—often skipping expensive coding or retrieval benchmarks for compute reasons. Watch out for two subtle traps:

- **Benchmark correlation:** On Hugging Face's earlier 6-benchmark suite, **ARC-C**, **MMLU**, and **WinoGrande** were strongly correlated (`0.87–0.90` Pearson correlation), effectively triple-counting general reasoning. Meanwhile, **TruthfulQA** correlated only moderately (`0.46–0.55`) with them—proving that better reasoning does not automatically yield better truthfulness.
- **Aggregation distortion:** Simple averaging treats an `80%` score on an easy benchmark identically to `80%` on a hard benchmark. Alternatives like HELM's **mean win rate** reduce scale distortion across tasks.

Treat public leaderboards purely as a **coarse filter** to shortlist 2–4 promising models—never as a final deployment decision.

### Data contamination (training on the test set)

**Data contamination** occurs when benchmark questions appear in a model's training data—usually unintentionally through web scraping, or indirectly when both train and test sets draw from the same textbook. A notorious satirical demonstration (*"Pretraining on the Test Set Is All You Need"*) trained a tiny 1M-parameter model on test sets to beat massive models.

Two common detection methods exist:

- **N-gram overlapping:** Flag an eval example as dirty if a long sequence (e.g., 13 consecutive tokens) also appears in the training corpus. Accurate, but expensive and requires training-data access.
- **Perplexity check:** Suspiciously low perplexity on a benchmark suggests memorization. Cheaper and works without training-data access, though less definitive.

In GPT-3's analysis, OpenAI found 13 benchmarks with at least 40% overlap with training data. Public benchmarks increasingly keep **private hold-out splits** to detect cheating and preserve signal.

| Detection method | Mechanism | Requires training data? | Cost | Reliability |
| --- | --- | --- | --- | --- |
| N-gram overlap | Flag examples sharing long token sequences (e.g., 13 tokens) with training corpus | Yes | High | High when corpus is available |
| Perplexity check | Look for suspiciously low PPL on benchmark examples | No | Low | Medium; false positives on formulaic text |
| Private hold-out split | Keep evaluation examples unreleased or rotated | Partial coordination | Moderate | Strongest long-term defense against memorization |

*Table 3: Data contamination detection methods and trade-offs [1].*

> [!warning] Technical rigor note: benchmark numbers are not transferable capabilities
> Two biases compound in public leaderboards: **contamination** inflates scores through memorization, and **benchmark correlation** double-counts one capability (ARC-C, MMLU, and WinoGrande at 0.87–0.90 Pearson) while leaving truthfulness, instruction-following, and domain grounding under-measured. Perplexity-based contamination checks are cheap but not definitive, and even de-contaminated benchmarks can disagree with your production prompt format. Always re-measure the shortlist on your own sliced hold-out set before committing to a model or a price increase.

Translate the benchmark-correlation warning into a concrete evaluation-budget decision.

> [!question]- Think first: Two benchmarks on your internal leaderboard have a Pearson correlation of 0.94 across your 10 candidate models, and running both doubles your evaluation bill. What should you do?
> **Solution:** Drop one (or down-weight both) so you do not double-count the same underlying capability and waste budget. Replace the redundant benchmark with an uncorrelated one targeting a separate failure mode—like truthfulness, instruction-following, or latency.

## 4. Designing your evaluation pipeline

Once you have shortlisted candidates, build a **repeatable custom evaluation pipeline** using three core steps—then continuously evaluate and iterate on the pipeline itself. Automated RAG metrics such as those proposed by Ragas illustrate how component-level faithfulness, answer relevance, and context relevance can be combined into a single report [3].

### Step 1: Evaluate all components in the system

Real-world AI systems combine multiple steps (routing, retrieval, generation, tool calling, guardrails). Evaluate **both** individual components (turn-based/component-level) and end-to-end outcomes (task-level). If a RAG chatbot answers incorrectly, you need to know whether retrieval missed the right chunk or the LLM ignored it.

### Step 2: Create an evaluation guideline and scoring rubric

Write an unambiguous rubric defining every criterion, score band, and failure example—and tie metrics to real business outcomes (resolution rate, retention, conversion) rather than vanity engagement metrics alone. This same guideline can later double as annotation instructions for finetuning datasets.

### Step 3: Define evaluation methods, slicing, and bootstrapping

Mix and match methods to balance cost and signal: for example, run a cheap specialized classifier on **100%** of production traffic, an expensive AI judge on **1%**, and daily human expert audits (e.g., LinkedIn manually reviewed up to 500 daily conversations) as your North Star. Use **`logprobs`** when available to measure prediction confidence.

**Slice your evaluation data** by subgroup (user tier, language, input length, traffic source, typos, out-of-scope queries) to uncover hidden weaknesses and avoid **Simpson's paradox**—where Model A beats Model B overall yet loses on *every individual subgroup*:

| Model | Group 1 accuracy | Group 2 accuracy | Overall accuracy |
| --- | --- | --- | --- |
| **Model A** | **93%** (81/87) | **73%** (192/263) | 78% (273/350) |
| **Model B** | 87% (234/270) | 69% (55/80) | **83%** (289/350) |

*Table 4: Simpson's paradox in evaluation slices. Model A wins in both subgroups (93% vs. 87% and 73% vs. 69%) yet loses overall (78% vs. 83%) because Model B's samples skew toward the easier Group 1 [1].*

Model B looks better overall (`83%` vs. `78%`) only because most of its samples fell into the easier Group 1!

To check whether your evaluation set is **large enough**, use **bootstrapping**: draw $M$ samples *with replacement* from your $M$-example eval set repeatedly, re-score the model each time, and inspect the spread. Wildly varying bootstrap scores mean your dataset is too small.

For comparing two models or prompts at **95% confidence**, OpenAI's rough rule of thumb is that **each 3× smaller score difference requires 10× more examples**:

$$n \approx 10 \left(\frac{0.30}{\Delta}\right)^2,$$

where $n$ is the approximate number of evaluation examples needed for 95% confidence and $\Delta$ is the score difference to detect (as a proportion). For example, $\Delta = 0.10$ gives $n \approx 90$ (~100), and $\Delta = 0.01$ gives $n \approx 9{,}000$ (~10,000).

| Score difference to detect | Approximate sample size needed (95% confidence) |
| --- | --- |
| `30%` | `~10` examples |
| `10%` | `~100` examples |
| `3%` | `~1,000` examples |
| `1%` | `~10,000` examples |

*Table 5: Sample-size scaling for detecting score differences at 95% confidence [1].*

As a reference point, the median benchmark in `lm-evaluation-harness` has **1,000** examples (mean `2,159`), and the Inverse Scaling prize recommends at least **300** examples (preferring `1,000+`).

### Evaluate and iterate on the pipeline itself

Continuously audit your pipeline with four questions:

1. **Right signals?** Do higher eval scores correlate with better user and business outcomes? Explicitly validate judge criteria against human labels rather than assuming the judge prompt is right [4].
2. **Reliable?** Do repeated runs agree (e.g., judge `temperature: 0` [5]), and is bootstrap variance low?
3. **Uncorrelated metrics?** Are you double-counting redundant benchmarks?
4. **Acceptable cost and latency?** Is eval overhead sustainable for both offline CI and online sampling?

Track every experiment variable—dataset version, rubric text, judge model, prompt, and sampling config—so changes to the evaluator are never confused with changes to the application.

> [!question]- Think first: Your new prompt scores 3% higher than the old prompt on a 100-example evaluation set. Should you ship it immediately?
> **Solution:** No—100 examples gives roughly 95% confidence only for detecting a **~10%** difference. A 3% gap on 100 samples is well inside sampling noise; expand your test set toward **~1,000 examples** (or run bootstrapping) before trusting that the gain is real.

## Build and experiment task

Design a mini **evaluation specification** (markdown doc or JSON config) for one AI application you plan to build:

1. Write 1 concrete criterion per bucket (domain-specific, generation/factual consistency, instruction-following, cost/latency hard constraint).
2. Define 3 data slices (e.g., `normal`, `niche/long`, `out-of-scope`).
3. Draft a **10-line YAML or JSON rubric** versioning your evaluator (`rubric_version`, `judge_model`, `temperature: 0`, `scoring_scale`, `pass_threshold`).
4. **Verification:** Confirm every subjective criterion pairs with a concrete yes/no or `1–5` rubric plus at least one failure example, and note the approximate sample size required for your target effect size.

## Key takeaways

- Practice **evaluation-driven development**: define domain, generation, instruction-following, and cost/latency criteria *before* building the application.
- Separate **local factual consistency** (supported by provided context) from **global factual consistency** (true in the open world); verify with NLI scorers, SAFE, SelfCheckGPT, or rubric-anchored AI judges.
- Evaluate instruction-following explicitly with programmatic checks (**IFEval**) and decomposed yes/no rubrics (**INFOBench**).
- Decide **API vs. self-hosting** across seven axes: data privacy, data lineage/IP, performance, functionality (especially `logprobs` and finetuning), API vs. engineering cost, control/versioning, and edge/on-device deployment.
- Public leaderboards suffer from **benchmark correlation** (double-counting reasoning) and **data contamination**; use them only to shortlist candidates, never as the final selection gate.
- Build a custom pipeline that grades both individual components and end-to-end tasks, **slices data** to avoid Simpson's paradox, and checks statistical reliability via **bootstrapping** and sample-size scaling (`3× smaller gap → 10× more samples`).
- Always audit and version-control the evaluation pipeline itself (rubric, dataset, judge model, prompt, temperature).

## Chapter exam

> Pass bar: Answer at least **6 of 8** correctly without opening solutions. Log your score and schedule D+1/D+3/D+7/D+16 reviews in [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00_Study_Plan]].

### Question 1

Explain the difference between **local factual consistency** and **global factual consistency**, and name one automated verification method for each.

> [!success]- Show solution
> **Answer:** Local consistency checks whether an output is supported by an explicitly provided context (verified with NLI/entailment models like DeBERTa or a groundedness AI judge). Global consistency checks whether an output is true against open-world knowledge (verified with search-augmented pipelines like SAFE or reference-free cross-checking like SelfCheckGPT).
>
> **Why:** Separating local from global consistency tells you whether a RAG error came from the generator inventing facts outside the retrieved text or from stale/incorrect retrieved documents.

### Question 2

How does **IFEval** differ from **INFOBench** when measuring instruction-following capability?

> [!success]- Show solution
> **Answer:** IFEval tests 25 deterministically verifiable format/length/keyword constraints (checked with code), whereas INFOBench tests broader content, style, and tone constraints decomposed into yes/no rubric questions (checked by humans or AI judges).
>
> **Why:** Programmatic checks are fast and exact but cannot grade subjective instructions like *"use a respectful tone for a young audience."*

### Question 3

Name two license questions you must check before adopting an open-weight model in a commercial product—even if its weights are freely downloadable on Hugging Face.

> [!success]- Show solution
> **Answer:** (1) Does the license allow commercial use, and are there scale/MAU caps (e.g., 700M MAU)? (2) Does the license allow using the model's outputs to train/distill other models or generate synthetic data?
>
> **Why:** "Open-weight" does not mean unrestricted; violating commercial or distillation clauses exposes your product to legal risk.

### Question 4

At low daily token volume, a commercial API is usually cheaper than self-hosting; at very high sustained volume, self-hosting often becomes cheaper per token. Why?

> [!success]- Show solution
> **Answer:** APIs charge linearly per token, while self-hosted GPU clusters have mostly fixed compute costs—so cost per token drops sharply as cluster utilization increases.
>
> **Why:** However, you must always factor in the nontrivial engineering and operations cost of scaling, optimizing, and maintaining reliable self-hosted inference SLAs.

### Question 5

What is **data contamination**, and compare **n-gram overlap** vs. **perplexity** for detecting it?

> [!success]- Show solution
> **Answer:** Data contamination occurs when benchmark examples appear in a model's training data, inflating scores via memorization. N-gram overlap (e.g., 13-token matches) is accurate but expensive and requires training-data access; perplexity checks spot suspiciously low PPL cheaply without training-data access, though with lower accuracy.
>
> **Why:** Most contamination happens unintentionally during large-scale web scraping, which is why private hold-out test splits are essential.

### Question 6

In Simpson's paradox (Section 4), Model A beats Model B on Group 1 (`93%` vs. `87%`) and Group 2 (`73%` vs. `69%`), yet Model B scores higher overall (`83%` vs. `78%`). How is that mathematically possible, and what practice catches it?

> [!success]- Show solution
> **Answer:** Model B was evaluated on a much larger proportion of the easier Group 1 samples (`270/350`) while Model A had mostly harder Group 2 samples (`263/350`). **Slice-based evaluation** catches it immediately.
>
> **Why:** Aggregated averages hide subgroup imbalances; evaluating on separate, well-defined slices exposes true model performance across user segments and difficulty levels.

### Question 7

Using OpenAI's rough rule of thumb, approximately how many evaluation examples do you need for 95% confidence to detect a **1%** improvement between two models?

> [!success]- Show solution
> **Answer:** Roughly **10,000 examples**.
>
> **Why:** The rule of thumb scales 10× in sample size for every 3× decrease in effect size (`30% ≈ 10`, `10% ≈ 100`, `3% ≈ 1,000`, `1% ≈ 10,000`).

### Question 8

Give two reasons why a high-ranking model on a public leaderboard might perform poorly on your internal RAG application.

> [!success]- Show solution
> **Answer:** (1) Public leaderboards may omit benchmarks for capabilities you depend on (such as retrieval-grounded faithfulness, structured YAML/JSON, or tool calling) and over-weight correlated reasoning benchmarks. (2) Data contamination or prompt mismatch can inflate public scores relative to your real production prompts and documents.
>
> **Why:** Leaderboards act as coarse filters for shortlisting candidates; only your custom sliced evaluation suite predicts production performance.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models*. O'Reilly Media. ISBN 978-1-098-16630-4. https://www.oreilly.com/library/view/ai-engineering/9781098166298/ — primary textbook; Chapter 4 defines evaluation-driven development, the seven-axis build-vs-buy matrix, benchmark traps, and the three-step evaluation pipeline.

[2] Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*. arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — introduces repository-level executable coding evaluation from real GitHub issues.

[3] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation*. arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — proposes reference-free component metrics (faithfulness, answer relevance, context relevance) for RAG pipelines.

[4] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences*. arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — shows how to validate and iteratively align LLM judge criteria with human preferences.

[5] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — documents judge biases and agreement properties that motivate fixed judge configurations and temperature-zero evaluation.

**Next chapter:** [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense|01 — Prompt engineering and defense]] — applying your new evaluation pipeline to systematically craft, test, and defend prompts in production.