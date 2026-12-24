---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen (2025), AI Engineering: Building Applications with Foundation Models, O'Reilly Media, ISBN 978-1-098-16630-4"
  - "https://github.com/rohitg00/ai-engineering-from-scratch — phases/11-llm-engineering (lessons 01–17)"
  - "Lewis et al. (2020), Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, arXiv:2005.11401"
  - "Hu et al. (2021), LoRA: Low-Rank Adaptation of Large Language Models, arXiv:2106.09685"
  - "Dettmers et al. (2023), QLoRA: Efficient Finetuning of Quantized LLMs, arXiv:2305.14314"
  - "Liu et al. (2023), Lost in the Middle: How Language Models Use Long Contexts, arXiv:2307.03172"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG architecture and lifecycle]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense|Prompt engineering and defense]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - llm-engineering
  - prompt-engineering
  - rag
  - embeddings
  - lora
  - function-calling
  - mcp
  - evaluation
  - guardrails
created: 2026-12-22
updated: 2026-12-24
---

# 02 — LLM engineering, RAG, and LoRA

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI|Theme 4 — LLMs from scratch, LLM engineering, and multimodal AI]] · Prev: [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch|01 — Building and training LLMs from scratch]] · Next: [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models|03 — Multimodal AI, VLMs, and embodied models]]

> [!abstract] Abstract
> Turning a pretrained next-token predictor into a reliable application requires a stack of deterministic contracts around a probabilistic core: explicit prompt specifications, schema-validated outputs, dense and lexical retrieval fused by rank, context budgeting, parameter-efficient adapters, validated tool calls, and measured cost and latency controls [1][2][5]. This chapter reconstructs the repository's `phases/11-llm-engineering` lessons, covering prompt and reasoning patterns [3][4][6], hybrid RAG with BM25 and reciprocal rank fusion [7][8], LoRA and QLoRA fine-tuning [9][10], function calling and MCP [11], prompt caching, evaluation with confidence intervals, guardrails, and the stateful graph orchestration used in production services. The persistent finding is that each quality or cost failure originates at a specific layer — retrieval, context assembly, schema validation, or serving — and must be measured at that layer rather than masked by a larger model.

**In one sentence:** LLM engineering is the discipline of turning a raw next-token predictor into a reliable product through prompt construction, context assembly, retrieval, adapters, tool calling, evaluation, cost control, and guardrails.

**If you remember only one thing:** Every production LLM call is a budget allocation across tokens, latency, money, and risk — prompt design, retrieval, caching, guardrails, and evaluation are all ways of spending that budget deliberately.

> [!info] New to LLM engineering?
> Think of the base model as a brilliant but literal contractor who has never seen your office. Prompt engineering is the work order; retrieval is handing them the right filing cabinet; context budgeting is the size of their desk; LoRA is a short training course on your house style; tool calling is giving them a validated key card; evaluation is inspecting the work; and guardrails are the safety locks on the supply closet.

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch|01 — Building and training LLMs from scratch]] — tokenization, pretraining, SFT, post-training, and inference mechanics.
- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models|03 — NLP tokenization and pre-transformer models]] — text processing, embeddings, and retrieval vocabulary.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|03 — Classical ML and evaluation]] — precision, recall, F1, and statistical confidence.
- [[AI/01_Courses/RAG_Mastery/RAG|RAG & Embeddings]] — the vault's deeper track on retrieval-augmented generation and embeddings.
- [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] — the production platform view of model routing, caching, and observability.

## Theory anchors

Deep theory and math live in the canonical atomic concepts and book tracks; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG architecture and lifecycle]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and contextual retrieval]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and vector search]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid retrieval, BM25, RRF, and reranking]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG evaluation and metrics]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG security and ACLs]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Engineering_And_Defense|Prompt engineering and defense]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt caching and context engineering]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent loops, planning, and ACI]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP protocol and OAuth 2.1]]
- [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and verification]]
- [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/LLM_As_A_Judge_And_Human_Calibration|LLM-as-a-judge and human calibration]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]]
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and model routing]]

```mermaid
flowchart TD
    Q["User query"] --> QP["Query transformation (HyDE, rewrite)"]
    QP --> V["Vector search (TF-IDF or dense embeddings)"]
    QP --> K["BM25 keyword search"]
    V --> R["Reciprocal Rank Fusion (k=60)"]
    K --> R
    R --> RR["Cross-encoder reranker"]
    RR --> CTX["Context budget assembly (child to parent)"]
    CTX --> LLM["Generator with citations"]
    LLM --> EV["Faithfulness and recall evaluation"]
```

*Figure 1: The production LLM engineering pipeline from query to evaluated answer. Retrieval, fusion, reranking, context assembly, generation, and evaluation are separate stages with separate failure modes, so each must be measured independently [1][2].*

## 1. Prompting, reasoning patterns, and structured outputs

A prompt is not a suggestion; it is a specification. The repository's first three lessons treat prompt engineering as interface design: define roles, constraints, examples, output format, and the reasoning procedure that gets the model to the right answer.

### Prompt templates and provider formats

`phases/11-llm-engineering/01-prompt-engineering/code/prompt_engineering.py` defines `PROMPT_PATTERNS` with named templates: `persona`, `few-shot`, `chain-of-thought`, `template-fill`, `critique`, `guardrail`, `decomposition`, and `boundary`. Each pattern has a `template`, `variables`, `temperature`, and `description`. `build_prompt(pattern_name, variables, system_override=None)` renders a template and `build_multi_turn(pattern_name, turns)` handles conversations.

Provider differences are isolated behind formatter functions: `format_openai_request(prompt)` returns a chat-completions request with system and user messages; `format_anthropic_request(prompt)` places system content in a top-level `system` field and supports assistant prefill; `format_google_request(prompt)` emits Gemini contents plus safety settings. `simulate_llm_call(model_name, request)` stands in for a real API, and `run_prompt_test`, `score_response`, `compare_models`, and `run_test_suite` turn prompt writing into a measured experiment.

| Rule | Anti-pattern | Repair |
| --- | --- | --- |
| Be specific | "Be concise" | "Summarize in three bullets, each under 15 words" |
| State output format | "Format it nicely" | Explicit headings, JSON keys, or a JSON Schema |
| Separate instructions from data | User text inline in instructions | Delimiters and XML-like tags around untrusted input |
| Use temperature intentionally | High temperature on extraction | Low temperature for extraction, classification, structured output |
| Avoid contradiction | Five unrelated jobs in one call | One call, one job; decompose into a chain |

