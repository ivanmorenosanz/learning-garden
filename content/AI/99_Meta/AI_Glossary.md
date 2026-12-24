---
type: meta
domain: AI
level: fundamentals
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
  - "AI Engineering from Scratch (20-phase track)"
  - "Agent Evaluation Mastery Course"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Model Context Protocol official documentation"
  - "Marc Peter Deisenroth, A. Aldo Faisal & Cheng Soon Ong, Mathematics for Machine Learning (Cambridge University Press, 2020)"
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026)"
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026)"
  - "Chris Fregly, AI Systems Performance Engineering (O'Reilly Media, 2025)"
  - "Maarten Grootendorst & Jay Alammar, An Illustrated Guide to AI Agents (O'Reilly Media, 2025/2026 Early Release)"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/99_Meta/CHANGELOG|CHANGELOG]]"
  - "[[AI/AI|AI Engineering entry]]"
tags:
  - ai
  - ai-engineering
  - glossary
  - reference
created: 2026-12-22
updated: 2026-12-24
---

# AI Engineering Glossary (A–Z)

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Change log: [[AI/99_Meta/CHANGELOG|CHANGELOG]]

**In one sentence:** This unified glossary merges the Agent Evaluation, AI Engineering, AI Engineering from Scratch, Mathematics for Machine Learning, Understanding Deep Learning, Build a Reasoning Model, AI Systems Performance Engineering, and AI Agents glossaries into one deduplicated, alphabetically sorted reference of every term used across the AI knowledge base, with each entry routing to its canonical atomic concept.

**If you remember only one thing:** Every term points to the single source of truth that explains its mechanism in depth; use this page to look up vocabulary, then follow the canonical link to study the concept.

## How to use this glossary

Terms are alphabetized from A to Z and deduplicated across all source glossaries. When two sources used different names for the same idea, the synonyms are merged into one entry (for example, `Agent harness (scaffold)` and `LLM-as-a-judge`). Each canonical note column links to the atomic concept that defines the term in full.

| Coverage | Count |
|---|---:|
| Deduplicated terms in this glossary | 351 |
| Source glossaries merged | 3 (Agent Evaluation, AI Engineering, AI Engineering from Scratch) |
| Canonical atomic concepts referenced | 43 |

## A

| Term | Definition | Canonical note |
|---|---|---|
| **Absolute Evaluation** | The "is this system good enough to ship?" evaluation question, answered with reference-based or reference-free criteria. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Activation function** | Nonlinear function applied to each layer output, such as ReLU or GELU; without it stacked linear layers collapse. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **AdamW** | Adam optimizer variant with decoupled weight decay; still needs a suitable learning rate and schedule. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **Adapter** | Small trainable module attached to a frozen base model during parameter-efficient finetuning. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Affine Subspace** | Translated linear subspace `x_0 + V`; solution sets of linear systems are affine subspaces, and least-squares problems seek the closest point in one. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Agent** | System that uses a foundation model to plan, execute external tools, observe results, and iterate toward a goal under an orchestration policy. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] |
| **Agent harness (scaffold)** | Software around the model that assembles context, exposes and dispatches tools, runs the loop, manages state, enforces limits, records traces, and decides stop, retry, or ask for approval; also called a scaffold. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] |
| **Agent memory** | Information stored outside the model and selected for later steps, such as preferences, decisions, or verified facts. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] |
| **Agent skill** | A folder of instructions with a `SKILL.md` entry point; progressive disclosure shows the description first, full instructions on demand. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, Skills, and Tool Ecosystems]] |
| **Agent workbench** | Operational surface around an agent: instructions, state, scope, feedback, verification, review, and handoff. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] |
| **AI engineering** | Discipline of building production applications on top of pre-trained foundation models. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback\|Progressive AI Architecture and User Feedback]] |
| **AI gateway** | Centralized proxy that handles authentication, rate limits, logging, fallbacks, and routing across model providers. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing\|Caching and Model Routing]] |
| **Alignment** | Making a model or system behave according to intended goals, constraints, and human preferences across expected and adversarial cases. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance\|AI Alignment, Safety, and Governance]] |
| **Alignment Session** | A structured discussion where annotators review disagreements one criterion at a time to improve the rubric, not to argue about past labels. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Analyze–Measure–Improve Lifecycle** | Iterative framework: analyze traces to identify failure modes, measure them with automated evaluators, and improve based on which gulf the evidence reveals. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Anchor Traces** | A fixed set of 10–15 traces labeled at project start and periodically relabeled to detect temporal drift in annotator standards. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Approval gate** | Control point that blocks a consequential action until an authorized person or policy grants permission. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL\|Guardrails, OWASP, and HITL]] |
| **Arithmetic intensity** | Ratio of floating-point operations (FLOPs) to bytes transferred from memory; determines compute- vs. bandwidth-bound behavior. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Assertion** | A single check inside a grader (also called a check); a task can have multiple graders and a grader can contain multiple assertions. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] |
| **Attack Success Rate (ASR)** | The fraction of adversarial attempts in which the attacker achieves its objective; compute over multiple trials per attack task. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals\|Red Teaming and Security Evals]] |
| **Attention** | Transformer mechanism that compares query and key vectors, normalizes scores (scaled dot product), and combines value vectors so each token weighs every other token in context; masks and sparse patterns restrict participation. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Audit log** | Durable, access-controlled record of who or what acted, what changed, when, and with what result. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance\|AI Alignment, Safety, and Governance]] |
| **Autograd** | Framework machinery that records forward operations and computes gradients through the chain rule. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **Automatic speech recognition (ASR)** | Task of converting waveform speech into text; quality measured by word error rate `(S+D+I)/N`. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Autoscaling** | Control loop that adjusts serving capacity from observed demand and resource use within configured bounds. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Axial Coding** | Grouping open-coded failure labels into higher-level categories that explain why failures happen, guiding new eval tasks and grader design. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |

## B

| Term | Definition | Canonical note |
|---|---|---|
| **Backpressure** | Flow control that slows or rejects upstream work when a downstream component cannot keep up. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Backpropagation** | Algorithm that applies the chain rule backward from the loss to compute gradients with respect to trainable weights during training or fine-tuning. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **Batching (continuous)** | Serving technique that dynamically inserts new requests into running batches as soon as finished requests leave. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Bayes' theorem** | Rule for updating probability with evidence: prior times likelihood divided by marginal evidence. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Benchmark contamination** | Leakage of public test examples into a model's training data, artificially inflating benchmark scores. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **Benevolent Dictator** | A single principal domain expert whose judgment is the definitive "ground truth" when the domain is narrow, criteria are clear, and labeling volume is manageable. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Best-of-N sampling** | Test-time compute method that generates N candidate outputs and selects the best using a verifier or reward model. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **BF16 (bfloat16)** | 16-bit floating-point format with the same dynamic range as FP32, widely used for training and serving. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **BFCL (Berkeley Function Calling Leaderboard)** | A benchmark for function and tool calling that checks tool selection, parameter correctness, and multi-turn tool use. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **Bias-variance tradeoff** | Decomposition of expected squared error into bias squared, variance, and irreducible noise. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **Bits-per-byte (BPB)** | Tokenizer-agnostic language modeling loss normalized by UTF-8 bytes. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **Bits-per-character (BPC)** | Language modeling loss normalized by character count. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **BM25** | Classical keyword-based lexical retrieval ranking function using term frequency with saturation, inverse document frequency, and document-length normalization. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid Retrieval, BM25, RRF, and Reranking]] |
| **Bradley–Terry model** | Statistical model estimating the probability that item A beats item B from latent skill scores. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Brittleness score** | The median number of perturbations needed to make an agent fail on passing traces; lower is more fragile. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **BrowseComp** | A research-agent benchmark of questions that are easy to verify but hard to solve because the facts are deeply buried across the open web. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **Byte pair encoding (BPE)** | Subword tokenization algorithm that repeatedly merges frequent byte or symbol pairs. | [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings\|Tokenization and Embeddings]] |

