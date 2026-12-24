---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 2"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Kaplan et al. (2020), Scaling Laws for Neural Language Models, arXiv:2001.08361"
  - "Hoffmann et al. (2022), Training Compute-Optimal Large Language Models, arXiv:2203.15556"
  - "Ouyang et al. (2022), Training language models to follow instructions with human feedback, arXiv:2203.02155"
  - "Rafailov et al. (2023), Direct Preference Optimization, arXiv:2305.18290"
  - "Holtzman et al. (2019), The Curious Case of Neural Text Degeneration, arXiv:1904.09751"
  - "Snell et al. (2024), Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters, arXiv:2408.03314"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - transformers
  - sampling
  - post-training
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 02 — Understanding foundation models

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Theme: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering#Theme 1 — Foundations and foundation models|Theme 1 — Foundations and foundation models]] · Prev: [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack|01 — Introduction to AI engineering and the stack]] · Next: [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges|01 — Evaluation methodology and AI judges]]

> [!abstract] Abstract
> A foundation model's capability, cost, and failure modes are determined by four linked design choices: training data distribution, transformer architecture and scale, post-training alignment, and decoding-time sampling [1]. This chapter reviews web-scale self-supervised pre-training and its documented multilingual imbalances, traces the transformer attention mechanism that split inference into compute-bound prefill and memory-bandwidth-bound decode [2], and presents scaling laws showing that compute-optimal training must balance parameters and tokens—Chinchilla's 70B model trained on 1.4T tokens outperformed much larger undertrained models [3][4]. It then explains how supervised finetuning and preference optimization—RLHF with PPO, DPO, and RLAIF—turn a raw completion model into an aligned assistant [5][6], and how temperature, top-k, and top-p/nucleus sampling shape logits into text [7], with test-time compute trading inference budget for accuracy [8] and constrained decoding enforcing syntactic structure. The chapter closes with the statistical origins of inconsistency and hallucination that motivate caching, grounding, and verification in production.

**In one sentence:** Every foundation model's strengths, blind spots, cost, and quirks trace back to four design choices: its **training data**, its **architecture and scale**, its **post-training alignment**, and its **sampling strategy**.

**If you remember only one thing:** Sampling is not just a minor API knob—it turns next-token probabilities into actual text, explains why AI is both creative and prone to inconsistency and hallucination, and is often the cheapest lever you have to improve production quality.

> [!info] New to foundation models?
> Think of a foundation model as a cook trained on every public recipe on the internet. The training data is the cook's life experience—if they never saw a recipe for your local dish, they will improvise it poorly. The architecture and scale are the size and layout of the kitchen. Post-training is the restaurant's house rules that turn a chaotic home cook into a polite line chef who follows customer requests. Sampling is how the chef chooses among several plausible next ingredients at each step: lower heat (temperature) makes choices predictable, higher heat makes them adventurous.

## Prerequisites

- [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack|01 — Introduction to AI engineering and the stack]] (tokens, vocabulary, autoregressive completion, self-supervision, pre-training vs. post-training).
- Basic comfort with exponents, logarithms, and percentages (intuition always precedes formulas below).
- Deep dives that pair with this chapter: [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]] for attention and KV-cache math, [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]] for RLHF/DPO/RLAIF mechanics, and [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]] for how tokenizers fragment text.

## 1. Training data: models only know what they see

A foundation model is shaped deeply by its training data distribution. If a language or specialized domain barely appears in pre-training data, a general-purpose model will perform poorly there regardless of how cleverly you prompt it.

```mermaid
flowchart LR
    D["Training data<br/>Common Crawl, code, multilingual text"] --> A["Architecture<br/>Transformer blocks, attention, MLP"]
    A --> P["Self-supervised pre-training<br/>98% of compute in InstructGPT"]
    P --> PT["Post-training<br/>SFT + RLHF / DPO / RLAIF"]
    PT --> S["Sampling<br/>temperature, top-k, top-p, min-p"]
    S --> APP["Application behavior<br/>quality, latency, cost, hallucination"]
```

*Figure 1: The foundation-model lifecycle from data to deployed behavior. Each stage constrains the next: data creates capability and gaps, architecture determines scaling and inference cost, pre-training builds general prediction, post-training shapes assistant behavior, and sampling converts probabilities into individual outputs [1][2][5].*

