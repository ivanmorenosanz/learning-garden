---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 8"
  - "Brown et al. (2020) — Language Models are Few-Shot Learners"
  - "Wei et al. (2022) — Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"
  - "Schick et al. (2023) — Toolformer: Language Models Can Teach Themselves to Use Tools"
  - "Sennrich et al. (2015) — Neural Machine Translation of Rare Words with Subword Units"
  - "Chen et al. (2021) — Evaluating Large Language Models Trained on Code"
  - "Shankar et al. (2024) — Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences"
  - "Hoffmann et al. (2022) — Training Compute-Optimal Large Language Models"
  - "Penedo et al. (2024) — The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale"
  - "Zhou et al. (2023) — LIMA: Less Is More for Alignment"
  - "Shumailov et al. (2023) — The Curse of Recursion: Training on Generated Data Makes Models Forget"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Synthetic_Data_Pretraining_Corpora_And_Scaling_Laws|Synthetic Data, Pretraining Corpora, and Scaling Laws]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - dataset-engineering
  - data-curation
  - synthetic-data
  - model-collapse
  - deduplication
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 02 — Dataset engineering and synthesis

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Theme: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering#Theme 4 — Adaptation: finetuning and dataset engineering|Theme 4 — Adaptation: finetuning and dataset engineering]] · Prev: [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT|01 — Finetuning, memory bottlenecks, and PEFT]] · Next: [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/01_Inference_Optimization|01 — Inference optimization]]

> [!abstract] Abstract
> In the foundation-model era, model architectures are largely fixed and differentiation shifts to data-centric engineering: curating, filtering, mixing, formatting, and verifying the training corpus [1]. Counts of data-workers grew from two on GPT-3 [2] to dozens on GPT-4, while empirical studies show that small, clean, aligned datasets can match or exceed orders-of-magnitude larger noisy sets [1]. Quality is governed by six criteria — relevance, task alignment, consistency, correct formatting, uniqueness, and compliance — and by coverage across real-world input diversity; Llama 3, for example, devoted roughly 42% of pre-training and 36% of SFT tokens to math, reasoning, and code before shifting preference finetuning toward everyday knowledge [1]. Synthetic data scales coverage and privacy-safe examples, best when programmatically verifiable through tests, linters, compilers, back-translation [5], or order-swapped AI judges [7], and mixed with real human data to prevent model collapse. The chapter closes with a processing pipeline: inspect, deduplicate, clean/filter, and format training examples to match inference tokenization exactly.

**In one sentence:** Dataset engineering turns raw, noisy text into clean, diverse, verified, and properly formatted training examples—because even infinite compute cannot rescue a model trained on bad data.

**If you remember only one thing:** Training data quality and diversity beat raw volume: a small, manually inspected, verified dataset routinely outperforms hundreds of thousands of noisy examples, and synthetic data works best when you can **programmatically verify** it and mix it with real data.

## Prerequisites

- Finetuning stages (continued pre-training, SFT, preference finetuning) and LoRA/PEFT data needs: [[AI/01_Courses/AI_Engineering_Huyen/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT|01 — Finetuning, memory bottlenecks, and PEFT]].
- Evaluation rubrics, AI judges, and factual-consistency checks: [[AI/01_Courses/AI_Engineering_Huyen/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges|01 — Evaluation methodology and AI judges]].
- Chat templates and prompt formatting: [[AI/01_Courses/AI_Engineering_Huyen/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense|01 — Prompt engineering and defense]].
- Deep dive that pairs with this chapter: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]] for the full dataset-curation, synthesis, and formatting playbook.

> [!info] New to dataset engineering?
> Think of cooking for a huge restaurant. **Quality** is whether the vegetables are fresh — a single rotten tomato can ruin the pot. **Coverage** is whether the menu has enough variety for every kind of guest, from vegan to nut-allergic. **Quantity** is how many pots you cook. A novice cook asks only "how many potatoes do I need?" A seasoned chef inspects every crate, checks that labels match the recipe, removes spoiled items, washes and chops consistently, and keeps a few proven ingredients on hand rather than relying entirely on lab-grown substitutes. Dataset engineering is that kitchen discipline applied to training text.

