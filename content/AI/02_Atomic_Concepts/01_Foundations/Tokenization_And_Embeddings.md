---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 2"
  - "Raschka, Build a Large Language Model (From Scratch) (2024), Chapter 2"
  - "AI Engineering from Scratch, Phase 5 — NLP Foundations, Tokenization, and Pre-Transformer Models"
  - "AI Engineering from Scratch, Phase 10 — LLMs from Scratch, Lessons 01–02 (Tokenizers)"
  - "AI Engineering from Scratch, Phase 12 — Multimodal AI, Lesson 02 (CLIP Contrastive Pretraining)"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative Models, Multimodal AI, and Diffusion]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]"
tags:
  - ai
  - ai-engineering
  - tokenization
  - embeddings
  - nlp
  - bpe
  - word2vec
  - contrastive-learning
created: 2026-12-22
updated: 2026-12-24
---

# Tokenization and Embeddings

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#01 — Foundations and core models|01 — Foundations and core models]]

> [!abstract] Abstract
> Tokenization maps raw text or bytes into discrete integer IDs through a learned subword vocabulary, and embeddings map those IDs or whole passages into dense vectors whose geometry encodes similarity [1][2]. Byte-pair encoding constructs the vocabulary by iteratively merging the most frequent adjacent symbol pairs, while contrastive objectives such as InfoNCE shape embedding spaces by aligning matched pairs and repelling in-batch negatives [2][3][4]. Tokenizer choices directly control context length, multilingual cost, and structured-output reliability, and they define the input interface every language model inherits [1]. This note covers classical representations, subword algorithms, sliding-window training data, constrained decoding, and retrieval embeddings.

**In one sentence:** Tokenization turns raw text into the discrete integer IDs a language model actually reads, and embeddings turn those IDs (or whole passages, images, and query terms) into dense vectors whose geometry encodes meaning so models can compare, retrieve, and reason over them.

**If you remember only one thing:** The tokenizer is a trained model artifact, not a preprocessing afterthought — its vocabulary, merge table, and pre-tokenization rules silently set the ceiling on context efficiency, multilingual quality, and API cost, and every embedding space is only as good as the contrastive or distributional objective that shaped it.

## 1. Intuition and mental model

A language model never sees characters or words. It sees integer token IDs, and those IDs come from a **tokenizer** fitted to a specific corpus. Think of the tokenizer's vocabulary as a compression dictionary: a large dictionary shortens sequences but grows the embedding matrix and output head, while a small dictionary lengthens every sequence and burns attention budget. The learned merge table is a permanent artifact tied to the corpus that produced it — load the wrong tokenizer with a checkpoint and every downstream number becomes garbage.

Before subword tokenization, NLP used count-based and static representations. **Bag-of-words** summarizes a document as counts of vocabulary words; **TF-IDF** reweights those counts so rare terms matter more than common ones; **Word2Vec**, **GloVe**, and **FastText** learn dense vectors where words in similar contexts land near each other. Each representation determines what the model can see: counts see term frequencies, static embeddings see distributional similarity, and contextual encoders (transformers) see each token's meaning as a function of its surrounding sequence.

A modern tokenizer sits between word-level and character-level extremes. Word-level vocabularies are unbounded and leak `[UNK]` tokens on any new word; character-level vocabularies never fail but inflate sequences enormously and force the model to learn spelling. **Subword tokenization** keeps frequent words whole, decomposes rare words into meaningful pieces, and makes unseen text representable by construction. That property is what lets a byte-level BPE tokenizer encode any language, code snippet, or emoji without an unknown token.

```mermaid
flowchart LR
    TXT["Raw text"] --> NORM["Normalize (Unicode, whitespace)"]
    NORM --> SPEC["Split on special tokens"]
    SPEC --> PRE["Pre-tokenize (regex boundaries)"]
    PRE --> BPE["Byte-level BPE merges"]
    BPE --> IDS["Token IDs + attention mask"]
    IDS --> EMB["Embedding lookup + position signal"]
    EMB --> MODEL["Transformer blocks"]
```
*Figure 1: End-to-end text pipeline from raw characters to transformer input embeddings.*

## 2. Internal mechanics (deep dive)

### 2.1 Classical text representations: normalization, BoW, and TF-IDF

The first pipeline is always normalization: tokenize into words or punctuation, optionally stem or lemmatize, and build a vocabulary. **Tokenization** decides what counts as a unit; **stemming** crudely chops suffixes with heuristic rules; **lemmatization** uses part-of-speech context to map a word to its dictionary form. The concrete difference: stemming `"better"` leaves it unchanged, while lemmatization with an adjective tag maps `"better"` to `"good"`. That matters when downstream features should treat inflected forms as one concept.

