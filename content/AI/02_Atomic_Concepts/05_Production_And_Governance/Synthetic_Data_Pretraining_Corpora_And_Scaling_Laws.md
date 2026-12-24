---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Kaplan et al. (2020) — Scaling Laws for Neural Language Models"
  - "Hoffmann et al. (2022) — Training Compute-Optimal Large Language Models"
  - "Grattafiori et al. (2024) — The Llama 3 Herd of Models"
  - "Penedo et al. (2024) — The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale"
  - "Zhou et al. (2023) — LIMA: Less Is More for Alignment"
  - "Shumailov et al. (2023) — The Curse of Recursion: Training on Generated Data Makes Models Forget"
  - "DeepSeek-AI (2025) — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
  - "Lightman et al. (2023) — Let's Verify Step by Step"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning Datasets and GPU Memory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning Models, RLVR, GRPO, and Test-Time Compute]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Distributed_Training_3D_Parallelism_And_ZeRO_FSDP|Distributed Training, 3D Parallelism, and ZeRO/FSDP]]"
tags:
  - ai
  - scaling-laws
  - pretraining
  - data-curation
  - synthetic-data
  - deduplication
  - distillation
created: 2026-12-24
updated: 2026-12-24
---

# Synthetic Data, Pretraining Corpora, and Scaling Laws

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: 05 — Production and governance

> [!abstract] Abstract
> Pretraining language models is governed by the empirical trade-off between parameter count $N$, training tokens $D$, and compute $C \approx 6ND$, with loss decreasing as a power law in each resource. Early scaling laws by Kaplan et al. suggested that under a fixed compute budget most additional compute should go to model size [1], while Chinchilla's isoFLOP and parametric analysis showed that model parameters and tokens must scale roughly equally, yielding about 20 tokens per parameter for compute-optimal pretraining [2]. When inference cost dominates lifetime cost, it becomes rational to over-train smaller models far beyond Chinchilla-optimal token counts, as Llama 3 does with 8B and 70B models trained on about 15 trillion tokens [3]. This note connects those laws to web-corpus curation and deduplication such as FineWeb [4], the data-quality hypothesis of LIMA [5], the risk of model collapse under recursive synthetic training [6], and verification-filtered synthetic reasoning data as used to distill DeepSeek-R1 [7][8].

**In one sentence:** Scaling laws predict pretraining loss from parameters, data, and compute, corpora determine what that data actually contains, and synthetic data can add capability only when it is grounded, diverse, and verified against real signals.

**If you remember only one thing:** Compute-optimal pretraining is only optimal for training; for a model serving heavy traffic, training a smaller model far beyond the Chinchilla token budget is often cheaper in total lifetime cost.

## 1. Intuition and formal definitions

Scaling laws are empirical power laws fitted to many training runs: they say roughly how loss changes when you spend more compute, and they let you compare a 7B model trained on 2 trillion tokens against a 70B model trained on 200 billion tokens before launching either run. They are not laws of nature: they hold over fitted ranges, depend on tokenizer and data distribution, and ignore architecture innovations that change the constants. The data side is equally empirical: web text is noisy, duplicated, and skewed, so filtering and deduplication change effective data volume and distribution as much as adding raw tokens does. Synthetic data sits at the intersection: generated text can supply unlimited instruction or reasoning examples, but recursive training on model outputs without fresh real data or verification removes distribution tails and can degrade models.

```mermaid
flowchart LR
  CC["CommonCrawl snapshots"] --> EXT["Text extraction and language ID"]
  EXT --> FILT["Heuristic filtering and safety"]
  FILT --> DEDUP["Deduplication: MinHash LSH and exact suffix match"]
  DEDUP --> QUAL["Quality classifiers and educational filters"]
  QUAL --> CORPUS["Pretraining corpus: FineWeb / FineWeb-Edu"]
  CORPUS --> PRETRAIN["Pretraining with scaling-law budget"]
  PRETRAIN --> SFT["Curated instruction or SFT data: LIMA-style"]
  PRETRAIN --> SYN["Verification-filtered synthetic reasoning data"]
  SYN --> SFT
  SFT --> DEPLOY["Deployed model and inference cost"]
  DEPLOY -. "generated text recycled" .-> SYN
  DEPLOY -. "unfiltered recursion" .-> COLLAPSE["Model collapse risk"]
```
*Figure 1: The data lifecycle from web corpus curation to synthetic data generation, with the recursion risk marked.*

