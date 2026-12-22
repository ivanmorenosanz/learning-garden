---
tags:
  - ai
  - ai-engineering
  - foundation-models
  - glossary
  - reference
created: 2026-12-22
updated: 2026-12-22
source:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapters 1–10"
---

# 04 — AI engineering glossary

> Up: [[AI/AI_Engineering/AI_Engineering|AI Engineering index]] · Theme: [[AI/AI_Engineering/AI_Engineering#Theme 6 — Practice labs and reference|Practice labs and reference]] · Prev: [[AI/AI_Engineering/06_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|03 — Practice exam and objective map]] · Next: [[AI/AI_Engineering/AI_Engineering|AI Engineering index]]

**In one sentence:** An A–Z glossary of 99 core terms from Chip Huyen's *AI Engineering* with concise definitions and direct chapter links.

**If you remember only one thing:** Shared, precise vocabulary prevents silent misunderstandings between application engineers, ML engineers, evaluators, and product owners.

## A

| Term | Definition | Chapter |
|---|---|---|
| Adapter | Small trainable module attached to a frozen base model during parameter-efficient finetuning. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Agent | System that uses a foundation model to plan, execute external tools, observe results, and iterate toward a goal. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|Ch. 6]] |
| AI as a judge | Using a foundation model to score, critique, or rank outputs from another (or the same) model. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| AI engineering | Discipline of building production applications on top of pre-trained foundation models. | [[AI/AI_Engineering/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack\|Ch. 1]] |
| AI gateway | Centralized proxy that handles authentication, rate limits, logging, fallbacks, and routing across model providers. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|Ch. 10]] |
| Arithmetic intensity | Ratio of floating-point operations (FLOPs) to bytes transferred from memory; determines compute- vs. bandwidth-bound behavior. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Attention | Transformer mechanism that weights how strongly each token attends to every other token in the context. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |

## B

| Term | Definition | Chapter |
|---|---|---|
| Backpropagation | Algorithm that computes gradients of the loss with respect to trainable weights during training or finetuning. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Batching (continuous) | Serving technique that dynamically inserts new requests into running batches as soon as finished requests leave. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Benchmark contamination | Leakage of public test examples into a model's training data, artificially inflating benchmark scores. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/02_Evaluating_AI_Systems_And_Model_Selection\|Ch. 4]] |
| Best-of-N sampling | Test-time compute method that generates N candidate outputs and selects the best using a verifier or reward model. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| BF16 (bfloat16) | 16-bit floating-point format with the same dynamic range as FP32, widely used for training and serving. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Bits-per-byte (BPB) | Tokenizer-agnostic language modeling loss normalized by UTF-8 bytes. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Bits-per-character (BPC) | Language modeling loss normalized by character count. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| BM25 | Classical keyword-based lexical retrieval ranking function using term frequency, inverse document frequency, and length normalization. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|Ch. 6]] |
| Bradley-Terry model | Statistical model estimating the probability that item A beats item B from latent skill scores. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |

## C

| Term | Definition | Chapter |
|---|---|---|
| Catastrophic forgetting | Loss of previously learned general capabilities when finetuning too aggressively on narrow data. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Chain-of-thought (CoT) | Prompting technique instructing the model to emit intermediate reasoning steps before giving a final answer. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |
| Chunking | Splitting long documents into smaller overlapping or semantic segments for retrieval indexing. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|Ch. 6]] |
| Compute-bound | Workload limited by GPU arithmetic throughput (FLOP/s) rather than memory bandwidth, such as long-prompt prefill. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Constrained decoding | Sampling method that masks invalid tokens at each step so outputs strictly obey a JSON schema or grammar. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Context length | Maximum number of tokens (input plus output) a model can process in a single forward pass. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Cross-entropy | Divergence metric measuring average surprise when a model's predicted distribution approximates the true distribution. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |

## D–E

| Term | Definition | Chapter |
|---|---|---|
| Data leakage | Unintended overlap between training data and evaluation data that invalidates test metrics. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis\|Ch. 8]] |
| Decode phase | Autoregressive token-by-token generation phase, typically memory bandwidth-bound at small batch sizes. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Deduplication | Removing exact or near-duplicate documents (e.g., via MinHash or n-gram Jaccard) to improve quality and prevent leakage. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis\|Ch. 8]] |
| Defensive prompting | Designing prompts and system boundaries to resist jailbreaks, prompt injection, and information extraction. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |
| Dense retrieval | Finding relevant documents using cosine/dot-product similarity between learned vector embeddings. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|Ch. 6]] |
| Distillation | Training a smaller student model to imitate outputs or logits produced by a larger teacher model. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis\|Ch. 8]] |
| Elo rating | Dynamic ranking score updated after pairwise matches based on the difference between actual and expected outcomes. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Embedding | Fixed-length numeric vector representing the semantic meaning of text, code, or multimodal content. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Entropy | Information-theoretic measure of average uncertainty in a probability distribution. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Exact cache | Response cache keyed on an exact normalized query string or hash. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|Ch. 10]] |
| Explicit feedback | User-initiated quality signals such as thumbs-up/down ratings, star scores, or written bug reports. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|Ch. 10]] |