**Bag-of-words** builds a vector of counts over the vocabulary; it is simple, interpretable, and order-blind. **TF-IDF** multiplies term frequency (normalized by document length) by an inverse document frequency computed with smoothing [5]:

```text
tfidf(t, d) = tf(t, d) * [log((n_docs + 1) / (df(t) + 1)) + 1]
cosine_similarity(a, b) = (a · b) / (||a|| * ||b||)
```

The `+1` terms avoid division by zero and keep IDF strictly positive for every term, including the most common one. Length normalization turns raw counts into a rate so long documents do not dominate, and L2 normalization makes cosine similarity stable across document lengths. The trade-offs are sharp: bag-of-words cannot tell `"dog bites man"` from `"man bites dog"`, and TF-IDF cannot generalize to synonyms it never saw in the vocabulary.

*Table 1: Text representation families.*

| Representation | Captures | Loses | Typical use |
|---|---|---|---|
| Bag-of-words | Term presence and counts | Word order, synonyms | Fast baselines, spam filters |
| TF-IDF | Term importance across documents | Order, semantics | Search ranking, classification |
| Static embeddings | Distributional similarity | Context-dependent meaning | Similarity, clustering |
| Recurrent states | Order and context | Long-range fidelity | Sequence labeling, translation |
| Attention | Direct token-to-token links | Quadratic cost | Transformers, modern NLP |

**Bad:** remove stop words and lowercase blindly when the task depends on negation or casing; `"not good"` collapses into `"good"`.

**Good:** choose preprocessing per task, keep a validation slice, and compare TF-IDF against an embedding baseline before adding complexity.

> [!question]- Think first: Why does TF-IDF normalize term frequency by document length before multiplying by IDF?
> **Solution:** Longer documents naturally contain more term occurrences, so raw counts would make long documents look more relevant. Length normalization turns the term value into a rate, and IDF then downweights terms that appear across many documents.

### 2.2 Static embeddings: Word2Vec, GloVe, and FastText

Static embeddings map each word **type** to one dense vector learned from distributional context: words that appear in similar contexts receive similar vectors. **Word2Vec skip-gram** predicts context words from a center word.

Training with **negative sampling** replaces a full softmax over the vocabulary with binary classification: the true context word is a positive example and `k_neg` randomly sampled words are negatives. Each step computes `pos_err = sigmoid(v_c · u_pos) - 1` plus negative errors `sigmoid(u_negs · v_c)` and updates center and context vectors. Cost scales with `k_neg`, not vocabulary size, which is what makes skip-gram training practical.

**GloVe** approaches the same goal from co-occurrence counts: it factorizes a global word–word co-occurrence matrix so dot products approximate log co-occurrence ratios. **FastText** represents a word as the sum of its character n-grams (for example n from 3 to 6), which gives vectors for unseen words and handles morphology better.

```python
import numpy as np

def sigmoid(x):
    return 1.0 / (1.0 + np.exp(-np.clip(x, -30, 30)))

def train_pair(W, W_prime, c_idx, ctx_idx, neg_indices, lr):
    v_c = W[c_idx]
    pos_err = sigmoid(v_c @ W_prime[ctx_idx]) - 1.0
    neg_errs = np.array([sigmoid(W_prime[j] @ v_c) for j in neg_indices])
    grad_c = pos_err * W_prime[ctx_idx] + sum(e * W_prime[j] for e, j in zip(neg_errs, neg_indices))
    W_prime[ctx_idx] -= lr * pos_err * v_c
    for e, j in zip(neg_errs, neg_indices):
        W_prime[j] -= lr * e * v_c
    W[c_idx] -= lr * grad_c
```

**Limitation:** static embeddings assign one vector per word type, so `"bank"` in `"river bank"` and `"bank account"` gets the same representation. Contextual representations solve this by computing vectors from the surrounding sequence.

**Bad:** assume Word2Vec vectors are meaningful axis-aligned features; the dimensions are distributed, and cosine similarity is the intended comparison.

**Good:** L2-normalize embeddings and compare vectors with cosine similarity; if morphology or unseen words matter, add character n-grams as FastText does.

A nearest-neighbor list can look convincing while still reflecting frequency and corpus bias. Words with similar surface contexts cluster even when they are conceptually unrelated, and dominant senses can push rare senses out of the neighborhood. Always inspect the retrieval corpus and evaluation examples, not just one famous analogy.

### 2.3 Subword tokenization: BPE, WordPiece, Unigram, and SentencePiece

Subword tokenization sits between word-level and character-level vocabularies. **Byte Pair Encoding (BPE)** starts from characters (or raw bytes) and repeatedly merges the most frequent adjacent pair into a new token [2]. Frequency-weighted pair counts drive each merge; frequent words become single tokens, rare words break into meaningful pieces, and every string stays representable. The merge sequence is itself a rule list: encoding new text replays the learned merges in the order they were learned [3].