### 1.1 Kaplan scaling laws

Kaplan et al. fit separate power laws for performance as a function of non-embedding parameters $N$, dataset size $D$, and compute $C$ [1]:

$$
L(N) = \left(\frac{N_c}{N}\right)^{\alpha_N}, \quad L(D) = \left(\frac{D_c}{D}\right)^{\alpha_D}, \quad L(C) = \left(\frac{C_c}{C}\right)^{\alpha_C},
$$

with fitted exponents $\alpha_N \approx 0.076$, $\alpha_D \approx 0.095$, and $\alpha_C \approx 0.050$, and constants $N_c \approx 8.8 \times 10^{13}$ non-embedding parameters, $D_c \approx 5.4 \times 10^{13}$ tokens, and $C_c \approx 3.1 \times 10^8$ PF-days. Compute is approximated as $C \approx 6 N D$ FLOPs for a forward and backward pass over a dense Transformer, where the factor 6 counts two FLOPs multiply-add per parameter per token in forward plus roughly twice that in backward. Kaplan's analysis found that for a fixed compute increase, model size should grow much faster than training data, with optimal allocation $N \propto C^{0.73}$ and $D \propto C^{0.27}$ [1]. Performance depends weakly on architectural shape when $N$ is fixed: aspect ratio, depth versus width, and attention head count matter much less than scale, and larger models are more sample-efficient, reaching the same loss with fewer tokens and optimization steps.

| Symbol | Meaning |
| --- | --- |
| $N$ | Number of non-embedding model parameters |
| $D$ | Number of training tokens |
| $C$ | Training compute in FLOPs, approximately $6ND$ |
| $\alpha_N, \alpha_D, \alpha_C$ | Fitted power-law exponents for parameters, data, compute |
| $N_c, D_c, C_c$ | Fitted crossover constants in the respective power laws |

### 1.2 Chinchilla compute-optimal scaling

Hoffmann et al. re-estimated scaling behavior using three methods: training models with different parameter counts for varying numbers of epochs, fitting isoFLOP performance profiles, and fitting a parametric loss surface [2]. They found a joint loss of the form:

$$
L(N, D) = E + \frac{A}{N^{\alpha}} + \frac{B}{D^{\beta}},
$$

with fitted $E = 1.69$, $A = 406.4$, $B = 410.7$, $\alpha = 0.34$, and $\beta = 0.28$. Minimizing this loss under the compute constraint $C \approx 6ND$ gives optimal allocation:

$$
N_{\text{opt}} \propto C^{\frac{\beta}{\alpha + \beta}} \approx C^{0.45}, \qquad D_{\text{opt}} \propto C^{\frac{\alpha}{\alpha + \beta}} \approx C^{0.55},
$$

so parameters and tokens grow at roughly equal rates with compute, and the optimal ratio is about $D_{\text{opt}} / N_{\text{opt}} \approx 20$ tokens per parameter [2]. This contradicted Kaplan's allocation, which starved the data side. Chinchilla 70B, trained on 1.4 trillion tokens, outperformed the 280B-parameter Gopher trained on 300 billion tokens using the same compute budget, and the paper recommends scaling model size and data together as compute grows [2]. The exact ratio is mild: losses are flat near the optimum, so modest undertraining or overtraining in one dimension costs little compared with being far off the frontier.

> [!question]- Think first: Using $C = 6ND$ and $D = 20N$, estimate the compute-optimal parameter count for a training run with $C = 5.9 \times 10^{23}$ FLOPs. What model size and token count does this predict?
> **Solution:** Substitute $D = 20N$: $C = 6 N (20 N) = 120 N^2$, so $N = \sqrt{C / 120} = \sqrt{5.9 \times 10^{23} / 120} \approx \sqrt{4.9 \times 10^{21}} \approx 7.0 \times 10^{10}$, or 70B parameters, with $D = 20 \times 70\text{B} = 1.4$ trillion tokens. This matches the Chinchilla 70B configuration.

### 1.3 Inference-optimal overtraining

