---
tags: [ai, rag, llm, tokenization, context-window, learning]
created: 2026-10-28
updated: 2026-11-24
source:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide
  - https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview
  - https://arxiv.org/abs/2005.11401
  - https://arxiv.org/abs/2307.03172
---

# 01 — What RAG Is and Why It Exists

> Up: [[AI/RAG/RAG|RAG & Embeddings index]] · Next: [[AI/RAG/02_Document_Parsing_Chunking_And_Contextual_Retrieval|02 — Document parsing, chunking & Contextual Retrieval]]

## 1. Parametric vs. Non-Parametric Memory

Every LLM application relies on two fundamentally different kinds of memory (Lewis et al., 2020):

| Memory Type | Where It Lives | How It Is Updated | Strengths | Failure Modes |
|---|---|---|---|---|
| **Parametric Memory** | Inside the billions of floating-point weights $\theta$ of the neural network | Pretraining or fine-tuning (GPU hours/days) | Fast grammatical fluency, general world knowledge, reasoning patterns, coding syntax | **Frozen at training cutoff**; knows nothing about your private internal docs; **compresses facts lossily** (causes confident hallucinations); cannot cite sources or enforce per-user permissions |
| **Non-Parametric Memory** | External searchable stores (vector indexes, full-text indexes, SQL databases) | Instant document upsert or deletion (milliseconds/seconds) | **Exact verbatim quotes**, up-to-the-minute freshness, clickable source citations, document-level ACL filtering | Requires a retrieval pipeline that finds the right passages within the context window budget |

**Retrieval-Augmented Generation (RAG)** bridges the two: instead of asking the model to recall facts from its lossy parametric weights, your application fetches the relevant passages from non-parametric memory at runtime and places them into the model's **context window**.

---

## 2. How Tokenization, Context Windows & Prompt Caching Work

To design a RAG pipeline (chunk sizes, top-$K$ budgets, latency, and cost), you need to understand how LLMs actually ingest text.

