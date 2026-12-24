---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts"
  - "Hu et al. (2021) — LoRA: Low-Rank Adaptation of Large Language Models"
  - "Chip Huyen (2025) — AI Engineering: Building Applications with Foundation Models"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]]"
  - "[[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
tags:
  - ai
  - ai-engineering
  - course
  - rag
  - tokenization
created: 2026-12-22
updated: 2026-12-24
---

# 01 — What RAG is and why it exists

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Theme: [[AI/01_Courses/RAG_Mastery/RAG#Theme 1 — Foundations and retrieval pipeline|Theme 1 — Foundations and retrieval pipeline]] · Prev: [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/RAG_Mastery/02_Document_Parsing_Chunking_And_Contextual_Retrieval|02 — Document parsing, chunking, and contextual retrieval]]

> [!abstract] Abstract
> Large language models store knowledge in frozen parametric weights that cannot cite sources, enforce per-user permissions, or reflect documents published after training [1]. Retrieval-Augmented Generation (RAG) pairs a pretrained generator with a non-parametric document index whose passages are fetched at inference time, letting a model answer from fresh, exact, and auditable evidence [1]. Long-context stuffing does not eliminate retrieval because recall degrades for evidence buried in the middle of long prompts [2], while prefill latency, per-token cost, and per-user access control all scale poorly with a static full-corpus prompt [3]. This chapter defines parametric versus non-parametric memory, token-based context budgeting, prompt-cache ordering, quantitative latency–cost–freshness models, and the decision matrix among RAG, fine-tuning, and long-context caching [1][2][3][4].

**In one sentence:** RAG exists because a language model's parametric memory is frozen, lossy, and permission-blind, while external non-parametric memory is fresh, exact, citable, and filterable per user.

**If you remember only one thing:** Retrieve a small set of authorized, cited passages per query instead of hoping frozen weights or a giant prompt contain the fact.

> [!info] New to RAG?
> Think of a brilliant engineer taking a closed-book exam. She knows general theory cold, but she has never read your company's runbooks, her memory stops at a past date, and when asked for an exact wait time she guesses confidently. RAG lets her bring a small stack of sticky notes — the few exact paragraphs from the live library — onto the desk for this one question, then answer with a page citation.

```mermaid
flowchart LR
    Q["User question + identity"] --> R["Retrieve top-K authorized chunks"]
    D["External document index<br/>(fresh, exact, ACL-tagged)"] --> R
    R --> C["Context window<br/>(static system rules + dynamic chunks + question)"]
    C --> LLM["Language model<br/>(parametric weights frozen)"]
    LLM --> A["Grounded answer with citations"]
```

*Figure 1: The core RAG exchange. A frozen parametric model is conditioned at inference time on a small set of non-parametric passages selected from an external index, so freshness, attribution, and authorization live in the retrieval layer rather than in the weights [1][3].*

## 1. Parametric versus non-parametric memory

Every LLM application depends on two different kinds of memory. Understanding the split explains virtually every RAG design decision that follows.

> [!note] Formal definition — parametric and non-parametric memory
> **Parametric memory** is the function $p_\theta(y \mid x)$ encoded in model parameters $\theta$ learned during pretraining or fine-tuning. **Non-parametric memory** is an external store $\mathcal{D}$ of documents retrieved by a query-dependent retriever $R(x, \mathcal{D}) \to Z$, after which the generator conditions on both the query and the retrieved set: $p_\theta(y \mid x, Z)$ [1].

| Memory type | Where it lives | How it is updated | Strengths | Failure modes |
|---|---|---|---|---|
| **Parametric memory** | Inside the billions of floating-point weights of the network | Pretraining or fine-tuning over hours or days | Fluency, general world knowledge, reasoning patterns, coding syntax | Frozen at training cutoff; knows nothing about private documents; compresses facts lossily; cannot cite sources or enforce per-user permissions |
| **Non-parametric memory** | External searchable stores such as vector indexes, full-text indexes, and SQL databases | Instant upsert or deletion in milliseconds to seconds | Exact quotes, fresh content, clickable citations, document-level ACL filtering | Needs a retrieval pipeline that finds the right passages within the context budget |

*Table 1: Parametric versus non-parametric memory in an LLM application. RAG bridges the two by fetching relevant passages from non-parametric memory at runtime and placing them in the context window [1].*

RAG bridges the two memories. Instead of asking the model to recall facts from lossy weights, the application fetches relevant passages from non-parametric memory at runtime and places them in the context window. The chapter summary and reference architecture live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]].