Chinchilla's optimum minimizes training loss at fixed training compute, but a deployed model pays inference compute on every request for its entire lifetime. The total cost is $C_{\text{total}} = C_{\text{train}} + Q \cdot C_{\text{infer\_per\_query}}$, where $Q$ is the number of queries. Because inference cost scales with parameter count $N$ (roughly linearly in dense models) while training data $D$ has no inference cost, the lifetime-optimal model is **smaller and trained on far more tokens** than the Chinchilla optimum [3]. Llama 3 illustrates this explicitly: the 8B and 70B models were trained on about 15 trillion tokens, hundreds of times the Chinchilla-optimal token count for their size, because the resulting quality at a given serving footprint is much better for the intended workloads [3]. The scaling loss still follows a power law in $D$, but returns diminish as training moves far beyond the compute-optimal frontier; the decision is an economic trade-off, not a rejection of scaling laws.

### 1.4 Web corpus curation and deduplication

Raw web snapshots such as Common Crawl contain boilerplate, navigation menus, spam, adult content, machine-translated text, and near-duplicate pages. Curation pipelines proceed through stages: URL and domain filtering, text extraction (boilerplate removal), language identification and filtering, heuristic quality rules, safety filtering, deduplication, and model-based quality classification. **FineWeb** documents this pipeline for 96 Common Crawl snapshots, producing about 15 trillion tokens (44 TB) of deduplicated English web text, and **FineWeb-Edu** applies a classifier trained on LLM-generated educational-quality annotations to retain about 1.3 trillion tokens of educational content that substantially improves knowledge and reasoning benchmarks [4].

Deduplication is critical because repeated documents increase effective memorization, waste compute, and distort evaluation. Two complementary approaches dominate. **Exact deduplication** uses suffix arrays or hashing to remove identical documents or paragraphs. **Fuzzy near-duplicate deduplication** uses MinHash with locality-sensitive hashing (LSH): each document is represented by many min-hashes of token n-grams, and two documents with Jaccard similarity $s$ collide in at least one band of $b$ bands with $r$ rows each with probability:

$$
P_{\text{collision}}(s) = 1 - \left(1 - s^{r}\right)^{b}.
$$

| Symbol | Meaning |
| --- | --- |
| $s$ | Jaccard similarity between two documents' n-gram sets |
| $r$ | Number of min-hashes per band |
| $b$ | Number of bands; total hashes equal $b r$ |
| $P_{\text{collision}}$ | Probability that a pair is flagged as a candidate duplicate |

Choosing $r$ and $b$ tunes the S-curve threshold around $s \approx (1/b)^{1/r}$; candidate pairs are then verified by exact Jaccard or n-gram overlap. Quality classifiers add a second filter: a fast classifier (or an LLM-distilled scorer) assigns a quality score to each document, and the corpus keeps the top portion. Filters bias the corpus toward fluent, formal, and English-centric text, so they must be evaluated on downstream benchmarks and not just on validation loss.

> [!question]- Think first: Does stronger deduplication always improve a pretrained model?
> **Solution:** No. Deduplication reduces memorization and wasted compute and usually improves quality at fixed token budget, but aggressive deduplication removes genuinely repeated facts, common idioms, and natural distribution frequency; at high thresholds it can shrink the corpus too much or bias toward unusual text. Moderation matters: exact duplicate removal plus near-duplicate removal at a calibrated threshold generally helps, while over-aggressive filtering can hurt generalization and diversity.

### 1.5 LIMA and the data-quality hypothesis

LIMA fine-tuned a 65B-parameter language model on only 1,000 carefully curated instruction-response pairs, without reinforcement learning from human feedback, and produced outputs competitive with much more heavily tuned models on human evaluations [5]. The authors proposed the **superficial alignment hypothesis**: nearly all capability is learned during pretraining, and alignment data mainly teaches the model the format and style of helpful responses. At small data scale, quality and diversity of examples matter more than raw quantity; a small set of well-written, diverse prompts covering response styles can outperform a much larger uncurated set. The hypothesis has limits: LIMA-style tuning does not add new knowledge, does not reliably teach complex tool use or safety refusal, and later work shows that larger synthetic instruction sets can still improve specific capabilities and robustness. The durable lesson is that instruction data should be evaluated for coverage, correctness, and diversity rather than volume alone.

### 1.6 Synthetic data and model collapse