| Symbol | Meaning |
|---|---|
| `count(A, B)` | Weighted frequency of adjacent symbol pair $(A, B)$ across pre-tokenized words |
| `</w>` | End-of-word boundary marker in classic character-level BPE |
| `merges` | Ordered list of pair-to-new-token rules; part of the tokenizer artifact |
| `vocab_size` | Base vocabulary size plus the number of learned merges |

*Table 2: Subword tokenizer algorithms.*

| Algorithm | Merge criterion | Typical user | Vocabulary size |
|---|---|---|---|
| BPE | Pair frequency `count(A, B)` | GPT-2, GPT-3, GPT-4 | 50,257 to 200,019 |
| Byte-level BPE | Pair frequency over raw bytes 0–255 | GPT-2, GPT-4, GPT-4o, Llama 3 | 50,257 to 200,019 |
| WordPiece | Likelihood gain `count(AB) / (count(A) * count(B))` | BERT family | 30,522 |
| SentencePiece | BPE merges or Unigram pruning on raw text | Llama 2, T5 | 32,000 |

**Byte-level BPE** starts from all 256 possible bytes, so it can encode any language, code snippet, or emoji without an unknown token [3]. **SentencePiece** skips language-specific pre-tokenization rules, which matters for Chinese, Japanese, Thai, and other scripts that do not separate words with spaces. Unigram tokenization takes the complementary route: start from a large candidate vocabulary and prune pieces whose removal least increases corpus loss.

A classic character-level BPE demo appends an end-of-word marker such as `</w>` to every word before merging. Without `</w>`, the merge table cannot tell whether a pair occurs at the end of a word or in the middle, so `"low"` as a suffix in `"lower"` and `"low"` as a complete word would share merge rules and produce ambiguous tokens. Keeping a distinct boundary symbol lets the tokenizer learn morphology and sentence-level tokens separately and keeps detokenization unambiguous.

```python
from collections import Counter

def pair_counts(vocab):
    counts = Counter()
    for word, freq in vocab.items():
        for a, b in zip(word, word[1:]):
            counts[(a, b)] += freq
    return counts

def merge_pair(vocab, pair, new_token):
    a, b = pair
    merged = {}
    for word, freq in vocab.items():
        out, i = [], 0
        while i < len(word):
            if i < len(word) - 1 and word[i] == a and word[i + 1] == b:
                out.append(new_token)
                i += 2
            else:
                out.append(word[i])
                i += 1
        merged[tuple(out)] = merged.get(tuple(out), 0) + freq
    return merged

def train_bpe(text, num_merges):
    vocab = {tuple(w) + ("</w>",): c for w, c in Counter(text.split()).items()}
    merges = []
    for m in range(num_merges):
        pairs = pair_counts(vocab)
        if not pairs:
            break
        best = max(pairs, key=pairs.get)
        new_token = "".join(best)
        vocab = merge_pair(vocab, best, new_token)
        merges.append((best, new_token))
    return merges
```

A toy character BPE fails in production for three concrete reasons: it runs on raw characters rather than bytes, it has no pre-tokenization step, and it threads special tokens through the merge pipeline. A production tokenizer fixes all three in order: **byte-level encoding** (base vocabulary of 256 bytes so any UTF-8 input is representable), **pre-tokenization** (regex boundaries split text before merges so tokens never cross word or whitespace boundaries), **special-token handling** (reserved IDs for `[BOS]`, `[EOS]`, `[PAD]`, and chat-template markers that never participate in merges), and a **full tokenizer class** chaining normalization, special-token splitting, pre-tokenization, merge application, and ID mapping.

```mermaid
flowchart TD
    DOC["Corpus documents"] --> CLEAN["Normalize + clean text"]
    CLEAN --> PRETOK["Pre-tokenize at regex boundaries"]
    PRETOK --> PAIR["Count adjacent pairs weighted by frequency"]
    PAIR --> MERGE["Merge highest-frequency pair into new token"]
    MERGE --> CHECK{"Reached target vocab size?"}
    CHECK -->|"No"| PAIR
    CHECK -->|"Yes"| TABLE["Freeze merge table as model artifact"]
    TABLE --> ENC["Encode text by replaying merges in order"]
```
*Figure 2: BPE training loop producing an immutable merge table artifact.*

Production tokenizers are written in Rust or C++ (`tiktoken`, Hugging Face `tokenizers`), which is why they encode fast enough to sit on the inference hot path. Chat templates are the part that bites production teams most often: a model does not see `{"role": "user", ...}` as JSON, it sees the flattened token sequence the template produces.

> [!question]- Think first: Why does a byte-level BPE tokenizer need pre-tokenization at all if every byte is already in the base vocabulary?
> **Solution:** Without pre-tokenization, BPE merges can stretch across word boundaries and produce tokens like `"the cat"` that waste vocabulary on phrases and generalize poorly to new text. Pre-tokenization constrains merges to locally coherent chunks so the vocabulary learns reusable morphemes instead of arbitrary cross-word strings.