Lewis et al. introduced the original RAG formulation with two marginalization variants [1]. In **RAG-Sequence**, the model conditions every generated token on the same retrieved document $z$ and marginalizes over documents at sequence level; in **RAG-Token**, it re-weights retrieved documents at every token step, allowing each step to draw from a different source passage:

$$p_{\text{RAG-Sequence}}(y \mid x) = \sum_{z \in Z} p_\eta(z \mid x) \, p_\theta(y \mid x, z)$$

$$p_{\text{RAG-Token}}(y \mid x) = \prod_{i=1}^{|y|} \sum_{z \in Z} p_\eta(z \mid x) \, p_\theta(y_i \mid x, z, y_{1:i-1})$$

where:

- $x$ is the input query;
- $y = (y_1, \ldots, y_{|y|})$ is the generated answer sequence;
- $Z = R(x, \mathcal{D})$ is the set of retrieved documents for query $x$;
- $p_\eta(z \mid x)$ is the retriever's distribution over documents, normally defined as a softmax over query–document embedding dot products $\propto \exp(\mathbf{q}(x)^\top \mathbf{d}(z))$;
- $p_\theta(y \mid x, z)$ is the generator's likelihood given query and one retrieved document;
- $p_\theta(y_i \mid x, z, y_{1:i-1})$ is the per-token likelihood in the token-level variant.

The distinction still shapes modern systems: sequence-level marginalization resembles reranking one passage and generating from it, while token-level marginalization resembles citing multiple passages inside a single multi-hop answer. Both variants share the same architectural requirement — the retriever and generator must be trained or prompted so that the generator actually trusts and uses the retrieved evidence [1].

> [!question]- Think first: A model answers a private-SLA question confidently but with the wrong number and no source. Which memory failed, and why can't fine-tuning bind a citation to the answer?
> **Solution:** The failure came from parametric memory: the fact was never in a retrievable store, so the model sampled a plausible number from weights. Fine-tuning blends facts across many training examples into shared weights, so it cannot point to a specific source document or exclude content per user.

## 2. Tokens, not words, set the budget

LLMs read tokens from a vocabulary of roughly 100,000–200,000 subword pieces. English prose averages about one token per 0.75 words (about four characters). Spanish or German prose uses roughly 15–30% more tokens per word, and code, JSON, tables, hex identifiers, and paths consume considerably more tokens per character.

A practical first-order estimate of prompt token cost is:

$$T \approx \frac{W}{0.75} \cdot m_{\text{lang}} \cdot m_{\text{format}}$$

where:

- $T$ is the estimated token count;
- $W$ is the word count of the text;
- $m_{\text{lang}}$ is a language multiplier (about $1.0$ for English, $1.15$–$1.30$ for morphologically rich languages);
- $m_{\text{format}}$ is a format multiplier ($1.0$ for prose, $1.5$–$3.0$ or more for JSON, tables, code, and hex identifiers).

Always measure chunk sizes with the actual tokenizer used by the model or embedding model, never with word or character counts. The underlying BPE mechanics are in [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]].

> [!warning] Technical rigor note
> Token-per-word ratios, context window sizes, and per-token prices are moving targets. Treat every numeric example as illustrative and measure with your model's tokenizer and current price sheet. Early RAG comparisons used different context window sizes than current models, so re-evaluate the decision matrix whenever you upgrade the base model.

## 3. Why a huge context window does not replace RAG

Modern models accept 128K to over 1M tokens. Four forces still require retrieval:

1. **Attention dilution and "Lost in the Middle":** accuracy is U-shaped, higher at the beginning and end of a long prompt and sharply lower when a fact is buried in the middle of many irrelevant tokens [2].
2. **Latency:** prefilling hundreds of thousands of tokens adds seconds to every turn compared with a few thousand tokens of focused context.
3. **Cost:** sending 250,000 tokens per query at typical per-million rates can be tens of times more expensive than sending 5,000 tokens of top-K chunks.
4. **Access control:** a single static large prompt cannot be cached across users with different document permissions.

Liu et al. measured this U-shaped behavior directly on multi-document question answering, key-value retrieval, and long-document QA [2]. They varied where the single gold document appeared inside a context window padded with distractors, and accuracy stayed high when the evidence sat at the very beginning or end of the prompt but fell by double-digit percentage points when it was placed in the middle — even for models explicitly trained for long contexts. Two consequences follow for RAG design. First, packing a giant prompt with the full corpus does not guarantee that the model attends to the right passage. Second, once retrieval narrows the candidate set, the ordering of surviving chunks should place the strongest evidence near the prompt edges rather than burying it in the center [2][3].

For a rough latency–cost comparison between stuffing the corpus $N_{\text{full}}$ tokens and retrieving $N_{\text{ret}}$ tokens per query, the input-token saving factor is:

$$S = \frac{N_{\text{full}}}{N_{\text{ret}}}$$

where $N_{\text{full}}$ is the total prompt tokens for full-context stuffing and $N_{\text{ret}}$ is the prompt tokens with retrieved chunks. With $N_{\text{full}} = 250{,}000$ and $N_{\text{ret}} = 5{,}000$, $S = 50$: retrieval sends one-fiftieth of the input tokens on every query.

### 3.1 Quantitative latency, cost, and freshness model

A first-order serving model makes the trade-off concrete. Prefill time scales roughly linearly with the number of uncached input tokens, and time-to-first-token (TTFT) dominates perceived latency for long prompts:

$$\text{TTFT} \approx t_{\text{overhead}} + \frac{L_{\text{total}}}{R_{\text{prefill}}}, \qquad C_{\text{query}} = p_{\text{in}} \left(\alpha L_{\text{cache}} + (L_{\text{total}} - L_{\text{cache}})\right) + p_{\text{out}} L_{\text{out}}$$

where:

- $t_{\text{overhead}}$ is fixed network and scheduling latency (for example $0.2$ s);
- $L_{\text{total}}$ is total prompt tokens and $L_{\text{cache}}$ is the byte-identical cached prefix length;
- $R_{\text{prefill}}$ is effective prefill throughput in tokens per second (illustrative value $8{,}000$ tokens/s);
- $p_{\text{in}}$ and $p_{\text{out}}$ are input and output prices per token (illustrative $p_{\text{in}} = \$2 / 10^6$, $p_{\text{out}} = \$8 / 10^6$);
- $\alpha$ is the cached-input price fraction (illustrative $\alpha = 0.1$);
- $L_{\text{out}}$ is the generated answer length (illustrative $300$ tokens).

| Strategy | Prompt tokens $L_{\text{total}}$ | Cached prefix $L_{\text{cache}}$ | Illustrative TTFT | Illustrative cost/query | Freshness | Per-user ACLs |
|---|---|---|---|---|---|---|
| **Focused RAG** | 5,600 | 1,500 static system + glossary | 0.90 s | \$0.0109 | Near real time (re-embed changed chunks) | Native pre-filtering |
| **Long context, shared cached corpus** | 250,000 | 245,000 shared static corpus | 31.45 s | \$0.0614 | Good if corpus is static; editing invalidates prefix | Breaks prefix cache per user |
| **Fine-tuned model, no retrieval** | 1,600 (system + question) | 1,500 static system | 0.40 s | \$0.0029 | Stale until retraining; no citations | Impossible |
| **Long context, per-user uncached subset** | 250,000 | 1,500 static system only | 31.45 s | \$0.4997 | Depends on batch refresh | Possible by subsetting but expensive |