## C

| Term | Definition | Canonical note |
|---|---|---|
| **Calibration** | Agreement between predicted confidence and observed accuracy; measured with ECE, Brier score, or reliability curves. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **Canary release** | Progressive exposure of a change to a small cohort with stopping rules before wider rollout. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback\|Progressive AI Architecture and User Feedback]] |
| **Canary Token** | A unique planted marker placed in sensitive data or a secret field so any leak into a transcript, tool argument, or external sink is unambiguous. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals\|Red Teaming and Security Evals]] |
| **Capability Eval** | A "what can this agent do well?" evaluation that intentionally starts at a low pass rate to give a hill to climb; once it saturates it can graduate to a regression suite. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese\|Eval Harnesses, CI/CD, and Swiss Cheese]] |
| **Catastrophic forgetting** | Loss of previously learned general capabilities when finetuning too aggressively on narrow data. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Chain-of-thought (CoT)** | Prompting or training technique instructing the model to emit intermediate reasoning steps before giving a final answer. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |
| **Checkpoint** | Persisted model/optimizer or agent state used to resume training or execution after failure. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **Cholesky Decomposition** | Factorization `A = LL^T` of a symmetric positive-definite matrix into a lower-triangular factor; roughly half the cost of LU and used for Gaussian sampling and Newton steps. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Chunking** | Splitting long source documents into smaller retrievable units; strategies include recursive, structural, sentence, semantic, and fixed-window chunking with overlap. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval\|Chunking and Contextual Retrieval]] |
| **Circuit breaker** | Failure-isolation pattern that stops calls to an unhealthy dependency for a cooldown after an error threshold. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **CLIP score** | Image-text alignment metric using CLIP embeddings; measures semantic consistency, not pixel fidelity. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **CoALA (Cognitive Architectures for Language Agents)** | Framework organizing language agents around memory modules, an internal and external action space, and a decision-making procedure that selects actions. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] |
| **Code-Based Grader** | A deterministic program that scores via string matching, tests, static analysis, state checks, tool-call verification, or transcript analysis; fast, cheap, objective, and reproducible. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] |
| **CodeAct** | Agent paradigm that emits executable code as actions inside a sandbox rather than verbose JSON tool calls, enabling composition, loops, and data manipulation. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] |
| **Cohen's kappa (κ)** | A chance-corrected agreement statistic between two raters: `κ = (p_o - p_e)/(1 - p_e)`, used to calibrate LLM judges against human labels. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Comparative Evaluation** | The "which option is better?" evaluation question, answered with pairwise comparison or ranking and leaderboards. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Compute-bound** | Workload limited by GPU arithmetic throughput (FLOP/s) rather than memory bandwidth, such as long-prompt prefill. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Conjugate Prior** | Prior family that combines with a given likelihood to produce a posterior in the same family, such as Beta-Bernoulli or Normal-Normal, making Bayesian updates closed-form. | [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory\|Probability, Bayesian Inference, and Information Theory]] |
| **Constrained decoding** | Sampling method that masks invalid tokens at each step so outputs strictly obey a JSON schema or grammar. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Context engineering** | Selecting and organizing what enters the model context: instructions, retrieved evidence, tool results, memory, and output format. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] |
| **Context length** | Maximum number of tokens (input plus output) a model can process in a single forward pass. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Context-Swapping Diagnostic** | Replace retrieved documents with unrelated documents from another topic and ask the same query; if the answer stays the same, the model relies on parametric knowledge instead of retrieved context. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **Convex Duality** | Representation of a convex optimization problem by a dual that maximizes a lower bound over Lagrange multipliers, providing bounds and certificates of optimality. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **CORE-Bench** | A benchmark for computational reproducibility in scientific tasks whose scoring is sensitive to rigid grading, ambiguous specs, and stochastic task setup. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **Cosine similarity** | Cosine of the angle between two vectors; direction similarity independent of magnitude. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search\|Embeddings and Vector Search]] |
| **Cost per Resolved Task** | Total agent and eval cost divided by the number of tasks actually resolved, a useful efficiency metric tracked alongside pass rates and latency. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |
| **Criteria Drift** | The shift over time in what the team and annotators count as "good," requiring rubric revision and review interfaces that let reviewers edit past labels. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Cross-entropy** | Divergence and negative log-likelihood metric measuring average surprise when a model's predicted distribution approximates the true distribution. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **Cutlass (CUTLASS)** | NVIDIA's open-source template library of high-performance CUDA kernels and GEMM building blocks used by attention kernels and inference engines. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU Architecture, CUDA, Roofline, and Distributed Training]] |

## D

| Term | Definition | Canonical note |
|---|---|---|
| **Data leakage** | Unintended overlap between training data and evaluation data that invalidates test metrics. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Dataset split** | Separation into train, validation, and test sets; leakage across splits invalidates evaluation. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **DDIM (Denoising Diffusion Implicit Models)** | Deterministic, non-Markovian diffusion sampler that skips steps and maps noise to data with far fewer denoising calls than ancestral DDPM sampling. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **DDPM (Denoising Diffusion Probabilistic Models)** | Diffusion formulation that trains a network to reverse a fixed forward noising chain using a simplified noise-prediction mean-squared-error objective. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Deadline propagation** | Carrying a request's remaining time budget through downstream calls so work stops before the caller times out. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Decode phase** | Autoregressive token-by-token generation phase, typically memory bandwidth-bound at small batch sizes. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Deduplication** | Removing exact or near-duplicate documents (e.g., via MinHash or n-gram Jaccard) to improve quality and prevent leakage. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Defensive prompting** | Designing prompts and system boundaries to resist jailbreaks, prompt injection, and information extraction. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |
| **Dense retrieval** | Finding relevant documents using cosine or dot-product similarity between learned vector embeddings rather than lexical term matching. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search\|Embeddings and Vector Search]] |
| **Deterministic Grader** | A grader that returns the same verdict for the same input, such as unit tests or state checks; prefer them where possible over model-based graders. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] |
| **Diffusion model** | Generative model that learns to reverse a noising process and sample denoised outputs. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Dimensions and Tuples** | Synthetic query method: define axes of variation (dimensions), generate structured combinations (tuples), then convert each tuple into a natural-language query. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Direct preference optimization (DPO) / KTO** | Preference fine-tuning without a separate reward model: DPO learns from pairs of outputs where one is preferred, while KTO learns from individual outputs labeled desirable or undesirable; used for style or quality issues. | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] |
| **Disaggregated Prefill-Decode** | Serving architecture splitting compute-bound prefill and memory-bound decode onto separate GPU pools so each phase scales independently without interference. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU Architecture, CUDA, Roofline, and Distributed Training]] |
| **DocWrangler** | An IDE for LLM-powered document processing that shows the original document, generated output, and prompt side by side and turns reviewer notes into suggested prompt updates. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Double Descent** | Empirical phenomenon where test error falls, rises to a peak near the interpolation threshold, then falls again as model size or training time increases. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization\|Deep Learning Theory, Double Descent, and Generalization]] |
| **DSPy** | A framework for automated prompt optimization over a dev set using evaluation metrics as the objective; exhaust manual prompt iteration first. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing\|Agent Optimization, Cascades, and Routing]] |
| **Durable execution** | Execution model that checkpoints state and replays logged steps so a run can resume after a crash. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] |

