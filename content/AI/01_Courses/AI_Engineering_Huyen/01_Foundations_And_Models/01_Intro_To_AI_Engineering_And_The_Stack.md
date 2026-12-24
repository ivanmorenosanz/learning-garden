---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 1"
  - "Shannon (1951), Prediction and Entropy of Printed English, Bell System Technical Journal 30(1), DOI: 10.1002/j.1538-7305.1951.tb01366.x"
  - "Devlin et al. (2018), BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding, arXiv:1810.04805"
  - "Brown et al. (2020), Language Models are Few-Shot Learners, arXiv:2005.14165"
  - "Radford et al. (2021), Learning Transferable Visual Models From Natural Language Supervision, arXiv:2103.00020"
related:
  - "[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen)]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback|Progressive AI Architecture and User Feedback]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
tags:
  - ai
  - ai-engineering
  - foundation-models
  - ai-stack
  - course
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Introduction to AI engineering and the stack

> Up: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering index]] · Theme: [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering#Theme 1 — Foundations and foundation models|Theme 1 — Foundations and foundation models]] · Prev: [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/02_Understanding_Foundation_Models|02 — Understanding foundation models]]

> [!abstract] Abstract
> Modern foundation models are large autoregressive or masked neural networks trained on web-scale text with self-supervised next-token or masked-token objectives [1][3][4], then exposed as model-as-a-service APIs. This chapter traces how language modeling evolved from Shannon's statistical entropy [2] through self-supervision and multimodal contrastive pre-training [5] into general-purpose foundation models, and why that shift creates the engineering discipline of adapting pre-built models rather than training task-specific ones from scratch [1]. It analyzes eight recurring use-case categories, a risk-graded enterprise adoption order, and four pre-implementation planning checks—use-case risk, human-AI role design on the Crawl-Walk-Run ladder, defensibility thresholds, and maintenance economics—before organizing the field into a three-layer stack (application development, model development, infrastructure) [1]. The chapter closes with the terminology boundary between prompting/RAG and weight-updating finetuning, and demonstrates how prompt differences such as CoT@32 versus 5-shot invalidate benchmark comparisons.

**In one sentence:** AI engineering is the discipline of building reliable, cost-effective applications on top of pre-built foundation models—shifting engineering effort from training models from scratch to adapting, evaluating, and operating open-ended systems.

**If you remember only one thing:** The barrier to building a convincing AI demo collapsed with model-as-a-service APIs, but the difficulty of shipping a reliable production product—bridging the last mile from 80% to 95%+—is where real AI engineering lives.

> [!info] New to AI engineering?
> Building a web app used to mean writing every function yourself, like hand-carving every brick in a wall. Foundation models are more like leasing a prefabricated wall from a specialist: you do not cast the concrete, but you still have to measure the site, check the wall fits the building, reinforce weak spots, and keep it standing under real weather. AI engineering is the craft of measuring, fitting, reinforcing, and maintaining that leased wall in a live product.

## Prerequisites

- Basic familiarity with software APIs, latency concepts, and how modern web applications are built.
- Optional background reading: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] for production context.
- No prior machine learning training or calculus is required for this chapter; Chapter 2 covers model internals in plain language first.
- Deep dives that pair with this chapter: [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]] for how classical ML metrics and workflows differ from foundation-model work, and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback|Progressive AI Architecture and User Feedback]] for where this chapter's planning arc ends in production.

## 1. The rise of AI engineering

If one word defines AI after 2020, it is **scale**. Modern foundation models require massive datasets, specialized compute clusters, and scarce research talent that only a handful of organizations can afford. That concentration created **model as a service**: a few frontier labs train large models and expose them through APIs so everyone else can build applications without upfront training costs.

Understanding why this shift happened requires tracing four breakthroughs in order: language models, self-supervision, multimodal foundation models, and model adaptation.