The most common public text source is **Common Crawl** (2–3 billion web pages crawled per month in 2022–2023) and filtered subsets such as Google's **C4** (Colossal Clean Crawled Corpus). Because the open web contains clickbait, misinformation, propaganda, and boilerplate, developers apply heuristics—for example, GPT-2 used only Reddit links with at least 3 upvotes. Still, curated smaller datasets can beat massive noisy ones: Gunasekar et al. (2023) trained a 1.3B-parameter model on 7B tokens of high-quality coding data that outperformed much larger general models on several coding benchmarks.

### Multilingual imbalances and the tokenization tax

English makes up **45.88%** of Common Crawl—nearly **8×** more than the second-most common language, Russian (**5.97%**). High-speaker languages like Punjabi (**113M** speakers, **0.0061%** of Common Crawl), Swahili (**0.0077%**), and Urdu (**0.0274%**) are severely underrepresented, creating a **world-population-to-Common-Crawl ratio** of 231× for Punjabi and 115× for Swahili (compared to 0.40× for English).

That imbalance hurts quality, safety, and cost simultaneously:

- **Quality gap:** On MMLU and math benchmarks (such as Project Euler), GPT-4 solves dramatically more problems in English than in low-resource languages like Telugu, Marathi, Burmese, or Amharic.
- **Safety gap:** NewsGuard found that ChatGPT-3.5 refused 6 of 7 misinformation prompts about China in English, yet complied on all 7 in simplified and traditional Chinese.
- **Tokenization tax:** Because tokenizers are optimized heavily for English, conveying the same meaning requires far more tokens in non-Latin scripts. On the MASSIVE dataset, median sentence length in GPT-4 tokens is **7** in English, **32** in Hindi, and **72** in Burmese—making Burmese roughly **10× slower and 10× more expensive** per equivalent message.

### Domain-specific gaps

General-purpose models know public coding, news, and everyday science well, but they struggle on private or specialized formats absent from the public web—such as protein sequences, DNA/RNA, X-rays, fMRI scans, or proprietary CAD/factory plans. That is why domain-specific models like **AlphaFold** (trained on ~100,000 protein structures), **BioNeMo**, and **Med-PaLM 2** exist.

**Bad:** Assuming a top-ranked English MMLU model will work cheaply and accurately in Burmese or on proprietary medical imaging.

**Good:** Benchmarking both accuracy and **tokens per equivalent prompt** in your target language and domain before choosing a model.

| Data factor | Mechanism | Observable symptom | Mitigation |
| --- | --- | --- | --- |
| Language imbalance | Low-resource languages hold tiny share of web text | Lower MMLU/math accuracy outside English; tokenization tax | Evaluate per language; budget extra tokens; consider multilingual-specific models |
| Domain absence | Specialized formats (proteins, scans, CAD) absent from web | Poor accuracy on private or scientific inputs | Use domain-specific models or retrieval/finetuning on domain data |
| Corpus noise | Clickbait, misinformation, boilerplate | Lower truthfulness; unsafe completions | Filtering heuristics, curation, and smaller high-quality datasets |
| Restricted data growth | Publishers block crawlers; synthetic text floods web | Future scaling bottleneck | Deduplicate, license data, prioritize proprietary feedback data |

*Table 1: Training-data imbalances and their downstream production consequences [1].*

> [!question]- Think first: Why does translating a user's low-resource language query to English, answering in English, and translating back often fall short?
> **Solution:** Two reasons: (1) the model still has to understand the low-resource language well enough to translate it accurately, and (2) translation loses nuance and cultural structure—for example, Vietnamese pronouns encode speaker relationships that collapse into generic `"I"` and `"you"` in English.

## 2. Modeling: architecture, scale, and bottlenecks

Once data is curated, model builders choose the **architecture** (how information flows through the network) and **scale** (parameters, training tokens, and compute).

### Why transformers replaced seq2seq RNNs

Before 2017, **seq2seq** models used recurrent neural networks (RNNs) to read input tokens one by one, compressing the entire input into a single final hidden state before decoding output tokens one by one. Think of it as answering questions about a 400-page book while only looking at a one-paragraph summary—plus waiting for every word to be read sequentially before reading the next.