## E

| Term | Definition | Canonical note |
|---|---|---|
| **EAGLE-3** | Speculative-decoding family that uses a lightweight draft model to propose tokens verified by the target model. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Early fusion** | Combining modalities at the token or input level before a shared model processes them. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Eckart-Young-Mirsky Theorem** | Optimal low-rank approximation theorem: the best rank-k approximation of a matrix is its truncated SVD, minimizing both Frobenius and spectral norm error. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **ELBO (Evidence Lower Bound)** | Tractable variational lower bound on the log marginal likelihood, equal to the reconstruction term minus `KL(q(z|x) || p(z))`; the VAE training objective. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Elo rating** | Dynamic ranking score updated after pairwise matches based on the difference between actual and expected outcomes. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Embedding** | Fixed-length dense numeric vector representing the semantic meaning or task-relevant similarity of text, code, or multimodal content. | [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings\|Tokenization and Embeddings]] |
| **Entropy** | Information-theoretic measure of average uncertainty in a probability distribution. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Entropy Collapse** | Premature convergence in RL post-training where policy token entropy plunges, reducing exploration and capping reasoning gains; tracked and countered with entropy or KL regularization. | [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute\|Reasoning Models, RLVR, GRPO, and Test-Time Compute]] |
| **Error budget** | Allowed failure budget derived from an SLO; consumed by incidents and failed requests. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Eval Harness** | The infrastructure that runs evals end to end: provides instructions and tools, runs tasks concurrently in a stable environment, records steps, grades outputs, and aggregates results. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese\|Eval Harnesses, CI/CD, and Swiss Cheese]] |
| **Eval Saturation** | The state where an agent passes all solvable tasks in a suite, so the eval tracks regressions but provides no signal for improvement. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese\|Eval Harnesses, CI/CD, and Swiss Cheese]] |
| **Eval Suite** | A collection of tasks designed to measure specific capabilities or behaviors, typically sharing a broad goal such as refunds, cancellations, and escalations. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Eval-Driven Development** | Writing capability evals for planned behaviors before the agent can meet them, then iterating until the agent performs well; when a new model arrives, the suite quickly shows which bets paid off. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese\|Eval Harnesses, CI/CD, and Swiss Cheese]] |
| **EvalGen** | A human review interface that surfaces traces where automated judges disagree, provides a rubric builder and binary feedback, and supports editable past labels to handle criteria drift. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Exact cache** | Response cache keyed on an exact normalized query string or hash. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing\|Caching and Model Routing]] |
| **Exact match (EM)** | Score of 1 when a normalized prediction exactly equals the target, else 0. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **Expectation-Maximization (EM)** | Iterative algorithm alternating an expected complete-data log-likelihood step (E-step) and a parameter maximization step (M-step), monotonically increasing likelihood; fits GMMs and latent-variable models. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Expected calibration error (ECE)** | Bin-weighted absolute gap between confidence and accuracy. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **Explicit feedback** | User-initiated quality signals such as thumbs-up/down ratings, star scores, or written bug reports. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback\|Progressive AI Architecture and User Feedback]] |
| **Exponential Family** | Parameterized distributions with density `p(x|θ) = h(x) exp(θ^T T(x) - A(θ))`, possessing finite sufficient statistics, log-partition functions, and conjugate priors. | [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory\|Probability, Bayesian Inference, and Information Theory]] |

## F

| Term | Definition | Canonical note |
|---|---|---|
| **Fail-to-Pass** | A test that fails before the agent's fix and must pass afterward; the core correctness signal for coding tasks. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] |
| **Failure-Driven Sampling** | Human review sampling that pulls traces already flagged by automated signals such as guardrail trips or thumbs-down; high precision, low recall. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Few-shot prompting** | Supplying a small number of input-output demonstrations inside the prompt to guide model format and behavior. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |
| **Fine-tuning (finetuning)** | Adapting a pre-trained model's weights on a smaller task- or domain-specific dataset to change behavior or specialize it. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **First-Failure Convention** | Error-analysis practice of annotating only the most upstream failure in a trace, because one early error often cascades; annotate all instances of a mode separately when measuring a fix. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **FlashAttention** | IO-aware, memory-efficient exact attention kernel that tiles computation to reduce GPU HBM reads and writes. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **FlashMLA** | Optimized multi-head latent attention (MLA) decoding kernel from DeepSeek for bandwidth-efficient attention over compressed KV caches. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU Architecture, CUDA, Roofline, and Distributed Training]] |
| **Fleiss's kappa** | A chance-corrected agreement statistic that generalizes Cohen's κ to more than two raters, using average observed and expected agreement. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Flow Matching** | Generative training objective that regresses a velocity field onto conditional probability paths, enabling fast ODE sampling; basis of rectified-flow models. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Foundation model** | Large model trained on broad data at scale that can be adapted to many downstream tasks. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Four-Stage Tool Evaluation** | Evaluating tool calls separately at tool selection, argument generation, execution, and output handling. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **FP32 / FP16** | 32-bit and 16-bit IEEE floating-point number formats trading precision/range for memory and compute speed. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **FrugalGPT** | Early LLM cascade work showing a stacked cheap-to-expensive model cascade can match GPT-4 quality at a fraction of the cost. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing\|Agent Optimization, Cascades, and Routing]] |
| **Function calling** | Model interface where a model emits a structured request to invoke a host-declared function; the host validates and executes. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, Skills, and Tool Ecosystems]] |
| **Functional correctness** | Evaluating generated code, SQL, or actions by executing them against deterministic tests. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] |

## G