```mermaid
flowchart TD
    Raw["Raw data (immutable copy)"] --> Inspect["1. Inspect samples and distributions"]
    Inspect --> Dedup["2. Deduplicate (exact / MinHash / ANN)"]
    Dedup --> Clean["3. Clean, filter, verify"]
    Clean --> Format["4. Format to exact chat template"]
    Format --> Mix["Mix real + verified synthetic data"]
    Mix --> Train["Finetuning / SFT"]
```

*Figure 1: The four-step dataset processing pipeline (inspect, deduplicate, clean/filter, format) followed by controlled mixing of real and verified synthetic data [1].*

## 1. Data-centric AI in the foundation model era

Historically, machine learning progress was **model-centric**: teams held a fixed benchmark dataset (like ImageNet) and competed to invent better architectures or training tricks. In the foundation model era, most teams do not train architectures from scratch—they differentiate through **data-centric AI**.

Data-centric AI holds the model architecture relatively fixed and focuses on improving the **dataset**: fixing label errors, adding edge cases, deduplicating, filtering, and designing better data mixes. Competitions like **DataComp** (2023 for CLIP, 2024 for language models), **DataPerf**, and **dcbench** reflect this shift.

The scale of effort has changed dramatically too. GPT-3 (2020) credited just **2 people** with data collection, filtering, deduplication, and overlap analysis [2]. By GPT-4 (2023), **80 people** were credited on data processes—before counting external contractors—and **11 researchers** worked on ChatML formatting alone [1].

Different training phases demand different datasets and units of measurement:

- **Pre-training / continued pre-training:** Raw unlabeled sequences, measured in **tokens** (e.g., Llama 2 used 2 trillion tokens; Llama 3 used ~16 trillion) [1].
- **Supervised finetuning (SFT):** `(instruction, response)` pairs, measured in **examples** (often hundreds to tens of thousands).
- **Preference finetuning:** `(instruction, winning response, losing response)` triplets, or `((instruction, response), score)` for reward models.

## 2. Data curation: quality, coverage, and quantity

Think of training a model like cooking: **data quality** is the freshness of your ingredients, **data coverage** (diversity) is having the right balance of ingredients, and **data quantity** is how much you cook.

Training data also teaches *specific behaviors*—and removing bad examples helps the model *unlearn* bad habits (like unsolicited rewriting during fact-checking):

- **Chain-of-thought (CoT) reasoning:** To make a model reason step-by-step instead of guessing a final answer, include explicit step-by-step reasoning traces in SFT. *Scaling Instruction-Finetuned Language Models* showed CoT traces can nearly double accuracy on reasoning tasks, building on chain-of-thought prompting [3].
- **Tool use:** Human workflows (clicking through a browser) are not always optimal for AI agents (calling a search API once). Tool-use data often requires multi-message formats with headers indicating source/destination (e.g., sending one message to a code interpreter and another to the user) and relies heavily on simulated or synthetic traces; Toolformer demonstrated self-supervised learning of API calls [4].
- **Single-turn vs. multi-turn:** Single-turn teaches isolated instruction following; multi-turn teaches clarification, back-and-forth debugging, and error recovery.

### The six criteria of data quality

A small, clean dataset often beats a massive noisy one. The Yi model team found **10K carefully crafted instructions** beat hundreds of thousands of noisy ones, and **LIMA** (*Less Is More for Alignment*, 2023) finetuned a 65B Llama model on just **1,000 curated examples** to tie or beat GPT-4 on 43% of evaluated prompts (though with lower robustness than production-grade models).

High-quality finetuning data meets six criteria:

1. **Relevant:** Matches the actual domain, time period, and user task (19th-century case law hurts a modern legal bot).
2. **Aligned with task requirements:** Matches what the user actually needs—concise when brevity is required, factual when groundedness is required, justified when explanations are required.
3. **Consistent:** Two annotators scoring the same example should agree. Conflicting labels confuse the model and require crisp **annotation guidelines**.
4. **Correctly formatted:** Free of scraped HTML tags, stray trailing whitespace, inconsistent casing, or wrong numeric types (e.g., floats truncated to integers).
5. **Sufficiently unique:** Minimal duplication so rare patterns do not get biased and train/test splits stay uncontaminated.
6. **Compliant:** Free of unauthorized PII, copyrighted material, or policy-violating toxic content.

### Data coverage (diversity) and optimal mixes