The **transformer** architecture (*Attention Is All You Need*, Vaswani et al., 2017) removed RNNs entirely and relied on **attention**, which lets every token look back at *any* earlier token directly (like flipping to any page in the book) [2]. That split transformer inference into two distinct phases:

- **Prefill (parallel, compute-bound):** Processes all input prompt tokens in parallel and caches their key (`K`) and value (`V`) vectors.
- **Decode (sequential, memory-bandwidth-bound):** Generates output tokens one at a time, reusing the cached `K` and `V` vectors from earlier tokens.

### Attention intuitions and transformer anatomy

Inside each attention head, every token plays three roles: a **Query (`Q`)** asking what the current position is looking for, a **Key (`K`)** labeling what each earlier token contains, and a **Value (`V`)** carrying the actual information. The model scores `Q` against every `K` via a dot product, normalizes with softmax, and takes a weighted sum of the `V` vectors. The full scaled dot-product formula, multi-head derivation, and KV-cache memory analysis live in [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]].

The key production consequence is worth keeping in the chapter: in **multi-head attention**, the hidden dimension splits across parallel heads so the model tracks different relationships simultaneously—for example, Llama 2-7B has hidden dimension **4,096** across **32 heads**, giving each head dimension `4,096 / 32 = 128`. Because every previous token stores its own `K` and `V` vector in the **KV cache**, memory grows linearly with context length and attention computation grows quadratically with sequence length—making long contexts expensive.

Each **transformer block** pairs an attention module (`Q`, `K`, `V`, and output projection matrices) with an **MLP** (feedforward) module separated by a simple nonlinear activation like **ReLU** (`max(0, x)`) or **GELU**. Stacking these blocks between an **embedding layer** (token + position vectors) and an **unembedding / output head** yields the full model:

| Model | Blocks | Model dim | Feedforward dim | Vocab size | Context length |
| --- | --- | --- | --- | --- | --- |
| Llama 2-7B | 32 | 4,096 | 11,008 | 32K | 4K |
| Llama 2-70B | 80 | 8,192 | 22,016 | 32K | 4K |
| Llama 3-70B | 80 | 8,192 | 28,672 | 128K | 128K |
| Llama 3-405B | 126 | 16,384 | 53,248 | 128K | 128K |

*Table 2: Transformer scale configurations for representative Llama 2 and Llama 3 models [1]. Feedforward width and context length grow with scale, directly increasing KV-cache memory per token.*

### Alternatives to dense transformers

Because long-context attention is expensive, researchers developed alternatives aimed at linear-time sequence scaling:

- **RWKV:** An RNN-like architecture that trains in parallel and removes the hard theoretical context limit (though practical long-context recall still requires careful evaluation).
- **SSMs (S4, H3, Mamba):** State-space models that compress history into a fixed-size state so inference scales **linearly** rather than quadratically with sequence length.
- **Hybrid Transformer–Mamba (Jamba):** Interleaves transformer attention layers with Mamba and MoE layers to keep long-context quality high with a much smaller KV-cache footprint (52B total parameters, 12B active).

### Model size, sparsity (MoE), and Chinchilla scaling laws

Three numbers summarize a model's scale:

1. **Parameters** (proxy for learning capacity).
2. **Training tokens** (proxy for how much data the model saw—note that 1 epoch over 1T tokens is 1T training tokens; 2 epochs is 2T).
3. **FLOPs** (floating-point operations—proxy for total training compute).

> [!important] FLOPs vs. FLOP/s
> **FLOPs** (plural) measures total work required for a training run. **FLOP/s** (often written FLOPS) measures hardware speed. For example, GPT-3-175B required roughly `3.14 × 10^23` FLOPs. On 256 H100 NVL GPUs (60 TFLOP/s peak each, or `5.2 × 10^18` FLOPs/day), ideal 100%-utilized training would take ~236 days. At realistic **70% utilization** and **\$2/H100/hour**, training costs roughly `$2 × 256 × 24 × 236 / 0.7 ≈ $4.14 million`.

For a first-order estimate, the compute budget follows

$$C_{\text{train}} \approx \frac{6 N D}{\text{MFU}},$$