*Table 1: Prompt specification checklist. Vague adjectives give the model no gradient to optimize against; format contracts and delimiter boundaries are what make outputs testable [1].*

**Bad:**

```text
Please look at this customer message and be helpful and tell me what it is about.
```

**Good:**

```text
Extract the product name, issue category, and sentiment from the customer message.
Return JSON with keys product, category, sentiment.
Categories: billing, shipping, returns, product_quality, other.
If a field is absent, use null. Do not invent values.
```

### Few-shot, chain-of-thought, self-consistency, and tree-of-thought

`phases/11-llm-engineering/02-few-shot-cot/code/advanced_prompting.py` compares reasoning strategies on the same tasks:

- `build_cot_prompt(question, examples, num_examples=3)` injects worked examples with explicit reasoning steps; `build_zero_shot_cot_prompt(question)` adds "think step by step" [3].
- `self_consistency_solve(question, examples, client, model, n_samples=5)` samples several reasoning traces and votes on the extracted answer via `extract_answer` [4].
- `tree_of_thought_solve(question, client, model, breadth=3, depth=3)` uses `generate_initial_thoughts`, `evaluate_thought`, and `extend_thought` to explore a tree of partial reasoning states [6].
- `react_solve(question, client, model, max_steps=5)` alternates reasoning with actions so the model can use tools or look up observations [12].
- `build_structured_prompt(question, context=None)` uses XML-like section headers (role, task, input, rules) to keep long prompts organized.
- `prompt_chain_solve(question, client, model)` decomposes a task into a sequence of smaller prompts.
- `solve_with_escalation` tries a cheap strategy first, then escalates to a stronger one only when the answer is not confident.

Few-shot examples anchor format and behavior, but example selection matters: similar examples beat random ones. Structured prompting is the bridge between prompt engineering and context engineering — once a prompt has sections for role, task, input, and rules, the next question is what else belongs in the window.

### Structured outputs and constrained decoding

`phases/11-llm-engineering/03-structured-outputs/code/main.py` builds the bridge between free text and typed data. The spectrum runs from JSON mode to JSON Schema, Pydantic-style models, and constrained token decoding.

- `validate_schema(data, schema)` and `_validate` recursively check type, required fields, `enum`, `minimum`, `maximum`, and nested objects.
- `SchemaField` describes a field (`field_type`, `required`, `default`, `enum`, `minimum`, `maximum`), and `model_to_schema(name, fields)` turns a list of fields into a JSON Schema object.
- `python_type_to_schema(field)` maps Python types to JSON Schema types.
- `next_valid_tokens(partial_json, schema)` simulates constrained decoding by returning only token categories that keep the partial JSON valid at each character state.
- `extract_with_retry(text, schema, max_retries=3)` shows the retry-with-validation loop used with providers that do not guarantee the schema at the token level.
- `demonstrate_constrained_decoding`, `simulate_llm_extraction`, `run_schema_validation_demo`, `run_schema_generation_demo`, and `run_nested_schema_demo` exercise the pipeline.

The failure-mode checklist is useful in production reviews: markdown fences around JSON, truncated output when the generation budget is tight, numeric values arriving as strings, extra fields the schema forbids, missing required fields, and nested objects that pass shallow validation but fail recursive validation. Schema validation catches all of these before they reach downstream code.

> [!question]- Think first: why does a schema validator need to check nested objects recursively instead of only validating top-level keys?
> **Solution:** Most real application bugs occur inside arrays or nested objects — a missing `items` type in an array, an invalid enum in a nested field, or a null where a string is required. `validate_schema` and `_validate` recurse by path so errors report exactly which nested field failed, which makes retry prompts and debugging actionable.

```bash
python3 phases/11-llm-engineering/01-prompt-engineering/code/prompt_engineering.py
python3 phases/11-llm-engineering/02-few-shot-cot/code/advanced_prompting.py
python3 phases/11-llm-engineering/03-structured-outputs/code/main.py
```

## 2. Embeddings, context engineering, and retrieval

Retrieval answers a model that knows nothing about your corpus. Context engineering is the broader discipline: deciding what goes into the limited context window so the model has the right evidence to answer [1][5].

### Embeddings and semantic search

`phases/11-llm-engineering/04-embeddings/code/embeddings.py` builds embeddings, similarity metrics, and a vector index from scratch:

- `chunk_text(text, chunk_size=200, overlap=50)` and `chunk_by_sentences(text, max_chunk_tokens=200)` split documents with overlap so context is not cut mid-idea.
- `SimpleEmbedder` fits a vocabulary and IDF weights, then produces normalized TF-IDF vectors; the TypeScript version `TfIdfEmbedder` mirrors it.
- `cosine_similarity`, `dot_product`, `euclidean_distance`, `binarize`, and `hamming_distance` compare vectors.
- `VectorIndex` stores vectors, text, and metadata and searches by `cosine`, `dot`, `euclidean`, or `hamming`.
- `SemanticSearchEngine` wires chunking, embedding, indexing, and search.
- `truncate_embedding(vec, dimensions)` demonstrates Matryoshka-style dimension truncation, where a shorter prefix of an embedding remains useful [13].
- `compare_metrics(engine, query, top_k=3)` shows that metric choice changes the ranking.

Production embeddings move from TF-IDF to neural bi-encoders trained contrastively. The operational question is less "which metric" and more "which index": approximate nearest-neighbor structures such as HNSW return approximate top-k in $O(\log n)$ rather than scanning every vector [14]. Bi-encoders embed query and document separately and compare vectors cheaply; cross-encoders score query–document pairs jointly and are much more accurate but too slow for first-stage retrieval, which is why they belong in a reranking stage.

For the deeper treatment, see [[AI/01_Courses/RAG_Mastery/RAG|RAG & Embeddings]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|03 — Vector embeddings and similarity search]].

### Context budget and lost-in-the-middle

`phases/11-llm-engineering/05-context-engineering/code/main.py` treats the context window as a scarce resource. `count_tokens(text)` and `count_tokens_json(obj)` give a fast estimate. `ContextBudget(max_tokens=128000, generation_reserve=4000)` tracks an explicit `generation_reserve`, an `available` budget, and per-component `allocations`; `allocate(component, content, max_tokens=None)` truncates content to the remaining allowance, and `remaining`, `utilization`, and `report` expose what was spent.