Coverage ensures the model sees the full range of real-world user inputs: short and detailed prompts, typos, multiple languages, open-ended and yes/no outputs, and varying lengths. Zhou et al. (2023) compared three 2,000-example datasets on a 7B model: *high-quality only*, *diverse only*, and *both high-quality and diverse*—the combination consistently won.

Different training phases also need different domain mixes. Look at Llama 3's published mix:

*Table 1: Llama 3 domain mix by training stage, showing how reasoning-heavy data dominates pre-training and SFT while preference tuning shifts toward everyday knowledge [1].*

| Domain | Pre-training | SFT | Preference finetuning |
| --- | --- | --- | --- |
| **General knowledge (English)** | 50% | 52.66% | 81.99% |
| **Math and reasoning** | 25% | 21.19% | 5.89% |
| **Coding** | 17% | 14.89% | 6.93% |
| **Multilingual** | 8% | 3.01% | 5.19% |
| **Exam-like** | — | 8.14% | — |
| **Long context** | — | 0.11% | — |

Notice that math, reasoning, and code make up **~42% of pre-training** and **~36% of SFT**—far higher than their natural share of the web—because high-quality code and math sharpen general reasoning. Annealing on extra code/math near the end of training boosts benchmark performance further.

### Data quantity: how much do you need?

There is no universal number, but three factors dominate:

- **Finetuning method:** Full finetuning needs tens of thousands to millions of examples; PEFT/LoRA often shines with hundreds to a few thousand.
- **Task complexity:** Binary sentiment classification needs far less data than financial-filing QA.
- **Base model strength:** Stronger models need *fewer* finetuning examples (the opposite of pre-training). In OpenAI's SNLI experiments, with **100 examples**, stronger models clearly outperformed weaker ones; by **550,000 examples**, all five models converged to similar accuracy.

Before investing months in labeling, test finetuning on **50–100 carefully crafted examples**. If you see clear improvement, test 25%, 50%, and 100% subsets and plot performance vs. dataset size. A **steep slope** justifies gathering more data; a **plateau** means more data will yield diminishing returns. Be careful of **ossification**: if you have millions of examples and a small model, pre-trained weights can resist adapting, making training from scratch worth evaluating.

### Data acquisition and annotation

Your best data source is usually **your own application's users** (a data flywheel), because it matches your real production distribution. Before building from scratch, check public repositories (Hugging Face, Kaggle, Google Dataset Search, Data.gov, UCI, AWS Open Data, `lm-evaluation-harness` benchmarks)—and **always audit licenses and data lineage**, because a permissively licensed dataset can still contain restricted subsets.

When annotating internally, **writing unambiguous annotation guidelines** is often the hardest step. Reuse the same guidelines you wrote for your evaluation rubric.

> [!question]- Think first: You want to classify product reviews with 300 labeled examples. Should you full-finetune a small 1B model or use LoRA on a stronger 7B–8B model?
> **Solution:** Use **LoRA on the stronger 7B–8B model**. With only 300 examples, stronger base models adapt much faster and need less data, while LoRA prevents overfitting and cuts memory/data requirements compared to full finetuning.

## 3. Data augmentation, synthesis, and model collapse

Because high-quality human data is slow and expensive, teams rely heavily on two programmatic strategies:

- **Data augmentation:** Creates new examples by transforming **real** existing data (e.g., flipping images, paraphrasing questions, translating text).
- **Data synthesis:** Generates **new artificial** data that mimics real-world properties (e.g., procedural rules, API simulations, LLM-generated instructions and responses).

Teams synthesize data for five main reasons: increasing **quantity**, increasing **coverage** (rare classes, adversarial cases, edge conditions), improving **quality** (e.g., AI-generated tool traces or more consistent preference scoring), mitigating **privacy** risks (synthetic medical records or insurance claims), and **distilling** strong models into cheaper ones.

### AI-powered synthesis techniques

Modern LLMs unlock far richer synthesis than traditional rule-based templates (like Faker):