where $C_{\text{train}}$ is total FLOPs, $N$ is the number of active parameters, $D$ is the number of training tokens, the factor $6$ approximates forward plus backward passes per parameter-token pair, and $\text{MFU}$ is model FLOPs utilization (0 to 1). This scaling shows why minimizing wall-clock training time and minimizing total compute can favor different model sizes when inference cost is included [3][4].

Memory back-of-the-envelope: a **7B-parameter** model stored in 16-bit precision (2 bytes per parameter) needs at least **14 GB** of GPU memory just for weights (actual inference memory is higher once KV cache and activations are added).

However, raw parameter count can mislead you in **sparse** architectures like **Mixture of Experts (MoE)**. Mixtral 8x7B stores **46.7B** total parameters across 8 experts (some shared), but routes each token through only **2 active experts**—giving it the compute cost and speed of a **12.9B** dense model.

Scaling laws (especially DeepMind's **Chinchilla** study, 2022) showed that earlier models like GPT-3 (175B params, 300B tokens) and Gopher (280B params, 300B tokens) were **undertrained** for their size. Compute-optimal training balances model size and data—Chinchilla trained a **70B** model on **1.4 trillion tokens** (~20 tokens per parameter) and outperformed much larger undertrained models [3]. Newer families like Llama 3 push even further past Chinchilla-optimal training (15T tokens) to make *inference* cheaper with smaller weights.

### Scaling bottlenecks: data and electricity

Two physical bottlenecks constrain further orders-of-magnitude scaling:

- **Public human text:** Training dataset sizes grow far faster than new human-written web data. Worse, web publishers are locking down access—between 2023 and 2024, **45%** of C4 became restricted via Terms of Service or crawling blocks, and synthetic AI-generated content is flooding the open web.
- **Electricity:** Data centers already consume an estimated **1–2%** of global electricity, projected to rise toward **4–20%** by 2030. Power availability—not just chip design—caps how quickly clusters can scale.

> [!question]- Think first: Why does Mixtral 8x7B need ~93+ GB of VRAM at 16-bit precision even though its inference speed resembles a ~13B dense model?
> **Solution:** Because all **46.7B** total parameters must remain loaded in memory to route any given token (`46.7B × 2 bytes ≈ 93.4 GB`), even though only **12.9B** active parameters execute matrix multiplications for each token.

## 3. Post-training: taming the completion machine

A pre-trained base model is like an untamed library of internet text ("a web page, not a helpful assistant"). Post-training—which uses only a tiny fraction of compute (roughly **2%** for InstructGPT vs. **98%** for pre-training [5])—shapes that raw capability into a safe, instruction-following assistant in two stages.

```mermaid
flowchart LR
    PT["1. Self-supervised pre-training<br/>(98% compute)<br/>Raw next-token completion"]
    SFT["2. Supervised finetuning (SFT)<br/>(prompt, response) demos<br/>Behavior cloning for chat"]
    PREF["3. Preference finetuning<br/>RLHF / DPO / RLAIF<br/>Align to human preference"]
    OUT["Aligned assistant model<br/>Helpful, safe, conversational"]

    PT --> SFT --> PREF --> OUT
```

*Figure 2: The three-stage post-training pipeline. Pre-training builds general next-token prediction; SFT clones demonstration behavior; preference finetuning optimizes which response humans prefer [1][5][6].*

### Supervised finetuning (SFT)

If you feed `"How to make pizza"` to a raw base model, it might append `"for a family of six?"` or another question. **SFT** fixes this via *behavior cloning*: training on high-quality `(prompt, response)` **demonstration data** across Q&A, summarization, extraction, and coding.

Because good demonstrations require reasoning and fact-checking, ~90% of InstructGPT's labelers held at least a college degree [5]. Creating a single long `(prompt, response)` pair can take 30 minutes and cost ~USD 10–25—so **13,000** InstructGPT pairs cost ~USD 130,000 before recruiting and quality control.

### Preference finetuning: RLHF, DPO, and RLAIF

Demonstration data teaches *how* to converse, not *which* response humans prefer—especially for safety, tone, and controversial topics where universal consensus does not exist.

**RLHF (Reinforcement Learning from Human Feedback)** works in two steps:

1. **Train a reward model (RM):** Scoring a single response directly (**pointwise evaluation**) is noisy—one labeler gives 5/10, another 7/10. Instead, labelers compare pairs `(prompt, winning_response, losing_response)`. Even with pairwise ranking, InstructGPT's inter-labeler agreement was ~**73%** (and Llama 2 paid ~\$3.50 per comparison vs. ~\$25 per written response) [1][5]. The RM learns to assign a higher scalar score to the winning response than the losing response; the pairwise ranking loss and PPO loop are derived step by step in [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]].
2. **Optimize the SFT policy:** Using **PPO (Proximal Policy Optimization)**, the model generates responses to prompts and updates weights to maximize the reward model's score.

To avoid the complexity of training a separate reward model and running PPO, newer pipelines often use **DPO (Direct Preference Optimization)** (used by Llama 3) [6] or **RLAIF (RL from AI Feedback)** where a strong model replaces human preference rankers.

You do not always need PPO to benefit from a reward model. Teams like Stitch Fix and Grab use **best-of-N**: generate $N$ candidate outputs from the SFT model and let the reward model pick the highest-scoring one.

## 4. Sampling: logits, randomness, and the probabilistic nature of AI

At each decoding step, a language model does **not** directly output a word. It outputs a vector of raw, unnormalized scores called **logits** (one per token in the vocabulary). A **softmax** layer converts those logits into probabilities that are non-negative and sum to 1:

$$p_i = \text{softmax}(x_i) = \frac{e^{x_i}}{\sum_j e^{x_j}}$$

Here $x_i$ is the logit for token $i$ in the vocabulary, $j$ indexes all vocabulary tokens, $e^{x_i}$ exponentiates the logit to make it positive, and $p_i \in [0, 1]$ is the resulting probability with $\sum_i p_i = 1$.

Because multiplying tiny probabilities across long sequences causes floating-point **underflow** (rounding down to 0), APIs and evaluators work with **logprobs** ($\log p_i$), which turn products into sums.

### Key sampling parameters

- **Greedy sampling (`temperature = 0`):** Always picks the single highest-logit token (`argmax`). Maximally consistent, often boring or repetitive for open-ended writing.
- **Temperature ($T$):** Divides every logit by $T$ before softmax ($x_i / T$). Lower $T$ sharpens the distribution toward the top token; higher $T$ flattens it so rarer tokens appear more often.
  - **Worked example** with two logits `[1, 2]`:
    - At $T = 1.0$: probabilities are `[0.27, 0.73]` (picks B 73% of the time).
    - At $T = 0.5$: logits become `[2, 4]`, probabilities sharpen to `[0.12, 0.88]` (picks B 88% of the time).
    - As $T \to 0$: B approaches 100%.
- **Top-k:** Keeps only the $k$ highest-logit tokens (e.g., 50–500) before running softmax, reducing compute while filtering out long-tail nonsense.
- **Top-p (nucleus sampling):** Dynamically selects the smallest set of top tokens whose cumulative probability reaches $p$ (typically `0.9–0.95`). For yes/no questions it keeps ~2 tokens; for open brainstorming it keeps many more [7].
- **Min-p:** Drops any token whose probability falls below a minimum threshold before sampling.
- **Stopping conditions:** Maximum token limits or stop sequences (such as `<EOS>`). Too short truncates JSON mid-bracket; too long wastes latency and money.

| Control | What it changes | Typical range | Production effect | Failure mode when misconfigured |
| --- | --- | --- | --- | --- |
| Greedy (`T = 0`) | Picks `argmax` logit | `T = 0` | Highest repeatability | Repetitive, bland text; still not bit-exact across servers |
| Temperature $T$ | Scales all logits before softmax | `0–1.5` | Lower = focused; higher = diverse | Too high yields incoherence; too low yields loops |
| Top-k | Fixed candidate count | `50–500` | Filters long tail; reduces compute | Too small on open tasks; too large on sharp prompts |
| Top-p (nucleus) | Smallest cumulative-probability set | `0.9–0.95` | Adaptive to model confidence | Cuts valid rare tokens if combined carelessly with low $T$ |
| Min-p | Probability floor | Model-specific | Removes unlikely tokens | Threshold must be tuned per model |
| Stop conditions | Maximum tokens or stop strings | Task-dependent | Controls latency/cost and format | Truncated JSON or runaway token spend |

*Table 3: Decoding controls and their trade-offs. Temperature, top-k, top-p, and min-p are applied together in the API's sampling pipeline, so tune them as a joint configuration rather than independently [1][7].*

### Test-time compute: spending inference to beat size

Instead of sampling once, **test-time compute** generates $N$ candidate outputs (often varying temperature for diversity) and selects the best using [8]:

- **Average logprob** (dividing total logprob sum by sequence length so shorter answers are not unfairly favored), or
- **A reward model / verifier** (OpenAI found math verifiers matched roughly a **30× parameter increase**, turning a 100M model with a verifier into the equivalent of a 3B model without one).

Average logprob for a candidate of length $L$ is

$$\overline{\log p} = \frac{1}{L} \sum_{t=1}^{L} \log p(x_t \mid x_{<t}),$$

where $L$ is the number of generated tokens, $x_t$ is token $t$, and $x_{<t}$ is the preceding context. Because every $\log p$ term is negative, dividing by $L$ removes the length penalty that otherwise always favors short outputs.

Scaling test-time compute improves quality dramatically, though cost multiplies with $N$ and over-optimizing against a verifier can eventually degrade quality (OpenAI saw gains peak around 400 samples in one experiment).

### Structured outputs: from bandages to guarantees

Applications frequently need valid JSON, YAML, regex matches, or enum labels. You can enforce structure across five levels (from lightest to strongest):

1. **Prompting:** Clear schema instructions (fast, but never 100% guaranteed).
2. **Post-processing:** Cheap defensive parsers (LinkedIn raised valid YAML output from **90% to 99.99%** by fixing common mistakes).
3. **Test-time compute:** Retry until valid (adds latency and cost).
4. **Constrained sampling:** Mask out every logit that violates the target grammar/finite-state machine at each token step—guarantees syntactic validity (though it can add slight latency and does not guarantee factual content).
5. **Finetuning:** Train on formatted examples, or append a classification head for fixed-class tasks.

### Inconsistency and hallucination

Sampling makes AI **probabilistic**, not deterministic. That randomness powers creativity, yet creates two painful production failures:

- **Inconsistency:** The same prompt yields different answers (like essay scoring shifting from `3/5` to `5/5`), or a tiny wording change causes a huge output swing. Fixing `temperature = 0`, `top_p`, and a random `seed` helps—though hardware differences and floating-point variance across API servers can still break 100% determinism.
- **Hallucination:** Producing confident outputs ungrounded in fact. Two complementary hypotheses explain why it happens:
  1. **Self-delusion / snowballing (Ortega et al., 2021; Zhang et al., 2023):** Because the model cannot distinguish *user-given facts* from *tokens it just generated*, a single wrong early token snowballs into fabricated justifications.
  2. **Mismatched internal knowledge (Gao / Schulman):** During SFT, models imitate labeler answers that rely on knowledge the model lacks—effectively training the model to bluff. Asking for concise answers, explicit citations, or `"I don't know"` when unsure helps mitigate it, though InstructGPT actually showed RLHF slightly *increased* hallucinations compared to SFT alone even as humans preferred the RLHF model overall.

> [!warning] Technical rigor note: constrained decoding and seeds do not guarantee correctness
> Constrained sampling guarantees only **syntactic** validity: its logit mask enforces the grammar, not whether the facts or values inside the JSON are right. Likewise, `temperature = 0` plus a fixed `seed` does not guarantee bit-identical output across provider deployments—batched GPU kernels, mixed-precision arithmetic, and silent model updates can change logits. Production systems that need semantic reliability must add schema validation, post-generation checks, grounding, and output caching on top of syntactic constraints.

That constrained-decoding warning sets up a related question about reproducibility under fixed sampling parameters.

> [!question]- Think first: If you set `temperature = 0` and fix `seed = 42` on a hosted LLM API, will you always get byte-for-byte identical outputs forever?
> **Solution:** No. Even with fixed sampling parameters and a seed, distributed hardware differences, floating-point non-determinism, batching changes, and silent provider updates can still cause occasional divergence. Cache outputs whenever exact repeatability is required.

## Build and experiment task

Run a quick **sampling and structured-output lab** using any local or API model you have access to:

1. Send the same short creative prompt 5 times at `temperature = 0`, 5 times at `temperature = 0.7`, and 5 times at `temperature = 1.3`. Record how many unique outputs appear at each setting.
2. Send an extraction prompt asking for strict JSON (`{"name": str, "priority": "low"|"medium"|"high"}`) 10 times: first with prompting only, then with JSON mode or constrained sampling (if supported). Measure valid-parse rate.
3. Translate one 2-sentence English message into a non-Latin script language (such as Hindi, Arabic, or Japanese) and compare token counts using a tokenizer tool to observe the **tokenization tax** directly.

**Verification criteria:** You have a small table comparing unique outputs across temperatures, JSON parse rate before vs. after constraints, and exact token-count ratio between English and your second language.

## Key takeaways

- Training data imbalances directly cause **multilingual quality gaps**, **safety gaps**, and a **tokenization tax** (e.g., ~10× more tokens for Burmese than English in GPT-4).
- Transformers replace sequential RNNs with **attention**, enabling parallel **prefill** but leaving sequential **decode** and a growing **KV cache**; SSMs (like Mamba) and hybrids (like Jamba) target linear-time scaling.
- Model scale depends on **parameters**, **training tokens**, and **FLOPs**; MoE models (like Mixtral 8x7B) decouple total memory footprint from active compute per token.
- **Chinchilla scaling laws** balance parameters and tokens; future scaling faces real bottlenecks in **restricted public data** and **global electricity**.
- Post-training uses **SFT** (behavior cloning) and **preference finetuning** (RLHF/PPO, DPO, RLAIF) to turn a raw completion model into a safe, helpful assistant.
- **Sampling** (`temperature`, `top_k`, `top_p`, `min_p`) shapes logits into text; **constrained sampling** enforces grammar validity, and **test-time compute** trades inference budget for higher accuracy.
- **Inconsistency** and **hallucination** arise from probabilistic generation, self-delusion snowballing, and SFT knowledge mismatch—design workflows with caching, grounding, and verification rather than assuming determinism.

## Chapter exam

Pass bar: answer at least **6 out of 8** correctly without peeking. Track your score in [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00_Study_Plan]].