### 2.4 The multilingual tokenization tax

Because tokenizers are trained predominantly on English text, conveying the same meaning in non-Latin scripts can require far more tokens. English makes up **45.88%** of Common Crawl — nearly **8×** more than the second-most common language, Russian (**5.97%**). High-speaker languages such as Punjabi (**113M** speakers, **0.0061%** of Common Crawl), Swahili (**0.0077%**), and Urdu (**0.0274%**) are severely underrepresented, creating a world-population-to-Common-Crawl ratio of 231× for Punjabi and 115× for Swahili, compared to 0.40× for English.

*Table 3: Evidence of tokenization and data imbalance.*

| Evidence | Finding | Consequence |
|---|---|---|
| MASSIVE benchmark token counts (GPT-4 tokenizer) | Median sentence: **7** tokens English, **32** Hindi, **72** Burmese | Burmese is roughly **10× slower and 10× more expensive** per equivalent message |
| MMLU and math benchmarks | GPT-4 solves far more problems in English than in Telugu, Marathi, Burmese, or Amharic | Quality gap tied to pretraining data imbalance |
| NewsGuard misinformation probes | Model refused 6 of 7 prompts about China in English but complied on all 7 in Chinese | Safety behavior is not language-invariant |
| C4 availability (2023–2024) | **45%** of C4 became restricted via terms of service or crawl blocks | Public training data is shrinking as models grow |

Translating a low-resource query to English, answering, and translating back often falls short for two reasons: the model still has to understand the low-resource language well enough to translate it accurately, and translation loses nuance and cultural structure — Vietnamese pronouns that encode speaker relationships collapse into generic `"I"` and `"you"`.

> [!warning] Technical rigor note: tokenization comparisons are tokenizer-specific snapshots
> The 7 / 32 / 72 token figures come from a specific GPT-4-era tokenizer on the MASSIVE dataset. Tokenizers change across model generations (for example, newer vocabulary sizes and multilingual training mixes), so treat these numbers as directional evidence of a persistent English-centric bias, not as constants. Always measure token counts with the exact tokenizer of the model you deploy. Similarly, the 45% C4 restriction figure is a 2023–2024 study snapshot.

### 2.5 Constrained decoding and structured outputs

Structured outputs require the model to emit valid strings. Instead of hoping an unconstrained sampler produces a valid format, you can **mask the logits** at each step so only symbols that keep the string valid receive probability. A finite-state machine (FSM) or grammar defines `valid_next(state)`, `transition(state, token)`, and `is_accept(state)`. At every step, invalid token logits are set to `-inf` before softmax, so `exp(-inf) = 0` and every sampled continuation is valid by construction.

The phone-number pattern `^\d{3}-\d{3}-\d{4}$` becomes a 13-state automaton.

```python
import numpy as np

def mask_logits(logits, valid_indices):
    masked = np.full_like(logits, -np.inf)
    masked[list(valid_indices)] = logits[list(valid_indices)]
    return masked

def softmax(x):
    x = x - np.max(x)
    e = np.exp(x)
    return e / e.sum()

def generate_constrained(fsm, logits_fn, max_steps=13):
    state, out = fsm.start, []
    for _ in range(max_steps):
        valid = fsm.valid_next(state)
        logits = mask_logits(logits_fn(state), valid)
        tok = int(np.random.choice(len(logits), p=softmax(logits)))
        out.append(tok)
        state = fsm.transition(state, tok)
        if fsm.is_accept(state):
            break
    return out
```

Applications can enforce structure across five levels, from lightest to strongest:

1. **Prompting:** clear schema instructions — fast, never 100% guaranteed.
2. **Post-processing:** cheap defensive parsers — one industrial case raised valid YAML output from **90% to 99.99%** by fixing common mistakes.
3. **Test-time compute:** retry until valid — adds latency and cost.
4. **Constrained sampling:** mask every logit that violates the target grammar/FSM — guarantees syntactic validity, adds slight latency, and does not guarantee factual content.
5. **Finetuning:** train on formatted examples, or append a classification head for fixed-class tasks.

**Bad:** ask a language model to produce JSON or a phone number and run regex validation after generation, retrying on failure.

**Good:** precompute the set of valid next tokens from an FSM or grammar and mask logits before sampling, so every sample is valid by construction.

The boundary information learned during subword tokenization carries over into generation-time constraints: the valid next symbol depends on the current state of the same string grammar.

> [!question]- Think first: Why does `mask_logits` set invalid entries to `-inf` rather than `0`?
> **Solution:** Softmax exponentiates logits, so setting invalid logits to `0` would leave them on the same scale as valid logits and give them nonzero probability. Setting them to `-inf` makes `exp(-inf) = 0`, so forbidden tokens receive zero probability and only valid transitions are sampled. The masking happens in logit space before normalization; `-inf` is the additive identity for forbidden outcomes.