*Table 3: Illustrative latency–cost–freshness comparison across four serving strategies using the same price and throughput assumptions. Costs and latencies are first-order estimates meant to expose scaling behavior, not vendor quotes. Retrieval wins on token efficiency, permission isolation, and citation while keeping prompt length bounded [2][3].*

The table clarifies why "just use a bigger context window" fails operationally even when the model accepts the tokens. Stuffing the corpus multiplies both TTFT and input cost by roughly the compression factor $S$, and any per-user permission subset destroys the shared cached prefix, making cost jump another order of magnitude. Fine-tuning produces a fast, cheap call, but it freezes the facts into weights and cannot cite or filter them; low-rank adaptation such as LoRA makes fine-tuning cheaper in memory and compute [4] without changing that fundamental property.

> [!question]- Think first: Your corpus is 200,000 tokens, a 1M-token model is available, and every user has the same access. Does that automatically remove the need for RAG?
> **Solution:** No. Cost scales with prompt tokens on every call, prefill latency grows with input length, and "Lost in the Middle" means evidence placed mid-prompt is recalled less reliably [2]. Retrieval still improves cost and precision even when the window technically fits the corpus.

## 4. Prompt caching rewards ordering

Providers cache the key-value attention tensors of an exact prompt prefix, cutting input cost and prefill latency when the prefix matches byte for byte [3]. Put static content first and dynamic per-request content last:

```text
[Cached Prefix: system instructions + tool schemas + static reference glossary]  <-- cache hit
[Dynamic Suffix: retrieved top-K chunks + conversation history + user question]  <-- computed fresh
```

If the cached prefix has length $L_{\text{cache}}$ and the full prompt has length $L_{\text{total}}$, and cached input costs a fraction $\alpha$ of the base input rate, the effective input cost per request is:

$$C_{\text{eff}} = \alpha p L_{\text{cache}} + p (L_{\text{total}} - L_{\text{cache}})$$

where $p$ is the base per-token input price and $0 < \alpha < 1$ is the cached-token discount factor. Injecting retrieved chunks at the top of the system prompt invalidates the cache on every turn, setting $L_{\text{cache}} = 0$. See [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]] for how this fits into the wider pipeline.

Prompt caching also changes the internal economics of RAG. Enrichment, query rewriting, and reranking models can share one cached static prefix (schema, instructions, document body) across many dynamic suffixes (each chunk or candidate), so the marginal cost of a single extra dynamic call is often dominated by a few hundred dynamic tokens rather than the whole document [3]. Design the message array once so that the invariant block never moves: system rules, then tool definitions, then shared corpus or reference text, then the per-request chunks, then the user question.

> [!question]- Think first: A team puts retrieved documents inside the system message before the static instruction block. What happens to cost?
> **Solution:** The cached prefix breaks on every request because the dynamic chunks come first, so every turn pays full input price for the entire prompt. Move static instructions and schemas ahead of the dynamic chunks.

## 5. RAG versus fine-tuning versus long context

| Dimension | RAG | Fine-tuning | Long-context stuffing with caching |
|---|---|---|---|
| **What it provides** | New, changing, or private facts at query time | How to behave: tone, syntax, compact output, classification | Facts within a small, static corpus shared by all users |
| **Freshness** | Near real time; re-embed changed files | Static; new facts often stored in weights | Immediate text swap |
| **Verifiable citations** | Yes, via chunk metadata | No; answers emerge from blended weights | Yes, if prompted to cite sections |
| **Hallucination control** | High; can abstain when context is empty | Low for unseen facts | Moderate; distractors can confuse |
| **Per-user ACLs** | Native pre-filtering | Impossible in a single model | Inefficient; per-user subsets break prefix caching |
| **Scale** | Millions of documents with millisecond search | Not a document store | Hard-capped by context window |

*Table 2: Decision matrix for RAG, fine-tuning, and long-context stuffing. The three techniques are complementary; RAG carries facts and permissions, fine-tuning shapes behavior, and long-context caching fits small shared static corpora [1][2][3].*