### Question 1

An app handles customer messages in both English and Burmese using a token-billed API. If average English prompts take 7 tokens, roughly how many tokens and how much relative latency/cost should you budget for equivalent Burmese prompts based on the MASSIVE benchmark?

> [!success]- Show solution
> **Answer:** Roughly **72 tokens** per equivalent prompt—about **10× the latency and 10× the token cost** of English.
>
> **Why:** Because general-purpose tokenizers are heavily English-centric, non-Latin scripts fragment into far more tokens for the exact same semantic content.

### Question 2

Why does transformer inference split into **prefill** and **decode** phases, and which one processes tokens in parallel?

> [!success]- Show solution
> **Answer:** **Prefill** processes all input prompt tokens in parallel to build the initial KV cache; **decode** generates output tokens sequentially one at a time.
>
> **Why:** Unlike RNNs, transformers remove sequential recurrence on known inputs, but autoregressive generation still requires each previous output token before predicting the next. See [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]].

### Question 3

You have 256 H100 GPUs (each peaking at `5.2 × 10^18` FLOPs/day) running at 70% utilization. What happens to your total training time if you switch from a dense 70B model to a Mixture-of-Experts model with 70B total parameters and only 14B active parameters per token (same token count)?

> [!success]- Show solution
> **Answer:** Compute per token drops by roughly **5×** (proportional to active parameters, `14B / 70B`), cutting training time dramatically—while **memory footprint stays close to 70B** because all experts must still fit in GPU memory.
>
> **Why:** MoE routes each token through only a subset of experts, decoupling FLOPs per token from total parameter storage.