```mermaid
flowchart LR
    LM["Language models (1950s–2010s)<br/>Statistical next-word prediction"]
    SS["Self-supervision<br/>Labels inferred from raw text"]
    LLM["Large language models<br/>Billions of parameters, autoregressive"]
    FM["Foundation models (LMMs)<br/>Multimodal + general-purpose"]
    MAAS["Model-as-a-service APIs<br/>Low barrier to build apps"]
    AIE["AI engineering<br/>Prompt, RAG, finetune, evaluate"]

    LM --> SS --> LLM --> FM --> MAAS --> AIE
```

*Figure 1: The four-step path from statistical language models to AI engineering. Each arrow removes a barrier: self-supervision removes human labeling, scale creates capability, multimodal training generalizes past text, and APIs move engineering effort to the application layer [1][4][5].*

### From language models to large language models

A **language model** encodes statistical patterns about one or more languages—intuitively, how likely a unit of text is to appear in a given context. Given `"My favorite color is __"`, an English language model should assign a much higher probability to `"blue"` than to `"car"`. Claude Shannon formalized this statistical view of English, including entropy, in his 1951 landmark paper *Prediction and Entropy of Printed English* [2].

The basic unit of a modern language model is a **token**, not a word or a single character. Depending on the tokenizer, a token can be a whole word, a subword like `ing`, or a punctuation mark. In GPT-4, `"I can't wait to build AI applications"` splits into 9 tokens (with `"can't"` split into `can` and `'t`), and on average 100 tokens equal roughly 75 English words. The complete set of tokens a model knows is its **vocabulary**—for example, 32,000 tokens for Mixtral 8x7B and 100,256 tokens for GPT-4. For the mechanics of subword tokenization and embeddings, see [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]].

Language models use tokens instead of characters or full words for three practical reasons:

- **Meaningful subwords:** Splitting `"cooking"` into `"cook"` and `"ing"` preserves meaning better than raw characters.
- **Smaller vocabulary:** Fewer unique tokens than unique words keeps embedding and output layers computationally manageable.
- **Unknown-word handling:** Unseen or coined words like `"chatgpting"` split cleanly into known pieces (`"chatgpt"` + `"ing"`).

There are two main architectures for language modeling:

| Type | Context used | Classic example | Primary use today |
| --- | --- | --- | --- |
| Masked language model | Before and after the blank (`"My favorite __ is blue"`) | BERT (2018) | Classification, sentiment analysis, embeddings, non-generative understanding |
| Autoregressive (causal) language model | Only preceding tokens (`"My favorite color is __"`) | GPT family, Llama, Claude | Open-ended text generation, chat, coding, reasoning |

*Table 1: Masked versus autoregressive language modeling. BERT-style encoders read both directions for understanding [3], while decoder-only autoregressive models predict left to right and dominate generative applications [1][4].*

Autoregressive models behave like **completion machines**: given a prompt, they predict the next token one step at a time using a finite vocabulary to construct virtually infinite outputs. That open-endedness is why they are called **generative AI**. Crucially, completion is not the same as conversation—an unaligned completion model asked a question may happily "complete" it by generating a second question rather than an answer.

> [!note] Formal definition
> **Autoregressive language model.** A model $p_\theta$ factorizes a token sequence $x_1, \dots, x_T$ as
> $$p_\theta(x_1, \dots, x_T) = \prod_{t=1}^{T} p_\theta(x_t \mid x_1, \dots, x_{t-1}),$$
> where $x_t \in \{1, \dots, V\}$ is the token at position $t$, $V$ is the vocabulary size, $\theta$ are the learned weights, and each conditional factor is a categorical distribution over the vocabulary. Training minimizes the negative log-likelihood of this product on raw text, which requires no human labels.

### Why self-supervision unlocked scale

Traditional **supervised learning** requires humans to label examples before training. AlexNet (2012) classified 1 million ImageNet images into 1,000 categories. At $0.05 per image for one labeler, labeling 1 million images costs **$50,000**; double-checking with two labelers doubles that to **$100,000**. Scaling supervised labeling to 1 million object categories would push labeling cost alone toward **$50 million**, and specialist labels (like radiology scans) cost far more.