```mermaid
flowchart TD
    START["New requirement"] --> Q1{"Do facts change,<br/>need citations, or differ<br/>by user or tenant?"}
    Q1 -->|"Yes"| RAG["Use RAG<br/>retrieve authorized top-K chunks<br/>+ cite + optional rerank"]
    Q1 -->|"No"| Q2{"Does the small corpus fit<br/>in context and stay<br/>byte-identical for all users?"}
    Q2 -->|"Yes"| LC["Long-context with<br/>prefix caching"]
    Q2 -->|"No"| Q3{"Is the need behavior,<br/>format, or style rather<br/>than new facts?"}
    Q3 -->|"Yes"| FT["Fine-tune or adapt<br/>(LoRA)"]
    Q3 -->|"No"| BOTH["Combine: prompt rules +<br/>RAG for facts + optional<br/>fine-tune for behavior"]
    RAG --> BOTH
```

*Figure 2: Decision architecture for choosing among RAG, fine-tuning, and long-context caching. The branches are complementary rather than mutually exclusive; most production systems combine RAG for facts and permissions with prompt or parameter adaptation for behavior [1][2][3][4].*

The decisive questions are about fact dynamics, attribution, and tenancy. Fine-tuning excels at teaching a model a stable output contract, domain syntax, or classification boundary, especially when parameter-efficient adapters keep the training footprint small [4]. RAG excels when the answer must point to a specific passage, when documents change daily, or when two callers see different slices of the corpus. Long-context caching is attractive for a small static shared handbook that users rarely change, but it silently degrades when documents become long enough for middle-of-context recall loss to matter [2].

> [!question]- Think first: Your users need per-department confidentiality and exact citations of live runbooks. Should you choose fine-tuning, long-context stuffing, or RAG?
> **Solution:** RAG, because only retrieval gives document-level permission filtering, instant updates, and verifiable citations from the actual source chunk.

## 6. A generic release-runbook example

Suppose an engineer asks an internal assistant: *"When rolling back a release image to the previous version, how long does the deployment script wait after cache warm-up, and why?"*

- A raw LLM answers from general knowledge (*"usually several minutes depending on image size"*), which is plausibly wrong for this internal script.
- A fine-tuned model trained on old scripts blends versions together and cannot cite the exact file.
- A grounded RAG assistant retrieves the current runbook chunk containing the precise step and answers: *"The script waits 15 minutes after cache warm-up, because the standby node must finish synchronizing the previous layer before traffic shifts — Source: `release-rollback.md`."*

The six-stage lifecycle — parse, chunk and enrich, embed and index, retrieve and rerank, generate and cite, evaluate and secure — is mapped stage by stage in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]. Payload integrity checks during ingestion connect to [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|HTTP Downloads, Ranges, and Integrity]].

## 7. Practical application

Take a short document, measure its size with a tokenizer, and compare a word count against the token count. Then rewrite a prompt so the static prefix comes first and the retrieved chunk comes last.

```python
# Sketch (plug in your provider's tokenizer and client):
# 1. Load a document excerpt.
# 2. Compare len(text.split()) with tokenizer.encode(text).
# 3. Build messages = [static_system_rules, static_glossary, dynamic_chunks, user_question].
# 4. Send the same prompt twice and inspect cached_tokens on the second call.
```

A correct result shows noticeably different token counts for identifiers and tables versus prose, a stable cached prefix on the second call, and an answer that cites the retrieved chunk. A failing result estimates budget from word count or puts dynamic chunks before static instructions.

The following runnable, dependency-free model executes the latency and cost equations from Section 3.1 so you can sweep prompt length, cache discount, and price assumptions:

```python
from dataclasses import dataclass

@dataclass
class ServingModel:
    p_in: float = 2.0 / 1_000_000      # $ per input token
    p_out: float = 8.0 / 1_000_000     # $ per output token
    alpha: float = 0.1                 # cached prefix price fraction
    prefill_tps: float = 8_000.0       # tokens / second
    overhead_s: float = 0.2
    l_out: int = 300

    def ttft_s(self, l_total: int) -> float:
        return self.overhead_s + l_total / self.prefill_tps

    def cost_usd(self, l_total: int, l_cache: int) -> float:
        assert 0 <= l_cache <= l_total
        uncached = l_total - l_cache
        return (self.p_in * (self.alpha * l_cache + uncached)
                + self.p_out * self.l_out)

m = ServingModel()
scenarios = {
    "rag_focused":            (5_600,   1_500),
    "long_context_cached":    (250_000, 245_000),
    "fine_tuned_no_retrieval": (1_600,  1_500),
    "long_context_per_user":  (250_000, 1_500),
}
for name, (total, cache) in scenarios.items():
    print(f"{name:26s} TTFT={m.ttft_s(total):6.2f}s  "
          f"cost=${m.cost_usd(total, cache):.4f}")

# Input-token saving factor S from Section 3:
S = 250_000 / 5_000
print("input saving factor S:", S)
assert S == 50.0
assert m.cost_usd(250_000, 1_500) > 20 * m.cost_usd(5_600, 1_500)
```

The script prints TTFTs near 0.90 s for focused RAG and 31.45 s for full-corpus stuffing, costs near \$0.0109 for RAG versus \$0.0614–\$0.4997 for long-context variants, and asserts that losing the shared cache makes full stuffing more than twenty times as expensive as focused retrieval. A failing design ignores cache boundaries, prices retrieval only by vector-search latency, or assumes a 1M-token window removes the need to budget tokens.

## Key takeaways

- Parametric memory lives in weights and is frozen, lossy, and permission-blind; non-parametric memory is an external index that is fresh, exact, citable, and filterable.
- RAG conditions the generator on retrieved passages: $p_\theta(y \mid x, Z)$ where $Z = R(x, \mathcal{D})$ [1], with sequence-level and token-level marginalization variants.
- Measure context budgets with the real tokenizer; identifiers, JSON, tables, and code cost far more tokens per word than English prose.
- Huge context windows do not replace retrieval because of uneven attention ("Lost in the Middle") [2], prefill latency, per-token cost, and per-user ACLs.
- Prompt caching requires a byte-identical static prefix first and dynamic retrieved chunks last; losing the prefix multiplies input cost by roughly the corpus compression factor.
- RAG supplies facts and permissions, fine-tuning shapes behavior, and long-context caching suits only small shared static corpora [1][2][3][4].

## Chapter exam

Pass bar: score at least 6 of 8 questions correctly with notes and AI closed, then log any missed skill in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]].

### Question 1

Why can fine-tuning not enforce per-user document permissions?

> [!success]- Show solution
> **Answer:** Permissions live in external data, while fine-tuning blends information into shared model weights that cannot filter per caller.
>
> **Why:** Access control must be applied before context assembly, which only a retrieval layer can do efficiently.

### Question 2

What does the "Lost in the Middle" result [2] imply for prompt design?

> [!success]- Show solution
> **Answer:** Models recall facts at the start and end of long prompts better than facts buried in the middle, so the most important instructions and evidence should not sit in the center of a giant prompt.
>
> **Why:** Attention over long contexts is uneven, and concise retrieved context outperforms huge stuffed prompts.

### Question 3

Why does prompt ordering affect RAG cost so strongly?

> [!success]- Show solution
> **Answer:** Providers bill cached prefixes at a lower rate; dynamic chunks before static text destroy prefix matches on every call.
>
> **Why:** The cache depends on a byte-identical prefix, so static content must always precede per-request content.

### Question 4

A prompt has 20,000 total tokens, of which 12,000 are a cached static prefix billed at 10% of the base rate; the full base rate is \$2 per million tokens. Estimate the effective input cost per request using $C_{\text{eff}} = \alpha p L_{\text{cache}} + p(L_{\text{total}} - L_{\text{cache}})$.

> [!success]- Show solution
> **Answer:** $C_{\text{eff}} = 0.10 \times \$2/10^6 \times 12{,}000 + \$2/10^6 \times 8{,}000 = \$0.0024 + \$0.016 = \$0.0184$ per request, versus $\$0.040$ without caching.
>
> **Why:** Only the cached prefix receives the discount; placing dynamic chunks first would zero $L_{\text{cache}}$ and cost $\$0.040$.