### Question 4

Given two logits `[1, 2]` for tokens `[A, B]`, calculate or explain qualitatively what happens to the probability of picking token `B` when you change `temperature` from `1.0` to `0.5`.

> [!success]- Show solution
> **Answer:** The probability of `B` rises from **0.73** (73%) to **0.88** (88%).
>
> **Why:** Dividing logits by `0.5` doubles the gap between them (`[1, 2]` → `[2, 4]`), which softmax amplifies exponentially in favor of the higher-scoring token.

### Question 5

What is the practical difference between **top-k** and **top-p (nucleus)** sampling?

> [!success]- Show solution
> **Answer:** **Top-k** always considers a fixed number $k$ of top tokens; **top-p** dynamically adjusts how many tokens are considered to reach a cumulative probability $p$.
>
> **Why:** Fixed `k` can be too wide on sharp yes/no prompts and too narrow on open-ended creative prompts. Top-p adapts the candidate pool automatically to the model's confidence.

### Question 6

Why do OpenAI and other evaluators use **average logprob** rather than raw **sum of logprobs** when comparing candidate outputs of different lengths?

> [!success]- Show solution
> **Answer:** Because logprobs of probabilities in `(0, 1)` are **negative**, summing penalizes longer sequences unfairly; dividing by sequence length removes that length bias.
>
> **Why:** Every additional token adds another negative number to the sum, so raw sums always favor shorter replies even when longer replies are more accurate.