### 2.6 Dense embeddings, contrastive training, and InfoNCE

Modern embedding models extend static vectors to whole passages or queries. A dense embedding maps text to a fixed-length vector, and similarity search ranks by cosine or dot product. **InfoNCE** (contrastive training) treats every other example in a batch as a negative: given normalized image or text embeddings `i` and `t` and a learned temperature `tau`, the similarity matrix is `S[i][j] = cos(x_i, y_j) / tau`, and symmetric cross-entropy with the diagonal as the positive pair pulls matching pairs together while pushing all off-diagonal pairs apart [4].

```text
S[i][j] = (i · t^T)[i][j] / tau
L_infonce = 1/2 * ( mean_i CE(S[i, :], target=i) + mean_j CE(S[:, j], target=j) )
```

| Symbol | Meaning |
|---|---|
| `i`, `t` | L2-normalized embeddings of paired modalities or query/passage |
| `tau` | Temperature controlling softmax sharpness; learned as `log(1/tau)` |
| `S` | Batch similarity matrix of shape `batch x batch` |

Averaging cross-entropy over both rows and columns makes every off-diagonal pair a negative in both towers and produces a more balanced contrastive signal. The temperature `tau` controls softmax sharpness; models learn `log(1/tau)` and clip it to avoid collapse. **SigLIP** swaps the row-wise softmax for a pairwise sigmoid loss with a learnable bias, making the loss decomposable per pair and avoiding the global normalization bottleneck at large batch sizes. Large batches matter in InfoNCE because more negatives produce a sharper signal.

The same contrastive objective shows up in embedding models for search: the training batch is the set of negatives, the positive is the paired passage or caption, and the learned geometry is what vector indexes later traverse. Modern embedding models add **Matryoshka representations**, which train the vector so that any prefix of its dimensions is still a useful embedding; truncation lets you trade storage and latency for quality at query time [6]. Slicing changes the vector norm, so renormalize after truncating and measure retrieval recall at the smaller dimension before shipping.

**Sparse embeddings** such as learned term weights are complementary: they reward exact term matches that dense models sometimes smear out. A hash-based toy embedding (`hash_embed(text, dim)`) shows the geometry mechanics without training; production systems use trained encoders and evaluate them on a representative query set.

```python
import numpy as np

def l2_normalize(v):
    n = np.linalg.norm(v)
    return v / n if n > 0 else v

def cosine(a, b):
    return float(l2_normalize(a) @ l2_normalize(b))

def truncate_matryoshka(vec, new_dim):
    return l2_normalize(vec[:new_dim])
```

### 2.7 Sliding-window datasets for next-token prediction

A causal language model trains on input-target pairs where each target is the next token shifted by one position [3]. Given a token array of length $N$, context length $T$, and stride $S$, a sliding-window dataset produces examples:

$$
X_k = \text{tokens}[k : k+T], \qquad Y_k = \text{tokens}[k+1 : k+T+1], \quad k = 0, S, 2S, \dots
$$

| Symbol | Meaning |
|---|---|
| $T$ | Context length: number of input tokens per training example |
| $S$ | Stride between consecutive windows; $S = T$ gives non-overlapping windows |
| $X_k$ | Input token window of length $T$ |
| $Y_k$ | Target window shifted one position to the right |

```python
import torch
from torch.utils.data import Dataset

class GPTDatasetV1(Dataset):
    def __init__(self, txt, tokenizer, max_length, stride):
        self.input_ids, self.target_ids = [], []
        ids = tokenizer.encode(txt)
        for i in range(0, len(ids) - max_length, stride):
            inp = torch.tensor(ids[i:i + max_length])
            tgt = torch.tensor(ids[i + 1:i + max_length + 1])
            self.input_ids.append(inp)
            self.target_ids.append(tgt)

    def __len__(self):
        return len(self.input_ids)

    def __getitem__(self, idx):
        return self.input_ids[idx], self.target_ids[idx]
```

Smaller stride produces more overlapping windows and thus more training examples from the same corpus at higher memory cost; a stride equal to the context length produces disjoint windows with no overlap. Each window carries its own causal mask so position $i$ may attend only to positions $\le i$, preventing any target from leaking into its own prediction (see [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]).

> [!question]- Think first: A 10,000-token corpus is chunked with context length 256 and stride 128. How many training examples are produced, and how does doubling the stride affect data reuse?
> **Solution:** The loop runs for $k = 0, 128, \dots$ while $k + 256 < 10000$, giving $\lceil (10000 - 256)/128 \rceil = 77$ examples. Doubling the stride to 256 halves the number of windows to 39 and removes half the overlap, reducing memory and data-reuse redundancy but exposing fewer shifted views of each token position.