- **Simulations & self-play:** Simulating API responses (*StableToolBench*) without live calls, or running two models against each other (e.g., support agent vs. customer).
- **Paraphrasing & translation:** *MetaMath* rewrote 15,000 MATH and GSM-8K problems into ~400,000 variations. For translation (natural language or code), **back-translation** checks quality: translate $X \to Y \to X'$ and keep $Y$ only if $X'$ faithfully matches $X$ [5].
- **Instruction synthesis (Self-Instruct / Alpaca):** Start from a small seed set (Alpaca used 175 human-written tasks) and prompt a strong LLM to generate thousands of diverse `(instruction, response)` pairs. *UltraChat* expanded 30 topics $\times$ 30–50 subtopics into multi-turn dialogues.
- **Reverse instruction:** Instead of asking an LLM to write long answers (which invites hallucinations), take high-quality human documents (books, Wikipedia, docs) and ask the LLM to generate the *prompt* that would elicit that document.
- **AI preference pairs:** Use an AI judge to pick `(winning, losing)` pairs—but run the judge **twice with swapped response order** and keep the triplet only when both runs agree, eliminating position bias [1], consistent with calibration practices for LLM validators [7].

### Case study: Llama 3's verifiable coding synthesis pipeline

The golden rule of synthesis is simple: **synthesize data you can verify.** Llama 3.1 generated over **2.7 million** synthetic coding SFT examples using an automated generate-test-repair loop:

```mermaid
flowchart LR
    A["Generate diverse problem descriptions"] --> B["Generate solution + CoT"]
    B --> C["Generate unit tests (AI)"]
    C --> D["Run parser, linter, and tests"]
    D -->|"Fail"| E["Prompt model to self-correct with error feedback"]
    E --> D
    D -->|"Pass all checks"| F["Include in SFT dataset"]
```

*Figure 2: Automated generate-test-repair pipeline for verifiable synthetic coding data. Only solutions passing parser, linter, and unit-test gates enter the SFT dataset [1]; executable test gating follows the paradigm established by Codex/HumanEval [6].*

Roughly 20% of initially failing solutions self-corrected using execution feedback, turning failed drafts into high-quality training traces.

### Verification, distillation, and limitations

For tasks without unit tests, verify synthetic data with **AI judges** (1–5 rubric scores, pass/fail classifiers), **factual inconsistency checks**, **topic/outlier detectors**, or **heuristics** (Self-Instruct dropped empty, overly short/long, repetitive, or input-echoing outputs).