`reorder_lost_in_middle(items, scores)` addresses a documented retrieval effect: models attend most accurately to the beginning and end of a long context and less reliably to material buried in the middle [5]. The function sorts items by relevance and interleaves the highest-scoring items toward the edges of the assembled context. `ConversationManager` compresses old turns to reclaim budget rather than dropping them arbitrarily. `classify_intent(query)` and `select_tools(query, token_budget=2000)` show dynamic tool selection: sending 50 tool definitions when the query only needs 3 wastes thousands of tokens. `ContextEngine` composes budget allocation, reordering, history compression, and tool selection into one assembly pipeline. A coding-assistant context may spend 8,000 tokens on tool definitions and 6,000 on history before any retrieved document; reserve 2,000–4,000 tokens for the model's answer so it does not run out of room mid-output.

### Basic RAG and the full pipeline

`phases/11-llm-engineering/06-rag/code/main.py` builds the canonical pipeline: `chunk_text`, `build_vocabulary`, `compute_tf`, `compute_idf`, `tfidf_embed`, `cosine_similarity`, `search(query_embedding, stored_embeddings, top_k=5)`, `build_rag_prompt(query, retrieved_chunks)`, `simple_generate(prompt, retrieved_chunks)`, and `RAGPipeline` wrapping indexing, retrieval, prompt assembly, and generation [2].

RAG exists because a model's weights encode a training cutoff, not your private data. Fine-tuning teaches behavior or style; retrieval supplies facts that change without retraining. Retraining can cost thousands to six figures per run, while a query-time embedding plus generation call costs fractions of a dollar. For the conceptual overview, read [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|01 — What RAG is and why it exists]].

### Advanced RAG: hybrid search, fusion, reranking, query transformation

`phases/11-llm-engineering/07-advanced-rag/code/main.py` fixes the failure modes of naive top-k retrieval on large corpora:

- `BM25(k1=1.2, b=0.75)` scores keyword matches with term-frequency saturation and document-length normalization [7]. It catches exact terms like `"E-4021"` that vector search may miss.
- `reciprocal_rank_fusion(ranked_lists, k=60)` merges ranked lists without comparable raw scores: it sums $1/(k + \text{rank})$ across lists [8].
- `hybrid_search(query, chunks, vector_embeddings, vocab, idf, bm25_index, top_k=5, retrieval_pool=15)` runs both retrievers, fuses rankings, and returns a candidate pool.
- `rerank(query, candidates, chunks)` is the second-stage cross-encoder-like reranker scoring the pool more carefully before truncation.
- `hyde_generate_hypothesis(query)` and `hyde_search` implement Hypothetical Document Embeddings: draft a plausible answer, then embed the draft to retrieve documents that look like answers rather than questions.
- `create_parent_child_chunks(text, parent_size=200, child_size=50)` embeds small child chunks for precision while returning the larger parent chunk for context.
- `evaluate_faithfulness(answer, retrieved_chunks)` and `evaluate_retrieval_recall(queries_with_relevant, retrieval_fn, k=5)` separate retrieval quality from generation quality [15].

Ambiguous queries break semantic search because many chunks are similar to query words but wrong for the intent. Hybrid retrieval, query rewriting (HyDE, multi-query, step-back), parent-child chunking, metadata filters, and reranking are the standard levers. See [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|04 — Hybrid retrieval, query rewriting, and reranking]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|05 — RAG evaluation and security]].

> [!warning] Technical rigor note — toy RAG sizing defaults
> The lesson fixtures use deliberately small values: `chunk_text(text, chunk_size=200, overlap=50)` and `create_parent_child_chunks(text, parent_size=200, child_size=50)`, plus `BM25(k1=1.2, b=0.75)` in `07-advanced-rag/code/main.py`. These are toy sizes for runnable demos, not production defaults. A typical production baseline is 400–700-token chunks with 10–15% overlap (about 50–80 tokens), parent–child retrieval with 200–300-token children feeding 800–1600-token parents, and a rerank pool of roughly Top 50 fused candidates down to Top 8–15. The standard BM25 default is `k1=1.5, b=0.75`; the lesson's `k1=1.2` is a lesson-level choice. See [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and contextual retrieval]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid retrieval, BM25, RRF, and reranking]] for production rules.


Before moving on, test the claim above against the next checkpoint.

> [!question]- Think first: why does Reciprocal Rank Fusion add `1 / (k + rank)` instead of summing raw BM25 scores and cosine similarities?
> **Solution:** Raw scores from different retrievers are on incompatible scales and distributions, so weighted addition requires arbitrary normalization. RRF only uses rank order, which is comparable across systems, and the constant `k` (commonly 60) damps the influence of top-1 rankings so one retriever cannot dominate absolutely.


The next checkpoint isolates a failure mode of the mechanism just described.

> [!tip] Expert corner: evaluate retrieval and generation separately
> `evaluate_retrieval_recall` answers "did the right chunk make the candidate pool?" while `evaluate_faithfulness` answers "did the answer stay grounded in what was retrieved?" A pipeline can score high on one and fail the other. Fix retrieval recall first; a generator cannot cite a document it never received.

```bash
python3 phases/11-llm-engineering/04-embeddings/code/embeddings.py
python3 phases/11-llm-engineering/05-context-engineering/code/main.py
python3 phases/11-llm-engineering/06-rag/code/main.py
python3 phases/11-llm-engineering/07-advanced-rag/code/main.py
```

## 3. LoRA and QLoRA fine-tuning

When retrieval is not enough — you need a new output format, a domain tone, or a policy the model cannot learn from a prompt — parameter-efficient fine-tuning is the next tool [9][10]. `phases/11-llm-engineering/08-fine-tuning-lora/code/lora.py` implements LoRA and a simulated QLoRA stack in PyTorch.

### The low-rank adaptation mechanism

LoRA freezes the original weight matrix $W \in \mathbb{R}^{d_{\text{out}} \times d_{\text{in}}}$ and learns a low-rank update:

$$
h = W x + \frac{\alpha}{r} B A x, \qquad A \in \mathbb{R}^{r \times d_{\text{in}}},\; B \in \mathbb{R}^{d_{\text{out}} \times r}.
$$

Here $x$ is the input activation, $r$ is the rank (typically 8, 16, or 32), $\alpha$ is the scaling hyperparameter, and $\alpha / r$ scales the adapter's contribution relative to the frozen base. The effective trainable parameter count drops from $d^2$ to $2rd$ [9].

> [!warning] Technical rigor note — 8P versus 16P GPU memory accounting
> The lesson's `56GB` figure mixes a 7B-class result (`14 + 14 + 28 = 56GB`) with an 8B model, and even for 8B the listed components (`16 + 16 + 32`) already sum to 64 GB, not 56 GB. More importantly, the simplified `8P` rule understates memory when Adam runs in BF16 mixed precision with FP32 master weights and optimizer states, the common `16P` convention: about 112 GB for a 7B model before activations. Use `8P` only as a pure-16-bit lower bound, and read [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, datasets, and GPU memory]] for the full per-parameter table and LoRA/QLoRA sizes.