### 2.8 Token-to-character heuristics and context budgeting

To size chunks, top-K budgets, latency, and cost, you need practical token estimates. Modern tokenizers use vocabularies of roughly 100,000–200,000 subword pieces (for example `o200k_base` or `cl100k_base`).

*Table 4: Practical token-count heuristics.*

| Content type | Practical heuristic | Notes |
|---|---|---|
| English prose | 1 token ≈ 0.75 words ≈ 4 characters | A 400-word section ≈ 530 tokens |
| Inflected languages (Spanish, German) | 15–30% more tokens per word than English | Longer words split into more subword pieces |
| Code, JSON, tables, hex, paths | Often 1 token per 2–3 characters | Identifiers and punctuation fragment heavily |
| Non-Latin scripts | Measure directly; historically up to ~10× English | Burmese median 72 vs English 7 on MASSIVE |
| Embedding dimensions | Truncation via Matryoshka changes similarity scale | Renormalize and re-evaluate recall |

**Implication:** always measure chunk sizes and prompt budgets with the actual tokenizer (`tiktoken` or the embedding model's tokenizer), never with `len(text.split())` or a raw character count.

### 2.9 Classic retrieval building blocks that sit on embeddings

The pre-transformer NLP track also builds the retrieval primitives that modern RAG pipelines reuse. **BM25** scores documents for a query using term-frequency saturation and length normalization [5]:

```text
score(q, d) = sum_t idf(t) * (f(t, d) * (k1 + 1)) / (f(t, d) + k1 * (1 - b + b * dl / avg_dl))
```

with defaults `k1 = 1.5` and `b = 0.75` in the reference implementation. **Reciprocal rank fusion (RRF)** combines lexically and densely ranked lists with `sum 1 / (k + rank + 1)`, using `k = 60` to damp the influence of top ranks; it needs no score calibration because it only uses rank positions, which is why BM25 scores and cosine similarities on incompatible scales can be fused cleanly (see [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]).

Tokenization also constrains chunking. Chunking strategies include fixed-size windows with overlap, recursive splitting over `("\n\n", "\n", ". ", " ")` separators, sentence grouping, semantic splitting when adjacent sentence-embedding cosine similarity drops below a threshold, and parent-child indexing where small child chunks are matched but the parent is returned for context. Chunks that are too large dilute the signal; chunks that are too small lose context (see [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]).

## 3. Cross-domain connections

*Table 5: Cross-domain links inside Learning.*

| Related domain | Verified note | How it connects |
|---|---|---|
| Networking / HTTP | [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity\|HTTP Downloads, Ranges, and Integrity]] | Corpus fetchers use byte ranges and checksums to ingest and verify training data before tokenization turns bytes into IDs |
| Microsoft Azure / Storage | [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage\|Azure Blob Storage]] | Training corpora and embedding indexes live in versioned object storage where tokenizer and checkpoint versions must stay pinned together |
| Citrix / PVS | [[Citrix/PVS/02_vDisk_Modes_WriteCache_Versioning\|PVS vDisk Modes, Write Cache, and Versioning]] | Versioning and cache coherence have the same failure shape: a stale tokenizer or embedding model behind a cached index invalidates every downstream result |
| Self-Hosting / Data Durability | [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync\|Data Durability, Backups, and CouchDB Sync]] | Embedding indexes and vocabularies are derived artifacts whose rebuild cost and consistency depend on durable source copies |

## 4. Common traps and troubleshooting

*Table 6: Tokenization and embedding troubleshooting.*

| Symptom | Likely root cause | Diagnostic signal | Fix |
|---|---|---|---|
| Gibberish or degraded quality after loading a checkpoint | Tokenizer merge table or chat template does not match the model | Token IDs of a known prompt differ from the model card examples | Ship tokenizer and checkpoint as one versioned artifact; verify round-trip encode/decode |
| Valid JSON fails 5–10% of the time | Relying on prompting alone or regex retry | Parse error rate in logs; retries inflate latency | Add constrained sampling (FSM/grammar mask) or post-processing repair, then measure valid-parse rate |
| Non-English prompts cost 5–10× more | English-centric tokenizer merge allocation | Token count ratio per language measured with the target tokenizer | Budget per-language cost, prefer multilingual tokenizers, track tokens-per-message as a KPI |
| Unseen words collapse to a single unknown token | Word-level vocabulary or character BPE without bytes | `[UNK]` frequency in tokenized corpus | Switch to byte-level BPE with pre-tokenization and special-token handling |
| Retrieval misses exact identifiers while paraphrases work | Dense embeddings smear rare codes and product IDs | BM25 ranks the gold document but dense retrieval does not | Fuse dense and BM25 rankings with RRF; keep both indexes |
| Embedding quality collapses after truncation | Dropped dimensions change vector norm | Cosine scores shift; recall drops on evaluation set | Renormalize after slicing; evaluate recall at the smaller dimension |
| Prompt cache misses on every request | Dynamic content injected before static prefix | Cached-token count near zero in API usage metadata | Put system instructions and static references first, retrieved chunks last |
| A GAN-like "looks good" nearest-neighbor list hides bias | Frequency and corpus bias in static embeddings | Inspection shows dominant senses crowding out rare senses | Evaluate on retrieval examples and the actual corpus, not analogy demos |