In **model distillation**, a smaller **student** trains on outputs from a larger **teacher** (e.g., DistilBERT kept 97% of BERT's quality at 40% smaller size and 60% faster speed; Alpaca trained Llama 7B on `text-davinci-003` outputs). *Always check the teacher model's license—many prohibit training competing models on their outputs.*

Synthetic data is powerful, but it has **four hard limitations**:

1. **Quality control:** "Garbage in, garbage out"—unverified synthetic data quietly poisons training.
2. **Superficial imitation:** Imitating a strong teacher can teach a weaker student the *style* of confident solutions without actual reasoning ability, increasing hallucinations (*The False Promise of Imitating Proprietary LLMs*, 2023).
3. **Model collapse:** Recursively training models on their own (or other AIs') unverified outputs causes them to forget rare events and narrow their distributions. Because models favor probable tokens over rare tails, each generation loses diversity—shrinking the tails until quality irreversibly degrades. Research (*Is Model Collapse Inevitable?*, Gerstgrasser et al., 2024) shows that **mixing real data with synthetic data** prevents collapse.
4. **Obscure data lineage:** If a teacher model memorized copyrighted text or evaluation benchmarks, its synthetic outputs can silently leak copyright risks or **contaminate your benchmarks**.

> [!warning] Technical rigor note: synthetic verification gates are distribution selectors, not truth guarantees
> Programmatic checks such as unit tests and linters verify only the property they encode; a solution can pass every test while remaining stylistically narrow or exploiting test cases. Use multiple independent checks (tests, back-translation, rubric judges with order swapping, human spot audits) and track synthetic share as an explicit hyperparameter, because compute-optimal scaling laws assume a data distribution that recursive synthesis can silently shift [8].

Training a model indiscriminately on its own raw outputs degrades performance over time. Always gate synthetic data with **programmatic verification** (tests, linters, compilers, back-translation) and keep a healthy anchor of **real human data**.

Before moving to the processing pipeline, check your intuition on why that recursive loop breaks down.

> [!question]- Think first: Why does training a new model generation purely on synthetic outputs from the previous generation cause model collapse?
> **Solution:** Generative models preferentially sample **high-probability** outputs and drop **low-probability tail events**. Over multiple recursive generations, rare knowledge and linguistic diversity get shaved off at every step, narrowing the distribution until the model produces repetitive, degraded outputs.

## 4. Data processing pipeline: inspect, deduplicate, clean, format

Processing large datasets can take hours or days. Always **keep an immutable copy of the raw data** (never mutate in place), run **dry-run tests** on a small sample before scaling scripts, and order steps to save compute (e.g., drop cheap duplicates before expensive LLM-based cleaning, or drop obvious junk before expensive deduplication).

### Step 1: Inspect data manually first

Before writing a single training script, spend 15 minutes looking directly at raw examples. Plot distributions of **token counts, input/response lengths, topics, languages, and annotator scores**—and inspect outliers. Check inter-annotator disagreement to spot ambiguous guidelines or fatigued annotators.

### Step 2: Deduplicate data

Duplicates skew distributions, bias the model, waste compute, and cause **train/test contamination**. In an Anthropic study (Hernandez et al., 2022), repeating just **0.1% of data 100 times** degraded an 800M model to perform like a **400M model**.

Decide *what* counts as a duplicate (whole document, paragraph, sentence, or exact vs. fuzzy 80% overlap), then pick the right method:

- **Pairwise comparison:** Exact, n-gram, fuzzy, or semantic similarity against every other item (accurate, but $O(n^2)$—slow at scale).
- **Hashing (MinHash, Bloom filters):** Hash examples into buckets and compare only within matching buckets (scales to millions/billions of documents; supported by libraries like `datasketch`).
- **Dimensionality reduction:** Compress items into vectors and run approximate nearest-neighbor search to catch semantic duplicates.

### Step 3: Clean and filter data

Remove extraneous markup, non-compliant data (PII, toxicity, copyrighted text), and low-quality examples. Databricks found that stripping stray HTML and Markdown tokens **improved accuracy by 20%** while **cutting input token lengths by 60%**.

Look for subtle heuristics during inspection too—for example, research shows annotations written in the *second half* of a long labeling session tend to drop in quality from annotator fatigue. If you still have more data than compute budget, use **active learning** or **importance sampling** to keep the highest-value examples.

### Step 4: Format data to match inference exactly

Every model expects a specific **tokenizer** and **chat template**. Mismatched templates cause silent, bizarre bugs.

Notice also that finetuning prompts do not need the bulky instructions and few-shot examples you used during prompting—the model learns those from the training pairs.

**Bad:** Training your classification model on `burger -->` and then querying it at production time with `Item: burger -->`, `burger`, or `burger --> ` (extra trailing space alters tokenization!).

**Good:** Using the exact same chat template and delimiter string during training and inference, verified with an automated formatting unit test.

> [!question]- Think first: You scraped 50,000 product reviews from the web to finetune a summarizer, and noticed your training sequences are suspiciously long with poor summary quality. What are the first two processing steps you check?
> **Solution:** (1) **Inspect raw examples** and strip extraneous **HTML/Markdown tokens** (which can bloat token counts by 60% and hurt accuracy). (2) **Deduplicate** exact and near-duplicate reviews (e.g., with MinHash or exact hashing) to eliminate repeated boilerplate and prevent train/test contamination.

## 5. Scaling notation, deduplication math, and a runnable filter pipeline

Dataset engineering decisions are scaling decisions: the corpus size that survives filtering determines whether a compute budget is spent compute-optimally. Let $N$ be total parameters and $D$ the number of unique training tokens. Chinchilla-style scaling sets $D^* \approx 20 N^*$ at the compute optimum, and deduplication changes the token count actually available to training [8]:

$$
D_{\text{eff}} = D_{\text{raw}}\,(1 - \rho_{\text{dup}}), \qquad
\rho_{\text{dup}} = \frac{\lvert \mathcal{D}_{\text{raw}} \setminus \mathcal{D}_{\text{unique}} \rvert}{\lvert \mathcal{D}_{\text{raw}} \rvert}.
$$

| Symbol | Meaning | Typical target |
| --- | --- | --- |
| $D_{\text{raw}}$ | Total tokens before deduplication | measured from corpus |
| $\rho_{\text{dup}}$ | Exact-plus-near duplicate fraction removed | minimized; reported per source |
| $D_{\text{eff}}$ | Unique tokens that actually train the model | must cover $D^* \approx 20 N^*$ |
| $\alpha$ | Synthetic share of the final mixture | bounded; keep real anchor $(1 - \alpha)$ |

The synthetic mixture share $\alpha$ enters the same accounting: a corpus of unique tokens $D_{\text{eff}}$ mixed with fraction $\alpha$ synthetic text still has only $(1-\alpha)D_{\text{eff}}$ real anchor tokens, which is why recursive training on mostly synthetic generations causes tail loss and model collapse [11]. FineWeb shows that filtering and deduplication at web scale can outperform raw volume by a wide margin [9], while LIMA demonstrates that about 1,000 carefully curated examples can align a 65B model competitively [10]. The full concept map for corpus construction and scaling laws is in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Synthetic_Data_Pretraining_Corpora_And_Scaling_Laws|Synthetic Data, Pretraining Corpora, and Scaling Laws]].