Synthetic data generated by a model can scale training data when human data is scarce, but recursive training on generated data carries a known failure mode. Shumailov et al. study models trained on outputs of previous generations and observe **model collapse**: the distribution of generated data converges toward a narrower, distorted version of the original distribution, with rare events, tails, and low-probability patterns disappearing first, followed by variance collapse and mode convergence across generations [6]. The mechanism is statistical: finite sampling from a model's output distribution introduces errors, and each generation compounds them, particularly in the tails where data is sparse; even if the generated data approximates the real distribution well at the mode, rare subpopulations vanish because they are sampled rarely and then treated as absent. Independent watermarks or provenance tracking and retained real data slow collapse, while indiscriminate accumulation accelerates it. The practical rule is to keep real data in the mix, diversify generation, and filter synthetic data for correctness and coverage rather than simply accumulating unbounded self-generated text.

### 1.7 Verification-filtered synthetic reasoning data

Synthetic data can improve capability when a verifier supplies a reliable correctness signal. DeepSeek-R1 demonstrates the pattern for reasoning [7]: a teacher model is trained with reinforcement learning on verifiable math and code tasks; then a large corpus of reasoning prompts is sampled from the teacher, answers are checked with rule-based verifiers (exact math answers, compiled unit tests), and only correct, well-formed reasoning traces are kept, roughly 800,000 samples. Smaller dense models are then trained by supervised finetuning on those verified traces, acquiring chain-of-thought reasoning behavior without running RL at their scale [7]. Process-level verification (rewarding step-by-step correctness rather than only final answers) has been shown to be more effective than outcome-only supervision on difficult reasoning problems [8]. The filter is the load-bearing component: unverified synthetic traces teach confident wrong reasoning, degenerate repetition, and overlong chains, while verified traces transfer useful search-and-check strategies.

## 2. Internal mechanics (deep dive)

```mermaid
flowchart LR
  BUD["Fixed training compute budget C"] --> CH["Chinchilla compute-optimal allocation"]
  CH --> R20["About 20 tokens per parameter"]
  BUD --> INF{"Is serving traffic heavy and long-lived?"}
  INF -->|No| CH
  INF -->|Yes| OVER["Inference-optimal overtraining: smaller N, much larger D"]
  OVER --> EVAL["Measure quality per serving dollar"]
  R20 --> EVAL
  EVAL --> SYN{"Is unique real data exhausted?"}
  SYN -->|No| COLLECT["Collect and deduplicate more real web data"]
  SYN -->|Yes| VER["Generate synthetic data with verifier filter"]
  VER --> MIX["Mix with real data and track provenance"]
```
*Figure 2: How compute-optimal and inference-optimal budgets interact with data curation and synthetic data.*

### 2.1 Compute-optimal allocation in code

```python
import math

def chinchilla_loss(N, D, E=1.69, A=406.4, B=410.7, alpha=0.34, beta=0.28):
    """Parametric Chinchilla loss for N parameters and D tokens."""
    return E + A / (N ** alpha) + B / (D ** beta)

def chinchilla_optimal(C, tokens_per_param=None):
    """Approximate compute-optimal N and D for compute budget C (FLOPs)."""
    # N_opt ~ C^(beta/(alpha+beta)), approximated with D = k*N
    # Solving C = 6*N*(k*N) with k=20 gives N ~ sqrt(C/120)
    k = tokens_per_param or 20.0
    N = math.sqrt(C / (6.0 * k))
    D = k * N
    return N, D

for C in (1e22, 1e23, 5.9e23, 1e24):
    N, D = chinchilla_optimal(C)
    print(f"C={C:.1e}: N={N/1e9:.1f}B, D={D/1e12:.2f}T, "
          f"loss={chinchilla_loss(N, D):.3f}")

# Compare a Chinchilla-optimal 70B model with an over-trained 8B model
N_opt, D_opt = chinchilla_optimal(5.9e23)
print("70B Chinchilla loss:", round(chinchilla_loss(70e9, 1.4e12), 3))
print("8B with 15T tokens loss:", round(chinchilla_loss(8e9, 15e12), 3))
print("8B Chinchilla-optimal tokens:", round(D_opt * (8e9 / N_opt) / 1e12, 2), "T")
```

The final comparison shows why overtraining is rational: an 8B model trained on 15T tokens reaches a loss close to a larger Chinchilla-optimal model while requiring roughly an order of magnitude less inference compute, even though its training compute far exceeds the compute-optimal budget for 8B (which is about 160B tokens by the 20:1 rule).

### 2.2 MinHash-LSH collision probability