## F–G

| Term | Definition | Chapter |
|---|---|---|
| Few-shot prompting | Supplying a small number of input-output demonstrations inside the prompt to guide model format and behavior. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |
| Finetuning | Adapting a pre-trained model's weights on a smaller task- or domain-specific dataset. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| FlashAttention | IO-aware exact attention kernel that reduces GPU HBM memory reads/writes via tiling. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Foundation model | Large model trained on broad data at scale that can be adapted to many downstream tasks. | [[AI/AI_Engineering/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack\|Ch. 1]] |
| FP32 / FP16 | 32-bit and 16-bit IEEE floating-point number formats trading precision/range for memory and compute speed. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Functional correctness | Evaluating generated code, SQL, or actions by executing them against deterministic tests. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Goodput | Effective throughput counting only requests that satisfy latency SLO targets (TTFT/TPOT). | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Gradient checkpointing | Trading extra recomputation during the backward pass to cut activation memory usage during training. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Grouped-query attention (GQA) | Attention variant sharing key/value heads across groups of query heads to shrink the KV cache. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Guardrails | Input and output safety, policy, schema, and grounding checks wrapping a model call. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|Ch. 10]] |

## H–L

| Term | Definition | Chapter |
|---|---|---|
| Hallucination | Confident generation of factually false or unsupported statements not grounded in source context. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/02_Evaluating_AI_Systems_And_Model_Selection\|Ch. 4]] |
| Hybrid retrieval | Combining lexical retrieval (BM25) and dense vector retrieval to capture both exact keywords and semantics. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|Ch. 6]] |
| Implicit feedback | Passive behavioral signals such as copy, accept, regenerate, heavy edit, or session abandonment. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|Ch. 10]] |
| In-context learning (ICL) | Model's ability to adapt its behavior from instructions and examples inside the prompt without weight updates. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |
| Indirect prompt injection | Attack where malicious instructions are hidden inside external data such as web pages, PDFs, or emails. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |
| Jailbreaking | Adversarial prompting designed to bypass a model's safety alignment and trigger disallowed outputs. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |
| KV cache | Stored key and value tensors from prior tokens so decode steps avoid recomputing attention over the full prefix. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Latency | Total elapsed time from sending a request until the complete response is received (`TTFT + TPOT × N_out`). | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Logits | Unnormalized raw score vector output by a model over its vocabulary prior to softmax conversion. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| LoRA | Low-Rank Adaptation: PEFT method representing weight updates as a product of two low-rank matrices `B·A`. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |

## M–P

| Term | Definition | Chapter |
|---|---|---|
| Memory bandwidth-bound | Workload limited by how fast weights and KV cache can be moved from GPU HBM to compute units. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Memory capacity-bound | Workload limited by total available GPU VRAM (e.g., fitting model weights or large KV caches). | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| MinHash | Locality-sensitive hashing technique for fast approximate Jaccard similarity deduplication at scale. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis\|Ch. 8]] |
| Min-p sampling | Dynamic sampling filter keeping tokens whose probability is at least `min_p × p_max`. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Mixture of Experts (MoE) | Sparse architecture activating only a subset of feedforward expert sub-networks per token. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Model collapse | Degradation of generative quality and diversity when models train repeatedly on unfiltered synthetic outputs. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis\|Ch. 8]] |
| Model merging | Combining weights from multiple finetuned models (e.g., linear interpolation or SLERP) without extra training. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Model router | Classifier or heuristic layer directing incoming queries to the cheapest/fastest model capable of handling them. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|Ch. 10]] |
| Observability | Capturing traces, prompt/model versions, latency metrics, costs, and feedback to diagnose production issues. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|Ch. 10]] |
| PagedAttention | Virtual-memory-style KV-cache allocator that stores non-contiguous blocks to eliminate fragmentation. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Pairwise comparison | Evaluation format asking a judge or human which of two candidate outputs is better. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| PEFT | Parameter-Efficient Finetuning: updating only a tiny fraction of weights (such as LoRA adapters) to save memory. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Perplexity | Exponential of cross-entropy measuring a model's effective uncertainty per token. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Position bias | Tendency of an AI judge to prefer whichever answer appears first (or last) regardless of quality. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Post-training | Alignment stages after pre-training, typically supervised finetuning (SFT) followed by preference finetuning. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Preference finetuning | Training step (e.g., RLHF or DPO) aligning outputs with human preference pairs rather than next-token imitation alone. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Prefill phase | Initial forward pass processing the entire input prompt in parallel to produce the first token and KV cache. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Prefix caching | Reusing precomputed KV-cache blocks for shared leading prompt prefixes across multiple requests. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Prompt injection | Attack that manipulates a model into overriding system instructions with untrusted input text. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |

## Q–S

| Term | Definition | Chapter |
|---|---|---|
| QLoRA | Finetuning LoRA adapters on top of a frozen 4-bit quantized base model (NF4) with paged optimizers. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| Quantization | Representing model weights or activations with fewer bits (e.g., FP8, INT8, INT4) to shrink memory and speed inference. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/01_Finetuning_Memory_And_PEFT\|Ch. 7]] |
| RAG | Retrieval-Augmented Generation: grounding model responses with relevant chunks retrieved from an external store. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|Ch. 6]] |
| ReAct | Agent loop interleaving Reasoning traces, Tool Actions, and Environment Observations. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|Ch. 6]] |
| Reciprocal Rank Fusion (RRF) | Rank-aggregation formula combining multiple retrieval rankings via `sum(1 / (k + rank))`. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|Ch. 6]] |
| Reranker | Second-stage model (typically a cross-encoder) that re-orders top retrieved documents for higher precision. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/02_RAG_Agents_And_Memory\|Ch. 6]] |
| Reverse prompt engineering | Attempting to extract a product's hidden proprietary system prompt via adversarial queries. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |
| Roofline model | Visual hardware analysis plotting achievable FLOP/s against arithmetic intensity to identify compute vs. bandwidth limits. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| ROUGE-L | Overlap metric measuring similarity between generated and reference text using longest common subsequence. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Self-enhancement bias | Tendency of an AI judge to assign higher scores to outputs generated by its own model family. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Semantic cache | Cache returning a stored response when a new query's embedding is sufficiently close to a prior query. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/02_AI_Engineering_Architecture_And_User_Feedback\|Ch. 10]] |
| Speculative decoding | Using a small draft model to propose tokens verified in parallel by a large target model to speed decode. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Structured output | Constraining model generation to match a deterministic schema such as JSON, enum, or grammar. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Supervised finetuning (SFT) | Training a base model on curated prompt-response pairs to teach instruction-following behavior. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Synthetic data | Training or evaluation examples generated programmatically or with AI models rather than collected purely from humans. | [[AI/AI_Engineering/04_Finetuning_And_Datasets/02_Dataset_Engineering_And_Synthesis\|Ch. 8]] |
| System prompt | Developer-controlled instruction block defining role, tone, constraints, and policies before user input. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |

## T–Z

| Term | Definition | Chapter |
|---|---|---|
| Temperature | Scalar dividing logits before softmax; lower values sharpen output probabilities, higher values flatten them. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Test-time compute | Spending extra inference compute (e.g., Best-of-N, chain-of-thought, search) to boost output quality. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Throughput (TPS) | Total output tokens generated per second across all concurrent requests. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Tokenization | Converting raw text into discrete integer tokens using algorithms such as BPE or SentencePiece. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Top-k sampling | Restricting next-token sampling to the `k` highest-probability tokens. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| Top-p (nucleus) sampling | Restricting next-token sampling to the smallest set of top tokens whose cumulative probability reaches `p`. | [[AI/AI_Engineering/01_Foundations_And_Models/02_Understanding_Foundation_Models\|Ch. 2]] |
| TPOT (Time Per Output Token) | Average latency between consecutive generated tokens during the decode phase. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| TTFT (Time to First Token) | Elapsed time from sending a request until the user receives the very first output token. | [[AI/AI_Engineering/05_Inference_Architecture_And_Feedback/01_Inference_Optimization\|Ch. 9]] |
| Verbosity bias | Tendency of an AI judge to favor longer, more detailed-looking responses even when shorter ones are better. | [[AI/AI_Engineering/02_Evaluation_And_Model_Selection/01_Evaluation_Methodology_And_Judges\|Ch. 3]] |
| Zero-shot prompting | Asking a model to perform a task using only instructions, with zero input-output examples. | [[AI/AI_Engineering/03_Prompting_RAG_And_Agents/01_Prompt_Engineering_And_Defense\|Ch. 5]] |

**Return to index:** [[AI/AI_Engineering/AI_Engineering|AI Engineering index]]