```python
import re
from hashlib import blake2b

def normalize(text: str) -> str:
    return re.sub(r"\s+", " ", text.lower().strip())

def exact_dedup(records: list[dict]) -> tuple[list[dict], int]:
    seen, kept = set(), []
    for rec in records:
        key = blake2b(normalize(rec["text"]).encode(), digest_size=8).hexdigest()
        if key not in seen:
            seen.add(key)
            kept.append(rec)
    return kept, len(records) - len(kept)

def shingles(text: str, k: int = 3) -> set[str]:
    words = normalize(text).split()
    return {" ".join(words[i:i + k]) for i in range(max(0, len(words) - k + 1))}

def minhash_signature(text: str, num_hashes: int = 64, seed: int = 1) -> tuple[int, ...]:
    sh = shingles(text)
    sig = []
    for h in range(num_hashes):
        vals = [int.from_bytes(blake2b(f"{seed}:{h}:{s}".encode(),
                                       digest_size=4).digest(), "big") for s in sh]
        sig.append(min(vals) if vals else 2**32 - 1)
    return tuple(sig)

def jaccard_estimate(a: tuple[int, ...], b: tuple[int, ...]) -> float:
    return sum(x == y for x, y in zip(a, b)) / len(a)

def near_dedup(records: list[dict], threshold: float = 0.5) -> tuple[list[dict], int]:
    kept, sigs, removed = [], [], 0
    for rec in records:
        sig = minhash_signature(rec["text"])
        if any(jaccard_estimate(sig, prev) >= threshold for prev in sigs):
            removed += 1
            continue
        kept.append(rec)
        sigs.append(sig)
    return kept, removed

BENCHMARK = "what is the return policy for electronics"
def contaminated(text: str, threshold: float = 0.85) -> bool:
    a, b = shingles(text), shingles(BENCHMARK)
    return bool(b) and len(a & b) / len(b) >= threshold

def passes_quality(rec: dict, min_words: int = 5, max_words: int = 200) -> bool:
    words = normalize(rec["text"]).split()
    if not (min_words <= len(words) <= max_words):
        return False
    if "<div" in rec["text"] or "<br" in rec["text"]:
        return False
    return not contaminated(rec["text"])

raw = [
    {"id": 1, "text": "Explain how the return policy for electronics works."},
    {"id": 2, "text": "Explain how the return policy for electronics works."},
    {"id": 3, "text": "Explain how the return policy for electronics works today."},
    {"id": 4, "text": "<div>short</div>"},
    {"id": 5, "text": " ".join(f"word{i}" for i in range(10))},
    {"id": 6, "text": "what is the return policy for electronics"},
    {"id": 7, "text": "Summarize the quarterly report in three concise bullet points."},
]
kept_exact, dup_exact = exact_dedup(raw)
kept_near, dup_near = near_dedup(kept_exact)
kept_clean = [r for r in kept_near if passes_quality(r)]
print(f"raw={len(raw)} exact_dups={dup_exact} near_dups={dup_near} "
      f"kept={len(kept_clean)} ids={[r['id'] for r in kept_clean]}")
# raw=7 exact_dups=1 near_dups=1 kept=3 ids=[1, 5, 7]
```

The pipeline order matters for cost: exact hash deduplication is $O(n)$ and removes identical boilerplate first; MinHash buckets near-duplicates in roughly linear time instead of the $O(n^2)$ pairwise comparison; the quality filter then cheaply rejects HTML, length outliers, and benchmark-contaminated rows; and only surviving examples reach expensive model-based verification or synthetic generation [1][9][10][11].

## Build and experiment task