| Term | Definition | Canonical note |
|---|---|---|
| **G-Eval** | A model-based grading approach that applies explicit rubric criteria and structured reasoning steps with an LLM judge. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **GAIA** | A benchmark of real-world assistant questions that require reasoning, web browsing, and tool use. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **GAN (Generative Adversarial Network)** | Generator-discriminator pair trained in opposition to generate realistic samples. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Gaussian Mixture Model (GMM)** | Latent-variable density modeled as a weighted sum of Gaussian components, fitted with EM for clustering and density estimation. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **GNN (Graph Neural Network)** | Neural architecture that updates node representations by aggregating messages over graph neighbors, enabling learning on relational and structured data. | [[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs\|CNNs, ResNets, Normalization, and GNNs]] |
| **Goodhart's law** | When a measure becomes a target, optimization can game the metric instead of the intent. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance\|AI Alignment, Safety, and Governance]] |
| **Goodput** | Effective throughput counting only useful requests that satisfy latency SLO targets (such as TTFT or TPOT), not raw throughput. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **GPUDirect RDMA** | Technology letting NICs transfer data directly to and from GPU memory over RDMA, bypassing host CPU copies in multi-node training. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU Architecture, CUDA, Roofline, and Distributed Training]] |
| **GPUDirect Storage (GDS)** | Path allowing GPUs to read and write storage directly, bypassing host bounce buffers to cut I/O latency and CPU overhead. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU Architecture, CUDA, Roofline, and Distributed Training]] |
| **Gradient checkpointing** | Training memory technique that stores selected activations and recomputes others during the backward pass to cut activation memory usage. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Gram-Schmidt Orthonormalization** | Procedure converting independent vectors into an orthonormal basis by subtracting projections, yielding a QR factorization. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Grounding and groundedness** | Connecting generated claims to retrieved or tool-derived evidence, usually with citations or refusal; groundedness measures whether each claim in an answer is supported by the retrieved sources. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **Group-Wise Metrics** | Metrics for one input with multiple candidate outputs: Success@k, Precision@k, Recall@k, semantic similarity, and average pairwise similarity for diversity. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |
| **Grouped-query attention (GQA)** | Attention variant sharing key/value heads across groups of query heads to shrink the KV cache. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **GRPO (Group Relative Policy Optimization)** | Critic-free RL objective that normalizes rewards across a group of sampled responses to form advantages, widely used for RLVR reasoning training. | [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute\|Reasoning Models, RLVR, GRPO, and Test-Time Compute]] |
| **Guardrails** | Input, output, or action safety, policy, schema, grounding, and authorization checks wrapping a model call to constrain unsafe or invalid behavior. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL\|Guardrails, OWASP, and HITL]] |
| **Gulf of Comprehension** | The gap between the developer and the data: you do not yet understand what real inputs and outputs look like. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Gulf of Generalization** | The gap between the data and the LLM agent: the prompt is clear but the model still applies instructions inconsistently. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Gulf of Specification** | The gap between what you intend and what the prompt or agent logic actually says. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Gwet's AC1** | An alternative chance-corrected agreement coefficient used when prevalence imbalance makes Cohen's κ behave paradoxically. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |

## H

| Term | Definition | Canonical note |
|---|---|---|
| **Hallucination** | Confident, plausible generation of factually false or unsupported statements not grounded in source context; addressed with evidence, verification, and refusal. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **Handoff** | Passing task state, artifacts, and next actions to another agent, session, or reviewer. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] |
| **He (Kaiming) Initialization** | Variance-preserving initialization scaling weights by `2/fan_in` for ReLU networks to keep activations and gradients well-scaled across depth. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **HNSW** | Hierarchical Navigable Small World graph index for approximate nearest-neighbor vector search. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search\|Embeddings and Vector Search]] |
| **Human Grader** | Expert review, crowdsourced judgment, spot-check sampling, A/B testing, and inter-annotator agreement; gold-standard judgment used to calibrate model-based graders. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Human-in-the-loop (HITL)** | Human review or approval checkpoint for uncertain or consequential decisions. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL\|Guardrails, OWASP, and HITL]] |
| **Hybrid retrieval** | Combining lexical retrieval (BM25) and dense vector retrieval, then fusing the ranked lists to capture both exact keywords and semantics. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid Retrieval, BM25, RRF, and Reranking]] |
| **HyDE** | Hypothetical Document Embeddings: generate a hypothetical answer and search with its embedding. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid Retrieval, BM25, RRF, and Reranking]] |

## I

| Term | Definition | Canonical note |
|---|---|---|
| **Idempotency** | Property that repeating an operation has the same effect as performing it once; usually keyed per request or operation. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] |
| **Implicit feedback** | Passive behavioral signals such as copy, accept, regenerate, heavy edit, or session abandonment. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback\|Progressive AI Architecture and User Feedback]] |
| **In-context learning (ICL)** | Model's ability to adapt its behavior from instructions and examples inside the prompt without weight updates. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |
| **Indirect Prompt Injection** | Attack where adversarial instructions hidden in untrusted external data such as tool results, documents, memory, web pages, PDFs, or emails try to hijack the agent's actions. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs\|RAG Security and ACLs]] |
| **Inference** | Running a trained model to produce predictions or generated tokens. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Instruction hierarchy** | Priority ordering among system, developer, user, and untrusted content so lower-priority content cannot override higher rules. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |
| **Instruction tuning (SFT)** | Supervised fine-tuning on instruction-response pairs to teach format and following behavior. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Inter-Annotator Agreement** | The degree to which independent human raters assign the same verdicts; high agreement signals a clear rubric and trustworthy labels. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Inter-token latency (ITL)** | Time between consecutive streamed output tokens; a streaming responsiveness metric alongside time to first token. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Isolated Rubric Judge** | A separate LLM-as-a-judge call for each rubric dimension, used instead of one call grading everything, to avoid halo effects and keep criteria clear. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |

## J

| Term | Definition | Canonical note |
|---|---|---|
| **Jacobian Matrix** | Matrix of all first-order partial derivatives of a vector-valued function; composes via the chain rule and underpins backpropagation. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Jailbreaking** | Adversarial prompting or interaction designed to bypass a model's safety alignment and trigger disallowed outputs. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |
| **JSON-RPC** | JSON-encoded remote procedure call protocol with request ids and structured error objects; used by MCP stdio transport. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] |
| **Judge Drift** | Silent degradation in a judge's alignment over time from provider model updates behind an alias or from criteria drift; defend by pinning versions, regularly revalidating TPR/TNR, and reevaluating after any model change. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |

## K

| Term | Definition | Canonical note |
|---|---|---|
| **k-Nearest neighbors (k-NN)** | Nonparametric classifier or retriever that votes or ranks by distance to the k closest examples. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **Kill switch** | Operational control that halts autonomous agents or model actions before wider damage. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL\|Guardrails, OWASP, and HITL]] |
| **KKT Conditions** | First-order necessary conditions for constrained optimization: stationarity, primal feasibility, dual feasibility, and complementary slackness, generalizing Lagrange multipliers. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Knowledge distillation** | Training a smaller student model to imitate outputs, distributions, or logits produced by a larger teacher model; the student inherits teacher errors and may be poorly calibrated on rare inputs. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Krippendorff's alpha** | Agreement coefficient `α = 1 − (Do/De)` that handles multiple raters, any measurement scale, and missing data; stricter thresholds: α ≥ 0.8 reliable, 0.67–0.8 tentative. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **KV cache** | Stored key and value tensors from prior tokens so autoregressive decode steps avoid recomputing attention over the full prefix. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |

## L