### Question 5

When would long-context stuffing beat RAG?

> [!success]- Show solution
> **Answer:** When the corpus is small, static, and shared by every user, and the use case tolerates a large prompt with prefix caching.
>
> **Why:** RAG's indexing and retrieval overhead is only justified when scale, freshness, citations, or per-user permissions matter.

### Question 6

A team estimates a 900-word JSON log excerpt at the prose rate of one token per 0.75 words and concludes it is roughly 1,200 tokens. With a format multiplier $m_{\text{format}} = 2.0$, what is the better estimate and what should they do?

> [!success]- Show solution
> **Answer:** With $T \approx (900 / 0.75) \times 1.0 \times 2.0 = 2{,}400$ tokens, the excerpt far exceeds the 1,000-token budget; they must measure with the real tokenizer and chunk more aggressively.
>
> **Why:** JSON and identifier-heavy text tokenize much less efficiently than prose, so word-count heuristics severely underestimate token usage.

### Question 7

A 300,000-token corpus is shared by 100 users with identical access. A vendor offers a 1M-token context model at \$2 per million input tokens, 10% cached-prefix discount, and 8,000 tokens/s prefill. Compare focused RAG (5,000 prompt tokens, 1,500 cached static prefix) with full-context stuffing where the 295,000 shared document tokens are cached and the remaining 5,000 are dynamic. Compute both costs and TTFTs (ignore output tokens and fixed overhead).

> [!success]- Show solution
> **Answer:** RAG input cost $= (0.1 \times 1{,}500 + 3{,}500) \times \$2/10^6 = \$0.0073$; TTFT $= 5{,}000 / 8{,}000 = 0.625$ s. Full context cost $= (0.1 \times 295{,}000 + 5{,}000) \times \$2/10^6 = (29{,}500 + 5{,}000) \times \$2/10^6 = \$0.0690$; TTFT $= 300{,}000 / 8{,}000 = 37.5$ s.
>
> **Why:** Even with perfect caching, the cached prefix still costs 10% of its tokens and prefill latency scales with total prompt length, so full-context stuffing costs about 9.5 times more and is roughly 60 times slower to first token; per-user subsets would break the shared prefix and make it far worse.

### Question 8

A product team wants a model that always answers in a strict JSON schema with terse field names, while the underlying policy documents change weekly and different regional teams may only see their own policies. Explain how RAG and parameter adaptation should be combined, and why neither alone suffices.

> [!success]- Show solution
> **Answer:** Use RAG to retrieve authorized, current policy chunks per region and supply citations, and use prompt constraints or a small LoRA-style fine-tune to enforce the JSON schema and terse style. RAG alone provides facts and permissions but does not guarantee a strict output contract; fine-tuning alone gives the format but freezes stale facts and cannot filter per region.
>
> **Why:** RAG carries facts, freshness, citations, and ACL filtering, while fine-tuning or adaptation shapes behavior; the two concerns are complementary [1][3][4].

## References

[1] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — Introduces RAG, combining a parametric seq2seq generator with a non-parametric dense-passage retriever for knowledge-intensive tasks.

[2] Nelson F. Liu, Kevin Lin, John Hewitt et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts.* arXiv:2307.03172. https://arxiv.org/abs/2307.03172 — Shows U-shaped positional accuracy in long-context language models, with evidence in the middle retrieved less reliably.

[3] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Engineering treatment of prompting, context construction, retrieval, prompt caching, latency, and cost trade-offs for foundation-model applications.

[4] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — Introduces low-rank adapters that make task adaptation of large models far cheaper in trainable parameters and memory while leaving base weights frozen.

**Next chapter:** [[AI/01_Courses/RAG_Mastery/02_Document_Parsing_Chunking_And_Contextual_Retrieval|02 — Document parsing, chunking, and contextual retrieval]] — turn raw documents into self-contained, contextualized chunks that the index can actually match.