Build a tiny local **dataset quality & deduplication auditor** in Python on 20–50 sample JSONL `(instruction, response)` records:

1. Include intentional defects: 2 exact duplicates, 1 near-duplicate, 2 rows containing HTML tags (`<div>`, `<br>`), 1 overly short response, and 1 malformed JSON line.
2. Write `audit_dataset.py` to:
   - Parse and count malformed rows.
   - Print length distributions (`min`, `median`, `p95`, `max` character/word counts).
   - Detect and remove exact duplicates and HTML tags.
   - Flag examples with identical instructions but conflicting responses.
   - Export the cleaned records in a consistent chat-template JSONL format without modifying the raw input file.
3. Verify the raw file is untouched and the output JSONL passes a round-trip format check.

## Key takeaways

- In the foundation model era, **data-centric AI** (better curation, filtering, and mixes) beats tweaking model architectures.
- High-quality data meets six criteria: **relevant, aligned with task requirements, consistent, correctly formatted, sufficiently unique, and compliant**.
- Quality and **coverage (diversity)** beat raw size; Llama 3 dedicated ~42% of pre-training and ~36% of SFT to math, reasoning, and code to boost reasoning.
- Start with **50–100 high-quality examples**, plot a dataset-scaling curve (25%/50%/100%), and remember stronger base models need *fewer* SFT examples.
- **Synthesize what you can verify** (unit tests, linters, compilers, back-translation, swapped-order AI judges); mix real data with synthetic data to avoid **model collapse**.
- Deduplication is non-negotiable: repeating 0.1% of data 100 times can halve effective model capability.
- Always **inspect raw examples manually**, keep raw data immutable, strip stray HTML/Markdown, and match training/inference **chat templates and delimiters** character for character.

## Chapter exam

Pass bar: answer at least **6 of 8** correctly without peeking, then log your score and missed questions in [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00_Study_Plan]].

### Question 1

A team wants to improve their chatbot's math reasoning by adding 200,000 unverified synthetic examples from another LLM, rather than carefully curating 10,000 verified examples. What is the risk?

> [!success]- Show solution
> **Answer:** The noisy unverified dataset will likely perform **worse** than the smaller curated set and can amplify hallucinations.
>
> **Why:** Research (e.g., Yi, LIMA) shows a small amount of high-quality, aligned data outperforms orders of magnitude more noisy data. Unverified synthetic reasoning traces teach the model to imitate solution *style* without correctness.

### Question 2

Why does **Llama 3** allocate ~36%–42% of its pre-training and SFT data to math, reasoning, and code—far more than their share of the public internet—yet only ~13% during preference finetuning?

> [!success]- Show solution
> **Answer:** Math, reasoning, and code disproportionately sharpen general **reasoning capabilities** during pre-training and SFT, whereas preference finetuning mirrors **real-world user distribution**.
>
> **Why:** Code and math provide dense, structured, verifiable logic signals. By preference finetuning, the goal shifts to matching the actual topics and tone users prefer in everyday interactions.

### Question 3

You have **150 labeled examples** for a complex customer-support classification task. Do you expect a stronger base model or a smaller, weaker base model to benefit more from finetuning on this tiny set?