### Question 7

Why does training a reward model in RLHF usually rely on **pairwise comparison data** `(prompt, winning, losing)` instead of pointwise 1–10 ratings?

> [!success]- Show solution
> **Answer:** Relative comparisons are far more consistent and faster to calibrate across human labelers than absolute numeric scores.
>
> **Why:** One annotator's `5/10` is another's `7/10`, and even the same annotator shifts over time. Asking "is A better than B?" reduces calibration noise (though ambiguity still leaves ~73% agreement in InstructGPT). See [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]].

### Question 8

Give one concrete mitigation for **inconsistency** and one concrete hypothesis for why **hallucinations** happen even at low temperature.

> [!success]- Show solution
> **Answer:** Mitigate inconsistency by **caching outputs** and fixing `temperature`, `top_p`, and `seed`. Hallucinations happen even at low temperature due to **self-delusion snowballing** (treating generated tokens as facts) and **SFT knowledge mismatch** (imitating labeler answers using facts the model does not have).
>
> **Why:** Low temperature reduces random sampling noise, but it cannot fix flawed beliefs learned during training or prevent the model from compounding an early mistaken assumption.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models*. O'Reilly Media. ISBN 978-1-098-16630-4. https://www.oreilly.com/library/view/ai-engineering/9781098166298/ — primary textbook; Chapter 2 covers training data, transformer architecture, scaling laws, post-training, sampling, structured outputs, and hallucinations.