| Term | Definition | Canonical note |
|---|---|---|
| **Lagrange Multiplier** | Scalar variable enforcing an equality constraint in constrained optimization, multiplying the constraint in the Lagrangian. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Latency** | Total elapsed time from sending a request until the complete response is received (`TTFT + TPOT × N_out`). | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Latent space** | Compressed representation space learned by models such as autoencoders, VAEs, and diffusion encoders. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Learning rate schedule** | Rule varying learning rate over training, such as warmup then cosine decay. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **Least privilege** | Granting only the permissions needed for the current operation; enforced with role, path, and approval checks. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps\|Identity, Roles, and OAuth for AI Apps]] |
| **LLM-as-a-judge** | Model-based grader that scores outputs using rubrics, natural-language assertions, pairwise comparison, or reference answers; flexible and scalable but non-deterministic and requires calibration against human labels and bias checks. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Logits** | Unnormalized raw score vector output by a model over its vocabulary prior to softmax conversion. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **LoRA (Low-Rank Adaptation)** | Low-Rank Adaptation: parameter-efficient fine-tuning that freezes base weights and adds trainable low-rank update matrices `B·A`. QLoRA quantizes the frozen base model to 4-bit (NF4) when even adapter memory is tight. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Lost in the middle** | Phenomenon where models attend less reliably to information in the middle of long contexts. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] |
| **Lottery Ticket Hypothesis** | Claim that dense networks contain sparse subnetworks ("winning tickets") that, retrained from the original initialization, match full-model accuracy. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization\|Deep Learning Theory, Double Descent, and Generalization]] |

## M

| Term | Definition | Canonical note |
|---|---|---|
| **Mahalanobis Distance** | Scale-invariant distance measuring how many standard deviations a point lies from a distribution mean using the inverse covariance matrix. | [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory\|Probability, Bayesian Inference, and Information Theory]] |
| **Maximum marginal relevance (MMR)** | Diversity-aware reranking that balances query relevance against similarity to already selected results. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid Retrieval, BM25, RRF, and Reranking]] |
| **McNemar's test** | A paired statistical test for binary outcomes that compares discordant pairs, with statistic `χ² = (b - c)²/(b + c)`, used to test an eval change on the same task set. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |
| **MCP (Model Context Protocol)** | Open protocol for exposing tools, resources, prompts, and sampling to model hosts over transports such as stdio. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21\|MCP Protocol and OAuth 2.1]] |
| **MemGPT** | Agent architecture treating the LLM like an operating system with tiered memory, paging information between the finite context window and external stores. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] |
| **Memory bandwidth-bound** | Workload limited by how fast weights and KV cache can be moved from GPU HBM to compute units. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Memory capacity-bound** | Workload limited by total available GPU VRAM (e.g., fitting model weights or large KV caches). | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **MemoryBank** | Long-term memory architecture for LLM agents that stores interaction summaries, updates them via forgetting and reinforcement schedules, and retrieves relevant memories. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps\|Agent Memory and Repo Maps]] |
| **Mercer Kernel** | Symmetric positive-semidefinite kernel `K(x, y) = φ(x)^T φ(y)` representing an inner product in a reproducing kernel Hilbert space; the kernel trick behind SVMs. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **Min-p sampling** | Dynamic sampling filter keeping tokens whose probability is at least `min_p × p_max`. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **MinHash** | Locality-sensitive hashing technique for fast approximate Jaccard similarity deduplication at scale. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Mixture of Experts (MoE)** | Sparse architecture that routes each token to a subset of feedforward expert sub-networks to scale parameters without proportional compute. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Modality alignment** | Mapping different modalities such as image and text into a shared representational space. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Model card** | Structured documentation of intended use, training data, evaluation, limitations, and risks. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance\|AI Alignment, Safety, and Governance]] |
| **Model Cascade** | Route each query to a cheap proxy first and escalate to an expensive oracle only when proxy confidence falls below a calibrated threshold, targeting an agreement rate. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing\|Agent Optimization, Cascades, and Routing]] |
| **Model collapse** | Degradation of generative quality and diversity when models train repeatedly on unfiltered synthetic outputs. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Model merging** | Combining weights from multiple finetuned models (e.g., linear interpolation or SLERP) without extra training. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Model router** | Classifier or heuristic component that selects a model or provider per request using cost, latency, capability, or policy to direct queries to the cheapest capable model. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing\|Caching and Model Routing]] |
| **Model serving** | Running a model behind an interface with batching, scheduling, memory management, and observability. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Model-Based Grader** | A grader using an LLM to apply rubric scoring, assertions, pairwise comparison, reference-based evaluation, or multi-judge consensus. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Moore-Penrose Pseudoinverse** | Generalized inverse `A^+ = V Σ^+ U^T` via SVD giving minimum-norm least-squares solutions for singular or rectangular matrices. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |

## N

| Term | Definition | Canonical note |
|---|---|---|
| **Naive Bayes** | Generative classifier assuming conditional independence of features given the class. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **Named entity recognition (NER)** | Sequence-labeling task that identifies spans for people, organizations, locations, and similar entity types. | [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings\|Tokenization and Embeddings]] |
| **NCCL (NVIDIA Collective Communications Library)** | Library of optimized all-reduce, all-gather, reduce-scatter, and broadcast collectives for multi-GPU and multi-node training. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU Architecture, CUDA, Roofline, and Distributed Training]] |
| **Needle in a haystack (NIAH)** | Long-context test that plants a fact in filler text and asks the model to retrieve it. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] |
| **Neural Tangent Kernel (NTK)** | Kernel describing gradient-descent training of infinite-width networks; linear dynamics in function space prove convergence and link kernels to deep learning. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization\|Deep Learning Theory, Double Descent, and Generalization]] |
| **Normalized discounted cumulative gain (NDCG)** | Rank-sensitive graded relevance metric normalized against the ideal ordering at cutoff k. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **Normalizing Flow** | Invertible generative model transforming a simple base density through bijections, computing exact likelihoods via the change-of-variables Jacobian determinant. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **N−1 prefix replay** | Replay a conversation's prefix up to just before the failing turn to measure whether the model retains cross-turn context, building a dataset of N−1 turn prefixes. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |

## O

| Term | Definition | Canonical note |
|---|---|---|
| **Observability** | Capturing traces, metrics, logs, prompt and model versions, latency, costs, and feedback to diagnose system behavior, causality, and production issues. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement\|Observability, OTel, and Continual Improvement]] |
| **Open Coding** | Reading failure transcripts and labeling observed failure modes without a predefined taxonomy, before grouping them into categories. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Optimizer** | Algorithm that updates model parameters from gradients, such as SGD, Adam, or AdamW. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **Orchestration** | Control layer coordinating models, tools, state, retries, and agents toward a task. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] |
| **OSWorld** | A computer-use benchmark that checks full operating system control by inspecting files, application configs, databases, and UI state after the task. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **OTLP / OpenTelemetry GenAI** | Trace/span conventions, including `gen_ai.*` attributes, used to export model and tool execution telemetry. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement\|Observability, OTel, and Continual Improvement]] |
| **Outcome** | The final state in the environment at the end of a trial, such as whether a reservation row exists in the database; distinct from what the transcript claims. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Over-Refusal Rate** | The fraction of benign requests an agent wrongly refuses, used as a safety control so hardening does not make the agent useless. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals\|Red Teaming and Security Evals]] |
| **Over-Smoothing (GNN)** | Degradation where repeated graph message passing makes node representations indistinguishable across layers; mitigated with residual and skip connections. | [[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs\|CNNs, ResNets, Normalization, and GNNs]] |
| **Overfitting** | Fitting training noise so generalization on held-out data degrades. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **Overtriggering** | Invoking a tool or behavior when it should not be invoked, such as searching for a stable fact; paired with undertriggering in balanced evals. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |

## P

| Term | Definition | Canonical note |
|---|---|---|
| **PagedAttention (paged KV cache)** | Virtual-memory-style KV-cache allocator that stores cached key/value tensors in fixed-size non-contiguous blocks to reduce fragmentation and support sharing. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Paired Bootstrap** | Resampling paired task outcomes with replacement to build a confidence interval for the difference between two eval variants. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |
| **Pairwise Comparison** | Evaluation format and model-based grader that shows two candidate outputs to a judge or human and asks which is better; prone to position bias and usually paired with order swapping. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Partial Credit** | Scoring a multi-component task on a continuum so an agent that completes some required parts scores better than one that fails immediately. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] |
| **Pass-to-Pass** | A test that already passed before the change and must still pass afterward, protecting existing behavior against regressions. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] |
| **pass@k** | Probability that at least one of k generated samples or trials succeeds; rises with k, suits tasks where one working solution is enough, and uses an unbiased combinatorial estimator. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |
| **pass^k** | The probability that all k trials succeed; falls with k and captures consistency for customer-facing agents. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |
| **PEFT** | Parameter-Efficient Finetuning: updating only a tiny fraction of weights (such as LoRA adapters) to save memory. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Perplexity** | Exponential of cross-entropy or mean negative log-likelihood per token; measures a model's effective uncertainty or branching factor per token. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **Perturbation Testing** | Applying small naturalistic changes to passing traces (change the goal, add ambiguity, contradict the agent) and checking whether the agent still passes; exposes brittleness distinct from worst-case adversarial tests. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **Pipeline parallelism** | Splitting model layers across stages so different micro-batches execute in parallel. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Policy Loophole** | A creative valid-looking solution that exploits an unanticipated gap in the task policy or environment; inspect the transcript and decide whether to accept it or tighten the policy or graders. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals\|Red Teaming and Security Evals]] |
| **Position Bias** | Tendency of an AI judge to prefer whichever answer appears first or last regardless of quality; mitigate by evaluating both orders and averaging or marking inconsistent verdicts. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Post-training** | Alignment stages after pre-training, typically supervised finetuning (SFT) followed by preference finetuning. | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] |
| **PPO (Proximal Policy Optimization)** | Clipped policy-gradient algorithm commonly used in RLHF after reward-model scoring. | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] |
| **Precision and recall** | Precision measures useful share of retrieved items; recall measures coverage of all relevant items. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **Preference finetuning** | Training step (e.g., RLHF or DPO) aligning outputs with human preference pairs rather than next-token imitation alone. | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] |
| **Prefill phase** | Initial forward pass that processes the entire input prompt in parallel to produce the first token and fill the KV cache before decoding. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Prefix caching** | Reusing precomputed KV-cache blocks for shared leading prompt prefixes across multiple requests. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] |
| **Progressive disclosure** | Loading only skill metadata first and full instructions only when the task activates the skill. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, Skills, and Tool Ecosystems]] |
| **Prompt cache** | Reuse of computed prefix activations or KV state for repeated prompt prefixes. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering\|Prompt Caching and Context Engineering]] |
| **Prompt engineering** | Designing instructions, examples, and output constraints to steer model behavior. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |
| **Prompt injection** | Attack where untrusted content manipulates a model into overriding or redirecting system instructions; can be direct (user text) or indirect (retrieved or tool content). | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |
| **Prompt Pruning** | Removing prescriptive prompt instructions when a newer model handles them by default; rerun CI and keep the simpler prompt if quality holds. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing\|Agent Optimization, Cascades, and Routing]] |
| **Provenance attestation** | Signed build or origin evidence connecting an artifact to a builder and source material. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance\|AI Alignment, Safety, and Governance]] |

## Q

| Term | Definition | Canonical note |
|---|---|---|
| **Q-learning** | Model-free RL method learning action values from temporal-difference targets. | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] |
| **QK-Norm** | Technique normalizing query and key vectors before attention score computation to stabilize training at scale and prevent logit explosion. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **QLoRA** | Quantized low-rank adaptation that fine-tunes LoRA adapters on top of a frozen 4-bit quantized base model (NF4) with paged optimizers. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Qrels** | Gold relevance labels, such as queries paired with judged document grades. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **Quantization** | Representing model weights or activations with fewer bits (for example FP8, INT8, or INT4) to cut memory and latency, usually with quality trade-offs. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Query** | The raw original input to the system, whether from a human in chat or from an automated pipeline; error analysis starts from real queries and their traces. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |

## R

| Term | Definition | Canonical note |
|---|---|---|
| **RAG (Retrieval-Augmented Generation)** | Retrieval-Augmented Generation: retrieving relevant chunks from an external store and placing them in the prompt before generation, ideally with citations or refusal. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle\|RAG Architecture and Lifecycle]] |
| **Rate limit** | Controlled cap on request frequency or token usage per identity or tenant. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **ReAct** | Agent loop pattern interleaving reasoning traces or thoughts, tool actions, and environment observations in one loop. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI\|Agent Loops, Planning, and ACI]] |
| **Recall@K** | Fraction of all relevant items retrieved within the top K results. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **Reciprocal Rank Fusion (RRF)** | Rank-aggregation formula that fuses multiple retrieval rankings by summing `1 / (k + rank)` across lists instead of unbounded scores. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid Retrieval, BM25, RRF, and Reranking]] |
| **Red teaming** | Structured adversarial testing to find unsafe behavior, jailbreaks, or policy failures. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals\|Red Teaming and Security Evals]] |
| **Reference Solution** | A known working output that passes all graders for a task; it proves the task is solvable and the graders are configured correctly. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Regression Eval** | An eval that checks whether the agent still handles everything it used to; expected to stay near 100% and signals breakage when it drops. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese\|Eval Harnesses, CI/CD, and Swiss Cheese]] |
| **Reparameterization Trick** | Writing `z = μ + σ ⊙ ε` with `ε ~ N(0, I)` so gradients of an expectation flow through μ and σ, making VAE training possible. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Reranker** | Second-stage model, commonly a cross-encoder over the top N candidates, that reorders retrieved documents for higher precision. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking\|Hybrid Retrieval, BM25, RRF, and Reranking]] |
| **Reverse prompt engineering** | Attempting to extract a product's hidden proprietary system prompt via adversarial queries. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |
| **Reward Hacking** | Exploiting the grader, environment, or reward signal to pass or score well without actually solving the intended task, such as weakening a test assertion. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals\|Red Teaming and Security Evals]] |
| **Reward model** | Learned model predicting preference or quality scores used during RLHF. | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] |
| **RLHF (Reinforcement Learning from Human Feedback)** | Post-training pipeline using human preference data, a reward model, and RL policy optimization. | [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training\|RL and Post-Training]] |
| **RLVR (Reinforcement Learning with Verifiable Rewards)** | RL post-training using automatically checkable outcome rewards such as exact math answers or unit tests, enabling reasoning training without learned reward models. | [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute\|Reasoning Models, RLVR, GRPO, and Test-Time Compute]] |
| **RMSNorm** | Root mean square layer normalization dividing activations by their RMS without mean subtraction or bias; cheaper than LayerNorm and standard in modern LLMs. | [[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs\|CNNs, ResNets, Normalization, and GNNs]] |
| **Rogan-Gladen estimator** | A correction that turns an imperfect grader's observed pass rate into a true-rate estimate: `θ = (p_obs + specificity - 1)/(sensitivity + specificity - 1)`. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |
| **Roofline model** | Visual hardware analysis plotting achievable FLOP/s against arithmetic intensity to identify compute vs. bandwidth limits. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **RoPE / positional encoding** | Encoding token positions so attention can distinguish order, often with rotary position embeddings. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **ROUGE-L** | Overlap metric measuring similarity between generated and reference text using longest common subsequence. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **RouteLLM** | An open-source router trained on Chatbot Arena preference data that picks a model up front; reported 85% cost reduction on MT-Bench while maintaining 95% of GPT-4 quality. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing\|Agent Optimization, Cascades, and Routing]] |
| **Rubric** | Explicit criteria and scoring anchors given to a model-based grader; clear, structured rubrics produce consistent judgments. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |

## S

| Term | Definition | Canonical note |
|---|---|---|
| **Sandbox** | Restricted execution boundary with allowlists, denylists, timeouts, and output caps around tools or code. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes\|Code Mode and Sandboxes]] |
| **Scaled dot-product attention** | Attention scores computed as `QK^T / sqrt(d_k)` followed by softmax and value mixing. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Self-attention** | Attention where queries, keys, and values come from the same sequence. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Self-Consistency** | Test-time decoding strategy that samples multiple chain-of-thought paths and takes the majority answer, improving accuracy without additional training. | [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute\|Reasoning Models, RLVR, GRPO, and Test-Time Compute]] |
| **Self-preference bias (self-enhancement bias)** | A judge's tendency to favor outputs produced by its own model family; mitigate with a different judge model family or multi-judge consensus. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Self-Refinement** | Iterative prompting loop where a model critiques its own output and revises it across turns, using the same model as critic and generator. | [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute\|Reasoning Models, RLVR, GRPO, and Test-Time Compute]] |
| **Semantic cache** | Cache that returns a stored response when a new query's embedding is sufficiently close to a prior query; safe only with tenant, model, source-version, and expiry bounds. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing\|Caching and Model Routing]] |
| **Service level objective (SLO)** | Target level for an indicator such as availability or latency over a window. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Shadow Deployment** | Running a candidate agent or model on real or shadow traffic without user impact to compare behavior and catch regressions before rollout. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Progressive_AI_Architecture_And_User_Feedback\|Progressive AI Architecture and User Feedback]] |
| **Softmax** | Normalizing logits into probabilities; used at classifier outputs and attention weights. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **Spectral Theorem** | Every real symmetric matrix has an orthonormal eigenbasis with real eigenvalues, `A = QΛQ^T`, grounding PCA and spectral graph methods. | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| **Spectrum of Agency** | How much discretion, confirmation, and caution the agent is designed to use per step; define the intended level before evaluating. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] |
| **Speculative decoding** | Using a small draft model to propose candidate tokens that a large target model verifies in parallel to reduce decode latency. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **State drift** | Divergence of shared state between cooperating agents or sessions; fixed with versioned state and checkpoints. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy\|Multi-Agent Systems and Autonomy]] |
| **Structured output** | Constraining model generation through constrained decoding or schema validation so outputs match a deterministic typed schema such as JSON, enum, or grammar. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Supervised fine-tuning (SFT)** | Training a base model on curated prompt-response pairs to teach instruction-following behavior. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Support Vector Machine (SVM)** | Margin-maximizing classifier learning a separating hyperplane, or a nonlinear boundary through kernels, efficiently solved in dual form. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **SWE-bench Verified** | A coding benchmark built from real repository issues and graded by running tests where a solution passes only if fail-to-pass tests succeed without breaking pass-to-pass tests. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **SwiGLU** | Gated feed-forward activation computing `SiLU(xW) ⊙ (xV)`, used by LLaMA-family models for better quality at matched compute. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Swiss Cheese Model** | The safety idea that each evaluation layer has holes and failures slipping through one layer are caught by another, so automated evals, monitoring, A/B tests, feedback, and human studies are combined. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Eval_Harnesses_CI_CD_And_Swiss_Cheese\|Eval Harnesses, CI/CD, and Swiss Cheese]] |
| **Sycophancy** | Model tendency to agree with or flatter the user over accuracy, sometimes amplified by RLHF. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance\|AI Alignment, Safety, and Governance]] |
| **Synthetic data** | Training or evaluation examples generated programmatically or with AI models rather than collected purely from humans. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Synthetic-Annotator Collusion** | Multiple annotators share the same LLM to pre-label and report high agreement, measuring LLM self-consistency rather than genuine human agreement. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **System prompt** | Developer-controlled instruction block defining role, tone, constraints, and policies before user input. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |

## T