```python
def minhash_collision_prob(s, r, b):
    """Probability that Jaccard similarity s collides in at least one band."""
    return 1.0 - (1.0 - s ** r) ** b

for r, b in [(5, 20), (8, 16), (4, 32)]:
    print(f"r={r}, b={b}: P(s=0.5)={minhash_collision_prob(0.5, r, b):.3f}, "
          f"P(s=0.8)={minhash_collision_prob(0.8, r, b):.3f}")

def expected_tokens_per_param(params, tokens, epochs):
    return tokens * epochs / params

print("Llama 3 8B: tokens/param =", expected_tokens_per_param(8e9, 15e12, 1))
print("Chinchilla target: tokens/param = 20")
```

With $r = 8$ and $b = 16$ (128 hashes), a pair with Jaccard similarity 0.5 collides with probability about 0.30, while a pair at 0.8 collides with probability above 0.99; lowering $r$ makes the S-curve steeper at high similarity but increases false candidates. In production, MinHash candidates are verified with a more precise similarity estimate, and deduplication is usually run per language and per shard to control memory.

### 2.3 Comparison of scaling regimes and data strategies

*Table 1: Scaling-law regimes and their implications.*

| Regime / study | Functional form or rule | Optimal allocation | Data implication | Main limitation |
| --- | --- | --- | --- | --- |
| Kaplan et al. (2020) [1] | Separate power laws in $N$, $D$, $C$ | $N \propto C^{0.73}$, $D \propto C^{0.27}$ | Compute mostly buys parameters | Under-allocated training tokens |
| Chinchilla (2022) [2] | $L = E + A/N^{\alpha} + B/D^{\beta}$ | $N \propto C^{0.45}$, $D \propto C^{0.55}$, about 20 tokens per parameter | Balance parameters and tokens | Fit on models up to about 16B; flat near optimum |
| Inference-optimal (Llama 3) [3] | Minimize lifetime training plus inference cost | Smaller $N$, much larger $D$ (15T tokens for 8B) | Data becomes the bottleneck | Diminishing returns far past Chinchilla frontier |
| Data-constrained regime | Reuse data with epochs or synthetic augmentation | Fixed $N$, repeated $D$ | Diminishing returns and overfitting risk | Repetition and synthetic collapse |

*Table 2: Pretraining data curation stages and failure modes.*

| Stage | Purpose | Typical method | Failure if skipped or tuned badly |
| --- | --- | --- | --- |
| Extraction and language ID | Remove boilerplate and non-target languages | Trafilatura-style extraction, language classifier | Low-quality text, multilingual mismatch, encoding noise |
| Heuristic filtering | Drop spam, lists, short or repetitive pages | Length, punctuation, stop-word, repetition rules | Too strict removes code, math, and non-English text |
| Safety filtering | Remove harmful content | Blocklists, classifiers | Overblocking legitimate medical or security text |
| Exact deduplication | Remove identical pages or paragraphs | Hash and suffix arrays | Wasted compute, memorization, benchmark contamination |
| Fuzzy deduplication | Remove near duplicates | MinHash LSH plus verification | Leakage of paraphrased test items, reduced diversity |
| Quality classification | Prefer educational, informative text | FastText or LLM-distilled scorer | Style bias toward formal text and an English-centric corpus |
| Decontamination | Remove benchmark overlaps | n-gram matching against test sets | Inflated benchmark scores |
| Synthetic augmentation | Add instructions or reasoning traces | Teacher generation plus verifier filter | Model collapse, wrong reasoning, reward hacking |

> [!question]- Think first: Why can an 8B model trained on 15T tokens beat a 70B Chinchilla-optimal model on some evaluations while still losing on others?
> **Solution:** The 8B model has seen far more tokens and overtraining gives strong gains in knowledge coverage and reasoning for its capacity, while the 70B has greater raw capacity and lower irreducible loss at equivalent tokens. On tasks within the 8B's capacity, overtraining narrows the gap enough to win on cost-adjusted serving; on tasks that require broad world knowledge or complex multi-step composition, the larger model's capacity advantage remains decisive.

These trade-offs assume the scaling coefficients and evaluation measurements are trustworthy, which imposes several methodological caveats.

> [!warning] Production / technical rigor note
> Scaling-law fits are sensitive to tokenizer vocabulary size, embedding parameter counting, data quality, learning-rate schedule, and architecture (MoE activates fewer parameters per token than total parameters). Coefficients from one corpus do not transfer automatically to another; always fit or validate at small scale on your own pipeline. Evaluation contamination is another silent bias: if benchmark text appears in pretraining data, reported gains may be memorization rather than generalization, so decontamination and fresh held-out evaluations are mandatory.