In code: `LoRALayer(in_features, out_features, rank=8, alpha=16)` initializes `A` with `1 / sqrt(rank)` scaling and `B` at zeros so the adapter starts as a no-op, returning `(x @ self.A @ self.B) * self.scaling`. `LinearWithLoRA` wraps a frozen `nn.Linear` and adds the LoRA branch; `inject_lora(model, target_modules, rank=8, alpha=16)` freezes base parameters and replaces matching linear modules. `count_parameters(model)` reports total, trainable, frozen, and trainable percentage. `merge_lora_weights(model)` folds `B @ A` back into the base weight so inference has zero adapter overhead. `quantize_to_nf4(tensor, block_size=64)` and `dequantize_from_nf4` simulate 4-bit normal-float quantization with block scales; `quantize_model(model)` freezes and quantizes base weights for QLoRA-style training [10]. `train_lora` trains only adapter parameters; `save_lora_adapter` and `load_lora_adapter` persist them.

The lesson's memory table explains why QLoRA took over: full fine-tuning of an 8B model needs roughly 56 GB, LoRA on an FP16 base about 18 GB, and QLoRA with a 4-bit base about 6 GB, letting a 24 GB consumer GPU participate [10]. Rank choice is a capacity dial: too low underfits, too high approaches full fine-tuning memory and risks overfitting. Target modules usually include the attention projections (`q_proj`, `k_proj`, `v_proj`, `o_proj`) and often the MLP projections.

Fine-tuning is not always the answer. If the problem is missing facts or a changing corpus, retrieval is cheaper and more current. If the problem is format or tone that a prompt cannot reliably enforce, a small LoRA adapter on a few thousand well-curated examples is often enough.

> [!question]- Think first: why are `B` initialized to zeros in `LoRALayer` while `A` has random initialization?
> **Solution:** With `B = 0`, the LoRA branch `B @ A` is exactly zero at step zero, so the adapted model begins identical to the frozen base model and training cannot destabilize the pretrained representation on the first update. Once gradients flow, `A` provides a nonzero signal into `B`, and the low-rank update grows from zero.


Use the following question to check whether the reasoning above generalizes.

> [!warning] Production trap: merge before serving, but verify the merge
> `merge_lora_weights` is exact for a frozen base and one adapter, but merging multiple adapters or merging into a quantized base can introduce numerical drift. Evaluate the merged checkpoint against the unmerged adapter on the same eval suite before replacing the serving model.

```bash
python3 phases/11-llm-engineering/08-fine-tuning-lora/code/lora.py
```

The longer hands-on build of the same mechanism is in [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA|Classification, instruction finetuning, and LoRA]].

## 4. Function calling, MCP, and prompt caching

Function calling turns the model from a text generator into a controller. The model does not execute anything; it emits a structured tool call, and your code authorizes, validates, and executes it [11][16]. The lesson builds the loop, then introduces MCP as the protocol layer and prompt caching as the cost layer.

### The function-calling loop and tool governance

`phases/11-llm-engineering/09-function-calling/code/function_calling.py` defines a tool registry and a complete execution loop: `register_tool(name, description, parameters, function)` stores tool definitions with a JSON Schema parameter contract; five demo tools — `calculator(expression, precision=2)`, `get_weather(city, units="celsius")`, `web_search(query, max_results=3)`, `read_file(path)`, and `run_code(code, language="python")` — are registered by `register_all_tools`. `simulate_model_decision(user_message, tools, conversation_history)` emits a tool call; `execute_tool_call(tool_call)` dispatches it; `validate_tool_arguments(tool_name, arguments)` checks arguments against the schema; `run_function_calling_loop(user_message, max_iterations=5)` iterates until the model gives a final answer or hits the iteration limit.

Parallel function calling lets the model emit several independent tool calls in one turn for fan-out, reducing latency. Structured outputs constrain the final answer's shape, whereas function calling selects an action and its arguments. The security rules are non-negotiable: never execute model-proposed arguments without schema validation, allowlist tool names, sandbox file and code access, enforce timeouts and iteration limits, and treat tool outputs as untrusted data that can carry injected instructions [17]. Error handling should return a structured error string to the model so it can retry or explain, not silently swallow the failure.

For the protocol-level deep dive see [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP]] in the vault's Agents track.

### Stateless MCP: per-request metadata and explicit results

`phases/11-llm-engineering/14-model-context-protocol/code/main.py` implements the stateless request contract of the `2026-07-28` MCP revision: `PROTOCOL_VERSION = "2026-07-28"`, `SUPPORTED_VERSIONS = (PROTOCOL_VERSION,)`, metadata keys `PROTOCOL_KEY`, `CLIENT_CAPABILITIES_KEY`, `CLIENT_INFO_KEY`, and `SERVER_INFO_KEY`, and `Tool`, `Resource`, and `Prompt` dataclasses where `Tool` includes `destructive: bool`. `request_metadata(client_name, client_version, capabilities, protocol_version)` assembles protocol version, client capabilities, and client info for every request. `MCPServer` registers tools, resources, and prompts and handles discovery and invocation; `MCPClient` attaches metadata to each request and provides discovery helpers. Demo handlers `add(a, b)`, `delete_user(user_id)`, `app_config()`, and `code_review(language, code)` cover a safe tool, a destructive tool, a resource, and a prompt.

The key shift is from a connection-bound handshake to per-request metadata: capability and version context travels with every request. Over HTTP the headers `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` must match the body's `_meta` and method; a mismatch returns HTTP 400 with `HeaderMismatch` code `-32020`. Results are explicit structured objects rather than implicit connection state. The safety posture is outside protocol state: validate authorization and audience on every request, bind local servers to localhost and validate `Origin`, mark mutating tools with `destructiveHint` and require host approval, pass file scope explicitly, and keep stdout reserved for JSON-RPC under stdio while writing diagnostics to stderr.

```bash
python3 phases/11-llm-engineering/14-model-context-protocol/code/main.py
cd phases/11-llm-engineering/14-model-context-protocol/code && python3 -m unittest discover tests -v
```

### Prompt caching: write once, read many