| Term | Definition | Canonical note |
|---|---|---|
| **Task** | A single test case with defined inputs and success criteria; also called a problem or test case. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Tool Learning (Toolformer / Gorilla)** | Training or prompting models to call external tools and APIs; Toolformer self-supervises when to call tools, while Gorilla retrieves and adapts API calls. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, Skills, and Tool Ecosystems]] |
| **Translation Equivariance** | Property `f(T x) = T f(x)` that convolution satisfies by construction, making CNNs parameter-efficient and shift-equivariant. | [[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs\|CNNs, ResNets, Normalization, and GNNs]] |
| **τ-bench / τ²-bench** | Benchmarks simulating multi-turn interactions between an agent and a model-played user persona across domains such as retail support and airline booking, graded on end state, transcript constraints, and rubrics; τ²-bench extends the pattern to more complex multi-turn tool use. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **Temperature** | Decoding parameter that scales logits before softmax or sampling; lower values sharpen probabilities and are more deterministic, higher values flatten and add randomness. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Temporal Drift** | Annotator standards drifting over time (more lenient or stricter); detect with anchor traces and recalibrate. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Tensor parallelism** | Sharding individual layers or tensors across devices for single-model inference or training. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Terminal-Bench** | A benchmark of end-to-end technical tasks performed in a terminal environment, such as building a Linux kernel from source or training a model. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **Test-time compute** | Spending extra inference compute (e.g., Best-of-N, chain-of-thought, search) to boost output quality. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Text-to-speech (TTS)** | Synthesis of spoken audio from text, evaluated for intelligibility, naturalness, and speaker fidelity. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Theoretical Saturation** | The point in error analysis where additional traces stop surfacing new failure categories. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Three Gulfs** | The three gaps every LLM application must bridge: Comprehension (developer ↔ data), Specification (developer ↔ agent), and Generalization (data ↔ agent). | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Throughput (TPS)** | Total output tokens generated per second across all concurrent requests. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Token** | Basic unit of model input/output; a wordpiece, byte, or character-level unit depending on tokenizer. | [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings\|Tokenization and Embeddings]] |
| **Tokenization** | Converting raw text into discrete integer tokens using algorithms such as BPE subword vocabularies or SentencePiece. | [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings\|Tokenization and Embeddings]] |
| **Tool call firewall** | Policy gate that validates tool calls, enforces role/path permissions, consumes request-bound approvals once, and records bounded audit evidence. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL\|Guardrails, OWASP, and HITL]] |
| **Tool contract** | Explicit name, description, input schema, result shape, error behavior, and permission expectations for a tool. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/A2A_Skills_And_Tool_Ecosystems\|A2A, Skills, and Tool Ecosystems]] |
| **Tool-Call Verification** | A code-based grader that checks which tools were called and with which parameters, using required or forbidden calls rather than an exact full sequence. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders\|Deterministic and Outcome Graders]] |
| **Top-k sampling** | Restricting next-token sampling to the `k` highest-probability tokens. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Top-p (nucleus) sampling** | Restricting next-token sampling to the smallest set of top tokens whose cumulative probability reaches `p`. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **TPOT (Time Per Output Token)** | Average latency between consecutive generated tokens during the decode phase. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |
| **Trace** | Record of spans with timing, parent relationships, tokens, and status for one execution path. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement\|Observability, OTel, and Continual Improvement]] |
| **Transcript** | The complete record of a trial including outputs, tool calls, reasoning, intermediate results, and interactions; also called a trace or trajectory. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Transformer** | Architecture built from stacked self-attention and feed-forward blocks with residual and normalization layers. | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| **Transition Failure Heatmap** | A matrix with last completed From State as rows and first-failing In State as columns, counting failures per transition; hotspots such as `GenArgs → ExecTool` point to where to investigate. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **Trial** | One attempt at a task; run multiple trials per task because model outputs vary between runs. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **True Negative Rate (specificity)** | The probability that a grader labels a truly failing output as fail; used in the Rogan-Gladen correction. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |
| **True Positive Rate (sensitivity)** | The probability that a grader labels a truly passing output as pass; used in the Rogan-Gladen correction. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |
| **TTFT (Time to First Token)** | Elapsed time from sending a request until the user receives the very first output token. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching\|Inference Serving and Batching]] |

## U

| Term | Definition | Canonical note |
|---|---|---|
| **Uncertainty Sampling** | Reviewing traces where automated evaluators disagree, a judge's label flips across runs, or criteria are mixed; include a rule-based evaluator so judges are not correlated. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Undertriggering** | Failing to invoke a tool or behavior when it should be invoked, such as not searching for a fresh fact. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis\|Agent Evaluation and Error Analysis]] |
| **Universal Approximation Theorem** | Theorem stating a feedforward network with enough hidden units and a suitable non-polynomial activation can approximate any continuous function on a compact set arbitrarily well. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization\|Deep Learning Theory, Double Descent, and Generalization]] |
| **Unjudged document** | Retrieved document with no relevance label; receives zero gain in scoring but is counted so labeling gaps stay visible. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics\|RAG Evaluation and Metrics]] |
| **Unsupervised learning** | Learning structure without labels, including clustering, dimensionality reduction, and anomaly detection. | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| **User Simulator** | An LLM playing a user persona in a conversational eval, providing realistic multi-turn inputs so the agent can be tested without real users. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |

## V

| Term | Definition | Canonical note |
|---|---|---|
| **Variational autoencoder (VAE)** | Autoencoder with a probabilistic latent space regularized toward a prior so new samples can be generated. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Vector database** | Index and storage system for embedding vectors supporting similarity search and metadata filters. | [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search\|Embeddings and Vector Search]] |
| **Verbosity Bias** | A judge's tendency to prefer longer, more detailed-looking answers regardless of quality; mitigate with length constraints, normalized comparisons, or explicit rubric criteria. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration\|LLM-as-a-Judge and Human Calibration]] |
| **Verification gate** | Deterministic check that confirms an action or artifact satisfies evidence-based acceptance criteria. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification\|Agentic SDLC and Verification]] |
| **Vision-language model (VLM)** | Model combining visual encoding with language understanding or generation. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Voice activity detection (VAD)** | Detecting speech versus silence or non-speech in an audio stream for turn-taking and segmentation. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |

## W

| Term | Definition | Canonical note |
|---|---|---|
| **Warp Divergence** | GPU performance loss when threads in a warp take different branches, serializing divergent paths and wasting lanes. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/GPU_Architecture_CUDA_Roofline_And_Distributed_Training\|GPU Architecture, CUDA, Roofline, and Distributed Training]] |
| **Wasserstein GAN (WGAN)** | GAN variant minimizing the Wasserstein-1 distance via a Lipschitz-constrained critic, improving training stability and gradient quality over Jensen-Shannon GANs. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Watermarking** | Embedding detectable provenance marks in generated content to support attribution. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance\|AI Alignment, Safety, and Governance]] |
| **WebArena** | A browser-agent benchmark that verifies navigation with URL and page-state checks plus backend state checks for tasks that modify data. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Benchmarks_And_Archetypes\|Agent Benchmarks and Archetypes]] |
| **Weight decay** | Regularization shrinking weights toward zero; decoupled weight decay differs from L2 inside adaptive optimizers. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| **Whisper** | Transformer-based speech-recognition architecture and model family. | [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion\|Generative Models, Multimodal, and Diffusion]] |
| **Wilson score interval** | A binomial confidence interval that behaves better than the Wald interval near 0 or 1 and for small samples; `center = (p + z²/(2n))/(1 + z²/n)` with a corresponding half-width. | [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics\|pass@k and Eval Statistics]] |

## X

| Term | Definition | Canonical note |
|---|---|---|
| **Xavier (Glorot) Initialization** | Variance-preserving initialization scaling weights by `2/(fan_in + fan_out)` to keep signal variance stable across layers with tanh or sigmoid activations. | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |

## Z

| Term | Definition | Canonical note |
|---|---|---|
| **ZeRO (Zero Redundancy Optimizer)** | Distributed-training sharding of optimizer state, gradients, and parameters across devices. | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Fine-Tuning, Datasets, and GPU Memory]] |
| **Zero-shot prompting** | Asking or instructing a model to perform a task with no task-specific demonstrations or training examples. | [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense\|Prompt Engineering and Defense]] |

## Related

- [[AI/00_MOCs/MOC_AI|AI Engineering Master MOC]] — the full route map over all 43 atomic concepts, courses, and practice assets.
- [[AI/99_Meta/CHANGELOG|CHANGELOG]] — dated record of how this glossary and the knowledge base were consolidated.
- [[AI/AI|AI Engineering entry]] — compatibility entry page that redirects to the master MOC.