**Self-supervision** breaks that labeling bottleneck by inferring labels directly from the input data itself. For a language model, the sentence `"I love street food."` automatically produces six training samples with zero human annotation:

| Input (context) | Output (next token) |
| --- | --- |
| `<BOS>` | `I` |
| `<BOS>, I` | `love` |
| `<BOS>, I, love` | `street` |
| `<BOS>, I, love, street` | `food` |
| `<BOS>, I, love, street, food` | `.` |
| `<BOS>, I, love, street, food, .` | `<EOS>` |

*Table 2: Self-supervised training examples generated from the single sentence `"I love street food."` Every token becomes a label for the preceding context, yielding six labeled pairs at zero annotation cost [1].*

The special `<BOS>` (beginning of sequence) and `<EOS>` (end of sequence) tokens tell the model where a document starts and when to stop generating. Because raw text is abundant across books, articles, and the web, self-supervision let language models scale from GPT-1 (**117M** parameters in 2018) to GPT-2 (**1.5B** in 2019) and beyond **100B+** parameters [1][4].

**A parameter** is a learned numeric weight inside the model that updates during training. In general, more parameters mean greater capacity to store patterns—which is why larger models also require more training data to avoid wasting compute. Note the difference from **unsupervised learning**: self-supervised learning still creates labels; it just derives them automatically from the input sequence instead of paying humans.

### From LLMs to multimodal foundation models

Humans do not experience the world through text alone. **Foundation models** generalize beyond text to become **large multimodal models (LMMs)** that ingest and condition on images, audio, video, code, or structured scientific data alongside text tokens.

Self-supervision works across modalities too. OpenAI trained **CLIP** (2021) using *natural language supervision* on **400 million** `(image, text)` pairs scraped from the web—400× larger than ImageNet with no manual labeling [5]. While CLIP itself is an embedding model rather than a generator, multimodal embedding backbones power generative LMMs like LLaVA and Gemini.

Foundation models also mark the shift from **task-specific** models (one model for spam, another for translation) to **general-purpose** models that handle hundreds of tasks out of the box. You then adapt them to your specific domain using three core AI engineering techniques:

- **Prompt engineering:** Guiding behavior with instructions, examples, and formatting—no weight changes.
- **Retrieval-augmented generation (RAG):** Connecting the model to external databases or documents so answers are grounded in current, private context.
- **Finetuning:** Continuing training on domain examples so model weights internalize specialized behavior, style, or latency/cost wins.

Three converging forces turned this shift into the fast-growing discipline of **AI engineering**:

1. **General-purpose capability:** One model family can now write, summarize, translate, code, and synthesize data.
2. **Surging investment and falling costs:** As API competition intensifies, inference cost per capability level drops rapidly—Scribd reported roughly a 100× drop in estimated AI cost for its use cases between April 2022 and April 2023.
3. **Low barrier to entry:** Accessing a frontier model takes one HTTP call instead of a GPU cluster, and instructions can be written in plain English.

> [!question]- Think first: If a pre-trained language model is a "completion machine," why does feeding it a customer question sometimes fail out of the box?
> **Solution:** Because self-supervised pre-training only optimizes for predicting plausible next tokens on web text, not answering user questions as an assistant. Given `"How do I reset my password?"`, a raw base model might predict another FAQ question instead of giving reset instructions. You need post-training (Chapter 2) and clear prompting (Chapter 5) to steer completion toward helpful conversation.

## 2. Foundation model use cases: what works vs. what fails

Because foundation models are general-purpose, a single application often spans multiple patterns—for example, extracting structured JSON from a PDF and answering questions over it. Analyzing both enterprise case studies and 205 open-source AI repositories with 500+ GitHub stars reveals eight recurring use-case categories:

| Category | Consumer examples | Enterprise examples | Where AI shines vs. struggles |
| --- | --- | --- | --- |
| Coding | Side-project generators, tutoring | Copilots, migrations, tests, docs | Shines on boilerplate, tests, docs, and frontend (up to 2× faster on docs, 25–50% faster on generation/refactoring); weaker on deeply ambiguous backend architecture |
| Image and video production | Photo editing, headshots, design | Ad variations, marketing assets | High tolerance for variation makes probabilistic outputs an asset; brand consistency and exact text/layouts still need iteration |
| Writing | Email drafting, essays, fiction | Copywriting, memos, SEO, docs | Strong productivity win (MIT study: 40% less time, 18% higher quality, narrowing the skill gap); risk of generic clichés without style guidance |
| Education | Personal tutoring, essay grading | Onboarding, internal upskilling | Adapts explanations to the learner's pace; hallucinations require grounding or verification |
| Conversational bots | General chat, companions, game NPCs | Customer support, product copilots | Fast triage and 24/7 availability; external bots carry high brand/compliance risk when ungrounded |
| Information aggregation | Summarization, talk-to-your-docs | Market research, meeting breakdowns | Excels at distilling long threads into facts, open questions, and action items; can miss subtle edge cases or fabricate citations |
| Data organization | Semantic photo search | IDP, contract/invoice extraction | Converts unstructured PDFs, logs, and media into searchable schemas; edge-case formatting needs validation |
| Workflow automation | Travel/event planning | Data entry, lead routing, agents | Huge upside when combined with tools; multi-step autonomy compounds errors quickly |

*Table 3: Eight recurring foundation-model use-case categories from enterprise case studies and 205 open-source repositories with 500+ GitHub stars [1].*

Notice the risk gradient in enterprise adoption: companies deploy **internal-facing** applications (internal knowledge search, meeting summaries) much faster than **external-facing** ones (autonomous customer support chatbots). Likewise, even though foundation models are open-ended, many early production wins are **close-ended** tasks such as classification, routing, or structured extraction, because close-ended tasks are far easier to evaluate reliably.

A useful working rule of thumb is to prefer use cases where **humans tolerate drafts or suggestions**, **mistakes are cheap and reversible**, and **output quality is easy to verify**. Writing, coding assistance, and internal search hit all three criteria early; autonomous high-stakes external decisions do not.

Before moving from examples to project scoping, check how those risk boundaries shape real-world rollout order.

> [!question]- Think first: Why did enterprises adopt internal knowledge assistants and classification tasks faster than autonomous external support bots?
> **Solution:** Internal tools let teams build AI engineering muscle while containing privacy, compliance, and reputational blast radius. Close-ended tasks like classification also have clear ground-truth labels, making risk and accuracy far easier to measure before scaling to customers.

## 3. Planning AI applications before writing code

Building a flashy weekend demo with a foundation model is easy. Turning that demo into a defensible, reliable product is hard. Before committing engineering time, work through four planning checks.

### Use-case evaluation: risk, opportunity, and buy-vs-build

Ask *why* you are building this application along three risk levels (highest to lowest):

1. **Existential threat (business continuity):** Competitors using AI could make your core product obsolete (common in document processing, translation, financial analysis, and ad production). Prioritize aggressively and consider owning the capability in-house.
2. **Opportunity capture:** AI boosts revenue, retention, or productivity across sales, support, marketing, and operations. Compare **buy vs. build** carefully—ready-made SaaS tools often win on speed and total cost.
3. **Exploration / R&D:** You are not sure where AI fits yet, but you want informed hands-on capability rather than reacting years too late. Keep scope bounded.

### Role of AI and humans: the Crawl-Walk-Run ladder

Your product design dictates your accuracy and latency requirements across three axes:

- **Critical vs. complementary:** If the app stops working without AI (like Face ID), AI is critical and faces a much higher reliability bar than a complementary helper (like Smart Compose).
- **Reactive vs. proactive:** Reactive features respond to explicit user requests (often latency-sensitive). Proactive features interrupt users opportunistically (latency is flexible, but precision must be high so they do not feel annoying).
- **Dynamic vs. static:** Dynamic features personalize continuously from user feedback; static features update periodically with shared model releases.

