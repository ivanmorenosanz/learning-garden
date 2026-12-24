---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6 — Chapters 1–7"
  - "Sennrich, Haddow & Birch (2015), Neural Machine Translation of Rare Words with Subword Units, arXiv:1508.07909"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Su et al. (2021), RoFormer: Enhanced Transformer with Rotary Position Embedding, arXiv:2104.09864"
  - "Dao, Fu, Ermon et al. (2022), FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness, arXiv:2205.14135"
  - "Ainslie et al. (2023), GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints, arXiv:2305.13245"
  - "Hu et al. (2021), LoRA: Low-Rank Adaptation of Large Language Models, arXiv:2106.09685"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - llm
  - transformers
  - attention
  - tokenization
  - pretraining
  - finetuning
  - lora
  - pytorch
  - course
  - moc
created: 2026-12-24
updated: 2026-12-24
---

# Build a Large Language Model (From Scratch) — master course map

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Related: [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]] · [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]] · [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]

> [!abstract] Abstract
> This course is a chapter-by-chapter, code-first reconstruction of the GPT-style large language model pipeline built on Sebastian Raschka's *Build a Large Language Model (From Scratch)* (2024) [1]. Across five chapters it implements every stage from raw text to instruction-following assistant: byte pair encoding tokenization [2] and sliding-window next-token datasets, scaled dot-product self-attention with causal masking and multi-head splits [3], the full decoder-only GPT transformer with layer normalization and GELU, pretraining loops with cross-entropy loss and weight loading, and finally classification and instruction finetuning including parameter-efficient LoRA [4]. Each chapter pairs formal definitions, worked tensors, and runnable PyTorch listings with links to the canonical atomic concepts and to the modern research that generalizes the book's teaching implementation—rotary position embeddings [5], grouped-query attention [6], and IO-aware exact attention [7]. The expected outcome is the ability to write, inspect, and debug a complete GPT model without relying on high-level transformer libraries.

**In one sentence:** This course builds a complete GPT-style language model in PyTorch from bare bytes to instruction-tuned assistant, one runnable stage at a time.

**If you remember only one thing:** A decoder-only transformer is just token embeddings plus positional information, a stack of causal multi-head attention and feed-forward blocks, and a language-modeling head trained by next-token cross-entropy—and every later capability (pretraining, classification, instruction following) reuses that same core with a different head or loss.

## Start here

- [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00 — Study plan (7-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, six topic AI tutor prompts, setup checklist, and spaced-review tracker.
- [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE|01 — Understanding LLMs and text data with BPE]] — Chapters 1–2; pretraining versus finetuning stages, decoder-only GPT architecture, word and subword tokenization, BPE, `tiktoken`, sliding-window datasets, token and positional embeddings.
- [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|02 — Coding attention mechanisms]] — Chapter 3; why RNNs lose long-range context, simplified self-attention, trainable scaled dot-product attention, causal masking and dropout, compact `CausalAttention`, and weight-split `MultiHeadAttention`.

## The 60-second mental model

The book builds one GPT model in five moves. Text is split into subword tokens by byte pair encoding, mapped to integer IDs, and packed into overlapping input-target windows. Each ID is looked up in a token embedding table and summed with a learned positional embedding. The resulting `[batch, tokens, d_model]` tensor passes through repeated blocks of causal multi-head self-attention—where every position may attend only to itself and earlier positions—followed by a position-wise feed-forward network, both wrapped in residual connections and layer normalization. A final linear head projects each token's hidden state to vocabulary logits, and cross-entropy loss trains the network to predict the next token. Pretraining runs this loop on unlabeled text; finetuning swaps the head or the loss to adapt the same weights to classification, instruction following, or low-rank adapters.

```mermaid
flowchart LR
    RAW["Raw text"] --> TOK["BPE tokenizer: token IDs"]
    TOK --> WIN["Sliding window: input X, target Y"]
    WIN --> EMB["Token embedding + positional embedding"]
    EMB --> BLK["GPT block x N: causal multi-head attention + feed-forward"]
    BLK --> HEAD["LM head: vocabulary logits"]
    HEAD --> PRETRAIN["Pretraining: next-token cross-entropy"]
    PRETRAIN --> FINETUNE["Finetuning: classification head, instruction SFT, LoRA"]
```

*Figure 1: End-to-end dependency chain of the five chapters. Theme 1 (Chapters 1–3) produces tokenized, embedded, attention-ready tensors; Theme 2 (Chapters 4–5) assembles the full GPT model, pretrains it, loads released weights, and adapts it with classification and instruction finetuning [1].*

## Theme 1 — Data and Attention

*Chapters 1–3 of the book: turn text into token IDs and sliding-window batches, then implement attention from a weightless dot-product toy to a batched causal multi-head module.*