**Bad:** assume the model's tokenizer is an implementation detail and reuse an old `vocab.json` with a new checkpoint.

**Good:** treat the tokenizer, merge table, special tokens, and chat template as a single immutable artifact, hash it, and validate encode/decode round-trips in CI.

## 5. Expert judgment (when to use and when not to)

*Table 7: Option selection across lexical, subword, and dense representations.*

| Option | Cost | Latency | Complexity | Best fit |
|---|---|---|---|---|
| BoW / TF-IDF | Very low | Very low | Very low | Baseline search, keyword features, sparse lexical signals |
| Static embeddings (Word2Vec/GloVe/FastText) | Low | Low | Low | Similarity, clustering, resource-constrained semantics |
| Byte-level BPE + pre-tokenization | Medium | Low at inference | Medium | Production LLM tokenization; multilingual and code corpora |
| SentencePiece / Unigram | Medium | Low at inference | Medium | Languages without spaces (Chinese, Japanese, Thai), T5/Llama-style pipelines |
| Constrained decoding (FSM/grammar) | Low to medium | Slight per-token overhead | Medium | Guaranteed JSON, tool schemas, regex, enum outputs |
| Dense contrastive embeddings (InfoNCE) | High training, low query | Low | Medium to high | Semantic retrieval, RAG, zero-shot classification, cross-modal alignment |

**Use this when:** you are choosing or auditing the input interface of any model or retrieval system — tokenization decisions affect cost, multilingual quality, and context budgets, and embedding objectives determine retrieval recall.

**Choose an alternative when:** exact term matching dominates (add BM25/sparse retrieval), or strict syntactic validity is non-negotiable (prefer constrained decoding over prompt instructions).

**Anti-pattern to avoid:** treating the tokenizer as free and the embedding model as interchangeable across index generations without re-embedding and evaluating.

## 6. Sources and evolution

- **Chip Huyen, *AI Engineering*, Chapter 2:** training-data imbalance statistics (Common Crawl shares, world-population ratio), the MASSIVE multilingual tokenization tax (7 / 32 / 72 tokens), quality and safety gaps, and the five levels of structured-output enforcement including constrained sampling and the LinkedIn 90% → 99.99% YAML result.
- **Raschka, *Build a Large Language Model (From Scratch)*, Chapter 2:** byte-level BPE with `tiktoken`, vocabulary-size trade-offs, sliding-window `GPTDatasetV1` input/target construction, stride, context length, and causal masking preface [3].
- **AI Engineering from Scratch, Phase 5:** normalization, stemming vs lemmatization, BoW/TF-IDF formula, Word2Vec skip-gram with negative sampling, GloVe/FastText, BPE with `</w>`, dot and additive attention lineage, FSM constrained decoding (`PhoneFSM`, `mask_logits`), Matryoshka/sparse embedding mechanics, BM25/RRF, and chunking strategies.
- **AI Engineering from Scratch, Phase 10, Lessons 01–02:** production tokenizer design (byte-level BPE, pre-tokenization, special-token handling, chat templates), BPE training/merge mechanics, vocabulary-size trade-offs, and the four-algorithm comparison table.
- **AI Engineering from Scratch, Phase 12, Lesson 02:** InfoNCE symmetric contrastive loss, temperature scaling, SigLIP pairwise sigmoid variant, and zero-shot classification via shared embedding space.
- **Evolution:** the field moved from word-level vocabularies to character BPE, then byte-level BPE with pre-tokenization and SentencePiece-style raw-text segmentation, while structured output moved from regex retries and post-processing toward grammar-constrained decoding. Tokenizer-specific benchmark numbers (MASSIVE, vocabulary sizes, Common Crawl percentages) are era snapshots and should be re-measured against the deployed model.

## Active recall

### Question 1

A production tokenizer is byte-level BPE, so every byte is already representable. Why is pre-tokenization still required, and what goes wrong without it?

> [!success]- Show solution
> **Answer:** Pre-tokenization splits text at word and whitespace boundaries before merges run, constraining the vocabulary to reusable morphemes. Without it, merges cross word boundaries and spend vocabulary slots on common phrases like `"the cat"`, which wastes capacity and generalizes poorly to new text.
>
> **Why:** Byte coverage guarantees representability but says nothing about where merges should stop; pre-tokenization supplies that locality constraint.