For human-in-the-loop rollout, use the **Crawl-Walk-Run** progression:

1. **Crawl:** AI drafts or suggests; human review is mandatory before anything takes effect.
2. **Walk:** AI interacts directly with internal employees who can spot and recover from errors.
3. **Run:** AI handles vetted subsets of external user traffic autonomously (for example, once humans accept 95%+ of AI-drafted replies verbatim for a simple ticket class).

**Bad:** Launching an autonomous customer-facing refund agent on day one because it impressed leadership on 10 demo prompts.

**Good:** Rolling out in Crawl mode (drafting replies for support agents), measuring acceptance rate and error modes on real traffic, and promoting only well-bounded ticket types to Run mode.

### Defensibility, expectations, and the last-mile trap

Because low entry barriers let competitors clone thin API wrappers quickly, evaluate your moat across **technology**, **distribution**, and **data**. With foundation models commoditizing core model capabilities, distribution and proprietary **usage/feedback data flywheels** are usually the strongest long-term advantages. That idea becomes the architecture and feedback loop at the end of the course: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback|Progressive AI Architecture and User Feedback]].

Before launching, define concrete **usefulness thresholds** that tie business goals to measurable engineering metrics:

- **Quality metrics:** Task accuracy, groundedness, or acceptance rate (covered in Chapters 3–4).
- **Latency metrics:** Time to first token (**TTFT**), time per output token (**TPOT**), and total end-to-end latency.
- **Cost metrics:** Cost per request or per resolved task.
- **Trust metrics:** Fairness, safety, privacy, and interpretability where relevant.

Plan realistically for the **last-mile challenge**. In AI applications, getting from 0% to 60–80% quality can take days or weeks, while closing the gap from 80% to 95%+ takes months of error analysis, edge-case hardening, and hallucination mitigation.

A simple cost model makes the planning trade-off explicit. If an application makes $R$ requests per month at token price $c_{\text{in}}$ and $c_{\text{out}}$ per token, then

$$C_{\text{month}} = R \left( n_{\text{in}} c_{\text{in}} + n_{\text{out}} c_{\text{out}} \right),$$

where $R$ is monthly request volume, $n_{\text{in}}$ and $n_{\text{out}}$ are average prompt and completion tokens per request, and $C_{\text{month}}$ is total monthly API spend. Because latency and cost scale with $n_{\text{in}} + n_{\text{out}}$, trimming prompt tokens is often the cheapest optimization before touching the model layer [1].

### Maintenance on a fast-moving train

Shipping v1 is only the start. Model prices fall rapidly, providers retire endpoints, and regulations around privacy, compute access, and intellectual property evolve continuously. Keep your stack modular—with model-agnostic interfaces, prompt/data versioning, and automated regression evaluations—so swapping an upgraded model is a measured experiment rather than a rewrite.

Teams sometimes spend months self-hosting a model to save on API spend, only to watch frontier API providers cut prices in half during the build. Run build-vs-buy cost math with explicit assumptions about future price drops and engineering maintenance burden.

## 4. The AI engineering stack

Rather than chasing every new framework announcement, organize the ecosystem into **three durable layers**. Most teams start at the top and move downward only when real bottlenecks demand it.

```mermaid
flowchart TB
    subgraph L1["Layer 1: Application development (highest growth)"]
        A1["Evaluation & guardrails"]
        A2["Prompt engineering & context construction (RAG, agents)"]
        A3["AI interface & UX"]
    end

    subgraph L2["Layer 2: Model development"]
        M1["Modeling, pre-training & finetuning"]
        M2["Dataset engineering & curation"]
        M3["Inference optimization"]
    end

    subgraph L3["Layer 3: Infrastructure"]
        I1["Model serving & API gateways"]
        I2["Compute (GPUs/TPUs) & data management"]
        I3["Monitoring & observability"]
    end

    L1 --> L2 --> L3
```