| Chapter | Core question | Key objects | Canonical link |
| --- | --- | --- | --- |
| [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE\|01 — Understanding LLMs and text data with BPE]] | How does raw text become the integer tensors an LLM consumes? | Pretraining vs finetuning, decoder-only GPT, word vs subword tokens, BPE, `tiktoken`, `GPTDatasetV1`, `DataLoader`, token and positional embeddings | [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings\|Tokenization and Embeddings]] |
| [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms\|02 — Coding attention mechanisms]] | How does each token gather context from earlier tokens, and how is that computed in parallel? | RNN bottleneck, dot-product attention, queries/keys/values, scaled dot-product, causal $-\infty$ mask, attention dropout, `CausalAttention`, `MultiHeadAttention`, GQA, FlashAttention | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |

## Theme 2 — GPT Pretraining and Finetuning

*Chapters 4–5 of the book: assemble the full GPT architecture, pretrain it on unlabeled text, load released weights, and adapt the model for classification and instruction following.*

| Chapter | Core question | Key objects | Canonical link |
| --- | --- | --- | --- |
| [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch\|01 — Implementing a GPT model from scratch]] | How do attention, normalization, feed-forward layers, and residuals assemble into a GPT block? | `LayerNorm`, GELU, feed-forward block, transformer block, GPT configuration, weight tying, GPT-2 124M parameter budget | [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache\|Transformers, Attention, and KV Cache]] |
| [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/02_Pretraining_Decoding_And_Weight_Loading\|02 — Pretraining, decoding, and weight loading]] | How do we train the model, sample text, and load external GPT-2 weights? | Cross-entropy loss, AdamW, cosine warmup schedule, temperature, top-k, greedy decoding, loading OpenAI GPT-2 checkpoints | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Finetuning, Datasets, and GPU Memory]] |
| [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA\|03 — Classification, instruction finetuning, and LoRA]] | How do we adapt a pretrained GPT to labeled tasks and instructions efficiently? | Classification head, padding and masking, instruction-response formatting, pretraining loss hybrid, LoRA low-rank adapters | [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory\|Finetuning, Datasets, and GPU Memory]] |

## Canonical atomic concepts

These notes are the single source of truth for cross-cutting ideas. Read them alongside the course chapters rather than duplicating their deep dives here.

- [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]] — subword tokenization, vocabulary design, embedding lookups, and positional encoding schemes.
- [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]] — scaled dot-product attention, multi-head and grouped-query variants, causal masking, and inference caching.
- [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]] — task adaptation, parameter-efficient methods such as LoRA, batch padding, and memory accounting.
- [[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and Post-Training]] — the post-pretraining landscape beyond supervised finetuning, including preference optimization and reinforcement learning.

## How this course connects to the rest of Learning/AI

This is the implementation layer beneath the modern-LLM courses. [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]] extends the same codebase with chain-of-thought datasets, reinforcement learning with verifiable rewards, and evaluation; [[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering]] uses these internals to reason about inference cost, context windows, and finetuning trade-offs; and the [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] course supplies the optimization and architecture theory that the GPT blocks instantiate.

| Downstream topic | Course chapter that supplies the mechanism | Anchor |
| --- | --- | --- |
| Tokenizer choice, vocabulary size, embedding size | BPE tokenization, `tiktoken`, token embeddings | [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE\|01 — Understanding LLMs and text data with BPE]] |
| Attention variants, causal masking, KV cache | Scaled dot-product attention, multi-head splits | [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms\|02 — Coding attention mechanisms]] |
| GPT architecture and parameter counts | Transformer blocks, normalization, feed-forward | [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch\|01 — Implementing a GPT model from scratch]] |
| Decoding strategies and sampling | Temperature, top-k, greedy decoding | [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/02_Pretraining_Decoding_And_Weight_Loading\|02 — Pretraining, decoding, and weight loading]] |
| LoRA, instruction tuning, RLHF/RLAIF | Classification and instruction finetuning, LoRA | [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA\|03 — Classification, instruction finetuning, and LoRA]] |

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch)*. Manning Publications. ISBN 978-1-63343-716-6. https://www.manning.com/books/build-a-large-language-model-from-scratch — primary textbook; Chapters 1–7 supply the full tokenization, attention, GPT, pretraining, and finetuning walkthrough.

[2] Rico Sennrich, Barry Haddow, Alexandra Birch (2015). *Neural Machine Translation of Rare Words with Subword Units*. arXiv:1508.07909. https://arxiv.org/abs/1508.07909 — introduces byte pair encoding (BPE) as a subword segmentation method for open-vocabulary neural machine translation.

[3] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need*. arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — introduces the transformer, scaled dot-product attention, and multi-head attention.

[4] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models*. arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — freezes pretrained weights and injects trainable low-rank decomposition matrices.

[5] Jianlin Su, Yu Lu, Shengfeng Pan et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding*. arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — encodes relative positions by rotating query and key subspaces.

[6] Joshua Ainslie, James Lee-Thorp, Michiel de Jong et al. (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints*. arXiv:2305.13245. https://arxiv.org/abs/2305.13245 — shares key and value heads across groups of query heads to reduce inference cost.

[7] Tri Dao, Daniel Y. Fu, Stefano Ermon et al. (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness*. arXiv:2205.14135. https://arxiv.org/abs/2205.14135 — computes exact attention with tiled, IO-aware kernels that avoid materializing the full attention matrix.