## 3. Cross-domain links

How text is segmented into tokens affects token counts, tokens-per-parameter ratios, and scaling constants; see [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]. Model architecture choices that change the compute-to-parameter relationship are in [[AI/02_Atomic_Concepts/01_Foundations/Mixture_Of_Experts_MLA_And_Long_Context_Architectures|Mixture of Experts, MLA, and Long-Context Architectures]], and distributed training systems that make trillion-token runs feasible are in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Distributed_Training_3D_Parallelism_And_ZeRO_FSDP|Distributed Training, 3D Parallelism, and ZeRO/FSDP]]. Instruction data, finetuning, and memory budgeting appear in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning Datasets and GPU Memory]]. Verification of synthetic reasoning traces connects to [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning Models, RLVR, GRPO, and Test-Time Compute]] and evaluation contamination is covered in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese|Eval Harnesses, CI/CD, and Swiss Cheese]].

## 4. Traps and troubleshooting

| Symptom | Likely cause | Diagnostic | Fix |
| --- | --- | --- | --- |
| Validation loss plateaus early despite more tokens | Too many epochs on repeated data or aggressive filtering | Measure unique tokens versus total tokens | Raise deduplicated data volume, lower epochs, add diverse sources |
| Benchmark score suspiciously high | Test-set contamination in web corpus | n-gram overlap between test items and training data | Decontaminate corpus, use fresh hidden benchmarks |
| Synthetic SFT degrades over generations | Recursive training without real data or verification | Compare output distribution tails over generations | Mix real data, verify correctness, stop unbounded recursion |
| Quality filter hurts code and math | Heuristic rules tuned for prose | Slice benchmark performance by domain | Keep domain-specific filters and classifiers |
| Chinchilla 20:1 gives poor serving model | Optimizing training loss rather than lifetime cost | Estimate inference queries and cost per parameter | Over-train smaller models, evaluate quality per serving dollar |
| Loss diverges from scaling law at larger scale | Learning rate schedule, batch size, or tokenizer mismatch | Sweep optimizer hyperparameters at small scales | Refit coefficients on own pipeline; adjust warmup and decay |

## 5. Expert judgment

When planning a pretraining run, fit a small-scale loss surface for your own architecture, tokenizer, and corpus, then use Chinchilla-style allocation to set parameters and tokens for a training-optimal baseline; adjust toward a smaller model with more tokens when serving dominates lifetime cost. Treat scaling laws as interpolation tools over a validated range, not as guarantees for a qualitatively new architecture or data distribution. Spend serious engineering on deduplication, quality filtering, and decontamination because they change the effective data distribution and evaluation validity; measure filter effects with ablation runs on downstream tasks, not only validation loss. Use synthetic data only with provenance, diversity, and verification: verified reasoning traces and tool-checked outputs can transfer capability cheaply, while unfiltered recursive generation risks model collapse and silent quality degradation. Keep a held-out, fresh evaluation suite and track token efficiency per dollar alongside loss.

## 6. Active recall

### Question 1 — Scaling allocation

A lab has a fixed training compute budget of $2.4 \times 10^{24}$ FLOPs. Using the Chinchilla approximation $D \approx 20N$ and $C \approx 6ND$, estimate the compute-optimal parameter count and token count.

> [!success]- Show solution
> **Answer:** $C = 120 N^2$, so $N = \sqrt{2.4 \times 10^{24}/120} = \sqrt{2.0 \times 10^{22}} \approx 1.41 \times 10^{11}$, or about 140B parameters, and $D = 20N \approx 2.8 \times 10^{12}$, about 2.8 trillion tokens.

### Question 2 — Kaplan versus Chinchilla

Explain why Kaplan's optimal allocation ($N \propto C^{0.73}$) under-trained data relative to Chinchilla, and what experimental difference led Chinchilla to revise it.

> [!success]- Show solution
> **Answer:** Kaplan fitted separate power laws and extrapolated allocation mainly from model-size scaling, leading to a recommendation that most added compute go to parameters. Chinchilla evaluated many more model sizes and token budgets jointly with isoFLOP profiles and a parametric loss including both $N$ and $D$ terms, finding that performance at fixed compute is minimized when parameters and tokens grow together at roughly equal rates and about 20 tokens per parameter, so the earlier recipe starved the data side.