*Figure 2: The three-layer AI engineering stack. Application development is the highest-growth layer; teams descend to model development or infrastructure only when an application-layer bottleneck is measured [1].*

Open-source repository growth mirrors this layering: after ChatGPT and Stable Diffusion launched, **application development** exploded fastest, while core **infrastructure** needs (serving, monitoring, data/compute management) stayed largely familiar from classical software and ML operations.

> [!warning] Technical rigor note: benchmark numbers are not model properties
> Headline benchmark scores are measurements of a *system*—model weights plus prompt format, shot count, chain-of-thought budget, sampling settings, and scoring harness—not intrinsic properties of the weights. As the Gemini Ultra example below shows, changing only the prompting protocol moved a reported MMLU score from 83.7% to 90.04%. Treat any cross-vendor benchmark table whose prompting details are missing as unverified, and always reproduce comparisons under one fixed harness before making architecture or procurement decisions.

### AI engineering vs. traditional ML engineering

AI engineering evolved out of ML engineering and keeps its enduring principles—mapping business metrics to technical metrics, running systematic experiments, optimizing cost/latency, and building feedback loops. For the classical foundations of those practices (train/validation/test splits, loss metrics, and experiment discipline), see [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]. However, foundation models change three big realities:

| Dimension | Traditional ML engineering | AI engineering |
| --- | --- | --- |
| Model creation | Train proprietary models from scratch | Adapt pre-built foundation models via APIs or open weights |
| Scale & latency | Smaller models, often sub-100 ms on CPUs or small GPUs | Much larger, autoregressive, GPU-intensive, higher latency |
| Outputs & evaluation | Mostly close-ended (spam/not spam, numeric scores) with exact ground truth | Open-ended text/multimodal outputs where evaluation is far harder |
| Dataset work | Heavy tabular feature engineering | Deduplication, tokenization, context retrieval, quality control |
| Primary differentiator | Proprietary model architecture and training pipeline | Application layer: prompts, context, evals, UX, and feedback loops |

*Table 4: Traditional ML engineering versus AI engineering across five dimensions [1].*

Be precise with **training** terminology—teams frequently misuse these terms:

- **Pre-training:** Training from randomly initialized weights (for InstructGPT, roughly **98%** of total compute and data [7]).
- **Post-training:** Model-developer phase after pre-training (SFT + preference tuning) to make a base model conversational and aligned.
- **Finetuning:** Continuing training on an already trained model to adapt it for a specific application or domain.
- **Prompt engineering / RAG:** Adapting outputs *at inference time without changing model weights*. (Feeding documents into a prompt is **not** "training" or "finetuning" the model.)

**Bad:** Telling stakeholders you "trained the model on our PDFs" when you actually built a RAG pipeline.

**Good:** Saying you "indexed the PDFs for retrieval-augmented generation so the model receives relevant context at inference time without updating weights."

### Why prompt differences distort benchmarks

A critical lesson from Chapter 1 is that **adaptation changes measured performance dramatically**. When Google reported Gemini Ultra's MMLU score in December 2023, it compared **90.04%** using **CoT@32** (chain-of-thought with 32 examples/samples) against GPT-4's **86.4%** reported **5-shot** score. Under the same 5-shot setup, Gemini Ultra scored **83.7%**. Always compare models under identical prompting, context, and evaluation harnesses.

> [!question]- Think first: A product team sees high latency and occasional wrong JSON fields in their API-backed app. Which layer of the AI stack should they fix first?
> **Solution:** Start in **Layer 1 (Application development)**—tighten prompts, use structured outputs/constrained decoding, trim unnecessary context, and verify with automated evals. Move down to **Layer 2 (finetuning or smaller distilled models)** or **Layer 3 (custom serving infrastructure)** only after measuring that Layer 1 cannot meet your usefulness threshold.