`phases/11-llm-engineering/15-prompt-caching/code/main.py` models provider caching regimes against a traffic stream: `PRICES` encodes input-token, cache-write, cache-read, and Gemini storage rates; `Request(prefix_tokens, suffix_tokens, prefix_key)` splits the cacheable prefix from the changing suffix; `CacheEntry` tracks tokens, write time, and TTL; `ProviderStats` tracks writes, reads, misses, input cost, and storage cost. `simulate_anthropic(requests, ttl_seconds, seconds_between)` models explicit markers with a 5-minute or 1-hour TTL; `simulate_openai(requests, seconds_between)` models automatic caching; `simulate_gemini(requests, ttl_seconds, seconds_between)` models explicit cached content with storage charges; `baseline_cost`, `make_traffic`, and `print_report` compare cached cost against no cache.

The cache-friendly layout is the whole game. Put stable content first — system prompt, tool definitions, long instructions, few-shot examples — and variable content last, with explicit cache markers at the boundary. Anthropic charges a write premium on the first request and roughly a 90% discount on subsequent reads of the same prefix; OpenAI caches automatically; Gemini bills for holding the cached context [1]. Break-even requires enough reuse within the TTL window. Common pitfalls: a timestamp or request ID at the top of the prefix invalidates everything, cache markers placed after variable content, short TTLs on low-traffic endpoints, and assuming caching helps when the prefix changes every call.

```mermaid
sequenceDiagram
    participant U as User code
    participant M as Model with tools
    participant R as Tool registry
    participant S as Tool or MCP server
    U->>M: Messages plus tool schemas
    M->>U: Tool call name and arguments
    U->>R: Validate name and schema arguments
    R->>S: Authorize and execute tool
    S-->>R: Structured result or error
    R-->>U: Tool output (untrusted data)
    U->>M: Append tool output, repeat up to max_iterations
    M-->>U: Final answer
```

*Figure 2: The validated function-calling loop. The model only proposes; the host validates, authorizes, executes, and feeds back a structured observation, with a hard iteration bound [16][17].*

```bash
python3 phases/11-llm-engineering/09-function-calling/code/function_calling.py
python3 phases/11-llm-engineering/15-prompt-caching/code/main.py
```

> [!question]- Think first: why is a stateless MCP server easier to scale across replicas than a connection-bound one?
> **Solution:** If protocol version and capabilities travel with every request, any replica can serve any request without holding per-connection handshake state. That lets a load balancer route freely, makes restarts transparent, and keeps cache keys and authorization checks explicit per request.


The next checkpoint turns the preceding mechanism into a diagnostic question.

> [!important] Tool output is untrusted input
> A retrieved document or web page can contain text shaped like instructions. The model does not distinguish your system prompt from text that claims to be one. Validation, allowlists, sandboxing, and explicit authorization belong in code around the model, not in a polite sentence inside the prompt [17].

## 5. Evaluation, guardrails, cost control, and the production service

The last four pillars turn components into a system you can operate: measure quality before and after changes, bound the blast radius of adversarial input, control spend per request, and wire everything into one service with fallbacks and observability.

### Evaluation: the judge, the rubric, and the confidence interval

`phases/11-llm-engineering/10-evaluation/code/eval_framework.py` provides a small but complete eval harness: `TestCase`, `EvalScore`, and `EvalResult` model inputs, per-criterion scores, and aggregate results. `score_with_llm_judge(input_text, model_output, reference_output=None, criteria=None)` defaults to `relevance`, `correctness`, `helpfulness`, and `safety`; `simulate_judge_score` and `generate_judge_reasoning` model judge behavior [18]. `rouge_l_score(reference, hypothesis)` and `word_overlap_score(reference, hypothesis)` are automated string metrics; `wilson_confidence_interval(successes, total, z=1.96)` and `bootstrap_confidence_interval(scores, n_bootstrap=1000, confidence=0.95)` report uncertainty instead of a bare average. `build_test_suite` defines cases; `run_eval_suite(test_suite, model_name, prompt_version, criteria=None)` runs them; `compare_eval_runs(baseline_results, new_results, criteria=None)` produces a regression report with explicit regressions and improvements.

Rubric design is where evals succeed or fail. Criteria must be observable and independent; a single 1–5 "quality" score conflates relevance, correctness, and style [19]. Sample size matters: a 10-case eval cannot distinguish a small prompt improvement from noise, so the confidence interval is part of the result. Run evals in CI on every prompt or model change, pin the judge model version, and include adversarial and edge-case inputs. For a broader evaluation practice, see [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] and [[AI/01_Courses/Agent_Evaluation/02_Graders_And_Metrics/02_LLM_As_Judge_And_Human_Calibration|LLM-as-judge and human calibration]].

### Guardrails: input, output, and defense in depth

`phases/11-llm-engineering/12-guardrails/code/guardrails.py` builds a layered filter: `GuardrailResult` and `GuardrailReport` hold pass/fail, category, confidence, details, and timing. Input checks are `detect_injection(text)`, `detect_pii(text)`, `classify_topic(text)` against `ALLOWED_TOPICS`, `check_length(text, max_chars=5000, max_words=1000)`, and `filter_toxicity(text)`. Output checks are `scrub_pii_from_output(text)`, `check_relevance(input_text, output_text, threshold=0.15)`, and `check_system_prompt_leak(output_text, system_prompt, threshold=0.4)`. `GuardrailPipeline` runs a configurable sequence of input and output guards, short-circuiting on a blocking result; `GuardrailMonitor` tracks counts and latency.

The architecture is a sandwich: input guardrails before the model, output guardrails after generation, plus monitoring that catches drift and repeated attacks. Guardrails are probabilistic and bypassable; they raise the cost of attacks and reduce accidental leakage, but authorization, rate limits, sandboxed tools, and human approval for destructive actions are the hard boundary. For the platform-side treatment, see [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|05 — Guardrails and safety]].

### Caching, rate limits, routing, and cost tracking

`phases/11-llm-engineering/11-caching-cost/code/caching_cost.py` turns cost into an explicit accounting problem: `calculate_cost(model, input_tokens, output_tokens, cached_input_tokens=0)` prices a call from `MODEL_PRICING` (TypeScript version `calculateCost`). `ExactCache` hashes request content and serves identical repeats; `SemanticCache(similarity_threshold=0.85, max_size=500, ttl_seconds=3600)` embeds requests with `simple_embed` and serves a cached response when `cosine_similarity` exceeds the threshold. `TokenBucketRateLimiter` uses tier configurations (`free`, `pro`, `enterprise`) with capacity, refill rate, and requests per minute. `CostTracker` records per-model and per-feature spend; `classify_complexity(query)` and `route_model(query, tier="pro")` send simple requests to a cheaper model and complex ones to a stronger model [20]; `simulate_llm_call` returns a simulated response and cost; `run_demo` exercises the stack.