> [!success]- Show solution
> **Answer:** The **stronger** base model.
>
> **Why:** Unlike pre-training (where bigger models need more data), finetuning starts from existing capabilities. Stronger base models are already closer to the target behavior and need far fewer examples (as shown in OpenAI's SNLI experiments at 100 examples).

### Question 4

What is **reverse instruction**, and what problem does it solve when synthesizing SFT data?

> [!success]- Show solution
> **Answer:** Reverse instruction starts with high-quality **human-written long-form documents** (like books or Wikipedia articles) and uses an LLM to generate the **prompt/instruction** that would elicit that text.
>
> **Why:** LLMs hallucinate more easily when generating long responses from scratch. Reversing the direction keeps the response factually grounded and human-authored while automating prompt creation.

### Question 5

When using an **AI judge** to create synthetic preference triplets `(prompt, winning, losing)`, how can you prevent **first-position bias**?

> [!success]- Show solution
> **Answer:** Run the AI judge **twice with the two candidate responses swapped**, and keep the triplet only if the judge picks the **same winner both times**.
>
> **Why:** Judges often favor whichever answer appears first. Order-swapping filters out unstable or position-biased comparisons, ensuring cleaner preference data.

### Question 6

What is **model collapse**, and what is the most reliable way to prevent it when using synthetic data?

> [!success]- Show solution
> **Answer:** Model collapse is the irreversible degradation of a model trained recursively on AI-generated data as rare tail events are forgotten. Prevent it by **mixing real human data with verified synthetic data**.
>
> **Why:** Generative models over-sample high-probability patterns and drop rare ones. Anchoring training on real data preserves distribution diversity across model generations.

### Question 7

You need to deduplicate a corpus of **10 million** scraped support articles. Why is naive pairwise comparison a poor choice, and what should you use instead?

> [!success]- Show solution
> **Answer:** Naive pairwise comparison scales quadratically ($O(n^2)$—tens of trillions of comparisons). Use **hashing** (such as **MinHash** or **Bloom filters**) or **dimensionality reduction** with approximate nearest neighbors.
>
> **Why:** Hashing maps similar documents into the same buckets so you only compare candidates inside each bucket, cutting compute time from weeks to minutes.

### Question 8

Your finetuned model learned classification from training inputs formatted as `"{review} -->"`. In production, a developer sends `"{review} --> "` (with one extra trailing space) and accuracy drops sharply. Why?

> [!success]- Show solution
> **Answer:** A trailing space changes tokenization and breaks the **exact format match** between training and inference.
>
> **Why:** Finetuned models rely tightly on the exact delimiters, whitespace, and chat templates seen during training. Any mismatch pushes the input slightly out of distribution.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Chapter 8: data-centric AI, quality criteria, coverage and domain mixes, data quantity, acquisition, augmentation, synthesis, model collapse, and the data processing pipeline.

[2] Tom B. Brown, Benjamin Mann, Nick Ryder et al. (2020). *Language Models are Few-Shot Learners.* arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — GPT-3: reports the training corpus construction and small data-team effort cited in the text.

[3] Jason Wei, Xuezhi Wang, Dale Schuurmans et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models.* arXiv:2201.11903. https://arxiv.org/abs/2201.11903 — Shows that explicit step-by-step reasoning traces elicit multi-step reasoning in large language models.

[4] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* arXiv:2302.04761. https://arxiv.org/abs/2302.04761 — Demonstrates self-supervised generation of API-call training data for tool use.

[5] Rico Sennrich, Barry Haddow, Alexandra Birch (2015). *Neural Machine Translation of Rare Words with Subword Units.* arXiv:1508.07909. https://arxiv.org/abs/1508.07909 — Introduces BPE subword units and back-translation for data augmentation in neural machine translation.

[6] Mark Chen, Jerry Tworek, Heewoo Jun et al. (2021). *Evaluating Large Language Models Trained on Code.* arXiv:2107.03374. https://arxiv.org/abs/2107.03374 — Codex and HumanEval: establishes executable unit-test evaluation for generated code used in synthesis pipelines.

[7] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Studies how to align LLM judges and validators with human preferences, including reducing rater bias.

[8] Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch et al. (2022). *Training Compute-Optimal Large Language Models.* arXiv:2203.15556. https://arxiv.org/abs/2203.15556 — Chinchilla scaling laws showing model size and training tokens should scale jointly for compute-optimal training.

[9] Guilherme Penedo, Hynek Kydlíček, Loubna Ben allal et al. (2024). *The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale.* arXiv:2406.17557. https://arxiv.org/abs/2406.17557 — Shows that deduplication, filtering, and quality classification of web text determine pretraining quality at scale.

[10] Chunting Zhou, Pengfei Liu, Puxin Xu et al. (2023). *LIMA: Less Is More for Alignment.* arXiv:2305.11206. https://arxiv.org/abs/2305.11206 — Demonstrates that a small, carefully curated instruction set can align a large base model competitively.

[11] Ilia Shumailov, Zakhar Shumaylov, Yiren Zhao et al. (2023). *The Curse of Recursion: Training on Generated Data Makes Models Forget.* arXiv:2305.17493. https://arxiv.org/abs/2305.17493 — Analyzes model collapse when generative models are trained recursively on their own outputs without real-data anchors.

**Next chapter:** Your model is finetuned on clean, verified data. Now let's make it fast and cheap to serve in production: [[AI/01_Courses/AI_Engineering_Huyen/05_Inference_Architecture_And_Feedback/01_Inference_Optimization|01 — Inference optimization]].