[2] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need*. arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — introduces scaled dot-product attention and the transformer architecture.

[3] Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch et al. (2022). *Training Compute-Optimal Large Language Models*. arXiv:2203.15556. https://arxiv.org/abs/2203.15556 — the Chinchilla study showing compute-optimal parameter/token scaling (~20 tokens per parameter).

[4] Jared Kaplan, Sam McCandlish, Tom Henighan et al. (2020). *Scaling Laws for Neural Language Models*. arXiv:2001.08361. https://arxiv.org/abs/2001.08361 — establishes power-law scaling of loss with parameters, data, and compute.

[5] Long Ouyang, Jeff Wu, Xu Jiang et al. (2022). *Training language models to follow instructions with human feedback*. arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — defines the InstructGPT SFT + pairwise reward modeling + PPO pipeline and its annotation costs.

[6] Rafael Rafailov, Archit Sharma, Eric Mitchell et al. (2023). *Direct Preference Optimization: Your Language Model is Secretly a Reward Model*. arXiv:2305.18290. https://arxiv.org/abs/2305.18290 — introduces DPO as a simpler alternative to reward-model + PPO preference optimization.

[7] Ari Holtzman, Jan Buys, Li Du et al. (2019). *The Curious Case of Neural Text Degeneration*. arXiv:1904.09751. https://arxiv.org/abs/1904.09751 — analyzes greedy/max-likelihood decoding degeneration and introduces nucleus (top-p) sampling.

[8] Charlie Snell, Jaehoon Lee, Kelvin Xu et al. (2024). *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters*. arXiv:2408.03314. https://arxiv.org/abs/2408.03314 — shows how allocating inference-time sampling and verifier compute can trade off against model size.

**Next chapter:** Now that you understand how foundation models are built and sampled, move to [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges|01 — Evaluation methodology and AI judges]] to learn how to measure open-ended systems rigorously.