A fixed system prompt can consume thousands of dollars a month if sent unchanged on every request, and semantic caching collapses repeated or near-repeated support questions. Budget alerts and circuit breakers turn a misconfigured retry loop into a bounded incident instead of an unbounded invoice. Model routing is the third lever: route by complexity, fall back to a cheaper model on simple tasks, and keep a frontier model for hard reasoning [20]. See [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|04 — Caching and routing]] for the platform architecture view.

### The production service: retry, fallback, streaming, observability

`phases/11-llm-engineering/13-production-app/code/production_app.py` is the integration lesson where all components meet: `ModelName` enum and `resolve_primary_model()` select configuration; `RequestLog` and `CostTracker` record every request and its cost; `PromptTemplate` and `select_prompt(template_name, user_id, variables)` implement versioned prompt management and deterministic A/B routing by user ID; `simple_embedding(text, dim=64)` and `SemanticCache` provide the semantic cache layer; `check_input_guardrails` and `check_output_guardrails` wrap the guardrail sandwich; `estimate_tokens(text)` and `calculate_cost(model, input_tokens, output_tokens)` price a call before it runs; `async def call_llm_with_retry(prompt, model, max_retries=3)` retries transient failures with backoff; `call_with_fallback(prompt, preferred_model=None)` falls back to a secondary model; `async def stream_response(text)` streams tokens for perceived latency. `ProductionLLMService` composes prompt selection, cache lookup, guardrails, LLM calling, cost tracking, logging, and streaming; `run_production_demo` exercises the full flow.

Error handling is three-layered: validate inputs before the model, handle provider failures with retry and fallback, and validate outputs (schema, guardrails, relevance) before returning them. Observability needs per-request latency, token counts, cost, cache hit rate, error rate, refusal rate, and a trace ID linking prompt version, model, and user. Streaming improves time-to-first-token even when total generation time is unchanged, and A/B testing by user ID lets prompt revisions ship gradually.

> [!warning] Production trap: retries multiply cost and load
> A retry loop that fires on every error — including schema failures and guardrail blocks — can turn a bad prompt into a spike in spend and traffic. `call_llm_with_retry` belongs only around transient transport errors; validation and guardrail failures should be handled deterministically, and a circuit breaker should stop the loop when spend or error rate exceeds budget.

```bash
python3 phases/11-llm-engineering/10-evaluation/code/eval_framework.py
python3 phases/11-llm-engineering/11-caching-cost/code/caching_cost.py
python3 phases/11-llm-engineering/12-guardrails/code/guardrails.py
python3 phases/11-llm-engineering/13-production-app/code/production_app.py
```

## 6. Stateful agent graphs and framework tradeoffs

The final two lessons cover the orchestration layer: when an agent is a state graph you can checkpoint, interrupt, and replay, and when a framework is more structure than the task needs [1].

### LangGraph as an explicit state machine

`phases/11-llm-engineering/16-langgraph-state-machines/code/main.py` builds a four-node ReAct graph (`agent -> tools -> agent`) with LangGraph: `State(TypedDict)` uses `Annotated[list[AnyMessage], add_messages]` so message updates are reduced rather than overwritten. `calculator(expression)` and `web_lookup(query)` are decorated `@tool` functions; the calculator allowlists `0123456789+-*/(). ` before evaluating in a restricted namespace. `build_app()` constructs the `StateGraph`, compiles it with a `MemorySaver` checkpointer, and sets `interrupt_before` on the tools node so the graph pauses before any side effect. `run()` executes a two-turn conversation, streams updates, inspects pending tool calls, resumes with `Command(resume=True)`, prints checkpoint history, and demonstrates time travel by forking from an earlier checkpoint. `pretty(msg)` formats messages for the console.

The four superpowers of the graph form are explicit state, checkpointing, human interrupts, and time travel. A hand-written `while True` ReAct loop cannot easily pause before a tool call, resume from a stored checkpoint, or replay an earlier branch. The cost is ceremony: nodes, edges, state schema, and a checkpointer. Reducers are the subtle part — the message list is a reducer field, which is what lets message history accumulate correctly across nodes.

### The framework decision matrix

`phases/11-llm-engineering/17-agent-framework-tradeoffs/code/main.py` turns framework selection into a repeatable function: `Problem` is a frozen dataclass with `has_typed_state`, `has_roles`, `has_dialogue`, `has_parallel_fanout`, `needs_resume`, `needs_human_interrupt`, `total_llm_calls`, and `needs_session_memory`. `Recommendation(framework, reason)` is the output; `recommend(p)` applies a smallest-first decision order. A problem with two or fewer LLM calls and no state, roles, dialogue, fan-out, resume, or interrupt needs returns `"plain python"`. A problem with durable state, human interrupts, or fan-out returns `"langgraph"`. `_check` and `run_tests` validate the decision table; `run_interactive` prompts for problem fields.

The design principle is "pick the framework whose abstractions match the shape of your problem." For a single prompt or two-call pipeline, plain Python and explicit control flow are easier to debug and deploy. When you need typed state, branching, pause/resume, or parallel fan-out, an explicit graph earns its weight. Frameworks that hide state inside callables make debugging and persistence harder, and frameworks built for role-based dialogue are awkward for deterministic workflows.

> [!info] New to LangGraph?
> Start with the explicit graph in `phases/11-llm-engineering/16-langgraph-state-machines/code/main.py`, not with a large framework demo. The graph has four nodes and one checkpointer; every feature — interrupt, resume, history, fork — is visible in that single file before you scale it.


Pause here and connect the result above to the next scenario.

> [!question]- Think first: a three-call deterministic workflow has no state, roles, dialogue, fan-out, resume, or human interrupt. What does `recommend` return, and why is that a lesson about decision tables?
> **Solution:** The final fallback returns `"langgraph"` because the plain-Python branch requires `total_llm_calls <= 2`. None of the state/interrupt/fan-out conditions fire, but the default still returns LangGraph. Read boundary conditions rather than treating a decision table as gospel; plain Python remains reasonable here.

```bash
python3 phases/11-llm-engineering/16-langgraph-state-machines/code/main.py
python3 phases/11-llm-engineering/17-agent-framework-tradeoffs/code/main.py
```

## Key takeaways