## Build and experiment task

Design a one-page **AI application planning brief** for a single realistic workflow you understand well (for example, summarizing weekly engineering notes, triaging incoming bug reports, or extracting fields from PDFs):

1. Classify the use case on all three product-design axes: critical vs. complementary, reactive vs. proactive, and dynamic vs. static.
2. Write concrete **Crawl → Walk → Run** promotion criteria (for example, exact human-acceptance threshold and rollback rule).
3. Define three numeric **usefulness thresholds**: one quality metric, one latency metric (TTFT or total), and one cost-per-request budget.
4. Map which tasks stay in **Layer 1 (Application development)** and what evidence would justify moving down to **Layer 2 (Model development)**.

**Verification criteria:** Every metric has a number and a measurement method; no vague goals like "make it accurate" or "fast enough."

## Key takeaways

- Foundation models emerged from autoregressive language models plus **self-supervision**, which removed the expensive human-labeling bottleneck and enabled scaling to trillions of tokens.
- **Model as a service** lowered the barrier to entry, shifting engineering focus from training models from scratch to adapting, evaluating, and operating existing ones.
- Enterprises deploy **internal-facing** and **close-ended** AI applications faster than external autonomous ones because risks are lower and evaluation is clearer.
- Use **Crawl-Walk-Run** to expand AI autonomy gradually only after measuring real-world acceptance rates and failure modes.
- Expect the **last-mile challenge**: reaching 60–80% quality can take a weekend, while reaching 95%+ production reliability takes months of systematic iteration.
- The **AI engineering stack** has three layers—application development, model development, and infrastructure; always start at the top and move down only when required.
- Never conflate **prompting/RAG** (context at inference time) with **finetuning/training** (updating model weights).
- Benchmark scores are system measurements: prompting protocol and shot count can change reported MMLU by several percentage points, so compare models only under identical harnesses.

## Chapter exam

Pass bar: answer at least **6 out of 8** correctly without peeking. Track your score in [[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00_Study_Plan]].

### Question 1

Why do modern language models tokenize text into subword units instead of individual characters or whole words?

> [!success]- Show solution
> **Answer:** Subword tokens balance vocabulary size, semantic meaning, and handling of unknown or newly coined words.
>
> **Why:** Characters carry almost no meaning individually and produce very long sequences; whole-word vocabularies grow huge and break on typos or novel words. Subwords keep vocabularies compact (for example, 32K–128K tokens) while splitting `"cooking"` or `"chatgpting"` into meaningful pieces. See [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]].

### Question 2

Suppose labeling one image costs $0.05 per annotator, and you want two independent annotators per image for quality control. How much would it cost to label 2 million images? Why does self-supervision avoid this bottleneck for language models?

> [!success]- Show solution
> **Answer:** $200,000 (`2,000,000 × $0.05 × 2`). Self-supervision avoids this cost by deriving labels directly from raw text sequences.
>
> **Why:** In autoregressive language modeling, every token in a sentence automatically serves as the prediction target for the tokens preceding it, allowing models to learn from massive unlabeled corpora at zero human-labeling cost per token.

### Question 3

How does a masked language model (like BERT) differ from an autoregressive language model (like GPT), and which one dominates generative text applications?

> [!success]- Show solution
> **Answer:** A masked model predicts missing tokens using context from both before and after the blank; an autoregressive model predicts only the next token using preceding context. Autoregressive models dominate generation.
>
> **Why:** Because autoregressive prediction naturally chains one token after another from left to right, it scales cleanly to open-ended text, code, and chat generation. Masked models shine on bidirectional understanding tasks like classification and embeddings.

### Question 4

Your team wants to add an AI assistant to a regulated financial product. Between drafting internal analyst summaries and automatically approving customer loan adjustments, which should you launch first under Crawl-Walk-Run, and why?