### Question 3 — Deduplication threshold

Your MinHash dedup uses $r = 5$ and $b = 20$. Compute the probability that two documents with Jaccard similarity 0.6 share a band, and describe what changes if you raise $r$ to 10 and keep $b r = 100$.

> [!success]- Show solution
> **Answer:** For $r=5, b=20$: $s^r = 0.6^5 = 0.07776$, so $P = 1 - (1 - 0.07776)^{20} = 1 - 0.92224^{20} \approx 1 - 0.198 = 0.802$. With $r = 10$ and $b = 10$ (keeping 100 hashes), $s^{10} = 0.00605$, so $P = 1 - (0.99395)^{10} \approx 0.059$; raising $r$ and lowering $b$ sharpens the threshold, catching fewer moderate-similarity duplicates while remaining accurate for very high similarity.

### Question 4 — Model collapse mechanism

Why do rare events and distribution tails disappear first when a model is repeatedly trained on its own outputs, and what is one mitigation?

> [!success]- Show solution
> **Answer:** Rare patterns are sampled infrequently from the model's approximated distribution, and finite sampling noise causes them to be underrepresented or absent in the generated dataset; training on that dataset further reduces their probability, compounding across generations until tails vanish and the distribution collapses toward modes. Mitigations include retaining a substantial fraction of real data in every generation, filtering and diversifying synthetic data, and tracking provenance rather than training recursively on unfiltered model outputs.

### Question 5 — Over-training rationale

A company serves a coding assistant to millions of users and must choose between a 70B Chinchilla-optimal model trained on 1.4T tokens and an 8B model trained on 15T tokens with similar evaluation scores. Which total cost argument favors the 8B model?

> [!success]- Show solution
> **Answer:** The 8B model costs roughly an order of magnitude less inference compute and memory per request, and for millions of queries that recurring serving cost swamps the extra training compute spent on 15T tokens. The 8B model is being over-trained precisely because inference cost scales with parameter count while additional training tokens do not increase per-query cost, making smaller-plus-more-data optimal for high-traffic deployment.

## References

[1] Jared Kaplan, Sam McCandlish, Tom Henighan et al. (2020). *Scaling Laws for Neural Language Models.* arXiv:2001.08361. https://arxiv.org/abs/2001.08361 — Power-law scaling of loss with parameters, data, and compute, with optimal allocation favoring model size.

[2] Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch et al. (2022). *Training Compute-Optimal Large Language Models.* arXiv:2203.15556. https://arxiv.org/abs/2203.15556 — Chinchilla joint scaling surface, isoFLOP analysis, and roughly equal parameter/token scaling with about 20 tokens per parameter.

[3] Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri et al. (2024). *The Llama 3 Herd of Models.* arXiv:2407.21783. https://arxiv.org/abs/2407.21783 — Overtraining 8B and 70B models on about 15T tokens for inference-optimal deployment, plus data and long-context pipeline.

[4] Guilherme Penedo, Hynek Kydlíček, Loubna Ben allal et al. (2024). *The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale.* arXiv:2406.17557. https://arxiv.org/abs/2406.17557 — Web corpus extraction, filtering, deduplication, and the 15T-token FineWeb and 1.3T-token FineWeb-Edu datasets.

[5] Chunting Zhou, Pengfei Liu, Puxin Xu et al. (2023). *LIMA: Less Is More for Alignment.* arXiv:2305.11206. https://arxiv.org/abs/2305.11206 — Superficial alignment hypothesis and strong instruction-following from 1,000 curated examples.

[6] Ilia Shumailov, Zakhar Shumaylov, Yiren Zhao et al. (2023). *The Curse of Recursion: Training on Generated Data Makes Models Forget.* arXiv:2305.17493. https://arxiv.org/abs/2305.17493 — Model collapse under recursive training on generated data and the disappearance of distribution tails.

[7] DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — RL reasoning training and distillation of about 800,000 verified reasoning traces into smaller dense models.

[8] Hunter Lightman, Vineet Kosaraju, Yura Burda et al. (2023). *Let's Verify Step by Step.* arXiv:2305.20050. https://arxiv.org/abs/2305.20050 — Process-level verification supervision improves mathematical reasoning over outcome-only supervision.