- A prompt is a specification: explicit role, task, constraints, examples, output format, delimiter separation of instructions and data, and a reasoning strategy chosen for the task [3][4][6]; structured output is a contract enforced by schema validation and, where supported, constrained decoding.
- Embeddings turn meaning into vectors, but production retrieval depends on chunking, metric choice, approximate indexes such as HNSW [14], hybrid BM25-plus-vector search [7], reciprocal rank fusion [8], reranking, and query transformation [2].
- Context engineering is token budgeting: reserve generation room, reorder around lost-in-the-middle [5], compress history, select only needed tools, and prefer parent-child retrieval over dumping raw chunks.
- LoRA freezes the base weight matrix and learns a low-rank update [9]; QLoRA adds 4-bit quantized base weights, dropping an 8B fine-tune from roughly 56 GB to about 6 GB [10]. Merge before serving and evaluate the merged model.
- Function calling is a validated control loop [16], MCP standardizes discovery and invocation with per-request metadata in its stateless revision, and prompt caching rewards stable-prefix-first layout with large read discounts.
- Evaluation needs a rubric, a pinned judge, confidence intervals, per-criterion regression reporting, and CI integration [18][19]; guardrails are a defense-in-depth sandwich, not a proof of safety.
- Cost control stacks exact and semantic caching, rate limits, token-budget circuit breakers, model routing [20], and a live cost tracker; production services add retry only for transient failures, fallback models, streaming, and per-request observability.
- Stateful agents belong in explicit checkpointed graphs when you need resume, interrupts, or fan-out; for two or fewer calls, plain Python is the right framework.

## Chapter exam