> [!success]- Show solution
> **Answer:** Launch internal analyst summaries first (**Crawl/Walk**), keeping humans in the loop before considering any external automation (**Run**).
>
> **Why:** Internal, human-reviewed workflows let the team gather real failure data, build evaluation pipelines, and verify usefulness thresholds while keeping financial, compliance, and reputational blast radius minimal.

### Question 5

Explain why a team's weekend prototype that hits 80% accuracy on demo prompts often takes months to ship to production.

> [!success]- Show solution
> **Answer:** This is the **last-mile challenge**: moving from 0% to 80% exploits a foundation model's out-of-the-box strengths, whereas moving from 80% to 95%+ requires handling edge cases, hallucinations, latency, cost, and strict evaluation.
>
> **Why:** Demo prompts rarely represent messy production inputs. Every additional percentage point of reliability demands systematic error analysis, guardrails, and iterative testing.

### Question 6

A vendor claims their new model beat GPT-4 on MMLU by 3.6 percentage points, noting in fine print that their model used `CoT@32` while GPT-4 used `5-shot`. What should you conclude?

> [!success]- Show solution
> **Answer:** The comparison is **not apples-to-apples** and does not prove the vendor's model is inherently stronger.
>
> **Why:** Prompting strategies and sampling budgets dramatically shift benchmark scores (as shown in the Gemini Ultra example: 90.04% with CoT@32 vs. 83.7% with 5-shot). Always re-run comparisons under identical prompts, context, and evaluation harnesses.

### Question 7

Which of the following updates model weights: (a) adding company policies to a system prompt, (b) retrieving passages from a vector database with RAG, or (c) finetuning on 5,000 labeled support conversations?

> [!success]- Show solution
> **Answer:** Only **(c) finetuning** updates model weights.
>
> **Why:** Prompt engineering (a) and RAG (b) adapt model behavior purely through input context at inference time, leaving the underlying model parameters unchanged.

### Question 8

Name the three layers of the AI engineering stack from top to bottom, and state which layer saw the fastest open-source growth after ChatGPT launched.

> [!success]- Show solution
> **Answer:** (1) Application development, (2) Model development, and (3) Infrastructure. **Application development** saw the fastest growth.
>
> **Why:** Pre-built model APIs lowered the barrier to building apps, driving rapid innovation in prompting, context construction, evaluation, and AI UX, while core infrastructure patterns remained largely familiar from classical software and ML operations.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models*. O'Reilly Media. ISBN 978-1-098-16630-4. https://www.oreilly.com/library/view/ai-engineering/9781098166298/ — primary textbook; Chapter 1 defines the rise of AI engineering, use-case categories, planning checks, and the three-layer stack.

[2] Claude E. Shannon (1951). *Prediction and Entropy of Printed English*. Bell System Technical Journal, 30(1), 50–64. DOI: 10.1002/j.1538-7305.1951.tb01366.x — formalizes language as a stochastic process and introduces entropy as a measure of predictiveness.

[3] Jacob Devlin, Ming-Wei Chang, Kenton Lee et al. (2018). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*. arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — introduces masked language modeling with bidirectional context.

[4] Tom B. Brown, Benjamin Mann, Nick Ryder et al. (2020). *Language Models are Few-Shot Learners*. arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — documents GPT-3 autoregressive scaling and in-context learning that motivated model-as-a-service.

[5] Alec Radford, Jong Wook Kim, Chris Hallacy et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision*. arXiv:2103.00020. https://arxiv.org/abs/2103.00020 — introduces CLIP, trained contrastively on 400 million image–text pairs.

[6] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need*. arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — introduces the transformer backbone underlying modern language models.

[7] Long Ouyang, Jeff Wu, Xu Jiang et al. (2022). *Training language models to follow instructions with human feedback*. arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — quantifies pre-training versus post-training compute shares in the InstructGPT pipeline.

**Next chapter:** Now that you know how AI engineering fits together, continue to [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/02_Understanding_Foundation_Models|02 — Understanding foundation models]] to look inside training data, transformer architecture, scaling laws, post-training, and sampling.