### 2.1 Byte-Pair Encoding (BPE) Tokenization
LLMs do not read characters or words; they read **tokens** (integers from a vocabulary of ~100,000–200,000 subword pieces, such as OpenAI's `o200k_base` or `cl100k_base`):
- **English prose:** $1\text{ token} \approx 0.75\text{ words}$ ($\approx 4\text{ characters}$). A 400-word section is ~530 tokens.
- **Spanish / German prose:** Uses ~15–30% more tokens per word than English because longer inflected words split into more subword pieces.
- **Code, JSON, tables, hex codes & paths:** Strings like `0x80070005`, `server01.example.com`, or Markdown pipe tables consume **significantly more tokens per character** than prose (often 1 token per 2–3 characters).
- **Implication for RAG:** Always measure chunk sizes with the actual **tokenizer** (`tiktoken` or the embedding model's tokenizer), never by `len(text.split())` word count or character count!

### 2.2 Why "Just Stuff a 200K–1M Context Window" Fails at Scale
Modern frontier models accept 128K to 1M+ tokens. Why not skip RAG and paste all 500 pages of company documentation into every prompt?

1. **"Lost in the Middle" & Attention Dilution (Liu et al., 2023):**
   Transformer self-attention across tens of thousands of tokens exhibits a **U-shaped retrieval curve**: models recall facts at the very beginning (primacy) and very end (recency) of the prompt reliably, but accuracy drops sharply when the needed fact is buried in the middle of 100,000 irrelevant tokens.
2. **Latency (Time-to-First-Token / TTFT):**
   Prefilling 200,000 tokens requires computing attention across the entire sequence, adding several seconds of latency to every user turn compared to ~3,000 tokens of focused RAG context.
3. **Cost:**
   Even at $1–$3 per million input tokens, sending 250,000 tokens on every query costs **$0.25–$0.75 per question** — $50\times$ more expensive than sending 5,000 tokens of top-$K$ chunks ($0.005–$0.015 per question).
4. **Access Control (Security Trimming):**
   You cannot cache a single static 200K-token prompt across users if different users have different document permissions.

### 2.3 How Prompt Caching (KV-Cache Prefix Matching) Fits In
Modern LLM APIs (Anthropic, OpenAI, DeepSeek, Gemini) cache the **Key-Value (KV) attention tensors** of the **exact prefix** of a prompt, cutting input token cost by 50–90% and prefill latency by up to 80% when the prefix matches byte-for-byte.

```text
[Cached Prefix: System Instructions + Tool Schemas + Static Reference Glossary]  <-- 100% Cache Hit!
[Dynamic Suffix: Retrieved Top-K RAG Chunks for this Query + User Question]      <-- Computed fresh
```

> [!tip] Prompt Ordering Rule for RAG + Agents
> Always put **static content first** (System Prompt → Tool Definitions → Few-Shot Examples) and **dynamic per-request content last** (Retrieved RAG Chunks → Conversation History → Current User Message). If you inject dynamic RAG chunks at the very top of the system prompt, you invalidate the KV prompt cache on every single turn!

---

## 3. RAG vs. Fine-Tuning vs. Long Context: The Decision Matrix

| Dimension | **RAG (Retrieval-Augmented Generation)** | **Fine-Tuning (SFT / LoRA)** | **Long-Context Stuffing (with Prompt Caching)** |
|---|---|---|---|
| **What it teaches the model** | **New, changing, or private facts** supplied at query time | **How to behave**: tone, domain syntax, structured classification, compact output style | **Facts within a small, static corpus** (< 50–100 pages) shared by all users |
| **Knowledge freshness** | **Near real-time** (seconds to re-embed changed file) | **Static** (requires a new training job per update; old facts linger in weights) | **Immediate** (swap the text in the prompt) |
| **Verifiable citations?** | **Yes** — each chunk carries `doc_id`, `url`, `section`, `updated_at` | **No** — answers emerge from blended neural weights | **Yes**, if prompted to cite section headers |
| **Hallucination control** | **High** — model can be constrained to abstain when context is empty | **Low for unseen facts** — fine-tuning on new facts often *increases* confident hallucination on adjacent questions | **Moderate** — distractors in a huge prompt can confuse the model |
| **Per-user ACL permissions?** | **Native** — pre-filter vector/BM25 query by `allowed_groups` | **Impossible in a single model** — weights cannot enforce row/doc ACLs | **Inefficient** — changing the document subset per user breaks prefix caching |
| **Corpus scale limit** | **Millions of documents** (search latency stays ~20–100 ms) | N/A (not a document store) | Hard-capped by context window (128K–1M tokens $\approx$ 200–1,500 pages max) |

---

## 4. A Concrete Example: Why Naive Approaches Break

Suppose an engineer asks your internal assistant:
> *"When patching the session-host vDisk, how long does the script wait after `Optimize-Volume C`, and why?"*

- **Raw LLM (Stage 0):** Invents a generic Windows defragmentation answer (*"Usually 5 to 10 minutes depending on disk size..."*). Completely wrong for your script.
- **Fine-Tuned LLM:** Even if trained on your scripts last month, it blends five different scripts together and cannot cite the exact file or line.
- **Grounded RAG (Stage 1+):**
  1. Hybrid search matches `"vDisk"`, `"patching"`, and `"Optimize-Volume C"` against `vDiskPatching.md`.
  2. Retrieves the exact chunk containing the `## Workflow` Mermaid diagram and prose: `Wait 30 min (label says 90)`.
  3. The LLM answers: *"The script waits **30 minutes** after `Optimize-Volume C` (note that the log label erroneously says 90 minutes) — Source: `vDiskPatching.md`."*

---

## 5. The Complete RAG Lifecycle (What Can Go Wrong at Each Step)

Every downstream failure traces back to one of six stages covered in the rest of this learning path:

| Stage | Covered In | What Happens Here | Classic Failure Mode |
|---|---|---|---|
| **1. Parse & Clean** | [[AI/RAG/02_Document_Parsing_Chunking_And_Contextual_Retrieval\|Note 02]] | Convert PDF/HTML/DOCX/Diagrams → clean Markdown | PDF parser scrambles a 2-column table; diagram text is ignored |
| **2. Chunk & Enrich** | [[AI/RAG/02_Document_Parsing_Chunking_And_Contextual_Retrieval\|Note 02]] | Split into 300–800 token sections + prepend Contextual Retrieval headers | Fixed-size splitter cuts a procedure in half and loses which system it belongs to |
| **3. Embed & Index** | [[AI/RAG/03_Vector_Embeddings_And_Similarity_Search\|Note 03]] | Encode chunks into dense vectors + BM25 lexical postings + ACL metadata | English-only or short-window (256-token) embedding model truncates or misses Spanish/German queries |
| **4. Retrieve & Rerank** | [[AI/RAG/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking\|Note 04]] | Query rewrite → Hybrid Search (Dense + BM25 + RRF) → Cross-Encoder Reranker | Dense-only search misses exact error code `0x80070005` or ticket `INC-1042` |
| **5. Generate & Cite** | [[AI/RAG/04_Hybrid_Retrieval_Query_Rewriting_And_Reranking\|Note 04]] & [[AI/RAG/05_RAG_Evaluation_And_Security\|Note 05]] | Assemble grounded prompt → LLM generates answer with inline citations | System prompt allows model to fall back to pretraining guesses instead of abstaining |
| **6. Evaluate & Secure** | [[AI/RAG/05_RAG_Evaluation_And_Security\|Note 05]] | Measure RAGAS metrics + enforce ACL pre-filters + block indirect prompt injection | Missing ACL filter leaks restricted documents across teams |

## Sources

- [Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- [Microsoft Azure Architecture Center — Design and Develop a RAG Solution](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide)
- [Azure AI Search — RAG and Generative AI Overview](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview)

Next: [[AI/RAG/02_Document_Parsing_Chunking_And_Contextual_Retrieval|02 — Document parsing, chunking, and Contextual Retrieval]]