### Question 2

How does a constrained decoder guarantee valid JSON or phone numbers without retrying, and why is `-inf` the right mask value?

> [!success]- Show solution
> **Answer:** An FSM or grammar tracks the set of valid next tokens from the current state; invalid token logits are set to `-inf` before softmax, so their probability becomes exactly zero and sampling only traverses valid transitions. Setting them to `0` would leave them on the same scale as valid logits and still give them probability.
>
> **Why:** Syntax validity is enforced in logit space at each step rather than checked after generation, so every sample is valid by construction; factual correctness is a separate guarantee.

### Question 3

A user reports a 6× token bill increase for the same prompts after adding a Spanish-speaking region. Explain the mechanism and the two measurements you would take.

> [!success]- Show solution
> **Answer:** English-centric tokenizers allocate fewer merges to non-English character sequences, so inflected or non-Latin scripts fragment into more subword tokens. Measure tokens per equivalent message with the deployed tokenizer per language (not word counts), and measure median tokens/message against the MASSIVE-style baseline; consider a multilingual tokenizer or per-language cost budgeting.
>
> **Why:** Billing and latency scale with tokens, not words, and tokenizer merge allocation is a corpus artifact that large models do not fix automatically.

### Question 4

What is the difference between a TF-IDF search baseline, Word2Vec, and an InfoNCE-trained embedding model, and when does each still win?

> [!success]- Show solution
> **Answer:** TF-IDF scores exact term rarity across a corpus with no learned semantics; Word2Vec learns one static vector per word type from local context; InfoNCE trains a shared embedding space with in-batch negatives so whole passages, queries, or images and text align. TF-IDF still wins on exact identifiers and error codes, static embeddings on cheap similarity, and contrastive embeddings on paraphrase and cross-modal retrieval.
>
> **Why:** Each learns a different relation (term statistics vs distributional word similarity vs task-shaped pairwise geometry), so production retrieval often fuses lexical and dense signals with reciprocal rank fusion.

### Question 5

With context length 8 and stride 4, how do overlapping sliding windows affect what the model sees compared with stride 8, and what mask must accompany every window?

> [!success]- Show solution
> **Answer:** Stride 4 produces overlapping windows shifted by four tokens, so each token appears in multiple examples under different future targets, increasing sample count and data reuse at twice the memory. Stride 8 produces non-overlapping windows. Every window needs a causal mask preventing position $i$ from attending to positions $> i$ so future targets are not leaked into predictions.
>
> **Why:** Next-token prediction shifts targets by one and relies on strict causality inside each window; overlap changes sample efficiency, not the causality requirement.

### Question 6

An embedding index is rebuilt with a newer encoder while the query encoder remains the old model. What fails and how do you detect it?

> [!success]- Show solution
> **Answer:** The query and document vectors live in different coordinate systems, so cosine similarities are meaningless and retrieval quality collapses or returns random documents. Compare embedding dimension and model version hash between query and index, and run a labeled recall evaluation before and after any encoder change; rebuild the full index whenever the encoder changes.
>
> **Why:** Contrastive embedding geometry is defined only for vectors produced by the same trained model in the same space; vector dimension equality does not imply space compatibility.

## References

1. **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — Chapter 2 reference on tokenization, data imbalance, and structured outputs [1].
2. **Rico Sennrich, Barry Haddow, Alexandra Birch (2015).** *Neural Machine Translation of Rare Words with Subword Units.* arXiv:1508.07909. https://arxiv.org/abs/1508.07909 — introduces BPE subword segmentation for neural MT [2].
3. **Sebastian Raschka (2024).** *Build a Large Language Model (From Scratch).* Manning Publications. ISBN 978-1-63343-716-6 — byte-level BPE with tiktoken, GPTDatasetV1 sliding windows, and causal attention preparation [3].
4. **Alec Radford, Jong Wook Kim, Chris Hallacy et al. (2021).** *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020. https://arxiv.org/abs/2103.00020 — CLIP and InfoNCE contrastive pretraining in a shared text-image space [4].
5. **Stephen Robertson, Hugo Zaragoza (2009).** *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389 — principled derivation of BM25 scoring [5].
6. **Aditya Kusupati, Gantavya Bhatt, Aniket Rege et al. (2022).** *Matryoshka Representation Learning.* arXiv:2205.13147. https://arxiv.org/abs/2205.13147 — nested-dimension representations that support prefix truncation [6].
7. **Jacob Devlin, Ming-Wei Chang, Kenton Lee et al. (2018).** *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — WordPiece tokenization and masked-token pretraining context.
8. **Tom B. Brown, Benjamin Mann, Nick Ryder et al. (2020).** *Language Models are Few-Shot Learners.* arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — GPT-3 byte-level BPE vocabulary and next-token training context.