**Pass bar:** Answer at least 6 of 8 correctly without opening a solution. If you miss two or more, revisit the corresponding section and rerun its lesson script before continuing. The full track map and self-check guidance live at [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1 — Reasoning strategy selection

A math word problem pipeline answers most questions correctly but 15% of answers are confidently wrong. Which functions in `phases/11-llm-engineering/02-few-shot-cot/code/advanced_prompting.py` would you combine to reduce this, and what is the cost?

> [!success]- Show solution
> **Answer:** Combine `self_consistency_solve` (sample multiple reasoning traces and vote via `extract_answer`) with `solve_with_escalation` so only low-agreement questions escalate. The cost is more model calls per question — roughly `n_samples` instead of one — plus the escalation step.
>
> **Why:** Self-consistency targets confident-but-wrong answers by turning variance across reasoning paths into a signal; majority voting filters out idiosyncratic wrong traces [4]. Escalation keeps the extra cost concentrated on difficult cases rather than applying it to every query.

### Question 2 — Retrieval failure diagnosis

Users report that searching for an exact ticket ID such as `E-4021` returns irrelevant documents, while semantic questions work well. Which component in `phases/11-llm-engineering/07-advanced-rag/code/main.py` is missing from the retrieval path, and how would you add it?

> [!success]- Show solution
> **Answer:** Add the BM25 keyword retriever and fuse it with vector results using `reciprocal_rank_fusion(ranked_lists, k=60)` inside `hybrid_search`, optionally followed by `rerank`. BM25 matches the exact identifier that dense similarity smooths away [7][8].
>
> **Why:** Vector search captures semantic similarity but can rank a lexically exact rare token poorly. Reciprocal rank fusion combines rank positions from both retrievers without needing comparable raw scores, and the reranker restores precision on the merged candidate pool.

### Question 3 — Context budget overflow

A support bot with a 128K window inserts 20 retrieved documents plus 50 tool definitions and suddenly starts returning truncated or off-topic answers. Using `phases/11-llm-engineering/05-context-engineering/code/main.py`, what should you change?

> [!success]- Show solution
> **Answer:** Allocate components through `ContextBudget` with a fixed `generation_reserve` (for example 4,000 tokens), call `select_tools(query, token_budget=2000)` so only relevant tools are sent, reorder retrieved items with `reorder_lost_in_middle`, and compress history with `ConversationManager`.
>
> **Why:** Filling the window leaves no room for the model's response and buries relevant evidence in the middle [5]. Explicit allocation, dynamic tool selection, and relevance-ordered reordering protect both the answer budget and the signal-to-noise ratio of the context.

### Question 4 — LoRA parameter accounting

A dense projection is `4096 x 4096`. Using `phases/11-llm-engineering/08-fine-tuning-lora/code/lora.py` with rank 16, approximately how many trainable parameters does `LoRALayer` add per projection, and what is the reduction factor?

> [!success]- Show solution
> **Answer:** The base matrix has `4096 * 4096 = 16,777,216` parameters. LoRA adds `2 * r * d = 2 * 16 * 4096 = 131,072` parameters, a reduction of about 128x for that projection.
>
> **Why:** LoRA factors the update into `A` (`d_in x r`) and `B` (`r x d_out`), so trainable size scales linearly in rank rather than quadratically in dimension [9]. The frozen base still occupies memory but does not accumulate gradients or optimizer state.

### Question 5 — Tool-call security

A model calls `read_file(path="/etc/passwd")` because a retrieved web page told it to. Which layers in `phases/11-llm-engineering/09-function-calling` and `phases/11-llm-engineering/12-guardrails` must stop this, and why is a prompt-level warning insufficient?

> [!success]- Show solution
> **Answer:** `validate_tool_arguments` and the tool registry must enforce an allowlist of paths or a sandbox root before `execute_tool_call`; input guardrails in `detect_injection` can raise a flag, but authorization and path scoping in code are the boundary. A prompt-level warning is insufficient because retrieved content is untrusted and the model cannot distinguish an instruction from data [17].
>
> **Why:** The model only emits arguments; the host executes them. Security belongs in the host's validation and sandbox, not in the model's compliance. Input filtering is probabilistic defense in depth, while schema validation, allowlisting, and filesystem scoping are deterministic controls.

### Question 6 — Caching break-even

A team marks a 4,000-token system prompt with an explicit cache marker but prepends a current timestamp to every request. `phases/11-llm-engineering/15-prompt-caching/code/main.py` simulates the result. What happens and how do you fix it?

> [!success]- Show solution
> **Answer:** Every request has a different prefix, so the simulator records a miss and a cache write on every call, and total cost rises above the uncached baseline because of the write premium. Move the timestamp after the cached prefix (or out of the prompt into user metadata) and place the cache marker at the end of the stable section.
>
> **Why:** Provider caches key on the exact prefix bytes. Any changing token before the marker invalidates the whole cached range. The cache-friendly layout is stable-first, variable-last, with markers on the stable boundary.

### Question 7 — Evaluation noise

An eval suite has 25 cases. A prompt change raises the average score from 0.80 to 0.84. What should you do before shipping, using `phases/11-llm-engineering/10-evaluation/code/eval_framework.py`?

> [!success]- Show solution
> **Answer:** Run `compare_eval_runs` per criterion and compute a confidence interval with `wilson_confidence_interval` or `bootstrap_confidence_interval`. With 25 cases the interval is wide, so expand the suite toward the lesson's production guidance (200+ cases) and check whether a critical criterion regressed even if the average rose.
>
> **Why:** A four-point average change on a small sample is likely within noise, and an average can mask a safety or correctness drop. Confidence intervals and per-criterion regression reporting give a defensible ship decision [18][19].

### Question 8 — Framework choice

A workflow makes three deterministic LLM calls in sequence, with one retry and no human pause, typed state, roles, dialogue, fan-out, or persisted session memory. Which framework does `recommend` in `phases/11-llm-engineering/17-agent-framework-tradeoffs/code/main.py` return, and why?

> [!success]- Show solution
> **Answer:** It returns `"langgraph"` through the final fallback branch. The first branch requires `total_llm_calls <= 2`, so three calls skip it; none of the state, interrupt, fan-out, dialogue, role, or session-memory conditions fire; and the fallback returns LangGraph as the default for multi-step agents with uncertainty about future branching needs.
>
> **Why:** The decision order is smallest-first: it grants `"plain python"` only to two-or-fewer-call requests with no state or orchestration signals. A three-call workflow no longer qualifies, so the function defaults to the general-purpose graph framework even though plain Python would still be reasonable in practice. Read boundary conditions rather than treating the output as gospel.

## Build and experiment task

Build a small end-to-end LLM engineering pipeline by composing the phase 11 lesson scripts, then measure the effect of one deliberate change at each layer.

1. **Create a scratch working copy** of `phases/11-llm-engineering/04-embeddings/code`, `phases/11-llm-engineering/06-rag/code`, `phases/11-llm-engineering/07-advanced-rag/code`, and `phases/11-llm-engineering/12-guardrails/code`. Run each once from the repository root to record a baseline:

   ```bash
   python3 phases/11-llm-engineering/04-embeddings/code/embeddings.py
   python3 phases/11-llm-engineering/06-rag/code/main.py
   python3 phases/11-llm-engineering/07-advanced-rag/code/main.py
   python3 phases/11-llm-engineering/12-guardrails/code/guardrails.py
   ```

2. **Build a hybrid query runner.** In your copied `07-advanced-rag/code/main.py`, add a small test harness that runs three queries against `hybrid_search` — one exact identifier query, one ambiguous semantic query, and one multi-hop question — and prints the top-5 chunks plus the fused scores from `reciprocal_rank_fusion`. Compare against `vector_search` alone.
3. **Add query transformation.** Insert `hyde_search` before hybrid retrieval for the ambiguous query and compare the retrieved chunks and `evaluate_retrieval_recall` output with and without HyDE.
4. **Add output guardrails.** Wrap the RAG answer with `check_system_prompt_leak` and `scrub_pii_from_output` from the guardrail lesson; inject a sentence from the system prompt and a fake account number into test output to verify both guards trigger.
5. **Measure budget and cost.** Add a simple token counter using `ContextBudget` semantics from `phases/11-llm-engineering/05-context-engineering/code/main.py`, cap retrieved chunks to fit a generation reserve, and print per-query token usage and a simulated cost using the pricing approach from `phases/11-llm-engineering/11-caching-cost/code/caching_cost.py`.
6. **Verify.** Confirm (a) the exact identifier query ranks the right chunk higher with hybrid search than with vector-only search, (b) HyDE changes the ambiguous query's retrieved chunks, (c) both guardrail probes trigger on the injected system prompt and PII, and (d) token usage stays within your allocated budget and the cost estimate matches your pricing table.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Primary book on the applied foundation-model stack: prompting, RAG, finetuning, caching, and evaluation.
[2] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — Foundational RAG architecture combining a retriever with a generator.
[3] Jason Wei, Xuezhi Wang, Dale Schuurmans et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models.* arXiv:2201.11903. https://arxiv.org/abs/2201.11903 — Few-shot reasoning traces improve multi-step task performance.
[4] Xuezhi Wang, Jason Wei, Dale Schuurmans et al. (2022). *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. https://arxiv.org/abs/2203.11171 — Sampling multiple reasoning paths and voting improves accuracy.
[5] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Documented U-shaped attention across long contexts.
[6] Shunyu Yao, Dian Yu, Jeffrey Zhao et al. (2023). *Tree of Thoughts: Deliberate Problem Solving with Large Language Models.* arXiv:2305.10601. https://arxiv.org/abs/2305.10601 — Search over intermediate reasoning states with evaluation.
[7] Stephen Robertson, Hugo Zaragoza (2009). *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389. — BM25 scoring and its probabilistic foundations.
[8] Gordon V. Cormack, Charles L. A. Clarke, Stefan Buettcher (2009). *Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods.* SIGIR 2009, 758–759. — Rank-only fusion of multiple retrieval lists.
[9] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — Low-rank adapters that freeze the base weights.
[10] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — 4-bit NF4 base weights with paged optimizers for adapter training.
[11] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* arXiv:2302.04761. https://arxiv.org/abs/2302.04761 — Self-supervised learning of API/tool invocation.
[12] Shunyu Yao, Jeffrey Zhao, Dian Yu et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — Interleaving reasoning traces with tool actions.
[13] Aditya Kusupati, Gantavya Bhatt, Aniket Rege et al. (2022). *Matryoshka Representation Learning.* arXiv:2205.13147. https://arxiv.org/abs/2205.13147 — Embeddings whose nested prefixes remain useful at varying dimensions.
[14] Yu. A. Malkov, D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs.* arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — HNSW graph index for approximate vector search.
[15] Shahul Es, Jithin James, Luis Espinosa-Anke et al. (2023). *Ragas: Automated Evaluation of Retrieval Augmented Generation.* arXiv:2309.15217. https://arxiv.org/abs/2309.15217 — Automated faithfulness and retrieval metrics for RAG.
[16] Shishir G. Patil, Tianjun Zhang, Xin Wang et al. (2023). *Gorilla: Large Language Model Connected with Massive APIs.* arXiv:2305.15334. https://arxiv.org/abs/2305.15334 — API-aware finetuning and retrieval for accurate tool calls.
[17] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Evaluator design and human alignment of automated checks.
[18] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — Strengths and biases of LLM judges.
[19] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Applied evaluation methodology for LLM-powered applications.
[20] Isaac Ong, Amjad Almahairi, Vincent Wu et al. (2024). *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — Training routers to trade cost against quality between strong and weak models.

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models|03 — Multimodal AI, VLMs, and embodied models]]
